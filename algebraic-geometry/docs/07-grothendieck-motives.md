# Grothendieck 动机（Motives）入门

> 路线图位置：代数几何第 7 章（全书收官）  
> 前置知识：[Weil 上同调与 $\ell$-进平展上同调导览](./06-weil-cohomology-and-etale-cohomology.md)、[模、张量积与范畴](../../abstract-algebra/docs/07-modules-tensors-categories.md)  
> 学习目标：理解“多重上同调之谜”为何催生了动机理论；掌握代数对应（correspondence）与幂等投影算子 $p^2 = p$ 的线性代数直觉；亲手完成把射影直线 $\mathbb{P}^1$ 拆成 $\mathbf{1} \oplus \mathbb{L}$ 的全部计算并核对 $\zeta_{\mathbb{P}^1}(s) = \zeta(s)\zeta(s-1)$；掌握纯动机的权重、$L$-函数乘法性，以及为何度数平移 $1$ 会把 $L$-函数变成倒数；建立对接 *Post-Millennium Problem 1/2/3* 的全景视野。

---

## 1. 一句话总结

Grothendieck 动机（motive）是隐藏在 Betti、de Rham 与所有 $\ell$-进平展上同调背后的“万有上同调积木”：用代数闭链充当投影算子 $p^2 = p$，就能把任何光滑射影簇 $X$ 拆解成不可约的纯权重原子 $M_i$，于是 $\zeta_X(s)$ 的整套结构化作动机的乘法性 $L(M_1 \oplus M_2, s) = L(M_1, s) L(M_2, s)$ 与移位倒数律 $L(M[1], s) = L(M, s)^{-1}$。

---

## 2. 多重上同调之谜

读完[第 6 章](./06-weil-cohomology-and-etale-cohomology.md)，一个深邃的哲学疑问浮出水面：对于定义在 $\mathbb{Q}$ 上的**同一个**光滑射影簇 $X$，我们现在拥有**无穷多套**不同的上同调理论：

- **Betti（复奇异）上同调**：$H^k_B(X(\mathbb{C}), \mathbb{Q})$（系数在 $\mathbb{Q}$ 中）；
- **代数 de Rham 上同调**：$H^k_{\mathrm{dR}}(X/\mathbb{Q})$（系数在 $\mathbb{Q}$ 中，由微分形式定义）；
- **$\ell$-进平展上同调**：$H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)$（对**每一个素数** $\ell = 2, 3, 5, 7, \dots$ 各有一套！）。

令人震惊的是，这些构造手法天差地别、系数域各不相同的上同调，**永远同步表现出同一套结构**：
- 相同的维数（Betti 数 $b_k$）；
- 兼容的比较同构（$H^k_B \otimes \mathbb{C} \cong H^k_{\mathrm{dR}} \otimes \mathbb{C}$ 与 $H^k_B \otimes \mathbb{Q}_\ell \cong H^k_{\text{ét}}$）；
- 兼容的 Poincaré 对偶、Künneth 公式、循环类映射；
- 相同的 Frobenius 特征多项式 $P_{k,p}(T) \in \mathbb{Z}[T]$（不依赖于 $\ell$！）。

这就像你拿红光、蓝光、X 射线、超声波去照同一个物体，每次都得到一幅维数一致、骨架兼容的影印图。Grothendieck 推断：**必然存在那个“真正的物体本身”，所有上同调理论只是它在各自光线下的“实现（realization）”！** 他借用绘画/音乐里的词，把这个万有本体命名为 **动机（motive）**。

---

## 3. 代数对应与幂等投影算子：把几何拆成原子

怎么在不选定任何上同调理论的情况下，把一个光滑射影簇 $X$ 拆成更小的“上同调碎片”？

先看一个大一线性代数模型：假设 $V$ 是一个向量空间，你手里有一个线性算子 $p\colon V \to V$ 满足**幂等性（idempotent）** $p^2 = p$。那么 $V$ 自动分裂成两个子空间的直和：

$$V = \operatorname{im}(p) \oplus \operatorname{im}(I - p).$$

只要给你一堆两两正交的幂等矩阵（$p_i^2 = p_i$，$p_i p_j = 0$，$\sum p_i = I$），你就能把 $V$ 精细拆解成 $V = \bigoplus_i \operatorname{im}(p_i)$！

Grothendieck 的妙招是：**在光滑射影簇的范畴里，用“代数闭链”充当线性映射（矩阵），然后形式地把所有幂等算子的像加进来当新对象！**

### 3.1 什么是代数对应（correspondence）？

