# c++基础入门
## 1.c++初始
### 1.1 c++第一个程序
![alt text](.assets_IMG/C++/image.png)
![alt text](.assets_IMG/C++/image-1.png)
![alt text](.assets_IMG/C++/image-2.png)    这里的endl     （  l是L的小写）  


![alt text](.assets_IMG/C++/image-3.png)

### 1.2注释
两种格式
1.单行注释：// 描述信息
2.多行注释：/* 描述信息 */
![alt text](.assets_IMG/C++/image-4.png)
![alt text](.assets_IMG/C++/image-5.png)


### 1.3 变量
作用：给一段指定的内存空间起名，方便操作这段内容。
变量存在的意义：方便我们管理内存空间
变量创建的语法： 数据类型  （变量名a）=变量初始值;  
 int a = 10;
![alt text](.assets_IMG/C++/image-6.png)


### 1.4 常量
作用：用于记录程序中不可更改的数据
c++定义常量的两种方式
1. #define宏常量
   #define写在文件上方
2. const修饰的变量  
![alt text](.assets_IMG/C++/image-7.png)
![alt text](.assets_IMG/C++/image-8.png)

### 1.5 关键字
作用：c++中预先保留的单词（标识符）
+ 在定义变量或常量时，不要用关键字
  c++关键字如下：
 ![alt text](.assets_IMG/C++/image-9.png)
 + 创建变量：数据类型  变量名称=变量初始值
 + 例：int int=10；  错误 第二个int是关键字 不能用


### 1.6 标识符命名规则
作用：c++规定给标识符（变量，常量）命名时，有自己的规则
+ 标识符不能是关键字
+ 标识符只能由字母，数字，下划线组成
+ 第一个字符必须为字母或下划线
+ 标识符中字母区分大小写
建议：给标识符命名时，争取做到见名知意。


## 2 数据类型
c++规定在创建一个变量或常量时，必须要指出相应的数据类型，否则无法给变量分配内存
意义：给变量合适的内存空间
### 2.1 整形
作用：整形变量表示的是整数类型的数据
+ 语法：数据类型 变量名=变量初始值
+ int a = 10;
![alt text](.assets_IMG/C++/image-10.png)
short 短整型（-32768 到 32767）
超出这个范围就会出错 变成最小值
+ 日常使用中使用 int整形

### 2.2 sizeof关键字
作用：利用sizeof关键字可以统计数据类型所占的内存大小
语法：sizeof（数据类型/变量）
![alt text](.assets_IMG/C++/image-11.png)
整形大小比较
short< int <= long <= long long


### 2.3 实型（浮点型）
作用：用于表示小数
浮点型变量分为两种：
1.单精度float
2.双精度double
区别在于数字范围不同
|数据类型|占用空间|有效数字范围|
|:------:|:-----:|:-----:|
|float|4字节|7为有效数字|
|double|8字节|15-16位有效数字|


![alt text](.assets_IMG/C++/image-12.png)


### 2.4 字符型
作用：字符型变量用于显示单个字符
语法：char ch = 'a' ;
+ 在显示字符型变量时，用单引号将字符括起来，不要用双引号
+ 单引号字符内只能有一个字符，不可以是字符串
c和c++中字符型变量只占用1个字节
字符型变量并不是把字符本身放到内存中存储，而是将对应的ASCII编码放入存储单元
![alt text](.assets_IMG/C++/image-13.png)
ASCII码大致由以下部分组成：
+ ASCII非打印控制字符：0-31分配给控制字符，用于控制像打印机等一些外围设备
+ ASCII打印字符：数字32-126分配给能在键盘上找到的字符，当查看或打印文档时就会出现
+ a-97       A-65


### 2.5 转义字符
作用：用于表示一些不能显示出来的ASCII字符
![alt text](.assets_IMG/C++/image-14.png)
常用的转义字符：\n   \t    \\
![alt text](.assets_IMG/C++/image-15.png)


### 2.6 字符串型
作用：用于表示一串字符
两种风格：
1.c风格字符串：  char  变量名[]="字符串值";
+ 有中括号和双引号

2.c++风格字符串： string 变量名="字符串值"；
+ 要有头文件 #include < string >和双引号
  
![alt text](.assets_IMG/C++/image-16.png)


### 2.7 布尔类型bool
作用：布尔数据类型代表真或假的值
bool类型只有两个值：
+ true--真（本质是1）
+ false--假（本质是0）
  
bool类型占一个字节大小
![alt text](.assets_IMG/C++/image-17.png)


### 2.8 数据的输入
作用：用于从键盘获取数据
关键字：cin
语法：cin >> 变量
![alt text](.assets_IMG/C++/image-18.png)



## 3 运算符
作用：用于执行代码的运算
![alt text](.assets_IMG/C++/image-19.png)
### 3.1 算术运算符
![alt text](.assets_IMG/C++/image-20.png)

![alt text](.assets_IMG/C++/image-21.png)


+ 取模（取余）运算中分母也不能为0
+ 两个小数也不能取模运算
总结：只有整数运算可以取模运算


递增递减运算
![alt text](.assets_IMG/C++/image-22.png)

同理递减也相同


### 3.2 赋值运算符
作用：用于将表达式的值赋给变量
![alt text](.assets_IMG/C++/image-23.png)
![alt text](.assets_IMG/C++/image-24.png)


### 3.3 比较运算符
作用：用于表达式的比较，并返回一个真值（1）或假值（0）
![alt text](.assets_IMG/C++/image-25.png)
![alt text](.assets_IMG/C++/image-26.png)
+ 要加（   ）使其具有优先级



### 3.4 逻辑运算符
作用：用于根据表达式的值返回真值或假值
![alt text](.assets_IMG/C++/image-27.png)  

![alt text](.assets_IMG/C++/image-28.png)  
真为假， 假为真


![alt text](.assets_IMG/C++/image-29.png)
同真为真，其余为假


![alt text](.assets_IMG/C++/image-30.png)
同假为假， 其余为真


## 4 程序流程结构
c/c++支持最基本的三种程序运行结构：
+ 顺序结构：程序按顺序执行， 不发生跳转
+ 选择结构：依据条件是否满足，有选择的执行相应的功能
+ 循环结构：依据条件是否满足，循环多次执行某段代码

### 4.1 选择结构
#### 4.1.1   if语句
作用：执行满足条件的语句
if语句的三种形式
+ 单行格式if语句
+ 多行格式if语句
+ 多条件的if语句


1.单行格式if语句
![alt text](.assets_IMG/C++/image-32.png)
![alt text](.assets_IMG/C++/image-31.png)
+ if条件不要加分号

2.多行格式if语句
![alt text](.assets_IMG/C++/image-33.png)
![alt text](.assets_IMG/C++/image-34.png)

3.多条件的if语句
![alt text](.assets_IMG/C++/image-35.png)

![alt text](.assets_IMG/C++/image-36.png)


嵌套if语句
作用：在if语句中，可以嵌套使用if语句，达到更准确的判断。
![alt text](.assets_IMG/C++/image-37.png)

例：判断三只小猪a,b,c   哪只最重？
![alt text](.assets_IMG/C++/image-38.png)


#### 4.1.2 三目运算符
作用：通过三目运算符实现简单的判断
语法：表达式1 ？ 表达式2 ： 表达式3
解释：
如果表达式1的值为真，执行表达式2，
否则执行表达式3
![alt text](.assets_IMG/C++/image-39.png)
+ 三目运算符中返回的是变量，可以继续赋值

#### 4.1.3 Switch语句
作用：执行多条件分支语句
语法：
![alt text](.assets_IMG/C++/image-40.png)
+ break；代表退出当前分支，没有break，程序会一直执行。
![alt text](.assets_IMG/C++/image-41.png)

### 4.2 循环结果
#### 4.2.1 while循环语句
作用：满足循环条件，执行循环语句
语法：while（循环条件）{ 循环语句 }
解释： 只要循环条件的结果为真，就执行循环语句
![alt text](.assets_IMG/C++/image-42.png)
![alt text](.assets_IMG/C++/image-43.png)

while循环练习：猜数字
系统随机生成1-100之间的数字，玩家进行猜测，如果猜错，提示猜大还是猜小，如果猜对，则恭喜获胜，并退出游戏。
![alt text](.assets_IMG/C++/image-44.png)


#### 4.2.2 do...while循环语句
作用：满足循环条件，执行循环语句
语法：do{循环语句}while(循环条件);
注意：与while的区别在于do...while会先执行一次循环语句，再判断循环条件。
![alt text](.assets_IMG/C++/image-45.png)


案列：水仙花数
水仙花数是指一个3位数，它的每个位上的数字的3次幂之和等于它本身
列如：1^3+5^3+3^3=153
请利用do...while语句，求出所有3位数中的水仙花数
+ 思路
![alt text](.assets_IMG/C++/image-46.png)
![alt text](.assets_IMG/C++/image-47.png)

#### 4.2.3 for循环语句
作用：满足循环条件，执行循环语句
语法：for(起始表达式；条件表达式；末尾循环体){循环语句;}
![alt text](.assets_IMG/C++/image-48.png)
+ 注意：（）中间用；分割
+ 总结：相比while， do...while，for更常用 结构更清晰

练习案例：敲桌子
从1开始到数字100，如果数字个位或十位含有7，或者是7的倍数，我们打印敲桌子，其余数字直接打印输出
![alt text](.assets_IMG/C++/image-49.png)


#### 4.2.4 嵌套循环
作用：在循环体中在嵌套一层循环，解决一些实际问题
![alt text](.assets_IMG/C++/image-50.png)
![alt text](.assets_IMG/C++/image-51.png)

练习案例：乘法口诀表
利用嵌套循环，实现九九乘法表
![alt text](.assets_IMG/C++/image-52.png)
![alt text](.assets_IMG/C++/image-53.png)

### 4.3 跳转语句
#### 4.3.1 break语句
作用：用于跳出选择结构或者循环结构
break使用的时机
+ 出现在Switch条件语句中，作用是终止casc并跳出switch
+ 出现在循环语句中，作用就是跳出当前的循环语句
+ 出现在嵌套循环中，跳出最近的内层循环语句
![alt text](.assets_IMG/C++/image-54.png)
![alt text](.assets_IMG/C++/image-55.png)

#### 4.3.2 continue语句
作用：在循环语句中，跳过本次循环中余下尚未执行的语句，继续执行下一次循环
![alt text](.assets_IMG/C++/image-56.png)

#### 4.3.3 goto语句
作用：可以无条件跳转语句
语法：goto 标记
解释：如果标记的名称存在，执行到goto语句时，会跳转到标记的位置
![alt text](.assets_IMG/C++/image-57.png)


