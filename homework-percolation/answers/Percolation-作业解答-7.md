# 渗流作业七解答

本讲在三角格点 $T$ 上讨论临界点渗流（$p=\frac12$）。记号沿用题设：$\Lambda_r$ 是半径 $r$ 的六边形盒，$\partial\Lambda_r$ 为内顶点边界，

$$
A_1(r,R)=\{\Lambda_r\leftrightarrow\partial\Lambda_R\},\qquad
\pi(r,R)=\mathbb P(A_1(r,R)),\qquad \pi(R)=\pi(1,R).
$$

这里的主线是：

1. 用 **RSW/FKG** 在环域中造回路、造一臂；
2. 用 **小半盒 + 外侧半环域 + BK** 控制单臂数、接触点和二臂；
3. 用 **“最右接触点”和平面分离** 把连续量 $N_n$ 与不连续量 $K_n,M_n$ 联系起来。

下面把重复出现的“固定长宽比矩形有统一正穿越概率”简称为 RSW。

## 第一题

### (1)

由 RSW 和 FKG，可以用四个长宽比有界的矩形穿过环域 $\Lambda_{2r}\setminus\Lambda_r$，并把它们的穿越在角部接起来，得到围绕原点的开放回路。封闭颜色同样处理，得到闭回路。因此存在绝对常数 $c_0>0$，使所有 $r\ge1$：

$$
\mathbb P(\Lambda_{2r}\setminus\Lambda_r\text{ 中有环绕原点的开回路})\ge c_0,
$$

闭回路同样成立。

再用一个连接环域内、外的固定长宽比走廊和 RSW，得 $\pi(r,4r)\ge c_1>0$；若出现一条闭点（匹配对偶）的横断走廊，就阻断开放的一臂，故同理有 $\pi(r,4r)\le1-c_1$。于是

$$
c_0\le\pi(r,4r)\le1-c_0
$$

（必要时把 $c_0$ 取小）。

直观上：RSW 告诉我们临界尺度变化 $2$ 倍或 $4$ 倍时，事情只会以常数为代价发生或失败。

### (2)

这一问是下面拟乘性的直接推论：取 $s=R$ 比较 $\pi(r,R)$ 与 $\pi(r,2R)$，取 $s=r/2$ 比较 $\pi(r,R)$ 与 $\pi(r/2,R)$，再用

$$
\pi(R,2R)\asymp1,\qquad
\pi(r/2,r)\asymp1.
$$

于是对 $r\le R/4$ 有

$$
\pi(r,2R)\asymp\pi(r,R),\qquad
\pi(r/2,R)\asymp\pi(r,R).
$$

### (3)

存在 $C\ge1$，使对 $1\le r\le s\le R$,

$$
\boxed{
C^{-1}\pi(r,s)\pi(s,R)
\le\pi(r,R)
\le C\pi(r,s)\pi(s,R).
}
$$

**上界**：一条从 $\Lambda_r$ 通到 $\partial\Lambda_R$ 的开放路径，截下它在 $\partial\Lambda_s$ 前后的两段，得到同一个开放簇中两条边不交的见证。由 BK 不等式，

$$
\pi(r,R)\le \pi(r,s)\pi(s,R).
$$

**下界**：这是标准的 RSW 粘接论证。在中间尺度两侧放若干固定长宽比的走廊和环绕原点的回路，用 FKG 要求它们同时发生，就能把内、外两段一臂接成一条从 $\Lambda_r$ 到 $\partial\Lambda_R$ 的开放路径。事件数只取决于 $s$ 与两侧尺度的比，所以代价是常数倍。

这里的“常数倍”正是关键：RSW 允许的代价只取决于尺度比，而不取决于绝对尺度。

### (4)

固定整数 $L\ge4$，记

$$
q(L)=\lim_{m\to\infty}\pi(m,Lm)\in(0,1),\qquad
\underline a=\liminf_{R\to\infty}\frac{-\log\pi(R)}{\log R},\quad
\overline a=\limsup_{R\to\infty}\frac{-\log\pi(R)}{\log R}.
$$

把尺度沿 $1,L,L^2,\ldots,L^k$ 分解，反复使用拟乘性：

$$
C^{-(k-1)}\prod_{j=0}^{k-1}\pi(L^j,L^{j+1})
\le\pi(L^k)
\le C^k\prod_{j=0}^{k-1}\pi(L^j,L^{j+1}).
$$

当 $j\to\infty$ 时每个因子趋于 $q(L)$。取对数、除以 $k\log L$ 再令 $k\to\infty$，得到

$$
\frac{-\log q(L)-\log C}{\log L}
\le\underline a\le\overline a\le
\frac{-\log q(L)+\log C}{\log L}.
\tag{1}
$$

