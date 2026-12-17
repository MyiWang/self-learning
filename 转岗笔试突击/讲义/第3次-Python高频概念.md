# 第 3 次讲义：Python 高频概念

> 配套 `学习计划.md` 第 3 次（周六上午）。18 个小节对应计划里的 18 条概念清单。
> 语法基础在 `第1次-Python语法.md`，这份只讲「为什么」和「坑」。
> **用法**：每节先看「一句话」和「例子」，合上文档，用自己的话把「笔试表述」说一遍，说不出来再回来看。
> ⚠ 标记的是你诊断时错过或最常考的。

---

## 1. 可变 vs 不可变

**一句话**：可变对象创建后内容能改；不可变对象不能改，任何「修改」都是造一个新对象。

| 不可变 | 可变 |
|---|---|
| `int` `float` `bool` `str` `tuple` `frozenset` `bytes` | `list` `dict` `set` `bytearray` |

```python
a = [1, 2]
b = a
a += [3]
print(b)          # [1, 2, 3]   b 和 a 是同一个列表，改 a 就是改 b

x = "hi"
y = x
x += "!"
print(y)          # 'hi'        字符串不可变，x += 实际造了新对象，y 还指向旧的
```

**为什么重要**：不可变对象可以哈希（能算出一个固定的「指纹」），所以能当字典键、能进集合。

```python
{(1, 2): "ok"}         # 元组能当键
{[1, 2]: "err"}        # TypeError: unhashable type: 'list'
hash((1, [2, 3]))      # TypeError：元组里含可变元素也不可哈希
```

**陷阱**：元组「不可变」指的是元组里的**引用**不能换，引用指向的对象可以变。

```python
t = (1, [2, 3])
t[1].append(4)      # OK，t 变成 (1, [2, 3, 4])
t[1] = [9]          # TypeError
```

**笔试表述**：不可变类型创建后不能修改，对它的「修改」返回新对象。函数传参传的是对象引用，函数内修改可变对象会影响调用者，修改不可变对象不会。

## 2. 可变默认参数（诊断第 2 题，你答对了）

**一句话**：默认值在函数**定义时**求值一次，存在 `函数.__defaults__` 里，之后每次调用复用同一个对象。

```python
def add(x, acc=[]):
    acc.append(x)
    return acc

add(1)                      # [1]
add(2)                      # [1, 2]   不是 [2]
print(add.__defaults__)     # ([1, 2],) 能看到那个共享的列表
```

**修法**

```python
def add(x, acc=None):
    if acc is None:         # 用 None 当「没传」的信号；别写 if not acc，空列表也是假值
        acc = []
    acc.append(x)
    return acc
```

**笔试表述**：只有可变默认值才出问题；`None` / `int` / `str` / `tuple` 做默认值没事。

## 3. 浅拷贝 vs 深拷贝

**一句话**：浅拷贝只复制最外层容器，内层元素还是同一个对象；深拷贝递归复制所有层级。

```python
import copy
a = [[1, 2], [3, 4]]
b = a                 # 不是拷贝，是同一个对象
c = a[:]              # 浅拷贝
d = list(a)           # 浅拷贝
e = copy.copy(a)      # 浅拷贝
f = copy.deepcopy(a)  # 深拷贝

a is b                # True
a is c                # False
a[0] is c[0]          # True    内层还是共享的
a[0] is f[0]          # False   内层也复制了

c[0].append(99)
print(a)              # [[1, 2, 99], [3, 4]]   改 c 的内层，a 也变了
f[0].append(77)       # a 完全不受影响
```

**笔试表述**：赋值 = 绑定同一个对象。浅拷贝（切片、`list()`、`dict()`、`.copy()`、`copy.copy()`）只复制一层。深拷贝（`copy.deepcopy()`）复制所有层。

**陷阱**：`b = a.copy()` 之后 `b.append(x)` 不影响 `a`，但 `b[0].append(x)` 会影响 `a`。

## 4. 一切皆对象；名字绑定；`is` vs `==` ⚠（诊断第 1 题，你错过）

