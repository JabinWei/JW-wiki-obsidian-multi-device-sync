---
type: card
status: 已完成
aliases: [双分派, 反射方法, __radd__, 运算符协商, operator dispatch, reflected methods]
tags: [编程语言, Python]
created: 2026-11-17
updated: 2026-11-19
---

![[operator-dispatch-coverImage-v2.png|banner]]

## 💡 核心概念

==Python 二元运算符（`a + b`、`a == b` 等）执行时，先问左边 `type(a).__add__(a, b)`；左边返回 `NotImplemented` 再问右边 `type(b).__radd__(b, a)`；两边都不行才抛错==。这套"先问左边、不行再问右边"的协议叫**双分派（dual dispatch）/ 运算符协商**，让内置类型和自定义类无需事先认识对方也能运算。

---

## 🔍 详细说明

### 一、为什么需要协商

`3 + Fraction(1, 2)` 里，`int` 是 Python 早就编译好的内置类型，它根本不知道你后面会写一个 `Fraction` 类。所以 `int.__add__` 收到右边是 `Fraction` 时只能返回 ` NotImplemented `。Python 的解法是：

1. 先问左边："你会加这个右边的东西吗？"
2. 左边说"不会"（返回 `NotImplemented`）
3. 再问右边："那你来加左边的东西，行不？"
4. 右边用 `__radd__`（反射版本）处理

### 二、完整双分派流程（以 `a + b` 为例）

```
a + b
   │
   ▼
1. 调用 type(a).__add__(a, b)     ← 简写 a.__add__(b)
   ├── 返回真正结果 → 结束
   └── 返回 NotImplemented → 步骤 2
   ▼
2. 调用 type(b).__radd__(b, a)    ← 简写 b.__radd__(a)
   │  注意：self 仍然是 b，other 变成了 a
   ├── 返回真正结果 → 结束
   └── 返回 NotImplemented → 步骤 3
   ▼
3. TypeError: unsupported operand type(s) for +
```

> 🔑 **关键规则**：只要任一边返回**非 `NotImplemented`** 的值，协商就停止；只有两边都返回 `NotImplemented` 才报错。

### 三、反射方法表

每个二元运算符都有一个 `r` 前缀的反射版本：

| 运算符  | 左方法            | 右方法（反射）         |
| ---- | -------------- | --------------- |
| `+`  | `__add__`      | `__radd__`      |
| `-`  | `__sub__`      | `__rsub__`      |
| `*`  | `__mul__`      | `__rmul__`      |
| `/`  | `__truediv__`  | `__rtruediv__`  |
| `//` | `__floordiv__` | `__rfloordiv__` |
| `%`  | `__mod__`      | `__rmod__`      |
| `**` | `__pow__`      | `__rpow__`      |

### 四、反射方法到底算什么？

反射不是"重复造轮子"，而是**在操作数顺序被反转后告诉你该怎么算**。对可交换/不可交换运算，含义完全不同：

| 运算符 | `__xxx__` 算的是 | `__rxxx__` 算的是 | 顺序反转后 |
|--------|-----------------|-----------------|----------|
| `+` | `self + other` | `other + self` | 不变（可交换） |
| `*` | `self * other` | `other * self` | 不变（可交换） |
| `-` | `self - other` | `other - self` | **变了** |
| `/` | `self / other` | `other / self` | **变了** |
| `**` | `self ** other` | `other ** self` | **变了** |

减法的反射必须把顺序反过来写——见下面 `Meter` 例子。

### 五、`==` 的特殊之处

`==` 是最特殊的协商：

1. **兜底不同**：`+` 协商失败抛 `TypeError`，`==` 协商失败回退到 `a is b`（永远不报错，最多返回 `False`）。这就是 `A() == B()` 永远安全的原因。
2. **子类优先**：若 `b` 是 `a` 类型的子类，优先让 `b.__eq__` 先试——更具体的子类有更精确的比较逻辑。

### 六、富比较的反射：没有 `__rlt__`

算术反射靠"加 r 前缀"（`__add__` → `__radd__`），富比较**没有 r 前缀版本**，而是**把运算符换成反向的那个**——因为数学上 `a < b` 等价于 `b > a`，参数对调后用对方的反向运算符即可。

```
a < b
  ├─ type(a).__lt__(a, b) 出了结果 → 结束
  └─ 返回 NotImplemented → 不调 __rlt__（不存在）
                            而是调 type(b).__gt__(b, a)
```

| 左边发起 | 右边被调 | 等价关系 |
|--------|--------|--------|
| `__lt__` (`a<b`) | `__gt__` (`b>a`) | `a<b ⟺ b>a` |
| `__gt__` (`a>b`) | `__lt__` (`b<a`) | `a>b ⟺ b<a` |
| `__le__` (`a<=b`) | `__ge__` (`b>=a`) | `a<=b ⟺ b>=a` |
| `__ge__` (`a>=b`) | `__le__` (`b<=a`) | `a>=b ⟺ b<=a` |

