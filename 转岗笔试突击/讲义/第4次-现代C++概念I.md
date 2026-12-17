# 第 4 次讲义：现代 C++ 高频概念 I：内存与资源

> 配套 `学习计划.md` 第 4 次（周六下午）。14 个小节对应计划里的 14 条概念清单。
> **用法**：每节先看「一句话」和「例子」，合上文档，用自己的话把「要点」说一遍，说不出来再回看。
> ⚠ 标记的是你诊断时错过的：`std::move`（C-1）、三种智能指针（C-2）、lambda 捕获（C-4）。
> 讲义里的每个例子都用 g++ 15.2 实际编译运行过。

---

## 1. 内存与生命周期：栈 vs 堆

**一句话**：栈由编译器自动管理，函数返回就释放；堆由程序员管理，从 `new` 到 `delete`。

| | 栈 | 堆 |
|---|---|---|
| 谁管理 | 编译器自动（离开作用域就释放） | 程序员手动，或交给容器、智能指针 |
| 速度 | 快（移动一下栈指针） | 慢（分配器要找空闲块） |
| 大小 | 小（Linux 默认每个线程约 8 MB） | 受限于内存 |
| 生命周期 | 所在作用域内 | 从分配到释放 |
| 典型 | 局部变量、函数参数、按值传递 | `new` 出来的对象、大对象、生命周期要跨函数 |

**`new` / `delete` vs `malloc` / `free`**

| | `malloc` / `free` | `new` / `delete` |
|---|---|---|
| 本质 | C 的库函数，只分配原始字节 | C++ 的运算符 |
| 返回类型 | `void*`，要手动转 | 具体类型的指针 |
| 构造 / 析构 | 不调用 | 调用构造函数、析构函数 |
| 失败时 | 返回 `NULL` | 默认抛 `std::bad_alloc`；`new (std::nothrow)` 返回 `nullptr` |
| 大小 | 手动算字节数 | 编译器自动算 |
| 数组 | `malloc(n * sizeof(T))` | `new T[n]` 配 `delete[]` |
| 可否重载 | 不能 | 可以重载 `operator new` / `operator delete` |

```cpp
int* p = new int(5);      // 堆上分配并初始化为 5
delete p;                 // 释放
int* arr = new int[10];
delete[] arr;             // 数组必须用 delete[]
```

**三个经典错误**
- **内存泄漏**：`new` 了没有 `delete`，指针还丢了。
- **悬垂指针**（dangling pointer）：对象已经销毁，指针还留着；再用就是 use-after-free。
- **未定义行为**（UB，Undefined Behavior）：标准不规定结果的事，编译器可以做任何事。常见的有：空指针解引用、数组越界、use-after-free、double free、有符号整数溢出、读未初始化的变量、除以零、数据竞争。

**工具**：编译时加 `-fsanitize=address`（ASan）能检测越界、use-after-free、泄漏；Valgrind 也能查。

## 2. RAII

**一句话**：RAII（Resource Acquisition Is Initialization，资源获取即初始化）：把资源的生命周期绑在对象上，构造时获取，析构时释放。C++ 的析构是确定性的，离开作用域一定执行，所以正常返回还是抛异常都不会漏资源。

```cpp
#include <cstdio>
#include <stdexcept>

class FileHandle {
public:
    explicit FileHandle(const char* path) : f_(std::fopen(path, "r")) {
        if (!f_) throw std::runtime_error("open failed");
    }
    ~FileHandle() {                                   // 离开作用域一定调用
        if (f_) std::fclose(f_);
    }
    FileHandle(const FileHandle&) = delete;           // 禁止拷贝，否则两个对象会关同一个文件
    FileHandle& operator=(const FileHandle&) = delete;
    FILE* get() const { return f_; }
private:
    FILE* f_;
};

void work(const char* path) {
    FileHandle f(path);        // 构造 = 获取资源
    may_throw();               // 即使这里抛异常，栈展开时 f 的析构也会执行
}                              // 离开作用域 = 释放资源
```