在两个光滑射影簇 $X, Y$ 之间，普通的代数态射 $f\colon X \to Y$ 只对应一张很瘦的“图” $\Gamma_f \subset X \times Y$。如果我们允许**任意的代数闭链**（子簇的 $\mathbb{Q}$-线性组合，模去某个合理的等价关系，最细的是有理等价，即 Chow 群 $\mathrm{CH}^*(X \times Y)_\mathbb{Q}$），就得到了**对应（correspondence）**：

$$\operatorname{Corr}^r(X, Y) := \mathrm{CH}^{\dim X + r}(X \times Y)_\mathbb{Q}.$$

（把它类比成矩阵：$X$ 的点是行指标，$Y$ 的点是列指标，$X \times Y$ 上的子簇就是“稀疏矩阵”的非零位置！）

**对应的复合（类比矩阵乘法 $(AB)_{ik} = \sum_j A_{ij} B_{jk}$）**：给定 $f \in \operatorname{Corr}(X, Y)$ 和 $g \in \operatorname{Corr}(Y, Z)$，在三重乘积 $X \times Y \times Z$ 上分别拉回 $f, g$ 并相交，再沿投影 $p_{XZ}\colon X \times Y \times Z \to X \times Z$ 推前（把中间指标 $Y$“求积/积分”掉！）：

$$g \circ f := (p_{XZ})_*\!\left(p_{XY}^*(f) \cdot p_{YZ}^*(g)\right) \in \operatorname{Corr}(X, Z).$$

容易验证：**对角线 $\Delta_X \subset X \times X$ 恰好充当单位矩阵 $\mathrm{id}_X$！**

### 3.2 纯 Chow 动机的定义

在对应的世界里，一个**纯 Chow 动机（pure Chow motive）**就是一个三元组 $M = (X, p, n)$：
- $X$ 是光滑射影簇；
- $p \in \operatorname{Corr}^0(X, X)$ 是一个**幂等对应**，满足 $p \circ p = p$（挑选出 $X$ 的某个“碎片”！）；
- $n \in \mathbb{Z}$ 是整数（**Tate 扭转**，记录权重平移）。

态射定义为 $\operatorname{Hom}((X, p, m), (Y, q, n)) := q \circ \operatorname{Corr}^{n - m}(X, Y) \circ p$（正好仿照线性代数里两个投影像之间的映射 $q \circ A \circ p$！）。直和 $\oplus$ 由无交并给出，张量积 $\otimes$ 由乘积 $(X, p, m) \otimes (Y, q, n) = (X \times Y, p \times q, m + n)$ 给出。

把光滑射影簇 $X$ 送进动机范畴的函子写作 $h(X) := (X, \Delta_X, 0)$（反变函子：普通态射 $f\colon X \to Y$ 对应转置图 $[\Gamma_f^T] \subset Y \times X$）。任意一个 Weil 上同调理论 $H^*$ 都会自动诱导一个“实现函子”，把 $h(X)$ 映到 $H^*(X)$，把幂等子 $p$ 映到上同调上的投影算子 $p_*(\alpha) = (p_2)_*(p_1^*\alpha \cup [p])$，于是：

$$H^*(X, p, n) := \operatorname{im}\!\left(p_* \;\middle\lvert\; H^*(X)\right)(n).$$

---

## 4. 亲手拆解第一块积木：$\mathbb{P}^1 = \mathbf{1} \oplus \mathbb{L}$

概念再玄，不如把最简单的非平凡例子——射影直线 $\mathbb{P}^1$——亲手拆开算一遍！

选定任意一个基点 $x_0 \in \mathbb{P}^1(\mathbb{Q})$（比如 $x_0 = 0$）。在二维曲面 $\mathbb{P}^1 \times \mathbb{P}^1$ 上，有三条最显然的曲线（余维 $1$ 闭链，因此都在 $\operatorname{Corr}^0(\mathbb{P}^1, \mathbb{P}^1) = \mathrm{CH}^1(\mathbb{P}^1 \times \mathbb{P}^1)_\mathbb{Q}$ 里！）：
- 对角线 $\Delta = \{(x, x)\}$；
- 竖直线 $p_0 := [\{x_0\} \times \mathbb{P}^1]$；
- 水平线 $p_2 := [\mathbb{P}^1 \times \{x_0\}]$。

已知 $\mathrm{CH}^1(\mathbb{P}^1 \times \mathbb{P}^1)_\mathbb{Q}$ 由 $p_0$ 和 $p_2$ 构成基底。设 $\Delta = a p_0 + b p_2$，用交数确定系数：$p_0^2 = p_2^2 = 0$，$p_0 \cdot p_2 = 1$，而 $\Delta \cdot p_0 = \Delta \cdot p_2 = 1$（对角线与水平/竖直线各横截交于一点 $(x_0, x_0)$）。解得 $a = b = 1$，即**对角线分解**：