## 5 数组
### 5.1 概述
所谓数组，就是一个集合，里面存放了相同类型的数据元素
+ 特点1：数组中的每个数据元素都是相同的数据类型
+ 特点2：数组是由连续的内存位置组成的

### 5.2 一维数组
#### 5.2.1 一维数组定义方式
三种方式：
![alt text](.assets_IMG/C++/image-58.png)
![alt text](.assets_IMG/C++/image-59.png)
![alt text](.assets_IMG/C++/image-60.png)
+ 如果在初始化数据时，没有全部填写完，会用0来填补
![alt text](.assets_IMG/C++/image-61.png)
+ 总结1：数组名的命名规范与变量名规范一致，不能重名
+ 总结2：数组中下标是从0开始索引

#### 5.2.2 一维数组数组名
一维数组名称的用途：
1. 可以统计整个数组在内存中的长度
2. 可以获取数组在内存的首地址
![alt text](.assets_IMG/C++/image-62.png)
+ 查看单个元素的首地址要加&
一维数组案例：
+ 五只小猪称体重
在一个数组中记录五只小猪的体重
如：int arr[5]={300,350,200,400,250};
找出并打印最重的小猪体重
![alt text](.assets_IMG/C++/image-63.png)

+ 数组元素逆置
请声明一个5个元素的数组，并将元素逆置
（如原数组元素为：1，3，2，5，4；逆置后输出的结果为：4,5,2,3,1）；
![alt text](.assets_IMG/C++/image-64.png)
+ 思路：
![alt text](.assets_IMG/C++/image-65.png)

#### 5.2.3 冒泡排序
作用：最常用的排序算法，对数组内元素进行排序
1. 比较相邻的元素。如果第一个比第二个大，就交换他们两个
2. 对每一对相邻元素做同样的工作，执行完毕后，找到第一个最大值
3. 重复以上的步骤，每次比较次数-1，知道不需要比较
![alt text](.assets_IMG/C++/image-66.png)
![alt text](.assets_IMG/C++/image-67.png)


### 5.3 二维数组
二维数组就是在一维数组上，多加一个维度
#### 5.3.1 二维数组的定义方式：
![alt text](.assets_IMG/C++/image-68.png)
  ![alt text](.assets_IMG/C++/image-69.png)
  ![alt text](.assets_IMG/C++/image-70.png)
  ![alt text](.assets_IMG/C++/image-71.png)
![alt text](.assets_IMG/C++/image-72.png)


#### 5.3.2 二维数组数组名
+ 查看二维数组所占内存空间
+ 获取二维数组首地址
![alt text](.assets_IMG/C++/image-73.png)
+ 查看单个元素的首地址要加 &

#### 5.3.3 二维数组运用案例
![alt text](.assets_IMG/C++/image-74.png)
![alt text](.assets_IMG/C++/image-75.png)


## 6 函数
### 6.1 概述
作用：将一段经常使用的代码封装起来，减少重复代码
一个较大的程序，一般分为若干个程序块，每个模块实现特定的功能

### 6.2 函数的定义
函数的定义一般主要有5个步骤：
1. 返回值类型：一个函数可以返回一个值，在函数定义中
2. 函数名:给函数起个名称
3. 参数列表：使用该函数时，传入的数据
4. 函数体语句：花括号内的代码，函数内需要执行的语句
5. return 表达式：和返回值类型挂钩，函数执行完后，返回相应的数据
![alt text](.assets_IMG/C++/image-76.png)
![alt text](.assets_IMG/C++/image-77.png)


### 6.3 函数的调用
功能：使用定义好的函数
语法：函数名 （参数）
![alt text](.assets_IMG/C++/image-78.png)

### 6.4值传递
+ 所谓值传递就是函数调用时实参将数值传入形参
+ 值传递时，如果形参发生改变，并不会影响实参
![alt text](.assets_IMG/C++/image-79.png) 

### 6.5 函数的常见样式
常见函数的样式有4种：
1. 无参无返
2. 有参无返
3. 无参有返
4. 有参有返
![alt text](.assets_IMG/C++/image-80.png)

### 6.6 函数的声明
作用：告诉编译器函数名称及如何调用函数。
函数的实际主体可以单独定义
+ 函数的声明可以多次，但是函数的定义只能有一次
![alt text](.assets_IMG/C++/image-81.png)

### 6.7 函数的分文件编写
作用：让代码结构更清晰
函数分文件编写一般有4个步骤
1. 创建后缀名为.h的头文件
2. 创建后缀名为.cpp的源文件
3. 在头文件中写函数的声明
4. 在源文件中写函数的定义
![alt text](.assets_IMG/C++/image-82.png)
![alt text](.assets_IMG/C++/image-83.png)
![alt text](.assets_IMG/C++/image-84.png)

## 7 指针
### 7.1 指针的基本概念
指针的作用：可以通过指针间接访问内存  可以把指针看做一个地址
+ 内存编号是从0开始记录的，一般用十六进制数字表示
+ 可以利用指针变量保存地址  

### 7.2 指针变量的定义和使用
指针变量定义语法：数据类型*变量名；
![alt text](.assets_IMG/C++/image-85.png)

### 7.3 指针所占的内存空间
指针也是数据类型
+ int*p 在32位操作系统中占4个字节，在64位操作系统占8个字节,不管是什么数据类型
![alt text](.assets_IMG/C++/image-86.png)

### 7.4 空指针和野指针
空指针：指针变量指向内存中编号为0的空间
用途：初始化指针变量
注意：空指针指向的内存是不可以访问的
![alt text](.assets_IMG/C++/image-87.png)
野指针：指针变量指向非法的内存空间
![alt text](.assets_IMG/C++/image-88.png)
+ 总结：空指针和野指针都不是我们申请的空间，因此不要随意访问。

### 7.5 const修饰指针
const修饰指针有三种情况：
1. const修饰指针---常量指针
+ const int * p = &a ;
+ 特点：指针的指向可以改，但是指针指向的值不能改。
2. const修饰常量---指针常量
+ int * const p = &a ;
+ 特点：指针的指向不能改，但是指针的值可以改。
3. const即修饰指针，又修饰常量
+ const int * const p = &a ;
+ 特点：指针的指向和指针指向的值都不能改
![alt text](.assets_IMG/C++/image-89.png)

### 7.6 指针和数组
作用：利用指针访问数组中的元素
![alt text](.assets_IMG/C++/image-90.png)

### 7.7 指针和函数
作用：利用指针作函数参数，可以修改实参的值
![alt text](.assets_IMG/C++/image-91.png)
+ 总结：值传递不能修改实参，地址传递能修改实参。

### 7.8 指针、数组、函数
案例描述：封装一个函数，利用冒泡排序，实现对整形数组的升序排序
列如数组：int arr[10]={4,3,6,9,1,2,10,8,7,5}
![alt text](.assets_IMG/C++/image-92.png)

## 8 结构体
### 8.1 结构体的基本概念
结构体属于用户自定义的数据类型，允许用户存储不同的数据类型

### 8.2 结构体的定义和使用
语法：struct 结构体名 {结构体成员列表};
通过结构体创建变量的方式有三种：
+ struct 结构体名 变量名
+ struct 结构体名 变量名 = {成员1值，成员2值...}
+ 定义结构体时顺便创建变量
![alt text](.assets_IMG/C++/image-93.png)


### 8.3 结构体数组
作用：将自定义的结构体放入到数组中方便维护
语法：struct 结构体名 数组名 [元素个数] = { {}, {}, {}...}
![alt text](.assets_IMG/C++/image-94.png)


### 8.4 结构体指针
作用：通过指针访问结构体中的成员
+ 利用操作符->可以通过结构体指针访问结构体属性
![alt text](.assets_IMG/C++/image-95.png)


### 8.5 结构体嵌套结构体
作用：结构体中的成员可以是另一个结构体
![alt text](.assets_IMG/C++/image-96.png)
+ 总结：在结构体中可以定义另一个结构体作为成员，用来解决实际问题。


### 8.6 结构体做函数参数
作用：将结构体作为参数向函数中传递
传递方式有两种：
+ 值传递
+ 地址传递
![alt text](.assets_IMG/C++/image-97.png)


### 8.7 结构体中const使用场景
作用：用const来防止误操作
![alt text](.assets_IMG/C++/image-98.png)


### 8.8 结构体案例
#### 8.8.1 案例1
案例描述：
学校正在做毕业设计，每名老师带5个学生，总共3名老师，需求如下
设计学生和老师的结构体，其中在老师的结构体中，有老师姓名和一个存放5名学生的数组作为成员，学生的成员有姓名、考试分数，创建数组存放3名老师，通过函数给每个老师及所带的学生赋值，最终打印出老师的数据以及老师所带的学生的数据。
![alt text](.assets_IMG/C++/image-99.png)
![alt text](.assets_IMG/C++/image-100.png)


#### 8.8.2 案例2
案例描述：
设计一个英雄的结构体，包括成员姓名、年龄、性别；创建结构体数字，数组中存放5名英雄。通过冒泡排序的算法，将数组中的英雄按照年龄进行升序排序，最终打印排序后的结果。
![alt text](.assets_IMG/C++/image-101.png)


# 通讯录管理系统
## 1 系统需求
![alt text](.assets_IMG/C++/image-102.png)
## 2 创建项目
## 3 菜单功能
![alt text](.assets_IMG/C++/image-103.png)
![alt text](.assets_IMG/C++/image-104.png)

## 4 退出功能
功能描述：退出通讯录系统
思路：根据用户不同选择，进入不同的功能，可以选择switch分支结构，将整个构架进行搭建，当用户选择0时候，执行退出，选择其他先不做操作，也不会退出程序。
![alt text](.assets_IMG/C++/image-105.png)

## 5 添加联系人
![alt text](.assets_IMG/C++/image-106.png)

### 5.1 设计联系人结构体
联系人信息包括：姓名、性别、年龄、联系电话、家庭住址

### 5.2 设计通讯录结构体
设计时候可以在通讯录结构体中，维护一个容量为1000的存放联系人的组数，并记录当前联系人数量。
![alt text](.assets_IMG/C++/image-107.png)

### 5.3 main函数中创建通讯录
添加联系人函数封装好后，在main函数中创建一个通讯录变量，这个就是我们需要一直维护的通讯录。

### 5.4 封装添加联系人函数
思路：添加联系人前先判断通讯录是否已满，如果满了就不在添加，未满情况将联系人信息逐个添加到通讯录。
![alt text](.assets_IMG/C++/image-109.png)

