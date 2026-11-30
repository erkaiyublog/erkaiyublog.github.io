---
published: true
title: 对一些C++八股知识点的复习
tags: CN C++
---

由于最近在秋招，笔试和面试中都遇到了大量的C++八股题，因此也不断暴露自己对C++的一无所知。在此整理一些遇到过的、网上见到的、以及自己延伸的C++细节知识，以供日后回顾。

***目录***
* TOC
{:toc}

# 数据结构
## `emplace_back`与`push_back`有何区别
`push_back`是将一个已存在的对象拷贝或者移动进入容器，可能会产生临时对象。而`emplace_back`是接受构造函数的参数，并依靠完美转发直接在容器中创建对象。

## 容器各自的底层实现
面试问“说说STL的容器”时，考的基本是“底层数据结构 + 由此推出的复杂度”，而不是背 API。下表里的`sizeof`是同一份代码分别在两个标准库上实测的（Apple clang 21 + libc++，以及 Homebrew gcc 14 + libstdc++，都是arm64），只算容器对象自身、不含堆上元素：

| 容器 | 底层结构 | sizeof（libc++ / libstdc++） | 关键结论 |
| --- | --- | --- | --- |
| `vector` | 一块连续数组 | 24 / 24 | 就是`begin/end/capacity`三个指针，所以数据全在堆上、元素必然连续 |
| `deque` | 定长块 + 一张块指针的“映射表” | 48 / 80 | 两端O(1)，中间插入要搬；随机访问比`vector`多一跳 |
| `forward_list` | 单向链表 | 8 / 8 | 唯一不提供`size()`的顺序容器（长度要遍历） |
| `list` | 双向链表 | 24 / 24 | 节点单独分配，指针/引用稳定 |
| `map` / `set` | 红黑树（自平衡BST） | 24 / 48 | 有序遍历，O(log n)插入 |
| `unordered_map` / `unordered_set` | 哈希表 + 桶 + 链地址法 | 40 / 56 | 平均O(1)，最坏退化到链表 |
| `string` | 连续字符 + SSO 内联小缓冲 | 24 / 32 | 空串`capacity()`分别是22和15，短字符串根本不上堆 |
| `array` | 栈上的定长数组 | N*T | 零开销，能免则用它替代裸数组 |
| `unique_ptr` / `shared_ptr` | 裸指针 / 指针+控制块指针 | 8 / 8，16 / 16 | `unique_ptr`默认deleter下和裸指针同宽；`shared_ptr`永远是两个指针 |
| `stack` / `queue` / `priority_queue` | 容器适配器 | — | 默认底层是`deque`；`priority_queue`是建在`vector`上的二叉堆 |

顺带一个可记的点：`sizeof`这种题如果发生在容器上，答案取决于标准库实现（比如`deque`差了一倍多），但`vector`在任何实现里都是三个指针，因为它的接口要求元素连续。

几个从底层直接推得的问题：

1. **`map`为什么选红黑树而不是AVL**。红黑树用“近似平衡”换写入代价：插入最多2次旋转、删除最多3次旋转，剩下靠O(log n)的重着色修补；AVL更严格平衡，查询稍快但每次写都可能一路旋转到根。地图这种读写混杂、以写为主的场景红黑树更划算。
2. **`unordered_map`为什么默认不是O(1)**。装到超过`max_load_factor()`（默认1.0）就整体rehash。实测往`unordered_map<int,int>`里连续插入，libc++的桶数走2 → 5 → 11 → 23这条质数序列，负载因子卡在1附近才翻倍。所以能预估规模就先`reserve(n)`，省掉全部rehash。
3. **`vector<bool>`不是容器而是特化**。它按位压缩，`operator[]`返回的是代理对象而不是`bool&`，所以拿不到元素的真实地址，同一字节的8个标志位被不同线程写会互相踩——这是常见的“`vector<bool>`不是STL容器”的陷阱题。
4. **SSO（Small String Optimization）**。`string`对象里预留了一块内联缓冲，短字符串直接放在栈上的对象体内，超过阈值才转堆。实测libc++阈值是22字符（对象24字节），libstdc++是15字符（对象32字节），所以“`sizeof(std::string)`是多少”这种题必须问清实现。另外C++11之后标准实际上禁止了写时复制（COW）的`string`，那种共享缓冲的老实现已经不存在了。
5. **连续内存为什么值得**。`vector`遍历是顺序访存，能吃到硬件预取；`list`/`map`每跳一个节点就是一次指针追逐加cache miss。这就是“宁可`vector`+下标，也不默认上`list`”的实际原因，也是`std::sort`要求随机访问迭代器（所以`list`/`map`只能用自己的`sort`，走归并）的原因。

## 迭代器失效
这一类题没有巧，只有记住每个容器的存储方式再现场推。

| 容器 | 失效的操作 | 结论 |
| --- | --- | --- |
| `vector` | `insert`/`erase`/`resize`/`reserve`/`shrink_to_fit` 之后全部失效；容量不够时 `push_back`/`emplace_back` 也全失效 | 只要可能重新分配，所有迭代器、指针、引用一起完蛋 |
| `deque` | 两端插入使**迭代器**全部失效，但**引用和指针不失效**；中间插入两者都失效 | 因为块里的元素不会被搬走，只是块指针表重建 |
| `list`/`forward_list` | 只有被 `erase` 掉的那个元素失效 | 节点式存储，别的一律不动 |
| `map`/`set` | 同上，只有被删的那个 | 所以可以边遍历边删别的元素 |
| `unordered_*` | `insert`/`rehash`/`reserve` 使**迭代器**失效，但元素的引用和指针仍然有效；`erase` 只失效被删的 | 桶数组搬家，节点本身不动 |

我实测过其中几条，能直接当结论记：

```cpp
std::vector<int> v{1,2,3};
int& r = v[0];  int* old = v.data();
v.reserve(64);
// v.data() != old 为 true；r 已经悬垂，读它是 UB

std::unordered_map<int,int> m;  for (int i=0;i<10;i++) m[i]=i;
int* p = &m.at(3);  size_t bc = m.bucket_count();      // bc == 11
for (int i=10;i<200;i++) m[i]=i;                        // 触发 rehash，桶数 11 -> 397
// p == &m.at(3) 仍然为 true：节点没搬，搬的是桶数组

std::deque<int> d{1,2,3};  int* dp = &d[1];
d.push_front(0); d.push_back(4);
// *dp 仍是 2（引用有效），但 d.begin() 之类的迭代器已全部失效

std::list<int> l1{9}, l2{7};  auto it = l2.begin();
l1.splice(l1.end(), l2, it);
// it 不失效，但它现在指向 l1 的元素——迭代器“换了容器”
```

删元素的正确写法是接住 `erase` 的返回值（下一个位置的迭代器）：

```cpp
for (auto it = v.begin(); it != v.end(); )
    it = (*it % 2) ? v.erase(it) : std::next(it);   // erase 返回后继

// 更常见的 erase-remove 惯用法（C++20 起直接 std::erase_if）：
v.erase(std::remove_if(v.begin(), v.end(), [](int x){ return x % 2; }), v.end());
```

而 range-for 里直接 `erase` 就是典型事故：`for (auto& x : v) if (bad(x)) v.erase(...)` 展开后用的是失效迭代器。链表和 map 里 `v.erase(it++)` 看着安全，但那是“只有被删迭代器失效”这个特例才成立，放到 `vector` 上立刻错。

## 类型转换
C++的具名类型转换有四种：
1. 静态类型转换：`static_cast<Type>(expr)`
2. 动态类型转换：`dynamic_cast<Type>(expr)`
3. 常量类型转换：`const_cast<Type>(expr)`
4. 重解释类型转换：`reinterpret_cast<Type>(expr)`

除此之外还有继承自C语言的C风格类型转换：`(Type) expr`。它并不是一种独立的转换，而是隐式地按`const_cast`、`static_cast`、`reinterpret_cast`的顺序挑选第一个可行的组合，写出来的代码看不出转换意图，也需要避免使用它。

静态类型转换`static_cast<Type>(expr)`是编译时进行的，但它不会在运行时检查是否可以转换。一个危险的场景是downcasting，将基类转换为派生类：

```cpp
Base* b = new Derived1();
Derived2* d = static_cast<Derived2*>(b);
```

这里是可以通过编译的，但是如果后续调用了`Derived2`中有而`Derived1`中没有的函数则产生UB。

动态类型转换`dynamic_cast<Type>(expr)`是在静态类型转换的基础上增加了运行时的检查，就可以避免上述问题产生UB。如果`Derived1`的对象不能被转换为`Derived2`，会返回一个`nullptr`，所以使用动态类型转换更安全：

```cpp
Base* b = new Derived1();
Derived2* d = dynamic_cast<Derived2*>(b);

if (d) {
}
```

常量类型转换`const_cast<Type>(expr)`是四种转换中唯一能改变`const`/`volatile`限定的，其余三种都只能添加而不能去除。它不改变内存中的值，只改变编译器对这个对象的看法，因此典型用途是兼容那些形参忘记写`const`、实际上并不会修改对象的旧接口：

```cpp
void legacy(int* p); // 老接口，内部只读

void call(const int* cp) {
    legacy(const_cast<int*>(cp)); // 去掉const才能传入
}
```

要特别注意：如果被指的对象**本身**就是`const`声明的，那么用`const_cast`去掉`const`再写入是UB。区别在于对象的const属性，而不是指针的：