**一句话**：Python 的变量不是「盒子」，是贴在对象上的「名字」；赋值只是把名字贴到另一个对象上。

```python
a = [1, 2]
b = a              # a、b 两个名字贴在同一个列表上
id(a) == id(b)     # True   id() 返回对象的「身份证号」，CPython 里就是内存地址
```

**`is` vs `==`（必背）**

| | `is` | `==` |
|---|---|---|
| 比较什么 | 身份：是不是**同一个对象** | 值：内容是否相等 |
| 等价于 | `id(a) == id(b)` | `a.__eq__(b)` |
| 能否自定义 | 不能 | 能（重写 `__eq__`） |
| 用途 | 判断别名、和 `None` 比 | 一切值比较 |

```python
a = [1, 2]; b = [1, 2]
a is b             # False   两个不同的列表对象
a == b             # True
a = b              # 现在是同一个对象
a is b             # True
x = None
x is None          # True    判断 None 的标准写法，不要写 x == None
```

**你犯过的错**：`is` **不是**类型判断。类型判断是 `isinstance(x, list)`。

**小整数缓存与字符串驻留**（选择题常考）

```python
a = 256; b = 256; a is b       # True   CPython 缓存了 -5~256 的整数
a = 257; b = 257; a is b       # 不确定，见下
s1 = "hello"; s2 = "hello"; s1 is s2   # 通常 True（字面量被驻留），但别依赖
```

`257` 那行为什么不确定：写在同一个代码块里（同一行、同一个函数、同一个脚本文件）时，编译器会把相同的常量合并成一个，结果是 `True`；在交互式解释器里分两行输入，是两个独立的代码块，结果是 `False`。

结论只有一句：**比较值永远用 `==`；`is` 只用来比 `None`，或判断是不是同一个对象。**

**一切皆对象**：数字、字符串、函数、类、模块都是对象，都有 `id`、有类型（`type(x)`）、有属性。

## 5. GIL ⚠（诊断第 3 题，你漏了一半）

**一句话**：GIL（Global Interpreter Lock，全局解释器锁）是 CPython 的一把全局互斥锁，**同一时刻只允许一个线程执行 Python 字节码**。

**为什么要有它**：CPython 用引用计数管理内存，而引用计数不是线程安全的，一把全局锁是最简单的保护。

**它意味着什么**
- 多线程**无法并行**执行纯 Python 的 CPU 密集代码。线程可以跑在不同核上，但只有抢到 GIL 的那个才能执行字节码。注意：**不是绑在一个核上**。
- GIL 在**等待 IO**（文件、网络、`sleep`）时，以及 NumPy 这类 C 扩展做重计算时，会**释放**。所以 IO 密集任务用多线程**仍然有效**。

**并发方案选择（必背）**

| 场景 | 方案 | 模块 |
|---|---|---|
| IO 密集（网络、磁盘） | 多线程 | `threading`、`concurrent.futures.ThreadPoolExecutor` |
| IO 密集、连接数巨大 | 协程 | `asyncio`（`async def` / `await`） |
| CPU 密集 | 多进程 | `multiprocessing`、`ProcessPoolExecutor` |

```python
import asyncio

async def fetch(url):
    await asyncio.sleep(1)             # 等待时让出控制权
    return url

async def main():
    results = await asyncio.gather(fetch("a"), fetch("b"))   # 并发，不是并行

asyncio.run(main())
```

**补充**：3.12 起每个子解释器可以有独立的 GIL（PEP 684）；3.13 起有可选的 free-threaded 构建（没有 GIL）。

**笔试表述**：「Python 多线程是不是没用？」不是。GIL 只限制 CPU 密集任务的并行；IO 密集任务下多线程仍然能提高吞吐。一句话：**IO 密集用线程，CPU 密集用进程。**

## 6. 闭包与晚绑定

**一句话**：闭包 = 内层函数 + 它引用的外层变量；捕获的是变量本身（按引用），所以是**调用时**查值，不是定义时。

