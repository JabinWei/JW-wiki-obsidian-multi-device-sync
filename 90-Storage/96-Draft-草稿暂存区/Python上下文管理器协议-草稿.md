---
type: draft
status: 草稿
tags: [编程语言, Python, 数据模型]
created: 2026-11-18
---

# Python 上下文管理器协议（`__enter__` / `__exit__`）

> 草稿来源：PL-PY-016「语法糖与 dunder 方法名对应规则」待办条目迁移。
> 016 只负责告诉读者 `with a:` 对应 `__enter__` / `__exit__` 这两个名字；
> 完整运作机制应独立成卡，定位与 [[PL-PY-012-可迭代对象与迭代器协议]] 并列（都是"协议怎么运作"的卡，不是"名字叫什么"的查表卡）。
> 拟编号：PL-PY-017。

## 为什么单独成卡

- 015 讲运算符双分派（两个操作数之间的协商），上下文管理器不是运算符、没有双分派，硬塞会稀释 scope。
- 016 守"语法糖 → dunder 名字"的查表职责，`with a: → __enter__/__exit__` 这一行已经完成它的使命。
- 机制类问题（异常怎么传、返回值怎么抑制）和迭代器协议同类，应该独立成卡。

## 待补的核心知识点

### 1. `__enter__` 的返回值

```python
with open("x.txt") as f:
    # f 绑定的就是 __enter__ 的返回值
```

- `__enter__` 可以返回任何东西，`as` 后面绑的就是它
- 常见做法：self（自己）、文件对象、锁对象、资源句柄

### 2. `__exit__` 的四个参数

```python
def __exit__(self, exc_type, exc_val, exc_tb):
    ...
```

- 正常离开 with 块：三个参数都是 `None`
- 块内抛了异常：三个参数分别是异常类型、异常实例、traceback
- **返回 `True` 会抑制异常**（吞掉，不再往外抛）；返回 `False` 或 `None` 则异常继续传播

### 3. 进入/出栈顺序

- 多个上下文管理器嵌套（`with a, b:` 或 `with a: with b:`）：
  - 进入：先 `a.__enter__`，再 `b.__enter__`
  - 退出：**先 `b.__exit__`，再 `a.__exit__`**（LIFO 栈，后注册的先清理）
  - 即使中间某步抛异常，已进入的上下文管理器的 `__exit__` 仍会被调用

### 4. 自定义类的完整模板

```python
class MyResource:
    def __enter__(self):
        # 获取资源（打开文件、加锁、连数据库）
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        # 释放资源（关闭文件、释放锁、回滚或提交）
        # 无论有没有异常都会被调用
        if exc_type is None:
            print("正常退出")
        else:
            print(f"异常退出: {exc_type.__name__}: {exc_val}")
        return False  # 不抑制异常，让它继续抛
```

### 5. `contextlib.contextmanager` 装饰器

- 用生成器函数简化上下文管理器，不用写类
- `yield` 之前 = `__enter__`，yield 的值 = `as` 绑定的对象
- `yield` 之后 = `__exit__`
- 异常处理用 try/except/finally 包裹 yield

```python
from contextlib import contextmanager

@contextmanager
def my_resource():
    acquire()
    try:
        yield resource_obj
    finally:
        release()
```

## 反例 / 边界（拟定）

1. `__exit__` 返回 `True` 吞异常——这是有意为之，但会让调用方完全不知道出错了，慎用
2. `__enter__` 里抛异常，`__exit__` 不会被调用（资源没获取到，没东西要清理）
3. 嵌套 with 的退出顺序是 LIFO，不是 FIFO
4. `contextlib.contextmanager` 里 yield 之后的代码一定会执行（无论有没有异常），相当于 finally

## 关联卡片

- [[PL-PY-016-语法糖与dunder方法名对应规则]] — 命名查表（with → __enter__/__exit__）
- [[PL-PY-012-可迭代对象与迭代器协议]] — 同类：协议怎么运作，独立成卡
- [[PL-PY-015-运算符双分派协商机制]] — 另一种协议协商（运算符），但机制不同