**RAII 在标准库里到处都是**：`std::unique_ptr` / `shared_ptr`（内存）、`std::lock_guard` / `unique_lock`（锁）、`std::fstream`（文件）、`std::vector` / `std::string`（内存）。

**笔试表述**：RAII 解决三个问题：异常安全（不用在每个出口手写清理）、确定性释放（不依赖 GC）、代码简洁。有了 RAII，就不该再手写 `delete`、`unlock`、`fclose`。

## 3. 值类别与引用折叠

**一句话**：有名字、能取地址的是左值（lvalue）；临时的、没有持久身份的是右值（rvalue）。右值又分纯右值（prvalue：字面量、临时对象）和将亡值（xvalue：被 `std::move` 标记、可以被搬走的对象）。

```cpp
#include <utility>

int a = 1;                    // a 是左值；1 是纯右值
int& l = a;                   // 左值引用绑定左值
// int& bad = 1;              // 编译错误：非 const 的左值引用不能绑右值
const int& cl = 1;            // OK：const 左值引用能绑右值，并延长临时对象的生命周期
int&& r = 2;                  // 右值引用绑定右值
int&& rr = std::move(a);      // std::move(a) 是将亡值；a 本身没变，只是表达式被标记成「可以搬走」
int b = r;                    // 注意：r 这个变量本身是左值（它有名字），虽然它的类型是右值引用
```

**`std::move` 的本质**：一次类型转换，相当于 `static_cast<T&&>(x)`，不移动任何东西。

**引用折叠规则**（只出现在模板推导、`auto&&`、`typedef` / `using`、`decltype` 中）

| 组合 | 结果 |
|---|---|
| `& &` | `&` |
| `& &&` | `&` |
| `&& &` | `&` |
| `&& &&` | `&&` |

口诀：**只要有左值引用参与，就折叠成左值引用。**

## 4. 移动语义 ⚠（诊断第 4 题，你错过）

**一句话**：移动是把资源（堆内存、文件句柄）的所有权从源对象搬到新对象，源对象留下一个空壳，从而避免深拷贝。

```cpp
#include <iostream>
#include <utility>

class Tracer {
public:
    Tracer() { std::cout << "ctor\n"; }
    Tracer(const Tracer&) { std::cout << "copy\n"; }
    Tracer(Tracer&&) noexcept { std::cout << "move\n"; }
    Tracer& operator=(const Tracer&) { std::cout << "copy=\n"; return *this; }
    Tracer& operator=(Tracer&&) noexcept { std::cout << "move=\n"; return *this; }
};

Tracer make() { Tracer t; return t; }   // NRVO：通常直接在调用者的位置构造

void take(Tracer) {}

int main() {
    Tracer t;                  // ctor
    take(t);                   // copy：t 是左值
    take(std::move(t));        // move：标记成右值，走移动构造
    Tracer u = make();         // ctor：NRVO 省掉了移动
    Tracer v = std::move(t);   // move
    v = std::move(u);          // move=
}
```

输出：`ctor copy move ctor move move=`

**九个要点（必背）**
1. `std::move` 只是转换，不移动。真正的移动发生在**移动构造** `T(T&&)` 和**移动赋值** `T& operator=(T&&)` 里。
2. 被移动后的对象处于**有效但值未指定**的状态：可以析构、可以赋新值、可以调不依赖当前值的操作；不要读它的值。这不是未定义行为。
3. 只有源对象是**右值**时才移动。左值想移动要显式写 `std::move`。
4. 对 `const` 对象用 `std::move`，得到的是 `const T&&`，绑不上移动构造的 `T&&`，**默默退化成拷贝**。编译器不一定为这种写法报警告（g++ 15 在大多数写法下不报），只能靠自己留意。
5. 移动构造和移动赋值要标 `noexcept`。`vector` 扩容时，如果元素的移动构造不是 `noexcept`，为了强异常安全会改用拷贝（见 §12）。
6. **不要 `return std::move(local)`**。直接 `return local;` 编译器会做 NRVO，或者自动按移动处理；写成 `std::move` 反而强制走移动构造，更慢。编译器会给 `-Wpessimizing-move` 警告。
7. C++17 起，`return T(args);` 这种返回纯右值的写法**保证**省略拷贝；`return local;` 的 NRVO 是允许但不强制的优化。
8. 编译器默认生成的移动是**逐成员移动**。类里有裸指针成员时，默认移动只是把指针值抄过去，两个对象指向同一块内存，析构时 double free。管理裸资源的类必须自己写移动，或者干脆用零法则。
9. 移动不发生的常见情况：源是 `const`；类没有移动构造；源是左值又没写 `std::move`。

