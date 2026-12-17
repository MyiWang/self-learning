# 第 1 次讲义：Python 语法肌肉记忆恢复

> 配套 `学习计划.md` 第 1 次。17 个小节对应计划里的 17 条概念清单。
> **用法**：每节先看「一句话」和「例子」，然后**合上文档**，照「手写任务」自己写一遍，写不出来再回来看。
> 只看不写等于没学——你的问题是「精确度丢了」，精确度只能靠闭卷写找回来。

---

## 1. 推导式

**一句话**：用一行 `for` 直接造出一个新序列，比手写 `append` 循环更短也更快。

```python
nums = [1, 2, 3, 4, 5]

squares = [x * x for x in nums]                       # [1, 4, 9, 16, 25]
evens   = [x for x in nums if x % 2 == 0]             # [2, 4]
pairs   = {x: x * x for x in nums}                    # 字典推导式 {1: 1, 2: 4, ...}
unique  = {x % 3 for x in nums}                       # 集合推导式 {0, 1, 2}
flat    = [y for row in [[1, 2], [3, 4]] for y in row]  # [1, 2, 3, 4]，双重 for
gen     = (x * x for x in nums)                       # 生成器表达式：惰性，只能遍历一次
```

**读法**：`[表达式 for 变量 in 可迭代 if 条件]`。双重 `for` 从左往右读，左边的在外层。

**陷阱**
- 生成器表达式单独用时必须加括号；作为函数唯一实参时可以省：`sum(x * x for x in nums)`。
- 推导式有独立作用域，循环变量 `x` 不会泄漏到外面（普通 `for` 循环会）。
- 字典推导式是 `键: 值`，别写成元组。

**手写任务**：一行把 `["a", "b", "c"]` 变成 `{"a": 0, "b": 1, "c": 2}`。（提示：`enumerate`）

## 2. 切片与负索引

**一句话**：`seq[start:stop:step]`，含头不含尾；负数从末尾数；切片的结果是一个新对象。

```python
s = [0, 1, 2, 3, 4, 5]
s[1:4]      # [1, 2, 3]
s[:3]       # [0, 1, 2]
s[3:]       # [3, 4, 5]
s[-2:]      # [4, 5]      最后两个
s[::2]      # [0, 2, 4]
s[::-1]     # [5, 4, 3, 2, 1, 0]   反转
s[:]        # 浅拷贝
s[10:20]    # []          切片越界不报错
s[10]       # IndexError  单索引越界才报错
```

**陷阱**
- 切片越界不报错，索引越界报 `IndexError`。
- `s[:]` 是**浅**拷贝：外层是新列表，嵌套的内层列表还是同一个对象。
- 字符串、元组也能切片，结果类型不变。

**手写任务**：`s = list(range(10))`，写出 `s[-3:]`、`s[::-2]` 的结果。

## 3. 解包

**一句话**：把序列的元素按位置拆给多个变量，星号收走多余的。

```python
a, b = 1, 2
a, b = b, a                    # 交换，不需要临时变量

first, *rest = [1, 2, 3, 4]    # first=1, rest=[2, 3, 4]
*init, last = [1, 2, 3, 4]     # init=[1, 2, 3], last=4
a, *mid, c = [1, 2, 3, 4, 5]   # a=1, mid=[2, 3, 4], c=5

for k, v in {"x": 1}.items():  # 遍历时解包
    print(k, v)
```

**调用函数时反过来：把容器拆开**

```python
def f(a, b, c): return a + b + c
f(*[1, 2, 3])                  # 等价于 f(1, 2, 3)
f(**{"a": 1, "b": 2, "c": 3})  # 等价于 f(a=1, b=2, c=3)
```

**陷阱**：数量对不上抛 `ValueError`；一个解包里星号最多一个。

## 4. 函数参数

**一句话**：定义时 `*args` 把多余的位置参数收成元组，`**kwargs` 把多余的关键字参数收成字典；顺序固定。

