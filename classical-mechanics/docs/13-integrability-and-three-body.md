# 可积性与三体问题：从 Liouville 环面到 Poincaré 的教训

> 路线图位置：第 3 部分（深入与现代）· 第 13 章
> 前置知识：[第 2 章（中心力场与 Kepler 问题）](02-central-force-kepler.md)、[第 9 章（Poisson 括号）](09-hamilton-equations-poisson-brackets.md)、[第 10 章（正则变换与辛结构）](10-canonical-transformations-symplectic.md)、[第 11 章（Hamilton–Jacobi 方程与作用量–角变量）](11-hamilton-jacobi.md)；基础几何直觉（流形、紧致性、环面）。
> 学习目标：理解"求积法可解"与对合第一积分的精确含义；掌握 Liouville–Arnold 可积性定理的完整陈述、几何图像与作用量–角变量构造；会用超可积性解释 Kepler 问题与各向同性谐振子的轨道闭合；完成三体问题的自由度与守恒量计数；掌握平面圆型限制性三体问题（CR3BP）的有效势、Jacobi 积分、五个 Lagrange 点及 $L_4, L_5$ 的 Routh 稳定判据；理解 Bruns–Poincaré 不可积定理与同宿缠结的核心思想。

---

**单位约定**：本篇沿用通常单位；第 6 节讨论平面圆型限制性三体问题时采用天体力学标准的无量纲单位（$G = 1$、总质量 $m_1 + m_2 = 1$、主次星间距 $a = 1$）。作用量变量按 Arnold 惯例取 $I_k = \frac{1}{2\pi}\oint_{\gamma_k} p\,\mathrm{d}q$，与第 11 章的 $J_k = \oint p\,\mathrm{d}q$ 相差 $2\pi$ 因子（即 $I_k = J_k/(2\pi)$），以便角变量周期为 $2\pi$、角频率为 $\omega_k = \partial H/\partial I_k$。

## 1. 一句话总结

**经典力学并不是"写得出方程就原则上都能解析求解"的钟表宇宙。Liouville–Arnold 定理划清了规则世界的边界——$n$ 自由度哈密顿系统只要拥有 $n$ 个独立且两两对合的守恒量，紧致相轨就被整齐地组织在 $n$ 维不变环面上，化为匀速直线绕行；而仅仅从二体走向三体，守恒量便不再够用，Poincaré 用小分母与同宿缠结证明：不可积不是算力不足，而是相空间几何中固有的拓扑复杂性，混沌的种子正埋藏于此。**

## 2. 什么叫"可积"：求积法与对合第一积分

### 2.1 求积法（Integration by quadratures）

物理学家常说一个力学问题"能解出来"，其严格数学含义是**求积法可解**：运动方程的通解可以通过有限次代数运算（包括隐函数求逆）与定积分（quadrature）显式写出。

最简单的原型是一维自治保守系统 $H(q, p) = \frac{p^2}{2m} + V(q) = E$。由于能量 $E$ 是第一积分，可直接反解动量 $p = \pm\sqrt{2m\left(E - V(q)\right)}$，于是时间与位置的关系退化为一次定积分：

$$t - t_0 = \pm\int_{q_0}^{q} \frac{\mathrm{d}q'}{\sqrt{\frac{2}{m}\left(E - V(q')\right)}}.$$

只要能把高维问题拆解成若干这样的一维积分，系统就完全可解。

### 2.2 第一积分与对合条件

对 $n$ 自由度自治哈密顿系统，相空间是 $2n$ 维辛流形 $(M^{2n}, \omega)$，其中 $\omega = \mathrm{d}p_i \wedge \mathrm{d}q^i$。相空间上的光滑函数 $F(q, p)$ 称为**第一积分**（守恒量），当且仅当它与哈密顿量 $H$ 的 Poisson 括号为零：

$$\dot F = \{F, H\} = 0.$$

在一般 $2n$ 维常微分方程组里，需要 $2n - 1$ 个独立第一积分才能用水平面的交线定出 1 维轨线；但在哈密顿系统中，辛结构让每个对称性"干两份活"（既固定一个共轭动量，又消去与之配对的循环坐标），因此只需要 **$n$ 个**彼此相容的第一积分就足够了。

称 $n$ 个第一积分 $F_1, \dots, F_n$ 在某开区域上**独立且两两对合**（in involution），若满足：

1. **函数独立**：微分 $\mathrm{d}F_1, \dots, \mathrm{d}F_n$ 处处线性无关（即雅可比矩阵 $\partial(F_1,\dots,F_n)/\partial(q,p)$ 满秩 $n$）；
2. **两两对合**：

$$\boxed{\;\{F_i, F_j\} = 0 \qquad (i, j = 1, \dots, n).\;}$$

通常取 $F_1 = H$（自治系统自身能量总是第一个积分）。记 $X_{F_i}$ 为 $F_i$ 生成的哈密顿矢量场（满足 $\iota_{X_{F_i}}\omega = -\mathrm{d}F_i$，即对任意函数 $h$ 有 $X_{F_i}(h) = \{h, F_i\}$）。对合条件具有三层等价的几何意义：

- **切触性**：$X_{F_i}(F_j) = \{F_j, F_i\} = 0$，说明所有 $X_{F_i}$ 都与共同水平集 $M_{\mathbf c} = \{z \in M^{2n} : F_k(z) = c_k,\; k = 1, \dots, n\}$ 相切；
- **流对易**：利用 Jacobi 恒等式可得 $[X_{F_i}, X_{F_j}] = -X_{\{F_i, F_j\}} = 0$（推导见自检 1），故各对称流彼此对易；
- **Lagrange 子流形**：在 $n$ 维光滑子流形 $M_{\mathbf c}$ 上，$X_{F_1}, \dots, X_{F_n}$ 处处张成切空间，而 $\omega(X_{F_i}, X_{F_j}) = \{F_i, F_j\} = 0$，表明 $\omega\rvert_{M_{\mathbf c}} = 0$——$M_{\mathbf c}$ 正是 $2n$ 维辛流形中的 **$n$ 维 Lagrange 子流形**。

**为何必须要求"对合"？** 以三维中心力场（$n = 3$）为例：能量 $H$ 与角动量三个分量 $\ell_x, \ell_y, \ell_z$ 都是第一积分，共有 4 个守恒量，但 $\{\ell_x, \ell_y\} = \ell_z \neq 0$，不能把 $(\ell_x, \ell_y, \ell_z)$ 直接打包为对合集。真正构成 3 个独立对合积分的组合是 $(H, \ell^2, \ell_z)$，满足

$$\{H, \ell^2\} = \{H, \ell_z\} = \{\ell^2, \ell_z\} = 0.$$

因此所有中心力问题都可积；而 $(H, \ell^2, \ell_z)$ 正是量子力学中"完备对易观测量集（CSCO）"的经典原型。

## 3. Liouville–Arnold 可积性定理

### 3.1 定理完整陈述

设 $(M^{2n}, \omega)$ 为 $2n$ 维辛流形，哈密顿系统 $(M^{2n}, \omega, H)$ 拥有 $n$ 个光滑第一积分 $F_1 = H, F_2, \dots, F_n$，满足 $\{F_i, F_j\} = 0$。固定常数向量 $\mathbf c = (c_1, \dots, c_n)$，考虑共同水平集

$$M_{\mathbf c} = \{z \in M^{2n} : F_i(z) = c_i,\; i = 1, \dots, n\}.$$

假设 $M_{\mathbf c}$ 非空，其上 $\mathrm{d}F_1, \dots, \mathrm{d}F_n$ 处处线性无关，且 **$M_{\mathbf c}$ 紧致而连通**。则有：

1. **环面拓扑**：$M_{\mathbf c}$ 微分同胚于 $n$ 维环面 $\mathbb{T}^n = \underbrace{S^1 \times \cdots \times S^1}_{n}$；
2. **叶状剖分与作用量–角变量**：在 $M_{\mathbf c}$ 的某个不变邻域 $U \cong D^n \times \mathbb{T}^n$ 上，存在正则变换 $(q, p) \mapsto (\boldsymbol\theta, \mathbf I)$，其中角变量 $\boldsymbol\theta = (\theta_1, \dots, \theta_n) \in (\mathbb{R}/2\pi\mathbb{Z})^n = \mathbb{T}^n$，作用量变量 $\mathbf I = (I_1, \dots, I_n) \in D^n \subset \mathbb{R}^n$ 仅是 $\mathbf F$ 的函数，使得辛形式保持标准形式 $\omega = \sum_{k=1}^n \mathrm{d}I_k \wedge \mathrm{d}\theta_k$，且哈密顿量只依赖作用量 $H = H(\mathbf I)$；
3. **匀速直线运动**：在 $(\boldsymbol\theta, \mathbf I)$ 坐标下，哈密顿方程化为