## 5. `std::unique_ptr` ⚠（诊断第 5 题，你只答了一条）

**一句话**：独占所有权。同一时刻只有一个 `unique_ptr` 拥有对象；不能拷贝，只能移动；零额外开销。

```cpp
#include <memory>

auto p = std::make_unique<Widget>();       // 推荐：没有裸 new，异常安全
auto q = std::move(p);                     // 转移所有权；p 变成 nullptr
// auto bad = q;                           // 编译错误：不能拷贝
q->method();
(*q).method();
q.reset(new Widget());                     // 释放旧对象，接管新对象
q.reset();                                 // 释放并置空
Widget* raw = q.release();                 // 放弃所有权并返回裸指针，q 变空
delete raw;
if (q == nullptr) { /* 释放后为空 */ }

std::unique_ptr<Widget[]> arr = std::make_unique<Widget[]>(10);   // 数组版本

struct FileCloser {                                                // 自定义删除器：写一个函数对象
    void operator()(FILE* f) const { if (f) std::fclose(f); }
};
std::unique_ptr<FILE, FileCloser> f(std::fopen("a.txt", "r"));    // 离开作用域自动 fclose
```

**典型用途**：工厂函数的返回值、类的 Pimpl 成员、`std::vector<std::unique_ptr<Base>>` 存放多态对象。

**三个对比点（和 `shared_ptr`）**：所有权（独占 vs 共享）、拷贝（只能移动 vs 可拷贝，计数加一）、开销（零 vs 控制块加原子计数）。

## 6. `std::shared_ptr`

**一句话**：共享所有权。引用计数记录「有几个 `shared_ptr` 拥有这个对象」，计数归零时销毁对象。

```cpp
auto a = std::make_shared<Widget>();        // 一次分配：对象和控制块放在同一块内存
auto b = a;                                 // 计数变 2
a.use_count();                              // 2
Widget* raw = a.get();                      // 不增加计数
// auto c = std::shared_ptr<Widget>(raw);   // 危险：另起了一个控制块，两套计数互不知道 → double free
```

**控制块**（control block）：存放强引用计数、弱引用计数、删除器、分配器。

**`make_shared` vs `shared_ptr<T>(new T)`**

| | `std::make_shared<T>()` | `std::shared_ptr<T>(new T)` |
|---|---|---|
| 内存分配次数 | 1 次 | 2 次（对象一次，控制块一次） |
| 异常安全 | 安全 | `f(std::shared_ptr<T>(new T), g())` 在 C++17 前可能因求值顺序泄漏 |
| 缓存友好 | 好，对象和控制块相邻 | 差 |
| `weak_ptr` 还活着时 | 对象的内存不能归还 | 对象的内存可以先归还 |

**线程安全（必背）**：引用计数是**原子**的，多个线程同时拷贝、销毁各自持有的 `shared_ptr` 副本是安全的。但**指向的对象本身不保证**：多线程读写同一对象仍要加锁。多个线程同时修改**同一个** `shared_ptr` 变量也不安全。

**其他**
- `enable_shared_from_this`：类继承它，就能在成员函数里用 `shared_from_this()` 拿到指向自己的 `shared_ptr`。避免在成员函数里写 `shared_ptr<T>(this)` 造成 double free。
- 别名构造：`std::shared_ptr<T> alias(owner, &owner->member);` 让指向成员的指针和整个对象共享计数。
- 代价：控制块、原子计数、间接访问。独占场景用 `unique_ptr`，不要默认都用 `shared_ptr`。

## 7. `std::weak_ptr`

