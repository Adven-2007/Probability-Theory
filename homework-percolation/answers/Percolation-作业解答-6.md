# 渗流作业六解答

本讲的主线是：**RSW 制造尺度不变的开穿越，平面对偶把“没有开穿越”变成闭对偶穿越，FKG/BK 把若干局部事件拼起来或拆开。**

记 $\mathbb P=\mathbb P_{1/2}$。长度比固定的矩形穿越概率由 RSW 给出一致正下界和一致上界；取整只改变常数。有限个小尺度的常数最后都可以吸收。

## 第一题

### (1)

对 $n\ge2$，取四个位于 $A(n,2n)$ 的细长矩形

$$
\begin{aligned}
T_n&=[-2n,2n]\times[n+1,2n],&
B_n&=[-2n,2n]\times[-2n,-n-1],\\
L_n&=[-2n,-n-1]\times[-2n,2n],&
R_n&=[n+1,2n]\times[-2n,2n].
\end{aligned}
$$

它们的边长比至多为 $8$。要求 $T_n,B_n$ 有左右开放穿越，$L_n,R_n$ 有上下开放穿越。四个事件都是递增事件，每个由 RSW 有统一正下界 $\delta$，故由 FKG，同时发生的概率至少为 $\delta^4$。

相邻两条穿越在同一个角部正方形中相交。把四个交点按“上、右、下、左”依次连起来，得到围绕原点的闭合游走；删除小回路后，至少留下一条围绕原点的开放简单回路。对 $n=1$，只需 $\partial\Lambda_2$ 的 $16$ 条边全部开放。因此存在

$$
c_0=\min\{\delta^4,2^{-16}\}>0
$$

使对所有 $n\ge1$，

$$
\mathbb P\bigl(A(n,2n)\text{ 中存在包围原点的开放简单回路}\bigr)\ge c_0.
$$

### (2)

把开、闭颜色互换，并用 $p=1/2$ 时对偶格同分布，每个对偶环域 $A(2^{2j},2^{2j+1})$ 中也以至少 $c_0$ 的概率出现包围原点的闭对偶回路。这些环域的边集互不相交，所以事件独立。

若 $0\leftrightarrow\partial\Lambda_n$，则在位于 $\Lambda_n$ 内的那些环域中都不能出现这样的闭对偶回路，否则它阻断开放连接。可取约 $\log_4n$ 个环域，故

$$
\pi(n)\le(1-c_0)^{\log_4n-O(1)}\le Cn^{-\alpha},
\qquad
\alpha=-\frac{\log(1-c_0)}{\log4}>0.
$$

关键就是：**每一个尺度都独立地堵一次路；对数多个尺度同时不堵路，只剩幂律概率。**

## 第二题

### (1)

对 $n\ge8$，令 $m=\lfloor n/4\rfloor$，考虑：

$$
E=\{0\leftrightarrow\partial\Lambda_n\},\qquad
F=\{A(m,2m)\text{ 中有包围原点的开放回路}\},
$$

$$
G=\{[0,2n]\times[-m,m]\text{ 有开放左右穿越}\}.
$$

由第一题，$\mathbb P(F)\ge c_0$；由 RSW，$\mathbb P(G)\ge\delta>0$。若 $E,F,G$ 同时发生：

- $E$ 中的路径从回路内部走到回路外，遇到 $F$；
- $G$ 中的路径从回路内部出发到达 $\partial\Lambda_{2n}$，也遇到 $F$。

于是 $0\leftrightarrow\partial\Lambda_{2n}$。由 FKG，

$$
\pi(2n)\ge c_0\delta\,\pi(n).
$$

$n<8$ 时，一条固定长度 $2n$ 的开放路径给出 $\pi(2n)\ge2^{-2n}\ge2^{-14}\pi(n)$。所以存在 $b>0$，使所有 $n\ge1$ 有

$$
\pi(2n)\ge b\pi(n),\qquad \pi(8n)\ge b^3\pi(n).
$$

### (2)

**下界。** 对 $x\in\partial\Lambda_n$，考虑三个递增事件：

$$
0\leftrightarrow\partial\Lambda_{8n},\qquad
x\leftrightarrow x+\partial\Lambda_{8n},\qquad
A(2n,4n)\text{ 中有绕原点的开放回路}.
$$

