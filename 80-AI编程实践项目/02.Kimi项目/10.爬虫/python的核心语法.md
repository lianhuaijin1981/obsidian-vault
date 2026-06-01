下面给你一份**最精简、最实用的 Python 核心语法总结**，覆盖日常开发 90% 场景，适合快速复习 / 入门。

# 一、基础语法

1. **注释**

python

运行

```
# 单行注释
"""
多行注释
或文档字符串
"""
```

2. **变量与赋值**

python

运行

```
a = 10
b, c = 2, 3
a = b = 0
```

3. **数据类型**

- 数字：`int` `float` `bool`
- 字符串：`str`
- 容器：`list` `tuple` `dict` `set`

4. **输入输出**

python

运行

```
print("hello")
name = input("请输入：")
```

# 二、字符串

python

运行

```
s = "hello"
s[0]       # 取字符
s[1:3]     # 切片
len(s)     # 长度
f"a={a}"   # f-string 格式化
```

# 三、列表 list（最常用）

python

运行

```
lst = [1,2,3]
lst.append(4)
lst.pop()
lst[0] = 99
lst[1:3]
```

# 四、元组 tuple（不可变）

python

运行

```
t = (1,2,3)
# 不能修改元素
```

# 五、字典 dict（键值对）

python

运行

```
d = {"name":"Tom", "age":20}
d["name"]
d["age"] = 21
d.get("key", default)
```

# 六、集合 set（去重、关系运算）

python

运行

```
s = {1,2,3}
s.add(4)
s.remove(2)
```

# 七、条件语句

python

运行

```
if a > 0:
    print("正")
elif a == 0:
    print("零")
else:
    print("负")
```

# 八、循环

1. **for 循环**

python

运行

```
for i in range(5):
    print(i)

for x in lst:
    print(x)
```

2. **while 循环**

python

运行

```
while a < 10:
    a += 1
```

3. **break / continue**

- `break`：退出循环
- `continue`：跳过本次

# 九、函数

python

运行

```
def add(a, b=0):
    return a + b

res = add(2,3)
```

- 不定长参数：

python

运行

```
def func(*args, **kwargs):
    pass
```

# 十、异常处理

python

运行

```
try:
    1/0
except ZeroDivisionError:
    print("除零错误")
finally:
    print("一定执行")
```

# 十一、文件操作

python

运行

```
with open("a.txt", "r", encoding="utf-8") as f:
    content = f.read()
```

# 十二、模块与导入

python

运行

```
import math
from math import sqrt
```

# 十三、面向对象（核心）

python

运行

```
class Person:
    def __init__(self, name):
        self.name = name

    def say(self):
        print(self.name)

p = Person("Tom")
p.say()
```

# 十四、推导式（Python 特色）

python

运行

```
# 列表推导式
lst = [x*2 for x in range(10)]

# 字典推导式
d = {x:x+1 for x in range(5)}
```

# 十五、匿名函数 lambda

python

运行

```
f = lambda x: x+1
```

# 十六、常用内置函数

python

运行

```
len() max() min() sum() sorted()
range() enumerate() zip() map() filter()
```

---

如果你需要，我可以再给你：

- 一份**可直接打印的速查表**
- 或**按难度分阶段的学习路线**
- 或**10 道核心语法练习题**