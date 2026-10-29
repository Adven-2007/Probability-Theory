# 第一讲 模型、耦合与相变

## 1.1 Bernoulli 边渗流

### 1. 模型、配置与事件

设 $G=(V,E)$ 是图，$V$ 为顶点集，$E$ 为边集

固定 $p\in[0,1]$，每条边**独立地**以概率 $p$ 开放、以概率 $1-p$ 关闭，称为 **伯努利边渗流（Bernoulli bond percolation）**

一个**配置（configuration）**是映射

$$
\omega:E\to\{0,1\},\qquad
\omega(e)=
\begin{cases}
1,&e\text{ 开放（open）}\\
0,&e\text{ 关闭（closed）}
\end{cases}
$$

所有配置组成样本空间

$$
\Omega=\{0,1\}^{E}
$$

**事件**是满足某个条件的配置集合，例如
$$
A=\{\omega\in\Omega:\omega(e)=1\}
$$

由有限条边的状态事件生成的 $\sigma$-代数记为 $\mathcal F$。在 $(\Omega,\mathcal F)$ 上，**乘积测度** $\mathbb P_p$ 使各边状态独立，且

$$
\mathbb P_p(\omega(e)=1)=p
$$

相应的期望记为 $\mathbb E_p$

若图有限，一个指定配置 $\omega$ 恰有 $k$ 条开放边，则

$$
\mathbb P_p(\{\omega\})=p^k(1-p)^{|E|-k}
$$

无限图上的有限条边状态仍按同样的独立乘积规则计算



### 2. 开放路径、连通与开放簇

- **开放路径（open path）**：所经过的边全部开放
- **自避路径（self-avoiding path）**：不重复经过顶点的路径
- **无限自避开放路径**：无限顶点序列 $v_0,v_1,\ldots$，顶点互不相同，且每条 $v_iv_{i+1}$ 都是开放边

记号 $x\leftrightarrow y$ 表示存在连接 $x,y$ 的开放路径（长度为 $0$ 的路径允许存在，因此总有 $x\leftrightarrow x$）

顶点 $x$ 的**开放簇（open cluster）**为

$$
C(x)=\{y\in V:x\leftrightarrow y\}
$$

记 $x\leftrightarrow\infty$ 为存在从 $x$ 出发的无限自避开放路径。在局部有限图上，

$$
\{x\leftrightarrow\infty\}=\{|C(x)|=\infty\}
$$



### 3. 指标变量与并合界

事件 $A$ 的**指标变量（indicator）**定义为

$$
\mathbf1_A(\omega)=
\begin{cases}
1,&\omega\in A\\
0,&\omega\notin A
\end{cases}
$$

其期望等于事件概率：

$$
\mathbb E_p[\mathbf1_A]=\mathbb P_p(A)
$$

由 $\mathbf1_{\cup_i A_i}\le\sum_i\mathbf1_{A_i}$，得到**并合界（union bound）**

$$
\mathbb P_p\left(\bigcup_iA_i\right)\le\sum_i\mathbb P_p(A_i)
$$

它不要求事件独立，事件互斥时可取等号



### 4. 三个基本量

以下在无限、连通、局部有限的顶点传递图上，固定原点 $O$

**渗流概率**
$$
\theta(p)=\mathbb P_p(0\leftrightarrow\infty)
=\mathbb P_p(|C(0)|=\infty)
$$

它表示原点所在开放簇无限的概率

**平均簇大小（susceptibility）**
$$
\chi(p)=\mathbb E_p[|C(0)|]
=\sum_{x\in V}\mathbb P_p(0\leftrightarrow x)
$$

这是因为

$$
|C(0)|=\sum_{x\in V}\mathbf1_{\{0\leftrightarrow x\}}
$$

$\chi(p)$ 允许为 $+\infty$

**临界概率（critical probability）**
$$
p_c(G)=\inf\{p\in[0,1]:\theta(p)>0\}
$$

结合单调性，

$$
p<p_c\implies\theta(p)=0,\qquad
p>p_c\implies\theta(p)>0
$$

仅凭定义与单调性，不能确定 $\theta(p_c)$



### 5. 从有限盒到无穷远

在 $\mathbb Z^d$ 上，定义盒子及其**内顶点边界**

$$
\Lambda_n=[-n,n]^d\cap\mathbb Z^d,
$$

$$
\partial\Lambda_n
=\{x\in\Lambda_n:\exists y\notin\Lambda_n,\ x\sim y\}
$$

令

