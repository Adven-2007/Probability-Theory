# 渗流作业三解答

以下为第二、三讲习题的第六至十题，沿用原题号。

考虑 $\mathbb Z^d$（$d\ge2$）上的 Bernoulli 边渗流，$0<p<1$

$$
\theta(p)=\mathbb P_p(0\leftrightarrow\infty),\qquad
\chi(p)=\mathbb E_p|C(0)|,\qquad
\tau_p(x,y)=\mathbb P_p(x\leftrightarrow y)
$$

## 第六题

设 $0<r<p_c<s<1$，$\mu=\tfrac12\mathbb P_r+\tfrac12\mathbb P_s$

### (1)

两个分量均平移不变，因此对任意事件 $A$，

$$
\mu(\tau_xA)=\tfrac12\mathbb P_r(\tau_xA)+\tfrac12\mathbb P_s(\tau_xA)=\mu(A)
$$

故 $\mu$ 平移不变

亚临界时几乎必然没有无限簇，超临界时由遍历性及唯一性定理，几乎必然恰有一个无限簇。因此

$$
\boxed{\mu(N=0)=\tfrac12,\qquad\mu(N=1)=\tfrac12}
$$

其他取值概率均为零。事件 $\{N=1\}$ 平移不变，但概率为 $1/2$，所以

$$
\boxed{\mu\text{ 不遍历}}
$$

### (2)

先验证 FKG。对递增事件 $A,B$，记 $a_t=\mathbb P_t(A)$、$b_t=\mathbb P_t(B)$。分别使用 FKG，

$$
\mu(A\cap B)\ge\tfrac12a_rb_r+\tfrac12a_sb_s
$$

而

$$
\tfrac12a_rb_r+\tfrac12a_sb_s
-\tfrac14(a_r+a_s)(b_r+b_s)
=\tfrac14(a_s-a_r)(b_s-b_r)\ge0
$$

最后一步使用参数单调性。因此

$$
\boxed{\mu(A\cap B)\ge\mu(A)\mu(B)}
$$

同样的计算以递增函数的期望代替 $a_t,b_t$，也得到有界递增函数版本

再验证有限能量。先以各 $1/2$ 的概率选择参数 $T=r$ 或 $s$，再按 $\mathbb P_T$ 生成配置，即得到 $\mu$。

固定边 $e$，记其他所有边生成的 $\sigma$-代数为 $\mathcal H_e$，并令 $\lambda=\mathbb P(T=r\mid\mathcal H_e)$。给定 $T$ 后各边独立，所以

$$
\mu(\omega(e)=1\mid\mathcal H_e)
=\mathbb E[T\mid\mathcal H_e]
=\lambda r+(1-\lambda)s\in[r,s]
$$

因此开放条件概率至少为 $r>0$，关闭条件概率至少为 $1-s>0$，有限能量性质成立



## 第七题

设 $p>p_c$，$C_\infty$ 为唯一无限簇。固定有限顶点集 $F$。由于图局部有限，从连通的无限簇中删除有限个顶点，只能产生有限多个连通分支。它们不可能全都有限，因此 $C_\infty\setminus F$ 至少有一个无限分支

反设以正概率存在至少两个无限分支。把所有与 $F$ 相接的边都改成关闭，这只涉及有限条边，因此由有限局部修改，修改后的事件仍有正概率

这两个无限分支中的边未被改变，仍然无限；而它们不能经过 $F$ 重新连接，也不能通过其他原簇连接，因此修改后至少有两个无限开放簇，与 $\mathbb Z^d$ 上的唯一性矛盾

所以对每个固定 $F$，结论几乎必然成立。$\mathbb Z^d$ 的有限顶点集只有可数多个，对相应概率为 $1$ 的事件取可数交，得到

$$
\boxed{\text{几乎必然对每个有限 }F,\ C_\infty\setminus F\text{ 恰有一个无限分支}}
$$



## 第八题

### (1)

