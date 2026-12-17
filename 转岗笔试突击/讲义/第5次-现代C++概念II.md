# 第 5 次讲义：现代 C++ 高频概念 II：OOP / 模板 / STL / 并发

> 配套 `学习计划.md` 第 5 次（周日上午）。11 个小节对应计划里的 11 条概念清单。
> **用法**：每节先看「一句话」和「例子」，合上文档，用自己的话把「要点」说一遍，说不出来再回看。
> ⚠ 标记的是你诊断时错过的：构造函数里调虚函数（C-3）。
> 讲义里的每个例子都用 g++ 15.2 实际编译运行过。

---

## 1. 虚函数原理

**一句话**：虚函数靠**虚函数表**（vtable，每个类一张函数指针表）和**虚表指针**（vptr，每个对象里一个，指向所属类的 vtable）实现运行时多态。调用时先通过对象的 vptr 找到表，再从表里取出函数地址。

```cpp
#include <memory>
#include <vector>

struct Shape {
    virtual double area() const { return 0; }
    virtual ~Shape() = default;                  // 多态基类的析构必须是 virtual
};
struct Circle : Shape {
    double r;
    explicit Circle(double r) : r(r) {}
    double area() const override { return 3.14159 * r * r; }
};
struct Rect : Shape {
    double w, h;
    Rect(double w, double h) : w(w), h(h) {}
    double area() const override { return w * h; }
};

std::vector<std::unique_ptr<Shape>> shapes;
shapes.push_back(std::make_unique<Circle>(1));
shapes.push_back(std::make_unique<Rect>(2, 3));
for (const auto& s : shapes) {
    std::cout << s->area() << "\n";              // 3.14159，然后 6
}
```

**动态绑定的触发条件**：只有通过**基类的指针或引用**调用虚函数，才会在运行时查虚表。

```cpp
Circle c(1);
Shape& ref = c;    ref.area();     // Circle::area：动态绑定
Shape* ptr = &c;   ptr->area();    // Circle::area：动态绑定
Shape copy = c;    copy.area();    // Shape::area：copy 就是 Shape 本身，没有派生部分
```

**构造过程**：每个构造函数都会把 vptr 设成「当前这个类的 vtable」。派生类构造完成时，vptr 指向派生类的 vtable。所以构造期间虚函数不会下放到派生类（见 §2）。

**要点**
- 代价：每个对象多一个指针（64 位下 8 字节）；每次调用多一次间接寻址；虚函数一般难以内联。
- **不能是虚函数的**：构造函数、静态成员函数、普通非成员函数。
- **纯虚函数**：`virtual void f() = 0;`。含纯虚函数的类是**抽象类**，不能实例化；派生类必须实现所有纯虚函数，否则自己也是抽象类。
- 虚函数可以在派生类里再被重写，沿继承链一层层覆盖。

## 2. 构造 / 析构中的虚函数、虚析构、`override` / `final` ⚠（诊断第 6 题，你错过）

```cpp
#include <iostream>

struct A {
    A() { f(); }                          // 构造期间调用虚函数
    virtual ~A() { f(); }                 // 析构期间调用虚函数
    virtual void f() { std::cout << "A"; }
};
struct B : A {
    void f() override { std::cout << "B"; }
};

int main() {
    B b;
    b.f();
}
```

输出：`ABA`。构造 `B` 先构造 `A`，`A` 的构造函数里 `f()` 调的是 `A::f`；构造完成后 `b.f()` 才是 `B::f`；析构时先析构 `B` 的部分，进入 `~A()` 时对象「只剩 A」，`f()` 调的是 `A::f`。

**规则**：构造和析构期间，虚函数调用不会下放到派生类，调的是「当前正在构造或析构的那个类」的版本。
**原因**：派生类的数据成员还没构造（或者已经销毁），调派生类版本会碰到没准备好的数据。
**构造函数或析构函数里调用纯虚函数**：未定义行为，实际通常是链接错误，或运行时报 `pure virtual method called` 后终止。

**虚析构函数**

```cpp
struct Base { virtual ~Base() = default; };   // 会通过基类指针 delete 派生类对象，析构就必须是 virtual
struct NoVirtual { ~NoVirtual() {} };         // 用基类指针 delete 派生类对象是未定义行为
```