## 6 显示联系人
功能描述：显示通讯录中已有的联系人信息

显示联系人实现步骤：
+ 封装显示联系人函数
+ 测试显示联系人功能
思路：判断如果当前通讯录中如果没有人员，就提示记录为空，人数大于0，显示通讯录中信息。
![alt text](.assets_IMG/C++/image-110.png)

## 7 删除联系人
功能描述：按照姓名进行删除指定联系人
删除联系人步骤：
+ 封装检测联系人是否存在
+ 封装删除联系人函数
+ 测试删除联系人功能

### 7.1 封装检测联系人是否存在
设计思路：删除联系人前，我们需要判断用户输入的联系人是否存在，不存在提示用户没有要删除的联系人，如果存在返回联系人在通讯录中的位置，不存在返回-1
![alt text](.assets_IMG/C++/image-111.png)

### 7.2 封装删除联系人函数
根据用户输入的联系人判断该通讯录中是否有此人
查找到进行删除，并提示删除成功
查不到提示查无此人
思路：
![alt text](.assets_IMG/C++/image-112.png)
![alt text](.assets_IMG/C++/image-113.png)

## 8 查找联系人
功能描述：按照姓名查看指定联系人信息
查找联系人实现步骤
+ 封装查找联系人函数
+ 测试查找指定联系人
思路：判断用户指定的联系人是否存在，如果存在显示信息，不存在则提示查无此人
![alt text](.assets_IMG/C++/image-114.png)

## 9 修改联系人
功能描述：按照姓名重新修改指定联系人
修改联系人实现步骤：
+ 封装修改联系人函数
+ 测试修改联系人功能
思路：查找用户输入的联系人，如果查找成功进行修改操作，查找失败提示查无此人
![alt text](.assets_IMG/C++/image-115.png)
![alt text](.assets_IMG/C++/image-116.png)

## 10 清空联系人
功能描述：清空通讯录里所有信息
实现步骤：
+ 封装清空联系人函数
+ 测试清空联系人
实习思路：将通讯录里所有联系人清除，只要将通讯录记录的联系人数量重置为0，做逻辑清空即可。
![alt text](.assets_IMG/C++/image-117.png)
![alt text](.assets_IMG/C++/image-118.png)


# C++核心编程
本阶段主要针对c++面向对象编程技术做详细讲解，探讨c++中的核心和精髓。
## 1 内存分区模型
c++程序在执行时，将内存大方向划分为4个区域
+ 代码区：存放函数体的二进制代码，由操作系统进行管理的
+ 全局区：存放全局变量和静态变量以及常量
+ 栈区：由编译器自动分配释放，存放函数的参数值、局部变量等
+ 堆区：由程序员分配和释放，若程序员不释放，程序结束时由操作系统回收

内存四区意义：
不同区域存放的数据，赋予不同的生命周期，给我们更大的灵活编程。
              
### 1.1 程序运行前
![alt text](.assets_IMG/C++/image-119.png)
![alt text](.assets_IMG/C++/image-120.png)
![alt text](.assets_IMG/C++/image-121.png)
总结：
+ c++中在程序运行前分为全局区和代码区
+ 代码区特点是共享和只读
+ 全局区中存放全局变量、静态变量、常量
+ 常量区中存放const修饰的全局变量和字符串常量

### 1.2 程序运行后
栈区：
由编译器自动分配释放，存放函数的参数值、局部变量等
注意事项：不要返回局部变量的地址，栈区开辟的数据由编译器自动释放
![alt text](.assets_IMG/C++/image-122.png)

堆区：
由程序员分配和释放，若程序员不释放，程序结束时由操作系统回收
在c++中主要利用new在堆区开辟内存
![alt text](.assets_IMG/C++/image-123.png)

### 1.3 new操作符
c++中主要利用new在堆区开辟内存数据
堆区开辟的数据由程序员手动开辟，手动释放，释放利用操作符delete
语法：new 数据类型
利用new创建的数据，会返回该数据对应的类型的指针
![alt text](.assets_IMG/C++/image-124.png)
![alt text](.assets_IMG/C++/image-125.png)

## 2 引用
### 2.1 引用的基本使用
作用：给变量起别名
语法：数据类型 &别名 = 原名
![alt text](.assets_IMG/C++/image-126.png)

### 2.2 引用的注意事项
+ 引用必须初始化
+ 引用在初始化后，不可以改变
![alt text](.assets_IMG/C++/image-127.png)

### 2.3 引用做函数参数
作用：函数传参时，可以利用引用的技术让形参修饰实参
优点：可以简化指针修改实参
![alt text](.assets_IMG/C++/image-128.png)
总结：通过引用参数产生的效果同地址传递是一样的。引用的语法更清楚简单

### 2.4 引用做函数返回值
作用：引用是可以作为函数的返回值存在的
注意：不要返回局部变量引用
用法：函数调用作为左值
![alt text](.assets_IMG/C++/image-129.png)

### 2.5 引用的本质
本质：引用的本质在c++内部实现是一个指针常量
![alt text](.assets_IMG/C++/image-130.png)

### 2.6 常量引用
作用：常量引用主要用来修饰形参，防止误操作
在函数形参列表中，可以加const修饰形参，防止形参改变实参
![alt text](.assets_IMG/C++/image-131.png)


## 3 函数提高
### 3.1 函数默认参数
在c++中，函数的形参列表中形参是可以有默认值的
语法：返回值类型 函数名 （参数名=默认值）{}
![alt text](.assets_IMG/C++/image-132.png)

### 3.2 函数占位参数
c++中函数的形参列表里可以有占位参数，用来做占位，调用函数时必须填补该位置
语法：返回值类型 函数名（数据类型）{ }
在现阶段函数的占位参数存在意义不大，但是后面的课程中会用到该技术
![alt text](.assets_IMG/C++/image-133.png)

### 3.3 函数重载
#### 3.3.1 函数重载概述
作用：函数名可以相同，提高复用性
函数重载满足条件
+ 同一个作用域下
+ 函数名称相同
+ 函数参数 类型不同 或者 个数不同 或者 顺序不同
注意：函数的返回值不可以作为函数重载的条件
![alt text](.assets_IMG/C++/image-134.png)

#### 3.3.2 函数重载注意事项
+ 引用作为重载条件
+ 函数重载碰到函数默认参数
![alt text](.assets_IMG/C++/image-135.png)


## 4 类和对象
c++面向对象的三大特性为：封装、继承、多态
c++认为万事万物都皆为对象，对象上有其属性和行为
![alt text](.assets_IMG/C++/image-136.png)

### 4.1 封装
#### 4.1.1 封装的意义
封装是c++面向对象三大特性之一
封装的意义：
+ 将属性和行为作为一个整体，表现生活中的事物
+ 将属性和行为加以权限控制

封装意义一：
在设计类的时候，属性和行为写在一起，表现事物
语法：class 类名{访问权限：属性/行为};
示例1：
![alt text](.assets_IMG/C++/image-137.png)
示例2：设计一个学生类，属性有姓名和学号，可以给姓名和学号赋值，可以显示学生的姓名和学号
![alt text](.assets_IMG/C++/image-138.png)

封装的意义二：
类在设计时，可以把属性和行为放在不同的权限下，加以控制
访问权限有三种：
1. public     公共权限
2. protected  保护权限
3. private    私有权限
![alt text](.assets_IMG/C++/image-139.png)

#### 4.1.2 struct和class的区别
在c++中struct和class的唯一区别是默认的访问权限不同
+ struct的默认权限为公有
+ class的默认权限为私有
![alt text](.assets_IMG/C++/image-140.png)

#### 4.1.3 成员属性设为私有
优点1：将所有成员属性设置为私有，可以自己控制读写权限
优点2：对于写权限，我们可以检测数据的有效性
![alt text](.assets_IMG/C++/image-141.png)
练习案例1：
![alt text](.assets_IMG/C++/image-142.png)
 ![alt text](.assets_IMG/C++/image-143.png)
 ![alt text](.assets_IMG/C++/image-144.png)
练习案例2：
![alt text](.assets_IMG/C++/image-145.png)
思路
![alt text](.assets_IMG/C++/image-146.png)
![alt text](.assets_IMG/C++/image-147.png)
![alt text](.assets_IMG/C++/image-148.png)
以及分文件的书写
![alt text](.assets_IMG/C++/image-149.png)
![alt text](.assets_IMG/C++/image-150.png)
![alt text](.assets_IMG/C++/image-151.png)
![alt text](.assets_IMG/C++/image-152.png)

### 4.2 对象的初始化和清理
+ 生活中我们买的电子产品都基本会有出厂设置，在某一天我们不用时候也会删除一些自己信息数据保证安全
+ c++中的面向对象来源于生活，每个对象也都会有初始设置以及对象销毁前的清理数据的设置

#### 4.2.1 构造函数和析构函数
![alt text](.assets_IMG/C++/image-153.png)
![alt text](.assets_IMG/C++/image-154.png)
![alt text](.assets_IMG/C++/image-155.png)

#### 4.2.2 构造函数的分类及调用
两种分类方式：
按参数分为：有参构造和无参构造
按类型分为：普通构造和拷贝构造  

三种调用方式：
括号法
显示法
隐式转换法
![alt text](.assets_IMG/C++/image-156.png)
![alt text](.assets_IMG/C++/image-157.png)

#### 4.2.3 拷贝构造函数调用时机
c++中拷贝函数调用时机通常有三种情况
+ 使用一个已经创建完毕的对象来初始化一个新的对象
+ 值传递的方式给函数参数传值
+ 以值方式返回局部对象
![alt text](.assets_IMG/C++/image-158.png)
![alt text](.assets_IMG/C++/image-159.png)

#### 4.2.4 构造函数调用规则
默认情况下，c++编译器至少给一个类添加3个函数
1. 默认构造函数（无参，函数体为空）
2. 默认析构函数（无参，函数体为空）
3. 默认拷贝构造函数，对属性进行值拷贝
构造函数调用规则如下：
+ 如果用户定义有参构造函数，c++不在提供默认无参构造，但是会提供默认拷贝构造
+ 如果用户定义拷贝构造函数，c++不会在提供其他构造函数
![alt text](.assets_IMG/C++/image-160.png)
![alt text](.assets_IMG/C++/image-161.png)

#### 4.2.5 深拷贝与浅拷贝
深拷贝是面试经典问题，也是常见的一个坑
浅拷贝：简单的赋值拷贝操作
深拷贝：在堆区重新申请空间，进行拷贝操作
![alt text](.assets_IMG/C++/image-162.png)
![alt text](.assets_IMG/C++/image-163.png)
总结：如果属性有在堆区开辟的，一定要自己提供拷贝构造函数，防止浅拷贝带来的问题