```python
def f(a, b=1, *args, c, d=4, **kwargs):
    #  a        位置或关键字参数
    #  b        带默认值
    #  *args    多余的位置参数 → 元组
    #  c        仅关键字参数：* 之后必须写名字传
    #  d        仅关键字参数，带默认值
    #  **kwargs 多余的关键字参数 → 字典
    print(a, b, args, c, d, kwargs)

f(1, 2, 3, 4, c=5, x=6)        # 1 2 (3, 4) 5 4 {'x': 6}
```

```python
def div(a, /, b):              # / 之前是「仅位置参数」（3.8+）
    return a / b
div(1, 2)                      # OK
div(a=1, b=2)                  # TypeError：a 不能用关键字传
```

**笔试表述**：参数定义顺序是 位置参数 → 默认参数 → `*args` → 仅关键字参数 → `**kwargs`。调用时关键字实参必须在位置实参之后。

**陷阱**
- 默认参数只在**定义时**求值一次 → 可变默认参数陷阱（第 3 次讲义 §2）。
- 可变类型不要做默认值，用 `None` 哨兵。

## 5. f-string

**一句话**：`f"..."` 里用 `{}` 嵌表达式，3.6+ 支持，是现在拼字符串的标准写法。

```python
name, pi, n = "Ada", 3.14159, 42
f"hello {name}"                 # 'hello Ada'
f"{pi:.2f}"                     # '3.14'       保留两位小数
f"{n:05d}"                      # '00042'      补零到 5 位
f"{1000000:,}"                  # '1,000,000'  千分位
f"{pi=}"                        # 'pi=3.14159' 自动带变量名（3.8+），调试利器
f"{name!r}"                     # "'Ada'"      !r 调 repr()，带引号
f"{name.upper()}"               # 'ADA'        可以调方法
f"{'even' if n % 2 == 0 else 'odd'}"   # 'even' 可以放条件表达式
f"{{literal}}"                  # '{literal}' 输出花括号本身要写两遍
```

**陷阱**
- `!r` 得到 `repr()`（开发者看的表示，带引号），`!s` 得到 `str()`（用户看的）。
- 3.12 之前 `{}` 里的引号不能和外层相同：外层双引号，里面用单引号。

## 6. str 与 bytes

**一句话**：`str` 是文本，`bytes` 是字节序列（0~255 的整数）；靠 `encode` / `decode` 互转，不能混用。

```python
s = "中文abc"
b = s.encode("utf-8")       # b'\xe4\xb8\xad\xe6\x96\x87abc'
b.decode("utf-8")           # '中文abc'
len(s)                      # 5   字符数
len(b)                      # 9   字节数（一个汉字 3 字节）
b[0]                        # 228 索引得到整数
b[0:3]                      # b'\xe4\xb8\xad'  切片得到 bytes
b"abc" + "abc"              # TypeError，不能拼接
r"C:\new\table"             # 原始字符串：反斜杠不转义，正则和 Windows 路径常用
```

**陷阱**
- 文件读写要选对模式：`"r"` / `"w"` 是文本，`"rb"` / `"wb"` 是字节。
- 网络传输、文件内容在硬盘上都是 bytes。
- `str(b)` 不是解码，得到的是 `b'...'` 这种显示用的字符串。

## 7. 异常

**一句话**：`try` 里放可能出错的代码，`except` 按类型接住，`else` 在没出错时执行，`finally` 无论如何都执行。

```python
class AppError(Exception):                   # 自定义异常：继承 Exception
    def __init__(self, msg, code=1):
        super().__init__(msg)
        self.code = code

def load(path):
    try:
        f = open(path)                       # 可能抛 FileNotFoundError
    except FileNotFoundError as e:           # 捕获特定异常，e 是异常对象
        print("no file:", e)
    except (OSError, ValueError) as e:       # 可以一次捕获多种
        raise AppError("bad input", code=2) from e    # 转成自定义异常，保留原因
    else:                                    # 只在 try 没抛异常时执行
        print("opened ok")
    finally:                                 # 无论如何都执行，用来收尾
        print("cleanup")

raise ValueError("must be positive")         # 主动抛出
```

