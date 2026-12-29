# 第八讲 噪声敏感性、SLE 与相关渗流

## 8.1 布尔函数的 Fourier 展开

### 1. 字符、正交性与 Parseval 等式

设 $f:\{-1,1\}^m\to\mathbb R$，在均匀乘积测度下定义字符

$$
\chi_S(\omega)=\prod_{i\in S}\omega_i,\qquad S\subseteq[m]
$$

则 $f$ 可以展开为

$$
\boxed{
f=\sum_{S\subseteq[m]}\widehat f(S)\chi_S,
\qquad
\widehat f(S)=\mathbb E[f\chi_S]
}
$$

这些字符构成正交基：若 $S\ne T$，乘积 $\chi_S\chi_T$ 中至少有一个坐标只出现一次，由 $\mathbb E\omega_i=0$ 得其期望为零；若 $S=T$，乘积恒为 $1$。因此

$$
\mathbb E[\chi_S\chi_T]=\mathbf 1_{\{S=T\}}
$$

这也说明了投影公式 $\widehat f(S)=\mathbb E[f\chi_S]$ 的来源

Parseval 等式为

$$
\boxed{
\mathbb E[f^2]=\sum_S\widehat f(S)^2,
\qquad
\operatorname{Var}(f)=\sum_{S\ne\varnothing}\widehat f(S)^2
}
$$



### 2. 噪声重采样与噪声协方差

从 $\omega$ 构造 $\omega^\varepsilon$：每个坐标独立地以概率 $\varepsilon$ 重新采样为独立的均匀 $\pm1$，否则保持不变

则

$$
\boxed{
\operatorname{Cov}\bigl(f(\omega),f(\omega^\varepsilon)\bigr)
=
\sum_{S\ne\varnothing}(1-\varepsilon)^{|S|}
\widehat f(S)^2
}
$$

**证明**

对一个坐标，若未被重采样则乘积为 $1$；若被重采样，则两个均值为零的符号独立，故

$$
\mathbb E[\omega_i\omega_i^\varepsilon]
=(1-\varepsilon)\cdot1+\varepsilon\cdot0
=1-\varepsilon
$$

不同坐标之间仍独立，所以

$$
\mathbb E[\chi_S(\omega)\chi_T(\omega^\varepsilon)]
=
\mathbf 1_{\{S=T\}}(1-\varepsilon)^{|S|}
$$

把 $f(\omega)$ 和 $f(\omega^\varepsilon)$ 的 Fourier 展开相乘并取期望，只剩 $S=T$ 的项；再减去 $S=\varnothing$ 的常数项，即得上式

例如 $f(\omega)=\omega_1$ 时，$\operatorname{Var}(f)=1$、$\widehat f(\{1\})=1$，故噪声协方差为 $1-\varepsilon$；而 $f_m(\omega)=\prod_{i=1}^m\omega_i$ 的协方差为 $(1-\varepsilon)^m$，当 $m\to\infty$ 时对任意固定 $\varepsilon>0$ 都趋于零



### 3. 噪声敏感性与谱测度

**定义**：一列布尔函数 $f_n$ 称为**噪声敏感**，如果对每个固定 $\varepsilon\in(0,1)$，

$$
\operatorname{Cov}\bigl(f_n(\omega),f_n(\omega^\varepsilon)\bigr)
\longrightarrow0
$$

一次噪声重采样中，大多数被重采样的边对横穿毫无影响；真正改变答案的，是其中击中或创造宏观 pivotal 结构的少数边。这把本讲的重采样与上一讲的四臂事件联系起来

由上面的协方差公式，噪声敏感意味着 Fourier 质量逃向越来越高的层级。若 $\operatorname{Var}(f_n)>0$，令非空随机集合 $S_n$ 满足

$$
\mathbb P(S_n=S)
=\frac{\widehat f_n(S)^2}{\operatorname{Var}(f_n)},
\qquad S\ne\varnothing
$$

称它为**非空 spectral sample**。此时

$$
\boxed{
\frac{
\operatorname{Cov}\bigl(f_n(\omega),f_n(\omega^\varepsilon)\bigr)
}{
\operatorname{Var}(f_n)
}
=
\mathbb E\bigl[(1-\varepsilon)^{|S_n|}\bigr]
}
$$

因此，在通常的非退化、归一化意义下（例如方差不趋于零），噪声敏感等价于

$$
|S_n|\longrightarrow\infty
\quad\text{依概率}
$$

也就是对每个固定 $k$，低阶 Fourier 质量

$$
\sum_{1\le|S|\le k}\widehat f_n(S)^2
\longrightarrow0
$$

**注** 若直接使用未归一化的协方差，还要排除 $\operatorname{Var}(f_n)\to0$ 造成的平凡情形；以下讨论均采用非退化或归一化的版本



## 8.2 Influence 与随机算法

### 1. Benjamini–Kalai–Schramm 判据

**BKS 判据（陈述）**：设

$$
f_n:\{-1,1\}^{m_n}\longrightarrow\{-1,1\}
$$

若

$$
\sum_{i=1}^{m_n}\operatorname{Inf}_i(f_n)^2
\longrightarrow0
$$

则 $f_n$ 噪声敏感

这里 $\operatorname{Inf}_i(f)$ 是翻转第 $i$ 个坐标会改变函数值的概率

