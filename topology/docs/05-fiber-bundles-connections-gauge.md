# 纤维丛、主丛、联络与规范场几何

> **路线图位置**：拓扑学 · 第 5 章
> **前置知识**：[第 1–3 章（点集拓扑、基本群、同调与上同调）](./03-homology-and-cohomology.md)、[广义相对论第 1–4 章（流形与微分形式）](../../general-relativity/docs/04-differential-forms-and-integration.md)、[QFT 第 5 阶段（李群、李代数与 SU(2)/SU(3)）](../../qft-sm/docs/stage-05-symmetry-group-theory/01-lie-groups-su2-su3.md)。
> **学习目标**：掌握纤维丛 $(E, \pi, B, F)$ 的局部平凡化与过渡函数上循环条件；精通向量丛与射影空间线丛 $\mathcal{O}(n) \to \mathbb{CP}^m$（显式写出 $\mathbb{CP}^1$ 上 $g_{01}(z) = z^{-n}$ 及 $T\mathbb{CP}^1 \cong \mathcal{O}(2)$）；建立主 $G$-丛、Ehresmann 联络、规范势变换律、曲率 $F = \mathrm{d}A + A\wedge A$ 与 Bianchi 恒等式的完整几何字典；亲手算通 **Dirac 磁单极子（Hopf 纤维化）** 与 **$\mathrm{SU}(2)$ BPST 瞬子**两大经典范例。

---

## 1. 一句话总结

**纤维丛是“局部像直积 $U\times F$、全局可以拧成麻花”的几何空间：把这种拧法用结构群过渡函数编码下来，就得到向量丛（如扭量理论的核心 $\mathcal{O}(n)\to\mathbb{CP}^3$）与主 $G$-丛；而物理学里一切规范场（麦克斯韦电磁场、Yang–Mills 场、引力自旋联络），不过是主丛上的联络与曲率！**

---

## 2. 纤维丛、过渡函数与经典实例

### 2.1 定义与局部平凡化

一个**光滑纤维丛（fiber bundle）** 由四元组 $(E, \pi, B, F)$ 与结构群（李群）$G$（忠实作用在典型纤维 $F$ 上）组成：
- $E$ 是**全空间（total space）**，$B$ 是**底空间（base space）**，$\pi\colon E \twoheadrightarrow B$ 是满射光滑投影；
- **局部平凡化**：$B$ 存在开覆盖 $\{U_\alpha\}$ 与微分同胚 $\phi_\alpha\colon \pi^{-1}(U_\alpha) \xrightarrow{\sim} U_\alpha \times F$，保持投影（即 $\mathrm{pr}_1 \circ \phi_\alpha = \pi$）；
- **过渡函数（transition functions）**：在交集 $U_\alpha \cap U_\beta$ 上，两套坐标卡通过 $G$-值光滑函数粘合：

$$\phi_\alpha \circ \phi_\beta^{-1}(x, f) = \big(x,\, g_{\alpha\beta}(x)\cdot f\big), \qquad g_{\alpha\beta}\colon U_\alpha \cap U_\beta \longrightarrow G.$$

过渡函数自动满足**Čech 上循环条件（cocycle conditions）**：
1. $g_{\alpha\alpha}(x) = e$（单位元）；
2. $g_{\beta\alpha}(x) = g_{\alpha\beta}(x)^{-1}$；
3. 在三重交集 $U_\alpha \cap U_\beta \cap U_\gamma$ 上：**$g_{\alpha\beta}(x)\, g_{\beta\gamma}(x)\, g_{\gamma\alpha}(x) = e$**！

（反过来，只要给出一组满足上述三条上循环条件的过渡函数 $\{g_{\alpha\beta}\}$，就能把不交并 $\bigsqcup_\alpha (U_\alpha \times F)$ 粘出**唯一**的纤维丛！这是[代数几何第 9 章](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)里非阿贝尔 Čech 上同调 $H^1(B, G)$ 的原型。）

**截面（section）**是满足 $\pi \circ s = \mathrm{id}_B$ 的光滑映射 $s\colon B \to E$；在局部坐标卡上，它表现为一组 $F$-值函数 $s_\alpha\colon U_\alpha \to F$，并在交集上服从变换律 $s_\alpha(x) = g_{\alpha\beta}(x)\cdot s_\beta(x)$。

### 2.2 平凡 vs 非平凡：莫比乌斯带与 Hopf 纤维化

