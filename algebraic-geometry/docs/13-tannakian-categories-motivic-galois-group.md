# 代数闭链等价关系、Tannakian 范畴与动机伽罗瓦群

> **路线图位置**：代数几何 · 第五部分（纯动机梦想、标准猜想与现代同伦动机 · *Post-Millennium Problem 3*）· 第 13 章  
> **前置知识**：[第 7 章 Grothendieck 动机（Motives）入门](./07-grothendieck-motives.md)、[第 12 章 Hodge 猜想、Tate 猜想与 Grothendieck 标准猜想](./12-hodge-tate-standard-conjectures.md)、[第 2s 章 复乘椭圆曲线与 Chowla–Selberg 周期](./02s-cm-elliptic-curves-formal-groups.md)、[抽象代数第 6 章 群表示论](../../abstract-algebra/docs/06-group-representations.md)、[抽象代数第 7 章 模、张量积与范畴](../../abstract-algebra/docs/07-modules-tensors-categories.md)。  
> **学习目标**：理清代数闭链的四种适当等价关系（$\sim_{\mathrm{rat}} \Longrightarrow \sim_{\mathrm{alg}} \Longrightarrow \sim_{\mathrm{hom}} \Longrightarrow \sim_{\mathrm{num}}$）与纯动机范畴层级，理解 **Jannsen 半单性定理**背后的深刻悖论；亲手完成第二个经典积木——**椭圆曲线 $E$ 的四个动机碎片分解**并在有限域 $\mathbb{F}_{2^n}$ 上看见振荡负贡献；掌握 **Tannakian 范畴**、**Tannaka–Krein 重构定理**以及需要标准猜想 $C(X)$ 才能修补的 **Koszul 符号陷阱**；最终以**动机伽罗瓦群 $G_{\mathrm{mot}}$** 一举统一 Hodge 猜想、Tate 猜想与 Grothendieck 周期猜想。

---

## 1. 一句话总结

在[第 7 章](./07-grothendieck-motives.md)用代数闭链拼出纯动机之后，一个致命问题浮出水面：究竟该对代数闭链取哪一种等价关系，才能让纯动机范畴既**半单阿贝尔**（Jannsen 定理迫使我们选最粗的数值等价 $\sim_{\mathrm{num}}$），又能把上同调变成忠实的向量空间实现（需要标准猜想 $C(X), D(X)$ 来消除 Koszul 负维数陷阱并对齐同调等价）？一旦这座桥合龙，Tannaka–Krein 重构定理便把整个纯动机世界识别为某个约化代数群——**动机伽罗瓦群 $G_{\mathrm{mot}}$**——的表示范畴，而 Hodge 猜想、Tate 猜想与周期猜想瞬间统合成关于这同一个群的维数与子群断言。

---

## 2. 四种代数闭链等价关系与纯动机范畴的层级

设 $k$ 为域，$X$ 为 $k$ 上光滑射影簇。记 $\mathcal{Z}^r(X)_{\mathbb{Q}}$ 为 $X$ 上余维数为 $r$ 的不可约闭子簇生成的 $\mathbb{Q}$-向量空间（即有理系数**代数闭链**群）。在[第 7 章](./07-grothendieck-motives.md)构造纯动机时，我们用 $X \times Y$ 上的代数闭链充当态射（对应），并用拉回、相交积与推前定义对应的复合。为了让相交积与对应复合在商群上良定义，我们对 $\mathcal{Z}^*(X)_{\mathbb{Q}}$ 施加的等价关系 $\sim$ 必须是**适当等价关系（adequate equivalence relation）**（满足线性性、移动引理保障的良定义相交积，以及对态射拉回/推前的稳定性）。

数学家研究了从最细到最粗的**四种核心适当等价关系**，它们形成一条严格的蕴含链：

$$\sim_{\mathrm{rat}} \;\Longrightarrow\; \sim_{\mathrm{alg}} \;\Longrightarrow\; \sim_{\mathrm{hom}} \;\Longrightarrow\; \sim_{\mathrm{num}}.$$

### 2.1 四种等价关系的定义与严格区分

**1. 有理等价（rational equivalence，记为 $\sim_{\mathrm{rat}}$）**：最细的适当等价关系。一个闭链 $Z \in \mathcal{Z}^r(X)_{\mathbb{Q}}$ 与 $0$ 有理等价，当且仅当它是由某个以 $\mathbb{P}^1$ 为底的代数族所连接的闭链之差——等价地，存在 $X \times \mathbb{P}^1$ 上的闭链 $W$（与纤维横截）使得 $Z = W_0 - W_\infty$（对余维 $1$ 闭链，这正是主除子 $\operatorname{div}(f)$）。商群即经典的 **Chow 群** $\mathrm{CH}^r(X)_{\mathbb{Q}} := \mathcal{Z}^r(X)_{\mathbb{Q}} / {\sim_{\mathrm{rat}}}$。

**2. 代数等价（algebraic equivalence，记为 $\sim_{\mathrm{alg}}$）**：把参数曲线 $\mathbb{P}^1$ 放宽为**任意**连通光滑射影曲线 $C$。若存在 $C$ 上两点 $t_0, t_1$ 与 $X \times C$ 上的闭链 $W$ 使得 $Z = W_{t_0} - W_{t_1}$，则称 $Z \sim_{\mathrm{alg}} 0$。直观上，代数等价允许闭链沿着任意亏格的代数曲线连续滑动，而不局限于有理曲线 $\mathbb{P}^1$。

**3. 同调等价（homological equivalence，记为 $\sim_{\mathrm{hom}}$）**：固定一个 Weil 上同调理论 $H^*$（如 $k \hookrightarrow \mathbb{C}$ 时的 Betti 上同调，或 $\ell$-进平展上同调），闭链类映射 $\mathrm{cl}_X\colon \mathcal{Z}^r(X)_{\mathbb{Q}} \to H^{2r}(X)(r)$ 送出它的上同调类。定义 $Z \sim_{\mathrm{hom}} 0 \iff \mathrm{cl}_X(Z) = 0$（注意：这一定义表面上依赖所选的 Weil 上同调 $H^*$）。

**4. 数值等价（numerical equivalence，记为 $\sim_{\mathrm{num}}$）**：最粗的非平凡适当等价关系。若对**每一个**互补余维数的闭链 $W \in \mathcal{Z}^{d-r}(X)_{\mathbb{Q}}$（$d = \dim X$），交数都为零：

$$Z \sim_{\mathrm{num}} 0 \;\Longleftrightarrow\; \deg(Z \cdot W) = 0 \quad \forall\, W \in \mathcal{Z}^{d-r}(X)_{\mathbb{Q}},$$

则称 $Z$ 数值等价于 $0$。它完全不依赖任何上同调理论，只用纯代数交数定义！

这四个商群是否真的两两不同？下面逐一检验三条箭头的逆向是否成立：

| 比较 | 是否相等？ | 几何反例 / 现状说明 |
| :--- | :--- | :--- |
| $\sim_{\mathrm{rat}}$ 与 $\sim_{\mathrm{alg}}$ | **严格不等**（余维 $\ge 1$ 即可区分） | 在复椭圆曲线 $E$ 上任取两点 $P \neq Q \in E(\mathbb{C})$：以 $C = E$ 自身为参数曲线，取对角线 $W = \Delta_E \subset E \times E$，则 $W_P - W_Q = [P] - [Q]$，故 $[P] \sim_{\mathrm{alg}} [Q]$；然而若 $[P] \sim_{\mathrm{rat}} [Q]$，则存在有理函数 $f\colon E \to \mathbb{P}^1$ 满足 $\operatorname{div}(f) = [P] - [Q]$，即一个次数为 $1$ 的态射 $E \xrightarrow{\sim} \mathbb{P}^1$，与 $g(E) = 1 \neq 0 = g(\mathbb{P}^1)$ 矛盾！事实上 $\mathrm{CH}^1(E)_{\mathrm{alg}} = \operatorname{Pic}^0(E) \cong E(\mathbb{C})$ 是不可数群。 |
| $\sim_{\mathrm{alg}}$ 与 $\sim_{\mathrm{hom}}$ | **严格不等**（余维 $1$ 时由 Lefschetz $(1,1)$ 定理两者相等；余维 $\ge 2$ 时剧烈分裂！） | **Griffiths 定理（1969）**：取[第 11 章](./11-calabi-yau-manifolds-mirror-symmetry.md)研究过的五次 Calabi–Yau 三维流形 $X = \mathbb{CP}^4[5]$（一般五次超曲面），记 $\operatorname{Griff}^2(X) := \mathcal{Z}^2_{\mathrm{hom}}(X) / \mathcal{Z}^2_{\mathrm{alg}}(X)$ 为同调平凡 $1$-闭链模去代数平凡闭链的 **Griffiths 群**。Griffiths 用中间 Jacobian 与法函数证明 $\operatorname{Griff}^2(X) \otimes \mathbb{Q} \neq 0$；后续 Clemens（1983）更证明 $\operatorname{Griff}^2(X) \otimes \mathbb{Q}$ 竟是**无穷维** $\mathbb{Q}$-向量空间！ |
| $\sim_{\mathrm{hom}}$ 与 $\sim_{\mathrm{num}}$ | **猜想相等**（尚无反例，整体未证！） | 这正是[第 12 章](./12-hodge-tate-standard-conjectures.md)核心的 **Grothendieck 标准猜想 $D(X)$**！若 $D(X)$ 成立，则 $\sim_{\mathrm{hom}}$ 自动与所选 Weil 上同调无关，且精确重合于 $\sim_{\mathrm{num}}$。 |

### 2.2 纯动机范畴层级与 Jannsen 半单性定理

把[第 7 章](./07-grothendieck-motives.md)中构造纯动机的对应群 $\operatorname{Corr}^r_\sim(X, Y) := \mathcal{Z}^{\dim X + r}_\sim(X \times Y)_{\mathbb{Q}}$ 按上述等价关系依次取商，便得到一条满忠实（对象相同、态射集逐级取商）的纯动机范畴链：

$$\mathcal{M}_{\mathrm{rat}}(k) \;\longrightarrow\; \mathcal{M}_{\mathrm{alg}}(k) \;\longrightarrow\; \mathcal{M}_{\mathrm{hom}}(k) \;\longrightarrow\; \mathcal{M}_{\mathrm{num}}(k).$$

其中最左端 $\mathcal{M}_{\mathrm{rat}}(k)$ 是 **Chow 动机范畴**（保留了全部有理等价信息，对接[第 8 章](./08-motivic-cohomology-beilinson-conjectures.md)的动机上同调与 Beilinson 猜想，但甚至**不是阿贝尔范畴**）；中间 $\mathcal{M}_{\mathrm{hom}}(k)$ 是 **Grothendieck 同调动机范畴**（Weil 上同调 $H^*$ 天然从它分解出来）；最右端 $\mathcal{M}_{\mathrm{num}}(k)$ 是 **数值动机范畴**。

1992 年，Uwe Jannsen 证明了一道出人意料、彻底改写动机理论格局的定理：