$$\boxed{\;\Delta_{\mathbb{P}^1} = p_0 + p_2 = [\{x_0\} \times \mathbb{P}^1] + [\mathbb{P}^1 \times \{x_0\}].\;}$$

### 4.1 严格验证 $p_0, p_2$ 是正交幂等元

在三重乘积 $\mathbb{P}^1 \times \mathbb{P}^1 \times \mathbb{P}^1$ 中用复合公式 $g \circ f = (p_{13})_*(p_{12}^* f \cdot p_{23}^* g)$ 计算全部四组复合：
1. **$p_0 \circ p_0$**：$p_{12}^* p_0 = [\{x_0\} \times \mathbb{P}^1 \times \mathbb{P}^1]$，$p_{23}^* p_0 = [\mathbb{P}^1 \times \{x_0\} \times \mathbb{P}^1]$。两者横截交于曲线 $[\{x_0\} \times \{x_0\} \times \mathbb{P}^1]$。投影 $p_{13}$ 把它同构映到 $[\{x_0\} \times \mathbb{P}^1] = p_0$！故 $p_0^2 = p_0$。
2. **$p_2 \circ p_2$**：$p_{12}^* p_2 = [\mathbb{P}^1 \times \{x_0\} \times \mathbb{P}^1]$，$p_{23}^* p_2 = [\mathbb{P}^1 \times \mathbb{P}^1 \times \{x_0\}]$，交于 $[\mathbb{P}^1 \times \{x_0\} \times \{x_0\}]$，$p_{13}$ 推前得 $[\mathbb{P}^1 \times \{x_0\}] = p_2$！故 $p_2^2 = p_2$。
3. **$p_2 \circ p_0$**：$p_{12}^* p_0 = [\{x_0\} \times \mathbb{P}^1 \times \mathbb{P}^1]$，$p_{23}^* p_2 = [\mathbb{P}^1 \times \mathbb{P}^1 \times \{x_0\}]$，交于曲线 $[\{x_0\} \times \mathbb{P}^1 \times \{x_0\}]$。投影 $p_{13}$ 把这整条曲线**压塌成单个点** $(x_0, x_0)$（维数下降！），故推前为 $0$！即 $p_2 \circ p_0 = 0$。
4. **$p_0 \circ p_2$**：在有理等价意义下，把第二个 $p_0$ 的基点 $x_0$ 换成一个不同的点 $x_1 \neq x_0$（$\mathbb{P}^1$ 上任意两点有理等价）。则 $p_{12}^* p_2 = [\mathbb{P}^1 \times \{x_0\} \times \mathbb{P}^1]$ 与 $p_{23}^* p_0' = [\mathbb{P}^1 \times \{x_1\} \times \mathbb{P}^1]$ **完全不相交**，交集为空，故 $p_0 \circ p_2 = 0$！

### 4.2 验证两块碎片分别是什么

它们在上同调 $H^*(\mathbb{P}^1) = H^0(\mathbb{P}^1) \oplus H^2(\mathbb{P}^1)$ 上的作用 $f_*(\alpha) = (p_2)_*(p_1^*\alpha \cup [f])$ 极其干净：
- **$p_0 = [\{x_0\} \times \mathbb{P}^1]$**：把 $1 \in H^0(\mathbb{P}^1)$ 映到 $1 \in H^0(\mathbb{P}^1)$，把 $[\mathrm{pt}] \in H^2(\mathbb{P}^1)$ 映到 $0$（取代表元 $x_1 \neq x_0$，不相交）。所以 $(\mathbb{P}^1, p_0, 0)$ 的上同调恰好是 $H^0(\mathbb{P}^1)$——它同构于**单位动机（trivial motive / point motive）** $\mathbf{1} := (\operatorname{Spec}\mathbb{Q}, \mathrm{id}, 0)$！
- **$p_2 = [\mathbb{P}^1 \times \{x_0\}]$**：把 $1 \in H^0(\mathbb{P}^1)$ 映到 $0$（投影压塌维数），把 $[\mathrm{pt}] \in H^2(\mathbb{P}^1)$ 映到 $[\mathrm{pt}] \in H^2(\mathbb{P}^1)$。所以 $(\mathbb{P}^1, p_2, 0)$ 的上同调恰好是 $H^2(\mathbb{P}^1)$——它就是著名的 **Lefschetz 动机** $\mathbb{L} := (\operatorname{Spec}\mathbb{Q}, \mathrm{id}, -1) = \mathbf{1}(-1)$！

于是我们得到动机理论的第一个里程碑式分解：