设 $G$ 是无限、连通、局部有限的顶点传递图，且存在有限非空顶点集 $F_n$ 满足 $|\partial F_n|/|F_n|\to0$。记其共同度数为 $D$，并设 $0<p<1$（$p=0,1$ 直接）。先看无限簇的数目。

Bernoulli 测度在自同构作用下遍历，因此 $N$ 几乎必然为常数。若常数为有限的 $k\ge2$，则某个有限连通区域以正概率碰到全部无限簇。打开区域内部全部边，可将这些簇合并为一个。有限局部修改保证结果仍有正概率，与 $N=k$ 几乎必然矛盾

所以 $N\in\{0,1,\infty\}$ 几乎必然，只需排除 $N=\infty$。

接着制造正概率的三分叉点。

反设 $N=\infty$ 几乎必然。某个有限连通区域以正概率接触至少三个无限簇。选取分别通向三个不同盒外无限分支的出口，在区域内打开连接它们的最小树，并关闭其余内部边及其他出口边，便制造出三分叉点

出口及内部修改方案只有有限种，可固定一种仍有正概率的选择。由有限局部修改和传递性，每个顶点成为三分叉点的概率相同且为某个 $a>0$

下面给出三分叉点数的确定性上界。

对任意有限顶点集 $F$，记其中三分叉点数为 $T(F)$。有确定性上界

$$
T(F)\le D|\partial F|
$$

其计数理由如下：固定一个含有 $F$ 内三分叉点的开放簇 $H$，将这些点记为 $S$。删除 $S$ 后，设无限连通分支有 $k$ 个

将 $H\setminus S$ 的各连通分支收缩为点，并标记其中 $k$ 个无限分支。保留 $S$，取辅助图的生成树，再去掉未标记的叶子。每个 $S$ 中顶点仍连接至少三个含标记点的方向，所以度数至少为 $3$；叶子均为标记点

有限树中分叉点数不超过叶子数减 $2$，因此 $|S|\le k-2$。每个无限分支必须经过一条离开 $F$ 的边，不同分支对应不同出口边。对不同开放簇求和，得到 $T(F)$ 不超过出口边总数，而后者至多为 $D|\partial F|$

最后取期望。

由传递性和期望线性性，

$$
a|F_n|=\mathbb E_pT(F_n)\le D|\partial F_n|
$$

因此

$$
0<a\le D\frac{|\partial F_n|}{|F_n|}\longrightarrow0
$$

矛盾。故 $N\ne\infty$，从而

$$
\boxed{\mathbb P_p(N\le1)=1}
$$

### (2)

在 $T_D$ 中取一条无限射线。因为 $D\ge3$，可沿射线各顶点选择一个离开射线的分支，得到无穷多个互不相交的前向子树

每棵子树中每个顶点有 $D-1$ 个前向邻点。由树上的存活判据，$p(D-1)>1$ 时，子树根在内部连到无穷远的概率为某个 $\alpha>0$

令 $A_j$ 为第 $j$ 棵子树与射线相接的边关闭，且子树根在内部连到无穷远。则这些事件独立，且

$$
\mathbb P_p(A_j)=(1-p)\alpha=:a>0
$$

对任意 $N$，

$$
\mathbb P_p\left(\bigcap_{j\ge N}A_j^c\right)
=\lim_{m\to\infty}(1-a)^m=0
$$

只有有限多个 $A_j$ 发生的事件是上述事件对 $N$ 的可数并，故概率为零。因此几乎必然无穷多个 $A_j$ 发生。每个都产生一个被关闭边与外界隔开的无限簇，且这些簇彼此不同，故

$$
\boxed{\mathbb P_p(N=\infty)=1}
$$



## 第九题

### (1)

记 $I_x=\mathbf1_{\{x\leftrightarrow\infty\}}$、$\theta=\theta(p)$。由混合性，

$$
\mathbb P_p(I_0=I_x=1)\longrightarrow\theta^2
\qquad(\|x\|_\infty\to\infty)
$$

