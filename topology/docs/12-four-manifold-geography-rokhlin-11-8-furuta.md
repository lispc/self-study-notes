# 四维流形地理学：自旋结构、Rokhlin 定理、$11/8$ 猜想与 Furuta $10/8$ 定理

> **路线图位置**：拓扑学 · 第三部分（低维流形拓扑与几何）· 第 12 章（紧接[第 10 章](./10-four-manifolds-exotic-r4-donaldson-seiberg-witten.md)，系统回应 John Baez *Post-Millennium Problem 6* “光滑四维流形的地理学与植物学”中的**地理学**半壁）
> **前置知识**：[第 3 章 同调与上同调](./03-homology-and-cohomology.md)（杯积与 Poincaré 对偶）、[第 5 章 纤维丛与规范场](./05-fiber-bundles-connections-gauge.md)（主丛与联络）、[第 6 章 示性类与指标定理](./06-characteristic-classes-chern-weil.md)（Chern–Weil 理论与 Atiyah–Singer 指标定理）、[第 10 章 四维流形奇异世界](./10-four-manifolds-exotic-r4-donaldson-seiberg-witten.md)（相交形式 $Q_X$、$E_8$ 格、Freedman 定理、Donaldson 对角化定理与 Seiberg–Witten 方程）、[代数几何第 11 章（Calabi–Yau 与 $K3$ 曲面）](../../algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)、[数论第 7 章补篇（偶幺模格与 $E_8$ 格）](../../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)。
> **学习目标**：掌握闭单连通四维流形相交形式的代数分类（Serre / Milnor–Husemoller 定理与 van der Blij 恒等式），将全部光滑四维流形“地理学”问题精确压缩为偶型参数 $(p, q)$ 的存在性判定；理解自旋结构与 $w_2(TM) = 0$ 及偶型的等价性，用 Atiyah–Singer 指标定理和四元数结构 $J^2 = -1$ 完整证明 Rokhlin 定理（$\sigma \equiv 0 \pmod{16}$）；亲手计算 $K3$ 曲面与一般超曲面 $X_d \subset \mathbb{CP}^3$ 的全部拓扑不变量，看懂 Matsumoto $11/8$ 猜想的几何来源；透彻走通 Furuta $10/8$ 定理（2001）的 $\mathrm{Pin}(2)$-等变 Seiberg–Witten 有限维逼近与等变 $K$-理论证明，并了解 Bauer–Furuta 与 Hopkins–Lin–Shi–Xu（2018）将其推进至 $10/8 + 4$ 的现代前沿。
> **后续衔接**：[第 13 章 四维流形植物学：Kirby 演算、纽结手术与 Cork](./13-four-manifold-botany-kirby-calculus-knot-surgery-corks.md)（回答“地理学地图上的每一个格点，究竟栖息着多少个互不微分同胚的光滑四维流形？”）。

---

## 1. 一句话总结

**在 Freedman 证明所有整幺模二次型皆可由单连通拓扑四维流形实现之后，“哪些格点能被光滑四维流形占领”便构成了四维流形地理学（Geography）：奇型已被 Donaldson 对角化定理彻底扫清，偶型则被 Rokhlin 定理（$\sigma \equiv 0 \pmod{16}$）锁进 $\pm 2p\,E_8 \oplus q\,H$ 的二维方阵；$K3$ 曲面划出 $q \ge 3p$（即 $b_2 \ge \frac{11}{8}\lvert\sigma\rvert$）的已知大陆边缘，而 Furuta 借助 Seiberg–Witten 方程隐藏的 $\mathrm{Pin}(2)$ 对称性与等变 $K$-理论把禁区推到 $q \ge 2p + 1$（即 $b_2 \ge \frac{10}{8}\lvert\sigma\rvert + 2$），两者之间不断扩张的狭长无人区至今仍是 *Post-Millennium Problem 6* 的核心悬案。**

---

## 2. 不定幺模二次型分类与“地理学”问题陈述

### 2.1 相交形式的三大代数不变量

设 $M$ 是一个闭、连通、可定向且**单连通**（$\pi_1(M) = \{1\}$）的四维流形。由万有系数定理与 Poincaré 对偶（[第 3 章](./03-homology-and-cohomology.md)），$H_1(M;\mathbb{Z}) = H_3(M;\mathbb{Z}) = 0$，且第二同调群 $H_2(M;\mathbb{Z}) \cong H^2(M;\mathbb{Z}) \cong \mathbb{Z}^{b_2}$ 是无挠自由阿贝尔群，其秩即为第二 Betti 数 $b_2 = b_2(M)$。流形的全部同伦与拓扑骨架几乎浓缩在**相交形式（intersection form）**之中：

$$Q_M\colon H_2(M;\mathbb{Z}) \times H_2(M;\mathbb{Z}) \longrightarrow \mathbb{Z}, \qquad Q_M(x, y) := \langle \mathrm{PD}(x) \smile \mathrm{PD}(y),\, [M] \rangle,$$

等价地，对上同调类 $\alpha, \beta \in H^2(M;\mathbb{Z})$ 有 $Q_M(\alpha, \beta) = \langle \alpha \smile \beta, [M] \rangle$。由于在四维中杯积对偶于二维闭链的横截交点计数，且 Poincaré 对偶 $\mathrm{PD}\colon H^2(M;\mathbb{Z}) \xrightarrow{\sim} H_2(M;\mathbb{Z}) \cong \operatorname{Hom}(H^2(M;\mathbb{Z}), \mathbb{Z})$ 是整系数群同构，对称双线性型 $Q_M$ 在任意整基下的 Gram 矩阵满足 $\det(Q_M) = \pm 1$，称为**幺模（unimodular）**对称双线性型。

任意实系数对称非退化二次型 $(L \otimes \mathbb{R}, Q)$ 在 $\mathbb{R}$ 上可对角化为 $b_2^+$ 个 $+1$ 与 $b_2^-$ 个 $-1$。而在整数环 $\mathbb{Z}$ 上，一个幺模二次型 $(L, Q)$ 拥有三个最基本的整合同不变量：

**1. 秩（rank）**：$b_2(Q) = \operatorname{rk}(L) = b_2^+ + b_2^-$。

**2. 符号差（signature）**：$\sigma(Q) = b_2^+ - b_2^-$。当 $b_2^+ = 0$ 或 $b_2^- = 0$（即 $\lvert\sigma(Q)\rvert = b_2(Q)$）时称 $Q$ 为**定号（definite）**（分别称为负定或正定）；当 $b_2^+ \gt 0$ 且 $b_2^- \gt 0$ 时称 $Q$ 为**不定（indefinite）**。改变流形 $M$ 的定向将 $Q_M$ 变为 $-Q_M$，从而使 $(b_2^+, b_2^-)$ 互换、$\sigma(M) \mapsto -\sigma(M)$。

**3. 奇偶型（type / parity）**：若对所有 $x \in L$ 都有 $Q(x, x) \equiv 0 \pmod 2$，称 $Q$ 为**偶型（even）**；若存在某个 $x \in L$ 使 $Q(x, x)$ 为奇数，称 $Q$ 为**奇型（odd）**。

在本章中，为了与[第 10 章](./10-four-manifolds-exotic-r4-donaldson-seiberg-witten.md)的符号保持完全一致，我们统一采用如下标准记号：
- $\langle +1\rangle$ 与 $\langle -1\rangle$ 分别表示 $1 \times 1$ 矩阵 $(+1)$ 与 $(-1)$，对应 $\mathbb{CP}^2$ 与 $\overline{\mathbb{CP}^2}$；
- **双曲平面（hyperbolic plane）** $H := \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，秩为 $2$、偶型、$\sigma(H) = 0$，对应 $S^2 \times S^2$；
- **$E_8$ 格**仍取[第 10 章](./10-four-manifolds-exotic-r4-donaldson-seiberg-witten.md)的**正定** Cartan 矩阵（对角元全为 $+2$，$\det E_8 = 1$，$\sigma(E_8) = +8$），因此其反号 **$-E_8$** 为**负定**偶幺模 $8 \times 8$ 矩阵（对角元全为 $-2$，$\sigma(-E_8) = -8$）。需要留意的是，四维拓扑文献（如 Gompf–Stipsicz）中常直接把负定矩阵记作 $E_8$；本章显式保留负号写作 $-E_8$，既与第 10 章衔接无歧义，也能一眼看清符号差的正负。

### 2.2 特征元素与 van der Blij 恒等式：为何偶幺模格必满足 $8 \mid \sigma$？

设 $(L, Q)$ 是任意整幺模对称双线性型。考察映射 $x \mapsto Q(x, x) \bmod 2$。由双线性展开

$$Q(x + y, x + y) = Q(x, x) + 2 Q(x, y) + Q(y, y) \equiv Q(x, x) + Q(y, y) \pmod 2,$$

可知 $x \mapsto Q(x, x) \bmod 2$ 是群同态 $L \to \mathbb{Z}_2$。因为 $Q$ 幺模，$L \xrightarrow{\sim} \operatorname{Hom}(L, \mathbb{Z})$ 是同构，故可将此同态先提升为 $L \to \mathbb{Z}$，从而必存在向量 $w \in L$ 满足

$$Q(w, x) \equiv Q(x, x) \pmod 2 \qquad \forall\, x \in L.$$

这样的 $w \in L$ 称为 $(L, Q)$ 的**特征元素（characteristic element）**。若 $w' \in L$ 也是特征元素，则对一切 $x \in L$ 有 $Q(w' - w, x) \equiv 0 \pmod 2$，再由幺模性知 $w' - w = 2u$（$u \in L$）。据此计算 $Q(w', w')$：

$$Q(w', w') = Q(w + 2u, w + 2u) = Q(w, w) + 4\bigl(Q(w, u) + Q(u, u)\bigr).$$

由于 $Q(w, u) \equiv Q(u, u) \pmod 2$，括号内的整数 $Q(w, u) + Q(u, u)$ 恒为偶数，故 $4\bigl(Q(w, u) + Q(u, u)\bigr) \equiv 0 \pmod 8$！这证明了**模 $8$ 剩余类 $Q(w, w) \bmod 8$ 不依赖于特征元素 $w$ 的选取**，是幺模格的固有代数不变量。

更进一步，它精确等于格的符号差模 $8$：

**定理（van der Blij 引理）**：对任意整幺模对称双线性型 $(L, Q)$ 及其任意特征元素 $w \in L$，恒有

$$Q(w, w) \equiv \sigma(Q) \pmod 8.$$

特别地，若 $(L, Q)$ 是**偶型**的，则 $w = 0$ 就是一个特征元素，代入上式立刻得到

$$\sigma(Q) \equiv 0 \pmod 8.$$

（这与[数论第 7 章补篇](../../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)从模形式角度推出的经典结论遥相呼应：一个秩为 $n$ 的正定偶幺模格，其 $\theta$-级数是 $\mathrm{SL}_2(\mathbb{Z})$ 的权 $n/2$ 模形式，而 $\mathrm{SL}_2(\mathbb{Z})$ 仅在权为 $4$ 的倍数时有满足变换律的格 $\theta$-级数，从而迫使 $8 \mid n$！下文证明奇不定对角化后，我们将顺手给出 van der Blij 引理的三行纯代数证明，不依赖任何模形式。）

### 2.3 Serre / Milnor–Husemoller 不定幺模二次型分类定理

整数环 $\mathbb{Z}$ 上的**定号**幺模格极其野蛮：随秩增大，不等价的正定偶幺模格数目按 Smith–Minkowski–Siegel 质量公式呈超指数爆炸（秩 $8$ 有 $1$ 个即 $E_8$，秩 $16$ 有 $2$ 个，秩 $24$ 有 $24$ 个 Niemeier 格，秩 $32$ 超过 $10^9$ 个！）。然而，一旦放宽为**不定**幺模格，所有狂野的算术复杂性瞬间瓦解：

**定理（Serre / Milnor–Husemoller 不定幺模二次型分类定理）**：任意**不定**整幺模对称双线性型 $(L, Q)$ 被其秩 $b_2$、符号差 $\sigma$ 与奇偶型**唯一决定**（在 $\mathbb{Z}$-同构意义下）：

**1. 奇不定情形**：

$$Q \;\cong\; b_2^+\langle +1\rangle \oplus b_2^-\langle -1\rangle \qquad (b_2^+ \ge 1,\; b_2^- \ge 1).$$

**2. 偶不定情形**：符号差必满足 $\sigma = \pm 8k$（$k \ge 0$），设 $q = \min(b_2^+, b_2^-) \ge 1$，则

$$Q \;\cong\; \pm k\,E_8 \oplus q\,H \qquad (k \ge 0,\; q \ge 1).$$

**核心证明脉络（三步拆解）**：

**第一步：迷向向量与双曲平面剥离。** 由数论中的 Meyer 定理（秩 $\ge 5$ 的不定有理二次型必非平凡表零）与低秩 $2, 3, 4$ 的 Hasse–Minkowski 局部分析，任意秩 $\ge 2$ 的**不定幺模**二次型 $(L, Q)$ 都存在本原的非零迷向向量 $v \in L$（即 $Q(v, v) = 0$ 且 $v$ 不能被大于 $1$ 的整数整除）。由幺模性，存在 $u \in L$ 使 $Q(u, v) = 1$。记 $P = \mathbb{Z} u \oplus \mathbb{Z} v$，其 Gram 矩阵为 $\begin{pmatrix} a & 1 \\ 1 & 0 \end{pmatrix}$（$a = Q(u, u)$），行列式为 $-1$，故 $P$ 自身幺模且正交劈裂出直和项：

$$L = P \oplus P^\perp.$$

将 $u$ 替换为 $u' = u - m v$ 后，$Q(u', u') = a - 2m$。若 $a$ 为偶数，取 $m = a/2$ 得 $P \cong H$；若 $a$ 为奇数，取 $m = (a-1)/2$ 得 $Q(u', u') = 1$，再取基 $(u',\; u' - v)$ 得 $P \cong \langle +1\rangle \oplus \langle -1\rangle$！

**第二步：奇偶混合的化简恒等式。** 若整体格为奇型且某步剥出双曲平面 $H$，只要正交补中含 $\langle +1\rangle$ 或 $\langle -1\rangle$，便立刻可用如下显式整幺模变换把 $H$ 吞并成对角型：

$$H \oplus \langle +1\rangle \;\cong\; \langle +1\rangle \oplus \langle +1\rangle \oplus \langle -1\rangle.$$

验证只需三行：设 $e, f$ 为 $H$ 的标准基（$e^2 = f^2 = 0, e\cdot f = 1$），$g$ 为 $\langle +1\rangle$ 的生成元（$g^2 = 1$）。取新基