判断标准只有一条：**这个类会不会被当成多态接口，通过基类指针来 `delete` 派生类对象？** 会，析构就加 `virtual`。不是多态基类的类（比如 `std::string`）不需要。

**`override`**：让编译器核对「确实重写了基类的虚函数」。签名的任何一处对不上（参数、`const`、返回类型）都会编译报错。不加的话，写错了就变成一个新函数，把基类函数**隐藏**了，编译器不报错。
**`final`**：放在虚函数后，禁止派生类再重写；放在类名后，禁止被继承。

**重写成立的条件**（缺一个就不是重写，而是隐藏）：函数名相同、参数列表相同、`const` 和引用限定相同、基类函数是 `virtual`、返回类型相同（或是指针、引用的协变类型）。

## 3. 重写 vs 隐藏 vs 重载；对象切片；构造析构顺序；菱形继承

| | 重载（overload） | 重写（override） | 隐藏（hide） |
|---|---|---|---|
| 发生在 | 同一个类里 | 基类和派生类之间 | 基类和派生类之间 |
| 函数名 | 相同 | 相同 | 相同 |
| 参数列表 | 必须不同 | 必须相同 | 可以相同也可以不同 |
| 需要 `virtual` | 无关 | 基类函数必须是 `virtual` | 无关 |
| 绑定时间 | 编译期 | 运行期（通过指针或引用） | 编译期 |

```cpp
#include <iostream>

struct Base {
    virtual void f(int) { std::cout << "Base::f(int)\n"; }
    void f(double) { std::cout << "Base::f(double)\n"; }     // 和上面那个构成重载
    void g() { std::cout << "Base::g\n"; }
};
struct Derived : Base {
    void f(int) override { std::cout << "Derived::f(int)\n"; }   // 重写
};

int main() {
    Derived d;
    d.f(1);              // Derived::f(int)
    d.f(2.5);            // Derived::f(int)！基类的 f(double) 被隐藏了，2.5 被悄悄转成 2
    d.Base::f(2.5);      // Base::f(double)：显式指定才调得到
    Base& b = d;
    b.f(1);              // Derived::f(int)：动态绑定
    b.f(2.5);            // Base::f(double)：通过基类引用，只看得到基类自己的 f
}
```

**名字隐藏规则**：派生类里只要出现同名函数，基类的所有同名函数在派生类里都不可见，和参数是否相同无关。想恢复可见性，在派生类里写 `using Base::f;`。

**隐藏的两种表现，都不好查**
- **悄悄调错**：上面的 `d.f(2.5)` 能编译，但调的是 `Derived::f(int)`，`2.5` 被转成 `2`。
- **编译报错**：实参和派生类的版本对不上时才报。比如基类只有 `void f(const std::string&)`、派生类有 `void f(int)`，调 `d.f("abc")` 报 `invalid conversion from 'const char*' to 'int'`，因为能接 `"abc"` 的基类版本被隐藏了。

**对象切片**（slicing）

```cpp
Derived d;
Base sliced = d;                 // 只拷贝了 Base 的部分，派生类的成员和多态性都没了
std::vector<Base> v;             // 存进去的也是切片后的 Base
std::vector<std::unique_ptr<Base>> v2;   // 要多态，就存指针
```

**构造 / 析构顺序**
- 构造：虚基类 → 直接基类（按继承声明顺序从左到右）→ 非静态成员（按声明顺序）→ 构造函数体。
- 析构：完全相反。
- 全局和静态对象在 `main` 之前构造、`main` 之后析构；**不同源文件里的静态对象构造顺序不确定**，不要让它们互相依赖。

**菱形继承**

```cpp
struct Device { int id = 0; virtual void start() {} virtual ~Device() = default; };

struct Scanner : Device {};                 // 普通继承
struct Printer : Device {};
struct Copier1 : Scanner, Printer {};       // Copier1 里有两份 Device，访问 id 会歧义

struct VScanner : virtual Device {};        // 虚继承
struct VPrinter : virtual Device {};
struct Copier2 : VScanner, VPrinter {};     // 只有一份 Device
```

- 虚继承让最派生类只拥有一份虚基类子对象，由**最派生类的构造函数直接初始化**虚基类。
- 代价：对象多一个指针或偏移量，访问虚基类要间接寻址。实际工程里更常用「只继承接口 + 组合」来避免菱形。

