# python基础
## 01-初始python
### python解释：
编程语言是用来定义计算机程序的语言，用来向计算机发出指令。
python语言是一种面向对象的解释型高级编程语言
python是强类型的动态脚本语言

### 编译型语言和解释型语言：
![alt text](.assets_IMG/python/image.png)
![alt text](.assets_IMG/python/image-1.png)
区别：
+ 编译型语言编译后就可以在平台运行，解释型语言在运行期间才编译
+ 一般来说编译型语言运行速度快
+ 解释型语言跨平台特性比编译型语言好

![alt text](.assets_IMG/python/image-2.png)

### Bug（飞虫）：程序故障
常见的bug：
+ 拼写错误 （符号要英文）
+ 缩进错误 （print 要顶格）
+ 语法错误 （错误信息中遇到Syntax说明语法错误）
+ 命名错误 （字母需要加" ",数字不需要）
  
### DEBUG：排除程序故障
断点调试：
![alt text](.assets_IMG/python/image-3.png)
![alt text](.assets_IMG/python/image-4.png)

### 注释
注释的作用：用自己的语言，在程序中对某些代码进行标注说明，能够大大增加程序的可读性
+ 单行注释：以 # 开头，#右边的内容为辅助说明，可以放在任意位置。
+ 多行注释：用三引号包含内容，可以是三对单引号，也可以是三对双引号

### 快捷键：
![alt text](.assets_IMG/python/image-5.png)
Ctrl+D 复制到下一行

### 输出函数：
print()方法用于打印输出，最常见的一个函数
![alt text](.assets_IMG/python/image-6.png)
输出多个值或者多句话时，要用,隔开（英文逗号）
![alt text](.assets_IMG/python/image-7.png)
+ sep="|"不能放在中间
![alt text](.assets_IMG/python/image-8.png)

## 02-变量
变量的作用：计算机中的存储空间，用于保存数据
定义变量的格式：变量名 = 值  “=”是赋值运算符，左右两边 打上空格是为了代码的规范性
![alt text](.assets_IMG/python/image-9.png)
注意事项：首次使用变量会在内存中划分空间，并初始化值。再次使用变量不在划分空间，修改原空间的值。
![alt text](.assets_IMG/python/image-10.png)

### 标识符
标识符规定：
+ 只能由数字、字母、_(下划线)组成
+ 不能以数字开头
+ 不能是关键字
+ 严格区分大小写
注意：
+ python3可以用中文命名，但是不推荐，不符合代码的规范性
+ 标识符被包含在()内对标识符本身没有影响

### 关键字：
![alt text](.assets_IMG/python/image-11.png)

### 变量的命名规范：
1. 见名知意
2. 下划线分割法：多个单次组成的名称，使用小写字母，单词与单词之间用下划线分开
3. 大驼峰命名法：多个单词组成的名称，每个单词的首字母大写，其余字母小写
4. 小驼峰命名法：第一个单词的首字母小写，后面单词首字母大写，其余字母小写

### 数值类型：
+ int-整形
+ float-浮点型
+ bool-布尔型
+ complex-复数型
![alt text](.assets_IMG/python/image-12.png)

### 字符串：
str  字符串   例子：name="hello"
特点：需要加上引号，单引号和双引号都可以，跨行也可以使用三引号

### 格式化输出：
占位符：生成一定格式的字符串
占位符的三种方式：
+ %
+ format()
+ 格式化f
![alt text](.assets_IMG/python/image-13.png)
![alt text](.assets_IMG/python/image-14.png)

## 03-运算符
### 算术运算符
![alt text](.assets_IMG/python/image-15.png)
print(1/1) 
+ 注意：使用算术运算符/   商一定是浮点数
+ 使用算术运算符，其中若有浮点数，结果也会用浮点数
运算符的优先级
![alt text](.assets_IMG/python/image-16.png)

### 赋值运算符：
![alt text](.assets_IMG/python/image-17.png)
注意：
+ 赋值运算符必须连着写，中间不能有空格
+ 变量必须提前定义，否则不能参与运算
+ 纯数字也不能使用，赋值运算符是针对变量存在的

### 输入函数input()
input(),输入函数，（）里面的内容是提示
prompt---提示
![alt text](.assets_IMG/python/image-18.png)
![alt text](.assets_IMG/python/image-19.png)

### 转义字符：
![alt text](.assets_IMG/python/image-20.png)
![alt text](.assets_IMG/python/image-21.png)

## 04-if判断
### if判断：
![alt text](.assets_IMG/python/image-22.png)
![alt text](.assets_IMG/python/image-23.png)

### 运算符：
![alt text](.assets_IMG/python/image-24.png)
比较和逻辑运算符返回的是True或者False
print(not 3>9)   返回True
三目运算符：
![alt text](.assets_IMG/python/image-26.png)


if-else / if-elif / if-elif-else   ：
![alt text](.assets_IMG/python/image-25.png)

### if嵌套
![alt text](.assets_IMG/python/image-27.png)
注意里外if-else的缩进
![alt text](.assets_IMG/python/image-28.png)

## 05-循环语句
### while循环
基本格式：
![alt text](.assets_IMG/python/image-29.png)
打印0-100相加
![alt text](.assets_IMG/python/image-30.png)

### while循环嵌套
![alt text](.assets_IMG/python/image-31.png)
注意：缩进决定层级，严格控制缩进，最好自动缩进
![alt text](.assets_IMG/python/image-32.png)

### for循环（迭代循环）
![alt text](.assets_IMG/python/image-33.png)
range():记录循环次数
![alt text](.assets_IMG/python/image-34.png)

### break和continue
break：中途退出结束循环
continue：结束当前循环，进入下一循环
![alt text](.assets_IMG/python/image-35.png)

## 06-字符串&列表
### 字符串编码
本质上就是二进制与语言文字一一对应关系
![alt text](.assets_IMG/python/image-36.png)
Unicode：所以字符都是2个字节，好处：字符和数字之间转换速度快，坏处：全英文占用空间大
UTF-8：精准，对不同的字符用不同的长度表示，优点：节省空间，坏处：字符与数字转换速度较慢，每次都要计算字符要用多少个字节表示

### 字符串编码转换
![alt text](.assets_IMG/python/image-37.png)
![alt text](.assets_IMG/python/image-38.png)

### 字符串运算符
![alt text](.assets_IMG/python/image-39.png)
![alt text](.assets_IMG/python/image-40.png)

### 下标/索引
![alt text](.assets_IMG/python/image-41.png)
通过下标能够快速找到对应数据，超出下标范围就会报错

### 切片
含义：指对操作的对象截取其中一部分的操作
语法：[开始位置：结束位置：步长]
包前不包后
![alt text](.assets_IMG/python/image-42.png)
步长：表示选取间隔，不写步长，默认是1
步长的绝对值大小决定切取间隔，正负号决定切取方向
正数表示从左向右取值，负号表示从右往左取值
![alt text](.assets_IMG/python/image-43.png)

