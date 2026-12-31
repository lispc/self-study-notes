# 实 Monge–Ampère 方程、Caffarelli 正则性与最优传输

> **路线图位置**：分析与偏微分方程 · 第 10 章（第三部分：偏微分方程、Navier–Stokes 与几何分析；直接承接[第 9 章 Ricci 流与几何分析](09-ricci-flow-hamilton-perelman.md)，并为[第 11 章 复 Monge–Ampère 方程与丘成桐 Calabi 猜想证明](11-complex-monge-ampere-yau-calabi-conjecture.md)提供实几何原型）
> **前置知识**：[第 1 章 测度、Lebesgue 积分与 $L^p$ 空间](01-measure-lebesgue-lp.md)（Borel/Radon 测度、绝对连续性与面积/变量替换公式）、[第 5 章 广义函数、Sobolev 空间与椭圆边值问题](05-distributions-sobolev-elliptic-pde.md)（Sobolev 空间、弱解与椭圆极大值原理）、[第 6 章 热方程、Stokes 算子与 Navier–Stokes 方程的数学理论](06-heat-stokes-navier-stokes-pde.md)（热方程与抛物/椭圆分析基础）、[第 9 章 Ricci 流与几何分析](09-ricci-flow-hamilton-perelman.md)（极大值原理与 Perelman 熵梯度流对比）。
> **学习目标**：理解实 Monge–Ampère 方程 $\det(D^2 u) = f$ 的完全非线性椭圆性为何等价于解的严格凸性，掌握 $(\det M)^{1/n}$ 与 $\ln\det M$ 在正定对称矩阵锥上的凹性及其几何来源（给定高斯曲率、Minkowski 问题、最优传输）；掌握 **Alexandrov 弱解**、比较原理、Perron 存在性与 **ABP 极大值原理**的完整证明；通过三维 **Pogorelov 反例**理解正则性崩塌的根源，建立 **$\mathrm{SL}(n)$ 仿射不变性**、John 椭球归一化与 **Caffarelli 内部正则性理论**（严格凸 $\implies C^{1,\alpha}_{\mathrm{loc}} \to W^{2,p}_{\mathrm{loc}} \to C^{2,\alpha}_{\mathrm{loc}}$）及 **Evans–Krylov 定理**的清晰图像；掌握 **Monge–Kantorovich 对偶**、**Brenier 极分解定理**、目标域凸性对正则性的决定作用，以及 **Otto 微积分**下热方程作为 $2$-Wasserstein 空间熵梯度流的几何诠释（呼应[热统书第 20 章 信息热力学](../../thermal-physics/docs/20-information-thermodynamics.md)）。
>
> **符号约定**：本章在欧氏空间 $\mathbb{R}^n$（$n \ge 2$，一维情形单独说明）中工作。记 $\mathcal{S}^n$ 为 $n \times n$ 实对称矩阵空间，$\mathcal{S}_+^n$ 为其中严格正定矩阵构成的开凸锥。$\lvert E\rvert$ 表示集合 $E \subset \mathbb{R}^n$ 的 $n$ 维 Lebesgue 测度，$\omega_n := \lvert B_1(0)\rvert$ 为单位球体积。$u$ 的梯度记为 $\nabla u$，Hessian 矩阵记为 $D^2 u = (\partial_{ij} u)$；矩阵指标默认使用 Einstein 求和约定。

---

## 1. 一句话总结

**实 Monge–Ampère 方程 $\det(D^2 u) = f(x) \ge 0$ 把线性拉普拉斯算子的“特征值之和”换成“特征值之积”：唯有在凸解（$D^2 u \gt 0$）上它才保持严格椭圆，且 $(\det M)^{1/n}$ 与 $\ln\det M$ 都是正定矩阵锥上的凹函数；借由次微分的测度化（Alexandrov 弱解）它自然容许奇异解并导出威力惊人的 ABP 极大值原理；在三维及以上，丧失严格凸性会导致内部正则性崩塌（Pogorelov 反例），但 Caffarelli 利用方程的 $\mathrm{SL}(n)$ 仿射不变性与截面归一化证明了“严格凸即正则”（$C^{1,\alpha}$ 与 $C^{2,\alpha}$）；而在最优传输的语言下，二次代价的最优映射正是凸函数的梯度 $T = \nabla u$（Brenier 定理），它不仅直接满足第二边值 Monge–Ampère 方程，还把热方程改写成 $2$-Wasserstein 空间上 Boltzmann–Shannon 熵的梯度流，与第 9 章 Perelman 熵梯度流互为镜像。**

---

## 2. 完全非线性椭圆性、凸性与三大经典几何起源

### 2.1 从 $\operatorname{tr}(D^2 u)$ 到 $\det(D^2 u)$：线性化与严格椭圆性

在[第 5 章](05-distributions-sobolev-elliptic-pde.md)中，Poisson 方程

$$\Delta u = \operatorname{tr}(D^2 u) = \sum_{i=1}^n \lambda_i(D^2 u) = f(x)$$

是线性的，其椭圆性不依赖解 $u$ 本身。**实 Monge–Ampère 方程**则将 Hessian 矩阵特征值之和替换为特征值之积：

$$\det(D^2 u) = \prod_{i=1}^n \lambda_i(D^2 u) = f(x) \ge 0.$$

这是一个典型的**完全非线性（fully nonlinear）**二阶偏微分方程：最高阶导数 $D^2 u$ 以非线性方式出现，并且方程本身是否椭圆取决于解 $u$ 的 Hessian 矩阵签名。

为了判定其椭圆性，我们对算子 $F(M) := \det M$（$M \in \mathcal{S}^n$）与对数形式 $\Phi(M) := \ln\det M$（$M \in \mathcal{S}_+^n$）求一阶变分。对任意对称扰动 $H \in \mathcal{S}^n$ 与小参数 $t \in \mathbb{R}$，由 **Jacobi 行列式微分公式**：

$$\frac{d}{dt}\bigg\rvert_{t=0} \det(M + tH) = \operatorname{tr}\!\bigl(\operatorname{cof}(M)^T H\bigr) = \operatorname{cof}(M)^{ij} H_{ij},$$

其中 $\operatorname{cof}(M)$ 是 $M$ 的代数余子式矩阵（当 $M$ 可逆时 $\operatorname{cof}(M) = (\det M) M^{-1}$）。对于 $M \in \mathcal{S}_+^n$，用链式法则立得

$$\frac{d}{dt}\bigg\rvert_{t=0} \ln\det(M + tH) = \frac{1}{\det M}\,\operatorname{tr}\!\bigl((\det M) M^{-1} H\bigr) = \operatorname{tr}(M^{-1} H) = M^{ij} H_{ij}.$$

（也可以直接将 $M + tH = M(I + t M^{-1} H)$ 展开为 $\det(M)\bigl(1 + t\operatorname{tr}(M^{-1} H) + O(t^2)\bigr)$，取对数后立即读出 $t$ 的一次项系数 $\operatorname{tr}(M^{-1} H)$。）

因此，设 $u \in C^2(\Omega)$ 且 $v \in C^2(\Omega)$ 为变分函数：

$\det(D^2 u)$ 在 $u$ 处的线性化算子为

$$L_u(v) := \operatorname{cof}(D^2 u)^{ij}\,\partial_{ij} v;$$

当 $D^2 u \gt 0$ 时，$\ln\det(D^2 u)$ 在 $u$ 处的线性化算子为

$$\widetilde{L}_u(v) := (D^2 u)^{ij}\,\partial_{ij} v.$$

回想一个二阶算子 $F(D^2 u) = 0$ 在 $u$ 处称为**（严格）椭圆**，若线性化系数矩阵 $a^{ij} := \frac{\partial F}{\partial M_{ij}}(D^2 u)$ 是严格正定的（即对一切非零 $\xi \in \mathbb{R}^n$ 有 $a^{ij}\xi_i\xi_j \gt 0$；允许整体差一个负号）。现在检验 $a^{ij} = \operatorname{cof}(D^2 u)^{ij}$ 的特征值：设 $D^2 u$ 的特征值为 $\lambda_1, \dots, \lambda_n$，则 $\operatorname{cof}(D^2 u)$ 与 $D^2 u$ 同时对角化，其特征值为

$$\mu_k = \prod_{j \neq k} \lambda_j \qquad (k = 1, \dots, n).$$

**定理 2.1（椭圆性与凸性的等价）** 设 $u \in C^2(\Omega)$ 满足 $\det(D^2 u) = f(x) \gt 0$。则 Monge–Ampère 算子在 $u$ 处严格椭圆（正定系数）当且仅当：

- $D^2 u \gt 0$（即 $u$ 局部严格凸）；或者
- 当 $n$ 为偶数时，$D^2 u \lt 0$（即 $u$ 局部严格凹，此时 $\operatorname{cof}(D^2 u) \lt 0$，经 $u \mapsto -u$ 即化为严格凸分支）。

特别地，在排除“变号差整体符号”的约定下，**Monge–Ampère 方程的严格椭圆性等价于 $D^2 u \gt 0$（局部严格凸）**。

*证明*：若 $D^2 u \gt 0$，则一切 $\lambda_j \gt 0$，故一切 $\mu_k = (\det D^2 u)/\lambda_k \gt 0$，从而 $\operatorname{cof}(D^2 u) \gt 0$。反之，若 $\operatorname{cof}(D^2 u) \gt 0$，则所有 $\mu_k \gt 0$。由于 $\prod_{k=1}^n \mu_k = (\det D^2 u)^{n-1}$ 且 $\lambda_k = \det(D^2 u)/\mu_k$，所有特征值 $\lambda_k$ 必与 $\det(D^2 u)$ 同号。因 $f \gt 0$（故 $\det D^2 u \gt 0$），所有 $\lambda_k \gt 0$，即 $D^2 u \gt 0$。若改为 $\operatorname{cof}(D^2 u) \lt 0$，所有 $\mu_k \lt 0$，则 $\lambda_k = \det(D^2 u)/\mu_k \lt 0$，于是 $\det(D^2 u) = \prod \lambda_k$ 具有符号 $(-1)^n$；在 $f \gt 0$ 下仅偶数维可能出现（即严格凹解）。

值得注意的是，当 $n \ge 3$ 时，$\det(D^2 u) \gt 0$ **并不自动蕴含椭圆性**：例如 $u(x_1, x_2, x_3) = \frac{1}{2}(x_1^2 - x_2^2 - x_3^2)$ 满足 $\det(D^2 u) = +1 \gt 0$，但其代数余子式矩阵 $\operatorname{cof}(D^2 u) = \mathrm{diag}(1, -1, -1)$ 具有 Lorentz 号差，方程退化为双曲型！因此实 Monge–Ampère 方程必须限定在**凸函数类**中研究。当允许右端 $f(x) = 0$ 时，某些特征值 $\lambda_j$ 可以为零，此时方程变为**退化椭圆（degenerate elliptic）**。

### 2.2 结构凹性：$\ln\det M$ 与 $(\det M)^{1/n}$ 的二阶变分

完全非线性椭圆方程的正则性理论（特别是第 4.4 节将要介绍的 **Evans–Krylov 定理**）要求方程算子 $F(M)$ 对 Hessian 变量 $M$ 是**凹函数**。行列式 $M \mapsto \det M$ 本身在 $n \ge 2$ 时在 $\mathcal{S}_+^n$ 上既非凸也非凹——例如取 $M = I$ 与 $H = I$，则 $\det(M + tH) = (1 + t)^n$ 严格凸；而取 $M = I$ 与 $H = \mathrm{diag}(1, -1, 0, \dots, 0)$，则 $\det(M + tH) = 1 - t^2$ 严格凹。

令人欣喜的是，只需将 $\det M$ 复合上 $\ln(\cdot)$ 或 $(\cdot)^{1/n}$，它立刻变成正定锥 $\mathcal{S}_+^n$ 上的凹函数！

**命题 2.2（正定锥上的凹性）** 在开凸锥 $\mathcal{S}_+^n$ 上：

1. $\Phi(M) := \ln\det M$ 是**严格凹函数**；
2. $\Psi(M) := (\det M)^{1/n}$ 是**凹函数**（且沿任何非径向直线严格凹）。

*证明*：固定 $M \in \mathcal{S}_+^n$ 与任意非零对称矩阵 $H \in \mathcal{S}^n$。对足够小的 $t$，记 $A(t) := M + tH \in \mathcal{S}_+^n$，并考察一元函数 $g(t) := \ln\det A(t)$。由 2.1 节，

$$g'(t) = \operatorname{tr}\!\bigl(A(t)^{-1} H\bigr).$$

对恒等式 $A(t)^{-1} A(t) = I$ 求导得 $\frac{d}{dt} A(t)^{-1} = -A(t)^{-1} H A(t)^{-1}$。于是

$$g''(t) = -\operatorname{tr}\!\bigl(A(t)^{-1} H A(t)^{-1} H\bigr).$$

由于 $A(t) \in \mathcal{S}_+^n$ 拥有唯一对称正定平方根 $A^{1/2}$，令对称矩阵 $B := A^{-1/2} H A^{-1/2} \in \mathcal{S}^n$。利用迹的循环不变性 $\operatorname{tr}(XY) = \operatorname{tr}(YX)$：

$$g''(t) = -\operatorname{tr}(B^2) = -\sum_{i,j=1}^n B_{ij}^2 = -\sum_{k=1}^n \nu_k^2 \le 0,$$

其中 $\nu_1, \dots, \nu_n \in \mathbb{R}$ 是 $B$ 的实特征值。因 $H \neq 0$ 且 $A^{-1/2}$ 可逆，必有 $B \neq 0$，故 $g''(t) \lt 0$ 严格成立。这就证明了 $\ln\det$ 的严格凹性。

再考察 $h(t) := (\det A(t))^{1/n} = e^{g(t)/n} \gt 0$。两次求导得

$$h'(t) = \frac{1}{n} h(t) g'(t),$$

