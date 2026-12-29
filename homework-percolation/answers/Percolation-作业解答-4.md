# 渗流作业四解答

这一讲的主角是有限集合 $S$ 的**边界通量**

$$
\varphi_p(S)=p\sum_{(x,y)\in\Delta S}\mathbb P_p(0\leftrightarrow_S x).
$$

直观上，它数的是：先在 $S$ 内看 $0$ 的簇，再乘以它伸向 $S$ 外的开放候选出口的期望数。如果这个数小于 $1$，簇每多探索一层，平均留下的后代就少于一个，因而只能指数衰减。

约定 $0\notin S$ 时 $\varphi_p(S)=0$；$C_S(x)$ 表示只使用两端都在 $S$ 内的边时 $x$ 的开放簇。

## 第一题

设 $T_D$ 是 $D$-正则树，$D\ge3$，$o$ 是根，$B_n$ 是以 $o$ 为中心、半径为 $n$ 的球。

先看 $n=0$：此时 $B_0=\{o\}$，根有 $D$ 条边伸向球外，且从 $o$ 到它自己的连接概率为 $1$，所以

$$
\varphi_p(B_0)=Dp.
$$

当 $n\ge1$ 时，半径为 $n$ 的球面有 $D(D-1)^{n-1}$ 个顶点。每个球面顶点有一条边通向其父节点、有 $D-1$ 条边伸向球外。固定一个球面顶点 $x$，由树的唯一路径，

$$
\mathbb P_p(o\leftrightarrow_{B_n}x)=p^n.
$$

因此

$$
\begin{aligned}
\varphi_p(B_n)
&=p\,(D-1)\,D(D-1)^{n-1}p^n\\
&=Dp\,[(D-1)p]^n.
\end{aligned}
$$

这个公式对 $n=0$ 也成立。于是：

- 若 $p<1/(D-1)$，则 $[(D-1)p]^n\to0$，所以充分大的 $n$ 有 $\varphi_p(B_n)<1$；
- 若 $p\ge1/(D-1)$，则 $\varphi_p(B_n)$ 随 $n$ 不减，且已经
  $$
  \varphi_p(B_0)=Dp\ge\frac{D}{D-1}>1.
  $$

故所求集合为

$$
\boxed{\left\{p\in(0,1):p<\frac1{D-1}\right\}=(0,p_c(T_D)).}
$$

这说明：“临界参数”恰好就是边界通量不再缩小的位置。树没有平面性，但“后代期望小于 $1$”的判据仍然有效。

## 第二题

固定 $n\ge1$，记

$$
S_n=\{x\in\Lambda_n:x\not\leftrightarrow\partial\Lambda_n\},\qquad
N_n=\#\{\text{对 }\{0\leftrightarrow\partial\Lambda_n\}\text{ 而言闭合的 pivotal 边}\}.
$$

### (1)

把 $S_n=S$ 写成关于边状态的条件：

- 从 $S$ 指向 $\Lambda_n\setminus S$ 的边全部关闭；
- $S$ 外的每个点都能在 $S$ 外连到 $\partial\Lambda_n$。

这个条件只用到了那些“不全部落在 $S$ 内”的边，完全没有查看两端都在 $S$ 内的边。因此，在条件 $S_n=S$ 下，$S$ 内部的边仍是独立的 Bernoulli$(p)$ 变量。这正是“先暴露簇，再看外面”的有限形式：把内部和外部切开后，内部还没有被条件化。

### (2)

在 $S_n=S$ 上，$S$ 内的顶点都不连到边界，$S$ 外的顶点都连到边界。因此一条边 $e=(x,y)$ 是**闭合 pivotal 边**，当且仅当：

- 它从 $S$ 指向 $S$ 外（这类边在事件 $S_n=S$ 上必已关闭）；
- 且 $x$ 在 $S$ 内能从 $0$ 到达。

所以

$$
N_n=\sum_{(x,y)\in\Delta S}\mathbf 1_{\{0\leftrightarrow_S x\}}.
$$

取条件期望，利用 (1) 中内部边仍为参数 $p$ 的 Bernoulli 渗流：

$$
\mathbb E_p[N_n\mid S_n=S]
=\sum_{(x,y)\in\Delta S}\mathbb P_p(0\leftrightarrow_S x)
=\frac{\varphi_p(S)}{p}.
$$

故

$$
\boxed{\mathbb E_p[N_n\mid S_n]=\frac{\varphi_p(S_n)}{p}.}
$$

## 第三题

