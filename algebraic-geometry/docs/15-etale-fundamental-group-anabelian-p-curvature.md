# 平展基本群、远阿贝尔截面猜想与 Grothendieck–Katz $p$-曲率猜想

> **路线图位置**：代数几何 · 第五部分（纯动机梦想、标准猜想与现代同伦动机）· 第 15 章  
> **前置知识**：[代数曲线、椭圆曲线与阿贝尔簇](./02-curves-elliptic-curves-abelian-varieties.md)、[概形与点函子入门](./03-schemes-and-functor-of-points.md)、[Weil 上同调与 $\ell$-进平展上同调导览](./06-weil-cohomology-and-etale-cohomology.md)、[代数闭链等价关系、Tannakian 范畴与动机伽罗瓦群](./13-tannakian-categories-motivic-galois-group.md)、[曲面、亏格与基本群](../../topology/docs/02-surfaces-genus-fundamental-group.md)、[纤维丛、联络与规范场](../../topology/docs/05-fiber-bundles-connections-gauge.md)、[覆叠空间、单值性、黎曼面与 Riemann–Hurwitz 公式](../../topology/docs/07-covering-spaces-monodromy-riemann-surfaces.md)、[伽罗瓦理论](../../abstract-algebra/docs/05-galois-theory.md)、[椭圆曲线、Mordell–Weil 定理与 BSD 猜想](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)、[局部与全局类域论及 Chebotarev 密度定理](../../number-theory/docs/18-class-field-theory-chebotarev.md)、[丢番图逼近、超越数论与高亏格曲线](../../number-theory/docs/20-diophantine-approximation-transcendence.md)、[丢番图几何进阶：Brauer–Manin 障碍、Chabauty–Coleman 与 $abc$ 猜想](../../number-theory/docs/24-diophantine-geometry-brauer-manin-chabauty.md)  
> **学习目标**：掌握 Grothendieck 的伽罗瓦范畴定理（SGA1）与平展基本群 $\pi_1^{\text{ét}}(X, \bar{x})$ 如何将拓扑覆叠空间理论与域的伽罗瓦理论融为一体；理解基本同伦短正合列、Belyi 定理与儿童画（dessins d'enfants）如何把绝对伽罗瓦群 $G_{\mathbb{Q}}$ 忠实地实现为组合图上的对称群；掌握远阿贝尔（anabelian）几何的思想与 Grothendieck 截面猜想，完整证明截面映射的单射性并看清满射性为何直指丢番图几何的终极奥秘；最后转向代数微分方程与平坦联络，掌握特征 $p$ 下 $p$-曲率 $\psi_p(\nabla)$ 的定义、$\mathcal{O}_X$-线性性证明与 Cartier 定理（含显式投影算子），亲手算通指数方程与 Euler 方程 $y' = \frac{\alpha}{x}y$ 的 $p$-曲率，理解 Grothendieck–Katz $p$-曲率猜想、Katz 对 Gauss–Manin 联络的证明以及通过 Tannaka 微分伽罗瓦群联结起来的 Katz Lie 代数猜想。

---

## 1. 一句话总结

**Grothendieck 用“有限平展覆叠”与“Tannaka 重构”为现代算术几何留下了两座尚未被完全登顶的传奇灯塔：其一是通过平展基本群 $\pi_1^{\text{ét}}(X)$ 把拓扑覆叠与绝对伽罗瓦群拧成一根绳索，借儿童画观察 $G_{\mathbb{Q}}$，并以远阿贝尔截面猜想试图从纯群论截面中完整复原高亏格曲线的全部有理点；其二是通过特征 $p$ 独有的 $p$-曲率算子 $\psi_p(\nabla)$ 探测特征 $0$ 代数微分方程的算术密码，以 Grothendieck–Katz 猜想断言“模几乎所有素数都有满秩解”等价于方程在复数域上只有有限单值群与全体代数解。**

---

## 2. Grothendieck 平展基本群 $\pi_1^{\text{ét}}(X)$：拓扑与伽罗瓦的大一统

在学习[抽象代数第 5 章](../../abstract-algebra/docs/05-galois-theory.md)和[拓扑学第 7 章](../../topology/docs/07-covering-spaces-monodromy-riemann-surfaces.md)时，任何细心的读者都会被一种诡异的“既视感”击中：

- **域的伽罗瓦理论**：给定基域 $K$，有限可分扩张 $L/K$ 与绝对伽罗瓦群 $G_K = \operatorname{Gal}(K^{\mathrm{sep}}/K)$ 的有限传递连续作用集合之间存在反变/协变对应，正规扩张对应正规子群，扩张次数等于轨道大小；
- **拓扑覆叠空间理论**：给定连通局部单连通空间 $M$，有限连通覆叠空间 $Y \to M$ 与基本群 $\pi_1^{\mathrm{top}}(M, x_0)$ 的有限传递作用集合之间存在完全平行的对应，正规覆叠对应正规子群，覆叠叶数等于纤维基数。

两套定理不仅词汇一一对应，连证明节奏都如出一辙。然而，拓扑学依赖的是**连续路径的同伦类**，而在数域 $\mathbb{Q}$ 或有限域 $\mathbb{F}_p$ 上的代数簇里（在 Zariski 拓扑下），根本不存在有意义的连续道路！

1960 年代初，Alexander Grothendieck 在《代数几何讨论班第一卷》（SGA1）中完成了一次惊艳的视角反转：**不要先定义“道路”再造基本群，而是直接把“全体有限覆叠组成的范畴”当作第一性对象，把基本群定义为纤维函子的自同构群！**

### 2.1 伽罗瓦范畴与 SGA1 基本定理

Grothendieck 从上面两套理论中提炼出纯范畴论的公理骨架。一个**伽罗瓦范畴（Galois category）**是一个二元组 $(\mathcal{C}, F)$，其中 $\mathcal{C}$ 是一个范畴，$F\colon \mathcal{C} \to \mathbf{FinSet}$ 是映入有限集合范畴的协变函子（称为**纤维函子**），满足六条自然公理：

**1.** $\mathcal{C}$ 存在终对象与任意有限纤维积（即一切有限极限）；

**2.** $\mathcal{C}$ 存在始对象、有限不交并（余积）以及对象对有限群作用的商（即一切有限余极限与有限群商）；

**3.** $\mathcal{C}$ 中任意态射 $u\colon Y \to Z$ 均可分解为严格满态射 $Y \twoheadrightarrow Y'$ 与单态射 $Y' \hookrightarrow Z$ 的复合，且 $Y'$ 是 $Z$ 的直和项（即 $Z \cong Y' \sqcup Y''$）；

**4.** 纤维函子 $F$ 左正合（保持终对象与有限纤维积）；

**5.** $F$ 保持有限余积、有限群商与严格满态射；

**6.** $F$ 是**保守的（conservative）**：若 $F(u)$ 是有限集合的双射，则 $u$ 必为 $\mathcal{C}$ 中的同构。

在这六条公理下，SGA1 证明了与[第 13 章](./13-tannakian-categories-motivic-galois-group.md) Tannaka–Krein 重构定理遥相呼应的集合论版本：

> **Grothendieck 伽罗瓦范畴定理（SGA1，Exposé V）**：设 $(\mathcal{C}, F)$ 是一个伽罗瓦范畴。记纤维函子的自然自同构群为
>
> $$\pi \;:=\; \operatorname{Aut}(F).$$
>
> 当 $\pi$ 赋予逐点收敛拓扑（等价于在所有连通伽罗瓦对象 $P_i$ 上取自同构群的逆极限 $\pi \cong \varprojlim_i \operatorname{Aut}_{\mathcal{C}}(P_i)^{\mathrm{op}}$）时，$\pi$ 是一个**射影有限群（profinite group）**，且纤维函子 $F$ 诱导了范畴等价：
>
> $$F\colon \mathcal{C} \;\xrightarrow{\;\sim\;}\; \mathbf{FinSet}\text{-}\pi \quad\text{（有限连续 }\pi\text{-集合范畴）}.$$
>
> 此外，同一伽罗瓦范畴 $\mathcal{C}$ 上任意两个纤维函子 $F, F'$ 必然彼此同构（同构的非典范选择即拓扑里“连接两基点的道路”），因此群 $\pi$ 在不计内自同构的意义下完全不依赖于纤维函子的选取。

### 2.2 平展基本群的定义与两大奠基算例

回到概形的世界（[第 3 章](./03-schemes-and-functor-of-points.md)与[第 6 章](./06-weil-cohomology-and-etale-cohomology.md)）。设 $X$ 是一个连通概形。所谓 $X$ 上的一个**有限平展覆叠（finite étale cover）**，就是一个有限且平展的概形态射 $Y \to X$（几何直觉：局部同构、有限叶且处处无分歧的代数覆叠）。全体有限平展覆叠构成范畴 $\mathbf{FEt}(X)$（态射为 $X$-概形态射）。

为了定义纤维函子，在 $X$ 上任取一个**几何点（geometric point）** $\bar{x}\colon \operatorname{Spec}\Omega \to X$（其中 $\Omega$ 是某个代数闭域）。对任意有限平展覆叠 $f\colon Y \to X$，取其在 $\bar{x}$ 处的几何纤维：

$$F_{\bar{x}}(Y) \;:=\; \operatorname{Hom}_X(\operatorname{Spec}\Omega,\, Y) \;=\; Y_{\bar{x}}(\Omega).$$

因为 $f$ 有限平展，$F_{\bar{x}}(Y)$ 是一个有限集合，其基数正是覆叠的次数（叶数）。SGA1 验证了 $(\mathbf{FEt}(X), F_{\bar{x}})$ 满足全部六条伽罗瓦公理！由此我们正式定义 $X$ 在基点 $\bar{x}$ 处的**平展基本群（étale fundamental group）**：

$$\pi_1^{\text{ét}}(X, \bar{x}) \;:=\; \operatorname{Aut}(F_{\bar{x}}).$$

立即检验两个奠基性的例子，亲眼见证两座看似无关的大陆如何瞬间合龙：

**例 1（单点概形 $X = \operatorname{Spec} K$，域的伽罗瓦理论）**：
域 $K$ 上的有限平展代数正是有限可分 $K$-代数的有限直积：$A \cong \prod_{i=1}^r L_i$，其中每个 $L_i/K$ 是有限可分域扩张。选取几何点 $\bar{x}\colon \operatorname{Spec}\bar{K} \to \operatorname{Spec} K$（它同时锁定了一个可分闭包 $K^{\mathrm{sep}} \subset \bar{K}$），则对连通对象 $Y = \operatorname{Spec} L$，

$$F_{\bar{x}}(\operatorname{Spec} L) \;=\; \operatorname{Hom}_K(L,\, K^{\mathrm{sep}}).$$

绝对伽罗瓦群 $G_K = \operatorname{Gal}(K^{\mathrm{sep}}/K)$ 通过左复合自然作用在所有嵌入集合 $\operatorname{Hom}_K(L, K^{\mathrm{sep}})$ 上，且给出了全部自然自同构：

$$\pi_1^{\text{ét}}(\operatorname{Spec} K,\, \bar{x}) \;\cong\; G_K \;=\; \operatorname{Gal}(K^{\mathrm{sep}}/K).$$

**例 2（复代数簇 $X/\mathbb{C}$，拓扑基本群的射影有限完备化）**：
设 $X$ 是复数域 $\mathbb{C}$ 上的连通有限型概形，取几何点 $\bar{x} \in X(\mathbb{C})$。将代数覆叠赋予复解析拓扑，得到解析化函子 $\mathbf{FEt}(X) \to \mathbf{FinCov}(X(\mathbb{C}))$。根据广义**黎曼存在性定理（Riemann Existence Theorem，Grauert–Remmert / GAGA）**，复代数簇上的任意拓扑有限覆叠空间都自动带有唯一的代数结构，因此该函子是**范畴等价**！

另一方面，有限 $\pi_1^{\mathrm{top}}(X(\mathbb{C}), \bar{x})$-集合的作用必然经由某个有限商群 $\pi_1^{\mathrm{top}}/N$ 分解，从而与射影有限完备化上的连续有限集合完全等价。因此：

$$\pi_1^{\text{ét}}(X, \bar{x}) \;\cong\; \widehat{\pi}_1^{\mathrm{top}}(X(\mathbb{C}), \bar{x}) \;:=\; \varprojlim_{N \trianglelefteq_f \pi_1^{\mathrm{top}}} \pi_1^{\mathrm{top}}(X(\mathbb{C}), \bar{x}) / N.$$

例如，对复穿孔直线 $\mathbb{G}_{m,\mathbb{C}} = \operatorname{Spec}\mathbb{C}[t, t^{-1}]$，经典拓扑基本群是 $\pi_1^{\mathrm{top}}(\mathbb{C}^\times) \cong \mathbb{Z}$，故其平展基本群是全体整数的射影有限完备化 $\pi_1^{\text{ét}}(\mathbb{G}_{m,\mathbb{C}}) \cong \widehat{\mathbb{Z}} \cong \prod_p \mathbb{Z}_p$（对应全体 Kummer 覆叠 $z \mapsto z^n$）；对复仿射直线 $\mathbb{A}^1_{\mathbb{C}}$，由于 $\mathbb{C}$ 单连通，$\pi_1^{\text{ét}}(\mathbb{A}^1_{\mathbb{C}}) = 1$。但需警醒：在正特征 $p \gt 0$ 下，Artin–Schreier 方程 $y^p - y = f(x)$ 提供了无穷多个野分歧（在无穷远处）的有限平展覆叠，致使 $\pi_1^{\text{ét}}(\mathbb{A}^1_{\overline{\mathbb{F}}_p})$ 异常庞大，绝不平凡！

| 对比维度 | 域的伽罗瓦理论（$X = \operatorname{Spec} K$） | 复拓扑覆叠（$X/\mathbb{C}$） | 一般连通概形 $X$（SGA1 统一框架） |
| :--- | :--- | :--- | :--- |
| 覆叠对象 $\mathbf{FEt}(X)$ | 有限可分域扩张的有限直积 | 有限叶拓扑覆叠空间 | 有限平展态射 $Y \to X$ |
| 基点与纤维函子 | 可分闭包 $K^{\mathrm{sep}}$，嵌入集 $\operatorname{Hom}_K(L, K^{\mathrm{sep}})$ | 基点 $x_0 \in X(\mathbb{C})$，拓扑纤维 $f^{-1}(x_0)$ | 几何点 $\bar{x}\colon \operatorname{Spec}\Omega \to X$，几何纤维 $Y_{\bar{x}}(\Omega)$ |
| 基本群 $\operatorname{Aut}(F_{\bar{x}})$ | $G_K = \operatorname{Gal}(K^{\mathrm{sep}}/K)$ | $\widehat{\pi}_1^{\mathrm{top}}(X(\mathbb{C}), x_0)$ | $\pi_1^{\text{ét}}(X, \bar{x})$（射影有限群） |
| 连通对象 $\leftrightarrow$ 群作用 | 有限可分扩张 $\leftrightarrow$ 有限传递 $G_K$-集 | 连通有限覆叠 $\leftrightarrow$ 有限传递 $\pi_1$-集 | 连通有限平展覆叠 $\leftrightarrow$ 有限传递 $\pi_1^{\text{ét}}$-集 |