$$v_1 = e + g, \qquad v_2 = f - g, \qquad v_3 = e - f + g.$$

直接算内积：$v_1^2 = 1$，$v_2^2 = 1$，$v_3^2 = -2 + 1 = -1$，且 $v_1\cdot v_2 = 1 - 1 = 0$，$v_1\cdot v_3 = -1 + 1 = 0$，$v_2\cdot v_3 = 1 - 1 = 0$；过渡矩阵 $\begin{pmatrix} 1 & 0 & 1 \\ 0 & 1 & -1 \\ 1 & -1 & 1 \end{pmatrix}$ 的行列式为 $-1$，确为 $\mathbb{Z}$-同构！同理取反号得 $H \oplus \langle -1\rangle \cong \langle +1\rangle \oplus \langle -1\rangle \oplus \langle -1\rangle$。（在拓扑上，这正是著名的微分同胚 $(S^2 \times S^2) \# \mathbb{CP}^2 \cong 2\mathbb{CP}^2 \# \overline{\mathbb{CP}^2}$ 的代数影子！）

结合第一步对秩的归纳，即可完成**奇不定**情形的对角化（先对低秩情形用归纳剥离 $\langle +1\rangle\oplus\langle -1\rangle$ 或 $H$，只要奇不定格的秩降到最小，正交补要么仍为不定、要么为秩 $\le 7$ 的定号格；而由 Hermite 常数 $\gamma_n \lt 2$（$n \le 7$）可知所有秩 $\le 7$ 的定号幺模格都自带单位向量 $\pm 1$ 并彻底对角化！）。

**第三步：立刻反推 van der Blij 引理与偶不定唯一性。** 既然一切奇不定幺模格皆可对角化，任取一个整幺模格 $(L, Q)$（无论定号或不定、偶型或奇型），构造稳定化格

$$L' := L \oplus \langle +1\rangle \oplus \langle -1\rangle.$$

则 $L'$ 必定是**奇不定**的，且 $\sigma(L') = \sigma(L)$！由奇不定对角化，$L' \cong (b_2^+ + 1)\langle +1\rangle \oplus (b_2^- + 1)\langle -1\rangle$。在这组对角基下，全 $1$ 向量 $w'_{\mathrm{diag}} = (1, \dots, 1)$ 显然是特征元素，且自交数为 $(b_2^+ + 1) - (b_2^- + 1) = \sigma(L)$。另一方面，若 $w \in L$ 是 $L$ 的特征元素，则 $(w, 1, 1) \in L'$ 也是 $L'$ 的特征元素，其自交数为 $Q(w, w) + 1 - 1 = Q(w, w)$。由模 $8$ 不变性立刻得出

$$Q(w, w) \equiv Q'(w'_{\mathrm{diag}}, w'_{\mathrm{diag}}) = \sigma(L) \pmod 8!$$

这就无循环地证毕了 van der Blij 引理与偶幺模格的 $8 \mid \sigma$！最后，对于偶不定幺模格，利用无理数格理论中的 Eichler / Kneser 强逼近（或 Milnor–Husemoller 对不定偶格按 $(b_2^+, b_2^-)$ 的唯一性定理），给定 $(b_2^+, b_2^-)$ 与偶性，同构类至多唯一；由于 $\sigma = b_2^+ - b_2^- = \pm 8k$ 且 $q = \min(b_2^+, b_2^-) \ge 1$，模型格 $\pm k\,E_8 \oplus q\,H$ 恰好匹配相同的 $(b_2^+, b_2^-)$ 且为偶幺模格，故必然与 $Q$ 同构！

### 2.4 光滑四维流形“地理学”问题的精确压缩

现在把[第 10 章](./10-four-manifolds-exotic-r4-donaldson-seiberg-witten.md)的两座丰碑与不定幺模分类定理摆在一起，就能把**闭单连通光滑四维流形的地理学问题（Geography Problem）**——即“哪些整幺模二次型 $Q$ 可以实现为某个闭单连通**光滑**四维流形 $M$ 的相交形式 $Q_M$？”——瞬间压缩到最精炼的核心：

1. **拓扑流形世界（Freedman 定理，1982）**：**全部**整幺模二次型 $Q$ 都可以实现为闭单连通拓扑四维流形的相交形式（偶型对应唯一同胚类；奇型对应恰好两个同胚类，由 Kirby–Siebenmann 障碍 $\mathrm{ks}(M) \in \mathbb{Z}_2$ 区分）。
2. **定号光滑世界（Donaldson 对角化定理，1983）**：光滑单连通四维流形的**定号**相交形式必在 $\mathbb{Z}$ 上可对角化为 $m\langle +1\rangle$ 或 $n\langle -1\rangle$。这一记重拳瞬间**处决了全部非标准定号格**——包括所有偶定号格（$E_8$、$2E_8$、24 个 Niemeier 格……）以及所有不可对角化的奇定号格（如 $E_8 \oplus \langle +1\rangle$）！
3. **奇不定光滑世界**：由分类定理，任何奇不定幺模二次型必为 $m\langle +1\rangle \oplus n\langle -1\rangle$（$m, n \ge 1$），而它直接被光滑流形 $m\,\mathbb{CP}^2 \# n\,\overline{\mathbb{CP}^2}$ 实现！加上定号情形的 $m\,\mathbb{CP}^2$ 与 $n\,\overline{\mathbb{CP}^2}$，**奇型光滑四维流形的地理学已彻底完结！**
4. **偶不定光滑世界**：剔除已被 Donaldson 定理排除的偶定号情形（除平凡流形 $S^4$ 对应 $k = q = 0$ 外），所有候选偶型相交形式只能落在二维整格点族

$$Q_M \;\cong\; \pm k\,E_8 \oplus q\,H \qquad (k \ge 0,\; q \ge 1)$$

之中！（定向翻转只改变 $\pm$ 号，故不失一般性总可定向使 $\sigma(M) \le 0$，写成 $-k\,E_8 \oplus q\,H$。）

| 相交形式类别 | 全部幺模二次型（拓扑可实现） | 光滑可实现性现状 |
| --- | --- | --- |
| 奇定号 | $\pm n\langle +1\rangle$ 及高秩非标准奇定号格 | **已完全解决**（Donaldson：仅标准对角型 $\pm n\langle +1\rangle$，由 $\pm n\mathbb{CP}^2$ 实现） |
| 奇不定 | $m\langle +1\rangle \oplus n\langle -1\rangle$（$m, n \ge 1$） | **已完全解决**（全部可由 $m\mathbb{CP}^2 \# n\overline{\mathbb{CP}^2}$ 实现） |
| 偶定号（非空） | $\pm E_8$、$\pm 2E_8$、Niemeier 格等 | **已完全解决**（Donaldson：全部不可光滑化！） |
| 偶不定 | $\pm k\,E_8 \oplus q\,H$（$k \ge 0, q \ge 1$） | **核心未解之谜！** Rokhlin 筛去奇 $k$；$11/8$ 猜想悬而未决 |

由此，光滑单连通四维流形地理学的全部悬念归结为一句极其干净的问题：**在二维整数网格 $(k, q) \in \mathbb{Z}_{\ge 0} \times \mathbb{Z}_{\ge 1}$ 中，究竟哪些点所对应的 $-k\,E_8 \oplus q\,H$ 能被光滑闭单连通四维流形实现？**

---

## 3. 自旋结构（Spin）与 Rokhlin 定理：为何 $E_8$ 系数必为偶数 $2p$？

早在 Freedman 与 Donaldson 之前整整三十年，苏联数学家 Vladimir Rokhlin（1952）就已经在偶不定网格上劈出了第一道惊人的光滑禁令：**$k$ 绝不可能是奇数！** 要看透这道禁令，我们必须先理解偶型相交形式背后的微分几何灵魂——**自旋结构（Spin structure）**。

### 3.1 自旋群 $\mathrm{Spin}(4) \cong \mathrm{SU}(2)_+ \times \mathrm{SU}(2)_-$ 与第二 Stiefel–Whitney 类 $w_2(TM)$

把四维欧氏空间 $\mathbb{R}^4$ 认同为四元数体 $\mathbb{H} = \{x_0 + x_1 i + x_2 j + x_3 k\}$，欧氏范数即四元数模长 $\lvert x\rvert^2 = x \bar{x}$。单位四元数群 $\mathrm{Sp}(1) \cong \mathrm{SU}(2) \cong S^3$ 分别从左、右乘在 $\mathbb{H}$ 上，定义保范数保定向的李群同态：

$$\rho\colon \mathrm{SU}(2)_+ \times \mathrm{SU}(2)_- \longrightarrow \mathrm{SO}(4), \qquad \rho(q_+, q_-)(x) = q_+\, x\, \overline{q_-}.$$

容易验证 $\rho$ 是满射，其核恰好为两元中心 $\{(+1, +1), (-1, -1)\} \cong \mathbb{Z}_2$。因为 $\mathrm{SU}(2) \times \mathrm{SU}(2) \cong S^3 \times S^3$ 是单连通的，这正是 $\mathrm{SO}(4)$ 的万有双重覆叠群：

$$1 \longrightarrow \mathbb{Z}_2 \longrightarrow \mathrm{Spin}(4) \cong \mathrm{SU}(2)_+ \times \mathrm{SU}(2)_- \xrightarrow{\;\rho\;} \mathrm{SO}(4) \longrightarrow 1.$$

设 $M$ 是可定向光滑黎曼四维流形，$P_{\mathrm{SO}(4)} \to M$ 是其定向标准正交标架主丛（[第 5 章](./05-fiber-bundles-connections-gauge.md)）。所谓 $M$ 上的一个**自旋结构（Spin structure）**，就是把 $P_{\mathrm{SO}(4)}$ 提升为一个 $\mathrm{Spin}(4)$-主丛 $P_{\mathrm{Spin}(4)} \to M$（伴随等变双重覆叠 $P_{\mathrm{Spin}(4)} \to P_{\mathrm{SO}(4)}$）。把上述短正合列取 Čech 非阿贝尔上同调长正合列：

$$H^1(M;\mathbb{Z}_2) \longrightarrow H^1\bigl(M;\mathrm{Spin}(4)\bigr) \longrightarrow H^1\bigl(M;\mathrm{SO}(4)\bigr) \xrightarrow{\;w_2\;} H^2(M;\mathbb{Z}_2).$$

连接同态把切丛 $TM$ 映到的 $\mathbb{Z}_2$ 上同调类，正是**第二 Stiefel–Whitney 类 $w_2(TM) \in H^2(M;\mathbb{Z}_2)$**！由此得到自旋流形的基本判据：
- $M$ 存在自旋结构 $\iff w_2(TM) = 0 \in H^2(M;\mathbb{Z}_2)$；
- 若存在，全体同构意义下的自旋结构构成 $H^1(M;\mathbb{Z}_2)$ 上的主齐性空间（torsor）。特别地，**单连通**流形满足 $H^1(M;\mathbb{Z}_2) = 0$，因此若它可自旋，其自旋结构**唯一**！

### 3.2 Wu 公式：单连通情形下 $w_2(TM) = 0 \iff Q_M$ 为偶型

为何纯拓扑的“相交形式为偶型”竟与微分几何的“切丛可自旋提升”等价？桥梁是吴文俊（Wen-Tsun Wu）在 1950 年发现的 **Wu 公式**。

在任意闭可定向四维流形 $M$ 上，Steenrod 平方 $\mathrm{Sq}^2\colon H^2(M;\mathbb{Z}_2) \to H^4(M;\mathbb{Z}_2)$ 恰好就是杯平方 $\mathrm{Sq}^2(\bar{x}) = \bar{x} \smile \bar{x}$。由 $\mathbb{Z}_2$-系数 Poincaré 对偶，存在唯一的 **Wu 类** $v_2 \in H^2(M;\mathbb{Z}_2)$ 使对所有 $\bar{x} \in H^2(M;\mathbb{Z}_2)$ 有

$$\langle v_2 \smile \bar{x},\, [M] \rangle = \langle \mathrm{Sq}^2(\bar{x}),\, [M] \rangle = \langle \bar{x} \smile \bar{x},\, [M] \rangle \in \mathbb{Z}_2.$$

Wu 公式给出 Stiefel–Whitney 类与 Wu 类的普适关系 $w_k(TM) = \sum_{i+j=k} \mathrm{Sq}^i(v_j)$。对于可定向流形，$v_1 = w_1(TM) = 0$，且 $v_0 = 1$（从而 $\mathrm{Sq}^2(v_0) = 0$），故 $k = 2$ 退化为极其简洁的恒等式 $w_2(TM) = v_2$！代入上式即得：

$$\langle w_2(TM) \smile \bar{x},\, [M] \rangle = \langle \bar{x} \smile \bar{x},\, [M] \rangle \pmod 2 \qquad \forall\, \bar{x} \in H^2(M;\mathbb{Z}_2).$$

现在假设 $M$ **单连通**（更一般地，只要 $H_1(M;\mathbb{Z})$ 无 $2$-挠）。由万有系数定理，$H^2(M;\mathbb{Z})$ 无挠且模 $2$ 约化 $H^2(M;\mathbb{Z}) \to H^2(M;\mathbb{Z}_2)$ 是满射。因此：
- 任意满足 $w \equiv w_2(TM) \pmod 2$ 的整类 $w \in H^2(M;\mathbb{Z})$，对一切 $x \in H^2(M;\mathbb{Z})$ 都满足 $Q_M(w, x) \equiv Q_M(x, x) \pmod 2$——换言之，**$w_2(TM)$ 的整提升正是相交形式 $Q_M$ 的特征元素！**（在[第 10 章](./10-four-manifolds-exotic-r4-donaldson-seiberg-witten.md)的 Seiberg–Witten 理论里，这些整提升 $c_1(L) \equiv w_2(TM) \pmod 2$ 正对应着全体 $\mathrm{Spin}^c$ 结构的行列式线丛！）
- 特别地，由非退化性，

$$w_2(TM) = 0 \;\Longleftrightarrow\; \forall\, x \in H^2(M;\mathbb{Z}),\; Q_M(x, x) \equiv 0 \pmod 2 \;\Longleftrightarrow\; Q_M \text{ 为偶型!}$$

> **精细警示**：若 $M$ 不单连通且 $H^2(M;\mathbb{Z})$ 含 $2$-挠，则“相交形式为偶型”**不再等价于**自旋！最著名的反例是代数几何中的 **Enriques 曲面** $S = K3 / \tau$（由 $K3$ 曲面模去一个无不动点对合构成）：它满足 $\pi_1(S) = \mathbb{Z}_2$，$H^2(S;\mathbb{Z}) \cong \mathbb{Z}^{10} \oplus \mathbb{Z}_2$，自由部分上的相交形式是偶型的 $-E_8 \oplus H$（符号差 $\sigma(S) = -8 \not\equiv 0 \pmod{16}$！），但这并不违背下文的 Rokhlin 定理——因为 $w_2(TS)$ 恰好落在非零的 $2$-挠类上，所以 Enriques 曲面**不是**自旋流形！