**定理（Jannsen 半单性定理，1992）**：对任意域 $k$ 及任意适当等价关系 $\sim$，纯动机范畴 $\mathcal{M}_\sim(k)$ 是一个**半单阿贝尔范畴（semisimple abelian category）**，当且仅当 $\sim$ 是**数值等价 $\sim_{\mathrm{num}}$**！

为什么唯独 $\sim_{\mathrm{num}}$ 能迫出半单性？核心思路出奇地干净：在 $\mathcal{M}_{\mathrm{num}}(k)$ 里，任何对象 $h(X)$ 的自同态代数 $R = \operatorname{End}_{\mathcal{M}_{\mathrm{num}}}(h(X)) = \mathcal{Z}^d_{\mathrm{num}}(X \times X)_{\mathbb{Q}}$ 都是有限维 $\mathbb{Q}$-代数（由 Weil 上同调给出有限维上界，因为 $\sim_{\mathrm{hom}} \Longrightarrow \sim_{\mathrm{num}}$）；关键在于证明 $R$ 的 Jacobson 根 $J(R)$ 为零。给定任何 $f \in J(R)$，利用 Weil 上同调（取 $\ell \neq \operatorname{char}(k)$ 的 $\ell$-进平展上同调）计算迹，任何幂零元素对所有 $g \in R$ 都有 $\operatorname{Tr}(f \circ g) = 0$。但 $\operatorname{Tr}(f \circ g)$ 恰好就是 $X \times X$ 上的交数 $\deg(f \cdot g^t)$！由**数值等价的定义**，$\deg(f \cdot g^t) = 0$ 对一切 $g$ 成立迫使 $f = 0$ in $\mathcal{Z}^d_{\mathrm{num}}(X \times X)_{\mathbb{Q}}$！于是 $J(R) = 0$，由 Wedderburn–Artin 定理（[抽象代数第 6 章](../../abstract-algebra/docs/06-group-representations.md)）知 $R$ 半单，从而伪阿贝尔包络 $\mathcal{M}_{\mathrm{num}}(k)$ 是**无条件的半单阿贝尔范畴**！

这就制造出一个极富戏剧性的**动机悖论**：

**1.** 一方面，我们**无条件**地拥有一个完美的半单阿贝尔张量范畴 $\mathcal{M}_{\mathrm{num}}(k)$——在这里每个光滑射影簇 $X$ 都能唯一拆成不可约单动机的直和！

**2.** 另一方面，如果没有标准猜想 $D(X)$（即 $\sim_{\mathrm{hom}} = \sim_{\mathrm{num}}$），我们**不知道 Weil 上同调 $H^*$ 能否穿过 $\mathcal{M}_{\mathrm{num}}(k)$ 分解**！也就是说，在 $\mathcal{M}_{\mathrm{num}}(k)$ 上，我们拿不到一个把动机映回向量空间的**纤维函子**；而且即便拿到了纤维函子，如果没有标准猜想 $C(X)$（Künneth 投影算子的代数性），我们还无法修正下节将看到的 **Koszul 负维数陷阱**！

---

## 3. 亲手拆解第二个经典积木：椭圆曲线的四个动机碎片

在[第 7 章](./07-grothendieck-motives.md)我们把射影直线拆成了 $h(\mathbb{P}^1) = \mathbf{1} \oplus \mathbb{L}$。John Baez 博客评论区曾抛出一个流传甚广的好问题：**“除了点和 $\mathbb{P}^1$ 之外，能不能给一个具体的、真正非平凡的动机例子？”** 最佳答案就是**椭圆曲线 $E$**——它在复数域上有四个一维上同调碎片，却呈现出点与 $\mathbb{P}^1$ 永远不可能出现的“负点数振荡”奇迹！

### 3.1 任意光滑射影曲线 $C$ 的三片正交分解

设 $C$ 是域 $k$ 上任意光滑射影连通曲线，并固定一个有理点 $x_0 \in C(k)$（对于椭圆曲线 $E$，自然取群律零元 $x_0 = \mathcal{O}$）。仿照 $\mathbb{P}^1$ 的做法，在 $\operatorname{Corr}^0(C, C) = \mathrm{CH}^1(C \times C)_{\mathbb{Q}}$ 中定义三个对应：

$$p_0 := [\{x_0\} \times C], \qquad p_2 := [C \times \{x_0\}], \qquad p_1 := \Delta_C - p_0 - p_2.$$

与 $\mathbb{P}^1$ 最大的区别在于：当亏格 $g(C) \ge 1$ 时，$\Delta_C \neq p_0 + p_2$，因此**残差 $p_1$ 非零**！现在我们用三重乘积 $C \times C \times C$ 上的对应复合公式 $g \circ f = (p_{13})_*(p_{12}^* f \cdot p_{23}^* g)$，**严格检验** $p_0, p_1, p_2$ 是一组两两正交的幂等元（这一推导对任意 $g \ge 0$ 且在最细的 Chow 群 $\mathrm{CH}^1(C \times C)_{\mathbb{Q}}$ 中完全严格！）：

**1. $p_0^2 = p_0$ 与 $p_2^2 = p_2$**：$p_{12}^* p_0 = [\{x_0\} \times C \times C]$ 与 $p_{23}^* p_0 = [C \times \{x_0\} \times C]$ 横截交于 $[\{x_0\} \times \{x_0\} \times C]$，沿 $p_{13}$ 同构推前得 $[\{x_0\} \times C] = p_0$。同理 $p_{12}^* p_2 \cdot p_{23}^* p_2 = [C \times \{x_0\} \times \{x_0\}]$，沿 $p_{13}$ 推前得 $[C \times \{x_0\}] = p_2$。

**2. $p_2 \circ p_0 = 0$**：$p_{12}^* p_0 = [\{x_0\} \times C \times C]$ 与 $p_{23}^* p_2 = [C \times C \times \{x_0\}]$ 横截交于曲线 $[\{x_0\} \times C \times \{x_0\}]$。投影 $p_{13}$ 把这整条 $1$ 维曲线压塌成 $0$ 维单点 $\{(x_0, x_0)\}$，维数严格下降，故正常推前 $(p_{13})_*$ 为 $0$！

**3. $p_0 \circ p_2 = 0$（注意避坑！）**：在 $\mathbb{P}^1$ 上我们曾把 $x_0$ 移到 $x_1 \neq x_0$，但在 $g \ge 1$ 的曲线上 $[x_0] \not\sim_{\mathrm{rat}} [x_1]$，不能用有理等价移动点！正确做法是利用向中间因子的平坦拉回 $\mathrm{pr}_2\colon C \times C \times C \to C$：注意到 $p_{12}^* p_2 = [C \times \{x_0\} \times C] = \mathrm{pr}_2^*([x_0])$ 且 $p_{23}^* p_0 = \mathrm{pr}_2^*([x_0])$，因拉回是 Chow 环同态，有

$$p_{12}^* p_2 \cdot p_{23}^* p_0 = \mathrm{pr}_2^*([x_0]) \cdot \mathrm{pr}_2^*([x_0]) = \mathrm{pr}_2^*\!\left([x_0]^2\right) = 0,$$

因为 $[x_0]^2 \in \mathrm{CH}^2(C) = 0$（曲线维数为 $1$，不存在余维 $2$ 非零闭链）！因此 $p_0 \circ p_2 = (p_{13})_*(0) = 0$ 在最细的 Chow 动机中照样无条件成立！

**4. $p_1$ 的幂等性与正交性**：因为 $\Delta_C$ 是复合乘法单位元，直接展开即可：

$$p_1 \circ p_0 = (\Delta_C - p_0 - p_2) \circ p_0 = p_0 - p_0^2 - p_2 \circ p_0 = p_0 - p_0 - 0 = 0,$$

$$p_0 \circ p_1 = p_0 \circ (\Delta_C - p_0 - p_2) = p_0 - p_0^2 - p_0 \circ p_2 = p_0 - p_0 - 0 = 0,$$

同理 $p_1 \circ p_2 = p_2 \circ p_1 = 0$；于是

$$p_1 \circ p_1 = (\Delta_C - p_0 - p_2) \circ p_1 = p_1 - p_0 \circ p_1 - p_2 \circ p_1 = p_1!$$

由于 $p_0 + p_1 + p_2 = \Delta_C$，我们立得任意有理点曲线（特别是椭圆曲线 $E$）在 Chow 动机范畴 $\mathcal{M}_{\mathrm{rat}}(k)$ 中的标准三片分解：

$$\boxed{\;h(E) = h^0(E) \oplus h^1(E) \oplus h^2(E) \cong \mathbf{1} \oplus h^1(E) \oplus \mathbb{L}.\;}$$

（顺带留意一个小细节：在 $\mathcal{M}_{\mathrm{rat}}(k)$ 中，$p_0, p_2$ 本身依赖基点 $x_0$ 的选取，换基点会给出同构但不同的投影子；一旦落到 $\mathcal{M}_{\mathrm{alg}}(k)$ 或 $\mathcal{M}_{\mathrm{hom}}(k)$，因 $[x_0] \sim_{\mathrm{alg}} [x_1]$，这三个投影子就完全典范无关基点！）

### 3.2 椭圆曲线在有限域上的点数振荡：亲眼看见“负碎片”

回到[第 4 章](./04-point-counting-hasse-weil-zeta.md)与[第 5 章](./05-weil-conjectures.md)的 Lefschetz 迹公式：对定义在有限域 $\mathbb{F}_q$ 上的椭圆曲线 $E$，几何 Frobenius $\operatorname{Frob}_q$ 作用在 $2$ 维空间 $H^1_{\text{ét}}(E_{\overline{\mathbb{F}}_q}, \mathbb{Q}_\ell)$ 上有两个复共轭特征值 $\alpha, \bar\alpha$（满足 Hasse 界 $\lvert\alpha\rvert = \lvert\bar\alpha\rvert = \sqrt{q}$ 与 $\alpha\bar\alpha = q$）。于是 $E$ 在各次扩域 $\mathbb{F}_{q^n}$ 中的有理点数精准拆成**四项**：

$$\#E(\mathbb{F}_{q^n}) = \underbrace{1}_{h^0(E)=\mathbf{1}} \;+\; \underbrace{(-\alpha^n) + (-\bar\alpha^n)}_{h^1(E)[-1]\text{ 的两块一维碎片}} \;+\; \underbrace{q^n}_{h^2(E)=\mathbb{L}}.$$

让我们拿一条最简单的有限域椭圆曲线亲手把数字算出来！取 $q = 2$，考虑 $\mathbb{F}_2$ 上的光滑椭圆曲线：

$$E/\mathbb{F}_2 \colon \quad y^2 + y = x^3 + x + 1.$$

（检验光滑性：$\frac{\partial}{\partial y}(y^2 + y + x^3 + x + 1) = 1 \neq 0$ 处处非零，故 $E$ 在所有 $\mathbb{F}_{2^n}$ 上都光滑！）

