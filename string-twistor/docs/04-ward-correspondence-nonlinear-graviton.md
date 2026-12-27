# Ward 对应、ADHM 瞬子与 Penrose 非线性引力子

> **路线图位置**：弦论、共形场论与扭量几何 · 第二部分（扭量理论）· 第 4 章
> **前置知识**：[第 3 章 扭量空间、Klein 对应与 Penrose 变换](./03-twistor-space-penrose-transform.md)、[拓扑学第 5–6 章（主丛、BPST 瞬子与示性类）](../../topology/docs/06-characteristic-classes-chern-weil.md)、[代数几何第 9 章（复流形与层上同调）](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)、[广义相对论第 3 章（Weyl 曲率）](../../general-relativity/docs/03-curvature.md)。
> **学习目标**：理解如何把非线性 **自对偶 Yang–Mills（SDYM）** 方程翻译成“曲率在一切 $\alpha$-平面上为零”；完整掌握 **Ward 对应**双向构造（特别是从全纯向量丛经 **Birkhoff 分解 + Liouville 定理**读出规范势）；理解 **ADHM 瞬子构造**如何把 $S^4$ 上全部拓扑荷 $k$ 的瞬子化为有限维矩阵代数方程；掌握 **Penrose 非线性引力子构造**（用扭量空间复结构形变编码自对偶 Einstein 方程）与 **googly 问题**。

---

## 1. 一句话总结

**上一章的 Penrose 变换线性解出了自由无质量场；本章迈出更震撼的一步——把高度非线性的规范场与引力场方程也彻底“几何化”：Ward 对应把自对偶 Yang–Mills 场一一变成 $\mathbb{CP}^3$ 上的全纯向量丛（催生纯代数解出全部瞬子的 ADHM 构造），而 Penrose 非线性引力子则把自对偶 Einstein 方程直接变成扭量空间自身的复结构形变！**

---

## 2. 自对偶性的旋量翻译：$\alpha$-平面上的平坦性

在四维（复化或欧氏 $\mathbb{R}^4$）时空中，任意反对称 2-形式（如 Yang–Mills 曲率 $F_{\mu\nu}$）按自对偶/反自对偶分解成两半（[拓扑学第 5 章](../../topology/docs/05-fiber-bundles-connections-gauge.md)）：

$$F_{\mu\nu} \;\longleftrightarrow\; F_{ABA'B'} = \varepsilon_{A'B'}\,\varphi_{AB} + \varepsilon_{AB}\,\tilde\varphi_{A'B'},$$

其中 $\varphi_{AB} = \varphi_{BA}$ 是**反自对偶（ASD）**部分，$\tilde\varphi_{A'B'} = \tilde\varphi_{B'A'}$ 是**自对偶（SD）**部分！