### 3.3 Rokhlin 定理（1952）：Atiyah–Singer 指标定理与四元数因子 $2$ 的完整证明

**定理（Rokhlin 定理，1952）**：设 $M$ 是闭、可定向、**光滑**的自旋四维流形（特别地，任意闭单连通偶型光滑四维流形）。则其符号差必能被 $16$ 整除：

$$\sigma(M) \equiv 0 \pmod{16}.$$

Rokhlin 当年是通过计算三维标架配边群 $\Omega_3^{\mathrm{Spin}}$ 与高维几何手术艰难证出此定理的。十年之后，**Atiyah–Singer 指标定理**（[第 6 章](./06-characteristic-classes-chern-weil.md)）把它变成了一段堪称现代数学皇冠宝石的短证明——整个证明的核心玄机，藏在 $\mathrm{SU}(2)$ 基本表示的**四元数结构 $J^2 = -1$** 之中！

**完整证明（分三步）**：

**第一步：构造手征 Dirac 算子 $D^+$ 并套用 Atiyah–Singer 公式。** 选定 $M$ 的一个黎曼度规及自旋主丛 $P_{\mathrm{Spin}(4)} \to M$。利用 $\mathrm{Spin}(4) = \mathrm{SU}(2)_+ \times \mathrm{SU}(2)_-$ 的两个自然复二维基本表示，定义正、负手征半旋量丛（chiral spinor bundles）：

$$S^+ := P_{\mathrm{Spin}(4)} \times_{\mathrm{SU}(2)_+} \mathbb{C}^2, \qquad S^- := P_{\mathrm{Spin}(4)} \times_{\mathrm{SU}(2)_-} \mathbb{C}^2.$$

切丛上的 Levi-Civita 联络自然提升为 $P_{\mathrm{Spin}(4)}$ 上的自旋联络 $\nabla$；同时在每一点 $x \in M$，四元数左乘定义 Clifford 乘法 $\gamma\colon T_x M \otimes S^+_x \to S^-_x$（具体地，认同 $T_x M \cong \mathbb{H}$ 与 $S^\pm_x \cong \mathbb{H}$ 后，$\gamma(v)\psi_+ = v \cdot \psi_+$，可验其与 $\mathrm{Spin}(4)$ 作用 $\rho(q_+, q_-)(v) = q_+ v \overline{q_-}$ 完全等变！）。由此得到一阶椭圆微分算子——**正手征 Dirac 算子**：

$$D^+\colon \Gamma(S^+) \longrightarrow \Gamma(S^-), \qquad D^+ \psi := \sum_{a=1}^{4} \gamma(e_a)\,\nabla_{e_a}\psi,$$

其中 $\{e_a\}_{a=1}^4$ 为局部标准正交标架。由 Atiyah–Singer 指标定理（[第 6 章](./06-characteristic-classes-chern-weil.md)），$D^+$ 的复解析指标等于切丛的 $\widehat{A}$-亏格（A-hat genus）：

$$\operatorname{ind}_{\mathbb{C}}(D^+) := \dim_{\mathbb{C}} \ker(D^+) - \dim_{\mathbb{C}} \operatorname{coker}(D^+) = \int_M \widehat{A}(TM).$$

记切丛复化 $TM \otimes \mathbb{C}$ 的形式 Pontryagin 分裂根为 $\pm x_1, \pm x_2$（于是第一 Pontryagin 类 $p_1(TM) = x_1^2 + x_2^2$）。将 $\widehat{A}$-多项式按幂级数展开至 $4$ 次项：

$$\widehat{A}(TM) = \prod_{r=1}^{2} \frac{x_r / 2}{\sinh(x_r / 2)} = \prod_{r=1}^{2} \left(1 - \frac{x_r^2}{24} + \frac{7 x_r^4}{5760} - \cdots\right) = 1 - \frac{x_1^2 + x_2^2}{24} + \cdots = 1 - \frac{p_1(TM)}{24} + \cdots.$$

在四维闭流形 $M$ 上积分，仅留 $4$ 次齐次项：

$$\operatorname{ind}_{\mathbb{C}}(D^+) = -\frac{1}{24} \int_M p_1(TM).$$

**第二步：对接 Hirzebruch 符号差定理。** 另一方面，Hirzebruch 符号差定理给出 $\sigma(M) = \int_M L(TM)$，其中 $L$-多项式展开为

$$L(TM) = \prod_{r=1}^{2} \frac{x_r}{\tanh(x_r)} = \prod_{r=1}^{2} \left(1 + \frac{x_r^2}{3} - \frac{x_r^4}{45} + \cdots\right) = 1 + \frac{p_1(TM)}{3} + \cdots,$$

从而 $\sigma(M) = \frac{1}{3} \int_M p_1(TM)$。把 $\int_M p_1(TM) = 3\sigma(M)$ 代回第一步，立得

$$\operatorname{ind}_{\mathbb{C}}(D^+) = -\frac{3\sigma(M)}{24} = -\frac{\sigma(M)}{8}.$$

（顺带一提：由于左边是整数，这已用纯分析手段重新证出了 $\sigma(M) \equiv 0 \pmod 8$！）

**第三步：四元数结构 $J^2 = -1$ 挤出决定性的因子 $2$！** 仅靠复指标只能拿到 $8 \mid \sigma$，还差最致命的一个因子 $2$——它来自 $\mathrm{SU}(2)$ 表示的**四元数性（quaternionic / pseudoreal）**！

在 $\mathbb{C}^2$ 上定义共轭线性算子（反线性映射）

$$J\colon \mathbb{C}^2 \longrightarrow \mathbb{C}^2, \qquad J(z_1, z_2) := (-\bar{z}_2,\; \bar{z}_1).$$

（若将 $(z_1, z_2) \in \mathbb{C}^2$ 对应为四元数 $z_1 + j z_2 \in \mathbb{H}$，则右乘 $j$ 恰好给出 $(z_1 + j z_2) j = z_1 j + j z_2 j = -\bar{z}_2 + j \bar{z}_1$，对应的坐标正是 $(-\bar{z}_2, \bar{z}_1)$！）直接验证两条核心性质：
- $J$ 是反线性的（$J(\lambda v) = \bar{\lambda}\, J(v)$）且满足 $J^2(z_1, z_2) = J(-\bar{z}_2, \bar{z}_1) = (-z_1, -z_2) = -\mathrm{Id}$，即 **$J^2 = -1$**；
- 对任意 $A = \begin{pmatrix} \alpha & -\bar{\beta} \\ \beta & \bar{\alpha} \end{pmatrix} \in \mathrm{SU}(2)$，直接矩阵相乘：

$$A \cdot J\begin{pmatrix} z_1 \\ z_2 \end{pmatrix} = \begin{pmatrix} \alpha & -\bar{\beta} \\ \beta & \bar{\alpha} \end{pmatrix}\begin{pmatrix} -\bar{z}_2 \\ \bar{z}_1 \end{pmatrix} = \begin{pmatrix} -\alpha\bar{z}_2 - \bar{\beta}\bar{z}_1 \\ -\beta\bar{z}_2 + \bar{\alpha}\bar{z}_1 \end{pmatrix} = J\begin{pmatrix} \alpha z_1 - \bar{\beta} z_2 \\ \beta z_1 + \bar{\alpha} z_2 \end{pmatrix} = J\left(A \begin{pmatrix} z_1 \\ z_2 \end{pmatrix}\right).$$

既然 $J$ 与整个 $\mathrm{SU}(2)_\pm$ 群作用严格对易，它便整体胶合为半旋量丛 $S^+$ 与 $S^-$ 上良定义的全局反线性丛同构 $J\colon S^\pm \to S^\pm$，满足 $J^2 = -\mathrm{Id}$！更进一步，因为自旋联络 $\nabla$ 取值于李代数 $\mathfrak{su}(2)_+ \oplus \mathfrak{su}(2)_-$，而实切向量 $v \in T_x M \cong \mathbb{H}$ 的 Clifford 左乘也与右乘 $j$ 对易，故 $J$ 既与 $\nabla$ 对易、也与实 Clifford 乘法 $\gamma(e_a)$ 对易，从而与整个 Dirac 算子严格对易：

$$D^+ \circ J = J \circ D^+.$$

由此推出：有限维复向量空间 $\ker(D^+)$ 与 $\operatorname{coker}(D^+) \cong \ker(D^-)$ 都保持在 $J$ 之下不变！任何带反线性算子 $J$（满足 $J^2 = -1$）的复向量空间 $V$ 都天然是一个**四元数向量空间**（定义 $(a + b i + c j + d k)\cdot v := (a + bi)v + (c + di) J(v)$），其**复维数必为偶数**（若 $v \ne 0$，则 $v$ 与 $Jv$ 必在 $\mathbb{C}$ 上线性无关：否则若 $Jv = \lambda v$，两边再施 $J$ 得 $-v = J^2 v = \bar{\lambda} Jv = \lvert\lambda\rvert^2 v$，导致 $\lvert\lambda\rvert^2 = -1$，矛盾！按此归纳配对即得 $\dim_{\mathbb{C}} V = 2 \dim_{\mathbb{H}} V \in 2\mathbb{Z}$）。

因此 $\dim_{\mathbb{C}}\ker(D^+)$ 与 $\dim_{\mathbb{C}}\operatorname{coker}(D^+)$ **皆为偶数**！定义四元数指标 $\operatorname{ind}_{\mathbb{H}}(D^+) := \dim_{\mathbb{H}}\ker(D^+) - \dim_{\mathbb{H}}\operatorname{coker}(D^+) \in \mathbb{Z}$，则

$$-\frac{\sigma(M)}{8} = \operatorname{ind}_{\mathbb{C}}(D^+) = 2\,\operatorname{ind}_{\mathbb{H}}(D^+) \in 2\mathbb{Z} \;\Longrightarrow\; \sigma(M) = -16\,\operatorname{ind}_{\mathbb{H}}(D^+) \equiv 0 \pmod{16}! \quad \square$$

### 3.4 Rokhlin 定理对地理学地图的直接冲击

将 Rokhlin 定理施加于第 2.4 节筛出的偶不定候选列表 $\pm k\,E_8 \oplus q\,H$（其符号差为 $\pm 8k$），立即强迫 $16 \mid 8k$，即 **$k = 2p$ 必为偶数**！于是：

**推论**：任意闭、可定向、单连通、偶型（自旋）**光滑**四维流形 $M$（定向使 $\sigma(M) \le 0$），其相交形式必形如

$$Q_M \;\cong\; -2p\,E_8 \oplus q\,H \qquad (p \ge 0,\; q \ge 0, \text{ 且当 } p \ge 1 \text{ 时 } q \ge 1).$$

注意 Rokhlin 定理与 Donaldson 定理的互补威力：
- Donaldson 对角化定理只能排除**定号**的 $-E_8$（$q = 0$），对不定格 $-E_8 \oplus H$、$-E_8 \oplus 100 H$ 等无能为力；
- Rokhlin 定理则一刀砍光了**全部**奇数倍的 $E_8$ 格：无论你加多少份双曲平面 $q\,H$，$-E_8 \oplus q\,H$（以及任意 $-(2m+1)E_8 \oplus q\,H$）**绝对不可能承载任何光滑结构**！（Freedman 造出的对应拓扑流形全是不可光滑化的纯拓扑怪物！）

---

## 4. $K3$ 曲面、椭圆曲面 $E(n)$ 与 $11/8$ 猜想（Post-Millennium Problem 6 上半部）

Rokhlin 定理把偶型光滑四维流形锁进了参数 $(p, q)$ 的网格 $-2p\,E_8 \oplus q\,H$（其中 $\sigma = -16p$，$b_2^+ = q$，$b_2^- = 16p + q$，$b_2 = 16p + 2q$）。现在最紧迫的问题变成：**对 $p = 1$（即 $\sigma = -16$），到底存不存在对应的光滑流形？它最少需要几份双曲平面 $q\,H$？** 答案来自复代数几何里最瑰丽的明星——**$K3$ 曲面**（[代数几何第 11 章](../../algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)）。

### 4.1 亲手算出 $K3$ 曲面的全部拓扑不变量与相交形式

取三维复射影空间 $\mathbb{CP}^3$ 中的光滑四次超曲面（以 Fermat 四次曲面为代表）：

$$K3 := X_4 = \bigl\{ [z_0 : z_1 : z_2 : z_3] \in \mathbb{CP}^3 \;\big|\; z_0^4 + z_1^4 + z_2^4 + z_3^4 = 0 \bigr\}.$$

这是一个复二维（实四维）闭光滑 Kähler 流形。我们分五步把它的全部拓扑不变量从第一性原理算到底：

**第一步：单连通性。** 对光滑超曲面 $X_d \subset \mathbb{CP}^3$，**Lefschetz 超平面定理**指出包含映射 $X_d \hookrightarrow \mathbb{CP}^3$ 在同伦群 $\pi_k$（$k \lt \dim_{\mathbb{C}} X_d = 2$）上诱导同构，故

$$\pi_1(K3) \cong \pi_1(\mathbb{CP}^3) = \{1\}.$$

因此 $K3$ 单连通，$b_1 = b_3 = 0$，Euler 示性数与第二 Betti 数满足 $\chi(K3) = 2 + b_2(K3)$。

**第二步：全 Chern 类与 $c_1(K3) = 0$（自旋偶型！）。** $X_4$ 是超平面线丛 $\mathcal{O}_{\mathbb{CP}^3}(4)$ 的横截零点轨迹，故其法丛为 $N_{K3/\mathbb{CP}^3} \cong \mathcal{O}(4)\rvert_{K3}$。短正合列

$$0 \longrightarrow T K3 \longrightarrow T\mathbb{CP}^3\big\rvert_{K3} \longrightarrow \mathcal{O}(4)\big\rvert_{K3} \longrightarrow 0$$

结合[第 6 章](./06-characteristic-classes-chern-weil.md)的 Whitney 乘积公式与 $c(T\mathbb{CP}^3) = (1 + H)^4$（这里 $H = c_1(\mathcal{O}(1))\rvert_{K3}$），立即给出全 Chern 类：

$$c(TK3) = \frac{(1 + H)^4}{1 + 4H} = (1 + 4H + 6H^2 + \cdots)(1 - 4H + 16 H^2 - \cdots).$$

因为 $\dim_{\mathbb{C}} K3 = 2$，三次及以上上同调类 $H^3 = 0$，展开到 $H^2$ 项精确得到：

