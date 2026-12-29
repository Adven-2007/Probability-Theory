# 第二讲 相关不等式、pivotal 与 Russo 不等式

## 2.1 随机变量、期望与协方差

### 1. 随机变量与期望

**随机变量**是配置的实值函数 $f:\Omega\to\mathbb R$，有限样本空间上的期望为
$$
\mathbb E_p[f]=\sum_{\omega\in\Omega}f(\omega)\mathbb P_p(\{\omega\})
$$

期望具有线性性，不要求随机变量独立，对有限和

$$
\mathbb E_p\left[\sum_iX_i\right]=\sum_i\mathbb E_p[X_i]
$$

特别地，若 $N=\sum_e\mathbf1_{B_e}$ 计数满足性质 $B_e$ 的边，则

$$
\boxed{\mathbb E_p[N]=\sum_e\mathbb P_p(B_e)}
$$

对非负随机变量的可数和，也可由单调收敛交换求和与期望，结果允许为 $+\infty$



### 2. 协方差与正相关

对有界随机变量 $f,g$，**协方差**定义为

$$
\operatorname{Cov}_p(f,g)
=\mathbb E_p[fg]-\mathbb E_p[f]\mathbb E_p[g]
$$

独立时协方差为零（反之一般不成立）

对事件 $A,B$

$$
\operatorname{Cov}_p(\mathbf1_A,\mathbf1_B)
=\mathbb P_p(A\cap B)-\mathbb P_p(A)\mathbb P_p(B)
$$

若该值非负，称 $A,B$ **正相关**



## 2.2 Harris–FKG 不等式

### 1. 递增函数

函数 $f$ 称为**递增函数**，如果

$$
\omega\le\eta\implies f(\omega)\le f(\eta)
$$

其中 $\omega\le\eta$ 表示 $\omega$ 中开放的边在 $\eta$ 中仍然开放



### 2. Harris–FKG 不等式及其证明

假设每条边独立地以概率 \(p\) 开放（Bernoulli 乘积测度），若 $f,g$ 是有界递增函数，则
$$
\boxed{\mathbb E_p[fg]\ge\mathbb E_p[f]\mathbb E_p[g]}
$$

若 $A,B$ 是递增事件，取 $f=\mathbf1_A,\:g=\mathbf1_B$，由 $\mathbf1_A\mathbf1_B=\mathbf1_{A\cap B}$ 得到

$$
\boxed{\mathbb P_p(A\cap B)\ge\mathbb P_p(A)\mathbb P_p(B)}
$$

当 $\mathbb P_p(B)>0$ 时，等价地有 $\mathbb P_p(A\mid B)\ge\mathbb P_p(A)$



**证明**

**1. 单个 Bernoulli 坐标**

设 $Y\sim\operatorname{Bernoulli}(p)$，记 $f_i=f(i)$、$g_i=g(i)$，则

$$
\mathbb E[fg]-\mathbb E[f]\mathbb E[g]
=p(1-p)(f_1-f_0)(g_1-g_0)\ge0
$$

最后一步使用 $f,g$ 的递增性

**2. 从 $n-1$ 个坐标到 $n$ 个坐标**

记前 $n-1$ 个坐标为 $X$，最后一个为 $Y$。固定 $X=x$，定义

$$
\bar f(x)=(1-p)f(x,0)+pf(x,1),\qquad
\bar g(x)=(1-p)g(x,0)+pg(x,1)
$$

独立性保证给定 $X=x$ 后，$Y$ 仍服从 Bernoulli$(p)$，因此上述表达式就是对最后一个坐标取平均

先用单坐标结论，再对 $X$ 取平均，得到

$$
\mathbb E_{X,Y}[fg]\ge\mathbb E_X[\bar f\bar g]
$$

$\bar f,\bar g$ 对前 $n-1$ 个坐标仍递增，由归纳假设

$$
\mathbb E_X[\bar f\bar g]
\ge\mathbb E_X[\bar f]\mathbb E_X[\bar g]
=\mathbb E[f]\mathbb E[g]
$$

最后一步使用 “先对 $Y$ 取平均，再对 $X$ 取平均，等于对全部坐标取平均”

注：无限坐标情形可通过有限坐标的递增函数逼近推广。通常先在有限盒中证明，再取极限



### 3. 递减事件与平方根技巧

- 两个递减事件同样满足 FKG
- 一个递增事件与一个递减事件满足反向不等式

**平方根技巧**：若 $A_1,\ldots,A_k$ 是递增事件，且

$$
\mathbb P_p\left(\bigcup_{i=1}^kA_i\right)\ge1-\varepsilon
$$

则至少存在一个 $i$，使

$$
\mathbb P_p(A_i)\ge1-\varepsilon^{1/k}
$$

特别地，若各事件因对称性而等概率，则每个事件都满足此下界