#### 4.2.6 初始化列表
作用：c++提供了初始化列表语法，用来初始化属性
语法：构造函数（）：属性1（值1），属性2（值2）...{}
![alt text](.assets_IMG/C++/image-164.png)

#### 4.2.7 类对象作为类成员
c++类中的成员可以是另一个类的对象，我们称该成员为对象成员
![alt text](.assets_IMG/C++/image-165.png)
![alt text](.assets_IMG/C++/image-166.png)
+ 当其他类的对象作为本类的成员，构造时候先构造类对象，在构造自身，构时与构造相反

#### 4.2.8 静态成员
静态成员就是在成员变量和成员函数前加上关键字static，称为静态成员
静态成员分为：
+ 静态成员变量
  - 所有对象共享同一份数据
  - 在编译阶段分配内存
  - 类内声明，类外初始化
![alt text](.assets_IMG/C++/image-167.png)
+ 静态成员函数
  - 所有成员共享一个函数
  - 静态成员函数只能访问静态成员变量
![alt text](.assets_IMG/C++/image-168.png)

### 4.3 c++对象模型和this指针
#### 4.3.1 成员变量和成员函数分开存储
在c++中，类内的成员变量和成员函数分开存储
只有非静态成员变量才属于类的对象上
![alt text](.assets_IMG/C++/image-169.png)

#### 4.3.2 this指针概念
![alt text](.assets_IMG/C++/image-170.png)
![alt text](.assets_IMG/C++/image-171.png)

#### 4.3.3 空指针访问成员函数
c++中空指针也是可以调用成员函数的，但是也要注意有没有用到this指针
如果用到this指针，需要加以判断保证代码的健壮性
![alt text](.assets_IMG/C++/image-172.png)

#### 4.3.4 const修饰成员函数
常函数：
+ 成员函数后加const后我们称为这个函数为常函数
+ 常函数内不可以修改成员属性
+ 成员属性声明时加关键字mutable后，在常函数中依然可以修改
常对象：
+ 声明对象前加const称该对象为常对象
+ 常对象只能调用常函数
![alt text](.assets_IMG/C++/image-173.png)

### 4.4 友元 friend
![alt text](.assets_IMG/C++/image-174.png)

#### 4.4.1 全局函数做友元
![alt text](.assets_IMG/C++/image-175.png)
#### 4.4.2 类做友元
![alt text](.assets_IMG/C++/image-176.png)
#### 4.4.3 成员函数做友元
![alt text](.assets_IMG/C++/image-177.png)

### 4.5 运算符重载
运算符重载概念：对已有的运算符重新进行定义，赋予其另一种功能，以适应不同的数据类型

#### 4.5.1 加号运算符重载
作用：实现两个自定义数据类型相加的运算
![alt text](.assets_IMG/C++/image-178.png)
![alt text](.assets_IMG/C++/image-179.png)
+ 总结1：对于内置的数据类型的表达式的运算符是不可能改变的
+ 总结2：不要滥用运算符重载

#### 4.5.2 左移运算符重载
作用：可以输出自定义数据类型
![alt text](.assets_IMG/C++/image-180.png)

#### 4.5.3 递增运算符重载
作用：通过重载递增运算符，实现自己的整形数据
![alt text](.assets_IMG/C++/image-181.png)
![alt text](.assets_IMG/C++/image-182.png)
+ 总结：前置递增返回引用，后置递增返回值

#### 4.5.4 赋值运算符重载
c++中编译器至少给一个类添加4个函数
1. 默认构造函数（无参，函数体为空）
2. 默认析构函数（无参，函数体为空）
3. 默认拷贝构造函数，对属性进行值拷贝
4. 赋值运算符operator=，对属性进行值拷贝
如果类中有属性指向堆区，做赋值操作时也会出现深浅拷贝问题
![alt text](.assets_IMG/C++/image-183.png)

#### 4.5.5 关系运算符重载
作用：重载关系运算符，可以让两个自定义类型对象进行对比操作
![alt text](.assets_IMG/C++/image-184.png)

#### 4.5.6 函数调用运算符重载
+ 函数调用运算符（）也可以重载
+ 由于重载后使用的方式非常像函数的调用，因此称为仿函数
+ 仿函数没有固定的写法，非常灵活
![alt text](.assets_IMG/C++/image-185.png)

### 4.6 继承
继承是面向对象三大特性之一
![alt text](.assets_IMG/C++/image-186.png)

#### 4.6.1 继承的基本语法
普通实现页面
![alt text](.assets_IMG/C++/image-187.png)
![alt text](.assets_IMG/C++/image-188.png)
![alt text](.assets_IMG/C++/image-189.png)
继承实现页面
![alt text](.assets_IMG/C++/image-190.png)
![alt text](.assets_IMG/C++/image-191.png)
继承好处：减少重复代码
继承语法：class 子类：继承方式 父类
子类 也称为 派生类
父类 也称为 基类

派生类中的成员，包含两大部分：
一类是基类继承过来的，一类是自己增加的成员
从基类继承过来的表现其共性，而新增的成员表现其个性

#### 4.6.2 继承方式
继承语法：class 子类：继承方式 父类
继承方式一共三种：
+ 公共继承
+ 保护继承
+ 私有继承
![alt text](.assets_IMG/C++/image-192.png)
![alt text](.assets_IMG/C++/image-193.png)
![alt text](.assets_IMG/C++/image-194.png)

#### 4.6.3 继承中的对象类型
问题：从父类继承过来的成员，哪些属于子类对象中？
利用开发人员命令提示符：
![alt text](.assets_IMG/C++/image-196.png)
![alt text](.assets_IMG/C++/image-195.png)
利用代码：
![alt text](.assets_IMG/C++/image-197.png)

#### 4.6.4 继承中构造和析构顺序
子类继承父类后，当创建子类对象，也会调用父类的构造函数
问题：继承中构造和析构顺序？
![alt text](.assets_IMG/C++/image-198.png)
总结：继承中先调用父类的构造函数，在调用子类的构造函数，析构顺序与构造相反

#### 4.6.5 继承同名成员处理方式
问题：当子类与父类出现同名的成员，如何通过子类对象，访问到子类或父类中同名的数据呢？
+ 访问子类同名成员 直接访问即可
+ 访问父类同名成员 需要加作用域
![alt text](.assets_IMG/C++/image-199.png)
总结：
+ 子类对象可以直接访问子类中同名成员
+ 子类对象加作用域可以访问到父类的同名成员
+ 当子类与父类拥有同名的成员函数，子类会隐藏父类中的同名函数，加作用域可以访问父类的同名函数

#### 4.6.6 继承同名静态成员处理方式
问题：继承中同名的静态成员在子类对象上如何访问？
静态和非静态成员出现同名，处理方式一致
+ 访问子类同名成员 直接访问即可
+ 访问父类同名成员 需要加作用域
![alt text](.assets_IMG/C++/image-200.png)

#### 4.6.7 多继承语法
c++允许一个类继承多个类
语法：class 子类 ： 继承方式 父类1，继承方式 父类2...
多继承可能会引发父类中有同名成员的出现，需要加作用域区分
+ c++实际开发中不建议用多继承
![alt text](.assets_IMG/C++/image-201.png)

#### 4.6.8 菱形继承
菱形继承的概念：
两个派生类继承同一个基类
又有某个类同时继承两个派生类
这种被称为菱形继承，或者钻石继承
![alt text](.assets_IMG/C++/image-202.png)
虚继承内部剖析
![alt text](.assets_IMG/C++/image-203.png)
![alt text](.assets_IMG/C++/image-204.png)

### 4.7 多态
#### 4.7.1 多态的基本概念
多态是c++面向对象三大特性之一
多态分为两类
+ 静态多态：函数重载和运算符重载属于静态多态，复用函数名
+ 动态多态：派生类和虚函数实现运行时多态
静态多态和动态多态的区别：
+ 静态多态的地址早绑定 - 编译阶段确定函数地址
+ 动态多态的地址晚绑定 - 运行阶段确定函数地址
![alt text](.assets_IMG/C++/image-205.png)
多态的原理剖析
![alt text](.assets_IMG/C++/image-206.png)

#### 4.7.2 多态案例 - 计算器类
案例描述：分别利用普通写法和多态技术，设计实现两个操作数进行运算的计算器类
多态的优点：
+ 代码组织结构清晰
+ 可读性强
+ 利于前期和后期的扩展以及维护
![alt text](.assets_IMG/C++/image-207.png)
![alt text](.assets_IMG/C++/image-208.png)
![alt text](.assets_IMG/C++/image-209.png)
总结：c++中提倡利用多态设计程序架构，因为多态优点很多

#### 4.7.3 纯虚函数和抽象类
在多态中，通常父类中虚函数的实现是毫无意义的，主要是调用子类重写的内容
因此可以将虚函数改为纯虚函数
纯虚函数语法： virtual 返回值类型 函数名 （参数列表）= 0 ；
当类中有了纯虚函数，这个类也称为抽象类
抽象类的特点：
+ 无法实例化对象
+ 子类必须重写抽象类中的纯虚函数，否则也属于抽象类
![alt text](.assets_IMG/C++/image-210.png)

#### 4.7.4 多态案例二 - 制作饮品
案例描述：
制作饮品的大致流程为：煮水-冲泡-导入杯中-加入辅料
利用多态技术实现本案例，提供抽象制作饮品基类，提供子类制作咖啡和茶叶
![alt text](.assets_IMG/C++/image-211.png)
![alt text](.assets_IMG/C++/image-212.png)

#### 4.7.5 虚析构和纯虚析构
多态使用时，如果子类中有属性开辟到堆区，那么父类指针在释放时无法调用到子类的析构代码
解决方式：将父类中的析构函数改为虚析构或者纯虚析构
虚析构和纯虚析构共性：
+ 可以解决父类指针释放子类对象
+ 都需要有具体的函数实现
虚析构和纯虚析构的区别：
+ 如果是纯虚析构，该类属于抽象类，无法实例化对象
虚析构语法：
virtual~类名（）{}
纯虚析构语法：
virtual~类名（）=0；
类名：：~类名（）{}
![alt text](.assets_IMG/C++/image-213.png)
![alt text](.assets_IMG/C++/image-214.png)
总结：
1. 虚析构或纯虚析构就是用来解决通过父类指针释放子类对象
2. 如果子类中没有堆区数据，可以不写为虚析构或纯虚析构
3. 拥有纯虚析构函数的类属于抽象类