**与算术反射的三个关键区别**：

1. **机制不同**：算术加 r 前缀；富比较换反向运算符。
2. **失败兜底不同**：富比较协商失败**抛 `TypeError`**，只有 `==`/`!=` 兜底到 `a is b`（见第五节）。
3. **子类优先**：若右边是左边类型的子类，富比较同样优先让子类先试（与 `==` 一致）。

> 💡 **`functools.total_ordering` 装饰器**：类只要实现 `__eq__` + 四个比较方法中的任意一个，装饰器自动补全其余三个（用 `a<b ⟺ b>a`、`a<=b ⟺ a<b or a==b` 推导）。它是建立在富比较协议上的工程糖，不改变协商机制本身。

### 七、就地运算符：`__iadd__` 优先于双分派

`a += b` **不是**简单等价于 `a = a + b`，它有一条优先路径：

```
a += b
  ├─ 1. 先试 type(a).__iadd__(a, b)
  │     ├─ 实现了 → 原地改原对象，赋值回 a，结束（只动一次）
  │     └─ 没实现 / 返回 NotImplemented → 进入退化
  │
  └─ 2. 退化：当 a = a + b 处理
        对 a+b 做一次正常加法求值（内部走一轮双分派）
        把新对象赋值回 a
```

| 就地运算符 | 就地方法 | 缺失时退化为 |
|----------|--------|-----------|
| `+=` | `__iadd__` | `__add__` / `__radd__` |
| `-=` | `__isub__` | `__sub__` / `__rsub__` |
| `*=` | `__imul__` | `__mul__` / `__rmul__` |
| `/=` | `__itruediv__` | `__truediv__` / `__rtruediv__` |

### 八、可变 vs 不可变的 `+=`：id 与别名坑

有没有实现 `__iadd__`，决定了 `+=` 是"原地改"还是"新建对象"：

```python
lst = [1, 2, 3]
id(lst)          # → 4333014528
lst += [4]
id(lst)          # → 4333014528  没变，list 实现了 __iadd__，原地改

t = (1, 2, 3)
id(t)            # → 4334519696
t += (4,)
id(t)            # → 4334352112  变了，tuple 没有 __iadd__，新建对象
```

| 类型 | 有 `__iadd__` 吗 | `+=` 本质 | id 变不变 |
|-----|---------------|---------|---------|
| list / dict / set | ✅ | 原地改原对象 | 不变 |
| int / str / tuple | ❌ | 新建对象再赋值给变量 | 变 |

**别名坑（二次复习重点）**：同一个对象被多个变量引用时，原地改会"误伤"对方：

```python
def f(l):   l += [4]     # list：原地改，外部 lst 跟着变
def f(tp):  tp += (4,)   # tuple：新建对象，外部 t 纹丝不动
```

> 不可变的"不可变"指的是**对象本身在内存里改不了**，不是变量不能重新赋值。`t += (4,)` 看似 t 变了，其实是变量 `t` 指向了新元组，旧元组一个字节都没动。

### 九、`NotImplemented` 的关键语义

- **`NotImplemented`**：单例值，"我不会处理这个操作数"，是协商机制的**拒单信号**——不是加法结果，返回它 = 这次尝试作废，换边。
- **`NotImplementedError`**：异常，"这个抽象方法还没实现"。

两者完全不同，不要混淆。

> ⚠️ **不写兜底不会自动返回 `NotImplemented`**：Python 方法默认返回 `None`。自定义 dunder 时，遇到不认识的类型要显式 `return NotImplemented`，否则会隐式返回 `None`——而 `None ≠ NotImplemented`，Python 会**误判协商成功**，把 `None` 当结果：
>
> ```python
> def __add__(self, other):
>     if isinstance(other, Fraction): return ...
>     if isinstance(other, int): return ...
>     # ❌ 漏了兜底，遇到字符串隐式返回 None
> f1 + "hello"   # → None，不报错！协商被误判为成功
> ```

---

## 📎 例子

### 用减法感受反射必须反过来写

```python
class Meter:
    def __init__(self, m):
        self.m = m
    def __repr__(self):
        return f"{self.m}米"

    # self - other
    def __sub__(self, other):
        return Meter(self.m - other.m)

    # other - self，顺序必须反过来！
    def __rsub__(self, other):
        return Meter(other.m - self.m)   # ✅ 正确

    # ❌ 错误写法：return Meter(self.m - other.m)
    #    100 - Meter(10) 会算成 10 - 100 = -90，完全反了
```

