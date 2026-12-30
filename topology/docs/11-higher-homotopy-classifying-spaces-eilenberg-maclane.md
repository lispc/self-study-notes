# 高阶同伦群、分类空间与 Eilenberg–MacLane 空间 $K(G, q)$

> **路线图位置**：拓扑学 · 第四部分（同伦论与分类空间）· 第 11 章
> **前置知识**：[第 2 章 曲面、亏格与基本群](./02-surfaces-genus-fundamental-group.md)（同伦与基本群 $\pi_1$）、[第 3 章 同调与上同调入门](./03-homology-and-cohomology.md)（单纯复形、同调/上同调与杯积）、[第 5 章 纤维丛、主丛、联络与规范场几何](./05-fiber-bundles-connections-gauge.md)（主 $G$-丛与联络）、[抽象代数第 9 章 同调代数、群上同调与谱序列](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)（群上同调、Bockstein 同态、UCT 与谱序列）。
> **下游衔接**：[凝聚态第 15 章 SPT 与格点反常](../../condensed-matter/docs/15-spt-group-cohomology-lattice-anomalies.md)、[凝聚态第 16 章 广义对称性与拓扑激发统计分类](../../condensed-matter/docs/16-generalized-symmetries-statistics-classification.md)。
> **学习目标**：掌握 CW 复形的逐维骨架构造与胞腔同调计算；理解高阶同伦群 $\pi_n(X, x_0)$ 的阿贝尔性（Eckmann–Hilton 论证）、Serre 纤维化长正合列、Hurewicz 与 Whitehead 定理；贯通分类空间 $BG = K(G,1)$ 与群上同调 $H^n(BG; M) \cong H^n(G, M)$；建立 Eilenberg–MacLane 空间 $K(G, q)$ 的构造、上同调可表性 $[X, K(G, q)] \cong H^q(X; G)$ 及其作为平直背景 $q$-form 规范场分类空间的单纯集模型；掌握 Steenrod 高阶杯积 $\cup_1$ 与 Pontryagin 平方 $\mathfrak{P}$，完成 $H^4(K(G, 2), U(1)) \cong \operatorname{Quad}(G, \mathbb{R}/\mathbb{Z})$ 的显式计算，并过渡到 $\Omega$-谱与广义上同调。

---

## 1. 一句话总结

**上同调不只是代数不变量，它本质上是映射到“单频同伦积木” $K(G, q)$ 的同伦类——$[X, K(G, q)] \cong H^q(X; G)$：当 $q=1$ 时 $K(G,1) = BG$ 把主 $G$-丛、背景 $1$-form 规范场与群上同调合为一体；当 $q \ge 2$ 时 $K(G,q)$ 分类平直背景 $q$-form 规范场，而其四阶上同调 $H^4(K(G,2), U(1))$ 通过 Pontryagin 平方精确等价于 $G$ 上的二次型，成为高阶对称性反常与拓扑激发统计分类的通用坐标。**

---

## 2. CW 复形、$m$-骨架与胞腔同调

在[第 3 章](./03-homology-and-cohomology.md)里，我们用单纯复形（把空间剖分成点、边、三角形、四面体）计算同调，但即便是 $S^n$，最简三角剖分也至少需要 $n+2$ 个顶点和 $2^{n+1}-2$ 个单纯形。Whitehead 引入的 **CW 复形（CW complex）** 用极少的“胞腔”逐维拼装拓扑空间，既大幅简化同调计算，又是同伦论、障碍理论与格点规范场截断的标准舞台。

### 2.1 逐维粘附与 $m$-骨架

一个 CW 复形 $X$ 由一组递增的子空间——**$m$-骨架（$m$-skeleton）**

$$X^{(0)} \subset X^{(1)} \subset \cdots \subset X^{(m)} \subset \cdots \subset X = \bigcup_{m=0}^{\infty} X^{(m)}$$

按维数归纳构造而成：

**1.** **$0$-骨架**：取离散点集 $X^{(0)} = \bigsqcup_{\alpha} \{e_\alpha^0\}$，每个点称为一个 $0$-胞腔。

**2.** **归纳粘附 $m$-胞腔**：假定已构造出 $(m-1)$-骨架 $X^{(m-1)}$。取一族闭 $m$-维圆盘 $\{D_\alpha^m\}_{\alpha \in I_m}$，对每个 $\alpha$ 指定一个连续的**贴附映射（attaching map）** $\varphi_\alpha\colon \partial D_\alpha^m = S^{m-1} \to X^{(m-1)}$，把所有圆盘沿边界粘到 $X^{(m-1)}$ 上得到 $m$-骨架：

$$X^{(m)} := \left( X^{(m-1)} \sqcup \bigsqcup_{\alpha \in I_m} D_\alpha^m \right) \Big/ \left( x \sim \varphi_\alpha(x),\; x \in \partial D_\alpha^m \right).$$

记 $\Phi_\alpha\colon (D_\alpha^m, \partial D_\alpha^m) \to (X^{(m)}, X^{(m-1)})$ 为诱导商映射，称为第 $\alpha$ 个 $m$-胞腔的**特征映射（characteristic map）**；开圆盘的像 $e_\alpha^m := \Phi_\alpha(\operatorname{int} D_\alpha^m)$ 称为开 $m$-胞腔。

**3.** **弱拓扑（weak topology）**：对无限维情形，规定 $U \subset X$ 为开集当且仅当 $U \cap X^{(m)}$ 在每个 $X^{(m)}$ 中都是开集。由于每个闭胞腔 $\overline{e_\alpha^m} = \Phi_\alpha(D_\alpha^m)$ 都是紧集，它只与有限个开胞腔相交（**闭包有限性，Closure-finiteness**），连同上述**弱拓扑（Weak topology）** 合称 **CW**。

以下列出四类最核心的极简 CW 胞腔分解：

| 空间 $X$ | 胞腔分解 | 贴附映射 $\varphi\colon S^{k-1} \to X^{(k-1)}$ | 胞腔总数 |
| --- | --- | --- | --- |
| $S^n$（$n \ge 1$） | $e^0 \cup e^n$ | 常映射 $S^{n-1} \to \{e^0\}$ | $2$ |
| $\mathbb{RP}^n$ | $e^0 \cup e^1 \cup e^2 \cup \cdots \cup e^n$ | $2$-重覆盖映射 $S^{k-1} \to \mathbb{RP}^{k-1},\; x \mapsto [x]$ | $n+1$ |
| $\mathbb{CP}^n$ | $e^0 \cup e^2 \cup e^4 \cup \cdots \cup e^{2n}$ | 商映射（Hopf 映射）$S^{2k-1} \to \mathbb{CP}^{k-1},\; z \mapsto [z]$ | $n+1$ |
| $T^n = (S^1)^n$ | 各维 $k$ 有 $\binom{n}{k}$ 个 $k$-胞腔 | 乘积胞腔结构（如 $T^2$ 的 $e^2$ 沿 $aba^{-1}b^{-1}$ 贴附） | $2^n$ |

令 $n \to \infty$，取递增并集即得无穷维射影空间 $\mathbb{RP}^\infty = \bigcup_{n \ge 0} \mathbb{RP}^n$（每维恰有一个胞腔 $e^k$）与 $\mathbb{CP}^\infty = \bigcup_{n \ge 0} \mathbb{CP}^n$（每个偶维恰有一个胞腔 $e^{2k}$），它们将在第 4 节扮演最关键的分类空间。

### 2.2 胞腔链复形与度数公式

将 $(X^{(m)}, X^{(m-1)})$ 缩并 $(m-1)$-骨架为一点，商空间是一束 $m$-维球面的楔和：

$$X^{(m)} / X^{(m-1)} \cong \bigvee_{\alpha \in I_m} S_\alpha^m.$$

由于 $(X^{(m)}, X^{(m-1)})$ 是好对（good pair，即 $X^{(m-1)}$ 有开邻域形变收缩到自身），由切除定理得相对奇异同调

$$H_k(X^{(m)}, X^{(m-1)}; \mathbb{Z}) \cong \widetilde{H}_k\!\left(\bigvee_{\alpha \in I_m} S_\alpha^m; \mathbb{Z}\right) \cong \begin{cases} \bigoplus_{\alpha \in I_m} \mathbb{Z} \cdot e_\alpha^m, & k = m, \\ 0, & k \neq m. \end{cases}$$

由此定义**胞腔链群（cellular chain group）** $C_m^{\mathrm{CW}}(X) := H_m(X^{(m)}, X^{(m-1)}; \mathbb{Z})$，它是以 $X$ 的所有 $m$-胞腔为基的自由阿贝尔群。**胞腔边缘算子** $d_m^{\mathrm{CW}}\colon C_m^{\mathrm{CW}}(X) \to C_{m-1}^{\mathrm{CW}}(X)$ 定义为相邻偶对长正合列中连接同态 $\partial_m$ 与自然映射 $j_{m-1}$ 的复合：

$$d_m^{\mathrm{CW}}\colon H_m(X^{(m)}, X^{(m-1)}) \xrightarrow{\;\partial_m\;} H_{m-1}(X^{(m-1)}) \xrightarrow{\;j_{m-1}\;} H_{m-1}(X^{(m-1)}, X^{(m-2)}).$$

立即检验 $d_{m-1}^{\mathrm{CW}} \circ d_m^{\mathrm{CW}} = j_{m-2} \circ (\partial_{m-1} \circ j_{m-1}) \circ \partial_m = 0$，因为 $\partial_{m-1} \circ j_{m-1}$ 是偶对 $(X^{(m-1)}, X^{(m-2)})$ 同调长正合列中连续两步的复合，必为零！

**定理 2.1（胞腔同调同构与度数公式）**
1. 对任意 CW 复形 $X$ 及系数阿贝尔群 $A$，胞腔链复形 $(C_\bullet^{\mathrm{CW}}(X), d_\bullet^{\mathrm{CW}})$ 算出的同调与上同调自然同构于奇异同调与上同调：

$$H_m^{\mathrm{CW}}(X; A) \cong H_m(X; A), \qquad H^m_{\mathrm{CW}}(X; A) := H^m(\operatorname{Hom}(C_\bullet^{\mathrm{CW}}(X), A)) \cong H^m(X; A).$$

2. 对 $m \ge 1$，胞腔边缘算子由**胞腔度数公式（cellular boundary formula）**显式给出：

$$d_m^{\mathrm{CW}}(e_\alpha^m) = \sum_{\beta \in I_{m-1}} d_{\alpha\beta}\, e_\beta^{m-1},$$

其中整数 $d_{\alpha\beta} := \deg(\Delta_{\alpha\beta}) \in \mathbb{Z}$ 是下列球面自映射的 Brouwer 度数：

$$\Delta_{\alpha\beta}\colon S_\alpha^{m-1} = \partial D_\alpha^m \xrightarrow{\;\varphi_\alpha\;} X^{(m-1)} \xrightarrow{\;q_\beta\;} X^{(m-1)} \big/ \left(X^{(m-1)} \setminus e_\beta^{m-1}\right) \cong S_\beta^{m-1}.$$

**实战演练：$\mathbb{RP}^n$ 与 $\mathbb{CP}^n$ 的胞腔同调**。
- 对 $\mathbb{CP}^n$：由于只有偶维胞腔，$C_{2k+1}^{\mathrm{CW}}(\mathbb{CP}^n) = 0$，因此所有边缘算子 $d_m^{\mathrm{CW}}$ 自动全为零！立刻读出 $H_{2k}(\mathbb{CP}^n; \mathbb{Z}) \cong \mathbb{Z}$（$0 \le k \le n$），奇数维同调全为零。
- 对 $\mathbb{RP}^n$：贴附映射 $\varphi_k\colon S^{k-1} \to \mathbb{RP}^{k-1}$ 是二重覆盖。把 $\mathbb{RP}^{k-2} \subset \mathbb{RP}^{k-1}$ 缩为一点时，$\mathbb{RP}^{k-1}/\mathbb{RP}^{k-2} \cong S^{k-1}$，而 $S^{k-1}$ 的北半球与南半球分别同胚地映到此商球面，且两者相差一个对径映射 $a(x) = -x$。在 $S^{k-1} \subset \mathbb{R}^k$ 上对径映射是 $k$ 个坐标同时反号，行列式为 $(-1)^k$，故 $\deg(a) = (-1)^k$。利用局部度数求和定理，得

$$d_k^{\mathrm{CW}}(e^k) = \left(1 + (-1)^k\right) e^{k-1} = \begin{cases} 0, & k \text{ 为奇数}, \\ 2 e^{k-1}, & k \text{ 为偶数}. \end{cases}$$

检验低维情形：$k=1$ 时 $d_1 = 0$（$\mathbb{RP}^1 \cong S^1$）；$k=2$ 时 $d_2 = \times 2$（$\mathbb{RP}^2$ 给出 $H_1 = \mathbb{Z}_2, H_2 = 0$）；$k=3$ 时 $d_3 = 0$（$\mathbb{RP}^3 \cong \mathrm{SO}(3)$ 可定向，$H_3 = \mathbb{Z}, H_2 = 0, H_1 = \mathbb{Z}_2$），全部与几何完全吻合！

### 2.3 胞腔逼近与骨架截断的物理意义

CW 复形还有一个核心工具——**胞腔逼近定理（cellular approximation theorem）**：任意两个 CW 复形之间的连续映射 $f\colon X \to Y$ 都同伦于一个**胞腔映射（cellular map）** $g$，满足对所有 $m \ge 0$ 有 $g(X^{(m)}) \subset Y^{(m)}$。

作为直接推论，把 $S^k$ 映入 $X$ 总可以先把像压进 $X^{(k)}$ 里；把 $S^k \times [0,1]$（两个映射间的同伦）映入 $X$ 总可以压进 $X^{(k+1)}$ 里。因此，包含映射 $X^{(m)} \hookrightarrow X$ 在同伦群上诱导的同态

$$\pi_k(X^{(m)}) \longrightarrow \pi_k(X) \quad \text{对 } k \lt m \text{ 是同构，对 } k = m \text{ 是满射！}$$

**物理格点视角**：在格点规范场与物态分类中，时空流形 $M$（或空间晶格）被三角剖分成一个有限单纯复形（特殊的 CW 复形）。所谓“**逐层向 $m$-骨架截断**”正是障碍理论与对称性缺陷构造的几何内核：
- 先在 $0$-骨架（格点）上定义局部态或规范参数；
- 延拓到 $1$-骨架（连边）时赋予 $1$-form 规范场或对称性畴壁；
- 延拓到 $2$-骨架（面元）时检查曲率/通量平直性或 $2$-form 背景场；
- 依次推进到 $m$-骨架时，把映射或平凡化从胞腔边界 $\partial D^m = S^{m-1}$ 延拓到胞腔内部 $D^m$ 的唯一拓扑障碍恰好落在 $\pi_{m-1}(F)$ 中（经整合后成为上同调类 $H^m(M; \pi_{m-1}(F))$）。因为 $m$-骨架以上的胞腔绝不改变 $\pi_{k}$ 与 $H_k$（$k \lt m$），截断到 $m$-骨架就能干净地隔离 $m$ 维以下的全部拓扑自由度。

---

## 3. 高阶同伦群 $\pi_n(X, x_0)$、纤维化长正合列与 Hurewicz 定理

基本群 $\pi_1(X, x_0)$ 用一维圆周 $S^1$ 探测空间的“一维洞”，但对二维球面 $S^2$ 却完全失明（$\pi_1(S^2) = 0$）。用 $n$-维球面 $S^n$ 替代 $S^1$，就得到高阶同伦群。

### 3.1 定义与 Eckmann–Hilton 论证

固定带基点空间 $(X, x_0)$ 与 $n \ge 1$。记 $I^n = [0,1]^n$ 为 $n$-维单位超立方体，其边界 $\partial I^n$ 缩为一点后同胚于 $S^n$。定义第 $n$ 阶**同伦群（homotopy group）** 为相对同伦类集合：

