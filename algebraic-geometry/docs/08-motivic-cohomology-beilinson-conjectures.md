# 代数闭链、动机上同调与 Beilinson 猜想

> 路线图位置：代数几何 · 第三部分 · 第 8 章  
> 前置知识：[代数曲线、椭圆曲线与阿贝尔簇](./02-curves-elliptic-curves-abelian-varieties.md)、[概形与点函子入门](./03-schemes-and-functor-of-points.md)、[Weil 上同调与 $\ell$-进平展上同调导览](./06-weil-cohomology-and-etale-cohomology.md)、[Grothendieck 动机（Motives）入门](./07-grothendieck-motives.md)、[同调与上同调入门](../../topology/docs/03-homology-and-cohomology.md)、[代数数域与 Dedekind $\zeta$ 函数](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)  
> 学习目标：理解为何高维代数簇需要超越“有理点群”的算术不变量——动机上同调 $H^i_{\mathcal{M}}(X, \mathbb{Q}(n))$；掌握 Chow 群、代数 $K$-群与高阶 Chow 群的统一图像，亲手核对四个黄金特例（$\mathcal{O}_K^\times$、$\operatorname{Cl}(K)$、$E(\mathbb{Q})$ 与 Borel 定理 $K_{2m-1}(\mathbb{Z})$）；看懂 Betti–de Rham 比较、Hodge 滤过与 Deligne 周期（并以椭圆曲线周期矩阵完整验算）；理解实 Deligne 上同调与 Beilinson 调节子如何统一 Dirichlet 调节子 $R_K$ 与高度调节子 $R_E$；掌握 Tate 扭转把一切整数点 $s = n$ 归约到 $s = 0$ 的技巧，最终读懂 Beilinson 猜想及其向 Bloch–Kato 猜想的过渡。

---

## 1. 一句话总结

**动机上同调 $H^i_{\mathcal{M}}(X, \mathbb{Q}(n))$ 把数域的单位群 $\mathcal{O}_K^\times$、理想类群 $\operatorname{Cl}(K)$、椭圆曲线有理点群 $E(\mathbb{Q})$ 以及高阶代数 $K$-群统一起来，而 Beilinson 猜想断言：任意纯动机 $M$ 的 $L$-函数在 $s = 0$ 处的零点阶数由它决定，首项系数则等于“Deligne 周期 × 调节子行列式”——精确到一个尚待 Bloch–Kato 猜想钉死的非零有理数。**

---

## 2. 为什么一般代数簇没有“有理点群”？

在数论与算术几何中，解析类数公式和 BSD 猜想都给出了令人惊叹的“解析—算术字典”：

- **数域 $K$（0 维概形 $\operatorname{Spec} K$，或其 1 维整数模型 $\operatorname{Spec}\mathcal{O}_K$）**：$\zeta_K(s)$ 在 $s = 0$ 处的零点阶数是单位群的秩 $r_1 + r_2 - 1 = \operatorname{rank}\mathcal{O}_K^\times$，而首项系数里装着调节子 $R_K$、类数 $h_K = \lvert\operatorname{Cl}(K)\rvert$ 与单位根个数 $w_K$。
- **椭圆曲线 $E/\mathbb{Q}$（亏格 $g = 1$ 的光滑射影曲线）**：$L(E, s)$ 在中心 $s = 1$ 处的零点阶数是 Mordell–Weil 秩 $\operatorname{rank} E(\mathbb{Q})$，而首项系数里装着椭圆调节子 $R_E$、实周期 $\Omega_E$、挠群阶数 $\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert$ 与 $\lvert\text{Ш}(E/\mathbb{Q})\rvert$。

现在把目光移向更一般的光滑射影 $d$ 维簇 $X/\mathbb{Q}$：如果我们要猜想它的 Hasse–Weil $L$-函数 $L(H^k(X), s)$ 在整数点 $s = n$ 处的零点阶数，还能靠数“有理点群 $X(\mathbb{Q})$”吗？

**完全不行！** 原因有二：

1. **没有群结构**：除了阿贝尔簇（包括椭圆曲线）之外，一般代数簇上根本没有代数群律，集合 $X(\mathbb{Q})$ 既不能相加，也谈不上“秩”。
2. **有理点可能太少（甚至空）**：对亏格 $g \ge 2$ 的光滑射影曲线 $C/\mathbb{Q}$，**Faltings 定理**（1983）断言 $C(\mathbb{Q})$ 仅仅是**有限集**！但 $L(H^1(C), s) = L(\operatorname{Jac}(C), s)$ 在 $s = 1$ 处照样可以有高阶零点（由 Jacobian 簇 $\operatorname{Jac}(C)(\mathbb{Q})$ 的高秩控制）。再如高维曲面或 Calabi–Yau 三维流形，$H^2(X)$、$H^3(X)$ 里的算术信息根本不可能由零维点集 $X(\mathbb{Q})$ 单独编码。

换言之，$\mathcal{O}_K^\times$ 与 $E(\mathbb{Q})$ 只是某个更深层算术不变量在极低维、极特殊情形下的两张侧面肖像。我们需要一座能同时容纳点、曲线、高维子簇乃至抽象“符号”的统一大楼——**动机上同调（motivic cohomology）**。

---

## 3. Chow 群、代数 $K$-群与动机上同调

### 3.1 从“点”升级为“代数闭链”：Chow 群 $\mathrm{CH}^p(X)$

既然点不够用，最自然的推广是考虑 $X$ 上所有**余维数为 $p$ 的不可约闭子簇**（简称余维 $p$ 闭链）的整系数自由阿贝尔群 $\mathcal{Z}^p(X)$，并把可以通过一族有理函数连续“滑变”出来的边界（**有理等价**，即某个余维 $p - 1$ 子簇上的主除子 $\operatorname{div}(f)$）模去，得到**Chow 群**：

$$\mathrm{CH}^p(X) := \frac{\mathcal{Z}^p(X)}{\sim_{\mathrm{rat}}}.$$

就像拓扑同调把奇异链模去边界一样，我们可以进一步通过循环类映射 $\operatorname{cl}\colon \mathrm{CH}^p(X) \to H^{2p}(X)$，把其中映到 $0$ 的部分单独切出来，称为**上同调零伦（homologically trivial）Chow 群**：

$$\mathrm{CH}^p(X)^0 := \ker\!\left(\operatorname{cl}\colon \mathrm{CH}^p(X) \longrightarrow H^{2p}_B(X(\mathbb{C}), \mathbb{Q})\right).$$

立即检验两个最经典的特例：

- **$\mathrm{CH}^1(\operatorname{Spec}\mathcal{O}_K) \cong \operatorname{Cl}(K)$**：在 1 维正则概形 $\operatorname{Spec}\mathcal{O}_K$（见[第 3 章](./03-schemes-and-functor-of-points.md)）上，余维 $1$ 的闭点正好是非零素理想 $\mathfrak{p}$，而有理函数 $f \in K^\times$ 的除子 $\operatorname{div}(f) = \sum_{\mathfrak{p}} v_{\mathfrak{p}}(f)[\mathfrak{p}]$ 正好对应主分式理想 $(f)$。所以商群正是理想类群！
- **$\mathrm{CH}^1(E)^0 \cong E(\mathbb{Q})$**：在定义在 $\mathbb{Q}$ 上的椭圆曲线 $E$（选定原点 $O \in E(\mathbb{Q})$）上，余维 $1$ 闭链就是除子，故 $\mathrm{CH}^1(E) \cong \operatorname{Pic}(E)$。拓扑上 $H^2(E(\mathbb{C}), \mathbb{Q}) \cong \mathbb{Q}$ 由除子的总度数 $\deg$ 给出，因此 $\mathrm{CH}^1(E)^0 = \operatorname{Pic}^0(E)$ 是零度除子类群。映射 $P \mapsto [P] - [O]$ 给出了群同构 $E(\mathbb{Q}) \xrightarrow{\sim} \mathrm{CH}^1(E)^0$！（对任意亏格 $g$ 的曲线 $C$，同样有 $\mathrm{CH}^1(C)^0 \cong \operatorname{Jac}(C)(\mathbb{Q})$，彻底化解了“高亏格曲线没有群律”的困境！）

### 3.2 代数 $K$-理论与高阶 Chow 群的统一