```cpp
int a = 5;
const int* cp = &a;
*const_cast<int*>(cp) = 10; // 合法，a本身不是const，现在a == 10

const int b = 5;
*const_cast<int*>(&b) = 10; // UB：b是const对象
```

重解释类型转换`reinterpret_cast<Type>(expr)`是最暴力的一种：编译器完全不关心两个类型之间有无逻辑关系，只是把这段内存的比特位按新类型重新解释一遍。它用于不相关指针类型之间、指针与整数之间的转换，例如把`char*`当作`unsigned char*`逐字节处理，或者把指针存成整数用作key：

```cpp
char* buf = new char[64];

unsigned char* ubuf = reinterpret_cast<unsigned char*>(buf); // 逐字节读写
uintptr_t addr = reinterpret_cast<uintptr_t>(buf);          // 指针 -> 整数
char* back = reinterpret_cast<char*>(addr);                  // 整数 -> 指针
```

结果是实现相关的（依赖平台、对齐、字节序），转换回去只有在用同一种整数类型（`uintptr_t`/`intptr_t`）时才保证得到原指针；而解引用一个“重解释”来的指针，必须确认那块内存真的是目标类型、且满足其对齐要求，否则又是UB。

四种转换里只有`dynamic_cast`需要在运行时借助RTTI做检查（因此要求基类带虚函数，且有额外开销），其余三种都在编译期完成。