**笔试表述**：`else` 只在 `try` 没有抛异常时运行；`finally` 无论如何都运行，即使 `try` 里有 `return` 也会先执行它。`raise ... from e` 把原异常记为 `__cause__`，保留因果链。

**异常层级（要记）**

```text
BaseException
├── SystemExit
├── KeyboardInterrupt
└── Exception
    ├── ArithmeticError ── ZeroDivisionError
    ├── LookupError ── IndexError, KeyError
    ├── ValueError ── UnicodeError
    ├── TypeError
    ├── NameError ── UnboundLocalError
    ├── AttributeError
    ├── OSError ── FileNotFoundError, PermissionError
    ├── RuntimeError ── RecursionError
    └── StopIteration
```

**陷阱**
- 裸 `except:` 会连 `Ctrl-C` 和 `SystemExit` 都吞掉，至少写 `except Exception:`。
- 多个 `except` 时子类在前、父类在后，否则父类先截胡。
- `finally` 里写 `return` 会吃掉 `try` 里的 `return` 和异常，是坑。

## 8. with 与上下文管理器

**一句话**：`with` 保证「进入时拿资源、退出时一定释放」，不管中间有没有抛异常；靠的是对象的 `__enter__` 和 `__exit__` 两个方法。

```python
with open("data.txt", encoding="utf-8") as f:   # 离开 with 块自动 close
    text = f.read()

with open("a.txt") as fa, open("b.txt") as fb:  # 多个对象写一行
    ...

class Timer:                                    # 自己写一个上下文管理器
    def __enter__(self):
        print("start")
        return self                             # as 后面拿到的就是这个返回值
    def __exit__(self, exc_type, exc, tb):      # 三个参数：异常的类型 / 对象 / 追溯信息
        print("end")
        return False        # True 表示吞掉异常；False / None 表示继续往外抛

with Timer() as t:
    print("working")        # 打印 start / working / end
```

```python
from contextlib import contextmanager

@contextmanager
def timer():                # 用生成器写上下文管理器，更短
    print("start")
    try:
        yield               # yield 之前 = __enter__，之后 = __exit__
    finally:
        print("end")
```

**陷阱**：`__exit__` 返回真值会吞掉异常；`as x` 拿到的是 `__enter__` 的返回值。

## 9. 类

**一句话**：`class` 是对象的模板；`__init__` 是初始化方法（创建实例的是 `__new__`）；`self` 就是实例自己，定义时必须写出来。

```python
class Dog:
    species = "Canis"                 # 类属性：所有实例共享

    def __init__(self, name, age=1):  # 实例方法，第一个参数是 self
        self.name = name              # 实例属性：每个实例自己一份
        self.age = age

    def bark(self):                   # 实例方法
        return f"{self.name} woof"

    @property
    def human_age(self):              # 像属性一样用：d.human_age，不加括号
        return self.age * 7

    @human_age.setter
    def human_age(self, value):
        self.age = value // 7

    @classmethod
    def puppy(cls, name):             # 第一个参数是类本身 cls；常用作「另一种构造方式」
        return cls(name, age=0)

    @staticmethod
    def is_valid_name(name):          # 不自动传 self 也不传 cls；只是放在类里的普通函数
        return len(name) > 0

d = Dog("Rex", 3)
d.name             # 'Rex'
d.species          # 'Canis'    实例上没有，沿类找
d.bark()           # 'Rex woof'
d.human_age        # 21
Dog.puppy("Bit")   # 用类调用工厂方法
```

**三种方法的区别（必背）**