### 字符串常见操作
![alt text](.assets_IMG/python/image-44.png)

find（子字符串，开始位置下标，结束位置下标）
注意：开始位置下标和结束位置下标可以省略，意味着在整个字符串中查找,没有找到返回-1
print(name.find('i'))

index与find区别：find没找到返回-1，index没找到会报错
index（子字符串，开始位置下标，结束位置下标）
print(name.index('i'))

count(): 返回出现的次数，没有返回0
count（子字符串，开始位置下标，结束位置下标）
print(name.count('i'))

startswith():是否以某个字符串开头，是就返回True，不是返回False
startswith（子字符串，开始位置下标，结束位置下标）
print(name.startswith('i'))

endswith():是否以某个字符串结尾，是就返回True，不是返回False
endswith（子字符串，开始位置下标，结束位置下标）
print(name.endswith('i'))

isupper():检测字符串中所有字母是否都为大写，是就返回True，不是返回False

replace():替换
replace(旧内容，新内容，替换次数)
替换次数可以省略，默认全部替换
name="好好学习，天天向上"
print(name.replace("天","时"))  #好好学习，时时向上
print(name.replace("天","时"，1))  #好好学习，时天向上

split():指定分割符切割字符串
st="hello,python"
print(st.split(","))  #['hello','python']  ---以列表的形式返回
如果字符串中不包含分割内容就不进行分割，会作为一个整体返回
print(st.split("o"))  #['hell',',pyth','n']

capitalize():第一个字符大写，其他都小写
print(st.capitalize())

lower():大写字母转为小写
print(st.lower())

upper():大写转为小写
print(st.upper())

### 列表
![alt text](.assets_IMG/python/image-45.png)
![alt text](.assets_IMG/python/image-46.png)

### 列表相关操作
![alt text](.assets_IMG/python/image-47.png)
![alt text](.assets_IMG/python/image-48.png)
extend只能用于可迭代对象，整型会报错
![alt text](.assets_IMG/python/image-49.png)
![alt text](.assets_IMG/python/image-50.png)
![alt text](.assets_IMG/python/image-51.png)
![alt text](.assets_IMG/python/image-52.png)
![alt text](.assets_IMG/python/image-53.png)
![alt text](.assets_IMG/python/image-54.png)
![alt text](.assets_IMG/python/image-55.png)

### 列表推导式
![alt text](.assets_IMG/python/image-56.png)
![alt text](.assets_IMG/python/image-57.png)
![alt text](.assets_IMG/python/image-58.png)

### 列表嵌套
含义：列表里面又有一个列表
![alt text](.assets_IMG/python/image-59.png)

## 07-元组&字典&集合
### 元组
元组的基本格式
![alt text](.assets_IMG/python/image-60.png)
不同元素也可以是不同的数据类型
![alt text](.assets_IMG/python/image-61.png)
元组与列表的区别
+ 元组只有一个元素末尾必须加逗号
+ 元组只支持查询操作，不支持增删改操作
应用场景：
+ 函数的参数和返回值
+ 格式化输出后面的（）本质上就是一个元组
+ 数据不可以被修改，保护数据的安全

### 字典
![alt text](.assets_IMG/python/image-62.png)
![alt text](.assets_IMG/python/image-63.png)

### 字典的常见操作一
![alt text](.assets_IMG/python/image-64.png)
查找元素
![alt text](.assets_IMG/python/image-65.png)
修改元素
![alt text](.assets_IMG/python/image-66.png)
添加元素
![alt text](.assets_IMG/python/image-67.png)
删除元素
![alt text](.assets_IMG/python/image-68.png)
![alt text](.assets_IMG/python/image-69.png)
![alt text](.assets_IMG/python/image-70.png)

### 字典的常见操作二
![alt text](.assets_IMG/python/image-71.png)
len():求长度
![alt text](.assets_IMG/python/image-72.png)
kyes():返回字典里包含的所有键名
![alt text](.assets_IMG/python/image-73.png)
values():返回字典里包含的所有值
![alt text](.assets_IMG/python/image-74.png)
items():返回字典里包含所有键值对（元组形式）
![alt text](.assets_IMG/python/image-75.png)

字典的应用场景：
+ 使用键值对，存储描述一个物体的相关信息

### 集合
集合的基本格式
![alt text](.assets_IMG/python/image-76.png)
集合的元素也可以是不同的数据类型
定义空集合：s1=set()

集合具有无序性
![alt text](.assets_IMG/python/image-77.png)
集合的无序性设计到hash表（了解）
![alt text](.assets_IMG/python/image-78.png)
无序性不能修改集合中的值

集合具有唯一性，可以自动去重
![alt text](.assets_IMG/python/image-79.png)

### 集合的常见操作
![alt text](.assets_IMG/python/image-80.png)
添加元素：
add()添加一个整体
![alt text](.assets_IMG/python/image-81.png)
update()
![alt text](.assets_IMG/python/image-82.png)
删除元素：
remove():选择删除的元素，有就删除，没有就报错
pop():对集合进行无序排序，然后将左边第一个元素删除
discard():选择删除的元素，有就删除，没有不会发生任何操作

### 交集和并集
交集 &
含义：共有的部分
没有就返回set()

并集 |
含义：所有的都放一起，重复的不算（集合的唯一性）
set类型

## 08-类型转换&深浅拷贝
### 类型转换
![alt text](.assets_IMG/python/image-83.png)
![alt text](.assets_IMG/python/image-84.png)
![alt text](.assets_IMG/python/image-85.png)
![alt text](.assets_IMG/python/image-86.png)
![alt text](.assets_IMG/python/image-87.png)

### 深浅拷贝
![alt text](.assets_IMG/python/image-88.png)
![alt text](.assets_IMG/python/image-89.png)
会随着原对象一起变化
![alt text](.assets_IMG/python/image-90.png)
![alt text](.assets_IMG/python/image-91.png)

### 可变对象
含义：存储空间保存的数据允许被修改，但是内存地址不会发生变化，这种数据就是可变类型
常见的可变类型：列表list,字典dict,集合set
![alt text](.assets_IMG/python/image-92.png)

### 不可变类型
含义：存储空间保存的数据不允许被修改，这种数据就是不可变类型
常见的不可变类型：
数值类型int bool float complex
字符串str
元组tuple
![alt text](.assets_IMG/python/image-93.png)

## 09-函数基础
### 函数
定义：将具有独立功能的代码块组成一个整体，使其具有特殊功能的代码集
作用：使用函数可以增强代码的复用性，提供编写的效率
结构：
def 函数名（）：
     函数体
调用函数
函数名（）
注意：函数名要符合标识符规定，最好见名知意

### 返回值
定义：函数执行结束后，最后给调用者一个结果
返回值的三种情况：
+ 一个返回值也没有 返回None
+ 一个返回值，把值返回给调用者
+ 多个返回值，以元组的形式返回给调用者
return和print区别：
+ return表示函数结束，print会一直执行
+ return返回计算值，print打印结果