$$\pi_n(X, x_0) := \left[ (I^n, \partial I^n),\, (X, x_0) \right] \cong \left[ (S^n, s_0),\, (X, x_0) \right].$$

沿第一个坐标 $t_1$ 拼接两个映射 $f, g\colon (I^n, \partial I^n) \to (X, x_0)$，定义群乘法 $+_1$：

$$(f +_1 g)(t_1, t_2, \dots, t_n) := \begin{cases} f(2t_1, t_2, \dots, t_n), & 0 \le t_1 \le \tfrac{1}{2}, \\ g(2t_1 - 1, t_2, \dots, t_n), & \tfrac{1}{2} \le t_1 \le 1. \end{cases}$$

与 $\pi_1$ 完全相同，常映射 $e = [c_{x_0}]$ 是单位元，反向映射 $\bar{f}(t_1, t_2, \dots, t_n) = f(1 - t_1, t_2, \dots, t_n)$ 给出逆元，且 $+_1$ 满足结合律。但与可以极度非阿贝尔的 $\pi_1$ 截然不同，所有高阶同伦群都是交换群：

**定理 3.1（高阶同伦群的阿贝尔性——Eckmann–Hilton 论证）**
对任意 $n \ge 2$，群 $\pi_n(X, x_0)$ 必为阿贝尔群。

**证明**：当 $n \ge 2$ 时，除了沿第一坐标拼接的运算 $+_1$，我们还可以沿第二坐标 $t_2$ 定义第二个二元运算 $+_2$：

$$(f +_2 g)(t_1, t_2, \dots, t_n) := \begin{cases} f(t_1, 2t_2, \dots, t_n), & 0 \le t_2 \le \tfrac{1}{2}, \\ g(t_1, 2t_2 - 1, \dots, t_n), & \tfrac{1}{2} \le t_2 \le 1. \end{cases}$$

**第一步（公共单位元）**：常映射的同伦类 $e = [c_{x_0}]$ 同时是 $+_1$ 与 $+_2$ 的双边单位元，即对任意 $f \in \pi_n(X, x_0)$ 有 $f +_1 e = e +_1 f = f$ 且 $f +_2 e = e +_2 f = f$。

**第二步（互换律，interchange law）**：把正方形 $[0,1]^2$（$(t_1, t_2)$ 平面）切成四个象限，左下放 $f$、右下放 $g$、左上放 $h$、右上放 $k$。先横向拼再纵向拼，与先纵向拼再横向拼得到**逐点完全相同的映射**：

$$(f +_1 g) +_2 (h +_1 k) = (f +_2 h) +_1 (g +_2 k).$$

**第三步（两运算重合且交换）**：在互换律中取 $g = e,\, h = e$，立得

$$f +_2 k = (f +_1 e) +_2 (e +_1 k) = (f +_2 e) +_1 (e +_2 k) = f +_1 k,$$

说明 $+_1$ 与 $+_2$ 其实是同一个运算（记作 $+$）。再在互换律中取 $f = e,\, k = e$，立得

$$g + h = (e +_1 g) +_2 (h +_1 e) = (e +_2 h) +_1 (g +_2 e) = h + g.$$

证毕。$\square$

这一纯代数论证的几何画面极其直观：在一维线段 $I^1$ 上，两个小区间只能左右排列、无法绕过彼此；而在 $n \ge 2$ 维立方体 $I^n$ 中，两个各自被常值区域 $x_0$ 包围的小超立方体可以在二维以上的空隙中相互“绕道”并交换位置，因此高阶同伦群天然交换！（顺带一提，同样的 Eckmann–Hilton 论证也说明任何拓扑群 $G$ 的基本群 $\pi_1(G, 1)$ 必为阿贝尔群，以及高维时空中的点状准粒子统计为何只能是玻色/费米而非任意子——二维空间里绕道路径会留下辫群拓扑记忆，三维以上则可解开！）

### 3.2 Serre 纤维化与同伦长正合列

不同于同调，高阶同伦群没有切除定理，因此极难直接分解计算。算高阶同伦群的第一把瑞士军刀，是纤维化的同伦长正合列。

称连续满射 $p\colon E \to B$ 为 **Serre 纤维化（Serre fibration）**，如果它对所有圆盘 $D^k$（等价地，对所有 CW 复形）满足**同伦提升性质（homotopy lifting property, HLP）**：给定任意同伦 $H\colon D^k \times [0,1] \to B$ 与初始提升 $\tilde{H}_0\colon D^k \times \{0\} \to E$（满足 $p \circ \tilde{H}_0 = H(\cdot, 0)$），必存在全局提升 $\tilde{H}\colon D^k \times [0,1] \to E$ 使得 $p \circ \tilde{H} = H$ 且 $\tilde{H}|_{D^k \times \{0\}} = \tilde{H}_0$。在[第 5 章](./05-fiber-bundles-connections-gauge.md)中研究的每一个局部平凡纤维丛（特别是一切主 $G$-丛与覆叠空间，底空间为 CW 复形或仿紧空间）都是 Serre 纤维化！

**定理 3.2（纤维化同伦长正合列）**
设 $p\colon E \to B$ 是 Serre 纤维化，取基点 $b_0 \in B$ 与 $x_0 \in F := p^{-1}(b_0)$（纤维），记包含映射 $i\colon F \hookrightarrow E$。则存在自然长正合列：

$$\cdots \longrightarrow \pi_n(F, x_0) \xrightarrow{\;i_*\;} \pi_n(E, x_0) \xrightarrow{\;p_*\;} \pi_n(B, b_0) \xrightarrow{\;\partial\;} \pi_{n-1}(F, x_0) \longrightarrow \cdots \longrightarrow \pi_1(B, b_0) \xrightarrow{\;\partial\;} \pi_0(F) \longrightarrow \pi_0(E) \longrightarrow \pi_0(B).$$

**连接同态 $\partial$ 的几何构造**：任取 $[f] \in \pi_n(B, b_0)$，把 $f\colon (I^n, \partial I^n) \to (B, b_0)$ 视为以 $t_n \in [0,1]$ 为时间的同伦 $I^{n-1} \times [0,1] \to B$。它在 $J^{n-1} := (\partial I^{n-1} \times [0,1]) \cup (I^{n-1} \times \{0\})$ 上恒取 $b_0$，故可取常值 $x_0$ 作为 $J^{n-1}$ 上的初始提升。因为 $(I^n, J^{n-1}) \cong (D^{n-1} \times [0,1], D^{n-1} \times \{0\})$，利用同伦提升性质得到提升 $\tilde{f}\colon I^n \to E$，满足 $p \circ \tilde{f} = f$ 且 $\tilde{f}(J^{n-1}) = \{x_0\}$。考察顶面 $I^{n-1} \times \{1\}$：对任意 $u \in I^{n-1}$，有 $p(\tilde{f}(u, 1)) = f(u, 1) = b_0$，故 $\tilde{f}(\cdot, 1)$ 落在纤维 $F$ 中，且在边界 $\partial I^{n-1} \times \{1\} \subset J^{n-1}$ 上恒取 $x_0$！于是 $\partial([f]) := [\tilde{f}|_{I^{n-1} \times \{1\}}] \in \pi_{n-1}(F, x_0)$ 良定义。

**立即推论（覆叠空间保持高阶同伦群）**：若 $p\colon \widetilde{X} \to X$ 是覆叠空间，其纤维 $F$ 离散，故 $\pi_k(F) = 0$（$k \ge 1$），长正合列立刻给出 $p_*\colon \pi_k(\widetilde{X}) \xrightarrow{\sim} \pi_k(X)$ 对所有 $k \ge 2$ 是同构！特别地，由万有覆叠 $\mathbb{R} \to S^1$ 与 $\mathbb{R}$ 的可缩性，立得

$$\pi_1(S^1) \cong \mathbb{Z}, \qquad \pi_k(S^1) = 0 \quad (k \ge 2).$$

**震撼实战：用 Hopf 纤维化算出 $\pi_2(S^2)$ 与 $\pi_3(S^2)$**。
回顾[第 5 章](./05-fiber-bundles-connections-gauge.md)的 **Hopf 纤维化** $S^1 \hookrightarrow S^3 \xrightarrow{p} S^2$（把 $S^3 \subset \mathbb{C}^2$ 映到 $\mathbb{CP}^1 \cong S^2$，即 $(z_1, z_2) \mapsto [z_1 : z_2]$）。先由胞腔逼近知道：对任意 $k \lt n$，把 $S^k$ 映到 $S^n = e^0 \cup e^n$ 总能压到 $0$-骨架 $\{e^0\}$ 上，因此

$$\pi_k(S^n) = 0 \qquad (k \lt n).$$

结合下节 Hurewicz 定理可知 $\pi_n(S^n) \cong H_n(S^n; \mathbb{Z}) \cong \mathbb{Z}$。现在把 $S^1 \hookrightarrow S^3 \to S^2$ 代入同伦长正合列：

**1.** 截出 $n = 2$ 一段：

$$0 = \pi_2(S^3) \longrightarrow \pi_2(S^2) \xrightarrow{\;\partial\;} \pi_1(S^1) \longrightarrow \pi_1(S^3) = 0 \implies \pi_2(S^2) \cong \pi_1(S^1) \cong \mathbb{Z}.$$

**2.** 截出 $n = 3$ 一段：

$$0 = \pi_3(S^1) \longrightarrow \pi_3(S^3) \xrightarrow{\;p_*\;} \pi_3(S^2) \longrightarrow \pi_2(S^1) = 0 \implies \pi_3(S^2) \cong \pi_3(S^3) \cong \mathbb{Z}!$$

**3.** 更一般地，对所有 $k \ge 3$，因 $\pi_k(S^1) = \pi_{k-1}(S^1) = 0$，长正合列一律给出 $\pi_k(S^3) \xrightarrow{\sim} \pi_k(S^2)$。

这是一个颠覆直觉的里程碑结果（Hopf, 1931）：虽然 $S^2$ 是二维流形、高维同调 $H_3(S^2; \mathbb{Z}) = 0$，但它的第三同伦群 $\pi_3(S^2) \cong \mathbb{Z}$ 竟然**非平凡**！其生成元正是 Hopf 映射 $p\colon S^3 \to S^2$ 自身（任意两根原像圆周 $p^{-1}(y_1), p^{-1}(y_2) \subset S^3$ 的环绕数恒为 $\pm 1$，不可能拉断缩到一点）。

### 3.3 Hurewicz 定理与 Whitehead 定理

如何把难以捉摸的同伦群 $\pi_n$ 与易于计算的同调群 $H_n$ 联系起来？取 $S^n$ 的定向基本类 $[S^n] \in H_n(S^n; \mathbb{Z}) \cong \mathbb{Z}$，对每个 $[f] \in \pi_n(X, x_0)$（代表映射 $f\colon (S^n, s_0) \to (X, x_0)$），定义 **Hurewicz 同态**：

$$h_n\colon \pi_n(X, x_0) \longrightarrow H_n(X; \mathbb{Z}), \qquad [f] \longmapsto f_*([S^n]).$$

若 $X$ 道路连通且对所有 $1 \le k \le n-1$ 有 $\pi_k(X, x_0) = 0$，则称 $X$ 是 **$(n-1)$-连通的**（$0$-连通 = 道路连通；$1$-连通 = 单连通）。

**定理 3.3（Hurewicz 定理）**
1. 当 $n = 1$ 且 $X$ 道路连通时，$h_1\colon \pi_1(X, x_0) \to H_1(X; \mathbb{Z})$ 是满同态，核为换位子群 $[\pi_1, \pi_1]$，即 $H_1(X; \mathbb{Z}) \cong \pi_1(X, x_0)^{\mathrm{ab}}$。
2. 当 $n \ge 2$ 且 $X$ 为 $(n-1)$-连通时，所有低维约化同调消失（$\widetilde{H}_k(X; \mathbb{Z}) = 0,\; k \lt n$），并且第一个可能非平凡的同伦群与同调群完全同构：

$$h_n\colon \pi_n(X, x_0) \xrightarrow{\;\sim\;} H_n(X; \mathbb{Z}),$$

此外高一阶的 $h_{n+1}\colon \pi_{n+1}(X, x_0) \to H_{n+1}(X; \mathbb{Z})$ 必为满同态。

由 Hurewicz 定理立得 $\pi_n(S^n) \cong H_n(S^n; \mathbb{Z}) \cong \mathbb{Z}$（因 $S^n$ 是 $(n-1)$-连通的），且球面楔和 $\bigvee_\alpha S^n_\alpha$（$n \ge 2$）满足 $\pi_n(\bigvee_\alpha S^n_\alpha) \cong H_n(\bigvee_\alpha S^n_\alpha; \mathbb{Z}) \cong \bigoplus_\alpha \mathbb{Z}$。

最后，同伦群究竟能在多大程度上决定空间本身的同伦型？称连续映射 $f\colon X \to Y$ 为**弱同伦等价（weak homotopy equivalence）**，如果它诱导 $\pi_0(X) \xrightarrow{\sim} \pi_0(Y)$ 双射，且对每个基点 $x_0 \in X$ 与所有 $k \ge 1$ 诱导群同构 $f_*\colon \pi_k(X, x_0) \xrightarrow{\sim} \pi_k(Y, f(x_0))$。

**定理 3.4（Whitehead 定理）**
若 $X$ 与 $Y$ 都是 CW 复形，且 $f\colon X \to Y$ 是弱同伦等价，则 $f$ 必是真正的**同伦等价（homotopy equivalence）**（即存在 $g\colon Y \to X$ 使得 $g \circ f \simeq \mathrm{id}_X$ 且 $f \circ g \simeq \mathrm{id}_Y$）。

务必警惕两点：（1）必须存在一个**映射** $f\colon X \to Y$ 诱导全部同构；仅仅两空间的各阶同伦群抽象同构并不足够（例如 $S^2 \times \mathbb{RP}^3$ 与 $\mathbb{RP}^2 \times S^3$ 拥有完全相同的各阶同伦群，却不同伦等价！）；（2）CW 复形条件不可省略（华沙圆圈 Warsaw circle 全部同伦群为零，但不可缩）。

---

## 4. 分类空间 $BG = K(G, 1)$：主丛、群上同调与背景规范场

在[第 5 章](./05-fiber-bundles-connections-gauge.md)里，我们看到主 $G$-丛是规范场的几何载体；在[抽象代数第 9 章](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)里，我们又从纯代数的 $\operatorname{Ext}^n_{\mathbb{Z}[G]}(\mathbb{Z}, M)$ 定义了群上同调。分类空间 $BG$ 把这两个世界彻底缝合在一起。

### 4.1 通用主 $G$-丛与同伦群计算

设 $G$ 为拓扑群（特别关注离散群 $G$ 与李群 $U(1)$）。一个**通用主 $G$-丛（universal principal $G$-bundle）** 是一个主 $G$-丛

$$G \hookrightarrow EG \xrightarrow{\;\pi\;} BG,$$

其中总空间 $EG$ 是**可缩（contractible）**（至少弱可缩，$\pi_k(EG) = 0$ 对所有 $k \ge 0$）的自由右 $G$-空间，而底空间 $BG := EG / G$ 称为群 $G$ 的**分类空间（classifying space）**。

将 $G \hookrightarrow EG \to BG$ 代入定理 3.2 的纤维化同伦长正合列，因为 $\pi_k(EG) = \pi_{k-1}(EG) = 0$，我们立刻得到对所有 $k \ge 1$ 的移位同构：

$$0 = \pi_k(EG) \longrightarrow \pi_k(BG) \xrightarrow{\;\partial,\;\sim\;} \pi_{k-1}(G) \longrightarrow \pi_{k-1}(EG) = 0 \implies \pi_k(BG) \cong \pi_{k-1}(G).$$

这一行短小精悍的等式产生两类截然不同却同样辉煌的结论：
- **当 $G$ 为离散群**：$\pi_0(G) = G$，而对所有 $m \ge 1$ 有 $\pi_m(G) = 0$。于是

$$\pi_1(BG) \cong G, \qquad \pi_k(BG) = 0 \quad (k \neq 1).$$