```python
def multipliers():
    fs = []
    for i in range(3):
        fs.append(lambda: i * 10)
    return fs

print([f() for f in multipliers()])     # [20, 20, 20]
```

**为什么**：三个 lambda 共享同一个变量 `i`（闭包存的是 `i` 的引用）。调用时循环早已结束，`i == 2`。

**两种修法**

```python
fs.append(lambda i=i: i * 10)           # 修法 1：默认参数在定义时求值

def make(i):                            # 修法 2：用工厂函数给每个 i 一个独立作用域
    return lambda: i * 10
fs.append(make(i))
```

**`nonlocal` 与 `global`**：内层函数只是**读**外层变量不用声明；要**赋值**就必须 `nonlocal x`（外层函数变量）或 `global x`（模块级变量），否则 Python 把它当成新的局部变量。

**可以检查**：闭包函数有 `__closure__` 属性（元组，装着被捕获的变量）；没有闭包的函数该属性是 `None`。

## 7. 装饰器原理

语法见第 1 次讲义 §14。这里只记笔试点：

- `@deco` 等价于 `f = deco(f)`，装饰发生在**定义时**。
- 不带参数的装饰器是两层函数，带参数的是三层。
- `functools.wraps(fn)` 的作用：把原函数的 `__name__`、`__doc__`、`__module__` 等复制到 wrapper 上。不加的话 `f.__name__ == "wrapper"`。
- 多个装饰器：**离函数近的先应用**（从下往上），执行时从上往下。
- 常见用途：计时、日志、缓存（`functools.lru_cache`）、权限校验、注册路由。
- 装饰器也可以是**类**（实现 `__call__`），适合需要保存状态的场景。

```python
class CountCalls:
    def __init__(self, fn):
        self.fn, self.n = fn, 0
    def __call__(self, *args, **kwargs):
        self.n += 1
        return self.fn(*args, **kwargs)

@CountCalls
def hello(): return "hi"

hello(); hello.n        # 2
```

## 8. 生成器

语法见第 1 次讲义 §13。笔试点：

- 生成器函数调用后**不执行**任何代码，返回生成器对象。生成器是**迭代器**的一种。
- `next()` 推进到下一个 `yield`；走完抛 `StopIteration`；`for` 自动处理。
- **只能遍历一次**；没有 `len()`，不能下标。
- 优点：惰性、省内存、能表示无限序列、适合流水线处理。
- `yield from iterable`：委托给子生成器，或把一层可迭代对象展开。
- `gen.send(value)`：恢复执行，并把 `value` 作为 `yield` 表达式的值（旧式协程的写法）。
- 对比：`range()` **不是**生成器，是独立的惰性序列类型，可以重复遍历、有 `len()`、能下标。

## 9. 迭代器协议

**一句话**：**可迭代对象**（Iterable）有 `__iter__`；**迭代器**（Iterator）既有 `__iter__` 又有 `__next__`，而且 `__iter__` 返回自己。

```python
nums = [1, 2, 3]              # 可迭代，但不是迭代器
it = iter(nums)               # iter() 调 nums.__iter__()，得到一个迭代器
next(it)                      # 1   调 it.__next__()
next(it)                      # 2
next(it)                      # 3
next(it)                      # StopIteration
iter(it) is it                # True   迭代器的 __iter__ 返回自己
```

**`for x in obj` 的真实流程**：`it = iter(obj)` → 反复 `next(it)` → 捕获 `StopIteration` 结束。

| 类型 | `__iter__` | `__next__` | 能重复遍历 |
|---|---|---|---|
| `list` / `dict` / `str` | ✅ | ❌ | 能 |
| `range` | ✅ | ❌ | 能 |
| 生成器、`zip` / `map` 对象、打开的文件 | ✅ | ✅ | 不能 |

**关系**：迭代器一定可迭代；可迭代的不一定是迭代器。

**自己写迭代器最省事的办法**：把 `__iter__` 写成生成器函数。

```python
class Countdown:
    def __init__(self, n): self.n = n
    def __iter__(self):
        n = self.n
        while n > 0:
            yield n
            n -= 1

list(Countdown(3))            # [3, 2, 1]
```

