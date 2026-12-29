# 第四讲 相变的锐性

## 4.1 先暴露一个簇

对非负随机变量 $X$，用截断定义

$$
\mathbb E_pX:=\lim_{M\to\infty}\mathbb E_p[X\wedge M]\in[0,\infty]
$$

若 $X=\sum_{i\ge1}X_i$ 且 $X_i\ge0$，则先对前 $m$ 项使用期望线性性，再令 $m\to\infty$，得到 $\mathbb E_pX=\sum_i\mathbb E_pX_i$

### 1. 有限区域内的簇

>  以下在 $\mathbb Z^d$ 上讨论，结论只依赖有限范围和局部有限性

对有限顶点集 $S\subset\mathbb Z^d$，记

- $E(S)=\{xy\in E:x,y\in S\}$ 为两个端点都在 $S$ 内的边
- $\partial_E S=\{xy\in E:x\in S,\ y\notin S\}$ 为恰有一个端点在 $S$ 中的边
- $C_S(u)$ 为只使用 $E(S)$ 中的开放边得到的 $u$ 的开放簇

**区域 Markov 性（有限形式）**

若 $C\subset S$ 有限且 $u\in C$，则事件 $\{C_S(u)=C\}$ 只依赖 $E(C)$ 中的边以及从 $C$ 指向 $S\setminus C$ 的边

- 先揭示簇，再看外面

  

### 2. Simon–Lieb 不等式

设 $S$ 有限，$u\in S$ 且 $T\cap S=\varnothing$，则

$$
\boxed{
\mathbb P_p(u\leftrightarrow T)
\le
p\sum_{\substack{xy\in\partial_E S\\x\in S,\ y\notin S}}
\mathbb P_p(u\overset{S}{\longleftrightarrow} x)\,
\mathbb P_p(y\leftrightarrow T)
}
$$

这里 $u\overset{S}{\longleftrightarrow} x$ 表示存在完全位于 $S$ 中的开放路径

**证明**

先暴露 $C=C_S(u)$。若 $u\leftrightarrow T$，取一条从 $u$ 到 $T$ 的自避开放路径

考察最后一次离开 $C$ 时所经过的边 $xy$，其中 $x\in C$

$\{C_S(u)=C\}$ 时，从 $C$ 到 $S\setminus C$ 的边全关闭，故必有 $y\notin S$ 即 $xy\in\partial_E S$

路径从 $y$ 到 $T$ 的剩余部分不再进入 $C$

事件 $\{C_S(u)=C\}$，$xy$ 开放，$y$ 在 $V\setminus C$ 中连到 $T$，查看的边集互不重叠，故概率可以相乘

把“路径避开 $C$”的限制删去（这只会增大右侧概率），得
$$
\mathbb P_p(u\leftrightarrow T)
\le
p\sum_{\substack{xy\in\partial_E S\\x\in S,\ y\notin S}}
\mathbb P_p(y\leftrightarrow T)
\sum_{C\supseteq\{u,x\}}\mathbb P_p(C_S(u)=C)
$$
而 $x\in C_S(u) \iff u\overset{S}{\longleftrightarrow} x$，故内层和为 $\mathbb P_p(u\overset{S}{\longleftrightarrow} x)$，证毕



## 4.2 边界通量 $\varphi_p(S)$

### 1. 首次出口的期望数目

对有限集 $S\subset\mathbb Z^d$，令 $\Delta S=\{xy\in E:x\in S,\ y\notin S\}$ 为**有向外边界**，并定义

$$
\varphi_p(S)
:=p\sum_{xy\in\Delta S}\mathbb P_p(0\overset{S}{\longleftrightarrow} x)
$$

$\varphi_p(S)$ 是从 $0$ 的簇穿出 $S$ 的开放边数的期望



### 2. 迭代引理

若存在包含 $0$ 的有限集 $S$ 使 $\varphi_p(S)<1$，则存在 $c=c(p,S)>0$，使

$$
\boxed{
\mathbb P_p(0\leftrightarrow\partial\Lambda_n)\le e^{-cn}
}
$$

**证明**

取 $L$ 使 $S\subset\Lambda_{L-1}$。一条从 $0$ 到 $\partial\Lambda_n$ 的开放路必须第一次经过某条边 $xy\in\Delta S$ 离开 $S$

在 $S$ 内从 $0$ 到 $x$、边 $xy$ 开放，再从 $y$ 到 $\partial\Lambda_n$ 可以选取不交的见证边集

用 BK 不等式和平移不变性，有
$$
\mathbb P_p(0\leftrightarrow\partial\Lambda_n)
\le
\varphi_p(S)\,
\mathbb P_p(0\leftrightarrow\partial\Lambda_{n-L})
$$

写 $f(n)=\mathbb P_p(0\leftrightarrow\partial\Lambda_n)$、$a=\varphi_p(S)<1$，上式就是

$$
f(n)\le a\,f(n-L)
$$

迭代 $k=\lfloor n/L\rfloor$ 次并用 $f\le1$，得到

$$
f(n)\le a^k
\le a^{-1}\exp\left(-\frac{|\log a|}{L}n\right)
$$

并把前面的常数并入指数即可

**注**：必须使用 BK 而非独立性：内外段事件通常不独立；但沿一条自避见证路取首次出口后，可以让两段的见证边集不交



### 3. 同一判据给出簇体积的指数尾

若某个有限集 $S\ni0$ 满足 $\varphi_p(S)<1$，则存在 $c>0$，使