**手算 $\#E(\mathbb{F}_2)$**：在 $\mathbb{F}_2 = \{0, 1\}$ 上，左端 $y^2 + y$ 恒等于 $0$；而右端对 $x = 0$ 得 $1$，对 $x = 1$ 得 $1 + 1 + 1 = 1$，均不等于 $0$！因此 $E(\mathbb{F}_2)$ 没有任何仿射点，只有唯一的无穷远点 $\mathcal{O}$，即 $\#E(\mathbb{F}_2) = 1$！

由 $a_2 = q + 1 - \#E(\mathbb{F}_2) = 2 + 1 - 1 = 2$，Frobenius 在 $H^1(E)$ 上的特征多项式为 $T^2 - 2T + 2 = 0$，两根精确为：

$$\alpha = 1 + i = \sqrt{2}\, e^{i\pi/4}, \qquad \bar\alpha = 1 - i = \sqrt{2}\, e^{-i\pi/4}.$$

于是 $h^1(E)$ 的贡献是 $-\alpha^n - \bar\alpha^n = -2 \cdot 2^{n/2} \cos\!\left(\frac{n\pi}{4}\right)$！列出 $n = 1, 2, 3, 4, 7, 8$ 的全部四块碎片：

| 扩域次数 $n$ | $h^0$ 贡献 $1$ | $h^1$ 碎片 $-\alpha^n$ | $h^1$ 碎片 $-\bar\alpha^n$ | $h^1$ 总贡献 $-\alpha^n - \bar\alpha^n$ | $h^2$ 贡献 $2^n$ | 点数 $\#E(\mathbb{F}_{2^n})$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $1$ | $1$ | $-1 - i$ | $-1 + i$ | **$-2$** | $2$ | $1$ |
| $2$ | $1$ | $-2i$ | $+2i$ | **$0$** | $4$ | $5$ |
| $3$ | $1$ | $2 - 2i$ | $2 + 2i$ | **$+4$** | $8$ | $13$ |
| $4$ | $1$ | $4$ | $4$ | **$+8$** | $16$ | $25$ |
| $7$ | $1$ | $-8 + 8i$ | $-8 - 8i$ | **$-16$** | $128$ | $113$ |
| $8$ | $1$ | $-16$ | $-16$ | **$-32$** | $256$ | $225$ |

盯着第五列看：$-2,\; 0,\; +4,\; +8,\; \dots,\; -16,\; -32$！

### 3.3 Baez 的量子力学类比与复乘分裂

这个表一针见血地打破了初学者对动机的最大误解：**动机不是“比点还小的迷你几何空间”！** 任何真实的几何空间在有限域 $\mathbb{F}_{q^n}$ 上的点数都必须是非负整数 $\ge 0$；不可能存在某个“几何空间”在 $\mathbb{F}_2$ 上有 $-2$ 个点、在 $\mathbb{F}_4$ 上有 $0$ 个点、在 $\mathbb{F}_8$ 上又冒出 $+4$ 个点！甚至拆到复系数时，它的两块一维原子 $-\alpha^n = -(1+i)^n$ 与 $-\bar\alpha^n = -(1-i)^n$ 干脆取复数值，只有加在一起才消掉虚部！

John Baez 给出了一个绝妙的物理类比：**这正像量子力学里的概率幅（或群表示的特征标）**！从经典几何到动机，就像从非负的概率（集合的元素个数）走向可正可负、甚至复值的振幅（线性表示的迹）：

**1.** 单个纯动机 $M$ 的本质不是集合，而是某个隐藏对称群（即将登场的**动机伽罗瓦群**）的**线性表示**；点计数公式中的每一项，不过是 Frobenius 群元在这个表示里的**迹（特征标）**，而特征标在群上天然正负振荡并产生相消干涉！

**2.** 至于 $h^1(E)$ 本身能不能在代数动机层面上继续拆成两块 $1$ 维碎片？答案取决于**复乘（CM）**（见[第 2s 章](./02s-cm-elliptic-curves-formal-groups.md)）：
   - 对 $\mathbb{Q}$ 上一般的**非 CM 椭圆曲线**，$h^1(E)$ 在 $\mathbb{Q}$ 系数动机范畴里是**不可约的 $2$ 维单动机**（甚至换到 $\overline{\mathbb{Q}}$ 上依然不可约，因为 $\operatorname{End}_{\overline{\mathbb{Q}}}(E)_\mathbb{Q} = \mathbb{Q}$ 不含非平凡幂等元！）；
   - 对具有虚二次域 $K = \mathbb{Q}(\sqrt{-D})$ 复乘的 **CM 椭圆曲线**（例如 $y^2 = x^3 - x$，$K = \mathbb{Q}(i)$），把系数扩到 $K$ 后，自同态代数 $K \otimes_\mathbb{Q} K \cong K \times K$ 出现两个正交幂等元 $e_\pm = \frac{1}{2}(1 \pm \frac{\sqrt{-D} \otimes 1}{1 \otimes \sqrt{-D}})$，于是 $h^1(E)_K$ 确实在动机层面上精确分裂成**两个 $1$ 维 Hecke 特征标动机**的直和！

---

## 4. Tannakian 范畴与 Tannaka–Krein 重构定理

上一节的直觉已经呼之欲出：动机表现得活脱脱像是**某个群的线性表示**。那么，怎样反过来**只从“表示范畴本身”把那个隐藏的群抓出来**？这正是 Grothendieck 与 Saavedra Rivano、Deligne 发展的 **Tannakian 范畴理论**的拿手好戏！

### 4.1 逆向思考：如何从 $\operatorname{Rep}_K(G)$ 复原群 $G$？

回忆[抽象代数第 6 章](../../abstract-algebra/docs/06-group-representations.md)与[第 7 章](../../abstract-algebra/docs/07-modules-tensors-categories.md)：给定域 $K$ 上的代数群 $G$，其有限维 $K$-线性表示构成一个范畴 $\operatorname{Rep}_K(G)$。这个范畴有哪些肉眼可见的结构？

**1. 阿贝尔 $K$-线性结构**：态射集是 $K$-向量空间，有直和 $\oplus$、核 $\ker$ 与余核 $\operatorname{coker}$。

**2. 对称幺半张量结构（symmetric monoidal）**：有两个表示的张量积 $V \otimes W$（满足结合律）、单位对象 $\mathbf{1} = K$（平凡表示），以及对称交换同构 $c_{V, W}\colon V \otimes W \xrightarrow{\sim} W \otimes V$（满足 $c_{W,V} \circ c_{V,W} = \mathrm{id}$）。

**3. 刚性对偶结构（rigid / dualizable）**：每个对象 $V$ 都有对偶表示 $V^\vee = \operatorname{Hom}_K(V, K)$，配有求值态射 $\operatorname{ev}_V\colon V^\vee \otimes V \to \mathbf{1}$ 与余求值态射 $\operatorname{coev}_V\colon \mathbf{1} \to V \otimes V^\vee$（满足标准三角恒等式，使 $V \mapsto V^\vee$ 行为与有限维向量空间对偶完全一致）。

**4. 纤维函子（fiber functor）**：把群作用“忘掉”的遗忘函子

$$\omega\colon \operatorname{Rep}_K(G) \longrightarrow \mathrm{Vect}_K, \qquad (V, \rho) \longmapsto V.$$

它是一个正合、忠实、$K$-线性的对称张量函子（即保持 $\otimes$、$\mathbf{1}$ 与交换同构 $c$）。

现在玩一个“盲盒还原游戏”：假装有人把群 $G$ 藏起来，只把范畴 $\operatorname{Rep}_K(G)$ 和遗忘函子 $\omega$ 递给你。你能复原 $G$ 吗？

观察每一个群元 $g \in G$：它对**所有**表示 $V \in \operatorname{Rep}_K(G)$ 同时给出一个线性自同构 $\rho_V(g) \in \mathrm{GL}(\omega(V))$，并且这族线性变换：
- 与所有表示间的同态 $f\colon V \to W$ 交换（即 $\rho_W(g) \circ f = f \circ \rho_V(g)$ —— **函子自然变换**！）；
- 与张量积相容：$\rho_{V \otimes W}(g) = \rho_V(g) \otimes \rho_W(g)$，且 $\rho_{\mathbf{1}}(g) = \mathrm{id}_K$（**张量自然自同构**！）。

反过来，如果一族线性自同构 $\{\lambda_V \in \mathrm{GL}(\omega(V))\}_V$ 同时满足这两条，它一定恰好来自某个唯一的群元 $g \in G$！这就是经典 Tannaka–Krein 对偶在代数群世界里的终极升级版。

### 4.2 中性 Tannakian 范畴与重构定理

把上面的四条结构抽成公理：

**定义（中性 Tannakian 范畴）**：设 $K$ 为域。一个 $K$ 上的**中性 Tannakian 范畴（neutral Tannakian category）**是一个刚性阿贝尔 $K$-线性对称张量范畴 $(\mathcal{T}, \otimes, \mathbf{1}, c)$，满足 $\operatorname{End}_{\mathcal{T}}(\mathbf{1}) = K$，且**存在**一个正合、忠实、$K$-线性的对称张量函子（称为**纤维函子**）：

$$\omega\colon \mathcal{T} \longrightarrow \mathrm{Vect}_K.$$

对任意 $K$-代数 $R$，定义 $\underline{\operatorname{Aut}}^\otimes(\omega)(R)$ 为函子 $\omega_R := \omega(-) \otimes_K R\colon \mathcal{T} \to \mathrm{Mod}_R$ 的所有张量自然自同构组成的群。

**定理（Tannaka–Krein / Saavedra Rivano–Deligne 重构定理）**：设 $(\mathcal{T}, \omega)$ 是域 $K$ 上的中性 Tannakian 范畴，则：

**1. 群概形重构**：函子 $R \mapsto \underline{\operatorname{Aut}}^\otimes(\omega)(R)$ 由 $K$ 上的一个仿射群概形（即仿射代数群的逆极限，称为**拟代数群 / pro-algebraic group**）$G := \underline{\operatorname{Aut}}^\otimes(\omega)$ 表示，且 $\omega$ 诱导一个对称张量范畴等价：

$$\boxed{\;\mathcal{T} \;\xrightarrow{\;\sim\;}\; \operatorname{Rep}_K(G).\;}$$

（特别地，若 $\mathcal{T}$ 由单个对象 $M$ 经 $\otimes, \oplus, (-)^\vee$ 和子商生成——记作 $\langle M \rangle^\otimes$——则 $G(M) := \underline{\operatorname{Aut}}^\otimes(\omega\rvert_{\langle M \rangle^\otimes})$ 就是 $\mathrm{GL}(\omega(M))$ 中的一个**闭代数子群**！）

**2. 半单性判据（特征 $0$）**：当 $\operatorname{char}(K) = 0$ 时，**$\mathcal{T}$ 是半单范畴 $\iff G$ 是拟约化群（pro-reductive）**（即其每个有限维代数群商都是约化群，等价于没有非平凡连通幂幺正规子群）！

