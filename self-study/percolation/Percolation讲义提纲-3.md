# 第三讲 无限簇的唯一性

## 3.1 无限簇数目

以下考虑 $\mathbb Z^d$（$d\ge2$）上的 Bernoulli 边渗流，设 $0<p<1$

### 1. 无限簇数目与遍历性

记

$$
N(\omega)\in\{0,1,2,\ldots,\infty\}
$$

为配置 $\omega$ 中无限开放簇的数量

对每个 $k\in\{0,1,2,\ldots,\infty\}$，事件 $\{N=k\}$ 平移不变，由遍历性，

$$
\mathbb P_p(N=k)\in\{0,1\}
$$

这些事件构成样本空间的可数划分，总概率为 $1$，故恰好一个取值的概率为 $1$

$$
\boxed{N\text{ 几乎必然等于某个确定值}}
$$

该确定值可以随参数 $p$ 改变



### 2. 有限局部修改与有限能量

**有限局部修改引理**：设 $\mathbb P_p(A)>0$，$F\subseteq E$ 为有限边集。任意选定状态 $\zeta\in\{0,1\}^F$，将 $A$ 中每份配置在 $F$ 上的状态都改为 $\zeta$，其他边不变，所得事件 $A'$ 仍满足

$$
\boxed{\mathbb P_p(A')>0}
$$

这里 $A$ 是配置的集合，$F$ 是准备修改的边集。$A$ 可以同时依赖 $F$ 内外的边，修改后的配置不要求仍属于 $A$

> **证明**
>
> 按 $F$ 上原有的状态划分 $A$：
>
> $$
> A=\bigcup_{\xi\in\{0,1\}^F}A_\xi,\qquad
> A_\xi=\{\omega\in A:\omega_F=\xi\}
> $$
>
> 这是有限个互不相交事件的并，因此至少一个 $A_\xi$ 有正概率
>
> 令 $D_\xi$ 为所有能与内部状态 $\xi$ 组合成 $A$ 中配置的外部状态，即
>
> $$
> A_\xi=\{\omega_F=\xi\}\cap\{\omega_{E\setminus F}\in D_\xi\}
> $$
>
> 由内外边集独立，
>
> $$
> 0<\mathbb P_p(A_\xi)
> =\mathbb P_p(\omega_F=\xi)\,
> \mathbb P_p(\omega_{E\setminus F}\in D_\xi)
> $$
>
> 因此外部事件有正概率
>
> 将内部状态改为 $\zeta$ 后，所得集合包含于 $A'$，所以
> $$
> \mathbb P_p(A')\ge
> \mathbb P_p(\omega_F=\zeta)\,
> \mathbb P_p(\omega_{E\setminus F}\in D_\xi)>0
> $$
>
> 这保证任意指定内部状态都有正概率

有限能量性质：给定其他所有边的状态，每条边仍有正概率开放或关闭，其他边不会把它的状态完全决定（Bernoulli 渗流中，该条件概率恒为 $p$）



### 3. 排除有限多个且多于一个的无限簇

**引理**：固定 $p$ 后，$N$ 几乎必然为 $0$、$1$ 或 $\infty$ 中的一个

> **证明**
>
> 已知 $N$ 几乎必然为常数。反设 $\mathbb P_p(N=k)=1$，其中 $2\le k<\infty$
>
> 令 $B_n$ 为 $N=k$ 且 $\Lambda_n$ 同时接触全部 $k$ 个无限簇的事件。由于每个无限簇都包含某个顶点，
>
> $$
> B_n\uparrow\{N=k\},\qquad \mathbb P_p(B_n)\uparrow1
> $$
>
> 固定满足 $\mathbb P_p(B_n)>0$ 的 $n$，将盒内所有边打开。盒子内部连通，故原来的 $k$ 个无限簇全部合并
>
> 只打开边不会拆散原有无限簇；修改有限条边不会产生新的无限簇，因此修改后恰有一个无限簇
>
> 由有限局部修改引理，$\mathbb P_p(N=1)>0$，与 $N=k,\;a.s.$ 矛盾



## 3.2 Burton–Keane 定理

### 1. 三分叉点

若顶点 $v$ 属于无限开放簇，且删除 $v$ 及其相接的开放边后，该簇分裂出至少三个无限连通分支，则称 $v$ 为**三分叉点（trifurcation）**

不仅要求存在三个通向无穷远的方向，还要求删除 $v$ 后它们不能通过其他开放路径重新连接



### 2. 计数引理：从有限树到边界上界

记 $T_n$ 为 $\Lambda_n$ 中三分叉点的数量，$\partial\Lambda_n$ 为内顶点边界，则对每份配置，

$$
\boxed{T_n\le2d\,|\partial\Lambda_n|}
$$

**证明**

**1. 有限树的分叉点计数**

设有限树有 $M\ge2$ 个顶点、$L$ 个叶子、$B$ 个度数至少为 $3$ 的顶点

由树的图性质，树有 $M-1$ 条边，由握手公式
$$
2(M-1)=\sum_v\deg(v)
\ge L+3B+2(M-L-B)
$$

整理得

$$
B\le L-2
$$

**2. 将开放簇的分叉关系整理成树**

固定一个含有盒内三分叉点的开放簇 $H$，令 $S=\{v\in H\cap\Lambda_n: v\text{ 是三分叉点 }\}$，并记 $H\setminus S$ 的无限连通分支数为 $k$

将 $H\setminus S$ 的各连通分支缩成点，保留 $S$ 中的顶点与连接关系，并标记对应无限分支的 $k$ 个点，得到有限连通辅助图

每个 $v\in S$ 都将至少三组标记点隔开，再删除其余有限个点后，各自仍有无限分支

取辅助图的一棵生成树，再逐步删除未标记的叶子,最终所有叶子均为标记点，而每个 $v\in S$ 仍须连接至少三个含标记点的方向，故度数至少为 $3$。由有限树计数，

$$
|S|\le B\le L-2\le k-2
$$

**3. 用出口边控制无限分支数**

$H\setminus S$ 的每个无限分支都与 $S$ 相接，且必须伸出有限盒子，因此可为它选择一条从盒内通向盒外的开放边

不同分支对应不同出口边，因此对所有 $H$ 求和，

$$
T_n\le\text{盒子的出口边总数}\le2d\,|\partial\Lambda_n|
$$

最后一步使用每个边界顶点至多连接 $2d$ 条边

注：讲义采用更紧的边界计数。这里使用由出口边直接得到的较粗上界，足以证明唯一性



### 3. Burton–Keane 唯一性定理

**定理**：在 $\mathbb Z^d$ 的 Bernoulli 边渗流中，无限开放簇几乎必然至多有一个，即
$$
\boxed{\mathbb P_p(N\in\{0,1\})=1}
$$

**证明**

**1. 反设有无穷多个无限簇，制造三分叉点**

只需排除 $N=\infty$。反设 $\mathbb P_p(N=\infty)=1$，则某个有限盒子以正概率接触至少三个不同的无限簇

从这三个簇中各选一条经过盒子的无限自避开放路径，以其最后离开盒子的边为出口，三个出口在盒外分别通向互不连通的无限分支

出口组合只有有限种，可固定一组仍对应正概率事件的三个出口，再作如下有限修改：

- 保留并打开三个出口边，关闭其他跨边界边
- 盒内打开一棵连接三个出口内端点的最小树，关闭其他盒内边
- 盒外其他边保持不变

该树连同三个出口产生一个三分叉点

由有限局部修改，盒内出现三分叉点的事件有正概率。又盒内顶点有限，所以至少一个固定顶点 $v$ 成为三分叉点的概率为正

由原 Bernoulli 测度的平移不变性，各顶点成为三分叉点的概率相同，记为

$$
a=\mathbb P_p(0\text{ 是三分叉点})>0
$$

**2. 期望按体积增长**
$$
T_n=\sum_{v\in\Lambda_n}\mathbf1_{\{v\text{ 是三分叉点}\}}
$$

由期望线性性及平移不变性，

$$
\mathbb E_p[T_n]=\sum_{v\in\Lambda_n}a=a|\Lambda_n|
$$

**3. 几何计数给出边界上界**

由引理，

$$
a|\Lambda_n|=\mathbb E_p[T_n]\le2d\,|\partial\Lambda_n|
$$

由于 $|\Lambda_n|\asymp n^d$、$|\partial\Lambda_n|\asymp n^{d-1}$，

$$
a\le2d\frac{|\partial\Lambda_n|}{|\Lambda_n|}\longrightarrow0
$$

与 $a >0$ 矛盾，因此 $N\ne\infty$，进而 $N\in\{0,1\}\;a.s.$ 



### 4. Amenability

若无限、连通、局部有限的传递图存在有限非空顶点集 $F_n$，满足

$$
\frac{|\partial F_n|}{|F_n|}\longrightarrow0
$$

则称图是 **amenable**，这样的集合序列 $\{F_n\}$ 称为 **Følner 序列**

Burton–Keane 论证可推广到情形：有限能量用于制造分叉点，传递性用于得到相同的分叉概率，边界与体积之比趋于零用于产生矛盾

- $\mathbb Z^d$ 是 amenable，无限开放簇几乎必然至多一个

- $D$-正则树（$D\ge3$）不是 amenable，边界与体积同阶，不能产生上述矛盾

  当 $1/(D-1)<p<1$ 时几乎必然有无穷多个无限簇



## 3.3 渗流概率的连续性

本节在 $\mathbb Z^d$（$d\ge2$）上讨论，记

$$
\theta(p)=\mathbb P_p(0\leftrightarrow\infty),\qquad
\theta_n(p)=\mathbb P_p(0\leftrightarrow\partial\Lambda_n)
$$

**定理**：$\theta$ 在 $[0,1]\setminus\{p_c\}$ 上连续，并在 $p_c$ 右连续



### 1. 右连续性：有限盒逼近

**证明**

$\theta_n(p)$ 由有限条边决定，是关于 $p$ 的多项式，因此连续，且
$$
\theta_n(p)\downarrow\theta(p)
$$

固定 $p_0<1$。由单调性，对 $p>p_0$，
$$
\theta(p_0)\le\theta(p)\le\theta_n(p)
$$
固定 $n$，先令 $p\downarrow p_0$，利用 $\theta_n$ 连续，得到
$$
\theta(p_0)\le\lim_{p\downarrow p_0}\theta(p)\le\theta_n(p_0)
$$
再令 $n\to\infty$，右侧趋于 $\theta(p_0)$，故
$$
\boxed{\lim_{p\downarrow p_0}\theta(p)=\theta(p_0)}
$$
注：这一部分只使用有限盒概率的连续性及参数单调性，不使用无限簇唯一性



### 2. 超临界区左连续性：连接到较小参数的无限簇

**证明**

**1. 在同一个标准单调耦合中比较配置**

固定 $p_c<p_0\le1$，选取 $p_c<p_1<p_0$，用同一批独立均匀随机变量定义

$$
\omega_p(e)=\mathbf1_{\{U_e\le p\}}
$$

参数 $p_1,p_0$ 下均几乎必然存在唯一无限簇：存在性由 $\theta(p)>0$ 和遍历性得到，唯一性由 Burton–Keane 定理得到

由 $\omega_{p_1}\le\omega_{p_0}$ 及唯一性，

$$
C_\infty(p_1)\subseteq C_\infty(p_0)
$$

**2. 用有限路径连接到已有的无限簇**

若 $0\in C_\infty(p_0)$，任选 $v\in C_\infty(p_1)$，因为 $0,v$ 属于同一个 $p_0$-开放簇，存在一条有限的 $p_0$-开放路径 $\gamma$ 连接二者

对固定的 $p_0$，由边集可数，

$$
\mathbb P(\exists e:U_e=p_0)
\le\sum_{e\in E}\mathbb P(U_e=p_0)=0
$$

因此几乎必然所有边都满足 $U_e\ne p_0$。路径 $\gamma$ 上的边又满足 $U_e\le p_0$，故均有 $U_e<p_0$

路径有限，因此

$$
M:=\max_{e\in\gamma}U_e<p_0
$$

若路径长度为零，取 $M=0$

选择参数 $t$ 满足
$$
\max\{p_1,M\}<t<p_0
$$

则 $\gamma$ 在 $t$ 时仍开放，$C_\infty(p_1)$ 中的边也仍开放，所以原点在参数 $t<p_0$ 时已经连到无穷远

**3. 对事件取递增极限**

取确定序列 $p_j\uparrow p_0$，其中 $p_j<p_0$，记

$$
A(p)=\{0\text{ 在 }\omega_p\text{ 中连到无穷远}\}
$$

单调性给出 $\bigcup_jA(p_j)\subseteq A(p_0)$，反向包含由上一步几乎必然成立：对相应的 $t<p_0$，最终有 $p_j\ge t$

因此 $A(p_j)\uparrow A(p_0)$，由概率的从下连续性，

$$
\boxed{\theta(p_j)\uparrow\theta(p_0)}
$$



### 3. 临界点的区别

$p<p_c$ 时 $\theta(p)=0$，所以亚临界区连续，且

$$
\lim_{p\uparrow p_c}\theta(p)=0
$$

因此

$$
\theta\text{ 在 }p_c\text{ 左连续}\iff\theta(p_c)=0
$$

上述超临界左连续性证明不能用于 $p_c$，因为无法选取 $p_c<p_1<p_c$



## 3.4 一般传递图上的唯一性

以下考虑无限、连通、局部有限的顶点传递图上的 Bernoulli 边渗流

### 1. 无限簇数目的三种可能

固定参数 $p$，有

$$
\exists k\in\{0,1,\infty\},\qquad \mathbb P_p(N=k)=1
$$

- $N$ 几乎必然为常数：使用 Bernoulli 测度在自同构作用下的遍历性
- 排除有限的 $k\ge2$：使用有限局部修改，将所有无限簇在一个有限连通区域内合并
- 进一步排除 $N=\infty$：Burton–Keane 论证需要 amenability，即存在边界与体积之比趋于零的有限集合序列

前两个结论不需要 amenability，因此在非 amenable 传递图上也成立



### 2. 唯一性阈值

**唯一性阈值**定义为

$$
\boxed{p_u(G)=\inf\{p:\mathbb P_p(N=1)=1\}}
$$

$p_c$ 描述无限簇的出现，$p_u$ 描述无限簇的唯一性，且

$$
\boxed{p_c(G)\le p_u(G)\le1}
$$

例：

- $\mathbb Z^d$ 上，由 Burton–Keane 定理，$p_u=p_c$
- $D$-正则树上，$p_c=1/(D-1),\;p_u=1$，在 $p_c<p<1$ 时几乎必然有无穷多个无限簇



### 3. 混合性

在 $\mathbb Z^d$ 上表述，对任意可测事件 $A,B$

$$
\boxed{
\mathbb P_p(A\cap\tau_xB)
\longrightarrow\mathbb P_p(A)\mathbb P_p(B)
\qquad(\|x\|\to\infty)
}
$$

称为**混合性**，即相距越来越远的事件趋于独立

**证明**

以下简记 $\mathbb P=\mathbb P_p$

**1. 有限坐标逼近**

给定 $\varepsilon>0$，取依赖有限边集的事件 $A_0,B_0$，使

$$
\mathbb P(A\triangle A_0)<\varepsilon,\qquad
\mathbb P(B\triangle B_0)<\varepsilon
$$

当 $x$ 足够远时，$A_0$ 与 $\tau_xB_0$ 使用不相交的边集，由独立性及平移不变性，

$$
\mathbb P(A_0\cap\tau_xB_0)=\mathbb P(A_0)\mathbb P(B_0)
$$

**2. 控制交集误差**

由集合包含关系，

$$
(A\cap\tau_xB)\triangle(A_0\cap\tau_xB_0)
\subseteq(A\triangle A_0)\cup\tau_x(B\triangle B_0)
$$

所以

$$
\begin{aligned}
&|\mathbb P(A\cap\tau_xB)-\mathbb P(A_0\cap\tau_xB_0)|\\
&\quad\le\mathbb P\bigl((A\cap\tau_xB)\triangle(A_0\cap\tau_xB_0)\bigr)\\
&\quad\le\mathbb P(A\triangle A_0)+\mathbb P(\tau_x(B\triangle B_0))\\
&\quad<2\varepsilon
\end{aligned}
$$

**3. 控制乘积误差并合并**

添加中间项 $\mathbb P(A)\mathbb P(B_0)$，得到

$$
\begin{aligned}
&|\mathbb P(A_0)\mathbb P(B_0)-\mathbb P(A)\mathbb P(B)|\\
&\quad\le|\mathbb P(A_0)-\mathbb P(A)|\,\mathbb P(B_0)
+\mathbb P(A)\,|\mathbb P(B_0)-\mathbb P(B)|\\
&\quad\le\mathbb P(A\triangle A_0)+\mathbb P(B\triangle B_0)\\
&\quad<2\varepsilon
\end{aligned}
$$

结合有限事件的独立性及三角不等式，

$$
|\mathbb P(A\cap\tau_xB)-\mathbb P(A)\mathbb P(B)|<4\varepsilon
$$

$\varepsilon$ 任意，故结论成立



### 4. 混合性推出遍历性

若事件 $A$ 平移不变，则 $\tau_xA=A$。在混合性中取 $B=A$，

$$
\mathbb P_p(A)
=\mathbb P_p(A\cap\tau_xA)
\longrightarrow\mathbb P_p(A)^2
$$

因此 $\mathbb P_p(A)=\mathbb P_p(A)^2$，即

$$
\mathbb P_p(A)\in\{0,1\}
$$

一般传递图中，对自同构不变事件使用相同论证

特别地，$\{N=k\}$ 对自同构不变，因此可用于无限簇数目的判断



### 5. 唯一性单调性与 sprinkling

**定理**：若 $p<q$ 且 $\mathbb P_p(N=1)=1$，则
$$
\boxed{\mathbb P_q(N=1)=1}
$$

注：增加开放边会合并旧簇，但也可能将原来的有限簇连接成新的无限簇，所以结论不能仅由配置的单调性直接推出

**sprinkling（独立补开）**：取两个独立配置
$$
X\sim\mathbb P_p,\qquad Y\sim\mathbb P_\varepsilon
$$

令 $X\vee Y$ 中一条边开放，当且仅当该边在 $X,Y$ 中至少一个开放，则

$$
\mathbb P((X\vee Y)(e)=0)=(1-p)(1-\varepsilon)
$$

不同边的状态仍独立，故

$$
X\vee Y\sim\mathbb P_q,\qquad
q=1-(1-p)(1-\varepsilon)
$$

给定 $p<q<1$，取

$$
\varepsilon=\frac{q-p}{1-p}
$$

若探索后找到 $k$ 条可用于连接的不同边，且它们的 $Y$ 状态尚未被揭示、条件下仍独立 Bernoulli$(\varepsilon)$，则全部未被补开的概率为

$$
(1-\varepsilon)^k\longrightarrow0\qquad(k\to\infty)
$$

这就是 $p$–$q$ gluing 的核心：足够多的接触机会，使补开后仍不连接的概率很小

注：完整的论证不在此展开