---
title: 《数字逻辑》课程笔记
description: 数字逻辑核心知识点整理：数制与编码、逻辑代数、常用电路组件、组合电路与时序电路
author: lamaper
date: 2026-06-07 14:50:03 +0800
categories: [Hardware, Notes]
tags: [digital-logic, hardware, notes]
math: true
mermaid: false
toc: true
render_with_liquid: false
---

## 一、数制与编码

### 二、八、十六进制到十进制的转换

![二、八、十六进制到十进制的转换](/assets/img/post/digital-logic/image1.png)

### 二 $\longleftrightarrow$ 八进制 / 二 $\longleftrightarrow$ 十六进制之间的转换

| 二 $\longleftrightarrow$ 八进制之间的转换 | 二 $\longleftrightarrow$ 十六进制之间的转换 |
| :---: | :---: |
| ![二与八进制转换](/assets/img/post/digital-logic/image2.png) | ![二与十六进制转换](/assets/img/post/digital-logic/image3.png) |

### 八 $\longleftrightarrow$ 十六进制之间的转换

![八与十六进制转换](/assets/img/post/digital-logic/image4.png)

![数制转换示例1](/assets/img/post/digital-logic/image5.png)

![数制转换示例2](/assets/img/post/digital-logic/image6.png)

![数制转换示例3](/assets/img/post/digital-logic/image7.png)

![数制转换示例4](/assets/img/post/digital-logic/image8.png)

### 格雷码

![格雷码1](/assets/img/post/digital-logic/image9.png)

![格雷码2](/assets/img/post/digital-logic/image10.png)

![格雷码3](/assets/img/post/digital-logic/image11.png)

## 二、逻辑代数

![逻辑代数公式](/assets/img/post/digital-logic/image12.png)

- **代入规则**：任何一个逻辑等式，将等式两边出现的同一个逻辑变量都代之以同样的逻辑函数，逻辑等式仍然成立。
- **反演规则**：对于任意逻辑函数 $F$，做以下三种变化后可以得到 $F$ 的反函数 $\bar{F}$。
- **对偶规则**：如果两个函数相等，则他们的对偶式（对偶函数）也相等。
- **最小项**：$n$ 个变量的最小项是 $n$ 个变量的积，其中每一个变量都以原变量或反变量的形式出现一次，且仅出现一次。
- **最大项**：$n$ 个变量的最大项是 $n$ 个变量的和，其中每一个变量都以原变量或反变量的形式出现一次，且仅出现一次。

![逻辑运算1](/assets/img/post/digital-logic/image13.png)

![逻辑运算2](/assets/img/post/digital-logic/image14.png)

![逻辑运算3](/assets/img/post/digital-logic/image15.png)

![逻辑运算4](/assets/img/post/digital-logic/image16.png)

| 运算 | 说明 |
| :---: | :---: |
| 异或 | ![异或](/assets/img/post/digital-logic/image17.png) |
| 同或 | ![同或](/assets/img/post/digital-logic/image18.png) |

## 三、常用电路组件

### （一）编码器

#### 1、4-2编码器

| 符号图 | 原理图 |
| :---: | :---: |
| ![4-2编码器符号图](/assets/img/post/digital-logic/image19.png) | ![4-2编码器原理图](/assets/img/post/digital-logic/image20.png) |

**方程：**

![4-2编码器方程](/assets/img/post/digital-logic/image21.png)

#### 2、8-3优先编码器（74LS）

| 符号图 | 原理 |
| :---: | :---: |
| ![8-3优先编码器符号图](/assets/img/post/digital-logic/image22.png) | ![8-3优先编码器原理](/assets/img/post/digital-logic/image20.png) |

![8-3优先编码器真值表1](/assets/img/post/digital-logic/image23.png)

![8-3优先编码器真值表2](/assets/img/post/digital-logic/image24.png)