## 4. 四种 cast 与 RTTI

| cast | 用途 | 什么时候检查 | 风险 |
|---|---|---|---|
| `static_cast` | 相关类型之间的转换：数值互转、`void*` 往返、继承层次里的上行和下行、显式调用转换构造函数 | 编译期 | 下行转错了不报错 |
| `dynamic_cast` | 沿继承层次做安全的下行转换（基类指针转派生类指针） | 运行时，靠 RTTI | 有开销；类必须有虚函数；失败时指针版本返回 `nullptr`，引用版本抛 `std::bad_cast` |
| `const_cast` | 加上或去掉 `const`、`volatile` | 编译期 | 去掉 const 后去修改真正的 const 对象是未定义行为 |
| `reinterpret_cast` | 按位模式重新解释：指针和整数互转、不相关的指针类型互转 | 不检查 | 最危险，基本不可移植 |

```cpp
#include <cstdint>
#include <typeinfo>

double d = 3.7;
int i = static_cast<int>(d);                  // 3

struct Base { virtual ~Base() = default; };
struct Derived : Base { void hello() {} };

Base* b = new Derived;
if (Derived* p = dynamic_cast<Derived*>(b)) { // 转换成功
    p->hello();
}
Base* b2 = new Base;
bool ok = dynamic_cast<Derived*>(b2) != nullptr;   // false：运行时发现类型不对
delete b;
delete b2;

const int ci = 1;
int* p = const_cast<int*>(&ci);               // 能编译，但 *p = 2 是未定义行为

std::intptr_t addr = reinterpret_cast<std::intptr_t>(&i);   // 指针转整数
const std::type_info& t = typeid(*b);         // RTTI：多态类型给出动态类型，这里是 Derived
```

**RTTI**（Run-Time Type Information，运行时类型信息）：`dynamic_cast` 和 `typeid` 依赖它，数据就存在虚函数表里。

**笔试表述**：C 风格的强制转换 `(Derived*)p` 相当于依次尝试几种命名转换直到能编译，可能悄悄做出危险的转换。C++ 里一律用命名 cast，让意图和风险在代码里看得见。

## 5. 模板进阶

**实例化**：模板在用到时才实例化；同一个实例全程序只生成一份。
**两阶段查找**：模板定义时检查不依赖 `T` 的部分，实例化时才检查依赖 `T` 的部分，所以模板里的错误常常到实例化时才报。

**特化与偏特化**

```cpp
template <typename T>
struct Traits { static constexpr const char* name = "generic"; };

template <>
struct Traits<int> { static constexpr const char* name = "int"; };                  // 全特化

template <typename T>
struct Traits<T*> { static constexpr const char* name = "pointer"; };               // 偏特化

template <typename T>
struct Traits<std::vector<T>> { static constexpr const char* name = "vector"; };    // 偏特化

static_assert(std::string_view(Traits<double>::name) == "generic");
static_assert(std::string_view(Traits<int>::name) == "int");
static_assert(std::string_view(Traits<int*>::name) == "pointer");
static_assert(std::string_view(Traits<std::vector<int>>::name) == "vector");
```

- 类模板可以全特化，也可以偏特化。
- 函数模板可以全特化，**不能偏特化**。需要「偏特化」的效果时，写一个参数形式不同的函数模板作为重载。

**SFINAE**（Substitution Failure Is Not An Error，替换失败不是错误）：把类型代入模板失败时不报错，只是把这个候选从重载集合里去掉。用来「按条件启用」某个重载。

```cpp
#include <string>

template <typename T>
auto describe(const T& x) -> decltype(x.size(), std::string("has size")) {   // x.size() 合法才参与重载
    return "has size";
}
std::string describe(...) {                                                  // 其他所有类型走这里
    return "no size";
}

describe(std::string("abc"));    // "has size"
describe(42);                    // "no size"
```

C++20 的 concepts 能更清楚地做同样的事。

**C++17 `if constexpr`**：编译期的 `if`，不成立的分支不实例化，所以分支里可以写依赖 `T` 的代码。

```cpp
template <typename T>
const char* kind() {
    if constexpr (std::is_integral_v<T>) return "number";
    else return "other";
}
```