**一句话**：指向 `shared_ptr` 管理的对象，但不拥有、不增加强引用计数。用来观察对象是否还活着，以及打破循环引用。

```cpp
auto sp = std::make_shared<Widget>();
std::weak_ptr<Widget> w = sp;       // 计数仍然是 1
w.expired();                        // false
if (auto locked = w.lock()) {       // 临时提升为 shared_ptr，计数临时加 1
    locked->method();               // 这段代码里对象一定不会被销毁
}
sp.reset();
w.expired();                        // true
static_cast<bool>(w.lock());        // false
```

**循环引用与内存泄漏**

```cpp
#include <iostream>

struct Bad {
    std::shared_ptr<Bad> partner;
    ~Bad() { std::cout << "~Bad\n"; }
};
struct Good {
    std::weak_ptr<Good> partner;          // 一端用 weak_ptr
    ~Good() { std::cout << "~Good\n"; }
};

int main() {
    {
        auto a = std::make_shared<Bad>();
        auto b = std::make_shared<Bad>();
        a->partner = b;
        b->partner = a;       // 互相持有：离开作用域后计数各自还是 1，析构不会被调用
    }
    std::cout << "after Bad\n";
    {
        auto a = std::make_shared<Good>();
        auto b = std::make_shared<Good>();
        a->partner = b;
        b->partner = a;       // weak_ptr 不增加计数，离开作用域正常析构
    }
    std::cout << "after Good\n";
}
```

输出：`after Bad ~Good ~Good after Good`，两个 `Bad` 的析构始终没执行。

**其他用途**：缓存（对象被别处释放后缓存自动失效）、观察者模式。

**API**：`lock()` 返回 `shared_ptr`（对象已销毁则返回空）、`expired()` 判断对象是否已销毁、`use_count()` 看强引用数。

## 8. lambda 捕获逐个过 ⚠（诊断第 7 题，你错过）

| 写法 | 含义 | 风险 |
|---|---|---|
| `[]` | 不捕获 | 无 |
| `[x]` | 按值捕获 x，定义时拷贝一份 | 副本是 const，要改得加 `mutable` |
| `[&x]` | 按引用捕获 x | x 销毁后悬垂 |
| `[=]` | 按值捕获所有用到的外部变量 | 大对象拷贝开销；通过它访问成员时实际捕获的是 `this` 指针 |
| `[&]` | 按引用捕获所有用到的外部变量 | 悬垂风险最大 |
| `[this]` | 捕获当前对象的指针 | 对象销毁后悬垂 |
| `[*this]`（C++17） | 拷贝当前对象 | 有拷贝开销，但安全 |
| `[x = std::move(x)]`（C++14） | 初始化捕获：把 x 搬进闭包 | x 被搬空 |
| `[n = 0]`（C++14） | 初始化捕获：在闭包里新建一个成员 | 无 |

```cpp
#include <functional>

int x = 1;
auto f = [=] { return x; };
x = 10;
f();                         // 1：定义时拷贝

std::function<int()> make() {
    int local = 42;
    return [&local] { return local; };    // 悬垂：返回后 local 已销毁，调用是未定义行为
}
auto safe = [local = 42] { return local; };   // 按值：安全

auto counter = [n = 0]() mutable { return ++n; };
counter();                   // 1
counter();                   // 2
```

**规则**
- lambda 的寿命可能超过它引用的局部变量时（被返回、存进回调、交给另一个线程），**不能用 `[&]`**。
- 想在 lambda 里修改按值捕获的副本，必须加 `mutable`。
- `[=]` 看起来是拷贝，但在成员函数里访问成员变量时，实际是通过 `this` 指针访问，对象销毁后照样悬垂。C++20 起这种写法已废弃，要显式写 `[=, this]` 或 `[this]`。

**lambda 的类型与 `std::function`**
- 每个 lambda 表达式有独一无二的闭包类型，用 `auto` 存是零开销。
- `std::function<R(Args)>` 是类型擦除容器，能装任何签名匹配的可调用对象；拷贝时可能堆分配，调用时多一层间接。热路径优先用 `auto` 或模板参数。
- 无捕获的 lambda 能隐式转成函数指针，有捕获的不行。