### 2.3 基本同伦短正合列（SGA1）

现在把上述两个极端例子合二为一：考虑定义在特征 $0$ 域 $K$（例如数域 $\mathbb{Q}$）上的**几何连通**代数簇 $X/K$（即基变换 $X_{\bar{K}} := X \times_{\operatorname{Spec} K} \operatorname{Spec}\bar{K}$ 依然连通）。

在几何点 $\bar{x}\colon \operatorname{Spec}\bar{K} \to X_{\bar{K}} \to X \to \operatorname{Spec} K$ 上，由平展基本群的函子性，自然态射 $X_{\bar{K}} \to X$ 与结构态射 $p\colon X \to \operatorname{Spec} K$ 诱导出一串连续群同态。SGA1（Exposé IX，定理 6.1）证明了现代算术几何中最核心的一条短正合列——**基本同伦短正合列**：

$$1 \longrightarrow \pi_1^{\text{ét}}(X_{\bar{K}}, \bar{x}) \longrightarrow \pi_1^{\text{ét}}(X, \bar{x}) \xrightarrow{\;p_*\;} G_K \longrightarrow 1.$$

（注：在任意特征下，只要将 $\bar{K}$ 换成可分闭包 $K^{\mathrm{sep}}$ 且假设 $X$ 在 $K$ 上拟紧拟分离并满足几何连通与 $H^0(X, \mathcal{O}_X) = K$——特别地当 $X$ 固有或 $\operatorname{char} K = 0$ 时——该短正合列均严格成立。）

请细细品味这三项的分工：

- **左端 $\Delta_X := \pi_1^{\text{ét}}(X_{\bar{K}}, \bar{x})$** 称为**几何基本群**：当 $K \hookrightarrow \mathbb{C}$ 时，由 Lefschetz 原理它就是 $\widehat{\pi}_1^{\mathrm{top}}(X(\mathbb{C}), \bar{x})$，纯粹编码着复流形 $X(\mathbb{C})$ 的拓扑骨架；
- **右端 $G_K$** 是基域的绝对伽罗瓦群，纯粹编码着基域的算术；
- **中间 $\pi_1^{\text{ét}}(X, \bar{x})$** 称为**算术基本群**：它把几何拓扑与数论算术焊死在了一个群扩张里！

这条群扩张立刻诱导了一个典范的**外伽罗瓦表示（outer Galois representation）**：

$$\rho_X\colon G_K \longrightarrow \operatorname{Out}(\Delta_X) \;:=\; \operatorname{Aut}(\Delta_X) / \operatorname{Inn}(\Delta_X).$$

构造方法极为直接：任取 $\sigma \in G_K$，因为 $p_*$ 满射，可挑一个提升 $\tilde{\sigma} \in \pi_1^{\text{ét}}(X, \bar{x})$；因为 $\Delta_X$ 是正规子群，共轭作用 $\gamma \mapsto \tilde{\sigma}\gamma\tilde{\sigma}^{-1}$ 给出 $\Delta_X$ 的一个自同构。若换另一个提升 $\tilde{\sigma}' = \delta \tilde{\sigma}$（$\delta \in \Delta_X$），新自同构只差了一个内自同构 $\operatorname{Ad}(\delta) \in \operatorname{Inn}(\Delta_X)$，因此在商群 $\operatorname{Out}(\Delta_X)$ 中的像完全良定义！

顺便一提：对 $\Delta_X$ 取最大阿贝尔商再投射到 $\ell$-进部分，得到的正是[第 6 章](./06-weil-cohomology-and-etale-cohomology.md)里熟悉的 $\ell$-进平展同调与 Galois 表示：

$$\Delta_X^{\mathrm{ab}} \otimes_{\widehat{\mathbb{Z}}} \mathbb{Z}_\ell \;\cong\; H_1^{\text{ét}}(X_{\bar{K}}, \mathbb{Z}_\ell) \;=\; \operatorname{Hom}_{\mathbb{Z}_\ell}\!\bigl(H^1_{\text{ét}}(X_{\bar{K}}, \mathbb{Z}_\ell),\, \mathbb{Z}_\ell\bigr).$$

换言之，[第 6 章](./06-weil-cohomology-and-etale-cohomology.md)研究的 $H^1_{\text{ét}}$ 仅仅是 $\Delta_X$ 的**阿贝尔化**；而保留 $\Delta_X$ 完整的**非阿贝尔**结构，就将推开一扇令人叹为观止的新大门！

### 2.4 Belyi 定理（1979）与儿童画（Dessins d'Enfants）

如果取 $K = \mathbb{Q}$ 以及最简单的三穿孔射影直线 $X = \mathbb{P}^1_{\mathbb{Q}} \setminus \{0, 1, \infty\}$，它的复拓扑基本群是两个生成元的自由群 $F_2 = \langle \gamma_0, \gamma_1 \rangle$（分别绕 $0$ 与 $1$ 一周；绕 $\infty$ 的回路为 $(\gamma_0\gamma_1)^{-1}$），因此基本同伦短正合列给出了一个极其神秘的映射：

$$\rho_{\mathbb{P}^1 \setminus \{0,1,\infty\}}\colon G_{\mathbb{Q}} \longrightarrow \operatorname{Out}(\widehat{F}_2).$$

$G_{\mathbb{Q}}$ 是整个数论界最深邃的对象，而 $\widehat{F}_2$ 是由两个自由字母生成的最简单非阿贝尔射影有限群。这个映射究竟记住了多少关于 $G_{\mathbb{Q}}$ 的信息？1979 年，当时年仅 28 岁的苏联数学家 Gennady Belyi 证明了一条让 Grothendieck 惊呼“从未见过如此惊人而简短的奇迹”的定理：

> **Belyi 定理（1979）**：一条复光滑射影代数曲线 $X/\mathbb{C}$ 可以定义在代数数域 $\overline{\mathbb{Q}}$ 上（即存在 $\overline{\mathbb{Q}}$ 上的代数曲线 $X_0$ 使 $X \cong X_0 \times_{\overline{\mathbb{Q}}} \mathbb{C}$），**当且仅当**存在非常值有限态射 $\beta\colon X \to \mathbb{P}^1_{\mathbb{C}}$，其分歧值（branch locus，即临界值集合）完全包含在 $\{0, 1, \infty\}$ 之中！

这种只在 $\{0, 1, \infty\}$ 上方允许分歧的映射 $\beta\colon X \to \mathbb{P}^1$ 称为 **Belyi 映射**。

**Belyi 算法（“$\implies$”方向核心推导，竟只需半页纸！）**：
假设 $X$ 定义在 $\overline{\mathbb{Q}}$ 上，任取一个定义在 $\overline{\mathbb{Q}}$ 上的非常值有理函数 $f\colon X \to \mathbb{P}^1$，它的有限分歧值集合 $S \subset \overline{\mathbb{Q}}$ 是有限集。

**第一步（将全部代数分歧值压缩进 $\mathbb{Q}$）**：令 $P_1(t) \in \mathbb{Q}[t]$ 为 $S$ 中所有元素在 $\mathbb{Q}$ 上的极小多项式之积，以复合 $f_1 = P_1 \circ f$ 取代 $f$。根据链式法则，$f_1$ 的新分歧值集包含在 $\{0, \infty\} \cup P_1(\{\text{临界点 of } P_1\})$ 中。由于 $P_1' \in \mathbb{Q}[t]$ 的次数严格小于 $\deg P_1$，新出现的无理分歧值的代数次数严格下降！有限步迭代后，全部有限分歧值都被压进 $\mathbb{Q}$ 中。

**第二步（把有理分歧值合并进 $\{0, 1, \infty\}$）**：设当前映射的有限分歧值均为有理数，且除了 $0, 1$ 之外至少还多出一个有理分歧值 $r$。先做一次 $\mathrm{PGL}_2(\mathbb{Q})$ 中的 Möbius 变换，把三个分歧值送到 $0, 1, \infty$，且使第四个分歧值 $r = \frac{m}{m+n}$ 落在开区间 $(0, 1)$ 内（$m, n \in \mathbb{Z}_{\gt 0}$ 互素）。现在左复合 **Belyi 多项式**：

$$B_{m,n}(t) \;:=\; \frac{(m+n)^{m+n}}{m^m n^n}\, t^m (1 - t)^n.$$

求导立刻发现：

$$B'_{m,n}(t) \;=\; \frac{(m+n)^{m+n}}{m^m n^n}\, t^{m-1}(1-t)^{n-1}\bigl(m - (m+n)t\bigr).$$

$B_{m,n}$ 的全部有限临界点恰好只有 $0$、$1$ 和 $\frac{m}{m+n} = r$，而对应的临界值分别是 $B_{m,n}(0) = 0$、$B_{m,n}(1) = 0$ 与 $B_{m,n}\!\bigl(\frac{m}{m+n}\bigr) = 1$！于是 $B_{m,n}$ 把四个分歧值 $\{0, 1, r, \infty\}$ 合并成了 $\{0, 1, \infty\}$，同时把其他所有有理分歧值仍映到有理数，使 $\{0, 1, \infty\}$ 之外的分歧值个数严格减少 $1$！重复有限步即得 Belyi 映射 $\beta$。

至于反方向（“$\Leftarrow$”）：给定 Belyi 映射 $\beta\colon X \to \mathbb{P}^1_{\mathbb{C}}$，去掉 $\{0, 1, \infty\}$ 的原像即得 $\mathbb{P}^1_{\mathbb{C}} \setminus \{0, 1, \infty\}$ 的有限叶覆叠。由于 $F_2$ 只有**有限个**给定指标 $d$ 的子群，故所有 $d$ 次 Belyi 映射（在同构意义下）仅有有限个！任意域自同构 $\sigma \in \operatorname{Aut}(\mathbb{C}/\overline{\mathbb{Q}})$ 作用在 $(X, \beta)$ 的方程系数上都会给出另一个同次 Belyi 映射，因此轨道 $\{X^\sigma\}$ 是有限集（从而可数）；由 Weil 下降准则（若复代数簇在 $\operatorname{Aut}(\mathbb{C}/\overline{\mathbb{Q}})$ 下仅有有限个同构类，则其模点必然是代数数），$X$ 必可定义在 $\overline{\mathbb{Q}}$ 上！

**儿童画（Dessins d'Enfants，Grothendieck 1984《纲领草图》）**：
Belyi 映射的几何美感达到了巅峰。把实线段 $[0, 1] \subset \mathbb{P}^1(\mathbb{C})$ 沿 $\beta\colon X(\mathbb{C}) \to \mathbb{P}^1(\mathbb{C})$ 拉回到紧致黎曼面 $X(\mathbb{C})$ 上：

- 把 $\beta^{-1}(0)$ 中的点涂成**黑点**（$\bullet$）；
- 把 $\beta^{-1}(1)$ 中的点涂成**白点**（$\circ$）；
- 开区间 $(0, 1)$ 的原像 $\beta^{-1}((0,1))$ 是 $d = \deg\beta$ 条不相交的开弧，每条边连接一个黑点和一个白点；
- 因为 $X(\mathbb{C})$ 是定向曲面，每个顶点周围的边带有确定的逆时针**循环次序**，且补集 $X(\mathbb{C}) \setminus \beta^{-1}([0,1])$ 是若干开二维圆盘（每个面恰好包含 $\beta^{-1}(\infty)$ 中的一个极点）。

这种嵌入定向曲面中的有限连通二分带状图（bipartite ribbon graph），Grothendieck 满怀诗意地命名为**儿童画（dessin d'enfant）**！反过来，只要画出任意一幅有限连通二分带状图，黑点周围的循环置换 $\sigma_0 \in S_d$ 与白点周围的循环置换 $\sigma_1 \in S_d$ 就唯一确定了自由群 $F_2 = \langle \gamma_0, \gamma_1 \rangle$ 的传递置换表示，从而通过黎曼存在性定理唯一确定了一条定义在 $\overline{\mathbb{Q}}$ 上的代数曲线 $X$ 与 Belyi 映射 $\beta$！

最震撼的推论随之诞生：**由于每个 Belyi 偶 $(X, \beta)$ 都定义在 $\overline{\mathbb{Q}}$ 上，绝对伽罗瓦群 $G_{\mathbb{Q}}$ 通过共轭系数自然作用在全体“儿童画”组成的组合集合上，而且这一作用是忠实的（faithful）！**

证明只需三行：任取非平凡元素 $\sigma \in G_{\mathbb{Q}} \setminus \{1\}$，必存在代数数 $\alpha \in \overline{\mathbb{Q}}$ 使 $\sigma(\alpha) \neq \alpha$。构造一条定义在 $\overline{\mathbb{Q}}$ 上且 $j$-不变量恰好等于 $\alpha$ 的椭圆曲线 $E_\alpha$（见[第 2 章](./02-curves-elliptic-curves-abelian-varieties.md)）。由 Belyi 定理，存在 Belyi 映射 $\beta\colon E_\alpha \to \mathbb{P}^1$。施加 $\sigma$ 后，共轭曲线 $E_\alpha^\sigma$ 的 $j$-不变量为 $\sigma(\alpha) \neq \alpha$，因此 $E_\alpha^\sigma \not\cong E_\alpha$，对应的两幅儿童画必不同构！等价地，外伽罗瓦表示

$$\rho_{\mathbb{P}^1 \setminus \{0,1,\infty\}}\colon G_{\mathbb{Q}} \;\hookrightarrow\; \operatorname{Out}(\widehat{F}_2)$$

是**单射**！整个无比神秘的绝对伽罗瓦群 $G_{\mathbb{Q}}$，竟然完完整整地藏在了“画在曲面上的黑白连线图”的对称性里。

---

## 3. 远阿贝尔几何与 Grothendieck 截面猜想（Section Conjecture）

Belyi 定理揭示了 $\pi_1^{\text{ét}}(\mathbb{P}^1 \setminus \{0,1,\infty\})$ 中蕴含的惊人算术深度。1983 年，在 Gerd Faltings 刚刚宣布攻克 Mordell 猜想（数域上亏格 $g \ge 2$ 曲线仅有有限个有理点，见[数论第 20 章](../../number-theory/docs/20-diophantine-approximation-transcendence.md)）后不久，Grothendieck 给 Faltings 写了一封长达数十页的传奇长信，正式提出了**远阿贝尔几何（anabelian geometry）**纲领。

### 3.1 何谓“远阿贝尔（Anabelian）”？从阿贝尔簇到双曲曲线

字面意义上，“an-abelian”意为“远离阿贝尔的”。为什么要刻意远离阿贝尔对象？看一个鲜明的对比：