> **证明**
>
> 对递减事件 $A_i^c$ 反复使用 FKG，得到
>
> $$
> \varepsilon\ge\mathbb P_p\left(\bigcap_{i=1}^kA_i^c\right)
> \ge\prod_{i=1}^k\mathbb P_p(A_i^c)
> $$
>
> 因此至少一个 $\mathbb P_p(A_i^c) \leq \varepsilon^{1/k}$，即得结论



## 2.3 不交发生与 BK 不等式

### 1. 见证与不交发生

在配置 $\omega$ 中，如果只保留边集 \(K\) 上各条边的状态，无论其他边如何开闭，事件 \(A\) 都一定发生，就称 \(K\) 上的状态是 \(A\) 的一个**见证**

例如，对 $A=\{0\leftrightarrow x\}$，一条从 $0$ 到 $x$ 的开放路径就是一个见证

若在配置 $\omega$ 中，存在边集 $K,L$，满足

- $K\cap L=\varnothing$
- $K$ 上的状态保证 $A$ 发生
- $L$ 上的状态保证 $B$ 发生

则称 $A,B$ **不交发生**，记为 $\omega\in A\circ B$

$A\circ B$ 是存在这种不交见证对的配置组成的事件，见证可随配置变化

对于连通事件，不交发生意味着存在边不交的开放见证路径（允许共享顶点）

必有
$$
A\circ B\subseteq A\cap B
$$

反向包含一般不成立



### 2. BK 不等式

**定理**：若 $A,B$ 是依赖有限边集的递增事件，则
$$
\boxed{\mathbb P_p(A\circ B)\le\mathbb P_p(A)\mathbb P_p(B)}
$$

注：讲义不证明此定理，见证不交不等于事件本身独立

结合 FKG，有

$$
\mathbb P_p(A\circ B)
\le\mathbb P_p(A)\mathbb P_p(B)
\le\mathbb P_p(A\cap B)
$$



## 2.4 Pivotal 边与 Russo 公式

### 1. Pivotal 与 influence

设事件 $A$ 只依赖有限边集 $E_0$。记 $\omega^{e,1}$、$\omega^{e,0}$ 为保持其他边状态不变，分别强制将 $e$ 开放、关闭后的配置

若

$$
\mathbf1_A(\omega^{e,1})\ne\mathbf1_A(\omega^{e,0})
$$

称 $e$ 对事件 $A$ 是 **pivotal（关键的）**

对于递增事件，等价于

$$
\mathbf1_A(\omega^{e,1})=1,\qquad
\mathbf1_A(\omega^{e,0})=0
$$

是否 pivotal 只由当前其他边的状态决定，与 $e$ 当前实际开放还是关闭无关

边 $e$ 的**影响量（influence）**定义为

$$
\operatorname{Inf}_e^p(A)=\mathbb P_p(e\text{ 对 }A\text{ pivotal})
$$

例：两条串联边的两端连通事件中，第一条边 pivotal 当且仅当第二条边开放，所以每条边的 pivotal 概率为 $p$



### 2. Margulis–Russo 公式

若 $A$ 是依赖有限边集 $E_0$ 的递增事件，则对 $0<p<1$，

$$
\boxed{
\frac{d}{dp}\mathbb P_p(A)
=\sum_{e\in E_0}\mathbb P_p(e\text{ pivotal})
=\mathbb E_p[N_A]
}
$$

其中 $N_A$ 为对 $A$ pivotal 的边数

**证明**

**1. 每条边使用独立参数**

设 $E_0=\{e_1,\ldots,e_m\}$，令各边独立地以概率 $p_i$ 开放，记

$$
F(p_1,\ldots,p_m)=\mathbb P_{p_1,\ldots,p_m}(A)
$$

固定其他参数，把除 $e_i$ 以外的配置记为 $\eta$，定义

$$
a_i=\mathbb E_{-i}[\mathbf1_A(\eta^{e_i,1})],\qquad
b_i=\mathbb E_{-i}[\mathbf1_A(\eta^{e_i,0})]
$$

这里 $\mathbb E_{-i}$ 只对其他边取期望，故 $a_i,b_i$ 均与 $p_i$ 无关

按 $e_i$ 的状态分类，有
$$
F=p_i a_i+(1-p_i)b_i
$$

**2. 单边偏导等于 pivotal 概率**

$$
\frac{\partial F}{\partial p_i}
=a_i-b_i
=\mathbb E_{-i}\left[
\mathbf1_A(\eta^{e_i,1})-\mathbf1_A(\eta^{e_i,0})
\right]
$$

由于 $A$ 递增，括号中的差在 $e_i$ pivotal 时为 $1$，否则为 $0$，因此

$$
\frac{\partial F}{\partial p_i}
=\mathbb P_{p_1,\ldots,p_m}(e_i\text{ pivotal})
$$

**3. 所有参数同时变化**

令 $p_1=\cdots=p_m=p$，由链式法则，