光有 Chow 群还不够，因为它漏掉了 $\mathcal{O}_K^\times$ 这样“不是几何子簇、而是环上的单位”的对象。填补这块拼图的是 Quillen 的**代数 $K$-理论** $K_j(X)$（$j \ge 0$）：

- **$K_0(X)$**：$X$ 上代数向量丛（局部自由层）形式差构成的 Grothendieck 群；对正则概形它与 Chow 群的直和 $\bigoplus_p \mathrm{CH}^p(X)$ 在张量 $\mathbb{Q}$ 后同构。
- **$K_1(R) := \mathrm{GL}(R)^{\mathrm{ab}}$**：无限一般线性群的阿贝尔化；对域或整数环等常见环，行列式给出 $K_1(R) \cong R^\times$（在 $\mathbb{Z}$ 或 $\mathcal{O}_K$ 的情形就装进了**单位群**！）。
- **$K_2(R)$**：由 Steinberg 关系生成的符号群；例如对域 $F$，Matsumoto 定理断言 $K_2(F) \cong (F^\times \otimes_{\mathbb{Z}} F^\times) / \langle a \otimes (1 - a) \colon a \neq 0, 1 \rangle$，其元素写成 Steinberg 符号 $\{a, b\}$。
- **$K_j(X)$（$j \ge 3$）**：通过分类空间 $B\mathrm{GL}^+$ 或 $Q$-构造定义的更高阶同伦不变量，编码深层的算术纠缠。

代数 $K$-群本身太“臃肿”（把不同余维数/权重混在了一起）。在有理系数下，**Adams 算子** $\psi^k$（$k \ge 1$，来自向量丛的外幂运算 $\lambda^j$，作用在直线丛 $L$ 上就是 $\psi^k([L]) = [L^{\otimes k}]$）把每个 $K_j(X) \otimes \mathbb{Q}$ 拆成干净的特征空间：

$$K_j(X) \otimes \mathbb{Q} = \bigoplus_{n \ge 0} K_j(X)^{(n)}_{\mathbb{Q}}, \qquad K_j(X)^{(n)}_{\mathbb{Q}} := \left\{\alpha \in K_j(X)\otimes\mathbb{Q} \colon \psi^k(\alpha) = k^n \alpha\ \forall k \ge 1\right\}.$$

另一方面，Bloch（1986）构造了带 $j$ 个代数单纯形坐标的**高阶 Chow 群** $\mathrm{CH}^n(X, j)$（当 $j = 0$ 时退化为经典 $\mathrm{CH}^n(X)$）。Beilinson、Bloch 与 Voevodsky 的工作揭示，这三套看似迥异的构造其实是**同一套双分次上同调理论——动机上同调 $H^i_{\mathcal{M}}(X, \mathbb{Q}(n))$**：

$$\boxed{\;H^i_{\mathcal{M}}(X, \mathbb{Q}(n)) \cong K_{2n-i}(X)^{(n)}_{\mathbb{Q}} \cong \mathrm{CH}^n(X, 2n-i) \otimes \mathbb{Q}\;}$$

（对于 $\mathbb{Q}$ 上光滑射影簇 $X$，要谈论 $L$-函数的特殊值而不引入多余的非紧分支，通常要求闭链“整延拓”到 $\mathbb{Z}$ 上的正则正规模型 $\mathcal{X}$——即取 $H^i_{\mathcal{M}}(\mathcal{X}, \mathbb{Q}(n))$，常简记作 $H^i_{\mathcal{M}}(X_{\mathbb{Z}}, \mathbb{Q}(n))$ 或 $H^i_f(M)$。）

> **注记**：把双指标 $(i, n)$ 看成“普通上同调的次数 $i$ + Tate 扭转的权重 $n$”。当 $i = 2n$ 时，$2n - i = 0$，公式自动退化为 $H^{2n}_{\mathcal{M}}(X, \mathbb{Q}(n)) \cong \mathrm{CH}^n(X) \otimes \mathbb{Q}$——完全符合“余维 $n$ 闭链住在 $H^{2n}(X)$ 里”的几何直觉！

### 3.3 四个黄金特例：彻底给动机上同调祛魅

用上式把四个最著名的算术群算出来，抽象符号立刻变得血肉丰满：

1. **单位群**：取 $X = \operatorname{Spec}\mathcal{O}_K$，$i = 1, n = 1$（则 $2n - i = 1$）。由于 $\psi^k$ 在 $K_1(\mathcal{O}_K) = \mathcal{O}_K^\times$ 上表现为 $k$ 次幂（即加性记法下乘 $k^1$），整个群都落在权重 $n = 1$ 里：

$$H^1_{\mathcal{M}}(\operatorname{Spec}\mathcal{O}_K, \mathbb{Q}(1)) \cong K_1(\mathcal{O}_K)^{(1)}_{\mathbb{Q}} \cong \mathcal{O}_K^\times \otimes \mathbb{Q}.$$

   由 Dirichlet 单位定理，其维数是 **$r_1 + r_2 - 1$**——恰好等于 $\zeta_K(s)$ 在 **$s = 0$** 处的零点阶数！（见[数论第 4 章](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)第 6.1 节。）

2. **理想类群**：仍取 $X = \operatorname{Spec}\mathcal{O}_K$，但取 $i = 2, n = 1$（则 $2n - i = 0$）：

$$H^2_{\mathcal{M}}(\operatorname{Spec}\mathcal{O}_K, \mathbb{Q}(1)) \cong \mathrm{CH}^1(\operatorname{Spec}\mathcal{O}_K) \otimes \mathbb{Q} \cong \operatorname{Cl}(K) \otimes \mathbb{Q} = 0.$$

   因为理想类群 $\operatorname{Cl}(K)$ 是**有限群**，一旦张量 $\mathbb{Q}$ 就彻底消亡！这也预告了：只看 $\mathbb{Q}$-维数的 Beilinson 猜想“看不见”类数 $h_K$（它藏在整结构里，必须等 Bloch–Kato 猜想才能还原）。

3. **椭圆曲线 Mordell–Weil 群**：取 $X = E$（$\mathbb{Q}$ 上光滑射影椭圆曲线），$i = 2, n = 1$（则 $2n - i = 0$）：

$$H^2_{\mathcal{M}}(E, \mathbb{Q}(1)) \cong \mathrm{CH}^1(E) \otimes \mathbb{Q} \supset \mathrm{CH}^1(E)^0 \otimes \mathbb{Q} \cong E(\mathbb{Q}) \otimes \mathbb{Q}.$$

   商去来自 $H^2(E)$ 的度数 $1$ 方向后，余下的零伦部分维数正是椭圆曲线的**秩 $r = \operatorname{rank} E(\mathbb{Q})$**——恰好是 BSD 猜想断言的 $\operatorname{ord}_{s=1} L(E, s)$！

4. **Borel 定理与高阶 $K$-群 $K_{2m-1}(\mathbb{Z})$**：取 $X = \operatorname{Spec}\mathbb{Z}$，$i = 1, n = m$（$m \ge 2$，则 $2n - i = 2m - 1$）：

$$H^1_{\mathcal{M}}(\operatorname{Spec}\mathbb{Z}, \mathbb{Q}(m)) \cong K_{2m-1}(\mathbb{Z}) \otimes \mathbb{Q} \cong \begin{cases} \mathbb{Q}, & m \ge 3 \text{ 为奇数（} 2m - 1 = 5, 9, 13, \dots \text{）}, \\ 0, & m \ge 2 \text{ 为偶数（} 2m - 1 = 3, 7, 11, \dots \text{）}. \end{cases}$$

   **务必核对这个经典的奇偶性与下标！** 用 $\zeta(s)$ 在整数点 $s = 1 - m$ 处的零点阶数做交叉核验：
   - 当 $m = 2, 4, 6, \dots$（偶数）时，$2m - 1 \equiv 3 \pmod 4$（例如 $K_3(\mathbb{Z}) \cong \mathbb{Z}/48\mathbb{Z}$ 是**有限挠群**！），张量 $\mathbb{Q}$ 维数为 $0$；而 $1 - m = -1, -3, -5, \dots$ 处 $\zeta(-1) = -\frac{1}{12} \neq 0$、$\zeta(-3) = \frac{1}{120} \neq 0$，**零点阶数恰好是 $0$！**
   - 当 $m = 3, 5, 7, \dots$（奇数）时，$2m - 1 \equiv 1 \pmod 4$（即 $K_5(\mathbb{Z}), K_9(\mathbb{Z}), K_{13}(\mathbb{Z}), \dots$ 的自由秩全为 $1$！），张量 $\mathbb{Q}$ 维数为 $1$；而 $1 - m = -2, -4, -6, \dots$ 正是 $\zeta(s)$ 的**一阶平凡零点**，**零点阶数恰好是 $1$！**

   更惊人的是，把 $\zeta(s)$ 的函数方程 $\Lambda(s) = \Lambda(1-s)$ 放在 $s = 1 - m$（$m \ge 3$ 奇数）处展开（用 Legendre 倍元公式），得到：