**可变参数模板与折叠表达式**（C++17）

```cpp
template <typename... Ts>
auto sum(Ts... ts) { return (ts + ... + 0); }             // (pack op ... op init)

template <typename... Ts>
void print(Ts... ts) { ((std::cout << ts << ' '), ...); } // (expr op ...)

sum(1, 2, 3);                  // 6
sizeof...(Ts);                 // 参数包里的类型个数
```

**C++20 concepts**：给模板参数加约束，报错信息清楚得多。

```cpp
#include <concepts>

template <typename T>
concept Numeric = std::is_arithmetic_v<T>;

template <Numeric T>
T twice(T x) { return x * 2; }

twice(21);                     // 42
// twice(std::string("a"));    // 编译错误，报错信息直接说不满足 Numeric
```

**CRTP**（Curiously Recurring Template Pattern，奇异递归模板模式）：派生类把自己作为模板参数传给基类，基类通过 `static_cast<Derived*>(this)` 调派生类的实现。这是**编译期多态**（静态多态），没有虚函数的运行时开销。

```cpp
template <typename Derived>
struct ShapeBase {
    double area() const { return static_cast<const Derived*>(this)->area_impl(); }
};
struct Square : ShapeBase<Square> {
    double s = 2;
    double area_impl() const { return s * s; }
};
// Square().area() 是 4
```

## 6. 重载决议与隐式转换

**重载决议三步**：① 名字查找得到候选函数 ② 排除参数个数或转换不可行的 ③ 在剩下的里面挑最佳匹配。挑不出唯一最佳就是歧义，编译报错。

**隐式转换的等级**（从好到坏）
1. 精确匹配
2. 整型提升：`char`、`short`、`bool` 转 `int`，`float` 转 `double`
3. 标准转换：`int` 转 `double`、`Derived*` 转 `Base*`、`T*` 转 `const T*`
4. 用户定义转换：单参数构造函数、转换运算符 `operator T()`
5. 省略号 `...`

```cpp
void f(int);
void f(double);

f(1);          // f(int)：精确匹配
f(1.0);        // f(double)：精确匹配
f('c');        // f(int)：char 提升为 int
// f(1L);      // 编译错误：歧义。long 转 int 和 long 转 double 都是同级别的标准转换
```

**要点**
- 一条表达式的隐式转换里，**用户定义转换最多出现一次**。
- `explicit` 构造函数不参与隐式转换。
- `nullptr` 只能转成指针，不能转成整数，所以能避免 `0` 既像整数又像指针的老问题。

## 7. STL 容器深入

容器速查表在第 2 次讲义 §10。这里讲考点。

**`vector` 扩容**：容量满了就申请一块更大的内存（增长因子通常是 1.5 或 2，由实现决定），把旧元素搬过去（移动或拷贝），释放旧内存。后果：扩容后所有迭代器、指针、引用失效。已知规模就先 `reserve`。

**`push_back` vs `emplace_back`**

| | `push_back` | `emplace_back` |
|---|---|---|
| 接受什么 | 一个已经构造好的对象 | 构造函数的参数 |
| 过程 | 临时对象构造一次，再移动或拷贝进容器 | 直接在容器内部的内存上构造 |
| 返回值 | 无 | 新元素的引用（C++17） |

```cpp
std::vector<std::pair<int, std::string>> v;
v.push_back({1, "a"});        // 先构造临时 pair，再移动进去
v.emplace_back(1, "a");       // 原地构造，少一次移动
auto& back = v.emplace_back(2, "b");   // C++17 起返回引用，back.first == 2
```

**`map` 的 `operator[]`**：key 不存在时会**插入默认值**。只查不插，用 `find`、`at`、`count` 或 `contains`（C++20）。

**`map` vs `unordered_map`**

| | `map` | `unordered_map` |
|---|---|---|
| 底层 | 红黑树 | 哈希表（拉链法） |
| 顺序 | 按 key 升序 | 无序 |
| 查找 | O(log n) | 平均 O(1)，最坏 O(n) |
| key 的要求 | `operator<` | `std::hash` 特化加 `operator==` |
| 插入时迭代器 | 不失效 | rehash 时全部失效，指向元素的引用不失效 |

**自定义 key**