若干8-3编码器级联，永远都是上一级 $E_0$ 接入下一级 $E_i$，低三位也就是 $B_0, B_1, B_2$ 需要将所有编码器的对应位与起来。在考试中，遇到不是 8 的整数倍的级联（比如 6 个、5 个），核心套路永远是“缺高位补高电平（低电平有效的情况下）”，把空出来的引脚锁死，然后按常规的树状结构画图即可。

### （二）译码器

#### 1、2-4译码器

| 符号图 | 原理图 |
| :---: | :---: |
| ![2-4译码器符号图](/assets/img/post/digital-logic/image25.png) | ![2-4译码器原理图](/assets/img/post/digital-logic/image26.png) |

**方程：**

![2-4译码器方程1](/assets/img/post/digital-logic/image27.png)

![2-4译码器方程2](/assets/img/post/digital-logic/image28.png)

![2-4译码器真值表](/assets/img/post/digital-logic/image29.png)

#### 2、8-3译码器（74LS）

| 符号图 | 原理 |
| :---: | :---: |
| ![8-3译码器符号图](/assets/img/post/digital-logic/image30.png) | ![8-3译码器原理](/assets/img/post/digital-logic/image31.png) |

![8-3译码器扩展1](/assets/img/post/digital-logic/image32.png)

![8-3译码器扩展2](/assets/img/post/digital-logic/image33.png)

### （三）加法器

#### 1、半加器

| 符号图 | 原理图 |
| :---: | :---: |
| ![半加器符号图](/assets/img/post/digital-logic/image34.png) | ![半加器原理图](/assets/img/post/digital-logic/image35.png) |

**方程：**

![半加器方程](/assets/img/post/digital-logic/image36.png)

#### 2、全加器

| 符号图 | 原理图 |
| :---: | :---: |
| ![全加器符号图](/assets/img/post/digital-logic/image37.png) | ![全加器原理图](/assets/img/post/digital-logic/image38.png) |

**方程：**

![全加器方程1](/assets/img/post/digital-logic/image39.png)

![全加器方程2](/assets/img/post/digital-logic/image40.png)

| 余3码转8421码 | 加/减法电路 |
| :---: | :---: |
| ![余3码转8421码](/assets/img/post/digital-logic/image41.png) | ![加减法电路](/assets/img/post/digital-logic/image42.png) |

**8421码转余3码：**

![8421码转余3码](/assets/img/post/digital-logic/image43.png)

![加法器应用](/assets/img/post/digital-logic/image44.png)

### （四）比较器

#### 1、数值比较器

| 符号图 | 原理图 |
| :---: | :---: |
| ![数值比较器符号图](/assets/img/post/digital-logic/image45.png) | ![数值比较器原理图](/assets/img/post/digital-logic/image46.png) |

**方程：**

![数值比较器方程](/assets/img/post/digital-logic/image47.png)

#### 2、四位数值比较器

| 四位比较器 | 5位二进制数比较 |
| :---: | :---: |
| ![四位比较器](/assets/img/post/digital-logic/image48.png) | ![5位二进制数比较](/assets/img/post/digital-logic/image49.png) |

### （五）选择器

#### 1、4-1数据/多路选择器

| 符号图 | 原理图 |
| :---: | :---: |
| ![4-1多路选择器符号图](/assets/img/post/digital-logic/image50.png) | ![4-1多路选择器原理图](/assets/img/post/digital-logic/image51.png) |

**方程：**

![4-1多路选择器方程](/assets/img/post/digital-logic/image52.png)

**级联：**

![4-1多路选择器级联](/assets/img/post/digital-logic/image53.png)

#### 2、数据分配器

| 符号图 | 原理图 |
| :---: | :---: |
| ![数据分配器符号图](/assets/img/post/digital-logic/image54.png) | ![数据分配器原理图](/assets/img/post/digital-logic/image55.png) |

**方程：**

![数据分配器方程1](/assets/img/post/digital-logic/image56.png)

![数据分配器方程2](/assets/img/post/digital-logic/image57.png)

**级联：**

![数据分配器级联](/assets/img/post/digital-logic/image58.png)

