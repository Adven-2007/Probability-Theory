# 渗流作业一解答

记 $\theta_G(p)=\mathbb P_p(o\leftrightarrow\infty)$，$p_c(G)=\inf\{p:\theta_G(p)>0\}$。各边独立地以概率 $p$ 开放



## 第一题：直线与有限宽条带

### （1）证明 $p_c(\mathbb Z)=1$

固定 $p<1$。若原点能连到无穷远，则对每个 $n$，它至少能到达 $n$ 或 $-n$ 中的一个

在整数直线上，连接 $0$ 与 $n$ 的唯一自避路径含 $n$ 条边，因此

$$
\theta_{\mathbb Z}(p)
\le\mathbb P_p(0\leftrightarrow n)+\mathbb P_p(0\leftrightarrow -n)
=2p^n\longrightarrow0
$$

故所有 $p<1$ 都有 $\theta_{\mathbb Z}(p)=0$。当 $p=1$ 时所有边开放，所以

$$
\boxed{p_c(\mathbb Z)=1}
$$

### （2）证明 $p_c(S_k)=1$

设 $S_k=\mathbb Z\times\{0,1,\ldots,k\}$，固定 $p<1$

对每个整数 $j$，记 $K_j$ 为第 $j$ 列与第 $j+1$ 列之间的全部 $k+1$ 条水平边，令

$$
A_j=\{K_j\text{ 中的边全部关闭}\}
$$

则 $\mathbb P_p(A_j)=(1-p)^{k+1}=:a>0$。不同 $K_j$ 互不相交，所以这些事件独立

向右连续 $m$ 个截面都未完全关闭的概率为 $(1-a)^m\to0$。因此几乎必然在原点右侧存在一个完全关闭的截面；左侧同理

两侧关闭的截面将原点限制在有限多列、每列 $k+1$ 个顶点的区域内。因此 $\theta_{S_k}(p)=0$。当 $p=1$ 时整条带连通，故

$$
\boxed{p_c(S_k)=1}
$$



## 第二题：递减版本的 Harris–FKG

若 $f,g$ 是有界递减函数，则 $-f,-g$ 均递增。对它们使用 Harris–FKG，

$$
\mathbb E_p[(-f)(-g)]\ge\mathbb E_p[-f]\mathbb E_p[-g]
$$

即

$$
\boxed{\mathbb E_p[fg]\ge\mathbb E_p[f]\mathbb E_p[g]}
$$

若 $f$ 递增、$g$ 递减，则对 $f,-g$ 使用 FKG，得到

$$
-\mathbb E_p[fg]\ge-\mathbb E_p[f]\mathbb E_p[g]
$$

所以

$$
\mathbb E_p[fg]\le\mathbb E_p[f]\mathbb E_p[g]
$$

特别地，若事件 $A$ 递增、$B$ 递减，取 $f=\mathbf1_A$、$g=\mathbf1_B$，得到

$$
\boxed{\mathbb P_p(A\cap B)\le\mathbb P_p(A)\mathbb P_p(B)}
$$



## 第三题：证明 $p_c(\mathbb Z^d)\ge1/(2d-1)$

从原点出发，长度为 $n\ge1$ 的自避路径数至多为

$$
2d(2d-1)^{n-1}
$$

因为第一步最多有 $2d$ 个选择，此后每步至少不能沿来时的边立即返回

若原点属于无限开放簇，则存在从原点出发、长度为 $n$ 的自避开放路径。每条指定路径全部开放的概率为 $p^n$，故由并合界，

$$
\theta(p)\le2d(2d-1)^{n-1}p^n
=\frac{2d}{2d-1}[(2d-1)p]^n
$$

当 $p<1/(2d-1)$ 时，右侧趋于零，因此

$$
\boxed{p_c(\mathbb Z^d)\ge\frac1{2d-1}}
$$



## 第四题：证明 $p_c(\mathbb Z^d)\le3/4$

只需在 $\mathbb Z^2$ 上证明：对每个 $p>3/4$，有 $\theta(p)>0$。固定这样的 $p<1$，并采用对偶边开放当且仅当原边关闭的约定

### 1. 控制长对偶回路

若 $C(0)$ 有限，则存在包围原点的简单开放对偶回路

记长度为 $m$、包围原点的简单对偶回路数为 $N_m$。每条回路穿过正水平半轴。若交点横坐标为 $j+1/2$，则回路水平跨度至少为 $j+1$，总长度至少为 $2(j+1)+2$，因此交点边的位置至多有 $m$ 种

选定交点边并规定向上经过该边，后续走法数可粗略控制为 $4^m$，所以

$$
N_m\le m4^m
$$

一条指定回路全部对偶边开放的概率为 $(1-p)^m$。令 $r=4(1-p)<1$，则

$$
\sum_{m\ge4}N_m(1-p)^m\le\sum_{m\ge4}mr^m<\infty
$$

因此可取整数 $M\ge4$，使

$$
\sum_{m>M}mr^m<1
$$

令 $A_M$ 为不存在长度大于 $M$、包围原点的开放对偶回路的事件。由并合界，

$$
\mathbb P_p(A_M)\ge1-\sum_{m>M}mr^m>0
$$

### 2. 排除剩余的短回路

长度不超过 $M$ 且包围原点的简单对偶回路只有有限多条。令 $F_M$ 为这些回路的对偶边所对应的全部原边组成的有限边集，并令

$$
B_M=\{F_M\text{ 中所有原边开放}\}
$$

则 $\mathbb P_p(B_M)=p^{|F_M|}>0$，且在 $B_M$ 上不存在长度不超过 $M$ 的包围原点的开放对偶回路

$A_M,B_M$ 对原边配置都是递增事件：打开原边只会关闭对偶边，不会产生新的开放对偶回路。由 FKG，

$$
\mathbb P_p(A_M\cap B_M)
\ge\mathbb P_p(A_M)\mathbb P_p(B_M)>0
$$

在交集上，任何长度的包围原点的开放对偶回路都不存在，因此 $C(0)$ 必无限。故

$$
\theta_{\mathbb Z^2}(p)\ge\mathbb P_p(A_M\cap B_M)>0
$$

对每个 $p>3/4$ 都成立，得到 $p_c(\mathbb Z^2)\le3/4$。最后利用二维坐标平面嵌入，

$$
\boxed{p_c(\mathbb Z^d)\le p_c(\mathbb Z^2)\le\frac34}
$$

注：$p>3/4$ 只保证回路概率级数收敛，不保证整个级数小于 $1$。先控制长回路的尾和，再排除有限多个短回路，是此处所需的额外步骤



## 第五题：最大度数为 $D$ 的一般图

设 $G$ 无限、连通，且每个顶点的度数不超过 $D$。此时必有 $D\ge2$

从固定顶点 $o$ 出发、长度为 $n$ 的自避路径数至多为

$$
D(D-1)^{n-1}
$$

若 $o$ 属于无限开放簇，由局部有限性，存在任意长度的自避开放路径。因此

$$
\theta_G(p)\le D(D-1)^{n-1}p^n
=\frac D{D-1}[(D-1)p]^n
$$

当 $p<1/(D-1)$ 时，令 $n\to\infty$ 得 $\theta_G(p)=0$，所以

$$
\boxed{p_c(G)\ge\frac1{D-1}}
$$

证明只使用最大度数上界，不要求图传递，也不要求每个顶点度数恰好等于 $D$