前两个概率均为 $\pi(8n)$，第三个至少为 $c_0$。回路内部包含整个 $\Lambda_{2n}$，故包含 $0$ 和 $x$；而两条路径的终点都在 $\Lambda_{4n}$ 外，所以两者都与回路相交。因此三者同时发生蕴含 $0\leftrightarrow x$，由 FKG，

$$
\mathbb P(0\leftrightarrow x)\ge c_0\pi(8n)^2\ge c_0b^6\pi(n)^2.
$$

**上界。** 令 $r=\lfloor n/3\rfloor$。两个盒子 $\Lambda_r$ 与 $x+\Lambda_r$ 不相交。若 $0\leftrightarrow x$，路径必分别碰到这两个盒子的内边界，因此

$$
\mathbb P(0\leftrightarrow x)\le\pi(r)^2.
$$

又 $n\le8r$，且 $\pi(n)\ge\pi(8r)\ge b^3\pi(r)$，故

$$
\mathbb P(0\leftrightarrow x)\le b^{-6}\pi(n)^2.
$$

吸收 $n=1,2$ 的常数后，存在 $c,C>0$ 使

$$
\boxed{c\pi(n)^2\le\mathbb P(0\leftrightarrow x)\le C\pi(n)^2.}
$$

直观上：要到 $\partial\Lambda_n$ 的一个指定点，可以看成先到中间尺度（概率约 $\pi(n)$），再从两个互不相交的半盒把连接分别接上；BK/独立性把它压成 $\pi(n)^2$ 阶。

## 第三题

### (1)

记 $E_n=\{\Lambda_n\leftrightarrow\partial\Lambda_{2n}\}$。由第一题的闭对偶回路版本，$A(n,2n)$ 中至少以概率 $c_0$ 出现一条包围整个 $\Lambda_n$ 的闭对偶回路，它会阻断 $E_n$。于是

$$
\mathbb P(E_n)\le1-c_0=:\lambda<1.
$$

若 $N_n\ge k$，就有 $k$ 个边不交的开放路径见证 $E_n$，即 $E_n$ 的 $k$ 重不交发生；反过来也成立。反复使用 BK：

$$
\mathbb P(N_n\ge k)\le\mathbb P(E_n)^k\le\lambda^k.
$$

### (2)

每个计入 $K_n$ 的簇中选一条连接 $\Lambda_n$ 与 $\partial\Lambda_{2n}$ 的开放路径。不同簇的路径边不交，所以 $K_n\le N_n$。于是

$$
\begin{aligned}
\mathbb E[K_n^2]
&=\sum_{k\ge1}(2k-1)\mathbb P(K_n\ge k)\\
&\le\sum_{k\ge1}(2k-1)\lambda^k
=\frac{\lambda(1+\lambda)}{(1-\lambda)^2}<\infty.
\end{aligned}
$$

右端与 $n$ 无关，故结论成立。

## 第四题

先证明 (2)，(1) 是它的特例。


先证下面的矩形链引理。若域 $D$ 内一条曲线 $\gamma$ 的 $\ell_\infty$-长度 $\le An$，到 $\partial D$ 的距离 $\ge an$，则对充分大的 $n$，存在只依赖 $A,a$ 的 $\eta>0$，使 $\gamma$ 的两端邻域由同一开放连通集连接的概率至少为 $\eta$。

证明时，以步长约 $h\asymp an$ 沿 $\gamma$ 铺一条粗网格链。每个格点要求小方形中有横、竖开放穿越；相邻格点间要求连接矩形的长向开放穿越。事件数只依赖 $A,a$，每个由 RSW 有正概率，再由 FKG 得统一正概率。相邻穿越必相交，所以确实连成一片。

### (2)

设 $F$ 是题设中的双 Lipschitz 映射，$Q=F([0,n]^2)$，四边为 $\Gamma_L,\Gamma_T,\Gamma_R,\Gamma_B$。先看 $\Gamma_L\leftrightarrow\Gamma_R$。在参数正方形中取横向中线的一小段 $\gamma_0$，使它的像 $\gamma=F(\gamma_0)$ 长度 $O_L(n)$、到 $\partial Q$ 的距离 $\Omega_L(n)$。由矩形链引理，以某个 $\eta>0$ 的概率有一个开放连通集 $K$ 连接 $\gamma$ 的两端邻域。