### 参数
形参和实参
![alt text](.assets_IMG/python/image-94.png)
形参：定义函数时，小括号里的变量
实参：调用时，小括号里的具体的值
![alt text](.assets_IMG/python/image-95.png)

### 函数参数
![alt text](.assets_IMG/python/image-96.png)
![alt text](.assets_IMG/python/image-97.png)
![alt text](.assets_IMG/python/image-98.png)
![alt text](.assets_IMG/python/image-99.png)
![alt text](.assets_IMG/python/image-100.png)

### 嵌套函数
嵌套定义：一个函数中定义另一个函数
注意：缩进决定层级
![alt text](.assets_IMG/python/image-101.png)
注意：不要在内层函数中调用外层函数，否则会陷入死循环，直到超过递归的最大深度

## 10-函数进阶
### 作用域
作用域含义：指的是变量生效的范围，分为全局变量和局部变量
全局变量：
![alt text](.assets_IMG/python/image-102.png)
局部变量：
![alt text](.assets_IMG/python/image-103.png)
![alt text](.assets_IMG/python/image-105.png)

在函数内部想要修改全局变量的值，可以使用global关键字
global将变量声明为全局变量
语法：global 变量名
![alt text](.assets_IMG/python/image-104.png)

nonlocal只能在嵌套函数中使用，在外部函数进行声明，然后在内部函数进行nonlocal声明
![alt text](.assets_IMG/python/image-106.png)
nonlocal只能对上一层函数进行修改

### 匿名函数lambda
![alt text](.assets_IMG/python/image-107.png)
![alt text](.assets_IMG/python/image-108.png)

lambda的参数形式
函数名=lambda 形参 ：返回值（表达式）
![alt text](.assets_IMG/python/image-109.png)
![alt text](.assets_IMG/python/image-110.png)

lambda结合if判断
三目运算符格式：为真结果  if  条件  else  为假结果
print（“a比b小”）if a< b else print（“a大于等于b”）
![alt text](.assets_IMG/python/image-111.png)
特点：
lambda只能实现简单的逻辑，后期的代码维护较为困难

### 内置函数
![alt text](.assets_IMG/python/image-112.png)
![alt text](.assets_IMG/python/image-113.png)
print(abs(-10))
print(sum([1,2,3]))或者print(sum((1,2,3)))
![alt text](.assets_IMG/python/image-114.png)
![alt text](.assets_IMG/python/image-115.png)
![alt text](.assets_IMG/python/image-116.png)
![alt text](.assets_IMG/python/image-117.png)
![alt text](.assets_IMG/python/image-118.png)

### 拆包
含义：对于函数中的多个返回数据，去掉元组，列表，或者字典，直接获取里面数据的过程
![alt text](.assets_IMG/python/image-119.png)
![alt text](.assets_IMG/python/image-120.png)

### 异常
抛出异常raise
步骤：
1. 创建一个Exception（'xxx'）对象，xxx---异常提示信息
2. raise抛出这个对象（异常对象）
![alt text](.assets_IMG/python/image-121.png)
![alt text](.assets_IMG/python/image-122.png)
![alt text](.assets_IMG/python/image-123.png)

### 模块
含义：在python中一个py文件就是一个模块，里面定义了一些函数和变量，需要的时候可以导入并使用这些模块
执行步骤：
1. 在python模块加载路径中查找相应的模块文件
2. 将模块文件编译成中间代码
3. 执行模块文件中的代码
分类
+ 内置模块：random，time，os，logging直接导入即可使用
+ 第三方模块（第三方库）：
下载命令：win+r，输入cmd,cmd窗口输入pip install 模块名
+ 自定义模块：
自己在项目中定义的模块
注意：命名要遵循标识符规定以及变量的命名规范，并且不要与内置模块起冲突，否则将导致模块功能无法使用

导入模块import
方法一：import 模块名
调用功能：
模块名.功能名
注意：一个import可以导入多个模块，但是不建议
方法二：from...import... 从模块中导入指定的部分
![alt text](.assets_IMG/python/image-124.png)
方法三：from...import *
![alt text](.assets_IMG/python/image-125.png)
注意：不建议过多使用，有时候命名冲突会造成一些错误

### as模块起别名
语法：import 模块名 as 别名
as给功能起别名
from 模块名 import 功能 as 别名
![alt text](.assets_IMG/python/image-126.png)
注意：导入多个功能，使用，将功能与功能隔开，后面的功能也可以取别名：功能名 as 别名

内置全局变量__name__
if __ name __ == "__ main __":
作用：用来控制py文件在不同的应用场景执行不同的逻辑
1. 文件在当前程序执行（即自己执行自己）：__ name __ == "__ main __"
   被当作模块导入时下面的内容不会显示
   ![alt text](.assets_IMG/python/image-127.png)
2. 文件被当作模块被其他文件导入：__ name __ == 模块名

### 包
![alt text](.assets_IMG/python/image-129.png)
概念：包就是项目结构中的文件夹/目录
作用：包就是将有联系的模块放到同一文件夹下，并且在这个文件夹中创建一个名字__init__.py文件，那么这个文件夹就称为包，有效避免模块名称冲突问题，让结构更清晰
新建包：
右键项目名->new->python package

import导入包时，首先执行__init__.py文件的代码，不建议在里面写大量代码，主要作用导入这个包内的其他模块
导包方式：
![alt text](.assets_IMG/python/image-128.png)

__ all __:本质上是一个列表， 列表里的元素就代表要导入的模块
作用：可以控制要引入的东西
![alt text](.assets_IMG/python/image-130.png)

包的本质依然是模块，包又可以包含包

## 12-闭包&装饰器
### 递归函数
含义：如果一个函数在内部不调用其他的函数，而是调用它的本身的话，这个函数就是递归函数
条件：
1. 明确的结束条件---递归出口
2. 每进行更深一层的递归时，问题规模相比上次递归都要有所减少
3. 相邻两次重复之间有紧密的联系
![alt text](.assets_IMG/python/image-131.png)
![alt text](.assets_IMG/python/image-132.png)
优点：简洁，逻辑清晰，解题更有思路
缺点：使用递归函数的时候，需要反复调用函数，耗内存，运行效率低

### 闭包
含义：在嵌套函数的前提下，内部函数使用了外部函数的变量，而且外部函数返回了内部函数，我们就把使用了外部函数变量的内部函数称为闭包
![alt text](.assets_IMG/python/image-133.png)
![alt text](.assets_IMG/python/image-134.png)

### 函数引用
![alt text](.assets_IMG/python/image-135.png)
![alt text](.assets_IMG/python/image-136.png)

每次开启内函数都在使用同一份闭包变量
![alt text](.assets_IMG/python/image-137.png)
总结：使用闭包的过程中，一旦外函数被调用一次，返回了内函数的引用，虽然每次调用内函数，会开启一个函数，执行后消亡，但是闭包变量实际上只有一份，每次开启内函数都在使用同一份闭包变量