对一般 $R$，取 $L^{k}\le R<L^{k+1}$，用 $\pi$ 关于外半径的单调性把 $R$ 夹在相邻两个几何尺度之间，便可以把上面的结论从子列 $R=L^k$ 移到所有 $R$。

### (5)

把题设的 $q(L)=L^{-5/48+o(1)}$ 代入 (1)，再令 $L\to\infty$：

$$
-\frac{\log q(L)}{\log L}\longrightarrow\frac5{48},
\qquad
\frac{\log C}{\log L}\longrightarrow0.
$$

所以下界和上界都收敛到 $5/48$，于是

$$
\boxed{
\pi(R)=R^{-5/48+o(1)}.
}
$$

这条路线把“连续极限里才知道的 $q(L)$”通过拟乘性翻译成了所有尺度上的单臂指数。

## 第二题

记 $H_r=\Lambda_r\cap\{\operatorname{Im}z\ge0\}$，其外边界为上、左、右三边；$I_n=[-n/2,n/2]\cap\mathbb Z$。对 $x\in I_n$，

$$
E_x=\{x\text{ 在 }H_n\text{ 内经开放路连到外边界}\},\qquad
N_n=\sum_{x\in I_n}\mathbf 1_{E_x}.
$$

已知半平面单臂估计

$$
\mathbb P(0\leftrightarrow\text{外边界 in }H_R)\asymp R^{-1/3},
$$

半环域 $H_R\setminus H_r$ 中的开穿越概率 $\asymp(r/R)^{1/3}$。

### (1)

对 $x\in I_n$，有包含关系

$$
x+H_{\lfloor n/2\rfloor}\subset H_n\subset x+H_{2n}.
$$

于是

$$
\mathbb P(x\leftrightarrow\partial(x+H_{\lfloor n/2\rfloor}))
\ge\mathbb P(E_x)
\ge\mathbb P(x\leftrightarrow\partial(x+H_{2n})).
$$

由平移不变性和半平面单臂估计，两边都同阶于 $n^{-1/3}$，所以对 $x\in I_n$ 一致地

$$
\boxed{\mathbb P(E_x)\asymp n^{-1/3}.}
$$

$I_n$ 有 $\asymp n$ 个点，故

$$
\boxed{\mathbb E N_n\asymp n^{2/3}.}
$$

这不是覆盖整个半平面，而是只数底边上那些连到外面的“入口”。

### (2)

对 $x\ne y\in I_n$，记 $d=|x-y|$。若 $E_x,E_y$ 都发生，则从两点出发的两条开放路径都要先走出各自半径为 $\asymp d$ 的小半盒：这给出两个局部的半平面一臂，各约 $d^{-1/3}$。两个小半盒互不相交，故局部部分给出 $d^{-2/3}$ 的因子。

走出小半盒之后，还至少要有一条路把其中一个点从半径 $d$ 的量级继续接到 $\partial H_n$。半环域穿越估计给出因子 $(d/n)^{1/3}$。合并得

$$
\boxed{
\mathbb P(E_x\cap E_y)
\le C\,n^{-1/3}d^{-1/3}
\qquad(x\ne y).
}
$$

当 $d$ 有界时直接用 $\mathbb P(E_x)\le Cn^{-1/3}$；当 $d\asymp n$ 时上面的两个局部臂已给出 $n^{-2/3}$，也与公式一致。关键是：**两个小半盒互不相交，外侧半环域只负责把至少一条臂送得更远；两条开路在更外面允许汇合，只会使估计变松。**

### (3)

由

$$
N_n^2=\sum_{x,y\in I_n}\mathbf 1_{E_x\cap E_y}
$$

及 (1)(2)，将和按 $d=|x-y|$ 分组。对角线 $x=y$ 的贡献是

$$
\sum_{x\in I_n}\mathbb P(E_x)=\mathbb E N_n\asymp n^{2/3}.
$$

对每个 $d\ge1$，距离为 $d$ 的有序点对至多 $O(n)$ 个，故非对角贡献至多

$$
\sum_{d=1}^{\lfloor n\rfloor}O(n)\,C n^{-1/3}d^{-1/3}
\le C'n^{2/3}\sum_{d=1}^{n}d^{-1/3}
\le C''n^{4/3}.
$$

另一方面，由 Cauchy–Schwarz，

$$
\mathbb E N_n^2\ge(\mathbb E N_n)^2\gtrsim n^{4/3}.
$$

于是

$$
\boxed{\mathbb E N_n^2\asymp n^{4/3}.}
$$