**现在检查曲率在 $\alpha$-平面上的限制！** 回忆[第 3 章](./03-twistor-space-penrose-transform.md)的 $\alpha$-平面切矢量都具有形式 $v_1^{AA'} = \lambda_1^A \pi^{A'},\; v_2^{BB'} = \lambda_2^B \pi^{B'}$（共用同一个 $\pi^{A'}$！）。将曲率缩并这两个切矢量：

$$F_{ABA'B'}\, v_1^{AA'} v_2^{BB'} = \underbrace{\big(\varepsilon_{A'B'}\pi^{A'}\pi^{B'}\big)}_{=\,0}\varphi_{AB}\lambda_1^A\lambda_2^B + \big(\varepsilon_{AB}\lambda_1^A\lambda_2^B\big)\,\tilde\varphi_{A'B'}\pi^{A'}\pi^{B'}!$$

因为 $\lambda_1, \lambda_2$ 任意且 $\pi^{A'}$ 遍历全体 $\mathbb{C}^2\setminus\{0\}$，**一行推出惊人等价**：

$$\boxed{\;\text{联络 } A \text{ 是反自对偶 (ASD) } (\tilde\varphi_{A'B'} = 0) \iff \text{联络限制在每一张 } \alpha\text{-平面上都完全平坦 } (F\rvert_{\alpha\text{-平面}} = 0)!}$$

（同理，在广义相对论中，四维 **Weyl 曲率张量**也裂成左旋 $\Psi_{ABCD}$ 与右旋 $\tilde\Psi_{A'B'C'D'}$ 两半；**自对偶引力**恰等价于 $\Psi_{ABCD} = 0$，即所有 $\alpha$-平面上的曲率全为零！约定注记：在扭量文献中常按旋量指标称 $\tilde\varphi_{A'B'}=0$ 为 SDYM 或 ASDYM，仅差定向反转。）

---

## 3. Ward 对应（1977）：规范场 = 全纯向量丛

**定理（R. S. Ward，1977）**：设 $U \subseteq \mathbb{CM}$ 是充分好的凸复时空区域，$\mathbb{PT}_U := \bigcup_{x\in U} L_x \subseteq \mathbb{PT}$ 是其对应的射影扭量空间区域。则存在严格的一一对应（modulo 规范等价与丛同构）：

$$\boxed{\;\left\{\begin{array}{c} U \text{ 上的自对偶 (ASD)} \\ \mathrm{GL}(n, \mathbb{C}) \text{ Yang–Mills 场} \end{array}\right\} \;\longleftrightarrow\; \left\{\begin{array}{c} \mathbb{PT}_U \text{ 上满足“限制在每条} \\ \text{直线 } L_x \text{ 上均全纯平凡”的秩 } n \text{ 全纯向量丛 } E \end{array}\right\}!}$$

（注：若是实欧氏时空 $S^4$ 与紧致规范群 $\mathrm{SU}(n)$，则额外给 $E \to \mathbb{CP}^3$ 配备一个反全纯实结构 $\sigma$ 满足正定性，以及 $\det E \cong \mathcal{O}$！）

### 3.1 正向构造（规范场 $\longrightarrow$ 全纯向量丛）

给定一个在每个 $\alpha$-平面 $Z$ 上都平坦（$F\rvert_Z = 0$）的 $\mathrm{GL}(n,\mathbb{C})$ 联络 $D = \mathrm{d} + A$：
- 对于 $\mathbb{PT}_U$ 中的每一点 $Z$，把它对应的 $\alpha$-平面 $Z \subset U$ 上所有**协变常数（平行）截面** $\psi$（即满足 $D\psi\rvert_Z = 0$）收集起来，定义一个 $n$ 维复向量空间：

$$E_Z := \big\{\psi \colon Z \to \mathbb{C}^n \;\big\vert\; \lambda^A \pi^{A'} D_{AA'} \psi = 0,\;\forall \lambda^A\big\} \cong \mathbb{C}^n!$$

（为什么维数正好是 $n$？因为平坦联络 $F\rvert_Z = 0$ 保证在单连通 $\alpha$-平面上，任给一点初值就能路径无关地唯一平行移动到全平面！）
- 当 $Z$ 随扭量空间全纯变化时，这些纤维 $E_Z$ 拼成一个秩 $n$ 的**全纯向量丛 $E \to \mathbb{PT}_U$**（可积性 $\bar\partial_E^2 = 0$ 恰由 $F\rvert_Z = 0$ 保证！）。
- **为何 $E\rvert_{L_x}$ 必平凡？** 固定时空点 $x \in U$！对直线 $L_x$ 上每一点 $Z$（即过 $x$ 的每一个 $\alpha$-平面），只需把平行截面 $\psi$ 在**共同交点 $x$ 处求值** $\psi \mapsto \psi(x) \in \mathbb{C}^n$！这给出 $E\rvert_{L_x} \xrightarrow{\sim} L_x \times \mathbb{C}^n = \mathcal{O}^{\oplus n}$ 的典范全纯平凡化！

### 3.2 反向构造（Birkhoff 分解 + Liouville 定理直接吐出规范势！）

这才是 Ward 对应最惊心动魄的魔术！反过来，任给 $\mathbb{PT}_U$ 上一个全纯秩 $n$ 向量丛 $E$，用两张开集 $U_0, U_1$ 覆盖 $\mathbb{PT}_U$（分别对应 $\pi_{0'}\ne 0$ 与 $\pi_{1'}\ne 0$）。这个丛全部的信息，就打包在**一个全纯可逆 $n\times n$ 过渡矩阵** $P(Z) = P(\omega^A, \pi_{A'})$（齐次度 $0$）里！

现在固定时空点 $x$，把 $P$ 限制在直线 $L_x \cong \mathbb{CP}^1$ 上。因为假设 $E\rvert_{L_x} \cong \mathcal{O}^{\oplus n}$ 是**全纯平凡**的，故存在分别在 $U_0\cap L_x$ 与 $U_1\cap L_x$ 上全纯可逆的矩阵函数 $H_0(x, \pi)$ 与 $H_1(x, \pi)$，满足 **Birkhoff 分解**：

$$\boxed{\;P\big(ix^{AA'}\pi_{A'},\, \pi_{A'}\big) = H_0(x, \pi)^{-1}\, H_1(x, \pi).\;}$$

**奇迹在 3 行内发生！** 将协变微分算符 $\pi^{A'}\nabla_{AA'}$ 作用在 $P$ 上：因为 $P$ 只通过 $\omega^B = ix^{BB'}\pi_{B'}$ 依赖 $x$，而 **$\pi^{A'}\pi_{A'} = 0$**，故左侧恒为 $0$！

$$0 = \pi^{A'}\nabla_{AA'} P = -H_0^{-1}\big(\pi^{A'}\nabla_{AA'} H_0\big) H_0^{-1} H_1 + H_0^{-1}\big(\pi^{A'}\nabla_{AA'} H_1\big).$$

左乘 $H_0$、右乘 $H_1^{-1}$ 并移项：

$$\big(\pi^{A'}\nabla_{AA'} H_0\big) H_0^{-1} = \big(\pi^{A'}\nabla_{AA'} H_1\big) H_1^{-1}!$$

**盯着这个等式看！**
- 左边在 $U_0 \cap L_x$ 上处处全纯；右边在 $U_1 \cap L_x$ 上处处全纯！因此它们拼成了一个定义在**整个紧致 $\mathbb{CP}^1$ 上全纯**、且关于 $\pi_{A'}$ **齐次度为 $+1$**（即取值于 $\mathcal{O}(1)$！）的矩阵函数！
- 根据[代数几何第 9 章](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)（$H^0(\mathbb{CP}^1, \mathcal{O}(1)) \cong \mathbb{C}^2$，Liouville 定理！），**$\mathbb{CP}^1$ 上齐次度为 $1$ 的全局全纯函数必关于 $\pi_{A'}$ 严格线性！**

$$\boxed{\;\big(\pi^{A'}\nabla_{AA'} H_0\big) H_0^{-1} = \big(\pi^{A'}\nabla_{AA'} H_1\big) H_1^{-1} =: \pi^{A'}\, A_{AA'}(x)!}$$

那个从线性系数里掉出来的矩阵 $A_{AA'}(x)$，就是**时空规范势！** 而直接检验可积条件 $\pi^{A'}\pi^{B'}[\nabla_{AA'} - A_{AA'},\; \nabla_{BB'} - A_{BB'}] = 0$（由两侧本就是对易的算子 $\pi^{A'}\nabla_{AA'} H_0 = \pi^{A'} A_{AA'} H_0$ 生成！），它**自动、无条件、精确地满足自对偶 Yang–Mills 方程 $\tilde\varphi_{A'B'} = 0$！**

> **阿贝尔特例检验（$n = 1$）**：此时矩阵全是普通复数，取对数把 $P = H_0^{-1} H_1$ 变成加法 $f = h_1 - h_0$（即 $f \in H^1(\mathbb{PT}_U, \mathcal{O})$！），规范势满足 $\pi^{A'}\nabla_{AA'} h_0 = \pi^{A'} A_{AA'}$，而它的场强 $\phi_{A'B'}$ 正是第 3 章的 Penrose 变换！Ward 对应就是 **Penrose 变换的非阿贝尔非线性大一统升级！**

---

## 4. ADHM 瞬子构造（1978）：纯矩阵代数解出全部瞬子！

在[拓扑学第 5–6 章](../../topology/docs/05-fiber-bundles-connections-gauge.md)里，我们费尽心力才猜出一个 $k = 1$ 的 BPST 瞬子。如果想要找出 $S^4$ 上拓扑荷 $k = 2, 3, 100$ 的**所有** $\mathrm{SU}(2)$ 瞬子呢？靠解四维非线性 PDE 几乎是天方夜谭！

1978 年 **Atiyah–Drinfeld–Hitchin–Manin（ADHM）** 联手利用 Ward 对应完成了惊世骇俗的降维打击：
1. 把欧氏四维球面 $S^4 = \mathbb{HP}^1$（四元数射影直线）通过 Hopf 投影 $\mathbb{CP}^3 \twoheadrightarrow \mathbb{HP}^1$（把 $\mathbb{C}^4 = \mathbb{H}^2$ 中复直线映成四元数直线！）提升到 $\mathbb{CP}^3$！此时**每一条时空点直线 $L_x \cong \mathbb{CP}^1$ 恰好就是该纤维化的纤维！**
2. 按 Ward 对应，$S^4$ 上所有荷为 $k$ 的 $\mathrm{SU}(2)$ 瞬子（$c_1 = 0, c_2 = k$）精确等价于 $\mathbb{CP}^3$ 上在每条实纤维 $L_x$ 上均平凡、带正定实结构的秩 $2$ 全纯丛 $E$（且 $c_1(E)=0, c_2(E)=k$）。
3. **Horrocks–Barth monad 构造**：代数几何学家证明，满足 $H^1(\mathbb{CP}^3, E(-2)) = 0$ 的这类全纯丛 $E$，全部都能写成一个极其干净的 **3 项线性代数复形（monad）的上同调** $E = \ker\beta / \operatorname{im}\alpha$：

$$0 \longrightarrow V \otimes \mathcal{O}(-1) \xrightarrow{\;\alpha(Z)\;} W \otimes \mathcal{O} \xrightarrow{\;\beta(Z)\;} V^* \otimes \mathcal{O}(1) \longrightarrow 0,$$

其中 $V \cong \mathbb{C}^k$、$W \cong \mathbb{C}^{2k + 2}$！因为映射 $\alpha(Z), \beta(Z)$ 分别是齐次度 $+1$ 的线丛映射，它们**只是关于 $Z^\alpha$ 严格线性的常数矩阵！** 而复形条件 $\beta(Z)\circ\alpha(Z) = 0$ 彻底沦为一小撮**纯有限维二次矩阵代数方程**（即所谓的 **ADHM 方程**）！

**验算自由度（模空间维数）！** 对于 $S^4$ 上的 $k$-瞬子 $\mathrm{SU}(2)$ 理论，Atiyah–Hitchin–Singer 指标定理算出的瞬子模空间维数是 **$8k - 3$**！
- $k = 1$（BPST 瞬子）：$8(1) - 3 = \mathbf{5}$ 维——正好是 **$4$ 个中心位置坐标 $x_0^\mu$ + $1$ 个尺度大小 $\rho$！**
- 一般 $k$：ADHM 矩阵自由度减去 $\mathrm{O}(k)$ 商对称性精确吐出 **$8k - 3$** 个实参数！（而且连显式 $A_\mu(x)$ 也能由矩阵公式 $A_\mu = U^\dagger \partial_\mu U$ 一行写出来！）

---

## 5. Penrose 非线性引力子（1976）与 googly 问题

如果说 Ward 对应是用**扭量空间上的向量丛**编码非线性规范场，那么 **Penrose（1976）** 更进一步发问：能不能用**扭量空间自身复结构的弯曲形变**，来编码爱因斯坦的非线性引力场方程？

### 5.1 弯曲扭量空间 $\mathcal{PT}$ 与自对偶 Einstein 方程

在平坦复 Minkowski 空间里，扭量空间 $\mathbb{PT}'$ 是一个标准复 3-流形，带着两样天然几何结构：
1. 到 $\mathbb{CP}^1$（协调变量 $\pi_{A'}$）的**全纯纤维化** $\mathbb{PT}' \xrightarrow{\pi} \mathbb{CP}^1$（每一根纤维都是复平面 $\mathbb{C}^2_\omega$！）；
2. 每根纤维上的**常全纯辛 2-形式** $\mu := \frac{1}{2}\mathrm{d}\omega_A \wedge \mathrm{d}\omega^A$（以及欧拉 1-形式 $\tau := \pi_{A'}\mathrm{d}\pi^{A'}$）。

**Penrose 非线性引力子定理（1976）**：将 $\mathbb{PT}'$ 的复结构做一个小形变，得到一个新的复 3-流形 $\mathcal{PT}$，只要保留以下两条结构：
- 依然存在全纯投影 $\mathcal{PT} \to \mathbb{CP}^1$；
- 每根纤维上依然存在一个带权的全纯辛 2-形式（取值于 $\mathcal{O}(2)$ 的 $\mu \in \Omega^2_{\mathrm{vert}}(2)$）。

那么由 **Kodaira 复形变定理**（因为未形变直线 $L_x$ 的法丛 $N_{L_x/\mathbb{PT}} \cong \mathcal{O}(1)\oplus\mathcal{O}(1)$ 满足 $H^1(\mathbb{CP}^1, \mathcal{O}(1)\oplus\mathcal{O}(1)) = 0$，且 $\dim H^0(\mathbb{CP}^1, \mathcal{O}(1)\oplus\mathcal{O}(1)) = 2 + 2 = \mathbf{4}$！）：
1. **自动长出一个 $4$ 复维的全纯有理曲线家族** $\{L_x \cong \mathbb{CP}^1\}_{x\in\mathcal{M}}$——它**重新定义了弯曲的四维时空 $\mathcal{M}$**！
2. **反向定义共形度规**：宣告两无限近时空点 $x, x+\delta x$ **类光分离** $\iff$ 曲线 $L_x$ 与 $L_{x+\delta x}$ **在 $\mathcal{PT}$ 中相交**！（且该弯曲度规自动满足**自对偶条件 $\Psi_{ABCD} = 0$**！）
3. **纤维辛 2-形式 $\mu$ 自动锁定 Ricci 平坦！** 只要保住了 $\mathcal{O}(2)$ 值的全纯辛形式 $\mu$，该共形类里就存在唯一的**真空爱因斯坦度规 $R_{\mu\nu} = 0$（且 $\Psi_{ABCD} = 0$）**！

**震撼对照总结表**：

| 物理理论（4D 复/欧氏时空） | 平坦自由线性版（第 3 章） | 完整非线性自对偶版（本章） |
| --- | --- | --- |
| **自对偶 Yang–Mills** | $H^1(\mathbb{PT}, \mathcal{O}(-2))$ / $\mathcal{O}(0)$ | $\mathbb{PT}$ 上全纯向量丛 $E$（**Ward 对应 / ADHM**） |
| **自对偶 Einstein 引力** | $H^1(\mathbb{PT}, \mathcal{O}(2))$（线性哈密顿形变！） | $\mathbb{PT}$ 自身复结构形变 $\mathcal{PT}$（**非线性引力子**） |

（注：为什么是 $\mathcal{O}(2)$？因为 $H^1(\mathbb{PT}, \mathcal{O}(2))$ 的元素恰好生成纤维上的保辛矢量场 $X_h = \frac{\partial h}{\partial\omega^A}\frac{\partial}{\partial\omega_A}$——也就是对扭量空间粘合函数做无穷小典范变换，正是 **Plebański 天堂方程**与第 5 章 **天球全息 $w_{1+\infty}$ 代数**的直接祖先！）

### 5.2 googly 问题：扭量理论半个世纪的未竟之梦

Penrose 非线性引力子令人拍案叫绝，但它有一个巨大的“阿喀琉斯之踵”：它只编码了**一半**的引力子——**自对偶（正螺旋度）引力场**（$\Psi_{ABCD} = 0$）！怎样把**另一半（反自对偶 / 负螺旋度 $\tilde\Psi_{A'B'C'D'}$）**也用同样优美的纯复几何塞进扭量空间里，组合成完整的广义相对论？这就是 Penrose 用板球术语命名的著名开放难题——**googly 问题**！（在[第 5 章](./05-twistor-strings-amplitudes-celestial.md)里，我们将看到 Witten 扭量弦论、超扭量 $\mathbb{CP}^{3|4}$ 和 Ambitwistor 弦论是如何从“散射振幅”角度绝地反击这一难题的。）

---

## 小结

- **自对偶 = $\alpha$-平面平坦**：旋量分解 $F_{ABA'B'} = \varepsilon_{A'B'}\varphi_{AB} + \varepsilon_{AB}\tilde\varphi_{A'B'}$ 让 ASD 方程 $\tilde\varphi_{A'B'} = 0$ 精确等价于联络在一切 $\alpha$-平面上平坦。
- **Ward 对应**：ASD $\mathrm{GL}(n,\mathbb{C})$ 规范场 $\leftrightarrow$ $\mathbb{PT}_U$ 上沿每条 $L_x$ 全纯平凡的秩 $n$ 全纯向量丛；反向由 Birkhoff 分解 $P = H_0^{-1}H_1$ 加 Liouville 定理直接读出 $A_{AA'}(x)$。
- **ADHM 构造**：$S^4$ 上全部荷 $k$ 瞬子（模空间维数 $8k-3$）经 monad 复形化为纯有限维矩阵代数方程。
- **非线性引力子与 googly 问题**：保纤维辛形式的扭量复结构形变 $\mathcal{PT}$ 自动生出 4 维弯曲时空与自对偶 Ricci 平坦度规；如何同时装进另一螺旋度引力子仍是著名的 googly 问题。

---

## 自检问题

1. **为什么在 Ward 对应的反向构造中，$H^0(\mathbb{CP}^1, \mathcal{O}(1)\otimes\mathbb{C}^{n\times n})$ 能保证 $\big(\pi^{A'}\nabla_{AA'} H_0\big) H_0^{-1}$ 必定是关于 $\pi_{A'}$ 的线性函数 $\pi^{A'} A_{AA'}(x)$？如果它取值于 $\mathcal{O}(0)$ 而不是 $\mathcal{O}(1)$，结论会变成什么？**

<details markdown="1">
<summary>点击显示答案</summary>

1. 矩阵元素 $M_A(\pi) := (\pi^{A'}\nabla_{AA'} H_0) H_0^{-1} = (\pi^{A'}\nabla_{AA'} H_1) H_1^{-1}$ 分别在 $U_0\cap L_x$ 与 $U_1\cap L_x$ 上全纯，故构成 $\mathbb{CP}^1$ 上全纯截面。看齐次度：过渡矩阵 $P$ 与分裂因子 $H_0, H_1$ 均是 $\pi_{A'}$ 的**零次**函数；算符 $\pi^{A'}\nabla_{AA'}$ 乘上了一个 $\pi^{A'}$，故 $M_A(\pi)$ 是**齐次 $1$ 次**全纯函数，即落在 **$H^0(\mathbb{CP}^1, \mathcal{O}(1)\otimes\mathfrak{gl}(n,\mathbb{C}))$** 中！

由[代数几何第 9 章](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)，$H^0(\mathbb{CP}^1, \mathcal{O}(1))$ 是 **$2$ 维**，精确由 $\{\pi^{0'}, \pi^{1'}\}$ 张成！因此每个矩阵元素必唯一写成 $M_A(x,\pi) = \pi^{0'} A_{A0'}(x) + \pi^{1'} A_{A1'}(x) = \pi^{A'} A_{AA'}(x)$，系数 $A_{AA'}(x)$ 与 $\pi$ 无关！

2. 若换成齐次度 $0$（取值于 $\mathcal{O}(0)$），则 $H^0(\mathbb{CP}^1, \mathcal{O}(0)) = \mathbb{C}$ 是 $1$ 维常数，它只依赖 $x$ 而不能携带旋量指标 $A'$——这正是**规范变换** $H_0 \mapsto g(x) H_0,\; H_1 \mapsto g(x) H_1$ 的自由度（导致 $A_{AA'} \mapsto g A_{AA'} g^{-1} + (\nabla_{AA'} g) g^{-1}$！）！

</details>

2. **从 Ward 对应反向构造的方程 $\pi^{A'}(\nabla_{AA'} - A_{AA'}) H_0 = 0$ 出发，亲手验证该规范势 $A_{AA'}$ 确实自动满足自对偶 Yang–Mills 方程 $\tilde\varphi_{A'B'} = 0$！**

<details markdown="1">
<summary>点击显示答案</summary>

简记协变导数 $D_{AA'} := \nabla_{AA'} - A_{AA'}$。已知对一切 $\pi_{A'} \in \mathbb{C}^2\setminus\{0\}$，存在**可逆矩阵** $H_0(x, \pi)$ 满足：

$$\pi^{A'} D_{AA'} H_0 = 0 \qquad (A = 0, 1).$$

对任意给定的 $\pi$，把两个算子 $\pi^{A'} D_{0A'}$ 与 $\pi^{B'} D_{1B'}$ 作对易子并作用在 $H_0$ 上：

$$0 = \big[\pi^{A'} D_{0A'},\; \pi^{B'} D_{1B'}\big]\, H_0 = \pi^{A'}\pi^{B'}\,[D_{0A'}, D_{1B'}]\, H_0 = -\pi^{A'}\pi^{B'} F_{01A'B'}\, H_0!$$

因为 $H_0$ **可逆**，右乘 $H_0^{-1}$ 立得：

$$\pi^{A'}\pi^{B'} F_{01A'B'}(x) = 0 \qquad (\forall\, \pi \in \mathbb{C}^2\setminus\{0\}).$$

代入自对偶/反自对偶分解 $F_{ABA'B'} = \varepsilon_{A'B'}\varphi_{AB} + \varepsilon_{AB}\tilde\varphi_{A'B'}$：第一项因 $\pi^{A'}\pi^{B'}\varepsilon_{A'B'} = 0$ 自动消失；第二项因 $\varepsilon_{01} = 1$ 剩下 **$\tilde\varphi_{A'B'}(x)\,\pi^{A'}\pi^{B'} = 0$** 对所有 $\pi$ 恒成立！因 $\tilde\varphi_{A'B'}$ 对称，二次型恒为零唯一迫使 **$\tilde\varphi_{A'B'}(x) \equiv 0$**！

</details>

3. **解释为什么在 Penrose 非线性引力子定理中，平坦扭量空间里直线 $L_x \cong \mathbb{CP}^1$ 的法丛恰是 $N_{L_x/\mathbb{PT}} \cong \mathcal{O}(1)\oplus\mathcal{O}(1)$，并据此算出复时空维数 $\dim_{\mathbb{C}}\mathcal{M} = 4$ 与形变无障碍条件 $H^1 = 0$！**

<details markdown="1">
<summary>点击显示答案</summary>

取直线 $L_x = \{\omega^A = 0\} \subset \mathbb{CP}^3$（由 Poincaré 平移，每条直线都等价！）。其法向坐标正是 $\omega^A$（$A = 0, 1$）。回忆 $\omega^A$ 与 $\pi_{A'}$ 同为 $\mathbb{CP}^3$ 的齐次 $1$ 次坐标！在仿射卡 $U_0 = \{\pi_{0'}\ne 0\}$ 与 $U_1 = \{\pi_{1'}\ne 0\}$ 上，法向量坐标满足 $\frac{\omega^A}{\pi_{0'}} = \frac{\pi_{1'}}{\pi_{0'}}\cdot\frac{\omega^A}{\pi_{1'}} = z\cdot\frac{\omega^A}{\pi_{1'}}$！这恰好是两份 $\mathcal{O}(1)$ 的过渡律 $s_0 = z^1 s_1$！因此：

$$N_{L_x/\mathbb{PT}} \cong \mathcal{O}(1) \oplus \mathcal{O}(1)!$$

套用[代数几何第 9 章](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)算出的 $\mathbb{CP}^1$ 线丛上同调表：
- **无穷小形变空间（即弯曲时空的切空间 $T_x\mathcal{M}$！）**：

$$H^0\big(\mathbb{CP}^1, \mathcal{O}(1)\oplus\mathcal{O}(1)\big) \cong \mathbb{C}^2 \oplus \mathbb{C}^2 \cong \mathbb{C}^4 \implies \dim_{\mathbb{C}}\mathcal{M} = 4!$$

- **形变障碍空间**：

$$H^1\big(\mathbb{CP}^1, \mathcal{O}(1)\oplus\mathcal{O}(1)\big) = 0 \oplus 0 = 0!$$

（**无障碍！** 任何小复结构形变都能唯一延拓出光滑的 $4$ 复维时空流形 $\mathcal{M}$！）

</details>

4. **检查 ADHM 构造中的单调性条件：对荷为 $k$ 的 $\mathrm{SU}(2)$ 瞬子，monad 复形 $0\to \mathcal{O}(-1)^{\oplus k}\to\mathcal{O}^{\oplus(2k+2)}\to\mathcal{O}(1)^{\oplus k}\to 0$ 的总秩与第一、第二 Chern 类是否精确匹配 $\operatorname{rk}(E)=2,\; c_1(E)=0,\; c_2(E)=k$？**

<details markdown="1">
<summary>点击显示答案</summary>

利用示性类的乘法性与秩的可加性（[拓扑学第 6 章](../../topology/docs/06-characteristic-classes-chern-weil.md)），对 monad $E = \ker\beta / \operatorname{im}\alpha$ 有：
1. **秩**：$\operatorname{rk}(E) = (2k + 2) - k - k = \mathbf{2}$！
2. **全 Chern 类**（记 $H = c_1(\mathcal{O}(1))$）：

$$c(E) = \frac{c(\mathcal{O}^{\oplus(2k+2)})}{c(\mathcal{O}(-1)^{\oplus k})\, c(\mathcal{O}(1)^{\oplus k})} = \frac{1}{(1 - H)^k (1 + H)^k} = \frac{1}{(1 - H^2)^k} = 1 + k H^2 + O(H^4)!$$

逐阶比对系数：
- **$H^1$ 项**：$c_1(E) = \mathbf{0}$！
- **$H^2$ 项**：$c_2(E) = \mathbf{k H^2}$！（瞬子数精确等于 **$k$**！）

一分不差！

</details>

5. **结合 $k=1$ BPST 瞬子（模空间维数 $8(1)-3 = 5$）的显式形式 $A(x) = \operatorname{Im}\frac{\bar x\,\mathrm{d}x}{\lvert x\rvert^2+\rho^2}$，说明哪 5 个连续参数决定了一个一般 $k=1$ 瞬子；为什么对于 $\mathrm{SU}(3)$ 规范群，$k=1$ 瞬子模空间维数会大于 $5$？**

<details markdown="1">
<summary>点击显示答案</summary>

1. **$\mathrm{SU}(2)$ 的 $5$ 个模参数**：在 $\mathbb{R}^4$ 中做平移 $x \mapsto x - x_0$ 依然是自对偶解，贡献 **$4$ 个中心位置参数 $x_0^\mu \in \mathbb{R}^4$**；再改变**尺度半径 $\rho \in \mathbb{R}_{\gt 0}$**（利用 4D Yang–Mills 的经典共形不变性！），贡献 **$1$ 个尺度参数**！（整体 $\mathrm{SU}(2)$ 规范旋转在 BPST 球对称解上可以被 $\mathrm{SO}(4)$ 旋转吸收掉，不产生额外全局模——只差 $4+1=5$ 个！）
2. **为何 $\mathrm{SU}(3)$ 模空间更大？** 一般 $\mathrm{SU}(N)$ 的 $k$-瞬子模空间维数由指标定理给出为 **$4kN - (N^2 - 1)$**（对于 $k \ge N/2$）。具体把一个 $\mathrm{SU}(2)$ $1$-瞬子嵌进 $\mathrm{SU}(3)$ 的左上角时，在 $\mathrm{SU}(3)$ 中能对它做非平凡全局旋转的群商空间 $\mathrm{SU}(3) / \mathrm{S}(\mathrm{U}(2)\times\mathrm{U}(1)) \cong \mathbb{CP}^2$ 贡献额外的 **$4$ 维内部规范取向模**！不过对于 $\mathrm{SU}(3)$ 的 $k=1$ 瞬子，维数恰为 $5 + 4 = \mathbf{9}$ 维（注意 $4\cdot 1\cdot 3 - 8 = 4$ 少算了稳定子维度 $+5$！精确公式对 $k=1$ 总是 $4N - 3 = 12 - 3 = 9$ 维！）。

</details>

---

## 参考

- R. S. Ward & R. O. Wells, *Twistor Geometry and Field Theory*, Cambridge University Press (1990), Ch. 8–9（Ward 对应、ADHM 与非线性引力子最完整的标准教材）。
- M. F. Atiyah, *Geometry of Yang–Mills Fields*, Fermi Lectures, Pisa (1979)（极薄极精炼，ADHM 构造原著者亲笔）。
- L. J. Mason & N. M. J. Woodhouse, *Integrability, Self-Duality, and Twistor Theory*, Oxford University Press (1996)（从可积系统与 KP/KdV 统一看 Ward 对应）。
- R. Penrose, *Nonlinear Gravitons and Curved Twistor Theory*, Gen. Rel. Grav. 7 (1976), 31–52（非线性引力子开山之作）。