### （六）锁存器

#### 1、R-S锁存器

| 符号图 | 波形图 |
| :---: | :---: |
| ![R-S锁存器符号图](/assets/img/post/digital-logic/image59.png) | ![R-S锁存器波形图](/assets/img/post/digital-logic/image60.png) |

| 状态转换方程 | 驱动方程 |
| :---: | :---: |
| $Q^{n+1} = \overline{\bar{S}} + \bar{R} \cdot Q^n$，$\bar{S} + \bar{R} = 1$ | $\bar{S} = \overline{Q^{n+1}}$，$\bar{R} = Q^{n+1}$ |

（1）$Q$ 端的状态为锁存器的状态
（2）$Q$ 与 $\bar{Q}$ 总是互补
（3）$\bar{S}$ 为 SET 的缩写, 置位
（4）$\bar{R}$ 为 RESET 的缩写, 复位
（5）当 $\bar{R} = \bar{S} = 1$ 时, 电路状态保持不变（记忆功能）
（6）输出随输入变化而随时变化
（7）存在约束条件: RESET 和 SET 不能同时有效

#### 2、门控R-S锁存器

| 符号图 | 状态转换图 |
| :---: | :---: |
| ![门控R-S锁存器符号图](/assets/img/post/digital-logic/image61.png) | ![门控R-S锁存器状态转换图](/assets/img/post/digital-logic/image62.png) |

| 状态转换方程 | 驱动方程 |
| :---: | :---: |
| $Q^{n+1} = G \cdot S + \bar{R} \cdot Q^n + \bar{G} \cdot Q^n$，$G \cdot S \cdot R = 0$ | $S = Q^{n+1}$，$R = \overline{Q^{n+1}}$ |

#### 3、D锁存器

| 符号图 | 状态转换图 |
| :---: | :---: |
| ![D锁存器符号图](/assets/img/post/digital-logic/image63.png) | ![D锁存器状态转换图](/assets/img/post/digital-logic/image64.png) |

| 状态转换方程 | 驱动方程 |
| :---: | :---: |
| $Q^{n+1} = \bar{G} \cdot Q^n + G \cdot D$ | $D = Q^{n+1}$ |

### （七）触发器

#### 1、主从R-S触发器

![主从R-S触发器](/assets/img/post/digital-logic/image65.png)

#### 2、JK触发器

从本节开始，所有元器件都带有 $\bar{S}$（Set，置位，低电平有效，为0时输出为1）和 $\bar{R}$（Reset，复位，低电平有效，为0时输出为0），且二者不能同时为0。

| 符号图 | 状态转换表 |
| :---: | :---: |
| ![JK触发器符号图](/assets/img/post/digital-logic/image66.png) | ![JK触发器状态转换表](/assets/img/post/digital-logic/image67.png) |

**波形图：**

![JK触发器波形图](/assets/img/post/digital-logic/image68.png)

对于主从式JK触发器, 在CP=1期间, 如果Q’发生变化, 则只能发生一次

| 状态转换方程 | 驱动方程 |
| :---: | :---: |
| $Q^{n+1} = J\bar{Q^n} + \bar{K}Q^n$ | $J = Q^{n+1}$，$K = \overline{Q^{n+1}}$ |

#### 3、D触发器

| 符号图 | 状态转换表 |
| :---: | :---: |
| ![D触发器符号图](/assets/img/post/digital-logic/image69.png) | ![D触发器状态转换表](/assets/img/post/digital-logic/image70.png) |

**波形图：**

![D触发器波形图](/assets/img/post/digital-logic/image71.png)

**驱动方程：** $D = Q^{n+1}$

#### 4、T触发器和T’触发器