$$
A_n=\{0\leftrightarrow\partial\Lambda_n\},\qquad
\theta_n(p)=\mathbb P_p(A_n)
$$

这里表示原点能到达边界上的至少一个顶点

$$
A_n=\bigcup_{x\in\partial\Lambda_n}\{0\leftrightarrow x\}
$$

到达更远边界必须先经过较近边界，所以

$$
A_{n+1}\subseteq A_n,\qquad
\bigcap_{n\ge1}A_n=\{0\leftrightarrow\infty\}
$$

由概率的上连续性（$A_n\downarrow A\Rightarrow\mathbb P_p(A_n)\downarrow\mathbb P_p(A)$）

$$
\boxed{\theta_n(p)\downarrow\theta(p)}
$$

*König 引理：一棵每个顶点只有有限个下一层邻点、且具有任意深层次的有根树，包含一条从根出发的无限路径*

应用时，把从原点出发的有限自避开放路径作为辅助树的顶点，以“延长一步”为连接关系。局部有限性保证每条路径只有有限种延长方式，能到达任意远处保证树有任意深的层。因此存在一条无限自避开放路径



### 6. 点渗流

**点渗流（site percolation）**把独立的开放、关闭状态放在顶点上，使用开放顶点组成的路径定义连通（边渗流的随机状态放在边上）



## 1.2 一般传递图的基本概念

本节讨论固定图 $G$ 的结构，与具体配置中哪些边开放无关

### 1. 局部有限、自同构与传递性

**度数**：$\deg(x)$ 是顶点 $x$ 的邻点数

**局部有限**：每个顶点的度数有限

**自同构（automorphism）**：保持邻接关系的双射 $\gamma:V\to V$，即
$$
x\sim y\iff\gamma(x)\sim\gamma(y)
$$

所有自同构组成群 $\operatorname{Aut}(G)$

**顶点传递图（vertex-transitive graph）**：对任意 $x,y\in V$，存在 $\gamma\in\operatorname{Aut}(G)$，使
$$
\gamma(x)=y
$$

即所有顶点在图结构中地位相同（比如传递图各顶点度数相同）

例：$\mathbb Z^d$ 和正则树都是传递图



### 2. Cayley 图

设 $\Gamma$ 是群，单位元为 $e$，$S\subseteq\Gamma\setminus\{e\}$ 是有限对称生成集：

- **有限**：$|S|<\infty$
- **对称**：$S^{-1}=S$，即每个元素的逆元也属于 $S$
- **生成**：$S$ 生成整个群（由于 $S$ 对称，每个群元素都可写成 $S$ 中元素的有限乘积）

**Cayley 图** $\operatorname{Cay}(\Gamma,S)$ 定义为
$$
V=\Gamma,\qquad
E=\bigl\{\{g,gs\}:g\in\Gamma,\ s\in S\bigr\}
$$

群元素是顶点，右乘一个生成元就是沿一条边移动

- $S$ 有限，保证图局部有限
- $S$ 生成 $\Gamma$，保证图连通
- $S$ 对称，保证每一步生成元移动都有反向移动
- 图传递

例：

- $\Gamma=\mathbb Z$，$S=\{-1,1\}$ 得到整数直线图
- $\Gamma=\mathbb Z^d$，$S=\{\pm e_1,\ldots,\pm e_d\}$ 得到格子图
- $S=\{a,a^{-1},b,b^{-1}\}$ 得到 $4$-正则树

Cayley 图由群及生成集构造，并非每个传递图都是 Cayley 图



### 3. 图距离与图球

**图距离**是连接两个顶点的最短路径长度
$$
d_G(x,y)=\min\{\text{从 }x\text{ 到 }y\text{ 的路径长度}\}
$$

它按原图的边计算，不考虑开放、关闭状态

**图球**
$$
B_G(x,n)=\{y\in V:d_G(x,y)\le n\},\qquad
B_G(n)=B_G(0,n)
$$

在传递图上，自同构保持图距离，因此 $|B_G(x,n)|$ 不依赖中心 $x$

在 $\mathbb Z^d$ 中，$d_G(x,y)=\|x-y\|_1$



### 4. 增长率

对连通、局部有限的传递图，

$$
|B_G(m+n)|\le|B_G(m)|\,|B_G(n)|
$$

因此 $\log|B_G(n)|$ 是次可加序列

由 Fekete 引理，**增长率**
$$
\beta(G)=\lim_{n\to\infty}|B_G(n)|^{1/n}
$$