```cpp
#include <map>
#include <tuple>
#include <unordered_map>

struct Point { int x, y; };

struct PointHash {
    std::size_t operator()(const Point& p) const {
        return std::hash<int>{}(p.x) ^ (std::hash<int>{}(p.y) << 1);
    }
};
std::unordered_map<Point, int, PointHash> um;

auto cmp = [](const Point& a, const Point& b) {
    return std::tie(a.x, a.y) < std::tie(b.x, b.y);
};
std::map<Point, int, decltype(cmp)> m(cmp);
```

## 8. STL 算法复杂度

| 算法 | 复杂度 | 备注 |
|---|---|---|
| `find` / `count` / `count_if` | O(n) | 线性扫描 |
| `sort` | O(n log n) | 不稳定。libstdc++ 用内省排序：快排为主，递归太深换堆排，小区间换插入排序 |
| `stable_sort` | O(n log n) | 稳定：相等元素保持原顺序 |
| `binary_search` / `lower_bound` / `upper_bound` | O(log n) | 要求区间已经有序 |
| `nth_element` | 平均 O(n) | 只保证第 n 个位置上的元素正确 |
| `accumulate` / `transform` / `reverse` / `rotate` | O(n) | |
| `push_heap` / `pop_heap` | O(log n) | 配合 `std::priority_queue` |

**`lower_bound` 和 `upper_bound`**：`lower_bound(first, last, v)` 是第一个 **≥ v** 的位置；`upper_bound` 是第一个 **> v** 的位置。两者相等说明 v 不存在。

**要点**
- `std::sort` 需要随机访问迭代器，`std::list` 用成员函数 `sort()`。
- 传给算法的区间是 `[first, last)`，左闭右开。
- 算法不修改容器大小。要真正删除元素得接 `erase`（erase-remove 惯用法）。

## 9. 并发

```cpp
#include <atomic>
#include <condition_variable>
#include <future>
#include <mutex>
#include <queue>
#include <thread>
#include <vector>

// 1. thread：必须 join 或 detach
std::thread t([] { std::cout << "hello from thread\n"; });
t.join();
// 析构时如果线程仍然 joinable（没 join 也没 detach），程序调用 std::terminate

// 2. mutex + lock_guard：保护共享数据
int counter_value = 0;
std::mutex mtx;
std::vector<std::thread> pool;
for (int i = 0; i < 4; ++i) {
    pool.emplace_back([&] {
        for (int k = 0; k < 100000; ++k) {
            std::lock_guard<std::mutex> lock(mtx);
            ++counter_value;
        }
    });
}
for (auto& th : pool) th.join();
// counter_value 是 400000

// 3. atomic：无锁原子操作
std::atomic<int> ac{0};
pool.clear();
for (int i = 0; i < 4; ++i) {
    pool.emplace_back([&] { for (int k = 0; k < 100000; ++k) ++ac; });
}
for (auto& th : pool) th.join();
// ac 是 400000

// 4. condition_variable：等某个条件成立
std::mutex cvm;
std::condition_variable cv;
std::queue<int> q;

std::thread consumer([&] {
    std::unique_lock<std::mutex> lk(cvm);
    cv.wait(lk, [] { return !q.empty(); });     // 必须用带谓词的版本
    std::cout << "got " << q.front() << "\n";   // got 1
    q.pop();
});
{
    std::lock_guard<std::mutex> lk(cvm);
    q.push(1);
}
cv.notify_one();
consumer.join();

// 5. future / async：拿到另一个线程的返回值
auto fut = std::async(std::launch::async, [] { return 6 * 7; });
fut.get();                                       // 42
```

**互斥量家族**：`std::mutex`（不可重入）、`std::recursive_mutex`（同一线程可以重复加锁）、`std::timed_mutex`（支持 `try_lock_for` 超时）、`std::shared_mutex`（读写锁，C++17）。

**三种锁管理**（都是 RAII）

| | `lock_guard` | `unique_lock` | `scoped_lock`（C++17） |
|---|---|---|---|
| 加锁时机 | 构造时立刻加 | 可以延迟、可以提前解锁、可以移动 | 构造时立刻加 |
| 一次锁几把 | 一把 | 一把 | 任意多把，内部避免死锁 |
| 配条件变量 | 不能 | 能，`wait` 需要它 | 不能 |
| 开销 | 最小 | 稍大（多存了状态） | 随锁的数量增长 |