$$\boxed{\;\dot I_k = -\frac{\partial H}{\partial \theta_k} = 0, \qquad \dot\theta_k = \frac{\partial H}{\partial I_k} \equiv \omega_k(\mathbf I) \;\Longrightarrow\; \theta_k(t) = \theta_k(0) + \omega_k(\mathbf I)\,t \pmod{2\pi}.\;}$$

4. **求积可解**：上述正则变换及系统的通解均可通过求积法构造。

若去掉"紧致"假设而仅要求各矢量场 $X_{F_i}$ 在 $M_{\mathbf c}$ 上完备，则拓扑结论放宽为柱面 $M_{\mathbf c} \cong \mathbb{T}^k \times \mathbb{R}^{n-k}$（$0 \le k \le n$，对应有 $n - k$ 个非束缚方向）。

### 3.2 几何证明的核心脉络

为什么紧致连通水平集**一定**是环面 $\mathbb{T}^n$，而不可能是球面 $S^2$ 或高亏格曲面？Arnold 的几何证明极为透明：

1. **阿贝尔群作用**：$M_{\mathbf c}$ 紧致，故其上切矢量场 $X_{F_1}, \dots, X_{F_n}$ 全部完备（流 $g_i^{t_i}$ 对任意实数 $t_i$ 存在）。因为它们两两对易，复合流定义了一个光滑的交换群作用 $\Phi : \mathbb{R}^n \times M_{\mathbf c} \to M_{\mathbf c}$，

$$\Phi(\mathbf t, z) = g_1^{t_1} \circ g_2^{t_2} \circ \cdots \circ g_n^{t_n}(z).$$

2. **商去周期格**：由于 $X_{F_1}, \dots, X_{F_n}$ 处处线性无关，$\Phi(\cdot, z_0)$ 是局部微分同胚，故轨道既开又闭；由连通性知 $\mathbb{R}^n$ 传递地作用在 $M_{\mathbf c}$ 上。固定一点 $z_0 \in M_{\mathbf c}$，其稳定子群（周期群）$\Gamma = \{\mathbf t \in \mathbb{R}^n : \Phi(\mathbf t, z_0) = z_0\}$ 是 $\mathbb{R}^n$ 的离散加法子群。任何 $\mathbb{R}^n$ 的离散子群都由 $k$ 个线性无关向量 $\mathbf e_1, \dots, \mathbf e_k$ 整系数张成（即 $\Gamma \cong \mathbb{Z}^k$），因此 $M_{\mathbf c} \cong \mathbb{R}^n/\Gamma \cong \mathbb{T}^k \times \mathbb{R}^{n-k}$。紧致性迫使 $k = n$，于是 **$M_{\mathbf c} \cong \mathbb{R}^n/\mathbb{Z}^n = \mathbb{T}^n$**。（对比二维球面 $S^2$：毛球定理禁止 $S^2$ 上存在哪怕一个无零点连续矢量场，更不可能存在两个处处无关的对易矢量场。）

3. **作用量–角变量的显式构造**：在环面 $M_{\mathbf c} \cong \mathbb{T}^n$ 上选取 $n$ 条构成基本同调基的不可缩闭合回路 $\gamma_1(\mathbf c), \dots, \gamma_n(\mathbf c)$，定义**作用量变量**

$$\boxed{\;I_k(\mathbf c) \equiv \frac{1}{2\pi}\oint_{\gamma_k(\mathbf c)} \sum_{i=1}^n p_i\,\mathrm{d}q^i = \frac{1}{2\pi}\oint_{\gamma_k(\mathbf c)} \theta.\;}$$

由于 $M_{\mathbf c}$ 是 Lagrange 子流形，$\mathrm{d}\theta\rvert_{M_{\mathbf c}} = \omega\rvert_{M_{\mathbf c}} = 0$。由 Stokes 定理，若 $\gamma_k'$ 与 $\gamma_k$ 在 $M_{\mathbf c}$ 内同调（围成曲面片 $\Sigma \subset M_{\mathbf c}$），则