1. **圆柱 $S^1 \times \mathbb{R}$ vs 莫比乌斯带**：两者底空间都是 $S^1$、纤维都是 $\mathbb{R}$、结构群 $G = \{\pm 1\} = \mathbb{Z}_2$。用两段开弧 $U_0, U_1$ 覆盖 $S^1$，交集有左右两个连通分支 $V_+, V_-$。
   - 圆柱：$g_{01}\rvert_{V_+} = +1,\; g_{01}\rvert_{V_-} = +1$（存在处处非零全局截面）；
   - **莫比乌斯带**：$g_{01}\rvert_{V_+} = +1,\; g_{01}\rvert_{V_-} = -1$（**任何连续全局截面必有零点**——中间圆周被迫相交！这就是“非平凡丛”的最简证明！）。

2. **Hopf 纤维化 $S^1 \hookrightarrow S^3 \xrightarrow{\pi} S^2 \cong \mathbb{CP}^1$**：
   把 $S^3$ 看作 $\mathbb{C}^2$ 中的单位球面 $\{(z_0, z_1)\in\mathbb{C}^2 \colon \lvert z_0\rvert^2 + \lvert z_1\rvert^2 = 1\}$。定义投影 $\pi(z_0, z_1) = [z_0 \colon z_1] \in \mathbb{CP}^1 \cong S^2$（显式立体投影为 $(2\mathrm{Re}(z_0\bar z_1), 2\mathrm{Im}(z_0\bar z_1), \lvert z_0\rvert^2 - \lvert z_1\rvert^2) \in S^2$）。
   两个点落在同一纤维 $\iff$ 它们相差一个相位因子 $e^{i\theta} \in \mathrm{U}(1) \cong S^1$！在标准南北两覆盖 $U_0 = \{z_0 \ne 0\}$（局部坐标 $z = z_1/z_0$）与 $U_1 = \{z_1 \ne 0\}$（局部坐标 $w = z_0/z_1 = 1/z$）上，赤道交集 $U_0\cap U_1 \cong S^1 \times \mathbb{R}$ 上的过渡函数恰为：

$$g_{01}(z) = \frac{z}{\lvert z\rvert} = e^{i\varphi} \in \mathrm{U}(1)!$$

它的绕数（winding number）为 **$1 \ne 0$**，因此 $S^3$ **绝不是** $S^2 \times S^1$！这同时也是物理学里 **Dirac 磁单极子**的几何本体！

---

## 3. 向量丛与射影空间线丛 $\mathcal{O}(n) \to \mathbb{CP}^m$

当典型纤维 $F$ 是实/复向量空间 $V$、结构群 $G = \mathrm{GL}(k, \mathbb{R})$ 或 $\mathrm{GL}(k, \mathbb{C})$ 时，称为秩 $k$ **向量丛**。秩 $1$ 复向量丛称为**复线丛（line bundle）**。

### 3.1 射影空间 $\mathbb{CP}^m$ 上的核心线丛家族 $\mathcal{O}(n)$

回忆射影空间 $\mathbb{CP}^m = (\mathbb{C}^{m+1}\setminus\{0\}) / \mathbb{C}^*$。它的标准开覆盖是 $U_\alpha = \{[Z_0\colon\cdots\colon Z_m] \colon Z_\alpha \ne 0\}$（$\alpha = 0, \dots, m$）。

1. **重言线丛（tautological line bundle）$\mathcal{O}(-1)$**：点 $\ell \in \mathbb{CP}^m$ 本身代表 $\mathbb{C}^{m+1}$ 中一条过原点的复直线，就把**那条复直线本身**安在 $\ell$ 上当纤维！即：

$$\mathcal{O}(-1) := \big\{(\ell, v) \in \mathbb{CP}^m \times \mathbb{C}^{m+1} \colon v \in \ell\big\}.$$

在 $U_\alpha$ 上，直线上任何矢量都可唯一写为 $v = s_\alpha \cdot \left(\frac{Z_0}{Z_\alpha}, \dots, 1, \dots, \frac{Z_m}{Z_\alpha}\right)$，其中 $s_\alpha = v_\alpha \in \mathbb{C}$ 就是局部纤维坐标！在交集 $U_\alpha \cap U_\beta$ 上，比值为：

$$s_\alpha = \frac{v_\alpha}{v_\beta}\, s_\beta = \frac{Z_\alpha}{Z_\beta}\, s_\beta \implies g_{\alpha\beta}^{\mathcal{O}(-1)} = \frac{Z_\alpha}{Z_\beta}!$$