也就是说，**离散群的分类空间 $BG$ 恰好是仅在一阶有非平凡同伦群的 Eilenberg–MacLane 空间 $K(G, 1)$**（又称非球面空间 aspherical space）！
- **当 $G = U(1) \cong S^1$**：由于 $\pi_1(U(1)) = \mathbb{Z}$ 且其他阶同伦群皆为零，于是

$$\pi_2(BU(1)) \cong \pi_1(U(1)) \cong \mathbb{Z}, \qquad \pi_k(BU(1)) = 0 \quad (k \neq 2).$$

这意味着 **$BU(1)$ 竟然就是二阶 Eilenberg–MacLane 空间 $K(\mathbb{Z}, 2)$**！

### 4.2 三个黄金实例

**实例 1：$B\mathbb{Z} \simeq S^1$**。
取 $E\mathbb{Z} = \mathbb{R}$（可缩），$\mathbb{Z}$ 以整数平移 $x \mapsto x + n$ 自由作用在 $\mathbb{R}$ 上，商空间即 $B\mathbb{Z} = \mathbb{R}/\mathbb{Z} \cong S^1$。

**实例 2：$B\mathbb{Z}_2 \simeq \mathbb{RP}^\infty$**。
取无穷维球面 $S^\infty := \bigcup_{n=0}^{\infty} S^n \subset \mathbb{R}^\infty$（有限支撑单位向量空间）。**为何 $S^\infty$ 可缩**？构造两步线性同伦：第一步把恒等映射 $\mathrm{id}$ 线性同伦到右移算子 $T(x_1, x_2, \dots) = (0, x_1, x_2, \dots)$：

$$H_1(x, t) = \frac{(1-t)x + t\,T(x)}{\lVert (1-t)x + t\,T(x) \rVert}.$$

检查分母永不为零：若 $(1-t)x + t\,T(x) = 0$（$t \in (0,1)$），则 $x_1 = 0 \implies x_2 = -\frac{1-t}{t} x_1 = 0 \implies \cdots \implies x = 0$，与 $\lVert x \rVert = 1$ 矛盾！第二步把 $T(x)$（第一分量恒为 $0$）线性同伦到常向量 $e_1 = (1, 0, 0, \dots)$：

$$H_2(x, t) = \frac{(1-t)T(x) + t\,e_1}{\lVert (1-t)T(x) + t\,e_1 \rVert},$$

分母中 $T(x)$ 与 $e_1$ 正交故同样永不为零！因此 $S^\infty$ 可缩。$\mathbb{Z}_2 = \{\pm 1\}$ 以对径映射 $x \mapsto -x$ 自由作用在 $S^\infty$ 上，商空间给出 $B\mathbb{Z}_2 = S^\infty / \mathbb{Z}_2 = \mathbb{RP}^\infty$。

用第 2.2 节的胞腔链复形立刻算 $\mathbb{RP}^\infty$ 的 $\mathbb{Z}_2$-系数上同调：每个维数 $k \ge 0$ 有唯一的胞腔生成元 $e^k$，故 $C^k_{\mathrm{CW}}(\mathbb{RP}^\infty; \mathbb{Z}_2) \cong \mathbb{Z}_2$；上边缘算子 $\delta^k$ 是 $d_{k+1}^{\mathrm{CW}} = \times(1 + (-1)^{k+1})$ 的对偶，模 $2$ 后**恒等于零**！因此对一切 $k \ge 0$ 有 $H^k(\mathbb{RP}^\infty; \mathbb{Z}_2) \cong \mathbb{Z}_2$。进一步由 $\mathbb{RP}^n$ 上的 Poincaré 对偶（$H^k(\mathbb{RP}^n; \mathbb{Z}_2)$ 与 $H^{n-k}(\mathbb{RP}^n; \mathbb{Z}_2)$ 的杯积配对非退化）取 $n \to \infty$ 极限，得到多项式环结构：

$$H^*(\mathbb{RP}^\infty; \mathbb{Z}_2) \cong \mathbb{Z}_2[x], \qquad \deg x = 1.$$

**实例 3：$BU(1) \simeq \mathbb{CP}^\infty$**。
把无穷维球面视为 $S^\infty \subset \mathbb{C}^\infty$（同上可缩），$U(1)$ 以标量乘法 $z \mapsto e^{i\theta} z$ 自由作用其上，商空间即 $BU(1) = S^\infty / U(1) = \mathbb{CP}^\infty$。因为 $\mathbb{CP}^\infty$ 只有偶维胞腔 $e^0, e^2, e^4, \dots$，胞腔上边缘全为零，立即得 $H^{2k}(\mathbb{CP}^\infty; \mathbb{Z}) \cong \mathbb{Z}$、$H^{2k+1}(\mathbb{CP}^\infty; \mathbb{Z}) = 0$。同理由 $\mathbb{CP}^n$ 的 Poincaré 对偶取极限，得到以万有第一陈类 $c_1$ 生成的多项式环：

$$H^*(\mathbb{CP}^\infty; \mathbb{Z}) \cong \mathbb{Z}[c_1], \qquad \deg c_1 = 2.$$

### 4.3 拓扑上同调 = 群上同调，以及主丛分类定理

现在我们严格证明拓扑与代数最美妙的桥梁之一：

**定理 4.1（分类空间上同调即群上同调）**
设 $G$ 为离散群，$M$ 为平凡 $G$-模（即任意阿贝尔群）。则对所有 $n \ge 0$，存在自然同构

$$H^n(BG; M) \cong H^n_{\mathrm{grp}}(G, M) = \operatorname{Ext}^n_{\mathbb{Z}[G]}(\mathbb{Z}, M).$$

**证明**：取 $EG$ 为具有自由胞腔右 $G$-作用的可缩 CW 复形（例如标准的 **Bar / Milnor 单纯模型**：$EG$ 的 $n$-单纯形是有序 $(n+1)$-元组 $(g_0, g_1, \dots, g_n) \in G^{n+1}$，边缘算子删去第 $i$ 个分量，$G$ 沿对角线自由作用 $(g_0, \dots, g_n) \cdot h = (g_0 h, \dots, g_n h)$）。

**第一步**：因为 $EG$ 可缩，其增广胞腔/单纯链复形在所有维数上均无同调，故为正合列：

$$\cdots \longrightarrow C_2(EG) \xrightarrow{\;\partial_2\;} C_1(EG) \xrightarrow{\;\partial_1\;} C_0(EG) \xrightarrow{\;\varepsilon\;} \mathbb{Z} \longrightarrow 0.$$

**第二步**：因为 $G$ 自由地置换 $EG$ 的所有 $n$-胞腔，把每一条 $G$-轨道选一个代表元后，$C_n(EG)$ 作为群环 $\mathbb{Z}[G]$-模恰好是**自由 $\mathbb{Z}[G]$-模**！在 Bar 模型里，每条轨道恰有一个首项为 $1$ 的代表元 $(1, g_1, g_1 g_2, \dots, g_1 \cdots g_n)$，这与[抽象代数第 9 章](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)中介绍的非齐次 Bar 消解基元 $[g_1 \mid g_2 \mid \cdots \mid g_n]$ 一字不差地重合！因此 $C_\bullet(EG) \to \mathbb{Z}$ 正是平凡模 $\mathbb{Z}$ 的一个自由（从而投射）$\mathbb{Z}[G]$-消解。

**第三步**：商空间 $BG = EG/G$ 的 $n$-胞腔正是 $EG$ 的 $n$-胞腔的 $G$-轨道，即 $C_n(BG) \cong C_n(EG) \otimes_{\mathbb{Z}[G]} \mathbb{Z}$。由张量-Hom 伴随（对平凡 $G$-模 $M$），$BG$ 上的胞腔上链复形与 $\mathbb{Z}[G]$-等变上链复形完全同构：

$$C^n(BG; M) = \operatorname{Hom}_{\mathbb{Z}}(C_n(BG), M) \cong \operatorname{Hom}_{\mathbb{Z}[G]}(C_n(EG), M).$$

两边取第 $n$ 阶上同调，左边按定义是拓扑上同调 $H^n(BG; M)$，右边按定义正是群上同调 $\operatorname{Ext}^n_{\mathbb{Z}[G]}(\mathbb{Z}, M) = H^n_{\mathrm{grp}}(G, M)$！证毕。$\square$

（注：若 $M$ 是非平凡 $G$-模，则只需把左边换成以 $M$ 为局部系数系统的扭曲上同调 $H^n(BG; M_{\mathrm{loc}})$，证明完全照搬！）

接下来是分类空间得名的根本定理：

**定理 4.2（主 $G$-丛分类定理）**
对任意 CW 复形（更一般地，仿紧空间）$X$ 及拓扑群 $G$，拉回通用主丛 $EG \to BG$ 诱导从同伦类集合到 $X$ 上主 $G$-丛同构类集合的自然双射：

$$\Psi\colon [X, BG] \xrightarrow{\;\sim\;} \operatorname{Prin}_G(X), \qquad [f] \longmapsto [f^*(EG)].$$

**证明思路**：（1）同伦映射拉回同构的主丛（由丛同伦不变性），故 $\Psi$ 良定义。（2）给定任意主 $G$-丛 $P \to X$，构造相伴纤维丛 $P \times_G EG \to X$，其纤维为可缩空间 $EG$。由于对所有 $k \ge 0$ 有 $\pi_k(EG) = 0$，在 $X$ 的 CW 骨架上逐维延拓截面不存在任何拓扑障碍，故必存在全局截面 $s\colon X \to P \times_G EG$，且任意两个截面之间都存在垂向同伦（把截面构造用到 $X \times [0,1]$ 上，两端固定）。而 $P \times_G EG \to X$ 的一个截面典范等价于一个 $G$-等变映射 $\tilde{f}\colon P \to EG$，它在商空间上诱导分类映射 $f\colon X = P/G \to EG/G = BG$，且满足 $f^*(EG) \cong P$。由此既得满射性，又得单射性。$\square$

**物理翻译（背景 $1$-form 规范场）**：
当 $G$ 为离散群时，一个主 $G$-丛 $P \to X$ 唯一地对应于一个**平直背景 $G$-规范场**（即 $0$-form 全局对称性 $G$ 耦合的背景 $1$-form 规范场 $A$）：它在每条闭路 $\gamma$ 上的和乐（Wilson 线）给出一个群同态 $\rho\colon \pi_1(X, x_0) \to G$（相差共轭等价，对应基点处规范变换）。当 $G$ 为**离散阿贝尔群**时，共轭作用平凡，且每个同态 $\pi_1(X) \to G$ 都唯一通过阿贝尔化 $H_1(X; \mathbb{Z}) = \pi_1(X)^{\mathrm{ab}}$ 分解，连同万有系数定理立得：

$$\operatorname{Prin}_G(X) \cong [X, BG] \cong \operatorname{Hom}(\pi_1(X), G) \cong \operatorname{Hom}(H_1(X; \mathbb{Z}), G) \cong H^1(X; G).$$

例如 $G = U(1)$ 时，主 $U(1)$-丛（复线丛）的等价类为 $[X, BU(1)] = [X, \mathbb{CP}^\infty] \cong H^2(X; \mathbb{Z})$，其不变量正是第一陈类 $c_1(L) = f^*(c_1)$——这已经悄然预告了下一节的普遍定理！

---

## 5. Eilenberg–MacLane 空间 $K(G, q)$ 与上同调的可表性

把 $BG = K(G, 1)$ 与 $BU(1) = K(\mathbb{Z}, 2)$ 推广到任意阶数 $q$，我们就拿到了代数拓扑里最纯粹的“单频积木”——Eilenberg–MacLane 空间。

### 5.1 定义、存在性与唯一性

**定义 5.1**：设 $q \ge 1$ 为正整数，$G$ 为群（当 $q \ge 2$ 时，由定理 3.1 必须要求 $G$ 为**阿贝尔群**）。一个道路连通 CW 复形 $K(G, q)$ 称为类型为 $(G, q)$ 的 **Eilenberg–MacLane 空间**，如果它只在第 $q$ 阶有唯一的非平凡同伦群：

$$\pi_k(K(G, q)) \cong \begin{cases} G, & k = q, \\ 0, & k \neq q. \end{cases}$$

（约定 $q = 0$ 时，$K(G, 0) := G$ 为赋予离散拓扑的空间，其 $\pi_0 = G$ 且高阶同伦群皆为零。）

**定理 5.2（存在性与弱同伦唯一性）**
对任意群 $G$（$q \ge 2$ 时阿贝尔），CW 模型 $K(G, q)$ 存在，且在同伦等价意义下唯一。

**存在性构造（逐维杀同伦群）**：
1. 取 $G$ 的一个生成元与关系表示：若 $q = 1$，取群表示 $G = \langle \{g_\alpha\} \mid \{r_\beta\} \rangle$；若 $q \ge 2$，取自由阿贝尔消解 $\bigoplus_\beta \mathbb{Z} \to \bigoplus_\alpha \mathbb{Z} \to G \to 0$。
2. 先构造 $q$-球面的楔和 $X_q := \bigvee_\alpha S^q_\alpha$。当 $q = 1$ 时 $\pi_1(X_1)$ 是以 $\{g_\alpha\}$ 生成的自由群；当 $q \ge 2$ 时由 Hurewicz 定理知 $\pi_q(X_q) \cong H_q(X_q; \mathbb{Z}) \cong \bigoplus_\alpha \mathbb{Z}$，且 $\pi_k(X_q) = 0$（$k \lt q$）。
3. 对每个关系 $r_\beta$，取代表映射 $\varphi_\beta\colon S^q \to X_q$，粘上 $(q+1)$-胞腔 $D^{q+1}_\beta$ 得到 $X_{q+1}$。此时所有关系被杀掉，故 $\pi_q(X_{q+1}) \cong G$，且低阶同伦群仍全为零。
4. 归纳杀掉高阶同伦群：假定已构造 $X_k$（$k \ge q+1$）使得 $\pi_q(X_k) \cong G$ 且对所有 $q \lt j \lt k$ 有 $\pi_j(X_k) = 0$。对 $\pi_k(X_k)$ 的每一组生成元，粘上 $(k+1)$-胞腔 $D^{k+1}$ 即可杀死 $\pi_k$，而粘附 $(k+1)$-胞腔绝不改变第 $\le k-1$ 阶的同伦群！最后取递增并集 $X := \bigcup_{k \ge q} X_k$ 并赋予弱拓扑，由紧集 $S^m$ 的像必落入某个有限 $X_k$ 中，即得 $\pi_q(X) \cong G$ 且其他阶同伦群全为零。

（注：另一种优雅构造是**迭代 Bar 构造**：对阿贝尔群 $G$，利用对称性可把 $BG$ 做成拓扑/单纯阿贝尔群，从而反复施加分类空间函子得到 $K(G, q) = B^q G := B(B^{q-1} G)$。）

**唯一性证明（障碍理论 + Whitehead 定理）**：设 $X, Y$ 是两个同为 $K(G, q)$ 的 CW 复形，给定群同构 $\phi\colon \pi_q(X) \xrightarrow{\sim} \pi_q(Y)$。先用上述构造把 $X$ 换成 $(q-1)$-骨架仅含单个基点的 CW 复形（更一般地，因为 $Y$ 是 $(q-1)$-连通的，总能把 $X^{(q-1)}$ 映到 $y_0$）。在 $q$-骨架与 $(q+1)$-骨架上定义 $f\colon X^{(q+1)} \to Y$ 使其在 $\pi_q$ 上诱导同态 $\phi$。现在逐维延拓到 $X^{(k)}$（$k \ge q+2$）：要将 $f$ 从每个 $k$-胞腔的边界 $\partial D^k = S^{k-1}$ 延拓到圆盘 $D^k$，障碍恰好是 $[f|_{\partial D^k}] \in \pi_{k-1}(Y)$；但 $k - 1 \ge q + 1 \gt q$，所以 $\pi_{k-1}(Y) = 0$！延拓毫无阻碍地直达整个 $X$。所得映射 $f\colon X \to Y$ 在 $\pi_q$ 上诱导同构 $\phi$，在所有 $k \neq q$ 上诱导 $0 \xrightarrow{\sim} 0$，故是弱同伦等价。由 Whitehead 定理（定理 3.4），$f$ 是真正的同伦等价！$\square$