$$c_1(TK3) = (4 - 4)H = 0, \qquad c_2(TK3) = (6 - 16 + 16) H^2 = 6 H^2.$$

第一 Chern 类 $c_1(TK3) = 0$ 同时宣告了两大奇迹：在复几何上，$K3$ 是二维 **Calabi–Yau 流形**（典范丛平凡，带 Ricci 平坦度规）；在微分拓扑上，由任意复流形满足 $w_2(TM) \equiv c_1(TM) \pmod 2$，立得 $w_2(TK3) = 0$，故 **$K3$ 是自旋（偶型）单连通四维流形！**

**第三步：算出 $\chi(K3) = 24$ 与 $b_2(K3) = 22$。** 因为 $K3$ 作为 $\mathbb{CP}^3$ 中的四次曲面，其 Poincaré 对偶类为 $[K3] = 4 H_{\mathbb{CP}^3}$，故

$$\int_{K3} H^2 = \int_{\mathbb{CP}^3} (4 H_{\mathbb{CP}^3}) \smile H_{\mathbb{CP}^3}^2 = 4 \int_{\mathbb{CP}^3} H_{\mathbb{CP}^3}^3 = 4.$$

由 Gauss–Bonnet–Chern 定理（Euler 类 $e(TK3) = c_2(TK3)$），

$$\chi(K3) = \int_{K3} c_2(TK3) = 6 \int_{K3} H^2 = 6 \times 4 = 24 \;\Longrightarrow\; b_2(K3) = \chi(K3) - 2 = 22.$$

**第四步：算出 $\sigma(K3) = -16$。** 对任意复向量丛 $E$，其底层实丛的第一 Pontryagin 类满足 $p_1(E) = c_1(E)^2 - 2 c_2(E)$（可由 $c(E \oplus \bar{E}) = (1+c_1+c_2)(1-c_1+c_2) = 1 + (2c_2 - c_1^2) + \cdots$ 与 $p_1 = -c_2(E \otimes \mathbb{C})$ 直接验证）。代入 $c_1 = 0$ 与 $\int_{K3} c_2 = 24$：

$$\int_{K3} p_1(TK3) = \int_{K3} \bigl(c_1^2 - 2 c_2\bigr) = 0 - 2 \times 24 = -48.$$

由 Hirzebruch 符号差定理，

$$\sigma(K3) = \frac{1}{3}\int_{K3} p_1(TK3) = \frac{-48}{3} = -16!$$

（也可以用复曲面的 **Noether 公式** $\chi(\mathcal{O}_X) = \frac{c_1^2 + c_2}{12}$ 交叉验算：$\chi(\mathcal{O}_{K3}) = \frac{0 + 24}{12} = 2$，而 $h^{0,1} = 0$ 故 $h^{0,2} = h^{2,0} = 1$；再由 Hodge 指标定理 $b_2^+ = 2 h^{2,0} + 1 = 3$，$b_2^- = b_2 - b_2^+ = 19$，得 $\sigma = 3 - 19 = -16$，严丝合缝！）

**第五步：锁定相交形式 $Q_{K3}$。** 我们已算出 $K3$ 是单连通、偶型、$b_2^+ = \frac{22 + (-16)}{2} = 3$、$b_2^- = \frac{22 - (-16)}{2} = 19$。由第 2.3 节不定偶型分类定理，$Q_{K3}$ 被**唯一锁定**为：

$$Q_{K3} \;\cong\; -2\,E_8 \oplus 3\,H \qquad \bigl(p = 1,\; q = 3\bigr).$$

计算其第二 Betti 数与符号差绝对值之比：

$$\frac{b_2(K3)}{\lvert\sigma(K3)\rvert} = \frac{22}{16} = \frac{11}{8}!$$

### 4.2 椭圆曲面 $E(n)$ 与已知光滑大陆 $q \ge 3p$

$K3$ 曲面还属于一个更为宏大的单连通光滑复曲面家族——**单连通椭圆曲面 $E(n)$**（$n \ge 1$，纤维为椭圆曲线 $T^2$、底空间为 $\mathbb{CP}^1$，通过将 $n$ 份有理椭圆曲面 $E(1)$ 沿光滑环面纤维作纤维和 $E(n) = E(1) \#_f \cdots \#_f E(1)$ 构成）：
- **$n = 1$**：$E(1) \cong \mathbb{CP}^2 \# 9\overline{\mathbb{CP}^2}$（奇型，$b_2^+ = 1, b_2^- = 9, \chi = 12, \sigma = -8$）；
- **$n = 2$**：$E(2) \cong K3$（偶型，$b_2^+ = 3, b_2^- = 19, \chi = 24, \sigma = -16$）；
- **一般 $n \ge 1$**：拓扑不变量为 $\chi(E(n)) = 12n$、$\sigma(E(n)) = -8n$、$b_2(E(n)) = 12n - 2$、$b_2^+ = 2n - 1$、$b_2^- = 10n - 1$。它的典范类满足 $K_{E(n)} = (n - 2) F$（$F$ 为纤维类），因此**当且仅当 $n = 2p$ 为偶数时，$E(2p)$ 是自旋（偶型）流形**，其相交形式为

$$Q_{E(2p)} \;\cong\; -2p\,E_8 \oplus (4p - 1)\,H \qquad \left(\frac{b_2}{\lvert\sigma\rvert} = \frac{24p - 2}{16p} \xrightarrow{\;p\to\infty\;} \frac{3}{2}\right).$$

有趣的是，对 $p \ge 2$，$E(2p)$ 的双曲平面数目 $q = 4p - 1$ 其实比直接把 $p$ 份 $K3$ 做连通和得到的 $\#_p K3$ 还要“浪费”！直接对 $K3$ 与 $S^2 \times S^2$ 做连通和：