2. **超平面线丛 $\mathcal{O}(1)$**：定义为重言丛的对偶丛 $\mathcal{O}(1) := \mathcal{O}(-1)^*$！对偶丛的过渡函数取逆（转置逆），故 $g_{\alpha\beta}^{\mathcal{O}(1)} = \frac{Z_\beta}{Z_\alpha}$！
3. **一般整数权线丛 $\mathcal{O}(n)$（$n \in \mathbb{Z}$）**：取张量幂 $\mathcal{O}(n) := \mathcal{O}(1)^{\otimes n}$（$n\lt 0$ 为 $\mathcal{O}(-1)^{\otimes(-n)}$，$n=0$ 为平凡丛 $\mathbb{CP}^m\times\mathbb{C}$）。其过渡函数为：

$$\boxed{\;s_\alpha = \left(\frac{Z_\beta}{Z_\alpha}\right)^n s_\beta, \qquad g_{\alpha\beta}^{\mathcal{O}(n)} = \left(\frac{Z_\beta}{Z_\alpha}\right)^n.\;}$$

**立刻读出全局全纯截面的物理意义！** 若 $s$ 是 $\mathcal{O}(n)$ 的全局全纯截面，令 $F(Z_0,\dots,Z_m) := Z_\alpha^n\, s_\alpha(Z/Z_\alpha)$。由过渡律知：

$$Z_\alpha^n s_\alpha = Z_\alpha^n \left(\frac{Z_\beta}{Z_\alpha}\right)^n s_\beta = Z_\beta^n s_\beta!$$

所以 $F$ **不依赖指标 $\alpha$**，是一个在 $\mathbb{C}^{m+1}\setminus\{0\}$ 上处处全纯且满足 **$F(\lambda Z) = \lambda^n F(Z)$** 的**齐次 $n$ 次函数**！（对 $n \ge 0$ 就是齐次 $n$ 次多项式；对 $n \lt 0$ 没有非零全局全纯截面——这恰是[代数几何第 9 章](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)与[扭量 Penrose 变换](../../string-twistor/docs/03-twistor-space-penrose-transform.md)的起点！）

### 3.2 特例 $\mathbb{CP}^1$：显式对照 $g_{01}(z) = z^{-n}$ 与 $T\mathbb{CP}^1 \cong \mathcal{O}(2)$

在 $\mathbb{CP}^1$ 的两张标准坐标卡 $U_0 = \{Z_0 \ne 0\}$（仿射坐标 $z = Z_1/Z_0$）与 $U_1 = \{Z_1 \ne 0\}$（仿射坐标 $w = Z_0/Z_1 = 1/z$）上：

$$\boxed{\;s_0(z) = \left(\frac{Z_1}{Z_0}\right)^n s_1(1/z) = z^n\, s_1(1/z), \qquad s_1(w) = z^{-n}\, s_0(z) = w^n\, s_0(1/w).\;}$$

（注意过渡函数的方向约定：写 $s_1 = g_{10} s_0$ 时 $g_{10}(z) = z^{-n}$，写 $s_0 = g_{01} s_1$ 时 $g_{01}(z) = z^n$，二者互逆。）

**一秒识别切丛 $T\mathbb{CP}^1 \cong \mathcal{O}(2)$！** 坐标变换 $w = 1/z$ 的微分是：

$$\frac{\partial}{\partial z} = \frac{\mathrm{d}w}{\mathrm{d}z}\,\frac{\partial}{\partial w} = -\frac{1}{z^2}\,\frac{\partial}{\partial w} \implies \text{切矢量分量 } v_1 = -\frac{1}{z^2}\, v_0 = -z^{-2}\, v_0!$$

去掉常数负号（不改变同构类），过渡函数恰好是 $z^{-2}$！所以 **$T\mathbb{CP}^1 \cong \mathcal{O}(2)$**，余切丛 **$T^*\mathbb{CP}^1 \cong \mathcal{O}(-2)$**！同理，在 $\mathbb{CP}^1$ 上一个 $n$ 次全纯切矢量场 $\sum_{k=0}^n c_k z^k \partial_z$ 只有当 $n \le 2$ 时在 $w=0$ 处保持全纯（恰对应 Möbius 群 $\mathrm{SL}(2,\mathbb{C})$ 的 $3$ 维生成元 $1, z, z^2$！）。

---

## 4. 主 $G$-丛、联络与规范场几何

### 4.1 主 $G$-丛与伴随向量丛

一个**主 $G$-丛（principal $G$-bundle）** $P \xrightarrow{\pi} M$ 是典型纤维恰好等于李群 $G$ 本身、且配备自由而纤维传递的右群作用 $R_g\colon P \to P$（$p \mapsto p\cdot g$）的纤维丛。
- **标架丛（frame bundle）**是直觉原型：底空间 $M$ 的每一点 $x$ 处，所有正交标架（或复基）构成一个 $\mathrm{O}(n)$（或 $\mathrm{GL}(n,\mathbb{C})$）主丛；
- **伴随向量丛（associated vector bundle）**：给定 $G$ 的一个线性表示 $\rho\colon G \to \mathrm{GL}(V)$，定义商空间