```python
a = Meter(10)
a - Meter(3)     # → __sub__：10米 - 3米 = 7米 ✓
100 - a         # → int.__sub__ 返回 NotImplemented
                # → Meter.__rsub__(a, 100)：100 - 10米 = 90米 ✓
```

### Fraction 完整例子（分步走读）

```python
from math import gcd

class Fraction:
    def __init__(self, n, d=1):
        if d == 0: raise ValueError("分母不能为0")
        g = gcd(n, d)
        self.n, self.d = n // g, d // g

    def __repr__(self):
        return f"{self.n}/{self.d}"

    def __add__(self, other):
        if isinstance(other, Fraction):
            return Fraction(self.n * other.d + other.n * self.d,
                            self.d * other.d)
        if isinstance(other, int):
            return Fraction(self.n + other * self.d, self.d)
        return NotImplemented

    def __radd__(self, other):
        if isinstance(other, int):
            return Fraction(other * self.d + self.n, self.d)
        return NotImplemented

    def __eq__(self, other):
        if isinstance(other, Fraction):
            return self.n == other.n and self.d == other.d
        if isinstance(other, int):
            return self.d == 1 and self.n == other
        return NotImplemented

f1 = Fraction(1, 2)
```

**逐场景走读**——记住分工表：`Fraction` 在左走 ` __add__ `，`Fraction` 在右走 ` __radd__ `。

| 写法 | 调用路径 | 结果 |
|------|---------|------|
| `f1 + f1` | `Fraction.__add__(f1, f1)` → Fraction 分支 | 1/1 |
| `f1 + 1` | `Fraction.__add__(f1, 1)` → int 分支，(1+1·2)/2 | 3/2 |
| `1 + f1` | `int.__add__(1, f1)` 失败 → `Fraction.__radd__(f1, 1)` → (1·2+1)/2 | 3/2 |
| `Fraction(2,1) == 2` | `Fraction.__eq__(f, 2)` → d==1 且 n==2 | True |

> 💡 **为什么 `__add__` 和 `__radd__` 里都要写 int 分支？**
> 因为它们处理的是位置不同的 `int`：` f1 + 1 ` 的 `int` 在右边由 ` __add__ ` 处理；` 1 + f1 ` 的 ` int ` 在左边由 ` __radd__ ` 处理。两个公式数学上是同一个东西（加法可交换），所以看着像重复。减法就不会这样—— ` __rsub__ ` 必须反过来写。

---

## ⚡ 反例 / 边界

1. **反射方法里搞反顺序**：写 `__rsub__`、`__rtruediv__`、`__rpow__` 时，最常见的错误是照抄 `__sub__` 的 `self - other` 顺序。这三种不可交换运算必须反过来 `other - self`。
2. **漏写 `return NotImplemented` → 隐式返回 `None`**：Python 方法默认返回 `None`，遇到不认识的类型要**显式** `return NotImplemented`。返回 `None` 会让协商误以为成功（`None ≠ NotImplemented`），把 `None` 当结果用，bug 离真正出错点很远。
3. **`==` 会静默回退到身份比较**：自定义类没实现 `__eq__` 时，`a == b` 等价于 `a is b`。这不是 bug，是兜底设计——富比较里只有相等比较（`==` 和 `!=`）有这个兜底，大小比较（`<`、`>`、`<=`、`>=`）协商失败照样抛 `TypeError`。
4. **反射不是复制粘贴**：对 `+`、`*` 直接 `return self + other` 可以，但对 `-`、`/` 这么写结果会反。
5. **富比较没有 `__rlt__`**：别去定义它，定义了也不会被调用。`<` 的反射是借用 `>` 的 `__gt__`（参数对调），见第六节。
6. ** `+=` 在可变对象上有别名副作用**：`list/dict/set` 实现了 ` __iadd__ `，函数内 ` l += [x] ` 会原地改外部对象；不可变对象（`int/str/tuple`）走退化路径，函数内 ` tp += (x,) ` 是新建对象，外部纹丝不动。
7. **子类优先规则对 `==` 和富比较都生效**：算术运算符的反射不考虑子类关系，按左右顺序走；但比较运算会让更具体的子类先试。

---

## 🔗 关联卡片

- [[PL-PY-001-is与==的区别]] — `==` 与 `is` 的语义区分，本话题的起点
- [[PL-PY-016-语法糖与dunder方法名对应规则]] — 运算符对应到哪个 dunder 方法
- [[PL-PY-012-可迭代对象与迭代器协议]] — 另一种协议协商（`__iter__` / `__getitem__`）

---

## 📥 被哪些笔记引用

```dataview
LIST
FROM [[]]
SORT file.name ASC
```

---

## 📝 待补充内容

（暂无）