这里 $x=y$ 的项是 $\mathbb P(E_x)$，不是“两个不同点的联合概率”；不能把 (2) 的 $x\ne y$ 公式直接套到对角线上。

### (4)

对 $X\ge0$ 且 $0<\mathbb E X^2<\infty$，有

$$
\mathbb E X
=\mathbb E[X;X<\mathbb E X/2]+\mathbb E[X;X\ge\mathbb E X/2]
$$

$$
\le\frac{\mathbb E X}{2}
+\sqrt{\mathbb E X^2}\sqrt{\mathbb P(X\ge\mathbb E X/2)}.
$$

整理即得

$$
\mathbb P\left(X\ge\frac{\mathbb E X}{2}\right)
\ge\frac{(\mathbb E X)^2}{4\mathbb E X^2}.
$$

取 $X=N_n$，并用 (1)(3)，得到存在 $a>0,\delta_0>0$ 使

$$
\mathbb P(N_n\ge an^{2/3})\ge\delta_0.
$$

另一方面，由 Markov 不等式和 $\mathbb E N_n\le C_1n^{2/3}$，可取足够大的 $b>a$，使

$$
\mathbb P(N_n>bn^{2/3})\le\frac{C_1}{b}<\frac{\delta_0}{2}.
$$

于是

$$
\mathbb P(an^{2/3}\le N_n\le bn^{2/3})\ge\delta>0.
$$

### (5)

由 RSW 与 FKG，可在 $H_n$ 的左、上、右三条窄带中同时构造闭点（匹配对偶）穿越，并把它们接成一条从两侧实轴出发、从上方包围 $I_n$ 的闭屏风。它的出现概率至少为某个 $c_0>0$。一旦出现，任何从 $I_n$ 出发的开放路径都必须碰到这层闭点，故不能到达外边界，即 $N_n=0$。因此

$$
\mathbb P(N_n=0)\ge c_0>0.
$$

记 $p_0=\mathbb P(N_n=0)$，$m_n=\mathbb E N_n$。由

$$
m_n=\mathbb E[N_n;N_n>0]
\le\sqrt{\mathbb E N_n^2}\sqrt{1-p_0}
$$

得

$$
\mathbb E N_n^2\ge\frac{m_n^2}{1-p_0}.
$$

于是

$$
\operatorname{Var}(N_n)
=\mathbb E N_n^2-m_n^2
\ge m_n^2\frac{p_0}{1-p_0}
\gtrsim n^{4/3},
$$

而 $\operatorname{Var}(N_n)\le\mathbb E N_n^2\lesssim n^{4/3}$，故

$$
\boxed{\operatorname{Var}(N_n)\asymp n^{4/3}.}
$$

由 $\mathbb P(N_n=0)\ge c_0$ 和 $\mathbb P(N_n\ge an^{2/3})\ge\delta_0$，归一化后的 $N_n/n^{2/3}$ 不可能依概率收敛到某个确定常数：若它收敛到 $0$，就与后一个下界矛盾；若它收敛到正数，就与前一个概率下界矛盾。因此边界接触点数仍有非平凡涨落。

## 第三题

称 $x$ 具有延伸至尺度 $n$ 的异色二臂，如果在 $x+H_n$ 中，从 $x$ 出发有一条开放点到外边界，从 $x+1$ 出发有一条闭点到外边界。记其概率为

$$
\beta_n=\mathbb P(x\text{ 具有延伸至尺度 }n\text{ 的异色二臂}),
$$

由平移不变性与 $x$ 无关。

### (1)

在 $H_{2n}$ 中取左、右两个竖条带：

$$
S_L=\Bigl\{[-n/2,-n/4]\times[0,2n]\Bigr\},\qquad
S_R=\Bigl\{[n/4,n/2]\times[0,2n]\Bigr\}.
$$

它们的宽度约 $n/4$、高度 $2n$，长宽比固定。由 RSW，$S_L$ 中有开放上下穿越的概率至少为 $c_1$；由颜色对称性和 RSW，$S_R$ 中有闭点上下穿越的概率也至少为 $c_1$。两带不相交，对应的事件独立，同时发生的概率至少为

$$
c_1^2=:c>0.
$$

### (2)

在 (1) 的事件中，取 $S_L$ 的开放穿越所在的开放簇。它从底边出发并到达 $H_{2n}$ 的上边界，因而在底边有接触点，且属于一个跨越簇。令 $x$ 为这个簇在实轴上的最右接触点。