**1.** **阿贝尔簇过于“温顺”，忘掉了太多几何信息**：
设 $A/K$ 是 $g$ 维阿贝尔簇（见[第 2 章](./02-curves-elliptic-curves-abelian-varieties.md)），其复流形为复环面 $A(\mathbb{C}) \cong \mathbb{C}^g / \Lambda$，拓扑基本群为自由阿贝尔群 $\mathbb{Z}^{2g}$。因此它的几何平展基本群是纯阿贝尔的**全 Tate 模**：

$$\pi_1^{\text{ét}}(A_{\bar{K}}, 0) \;\cong\; \widehat{T}(A) \;:=\; \prod_{\ell} T_\ell(A) \;\cong\; \widehat{\mathbb{Z}}^{2g}.$$

阿贝尔群没有非平凡的共轭结构（内自同构群平凡），所有不同模参数的 $g$ 维阿贝尔簇在 $\bar{K}$ 上拥有一模一样的几何基本群 $\widehat{\mathbb{Z}}^{2g}$。即便加上 $G_K$-作用，由 Faltings 同源定理也只能（在有理系数下）重构出 $A$ 的同源类，更无法把有理点从庞大的连续上同调群 $H^1(G_K, \widehat{T}(A))$ 中单独筛出来。

**2.** **双曲曲线（hyperbolic curves）是远阿贝尔几何的黄金原型**：
设 $X = \bar{X} \setminus \{P_1, \dots, P_r\}$ 是域 $K$ 上亏格为 $g$、挖去 $r$ 个点的光滑几何连通曲线。称 $X$ 为**双曲曲线**，若其拓扑 Euler 示性数严格为负：

$$\chi(X) \;=\; 2 - 2g - r \;\lt\; 0.$$

典型例子包括：所有亏格 $g \ge 2$ 的光滑射影曲线（$r = 0$）、穿孔椭圆曲线（$g = 1, r \ge 1$），以及三穿孔射影直线 $\mathbb{P}^1 \setminus \{0, 1, \infty\}$（$g = 0, r = 3$）。

回顾[拓扑学第 2 章](../../topology/docs/02-surfaces-genus-fundamental-group.md)，双曲曲线的复拓扑基本群要么是高亏格曲面群 $\langle a_1, b_1, \dots, a_g, b_g \mid \prod_{i=1}^g [a_i, b_i] = 1 \rangle$（$r = 0, g \ge 2$），要么是秩为 $2g + r - 1 \ge 2$ 的非阿贝尔自由群（$r \ge 1$）。其射影有限完备化 $\Delta_X = \pi_1^{\text{ét}}(X_{\bar{K}})$ 极其狂野：**它是无中心的（$Z(\Delta_X) = 1$），且任何开子群的中心也是平凡的**——这正是“远阿贝尔”的硬核代数特征。

### 3.2 远阿贝尔重构定理：基本群决定整个几何

Grothendieck 大胆预言：对于“算术性”基域 $K$（如有限生成在 $\mathbb{Q}$ 上的域、数域或 $p$-进局部域）上的远阿贝尔簇（特别是双曲曲线），**它的算术平展基本群及其到 $G_K$ 的投影，完全无损地记录了整条曲线的代数几何同构类！**

这一梦想从零维的数域本身出发，并在 1990 年代末迎来了高维（一维曲线）的辉煌胜利：

**1.** **Neukirch–Uchida 定理（1969/1976，零维前奏）**：对任意两个代数数域 $K_1, K_2$，域同构与绝对伽罗瓦群的外同构之间是一一对应的：

$$\operatorname{Isom}_{\mathrm{Field}}(K_1, K_2) \;\xrightarrow{\;\sim\;}\; \operatorname{OutIsom}(G_{K_2}, G_{K_1}).$$

换言之，一个数域完全由它的绝对伽罗瓦群唯一决定。

**2.** **Tamagawa 定理（1997）与 Mochizuki 定理（1999，双曲曲线的远阿贝尔同构猜想）**：设 $K$ 是次 $p$-进域（sub-$p$-adic field，包含全部数域与 $p$-进局部域），$X, Y$ 是 $K$ 上的光滑双曲曲线。那么自然映射

$$\operatorname{Isom}_K(X, Y) \;\xrightarrow{\;\sim\;}\; \operatorname{Isom}_{G_K}^{\mathrm{out}}\!\bigl(\pi_1^{\text{ét}}(X_{\bar{K}}),\, \pi_1^{\text{ét}}(Y_{\bar{K}})\bigr)$$

是**双射**！（右端指与 $G_K$-外作用相容的几何基本群同构，模去内自同构，等价于 $G_K$-上的算术基本群同构 $\pi_1^{\text{ét}}(X) \xrightarrow{\sim} \pi_1^{\text{ét}}(Y)$ 模去 $\Delta_Y$-共轭。）

也就是说，**只要告诉我纯群论数据 $1 \to \Delta_X \to \pi_1^{\text{ét}}(X) \to G_K \to 1$，就能彻底重构出曲线 $X/K$ 的多项式方程（在同构意义下）！**

### 3.3 从有理点到群论截面：Grothendieck 截面猜想

如果基本群连曲线 $X$ 本身都能无损还原，那它能不能连曲线上的**所有有理点 $X(K)$** 也一并编码进去？

答案的入口美妙得近乎童话。在概形语言（[第 3 章](./03-schemes-and-functor-of-points.md)）里，曲线 $X/K$ 上的一个 $K$-有理点 $x \in X(K)$ 就是结构态射 $p\colon X \to \operatorname{Spec} K$ 的一个**几何截面**：

$$x\colon \operatorname{Spec} K \longrightarrow X, \qquad p \circ x \;=\; \operatorname{id}_{\operatorname{Spec} K}.$$

对这个等式直接施加平展基本群函子 $\pi_1^{\text{ét}}$！取几何点 $\bar{x}_0\colon \operatorname{Spec}\bar{K} \to \operatorname{Spec} K$ 及其像 $\bar{x} = x \circ \bar{x}_0$，立刻得到一个连续群同态

$$s_x \;:=\; x_*\colon G_K \;=\; \pi_1^{\text{ét}}(\operatorname{Spec} K, \bar{x}_0) \longrightarrow \pi_1^{\text{ét}}(X, \bar{x}), \qquad p_* \circ s_x \;=\; \operatorname{id}_{G_K}.$$

也就是说，**每一个有理点 $x \in X(K)$ 都自动诱导了基本同伦短正合列的一个连续群论分裂（截面）！**

如果我们在 $X$ 上事先固定一个统一的基点 $\bar{b}$，则通过选取一条平展道路（纤维函子同构 $F_{\bar{x}} \xrightarrow{\sim} F_{\bar{b}}$），可以把 $s_x$ 搬运成 $G_K \to \pi_1^{\text{ét}}(X, \bar{b})$ 的截面；更换不同道路只会让该截面在几何基本群 $\Delta_X = \pi_1^{\text{ét}}(X_{\bar{K}}, \bar{b})$ 的共轭作用下变动。记 $\operatorname{Sect}(G_K, \pi_1^{\text{ét}}(X)) / \Delta_X\text{-conj}$ 为基本同伦短正合列全体连续截面在 $\Delta_X$-共轭下的等价类集合，我们便得到了典范的**截面映射（Kummer 映射）**：

$$\kappa\colon X(K) \longrightarrow \operatorname{Sect}\!\bigl(G_K,\, \pi_1^{\text{ét}}(X)\bigr) / \Delta_X\text{-conj}, \qquad x \longmapsto [s_x].$$

由此，Grothendieck 在 1983 年致 Faltings 的信中写下了震动整个算术几何界的预言：

> **Grothendieck 截面猜想（Section Conjecture，1983）**：设 $K$ 是代数数域，$X/K$ 是亏格 $g \ge 2$ 的光滑射影几何连通曲线。那么截面映射
>
> $$\kappa\colon X(K) \longrightarrow \operatorname{Sect}\!\bigl(G_K,\, \pi_1^{\text{ét}}(X)\bigr) / \Delta_X\text{-conj}$$
>
> 是一个**双射**！（即不仅不同有理点给出不同共轭类的截面，而且基本同伦短正合列的**每一个**连续群论截面，都必然来自曲线上一个唯一的 $K$-有理点！）

（注：对带穿孔的仿射双曲曲线 $X = \bar{X} \setminus S$，穿孔点 $S(K)$ 处的切基点也会产生额外的“尖点截面（cuspidal sections）”，因此最纯粹的表述通常针对无穿孔的射影双曲曲线 $g \ge 2$。）

### 3.4 单射性的完整证明：Abel–Jacobi、Kummer 正合列与 Mordell–Weil 定理

截面猜想由两半组成：**单射性**与**满射性**。奇妙的是，单射性已是一个完全成熟的定理，其证明极其优雅，恰好串联起[第 2 章](./02-curves-elliptic-curves-abelian-varieties.md)的 Jacobian 簇与[数论第 10 章](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)的 Mordell–Weil 定理！下面给出零省略的完整推导。

> **定理（截面映射的单射性）**：设 $K$ 是数域，$X/K$ 是亏格 $g \ge 1$ 的光滑射影曲线。则 $\kappa\colon X(K) \to \operatorname{Sect}(G_K, \pi_1^{\text{ét}}(X)) / \Delta_X\text{-conj}$ 是**单射**。

**证明**：设 $x, y \in X(K)$ 满足 $\kappa(x) = \kappa(y)$，即 $s_x$ 与 $s_y$ 在 $\pi_1^{\text{ét}}(X)$ 中经由某个 $\delta \in \Delta_X$ 彼此共轭。我们要证明 $x = y$。

**第一步：通过 Abel–Jacobi 映射嵌入 Jacobian 簇 $J = \operatorname{Jac}(X)$。**
因为已有基点 $x \in X(K)$，构造定义在 $K$ 上的 Abel–Jacobi 态射（[第 2 章](./02-curves-elliptic-curves-abelian-varieties.md)）：

$$\iota_x\colon X \longrightarrow J := \operatorname{Jac}(X), \qquad P \longmapsto [P - x].$$

由于 $X$ 的亏格 $g \ge 1$，$\iota_x$ 是闭浸入，特别地它在 $K$-有理点集 $X(K) \to J(K)$ 上是**单射**（若 $[P - x] = [Q - x]$ 且 $P \neq Q$，则存在 $1$ 次有理函数 $f\colon X \xrightarrow{\sim} \mathbb{P}^1$，与 $g \ge 1$ 矛盾）。记 $P := \iota_x(y) = [y - x] \in J(K)$，我们的目标化为证明 $P = 0$。

**第二步：把截面推前到 $J$ 并等同于 $1$-上同调群 $H^1(G_K, \widehat{T}(J))$。**
对 $\iota_x\colon X \to J$ 施加函子 $\pi_1^{\text{ét}}$，把两个 $\Delta_X$-共轭的截面 $s_x, s_y$ 推前到 $J$ 的基本同伦短正合列：

$$1 \longrightarrow \widehat{T}(J) \longrightarrow \pi_1^{\text{ét}}(J, \bar{0}) \longrightarrow G_K \longrightarrow 1.$$

因为 $\iota_x(x) = 0 \in J(K)$，原点提供的截面 $s_0 = \iota_{x,*}(s_x)$ 把上述短正合列分裂成半直积 $\pi_1^{\text{ét}}(J, \bar{0}) \cong \widehat{T}(J) \rtimes G_K$。

在一个阿贝尔群 $M$ 与 $G_K$ 的半直积 $M \rtimes G_K$ 中，任意连续截面必形如 $s(\sigma) = (c(\sigma), \sigma)$。它是群同态当且仅当

$$(c(\sigma\tau), \sigma\tau) \;=\; (c(\sigma), \sigma)(c(\tau), \tau) \;=\; \bigl(c(\sigma) + \sigma \cdot c(\tau),\, \sigma\tau\bigr),$$

这恰恰是连续 $1$-上闭链条件 $c \in Z^1(G_K, M)$！而用 $(m, 1) \in M$ 对 $s$ 做共轭把 $c(\sigma)$ 变为 $c(\sigma) + m - \sigma \cdot m$，正好相差一个 $1$-上边缘 $B^1(G_K, M)$！因此我们有典范双射：

$$\operatorname{Sect}\!\bigl(G_K,\, \pi_1^{\text{ét}}(J)\bigr) / \widehat{T}(J)\text{-conj} \;\xrightarrow{\;\sim\;}\; H^1\!\bigl(G_K,\, \widehat{T}(J)\bigr).$$

由于 $s_x$ 与 $s_y$ 在 $\Delta_X$ 下共轭，它们的推前 $s_0 = \iota_{x,*}(s_x)$ 与 $s_P = \iota_{x,*}(s_y)$ 也在 $\widehat{T}(J)$ 下共轭，因此对应同一个上同调类：$\kappa_J(P) = \kappa_J(0) = 0 \in H^1(G_K, \widehat{T}(J))$。

**第三步：投射到有限挠子群 $J[n]$ 并应用 Kummer 正合列。**
对任意正整数 $n \ge 1$，特征 $0$ 下倍乘态射 $[n]\colon J \to J$ 是以有限群 $J[n](\bar{K})$ 为伽罗瓦群的有限平展覆叠，对应商投影 $\widehat{T}(J) \twoheadrightarrow J[n](\bar{K})$。在短正合列

$$0 \longrightarrow J[n](\bar{K}) \longrightarrow J(\bar{K}) \xrightarrow{\;\cdot n\;} J(\bar{K}) \longrightarrow 0$$

上取伽罗瓦上同调，得到经典的 **Kummer 嵌入**：

$$0 \longrightarrow J(K) / n J(K) \xrightarrow{\;\delta_n\;} H^1\!\bigl(G_K,\, J[n](\bar{K})\bigr),$$

其中 $\delta_n(P)$ 由 $1$-上闭链 $\sigma \mapsto \sigma(Q) - Q$（$nQ = P$）给出——而这恰好就是 $\kappa_J(P)$ 在自然映射 $H^1(G_K, \widehat{T}(J)) \to H^1(G_K, J[n](\bar{K}))$ 下的像（截面 $s_P$ 作用在 $[n]^{-1}(0)$ 上的单值变换正是平移 $\sigma(Q) - Q$）！

既然 $\kappa_J(P) = 0$，则对**一切**正整数 $n \ge 1$ 皆有 $\delta_n(P) = 0$。由 $\delta_n$ 的单射性，立即推出

$$P \;\in\; \bigcap_{n \ge 1} n J(K).$$

**第四步：Mordell–Weil 定理终结证明。**
根据 **Mordell–Weil 定理**（[数论第 10 章](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)，Weil 推广至一切阿贝尔簇），数域上的阿贝尔簇有理点群 $J(K)$ 是**有限生成阿贝尔群**：

$$J(K) \;\cong\; \mathbb{Z}^r \oplus T \qquad (T \text{ 为有限挠群}).$$

