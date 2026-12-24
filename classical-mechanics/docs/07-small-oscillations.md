# 小振动：简正模、分子振动与晶格波

> 路线图位置：第 1 部分（拉格朗日力学：对称性第一性原理）· 第 7 章
> 前置知识：[第 5 章（最小作用量原理）](05-least-action-principle.md)、[第 6 章（对称性与守恒律）](06-noether-theorem.md)、线性代数（实对称正定二次型同时对角化）。
> 学习目标：掌握保守系统在稳定平衡点附近的二次型拉格朗日量展开；从广义本征值问题 $(V - \omega^2 T)\mathbf{a} = 0$ 严格证明本征频率实数性、本征矢的 $T$-正交性与简正坐标退耦；能独立求解耦合双振子、线性对称三原子分子（$\mathrm{CO}_2$ 原型）和一维单原子/双原子周期谐振链的简正模与色散关系，看清小振动如何直连凝聚态声子与经典场论。

---

**单位约定**：本篇采用通常力学单位制（质量 $m$、劲度系数 $k$ 或 $\kappa$、长度 $a$、时间 $t$），不取自然单位。指标重复处采用爱因斯坦求和约定（如 $T_{ij}\dot\eta_i\dot\eta_j \equiv \sum_{i,j=1}^s T_{ij}\dot\eta_i\dot\eta_j$），矩阵记号中粗体字母表示列矢量。

## 1. 一句话总结

**任何多自由度保守系统在稳定平衡点附近的微幅运动，经泰勒展开至二阶后都归结为一对实对称二次型（动能与势能）；通过对它们同时对角化，表面上错综耦合的多体运动会彻底拆解为 $s$ 个互不干涉的独立谐振子（简正模）的线性叠加——这套"找本征模、写简正坐标"的骨架，从小分子的红外/拉曼光谱一路生长为固体中的声子与量子场论里的自由粒子。**

## 2. 稳定平衡点附近的二次型拉格朗日量

### 2.1 为什么小振动是物理学最普适的可解模型

一般多自由度非线性力学系统不可积（第 13–14 章将讨论混沌）。然而自然界中绝大多数稳定结构——分子中的化学键、晶体里的格点原子、平衡构型附近的场——在弱激发下只在势能极小点附近做微小偏离。只要把拉格朗日量截断到偏离量的二阶，非线性动力学就自动退化为线性常系数微分方程组，从而允许精确的代数求解。

### 2.2 拉格朗日量的泰勒展开与矩阵性质

考虑具有 $s$ 个自由度、完整定常约束的保守系统，广义坐标记为 $q = (q_1, \dots, q_s)$。拉格朗日量具有标准形式：

$$L(q, \dot q) = \frac{1}{2}a_{ij}(q)\dot q_i \dot q_j - U(q),$$

其中对称张量 $a_{ij}(q) = a_{ji}(q)$ 由动能定义，$U(q)$ 是势能函数。

设 $q_0 = (q_{10}, \dots, q_{s0})$ 是系统的**平衡位置**，即所有广义力为零的点：

$$\frac{\partial U}{\partial q_i}\bigg\rvert_{q_0} = 0 \qquad (i = 1, \dots, s).$$

引入相对于平衡位置的微小位移 $\eta_i = q_i - q_{i0}$，则广义速度 $\dot q_i = \dot\eta_i$ 本身也是小量。将势能和动能分别围绕 $q_0$ 展开，并只保留至二阶小量：

1. **势能展开**：常数项 $U(q_0)$ 不影响 Euler–Lagrange 方程，直接舍去；一阶项因平衡条件严格为零；领头项是二阶二次型

$$U(q) \approx \frac{1}{2}V_{ij}\eta_i\eta_j, \qquad V_{ij} \equiv \frac{\partial^2 U}{\partial q_i \partial q_j}\bigg\rvert_{q_0} = V_{ji}.$$

2. **动能展开**：$\dot\eta_i\dot\eta_j$ 已经是二阶小量，因此系数 $a_{ij}(q) = a_{ij}(q_0) + O(\eta)$ 只需取零阶常数：

$$T_{ij} \equiv a_{ij}(q_0) = T_{ji}.$$

合并两项，得到小振动理论的核心拉格朗日量（同时写出分量与矩阵形式）：

$$\boxed{\;L = \frac{1}{2}T_{ij}\dot\eta_i\dot\eta_j - \frac{1}{2}V_{ij}\eta_i\eta_j = \frac{1}{2}\dot{\boldsymbol{\eta}}^{\mathsf T} T \dot{\boldsymbol{\eta}} - \frac{1}{2}\boldsymbol{\eta}^{\mathsf T} V \boldsymbol{\eta}\;}$$

两个常数矩阵 $T$ 和 $V$ 具有明确的物理与代数约束：

- **动能矩阵 $T$ 实对称且严格正定**：对任意非零广义速度 $\mathbf{x} \neq \mathbf{0}$，动能 $\frac{1}{2}\mathbf{x}^{\mathsf T}T\mathbf{x} \gt 0$。
- **势能矩阵 $V$ 实对称**：当 $q_0$ 是**严格稳定平衡点**（势能的孤立极小值）时，$V$ 正定（$\mathbf{x}^{\mathsf T}V\mathbf{x} \gt 0,\; \forall \mathbf{x}\neq\mathbf{0}$）；当系统存在连续对称性（如自由分子的整体平动或转动）时，沿对称方向的位移不改变势能，此时 $V$ 为**半正定矩阵**（允许零本征值，对应零频模）。

由 Euler–Lagrange 方程 $\frac{\mathrm{d}}{\mathrm{d}t}\frac{\partial L}{\partial \dot\eta_i} - \frac{\partial L}{\partial \eta_i} = 0$，立即得到线性耦合运动方程组：

$$T_{ij}\ddot\eta_j + V_{ij}\eta_j = 0 \qquad \Longleftrightarrow \qquad T\ddot{\boldsymbol{\eta}} + V\boldsymbol{\eta} = 0.$$

## 3. 广义本征值问题与简正坐标

### 3.1 简正模与广义本征值方程

寻找系统最简单的运动形态——所有自由度以**同一个圆频率** $\omega$ 做同步简谐振动。为便于代数运算，采用复数试探解（最后取实部）：

$$\boldsymbol{\eta}(t) = \mathbf{a}\,e^{-i\omega t}.$$

代入运动方程 $T\ddot{\boldsymbol{\eta}} + V\boldsymbol{\eta} = 0$，消去公共因子 $e^{-i\omega t}$，得到**广义本征值问题**：

$$\boxed{\;(V - \omega^2 T)\mathbf{a} = \mathbf{0}\;}$$

该齐次线性方程组存在非零解 $\mathbf{a} \neq \mathbf{0}$ 的充要条件是系数行列式为零，即**久期方程（特征方程）**：