右侧的闭点竖穿形成一堵从底到顶的墙，所以这个簇不可能越过它，从而 $x\in I_n$。又 $x$ 是底边最右的开放接触点，因而 $x+1$ 是闭点；沿这个开簇的右侧轮廓（或由平面对偶的界面）可得一条从 $x+1$ 到外边界的闭点路径。同时从 $x$ 到上边界的开放路径给出开放臂。因此 $x$ 具有延伸至尺度 $n$ 的异色二臂。

于是 (1) 的事件蕴含“存在某个 $x\in I_n$ 具有异色二臂”。所有 $x$ 的概率都为 $\beta_n$，由并合界，

$$
c\le\sum_{x\in I_n}\beta_n=|I_n|\beta_n,
$$

故

$$
\boxed{\beta_n\ge\frac{c}{|I_n|}\asymp\frac1n.}
$$

### (3)

设 $K_n$ 为 $H_n$ 中同时接触 $I_n$ 与外边界的开放簇数。若 $K_n=0$，则没有任何底边点能连到外边界，所以 $N_n=0$；由第二题 (5)，

$$
\mathbb P(K_n=0)\ge\mathbb P(N_n=0)\ge c_0.
$$

令 $\mathcal A=\{K_n\ge1\}$，则 $\mathbb P(\mathcal A)\le1-c_0=:\lambda<1$。

若 $K_n\ge k$，可从 $k$ 个不同的跨越簇中各选一条开放路径；不同簇的路径互不相交，所以这是 $\mathcal A$ 的 $k$ 重不交发生。由 BK，

$$
\mathbb P(K_n\ge k)\le\mathbb P(\mathcal A)^k\le\lambda^k.
$$

于是

$$
\mathbb E K_n=\sum_{k\ge1}\mathbb P(K_n\ge k)
\le\sum_{k\ge1}\lambda^k
=\frac{\lambda}{1-\lambda}<\infty.
$$

### (4)

设 $M_n$ 为 $I_n$ 中具有延伸至尺度 $2n$ 的异色二臂的点数。

若 $x\in I_n$ 具有延伸至尺度 $2n$ 的二臂，则其开放臂从 $x$ 一直走到 $x+H_{2n}$ 的外边界；这段路径必穿过 $\partial H_n$，所以 $x$ 所在的簇在 $H_n$ 中是跨越簇。并且从 $x+1$ 出发的闭臂挡住了它右边所有可能的底边接触点，故 $x$ 正是这个跨越簇的最右实轴接触点。

一个跨越簇只有一个最右接触点，所以不同 $x$ 对应不同跨越簇。于是

$$
\boxed{M_n\le K_n.}
$$

另一方面，由平移不变性，

$$
\mathbb E M_n=|I_n|\,\beta_{2n}\asymp n\,\beta_{2n}.
$$

由 (3) 的 $\mathbb E K_n\le C$ 及 $M_n\le K_n$，得 $\beta_{2n}\le C'/n$。结合前面 $\beta_n\ge c/n$ 和尺度单调性，得到

$$
\boxed{\beta_n\asymp\frac1n,\qquad
\lim_{n\to\infty}\frac{-\log\beta_n}{\log n}=1.}
$$

这条结论的图景是：给定底边上的一个点，要同时向外面伸出一条开臂和一条相邻的闭臂，其代价只有 $1/n$；这正是半平面二臂指数 $1$。

### (5)

由 (4)，

$$
\mathbb E M_n=|I_n|\beta_{2n}\asymp n\cdot\frac1n\asymp1.
$$

由 $M_n\le K_n$ 和 $\mathbb E K_n\le C$，得到 $\mathbb E K_n\asymp1$（下界来自 $\mathbb E K_n\ge\mathbb E M_n$）。

若 $x\in I_n$ 具有延伸至尺度 $2n$ 的异色二臂，则特别地 $x$ 能连到 $H_n$ 的外边界，所以该事件包含于 $E_x$。由第二题 (1)，$\mathbb P(E_x)\asymp n^{-1/3}$；又 (4) 给出

$$
\mathbb P(x\text{ 有二臂到尺度 }2n)=\beta_{2n}\asymp\frac1n.
$$

因此

$$
\boxed{
\mathbb P(x\text{ 有二臂到尺度 }2n\mid E_x)
=\frac{\beta_{2n}}{\mathbb P(E_x)}
\asymp\frac{n^{-1}}{n^{-1/3}}
=n^{-2/3}.
}
$$

这说明：一个已经到达外边界、从而被计入 $N_n$ 的底边点，再在更小的 $H_n$ 尺度上成为“最右端两色边界点”的概率是 $n^{-2/3}$。三条指数
$$
-\frac13,\qquad -1,\qquad -\frac23
$$
正好满足
$$
-\frac13=(-1)+\frac23
$$
的“臂概率相乘”关系，体现了第二、三题之间的内在一致性。