令 $m = \lvert T \rvert$，则 $m J(K) \subset \mathbb{Z}^r$ 无挠；而在自由阿贝尔群 $\mathbb{Z}^r$ 中，唯一能被一切正整数 $n$ 整除的元素只有 $0$！因此

$$\bigcap_{n \ge 1} n J(K) \;=\; \{0\} \quad\Longrightarrow\quad P = 0 \quad\Longrightarrow\quad \iota_x(y) = \iota_x(x) \quad\Longrightarrow\quad y = x.$$

证毕。

### 3.5 为何满射性是丢番图几何的圣杯？

单射性如此顺滑，为什么**满射性**在四十多年后依然是算术几何中最令人敬畏的未解难题之一？

**第一，先看 $g = 0$ 与 $g = 1$ 为何必然失败，反衬 $g \ge 2$ 的不可思议**：
- 当 $g = 0$（$X = \mathbb{P}^1_K$）时，$\Delta_{\mathbb{P}^1} = 1$，故 $\pi_1^{\text{ét}}(\mathbb{P}^1_K) = G_K$ 只有**唯一一个**截面，而 $\mathbb{P}^1(K)$ 无穷大——单射性直接崩溃；
- 当 $g = 1$（正秩椭圆曲线 $E/K$，即 $r = \operatorname{rank} E(K) \ge 1$）时，上面已经证明 $\kappa_E$ 单射，但截面集同构于 $H^1(G_K, \widehat{T}(E))$，它包含完备化 $E(K) \otimes_{\mathbb{Z}} \widehat{\mathbb{Z}} \cong \widehat{\mathbb{Z}}^r \oplus T$——这是一个**不可数**集合，而 $E(K)$ 是**可数**的，满射性彻底崩塌！
- 一旦进入 $g \ge 2$，由 Faltings 定理，$X(K)$ 不仅是可数的，而且是**有限集**！截面猜想断言：当把 $J$ 的阿贝尔基本群 $\widehat{T}(J)$ 换成 $X$ 极度非阿贝尔的 $\Delta_X$ 后，非阿贝尔群的苛刻共轭约束竟然奇迹般地把不可数的阿贝尔截面集合一路削减到了一个**有限集**，并且不偏不倚正好等于 $X(K)$！

**第二，它把丢番图方程的“找点问题”彻底改写为纯群论与局部-全局障碍**：
特别地，若曲线 $X/K$ 满足 $X(K) = \emptyset$，截面猜想预言基本同伦短正合列**不存在任何连续截面**！在[数论第 24 章](../../number-theory/docs/24-diophantine-geometry-brauer-manin-chabauty.md)中我们学过，决定 Hasse 原理是否失效的核心工具是 **Brauer–Manin 障碍**与 **Kim 非阿贝尔 Chabauty 方法**。令人惊叹的是，这两条路线与截面猜想深度交汇：

- **Harari–Stix 定理（2012）**：每一个全局群论截面 $s \in \operatorname{Sect}(G_K, \pi_1^{\text{ét}}(X))$ 在所有局部位置 $v$ 上局部化后，必然自动满足 Brauer–Manin 正交条件（甚至一切有限平展下降障碍），给出阿代尔集合 $X(\mathbb{A}_K)^{\mathrm{Br}}$ 中的点！因此，若截面猜想成立，则对双曲曲线而言，有限平展下降（与 Brauer–Manin）障碍足以完全解释 Hasse 原理的失效。
- **Kim 非阿贝尔 Chabauty 方法**：把完整的射影有限群 $\Delta_X$ 换成其更易计算的 $\mathbb{Q}_p$-幂幺完备化（pro-unipotent quotient），正是 Minhyong Kim 把截面猜想转化为可计算 $p$-进方程（进而重新证明 Siegel 定理并在大量高亏格曲线上算出全部有理点）的核心引擎！
- **现状速览**：实数域上的实截面猜想已经完全解决（$\operatorname{Sect}(G_{\mathbb{R}}, \pi_1^{\text{ét}}(X))/\Delta_X \cong \pi_0(X(\mathbb{R}))$，对应实曲线的连通分支数）；$p$-进函数域上的双有理截面猜想由 Koenigsmann（2005）证明；但在数域 $K$ 上，连“$\operatorname{Sect}(G_K, \pi_1^{\text{ét}}(X))/\Delta_X$ 是否总是有限集”这一比 Faltings 定理更强的群论陈述目前仍处于完全开放状态。

---

## 4. 代数微分方程与 Grothendieck–Katz $p$-曲率猜想

现在我们把镜头从“平展覆叠”切向“代数微分方程”，却会惊奇地发现：在最深处，它们竟在追问**同一个问题**——**什么时候一个特征 $0$ 几何对象其实藏着一个有限平展覆叠？**

### 4.1 经典问题：微分方程何时拥有全体代数解？

考虑数域 $K$（最典型为 $\mathbb{Q}$）上的线性代数常微分方程组：

$$\frac{\mathrm{d}Y}{\mathrm{d}x} \;=\; A(x)\, Y, \qquad A(x) \in M_r(K(x)).$$

设 $X \subset \mathbb{A}^1_K$ 是去掉 $A(x)$ 所有极点后得到的光滑仿射曲线（一般地，$X$ 可以是 $K$ 上任意光滑代数簇）。用[拓扑学第 5 章](../../topology/docs/05-fiber-bundles-connections-gauge.md)的几何语言，这个方程组就是一个秩为 $r$ 的代数向量丛 $\mathcal{E}$ 上配备了一个**平坦代数联络（integrable / flat algebraic connection）** $\nabla\colon \mathcal{E} \to \mathcal{E} \otimes_{\mathcal{O}_X} \Omega^1_{X/K}$，满足 Leibniz 法则

$$\nabla(f s) \;=\; f\,\nabla(s) + s \otimes \mathrm{d}f \qquad (f \in \mathcal{O}_X,\; s \in \mathcal{E})$$

以及平坦性（零曲率）条件 $\nabla^2 = 0$（在一维曲线上因为 $\Omega^2_X = 0$ 而自动成立）。在局部基下，取坐标导子 $\partial = \frac{\mathrm{d}}{\mathrm{d}x}$，协变导数写作

$$\nabla(\partial)(Y) \;=\; \frac{\mathrm{d}Y}{\mathrm{d}x} - A(x)\, Y.$$

于是水平截面（平坦截面）$\nabla(Y) = 0$ 正是微分方程组的解！

转到复数域 $\mathbb{C}$ 上，由 Cauchy 局部存在唯一性定理，局部解空间构成复流形 $X(\mathbb{C})$ 上一个秩为 $r$ 的局部常值层（局部系统），完全由其**复单值表示（monodromy representation）**决定：

$$\rho_{\mathrm{mon}}\colon \pi_1^{\mathrm{top}}(X(\mathbb{C}), x_0) \longrightarrow \operatorname{GL}_r(\mathbb{C}).$$

19 世纪以来（从 Schwarz 对高斯超几何方程 ${}_2F_1$ 的著名分类表到 Klein、Fuchs），数学家一直追问一个核心问题：

> **何时方程 $\frac{\mathrm{d}Y}{\mathrm{d}x} = A(x) Y$ 拥有一组满秩的（$r$ 个线性无关的）代数函数解？**

这里有一个必须分清的微妙之处，千万不要掉进陷阱：

- **命题（代数解 $\iff$ 在有限平展覆叠上平凡化 $\iff$ 正则奇点 $+$ 有限单值群）**：平坦代数联络 $(\mathcal{E}, \nabla)$ 拥有满秩代数解，当且仅当存在一个**代数有限平展覆叠** $f\colon Y \to X$ 使拉回联络平凡：$f^*(\mathcal{E}, \nabla) \cong (\mathcal{O}_Y^{\oplus r}, \mathrm{d})$；等价地，它在无穷远边界处仅有**正则奇点（regular singularities）**且复单值群 $\operatorname{im}(\rho_{\mathrm{mon}})$ 是**有限群**！
- **反例警示（为何光有有限单值群还不够）**：考察 $\mathbb{A}^1_{\mathbb{Q}}$ 上最简单的方程 $y' = y$。它在复平面 $\mathbb{C}$ 上的通解是 $y = c e^x$，处处单值全纯，因此它在 $\mathbb{A}^1(\mathbb{C}) = \mathbb{C}$ 上的复单值群是**平凡群**（显然有限！）——但 $e^x$ 根本不是代数函数！症结在于 $e^x$ 在 $x = \infty$ 处具有**非正则（本质）奇点**，指数级增长使它无法在任何代数有限平展覆叠上代数平凡化。

令人震惊的是，Grothendieck 发现：**只需要把微分方程模素数 $p$ 约化，特征 $p$ 下自然浮现的一个纯代数不变量不仅能检测复单值群是否有限，甚至连 $e^x$ 这种非正则奇点也能一眼识破！**

### 4.2 特征 $p$ 的奇迹：$p$-曲率 $\psi_p(\nabla)$ 及其 $\mathcal{O}_X$-线性性

把系数域换成特征 $p \gt 0$ 的域 $k$（如 $\mathbb{F}_p$）。在特征 $0$ 中，对一个导子（向量场）$D \in \operatorname{Der}_k(\mathcal{O}_X)$ 连求 $p$ 次导得到的 $D^p$ 是 $p$ 阶微分算子，绝不是导子。但在特征 $p$ 里，由高阶 Leibniz 公式：

$$D^p(fg) \;=\; \sum_{k=0}^p \binom{p}{k}\, D^k(f)\, D^{p-k}(g).$$

因为 $p$ 是素数，对一切 $0 \lt k \lt p$ 均有 $p \mid \binom{p}{k}$，所有中间交叉项在特征 $p$ 中全部化为 $0$！于是奇迹发生了：

$$D^p(fg) \;=\; D^p(f)\, g + f\, D^p(g).$$

**在特征 $p$ 下，导子的 $p$ 次迭代 $D^p$ 竟然仍然是一个导子！** 特别地，对于仿射直线上的标准导子 $\partial = \frac{\mathrm{d}}{\mathrm{d}x}$，任意单项式满足

$$\partial^p(x^n) \;=\; n(n-1)\cdots(n-p+1)\, x^{n-p} \;\equiv\; 0 \pmod{p}$$

（因为连续 $p$ 个整数中必有一个是 $p$ 的倍数），因此 **$\partial^p = 0$**！

可是，把导子 $D$ 提升成联络算子 $\nabla(D)\colon \mathcal{E} \to \mathcal{E}$ 后，它的 $p$ 次迭代 $\nabla(D)^p$ 却**未必等于** $\nabla(D^p)$！二者的偏差，就定义为平坦联络 $(\mathcal{E}, \nabla)$ 的 **$p$-曲率（$p$-curvature）**：

$$\boxed{\;\psi_p(\nabla)(D) \;:=\; \nabla(D)^p - \nabla(D^p).\;}$$

（在曲线上取 $\partial = \frac{\mathrm{d}}{\mathrm{d}x}$ 时，因 $\partial^p = 0$，它更直接地简化为 $\psi_p(\nabla)(\partial) = \nabla(\partial)^p$！）

如果 $\psi_p(\nabla)(D)$ 是一个 $p$ 阶微分算子，那它就很难操作。下面这个简短证明展示了特征 $p$ 几何最迷人的魔术——**$\psi_p(\nabla)(D)$ 根本不是微分算子，而是一个纯代数的 $\mathcal{O}_X$-线性矩阵！**

> **定理（$p$-曲率的 $\mathcal{O}_X$-线性性）**：对任意导子 $D \in \operatorname{Der}_k(\mathcal{O}_X)$，算子 $\psi_p(\nabla)(D)$ 是 $\mathcal{O}_X$-线性的，即 $\psi_p(\nabla)(D) \in \operatorname{End}_{\mathcal{O}_X}(\mathcal{E})$。

**证明**：任取函数 $f \in \mathcal{O}_X$ 与截面 $s \in \mathcal{E}$。首先对整数 $m \ge 0$ 归纳验证协变导数的高阶 Leibniz 公式：

$$\nabla(D)^m(fs) \;=\; \sum_{k=0}^m \binom{m}{k}\, D^k(f)\, \nabla(D)^{m-k}(s).$$

（$m = 0$ 显然；$m = 1$ 即联络的 Leibniz 法则；由 $m$ 到 $m+1$ 只需两边作用 $\nabla(D)$ 并用 Pascal 恒等式 $\binom{m}{k-1} + \binom{m}{k} = \binom{m+1}{k}$。）

令 $m = p$ 并在特征 $p$ 中消去所有 $0 \lt k \lt p$ 的二项式系数，得：

$$\nabla(D)^p(fs) \;=\; D^p(f)\, s + f\, \nabla(D)^p(s).$$

另一方面，由于 $D^p$ 本身是导子，直接对 $\nabla(D^p)$ 应用一次 Leibniz 法则，得：

$$\nabla(D^p)(fs) \;=\; D^p(f)\, s + f\, \nabla(D^p)(s).$$

将两式相减，所有涉及导数 $D^p(f)$ 的项精确抵消！

$$\psi_p(\nabla)(D)(fs) \;=\; \bigl(\nabla(D)^p - \nabla(D^p)\bigr)(fs) \;=\; f\,\bigl(\nabla(D)^p - \nabla(D^p)\bigr)(s) \;=\; f\,\psi_p(\nabla)(D)(s).$$

因此 $\psi_p(\nabla)(D)$ 是货真价实的 $\mathcal{O}_X$-线性自同态！证毕。

此外，还可以证明 $\psi_p(\nabla)(D)$ 关于导子 $D$ 满足 **$p$-线性性**：$\psi_p(\nabla)(f D) = f^p\, \psi_p(\nabla)(D)$（这将在下面的 Euler 方程验算中成为一把奇快无比的捷径！）。

### 4.3 Cartier 定理：$\psi_p(\nabla) = 0$ 当且仅当存在满秩模 $p$ 解

为什么特征 $p$ 下 $\psi_p(\nabla) = 0$ 如此重要？在特征 $0$ 中，Frobenius 定理告诉我们：一个联络局部可积（存在满秩解析水平截面）的充要条件是经典曲率 $\nabla^2 = 0$。但在特征 $p$ 中，即使联络已经平坦（$\nabla^2 = 0$），我们依然需要**额外**要求 $\psi_p(\nabla) = 0$，才能获得满秩的水平截面！这就是 Pierre Cartier 的奠基性定理：

> **Cartier 定理（特征 $p$ 平坦联络的下降）**：设 $X$ 是特征 $p \gt 0$ 完美域 $k$ 上的光滑簇，$(\mathcal{E}, \nabla)$ 是 $X$ 上秩为 $r$ 的平坦联络。那么：
>
> $$\psi_p(\nabla) = 0 \quad\Longleftrightarrow\quad \mathcal{E} \text{ 局部由水平截面 } \mathcal{E}^{\nabla} \text{ 在 } \mathcal{O}_X \text{ 上生成}$$
>
> （更精确地说，相对 Frobenius 态射 $F\colon X \to X^{(p)}$ 的拉回诱导了范畴等价：$\mathcal{F} \mapsto (F^*\mathcal{F}, \nabla_{\mathrm{can}})$ 把 $X^{(p)}$ 上的向量丛一一对应到 $X$ 上满足 $\psi_p(\nabla) = 0$ 的平坦联络！在仿射曲线上，这直接等价于方程组 $\nabla Y = 0$ 在特征 $p$ 中拥有**满秩的多项式/有理函数解基**！）

