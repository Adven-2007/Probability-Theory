# 渗流作业二解答

考虑 $\mathbb Z^d$（$d\ge2$）上的 Bernoulli 边渗流，$0<p<1$

$$
\theta(p)=\mathbb P_p(0\leftrightarrow\infty),\qquad
\chi(p)=\mathbb E_p|C(0)|,\qquad
\tau_p(x,y)=\mathbb P_p(x\leftrightarrow y)
$$

## 第一题

### (1)

设 $A,B$ 都是递增事件，且 $\mathbb P_p(B)>0$。由 FKG，

$$
\mathbb P_p(A\cap B)\ge\mathbb P_p(A)\mathbb P_p(B)
$$

除以 $\mathbb P_p(B)>0$，得到

$$
\boxed{\mathbb P_p(A\mid B)\ge\mathbb P_p(A)}
$$

### (2)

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



## 第二题

### (1)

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

### (2)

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

对有理点 $u=x/m\in\mathbb Q^d$，定义 $\rho_p(u)=\rho_p(x)/m$。若 $x/m=y/n$，则 $nx=my$，由整数齐次性有 $n\rho_p(x)=m\rho_p(y)$，故定义无歧义

上述正下界、三角不等式及有理数的绝对齐次性均保留，并且

$$
|\rho_p(u)-\rho_p(v)|\le\rho_p(u-v)\le(-\log p)\|u-v\|_1
$$

由此 Lipschitz 界，可沿有理点逼近唯一连续延拓到 $\mathbb R^d$。取极限后，正下界、三角不等式、实数的绝对齐次性仍成立，所以延拓是范数。任意范数在有限维空间中都连续，故范数延拓唯一



## 第三题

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



## 第四题

### (1)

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

### (2)

记

$$
q=\sum_{y\in\partial S}\mathbb P_p(0\overset S\leftrightarrow y)<1,
\qquad a_n=\mathbb P_p(0\leftrightarrow\partial\Lambda_n)
$$

题设给出 $q<1$。另一方面，由于 $S$ 有限、$p>0$，从 $0$ 到外部的一条路径在离开前给出一个可在 $S$ 内到达的边界点，所以 $q>0$

取整数 $L\ge1$，使 $S\subseteq\Lambda_L$。对 $n>L$，沿一条从 $0$ 到 $\partial\Lambda_n$ 的自避开放路径，在第一次离开 $S$ 前的顶点 $y$ 处分段

若终点为 $z\in\partial\Lambda_n$，则

$$
\|z-y\|_\infty\ge\|z\|_\infty-\|y\|_\infty\ge n-L
$$

故后半段必须到达 $y+\partial\Lambda_{n-L}$，并与前半段边不交。由 BK 和平移不变性，

$$
a_n\le\sum_{y\in\partial S}
\mathbb P_p(0\overset S\leftrightarrow y)\,a_{n-L}
=q\,a_{n-L}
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



## 第五题

设 $A$ 是依赖有限边集 $E_0$ 的递增事件，$M=|E_0|$。取独立 $U_e\sim\operatorname{Unif}[0,1]$，定义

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