$$M_{p, q} := \bigl(\#_p K3\bigr) \,\#\, \bigl(\#_{q - 3p} (S^2 \times S^2)\bigr) \qquad (q \ge 3p),$$

因为连通和满足相交形式直和 $Q_{X \# Y} \cong Q_X \oplus Q_Y$，所以 $M_{p, q}$ 是光滑闭单连通自旋四维流形，其相交形式恰好是

$$Q_{M_{p, q}} \;\cong\; -2p\,E_8 \oplus q\,H \qquad \text{（全部 } p \ge 0,\; q \ge 3p\text{）!}$$

（注：把流形整体反向定向即得 $+2p\,E_8 \oplus q\,H$。）换句话说，**全部满足 $q \ge 3p$（等价于 $b_2 \ge \frac{11}{8}\lvert\sigma\rvert$）的偶型格点都已经 100% 由光滑四维流形实现！** 令人震撼的是，历经半个多世纪、动用代数几何（复曲面、完全交、分支覆叠）、辛几何（Gompf 辛和）与 Kirby 手术构造，**人类从未构造出哪怕一个突破 $q \lt 3p$ 的单连通自旋光滑四维流形！**（顺带检验：$\mathbb{CP}^3$ 中更高偶数次光滑超曲面 $X_{2m}$ 给出 $b_2/\lvert\sigma\rvert \to 3 \gg 11/8$；在所有复代数曲面中，由于 Bogomolov–Miyaoka–Yau 不等式 $c_1^2 \le 3 c_2$，虽允许一般型非自旋曲面达到更低比值，但一旦加上自旋条件，极小一般型曲面与全部已知单连通自旋构造均未越过 $11/8$ 红线。）

### 4.3 Matsumoto $11/8$ 猜想与地理学地图全景

基于上述惊人现象，Yukio Matsumoto 在 1982 年提出了四维拓扑学最著名的猜想之一，也是 John Baez *Post-Millennium Problem 6*（地理学部分）的核心问题：

**猜想（$11/8$ 猜想 / Matsumoto 1982）**：对任意闭、可定向、单连通、自旋（偶型）的**光滑**四维流形 $M$，必满足

$$b_2(M) \;\ge\; \frac{11}{8}\,\lvert\sigma(M)\rvert.$$

若将 $Q_M$ 记作 $\pm 2p\,E_8 \oplus q\,H$（其中 $\lvert\sigma(M)\rvert = 16p$，$b_2(M) = 16p + 2q$），则此不等式与下面极简洁的整数条件完全等价：

$$16p + 2q \;\ge\; \frac{11}{8}\cdot(16p) = 22p \;\Longleftrightarrow\; q \;\ge\; 3p.$$

如果 $11/8$ 猜想为真，那么闭单连通**光滑**四维流形的地理学就将**彻底终结**：所有光滑可实现的单连通相交形式，恰好是 $S^4$、$\pm\mathbb{CP}^2$、$S^2 \times S^2$ 与 $\pm K3$ 这四种“基本砖块”的连通和所能拼出的全部相交形式！（当然，同一格点上仍有无穷多个彼此同胚却不微分同胚的光滑流形——那就是下一章[第 13 章](./13-four-manifold-botany-kirby-calculus-knot-surgery-corks.md)的**植物学**主题了！）

把迄今的各道边界线画在 $(p, q)$ 地理学坐标平面上，我们可以一目了然地看到人类在偶型地图上推进的战线：

| 地理学边界 / 区域 | $(p, q)$ 刻画（$Q = -2p\,E_8 \oplus q\,H$） | $(b_2, \lvert\sigma\rvert)$ 刻画 | 证明武器与状态 |
| --- | --- | --- | --- |
| 半整数 $p = m + \frac{1}{2}$ | 奇数倍 $E_8$（$-(2m+1)E_8 \oplus qH$） | $\sigma \equiv 8 \pmod{16}$ | **绝对禁区**（Rokhlin 1952，Dirac 指标 + 四元数结构） |
| 横轴 $q = 0$（$p \ge 1$） | 偶定号格 $-2p\,E_8$ | $b_2 = \lvert\sigma\rvert$ | **绝对禁区**（Donaldson 1983，瞬子模空间对角化） |
| $q = 1, 2$（$p \ge 1$） | $-2p\,E_8 \oplus H$、$-2p\,E_8 \oplus 2H$ | $b_2 \le \lvert\sigma\rvert + 4$ | **绝对禁区**（Donaldson 1986–87，高阶 $\mathrm{SU}(2)$ 瞬子障碍） |
| $1 \le q \le 2p$（$p \ge 1$） | Furuta $10/8$ 线下方与线上 | $b_2 \le \frac{10}{8}\lvert\sigma\rvert$ | **绝对禁区**（Furuta 2001，$\mathrm{Pin}(2)$-等变 SW 有限维逼近） |
| $2p + 1 \le q \le 3p - 1$ | **神秘无人区（狭长地带）** | $\frac{10}{8}\lvert\sigma\rvert + 2 \le b_2 \lt \frac{11}{8}\lvert\sigma\rvert$ | **核心战场！** $p=2, q=5$ 后被 $KO$-理论排除；$p \ge 3$ 仍大面积开放 |
| $q \ge 3p$ | $11/8$ 猜想线及其上方 | $b_2 \ge \frac{11}{8}\lvert\sigma\rvert$ | **已全部占领**（$(\#_p K3)\#_{q-3p}(S^2\times S^2)$ 构造实现） |

请特别仔细验算 $p = 1$ 与 $p = 2$ 这两列小格点！
- **当 $p = 1$（$\lvert\sigma\rvert = 16$）时**：Furuta 的下界 $q \ge 2p + 1$ 给出 $q \ge 2(1) + 1 = \mathbf{3}$，恰好等于 $11/8$ 猜想的 $3p = 3$！这说明 **Furuta（2001）已经一举彻底解决了 $p = 1$（$\lvert\sigma\rvert = 16$）情形的 $11/8$ 猜想**（$-2E_8 \oplus H$ 与 $-2E_8 \oplus 2H$ 皆不可能光滑化，最小光滑实现正是 $K3$ 的 $-2E_8 \oplus 3H$）！
- **当 $p = 2$（$\lvert\sigma\rvert = 32$）时**：Furuta（2001）的 $10/8 + 2$ 界给出 $q \ge 2(2) + 1 = 5$，而 $11/8$ 猜想预言 $q \ge 3(2) = 6$（由 $\#_2 K3$ 实现）。因此，**夹在 Furuta 2001 年原始 $10/8$ 定理与 $11/8$ 猜想之间的首个最小候选相交形式，正是 $(p, q) = (2, 5)$，即 $-4E_8 \oplus 5H$**（$b_2 = 42, \lvert\sigma\rvert = 32$）！（下一节我们将看到，随后借助更精细的 $\mathrm{Pin}(2)$-等变实 $KO$-理论，Furuta–Kametani–Matsue 与 Hopkins–Lin–Shi–Xu 把截距进一步推高到 $10/8 + 4$，连带排除了 $(2, 5)$；但到了 $p = 3$ 时仍有 $(3, 8)$ 等候选，且对任意大 $p$，无人区宽度 $p - 2$ 依然随 $p$ 线性膨胀！）

---

## 5. Furuta 的 $10/8$ 定理（2001）：$\mathrm{Pin}(2)$-等变 Seiberg–Witten 有限维逼近

### 5.1 为什么普通的整数值 Seiberg–Witten 不变量拿 $10/8$ 毫无办法？

回顾[第 10 章](./10-four-manifolds-exotic-r4-donaldson-seiberg-witten.md)：1994 年 Seiberg–Witten 方程横空出世，以极短的证明横扫了 Donaldson 对角化定理与 Thom 猜想。既然如此，为何大家不直接算整数值 Seiberg–Witten 不变量 $\mathrm{SW}(M, \mathfrak{s}) \in \mathbb{Z}$ 来证明 $10/8$ 甚至 $11/8$？

致命障碍在于**连通和消失定理（connected sum vanishing theorem）**：若闭四维流形可分解为 $M = M_1 \# M_2$，且**两边都满足 $b_2^+(M_1) \ge 1$ 与 $b_2^+(M_2) \ge 1$**，则 $M$ 上所有 $\mathrm{Spin}^c$ 结构的普通整数值 Seiberg–Witten 不变量**恒为零**！

其物理与几何机理极其清晰：把连接 $M_1$ 和 $M_2$ 的颈部 $S^3 \times [-T, T]$ 拉长（$T \to \infty$）。因为 $S^3$ 带有严格正标量曲率度规（$R \gt 0$），由[第 10 章](./10-four-manifolds-exotic-r4-donaldson-seiberg-witten.md)的 Weitzenböck 极值原理，有限能量磁单极子在颈部必须指数衰减到平凡旋量 $\psi = 0$（可约平联络）。但在把两侧解沿颈部粘合时，两边的常数 $U(1)$ 规范群各自独立作用，使得解空间被迫带上一个自由的 $S^1$-粘合参数——更精确地说，当 $b_2^+(M_i) \ge 1$ 时两侧泛型扰动下皆无任何可约解，拉伸极限下模空间要么为空、要么带有无不动点 $S^1$-作用，导致带符号点数计数 $\mathrm{SW}(M, \mathfrak{s}) \equiv 0$！

这意味着：就连我们明知存在且无比重要的 $\#_2 K3$（$p = 2, q = 6$），其普通 SW 不变量都已经全线归零！更别提对假想流形 $-4E_8 \oplus 4H$ 算 $\mathrm{SW}$ 了——普通 SW 不变量仅仅抽取了模空间的“0 维点数（或上同调配对数）”，把无穷维映射里蕴含的丰富**等变同伦信息**白白扔进了垃圾桶！

### 5.2 Furuta（2001）的天才跃迁：把 Seiberg–Witten 方程还原为 $\mathrm{Pin}(2)$-等变球面映射

1995 年宣布、2001 年正式发表在 *Math. Res. Lett.* 的传奇论文中，**Mikio Furuta** 做出了一个改变整个规范场拓扑学范式的惊天跃迁：**不要急着去数解空间 $\mathcal{F}^{-1}(0)$ 有几个点，而是直接保留整个 Seiberg–Witten 非线性映射 $\mathcal{F}\colon \mathcal{V} \to \mathcal{W}$ 本身的拓扑类型，并榨干自旋流形上隐藏的 $\mathrm{Pin}(2)$ 对称群！**

**定理（Furuta $10/8$ 定理，2001）**：设 $M$ 是闭、可定向、光滑的自旋四维流形，满足 $b_1(M) = 0$ 且 $\sigma(M) = -16p \lt 0$（$p \ge 1$）。则必有

$$b_2^+(M) \;\ge\; 2p + 1,$$

等价地（利用 $b_2 = b_2^+ + b_2^- = 2b_2^+ - \sigma = 2b_2^+ + 16p$），

$$b_2(M) \;\ge\; \frac{10}{8}\,\lvert\sigma(M)\rvert + 2.$$

下面我们完整走通 Furuta 证明的四道绝妙关口！

#### 关口 1：把自旋 Seiberg–Witten 方程写成“椭圆线性算子 + 紧二次项”

因为 $M$ 是自旋流形，选定自旋结构（即行列式线丛 $L = \underline{\mathbb{C}}$ 平凡的 $\mathrm{Spin}^c$ 结构，参考联络取平凡平联络 $A_0$）。任意 $\mathrm{Spin}^c$ 联络可写成 $A = A_0 + i a$，其中 $a \in \Omega^1(M)$ 是实 $1$-形式，场强为 $F_A = i\,\mathrm{d}a$。为消除无穷维规范群 $\mathcal{G} = \operatorname{Map}(M, U(1))$ 的冗余，因 $b_1(M) = 0$，只需施加 **Coulomb 规范条件** $\mathrm{d}^* a = 0$，便将整个规范群精确消约到**常数 $U(1)$ 相位群**！

把 Coulomb 规范方程与 Seiberg–Witten 方程并排写成单个映射（在适当 Sobolev 完备化 $L^2_k \to L^2_{k-1}$ 之间）：

$$\mathcal{F} = L + C\colon \mathcal{V} \longrightarrow \mathcal{W},$$

其中源空间与目标空间分别为

$$\mathcal{V} := \Gamma(S^+) \oplus \Omega^1(M), \qquad \mathcal{W} := \Gamma(S^-) \oplus \Omega^2_+(M) \oplus \bigl(\Omega^0(M) / \mathbb{R}\bigr),$$

线性部分 $L$ 与非线性二次项 $C$ 分别为

$$L(\psi, a) = \bigl(D^+\psi,\; \mathrm{d}^+ a,\; \mathrm{d}^* a\bigr), \qquad C(\psi, a) = \bigl(i\gamma(a)\psi,\; -q(\psi),\; 0\bigr).$$

检查线性椭圆算子 $L$ 的解析指标（核与余核之差）：
- **旋量通道** $D^+\colon \Gamma(S^+) \to \Gamma(S^-)$：由第 3.3 节 Rokhlin 证明，其四元数指标精确为

$$\operatorname{ind}_{\mathbb{H}}(D^+) = -\frac{\sigma(M)}{16} = p \gt 0.$$

- **微分形式通道** $(\mathrm{d}^+, \mathrm{d}^*)\colon \Omega^1(M) \to \Omega^2_+(M) \oplus (\Omega^0(M)/\mathbb{R})$：由 Hodge 理论，$\ker(\mathrm{d}^+ \oplus \mathrm{d}^*) = \mathcal{H}^1(M) \cong H^1(M;\mathbb{R}) = 0$（因为 $b_1 = 0$！）；而 $\mathrm{d}^*\colon \Omega^1 \to \Omega^0/\mathbb{R}$ 满射，$\mathrm{d}^+$ 的余核恰好是自对偶调和 $2$-形式空间 $\mathcal{H}^2_+(M) \cong \mathbb{R}^{b_2^+(M)}$！故其**实指标**精确为

$$\operatorname{ind}_{\mathbb{R}}(\mathrm{d}^+ \oplus \mathrm{d}^*) = 0 - b_2^+(M) = -b_2^+(M).$$

#### 关口 2：发现隐藏对称群 $\mathrm{Pin}(2) \subset \mathrm{SU}(2)$

在一般 $\mathrm{Spin}^c$ 流形上，Seiberg–Witten 映射只有常数 $U(1)$ 规范对称性。但当流形是**自旋流形**时，第 3.3 节中让 Rokhlin 定理大放异彩的四元数结构 $J$（满足 $J^2 = -1$、$J(i\psi) = -i J\psi$）赋予了映射一个**更大的非阿贝尔紧李群对称性**——**$\mathrm{Pin}(2)$**：

$$\mathrm{Pin}(2) := U(1) \cup j\,U(1) \;\subset\; \mathrm{Sp}(1) = \mathrm{SU}(2), \qquad j^2 = -1,\quad j\,e^{i\theta} = e^{-i\theta}\,j.$$

$\mathrm{Pin}(2)$ 由两个圆周分支拼成，处于短正合列 $1 \to U(1) \to \mathrm{Pin}(2) \to \mathbb{Z}_2 \to 1$ 之中。它自然作用在 $\mathcal{V}$ 和 $\mathcal{W}$ 上：
- **在旋量 $\Gamma(S^\pm)$ 上**：$e^{i\theta} \in U(1)$ 作普通相位乘 $e^{i\theta}\psi$，$j$ 作四元数反线性映射 $J\psi$。这正是 $\mathrm{Pin}(2)$ 的标准四元数一维（复二维）表示，记作 **$\mathbb{H}$**；
- **在实形式 $\Omega^1, \Omega^2_+, \Omega^0/\mathbb{R}$ 上**：$e^{i\theta} \in U(1)$ 作用平凡（乘以 $+1$），而 **$j$ 作电荷共轭反射 $a \mapsto -a$**（乘以 $-1$）！记这个实一维符号表示为 **$\tilde{\mathbb{R}}$**。

验证非线性二次项 $C(\psi, a) = (i\gamma(a)\psi,\, -q(\psi),\, 0)$ 在 $j$ 作用下的严格等变性：
1. 对 $i\gamma(a)\psi$：把 $(a, \psi)$ 换成 $(-a, J\psi)$，利用 $J$ 反线性且与实 Clifford 乘法 $\gamma(a)$ 对易，两个负号恰好抵消：

$$i\gamma(-a)(J\psi) = -i J\bigl(\gamma(a)\psi\bigr) = J\bigl(i\gamma(a)\psi\bigr)!$$

2. 对二次型 $q(\psi)$：在局部四元数认同下，$q(\psi) \in i\Omega^2_+ \cong \operatorname{Im}\mathbb{H}$ 正比于 $\psi\, i\, \bar{\psi}$。当 $\psi \mapsto J\psi$（右乘 $j$）时，因 $j\,i\,\bar{j} = (-k)(-j) = -i$，立刻得

$$(\psi j)\,i\,\overline{(\psi j)} = -\psi\,i\,\bar{\psi} \;\Longrightarrow\; q(J\psi) = -q(\psi)!$$

这与 $j$ 在 $\Omega^2_+$ 上乘以 $-1$ 丝毫不差！因此，**整个 Seiberg–Witten 映射 $\mathcal{F} = L + C\colon \mathcal{V} \to \mathcal{W}$ 是严格 $\mathrm{Pin}(2)$-等变的！**

#### 关口 3：有限维逼近（Finite-Dimensional Approximation）

由 Rellich 紧嵌入定理，低阶二次项 $C\colon L^2_k \to L^2_{k-1}$ 是**紧算子**；又由 Weitzenböck 极值原理（[第 10 章](./10-four-manifolds-exotic-r4-donaldson-seiberg-witten.md)），$\mathcal{F}^{-1}(0)$ 有全局先验界，严格落在某个足够大半径 $R_0$ 的有界球内。

Furuta 利用椭圆自伴算子 $L^* L$（在 $\mathcal{V}$ 上）与 $L L^*$（在 $\mathcal{W}$ 上）的离散实特征谱，截取所有特征值 $\le \lambda$ 的**有限维** $\mathrm{Pin}(2)$-不变特征子空间 $V_\lambda \subset \mathcal{V}$ 与 $W_\lambda \subset \mathcal{W}$：
- 对于非零特征值 $\mu \in (0, \lambda]$，$L$ 在对应的特征子空间之间给出 $\mathrm{Pin}(2)$-等变同构；
- 因此，作为 $\mathrm{Pin}(2)$-表示，$V_\lambda$ 与 $W_\lambda$ 的维数之差完全由零特征子空间（即 $L$ 的解析指标）锁定：

$$V_\lambda \;\cong\; \mathbb{H}^{a + p} \oplus \tilde{\mathbb{R}}^b, \qquad W_\lambda \;\cong\; \mathbb{H}^a \oplus \tilde{\mathbb{R}}^{b + b_2^+},$$

其中 $a, b$ 随截断阈值 $\lambda \to \infty$ 增大，但关键差值 **$(p,\, b_2^+)$ 恒定不变**！

令 $f_\lambda := \operatorname{pr}_{W_\lambda} \circ (L + C)\big\rvert_{V_\lambda}\colon V_\lambda \to W_\lambda$。借助 $C$ 的紧性与全局先验界，Furuta 证明只要选定充分大的半径 $R$ 和充分大的截断 $\lambda \gg 1$，映射 $f_\lambda$ 在边界球面 $S_R(V_\lambda)$ 上处处非零（更强地，将有界球 $B_R(V_\lambda)$ 映进 $W_\lambda$ 且把边界球面映离原点）。对其作一点紧化（即取表示球面 $S^V := V \cup \{\infty\} \cong B(V)/S(V)$），就将无穷维非线性偏微分方程**无损地压缩成了一个有限维 $\mathrm{Pin}(2)$-等变保基点球面映射**：

$$f\colon S^{\mathbb{H}^{a + p} \oplus \tilde{\mathbb{R}}^b} \longrightarrow S^{\mathbb{H}^a \oplus \tilde{\mathbb{R}}^{b + b_2^+}}!$$

并且极其关键的是：**在 $U(1)$-不动点子集 $\{\psi = 0\}$ 上**，二次项 $C(0, a) = 0$ 恒消失，于是限制映射 $f^{U(1)} = L\rvert_{\psi=0}$ 就是**标准的线性等距包含映射**

$$f^{U(1)}\colon S^{\tilde{\mathbb{R}}^b} \hookrightarrow S^{\tilde{\mathbb{R}}^b \oplus \tilde{\mathbb{R}}^{b_2^+}}!$$

（注：由标准球面归一化也可等价视为无零点边界球面映射 $S(\mathbb{H}^{a+p} \oplus \tilde{\mathbb{R}}^b) \to S(\mathbb{H}^a \oplus \tilde{\mathbb{R}}^{b + b_2^+})$，其悬垂正是上述 $S^V \to S^W$。）

#### 关口 4：$\mathrm{Pin}(2)$-等变复 $K$-理论五步秒杀 $b_2^+ \ge 2p + 1$！

现在把几何与偏微分方程彻底放下——剩下的全部工作只是一道纯代数拓扑定理：**只要存在如上 $\mathrm{Pin}(2)$-等变映射 $f\colon S^{\mathbb{H}^{a+p}\oplus\tilde{\mathbb{R}}^b} \to S^{\mathbb{H}^a\oplus\tilde{\mathbb{R}}^{b+b_2^+}}$（$p \ge 1$），且 $f^{U(1)}$ 为标准包含，则必有 $b_2^+ \ge 2p + 1$！**

下面我们把 Furuta 2001 年原论文里那段惊世骇俗的等变 $K$-理论计算**完整推导一遍**，不跳任何一步：

**第一步：复化填充以启用等变 Bott 周期性。** 记 $G := \mathrm{Pin}(2)$。由于等变复 $K$-理论 $\widetilde{K}_G(S^U)$ 要求 $U$ 为**复** $G$-表示，而 $\mathbb{H}$ 本身已是复二维表示、$\tilde{\mathbb{R}}^2 \cong \tilde{\mathbb{C}}$ 是复一维符号表示（$U(1)$ 作用为 $+1$，$j$ 作用为 $-1$），我们做两步无害预处理：若 $b$ 为奇数，把 $f$ 两边同时与 $\mathrm{id}_{S^{\tilde{\mathbb{R}}}}$ 作粉碎积，使 $b = 2n$ 为偶数（$\tilde{\mathbb{R}}^{2n} = \tilde{\mathbb{C}}^n$）；设 $r := \lceil b_2^+ / 2 \rceil$（即 $2r$ 是不小于 $b_2^+$ 的最小偶数），把 $f$ 复合上赤道包含 $S^{\tilde{\mathbb{R}}^{2n+b_2^+}} \hookrightarrow S^{\tilde{\mathbb{R}}^{2n+2r}}$。这样得到复表示球面间的 $G$-等变映射：

$$\tilde{f}\colon S^{\mathbb{H}^{a + p} \oplus \tilde{\mathbb{C}}^n} \longrightarrow S^{\mathbb{H}^a \oplus \tilde{\mathbb{C}}^{n + r}},$$

且其 $U(1)$-不动点映射仍是标准包含 $S^{\tilde{\mathbb{C}}^n} \hookrightarrow S^{\tilde{\mathbb{C}}^{n + r}}$。

**第二步：计算表示环 $R(\mathrm{Pin}(2))$ 中的 $K$-理论 Euler 类。** 回忆 $G = \mathrm{Pin}(2)$ 的全体不可约复表示：平凡一维表示 $1$；一维符号表示 $\tilde{\mathbb{C}}$（满足 $\tilde{\mathbb{C}}^2 = 1$）；以及对每个正整数 $k \ge 1$ 的二维表示 $h_k$（$e^{i\theta} \mapsto \operatorname{diag}(e^{ik\theta}, e^{-ik\theta})$，$j \mapsto \begin{pmatrix} 0 & (-1)^k \\ 1 & 0 \end{pmatrix}$），其中 $h := h_1$ 正是我们的四元数表示 $\mathbb{H}$！

计算表示特征标立得关键恒等式 $\tilde{\mathbb{C}} \otimes h \cong h$（因为对 $e^{i\theta} \in U(1)$ 有 $\chi_{\tilde{\mathbb{C}}}(e^{i\theta}) = 1$；对 $j e^{i\theta}$ 有 $\chi_h(j e^{i\theta}) = 0$，两侧特征标处处相等！）。对任意复 $G$-表示 $U$，其 **$K$-理论 Euler 类**（Bott 类在原点处的限制）定义为外幂交错和 $\lambda_{-1}(U) := \sum_{i \ge 0} (-1)^i \Lambda^i(U) \in R(G)$。算两个基本构造块的 Euler 类：

$$w := \lambda_{-1}(\tilde{\mathbb{C}}) = 1 - \tilde{\mathbb{C}}, \qquad z := \lambda_{-1}(\mathbb{H}) = 1 - h + \Lambda^2(h) = 2 - h$$

（因 $\mathrm{Pin}(2) \subset \mathrm{SU}(2)$，故 $\Lambda^2(h) = \det(h) = 1$）。立刻验证两条极其美妙的乘法关系：

$$w^2 = (1 - \tilde{\mathbb{C}})^2 = 2 - 2\tilde{\mathbb{C}} = 2w \;\Longrightarrow\; w^r = 2^{r-1} w \quad (r \ge 1),$$

$$w \cdot z = (1 - \tilde{\mathbb{C}})(2 - h) = 2w - (h - \tilde{\mathbb{C}} h) = 2w!$$

**第三步：写下 $K$-理论拉回的交换图与核心环方程。** 由等变 Bott 周期性（Thom 同构），对任意复 $G$-表示 $U$，$\widetilde{K}_G(S^U) \cong R(G)\cdot \lambda_U$ 是以 Bott 类 $\lambda_U$ 为生成元的秩 $1$ 自由 $R(G)$-模，且子表示包含 $S^{U_1} \hookrightarrow S^{U_1 \oplus U_2}$ 把 $\lambda_{U_1 \oplus U_2}$ 拉回为 $\lambda_{-1}(U_2)\cdot \lambda_{U_1}$。

记 $\tilde{f}^*(\lambda_W) = \alpha \cdot \lambda_V$，其中 $\alpha \in R(G)$ 称为 $\tilde{f}$ 的**等变 $K$-理论度数**。考察 $U(1)$-不动点包含的交换图：

- 先拉回 $\tilde{f}^*$ 再限制到 $S^{\tilde{\mathbb{C}}^n}$：$\lambda_W \mapsto \alpha \lambda_V \mapsto \alpha \cdot \lambda_{-1}(\mathbb{H}^{a+p})\,\lambda_{\tilde{\mathbb{C}}^n} = \alpha\, z^{a+p}\,\lambda_{\tilde{\mathbb{C}}^n}$；
- 先限制到 $S^{\tilde{\mathbb{C}}^{n+r}}$ 再沿标准包含 $S^{\tilde{\mathbb{C}}^n} \hookrightarrow S^{\tilde{\mathbb{C}}^{n+r}}$ 拉回：$\lambda_W \mapsto \lambda_{-1}(\mathbb{H}^a)\,\lambda_{\tilde{\mathbb{C}}^{n+r}} \mapsto z^a\, w^r\,\lambda_{\tilde{\mathbb{C}}^n}$。

比较自由生成元 $\lambda_{\tilde{\mathbb{C}}^n}$ 的系数，得到 $R(\mathrm{Pin}(2))$ 中的精确代数恒等式：

$$z^a\, w^r = \alpha\, z^{a + p}!$$

**第四步：在 $U(1)$ 分支上求值——先斩 $r = 0$，再锁死 $\alpha = c\,w$！**
- **先排除 $b_2^+ = 0$（即 $r = 0$）**：若 $r = 0$，则 $w^0 = 1$，方程化为 $z^a = \alpha\, z^{a+p}$。在 $g = e^{i\theta} \in U(1)$ 处取特征标，因 $z(e^{i\theta}) = 2 - 2\cos\theta = 4\sin^2(\theta/2)$，两边消去非零因子 $z(e^{i\theta})^a$ 得 $1 = \alpha(e^{i\theta})\cdot \bigl(4\sin^2(\theta/2)\bigr)^p$。令 $\theta \to 0$，因 $p \ge 1$，右边趋于 $0$ 而左边恒为 $1$，**矛盾！**（这一行已经独立证明了自旋版的 Donaldson 定理：$p \ge 1 \implies b_2^+ \ge 1$！）
- **再处理 $r \ge 1$**：在任意 $g = e^{i\theta} \in U(1)$（$\theta \notin 2\pi\mathbb{Z}$）处取特征标：此时 $w(e^{i\theta}) = 1 - 1 = 0$，而 $z(e^{i\theta}) = 4\sin^2(\theta/2) \gt 0$！因此

$$0 = \alpha(e^{i\theta})\cdot z(e^{i\theta})^{a + p} \;\Longrightarrow\; \alpha(e^{i\theta}) \equiv 0 \qquad \forall\,\theta \in \mathbb{R}!$$

把虚拟表示 $\alpha \in R(\mathrm{Pin}(2))$ 按不可约基展开为 $\alpha = c_0 \cdot 1 + c_1 \cdot \tilde{\mathbb{C}} + \sum_{k \ge 1} d_k h_k$，其在 $U(1)$ 上的特征标是有限傅里叶级数 $(c_0 + c_1) + \sum_{k \ge 1} 2 d_k \cos(k\theta)$。由傅里叶级数唯一性，恒等于零迫使一切 $d_k = 0$ 且 $c_0 + c_1 = 0$，于是必存在整数 $c \in \mathbb{Z}$ 使得

$$\alpha = c\,(1 - \tilde{\mathbb{C}}) = c\,w!$$

**第五步：代回核心方程，读取 $2$-进整除性——$10/8$ 诞生！** 把 $\alpha = c\,w$ 代回 $z^a w^r = \alpha z^{a+p}$，直接反复套用第二步的两条神奇法则 $w^r = 2^{r-1} w$ 与 $w \cdot z = 2w$：
- 左边：$z^a w^r = z^a \cdot 2^{r-1} w = 2^{a + r - 1} w$；
- 右边：$\alpha z^{a+p} = c\, w\, z^{a+p} = c \cdot 2^{a + p} w$。

（也可等价地在反射元 $g = j \in \mathrm{Pin}(2)$ 处直接求特征标：因 $w(j) = 1 - (-1) = 2$、$z(j) = 2 - 0 = 2$、$\alpha(j) = c\cdot w(j) = 2c$，立刻得 $2^a \cdot 2^r = (2c) \cdot 2^{a+p}$！）

因为 $w \ne 0$ 且 $R(\mathrm{Pin}(2))$ 无挠，两边消去 $2^a w$ 立得整数整除关系：

$$2^{r - 1} = c \cdot 2^p \qquad (c \in \mathbb{Z} \setminus \{0\}).$$

这强制 $r - 1 \ge p$，即 **$r \ge p + 1$**！回忆 $r = \lceil b_2^+ / 2 \rceil$，故

$$\left\lceil \frac{b_2^+}{2} \right\rceil \;\ge\; p + 1 \;\Longleftrightarrow\; \frac{b_2^+}{2} \gt p \;\Longleftrightarrow\; b_2^+ \;\ge\; 2p + 1!$$

代入 $b_2(M) = 16p + 2 b_2^+(M)$ 与 $\lvert\sigma(M)\rvert = 16p$：

$$b_2(M) \;\ge\; 16p + 2(2p + 1) = 20p + 2 = \frac{10}{8}\lvert\sigma(M)\rvert + 2! \quad \square$$

**停下来回味这一证明的惊人之美**：整套不等式之所以能从 $b_2^+ \ge 1$ 飙升到 $b_2^+ \ge 2p + 1$，完全取决于 $\mathrm{Pin}(2)$ 里的两个互补角色——**$U(1)$ 连续旋转**把未知度数 $\alpha$ 挤压成孤零零的一维子空间 $\mathbb{Z}\cdot w$，而**反射元 $j$** 处 $w(j) = 2$ 多送出了一记 $2$-进因子，使 $2^{r-1}$ 必须被 $2^p$ 整除！

### 5.3 从 Bauer–Furuta 到 Hopkins–Lin–Shi–Xu（2018）：为何斜率仍卡在 $10/8$？

Furuta 的有限维逼近迅速催生了整个**等变稳定同伦规范场理论**分支：

**1. Bauer–Furuta 稳定同伦不变量（2004）**：Stefan Bauer 与 Mikio Furuta 把有限维逼近系统化为一个良定义的**$\mathrm{Pin}(2)$-等变稳定同伦类** $\mathrm{BF}(M) \in \pi^s_{\mathrm{Pin}(2)}(\mathbb{H}^p, \tilde{\mathbb{R}}^{b_2^+})$（对一般 $\mathrm{Spin}^c$ 流形则是 $S^1$-等变稳定同伦类）。它的神威在于遵循**粉碎积粘合公式**：

$$\mathrm{BF}(M_1 \# M_2) = \mathrm{BF}(M_1) \wedge \mathrm{BF}(M_2)!$$

于是普通整数值 SW 不变量在 $\#_2 K3$ 上全部归零的死局被瞬间破解：$\mathrm{BF}(K3)$ 对应球面稳定同伦群中的 Hopf 映射 $\eta \in \pi_1^s \cong \mathbb{Z}_2$，而 $\eta \wedge \eta = \eta^2 \ne 0 \in \pi_2^s \cong \mathbb{Z}_2$、甚至 $\eta^3 = 4\nu \ne 0 \in \pi_3^s \cong \mathbb{Z}_{24}$！由此 Bauer（2004）证明了 **$\#_2 K3$ 与 $\#_3 K3$ 的稳定同伦不变量皆非零**，直接导出了令人震惊的非平凡光滑结论（如 $\#_2 K3$ 绝不允许正标量曲率度规，且可构造非微分同胚的连通和怪异结构）！

**2. 转向实 $KO$-理论与 $\mathrm{Pin}(2)$-等变 Mahowald 不变量（Furuta–Kametani 2005；Hopkins–Lin–Shi–Xu 2018/2022）**：回头看我们在关口 4 第一步中为何停在 $b_2^+ \ge 2p + 1$ 而无法排除 $b_2^+ = 2p + 1$？原因一目了然——**复 $K$-理论只能成对看见 $\tilde{\mathbb{R}}$（因为 $\tilde{\mathbb{R}}^2 = \tilde{\mathbb{C}}$），每当 $b_2^+$ 是奇数时，补一位 $\tilde{\mathbb{R}}$ 凑偶数的操作白白浪费了 $1$ 维实信息**！

要捕捉单个 $\tilde{\mathbb{R}}$ 以及 $8$-重 Bott 周期性的精细 $2$-挠结构，必须把复 $K$-理论升级为 **$\mathrm{Pin}(2)$-等变实 $KO$-理论**与更深的等变稳定同伦理论：
- **Furuta–Kametani–Matsue（2000）与 Furuta–Kametani（2005）** 利用 $\mathrm{Pin}(2)$-等变实 $KO$-理论与 Adams 算子，率先在 $p \equiv 2, 3 \pmod 4$ 等同余类上把下界提高 $1$ 至 $2$ 个单位——特别地，率先证明了 $\sigma = -32$（$p = 2$）时必有 $b_2^+ \ge 6$，从而**排除了 $-4E_8 \oplus 5H$**，把 $11/8$ 猜想推进到 $p = 2$ 成立！
- **Hopkins–Lin–Shi–Xu（2018，`arXiv:1812.04052`，2022 年发表于 *Comm. AMS*）** 祭出当代同伦论的重型武器——结合 **$C_4$-等变同伦**、**$\mathrm{Pin}(2)$-等变 Mahowald 不变量**、胞腔图与 $j$-基 Atiyah–Hirzebruch 谱序列，彻底解决了 Furuta 提出的关于 $\mathrm{Pin}(2)$-等变稳定球面映射存在性的全部障碍（解决 Jones 猜想），由此对 $p \ge 2$（及 $p \equiv 1 \pmod 2$ 等此前 $KO$-理论无力攻克的顽固同余类）将 Furuta 的界全面推进到 **“$10/8 + 4$”定理**：

$$b_2^+(M) \;\ge\; 2p + 2 \quad \Longleftrightarrow \quad b_2(M) \;\ge\; \frac{10}{8}\,\lvert\sigma(M)\rvert + 4 \qquad (p \ge 2 \text{ 等情形})!$$

（注：对 $p = 1$，$K3$ 曲面满足 $b_2 = 22 = \frac{10}{8}(16) + 2$，因此 $p = 1$ 是“$10/8 + 4$”的天然例外！）

**3. 令人警醒的理论天花板——为何纯等变稳定同伦方法推不到 $11/8$？**
Hopkins–Lin–Shi–Xu（2018）的工作不仅是一个里程碑，同时还揭示了一道严峻的“天花板”：他们完全刻画了抽象 $\mathrm{Pin}(2)$-等变稳定映射 $S^{\mathbb{H}^{a+p} \oplus \tilde{\mathbb{R}}^b} \to S^{\mathbb{H}^a \oplus \tilde{\mathbb{R}}^{b + b_2^+}}$ 的存在性阈值——**结果令人震动：只要 $b_2^+ \ge 2p + 2$（大 $p$ 时渐近于 $2p + O(1)$，对应斜率 $10/8$！），满足条件（$f^{U(1)}$ 为标准包含）的抽象 $\mathrm{Pin}(2)$-等变稳定映射在同伦论意义下真的存在！**

这意味着：**如果只把 Seiberg–Witten 方程抽象成“存在一个 $\mathrm{Pin}(2)$-等变稳定球面映射 $S^V \to S^W$”，那么斜率 $10/8$ 就是纯等变稳定同伦理论所能触及的绝对极限！** 要想把斜率从 $10/8$ 真正推向 $11/8$（哪怕推到 $10.01/8$！），数学家必须重新挖掘四维流形几何与 Seiberg–Witten 方程本身**尚未被有限维逼近保留下来的深层结构**（例如非稳定的具体局部几何、族 Seiberg–Witten 理论、高阶微分算子或完全崭新的规范场方程）。正因如此，Matsumoto $11/8$ 猜想至今依然稳坐 *Post-Millennium Problem 6* 的王座，等待下一场如 Donaldson 或 Furuta 般的思想革命！

---

## 小结

- **地理学问题的精确化**：结合 Serre / Milnor–Husemoller 不定幺模分类定理（奇不定必对角化、偶不定必为 $\pm k E_8 \oplus q H$）与 Donaldson 对角化定理，奇型与定号光滑四维流形地理学已全部完结；全部悬念浓缩在偶不定格点 $-k\,E_8 \oplus q\,H$ 上。
- **自旋结构与 Rokhlin 定理**：单连通情形下 $w_2(TM) = 0 \iff Q_M$ 为偶型（Wu 公式）；由 Atiyah–Singer 指标定理 $\operatorname{ind}_{\mathbb{C}}(D^+) = -\sigma(M)/8$ 及半旋量丛的四元数结构 $J^2 = -1$ 迫使复维数为偶，推出 **$\sigma(M) \equiv 0 \pmod{16}$**，直接将 $k$ 锁定为偶数 $2p$。
- **$K3$ 曲面与 $11/8$ 猜想**：由 $c(TK3) = (1+H)^4/(1+4H)$ 显式算得 $c_1 = 0$、$\chi = 24$、$b_2 = 22$、$\sigma = -16$，锁定 $Q_{K3} \cong -2E_8 \oplus 3H$（比值 $22/16 = 11/8$）；连通和 $(\#_p K3)\#_{q-3p}(S^2\times S^2)$ 实现了全部 $q \ge 3p$；Matsumoto 猜想 $b_2 \ge \frac{11}{8}\lvert\sigma\rvert$（即 $q \ge 3p$）对所有光滑自旋四维流形成立。
- **Furuta $10/8$ 定理与现代天花板**：提取自旋 Seiberg–Witten 方程的隐藏 $\mathrm{Pin}(2)$ 对称性并作有限维逼近，得到等变球面映射 $S^{\mathbb{H}^{a+p}\oplus\tilde{\mathbb{R}}^b} \to S^{\mathbb{H}^a\oplus\tilde{\mathbb{R}}^{b+b_2^+}}$；等变复 $K$-理论方程 $z^a w^r = \alpha z^{a+p}$ 借 $U(1)$ 与 $j$ 两处求值给出 $b_2^+ \ge 2p + 1$（即 $b_2 \ge \frac{10}{8}\lvert\sigma\rvert + 2$），一举解决 $p = 1$；后续实 $KO$-理论与 $\mathrm{Pin}(2)$-等变 Mahowald 不变量（Hopkins–Lin–Shi–Xu 2018）将截距推至 $10/8 + 4$，同时也证明纯抽象等变稳定映射存在性无法突破斜率 $10/8$。

---

## 自检问题

1. **证明偶幺模二次型必满足 $\sigma(Q) \equiv 0 \pmod 8$（利用稳定化格 $Q \oplus \langle +1\rangle \oplus \langle -1\rangle$ 与特征元素的模 $8$ 不变性），并列出所有第二 Betti 数 $b_2 \le 6$ 的单连通拓扑四维流形的相交形式，指明其中哪些相交形式（以及哪些拓扑流形）不能光滑化。**

<details markdown="1">
<summary>点击显示答案</summary>

**第一部分：证明偶幺模格满足 $\sigma(Q) \equiv 0 \pmod 8$。**

设 $(L, Q)$ 为任意偶幺模对称双线性型。先证特征元素自交数模 $8$ 不变：若 $w, w' \in L$ 均满足 $Q(w, x) \equiv Q(x, x) \pmod 2$（$\forall x \in L$），则由幺模性知 $w' = w + 2u$（$u \in L$），故

$$Q(w', w') = Q(w, w) + 4\bigl(Q(w, u) + Q(u, u)\bigr) \equiv Q(w, w) \pmod 8,$$

因为 $Q(w, u) \equiv Q(u, u) \pmod 2$ 保证了括号内为偶数。

接着构造稳定化幺模格 $L' := L \oplus \langle +1\rangle \oplus \langle -1\rangle$。因为附加了 $\langle +1\rangle \oplus \langle -1\rangle$，$L'$ 必定是**奇型**且**不定**的，其符号差 $\sigma(L') = \sigma(L) + 1 - 1 = \sigma(L)$。由奇不定幺模分类定理，$L'$ 同构于对角格 $(b_2^+ + 1)\langle +1\rangle \oplus (b_2^- + 1)\langle -1\rangle$。
- 在该对角基下，$w'_{\mathrm{diag}} = (1, 1, \dots, 1)$ 显然满足 $Q'(w'_{\mathrm{diag}}, x) \equiv Q'(x, x) \pmod 2$，其自交数为 $(b_2^+ + 1) - (b_2^- + 1) = \sigma(L)$。
- 另一方面，因为 $L$ 是偶型的，$w = 0 \in L$ 是 $L$ 的特征元素，于是 $w'_0 := (0, 1, 1) \in L \oplus \langle +1\rangle \oplus \langle -1\rangle$ 也是 $L'$ 的特征元素，其自交数为 $Q(0, 0) + 1^2 - 1^2 = 0$。

由特征元素自交数模 $8$ 的不变性，立刻得到

$$\sigma(L) = Q'(w'_{\mathrm{diag}}, w'_{\mathrm{diag}}) \equiv Q'(w'_0, w'_0) = 0 \pmod 8!$$

**第二部分：列举所有 $b_2 \le 6$ 的单连通拓扑四维流形相交形式及光滑化判定。**

对秩 $n = b_2 \le 6$ 的任意整幺模格 $(L, Q)$：
1. **定号情形**：对于 $1 \le n \le 7$，Hermite 常数严格满足 $\gamma_n \lt 2$（如 $\gamma_6 = (64/3)^{1/6} \approx 1.665 \lt 2$），这意味着任何秩 $n \le 6$ 的正定幺模格必含单位向量 $v$（$0 \lt Q(v, v) \lt 2 \implies Q(v, v) = 1$），从而正交劈裂出 $\langle +1\rangle$。归纳可知，秩 $\le 6$ 的定号幺模格**只能是标准对角型** $n\langle +1\rangle$ 或 $n\langle -1\rangle$（非空偶定号格因 $8 \mid n$ 直到 $n = 8$ 的 $\pm E_8$ 才首次出现！）。
2. **不定情形**：由分类定理，奇不定格皆为 $m\langle +1\rangle \oplus n\langle -1\rangle$（$m, n \ge 1, m+n = b_2$）；偶不定格皆为 $\pm k E_8 \oplus q H$，因 $8k + 2q \le 6$ 必有 $k = 0$，故只能是 $H$（$b_2 = 2$）、$2H$（$b_2 = 4$）、$3H$（$b_2 = 6$）。

因此，$b_2 \le 6$ 的**全部幺模相交形式**为：
- $b_2 = 0$：空形式 $\emptyset$；
- $b_2 = 1, \dots, 6$（奇型）：$m\langle +1\rangle \oplus n\langle -1\rangle$（$m, n \ge 0, m+n = b_2$）；
- $b_2 = 2, 4, 6$（偶型）：$H$、$2H$、$3H$。

**光滑化判定（注意区分“相交形式”与“拓扑流形”两个层面！）**：
- **就相交形式而言**：$b_2 \le 6$（甚至 $b_2 \le 7$）的**全部**幺模相交形式**皆可光滑化**（分别由 $S^4$、$m\mathbb{CP}^2 \# n\overline{\mathbb{CP}^2}$ 与 $\#_q(S^2 \times S^2)$ 实现），**没有一个相交形式被排除**！首个不可光滑化的相交形式出现在 $b_2 = 8$（即 $\pm E_8$）。
- **就拓扑四维流形本身而言**：由 Freedman 完整分类定理，对上述每一个**奇型**相交形式 $m\langle +1\rangle \oplus n\langle -1\rangle$（$m+n \ge 1$），恰好存在**两个**互不同胚的单连通拓扑四维流形，由 Kirby–Siebenmann 不变量 $\mathrm{ks}(M) \in \mathbb{Z}_2$ 区分：$\mathrm{ks}(M) = 0$ 的流形即光滑的 $m\mathbb{CP}^2 \# n\overline{\mathbb{CP}^2}$，而 **$\mathrm{ks}(M) = 1$ 的那一份拓扑流形（例如“假 $\mathbb{CP}^2$” 即 $*\mathbb{CP}^2$）绝对不可能光滑化**！而对偶型相交形式（$\emptyset, H, 2H, 3H$），$\mathrm{ks}(M) \equiv \sigma/8 = 0 \pmod 2$ 被自动锁死，其唯一拓扑实现均可光滑化。

</details>

2. **用 Atiyah–Singer 指标定理和四元数结构 $J^2 = -1$ 完整证明 Rokhlin 定理 $\sigma(M) \equiv 0 \pmod{16}$，并解释为什么 $-E_8 \oplus H$ 既满足偶型条件又是不定格（从而逃过了 Donaldson 对角化定理），却依然绝对不可能光滑化。**

<details markdown="1">
<summary>点击显示答案</summary>

**第一部分：Rokhlin 定理的完整证明。**

设 $M$ 是闭可定向光滑自旋四维流形，由 $\mathrm{Spin}(4) \cong \mathrm{SU}(2)_+ \times \mathrm{SU}(2)_-$ 的两个复二维基本表示构造手征半旋量丛 $S^+, S^- \to M$，并考虑一阶椭圆正手征 Dirac 算子 $D^+\colon \Gamma(S^+) \to \Gamma(S^-)$。

1. **指标公式与符号差定理**：由 Atiyah–Singer 指标定理与 $\widehat{A}(TM) = 1 - \frac{1}{24} p_1(TM) + \cdots$，

$$\operatorname{ind}_{\mathbb{C}}(D^+) = \dim_{\mathbb{C}}\ker(D^+) - \dim_{\mathbb{C}}\operatorname{coker}(D^+) = \int_M \widehat{A}(TM) = -\frac{1}{24}\int_M p_1(TM).$$

再结合 Hirzebruch 符号差定理 $\sigma(M) = \int_M L(TM) = \frac{1}{3}\int_M p_1(TM)$，消去 $\int_M p_1(TM)$ 得

$$\operatorname{ind}_{\mathbb{C}}(D^+) = -\frac{\sigma(M)}{8}.$$

2. **四元数结构强制复维数为偶**：在 $\mathbb{C}^2$ 上定义反线性算子 $J(z_1, z_2) = (-\bar{z}_2, \bar{z}_1)$，显然 $J^2 = -\mathrm{Id}$，且对任意 $A \in \mathrm{SU}(2)$ 满足 $A J = J A$。故 $J$ 胶合为全局反线性丛同构 $J\colon S^\pm \to S^\pm$，与自旋联络 $\nabla$（取值于 $\mathfrak{su}(2)_+ \oplus \mathfrak{su}(2)_-$）及实 Clifford 乘法 $\gamma(e_a)$ 均对易，从而 $D^+ \circ J = J \circ D^+$。

由此，$\ker(D^+)$ 与 $\operatorname{coker}(D^+) \cong \ker(D^-)$ 在 $J$ 下保持不变，成为有限维四元数向量空间（对任意非零 $v$，$v$ 与 $Jv$ 必在 $\mathbb{C}$ 上线性无关，否则 $Jv = \lambda v \implies -v = J^2 v = \lvert\lambda\rvert^2 v$ 矛盾），因而它们的复维数都是偶数！故

$$-\frac{\sigma(M)}{8} = \operatorname{ind}_{\mathbb{C}}(D^+) \in 2\mathbb{Z} \;\Longrightarrow\; \sigma(M) \equiv 0 \pmod{16}.$$

**第二部分：为何 $-E_8 \oplus H$ 不可光滑化。**

考察相交形式 $Q = -E_8 \oplus H$：
- 它的秩为 $b_2 = 8 + 2 = 10$，正负惯性指数为 $b_2^+ = 1$、$b_2^- = 9$，因此是**不定**二次型（$b_2^+ \gt 0, b_2^- \gt 0$），Donaldson 对角化定理（仅针对定号相交形式 $b_2^+ = 0$ 或 $b_2^- = 0$）对它并不适用；
- 它对角元全为偶数，是**偶型**幺模格，且符号差 $\sigma(Q) = -8 + 0 = -8$ 满足纯代数的 van der Blij 条件 $8 \mid \sigma$，因此 Freedman 定理保证它确实对应唯一的闭单连通**拓扑**四维流形 $M_{\mathrm{top}}$；
- 然而，若 $M_{\mathrm{top}}$ 存在光滑结构，由于单连通偶型流形由 Wu 公式必满足 $w_2(TM) = 0$（即光滑自旋流形），Rokhlin 定理强迫其符号差必须满足 $16 \mid \sigma$——但 $\sigma(-E_8 \oplus H) = -8 \not\equiv 0 \pmod{16}$，**直接矛盾**！故 $-E_8 \oplus H$ 绝对不可能光滑化。

</details>

3. **对 $\mathbb{CP}^3$ 中的光滑 $d$ 次超曲面 $X_d$，利用全 Chern 类 $c(TX_d) = (1+H)^4/(1+dH)$ 推导 $\chi(X_d)$、$b_2(X_d)$ 与 $\sigma(X_d)$ 关于 $d$ 的一般封闭公式；代入 $d = 4$ 完整验证 $K3$ 曲面的 $b_2 = 22, \sigma = -16, Q_{K3} \cong -2E_8 \oplus 3H$，并检验 $d = 2$（对应 $S^2 \times S^2$）与 $d = 3$（对应 $\mathbb{CP}^2 \# 6\overline{\mathbb{CP}^2}$）。**

<details markdown="1">
<summary>点击显示答案</summary>

设 $H = c_1(\mathcal{O}(1))\rvert_{X_d} \in H^2(X_d;\mathbb{Z})$。由 Lefschetz 超平面定理，$\pi_1(X_d) \cong \pi_1(\mathbb{CP}^3) = \{1\}$，故 $b_1 = b_3 = 0$ 且 $\chi(X_d) = 2 + b_2(X_d)$。因 $[X_d] = d H_{\mathbb{CP}^3}$，基本类配对给出 $\int_{X_d} H^2 = \int_{\mathbb{CP}^3} d H_{\mathbb{CP}^3}^3 = d$。

将全 Chern 类按 $H$ 的幂次展开至二次项（因为 $\dim_{\mathbb{C}} X_d = 2$，$H^3 = 0$）：

$$c(TX_d) = \frac{(1 + H)^4}{1 + d H} = \bigl(1 + 4H + 6H^2\bigr)\bigl(1 - dH + d^2 H^2\bigr) = 1 + (4 - d)H + \bigl(d^2 - 4d + 6\bigr) H^2.$$

读出两个 Chern 类：

$$c_1(TX_d) = (4 - d)H, \qquad c_2(TX_d) = (d^2 - 4d + 6)H^2.$$

**1. Euler 示性数与第二 Betti 数**：

$$\chi(X_d) = \int_{X_d} c_2(TX_d) = d(d^2 - 4d + 6) = d^3 - 4d^2 + 6d,$$

$$b_2(X_d) = \chi(X_d) - 2 = d^3 - 4d^2 + 6d - 2.$$

**2. 第一 Pontryagin 类与符号差**：利用 $p_1 = c_1^2 - 2c_2$，

$$p_1(TX_d) = \Bigl[(4 - d)^2 - 2(d^2 - 4d + 6)\Bigr] H^2 = \bigl(16 - 8d + d^2 - 2d^2 + 8d - 12\bigr) H^2 = (4 - d^2) H^2.$$

由 Hirzebruch 符号差定理，

$$\sigma(X_d) = \frac{1}{3}\int_{X_d} p_1(TX_d) = \frac{d(4 - d^2)}{3}.$$

（同时，因 $w_2(TX_d) \equiv c_1(TX_d) = (4 - d)H \pmod 2$，可知 **$X_d$ 为自旋（偶型）当且仅当 $d$ 为偶数**！）

**逐一检验三个经典次数**：
- **$d = 2$（光滑二次曲面 $\mathbb{CP}^1 \times \mathbb{CP}^1 \cong S^2 \times S^2$）**：
  - $\chi(X_2) = 2(4 - 8 + 6) = 4 \implies b_2 = 2$；
  - $\sigma(X_2) = \frac{2(4 - 4)}{3} = 0$，故 $b_2^+ = 1, b_2^- = 1$；
  - $d = 2$ 为偶数 $\implies$ 偶型，不定分类定理唯一给出 $Q_{X_2} \cong H = Q_{S^2 \times S^2}$！
- **$d = 3$（光滑三次曲面，即 $\mathbb{CP}^2$ 吹胀 $6$ 点所得 $\mathbb{CP}^2 \# 6\overline{\mathbb{CP}^2}$）**：
  - $\chi(X_3) = 3(9 - 12 + 6) = 9 \implies b_2 = 7$；
  - $\sigma(X_3) = \frac{3(4 - 9)}{3} = -5$，故 $b_2^+ = \frac{7 - 5}{2} = 1$，$b_2^- = \frac{7 + 5}{2} = 6$；
  - $d = 3$ 为奇数 $\implies$ 奇型不定，唯一给出 $Q_{X_3} \cong \langle +1\rangle \oplus 6\langle -1\rangle = Q_{\mathbb{CP}^2 \# 6\overline{\mathbb{CP}^2}}$！
- **$d = 4$（$K3$ 曲面）**：
  - $c_1(X_4) = (4 - 4)H = 0$（Calabi–Yau 且自旋偶型）；
  - $\chi(X_4) = 4(16 - 16 + 6) = 24 \implies b_2 = 22$；
  - $\sigma(X_4) = \frac{4(4 - 16)}{3} = -16$，故 $b_2^+ = \frac{22 - 16}{2} = 3$，$b_2^- = \frac{22 + 16}{2} = 19$；
  - 偶不定分类定理唯一锁定 $Q_{K3} \cong -2E_8 \oplus 3H$！

</details>

4. **验证对于 $Q_M \cong -2p\,E_8 \oplus q\,H$（$p \ge 1$），不等式 $b_2^+ = q \ge 2p + 1$ 与 $b_2 \ge \frac{10}{8}\lvert\sigma\rvert + 2$ 的代数等价性；解释为什么 Furuta 定理（2001）已经彻底解决了 $p = 1$（即 $\lvert\sigma\rvert = 16$）的 $11/8$ 猜想；并写出 $p = 2$ 时夹在 Furuta 原始 $10/8$ 定理与 $11/8$ 猜想之间的唯一候选相交形式。**

<details markdown="1">
<summary>点击显示答案</summary>

**1. 验证代数等价性**：

对于 $Q_M \cong -2p\,E_8 \oplus q\,H$（$p \ge 1$）：
- 每一份 $-E_8$ 贡献 $(b_2^+, b_2^-) = (0, 8)$，故 $-2p\,E_8$ 贡献 $(0, 16p)$；
- 每一份 $H$ 贡献 $(b_2^+, b_2^-) = (1, 1)$，故 $q\,H$ 贡献 $(q, q)$。

合并得

$$b_2^+ = q, \qquad b_2^- = 16p + q, \qquad b_2 = b_2^+ + b_2^- = 16p + 2q, \qquad \lvert\sigma\rvert = b_2^- - b_2^+ = 16p.$$

把 $b_2 = 16p + 2q$ 与 $\frac{10}{8}\lvert\sigma\rvert = \frac{10}{8}(16p) = 20p$ 代入 $b_2 \ge \frac{10}{8}\lvert\sigma\rvert + 2$：

$$16p + 2q \ge 20p + 2 \;\Longleftrightarrow\; 2q \ge 4p + 2 \;\Longleftrightarrow\; q \ge 2p + 1.$$

两者严格代数等价！同理，$11/8$ 猜想 $b_2 \ge \frac{11}{8}\lvert\sigma\rvert$ 等价于 $16p + 2q \ge 22p \iff q \ge 3p$。

**2. 为什么 Furuta（2001）已彻底解决 $p = 1$ 的 $11/8$ 猜想？**

当 $p = 1$（即 $\lvert\sigma\rvert = 16$）时，Furuta 的下界给出

$$q \ge 2(1) + 1 = 3,$$

它与 $11/8$ 猜想在 $p = 1$ 处的下界 $q \ge 3(1) = 3$ **完全重合**！一方面，任何 $q \le 2$（即 $-2E_8$、$-2E_8 \oplus H$、$-2E_8 \oplus 2H$）都被 Furuta 定理严格排除；另一方面，任何 $q \ge 3$ 都可由光滑四维流形 $K3 \,\#\, \bigl(\#_{q-3}(S^2 \times S^2)\bigr)$ 显式实现。因此 $p = 1$ 情形的地理学已彻底尘埃落定。

**3. $p = 2$ 时夹在 Furuta 原始 $10/8$ 定理与 $11/8$ 猜想之间的唯一候选形式**：

当 $p = 2$（即 $\lvert\sigma\rvert = 32$）时：
- Furuta 原始 $10/8 + 2$ 定理要求 $q \ge 2(2) + 1 = 5$（排除了 $q = 0, 1, 2, 3, 4$）；
- $11/8$ 猜想与已知光滑构造 $\#_2 K3 \,\#\, \bigl(\#_{q-6}(S^2 \times S^2)\bigr)$ 覆盖了全部 $q \ge 3(2) = 6$。

两者之间满足 $5 \le q \lt 6$ 的唯一整数是 $q = 5$，对应的唯一候选相交形式为

$$Q = -4\,E_8 \oplus 5\,H \qquad \bigl(b_2 = 42,\; \sigma = -32,\; b_2^+ = 5,\; b_2^- = 37\bigr).$$

（注：如第 5.3 节所述，后续 Furuta–Kametani–Matsue（2000）与 Hopkins–Lin–Shi–Xu（2018）借助 $\mathrm{Pin}(2)$-等变实 $KO$-理论把 $p \ge 2$ 的界提升到 $b_2^+ \ge 2p + 2$，也顺手排除了这唯一的 $(2, 5)$；但在 $p \ge 3$ 时，$2p + 2 \le q \le 3p - 1$ 依然大面积悬而未决。）

</details>

5. **简述 Furuta 有限维逼近里 $\mathrm{Pin}(2)$ 在源空间 $\mathbb{H}^{a+p} \oplus \tilde{\mathbb{R}}^b$ 和目标空间 $\mathbb{H}^a \oplus \tilde{\mathbb{R}}^{b+b_2^+}$ 上的群作用；说明为何仅利用 $U(1)$-不动点子集就能推出 $b_2^+ \ge 1$（当 $p \ge 1$），而在进一步引入反射元 $j \in \mathrm{Pin}(2)$ 之后，如何在等变 $K$-理论方程 $z^a w^r = \alpha z^{a+p}$ 中读出 $2$-进整除性从而得到 $b_2^+ \ge 2p + 1$。**

<details markdown="1">
<summary>点击显示答案</summary>

**1. $\mathrm{Pin}(2) = U(1) \cup j\,U(1) \subset \mathrm{SU}(2)$ 的群作用**：
- 在旋量块 $\mathbb{H}$（对应 $\Gamma(S^\pm)$ 的有限维特征子空间）上：$e^{i\theta} \in U(1)$ 作复标量相位乘 $e^{i\theta}\psi$，$j$ 作反线性四元数结构 $J\psi$（满足 $J^2 = -1$、$J(i\psi) = -i J\psi$）；
- 在实微分形式块 $\tilde{\mathbb{R}}$（对应 $\Omega^1$、$\Omega^2_+$、$\Omega^0/\mathbb{R}$ 的有限维特征子空间）上：$e^{i\theta} \in U(1)$ 作用平凡（$+1$），$j$ 作电荷共轭反射（$-1$）。

**2. 仅用 $U(1)$-不动点子集推出 $b_2^+ \ge 1$（当 $p \ge 1$）**：

经复化填充（$b = 2n$，$r = \lceil b_2^+/2 \rceil$），利用 $U(1)$-不动点子集上映射 $\tilde{f}^{U(1)}$ 为标准包含 $S^{\tilde{\mathbb{C}}^n} \hookrightarrow S^{\tilde{\mathbb{C}}^{n+r}}$，等变 $K$-理论拉回给出表示环 $R(\mathrm{Pin}(2))$ 中的核心方程

$$z^a w^r = \alpha z^{a + p}, \qquad w = 1 - \tilde{\mathbb{C}},\quad z = 2 - h.$$

假设 $b_2^+ = 0$（从而 $r = 0, w^0 = 1$），方程化为 $z^a = \alpha z^{a+p}$。仅仅把该方程限制在子群 $U(1)$ 上求特征标（等价于仅用 $U(1)$-等变 $K$-理论！），由 $z(e^{i\theta}) = 2 - 2\cos\theta = 4\sin^2(\theta/2)$ 得

$$1 = \alpha(e^{i\theta}) \cdot \bigl(4\sin^2(\theta/2)\bigr)^p \qquad (\theta \notin 2\pi\mathbb{Z}).$$

因为 $p \ge 1$，当 $\theta \to 0$ 时右边趋于 $0$ 而左边恒为 $1$，矛盾！（从几何上也直观可见：如果 $b_2^+ = 0$，则 $U(1)$-等变映照把高维球 $S^{\mathbb{H}^{a+p}}$ 映入低维球 $S^{\mathbb{H}^a}$ 且在不动点上度数为 $1$，违背 $U(1)$-等变 Borsuk–Ulam / Lefschetz 定理！）因此必有 $b_2^+ \ge 1$（$r \ge 1$）。

**3. 加入反射元 $j \in \mathrm{Pin}(2)$，由 $2$-进整除性推出 $b_2^+ \ge 2p + 1$**：

当 $r \ge 1$ 时，仅停留在 $U(1)$ 上已无法得到矛盾，因为 $w(e^{i\theta}) = 1 - 1 = 0$ 使方程左端在 $U(1)$ 上恒为零！但恰恰是这一恒为零的特征标约束，迫使未知度数 $\alpha \in R(\mathrm{Pin}(2))$ 在整个 $U(1)$ 分支上恒为零：$\alpha(e^{i\theta}) \equiv 0$。由傅里叶级数唯一性，这类虚拟表示只能是 $w = 1 - \tilde{\mathbb{C}}$ 的整倍数：

$$\alpha = c\,w \qquad (c \in \mathbb{Z}).$$

现在把目光转向**非单位分支上的反射元 $j \in \mathrm{Pin}(2)$**！在 $g = j$ 处，$\chi_{\tilde{\mathbb{C}}}(j) = -1$、$\chi_h(j) = 0$，于是

$$w(j) = 1 - (-1) = 2, \qquad z(j) = 2 - 0 = 2, \qquad \alpha(j) = c\cdot w(j) = 2c.$$

把三者代入核心方程 $z^a w^r = \alpha z^{a+p}$ 在 $g = j$ 处的特征标等式（或直接用环恒等式 $w^r = 2^{r-1}w$ 与 $wz = 2w$）：

$$2^a \cdot 2^r = (2c) \cdot 2^{a+p} \;\Longrightarrow\; 2^{r - 1} = c \cdot 2^p \qquad (c \in \mathbb{Z} \setminus \{0\}).$$

注意那个多出来的因子 $2$（来自 $\alpha(j) = 2c$ 必为偶数）！比较两边的 $2$-进赋值立即得 $r - 1 \ge p$，即 $\lceil b_2^+ / 2 \rceil = r \ge p + 1$，从而严格推出

$$b_2^+ \ge 2p + 1!$$

</details>

---

## 参考

- A. Scorpan, *The Wild World of 4-Manifolds*, AMS (2005), Ch. 1–3, 5（对相交形式分类、Rokhlin 定理、$K3$ 曲面与 Furuta $10/8$ 证明都有最清晰直觉的几何阐释）。
- R. E. Gompf & A. I. Stipsicz, *4-Manifolds and Kirby Calculus*, AMS Graduate Studies in Mathematics 20 (1999), Ch. 1–3（不定幺模二次型、$E(n)$ 椭圆曲面与四维流形地理学的标准教材）。
- J.-P. Serre, *A Course in Arithmetic*, Springer GTM 7 (1973), Ch. V（不定幺模二次型分类与 van der Blij 引理的经典短证明）。
- M. Furuta, *Monopole equation and the $11/8$-conjecture*, Math. Res. Lett. **8** (2001), 279–291（Furuta $10/8$ 定理的原典论文，仅十余页，极其精炼）。
- S. Bauer & M. Furuta, *A stable cohomotopy refinement of Seiberg–Witten invariants: I*, Invent. Math. **155** (2004), 1–19（将有限维逼近系统化为等变稳定同伦不变量及其连通和粉碎积公式）。
- M. J. Hopkins, J. Lin, X. D. Shi & Z. Xu, *Intersection forms of spin 4-manifolds and the $\mathrm{Pin}(2)$-equivariant Mahowald invariant*, Comm. Amer. Math. Soc. **2** (2022), 22–132（`arXiv:1812.04052`，证明“$10/8 + 4$”定理并揭示纯抽象等变稳定映射的斜率天花板）。
- J. Baez, *Post-Millennium Problem 6: The Geography and Botany of Smooth 4-Manifolds* (2026)（勾勒四维光滑流形地理学与植物学全景的纲领性综述）。