$$
\boxed{
\mathbb P_p(|C(0)|\ge n)\le e^{-cn},\qquad n\ge1
}
$$

> 证明这里不给出

定义

$$
\widetilde p_c
:=\sup\{p\in[0,1]:\text{存在有限 }S\ni0\text{ 使 }\varphi_p(S)<1\}
$$

若 $p<\widetilde p_c$，$0$ 不到达无穷远，所以 $\widetilde p_c\le p_c$



## 4.3 一个精确微分恒等式

### 1. 不连到边界的随机顶点集

固定 $n$，对配置 $\omega$ ，令

$$
\mathcal S_n(\omega)
=\{x\in\Lambda_n:x\not\leftrightarrow\partial\Lambda_n\}
$$

关于 $\mathcal S_n$ 的期望只是有限种的求和

$$
\mathbb E_p[F(\mathcal S_n)]
=\sum_{S\subseteq\Lambda_n}F(S)\,
\mathbb P_p(\mathcal S_n=S)
$$



### 2. 精确微分恒等式

对 $p \in (0,1)$，
$$
\boxed{\theta_n'(p)=\frac{1}{p(1-p)}\mathbb E_p[\varphi_p(\mathcal S_n)]}
$$
**证明**

由 Russo 公式，

$$
\theta_n'(p)=\sum_e\mathbb P_p(e\text{ 对 }\{0\leftrightarrow\partial\Lambda_n\}\text{ pivotal})
$$

一条**闭合**的边 $xy$ 是 pivotal 的，当且仅当 $xy \in \Delta S$ 且 $0\overset{S}{\longleftrightarrow} x$（条件于 $\mathcal S = S$）

在 "$e$ pivotal" 的事件上，$e$ 自身状态与其余边独立，故

$$
\mathbb P_p(e\text{ 闭合且 pivotal})
=(1-p)\mathbb P_p(e\text{ pivotal})
$$

事件 $\{0\overset{\mathcal S}{\longleftrightarrow}x\}$ 只看两个端点都在 $S$ 中的边，而 $\{\mathcal S=S\}$ 由其余边决定

有独立性，故
$$
\theta_n'(p)
=\frac{1}{1-p}
\sum_{S}
\sum_{xy\in\Delta S}
\mathbb P_p(\mathcal S=S)
\mathbb P_p(0\overset{S}{\longleftrightarrow} x)
=\frac{1}{p(1-p)}\mathbb E_p[\varphi_p(\mathcal S_n)]
$$



## 4.4 Sharpness 定理

**Duminil-Copin-Tassion 定理**

- 若 $p<p_c$，则存在 $c(p)>0$，使
  $$
  \boxed{
  \mathbb P_p(0\leftrightarrow\partial\Lambda_n)
  \le e^{-c(p)n}
  }
  $$
  
- 若 $p>p_c$，则
  $$
  \boxed{
  \theta(p)
  \ge\frac{p-p_c}{p(1-p_c)}
  \ge c_d(p-p_c)}
  $$

**证明**

若 $p > \widetilde p_c$，则对每个有限 $S\ni0$ 都有 $\varphi_p(S) \geq 1$，若 $0\notin S$ 则 $\varphi_p(S)=0$

对每份配置，

$$
\varphi_p(\mathcal S_n(\omega))
\ge
\mathbf 1_{\{0\in\mathcal S_n(\omega)\}}
=
1-\mathbf 1_{\{0\leftrightarrow\partial\Lambda_n\}}
$$

取期望得

$$
\mathbb E_p[\varphi_p(\mathcal S_n)]\ge1-\theta_n(p)
$$

代入精确微分恒等式

$$
\theta_n'(p)
\ge\frac{1-\theta_n(p)}{p(1-p)}
$$

也就是

$$
\frac{d}{dp}\log\frac{1}{1-\theta_n(p)}
\ge
\frac{d}{dp}\log\frac{p}{1-p}
$$

固定 $\widetilde p_c<a<p$，在有限参数区间 $[a,p]$ 上积分，得到

$$
\log\frac{1-\theta_n(a)}{1-\theta_n(p)}
\ge
\log\frac{p(1-a)}{a(1-p)}
$$

即

$$
\frac{1-\theta_n(a)}{1-\theta_n(p)}
\ge
\frac{p(1-a)}{a(1-p)}
$$

由于 $1-\theta_n(a)\le1$，整理得

$$
\theta_n(p)\ge\frac{p-a}{p(1-a)}
$$

现在先令 $n\to\infty$，使 $\theta_n(p)\downarrow\theta(p)$，再令 $a\downarrow\widetilde p_c$，得到

$$
\theta(p)
\ge
\frac{p-\widetilde p_c}{p(1-\widetilde p_c)}
>0
$$

故 $p_c\le\widetilde p_c$。结合前一节，

$$
\boxed{p_c=\widetilde p_c}
$$

对任意 $p>p_c=\widetilde p_c$，上式还给出 $c_d>0$ 使

$$
\theta(p)\ge\frac{p-p_c}{p(1-p_c)}
\ge c_d(p-p_c)
$$

**推论：簇体积指数衰减**

若 $p<p_c$，则存在 $c'(p)>0$，使

$$
\mathbb P_p(|C(0)|\ge n)\le e^{-c'(p)n}
$$

特别地，

$$
\chi(p)=\mathbb E_p|C(0)|<\infty
$$

> 证明这里不给出
>
