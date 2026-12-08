---
type: draft
status: 草稿待清理
tags: [编程语言, Python, 数据模型]
created: 2026-11-19
updated: 2026-12-07
# 触发条件：等实际使用 Sphinx/pdoc/MkDocs 生成 API 文档时，再入库（独立卡片或并入 PY006）
---

# Docstring 如何自动生成文档（机制拆解）

> 草稿来源：PY006（注释）正文里只有一句"IDE 和 Sphinx 会自动提取 Docstring 来生成 API 文档"，机制层空缺。
> 定位：补充 docstring 作为 `__doc__` 属性的运行时本质 + 工具解析流水线。
> 拟编号：待定（可能是 PL-PY-017 或并入 PY006 扩展）。
> 状态：小众话题，暂不入库；等实际使用文档生成工具（Sphinx/pdoc/MkDocs）时再提炼成正式卡片。

## 核心事实：没有魔法

所谓"自动生成文档"，本质就是两件事：
1. **解释器**把写在函数/类/模块第一行的字符串存到 `__doc__` 属性
2. **文档工具**按约定标签（Google / NumPy / Sphinx reST）解析这些字符串，套模板渲染成 HTML

## 第一层：docstring ≠ 注释，是真正的字符串

- `#` 注释被解释器**直接丢弃**，运行时拿不到
- 但函数/类/模块体**第一行的裸字符串**，Python 会自动赋给该对象的 `__doc__` 属性
- 所以 docstring 能"活"到运行时——它根本不是注释，是一个被解释器特殊处理的字符串字面量，跟着函数对象一起存在内存里

实测验证：

```python
def greet(name):
    """向传入的名字打招呼。

    Args:
        name (str): 用户的名字

    Returns:
        str: 问候语
    """
    return f"Hello, {name}!"

greet.__doc__
# '向传入的名字打招呼。\n\nArgs:\n    name (str): 用户的名字\n\nReturns:\n    str: 问候语\n'

help(greet)
# 只是把 __doc__ 原样打印出来
```

### 什么是"裸字符串"？

"裸字符串"是口语说法，语法术语叫 **"表达式语句形式的字符串字面量"** ——意思是这一行**整个就是一个字符串**，没有被赋值、没有被传参、没有参与运算。

**算裸字符串**（整个语句就是一个字符串）：

```python
"hello"          # ✅ 整个文件/函数体里就这一行字符串
```

**不算裸字符串**（字符串被"用掉"了）：

```python
x = "hello"              # ❌ 被赋值
print("hello")           # ❌ 作为参数传出去了
"hello" + "world"       # ❌ 参与运算
msg = f"hi {name}"       # ❌ f-string 也是被赋值的
```

Python 语法允许任何表达式单独成行（这叫 expression statement）：

```python
1 + 2        # 合法，算完就扔
foo()        # 合法，函数调用（有副作用所以有用）
"hello"      # 合法，但算完就扔——字符串是不可变的，没副作用
```

前两种没毛病，第三种是"合法但没用"。linter（pylint/ruff）会警告你 `pointless-string-statement`。

### 那 docstring 凭什么特殊？

解释器在编译函数/类/模块时，**额外做了一件事**：

> 看一下体的第一个语句是不是 expression-statement 形式的字符串字面量。如果是，把它从可执行代码里剥离出来，存到 `__doc__`，**不参与运行**。

```python
def greet(name):
    """hi"""        # ← 被解释器认出来，剥下来塞进 __doc__，不执行
    return "hi"
```

注意：这个"剥离"只发生在**体的第一个语句**。第二个裸字符串就没这个待遇了：

```python
def greet(name):
    """docstring"""         # ← 被剥离，进 __doc__
    "我是第二个，我真的会被执行"  # ← 普通 expression statement，算完就扔
    return "hi"
```

第二个字符串不是"注释"——它是**会执行但结果被丢弃的表达式语句**。你可以在里面放任何有副作用的东西：

```python
def greet(name):
    """docstring"""
    print("我真的被运行了！")   # 函数定义完，一调用就会打印
    return "hi"
```

### docstring 不挑引号，只挑位置

解释器判 docstring 的条件就一条：**体的第一个语句是不是字符串字面量表达式**。它不挑引号风格：

```python
def greet(name):
    '单引号也能当 docstring'
    return "hi"
# __doc__ = '单引号也能当 docstring'

def greet(name):
    "双引号也能当 docstring"
    return "hi"
# __doc__ = '双引号也能当 docstring'

def greet(name):
    """三引号也能当 docstring"""
    return "hi"
# __doc__ = '三引号也能当 docstring'
```

甚至 raw/bytes 前缀也能当 docstring（虽然没人这么干）：

```python
def greet(name):
    r'raw 字符串，反斜杠不转义'
    return "hi"
# __doc__ = 'raw 字符串，反斜杠不转义'

def greet(name):
    b'bytes docstring'
    return "hi"
# __doc__ = b'bytes docstring'
```