### 5.2 基本同伦关系：环路空间与去环路（Delooping）

对任意带基点空间 $(Y, y_0)$，定义**路径空间（path space）** 与**基于基点的环路空间（based loop space）**：

$$PY := \left\{ \gamma\colon [0,1] \to Y \mid \gamma(0) = y_0 \right\}, \qquad \Omega Y := \left\{ \gamma \in PY \mid \gamma(1) = y_0 \right\}.$$

端点求值映射 $\mathrm{ev}_1\colon PY \to Y,\; \gamma \mapsto \gamma(1)$ 是一个 Serre 纤维化（纤维恰好是 $\Omega Y$），且 $PY$ 沿着路径回缩 $H(\gamma, s)(t) = \gamma((1-s)t)$ 显然可缩！将**路径-环路纤维化** $\Omega Y \hookrightarrow PY \xrightarrow{\mathrm{ev}_1} Y$ 代入同伦长正合列，立得对所有 $k \ge 0$ 的同构：

$$0 = \pi_{k+1}(PY) \longrightarrow \pi_{k+1}(Y) \xrightarrow{\;\partial,\;\sim\;} \pi_k(\Omega Y) \longrightarrow \pi_k(PY) = 0 \implies \pi_k(\Omega Y) \cong \pi_{k+1}(Y).$$

取 $Y = K(G, q)$（$q \ge 1$），立即看出 $\pi_k(\Omega K(G, q)) \cong \pi_{k+1}(K(G, q))$ 仅在 $k = q - 1$ 处等于 $G$，其余全为零！由于 Milnor 证明了 CW 复形的环路空间具有 CW 复形的同伦型，由唯一性定理立得：

$$\Omega K(G, q) \simeq K(G, q-1) \qquad (q \ge 1).$$

反向读这一式子意义深远：$K(G, q) = B^q G$ 正是把离散群 $G = K(G, 0)$ 一步步“**去环路（delooping）**” $q$ 次建造出来的空间塔：

$$G = K(G, 0) \;\xleftarrow{\;\Omega\;}\; BG = K(G, 1) \;\xleftarrow{\;\Omega\;}\; B^2 G = K(G, 2) \;\xleftarrow{\;\Omega\;}\; \cdots \;\xleftarrow{\;\Omega\;}\; B^q G = K(G, q) \;\xleftarrow{\;\Omega\;}\; \cdots$$

### 5.3 上同调的可表性定理

现在考察 $K(G, q)$ 自身的第 $q$ 阶上同调。因 $K(G, q)$ 是 $(q-1)$-连通的，由 Hurewicz 定理（定理 3.3）：
- 若 $q \ge 2$，有 $H_q(K(G, q); \mathbb{Z}) \cong \pi_q(K(G, q)) \cong G$ 且 $H_{q-1}(K(G, q); \mathbb{Z}) = 0$；
- 若 $q = 1$（且 $G$ 阿贝尔），有 $H_1(K(G, 1); \mathbb{Z}) \cong G^{\mathrm{ab}} = G$ 且 $H_0(K(G, 1); \mathbb{Z}) = \mathbb{Z}$ 是自由阿贝尔群。

两种情形下均有 $\operatorname{Ext}^1_{\mathbb{Z}}(H_{q-1}(K(G, q); \mathbb{Z}), G) = 0$！于是万有系数定理（UCT）无余项地给出

$$H^q(K(G, q); G) \cong \operatorname{Hom}_{\mathbb{Z}}(H_q(K(G, q); \mathbb{Z}), G) \cong \operatorname{Hom}_{\mathbb{Z}}(G, G).$$

定义**万有基本类（fundamental / universal class）** $\iota_q \in H^q(K(G, q); G)$ 为对应于恒等同态 $\mathrm{id}_G \in \operatorname{Hom}(G, G)$ 的那个唯一上同调类。

**定理 5.3（上同调的可表性 / Brown Representability 特例）**
设 $G$ 为阿贝尔群，$q \ge 1$。对任意 CW 复形 $X$，拉回万有基本类 $\iota_q$ 诱导自然双射：

$$\Phi\colon \left[ X, K(G, q) \right] \xrightarrow{\;\sim\;} H^q(X; G), \qquad [f] \longmapsto f^*(\iota_q).$$

（注：这里 $[X, K(G, q)]$ 表示自由同伦类；对连通 CW 复形与 $q \ge 1$、$G$ 阿贝尔，$\pi_1(K(G, q))$ 在 $\pi_q(K(G, q))$ 上的作用平凡，故自由同伦类与带基点同伦类自然等同。若 $q = 0$，则 $[X, K(G, 0)] = \operatorname{Map}(\pi_0(X), G) \cong H^0(X; G)$ 同样成立！）

**证明思路（两种相得益彰的视角）**：
- **视角一（Brown 可表性公理）**：把 $F(X) := H^q(X; G)$ 视为带基点连通 CW 复形范畴上的反变函子，它满足**楔和公理**（$H^q(\bigvee_\alpha X_\alpha; G) \cong \prod_\alpha H^q(X_\alpha; G)$）与 **Mayer–Vietoris 公理**，且在球面上 $F(S^k) = H^q(S^k; G)$ 仅在 $k = q$ 处为 $G$、其余为零；由 Brown 可表性定理必存在满足 $\pi_k(Y) \cong F(S^k)$ 的代表空间 $Y \simeq K(G, q)$ 使得 $[X, Y] \cong F(X)$。
- **视角二（胞腔上链 / 单纯模型直接构造）**：对给定 $X$，一个胞腔 $q$-上循环 $a \in Z^q_{\mathrm{CW}}(X; G)$ 给每个 $q$-胞腔 $e_\alpha^q$ 赋予一个元素 $a(e_\alpha^q) \in G$，从而把 $X^{(q)} / X^{(q-1)} = \bigvee_\alpha S_\alpha^q$ 映入 $K(G, q)$（第 $\alpha$ 个球面映成 $a(e_\alpha^q) \in \pi_q(K(G, q))$）；上循环条件 $\delta a = 0$ 恰好保证该映射在每个 $(q+1)$-胞腔的边界上零伦，从而可延拓到 $X^{(q+1)}$；再往上延拓到 $X^{(k)}$（$k \ge q+2$）的障碍全部落在 $\pi_{k-1}(K(G, q)) = 0$ 中，自动畅通无阻！同样地，两个映射之间存在同伦当且仅当对应的 $q$-上循环相差一个 $q$-上边缘 $\delta \lambda$。下面的单纯集模型更是把这个构造变成了一步到位的“字面等式”！

### 5.4 单纯集模型与物理翻译：背景 $q$-form 规范场

为了在格点模型和离散时空三角剖分上直接做运算，我们写出 $K(G, q)$ 最直观、最具操作性的**单纯集模型（simplicial set model）** $K(G, q)_\bullet$：

对每个非负整数 $k \ge 0$，规定 $K(G, q)_\bullet$ 的 $k$-单纯形集合为标准 $k$-单纯形 $\Delta^k$ 上取 $G$ 值的全部**单纯 $q$-上循环**：

$$K(G, q)_k := Z^q(\Delta^k; G) = \left\{ A \in C^q(\Delta^k; G) \mid \mathrm{d}A = 0 \right\},$$

其面映射（face maps）与退化映射（degeneracy maps）由标准单纯映射 $\Delta^{k-1} \to \Delta^k$ 与 $\Delta^{k+1} \to \Delta^k$ 的上链拉回给出。逐维检查这个模型：
- 当 $k \lt q$ 时，$C^q(\Delta^k; G) = 0$，故 $K(G, q)_k = \{0\}$ 只有一个点（所有低维骨架全退化为基点！）；
- 当 $k = q$ 时，$\Delta^q$ 恰有一个 $q$-面，且 $\mathrm{d}A = 0$ 自动满足，故 $K(G, q)_q = G$；
- 当 $k = q + 1$ 时，$A \in Z^q(\Delta^{q+1}; G)$ 给 $\Delta^{q+1}$ 的 $q+2$ 个 $q$-维侧面各赋一个群元，且满足交错和（平直性约束）$\sum_{i=0}^{q+1} (-1)^i A(0, \dots, \hat{i}, \dots, q+1) = 0$；
- 特别地，当 $q = 1$ 时，一个 $k$-单纯形 $A \in Z^1(\Delta^k; G)$ 被连续边上的赋值 $g_i := A(i-1, i)$（$i = 1, \dots, k$）唯一确定（因为平直条件 $\mathrm{d}A = 0$ 强制 $A(i, j) = g_{i+1} + \cdots + g_j$），恰好完美还原第 4.3 节的 Bar 构造 $BG$！

现在把几何实现 $\lvert K(G, q)_\bullet \rvert$ 拿来和任意三角剖分的时空流形（有序单纯复形）$X$ 配对，奇迹立刻显现：

**1. 映射 = 平直背景 $q$-form 规范场**：一个单纯映射 $A\colon X \to K(G, q)_\bullet$ 等价于给 $X$ 的每个 $q$-单纯形 $\sigma^q$ 赋予一个群元 $A(\sigma^q) \in G$，使得在每个 $(q+1)$-单纯形上都满足无通量/平直条件 $\mathrm{d}A = 0$。换言之，

$$\operatorname{Hom}_{\mathrm{sSet}}(X, K(G, q)_\bullet) = Z^q(X; G)!$$

在广义对称性物理中（见[凝聚态第 16 章](../../condensed-matter/docs/16-generalized-symmetries-statistics-classification.md)），一个 $(q-1)$-form 全局对称性 $G$ 耦合的正是**背景 $q$-form 规范场** $A \in Z^q(X; G)$（$q=1$ 对应普通 $0$-form 对称性的 $1$-form 规范场；$q=2$ 对应 $1$-form 对称性的 $2$-form 规范场 $B \in Z^2(X; G)$）。

**2. 单纯同伦 = 规范变换**：两个背景场 $A_0, A_1\colon X \to K(G, q)_\bullet$ 之间的一个单纯同伦 $H\colon X \times \Delta^1 \to K(G, q)_\bullet$，就是棱柱 $X \times \Delta^1$ 上的一个 $q$-上循环，它在两端 $X \times \{0\}$ 与 $X \times \{1\}$ 分别限制为 $A_0$ 和 $A_1$。把 $H$ 沿时间方向 $\Delta^1$ 积分（在棱柱的 $(q-1)$-面 $\sigma^{q-1} \times \Delta^1$ 上求值）得到一个 $(q-1)$-上链 $s \in C^{q-1}(X; G)$，而棱柱上的平直条件 $\mathrm{d}H = 0$ 逐项写出来正是

$$A_1 - A_0 = \mathrm{d}s!$$

这**字面上就是 $(q-1)$-form 规范变换**！于是单纯同伦类集合 $[X, K(G, q)] = Z^q(X; G) / B^q(X; G) = H^q(X; G)$ 一目了然。

**3. $K(G, q)$ 的上循环 = 拓扑响应作用量**：取 $K(G, q)_\bullet$ 上的任意 $n$-上循环 $\omega \in Z^n(K(G, q)_\bullet; \mathbb{R}/\mathbb{Z})$（它本质上是给任意满足 $\mathrm{d}A = 0$ 的局部 $q$-上循环配置在 $\Delta^n$ 上赋予一个 $U(1)$ 相位的普适公式）。对任意闭定向 $n$-维时空流形 $M^n$ 与任意背景场 $A\colon M^n \to K(G, q)$，拉回 $A^*\omega \in Z^n(M^n; \mathbb{R}/\mathbb{Z})$ 就自动定义一个规范不变的拓扑配分函数（Dijkgraaf–Witten / 高阶 SPT 响应作用量）：

$$Z[M^n, A] = \exp\!\left( 2\pi i \int_{M^n} A^*\omega \right) = \exp\!\left( 2\pi i\, \langle A^*[\omega],\, [M^n] \rangle \right) \in U(1)!$$

由上同调同伦不变性，规范变换 $A \mapsto A + \mathrm{d}s$ 只改变 $A^*\omega$ 一个上边缘，因此在闭流形 $M^n$ 上积分严格不变；而把 $\omega$ 改换一个上边缘 $\omega + \mathrm{d}\nu$ 也不改变闭流形上的响应（在有边界流形上则对应 $(n-1)$-维边界上的局域反项）。因此，上同调群 $H^n(K(G, q); U(1))$ 天然分类 $n$-维时空中的 $(q-1)$-form 群上同调 SPT 相，以及通过反常流入（anomaly inflow）分类 $(n-1)$-维时空中的 $(q-1)$-form 't Hooft 反常！

---

## 6. 实战计算 $H^*(K(G, q), U(1))$：高阶杯积、Pontryagin 平方与二次型

物理上最关键的情形之一是 $q = 2$、$n = 4$：即 $(3+1)$D 时空的 $1$-form 对称性 SPT 响应，或等价地 $(2+1)$D 拓扑序（如任意子系统）中 $1$-form 对称性的 't Hooft 反常，它们全部由群 **$H^4(K(G, 2); U(1))$** 分类！如果只凭朴素的杯积 $B \cup B$，我们会漏掉最精妙的模 $2$ 到模 $4$ 提升——要想算准它，必须请出 Steenrod 高阶杯积与 Pontryagin 平方。

### 6.1 单纯杯积与 Steenrod 高阶杯积 $\cup_1, \cup_2$

设 $X$ 为顶点数有序的单纯复形（每个 $m$-单纯形记为顶点递增序列 $(0, 1, \dots, m)$），系数取交换环 $R$（主要取 $\mathbb{Z}$ 或 $\mathbb{Z}_N$）。回忆标准上边缘算子与**杯积（cup product）**：对 $a \in C^p(X; R)$ 与 $b \in C^q(X; R)$，

$$(\mathrm{d}a)(0, 1, \dots, p+1) = \sum_{i=0}^{p+1} (-1)^i\, a(0, \dots, \hat{i}, \dots, p+1),$$

$$(a \cup b)(0, 1, \dots, p+q) = a(0, 1, \dots, p)\, b(p, p+1, \dots, p+q).$$

杯积满足分次 Leibniz 法则 $\mathrm{d}(a \cup b) = \mathrm{d}a \cup b + (-1)^p a \cup \mathrm{d}b$。在**上同调层**上，杯积是分次交换的：$[a] \cup [b] = (-1)^{pq} [b] \cup [a]$。但在**上链层**上，$a \cup b$ 与 $(-1)^{pq} b \cup a$ 并不逐单纯形相等！Steenrod（1947）构造了一列**高阶杯积（higher cup products）** $\cup_k\colon C^p \times C^q \to C^{p+q-k}$（$\cup_0 = \cup$），用来在链层显式见证这种交换性。

最核心的是 **$\cup_1$-积** $a \cup_1 b \in C^{p+q-1}(X; R)$，其组合公式把 $b$ 占用的连续 $q$-单纯形 $(j, j+1, \dots, j+q)$ 镶嵌进 $a$ 的两端之间：

$$(a \cup_1 b)(0, 1, \dots, p+q-1) := \sum_{j=0}^{p-1} (-1)^{(p-j)(q+1) + p + q + 1}\, a(0, \dots, j, j+q, \dots, p+q-1)\, b(j, j+1, \dots, j+q).$$

（当 $p = 0$ 时约定 $a \cup_1 b = 0$。）例如当 $p = 1, q = 1$ 时仅有一项 $j = 0$，符号为 $(-1)^{1\cdot 2 + 3} = -1$，故 $(a \cup_1 b)(0,1) = -a(0,1)b(0,1)$；当 $p = 2, q = 2$ 时有 $j = 0, 1$ 两项：

$$(a \cup_1 b)(0,1,2,3) = -a(0,2,3)b(0,1,2) + a(0,1,3)b(1,2,3).$$