$$\det(V - \omega^2 T) = 0.$$

这是一个关于 $\omega^2$ 的 $s$ 次实系数代数方程，给出 $s$ 个特征值 $\omega_1^2, \dots, \omega_s^2$（计重数）及对应的本征振幅矢量 $\mathbf{a}^{(\alpha)}$。每个解 $(\omega_\alpha, \mathbf{a}^{(\alpha)})$ 称为系统的一个**简正模**（normal mode）。

### 3.2 三个基本代数定理的严格证明

广义本征值问题虽比普通本征值问题多了一个矩阵 $T$，但依靠"$T$ 实对称正定、$V$ 实对称"这两个条件，所有优良性质全部得以保留：

**定理 1（本征频率平方为实数，稳定平衡点给出实频率）**。设 $(V - \omega^2 T)\mathbf{a} = \mathbf{0}$ 且 $\mathbf{a} \neq \mathbf{0}$。用共轭转置 $\mathbf{a}^\dagger$ 左乘方程两端：

$$\mathbf{a}^\dagger V \mathbf{a} = \omega^2\,\mathbf{a}^\dagger T \mathbf{a}.$$

因为 $T$ 和 $V$ 都是实对称矩阵（从而 Hermitian），二次型 $\mathbf{a}^\dagger V\mathbf{a}$ 与 $\mathbf{a}^\dagger T\mathbf{a}$ 必为实数；又因 $T$ 严格正定，对非零复矢量 $\mathbf{a} = \mathbf{u} + i\mathbf{v}$ 有 $\mathbf{a}^\dagger T \mathbf{a} = \mathbf{u}^{\mathsf T}T\mathbf{u} + \mathbf{v}^{\mathsf T}T\mathbf{v} \gt 0$。于是

$$\omega^2 = \frac{\mathbf{a}^\dagger V \mathbf{a}}{\mathbf{a}^\dagger T \mathbf{a}} \in \mathbb{R}.$$

进一步，若 $V$ 正定（或半正定），则分子 $\mathbf{a}^\dagger V\mathbf{a} \gt 0$（或 $\ge 0$），故 $\omega^2 \gt 0$（或 $\ge 0$），$\omega$ 为实数，运动为有界谐振动（不会指数发散）。相反，若 $V$ 有负本征值，则 $\omega^2 \lt 0$ 导致 $\omega = \pm i\gamma$，出现指数增长解 $e^{\gamma t}$，表明平衡点不稳定。由于 $V - \omega^2 T$ 是实矩阵，本征矢 $\mathbf{a}$ 的实部与虚部各自满足同一方程，故总可选取**实本征矢**。

**定理 2（本征矢关于动能矩阵 $T$ 正交）**。设 $(\omega_\alpha^2, \mathbf{a}^{(\alpha)})$ 与 $(\omega_\beta^2, \mathbf{a}^{(\beta)})$ 为两个实本征解：

$$V\mathbf{a}^{(\alpha)} = \omega_\alpha^2 T\mathbf{a}^{(\alpha)}, \qquad V\mathbf{a}^{(\beta)} = \omega_\beta^2 T\mathbf{a}^{(\beta)}.$$

第一式左乘 $(\mathbf{a}^{(\beta)})^{\mathsf T}$，第二式取转置后右乘 $\mathbf{a}^{(\alpha)}$（利用 $T^{\mathsf T}=T,\; V^{\mathsf T}=V$），两式相减得

$$(\omega_\alpha^2 - \omega_\beta^2)\,(\mathbf{a}^{(\beta)})^{\mathsf T} T \mathbf{a}^{(\alpha)} = 0.$$

因此，当 $\omega_\alpha^2 \neq \omega_\beta^2$ 时，必有 $(\mathbf{a}^{(\beta)})^{\mathsf T} T \mathbf{a}^{(\alpha)} = 0$。注意：它们一般**不**满足普通欧氏正交 $(\mathbf{a}^{(\beta)})^{\mathsf T}\mathbf{a}^{(\alpha)} = 0$，而是关于 $T$ 定义的内积 $\langle \mathbf{u}, \mathbf{v}\rangle_T \equiv \mathbf{u}^{\mathsf T}T\mathbf{v}$ 正交。若出现频率简并（$\omega_\alpha^2 = \omega_\beta^2$），可在该简并子空间内对内积 $\langle \cdot, \cdot\rangle_T$ 实施 Gram–Schmidt 正交化。

**定理 3（同时对角化）**。按 $T$-内积将全部 $s$ 个实本征矢归一化，使其满足

$$(\mathbf{a}^{(\beta)})^{\mathsf T} T \mathbf{a}^{(\alpha)} = \delta_{\alpha\beta}, \qquad (\mathbf{a}^{(\beta)})^{\mathsf T} V \mathbf{a}^{(\alpha)} = \omega_\alpha^2 \delta_{\alpha\beta}.$$

将这 $s$ 个归一化本征矢按列排成 $s\times s$ 实矩阵 $A = \big(\mathbf{a}^{(1)}, \dots, \mathbf{a}^{(s)}\big)$，上述正交归一化条件立刻写成简洁的矩阵等式：

$$A^{\mathsf T} T A = I, \qquad A^{\mathsf T} V A = \mathrm{diag}(\omega_1^2, \omega_2^2, \dots, \omega_s^2).$$

从几何上看，正定矩阵 $T$ 存在对称正定平方根 $T^{1/2}$。白化变换 $\tilde{\boldsymbol{\eta}} = T^{1/2}\boldsymbol{\eta}$ 先把动能化为单位二次型，随后对实对称矩阵 $\tilde V = T^{-1/2} V T^{-1/2}$ 做正交对角化 $\tilde V = O\,\mathrm{diag}(\omega_\alpha^2)\,O^{\mathsf T}$，总变换矩阵正是 $A = T^{-1/2} O$。这同时严格证明了 $s$ 个线性无关的 $T$-正交本征矢必然存在。

### 3.3 简正坐标与独立谐振子

引入新的广义坐标——**简正坐标**（normal coordinates）$\mathbf{Q} = (Q_1, \dots, Q_s)^{\mathsf T}$，定义为

$$\boldsymbol{\eta}(t) = A\mathbf{Q}(t) = \sum_{\alpha=1}^{s} Q_\alpha(t)\,\mathbf{a}^{(\alpha)}.$$

代入二次型拉格朗日量，由于 $A^{\mathsf T}TA = I$ 且 $A^{\mathsf T}VA = \mathrm{diag}(\omega_\alpha^2)$，所有交叉耦合项瞬间清零：

$$\boxed{\;L = \frac{1}{2}\dot{\mathbf{Q}}^{\mathsf T}\dot{\mathbf{Q}} - \frac{1}{2}\mathbf{Q}^{\mathsf T}\mathrm{diag}(\omega_\alpha^2)\mathbf{Q} = \frac{1}{2}\sum_{\alpha=1}^{s}\big(\dot Q_\alpha^2 - \omega_\alpha^2 Q_\alpha^2\big)\;}$$