## 10. 类属性 vs 实例属性

**一句话**：类属性属于类，所有实例共享；实例属性属于单个实例。查找顺序是**实例字典 → 类 → 父类（沿 MRO）**；通过实例赋值永远写到实例上。

```python
class C:
    count = 0              # 类属性
    items = []             # 可变类属性：危险，所有实例共享

a, b = C(), C()
a.count = 10              # 在实例 a 上新建属性，遮蔽类属性；C.count 仍是 0
C.count = 99              # 改类属性：b.count 变成 99，a.count 仍是 10
a.items.append(1)         # a 没有 items 这个实例属性，所以改的是类属性
print(b.items)            # [1]   b 也看到了
b.items = [2]             # 现在才在 b 上创建实例属性
```

**陷阱**：把可变对象当类属性，又在方法里 `self.items.append(...)`，等于所有实例共用一份数据。

**`__slots__`**：限定实例只能有哪些属性，省内存、访问更快；定义后实例没有 `__dict__`，不能再加别的属性。

## 11. 魔术方法细节

对照表见第 1 次讲义 §10。这里是笔试常考的区别：

**`__repr__` vs `__str__`**
- `__repr__`：给开发者看，目标是「无歧义」，理想情况 `eval(repr(x)) == x`。在交互式解释器里直接敲变量名，显示的就是它。
- `__str__`：给用户看，目标是「好看」。`print()`、`str()`、f-string 的 `{x}` 用它。
- 只定义了 `__repr__` 时，`str()` 也用它。

**`__eq__` 与 `__hash__`**
- 默认两者都基于对象身份。
- 一旦定义 `__eq__`，Python 会把 `__hash__` 设成 `None`，实例变得不可哈希，需要自己定义。
- 约定：`a == b` 则必须 `hash(a) == hash(b)`。
- `__hash__` 只能基于不可变的属性。

**`__getattr__` vs `__getattribute__`**
- `__getattribute__`：**每次**属性访问都调用。`object` 的默认实现负责查实例字典 → 类 → 找不到时调用 `__getattr__`。
- `__getattr__`：只在**常规查找失败后**才调用。做代理、惰性加载用它。
- 在 `__getattribute__` 里写 `self.x` 会无限递归，要用 `super().__getattribute__(x)`。

**`__new__` vs `__init__`**
- `__new__`：**创建**并返回实例，是静态方法，第一个参数是 `cls`，先于 `__init__` 调用。用于不可变类型的子类和单例。
- `__init__`：**初始化**已创建的实例，第一个参数是 `self`，返回 `None`。

```python
class Singleton:                       # 单例：__new__ 的经典用法
    _instance = None
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

Singleton() is Singleton()             # True
```

**`__call__`**：让实例能像函数一样调用，`obj(args)` 等价于 `obj.__call__(args)`。装饰器类靠它。

## 12. 继承与 MRO

语法见第 1 次讲义 §11。笔试点：

- **MRO**（Method Resolution Order，方法解析顺序）：用 **C3 线性化**算法计算，保证子类排在父类前、父类按书写顺序、每个类只出现一次。`类.__mro__` 查看。
- **`super()` 的真实含义**：不是「调父类的方法」，而是「沿 MRO 调当前类的**下一个**类的方法」。菱形继承里它不一定调到书写上的父类。

```python
class A:
    def hello(self): print("A")
class B(A):
    def hello(self): print("B"); super().hello()
class C(A):
    def hello(self): print("C"); super().hello()
class D(B, C):
    def hello(self): print("D"); super().hello()

D().hello()           # 依次打印 D B C A：沿 MRO（D→B→C→A），A 只被调一次
```

**鸭子类型 vs 抽象基类 vs 协议**

| | 鸭子类型 | 抽象基类（ABC） | `typing.Protocol` |
|---|---|---|---|
| 怎么判定 | 有那个方法就行 | 显式继承 + `@abstractmethod` | 有那些方法就算实现 |
| 何时检查 | 运行时，隐式 | 实例化时强制 | 静态检查器 |
| 不实现会怎样 | 调用时 `AttributeError` | `TypeError`，不能实例化 | 类型检查报错，运行时不管 |