**3. 不同纤维函子之间的扭子（torsor）**：若 $\omega_1, \omega_2\colon \mathcal{T} \to \mathrm{Vect}_K$ 是同一 Tannakian 范畴的两个纤维函子（例如 Betti 与 de Rham 实现！），则张量自然同构函子 $P := \underline{\operatorname{Isom}}^\otimes(\omega_1, \omega_2)$ 是右 $G_1$-**主齐性空间（torsor）**（其中 $G_1 = \underline{\operatorname{Aut}}^\otimes(\omega_1)$），它在任意把 $\omega_1, \omega_2$ 变同构的扩域 $L/K$ 上有 $L$-点，且满足 $\dim P = \dim G_1$！

### 4.3 Koszul 符号陷阱：为何标准猜想 $C(X)$ 是通往 Tannakian 的必经之门？

既然我们手里有刚性张量范畴 $\mathcal{M}_{\mathrm{num}}(k)$，又有 Weil 上同调 $H^*\colon \mathcal{M}_{\mathrm{hom}}(k) \to \mathrm{Vect}_K$，是不是直接套用重构定理就大功告成了？**千万别急——这里藏着整座动机理论最迷人也最凶险的陷阱！**

在任意刚性对称张量范畴 $(\mathcal{T}, \otimes, \mathbf{1}, c)$ 中，对任何对象 $X$ 和自同态 $f\colon X \to X$，都可以纯范畴地定义**范畴迹（categorical trace）**与**范畴维数（categorical dimension）**：

$$\operatorname{Tr}_{\mathcal{T}}(f) := \operatorname{ev}_X \circ c_{X, X^\vee} \circ (f \otimes \mathrm{id}_{X^\vee}) \circ \operatorname{coev}_X \in \operatorname{End}_{\mathcal{T}}(\mathbf{1}) = K,$$

$$\dim_{\mathcal{T}}(X) := \operatorname{Tr}_{\mathcal{T}}(\mathrm{id}_X) = \operatorname{ev}_X \circ c_{X, X^\vee} \circ \operatorname{coev}_X \in K.$$

在普通向量空间范畴 $\mathrm{Vect}_K$（配**朴素无符号交换** $c^{\mathrm{naive}}(v \otimes w) = w \otimes v$）中，每个向量空间 $V$ 的范畴维数就是通常维数 $\dim_K(V) \in \mathbb{Z}_{\ge 0}$——**永远是非负整数**！而任何对称张量函子（特别是纤维函子 $\omega\colon \mathcal{T} \to \mathrm{Vect}_K$）都必须**严格保持范畴维数**：

$$\dim_{\mathcal{T}}(X) = \dim_{\mathrm{Vect}_K}(\omega(X)) \ge 0!$$

现在，让我们在**未经修改的纯动机范畴** $\mathcal{M}_{\mathrm{num}}(k)$（配备几何交换同构 $\tau_{X,Y}\colon X \times Y \xrightarrow{\sim} Y \times X$，即 $(x, y) \mapsto (y, x)$）中，直接算一算 $h(X)$ 和椭圆曲线碎片 $h^1(E)$ 的范畴维数！

对于光滑射影 $d$ 维簇 $X$，它的对偶是 $h(X)^\vee = h(X)(d)$，$\operatorname{coev}$ 与 $\operatorname{ev}$ 都由对角线 $[\Delta_X]$ 给出，几何交换 $\tau_{X, X}$ 保持对角线不变。因此范畴维数 $\dim_{\mathcal{M}^{\mathrm{raw}}}(h(X))$ 就是对角线在 $X \times X$ 上的自交数——由 Lefschetz 不动点公式，这恰好等于**欧拉示性数**：

$$\dim_{\mathcal{M}^{\mathrm{raw}}}(h(X)) = \Delta_X \cdot \Delta_X = \sum_{i=0}^{2d} (-1)^i\, b_i(X) = \chi(X)!$$

更直接地，对椭圆曲线 $E$ 的权重 $1$ 碎片 $h^1(E) = (E, p_1, 0)$（回忆 $p_1 = \Delta_E - p_0 - p_2$），它的范畴维数等于投影子 $p_1$ 的范畴迹，即 $p_1$ 与对角线的交数：

$$\dim_{\mathcal{M}^{\mathrm{raw}}}\!\left(h^1(E)\right) = \operatorname{Tr}(p_1) = (\Delta_E - p_0 - p_2) \cdot \Delta_E = \chi(E) - 1 - 1 = 0 - 1 - 1 = -2 \lt 0!$$

**警报拉响：$-2 \lt 0$！** 没有任何向量空间的维数可以是 $-2$！这就严格证明了：**带着朴素几何交换 $\tau$ 的 $\mathcal{M}_{\mathrm{num}}(k)$ 绝对不可能存在通向 $\mathrm{Vect}_K$ 的纤维函子！**

罪魁祸首是谁？正是**上同调杯积的 Koszul 分次交换律**！当我们把几何交换 $\tau_{X,Y}\colon (x, y) \mapsto (y, x)$ 送到分次上同调 $H^*(X) \otimes H^*(Y)$ 上时，对于 $\alpha \in H^i(X)$ 与 $\beta \in H^j(Y)$，Künneth 同构下它诱导的**不是**朴素交换 $\alpha \otimes \beta \mapsto \beta \otimes \alpha$，而是带符号的 **Koszul 超交换（super-swap）**：

$$\tau^*(\alpha \otimes \beta) = (-1)^{ij}\, \beta \otimes \alpha!$$

在带 Koszul 符号的分次向量空间（超向量空间）里，范畴维数算出来的不是 $\sum b_i$，而是**超维数（superdimension）** $\sum (-1)^i b_i$——奇数次上同调全部带负号！

**修补方案（标准猜想 $C(X)$ 闪亮登场！）**：为了抵消杯积自带的 $(-1)^{ij}$，我们必须在纯动机范畴内部**手动扭转交换同构**！具体地，如果 **Grothendieck 标准猜想 $C(X)$**（[第 12 章](./12-hodge-tate-standard-conjectures.md)）成立——也就是说，对任意光滑射影簇 $X$，Künneth 投影算子 $\pi_i \in \operatorname{End}(H^*(X))$ 都由代数闭链实现——那么每个对象 $h(X)$ 都在动机范畴里典范分解成偶数次与奇数次两块 $h(X) = h^+(X) \oplus h^-(X)$（分别对应 $\pi^+ = \sum_{i\text{ 偶}} \pi_i$ 与 $\pi^- = \sum_{i\text{ 奇}} \pi_i$）。于是我们可以把交换同构 $\tau_{M,N}$ 改写为**修正交换同构**：

$$c^{\mathrm{mod}}_{M, N} := \sum_{i, j} (-1)^{ij}\, \left(\pi_j^N \otimes \pi_i^M\right) \circ \tau_{M, N}$$

（等价地，在 $h^-(M) \otimes h^-(N)$ 块上乘以 $-1$，其余三块不变！）。

一经修正，奇迹发生：
- 送到上同调 $H^*(M) \otimes H^*(N)$ 上，新增的 $(-1)^{ij}$ 与杯积自带的 Koszul 符号 $(-1)^{ij}$ **负负得正**，彻底消成 $+1$，精准化作 $\mathrm{Vect}_K$ 的普通交换 $v \otimes w \mapsto w \otimes v$！
- $h^1(E)$ 的范畴维数瞬间从 $-2$ 翻转成 **$+2 = b_1(E) \gt 0$**，一般 $h(X)$ 的范畴维数从欧拉示性数 $\chi(X) = \sum (-1)^i b_i$ 变成总 Betti 数 $\sum b_i \ge 0$！
- 此时再配合标准猜想 $D(X)$（确保 $H^*$ 穿过 $\mathcal{M}_{\mathrm{num}}(k)$ 分解），由 Jannsen 半单性定理 + Tannaka–Krein 重构定理，$(\mathcal{M}_{\mathrm{num}}(k), c^{\mathrm{mod}}, H^*)$ 终于成为一个**完美的半单中性 Tannakian 范畴**！

---

## 5. 动机伽罗瓦群 $G_{\mathrm{mot}}$：Hodge、Tate 与周期猜想的大一统

现在假定 Grothendieck 标准猜想成立（更准确地说，只要 $C(X)$ 与 $D(X)$ 成立，回忆[第 12 章](./12-hodge-tate-standard-conjectures.md)中 Lefschetz 标准猜想 $B(X)$ 加上 Hodge 标准猜想便推出 $C(X)$ 与 $D(X)$）。对任意可嵌入 $\mathbb{C}$ 的特征 $0$ 域 $k$（例如 $k = \mathbb{Q}$），Betti 上同调给出一个 $\mathbb{Q}$-值纤维函子：

$$\omega_B\colon \mathcal{M}_{\mathrm{num}}(k) \longrightarrow \mathrm{Vect}_{\mathbb{Q}}, \qquad M \longmapsto H^*_B(M(\mathbb{C}), \mathbb{Q}).$$

由 Tannaka–Krein 重构定理，我们正式迎来整座代数几何的圣杯——**动机伽罗瓦群（motivic Galois group）**：

$$\boxed{\;G_{\mathrm{mot}}(k) := \underline{\operatorname{Aut}}^\otimes(\omega_B), \qquad \mathcal{M}_{\mathrm{num}}(k) \;\simeq\; \operatorname{Rep}_{\mathbb{Q}}\!\left(G_{\mathrm{mot}}(k)\right).\;}$$

因为 $\mathcal{M}_{\mathrm{num}}(k)$ 是特征 $0$ 上的半单范畴，所以 $G_{\mathrm{mot}}(k)$ 是一个 $\mathbb{Q}$ 上的**拟约化仿射代数群**！而对任意具体的纯动机 $M$（比如 $h^i(X)$），它生成的 Tannakian 子范畴 $\langle M \rangle^\otimes$ 对应的商群 $G_{\mathrm{mot}}(M) \subseteq \mathrm{GL}(\omega_B(M))$ 是一个有限维**约化代数群**。

### 5.1 两个人人都能亲手算出的核心商群：Artin 动机与纯 Tate 动机

不要被“拟约化群”吓倒！$G_{\mathrm{mot}}(k)$ 最著名的两个商群其实是你早已烂熟于心的老朋友：

**1. Artin 动机（$0$ 维簇生成的子范畴 $\mathcal{M}_{\mathrm{Artin}}(k)$）$\implies$ 绝对伽罗瓦群 $G_k$！**

考虑仅由 $0$ 维光滑射影簇 $X = \operatorname{Spec} L$（其中 $L/k$ 为有限可分扩域）经直和、张量积与直和项生成的子范畴。固定嵌入 $k \hookrightarrow \bar k \hookrightarrow \mathbb{C}$，则 $X(\mathbb{C}) = \operatorname{Hom}_k(L, \bar k)$ 是一个带着绝对伽罗瓦群 $G_k := \operatorname{Gal}(\bar k / k)$ 连续作用的有限集，其 Betti 上同调 $\omega_B(h(\operatorname{Spec} L)) = \mathbb{Q}^{X(\mathbb{C})}$ 就是 $G_k$ 的置换表示！两个 $0$ 维簇之间的对应（$0$-闭链）恰好等价于 $G_k$-等变线性映射，因此：