Euler–Lagrange 方程彻底退耦为 $s$ 个完全独立的一维谐振子：

$$\ddot Q_\alpha + \omega_\alpha^2 Q_\alpha = 0 \qquad (\alpha = 1, \dots, s).$$

当 $\omega_\alpha \gt 0$ 时，通解为 $Q_\alpha(t) = C_\alpha \cos(\omega_\alpha t + \varphi_\alpha)$；若存在零频模 $\omega_\alpha = 0$，通解退化为自由匀速运动 $Q_\alpha(t) = c_1 + c_2 t$。回到原坐标，系统的任意微小运动无非是全部简正模的线性叠加：

$$\boldsymbol{\eta}(t) = \sum_{\alpha=1}^{s} Q_\alpha(t)\,\mathbf{a}^{(\alpha)},$$

其中 $2s$ 个积分常数由初始位置 $\boldsymbol{\eta}(0)$ 与初始速度 $\dot{\boldsymbol{\eta}}(0)$ 经 $T$-内积投影唯一决定（$Q_\alpha(0) = (\mathbf{a}^{(\alpha)})^{\mathsf T} T \boldsymbol{\eta}(0)$）。

## 4. 实战例 1：两个耦合振子与拍频

### 4.1 简正模与宇称对称性

考虑一条光滑水平轨道上两个质量均为 $m$ 的滑块，各自通过劲度系数 $k$ 的弹簧连到固定墙壁，两滑块之间再由劲度系数 $k'$ 的弹簧相连。记滑块相对平衡位置的位移为 $x_1, x_2$，拉格朗日量为

$$L = \frac{1}{2}m(\dot x_1^2 + \dot x_2^2) - \frac{1}{2}k(x_1^2 + x_2^2) - \frac{1}{2}k'(x_1 - x_2)^2.$$

读出动能与势能矩阵：

$$T = \begin{pmatrix} m & 0 \\ 0 & m \end{pmatrix}, \qquad V = \begin{pmatrix} k+k' & -k' \\ -k' & k+k' \end{pmatrix}.$$