- `isinstance(x, cls)` 检查类型（含父类）；`type(x) is cls` 只看确切类型；`issubclass(D, A)` 检查继承关系。
- 多重继承时每个类的 `__init__` 都用 `super().__init__(...)`，让它们沿 MRO 协作。

## 13. 上下文管理器

语法见第 1 次讲义 §8。笔试点：

- 协议：`__enter__` / `__exit__(exc_type, exc, tb)`。
- `__exit__` 返回 `True` 表示吞掉异常；返回 `False` / `None` 表示异常继续传播。
- `with` 保证 `__exit__` 一定被调用，即使块里有 `return` 或抛了异常。
- `contextlib.contextmanager` + 生成器：`yield` 之前是进入，之后是退出；块里的异常会在 `yield` 处抛出，可以 `try/except` 处理。
- `contextlib.suppress(ValueError)` 忽略指定异常；`contextlib.ExitStack()` 动态管理任意多个上下文。

## 14. 异常

语法和层级图见第 1 次讲义 §7。笔试点：

- `except` 顺序：具体异常在前，宽泛在后。
- `else` 只在没有异常时执行，用来缩短 `try` 块；`finally` 一定执行，做清理。
- `finally` 里出现 `return` / `break` / `continue` 会吞掉异常，是坑。
- `raise ... from e` 显式设置 `__cause__`；`except` 块里裸 `raise` 重新抛出当前异常。
- 自定义异常继承 `Exception`，不要继承 `BaseException`。
- 两种风格：**LBYL**（Look Before You Leap，先检查再操作）和 **EAFP**（Easier to Ask Forgiveness than Permission，先做，出错再处理）。Python 社区偏好 EAFP。
- 3.11 起 `try/except` 在不抛异常时几乎零开销；抛异常本身仍然较慢，不要拿异常做正常流程控制。

## 15. 作用域 LEGB

**一句话**：查找一个名字的顺序是 Local（函数内）→ Enclosing（外层函数）→ Global（模块）→ Built-in（内置）。

```python
x = "global"                # G
def outer():
    x = "enclosing"         # E
    def inner():
        print(x)            # 没有局部 x → 找 E → 打印 enclosing
    inner()
outer()
print(len("abc"))           # B：len 是内置名字
```

**规则**
- 函数里只要**赋值**过某个名字（`=`、`+=`、`import`、`def`、`for` 的循环变量），它就被认定为**局部变量**，哪怕赋值语句在后面。

```python
x = 10
def f():
    print(x)       # UnboundLocalError！下一行对 x 赋值，x 被判为局部变量，但此时还没绑定
    x = 20
```

- 模块级的 `if` / `for` / `while` **不**创建作用域（只有函数、类、模块、lambda 创建作用域）。

```python
for i in range(3): pass
print(i)           # 2   循环变量泄漏到外面（推导式不会）
```

- 类体是一个特殊作用域：类体里定义的名字，方法里**看不到**。

```python
class C:
    y = 1
    def m(self): return y     # NameError：要写 self.y 或 C.y
```

## 16. 垃圾回收

**一句话**：CPython 主要靠**引用计数**（每个对象记着有多少个名字指向自己，归零立即回收），再用**分代垃圾回收器**处理引用计数搞不定的**循环引用**。

```python
import sys
a = [1, 2]
sys.getrefcount(a)     # 2（a 本身 + getrefcount 的临时参数）
b = a
sys.getrefcount(a)     # 3
```

**循环引用**

```python
class Node:
    def __init__(self): self.other = None

x, y = Node(), Node()
x.other, y.other = y, x     # 互相引用，各自计数永远 ≥ 1
del x, y                    # 引用计数不会归零，要靠分代 GC 回收
```