$$\boxed{\;h(\mathbb{P}^1) = h^0(\mathbb{P}^1) \oplus h^2(\mathbb{P}^1) \cong \mathbf{1} \oplus \mathbb{L}.\;}$$

用 $L$-函数核对一下：
- 单位动机 $\mathbf{1}$ 对应 $H^0(\mathrm{pt}) = \mathbb{Q}_\ell$，几何 Frobenius 特征值为 $1$，故 $L(\mathbf{1}, s) = \prod_p (1 - p^{-s})^{-1} = \zeta(s)$；
- Lefschetz 动机 $\mathbb{L} = \mathbf{1}(-1)$ 对应 $H^2(\mathbb{P}^1) = \mathbb{Q}_\ell(-1)$，几何 Frobenius 特征值为 $p$，故 $L(\mathbb{L}, s) = \prod_p (1 - p \cdot p^{-s})^{-1} = \zeta(s - 1)$；
- 两者一乘：

$$L(h(\mathbb{P}^1), s) = L(\mathbf{1}, s)\, L(\mathbb{L}, s) = \zeta(s)\,\zeta(s - 1) = \zeta_{\mathbb{P}^1}(s)!$$

---

## 5. 纯动机的权重、$L$-函数乘法性与“移位变倒数”

把 $\mathbb{P}^1$ 的故事推广到一般光滑射影 $d$ 维簇 $X$：

1. **Künneth 分解（猜想但大量情形已知）**：对角线预期可以分解为两两正交的幂等对应之和 $\Delta_X = \sum_{k=0}^{2d} \pi_k$，从而把 $h(X)$ 拆成不同**权重（weight）** $k$ 的纯动机之和：

$$h(X) = \bigoplus_{k=0}^{2d} h^k(X), \qquad H^*\!\left(h^k(X)\right) = H^k(X).$$

   （曲线、曲面、阿贝尔簇、完全交等全部已知成立！例如对**椭圆曲线 $E$**，选定原点 $O \in E(\mathbb{Q})$，同样有 $p_0 = [\{O\}\times E]$、$p_2 = [E\times\{O\}]$，令 $p_1 := \Delta_E - p_0 - p_2$，立即得出 $h(E) = \mathbf{1} \oplus h^1(E) \oplus \mathbb{L}$！）
2. **进一步拆成不可约原子**：每个纯权重动机 $h^k(X)$ 预期是**半单的（semisimple）**，可以继续拆成不可约（单）动机的直和：

$$h^k(X) = \bigoplus_i M_i, \qquad \text{于是 } H^k(X) = \bigoplus_i H^k(M_i).$$

   （例如，对于一个 $g$ 维阿贝尔簇 $A$，如果它在 $\mathbb{Q}$ 上同源于两个椭圆曲线之积 $E_1 \times E_2$，那么权重 $1$ 的动机就拆成 $h^1(A) \cong h^1(E_1) \oplus h^1(E_2)$！）
3. **$L$-函数的三条基本法则**：
   - **直和变乘积（乘法性）**：因为分块对角矩阵的行列式等于各块行列式的乘积，故

$$\boxed{\;L(M_1 \oplus M_2, s) = L(M_1, s)\, L(M_2, s), \qquad L(H^k(X), s) = \prod_i L(M_i, s).\;}$$

   - **Tate 扭转平移自变量**：$\mathbb{L} = \mathbf{1}(-1)$ 使几何 Frobenius 特征值乘以 $p$，从而 $p \cdot p^{-s} = p^{-(s-1)}$，故

$$\boxed{\;L(M(-n), s) = L(M \otimes \mathbb{L}^{\otimes n}, s) = L(M, s - n).\;}$$

（注意：$M(-n)$ 把权重从 $k$ 变成 $k + 2n$，临界线从 $\frac{k+1}{2}$ 移到 $\frac{k+1}{2} + n$，完全自洽！）
   - **为什么“度数平移 $1$”（shift by $1$）会把 $L$-函数换成倒数？**  
     这正是 John Baez 博客里专门解释的关键一点！在**分次 / 导出动机范畴**里，一个动机对象不仅有它的内容，还携带一个“上同调次数 $k$”（回忆 $h^k(X)$ 住在次数 $k$ 的格子里）。对一个复形 $C^\bullet$，定义它的 $L$-函数为各层上同调 $L$-函数的**交错乘积**：

$$L(C^\bullet, s) := \prod_{k \in \mathbb{Z}} L\!\left(H^k(C^\bullet), s\right)^{(-1)^k}.$$