解久期方程 $\det(V - \omega^2 T) = (k + k' - m\omega^2)^2 - k'^2 = 0$，得两个简正模：

**（1）对称模（同相振动）**：

$$\omega_1 = \sqrt{\frac{k}{m}}, \qquad \mathbf{a}^{(1)} = \frac{1}{\sqrt{2m}}\begin{pmatrix} 1 \\ 1 \end{pmatrix}.$$

两滑块步调完全一致（$x_1 = x_2$），中间弹簧长度恒定不变、形同虚设，故频率与 $k'$ 无关。

**（2）反对称模（反相振动）**：

$$\omega_2 = \sqrt{\frac{k + 2k'}{m}}, \qquad \mathbf{a}^{(2)} = \frac{1}{\sqrt{2m}}\begin{pmatrix} 1 \\ -1 \end{pmatrix}.$$

两滑块反向等幅运动（$x_1 = -x_2$），中间弹簧中点静止，等效把中间弹簧劈成两半（劲度加倍为 $2k'$），故恢复力增大、频率升高。

对应的简正坐标为质心坐标与相对坐标的缩放组合：

$$Q_1 = \sqrt{\frac{m}{2}}(x_1 + x_2), \qquad Q_2 = \sqrt{\frac{m}{2}}(x_1 - x_2).$$

值得注意的是，这里其实**不必展开行列式**就能预言本征矢：系统在左右镜像反射 $(x_1, x_2) \mapsto (x_2, x_1)$ 下保持不变，故简正模必然分别属于反射宇称的 $+1$（偶）与 $-1$（奇）本征态。利用对称性提前约化本征值问题，在分子光谱与固体物理（群论应用）中是标准武器。

### 4.2 弱耦合与拍频现象

假设初始时刻拉开左滑块后静止释放：$x_1(0) = x_0,\; x_2(0) = 0,\; \dot x_1(0) = \dot x_2(0) = 0$。这对应于对称模与反对称模等幅激发：$Q_1(0) = Q_2(0) = \sqrt{m/2}\,x_0$，$\dot Q_1(0) = \dot Q_2(0) = 0$。于是

$$x_1(t) = \frac{x_0}{2}\big(\cos\omega_1 t + \cos\omega_2 t\big) = x_0 \cos\frac{\omega_2 - \omega_1}{2}t\,\cos\frac{\omega_2 + \omega_1}{2}t,$$

$$x_2(t) = \frac{x_0}{2}\big(\cos\omega_1 t - \cos\omega_2 t\big) = x_0 \sin\frac{\omega_2 - \omega_1}{2}t\,\sin\frac{\omega_2 + \omega_1}{2}t.$$

在**弱耦合极限** $k' \ll k$ 下，两简正频率极为接近：

$$\bar\omega = \frac{\omega_1 + \omega_2}{2} \approx \omega_1, \qquad \Omega_{\mathrm{beat}} = \frac{\omega_2 - \omega_1}{2} \approx \frac{k'}{2k}\omega_1 \ll \bar\omega.$$

每个滑块都以高频 $\bar\omega$ 振荡，但其振幅被慢变包络 $\cos(\Omega_{\mathrm{beat}} t)$ 与 $\sin(\Omega_{\mathrm{beat}} t)$ 周期性调制——这就是**拍频（beats）**。经过半个拍周期 $t = \frac{\pi}{\omega_2 - \omega_1}$，滑块 1 瞬间完全静止，能量 100% 转移到滑块 2；再过同样时间又全部流回滑块 1。这种双简并态在微弱耦合下劈裂出 $\Delta\omega = \omega_2 - \omega_1$ 并引发周期性能量交换的机制，正是量子力学中双势阱隧穿与二能级 Rabi 振荡的经典原型。

## 5. 实战例 2：线性对称三原子分子（$\mathrm{CO}_2$ 原型）

### 5.1 模型与拉格朗日量

以二氧化碳（$\mathrm{O}=\mathrm{C}=\mathrm{O}$）为原型：两端为质量 $m$ 的氧原子，中间为质量 $M$ 的碳原子，沿同一直线排列，两根对称化学键的纵向伸缩劲度系数均为 $k$。先只研究沿分子轴的一维纵向运动，记三个原子相对平衡位置的位移为 $x_1, x_2, x_3$（$x_2$ 为中心碳原子）。拉格朗日量为

$$L = \frac{1}{2}m(\dot x_1^2 + \dot x_3^2) + \frac{1}{2}M\dot x_2^2 - \frac{1}{2}k(x_2 - x_1)^2 - \frac{1}{2}k(x_3 - x_2)^2.$$

动能矩阵与势能矩阵分别为

$$T = \begin{pmatrix} m & 0 & 0 \\ 0 & M & 0 \\ 0 & 0 & m \end{pmatrix}, \qquad V = k\begin{pmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{pmatrix}.$$

### 5.2 分离零频平动模与精确频率比

直接计算特征行列式（将第 1、3 行加到第 2 行可立刻提出公因子 $-\omega^2$）：

$$\det(V - \omega^2 T) = \det\begin{pmatrix} k - m\omega^2 & -k & 0 \\ -k & 2k - M\omega^2 & -k \\ 0 & -k & k - m\omega^2 \end{pmatrix} = -\omega^2\big(k - m\omega^2\big)\big[mM\omega^2 - k(M + 2m)\big] = 0.$$

由此完整解出三个纵向简正模：

**（1）零频平动模**：

$$\omega_0 = 0, \qquad \mathbf{a}^{(0)} = \frac{1}{\sqrt{M + 2m}}\begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}.$$

**物理起源**：自由分子的势能仅依赖原子间距 $x_2 - x_1$ 与 $x_3 - x_2$，在整体空间平移 $x_i \to x_i + \epsilon$ 下严格不变。第 6 章的 Noether 定理告诉我们这对应总动量 $P = m\dot x_1 + M\dot x_2 + m\dot x_3$ 守恒；在简正模语言中，该连续对称性使 $V$ 退化出一个零本征值，对应的简正坐标 $Q_0 = \frac{mx_1 + Mx_2 + mx_3}{\sqrt{M+2m}}$ 正比于质心坐标，满足 $\ddot Q_0 = 0$。任意连续对称性都会在势能谷底留下一条"平坦方向"，给出零频模——这是量子场论中 Goldstone 零模的最简力学原型。

**（2）对称伸缩模（偶宇称，拉曼活性）**：

$$\omega_1 = \sqrt{\frac{k}{m}}, \qquad \mathbf{a}^{(1)} = \frac{1}{\sqrt{2m}}\begin{pmatrix} 1 \\ 0 \\ -1 \end{pmatrix}.$$

中心碳原子纹丝不动（$x_2 = 0$），两侧氧原子等幅反向伸缩。该模式保持分子的中心反演对称性，净电偶极矩恒为零，因此不直接吸收红外光（红外非活性），但在拉曼散射中清晰可见。

**（3）反对称伸缩模（奇宇称，红外活性）**：

$$\omega_2 = \sqrt{\frac{k}{m}\left(1 + \frac{2m}{M}\right)}, \qquad \mathbf{a}^{(2)} = \sqrt{\frac{M}{2m(M+2m)}}\begin{pmatrix} 1 \\ -2m/M \\ 1 \end{pmatrix}.$$

两侧氧原子同向运动，中心碳原子反向运动；注意 $m\cdot 1 + M\cdot(-2m/M) + m\cdot 1 = 0$，这正是它与平动零模 $\mathbf{a}^{(0)}$ 关于 $T$ 正交的直接体现——质心保持严格静止！因为正负电荷中心发生相对振荡，该模式产生强烈的交变电偶极矩，是 $\mathrm{CO}_2$ 吸收地球长波红外辐射（温室效应）的主角之一。

两振动频率之比完全消去了未知的键劲度系数 $k$，只依赖原子质量比：

$$\boxed{\;\frac{\omega_2}{\omega_1} = \sqrt{1 + \frac{2m}{M}}\;}$$

代入 $\mathrm{CO}_2$ 的原子质量（$m = 16,\; M = 12$），简谐模型预言 $\omega_2/\omega_1 = \sqrt{1 + 32/12} = \sqrt{11/3} \approx 1.915$；实测红外/拉曼波数 $\tilde\nu_1 \approx 1333\;\mathrm{cm}^{-1}$、$\tilde\nu_2 \approx 2349\;\mathrm{cm}^{-1}$，实验比值约 $1.76$（约 8% 的偏差来自化学键的非谐性与费米共振，二阶模型已牢牢抓住了主要物理）。

若把运动放开到三维空间，$3$ 个原子共有 $3\times 3 = 9$ 个自由度：其中 $3$ 个是质心平动零模，$2$ 个是绕垂直于分子轴的刚体转动零模（线性分子绕自身对称轴转动不改变构型），剩余 $9 - 5 = 4$ 个内振动模，即上述 $2$ 个纵向伸缩模再加上 $2$ 个互相垂直且频率简并的横向弯曲模。

## 6. 实战例 3：一维 $N$ 原子谐振链——从离散简正模到声子与经典场

把耦合振子的数目从 $2$ 个、$3$ 个推广到宏观数目 $N \sim 10^{23}$，简正模理论便直接跨入了凝聚态物理与场论的大门。

### 6.1 单原子周期链：色散关系与第一 Brillouin 区

考虑 $N$ 个质量均为 $m$ 的全同原子排成一维晶格，平衡间距为 $a$，最近邻间用劲度系数 $\kappa$ 的弹簧相连，第 $n$ 个原子相对平衡位置 $x_n^{(0)} = na$ 的纵向位移记为 $u_n(t)$。为消除边界效应，采用 **Born–von Kármán 周期性边界条件**（把链首尾相连成环）：$u_{n+N} = u_n$。拉格朗日量为

$$L = \frac{1}{2}m\sum_{n=1}^{N}\dot u_n^2 - \frac{1}{2}\kappa\sum_{n=1}^{N}(u_{n+1} - u_n)^2.$$

Euler–Lagrange 方程给出 $N$ 个耦合方程：

$$m\ddot u_n = \kappa(u_{n+1} + u_{n-1} - 2u_n) \qquad (n = 1, \dots, N).$$

与双振子靠左右镜像对称对角化一样，周期链具有**离散格点平移对称性** $n \to n + 1$。势能矩阵 $V$ 是循环矩阵，它与平移算符对易，因此本征矢必为离散平面波（格波）：

$$u_n(t) = A\,e^{i(kna - \omega t)}.$$

周期边界条件 $u_{n+N} = u_n$ 要求 $e^{ikNa} = 1$，从而波矢 $k$ 取离散值 $k = \frac{2\pi l}{Na}$（$l \in \mathbb{Z}$）。由于将 $k$ 平移 $2\pi/a$ 仅乘以 $e^{i2\pi n} = 1$，在所有格点 $x_n^{(0)} = na$ 上给出完全相同的原子位移，全部物理独立的模式恰好由**第一 Brillouin 区**内的 $N$ 个波矢标定：

$$-\frac{\pi}{a} \lt k \le \frac{\pi}{a}.$$

将试探解代入运动方程，约去 $A e^{i(kna - \omega t)}$，得

$$-m\omega^2 = \kappa\big(e^{ika} + e^{-ika} - 2\big) = -4\kappa\sin^2\frac{ka}{2},$$

由此给出单原子链的**色散关系**：

$$\boxed{\;\omega(k) = 2\sqrt{\frac{\kappa}{m}}\,\Big\lvert\sin\frac{ka}{2}\Big\rvert\;}$$

将其转化为简正坐标只需一步离散傅里叶变换：定义复简正坐标 $Q_k = \sqrt{\frac{m}{N}}\sum_{n=1}^{N} u_n e^{-ikna}$（因 $u_n$ 为实数，满足 $Q_{-k} = Q_k^*$）。利用正交完备关系 $\frac{1}{N}\sum_{n=1}^{N} e^{i(k-k')na} = \delta_{k,k'}$，拉格朗日量立即化为 $N$ 个独立振子之和：

$$L = \frac{1}{2}\sum_{k}\Big(\lvert\dot Q_k\rvert^2 - \omega^2(k)\lvert Q_k\rvert^2\Big).$$

单原子链色散关系揭示了离散晶格的两条核心物理特征：

- **长波声学极限**（$\lvert k\rvert a \ll 1$）：$\sin(ka/2) \approx ka/2$，色散呈线性 $\omega(k) \approx v_s \lvert k\rvert$，其中声速 $v_s = a\sqrt{\kappa/m}$。在 $k = 0$ 处 $\omega(0) = 0$，对应整条链的整体平动零模。
- **短波紫外截断**：在 Brillouin 区边界 $k = \pm\pi/a$ 处，波长 $\lambda = 2a$，相邻原子严格反相振动，群速度 $v_g = \mathrm{d}\omega/\mathrm{d}k = 0$（形成驻波），频率达到最大值 $\omega_{\max} = 2\sqrt{\kappa/m}$。离散格距 $a$ 天然禁止了任意高频率的振动。

### 6.2 双原子周期链：声学支与光学支

真实晶体往往每个原胞内含不止一种原子（如 $\mathrm{NaCl}$ 或金刚石）。设一维周期链的原胞长度为 $a$，每个原胞含两个不同质量的原子 $m_1, m_2$（不妨设 $m_1 \gt m_2$），均匀相间排列（相邻原子间距 $a/2$），最近邻弹簧劲度系数均为 $\kappa$。记第 $n$ 个原胞中 $m_1$（平衡位置 $na$）与 $m_2$（平衡位置 $na + a/2$）的位移分别为 $u_n, v_n$。拉格朗日量为

$$L = \sum_{n=1}^{N}\left[\frac{1}{2}m_1\dot u_n^2 + \frac{1}{2}m_2\dot v_n^2 - \frac{1}{2}\kappa(v_n - u_n)^2 - \frac{1}{2}\kappa(u_{n+1} - v_n)^2\right],$$

对应的运动方程为

$$m_1\ddot u_n = \kappa(v_n + v_{n-1} - 2u_n), \qquad m_2\ddot v_n = \kappa(u_{n+1} + u_n - 2v_n).$$

利用原胞平移对称性，按真实平衡位置取格波试探解：

$$u_n(t) = A\,e^{i(kna - \omega t)}, \qquad v_n(t) = B\,e^{i[k(n + 1/2)a - \omega t]},$$

其中独立波矢仍落于 $-\frac{\pi}{a} \lt k \le \frac{\pi}{a}$（共 $N$ 个 $k$ 值，每个 $k$ 对应 $2$ 个自由度，总计 $2N$ 个模式）。代入运动方程，原 $2N\times 2N$ 的庞大本征值问题被平移对称性块对角化为 $N$ 个独立的 $2\times 2$ 广义本征值问题：

$$\begin{pmatrix} 2\kappa - m_1\omega^2 & -2\kappa\cos\frac{ka}{2} \\ -2\kappa\cos\frac{ka}{2} & 2\kappa - m_2\omega^2 \end{pmatrix}\begin{pmatrix} A \\ B \end{pmatrix} = \mathbf{0}.$$

令行列式为零，得到关于 $\omega^2$ 的二次方程 $m_1 m_2 \omega^4 - 2\kappa(m_1 + m_2)\omega^2 + 4\kappa^2\sin^2\frac{ka}{2} = 0$，解得两条色散支：

$$\boxed{\;\omega_{\pm}^2(k) = \kappa\left(\frac{1}{m_1} + \frac{1}{m_2}\right) \pm \kappa\sqrt{\left(\frac{1}{m_1} + \frac{1}{m_2}\right)^2 - \frac{4}{m_1 m_2}\sin^2\frac{ka}{2}}\;}$$

两条分支的物理图像截然不同：

1. **声学支（$\omega_-$，取负号）**：当 $k \to 0$ 时，$\omega_-(k) \approx a\sqrt{\frac{\kappa}{2(m_1+m_2)}}\lvert k\rvert \to 0$，振幅比 $A/B \to +1$。原胞内两原子同相平动，像连续介质中的普通声波。在区边界 $k = \pm\pi/a$ 处，$\omega_-(\pi/a) = \sqrt{2\kappa/m_1}$，此时仅重原子 $m_1$ 振动、轻原子 $m_2$ 静止（$B = 0$）。
2. **光学支（$\omega_+$，取正号）**：当 $k \to 0$ 时，频率趋向有限非零值 $\omega_+(0) = \sqrt{2\kappa\left(\frac{1}{m_1} + \frac{1}{m_2}\right)}$，振幅比满足 $m_1 A + m_2 B = 0$。原胞内两原子反相振动而原胞质心保持静止；在离子晶体中，正负离子相对振动产生振荡电偶极矩，可直接被红外电磁波（光）激发，故称"光学支"。在区边界 $k = \pm\pi/a$ 处，$\omega_+(\pi/a) = \sqrt{2\kappa/m_2}$，此时仅轻原子 $m_2$ 振动、重原子 $m_1$ 静止（$A = 0$）。
3. **频率禁带（带隙）**：在 $\sqrt{2\kappa/m_1} \lt \omega \lt \sqrt{2\kappa/m_2}$ 区间内不存在实波矢解，该频段的机械波无法在晶体中传播（呈指数衰减）。

### 6.3 通往凝聚态声子与经典场论的两座桥

一维谐振链是经典力学与现代物理汇流的关键枢纽：

- **向上量子化 → 凝聚态声子**：把上述退耦后的简正坐标 $Q_k$ 及其共轭动量提升为满足正则对易关系的算符，对每个格波模式引入产生/湮灭算符 $a_k^\dagger, a_k$，第 $k$ 个简正模的量子激发就是**声子**——携带能量 $\hbar\omega(k)$ 与准动量 $\hbar k$ 的玻色准粒子。详细推导见[凝聚态物理第 2 章：晶格振动与声子](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)。
- **取连续极限 → 经典场论**：对单原子链取晶格常数 $a \to 0$、原子数 $N \to \infty$，同时保持质量线密度 $\rho = m/a$ 与弹性模量 $Y = \kappa a$ 为有限常数，离散位移过渡为连续场 $u_n(t) \to \phi(x, t)$，差分过渡为空间导数 $(u_{n+1} - u_n)/a \to \partial_x\phi$，拉格朗日量自然变成拉格朗日密度的空间积分：

$$L = \int \mathrm{d}x\,\left[\frac{1}{2}\rho(\partial_t\phi)^2 - \frac{1}{2}Y(\partial_x\phi)^2\right],$$

其 Euler–Lagrange 方程正是 1+1 维波动方程 $\partial_t^2\phi - v_s^2\partial_x^2\phi = 0$（$v_s = \sqrt{Y/\rho}$）。这条连续极限将在[第 15 章：经典场引子](15-classical-fields-intro.md)中被系统展开，并成为量子场论中自由标量场分解的直接前身。

## 小结

| 系统 | 自由度数 | 关键对称性 | 本征频率 / 色散关系 | 核心物理现象 |
| --- | --- | --- | --- | --- |
| 一般保守系统 | $s$ | 视具体势能而定 | $\det(V - \omega^2 T) = 0$ | $T$-正交同时对角化、独立谐振子 $Q_\alpha$ |
| 对称耦合双振子 | $2$ | 左右镜像反射 | $\omega_1 = \sqrt{k/m},\; \omega_2 = \sqrt{(k+2k')/m}$ | 同相/反相模、弱耦合拍频与能量交换 |
| 线性对称三原子分子 | $3$（纵向） | 空间平移 + 左右镜像 | $\omega_0 = 0,\; \omega_1 = \sqrt{k/m},\; \omega_2/\omega_1 = \sqrt{1+2m/M}$ | 平动零模（Noether）、拉曼与红外活性 |
| 一维单原子周期链 | $N$ | 离散格点平移 $n \to n+1$ | $\omega(k) = 2\sqrt{\kappa/m}\,\lvert\sin(ka/2)\rvert$ | Brillouin 区、声速 $v_s$、紫外截断 |
| 一维双原子周期链 | $2N$ | 离散原胞平移 $n \to n+1$ | $\omega_\pm^2 = \kappa(\frac{1}{m_1}+\frac{1}{m_2}) \pm \kappa\sqrt{(\frac{1}{m_1}+\frac{1}{m_2})^2 - \frac{4}{m_1 m_2}\sin^2\frac{ka}{2}}$ | 声学支、光学支、区边界频率禁带 |

**通向下游的接口**：

- [第 9 章：哈密顿方程与 Poisson 括号](09-hamilton-equations-poisson-brackets.md)将把简正坐标进一步改写为相空间中的正则变量，为量子化铺路；
- [第 15 章：经典场引子](15-classical-fields-intro.md)将把一维谐振链的连续极限发展为拉格朗日场论与场论版 Noether 定理；
- [凝聚态物理第 2 章：晶格振动与声子](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)将直接把本章第 6 节的格波简正模正则量子化为声子。

## 自检问题

**1.** 在广义本征值问题 $(V - \omega^2 T)\mathbf{a} = \mathbf{0}$ 中，若两个简正频率发生简并（$\omega_1 = \omega_2$），简正模是否唯一？如果去掉"动能矩阵 $T$ 正定"这一物理假设（仅要求 $T, V$ 实对称且 $T$ 可逆），$\omega^2$ 是否必然为实数？请用推导与具体 $2\times 2$ 反例说明。

<details markdown="1"><summary>点击显示答案</summary>

**（1）简并时简正模不唯一**：设 $\mathbf{a}^{(1)}, \mathbf{a}^{(2)}$ 是对应同一特征值 $\omega^2$ 的两个线性无关本征矢，则任意非零线性组合 $\mathbf{a} = c_1\mathbf{a}^{(1)} + c_2\mathbf{a}^{(2)}$ 同样满足

$$(V - \omega^2 T)(c_1\mathbf{a}^{(1)} + c_2\mathbf{a}^{(2)}) = c_1(V - \omega^2 T)\mathbf{a}^{(1)} + c_2(V - \omega^2 T)\mathbf{a}^{(2)} = \mathbf{0}.$$

因此简并本征空间内存在无穷多种 $T$-正交基底的选择（彼此相差一个二维正交旋转），物理上对应简并模之间可自由线性叠加（例如平面各向同性谐振子既可选 $x, y$ 线偏振基底，也可选左/右旋圆偏振基底）。

**（2）$T$ 不正定时 $\omega^2$ 不必为实数**：回顾定理 1 的证明，$\omega^2 = \frac{\mathbf{a}^\dagger V\mathbf{a}}{\mathbf{a}^\dagger T\mathbf{a}}$ 能够推出 $\omega^2 \in \mathbb{R}$ 的关键一步是**分母 $\mathbf{a}^\dagger T\mathbf{a}$ 不为零**，这完全依赖 $T$ 的正定性（或负定性）。一旦 $T$ 不定，复矢量 $\mathbf{a}$ 完全可能使 $\mathbf{a}^\dagger T\mathbf{a} = 0$，推导失效。

构造 $2\times 2$ 反例：取实对称矩阵

$$T = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}, \qquad V = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}.$$

特征方程为

$$\det(V - \omega^2 T) = \det\begin{pmatrix} -\omega^2 & 1 \\ 1 & \omega^2 \end{pmatrix} = -\omega^4 - 1 = 0 \;\Longrightarrow\; \omega^2 = \pm i \notin \mathbb{R}.$$

此时对应的复本征矢满足 $\mathbf{a}^\dagger T\mathbf{a} = 0$（例如 $\omega^2 = i$ 时 $\mathbf{a} = (1, i)^{\mathsf T}$，$\mathbf{a}^\dagger T\mathbf{a} = 1\cdot 1 - \lvert i\rvert^2 = 0$）。可见动能正定性不仅保证物理能量有下界，也是广义本征值谱实数性与可对角化性的代数基石。

</details>

**2.** 考虑重力场中的等长等质量双摆：两根轻杆长均为 $l$，两摆锤质量均为 $m$，摆角 $\theta_1, \theta_2$ 均做微小偏离。写出小角近似下的动能矩阵 $T$ 与势能矩阵 $V$（注意耦合项出现在 $T$ 而非 $V$ 中），求出两个简正频率与振幅比 $\theta_2/\theta_1$，并验证两个本征矢满足 $T$-正交但不满足普通欧氏正交。

<details markdown="1"><summary>点击显示答案</summary>

建立坐标系（悬点为原点，竖直向下为 $y$ 轴负向）：

$$x_1 = l\sin\theta_1 \approx l\theta_1, \qquad y_1 = -l\cos\theta_1 \approx -l\left(1 - \frac{\theta_1^2}{2}\right),$$

$$x_2 = l(\sin\theta_1 + \sin\theta_2) \approx l(\theta_1 + \theta_2), \qquad y_2 = -l(\cos\theta_1 + \cos\theta_2) \approx -l\left(2 - \frac{\theta_1^2 + \theta_2^2}{2}\right).$$

在二阶近似下，速度分量平方为 $\dot x_1^2 + \dot y_1^2 \approx l^2\dot\theta_1^2$，$\dot x_2^2 + \dot y_2^2 \approx l^2(\dot\theta_1 + \dot\theta_2)^2$，故动能与势能（去掉常数后）为

$$K = \frac{1}{2}ml^2\big(2\dot\theta_1^2 + 2\dot\theta_1\dot\theta_2 + \dot\theta_2^2\big), \qquad U = \frac{1}{2}mgl\big(2\theta_1^2 + \theta_2^2\big).$$

读出矩阵：

$$T = ml^2\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}, \qquad V = mgl\begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}.$$

令 $\omega_0^2 = g/l$、$\lambda = \omega^2/\omega_0^2$，久期方程为

$$\det\begin{pmatrix} 2 - 2\lambda & -\lambda \\ -\lambda & 1 - \lambda \end{pmatrix} = 2(1 - \lambda)^2 - \lambda^2 = \lambda^2 - 4\lambda + 2 = 0.$$

解得 $\lambda_\pm = 2 \pm \sqrt{2}$，故两个简正频率为

$$\omega_- = \sqrt{2 - \sqrt{2}}\,\sqrt{\frac{g}{l}}, \qquad \omega_+ = \sqrt{2 + \sqrt{2}}\,\sqrt{\frac{g}{l}}.$$

由矩阵方程第二行 $-\lambda a_1 + (1 - \lambda)a_2 = 0$ 得振幅比 $\frac{a_2}{a_1} = \frac{\lambda}{1 - \lambda}$：

- 低频同相模（$\lambda_- = 2 - \sqrt{2}$）：$\frac{a_2}{a_1} = \frac{2 - \sqrt{2}}{\sqrt{2} - 1} = \sqrt{2}$，取本征矢 $\mathbf{v}^{(-)} = (1, \sqrt{2})^{\mathsf T}$；
- 高频反相模（$\lambda_+ = 2 + \sqrt{2}$）：$\frac{a_2}{a_1} = \frac{2 + \sqrt{2}}{-1 - \sqrt{2}} = -\sqrt{2}$，取本征矢 $\mathbf{v}^{(+)} = (1, -\sqrt{2})^{\mathsf T}$。

检验正交性——计算 **$T$-内积**：

$$(\mathbf{v}^{(-)})^{\mathsf T} T \mathbf{v}^{(+)} = ml^2\begin{pmatrix} 1 & \sqrt{2} \end{pmatrix}\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} 1 \\ -\sqrt{2} \end{pmatrix} = ml^2\begin{pmatrix} 2+\sqrt{2} & 1+\sqrt{2} \end{pmatrix}\begin{pmatrix} 1 \\ -\sqrt{2} \end{pmatrix} = ml^2\big[(2+\sqrt{2}) - (\sqrt{2}+2)\big] = 0.$$

而普通**欧氏内积**为 $(\mathbf{v}^{(-)})^{\mathsf T}\mathbf{v}^{(+)} = 1\cdot 1 + \sqrt{2}\cdot(-\sqrt{2}) = -1 \neq 0$。

当动能矩阵 $T$ 非对角（存在惯性耦合）时，本征矢的正交性只相对于 $T$-内积成立。

</details>

**3.** 将 $\mathrm{CO}_2$ 分子中心的 $^{12}\mathrm{C}$ 替换为同位素 $^{13}\mathrm{C}$（碳原子质量由 $M = 12$ 变为 $M' = 13$，两端氧原子质量 $m = 16$ 与化学键劲度系数 $k$ 保持不变）。分别计算对称伸缩频率 $\omega_1$ 与反对称伸缩频率 $\omega_2$ 的相对频移 $(\omega' - \omega)/\omega$，并从简正模的物理图像解释为何其中一个频率完全不变。

<details markdown="1"><summary>点击显示答案</summary>

**（1）对称伸缩模**：

$$\omega_1 = \sqrt{\frac{k}{m}}$$

表达式中完全不出现中心原子质量 $M$，因此同位素替换后频率严格不变：

$$\frac{\omega_1' - \omega_1}{\omega_1} = 0.$$

**物理图像**：在对称伸缩模 $\mathbf{a}^{(1)} \propto (1, 0, -1)^{\mathsf T}$ 中，中心碳原子处于振动的波节（$x_2(t) \equiv 0$），始终静止不动，对系统动能零贡献，因此改变它的惯性质量不会影响任何力学行为。

**（2）反对称伸缩模**：

$$\omega_2 = \sqrt{\frac{k}{m}\left(1 + \frac{2m}{M}\right)}.$$

中心碳原子与两端氧原子反向运动，改变 $M$ 会直接改变反对称模的等效约化质量。精确频率比为

$$\frac{\omega_2'}{\omega_2} = \sqrt{\frac{1 + 2m/M'}{1 + 2m/M}} = \sqrt{\frac{1 + 32/13}{1 + 32/12}} = \sqrt{\frac{45/13}{44/12}} = \sqrt{\frac{135}{143}} \approx 0.9716,$$

故相对频移为

$$\frac{\omega_2' - \omega_2}{\omega_2} \approx -2.84\%.$$

（若用一阶微分估算：$\frac{\delta\omega_2}{\omega_2} = -\frac{m}{M(M+2m)}\delta M = -\frac{16}{12\times 44}(+1) = -\frac{1}{33} \approx -3.03\%$，量级与符号一致。）这种选择性的同位素频移在实验红外/拉曼光谱中正是用来指认分子振动模式归属的强力工具。

</details>

**4.** 对一维单原子周期链 $\omega(k) = 2\sqrt{\kappa/m}\,\lvert\sin(ka/2)\rvert$，计算 $0 \lt k \le \pi/a$ 范围内的相速度 $v_p(k) = \omega/k$ 与群速度 $v_g(k) = \mathrm{d}\omega/\mathrm{d}k$。比较二者在长波极限 $k \to 0$ 与 Brillouin 区边界 $k = \pi/a$ 的行为，并解释为什么在 $k = \pi/a$ 处 $v_g = 0$ 而 $v_p \neq 0$。

<details markdown="1"><summary>点击显示答案</summary>

记长波声速 $v_s = a\sqrt{\kappa/m}$。在 $0 \lt k \le \pi/a$ 内，$\sin(ka/2) \gt 0$，于是 $\omega(k) = \frac{2v_s}{a}\sin\frac{ka}{2}$。

相速度与群速度分别为

$$v_p(k) = \frac{\omega(k)}{k} = v_s\,\frac{\sin(ka/2)}{ka/2}, \qquad v_g(k) = \frac{\mathrm{d}\omega}{\mathrm{d}k} = v_s\cos\frac{ka}{2}.$$

比较两个极限：

- **长波极限 $k \to 0$**：利用 $\sin x / x \to 1$ 与 $\cos x \to 1$，得 $v_p \to v_s$ 且 $v_g \to v_s$。此时晶格离散性不可见，波包无色散地以声速 $v_s$ 传播。
- **区边界 $k = \pi/a$**：$v_g(\pi/a) = v_s\cos(\pi/2) = 0$，而 $v_p(\pi/a) = \frac{2}{\pi}v_s \approx 0.637\,v_s \neq 0$。

**物理图像**：将 $k = \pi/a$ 代入格波解，得

$$u_n(t) = A\,e^{i(n\pi - \omega_{\max} t)} = A(-1)^n e^{-i\omega_{\max} t}.$$

取实部为 $u_n(t) = A(-1)^n \cos(\omega_{\max} t)$。可见这是空间因子 $(-1)^n$ 与时间因子 $\cos(\omega_{\max} t)$ 分离的**纯驻波**：相邻原子以等振幅严格反相振荡，不再有任何行波方向的能量净输运（这本质上是波长 $\lambda = 2a$ 满足一维 Bragg 反射条件 $2a = \lambda$ 导致的完全反射）。因此能量传播速度 $v_g$ 严格为零；而 $v_p = \omega/k$ 只是形式上用连续波相位差定义的比值，在离散格点上每经过一个晶格间距相位跳变 $\pi$，并不代表能量或信号的传播速度。

</details>

**5.** 在双原子周期链色散关系中令两个原子质量相等（$m_1 = m_2 = m$）。证明在第一 Brillouin 区 $-\pi/a \lt k \le \pi/a$ 内带隙消失，且声学支与光学支合起来恰好等价于晶格常数为 $a_0 = a/2$ 的单原子链色散关系 $\omega(k') = 2\sqrt{\kappa/m}\,\lvert\sin(k'a_0/2)\rvert$（$k' \in (-\pi/a_0, \pi/a_0]$）。具体说明单原子链的外半区如何通过"区折叠"变成双原子链的光学支。

<details markdown="1"><summary>点击显示答案</summary>

将 $m_1 = m_2 = m$ 代入双原子链色散公式：

$$\omega_{\pm}^2(k) = \frac{2\kappa}{m} \pm \kappa\sqrt{\frac{4}{m^2} - \frac{4}{m^2}\sin^2\frac{ka}{2}} = \frac{2\kappa}{m}\left(1 \pm \Big\lvert\cos\frac{ka}{2}\Big\rvert\right).$$

在双原子链第一 Brillouin 区 $-\pi/a \lt k \le \pi/a$ 内，$\lvert ka/2\rvert \le \pi/2$，故 $\cos(ka/2) \ge 0$，可去掉绝对值。用倍角公式 $1 - \cos\theta = 2\sin^2(\theta/2)$、$1 + \cos\theta = 2\cos^2(\theta/2)$ 并代入 $a = 2a_0$：

**声学支**：

$$\omega_-(k) = \sqrt{\frac{4\kappa}{m}\sin^2\frac{ka}{4}} = 2\sqrt{\frac{\kappa}{m}}\,\Big\lvert\sin\frac{ka_0}{2}\Big\rvert \qquad \left(\lvert k\rvert \le \frac{\pi}{2a_0}\right).$$

这正是间距为 $a_0$ 的单原子链色散曲线在中心半区 $\lvert k'\rvert \le \pi/(2a_0)$ 的部分。

**光学支**：

$$\omega_+(k) = \sqrt{\frac{4\kappa}{m}\cos^2\frac{ka}{4}} = 2\sqrt{\frac{\kappa}{m}}\,\cos\frac{ka_0}{2}.$$

考虑单原子链第一 Brillouin 区的外半区：设 $k' \in (\pi/(2a_0), \pi/a_0]$，将其平移一个双原子链倒格矢 $-2\pi/a = -\pi/a_0$，落入 $k = k' - \pi/a_0 \in (-\pi/a, 0]$。计算单原子链在 $k'$ 处的频率：

$$\omega_{\mathrm{mono}}(k') = 2\sqrt{\frac{\kappa}{m}}\,\sin\frac{k'a_0}{2} = 2\sqrt{\frac{\kappa}{m}}\,\sin\!\left(\frac{ka_0}{2} + \frac{\pi}{2}\right) = 2\sqrt{\frac{\kappa}{m}}\,\cos\frac{ka_0}{2} = \omega_+(k).$$

同理，负半区 $k' \in (-\pi/a_0, -\pi/(2a_0))$ 平移 $+\pi/a_0$ 后落入 $k \in (0, \pi/a)$，同样精确重现 $\omega_+(k)$。

在区边界 $k = \pm\pi/a$ 处，$\omega_-(\pi/a) = \omega_+(\pi/a) = \sqrt{2\kappa/m}$，两支无缝相接，带隙严格为零。物理上，当 $m_1 = m_2$ 时把两个全同原子硬划成一个原胞只是人为的记账方式，把原 Brillouin 区 $(-\pi/a_0, \pi/a_0]$ 对半折叠进了 $(-\pi/a, \pi/a]$；一旦 $m_1 \neq m_2$ 打破了单原子平移对称性，折叠在 $k = \pm\pi/a$ 处的简并立刻解除，打开宽度为 $\sqrt{2\kappa/m_2} - \sqrt{2\kappa/m_1}$ 的频率禁带——这正是凝聚态电子能带论中"布里渊区边界简并微扰开带隙"的经典力学翻版。

</details>

## 参考

- Landau & Lifshitz，《力学》（理论物理学教程第 1 卷），第 5 章 §§21–24（自由振动、多自由度系统的振动、分子的振动）
- H. Goldstein, C. Poole, J. Safko，《Classical Mechanics》（第 3 版），第 6 章（Oscillations）与第 13 章 §13.1（从离散晶格过渡到连续系统）
- 本仓库上游：[第 5 章：最小作用量原理](05-least-action-principle.md)、[第 6 章：对称性与守恒律](06-noether-theorem.md)
- 本仓库下游：[第 15 章：经典场引子](15-classical-fields-intro.md)、[凝聚态物理第 2 章：晶格振动与声子](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)、[量子力学第 4 章：谐振子的产生与湮灭算符](../../quantum-mechanics/docs/04-harmonic-oscillator-ladder.md)、[QFT 第 4 阶段第 1 篇：标量场量子化](../../qft-sm/docs/stage-04-qft-core/01-scalar-field-quantization.md)