$$\mathcal{M}_{\mathrm{Artin}}(k) \;\simeq\; \operatorname{Rep}_{\mathbb{Q}}^{\mathrm{cont}}(G_k), \qquad G_{\mathrm{mot}}\!\left(\mathcal{M}_{\mathrm{Artin}}(k)\right) = G_k = \operatorname{Gal}(\bar k / k)!$$

**这正是“动机伽罗瓦群”这个名字的由来！** 经典伽罗瓦理论研究 $0$ 维多项式方程（代数数）的对称群 $G_k$；而高维代数簇的动机理论把 $G_k$ 推广为庞大的连续代数群 $G_{\mathrm{mot}}(k)$！子范畴嵌入 $\mathcal{M}_{\mathrm{Artin}}(k) \hookrightarrow \mathcal{M}_{\mathrm{num}}(k)$ 诱导一个满同态 $G_{\mathrm{mot}}(k) \twoheadrightarrow G_k$，其核恰好是单位连通分支 $G_{\mathrm{mot}}^\circ(k)$（换言之，$\pi_0(G_{\mathrm{mot}}(k)) \cong G_k$！）：

$$1 \;\longrightarrow\; G_{\mathrm{mot}}^\circ(k) \;\longrightarrow\; G_{\mathrm{mot}}(k) \;\longrightarrow\; \operatorname{Gal}(\bar k / k) \;\longrightarrow\; 1.$$

**2. 纯 Tate 动机（由 $\mathbb{Q}(1) = \mathbb{L}^{-1}$ 生成的子范畴 $\mathcal{M}_{\mathrm{Tate}}(k)$）$\implies$ 乘法群 $\mathbb{G}_m$！**

在 $\mathcal{M}_{\mathrm{num}}(k)$ 中，因为 $\operatorname{Hom}(\mathbb{Q}(m), \mathbb{Q}(n)) = 0$（当 $m \neq n$）且 $\operatorname{End}(\mathbb{Q}(n)) = \mathbb{Q}$，由 $\mathbb{Q}(1)$ 及其张量幂 $\mathbb{Q}(n)$（$n \in \mathbb{Z}$）和直和生成的子范畴，无非就是**有限维 $\mathbb{Z}$-分次 $\mathbb{Q}$-向量空间范畴** $\mathrm{GrVect}_{\mathbb{Q}}$（配朴素交换）：把对象 $\bigoplus_n V_n \otimes \mathbb{Q}(n)$ 映到 $\bigoplus_n V_n$。而一个 $\mathbb{Z}$-分次向量空间等价于乘法群 $\mathbb{G}_m$ 的代数表示（标量 $t \in \mathbb{G}_m(R) = R^\times$ 在第 $n$ 块 $V_n$ 上作数乘 $t^n$！），于是：

$$\mathcal{M}_{\mathrm{Tate}}(k) \;\simeq\; \operatorname{Rep}_{\mathbb{Q}}(\mathbb{G}_m), \qquad G_{\mathrm{mot}}\!\left(\mathcal{M}_{\mathrm{Tate}}(k)\right) = \mathbb{G}_m!$$

它对应的满同态 $G_{\mathrm{mot}}(k) \twoheadrightarrow \mathbb{G}_m$ 记录了纯动机的**权重分次**（称为**权重余特征标**的伴随）！

### 5.2 大一统全景表：三大终极猜想的群论翻译

现在站在 $G_{\mathrm{mot}}(M)$ 的山顶俯瞰整个现代算术几何！对于定义在数域 $k \subset \mathbb{C}$ 上的任意纯动机 $M = h^i(X)$（设 $\omega_B(M) = H^i_B(X(\mathbb{C}), \mathbb{Q})$），三个表面毫无关系的几何/分析/数论构造都在 $\mathrm{GL}(\omega_B(M))$ 中各自切出一个代数子群（或主齐性空间点）：

**1. Hodge 结构 $\implies$ Mumford–Tate 群 $G_{\mathrm{MT}}(M)$**：$\omega_B(M) \otimes \mathbb{R}$ 上的 Hodge 分解 $\bigoplus_{p+q=i} H^{p,q}$ 等价于 Deligne 环面 $\mathbb{S} := \operatorname{Res}_{\mathbb{C}/\mathbb{R}} \mathbb{G}_m$（即 $\mathbb{S}(\mathbb{R}) = \mathbb{C}^\times$）的表示 $h\colon \mathbb{S} \to \mathrm{GL}(\omega_B(M)_{\mathbb{R}})$（令 $z \in \mathbb{C}^\times$ 在 $H^{p,q}$ 上乘以 $z^{-p}\bar z^{-q}$）。定义 **$G_{\mathrm{MT}}(M)$ 为 $\mathrm{GL}(\omega_B(M))$ 中包含 $h(\mathbb{S})$ 的最小 $\mathbb{Q}$-代数子群**！等价地，由 Tannakian 对应，$G_{\mathrm{MT}}(M)$ 恰好是固定 $M$ 的所有张量幂 $M^{\otimes r} \otimes (M^\vee)^{\otimes s}$ 中**全部 Hodge 类**的群！因每个代数闭链都是 Hodge 类，故必有包含关系：

$$G_{\mathrm{MT}}(M) \;\subseteq\; G_{\mathrm{mot}}(M) \;\subseteq\; \mathrm{GL}\!\left(\omega_B(M)\right).$$

**2. $\ell$-进伽罗瓦表示 $\implies$ $\ell$-进单值群 $G_\ell(M)$**：比较同构 $\omega_B(M) \otimes \mathbb{Q}_\ell \cong H^i_{\text{ét}}(X_{\bar k}, \mathbb{Q}_\ell)$ 给出连续表示 $\rho_\ell\colon G_k \to \mathrm{GL}(\omega_B(M)_{\mathbb{Q}_\ell})$。定义 **$G_\ell(M)$ 为像 $\rho_\ell(G_k)$ 的 Zariski 闭包**，$G_\ell^\circ(M)$ 为其单位连通分支。因每个代数闭链都是 $G_k$-不变的 Tate 类（在有限扩域后），故必有包含关系：

$$G_\ell^\circ(M) \;\subseteq\; G_{\mathrm{mot}}^\circ(M) \otimes_{\mathbb{Q}} \mathbb{Q}_\ell.$$

**3. Betti–de Rham 比较 $\implies$ 周期矩阵点 $p_M$**：除了 Betti 纤维函子 $\omega_B$，代数 de Rham 上同调给出第二个 $k$-值纤维函子 $\omega_{\mathrm{dR}}(M) = H^i_{\mathrm{dR}}(X/k)$（当 $k = \mathbb{Q}$ 时两者都定义在 $\mathbb{Q}$ 上）。由 Tannakian 理论，张量同构函子 $P_M := \underline{\operatorname{Isom}}^\otimes(\omega_{\mathrm{dR}}\rvert_{\langle M \rangle^\otimes},\; \omega_B\rvert_{\langle M \rangle^\otimes})$ 是一个 $G_{\mathrm{mot}}(M)$-torsor，满足 $\dim P_M = \dim G_{\mathrm{mot}}(M)$。而经典的 Betti–de Rham 周期积分同构 $\operatorname{comp}_{B,\mathrm{dR}}\colon \omega_{\mathrm{dR}}(M) \otimes_{\mathbb{Q}} \mathbb{C} \xrightarrow{\sim} \omega_B(M) \otimes_{\mathbb{Q}} \mathbb{C}$ 恰好就是这个 torsor 上的一个**典范复点** $p_M \in P_M(\mathbb{C})$！选定 $\omega_{\mathrm{dR}}(M)$ 与 $\omega_B(M)$ 的 $\mathbb{Q}$-基底，$p_M$ 的矩阵元就是 $M$ 的**周期**（积分 $\int_\gamma \omega$）。因为 $p_M$ 落在维数为 $\dim G_{\mathrm{mot}}(M)$ 的代数簇 $P_M$ 上，所以 $p_M$ 的矩阵元在 $\mathbb{Q}$ 上生成的域（周期域）的超越次数**自动有上界**：

$$\operatorname{tr.deg}_{\mathbb{Q}}\, \mathbb{Q}(\text{periods of } M) \;\le\; \dim P_M = \dim G_{\mathrm{mot}}(M)!$$

**奇迹就在这一瞬间爆发——当代数学三座珠穆朗玛峰，全部等价于上述三个包含/不等号恰好取等！**

| 终极猜想 | 经典几何/数论表述 | 动机伽罗瓦群 $G_{\mathrm{mot}}(M)$ 的精确等价表述 |
| :--- | :--- | :--- |
| **Hodge 猜想**（对 $M$ 的全部张量幂） | 一切 $(p,p)$ 型有理 Hodge 类均来自代数闭链 | $G_{\mathrm{MT}}(M) = G_{\mathrm{mot}}(M)$（没有“多出来”的 Hodge 张量！） |
| **Tate 猜想**（对 $M$ 的全部张量幂） | 一切 $G_k$-不变 $\ell$-进上同调类均来自代数闭链 | $G_\ell^\circ(M) = G_{\mathrm{mot}}^\circ(M) \otimes_{\mathbb{Q}} \mathbb{Q}_\ell$（没有“多出来”的 Tate 张量！） |
| **Mumford–Tate 猜想**（Hodge + Tate 之推论） | Hodge 结构与 $\ell$-进伽罗瓦像控制相同的对称性 | $G_\ell^\circ(M) = G_{\mathrm{MT}}(M) \otimes_{\mathbb{Q}} \mathbb{Q}_\ell$（完全绕开动机定义，可直接检验！） |
| **Grothendieck 周期猜想** | 周期之间不存在“巧合”的代数关系——一切关系皆来自代数闭链 | 复点 $p_M \in P_M(\mathbb{C})$ 在 $P_M$ 中 Zariski 稠密，即 $\operatorname{tr.deg}_{\mathbb{Q}}\, \mathbb{Q}(\text{periods of } M) = \dim G_{\mathrm{mot}}(M)$ |

### 5.3 周期猜想的三个惊人算例

把 Grothendieck 周期猜想放到三个具体动机上，立刻看见它如何将[数论第 20 章](../../number-theory/docs/20-diophantine-approximation-transcendence.md)的超越数论与几何群维数锁死在一起（另见[论文阅读第 4 篇](../../paper-reading/docs/04-openai-arithmetic-tensor-geometry.md)中关于周期、算术张量几何与动机框架的讨论）：

**1. 纯 Tate 动机 $M = \mathbb{Q}(1) = \mathbb{L}^{-1}$**：前面已算得 $G_{\mathrm{mot}}(\mathbb{Q}(1)) = \mathbb{G}_m$，维数 $\dim \mathbb{G}_m = 1$。它的周期是 $2\pi i$（来自 $\int_{S^1} \frac{\mathrm{d}z}{z} = 2\pi i$）。周期猜想预言 $\operatorname{tr.deg}_{\mathbb{Q}} \mathbb{Q}(2\pi i) = 1$——**这正是 1882 年 Lindemann 证明的“$\pi$ 是超越数”！**