### 装饰器
装饰器本质上是一个闭包函数，它可以让其他函数在不需要做任何代码变动的前提下增加额外功能，装饰器的返回值也是一个函数对象
需要满足的条件：
1. 不修改原程序或函数的代码
2. 不改变函数或程序调用的方法
装饰器的原理就是将原有的函数重新定义为以原函数为参数的闭包
标准版装饰器
![alt text](.assets_IMG/python/image-138.png)
![alt text](.assets_IMG/python/image-140.png)
语法糖
![alt text](.assets_IMG/python/image-139.png)
格式：@装饰器名称
![alt text](.assets_IMG/python/image-141.png)

被装饰函数有参数
![alt text](.assets_IMG/python/image-142.png)

被装饰函数有可变参数*args，**kwargs
![alt text](.assets_IMG/python/image-143.png)

装饰器函数
![alt text](.assets_IMG/python/image-144.png)

多个装饰器
![alt text](.assets_IMG/python/image-145.png)

## 13-面向对象基础
### 面向对象
![alt text](.assets_IMG/python/image-146.png)

### 类和对象
![alt text](.assets_IMG/python/image-147.png)
![alt text](.assets_IMG/python/image-148.png)
类的三要素：
+ 类名
+ 属性：对象的特征描述，用来说明是什么样子
+ 方法：对象具有的功能（行为），用来说明能够做什么
查看类属性：类名.属性名
新增类属性：类名.属性名=值

创建对象：
创建对象的构成也称为实例化对象
基本格式：对象名=类名()
默认显示的是对象在内存的地址，可以实例化多个对象

实例方法和实例属性
由对象调用，至少有一个self参数，执行实例化方法的时候，自动将调用该方法的对象赋值给self
![alt text](.assets_IMG/python/image-149.png)
实例属性：
格式：self.属性名
![alt text](.assets_IMG/python/image-150.png)

### 构造对象 __ init __ ()
作用：通过用来做属性初始化和赋值操作
注意：在类实例化对象的时候，会被自动调用
![alt text](.assets_IMG/python/image-151.png)

### 析构函数 __del__
析构方法__del__是对象在被垃圾回收的时候起作用的一个方法，它的执行一般意味着对象不能够继续引用，回收内存
![alt text](.assets_IMG/python/image-152.png)

## 14-封装、单继承
### 封装
面向对象的三大特性：封装，继承，多态
封装：将复杂的信息，流程给包起来，内部处理，让使用者只需要通过简单的操作步骤，就能实现
隐藏属性：
![alt text](.assets_IMG/python/image-153.png)
私有属性：
1. xxx：普通属性/方法，如果是类中定义的属性，则类可以在任意地方使用
2. _xxx:声明私有属性，如果定义在类中，外部可以使用，子类也可以继承，但在另一个py文件中通过from xxx import * 导入的时候，无法导入
一般是为了避免与python关键字冲突采用的命名方法
3. __xxx:隐藏属性，如果定义在类中，无法在外部直接访问，子类不会继承，只能通过间接的方式，另一个py文件中通过from xxx import * 导入的时候，也无法导入
这种命名一般是python中的魔术方法或属性，都是有特殊含义或者功能，不能轻易定义
隐藏方法
![alt text](.assets_IMG/python/image-154.png)
私有方法
![alt text](.assets_IMG/python/image-155.png)

## 15-多继承、多态
### 继承
继承：让类和类之间转变为父子关系，子类默认继承父类的属性和方法
![alt text](.assets_IMG/python/image-156.png)
单继承：
![alt text](.assets_IMG/python/image-157.png)

### 继承的传递（多重继承）
c继承b，b继承a，c类具有a/b类的属性和方法
![alt text](.assets_IMG/python/image-158.png)

### 方法的重写
含义：如果从父类继承的方法不能满足子类的需求，可以在子类中重写父类的方法，这个过程称为方法的覆盖，也称为方法的重写
![alt text](.assets_IMG/python/image-159.png)
实现对父类方法进行拓展的三种方法
1. 父类名. 方法名（self）
![alt text](.assets_IMG/python/image-160.png)
2. super（）.方法名（）
![alt text](.assets_IMG/python/image-161.png)
3. super（子类名，self）.方法名
![alt text](.assets_IMG/python/image-162.png)

### 新式类写法
![alt text](.assets_IMG/python/image-163.png)
新式类：继承了object类或者该类的子类都是新式类---推荐使用
object---对象，python为所以对象提供的基类（顶级父类），提供一下内置的属性和方法，可以使用dir()查看---print(dir(object))
pyhton3中如果没有继承任何类，则默认继承object类，因此python3都是新式类

### 多继承
子类可以拥有多个父类，并且具有所以父类的属性和方法
![alt text](.assets_IMG/python/image-164.png)
不同的父类存在同名的方法，开发时需要避免这种情况
![alt text](.assets_IMG/python/image-165.png)
弊端：容易引发冲突，会导致代码设计的复杂度增加

方法的搜索顺序
python中内置的属性__mro__可以查看方法搜索顺序
print(Son.__ mro __)
搜索方法时会先按照__mro__输出结果，从左往右顺序查找
如果在当前类找到方法，就直接执行不在搜索，
如果找到最后一个类，还没有找到这个方法，程序就会报错


### 多态
含义：一个对象具有多种形态，在不同的使用环境以不同的形态展示其功能，那我们就称该对象具有多态特征
前提：
1. 继承
2. 重写
特点：
![alt text](.assets_IMG/python/image-166.png)
![alt text](.assets_IMG/python/image-167.png)
多态性：一种调用方式，不同的执行结果
![alt text](.assets_IMG/python/image-168.png)

### 静态方法 @staticmethod
![alt text](.assets_IMG/python/image-169.png)
静态方法没有self，cls参数的限制
静态方法与类无关，可以被转换成函数使用
![alt text](.assets_IMG/python/image-170.png)

### 类方法
使用装饰器 @classmethod 来标识为类方法
对于类方法，第一个参数必须是类对象，一般是以cls作为第一个参数
格式：
class 类名：
     @classmethod
     def 方法名（cls，形参）：
     方法体
![alt text](.assets_IMG/python/image-171.png)
使用场景：当方法中需要使用到类对象（如访问私有类属性），定义类方法
类方法一般是配合类属性使用
类方法不能访问实例属性

__ init __()和 __ new __()
__ init __():初始化对象，定义实例属性
实例化对象时会自动调用，但不是最先调用

__ new __():创建对象，返回对象引用
object基类提供的内置的静态方法，形参里有cls，实参就必须传cls
作用：在内存中为对象分配空间，返回对象的引用
![alt text](.assets_IMG/python/image-172.png)
方法重写：
![alt text](.assets_IMG/python/image-173.png)
__ new __():会先被调用
重写时，一定要return super(). __ new __(cls),否则python解释器得不到分配空间的对象引用，就不会调用 __ init __()
注意：没有new方法就没有init方法

