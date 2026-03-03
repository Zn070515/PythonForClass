# 电气自动化02 Python学习笔记参考（六）
## 三. 字符串

### 1. 字符串定义与基本特点
字符串是由一个或多个字符组成的文本数据。他也是不可变数据类型。在Python中，字符串可以用单引号（'）或双引号（"）括起来。例如：

```python
str1 = 'Hello, World!'  # 使用单引号定义字符串
str2 = "Python is great!"  # 使用双引号定义字符串
```

也可以使用三引号（'''或"""）定义多行字符串，例如：

```python
str3 = '''这是一个多行字符串
可以包含换行符'''
```
这种方式也用于写多行注释。

### 2. 引号嵌套与转义
当需要引号套引号时，可以使用不同类型的引号来避免转义，或使用转义符号'\'，例如：

```python
str4 = "She said, 'Hello!'"  # 使用双引号包含单引号
str5 = 'It\'s a nice day!'  # 使用转义符号来包含单引号
file_path = "C:\\Users\\your_name\\Desktop\\PythonForClass"  # 使用转义符号来表示文件路径中的反斜杠
```

### 3. 字符串常见操作
字符串还支持多种操作，例如连接、重复、切片等。例如：

```python
greeting = "Hello"
name = "Alice"

full_message = greeting + ", " + name + "!"
print(full_message)  # 输出Hello, Alice!

repeated_message = greeting * 3
print(repeated_message)  # 输出HelloHelloHello

substring = full_message[0:5]  # 切片操作，获取前5个字符
print(substring)  # 输出Hello
```
相比C语言，Python字符串支持负索引和切片操作，使得字符串处理更加灵活和方便。例如：

```python   
text = "Python Programming"
print(text[-1])  # 输出最后一个字符g
print(text[-7:-1])  # 输出倒数第7到倒数第2个字符Program
print(text[2:7:2])  # 输出从索引2到索引6的字符，步长为2，结果是to rg
```

### 4. 字符串运算符
字符串支持多种运算符，除了切片，还有连接（+）、重复（*）和成员资格（in和not in）。例如：

```python
str1 = "Hello"
str2 = "World"
# 连接字符串
result = str1 + " " + str2
print(result)  # 输出Hello World
# 重复字符串
repeated = str1 * 3
print(repeated)  # 输出HelloHelloHello
# 成员资格运算符
print("lo" in str1)  # 输出True
print("world" in str1)  # 输出False
print("lo" not in str1)  # 输出False
print("world" not in str1)  # 输出True
```

### 5. 字符串格式化
字符串格式化是将变量的值插入到字符串中的一种方法。Python提供了多种字符串格式化的方法，例如使用百分号（%）格式化、使用str.format()方法和使用f-string（格式化字符串字面量）。例如：

```python
name = "Alice"
age = 30
# 使用百分号格式化
formatted_str1 = "My name is %s and I am %d years old." % (name, age)
print(formatted_str1)  # 输出My name is Alice and I am 30 years old.
# 使用str.format()方法
formatted_str2 = "My name is {} and I am {} years old.".format(name, age)
print(formatted_str2)  # 输出My name is Alice and I am 30 years old.
# 使用f-string
formatted_str3 = f"My name is {name} and I am {age} years old."
print(formatted_str3)  # 输出My name is Alice and I am 30 years old.
``` 

笔者本人比较习惯使用f-string进行字符串格式化。

### 6. 字符串常用方法
Python字符串提供了许多内置方法来处理和操作字符串，例如：

```python
text = "  Hello, World!  "
# 去除字符串两端的空白字符
stripped_text = text.strip()
print(stripped_text)  # 输出Hello, World!
# 将字符串转换为大写
upper_text = text.upper()
print(upper_text)  # 输出  HELLO, WORLD!
# 将字符串转换为小写
lower_text = text.lower()
print(lower_text)  # 输出  hello, world!
# 替换字符串中的子字符串
replaced_text = text.replace("World", "Python")
print(replaced_text)  # 输出  Hello, Python!  
# 分割字符串
split_text = text.split(",")
print(split_text)  # 输出['  Hello', ' World!  ']
```

字符串的方法还有很多，请读者自行了解（其实笔者本人有些方法都没见过QAQ）。<br>
“方法”是属于对象的函数，这是Python面向对象特性的体现。<br>
总之Python作为面向对象的语言，处理字符串不必像C语言那样使用字符数组和指针，字符串操作更加简单和高效。