$$\zeta'(1 - m) = (-1)^{(m-1)/2} \frac{(m - 1)!}{2\,(2\pi)^{m-1}}\,\zeta(m).$$

   （以 $m = 3$ 核验：$\zeta'(-2) = -\frac{\zeta(3)}{4\pi^2} \lt 0$，与 $\zeta(-1) = -\frac{1}{12} \lt 0 \lt \frac{1}{120} = \zeta(-3)$ 的斜率符号分毫不差！）Borel 证明了 $K_{2m-1}(\mathbb{Z})/\mathrm{tors}$ 的体积调节子正是 **$\zeta(m)/\pi^{m-1}$**（相差一个非零有理数），精确捕捉了奇整数处 $\zeta(3), \zeta(5), \dots$ 相对于 $\pi^m$ 的非有理部分！

| 双指标 $(i, n)$ | 簇/概形 $X$ | 动机上同调 $H^i_{\mathcal{M}}(X, \mathbb{Q}(n))$ | $\mathbb{Q}$-维数 | 对应的 $L$-函数值 / 阶数 |
| :--- | :--- | :--- | :--- | :--- |
| $(1, 1)$ | $\operatorname{Spec}\mathcal{O}_K$ | $\mathcal{O}_K^\times \otimes \mathbb{Q}$ | $r_1 + r_2 - 1$ | $\operatorname{ord}_{s=0}\zeta_K(s) = r_1 + r_2 - 1$ |
| $(2, 1)$ | $\operatorname{Spec}\mathcal{O}_K$ | $\operatorname{Cl}(K) \otimes \mathbb{Q} = 0$ | $0$ | 有限挠信息（留待 Bloch–Kato） |
| $(2, 1)$ | 椭圆曲线 $E/\mathbb{Q}$ | 零伦部分 $E(\mathbb{Q}) \otimes \mathbb{Q}$ | $\operatorname{rank} E(\mathbb{Q})$ | $\operatorname{ord}_{s=1} L(E, s) = r$（BSD） |
| $(1, m)$（$m \ge 3$ 奇） | $\operatorname{Spec}\mathbb{Z}$ | $K_{2m-1}(\mathbb{Z}) \otimes \mathbb{Q} \cong \mathbb{Q}$ | $1$ | $\operatorname{ord}_{s=1-m}\zeta(s) = 1$（Borel） |
| $(1, m)$（$m \ge 2$ 偶） | $\operatorname{Spec}\mathbb{Z}$ | $K_{2m-1}(\mathbb{Z}) \otimes \mathbb{Q} = 0$ | $0$ | $\zeta(1-m) = -B_m/m \neq 0$ |

---

## 4. Betti–de Rham 比较、Hodge 滤过与 Deligne 周期

现在转向等式的解析一侧：那些神秘的 $\pi$、$2\pi i$ 和椭圆积分周期 $\Omega_E$ 是从哪里冒出来的？

答案藏在**两套有理向量空间之间的复比较同构**里！对于 $\mathbb{Q}$ 上光滑射影簇 $X$，我们在[第 6–7 章](./07-grothendieck-motives.md)见过两套纯 $\mathbb{Q}$ 系数的上同调：

- **Betti（拓扑奇异）上同调** $H^k_B(X(\mathbb{C}), \mathbb{Q})$：来自复流形 $X(\mathbb{C})$ 的拓扑回路/洞（见[拓扑学第 3 章](../../topology/docs/03-homology-and-cohomology.md)）；
- **代数 de Rham 上同调** $H^k_{\mathrm{dR}}(X/\mathbb{Q})$：纯代数地由 $\mathbb{Q}$ 上有理微分形式（超上同调）定义。

在 $\mathbb{Q}$ 上它们互不相干，但一旦扩标到 $\mathbb{C}$，de Rham 定理（把代数微分形式沿拓扑闭链**做积分**）给出规范的**周期比较同构**：

$$\boxed{\;\operatorname{comp}_{B,\mathrm{dR}}\colon H^k_{\mathrm{dR}}(X/\mathbb{Q}) \otimes_{\mathbb{Q}} \mathbb{C} \xrightarrow{\;\sim\;} H^k_B(X(\mathbb{C}), \mathbb{Q}) \otimes_{\mathbb{Q}} \mathbb{C}\;}$$

如果分别在这两套 $\mathbb{Q}$-向量空间里各自选一组有理基，这个同构写成的矩阵的元素就是**周期（periods）**——形如 $\int_{\gamma} \omega$ 的复数！最基本的例子是圆周/射影直线去掉两点 $\mathbb{G}_m = \mathbb{P}^1 \setminus \{0, \infty\}$：代数微分 $\frac{\mathrm{d}z}{z}$ 沿单位圆周 $S^1$ 积分，吐出整个数论最基础的周期 **$2\pi i = \oint_{S^1} \frac{\mathrm{d}z}{z}$**！

### 4.1 亲手算椭圆曲线的周期矩阵与实周期 $\Omega_E^+$

取 $\mathbb{Q}$ 上的椭圆曲线 $E\colon y^2 = x^3 + ax + b$（$a, b \in \mathbb{Q}$）。它的两套 $2$ 维上同调有极其具体的基：
- 代数 de Rham 基：第一类全纯微分 $\omega = \frac{\mathrm{d}x}{y}$ 与第二类微分 $\eta = \frac{x\,\mathrm{d}x}{y}$（在无穷远点留数为 $0$）；
- 拓扑同调基：环面 $E(\mathbb{C}) \cong \mathbb{C}/\Lambda$ 上的两条生成回路 $\gamma_+, \gamma_-$，分别取复共轭 $F_\infty(x,y) = (\bar{x},\bar{y})$ 的 $+1$ 与 $-1$ 特征方向（即实回路满足 $F_\infty \gamma_+ = \gamma_+$，纯虚回路满足 $F_\infty \gamma_- = -\gamma_-$）。

积分给出 $2 \times 2$ 周期矩阵（其中 $\omega_+, \eta_+ \in \mathbb{R}$，$\omega_-, \eta_- \in i\mathbb{R}$）：

$$\mathbf{P} = \begin{pmatrix} \int_{\gamma_+} \omega & \int_{\gamma_+} \eta \\[6pt] \int_{\gamma_-} \omega & \int_{\gamma_-} \eta \end{pmatrix} = \begin{pmatrix} \omega_+ & \eta_+ \\[6pt] \omega_- & \eta_- \end{pmatrix}.$$

由经典的 **Legendre 关系**，行列式就是 $\bigwedge^2 H^1(E) \cong H^2(E) \cong \mathbf{1}(-1)$ 的周期：

$$\det\mathbf{P} = \omega_+ \eta_- - \omega_- \eta_+ = \pm 2\pi i.$$

### 4.2 Hodge 滤过与 Deligne 周期 $c_B(M)$

de Rham 上同调还自带一个递降的代数子空间序列——**Hodge 滤过** $F^\bullet H^k_{\mathrm{dR}}(X/\mathbb{Q})$：

$$H^k_{\mathrm{dR}}(X/\mathbb{Q}) = F^0 \supseteq F^1 \supseteq \cdots \supseteq F^k \supseteq F^{k+1} = 0,$$

直觉上，$F^p$ 由“至少含 $p$ 个全纯因子 $\mathrm{d}z_j$”的微分形式组成。在复化后，它与 Hodge 分解 $H^k(X(\mathbb{C}), \mathbb{C}) = \bigoplus_{p+q=k} H^{p,q}(X)$ 对应：$F^p = \bigoplus_{r \ge p} H^{r, k-r}$。