| T触发器符号图 | T'触发器符号图 |
| :---: | :---: |
| ![T触发器符号图](/assets/img/post/digital-logic/image72.png) | ![T'触发器符号图](/assets/img/post/digital-logic/image73.png) |

| T触发器驱动方程 | T'触发器状态方程 |
| :---: | :---: |
| $T = Q^{n+1} \oplus Q^n$ | $Q^{n+1} = \bar{Q^n}$ |

### （八）寄存器

暂时存储数据的器件，可由锁存器组成，也可由触发器组成。

| 符号图 | 原理图 |
| :---: | :---: |
| ![寄存器符号图](/assets/img/post/digital-logic/image74.png) | ![寄存器原理图](/assets/img/post/digital-logic/image75.png) |

### （九）计数器

#### 1、异步二进制加法计数器

| 符号图 | 状态转换表 |
| :---: | :---: |
| ![异步二进制加法计数器符号图](/assets/img/post/digital-logic/image76.png) | ![异步二进制加法计数器状态转换表](/assets/img/post/digital-logic/image77.png) |

**原理图：**

![异步二进制加法计数器原理图](/assets/img/post/digital-logic/image78.png)

**波形图（下降沿触发）：**

![异步二进制加法计数器波形图](/assets/img/post/digital-logic/image79.png)

注：如果要变为减法器，只需要把触发器改为上升沿触发即可。一般来说，都要给 $\bar{R} = \bar{S} = 1$ 确保重置和置位都无效。

#### 2、脉冲反馈复位式模5异步加法计数器

| 符号图 | 状态转换表 |
| :---: | :---: |
| ![模5异步加法计数器符号图](/assets/img/post/digital-logic/image80.png) | ![模5异步加法计数器状态转换表](/assets/img/post/digital-logic/image81.png) |

**原理图：**

![模5异步加法计数器原理图](/assets/img/post/digital-logic/image82.png)

**波形图（下降沿触发）：**

![模5异步加法计数器波形图](/assets/img/post/digital-logic/image83.png)

- 使用脉冲反馈式计数器需要注意毛刺对后续电路的影响。
- 一般来说，都要给 $\bar{S}=1$ 确保置位无效，然后通过设计电路接入 $\bar{R}$ 让其在特定信号下为0使其产生复位操作，让所有触发器的输出都在下一时刻归零从而达到模的目的。比如这里给当且仅当 $Q_0=Q_2=1$ 的时候，即数到5，才会重置。
- 这里采用的是异步清零，特点是“见到信号立刻复位，不需要等时钟边沿”。

![异步清零说明](/assets/img/post/digital-logic/image84.png)

#### 3、异步十进制计数器（74LS290）

| 符号图 | 原理图 |
| :---: | :---: |
| ![74LS290符号图](/assets/img/post/digital-logic/image85.png) | ![74LS290原理图](/assets/img/post/digital-logic/image86.png) |

![74LS290功能表](/assets/img/post/digital-logic/image87.png)

- 异步十进制计数器实际上是一个模2计数器（时钟是 $CP_0$）和一个模5计数器（时钟是 $CP_1$）级联成的，当 $R_{01}+R_{02}=1$ 时输出被清零（0000），当 $S_{91}+S_{92}=1$ 时输出被置9（1001）。

| 8421码计数器 | 5421码计数器 |
| :---: | :---: |
| ![8421码计数器](/assets/img/post/digital-logic/image88.png) | ![5421码计数器](/assets/img/post/digital-logic/image89.png) |

- MSB是最高有效位的意思，所以8421码计数器是ABCD变大，5421是向BCDA变大。把低级计数器的最高位连接到高级计数器的时钟输入端是异步计数器级联的重要方式，如上图，8421下是模2计数器最高位A接入模5计数器时钟 $CP_1$，5421下是模5计数器最高位D接入模2计数器时钟 $CP_0$；这个思路不光在这里起作用，在后面两个甚至多个74LS290芯片级联的时候也会有很大的作用。

**模6计数器（74LS290实现）：**

| 异步清0法（8421BCD） | 异步置9法（5421BCD） |
| :---: | :---: |
| ![模6异步清0法](/assets/img/post/digital-logic/image90.png) | ![模6异步置9法](/assets/img/post/digital-logic/image91.png) |

- 异步清0法中，由于是8421BCD，用状态6（1001）清零。
- 异步置9法中，由于是5421BCD，数数字就不是从0~5，而是从9~4，所以要用5（1000）来置9。

**模56计数器（74LS290实现）：**

| 异步清0法（8421BCD） | 异步置9法（5421BCD） |
| :---: | :---: |
| ![模56异步清0法](/assets/img/post/digital-logic/image92.png) | ![模56异步置9法](/assets/img/post/digital-logic/image93.png) |

#### 4、同步二进制计数器

- 同步计数器即所有时钟连在一起，不能沿用异步的思路。

**原理图：**

![同步二进制计数器原理图](/assets/img/post/digital-logic/image94.png)

**波形图：**

![同步二进制计数器波形图](/assets/img/post/digital-logic/image95.png)

- 注意，把加法同步计数器的输出由 $Q$ 改为 $\bar{Q}$ 即可变成减法计数器。
- 加法进位条件：$T_i = Q_0 \cdots Q_n$，减法退位条件：$T_i = \bar{Q_0} \cdots \bar{Q_n}$

#### 5、任意模二进制计数器（74LS161/163）

| 符号图 | 介绍 |
| :---: | :--- |
| ![74LS161符号图](/assets/img/post/digital-logic/image96.png) | CLK是时钟信号，上升沿触发；$\overline{CLR}$ 是清零信号，只要为0输出就清0；A、B、C、D是预置位，输入一个数字，只要 $\overline{LOAD}$ 为0就将输出置位这个数；ENP与ENT是开关，都为1时计数器才工作，其中T影响RCO；RCO为进位输出，当输出与ENT都为1时才输出1； |

- 我们发现，$\overline{CLR}$ 清零是异步的，$\overline{LOAD}$ 置位是同步的，绝大多数情况下，同步置位都不会产生毛刺。
- 如果设计模N计数器，要么找出N接入 $\overline{CLR}$，要么找出N-1接入 $\overline{LOAD}$。大多数情况下，接入 $\overline{LOAD}$ 会避免毛刺。
- 使用同步置位法，可以令 $ABCD = 2^n - N$，将其作为输入保存，然后直接将RCO接到 $\overline{LOAD}$，这样就避免了复杂的电路设计，在某些不强制要求从零开始数数的情景下很节约时间。

**模132计数器：**

| 清0法 | 预置法 |
| :---: | :---: |
| ![模132清0法](/assets/img/post/digital-logic/image97.png) | ![模132预置法](/assets/img/post/digital-logic/image98.png) |

### （十）位移寄存器

在《密码学导论》中我们常见线性反馈位移寄存器赋能流密码，本节就是讲这个东西的。

| 符号图 | 介绍 |
| :---: | :---: |
| ![位移寄存器符号图](/assets/img/post/digital-logic/image99.png) | ![位移寄存器介绍](/assets/img/post/digital-logic/image100.png) |

**原理图：**

![位移寄存器原理图](/assets/img/post/digital-logic/image101.png)

**输入1001的波形图：**

![输入1001的波形图](/assets/img/post/digital-logic/image102.png)

## 四、组合电路

![组合电路1](/assets/img/post/digital-logic/image103.png)

当M=1时，X->Y是计算格雷码；M=0时，X->Y是格雷码还原BCD

![组合电路2](/assets/img/post/digital-logic/image104.png)

![组合电路3](/assets/img/post/digital-logic/image105.png)

![组合电路4](/assets/img/post/digital-logic/image106.png)

2-1MUX妙用

![2-1MUX妙用](/assets/img/post/digital-logic/image107.png)

## 五、时序电路

| 时序电路1 | 时序电路2 | 时序电路3 |
| :---: | :---: | :---: |
| ![时序电路1](/assets/img/post/digital-logic/image108.png) | ![时序电路2](/assets/img/post/digital-logic/image109.png) | ![时序电路3](/assets/img/post/digital-logic/image110.png) |