**命题 6.1（$\cup_1$ 的上边缘恒等式）**
对任意 $a \in C^p(X; R)$ 与 $b \in C^q(X; R)$，在整系数上链层严格成立：

$$\mathrm{d}(a \cup_1 b) = a \cup b - (-1)^{pq}\, b \cup a - \mathrm{d}a \cup_1 b - (-1)^p\, a \cup_1 \mathrm{d}b.$$

**直接检验（以 $p = 1, q = 1$ 为例）**：在 $(0,1,2)$ 上计算各项：
- $\mathrm{d}(a \cup_1 b)(0,1,2) = -a(1,2)b(1,2) + a(0,2)b(0,2) - a(0,1)b(0,1)$；
- $(\mathrm{d}a \cup_1 b)(0,1,2)$ 中 $p' = 2, q = 1$，符号 $(-1)^{(2-j)\cdot 2 + 4} = +1$（$j=0,1$），得 $\mathrm{d}a(0,1,2)[b(0,1) + b(1,2)]$；
- $(a \cup_1 \mathrm{d}b)(0,1,2)$ 中 $p = 1, q' = 2$，符号 $(-1)^{1\cdot 3 + 4} = -1$（$j=0$），得 $-a(0,2)\,\mathrm{d}b(0,1,2)$。

代入右边 $a \cup b + b \cup a - \mathrm{d}a \cup_1 b + a \cup_1 \mathrm{d}b$ 展开：

$$a(0,1)b(1,2) + b(0,1)a(1,2) - [a(1,2)-a(0,2)+a(0,1)][b(0,1)+b(1,2)] - a(0,2)[b(1,2)-b(0,2)+b(0,1)]$$

所有交叉项 $a(0,1)b(1,2)$、$a(1,2)b(0,1)$、$a(0,2)b(0,1)$、$a(0,2)b(1,2)$ 全部精准抵消，恰好只剩 $-a(1,2)b(1,2) + a(0,2)b(0,2) - a(0,1)b(0,1) = \mathrm{d}(a \cup_1 b)(0,1,2)$！一般 $(p, q)$ 的证明同样是按删除顶点位置分类配对抵消。

特别地，当 $a, b$ 都是上循环（$\mathrm{d}a = \mathrm{d}b = 0$）时，命题 6.1 退化为

$$\mathrm{d}(a \cup_1 b) = a \cup b - (-1)^{pq}\, b \cup a,$$

它精准地说明了：**$\cup_1$ 正是衡量杯积在链层上非交换性的链同伦**！更进一步，$\cup_1$ 本身也不交换，它的非交换性又被 **$\cup_2$-积**（把 $b$ 拆成两段嵌进 $a$ 中，次数为 $p+q-2$）所衡量，满足

$$\mathrm{d}(a \cup_2 b) = -a \cup_1 b - (-1)^{pq + p + q} b \cup_1 a + \mathrm{d}a \cup_2 b + (-1)^p a \cup_2 \mathrm{d}b$$

（模 $2$ 时简记为 $\mathrm{d}(a \cup_k b) = a \cup_{k-1} b + b \cup_{k-1} a + \mathrm{d}a \cup_k b + a \cup_k \mathrm{d}b$）。

### 6.2 Pontryagin 平方 $\mathfrak{P}\colon H^2(X; \mathbb{Z}_{2m}) \to H^4(X; \mathbb{Z}_{4m})$

设 $[a] \in H^2(X; \mathbb{Z}_{2m})$ 是一个偶模数的二阶上同调类。将其代表上循环任意提升为一个整系数 $2$-上链 $\tilde{a} \in C^2(X; \mathbb{Z})$（记号简写为 $a$）。因为它在模 $2m$ 意义下是上循环，存在整 $3$-上链 $c \in C^3(X; \mathbb{Z})$ 使得

$$\mathrm{d}a = 2m\, c.$$

如果直接取平方 $a \cup a$，它的上边缘是 $\mathrm{d}(a \cup a) = \mathrm{d}a \cup a + a \cup \mathrm{d}a = 2m(c \cup a + a \cup c)$，这只在模 $2m$ 下为零，模 $4m$ 下**并不为零**——唯一阻碍在于 $c \cup a$ 与 $a \cup c$ 顺序相反！然而上一节刚刚教会我们：用 $\cup_1$ 就能把 $c \cup a$ 翻成 $a \cup c$，把两项合并出关键的**因子 $2$**！

**定义 6.2（Pontryagin 平方）**
对任意偶模数 $2m$ 上循环的整数提升 $a \in C^2(X; \mathbb{Z})$（满足 $\mathrm{d}a = 2m c$），定义 $4$-上链

$$\mathfrak{P}(a) := a \cup a + a \cup_1 \mathrm{d}a \pmod{4m}.$$

现在我们逐条严格验证 $\mathfrak{P}$ 定义了一个良定义的上同调运算 $\mathfrak{P}\colon H^2(X; \mathbb{Z}_{2m}) \to H^4(X; \mathbb{Z}_{4m})$！

**验证 1（模 $4m$ 上循环性）**：由分次 Leibniz 法则与命题 6.1（对 $p = \deg a = 2$，$q = \deg(\mathrm{d}a) = 3$，有 $(-1)^{2\cdot 3} = +1$，$(-1)^2 = +1$，$\mathrm{d}^2 a = 0$）：

$$\mathrm{d}(a \cup a) = \mathrm{d}a \cup a + a \cup \mathrm{d}a,$$

$$\mathrm{d}(a \cup_1 \mathrm{d}a) = a \cup \mathrm{d}a - \mathrm{d}a \cup a - \mathrm{d}a \cup_1 \mathrm{d}a.$$

两式相加，$\mathrm{d}a \cup a$ 完美抵消，留下的两项竟然全是 $4m$ 的倍数：

$$\mathrm{d}\mathfrak{P}(a) = 2\, a \cup \mathrm{d}a - \mathrm{d}a \cup_1 \mathrm{d}a = 4m\,(a \cup c) - 4m^2\,(c \cup_1 c) \equiv 0 \pmod{4m}!$$

这就是模 $2$ 精度为何能自动翻倍升级到模 $4$ 的根本代数奥秘！

**验证 2（与整数提升无关）**：把提升换成 $a' = a + 2m b$（$b \in C^2(X; \mathbb{Z})$），模 $4m$ 计算差值（利用 $4m^2 \equiv 0 \pmod{4m}$ 与 $\mathrm{d}a = 2m c$）：

$$\mathfrak{P}(a + 2m b) - \mathfrak{P}(a) \equiv 2m\,(a \cup b + b \cup a) + 2m\,(a \cup_1 \mathrm{d}b) \pmod{4m}.$$

另一方面，对 $p = 2, q = 2$ 应用命题 6.1 得 $\mathrm{d}(a \cup_1 b) = a \cup b - b \cup a - \mathrm{d}a \cup_1 b - a \cup_1 \mathrm{d}b$。乘以 $2m$ 后注意到 $-2m \equiv +2m \pmod{4m}$ 且 $2m\,(\mathrm{d}a \cup_1 b) = 4m^2\,(c \cup_1 b) \equiv 0 \pmod{4m}$，故得

$$\mathfrak{P}(a + 2m b) - \mathfrak{P}(a) \equiv \mathrm{d}(2m\, a \cup_1 b) \pmod{4m},$$

恰好是一个模 $4m$ 上边缘！

**验证 3（规范不变性 / 上同调良定义）**：把 $a$ 改为同调类内另一代表 $a' = a + \mathrm{d}\lambda$（$\lambda \in C^1(X; \mathbb{Z})$），此时 $\mathrm{d}a' = \mathrm{d}a = 2m c$，差值为

$$\mathfrak{P}(a + \mathrm{d}\lambda) - \mathfrak{P}(a) = a \cup \mathrm{d}\lambda + \mathrm{d}\lambda \cup a + \mathrm{d}\lambda \cup \mathrm{d}\lambda + \mathrm{d}\lambda \cup_1 \mathrm{d}a.$$

利用三个初等恒等式：
- $\mathrm{d}(\lambda \cup \mathrm{d}\lambda) = \mathrm{d}\lambda \cup \mathrm{d}\lambda$；
- $\mathrm{d}(a \cup \lambda + \lambda \cup a) = (a \cup \mathrm{d}\lambda + \mathrm{d}\lambda \cup a) + (\mathrm{d}a \cup \lambda - \lambda \cup \mathrm{d}a)$；
- 对 $p = \deg\lambda = 1,\, q = \deg(\mathrm{d}a) = 3$ 用命题 6.1：$\mathrm{d}(\lambda \cup_1 \mathrm{d}a) = \lambda \cup \mathrm{d}a + \mathrm{d}a \cup \lambda - \mathrm{d}\lambda \cup_1 \mathrm{d}a$。

把最后一项 $\mathrm{d}\lambda \cup_1 \mathrm{d}a = \lambda \cup \mathrm{d}a + \mathrm{d}a \cup \lambda - \mathrm{d}(\lambda \cup_1 \mathrm{d}a)$ 代入差值，交叉项 $\mathrm{d}a \cup \lambda$ 再次消去，露出第二个关键因子 $2$：

$$\mathfrak{P}(a + \mathrm{d}\lambda) - \mathfrak{P}(a) = \mathrm{d}\!\left(a \cup \lambda + \lambda \cup a + \lambda \cup \mathrm{d}\lambda - \lambda \cup_1 \mathrm{d}a\right) + 2\,\lambda \cup \mathrm{d}a \equiv \mathrm{d}\!\left(a \cup \lambda + \lambda \cup a + \lambda \cup \mathrm{d}\lambda - \lambda \cup_1 \mathrm{d}a\right) \pmod{4m}!$$

因为 $2\,\lambda \cup \mathrm{d}a = 4m\,(\lambda \cup c) \equiv 0 \pmod{4m}$！由此彻底证明 $\mathfrak{P}\colon H^2(X; \mathbb{Z}_{2m}) \to H^4(X; \mathbb{Z}_{4m})$ 良定义！

**性质 6.3（二次型律）**：$\mathfrak{P}$ **不是**群同态，而是**二次运算（quadratic operation）**！在 $H^4(X; \mathbb{Z}_{4m})$ 中满足：

$$\mathfrak{P}(-a) = \mathfrak{P}(a), \qquad \mathfrak{P}(ka) = k^2 \mathfrak{P}(a), \qquad \mathfrak{P}(a + b) = \mathfrak{P}(a) + \mathfrak{P}(b) + 2\,(a \cup b),$$

其中 $2\colon H^4(X; \mathbb{Z}_{2m}) \to H^4(X; \mathbb{Z}_{4m})$ 是良定义的乘 $2$ 映射。（第三式验证：$\mathfrak{P}(a+b)-\mathfrak{P}(a)-\mathfrak{P}(b) = a\cup b + b\cup a + a\cup_1\mathrm{d}b + b\cup_1\mathrm{d}a = 2(a\cup b) - \mathrm{d}(a\cup_1 b) + (b\cup_1\mathrm{d}a - \mathrm{d}a\cup_1 b)$，而末项等于 $2m(b\cup_1 c - c\cup_1 b)$，由 $\cup_2$ 恒等式在模 $4m$ 下为上边缘！）此外，在自然模 $2m$ 约化下，$\mathfrak{P}(a) \equiv a \cup a \pmod{2m}$。

### 6.3 Eilenberg–MacLane 定理：$H^4(K(G, 2), \mathbb{R}/\mathbb{Z}) \cong \operatorname{Quad}(G, \mathbb{R}/\mathbb{Z})$

现在把目标对准 $H^4(K(G, 2); U(1))$（写作加法群 $\mathbb{R}/\mathbb{Z} \cong U(1)$）。由于 $\mathbb{R}/\mathbb{Z}$ 是**可除阿贝尔群**（从而是内射 $\mathbb{Z}$-模，对一切阿贝尔群 $H$ 有 $\operatorname{Ext}^1_{\mathbb{Z}}(H, \mathbb{R}/\mathbb{Z}) = 0$），万有系数定理无余项地给出：

$$H^4(K(G, 2); \mathbb{R}/\mathbb{Z}) \cong \operatorname{Hom}_{\mathbb{Z}}\!\left( H_4(K(G, 2); \mathbb{Z}),\, \mathbb{R}/\mathbb{Z} \right).$$

于是只需算出整系数同调群 $H_4(K(G, 2); \mathbb{Z})$！

先用[抽象代数第 9 章](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)的 **Serre 谱序列**解剖最核心的情形 $G = \mathbb{Z}_2$。考虑路径-环路纤维化

$$K(\mathbb{Z}_2, 1) \hookrightarrow P K(\mathbb{Z}_2, 2) \longrightarrow K(\mathbb{Z}_2, 2).$$

底空间 $K(\mathbb{Z}_2, 2)$ 单连通，总空间 $PK(\mathbb{Z}_2, 2)$ 可缩，纤维 $K(\mathbb{Z}_2, 1) = \mathbb{RP}^\infty$ 的整同调由第 2.2 节已知为 $H_0 = \mathbb{Z}$、$H_1 = \mathbb{Z}_2$、$H_2 = 0$、$H_3 = \mathbb{Z}_2$、$H_4 = 0$。同调 Serre 谱序列 $E^2_{p,q} = H_p(K(\mathbb{Z}_2, 2); H_q(\mathbb{RP}^\infty; \mathbb{Z})) \Rightarrow \widetilde{H}_{p+q}(\mathrm{pt}) = 0$ 逐格推导如下：

1. $E^2_{2, 0} = H_2(K(\mathbb{Z}_2, 2); \mathbb{Z}) \cong \mathbb{Z}_2$（Hurewicz），微分 $d^2\colon E^2_{2, 0} \xrightarrow{\sim} E^2_{0, 1} = \mathbb{Z}_2$ 必为同构以消去 $E^2_{0,1}$。
2. $E^2_{1, q} = 0$（单连通）且 $E^2_{0, 2} = 0$，故 $E^2_{3, 0} = H_3(K(\mathbb{Z}_2, 2); \mathbb{Z})$ 既无出射也无入射微分，而 $E^\infty_{3, 0} = 0$，强制得出 **$H_3(K(\mathbb{Z}_2, 2); \mathbb{Z}) = 0$**！
3. 由 UCT 得 $E^2_{2, 1} = H_2(K(\mathbb{Z}_2, 2); \mathbb{Z}_2) \cong \mathbb{Z}_2$。在全次数 $3$ 和 $4$ 处，唯一能杀掉 $E^2_{2, 1} = \mathbb{Z}_2$ 的是 $d^2\colon E^2_{4, 0} \to E^2_{2, 1}$（故必为满射）；而其核 $E^3_{4, 0} = E^4_{4, 0}$ 恰好由越阶微分 $d^4\colon E^4_{4, 0} \xrightarrow{\sim} E^4_{0, 3} = H_3(\mathbb{RP}^\infty; \mathbb{Z}) = \mathbb{Z}_2$ 同构地杀掉 $E^4_{0, 3}$！

由此得到短正合列：

$$0 \longrightarrow \mathbb{Z}_2 \longrightarrow H_4(K(\mathbb{Z}_2, 2); \mathbb{Z}) \longrightarrow \mathbb{Z}_2 \longrightarrow 0.$$

它说明 $H_4(K(\mathbb{Z}_2, 2); \mathbb{Z})$ 恰有 $4$ 个元素——究竟是 $\mathbb{Z}_4$ 还是 $\mathbb{Z}_2 \oplus \mathbb{Z}_2$？**用 $\mathbb{CP}^2$ 与 Pontryagin 平方一锤定音**！取 $x \in H^2(\mathbb{CP}^2; \mathbb{Z}_2)$ 为生成元 $c_1 \in H^2(\mathbb{CP}^2; \mathbb{Z})$ 的模 $2$ 约化。因为 $c_1$ 本身是整上循环（$\mathrm{d}c_1 = 0$），$\mathfrak{P}(x) \equiv c_1 \cup c_1 \pmod{4}$，它与基本类 $[\mathbb{CP}^2]$ 的配对为 $\langle c_1^2, [\mathbb{CP}^2] \rangle = 1 \pmod{4}$（阶为 $4$！）。由上同调可表性（定理 5.3），存在分类映射 $f\colon \mathbb{CP}^2 \to K(\mathbb{Z}_2, 2)$ 使得 $f^*(\iota_2) = x$，于是

