# 第七讲 臂事件、近临界与 IIC

## 7.1 Pivotal 等价于四臂

### 1. 交替四臂结构

设 $H_n$ 是一个正方形的左右开放穿越事件，$v$ 是远离边界的格点

若 $v$ 对 $H_n$ pivotal，则从 $v$ 附近到盒边必须满足：

- 两条开放臂，分别通向左右边
- 两条闭合对偶臂，分别通向上下边
- 四条臂按开放、闭合、开放、闭合的次序交替排列

<p align="center">
<img src="fig7-1-four-arm.png" alt="内部 pivotal 点的交替四臂结构" width="340">
</p>

反过来，四臂事件使 $v$ 具有成为 pivotal 的统一正概率，
$$
\boxed{
\mathbb P_{1/2}(v\text{ pivotal for }H_n)
\asymp
\pi_4(1,n)
}
$$

> 更准确地说，$v$ 基本在中间，具体的相对位置包含在了常数系数中
>
> 靠近左右边界时，pivotal 对应三臂事件；靠近角点时又会改变
>
> 因此把全盒求和写成 $n^2\pi_4(n)$ 需要另行证明边界层不主导（这里不展开证明）



### 2. Russo 公式给出导数尺度

由 Russo 公式及期望线性性，

$$
\frac{d}{dp}\mathbb P_p(H_n)
=
\sum_v\mathbb P_p(v\text{ pivotal for }H_n)
$$

再代入 pivotal 的四臂估计，在 $p=\frac12$ 处得到

$$
\boxed{
\left.
\frac{d}{dp}\mathbb P_p(H_n)
\right|_{p=1/2}
\asymp
n^2\pi_4(n)
}
$$



## 7.2 相关长度与临界窗口

### 1. 相关长度的定义

固定常数 $\varepsilon\in(0,1/2)$，对 $p>\frac12$，定义**相关长度**

$$
L_\varepsilon(p)
:=\min\{n:\mathbb P_p(H_n)\ge1-\varepsilon\}
$$

对 $p<\frac12$，可用 $\mathbb P_p(H_n)<\varepsilon$ 作对称定义

在尺度远小于 $L_\varepsilon(p)$ 时，模型表现仍接近临界；尺度远大于 $L_\varepsilon(p)$ 时，模型表现亚临界或超临界



### 2. 改变宏观横穿结果

$p$ 增加时新的边遍布整个盒子,但只有少数落在宏观 pivotal 位置附近的改变能够翻转横穿事件

上面的临界导数估计只给出 $p=\frac12$ 的导数，只把该值乘以 $|p-\frac12|$ 仍是启发式，因为 pivotal 概率也随参数变化

Kesten 的基本关系，给出了临界窗口尺度

$$
\boxed{
\left|p-\frac12\right|L_\varepsilon(p)^2
\pi_4\bigl(1,L_\varepsilon(p)\bigr)
\asymp1
}
$$

在面积约 $L^2$ 的盒中，参数扰动改变约 $\left|p-\frac12\right|L^2$ 个点，其中只有比例 $\pi_4(L)$ 的点能影响宏观连通性

临界窗口正是“预期改变一个宏观 pivotal 点”的尺度，$L$ 越大，能改变宏观横穿结果的参数窗口越窄



## 7.4 Incipient infinite cluster

### 1. IIC

临界点几乎必然没有无限簇，但可以条件于一个越来越不可能的长连接事件

令
$$
\nu_N(\cdot)
:=\mathbb P_{p_c}\bigl(\cdot \mid0\leftrightarrow\partial\Lambda_N\bigr)
$$

对只依赖固定有限盒的事件 $A$，利用臂事件准乘法性可以证明 $\nu_N(A)$ 有极限，极限测度称为 **IIC**

在 IIC 下，原点几乎必然属于一个无限簇



### 2. 准乘法为何带来极限

若 $A$ 只看 $\Lambda_m$，对 $N\gg m$，从尺度 $m$ 继续连接到 $N$ 可在中间尺度 $r$ 上近似分解
$$
\pi_1(m,N)
\asymp
\pi_1(m,r)\pi_1(r,N)
$$

分子 $\mathbb P_{p_c}(A,\ 0\leftrightarrow\partial\Lambda_N)$ 与分母 $\pi_1(N)$ 具有相同的远程因子，消去留下只与局部事件 $A$ 有关的极限