## 9. 类型推导：`auto` 与 `decltype`

**一句话**：`auto` 按值推导时会丢掉引用和顶层 const；想保留就写 `auto&`、`const auto&` 或 `auto&&`。

```cpp
#include <type_traits>

int i = 1;
const int ci = 2;
const int& cir = ci;
int& ir = i;

auto a = i;         static_assert(std::is_same_v<decltype(a), int>);
auto b = ci;        static_assert(std::is_same_v<decltype(b), int>);          // 顶层 const 丢了
auto c = cir;       static_assert(std::is_same_v<decltype(c), int>);          // 引用丢了，const 也丢了
auto d = ir;        static_assert(std::is_same_v<decltype(d), int>);
const auto e = ci;  static_assert(std::is_same_v<decltype(e), const int>);    // 手写 const
auto& f2 = ci;      static_assert(std::is_same_v<decltype(f2), const int&>);  // 写了 & 才都保留
auto& g = i;        static_assert(std::is_same_v<decltype(g), int&>);
const auto& h = i;  static_assert(std::is_same_v<decltype(h), const int&>);
auto&& u = i;       static_assert(std::is_same_v<decltype(u), int&>);         // 万能引用：左值 → 折叠成 int&
auto&& v = ci;      static_assert(std::is_same_v<decltype(v), const int&>);
auto&& w = 5;       static_assert(std::is_same_v<decltype(w), int&&>);        // 右值 → int&&

const int* p = &ci;
auto q = p;         static_assert(std::is_same_v<decltype(q), const int*>);   // 底层 const 保留
```

**三条规则一句话版**：`auto` = 模板按值推导（丢引用、丢顶层 const）；`auto&` 保留引用和 const；`auto&&` 是万能引用。

**模板类型推导三规则**（`template <typename T> void f(ParamType p);`）
1. `ParamType` 是指针或引用：忽略实参的引用部分，剩下部分和 `ParamType` 做模式匹配得到 `T`。
2. `ParamType` 是万能引用 `T&&`：左值实参 → `T` 推导为左值引用（然后引用折叠）；右值实参 → 按规则 1。
3. `ParamType` 既不是指针也不是引用：忽略实参的引用和顶层 const。数组退化为指针，函数退化为函数指针。

**`decltype(expr)`**：给出表达式的精确类型，不丢 const 和引用。`decltype(auto)`（C++14）按 decltype 的规则推导函数返回类型，用于转发返回值时保真。

## 10. 万能引用与完美转发

**一句话**：模板函数把参数原样（保持左值或右值的属性）传给另一个函数，叫完美转发；靠万能引用加 `std::forward`。

**万能引用（转发引用）的识别**：形式必须是 `T&&`，**并且** `T` 是当前正在推导的类型（函数模板的参数，或 `auto&&`）。

| 写法 | 是不是万能引用 |
|---|---|
| `template <typename T> void f(T&& x);` | 是 |
| `auto&& x = expr;` | 是 |
| `void f(const T&& x);`（带 const） | 不是，就是普通的右值引用 |
| 类模板实例化后，成员函数里的 `T&&` | 不是，`T` 在类实例化时已经确定 |

```cpp
#include <iostream>
#include <utility>

void overload(const int&) { std::cout << "lvalue\n"; }
void overload(int&&) { std::cout << "rvalue\n"; }

template <typename T>
void relay(T&& x) {
    overload(std::forward<T>(x));       // 保持 x 原本的值类别
}

int main() {
    int i = 0;
    relay(i);                 // lvalue：T 推导成 int&，x 的类型折叠成 int&
    relay(5);                 // rvalue：T 推导成 int，x 的类型是 int&&
    relay(std::move(i));      // rvalue
}
```

**为什么必须用 `std::forward`**：`x` 是有名字的变量，它本身永远是左值。直接 `overload(x)` 三次都会打印 `lvalue`；换成 `std::move(x)` 三次都会打印 `rvalue`。只有 `std::forward<T>` 会按 `T` 的推导结果决定。