（因此对于整个簇 $X$，$\zeta_X(s) = \prod_{k=0}^{2d} L(h^k(X), s)^{(-1)^k} = L(h(X), s)$！）  
现在对任意动机 $M$ 施加**度数平移 $[1]$**（把原来位于次数 $k$ 的部分挪到次数 $k + 1$ 或 $k - 1$）：无论向左挪还是向右挪，$1$ 都会**翻转奇偶性**：$(-1)^{k \pm 1} = -(-1)^k$！因此：

$$\boxed{\;L(M[1], s) = L(M, s)^{-1}.\;}$$

| 常见对象 | 动机分解（含上同调次数） | $L$-函数 / Zeta 函数 |
| :--- | :--- | :--- |
| 点 $\operatorname{Spec}\mathbb{Z}$ | $\mathbf{1}$（在次数 $0$） | $\zeta(s)$ |
| 射影直线 $\mathbb{P}^1$ | $\mathbf{1} \oplus \mathbb{L}[-2]$（次数 $0, 2$，全为偶） | $\zeta(s)\,\zeta(s - 1)$ |
| 椭圆曲线 $E$ | $\mathbf{1} \oplus h^1(E)[-1] \oplus \mathbb{L}[-2]$（$h^1(E)$ 在奇数次 $1$！） | $\dfrac{\zeta(s)\,\zeta(s - 1)}{L(E, s)}$ |
| 圆 $C = \mathbb{P}^1 \setminus \operatorname{Spec}\mathbb{Z}[i]$ | 紧支动机：$M(\chi_4)[-1] \oplus \mathbb{L}[-2]$（$M(\chi_4)$ 在次数 $1$！） | $\dfrac{\zeta(s - 1)}{L(s, \chi_4)}$ |
| 高斯整数 $D = \operatorname{Spec}\mathbb{Z}[i]$ | $\mathbf{1} \oplus M(\chi_4)$（全在次数 $0$！） | $\zeta(s)\, L(s, \chi_4)$ |

看表格最后两行，是不是有种豁然开朗的震撼？**同一个权重 $0$ 的 Artin 动机 $M(\chi_4)$**：
- 放在次数 $0$（高斯整数 $D = \operatorname{Spec}\mathbb{Z}[i]$ 里），贡献 **$L(s, \chi_4)$**（在分子）；
- 平移 $1$ 位放到次数 $1$（圆 $C$ 的紧支上同调 $H^1_c(C)$ 里，因为圆 $C(\mathbb{C}) \simeq S^1$ 有一维第一上同调！），贡献 **$L(s, \chi_4)^{-1}$**（在分母），于是 $\zeta_C(s) = \zeta(s-1)/L(s,\chi_4)$！

---

## 6. 通向三大后千禧年难题与朗兰兹纲领

Grothendieck 的动机理论把 *Post-Millennium Problems* 的前三座高峰连成了一整条山脉：

- **Problem 1（朗兰兹互反律与大黎曼猜想）**：见[数论第 9 章](../../number-theory/docs/09-langlands-reciprocity-and-grh.md)！朗兰兹互反律的动机表述是：**$\mathbb{Q}$ 上每个维度 $n$、权重 $k$ 的不可约纯动机 $M$，都对应一个 $\operatorname{GL}_n(\mathbb{A}_\mathbb{Q})$ 上的代数尖点自守表示 $\pi$**，使得

$$L(M, s) = L\!\left(s - \frac{k}{2},\; \pi\right)!$$

  而大黎曼猜想断言这些不可约动机 $L$-函数的全部非平凡零点都落在各自的临界线 $\mathrm{Re}(s) = \frac{k+1}{2}$ 上！
- **Problem 2（BSD 猜想及其推广）**：对于椭圆曲线的权重 $1$ 动机 $h^1(E)$，BSD 猜想将 $L(h^1(E), s)$ 在临界中心 $s = 1$ 处的零点阶数与有理点群秩 $\operatorname{rank} E(\mathbb{Q})$ 联系起来；更一般的 **Beilinson / Bloch–Kato 猜想**把这一思想推广到了**任意纯动机 $M$** 的特殊值 $L(M, m)$（由动机的上同调/Chow 群控制）！
- **Problem 3（Hodge 猜想、Tate 猜想与 Grothendieck 标准猜想）**：我们的动机构造依赖一个关键问号——**到底哪些上同调类来自代数闭链？** Hodge 猜想刻画了 Betti 上同调中哪些类是代数闭链，Tate 猜想刻画了平展上同调中的伽罗瓦不变类；而 **Grothendieck 标准猜想**（如 Künneth 分解存在性、数值等价等于同调等价）正是保证纯动机范畴成为完美半单 **Tannakian 范畴**（等价于动机伽罗瓦群的表示范畴）的核心基石——详见[第 12 章](./12-hodge-tate-standard-conjectures.md)、[第 13 章](./13-tannakian-categories-motivic-galois-group.md)及绕开标准猜想的现代同伦动机[第 14 章](./14-voevodsky-a1-homotopy-six-functors.md)！