$$
\frac{d}{dp}\mathbb P_p(A)
=\frac{d}{dp}F(p,\ldots,p)
=\sum_{i=1}^m\frac{\partial F}{\partial p_i}(p,\ldots,p)
=\sum_{i=1}^m\mathbb P_p(e_i\text{ pivotal})
$$

再由期望线性性，右侧等于 $\mathbb E_p[N_A]$



例：两条并联边的连通事件满足
$$
\mathbb P_p(A)=1-(1-p)^2,\qquad
\frac{d}{dp}\mathbb P_p(A)=2(1-p)
$$

每条边 pivotal 当且仅当另一条边关闭，故 pivotal 概率之和也为 $2(1-p)$



## 2.5 平移遍历性

### 1. 两种平移不变性

记 \(\tau_x\omega\) 为将配置 \(\omega\) 整体平移 \(x\) 后得到的配置

对事件 \(A\)，定义 \(\tau_xA=\{\tau_x\omega:\omega\in A\}\)，即把 \(A\) 中的所有配置都平移 \(x\) 后得到的事件

**测度平移不变**：对任意可测事件 $A$ 和平移 $x$，
$$
\mathbb P_p(\tau_xA)=\mathbb P_p(A)
$$

即同样的条件换到不同位置，发生概率不变。Bernoulli 渗流测度具有这一性质

**事件平移不变**：对任意平移 $x$，

$$
\tau_xA=A
$$

即把配置整体平移后，事件是否发生不变

- “整张图上存在无限开放簇” 是平移不变事件
- “原点属于无限开放簇” 一般不是平移不变事件



### 2. 平移遍历性定理

在 $\mathbb Z^d$ 的 Bernoulli 渗流中，任意可测的平移不变事件 $A$ 满足
$$
\boxed{\mathbb P_p(A)\in\{0,1\}}
$$

这一性质称为平移作用下的**遍历性**

**证明**

以下简记 $\mathbb P=\mathbb P_p$

**1. 有限坐标逼近与远距离独立性**

给定 $\varepsilon>0$，由乘积空间的有限坐标逼近性质，存在只依赖有限条边的事件 $B$，使

$$
\mathbb P(A\triangle B)<\varepsilon
$$

取平移 $x$ 足够远，使 $B$ 与 $C:=\tau_xB$ 使用不相交的边集

由边状态独立及测度平移不变性，有
$$
\mathbb P(B\cap C)=\mathbb P(B)\mathbb P(C)=\mathbb P(B)^2
$$

又因 $A=\tau_xA$，

$$
\mathbb P(A\triangle C)
=\mathbb P(\tau_x(A\triangle B))
=\mathbb P(A\triangle B)<\varepsilon
$$

**2. 控制交集逼近的误差**

由于公共部分在概率相减时抵消，

$$
\begin{aligned}
|\mathbb P(E)-\mathbb P(F)|
&=|\mathbb P(E\setminus F)-\mathbb P(F\setminus E)|\\
&\le\mathbb P(E\setminus F)+\mathbb P(F\setminus E)\\
&=\mathbb P(E\triangle F)
\end{aligned}
$$

由于

$$
A\triangle(B\cap C)
\subseteq(A\triangle B)\cup(A\triangle C)
$$

由上述不等式及并合界，有

$$
\begin{aligned}
|\mathbb P(A)-\mathbb P(B)^2|
&=|\mathbb P(A)-\mathbb P(B\cap C)|\\
&\le\mathbb P\bigl(A\triangle(B\cap C)\bigr)\\
&\le\mathbb P\bigl((A\triangle B)\cup(A\triangle C)\bigr)\\
&\le\mathbb P(A\triangle B)+\mathbb P(A\triangle C)\\
&<2\varepsilon
\end{aligned}
$$
**3. 得到 $\mathbb P(A)=\mathbb P(A)^2$**

由 $|\mathbb P(A)-\mathbb P(B)|<\varepsilon$，有

$$
|\mathbb P(B)^2-\mathbb P(A)^2|
=|\mathbb P(B)-\mathbb P(A)|\,[\mathbb P(B)+\mathbb P(A)]
\le2\varepsilon
$$

以 $\mathbb P(B)^2$ 为中间项，

$$
\begin{aligned}
|\mathbb P(A)-\mathbb P(A)^2|
&\le|\mathbb P(A)-\mathbb P(B)^2|
+|\mathbb P(B)^2-\mathbb P(A)^2|\\
&\le4\varepsilon
\end{aligned}
$$

令 $\varepsilon\downarrow0$，得到 $\mathbb P(A)=\mathbb P(A)^2$，故 $\mathbb P(A)\in\{0,1\}$

注：平移不变性本身不保证遍历性，还需使用 Bernoulli 乘积测度的独立性

例：“整张图上存在无限开放簇”一旦有正概率，就必以概率 $1$ 发生。但这不要求原点属于无限簇的概率 $\theta(p)$ 等于 $1$ 