存在

- **指数增长**：$\beta(G)>1$
- **多项式增长**：存在常数 $C,k<\infty$，使 $|B_G(n)|\le Cn^k$（$n\ge1$）
- **中间增长**：$\beta(G)=1$，但不存在多项式上界

典型例子：

$$
|B_{\mathbb Z^d}(n)|\asymp n^d,\qquad
|B_{T_D}(n)|\asymp(D-1)^n\quad(D\ge3)
$$

其中 $T_D$ 是每个顶点度数均为 $D$ 的树

$f(n)\asymp g(n)$ 表示存在不依赖于 $n$ 的常数 $c,C>0$，使充分大的 $n$ 满足
$$
cg(n)\le f(n)\le Cg(n)
$$



## 1.3 单调耦合

### 1. 配置的偏序与递增事件

对两个配置，定义**逐坐标偏序**

$$
\omega\le\eta
\iff
\omega(e)\le\eta(e)\quad\text{对每条边 }e
$$

即 $\omega$ 中所有开放边在 $\eta$ 中仍然开放，$\eta$ 可以有更多开放边

事件 $A$ 称为**递增事件**，如果

$$
\omega\in A,\quad\omega\le\eta
\quad\Longrightarrow\quad\eta\in A
$$

即事件一旦发生，再打开一些边不会使它失效

例：$\{0\leftrightarrow x\}$、$\{0\leftrightarrow\partial\Lambda_n\}$、$\{|C(0)|\ge m\}$、$\{0\leftrightarrow\infty\}$ 都是递增事件

递减事件则在关闭更多边后仍然成立



### 2. 标准单调耦合

给每条边分配独立随机数

$$
U_e\sim\operatorname{Unif}[0,1]
$$

并用同一批随机数同时定义所有参数下的配置

$$
\boxed{\omega_p(e)=\mathbf1_{\{U_e\le p\}}}
$$

**分布正确**：$\mathbb P(U_e\le p)=p$，且不同边的状态独立，因此
$$
\omega_p\sim\mathbb P_p
$$

**逐配置有序**：若 $p\le q$，则 $U_e\le p$ 蕴含 $U_e\le q$，所以
$$
\omega_p\le\omega_q
$$

这种在同一个概率空间上构造不同参数配置的方法，称为**标准单调耦合**

每个配置内部的边相互独立，但不同参数下的配置共享随机数



### 3. 递增事件概率的单调性

若 $A$ 递增且 $p\le q$，则

$$
\omega_p\in A\implies\omega_q\in A
$$

因此

$$
\boxed{\mathbb P_p(A)\le\mathbb P_q(A)}
$$

特别地，得到 $\theta(p)$ 单调不减



## 1.4 临界概率的非平凡性

**定理**：对每个 $d\ge2$，
$$
\boxed{0<p_c(\mathbb Z^d)<1}
$$



### 1. 下界：自避路径计数

在 $\mathbb Z^d$ 中，每个顶点有 $2d$ 个邻点。从原点出发、长度为 $n$ 的自避路径数至多为 $(2d)^n$，每条指定路径全部开放的概率为 $p^n$

若 $0\leftrightarrow\partial\Lambda_n$，则存在一条从原点出发、长度为 $n$ 的自避开放路径（取通向边界的自避路径的前 $n$ 条边）

由并合界，

$$
\mathbb P_p(0\leftrightarrow\partial\Lambda_n)
\le(2d)^np^n=(2dp)^n
$$

当 $p<1/(2d)$ 时，右侧趋于零，因此

$$
\theta(p)=0,\qquad p_c(\mathbb Z^d)\ge\frac1{2d}>0
$$

更精细地，第一步至多有 $2d$ 个选择，此后每一步不能立即返回，故路径数至多为 $2d(2d-1)^{n-1}$，可改进为

$$
p_c(\mathbb Z^d)\ge\frac1{2d-1}
$$



### 2. 平面对偶格子

**平面对偶格子**
$$
(\mathbb Z^2)^*=\mathbb Z^2+\left(\frac12,\frac12\right)
$$

在原格子每个单位正方形中心放置一个顶点，共享一条边的两个正方形对应的中心相连

每条原边 $e$ 对应唯一的**对偶边** $e^*$，后者垂直穿过 $e$ 的中点

定义**对偶配置**为

$$
\omega^*(e^*)=1-\omega(e)
$$

即原边关闭当且仅当对偶边开放，因此对偶边独立地以概率 $1-p$ 开放