$$h''(t) = \frac{1}{n} h(t)\!\left(g''(t) + \frac{1}{n}\bigl(g'(t)\bigr)^2\right).$$

注意到 $g'(t) = \operatorname{tr}(A^{-1} H) = \operatorname{tr}(B) = \sum_{k=1}^n \nu_k$，而 $g''(t) = -\operatorname{tr}(B^2) = -\sum_{k=1}^n \nu_k^2$。由 Cauchy–Schwarz 不等式，

$$\bigl(g'(t)\bigr)^2 = \left(\sum_{k=1}^n 1 \cdot \nu_k\right)^2 \le n \sum_{k=1}^n \nu_k^2 = -n\,g''(t).$$

代入即得 $h''(t) \le 0$！等号成立当且仅当 $\nu_1 = \dots = \nu_n = c$，即 $B = cI \iff H = c A(t)$（径向方向，因 $\Psi$ 是一次齐次的）。$\square$

这一凹性还有两个深远副产品：一是直接支撑**第 4.4 节的 Evans–Krylov 估计**；二是直接导出**第 5.5 节 McCann 的位移凸性**（Boltzmann–Shannon 熵沿 $W_2$ 测地线凸）。

### 2.3 三大经典几何起源

实 Monge–Ampère 方程并非人为构造的怪方程，它从一开始就矗立在微分几何与变分学的核心十字路口：

#### (a) 给定高斯曲率方程（Prescribed Gauss Curvature）

考虑 $\mathbb{R}^{n+1}$ 中由凸函数图像给出的超曲面 $M = \{(x, u(x)) : x \in \Omega\}$，切向量为 $X_i = (e_i, u_i)$（$i = 1, \dots, n$）。其诱导度规（第一基本形式）为

$$g_{ij} = \langle X_i, X_j\rangle = \delta_{ij} + u_i u_j,$$

即矩阵 $g = I + \nabla u (\nabla u)^T$。由矩阵行列式引理（$g$ 在 $\nabla u$ 方向特征值为 $1 + \lvert\nabla u\rvert^2$，在正交补上特征值全为 $1$）：

$$\det(g) = 1 + \lvert\nabla u\rvert^2.$$

取朝上的单位法向量 $\nu = \frac{(-\nabla u, 1)}{\sqrt{1 + \lvert\nabla u\rvert^2}}$，注意到 $\partial_{ij} X = (0, u_{ij})$，故第二基本形式为

$$h_{ij} = \langle \partial_{ij} X, \nu\rangle = \frac{u_{ij}}{\sqrt{1 + \lvert\nabla u\rvert^2}}.$$

形状算子（Weingarten 映射）为 $S = g^{-1} h$，其行列式正是高斯–Kronecker 曲率 $K$（所有主曲率之积 $\kappa_1 \cdots \kappa_n$）：

$$K(x) = \det(g^{-1} h) = \frac{\det(h)}{\det(g)} = \frac{\det(D^2 u) / (1 + \lvert\nabla u\rvert^2)^{n/2}}{1 + \lvert\nabla u\rvert^2} = \frac{\det(D^2 u)}{(1 + \lvert\nabla u\rvert^2)^{(n+2)/2}}.$$

反解即得**给定高斯曲率方程**：

$$\det(D^2 u) = K(x)\,\bigl(1 + \lvert\nabla u\rvert^2\bigr)^{(n+2)/2}.$$

检验：$n = 2$ 时抛物面 $u(x_1, x_2) = \frac{1}{2}(x_1^2 + x_2^2)$ 在 $r = 1$ 处有 $\det D^2 u = 1$、$\lvert\nabla u\rvert = 1$，给出 $K = 1/2^2 = 1/4$，与主曲率 $\kappa_1 = (1+r^2)^{-3/2}, \kappa_2 = (1+r^2)^{-1/2}$ 之积 $(1+r^2)^{-2}$ 完全吻合。

#### (b) Minkowski 问题

设 $M = \partial \mathcal{K} \subset \mathbb{R}^n$ 是光滑严格凸的闭超曲面（$\mathcal{K}$ 为紧凸体，Gauss 映射 $\nu \colon M \to S^{n-1}$ 是微分同胚）。**Minkowski 问题（1897）**问：给定单位球面 $S^{n-1}$ 上的正函数 $K(\nu)$，是否存在唯一的（差平移）闭严格凸超曲面 $M$，使其在法向量为 $\nu$ 的点处高斯曲率恰为 $K(\nu)$？

为此引入 $\mathcal{K}$ 的**支撑函数（support function）**：

$$h(\nu) := \sup_{x \in \mathcal{K}} \langle x, \nu\rangle \qquad (\nu \in S^{n-1}),$$

并将它 $1$-齐次延拓到 $\mathbb{R}^n$：$H(z) := \lvert z\rvert\,h(z/\lvert z\rvert)$（这是一个凸函数）。若 $x = X(\nu) \in M$ 是法向量为 $\nu$ 的支撑点，则 $h(\nu) = \langle X(\nu), \nu\rangle$。由凸性极值条件，逆 Gauss 映射恰为 $H$ 的欧氏梯度：

$$X(\nu) = \nabla H(\nu) = \nabla_{S^{n-1}} h(\nu) + h(\nu)\,\nu.$$

在 $\nu \in S^{n-1}$ 处取球面的局部标准正交标架 $\{e_1, \dots, e_{n-1}\}$（且在 $\nu$ 处 $\nabla^{S^{n-1}}_{e_i} e_j = 0$），利用单位球面的 Weingarten 关系 $D_{e_i} \nu = e_i$ 对 $X$ 微分，得

$$dX(e_i) = \sum_{j=1}^{n-1} \bigl(\nabla_i \nabla_j h + h\,\delta_{ij}\bigr) e_j,$$

其中 $\nabla_{S^{n-1}}^2 h$ 是球面协变 Hessian。由于 $dX = (d\nu)^{-1} = S^{-1}$ 正是超曲面形状算子的逆（其特征值为各主曲率半径 $R_1, \dots, R_{n-1} = \kappa_1^{-1}, \dots, \kappa_{n-1}^{-1}$），取行列式即得**球面 Monge–Ampère 方程**：

$$\det\!\bigl(\nabla_{S^{n-1}}^2 h + h\,g_{S^{n-1}}\bigr) = \frac{1}{K(\nu)} \qquad (\nu \in S^{n-1}).$$

（检验：半径为 $R$ 的球面 $h \equiv R$，左端为 $R^{n-1}$，右端 $K^{-1} = (R^{-(n-1)})^{-1} = R^{n-1}$。）

由散度定理，任何闭超曲面必满足平移相容条件 $\int_M \nu\,d\mathcal{H}^{n-1} = 0$；变量替换 $d\mathcal{H}^{n-1} = K(\nu)^{-1}\,d\sigma(\nu)$ 给出 Minkowski 问题的必要条件

$$\int_{S^{n-1}} \nu\,K(\nu)^{-1}\,d\sigma(\nu) = 0.$$

Minkowski（存在唯一性，广义意义下）、Nirenberg（$n=3$ 光滑解）与 Pogorelov / Cheng–Yau（高维光滑解）证明了：对正光滑 $K$，上述积分条件也是充分的！

#### (c) 最优传输与 Brenier 方程

第 5 节将证明：若把概率密度 $f(x)\,dx$（支撑于 $\Omega_1$）以最小二次代价 $\frac{1}{2}\int \lvert T(x) - x\rvert^2 f(x)\,dx$ 传输为密度 $g(y)\,dy$（支撑于 $\Omega_2$），则最优传输映射必为某凸函数 $u$ 的梯度 $T = \nabla u$，且变量替换立即导出一类**第二边值问题**形式的 Monge–Ampère 方程：

$$\det(D^2 u(x)) = \frac{f(x)}{g(\nabla u(x))}, \qquad \nabla u(\Omega_1) = \Omega_2.$$

---

## 3. Alexandrov 弱解、比较原理与 ABP 极大值原理

经典 $C^2$ 解的框架对 Monge–Ampère 方程过于狭隘：例如圆锥函数在顶点处不可微，却承载了清晰的几何曲率（集中于顶点的 Dirac 测度）。A. D. Alexandrov（1942）发现，可以把 $\det(D^2 u)\,dx$ 推广为任意凸函数的**法映射测度**，从而建立一个无需任何先验光滑性的弱解理论。

### 3.1 次微分与 Monge–Ampère 测度

设 $\Omega \subset \mathbb{R}^n$ 为开集，$u \colon \Omega \to \mathbb{R}$ 为凸函数（连续）。在 $x_0 \in \Omega$ 处定义 $u$ 的**次微分（subdifferential，亦称法映射 normal mapping）**：

$$\partial u(x_0) := \bigl\{p \in \mathbb{R}^n : u(x) \ge u(x_0) + p \cdot (x - x_0)\;\;\forall x \in \Omega\bigr\}.$$

几何上，$p \in \partial u(x_0)$ 意味着过点 $(x_0, u(x_0))$、斜率为 $p$ 的仿射支撑超平面完全位于函数图像 $z = u(x)$ 下方。对任意子集 $E \subseteq \Omega$，定义集合像 $\partial u(E) := \bigcup_{x \in E} \partial u(x)$。

**定理 3.1（Monge–Ampère 测度）** 设 $u \colon \Omega \to \mathbb{R}$ 为凸函数，则对一切 Borel 集 $E \subseteq \Omega$，像集 $\partial u(E)$ 是 Lebesgue 可测集，且

$$\mu_u(E) := \lvert \partial u(E)\rvert$$

定义了 $\Omega$ 上的一个 **Radon 测度**（称为 $u$ 的 **Monge–Ampère 测度**），满足：在任何紧子集 $K \subset \Omega$ 上 $\mu_u(K) \lt \infty$。

*可数可加性的核心引理*：若要证明 $\mu_u(\bigsqcup_k E_k) = \sum_k \mu_u(E_k)$，只需说明不同点像集的重叠部分

$$S := \bigl\{p \in \mathbb{R}^n : \exists x_1 \neq x_2 \in \Omega,\; p \in \partial u(x_1) \cap \partial u(x_2)\bigr\}$$

满足 $\lvert S\rvert = 0$。事实上，考虑 $u$ 的 Legendre–Fenchel 共轭 $u^*(p) := \sup_{x \in \Omega}(p\cdot x - u(x))$（延拓或限制到凸域上）：若 $p \in \partial u(x_1) \cap \partial u(x_2)$，则 $p\cdot x_i - u(x_i) = u^*(p)$（$i=1,2$），故 $x_1, x_2 \in \partial u^*(p)$，说明凸函数 $u^*$ 在 $p$ 点**不可微**！由 Rademacher 定理（凸函数几乎处处可微），$S$ 的 $n$ 维 Lebesgue 测度必为零。再结合紧集上支撑斜率的一致有界性（若 $d = \operatorname{dist}(K, \partial\Omega) \gt 0$，则对 $x \in K$ 与 $p \in \partial u(x)$，沿 $p/\lvert p\rvert$ 前进 $d/2$ 步即得 $\lvert p\rvert \le \frac{4}{d}\sup_{K'} \lvert u\rvert$），即证 $\mu_u$ 为 Radon 测度。

**与经典解的一致性**：若 $u \in C^2(\Omega)$ 为凸函数，则处处 $\partial u(x) = \{\nabla u(x)\}$ 为单点集。映射 $\Phi := \nabla u \colon \Omega \to \mathbb{R}^n$ 是 $C^1$ 的，其 Jacobian 矩阵正是对称半正定矩阵 $D\Phi(x) = D^2 u(x) \ge 0$，故 $\lvert\det D\Phi(x)\rvert = \det(D^2 u(x))$。结合上述“多重像点集 $S$ 测度为零”的事实，由[第 1 章](01-measure-lebesgue-lp.md)的变量替换 / 面积公式，对任意 Borel 集 $E \subseteq \Omega$ 有

$$\mu_u(E) = \lvert \nabla u(E)\rvert = \int_E \lvert \det D(\nabla u)(x)\rvert\,dx = \int_E \det(D^2 u(x))\,dx.$$

（具体地，对 $\det D^2 u = 0$ 的退化集合 $Z$，面积公式 $\int_Z \lvert\det D\Phi\rvert\,dx = \int_{\mathbb{R}^n} \#(\Phi^{-1}(p) \cap Z)\,dp$ 给出 $\lvert \Phi(Z)\rvert = 0$；对 $E \setminus Z$，重数 $\#(\Phi^{-1}(p)) = 1$ 对几乎所有 $p$ 成立。）

此外，Monge–Ampère 测度具有极其关键的**弱连续性引理**（证明见 Gutiérrez 引理 1.2.3）：若凸函数列 $u_k$ 在 $\Omega$ 的每个紧子集上一致收敛于凸函数 $u$，则 $\mu_{u_k}$ 在 Radon 测度意义下弱收敛于 $\mu_u$（记为 $\mu_{u_k} \rightharpoonup \mu_u$），即对每个紧支连续函数 $\phi \in C_c(\Omega)$ 有 $\int_\Omega \phi\,d\mu_{u_k} \to \int_\Omega \phi\,d\mu_u$。

### 3.2 Alexandrov 弱解与奇异测度例子

**定义 3.2（Alexandrov 弱解）** 设 $\nu$ 是开集 $\Omega \subset \mathbb{R}^n$ 上的 Borel 测度。称凸函数 $u \colon \Omega \to \mathbb{R}$ 为 Monge–Ampère 方程 $\det(D^2 u) = \nu$ 的 **Alexandrov 弱解**，若 $\mu_u = \nu$（作为 Borel 测度相等）。当 $\nu = f\,dx$（$f \in L^1_{\mathrm{loc}}(\Omega), f \ge 0$）时，简写为 $\det(D^2 u) = f$。

**经典奇异例（圆锥）**：考察 $u(x) = \lvert x\rvert$（定义在 $\mathbb{R}^n$ 上）。

- 在 $x = 0$ 处：$p \in \partial u(0) \iff \lvert x\rvert \ge p\cdot x\;\forall x \in \mathbb{R}^n \iff \lvert p\rvert \le 1$，故 $\partial u(0) = \overline{B_1(0)}$；
- 在 $x \neq 0$ 处：$u$ 光滑，$\partial u(x) = \bigl\{x/\lvert x\rvert\bigr\} \subset \partial B_1(0)$。

因此对任意 Borel 集 $E \subseteq \mathbb{R}^n$：若 $0 \notin E$，则 $\partial u(E) \subseteq \partial B_1(0)$，其 $n$ 维测度为零；若 $0 \in E$，则 $\overline{B_1(0)} \subseteq \partial u(E) \subseteq \overline{B_1(0)}$，测度恰为 $\omega_n$。所以圆锥精确满足

$$\mu_{\lvert x\rvert} = \omega_n\,\delta_0!$$

### 3.3 Alexandrov 比较原理与 Perron 方法概要

Monge–Ampère 方程拥有不依赖任何光滑性的极强比较原理：

**定理 3.3（Alexandrov 比较原理）** 设 $\Omega \subset \mathbb{R}^n$ 是有界开集，$u, v \in C(\overline{\Omega})$ 为凸函数。若

$$u \ge v \quad \text{在 } \partial\Omega \text{ 上}, \qquad \mu_u(E) \le \mu_v(E) \quad \forall \text{ Borel } E \subseteq \Omega,$$

则 $u \ge v$ 在整个 $\Omega$ 内成立。

*完整证明*：反证。假设存在 $x_0 \in \Omega$ 使得 $u(x_0) \lt v(x_0)$。取 $R \gt 0$ 使 $\Omega \subset B_R(0)$，对小参数 $\delta \gt 0$ 构造严格凸扰动

$$v_\delta(x) := v(x) + \delta\bigl(\lvert x\rvert^2 - R^2\bigr).$$

显然 $v_\delta \in C(\overline{\Omega})$ 凸；在 $\partial\Omega$ 上有 $\lvert x\rvert^2 - R^2 \le 0$，故 $v_\delta \le v \le u$。选定足够小的 $\delta \gt 0$ 使 $u(x_0) \lt v(x_0) - \delta R^2 \le v_\delta(x_0)$，再选足够小的 $t \gt 0$ 使 $u(x_0) \lt v_\delta(x_0) - t$，定义非空开集

$$W := \bigl\{x \in \Omega : u(x) \lt v_\delta(x) - t\bigr\}.$$

因 $u - v_\delta \ge 0$ 在 $\partial\Omega$ 上，必有 $\overline{W} \subset \Omega$（紧含于 $\Omega$），且在 $\partial W$ 上 $u = v_\delta - t$。

**第一步**：证明集合包含 $\partial v_\delta(W) \subseteq \partial u(W)$。任取 $x_1 \in W$ 与 $p \in \partial v_\delta(x_1)$，考虑连续函数

$$w(x) := u(x) - \bigl[v_\delta(x_1) - t + p\cdot(x - x_1)\bigr] \qquad (x \in \Omega).$$

由于 $p \in \partial v_\delta(x_1)$，对一切 $x \in \Omega$ 都有 $v_\delta(x) \ge v_\delta(x_1) + p\cdot(x - x_1)$。于是：

- 对 $x \in \Omega \setminus W$，有 $u(x) \ge v_\delta(x) - t \ge v_\delta(x_1) - t + p\cdot(x - x_1)$，故 $w(x) \ge 0$；
- 在 $x_1 \in W$ 处，$w(x_1) = u(x_1) - (v_\delta(x_1) - t) \lt 0$。

因此 $w$ 在 $\overline{W}$ 上的最小值必在某个内点 $x_2 \in W$ 处取得，且满足 $w(x_2) \le w(x_1) \lt 0 \le w(x)$（对一切 $x \in \Omega \setminus W$）。换言之，$x_2$ 是 $w$ 在**整个 $\Omega$** 上的全局极小点！即对一切 $x \in \Omega$，

$$u(x) - u(x_2) \ge p\cdot(x - x_2),$$

故 $p \in \partial u(x_2) \subseteq \partial u(W)$。取 Lebesgue 测度即得 $\mu_{v_\delta}(W) \le \mu_u(W)$。

**第二步**：证明严格不等式 $\mu_{v_\delta}(W) \ge \mu_v(W) + (2\delta)^n \lvert W\rvert$。取光滑标准磨光核 $\rho_k$ 构造光滑凸逼近 $v_k := v * \rho_k$，在任意紧含开集 $\overline{U} \subset W$ 上，$v_k \to v$ 一致且 $v_{k,\delta} := v_k + \delta(\lvert x\rvert^2 - R^2) \to v_\delta$ 一致。对于任意半正定对称矩阵 $A = D^2 v_k(x)$（特征值 $\lambda_i \ge 0$），展开乘积立刻有

$$\det(A + 2\delta I) = \prod_{i=1}^n (\lambda_i + 2\delta) \ge \prod_{i=1}^n \lambda_i + (2\delta)^n = \det A + (2\delta)^n.$$

在 $U$ 上积分得 $\mu_{v_k}(U) + (2\delta)^n \lvert U\rvert \le \mu_{v_{k,\delta}}(U) \le \mu_{v_{k,\delta}}(\overline{U})$。利用弱收敛 $\mu_{v_k} \rightharpoonup \mu_v$ 与 $\mu_{v_{k,\delta}} \rightharpoonup \mu_{v_\delta}$ 的 Portmanteau 半连续性（开集取 $\liminf$，紧集取 $\limsup$）：

$$\mu_v(U) + (2\delta)^n \lvert U\rvert \le \liminf_{k\to\infty} \bigl(\mu_{v_k}(U) + (2\delta)^n\lvert U\rvert\bigr) \le \limsup_{k\to\infty} \mu_{v_{k,\delta}}(\overline{U}) \le \mu_{v_\delta}(\overline{U}) \le \mu_{v_\delta}(W).$$

取递增开集列 $U_m \uparrow W$（$\overline{U_m} \subset W$）即得 $\mu_v(W) + (2\delta)^n \lvert W\rvert \le \mu_{v_\delta}(W)$。

综合两步与假设 $\mu_u \le \mu_v$：因 $W$ 是紧含于 $\Omega$ 的非空开集（$\lvert W\rvert \gt 0$ 且 $\mu_v(W) \lt \infty$），

$$\mu_v(W) \ge \mu_u(W) \ge \mu_{v_\delta}(W) \ge \mu_v(W) + (2\delta)^n \lvert W\rvert \gt \mu_v(W),$$

矛盾！故 $u \ge v$ 在 $\Omega$ 内成立。$\square$

*立即推论（唯一性）*：若 $u, v \in C(\overline{\Omega})$ 都是 $\mu_u = \mu_v = \nu$ 的 Alexandrov 弱解且 $u = v$ 在 $\partial\Omega$ 上，则 $u \equiv v$。

**Perron 方法存在性概要（Alexandrov 1958）**：设 $\Omega \subset \mathbb{R}^n$ 是**有界严格凸**域，$\varphi \in C(\partial\Omega)$，$\nu$ 是 $\Omega$ 上的有限 Borel 测度。定义**下解族**

$$\mathcal{S} := \bigl\{v \in C(\overline{\Omega}) \text{ 凸} : v\rvert_{\partial\Omega} \le \varphi,\;\; \mu_v \ge \nu \text{ 在 } \Omega \text{ 内}\bigr\},$$

并取上包络 $u(x) := \sup_{v \in \mathcal{S}} v(x)$。由比较原理，$\mathcal{S}$ 一致有上界；利用 $\Omega$ 的严格凸性在每个边界点可构造与 $\varphi$ 相贴的线性/二次凸障碍函数（下解与上解），保证 $u \in C(\overline{\Omega})$ 且 $u\rvert_{\partial\Omega} = \varphi$；最后利用“凸解局部替换”（在任意小球 $B \subset \Omega$ 内用 $\mu_w = \nu\rvert_B$、$w = u$ 在 $\partial B$ 的解去抬升 $u$，结合测度弱连续性）证出 $\mu_u = \nu$。这就是著名的 **Alexandrov 狄利克雷问题存在唯一性定理**。

### 3.4 Alexandrov–Bakelman–Pucci（ABP）极大值原理完整证明

ABP 极大值原理是二十世纪二阶椭圆 PDE 最重要的工具之一：它把线性方程传统的 $L^\infty$ 右端项控制（[第 5 章](05-distributions-sobolev-elliptic-pde.md)）一举推进到仅需 **$L^n$ 范数**控制，成为 Krylov–Safonov Harnack 不等式与 Evans–Krylov 理论的基石！

**定理 3.4（几何版 ABP 极大值原理）** 设 $\Omega \subset \mathbb{R}^n$ 是有界开集，$u \in C(\overline{\Omega})$ 为凸函数且 $u \ge 0$ 在 $\partial\Omega$ 上。则对任意 $x_0 \in \Omega$，

$$\bigl(-u(x_0)\bigr)^+ \le \frac{d_{\max}(x_0)}{\omega_n^{1/n}}\,\bigl(\mu_u(\Omega)\bigr)^{1/n}, \qquad d_{\max}(x_0) := \sup_{y \in \partial\Omega} \lvert y - x_0\rvert.$$

特别地，由于 $d_{\max}(x_0) \le \operatorname{diam}\Omega$，一致成立经典的几何估计

$$\sup_\Omega (-u) \le \frac{\operatorname{diam}\Omega}{\omega_n^{1/n}}\,\bigl(\mu_u(\Omega)\bigr)^{1/n}.$$

*完整证明*：若 $u(x_0) \ge 0$，不等式平凡。假设 $u(x_0) \lt 0$，记 $h := -u(x_0) = \lvert u(x_0)\rvert \gt 0$ 与 $d := d_{\max}(x_0) \gt 0$。构造顶点在 $(x_0, -h)$、在球面 $\partial B_d(x_0)$ 上高度为零的倒圆锥：

$$v(x) := \frac{h}{d}\,\lvert x - x_0\rvert - h.$$

（直观地，因为 $\overline{\Omega} \subseteq \overline{B_d(x_0)}$，在 $\partial\Omega$ 上有 $v \le 0 \le u$，而顶点处 $v(x_0) = -h = u(x_0)$，故圆锥像一把伞从下方顶住 $u$。）

直接证明开球 $B\bigl(0, h/d\bigr) \subseteq \partial u(\Omega)$：任取斜率 $p \in \mathbb{R}^n$ 满足 $\lvert p\rvert \lt h/d$（这等价于 $p \in \operatorname{int}\partial v(x_0)$）。考虑连续函数 $w(x) := u(x) - p\cdot(x - x_0)$：

- 在 $x_0$ 处：$w(x_0) = u(x_0) = -h$；
- 对任意边界点 $y \in \partial\Omega$：由 Cauchy–Schwarz 与 $\lvert y - x_0\rvert \le d$，

$$w(y) = u(y) - p\cdot(y - x_0) \ge 0 - \lvert p\rvert\,\lvert y - x_0\rvert \ge -\lvert p\rvert d \gt -h = w(x_0).$$

因此 $w$ 在 $\overline{\Omega}$ 上的最小值必定在某个**内点** $x_* \in \Omega$ 处取得！于是对一切 $x \in \Omega$，

$$u(x) - p\cdot(x - x_0) \ge u(x_*) - p\cdot(x_* - x_0) \iff u(x) \ge u(x_*) + p\cdot(x - x_*).$$

这正是 $p \in \partial u(x_*) \subseteq \partial u(\Omega)$ 的定义！

既已证得 $B(0, h/d) \subseteq \partial u(\Omega)$，两边取 $n$ 维 Lebesgue 测度立得

$$\omega_n \left(\frac{h}{d}\right)^n = \bigl\lvert B(0, h/d)\bigr\rvert \le \lvert \partial u(\Omega)\rvert = \mu_u(\Omega).$$

两边开 $n$ 次方并整理，即得

$$\lvert u(x_0)\rvert \le \frac{d_{\max}(x_0)}{\omega_n^{1/n}}\,\bigl(\mu_u(\Omega)\bigr)^{1/n} \le \frac{\operatorname{diam}\Omega}{\omega_n^{1/n}}\,\bigl(\mu_u(\Omega)\bigr)^{1/n}.$$

（顺便一提：对于圆锥 $u(x) = c(\lvert x\rvert - 1)$ 定义在单位球 $B_1(0)$ 上，在中心 $x_0 = 0$ 处有 $d_{\max}(0) = 1$、$\mu_u(B_1) = \omega_n c^n$，**第一不等式精确取到等号**！见自检问题 2。）$\square$

**从几何 ABP 到线性 PDE 的 $L^n$ ABP 极大值原理**：设 $\Omega \subset \mathbb{R}^n$ 为有界开集，考虑二阶非散度型线性算子

$$Lu := a^{ij}(x)\,\partial_{ij} u = f(x) \quad \text{在 } \Omega \text{ 内},$$

其中 $A(x) := (a^{ij}(x)) \in \mathcal{S}_+^n$ 处处正定，记 $\mathcal{D}^*(x) := \bigl(\det A(x)\bigr)^{1/n}$。假设 $u \in C^2(\Omega) \cap C(\overline{\Omega})$ 且 $u \ge 0$ 在 $\partial\Omega$ 上（若要控制 $\sup_\Omega u$ 则对 $-u$ 应用）。

**第一步（下凸包络）**：取包含 $\Omega$ 的开球 $B \supset \Omega$，将 $u^- := \min(u, 0)$ 延拓为 $B$ 上零外延的连续函数，定义其**下凸包络（lower convex envelope）**：

$$\Gamma_u(x) := \sup\bigl\{\ell(x) : \ell \text{ 为仿射函数，且 } \ell \le u^- \text{ 在 } B \text{ 上}\bigr\}.$$

容易验证 $\Gamma_u \in C(\overline{B})$ 凸，满足 $\Gamma_u \le u^- \le 0$、$\Gamma_u = 0$ 在 $\partial B$ 上，且 $\inf_\Omega \Gamma_u = \inf_\Omega u^-$。定义**接触集（contact set）**

$$\mathcal{C} := \bigl\{x \in \Omega : \Gamma_u(x) = u(x)\bigr\}.$$

在接触集之外，任何支撑超平面都无法只在一个内点接触而必须沿直线延伸至边界或接触集，故可以证明 $\mu_{\Gamma_u}(\Omega \setminus \mathcal{C}) = 0$（事实上 $\partial \Gamma_u(B) = \partial \Gamma_u(\mathcal{C})$，见 Gilbarg–Trudinger 引理 9.3）。

**第二步（接触集上的 Hessian 比较与 AM–GM）**：在每个接触点 $x \in \mathcal{C}$ 处，因 $\Gamma_u \le u$ 且 $\Gamma_u(x) = u(x)$，任意 $p \in \partial \Gamma_u(x)$ 都是 $u$ 的下支撑斜率，而 $u \in C^2$，故必有 $\partial \Gamma_u(x) = \{\nabla u(x)\}$ 且 $D^2 u(x) \ge 0$。进一步，通过下凸包络的 $C^{1,1}$ 正则性与面积公式可得

$$\mu_{\Gamma_u}(B) = \lvert \partial \Gamma_u(\mathcal{C})\rvert = \lvert \nabla u(\mathcal{C})\rvert \le \int_{\mathcal{C}} \det(D^2 u(x))\,dx.$$

在 $x \in \mathcal{C}$ 处，$A = (a^{ij}(x)) \gt 0$ 与 $B_H := D^2 u(x) \ge 0$ 都是对称半正定矩阵。令 $\mu_1, \dots, \mu_n \ge 0$ 为对称半正定矩阵 $A^{1/2} B_H A^{1/2}$ 的特征值，应用**算术–几何均值不等式（AM–GM）**：

$$\bigl(\det A \cdot \det B_H\bigr)^{1/n} = \bigl(\det(A^{1/2} B_H A^{1/2})\bigr)^{1/n} = \left(\prod_{k=1}^n \mu_k\right)^{1/n} \le \frac{1}{n}\sum_{k=1}^n \mu_k = \frac{1}{n}\operatorname{tr}(A B_H) = \frac{1}{n} a^{ij}\partial_{ij} u = \frac{f(x)}{n}.$$

（特别地，在接触集 $\mathcal{C}$ 上必有 $f(x) \ge 0$！）两边取 $n$ 次方得

$$\det(D^2 u(x)) \le \left(\frac{f^+(x)}{n\,\mathcal{D}^*(x)}\right)^n \qquad (x \in \mathcal{C}),$$

其中 $f^+ := \max(f, 0)$。

**第三步（代入几何 ABP）**：把上式代入定理 3.4（注意 $B$ 的直径可取任意接近 $\operatorname{diam}\Omega$，即令球或取包含 $\Omega$ 的凸包 $\operatorname{conv}(\Omega)$ 使得 $\operatorname{diam}(\operatorname{conv}\Omega) = \operatorname{diam}\Omega$），即得**线性椭圆 PDE 的 ABP 极大值原理**：

$$\sup_\Omega (-u) \le \frac{\operatorname{diam}\Omega}{n\,\omega_n^{1/n}}\,\left\lVert \frac{f^+}{\mathcal{D}^*}\right\rVert_{L^n(\Omega)}.$$

当算子一致椭圆 $\lambda I \le A(x) \le \Lambda I$ 时，有 $\mathcal{D}^*(x) \ge \lambda$，于是

$$\sup_\Omega (-u) \le \frac{\operatorname{diam}\Omega}{n\,\lambda\,\omega_n^{1/n}}\,\lVert f^+\rVert_{L^n(\Omega)}.$$

（符号核验：在一维区间 $(-1, 1)$ 上解 $u'' = 1, u(\pm 1) = 0$ 得 $u(x) = \frac{1}{2}(x^2 - 1) \le 0$，此时 $f^+ = 1 \gt 0$，右端确实严格为正！）

---

## 4. 内部正则性的分水岭：Pogorelov 反例、仿射不变性与 Caffarelli 理论

对于线性一致椭圆方程 $a^{ij}\partial_{ij} u = f$，只要右端光滑且 $a^{ij}$ 光滑，解就自动内部光滑；哪怕 $a^{ij}$ 仅可测，也有 De Giorgi–Nash–Moser / Krylov–Safonov 的 $C^{0,\alpha}$ 正则性。然而对于实 Monge–Ampère 方程 $\det(D^2 u) = f(x)$，即便右端 $f$ 是**严格正的实解析函数**，在高维（$n \ge 3$）中解的内部光滑性也会彻底崩塌！

### 4.1 $\mathrm{SL}(n)$ 仿射不变性、截面与 John 椭球

解开 Monge–Ampère 正则性秘密的第一把钥匙是它惊人的对称群。与拉普拉斯算子仅在正交变换 $\mathrm{O}(n)$ 下不变不同，Monge–Ampère 算子在**整个特殊线性群 $\mathrm{SL}(n, \mathbb{R})$（保体积仿射变换）**下不变！

设 $A \in \mathrm{GL}(n, \mathbb{R})$，$x_0 \in \Omega$，$\mu \gt 0$，$\ell(x) = a + p\cdot x$ 为任意仿射函数，定义重标度函数

$$\tilde{u}(y) := \mu\bigl[u(x_0 + Ay) - \ell(x_0 + Ay)\bigr].$$

链式法则给出 $D^2 \tilde{u}(y) = \mu\,A^T D^2 u(x_0 + Ay)\,A$，取行列式立得

$$\det\bigl(D^2 \tilde{u}(y)\bigr) = \mu^n (\det A)^2\,\det\bigl(D^2 u(x_0 + Ay)\bigr).$$

特别地，当 $A \in \mathrm{SL}(n, \mathbb{R})$（$\det A = \pm 1$）且 $\mu = 1$ 时，方程形式**完全不变**！

这揭示了一个根本几何事实：**欧氏圆球 $B_r(x_0)$ 不是 Monge–Ampère 方程的自然邻域**——因为保体积的压扁变换 $A = \mathrm{diag}(\varepsilon, \varepsilon^{-1})$ 会把圆球变成极其细长的椭圆却保持 $\det(D^2 u)$ 不变！方程真正的内蕴邻域是凸函数自身的**截面（section）**：

$$S_h(x_0) := \bigl\{x \in \Omega : u(x) \lt u(x_0) + p_0\cdot(x - x_0) + h\bigr\} \qquad \bigl(p_0 \in \partial u(x_0),\; h \gt 0\bigr).$$

只要截面紧含于 $\Omega$（$\overline{S_h(x_0)} \subset \Omega$），它就是一个有界开凸集。由 **John 椭球引理（1948）**：对任意有界开凸集 $K \subset \mathbb{R}^n$，存在唯一的极大体积椭球 $E \subseteq K$（中心记为 $x_E$），满足

$$E \subseteq K \subseteq n\,(E - x_E) + x_E$$

（若 $K$ 关于中心对称，放大系数可收紧为 $\sqrt{n}$）。于是总存在可逆仿射映射 $T(x) = A^{-1}(x - x_E)$ 将 $E$ 映为单位球 $B_1(0)$，从而把“可能极扁极长”的截面 $S_h(x_0)$ **归一化（normalize）**成几乎圆滚滚的凸集：

$$B_1(0) \subseteq \widetilde{S} := T\bigl(S_h(x_0)\bigr) \subseteq B_n(0).$$

同时定义归一化函数

$$v(y) := \frac{1}{h}\Bigl[u(T^{-1} y) - u(x_0) - p_0\cdot(T^{-1} y - x_0) - h\Bigr] \qquad (y \in \widetilde{S}).$$

则 $v$ 满足标准边界条件 $v = 0$ 在 $\partial\widetilde{S}$ 上、$\min_{\widetilde{S}} v = -1$，且其 Monge–Ampère 测度为

$$\det(D^2 v(y)) = \frac{(\det A)^2}{h^n}\,f(T^{-1} y).$$

若右端满足一致夹逼 $0 \lt \lambda \le f \le \Lambda$，则由 ABP 极大值原理与基本体积估式（Alexandrov–Caffarelli 估式）可以证明截面的体积严格标度为 $\lvert S_h(x_0)\rvert \simeq h^{n/2}$！由于 $B_1 \subseteq T(S_h) \subseteq B_n$，有 $\det A = \lvert S_h\rvert / \lvert \widetilde{S}\rvert \simeq h^{n/2}$，从而神奇的抵消发生：

$$\frac{(\det A)^2}{h^n} \simeq \frac{(h^{n/2})^2}{h^n} = 1!$$

这意味着**在任意小的尺度 $h \to 0$ 上**，经 John 椭球归一化后的 $v$ 仍然生活在标准几何尺寸 $[B_1, B_n]$ 内、高度为 $1$、并且 $\det(D^2 v)$ 仍一致夹逼在 $[c_1\lambda, c_2\Lambda]$ 之间！这正是 Caffarelli 理论能做“放大紧性逼近”的核心引擎。

### 4.2 三维及以上的崩塌：Pogorelov 反例（1971）

若 $u$ 不再严格凸，截面 $S_h(x_0)$ 就可能沿着某条直线段永远无法收缩到一点，John 椭球的纵横比会发散到无穷！1971 年，**A. V. Pogorelov** 构造了一个极其简短的显式反例，彻底击碎了“$n \ge 3$ 维光滑右端必有 $C^2$ 内解”的幻想。

在 $n \ge 3$ 维中写 $x = (x', x_n)$（$x' \in \mathbb{R}^{n-1}$），记 $r := \lvert x'\rvert$，取指数

$$\alpha := 2 - \frac{2}{n} \in (1, 2),$$

并定义

$$u(x', x_n) := \lvert x'\rvert^{\,2 - 2/n}\,\bigl(1 + x_n^2\bigr).$$

**完整验算 $\det(D^2 u)$**：记 $g(x_n) := 1 + x_n^2$（故 $g' = 2x_n, g'' = 2$）。由 $x'$-旋转不变性，不妨在点 $x = (r, 0, \dots, 0, x_n)$（$r \gt 0$）处计算 Hessian 矩阵。

一阶导数：$\partial_1 u = \alpha r^{\alpha - 1} g$，$\partial_j u = 0$（$2 \le j \le n-1$），$\partial_n u = r^\alpha g'$。

二阶导数：

- $u_{11} = \alpha(\alpha - 1) r^{\alpha - 2} g$；
- 对 $2 \le j \le n-1$：由 $\partial_j(r^\alpha) = \alpha r^{\alpha - 2} x_j$ 在 $x_j = 0$ 处再求导，得 $u_{jj} = \alpha r^{\alpha - 2} g$；
- 交叉项 $u_{1j} = 0$、$u_{jk} = 0$（$2 \le j \neq k \le n-1$）、$u_{jn} = 0$（$2 \le j \le n-1$）；
- 与 $x_n$ 相关的项：$u_{1n} = \alpha r^{\alpha - 1} g'$，$u_{nn} = r^\alpha g''$。

因此 Hessian 矩阵呈块对角形态：前 $(n-2)$ 个对角元均为 $\alpha r^{\alpha - 2} g$（来自 $x_2, \dots, x_{n-1}$），余下一个 $2 \times 2$ 分块在 $(x_1, x_n)$ 方向：

$$H_{(1,n)} = \begin{pmatrix} \alpha(\alpha - 1) r^{\alpha - 2} g & \alpha r^{\alpha - 1} g' \\ \alpha r^{\alpha - 1} g' & r^\alpha g'' \end{pmatrix}.$$

直接计算行列式：

$$\det H_{(1,n)} = r^{2\alpha - 2}\Bigl[\alpha(\alpha - 1) g g'' - \alpha^2 (g')^2\Bigr].$$

乘上其余 $(n-2)$ 个对角元，总行列式为

$$\det(D^2 u) = \bigl(\alpha r^{\alpha - 2} g\bigr)^{n-2} r^{2\alpha - 2}\Bigl[\alpha(\alpha - 1) g g'' - \alpha^2 (g')^2\Bigr].$$

检查 $r$ 的总幂次：

$$(n - 2)(\alpha - 2) + (2\alpha - 2) = n\alpha - 2n + 2 = n\!\left(2 - \frac{2}{n}\right) - 2n + 2 = 0!$$

奇异因子 $r$ **精确消光**！代入 $g = 1 + x_n^2, g' = 2x_n, g'' = 2$：

$$\alpha(\alpha - 1) g g'' - \alpha^2 (g')^2 = 2\alpha\Bigl[(\alpha - 1)(1 + x_n^2) - 2\alpha x_n^2\Bigr] = 2\alpha\Bigl[(\alpha - 1) - (\alpha + 1) x_n^2\Bigr].$$

代回 $\alpha = 2 - 2/n$（注意 $\alpha - 1 = 1 - 2/n$、$\alpha + 1 = 3 - 2/n$），得到极其优美的闭式：

$$\det(D^2 u) = 2\alpha^{n-1}\bigl(1 + x_n^2\bigr)^{n-2}\!\left[\left(1 - \frac{2}{n}\right) - \left(3 - \frac{2}{n}\right) x_n^2\right].$$

逐条检验性质：

**1. 凸性与严格正有界光滑右端**：因为 $n \ge 3$，有 $\alpha - 1 = 1 - \frac{2}{n} \gt 0$！在圆柱邻域

$$\Omega := \left\{(x', x_n) : \lvert x'\rvert \lt 1,\;\; \lvert x_n\rvert \lt \sqrt{\frac{n - 2}{3n - 2}}\right\}$$

内，在 $x' \neq 0$ 处所有主子式（$u_{jj}, u_{11}, u_{nn}, \det H_{(1,n)}$）均严格为正，故 $D^2 u \gt 0$；而在奇异轴 $\{x' = 0\}$ 上 $\nabla u = 0$（因 $\alpha \gt 1$，故 $u \in C^1(\overline{\Omega})$），且 $u \ge 0$、$\partial u(\{x' = 0\}) = \{0\}$ 测度为零。因此 $u$ 是 $\Omega$ 上真正的**凸 Alexandrov 弱解**！在更小的柱域 $\lvert x_n\rvert \le \frac{1}{2}\sqrt{\frac{n-2}{3n-2}}$ 内，右端 $f(x) = \det(D^2 u)$ 是仅依赖于 $x_n$ 的**光滑多项式**，且严格夹逼于 $0 \lt \lambda \le f \le \Lambda$！

**2. 正则性崩塌**：尽管右端 $f$ 是实解析的，在 $x' = 0$ 附近 $\nabla_{x'} u \sim \lvert x'\rvert^{1 - 2/n}$，故 $u$ 仅属于 $C^{1,\,1 - 2/n}_{\mathrm{loc}}$（在 $n = 3$ 维仅 $C^{1, 1/3}$！），二阶导数 $D^2 u \sim r^{-2/n}$ 沿整条 $x_n$-轴**爆破**——甚至不属于 $W^{2,p}_{\mathrm{loc}}$ 当 $p \ge \frac{n(n-1)}{2}$！

**3. 几何病根**：沿整条 $x_n$-轴 $\{x' = 0\}$，$u(0, x_n) \equiv 0$ 恒为零——**解失去严格凸性**，包含了一整条贯穿定义域、两端触及边界 $\partial\Omega$ 的直线段！

**4. 为何二维（$n = 2$）免受此劫？**：当 $n = 2$ 时 $\alpha = 1$，$\alpha - 1 = 0$，上式给出 $\det(D^2 u) = -4x_2^2 \lt 0$，不再是凸解！事实上，**Alexandrov–Heinz 定理（1955）**证明：在二维中，任何满足 $\mu_u \ge \lambda\,dx$（$\lambda \gt 0$）的凸解都**自动严格凸**，绝不可能包含直线段！

### 4.3 Caffarelli 内部正则性理论（1990）

Luis Caffarelli 在 1990 年前后的一系列奠基性论文中彻底揭示了高维 Monge–Ampère 内部正则性的全部结构：**Pogorelov 例子里的“贯穿直线段”是唯一可能出现的障碍！**

**定理 4.1（Caffarelli 局部化与严格凸定理，1990）** 设 $u$ 是 $\Omega \subset \mathbb{R}^n$ 上的凸 Alexandrov 弱解，满足 $0 \lt \lambda \le \det(D^2 u) \le \Lambda$。设 $\ell$ 是 $u$ 在某点 $x_0 \in \Omega$ 处的仿射支撑平面，定义接触集

$$\Sigma := \bigl\{x \in \Omega : u(x) = \ell(x)\bigr\}.$$

如果 $\Sigma$ 包含不止一个点，那么 **$\Sigma$ 不可能在 $\Omega$ 内有任何极值点（exposed point）**——换句话说，每一条穿过 $x_0$ 的 $\Sigma$ 内直线段都必须一直延伸并**触及边界 $\partial\Omega$**！

**直接推论**：如果 $u = 0$ 在严格凸边界 $\partial\Omega$ 上（零 Dirichlet 边值问题），那么边界上无法容许任何两端在 $\partial\Omega$ 上且 $u = \ell$ 的直线段在内部出现（即 $u \lt 0$ 在内部、$u = 0$ 在边界，不可能有水平支撑段触及 $\partial\Omega$），于是解 $u$ **自动严格凸**！这解释了 Pogorelov 早先（1978）发现的现象：零边界条件下光滑右端确有光滑内解。

在**严格凸性**得以保证（即 $S_h(x_0)$ 在充分小的 $h$ 下紧含于 $\Omega$）后，Caffarelli 建立了完整的三级内部正则性阶梯：

| 右端 $f$ 条件（且 $0 \lt \lambda \le f \le \Lambda$） | 解的内部正则性（假设 $u$ 严格凸） | 核心机制 |
| :--- | :--- | :--- |
| $f \in L^\infty(\Omega)$（仅正有界可测） | $u \in C^{1,\alpha}_{\mathrm{loc}}(\Omega)$（某 $\alpha(n,\lambda,\Lambda) \in (0,1)$） | 仿射归一化 + 截面吞噬性质（engulfing property）与体积衰减 |
| $f \in C^0(\Omega)$（连续） | $u \in W^{2,p}_{\mathrm{loc}}(\Omega)$（对**一切** $1 \le p \lt \infty$） | 冻结 $f \approx f(x_0)$ 逼近 + Vitali 覆盖与抛物面接触好集测度衰减 |
| $f \in C^{0,\alpha}(\Omega)$（$0 \lt \alpha \lt 1$，Hölder 连续） | $u \in C^{2,\alpha}_{\mathrm{loc}}(\Omega)$（进而 $f \in C^{k,\alpha} \implies u \in C^{k+2,\alpha}_{\mathrm{loc}}$） | 归一化截面上的二进微扰迭代（Schauder 型估计） |

*补充前沿注记*：若 $f \in L^\infty$ 仅可测而**不连续**，Caffarelli（1990）用反例说明 $u$ 不一定属于所有 $W^{2,p}_{\mathrm{loc}}$；但 De Philippis–Figalli–Savin（2013）证明了仍必有某个 $\varepsilon(n,\lambda,\Lambda) \gt 0$ 使得 $u \in W^{2, 1+\varepsilon}_{\mathrm{loc}}(\Omega)$！

**证明脉络鸟瞰（以 $C^{2,\alpha}$ 为例）**：在点 $x_0 \in \Omega$ 附近，因 $u$ 严格凸，充分小的截面 $S_h(x_0)$ 紧含于 $\Omega$。用 John 椭球归一化（第 4.1 节）得到 $v$ 满足 $\det(D^2 v) = \tilde{f}$、$B_1 \subseteq \widetilde{S} \subseteq B_n$、$v = 0$ 在 $\partial\widetilde{S}$ 上。由于 $f \in C^{0,\alpha}$，缩小 $h$ 后震荡 $\lvert \tilde{f}(y) - \tilde{f}(0)\rvert \le \varepsilon$ 可任意小。比较 $v$ 与**常右端模型解**

$$\det(D^2 w) = \tilde{f}(0) \quad \text{在 } \widetilde{S} \text{ 内}, \qquad w = 0 \quad \text{在 } \partial\widetilde{S} \text{ 上}.$$

模型解 $w$ 在内部是**光滑的**（由 Pogorelov 内部 $C^2$ 估计 + 下节的 Evans–Krylov 定理！），因此它在原点处拥有精确的二次 Taylor 展开 $w(y) = w(0) + \nabla w(0)\cdot y + \frac{1}{2} y^T Q y + O(\lvert y\rvert^3)$，其中 $Q = D^2 w(0) \in \mathcal{S}_+^n$ 有统一的上下界 $cI \le Q \le CI$。通过紧性与比较原理，$\lVert v - w\rVert_{L^\infty}$ 由 $\varepsilon$ 控制；于是 $u$ 被一个二次多项式以比 $h$ 更高阶的精度逼近。将此归一化逼近按几何级数 $r_k = \rho^k$（$0 \lt \rho \lt 1$）迭代，若每步震荡按 $r_k^\alpha$ 衰减，则各步矩阵 $Q_k$ 形成 Cauchy 列并收敛于 $D^2 u(x_0)$，且 $\lvert u(x) - \ell(x) - \frac{1}{2}(x-x_0)^T D^2 u(x_0)(x-x_0)\rvert \le C\lvert x - x_0\rvert^{2+\alpha}$——这恰是 $u \in C^{2,\alpha}_{\mathrm{loc}}$ 的 Campanato 刻画！

### 4.4 Evans–Krylov 定理（1982）：从 $C^{1,1}$ 自动跃升到 $C^{2,\alpha}$

上述“常右端模型解 $w$ 自动光滑”以及[第 11 章](11-complex-monge-ampere-yau-calabi-conjecture.md)丘成桐 Calabi 猜想证明的最后临门一脚，都依赖一个里程碑定理：

**定理 4.2（Evans–Krylov，1982）** 设 $F \colon \mathcal{S}^n \to \mathbb{R}$ 光滑、**一致椭圆**（$\lambda I \le (F^{ij}(M)) \le \Lambda I$，其中 $F^{ij} = \frac{\partial F}{\partial M_{ij}}$）且为**凹函数**（二阶导数张量 $F^{ij,kl}(M) \le 0$）。若 $u \in C^4(\Omega)$ 是 $F(D^2 u) = 0$ 的解且具有一致 $C^{1,1}$ 界（即 $\lVert D^2 u\rVert_{L^\infty(\Omega)} \le K$），则对任意紧含子域 $\Omega' \subset \Omega$（$\overline{\Omega'} \subset \Omega$），存在 $\alpha = \alpha(n, \lambda, \Lambda) \in (0, 1)$ 与 $C$ 使得

$$\lVert u\rVert_{C^{2,\alpha}(\Omega')} \le C\bigl(n, \lambda, \Lambda, \operatorname{dist}(\Omega', \partial\Omega), K\bigr).$$

*关键机制（凹性如何创造出线性椭圆下解）*：对 $F(D^2 u) = 0$ 沿任意单位方向 $e \in S^{n-1}$ 求一阶导，得 $u_e$ 满足线性一致椭圆方程

$$F^{ij}(D^2 u)\,\partial_{ij}(u_e) = 0.$$

再沿同一方向 $e$ 求一次导，记 $w := u_{ee}$：

$$F^{ij}(D^2 u)\,\partial_{ij}(u_{ee}) + F^{ij,kl}(D^2 u)\,u_{e,ij}\,u_{e,kl} = 0.$$

**凹性 $F^{ij,kl} \le 0$ 立刻给出第二项 $\le 0$**，从而纯二阶导数 $u_{ee}$ 是线性一致椭圆算子 $a^{ij}\partial_{ij} := F^{ij}(D^2 u)\partial_{ij}$ 的**下解**：

$$a^{ij}(x)\,\partial_{ij}(u_{ee}) \ge 0!$$

这一不等式配合凹性蕴含的差商单调性，允许对一组覆盖 $\mathcal{S}^n$ 的有限方向 $\{e_\nu\}$ 上的 $u_{e_\nu e_\nu}$ 同时施用 Krylov–Safonov 弱 Harnack 不等式（其基础正是第 3.4 节的 ABP 极大值原理！），迫使 $D^2 u$ 的震荡在缩小的球上按固定比例衰减，从而得到 $D^2 u \in C^{0,\alpha}_{\mathrm{loc}}$！

对于 Monge–Ampère 方程，一旦拥有 $C^2$ 界 $0 \lt c I \le D^2 u \le C I$，由第 2.2 节命题 2.2，改写后的方程

$$F(D^2 u) := \bigl(\det D^2 u\bigr)^{1/n} - f^{1/n} = 0 \quad \text{或} \quad \ln\det(D^2 u) - \ln f = 0$$

同时满足一致椭圆性与**凹性**，因此从 $C^{1,1}$ 到 $C^{2,\alpha}$ 再到 bootstrap $C^\infty$ 一马平川！

---

## 5. 最优传输、Brenier 极分解定理与 Wasserstein 几何

### 5.1 Monge 问题（1781）、Kantorovich 松弛与对偶（1942）

1781 年，法国工程师 Gaspard Monge 提出了一个直观的土方搬运问题：给定 $\mathbb{R}^n$ 上两个总质量相同的 Borel 概率测度 $\mu$（土堆）与 $\nu$（填坑），以及将单位质量从 $x$ 搬运到 $y$ 的代价函数 $c(x, y)$，寻找一个 Borel 映射 $T \colon \mathbb{R}^n \to \mathbb{R}^n$ 满足**推前条件（pushforward）** $T_\# \mu = \nu$（即对一切 Borel 集 $B$ 有 $\mu(T^{-1}(B)) = \nu(B)$，等价于对一切有界连续函数 $\phi$ 有 $\int \phi(T(x))\,d\mu(x) = \int \phi(y)\,d\nu(y)$），使得总传输代价

$$\mathcal{I}[T] := \int_{\mathbb{R}^n} c\bigl(x, T(x)\bigr)\,d\mu(x)$$

最小。

Monge 问题的难点在于推前约束 $T_\# \mu = \nu$ 极度非线性，而且当 $\mu = \delta_0$、$\nu = \frac{1}{2}(\delta_{-1} + \delta_1)$ 时甚至**不存在**满足要求的映射（单点质量无法劈成两半！）。1942 年，L. Kantorovich 提出了一个划时代的**线性松弛**：允许“劈开质量”，把确定映射 $T$ 推广为 $\mathbb{R}^n \times \mathbb{R}^n$ 上的概率测度（**传输计划 / 耦合**）$\pi \in \Pi(\mu, \nu)$，其第一、第二边缘分布分别为 $\mu$ 与 $\nu$（即 $\pi(A \times \mathbb{R}^n) = \mu(A)$、$\pi(\mathbb{R}^n \times B) = \nu(B)$）。于是问题变为无限维线性规划：

$$\inf_{\pi \in \Pi(\mu, \nu)} \iint_{\mathbb{R}^n \times \mathbb{R}^n} c(x, y)\,d\pi(x, y).$$

本书重点关注**二次代价** $c(x, y) = \frac{1}{2}\lvert x - y\rvert^2$。在具有有限二阶矩的概率测度空间 $\mathcal{P}_2(\mathbb{R}^n) := \{\mu \in \mathcal{P}(\mathbb{R}^n) : M_2(\mu) := \int \lvert x\rvert^2\,d\mu \lt \infty\}$ 上，定义 **$2$-Wasserstein 距离**：

$$W_2^2(\mu, \nu) := \inf_{\pi \in \Pi(\mu, \nu)} \iint_{\mathbb{R}^n \times \mathbb{R}^n} \lvert x - y\rvert^2\,d\pi(x, y).$$

（注意因子 $2$：$\frac{1}{2} W_2^2(\mu, \nu) = \inf_\pi \iint \frac{1}{2}\lvert x - y\rvert^2\,d\pi$。）

**Kantorovich 对偶定理**（定价诠释：假设承包商在 $x$ 处收购土方价为 $-\varphi(x)$，在 $y$ 处出售价为 $\psi(y)$，要求 $\varphi(x) + \psi(y) \le c(x, y)$ 以确保不贵于自运）：

$$\inf_{\pi \in \Pi(\mu, \nu)} \iint c(x, y)\,d\pi(x, y) = \sup_{(\varphi, \psi) \in \Phi_c} \left(\int_{\mathbb{R}^n} \varphi(x)\,d\mu(x) + \int_{\mathbb{R}^n} \psi(y)\,d\nu(y)\right),$$

其中容许对偶势集合 $\Phi_c := \bigl\{(\varphi, \psi) \in L^1(\mu) \times L^1(\nu) : \varphi(x) + \psi(y) \le c(x, y)\bigr\}$。

*弱对偶（一行即证）*：对任意 $\pi \in \Pi(\mu, \nu)$ 与 $(\varphi, \psi) \in \Phi_c$，利用边缘分布性质直接积分不等式 $\varphi(x) + \psi(y) \le c(x, y)$：

$$\int \varphi\,d\mu + \int \psi\,d\nu = \iint \bigl(\varphi(x) + \psi(y)\bigr)\,d\pi(x, y) \le \iint c(x, y)\,d\pi(x, y).$$

（强对偶即等号成立可由 Hahn–Banach / Fenchel–Rockafellar 对偶定理证明，见 Villani 定理 1.3。）

现在针对二次代价 $c(x, y) = \frac{1}{2}\lvert x - y\rvert^2 = \frac{1}{2}\lvert x\rvert^2 + \frac{1}{2}\lvert y\rvert^2 - x\cdot y$ 作**Legendre–Fenchel 变换改写**（这是连接最优传输与凸分析的魔法一步！）：令

$$u(x) := \frac{1}{2}\lvert x\rvert^2 - \varphi(x), \qquad v(y) := \frac{1}{2}\lvert y\rvert^2 - \psi(y).$$

则不等式约束瞬间变为极其干净的配对约束：

$$\varphi(x) + \psi(y) \le \frac{1}{2}\lvert x - y\rvert^2 \iff u(x) + v(y) \ge x\cdot y,$$

且对偶目标变为

$$\int \varphi\,d\mu + \int \psi\,d\nu = \frac{1}{2} M_2(\mu) + \frac{1}{2} M_2(\nu) - \left(\int u\,d\mu + \int v\,d\nu\right).$$

于是二次代价 Kantorovich 对偶等价于极小化问题：

$$\inf\left\{\int u\,d\mu + \int v\,d\nu : u(x) + v(y) \ge x\cdot y\right\}.$$

对于任意满足 $u(x) + v(y) \ge x\cdot y$ 的函数对，由 Legendre–Fenchel 变换 $u^*(y) := \sup_{x \in \mathbb{R}^n}(x\cdot y - u(x))$ 定义知必有 $v(y) \ge u^*(y)$！故将 $v$ 替换为 $u^*$ 只会**减小** $\int u\,d\mu + \int v\,d\nu$ 并仍保持约束 $u(x) + u^*(y) \ge x\cdot y$；同理再将 $u$ 替换为 $u^{**} = (u^*)^* \le u$ 又只会进一步减小目标值！因此（用常规记号，把 $u^{**}$ 仍记为 $u$）：

**极小值可以在一对互相共轭的下半连续凸函数 $(u, u^*)$ 上达到！**（在一般代价 $c(x,y)$ 下对应的概念是 **$c$-凸性**；对二次代价，$c$-凸性 $\varphi(x) = \inf_y (\frac{1}{2}\lvert x-y\rvert^2 - \psi(y))$ 恰好等价于 $u(x) = \frac{1}{2}\lvert x\rvert^2 - \varphi(x)$ 是通常意义下的**凸函数**！）

### 5.2 Brenier 极分解定理（1987 / 1991）与 Monge–Ampère 方程

**定理 5.1（Brenier 极分解定理）** 设 $\mu, \nu \in \mathcal{P}_2(\mathbb{R}^n)$，且 $\mu$ 关于 Lebesgue 测度绝对连续（$\mu \ll dx$）。则：

1. **存在性与梯度结构**：存在下半连续凸函数 $u \colon \mathbb{R}^n \to (-\infty, +\infty]$，使得 $T := \nabla u$ 在 $\mu$-几乎处良定义，且满足 $T_\# \mu = \nu$；
2. **唯一最优性**：$T = \nabla u$ 是二次代价 Monge 问题的**唯一**（$\mu$-a.e.）最优传输映射，且 $\pi := (\mathrm{id} \times \nabla u)_\# \mu$ 是 Kantorovich 问题的**唯一**最优传输计划；
3. **逆映射**：若 $\nu$ 也绝对连续，则 $\nabla u^*$（$\mu, \nu$ 互逆意义下 $\nabla u^* \circ \nabla u = \mathrm{id}$ $\mu$-a.e.，$\nabla u \circ \nabla u^* = \mathrm{id}$ $\nu$-a.e.）是将 $\nu$ 运回 $\mu$ 的唯一最优映射。

*核心证明（基于 5.1 节对偶）*：由强对偶与紧性，存在最优传输计划 $\pi \in \Pi(\mu, \nu)$ 与最优共轭凸函数对 $(u, u^*)$ 满足

$$\iint \bigl(u(x) + u^*(y) - x\cdot y\bigr)\,d\pi(x, y) = 0.$$

由于 Fenchel–Young 不等式保证被积函数处处非负（$u(x) + u^*(y) - x\cdot y \ge 0$），必有对 $\pi$-几乎所有 $(x, y)$：

$$u(x) + u^*(y) = x\cdot y.$$

回忆凸分析基本等价关系：$u(x) + u^*(y) = x\cdot y \iff y \in \partial u(x)$！（验算：若 $u(x) + u^*(y) = x\cdot y$，则对任意 $z$ 有 $u(z) \ge z\cdot y - u^*(y) = u(x) + y\cdot(z - x)$，即 $y \in \partial u(x)$。）

现在关键之处来了：因 $u$ 是凸函数，其不可微点集在 Lebesgue 测度意义下为零集（Rademacher 定理）；而假设 $\mu \ll dx$，故该不可微点集对 $\mu$（从而对 $\pi$ 的第一边际）也是零测集！于是在 $\mu$-几乎所有 $x$ 处，次微分退化为单点集 $\partial u(x) = \{\nabla u(x)\}$！因此 $\pi$ 完全支撑在图集 $\{(x, \nabla u(x))\}$ 上，这意味着

$$\pi = (\mathrm{id} \times \nabla u)_\# \mu,$$

即 $\pi$ 由确定映射 $T = \nabla u$ 诱导！唯一性也立即可得：若 $\pi_1 = (\mathrm{id} \times \nabla u_1)_\# \mu$ 与 $\pi_2 = (\mathrm{id} \times \nabla u_2)_\# \mu$ 都是最优计划，则对于同一组最优对偶势 $(u, u^*)$，同时有 $\nabla u_1(x) \in \partial u(x)$ 与 $\nabla u_2(x) \in \partial u(x)$（$\mu$-a.e.），而 $\partial u(x) = \{\nabla u(x)\}$ 单点，故 $\nabla u_1(x) = \nabla u_2(x)$（$\mu$-a.e.）！$\square$

**为什么叫“极分解定理”？**：给定概率空间 $(\Omega, \mu)$（$\mu \ll dx$）与任意向量场 $S \in L^2(\Omega, \mu; \mathbb{R}^n)$，记推前测度 $\nu := S_\# \mu$。由 Brenier 定理，存在唯一的凸势梯度 $\nabla u$ 使 $(\nabla u)_\# \mu = \nu$；Brenier 进一步证明存在唯一的**保测映射** $s \colon \Omega \to \Omega$（$s_\# \mu = \mu$）使得

$$S = (\nabla u) \circ s.$$

这是**有限维矩阵极分解** $A = P U$（正定对称矩阵 $P = \nabla(\frac{1}{2} x^T P x)$ 左乘正交矩阵 $U$，后者保高斯测度！）在无限维非线性空间上的壮丽推广；而对微小扰动 $S = \mathrm{id} + \varepsilon V$，它的一阶展开恰是流体力学[第 6 章](06-heat-stokes-navier-stokes-pde.md)中的 **Helmholtz–Hodge 分解** $V = \nabla\phi + w$（$\nabla\cdot w = 0$，因为保测映射的一阶生成元正是无散向量场！）。

**导出 Brenier Monge–Ampère 方程**：设 $\mu = f(x)\,dx$（支撑于 $\Omega_1$）、$\nu = g(y)\,dy$（支撑于 $\Omega_2$），满足质量守恒 $\int_{\Omega_1} f = \int_{\Omega_2} g = 1$。推前条件 $(\nabla u)_\# \mu = \nu$ 写成积分形式即：对一切有界连续函数 $\phi$，

$$\int_{\Omega_1} \phi(\nabla u(x))\,f(x)\,dx = \int_{\Omega_2} \phi(y)\,g(y)\,dy.$$

若 $u \in C^2(\Omega_1)$ 严格凸且 $\nabla u \colon \Omega_1 \to \Omega_2$ 是微分同胚，对右端作变量替换 $y = \nabla u(x)$（$dy = \det(D^2 u(x))\,dx$）：

$$\int_{\Omega_1} \phi(\nabla u(x))\,f(x)\,dx = \int_{\Omega_1} \phi(\nabla u(x))\,g(\nabla u(x))\,\det(D^2 u(x))\,dx.$$

由 $\phi$ 的任意性，立即得到**最优传输的 Monge–Ampère 方程（第二边值问题）**：

$$\det\bigl(D^2 u(x)\bigr) = \frac{f(x)}{g(\nabla u(x))} \quad (x \in \Omega_1), \qquad \nabla u(\Omega_1) = \Omega_2.$$

注意边界条件并非传统的 Dirichlet 给定函数值 $u\rvert_{\partial\Omega_1}$，而是给定**梯度像集** $\nabla u(\Omega_1) = \Omega_2$！

### 5.3 目标域凸性与 Caffarelli 最优传输正则性定理（1992）

既然 Brenier 映射满足 Monge–Ampère 方程，自然要问：当 $\Omega_1, \Omega_2$ 光滑且密度 $f, g$ 光滑严格正时，最优映射 $T = \nabla u$ 是否一定连续甚至光滑？

**惊人的反例（非凸目标域导致撕裂间断）**：Caffarelli（1992）指出，即便源域 $\Omega_1 = B_1(0)$ 是最完美的圆盘、密度 $f \equiv c_1$ 与 $g \equiv c_2$ 均为常数，**只要目标域 $\Omega_2$ 不凸，最优映射 $T = \nabla u$ 就可以不连续！** 想象一个对称的“哑铃形”目标域 $\Omega_2$：两个圆盘由一根极细（或极限下完全断开）的细颈相连。由对称性与代价最小化，源圆盘的左半边被送到左圆盘、右半边被送到右圆盘；当细颈宽度 $\varepsilon \to 0$ 时，任何靠近垂直中线 $\{x_1 = 0\}$ 左侧的点都必须跳向左圆盘，而右侧的点跳向右圆盘，最优映射在 $\{x_1 = 0\}$ 处被**硬生生撕开**！在完全断开（两个分离半盘）的极限下，凸势函数形如 $u(x_1, x_2) = \frac{1}{2}\lvert x\rvert^2 + d\lvert x_1\rvert$，连 $C^1$ 都不是——其在中线处的次微分包含连接两半盘的线段，这些斜率落在了 $\Omega_2$ **之外**的空洞里！这正是为什么“Brenier 弱解”与“Alexandrov 弱解”在目标域非凸时不再等价。

相反，一旦假设**目标域 $\Omega_2$ 凸**，Caffarelli（1992）的正则性理论便完整生效：

**定理 5.2（Caffarelli 最优传输正则性定理，1992）** 设 $\Omega_1, \Omega_2 \subset \mathbb{R}^n$ 是有界开集，密度 $f, g$ 在 $\Omega_1, \Omega_2$ 上满足 $0 \lt \lambda \le f, g \le \Lambda$（$\int_{\Omega_1} f = \int_{\Omega_2} g = 1$）。如果**目标域 $\Omega_2$ 是凸的**，那么 Brenier 势函数 $u$ 满足：

1. $u$ 是 $\Omega_1$ 上**严格凸的 Alexandrov 弱解**（即 $\mu_u = \frac{f}{g(\nabla u)}\,dx$），从而由定理 4.1 阶梯有 $u \in C^{1,\alpha}_{\mathrm{loc}}(\Omega_1)$；
2. 若 $f \in C^{0,\alpha}(\Omega_1)$ 且 $g \in C^{0,\alpha}(\Omega_2)$（$0 \lt \alpha \lt 1$），则 $u \in C^{2,\alpha}_{\mathrm{loc}}(\Omega_1)$（更一般地，$f, g \in C^{k,\alpha} \implies u \in C^{k+2,\alpha}_{\mathrm{loc}}$）；
3. 若 $\Omega_1, \Omega_2$ 都**光滑严格（一致）凸**，且 $f \in C^\infty(\overline{\Omega_1}), g \in C^\infty(\overline{\Omega_2})$ 严格正，则 $u \in C^\infty(\overline{\Omega_1})$，故最优传输映射 $T = \nabla u \colon \overline{\Omega_1} \to \overline{\Omega_2}$ 是全局光滑微分同胚！

（注意：定理 5.2 第 1、2 条的内部正则性**甚至不要求源域 $\Omega_1$ 凸**，只要求目标域 $\Omega_2$ 凸！直觉上，因为 $u$ 的像集 $\partial u(\Omega_1)$ 被 $\Omega_2$ 限制住，目标域凸性保证了 $u^*$ 的定义域凸，防止了撕裂线段的产生。）

### 5.4 Wasserstein 几何与 Otto 微积分：热方程作为熵梯度流

最后我们打开一扇通往现代几何分析与信息热力学的宏伟窗口。Benamou–Brenier（2000）发现，$2$-Wasserstein 距离具有一个纯粹的**流体力学测地线表达**：

$$W_2^2(\mu_0, \mu_1) = \inf_{(\rho_t, v_t)} \left\{\int_0^1 \int_{\mathbb{R}^n} \lvert v_t(x)\rvert^2\,\rho_t(x)\,dx\,dt : \partial_t \rho_t + \nabla\cdot(\rho_t v_t) = 0,\;\; \rho_0 = \mu_0,\;\; \rho_1 = \mu_1\right\}.$$

极小化曲线就是由 Brenier 映射线性插值生成的 **McCann 位移插值测地线**：$\rho_t = \bigl((1 - t)\,\mathrm{id} + t\,\nabla u\bigr)_\# \mu_0$（$t \in [0, 1]$）。

受此启发，**Felix Otto（2001）**在概率密度空间 $\mathcal{P}_2(\mathbb{R}^n)$ 上引入了一个形式黎曼度规：给定一点 $\rho$，切向量 $\dot{\rho} \in T_\rho \mathcal{P}_2$ 通过连续性方程 $\dot{\rho} = -\nabla\cdot(\rho \nabla\phi)$（势函数 $\phi$ 差常数唯一）参数化，其内积定义为动能配对

$$\langle \dot{\rho}_1, \dot{\rho}_2\rangle_\rho := \int_{\mathbb{R}^n} \nabla\phi_1(x)\cdot\nabla\phi_2(x)\,\rho(x)\,dx.$$

现在计算**Boltzmann–Shannon（负）熵泛函**（与[热统书第 20 章](../../thermal-physics/docs/20-information-thermodynamics.md)中差一符号的物理熵对应）

$$\mathcal{H}(\rho) := \int_{\mathbb{R}^n} \rho(x)\ln\rho(x)\,dx$$

在此黎曼流形 $(\mathcal{P}_2, W_2)$ 上的梯度！沿任意光滑切向路径 $\partial_t \rho_t = -\nabla\cdot(\rho_t \nabla\phi)$ 求导并分部积分：

$$\frac{d}{dt}\mathcal{H}(\rho_t) = \int_{\mathbb{R}^n} \bigl(\ln\rho_t + 1\bigr)\,\bigl(-\nabla\cdot(\rho_t \nabla\phi)\bigr)\,dx = \int_{\mathbb{R}^n} \nabla(\ln\rho_t)\cdot\nabla\phi\,\rho_t\,dx.$$

对照黎曼梯度定义 $\frac{d}{dt}\mathcal{H}(\rho_t) = \bigl\langle \operatorname{grad}_{W_2}\mathcal{H}(\rho_t), \dot{\rho}_t\bigr\rangle_{\rho_t} = \int \nabla\psi\cdot\nabla\phi\,\rho_t\,dx$，我们立刻读出梯度对应的势函数正是 $\psi = \ln\rho$！代回连续性方程得

$$\operatorname{grad}_{W_2}\mathcal{H}(\rho) = -\nabla\cdot\bigl(\rho\,\nabla\ln\rho\bigr) = -\nabla\cdot(\nabla\rho) = -\Delta\rho.$$

于是，**$\mathcal{H}$ 在 $2$-Wasserstein 空间上的最速下降梯度流** $\partial_t \rho = -\operatorname{grad}_{W_2}\mathcal{H}(\rho)$ 竟然正是经典的**热方程**（Jordan–Kinderlehrer–Otto，1998）：

$$\partial_t \rho = \Delta \rho!$$

（类似地，在自由能 $\mathcal{F}(\rho) = \int \rho\ln\rho\,dx + \int V\rho\,dx$ 下，$W_2$ 梯度流恰是 **Fokker–Planck 方程** $\partial_t \rho = \Delta\rho + \nabla\cdot(\rho\nabla V)$！而在多孔介质能量 $\frac{1}{m-1}\int \rho^m\,dx$ 下，梯度流恰是**多孔介质方程** $\partial_t \rho = \Delta(\rho^m)$。）

**首尾呼应的两个妙笔**：

**1. 熵的位移凸性（McCann 1997）**：沿 $W_2$ 测地线 $\rho_t = T_{t\#}\rho_0$（$T_t = (1-t)\mathrm{id} + t\nabla u$），由变量替换 $\rho_t(T_t(x))\det(DT_t(x)) = \rho_0(x)$，有

$$\mathcal{H}(\rho_t) = \mathcal{H}(\rho_0) - \int_{\mathbb{R}^n} \ln\det\!\bigl((1-t)I + t\,D^2 u(x)\bigr)\,\rho_0(x)\,dx.$$

由第 2.2 节命题 2.2，**$M \mapsto \ln\det M$ 是正定锥上的凹函数**，因此带负号的 $\mathcal{H}(\rho_t)$ 自动是时间 $t$ 的**凸函数**！（Lott–Sturm–Villani 正是利用这一位移凸性，把“Ricci 曲率下界 $\mathrm{Ric} \ge K$”推广到了非光滑度量测度空间！）

**2. 与第 9 章 Ricci 流的镜像对比**：在[第 9 章](09-ricci-flow-hamilton-perelman.md)中，Perelman 证明 Ricci 流 $\partial_t g_{ij} = -2R_{ij}$ 是 $\mathcal{F}$-泛函在黎曼度规空间上的梯度流；在这里，JKO 与 Otto 证明热方程 $\partial_t \rho = \Delta\rho$ 是 Boltzmann–Shannon 熵在 $2$-Wasserstein 测度空间上的梯度流。两条看似迥异的现代 PDE 大河——**几何流与最优传输**——在“熵梯度流”的制高点上完美汇合！

---

## 小结

- **椭圆性与凹性**：$\det(D^2 u)$ 的线性化是 $\operatorname{cof}(D^2 u)^{ij}\partial_{ij}$，$\ln\det(D^2 u)$ 的线性化是 $(D^2 u)^{ij}\partial_{ij}$；严格椭圆性等价于局部严格凸（$D^2 u \gt 0$，偶维差整体符号允许严格凹）。$M \mapsto \ln\det M$ 与 $M \mapsto (\det M)^{1/n}$ 在 $\mathcal{S}_+^n$ 上都是凹函数。
- **三大几何起源**：给定高斯曲率方程 $\det(D^2 u) = K(x)(1+\lvert\nabla u\rvert^2)^{(n+2)/2}$；Minkowski 问题 $\det(\nabla_{S^{n-1}}^2 h + h\,g_{S^{n-1}}) = K^{-1}$；最优传输 Brenier 方程 $\det(D^2 u) = f(x)/g(\nabla u(x))$。
- **Alexandrov 理论与 ABP**：通过法映射测度 $\mu_u(E) = \lvert\partial u(E)\rvert$ 将 $\det(D^2 u)$ 推广至一般凸函数（容许圆锥 $\mu_{\lvert x\rvert} = \omega_n \delta_0$）；严格成立无光滑性假设的比较原理；由圆锥支撑得几何 ABP 不等式 $\lvert u(x_0)\rvert \le \frac{d_{\max}(x_0)}{\omega_n^{1/n}}\mu_u(\Omega)^{1/n} \le \frac{\operatorname{diam}\Omega}{\omega_n^{1/n}}\mu_u(\Omega)^{1/n}$，再借下凸包络与矩阵 AM–GM 不等式直接推出线性一致椭圆方程的 $L^n$ ABP 极大值原理。
- **正则性分水岭**：方程具 $\mathrm{SL}(n)$ 仿射不变性，内蕴尺度由截面 $S_h(x_0)$ 与 John 椭球归一化掌控。$n \ge 3$ 维 Pogorelov 反例 $u(x', x_n) = \lvert x'\rvert^{2-2/n}(1+x_n^2)$ 揭示失去严格凸性（含直线段）会毁掉内部 $C^2$ 正则性；Caffarelli 证明严格凸即保证 $C^{1,\alpha}_{\mathrm{loc}}$、$f \in C^0 \implies W^{2,p}_{\mathrm{loc}}$、$f \in C^{0,\alpha} \implies C^{2,\alpha}_{\mathrm{loc}}$，且配合 Evans–Krylov 定理实现 $C^{1,1} \to C^{2,\alpha}$ 自动跃升。
- **最优传输与 Otto 微积分**：二次代价 Kantorovich 对偶经 Legendre 变换化为共轭凸函数极小化；Brenier 定理确立 $\mu \ll dx$ 时唯一最优映射为 $T = \nabla u$；Caffarelli 证明目标域凸性是排除撕裂间断并获得 $C^{2,\alpha}_{\mathrm{loc}}$（及全局 $C^\infty$）正则性的关键；Otto 微积分把热方程认作 $(\mathcal{P}_2, W_2)$ 上熵的梯度流，且 $\ln\det$ 的凹性直接给出熵的位移凸性。

下一步阅读：[第 11 章 复 Monge–Ampère 方程、连续性方法与丘成桐 Calabi 猜想证明](11-complex-monge-ampere-yau-calabi-conjecture.md)，看实 Monge–Ampère 方程的凹性、极大值原理与 Evans–Krylov 估计如何在紧 Kähler 流形上升华为证明 Calabi 猜想与构建 Calabi–Yau 流形的恢弘乐章。

---

## 自检问题

**1.** 设 $M \in \mathcal{S}_+^n$，$H \in \mathcal{S}^n \setminus \{0\}$。完整计算一元函数 $g(t) = \ln\det(M + tH)$ 的一阶和二阶导数，由此证明 $\ln\det$ 在 $\mathcal{S}_+^n$ 上的严格凹性，并说明为何在正实右端 $f \gt 0$ 下实 Monge–Ampère 方程 $\det(D^2 u) = f$ 的严格椭圆性（正定主系数）等价于 $D^2 u \gt 0$。若 $n = 3$ 且 $u(x_1, x_2, x_3) = \frac{1}{2}(x_1^2 - x_2^2 - x_3^2)$，检查 $\det(D^2 u)$ 与方程类型。

<details markdown="1">
<summary>点击显示答案</summary>

对足够小的 $t$，记 $A(t) := M + tH \in \mathcal{S}_+^n$。将 $A(t + s) = A(t)\bigl(I + s A(t)^{-1} H\bigr)$ 取行列式并展开：

$$\det A(t + s) = \det A(t)\,\Bigl(1 + s\operatorname{tr}\!\bigl(A(t)^{-1} H\bigr) + O(s^2)\Bigr).$$

取对数并利用 $\ln(1 + \varepsilon) = \varepsilon + O(\varepsilon^2)$，得一阶导数：

$$g'(t) = \lim_{s \to 0} \frac{\ln\det A(t+s) - \ln\det A(t)}{s} = \operatorname{tr}\!\bigl(A(t)^{-1} H\bigr).$$

对恒等式 $A(t)^{-1} A(t) = I$ 求导得 $\bigl(A(t)^{-1}\bigr)' A(t) + A(t)^{-1} H = 0$，即 $\bigl(A(t)^{-1}\bigr)' = -A(t)^{-1} H A(t)^{-1}$。代入 $g'(t)$ 的导数：

$$g''(t) = -\operatorname{tr}\!\bigl(A(t)^{-1} H A(t)^{-1} H\bigr).$$

因 $A(t) \in \mathcal{S}_+^n$，它有唯一对称正定平方根 $A^{1/2}$。记 $B := A^{-1/2} H A^{-1/2} \in \mathcal{S}^n$，由迹的循环不变性：

$$g''(t) = -\operatorname{tr}\!\bigl(A^{-1/2} H A^{-1} H A^{-1/2}\bigr) = -\operatorname{tr}(B^2) = -\sum_{i,j=1}^n B_{ij}^2.$$

因 $H \neq 0$ 且 $A^{-1/2}$ 可逆，必有 $B \neq 0$，故 $g''(t) \lt 0$。对于任意 $M_0, M_1 \in \mathcal{S}_+^n$（$M_0 \neq M_1$），令 $H = M_1 - M_0$，则 $t \mapsto \ln\det((1-t)M_0 + t M_1)$ 在 $[0, 1]$ 上二阶导数恒严格负，即 $\ln\det$ 在 $\mathcal{S}_+^n$ 上严格凹。

关于严格椭圆性：在 $u$ 处，$\det(D^2 u)$ 的线性化系数矩阵为 $a^{ij} = \operatorname{cof}(D^2 u)^{ij}$。若 $D^2 u$ 特征值为 $\lambda_1, \dots, \lambda_n$，则 $a^{ij}$ 与 $D^2 u$ 同特征向量基，特征值为 $\mu_k = \prod_{j\neq k} \lambda_j = \frac{\det(D^2 u)}{\lambda_k} = \frac{f}{\lambda_k}$（因 $f \gt 0$，故各 $\lambda_k \neq 0$）。于是

$$(a^{ij}) \gt 0 \iff \mu_k \gt 0\;\forall k \iff \frac{f}{\lambda_k} \gt 0\;\forall k \iff \lambda_k \gt 0\;\forall k \iff D^2 u \gt 0.$$

（若改用 $(a^{ij}) \lt 0$，则要求全部 $\lambda_k \lt 0$，这要求 $f = \prod \lambda_k$ 符号为 $(-1)^n$，在 $f \gt 0$ 下仅偶维可能发生，等价于 $-u$ 严格凸。）

对于 $n = 3$ 的 $u = \frac{1}{2}(x_1^2 - x_2^2 - x_3^2)$：$D^2 u = \mathrm{diag}(1, -1, -1)$，故 $\det(D^2 u) = 1\cdot(-1)\cdot(-1) = +1 \gt 0$，但代数余子式矩阵为 $\operatorname{cof}(D^2 u) = (\det D^2 u)(D^2 u)^{-1} = \mathrm{diag}(1, -1, -1)$，特征值为 $(+1, -1, -1)$，线性化算子是波动算子 $\partial_{11} - \partial_{22} - \partial_{33}$——为**双曲型**而非椭圆型！

</details>

**2.** 在单位球 $\Omega = B_1(0) \subset \mathbb{R}^n$ 上考虑圆锥函数 $u(x) = c(\lvert x\rvert - 1)$（$c \gt 0$），满足 $u\rvert_{\partial B_1} = 0$。显式计算 $u$ 的次微分 $\partial u(x)$ 与 Monge–Ampère 测度 $\mu_u$，并检验定理 3.4 的两种形式（含 $d_{\max}(0)$ 的精确形式与含 $\operatorname{diam}(B_1)$ 的经典形式）在圆锥上给出的不等式。

<details markdown="1">
<summary>点击显示答案</summary>

首先验证 $u$ 是凸函数：$\lvert x\rvert$ 满足三角不等式，故对任意 $\lambda \in [0, 1]$ 有 $\lvert \lambda x + (1-\lambda)y\rvert \le \lambda\lvert x\rvert + (1-\lambda)\lvert y\rvert$，乘以 $c \gt 0$ 再减 $c$ 仍凸。

**1. 次微分计算**：

在原点 $x = 0$ 处：$p \in \partial u(0) \iff c(\lvert x\rvert - 1) \ge -c + p\cdot x\;\forall x \in B_1(0) \iff p\cdot x \le c\lvert x\rvert\;\forall x \in B_1(0)$。由 Cauchy–Schwarz，若 $\lvert p\rvert \le c$，则 $p\cdot x \le \lvert p\rvert\lvert x\rvert \le c\lvert x\rvert$ 恒成立；反之若 $\lvert p\rvert \gt c$，取 $x = \frac{1}{2}\frac{p}{\lvert p\rvert} \in B_1(0)$ 得 $p\cdot x = \frac{1}{2}\lvert p\rvert \gt \frac{1}{2} c = c\lvert x\rvert$，矛盾。故

$$\partial u(0) = \overline{B_c(0)}.$$

在 $x \in B_1(0) \setminus \{0\}$ 处：$u$ 光滑，故次微分退化为单点梯度：

$$\partial u(x) = \{\nabla u(x)\} = \left\{c\,\frac{x}{\lvert x\rvert}\right\} \subset \partial B_c(0).$$

**2. Monge–Ampère 测度计算**：对任意 Borel 集 $E \subseteq B_1(0)$：
- 若 $0 \notin E$，则 $\partial u(E) \subseteq \partial B_c(0)$。球面 $\partial B_c(0)$ 的 $n$ 维 Lebesgue 测度为零，故 $\mu_u(E) = 0$。
- 若 $0 \in E$，则 $\overline{B_c(0)} = \partial u(0) \subseteq \partial u(E) \subseteq \overline{B_c(0)}$，故 $\partial u(E) = \overline{B_c(0)}$，其测度为 $\lvert \overline{B_c(0)}\rvert = \omega_n c^n$。

合起来即得 $\mu_u = \omega_n c^n\,\delta_0$，特别地 $\mu_u(B_1) = \omega_n c^n$。

**3. ABP 检验**：在 $x_0 = 0$ 处有 $\sup_{B_1}(-u) = -u(0) = c$，而 $\bigl(\mu_u(B_1)\bigr)^{1/n} = \omega_n^{1/n} c$。

对精确形式：$d_{\max}(0) = \sup_{y \in \partial B_1}\lvert y - 0\rvert = 1$，故右端为

$$\frac{d_{\max}(0)}{\omega_n^{1/n}}\bigl(\mu_u(B_1)\bigr)^{1/n} = \frac{1}{\omega_n^{1/n}}\cdot \omega_n^{1/n} c = c = \lvert u(0)\rvert,$$

**精确取到等号！**

对经典的直径形式：$\operatorname{diam}(B_1) = 2$，右端为 $\frac{2}{\omega_n^{1/n}}\cdot \omega_n^{1/n} c = 2c \gt c$，不等式严格成立（差一个因子 $2$，原因是中心点到边界的距离为半径 $R = 1$ 而非直径 $2R = 2$）。

</details>

**3.** 在 $n = 3$ 维中考察 Pogorelov 函数 $u(x_1, x_2, x_3) = (x_1^2 + x_2^2)^{2/3}(1 + x_3^2)$。显式写出 $(r, 0, x_3)$（$r \gt 0$）处的 $3 \times 3$ Hessian 矩阵并计算 $\det(D^2 u)$；验证在圆柱 $\Omega = \{x_1^2 + x_2^2 \lt 1, \lvert x_3\rvert \lt 1/4\}$ 内 $u$ 是凸的且 $\det(D^2 u)$ 光滑有严格正上下界，却在原点处不属于 $C^2$（仅属 $C^{1, 1/3}$）。

<details markdown="1">
<summary>点击显示答案</summary>

记 $r = (x_1^2 + x_2^2)^{1/2}$，$g(x_3) = 1 + x_3^2$，则 $u = r^{4/3} g(x_3)$，其中 $\alpha = 4/3$。先算一阶偏导（$r \gt 0$）：

$$u_1 = \frac{4}{3} r^{-2/3} x_1 g, \qquad u_2 = \frac{4}{3} r^{-2/3} x_2 g, \qquad u_3 = r^{4/3}(2x_3).$$

再求二阶偏导并代入 $x_1 = r, x_2 = 0$：

- $u_{11} = \bigl(\frac{4}{3} r^{-2/3} - \frac{8}{9} r^{-8/3} x_1^2\bigr) g\big\rvert_{(r,0)} = \frac{4}{9} r^{-2/3} g$；
- $u_{22} = \bigl(\frac{4}{3} r^{-2/3} - \frac{8}{9} r^{-8/3} x_2^2\bigr) g\big\rvert_{(r,0)} = \frac{4}{3} r^{-2/3} g$；
- $u_{12} = -\frac{8}{9} r^{-8/3} x_1 x_2 g\big\rvert_{(r,0)} = 0$；
- $u_{13} = \frac{4}{3} r^{-2/3} x_1 (2x_3)\big\rvert_{(r,0)} = \frac{8}{3} r^{1/3} x_3$；
- $u_{23} = \frac{4}{3} r^{-2/3} x_2 (2x_3)\big\rvert_{(r,0)} = 0$；
- $u_{33} = 2 r^{4/3}$.

故完整 Hessian 矩阵为

$$D^2 u(r, 0, x_3) = \begin{pmatrix} \frac{4}{9} r^{-2/3}(1 + x_3^2) & 0 & \frac{8}{3} r^{1/3} x_3 \\ 0 & \frac{4}{3} r^{-2/3}(1 + x_3^2) & 0 \\ \frac{8}{3} r^{1/3} x_3 & 0 & 2 r^{4/3} \end{pmatrix}.$$

按第二行展开计算行列式：

$$\det(D^2 u) = \frac{4}{3} r^{-2/3}(1 + x_3^2)\left[\frac{8}{9} r^{2/3}(1 + x_3^2) - \frac{64}{9} r^{2/3} x_3^2\right] = \frac{32}{27}\,(1 + x_3^2)\,(1 - 7x_3^2).$$

（这与正文通式 $2(4/3)^2(1+x_3^2)\bigl(\frac{1}{3} - \frac{7}{3}x_3^2\bigr) = \frac{32}{27}(1+x_3^2)(1-7x_3^2)$ 完全一致！）由 $(x_1, x_2)$-旋转不变性，此公式对一切 $r \gt 0$ 成立。

**凸性与正有界性**：在 $\Omega = \{r \lt 1, \lvert x_3\rvert \lt 1/4\}$ 内，有 $x_3^2 \lt \frac{1}{16} \lt \frac{1}{7}$，故：

- $1 - 7x_3^2 \in \bigl(\frac{9}{16}, 1\bigr]$，$1 + x_3^2 \in \bigl[1, \frac{17}{16}\bigr)$，因此右端函数 $f(x) = \frac{32}{27}(1+x_3^2)(1-7x_3^2)$ 是仅依赖 $x_3$ 的光滑多项式，严格夹逼于

$$\frac{2}{3} = \frac{32}{27}\cdot 1 \cdot \frac{9}{16} \lt f(x) \le \frac{32}{27}\cdot \frac{17}{16} = \frac{34}{27};$$

- 三个顺序主子式（按 $(2, 1, 3)$ 排列）分别为 $u_{22} \gt 0$、$u_{22} u_{11} \gt 0$、$\det(D^2 u) \gt 0$，故在 $r \gt 0$ 处 $D^2 u \gt 0$；
- 沿奇异轴 $r = 0$，因 $\lvert\nabla_{x'} u\rvert = \frac{4}{3} r^{1/3}(1+x_3^2) \to 0$ 且 $\lvert u_3\rvert = 2r^{4/3}\lvert x_3\rvert \to 0$，故 $u \in C^1(\overline{\Omega})$ 且 $\partial u(0, 0, x_3) = \{0\}$。由连续一阶导数与轴外严格凸性可证 $u$ 在整个 $\Omega$ 上凸，且 $\mu_u(\{r = 0\}) = \lvert\{0\}\rvert = 0$，所以 $u$ 是 $\det(D^2 u) = f(x)$ 的 Alexandrov 弱解。

**正则性验证**：在原点附近固定 $x_3 = 0$，$u_1(x_1, 0, 0) = \frac{4}{3} \lvert x_1\rvert^{-2/3} x_1 = \frac{4}{3}\operatorname{sgn}(x_1)\lvert x_1\rvert^{1/3}$，它是精确的 $C^{1/3}$ Hölder 函数而非 Lipschitz 函数（差商 $\frac{u_1(x_1,0,0) - u_1(0,0,0)}{x_1} = \frac{4}{3}\lvert x_1\rvert^{-2/3} \to +\infty$），因此 $u \in C^{1,1/3}(\overline{\Omega})$ 而在原点处**不是 $C^2$**（甚至不是 $C^{1,1}$）。

</details>

**4.** 设 $f \in C([a, b])$、$g \in C([c, d])$ 为严格正连续概率密度（$\int_a^b f = \int_c^d g = 1$），累计分布函数定义为 $F(x) = \int_a^x f(s)\,ds$、$G(y) = \int_c^y g(t)\,dt$。证明一维二次代价最优传输映射就是单调重排 $T(x) = G^{-1}(F(x))$，并验证凸势 $u(x) := \int_a^x T(s)\,ds$ 精确满足一维 Monge–Ampère 方程 $u''(x) = f(x)/g(u'(x))$。

<details markdown="1">
<summary>点击显示答案</summary>

因 $f \gt 0$、$g \gt 0$ 连续，$F \colon [a, b] \to [0, 1]$ 与 $G \colon [c, d] \to [0, 1]$ 都是严格递增的 $C^1$ 微分同胚，故 $T(x) := G^{-1}(F(x)) \colon [a, b] \to [c, d]$ 是严格递增的 $C^1$ 微分同胚，满足 $T(a) = c, T(b) = d$。

**1. 验证推前条件 $T_\# \mu = \nu$**：对任意区间 $[c, y_0] \subseteq [c, d]$，由于 $T$ 严格递增，

$$T^{-1}([c, y_0]) = \bigl[a, T^{-1}(y_0)\bigr] = \bigl[a, F^{-1}(G(y_0))\bigr].$$

于是

$$\mu\bigl(T^{-1}([c, y_0])\bigr) = F\bigl(F^{-1}(G(y_0))\bigr) = G(y_0) = \nu([c, y_0]).$$

由 Borel $\sigma$-代数的生成性（单调类/$\pi$-$\lambda$ 定理），$T_\# \mu = \nu$。

**2. 验证凸势与 Brenier 最优性**：定义 $u(x) := \int_a^x T(s)\,ds$。由微积分基本定理，$u \in C^2([a, b])$ 且 $u'(x) = T(x)$。因 $T$ 严格递增，$u''(x) = T'(x) \gt 0$，所以 $u$ 是**严格凸函数**，且其梯度（导数）恰为 $T = u'$ 满足 $(u')_\# \mu = \nu$。由 Brenier 定理（定理 5.1）的唯一性（任何将 $\mu$ 推前到 $\nu$ 的凸函数梯度就是唯一最优映射！），$T(x) = G^{-1}(F(x))$ 必为二次代价 Monge 问题的唯一最优传输映射。

**3. 直接验证一维 Monge–Ampère 方程**：由定义 $G(T(x)) = F(x)$，两边关于 $x$ 求导（链式法则）：

$$G'(T(x))\,T'(x) = F'(x) \implies g(T(x))\,T'(x) = f(x).$$

因 $g \gt 0$ 且 $T = u', T' = u''$，除过去立得

$$u''(x) = \frac{f(x)}{g(u'(x))} \qquad (x \in [a, b]),$$

并带第二边值条件 $u'([a, b]) = [c, d]$。

</details>

**5.** 在二次代价 $c(x, y) = \frac{1}{2}\lvert x - y\rvert^2$ 下，令 $u(x) := \frac{1}{2}\lvert x\rvert^2 - \varphi(x)$ 与 $v(y) := \frac{1}{2}\lvert y\rvert^2 - \psi(y)$。证明：(a) $\varphi(x) + \psi(y) \le \frac{1}{2}\lvert x - y\rvert^2 \iff u(x) + v(y) \ge x\cdot y$；(b) 把 $v$ 替换为 Legendre–Fenchel 共轭 $u^*(y) := \sup_x(x\cdot y - u(x))$ 会不减反增地优化 Kantorovich 对偶泛函；(c) 若 $\pi \in \Pi(\mu, \nu)$ 与共轭对 $(u, u^*)$ 达到强对偶等式，则对 $\pi$-几乎所有 $(x, y)$ 必有 $y \in \partial u(x)$。

<details markdown="1">
<summary>点击显示答案</summary>

**(a)** 展开右端平方：

$$\frac{1}{2}\lvert x - y\rvert^2 = \frac{1}{2}\lvert x\rvert^2 + \frac{1}{2}\lvert y\rvert^2 - x\cdot y.$$

于是

$$\varphi(x) + \psi(y) \le \frac{1}{2}\lvert x - y\rvert^2 \iff \left(\frac{1}{2}\lvert x\rvert^2 - \varphi(x)\right) + \left(\frac{1}{2}\lvert y\rvert^2 - \psi(y)\right) \ge x\cdot y \iff u(x) + v(y) \ge x\cdot y.$$

**(b)** Kantorovich 对偶泛函可重写为

$$\int \varphi\,d\mu + \int \psi\,d\nu = \frac{1}{2}\int \lvert x\rvert^2\,d\mu + \frac{1}{2}\int \lvert y\rvert^2\,d\nu - \left(\int u\,d\mu + \int v\,d\nu\right).$$

（前两项为常数 $\frac{1}{2}(M_2(\mu) + M_2(\nu))$。）对于任意满足 $u(x) + v(y) \ge x\cdot y$（对一切 $x, y$）的 $(u, v)$，移项得 $v(y) \ge x\cdot y - u(x)$ 对一切 $x$ 成立。对 $x$ 取上确界即得

$$v(y) \ge \sup_{x \in \mathbb{R}^n}\bigl(x\cdot y - u(x)\bigr) = u^*(y) \qquad \forall y.$$

同时，按 $u^*$ 的定义仍有 $u(x) + u^*(y) \ge x\cdot y$（即 $\tilde{\psi}(y) := \frac{1}{2}\lvert y\rvert^2 - u^*(y)$ 与 $\varphi$ 构成容许对偶对！）。由于 $u^*(y) \le v(y)$ 处处成立，有 $\int u^*\,d\nu \le \int v\,d\nu$，从而

$$\int \varphi\,d\mu + \int \tilde{\psi}\,d\nu \ge \int \varphi\,d\mu + \int \psi\,d\nu,$$

即替换为 $u^*$ 只会使对偶泛函增大（或不变），同时保持容许性！

**(c)** 假设 $\pi \in \Pi(\mu, \nu)$ 与共轭凸函数对 $(u, u^*)$（对应的 $\varphi = \frac{1}{2}\lvert x\rvert^2 - u, \psi = \frac{1}{2}\lvert y\rvert^2 - u^*$）达到强对偶：

$$\iint \frac{1}{2}\lvert x - y\rvert^2\,d\pi(x, y) = \int \left(\frac{1}{2}\lvert x\rvert^2 - u(x)\right) d\mu(x) + \int \left(\frac{1}{2}\lvert y\rvert^2 - u^*(y)\right) d\nu(y).$$

利用 $\pi$ 的边缘分布性质把右端并入同一个 $\pi$ 积分并移项，消去 $\frac{1}{2}\lvert x\rvert^2 + \frac{1}{2}\lvert y\rvert^2$，得

$$\iint \bigl(u(x) + u^*(y) - x\cdot y\bigr)\,d\pi(x, y) = 0.$$

由 Fenchel–Young 不等式，被积函数处处满足 $u(x) + u^*(y) - x\cdot y \ge 0$。非负函数的积分为零意味着它 $\pi$-几乎处处为零，即对 $\pi$-几乎所有 $(x, y)$ 都有

$$u(x) + u^*(y) = x\cdot y.$$

固定这样的 $(x, y)$。对任意 $z \in \mathbb{R}^n$，由 $u^*$ 定义有 $u^*(y) \ge z\cdot y - u(z)$，即 $u(z) \ge z\cdot y - u^*(y)$。代入 $u^*(y) = x\cdot y - u(x)$：

$$u(z) \ge z\cdot y - \bigl(x\cdot y - u(x)\bigr) = u(x) + y\cdot(z - x) \qquad \forall z \in \mathbb{R}^n.$$

这恰好是 $y \in \partial u(x)$ 的定义！故 $\pi$-几乎所有 $(x, y)$ 满足 $y \in \partial u(x)$。

</details>

---

## 参考

- A. Figalli, *The Monge–Ampère Equation and Its Applications*, European Mathematical Society (2017)：第 1–4 章（Alexandrov 理论、ABP 极大值原理、仿射不变性与 John 椭球、Pogorelov 反例、Caffarelli 局部化与 $C^{1,\alpha}/W^{2,p}/C^{2,\alpha}$ 正则性及最优传输应用）。
- C. E. Gutiérrez, *The Monge–Ampère Equation* (2nd ed.), Birkhäuser (2016)：第 1 章（法映射测度、弱连续性、比较原理与 ABP 证明）、第 3 章（截面几何与 Pogorelov 例子）、第 5–6 章（Caffarelli 严格凸与正则性）。
- C. Villani, *Topics in Optimal Transportation*, Graduate Studies in Mathematics Vol. 58, AMS (2003)：第 1–2 章（Monge–Kantorovich 对偶、Brenier 极分解定理）、第 4 章（Caffarelli 最优传输正则性）、第 5 & 8 章（位移凸性、Benamou–Brenier 公式与 Otto 微积分）。
- D. Gilbarg & N. S. Trudinger, *Elliptic Partial Differential Equations of Second Order* (rev. 2nd ed.), Springer (2001)：第 9 章 §9.1（线性椭圆方程的 ABP 极大值原理完整推导）与第 17 章 §17.4–17.6（完全非线性凹椭圆方程与 Evans–Krylov 定理）。