---

## 7. 小结

1. **动机的诞生**：Betti、de Rham 与所有 $\ell$-进平展上同调是同一本体在不同光线下的“实现”，动机就是它们背后的万有上同调积木。
2. **对应与幂等元**：纯 Chow 动机 $(X, p, n)$ 用代数闭链充当投影算子（$p^2 = p$）来切割簇 $X$，用整数 $n$ 记录 Tate 扭转。
3. **原型拆解 $\mathbb{P}^1 = \mathbf{1} \oplus \mathbb{L}$**：对角线 $\Delta = [\{x_0\}\times\mathbb{P}^1] + [\mathbb{P}^1\times\{x_0\}]$ 拆出 $h^0 = \mathbf{1}$（给 $\zeta(s)$）与 $h^2 = \mathbb{L}$（给 $\zeta(s-1)$），相乘精确还原 $\zeta_{\mathbb{P}^1}(s) = \zeta(s)\zeta(s-1)$。
4. **$L$-函数的三条铁律**：直和变乘积 $L(M_1\oplus M_2, s) = L(M_1, s)L(M_2, s)$；Tate 扭转平移 $L(M(-1), s) = L(M, s-1)$；度数平移 $1$ 翻转奇偶性，从而取倒数 $L(M[1], s) = L(M, s)^{-1}$。
5. **对接全景**：不可约纯动机正是朗兰兹互反律（Problem 1）的几何一端，也是 BSD/Bloch–Kato（Problem 2）与 Hodge/标准猜想（Problem 3）的共同语言。

---

## 自检问题

**1.** 在 $\mathbb{P}^1 \times \mathbb{P}^1$ 上，我们验证了 $p_0 = [\{x_0\}\times\mathbb{P}^1]$ 和 $p_2 = [\mathbb{P}^1\times\{x_0\}]$ 是正交幂等元。若某位同学改选 $p_0' = [\{x_1\}\times\mathbb{P}^1]$（其中 $x_1 \neq x_0$），$p_0$ 与 $p_0'$ 在 Chow 群 $\mathrm{CH}^1(\mathbb{P}^1\times\mathbb{P}^1)_\mathbb{Q}$ 中相等吗？为什么？这说明了什么？

<details markdown="1"><summary>点击显示答案</summary>

**相等！** 因为在 $\mathbb{P}^1$ 上，任意两个有理点 $x_0$ 与 $x_1$ 都是**有理等价**的（取有理函数 $f(t) = \frac{t - x_0}{t - x_1}$，其除子 $\mathrm{div}(f) = [x_0] - [x_1]$，故 $[x_0] = [x_1]$ in $\mathrm{CH}^1(\mathbb{P}^1)$）。将这个等式沿第一投影 $p_1\colon \mathbb{P}^1 \times \mathbb{P}^1 \to \mathbb{P}^1$ 拉回，即得

$$[\{x_0\} \times \mathbb{P}^1] = [\{x_1\} \times \mathbb{P}^1] \quad \text{in } \mathrm{CH}^1(\mathbb{P}^1 \times \mathbb{P}^1).$$

这说明对角线分解 $\Delta_{\mathbb{P}^1} = p_0 + p_2$ **并不依赖于基点 $x_0$ 的选择**，它是 $\mathbb{P}^1$ 内蕴的规范动机分解！

</details>

**2.** 写出射影平面 $\mathbb{P}^2$ 的动机分解 $h(\mathbb{P}^2)$（用 $\mathbf{1}$ 与 $\mathbb{L}$ 表示），直接计算它的 $L$-函数并核对 $\zeta_{\mathbb{P}^2}(s) = \zeta(s)\zeta(s-1)\zeta(s-2)$。提示：考虑 $\mathbb{P}^2 \times \mathbb{P}^2$ 中对角线用点 $x_0$、直线 $\ell$ 与整个 $\mathbb{P}^2$ 的分解。

<details markdown="1"><summary>点击显示答案</summary>

取一个点 $x_0 \in \mathbb{P}^2$ 与一条直线 $\ell \subset \mathbb{P}^2$。在 $\mathrm{CH}^2(\mathbb{P}^2 \times \mathbb{P}^2)_\mathbb{Q}$ 中（维数 $2$ 的代数闭链），由 Künneth 基底知对角线分解为三个两两正交的幂等对应：