固定 $p<p_c$。由第四讲的 sharpness（等价地，由 $\varphi_p(S)<1$ 的分块迭代），存在 $c_p>0$ 使

$$
\mathbb P_p(|C(0)|\ge m)\le e^{-c_p m}\qquad(m\ge1).
$$

若盒子 $\Lambda_n$ 中的最大簇大小至少为 $m$，取该簇内一点 $x$。它在全图中的簇 $C(x)$ 至少有 $m$ 个顶点，而 $|C(x)|$ 与 $|C(0)|$ 同分布，因此

$$
\mathbb P_p(M_n\ge m)
\le |\Lambda_n|\,e^{-c_p m}
\le(2n+1)^d e^{-c_p m}.
$$

取 $m=C\log n$，其中 $C>d/c_p$，便有

$$
\mathbb P_p(M_n\ge C\log n)
\le (2n+1)^d n^{-c_p C}\longrightarrow0.
$$

## 第四题

回忆 sharpness 证明中的临界判据：对每个 $k\ge0$，

$$
\varphi_{p_c}(\Lambda_k)\ge1.
$$

固定 $k$，把 $\varphi_{p_c}(\Lambda_k)$ 的定义展开。每个 $x\in\partial\Lambda_k$ 从 $\Lambda_k$ 向外的边数至多为 $2d$，所以

$$
1\le\varphi_{p_c}(\Lambda_k)
\le2d\,p_c\sum_{x\in\partial\Lambda_k}\mathbb P_{p_c}(0\leftrightarrow_{\Lambda_k}x).
$$

因而每一层边界至少贡献

$$
\sum_{x\in\partial\Lambda_k}\mathbb P_{p_c}(0\leftrightarrow_{\Lambda_k}x)
\ge\frac1{2dp_c}.
$$

又因为 $\Lambda_k\subset\Lambda_n$（$k\le n$），在 $\Lambda_k$ 内连通必然导致在 $\Lambda_n$ 内连通：

$$
\mathbb P_{p_c}(0\leftrightarrow_{\Lambda_k}x)
\le
\mathbb P_{p_c}(0\leftrightarrow_{\Lambda_n}x).
$$

把盒子按层 $\partial\Lambda_0,\partial\Lambda_1,\ldots,\partial\Lambda_n$ 分解（约定 $\partial\Lambda_0=\{0\}$），并用期望的线性性：

$$
\begin{aligned}
\mathbb E_{p_c}|C_{\Lambda_n}(0)|
&=\sum_{k=0}^n\sum_{x\in\partial\Lambda_k}
\mathbb P_{p_c}(0\leftrightarrow_{\Lambda_n}x)\\
&\ge\sum_{k=0}^n\frac1{2dp_c}
=\frac{n+1}{2dp_c}.
\end{aligned}
$$

这正是要证的下界。其含义是：在临界点，每个尺度层至少还有常数个“可达候选”，所以簇的质量不能集中在少数几层。

## 第五题

设 $S\subset\mathbb Z^d$ 有限，$0\in S$，$\varphi_p(S)<1$。

### (1)

由 $\varphi_p(S)<1$ 和迭代引理，存在 $c>0$ 使
$$
\mathbb P_p(0\leftrightarrow\partial\Lambda_n)\le e^{-cn}.
$$
若 $x\in\partial\Lambda_n$，则 $0\leftrightarrow x$ 蕴含 $0\leftrightarrow\partial\Lambda_n$，故
$$
\begin{aligned}
\chi(p)
&=1+\sum_{n\ge1}\sum_{x\in\partial\Lambda_n}\mathbb P_p(0\leftrightarrow x)\\
&\le1+\sum_{n\ge1}|\partial\Lambda_n|e^{-cn}<\infty.
\end{aligned}
$$

### (2)

把 $C(0)$ 分成 $S$ 内的部分和通过出口进入 $S$ 外的部分。对每个 $(x,y)\in\Delta S$，令 $D(y)$ 为只使用 $S$ 外顶点的边时 $y$ 的开放簇。$D(y)$ 只依赖 $S$ 外的边，与 $S$ 内的簇及出口边独立，且 $|D(y)|\le |C(y)|$，所以 $\mathbb E_p|D(y)|\le\chi(p)$。把所有开放出口对应的 $D(y)$ 加起来（重复只会计多），得到

$$
\begin{aligned}
\chi(p)
&\le \mathbb E_p|C_S(0)|
 +\sum_{(x,y)\in\Delta S}
 \mathbb P_p(0\overset S\leftrightarrow x)\,p\,\mathbb E_p|D(y)|\\