**2. 非 CM 椭圆曲线 $E/\mathbb{Q}$ 的 $M = h^1(E)$**：$\omega_B(M)$ 是 $2$ 维 $\mathbb{Q}$-向量空间。由杯积配对 $\bigwedge^2 H^1(E) \cong H^2(E) = \mathbb{Q}(-1)$ 仅要求群元把辛形式缩放一个常数（对应 $\det$ 映射到 $\mathbb{G}_m$），而无 CM 保证了自同态代数为 $\mathbb{Q}$，故 $G_{\mathrm{mot}}(h^1(E)) = \mathrm{GL}_2$，维数 $\dim \mathrm{GL}_2 = 4$！它的 $2 \times 2$ 周期矩阵由第一类与第二类椭圆积分组成：

$$\begin{pmatrix} \omega_1 & \omega_2 \\ \eta_1 & \eta_2 \end{pmatrix}, \qquad \omega_j = \int_{\gamma_j} \frac{\mathrm{d}x}{y}, \quad \eta_j = \int_{\gamma_j} \frac{x\,\mathrm{d}x}{y},$$

满足 Legendre 关系 $\omega_1 \eta_2 - \omega_2 \eta_1 = 2\pi i$（注意 $2\pi i \notin \mathbb{Q}$，因此这并不是四个周期之间的有理多项式关系，而是说明 $2\pi i$ 已落在 $\mathbb{Q}(\omega_1, \omega_2, \eta_1, \eta_2)$ 中）。周期猜想预言：

$$\operatorname{tr.deg}_{\mathbb{Q}}\, \mathbb{Q}(\omega_1, \omega_2, \eta_1, \eta_2) = \dim \mathrm{GL}_2 = 4!$$

（至今仍未完全证明！目前最强结果是 Chudnovsky 1977 年证明的超越次数 $\ge 2$。）

**3. CM 椭圆曲线 $E/\mathbb{Q}$ 的 $M = h^1(E)$**：设 $E$ 具有虚二次域 $K = \mathbb{Q}(\sqrt{-D})$ 复乘（例如[第 2s 章](./02s-cm-elliptic-curves-formal-groups.md)的 $y^2 = x^3 - x$，$K = \mathbb{Q}(i)$）。复乘给出了 $E \times E$ 上额外的代数闭链（自同态图），迫使 $G_{\mathrm{mot}}^\circ(h^1(E))$ 必须与 $K^\times \subset \operatorname{End}_{\mathbb{Q}}(\omega_B(M))$ 交换！$K^\times$ 在 $\mathrm{GL}_2$ 中的中心化子正是 $2$ 维代数环面 $T_K := \operatorname{Res}_{K/\mathbb{Q}} \mathbb{G}_m$，因此 $\dim G_{\mathrm{mot}}(h^1(E)) = \dim T_K = 2$！果然，在 $y^2 = x^3 - x$ 上，CM 迫使 $\omega_2 = i \omega_1$、$\eta_2 = -i \eta_1$，代入 Legendre 关系得 $-2i \omega_1 \eta_1 = 2\pi i \implies \eta_1 = -\pi/\omega_1$，整个周期域坍缩为 $\mathbb{Q}(i, \omega_1, \pi)$（其中 $\omega_1$ 由 Chowla–Selberg 公式与 $\Gamma(1/4)^2/\sqrt{\pi}$ 成代数比！）。而 **Chudnovsky 定理（1977）严格证明了 $\omega_1$ 与 $\pi$ 在 $\mathbb{Q}$ 上代数独立**，即 $\operatorname{tr.deg}_{\mathbb{Q}} \mathbb{Q}(\omega_1, \pi) = 2$——**对 CM 椭圆曲线，Grothendieck 周期猜想已经是定理！**

### 5.4 无条件绕行路线：绝对 Hodge 闭链与 André 动机

由于标准猜想至今未获证明，数学家们开发了两套极有威力的**无条件替代品**（在特征 $0$ 域 $k \subset \mathbb{C}$ 上不依赖任何猜想，直接造出半单中性 Tannakian 范畴！）：

**1. Deligne 的绝对 Hodge 闭链（absolute Hodge cycles，1979/1982）**：把一个上同调类在 Betti、de Rham 与所有 $\ell$-进平展上同调上的像捆绑在一起，要求它在任意域自同构 $\sigma \in \operatorname{Aut}(\mathbb{C})$ 扭转下始终保持为 Hodge 类。Deligne 证明了**阿贝尔簇上的每一个 Hodge 类都是绝对 Hodge 类**，由此无条件构造出阿贝尔簇的 Tannakian 动机范畴（并证明了任意 CM 动机上的周期与伽罗瓦性质）！

**2. Yves André 的激励闭链（motivated cycles，1996）**：直接把标准猜想里最缺的那一块——**硬 Lefschetz 同构的逆算子 $\Lambda$**——手动添进代数闭链环中！换言之，一个“激励闭链”就是由光滑射影簇的代数闭链经由乘法、推前、拉回以及硬 Lefschetz 逆算子 $\Lambda$ 生成的上同调类。令人拍案叫绝的是：**仅仅把 $\Lambda$ 人为添进去**，Künneth 投影子 $\pi_i$ 自动变为激励闭链（修正 Koszul 符号！），且数值等价自动等于同调等价，从而 **André 的纯动机范畴 $\mathcal{M}_{\mathrm{mot}}^{\mathrm{And}}(k)$ 是无条件的半单中性 Tannakian 范畴**！一旦标准猜想 $B(X)$ 被证明，所有激励闭链立刻退化为真正的代数闭链，André 范畴与 Grothendieck 梦想瞬间无缝重合。

而另一条更加彻底的现代道路——完全跳出纯动机的限制，转向含奇异/非紧簇的**混合动机**与 **$\mathbb{A}^1$-同伦论**——正是[第 14 章](./14-voevodsky-a1-homotopy-six-functors.md)的主角。

---

## 6. 小结

1. **四种闭链等价关系与 Jannsen 悖论**：$\sim_{\mathrm{rat}} \Longrightarrow \sim_{\mathrm{alg}} \Longrightarrow \sim_{\mathrm{hom}} \Longrightarrow \sim_{\mathrm{num}}$ 中前两步已被严格证明不等（椭圆曲线两点区分 $\sim_{\mathrm{rat}}$ 与 $\sim_{\mathrm{alg}}$；Griffiths 的五次三维流形 $\mathbb{CP}^4[5]$ 区分 $\sim_{\mathrm{alg}}$ 与 $\sim_{\mathrm{hom}}$），最后一步是标准猜想 $D(X)$。Jannsen 定理指出 $\mathcal{M}_\sim(k)$ 半单阿贝尔当且仅当 $\sim$ 为 $\sim_{\mathrm{num}}$，但没有 $C(X), D(X)$ 就无法把上同调降落为纤维函子。
2. **椭圆曲线的四个动机碎片**：$h(E) = \mathbf{1} \oplus h^1(E) \oplus \mathbb{L}$ 在有限域上把点数拆成 $1 - \alpha^n - \bar\alpha^n + q^n$；$E/\mathbb{F}_2\colon y^2+y=x^3+x+1$ 的算例直观展示了 $-\alpha^n - \bar\alpha^n$ 的正负振荡（$-2, 0, +4, +8, \dots$），揭示动机本质上是群表示而非微型几何空间。
3. **Tannakian 范畴与 Koszul 符号陷阱**：Tannaka–Krein 重构定理把带纤维函子的刚性阿贝尔张量范畴等价于 $\operatorname{Rep}_K(G)$（半单 $\iff G$ 拟约化）。原始几何交换令 $h^1(E)$ 具有负范畴维数 $-2$；必须靠标准猜想 $C(X)$ 拆出奇偶 Künneth 投影并施加 $(-1)^{ij}$ 扭转，才能抵消杯积 Koszul 符号、把维数翻回 $+2$。
4. **动机伽罗瓦群大一统**：$G_{\mathrm{mot}}(k)$ 以绝对伽罗瓦群 $G_k$（Artin 动机）和 $\mathbb{G}_m$（纯 Tate 动机）为基本商群；Hodge 猜想等价于 $G_{\mathrm{MT}} = G_{\mathrm{mot}}$，Tate 猜想等价于 $G_\ell^\circ = G_{\mathrm{mot}}^\circ \otimes \mathbb{Q}_\ell$，Grothendieck 周期猜想等价于周期域超越次数等于 $\dim G_{\mathrm{mot}}$（涵盖 $\pi$ 超越与 CM 椭圆曲线的 Chudnovsky 定理）。

---

## 7. 自检问题

**1.** 设 $C$ 是域 $k$ 上光滑射影连通曲线，$x_0 \in C(k)$ 为给定有理点。在对应环 $\operatorname{Corr}^0(C, C) = \mathrm{CH}^1(C \times C)_{\mathbb{Q}}$ 中令 $p_0 = [\{x_0\}\times C]$、$p_2 = [C\times\{x_0\}]$、$p_1 = \Delta_C - p_0 - p_2$。不假定 $[x_0] \sim_{\mathrm{rat}} [x_1]$（适用于亏格 $g \ge 1$），直接证明 $p_0, p_1, p_2$ 是一组两两正交的幂等元。

<details markdown="1"><summary>点击显示答案</summary>

使用对应复合公式 $g \circ f = (p_{13})_*\!\left(p_{12}^* f \cdot p_{23}^* g\right)$，其中 $p_{ij}\colon C \times C \times C \to C \times C$ 是对应两因子的投影。

**第一步：验证 $p_0^2 = p_0$ 与 $p_2^2 = p_2$。**

- $p_{12}^* p_0 = [\{x_0\} \times C \times C]$ 与 $p_{23}^* p_0 = [C \times \{x_0\} \times C]$ 横截相交，交集为 $[\{x_0\} \times \{x_0\} \times C]$。投影 $p_{13}$ 把该闭子簇同构映到 $[\{x_0\} \times C] = p_0$，故 $p_0 \circ p_0 = p_0$。
- $p_{12}^* p_2 = [C \times \{x_0\} \times C]$ 与 $p_{23}^* p_2 = [C \times C \times \{x_0\}]$ 横截相交于 $[C \times \{x_0\} \times \{x_0\}]$，沿 $p_{13}$ 同构推前得 $[C \times \{x_0\}] = p_2$，故 $p_2 \circ p_2 = p_2$。

**第二步：验证 $p_2 \circ p_0 = 0$ 与 $p_0 \circ p_2 = 0$。**

- 计算 $p_2 \circ p_0$：$p_{12}^* p_0 = [\{x_0\} \times C \times C]$ 与 $p_{23}^* p_2 = [C \times C \times \{x_0\}]$ 横截交于 $1$ 维闭链 $[\{x_0\} \times C \times \{x_0\}]$。然而 $p_{13}$ 把这条曲线映到 $0$ 维单点 $\{(x_0, x_0)\}$，像的维数严格小于原闭链维数，按正常推前的定义得 $(p_{13})_*([\{x_0\}\times C \times \{x_0\}]) = 0$，即 $p_2 \circ p_0 = 0$。
- 计算 $p_0 \circ p_2$：记 $\mathrm{pr}_2\colon C \times C \times C \to C$ 为向第二个因子的平坦投影。则 $p_{12}^* p_2 = [C \times \{x_0\} \times C] = \mathrm{pr}_2^*([x_0])$，且 $p_{23}^* p_0 = [C \times \{x_0\} \times C] = \mathrm{pr}_2^*([x_0])$。利用平坦拉回 $\mathrm{pr}_2^*$ 是 Chow 环同态：