| 装饰器 | 第一个参数 | 能访问什么 | 典型用途 |
|---|---|---|---|
| 无（实例方法） | `self` | 实例 + 类 | 操作实例数据 |
| `@classmethod` | `cls` | 只有类 | 工厂方法、替代构造器 |
| `@staticmethod` | 无 | 都不自动传 | 和类相关的工具函数 |

**陷阱**
- `d.bark()` 等价于 `Dog.bark(d)`。
- `__init__` 不能有返回值；一个类里写多个 `__init__`，后面的覆盖前面的。
- 类属性 vs 实例属性的坑见第 3 次讲义 §10。

## 10. 魔术方法

**一句话**：双下划线包围的方法是 Python 的约定「协议」，让你自己的类用起来像内置类型。

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):               # 给开发者看的明确表示，解释器里直接敲变量名显示的就是它
        return f"Vector({self.x!r}, {self.y!r})"

    def __str__(self):                # 给用户看的好看字符串，print() 用它
        return f"({self.x}, {self.y})"

    def __eq__(self, other):          # 让 == 生效
        return (self.x, self.y) == (other.x, other.y)

    def __hash__(self):               # 定义了 __eq__ 就要定义它，否则实例不可哈希
        return hash((self.x, self.y))

    def __add__(self, other):         # 让 + 生效
        return Vector(self.x + other.x, self.y + other.y)

    def __len__(self):                # 让 len() 生效
        return 2

    def __getitem__(self, i):         # 让 v[0] 生效，同时让实例变成可迭代
        return (self.x, self.y)[i]

    def __iter__(self):               # 让 for 循环生效
        yield self.x
        yield self.y

    def __call__(self, scale):        # 让实例能像函数一样调用：v(2)
        return Vector(self.x * scale, self.y * scale)
```

**必背对照表**

| 你写的 | Python 实际调用 |
|---|---|
| `len(v)` | `v.__len__()` |
| `v == w` | `v.__eq__(w)` |
| `v + w` | `v.__add__(w)` |
| `v[0]` | `v.__getitem__(0)` |
| `for x in v` | `iter(v)`，然后反复 `v.__next__()` |
| `"a" in v` | `v.__contains__("a")`，没有就退化为迭代 |
| `v(3)` | `v.__call__(3)` |
| `repr(v)` / `str(v)` | `__repr__` / `__str__`（没有 `__str__` 时退回 `__repr__`） |
| `bool(v)` | `v.__bool__()`，没有就看 `__len__()` |

**陷阱**
- 只定义一个的话定义 `__repr__`，`str()` 会跟着用它。
- 定义了 `__eq__` 没定义 `__hash__`，实例不可哈希（不能当字典键、不能进集合）。
- `__new__` 创建实例（静态方法），`__init__` 初始化实例。

## 11. 继承

**一句话**：子类自动拥有父类的属性和方法，可以重写，也可以用 `super()` 调父类版本；查找顺序由 MRO 决定。

```python
class Animal:
    def __init__(self, name):
        self.name = name
    def speak(self):
        return "..."

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)        # 调父类 __init__；别写死 Animal.__init__(self, name)
        self.breed = breed
    def speak(self):                  # 重写
        return "woof"

class Bird(Animal):
    def speak(self):
        return "chirp"

def make_sound(a):                    # 鸭子类型：只看有没有 speak 方法，不看类型
    return a.speak()

make_sound(Dog("Rex", "lab"))         # 'woof'
make_sound(Bird("Tweety"))            # 'chirp'
```

```python
from abc import ABC, abstractmethod

class Storage(ABC):                   # 抽象基类：强制子类实现某些方法
    @abstractmethod
    def save(self, data): ...
    @abstractmethod
    def load(self): ...

class MemoryStorage(Storage):
    def save(self, data): ...
    def load(self): ...