## 16-单例模式&魔法方法
### 单例模式
含义：是一种常用的软件设计模式，该模式的主要目的是确保某一个类只有一个实例存在，当你希望在整个系统中，某个类只能出现一个实例时，单例模式就能派上用场
优点：节省内存空间，减少不必要的资源浪费
弊端：多线程访问时，容易引发线程安全问题
实现方式有四种：
1. 通过@classmethod
2. 通过装饰器实现
3. 通过重写__ new __()  （重点）
4. 通过导入模块实现
![alt text](.assets_IMG/python/image-174.png)
模块就是天然的单例模式
应用场景：回收站对象，音乐播放器，开发游戏软件，数据库配置、数据库连接池的设计

### 魔法方法
含义：在python中，__ xx __()的函数叫做魔法方法，指的是具有特殊功能的函数
常见的魔法方法：
![alt text](.assets_IMG/python/image-175.png)
![alt text](.assets_IMG/python/image-176.png)
![alt text](.assets_IMG/python/image-177.png)

## 17-文件读写
### 文件基础操作
文件：就是存储在某种长期存储设备上的一段数据
文件基础操作：
+ 打开文件-->读写文件-->关闭文件
文件对象的方法
1. open():创建一个file对象，默认是以只读模式打开
2. read(n):n表示从文件中读取的数据的长度，没有传n值或者负值就默认一次性读取文件的所有值
3. write():将指定内容写入文件
4. close():关闭文件
属性：
文件名.name:返回要打开的文件的文件名，可以包含文件的具体路径
文件名.mode:返回文件的访问模式
文件名.closed:检测文件是否关闭，关闭就返回True
![alt text](.assets_IMG/python/image-178.png)

### 读写操作
文件读写：
![alt text](.assets_IMG/python/image-179.png)
![alt text](.assets_IMG/python/image-180.png)
![alt text](.assets_IMG/python/image-181.png)
![alt text](.assets_IMG/python/image-182.png)

### 访问模式
![alt text](.assets_IMG/python/image-183.png)
file=open('text.txt','r')
读取文件路径时，要加上/来取消转义，路径后还要加上文件的后缀
![alt text](.assets_IMG/python/image-187.png)
1. r:只读模式（默认模式），文件必须存在，不存在就会报错
2. w:只写模式，文件存在就会先清空文件内容，在写入添加内容，不存在就创建新文件
3. +：表示可以同时读写某个文件，使用+会影响文件的读写效率，开发过程中更多时候会以只读，只写的方式操作文件，
4. r+：可读写文件，文件不存在就会报错。
5. w+：先写再读，指针在写入后面，读取不到内容，文件存在就重写编辑文件，不存在就创建新文件
6. a:追加模式，不存在就创建新文件写入，存在就在已经有内容的基础上追加新内容

文件指针：标记从哪个位置开始读取数据
w+读取方式：
![alt text](.assets_IMG/python/image-184.png)

with open：代码执行完，系统会自动调用f.close(),可以省略文件关闭步骤
![alt text](.assets_IMG/python/image-185.png)

### 编码格式
注意：file对象的encoding参数的默认值与平台有关，比如Windows上默认字符编码为GBK
encoding表示编码集，根据文件的实际保存编码进行获取数据，对于我们而言，使用更多的是utf-8
![alt text](.assets_IMG/python/image-186.png)

案例：图片复制 "rb"
![alt text](.assets_IMG/python/image-188.png)

### 目录常用操作
导入模块import os
![alt text](.assets_IMG/python/image-189.png)
![alt text](.assets_IMG/python/image-190.png)

## 18-迭代器、生成器
### 迭代器
可迭代对象 Iterable
含义：可以通过for...in...这类语句遍历读取数据的对象称之为可迭代对象
遍历（迭代）：依次从对象中把一个个元素取出来的过程
数据类型：str、list、tuple、dict、set等
可迭代对象的条件：
1. 对象实现了__ iter __()方法
2. __ iter __()方法返回了迭代器对象

for循环工作原理
1. 先通过__iter__()获取可迭代对象的迭代器
2. 对获取到的迭代器不断调用__next__()方法来获取下一个值并将其赋值给临时变量i

isinstance():判断一个对象是否是可迭代对象或者是一个已知的数据类型
导入模块
from collections.abc import Iterable
![alt text](.assets_IMG/python/image-191.png)

迭代器 Iterator
含义：是一个可以记住遍历位置的对象，在上次停留的位置继续去做一些事情
凡是可以作用于next()的都是迭代器
iter():获取可迭代对象的迭代器
next():一个个取元素，取完元素后会引发一个异常
![alt text](.assets_IMG/python/image-192.png)
第二种方法
![alt text](.assets_IMG/python/image-193.png)

步骤：
1. iter()调用对象的__iter__(),并把__iter__()方法的返回值结果作为自己的返回值
2. next()调用对象的__next__(),一个个取元素
3. 所有元素都取完了，__ next __()将引发StopIteration异常

![alt text](.assets_IMG/python/image-194.png)

迭代器协议：
含义：对象必须提供一个next方法，执行改方法要么就返回迭代中的下一项，要么就引发StopIteration异常，来终止迭代

自定义迭代器类：
特性：__ iter __() 和 __ next __()
![alt text](.assets_IMG/python/image-195.png)

### 生成器
python提供的一种非常简便的语法能让我们来自己写出的迭代器，python中一边循环一边计算的机制，叫做生成器。
使用了vield的函数被称为生成器（generator）

生成器表达式
![alt text](.assets_IMG/python/image-196.png)

生成器函数
python中使用了yield关键字的函数就称为生成器函数
yield的作用：
+ 类似于return，将指定或者多个值返回给调用者
+ yield语句一次返回一个结果，在每个结果中间，挂起函数，执行next(),在重新从挂起点继续往下执行
是函数中断，并保存中断的状态
![alt text](.assets_IMG/python/image-197.png)
![alt text](.assets_IMG/python/image-198.png)
![alt text](.assets_IMG/python/image-199.png)

总结：
+ 可迭代对象：只实现了python迭代协议，可以通过for...in...循环遍历的对象，比如list、dict、str...、迭代器、生成器
+ 迭代器：可以记住自己遍历位置的对象，直观体现就是可以使用next()函数返回值，迭代器只能往前不能往后，遍历完毕后，next()会抛出异常
+ 生成器：特殊的迭代器，需要注意迭代器并不一定是生成器，它是python中通过简便的方法写出迭代器的一种手段
包含关系：可迭代对象>迭代器>生成器

## 19-线程
### 多线程：同时运行多个线程
进程：是操作系统进行资源分配的基本单位，每打开一个程序至少就会有一个进程
线程：是CPU调度的基本单位，每一个进程至少会有一个线程，这个线程通常就是我们所说的主线程
一个进程默认有一个线程，进程里面可以创建多个线程，线程是依附在进程里面的，没有进程就没有线程