**那为什么大家都用三引号？** 纯粹是写起来方便，不是语法要求：

| 写法 | 能写多行吗 | 需要转义换行吗 |
|---|---|---|
| `'...'` 单引号 | ❌ 一行结束 | `\n` |
| `"..."` 双引号 | ❌ 一行结束 | `\n` |
| `"""..."""` 三引号 | ✅ 直接换行 | 不用 |

PEP 257（Docstring Conventions）明确建议用三引号，理由：
- 与单行字符串区分（单行字符串可能是"临时字符串"，不是文档）
- 支持多行
- 工具识别更稳

所以**语法上你能这么写，但社区约定用三引号**。

## 第二层：文档工具的四步流水线

```
你的源码
  │
  ▼
1. 导入模块（import your_module）
   —— 或用 AST 静态解析，不真正执行
  ▼
2. 遍历所有 def / class，取它们的 __doc__
  ▼
3. 按约定格式（Google / NumPy / Sphinx reST）
   把 "Args:" / "Returns:" / "Raises:" 切分成结构化字段
  ▼
4. 套 HTML 模板渲染 → 得到一个 API 文档网站
```

**关键在第 3 步**：docstring 本身就是纯文本，工具怎么知道哪段是参数、哪段是返回值？靠的是**人和工具共同遵守的标签约定**：

```
Args:
    name (str): 用户的名字     ← 工具识别 "Args:" 标签，切成参数表格

Returns:
    str: 问候语                ← 识别 "Returns:"，切成返回值表格
```

随便写散文式 docstring，工具也能原样显示，但切不出漂亮的参数表。这就是为什么要使用标准 Docstring 格式——不是审美要求，是**让工具能解析的格式要求**。

## 第三层：常见工具分工

| 工具 | 干什么 | 特点 |
|------|--------|------|
| Sphinx + autodoc | Python 官方文档就是这么生成的 | 最经典，支持 reST 风格 |
| pdoc / pdoc3 | 一行命令生成 HTML | 零配置，适合小项目 |
| MkDocs + mkdocstrings | 生成现代文档站 | 配合 Google/NumPy 风格 |
| IDE（VSCode/PyCharm） | 鼠标悬停函数时弹出的提示 | 直接读 `__doc__`，不是读源码注释 |

## 第四层：不只是函数，模块和类也有

```python
"""这是模块级 docstring——写在文件最顶端，整个文件的 __doc__。"""

class Calculator:
    """这是类 docstring——描述这个类干什么用的。"""
    def add(self, a, b):
        """这是方法 docstring。"""
        return a + b
```

文档工具会把这三层全部提取出来，按"模块 → 类 → 方法"的层级组织成网站。

## 一句话总结

> Docstring 自动生成文档 = 解释器把体第一行的裸字符串存到 `__doc__` 属性 + 工具按约定标签解析这些字符串 + 套模板渲染成 HTML。

所以它和"注释多不多"没关系——`#` 注释生成不了文档，因为解释器根本不保留它们；只有被存进 `__doc__` 的那段字符串，才是工具能拿到的原料。

## 反例 / 边界

1. **`#` 注释不能生成文档**：解释器直接丢弃，运行时拿不到
2. **docstring 必须是体的第一个语句**：前面不能有赋值、表达式或其他代码，否则不被识别为 `__doc__`：

   ```python
   def greet(name):
       x = 1              # ← 前面有语句
       """这是啥？"""      # ← 这行被解释器执行了但丢弃
       return f"hi {name}"
   # greet.__doc__ = None
   ```

3. **第二个字符串不再是 docstring，但会被执行**：

   ```python
   def greet(name):
       """第一个字符串是 docstring。"""
       """第二个字符串被忽略。"""   # 执行了但丢弃
       return "hi"
   # __doc__ = '第一个字符串是 docstring。'
   ```

4. **不是裸字符串（被赋值）不算 docstring**：

   ```python
   def greet(name):
       msg = """这不是 docstring，这是普通变量。"""
       return msg
   # greet.__doc__ = None
   ```

5. **docstring 不挑引号**：单引号、双引号、三引号都能当 docstring，但 PEP 257 建议用三引号
6. **不按约定格式写**：工具能原样显示，但切不出参数表/返回值表
7. **docstring 不会自动同步代码变化**：参数改名了，docstring 里的 Args 还写着旧名字，工具不会报错——靠人维护
8. **`__doc__` 是普通属性**：可以运行时赋值改写，但不推荐

## 关联卡片

- [[PY006-注释]] — 本话题的起点，docstring 与 # 注释的区别
- 待定：与 PL-PY-010 @functools.wraps 的关联（wraps 会把原函数的 `__doc__` 拷贝到包装函数）
