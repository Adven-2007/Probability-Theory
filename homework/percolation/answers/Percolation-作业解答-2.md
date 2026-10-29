# 渗流作业二解答

除第八题另行说明外，考虑 $\mathbb Z^d$（$d\ge2$）上的 Bernoulli 边渗流，$0<p<1$

$$
\theta(p)=\mathbb P_p(0\leftrightarrow\infty),\qquad
\chi(p)=\mathbb E_p|C(0)|,\qquad
\tau_p(x,y)=\mathbb P_p(x\leftrightarrow y)
$$

以下使用已学的 FKG、BK、标准单调耦合、有限局部修改、混合性及 $\mathbb Z^d$ 上无限簇唯一性。涉及无限图连接事件的 BK 应用，可先限制到有限盒，再取递增极限



## 第一题：递增事件条件化

### （1）条件概率不减

由 FKG，

$$
\mathbb P_p(A\cap B)\ge\mathbb P_p(A)\mathbb P_p(B)
$$

除以 $\mathbb P_p(B)>0$，得到

$$
\boxed{\mathbb P_p(A\mid B)\ge\mathbb P_p(A)}
$$

### （2）条件测度未必满足 FKG

取两条不同的边 $e,f$，令

$$
B=\{e\text{ 或 }f\text{ 开放}\},\qquad
A_1=\{e\text{ 开放}\},\quad A_2=\{f\text{ 开放}\}
$$

这些事件都递增。记 $Q=\mathbb P_p(\cdot\mid B)$，则

$$
Q(A_1)=Q(A_2)=\frac{p}{2p-p^2}=\frac1{2-p}
$$

$$
Q(A_1\cap A_2)=\frac{p^2}{2p-p^2}=\frac p{2-p}
$$

由于 $p(2-p)=1-(1-p)^2<1$，

$$
\boxed{Q(A_1\cap A_2)<Q(A_1)Q(A_2)}
$$

所以条件测度不一定满足 FKG



## 第二题：逆相关长度及其范数延拓

### （1）极限存在

固定 $x\in\mathbb Z^d$，令 $a_n=-\log\tau_p(0,nx)$。由 FKG 和平移不变性，

$$
\begin{aligned}
\tau_p(0,(m+n)x)
&\ge\mathbb P_p(0\leftrightarrow mx,\ mx\leftrightarrow(m+n)x)\\
&\ge\tau_p(0,mx)\tau_p(mx,(m+n)x)\\
&=\tau_p(0,mx)\tau_p(0,nx)
\end{aligned}
$$

因此 $a_{m+n}\le a_m+a_n$。由 Fekete 引理，

$$
\boxed{\rho_p(x)=\lim_{n\to\infty}\frac{a_n}{n}
=\inf_{n\ge1}\frac{a_n}{n}}
$$

固定一条最短路径得到 $\tau_p(0,nx)\ge p^{n\|x\|_1}$，因此该极限有限且非负

### （2）唯一延拓为 $\mathbb R^d$ 上的范数

设 $q=(2d-1)p<1$。对 $z\ne0$，用最短路径给出下界，用自避路径计数给出上界：

$$
p^{\|z\|_1}\le\tau_p(0,z)
\le\sum_{m\ge\|z\|_1}2d(2d-1)^{m-1}p^m
=\frac{2d}{(2d-1)(1-q)}q^{\|z\|_1}
$$

代入 $z=nx$，取负对数、除以 $n$ 并取极限，得到

$$
\boxed{(-\log q)\|x\|_1\le\rho_p(x)\le(-\log p)\|x\|_1}
$$

$x=0$ 时该式也成立。特别地，$x\ne0$ 时 $\rho_p(x)>0$

由反射对称性、极限的子序列性质，分别得到

$$
\rho_p(-x)=\rho_p(x),\qquad
\rho_p(kx)=k\rho_p(x)\quad(k\in\mathbb N)
$$

由 FKG，

$$
\tau_p(0,n(x+y))\ge\tau_p(0,nx)\tau_p(nx,nx+ny)
=\tau_p(0,nx)\tau_p(0,ny)
$$

取极限得三角不等式

$$
\rho_p(x+y)\le\rho_p(x)+\rho_p(y)
$$

**延拓到有理点**：对 $u=x/m\in\mathbb Q^d$，定义 $\rho_p(u)=\rho_p(x)/m$。若 $x/m=y/n$，则 $nx=my$，由整数齐次性有 $n\rho_p(x)=m\rho_p(y)$，故定义无歧义

上述正下界、三角不等式及有理数的绝对齐次性均保留，并且

$$
|\rho_p(u)-\rho_p(v)|\le\rho_p(u-v)\le(-\log p)\|u-v\|_1
$$

**延拓到实数点**：由此 Lipschitz 界，可沿有理点逼近唯一连续延拓到 $\mathbb R^d$。取极限后，正下界、三角不等式、实数的绝对齐次性仍成立，所以延拓是范数。任意范数在有限维空间中都连续，故范数延拓唯一



## 第三题：簇大小的二阶矩