导入线程模块：import threading
Thread线程类参数：
target：执行的任务名
args:以元组的形式给任务传参
kwargs：以字典的形式给任务传参
![alt text](.assets_IMG/python/image-200.png)
![alt text](.assets_IMG/python/image-201.png)
![alt text](.assets_IMG/python/image-202.png)

多线程特点：
+ 线程之间执行是无序的
+ 线程之间共享资源（全局变量）
![alt text](.assets_IMG/python/image-203.png)
+ 资源竞争
![alt text](.assets_IMG/python/image-204.png)

### 线程同步
两种方式：join和互斥锁
互斥锁：对共享的数据进行锁定，保证多个线程访问共享数据不会出现数据错误问题：保证同一时刻只能有一个线程去操作
方法：
+ acquire():上锁
+ release():释放锁
注意：这两种方式必须成对出现，不然容易形成死锁
死锁：一直等待对方释放锁，死锁会造成应用程序停止响应，不在处理任务，死锁会影响代码的执行效率
注意：互斥锁是多个线程一起去抢，抢到锁的线程先执行
![alt text](.assets_IMG/python/image-205.png)

## 20-进程
进程：是操作系统进行资源分配的基本单位，是操作系统结构的基础，每打开一个程序至少就会有一个进程
进程的状态：
1. 就绪状态：运行的条件已经满足，等待cpu的执行
2. 执行状态：CPU正在执行其功能
3. 等待（阻塞）状态：等待某些条件的满足，如一个程序sleep，就出等待状态
![alt text](.assets_IMG/python/image-206.png)

### 进程语法结构
multiprocessing模块提供了Process类代表进程对象

Process类参数：
+ target：执行的任务名，即子进程要执行的任务
+ args:以元组的形式传参
+ kwargs：以字典的形式传参

方法：
1. start():开启子进程
2. is_alive():判断子进程是否还活着，存活返回True，死亡返回False
3. join():主进程等待子进程执行结束
![alt text](.assets_IMG/python/image-208.png)

导入模块
from multiprocessing import Process

常用的属性：
name:当前进程的别名，默认Process-N
pid:当前进程的进程编号
![alt text](.assets_IMG/python/image-207.png)

### 进程间不共享全局变量
if __ name __ == '__ main __':的作用：
1. 防止别人导入文件时执行main里面的方法
2. 防止Windows系统递归创建子进程
![alt text](.assets_IMG/python/image-209.png)

### 进程间的通信
主要使用Queue（队列）：
q.put():放入数据
q.get():取出数据
q.empty():判断队列是否为空
q.qsize():返回当前队列包含的消息数量
q.full():判断队列是否为满

导入模块from queue import Queue
![alt text](.assets_IMG/python/image-210.png)

## 22-协程
协程是单线程下的开发，又称为微线程，纤程。英文名Coroutine
协程是python中另外一种实现多任务的方式，只不过比线程更小，占用更小的执行单元（理解为需要的资源）。它自带CPU上下文，这样只要在合适的时机，我们可以把一个协程切换到另一个协程。只要这个过程中保存或恢复CPU上下文那么程序还是可以运行的
注意：线程和进程的操作是由程序触发系统接口，最后的执行者是系统，协程的操作则是程序员
![alt text](.assets_IMG/python/image-211.png)
应用场景：
1. 如果一个线程里面io操作比较多的时候，可以用协程
IO：imput/output
常见的io操作：文件操作、网络请求
2. 适合高并发处理

### greenlet
为了更好的使用协程来完成多任务，python中的greenlet模块对齐封装，从而使得切换任务变的更加简单
greenlet：是一个由c语音实现的协程模块，通过设置Switch（）来实现任意函数之间切换
安装命令： win+r -> cmd -> pip install greenlet
卸载命令： win+r -> cmd -> pip uninstall greenlet
查看自己已安装模块：pip list
注意：greenlet属于手动切换，遇到IO操作，程序会阻塞，而不能进行自动切换

通过greenlet实现任务的切换
![alt text](.assets_IMG/python/image-212.png)

### gevent
遇到IO操作时，会进行自动切换，属于主动式切换，比greenlet更加强大，能够自动切换任务的第三方库
安装命令： win+r -> cmd -> pip install gevent
卸载命令： win+r -> cmd -> pip uninstall gevent
注意：文件名不要和第三方模块或内置模块重名

使用方法：
导入模块：import gevent
gevent.spawn（函数名）：创建协程对象
gevent.sleep():耗时操作
gevent.join():阻塞，等待某个协程执行结束
gevent.joinall():等待所以协程对象都执行结束，在退出，参数是协程对象列表
![alt text](.assets_IMG/python/image-213.png)
![alt text](.assets_IMG/python/image-214.png)

### monket补丁
monket补丁：拥有在模块运行时替换的功能
导入模块：from gevent import monkey
![alt text](.assets_IMG/python/image-215.png)

总结：
线程：CPU调度的基本单位
进程：是资源分配的基本单位
进程、线程、协程对比：
进程切换需要的资源最大，效率最低，线程需要的资源一般，效率一般，协程需要的资源最小，效率最高
多线程适合IO密集型操作（文件操作、爬虫），多进程适合CPU密集型操作（科学及计算、对视频进行高清解码，计算圆周率等）
进程线程协程都是可以完成多任务的，可以根据实际开发的需要使用

## 23-正则基础
### 正则表达式
含义：字符串处理工具，记录文本规则的代码
注意：需要导入re模块 import re
特点：语法比较复杂，可读性较差，通用性强，适用于多种语言
步骤：
![alt text](.assets_IMG/python/image-216.png)
re.match(pattern,string)
pattern 匹配的正则表达式
string 要匹配的字符串
![alt text](.assets_IMG/python/image-217.png)

### 匹配单个字符
![alt text](.assets_IMG/python/image-218.png)
![alt text](.assets_IMG/python/image-219.png)
![alt text](.assets_IMG/python/image-220.png)
![alt text](.assets_IMG/python/image-221.png)

### 匹配多个字符
![alt text](.assets_IMG/python/image-222.png)
![alt text](.assets_IMG/python/image-223.png)
![alt text](.assets_IMG/python/image-224.png)

### 匹配开头和结尾
![alt text](.assets_IMG/python/image-225.png)
^还有取反的意思
![alt text](.assets_IMG/python/image-226.png)
![alt text](.assets_IMG/python/image-227.png)
结尾需要把前面的字符串都读取出来

## 24-正则进阶
### 匹配分组
![alt text](.assets_IMG/python/image-228.png)
![alt text](.assets_IMG/python/image-229.png)
![alt text](.assets_IMG/python/image-230.png)
![alt text](.assets_IMG/python/image-231.png)
![alt text](.assets_IMG/python/image-232.png)