$$p_{12}^* p_2 \cdot p_{23}^* p_0 = \mathrm{pr}_2^*([x_0]) \cdot \mathrm{pr}_2^*([x_0]) = \mathrm{pr}_2^*\!\left([x_0] \cdot [x_0]\right) = 0,$$

因为 $[x_0] \cdot [x_0] \in \mathrm{CH}^2(C)_{\mathbb{Q}} = 0$（曲线 $C$ 维数为 $1$）！于是 $p_0 \circ p_2 = (p_{13})_*(0) = 0$。注意此推导全程未移动点 $x_0$，因此在 $\mathrm{CH}^1(C \times C)_{\mathbb{Q}}$（有理等价）下对任意亏格曲线均成立！

**第三步：验证 $p_1$ 与 $p_0, p_2$ 正交且幂等。**

因 $\Delta_C$ 是对应环中的乘法单位元：

$$p_1 \circ p_0 = (\Delta_C - p_0 - p_2) \circ p_0 = p_0 - p_0^2 - p_2 \circ p_0 = p_0 - p_0 - 0 = 0,$$

$$p_0 \circ p_1 = p_0 \circ (\Delta_C - p_0 - p_2) = p_0 - p_0^2 - p_0 \circ p_2 = p_0 - p_0 - 0 = 0,$$

$$p_1 \circ p_2 = (\Delta_C - p_0 - p_2) \circ p_2 = p_2 - p_0 \circ p_2 - p_2^2 = p_2 - 0 - p_2 = 0,$$

$$p_2 \circ p_1 = p_2 \circ (\Delta_C - p_0 - p_2) = p_2 - p_2 \circ p_0 - p_2^2 = p_2 - 0 - p_2 = 0.$$

最后展开 $p_1^2$：

$$p_1 \circ p_1 = (\Delta_C - p_0 - p_2) \circ p_1 = p_1 - p_0 \circ p_1 - p_2 \circ p_1 = p_1.$$

证毕。

</details>

**2.** 考虑 $\mathbb{F}_2$ 上的椭圆曲线 $E\colon y^2 + y = x^3 + x + 1$。手算 $\#E(\mathbb{F}_2)$，求出 Frobenius 特征值 $\alpha, \bar\alpha$，进而算出 $n = 1, 2, 3, 4$ 时四个动机碎片 $1,\; -\alpha^n,\; -\bar\alpha^n,\; 2^n$ 的精确值，并用 $\mathbb{F}_4$ 上直接数点核验 $n = 2$ 的结果。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：手算 $\#E(\mathbb{F}_2)$ 与 Frobenius 特征值。**

在 $\mathbb{F}_2 = \{0, 1\}$ 上，对 $y = 0, 1$ 均有 $y^2 + y = 0$。但右端 $x^3 + x + 1$ 对 $x = 0$ 取值 $1$，对 $x = 1$ 取值 $1 + 1 + 1 = 1$，均不为 $0$。因此没有仿射有理点，连同无穷远点 $\mathcal{O}$ 共有

$$\#E(\mathbb{F}_2) = 1.$$

由 $a_2 = 2 + 1 - \#E(\mathbb{F}_2) = 2$，Frobenius 作用在 $H^1_{\text{ét}}(E_{\overline{\mathbb{F}}_2}, \mathbb{Q}_\ell)$ 上的特征多项式为 $T^2 - 2T + 2 = 0$，解得：

$$\alpha = 1 + i, \qquad \bar\alpha = 1 - i.$$

（核对：$\alpha + \bar\alpha = 2 = a_2$，$\alpha\bar\alpha = 2 = q$，$\lvert\alpha\rvert = \sqrt{2}$。）

**第二步：计算 $n = 1, 2, 3, 4$ 的四个动机碎片与总点数。**

- **$n = 1$**：$\alpha = 1 + i$，$\bar\alpha = 1 - i$。四碎片为 $1,\; -1-i,\; -1+i,\; 2$；其中 $h^1$ 贡献 $-\alpha - \bar\alpha = -2 \lt 0$，总点数 $\#E(\mathbb{F}_2) = 1 - 2 + 2 = 1$。
- **$n = 2$**：$\alpha^2 = (1+i)^2 = 2i$，$\bar\alpha^2 = -2i$。四碎片为 $1,\; -2i,\; +2i,\; 4$；其中 $h^1$ 贡献 $-\alpha^2 - \bar\alpha^2 = 0$，总点数 $\#E(\mathbb{F}_4) = 1 + 0 + 4 = 5$。
- **$n = 3$**：$\alpha^3 = 2i(1+i) = -2 + 2i$，$\bar\alpha^3 = -2 - 2i$。四碎片为 $1,\; 2-2i,\; 2+2i,\; 8$；其中 $h^1$ 贡献 $-\alpha^3 - \bar\alpha^3 = +4 \gt 0$，总点数 $\#E(\mathbb{F}_8) = 1 + 4 + 8 = 13$。
- **$n = 4$**：$\alpha^4 = (2i)^2 = -4$，$\bar\alpha^4 = -4$。四碎片为 $1,\; 4,\; 4,\; 16$；其中 $h^1$ 贡献 $-\alpha^4 - \bar\alpha^4 = +8 \gt 0$，总点数 $\#E(\mathbb{F}_{16}) = 1 + 8 + 16 = 25$。

**第三步：在 $\mathbb{F}_4 = \mathbb{F}_2[\omega]/(\omega^2 + \omega + 1)$ 上直接数点核验 $n = 2$。**

记 $T(y) = y^2 + y$（$\mathbb{F}_4 / \mathbb{F}_2$ 的迹映射），则 $T(0) = T(1) = 0$，$T(\omega) = \omega^2 + \omega = 1$，$T(\omega^2) = \omega + \omega^2 = 1$，可见 $T(y)$ 的值域恰好是 $\mathbb{F}_2 = \{0, 1\}$。逐一检验 $x \in \mathbb{F}_4$ 的右端 $x^3 + x + 1$：

- $x = 0$：右端 $= 1$，方程 $T(y) = 1$ 有 $2$ 解 $y = \omega, \omega^2$；
- $x = 1$：右端 $= 1$，方程 $T(y) = 1$ 有 $2$ 解 $y = \omega, \omega^2$；
- $x = \omega$：因 $\omega^3 = 1$，右端 $= 1 + \omega + 1 = \omega \notin \mathbb{F}_2$，无解；
- $x = \omega^2$：因 $(\omega^2)^3 = 1$，右端 $= 1 + \omega^2 + 1 = \omega^2 \notin \mathbb{F}_2$，无解。

合计 $4$ 个仿射点加上无穷远点 $\mathcal{O}$，共 $4 + 1 = 5$ 个点，与动机公式完全吻合！同时清楚看到 $h^1(E)$ 的贡献在 $n = 1$ 时为负（$-2$）、$n = 2$ 时为零、$n = 3, 4$ 时转为正（$+4, +8$），呈现典型的特征标振荡。

</details>

**3.** 设 $E$ 为 $\mathbb{C}$ 上的椭圆曲线，$P \neq Q \in E(\mathbb{C})$ 为两个不同点。证明在余维 $1$ 闭链群 $\mathcal{Z}^1(E)$ 中有 $[P] \sim_{\mathrm{alg}} [Q]$，但 $[P] \not\sim_{\mathrm{rat}} [Q]$（提示：利用亏格 $g(E) = 1$ 说明任意非常值态射 $E \to \mathbb{P}^1$ 的次数必 $\ge 2$）。

<details markdown="1"><summary>点击显示答案</summary>

**证明 $[P] \sim_{\mathrm{alg}} [Q]$**：

取参数曲线 $C = E$（光滑射影连通曲线），在乘积 $E \times C = E \times E$ 上取对角线闭链 $W = \Delta_E \subset E \times E$。对任意点 $t \in E(\mathbb{C})$，切片 $W_t := (p_1)_*\!\left(\Delta_E \cdot (E \times \{t\})\right) = [t]$。取 $t_0 = P$ 与 $t_1 = Q$，立得

$$[P] - [Q] = W_P - W_Q \sim_{\mathrm{alg}} 0,$$

故 $[P] \sim_{\mathrm{alg}} [Q]$。

**证明 $[P] \not\sim_{\mathrm{rat}} [Q]$**：

反设 $[P] \sim_{\mathrm{rat}} [Q]$。由曲线上有理等价的定义（余维 $1$ 闭链即除子），存在 $E$ 上的非零有理函数 $f \in \mathbb{C}(E)^\times$ 使得主除子满足

$$\operatorname{div}(f) = [P] - [Q].$$

因为 $P \neq Q$，$f$ 有唯一的极点 $Q$（阶数为 $1$）和唯一的零点 $P$（阶数为 $1$），故 $f$ 非常数，从而定义了一个满的有限代数态射 $f\colon E \to \mathbb{P}^1$。该态射的次数等于极点除子的次数：

$$\deg(f) = \deg\!\left(\operatorname{div}_\infty(f)\right) = \deg([Q]) = 1.$$

光滑射影曲线之间的次数为 $1$ 的态射必为**同构**（它诱导函数域扩域 $[\mathbb{C}(E) \colon f^*\mathbb{C}(\mathbb{P}^1)] = \deg(f) = 1$，从而 $\mathbb{C}(E) \cong \mathbb{C}(\mathbb{P}^1)$，故 $E \cong \mathbb{P}^1$）。但这导致两者的拓扑亏格相等：$1 = g(E) = g(\mathbb{P}^1) = 0$，矛盾！

因此 $[P] \not\sim_{\mathrm{rat}} [Q]$（同理可知任何非常值态射 $E \to \mathbb{P}^1$ 必有 $\deg \ge 2$）。这就严格证明了 $\sim_{\mathrm{rat}}$ 严格细于 $\sim_{\mathrm{alg}}$。

</details>

**4.** 设 $V = V^0 \oplus V^1$ 是有限维 $\mathbb{Z}/2\mathbb{Z}$-分次 $K$-向量空间，$\dim_K V^0 = d_0$，$\dim_K V^1 = d_1$。分别在（a）朴素交换 $c^{\mathrm{naive}}(v \otimes w) = w \otimes v$ 和（b）Koszul 超交换 $c^{\mathrm{Koszul}}(v \otimes w) = (-1)^{\deg v \cdot \deg w} w \otimes v$ 下，显式计算范畴维数 $\dim_{\mathcal{T}}(V) = \operatorname{ev}_V \circ c_{V, V^\vee} \circ \operatorname{coev}_V$。并由此说明为何原始动机范畴中 $h^1(E)$ 的范畴维数为 $-2$，而施加标准猜想 $C(X)$ 对应的 $(-1)^{ij}$ 扭转后翻转为 $+2$。

<details markdown="1"><summary>点击显示答案</summary>

