# 算术张量几何与丢番图大猜想证明路线拆解：OpenAI (2026) ATG 系列导读

> **路线图位置**：论文阅读 · 第 4 篇（对应 OpenAI Math 2026 年 12 月 11–14 日发布的 Family 382、383、385 系列预印本，溯源至 11 月 24 日张量渐近谱欧氏几何预印本，并列于 Family 384 与 [第 3 篇](03-openai-synthetic-arithmetic-cohomology-bsd.md) 的综合算术上同调系列）
> **前置知识**：数论与自守形式 [第 4 章](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)、[第 4s 章](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)、[第 6 章](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)、[第 11 章](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)、[第 17 章](../../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)、[第 18 章](../../number-theory/docs/18-class-field-theory-chebotarev.md)、[第 20 章](../../number-theory/docs/20-diophantine-approximation-transcendence.md)、[第 24 章](../../number-theory/docs/24-diophantine-geometry-brauer-manin-chabauty.md)、[第 25 章](../../number-theory/docs/25-hilbert-tenth-problem-diophantine-decidability.md)、[第 25s 章](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)；代数几何 [第 1 章](../../algebraic-geometry/docs/01-affine-and-projective-varieties.md)、[第 2 章](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[第 3 章](../../algebraic-geometry/docs/03-schemes-and-functor-of-points.md)、[第 7 章](../../algebraic-geometry/docs/07-grothendieck-motives.md)、[第 9 章](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)、[第 10 章](../../algebraic-geometry/docs/10-kahler-geometry-hodge-theory.md)；抽象代数 [第 2 章](../../abstract-algebra/docs/02-rings-ideals-primes.md)、[第 3 章](../../abstract-algebra/docs/03-fields-extensions-algebraic-numbers.md)、[第 5 章](../../abstract-algebra/docs/05-galois-theory.md)、[第 7 章](../../abstract-algebra/docs/07-modules-tensors-categories.md)；分析与 PDE [第 1 章](../../analysis-pde/docs/01-measure-lebesgue-lp.md)、[第 4 章](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)；拓扑学 [第 2 章](../../topology/docs/02-surfaces-genus-fundamental-group.md)、[第 7 章](../../topology/docs/07-covering-spaces-monodromy-riemann-surfaces.md)。
> **学习目标**：理解算术张量几何（Arithmetic Tensor Geometry, ATG）如何把“欧氏平面上张量共享指标的凸包半周长代价”升级为跨数域全部素点的**阿代尔比较定理**与**频率区间窗口测量**；看清从 12 月 11 日的双误差稳健下界与固定数域阿代尔比较，到 12 月 14 日的 $\overline{\mathbb{Q}}$ 同时阿代尔比较与无次数依赖**绝对谱高度不等式**的技术跃迁；沿三大应用战线（Family 382 周期与 Schanuel/Tarski、Family 383 有效 Vojta/$abc$/强 Bombieri–Lang/有效 Zilber–Pink、Family 385 Beal/FLT/Nagell–Ljunggren/有号有理 Catalan/Erdős–Mollin–Walsh）复述完整论证骨架，并准确区分经典底座与新构造。

---

## 1. 一句话总结

**OpenAI (2026) 的算术张量几何（ATG）系列把源自 Strassen 渐近谱的“张量平面放置容量”——共享一个 $d$ 值指标的代价等于其指标所在点凸包半周长乘以 $\log d$——改造成一套超越矩阵行列式的“高阶张量乘积公式”（阿代尔比较定理），使张量在局部有限素点处的退化亏损总额受控于阿基米德高度；借此同一把核心工具，12 月 11 日的文稿攻向周期单值群与 Schanuel 猜想（经 Macintyre–Wilkie 推出 Tarski 实指数域 $\mathbb{R}_{\exp}$ 可判定性）、有效截断 Vojta 猜想、有效 $abc$、强 Bombieri–Lang 与混合 Shimura 簇有效 Zilber–Pink，而 12 月 14 日将其升级为 $\overline{\mathbb{Q}}$ 上全尺度同时成立的频率窗口比较与 Fontaine 一阶提升 $A_{\mathrm{inf}}/(\xi^2)$ 无次数依赖绝对谱高度不等式，把原本天文数字的六层指数塔压成可穷举的显式数值阈值（$2^{57}$、$2^{55}$、$2^{112.15}$），从而在逻辑框架内击穿 Beal 猜想（含费马大定理新证明）与 Erdős–Mollin–Walsh 连续强力数猜想。**

---

## 2. 背景声明与核心问题

### 2.1 客观背景说明

2026 年 12 月 11 日至 14 日，OpenAI 在公开仓库 `openai/math` 中集中释放了三组以“算术张量几何（Arithmetic Tensor Geometry, ATG）”为共同引擎的预印本族，即 **Family 382**（周期关系与 Schanuel 猜想）、**Family 383**（有效 Vojta 猜想、有效 $abc$ 猜想、强 Bombieri–Lang 猜想与混合 Shimura 簇有效 Zilber–Pink 猜想）以及 **Family 385**（同时阿代尔比较、射影直线绝对谱高度不等式、Beal 猜想与 Erdős–Mollin–Walsh 猜想）；同期并列发布的还有将其用于 Dedekind $\zeta$ 函数广义黎曼猜想方向的兄弟族 **Family 384**。整套理论的思想源头则可追溯至 2026 年 11 月 24 日发布的先导文稿 *Euclidean geometry in the asymptotic spectrum of tensors*（建立全欧氏平面上相容张量谱泛函与凸包半周长的几何刻画）。

需要郑重声明与[论文阅读第 3 篇](03-openai-synthetic-arithmetic-cohomology-bsd.md)相同的学术立场：OpenAI 明确将这些 AI 辅助生成的预印本及配套 Lean 形式化文件定位为**原始研究数据（raw research data）**，目前仍处于国际数学界与形式化社区的严格审验之中。本导读**不对未经完整同行评议的定理真伪作结论背书**，也不展开 Lean 代码细节，而是直接依据 12 月 11–14 日十篇核心预印本的原始陈述与证明纲要，拆解 ATG 的核心数学定义、不等式机制与三大战线的逻辑链条，并将其逐一锚定到本仓库已有的数论、代数几何与分析章节中。

### 2.2 问题：丢番图与超越数论的三堵高墙

长期以来，丢番图几何与超越数论虽然积累了辅助多项式法、o-极小几何计数、模形式与 Galois 表示等重型武器，却在三条战线上各自撞上了结构性的高墙：

**1. 加法与乘法的极度张力（$abc$、Vojta 与强 Bombieri–Lang）**：对于互素正整数 $a + b = c$，加法约束与乘法素因子分解彼此近乎正交。经典 Baker 对数线性形式（见[数论第 20 章](../../number-theory/docs/20-diophantine-approximation-transcendence.md)）给出的有效上界（Stewart–Yu）停留在 $\log c \ll \operatorname{rad}(abc)^{1/3}(\log\operatorname{rad}(abc))^3$，距离 $c \le K_\varepsilon \operatorname{rad}(abc)^{1+\varepsilon}$ 仍有指数级鸿沟；而在高维簇上，Vojta 截断高度猜想（每个接触素点无论重数多高只计一次，且带精确的判别式系数 $1$，见[数论第 24 章](../../number-theory/docs/24-diophantine-geometry-brauer-manin-chabauty.md)）与 Bombieri–Lang 猜想长期几乎全无无条件进展。即便在曲线情形，Faltings 证明 Mordell 猜想也是非有效的（给不出有理点高度的可计算上界）。

**2. 周期与超越数的代数无关性（Schanuel、周期单值群与 Tarski $\mathbb{R}_{\exp}$）**：Lindemann–Weierstrass 定理处理了代数自变量的指数，Nesterenko 证明了 $\pi$ 与 $e^\pi$ 代数无关，但哪怕是“$e$ 与 $\pi$ 是否代数无关”或“四指数猜想”仍悬而未决。根本困难在于：Hodge 滤过与复周期活在 $\mathbb{C}$ 上的连续复向量空间里，而我们拥有的算术工具（Galois 作用、$p$-进上同调）只能识别有限整格商上的离散算术同构——怎样跨嵌入传递 Hodge 滤过信息，一直缺乏定量桥梁。此外，Macintyre 与 Wilkie 早在 1996 年就将 Tarski 关于实指数域 $(\mathbb{R}, \lt, +, \cdot, \exp)$ 一阶理论可判定性的著名问题归约到了实 Schanuel 猜想（见[数论第 25s 章](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)）。

**3. 显式指数丢番图方程与非典型相交（Beal、Erdős–Mollin–Walsh 与有效 Zilber–Pink）**：一方面，即便退一步假设有效 $abc$ 成立，其给出的往往是天文尺度的指数塔上界（如 $\operatorname{tow}_6(43 \cdot 10^{15})$），对解决具体的指数丢番图方程（如 Beal 猜想 $x^i + y^j = z^k$ 或连续强力数猜想 $n-1, n, n+1$）毫无实战搜索价值——要真正敲掉具体方程，必须拿到**无次数依赖误差、常数小到可计算机穷举**的绝对高度不等式。另一方面，在混合 Shimura 簇的非典型相交（Zilber–Pink 猜想）中，经典 Pila–Wilkie 路线（见[数论第 25s 章](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)）严重依赖难证的大 Galois 轨道下界与 Ax–Schanuel，并且对一般复参数族缺乏一致递归次数界与有效枚举算法。

---

## 3. 核心想法：什么是算术张量几何（ATG）？

算术张量几何最令人意外的起点，不是经典的代数几何或解析数论，而是**计算复杂性理论中的矩阵乘法与 Strassen 渐近谱**。其核心洞察可以浓缩为一句话：把一个多指标代数数组（张量）的各个指标“摆放”在欧氏平面 $\mathbb{R}^2$ 的不同点上，**位置决定了哪些指标允许被同一个局部线性变换联合操控**；由此生出的“共享指标容量”对矩阵就是 $\log\operatorname{rank}$，对高阶张量则成为行列式与秩的真正替代品，既满足乘法可加性，又能承受跨素点比较。

### 3.1 从计算复杂性到数论：张量的平面放置与凸包半周长代价

在首篇基础文稿 *Arithmetic tensor geometry*（Dec 9/11, 2026）中，设 $S \subset \mathbb{R}^2$ 是欧氏平面上非空有限点集。一个**放置张量（placed tensor）**在每个点 $x \in S$ 处放有一个带标准基的有限维向量空间（称每个指标为一条腿 leg；同一处的多个指标可合并为一个张量积空间）。允许的操作是**张量限制（tensor restriction）**，即在每个点 $x \in S$ 独立施加一个线性映射（各点互不通信）。

对任意非空子集 $I \subseteq S$，考虑由 $I$ 中所有点共享同一个 $d$ 值指标的对角张量（又称共享标签 / GHZ 张量）：

$$D_I(d) = \sum_{j=1}^d \bigotimes_{x \in I} e_j,$$

其余 $S \setminus I$ 处补 $1$ 维平凡因子。当 $\lvert I\rvert = 2$ 时称为一根**导线（wire）**。定义 $\Delta(I)$ 为点集 $I$ 的**凸包半周长**（单点取 $0$，线段取其欧氏长度，等价于归一化平均宽度 $W(S) = \frac{1}{2}\int_0^{2\pi} \max_{x \in S}(n(\theta)\cdot x)\,d\theta$）。对若干独立共享指标的张量积 $Y = \bigotimes_\nu D_{I_\nu}(d_\nu)$，定义其**几何代价（总权长）**为（取以 $2$ 为底对数，每比特计一次）：

$$w(Y) = \sum_\nu \Delta(I_\nu)\log_2 d_\nu.$$

这一定义立见威力：

**1. 退化到矩阵就是 $\log_2 \operatorname{rank}$**：若 $I = \{x, y\}$ 相距 $1$，则 $D_I(d)$ 是 $d \times d$ 单位矩阵，代价 $w(D_I(d)) = 1 \cdot \log_2 d = \log_2\operatorname{rank}$。

**2. 等边三角形的 $3/2$ 障碍**：比较两点单位线段上的 $x_1 y_1 + x_2 y_2$ 与单位等边三角形三顶点上的 $x_1 w_1 y_1 + x_2 w_2 y_2$。前者凸包半周长为 $1$，后者凸包周长为 $3$，半周长为 $3/2$！每多张量乘一份拷贝，代价差就多拉大 $1/2$。

先导文稿（Nov 24, 2026）已证明在全平面上存在相容的复张量谱泛函 $H$（在 $\Delta(S) \gt 0$ 上形如 $H = \Delta(S)\log_2 \varphi_S$，其中 $\varphi_S$ 满足限制单调、张量积可乘、直和可加），且对任何共享指标精确给出 $H(D_I(d)) = \Delta(I)\log_2 d$。记 $P(T) = \sup H(T)$ 为全平面相容泛函的逐点上确界。

然而，纯粹的复张量精确限制还无法做数论！在丢番图逼近里，我们常对代数张量 $T$ 乘以恰当的数域元素 $\xi \in K$ 后**取域迹（field trace）**得到有理整数（或 $2^q$ 整除的整数）张量 $G$。此时域迹会同时混入两种误差：来自其他嵌入的小欧氏逼近误差 $L$，以及被 $2^q$ 整除但欧氏范数可以任意巨大的同余项 $G$。*Arithmetic tensor geometry* 的核心定理（Theorem 1.1 与 Corollary 1.2）正是证明了平面谱容量下界在**双误差同时存在**时依然稳健：

设 $Y = Z + G + L$，其中 $Z$ 的元素均为 $2^{-b}\mathbb{Z}$ 的二进有理数（$b \ge 0$ 控制分母位数），$G$ 的元素均属于 $2^q\mathbb{Z}$（$q \ge 1$ 控制整除位数，范数可任意大），$\alpha = \log_2(1 + 3\lVert L\rVert_F / \lVert Y\rVert_F)$，$\beta = b / (b + q)$。当 $\alpha + \beta \lt 1$ 时有**双误差稳定不等式**：

$$(1 - \alpha - \beta) P(Y) - P(Z) \le (\alpha + \beta)\operatorname{diam}(S)\log_2 D_Y + \Delta(S)\log_2 3,$$

其中 $D_Y$ 是 $Y$ 的总分量数。对 $n$ 次张量幂 $Y^{\otimes n} = Z_n + G_n + L_n$，若分母位数满足 $b_n / q_n \to 0$ 且相对欧氏误差 $\lVert L_n\rVert_F / \lVert Y\rVert_F^n \to 0$，并且 $Z_n$ 可表为 $2^{o(n)}$ 个导线积张量限制之和，则至少有一项的导线加权总长满足 $\ge n w(Y) - o(n)$。于是：**即使允许任意大的 $2^q$ 同余扰动和趋零的相对欧氏误差，在单位等边三角形三个顶点共享 $n$ 比特，仍至少需要 $\frac{3}{2}n - o(n)$ 比特的导线容量**！

这一障碍是任何“把点集切成两半算矩阵展平秩（cut rank）”的经典线性代数工具完全看不见的：例如对单位等边三角形上的小 Coppersmith–Winograd 张量 $U = \sum_{j=2}^d (e_1\otimes e_j\otimes e_j + e_j\otimes e_1\otimes e_j + e_j\otimes e_j\otimes e_1)$ 与共享指标 $Y = D_{\{x,w,y\}}(d)$，两者在全部三种非平凡切割下的展平矩阵秩都是 $d$，但 $U$ 只是三根导线之和，从而 $P(U) \le \log_2(d-1) + \frac{3}{2}\log_2 3$，而 $w(Y) = \frac{3}{2}\log_2 d$，两者之差随 $d \to \infty$ 发散到无穷！

将双误差界套进数域域迹（Part IV, Theorems 16.4 & 16.7），即得到 ATG 的第一代数论传递原理：若代数张量 $T$ 在一个嵌入 $\iota$ 处极其逼近高容量目标 $Y$，而在占本地次数比例 $\rho$ 的选定素点处能以 $2^{-Q}$ 精度被谱值严格低于 $w(Y) - g$ 的“多项式证书（polynomial certificates）”逼近，则当 $\rho Q \ge H / g^4$ 时将触发矛盾。

### 3.2 阿代尔比较定理（乘积公式的张量升级）

对单个非零代数数 $c \in K^\times$，数域的**乘积公式**（见[数论第 4s 章](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)与[第 6 章](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)）说 $\sum_v n_v \log\lvert c\rvert_v = 0$（其中 $n_v = [K_v:\mathbb{Q}_{v_0}]/[K:\mathbb{Q}]$）。对矩阵 $\mathrm{diag}(1, p^m)$，模 $p$ 约化把秩从 $2$ 降到 $1$，却分辨不出 $p$ 与 $p^m$；而行列式 $\det \mathrm{diag}(1, p^m)$ 虽能通过 $-m\log p$ 记住素幂深度，却无法推广到长方矩阵或三阶以上张量。

*Adelic comparison for tensors and Hodge filtrations*（Dec 9/11, 2026）的核心定理（Theorem A.1）把乘积公式直接升级到了任意放置张量。设 $K$ 是全虚数域，$F_v(T)$ 为张量 $T$ 在阿基米德素点处的欧氏 Frobenius 范数、在有限素点处的极大值范数（下取自然对数）。定义软极大合成规则

$$\operatorname{soft}_w(a_1, \dots, a_m) = w \log \sum_{j=1}^m e^{a_j / w} \qquad (w \gt 0), \qquad \operatorname{soft}_0 = \max.$$

**阿代尔比较定理（固定数域版，Theorem A.1）**：存在全平面几何张量泛函 $H$（非零标量不变、平面正伸缩一次齐次、张量积可加、张量限制不增、直和按 $\operatorname{soft}_{W(S)}$ 合成），并且对每个尺度参数 $\lambda \gt 0$ 与每个素点 $v$，存在局部泛函 $P_v$ 上的平移不变 Borel 概率分布（在标量处取 $P_v(c) = \lambda\log\lvert c\rvert_v$，算子范数 $\le 1$ 的单点映射不增），使得对每个非零 $K$-张量 $T$ 满足两条黄金不等式：

$$P_v(T) \le H(T) + \lambda \log F_v(T),$$

$$\sum_v n_v \mathbb{E}\bigl[P_v(T)\bigr] - H(T) \ge 0.$$

把第一条改写为局部亏损 $\Delta_v(T) = H(T) + \lambda \log F_v(T) - P_v(T) \ge 0$，两式相减立刻得出：

$$\sum_v n_v \mathbb{E}\bigl[\Delta_v(T)\bigr] \le \lambda \sum_v n_v \log F_v(T) = \lambda\, h(T).$$

这就是**张量版乘积公式**：全局各素点局部测量偏离“几何值 $+$ 范数项”的加权期望亏损总和，严格不超过 $\lambda$ 倍的张量对数高度 $h(T)$！

更进一步，该文用局部泛函构造了“张量表示空间”上的非正曲率度量（Section B）与复插值**输运能量（transport energy）**（Section C），借以度量复向量空间上递减滤过（如 Hodge 滤过）受基变换 $e \mapsto e + f$ 推动的“平方位移”（若 $e \in F^p, f \in F^q$ 且 $q \lt p$，单步位移平方恰记为 $2(p-q)$）。核心障碍在于 Hodge 滤过活在 $\mathbb{C}$ 上，而不同嵌入之间只共享有限整格商上的二进算术同构。作者把滤过编码到格坐标的有限二进制位区间上，并利用椭圆曲线两条 Hodge 线的 theta 函数构造低能量场，最终建立**算术输运定理（Theorem H.1）**：给定带孔射影直线上权 $0$ 极化整 Hodge 结构变分（VHS）、两组复嵌入和有界列容许测试，只要高度满足控制条件，就能在每个尺度从两组嵌入各选一个嵌入，使所有测试的归一化平方位移沿固定非主超滤子具有**完全相同的极限**。这就打通了跨复嵌入搬运 Hodge 滤过下界的通道。

### 3.3 12 月 14 日的升级：同时阿代尔比较与频率区间测量

12 月 11 日的阿代尔比较虽然威力惊人，却仍有两个制约：（1）概率分布依赖固定数域 $K$ 与固定尺度 $\lambda$；（2）应用于丢番图逼近时，容易引入依赖点所在数域次数 $k$ 的 $\frac{1}{2}\log k$ 误差（或巨大的有效常数塔）。

12 月 14 日的 *Simultaneous adelic comparison and arithmetic tensor geometry*（Theorem 1.3）实现了关键的架构升级：直接把几何泛函 $H$ 和每个素数 $p$ 处的概率律提升到整个代数闭包 $\overline{\mathbb{Q}}$ 上，且**同一个几何泛函 $H$、每个素数 $p$ 处唯一的一个 Borel 概率律** $(v, P_1)$（其中 $v \mid p$，$P_1$ 为尺度 $1$ 的局部泛函），通过纯几何重标度公式

$$P_\lambda(T; x) = \lambda P_1(T; x / \lambda) \qquad (\lambda \gt 0)$$

同时统治**全体非零代数整数放置张量 $T$** 和**全体正尺度 $\lambda \gt 0$**！对任意非零整放置张量 $T$（记阿基米德平均对数欧氏范数为 $h_\infty(T) = \frac{1}{[K:\mathbb{Q}]}\sum_{\sigma:K\hookrightarrow\mathbb{C}}\log\lVert \sigma T\rVert_F$），同时成立：

$$P_\lambda(T) \le H(T), \qquad \sum_p \mathbb{E}_{\lambda, p}\bigl[H(T) - P_\lambda(T)\bigr] \le \lambda\, h_\infty(T).$$

特别地，对秩 $q \gt 0$、Smith 不变因子为 $d_1, \dots, d_q$ 的整矩阵 $T$（两端距 $1$），由于幺模变换在每个素数处都可逆且整，立得 $H(T) = \log q$、$P_\lambda(T) = \log\sum_{j=1}^q \lvert d_j\rvert_p^\lambda$，从而给出经典矩阵的**秩-高度不等式**：

$$\sum_p \log \frac{q}{\sum_{j=1}^q \lvert d_j\rvert_p^\lambda} \le \lambda \log\lVert T\rVert_F.$$

当 $\lambda \to \infty$ 时分母趋于模 $p$ 秩，而在有限 $\lambda$ 下每个 Smith 因子精确按 $p^{-\lambda \operatorname{ord}_p(d_j)}$ 计入素幂深度——对角矩阵 $\mathrm{diag}(1, p^m)$ 即使两项互素，在 $p$ 处也产生 $\log\frac{2}{1 + p^{-\lambda m}}$ 的精确亏损！

借助“所有张量共享同一个随机实现”的强性质，作者进一步定义了“在点 $a$ 记录函数 $f(x)$ 的代价” $c_\Pi = \Pi(T') - \Pi(T)$，并在一个有限环序列的双重超滤子极限（先让截断精度 $N \to \infty$，再令尺度参数 $b \to \infty$ 并设频率 $\rho = r/b$）中，引入了只沿上半圆弧扇区 $I$ 计入宽度的**频率区间窗口测量（window measurements）**。一个窗口 $F(n, r) \ge 0$ 在自由环变量上的容量精确由测度积分给出：

$$\int_I \int_0^\infty F(n, r)\,\frac{dr}{r}\,d\omega(n), \qquad d\omega(n) = \frac{(n \cdot e)\,d\theta}{2}.$$

其惊人推论（Theorem 13.7）是：当独立输入在扇区底部（高度 $0$）自由取值时，用窗口 $F$ 去读取多项式 $Q(X) = \sum_\nu c_\nu X^\nu$ 的代价，竟然**只通过其非常数项系数的最小重标度赋值 $\beta = \min_{\nu \neq 0}\lim_b b\,\mathrm{val}(c_{\nu,b})$ 依赖 $Q$**！

紧接着，*Absolute spectral height inequalities on the projective line*（Dec 14, 2026）把这套窗口乘积公式与三个精巧组件拼装，造出了**彻底消除点次数依赖误差的射影直线绝对谱高度不等式**：

**组件一（Fontaine $A_{\mathrm{inf}}$ 一阶提升与两层探测）**：传统 $p$-进邻近（第一层）看估值 $c_v = \lvert \nu_v(x)\rvert$，但重零点与单零点的精细差异藏在一阶导数（第二层）里。利用 Fontaine 环 $A_{\mathrm{inf}}$ 的典范评价 $\theta: A_{\mathrm{inf}} \to \mathcal{O}_{\mathbb{C}_p}$（核由 $\xi = p - \langle p\rangle$ 生成，见[数论第 11 章](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)），对 $t_v \in \{x, 1/x\}$（取整的那个），在 $A_{\mathrm{inf}}[1/p]/(\xi^2)$ 中比较其极小多项式的代数提升 $\tilde t$ 与相容 $p$-幂根乘法提升 $\langle t\rangle$，定义一阶微分系数与截断二层深度：

$$\partial t = \theta\!\left(\frac{\tilde t - \langle t\rangle}{\xi}\right), \qquad d_v = \min\bigl\{c_v,\, \nu_v(\partial t_v)\bigr\}.$$

在未分歧素点处若 $t_v = p^m u$（$u$ 为单位），二项展开给出 $\partial t_v = m p^{m-1}u + p^m \partial u$，故**单零点 $m=1$ 贡献 $d_v = 0$，二重零点 $m=2$（奇素数）贡献 $d_v = \log p$**；而在分歧素点处（如 $t_v^2 = p$），$\partial t_v = 1/(2t_v)$ 产生负值 $d_v = -\frac{1}{2}\log p$——恰好与局部不同理想（different）抵消，从而**自动把全局判别式 $d(F)$ 从不等式里消掉**！

**组件二（对称幂单项式与三次归一化）**：为防止把 $k$ 个共轭拼成矩阵时出现 $\frac{1}{2}\log k$ 误差，作者取偶次 $n$ 的对称幂单项式 $\lambda^i \mu^{n-i}$（$0 \le i \le n$）并赋予阶数 $q_i = n t(u) + a(u)(i - n/2)$。在商度规中逐次正交化，主项被乘以三次因子 $J = \sum_{i=0}^n i(2i - n) = \frac{n(n+1)(n+2)}{6}$，而固定辅助数据的总阶数仅为 $O(n^2)$，除以 $J$ 后一切对数次数损耗在 $n \to \infty$ 极限下灰飞烟灭！

**组件三（进位阶梯函数与 Nyman–Beurling / 经典无零点区域）**：为了同时压低平均阶数 $n t(u)$ 带来的二次型代价，作者用加法进位函数 $\lfloor (U+V)u\rfloor - \lfloor Uu\rfloor - \lfloor Vu\rfloor$ 构造阶梯函数；其 Mellin 变换自带 $\zeta(s)$ 与 Dirichlet $L$-函数因子，借经典显式公式与无零点区域即可证其二次代价趋于零！

最终落地的旗舰不等式（Theorem 1.1）极其干净——对任意非有理代数数 $x \in \overline{\mathbb{Q}} \setminus \mathbb{Q}$，令 $b_T(c, d) = d - \frac{1}{T-1}\bigl(\sqrt{T d_+} - \sqrt{(2c - d)_+}\bigr)^2$，则**无任何次数误差项**地成立：

$$\sum_v n_v\, b_2(c_v, d_v) \lt 2 h_2(x) - 0.8588,$$

$$\sum_v n_v\, b_3(c_v, d_v) \lt 2 h_2(x) - 1.3753 \qquad (\text{若 } x \text{ 全实}),$$

其中 $h_2(x) = \frac{1}{2[E:\mathbb{Q}]}\sum_\tau \log(1 + \lvert \tau x\rvert^2) + \sum_v n_v \max\{0, -\nu_v(x)\}$。其一般版本（Theorem 2.1 与 Theorem 3.3）允许逼近点 $P(u)$ 和阶数 $a(u)$ 在频率区间上随 $u$ 变动，在 Faltings–Wüstholz 半稳定性平衡条件下（或对非有理点修正目标高度后无条件）给出显式绝对高度上界，含阿基米德互反核 $1/\lvert s - s'\rvert$ 与 $1/(s + s')$（$s = 1/u$）。

### 3.4 直观机制：为什么“张量容量下界”能撞碎丢番图反例？

用一句话概括：经典丢番图反证法是**一维标量矛盾**（造一个非零整数 $N$，既满足整除下界又满足阿基米德上界），而 ATG 把矛盾升级为**高维多点张量容量矛盾**——如果存在违反 $abc$/Vojta/Schanuel/Beal 的算术反例，就能把反例的高重数素因子整除性（或周期代数关系）打包进多份探测矩阵/Witt 喷流/频率窗口里，在所有局部素点省下过多的张量容量，最终撞碎平面凸包半周长强加的几何下界或阿代尔比较的高度上限。

| 维度 | 经典辅助多项式法（Roth / Schmidt / Baker） | 经典模形式与 o-极小法（Wiles / Pila–Wilkie） | 算术张量几何（ATG, 2026） |
| --- | --- | --- | --- |
| **核心不变量** | 辅助多项式零点阶与标量乘积公式 | 模形式权/水平，或可定义集有理点计数 $O(T^\varepsilon)$ | 欧氏平面张量谱泛函 $H$（凸包半周长）与局部泛函 $P_v$ |
| **如何检测素点整除** | 标量估值或线性形式绝对值 | 椭圆曲线导子/约化类型 | 局部泛函亏损 $H - P_\lambda$、Witt 喷流（双权重）与 Fontaine 一阶提升 $A_{\mathrm{inf}}/(\xi^2)$ |
| **高阶/多点耦合能力** | 矩阵展平或指标定理（本质受限于线性子空间） | 依赖特殊群结构（$\mathrm{GL}_2$ 模性或 Shimura 单值） | 原生处理三点及以上多腿张量，超越一切二分割展平秩 |
| **全局-局部桥梁** | 标量乘积公式与 Siegel 引理 | 模性提升 $R = \mathbb{T}$ 或大 Galois 轨道下界 | 阿代尔比较定理（全局亏损 $\le \lambda h(T)$）与算术输运 |
| **典型弱点与突破点** | Roth/Schmidt 通常非有效；Baker 对 $abc$ 仅得次指数界 | Pila–Wilkie 缺一般有效界；模方法难泛化至混合高次指数 | 12 月 11 日已打通周期/Vojta/Zilber–Pink；12 月 14 日消去次数误差与天文常数塔 |

---

## 4. 三大应用战线与论证链全景拆解

下表汇总了 2026 年 12 月 11–14 日三大应用战线（Families 382、383、385）的十篇核心预印本及其依赖关系与本仓库前置章节：

| 族别 | 预印本短名（发布批次） | 核心定理与输出 | 上游 ATG 依赖 | 仓库核心前置章 |
| --- | --- | --- | --- | --- |
| **基础 / 382** | *Arithmetic tensor geometry* (12/11) | 平面凸包半周长双误差下界（Theorem 1.1）；数域域迹传递（Theorems 16.4, 16.7） | 11/24 渐近谱欧氏几何 | [抽象代数 07](../../abstract-algebra/docs/07-modules-tensors-categories.md)、[数论 04s](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md) |
| **基础 / 382** | *Adelic comparison for tensors and Hodge filtrations* (12/11) | 固定全虚数域阿代尔比较（Theorem A.1）；Hodge 滤过跨嵌入算术输运（Theorem H.1） | *Arithmetic tensor geometry* | [数论 06](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)、[代数几何 10](../../algebraic-geometry/docs/10-kahler-geometry-hodge-theory.md) |
| **382** | *Schanuel's conjecture* (12/11) | Schanuel 猜想（Theorem 1.1）、指数图微分无关性（Theorem 1.5）、四指数猜想、$\operatorname{Th}(\mathbb{R}_{\exp})$ 可判定性（Cor. 1.4） | *Adelic comparison* + *Monodromy and algebraic relations among periods* | [数论 20](../../number-theory/docs/20-diophantine-approximation-transcendence.md)、[数论 25s](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)、[拓扑 07](../../topology/docs/07-covering-spaces-monodromy-riemann-surfaces.md) |
| **383** | *The abc conjecture* (12/11) | 有效 $abc$ 显式阈值 $\operatorname{tow}_6(10^{15}N)$ 与最小 $K_\varepsilon$ 可计算（Thm A）；移动二元型（Thm B）；标记曲线一致高度（Thm C）；例外二进区间数界（Thm D） | ATG + Witt 喷流双权重 + 有效截断 Vojta | [数论 24](../../number-theory/docs/24-diophantine-geometry-brauer-manin-chabauty.md)、[代数几何 02](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md) |
| **383** | *Vojta's conjecture and strong Bombieri–Lang* (12/11) | 任意维有界次数有效截断 Vojta（Thm A）；Lang 几何猜想与几何开集一致高度（Thm B）；强 Bombieri–Lang 与有限生成环整数点有限性（Thm C） | *The abc conjecture* 算术引理 + 紧致性/证明搜索 + Witt 喷流 | [数论 24](../../number-theory/docs/24-diophantine-geometry-brauer-manin-chabauty.md)、[代数几何 01](../../algebraic-geometry/docs/01-affine-and-projective-varieties.md)、[数论 25s](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md) |
| **383** | *Effective Zilber–Pink for mixed Shimura varieties* (12/11) | 复混合 Shimura 簇最优子簇次数和递归上界 $F_S(d)$（Thm 1.1）；数域上最优子簇、亏格与特殊闭包完全枚举算法（Thm 1.2） | *Adelic comparison* + 周期有限精度比较 + 紧致性搜索 | [代数几何 10](../../algebraic-geometry/docs/10-kahler-geometry-hodge-theory.md)、[数论 25s](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md) |
| **基础 / 385** | *Simultaneous adelic comparison and arithmetic tensor geometry* (12/14) | $\overline{\mathbb{Q}}$ 全尺度单一概率律同时阿代尔比较（Thm 1.3）；有限环极限窗口测量与多项式代价定理（Thm 13.7） | *Arithmetic tensor geometry* + *Adelic comparison* | [数论 04s](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)、[分析 01](../../analysis-pde/docs/01-measure-lebesgue-lp.md) |
| **385** | *Absolute spectral height inequalities on the projective line* (12/14) | 无次数依赖误差的射影直线绝对谱高度不等式：两层显式常数（Thm 1.1）与频率变动一般版（Thm 2.1, 3.3） | *Simultaneous adelic comparison* + Fontaine $A_{\mathrm{inf}}$ + 对称幂/进位函数 | [数论 11](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)、[数论 17](../../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)、[数论 20](../../number-theory/docs/20-diophantine-approximation-transcendence.md) |
| **385** | *Beal's conjecture and primes of order three* (12/14) | Beal 猜想（Thm 1.1，含 FLT 新证明）；3-满/4-满和界 $M \lt 2^{57}$（Thm 1.2）；Eisenstein 4-满界 $M \lt 2^{55}$（Thm 1.3）；正 Nagell–Ljunggren 与有号有理 Catalan 唯一解 $9-8=1$ | *Absolute spectral height inequalities*（$6$ 次与 $12$ 次覆叠） | [抽象代数 02](../../abstract-algebra/docs/02-rings-ideals-primes.md)、[数论 07s2](../../number-theory/docs/07s2-mod-p-galois-representations-serre-conjecture.md) |
| **385** | *The Erdős–Mollin–Walsh conjecture and gaps in powerful progressions* (12/14) | 无三个连续强力数且 $d \ge 3$（Thm 1.1）；间隙下界 $d \gt n^{1-3/\sqrt{10}}/52$ 与单素因子下界（Thm 1.2）；非 Wieferich 素数下界（Cor. 15.16） | *Simultaneous adelic comparison* + 窗口乘积公式 + $12$ 次覆叠 + Chebotarev | [数论 18](../../number-theory/docs/18-class-field-theory-chebotarev.md)、[数论 17](../../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)、[拓扑 07](../../topology/docs/07-covering-spaces-monodromy-riemann-surfaces.md) |

### 4.1 战线一（Family 382）：周期单值群、Schanuel 猜想与 Tarski 实指数问题

Family 382 的主轴是将 ATG 的跨嵌入 Hodge 滤过比较，通过中间核心桥梁文稿 *Monodromy and algebraic relations among periods*（单值群与周期代数关系，面向 Grothendieck 周期猜想架构），转化为超越数论的王冠——**Schanuel 猜想**（*Schanuel's conjecture*, Dec 9/11, 2026）。

**第一步：把 Schanuel 猜想重述为指数图上的 Kähler 微分无关性**。对任意 $z = (z_1, \dots, z_m) \in \mathbb{C}^m$，定义 Kähler 微分空间 $\Omega^1_{\mathbb{C}/\mathbb{Q}}$ 中的形式

$$w(z_j) = dz_j - \frac{d(e^{z_j})}{e^{z_j}} \in \Omega^1_{\mathbb{C}/\mathbb{Q}}.$$

解析上 $e^z$ 满足链式法则，但一般的抽象域导子 $\delta: \mathbb{C} \to \mathbb{C}$ 并不必连续或尊重指数求导。Theorem 1.5 断言：**$w(z_1), \dots, w(z_m)$ 的复线性张成维数恰好等于 $\operatorname{rk}_{\mathbb{Q}}(z)$**（等价地，对任意加性映射 $f: \mathbb{C} \to \mathbb{C}$ 存在域导子 $\delta$ 使 $\delta z - \delta(e^z)/e^z = f(z)$）。由于所有 $w(z_j)$ 都落在 $\mathbb{C} \cdot d\mathbb{Q}(z, e^z)$ 中，其维数立给 Schanuel 猜想（Theorem 1.1）：

$$\operatorname{trdeg}_{\mathbb{Q}}\mathbb{Q}(z_1, \dots, z_m, e^{z_1}, \dots, e^{z_m}) \ge \operatorname{rk}_{\mathbb{Q}}(z).$$

**第二步：路径积分周期化与最小反例的留数归约**。把 $z_j$ 写作沿路径 $u = \exp(s z_j)$（$0 \le s \le 1$）的周期积分 $z_j = \int_1^{e^{z_j}} \frac{du}{u}$（对应不含阿贝尔部分的 $1$-动机周期，见[代数几何第 7 章](../../algebraic-geometry/docs/07-grothendieck-motives.md)），并添入回路周期 $\theta = 2\pi i$。假设存在最短反例 $(\theta, z_1, \dots, z_s)$：

- 若所有终点 $y_j = e^{z_j}$ 均为代数数，则在 $2$-进相对同调上，Galois 群把绕 $0$ 回路伸缩、把其他路径加上回路的倍数。利用 *Monodromy and algebraic relations among periods* 的**不动直线测试（fixed line test, Cor. 7.2）**，直接排除一切非零多项式关系（Section 3）。
- 若存在超越终点，则让 $(t, z, y)$ 在原始点处的代数关系簇上变动，定义仿射群映射 $(a, b) = (t/\theta, (z - \log y)/\theta)$。作者在 Section 2 证明：只要局部像包含某个代数子群的芽（且有某个终点在其原像上非恒定变化），就能在射影模型的零极点除子上对有理微分 $dy/y - dz + \theta\,db$ 取**留数**，制造出一个首坐标为 $0$ 的非零整向量，与反例的极小性矛盾！

**第三步：ATG 截断消失阶对比锁死子群芽**。如何证明局部像确实包含算术单值子群的芽？用邻近解析分支及共轭代数点逼近原始点，在算术单值群 $G$（维数 $h$）上取次数 $\le d$ 的多项式空间（维数 $\asymp d^h$），并以 $Ld$ 为阈值截断它们在“$G$ 与局部像的交”上的消失阶：

- *几何下界（Section 5）*：如果 $G$ 的芽**不**包含在局部像内，交集上阶 $\lt j$ 的独立 Taylor 系数仅有 $O(j^{h-1})$ 个，导致除 $O_L(1/d)$ 比例外几乎所有基向量的截断消失阶都顶到 $Ld$，平均截断消失阶 $\ge Ld - O_L(1)$。
- *算术上界（Section 6）*：调用 *Adelic comparison* 与 *Monodromy* 的跨共轭点 Hodge/喷流滤过比较（Proposition 7.1），得出平均截断消失阶 $\le Cd$，其中常数 $C$ **与 $d$ 和 $L$ 均无关**！
- 取 $L \gt C$ 再令 $d$ 足够大，上下界直接碰撞，强迫 $G$ 的芽落入局部像中，反例崩塌。

**第四步：超越数论与模型论的连锁收割**。由 Theorem 1.1 立刻推出（对应[数论第 20 章](../../number-theory/docs/20-diophantine-approximation-transcendence.md)与[第 25s 章](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)）：

- **Corollary 1.2**：$e, \pi, \log\pi, e^\pi, \pi^e$ 在 $\mathbb{Q}$ 上代数无关（以及 $\pi, \log 2, 2^\pi$ 和 $e, e^e$ 代数无关）；
- **Corollary 1.3**：非零代数数的 $\mathbb{Q}$-线性无关对数必代数无关（特别地，$\pi$ 与全体素数的实对数代数无关），并由此推出**四指数猜想**及其**强四指数猜想**；
- 迭代指数闭包 $E$ 与迭代对数闭包 $L$ 在 $\mathbb{Q}$ 上线性无交（特别地 $E \cap L = \overline{\mathbb{Q}}$，$\pi \notin E$，$e \notin L$）；
- **Corollary 1.4（Tarski 实指数问题）**：对实元组应用 Schanuel 猜想给出实 Schanuel 猜想；结合 Macintyre–Wilkie 与 Berarducci–Gallinaro 的完备公理化定理，**一阶理论 $\operatorname{Th}(\mathbb{R}, \lt, +, \cdot, \exp)$ 可判定**，且由“有序域公理 $+$ 可定义完备性 $+$ $\exp' = \exp, \exp(0) = 1$”完备公理化！

（注：在 Family 382 更广泛的 12 月周期-单值群计划中，同一套跨嵌入 Hodge 滤过输运机制也被用于探索 $p$-进周期、Mumford–Tate、奇 $\zeta$ 值及 Leopoldt/Gross–Kuz'min 等周期无关性方向；上述复 Schanuel、四指数与 Tarski 实指数可判定性则是在 *Schanuel's conjecture* 文稿内直接完整陈述并推导的核心结果。）

### 4.2 战线二（Family 383）：有效 Vojta、有效 $abc$、强 Bombieri–Lang 与有效 Zilber–Pink

Family 383 的三篇重磅预印本在 12 月 11 日同步落地，呈现出一个极具特色的**双轨互锁结构**：一方面通过 Witt 喷流与 ATG 障碍直接证明定量的 $abc$ 与 Vojta 高度不等式，另一方面创造性地用**一阶逻辑紧致性 $+$ 递归证明搜索**把“单点无穷大高度非标准反例的矛盾”转化为**有效可计算算法**！

#### 4.2.1 有效截断 Vojta 猜想与强 Bombieri–Lang

在 *Vojta's conjecture and strong Bombieri–Lang* 中，设 $X/K$ 是数域上的光滑真整簇，$D$ 是（可为空的）既约正规交叉除子，$A$ 是大线丛（big line bundle），$S$ 为含阿基米德素点的有限素点集。对 $x \in (X \setminus D)(\overline{K})$，记 $F = K(x)$，对数根判别式 $d(F) = \frac{\log\lvert\operatorname{Disc} F\rvert}{[F:\mathbb{Q}]}$，截断接触计数函数

$$N^{(1)}_S(D, x) = \frac{1}{[F:\mathbb{Q}]} \sum_{\substack{w \nmid S_0 \\ x \bmod w \in D}} \log \#\kappa(w)$$

（每个接触素点无论重数或穿越多少分量均只计一次）。

**Theorem A（任意维有效截断 Vojta 不等式）**：给定任意次数上界 $r \ge 1$ 和有理容差 $\varepsilon \gt 0$，可有效计算一个真闭 $K$-子集 $Z \subsetneq X$（含 $D$）和正整数 $C$，使得对一切 $[F:K] \le r$ 的 $x \in (X \setminus Z)(\overline{K})$ 均有

$$h_{K_X + D}(x) \le d(F) + N^{(1)}_S(D, x) + \varepsilon h_A(x) + C.$$

其有效化机制非常精妙：直接枚举候选对 $(Z, C)$ 并在固定递归理论中搜索证明。如果搜索永不终止，由于有限个真闭集的并仍为真闭集，由 Gödel 完备性与紧致性定理必存在一个非标准模型，其中仅含**唯一一个**高度 $H = h_A(x)$ 大于一切标准整数的反例点 $x$，避开所有标准真闭子集并违背所有标准常数 $C$。作者用同余构造一批“辅助点”复现所需整除性，编码为两个行支撑不交的整矩阵 $S_1, S_2$（$S_2$ 的元素公因子远大于 $S_1$ 的最大元素）并在模拟素数 $\ell$ 处用辅助元组 $z_i$ 处的小矩阵 $D_i$ 逼近 $S_1 - S_2$；随后在任意大素数 $p \equiv 1 \pmod 4$ 处构造截断 Witt 环喷流多项式矩阵 $G$ 满足 $G S_1 \equiv I$（在 $z_*$ 处）与 $G D_i \equiv 0$（在每个 $z_i$ 处），最终撞上 ATG 障碍，证明 $h_{K_X + D}(x) \le N^{(1)}(D, x) + d_F + o(H)$，从而强制证明搜索必定停机！

**Lang 几何猜想与统一几何开集（Theorem 14.1 & Theorem B）**：对特征 $0$ 射影对数一般型偶 $(X, D)$，定义 $E(X, D)$ 为 $D$ 与所有不具相对对数一般型的正维闭子簇的并。作者证明 $E(X, D)$ 是真闭子集，且对任意丰富线丛 $H$，所有与 $U = X \setminus E(X, D)$ 相交的正维子簇 $Y$ 的解奇 $f: V \to Y$ 满足一致正下界 $\tau = \inf_{Y,f}\sup\{t \ge 0 : K_V + \Delta - t f^* H \text{ 伪有效}\} \gt 0$。于是只需在每个被 Theorem A 剔除的更低维子簇上递归下降（维数严格递减），就在**唯一一个纯几何开集 $U$** 上得到丰富高度界 $c h_H(x) \le d(F) + N^{(1)}_S(D, x) + O_{r,c}(1)$（$0 \lt c \lt \tau$）。

**Theorem C（强 Bombieri–Lang 与整数点有限性）**：利用专门化（specialization）论证，把数域上的高度界（Northcott 有限性）推进到特征 $0$ 任意有限生成域 $K'/K$ 与有限生成 $\mathbb{Z}$-代数 $A$：当 $D = \emptyset$ 时 $U(K')$ 有限；一般情形 $U(K')$ 中的 $A$-整数点有限。结合 Caporaso–Harris–Mazur 定理，由此立得固定数域上固定亏格 $g \ge 2$ 光滑射影曲线有理点数目的**一致上界**！

#### 4.2.2 有效 $abc$ 猜想与双权重 Witt 喷流直接证明

*The abc conjecture* 提供了两条互补路线：

**路线 1（特化有效截断 Vojta 至三标记直线 $\mathbb{P}^1 \setminus \{0, 1, \infty\}$）**：取 $D = [0] + [1] + [\infty]$，$K_{\mathbb{P}^1} + D \sim \mathcal{O}(1)$，得到 **Theorem A（有效 $abc$）**：对任意实数 $\varepsilon \gt 0$，令 $N = 1 + \lceil 1/\varepsilon\rceil$，记 $\operatorname{tow}_0(t) = t$、$\operatorname{tow}_{j+1}(t) = 2^{\operatorname{tow}_j(t)}$，则对一切互素正整数 $a + b = c$ 成立

$$c \le \max\bigl\{\operatorname{tow}_6(10^{15} N),\; \operatorname{rad}(abc)^{1+\varepsilon}\bigr\},$$

且对任意有理 $\varepsilon \gt 0$，最小可能常数 $K_\varepsilon$ **可有效计算**。

**路线 2（独立的二进高度区间直接证明，Theorem D）**：不经紧致性搜索，直接证对 $0 \lt \eta \lt 1$，含反例 $\log\operatorname{rad}(abc) \le (1-\eta)\log c$ 的双指数高度区间 $I_j = [2^{2^j}, 2^{2^{j+1}})$（即 $\log_2 c$ 的二进区间 $[2^j, 2^{j+1})$）个数至多为 $\exp(\exp(\exp(10^{12}/\eta)))$。其构造精巧绝伦：
- 对每个反例三元组，按素幂模 $E$ 分解 $x = \prod_{e=1}^E G_{x,e}^e$，造出三个整**探测矩阵（probes）** $S_{i,1}, S_{i,2}, S_{i,3}$，使阿基米德处取 $a$ 探测、每个素数处取整除项探测的极小值总和满足算术节省 $\frac{1}{T}\sum_v \min_\ell \log\lVert S_{i,\ell}\rVert_v \le -\frac{\eta H_i}{4}$；
- 将编码元组看作 $\mathbb{F}_p$ 上长度为 $s$ 的截断 **Witt 向量**，赋予坐标 $\Delta_j$ **两个权重**——次数权 $p^j$ 与**能量权 $j p^j$**。在能量约束下，几乎所有单项式自然把约一半次数预算分给第一个变量，从而能同时在 $X, Y, X+Y$ 三个方向及 $V^e$ 幂次替换下令低阶系数归零，造出满足 $G S_{i,1} \equiv G S_{i,2} \equiv G S_{i,3}$ 与目标处 $G S_{i^*,1} \equiv I$ 的 Witt 喷流多项式矩阵 $G$；
- 经 Koszul 复形极化与上单位三角群编码为解码器（decoder），撞上有限素点与特征零之间的 ATG 障碍（Theorem 2.1）！

此外，文稿将三点标记推广为**移动二元无平方形式（Theorem B）**与有界次数数域上的**标记曲线一致高度不等式（Theorem C）**：对次数 $N$、亏格 $g$ 曲线 $C \subset \mathbb{P}^m_K$ 及有限 Galois 稳定标记点集 $D$，

$$\left(\frac{2g - 2 + \#D}{N} - \eta\right) h(P) \le N^{(1)}_{D,K}(P) + O(H + \delta_K),$$

用可控次数的线性投影与 Riemann–Hurwitz 取代固定 Belyi 映射，一举覆盖任意固定数域上的 $abc$ 猜想。

#### 4.2.3 混合 Shimura 簇的有效 Zilber–Pink 猜想

在 *Effective Zilber–Pink for mixed Shimura varieties* 中，设 $S$ 是复混合 Shimura 簇。对不可约可构子集 $Z \subseteq S$，记其最小包含特殊子簇（特殊闭包）为 $S_Z$，特殊维数（amplitude）为 $a(Z) = \dim S_Z$，**亏格（defect）**为 $\delta(Z) = a(Z) - \dim Z$。按 Habegger–Pila 定义，局部闭集 $Y \subset S$ 中的相对闭不可约子簇 $Z$ 称为**最优的（optimal）**，若对一切严格更大的相对闭不可约 $Z \subsetneq W \subseteq Y$ 均有 $\delta(Z) \lt \delta(W)$；记最优子簇全集为 $\mathcal{O}(Y)$。

**Theorem 1.1（复一致递归次数界）**：固定局部闭射影嵌入的复混合 Shimura 簇 $S$，存在递归函数 $F_S$，使对**任意**次数 $\le d$ 的复不可约局部闭子簇 $Y \subseteq S$（**不要求 $Y$ 定义在 $\overline{\mathbb{Q}}$ 上**），全部最优子簇（含最优孤立点）的次数之和满足

$$\sum_{Z \in \mathcal{O}(Y)} \deg Z \le F_S(d).$$

**Theorem 1.2（数域有效枚举）**：在同余水平连通分支的典范 $\overline{\mathbb{Q}}$-模型上，对数域上给定的局部闭集 $X \subseteq S$（甚至可约），存在算法**列出 $X$ 的全部复最优子簇、各自亏格与特殊闭包**。

**与经典 o-极小 Pila–Wilkie 路线的本质分野**（对照[数论第 25s 章](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)）：经典路线（Pila–Tsimerman、Pila–Shankar–Tsimerman、Habegger–Pila、Daw–Orr）在复基本域上用 o-极小计数定理（$O(T^\varepsilon)$）与大 Galois 轨道下界（$T^{\delta}$）对撞，往往只能先处理 André–Oort（特殊点 $a(x)=0$）或低维特例，且难以处理超越参数族和有效枚举。ATG 路线完全绕开了 o-极小计数：

1. **几何归约到 $\overline{\mathbb{Q}}$ 上的单一乘积簇 $X_d$**：用 $S$ 内曲线 $C \to \mathbb{A}^1$ 参数化次数 $\le d$ 的全部方程组，形成参数空间 $B = C^t$ 上的族，并在 $(t+1)$ 重纤维幂闭包 $X_d \subset S^N$（定义在 $\overline{\mathbb{Q}}$ 上，与纤维参数 $b$ 无关！）中利用乘积投影下特殊维数落差的单调性 $a(A) - a(\pi A) \le a(B) - a(\pi B)$，证明 $\sigma(Y) \le \sigma(X_b) \le \sigma(X_d)$；
2. **有限精度周期比较 $+$ ATG Hodge 张量高度界**：对 $X_d$ 的每个最优子簇 $Z$，记 $u$ 为其次数、Chow 点域次数、对数高度与泛型 Hodge 张量整基界 $H$ 四者之最大。若 $u$ 无界，则测试增长慢于 $u$ 任意正幂的多项式方程，在周期图上小位移成精确标架轨迹，投影得包含 $Z$ 的代数簇 $Y$；用周期微分秩给出 $d_Y + \dim Z \le \dim Y + d_Z$ 即 $\delta(Y) \le \delta(Z)$，由最优性迫使 $Y = Z$，再以 ATG 的 Hodge 张量高度估计（Sections 9–16）反压出四项均 $\le u^{o(1)}$ 的矛盾！
3. **紧致性证明搜索有效化**：把矛盾搬进一阶模型，令搜索停机输出递归函数 $F_S(d)$ 与枚举算法。

### 4.3 战线三（Family 385）：绝对谱高度不等式、Beal 猜想与 Erdős–Mollin–Walsh

为什么有了 12 月 11 日的有效 $abc$，还需要 12 月 14 日的 Family 385？答案在 *Beal's conjecture and primes of order three* 的引言里写得一清二楚：对双曲指标 $(i,j,k)$（即 $\frac{1}{i} + \frac{1}{j} + \frac{1}{k} \lt 1$，例如 $(3,3,4)$）套用有效 $abc$（取 $\varepsilon = 1/42$），得到的上界是

$$M = z^k \le \operatorname{tow}_6(43 \cdot 10^{15}),$$

这是六层 $2$ 的指数塔，远超全宇宙任何计算机的穷举能力！Family 385 的全部魔力就在于用 **12 月 14 日的绝对谱高度不等式**（无次数误差、常数显式且极小）直接取代 $abc$，把丢番图大猜想的上界压到 $2^{55}$–$2^{127}$ 的实战计算区间，一举封杀！

#### 4.3.1 Beal 猜想、费马大定理新证明、Nagell–Ljunggren 与有号有理 Catalan

在 *Beal's conjecture and primes of order three*（Dec 14, 2026）中，称互素非零整数满足 $T_1 + T_2 + T_3 = 0$ 为**本原和**，记 $M = \max_i \lvert T_i\rvert$，称非零整数为 **$r$-满（$r$-full）**若其每个素因子指数均 $\ge r$，记 $P(T) = \prod_{p \ge 5,\, v_p(T) = 3} p$ 为指数恰等于 $3$ 的大素因子积。

**关键几何构造**：对本原和 $A = B + C$，考察射影直线 $\mathbb{P}^1$ 在 $-B/C$ 上方的两个固定覆叠 $D$（$6$ 次）与 $X$（$12$ 次），纤维点的平均高度分别为 $H/6$ 与 $H/12$（$H = \log M$）。两个覆叠都把整除性转化为源坐标 $U$ 逼近正六边形顶点 $U^6 = 1$（换坐标后六个目标全为有理点）。向这两个覆叠套用 *Absolute spectral height inequalities*（Theorem 3.3），并特别利用 $p=2,3$ 处频率 $z$ 与 $pz$ 的核限制增益，证得核心显式定理：

**Theorem 1.2（三阶素因子界）**：对任意三个 $3$-满整数的本原和，

$$M \lt 2^{65} P(T_i T_j)^{37500/5027} \quad (i \neq j), \qquad M \lt 2^{42} P(T_1 T_2 T_3)^{17550000/4362877}.$$

若其中至少两项的每个非 $3$ 素因子指数都 $\ge 4$，则 **$M \lt 2^{57}$**！（推论 Corollary 7.3 连同计算彻底排除了三个 $4$-满整数的本原和，解决 Erdős 的一个旧问题。）

**Theorem 1.3（Eisenstein 整数环 $E = \mathbb{Z}[\zeta]$，$\zeta = e^{2\pi i/3}$）**：任意三个 $4$-满 Eisenstein 整数的本原和满足 $H \lt 37.54$，即 **$M \lt 2^{55}$**！

由此 **Beal 猜想（Theorem 1.1）**——正整数方程 $x^i + y^j = z^k$（$i, j, k \ge 3$）必有公共素因子——只需四步收官：

1. **至多一个指数等于 $3$**：至少两项是 $4$-满数，由 Theorem 1.2 立得 $z^k \lt 2^{57}$。Lemma 2.1 在无符号 64 位整数范围内直接枚举全部幂集（$\lvert S\rvert = 23{,}299$，$\lvert T\rvert = 546{,}773$，共 $2.71\times 10^8$ 对），确认本原命中数为 **$0$**！
2. **至少两个指数等于 $3$（归约为 $x^3 + y^3 = z^k$）**：在 Eisenstein 整数环中做 Gauss 分解 $x^3 + y^3 = (x+y)(\zeta x + \zeta^2 y)(\zeta^2 x + \zeta y)$，三因子之和为 $0$。消去可能出现的 $\rho = 1 + 2\zeta$ 公共因子后，当 $k \ge 4$ 时三项皆为 $4$-满 Eisenstein 整数，由 Theorem 1.3 得 $7^k \le Q/3^j \le M^2 \lt e^{75.08}$，故 **$k \le 38$**！
3. **$k = 3$**：经典 Euler–Gauss 模 $3$ 无穷递降法（Lemma 2.3）；$k = 4, 5$：引用 Bruin 已知结果；素数 $k \ge 7$：直接对因子提取 $k$ 次根后取域迹，利用高度界得小因子再以同余彻底排除（Lemma 2.4，亦可直接落入 Chen–Siksek $k \le 10^9$ 已知区间）。
4. **附带收割三大经典定理**：
   - 取 $i = j = k \ge 3$ 即得**费马大定理的独立新证明**（完全不经 Wiles 的椭圆曲线模性与 Taylor–Wiles 补丁法，对照[数论第 7 章](../../number-theory/docs/07-modular-forms-and-modularity.md)与[第 7s2 章](../../number-theory/docs/07s2-mod-p-galois-representations-serre-conjecture.md)）；
   - 在覆叠 $D$ 上放宽 $C$ 的 $1, 2$ 阶素因子，推出 $x \ge 2, n \ge 12$ 时纯元数 $N_n(x) = (x^n-1)/(x-1)$ 必有 $1$ 阶或 $2$ 阶素因子，完成**正整数 Nagell–Ljunggren 分类**（唯一满足 $(x^n-1)/(x-1) = y^q$ 且 $x,y \gt 1, n \gt 2, q \ge 2$ 的解只有 $121 = (3^5-1)/2, 400 = (7^4-1)/6, 343 = (18^3-1)/17$）；
   - 结合 Beal 猜想与平方情形，完整解决**有号有理 Catalan 方程** $\epsilon x^i + \delta y^j = 1$（$x, y \in \mathbb{Q}^\times$, $\epsilon, \delta \in \{\pm 1\}$, $i,j \ge 2$, $(i,j) \neq (2,2)$）：交换项次序后**唯一解只有 $9 - 8 = 1$**！

#### 4.3.2 Erdős–Mollin–Walsh 连续强力数猜想与强力等差数列间隙

如果一个正整数的每个素因子指数都 $\ge 2$（即 $2$-满数），称其为**强力数（powerful integer）**，可唯一写成 $r^2 s^3$（$s$ 无平方因子）。由 Pell 方程 $u^2 - 8v^2 = 1$ 可知存在无穷多对连续强力数（如 $8, 9$），但 Erdős 与 Mollin–Walsh 猜想**不存在三个连续强力数**。

*The Erdős–Mollin–Walsh conjecture and gaps in powerful progressions*（Dec 14, 2026）不仅证明了这一猜想，还一并处理了任意公差 $d$ 的三项强力等差数列 $n - d, n, n + d$（$n \gt d \gt 0$）：

**核心几何覆叠与 Fontaine 一阶提升侦测**：令 $x = n/d$，考虑 $12$ 次覆叠

$$z^6 - z^{-6} = 2 i x, \qquad z^6 = i x + \eta, \qquad \eta^2 = 1 - x^2.$$

**中心项探测（$0$ 上方）**：在 $0$ 上方有 $12$ 个 $12$ 次单位根，直接以全重数捕获中心项 $n$ 的素因子。

**邻项强力性探测（$\pm 1$ 上方）**：在 $\pm 1$ 上方有 $2$ 阶分歧，正是检测邻项 $n \pm d$ 是否“强力”的探针！在 $d = 1$ 时 $\eta^2 = 1 - n^2 = p^r c$（$p \gt 3, p \nmid c$）。对 Fontaine 一阶提升环（$\xi = p - [p^\flat], \xi^2 = 0$）做二项展开与平方差分解：

$$2\eta\,\theta\!\left(\frac{\eta - [\eta^\flat]}{\xi}\right) = \theta\!\left(\frac{\eta^2 - [\eta^\flat]^2}{\xi}\right) = r p^{r-1} c + p^r u.$$

除以 $2\eta$（估值 $r/2$）后，**当 $r \ge 2$（强力！）时估值 $\ge r/2 - 1 \ge 0$ 不产生分母；而当 $r = 1$（单素因子！）时右端是单位，估值恰为 $-1/2$ 出现分母**！

配合频率带宽 $[a, b]$（取 $a = 3/(8b)$）上的窗口乘积公式与移动素数区间上的 Lagarias–Odlyzko Chebotarev 密度估计（见[数论第 18 章](../../number-theory/docs/18-class-field-theory-chebotarev.md)），当 $n = r^2 s^3$ 强力时，$s$ 中奇数次素因子至少 $3$ 次，额外贡献 $3 A_0 \log s$ 增益，从而给出：

**Theorem 1.2（显式间隙与单素因子积下界）**：令 $\beta = 1 - 3/\sqrt{10} \approx 0.0513$ 与 $\chi = 5/3 - \sqrt{5/2} \approx 0.0855$（最优带宽 $b = 1 + \sqrt{5/8}$），则对任何三项强力等差数列 $n-d, n, n+d$ 均有

$$d \gt \frac{n^\beta}{52},$$

且对任意 $N \ge 2$，单素因子积满足 $P(N-1)P(N)P(N+1) \gt N^\chi / 1173$ 与 $P(N)P(N^2-1) \gt N^\chi / 2345$；并由此推出 **Corollary 15.16**：对任意底数 $a \ge 2$，不超过 $X$ 的**非 Wieferich 素数**（$p^2 \nmid a^{p-1} - 1$）个数超过 $0.119 \frac{\log X}{\log a} - 11$！

**Theorem 1.1（Erdős–Mollin–Walsh 与步长 $d = 2$）**：改取 $b = \sqrt{3}$ 换取更小的加性常数，对 $d = 1$（必有 $4 \mid n$）得到 $n s^3 \lt 2^{112.15}$，对 $d = 2$（必有 $n$ 为奇数）得到 $n s^3 \lt 2^{127.35}$。虽然 $s$ 已有少于 $300$ 万种选择，但 $s = 1$ 时仍有超 $2^{55}$ 个平方中心；作者巧妙地将 $d(n+d)$ 写成 $d + r s\sqrt{-ds}$ 的范数，在**一对理想格（ideal lattices）**中把 $n + d = u^2 v^3$ 的两因子实现为归一化范数向量，利用 $\min(u, v) \le (n+d)^{1/5}$ 把搜索压进可行范围，穷举出全部 $46$ 对（$d=1$）与 $15$ 对（$d=2$）强力对，验证**无一能延拓成三元组**，由此确立 $d \ge 3$（特别地，连续强力数最长只有 $2$ 个）！

---

## 5. 结论总览与“经典底座 vs 新构造”边界

为便于研读原文时把脉核心创新与审验重点，下表把整套 ATG 系列中的**经典既定数学底座**与 **OpenAI (2026) 的新构造/关键审验靶点**清晰切分：

| 层面 | 经典数学底座（仓库已覆盖或标准文献） | ATG 系列的新构造（审验与研读焦点） |
| --- | --- | --- |
| **代数与几何工具** | Strassen 渐近谱与张量限制、量子泛函（Christandl–Vrana–Zuiddam）、凸体平均宽度、Koszul 复形、Smith 标准型 | 全欧氏平面相容谱泛函的**双误差稳定界**（$2^q$ 整除 $+$ 相对欧氏误差）；$\overline{\mathbb{Q}}$ 全尺度单一概率律**同时阿代尔比较**；有限环双超滤子极限中的**频率窗口测量** |
| **算术与局部-全局** | 数域乘积公式、Hasse–Minkowski、Fontaine 环 $A_{\mathrm{inf}}$ 与一阶微商、不同理想与判别式、Lagarias–Odlyzko 有效 Chebotarev | 张量版乘积公式（期望亏损 $\le \lambda h_\infty$）；用 $A_{\mathrm{inf}}/(\xi^2)$ 一阶提升与局部不同理想精确消去判别式；对称幂三次归一化 $J \asymp n^3/6$ $+$ 进位函数 Mellin 变换彻底消除次数依赖误差 |
| **周期与模型论** | 极化 VHS、Hodge 滤过、Griffiths–Schmid 横截性、1-动机周期、Macintyre–Wilkie 归约、Berarducci–Gallinaro 公理化、Gödel 完备性/紧致性 | 二进制位区间编码 Hodge 滤过与低输运能量场；跨嵌入**算术输运定理**；截断消失阶上下界对撞锁死单值子群芽；“非标准无穷高单反例 $+$ 同余辅助点 $+$ 递归证明搜索”的有效化范式 |
| **丢番图与具体方程** | Vojta 字典、Mason–Stothers、Belyi 映射与 Riemann–Hurwitz、Caporaso–Harris–Mazur、Eisenstein 整数分解、Euler–Gauss 立方递降、理想格短向量枚举 | Witt 向量**双权重（次数 $p^j$ $+$ 能量 $j p^j$）**三方向喷流与解码器；乘积簇 $X_d$ 特殊维数落差单调性与有限精度周期比较（绕开 Pila–Wilkie）；$6$/$12$ 次覆叠上的绝对谱高度不等式把 Beal 与 EMW 压入 $2^{57}$/$2^{112}$ 穷举区 |

需要特别提醒读者：从数学审验视角看，这套体系最厚重、也最需要逐行核查的硬核关节主要集中在四处：
1. *Arithmetic tensor geometry* 第三部分（Sections 9–15）按维数归纳构造模谱平直空间（modular spectral flats）时的分母与绝对误差控制；
2. *Adelic comparison*（Sections D–H）中用椭圆 theta 场把复 Hodge 滤过编码到有限二进制格商并经非主超滤子保限的输运能量估计；
3. *Vojta* / *abc* / *Zilber–Pink* 中把一阶逻辑非标准模型内的代数几何、Witt 喷流解码器与有限精度周期扰动无缝衔接的论证；
4. *Simultaneous adelic comparison* 与 *Absolute spectral height inequalities*（Parts II–IV）中双超滤子频率窗口测度、树状乘法门校准（Theorem 7.4）以及对称幂进位函数的显式数值常数核算。

---

## 6. 前置知识清单（仓库内按主题导航）

按研读 ATG 系列的逻辑顺序，可直接跳转至本仓库以下已有章节补齐前置底座：

- **张量、多线性代数与环论底座**：
  - [抽象代数第 7 章（模、张量与范畴）](../../abstract-algebra/docs/07-modules-tensors-categories.md)：张量积、外幂/对称幂与多线性映射通用性质（支撑张量限制与对称幂单项式）；
  - [抽象代数第 2 章（环、理想与素元）](../../abstract-algebra/docs/02-rings-ideals-primes.md) 与 [第 3 章（域扩张与代数数）](../../abstract-algebra/docs/03-fields-extensions-algebraic-numbers.md)：主理想整环 Smith 标准型、Eisenstein 整数环 $\mathbb{Z}[\zeta]$ 唯一分解、超越次数与代数无关性；
  - [抽象代数第 5 章（伽罗瓦理论）](../../abstract-algebra/docs/05-galois-theory.md)：域迹、共轭嵌入与 Galois 作用。
- **数域、乘积公式、局部域与 $p$-进 Hodge 底座**：
  - [数论第 4 章（代数数域与 Dedekind $\zeta$）](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md) 与 [第 4s 章（Minkowski 格与行列式账本）](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)：数域乘积公式、对数高度与格体积直觉（阿代尔比较的 1 维原型）；
  - [数论第 6 章（$p$-进数、阿代尔环与 Tate 论文）](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)：素点赋值、完备化与局部-全局框架；
  - [数论第 17 章（Dedekind 整环、分歧与局部域）](../../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)：不同理想 $\mathfrak{D}_{E/F}$、判别式传递律与分歧指数 $e_{u/w}$（理解 Vojta 扩域单调性与一阶提升消去判别式）；
  - [数论第 18 章（类域论与 Chebotarev 密度）](../../number-theory/docs/18-class-field-theory-chebotarev.md)：Frobenius 共轭类密度（EMW 频率带素数求和）；
  - [数论第 11 章（Bloch–Kato 猜想与极简 $p$-进 Hodge 理论）](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)：Fontaine 周期环与 $p$-进微商直觉（衔接 $A_{\mathrm{inf}}/(\xi^2)$ 一阶提升）。
- **丢番图逼近、超越数论、$abc$/Vojta 与模型论**：
  - [数论第 20 章（丢番图逼近、超越数论与高亏格曲线）](../../number-theory/docs/20-diophantine-approximation-transcendence.md)：Roth 定理、Schmidt 子空间定理、Lindemann–Weierstrass、Baker 对数线性形式与 Faltings 定理；
  - [数论第 24 章（丢番图几何与 $abc$/Vojta 字典）](../../number-theory/docs/24-diophantine-geometry-brauer-manin-chabauty.md)：$abc$ 猜想、Mason–Stothers 定理与 Vojta–Nevanlinna 字典；
  - [数论第 25 章（希尔伯特第十问题）](../../number-theory/docs/25-hilbert-tenth-problem-diophantine-decidability.md) 与 [第 25s 章（模型论、驯顺几何与丢番图问题）](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)：Tarski 实闭域与 $\mathbb{R}_{\exp}$ 实指数可判定性、Macintyre–Wilkie 归约、o-极小几何与 Pila–Wilkie 计数（对照 ATG 有效 Zilber–Pink）。
- **复代数几何、Hodge 理论、覆叠与复分析**：
  - [代数几何第 1 章（仿射与射影簇）](../../algebraic-geometry/docs/01-affine-and-projective-varieties.md)、[第 2 章（曲线与阿贝尔簇）](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md) 与 [第 3 章（概形）](../../algebraic-geometry/docs/03-schemes-and-functor-of-points.md)：典范除子、Riemann–Hurwitz、Belyi 映射与模约化；
  - [代数几何第 7 章（Grothendieck 动机）](../../algebraic-geometry/docs/07-grothendieck-motives.md)、[第 9 章（复流形与层上同调）](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md) 与 [第 10 章（Kähler 几何与 Hodge 理论）](../../algebraic-geometry/docs/10-kahler-geometry-hodge-theory.md)：Hodge 滤过、周期域与极化 VHS；
  - [拓扑学第 2 章（曲面与基本群）](../../topology/docs/02-surfaces-genus-fundamental-group.md) 与 [第 7 章（覆叠空间、单值性与黎曼面）](../../topology/docs/07-covering-spaces-monodromy-riemann-surfaces.md)：单值作用、分支覆叠（Beal 的 $6$/$12$ 次覆叠与 EMW 的 $12$ 次覆叠）；
  - [分析与 PDE 第 1 章（测度论）](../../analysis-pde/docs/01-measure-lebesgue-lp.md) 与 [第 4 章（复分析进阶）](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)：Borel 概率测度、Mellin 变换与复插值。
- **传统路线对照**：[数论第 7 章（模形式与费马大定理）](../../number-theory/docs/07-modular-forms-and-modularity.md) 与 [第 7s2 章（Serre 猜想与 Taylor–Wiles）](../../number-theory/docs/07s2-mod-p-galois-representations-serre-conjecture.md)（对照 Beal 猜想给出的 FLT 新路线），以及 [论文阅读第 3 篇（综合算术上同调与强 BSD）](03-openai-synthetic-arithmetic-cohomology-bsd.md)（同月发布的另一条 OpenAI Math 主干工具线）。

---

## 7. 小结

1. **核心范式转换**：算术张量几何把矩阵的 $\log\operatorname{rank}$ 与数域乘积公式推广到欧氏平面上任意放置张量——全局几何值由共享指标的凸包半周长 $W(S)$ 控制，局部素点值与几何值的加权期望亏损受控于 $\lambda$ 倍阿基米德高度。
2. **两代引擎递进**：12 月 11 日的第一代引擎（双误差稳健界 $+$ 固定数域阿代尔比较 $+$ Hodge 滤过算术输运 $+$ Witt 双权重喷流 $+$ 一阶紧致性证明搜索）横扫周期无关性（Schanuel / Tarski $\mathbb{R}_{\exp}$）、有效截断 Vojta、有效 $abc$、强 Bombieri–Lang 与有效 Zilber–Pink；12 月 14 日的第二代引擎（$\overline{\mathbb{Q}}$ 全尺度同时阿代尔比较 $+$ 频率区间窗口 $+$ Fontaine $A_{\mathrm{inf}}/(\xi^2)$ 一阶提升 $+$ 对称幂三次归一化）彻底消去次数依赖误差，输出显式小常数的绝对谱高度不等式，正面解决 Beal（含 FLT）、Nagell–Ljunggren、有号有理 Catalan 与 Erdős–Mollin–Walsh。
3. **审验视角**：与综合算术上同调一样，ATG 系列属于正在接受社区检验的原始研究数据；拆解出其“经典底座”与“新构造关节”后，读者既能把握它把计算复杂性、$p$-进 Hodge 理论、模型论紧致性与经典丢番图几何拧成一股绳的宏观视野，也能精准定位研读和核查原文的关键技术章节。

---

## 8. 自检问题

**1.** 设 $S = \{x, w, y\} \subset \mathbb{R}^2$ 是边长为 $1$ 的正三角形的三个顶点。考察共享指标张量 $Y = D_{\{x,w,y\}}(d) = \sum_{j=1}^d e_j \otimes e_j \otimes e_j$ 与小 Coppersmith–Winograd 张量

$$U = \sum_{j=2}^d \bigl(e_1 \otimes e_j \otimes e_j + e_j \otimes e_1 \otimes e_j + e_j \otimes e_j \otimes e_1\bigr) \qquad (d \ge 2).$$

(a) 计算 $\Delta(S)$、$w(Y)$ 及 $d = 2$ 时 $n$ 份拷贝 $Y^{\otimes n}$ 的几何代价 $w(Y^{\otimes n})$，说明为何单位等边三角形共享 $n$ 比特至少需要 $\frac{3}{2}n - o(n)$ 比特导线容量；(b) 证明对 $S$ 的任意非平凡二分割（cut），$Y$ 与 $U$ 的展平矩阵秩均为 $d$，但由 Theorem 1.1 的规则必有 $P(U) \le \log_2(d-1) + \frac{3}{2}\log_2 3$，从而 $w(Y) - P(U) \to +\infty$（$d \to \infty$）。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 边长为 $1$ 的正三角形凸包周长为 $1 + 1 + 1 = 3$，因此凸包半周长为

$$\Delta(S) = \frac{3}{2}.$$

按几何代价定义，单个 $d$ 值共享指标的代价为

$$w(Y) = \Delta(S)\log_2 d = \frac{3}{2}\log_2 d.$$

当 $d = 2$ 时，共享 $1$ 比特的代价为 $\frac{3}{2}$。由于几何代价在张量积下严格可加，$n$ 份拷贝的代价为

$$w(Y^{\otimes n}) = n\, w(Y) = \frac{3}{2}n.$$

而在单位等边三角形上，任何一根导线（连接两个顶点）的长度均为 $1$，每传输 $1$ 比特贡献导线容量 $1$。由 Corollary 1.2，即便允许 $2^{o(n)}$ 个导线积张量限制之和及双误差，至少有一项的导线加权总长必须 $\ge n w(Y) - o(n) = \frac{3}{2}n - o(n)$。相比之下，仅靠二分割展平秩只能看到 $n$ 比特的下界。

**(b)** 由对称性，任何非平凡二分割都把 $S$ 分成 $\{x\}$ 与 $\{w, y\}$（$1$ 点对 $2$ 点）。写出 $d \times d^2$ 的展平矩阵（行标对应 $x$ 的基 $e_1, \dots, e_d$，列标对应 $\{w,y\}$ 的基 $e_a \otimes e_b$）：

- 对 $Y$：第 $j$ 行只在列 $(j, j)$ 处为 $1$，其余为 $0$。这 $d$ 个非零行支撑两两不交，故展平秩为 $d$。
- 对 $U$：第 $1$ 行的非零列支撑为 $\{(j, j) : 2 \le j \le d\}$；对每个 $j \ge 2$，第 $j$ 行的非零列支撑为 $\{(1, j), (j, 1)\}$。这 $d$ 个非零行的列支撑同样两两不交（因为 $j \ge 2$ 时 $(1, j)$ 和 $(j, 1)$ 都不在 $\{(k,k): k \ge 2\}$ 中，且不同 $j$ 对应的二元集互不相交），因此这 $d$ 行线性无关，展平秩也为 $d$。

另一方面，把 $U$ 写成三个张量之和 $U = U_1 + U_2 + U_3$，其中 $U_1 = e_1 \otimes \sum_{j=2}^d e_j \otimes e_j$ 是在 $\{w, y\}$ 间连接一根 $(d-1)$ 维导线、并在 $x$ 处张量乘一个固定 $1$ 维向量 $e_1$；$U_2, U_3$ 类似。对任意全平面相容泛函 $H = \Delta(S)\log_2 \varphi_S$：

首先，添去 $1$ 维平凡因子不改变 $H$，且导线长度等于 $1$，故 $H(U_k) = 1 \cdot \log_2(d - 1)$（$k = 1, 2, 3$），即 $\varphi_S(U_k) = (d - 1)^{1/\Delta(S)}$。

其次，构造直和 $U_1 \oplus U_2 \oplus U_3$（每点用不相交块），由 $\varphi_S$ 的直和可加性得

$$\varphi_S(U_1 \oplus U_2 \oplus U_3) = \sum_{k=1}^3 \varphi_S(U_k) = 3\,(d - 1)^{1/\Delta(S)}.$$

最后，在每个点把三个块相加折回同一个空间是一个张量限制，它不能增大 $H$，故

$$H(U) \le \Delta(S)\log_2 \varphi_S(U_1 \oplus U_2 \oplus U_3) = \log_2(d - 1) + \frac{3}{2}\log_2 3.$$

对所有相容泛函 $H$ 取上确界即得 $P(U) \le \log_2(d - 1) + \frac{3}{2}\log_2 3$。于是

$$w(Y) - P(U) \ge \frac{3}{2}\log_2 d - \log_2(d - 1) - \frac{3}{2}\log_2 3 \gt \frac{1}{2}\log_2 d - \frac{3}{2}\log_2 3 \longrightarrow +\infty \qquad (d \to \infty).$$

这精确展示了平面谱泛函能捕捉到任何二分割矩阵秩都完全盲视的三方共享障碍。$\square$

</details>

**2.** 设 $T \in M_{m \times n}(\mathbb{Z})$ 是秩为 $q \gt 0$ 的整矩阵，其非零 Smith 不变因子为 $d_1, \dots, d_q \in \mathbb{Z}\setminus\{0\}$。把 $T$ 的行指标与列指标放置在欧氏平面上相距 $1$ 的两点。

(a) 利用同时阿代尔比较定理（Theorem 1.3）与张量泛函三公理（Definition 1.2），严格推导 $H(T) = \log q$、$P_\lambda(T) = \log\sum_{j=1}^q \lvert d_j\rvert_p^\lambda$，并写出由此得到的秩-高度不等式；(b) 特化到 $1 \times 1$ 矩阵 $T = (c)$ 验证它退化为乘积公式，并计算 $T = \mathrm{diag}(1, p^m)$（$m \ge 1$）在素数 $p$ 处的局部亏损，说明有限 $\lambda$ 与 $\lambda \to \infty$ 极限各自的算术含义。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由主理想整环 $\mathbb{Z}$ 上的 Smith 标准型存在幺模整矩阵 $U \in \mathrm{GL}_m(\mathbb{Z})$、$V \in \mathrm{GL}_n(\mathbb{Z})$，使得 $U T V = \Sigma$，其中 $\Sigma$ 的前 $q$ 个对角元为 $d_1, \dots, d_q$，其余全为 $0$。注意：

- $U, V$ 及其逆 $U^{-1}, V^{-1}$ 都是整矩阵，在每个素数 $p$ 处局部估值均 $\ge 0$（即都是整单点线性映射）；
- 删去全零行/列（投影）与补回全零行/列（嵌入）也都是整单点映射。

由张量泛函对整单点映射的单调性（Definition 1.2(ii)），双向映射迫使任何张量泛函 $\Pi$ 在 $T$ 上的值都等于它在 $q \times q$ 对角矩阵 $\mathrm{diag}(d_1, \dots, d_q)$ 上的值。而 $\mathrm{diag}(d_1, \dots, d_q)$ 恰好是 $q$ 个标量 $d_1, \dots, d_q$ 在两点集 $S$（间距 $W(S) = 1$）上的直和！

由标量法则（i）与直和法则（iii）（$W(S) = 1$）：

**几何泛函 $H$**（平凡赋值 $\mathrm{val}(d_j) = 0$）：$H(d_j) = 0$，故

$$H(T) = \operatorname{soft}_1(0, \dots, 0) = 1 \cdot \log\sum_{j=1}^q e^0 = \log q.$$

**素数 $p$ 处尺度 $\lambda \gt 0$ 的局部泛函 $P_\lambda$**（赋值 $-\lambda\log\lvert \cdot\rvert_p$）：$P_\lambda(d_j) = \lambda\log\lvert d_j\rvert_p$，故

$$P_\lambda(T) = \operatorname{soft}_1\bigl(\lambda\log\lvert d_1\rvert_p, \dots, \lambda\log\lvert d_q\rvert_p\bigr) = \log\sum_{j=1}^q \lvert d_j\rvert_p^\lambda.$$

该值不依赖概率样本选择，且对有理整矩阵 $h_\infty(T) = \log\lVert T\rVert_F$。代入同时阿代尔比较定理 $\sum_p \mathbb{E}_{\lambda,p}[H(T) - P_\lambda(T)] \le \lambda h_\infty(T)$ 即得秩-高度不等式：

$$\sum_p \log \frac{q}{\sum_{j=1}^q \lvert d_j\rvert_p^\lambda} \le \lambda \log\lVert T\rVert_F.$$

**(b)** 当 $T = (c)$（$c \in \mathbb{Z}\setminus\{0\}$）时，$q = 1$，$d_1 = c$，$\lVert T\rVert_F = \lvert c\rvert_\infty$。不等式化为

$$\sum_p \log\bigl(\lvert c\rvert_p^{-\lambda}\bigr) \le \lambda\log\lvert c\rvert_\infty \iff -\sum_p \log\lvert c\rvert_p \le \log\lvert c\rvert_\infty.$$

由于 $c$ 是非零整数，$\lvert c\rvert_\infty = \prod_p p^{\operatorname{ord}_p(c)} = \prod_p \lvert c\rvert_p^{-1}$，上式恰好取等号，即经典乘积公式 $\prod_v \lvert c\rvert_v = 1$。

对 $T = \mathrm{diag}(1, p^m)$（$m \ge 1$），有 $q = 2$，$d_1 = 1$，$d_2 = p^m$。在素数 $p$ 处：

$$P_\lambda(T) = \log(1 + p^{-m\lambda}), \qquad H(T) - P_\lambda(T) = \log\frac{2}{1 + p^{-m\lambda}}.$$

当 $\lambda \to \infty$ 时，$p^{-m\lambda} \to 0$，于是 $P_\lambda(T) \to \log 1 = 0 = \log(\operatorname{rank}_{\mathbb{F}_p} T)$，退化为普通的模 $p$ 秩对数（丢失了幂次 $m$）；而在有限 $\lambda \gt 0$ 下，亏损 $\log\frac{2}{1 + p^{-m\lambda}}$ 随 $m$ 严格递增并量化记录了第二不变因子的素幂整除深度 $m$——尽管矩阵的两项 $1$ 与 $p^m$ 互素、行列式之外的普通元素公因子为 $1$。$\square$

</details>

**3.** 从 *Vojta's conjecture and strong Bombieri–Lang* 的 Theorem A 出发，取 $X = \mathbb{P}^1_{\mathbb{Q}}$，$D = [0] + [1] + [\infty]$，$A = \mathcal{O}(1)$，$S = \{\infty\}$，$r = 1$。

(a) 计算典范除子加边界 $K_{\mathbb{P}^1} + D$ 的次数，并对互素正整数 $a + b = c$ 对应的点 $x = [a : c] \in \mathbb{P}^1(\mathbb{Q}) \setminus D$，计算 $h_{K_{\mathbb{P}^1}+D}(x)$、$d(\mathbb{Q})$ 与截断计数函数 $N^{(1)}(D, x)$，从而推导有效 $abc$ 不等式 $c \le C'(\eta)\operatorname{rad}(abc)^{1+\eta}$；(b) 证明当数域从 $F = \mathbb{Q}(x)$ 扩充到有限扩张 $E / F$ 时，和式 $N^{(1)}_E(D, x) + d_E$ 不会减小（解释不同理想如何吸收截断计数的损失）。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在射影直线 $\mathbb{P}^1$ 上，典范线丛满足 $\deg K_{\mathbb{P}^1} = 2g - 2 = -2$，而边界除子 $D = [0] + [1] + [\infty]$ 的次数为 $3$，因此

$$\deg(K_{\mathbb{P}^1} + D) = -2 + 3 = 1, \qquad K_{\mathbb{P}^1} + D \cong \mathcal{O}(1) = A.$$

取标准射影高度作为 $h_{K_{\mathbb{P}^1}+D}$ 与 $h_A$。对互素正整数 $a + b = c$（故 $0 \lt a \lt c$ 且 $\gcd(a, c) = 1$），点 $x = [a : c]$ 的绝对对数高度为

$$h(x) = \log\max(a, c) = \log c.$$

考察 $x = [a : c]$ 模素数 $p$ 的约化何时落入 $D = \{[0:1], [1:1], [1:0]\}$：

- $[a : c] \equiv [0 : 1] \pmod p \iff p \mid a$；
- $[a : c] \equiv [1 : 1] \pmod p \iff p \mid (c - a) = b$；
- $[a : c] \equiv [1 : 0] \pmod p \iff p \mid c$。

因为 $a, b, c$ 两两互素，每个素数 $p \mid abc$ 恰好命中 $D$ 中一个点，且在截断计数函数 $N^{(1)}(D, x)$ 中无论整除重数多高只计一次 $\log p$，于是

$$N^{(1)}(D, x) = \sum_{p \mid abc} \log p = \log\operatorname{rad}(abc).$$

又 $d(\mathbb{Q}) = \log\lvert\operatorname{Disc}\mathbb{Q}\rvert = 0$。对给定有理数 $\eta \gt 0$，取有理容差 $\varepsilon = \frac{\eta}{1+\eta} \in (0, 1)$ 代入 Theorem A：在除去可计算有限例外点集 $Z \setminus D$（用 Mahler 测度界可有效增大常数 $C$ 将有限个例外点一并包进常数）后，对一切此类 $x$ 成立

$$\log c \le 0 + \log\operatorname{rad}(abc) + \frac{\eta}{1 + \eta}\log c + C.$$

移项整理得 $\frac{1}{1+\eta}\log c \le \log\operatorname{rad}(abc) + C$，两边同乘 $(1 + \eta)$ 再取指数：

$$c \le e^{(1+\eta)C}\,\operatorname{rad}(abc)^{1+\eta},$$

取 $C'(\eta) = \lceil e^{(1+\eta)C}\rceil$ 即得可计算有效 $abc$ 不等式。

**(b)** 设 $E / F$ 是有限扩张，$w$ 是 $F$ 的一个使 $x \bmod w \in D$ 的有限素点。对 $E$ 中位于 $w$ 上方的所有素点 $u \mid w$，约化接触保持成立，且由局部次数公式 $\sum_{u \mid w} e_{u/w} f_{u/w} = [E : F]$（其中 $\#\kappa(u) = (\#\kappa(w))^{f_{u/w}}$），$w$ 在 $N^{(1)}_F(D, x)$ 中的贡献可改写为

$$\frac{\log\#\kappa(w)}{[F:\mathbb{Q}]} = \frac{1}{[E:\mathbb{Q}]}\sum_{u \mid w} e_{u/w} f_{u/w}\log\#\kappa(w) = \frac{1}{[E:\mathbb{Q}]}\sum_{u \mid w} e_{u/w}\log\#\kappa(u).$$

而在 $N^{(1)}_E(D, x)$ 中每个 $u \mid w$ 只计一次 $\frac{\log\#\kappa(u)}{[E:\mathbb{Q}]}$，因此从 $F$ 换到 $E$ 时该素点处的截断计数损失恰好为

$$\Delta_w = \frac{1}{[E:\mathbb{Q}]}\sum_{u \mid w} (e_{u/w} - 1)\log\#\kappa(u).$$

另一方面，由代数数论中的判别式传递律与相对不同理想 $\mathfrak{D}_{E/F}$ 的指数下界 $v_u(\mathfrak{D}_{E/F}) \ge e_{u/w} - 1$（见[数论第 17 章](../../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)），有

$$d_E - d_F = \frac{1}{[E:\mathbb{Q}]}\log N_{E/\mathbb{Q}}(\mathfrak{D}_{E/F}) = \frac{1}{[E:\mathbb{Q}]}\sum_u v_u(\mathfrak{D}_{E/F})\log\#\kappa(u) \ge \frac{1}{[E:\mathbb{Q}]}\sum_u (e_{u/w} - 1)\log\#\kappa(u).$$

因此判别式的增量 $d_E - d_F$ 至少完全覆盖全部接触素点的截断损失 $\sum_w \Delta_w$，从而

$$N^{(1)}_E(D, x) + d_E \ge N^{(1)}_F(D, x) + d_F.$$

这说明 Vojta 截断不等式中的判别式系数取 $1$ 恰好处于与分歧相容的临界平衡点。$\square$

</details>

**4.** (a) 假设 Schanuel 猜想成立（对任意 $z \in \mathbb{C}^m$ 有 $\operatorname{trdeg}_{\mathbb{Q}}\mathbb{Q}(z, e^z) \ge \operatorname{rk}_{\mathbb{Q}}(z)$），请完整复现 *Schanuel's conjecture* 中 Corollary 1.2 的三步推导，证明 $e, \pi, \log\pi, e^\pi, \pi^e$ 五个常数在 $\mathbb{Q}$ 上代数无关；(b) 用三行论证说明为何指数图微分无关性（Theorem 1.5：$\dim_{\mathbb{C}}\operatorname{span}\{w(z_j)\} = \operatorname{rk}_{\mathbb{Q}}(z)$，其中 $w(z) = dz - d(e^z)/e^z \in \Omega^1_{\mathbb{C}/\mathbb{Q}}$）直接蕴含 Schanuel 猜想，并解释为何 Corollary 1.4 的公理完备性立刻给出 $\operatorname{Th}(\mathbb{R}, \lt, +, \cdot, \exp)$ 的判定算法。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 分三步递进构造 $\mathbb{Q}$-线性无关的自变量元组：

**第一步（$e$ 与 $\pi$ 代数无关）**：取二元组 $(1, i\pi)$。因 $1$ 为非零实数而 $i\pi$ 为非零纯虚数，两者在 $\mathbb{Q}$ 上线性无关（$\operatorname{rk}_{\mathbb{Q}} = 2$）。其指数为 $(e, -1)$。生成的域为 $\mathbb{Q}(1, i\pi, e, -1) = \mathbb{Q}(i, e, \pi)$。由 Schanuel 猜想，$\operatorname{trdeg}_{\mathbb{Q}}\mathbb{Q}(i, e, \pi) \ge 2$；因 $i$ 代数，故 $\operatorname{trdeg}_{\mathbb{Q}}\mathbb{Q}(e, \pi) = 2$，即 $e, \pi$ 代数无关。

**第二步（$e, \pi, \log\pi$ 代数无关）**：先确认 $\log\pi \notin \mathbb{Q}$：若 $\log\pi = a/b$（$a, b \in \mathbb{Z}, b \gt 0$），则 $\pi^b = e^a$，与第一步 $e, \pi$ 代数无关矛盾！故 $1$ 与 $\log\pi$ 在 $\mathbb{Q}$ 上线性无关，再分离虚部 $i\pi$，得三元组 $(1, i\pi, \log\pi)$ 满足 $\operatorname{rk}_{\mathbb{Q}} = 3$。其指数为 $(e, -1, \pi)$。六个量共同生成域 $\mathbb{Q}(i, e, \pi, \log\pi)$，由 Schanuel 猜想其超越次数 $\ge 3$，去掉代数数 $i$ 后即知 $e, \pi, \log\pi$ 在 $\mathbb{Q}$ 上代数无关。

**第三步（五个常数整体代数无关）**：取五元组

$$(z_1, z_2, z_3, z_4, z_5) = (1,\; i\pi,\; \pi,\; \log\pi,\; e\log\pi).$$

若存在有理线性关系，取虚部先消去 $i\pi$；剩下的四个实数 $1, \pi, \log\pi, e\log\pi$ 恰好是代数无关量 $e, \pi, \log\pi$ 的四个互异单项式，因此必然 $\mathbb{Q}$-线性无关，故五元组的 $\mathbb{Q}$-秩为 $5$。其指数依次为

$$(e^{z_1}, e^{z_2}, e^{z_3}, e^{z_4}, e^{z_5}) = (e,\; -1,\; e^\pi,\; \pi,\; \pi^e)$$

（注意 $\pi^e = \exp(e\log\pi)$）。全部十个量添入 $i$ 后恰好生成域 $\mathbb{Q}(i, e, \pi, \log\pi, e^\pi, \pi^e)$。由 Schanuel 猜想，该域超越次数 $\ge 5$，且添入代数数 $i$ 不改变超越次数，从而 $e, \pi, \log\pi, e^\pi, \pi^e$ 五个常数在 $\mathbb{Q}$ 上代数无关。

**(b)** **Theorem 1.5 $\implies$ Schanuel 猜想**：令 $K = \mathbb{Q}(z_1, \dots, z_m, e^{z_1}, \dots, e^{z_m}) \subset \mathbb{C}$。在特征 $0$ 下域扩张可分，若 $t_1, \dots, t_r$ 是 $K/\mathbb{Q}$ 的超越基，则 $dt_1, \dots, dt_r$ 在 $\Omega^1_{\mathbb{C}/\mathbb{Q}}$ 中 $\mathbb{C}$-线性无关且张成 $\mathbb{C} \cdot dK$，故 $\dim_{\mathbb{C}}(\mathbb{C} \cdot dK) = \operatorname{trdeg}_{\mathbb{Q}} K$。另一方面，每个 $w(z_j) = dz_j - e^{-z_j} d(e^{z_j})$ 都属于 $\mathbb{C} \cdot dK$，因此由 Theorem 1.5 立刻得到

$$\operatorname{trdeg}_{\mathbb{Q}} K = \dim_{\mathbb{C}}(\mathbb{C} \cdot dK) \ge \dim_{\mathbb{C}}\operatorname{span}_{\mathbb{C}}\{w(z_1), \dots, w(z_m)\} = \operatorname{rk}_{\mathbb{Q}}(z).$$

**完备性 $\implies$ 可判定性**：Corollary 1.4 给出的公理集 $T$（有序域公理 $+$ 对全部带参数公式的可定义上确界公理模式 $+$ 导数条件 $\exp' = \exp$ 的 $\varepsilon$-$\delta$ 一阶表述与 $\exp(0) = 1$）是**递归可枚举的（r.e.）**，因此从 $T$ 出发的一切形式证明也能被算法枚举。因为标准结构 $(\mathbb{R}, \lt, +, \cdot, \exp)$ 是 $T$ 的模型，所以 $T$ 相容；再由实 Schanuel 猜想结合 Berarducci–Gallinaro 定理知 $T$ 完备。于是对任意给定的一阶语句 $\varphi$，算法只需并行枚举所有证明，同时搜寻“$\varphi$ 的证明”与“$\neg\varphi$ 的证明”——由相容性与完备性，两者必有且仅有一个在有限步内命中并停机，故 $\operatorname{Th}(\mathbb{R}, \lt, +, \cdot, \exp)$ 可判定。$\square$

</details>

**5.** (a) 验证为何 Beal 猜想直接推出费马大定理，并把有号有理 Catalan 方程 $\epsilon (a/b)^i + \delta (c/d)^j = 1$（$a,b,c,d \gt 0$，$\gcd(a,b)=\gcd(c,d)=1$，$\epsilon,\delta \in \{\pm 1\}$，$i,j \ge 2$ 且 $(i,j) \neq (2,2)$）通分归约为三个有号幂的本原和（验算唯一解 $9 - 8 = 1$）；(b) 在 Erdős–Mollin–Walsh 证明中，设 $\eta^2 = 1 - n^2 = p^r c$（$p \gt 3$，$p \nmid c$，$r \ge 1$），在 Fontaine 一阶提升环（$\xi = p - [p^\flat]$，$\xi^2 = 0$）中严格推导 $2\eta\,\theta\bigl((\eta - [\eta^\flat])/\xi\bigr) = r p^{r-1} c + p^r u$，由此对比 $r = 1$（单素因子）与 $r \ge 2$（强力）时的 $p$-进估值差异，并计算无条件间隙指数 $\beta = 1 - 3/\sqrt{10}$ 的数值以对比条件 $abc$ 指数 $1/2 - \varepsilon$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** **Beal $\implies$ 费马大定理**：假设存在正整数 $x, y, z$ 与 $n \ge 3$ 满足 $x^n + y^n = z^n$。令 $g = \gcd(x, y, z)$，设 $x' = x/g, y' = y/g, z' = z/g$，则 $(x')^n + (y')^n = (z')^n$ 仍是正整数解，且 $i = j = k = n \ge 3$，却满足 $\gcd(x', y', z') = 1$，与 Beal 猜想矛盾！

**有号有理 Catalan 方程归约**：设 $g = \gcd(b^i, d^j)$，写 $b^i = g u$、$d^j = g v$，则 $\gcd(u, v) = 1$。方程 $\epsilon a^i / (gu) + \delta c^j / (gv) = 1$ 两边同乘 $g u v$ 得

$$\epsilon a^i v + \delta c^j u = g u v.$$

对任意素数 $p \mid u$，因 $u \mid b^i$ 且 $\gcd(a, b) = 1$，必有 $p \nmid a$；又 $\gcd(u, v) = 1$ 故 $p \nmid v$。但由上式 $u \mid \epsilon a^i v$，矛盾！因此 $u = 1$；同理 $v = 1$，从而 $b^i = d^j = g$。

记 $d_0 = \gcd(i, j)$，写 $i = d_0 i'$、$j = d_0 j'$（$\gcd(i', j') = 1$）。对每个素数 $p$，$b^i = d^j$ 给出 $i' v_p(b) = j' v_p(d)$，于是 $j' \mid v_p(b)$ 且 $i' \mid v_p(d)$，存在正整数 $w$ 使 $b = w^{j'}$、$d = w^{i'}$，从而 $b^i = d^j = w^{d_0 i' j'} = w^{\operatorname{lcm}(i, j)}$。方程化为

$$\epsilon a^i + \delta c^j = w^{\operatorname{lcm}(i, j)}.$$

因 $\gcd(a, b) = \gcd(c, d) = 1$，可知 $\gcd(a, w) = \gcd(c, w) = 1$，从而 $\gcd(a, c) = 1$，这是指数为 $(i, j, \operatorname{lcm}(i, j))$ 的三个有号幂的本原和！当 $i, j \ge 2$ 且 $(i, j) \neq (2, 2)$ 时，若 $i, j \ge 3$ 则直接落入 Beal 猜想（无解，除非某底数为 $1$ 需单独与平方情形配合分析），且 $\operatorname{lcm}(i, j) \ge 3$。取 $a = 3, b = 1, i = 2, \epsilon = +1$ 与 $c = 2, d = 1, j = 3, \delta = -1$，得 $3^2 - 2^3 = 9 - 8 = 1$（即 $w = 1$）。

**(b)** 在一阶提升环中，$\xi = p - [p^\flat]$ 满足 $\xi^2 = 0$，且对任意满足 $\theta(\alpha) = \theta(\alpha')$ 的元素有 $\xi\alpha = \xi\alpha'$（因 $\alpha - \alpha' \in (\xi)$ 而 $\xi^2 = 0$）。对 $p^r = ([p^\flat] + \xi)^r$ 做二项展开（高次 $\xi^k$ 全为 $0$）：

$$p^r = [p^\flat]^r + r [p^\flat]^{r-1}\xi = [p^\flat]^r + r p^{r-1}\xi.$$

同时对整数 $c$ 写 $c = [c^\flat] + \xi u$，其中 $u = \theta((c - [c^\flat])/\xi)$ 是整的（$v_p(u) \ge 0$）。由相容 $p$-幂根的乘法性 $[\eta^\flat]^2 = [p^\flat]^r [c^\flat]$，故

$$\eta^2 - [\eta^\flat]^2 = p^r c - [p^\flat]^r [c^\flat] = \bigl([p^\flat]^r + r p^{r-1}\xi\bigr)\bigl([c^\flat] + \xi u\bigr) - [p^\flat]^r[c^\flat] = \xi\bigl(r p^{r-1} c + p^r u\bigr).$$

另一方面，因 $\eta \equiv [\eta^\flat] \pmod \xi$，有 $\eta + [\eta^\flat] \equiv 2\eta \pmod \xi$，从而

$$\eta^2 - [\eta^\flat]^2 = (\eta + [\eta^\flat])(\eta - [\eta^\flat]) = 2\eta(\eta - [\eta^\flat])$$

（同样因为 $\eta - [\eta^\flat] \in (\xi)$ 而 $\xi^2 = 0$）。两式同除以 $\xi$ 再施加 $\theta$，精确得到

$$2\eta\,\theta\!\left(\frac{\eta - [\eta^\flat]}{\xi}\right) = r p^{r-1} c + p^r u.$$

现在比较 $p$-进估值（注意 $p \gt 3$ 故 $v_p(2) = 0$，且由 $\eta^2 = p^r c$ 得 $v_p(\eta) = r/2$）：

**单素因子情形（$r = 1$）**：右端为 $c + p u$。由于 $p \nmid c$ 且 $v_p(u) \ge 0$，右端是 $p$-进单位，估值为 $0$。因此

$$v_p\!\left(\theta\!\left(\frac{\eta - [\eta^\flat]}{\xi}\right)\right) = 0 - v_p(\eta) = -\frac{1}{2} \lt 0,$$

一阶提升系数**必然产生 $p^{-1/2}$ 的分母**，触发对单素因子的惩罚！

**强力情形（$r \ge 2$）**：右端两项估值均 $\ge r - 1$，因此

$$v_p\!\left(\theta\!\left(\frac{\eta - [\eta^\flat]}{\xi}\right)\right) \ge (r - 1) - \frac{r}{2} = \frac{r}{2} - 1 \ge 0,$$

一阶提升系数保持**整性无分母**！

最后，计算 $\beta = 1 - 3/\sqrt{10}$：因 $\sqrt{10} \approx 3.16228$，$3/\sqrt{10} \approx 0.94868$，故

$$\beta = 1 - \frac{3}{\sqrt{10}} \approx 0.05132 \gt 0.$$

虽然这一无条件指数 $\approx 0.0513$ 小于 Chan 由 $abc$ 猜想推出的条件指数 $1/2 - \varepsilon$（且已知 Van Doorn 构造达到 $d = 2\sqrt{n} - 1$），但它附带了极小的显式常数 $1/52$（与有效 $abc$ 的六层指数塔截然不同），从而能够支撑 $d = 1, 2$ 的有限理想格搜索、彻底解决 Erdős–Mollin–Walsh 猜想。$\square$

</details>

## 9. 参考

- OpenAI Math Release (2026-12-11 & 2026-12-14), ATG 系列预印本（均见 `https://github.com/openai/math`，*raw research data*）：
  1. *Euclidean geometry in the asymptotic spectrum of tensors* (2026-11-24，先导理论)
  2. *Arithmetic tensor geometry* (Family 382, 2026-12-09/11)
  3. *Adelic comparison for tensors and Hodge filtrations* (Family 382, 2026-12-09/11)
  4. *Monodromy and algebraic relations among periods* (Family 382, 2026-12-11)
  5. *Schanuel's conjecture* (Family 382, 2026-12-09/11)
  6. *The abc conjecture* (Family 383, 2026-12-11)
  7. *Vojta's conjecture and strong Bombieri–Lang* (Family 383, 2026-12-11)
  8. *Effective Zilber–Pink for mixed Shimura varieties* (Family 383, 2026-12-11)
  9. *Simultaneous adelic comparison and arithmetic tensor geometry* (Family 385, 2026-12-14)
  10. *Absolute spectral height inequalities on the projective line* (Family 385, 2026-12-14)
  11. *Beal's conjecture and primes of order three* (Family 385, 2026-12-14)
  12. *The Erdős–Mollin–Walsh conjecture and gaps in powerful progressions* (Family 385, 2026-12-14)
- V. Strassen (1988), *The asymptotic spectrum of tensors*, J. Reine Angew. Math. 384, 102–152；M. Christandl, P. Vrana & J. Zuiddam (2023), *Universal points in the asymptotic spectrum of tensors*, J. AMS（张量渐近谱与量子泛函经典底座）.
- P. Vojta (1987/1998), *Diophantine Approximations and Value Distribution Theory* / *A more general $abc$ conjecture*, IMRN（截断高度不等式与 Vojta–Nevanlinna 字典原始文献）.
- A. Macintyre & A. J. Wilkie (1996), *On the decidability of the real exponential field*, in *Kreiseliana*（Tarski 实指数问题归约到实 Schanuel 猜想）；A. Berarducci & F. Gallinaro (2024), 实指数域完备公理化.
- R. Pink (2005), *A combination of the conjectures of Mordell–Lang and André–Oort*；P. Habegger & J. Pila (2016), *O-minimality and certain atypical intersections*, Ann. Sci. ÉNS（混合 Shimura 簇 Zilber–Pink 与最优子簇框架）.
- H. Darmon & A. Granville (1995), *On the equations $z^m = F(x, y)$ and $Ax^p + By^q = Cz^r$*, Bull. LMS（广义费马方程与双曲指标经典文献）.
- 本仓库前置支撑：[数论第 4s 章](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)、[第 6 章](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)、[第 11 章](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)、[第 17 章](../../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)、[第 18 章](../../number-theory/docs/18-class-field-theory-chebotarev.md)、[第 20 章](../../number-theory/docs/20-diophantine-approximation-transcendence.md)、[第 24 章](../../number-theory/docs/24-diophantine-geometry-brauer-manin-chabauty.md)、[第 25s 章](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)；[代数几何第 7 章](../../algebraic-geometry/docs/07-grothendieck-motives.md)、[第 10 章](../../algebraic-geometry/docs/10-kahler-geometry-hodge-theory.md)；[抽象代数第 7 章](../../abstract-algebra/docs/07-modules-tensors-categories.md)；[拓扑学第 7 章](../../topology/docs/07-covering-spaces-monodromy-riemann-surfaces.md)。