### 高级用法
![alt text](.assets_IMG/python/image-233.png)
![alt text](.assets_IMG/python/image-234.png)
总结：
match():从头开始匹配，匹配成功返回match对象，通过group（）进行提取，匹配失败就返回None，只匹配一次
search（）：从头到尾匹配，匹配成功就返回第一个成功匹配的对象，通过group（）进行提取，匹配失败就返回None，只匹配一次
finall():从头到尾匹配，匹配成功就返回一个列表，匹配所有匹配成功的数据，不需要通过group（）进行提取，没有group（）

![alt text](.assets_IMG/python/image-235.png)
![alt text](.assets_IMG/python/image-236.png)
没有设置次数，默认全部

### 贪婪与非贪婪
贪婪匹配：在满足匹配时，匹配尽可能长的字符串，默认情况下，采用贪婪匹配
非贪婪匹配：在满足匹配时，匹配尽可能短的字符串，使用？来表示非贪婪匹配
![alt text](.assets_IMG/python/image-237.png)

### 原生字符串
在python中字符串前面加上r表示原始字符串
![alt text](.assets_IMG/python/image-238.png)

## 25-内置模块
### os模块：用于和操作系统进行交互
通用操作：
1. 获取平台信息
2. 对目录的操作
3. 判断操作
导入模块import os
![alt text](.assets_IMG/python/image-239.png)

### sys模块
作用：负责程序跟python解释器的交互
![alt text](.assets_IMG/python/image-240.png)
导入模块import sys
![alt text](.assets_IMG/python/image-241.png)

### time模块
![alt text](.assets_IMG/python/image-242.png)
导入模块import time
三种时间表示：
+ 时间戳（timestamp）
+ 格式化的时间字符串（format time）
+ 时间元组（strut_time）
time.sleep():延时操作，以秒为单位
time.time():获取到当前时间戳，以秒计算，从1970年1月1日00：00：00到现在的时间差，返回的是浮点型
time.localtime():将一个时间戳转为当前时区的strut_time
time.asctime():获取系统当前时间,把strut_time换成固定的字符串表达式
time.ctime():获取系统当前时间,把时间戳换成固定的字符串表达式

time.strftime(格式化字符串，strut_time) #将strut_time转为时间字符串
time.strptime(时间字符串，格式化字符串)  #将时间字符串转为strut_time
![alt text](.assets_IMG/python/image-245.png)

时间字符串支持的格式符号
![alt text](.assets_IMG/python/image-243.png)
![alt text](.assets_IMG/python/image-244.png)

### logging模块
导入模块import logging
作用：用于记录日志信息
日志的作用：
1. 程序调试
2. 了解软件程序运行情况是否正常
3. 软件程序运行故障分析与问题定位
logging中的等级：
![alt text](.assets_IMG/python/image-246.png)
![alt text](.assets_IMG/python/image-247.png)

logging.basicConfig() #配置root logger的参数
![alt text](.assets_IMG/python/image-249.png)

日志格式：
![alt text](.assets_IMG/python/image-248.png)

### random模块
导入random模块：import random
作用：用于实现各种分布的伪随机数生成器，可以根据不同的实数分布来随机生成值
![alt text](.assets_IMG/python/image-250.png)

## 26-Linux基本命令
### 基本命名
1. 关机
poweroff---立刻关机
shutdown -h now---立刻关机，也可以换成数字或者具体时间
2. 重启
reboot---立刻重启
shutdown -r now---立刻重启，也可以换成数字或者具体时间
shutdown -c---取消