**一维情形的 5 行显式构造证明（Cartier 投影算子）**：
在 $\mathbb{A}^1_k$（或其开子集）上，设 $\psi_p(\nabla)(\partial) = \nabla(\partial)^p = 0$。对任意局部截面 $s \in \mathcal{E}$，定义 **Cartier 投影算子**（在正则点 $x_0 = 0$ 处展开；一般可在任意正则点 $x_0$ 处把 $-x$ 换成 $x_0 - x$）：

$$P(s) \;:=\; \sum_{k=0}^{p-1} \frac{(-x)^k}{k!}\, \nabla(\partial)^k(s).$$

（注意对所有 $0 \le k \le p-1$，阶乘 $k!$ 在特征 $p$ 中均可逆！）对其施加 $\nabla(\partial)$，利用 Leibniz 法则与 $\partial\bigl(\frac{(-x)^k}{k!}\bigr) = -\frac{(-x)^{k-1}}{(k-1)!}$（$k \ge 1$），中间项逐一裂项相消：

$$\nabla(\partial)\bigl(P(s)\bigr) \;=\; -\sum_{k=1}^{p-1} \frac{(-x)^{k-1}}{(k-1)!}\nabla(\partial)^k(s) + \sum_{k=0}^{p-1} \frac{(-x)^k}{k!}\nabla(\partial)^{k+1}(s) \;=\; \frac{(-x)^{p-1}}{(p-1)!}\,\nabla(\partial)^p(s) \;=\; 0!$$

因此 $P(s) \in \mathcal{E}^{\nabla}$ **永远是水平截面**！反过来，计算求和 $\sum_{k=0}^{p-1} \frac{x^k}{k!} P(\nabla(\partial)^k s)$，并注意凡 $j + k \ge p$ 的项因 $\nabla(\partial)^p = 0$ 全部消失，按 $m = j + k$ 重组即得：

$$\sum_{k=0}^{p-1} \frac{x^k}{k!}\, P\bigl(\nabla(\partial)^k s\bigr) \;=\; \sum_{m=0}^{p-1} \frac{\nabla(\partial)^m(s)}{m!} \sum_{k=0}^m \binom{m}{k} x^k (-x)^{m-k} \;=\; \sum_{m=0}^{p-1} \frac{\nabla(\partial)^m(s)}{m!}\, (x - x)^m \;=\; s.$$

每个截面 $s$ 都被显式写成水平截面 $P(\nabla(\partial)^k s) \in \mathcal{E}^{\nabla}$ 的 $\mathcal{O}_X$-线性组合！这就亲手证明了 Cartier 定理的核心。

### 4.4 旗舰手算：指数方程与 Euler 方程 $y' = \frac{\alpha}{x} y$

现在我们把这套机器对准两个最经典的微分方程，亲眼见证 $p$-曲率如何精准预言解的代数性！

**算例 1（指数方程 $\frac{\mathrm{d}y}{\mathrm{d}x} = y$，解为 $y = e^x$）**：
在 $\mathbb{A}^1_{\mathbb{Q}}$ 上，对应秩 $1$ 联络 $\nabla(\partial) = \partial - 1$。模任意素数 $p$ 约化，因为 $\partial$ 与常值算子 $-1$ 可交换，应用特征 $p$ 的二项式定理（并注意对奇素数与 $p = 2$ 皆有 $(-1)^p \equiv -1 \pmod{p}$）：

$$\psi_p(\nabla)(\partial) \;=\; \nabla(\partial)^p \;=\; (\partial - 1)^p \;=\; \partial^p + (-1)^p \;=\; 0 - 1 \;=\; -1 \;\neq\; 0.$$

**对每一个素数 $p$，$p$-曲率都等于 $-1 \neq 0$！** 尽管 $e^x$ 在复平面 $\mathbb{C}$ 上的拓扑单值群是平凡的，$p$-曲率依然毫不留情地一锤定音：它在模任何素数下都不存在非零多项式解，绝不可能是代数函数！

**算例 2（Euler 方程 $\frac{\mathrm{d}y}{\mathrm{d}x} = \frac{\alpha}{x} y$，解为 $y = x^\alpha$）**：
设 $\alpha$ 是数域 $K$ 中的一个数，在 $\mathbb{G}_{m, K} = \operatorname{Spec} K[x, x^{-1}]$ 上考虑秩 $1$ 联络

$$\nabla(\partial) \;=\; \partial - \frac{\alpha}{x}.$$

对几乎所有素理想 $\mathfrak{p} \subset \mathcal{O}_K$（即 $\alpha$ 在 $\mathfrak{p}$ 处整，剩余特征为 $p$），我们把联络约化到特征 $p$。因为 $\psi_p(\nabla)(\partial)$ 是 $\mathcal{O}_X$-线性的（乘以某个函数），只需计算它在基截面 $1 \in \mathcal{O}_{\mathbb{G}_m}$ 上的值 $\nabla(\partial)^p(1)$！

**方法一（直接数学归纳法）**：先在特征 $0$ 中对正整数 $m$ 归纳计算 $\nabla(\partial)^m(1)$：
- $m = 1$：$\nabla(\partial)(1) = -\frac{\alpha}{x}$；
- $m = 2$：$\nabla(\partial)^2(1) = \bigl(\partial - \frac{\alpha}{x}\bigr)\!\bigl(-\frac{\alpha}{x}\bigr) = \frac{\alpha}{x^2} + \frac{\alpha^2}{x^2} = (-1)^2 \frac{\alpha(\alpha+1)}{x^2}$；
- 归纳步：若 $\nabla(\partial)^m(1) = (-1)^m \frac{\alpha(\alpha+1)\cdots(\alpha+m-1)}{x^m}$，则再作用 $\partial - \frac{\alpha}{x}$ 得

$$\nabla(\partial)^{m+1}(1) \;=\; (-1)^m \alpha(\alpha+1)\cdots(\alpha+m-1)\bigl(-m x^{-m-1} - \alpha x^{-m-1}\bigr) \;=\; (-1)^{m+1} \frac{\alpha(\alpha+1)\cdots(\alpha+m)}{x^{m+1}}.$$

令 $m = p$ 并模 $\mathfrak{p}$（特征 $p$）约化。因为 $\{0, 1, \dots, p-1\}$ 与 $\{0, -1, \dots, -(p-1)\}$ 模 $p$ 是同一组剩余系，且在多项式环 $\mathbb{F}_p[T]$ 中有 Fermat 小定理因式分解 $T(T-1)\cdots(T-p+1) = T^p - T$，再结合 $(-1)^p \equiv -1 \pmod{p}$，立得

$$\psi_p(\nabla)(\partial) \;=\; (-1)^p \frac{\alpha(\alpha+1)\cdots(\alpha+p-1)}{x^p} \;\equiv\; -\frac{\alpha(\alpha-1)\cdots(\alpha-p+1)}{x^p} \;=\; -\frac{\alpha^p - \alpha}{x^p} \pmod{\mathfrak{p}}!$$

**方法二（用对数导子 $D = x\partial$ 两行秒杀验算！）**：
考察对数导子 $D = x \frac{\mathrm{d}}{\mathrm{d}x}$。它在单项式上满足 $D(x^n) = n x^n$，故由 Fermat 小定理 $D^p(x^n) = n^p x^n \equiv n x^n = D(x^n) \pmod{p}$，从而 **$D^p = D$**！又因为 $\nabla(D) = D - \alpha$ 中 $D$ 与常数 $\alpha$ 可交换，于是两行算完：

$$\psi_p(\nabla)(D) \;=\; (D - \alpha)^p - (D - \alpha) \;=\; (D^p - \alpha^p) - (D - \alpha) \;=\; -(\alpha^p - \alpha).$$

再由 $p$-曲率关于导子的 $p$-线性性 $\psi_p(\nabla)(x\partial) = x^p \psi_p(\nabla)(\partial)$，两边除以 $x^p$ 精确复现 $\psi_p(\nabla)(\partial) = -\frac{\alpha^p - \alpha}{x^p}$！

**算术高潮（引入 Chebotarev 密度定理）**：
由此立见，对不整除分母的素理想 $\mathfrak{p}$（剩余特征 $p$）：

$$\psi_p(\nabla_{\mathfrak{p}}) = 0 \quad\Longleftrightarrow\quad \alpha^p - \alpha \equiv 0 \pmod{\mathfrak{p}} \quad\Longleftrightarrow\quad \alpha \bmod \mathfrak{p} \in \mathbb{F}_p.$$

何时对**几乎所有**素理想 $\mathfrak{p}$ 都成立 $\alpha \bmod \mathfrak{p} \in \mathbb{F}_p$？设 $L/\mathbb{Q}$ 为 $\mathbb{Q}(\alpha)/\mathbb{Q}$ 的伽罗瓦闭包。对几乎所有有理素数 $p$，条件“对所有 $\mathfrak{p} \mid p$ 皆有 $\alpha \bmod \mathfrak{p} \in \mathbb{F}_p$”等价于 $\alpha$ 的极小多项式模 $p$ 完全分裂成一次因式，即 $p$ 在 $L/\mathbb{Q}$ 中**完全分裂**。由 **Chebotarev 密度定理**（[数论第 18 章](../../number-theory/docs/18-class-field-theory-chebotarev.md)），在 $L/\mathbb{Q}$ 中完全分裂的素数自然密度严格等于 $\frac{1}{[L:\mathbb{Q}]}$！因此：

$$\psi_p(\nabla_{\mathfrak{p}}) = 0 \text{ 对几乎所有 }\mathfrak{p} \;\Longleftrightarrow\; \frac{1}{[L:\mathbb{Q}]} = 1 \;\Longleftrightarrow\; \alpha \in \mathbb{Q} \;\Longleftrightarrow\; y = x^\alpha \text{ 是代数函数！}$$

具体感受一下这一奇迹：
- 若 $\alpha = \frac{1}{2}$（$y = \sqrt{x}$，代数函数），则对所有奇素数 $p$ 均有 $\frac{1}{2} \equiv \frac{p+1}{2} \in \mathbb{F}_p$，于是 $\psi_p = 0$，且方程在模 $p$ 下确有显式多项式解 $y = x^{(p+1)/2}$；
- 若 $\alpha = \sqrt{2}$（$y = x^{\sqrt{2}}$，超越函数），则 $\alpha \bmod \mathfrak{p} \in \mathbb{F}_p \iff \bigl(\frac{2}{p}\bigr) = 1 \iff p \equiv \pm 1 \pmod{8}$，仅有**一半**（密度 $1/2$）的素数使 $\psi_p = 0$，而非“几乎所有素数”！

### 4.5 Grothendieck–Katz $p$-曲率猜想、Katz 定理与 Lie 代数猜想

Euler 方程虽然只有一阶，但 Grothendieck 在 1969 年末敏锐地洞察到：它背后藏着一条适用于**任意高阶、任意高维代数微分方程组**的局部-全局普适法则。

设 $X$ 是数域 $K$ 上的光滑连通代数簇，$(\mathcal{E}, \nabla)$ 是 $X$ 上的代数平坦联络。选取足够大的整数 $N \ge 1$，将 $(X, \mathcal{E}, \nabla)$ 延拓为整环 $\mathcal{O}_K[1/N]$ 上的光滑模型 $(\mathcal{X}, \widetilde{\mathcal{E}}, \widetilde{\nabla})$。对 $\mathcal{O}_K[1/N]$ 的每个极大理想 $\mathfrak{p}$（剩余特征为 $p$），模 $\mathfrak{p}$ 约化得到特征 $p$ 平坦联络 $(\mathcal{E}_{\mathfrak{p}}, \nabla_{\mathfrak{p}})$ 及其 $p$-曲率 $\psi_p(\nabla_{\mathfrak{p}})$。

> **Grothendieck–Katz $p$-曲率猜想（1970）**：设 $(\mathcal{E}, \nabla)$ 是数域 $K$ 上光滑代数簇 $X$ 上的代数平坦联络。那么下列条件等价：
>
> **1.** 对 $\mathcal{O}_K[1/N]$ 的**几乎所有**（除有限多个外）极大理想 $\mathfrak{p}$，都有 $\psi_p(\nabla_{\mathfrak{p}}) = 0$；
>
> **2.** $(\mathcal{E}, \nabla)$ 在 $X$ 的某个**有限平展覆叠** $f\colon Y \to X$ 上拉回后变为平凡联络（等价地：在复数域上具有正则奇点与**有限单值群**，即微分方程组拥有**满秩的代数解基**）。

其中“$(2) \implies (1)$”几乎一眼可见：若存在有限平展覆叠 $f\colon Y \to X$ 使 $f^*(\mathcal{E}, \nabla)$ 平凡，把 $f$ 一并延拓到 $\mathcal{O}_K[1/M]$ 上的有限平展覆叠 $\mathcal{Y} \to \mathcal{X}$；对一切不整除 $M$ 的 $\mathfrak{p}$，由于平凡联络的 $p$-曲率为 $0$ 且平展态射保持切丛，必有 $\psi_p(\nabla_{\mathfrak{p}}) = 0$。

真正深不见底的是反方向“$(1) \implies (2)$”——仅凭一系列模 $p$ 算术数据 $\psi_p = 0$，如何强行拼出一个特征 $0$ 的有限平展覆叠？Nicholas Katz 在 1970 年的一篇奠基论文中率先把猜想公诸于世，并证明了若 $\psi_p(\nabla_{\mathfrak{p}}) = 0$ 对几乎所有 $\mathfrak{p}$ 成立，则 $(\mathcal{E}, \nabla)$ 至少必然具有**正则奇点与有理指数**（从而自动排除了 $e^x$ 这种非正则奇点）。两年后，Katz 攻下了猜想最具几何意义的整片疆域：

> **Katz 定理（1972，Gauss–Manin 联络情形）**：Grothendieck–Katz $p$-曲率猜想对所有来自光滑固有代数簇族 $\pi\colon \mathcal{Y} \to X$ 的 **Gauss–Manin 联络**（即几何上一切 Picard–Fuchs 周期微分方程，囊括了绝大多数经典的超几何微分方程 ${}_2F_1$ 与椭圆积分微分方程！）**完全成立**！

Katz 证明的关键洞察是：在特征 $p$ 下，Gauss–Manin 联络的 $p$-曲率经由 de Rham 上同调的共轭谱序列与**Kodaira–Spencer 映射**紧紧耦合（事实上 Katz 证明了任意 Gauss–Manin 联络在几乎所有素数处的 $p$-曲率都是**幂零**的）；一旦 $\psi_p$ 对几乎所有素数**完全为零**，它在特征 $0$ 中就强制 Hodge 滤过与极化结构锁定单值群落入既离散又紧致的酉群之中，从而必然有限！