$$\oint_{\gamma_k} \theta - \oint_{\gamma_k'} \theta = \iint_\Sigma \omega = 0.$$

因此 $I_k$ 仅依赖环面的同调类与常数 $\mathbf c$，不依赖回路的具体取法。进一步可证 $\det(\partial I_k/\partial c_j) \neq 0$，从而可以把 $\mathbf c$ 反解为 $\mathbf I$ 的函数，特别地 $H = H(\mathbf I)$。再构造局部多值生成函数

$$S(q, \mathbf I) = \int_{q_0}^{q} p(q', \mathbf I)\,\mathrm{d}q',$$

沿回路 $\gamma_j$ 绕行一周时，$S$ 增加 $\Delta_{\gamma_j} S = \oint_{\gamma_j} p\,\mathrm{d}q = 2\pi I_j$。由此定义角变量 $\theta_k \equiv \partial S / \partial I_k$，绕 $\gamma_j$ 一周时其增量恰好为

$$\Delta_{\gamma_j}\theta_k = \frac{\partial}{\partial I_k}\left(\Delta_{\gamma_j} S\right) = 2\pi \delta_{jk}.$$

于是 $\boldsymbol\theta$ 是环面 $\mathbb{T}^n$ 上周期恰为 $2\pi$ 的正则角坐标，$S$ 作为第二型生成函数保证了变换 $(q,p) \mapsto (\boldsymbol\theta, \mathbf I)$ 严格正则。

### 3.3 环面上的共振与稠密轨线

虽然每个可积系统的相轨都是环面上的"直线" $\theta_k(t) = \theta_k(0) + \omega_k(\mathbf I)t$，但轨线在环面上的长期行为取决于频率向量 $\boldsymbol\omega = (\omega_1, \dots, \omega_n)$ 是否存在整系数**共振关系** $\mathbf k \cdot \boldsymbol\omega = 0$（$\mathbf k \in \mathbb{Z}^n \setminus \{\mathbf 0\}$）：

- **非共振环面**：不存在任何非零整数向量 $\mathbf k$ 使 $\mathbf k \cdot \boldsymbol\omega = 0$（例如 $n = 2$ 时 $\omega_1/\omega_2$ 为无理数）。此时轨线永不闭合，却在 $\mathbb{T}^n$ 上**处处稠密**，且对任意连续函数满足时间平均等于环面上的空间平均（环面上的局部各态历经，但仅限于单个 $n$ 维环面，不能遍历整个 $2n-1$ 维等能面）。
- **共振环面**：存在 $r$ 个线性无关的共振条件，轨线被锁在更低维的 $(n - r)$ 维子环面上。极端情形是 $r = n - 1$（所有频率两两通约），此时全部轨线都是闭合周期轨道。

## 4. 超可积性与频率简并：Kepler 问题与各向同性谐振子

如果一个 $n$ 自由度可积系统除了 $n$ 个对合第一积分外，还拥有额外的独立第一积分（自然不可能与全部 $n$ 个积分都对合），就称其为**超可积**（superintegrable）。相空间中最多允许 $2n - 1$ 个函数独立的第一积分——此时称**最大超可积**，它们的共同水平集退化为 1 维闭合曲线，对应 $n$ 个频率完全简并。

### 4.1 三维 Kepler 问题

对吸引库仑/万有引力势 $H = \frac{\mathbf p^2}{2m} - \frac{k}{r}$（$k = GMm \gt 0$，$n = 3$），除 3 个对合积分 $(H, \ell^2, \ell_z)$ 外，还有 $\ell_x, \ell_y$ 以及第 2 章引入的 Runge–Lenz 矢量 $\mathbf A = \mathbf p \times \boldsymbol\ell - mk\,\hat{\mathbf r}$。这 7 个守恒量 $(H, \boldsymbol\ell, \mathbf A)$ 之间仅满足 2 个代数关系：

$$\boldsymbol\ell \cdot \mathbf A = 0, \qquad \mathbf A^2 = m^2 k^2 + 2m \ell^2 H,$$

因此共有 $7 - 2 = 5 = 2n - 1$ 个独立第一积分——Kepler 问题是**最大超可积系统**。

在球坐标 $(r, \vartheta, \varphi)$ 中对 Hamilton–Jacobi 方程分离变量，可显式算出束缚态（$E \lt 0$）的三个作用量变量（完整积分推导见自检 2）：

$$I_\varphi = \lvert\ell_z\rvert, \qquad I_\vartheta = \ell - \lvert\ell_z\rvert, \qquad I_r = -\ell + k\sqrt{\frac{m}{-2E}}.$$

将三者相加，角动量 $\ell$ 与 $\lvert\ell_z\rvert$ 奇迹般地全部抵消，哈密顿量**只依赖三个作用量的和**：

$$\boxed{\;H(I_r, I_\vartheta, I_\varphi) = -\frac{mk^2}{2\left(I_r + I_\vartheta + I_\varphi\right)^2}.\;}$$

由此立得三个基本频率完全相等：

$$\omega_r = \omega_\vartheta = \omega_\varphi = \frac{\partial H}{\partial I_k} = \frac{mk^2}{\left(I_r + I_\vartheta + I_\varphi\right)^3}.$$

径向振荡与角向绕行严格同频，故近日点不进动、所有束缚轨道闭合。在旧量子论与量子力学中，把 $I_r + I_\vartheta + I_\varphi$ 量子化为主量子数 $n\hbar$，立刻解释了氢原子能级 $E_n \propto -1/n^2$ 对角动量量子数 $l, m$ 的"偶然简并"（实为 $\mathrm{SO}(4)$ 隐藏对称性，见[量子力学书 06s 篇](../../quantum-mechanics/docs/06s-hydrogen-matrix-mechanics.md)）。

### 4.2 三维各向同性谐振子

对 $H = \sum_{a=1}^{3} \left(\frac{p_a^2}{2m} + \frac{1}{2}m\omega_0^2 x_a^2\right)$，三个直角方向各自构成独立的一维谐振子。由第 11 章已知 $I_a = J_a/(2\pi) = E_a/\omega_0$，故

$$H(I_1, I_2, I_3) = \omega_0\left(I_1 + I_2 + I_3\right).$$

三个频率恒等于 $\omega_0$，同样完全简并。除角动量 $\boldsymbol\ell$ 外，对称张量（Fradkin 张量）$T_{ab} = \frac{p_a p_b}{2m} + \frac{1}{2}m\omega_0^2 x_a x_b$ 也守恒，生成隐藏的 $\mathrm{SU}(3)$ 对称性，独立积分恰为 $5 = 2n - 1$ 个，所有轨道皆为闭合椭圆。

对比一般中心势 $V(r)$：虽然平面性总能保证 $H = H(I_r, I_\vartheta + I_\varphi)$（从而 $\omega_\vartheta = \omega_\varphi$），但一般 $\omega_r / \omega_\vartheta$ 不是有理数，轨道在环形区域内不断进动、稠密填充。Bertrand 定理指出，$-k/r$ 与 $\frac{1}{2}m\omega_0^2 r^2$ 是仅有的两种使一切有界轨道闭合的中心势——超可积性是极度稀有的特例。

## 5. 三体问题的困难：自由度与守恒量账本

考虑三个质点在三维空间中仅在万有引力作用下的运动：

$$H = \sum_{a=1}^{3} \frac{\mathbf p_a^2}{2m_a} - \sum_{1 \le a \lt b \le 3} \frac{G m_a m_b}{\lvert\mathbf r_a - \mathbf r_b\rvert}.$$

位形空间维数 $n = 3 \times 3 = 9$，相空间维数为 $2n = 18$。由 Galileo 时空对称性（[第 6 章 Noether 定理](06-noether-theorem.md)）给出的经典第一积分共有 **10 个**：

- 总能量 $H$（1 个，时间平移不变性）；
- 总动量 $\mathbf P = \sum_a \mathbf p_a$（3 个，空间平移不变性）；
- 总角动量 $\mathbf L = \sum_a \mathbf r_a \times \mathbf p_a$（3 个，空间转动不变性）；
- 质心匀速运动积分 $\mathbf K = \mathbf P t - M\mathbf R_{\mathrm{cm}}$（3 个，Galileo 助推不变性，显含时间）。

将二体问题、一般三体问题、平面三体问题与下一节的限制性三体问题并列算账：

| 系统 | 原始自由度 $n$（相空间维数） | 剥离质心后相对自由度 $n_{\mathrm{rel}}$ | 相对运动剩余独立对合积分 | 离 Liouville 可积的缺口 |
|---|---|---|---|---|
| 三维二体问题 | $6$（$12$ 维） | $3$（$6$ 维） | $3$ 个（$H_{\mathrm{rel}}, L^2, L_z$） | $0$（完全可积） |
| 三维三体问题 | $9$（$18$ 维） | $6$（$12$ 维） | $3$ 个（$H_{\mathrm{rel}}, L^2, L_z$） | 缺 $3$ 个对合积分 |
| 平面三体问题 | $6$（$12$ 维） | $4$（$8$ 维） | $2$ 个（$H_{\mathrm{rel}}, L_z$） | 缺 $2$ 个对合积分 |
| 平面圆型限制性三体（CR3BP） | $2$（$4$ 维，旋转系） | $2$（$4$ 维） | $1$ 个（Jacobi 积分 $C_J$） | 仅缺 $1$ 个积分 |

对三维三体问题，即使利用 Jacobi "消节点"方法（即 $\mathrm{SO}(3)$ 辛约化：固定角动量矢量 $\mathbf L \neq \mathbf 0$ 消去 3 维，再商去绕 $\mathbf L$ 轴的转动对称性消去 1 维——按第 12 章约束语言，$(L_x, L_y, L_z)$ 含一对第二类约束与一个第一类约束，共降 $2 + 2 = 4$ 维），12 维相对相空间也仅能约化到 $8$ 维（有效自由度 $n_{\mathrm{red}} = 4$），其上只剩 $H$ 一个第一积分，距离可积仍差 $4 - 1 = 3$ 个对合积分。

19 世纪的数学家曾满怀希望：也许只是还没找到那几个藏得更深的守恒量（就像 Kepler 问题的 Runge–Lenz 矢量一样）？为了把问题压到最尖锐的边界——**只差一个积分**——我们来看平面圆型限制性三体问题。

## 6. 平面圆型限制性三体问题（CR3BP）

### 6.1 模型设定与旋转系有效势

设两个大质量天体（主星 $m_1$、次星 $m_2$，$m_1 \ge m_2$）绕共同质心做匀速圆周运动，而第三体（如小行星或探测器，$m_3 \ll m_2$）在同一轨道平面内运动，其对两主体的引力反馈可忽略。选取无量纲单位使 $m_1 + m_2 = 1$、两星间距 $a = 1$、引力常数 $G = 1$，则由 Kepler 第三定律知公转角速度 $\Omega = \sqrt{G(m_1 + m_2)/a^3} = 1$。引入无量纲**质量参数**

$$\mu \equiv \frac{m_2}{m_1 + m_2} \in \left(0, \frac{1}{2}\right],$$

则 $m_1 = 1 - \mu$，$m_2 = \mu$。转入以角速度 $\Omega = 1$ 随两星同步旋转的坐标系（synodic 坐标系）$(x, y)$，原点取在质心，主星与次星分别固定在

$$P_1 = (-\mu, 0), \qquad P_2 = (1 - \mu, 0).$$

测试粒子在惯性系中的速度分量为 $\mathbf v_{\mathrm{in}} = (\dot x - y,\; \dot y + x)$，故单位质量的拉氏量为

$$L(x, y, \dot x, \dot y) = \frac{1}{2}\left[(\dot x - y)^2 + (\dot y + x)^2\right] + \frac{1 - \mu}{r_1} + \frac{\mu}{r_2},$$

其中 $r_1 = \sqrt{(x + \mu)^2 + y^2}$，$r_2 = \sqrt{(x - 1 + \mu)^2 + y^2}$。展开并归并后得

$$L = \frac{1}{2}\left(\dot x^2 + \dot y^2\right) + \left(x\dot y - y\dot x\right) - U_{\mathrm{eff}}(x, y),$$

其中旋转系**有效势**（离心势与引力势之和）定义为

$$\boxed{\;U_{\mathrm{eff}}(x, y) \equiv -\frac{1}{2}\left(x^2 + y^2\right) - \frac{1 - \mu}{r_1} - \frac{\mu}{r_2}.\;}$$

相应的 Euler–Lagrange 方程显式呈现出 Coriolis 力项（$-2\dot y$ 与 $+2\dot x$）：

$$\ddot x - 2\dot y = -\frac{\partial U_{\mathrm{eff}}}{\partial x}, \qquad \ddot y + 2\dot x = -\frac{\partial U_{\mathrm{eff}}}{\partial y}.$$

### 6.2 Jacobi 积分与零速度曲线

由于同步旋转系中的拉氏量 $L$ 不显含时间 $t$，对应的哈密顿量 $H_{\mathrm{rot}}$ 守恒。正则动量为 $p_x = \dot x - y$，$p_y = \dot y + x$，由此得

$$H_{\mathrm{rot}} = p_x \dot x + p_y \dot y - L = \frac{1}{2}\left(\dot x^2 + \dot y^2\right) + U_{\mathrm{eff}}(x, y) = E_{\mathrm{in}} - \Omega L_z$$

（在旋转系里，惯性系能量 $E_{\mathrm{in}}$ 与角动量 $L_z$ 各自都不守恒，但它们的线性组合 $E_{\mathrm{in}} - \Omega L_z$ 守恒，验证见自检 3）。天体力学惯常定义 **Jacobi 常数** $C_J \equiv -2 H_{\mathrm{rot}}$：

$$\boxed{\;C_J = -2 U_{\mathrm{eff}}(x, y) - \left(\dot x^2 + \dot y^2\right) = x^2 + y^2 + \frac{2(1 - \mu)}{r_1} + \frac{2\mu}{r_2} - v^2 = \text{const}.\;}$$

因为 $v^2 = -2 U_{\mathrm{eff}}(x, y) - C_J \ge 0$，测试粒子被限制在允许区域（Hill 区域）$-2 U_{\mathrm{eff}}(x, y) \ge C_J$ 内，边界 $-2 U_{\mathrm{eff}}(x, y) = C_J$ 称为**零速度曲线**。当 $C_J$ 很大时，允许区域分裂为紧邻主星、紧邻次星的两个孤立势阱及外围无穷远区域，粒子无法在两星间转移；随 $C_J$ 降低，势阱依次在 Lagrange 点处打通"隘口"，允许小天体在两星间捕获或逃逸。

### 6.3 五个 Lagrange 点 $L_1\text{--}L_5$

旋转系中的平衡点满足 $\dot x = \dot y = 0$ 与 $\nabla U_{\mathrm{eff}} = \mathbf 0$：

$$\frac{\partial U_{\mathrm{eff}}}{\partial x} = -x + \frac{(1 - \mu)(x + \mu)}{r_1^3} + \frac{\mu(x - 1 + \mu)}{r_2^3} = 0,$$

$$\frac{\partial U_{\mathrm{eff}}}{\partial y} = y\left(-1 + \frac{1 - \mu}{r_1^3} + \frac{\mu}{r_2^3}\right) = 0.$$

由第二个方程分两支求解：

1. **共线平动点 $L_1, L_2, L_3$（$y = 0$）**：在 $x$ 轴被 $P_1, P_2$ 切分出的三个区间 $(-\infty, -\mu)$、$(-\mu, 1 - \mu)$、$(1 - \mu, +\infty)$ 上，均有 $\partial_x^2 U_{\mathrm{eff}}(x, 0) = -1 - \frac{2(1-\mu)}{\lvert x+\mu\rvert^3} - \frac{2\mu}{\lvert x-1+\mu\rvert^3} \lt 0$，函数严格上凸且在区间两端趋于 $-\infty$，故每个区间各存在唯一驻点：
   - $L_1$ 位于 $P_1$ 与 $P_2$ 之间（日地 $L_1$ 适合太阳观测，如 SOHO）；
   - $L_2$ 位于次星 $P_2$ 外侧（日地 $L_2$ 是韦伯望远镜 JWST 的工作站）；
   - $L_3$ 位于主星 $P_1$ 外侧（太阳背面）。

   在三点处均可验证 $\partial_y^2 U_{\mathrm{eff}} = -1 + \frac{1-\mu}{r_1^3} + \frac{\mu}{r_2^3} \gt 0$，故 $L_1, L_2, L_3$ 都是有效势的**鞍点**，即使考虑 Coriolis 力也必然线性不稳定（空间望远镜需定期轨道维持）。

2. **三角平动点 $L_4, L_5$（$y \neq 0$）**：此时 $\frac{1 - \mu}{r_1^3} + \frac{\mu}{r_2^3} = 1$。利用恒等式 $x = (1 - \mu)(x + \mu) + \mu(x - 1 + \mu)$，第一个方程改写为

$$(1 - \mu)(x + \mu)\left(\frac{1}{r_1^3} - 1\right) + \mu(x - 1 + \mu)\left(\frac{1}{r_2^3} - 1\right) = 0.$$

把 $(1 - \mu)\left(\frac{1}{r_1^3} - 1\right) = -\mu\left(\frac{1}{r_2^3} - 1\right)$ 代入，得

$$\mu\left(\frac{1}{r_2^3} - 1\right)\left[(x - 1 + \mu) - (x + \mu)\right] = -\mu\left(\frac{1}{r_2^3} - 1\right) = 0.$$

由此立得 $r_2 = 1$，进而 $r_1 = 1$。故 $L_4, L_5$ 与主次星构成两个边长为 $1$ 的**正三角形**：

$$L_{4, 5} = \left(\frac{1}{2} - \mu,\; \pm\frac{\sqrt{3}}{2}\right).$$

### 6.4 $L_4, L_5$ 的稳定性与 Routh 判据

对 $L_4$ 附近的小扰动 $x = x_0 + \xi$、$y = y_0 + \eta$，在 $(x_0, y_0) = (\frac{1}{2} - \mu, \frac{\sqrt{3}}{2})$ 处计算有效势的二阶偏导（完整计算见自检 4）：

$$U_{xx} = -\frac{3}{4}, \qquad U_{yy} = -\frac{9}{4}, \qquad U_{xy} = -\frac{3\sqrt{3}}{4}(1 - 2\mu).$$

注意 $U_{xx} \lt 0$ 且 Hessian 行列式 $U_{xx} U_{yy} - U_{xy}^2 = \frac{27}{4}\mu(1 - \mu) \gt 0$——**$L_4, L_5$ 实际上是有效势 $U_{\mathrm{eff}}$ 的局部极大值**！如果没有 Coriolis 力，放在势能山顶上的质点必然滚落而不稳定。

将线性化运动方程

$$\ddot\xi - 2\dot\eta = -U_{xx}\xi - U_{xy}\eta, \qquad \ddot\eta + 2\dot\xi = -U_{xy}\xi - U_{yy}\eta$$

代入试探解 $(\xi, \eta) \propto e^{\lambda t}$，消去系数行列式得特征方程：

$$\lambda^4 + \left(4 + U_{xx} + U_{yy}\right)\lambda^2 + \left(U_{xx} U_{yy} - U_{xy}^2\right) = 0.$$

代入 $U_{xx} + U_{yy} = -3$ 与 Hessian 行列式，方程惊人地化简为

$$\boxed{\;\lambda^4 + \lambda^2 + \frac{27}{4}\mu(1 - \mu) = 0.\;}$$

解出

$$\lambda^2 = \frac{-1 \pm \sqrt{1 - 27\mu(1 - \mu)}}{2}.$$

因为哈密顿系统的特征值成 $(\lambda, -\lambda)$ 配对出现，只要任意一个根具有非零实部，就必定存在 $\operatorname{Re}\lambda \gt 0$ 的指数发散模。因此，线性稳定的充要条件是两个 $\lambda^2$ 均为互异负实数（从而四个 $\lambda$ 均为互异纯虚数，对应两种简正振荡频率），即判别式严格为正：

$$1 - 27\mu(1 - \mu) \gt 0 \;\Longleftrightarrow\; \boxed{\;\mu \lt \mu_c \equiv \frac{1}{2}\left(1 - \sqrt{\frac{23}{27}}\right) \approx 0.03852.\;}$$

这就是著名的 **Routh 稳定判据**：当次星质量不超过总质量的约 $3.85\%$ 时，Coriolis 力像直立陀螺的陀螺效应一样，把势能山顶稳定成小幅振荡中心。太阳–木星系统（$\mu \approx 9.5 \times 10^{-4} \ll \mu_c$）与地月系统（$\mu \approx 0.01215 \lt \mu_c$）均满足此判据——木星轨道前后 $60^\circ$ 处的特洛伊小行星群（Trojan asteroids）正是自然界对 Routh 判据的活体验证。

## 7. Poincaré 的三体教训：从不可积定理到同宿缠结

CR3BP 只有 $n = 2$ 个自由度，已经有了 Jacobi 积分 $C_J$，距离 Liouville 可积只差**一个**独立第一积分。这个积分到底存不存在？

### 7.1 Bruns–Poincaré 不可积定理与小分母

1887 年瑞典国王 Oscar II 悬赏征求太阳系稳定性与 $N$ 体问题的收敛级数解。在此前后，两条里程碑定理彻底打破了"三体问题总有隐藏守恒量"的幻想：

- **Bruns 定理（1887）**：一般三体问题除 10 个经典守恒量外，不存在任何新的**代数**第一积分（相空间变量的代数函数）。
- **Poincaré 不可积定理（1890）**：对近可积哈密顿系统（例如把 CR3BP 写成主星 Kepler 问题加次星微扰）

$$H(\mathbf I, \boldsymbol\theta; \mu) = H_0(\mathbf I) + \mu H_1(\mathbf I, \boldsymbol\theta) + O(\mu^2),$$

若未扰系统非退化（$\det\left(\partial^2 H_0 / \partial I_i \partial I_j\right) \neq 0$）且微扰的傅里叶系数一般非零，则系统除了 $H$ 自身的函数外，**不存在关于 $(\mathbf I, \boldsymbol\theta, \mu)$ 单值解析的独立第一积分**。

Poincaré 证明的灵魂是**小分母（small divisors）障碍**。假设存在解析第一积分 $F(\mathbf I, \boldsymbol\theta; \mu) = F_0(\mathbf I) + \mu F_1(\mathbf I, \boldsymbol\theta) + \cdots$ 满足 $\{F, H\} = 0$。展开到 $O(\mu)$ 阶：

$$\{F_1, H_0\} + \{F_0, H_1\} = 0 \;\Longleftrightarrow\; \boldsymbol\omega(\mathbf I)\cdot\frac{\partial F_1}{\partial\boldsymbol\theta} - \frac{\partial F_0}{\partial\mathbf I}\cdot\frac{\partial H_1}{\partial\boldsymbol\theta} = 0,$$

其中 $\boldsymbol\omega(\mathbf I) = \partial H_0/\partial\mathbf I$。把 $H_1$ 与 $F_1$ 展开成角变量傅里叶级数 $H_1 = \sum_{\mathbf k \in \mathbb{Z}^n} h_{\mathbf k}(\mathbf I)\,e^{\mathrm{i}\mathbf k\cdot\boldsymbol\theta}$、$F_1 = \sum_{\mathbf k} f_{\mathbf k}(\mathbf I)\,e^{\mathrm{i}\mathbf k\cdot\boldsymbol\theta}$，逐模比较即得（详细推导见自检 5）：

$$\boxed{\;f_{\mathbf k}(\mathbf I) = \frac{\mathbf k \cdot \nabla_{\mathbf I} F_0(\mathbf I)}{\mathbf k \cdot \boldsymbol\omega(\mathbf I)}\,h_{\mathbf k}(\mathbf I) \qquad (\mathbf k \neq \mathbf 0).\;}$$

危机立刻爆发：因为 $H_0$ 非退化，频率比 $\omega_i(\mathbf I)/\omega_j(\mathbf I)$ 随 $\mathbf I$ 连续变化，使得**共振面** $\mathbf k \cdot \boldsymbol\omega(\mathbf I) = 0$ 在作用量空间中处处稠密。在每一个共振面上，分母为零；只要 $h_{\mathbf k}(\mathbf I) \neq 0$，解析性就迫使分子 $\mathbf k \cdot \nabla_{\mathbf I} F_0(\mathbf I)$ 也必须为零。对无穷多个稠密共振方向 $\mathbf k$ 同时成立，迫使梯度 $\nabla_{\mathbf I} F_0$ 与 $\boldsymbol\omega = \nabla_{\mathbf I} H_0$ 处处平行——即 $F_0$ 只能是 $H_0$ 的函数，什么新积分也没得到！

### 7.2 同宿缠结（Homoclinic tangle）：混沌的诞生

解析方法撞墙之后，Poincaré 转而发明了相空间**定性几何理论**与**庞加莱截面**（Poincaré section）：在固定能量面（如 CR3BP 的 3 维等 $C_J$ 面）内取一张 2 维横截面 $\Sigma$，追踪轨线每次同向穿过 $\Sigma$ 的交点序列 $z_{m+1} = P(z_m)$。由刘维尔定理，庞加莱映射 $P$ 保面积。

考察一个双曲（鞍点型）周期轨道在截面 $\Sigma$ 上的不动点 $x_*$：

- **稳定流形** $W^s(x_*)$：在 $m \to +\infty$ 时趋于 $x_*$ 的所有点；
- **不稳定流形** $W^u(x_*)$：在 $m \to -\infty$ 时趋于 $x_*$ 的所有点。

在可积系统（$\mu = 0$）中，$W^s$ 与 $W^u$ 光滑重合，形成一条干净的**分界线**（separatrix，同宿轨道）。Poincaré 起初一度以为微扰后分界线仍光滑相连，但在修订获奖论文时惊觉：**一旦加入一般不可积微扰（$\mu \neq 0$），$W^s$ 与 $W^u$ 将不再重合，而是以非零夹角横截相交**。

这个看似微小的几何改变引发了链式雪崩：

1. 若 $p \in W^s \cap W^u$ 是一个横截交点（同宿点），因 $W^s$ 与 $W^u$ 都在映射 $P$ 及其逆映射 $P^{-1}$ 下不变，整条轨道 $\{P^m(p) : m \in \mathbb{Z}\}$ 全部是交点——**一个交点立刻衍生出无穷多个同宿点**；
2. 当 $m \to +\infty$ 时，$P^m(p)$ 沿 $W^s$ 越来越密集地挤向鞍点 $x_*$；
3. 因为 $P$ 严格保面积，$W^u$ 与 $W^s$ 之间围出的每个"花瓣"在映射下必须保持相同面积。底边越挤越窄，花瓣就只能越拉越长、剧烈摆动，进而再次折返切穿 $W^s$，产生新的次级交点，如此无限嵌套，编织成无穷致密的网格——**同宿缠结（homoclinic tangle）**。

同宿缠结彻底排除了全局解析第一积分的存在（如果存在解析积分，截面上的轨线必须落在该积分的光滑一维等值线上，绝不可能自身无穷折叠缠绕），并催生了轨道对初值的指数敏感依赖——**确定性混沌**。

Poincaré 留给后世一个更深的悬念：既然微扰在稠密的共振处撕裂了可积环面并织出同宿缠结，那现实中的太阳系为什么没有在几百万年内土崩瓦解？二十世纪中叶，Kolmogorov、Arnold 与 Moser 给出了惊人答案——绝大多数"足够远离共振"的不变环面在小微扰下依然幸存。这将把我们带入下一章：[第 14 章：混沌与 KAM](14-chaos-and-kam.md)。

## 小结

| 力学系统 | 可积性类型 | 相空间几何图像 | 标志性定理 / 现象 |
|---|---|---|---|
| Kepler 问题 / 各向同性谐振子 | 最大超可积（$2n - 1$ 个积分） | 环面退化为 $1$ 维闭合轨道，频率完全简并 | Bertrand 定理、$\mathrm{SO}(4)$ / $\mathrm{SU}(3)$ 隐藏对称性 |
| 一般中心力场 / 可分离系统 | Liouville 可积（$n$ 个对合积分） | 相空间被 $n$ 维不变环面 $\mathbb{T}^n$ 叶状剖分，匀速绕行 | Liouville–Arnold 定理、作用量–角变量 |
| 三体问题 / CR3BP | 不可积（对合积分不足） | 共振环面破裂、同宿缠结与规则区共存 | Routh 判据（$\mu \lt 0.0385$）、Bruns–Poincaré 定理 |

- **通向下游的接口**：
  - [第 14 章（混沌与 KAM）](14-chaos-and-kam.md)：直接承接本章的小分母问题与同宿缠结，建立 KAM 定理、Poincaré–Birkhoff 定理与混沌度量；
  - [热统书](../../thermal-physics/README.md)：可积系统被永远锁在 $n$ 维环面上，不满足等能面各态历经；正是不可积与混沌才为微正则系综的等概率假设提供动力学土壤；
  - [广义相对论书](../../general-relativity/README.md)与[量子力学书](../../quantum-mechanics/README.md)：Kerr 黑洞中的测地线因额外的 Carter 常数恰好 Liouville 可积；而经典对合积分对应量子完备对易观测量集，经典不可积性则在量子世界留下 Wigner–Dyson 能级排斥的指纹（量子混沌）。

## 自检问题

**1.** 证明任意两个相空间光滑函数 $f, g$ 对应的哈密顿矢量场满足 $[X_f, X_g] = -X_{\{f, g\}}$；并由此验证三维中心力场中 $(H, \ell^2, \ell_z)$ 两两对合，而 $(\ell_x, \ell_y)$ 不对合。

<details markdown="1"><summary>点击显示答案</summary>

按第 10 章约定，$\omega = \mathrm{d}p_i \wedge \mathrm{d}q^i$，$\iota_{X_f}\omega = -\mathrm{d}f$，对任意光滑函数 $h$ 有

$$X_f(h) = \frac{\partial f}{\partial p_i}\frac{\partial h}{\partial q^i} - \frac{\partial f}{\partial q^i}\frac{\partial h}{\partial p_i} = \{h, f\}.$$

计算李括号 $[X_f, X_g]$ 作用在任意函数 $h$ 上：

$$[X_f, X_g]\,(h) = X_f\left(X_g(h)\right) - X_g\left(X_f(h)\right) = \{\{h, g\}, f\} - \{\{h, f\}, g\}.$$

由 Poisson 括号的反对称性与 Jacobi 恒等式：

$$\{\{h, g\}, f\} + \{\{g, f\}, h\} + \{\{f, h\}, g\} = 0.$$

注意到 $\{f, h\} = -\{h, f\}$ 与 $\{g, f\} = -\{f, g\}$，移项即得

$$\{\{h, g\}, f\} - \{\{h, f\}, g\} = -\{\{g, f\}, h\} = \{\{f, g\}, h\} = -\{h, \{f, g\}\} = -X_{\{f, g\}}(h).$$

因 $h$ 任意，故 $[X_f, X_g] = -X_{\{f, g\}}$。特别地，$\{f, g\} = 0 \implies [X_f, X_g] = 0$，两者的哈密顿流对易。

再看三维中心力场 $H = \frac{\mathbf p^2}{2m} + V(r)$ 与角动量 $\ell_i = \varepsilon_{ijk} x_j p_k$：

1. 直接用基本括号 $\{x_a, p_b\} = \delta_{ab}$ 计算角动量代数：

$$\{\ell_x, \ell_y\} = \{y p_z - z p_y,\; z p_x - x p_z\} = y p_x \{p_z, z\} + x p_y \{z, p_z\} = x p_y - y p_x = \ell_z \neq 0,$$

一般有 $\{\ell_i, \ell_j\} = \varepsilon_{ijk}\ell_k$，故 $\ell_x$ 与 $\ell_y$ 不对合。

2. 计算 $\{\ell^2, \ell_z\}$（利用 Leibniz 律）：

$$\{\ell^2, \ell_z\} = \{\ell_x^2 + \ell_y^2 + \ell_z^2, \ell_z\} = 2\ell_x\{\ell_x, \ell_z\} + 2\ell_y\{\ell_y, \ell_z\} + 0 = 2\ell_x(-\ell_y) + 2\ell_y(\ell_x) = 0.$$

3. 计算 $\{H, \ell_i\}$：转动生成元 $\ell_i$ 保持标量 $r = \sqrt{\mathbf x^2}$ 与 $\mathbf p^2$ 不变（如 $\{x_a x_a, \ell_i\} = 2\varepsilon_{ijk} x_j x_k = 0$，同理 $\{\mathbf p^2, \ell_i\} = 0$），故 $\{H, \ell_i\} = 0$，从而 $\{H, \ell_z\} = 0$ 且 $\{H, \ell^2\} = 2\ell_i\{H, \ell_i\} = 0$。

因此 $(H, \ell^2, \ell_z)$ 构成 3 个独立的对合第一积分，保证所有三维中心力场 Liouville 可积。$\square$

</details>

**2.** 在球坐标 $(r, \vartheta, \varphi)$ 中对束缚态 Kepler 问题（$H = \frac{p^2}{2m} - \frac{k}{r} = E \lt 0$）分离变量，完整计算三个作用量变量 $I_\varphi, I_\vartheta, I_r$，证明 $H = -\frac{mk^2}{2(I_r + I_\vartheta + I_\varphi)^2}$ 并由此推出 Kepler 第三定律。

<details markdown="1"><summary>点击显示答案</summary>

球坐标下哈密顿量为

$$H = \frac{1}{2m}\left(p_r^2 + \frac{p_\vartheta^2}{r^2} + \frac{p_\varphi^2}{r^2\sin^2\vartheta}\right) - \frac{k}{r} = E.$$

分离变量得到三个一维动量关系：$p_\varphi = \ell_z$，$p_\vartheta^2 + \frac{\ell_z^2}{\sin^2\vartheta} = \ell^2$，以及 $p_r^2 = 2mE + \frac{2mk}{r} - \frac{\ell^2}{r^2}$。逐一计算作用量：

**（1）方位角作用量 $I_\varphi$**：$\varphi$ 绕行一周 $[0, 2\pi]$（按正定向取积分使作用量非负），

$$I_\varphi = \frac{1}{2\pi}\int_0^{2\pi} \lvert\ell_z\rvert\,\mathrm{d}\varphi = \lvert\ell_z\rvert.$$

**（2）极角作用量 $I_\vartheta$**：令轨道倾角 $i \in [0, \pi/2]$ 满足 $\cos i = \lvert\ell_z\rvert/\ell$，则 $\vartheta$ 在转折点 $\frac{\pi}{2} - i$ 与 $\frac{\pi}{2} + i$ 之间往返：

$$I_\vartheta = \frac{1}{2\pi}\cdot 2\int_{\frac{\pi}{2} - i}^{\frac{\pi}{2} + i} \sqrt{\ell^2 - \frac{\ell_z^2}{\sin^2\vartheta}}\,\mathrm{d}\vartheta = \frac{\ell}{\pi}\int_{\frac{\pi}{2} - i}^{\frac{\pi}{2} + i} \frac{\sqrt{\sin^2\vartheta - \cos^2 i}}{\sin\vartheta}\,\mathrm{d}\vartheta.$$

作代换 $u = \cos\vartheta$（$\sin^2\vartheta = 1 - u^2$，$\mathrm{d}\vartheta/\sin\vartheta = -\mathrm{d}u/(1 - u^2)$），再令 $u = \sin i\sin\psi$（$\psi \in [-\pi/2, \pi/2]$）：

$$I_\vartheta = \frac{\ell}{\pi}\int_{-\sin i}^{\sin i} \frac{\sqrt{\sin^2 i - u^2}}{1 - u^2}\,\mathrm{d}u = \frac{\ell}{\pi}\int_{-\pi/2}^{\pi/2} \frac{\sin^2 i\cos^2\psi}{1 - \sin^2 i\sin^2\psi}\,\mathrm{d}\psi.$$

利用恒等式 $\sin^2 i\cos^2\psi = (1 - \sin^2 i\sin^2\psi) - \cos^2 i$，拆分积分并对第二项作代换 $t = \tan\psi$：

$$I_\vartheta = \frac{\ell}{\pi}\left[\pi - \cos^2 i\int_{-\infty}^{\infty}\frac{\mathrm{d}t}{1 + t^2\cos^2 i}\right] = \frac{\ell}{\pi}\left(\pi - \cos^2 i\cdot\frac{\pi}{\cos i}\right) = \ell(1 - \cos i) = \ell - \lvert\ell_z\rvert.$$

**（3）径向作用量 $I_r$**：令 $A \equiv -2mE \gt 0$，记方程 $A r^2 - 2mk r + \ell^2 = 0$ 的两实根为 $r_- \le r_+$，则 $r_+ + r_- = \frac{2mk}{A}$，$r_+ r_- = \frac{\ell^2}{A}$。于是

$$I_r = \frac{\sqrt{A}}{\pi}\int_{r_-}^{r_+} \frac{\sqrt{(r_+ - r)(r - r_-)}}{r}\,\mathrm{d}r.$$

令 $a_0 = \frac{r_+ + r_-}{2}$，$c_0 = \frac{r_+ - r_-}{2}$，作代换 $r = a_0 + c_0\cos\chi$（$\chi \in [0, \pi]$），并利用 $c_0^2\sin^2\chi = (a_0 - c_0\cos\chi)(a_0 + c_0\cos\chi) - (a_0^2 - c_0^2)$：

$$I_r = \frac{\sqrt{A}}{\pi}\int_0^\pi \left(a_0 - c_0\cos\chi - \frac{a_0^2 - c_0^2}{a_0 + c_0\cos\chi}\right)\mathrm{d}\chi.$$

用标准积分 $\int_0^\pi \frac{\mathrm{d}\chi}{a_0 + c_0\cos\chi} = \frac{\pi}{\sqrt{a_0^2 - c_0^2}}$（通过 $t = \tan(\chi/2)$ 立得），整理出

$$I_r = \sqrt{A}\left(a_0 - \sqrt{a_0^2 - c_0^2}\right) = \sqrt{A}\left(\frac{mk}{A} - \frac{\ell}{\sqrt{A}}\right) = k\sqrt{\frac{m}{-2E}} - \ell.$$

**（4）哈密顿量与 Kepler 第三定律**：三式相加得 $I_{\mathrm{tot}} \equiv I_r + I_\vartheta + I_\varphi = k\sqrt{\frac{m}{-2E}}$，反解即得

$$H = E = -\frac{mk^2}{2\left(I_r + I_\vartheta + I_\varphi\right)^2}.$$

三个频率全相等：$\omega = \frac{\partial H}{\partial I_k} = \frac{mk^2}{I_{\mathrm{tot}}^3}$。由半长轴公式 $a = -\frac{k}{2E}$ 知 $I_{\mathrm{tot}} = \sqrt{mka}$，代入得

$$\omega = \frac{mk^2}{(mka)^{3/2}} = \sqrt{\frac{k}{ma^3}} = \sqrt{\frac{GM}{a^3}} \;\Longrightarrow\; T^2 = \left(\frac{2\pi}{\omega}\right)^2 = \frac{4\pi^2}{GM}a^3.\qquad\square$$

</details>

**3.** 在平面圆型限制性三体问题（CR3BP）中：（a）从旋转系拉氏量 $L$ 推出正则哈密顿量 $H_{\mathrm{rot}}(x, y, p_x, p_y)$，并证明它等于 $E_{\mathrm{in}} - \Omega L_z$（$\Omega = 1$）；（b）直接由旋转系运动方程验证 Jacobi 常数 $C_J = -2U_{\mathrm{eff}} - (\dot x^2 + \dot y^2)$ 沿轨线守恒。

<details markdown="1"><summary>点击显示答案</summary>

**（a）Legendre 变换与物理意义**：

旋转系拉氏量为

$$L = \frac{1}{2}\left[(\dot x - y)^2 + (\dot y + x)^2\right] + \frac{1 - \mu}{r_1} + \frac{\mu}{r_2}.$$

正则动量为

$$p_x = \frac{\partial L}{\partial \dot x} = \dot x - y, \qquad p_y = \frac{\partial L}{\partial \dot y} = \dot y + x.$$

注意 $(p_x, p_y)$ 恰好是测试粒子**惯性系速度**在旋转系基矢下的分量，因此惯性系动能为 $T_{\mathrm{in}} = \frac{1}{2}(p_x^2 + p_y^2)$，角动量 $z$ 分量为 $L_z = x p_y - y p_x$。反解速度 $\dot x = p_x + y$、$\dot y = p_y - x$，作 Legendre 变换：

$$H_{\mathrm{rot}} = p_x\dot x + p_y\dot y - L = p_x(p_x + y) + p_y(p_y - x) - \frac{1}{2}(p_x^2 + p_y^2) - \frac{1 - \mu}{r_1} - \frac{\mu}{r_2}$$

$$= \frac{1}{2}\left(p_x^2 + p_y^2\right) - \frac{1 - \mu}{r_1} - \frac{\mu}{r_2} - \left(x p_y - y p_x\right) = E_{\mathrm{in}} - L_z.$$

恢复量纲角速度 $\Omega$ 后即 $H_{\mathrm{rot}} = E_{\mathrm{in}} - \Omega L_z$。再把 $p_x = \dot x - y$、$p_y = \dot y + x$ 代回，立得

$$H_{\mathrm{rot}} = \frac{1}{2}\left(\dot x^2 + \dot y^2\right) - \frac{1}{2}\left(x^2 + y^2\right) - \frac{1 - \mu}{r_1} - \frac{\mu}{r_2} = \frac{1}{2}\left(\dot x^2 + \dot y^2\right) + U_{\mathrm{eff}}(x, y).$$

**（b）直接求导验证守恒**：

把旋转系运动方程 $\ddot x - 2\dot y = -\partial_x U_{\mathrm{eff}}$ 与 $\ddot y + 2\dot x = -\partial_y U_{\mathrm{eff}}$ 分别乘以 $\dot x$、$\dot y$ 后相加：

$$\dot x\ddot x + \dot y\ddot y + \left(-2\dot x\dot y + 2\dot y\dot x\right) = -\dot x\frac{\partial U_{\mathrm{eff}}}{\partial x} - \dot y\frac{\partial U_{\mathrm{eff}}}{\partial y}.$$

Coriolis 力项（总垂直于速度）精确抵消，剩下

$$\frac{\mathrm{d}}{\mathrm{d}t}\left[\frac{1}{2}\left(\dot x^2 + \dot y^2\right) + U_{\mathrm{eff}}(x, y)\right] = 0.$$

两边同乘 $-2$ 即得 $\frac{\mathrm{d}C_J}{\mathrm{d}t} = 0$。$\square$

</details>

**4.** 在三角 Lagrange 点 $L_4 = \left(\frac{1}{2} - \mu, \frac{\sqrt{3}}{2}\right)$ 处，显式计算有效势 $U_{\mathrm{eff}}$ 的全部二阶偏导数 $U_{xx}, U_{yy}, U_{xy}$，证明该点是 $U_{\mathrm{eff}}$ 的局部极大值，并导出特征方程 $\lambda^4 + \lambda^2 + \frac{27}{4}\mu(1 - \mu) = 0$ 与 Routh 稳定判据 $\mu \lt \frac{1}{2}\left(1 - \sqrt{23/27}\right)$。

<details markdown="1"><summary>点击显示答案</summary>

记 $f(r) = -1/r$，对平面坐标 $x_i \in \{x, y\}$ 求导有 $\partial_i f = x_i/r^3$ 与 $\partial_i\partial_j f = \frac{\delta_{ij}}{r^3} - \frac{3 x_i x_j}{r^5}$。应用于 $U_{\mathrm{eff}} = -\frac{1}{2}(x^2 + y^2) - \frac{1 - \mu}{r_1} - \frac{\mu}{r_2}$，在 $L_4$ 处有

$$r_1 = r_2 = 1, \qquad x + \mu = \frac{1}{2}, \qquad x - 1 + \mu = -\frac{1}{2}, \qquad y = \frac{\sqrt{3}}{2}.$$

逐项计算二阶偏导：

$$U_{xx} = -1 + (1 - \mu)\left(1 - 3\cdot\frac{1}{4}\right) + \mu\left(1 - 3\cdot\frac{1}{4}\right) = -1 + 1 - \frac{3}{4} = -\frac{3}{4},$$

$$U_{yy} = -1 + (1 - \mu)\left(1 - 3\cdot\frac{3}{4}\right) + \mu\left(1 - 3\cdot\frac{3}{4}\right) = -1 + 1 - \frac{9}{4} = -\frac{9}{4},$$

$$U_{xy} = (1 - \mu)\left(-3\cdot\frac{1}{2}\cdot\frac{\sqrt{3}}{2}\right) + \mu\left(-3\cdot\left(-\frac{1}{2}\right)\cdot\frac{\sqrt{3}}{2}\right) = -\frac{3\sqrt{3}}{4}(1 - 2\mu).$$

检查 Hessian 矩阵的定号性：$U_{xx} = -\frac{3}{4} \lt 0$，且行列式为

$$\det\left(\mathrm{Hess}\,U_{\mathrm{eff}}\right) = U_{xx} U_{yy} - U_{xy}^2 = \frac{27}{16} - \frac{27}{16}(1 - 2\mu)^2 = \frac{27}{16}\left(4\mu - 4\mu^2\right) = \frac{27}{4}\mu(1 - \mu) \gt 0.$$

负定 Hessian 表明 $L_4$ 是有效势 $U_{\mathrm{eff}}$ 的严格局部极大值（若无 Coriolis 力，线性化特征值为实正负对，必定不稳定）。

在 $L_4$ 附近线性化运动方程 $\ddot\xi - 2\dot\eta = -U_{xx}\xi - U_{xy}\eta$、$\ddot\eta + 2\dot\xi = -U_{xy}\xi - U_{yy}\eta$，令 $(\xi, \eta) = (\xi_0, \eta_0)e^{\lambda t}$，系数矩阵为

$$\begin{pmatrix} \lambda^2 + U_{xx} & -2\lambda + U_{xy} \\ 2\lambda + U_{xy} & \lambda^2 + U_{yy} \end{pmatrix}.$$

令其行列式为零：

$$(\lambda^2 + U_{xx})(\lambda^2 + U_{yy}) - \left(U_{xy}^2 - 4\lambda^2\right) = \lambda^4 + \left(4 + U_{xx} + U_{yy}\right)\lambda^2 + \left(U_{xx} U_{yy} - U_{xy}^2\right) = 0.$$

代入 $U_{xx} + U_{yy} = -3$ 与行列式 $\frac{27}{4}\mu(1 - \mu)$，即得

$$\lambda^4 + \lambda^2 + \frac{27}{4}\mu(1 - \mu) = 0 \;\Longrightarrow\; \lambda^2 = \frac{-1 \pm \sqrt{1 - 27\mu(1 - \mu)}}{2}.$$

线性稳定要求四个特征值 $\lambda$ 均为互异纯虚数，即两个 $\lambda^2$ 均为互异负实数，等价于判别式 $\Delta = 1 - 27\mu(1 - \mu) \gt 0$（注意当 $\Delta \gt 0$ 时，因 $\frac{27}{4}\mu(1-\mu) \gt 0$，必有 $\sqrt{\Delta} \lt 1$，两个 $\lambda^2$ 自动皆负）。解二次不等式 $27\mu^2 - 27\mu + 1 \gt 0$，结合 $\mu \in (0, 1/2]$ 得临界值

$$\mu_c = \frac{27 - \sqrt{27^2 - 108}}{54} = \frac{27 - \sqrt{27 \times 23}}{54} = \frac{1}{2}\left(1 - \sqrt{\frac{23}{27}}\right) \approx 0.03852.\qquad\square$$

</details>

**5.** 考虑 $n = 2$ 的近可积系统 $H(\mathbf I, \boldsymbol\theta; \mu) = H_0(\mathbf I) + \mu H_1(\mathbf I, \boldsymbol\theta)$，设 $H_0$ 非退化（频率比 $\omega_1(\mathbf I)/\omega_2(\mathbf I)$ 非恒定）。把假想的解析第一积分展开为 $F = F_0(\mathbf I) + \mu F_1(\mathbf I, \boldsymbol\theta) + O(\mu^2)$，从 $\{F, H\} = 0$ 的 $O(\mu^0)$ 与 $O(\mu^1)$ 阶方程说明 Poincaré 小分母如何迫使 $F_0$ 必为 $H_0$ 的函数。

<details markdown="1"><summary>点击显示答案</summary>

在作用量–角变量 $(\boldsymbol\theta, \mathbf I)$ 下，Poisson 括号为

$$\{A, B\} = \frac{\partial A}{\partial \boldsymbol\theta}\cdot\frac{\partial B}{\partial \mathbf I} - \frac{\partial A}{\partial \mathbf I}\cdot\frac{\partial B}{\partial \boldsymbol\theta}.$$

（注意此处按第 10 章基本括号 $\{\theta_k, I_j\} = \delta_{kj}$，从而 $\dot\theta_k = \{\theta_k, H_0\} = \partial H_0/\partial I_k = \omega_k(\mathbf I)$。）

将 $F = F_0(\mathbf I, \boldsymbol\theta) + \mu F_1(\mathbf I, \boldsymbol\theta) + O(\mu^2)$ 代入 $\{F, H\} = 0$：

**$O(\mu^0)$ 阶**：$\{F_0, H_0\} = \boldsymbol\omega(\mathbf I)\cdot\frac{\partial F_0}{\partial\boldsymbol\theta} = 0$。对 $F_0$ 作角变量傅里叶展开 $F_0 = \sum_{\mathbf k} f^{(0)}_{\mathbf k}(\mathbf I)e^{\mathrm{i}\mathbf k\cdot\boldsymbol\theta}$，得 $\mathrm{i}\left(\mathbf k\cdot\boldsymbol\omega(\mathbf I)\right)f^{(0)}_{\mathbf k}(\mathbf I) = 0$。因 $H_0$ 非退化，对几乎所有 $\mathbf I$（非共振环面，处处稠密）皆有 $\mathbf k\cdot\boldsymbol\omega(\mathbf I) \neq 0$（$\mathbf k \neq \mathbf 0$），故由连续性 $f^{(0)}_{\mathbf k}(\mathbf I) \equiv 0$（$\mathbf k \neq \mathbf 0$），即 **$F_0$ 只能依赖 $\mathbf I$**（与 $\boldsymbol\theta$ 无关）。

**$O(\mu^1)$ 阶**：$\{F_1, H_0\} + \{F_0, H_1\} = 0$。由于 $F_0 = F_0(\mathbf I)$、$H_0 = H_0(\mathbf I)$，展开得

$$\boldsymbol\omega(\mathbf I)\cdot\frac{\partial F_1}{\partial\boldsymbol\theta} - \nabla_{\mathbf I} F_0(\mathbf I)\cdot\frac{\partial H_1}{\partial\boldsymbol\theta} = 0.$$

将 $H_1(\mathbf I, \boldsymbol\theta) = \sum_{\mathbf k \in \mathbb{Z}^2} h_{\mathbf k}(\mathbf I)e^{\mathrm{i}\mathbf k\cdot\boldsymbol\theta}$ 与 $F_1(\mathbf I, \boldsymbol\theta) = \sum_{\mathbf k \in \mathbb{Z}^2} f_{\mathbf k}(\mathbf I)e^{\mathrm{i}\mathbf k\cdot\boldsymbol\theta}$ 代入，逐模得到

$$\left(\mathbf k\cdot\boldsymbol\omega(\mathbf I)\right) f_{\mathbf k}(\mathbf I) = \left(\mathbf k\cdot\nabla_{\mathbf I} F_0(\mathbf I)\right) h_{\mathbf k}(\mathbf I).$$

现在假设对任意满足 $k_1, k_2$ 互质的整数向量 $\mathbf k = (k_1, k_2) \neq \mathbf 0$，微扰傅里叶系数 $h_{\mathbf k}(\mathbf I) \neq 0$。考察满足共振条件

$$k_1 \omega_1(\mathbf I) + k_2 \omega_2(\mathbf I) = 0 \;\Longleftrightarrow\; \frac{\omega_1(\mathbf I)}{\omega_2(\mathbf I)} = -\frac{k_2}{k_1}$$

的共振曲线。在此曲线上左端为零（分母为零），而 $F_1$ 解析意味着 $f_{\mathbf k}(\mathbf I)$ 有限，故右端必须为零：

$$k_1\frac{\partial F_0}{\partial I_1} + k_2\frac{\partial F_0}{\partial I_2} = 0.$$

把两个方程写成行列式形式（$\mathbf k \neq \mathbf 0$ 有非零解）：

$$\det\begin{pmatrix} \omega_1(\mathbf I) & \omega_2(\mathbf I) \\ \frac{\partial F_0}{\partial I_1} & \frac{\partial F_0}{\partial I_2} \end{pmatrix} = \frac{\partial H_0}{\partial I_1}\frac{\partial F_0}{\partial I_2} - \frac{\partial H_0}{\partial I_2}\frac{\partial F_0}{\partial I_1} = 0.$$

因为 $\omega_1(\mathbf I)/\omega_2(\mathbf I)$ 非常数，随着 $-k_2/k_1$ 遍取有理数，上述共振曲线在作用量区域内**处处稠密**。由雅可比行列式的连续性，该行列式在整个区域上恒为零——这恰说明 $F_0(\mathbf I)$ 与 $H_0(\mathbf I)$ 函数相关，即 $F_0 = \Phi(H_0)$。减去 $\Phi(H)$ 后对高阶余项重复论证，最终推知任何解析第一积分都只是 $H$ 的函数，不提供新的独立守恒量。$\square$

</details>

## 参考

- Arnold《经典力学的数学方法》第 10 章 §49–50（Liouville 定理完整几何证明、作用量–角变量、环面运动）。
- Goldstein《Classical Mechanics》（第 3 版）第 10 章 §10.6–10.8（作用量–角变量与 Kepler 问题完全简并）、第 11 章 §11.1–11.4（微扰、小分母与混沌引子）。
- Murray & Dermott《Solar System Dynamics》第 3 章（平面圆型限制性三体问题、Jacobi 常数、零速度曲线与 Lagrange 点稳定性）。
- Barrow-Green《Poincaré and the Three Body Problem》（Oscar II 悬赏竞赛与同宿缠结发现史）。
- 本仓库相关笔记：[第 2 章（中心力场与 Kepler 问题）](02-central-force-kepler.md)、[第 10 章（正则变换与辛结构）](10-canonical-transformations-symplectic.md)、[第 11 章（Hamilton–Jacobi 方程）](11-hamilton-jacobi.md)、[第 12 章（约束系统与 Dirac 理论）](12-constraints-dirac-theory.md)、[第 14 章（混沌与 KAM）](14-chaos-and-kam.md)、[量子力学书 06s 篇（氢原子矩阵力学与 SO(4)）](../../quantum-mechanics/docs/06s-hydrogen-matrix-mechanics.md)。
