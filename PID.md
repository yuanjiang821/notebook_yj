# PID控制
## PID概要
![alt text](.assets_IMG/PID/image.png)
线性系统具有叠加性和齐次性
PID使用与二阶以内的线性系统
![alt text](.assets_IMG/PID/image-1.png)

高阶系统 简化-> 二阶系统 是有可能控制的
非线性系统 通过李雅普诺夫定义方法，在非线性系统的平衡点出线性化成线性系统，有可能控制

宏观意义：
PID在工业占95%
上手简单，无需精确建模


## PID基本知识储备
![alt text](.assets_IMG/PID/image-2.png)
![alt text](.assets_IMG/PID/image-3.png)
![alt text](.assets_IMG/PID/image-4.png)
![alt text](.assets_IMG/PID/image-5.png)
![alt text](.assets_IMG/PID/image-6.png)

![alt text](.assets_IMG/PID/image-7.png)
误差：期望输出-实际输出

![alt text](.assets_IMG/PID/image-8.png)


## PID通俗公式的理解
![alt text](.assets_IMG/PID/image-9.png)
![alt text](.assets_IMG/PID/image-10.png)
![alt text](.assets_IMG/PID/image-11.png)
P为比例项
无人机控制只引入p项的控制器是不能够准确的悬停在某一位置的，单独的p项是不能消除稳态误差的，总会存在偏差。
所以需要引入I积分项
![alt text](.assets_IMG/PID/image-12.png)
![alt text](.assets_IMG/PID/image-13.png)
到达准确位置后，积分项不会改变，而是停止积累。p比例项趋向于0，悬停的工作交给了I项
![alt text](.assets_IMG/PID/image-14.png)
D项为微分项
为误差的变化率，在刚开始上升时，D为负数，能够限制上升的高度，不会超过目标值太多

![alt text](.assets_IMG/PID/image-15.png)
$K_p$项控制高度
$K_I$项控制响应时间
$K_d$项控制震荡幅度

![alt text](.assets_IMG/PID/image-16.png)
![alt text](.assets_IMG/PID/image-17.png)
![alt text](.assets_IMG/PID/image-18.png)

## PID从理论到实践
![alt text](.assets_IMG/PID/image-19.png)
![alt text](.assets_IMG/PID/image-20.png)
![alt text](.assets_IMG/PID/image-21.png)
修正：
![alt text](.assets_IMG/PID/image-22.png)
![alt text](.assets_IMG/PID/image-23.png)
期望输出角度与最下面的实际输出角度的差E在控制器中进行量纲转化，转化为角速度
![alt text](.assets_IMG/PID/image-24.png)
![alt text](.assets_IMG/PID/image-25.png)
这个代码需要跟上一个系统一样修正，见图片22。

角度更新代码：
![alt text](.assets_IMG/PID/image-26.png)