### 目录操作命令
1. cd---目录切换
![alt text](.assets_IMG/python/image-251.png)
2. ls---目录查看
![alt text](.assets_IMG/python/image-252.png)
3. mkdir---创建目录
![alt text](.assets_IMG/python/image-253.png)
4. rm---删除目录或文件
![alt text](.assets_IMG/python/image-254.png)
注意：rm -rf/*属于自杀命令，慎重使用
5. mv和cp---目录修改
![alt text](.assets_IMG/python/image-255.png)
6. find---目录搜索
![alt text](.assets_IMG/python/image-256.png)

### 文件操作命令
1. touch文件名：新建文件
2. rm-rf文件名：删除文件
3. vi文件名：修改文件
4. cat/more/less/tail:查看文件
![alt text](.assets_IMG/python/image-258.png)

vi编辑器的三种形式：
1. 命令行模式（command mode）
2. 编辑模式（Insert mode）
3. 底行模式（last line mode）
![alt text](.assets_IMG/python/image-257.png)

### 压缩文件操作命令
打包和压缩
1. Windows的压缩文件的拓展名：.zip/.rar
2. Linux中的打包文件：aa.tar
3. Linux中的压缩文件：bb.gz
4. Linux中打包并压缩的文件：.tar.gz

压缩文件操作命令
1. 压缩：tar -zcvf 打包压缩后的文件名 要打包的文件
2. 解压：tar -zxvf 压缩文件

### 其他常见命令
1. pwd：查看当前目录
2. ps -ef:查看所有正在运行的进程
3. clear：清空终端屏幕
4. Ctrl+L:清屏
5. su - 用户名：切换用户
6. tab：自动补全
7. ip addr：查看ip地址
8. service network restart：重启网络

## 爬虫基本介绍
### 爬虫概念

网络请求：
http://www.baidu.com --- url 统一资源定位符

请求过程：
客户端，指web浏览器向服务器发送请求

请求分为四部分：
1. 请求网址 --- request url
2. 请求方法 --- request methods
3. 请求头 --- request header
4. 请求体 --- request body

F12 查看请求响应

### 爬虫的作用：
1.数据采集 2.软件测试 3.抢票  4.网络安全 5.web漏洞扫描

爬虫分类：
根据爬取网站的数量，可以分为：通用爬虫 和 聚焦爬虫（主要学习）
根据获取数据的目的，可以分为：功能性爬虫 和 数据增量爬虫
![alt text](.assets_IMG/python/image-259.png)

### 爬虫的基本流程
流程：url（网址资源定位符）--> 对url发送网络请求，获取网络请求的响应 --> 解析响应，提取数据 --> 保存数据
![alt text](.assets_IMG/python/image-260.png)

1. 确认目标：目标url：www.baidu.com
2. 发送请求：发送网络请求，获取到指定的服务端给你响应
3. 提取数据：从响应中提取特定的数据 jsonpath/xpath/re
4. 保存数据：本地（html、json、txt）、数据库
获取到的响应中，有可能会提取到还需要继续发送请求的url，可以拿着解析到的url继续发送请求

robots协议
robots协议并不是一个规范，只是约定俗成

网络通信：
电脑（浏览器）：url --- www.baidu.com
DNS服务器：ip地址标注服务器  --- 1.1.1.1 IP地址
DNS服务器返回IP地址给浏览器
浏览器拿到IP地址去访问服务器，返回响应
服务器返回给我们的响应数据， html/css/js/jpg...

百度首页：实际上由很多部分组成起来
html：文本
css：样式，控制文字大小，颜色
js：行为，包括鼠标点击
jpg：图片

网络通信的实际原理：
一个请求只能对应一个数据包（文件）
之后抓包可能会有很多个数据包，共同组成了这个页面

### http协议和https协议
http协议：规定了服务器和客户端互相通信的规则

http协议：超文本传输协议，默认端口号是80
超文本：不仅仅局限于文本，还包含图片、音频、视频
传输协议：指使用共用约定的固定格式来传递转换成字符串的超文本内容

https协议：http+ssl（安全套接字层）默认端口号是443
带有安全套接字层的超文本传输协议，但是性能更低
ssl对传输内容进行加密

http请求/响应的步骤：
1. 客户端连接到web服务器
2. 发送http请求
3. 服务器接受请求返回响应
4. 释放连接tcp连接
5. 客户端解析html内容

### 请求头
![alt text](.assets_IMG/python/image-261.png)
请求方式：get 和 post
get向服务器要资源
post向服务器提交资源

常见的响应状态码
![alt text](.assets_IMG/python/image-262.png)

User-Agent：模拟正常用户
cookie：登录保持
referer：当前这一次请求是由哪个请求过来的

抓包得到的响应内容才是判断依据，elements中的源码是渲染之后的源码，不能做为判断标准。

## requests库基本使用
### 基本使用
requests模块作用：发送http请求，获取响应数据
requests模块是第三方模块，需要安装
安装命令：pip install requests
![alt text](.assets_IMG/python/image-263.png)
![alt text](.assets_IMG/python/image-264.png)

响应的保存
例子：使用requests库保存图片
![alt text](.assets_IMG/python/image-265.png)

响应对象的其他属性
response.text 和 response.content的区别：
text：str类型，requests模块自动根据http头部响应的编码作出的有根据的推测---网页
content：bytes类型，可以通过decode（）解码---视频、图片

常用的属性和方法：
![alt text](.assets_IMG/python/image-266.png)
response.apparent_encoding：响应对象的编码方式

### 用户代理
百度首页代码爬取到的比较少
请求头中user-agent字段必不可少，表示客户端的操作系统以及浏览器的信息
![alt text](.assets_IMG/python/image-267.png)

user-agent池：防止反爬
![alt text](.assets_IMG/python/image-268.png)
![alt text](.assets_IMG/python/image-269.png)

浏览器发送请求的原理
1. 构建请求
2. 查找缓存
3. 准备ip地址和端口
4. 等待tcp队列
5. 建立tcp连接
6. 发送http请求

浏览器会向服务器发送请求行，包括请求方法，请求url，http协议

### url传参
https://www.baidu.com/s?ie=utf-8&f=8&rsv_bp=1&rsv_idx=1&tn=baidu&wd=%E5%AD%A6%E4%B9%A0&fenlei=256
字符串被当作url提交时，会被自动进行url编码处理
输送---学习  明文
发送请求时---%E5%AD%A6%E4%B9%A0  密文
导入模块：from urllib.parse import quote,unquote
quote():明文转密文
unquote()：密文转明文
![alt text](.assets_IMG/python/image-270.png)

### 发送带参数的请求
![alt text](.assets_IMG/python/image-271.png)
第一种方式：
![alt text](.assets_IMG/python/image-273.png)
通过params携带参数字典
1. 构建请求参数字典
2. 发送请求的时候带上请求参数字典
第二种方式：
![alt text](.assets_IMG/python/image-272.png)

例子：
网易云图片
![alt text](.assets_IMG/python/image-274.png)

网易云歌曲
![alt text](.assets_IMG/python/image-275.png)
找到后缀名为.m4a的url

网易云MV
![alt text](.assets_IMG/python/image-276.png)

贴吧单页获取案例
![alt text](.assets_IMG/python/image-277.png)
贴吧翻页
![alt text](.assets_IMG/python/image-278.png)
![alt text](.assets_IMG/python/image-279.png)

面向对象改写翻页
![alt text](.assets_IMG/python/image-280.png)
![alt text](.assets_IMG/python/image-281.png)

## requests发送post请求
### post请求
post请求：登录注册，传输大文本内容
导入模块：import requests
requests.post(url,data)
data参数接受一个字典

get和post区别：
get请求---比较多，post---比较少
get请求直接向服务器发送请求，获取响应内容
post请求先给服务器一些数据，然后获取响应

get请求携带参数---params
post请求携带参数---data

### cookie 模拟登录
找到登录后的url
构建headers
在headers中添加cookie
发送请求
![alt text](.assets_IMG/python/image-282.png)

post请求举例---金山翻译
![alt text](.assets_IMG/python/image-283.png)
![alt text](.assets_IMG/python/image-284.png)

### session
作用：自动处理发送请求获取响应过程中产生的cookie，进而达到状态保持的目的
自动处理cookie，即下一次请求会带上前一次的cookie

使用方法：requests.session() --- 实例化session对象
1. 对访问登录后才能访问的页面去进行抓包
2. 确定登录请求的url地址，请求方法和所需的参数
3. 确定登录后才能访问的页面url和请求方法
4. 利用requests.session完成代码
![alt text](.assets_IMG/python/image-285.png)

### cookie池
user-agent池：短时间内多次发出请求，尽量每一次请求都用不同的用户代理
cookie池：每一个cookie就代表一个账号

cookie是有有效期的
session不用担心有效期的问题

cookie和session的区别：
1. cookie数据放在客户的浏览器上，session数据放在服务器上
2. cookie不是很安全，别人可以分析存放在本地的cooker并进行cookie欺骗，考虑到安全应当使用session
3. session会在一定时间内保存在服务器上，考虑到减轻服务器性能方面，应当使用cookie
4. 可以考虑将登录信息等重要信息存放在session，其他信息如果需要保留，可以存放cookie中

### 代理
代理IP：是一个IP，指向的是一个代理服务器
代理服务器能够帮我们向目标服务器转发请求
![alt text](.assets_IMG/python/image-286.png)

ip地址：精确的定位

代理可以分为正向代理和反向代理
+ 正向代理：给客户端做代理，让服务器不知道客户端的真实身份，保护自己的ip地址不会封，封也是封代理ip
+ 反向代理：给服务器做代理，让浏览器不知道服务器的真实地址，保护服务端
正向代理保护客户端，反向代理保护服务端

代理实际上理论来说分为三类：
1. 透明代理：服务器知道我们使用代理ip，也知道真实ip
2. 匿名代理：服务器能够检测到使用代理ip，不知道真实ip
3. 高匿代理：服务器不能检测使用代理ip，也不知道真实ip

### 代理ip的使用
![alt text](.assets_IMG/python/image-287.png)
以键值对的形式，固定的语法，IP地址：端口号
![alt text](.assets_IMG/python/image-288.png)
![alt text](.assets_IMG/python/image-289.png)
+ 代理IP无效，会自动使用本机的真实IP，所以才会访问成功