Storage()            # TypeError：抽象类不能实例化
MemoryStorage()      # OK
```

**MRO（方法解析顺序）**：多继承时按 C3 线性化算法排列，`类.__mro__` 可以看。简单说：自己 → 从左到右的父类 → 更上层；子类永远排在它的父类前面。

```python
class A:        def who(self): return "A"
class B(A):     def who(self): return "B"
class C(A):     def who(self): return "C"
class D(B, C):  pass

D().who()        # 'B'：先 B 后 C
D.__mro__        # (D, B, C, A, object)
```

**陷阱**：`super()` 的真实含义是「沿 MRO 调下一个类」，不是「调父类」。菱形继承时会出乎意料，见第 3 次讲义 §12。

## 12. 一等函数、lambda、闭包

**一句话**：函数是对象，能赋值、传参、返回；内层函数引用外层函数的变量就是闭包；`lambda` 是一行的小匿名函数。

```python
def square(x): return x * x
f = square                          # 函数赋给变量
f(3)                                # 9
sorted([3, -1, 2], key=abs)         # 函数当参数：[-1, 2, 3]

add = lambda a, b: a + b            # lambda 参数: 表达式；表达式的值就是返回值
add(2, 3)                           # 5
sorted(["ccc", "a", "bb"], key=lambda w: len(w))   # 最常见用法：当 key
```

```python
def make_counter():
    count = 0
    def inc():                      # 闭包：内层函数引用了外层的 count
        nonlocal count              # 要修改外层变量必须声明；只读不用
        count += 1
        return count
    return inc

c = make_counter()
c(); c()                            # 1, 2；再调一次 make_counter() 会得到独立的 count

x = 1
def set_x():
    global x                        # 要修改模块级变量必须声明
    x = 2
```

**陷阱**
- 闭包是**晚绑定**：内层函数用的是变量「调用时」的值，不是「定义时」的值。例子和修法见第 3 次讲义 §6。
- 函数里只要对某变量**赋值**，Python 就把它当局部变量；想改外层的要 `nonlocal` 或 `global`，否则 `UnboundLocalError`。
- `lambda` 只能写一个表达式，没有赋值、没有 `return`、没有 `if` 语句，但可以用条件表达式 `a if cond else b`。

## 13. 生成器

**一句话**：带 `yield` 的函数是生成器函数，调用它不执行代码而是返回一个生成器；每次 `next()` 走到下一个 `yield` 处暂停，把值交出去。

```python
def fib():
    a, b = 0, 1
    while True:             # 无限序列也不怕，因为是惰性的
        yield a
        a, b = b, a + b

g = fib()                   # 此时函数体一行都没执行
next(g); next(g); next(g)   # 0, 1, 1
[next(g) for _ in range(5)] # [2, 3, 5, 8, 13]

def chain(a, b):
    yield from a            # 把另一个可迭代对象逐个吐出来（委托）
    yield from b
list(chain([1, 2], "ab"))   # [1, 2, 'a', 'b']

squares = (x * x for x in range(10 ** 8))   # 生成器表达式：不占内存
next(squares)               # 0
```

**执行流程（笔试常考）**：遇到 `yield` 暂停并交出值；下次 `next()` 从 `yield` 之后**继续**；函数走完抛 `StopIteration`，`for` 循环接住它并正常结束。

**生成器 vs 列表**：惰性（用到才算）、省内存、只能向前遍历一次。

**陷阱**
- 只能消费一次：`list(g)` 之后再 `list(g)` 得到 `[]`。
- `return value` 会结束生成器，`value` 成为 `StopIteration` 的参数，`for` 循环看不到它。
- 生成器没有 `len()`，不能下标访问。

## 14. 装饰器

**一句话**：装饰器是「接收函数、返回新函数」的函数；`@deco` 只是 `f = deco(f)` 的语法糖。

```python
import functools
import time

def timer(fn):
    @functools.wraps(fn)               # 保住原函数的 __name__、__doc__ 等
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = fn(*args, **kwargs)
        print(f"{fn.__name__} took {time.perf_counter() - start:.3f}s")
        return result
    return wrapper