$$E := P \times_\rho V := (P \times V) / \!\sim, \qquad (p\cdot g,\, v) \sim \big(p,\, \rho(g)v\big).$$

物理里的**物质场（费米子、Higgs 标量）**正是伴随向量丛的截面，而**规范场（光子、胶子、$W/Z$）**住在其底下的主 $G$-丛上——这就是为什么所有带电粒子都能共享同一套规范势 $A_\mu$！

### 4.2 Ehresmann 联络、规范势与规范变换律

在主丛 $P$ 上，每点 $p\in P$ 的切空间 $T_p P$ 天然有一个“沿纤维上下滑动”的**铅直子空间（vertical subspace）** $V_p := \ker(\mathrm{d}\pi_p) \cong \mathfrak{g}$。为了比较相邻光纤上的点（做**平行移动**！），我们只需给每点指定一个光滑的**水平补空间** $H_p$（满足 $T_p P = V_p \oplus H_p$ 且右不变 $(R_g)_* H_p = H_{pg}$）。

等效地，用 Lie 代数 $\mathfrak{g}$ 值的 **Ehresmann 联络 1-形式** $\omega \in \Omega^1(P, \mathfrak{g})$ 编码水平空间（$H_p := \ker\omega_p$），满足两条公理：
1. 还原生成元：$\omega(X^\#) = X$（$\forall X\in\mathfrak{g}$，$X^\#$ 是右作用诱导的铅直矢量场）；
2. 等变性：$R_g^* \omega = \operatorname{Ad}(g^{-1})\,\omega = g^{-1}\omega g$（对矩阵群）。

**拉回到底空间即规范势！** 在局部坐标卡 $U_\alpha$ 上选取局部截面（规范选取 / gauge choice！）$s_\alpha\colon U_\alpha \to P$，定义**局部规范势 1-形式**：

$$A_\alpha := s_\alpha^* \omega \in \Omega^1(U_\alpha, \mathfrak{g}).$$

在交集 $U_\alpha \cap U_\beta$ 上，两套规范选取相差一个**规范变换函数** $g_{\alpha\beta}\colon U_\alpha\cap U_\beta \to G$（即 $s_\beta(x) = s_\alpha(x)\cdot g_{\alpha\beta}(x)$）。把 $\omega$ 拉回，立刻得出物理学[QFT 第 6 阶段](../../qft-sm/docs/stage-06-standard-model/01-yang-mills.md)中熟悉的非阿贝尔**规范变换律**！

$$\boxed{\;A_\beta = g_{\alpha\beta}^{-1} A_\alpha g_{\alpha\beta} + g_{\alpha\beta}^{-1}\,\mathrm{d}g_{\alpha\beta}.\;}$$

（**几何神韵**：非齐次项 $g^{-1}\mathrm{d}g$ 根本不是人工补丁——它精确来源于 $s_\beta$ 相对 $s_\alpha$ 在铅直纤维方向上的“斜率”，被联络公理 $\omega(X^\#) = X$ 吐了出来！）

### 4.3 曲率 2-形式、协变导数与 Bianchi 恒等式

在主丛上定义**曲率 2-形式** $\Omega := \mathrm{d}\omega + \frac{1}{2}[\omega, \omega] \in \Omega^2(P, \mathfrak{g})$。拉回到底空间 $U_\alpha$ 即 **Yang–Mills 场强 2-形式**（矩阵群中 $\frac{1}{2}[A,A] = A\wedge A$）：

$$\boxed{\;F_\alpha := s_\alpha^* \Omega = \mathrm{d}A_\alpha + A_\alpha \wedge A_\alpha.\;}$$

它的变换律是**纯齐次的（张量性！）**：$F_\beta = g_{\alpha\beta}^{-1} F_\alpha g_{\alpha\beta}$！对伴随丛截面 $\psi_\alpha$，**协变外微分**定义为 $\mathrm{D}\psi_\alpha := \mathrm{d}\psi_\alpha + \rho_*(A_\alpha)\wedge \psi_\alpha$，满足 $\mathrm{D}^2\psi = \rho_*(F)\wedge\psi$（曲率 = 协变导数不对易程度！）。

直接对 $F = \mathrm{d}A + A\wedge A$ 求外微分：

$$\mathrm{d}F = \mathrm{d}A\wedge A - A\wedge\mathrm{d}A = (F - A\wedge A)\wedge A - A\wedge(F - A\wedge A) = F\wedge A - A\wedge F = -[A, F],$$

移项立得**第二 Bianchi 恒等式**：

$$\boxed{\;\mathrm{D}F := \mathrm{d}F + [A, F] = 0!\;}$$

（在阿贝尔情形 $G = \mathrm{U}(1)$ 下，$[A, F] = 0$，它简化为 $\mathrm{d}F = 0$——正是麦克斯韦方程组的一半：法拉第定律与无磁单极定律！）

---

## 5. 两大物理几何范例：Dirac 磁单极子与 BPST 瞬子

### 5.1 Dirac 磁单极子：为什么磁荷必量子化？

考虑 $\mathbb{R}^3\setminus\{0\} \simeq S^2 \times \mathbb{R}_{\gt 0}$ 中原点处放一个磁荷为 $g$ 的磁单极子，磁场 $\mathbf{B} = \frac{g}{r^2}\hat{\mathbf{r}}$，对应场强 2-形式 $F = g\sin\theta\,\mathrm{d}\theta\wedge\mathrm{d}\varphi$。其总磁通量为 $\int_{S^2} F = 4\pi g \ne 0$！

因此 $F$ **绝不可能是全局精确形式 $\mathrm{d}A$**（否则由 Stokes 定理 $\int_{S^2}\mathrm{d}A = 0$！）——**不存在全局光滑的磁矢势 $A$**！必须用南北两半球 $U_N$（不含南极）与 $U_S$（不含北极）分别写局部规范势（物理里这就是 **Wu–Yang 规范势**！）：

$$A_N = g(1 - \cos\theta)\,\mathrm{d}\varphi, \qquad A_S = -g(1 + \cos\theta)\,\mathrm{d}\varphi.$$

验证两处均光滑且 $\mathrm{d}A_N = \mathrm{d}A_S = g\sin\theta\,\mathrm{d}\theta\wedge\mathrm{d}\varphi = F$！在赤道交集 $U_N\cap U_S$ 上作差：

$$A_N - A_S = 2g\,\mathrm{d}\varphi.$$

对于电荷为 $e$ 的量子粒子（结构群 $G = \mathrm{U}(1)$，物理规范势取 $i e A$），要求过渡函数 $g_{NS}(\varphi) = e^{i e (2g)\varphi} = e^{2ieg\varphi}$ 在赤道绕一圈 $\varphi \to \varphi + 2\pi$ 后**单值良定**：

$$\boxed{\;2eg \in \mathbb{Z} \iff eg = \frac{n}{2} \quad (n \in \mathbb{Z})!\;}$$

这就是震撼物理学的 **Dirac 磁荷量子化条件**！在[第 6 章](./06-characteristic-classes-chern-weil.md)中你会看到，整数 $n = \frac{e}{2\pi}\int_{S^2} F = \int_{S^2} c_1(P)$ 恰是这个 $\mathrm{U}(1)$ 主丛的**第一 Chern 数**！（而最小非零磁荷 $n = 1$ 正是第 2.2 节的 **Hopf 纤维化 $S^3 \to S^2$**！）

### 5.2 $\mathrm{SU}(2)$ BPST 瞬子：$S^4$ 上的自对偶联络

在四维欧氏空间 $\mathbb{R}^4$（单点紧化为 $S^4 = \mathbb{HP}^1$）上考察 $\mathrm{SU}(2)$ Yang–Mills 理论。作用量为 $S_{\mathrm{YM}} = -\frac{1}{2}\int_{S^4}\operatorname{Tr}(F\wedge \star F)$（反厄米生成元约定）。利用 Hodge 星算子在四维欧氏下满足 $\star^2 = +1$，配完全平方技巧（Bogomol'nyi 技巧！）：

$$0 \le -\frac{1}{2}\int_{S^4} \operatorname{Tr}\!\big((F \mp \star F)\wedge\star(F \mp \star F)\big) = -\int_{S^4}\operatorname{Tr}(F\wedge\star F) \pm \int_{S^4}\operatorname{Tr}(F\wedge F).$$

故在固定拓扑扇区 $k := -\frac{1}{8\pi^2}\int_{S^4}\operatorname{Tr}(F\wedge F) \in \mathbb{Z}$（下一章将证明这正是**第二 Chern 数 $c_2$**！）内，作用量存在绝对下界 $S_{\mathrm{YM}} \ge 4\pi^2 \lvert k\rvert$，且**取等号（自动解 Yang–Mills 方程 $\mathrm{D}\star F = 0$！）当且仅当满足一阶方程**：

$$\boxed{\;F = \pm \star F \qquad (\text{自对偶 / 反自对偶 Yang–Mills 方程, SDYM / ASDYM})!\;}$$

**$k = 1$ 显式解——BPST 瞬子（1975）**：用四元数坐标 $x = x_0 + x_1 i + x_2 j + x_3 k$，在 $\mathbb{R}^4$ 上写下带尺度参数 $\rho \gt 0$ 的规范势：

$$A(x) = \operatorname{Im}\!\left(\frac{\bar{x}\,\mathrm{d}x}{\lvert x\rvert^2 + \rho^2}\right) \in \Omega^1(\mathbb{R}^4, \mathfrak{su}(2)).$$

当 $\lvert x\rvert \to \infty$ 时，它趋近纯规范 $g^{-1}\mathrm{d}g$（其中 $g(x) = x/\lvert x\rvert \colon S^3 \to \mathrm{SU}(2)$ 是**度为 $1$ 的同伦映射**，对应 $\pi_3(\mathrm{SU}(2)) \cong \mathbb{Z}$！）。直接计算得场强 $F = \frac{\rho^2}{(\lvert x\rvert^2+\rho^2)^2}\,\mathrm{d}\bar x\wedge\mathrm{d}x$，严格满足 $F = \star F$ 且 $k = 1$！

（这正是[扭量理论第 4 章](../../string-twistor/docs/04-ward-correspondence-nonlinear-graviton.md)中 **Ward 对应与 ADHM 构造**的主角——$S^4$ 上的所有自对偶瞬子将被神奇地变成 $\mathbb{CP}^3$ 上的全纯向量丛！）

---

## 小结

- **纤维丛与过渡函数**：局部分段为 $U_\alpha \times F$，靠满足 $g_{\alpha\beta}g_{\beta\gamma}g_{\gamma\alpha}=e$ 的过渡函数粘合；Hopf 纤维化 $S^1\hookrightarrow S^3\to S^2$ 是最著名的非平凡主 $\mathrm{U}(1)$ 丛。
- **射影线丛 $\mathcal{O}(n)$**：过渡函数 $g_{\alpha\beta}=(Z_\beta/Z_\alpha)^n$；在 $\mathbb{CP}^1$ 上表现为 $s_0(z) = z^n s_1(1/z)$；$T\mathbb{CP}^1\cong\mathcal{O}(2)$，$T^*\mathbb{CP}^1\cong\mathcal{O}(-2)$。
- **主丛与规范场**：Ehresmann 联络 $\omega$ 局部拉回为规范势 $A_\alpha = s_\alpha^*\omega$，过渡自动给出非阿贝尔规范变换 $A_\beta = g^{-1}A_\alpha g + g^{-1}\mathrm{d}g$；曲率 $F = \mathrm{d}A + A\wedge A$ 满足 $\mathrm{D}F = 0$。
- **物理实例**：Dirac 磁单极子量子化 $2eg = n \in \mathbb{Z}$ 是 $\mathrm{U}(1)$ 丛的绕数；BPST 瞬子满足 $F = \star F$ 并由 $\pi_3(\mathrm{SU}(2))=\mathbb{Z}$ 分类。

---

## 自检问题

1. **证明 $\mathbb{CP}^1$ 上的切丛 $T\mathbb{CP}^1$ 同构于 $\mathcal{O}(2)$，并解释为什么 $\mathbb{CP}^1$ 上恰好有 $3$ 个线性无关的全局全纯矢量场（对应 $\mathfrak{sl}(2,\mathbb{C})$）。**

<details markdown="1">
<summary>点击显示答案</summary>

取标准开覆盖 $U_0 = \{Z_0\ne 0\}$（局部坐标 $z = Z_1/Z_0$）与 $U_1 = \{Z_1\ne 0\}$（局部坐标 $w = Z_0/Z_1 = 1/z$）。任意全纯矢量场在两卡上写为 $V = v_0(z)\frac{\partial}{\partial z} = v_1(w)\frac{\partial}{\partial w}$。

由链式法则 $\frac{\partial}{\partial z} = \frac{\mathrm{d}(1/z)}{\mathrm{d}z}\frac{\partial}{\partial w} = -z^{-2}\frac{\partial}{\partial w}$，比较系数得

$$v_1(w) = -z^{-2}\, v_0(z) \iff v_0(z) = -z^2\, v_1(1/z).$$

在 $U_0$ 上做基重定义 $\tilde{v}_0 = -v_0$（不改变向量丛同构类），即得 $\tilde{v}_0(z) = z^2 v_1(1/z)$，这恰好是 $\mathcal{O}(2)$ 的过渡律 $s_0(z) = z^n s_1(1/z)$（$n=2$）！故 $T\mathbb{CP}^1 \cong \mathcal{O}(2)$。

求全局全纯截面：$v_0(z) = \sum_{k=0}^\infty a_k z^k$ 在 $U_0$ 全纯；代入 $v_1(w) = -w^2 v_0(1/w) = -\sum_{k=0}^\infty a_k w^{2-k}$，要使它在 $w = 0$ 处全纯无极点，必须 $2 - k \ge 0$，即 $k \le 2$！因此只剩下 $v_0(z) = a_0 + a_1 z + a_2 z^2$（基为 $\partial_z,\; z\partial_z,\; z^2\partial_z$），共 **$3$ 维**，恰好是 $\mathbb{CP}^1$ 上 Möbius 变换群 $\mathrm{PSL}(2,\mathbb{C})$ 的李代数 $\mathfrak{sl}(2,\mathbb{C})$！

</details>

2. **验证主丛局部规范势的变换律 $A_\beta = g^{-1} A_\alpha g + g^{-1}\mathrm{d}g$ 确能让曲率 $F_\alpha = \mathrm{d}A_\alpha + A_\alpha\wedge A_\alpha$ 齐次变换为 $F_\beta = g^{-1} F_\alpha g$。**

<details markdown="1">
<summary>点击显示答案</summary>

首先对 $g^{-1}g = I$ 求外微分得 $\mathrm{d}(g^{-1}) g + g^{-1}\mathrm{d}g = 0 \implies \mathrm{d}(g^{-1}) = -g^{-1}\mathrm{d}g\,g^{-1}$。

简记 $A = A_\alpha$。计算 $\mathrm{d}A_\beta$（注意 1-形式与 0-形式求导的符号规则：$\mathrm{d}(g^{-1}Ag) = \mathrm{d}(g^{-1})\wedge Ag + g^{-1}\mathrm{d}A\,g - g^{-1}A\wedge\mathrm{d}g$）：

$$\mathrm{d}A_\beta = -g^{-1}\mathrm{d}g\,g^{-1}\wedge Ag + g^{-1}\mathrm{d}A\,g - g^{-1}A\wedge\mathrm{d}g - g^{-1}\mathrm{d}g\,g^{-1}\wedge\mathrm{d}g.$$

再计算 $A_\beta \wedge A_\beta$：

$$A_\beta\wedge A_\beta = g^{-1}A\wedge Ag + g^{-1}A\wedge\mathrm{d}g + g^{-1}\mathrm{d}g\,g^{-1}\wedge Ag + g^{-1}\mathrm{d}g\,g^{-1}\wedge\mathrm{d}g.$$

将两式相加！后面三对非齐次交叉项**逐对一正一负全部完美抵消**，只剩下：

$$F_\beta = \mathrm{d}A_\beta + A_\beta\wedge A_\beta = g^{-1}(\mathrm{d}A + A\wedge A)g = g^{-1} F_\alpha g!$$

</details>

3. **检验为什么 $A_N = g(1-\cos\theta)\mathrm{d}\varphi$ 在北极 $\theta=0$ 处光滑而在南极 $\theta=\pi$ 处奇异，并直接验证 $\mathrm{d}A_N = g\sin\theta\,\mathrm{d}\theta\wedge\mathrm{d}\varphi$。**

<details markdown="1">
<summary>点击显示答案</summary>

1. 计算外微分：$\mathrm{d}A_N = g\frac{\mathrm{d}}{\mathrm{d}\theta}(1-\cos\theta)\,\mathrm{d}\theta\wedge\mathrm{d}\varphi = g\sin\theta\,\mathrm{d}\theta\wedge\mathrm{d}\varphi = F$！
2. 检验极点行为：使用单位球面直角坐标 $(x,y,z)=(\sin\theta\cos\varphi, \sin\theta\sin\varphi, \cos\theta)$，注意 $x\,\mathrm{d}y - y\,\mathrm{d}x = \sin^2\theta\,\mathrm{d}\varphi = (1-\cos^2\theta)\,\mathrm{d}\varphi = (1-\cos\theta)(1+\cos\theta)\,\mathrm{d}\varphi$。因此：

$$A_N = g\,\frac{x\,\mathrm{d}y - y\,\mathrm{d}x}{1 + \cos\theta} = g\,\frac{x\,\mathrm{d}y - y\,\mathrm{d}x}{1 + z}!$$

- 在**北极** $(0,0,1)$ 处，分母 $1 + z = 2 \ne 0$，故 $A_N$ 完全光滑！
- 在**南极** $(0,0,-1)$ 处，分母 $1 + z = 0$，出现著名的 **Dirac 弦奇点**！（同理 $A_S = -g\frac{x\mathrm{d}y-y\mathrm{d}x}{1-z}$ 在南极光滑、北极奇异。）

</details>

4. **在四维欧氏空间 $\mathbb{R}^4$ 中，用 2-形式基 $e^0\wedge e^1, e^0\wedge e^2, e^0\wedge e^3, e^2\wedge e^3, e^3\wedge e^1, e^1\wedge e^2$ 写出 Hodge 星算子的作用，并验证任意满足 $F = \pm \star F$ 的联络自动解真空 Yang–Mills 方程 $\mathrm{D}(\star F) = 0$。**

<details markdown="1">
<summary>点击显示答案</summary>

在定向四维欧氏空间（体积元 $e^0\wedge e^1\wedge e^2\wedge e^3$）中，Hodge 星算子满足：

$$\star(e^0\wedge e^1) = e^2\wedge e^3, \qquad \star(e^0\wedge e^2) = e^3\wedge e^1, \qquad \star(e^0\wedge e^3) = e^1\wedge e^2,$$

且反向同样成立（因为 $\star^2 = (-1)^{p(n-p)} = (-1)^{2\cdot 2} = +1$！）。因此 6 维 2-形式空间 $\Lambda^2$ 正交拆成两个 3 维特征子空间：$\Lambda^2 = \Lambda^2_+ \oplus \Lambda^2_-$（自对偶 $\star = +1$ 与反自对偶 $\star = -1$）。

对于满足 $F = \pm \star F$ 的联络，把它代入二阶 Yang–Mills 运动方程的左侧：

$$\mathrm{D}(\star F) = \mathrm{D}(\pm F) = \pm \mathrm{D}F = 0!$$

最后一步直接调用了恒成立的**第二 Bianchi 恒等式 $\mathrm{D}F = 0$**！无需解任何二阶 PDE，一阶自对偶方程的每个解都是 Yang–Mills 方程的自动解（而且还是对应拓扑扇区里作用量的全局极小值！）。

</details>

5. **已知 $\mathbb{CP}^m$ 上 $\mathcal{O}(n)$ 的过渡律为 $s_\alpha = (Z_\beta/Z_\alpha)^n s_\beta$，请直接检验三重交集 $U_\alpha\cap U_\beta\cap U_\gamma$ 上的上循环条件，并证明当 $n \lt 0$ 时 $\mathcal{O}(n)$ 不存在任何非零全局全纯截面。**

<details markdown="1">
<summary>点击显示答案</summary>

1. **上循环条件**：直接连乘过渡函数：

$$g_{\alpha\beta}\, g_{\beta\gamma}\, g_{\gamma\alpha} = \left(\frac{Z_\beta}{Z_\alpha}\right)^n \left(\frac{Z_\gamma}{Z_\beta}\right)^n \left(\frac{Z_\alpha}{Z_\gamma}\right)^n = 1^n = 1!$$

2. **$n \lt 0$ 无非零全局全纯截面**：设 $s$ 是 $\mathcal{O}(n)$ 的全局全纯截面（$n \lt 0$）。在任一复直线 $\mathbb{CP}^1 \subset \mathbb{CP}^m$ 上限制后，得到 $U_0$ 上全纯函数 $s_0(z)$ 与 $U_1$ 上全纯函数 $s_1(w)$，满足 $s_1(w) = z^{-n} s_0(z) = w^{n} s_0(1/w)$。因 $n = -k$（$k \ge 1$），即 $s_0(z) = z^{-k} s_1(1/z)$。

当 $\lvert z\rvert \to \infty$（即 $w = 1/z \to 0$）时，因为 $s_1$ 在 $w=0$ 处全纯有界，故 $\lvert s_0(z)\rvert = \lvert z\rvert^{-k} \lvert s_1(1/z)\rvert \longrightarrow 0$！由 **Liouville 定理**，整个复平面 $\mathbb{C}$ 上的有界且趋零的整函数必恒等于 **$0$**！因此 $s$ 在每条直线上恒为 $0$，从而全局恒为 $0$！

</details>

---

## 参考

- M. Nakahara, *Geometry, Topology and Physics*, 2nd ed., Taylor & Francis (2003), Ch. 9–10（物理学视角最友好的纤维丛、主丛、联络与瞬子教材）。
- R. Bott & L. W. Tu, *Differential Forms in Algebraic Topology*, Springer GTM 82 (1982), Ch. I–II（微分形式与过渡函数的优雅典范）。
- A. Hatcher, *Vector Bundles and K-Theory*（免费在线讲义，向量丛与 Hopf 纤维化直观极强）。
- R. S. Ward & R. O. Wells, *Twistor Geometry and Field Theory*, Cambridge University Press (1990), Ch. 3（射影线丛 $\mathcal{O}(n)$ 与扭量联络）。