> **注记（预告 Post-Millennium Problem 3）**：在 $H^{2p}_B(X(\mathbb{C}), \mathbb{Q})$ 里，恰好同时落在 $H^{p,p}(X)$ 中的类称为**Hodge 类**。代数闭链的循环类总是 Hodge 类；反过来“是否每一个有理 Hodge 类都是代数闭链的有理线性组合”——即映射 $\mathrm{CH}^p(X)\otimes\mathbb{Q} \to H^{2p}_B(X(\mathbb{C}), \mathbb{Q}) \cap H^{p,p}(X)$ 是否满射——正是著名的 **Hodge 猜想**！它也决定了哪些上同调碎片能真正成为 Grothendieck 动机。

对于定义在 $\mathbb{Q}$ 上的纯动机 $M$，把 Betti 上同调按复共轭 $F_\infty$ 拆成 $H_B(M) = H_B(M)^+ \oplus H_B(M)^-$。当 $M$ 是**临界（critical）**的（即存在半空间商与 $H_B(M)^+$ 维数相等），周期比较诱导了一个复同构：

$$\alpha_M\colon H_B(M)^+ \otimes_{\mathbb{Q}} \mathbb{C} \xrightarrow{\;\sim\;} \big(H_{\mathrm{dR}}(M) / F^0 H_{\mathrm{dR}}(M)\big) \otimes_{\mathbb{Q}} \mathbb{C}.$$

在两端各自取一组 $\mathbb{Q}$-有理基后，这个映射的**行列式**（仅定义到 $\mathbb{Q}^\times$ 意义下！）就是 **Deligne 周期 $c^+(M) \in \mathbb{C}^\times / \mathbb{Q}^\times$**！

**用椭圆曲线 $M = h^1(E)(1)$ 亲手验证一次！**
- $H^1_{\mathrm{dR}}(E)$ 的 Hodge 类型是 $(1,0)$ 与 $(0,1)$，故 $F^1 = \mathbb{Q}\omega$；
- Tate 扭转 $(1)$ 把 Hodge 指标各减 $1$（见第 6 节），类型变为 $(0,-1)$ 与 $(-1,0)$，故 $F^0 H_{\mathrm{dR}}(M) = F^1 H^1_{\mathrm{dR}}(E) = \mathbb{Q}\omega$，商空间 $H_{\mathrm{dR}}(M)/F^0$ 是 $1$ 维空间 $\mathbb{Q}[\eta]$；
- 扭转 $(1)$ 同时把 Betti 实现乘上 $(2\pi i)$，因为 $2\pi i$ 在 $F_\infty$ 下变号，所以 $H_B(M)^+ = (2\pi i)\, H^1_B(E)^-$！
- 取 $H^1_B(E)^-$ 的对偶基元 $\alpha^-$（即 $\int_{\gamma_+}\alpha^- = 0$、$\int_{\gamma_-}\alpha^- = 1$），解 $\alpha^- = a\omega + b\eta$ 的线性方程组，由 Cramer 法则得 $\eta$-分量 $b = \frac{\omega_+}{\omega_+\eta_- - \omega_-\eta_+} = \frac{\omega_+}{\pm 2\pi i}$。
- 乘上 Tate 扭转的 $(2\pi i)$，**$2\pi i$ 神奇地对消了**：

$$c^+\!\left(h^1(E)(1)\right) \equiv (2\pi i) \cdot \frac{\omega_+}{\pm 2\pi i} \equiv \omega_+ = \int_{\gamma_+} \frac{\mathrm{d}x}{y} = \Omega_E^+ \pmod{\mathbb{Q}^\times}!$$

这就是为什么 BSD 猜想里出现的周期恰好是干净的**实周期 $\Omega_E$**（相差最多一个连通分支数因子 $2$），不带任何多余的 $2\pi i$！（而对一般的非临界动机，把 $H_B(M)^+$ 与 $H_{\mathrm{dR}}(M)/F^0$ 的维数差留给 Deligne 上同调来填补，同样得到对应的 Deligne 周期 $c_B(M)$。）

---

## 5. Deligne 上同调与 Beilinson 调节子

对于一般的数域单位群 $\mathcal{O}_K^\times$，我们怎么定义它的调节子 $R_K$？靠 **Dirichlet 对数映射**：

$$u \longmapsto \left(\ln\lvert\sigma_1(u)\rvert, \dots, \ln\lvert\sigma_{r_1}(u)\rvert,\; 2\ln\lvert\tau_1(u)\rvert, \dots, 2\ln\lvert\tau_{r_2}(u)\rvert\right) \in \mathbb{R}^{r_1+r_2},$$

然后测量像格点在迹零超平面中的余体积！Beilinson 的神来之笔是：**把 Dirichlet 对数映射推广成任何光滑射影簇 $X$ 上的“动机上同调 $\to$ 实 Deligne 上同调”的规范映射！**

### 5.1 实 Deligne 上同调 $H^i_{\mathcal{D}}(X_{\mathbb{R}}, \mathbb{R}(n))$

在实簇 $X_{\mathbb{R}}$ 上，我们把 Betti 上同调中的实系数扭转记为 $\mathbb{R}(n) := (2\pi i)^n \mathbb{R} \subset \mathbb{C}$。**实 Deligne 上同调** $H^i_{\mathcal{D}}(X_{\mathbb{R}}, \mathbb{R}(n))$ 是把 Betti 信息 $\mathbb{R}(n)$ 与代数 Hodge 滤过 $F^n$ 缝合在一起的超上同调（用映射锥 $\operatorname{Cone}(\mathbb{R}(n) \oplus F^n\Omega^\bullet \to \Omega^\bullet)[-1]$ 取 de Rham 共轭 $F_{\mathrm{dR}}$-不变量定义）。

在 $i \lt 2n$ 且 $X$ 光滑射影（或对 $X = \operatorname{Spec} K$）的情形下，它退化成一个极其透明的实商空间：

$$\boxed{\;H^i_{\mathcal{D}}(X_{\mathbb{R}}, \mathbb{R}(n)) \cong \left(\frac{H^{i-1}_B(X(\mathbb{C}), \mathbb{C})}{H^{i-1}_B(X(\mathbb{C}), \mathbb{R}(n)) + F^n H^{i-1}_{\mathrm{dR}}(X_{\mathbb{C}})}\right)^{F_{\mathrm{dR}} = +1}\;}$$

拿 $X = \operatorname{Spec}\mathbb{R}$、$i = 1$、$n = m \ge 1$ 亲手算一遍（此时 $H^0_B(\mathrm{pt}, \mathbb{C}) = \mathbb{C}$，$F^m = 0$，$F_{\mathrm{dR}}$ 就是普通复共轭 $c\colon z \mapsto \bar{z}$）：

- **当 $m$ 为奇数**（$m = 1, 3, 5, \dots$）：$\mathbb{R}(m) = (2\pi i)^m \mathbb{R} = i\mathbb{R}$，故 $\mathbb{C}/\mathbb{R}(m) \cong \mathbb{R}$，复共轭在实部上作用为 $+1$，于是 $H^1_{\mathcal{D}}(\operatorname{Spec}\mathbb{R}, \mathbb{R}(m)) \cong \mathbb{R}$（**1 维！**）。
- **当 $m$ 为偶数**（$m = 2, 4, 6, \dots$）：$\mathbb{R}(m) = (2\pi i)^m \mathbb{R} = \mathbb{R}$，故 $\mathbb{C}/\mathbb{R}(m) \cong i\mathbb{R}$，复共轭在虚部上作用为 $-1$，于是 $H^1_{\mathcal{D}}(\operatorname{Spec}\mathbb{R}, \mathbb{R}(m)) = 0$（**0 维！**）。

（而对 $X = \operatorname{Spec}\mathbb{C}$，$F_{\mathrm{dR}}$ 交换一对共轭点并取共轭，不变量对所有 $m \ge 1$ 都是 $1$ 维 $\mathbb{R}$！）因此对任意数域 $K$（$r_1$ 个实嵌入，$r_2$ 对复嵌入）：

$$\dim_{\mathbb{R}} H^1_{\mathcal{D}}(\operatorname{Spec} K_{\mathbb{R}}, \mathbb{R}(m)) = \begin{cases} r_1 + r_2, & m \ge 1 \text{ 为奇数}, \\ r_2, & m \ge 2 \text{ 为偶数}. \end{cases}$$

对比[数论第 4 章](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)第 6.1 节算出的 $\zeta_K(s)$ 在 $s = 1 - m$ 处的平凡零点阶数——**连每一个 $r_1$、$r_2$ 都严丝合缝！**