对临界渗流横穿事件，每个点的 influence 就是它成为 pivotal 的概率，因而由四臂事件控制。即使不使用精确四臂指数，RSW、臂分离和随机探索算法也足以证明噪声敏感



### 2. 单调函数的 influence 与 Fourier 权重

对 $\{-1,1\}$ 值单调函数，翻转第 $i$ 个坐标会改变函数值的概率记为 $\operatorname{Inf}_i(f)$。直接比较 Fourier 展开可得

$$
\boxed{
\operatorname{Inf}_i(f)
=
\sum_{S\ni i}\widehat f(S)^2,
\qquad
\sum_i\operatorname{Inf}_i(f)
=
\sum_S |S|\widehat f(S)^2
}
$$

左边是 pivotal 坐标总数的期望；右边等于 $\operatorname{Var}(f)$ 乘以 spectral sample 大小的期望

这条恒等式把第二讲的 Russo 公式、上一讲的四臂事件和本讲的 Fourier 展开接了起来



### 3. 随机算法与 revealment

一个随机算法逐步查询坐标，直到确定 $f$。其 revealment 定义为

$$
\delta=\max_i\mathbb P(\text{算法查询坐标 }i)
$$

**Schramm–Steif 定理（陈述）**：若一个随机算法计算 $f$，revealment 为 $\delta$，则对每个 $k\ge1$，

$$
\boxed{
\sum_{|S|=k}\widehat f(S)^2
\le
k\,\delta\,\mathbb E[f^2]
}
$$

在三角格点上，从随机边界点启动探索界面来决定横穿事件。一个远处点只有在探索路径到达其邻域时才被查询；RSW 给出这一概率的幂律上界，所以 $\delta_n\to0$

上述定理说明任意固定 Fourier 层的质量消失，进而得到临界横穿的噪声敏感性



### 4. 证明结构说明

本讲完整证明正交展开与噪声协方差公式；BKS 和 Schramm–Steif 定理只作陈述

初次阅读时，重点是解释随机探索为何具有小 revealment，以及它如何把 one-arm 界转化为低阶 Fourier 质量的消失；两条定理的完整证明需要更多布尔函数分析工具



## 8.3 Cardy 公式与 $\mathrm{SLE}_6$

### 1. Cardy 公式

以下内容是结果导览，不构成本课程证明链的一部分

取 Jordan 域 $D$ 及按逆时针顺序排列的边界点 $a,b,c,d$。把三角格点网格缩放为 $\eta\to0$

Cardy 公式断言：临界开放簇连接边界弧 $ab$ 与 $cd$ 的概率收敛到只依赖共形模的函数，而且在共形映射下不变



### 2. 探索界面与 $\mathrm{SLE}_6$

Smirnov 证明了 Cardy 公式，并由此建立临界探索界面的共形不变性

探索界面在适当拓扑下收敛到 Schramm–Loewner evolution，参数为 $\kappa=6$。$\mathrm{SLE}_6$ 具有 locality，恰好对应临界渗流探索尚未看到的区域仍保持临界独立性的事实



### 3. 进一步的极限对象

- 所有临界簇边界组成的 $\mathrm{CLE}_6$；
- 对关键 pivotal 点加 Poisson 标记得到的近临界极限；
- 随时间重采样各点得到的 dynamical percolation；
- spectral sample 的尺度极限与分形结构

在临界 dynamical percolation 的每个固定时刻都没有无限簇，但存在随机的 exceptional times 出现无限簇；三角格点上这组时刻的 Hausdorff 维数为

$$
\boxed{\frac{31}{36}}
$$



## 8.4 延伸：FK random-cluster model

### 1. 随机簇测度

Bernoulli 渗流依靠独立性。要连接 Ising/Potts 模型，需要允许边之间相关

在有限图 $G=(V,E)$ 上，对 $q>0$ 定义

$$
\boxed{
\phi_{p,q}(\omega)
=
\frac1{Z_{p,q}}\,
p^{|\omega|}(1-p)^{|E|-|\omega|}
q^{k(\omega)}
}
$$

其中 $|\omega|$ 是开放边数，$k(\omega)$ 是开放子图的连通分支数，$Z_{p,q}$ 是归一化常数

- $q=1$ 时回到 Bernoulli 渗流；
- $q=2$ 时通过 Edwards–Sokal 耦合对应 Ising 模型



### 2. 条件化与平面对偶

当 $q\ge1$ 时，随机簇测度仍满足 FKG，但失去了边之间的独立性。它保留了 **domain Markov property**：给定一个区域外的配置，区域内仍是随机簇模型，只是边界点会按照外部连通关系被 wired 在一起

平面对偶参数满足

$$
\boxed{
\frac{p^*}{1-p^*}
=
q\,\frac{1-p}{p}
}
$$

即

$$
p^*=\frac{q(1-p)}{p+q(1-p)}
$$

自对偶点为

$$
\boxed{
p_{\mathrm{sd}}(q)
=
\frac{\sqrt q}{1+\sqrt q}
}
$$

### 3. 二维方格上的相变图景

二维方格上，$q\ge1$ 时临界点等于自对偶点；相变在

$$
1\le q\le4
$$

时连续，在 $q>4$ 时不连续

这表明 Bernoulli 渗流中的对偶、RSW、sharpness 和随机算法并非孤立技巧，而是一套能够进入相关统计物理模型的方法