### 实际用例：CUTLASS 与 DeepGEMM
这四种转换在性能关键的CUDA库里出场率很不均匀。拿NVIDIA的[CUTLASS](https://github.com/NVIDIA/cutlass)和DeepSeek的[DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)统计了一下各自源码目录（`cutlass/include`与`DeepGEMM`的`deep_gemm`+`csrc`，不含测试和示例）：

| 转换 | CUTLASS | DeepGEMM |
| --- | --- | --- |
| `static_cast` | 1088 | 716 |
| `reinterpret_cast` | 2517 | 428 |
| `const_cast` | 212 | 2 |
| `dynamic_cast` | 0 | 0 |

`reinterpret_cast`用得最多，因为它干的是“把一块裸内存当成另一种类型来用”，而GPU代码天天在做这件事。最典型的是共享内存：kernel只能拿到一块`uint8_t[]`，然后自己把它解释成布局好的结构体。DeepGEMM的[sm100_bf16_gemm.cuh:118-119](https://github.com/deepseek-ai/DeepGEMM/blob/09e7d8e7edfb12b84042526bff814844b2c1dbbf/deep_gemm/include/deep_gemm/impls/sm100_bf16_gemm.cuh#L118)是这样：

```cpp
extern __shared__ __align__(1024) uint8_t smem_buffer[];
auto& smem = *reinterpret_cast<SharedStorage*>(smem_buffer);
DG_STATIC_ASSERT(UMMA_A_SIZE_PER_STAGE <= sizeof(smem.a[0]) + sizeof(smem.b), "Memory out of bound for UMMA");
```

CUTLASS的[sm90_gemm_tma_warpspecialized_cooperative.hpp:357](https://github.com/NVIDIA/cutlass/blob/5c179edeb3e2abd0dd1da18bd1aa88ee98e4f8ee/include/cutlass/gemm/kernel/sm90_gemm_tma_warpspecialized_cooperative.hpp#L357)收下`char* smem_buf`，41行后[第398行](https://github.com/NVIDIA/cutlass/blob/5c179edeb3e2abd0dd1da18bd1aa88ee98e4f8ee/include/cutlass/gemm/kernel/sm90_gemm_tma_warpspecialized_cooperative.hpp#L398)同样的写法。注意这里`reinterpret_cast`之所以安全，靠的是三个自己给的保证：`__align__(1024)`或`cute::array_aligned`（[array_aligned.hpp:40](https://github.com/NVIDIA/cutlass/blob/5c179edeb3e2abd0dd1da18bd1aa88ee98e4f8ee/include/cute/container/array_aligned.hpp#L40)就是一个带`CUTE_ALIGNAS`的数组）满足了目标类型的对齐，分配的字节数确实够`sizeof(SharedStorage)`，而且那块内存本来就是为了这个类型而存在的。缺了任何一条，它就是我上面说的UB。

第二类是为了迁就指令或API要求的操作数类型。DeepGEMM要把一次拷贝交给`cp.async`，就把整型指针重解释成`uint4*`（[sm100_sparse_mqa_logits_metadata.cuh:264](https://github.com/deepseek-ai/DeepGEMM/blob/09e7d8e7edfb12b84042526bff814844b2c1dbbf/deep_gemm/include/deep_gemm/scheduler/sm100_sparse_mqa_logits_metadata.cuh#L264)）；[sm100_bf16_mega_gate.cuh:314](https://github.com/deepseek-ai/DeepGEMM/blob/09e7d8e7edfb12b84042526bff814844b2c1dbbf/deep_gemm/include/deep_gemm/impls/sm100_bf16_mega_gate.cuh#L314)用`reinterpret_cast<float*>(&scores)[i]`把一个聚合类型当成float数组逐项累加。CUTLASS里最激进的是直接改TMA描述符的比特位——[copy_traits_sm90_tma.hpp:1048](https://github.com/NVIDIA/cutlass/blob/5c179edeb3e2abd0dd1da18bd1aa88ee98e4f8ee/include/cute/atom/copy_traits_sm90_tma.hpp#L1048)把`TmaDescriptor`当成`CUtensorMap*`传给驱动，紧接着[第1063行](https://github.com/NVIDIA/cutlass/blob/5c179edeb3e2abd0dd1da18bd1aa88ee98e4f8ee/include/cute/atom/copy_traits_sm90_tma.hpp#L1063)`reinterpret_cast<uint64_t*>(&tma_desc)[1] &= ~(1llu << 21);`手动清掉一位。同一个文件[第955行](https://github.com/NVIDIA/cutlass/blob/5c179edeb3e2abd0dd1da18bd1aa88ee98e4f8ee/include/cute/atom/copy_traits_sm90_tma.hpp#L955)是“指针转整数”的正当用途，因为指针没法按位与：

```cpp
assert((reinterpret_cast<uint64_t>(gmem_address) & 0b1111) == 0);  // Address must be 16B-aligned
```

`const_cast`少得多，而且几乎全是在适配别人的签名，正好对应上面“兼容只读形参漏写const的旧接口”那条。CUTLASS的[tensor_ref_planar_complex.h:191](https://github.com/NVIDIA/cutlass/blob/5c179edeb3e2abd0dd1da18bd1aa88ee98e4f8ee/include/cutlass/tensor_ref_planar_complex.h#L191)提供`non_const_ref()`，实现就是`const_cast<remove_const<Element>::type*>(ptr_)`，把只读的TensorRef还原成可写版本；[gemm_planar_complex.h:303](https://github.com/NVIDIA/cutlass/blob/5c179edeb3e2abd0dd1da18bd1aa88ee98e4f8ee/include/cutlass/gemm/kernel/gemm_planar_complex.h#L303)一串`const_cast<void*>(args.ptr_A_real)`同理。DeepGEMM整个库只有两处，都在[sm90_fp8_mqa_logits.hpp](https://github.com/deepseek-ai/DeepGEMM/blob/09e7d8e7edfb12b84042526bff814844b2c1dbbf/csrc/jit_kernels/impls/sm90_fp8_mqa_logits.hpp#L99)：第99行形参写的是`const int* indices_ptr`，而JIT launcher的参数表要的是非常量指针，第133行只能`const_cast<int*>(indices_ptr)`传下去——能这么写的前提正是底层tensor的数据本身不是const对象。

`static_cast`在这两个库里的用途也很有代表性：一是CRTP里把基类还原成派生类，[exmy_base.h:1034](https://github.com/NVIDIA/cutlass/blob/5c179edeb3e2abd0dd1da18bd1aa88ee98e4f8ee/include/cutlass/exmy_base.h#L1034)的`static_cast<Derived*>(this)->convert_from_float(x)`，编译期类型已知，零开销；二是显式指定整数宽度防止溢出，如[sm100_bf16_gemm_nt_with_add_norm_n1024_k2816.cuh:457](https://github.com/deepseek-ai/DeepGEMM/blob/09e7d8e7edfb12b84042526bff814844b2c1dbbf/deep_gemm/include/deep_gemm/experimental/sm100_bf16_gemm_nt_with_add_norm_n1024_k2816.cuh#L457)的`static_cast<uint64_t>(num_m_blocks) * (kNumNSlices * BLOCK_M)`；三是把窄化写明白而不让编译器隐式做，比如`block_q * num_heads * head_dim * static_cast<int>(q.element_size())`（[同文件第41行](https://github.com/deepseek-ai/DeepGEMM/blob/09e7d8e7edfb12b84042526bff814844b2c1dbbf/csrc/jit_kernels/impls/sm90_fp8_mqa_logits.hpp#L41)）。

最有信息量的其实是`dynamic_cast`的那两个0。一方面nvcc的device code根本不支持RTTI，`dynamic_cast`在kernel里写不出来；另一方面host侧也不用它，因为这两个库的“多态”全部由模板参数（`Element`、`TileShape`、`Schedule`）在编译期铺平，运行时类型判断没有用武之地。所以面试问到“什么时候该用`dynamic_cast`”，工程上的答案是：只在你必须在运行时判断一个真实多态类型的分支、且它不在热路径上时。顺带一提，DeepGEMM还会用`reinterpret_cast<void*>(&kernel<...>)`这种写法强迫编译器实例化模板kernel（[第62行](https://github.com/deepseek-ai/DeepGEMM/blob/09e7d8e7edfb12b84042526bff814844b2c1dbbf/csrc/jit_kernels/impls/sm90_fp8_mqa_logits.hpp#L62)）——严格说函数指针与对象指针互转是implementation-defined的，这正是它该用`reinterpret_cast`而不是`static_cast`的原因：意图就是“我知道我在钻标准的空子”。

# 内存分配
常见的内存分配是在栈或者堆上。注意一个程序运行时被分配的栈大小一般是8MB（这是由操作系统、编译器和运行时的设置决定的）。

内存分配的问题一般是围绕堆上的内存，因为栈上的内存有自动分配和释放的特点。

分配和释放内存常用的是```malloc/free```和```new/delete```两组关键字，前者继承自C语言。

一些我偶尔会忘记的细节：
```cpp
// 1. delete[]的使用
int* array = new int[100]; // array是整数指针，但堆上分配了100个整数的内存
delete[] array; // delete带上[]以表明释放的是整个数组的内存，此处用delete array会UB

// 2. new与malloc失败的处理
try { // new的失败会触发exception，所以应该用try/catch来处理
    int* p = new int[1000000000000];
} catch (const std::bad_alloc& e) {
    std::cerr << "Allocation failed: " << e.what() << '\n';
}

int* p = (int*)malloc(sizeof(int) * 1000000000000);
if (!p) { // malloc的失败只会返回nullptr
    std::cerr << "malloc failed\n";
}
```

## ```new```与```malloc```有什么区别
这个应该算较为经典的八股题。主要区别如下：
1. ```new```会调用构造函数，```malloc```不会。
2. ```malloc```失败时会返回```nullptr```，```new```失败时会产生```exception```。
3. ```malloc```返回的是```void*```，需要显式类型转换。
4. 传参不同，```malloc```需要计算字节大小，而```new[]```只需要提供数量。

## C++程序的内存布局
这个除了栈和堆之外应该需要清楚其他内存区域的存在以及功能。通常的模型是栈在高地址，从高向低增长。
1. 堆：由```new/malloc```分配的内存。生命周期由程序员控制，空间大但分配速度慢，容易产生内存泄漏。
2. 栈：存放局部变量、函数参数等。由编译器自动管理，效率高，但空间有限。函数结束自动释放。
3. 全局/静态存储区：存放全局变量、静态变量（包括```static```局部变量）。在程序开始时分配，结束时释放。其中包含一个```data```段（已初始化的全局/静态变量）和一个```bss```段（未初始化的全局/静态变量）。
4. 常量存储区：存放字符串常量和其他常量。通常只读。
5. 代码区：存放程序的二进制代码（函数体）。

## 内存泄漏，悬空指针，野指针和双重释放
主要是定义需要记住：
1. 内存泄漏：程序中已动态分配的堆内存由于某种原因未能被释放，导致系统内存的浪费，最终可能耗尽系统内存。经典的就是调用了```new```没有调用```delete```。
2. 悬空指针：指针指向的内存已被释放，但指针本身仍然存在。例如```int* p = new int(10); delete p;```
3. 野指针：未初始化的指针。它指向随机的内存地址。
4. 双重释放：对同一块堆内存进行了两次或多次```delete```操作，这会导致UB。

## placement new、重载 operator new 与内存池
`new T(args)` 其实做了两件事：先调 `operator new(size)` 要到一块原始内存，再在这块内存上构造 `T`。`placement new`（头文件`<new>`）就是把第二步单独拿出来：

```cpp
alignas(Resource) unsigned char buf[sizeof(Resource) * 2];
Resource* r = new (buf) Resource();   // 不分配内存，只在 buf 上跑构造函数
r->~Resource();                       // 必须自己调析构，delete 是不对的（那会去 free 一块栈内存）
```

对应的三条实测注意事项：析构要逆序手工调用；`buf` 必须满足目标的对齐（用`alignas`，这也是我前面`reinterpret_cast`那段强调对齐的原因）；对象数组版本很麻烦，因为`new T[n]`要在数组前面藏一个元素个数的 cookie，placement 时无法保证这块空间存在。

它存在的意义就是**把“内存从哪来”和“对象怎么建”解耦**。`vector`的`capacity()`大于`size()`那段空间就是靠它实现的——内存已经分配但对象还没构造，`push_back`只是在已有内存上调一次构造函数；也正因此，`reserve`不会初始化元素，而`resize`会。

`operator new` / `operator delete` 本身也是可以重载的（类成员版本或全局版本），这是把容器/对象接到自己分配器的正规做法：

```cpp
class PoolObject {
public:
    static void* operator new(size_t n);        // 从池里拿，不碰 malloc
    static void  operator delete(void* p) noexcept;
    static void* operator new[](size_t n) = delete;   // 禁止数组形式，避免 cookie 问题
};
```

配合 placement new，一个最小内存池长这样（实测能正常构造三个对象、按序析构、全程没有`malloc`）：

```cpp
struct Pool {
    alignas(16) unsigned char buf[4 * sizeof(Square)];
    size_t next = 0;
    void* alloc(size_t n) {                       // 单调递增分配，回收靠逐个析构
        if (next + n > sizeof buf) return nullptr;
        void* p = buf + next; next += n; return p;
    }
};
Pool pool;
for (int i = 0; i < 3; i++) {
    Square* sp = new (pool.alloc(sizeof(Square))) Square(double(i + 1));
    std::unique_ptr<Square, void(*)(Square*)> guard(sp, [](Square* p){ p->~Square(); });
}   // guard 析构时只调析构函数，内存仍留在池里复用
```

顺带三种`new`的形态要能分清：plain`new`失败抛`std::bad_alloc`；`new(std::nothrow) T`失败返回`nullptr`；`new (ptr) T`不做任何分配。还有一个容易漏的点：`new`这条路上可以装一个失败重试钩子`std::set_new_handler`（分配失败时先调它，它可以选择释放缓存再让`new`重试，或者直接`abort`），而C语言的`malloc`没有标准规定的对应机制——这又是`new`比`malloc`“多做了一层”的地方。

# RAII与智能指针
RAII全称是Resource Acquisition Is Initialization，“资源获取即初始化”。核心思想是在构造函数中完成对资源的获取，在析构函数中完成对资源的释放，这样就不用显示地调用```new/delete```。

一个经典的RAII例子：
```cpp
#include <fstream> 
#include <string>

void someFunction() {
    std::ifstream file("data.txt"); // 获取资源，在构造函数中打开文件

    std::string line;
    while (std::getline(file, line)) {
        // ... 处理每一行 ...
    }

    // 释放资源，不需要手动调用file.close()!
} // 当file对象离开作用域时，它的析构函数会自动被调用，析构函数内部会关闭文件。
```

智能指针主要在```<memory>```头文件中。智能指针有以下几种：
1. ```unique_ptr```：独占所有权，同一时间只能有一个指针指向一个对象(可以是指向一个变量的指针也可以是指向一个```new[]```动态分配的数组)。禁止拷贝，允许移动。
2. ```shared_ptr```：共享所有权。通过引用计数来管理生命周期。当最后一个```shared_ptr```被销毁时，对象才会被释放。允许拷贝。
3. ```weak_ptr```：对```shared_ptr```管理对象的弱引用。用于解决```shared_ptr```的循环引用问题。不增加引用计数，不拥有对象的所有权。需要通过```lock()```方法获取一个临时的```shared_ptr```来访问对象。

一些使用智能指针的代码片段：
```cpp
std::unique_ptr<MyClass> ptr1 = std::make_unique<MyClass>(42);
ptr1->print();

std::unique_ptr<MyClass> ptr2 = std::move(ptr1); // 转移所有权，只能移动
ptr2->print();

std::shared_ptr<Resource> ptr1 = std::make_shared<Resource>();
{
    // 共享所有权
    std::shared_ptr<Resource> ptr2 = ptr1;
    ptr2->use();
}
ptr1->use();

class Node {
public:
    std::string name;
    std::shared_ptr<Node> next;
    std::weak_ptr<Node> prev;  // 使用 weak_ptr 避免循环引用
    
    Node(const std::string& n) : name(n) {
        std::cout << "Node " << name << " created\n";
    }
    
    ~Node() {
        std::cout << "Node " << name << " destroyed\n";
    }
};

auto node1 = std::make_shared<Node>("A");
auto node2 = std::make_shared<Node>("B");

// 建立双向链接
node1->next = node2;
node2->prev = node1;  // weak_ptr 不会增加引用计数

// 访问 weak_ptr需要使用lock()
if (auto shared_prev = node2->prev.lock()) {
    std::cout << "Previous node: " << shared_prev->name << std::endl;
}
```

# 异常与异常安全
异常安全讲的是“抛出异常之后，我的对象和容器还成立吗”，它和RAII是一套东西：RAII保证不泄漏，异常安全保证状态一致。

## 三个等级
1. **no-throw（`noexcept`）**：操作绝不抛出。`swap`、移动构造（写得好就该是）、`vector::pop_back`、析构函数属于这一类。
2. **strong guarantee**：操作要么完全成功，要么像没发生过一样，对象回到调用前的状态。`vector`/`string`的插入、`map::insert`、`std::swap`（对noexcept类型）是strong。
3. **basic guarantee**：失败了对象仍然是合法可析构的状态，只是值不确定（不泄漏、不悬垂）。大多数复杂操作只能给到这个。
4. 无保证：允许对象坏掉——标准库里几乎没有这样的容器操作。

strong的实现手法很固定：**先在临时对象上把可能失败的事情做完，再用一个noexcept的操作换进去**。`vector`扩容就是这个套路——新缓冲里逐个构造，成功才把三根指针换过来。我实测过这条：让元素的拷贝构造在第3次调用时抛`bad_alloc`，原本`1 2 3 4`的`vector`在`push_back`抛出后仍然是`1 2 3 4`，`size()`没变：

```cpp
struct Elem { int v; static int budget;
    Elem(const Elem& o):v(o.v){ if (--budget < 0) throw std::bad_alloc(); } };
std::vector<Elem> v; /* 塞 4 个，capacity==size==4 */
Elem::budget = 2;              // 扩容要搬 4 个，第 3 个必然抛
try { v.push_back(5); } catch (const std::bad_alloc&) {}
// v.size()==4 且 v[0].v==1、v[3].v==4 —— strong guarantee 兑现了
```

赋值运算符里最常用的是copy-and-swap，它一次性把自赋值、异常安全和复用拷贝逻辑都解决：

```cpp
String& operator=(String other) noexcept {   // 传值：拷贝在这一步完成，失败就还没动 this
    swap(*this, other);                       // 只做 noexcept 的指针交换
    return *this;                             // other 出作用域，带走旧资源
}
```

注意C++11之后这个写法的参数最好别再加`const`——按值传参配合移动赋值才是正解，而且`noexcept`让调用方可以选择走移动。

## 抛出时会发生什么
异常抛出即栈展开（stack unwinding）：沿调用链逐层退出作用域，按构造的**逆序**调用局部对象的析构函数，找不到匹配的`catch`就`std::terminate`。清理完全依赖析构函数，这就是“不用异常安全写法就必须用RAII”的原因。

构造函数里抛出时，**已经完成构造的成员会被逆序析构**，内存会通过`operator delete`归还，但**对象自身的析构函数不会被调用**（因为它从没“存在”过）。实测输出正是这个顺序：

```cpp
struct Half { Member a{"a"}, b{"b"};   // 构造顺序 a, b
    Half(){ throw std::runtime_error("boom"); } };
// 实测：构造 a → 构造 b → 进入函数体抛异常 → 析构 b → 析构 a
```

反过来，析构函数**不要**抛，而且C++11起析构默认就是`noexcept`，所以在析构里抛异常等于直接要terminate。我用一个`~Boom(){ throw 1; }`实测过：前面的代码正常跑完，离开作用域时进程被`libc++abi: terminating due to uncaught exception`打断，退出码134（SIGABRT）。真要在清理路径上报错，只能内部`catch(...)`吞掉并记日志，或者把错误塞进状态里让调用方检查。

其他几个细节：

* `catch`要按`const&`抓，按值抓会切片成基类、丢掉派生类信息；重抛用`throw;`（保留原始异常对象和栈信息），`throw e;`会把起点改成这里。
* 想在多层之间保留“在哪一步失败”，用`std::throw_with_nested` / `std::nested_exception`；要跨线程搬运异常，用`std::exception_ptr` + `std::rethrow_exception`（`std::future::get()`内部就是这么把 worker 线程的异常送到主线程的）。
* `noexcept`是接口的一部分：它决定`vector`扩容走移动还是拷贝（我实测过，移动构造不标`noexcept`时，扩容老实退化成逐个拷贝），也是`static_assert(noexcept(f()))`能检查的东西。

## 那为什么工程里常常不用异常
现代的unwinding是零成本模型（table-based）：不抛的时候几乎不产生指令开销，代价全在真正抛出时（查表、展开、析构）。但它的代价是**不可预测**，而且`throw`在GPU device code 里根本没有意义。这解释了另一个可统计的事实：CUTLASS和DeepGEMM的源码目录里`throw`一共只出现2次，错误处理靠`cutlass::Status`这种枚举返回码（[cutlass.h:47](https://github.com/NVIDIA/cutlass/blob/5c179edeb3e2abd0dd1da18bd1aa88ee98e4f8ee/include/cutlass/cutlass.h#L47)的`kErrorMisalignedOperand`之类）。所以面试时的合理答案是：业务层用异常（能把错误处理从正常路径里剥离），性能关键的库和内核/驱动/GPU侧用返回码或`std::optional`/`std::expected`（C++23）。

# 类与结构
类(class)和结构(struct)的区别仅在于默认访问权限。类和结构在语言特性支持上是完全一致的，包括模板、虚函数、继承等所有面向对象特性。二者在编译时被视作相同的。

类和结构有些很八股的题，比如我曾被问到过一个空的类对象占内存大小是多少，当时傻乎乎回答0，其实是1字节。

## 函数重载、重写和隐藏
重载(overload)指的是在同一作用域内，函数名相同但参数列表不同。本质上是由编译器通过名字修饰(name mangling)来实现的，它会根据函数名和参数列表生成一个唯一的内部名称，因此对于编译器而言它们完全是不同的函数。

另外，有一个叫符号表(symbol table)的概念，这是编译器用于内部维护，以及会导出到object file和executable的。例如如果写了多个名为`display`的函数，且传参不同，则可以编译一个object file并用`nm`命令查看，可以看到编译器内部对`display`函数的不同命名。这里的`T`指的是`Text section`，代码段。

```
0000000000000110 T __Z7displayd
0000000000000000 T __Z7displayi
0000000000000154 T __Z7displayid
```

一个值得注意的点是：不会存在两个函数仅返回值类型不同而其他全部相同（这是不允许的）。

重写(override)指的是在子类中重写父类里的相同函数（同名，同参数，同返回值），且该父类函数**必须是虚函数**，而子类的函数重写后**默认也是虚函数**。虚函数只能是非静态的函数，这是因为重写需要利用虚函数表实现，是一个运行时多态的过程，然而静态的函数不会经历这一步骤，故此不能是虚函数。

虚函数用```virtual```关键字声明，用于实现运行时的多态。其底层原理是编译器会对每个带有虚函数的类构造```vtable```虚函数表，每个该类的对象都会包含一个隐藏的指针```vptr```，指向其所属类的虚函数表。这里一个经常问的问题是“虚函数表是每个类独有还是每个对象独有？”应该是每个类。

派生类重写虚函数时函数的签名应该与基类的虚函数一致，并在定义处加```override```关键字。例如：

```cpp
class Parent {
public:
    virtual void func() {
        std::cout << "parent function\n";
    }
};

class Child : public Parent {
    void func() override {
        std::cout << "child function\n";
    }
};
```

隐藏(hiding/shadowing)指的是子类声明与父类同名的函数，则父类中所有该名字的函数**都会被隐藏**。这个现象的原因是局部作用域，名字查找并不按照对象内存布局走，而是根据作用域逐级查找。编译器首先在本层进行名字查找，查找到的结果再进行重载分析，因此看不到父类的情况，导致父类的函数被隐藏。

```cpp
class Parent {
public:
    void f(int) {}
    void f(double) {}
};

class Child : public Parent {
public:
    void f(char) {}
};

Child c;
c.f(1);  // 报错：no matching function for call to 'Child::f(int)'
```

假如想要解决这个问题，例如子类中仅定义了`char`的处理，而希望保留父类中对`int`和`double`的处理。可以考虑在子类中加入一行`using Parent::f;`。

## 纯虚函数和抽象类
在虚函数声明后面加`= 0`就把它变成了纯虚函数(pure virtual function)，用来强制派生类提供自己的实现。包含至少一个**纯虚函数**的类就成为抽象类，抽象类不能创建对象。

容易混淆的两点：一是“纯虚”和“没有实现”并不等价——纯虚函数是可以有函数体的（通常定义在类外），派生类还能通过`Animal::speak()`这样的限定名显式调用它来复用公共部分；二是反过来，一个类只要有任何纯虚函数没被派生类覆盖，它就仍然是抽象类。

纯虚函数示例：

```cpp
class Animal {
public:
    virtual void speak() const = 0; // 纯虚函数
};

class Dog : public Animal {
public:
    void speak() const override {
        std::cout << "woof woof!" << std::endl;
    }
};
```

## 虚析构函数
“基类析构函数为什么要写成`virtual`”几乎是多态必答的第二问，答案的根源是：**用基类指针`delete`一个派生类对象时，如果析构不是虚的，就只会调用基类的析构函数**，这本身是UB。实测结果就是这样：

```cpp
struct Base { ~Base(){ puts("~Base (非虚)"); } };
struct Derived : Base { int* leak = new int[16]; ~Derived(){ puts("~Derived"); delete[] leak; } };
Base* p = new Derived(); delete p;   // 只打印 ~Base，leak 那块内存永久泄漏
```

加上`virtual ~Base()`之后，输出变成`~VD body`再`~VB`——先派生后基类，顺序正确，资源回收完成。

围绕它有几个高频追问，都能从虚函数机制本身推出来：

1. **析构函数里调用虚函数，会解析到哪一层？** 到**当前这一层**。因为构造和析构期间对象的动态类型被视作正在构造/析构的那个类（vptr在每一层构造函数执行前被改成本类的表），所以在基类析构里调虚函数不会跑到已经析构完的派生类实现去。实测：`~Probe()`里调`who()`，打印的是`-> Base::who`而不是`Derived::who`。同理，构造函数里调虚函数也不会派发到派生类。
2. **纯虚析构函数必须有函数体。** `virtual ~A() = 0;`是合法的（想让类抽象又必须让它可析构时用），但派生类的析构一定要调用基类析构，所以链接期就要那个定义。实测：只声明不定义会直接报`Undefined symbols for architecture arm64`，补一行`A::~A() {}`才链接通过——放类内`virtual ~A() {}`也可以，但那就不是纯虚了。
3. **什么时候不需要虚析构。** 类根本不打算被继承、或者设计上不允许基类指针持有对象（`final`类、值语义的`std::string`/容器/`complex`、以及CRTP基类）。给不该有多态的类加`virtual`会让`sizeof`多出一个`vptr`，还可能把移动构造挤成非平凡，代价是实打实的。
4. **智能指针是个例外。** `shared_ptr`的删除器是构造时擦除类型存进控制块的，所以`shared_ptr<Base>`指向`Derived`时，即使`Base`的析构不是虚的，也会正确调用`~Derived`（实测输出`~Derived: 释放自己的资源`然后`~Base`）。而`unique_ptr<Base>`用的是`delete (Base*)p`，照样漏。也就是说“交给`shared_ptr`管理”不能替代“该有虚析构就要有”，只是恰好绕过了这条UB。

## 虚继承
虚继承是C++中为了解决多重继承时的菱形继承问题（Diamond Problem）而引入的一种机制。

举例：
```cpp
#include <iostream>
using namespace std;

class Base {
public:
    int data;
};

// 普通继承
class Derived1 : public Base { };
class Derived2 : public Base { };

// 多重继承，导致菱形问题
class Diamond : public Derived1, public Derived2 { };

int main() {
    Diamond d;
    d.data = 10; // 运行时错误！不知道是来自 Derived1 还是 Derived2 的 data

    d.Derived1::data = 20; // 需要明确指定路径
    d.Derived2::data = 30; 

    cout << d.Derived1::data << endl; // 输出 20
    cout << d.Derived2::data << endl; // 输出 30

    return 0;
}
```

虚继承通过使用virtual关键字，确保在菱形继承结构中，虚基类（Base）在最终的派生类中只有一个共享的实例。

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    int data;
};

// 使用虚继承
class Derived1 : virtual public Base { }; // 关键字 virtual 在 public 前后都可以
class Derived2 : virtual public Base { };

// 同样的多重继承
class Diamond : public Derived1, public Derived2 { };

int main() {
    Diamond d;
    d.data = 100; // 正确！没有歧义了

    d.Derived1::data = 200;
    d.Derived2::data = 300;

    cout << d.Derived1::data << endl; // 输出 300
    cout << d.Derived2::data << endl; // 输出 300
    cout << d.data << endl;           // 输出 300
    // 它们现在是同一个变量！

    return 0;
}
```

虚继承的实现通常依赖于一个叫做虚基类表指针的机制。当一个类通过虚继承方式派生自一个基类时，编译器会为这个派生类添加一个隐藏的指针成员（通常是vbptr,Virtual Base Table Pointer），这个指针指向一个虚基类表，表中记录了该派生类对象到其虚基类子对象位置的偏移量。

在构造一个最终派生类（如例子中的```Diamond```）的对象时，构造过程会特别处理，首先，直接构造最顶层的虚基类（例子里的```Base```）部分，然后，按照继承顺序构造中间的派生类（例子中的```Derived1```, ```Derived2```）。它们的构造函数会知道如何通过vbptr来定位到已经构造好的、共享的虚基类部分，而不是自己去构造一个新的```Base```。最后，构造最终的派生类自身（例子中的```Diamond```）。

内存对比如下（用 clang / Itanium ABI 实测上面两段代码的偏移：每个子对象内部基类部分排在派生类自有成员之前，所以`Derived1::Base`紧挨着`Derived1`；而`Diamond`自己的成员在所有基类子对象之后，本例没有成员）：

```
普通继承: sizeof == 8
| Derived1::Base | Derived1 | Derived2::Base | Derived2 |
  偏移 0                      偏移 4
  ^                           ^
  |                           |
  两份独立的 Base::data，互不相干（各 4 字节）

虚继承: sizeof == 24
| Derived1 | Derived2 | Diamond成员 | Shared Base |
  偏移 0     偏移 8     (本例无)      偏移 16
  └vbptr┘   └vbptr┘                  ^
                                     |
        两个派生类各存一个 vbptr，靠偏移定位到同一份 Base
```

虚基类被挪到了对象末尾，这是因为它要能被更多层的派生类继续共享，位置必须由最终派生类决定；代价是每个虚派生类都要多存一个 vbptr，所以上面的例子里`sizeof`从 8 涨到了 24。

题外话：Python对多重继承的处理(MRO, Method Resolution Order)运用的是一种叫C3线性化的算法来强制对类的方法进行先后排序以消除C++中这样的潜在的运行时错误。我在准备八股时偶然从AI口中听说这个Python与C++的不同，于是好奇心驱使下两种都了解了一下，随后我曾问过许多同专业的朋友，都不知道虚继承，谁想到几天后面试某国内量化头部私募，C++八股的第二个问的就是虚继承。。。我其实挺好奇这种虚继承在现实项目中具体有多广泛的运用。

## 类在内存中的大小
有一类特别的题目是问在某些极端情形下`class`在内存中所占的字节数。

例如一个空的类，由于任何`object`都需要至少有一个地址，所以一个空的类也占一字节。
```cpp
class A {} // sizeof(A) == 1
```

一个空的类，但是有一个函数，这个成员函数。由于函数的实现是存在代码段，所以这种情况下`class`的大小仍然是1字节。
```cpp
class A {
    public:
    int Add (int a, int b) {return a+b;} // sizeof(A) == 1 
}
```

下面例子里一个有多个数据的类，由于alignment作用，会是8字节。
```cpp
class A {
    int a;
    char b;
} // sizeof(A) == 8
```

一个仅有虚函数的类，需要存一个指向虚函数表的`vptr`，因此在64位系统下是8字节。
```cpp
class A {
    virtual void fA() {}
    virtual int fB() {}
} // sizeof(A) == 8
```

一个继承的类，若自身没有数据，则是与父类一个大小。两个父类时，会是两个父类大小之和。
```cpp
class Base {};
class Derived : public Base {}; // sizeof(Derived) == 1

class A {};
class B {};
class C : public A, public B {}; // sizeof(C) == 1
```

# static 与 inline
这两个关键字被问得最多，不是因为难，而是因为`static`同时管着**生命周期、链接性、存储位置**三件事，而`inline`的本意根本不是“内联”。

## static 的四层含义
1. **命名空间/文件作用域的变量或函数**：内部链接，每个翻译单元各自一份，不导出到符号表给别人用。我拿两个`.cpp`实测过，静态函数的符号是小写`t`开头的局部符号，且修饰名里带`L`（local）：`t __ZL6helperv`，而普通函数是大写`T`的`__Z3dupv`。这就是“在`.cpp`里给只在本文件用的函数加`static`（或者匿名命名空间）”的理由：避免符号冲突，也让编译器知道没有外部引用可以更激进地优化。
2. **函数内的局部`static`**：生命周期贯穿整个程序，但**初始化发生在第一次执行到这一行时**（惰性初始化），离开作用域不销毁。C++11起标准保证这个初始化是原子的——多线程并发首次访问只会有一个线程执行构造，其余线程阻塞等待。实测8个线程同时首次访问，构造函数只跑了1次。这正是Meyers单例的写法：

```cpp
Slow& instance() { static Slow s; return s; }   // 线程安全，不需要双检锁
```

也就是说，C++11之后面试里的“双检锁单例怎么写”，正确答案是**别写双检锁**，用上面的magic static；真要手写DCLP，那必须用`std::atomic`配合acquire/release（`new`的指针赋值和对象构造是两件事，普通指针会被重排）。

3. **类的静态数据成员**：属于类而不属于对象，所有对象共享一份，存在全局/静态区，**不计入`sizeof(类)`**。它必须有且仅有一处定义，否则链接期报`Undefined symbols`（实测）；`static const int`这类整型常量表达式可以类内初始化，但一旦被ODR-use（比如取地址）仍需类外定义。C++17的`inline static int count = 3;`彻底解决了这个样板代码。
4. **类的静态成员函数**：没有`this`，只能访问静态成员，因此**不能是`virtual`**（虚函数依赖`this`找vptr）、不能被`const`修饰、不能在类内用它做CRTP之外的多态分发。它可以被`using`继承下来，也能作为函数指针传给`thread`/回调接口，这通常是选它的唯一原因。

## inline 的真正含义
`inline`首先是**链接性和ODR层面的承诺**：“这个东西允许多个翻译单元有一份完全相同的定义，链接器请合并”。内联只是它附带的一个建议，编译器完全可以无视。

* 实测：头文件里直接写`void shared(){}`，被三个`.cpp`include后链接报`2 duplicate symbols`；把定义改成`inline void shared(){}`再链接就通过并且正常运行，三份定义被合并成一个符号。这就是把函数定义写进头文件时必须有`inline`的原因。
* 反过来，**只在`.cpp`里写`inline`没有任何意义**：`inline`管的是“同一份定义出现多次时链接器要合并”，它不会把函数体送到别的翻译单元去。只有这个`.cpp`看得见定义，别处谈不上内联；更实际的问题是它连符号都不给你——实测把`inline int twice(int){...}`单独写进`b.cpp`（本文件内没有调用它），编出来的目标文件里`nm -g`是空的，另一个`.cpp`只声明就调用，链接直接报`Undefined symbols: "twice(int)"`。要么把定义挪回头文件，要么就别加`inline`。
* 类内直接定义的成员函数、模板函数都**隐式具有inline性质**，这就是模板能全放头文件、`struct`里随手写的`void f(){}`不会被重复定义的原因。
* `inline`函数里的`static`局部变量，在所有翻译单元合并之后只有**一份**。实测头文件里`inline int counter(){ static int c=0; return ++c; }`被两个`.cpp`分别调用两次，输出是连续的1、2、3、4，不是每个文件各自的1、2。
* `inline`和虚函数可以共存：函数体可以被内联，但前提是编译器能确定动态类型（devirtualization，典型情形是对象就在本地构造、`final`、或整个继承层次可见）。所以“虚函数不能被内联”这个说法是错的，准确版本是“运行时多态分发点上的虚调用无法内联”。

## 顺带相关的几个
`inline namespace`（版本管理，符号自动抬升到外层命名空间，用于ABI平滑升级）、`extern "C"`（关掉名字修饰，让C++函数能被C的头文件声明和链接，回调接口、绑定Python/Go都要它——实测加了`extern "C"`后符号从`__Z9cpp_stylev`这种修饰名变成`_c_style`这种C名字）、以及`static`和`extern`在头文件里是两种相反的意图：一个把自己藏起来，一个把定义交给链接器解析。

# 模版

模版声明时```template```后面可以是```class```也可以是```typename```，前者比后者更早被引入C++。举个混用的例子：

```cpp
template<typename T, class U>  
class Example {
private:
    T value1;
    U value2;
    
public:
    Example(T v1, U v2) : value1(v1), value2(v2) {}
    
    T getFirst() { return value1; }
    U getSecond() { return value2; }
    
    void print() {
        std::cout << "Values: " << value1 << ", " << value2 << std::endl;
    }
};
```

## 隐式显式实例化
只需要使用模板，编译器就会在需要的时候，自动生成对应类型的代码，这就是隐式实例化(implicit instantiation)。显式实例化(explicit instantiation)则是告诉编译器“在此处为这个特定的类型生成模板代码”。显式实例化可以显式控制实例化的位置，解决一些多个文件引用同名函数可能存在的冲突。

显式实例化就是一行声明，不会有具体的实现（实现交给编译器），例如：

```cpp
template class MyClass<int>;
template int add<int>(int, int);
```

## 全特化偏特化
特化(specialization)为特定的类型提供一个与通用模板完全不同的实现。应用场景是当需要对一个模版写一个针对某数据类型特殊的实现时。

以下例子展示了函数和类的全特化：

```cpp
template <typename T>
void print(T x) {
    cout << "Generic: " << x << endl;
}

template <>
void print<string>(string x) {
    cout << "String: " << x << endl;
}

template <typename T>
struct Box {
    void show() { cout << "Generic Box\n"; }
};

template <>
struct Box<int> {
    void show() { cout << "Int Box\n"; }
};
```

偏特化(partial specialization)则是仅```template class```有的，它的应用场景是类包含多个模版时，可以特化其中部分的元素并保持其余的为模版。例如：

```cpp
// 类的模版可以偏特化，因为类不能重载
template <typename T1, typename T2>
struct Pair {
    void show() { cout << "Generic Pair\n"; }
};

template <typename T> 
struct Pair<T, int> { // 保留了第一项为模版，而第二项特化成了int
    void show() { cout << "Second is int\n"; }
};

// 函数中没有偏特化，因为函数重载已经实现了该功能！下方为函数重载
template <typename T1, typename T2>
void foo(T1 a, T2 b) { cout << "Generic\n"; }

template <typename T1>
void foo(T1 a, int b) { cout << "T2 is int\n"; }
```

## CRTP：把派生类当模板参数
Curiously Recurring Template Pattern，写法是基类拿派生类做自己的模板参数，从而在编译期“知道”自己真正的子类型：

```cpp
template <class Derived> struct Shape {
    double area() const { return static_cast<const Derived*>(this)->area_impl(); }  // 静态向下转换
};
struct Square : Shape<Square> { double s; explicit Square(double x):s(x){} double area_impl() const { return s*s; } };
struct Circle : Shape<Circle> { double r; explicit Circle(double x):r(x){} double area_impl() const { return 3.14159265358979*r*r; } };
```

实测`print(Square(3.0))`得到9.00、`print(Circle(2.0))`得到12.57，而`sizeof(Square)==8`——**只有一个`double`，没有任何`vptr`**。这就是它存在的意义：想要“同一份基类代码 + 各自不同的实现”，但不想付虚表间接跳、也想要编译器能内联。写`template <class T> void print(const Shape<T>&)`时靠模板参数分发，连基类指针都不需要。

现实中它出现在很多地方：

* `std::enable_shared_from_this<T>`就是CRTP，基类需要一个指向自己派生对象控制块的弱引用（这正好解释了为什么`shared_ptr`能在没有虚析构的情况下正确析构派生对象——控制块是在`make_shared<Derived>`那一刻记住类型的）。
* CUTLASS里大量数值类型用`static_cast<Derived*>(this)->convert_from_float(x)`做实现复用（[exmy_base.h:1034](https://github.com/NVIDIA/cutlass/blob/5c179edeb3e2abd0dd1da18bd1aa88ee98e4f8ee/include/cutlass/exmy_base.h#L1034)），也就是我前面`static_cast`用例里那条。
* 运算符复用（`boost::operators`那类）、单位/句柄类型、以及“基类提供算法骨架、派生类提供钩子”的策略类。

代价也要说清：它不是运行时多态，所以不能把一堆`Shape*`放进同一个`vector`（真要混合就得再加一层类型擦除）；基类要能访问派生类的实现，通常得靠约定公开接口或者`friend`；每个实例化都生成一份代码，模板报错也难读。

## type_traits 与类型分类
C++把“这个类型能不能按字节搬”拆成了几层，判断依据是`<type_traits>`里的谓词（下面三行是我实测的结论）：

```cpp
struct Trivial    { int a; double b; };                              // 纯数据
struct NotTrivial { int* p; NotTrivial():p(new int){} ~NotTrivial(){ delete p; } };
struct WithVirt   { virtual void f() {} int x; };
```

| | `is_trivially_copyable` | `is_standard_layout` | `is_pod` | `is_trivially_destructible` |
| --- | --- | --- | --- | --- |
| `Trivial` | 1 | 1 | 1 | 1 |
| `NotTrivial` | 0 | 1 | 0 | 0 |
| `WithVirt` | 0 | 0 | 0 | 1 |

它们各自管着一件事，而且直接决定前面几节的合法性边界：

1. **`is_trivially_copyable`**：能不能用`memcpy`/按字节拷贝来复制对象。不满足的话，`memcpy`一个带裸指针、自定义拷贝构造的对象就是浅拷贝事故（`NotTrivial`就是这种）。序列化、跨线程传POD结构、把数据塞进`void*`参数都靠这条。
2. **`is_standard_layout`**：能否假定成员的相对布局按声明顺序排布（`offsetof`只在standard layout类型上是良好定义的）。带虚函数的类因为有隐藏的`vptr`，直接不满足——这也是为什么不能把一个`polymorphic`对象`reinterpret_cast`成别的结构去读成员。
3. **`is_trivially_destructible`**：能不能直接`free`/回收内存而不调析构。写内存池时这是硬要求，否则`placement new`出来的对象需要显式`p->~T()`（我前面那个池的例子就是靠自定义deleter手工调析构）。
4. `is_pod`（C++20起已废弃，拆成`is_trivial`+`is_standard_layout`）是过去对“能安全memcpy”的粗略说法。

用法上一般是配`static_assert`做编译期检查，而不是运行时判断：

```cpp
template <class T> void serialize(const T& v) {
    static_assert(std::is_trivially_copyable_v<T>, "serialize 只接受可按字节拷贝的类型");
    std::memcpy(out, &v, sizeof(T));
}
```

常用的还有`is_same_v`/`is_base_of_v`/`conditional_t`/`enable_if_t`/`decay_t`/`remove_reference_t`这一批。C++20之后`concepts`（`template <std::trivially_copyable T>`）是这套写法的正式替代品，报错信息也干净得多。

值得一提的是GPU这边对它的依赖特别直接：kernel的参数是**按值拷贝**进参数空间的，所以传进kernel的东西必须trivially copyable；TMA描述符、`SharedStorage`这类结构也是先保证对齐和平凡性，才敢做`reinterpret_cast`和`memcpy`。

# 左值右值
需要注意的是```lvalue```和```rvalue```的l与r并不直接代表left和right。```lavlue = locator value```，```rvalue = read value```。

一个浅显的理解是左值是可以获得其内存地址值的。

对左值右值的理解需要涉及一些其他的(Value Categories)概念：
1. ```glvalue``` 泛左值：包括传统的左值和将亡值。它们一般有名字，可以确定一个对象或函数。
2. ```prvalue``` 纯右值：就是传统意义上的右值。
3. ```xvalue``` 将亡值：Expring Value, 它是C++11引入的新概念。它代表一个生命周期即将结束、其资源可以被“移动”走的对象。它同时具有左值和右值的部分特性。它是“可以被重用的左值”。通常通过```std::move```转换而来，或者是一个返回右值引用的函数调用。  
4. ```lvalue``` 左值：定位值，有持久状态、有名字、可以取地址的。
5. ```rvalue``` 右值：临时值，一个临时的、短暂的、没有名字、不能被取地址的“值”。C++11之后，右值包括了纯右值和将亡值。

一些例子：
```cpp
// 左值
++i; // 可以写 (++i) = 10; 会将10赋值给i
int x = 5; // x是左值

// 右值
5;
int y = x + 1; // x + 1是右值
```

一个宏观的理解：互斥的基本类别是```lvalue```、```xvalue```、```prvalue```三种，每个表达式必居其一；```glvalue```和```rvalue```是覆盖它们的两个集合，```xvalue```同时属于两边（这也正是上面说“右值包括纯右值和将亡值”的含义）：

```
        expression
       /      |      \
   lvalue   xvalue   prvalue

   glvalue = lvalue ∪ xvalue   （有身份，能确定一个对象）
   rvalue  = xvalue ∪ prvalue  （资源可以被移动走）
```

## 左值引用
即传统的C++“引用”。用的是```&```符号。特点是引用的值必须被初始化，且一旦绑定就不能再指向其他对象。需要注意的是```const &```可以绑定右值。这是因为“只读”操作不会破坏右值的临时性。

一些简单的例子：
```cpp
int a = 5;
int &ref_a = a; // 左值引用指向左值，编译通过
int &ref_a = 5; // 左值引用指向了右值，会编译失败!!
const int &ref_a = 5;  // const的引用是可以对右值的，因为const左值引用不会修改指向值
```

## 右值引用
右值引用是C++11引入的，用```&&```表示。指的是一个即将被销毁的对象的别名。它“接管”了该临时对象的资源。主要用来延长临时对象的生命周期，或者“窃取”其资源。只能绑定到右值，不能直接绑定到左值（除非使用```std::move```强制转换）。

右值引用的写法如下：
```cpp
int&& r = 10; // 10是右值
r = 20; // 修改了这个临时值
```

可见右值引用在这种写法下没什么太大意义。它的关键在于可以右值引用指向与```std::move```结合。```std::move```函数会返回一个左值的右值引用（准确的地说，是一个将亡值），即告诉编译器某个左值的资源将被偷走（但窃取的具体是由程序员实现），被move from的左值在这之后的状态是unspecified，它没有立即被摧毁，并且可以在之后被正常摧毁，但不应该再使用它。语法是```auto&& r = std::move(l)```。

一个实际的例子，运用了移动构造函数来高效实现移动，避免深拷贝：
```cpp
class MyString {
    char* m_data;
public:
    // 移动构造函数：参数是右值引用
    MyString(MyString&& other) noexcept {
        std::cout << "Move Constructor Called" << std::endl;
        m_data = other.m_data;  // “窃取”资源
        other.m_data = nullptr; // 将原对象置为空，防止其析构时释放资源
    }

    // ... 其他构造函数、析构函数等 ...
};

int main() {
    MyString s1;
    // MyString s2(s1);    // 这会调用拷贝构造函数（如果存在）
    MyString s2(std::move(s1)); // 使用 std::move 将 s1 强制转换为右值，
                                // 从而调用移动构造函数，高效转移资源。
                                // 此后s1的状态变成unspecified，到作用域解释正常释放资源
    return 0;
}
```

## 移动语义
动机是避免昂贵的拷贝（例如对于```vector```, ```string```对象简单赋值时都是深拷贝实现）。移动语义的核心思想是窃取即将消亡的对象的资源。

移动语义是基于右值引用的，一般是将A的资源窃取给B时，先用```std::move(A)```来得到A的将亡值，然后利用B自身定义的移动构造函数或移动赋值运算符来窃取A。

以下是一个较完整的例子：
```cpp
#include <iostream>
#include <cstring>
#include <utility> // for std::move

class String {
private:
    char* m_data;
    size_t m_size;

public:
    // 1. 普通构造函数
    String(const char* str = "") {
        m_size = strlen(str);
        m_data = new char[m_size + 1];
        strcpy(m_data, str);
    }

    // 2. 拷贝构造函数 (深拷贝)
    String(const String& other) {
        m_size = other.m_size;
        m_data = new char[m_size + 1];
        strcpy(m_data, other.m_data);
    }

    // 3. 移动构造函数 (资源窃取)
    // 注意：参数是非常量右值引用 String&&
    String(String&& other) noexcept {
        // 直接窃取 other 的资源
        m_data = other.m_data;
        m_size = other.m_size;
        // 将 other 置于有效但可析构的状态
        other.m_data = nullptr;
        other.m_size = 0;
    }

    // 4. 拷贝赋值运算符 (深拷贝)
    String& operator=(const String& other) {
        if (this != &other) { // 防止自赋值
            delete[] m_data; // 释放原有资源
            m_size = other.m_size;
            m_data = new char[m_size + 1];
            strcpy(m_data, other.m_data);
        }
        return *this;
    }

    // 5. 移动赋值运算符 (资源窃取)
    String& operator=(String&& other) noexcept {
        if (this != &other) { // 防止自赋值（虽然不常见，但安全起见）
            delete[] m_data;   // 释放自己的原有资源
            // 窃取 other 的资源
            m_data = other.m_data;
            m_size = other.m_size;
            // 将 other 置于有效但可析构的状态
            other.m_data = nullptr;
            other.m_size = 0;
        }
        return *this;
    }

    // 析构函数
    ~String() {
        delete[] m_data; // delete nullptr 是安全的!
    }
};

int main() {
    String str1("Hello");

    // 使用拷贝构造创建 str2
    String str2(str1); // 调用拷贝构造函数

    // 使用移动构造创建 str3
    // String("World") 是一个临时对象（右值），所以会调用移动构造函数
    String str3(String("World"));

    // 使用 std::move 强制移动 str1 到 str4 
    // std::move(str1) 将左值 str1 转换为右值引用，允许“移动”
    // 此后，str1 不再拥有有效的字符串数据！
    String str4(std::move(str1));
    std::cout << "str4: ";

    // 移动赋值操作 
    String str5;
    // 将 str4 的资源移动给 str5
    str5 = std::move(str4);

    return 0;
}
```

## 完美转发
完美转发指的是在编写泛型函数（尤其是模板函数）时，将一个或多个参数连同其原始类型（值类型、左值引用、右值引用）以及常量性，毫无保留地、原封不动地传递给另一个函数。

首先需要理解一个叫引用折叠的概念，在模板推导的语境下，引用的引用会被折叠：
1. ```T& &```, ```T& &&```, ```T&& &```都会折叠成```T&```。
2. ```T&& &&```会折叠成```T&&```。

根据这个折叠的性质，如果直接写两个模版函数，一个对左值，一个对右值，且假设这中间还有一层函数用于调用这两个函数中的一个，则如果简单地对传入参数进行调用，由于引用折叠，一定会调用左值的实现，如果强行用```std::move```则一定会调用右值实现。于是需要```std::forward```来完美转发原本的左右值。以下为一个例子：

```cpp
template<typename T>
void print(T & t){
    std::cout << "Lvalue ref" << std::endl;
}

template<typename T>
void print(T && t){
    std::cout << "Rvalue ref" << std::endl;
}

template<typename T>
void testForward(T && v){ 
    print(v);   //v此时已经是个左值了,永远调用左值版本的print
    print(std::forward<T>(v)); //保留左右值的性质
    print(std::move(v)); //永远调用右值版本的print

    std::cout << "======================" << std::endl;
}

int main(int argc, char * argv[])
{
    int x = 1;
    testForward(x); //实参为左值
    testForward(std::move(x)); //实参为右值
}
```

## 引用和指针的区别
引用本质上是变量的别名，一旦初始化后就不能更改绑定且不能为空，使用起来像普通变量一样直接；而指针是一个存储内存地址的变量，可以重新指向不同对象、可以为空。

# lambda 与可调用对象
## lambda 的本质
一个lambda就是一个编译器生成的匿名类，捕获的变量是这个类的成员，函数体是它的`operator()`。所以“lambda有类型”“同一个lambda表达式每次的类型都唯一”“捕获越多对象越大”，都是这个模型的自然结论。实测：

```cpp
auto noCap  = [](int x){ return x; };     // sizeof == 1（空类）
auto oneCap = [a = 1](int x){ return x + a; };  // sizeof == 4（一个 int 成员）
int (*fp)(int) = [](int x){ return x * 2; };     // 只有无捕获的能转成函数指针，fp(21) == 42
```

无捕获lambda的`sizeof`是1而不是0，和前面“空类占1字节”是同一件事；转成函数指针也只有无捕获时才允许，因为函数指针没有地方存放`this`和成员。

## 捕获语义与陷阱
* **`[x]`按值捕获到的是副本，而且默认是`const`**。想改要么加`mutable`，要么改的是闭包内的副本。实测`[n](){ return ++n; }`配`mutable`连调两次，外部的`n`仍然是0。
* **`[&x]`按引用捕获是最常见的悬垂来源**。引用捕获的是引用本身，lambda活得比变量久就出事：把它当返回值（`return [&]{ return v; };`）、或者丢进`std::async`/线程池任务里而主线程已经退出局部作用域，都是UB。规则很朴素：**跨作用域、跨线程一律按值或按智能指针捕获**。
* **`[this]`捕获的是指针不是对象**。成员访问其实是`this->member`，所以异步任务里对象被析构就悬垂。C++20里`[=]`隐式捕获`this`已经被废弃（因为它看起来像拷贝其实是指针），要显式写`[this]`，或者用C++17的`[*this]`真的拷贝一份对象进闭包。
* **C++14的初始化捕获`[p = std::move(p)]`**是让lambda独占拥有资源的唯一手段——把`unique_ptr`搬进闭包，这在往线程池投递任务时是标准写法。

## std::function 与开销
`std::function`是把任意可调用对象统一起来包装的类型擦除容器，实测`sizeof(std::function<int(int)>) == 32`，稍大的闭包会退化为堆分配，调用时要过一层间接（可能还带虚调用），因此编译器很难内联。选择顺序应该是：

1. 能写模板就写模板参数（`template <class F> void run(F&& f)`），零开销、能内联；
2. 需要存进容器或成员、需要统一类型时才用`std::function`；
3. 无捕获且签名固定时用函数指针（最轻，但也最没弹性）。

递归是个经典坑：lambda内部看不到自己的类型，所以必须靠`std::function`预先声明（实测`rec(5) == 120`），或者用Y-combinator/把自身当参数传进去：

```cpp
std::function<int(int)> rec = [&](int k){ return k <= 1 ? 1 : k * rec(k - 1); };
```

## 泛型 lambda 与完美转发
`[](auto x){ ... }`的`auto`会生成一个**模板化的`operator()`**，等价于函数模板，因此一个lambda可以覆盖多种类型。写转发用的lambda要用引用形参配`decltype`：

```cpp
auto wrapper = [&](auto&&... args){ target(std::forward<decltype(args)>(args)...); };
```

这和`template <class... Args> void f(Args&&... args)`里的转发规则完全一致：`auto&&`推导后是万能引用，只有配`std::forward`才能保住左右值性质（见前面完美转发一节）。

# 锁
C++的一些常见锁包括：
1. ```mutex```，只能一个线程独占，其他的线程用```lock()```访问会被block。但也可以用```try_lock()```来尝试访问，失败时不会block。
2. ```shared_mutex```，允许多个线程同时读取，但写入时独占。
3. ```recursive_mutex```，允许同一线程多次锁定，解决了递归函数中的死锁问题（一个线程在递归函数哪多次取同一个锁，普通的互斥锁会在第二次时死锁）。
4. ```timed_mutex```，允许尝试在指定时间内获取锁，避免无限期的block。
5. ```lock_guard```，RAII互斥锁包装器，实现构造时自动加锁，析构时自动解锁，确保异常退出时锁的释放。
6. ```unique_lock```，更灵活的RAII互斥锁包装器，支持延迟锁定，手动解锁和锁的所有权转移，比```lock_guard```更灵活。

## atomic 与内存序
`std::atomic`保证的是**原子性**和**内存可见性顺序**两件事，而多数人只记住了前者。先看这台机器上的实测：

```
sizeof(atomic<int>)=4  sizeof(atomic<long long>)=8  sizeof(atomic<T*>)=8    全部 lock-free
sizeof(atomic<S16>)=16  （16 字节结构体）                                    lock-free=1
atomic<32字节结构体>                                                        lock-free=0
```

arm64 有128位原子指令所以16字节仍然无锁；再大就装不下，标准库会偷偷在`atomic`内部塞一把mutex——此时它已经不再是“无锁”数据结构了，不如直接写`std::mutex`。

### 六种内存序
默认的`seq_cst`之外还可以指定：

| 顺序 | 含义 | 典型用法 |
| --- | --- | --- |
| `memory_order_relaxed` | 只保证原子性与单变量的修改顺序一致，不约束与其他读写的先后 | 纯统计计数器 |
| `memory_order_acquire` | 本线程中该读**之后**的读写不得提前，且能看到对方 release 之前的所有写 | 消费者读标志位 |
| `memory_order_release` | 本线程中该写**之前**的读写不得重排到它之后 | 生产者写完数据后置标志 |
| `memory_order_acq_rel` | 读和写都需要（读改写操作用它） | `compare_exchange` 的默认 |
| `memory_order_seq_cst` | 所有线程看到一个统一的全局顺序，最安全也最贵 | 拿不准就用它 |

最常见的搭配是**release写 + acquire读**。注意它的语义不是“这两条指令之间有序”，而是“release之前的所有写入，对看到该数值的acquire读之后的一切操作都可见”，也就是靠它建立happens-before：

```cpp
std::atomic<bool> ready{false};
Data* shared = nullptr;

// 生产者：数据的写入必须排在标志位之前
shared = build();
ready.store(true, std::memory_order_release);

// 消费者：先 acquire 才有资格读 shared
if (ready.load(std::memory_order_acquire)) use(*shared);
```

如果两边都写成`relaxed`，消费者可能看到`ready == true`却读到还没可见的`shared`。这一条是`memory_order`类题目真正想问的东西。

### 三个高频坑
1. **检查和使用之间不是原子的**：`if (a.load() > 0) a.fetch_sub(1);`两个线程能同时通过判断，把计数减成负数。要写成`compare_exchange`循环，或者把不变式改成单条RMW能保证的形式。
2. **`compare_exchange_weak`会虚假失败**：可能返回false但内存里的值没变过，所以它**只能放在循环里**；单次判断成败要用`compare_exchange_strong`。反过来在循环里用weak通常更快。
3. **false sharing**：两个线程各写同一缓存行里的不同变量，会不断把对方的行弄失效，吞吐可能掉一个数量级。每线程计数器要按缓存行隔开。至于“一行多大”，别硬编码——我这台arm64机器上实测`std::hardware_destructive_interference_size`是**256**（不是常见的64，Apple Silicon的缓存一致性粒度更大），而`hardware_constructive_interference_size`是64：

```cpp
// 想让不同线程的数据“离远一点” → destructive
struct alignas(std::hardware_destructive_interference_size) PerThread { std::atomic<long> count; };
PerThread counters[num_threads];

// 想让同一线程一起访问的字段挤进同一行 → constructive
struct alignas(std::hardware_constructive_interference_size) HotFields { int a, b, c; };
```

这两个常量在个别标准库实现里可能还没有，那就退回`alignas(64)`并加注释说明是按最常见的大小取的。

### 有 atomic 为什么还要 mutex
`atomic`只保护**单个变量**。只要不变式跨多个变量（队列的head与tail、哈希表的桶数组与元素计数），或者需要“等一会儿再来”（自旋等待会白烧CPU，而mutex能让线程真正睡下并被条件变量唤醒），就必须用锁。工程上常见的是两者配合：无锁快路径用`atomic`判状态，慢路径退回`mutex`。顺带补齐我前面锁清单里漏的两个包装器——`shared_mutex`要配`shared_lock`才能共享读（`lock_guard`会写独占），C++17的`scoped_lock`支持一次锁多个互斥量并用统一算法避免加锁顺序导致的死锁。

# 线程
## 线程的基本用法
首先当然是最基础的thread用法，头文件是`#include <thread>`。

基础的用法是
```cpp
#include <thread>
#include <iostream>

using namespace std;

void worker(int a, int b) {
    cout << "Hi, this is a worker thread!\n";
    cout << a << " " << b << endl;
    return;
}

int main() {
    thread t1(worker, 1, 2);
    thread t2(worker, 3, 4);

    t1.join();
    t2.join();

    return 0;
}
```

如果不调用`join()`的话仍然能过编译，但是runtime会产生Abort，这是由于thread最后处于joinable的状态，程序会调用`std::terminate()`，引发Abort。而主动调用了`join()`则意味着会等待（block）直至该线程结束，此时线程不再是joinable。另外可以用`t.joinable()`的真伪来判断是否可以调用`join`。

另一种让线程不再是joinable的方法是调用`t.detach()`，这个方法会将线程直接丢给OS，不会等待它结束，也不应该再去尝试使用该线程的结果，因为完全没有同步的机制。

自C++20起提供了RAII的线程方案，即`jthread`，用法与`thread`一样，但是程序中无需主动调用`join`。

## 基于条件变量的线程间同步
条件变量即condition variable，在头文件`condition_variable`中。用于通知其他的线程，某一共享资源可以被使用。常用于producer-consumer或sender-receiver场景。

## 线程池
面试中可能会出现类似“简述线程池的编写方式”的题目（我曾被问过）。这里记一下线程池的大概思路。

线程池的核心组件包括：
1. 任务队列：用```queue```或者```priority_queue```来维护，用```mutex```保护。
2. 工作线程集合：用```vector```存储，记录所有创建的工作线程。
3. 同步机制：```mutex```用于保护任务队列，```condition_variable```表示线程等待或唤醒的状态，```atomic<bool>```作为停止标志。

工作流程：
1. 初始化阶段，创建固定数量的工作线程，每个线程循环执行：等待任务->取任务->执行任务。
2. 任务提交是由用户提交到队列，线程池会唤醒一个等待的线程去执行任务。
3. 当停止时，设置停止标志，唤醒所有线程并等待所有线程结束。

# 资源
## 书
* [A Tour of C++](https://www.stroustrup.com/Tour.html): Bjarne Stroustrup写的书，仅256页，适合空闲时翻阅

## Github上的文库
* [cpp_backend_awsome_blog](https://github.com/0voice/cpp_backend_awsome_blog): 有1000篇c++后端相关博文，2023年整理的，这个库的拥有者[@0voice](https://github.com/0voice)还有大量的相关的库
* [Modern-CPP-Programming](https://github.com/federico-busato/Modern-CPP-Programming): ppt形式的C++教材
* [Awesome-QuantDev-Learn](https://github.com/0voice/Awesome-QuantDev-Learn/blob/main/C++%E9%87%8F%E5%8C%96%E5%BC%80%E5%8F%91%E6%96%B9%E5%90%91/README.md): 量化相关的C++内容，同样出自[@0voice](https://github.com/0voice)

## 文档
* [cppreference.com](https://cppreference.com/): 看着目录复习就行
* [C++八股整理（持续更新）](https://zhuanlan.zhihu.com/p/1974476625048511804): 知乎的一篇整理

## 视频
* [CppCon 2018: Jonathan Boccara “105 STL Algorithms in Less Than an Hour”](https://www.youtube.com/watch?v=2olsGf6JIkU): STL里一些算法的实现