#### 4.7.6 多态案例三 - 电脑组装
案例描述：
![alt text](.assets_IMG/C++/image-215.png)
案例分析
![alt text](.assets_IMG/C++/image-216.png)
![alt text](.assets_IMG/C++/image-217.png)
![alt text](.assets_IMG/C++/image-218.png)
![alt text](.assets_IMG/C++/image-219.png)
![alt text](.assets_IMG/C++/image-220.png)
![alt text](.assets_IMG/C++/image-221.png)
![alt text](.assets_IMG/C++/image-222.png)

## 5 文件操作
程序运行时产生的数据都属于临时数据，程序一旦运行结束都会被释放
通过文件可以将数据持久化
c++中对文件操作需要包含头文件<fstream>
文件类型分为两种：
1. 文本文件：文件以文本的ASCII码形式存储在计算机中
2. 二进制文件：文件以文本的二进制形式存储在计算机中，用户一般不能直接读懂
操作文件的三大类：
1. ofstream：写操作
2. ifstream：读操作
3. fstream：读写操作

### 5.1 文本文件
#### 5.1.1 写文件
![alt text](.assets_IMG/C++/image-223.png)
![alt text](.assets_IMG/C++/image-224.png)
注意：文件打开方式可以配合使用，利用|操作符
例如：用二进制方式写文件 ios::binary | ios::out
![alt text](.assets_IMG/C++/image-225.png)
总结：
+ 文件操作必须包含头文件fstream
+ 读文件可以利用ofstream，或者fstream类
+ 打开文件时候需要指定操作文件的路径和打开方式
+ 利用<<可以向文件里写数据
+ 操作完毕，要关闭文件

#### 5.1.2 读文件
![alt text](.assets_IMG/C++/image-226.png)
![alt text](.assets_IMG/C++/image-227.png)
![alt text](.assets_IMG/C++/image-228.png)
![alt text](.assets_IMG/C++/image-229.png)
总结：
+ 读文件可以利用ifstream，或者fstream类
+ 利用is_open函数可以判断文件是否打开成功
+ close关闭文件

### 5.2 二进制文件
以二进制方式对文件进行读写操作
打开方式要指定为ios::binary

#### 5.2.1 写文件
二进制方式写文件主要利用流对象调用成员函数write
函数原型：ostream& write（const char * buffer，int len）；
参数解释：字符指针buffer指向内存中一段存储空间，len是读写的字节数
![alt text](.assets_IMG/C++/image-230.png)
总结：
+ 文件输出流对象可以通过write函数，以二进制方式写数据

#### 5.2.2 读文件
二进制方式读文件主要利用流对象调用成员函数read
函数原型：istream& read （char * buffer，int len）；
参数解释：字符指针buffer指向内存中一段存储空间，len是读写的字节数
![alt text](.assets_IMG/C++/image-231.png)
+ 文件输入流对象可以通过read函数，以二进制方式读数据


# 职工管理系统
## 1 管理系统需求
![alt text](.assets_IMG/C++/image-232.png)
![alt text](.assets_IMG/C++/image-233.png)
+ 编程见vs


# C++提高编程
## 1 模版
### 1.1 模版的概念
模版就是建立通用的模具，大大提高复用性
模板的特点：
+ 模板不可以直接使用，它只是一个框架
+ 模板的通用不是万能的

### 1.2 函数模板
+ c++另一种编程思想称为泛型编程，主要利用的技术就是模板
+ c++提供两种模板机制函数模板和类模板

#### 1.2.1 函数模板语法
函数模板的作用：建立一个通用函数，其函数返回值类型和形参类型可以不具体指定，用一个虚拟的类型来代表。
语法：![alt text](.assets_IMG/C++/image-234.png)
解释：
temple---声明创建模板
typename---表面其后面的符号是一种数据类型，可以用class代替
T---通用的数据类型，名称可以替换，通常为大写字母
![alt text](.assets_IMG/C++/image-235.png)
![alt text](.assets_IMG/C++/image-236.png)
总结：
+ 函数模板利用关键字template
+ 使用函数模板有两种方式：自动类型推导、显示指定类型
+ 模板的目的是为了提高复用性，将类型参数化

#### 1.2.2 函数模板注意事项
注意事项：
+ 自动类型推导，必须推导出一致的数据类型T，才可以使用
+ 模板必须要确定出T的数据类型，才可以使用
![alt text](.assets_IMG/C++/image-237.png)

#### 1.2.3 函数模板案例
案例描述：
+ 利用函数模板封装一个排序函数，可以对不同数据类型数组进行排序
+ 排序规则从大到小，排序算法为选择排序
+ 分别利用char数组和int数组进行测试
![alt text](.assets_IMG/C++/image-238.png)
![alt text](.assets_IMG/C++/image-239.png)

#### 1.2.4 普通函数与函数模板的区别
普通函数与函数模板的区别：
+ 普通函数调用时可以发生自动类型转换（隐式类型转换）
+ 函数模板调用时，如果利用自动类型推导，不会发生隐式类型转换
+ 如果利用显示指定类型的方式，可以发生隐式类型转换
![alt text](.assets_IMG/C++/image-240.png)
总结：建议使用显示指定类型的方式，调用函数模板，因为可以自己确定通用类型T

#### 1.2.5 普通函数和函数模板的调用规则
调用规则如下：
![alt text](.assets_IMG/C++/image-241.png)
![alt text](.assets_IMG/C++/image-242.png)
总结：既然提供函数模板，最好就不要提供普通函数，容易出现二义性

#### 1.2.6 模板的局限性
模板的通用性并不是万能的
![alt text](.assets_IMG/C++/image-243.png)
![alt text](.assets_IMG/C++/image-244.png)
因此c++为了解决这种问题，提供模板的重载，可以为这些特定的类型提供具体化的模板
![alt text](.assets_IMG/C++/image-245.png)
![alt text](.assets_IMG/C++/image-246.png)
总结：
+  利用具体化的模板，可以解决自定义类型的通用化
+  学习模板并不是为了写模板，而是在STL能够运用系统提供的模板

### 1.3 类模板
#### 1.3.1 类模板语法
类模板的作用：
+ 建立一个通用类，类中的成员数据类型可以不具体制定，用一个虚拟的类型来代表。

语法：
template < typename T>
类

解释：
temple---声明创建模板
typename---表面其后面的符号是一种数据类型，可以用class代替
T---通用的数据类型，名称可以替换，通常为大写字母
![alt text](.assets_IMG/C++/image-247.png)
总结：类模板和函数模板语法相似，在声明模板template后面加类，此类称为类模板

#### 1.3.2 类模板和函数模板的区别
类模板和函数模板的区别主要有两点：
1. 类模板没有自动类型推导的使用方式
2. 类模板在模板参数列表中可以有默认参数
![alt text](.assets_IMG/C++/image-248.png)
总结：
+ 类模板只能使用显示指定类型方式
+ 类模板在模板参数列表中可以有默认参数

#### 1.3.3 类模板中成员函数创建时机
类模板中成员函数和普通类中成员函数创建时间是有区别的：
+ 普通类中成员函数一开始就可以创建
+ 类模板中成员函数在调用时才创建
![alt text](.assets_IMG/C++/image-249.png)
总结：类模版中的成员函数并不是一开始就创建的，而是在调用时才创建

#### 1.3.4 类模板对象做函数参数
学习目标：
+ 类模板实例化出的对象，向函数传参的方式
一共有三种传入方式：
1. 指定传入的类型---直接显示对象的数据类型---最为广泛的使用
2. 参数模板化---将对象中的参数变为模板进行传递
3. 整个类模板化---将这个对象类型模板化进行传递
![alt text](.assets_IMG/C++/image-250.png)
![alt text](.assets_IMG/C++/image-251.png)
![alt text](.assets_IMG/C++/image-252.png)

#### 1.3.5 类模板与继承
当类模板碰到继承时，需要注意以下几点：
+ 当子类继承的父类是一个类模板时，子类在声明的时候，要指定出父类中T的类型
+ 如果不指定，编译器无法给子类分配内存
+ 如果想灵活指定出父类中T的类型，子类也需变为类模板
![alt text](.assets_IMG/C++/image-253.png)

#### 1.3.6 类模板成员函数类外实现
学习目标：能够掌握类模板中的成员函数类外实现
![alt text](.assets_IMG/C++/image-254.png)

#### 1.3.7 类模板分文件编写
学习目标：掌握类模板成员函数分文件编写产生的问题以及解决方式
问题：类模板中成员函数创建时机是在调用阶段，导致分文件编写时链接不到
解决：
+ 解决方式1：直接包含.cpp源文件
![alt text](.assets_IMG/C++/image-255.png)
![alt text](.assets_IMG/C++/image-256.png)
![alt text](.assets_IMG/C++/image-257.png)
+ 解决方式2：将声明和实现写到同一个文件中，并更改后缀名为.hpp,   hpp是约定的名称，并不是强制
![alt text](.assets_IMG/C++/image-258.png)
![alt text](.assets_IMG/C++/image-259.png)
总结：主流的解决方式是第二种，将类模板成员函数写到一起，并将后缀名改为.hpp

#### 1.3.8 类模板与友元
学习目标：掌握类模板配合友元函数的类内和类外实现
全局函数类内实现---直接在类内声明友元即可
全局函数类外实现---需要提前让编译器知道全局函数的存在
![alt text](.assets_IMG/C++/image-260.png)
![alt text](.assets_IMG/C++/image-261.png)
![alt text](.assets_IMG/C++/image-262.png)
![alt text](.assets_IMG/C++/image-263.png)
建议：全局函数类内实现，用法简单，编译器可直接识别

#### 1.3.9 类模板案例
![alt text](.assets_IMG/C++/image-264.png)
![alt text](.assets_IMG/C++/image-265.png)
代码：
![alt text](.assets_IMG/C++/image-266.png)
![alt text](.assets_IMG/C++/image-267.png)
![alt text](.assets_IMG/C++/image-268.png)
![alt text](.assets_IMG/C++/image-269.png)
![alt text](.assets_IMG/C++/image-270.png)
![alt text](.assets_IMG/C++/image-271.png)
![alt text](.assets_IMG/C++/image-272.png)
![alt text](.assets_IMG/C++/image-273.png)
![alt text](.assets_IMG/C++/image-274.png)


## 2 STL初识
### 2.1 STL的诞生
+ 长久以来，软件界一直希望建立一种可重复利用的东西
+ c++面向对象和泛型编程思想，目标就是复用性的提升
面向对象三大特性：封装 继承 多态
+ 大多情况下，数据结构和算法都未能有一套标准，导致被迫从事大量重复工作
+ 为了建立数据结构和算法的一套标准，诞生了STL