### 5.2 Beilinson 调节子映射

Beilinson 构造了一个从动机上同调到实 Deligne 上同调的规范线性映射，称为**Beilinson 调节子（regulator）**：

$$\boxed{\;r_{\mathcal{D}}\colon H^i_{\mathcal{M}}(X_{\mathbb{Z}}, \mathbb{Q}(n)) \longrightarrow H^i_{\mathcal{D}}(X_{\mathbb{R}}, \mathbb{R}(n))\;}$$

同时，实 Deligne 上同调上携带一个由 Betti 上同调 $\mathbb{Q}$-结构与代数 de Rham $\mathbb{Q}$-结构（及 Poincaré 对偶）共同拼出的规范 **$\mathbb{Q}$-结构**（行列式线）。当 $r_{\mathcal{D}} \otimes \mathbb{R}$ 成为同构（或双射到去掉极点贡献后的空间）时，比较“动机 $\mathbb{Q}$-基在 $r_{\mathcal{D}}$ 下的像”与“Deligne 有理基”的体积比，就得到了定义到 $\mathbb{Q}^\times$ 意义下的**Beilinson 调节子行列式 $R_{\mathcal{D}}$**！

对照两个最熟悉的例子：

| 对象 | 动机群（定义域） | 调节子配对 / 映射 | 输出的不变量 |
| :--- | :--- | :--- | :--- |
| 数域 $K$（$s = 0$） | $H^1_{\mathcal{M}}(\mathcal{O}_K, \mathbb{Q}(1)) = \mathcal{O}_K^\times \otimes \mathbb{Q}$ | Dirichlet 对数映射 $u \mapsto (\ln\lvert\sigma(u)\rvert)$ | 经典调节子 $R_K$ |
| $\operatorname{Spec}\mathbb{Z}$（$s = 1 - m$，$m$ 奇） | $H^1_{\mathcal{M}}(\mathbb{Z}, \mathbb{Q}(m)) = K_{2m-1}(\mathbb{Z}) \otimes \mathbb{Q}$ | Borel / Beilinson 调节子 $r_{\mathcal{D}}$ | $\equiv \zeta(m)/\pi^{m-1} \pmod{\mathbb{Q}^\times}$ |
| 椭圆曲线 $E$（中心 $s = 1$） | $\mathrm{CH}^1(E)^0 \otimes \mathbb{Q} \cong E(\mathbb{Q}) \otimes \mathbb{Q}$ | Néron–Tate 高度配对 $\langle P_i, P_j \rangle_{\mathrm{NT}}$ | 椭圆调节子 $R_E = \det(\langle P_i, P_j\rangle_{\mathrm{NT}})$ |

> **注记（一处极其重要的技术区分）**：对椭圆曲线 $E$ 的中心点 $s = 1$（即动机 $M = h^1(E)(1)$ 在 $s = 0$），$H^1_{\mathcal{D}}$ 并不容纳 $\mathrm{CH}^1(E)^0 \otimes \mathbb{Q}$——因为它的维数为 $0$！在中心权重 $w(M) = -1$ 处，取代 Deligne 调节子的是 **Beilinson–Bloch 高度配对** $\mathrm{CH}^p(X)^0 \times \mathrm{CH}^{d+1-p}(X)^0 \to \mathbb{R}$（由所有阿基米德与非阿基米德局部高度之和给出）。在 $E$ 上它精确退化为经典的 Néron–Tate 典范高度配对！

---

## 6. Tate 扭转：如何把所有整数点 $s = n$ 归约到 $s = 0$

读者在翻阅 Guido Kings（2003）的综述 *The Bloch–Kato conjecture on special values of L-functions* 或 John Baez 关于 *Post-Millennium Problem 2* 的讨论时，常会看到一句话：

> “研究 $L$-函数在所有整数 $s = n$ 处的特殊值，只需要研究 **$s = 0$** 即可，因为其他 $s = n$ 都能归约到它。”

原理就写在[第 7 章](./07-grothendieck-motives.md)的 **Tate 扭转**公式里！回忆 Lefschetz 动机 $\mathbb{L} = \mathbf{1}(-1)$ 满足 $L(M(-1), s) = L(M, s - 1)$。取其对偶 $\mathbf{1}(1) = \mathbb{L}^{\vee}$，就有：

$$\boxed{\;L(M(n), s) = L(M, s + n) \qquad (\forall n \in \mathbb{Z})\;}$$

把 $s$ 换成 $0$：

$$L\!\left(h^k(X)(n),\; s\right) = L\!\left(h^k(X),\; s + n\right) \implies \text{在 } s = 0 \text{ 处考察 } M := h^k(X)(n) \;\Longleftrightarrow\; \text{在 } s = n \text{ 处考察 } L(H^k(X), s)!$$

与此同时，Tate 扭转 $M = h^k(X)(n)$ 会同步平移所有配套结构，确保一切指标严丝合缝：
- **权重**：从 $k$ 变为 $w(M) = k - 2n$；
- **临界线**：从 $\mathrm{Re}(s) = \frac{k+1}{2}$ 移到 $\mathrm{Re}(s) = \frac{k+1}{2} - n = \frac{w(M)+1}{2}$；
- **Hodge 类型**：每个 $(p, q)$ 移到 $(p - n, q - n)$；
- **Betti 实现**：乘上 $(2\pi i)^n$（改变 $F_\infty$ 的奇偶符号 $(-1)^n$）；
- **对偶 Tate 扭转**：$M^{\vee}(1) = h^k(X)^\vee(1 - n)$（由 Poincaré 对偶 $h^k(X)^\vee \cong h^{2d-k}(X)(d)$，它仍是一个几何纯动机！）。

用这张归约表感受它的威力：

| 经典特殊值问题 | 原动机与求值点 | 归约后的动机 $M$（统一在 $s = 0$） | 权重 $w(M)$ | $M^\vee(1)$ |
| :--- | :--- | :--- | :--- | :--- |
| $\zeta_K(s)$ 在 $s = 0$ | $\mathbf{1}_K$ 在 $s = 0$ | $\mathbf{1}_K$ | $0$ | $\mathbf{1}_K(1)$ |
| $\zeta_K(s)$ 的留数（$s = 1$） | $\mathbf{1}_K$ 在 $s = 1$ | $\mathbf{1}_K(1)$ | $-2$ | $\mathbf{1}_K$ |
| $\zeta(s)$ 在 $s = 1 - m$（$m \ge 2$） | $\mathbf{1}$ 在 $s = 1 - m$ | $\mathbf{1}(1 - m)$ | $2m - 2$ | $\mathbf{1}(m)$ |
| $\zeta(s)$ 在 $s = m$（$m \ge 3$ 奇） | $\mathbf{1}$ 在 $s = m$ | $\mathbf{1}(m)$ | $-2m$ | $\mathbf{1}(1 - m)$ |
| $L(E, s)$ 在中心 $s = 1$（BSD） | $h^1(E)$ 在 $s = 1$ | $h^1(E)(1)$ | $-1$ | $h^1(E)(1)$（自对偶！） |

看最后一行：**BSD 猜想里的 $M = h^1(E)(1)$ 满足 $M^\vee(1) \cong M$，权重正好是 $-1$，临界线恰好是 $\mathrm{Re}(s) = \frac{-1+1}{2} = 0$！**

---

## 7. Beilinson 猜想与迈向 Bloch–Kato 猜想

现在所有积木全部就位。设 $M$ 是 $\mathbb{Q}$ 上的纯动机（典型地 $M = h^k(X)(n)$），记 $L^*(M, 0)$ 为 $L(M, s)$ 在 $s = 0$ 处的泰勒/洛朗展开**首项系数**：

$$L^*(M, 0) := \lim_{s \to 0} s^{-r(M)}\, L(M, s), \qquad r(M) := \operatorname{ord}_{s=0} L(M, s).$$

### 7.1 Beilinson 猜想的统一表述（精确到 $\mathbb{Q}^\times$）

记 $H^i_f(M^\vee(1))$ 为落在整模型（或具有良好约化条件）里的动机上同调 $H^i_{\mathcal{M}}(M^\vee(1)_{\mathbb{Z}})$（对于 $M = h^k(X)(n)$，即 $H^{2d-k+i}_{\mathcal{M}}(\mathcal{X}, \mathbb{Q}(d + 1 - n))$，并按中心权重条件对 $i = 1$ 取零伦部分）。