**死锁**：两个线程以相反顺序加两把锁，互相等待。解决办法：`std::scoped_lock lk(m1, m2);`，或者 `std::lock(m1, m2);` 后再用 `std::lock_guard<std::mutex> a(m1, std::adopt_lock), b(m2, std::adopt_lock);`。

**`std::atomic`**：`++`、`--`、`load`、`store`、`exchange`、`compare_exchange_strong` / `weak`。`is_lock_free()` 可以查询某个类型是否真的无锁。

**内存序**（`std::memory_order`）

| 内存序 | 用在 | 含义 |
|---|---|---|
| `seq_cst` | 都行，默认 | 顺序一致：所有线程看到的操作顺序相同，最直观也最慢 |
| `acquire` | 读（`load`） | 它之后的读写不能被重排到它之前 |
| `release` | 写（`store`） | 它之前的读写不能被重排到它之后 |
| `acq_rel` | 读改写（如 `fetch_add`） | 同时具备 acquire 和 release |
| `relaxed` | 都行 | 只保证操作本身是原子的，不约束顺序，适合单纯计数 |

```cpp
std::atomic<bool> flag{false};
int data = 0;

// 线程 1
data = 42;
flag.store(true, std::memory_order_release);

// 线程 2
while (!flag.load(std::memory_order_acquire)) { }
// 这里读到的 data 一定是 42：release 和 acquire 配对，建立了「先发生于」关系
```

**数据竞争**（data race）：两个线程同时访问同一块内存，至少一个是写，又没有同步。这是**未定义行为**，不只是「结果不对」。
**`volatile` 不能用于并发**：它只阻止编译器优化，不保证原子性和线程间可见性。并发用 `std::atomic`。

**`std::async` 的启动策略**：`std::launch::async` 一定开新线程；`std::launch::deferred` 推迟到 `get()` 时在当前线程执行；不指定时由实现决定。
**`future` / `promise` / `packaged_task`**：一次性的结果通道，可以传值也可以传异常。

## 10. 各版本新特性

**C++11（必须如数家珍）**
- 语言：`auto`、`decltype`、range-for、`nullptr`、lambda、右值引用与移动语义（`std::move` / `std::forward`）、万能引用、`constexpr`、`enum class`、`override` / `final`、`= default` / `= delete`、`static_assert`、统一初始化 `{}`、`std::initializer_list`、委托构造、成员默认初始化、可变参数模板、模板别名 `using`、原始字符串 `R"(...)"`。
- 库：`std::unique_ptr` / `shared_ptr` / `weak_ptr`、`std::function` / `std::bind`、`std::thread` / `mutex` / `condition_variable` / `future` / `atomic`、`std::unordered_map` / `unordered_set`、`std::array`、`std::tuple`、`std::chrono`、`std::type_traits`、`std::to_string`。

**C++14**
- 泛型 lambda（参数写 `auto`）、返回类型推导（`auto f() { ... }`）、`std::make_unique`、变量模板、初始化捕获 `[x = std::move(x)]`、`constexpr` 函数放宽（可以有循环和局部变量）、数字分隔符 `1'000'000`、二进制字面量 `0b1010`、`[[deprecated]]`、`std::exchange`。

**C++17**
- 结构化绑定 `auto [a, b] = ...;`、`if` / `switch` 带初始化、`if constexpr`、折叠表达式、CTAD（类模板实参推导）。
- `std::optional` / `variant` / `any` / `string_view`、内联变量、嵌套命名空间 `namespace a::b`。
- 属性：`[[nodiscard]]`（返回值不能丢）、`[[maybe_unused]]`、`[[fallthrough]]`。
- 并行算法（`std::execution`）、`std::scoped_lock` / `shared_mutex`、`std::filesystem`。