若 $0,x,y$ 属于同一个开放簇，可取一棵连接这三个顶点的有限开放树。在其中存在顶点 $z$，使 $z$ 到 $0,x,y$ 的三条路径两两边不交（允许某条路径长度为零）

因此

$$
\{0\leftrightarrow x,\ 0\leftrightarrow y\}
\subseteq\bigcup_z
\bigl(\{0\leftrightarrow z\}\circ\{z\leftrightarrow x\}\circ\{z\leftrightarrow y\}\bigr)
$$

由并合界及反复使用 BK，

$$
\mathbb P_p(0\leftrightarrow x,\ 0\leftrightarrow y)
\le\sum_z\tau_p(0,z)\tau_p(z,x)\tau_p(z,y)
$$

对 $x,y$ 求和。所有项非负，可交换求和顺序；由平移不变性，

$$
\begin{aligned}
\mathbb E_p|C(0)|^2
&=\sum_{x,y}\mathbb P_p(0\leftrightarrow x,\ 0\leftrightarrow y)\\
&\le\sum_z\tau_p(0,z)
\left(\sum_x\tau_p(z,x)\right)
\left(\sum_y\tau_p(z,y)\right)\\
&=\chi(p)^3
\end{aligned}
$$

故

$$
\boxed{\mathbb E_p|C(0)|^2\le\chi(p)^3}
$$



## 第四题：Simon–Lieb 不等式与指数衰减

### （1）顶点边界形式的不等式

若 $0\leftrightarrow x$ 且 $x\notin S$，选一条从 $0$ 到 $x$ 的自避开放路径，记其第一次离开 $S$ 前的顶点为 $y$。则 $y\in\partial S$，路径在 $y$ 处分成边不交的两段，分别见证 $0\overset S\leftrightarrow y$ 与 $y\leftrightarrow x$

因此

$$
\{0\leftrightarrow x\}
\subseteq\bigcup_{y\in\partial S}
\bigl(\{0\overset S\leftrightarrow y\}\circ\{y\leftrightarrow x\}\bigr)
$$

由并合界和 BK，

$$
\boxed{
\tau_p(0,x)\le\sum_{y\in\partial S}
\mathbb P_p(0\overset S\leftrightarrow y)\tau_p(y,x)
}
$$

### （2）有限集合判据推出指数衰减

记

$$
q=\sum_{y\in\partial S}\mathbb P_p(0\overset S\leftrightarrow y)<1,
\qquad a_n=\mathbb P_p(0\leftrightarrow\partial\Lambda_n)
$$

由于 $S$ 有限、$p>0$，从 $0$ 到外部的一条路径在离开前给出一个可在 $S$ 内到达的边界点，所以 $q>0$

取整数 $L\ge1$，使 $S\subseteq\Lambda_L$。对 $n>L$，沿一条从 $0$ 到 $\partial\Lambda_n$ 的自避开放路径，在第一次离开 $S$ 前的顶点 $y$ 处分段

若终点为 $z\in\partial\Lambda_n$，则

$$
\|z-y\|_\infty\ge\|z\|_\infty-\|y\|_\infty\ge n-L
$$

故后半段必须到达 $y+\partial\Lambda_{n-L}$，并与前半段边不交。由 BK 和平移不变性，

$$
a_n\le\sum_{y\in\partial S}
\mathbb P_p(0\overset S\leftrightarrow y),a_{n-L}
=q,a_{n-L}
$$

迭代直到剩余尺度不超过 $L$，并使用 $a_j\le1$，得

$$
a_n\le q^{\lceil n/L\rceil-1}
\le q^{n/L-1}
=q^{-1}\exp\left(-\frac{\log(1/q)}L\,n\right)
$$

因此可取

$$
\boxed{C=q^{-1},\qquad c=\frac{\log(1/q)}L>0}
$$



## 第五题：用标准单调耦合证明 Russo 公式

设 $M=|E_0|$，取独立 $U_e\sim\operatorname{Unif}[0,1]$，定义

$$
\omega_t(e)=\mathbf1_{\{U_e\le t\}}
$$

固定 $p\in(0,1)$，取 $0<h<1-p$。因为 $A$ 递增，

$$
\mathbb P_{p+h}(A)-\mathbb P_p(A)
=\mathbb P(\omega_p\notin A,\ \omega_{p+h}\in A)
$$

令 $Z$ 为 $E_0$ 中满足 $p<U_e\le p+h$ 的边数。由独立性和并合界，

$$
\mathbb P(Z\ge2)\le\binom M2h^2
$$

对 $e\in E_0$，令

$$
D_e=\{p<U_e\le p+h,\ e\text{ 在 }\omega_p\text{ 中对 }A\text{ pivotal}\}
$$

是否 pivotal 只依赖其他边，与 $U_e$ 独立，因此

$$
\mathbb P(D_e)=h\,\mathbb P_p(e\text{ pivotal})
$$

当 $Z\le1$ 时，事件 $A$ 从不发生变为发生，当且仅当唯一改变的边是 pivotal，因此该变化事件的指标等于 $\sum_{e\in E_0}\mathbf1_{D_e}$