@timer                                  # 等价于 slow = timer(slow)
def slow(n):
    return sum(range(n))

slow(10 ** 6)
```

**带参数的装饰器：三层嵌套**（收参数 → 收函数 → 返回 wrapper）

```python
def retry(times=3):
    def deco(fn):
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            for attempt in range(times):
                try:
                    return fn(*args, **kwargs)
                except Exception:
                    if attempt == times - 1:
                        raise
        return wrapper
    return deco

@retry(times=3)
def flaky(): ...
```

**多个装饰器的顺序（笔试常考）**

```python
def a(fn): print("a wraps"); return fn
def b(fn): print("b wraps"); return fn

@a
@b
def f(): pass
# 打印 b wraps / a wraps：离函数近的 @b 先应用；执行时从上往下
```

**陷阱**
- 不带参数的装饰器是两层，带参数的是三层。
- 不加 `functools.wraps`，装饰后的函数 `__name__` 变成 `wrapper`。
- 装饰发生在**函数定义时**，不是调用时。
- 要装饰实例方法，wrapper 必须用 `*args, **kwargs` 接参数（里面有 `self`）。

## 15. 模块与包

**一句话**：一个 `.py` 文件就是一个模块，一个带 `__init__.py` 的目录是一个包；`import` 时模块顶层代码只执行一次，之后从缓存里取。

```python
import os                          # 导入整个模块，使用时写 os.getcwd()
import numpy as np                 # 起别名
from collections import Counter    # 只导入一个名字，直接用 Counter()
from math import *                 # 导入所有公开名字：别这么写，污染命名空间
from . import sibling              # 相对导入，只能在包内部用
from .helpers import util

if __name__ == "__main__":         # 直接运行这个文件时为 True；被 import 时为 False
    main()
```

**`__name__` 机制**：每个模块都有 `__name__`。直接运行时它等于 `"__main__"`，被导入时等于模块名。所以用它区分「自己是入口」还是「被别人当库用」。

**包结构**

```text
mypkg/
├── __init__.py        # 有它才是包（3.3+ 可省略，建议保留）；导入包时先执行它
├── core.py
└── utils/
    ├── __init__.py
    └── text.py

from mypkg.utils.text import slugify
```

**陷阱**
- `import x.y` 之后要用全名 `x.y.z`；`from x import y` 把 `y` 绑定到当前命名空间。
- 两个模块互相 `import` 会循环导入出错；解决办法是把导入语句挪到函数内部，或抽到第三个模块。
- `__all__ = ["a", "b"]` 控制 `from m import *` 导出哪些名字。
- 模块查找顺序看 `sys.path`：脚本所在目录 → 环境变量 `PYTHONPATH` → 标准库 → site-packages。

## 16. 现代 Python

**一句话**：类型注解、`dataclass`、`enum`、`match` 是现在写 Python 的标配，笔试以「认得、会写基本用法」为主。

```python
def greet(name: str, times: int = 1) -> list[str]:     # 3.9+ 内置类型可直接当注解
    return [f"hi {name}"] * times

def find(ids: dict[str, int], key: str) -> int | None: # 3.10+，等价于 Optional[int]
    return ids.get(key)

x: int = 0                          # 变量注解
```

```python
from dataclasses import dataclass, field

@dataclass                          # 自动生成 __init__、__repr__、__eq__
class Point:
    x: int
    y: int = 0                      # 有默认值的字段必须放后面
    tags: list[str] = field(default_factory=list)   # 可变默认值必须这样写

Point(1, 2)                         # Point(x=1, y=2, tags=[])
```

```python
from enum import Enum, auto

class Color(Enum):
    RED = 1
    GREEN = 2
    BLUE = auto()                   # 自动编号