**要点**
- 分三代（0、1、2）：新对象在第 0 代，熬过一次回收就晋升一代；越年轻的代回收越频繁。
- `gc.collect()` 手动触发；`gc.disable()` 关掉分代 GC（引用计数照常工作）。
- `__del__`：对象销毁时调用。时机不确定，不要依赖它做关键清理，用 `with` 或 `try/finally`。
- `weakref`：弱引用不增加引用计数，对象被回收时弱引用自动失效。用于缓存、观察者。

```python
import weakref
cache = weakref.WeakValueDictionary()   # 值被回收时，条目自动消失
```

- 引用计数只是 CPython 的实现细节，PyPy、Jython 用的是别的 GC，所以「对象立即销毁」不能跨实现依赖。

## 17. 性能常识

| 操作 | 复杂度 | 说明 |
|---|---|---|
| `list.append(x)` | O(1) 均摊 | 尾部追加 |
| `list.insert(0, x)` / `pop(0)` | O(n) | 头部操作要挪动全部元素，用 `deque` |
| `x in list` | O(n) | 线性扫描，改用 `set` / `dict` |
| `x in set` / `dict[k]` | O(1) 平均 | 哈希表 |
| `list + list` | O(n+m) | 造新列表 |
| `''.join(parts)` | O(n) | 大量拼接用它，别循环 `+=` |

**`sorted()` vs `list.sort()`**：`sorted()` 返回新列表，能接任何可迭代对象；`list.sort()` 原地排序，返回 `None`。两者都**稳定**（相等元素保持原顺序）；`key=` 指定排序依据，`reverse=True` 降序。

**`append` vs `extend` vs `+`**：`append(x)` 把 `x` 整体作为一个元素；`extend(xs)` 把 `xs` 的元素逐个加进去；`+` 造新列表。

**字典保序**：3.7+ 插入顺序即遍历顺序（3.6 是 CPython 的实现细节）。

**遍历时不能改字典大小**：会抛 `RuntimeError: dictionary changed size during iteration`。要删键就遍历 `list(d.items())` 的副本，或先收集再删。

## 18. 常用库速记

语法表见第 1 次讲义 §17。笔试点：

- `collections.defaultdict(工厂)`：键不存在时调用工厂函数造默认值。`Counter` 是 `dict` 的子类，`most_common(n)` 取前 n。
- `collections.deque`：单个 `append` / `pop` 操作是原子的（CPython），但多个线程共享使用仍要自己加锁；`maxlen` 可做定长环形缓冲。
- `functools.lru_cache`：按参数缓存返回值，参数必须可哈希；递归去重的神器。`functools.cache` 是 `lru_cache(maxsize=None)` 的简写（3.9+）。
- `functools.partial`：固定部分参数，返回新的可调用对象。
- `functools.reduce`：累积计算，Python 3 要从 `functools` 导入。
- `itertools`：全是返回迭代器的惰性工具，省内存。
- `dataclasses`：`asdict()` 转字典，`replace()` 创建改了几个字段的副本。
- `typing`：`Optional[X]` 等价于 `X | None`；`Union[A, B]` 等价于 `A | B`；常用 `Any`、`TypeVar`、`Protocol`、`Callable[[int], str]`。
- `pathlib`：面向对象的路径操作，替代 `os.path`。

---

## 合上文档，做到这 10 件事

1. 可变 / 不可变各举 4 个；元组里装列表会发生什么
2. 写出可变默认参数的坑和修法
3. 对嵌套列表，`a[:]`、`copy.copy`、`copy.deepcopy` 的区别
4. 默写 `is` vs `==` 表格；`256 is 256` 和 `257 is 257` 怎么说
5. GIL 一句话 + 三种并发方案的选择表
6. 写出会输出 `[20, 20, 20]` 的闭包代码和两种修法
7. 可迭代 vs 迭代器在方法上的区别；哪些内置类型是迭代器
8. 实例属性的查找顺序；在实例上给类属性赋值会怎样
9. `__getattr__` vs `__getattribute__`；`__new__` vs `__init__`
10. 写出会抛 `UnboundLocalError` 的最小例子并解释