**Beilinson 猜想（非临界与中心情形的统一纲领）**：

1. **零点阶数**：在 $s = 0$ 处（假设 $w(M) \ge -1$，或以函数方程转至 $M^\vee(1)$），$L$-函数的零点/极点阶数由动机上同调的维数给出：

$$\boxed{\;\operatorname{ord}_{s=0} L(M, s) = \dim_{\mathbb{Q}} H^1_f\!\left(M^\vee(1)\right) - \dim_{\mathbb{Q}} H^0_f\!\left(M^\vee(1)\right)\;}$$

   （注：严格地，当 $M = \mathbf{1}_K$ 在 $s = 0$ 处时，零点阶数为 $r_1 + r_2 - 1 = \dim H^1_f(\mathbf{1}_K(1)) - 0$；当 $M = \mathbf{1}_K(1)$ 对应 $\zeta_K(s)$ 在 $s = 1$ 处时，为 $0 - 1 = -1$，精确命中**简单极点**！当 $M = h^1(E)(1)$ 对应 $L(E, s)$ 在 $s = 1$ 处时，为 $\dim E(\mathbb{Q})\otimes\mathbb{Q} - 0 = r$，精确命中 **BSD 猜想的秩**！当 $M = \mathbf{1}(1 - m)$ 对应 $\zeta(s)$ 在 $s = 1 - m$ 处时，为 $\dim K_{2m-1}(\mathbb{Z})\otimes\mathbb{Q}$，精确命中 **Borel 定理**！）

2. **首项系数（精确到 $\mathbb{Q}^\times$）**：调节子映射（或中心权重 $w(M) = -1$ 时的 Beilinson–Bloch 高度配对）诱导同构，且 $L$-函数的首项系数满足：

$$\boxed{\;L^*(M, 0) \equiv c_B(M) \cdot R_{\mathcal{D}}(M) \pmod{\mathbb{Q}^\times}\;}$$

   其中 $c_B(M)$ 是来自 Betti–de Rham 比较与 Hodge 滤过的 **Deligne 周期**，$R_{\mathcal{D}}(M)$ 是 **Beilinson 调节子行列式**（中心情形为高度配对行列式 $R_E$）。

拿已知定理立即检验公式 (2)：

- **$K$ 为任意数域，$M = \mathbf{1}_K$（$s = 0$）**：解析类数公式经函数方程化简为下式（例如 $K = \mathbb{Q}$ 时 $\zeta(0) = -\frac{1}{2} \equiv 1 \pmod{\mathbb{Q}^\times}$；$K = \mathbb{Q}(\sqrt{5})$ 时 $\zeta_K'(0) = -\frac{1}{2}\ln\frac{1+\sqrt{5}}{2} \equiv R_K \pmod{\mathbb{Q}^\times}$）：

$$\zeta_K^*(0) = -\frac{h_K}{w_K} \cdot R_K \equiv R_K \pmod{\mathbb{Q}^\times}!$$

- **$\zeta(s)$ 在负偶数 $s = 1 - m$（$m \ge 3$ 奇数）**：$\zeta'(1-m) = (-1)^{(m-1)/2} \frac{(m-1)!}{2(2\pi)^{m-1}} \zeta(m) \equiv R_{\mathrm{Borel}} \pmod{\mathbb{Q}^\times}$。
- **$\zeta(s)$ 在正偶数 $s = 2k$（临界点，$M = \mathbf{1}(2k)$，无调节子）**：Euler 公式给出 $\zeta(2k) = -\frac{(2\pi i)^{2k} B_{2k}}{2\,(2k)!} \equiv (2\pi i)^{2k} = c^+(\mathbf{1}(2k)) \pmod{\mathbb{Q}^\times}$！

### 7.2 Beilinson 猜想还欠缺哪最后一步？

Beilinson 猜想已经把无理数/超越数部分（$\pi$、$\Omega_E$、$R_K$、$R_E$、$\zeta(3)$）全部解释透彻了，但它故意忽略了一个神秘的**非零有理因子** $q \in \mathbb{Q}^\times$：

- 在 $\zeta(0) = -\frac{1}{2}$ 里，它丢掉了 **$\frac{1}{2}$**；
- 在 $\zeta_K^*(0) = -\frac{h_K}{w_K} R_K$ 里，它丢掉了 **类数 $h_K$ 与单位根个数 $w_K$**；
- 在 $\zeta(2) = \frac{1}{6} \cdot \pi^2$ 里，它丢掉了 **$\frac{1}{6}$**；
- 在 BSD 猜想（下式）里，它丢掉了最令人牵挂的算术精华——**Tate–Shafarevich 群阶数 $\lvert\text{Ш}(E/\mathbb{Q})\rvert$、Tamagawa 数 $\prod_p c_p$ 与挠群阶数的平方 $\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert^2$**：

$$L^*(E, 1) = \frac{\lvert\text{Ш}(E/\mathbb{Q})\rvert \cdot \prod_p c_p \cdot \Omega_E \cdot R_E}{\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert^2}$$

为了把 Beilinson 的 $\bmod\,\mathbb{Q}^\times$ 升级成精确的 $=$ 等式，必须走出 $\mathbb{R}$、进入每一个素数 $p$ 的 **$p$-进世界**，用 $\ell$-进平展上同调的**整结构**和 Tamagawa 测度去逐素数锁定那个有理数的 $p$-进赋值——这正是接下来 [数论第 10 章（BSD 猜想）](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md) 与 [第 11 章（Bloch–Kato Tamagawa 数猜想）](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md) 的主舞台！

---

## 8. 小结

1. **高维算术群的需求**：Faltings 定理说明高亏格曲线仅有有限多个有理点，一般簇无群结构；必须以代数闭链与 $K$-群构造的**动机上同调** $H^i_{\mathcal{M}}(X, \mathbb{Q}(n)) \cong K_{2n-i}(X)^{(n)}_{\mathbb{Q}} \cong \mathrm{CH}^n(X, 2n-i)\otimes\mathbb{Q}$ 取代 $E(\mathbb{Q})$。
2. **四个黄金特例**：$H^1_{\mathcal{M}}(\mathcal{O}_K, \mathbb{Q}(1)) = \mathcal{O}_K^\times \otimes \mathbb{Q}$（维数 $r_1+r_2-1$）；$H^2_{\mathcal{M}}(\mathcal{O}_K, \mathbb{Q}(1)) = \operatorname{Cl}(K)\otimes\mathbb{Q} = 0$；$\mathrm{CH}^1(E)^0 \otimes \mathbb{Q} = E(\mathbb{Q})\otimes\mathbb{Q}$；Borel 定理 $K_{2m-1}(\mathbb{Z})\otimes\mathbb{Q}$ 在 $m \ge 3$ 奇时为 $\mathbb{Q}$、在 $m \ge 2$ 偶时为 $0$。
3. **Deligne 周期的几何源头**：周期比较 $H^k_{\mathrm{dR}} \otimes \mathbb{C} \xrightarrow{\sim} H^k_B \otimes \mathbb{C}$ 配合 Hodge 滤过与 $F_\infty$ 给出 Deligne 周期 $c^+(M) \in \mathbb{C}^\times/\mathbb{Q}^\times$；对椭圆曲线 $h^1(E)(1)$，Legendre 关系令 $2\pi i$ 精确对消，吐出实周期 $\Omega_E^+$。
4. **Deligne 上同调与调节子**：Beilinson 调节子 $r_{\mathcal{D}}\colon H^i_{\mathcal{M}}(X_{\mathbb{Z}}, \mathbb{Q}(n)) \to H^i_{\mathcal{D}}(X_{\mathbb{R}}, \mathbb{R}(n))$ 把 Dirichlet 对数映射统一为高维理论；在中心权重 $w = -1$ 处则由 Beilinson–Bloch 高度配对（如 $E$ 上的 Néron–Tate 配对）接棒。
5. **归约与升级**：Tate 扭转 $L(M(n), s) = L(M, s+n)$ 将所有整数点归约至 $s = 0$；Beilinson 猜想给出 $L^*(M, 0) \equiv c_B(M) R_{\mathcal{D}}(M) \pmod{\mathbb{Q}^\times}$，而精确锁定那个有理因子正是 Bloch–Kato 猜想的使命。

---

## 自检问题