$$\Delta_{\mathbb{P}^2} = p_0 + p_2 + p_4, \qquad p_0 = [\{x_0\} \times \mathbb{P}^2],\quad p_2 = [\ell \times \ell],\quad p_4 = [\mathbb{P}^2 \times \{x_0\}].$$

（检验交数：$\Delta \cdot (\mathbb{P}^2 \times \{x_0\}) = 1$、$\Delta \cdot (\ell \times \ell) = 1$（因为两条一般直线在 $\mathbb{P}^2$ 中交于一点！）、$\Delta \cdot (\{x_0\} \times \mathbb{P}^2) = 1$，而 $p_0 \cdot p_4 = p_4 \cdot p_0 = p_2 \cdot p_2 = 1$，其余交叉交数为 $0$！故系数全为 $1$。）

对应地：
- $(\mathbb{P}^2, p_0, 0) \cong \mathbf{1}$（切出 $H^0(\mathbb{P}^2)$）；
- $(\mathbb{P}^2, p_2, 0) \cong \mathbb{L}$（切出 $H^2(\mathbb{P}^2)$）；
- $(\mathbb{P}^2, p_4, 0) \cong \mathbb{L}^{\otimes 2} = \mathbf{1}(-2)$（切出 $H^4(\mathbb{P}^2)$）。

所以：

$$h(\mathbb{P}^2) \cong \mathbf{1} \oplus \mathbb{L} \oplus \mathbb{L}^{\otimes 2}.$$

（若带度数记录：$h(\mathbb{P}^2) = \mathbf{1} \oplus \mathbb{L}[-2] \oplus \mathbb{L}^{\otimes 2}[-4]$，度数全为偶数。）利用乘法性与 Tate 扭转律：

$$\zeta_{\mathbb{P}^2}(s) = L(\mathbf{1}, s)\, L(\mathbb{L}, s)\, L(\mathbb{L}^{\otimes 2}, s) = \zeta(s)\,\zeta(s - 1)\,\zeta(s - 2)!$$

</details>

**3.** 对于 $\mathbb{Q}$ 上的椭圆曲线 $E$（选定原点 $O \in E(\mathbb{Q})$），验证 $p_0 = [\{O\}\times E]$ 与 $p_2 = [E\times\{O\}]$ 是正交幂等元，从而 $p_1 := \Delta_E - p_0 - p_2$ 也是与它们正交的幂等元，并说出由此得到的动机分解 $h(E)$ 及其三个碎片的权重与 $L$-函数。

<details markdown="1"><summary>点击显示答案</summary>

在 $E \times E \times E$ 上利用平坦拉回 $p_2^*$ 是 Chow 环同态直接验证全部四组复合：
- $p_0^2 = p_0$，$p_2^2 = p_2$（计算与 $\mathbb{P}^1$ 完全相同）；
- $p_2 \circ p_0 = (p_{13})_*([\{O\}\times E\times\{O\}]) = 0$（曲线压塌成点，维数下降）；
- $p_0 \circ p_2 = (p_{13})_*(p_{12}^*([E\times\{O\}]) \cdot p_{23}^*([\{O\}\times E])) = (p_{13})_*(p_2^*([O] \cdot [O])) = 0$，因为 $\dim E = 1$，故 $[O] \cdot [O] \in \mathrm{CH}^2(E) = 0$！

现在验证 $p_1 = \Delta_E - p_0 - p_2$（利用 $\Delta_E$ 是单位元）：
- $p_1 p_0 = (\Delta_E - p_0 - p_2) p_0 = p_0 - p_0 - 0 = 0$；
- $p_0 p_1 = p_0(\Delta_E - p_0 - p_2) = p_0 - p_0 - 0 = 0$；
- 同理 $p_1 p_2 = p_2 p_1 = 0$；
- $p_1^2 = p_1(\Delta_E - p_0 - p_2) = p_1 - 0 - 0 = p_1$！

于是得到 $h(E) = \mathbf{1} \oplus h^1(E) \oplus \mathbb{L}$：
- $\mathbf{1}$：权重 $0$（在次数 $0$），$L(\mathbf{1}, s) = \zeta(s)$；
- $h^1(E)$：权重 $1$（在次数 $1$），$L(h^1(E), s) = L(E, s)$，由于处在奇数次 $1$，在 $\zeta_E$ 中取倒数；
- $\mathbb{L}$：权重 $2$（在次数 $2$），$L(\mathbb{L}, s) = \zeta(s - 1)$。

</details>

**4.** 设 $E$ 是 $\mathbb{Q}$ 上的椭圆曲线。考虑它的**乘积曲面** $E \times E$。利用 Künneth 分解 $h(E \times E) = h(E) \otimes h(E)$，把 $h(E \times E)$ 展开成权重 $0, 1, 2, 3, 4$ 的纯动机直和，并写出 $\zeta_{E \times E}(s)$ 用 $\zeta$ 与 $L$-函数表示的形式。