$$\left\langle \mathfrak{P}(\iota_2),\, f_*([\mathbb{CP}^2]) \right\rangle = \left\langle f^*(\mathfrak{P}(\iota_2)),\, [\mathbb{CP}^2] \right\rangle = \left\langle \mathfrak{P}(x),\, [\mathbb{CP}^2] \right\rangle = 1 \in \mathbb{Z}_4!$$

这证明 $f_*([\mathbb{CP}^2])$ 在 $H_4(K(\mathbb{Z}_2, 2); \mathbb{Z})$ 中必有阶 $4$，从而彻底锁定扩张是非分裂的：

$$H_4(K(\mathbb{Z}_2, 2); \mathbb{Z}) \cong \mathbb{Z}_4!$$

把这一结构推广到任意阿贝尔群 $G$，就得到 Whitehead 与 Eilenberg–MacLane 的经典定理：

**定理 6.4（Eilenberg–MacLane, 1954）**
对任意阿贝尔群 $G$，整同调 $H_4(K(G, 2); \mathbb{Z})$ 自然同构于 **Whitehead 万有二次群（universal quadratic group）** $\Gamma(G)$，它由生成元 $\{\gamma(g) \mid g \in G\}$ 满足关系 $\gamma(-g) = \gamma(g)$ 以及 $b(g_1, g_2) := \gamma(g_1 + g_2) - \gamma(g_1) - \gamma(g_2)$ 关于 $g_1, g_2$ 双线性所定义。因而对任意有限阿贝尔群 $G$，

$$H^4(K(G, 2); \mathbb{R}/\mathbb{Z}) \cong \operatorname{Hom}_{\mathbb{Z}}(\Gamma(G), \mathbb{R}/\mathbb{Z}) \cong \operatorname{Quad}(G, \mathbb{R}/\mathbb{Z}),$$

其中 $\operatorname{Quad}(G, \mathbb{R}/\mathbb{Z})$ 是 $G$ 上全部**齐次二次型（homogeneous quadratic forms）** $q\colon G \to \mathbb{R}/\mathbb{Z}$ 组成的群，满足：

$$q(-a) = q(a), \qquad b(a_1, a_2) := q(a_1 + a_2) - q(a_1) - q(a_2) \text{ 对 } a_1, a_2 \text{ 双线性}.$$

计算 $\Gamma(G)$ 只需要三条极简规则（直接由关系 $\gamma(ka) = k^2 \gamma(a)$ 及 $b(na, a) = 2n\gamma(a) = 0$ 导出）：
- $\Gamma(\mathbb{Z}) \cong \mathbb{Z}$；
- 对循环群 $\mathbb{Z}_n$，生成元 $\gamma(1)$ 同时受制于 $\gamma(n) = n^2 \gamma(1) = 0$ 与 $b(n, 1) = 2n\gamma(1) = 0$，故阶为 $\gcd(n^2, 2n)$：

$$\Gamma(\mathbb{Z}_n) \cong \begin{cases} \mathbb{Z}_{2n}, & n \text{ 为偶数}, \\ \mathbb{Z}_n, & n \text{ 为奇数}; \end{cases}$$

- 对直和分解，交叉双线性项给出直和公式：

$$\Gamma(G_1 \oplus G_2) \cong \Gamma(G_1) \oplus \Gamma(G_2) \oplus (G_1 \otimes_{\mathbb{Z}} G_2).$$

### 6.4 三大核心物理算例

在 $(2+1)$D 阿贝尔任意子理论中，群 $G$ 对应 $1$-form 对称性（由阿贝尔任意子世界线生成），二次型 $q(a) \in \mathbb{R}/\mathbb{Z}$ 的指数 $\theta(a) := e^{2\pi i q(a)} \in U(1)$ 正是任意子 $a$ 的**拓扑自旋（topological spin）**，而相伴双线性型 $e^{2\pi i b(a_1, a_2)} = \frac{\theta(a_1 + a_2)}{\theta(a_1)\theta(a_2)}$ 正是 $a_1$ 与 $a_2$ 的**互编织相位（mutual braiding phase）**！下面逐一算出三个核心算例：

| 群 $G$ | $H^4(K(G, 2); U(1))$ | 显式 $4$-上循环生成元（背景场 $B$） | 物理拓扑自旋与典型模型 |
| --- | --- | --- | --- |
| $\mathbb{Z}_2$ | $\mathbb{Z}_4$ | $\frac{k}{4}\mathfrak{P}(B),\; k \in \mathbb{Z}_4$ | 玻色子 $+1$、半子 $+i$、费米子 $-1$、反半子 $-i$ |
| $\mathbb{Z}_2 \times \mathbb{Z}_2$ | $\mathbb{Z}_4 \times \mathbb{Z}_4 \times \mathbb{Z}_2$ | $\frac{k_e}{4}\mathfrak{P}(B_e) + \frac{k_m}{4}\mathfrak{P}(B_m) + \frac{k_{em}}{2} B_e \cup B_m$ | Toric code $(0, 0, 1)$；双半子模型 $(1, 3, 0)$ |
| $\mathbb{Z}_m$（$m$ 奇） | $\mathbb{Z}_m$ | $\frac{k}{m} B \cup B,\; k \in \mathbb{Z}_m$ | 拓扑自旋 $\theta(a) = e^{2\pi i k a^2 / m}$ |

**算例 1：$G = \mathbb{Z}_2$**。
由 $\Gamma(\mathbb{Z}_2) \cong \mathbb{Z}_4$ 得 $H^4(K(\mathbb{Z}_2, 2); U(1)) \cong \mathbb{Z}_4$，生成元是四分之一 Pontryagin 平方 $\omega_1(B) = \frac{1}{4}\mathfrak{P}(B) \in H^4(K(\mathbb{Z}_2, 2); \mathbb{R}/\mathbb{Z})$。四个元素 $k = 0, 1, 2, 3$ 对应的拓扑自旋 $\theta = i^k$ 恰好遍历**玻色子（$+1$）、半子（$+i$）、费米子（$-1$）、反半子（$-i$）** 四种可能！注意当 $k = 2$ 时，由性质 6.3 有 $\frac{2}{4}\mathfrak{P}(B) = \frac{1}{2} B \cup B$，对应 $(2+1)$D 涌现费米子的 $1$-form 反常。

**算例 2：$G = \mathbb{Z}_2 \times \mathbb{Z}_2$**。
由直和公式 $\Gamma(\mathbb{Z}_2 \times \mathbb{Z}_2) \cong \mathbb{Z}_4 \oplus \mathbb{Z}_4 \oplus (\mathbb{Z}_2 \otimes \mathbb{Z}_2) \cong \mathbb{Z}_4 \oplus \mathbb{Z}_4 \oplus \mathbb{Z}_2$，立刻得

$$H^4(K(\mathbb{Z}_2 \times \mathbb{Z}_2, 2); U(1)) \cong \mathbb{Z}_4 \times \mathbb{Z}_4 \times \mathbb{Z}_2.$$

背景 $2$-form 规范场拆成两分量 $(B_e, B_m) \in Z^2(X; \mathbb{Z}_2)^2$，一般上循环写作

$$\omega(B_e, B_m) = \frac{k_e}{4}\mathfrak{P}(B_e) + \frac{k_m}{4}\mathfrak{P}(B_m) + \frac{k_{em}}{2} B_e \cup B_m \pmod{1}, \qquad k_e, k_m \in \mathbb{Z}_4,\; k_{em} \in \mathbb{Z}_2,$$

对应的二次型是 $q(a_e, a_m) = \frac{k_e}{4}a_e^2 + \frac{k_m}{4}a_m^2 + \frac{k_{em}}{2}a_e a_m \pmod{1}$：两个生成元自旋为 $\theta_e = i^{k_e}, \theta_m = i^{k_m}$，互编织相位为 $e^{2\pi i b(e,m)} = (-1)^{k_{em}}$。
- **Toric code**：取 $(k_e, k_m, k_{em}) = (0, 0, 1)$，即 $\theta_e = +1, \theta_m = +1$（$e, m$ 均为玻色子），互编织角为 $\pi$（$e^{2\pi i b(e,m)} = -1$），复合粒子 $\psi = e + m$ 自动获得费米统计 $\theta_\psi = \theta_e \theta_m (-1) = -1$！对应的 $(3+1)$D 响应作用量正是 $\pi \int_{M^4} B_e \cup B_m$。
- **双半子模型（double semion）**：在半子/反半子基 $(s, \bar{s})$ 下取 $(k_s, k_{\bar{s}}, k_{s\bar{s}}) = (1, 3, 0)$，满足 $\theta_s = +i, \theta_{\bar{s}} = -i$，互编织平凡，复合粒子 $b = s + \bar{s}$ 为玻色子 $\theta_b = (+i)(-i) = +1$。

**算例 3：$G = \mathbb{Z}_m$（$m$ 为奇数）**。
因 $m$ 为奇数，$\Gamma(\mathbb{Z}_m) \cong \mathbb{Z}_m$，故 $H^4(K(\mathbb{Z}_m, 2); U(1)) \cong \mathbb{Z}_m$。此时无需任何 $\cup_1$ 修正：对任意整数提升 $B \in C^2(X; \mathbb{Z})$（$\mathrm{d}B = m c$），$\mathrm{d}\!\left(\frac{1}{m} B \cup B\right) = c \cup B + B \cup c \equiv 0 \pmod{1}$，且换提升 $B \mapsto B + m \tilde{b}$ 仅改变整值上链 $B \cup \tilde{b} + \tilde{b} \cup B + m \tilde{b} \cup \tilde{b} \equiv 0 \pmod{1}$！因此 $\frac{1}{m} B \cup B$ 直接生成全部 $m$ 个上同调类。

### 6.5 走向广义上同调：$\Omega$-谱与 Atiyah–Hirzebruch 谱序列

回望第 5.2–5.3 节，普通上同调 $H^n(X; A)$ 竟然完全被一串满足 $\Omega K(A, n+1) \simeq K(A, n)$ 的空间族 $HA := \{K(A, n)\}_{n \ge 0}$ 所表示：$H^n(X; A) \cong [X, K(A, n)]$！这一观察立刻诱发了现代代数拓扑与凝聚态物态分类的终极推广：

**定义 6.5（$\Omega$-谱与广义上同调）**
一个 **$\Omega$-谱（$\Omega$-spectrum）** 是一列带基点空间 $E = \{E_n\}_{n \in \mathbb{Z}}$ 连同一组弱同伦等价 $\epsilon_n\colon E_n \xrightarrow{\sim} \Omega E_{n+1}$。它定义了一套满足除维数公理外全部 Eilenberg–Steenrod 公理的**广义上同调理论（generalized cohomology theory）**：

$$E^n(X) := [X, E_n], \qquad \text{系数群 } E^q(\mathrm{pt}) = [S^0, E_q] \cong \pi_{-q}(E),$$

其中 $\pi_m(E) := \pi_{m+k}(E_k)$（对任意 $k$ 使 $m + k \ge 0$，由 $\Omega$-结构与 $k$ 无关）。

- 当 $E = HA$（Eilenberg–MacLane 谱）时，$\pi_0(HA) = A$，其余 $\pi_m(HA) = 0$，退化为普通上同调 $H^n(X; A)$。
- 当 $E = KU$（复 $K$-理论谱，Bott 周期性给出 $E_{2k} = \mathbb{Z} \times BU,\; E_{2k+1} = U$）或 $E = I\mathbb{Z}\text{-}\mathrm{MTSpin}$（配边谱）时，系数群在多个阶数上均非平凡！

如何利用普通上同调去计算广义上同调 $E^n(X)$？回到第 2 节的 **CW 骨架滤过** $X^{(0)} \subset X^{(1)} \subset \cdots \subset X^{(p)} \subset \cdots$！把长正合列套在偶对 $(X^{(p)}, X^{(p-1)})$ 上，正像在[抽象代数第 9 章](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)中从滤过构造谱序列一样，立即产生 **Atiyah–Hirzebruch 谱序列（AHSS）**：

$$E_2^{p, q} = H^p\!\left(X;\, E^q(\mathrm{pt})\right) = H^p\!\left(X;\, \pi_{-q}(E)\right) \Longrightarrow E^{p+q}(X), \qquad d_r\colon E_r^{p, q} \longrightarrow E_r^{p+r,\, q-r+1}.$$

**与现代格点物态及 QCA 反常分类的直接接轨**：在 Kitaev 提出的短程纠缠可逆相（invertible phases）与量子元胞自动机（QCA）的 $\Omega$-谱范式下，以及针对高阶格点对称性反常的最新分类框架（如 Hanyu Xue, arXiv:2607.06279）中，$(d+1)$-维可逆相或 $d$-维 QCA 的空间构成一个 $\Omega$-谱 $\mathcal{Q}$，其第 $m$ 阶同伦群 $Q_m := \pi_m(\mathcal{Q})$ 刻画没有对称性保护时的 $m$-维本征可逆相/QCA（例如 $Q_0 = U(1)$ 对应 $0$ 维相位因子，高阶 $Q_m$ 捕捉无对称性手征态或非平凡 QCA）。把分类空间 $X = K(G, q)$ 代入 AHSS，对全次数 $p + q' = d + 1$（令 $m = -q'$，$p = d + 1 - m$），$E_2$ 页上的基本积木正是

$$E_2^{d+1-m,\, -m} = H^{d+1-m}\!\left(K(G, q);\, Q_m\right)!$$

- $m = 0$ 层正是普通群/高阶上同调 $H^{d+1}(K(G, q); U(1))$（例如 $(d, q) = (3, 2)$ 时给出我们刚刚算透的 $H^4(K(G, 2); U(1))$！）；
- $m \gt 0$ 层对应在 $K(G, q)$ 的 $(d+1-m)$-骨架缺陷上“装饰（decorate）”$m$-维非平凡可逆态或 QCA；
- 而高阶微分 $d_r$（往往由 Steenrod 运算与 Pontryagin 平方充当！）则精确记录了把这些低维装饰层逐维粘附延拓到更高维骨架时能否消除反常障碍！

至此，从 CW 骨架、高阶同伦群、分类空间 $BG$ 到 $K(G, q)$、Pontryagin 平方与 $\Omega$-谱，整套代数拓扑骨架已经严丝合缝地搭好，随时准备进入[凝聚态第 15–16 章](../../condensed-matter/docs/15-spt-group-cohomology-lattice-anomalies.md)的物理实战。

---

## 小结