**1.** 已知数域 $K$ 的解析类数公式为 $\operatorname{Res}_{s=1}\zeta_K(s) = \frac{2^{r_1}(2\pi)^{r_2} h_K R_K}{w_K \sqrt{\lvert D_K \rvert}}$。利用 Hecke 函数方程 $\Lambda_K(s) = \lvert D_K \rvert^{s/2} \Gamma_{\mathbb{R}}(s)^{r_1} \Gamma_{\mathbb{C}}(s)^{r_2} \zeta_K(s) = \Lambda_K(1-s)$（其中 $\Gamma_{\mathbb{R}}(s) = \pi^{-s/2}\Gamma(s/2)$，$\Gamma_{\mathbb{C}}(s) = 2(2\pi)^{-s}\Gamma(s)$），推导 $\zeta_K(s)$ 在 $s = 0$ 处的首项系数 $\zeta_K^*(0) = -\frac{h_K R_K}{w_K}$，并用 $K = \mathbb{Q}$ 与 $K = \mathbb{Q}(i)$ 数值检验。

<details markdown="1"><summary>点击显示答案</summary>

当 $s \to 0$ 时，利用 $\Gamma(z) \sim \frac{1}{z}$（$z \to 0$）：
- $\Gamma_{\mathbb{R}}(s) = \pi^{-s/2}\Gamma(s/2) \sim \frac{2}{s}$，且 $\Gamma_{\mathbb{R}}(1) = \pi^{-1/2}\Gamma(1/2) = 1$；
- $\Gamma_{\mathbb{C}}(s) = 2(2\pi)^{-s}\Gamma(s) \sim \frac{2}{s}$，且 $\Gamma_{\mathbb{C}}(1) = 2(2\pi)^{-1}\Gamma(1) = \frac{1}{\pi}$。

故函数方程左端在 $s \to 0$ 时的主导行为是：

$$\Lambda_K(s) \sim 1 \cdot \left(\frac{2}{s}\right)^{r_1} \left(\frac{2}{s}\right)^{r_2} \zeta_K(s) = 2^{r_1+r_2} s^{-(r_1+r_2)} \zeta_K(s).$$

右端在 $1 - s \to 1$ 时（注意 $\zeta_K(1 - s) \sim \frac{1}{-s}\operatorname{Res}_{s=1}\zeta_K(s)$）：

$$\Lambda_K(1 - s) \sim \sqrt{\lvert D_K \rvert} \cdot 1^{r_1} \cdot \pi^{-r_2} \cdot \left(-\frac{1}{s}\right) \frac{2^{r_1}(2\pi)^{r_2} h_K R_K}{w_K \sqrt{\lvert D_K \rvert}} = -\frac{2^{r_1+r_2}}{s} \frac{h_K R_K}{w_K}.$$

两边相等并消去 $2^{r_1+r_2}$，得：

$$\lim_{s \to 0} s^{-(r_1+r_2-1)} \zeta_K(s) = -\frac{h_K R_K}{w_K}.$$

数值检验：
- $K = \mathbb{Q}$：$r_1 = 1, r_2 = 0, h = 1, R = 1, w = 2$，得 $\zeta(0) = -\frac{1}{2}$，正确！
- $K = \mathbb{Q}(i)$：$r_1 = 0, r_2 = 1, h = 1, R = 1, w = 4$，得 $\zeta_{\mathbb{Q}(i)}(0) = -\frac{1}{4}$；另一方面 $\zeta_{\mathbb{Q}(i)}(0) = \zeta(0)L(0,\chi_4) = (-\frac{1}{2})(\frac{1}{2}) = -\frac{1}{4}$，完全一致！

</details>

**2.** 为什么在 Borel 定理中，$K_3(\mathbb{Z}) \otimes \mathbb{Q} = 0$ 而 $K_5(\mathbb{Z}) \otimes \mathbb{Q} \cong \mathbb{Q}$？分别核对它们对应的动机上同调下标 $(i, n)$、$\zeta(s)$ 的求值点 $s = 1 - m$、以及实 Deligne 上同调 $H^1_{\mathcal{D}}(\operatorname{Spec}\mathbb{R}, \mathbb{R}(m))$ 的维数。

<details markdown="1"><summary>点击显示答案</summary>

利用动机上同调同构 $H^1_{\mathcal{M}}(\operatorname{Spec}\mathbb{Z}, \mathbb{Q}(m)) \cong K_{2m-1}(\mathbb{Z}) \otimes \mathbb{Q}$（这里 $i = 1, n = m$，所以 $2n - i = 2m - 1$）：

- **对于 $K_3(\mathbb{Z})$**：$2m - 1 = 3 \implies m = 2$（**偶数**）。
  - 对应 $\zeta(s)$ 在 $s = 1 - m = -1$ 处：$\zeta(-1) = -\frac{1}{12} \neq 0$，零点阶数为 $0$！
  - 实 Deligne 上同调：$H^1_{\mathcal{D}}(\operatorname{Spec}\mathbb{R}, \mathbb{R}(2)) = (\mathbb{C}/\mathbb{R}(2))^{c=+1}$。因 $\mathbb{R}(2) = (2\pi i)^2\mathbb{R} = \mathbb{R}$，商为 $i\mathbb{R}$，共轭 $c$ 作用为 $-1$，故不变量为 **$0$ 维**！
  - 与 $K_3(\mathbb{Z}) \cong \mathbb{Z}/48\mathbb{Z}$（有限挠群，$\dim_{\mathbb{Q}} = 0$）完全吻合！

- **对于 $K_5(\mathbb{Z})$**：$2m - 1 = 5 \implies m = 3$（**奇数**）。
  - 对应 $\zeta(s)$ 在 $s = 1 - m = -2$ 处：$\zeta(-2) = 0$ 是一阶平凡零点，零点阶数为 $1$！
  - 实 Deligne 上同调：$H^1_{\mathcal{D}}(\operatorname{Spec}\mathbb{R}, \mathbb{R}(3)) = (\mathbb{C}/\mathbb{R}(3))^{c=+1}$。因 $\mathbb{R}(3) = (2\pi i)^3\mathbb{R} = i\mathbb{R}$，商为 $\mathbb{R}$，共轭 $c$ 作用为 $+1$，故不变量为 **$1$ 维 $\mathbb{R}$**！
  - 与 $K_5(\mathbb{Z}) \otimes \mathbb{Q} \cong \mathbb{Q}$（$\dim_{\mathbb{Q}} = 1$）及 $\zeta'(-2) = -\frac{\zeta(3)}{4\pi^2} \neq 0$ 完全吻合！

</details>

**3.** 借助黎曼 $\zeta$ 函数的函数方程 $\Lambda(s) = \pi^{-s/2}\Gamma(s/2)\zeta(s) = \Lambda(1-s)$ 与 Legendre 倍元公式 $\Gamma(z)\Gamma(z + \frac{1}{2}) = 2^{1-2z}\sqrt{\pi}\,\Gamma(2z)$，严格推导奇数 $m \ge 3$ 时的公式 $\zeta'(1 - m) = (-1)^{(m-1)/2} \frac{(m-1)!}{2(2\pi)^{m-1}} \zeta(m)$。

<details markdown="1"><summary>点击显示答案</summary>

设 $m = 2k + 1$（$k \ge 1$），则 $1 - m = -2k$。当 $s \to -2k$ 时，写 $\frac{s}{2} = -k + \frac{s + 2k}{2}$。利用 $\Gamma(z)$ 在负整数 $-k$ 处的留数 $\operatorname{Res}_{z=-k}\Gamma(z) = \frac{(-1)^k}{k!}$，有：

$$\Gamma\!\left(\frac{s}{2}\right) \sim \frac{(-1)^k}{k!} \cdot \frac{2}{s + 2k}.$$

由于 $\zeta(-2k) = 0$，故 $\zeta(s) \sim \zeta'(-2k)(s + 2k)$。两相抵消得函数方程左端：

$$\Lambda(-2k) = \pi^{k} \cdot \frac{2(-1)^k}{k!}\,\zeta'(-2k).$$

右端为 $\Lambda(1 + 2k) = \pi^{-(2k+1)/2}\Gamma\!\left(k + \frac{1}{2}\right)\zeta(2k + 1)$。在 Legendre 倍元公式中取 $z = k + \frac{1}{2}$：