**`std::move` vs `std::forward`**：`move` 无条件转成右值；`forward` 有条件：`T` 是左值引用时保持左值，否则转成右值。`move` 用于你明确知道「这个对象不再用了」的场景；`forward` 只用于转发万能引用。

## 11. 特殊成员函数的生成规则

```cpp
struct Widget {
    Widget();                               // 默认构造函数
    ~Widget();                              // 析构函数
    Widget(const Widget&);                  // 拷贝构造
    Widget& operator=(const Widget&);       // 拷贝赋值
    Widget(Widget&&) noexcept;              // 移动构造
    Widget& operator=(Widget&&) noexcept;   // 移动赋值
};
```

**你声明了什么，编译器还生成什么**

| 你声明了… | 默认构造 | 拷贝构造 / 拷贝赋值 | 移动构造 / 移动赋值 |
|---|---|---|---|
| 什么都没声明 | 生成 | 生成 | 生成 |
| 任何一个构造函数 | **不生成** | 生成 | 生成 |
| 拷贝构造或拷贝赋值 | 不生成 | 生成 | **不生成** |
| 移动构造或移动赋值 | 不生成 | **删除** | 生成 |
| 析构函数 | 生成 | 生成（已不推荐） | **不生成** |

**法则**
- **三法则**（C++98）：析构、拷贝构造、拷贝赋值，要写就三个一起写。
- **五法则**（C++11）：再加上移动构造、移动赋值。写了析构就会抑制移动的生成，所以有析构的类要么五个都写，要么全不写。
- **零法则**：类不直接管理裸资源，全用 RAII 成员，六个特殊成员函数（上面五个加默认构造）一个都不写。

**`= default` 的用处**：声明了构造函数后还想要默认的拷贝，写 `Widget(const Widget&) = default;`；或者在头文件声明、在 `.cpp` 里 `= default` 定义，减少头文件依赖（Pimpl 惯用法）。

## 12. `const` / `constexpr` / `noexcept` / `explicit`

| 关键字 | 作用 | 要点 |
|---|---|---|
| `const` | 不可修改 | 变量前：只读；成员函数后：不改成员，可被 const 对象调用；`const T&` 参数：只读且不拷贝 |
| `constexpr` | 编译期求值 | `constexpr` 函数也能在运行时调用；C++14 起函数体里可以有循环和局部变量；C++20 有 `consteval`（只能编译期）和 `constinit` |
| `noexcept` | 承诺不抛异常 | 违反就 `std::terminate()`；移动构造、移动赋值、swap 必须标；`noexcept(expr)` 是编译期查询运算符 |
| `explicit` | 禁止隐式转换 | 单参数构造函数默认能隐式转换，加上它就只允许显式调用；也能修饰转换运算符 |

```cpp
struct Size {
    explicit Size(int n) : n(n) {}
    int n;
};
Size a(5);          // OK
// Size b = 5;      // 编译错误：explicit 禁止隐式转换
// void f(Size); f(5);   // 同样是编译错误

struct Token {
    explicit operator bool() const { return true; }
};
Token t;
if (t) { }          // OK：条件上下文里允许显式转换
// bool x = t;      // 编译错误：需要显式 static_cast<bool>(t)
```

**`noexcept` 为什么重要**：`vector` 扩容要把旧元素搬到新内存。如果元素的移动构造可能抛异常，搬到一半抛了，旧数据已经被搬空，无法回滚；所以编译器改用拷贝。标了 `noexcept` 才会用移动。

```cpp
struct Bad {
    Bad() = default;
    Bad(const Bad&) { std::cout << "copy "; }
    Bad(Bad&&) { std::cout << "move "; }              // 没标 noexcept
};
struct Good {
    Good() = default;
    Good(const Good&) { std::cout << "copy "; }
    Good(Good&&) noexcept { std::cout << "move "; }   // 标了 noexcept
};

std::vector<Bad> vb;
vb.reserve(2);
vb.emplace_back(); vb.emplace_back(); vb.emplace_back();    // 第三个触发扩容，打印 copy copy

std::vector<Good> vg;
vg.reserve(2);
vg.emplace_back(); vg.emplace_back(); vg.emplace_back();    // 扩容时打印 move move
```