两者仅可能在 $Z\ge2$ 时不同，差的绝对值有仅依赖 $M$ 的上界。取期望得到

$$
\mathbb P_{p+h}(A)-\mathbb P_p(A)
=h\sum_{e\in E_0}\mathbb P_p(e\text{ pivotal})+O(h^2)
$$

除以 $h$，令 $h\downarrow0$。有限边事件的概率是 $p$ 的多项式，普通导数存在，所以

$$
\boxed{\frac{d}{dp}\mathbb P_p(A)
=\sum_{e\in E_0}\mathbb P_p(e\text{ pivotal})}
$$



## 第六题：混合测度

设 $0<r<p_c<s<1$，$\mu=\tfrac12\mathbb P_r+\tfrac12\mathbb P_s$

### （1）平移不变性、遍历性与无限簇数目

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

### （2）FKG 与有限能量

**FKG**：对递增事件 $A,B$，记 $a_t=\mathbb P_t(A)$、$b_t=\mathbb P_t(B)$。分别使用 FKG，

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

**有限能量**：先以各 $1/2$ 的概率选择参数 $T=r$ 或 $s$，再按 $\mathbb P_T$ 生成配置，即得到 $\mu$

固定边 $e$，记其他所有边生成的 $\sigma$-代数为 $\mathcal H_e$，并令 $\lambda=\mathbb P(T=r\mid\mathcal H_e)$。给定 $T$ 后各边独立，所以

$$
\mu(\omega(e)=1\mid\mathcal H_e)
=\mathbb E[T\mid\mathcal H_e]
=\lambda r+(1-\lambda)s\in[r,s]
$$

因此开放条件概率至少为 $r>0$，关闭条件概率至少为 $1-s>0$，有限能量性质成立



## 第七题：无限簇删除有限集后只有一个无限分支

固定有限顶点集 $F$。由于图局部有限，从连通的无限簇中删除有限个顶点，只能产生有限多个连通分支。它们不可能全都有限，因此 $C_\infty\setminus F$ 至少有一个无限分支

反设以正概率存在至少两个无限分支。把所有与 $F$ 相接的边都改成关闭，这只涉及有限条边，因此由有限局部修改，修改后的事件仍有正概率

这两个无限分支中的边未被改变，仍然无限；而它们不能经过 $F$ 重新连接，也不能通过其他原簇连接，因此修改后至少有两个无限开放簇，与 $\mathbb Z^d$ 上的唯一性矛盾

所以对每个固定 $F$，结论几乎必然成立。$\mathbb Z^d$ 的有限顶点集只有可数多个，对相应概率为 $1$ 的事件取可数交，得到

$$
\boxed{\text{几乎必然对每个有限 }F,\ C_\infty\setminus F\text{ 恰有一个无限分支}}
$$



## 第八题：一般图唯一性与正则树

### （1）存在 Følner 序列的传递图

设图的共同度数为 $D$。$p=0,1$ 的情况直接成立，以下设 $0<p<1$

**1. 无限簇数目只能为 $0,1,\infty$ 中的一个**

Bernoulli 测度在自同构作用下遍历，因此 $N$ 几乎必然为常数。若常数为有限的 $k\ge2$，则某个有限连通区域以正概率碰到全部无限簇。打开区域内部全部边，可将这些簇合并为一个。有限局部修改保证结果仍有正概率，与 $N=k$ 几乎必然矛盾

故只需排除 $N=\infty$

**2. 制造正概率的三分叉点**

反设 $N=\infty$ 几乎必然。某个有限连通区域以正概率接触至少三个无限簇。选取分别通向三个不同盒外无限分支的出口，在区域内打开连接它们的最小树，并关闭其余内部边及其他出口边，便制造出三分叉点

出口及内部修改方案只有有限种，可固定一种仍有正概率的选择。由有限局部修改和传递性，每个顶点成为三分叉点的概率相同且为某个 $a>0$

**3. 三分叉点数受边界控制**

对任意有限顶点集 $F$，记其中三分叉点数为 $T(F)$。有确定性上界

$$
T(F)\le D|\partial F|
$$

其计数理由如下：固定一个含有 $F$ 内三分叉点的开放簇 $H$，将这些点记为 $S$。删除 $S$ 后，设无限连通分支有 $k$ 个

将 $H\setminus S$ 的各连通分支收缩为点，并标记其中 $k$ 个无限分支。保留 $S$，取辅助图的生成树，再去掉未标记的叶子。每个 $S$ 中顶点仍连接至少三个含标记点的方向，所以度数至少为 $3$；叶子均为标记点

有限树中分叉点数不超过叶子数减 $2$，因此 $|S|\le k-2$。每个无限分支必须经过一条离开 $F$ 的边，不同分支对应不同出口边。对不同开放簇求和，得到 $T(F)$ 不超过出口边总数，而后者至多为 $D|\partial F|$

**4. 取期望得到矛盾**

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

### （2）正则树上的无穷多个无限簇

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



## 第九题：远距离连接与无限簇密度

### （1）两点连接概率的极限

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

### （2）无限簇密度的 $L^2$ 收敛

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



## 第十题：超临界区严格递增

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