1. **CW 复形与骨架截断**：通过逐维粘附 $m$-胞腔构建 $X^{(0)} \subset X^{(1)} \subset \cdots \subset X^{(m)} \subset \cdots$，胞腔同调 $C_m^{\mathrm{CW}}(X) = H_m(X^{(m)}, X^{(m-1)})$ 与度数公式把 $S^n, \mathbb{RP}^n, \mathbb{CP}^n, T^n$ 的同调降为几行线性代数；骨架包含保持低阶同伦与同调，是障碍理论与格点模型逐层截断的几何基础。
2. **高阶同伦群三大定理**：Eckmann–Hilton 论证证明 $n \ge 2$ 时 $\pi_n(X)$ 必阿贝尔；Serre 纤维化长正合列由 Hopf 纤维化 $S^1 \hookrightarrow S^3 \to S^2$ 一举算出 $\pi_2(S^2) \cong \pi_3(S^2) \cong \mathbb{Z}$；Hurewicz 定理桥接首个非平凡同伦群与同调群，Whitehead 定理保证 CW 复形间弱同伦等价即同伦等价。
3. **分类空间 $BG = K(G, 1)$**：由 $G \hookrightarrow EG \to BG$ 得 $\pi_k(BG) \cong \pi_{k-1}(G)$；$B\mathbb{Z} \simeq S^1$、$B\mathbb{Z}_2 \simeq \mathbb{RP}^\infty$、$BU(1) \simeq \mathbb{CP}^\infty \simeq K(\mathbb{Z}, 2)$；$EG$ 的胞腔链复形是自由 $\mathbb{Z}[G]$-消解，故 $H^n(BG; M) \cong H^n_{\mathrm{grp}}(G, M)$，而 $[X, BG] \cong \operatorname{Prin}_G(X)$ 分类背景 $1$-form 规范场。
4. **Eilenberg–MacLane 空间 $K(G, q)$ 与可表性**：满足 $\Omega K(G, q) \simeq K(G, q-1)$ 与 $[X, K(G, q)] \xrightarrow{\sim} H^q(X; G)$；在其单纯模型 $K(G, q)_k = Z^q(\Delta^k; G)$ 中，映射 $X \to K(G, q)$ 字面上就是平直背景 $q$-form 规范场，单纯同伦就是 $(q-1)$-form 规范变换，拉回上循环给出高阶 SPT / 反常响应。
5. **高阶杯积、Pontryagin 平方与 $H^4(K(G, 2), U(1))$**：$\cup_1$ 衡量杯积链层非交换性，使 $\mathfrak{P}(a) = a \cup a + a \cup_1 \mathrm{d}a$ 将模 $2m$ 精度提升到模 $4m$；Eilenberg–MacLane 定理给出 $H^4(K(G, 2); U(1)) \cong \operatorname{Quad}(G, \mathbb{R}/\mathbb{Z})$（对 $\mathbb{Z}_2$ 为 $\mathbb{Z}_4$，对 $\mathbb{Z}_2 \times \mathbb{Z}_2$ 为 $\mathbb{Z}_4 \times \mathbb{Z}_4 \times \mathbb{Z}_2$，对奇 $\mathbb{Z}_m$ 为 $\mathbb{Z}_m$）；进一步推广到 $\Omega$-谱与 AHSS 即自然接轨 QCA 谱分类 $H^{d+1-m}(K(G, q); Q_m)$。

---

## 自检问题

### 问题 1
完整写出 **Eckmann–Hilton 论证**，证明当 $n \ge 2$ 时 $\pi_n(X, x_0)$ 为阿贝尔群；然后利用 **Hopf 纤维化** $S^1 \hookrightarrow S^3 \to S^2$ 的同伦长正合列，显式求出 $\pi_2(S^2)$ 与 $\pi_3(S^2)$（说明每一步用到的已知同伦群从何而来）。

<details markdown="1">
<summary>点击显示答案</summary>

**第一部分（Eckmann–Hilton 论证）**：

对 $n \ge 2$，映射 $f, g\colon (I^n, \partial I^n) \to (X, x_0)$ 既可以沿第一坐标 $t_1$ 拼接（记作 $+_1$），也可以沿第二坐标 $t_2$ 拼接（记作 $+_2$）：

$$(f +_1 g)(t_1, t_2, \dots, t_n) = \begin{cases} f(2t_1, t_2, \dots), & 0 \le t_1 \le \tfrac{1}{2}, \\ g(2t_1 - 1, t_2, \dots), & \tfrac{1}{2} \le t_1 \le 1, \end{cases}$$

$$(f +_2 g)(t_1, t_2, \dots, t_n) = \begin{cases} f(t_1, 2t_2, \dots), & 0 \le t_2 \le \tfrac{1}{2}, \\ g(t_1, 2t_2 - 1, \dots), & \tfrac{1}{2} \le t_2 \le 1. \end{cases}$$

常映射的同伦类 $e = [c_{x_0}]$ 同时是 $+_1$ 与 $+_2$ 的双边单位元。把 $(t_1, t_2) \in [0,1]^2$ 切成四个象限（左下 $f$、右下 $g$、左上 $h$、右上 $k$），先按 $t_1$ 拼再按 $t_2$ 拼与先按 $t_2$ 拼再按 $t_1$ 拼逐点相同，故满足互换律：

$$(f +_1 g) +_2 (h +_1 k) = (f +_2 h) +_1 (g +_2 k).$$

取 $g = h = e$ 得 $f +_2 k = (f +_1 e) +_2 (e +_1 k) = (f +_2 e) +_1 (e +_2 k) = f +_1 k$，故两运算重合（记作 $+$）；再取 $f = k = e$ 得 $g + h = (e +_1 g) +_2 (h +_1 e) = (e +_2 h) +_1 (g +_2 e) = h + g$。因此 $\pi_n(X, x_0)$ 必为阿贝尔群。

**第二部分（由 Hopf 纤维化算 $\pi_2(S^2)$ 与 $\pi_3(S^2)$）**：

先收集三项前置事实：
1. 由万有覆叠 $\mathbb{R} \to S^1$（纤维为离散集 $\mathbb{Z}$，总空间 $\mathbb{R}$ 可缩）的纤维化长正合列，得 $\pi_1(S^1) \cong \mathbb{Z}$ 且对所有 $k \ge 2$ 有 $\pi_k(S^1) \cong \pi_k(\mathbb{R}) = 0$。
2. 由胞腔逼近定理，把 $S^k$ 映到 $S^3 = e^0 \cup e^3$（$k \lt 3$）总可压到 $0$-骨架一点上，故 $\pi_1(S^3) = \pi_2(S^3) = 0$。
3. 因为 $S^3$ 是 $2$-连通的，由 Hurewicz 定理得 $\pi_3(S^3) \cong H_3(S^3; \mathbb{Z}) \cong \mathbb{Z}$。

现在写出 Hopf 纤维化 $S^1 \hookrightarrow S^3 \xrightarrow{p} S^2$ 的同伦长正合列片段：

$$\pi_3(S^1) \longrightarrow \pi_3(S^3) \xrightarrow{\;p_*\;} \pi_3(S^2) \longrightarrow \pi_2(S^1) \longrightarrow \pi_2(S^3) \longrightarrow \pi_2(S^2) \xrightarrow{\;\partial\;} \pi_1(S^1) \longrightarrow \pi_1(S^3).$$

代入上述已知值 $\pi_3(S^1) = \pi_2(S^1) = \pi_2(S^3) = \pi_1(S^3) = 0$，长正合列立刻裂成两段短同构：

$$0 \longrightarrow \pi_2(S^2) \xrightarrow{\;\partial,\;\sim\;} \pi_1(S^1) \longrightarrow 0 \implies \pi_2(S^2) \cong \mathbb{Z},$$

$$0 \longrightarrow \pi_3(S^3) \xrightarrow{\;p_*,\;\sim\;} \pi_3(S^2) \longrightarrow 0 \implies \pi_3(S^2) \cong \mathbb{Z}.$$

</details>

---

### 问题 2
利用 $\mathbb{RP}^\infty$ 的极简胞腔分解，构造其胞腔链复形并完整算出上同调群 $H^k(\mathbb{RP}^\infty; \mathbb{Z}_2)$ 与整系数上同调群 $H^k(\mathbb{RP}^\infty; \mathbb{Z})$（对所有 $k \ge 0$）。同时指出 $H^k(B\mathbb{Z}_2; U(1))$ 的结果。

<details markdown="1">
<summary>点击显示答案</summary>

$\mathbb{RP}^\infty = \bigcup_{n \ge 0} \mathbb{RP}^n$ 在每个维数 $k \ge 0$ 恰有一个胞腔 $e^k$，因此胞腔链群对所有 $k \ge 0$ 为 $C_k^{\mathrm{CW}}(\mathbb{RP}^\infty) = \mathbb{Z} \cdot e^k$。贴附映射 $S^{k-1} \to \mathbb{RP}^{k-1} \to \mathbb{RP}^{k-1}/\mathbb{RP}^{k-2} \cong S^{k-1}$ 由上下半球拼成，相差对径映射（度数为 $(-1)^k$），故胞腔边缘算子为

$$d_k(e^k) = \left(1 + (-1)^k\right) e^{k-1} = \begin{cases} 0, & k \text{ 奇}, \\ 2 e^{k-1}, & k \text{ 偶 } (k \ge 2). \end{cases}$$

写成链复形即

$$\cdots \xrightarrow{\;\times 2\;} \mathbb{Z} \xrightarrow{\;0\;} \mathbb{Z} \xrightarrow{\;\times 2\;} \mathbb{Z} \xrightarrow{\;0\;} \mathbb{Z} \longrightarrow 0$$

（从右往左维数依次为 $k = 0, 1, 2, 3, 4, \dots$）。

**1. 计算 $H^k(\mathbb{RP}^\infty; \mathbb{Z}_2)$**：
取对偶 $\operatorname{Hom}_{\mathbb{Z}}(C_\bullet^{\mathrm{CW}}, \mathbb{Z}_2)$，每一阶都是 $\mathbb{Z}_2$，而上边缘算子 $\delta^k = (d_{k+1})^*$ 要么是 $0$ 要么是 $\times 2 \equiv 0 \pmod{2}$！所有上边缘全为零，因此

$$H^k(\mathbb{RP}^\infty; \mathbb{Z}_2) \cong \mathbb{Z}_2 \qquad (\forall k \ge 0).$$

**2. 计算 $H^k(\mathbb{RP}^\infty; \mathbb{Z})$**：
取对偶 $\operatorname{Hom}_{\mathbb{Z}}(C_\bullet^{\mathrm{CW}}, \mathbb{Z})$，上链复形为

$$0 \longrightarrow \underbrace{\mathbb{Z}}_{k=0} \xrightarrow{\;\delta^0 = 0\;} \underbrace{\mathbb{Z}}_{k=1} \xrightarrow{\;\delta^1 = \times 2\;} \underbrace{\mathbb{Z}}_{k=2} \xrightarrow{\;\delta^2 = 0\;} \underbrace{\mathbb{Z}}_{k=3} \xrightarrow{\;\delta^3 = \times 2\;} \underbrace{\mathbb{Z}}_{k=4} \xrightarrow{\;\delta^4 = 0\;} \cdots$$

逐阶取 $\ker \delta^k / \operatorname{im} \delta^{k-1}$：
- $k = 0$：$\ker \delta^0 / 0 = \mathbb{Z}$；
- $k = 2m - 1$（奇数，$m \ge 1$）：$\delta^{2m-1} = \times 2$ 单射，故 $\ker \delta^{2m-1} = 0$，得 $H^{2m-1}(\mathbb{RP}^\infty; \mathbb{Z}) = 0$；
- $k = 2m$（正偶数，$m \ge 1$）：$\ker \delta^{2m} = \mathbb{Z}$，$\operatorname{im} \delta^{2m-1} = 2\mathbb{Z}$，得 $H^{2m}(\mathbb{RP}^\infty; \mathbb{Z}) = \mathbb{Z}/2\mathbb{Z} \cong \mathbb{Z}_2$。

汇总结果：

$$H^k(\mathbb{RP}^\infty; \mathbb{Z}) \cong \begin{cases} \mathbb{Z}, & k = 0, \\ \mathbb{Z}_2, & k \ge 2 \text{ 且 } k \text{ 为偶数}, \\ 0, & k \text{ 为奇数}. \end{cases}$$

**3. 顺推 $H^k(B\mathbb{Z}_2; U(1))$**：
把指数短正合列 $0 \to \mathbb{Z} \to \mathbb{R} \to \mathbb{R}/\mathbb{Z} \to 0$ 套到 $B\mathbb{Z}_2 = \mathbb{RP}^\infty$ 上，因为 $H^k(\mathbb{RP}^\infty; \mathbb{R}) = 0$（$k \ge 1$），连接同态（Bockstein）给出对所有 $k \ge 1$ 的同构 $H^k(B\mathbb{Z}_2; U(1)) \cong H^{k+1}(B\mathbb{Z}_2; \mathbb{Z})$，故 $k = 0$ 时为 $U(1)$，$k$ 为正奇数时为 $\mathbb{Z}_2$，$k$ 为正偶数时为 $0$（例如 $H^3(B\mathbb{Z}_2; U(1)) \cong \mathbb{Z}_2$ 分类 $(2+1)$D Levin–Gu $\mathbb{Z}_2$ SPT 相！）。

</details>

---

### 问题 3
设 $X$ 为道路连通 CW 复形，$G$ 为离散阿贝尔群。不直接援引 Brown 可表性定理，用基本群、覆叠空间理论与 Hurewicz/UCT 定理证明自然双射

$$[X, K(G, 1)] \cong \operatorname{Hom}(\pi_1(X, x_0), G) \cong H^1(X; G).$$

<details markdown="1">
<summary>点击显示答案</summary>

分三步完成证明：

**第一步（建立带基点同伦类与群同态的双射 $\langle X, K(G, 1) \rangle_* \xrightarrow{\sim} \operatorname{Hom}(\pi_1(X, x_0), G)$）**：

取映射 $\alpha\colon \langle X, K(G, 1) \rangle_* \to \operatorname{Hom}(\pi_1(X, x_0), G)$，送 $[f] \mapsto f_*$。
- **满射性**：任给同态 $\varphi\colon \pi_1(X, x_0) \to G$。在 $X$ 上收缩一棵生成树（不改变同伦型），可假设 $X^{(0)} = \{x_0\}$。此时 $1$-胞腔 $e_\lambda^1$ 各代表一条环路 $[\gamma_\lambda] \in \pi_1(X, x_0)$，把每个 $e_\lambda^1$ 映成 $K(G, 1)$ 中代表 $\varphi([\gamma_\lambda]) \in \pi_1(K(G, 1)) = G$ 的环路，得到 $f_1\colon X^{(1)} \to K(G, 1)$。每个 $2$-胞腔的贴附映射边界词 $w_\mu$ 在 $\pi_1(X, x_0)$ 中平凡，故 $\varphi(w_\mu) = 0 \in G$，从而 $f_1$ 可延拓到 $X^{(2)}$。再逐维延拓到 $X^{(k)}$（$k \ge 3$）时，障碍落在 $\pi_{k-1}(K(G, 1)) = 0$ 中（因为 $k - 1 \ge 2$），故无障碍延拓至整个 $X$，得 $f\colon X \to K(G, 1)$ 满足 $f_* = \varphi$。
- **单射性**：若两个带基点映射 $f_0, f_1\colon X \to K(G, 1)$ 满足 $(f_0)_* = (f_1)_*$，则在 $X \times [0,1]$ 上构造同伦 $H$：先在 $(X \times \{0,1\}) \cup (\{x_0\} \times [0,1])$ 上定义 $H$；对每个 $1$-胞腔 $e_\lambda^1$，矩形 $e_\lambda^1 \times [0,1]$ 的边界像在 $\pi_1(K(G, 1))$ 中是 $(f_0)_*([\gamma_\lambda]) \cdot (f_1)_*([\gamma_\lambda])^{-1} = 1$，故 $H$ 可延拓到 $X^{(1)} \times [0,1]$；对所有 $k \ge 2$，在 $(k+1)$-胞腔 $e^k \times [0,1]$ 上延拓的障碍落在 $\pi_k(K(G, 1)) = 0$ 中，故同伦延拓至整个 $X \times [0,1]$，即 $f_0 \simeq_* f_1$。

**第二步（消去基点：自由同伦类 = 带基点同伦类）**：

对一般目标空间 $Y$，自由同伦类 $[X, Y]$ 是带基点同伦类 $\langle X, Y \rangle_*$ 商去 $\pi_1(Y, y_0)$ 的共轭作用。当 $Y = K(G, 1)$ 时，$\pi_1(Y) = G$ 在 $\operatorname{Hom}(\pi_1(X), G)$ 上的作用恰好是共轭作用 $(g \cdot \varphi)(\gamma) = g\,\varphi(\gamma)\,g^{-1}$。因为 $G$ 是**阿贝尔群**，共轭作用完全平凡！因此自然忘基点映射给出双射

$$[X, K(G, 1)] \cong \langle X, K(G, 1) \rangle_* \cong \operatorname{Hom}(\pi_1(X, x_0), G).$$

**第三步（由 Hurewicz 与 UCT 转向 $H^1(X; G)$）**：