### 2.2 STL基本概念
+ STL（Standard Template Library,标准模板库）
+ STL从广义上分为：容器（container）算法（algorithm）迭代器（iterator）
+ 容器和算法之间通过迭代器进行无缝连接
+ STL几乎所有代码都采用了模版类或模板函数

### 2.3 STL六大组件
STL六大组件：容器 算法 迭代器 仿函数 适配器（配接器） 空间配置器
作用：前四个比较重要
![alt text](.assets_IMG/C++/image-275.png)

### 2.4 STL中 容器、算法、迭代器
![alt text](.assets_IMG/C++/image-276.png)
![alt text](.assets_IMG/C++/image-277.png)
算法只有通过迭代器才能访问容器里的数
![alt text](.assets_IMG/C++/image-278.png)
![alt text](.assets_IMG/C++/image-279.png)
常用的容器中迭代器种类为双向迭代器，和随机访问迭代器

### 2.5 容器算法迭代器初识
了解STL中容器 算法 迭代器概念后，我们利用代码感受STL的魅力
STL中最常用的容器为Vector，可以理解为数组，下面我们将学习如何向这个容器中插入数据、并遍历这个容器

#### 2.5.1 vector存放内置数据类型
![alt text](.assets_IMG/C++/image-280.png)
![alt text](.assets_IMG/C++/image-281.png)

#### 2.5.2 Vector存放自定义数据类型
学习目标：Vector中存放自定义数据类型，并打印输出
![alt text](.assets_IMG/C++/image-282.png)
![alt text](.assets_IMG/C++/image-283.png)

#### 2.5.3 Vector容器嵌套容器
学习目标：容器中嵌套容器，我们将所有数据进行遍历输出
![alt text](.assets_IMG/C++/image-284.png)

#### 3.1.1 string基本概念
本质：string是c++风格的字符串，而string本质上是一个类
![alt text](.assets_IMG/C++/image-285.png)

#### 3.1.2 string的构造函数
![alt text](.assets_IMG/C++/image-286.png)
![alt text](.assets_IMG/C++/image-287.png)
总结：string的多种构造方式没有可比性，灵活使用即可

#### 3.1.3 string赋值操作
功能描述：给string字符串赋值
赋值的函数原型：
![alt text](.assets_IMG/C++/image-288.png)
![alt text](.assets_IMG/C++/image-289.png)
总结：string赋值方式很多，operator=这种方式是比较实用的

#### 3.1.4 string字符串拼接
功能描述：实现在字符串末尾拼接字符串
函数原型：
![alt text](.assets_IMG/C++/image-290.png)
![alt text](.assets_IMG/C++/image-291.png)
总结：字符串拼接的重载版本很多，初学阶段记住几种即可

#### 3.1.5 string查找和替换
功能描述：
+ 查找：查找指定字符串是否存在
+ 替换：在指定的位置替换字符串
函数原型：
![alt text](.assets_IMG/C++/image-292.png)
![alt text](.assets_IMG/C++/image-293.png)
![alt text](.assets_IMG/C++/image-294.png)

#### 3.1.6 string字符串比较
功能描述：字符串之间的比较
比较方式：字符串比较是按字符的ASCII码进行对比
+ ＝  返回 0
+ ＞  返回 1
+ ＜  返回 -1
函数原型：
![alt text](.assets_IMG/C++/image-295.png)
![alt text](.assets_IMG/C++/image-296.png)
总结：字符串比较注意用于比较两个字符串是否相等，判断大小意义并不大

#### 3.1.7 string字符存取
string中单个字符存取方式有两种
![alt text](.assets_IMG/C++/image-297.png)
![alt text](.assets_IMG/C++/image-298.png)

#### 3.1.8 string插入和删除
功能描述：对string字符串进行插入和删除字符操作
函数原型：
![alt text](.assets_IMG/C++/image-299.png)
![alt text](.assets_IMG/C++/image-300.png)
插入删除：都是从第几个位置开始插入和删除几个字符
注意： 插入和删除的起始下标都是从0开始

#### 3.1.9 string子串
功能描述：从字符串中获取想要的子串
函数原型：
![alt text](.assets_IMG/C++/image-301.png)
![alt text](.assets_IMG/C++/image-302.png)
总结：灵活的运用求子串功能，可以在实际开发中获取有效的信息

### 3.2 vector容器
#### 3.2.1 vector基本概念
功能：
+ vector数据结构和数组非常相似，也称为单端数组
vector与普通数组的区别：
+ 不同之处在于数组是静态空间，而vector可以动态拓展
动态拓展：
+ 并不是在原有空间之后续接新空间，而是找更大的内存空间，然后将原数据拷贝新空间，释放原空间
![alt text](.assets_IMG/C++/image-303.png)
+ Vector容器的迭代器是支持随机访问的迭代器

#### 3.2.2 vector构造函数
功能描述：创建Vector容器
函数原型：
![alt text](.assets_IMG/C++/image-304.png)
![alt text](.assets_IMG/C++/image-305.png)
总结：vector多种构造方式没有可比性，灵活使用即可

#### 3.2.3 vector赋值操作
功能描述：给vector容器进行赋值
函数原型：
![alt text](.assets_IMG/C++/image-306.png)
![alt text](.assets_IMG/C++/image-307.png)
总结：vector赋值方式比较简单，使用operator=，或者assign都可以

#### 3.2.4 vector容量和大小
功能描述：对vector容器的容量和大小操作
函数原型：
![alt text](.assets_IMG/C++/image-308.png)
![alt text](.assets_IMG/C++/image-309.png)
总结： 
+ 判断是否为空---empty
+ 返回元素个数---size
+ 返回容器容量---capacity
+ 重新指定大小---resize

#### 3.2.5 vector插入和删除
功能描述：对vector容器进行插入、删除操作
函数原型：
![alt text](.assets_IMG/C++/image-310.png)
![alt text](.assets_IMG/C++/image-311.png)
总结：
+ 尾插---push_back
+ 尾删---pop_back
+ 插入---insert（位置迭代器）
+ 删除---erase（位置迭代器）
+ 清空---clear

#### 3.2.6 vector数据存取
功能描述：对vector中的数据的存取操作
函数原型：
![alt text](.assets_IMG/C++/image-312.png)
![alt text](.assets_IMG/C++/image-313.png)
总结：
+ 除了用迭代器获取vector容器中元素，[]和at也可以
+ front返回容器中第一个元素
+ back返回容器最后一个元素

#### 3.2.7 vector互换容器
功能描述：实现两个容器元素进行互换
函数原型：
+ swap(vec);  //将vec与本身的元素互换
![alt text](.assets_IMG/C++/image-314.png)
![alt text](.assets_IMG/C++/image-315.png)
总结：swap可以使两个容器互换，可以达到实用的收缩内存效果

#### 3.2.8 vector预留空间
功能描述：减少vector在动态拓展容量时的扩展次数
函数原型：
![alt text](.assets_IMG/C++/image-316.png)
![alt text](.assets_IMG/C++/image-317.png)

### 3.3 deque容器
#### 3.3.1 deque容器的基本概念
功能：双端数组，可以对头端进行插入删除操作
deque与vector区别：
+ vector对于头部的插入删除效率低，数据量越大，效率越低
+ deque相对而言，对头部的插入删除速度回比vector快
+ vector访问元素时的速度会比deque快，这和两者内部实现有关
![alt text](.assets_IMG/C++/image-318.png)
![alt text](.assets_IMG/C++/image-319.png)
+ deque的迭代器也支持随机访问的

#### 3.3.2 deque构造函数
功能描述：deque容器构造
函数原型：
![alt text](.assets_IMG/C++/image-320.png)
![alt text](.assets_IMG/C++/image-321.png)
总结：deque与vector构造方式基本一致，灵活使用即可

#### 3.3.3 deque赋值操作
功能描述：给deque容器进行赋值
函数原型：
![alt text](.assets_IMG/C++/image-322.png)
![alt text](.assets_IMG/C++/image-323.png)
![alt text](.assets_IMG/C++/image-324.png)
总结：deque与vector赋值操作相同，需熟练掌握

#### 3.3.4 deque大小操作
功能描述：对deque容器的大小进行操作
函数原型：
![alt text](.assets_IMG/C++/image-325.png)
![alt text](.assets_IMG/C++/image-326.png)
![alt text](.assets_IMG/C++/image-327.png)
总结：
+ deque没有容量的概念
+ 判断是否为空---empty
+ 返回元素个数---size
+ 重新指定个数---resize

#### 3.3.5 deque插入和删除
功能描述：向deque容器中插入和删除数据
函数原型：
![alt text](.assets_IMG/C++/image-328.png)
![alt text](.assets_IMG/C++/image-329.png)
![alt text](.assets_IMG/C++/image-330.png)
![alt text](.assets_IMG/C++/image-331.png)
总结：
+ 插入和删除提供的位置是迭代器
+ 尾插---push_back
+ 尾删---pop_back
+ 头插---push_front
+ 头删---pop_front

#### 3.3.6 数据存取
功能描述：对deque中的数据的存取操作
函数原型：
![alt text](.assets_IMG/C++/image-332.png)
![alt text](.assets_IMG/C++/image-333.png)
总结：
+ 除了用迭代器获取deque容器中的元素，[]和at也可以
+ front返回容器第一个元素
+ back返回容器最后一个元素

#### 3.3.7 deque排序
功能描述：利用算法实现对deque容器进行排序
算法：
![alt text](.assets_IMG/C++/image-334.png)
![alt text](.assets_IMG/C++/image-335.png)
![alt text](.assets_IMG/C++/image-336.png)

### 3.4 案例-评委打分
#### 3.4.1 案例描述
有5名选手ABCDE，10个评委分别对每一个选手打分，去除最高分，去除评委中最低分，取平均分
#### 3.4.2 实现步骤
![alt text](.assets_IMG/C++/image-337.png)
![alt text](.assets_IMG/C++/image-338.png)
![alt text](.assets_IMG/C++/image-339.png)
![alt text](.assets_IMG/C++/image-340.png)


### 3.5 stack容器
#### 3.5.1 stack基本概念
概念：stack是一种先进后出的数据结构，它只有一个出口
![alt text](.assets_IMG/C++/image-341.png)
栈可以判断是否为空---empty
栈可以返回元素个数---size
栈中进入数据称为---入栈（push）
栈中弹出数据称为---出栈（pop）