简单回路：除起点与终点重合外，不重复经过顶点的闭合路径

若 $C(0)$ 有限，其边界边全部关闭，且对应的对偶边中包含一条包围原点的简单开放回路。因此

$$
\{|C(0)|<\infty\}
\subseteq
\{\text{存在包围原点的开放对偶回路}\}
$$



### 3. 上界：Peierls 论证

记长度为 $m$、包围原点的简单对偶回路数为 $N_m$

每条回路穿过正水平半轴。若交点横坐标为 $n+\tfrac12$，回路的水平跨度至少为 $n+1$，故长度至少为 $2(n+1)+2$。因此，对固定长度 $m$，可能的交点边至多有 $m$ 条

选定一条交点边并固定向上的行进方向后，其余每一步至多有 $4$ 个选择。将所有走法都计入，得到粗略上界

$$
N_m\le m4^m
$$

每条指定回路包含 $m$ 条不同的边，全部对偶边开放的概率为 $(1-p)^m$。由并合界，

$$
1-\theta(p)
\le\sum_{m\ge4}N_m(1-p)^m
\le\sum_{m\ge4}m[4(1-p)]^m
$$

令 $r=4(1-p)$。当 $0\le r<1$ 时，

$$
\sum_{m\ge4}mr^m\le\sum_{m\ge1}mr^m
=\frac{r}{(1-r)^2}
$$

因此存在 $p<1$ 使 $\theta(p)>0$，即 $p_c(\mathbb Z^2)<1$

对 $d\ge2$，$\mathbb Z^d$ 包含二维坐标平面，增加边不会破坏开放连接，故

$$
p_c(\mathbb Z^d)\le p_c(\mathbb Z^2)<1
$$

结合下界，得到 $0<p_c(\mathbb Z^d)<1$



### 4. 割集与广义 Peierls 论证

在无限、连通、局部有限图 $G=(V,E)$ 上，边集 $K\subseteq E$ 称为从原点到无穷远的**割集（cutset）**，如果删除 $K$ 后，原点在 $(V,E\setminus K)$ 中所在的连通分量有限。若 $K$ 的任何真子集都不再是割集，则称 $K$ 为**极小割集**

顶点集 $S$ 的边界边集为

$$
\partial_E S=\{xy\in E:x\in S,\ y\notin S\}
$$

若 $C(0)$ 有限，则：

- $\partial_E C(0)$ 中的边全部关闭
- 删除 $\partial_E C(0)$ 后，原点被限制在有限集 $C(0)$ 内，因此它是割集
- 局部有限性保证该边集有限，从中逐步去掉多余边，可得到一个全部关闭的极小割集

**命题**：记大小为 $m$ 的极小割集数为 $c_m$。若存在常数 $A<\infty$，使 $c_m\le A^m$ 对所有 $m\ge1$ 成立，则 $p_c(G)<1$

> **证明**
>
> 每个大小为 $m$ 的指定割集全部关闭的概率为 $(1-p)^m$，所以
> $$
> 1-\theta(p)
> \le\sum_{m\ge1}c_m(1-p)^m
> \le\sum_{m\ge1}[A(1-p)]^m
> $$
>
> 取 $p$ 足够接近 $1$，使 $r=A(1-p)<1/2$，则
>
> $$
> 1-\theta(p)\le\frac r{1-r}<1
> $$
>
> 故 $\theta(p)>0$，从而 $p_c(G)<1$
>
> 注：这里 $c_m\le A^m$ 是命题的前提，需要另行验证



## 1.5 树上的精确计算

### 1. 正则树与分支结构

**$D$-正则树** $T_D$ 是每个顶点度数均为 $D$ 的连通无环图，以下设 $D\ge3$

选定根 $O$ 后：

- 根有 $D$ 个前向邻点
- 其他顶点除去通向根的方向，有 $D-1$ 个前向邻点
- 不同前向子树互不相交，因此使用它们各自边集定义的事件相互独立



### 2. 失败概率（最小不动点与临界值）

令 $q$ 为从一个顶点沿指定前向边及其后方子树无法连到无穷远的概率（包含第一条边关闭的情况），则
$$
q=1-p+pq^{D-1}
$$

$q$ 是 $F(t)=1-p+pt^{D-1}$ 在 $[0,1]$ 上的最小不动点，且

$$
\boxed{p_c(T_D)=\frac1{D-1}}
$$

$$
\theta_{T_D}(p)=1-q^D
$$



**证明**

**1. 分枝结构与有限深度递推**