**C++20（知道是什么、解决什么问题）**
- **concepts**：给模板参数加约束，报错清楚。
- **ranges**：可组合的惰性序列视图，`v | std::views::filter(p) | std::views::transform(f)`。
- **协程**（coroutines）：`co_await` / `co_yield` / `co_return`，无栈协程，适合异步 IO 和生成器。
- **三路比较** `operator<=>`：写一个 `auto operator<=>(const T&) const = default;`，六种比较运算符全部自动生成。
- **指定初始化器**：`Point p{.x = 1, .y = 2};`。
- **`std::format`**：类型安全、可扩展的格式化，替代 `printf`。
- **`std::span`**：不拥有内存的连续序列视图。
- **modules**：`import`，替代头文件，编译更快。
- 其他：`constinit` / `consteval`、`std::jthread`（析构时自动 join）、`std::source_location`、`std::bit_cast`、`std::popcount`、`starts_with` / `ends_with`、日历和时区、`std::atomic` 的 `wait` / `notify`、`std::barrier` / `std::latch`。

**C++23（听说过就行）**：`std::print` / `std::println`、`std::expected`、`std::generator`（协程生成器）、`std::mdspan`、`std::flat_map`、`if consteval`、`import std;`。

## 11. 异常

**一句话**：C++ 用 `throw`、`try`、`catch` 处理错误。异常抛出后沿调用链向上**栈展开**（stack unwinding），每一层的局部对象按构造的逆序析构，直到被匹配的 `catch` 接住。RAII 保证了这条路上资源不泄漏。

```cpp
#include <stdexcept>
#include <iostream>

void risky() {
    throw std::runtime_error("boom");          // 抛出任意类型的对象
}

void caller() {
    try {
        risky();
    } catch (const std::invalid_argument& e) { // 更具体的异常在前
        std::cout << e.what();
    } catch (const std::exception& e) {         // 按 const 引用接：避免拷贝和对象切片
        std::cout << e.what() << "\n";          // boom
    } catch (...) {                             // 兜底：捕获一切
        throw;                                  // 重新抛出当前异常
    }
}
```

**标准异常层级**（都在 `<stdexcept>` 等头文件里，都继承 `std::exception`）
- `std::logic_error`：程序逻辑错误。子类有 `invalid_argument`、`out_of_range`（`vector::at` 越界抛的就是它）、`length_error`。
- `std::runtime_error`：运行时才能发现的错误。子类有 `overflow_error`、`range_error`、`system_error`。
- 其他：`std::bad_alloc`（`new` 失败）、`std::bad_cast`（`dynamic_cast` 引用版本失败）、`std::bad_variant_access`、`std::bad_optional_access`、`std::bad_function_call`。

**异常安全等级**（从弱到强）
- **无保证**：异常发生后可能泄漏或破坏对象状态。
- **基本保证**（basic）：没有泄漏，对象仍处于有效状态，但状态可能已经变了。
- **强保证**（strong）：要么成功，要么回滚到调用前的状态。常用 copy-and-swap 实现。
- **不抛保证**（nothrow）：绝不抛异常。移动操作、swap、析构应该做到。

**要点**
- `noexcept`：承诺不抛，违反就 `std::terminate()`。析构函数默认隐含 `noexcept`，不要从析构函数里抛异常。
- 构造函数可以抛异常（而且这是报告构造失败的正规方式）。抛出时类的析构函数不会被调用，但已经构造完成的成员会各自析构，所以构造函数里的裸资源要用 RAII 成员管住。
- 老式的动态异常规范 `throw(...)` 在 C++17 起废弃，用 `noexcept` 代替。
- 性能：不抛异常时 `try` 几乎零开销；抛异常很慢。不要用异常做正常的流程控制。

---

## 合上文档，做到这 12 件事

1. vtable 和 vptr 各是什么，动态绑定的触发条件
2. 写出构造函数里调虚函数的例子和输出，并解释原因
3. 什么时候析构函数必须是 `virtual`；`override` 不加会怎样
4. 重载、重写、隐藏三者的区别表；名字隐藏规则
5. 什么是对象切片，怎么避免
6. 四种 cast 的用途和风险
7. 函数模板为什么不能偏特化；SFINAE 是什么
8. `push_back` 和 `emplace_back` 的区别；`map::operator[]` 的副作用
9. `sort`、`binary_search`、`nth_element` 的复杂度；`lower_bound` 和 `upper_bound` 的区别
10. `lock_guard`、`unique_lock`、`scoped_lock` 的区别；条件变量为什么要用带谓词的 `wait`
11. 三种内存序的含义；数据竞争是什么；`volatile` 能不能用于并发
12. C++14、C++17、C++20 各列举 5 个特性；异常安全的三个等级