$$\Gamma\!\left(k + \frac{1}{2}\right)\Gamma(k + 1) = 2^{-2k}\sqrt{\pi}\,\Gamma(2k + 1) \implies \Gamma\!\left(k + \frac{1}{2}\right) = \frac{2^{-2k}\sqrt{\pi}\,(2k)!}{k!}.$$

代入右端：

$$\Lambda(2k + 1) = \pi^{-(2k+1)/2} \cdot \frac{2^{-2k}\sqrt{\pi}\,(2k)!}{k!}\,\zeta(2k + 1) = \pi^{-k} \cdot \frac{2^{-2k}(2k)!}{k!}\,\zeta(2k + 1).$$

令左右两端相等，消去 $k!$ 并解出 $\zeta'(-2k)$：

$$\zeta'(-2k) = (-1)^k \frac{(2k)!}{2 \cdot 2^{2k} \pi^{2k}}\,\zeta(2k + 1) = (-1)^{(m-1)/2} \frac{(m - 1)!}{2\,(2\pi)^{m-1}}\,\zeta(m).$$

代入 $m = 3$（$k = 1$）：$\zeta'(-2) = -\frac{2!}{2 \cdot 4\pi^2}\zeta(3) = -\frac{\zeta(3)}{4\pi^2}$。$\square$

</details>

**4.** 设 $E$ 是 $\mathbb{Q}$ 上的椭圆曲线。考虑其 **对称平方动机** $M = \mathrm{Sym}^2 h^1(E)$（它是一个秩 $3$、权重 $2$ 的纯动机，来自 $h^1(E)\otimes h^1(E) = \mathrm{Sym}^2 h^1(E) \oplus \mathbb{L}$）。  
(a) $L(M, s)$ 的临界线在哪里？  
(b) 为了按 Beilinson/Bloch–Kato 的标准把研究点 $s = 2$（**对称平方 $L$-函数的非临界/临界边界点**，与 Wiles 证明费马大定理中模变形环阶数密切相关！）归约到 $s = 0$，应该考察哪一个 Tate 扭转动机 $M'$？写出 $M'$ 的权重与临界线。  
(c) 已知 $M$ 是几乎自对偶的：$M^\vee \cong M(2)$（因为 $\mathrm{Sym}^2$ 权重 $2$）。求出 $(M')^\vee(1)$ 并解释它对应 $L(M, s)$ 的哪一个整数点。

<details markdown="1"><summary>点击显示答案</summary>

- (a) 权重 $w(M) = 2$，因此临界线为 $\mathrm{Re}(s) = \frac{w(M) + 1}{2} = \frac{3}{2}$。（顺便核对函数方程对称点：$\mathrm{Re}(s) = \frac{3}{2}$，故 $s = 2$ 与 $s = 1$ 互为函数方程反射点！）
- (b) 利用 $L(M(n), s) = L(M, s + n)$，取 $n = 2$ 得 **$M' := M(2) = \mathrm{Sym}^2 h^1(E)(2)$**，此时 $L(M', 0) = L(M, 2)$。新权重为 $w(M') = 2 - 2\cdot 2 = -2$，新临界线为 $\mathrm{Re}(s) = \frac{-2 + 1}{2} = -\frac{1}{2}$。
- (c) 计算对偶 Tate 扭转：

$$(M')^\vee(1) = \big(M(2)\big)^\vee(1) = M^\vee(-2)(1) = M(2)(-1) = M(1).$$

  由于 $L(M(1), 0) = L(M, 1)$，它恰好对应 $L(M, s)$ 在函数方程反射点 **$s = 1$** 处的行为！（当 $M$ 来自模形式 $f \in S_2(\Gamma_0(N))$ 时，$L(\mathrm{Sym}^2 f, 2)$ 是临界值，其与 Petersson 内积 $\langle f, f \rangle$ 之比在模 $p$ 意义下控制了同余素数——这正是 Taylor–Wiles 修补法计算变形环大小的核心！）

</details>

**5.** 解释：为什么对数域 $K$，$\zeta_K(s)$ 在 $s = 0$ 处的首项系数公式里，调节子 $R_K$ 落在 Beilinson 猜想里，而类数 $h_K$ 和单位根个数 $w_K$ 却“消失”了？如果要研究 $K = \mathbb{Q}(\sqrt{-23})$（已知 $h_K = 3$，$w_K = 2$，$R_K = 1$），Beilinson 猜想对 $\zeta_K(0)$ 给出什么预测，而 Bloch–Kato 猜想需要补充什么？

<details markdown="1"><summary>点击显示答案</summary>

根本原因在于 **Beilinson 猜想工作在有理系数 $\mathbb{Q}$ 之下**：
- 动机上同调 $H^i_{\mathcal{M}}(\operatorname{Spec}\mathcal{O}_K, \mathbb{Q}(1)) = K_{2-i}(\mathcal{O}_K)\otimes\mathbb{Q}$ 把所有**有限挠群**都彻底清零了：
  - $H^1_{\mathcal{M}}(\mathcal{O}_K, \mathbb{Q}(1)) = \mathcal{O}_K^\times \otimes \mathbb{Q}$ 保留了自由部分（生成调节子 $R_K$），却杀死了有限单位根子群 $\mu_K$（阶数 $w_K$）；
  - $H^2_{\mathcal{M}}(\mathcal{O}_K, \mathbb{Q}(1)) = \operatorname{Cl}(K) \otimes \mathbb{Q} = 0$ 完全杀死了有限理想类群 $\operatorname{Cl}(K)$（阶数 $h_K$）。
- 同时，Beilinson 猜想的等式本身只在 $\mathbb{C}^\times/\mathbb{Q}^\times$ 意义下成立，因此任何非零有理数（包括 $h_K / w_K \in \mathbb{Q}^\times$）都被模掉了！

对于虚二次域 $K = \mathbb{Q}(\sqrt{-23})$（$r_1 = 0, r_2 = 1$）：
- 真实值由第 1 题公式给出：$\zeta_K(0) = -\frac{h_K R_K}{w_K} = -\frac{3 \cdot 1}{2} = -\frac{3}{2}$。
- **Beilinson 猜想**只能预测：$\operatorname{ord}_{s=0}\zeta_K(s) = r_1 + r_2 - 1 = 0$（即非零），且 $\zeta_K(0) \equiv 1 \pmod{\mathbb{Q}^\times}$（即 $\zeta_K(0)$ 是一个非零有理数，甚至预测不到它带不带因子 $3$ 或 $2$）。
- **Bloch–Kato Tamagawa 数猜想**则必须恢复 $\mathbb{Z}$-整结构（即把 $\otimes\mathbb{Q}$ 升级为比较每个素数 $p$ 下的 $p$-进格点体积，包含 $H^2_{\text{ét}}(\mathcal{O}_K, \mathbb{Z}_p(1))$ 里的类群 $p$-部分 $\operatorname{Cl}(K)[p^\infty]$ 与 $H^0_{\text{ét}}(\mathcal{O}_K, \mathbb{Q}_p/\mathbb{Z}_p(1))$ 里的单位根 $p$-部分），从而精确还原因子 $3$（在 $p = 3$ 处）与因子 $1/2$（在 $p = 2$ 处），把 $\equiv 1 \pmod{\mathbb{Q}^\times}$ 锁定为精确等式 $\zeta_K(0) = -\frac{3}{2}$！

</details>

---

## 参考

- G. Kings, *The Bloch–Kato conjecture on special values of L-functions*, J. Théor. Nombres Bordeaux 15 (2003), 179–198（Baez *Post-Millennium Problem 2* 直接引用的权威入门综述，用 Tate 扭转统一归约至 $s = 0$）。
- J. Neukirch, *The Beilinson conjecture for algebraic number fields*, 收入 M. Rapoport, N. Schappacher, P. Schneider (编), *Beilinson's Conjectures on Special Values of L-Functions*, Academic Press (1988), 193–247（数域、Borel 定理与 Deligne 上同调最清晰的阐述）。
- P. Schneider, *Introduction to the Beilinson conjectures*, 同上书, 1–35（Beilinson 猜想的标准公理化框架）。
- C. Voisin, *Hodge Theory and Complex Algebraic Geometry, I & II*, Cambridge University Press (2002–2003)（Hodge 滤过、Deligne 上同调与调节子映射的经典教材）。
- M. Flach, *The equivariant Tamagawa number conjecture: a survey*, Contemp. Math. 358 (2004), 79–125（从 Beilinson 迈向 Bloch–Kato 的全景衔接）。