至于一般的非几何微分方程（哪怕只是 $\mathbb{P}^1 \setminus \{0, 1, \lambda, \infty\}$ 上的二阶 Lamé / Heun 方程），尽管 Chudnovsky 兄弟（一阶与部分 Lamé 情形）、Bost（2001，用代数叶层理论证明了有限可解单值群的许多情形）、André、Farb–Kisin 等人取得了丰硕进展，**一般的 Grothendieck–Katz $p$-曲率猜想至今仍是代数几何中一颗悬而未决的明珠**。

**压轴升华：微分伽罗瓦群、Tannaka 范畴与 Katz Lie 代数猜想**
最后，让我们把本章与[第 13 章](./13-tannakian-categories-motivic-galois-group.md)的 Tannaka 范畴机器合龙！

在光滑连通簇 $X/K$ 上，全体代数平坦联络构成的范畴 $\mathbf{MIC}(X)$ 配上张量积与在基点 $x_0 \in X(K)$ 处取纤维的函子 $\omega_{x_0}\colon (\mathcal{E}, \nabla) \mapsto \mathcal{E}|_{x_0}$，构成一座标准的**中性 Tannaka 范畴**。由[第 13 章](./13-tannakian-categories-motivic-galois-group.md)的 Tannaka–Krein 重构定理，由单个平坦联络 $(\mathcal{E}, \nabla)$ 生成的张量满子范畴等价于一个线性代数群的表示范畴：

$$\langle \mathcal{E}, \nabla \rangle^{\otimes} \;\xrightarrow{\;\sim\;}\; \operatorname{Rep}_K\!\bigl(G_{\mathrm{diff}}(\nabla)\bigr), \qquad G_{\mathrm{diff}}(\nabla) \;\subset\; \operatorname{GL}(\mathcal{E}|_{x_0}).$$

这个代数群 $G_{\mathrm{diff}}(\nabla)$ 正是经典的**微分伽罗瓦群（differential Galois group，又称 Picard–Vessiot 群）**！在正则奇点情形下，它在复数域上恰恰是复单值群 $\operatorname{im}(\rho_{\mathrm{mon}})$ 的 **Zariski 闭包**。因此：

$$(\mathcal{E}, \nabla)\text{ 具有有限单值群（全代数解）} \;\Longleftrightarrow\; G_{\mathrm{diff}}(\nabla)\text{ 是有限代数群} \;\Longleftrightarrow\; \operatorname{Lie}\bigl(G_{\mathrm{diff}}(\nabla)\bigr) \;=\; 0!$$

站在 Tannaka 视角下，Katz（1982）提出了一个比 Grothendieck–Katz 猜想更加壮阔的预言——**即使单值群无穷大，$p$-曲率也并没有白白浪费，它完整编码了微分伽罗瓦群的整个 Lie 代数！**

> **Katz Lie 代数猜想（1982）**：设 $(\mathcal{E}, \nabla)$ 是数域 $K$ 上光滑簇 $X$ 上的平坦联络。则微分伽罗瓦群的 Lie 代数 $\operatorname{Lie}(G_{\mathrm{diff}}(\nabla)) \subset \mathfrak{gl}(\mathcal{E}|_{x_0})$ 恰好是满足以下条件的**最小代数 Lie 子代数** $\mathfrak{g} \subset \mathfrak{gl}(\mathcal{E}|_{x_0})$：在延拓到 $\mathcal{O}_K[1/N]$ 后，对几乎所有素理想 $\mathfrak{p}$，联络在模 $\mathfrak{p}$ 处的全部 $p$-曲率算子 $\psi_p(\nabla_{\mathfrak{p}})(D)$ 均落入 $\mathfrak{g} \bmod \mathfrak{p}$ 之中。

立即用本章的三个算例校验这座宏伟的猜想：
- **当 $\psi_p(\nabla_{\mathfrak{p}}) = 0$ 对几乎所有 $\mathfrak{p}$ 成立时**：包含全部 $\psi_p$ 的最小 Lie 子代数就是 $\mathfrak{g} = 0$，于是 $\operatorname{Lie}(G_{\mathrm{diff}}(\nabla)) = 0$，即 $G_{\mathrm{diff}}(\nabla)$ 为有限群——**完美还原 Grothendieck–Katz $p$-曲率猜想**！
- **指数方程 $y' = y$**：$\psi_p(\nabla)(\partial) = -1 \in \mathbb{F}_p$ 对一切 $p$ 非零，包含它的最小代数 Lie 子代数只能是整个 $1$ 维代数 $\mathfrak{gl}_1 = \mathbb{Q}$，精确匹配 $G_{\mathrm{diff}}(y' = y) = \mathbb{G}_m$（乘法群，因 $e^x$ 超越且 $e^{x+c} = e^c e^x$）！
- **Euler 方程 $y' = \frac{\alpha}{x} y$**：当 $\alpha = \frac{a}{b} \in \mathbb{Q}$ 时，$\psi_p = 0$ 对几乎所有 $p$ 成立，给出 $\mathfrak{g} = 0$，精确匹配有限循环群 $G_{\mathrm{diff}} = \mu_b$；当 $\alpha \notin \mathbb{Q}$ 时，正密度素数处 $\psi_p \neq 0$，迫使 $\mathfrak{g} = \mathfrak{gl}_1$，精确匹配 $G_{\mathrm{diff}} = \mathbb{G}_m$！

回望全章，平展基本群与 $p$-曲率看似一南一北，实则共享同一颗 Grothendieck 心脏：**两者都是用“有限平展覆叠 / Tannaka 群”作为棱镜，把最深奥的几何与分析问题（曲线有理点、微分方程代数解）折射成纯粹的算术群论与模 $p$ 信息**。

---

## 5. 小结

1. **平展基本群（SGA1）**：通过伽罗瓦范畴公理，把有限平展覆叠范畴 $\mathbf{FEt}(X)$ 的纤维函子自同构群定义为 $\pi_1^{\text{ét}}(X, \bar{x}) := \operatorname{Aut}(F_{\bar{x}})$，一举统一了域的绝对伽罗瓦群 $G_K$（当 $X = \operatorname{Spec} K$）与复拓扑基本群的射影有限完备化 $\widehat{\pi}_1^{\mathrm{top}}(X(\mathbb{C}))$（当 $X/\mathbb{C}$）。
2. **基本同伦短正合列与儿童画**：几何连通簇满足 $1 \to \pi_1^{\text{ét}}(X_{\bar{K}}) \to \pi_1^{\text{ét}}(X) \to G_K \to 1$；Belyi 定理刻画了 $\overline{\mathbb{Q}}$ 上的代数曲线为存在分歧值 $\subset \{0, 1, \infty\}$ 的覆叠，拉回 $[0,1]$ 得儿童画，给出忠实嵌入 $G_{\mathbb{Q}} \hookrightarrow \operatorname{Out}(\widehat{F}_2)$。
3. **远阿贝尔几何与截面猜想**：双曲曲线（$2 - 2g - r \lt 0$）的无中心非阿贝尔基本群足以完全重构曲线本身（Tamagawa–Mochizuki 定理）；Grothendieck 截面猜想进一步断言数域上亏格 $g \ge 2$ 曲线的有理点集双射于 $\operatorname{Sect}(G_K, \pi_1^{\text{ét}}(X))/\Delta_X$，其单射性由 Abel–Jacobi 嵌入、Kummer 正合列与 Mordell–Weil 定理严格证毕，满射性则直通 Brauer–Manin 障碍与非阿贝尔丢番图几何前沿。
4. **$p$-曲率与 Grothendieck–Katz 猜想**：特征 $p$ 下导子的 $p$ 次幂 $D^p$ 仍是导子，$p$-曲率 $\psi_p(\nabla)(D) := \nabla(D)^p - \nabla(D^p)$ 是 $\mathcal{O}_X$-线性矩阵；Cartier 定理指出 $\psi_p(\nabla) = 0$ 等价于存在满秩模 $p$ 水平截面。Grothendieck–Katz 猜想断言“几乎所有素数处 $\psi_p = 0$”等价于平坦联络在有限平展覆叠上平凡化（有限单值群与全体代数解），Katz 对全体 Gauss–Manin 联络证实了它，并借 Tannaka 微分伽罗瓦群 $G_{\mathrm{diff}}(\nabla)$ 将其升华为更宏大的 Katz Lie 代数猜想。

---

## 6. 自检问题

1. **特征 $0$ 与特征 $p$ 下平展基本群的剧烈分叉（$\mathbb{G}_m$ 与 $\mathbb{A}^1$）。**  
   （a）利用黎曼存在性定理与基本群，说明为何 $\pi_1^{\text{ét}}(\mathbb{G}_{m,\mathbb{C}}, 1) \cong \widehat{\mathbb{Z}}$ 并写出其全部有限连通平展覆叠，同时解释为何 $\pi_1^{\text{ét}}(\mathbb{A}^1_{\mathbb{C}}, 0) = 1$；  
   （b）转到特征 $p \gt 0$，考虑 $\mathbb{A}^1_{\mathbb{F}_p} = \operatorname{Spec}\mathbb{F}_p[x]$ 上的 Artin–Schreier 曲线 $Y = \operatorname{Spec}\mathbb{F}_p[x, y]/(y^p - y - x)$ 及其自然投影 $f\colon Y \to \mathbb{A}^1_{\mathbb{F}_p}$。用导数（Jacobian 判据）严格验证 $f$ 是次数为 $p$ 的有限平展伽罗瓦覆叠（写出其伽罗瓦群与显式作用），并证明 $Y$ 即使基变换到 $\overline{\mathbb{F}}_p$ 依然不可约，从而直接证实 $\pi_1^{\text{ét}}(\mathbb{A}^1_{\overline{\mathbb{F}}_p}) \neq 1$！

<details markdown="1"><summary>点击显示答案</summary>

**（a）复数域 $\mathbb{C}$ 上的 $\mathbb{G}_m$ 与 $\mathbb{A}^1$：**
在复拓扑下，$\mathbb{G}_{m,\mathbb{C}}(\mathbb{C}) = \mathbb{C}^\times$ 同伦等价于单位圆周 $S^1$，故 $\pi_1^{\mathrm{top}}(\mathbb{C}^\times, 1) \cong \mathbb{Z}$。由黎曼存在性定理，

$$\pi_1^{\text{ét}}(\mathbb{G}_{m,\mathbb{C}}, 1) \;\cong\; \widehat{\pi}_1^{\mathrm{top}}(\mathbb{C}^\times, 1) \;\cong\; \widehat{\mathbb{Z}} \;=\; \varprojlim_{n \ge 1} \mathbb{Z}/n\mathbb{Z}.$$

$\mathbb{Z}$ 的有限指标子群恰好是 $n\mathbb{Z}$（$n \ge 1$），对应于全体 Kummer 有限平展覆叠 $f_n\colon \mathbb{G}_{m,\mathbb{C}} \to \mathbb{G}_{m,\mathbb{C}}$，$z \mapsto z^n$（代数上即 $\mathbb{C}[t, t^{-1}] \hookrightarrow \mathbb{C}[z, z^{-1}]$，$t \mapsto z^n$，导数 $nz^{n-1}$ 在 $\mathbb{G}_m$ 上处处非零，故处处平展）。

对 $\mathbb{A}^1_{\mathbb{C}}(\mathbb{C}) = \mathbb{C}$，由于复平面可缩且单连通，$\pi_1^{\mathrm{top}}(\mathbb{C}, 0) = 1$，射影有限完备化仍为平凡群，故 $\pi_1^{\text{ét}}(\mathbb{A}^1_{\mathbb{C}}, 0) = 1$——$\mathbb{A}^1_{\mathbb{C}}$ 不存在任何非平凡连通有限平展覆叠。

**（b）特征 $p \gt 0$ 下的 Artin–Schreier 有限平展覆叠：**
记 $A = \overline{\mathbb{F}}_p[x]$ 与 $B = \overline{\mathbb{F}}_p[x, y]/(y^p - y - x)$，令 $P(y) := y^p - y - x \in A[y]$。

**第一步（有限自由性）**：$P(y)$ 是关于 $y$ 的 $p$ 次首一多项式，故 $B$ 作为 $A$-模是秩为 $p$ 的自由模（基为 $1, y, \dots, y^{p-1}$），因此 $f\colon Y_{\overline{\mathbb{F}}_p} \to \mathbb{A}^1_{\overline{\mathbb{F}}_p}$ 是次数为 $p$ 的有限平坦态射。

**第二步（平展性验证）**：对 $P(y)$ 关于 $y$ 求形式偏导数，在特征 $p$ 中 $p y^{p-1} = 0$，因此

$$\frac{\partial P}{\partial y} \;=\; p y^{p-1} - 1 \;=\; -1 \;\in\; B^\times!$$

导数处处为单位元（在任何点处都不为零）！由标准平展判据（有限表示自由代数 $A[y]/(P)$ 在 $\frac{\partial P}{\partial y}$ 可逆处平展），$f\colon Y_{\overline{\mathbb{F}}_p} \to \mathbb{A}^1_{\overline{\mathbb{F}}_p}$ 是**处处无分歧的 $p$ 次有限平展覆叠**！

**第三步（伽罗瓦群与连通性/不可约性）**：对每个 $a \in \mathbb{F}_p$，检验 $(y + a)^p - (y + a) - x = y^p + a^p - y - a - x = y^p - y - x$（因 $a^p = a$），故 $\sigma_a(y) = y + a$ 定义了 $p$ 个不同的 $A$-代数自同构，给出 $\operatorname{Aut}_A(B) \cong \mathbb{Z}/p\mathbb{Z}$。

至于不可约性，其实一眼可见：方程 $y^p - y - x = 0$ 对变量 $x$ 是**一次**的，直接解出 $x = y^p - y$！因此作为环同构有

$$B \;=\; \overline{\mathbb{F}}_p[x, y]/(x - (y^p - y)) \;\cong\; \overline{\mathbb{F}}_p[y],$$

这显然是一个整环（几何上 $Y_{\overline{\mathbb{F}}_p} \cong \mathbb{A}^1_{\overline{\mathbb{F}}_p}$ 不可约且连通，映射 $f$ 就是 $y \mapsto y^p - y$！）。于是 $f$ 是 $\mathbb{A}^1_{\overline{\mathbb{F}}_p}$ 上一个非平凡的连通 $p$ 次平展伽罗瓦覆叠，直接给出满同态 $\pi_1^{\text{ét}}(\mathbb{A}^1_{\overline{\mathbb{F}}_p}) \twoheadrightarrow \mathbb{Z}/p\mathbb{Z}$，证明 $\pi_1^{\text{ét}}(\mathbb{A}^1_{\overline{\mathbb{F}}_p}) \neq 1$！