&\le \mathbb E_p|C_S(0)|+\varphi_p(S)\chi(p).
\end{aligned}
$$

这里已经用了 (1) 的 $\chi(p)<\infty$，可以移项。于是

$$
\boxed{\chi(p)\le\frac{\mathbb E_p|C_S(0)|}{1-\varphi_p(S)}.}
$$

这条不等式的读法是：每离开 $S$ 一次，平均只剩 $\varphi_p(S)$ 份“后代”；把首次出发前在 $S$ 内能看到的全部质量乘以几何级数 $1+\varphi+\varphi^2+\cdots$，就得到上面这个界。

## 第六题（bonus）

固定 $p<p_c$，已知存在 $a>0$ 使

$$
\mathbb P_p(0\leftrightarrow\partial\Lambda_m)\le e^{-am}\qquad(m\ge1).
$$

还已知三点树分解给出 $\mathbb E_p|C(0)|^2\le\chi(p)^3$。

### (1)

若 $|C(0)|\ge n$，则这个连通集包含一个距离原点至少 $c_dn^{1/d}$ 的点（$d$ 维球的体积增长是 $r^d$）。因此

$$
\mathbb P_p(|C(0)|\ge n)
\le \mathbb P_p(0\leftrightarrow\partial\Lambda_{\lfloor c_dn^{1/d}\rfloor})
\le e^{-a\lfloor c_dn^{1/d}\rfloor}.
$$

增大常数以覆盖小 $n$，得

$$
\mathbb P_p(|C(0)|\ge n)\le Be^{-bn^{1/d}}.
$$

### (2)

由 Tonelli 定理，

$$
\begin{aligned}
\mathbb E_p|C(0)|^k
&=\sum_{x_1,\ldots,x_k}\mathbb P_p(0,x_1,\ldots,x_k\text{ 在同一开簇})\\
&=\sum_{m\ge1}m^k\mathbb P_p(|C(0)|=m)\\
&=\sum_{m\ge0}\bigl((m+1)^k-m^k\bigr)\mathbb P_p(|C(0)|\ge m+1)<\infty,
\end{aligned}
$$

最后一步用 (1)：stretched-exponential 尾比任何多项式都下降得快。

### (3)

把 $0,x_1,\ldots,x_k$ 看成一棵有限开放树的 $k+1$ 个叶子。删除不连接这些叶子的枝条、压缩所有二度顶点后，得到一棵叶子为 $0,x_1,\ldots,x_k$、其余顶点度数均为 $3$ 的树；若两个标记点重合或某个标记点位于路径内部，允许某条边的长度为零即可。

这种树的拓扑有 $A_k$ 种。固定一种拓扑：它有 $2k-1$ 条边。对每条边取连接其两个端点的开放路径，在分叉点处使用 BK 不等式；再对所有无标号分叉点以及 $x_1,\ldots,x_k$ 求和。由平移不变性，每条边贡献一个因子 $\chi(p)$，端点数固定不额外求和。故

$$
\boxed{\mathbb E_p|C(0)|^k\le A_k\,\chi(p)^{2k-1}.}
$$

### (4)

计数 $A_k$：从两片叶子的树开始逐个接上新叶子，第 $j$ 个叶子有 $2j-3$ 条边可接，所以对 $k\ge2$

$$
A_k=(2k-3)!!=\prod_{j=1}^{k-1}(2j-1)\le2^{k-1}(k-1)!
\le2^k k!,
$$

$k=1$ 时也直接成立。

因此对 $0<\lambda<1/(2\chi(p)^2)$，利用 (3) 与 (2) 的级数展开，

$$
\begin{aligned}
\mathbb E_p e^{\lambda |C(0)|}
&=1+\sum_{k\ge1}\frac{\lambda^k}{k!}\mathbb E_p|C(0)|^k\\
&\le1+\sum_{k\ge1}\frac{\lambda^k}{k!}2^k k!\chi(p)^{2k-1}\\
&=1+\frac1{\chi(p)}
\sum_{k\ge1}\bigl(2\lambda\chi(p)^2\bigr)^k<\infty.
\end{aligned}
$$

### (5)

取一个固定 $\lambda_0\in(0,1/(2\chi(p)^2))$。由 Markov 不等式，

$$
\mathbb P_p(|C(0)|\ge n)
\le e^{-\lambda_0n}\mathbb E_p e^{\lambda_0|C(0)|}
\le Ce^{-\lambda_0n}.
$$

这就把 (1) 中的 $n^{1/d}$ 改进成了指数衰减。