探索开放簇时，每个已到达的非根顶点，通过其 $D-1$ 条前向边新到达的顶点数服从

$$
\operatorname{Bin}(D-1,p)
$$

不同顶点的前向边集互不相交，这对应Galton–Watson 分枝过程：每个个体独立地产生下一代，平均数量为 $(D-1)p$

令 $q_n$ 为沿指定前向方向无法走到深度 $n$ 的概率，约定 $q_0=0$

失败分为两个互斥情况：第一条边关闭；第一条边开放但之后的 $D-1$ 个前向分支都无法再走到深度 $n$

$$
q_{n+1}=1-p+pq_n^{D-1}=F(q_n)
$$

**2. 实际失败概率是最小不动点**

到达更深层的要求更强，因此 $q_n$ 单调递增。由局部有限性，

$$
q_n\uparrow q
$$

由 $F$ 连续，

$$
q=\lim_{n\to\infty}q_{n+1}
=\lim_{n\to\infty}F(q_n)=F(q)
$$

任取不动点 $r\in[0,1]$，即 $F(r)=r$。由于 $q_0=0\le r$ 且 $F$ 单调递增，归纳得到 $q\le r$

因此 $q$ 为最小不动点

**3. 判断存活的临界条件**

记

$$
h(t)=F(t)-t=1-p+pt^{D-1}-t
$$

有

$$
h(0)=1-p>0,\qquad h(1)=0,\qquad
h'(t)=p(D-1)t^{D-2}-1
$$

- 若 $p(D-1)\le1$，则对 $0\le t<1$，有 $h'(t)<0$，因此 $F(t)=t$ 在 $[0,1]$ 内只有解 $1$，即 $q=1$

- 若 $p(D-1)>1$，则 $h'(1)>0$，由连续性存在 $r\in(0,1)$ 使 $h(r)=0$，因此最小不动点 $q<1$

**4. 回到原树的根**

根有 $D$ 个独立方向，每个方向失败的概率为 $q$，因此

$$
\theta_{T_D}(p)=1-q^D
$$

结合上述结论，得到

$$
\theta_{T_D}(p)=0\quad\Longleftrightarrow\quad (D-1)p\le1
$$

$$
\theta_{T_D}(p)>0\quad\Longleftrightarrow\quad (D-1)p>1
$$

因此 $p_c(T_D)=\frac{1}{D-1}$，且临界点处也几乎必然没有无限开放簇



### 3. 平均簇大小

距离根恰好为 $n\ge1$ 的顶点数为 $D(D-1)^{n-1}$。根到每个这样的顶点只有一条路径，连通概率为 $p^n$，因此

$$
\begin{aligned}
\chi(p)
&=1+\sum_{n\ge1}D(D-1)^{n-1}p^n\\
&=1+Dp\sum_{j\ge0}[(D-1)p]^j
\end{aligned}
$$

当 $p<p_c$ 时，

$$
\boxed{\chi(p)=1+\frac{Dp}{1-(D-1)p}}
$$

当 $p\uparrow p_c$ 时，$\chi(p)\to\infty$；在 $p=p_c$ 处，上述级数发散，因此 $\chi(p_c)=\infty$

临界点处开放簇几乎必然有限，但其平均大小无限



### 4. 超临界时的无限簇数目

当 $p_c(T_D)<p<1$ 时，$T_D$ 上几乎必然存在无穷多个无限开放簇

**证明**

选取一条无限射线，沿射线各顶点选择一个离开射线的分支。由于 $D\ge3$，可得到无穷多个互不相交的前向子树

每个子树根在子树内部连到无穷远的概率为

$$
\alpha=1-q^{D-1}>0
$$

令 $A_k$ 表示第 $k$ 棵子树同时满足：与射线相接的边关闭；子树根在内部连到无穷远

这些事件使用互不相交的边集，因此独立，且

$$
\mathbb P_p(A_k)=(1-p)\alpha=:a>0
$$

对任意固定的 $N$，

$$
\mathbb P_p\left(\bigcap_{k=N}^{\infty}A_k^c\right)
=\lim_{m\to\infty}(1-a)^m=0
$$

“只有有限多个 $A_k$ 发生”等价于“存在某个 $N$，此后全部失败”，因此几乎必然有无穷多个 $A_k$ 发生

每次发生都产生一个被关闭边与外界隔开的无限簇，不同子树产生的簇彼此不连通

注： $p=1$ 时，整棵树全部开放，只有一个无限簇