Color.RED.name      # 'RED'
Color.RED.value     # 1
Color(1)            # <Color.RED: 1>，按值反查
list(Color)         # 所有成员
```

```python
def handle(cmd):                    # match 语句：3.10+，比一长串 if/elif 清楚
    match cmd.split():
        case ["go", direction]:
            return f"go {direction}"
        case ["goto", x, y]:
            return f"goto {x},{y}"
        case [*rest] if len(rest) > 3:
            return "too many"
        case _:
            return "unknown"
```

**陷阱**
- 类型注解**运行时不检查**，靠 `mypy` / `pyright` 静态检查。
- `dataclass` 字段直接写 `= []` 会抛 `ValueError`，必须用 `field(default_factory=list)`。
- `match` 是结构匹配不是 `switch`，不会贯穿；`case _` 是兜底。

## 17. 常用标准库

```python
from collections import namedtuple, deque, Counter, defaultdict

Point = namedtuple("Point", "x y")           # 不可变的轻量记录：Point(1, 2).x
q = deque([1, 2, 3]); q.appendleft(0)        # 两端都能 O(1) 操作的队列
Counter("abca")                              # Counter({'a': 2, 'b': 1, 'c': 1})
Counter("abca").most_common(1)               # [('a', 2)]
d = defaultdict(list); d["k"].append(1)      # 键不存在时自动建默认值
defaultdict(int)["missing"]                  # 0
```

```python
from itertools import chain, groupby, product, combinations, islice

list(chain([1, 2], [3]))                      # [1, 2, 3]
list(product("ab", "12"))                     # 笛卡尔积 4 组
list(combinations([1, 2, 3], 2))              # [(1, 2), (1, 3), (2, 3)]
list(islice(range(100), 2, 5))                # [2, 3, 4]，对迭代器切片
[k for k, _ in groupby("aaabbc")]             # ['a', 'b', 'c']
```

```python
from functools import lru_cache, partial, reduce

@lru_cache(maxsize=None)                      # 缓存函数结果，递归神器
def fib(n): return n if n < 2 else fib(n - 1) + fib(n - 2)

add3 = partial(lambda a, b: a + b, 3)        # 固定部分参数：add3(4) == 7
reduce(lambda a, b: a * b, [1, 2, 3, 4])      # 24
```

```python
from pathlib import Path
p = Path("data") / "a.txt"                    # 用 / 拼路径，跨平台
p.read_text(encoding="utf-8"); p.write_text("x")
p.exists(); p.suffix; p.parent; p.stem
sorted(Path(".").glob("*.py"))
```

```python
import json, re
json.dumps({"a": 1}, ensure_ascii=False, indent=2)   # 对象 → 字符串
json.loads('{"a": 1}')                               # 字符串 → 对象
re.findall(r"\d+", "a1b22")                  # ['1', '22']
re.sub(r"\s+", " ", "a  b")                  # 'a b'
```

**常考点**：`deque` vs `list`（两端 O(1) vs 头部 O(n)）；`Counter` / `defaultdict` 的默认行为；`lru_cache` 的作用；`json.dumps` vs `json.dump`（带 `s` 得到字符串，不带 `s` 写文件）。

---

## 合上文档，做到这 12 件事

1. 一行写出字典推导式：`["a", "b", "c"]` → `{"a": 0, "b": 1, "c": 2}`
2. `s = list(range(10))`：`s[-3:]`、`s[::-1]`、`s[::2]` 各是什么
3. `a, *b, c = range(5)` 的结果
4. 写出 `def f(a, b=1, *args, c, d=4, **kwargs)` 的参数分类，以及参数定义顺序
5. f-string：保留两位小数、补零到 5 位、显示 `变量名=值`
6. `"中文".encode("utf-8")` 的长度是几
7. `try / except / else / finally` 各在什么时候执行
8. 写一个 `@property` + `setter`
9. `@staticmethod` vs `@classmethod` 一句话
10. `__repr__` vs `__str__` 一句话
11. 徒手写带参数的装饰器（三层）
12. 生成器和列表的三个区别；`yield from` 的作用