因为 $G$ 是阿贝尔群，任意群同态 $\pi_1(X, x_0) \to G$ 必在换位子群 $[\pi_1, \pi_1]$ 上平凡，从而唯一通过阿贝尔化分解。由 Hurewicz 定理（定理 3.3），$\pi_1(X, x_0)^{\mathrm{ab}} \cong H_1(X; \mathbb{Z})$，故

$$\operatorname{Hom}(\pi_1(X, x_0), G) \cong \operatorname{Hom}(H_1(X; \mathbb{Z}), G).$$

又因为 $X$ 道路连通，$H_0(X; \mathbb{Z}) \cong \mathbb{Z}$ 是自由阿贝尔群，所以 $\operatorname{Ext}^1_{\mathbb{Z}}(H_0(X; \mathbb{Z}), G) = 0$。由上同调万有系数定理（UCT）立得

$$H^1(X; G) \cong \operatorname{Hom}(H_1(X; \mathbb{Z}), G) \oplus \operatorname{Ext}^1_{\mathbb{Z}}(H_0(X; \mathbb{Z}), G) \cong \operatorname{Hom}(H_1(X; \mathbb{Z}), G).$$

串联三步即证得 $[X, K(G, 1)] \cong \operatorname{Hom}(\pi_1(X, x_0), G) \cong H^1(X; G)$。$\square$

</details>

---

### 问题 4
设 $a \in Z^2(X; \mathbb{Z}_2)$，取其任意整系数提升 $\tilde{a} \in C^2(X; \mathbb{Z})$（满足 $\mathrm{d}\tilde{a} = 2c$，$c \in C^3(X; \mathbb{Z})$）。利用 Steenrod 高阶杯积恒等式 $\mathrm{d}(x \cup_1 y) = x \cup y - (-1)^{pq} y \cup x - \mathrm{d}x \cup_1 y - (-1)^p x \cup_1 \mathrm{d}y$，显式验证 Pontryagin 平方

$$\mathfrak{P}(a) = \tilde{a} \cup \tilde{a} + \tilde{a} \cup_1 \mathrm{d}\tilde{a}$$

（1）在模 $4$ 意义下是一个 $4$-上循环；（2）在规范变换 $\tilde{a} \mapsto \tilde{a} + \mathrm{d}\lambda$（$\lambda \in C^1(X; \mathbb{Z})$）下，在模 $4$ 意义下只改变一个上边缘（显式写出该 $3$-上链）。

<details markdown="1">
<summary>点击显示答案</summary>

**（1）验证 $\mathrm{d}\mathfrak{P}(a) \equiv 0 \pmod{4}$**：

先由 $\deg \tilde{a} = 2$（偶数）与分次 Leibniz 法则得

$$\mathrm{d}(\tilde{a} \cup \tilde{a}) = \mathrm{d}\tilde{a} \cup \tilde{a} + (-1)^2\, \tilde{a} \cup \mathrm{d}\tilde{a} = \mathrm{d}\tilde{a} \cup \tilde{a} + \tilde{a} \cup \mathrm{d}\tilde{a}.$$

再对 $x = \tilde{a}$（$p = 2$）与 $y = \mathrm{d}\tilde{a}$（$q = 3$）应用 $\cup_1$ 恒等式，注意 $(-1)^{pq} = (-1)^6 = +1$、$(-1)^p = +1$ 且 $\mathrm{d}(\mathrm{d}\tilde{a}) = 0$：

$$\mathrm{d}(\tilde{a} \cup_1 \mathrm{d}\tilde{a}) = \tilde{a} \cup \mathrm{d}\tilde{a} - \mathrm{d}\tilde{a} \cup \tilde{a} - \mathrm{d}\tilde{a} \cup_1 \mathrm{d}\tilde{a}.$$

两式相加，$\mathrm{d}\tilde{a} \cup \tilde{a}$ 精确抵消：

$$\mathrm{d}\mathfrak{P}(a) = 2\,(\tilde{a} \cup \mathrm{d}\tilde{a}) - \mathrm{d}\tilde{a} \cup_1 \mathrm{d}\tilde{a}.$$

代入 $\mathrm{d}\tilde{a} = 2c$，得

$$\mathrm{d}\mathfrak{P}(a) = 4\,(\tilde{a} \cup c) - 4\,(c \cup_1 c) \equiv 0 \pmod{4}.$$

故 $\mathfrak{P}(a)$ 模 $4$ 是 $4$-上循环！

**（2）验证规范变换 $\tilde{a}' = \tilde{a} + \mathrm{d}\lambda$ 下只变模 $4$ 上边缘**：

因为 $\mathrm{d}\tilde{a}' = \mathrm{d}\tilde{a} = 2c$，直接展开差值：

$$\mathfrak{P}(a') - \mathfrak{P}(a) = \tilde{a} \cup \mathrm{d}\lambda + \mathrm{d}\lambda \cup \tilde{a} + \mathrm{d}\lambda \cup \mathrm{d}\lambda + \mathrm{d}\lambda \cup_1 \mathrm{d}\tilde{a}.$$

逐项配凑为精确上边缘：
- 由 $\deg \lambda = 1$，$\mathrm{d}(\lambda \cup \mathrm{d}\lambda) = \mathrm{d}\lambda \cup \mathrm{d}\lambda - \lambda \cup \mathrm{d}^2\lambda = \mathrm{d}\lambda \cup \mathrm{d}\lambda$；
- 考察 $\mathrm{d}(\tilde{a} \cup \lambda + \lambda \cup \tilde{a})$：

$$\mathrm{d}(\tilde{a} \cup \lambda) = \mathrm{d}\tilde{a} \cup \lambda + \tilde{a} \cup \mathrm{d}\lambda, \qquad \mathrm{d}(\lambda \cup \tilde{a}) = \mathrm{d}\lambda \cup \tilde{a} - \lambda \cup \mathrm{d}\tilde{a},$$

相加得 $\tilde{a} \cup \mathrm{d}\lambda + \mathrm{d}\lambda \cup \tilde{a} = \mathrm{d}(\tilde{a} \cup \lambda + \lambda \cup \tilde{a}) + \lambda \cup \mathrm{d}\tilde{a} - \mathrm{d}\tilde{a} \cup \lambda$；
- 对 $x = \lambda$（$p = 1$）与 $y = \mathrm{d}\tilde{a}$（$q = 3$）用 $\cup_1$ 恒等式（注意 $(-1)^{1\cdot 3} = -1$、$(-1)^1 = -1$、$\mathrm{d}^2\tilde{a} = 0$）：

$$\mathrm{d}(\lambda \cup_1 \mathrm{d}\tilde{a}) = \lambda \cup \mathrm{d}\tilde{a} + \mathrm{d}\tilde{a} \cup \lambda - \mathrm{d}\lambda \cup_1 \mathrm{d}\tilde{a} \implies \mathrm{d}\lambda \cup_1 \mathrm{d}\tilde{a} = \lambda \cup \mathrm{d}\tilde{a} + \mathrm{d}\tilde{a} \cup \lambda - \mathrm{d}(\lambda \cup_1 \mathrm{d}\tilde{a}).$$

把上述三式代回差值，$-\mathrm{d}\tilde{a} \cup \lambda$ 与 $+\mathrm{d}\tilde{a} \cup \lambda$ 消去，余项合成为 $2\,\lambda \cup \mathrm{d}\tilde{a} = 4\,(\lambda \cup c) \equiv 0 \pmod{4}$！于是严格得到

$$\mathfrak{P}(\tilde{a} + \mathrm{d}\lambda) - \mathfrak{P}(\tilde{a}) = \mathrm{d}W + 4\,(\lambda \cup c) \equiv \mathrm{d}W \pmod{4},$$

其中显式 $3$-上链为

$$W := \tilde{a} \cup \lambda + \lambda \cup \tilde{a} + \lambda \cup \mathrm{d}\lambda - \lambda \cup_1 \mathrm{d}\tilde{a} \in C^3(X; \mathbb{Z}).$$

</details>

---

### 问题 5
利用 Eilenberg–MacLane 定理 $H^4(K(G, 2); U(1)) \cong \operatorname{Quad}(G, \mathbb{R}/\mathbb{Z})$，算出群 $H^4(K(\mathbb{Z}_2 \times \mathbb{Z}_2, 2); U(1))$ 的结构、全部元素总数以及各阶元素的个数；并写出 **toric code** 与 **双半子模型（double semion）** 在该群中分别对应的二次型与显式 $4$-上循环，验证两模型所有四种粒子的拓扑自旋。

<details markdown="1">
<summary>点击显示答案</summary>

**1. 群结构与元素统计**：

取 $G = \mathbb{Z}_2 \times \mathbb{Z}_2$ 的生成元 $e = (1, 0)$ 与 $m = (0, 1)$。由 Whitehead 万有二次群的直和公式：

$$\Gamma(\mathbb{Z}_2 \times \mathbb{Z}_2) \cong \Gamma(\mathbb{Z}_2) \oplus \Gamma(\mathbb{Z}_2) \oplus (\mathbb{Z}_2 \otimes_{\mathbb{Z}} \mathbb{Z}_2) \cong \mathbb{Z}_4 \oplus \mathbb{Z}_4 \oplus \mathbb{Z}_2.$$

因此

$$H^4(K(\mathbb{Z}_2 \times \mathbb{Z}_2, 2); U(1)) \cong \operatorname{Hom}(\Gamma(\mathbb{Z}_2 \times \mathbb{Z}_2), \mathbb{R}/\mathbb{Z}) \cong \mathbb{Z}_4 \times \mathbb{Z}_4 \times \mathbb{Z}_2.$$

一般元素由三元组 $(k_e, k_m, k_{em}) \in \mathbb{Z}_4 \times \mathbb{Z}_4 \times \mathbb{Z}_2$ 参数化，对应二次型与 $4$-上循环为：

$$q(a_e, a_m) = \frac{k_e}{4} a_e^2 + \frac{k_m}{4} a_m^2 + \frac{k_{em}}{2} a_e a_m \pmod{1},$$

$$\omega(B_e, B_m) = \frac{k_e}{4}\mathfrak{P}(B_e) + \frac{k_m}{4}\mathfrak{P}(B_m) + \frac{k_{em}}{2} B_e \cup B_m \pmod{1}.$$

- **元素总数**：$4 \times 4 \times 2 = 32$ 个。
- **各阶元素个数**：群指数为 $\operatorname{lcm}(4, 4, 2) = 4$，故所有元素的阶只能是 $1, 2, 4$：
  - 阶为 $1$（单位元 $(0, 0, 0)$）：$1$ 个；
  - 阶为 $2$：满足 $2(k_e, k_m, k_{em}) = (0, 0, 0)$ 且非零，即 $k_e \in \{0, 2\},\; k_m \in \{0, 2\},\; k_{em} \in \{0, 1\}$ 除去 $(0, 0, 0)$，共有 $2 \times 2 \times 2 - 1 = 7$ 个；
  - 阶为 $4$：至少有一个分量 $k_e$ 或 $k_m$ 为奇数（$1$ 或 $3$），共有 $32 - 1 - 7 = 24$ 个。

**2. Toric code 的二次型与拓扑自旋**：

- 参数：$(k_e, k_m, k_{em}) = (0, 0, 1)$（群中阶为 $2$）。
- 二次型：$q_{\mathrm{TC}}(a_e, a_m) = \frac{1}{2} a_e a_m \pmod{1}$；$4$-上循环：$\omega_{\mathrm{TC}} = \frac{1}{2} B_e \cup B_m \pmod{1}$（相角作用量 $\pi \int B_e \cup B_m$）。
- 全部四种粒子 $(a_e, a_m)$ 的拓扑自旋 $\theta = e^{2\pi i q}$：
  - 真空 $1 = (0, 0)$：$q = 0 \implies \theta(1) = +1$；
  - 电荷 $e = (1, 0)$：$q = 0 \implies \theta(e) = +1$（玻色子）；
  - 磁通 $m = (0, 1)$：$q = 0 \implies \theta(m) = +1$（玻色子）；
  - 复合粒子 $\psi = (1, 1)$：$q = \frac{1}{2} \implies \theta(\psi) = -1$（费米子）；且互编织相位 $e^{2\pi i b(e, m)} = -1$。

**3. 双半子模型（double semion）的二次型与拓扑自旋**：

- 在 $(s, \bar{s})$ 基下取参数 $(k_s, k_{\bar{s}}, k_{s\bar{s}}) = (1, 3, 0)$（群中阶为 $4$）。
- 二次型：$q_{\mathrm{DS}}(a_s, a_{\bar{s}}) = \frac{1}{4} a_s^2 + \frac{3}{4} a_{\bar{s}}^2 \equiv \frac{1}{4}(a_s^2 - a_{\bar{s}}^2) \pmod{1}$；$4$-上循环：$\omega_{\mathrm{DS}} = \frac{1}{4}\mathfrak{P}(B_s) - \frac{1}{4}\mathfrak{P}(B_{\bar{s}}) \pmod{1}$。
- 全部四种粒子 $(a_s, a_{\bar{s}})$ 的拓扑自旋：
  - 真空 $1 = (0, 0)$：$q = 0 \implies \theta(1) = +1$；
  - 半子 $s = (1, 0)$：$q = \frac{1}{4} \implies \theta(s) = +i$；
  - 反半子 $\bar{s} = (0, 1)$：$q = \frac{3}{4} \implies \theta(\bar{s}) = -i$；
  - 玻色子 $b = s + \bar{s} = (1, 1)$：$q = \frac{1}{4} + \frac{3}{4} = 1 \equiv 0 \pmod{1} \implies \theta(b) = +1$，且 $s$ 与 $\bar{s}$ 互编织平凡（$b(s, \bar{s}) = 0$）。
- （补充：若改换基为 $(s, b)$，其中 $b = s + \bar{s}$，则 $q(a_s, a_b) = \frac{1}{4}a_s^2 + \frac{1}{2}a_s a_b \pmod{1}$，参数变为 $(1, 0, 1)$，与 $(1, 3, 0)$ 属于同一 $\mathrm{GL}(2, \mathbb{Z}_2)$ 等价类。）

</details>

---

## 参考

1. **A. Hatcher**, *Algebraic Topology*, Cambridge University Press (2002): Chapter 0（CW 复形）, Section 2.2（胞腔同调与度数公式）, Section 3.E（上同调运算与杯积）, Chapter 4（高阶同伦群、纤维化、Hurewicz、Whitehead 定理、Eilenberg–MacLane 空间与上同调可表性，特别是 Section 4.1–4.3 与 4.K）。
2. **J. P. May**, *A Concise Course in Algebraic Topology*, University of Chicago Press (1999): Chapters 9, 14–16, 22–23（纤维化、分类空间 $BG$、Eilenberg–MacLane 空间与广义上同调谱）。
3. **S. Eilenberg & S. MacLane**, *On the Groups $H(\Pi, n)$, II: Methods of Computation*, Annals of Mathematics **60** (1954), 49–139（证明 $H_4(K(G, 2); \mathbb{Z}) \cong \Gamma(G)$ 与二次型分类的奠基文献）。
4. **N. E. Steenrod**, *Products of Cocycles and Extensions of Mappings*, Annals of Mathematics **48** (1947), 290–320（高阶杯积 $\cup_i$ 的原始定义与上边缘公式）。
5. **A. Kapustin & R. Thorngren**, *Higher Symmetry and Gapped Phases of Gauge Theories*, Prog. Math. **324** (2017), 177–202（arXiv:1309.4721）；**F. Benini, C. Córdova & P.-S. Hsin**, *On 2-Group Global Symmetries and their Anomalies*, JHEP **03** (2019), 118（arXiv:1803.09336）（Pontryagin 平方与 $H^4(K(G, 2), U(1))$ 在 $1$-form 对称性反常与拓扑激发统计中的应用）。
6. **H. Xue**, *Classification of Higher-Form Lattice Anomalies and QCA Spectra* (arXiv:2607.06279)（基于骨架截断与 $H^{d+1-m}(K(G, q), Q_m)$ 的广义对称性格点反常分类）。