#### 3.5.2 stack常用接口
功能描述：栈容器常用的对外接口
![alt text](.assets_IMG/C++/image-342.png)
![alt text](.assets_IMG/C++/image-343.png)

### 3.6 queue容器
#### 3.6.1 queue基本概念
概念：queue是一种先进先出的数据结构，它有两个出口
![alt text](.assets_IMG/C++/image-344.png)
队列容器允许从一端新增元素，从另一端移除容器
队列中只有队头和队尾才可以被外界使用，因此队列不允许有遍历行为
队列中进数据称为---入队（push）
队列中出数据称为---出队（pop）

#### 3.6.2 queue常用接口
功能描述：栈容器常用的对外接口
![alt text](.assets_IMG/C++/image-345.png)
![alt text](.assets_IMG/C++/image-346.png)
![alt text](.assets_IMG/C++/image-347.png)
![alt text](.assets_IMG/C++/image-348.png)
![alt text](.assets_IMG/C++/image-349.png)

### 3.7 list容器
#### 3.7.1 list基本概念
功能：将数据进行链式存储
链表（list）是一种物理存储单元上非连续的存储结构，数据元素的逻辑顺序是通过链表中的指针链接实现的
链表的组成：链表由一系列结点组成
结点的组成：一个是存储数据元素的数据域，另一个是存储下一个结点地址的指针域
![alt text](.assets_IMG/C++/image-350.png)
STL中的链表是一个双向循环链表
![alt text](.assets_IMG/C++/image-351.png)
由于链表的存储方式并不是连续的内存空间，因此链表list中的迭代器只支持前移和后移，属于双向迭代器
list的优点：
+ 采用动态存储分配，不会造成内存浪费和溢出
+ 链表执行插入和删除操作便利，修改指针即可，不需要大量移动元素
list的缺点：
+ 链表灵活，但是空间（指针域）和时间（遍历）额外耗费较大
list有一个重要性质，插入和删除操作都不会造成原有的迭代器失效，这在Vector是不成立的
总结：
+ STL中list和vector是两个最常被使用的容器，各有优缺点

#### 3.7.2 list构造函数
功能描述：创建list容器
函数原型：
![alt text](.assets_IMG/C++/image-352.png)
![alt text](.assets_IMG/C++/image-353.png)
![alt text](.assets_IMG/C++/image-354.png)
总结：list构造方式同其他几个STL常用容器，熟练掌握即可

#### 3.7.3 list赋值和交换
功能描述：给list容器进行赋值，以及交换list容器
函数原型：
![alt text](.assets_IMG/C++/image-355.png)
![alt text](.assets_IMG/C++/image-356.png)
![alt text](.assets_IMG/C++/image-357.png)
![alt text](.assets_IMG/C++/image-358.png)

#### 3.7.4 list大小操作
功能描述：对list容器的大小进行操作
函数原型：
![alt text](.assets_IMG/C++/image-359.png)
![alt text](.assets_IMG/C++/image-360.png)
![alt text](.assets_IMG/C++/image-361.png)
总结：
+ 判断是否为空---empty
+ 返回元素个数---size
+ 重新指定个数---resize

#### 3.7.5 list插入和删除
功能描述：对list容器进行数据的插入和删除
函数原型：
![alt text](.assets_IMG/C++/image-362.png)
![alt text](.assets_IMG/C++/image-363.png)
![alt text](.assets_IMG/C++/image-364.png)
![alt text](.assets_IMG/C++/image-365.png)
总结：
+ 尾插---push_back
+ 尾删---pop_back
+ 头插---push_front
+ 头删---pop_front
+ 插入---insert
+ 删除---erase
+ 移除---remove
+ 清空---clear

#### 3.7.6 list数据存取
功能描述：对list容器中数据进行存取
函数原型：
![alt text](.assets_IMG/C++/image-366.png)
![alt text](.assets_IMG/C++/image-367.png)
总结：
+ list容器中不可以通过[]和at方式访问数据
+ 返回第一个元素---front
+ 返回最后一个元素---back

#### 3.7.7 list反转和排序
功能描述：将容器中的元素反转，以及将容器中的数据进行排序
函数原型：
![alt text](.assets_IMG/C++/image-368.png)
![alt text](.assets_IMG/C++/image-369.png)
![alt text](.assets_IMG/C++/image-370.png)
总结：
+ 反转---reverse
+ 排序---sort（成员函数）

#### 3.7.8 排序案例
案例描述：将Person自定义数据类型进行排序，Person中属性有姓名、年龄、身高
排序规则：按照年龄进行升序，如果年龄相同按照身高进行降序
![alt text](.assets_IMG/C++/image-371.png)
![alt text](.assets_IMG/C++/image-372.png)
总结：
+ 对于自定义数据类型，必须要指定排序规则，否则编译器不知道如何进行排序
+ 高级排序只是在排序规则上进行一次逻辑规则制定，并不复杂

### 3.8 set/multiset容器
#### 3.8.1 set基本概念
简介：所有元素都会在插入时自动被排序
本质：set/multiset属于关联式容器，底层结构是用二叉树实现
set和multiset区别：
+ set不允许容器中有重复的元素
+ multiset允许容器中有重复的元素

#### 3.8.2 set构造和赋值
功能描述：创建set容器以及赋值
![alt text](.assets_IMG/C++/image-373.png)
![alt text](.assets_IMG/C++/image-374.png)
总结：
+ 所有元素都会在插入时自动被排序
+ set不允许容器中有重复的元素

#### 3.8.3 set大小和交换
功能描述：统计set容器大小以及交换set容器
函数原型：
![alt text](.assets_IMG/C++/image-375.png)
![alt text](.assets_IMG/C++/image-376.png)
![alt text](.assets_IMG/C++/image-377.png)
总结：
+ 统计大小---size
+ 判断是否为空---empty
+ 交换容器---swap

#### 3.8.4 set插入和删除
功能描述：set容器进行插入数据和删除数据
函数原型：
![alt text](.assets_IMG/C++/image-378.png)
![alt text](.assets_IMG/C++/image-379.png)
总结：
+ 插入---insert
+ 删除---erase
+ 清空---clear

#### 3.8.5 set查找和统计
功能描述：对set容器进行查找数据以及统计数据
![alt text](.assets_IMG/C++/image-380.png)
![alt text](.assets_IMG/C++/image-381.png)
总结：
+ 查找---find（返回的是迭代器）
+ 统计---count（对于set，结果为0或者1）

#### 3.8.6 set和multiset区别
学习目标：掌握set和multiset区别
区别：
+ set不可以插入重复数值，multiset可以
+ set插入数据的同时会返回插入结果，表示插入是否成功
+ multiset不会检测数据，因此可以插入重复数据
![alt text](.assets_IMG/C++/image-382.png)
总结：
+ 如果不允许插入重复数据利用set
+ 如果需要插入重复数据利用multiset

#### 3.8.7 pair对组创建
功能描述：
+ 成功出现的数据，利用对组可以返回两个数据
两种创建方式：
![alt text](.assets_IMG/C++/image-383.png)
![alt text](.assets_IMG/C++/image-384.png)
总结：两种方式都可以，记住一种即可

#### 3.8.8 set容器排序
学习目标：set容器默认排序规则为从小到大，掌握如何改变排序规则
主要技术点：利用仿函数，可以改变排序规则
示例一：set存放内置数据类型
![alt text](.assets_IMG/C++/image-385.png)
总结：利用仿函数指定set容器的排序规则
示例二：set存放自定义数据类型
![alt text](.assets_IMG/C++/image-386.png)
总结：对于自定义数据类型，set必须指定排序规则才可以插入数据

### 3.9 map/multimap容器
#### 3.9.1 map基本概念
简介：
+ map中所有元素都是pair
+ pair中第一个元素为key（键值），起到索引作用，第二个元素为value（实值）
+ 所有元素都会根据元素的键值自动排序
本质：
+ map/multimap属于关联式容器，底层结构是用二叉树实现
优点：
+ 可以根据key值快速找到value值
map/multimap区别：
+ map不允许容器中有重复key值元素
+ multimap允许容器中有重复key值元素

#### 3.9.2 map构造和赋值
功能描述：对map容器进行构造和赋值操作
函数原型：
![alt text](.assets_IMG/C++/image-387.png)
![alt text](.assets_IMG/C++/image-388.png)
总结：map中所有元素都是成对出现，插入数据时候要使用对组

#### 3.9.3 map大小和交换
功能描述：统计map容器大小以及交换map容器
函数原型：
![alt text](.assets_IMG/C++/image-389.png)
![alt text](.assets_IMG/C++/image-390.png)
![alt text](.assets_IMG/C++/image-391.png)
![alt text](.assets_IMG/C++/image-392.png)
总结：
+ 统计大小---size
+ 判断是否为空---empty
+ 交换容器---swap

#### 3.9.4 map插入和删除
功能描述：map容器进行插入数据和删除数据
函数原型：
![alt text](.assets_IMG/C++/image-393.png)
![alt text](.assets_IMG/C++/image-394.png)
总结：
+ map插入方式很多，记住其中一种即可
+ 插入---insert
+ 删除---erase
+ 清空---clear

#### 3.9.5 map查找和统计
功能描述：对map容器进行查找数据和统计数据
函数原型：
![alt text](.assets_IMG/C++/image-395.png)
![alt text](.assets_IMG/C++/image-396.png)
总结：
+ 查找---find（返回的是迭代器）
+ 统计---count（对于map，结果为0或者1）

#### 3.9.6 map容器排序
学习目标：map容器默认排序规则为从小到大，掌握如何改变排序规则
主要技术点：利用仿函数，可以改变排序规则
![alt text](.assets_IMG/C++/image-397.png)
总结：
+ 利用仿函数可以指定map容器的排序规则
+ 对于自定义数据类型，map必须要指定排序规则，同set容器

### 3.10 案例-员工分组
案例描述：
![alt text](.assets_IMG/C++/image-398.png)
实现步骤：
![alt text](.assets_IMG/C++/image-399.png)
![alt text](.assets_IMG/C++/image-400.png)
![alt text](.assets_IMG/C++/image-401.png)
![alt text](.assets_IMG/C++/image-402.png)

## 4 STL-函数对象
### 4.1 函数对象
#### 4.1.1 函数对象概念
概念：
+ 重载函数调用操作符的类，其对象常称为函数对象
+ 函数对象使用重载的（）时，行为类似函数调用，也称为仿函数
本质：
+ 函数对象（仿函数）是一个类，不是一个函数