<details markdown="1"><summary>点击显示答案</summary>

展开 $h(E) \otimes h(E) = (\mathbf{1} \oplus h^1(E) \oplus \mathbb{L}) \otimes (\mathbf{1} \oplus h^1(E) \oplus \mathbb{L})$，按权重收集（权重相加！）：
- 权重 $0$（次数 $0$）：$\mathbf{1}$；
- 权重 $1$（次数 $1$）：$h^1(E) \oplus h^1(E)$；
- 权重 $2$（次数 $2$）：$\mathbb{L} \oplus \mathbb{L} \oplus \left(h^1(E) \otimes h^1(E)\right)$；
- 权重 $3$（次数 $3$）：$\left(h^1(E) \otimes \mathbb{L}\right) \oplus \left(h^1(E) \otimes \mathbb{L}\right) = h^1(E)(-1)^{\oplus 2}$；
- 权重 $4$（次数 $4$）：$\mathbb{L}^{\otimes 2} = \mathbf{1}(-2)$。

（核对 Betti 数：$b_0 = 1$，$b_1 = 2+2 = 4$，$b_2 = 1+1+4 = 6$，$b_3 = 4$，$b_4 = 1$，恰好是四维环面 $T^4$ 的 Betti 数 $\binom{4}{k}$！）

代入乘法性、Tate 扭转 $L(M(-1), s) = L(M, s-1)$ 与交错号 $(-1)^k$：

$$\zeta_{E \times E}(s) = \frac{\zeta(s)\,\zeta(s - 1)^2\, L(h^1(E) \otimes h^1(E), s)\,\zeta(s - 2)}{L(E, s)^2\, L(E, s - 1)^2}.$$

（顺便一提：因为 $E$ 上有对角线/图等代数曲线类，$h^1(E) \otimes h^1(E)$ 里还能再拆出一个 $\mathbb{L}$，剩下 $3$ 维的对称平方 $\mathrm{Sym}^2 h^1(E)$——如果 $E$ 无复乘，它就是不可约的权重 $2$ 动机！）

</details>

**5.** 假设某个纯动机 $M$ 的权重为 $k$，其 $L$-函数为 $L(M, s)$。根据朗兰兹互反律与大黎曼猜想：  
(a) $L(M, s)$ 的临界线在哪里？  
(b) 经过 Tate 扭转 $M(-2)$ 后，新动机的权重与 $L$-函数临界线在哪里？  
(c) 经过度数平移 $M[1]$ 后，新对象的 $L$-函数是什么？它原先的零点变成了什么？

<details markdown="1"><summary>点击显示答案</summary>

- (a) 权重为 $k$ 的纯动机，其局部倒数根模长为 $p^{k/2}$，故由[第 5 章](./05-weil-conjectures.md)知 $L(M, s)$ 的临界线在 **$\mathrm{Re}(s) = \dfrac{k + 1}{2}$**；
- (b) $M(-2) = M \otimes \mathbb{L}^{\otimes 2}$，每个 $\mathbb{L}$ 把权重加 $2$（特征值乘以 $p$），故新权重为 $k + 4$。且 $L(M(-2), s) = L(M, s - 2)$，其临界线由 $\mathrm{Re}(s - 2) = \frac{k+1}{2}$ 给出 **$\mathrm{Re}(s) = \dfrac{k + 1}{2} + 2 = \dfrac{k + 5}{2}$**（恰好等于 $\frac{(k+4)+1}{2}$，完全自洽！）；
- (c) 度数平移 $[1]$ 翻转上同调次数的奇偶性，因此新对象的 $L$-函数是原函数的倒数：

$$L(M[1], s) = L(M, s)^{-1}.$$

  于是原先 $L(M, s)$ 落在临界线 $\mathrm{Re}(s) = \frac{k+1}{2}$ 上的全部非平凡**零点**，现在都变成了 $L(M[1], s)$ 落在同一条竖直线上的**极点**！

</details>

---

## 参考

- Milne, *Motives — Grothendieck's Dream*（最适合初学者的动机全景导览，含 $\mathbb{P}^1$ 拆解与标准猜想）。
- André, *Une introduction aux motifs*（纯动机、对应、实现与周期的权威教材）。
- Scholl, *Classical Motives*, Proc. Symp. Pure Math. 55 (1994), 163–187（纯 Chow 动机的标准构造）。
- Serre, *Motifs*, Astérisque 198–200 (1991), 333–349（简明锐利的动机与 $L$-函数综述）。