</details>

2. **Belyi 多项式手算、儿童画与 $G_{\mathbb{Q}} \hookrightarrow \operatorname{Out}(\widehat{F}_2)$ 的忠实性。**  
   （a）取 $m = 2, n = 1$，写出 Belyi 多项式 $\beta(t) = B_{2,1}(t) = \frac{27}{4} t^2(1 - t)\colon \mathbb{P}^1 \to \mathbb{P}^1$。求出 $\beta$ 的全部临界点、分歧指数与临界值，完整描述其儿童画 $\beta^{-1}([0,1])$ 的顶点（黑点与白点各自的个数及度数）、边数与面数，并用 Euler 示性数公式 $V - E + F = 2 - 2g$ 验算亏格 $g = 0$；  
   （b）结合 Belyi 定理，严格说明如何利用椭圆曲线的 $j$-不变量推出 $G_{\mathbb{Q}}$ 在全体儿童画上的作用是忠实的。

<details markdown="1"><summary>点击显示答案</summary>

**（a）$B_{2,1}(t) = \frac{27}{4} t^2(1 - t)$ 的分歧与儿童画手算：**
展开并求导：

$$\beta(t) \;=\; \frac{27}{4}(t^2 - t^3), \qquad \beta'(t) \;=\; \frac{27}{4}\, t(2 - 3t).$$

于是有限临界点只有 $t = 0$（重数 $1$，即分歧指数 $e = 2$）与 $t = \frac{2}{3}$（重数 $1$，分歧指数 $e = 2$），以及无穷远点 $t = \infty$（三次多项式在 $\infty$ 处分歧指数 $e = 3$）。对应的临界值为：
- $\beta(0) = 0$；
- $\beta\!\bigl(\frac{2}{3}\bigr) = \frac{27}{4} \cdot \frac{4}{9} \cdot \frac{1}{3} = 1$；
- $\beta(\infty) = \infty$。

因此分歧值集合恰好是 $\{0, 1, \infty\}$，$\beta$ 是 $3$ 次 Belyi 映射！现在计算三个特殊点的全部原像（构成儿童画）：
- **黑点 $\beta^{-1}(0)$**：解 $t^2(1 - t) = 0$，得 $t = 0$（重数 $2$，故为 $2$ 度黑点）与 $t = 1$（重数 $1$，故为 $1$ 度黑点）。共 $2$ 个黑点。
- **白点 $\beta^{-1}(1)$**：解 $27 t^2(1 - t) - 4 = 0$，即 $27t^3 - 27t^2 + 4 = (3t - 2)^2(3t + 1) = 0$！得 $t = \frac{2}{3}$（重数 $2$，故为 $2$ 度白点）与 $t = -\frac{1}{3}$（重数 $1$，故为 $1$ 度白点）。共 $2$ 个白点。
- **边 $\beta^{-1}((0,1))$**：实轴上随着 $t$ 从 $-\frac{1}{3}$ 增至 $1$，$\beta(t)$ 在 $[-\frac{1}{3}, 0]$ 上从 $1$ 严格递减至 $0$，在 $[0, \frac{2}{3}]$ 上从 $0$ 严格递增至 $1$，在 $[\frac{2}{3}, 1]$ 上从 $1$ 严格递减至 $0$！所以 $\beta^{-1}([0,1])$ 正好是实轴上的线段 $\bigl[-\frac{1}{3}, 1\bigr]$，呈现为一条含 $3$ 条边的黑白交替链：

$$\circ\!\left(-\tfrac{1}{3}\right) \text{---} \bullet(0) \text{---} \circ\!\left(\tfrac{2}{3}\right) \text{---} \bullet(1).$$

- **面 $\beta^{-1}(\infty)$**：仅有一个极点 $t = \infty$（重数 $3$），故补集 $\mathbb{P}^1(\mathbb{C}) \setminus \bigl[-\frac{1}{3}, 1\bigr]$ 是唯一的 $1$ 个二维圆盘（$F = 1$，边界周长为 $2 \times 3 = 6$ 条半边）。

**Euler 示性数验算**：顶点数 $V = 2 + 2 = 4$，边数 $E = \deg\beta = 3$，面数 $F = 1$，代入得

$$V - E + F \;=\; 4 - 3 + 1 \;=\; 2 \;=\; 2 - 2g \quad\Longrightarrow\quad g = 0,$$

精确匹配 $\mathbb{P}^1$ 的亏格！（也可顺手验算 Riemann–Hurwitz 公式：$2g - 2 = 3(-2) + (2-1) + (2-1) + (3-1) = -6 + 4 = -2 \implies g = 0$！）

**（b）$G_{\mathbb{Q}}$ 作用的忠实性证明：**
任取非单位元 $\sigma \in G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$。根据定义，必存在代数数 $\alpha \in \overline{\mathbb{Q}}$ 使得 $\sigma(\alpha) \neq \alpha$。

由椭圆曲线理论（[第 2 章](./02-curves-elliptic-curves-abelian-varieties.md)），对任意 $\alpha \in \overline{\mathbb{Q}}$ 都存在定义在 $\mathbb{Q}(\alpha) \subset \overline{\mathbb{Q}}$ 上的椭圆曲线 $E_\alpha$ 满足 $j(E_\alpha) = \alpha$（例如当 $\alpha \neq 0, 1728$ 时，可显式取 Weierstrass 方程 $y^2 + xy = x^3 - \frac{36}{\alpha - 1728} x - \frac{1}{\alpha - 1728}$）。

根据 Belyi 定理，存在定义在 $\overline{\mathbb{Q}}$ 上的 Belyi 映射 $\beta\colon E_\alpha \to \mathbb{P}^1$，它对应一幅嵌入在环面 $E_\alpha(\mathbb{C})$ 中的儿童画 $D$。现将 $\sigma$ 作用在 $E_\alpha$ 与 $\beta$ 的系数上，得到新 Belyi 偶 $(E_\alpha^\sigma, \beta^\sigma)$ 及其儿童画 $D^\sigma$。

因为 $j$-不变量是方程系数的有理函数，共轭曲线满足 $j(E_\alpha^\sigma) = \sigma(j(E_\alpha)) = \sigma(\alpha) \neq \alpha = j(E_\alpha)$。而在复数域上两条椭圆曲线同构当且仅当它们的 $j$-不变量相等，故 $E_\alpha^\sigma \not\cong_{\mathbb{C}} E_\alpha$。既然儿童画在组合同构意义下唯一决定覆叠曲线的复同构类，必有 $D^\sigma \neq D$！因此没有任何非平凡的 $\sigma \in G_{\mathbb{Q}}$ 平凡地作用在全体儿童画上，作用完全忠实，进而诱导了单射 $G_{\mathbb{Q}} \hookrightarrow \operatorname{Out}(\widehat{F}_2)$。

</details>

3. **截面猜想单射性的上同调关键引理，以及 $g = 0, 1$ 情形的精确诊断。**  
   （a）设 $M$ 是配备了拓扑群 $G_K$ 连续作用的阿贝尔拓扑群，考察半直积 $M \rtimes G_K$ 及其自然投影 $p\colon M \rtimes G_K \to G_K$。严格证明：$p$ 的全体连续截面在 $M$-共轭下的等价类集合，自然双射于连续群上同调群 $H^1_{\mathrm{cont}}(G_K, M)$；  
   （b）分别考察数域 $K = \mathbb{Q}$ 上的亏格 $g = 0$ 曲线 $\mathbb{P}^1_{\mathbb{Q}}$ 与正秩椭圆曲线 $E/\mathbb{Q}$（设 $\operatorname{rank} E(\mathbb{Q}) = r \ge 1$），精确说明截面映射 $\kappa$ 在这两种情形下分别满足或破坏单射性与满射性（对 $E$ 需通过集合基数严格论证满射性失败）。

<details markdown="1"><summary>点击显示答案</summary>

**（a）半直积截面与 $H^1_{\mathrm{cont}}(G_K, M)$ 的典范双射：**
半直积 $M \rtimes G_K$ 的乘法规则为 $(m_1, \sigma_1)(m_2, \sigma_2) = (m_1 + \sigma_1 \cdot m_2,\, \sigma_1 \sigma_2)$，逆元为 $(m, \sigma)^{-1} = (-\sigma^{-1} \cdot m,\, \sigma^{-1})$。

**第一步（截面 $\leftrightarrow$ $1$-上闭链）**：任意满足 $p \circ s = \operatorname{id}_{G_K}$ 的连续映射 $s\colon G_K \to M \rtimes G_K$ 必唯一写作 $s(\sigma) = (c(\sigma), \sigma)$，其中 $c\colon G_K \to M$ 连续。检验 $s$ 是群同态的充要条件：

$$s(\sigma\tau) \;=\; s(\sigma) s(\tau) \;\Longleftrightarrow\; \bigl(c(\sigma\tau), \sigma\tau\bigr) \;=\; \bigl(c(\sigma) + \sigma \cdot c(\tau),\, \sigma\tau\bigr) \;\Longleftrightarrow\; c(\sigma\tau) \;=\; c(\sigma) + \sigma \cdot c(\tau).$$

这正是连续 $1$-上闭链的定义，因此连续截面集合与 $Z^1_{\mathrm{cont}}(G_K, M)$ 一一对应。

**第二步（$M$-共轭 $\leftrightarrow$ 上同调等价）**：任取 $m \in M$，计算 $(m, 1) \in M \rtimes G_K$ 对 $s(\sigma) = (c(\sigma), \sigma)$ 的共轭作用（注意 $(m, 1)^{-1} = (-m, 1)$）：

$$(m, 1)(c(\sigma), \sigma)(-m, 1) \;=\; \bigl(m + c(\sigma),\, \sigma\bigr)(-m, 1) \;=\; \bigl(m + c(\sigma) - \sigma \cdot m,\, \sigma\bigr).$$

因此两个截面 $s_1, s_2$ 在 $M$-共轭下等价，当且仅当对应的 $1$-上闭链之差 $c_2(\sigma) - c_1(\sigma) = m - \sigma \cdot m$ 是某个 $1$-上边缘 $b \in B^1_{\mathrm{cont}}(G_K, M)$！取商即得典范双射

$$\operatorname{Sect}(G_K,\, M \rtimes G_K) / M\text{-conj} \;\xrightarrow{\;\sim\;}\; Z^1_{\mathrm{cont}}(G_K, M) / B^1_{\mathrm{cont}}(G_K, M) \;=\; H^1_{\mathrm{cont}}(G_K, M).$$

**（b）$g = 0$ 与 $g = 1$ 的精确诊断：**
- **亏格 $g = 0$（$\mathbb{P}^1_{\mathbb{Q}}$）**：几何基本群 $\pi_1^{\text{ét}}(\mathbb{P}^1_{\overline{\mathbb{Q}}}) = \widehat{\pi}_1^{\mathrm{top}}(S^2) = 1$，故基本同伦短正合列退化为同构 $\pi_1^{\text{ét}}(\mathbb{P}^1_{\mathbb{Q}}) \xrightarrow{\sim} G_{\mathbb{Q}}$。它有且仅有一个截面（恒等映射），即截面集基数为 $1$；但 $\mathbb{P}^1(\mathbb{Q}) = \mathbb{Q} \cup \{\infty\}$ 是可数无穷集。于是**满射性平凡成立，但单射性彻底失效**。
- **亏格 $g = 1$（正秩椭圆曲线 $E/\mathbb{Q}$，$\operatorname{rank} E(\mathbb{Q}) = r \ge 1$）**：
  - **单射性成立**：第 3.4 节的证明只用到了 $g \ge 1$（此时 $\iota_O = \operatorname{id}_E\colon E \to E$ 本身就是同构），因此 $\kappa_E\colon E(\mathbb{Q}) \hookrightarrow H^1_{\mathrm{cont}}(G_{\mathbb{Q}}, \widehat{T}(E))$ 严格单射！
  - **满射性必然彻底失效**：对每个 $n \ge 1$，Kummer 映射给出单射 $E(\mathbb{Q})/n E(\mathbb{Q}) \hookrightarrow H^1(G_{\mathbb{Q}}, E[n])$. 取逆极限（注意各 $E(\mathbb{Q})[n]$ 有限，从而 $\varprojlim^1$ 消失，且对连续 $1$-上同调有自然相容映射），$\kappa_E$ 的像落在其中，而 Kummer 像的完备化给出了嵌入

$$\widehat{E(\mathbb{Q})} \;:=\; \varprojlim_{n \ge 1} E(\mathbb{Q}) / n E(\mathbb{Q}) \;\cong\; \widehat{\mathbb{Z}}^r \oplus E(\mathbb{Q})_{\mathrm{tors}} \;\hookrightarrow\; H^1_{\mathrm{cont}}(G_{\mathbb{Q}}, \widehat{T}(E)).$$

（更具体地，取 $P \in E(\mathbb{Q})$ 为无穷阶点，对任意 $a = (a_n) \in \widehat{\mathbb{Z}}$，定义 $1$-上闭链 $c_a(\sigma) := (a_n(\sigma(Q_n) - Q_n))_{n \ge 1} \in \widehat{T}(E)$，其中 $nQ_n = P$ 构成相容列；由 Kummer 单射性，不同的 $a \in \widehat{\mathbb{Z}}$ 在 $H^1_{\mathrm{cont}}(G_{\mathbb{Q}}, \widehat{T}(E))$ 中给出两两不同的类！）由于 $r \ge 1$，$\widehat{\mathbb{Z}} = \prod_p \mathbb{Z}_p$ 的基数是连续统 $\mathfrak{c} = 2^{\aleph_0}$（**不可数**），而有限生成群 $E(\mathbb{Q}) \cong \mathbb{Z}^r \oplus T$ 仅仅是**可数**集！可数集绝不可能满射到不可数集上，故对任何正秩椭圆曲线，截面映射 $\kappa_E$ 绝非满射。

</details>

4. **$p$-曲率的 $\mathcal{O}_X$-线性性与 Cartier 投影算子的具体手算。**  
   （a）设 $k$ 是特征 $p \gt 0$ 的域，$(\mathcal{E}, \nabla)$ 是 $k$ 上光滑簇 $X$ 上的平坦联络。不用省略步骤，利用数学归纳法与二项式系数模 $p$ 性质证明：对任意导子 $D \in \operatorname{Der}_k(\mathcal{O}_X)$，$\psi_p(\nabla)(D) := \nabla(D)^p - \nabla(D^p)$ 满足 $\psi_p(\nabla)(D)(fs) = f\,\psi_p(\nabla)(D)(s)$；  
   （b）考察 $\mathbb{G}_m$ 上的 Euler 方程 $y' = \frac{1}{2x} y$（解为 $y = \sqrt{x}$），模素数 $p = 5$ 约化得联络 $\nabla(\partial) = \partial - \frac{3}{x}$（因为 $2 \cdot 3 \equiv 1 \pmod{5}$）。验证 $\psi_5(\nabla) = 0$，并在正则点 $x_0 = 1$ 处用 Cartier 投影算子 $P_1(s) := \sum_{k=0}^{4} \frac{(1 - x)^k}{k!}\, \nabla(\partial)^k(s)$ 亲手算出 $P_1(1)$，然后直接代回原联络验证 $\nabla(\partial)(P_1(1)) = 0 \pmod{5}$，并指出它与多项式解 $y = x^3$ 之间的联系！