#### 4.1.2 函数对象的使用
特点：
+ 函数对象在使用时，可以像普通函数那样调用，可以有参数，可以有返回值
+ 函数对象超出普通函数的概念，函数对象可以有自己的状态
+ 函数对象可以作为参数传递
![alt text](.assets_IMG/C++/image-403.png)
![alt text](.assets_IMG/C++/image-404.png)
总结：仿函数写法非常灵活，可以作为参数传递

### 4.2 谓词
#### 4.2.1 谓词概念
概念：
+ 返回bool类型的仿函数称为谓词
+ 如果operator（）接受一个参数，那么叫做一元谓词
+ 如果operator（）接受两个参数，那么叫做二元谓词

#### 4.2.2 一元谓词
![alt text](.assets_IMG/C++/image-405.png)
总结：参数只有一个的谓词，称为一元谓词

#### 4.2.3 二元谓词
![alt text](.assets_IMG/C++/image-406.png)
总结：参数只有两个的谓词，称为二元谓词

### 4.3 内内建函数对象
#### 4.3.1 内建函数对象意义
概念：
+ STL内建了一些函数对象
分类：
+ 算术仿函数
+ 关系仿函数
+ 逻辑仿函数
用法：
+ 这些仿函数产生的对象，用法和一般函数完全相同
+ 使用内建函数对象，需要引入头文件#include< functional >

#### 4.3.2 算术仿函数
功能描述：
+ 实现四则运算
+ 其中negate是一元运算，其他都是二元运算
仿函数原型：
![alt text](.assets_IMG/C++/image-407.png)
![alt text](.assets_IMG/C++/image-408.png)
总结：使用内建函数对象，需要引入头文件#include< functional >

#### 4.3.3 关系仿函数
功能描述：实现关系对比
仿函数原型：
![alt text](.assets_IMG/C++/image-409.png)
![alt text](.assets_IMG/C++/image-410.png)
总结：关系仿函数中最常用的就是greater<>大于

#### 4.3.4 逻辑仿函数
功能描述：实现逻辑运算
函数原型：
![alt text](.assets_IMG/C++/image-411.png)
![alt text](.assets_IMG/C++/image-412.png)
总结：逻辑仿函数在实际运用中较少，了解即可

## 5 STL-常用算法
概述：
![alt text](.assets_IMG/C++/image-413.png)

### 5.1 常用遍历算法
学习目标：掌握常用的遍历算法
算法简介：
![alt text](.assets_IMG/C++/image-414.png)

#### 5.1.1 for_each
功能描述：实现遍历容器
函数原型：
![alt text](.assets_IMG/C++/image-415.png)
![alt text](.assets_IMG/C++/image-416.png)
![alt text](.assets_IMG/C++/image-417.png)
总结：for_each是最常用的遍历算法，要熟练掌握

#### 5.1.2 transform
功能描述：搬运容器到另一个容器中
函数原型：
![alt text](.assets_IMG/C++/image-418.png)
![alt text](.assets_IMG/C++/image-419.png)
![alt text](.assets_IMG/C++/image-420.png)
总结：搬运的目标容器必须提前开辟空间，否则无法正常搬运

### 5.2 常用查找算法
学习目标：掌握常用的查找算法
算法简介：
![alt text](.assets_IMG/C++/image-421.png)

#### 5.2.1 find
功能描述：查找指定元素，找的返回指定元素的迭代器，找不到返回结束迭代器位置
函数原型：
![alt text](.assets_IMG/C++/image-422.png)
![alt text](.assets_IMG/C++/image-423.png)
![alt text](.assets_IMG/C++/image-424.png)
总结：利用find可以在容器中找指定的元素，返回值是迭代器

#### 5.2.2 find_if
功能描述：按条件查找元素
函数原型：
![alt text](.assets_IMG/C++/image-425.png)
![alt text](.assets_IMG/C++/image-426.png)
![alt text](.assets_IMG/C++/image-427.png)

#### 5.2.3 adjacent_find
功能描述：查找相邻重复元素
函数原型：
![alt text](.assets_IMG/C++/image-428.png)
![alt text](.assets_IMG/C++/image-429.png)
总结：面试题中出现，记得使用STL的adjacent_find算法

#### 5.2.4 binary_search
功能描述：查找指定元素是否存在
函数原型：
![alt text](.assets_IMG/C++/image-430.png)
![alt text](.assets_IMG/C++/image-431.png)
![alt text](.assets_IMG/C++/image-432.png)
总结：二分查找法查找效率很高，值得注意的是查找的容器中元素必须是有序序列

#### 5.2.5 count
功能描述：统计元素个数
函数原型：
![alt text](.assets_IMG/C++/image-433.png)
![alt text](.assets_IMG/C++/image-434.png)
![alt text](.assets_IMG/C++/image-435.png)
总结：统计自定义数据类型时，需要配合重载operator==

#### 5.2.6 count_if
功能描述：按条件统计元素个数
函数原型：
![alt text](.assets_IMG/C++/image-436.png)
![alt text](.assets_IMG/C++/image-437.png)
![alt text](.assets_IMG/C++/image-438.png)

### 5.3 常用排序算法
学习目标：掌握常用的排序算法
算法简介：
![alt text](.assets_IMG/C++/image-439.png)

#### 5.3.1 sort
功能描述：对容器内元素进行排序
函数原型：
![alt text](.assets_IMG/C++/image-440.png)
![alt text](.assets_IMG/C++/image-441.png)
![alt text](.assets_IMG/C++/image-442.png)
总结：sort属于开发中最常用的算法之一，需熟练掌握

#### 5.3.2 random_shuffle
功能描述：洗牌 指定范围内的元素随机调整次序
函数原型：
![alt text](.assets_IMG/C++/image-443.png)
![alt text](.assets_IMG/C++/image-444.png)
总结：比较使用，使用时记得加随机数种子

#### 5.3.3 merge
功能描述：两个容器元素合并，并存储到另一个容器中
函数原型：
![alt text](.assets_IMG/C++/image-445.png)
![alt text](.assets_IMG/C++/image-446.png)
另一个容器要提前开辟空间
![alt text](.assets_IMG/C++/image-447.png)
总结：merge合并的两个容器必须得有有序序列

#### 5.3.4 reverse
功能描述：将容器内元素进行反转
函数原型：
![alt text](.assets_IMG/C++/image-448.png)
![alt text](.assets_IMG/C++/image-449.png)
![alt text](.assets_IMG/C++/image-450.png)
总结：reverse反转区间内元素，面试题可能涉及

### 5.4 常用的拷贝和替换算法
学习目标：掌握常用的拷贝和替换算法
算法简介：
![alt text](.assets_IMG/C++/image-451.png)

#### 5.4.1 copy
功能描述：容器内指定范围的元素拷贝到另一容器中
函数原型：
![alt text](.assets_IMG/C++/image-452.png)
![alt text](.assets_IMG/C++/image-453.png)
![alt text](.assets_IMG/C++/image-454.png)
总结：目标容器要提前开辟空间

#### 5.4.2 replace
功能描述：将容器内指定范围的旧元素修改为新元素
函数原型：
![alt text](.assets_IMG/C++/image-455.png)
![alt text](.assets_IMG/C++/image-456.png)
![alt text](.assets_IMG/C++/image-457.png)
总结：replace会替换区间内满足条件的元素

#### 5.4.3 replace_if
功能描述：将区间内满足条件的元素，替换成指定元素
函数原型：
![alt text](.assets_IMG/C++/image-458.png)
![alt text](.assets_IMG/C++/image-459.png)
总结：replace_if按条件查找，可以利用仿函数灵活筛选满足的条件

#### 5.4.4 swap
功能描述：互换两个容器的元素
函数原型：
![alt text](.assets_IMG/C++/image-460.png)
![alt text](.assets_IMG/C++/image-461.png)
![alt text](.assets_IMG/C++/image-462.png)
总结：swap交换容器时，注意交换容器要同种类型

### 5.5 常用算术生成算法
学习目标：掌握常用的算术生成算法
注意：算术生成算法属于小型算法，使用时包含的头文件为#include< numeric >
算法简介：
![alt text](.assets_IMG/C++/image-463.png)

#### 5.5.1 accumulate
功能描述：计算区间内，容器元素累计总和
函数原型：
![alt text](.assets_IMG/C++/image-464.png)
![alt text](.assets_IMG/C++/image-465.png)
总结：accumulate使用时头文件是#include< numeric >,这个算法很实用

#### 5.5.2 fill
功能描述：向容器中填充指定的元素
函数原型：
![alt text](.assets_IMG/C++/image-466.png)
![alt text](.assets_IMG/C++/image-467.png)
总结：利用fill可以将容器区间内元素填充为指定的值

### 5.6 常用集合算法
学习目标：掌握常用的集合算法
算法简介：
![alt text](.assets_IMG/C++/image-468.png)

#### 5.6.1 set_intersection
功能描述：求两个容器的交集
函数原型：
![alt text](.assets_IMG/C++/image-469.png)
![alt text](.assets_IMG/C++/image-470.png)
总结：
+ 求交集的集合必须是有序序列
+ 目标容器开辟空间需要从两个容器中取最小值
+ set_intersection返回值既是交集中最后一个元素的位置

#### 5.6.2 set_union
功能描述：求两个集合的并集
函数原型：
![alt text](.assets_IMG/C++/image-471.png)
![alt text](.assets_IMG/C++/image-472.png)
总结：
+ 求并集的集合必须是有序序列
+ 目标容器开辟空间为两个容器相加
+ set_union返回值既是并集中最后一个元素的位置

#### 5.6.3 set_difference
功能描述：求两个集合的差集
函数原型：
![alt text](.assets_IMG/C++/image-473.png)
![alt text](.assets_IMG/C++/image-474.png)
总结：
+ 求差集的集合必须是有序序列
+ 目标容器开辟空间需要从两个容器中取最大值
+ set_difference返回值既是交集中最后一个元素的位置

# 演讲比赛流程管理系统案例
![alt text](.assets_IMG/C++/image-475.png)
![alt text](.assets_IMG/C++/image-476.png)
+ 编程见VS

# 机房预约系统
## 1 机房预约系统需求
### 1.1 系统简介
+ 学校现有几个规格不同的机房，由于使用时经常出现“撞车”现象，现开发一套机房预约系统，解决这一问题
### 1.2 身份简介
![alt text](.assets_IMG/C++/image-477.png)
### 1.3 机房简介
![alt text](.assets_IMG/C++/image-478.png)
### 1.4 申请简介
![alt text](.assets_IMG/C++/image-479.png)
### 1.5 系统具体需求
![alt text](.assets_IMG/C++/image-480.png)
![alt text](.assets_IMG/C++/image-481.png)
+ 编程见VS