取 $V^0$ 的基底 $\{e_1, \dots, e_{d_0}\}$（次数 $0$）和 $V^1$ 的基底 $\{f_1, \dots, f_{d_1}\}$（次数 $1$），记对偶空间 $V^\vee = (V^0)^\vee \oplus (V^1)^\vee$ 的对偶基底为 $\{e^1, \dots, e^{d_0}\}$（次数 $0$）和 $\{f^1, \dots, f^{d_1}\}$（次数 $1 \pmod 2$）。

标准余求值与求值态射为：

$$\operatorname{coev}_V(1) = \sum_{a=1}^{d_0} e_a \otimes e^a + \sum_{b=1}^{d_1} f_b \otimes f^b \in V \otimes V^\vee, \qquad \operatorname{ev}_V(\varphi \otimes v) = \varphi(v) \in K.$$

**(a) 朴素交换 $c^{\mathrm{naive}}(v \otimes \varphi) = \varphi \otimes v$**：

$$\dim_{\mathrm{naive}}(V) = \operatorname{ev}_V\!\left(\sum_{a=1}^{d_0} e^a \otimes e_a + \sum_{b=1}^{d_1} f^b \otimes f_b\right) = \sum_{a=1}^{d_0} e^a(e_a) + \sum_{b=1}^{d_1} f^b(f_b) = d_0 + d_1.$$

**(b) Koszul 超交换 $c^{\mathrm{Koszul}}(v \otimes \varphi) = (-1)^{\deg(v)\deg(\varphi)} \varphi \otimes v$**：

- 对偶次项 $e_a \otimes e^a$：$\deg(e_a)\deg(e^a) = 0 \cdot 0 = 0$，故 $c^{\mathrm{Koszul}}(e_a \otimes e^a) = +e^a \otimes e_a$；
- 对奇次项 $f_b \otimes f^b$：$\deg(f_b)\deg(f^b) = 1 \cdot 1 = 1$，故 $c^{\mathrm{Koszul}}(f_b \otimes f^b) = -f^b \otimes f_b$！

代入求值态射即得超维数：

$$\dim_{\mathrm{Koszul}}(V) = \sum_{a=1}^{d_0} (+1)\, e^a(e_a) + \sum_{b=1}^{d_1} (-1)\, f^b(f_b) = d_0 - d_1.$$

**应用于椭圆曲线的 $h^1(E)$**：

$h^1(E)$ 的上同调实现 $H^*(h^1(E)) = H^1(E)$ 集中在奇次数 $1$，即 $d_0 = 0,\; d_1 = b_1(E) = 2$。在原始纯动机范畴中，几何交换 $\tau\colon E \times E \to E \times E$ 诱导到上同调上由于杯积的分次交换律恰好对应 **Koszul 超交换** $c^{\mathrm{Koszul}}$，因此 $h^1(E)$ 的范畴维数等于 $d_0 - d_1 = 0 - 2 = -2$（也可直接在对应环中算交数验证：$p_1 \cdot \Delta_E = (\Delta_E - p_0 - p_2) \cdot \Delta_E = 0 - 1 - 1 = -2$）。

假定标准猜想 $C(X)$ 成立，Künneth 投影算子 $\pi_i$ 是代数闭链，于是我们可以在动机范畴内把交换同构扭转为 $c^{\mathrm{mod}} = (-1)^{ij} \tau$（对 $h^1(E) \otimes h^1(E)^\vee$ 乘以 $(-1)^{1 \cdot (-1)} = -1$）。此时诱导到上同调上的总符号为 $(-1)^{ij} \cdot (-1)^{ij} = +1$，恰好变成 **(a) 的朴素交换**，于是范畴维数翻转为 $d_0 + d_1 = 0 + 2 = +2 = b_1(E) \gt 0$，使得 $H^*$ 成为真正映入 $\mathrm{Vect}_K$ 的纤维函子！

</details>

**5.** 证明有限维 $\mathbb{Z}$-分次 $\mathbb{Q}$-向量空间范畴（即纯 Tate 动机范畴 $\mathcal{M}_{\mathrm{Tate}}(\mathbb{Q})$）作为中性 Tannakian 范畴等价于 $\operatorname{Rep}_{\mathbb{Q}}(\mathbb{G}_m)$；并分别对 $\mathbb{Q}(1)$、非 CM 椭圆曲线 $E/\mathbb{Q}$ 与 CM 椭圆曲线 $E_{\mathrm{CM}}/\mathbb{Q}$ 写出动机伽罗瓦群的维数，以及 Grothendieck 周期猜想对各自周期域超越次数的预言。

<details markdown="1"><summary>点击显示答案</summary>

**第一部分：证明 $\mathrm{GrVect}_{\mathbb{Q}} \simeq \operatorname{Rep}_{\mathbb{Q}}(\mathbb{G}_m)$。**

乘法群概形 $\mathbb{G}_m = \operatorname{Spec} \mathbb{Q}[t, t^{-1}]$ 的坐标环为 Hopf 代数 $A = \mathbb{Q}[t, t^{-1}]$，余乘法为 $\Delta(t^n) = t^n \otimes t^n$。一个有限维代数表示 $\rho\colon \mathbb{G}_m \to \mathrm{GL}(V)$ 等价于 $A$-余模结构 $c\colon V \to V \otimes_{\mathbb{Q}} \mathbb{Q}[t, t^{-1}]$。把 $c(v)$ 按 Laurent 多项式基底 $\{t^n\}_{n \in \mathbb{Z}}$ 展开：

$$c(v) = \sum_{n \in \mathbb{Z}} v_n \otimes t^n.$$

余结合律 $(c \otimes \mathrm{id}) \circ c = (\mathrm{id} \otimes \Delta) \circ c$ 给出 $\sum_n c(v_n) \otimes t^n = \sum_n v_n \otimes t^n \otimes t^n$，从而 $c(v_n) = v_n \otimes t^n$（即每个 $v_n$ 都在权空间 $V_n := \{w \in V \colon c(w) = w \otimes t^n\}$ 中）；余单位律 $(\mathrm{id} \otimes \varepsilon) \circ c = \mathrm{id}$（$\varepsilon(t) = 1$）给出 $v = \sum_n v_n$。因此 $V = \bigoplus_{n \in \mathbb{Z}} V_n$ 是 $\mathbb{Z}$-分次向量空间！

反之，任何有限维 $\mathbb{Z}$-分次向量空间 $V = \bigoplus_n V_n$ 都通过 $c(v) = v \otimes t^n$（对 $v \in V_n$）唯一定义 $\mathbb{G}_m$-表示（即对任意 $\mathbb{Q}$-代数 $R$ 和 $r \in R^\times = \mathbb{G}_m(R)$，在 $V_n \otimes R$ 上作标量乘法 $r^n$）。此对应把分次态射映为 $\mathbb{G}_m$-等变态射，把分次张量积 $(V \otimes W)_m = \bigoplus_{i+j=m} V_i \otimes W_j$ 映为表示张量积（因 $r^i \cdot r^j = r^{i+j}$），并兼容遗忘纤维函子 $\omega$。故 $\mathcal{M}_{\mathrm{Tate}}(\mathbb{Q}) \simeq \mathrm{GrVect}_{\mathbb{Q}} \simeq \operatorname{Rep}_{\mathbb{Q}}(\mathbb{G}_m)$，即 $G_{\mathrm{mot}}(\mathcal{M}_{\mathrm{Tate}}(\mathbb{Q})) = \mathbb{G}_m$！

**第二部分：三个动机的 $G_{\mathrm{mot}}$ 维数与 Grothendieck 周期猜想预言。**

**1. 纯 Tate 动机 $\mathbb{Q}(1)$**：
- $G_{\mathrm{mot}}(\mathbb{Q}(1)) = \mathbb{G}_m$，维数 $= 1$。
- 周期生成域 $\mathbb{Q}(2\pi i)$；周期猜想预言 $\operatorname{tr.deg}_{\mathbb{Q}} \mathbb{Q}(2\pi i) = 1$（即 $\pi$ 超越，已由 Lindemann 1882 证明）。

**2. 非 CM 椭圆曲线 $E/\mathbb{Q}$ 的 $h^1(E)$**：
- $\dim_{\mathbb{Q}} H^1_B(E, \mathbb{Q}) = 2$，无额外自同态闭链，$G_{\mathrm{mot}}(h^1(E)) = \mathrm{GL}_2$，维数 $= 4$。
- 周期矩阵含第一、二类周期 $\omega_1, \omega_2, \eta_1, \eta_2$（满足 Legendre 关系 $\omega_1 \eta_2 - \omega_2 \eta_1 = 2\pi i$）；周期猜想预言 $\operatorname{tr.deg}_{\mathbb{Q}} \mathbb{Q}(\omega_1, \omega_2, \eta_1, \eta_2) = 4$（尚未证明，目前已知 $\ge 2$）。

**3. 具虚二次域 $K$ 复乘的 CM 椭圆曲线 $E_{\mathrm{CM}}/\mathbb{Q}$ 的 $h^1(E_{\mathrm{CM}})$**：
- CM 自同态闭链迫使 $G_{\mathrm{mot}}^\circ(h^1(E_{\mathrm{CM}}))$ 落入 $K^\times$ 在 $\mathrm{GL}_2$ 中的中心化子，即 $2$ 维代数环面 $T_K = \operatorname{Res}_{K/\mathbb{Q}} \mathbb{G}_m$，维数 $= 2$。
- CM 关系消去两个周期自由度（如 $y^2 = x^3 - x$ 上 $\omega_2 = i\omega_1,\; \eta_2 = -i\eta_1,\; \eta_1 = -\pi/\omega_1$），周期域坍缩为 $\overline{\mathbb{Q}}(\omega_1, \pi)$；周期猜想预言 $\operatorname{tr.deg}_{\mathbb{Q}} \mathbb{Q}(\omega_1, \pi) = 2$（已由 Chudnovsky 1977 严格证明！）。

</details>

---

## 8. 参考

- J. S. Milne, *Motives — Grothendieck's Dream*（在线讲义，重点阅读纯动机等价关系、Koszul 符号修正与动机伽罗瓦群章节）.
- P. Deligne & J. S. Milne, *Tannakian Categories*, in *Hodge Cycles, Motives, and Shimura Varieties*, Lecture Notes in Mathematics 900, Springer (1982), pp. 101–228（Tannakian 范畴、重构定理与主齐性空间的标准圣经）.
- U. Jannsen, *Motives, numerical equivalence, and semi-simplicity*, Inventiones Mathematicae 107 (1992), 447–452（短小精悍的 6 页神作：证明 $\mathcal{M}_\sim(k)$ 半单阿贝尔 $\iff \sim$ 为数值等价）.
- Y. André, *Une introduction aux motifs (motifs purs, motifs mixtes, périodes)*, Panoramas et Synthèses 17, SMF (2004)（第 3–7 章系统讲授闭链等价关系、Tannakian 理论、激励闭链与 Grothendieck 周期猜想）.
- J. Baez, *Motivating Motives*（*n*-Category Café 博客系列）与 *Post-Millennium Problem 3*（椭圆曲线四片动机分解与量子振幅类比的直观启发）.
