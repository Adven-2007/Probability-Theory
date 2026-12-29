# 第六讲 Russo–Seymour–Welsh 理论

本章固定 $p=p_c=\frac12$，讨论方格 bond percolation

对 $a,b>0$，记 $H(a,b)=\{[0,a]\times[0,b] \text{ 有开放左右穿越}\}$

## 6.1 从正方形到任意固定长宽比

自对偶与对称性给出正方形横穿概率的统一正下界

要把正方形的结果传到任意长宽比，难点在于延伸到略长的矩形

### 1. RSW 核心延伸引理

存在绝对常数 $c_*>0$，使所有 $n$ 都满足

$$
\mathbb P_{1/2}\left(H\left(\frac{3n}{2},n\right)\right)\ge c_*
$$

> 证明思路参考补充视频的方法



### 2. 倍增粘接

记 $h_{3/2}(n)=\mathbb P_{1/2}\left(H\left(\frac{3n}{2},n\right)\right)$，则

$$
\mathbb P_{1/2}(H(2n,n))
\ge\frac12\,h_{3/2}(n)^2
$$

**证明**

在 $[0,2n]\times[0,n]$ 中取两个重叠矩形

$$
R_L=[0,3n/2]\times[0,n],\qquad
R_R=[n/2,2n]\times[0,n]
$$

交集

$$
Q=[n/2,3n/2]\times[0,n]
$$

是一个 $n\times n$ 正方形

若 $R_L, R_R$ 都有水平横穿，$Q$ 有竖直横穿，则竖直路径必分别与两条水平路径相交，三段路的并集包含左右横穿

三个事件都是递增事件，由 FKG，

$$
\mathbb P_{1/2}(H(2n,n))
\ge
h_{3/2}(n)^2\,
\mathbb P_{1/2}(Q\text{ 有竖直横穿})
\geq \frac12 h_{3/2}(n)^2
$$



### 3. RSW 定理

对每个 $\rho\ge1$，存在 $c(\rho)>0$，使所有 $n\ge1$ 满足

$$
\boxed{
c(\rho)\le
\mathbb P_{1/2}(H(\rho n,n))
\le1-c(\rho)
}
$$

> 证明思想和上述详尽，细节这里不给出



## 6.2 环域回路

令 $A(n,2n)=\Lambda_{2n}\setminus\Lambda_n$，把四个长宽比有界的矩形穿越粘在一起，得到

存在 $c>0$，使对所有 $n$
$$
\mathbb P_{1/2}\bigl(A(n,2n)\text{ 中存在包围 }0\text{ 的开放回路}\bigr)
\ge c
$$

> 同样的结论对闭合对偶回路也成立

选择彼此边集不交的二进环域 $A(2^{2j},2^{2j+1})$，其中回路事件相互独立

一条闭合对偶回路阻断从内到外的开放连接，于是可给出 one-arm 概率的多项式上界



## 6.3 临界 one-arm 的多项式界

定义 $\pi_1(n)=\mathbb P_{1/2}(0\leftrightarrow\partial\Lambda_n)$

**命题**

存在 $0<a<b<\infty$ 及 $c,C>0$，使
$$
\boxed{
c\,n^{-b}\le\pi_1(n)\le C\,n^{-a}
}
$$

**证明**

**上界**

从尺度 $1$ 到 $n$ 可取 $O(\log n)$ 个边集不交的二进环域，每个环域以至少 $c_0$ 的概率出现包围 $0$ 的闭合对偶回路

若 $0\leftrightarrow\partial\Lambda_n$，则所有这些阻断事件都不能发生，由独立性

$$
\pi_1(n)
\le(1-c_0)^{c\log n}
\le C n^{-a}
$$

对某个 $a>0$ 成立

**下界**

在每个二进环域中指定若干开放矩形穿越，使相邻尺度的开放结构能够连接

每一尺度需要的事件数有统一上界，由 RSW 与 FKG，每层的概率至少为 $c_1>0$，跨越 $O(\log n)$ 层得到

$$
\pi_1(n)\ge c_1^{C\log n}
\ge c n^{-b}
$$

对某个 $b<\infty$ 成立

**注**：与亚临界的指数衰减形成对比，临界连接概率呈幂律衰减



## 6.4 多臂事件

### 1. 环域中的 $k$-arm 事件

在环域 $A(r,R)$ 中，从内边界到外边界存在 $k$ 条互不相交、颜色按指定顺序交替的臂，称为 **$k$-arm 事件**，概率记为 $\pi_k(r,R)$

- 1-arm 描述长连接
- 2-arm 描述簇的边界（一条开放臂与一条闭合对偶臂相邻）
- 4-arm 描述宏观横穿事件的 pivotal 点



RSW 还可推出臂的分离与准乘法性

### 2. 臂事件的准乘法性

对固定 $k$ 及 $r<s<R$，存在 $C_k<\infty$，使
$$
\boxed{
C_k^{-1}\pi_k(r,s)\pi_k(s,R)
\le\pi_k(r,R)
\le C_k\pi_k(r,s)\pi_k(s,R)
}
$$

> 上界通常较容易
>
> 下界需要 arm separation，保证到达中间圆周的各条臂以正概率落在彼此分离的弧段，从而可以稳定地粘接