由无限簇唯一性，两个顶点都属于无限簇时必连通。因此

$$
\tau_p(0,x)
=\mathbb P_p(I_0=I_x=1)
+\mathbb P_p(0\leftrightarrow x,\ |C(0)|<\infty)
$$

记 $R(C(0))=\sup\{\|y\|_\infty:y\in C(0)\}$，则

$$
\mathbb P_p(0\leftrightarrow x,\ |C(0)|<\infty)
\le\mathbb P_p(R(C(0))\ge\|x\|_\infty,\ |C(0)|<\infty)
\longrightarrow0
$$

因为有限簇的半径有限，右侧对应的事件随距离趋于无穷递减到空集。因此

$$
\boxed{\tau_p(0,x)\longrightarrow\theta(p)^2}
$$

### (2)

令

$$
X_n=\frac{|C_\infty\cap\Lambda_n|}{|\Lambda_n|}
=\frac1{|\Lambda_n|}\sum_{x\in\Lambda_n}I_x
$$

由平移不变性，$\mathbb E_pX_n=\theta$。因此只需证明 $\operatorname{Var}_p(X_n)\to0$

$$
\operatorname{Var}_p(X_n)
=\frac1{|\Lambda_n|^2}\sum_{x,y\in\Lambda_n}\operatorname{Cov}_p(I_x,I_y)
$$

由平移不变性与混合性，$\operatorname{Cov}_p(I_x,I_y)\to0$ 当 $\|x-y\|_\infty\to\infty$

给定 $\varepsilon>0$，取 $R$，使距离大于 $R$ 时协方差绝对值小于 $\varepsilon$。距离不超过 $R$ 的有序点对至多有 $|\Lambda_n||\Lambda_R|$ 个，且每项协方差绝对值至多为 $1$，故

$$
\mathbb E_p[(X_n-\theta)^2]
=\operatorname{Var}_p(X_n)
\le\frac{|\Lambda_R|}{|\Lambda_n|}+\varepsilon
$$

先令 $n\to\infty$，再令 $\varepsilon\downarrow0$，得到

$$
\boxed{X_n\xrightarrow{L^2(\mathbb P_p)}\theta(p)}
$$



## 第十题

固定 $p_c<p<q<1$，使用标准单调耦合 $\omega_t(e)=\mathbf1_{\{U_e\le t\}}$

对原点邻点 $v$，令

$$
B_v=\{v\text{ 在删除原点的图中，经 }p\text{-开放路径连到无穷远}\}
$$

若原点在参数 $p$ 下连到无穷远，可取一条从原点出发的无限自避开放路径。经过第一个邻点后不再访问原点，因此

$$
\{0\leftrightarrow\infty\text{ in }\omega_p\}\subseteq\bigcup_{v\sim0}B_v
$$

由于 $\theta(p)>0$ 且邻点有限，存在一个固定邻点 $v$ 使 $\mathbb P(B_v)>0$

$B_v$ 不使用与原点相接的边。考虑事件

$$
E=B_v\cap\{p<U_{0v}\le q\}
\cap\bigcap_{\substack{e\ni0\\e\ne0v}}\{U_e>p\}
$$

由独立性，

$$
\mathbb P(E)=\mathbb P(B_v)(q-p)(1-p)^{2d-1}>0
$$

在 $E$ 上，参数为 $p$ 时原点所有邻边关闭，所以原点不连到无穷远；参数为 $q$ 时，边 $0v$ 开放，而 $B_v$ 中原有的无限开放路径仍开放，所以原点连到无穷远

由单调耦合下事件的包含关系，

$$
\begin{aligned}
\theta(q)-\theta(p)
&=\mathbb P(0\leftrightarrow\infty\text{ in }\omega_q,
\ 0\not\leftrightarrow\infty\text{ in }\omega_p)\\
&\ge\mathbb P(E)>0
\end{aligned}
$$

因此

$$
\boxed{\theta\text{ 在 }(p_c,1)\text{ 上严格递增}}
$$