在这两个端点附近分别取一个尺度为 $\Theta_L(n)$ 的小环域；由第一题可得到开放回路，概率至少 $c_0$。两个环域都只靠近对应的一条边，并且 $K$ 从第一个环域的内部走到另一个环域的外部，必与两个回路都相交。沿回路走到第一次碰到 $\partial Q$ 处，就得到 $Q$ 内连接 $\Gamma_L$ 与 $\Gamma_R$ 的开放路径。由 FKG，概率至少为某个 $c_L>0$。

换用纵向中线，同理得 $\Gamma_T\leftrightarrow\Gamma_B$ 的下界。对偶格在 $p=1/2$ 时同分布；对偶格重复上述构造，得到一条连接 $\Gamma_T,\Gamma_B$ 的闭对偶路径概率至少 $c_L$。它与原格的 $\Gamma_L,\Gamma_R$ 开放路径必相交，故不能同时发生。因此

$$
c_L\le
\mathbb P(\Gamma_L\leftrightarrow\Gamma_R)
\le1-c_L.
$$

交换对边对同理。

### (1)

定义

$$
F(x,t)=\left(x,\left(1-\frac tn\right)f(x)+\frac tn g(x)\right).
$$

它把正方形下边、上边分别映到 $f,g$ 的图像。由 $f,g$ 的 $L$-Lipschitz 性及 $1\le(g-f)/n\le2$，可得

$$
\|F(u)-F(v)\|_\infty\le(L+2)\|u-v\|_\infty,
$$

且反向也有同样的双 Lipschitz 界。因此 $F$ 是常数为 $L+2$ 的双 Lipschitz 映射。对 $Q=F([0,n]^2)$ 应用 (2) 即得：连接 $f,g$ 的穿越概率属于

$$
[c_*(L+2),\,1-c_*(L+2)].
$$

## 第五题

记

$$
u_n=\mathbb P_p(H(n,2n)),\qquad
v_n=\mathbb P_p(H(n,4n)).
$$

### (1)

取五个矩形

$$
\begin{aligned}
R_1&=[0,n]\times[0,2n],&
R_2&=[0,n]\times[n,3n],&
R_3&=[0,n]\times[2n,4n],\\
R_4&=[0,2n]\times[n,2n],&
R_5&=[0,2n]\times[2n,3n].
\end{aligned}
$$

前三者看左右穿越，后二者看上下穿越。由平移和 $90^\circ$ 旋转，这五个事件的概率都等于 $u_n$。

任一 $[0,n]\times[0,4n]$ 的左右穿越，若不完全落在 $R_1,R_2,R_3$ 中，按路径纵坐标的最小值、最大值分类，必穿过高度带 $[n,2n]$ 或 $[2n,3n]$，从而给出 $R_4$ 或 $R_5$ 的上下穿越。因此由并合界，

$$
v_n\le5u_n.
$$

若 $[0,2n]\times[0,4n]$ 有左右穿越，取首次碰到 $x=n$ 前的部分和最后一次离开 $x=n$ 后的部分，它们是两条边不交的 $n\times4n$ 穿越见证。由 BK，

$$
u_{2n}\le v_n^2\le25u_n^2.
$$

### (2)

设 $u_{n_0}<1/25$，令

$$
t=25u_{n_0}\in(0,1),\qquad
\lambda=-\log t>0.
$$

由 $25u_{2m}\le(25u_m)^2$ 归纳得

$$
25u_{2^kn_0}\le t^{2^k},
\qquad
u_L\le\frac1{25}e^{-\lambda L/n_0}
\quad(L=2^kn_0).
$$

又若 $0\leftrightarrow\partial\Lambda_{2L}$，路径必穿过四条边带中的一条，故

$$
\pi(2L)\le4v_L\le20u_L.
$$

任取 $m\ge2n_0$，选 $L=2^kn_0$ 使 $2L\le m<4L$，则

$$
\pi(m)\le\pi(2L)
\le20u_L
\le\frac45e^{-\lambda L/n_0}
\le\frac45e^{-\lambda m/(4n_0)}.
$$

令 $c=\lambda/(4n_0)>0$，再增大常数覆盖小 $n$，即得

$$
\boxed{
\mathbb P_p(0\leftrightarrow\partial\Lambda_n)\le Ce^{-cn}
}.
$$

整个过程只用了一次几何的“五矩形覆盖”、一次 BK，以及一次迭代；没有直接引用亚临界指数衰减定理。