<details markdown="1"><summary>点击显示答案</summary>

**（a）$\psi_p(\nabla)(D)$ 的 $\mathcal{O}_X$-线性性完整证明：**
对整数 $m \ge 0$，先归纳证明 $\nabla(D)^m(fs) = \sum_{k=0}^m \binom{m}{k} D^k(f) \nabla(D)^{m-k}(s)$：
- $m = 0$：左边为 $fs$，右边为 $\binom{0}{0} f s = fs$，成立。
- 归纳步：假设对 $m$ 成立，两边作用 $\nabla(D)$ 并对每一项应用联络的 Leibniz 法则 $\nabla(D)(g t) = D(g) t + g \nabla(D)(t)$：

$$\nabla(D)^{m+1}(fs) \;=\; \sum_{k=0}^m \binom{m}{k} D^{k+1}(f) \nabla(D)^{m-k}(s) + \sum_{k=0}^m \binom{m}{k} D^k(f) \nabla(D)^{m+1-k}(s).$$

将第一项指标平移 $j = k+1$ 并与第二项合并，利用 $\binom{m}{j-1} + \binom{m}{j} = \binom{m+1}{j}$ 即得对 $m+1$ 成立。

现取 $m = p$。因为 $p$ 是素数，对一切 $1 \le k \le p - 1$，分子 $p!$ 含因子 $p$ 而分母 $k!(p-k)!$ 不含因子 $p$，故 $\binom{p}{k} \equiv 0 \pmod{p}$，仅余 $k = 0$ 与 $k = p$ 两项：

$$\nabla(D)^p(fs) \;=\; D^p(f)\, s + f\, \nabla(D)^p(s).$$

同理对函数乘积 $fg$ 有 $D^p(fg) = D^p(f)\, g + f\, D^p(g)$，即 $D^p$ 本身是导子，故 $\nabla(D^p)$ 也满足 Leibniz 法则：

$$\nabla(D^p)(fs) \;=\; D^p(f)\, s + f\, \nabla(D^p)(s).$$

两式相减消去 $D^p(f)\, s$，立得 $\psi_p(\nabla)(D)(fs) = f\,\psi_p(\nabla)(D)(s)$，即 $\psi_p(\nabla)(D) \in \operatorname{End}_{\mathcal{O}_X}(\mathcal{E})$。

**（b）$p = 5$ 下 Euler 方程 $y' = \frac{1}{2x} y$ 的 Cartier 投影手算：**
在特征 $5$ 中，$\alpha = \frac{1}{2} \equiv 3 \pmod{5}$，因此 $\alpha^5 - \alpha = 3^5 - 3 \equiv 3 - 3 = 0 \pmod{5}$，故 $\psi_5(\nabla)(\partial) = -\frac{\alpha^5 - \alpha}{x^5} = 0$！

逐项计算 $\nabla(\partial)^k(1)$（在 $\mathbb{F}_5(x)$ 中运算，记 $\nabla(\partial) = \partial - \frac{3}{x}$）：
- $k = 0$：$\nabla(\partial)^0(1) = 1$；
- $k = 1$：$\nabla(\partial)(1) = -\frac{3}{x} \equiv \frac{2}{x}$；
- $k = 2$：$\nabla(\partial)\!\bigl(\frac{2}{x}\bigr) = -\frac{2}{x^2} - \frac{6}{x^2} = -\frac{8}{x^2} \equiv \frac{2}{x^2}$；
- $k = 3$：$\nabla(\partial)\!\bigl(\frac{2}{x^2}\bigr) = -\frac{4}{x^3} - \frac{6}{x^3} = -\frac{10}{x^3} \equiv 0 \pmod{5}$！
- $k = 4$：$\nabla(\partial)^4(1) = 0$。

（可见甚至在 $k = 3$ 处就提前归零了，也直接印证 $\nabla(\partial)^5(1) = 0$！）现在代入在正则点 $x_0 = 1$ 处展开的 Cartier 投影公式（注意 $2! = 2$）：

$$P_1(1) \;=\; 1 + (1 - x) \cdot \frac{2}{x} + \frac{(1 - x)^2}{2} \cdot \frac{2}{x^2} + 0 + 0 \;=\; 1 + \frac{2(1 - x)}{x} + \frac{(1 - x)^2}{x^2}.$$

识别出完全平方公式：

$$P_1(1) \;=\; \left(1 + \frac{1 - x}{x}\right)^2 \;=\; \left(\frac{1}{x}\right)^2 \;=\; \frac{1}{x^2}!$$

**直接代回验算**：

$$\nabla(\partial)\!\left(x^{-2}\right) \;=\; -2 x^{-3} - \frac{3}{x} \cdot x^{-2} \;=\; -5 x^{-3} \;\equiv\; 0 \pmod{5},$$

且在展开中心 $x = 1$ 处有 $P_1(1)|_{x=1} = 1$！

**与多项式解 $y = x^3$ 的关系**：特征 $5$ 中的水平截面空间 $\mathcal{E}^{\nabla}$ 是“常数环” $\mathcal{O}_{\mathbb{G}_m}^5 = \mathbb{F}_5[x^5, x^{-5}]$ 上的一维模。将 $P_1(1) = x^{-2}$ 乘以常系数 $x^5 \in \mathbb{F}_5[x^5]$（其导数为 $5x^4 \equiv 0$！），立刻就得到多项式解 $x^5 \cdot x^{-2} = x^3$！检验：$(x^3)' = 3x^2 = \frac{3}{x} x^3 \equiv \frac{1}{2x} x^3 \pmod{5}$。

</details>

5. **无理指标 $y' = \frac{\sqrt{2}}{x} y$ 的 $p$-曲率密度与 Katz Lie 代数猜想检验。**  
   （a）设 $K = \mathbb{Q}(\sqrt{2})$，考虑 $\mathbb{G}_{m, K}$ 上的方程 $y' = \frac{\sqrt{2}}{x} y$。对 $\mathcal{O}_K = \mathbb{Z}[\sqrt{2}]$ 中一切不整除 $2$ 的素理想 $\mathfrak{p}$（设 $\mathfrak{p} \mid p$，$p$ 为奇素数），计算其 $p$-曲率 $\psi_p(\nabla_{\mathfrak{p}})$，利用二次互反律精确刻画使 $\psi_p(\nabla_{\mathfrak{p}}) = 0$ 的素数 $p$ 集合及其自然密度，解释为何 Grothendieck–Katz 猜想不能弱化为“存在无穷多个素数使 $\psi_p = 0$”；  
   （b）借助[第 13 章](./13-tannakian-categories-motivic-galois-group.md)的 Tannaka 范畴语言，简述 Katz Lie 代数猜想如何统一概括了“有限单值群”与“无穷单值群”两类微分方程，并列出 $y' = y$、$y' = \frac{1}{2x} y$ 与 $y' = \frac{\sqrt{2}}{x} y$ 三者的微分伽罗瓦群 $G_{\mathrm{diff}}(\nabla)$、Lie 代数以及模 $p$ 时的 $p$-曲率行为对照。

<details markdown="1"><summary>点击显示答案</summary>

**（a）$y' = \frac{\sqrt{2}}{x} y$ 的 $p$-曲率与二次互反律：**
由第 4.4 节 Euler 方程的通式，对任意不整除 $2$ 的素理想 $\mathfrak{p} \subset \mathbb{Z}[\sqrt{2}]$（剩余特征为奇素数 $p$），有

$$\psi_p(\nabla_{\mathfrak{p}})(\partial) \;=\; -\frac{(\sqrt{2})^p - \sqrt{2}}{x^p} \pmod{\mathfrak{p}}.$$

利用 $(\sqrt{2})^p = 2^{(p-1)/2} \sqrt{2}$ 以及 Euler 判别法 $2^{(p-1)/2} \equiv \bigl(\frac{2}{p}\bigr) \pmod{p}$（Legendre 符号），可将上式化简为极为优美的封闭形式：

$$\psi_p(\nabla_{\mathfrak{p}})(\partial) \;\equiv\; -\frac{\left(\left(\frac{2}{p}\right) - 1\right) \sqrt{2}}{x^p} \pmod{\mathfrak{p}}.$$

因为 $p \neq 2$，因子 $\sqrt{2}$ 在 $\mathbb{Z}[\sqrt{2}]/\mathfrak{p}$ 中非零，故：

$$\psi_p(\nabla_{\mathfrak{p}}) = 0 \;\Longleftrightarrow\; \left(\frac{2}{p}\right) = 1 \;\Longleftrightarrow\; p \equiv \pm 1 \pmod{8}$$

（运用了二次互反律的第二补充律 $\bigl(\frac{2}{p}\bigr) = (-1)^{(p^2-1)/8}$）。

根据 Dirichlet 算术级数素数定理（Chebotarev 密度定理的阿贝尔特例，见[数论第 18 章](../../number-theory/docs/18-class-field-theory-chebotarev.md)），模 $8$ 剩余类 $\{1, 3, 5, 7\}$ 中素数均匀分布，故满足 $p \equiv \pm 1 \pmod{8}$ 的素数有**无穷多个**，其自然密度为 $\frac{2}{4} = \frac{1}{2}$；而另一半素数（$p \equiv \pm 3 \pmod{8}$，密度也为 $\frac{1}{2}$）处 $p$-曲率等于 $\frac{2\sqrt{2}}{x^p} \neq 0$！

由于解 $y = x^{\sqrt{2}}$ 是超越函数（绕原点一周乘以非单位根 $e^{2\pi i \sqrt{2}}$，单值群 $\cong \mathbb{Z}$ 无穷大），这个显式反例证明了：**仅仅存在无穷多个（甚至正密度 $1/2$ 的）素数使 $\psi_p = 0$，绝不足以推出代数解**——Grothendieck–Katz 猜想必须要求“几乎所有素数（密度 $1$，仅除有限例外）”。

**（b）Katz Lie 代数猜想的 Tannaka 统一视角与三例对照：**
在中性 Tannaka 范畴 $\mathbf{MIC}(X)$ 中，每个平坦联络 $(\mathcal{E}, \nabla)$ 生成的张量满子范畴等价于其微分伽罗瓦群 $G_{\mathrm{diff}}(\nabla) \subset \operatorname{GL}(\mathcal{E}|_{x_0})$ 的表示范畴。当单值群有限时，$G_{\mathrm{diff}}(\nabla)$ 是有限代数群，其 Lie 代数为 $0$；当单值群无穷大时，$G_{\mathrm{diff}}(\nabla)$ 具有正维连通分支，$\operatorname{Lie}(G_{\mathrm{diff}}(\nabla)) \neq 0$。

**Katz Lie 代数猜想**断言：$\operatorname{Lie}(G_{\mathrm{diff}}(\nabla))$ 恰好是所有满足“在几乎所有素理想 $\mathfrak{p}$ 处包含全部 $p$-曲率矩阵 $\psi_p(\nabla_{\mathfrak{p}})(D)$”的最小代数 Lie 子代数 $\mathfrak{g} \subset \mathfrak{gl}(\mathcal{E}|_{x_0})$。当 $\psi_p = 0$ 对几乎所有 $\mathfrak{p}$ 成立时，$\mathfrak{g} = 0$ 迫使 $G_{\mathrm{diff}}(\nabla)$ 有限，直接化回 Grothendieck–Katz 猜想！

三个旗舰方程的完整对照如下：

| 微分方程与解 | $p$-曲率 $\psi_p(\nabla_{\mathfrak{p}})(\partial)$ | $\psi_p = 0$ 的素数密度 | 微分伽罗瓦群 $G_{\mathrm{diff}}(\nabla)$ | $\operatorname{Lie}(G_{\mathrm{diff}}(\nabla))$ 与最小 $\mathfrak{g}$ |
| :--- | :--- | :--- | :--- | :--- |
| $y' = y$（$y = e^x$） | $-1$（恒非零） | $0$ | $\mathbb{G}_m$ | $\mathfrak{gl}_1$（$1$ 维），匹配 $\mathfrak{g} = \mathfrak{gl}_1$ |
| $y' = \frac{1}{2x} y$（$y = \sqrt{x}$） | $0$（对所有 $p \neq 2$） | $1$（几乎全部） | $\mu_2 \cong \mathbb{Z}/2\mathbb{Z}$ | $0$（$0$ 维），匹配 $\mathfrak{g} = 0$ |
| $y' = \frac{\sqrt{2}}{x} y$（$y = x^{\sqrt{2}}$） | $0$（$p \equiv \pm 1 \bmod 8$）；$\frac{2\sqrt{2}}{x^p}$（$p \equiv \pm 3 \bmod 8$） | $1/2$ | $\mathbb{G}_m$ | $\mathfrak{gl}_1$（$1$ 维），匹配 $\mathfrak{g} = \mathfrak{gl}_1$ |

</details>

---

## 7. 参考

- A. Grothendieck, *Revêtements étales et groupe fondamental* (**SGA 1**), Lecture Notes in Mathematics **224**, Springer (1971); updated edition SMF (2003).
- T. Szamuely, *Galois Groups and Fundamental Groups*, Cambridge Studies in Advanced Mathematics **117**, Cambridge University Press (2009) — 第 4、5 章（伽罗瓦范畴、平展基本群与 Belyi 定理 / 儿童画）。
- A. Grothendieck, *Letter to G. Faltings* (27 June 1983) & *Esquisse d'un Programme* (1984), published in *Geometric Galois Actions 1*, LMS Lecture Note Series **242**, Cambridge University Press (1997).
- J. Stix, *Rational Points and Arithmetic of Fundamental Groups: Evidence for the Section Conjecture*, Lecture Notes in Mathematics **2054**, Springer (2013).
- N. M. Katz, *Nilpotent connections and the monodromy theorem: applications of a result of Turrittin*, Publ. Math. IHÉS **39** (1970), 175–232; *Algebraic solutions of differential equations ($p$-curvature and the Kodaira–Spencer mapping)*, Inventiones Mathematicae **18** (1972), 1–118; *A conjecture in the arithmetic theory of differential equations*, Bull. Soc. Math. France **110** (1982), 203–239.
- Y. André, *Sur la conjecture des $p$-courbures de Grothendieck–Katz et un problème de Dwork*, in *Geometric Aspects of Dwork Theory*, Vol. I, de Gruyter (2004), 55–112.
- A. Chambert-Loir, *Théorèmes d'algébricité en géométrie diophantienne (d'après J.-B. Bost, Y. André, D. & G. Chudnovsky)*, Séminaire Bourbaki **886**, Astérisque **282** (2002), 175–209.