## 13. 内存布局与对齐

**一句话**：对象的大小不只是成员之和。每个成员要放在自己「对齐值」的倍数的位置上，编译器会插入填充；有虚函数的类多一个虚表指针。

```cpp
struct A { char a; int b; char c; };     // 12：1 + 3（填充）+ 4 + 1 + 3（尾部填充）
struct B { int b; char a; char c; };     // 8：4 + 1 + 1 + 2（尾部填充）
struct C { char a; char b; };            // 2
struct D { double d; char c; };          // 16：8 + 1 + 7（补齐到 8 的倍数）
struct Empty {};                         // 1：标准要求不同对象地址不同
struct V { virtual void f(); int x; };   // 16：8 字节虚表指针 + 4 字节 int + 4 字节填充

static_assert(sizeof(A) == 12);
static_assert(sizeof(B) == 8);
static_assert(sizeof(V) == 16);
static_assert(alignof(int) == 4);
static_assert(alignof(double) == 8);

struct alignas(32) Aligned { char c; };  // sizeof == 32
```

**规则**：每个成员的偏移量必须是它对齐值的倍数；结构体总大小是最大对齐值的倍数。**把大成员放前面能省内存**（A 和 B 成员相同，差 4 字节）。

**笔试常考**：给一个结构体算 `sizeof`；空类大小是 1；有虚函数加一个指针的大小（64 位下 8 字节）；`char` 1、`short` 2、`int` 4、`long` / 指针 / `double` 8（64 位 Linux）。

**工具**：`offsetof(Struct, member)` 取成员偏移（只用于标准布局类型）；`alignas(N)` 要求对齐；编译加 `-Wpadded` 让编译器报告填充。

## 14. 悬垂：`string_view`、`const char*`、引用

**一句话**：视图、裸指针、引用都不拥有对象。任何返回它们的函数，都要确认背后的对象活得够久。

```cpp
#include <string>
#include <string_view>

std::string_view dangling_view() {
    std::string s = "hello world, a long string";
    return s;                         // 悬垂：返回后 s 销毁，view 指向已释放的内存
}
const char* dangling_cstr(const std::string& s) {
    return s.c_str();                 // 危险：如果调用方传的是临时对象，本行结束时指针就失效
}
std::string_view dangling_temp() {
    return std::string("temporary").substr(0, 3);   // 悬垂：临时 string 在本行结束时销毁
}
```

**怎么避免**
- 需要拥有就返回 `std::string`（有移动，拷贝不贵）。
- `string_view` 只做函数参数，或者确认来源对象在视图的整个使用期内都活着。
- 用 ASan（`-fsanitize=address`）检测。`std::string` 短字符串（15 字节以内）存在对象内部、不涉及堆，要复现这种问题得用足够长的字符串。

---

## 合上文档，做到这 12 件事

1. 栈和堆的四点区别；`new` 和 `malloc` 的三点区别
2. RAII 是什么、解决什么问题，举三个标准库里的例子
3. 引用折叠的四条规则
4. `std::move` 做了什么；被移动后的对象处于什么状态；对 `const` 对象 `move` 会怎样
5. 为什么不能 `return std::move(local)`
6. `unique_ptr` / `shared_ptr` / `weak_ptr` 的三条区别，各一句
7. `make_shared` 的两个优点和一个代价；`shared_ptr` 的线程安全性怎么表述
8. 画图说明 `shared_ptr` 循环引用为什么泄漏，`weak_ptr` 怎么解决
9. lambda 什么时候不能用 `[&]`；`mutable` 什么时候必须加
10. `auto`、`auto&`、`auto&&` 的推导区别，各举一个 `static_assert`
11. 万能引用的两个识别条件；`std::move` 和 `std::forward` 的区别
12. 声明了析构函数之后，移动构造还会生成吗？`noexcept` 为什么影响 `vector` 扩容？
