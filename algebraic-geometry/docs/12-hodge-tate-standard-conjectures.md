# Hodge 猜想深化、Tate 猜想与 Grothendieck 标准猜想

> **路线图位置**：代数几何 · 第五部分（纯动机梦想、标准猜想与现代同伦动机 · *Post-Millennium Problem 3*）· 第 12 章  
> **前置知识**：[第 5 章 Weil 猜想](./05-weil-conjectures.md)、[第 6 章 Weil 上同调与 $\ell$-进平展上同调](./06-weil-cohomology-and-etale-cohomology.md)、[第 7 章 Grothendieck 动机入门](./07-grothendieck-motives.md)、[第 8 章 动机上同调与 Beilinson 猜想](./08-motivic-cohomology-beilinson-conjectures.md)、[第 9 章 复流形与层上同调](./09-complex-manifolds-sheaves-cohomology.md)、[第 10 章 Kähler 几何与 Hodge 理论](./10-kahler-geometry-hodge-theory.md)、[数论第 10 章 椭圆曲线与 BSD 猜想](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)  
> **学习目标**：从 Kähler 几何的 $(L, \Lambda, H)$ 出发，亲手验证 $\mathfrak{sl}_2(\mathbb{C})$ 对易关系并推出 Hard Lefschetz 定理、本原分解、Hodge–Riemann 双线性关系与曲面 Hodge 指标定理；深入辨析 Hodge 猜想的有理系数必要性（Atiyah–Hirzebruch 挠反例）以及 Tate 猜想在数域与有限域上的双版本（含 Artin–Tate 公式与 BSD 猜想的深层血缘）；完整掌握 Grothendieck 五大标准猜想 $A, B, C, D, \mathrm{Hdg}$ 并严格证明它们之间的核心蕴涵箭链；最后走通 Grothendieck 的梦想证明——用 $B(X) + \mathrm{Hdg}(X \times X)$ 通过 Rosati 对合与 Weil 正定性一举推出有限域上的黎曼猜想，并衔接[第 13 章 Tannaka 范畴与动机 Galois 群](./13-tannakian-categories-motivic-galois-group.md)及[第 14 章 Voevodsky $\mathbb{A}^1$-同伦与六函子](./14-voevodsky-a1-homotopy-six-functors.md)。

---

## 1. 一句话总结

紧 Kähler 流形上的 $(L, \Lambda, H)$ 构成 $\mathfrak{sl}_2(\mathbb{C})$ 表示并导出交替正定的 Hodge–Riemann 双线性关系；Grothendieck 把这一整套复几何刚性提纯为适用于一切 Weil 上同调的**标准猜想**（$A, B, C, D, \mathrm{Hdg}$）——在特征 $0$ 下它们受 Hodge 猜想统领，在特征 $p$ 下与 Tate 猜想及 BSD 猜想遥相呼应，且一旦 $B$ 与 $\mathrm{Hdg}$ 成立，便可通过 Rosati 对合与 Weil 正定性直接锁定有限域上的黎曼猜想 $\lvert\alpha\rvert = q^{k/2}$，为纯动机范畴奠定半单与阿贝尔的基石。

---

## 2. 复几何原型：Hard Lefschetz 定理、$\mathfrak{sl}_2$-结构与 Hodge–Riemann 双线性关系

在[第 10 章](./10-kahler-geometry-hodge-theory.md)中，我们看到紧 Kähler $n$-流形 $(X, \omega)$ 上的 Kähler 恒等式推出 $\Delta_{\mathrm{d}} = 2\Delta_\partial = 2\Delta_{\bar\partial}$，从而给出 Hodge 分解 $H^k(X, \mathbb{C}) = \bigoplus_{p+q=k} H^{p,q}(X)$。实际上，Kähler 形式 $\omega$ 还赋予整个上同调环 $H^*(X, \mathbb{C})$ 一个惊人刚性的 **$\mathfrak{sl}_2(\mathbb{C})$-表示结构**，它正是后面全部标准猜想的复几何母本。

### 2.1 算子三元组 $(L, \Lambda, H)$ 与 $\mathfrak{sl}_2(\mathbb{C})$ 对易关系

在紧 Kähler $n$-流形 $X$ 的光滑微分形式空间 $\mathcal{A}^*(X) = \bigoplus_{k=0}^{2n} \mathcal{A}^k(X)$ 上定义三个线性算子：

- **Lefschetz 升次算子** $L\colon \mathcal{A}^k(X) \to \mathcal{A}^{k+2}(X)$，$L(\alpha) := \omega \wedge \alpha$（双次数 $(1,1)$）；
- **对偶降次算子** $\Lambda := L^*\colon \mathcal{A}^k(X) \to \mathcal{A}^{k-2}(X)$（关于 $L^2$-内积 $\langle\alpha, \beta\rangle = \int_X \alpha \wedge \star\bar\beta$ 的伴随，双次数 $(-1,-1)$，满足 $\Lambda = \star^{-1} L \star$）；
- **次数（权重）算子** $H\colon \mathcal{A}^k(X) \to \mathcal{A}^k(X)$，在每个 $k$-形式上定义为

$$H(\alpha) := (k - n)\,\alpha.$$

**定理（$\mathfrak{sl}_2(\mathbb{C})$ 对易关系）**：在 $\mathcal{A}^*(X)$ 上（进而限制到调和形式空间 $\mathcal{H}^*(X) \cong H^*(X, \mathbb{C})$ 上），$(L, \Lambda, H)$ 精确满足李代数 $\mathfrak{sl}_2(\mathbb{C})$ 的标准 Chevalley 关系：

$$\boxed{\;[H, L] = 2L, \qquad [H, \Lambda] = -2\Lambda, \qquad [L, \Lambda] = H.\;}$$

> **符号约定对照**：部分教材（如 Huybrechts）取权重算子为 $h := (n - k)\mathrm{id} = -H$，此时对应关系写为 $[h, \Lambda] = 2\Lambda$、$[h, L] = -2L$、$[\Lambda, L] = h$（即 $[L, \Lambda] = -h$）。两者完全等价，只是把 $e \leftrightarrow f$ 互换；本章全程统一采用 $H = (k - n)\mathrm{id}$，使 $L$ 对应升算子 $e$、$\Lambda$ 对应降算子 $f$。

**证明**：

**1.** 前两条是纯次数计数。对任意 $\alpha \in \mathcal{A}^k(X)$，$L\alpha$ 是 $(k+2)$-形式，$\Lambda\alpha$ 是 $(k-2)$-形式，故

$$[H, L]\alpha = (k + 2 - n) L\alpha - (k - n) L\alpha = 2 L\alpha,$$

$$[H, \Lambda]\alpha = (k - 2 - n)\Lambda\alpha - (k - n)\Lambda\alpha = -2\Lambda\alpha.$$

**2.** 验证 $[L, \Lambda] = H$：该等式是逐点纯代数的，只需在任意点 $p \in X$ 取正交全纯坐标使 $\omega_p = \sum_{j=1}^n \omega_j$，其中 $\omega_j = \mathrm{d}x^j \wedge \mathrm{d}y^j$ 是第 $j$ 个正交复直线的面积元。于是 $L = \sum_{j=1}^n L_j$、$\Lambda = \sum_{j=1}^n \Lambda_j$，且不同指标的 $L_i, \Lambda_j$（$i \neq j$）互相交换。因此只需检验 $n = 1$ 的单个复直线情形：

- 对 $0$-形式 $1$：$L_1(1) = \omega_1$，$\Lambda_1(1) = 0$，且由 $\langle \Lambda_1\omega_1, 1\rangle = \langle \omega_1, \omega_1\rangle = 1$ 知 $\Lambda_1(\omega_1) = 1$。故 $[L_1, \Lambda_1](1) = L_1(0) - \Lambda_1(\omega_1) = -1 = (0 - 1)\cdot 1$；
- 对 $1$-形式 $\mathrm{d}x^1, \mathrm{d}y^1$：$L_1$ 与 $\Lambda_1$ 均映到 $0$，故 $[L_1, \Lambda_1] = 0 = (1 - 1)\mathrm{id}$；
- 对 $2$-形式 $\omega_1$：$[L_1, \Lambda_1](\omega_1) = L_1(1) - 0 = \omega_1 = (2 - 1)\omega_1$。

对 $n$ 个直交分量求和，在可分解形式 $\alpha_1 \wedge \cdots \wedge \alpha_n$（总次数 $k = \sum_{j=1}^n k_j$）上即得 $[L, \Lambda] = \sum_{j=1}^n (k_j - 1) = k - n = H$！

**3.** 验证它们保持调和形式：因为 $\mathrm{d}\omega = 0$，立即有 $[L, \mathrm{d}] = 0$。对[第 10 章](./10-kahler-geometry-hodge-theory.md)的 Kähler 恒等式 $[\Lambda, \bar\partial] = -i\partial^*$ 与 $[\Lambda, \partial] = i\bar\partial^*$ 取伴随，得 $[L, \bar\partial^*] = -i\partial$ 与 $[L, \partial^*] = i\bar\partial$，相加即 $[L, \mathrm{d}^*] = i(\bar\partial - \partial)$。于是

$$[L, \Delta_{\mathrm{d}}] = \mathrm{d}[L, \mathrm{d}^*] + [L, \mathrm{d}^*]\mathrm{d} = i\big((\partial + \bar\partial)(\bar\partial - \partial) + (\bar\partial - \partial)(\partial + \bar\partial)\big) = 0!$$

取伴随立得 $[\Lambda, \Delta_{\mathrm{d}}] = 0$，而 $H$ 显然与 $\Delta_{\mathrm{d}}$ 交换。故 $(L, \Lambda, H)$ 严格保持调和空间 $\mathcal{H}^*(X) \cong H^*(X, \mathbb{C})$！

### 2.2 Hard Lefschetz 定理与本原分解

回忆李代数 $\mathfrak{sl}_2(\mathbb{C})$ 有限维表示的基本结构：任何有限维表示都完全可约地分解为不可约表示 $V(m)$ 的直和，其中 $V(m)$ 的 $H$-权重对称地排成一条等差链 $-m, -m+2, \dots, m-2, m$；升算子 $L$ 的 $m$ 次幂把最低权重空间同构映到最高权重空间，而最低权重向量恰好由 $\ker(\Lambda)$ 刻画。

将其直接套用到 $H^*(X, \mathbb{C})$（$H$ 在 $H^k$ 上取权重 $k - n$），立刻收获复几何的两大柱石：

**推论 1（Hard Lefschetz 定理）**：对每个 $0 \le k \le n$，

$$\boxed{\;L^{n-k}\colon H^k(X, \mathbb{C}) \xrightarrow{\;\sim\;} H^{2n-k}(X, \mathbb{C})\;}$$

是线性同构（且保持 Hodge 分解，把 $H^{p,q}$ 同构映到 $H^{p+n-k,\, q+n-k}$）。特别地，当 $X \subset \mathbb{P}^N$ 是光滑复射影簇且 $[\omega] = c_1(\mathcal{O}_X(1)) \in H^2(X, \mathbb{Q})$ 为有理超平面类时，$L^{n-k}$ 在有理上同调上有定义，从而给出有理同构：

$$L^{n-k}\colon H^k(X, \mathbb{Q}) \xrightarrow{\;\sim\;} H^{2n-k}(X, \mathbb{Q}).$$

**推论 2（Lefschetz 本原分解）**：对 $0 \le m \le n$，定义**本原上同调（primitive cohomology）**为最低权重向量空间：

$$P^m(X) := \ker\!\left(L^{n-m+1}\colon H^m(X) \longrightarrow H^{2n-m+2}(X)\right) = \ker(\Lambda) \cap H^m(X).$$

则对一切 $0 \le k \le 2n$，有典范直和分解（且兼容 Hodge 分解 $P^m(X) = \bigoplus_{p+q=m} P^{p,q}(X)$）：

$$\boxed{\;H^k(X) = \bigoplus_{r \ge \max(0,\, k-n)} L^r\, P^{k-2r}(X).\;}$$

（在射影情形下，该分解在 $\mathbb{Q}$-系数上同样成立！直观地，一切上同调类都是从“中维以下最核心的本原类”反复楔乘超平面类 $\omega$ 繁殖出来的。）

### 2.3 Hodge–Riemann 双线性关系与曲面 Hodge 指标定理

在紧 Kähler 流形上，本原上同调不仅线性分解干净，其上的相交配对还满足严格的**交替正定性**。对 $0 \le k \le n$，在 $H^k(X, \mathbb{C})$ 上定义双线性型：

$$Q(\alpha, \beta) := (-1)^{k(k-1)/2} \int_X \alpha \wedge \beta \wedge \omega^{n-k}.$$

（易验 $Q(\beta, \alpha) = (-1)^k Q(\alpha, \beta)$：偶次对称、奇次反对称。）

**定理（Hodge–Riemann 双线性关系）**：在紧 Kähler $n$-流形 $X$ 上，本原分解与 Hodge 分解关于 $Q$ 满足：

**1. 正交性**：不同的 $(p, q)$ 分量之间满足 $Q(P^{p,q}(X), P^{p',q'}(X)) = 0$，除非 $(p', q') = (q, p)$（因为积分仅在总双次数为 $(n,n)$ 时非零，而 $\omega^{n-k}$ 贡献 $(n-k, n-k)$）。

**2. 交替正定性**：对任意非零的本原 $(p,q)$-类 $\alpha \in P^{p,q}(X)$（$p + q = k \le n$），有严格正定不等式：

$$\boxed{\;i^{p-q}\, Q(\alpha, \bar\alpha) = (-1)^{k(k-1)/2}\, i^{p-q} \int_X \alpha \wedge \bar\alpha \wedge \omega^{n-k} \gt 0.\;}$$

（核心证明思想：通过逐点验证 Hodge 星算子在局部正交标架下的作用，可证明对任意本原调和 $(p,q)$-形式 $\alpha \in P^{p,q}(X)$ 有恒等式 $\star\alpha = (-1)^{k(k+1)/2} i^{p-q} \frac{L^{n-k}\alpha}{(n-k)!}$；代入正定的 $L^2$-范数 $\int_X \alpha \wedge \star\bar\alpha \gt 0$ 并整理符号即得上式！）

特别注意**偶次中对角线 $(p,q) = (i, i)$**（$k = 2i \le n$）的特例：此时 $i^{p-q} = 1$，而 $k(k-1)/2 = i(2i-1) \equiv i \pmod 2$，于是对所有非零实本原 $(i,i)$-类 $\alpha \in P^{i,i}(X) \cap H^{2i}(X, \mathbb{R})$ 有：

$$(-1)^i \int_X \alpha \wedge \alpha \wedge \omega^{n-2i} \gt 0!$$

请牢记这个符号 $(-1)^i$——它将在第 4 节原封不动地化身为 Grothendieck 的 **Hodge 标准猜想 $\mathrm{Hdg}(X)$**！

#### 特例与显式验算：光滑射影曲面的 Hodge 指标定理

取 $n = 2$（光滑复射影曲面 $X$）与 $k = 2$。考察实 $(1,1)$-上同调空间 $H^{1,1}(X, \mathbb{R}) := H^2(X, \mathbb{R}) \cap H^{1,1}(X)$。由 Lefschetz 本原分解，

$$H^{1,1}(X, \mathbb{R}) = \mathbb{R}[\omega] \oplus P^{1,1}(X, \mathbb{R}).$$

- 这两个直和项关于相交配对 $(x, y) \mapsto \int_X x \wedge y$ **正交**：因为 $\alpha \in P^2 \iff \omega \wedge \alpha = 0 \implies \int_X \omega \wedge \alpha = 0$。
- 在一维直线 $\mathbb{R}[\omega]$ 上：$\int_X \omega \wedge \omega = \int_X \omega^2 = 2\,\mathrm{Vol}(X) \gt 0$，**正定**（贡献 $1$ 个正特征值）。
- 在 $(h^{1,1}-1)$ 维空间 $P^{1,1}(X, \mathbb{R})$ 上：由上面 $i = 1$ 的 Hodge–Riemann 关系，$(-1)^1 \int_X \alpha \wedge \alpha \gt 0$，即 **$\int_X \alpha \wedge \alpha \lt 0$，严格负定**（贡献 $h^{1,1}-1$ 个负特征值）！

**推论（Hodge 指标定理 / Hodge Index Theorem）**：在光滑复射影曲面 $X$ 上，相交形式在 $H^{1,1}(X, \mathbb{R})$ 上的符号差精确为 $(1,\, h^{1,1} - 1)$。进一步限制到 Néron–Severi 空间 $\operatorname{NS}(X)_{\mathbb{R}} \subset H^{1,1}(X, \mathbb{R})$（其中包含丰沛超平面类 $[\omega]$），其与 $\mathbb{R}[\omega]$ 的正交补完全落入负定子空间 $P^{1,1}(X, \mathbb{R})$，故相交形式在 $\operatorname{NS}(X)_{\mathbb{R}}$ 上的符号差精确为

$$\boxed{\;\operatorname{sig}\!\left(\operatorname{NS}(X)_{\mathbb{R}}\right) = (1,\; \rho - 1),\;}$$

其中 $\rho = \operatorname{rank}\operatorname{NS}(X)$ 为 Picard 数。

**显式验算：$X = \mathbb{P}^1 \times \mathbb{P}^1$**。  
记两条纤维类 $F_1 := [\{\mathrm{pt}\} \times \mathbb{P}^1]$ 与 $F_2 := [\mathbb{P}^1 \times \{\mathrm{pt}\}]$。它们张成 $\operatorname{NS}(X) = \mathbb{Z} F_1 \oplus \mathbb{Z} F_2$（$\rho = h^{1,1} = 2$），满足 $F_1^2 = F_2^2 = 0$、$F_1 \cdot F_2 = 1$，相交矩阵为

$$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix},$$

其特征值为 $+1, -1$，符号差正是 $(1, 1) = (1, \rho - 1)$！通过 Segre 嵌入 $\mathbb{P}^1 \times \mathbb{P}^1 \hookrightarrow \mathbb{P}^3$，超平面截面类为 $H_{\mathrm{amp}} = F_1 + F_2$，它的自交数 $H_{\mathrm{amp}}^2 = (F_1 + F_2)^2 = 2 \gt 0$；与它正交的本原类为 $F_1 - F_2$（因 $(F_1 - F_2)\cdot(F_1 + F_2) = F_1^2 - F_2^2 = 0$），自交数为

$$(F_1 - F_2)^2 = F_1^2 - 2 F_1\cdot F_2 + F_2^2 = -2 \lt 0!$$

---

## 3. Hodge 猜想再审视与 Tate 猜想

上一节的理论完全建立在复流形的微分形式之上；但代数几何的真正主角是**代数闭链（子簇的有理线性组合）**，它们不仅存在于 $\mathbb{C}$ 上，也存在于数域与有限域上。把“哪些上同调类真正来自代数子簇”这个问题分别放在复 Betti 上同调和 $\ell$-进平展上同调中，就得到 20 世纪最著名的双生兄弟——**Hodge 猜想**与 **Tate 猜想**。

### 3.1 Hodge 猜想再审视：Lefschetz $(1,1)$ 定理与有理系数的必然性

回忆[第 10 章](./10-kahler-geometry-hodge-theory.md)，设 $X$ 是光滑复射影簇。每个余维 $p$ 代数闭链给出一个闭链类，定义映射

$$\operatorname{cl}\colon \mathrm{CH}^p(X)_{\mathbb{Q}} \longrightarrow \operatorname{Hdg}^p(X) := H^{2p}(X, \mathbb{Q}) \cap H^{p,p}(X).$$

**Hodge 猜想**断言：对一切 $p$，$\operatorname{cl}$ 都是**满射**（即每一个有理 Hodge 类都是代数闭链类的有理线性组合）。

**$p = 1$ 的完全胜利（Lefschetz $(1,1)$ 定理）**：我们在[第 9 章](./09-complex-manifolds-sheaves-cohomology.md)已经走过其核心论证——取指数层正合列 $0 \to \mathbb{Z} \to \mathcal{O}_X \xrightarrow{\exp(2\pi i\cdot)} \mathcal{O}_X^\times \to 0$ 的长正合列：

$$\cdots \longrightarrow H^1(X, \mathcal{O}_X^\times) \xrightarrow{\;c_1\;} H^2(X, \mathbb{Z}) \xrightarrow{\;\mathrm{pr}_{0,2}\;} H^2(X, \mathcal{O}_X) \longrightarrow \cdots$$

其中 $H^1(X, \mathcal{O}_X^\times) = \operatorname{Pic}(X)$ 是全纯（在射影簇上由 GAGA 即代数）线丛/除子类群，而 $H^2(X, \mathcal{O}_X) \cong H^{0,2}(X)$。一个整类 $\alpha \in H^2(X, \mathbb{Z})$ 是实的，故其 $(0,2)$-分量为零当且仅当 $(2,0)$-分量也同时为零，即 $\alpha \in H^{1,1}(X)$。因此

$$\operatorname{im}(c_1) = \ker(\mathrm{pr}_{0,2}) = H^2(X, \mathbb{Z}) \cap H^{1,1}(X)!$$

注意：对 $p = 1$，Lefschetz $(1,1)$ 定理甚至在**整系数 $\mathbb{Z}$** 下就成立！

**为什么 $p \ge 2$ 时必须取 $\mathbb{Q}$-系数？（Atiyah–Hirzebruch 反例）**：Hodge 最初在 1950 年曾问，是否对所有 $p$ 都有整系数版本 $\mathrm{CH}^p(X) \twoheadrightarrow H^{2p}(X, \mathbb{Z}) \cap H^{p,p}(X)$？答案是**否定的**！

1962 年，**Atiyah 与 Hirzebruch** 利用拓扑 $K$-理论与 Steenrod 平方运算（$\mathrm{Sq}^3$），在某个 $7$ 维光滑复射影簇 $X$ 上构造了一个非零的**挠上同调类** $\alpha \in H^4(X, \mathbb{Z})_{\mathrm{tors}}$。因为任何挠类在张量 $\mathbb{C}$ 后都映成 $0 \in H^4(X, \mathbb{C})$，它**自动**属于 $H^4(X, \mathbb{Z}) \cap H^{2,2}(X)$；然而拓扑上的 Steenrod 障碍证明 $\alpha$ **绝对不可能是任何代数闭链的整系数线性组合**！（后来 Kollár 在 1990 年进一步利用非常一般的 $\mathbb{P}^4$ 中高次超曲面证明，即便模掉挠部分，整系数 Hodge 猜想对 $p = 2$ 仍然不成立——某些无挠整 Hodge 类本身不是整代数闭链，但乘上某个正整数倍数后才是！）正因如此，**张量 $\mathbb{Q}$ 既是杀掉挠障碍、也是允许分母倍数的必要条件**。

> **前沿注记**：对于 $p \ge 2$，一般情形的 Hodge 猜想至今仍未解决（即便是阿贝尔簇的高余维 Weil 类也长期悬而未决）。2026 年 10 月，OpenAI 发布了一篇预印本，宣称证明了复乘（CM）阿贝尔簇情形的 Hodge 猜想；该工作目前尚未经过同行评审，仍有待数学界完整检验。

### 3.2 Tate 猜想：数域与有限域双版本

在一般的算术基域 $k$ 上，我们不再有复拓扑和 Hodge 分解，但我们有[第 6 章](./06-weil-cohomology-and-etale-cohomology.md)的 $\ell$-进平展上同调与绝对 Galois 群 $G_k := \operatorname{Gal}(\bar k / k)$ 的作用！

设 $k$ 是**有限生成域**（最重要的两类：数域 $k/\mathbb{Q}$ 或有限域 $k = \mathbb{F}_q$），$\ell \neq \operatorname{char}(k)$ 是素数，$X/k$ 是维数为 $n$ 的光滑射影簇。回忆 Tate 扭转 $\mathbb{Q}_\ell(1) := (\varprojlim_m \mu_{\ell^m}(\bar k)) \otimes_{\mathbb{Z}_\ell} \mathbb{Q}_\ell$（其上几何 Frobenius $\mathrm{Frob}_q$ 的作用是乘以 $q^{-1}$），以及 $\mathbb{Q}_\ell(p) := \mathbb{Q}_\ell(1)^{\otimes p}$。余维 $p$ 代数闭链在几何 Frobenius 下按 $q^p$ 缩放，因此经 $\mathbb{Q}_\ell(p)$ 扭转后正好变成 **$G_k$-不变类**！于是我们有 $\ell$-进闭链类映射：

$$\operatorname{cl}_\ell\colon \mathrm{CH}^p(X)_{\mathbb{Q}_\ell} \longrightarrow H^{2p}_{\text{ét}}(X_{\bar k}, \mathbb{Q}_\ell(p))^{G_k}.$$

**Tate 猜想 $T^p(X, \ell)$（1963）**：对任意有限生成域 $k$ 上的光滑射影簇 $X$ 与任意 $p \ge 0$、$\ell \neq \operatorname{char}(k)$，闭链类映射 $\operatorname{cl}_\ell$ 是**满射**！也就是说，**Galois 不变性在 $\ell$-进世界里扮演的正是 Hodge $(p,p)$ 条件在复几何里的角色**。

当基域是**有限域 $k = \mathbb{F}_q$** 时，$G_{\mathbb{F}_q} = \widehat{\mathbb{Z}}$ 由几何 Frobenius $\mathrm{Frob}_q$ 拓扑生成，Tate 猜想立刻与 Zeta 函数的极点阶数发生剧烈化学反应！回忆[第 5 章](./05-weil-conjectures.md)与[第 6 章](./06-weil-cohomology-and-etale-cohomology.md)：

$$\zeta_X(s) := Z(X, q^{-s}) = \prod_{k=0}^{2n} P_k(q^{-s})^{(-1)^{k+1}}, \qquad P_k(T) = \det\!\left(I - T\,\mathrm{Frob}_q^* \;\middle\lvert\; H^k_{\text{ét}}(X_{\bar{\mathbb{F}}_q}, \mathbb{Q}_\ell)\right).$$

由 Deligne 证明的 Weil 猜想 3，$P_k(T)$ 的每个倒数根 $\alpha$ 都满足 $\lvert\alpha\rvert = q^{k/2}$。因此，在 $s = p$（即 $T = q^{-p}$）处，$P_k(q^{-s})$ 能取到零的**唯一可能**是 $k/2 = p$，即 **$k = 2p$**！因为 $2p$ 是偶数，$P_{2p}(q^{-s})$ 恰好位于 $\zeta_X(s)$ 的**分母**上，所以 $\zeta_X(s)$ 在 $s = p$ 处的极点阶数精确等于 $\mathrm{Frob}_q^*$ 在 $H^{2p}_{\text{ét}}(X_{\bar{\mathbb{F}}_q}, \mathbb{Q}_\ell(p))$ 上特征值 $1$ 的**代数重数**：

$$-\operatorname{ord}_{s=p} \zeta_X(s) = \operatorname{ord}_{T=q^{-p}} P_{2p}(T) = \operatorname{mult}_{\mathrm{alg}}\!\left(1,\; \mathrm{Frob}_q^* \;\middle\lvert\; H^{2p}_{\text{ét}}(X_{\bar{\mathbb{F}}_q}, \mathbb{Q}_\ell(p))\right).$$

记 $\mathcal{Z}^p_{\mathrm{num}}(X) := \mathcal{Z}^p(X)/\sim_{\mathrm{num}}$ 为模去数值等价的余维 $p$ 闭链群，而 $A^p_\ell(X) := \operatorname{im}(\mathrm{CH}^p(X)_{\mathbb{Q}} \to H^{2p}_{\text{ét}}(X_{\bar{\mathbb{F}}_q}, \mathbb{Q}_\ell(p)))$。我们天然有一串严格的不等式链：

$$\operatorname{rank} \mathcal{Z}^p_{\mathrm{num}}(X) \;\le\; \dim_{\mathbb{Q}} A^p_\ell(X) \;\le\; \dim_{\mathbb{Q}_\ell} H^{2p}_{\text{ét}}(X_{\bar{\mathbb{F}}_q}, \mathbb{Q}_\ell(p))^{G_{\mathbb{F}_q}} \;\le\; -\operatorname{ord}_{s=p} \zeta_X(s).$$

**强 Tate 猜想（有限域极点版本）**：首尾两端的数值精确相等：

$$\boxed{\;-\operatorname{ord}_{s=p} \zeta_X(s) = \operatorname{rank} \mathcal{Z}^p_{\mathrm{num}}(X).\;}$$

盯着上面的不等式链，立刻看出强 Tate 猜想成立**当且仅当中间三个不等号全部取等**：
1. 数值等价等于 $\ell$-进同调等价（$\operatorname{rank}\mathcal{Z}^p_{\mathrm{num}}(X) = \dim_{\mathbb{Q}} A^p_\ell(X)$，即第 4 节的猜想 $D(X)$）；
2. **Tate 满射性 $T^p(X, \ell)$**（$A^p_\ell(X) \otimes_{\mathbb{Q}} \mathbb{Q}_\ell = H^{2p}(p)^{G_{\mathbb{F}_q}}$）；
3. **Frobenius 的半单性**（$\mathrm{Frob}_q^*$ 在特征值 $1$ 处没有非平凡 Jordan 块，从而几何重数等于代数重数！）。

（注：Tate 在 1994 年证明，只要 $T^p(X,\ell)$、$T^{n-p}(X,\ell)$ 以及特征值 $1$ 处的半单性同时成立，第 1 条“数值等价 = 同调等价”就会自动被免费送出！）

### 3.3 与 BSD 猜想的惊人血缘：Artin–Tate 公式与已知进展

把有限域强 Tate 猜想特化到最贴近直觉的情形——**光滑射影曲面 $X/\mathbb{F}_q$ 的除子（$p = 1$）**。此时 $\mathcal{Z}^1_{\mathrm{num}}(X) = \operatorname{NS}(X)/\mathrm{tors}$ 的秩就是 Picard 数 $\rho(X)$，强 Tate 猜想断言 $P_2(q^{-s})$ 在 $s = 1$ 处的零点阶数恰好等于 $\rho(X)$。

Artin 与 Tate（1966）进一步写出了 $P_2(q^{-s})$ 在 $s = 1$ 处的**首项系数公式（Artin–Tate 公式）**：假设 $\operatorname{Br}(X)[\ell^\infty]$ 有限（Milne 1975 证明这在曲面除子情形下**完全等价于** Tate 猜想 $T^1(X,\ell)$！），则

$$\boxed{\;\lim_{s \to 1} \frac{P_2(q^{-s})}{(1 - q^{1-s})^{\rho(X)}} = \frac{\lvert\operatorname{Br}(X)\rvert \cdot \lvert\det(D_i \cdot D_j)\rvert}{q^{\alpha(X)} \cdot \lvert\operatorname{NS}(X)_{\mathrm{tors}}\rvert^2},\;}$$

其中 $\operatorname{Br}(X) := H^2_{\text{ét}}(X, \mathbb{G}_m)$ 是 $X$ 的上同调 Brauer 群，$\det(D_i \cdot D_j)$ 是 $\operatorname{NS}(X)/\mathrm{tors}$ 一组基底的相交行列式，而 $\alpha(X) = \chi(X, \mathcal{O}_X) - 1 + \dim\operatorname{Pic}^0(X)$。

**直通 BSD 猜想的桥梁**：回顾[数论第 10 章](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)！设 $K = \mathbb{F}_q(t)$ 是函数域，$E/K$ 是一条非常数椭圆曲线。它的正则极小射影模型就是一条纤维化在 $\mathbb{P}^1_{\mathbb{F}_q}$ 上的**椭圆曲面** $\pi\colon X \to \mathbb{P}^1_{\mathbb{F}_q}$！两者之间存在令人震撼的逐项词典：

| 椭圆曲面 $X/\mathbb{F}_q$ 的 Tate / Artin–Tate 理论 | 椭圆曲线 $E/K$ 的 BSD 猜想 |
| :--- | :--- |
| $P_2(q^{-s})$（拆去两项 $(1 - q^{1-s})$ 与坏纤维因子） | Hasse–Weil $L$-函数 $L(E/K, s)$ |
| Picard 数 $\rho(X)$（经 Shioda–Tate 公式 $\rho(X) = 2 + r + \sum_v(m_v - 1)$） | Mordell–Weil 秩 $r = \operatorname{rank} E(K)$ |
| 曲面的 Brauer 群 $\operatorname{Br}(X)$ | Tate–Shafarevich 群 $\text{Ш}(E/K)$ |
| 相交行列式 $\lvert\det(D_i \cdot D_j)\rvert$ | 典范高度调节子 $R_E$ × Tamagawa 数乘积 |
| 挠除子类群 $\lvert\operatorname{NS}(X)_{\mathrm{tors}}\rvert^2$ | 挠点群 $\lvert E(K)_{\mathrm{tors}}\rvert^2$ |

换言之：**函数域上椭圆曲线的 BSD 猜想，与对应椭圆曲面的除子 Tate 猜想 + Artin–Tate 公式是完完全全的同一件事！** 这揭示了 *Post-Millennium Problem 2*（BSD / Bloch–Kato）与 *Post-Millennium Problem 3*（Hodge / Tate / 动机）在血脉深处的合流。

**Tate 猜想的经典里程碑与最新动向**：
- **Tate（1966）**：证明了有限域上阿贝尔簇的除子情形 $T^1(A, \ell)$（同时等价于著名的自同态同构定理 $\operatorname{End}(A)\otimes\mathbb{Z}_\ell \xrightarrow{\sim} \operatorname{End}_{G_{\mathbb{F}_q}}(T_\ell A)$）。
- **Faltings（1983）**：作为证明 Mordell 猜想的核心一步，攻克了**数域上阿贝尔簇的除子 Tate 猜想 $T^1(A, \ell)$**（及半单性定理）。
- **K3 曲面（2013–2016）**：经 Nygaard–Ogus、Maulik、Charles、Madapusi Pera、Kim–Madapusi Pera 等人接力，攻克了有限域上几乎所有特征的 K3 曲面的除子 Tate 猜想。
- **前沿注记**：2026 年 12 月 19 日，OpenAI 发布了一篇预印本，宣称证明了正特征域上光滑射影簇的除子（$p = 1$）Tate 猜想；该结果同样尚未经过同行评审，尚待学术界独立核查。

---

## 4. Grothendieck 标准猜想（Standard Conjectures）全景

在[第 7 章](./07-grothendieck-motives.md)中，我们构造了纯 Chow 动机范畴 $\mathrm{Mot}_{\mathrm{rat}}$；然而要让纯动机范畴成为一个漂亮的**半单阿贝尔范畴**（从而在第 13 章提取出真正的“动机 Galois 群”），有理等价太细了，必须把代数闭链模去**数值等价**（或同调等价），而且还必须保证对角线的 Künneth 投影算子 $\pi_i$ 本身是代数的！

1968 年，Grothendieck（以及独立同步思考的 Bombieri）提炼出一组名为**标准猜想（Standard Conjectures）**的公理蓝图：它们把第 2 节 Kähler 几何的 Hard Lefschetz 与 Hodge–Riemann 全部翻译成纯代数闭链的语言，企图一举同时解决纯动机的结构问题与 Weil 猜想。

### 4.1 舞台设定

固定代数闭域 $k$ 上光滑射影簇范畴的一套 Weil 上同调理论 $H^*$（系数在特征 $0$ 域 $K$ 中，例如特征 $0$ 时的 Betti 上同调，或任意特征下 $\ell \neq \operatorname{char}(k)$ 的 $\ell$-进平展上同调），并假定 $H^*$ 满足 Hard Lefschetz 定理（对 Betti 是第 2 节定理；对 $\ell$-进上同调由 Deligne 的 Weil II 定理 1980 确立！）。

对维数为 $n$ 的光滑射影簇 $X$，固定一个丰沛超平面截面类 $L = [\omega] \in H^2(X)(1)$（杯积算子 $L\colon H^i(X) \to H^{i+2}(X)(1)$）。记余维 $i$ 代数闭链类的 $\mathbb{Q}$-向量空间为

$$A^i(X) := \operatorname{im}\!\left(\operatorname{cl}\colon \mathrm{CH}^i(X)_{\mathbb{Q}} \longrightarrow H^{2i}(X)(i)\right) \cong \mathcal{Z}^i_{\mathrm{hom}}(X)_{\mathbb{Q}}.$$

回忆：一个代数对应 $u \in A^{n+r}(X \times X)$ 通过 $u_*(\alpha) := (\mathrm{pr}_2)_*(\mathrm{pr}_1^*\alpha \smile u)$ 诱导移位 $2r$ 次的线性映射 $u_*\colon H^i(X) \to H^{i+2r}(X)(r)$。特别地：
- $L$ 由 $A^{n+1}(X \times X)$ 中的代数对应 $\Delta_*(H_{\mathrm{amp}})$ 诱导（$r = +1$）；
- 保持次数的自同态由 $A^n(X \times X)$ 诱导（$r = 0$）；
- 由 Hard Lefschetz 的 $\mathfrak{sl}_2$-结构唯一确定的降次算子 $\Lambda\colon H^i(X) \to H^{i-2}(X)(-1)$（满足 $[L, \Lambda] = (i - n)\mathrm{id}$）具有度数 $r = -1$，故若它是代数的，其对应必落在 $A^{n-1}(X \times X)$ 中。

### 4.2 五大标准猜想的精确陈述

**1. 猜想 $A(X, L)$（代数闭链上的 Lefschetz 定理）**：对每个满足 $2i \le n$ 的整数 $i$，限制在代数闭链类上的杯积映射

$$L^{n-2i}\colon A^i(X) \xrightarrow{\;\sim\;} A^{n-i}(X)$$

是同构。（因其在整个 $H^{2i}(X)(i) \to H^{2n-2i}(X)(n-i)$ 上已是同构，单射性自动成立；实质内容是**满射性**！）

**2. 猜想 $B(X)$（Lefschetz 标准猜想）**：降次算子 $\Lambda\colon H^i(X) \to H^{i-2}(X)(-1)$ 由一个代数对应 $u_\Lambda \in A^{n-1}(X \times X)$ 诱导！（Kleiman 证明：这等价于对所有 $0 \le i \le n$，Hard Lefschetz 的逆同构 $(L^{n-i})^{-1}\colon H^{2n-i}(X)(n-i) \xrightarrow{\sim} H^i(X)$ 都由代数对应诱导；并且 $B(X)$ 的真假**不依赖于**丰沛类 $L$ 的选取！）

**3. 猜想 $C(X)$（Künneth 标准猜想）**：对角线类的 Künneth 分解

$$[\Delta_X] = \sum_{i=0}^{2n} \pi_i, \qquad \pi_i \in H^{2n-i}(X)(n) \otimes H^i(X) \subset H^{2n}(X \times X)(n)$$

中的每一个投影分量 $\pi_i$ 都是代数闭链类，即 $\pi_i \in A^n(X \times X)$！

> **一个珍贵的已证定理**：在**有限域 $\mathbb{F}_q$ 上，$C(X)$ 已经完全被证明！**（Katz–Messing 1974）。妙招极其优雅：由 Deligne 的 Weil 猜想 3，$\mathrm{Frob}_q^*$ 在不同 $H^i(X)$ 上的特征值模长分别是 $q^{i/2}$，彼此完全不相交！因此每个投影 $\pi_i$ 都可以写成 $\mathrm{Frob}_q^*$ 的 Lagrange 插值有理多项式——而 $\mathrm{Frob}_q^*$ 本身由代数对应 $\Gamma_F^t$ 诱导，故 $\pi_i$ 必是代数的！反倒是特征 $0$ 下的 $C(X)$ 至今普遍未决。

**4. 猜想 $D(X)$（数值等价 = 同调等价）**：对所有 $0 \le i \le n$，

$$\mathcal{Z}^i_{\mathrm{hom}}(X)_{\mathbb{Q}} = \mathcal{Z}^i_{\mathrm{num}}(X)_{\mathbb{Q}}.$$

等价地说：如果 $\alpha \in A^i(X)$ 与一切 $\beta \in A^{n-i}(X)$ 的相交配对 $\langle \alpha, \beta \rangle := \operatorname{tr}(\alpha \smile \beta)$ 均为 $0$，则 $\alpha = 0 \in H^{2i}(X)(i)$。

**5. 猜想 $\mathrm{Hdg}(X)$（Hodge 标准猜想）**：对每个满足 $2i \le n$ 的 $i$，在本原代数闭链空间 $P^i_{\mathrm{alg}}(X) := A^i(X) \cap \ker(L^{n-2i+1})$ 上，对称双线性型

$$(x, y) \longmapsto (-1)^i\, \langle x,\, L^{n-2i} y \rangle$$

是**正定的**！（即对一切非零 $x \in P^i_{\mathrm{alg}}(X)$，严格有 $(-1)^i \langle x, L^{n-2i} x \rangle \gt 0$。）

- **在特征 $0$ 下**：对比第 2.3 节可知，**$\mathrm{Hdg}(X)$ 已经是定理**（Hodge–Riemann 双线性关系的直接推论）！
- **在特征 $p \gt 0$ 下**：$n = 1$ 平凡成立，$n = 2$ 是曲面 Hodge 指标定理的纯代数证明（Segre / Grothendieck，借助 Riemann–Roch 证得）；但对 **$n \ge 3$ 至今完全开放**！

### 4.3 严密的逻辑蕴涵网络（核心箭链证明）

五大标准猜想并非一盘散沙，它们由一套极其精密的代数箭链咬合在一起：

```text
  [特征 0: Hodge 猜想(X×X)]
              |
              v
            B(X)  ======>  C(X)   (有限域上已由 Katz–Messing 证得)
              |
              v
          A(X, L)  +  Hdg(X)  ======>  D(X)   (特征 0 下 Hdg(X) 已知!)
                         ^
                         |
              [特征 0: Hodge–Riemann 定理]
```

下面亲手证明其中三条最关键的箭头！

#### 证明 1：$B(X) \implies C(X)$（3 行 Lagrange 插值）

设 $B(X)$ 成立，即 $\Lambda \in A^{n-1}(X \times X)$ 是代数对应。由于 $L \in A^{n+1}(X \times X)$ 天然是代数对应，两者的对应复合 $L \circ \Lambda$ 与 $\Lambda \circ L$ 均落在 $A^n(X \times X)$ 中，故它们的交换子

$$H := L \circ \Lambda - \Lambda \circ L \in A^n(X \times X)$$

是一个代数对应！由第 2.1 节的 $\mathfrak{sl}_2$-关系，$H$ 在每个 $H^j(X)$ 上恰好表现为乘以标量 $j - n$。这些特征值 $-n, -n+1, \dots, n-1, n$ 是 $2n + 1$ 个**两两互异的有理整数**。因此，把整个 $H^*(X)$ 投影到第 $k$ 阶分量 $H^k(X)$ 的 Künneth 投影算子 $\pi_k$ 可以显式写成 $H$ 的有理插值多项式：

$$\pi_k = \prod_{\substack{0 \le j \le 2n \\ j \neq k}} \frac{H - (j - n)\Delta_X}{k - j} \in \mathbb{Q}[H] \subset A^n(X \times X)!$$

故每个 $\pi_k$ 都是代数闭链类，$C(X)$ 得证！

#### 证明 2：$B(X) \implies A(X, L)$

对 $2i \le n$，$L^{n-2i}\colon A^i(X) \to A^{n-i}(X)$ 显然良定且单射（因它是 $H^{2i} \xrightarrow{\sim} H^{2n-2i}$ 的限制）。另一方面，按 $B(X)$ 的等价表述，逆同构 $(L^{n-2i})^{-1}\colon H^{2n-2i}(X)(n-i) \to H^{2i}(X)(i)$ 由代数对应诱导（事实上，在 $\mathfrak{sl}_2$-表示里，本原子空间与 $(L^{n-2i})^{-1}$ 全都可以写成 $L$ 与 $\Lambda$ 的有理多项式！）。代数对应把代数闭链类映到代数闭链类，因此 $(L^{n-2i})^{-1}(A^{n-i}(X)) \subset A^i(X)$，即 $L^{n-2i}\colon A^i(X) \to A^{n-i}(X)$ 也是满射，从而是同构！

#### 证明 3：$A(X, L) + \mathrm{Hdg}(X) \implies D(X)$（从而 $B(X) + \mathrm{Hdg}(X) \implies D(X)$）

**第一步（归约到 $2i \le n$）**：若 $2i \gt n$，记 $j := n - i$（则 $2j \lt n$）。由 $A(X, L)$，$L^{n-2j}\colon A^j(X) \xrightarrow{\sim} A^i(X)$ 是同构。设 $\alpha \in A^i(X)$ 数值为零，写出 $\alpha = L^{n-2j}\gamma$（$\gamma \in A^j(X)$）。对任意 $\delta \in A^{n-j}(X) = A^i(X)$，写出 $\delta = L^{n-2j}\beta$（$\beta \in A^j(X)$），则

$$\langle \gamma, \delta \rangle = \langle \gamma, L^{n-2j}\beta \rangle = \langle L^{n-2j}\gamma, \beta \rangle = \langle \alpha, \beta \rangle = 0.$$

这说明 $\gamma \in A^j(X)$ 也是数值为零的；只要证得 $2j \le n$ 情形的 $D(X)$，就有 $\gamma = 0$，进而 $\alpha = 0$。

**第二步（用 $A(X, L)$ 把本原分解限制到 $A^i(X)$）**：设 $2i \le n$。对 $i$ 归纳证明

$$A^i(X) = \bigoplus_{r=0}^i L^r\, P^{i-r}_{\mathrm{alg}}(X).$$

$i = 0$ 时显然。对一般 $i \ge 1$，任取 $\alpha \in A^i(X)$，则 $L^{n-2i+1}\alpha \in A^{n-i+1}(X)$。由 $A(X, L)$ 应用于 $i - 1$，映射 $L^{n-2(i-1)}\colon A^{i-1}(X) \xrightarrow{\sim} A^{n-i+1}(X)$ 是同构，故存在唯一 $\eta \in A^{i-1}(X)$ 使得 $L^{n-2i+2}\eta = L^{n-2i+1}\alpha$，即 $\alpha - L\eta \in A^i(X) \cap \ker(L^{n-2i+1}) = P^i_{\mathrm{alg}}(X)$。于是 $A^i(X) = P^i_{\mathrm{alg}}(X) \oplus L A^{i-1}(X)$，归纳即得所求分解！

**第三步（用 $\mathrm{Hdg}(X)$ 证非退化）**：设 $\alpha = \sum_{r=0}^i L^r x_r \in A^i(X)$（$x_r \in P^{i-r}_{\mathrm{alg}}(X)$）数值为零。构造测试代数闭链

$$\beta := \sum_{s=0}^i (-1)^{i-s}\, L^{n-2i+s} x_s \in A^{n-i}(X).$$

计算相交配对：

$$\langle \alpha, \beta \rangle = \sum_{r=0}^i \sum_{s=0}^i (-1)^{i-s}\, \langle x_r,\; L^{n-2i+r+s} x_s \rangle.$$

检查所有交叉项 $r \neq s$：若 $r \gt s$，则指数 $n - 2i + r + s \ge n - 2(i - s) + 1$，由 $x_s \in P^{i-s}_{\mathrm{alg}}(X) = \ker(L^{n-2(i-s)+1})$ 知 $L^{n-2i+r+s} x_s = 0$；若 $r \lt s$，把 $L$ 移到左端同理得 $L^{n-2i+r+s} x_r = 0$！因此交叉项全部消失，只剩下对角项 $r = s$：

$$0 = \langle \alpha, \beta \rangle = \sum_{r=0}^i (-1)^{i-r}\, \langle x_r,\; L^{n-2(i-r)} x_r \rangle.$$

由 $\mathrm{Hdg}(X)$，右边每一项均 $\ge 0$ 且仅在 $x_r = 0$ 时取零。因此所有 $x_r = 0$，即 $\alpha = 0$！$D(X)$ 证毕！

#### 附注：特征 $0$ 下 Hodge 猜想统领全部标准猜想

在特征 $0$ 中，$\Lambda$ 在 $X \times X$ 上的图像类 $[\Lambda] \in H^{2n-2}(X \times X, \mathbb{Q})$ 是一个有理 $(n-1, n-1)$ Hodge 类（完整验算见自检题 5）。因此 **Hodge 猜想 $\implies B(X)$**；而特征 $0$ 下 $\mathrm{Hdg}(X)$ 本就是定理，于是 **Hodge 猜想一经成立，特征 $0$ 下的全部五大标准猜想 $A, B, C, D, \mathrm{Hdg}$ 将全盘落袋！**

---

## 5. 核心高潮：用标准猜想推出 Weil 猜想（Grothendieck 的梦想证明）

Grothendieck 提出标准猜想最初最激动人心的动因之一，便是要用一套**纯粹而统一的代数正定性论证**，把 Weil 猜想第 3 条——**有限域上的黎曼猜想**（[第 5 章](./05-weil-conjectures.md)）一举拿下。下面我们来完整欣赏这座被誉为“代数几何最美的未竟桥梁”的证明。

设 $X$ 是有限域 $\mathbb{F}_q$ 上维数为 $n$ 的光滑射影簇，$H^*(X) = H^*_{\text{ét}}(X_{\bar{\mathbb{F}}_q}, \mathbb{Q}_\ell)$（$\ell \nmid q$），固定丰沛超平面类 $L \in H^2(X)$（在 $\bar{\mathbb{F}}_q$ 上固定 $\mathbb{Q}_\ell(1) \cong \mathbb{Q}_\ell$ 以简化扭转记号，同时严格追踪 Frobenius 产生的 $q$ 的幂次）。

**定理（Grothendieck 1969，Kleiman 1968）**：若 $B(X)$ 与 $\mathrm{Hdg}(X \times X)$ 成立，则几何 Frobenius 态射 $F\colon X \to X$ 在每个 $H^k(X)$（$0 \le k \le 2n$）上的诱导作用 $F^*$ 是半单的，且其每个复特征值 $\alpha$ 均满足

$$\boxed{\;\lvert\alpha\rvert = q^{k/2}.\;}$$

证明分为四个环环相扣的步骤：

### 5.1 第一步：归约到本原上同调 $P^m(X)$（$0 \le m \le n$）

因为 $F$ 是把坐标升 $q$ 次幂的态射，它在超平面线丛 $\mathcal{O}_X(1)$ 上的拉回为 $F^*\mathcal{O}_X(1) \cong \mathcal{O}_X(q)$，所以

$$F^*(L) = q\, L.$$

由此立即推出两个推论：
1. 对 $0 \le m \le n$，$F^*$ 保持本原上同调 $P^m(X) = \ker(L^{n-m+1})$：若 $L^{n-m+1} x = 0$，则 $q^{n-m+1} L^{n-m+1} F^*(x) = F^*(L^{n-m+1} x) = 0 \implies F^*(x) \in P^m(X)$。
2. 在 Lefschetz 本原分解 $H^k(X) = \bigoplus_{r \ge \max(0, k-n)} L^r P^{k-2r}(X)$ 的每一块上，$F^*(L^r x) = q^r L^r F^*(x)$。因此，只要证得 $F^*$ 在每个 $P^m(X)$（$0 \le m \le n$）上的特征值模长皆为 $q^{m/2}$，则它在 $L^r P^m(X) \subset H^{m+2r}(X)$ 上的特征值模长自动为 $q^r \cdot q^{m/2} = q^{(m+2r)/2} = q^{k/2}$！

### 5.2 第二步：Rosati（星号）对合与 Frobenius 恒等式

对每个 $0 \le k \le n$，利用 Hard Lefschetz 同构 $L^{n-k}\colon H^k(X) \xrightarrow{\sim} H^{2n-k}(X)$ 与 Poincaré 配对 $\langle a, b \rangle := \operatorname{tr}_X(a \smile b)$，在 $H^k(X)$ 上定义非退化双线性型：

$$\psi_k(x, y) := \langle x,\; L^{n-k} y \rangle \qquad (x, y \in H^k(X)).$$

（它满足 $\psi_k(y, x) = (-1)^k \psi_k(x, y)$。）对任何线性算子 $u \in \operatorname{End}(H^k(X))$，定义其关于 $\psi_k$ 的**伴随（Rosati 对合）** $u'$ 为满足 $\psi_k(u(x), y) = \psi_k(x, u'(y))$ 的唯一算子。

回忆：若 $u = f_*$ 来自代数对应 $f \in A^n(X \times X)$，则其转置对应 $f^t = \tau^*(f)$（交换 $X \times X$ 的两个因子）满足 $\langle f_* x, z \rangle = \langle x, (f^t)_* z \rangle$（因为 $f$ 有偶次数 $2n$，按投影公式验证没有符号差！）。于是对 $x, y \in H^k(X)$：

$$\psi_k(f_* x, y) = \langle f_* x, L^{n-k} y \rangle = \langle x, (f^t)_*(L^{n-k} y) \rangle = \psi_k\!\left(x,\; (L^{n-k})^{-1} \circ (f^t)_* \circ L^{n-k} y\right).$$

这就给出了 Rosati 对合在 $H^k(X)$ 上的显式公式：

$$\boxed{\;f'_*\vert_{H^k} = (L^{n-k})^{-1} \circ (f^t)_*\vert_{H^{2n-k}} \circ L^{n-k} \qquad (0 \le k \le n).\;}$$

**关键时刻 1（$B(X)$ 登场！）**：因为 $B(X)$ 保证了 $(L^{n-k})^{-1}$ 与 Künneth 投影算子 $\pi_k$ 全是**代数对应**，所以若 $f \in A^n(X \times X)$ 是代数对应，则其 Rosati 伴随 **$f'$ 仍然属于 $A^n(X \times X)$**！

现在把 Rosati 对合算到 **Frobenius 对应** $\Gamma_F^t$ 上（其作用为 $(\Gamma_F^t)_* = F^*$，转置作用为 $(\Gamma_F)_* = F_*$）！因为 $F\colon X \to X$ 是次数为 $q^n$ 的有限平坦态射，投影公式给出在所有上同调上均有

$$F_* \circ F^* = q^n \cdot \mathrm{id}.$$

对等式 $F^*(L^{n-k} x) = q^{n-k} L^{n-k} F^*(x)$ 两边左作用 $F_*$，得到 $q^n L^{n-k} x = q^{n-k} F_*(L^{n-k} F^*(x))$，即 $F_*(L^{n-k} y) = q^k L^{n-k} (F^*)^{-1}(y)$。代入 Rosati 公式，立即收获核心恒等式：

$$\boxed{\;(F^*)'\vert_{H^k} = q^k\, (F^*)^{-1}\vert_{H^k} \iff (F^*)' \circ F^* = q^k \cdot \mathrm{id}_{H^k(X)}!\;}$$

### 5.3 第三步：由 $\mathrm{Hdg}(X \times X)$ 推出 Weil 正定性定理

**关键时刻 2（$\mathrm{Hdg}(X \times X)$ 登场！）**：设 $p_m \in A^n(X \times X)$ 是把 $H^*(X)$ 投影到本原空间 $P^m(X)$（$0 \le m \le n$）的代数投影算子（由 $B(X)$ 存在）。取任意支集仅在 $P^m(X)$ 上的非零代数对应 $g \in p_m A^n(X \times X) p_m$。在 Künneth 分解下，它形如

$$g = \sum_\nu L^{n-m} a_\nu \otimes b_\nu \in L^{n-m} P^m(X) \otimes P^m(X) \subset H^{2n}(X \times X),$$

其作用满足 $g_*(x) = \sum_\nu \langle x, L^{n-m} a_\nu \rangle b_\nu$（$x \in P^m(X)$）。

为在 $2n$ 维乘积簇 $X \times X$（配备丰沛类 $\widetilde{L} := L \otimes 1 + 1 \otimes L$）上应用 $\mathrm{Hdg}(X \times X)$，我们需要把 $g$ 修正成一个在 $X \times X$ 中**本原**（即满足 $\widetilde{L}(\widetilde{g}) = 0$）的代数中维闭链！构造交错和：

$$\widetilde{g} := \sum_{j=0}^{n-m} (-1)^j \sum_\nu L^{n-m-j} a_\nu \otimes L^j b_\nu \in A^n(X \times X).$$

逐项检验它的三大奇迹性质：

**1. 代数性**：第 $j$ 项对应 $u_j := \sum_\nu L^{n-m-j} a_\nu \otimes L^j b_\nu$ 在 $L^j P^m(X)$ 上精确表现为 $L^j x \mapsto L^j g_*(x)$（在其余本原直和项上全为零），故 $u_j$ 可用 $L, \Lambda$ 与 $g$ 拼出，由 $B(X)$ 必属于 $A^n(X \times X)$！

**2. 本原性**：用 $L^{n-m+1} a_\nu = L^{n-m+1} b_\nu = 0$ 直接展开 $\widetilde{L}(\widetilde{g})$，相邻两项因为交错符号 $(-1)^j$ **精确两两抵消**：

$$\widetilde{L}(\widetilde{g}) = \sum_{j=0}^{n-m-1} \big((-1)^{j+1} + (-1)^j\big) \sum_\nu L^{n-m-j} a_\nu \otimes L^{j+1} b_\nu = 0!$$

因此 $\widetilde{g} \in P^n_{\mathrm{alg}}(X \times X)$ 是 $X \times X$ 上真正的本原代数闭链！

**3. 精确计算自交数 $\widetilde{g} \cdot \widetilde{g}$**：取转置 $\widetilde{g}^t = \tau^*(\widetilde{g})$。因为 $L^{n-m-j} a_\nu$ 与 $L^j b_\nu$ 的次数同奇偶且同余于 $m \pmod 2$，交换因子带出 Koszul 符号 $(-1)^m$；令 $j' = n - m - j$ 得

$$\widetilde{g}^t = (-1)^m (-1)^{n-m} \sum_{j'=0}^{n-m} (-1)^{j'} \sum_\nu L^{n-m-j'} b_\nu \otimes L^{j'} a_\nu = (-1)^n \sum_{j'=0}^{n-m} (-1)^{j'} h_{j'}.$$

核对 $h_0 = \sum_\nu L^{n-m} b_\nu \otimes a_\nu$ 与 Rosati 伴随 $g'$ 的关系：对任意 $x, y \in P^m(X)$，

$$\psi_m(g_* x, y) = \sum_\nu \langle x, L^{n-m} a_\nu\rangle \langle b_\nu, L^{n-m} y\rangle = (-1)^m \sum_\nu \langle x, L^{n-m} a_\nu\rangle \langle y, L^{n-m} b_\nu\rangle = (-1)^m \psi_m(x, (h_0)_* y),$$

故 $(h_0)_* = (-1)^m g'_*$！于是 $(\widetilde{g}^t)_*$ 在 $L^{j'} P^m(X)$ 上表现为 $(-1)^{n+m}(-1)^{j'} L^{j'} g'_* L^{-j'}$。

现在对 $\widetilde{g} \cdot \widetilde{g}$ 使用 **Lefschetz 迹公式**（注意 $L^j P^m(X)$ 的次数为 $m + 2j \equiv m \pmod 2$）：

$$\begin{aligned}
\widetilde{g} \cdot \widetilde{g}
&= \sum_{j=0}^{n-m} (-1)^{m+2j} \operatorname{Tr}\!\left((\widetilde{g}^t)_* \circ \widetilde{g}_* \;\middle\lvert\; L^j P^m(X)\right) \\
&= \sum_{j=0}^{n-m} (-1)^m \cdot (-1)^{n+m} (-1)^j \cdot (-1)^j \operatorname{Tr}\!\left(g'_* \circ g_* \;\middle\lvert\; P^m(X)\right) \\
&= (-1)^n (n - m + 1)\, \operatorname{Tr}\!\left(g'_* \circ g_* \;\middle\lvert\; P^m(X)\right)!
\end{aligned}$$

两边同乘 $(-1)^n$ 并套用 **$\mathrm{Hdg}(X \times X)$**（对 $2n$ 维簇 $X \times X$ 的中维 $i = n$，$(-1)^n(\widetilde{g} \cdot \widetilde{g}) \gt 0$），立刻诞生辉煌的 **Weil 正定性定理**：

$$\boxed{\;\operatorname{Tr}\!\left(g'_* \circ g_* \;\middle\lvert\; P^m(X)\right) = \frac{(-1)^n}{n - m + 1}\, (\widetilde{g} \cdot \widetilde{g}) \in \mathbb{Q}_{\gt 0} \qquad (\forall\, 0 \neq g \in p_m A^n(X \times X) p_m)!\;}$$

### 5.4 第四步：酉算子封神——一锤锁定 $\lvert\alpha\rvert = q^{m/2}$！

记 $F_m := (p_m \circ \Gamma_F^t \circ p_m)_* = F^*\vert_{P^m(X)}$。由第二步，它在 $P^m(X)$ 上满足 $F_m' \circ F_m = q^m \cdot \mathrm{id}$，且因 $F_m$ 可逆，由 Cayley–Hamilton 定理 $F_m^{-1}$ 是 $F_m$ 的多项式，故 $F_m' = q^m F_m^{-1}$ 落在有限维交换 $\mathbb{Q}$-代数

$$R := \mathbb{Q}[F_m] \subset p_m A^n(X \times X) p_m$$

之中！（由于 $A^n(X \times X)$ 是模去同调等价的，$R \hookrightarrow \operatorname{End}(P^m(X))$ 单射，因此 $F_m$ 在 $R$ 中的极小多项式 $\mu(T) \in \mathbb{Q}[T]$ 与它在 $P^m(X)$ 上的极小多项式**完全一致**，其根正是 $F_m$ 的全部特征值！）

在 $R$ 上定义双线性型：

$$Q(x, y) := \operatorname{Tr}\!\left(x' \circ y \;\middle\lvert\; P^m(X)\right) \in \mathbb{Q}.$$

- **对称性**：因为 $(x' y)' = y' x$ 且伴随保持迹，故 $Q(x, y) = Q(y, x)$。
- **正定性**：由第三步的 Weil 正定性定理，对一切非零 $x \in R$ 均有 $Q(x, x) \gt 0$！（顺便立得 $R$ 不含非零幂零元：若 $x^2 = 0$ 则 $(x'x)^2 = 0 \implies Q(x, x) = \operatorname{Tr}(x'x) = 0 \implies x = 0$，即 **$F_m$ 必半单**！）

现在把正定对称有理双线性型 $Q$ 扩张成有限维复空间 $R_{\mathbb{C}} := R \otimes_{\mathbb{Q}} \mathbb{C}$ 上的**正定 Hermitian 内积**：

$$(u, v) := Q(\bar{u}, v) = \operatorname{Tr}\!\left(\bar{u}' \circ v \;\middle\lvert\; P^m(X)\right)$$

（其中 $\bar{u}$ 是对复系数取共轭；因 $F_m \in R$ 是“实的”，$\overline{F_m} = F_m$）。考察归一化算子

$$U := q^{-m/2} F_m$$

在 $R_{\mathbb{C}}$ 上的左乘作用。对任意 $u, v \in R_{\mathbb{C}}$：

$$(U u, U v) = q^{-m} \operatorname{Tr}\!\left(\bar{u}' \circ (F_m' \circ F_m) \circ v\right) = q^{-m} \cdot q^m \operatorname{Tr}\!\left(\bar{u}' \circ v\right) = (u, v)!$$

**$U = q^{-m/2} F_m$ 是有限维 Hilbert 空间 $(R_{\mathbb{C}}, (-, -))$ 上的一个酉算子！**

因此，对于 $F_m$ 的任意复特征值 $\alpha \in \mathbb{C}$（必是 $U$ 在 $R_{\mathbb{C}}$ 上某个非零特征向量 $v_\alpha$ 的特征值 $q^{-m/2}\alpha$），由 $(U v_\alpha, U v_\alpha) = (v_\alpha, v_\alpha) \gt 0$ 立即得到

$$\lvert q^{-m/2} \alpha \rvert^2 = 1 \implies \boxed{\;\lvert\alpha\rvert = q^{m/2}!\;}$$

（用等价的实多项式语言表述：对任何实多项式 $P(T) \in \mathbb{R}[T]$，双线性型 $Q(P(U), P(U)) \ge 0$ 保证正交算子 $U$ 在 $R_{\mathbb{R}}$ 上的全部复特征值落在单位圆周上。）有限域上的黎曼猜想就此宣告证毕！

### 5.5 历史回响：与 Deligne 1974 证明的对比及向 Problem 1/3 的接口

- **Deligne（1974）的绝地绕道**：由于特征 $p$ 下的 $B(X)$ 与 $\mathrm{Hdg}(X \times X)$ 至今依然未能证明，Grothendieck 的梦想证明未能直接落地。Deligne 在 1974 年天才地**绕开了全部标准猜想**——他用 Lefschetz 铅笔把高维簇纤维化为低维簇，借助 Rankin–Selberg 式的偶数张量幂技巧与单值群的 Kazhdan–Margulis 极大性定理，硬生生证出了 $\lvert\alpha\rvert = q^{k/2}$（并在 1980 年的 Weil II 中顺带证出了 $\ell$-进 Hard Lefschetz 定理！）。
- **为何标准猜想今天依然不可或缺？** Deligne 虽然攻克了 Weil 猜想，却没有给出代数闭链本身的存在性！没有 $B(X)$ 和 $D(X)$，我们就无法证明任意光滑射影簇的纯动机范畴是阿贝尔半单的（尽管 Jannsen 在 1992 年巧妙证明了**数值等价**下的纯动机范畴无条件半单，但缺少 $D(X)$ 意味着我们不知道“纯数值动机”是否拥有忠实的上同调纤维函子——这正是[第 13 章 Tannaka 范畴与动机 Galois 群](./13-tannakian-categories-motivic-galois-group.md)要正面拆解的核心难题！）。
- **连接 *Post-Millennium Problem 1* 与 *Problem 3***：正如[第 5 章](./05-weil-conjectures.md)与[数论第 9 章](../../number-theory/docs/09-langlands-reciprocity-and-grh.md)所展示的，局部的 $\lvert\alpha\rvert = p^{k/2}$ 是把全局 $L(H^k(X), s)$ 的临界线锁定在 $\mathrm{Re}(s) = (k+1)/2$ 的地基；而在更深的层次上，Langlands 纲领预言每个纯动机 $M$ 都对应一个自守表示 $\pi$，其背后的桥梁正是第 13 章的动机 Galois 群，而脱离标准猜想瓶颈、直接从同伦视角构造混合动机三角范畴的现代路线，将在[第 14 章 Voevodsky $\mathbb{A}^1$-同伦与六函子](./14-voevodsky-a1-homotopy-six-functors.md)中全面展开。

---

## 6. 小结

- **复几何母本**：在紧 Kähler $n$-流形上，$(L, \Lambda, H)$（其中 $H = (k-n)\mathrm{id}$）满足 $[H, L] = 2L$、$[H, \Lambda] = -2\Lambda$、$[L, \Lambda] = H$，给出 Hard Lefschetz 同构 $L^{n-k}\colon H^k \xrightarrow{\sim} H^{2n-k}$、本原分解 $H^k = \bigoplus L^r P^{k-2r}$、Hodge–Riemann 交替正定性以及曲面的 Hodge 指标定理 $(1, \rho - 1)$。
- **Hodge 与 Tate 双星**：Hodge 猜想因 Atiyah–Hirzebruch 挠反例必须取 $\mathbb{Q}$-系数；Tate 猜想以 Galois 不变类对应代数闭链，在有限域上化作极点阶数公式 $-\operatorname{ord}_{s=p}\zeta_X(s) = \operatorname{rank}\mathcal{Z}^p_{\mathrm{num}}(X)$，并通过 Artin–Tate 公式与椭圆曲面的 Brauer 群直接等价于函数域上的 BSD 猜想。
- **五大标准猜想与蕴涵网**：$B(X) \implies C(X)$（Lagrange 插值 $H = [L,\Lambda]$）、$B(X) \implies A(X, L)$、$A(X, L) + \mathrm{Hdg}(X) \implies D(X)$；在特征 $0$ 下 $\mathrm{Hdg}(X)$ 已是定理，且 Hodge 猜想 $\implies B(X) \implies$ 全部标准猜想。
- **Grothendieck 的梦想证明**：由 $B(X)$ 定义代数化的 Rosati 对合 $f'$，满足 $(F^*)' \circ F^* = q^k$；由 $\mathrm{Hdg}(X \times X)$ 对交错本原对应 $\widetilde{g}$ 证出 Weil 正定性 $\operatorname{Tr}(g'_* \circ g_* \mid P^m) \gt 0$；于是 $q^{-m/2} F^*\vert_{P^m}$ 在有限维 Hilbert 空间 $(R_{\mathbb{C}}, (-,-))$ 上是**酉算子**，强制所有特征值满足 $\lvert\alpha\rvert = q^{m/2}$！

---

## 7. 自检问题

1. **在 $X = \mathbb{P}^1 \times \mathbb{P}^1$（$n = 2$）上，取乘积 Kähler 形式 $\omega = \omega_1 + \omega_2$（其中 $\omega_j = \mathrm{pr}_j^*\omega_{\mathrm{FS}}$ 且 $\int_{\mathbb{P}^1}\omega_{\mathrm{FS}} = 1$）。以 $\{1;\; \omega_1, \omega_2;\; \omega_1 \wedge \omega_2\}$ 为 $L^2$-标准正交基，显式写出 $L$、$\Lambda = L^*$、本原空间 $P^0, P^2$，逐个验证 $[L, \Lambda] = (k - n)\mathrm{id}$，并核验 Hodge 指标定理的 $(1, 1)$ 符号差。**

<details markdown="1">
<summary>点击显示答案</summary>

首先验证基底的标准正交性：体积元为 $\mathrm{Vol} = \frac{\omega^2}{2!} = \omega_1 \wedge \omega_2$（总体积 $1$），且 Hodge 星算子满足 $\star 1 = \omega_1 \wedge \omega_2$、$\star\omega_1 = \omega_2$、$\star\omega_2 = \omega_1$、$\star(\omega_1 \wedge \omega_2) = 1$。易验这四个调和形式两两正交且 $L^2$-范数均为 $1$。

**计算 $L(\alpha) = (\omega_1 + \omega_2) \wedge \alpha$**：
- $L(1) = \omega_1 + \omega_2$；
- $L(\omega_1) = \omega_2 \wedge \omega_1 = \omega_1 \wedge \omega_2$，$L(\omega_2) = \omega_1 \wedge \omega_2$；
- $L(\omega_1 \wedge \omega_2) = 0$。

**计算伴随 $\Lambda = L^*$**（在标准正交基下即取转置矩阵）：
- $\Lambda(1) = 0$；
- $\Lambda(\omega_1) = \langle \omega_1, L(1)\rangle\cdot 1 = 1$，$\Lambda(\omega_2) = \langle \omega_2, L(1)\rangle\cdot 1 = 1$；
- $\Lambda(\omega_1 \wedge \omega_2) = \langle \omega_1 \wedge \omega_2, L\omega_1\rangle \omega_1 + \langle \omega_1 \wedge \omega_2, L\omega_2\rangle \omega_2 = \omega_1 + \omega_2$。

**确定本原空间** $P^m = \ker(\Lambda) \cap H^m$：
- $P^0(X) = \mathbb{C}\cdot 1$（$1$ 维）；
- $P^1(X) = 0$；
- 对 $a\omega_1 + b\omega_2 \in H^2$，$\Lambda(a\omega_1 + b\omega_2) = a + b = 0 \iff b = -a$，故 **$P^2(X) = \mathbb{C}(\omega_1 - \omega_2)$**（$1$ 维），并有 Lefschetz 分解 $H^2(X) = L P^0(X) \oplus P^2(X) = \mathbb{C}(\omega_1 + \omega_2) \oplus \mathbb{C}(\omega_1 - \omega_2)$！

**逐个验证 $[L, \Lambda] = L\Lambda - \Lambda L = (k - 2)\mathrm{id}$**：
- $k = 0$（基 $1$）：$(L\Lambda - \Lambda L)(1) = 0 - \Lambda(\omega_1 + \omega_2) = -2 = (0 - 2)\cdot 1$；
- $k = 2$（基 $\omega_1 + \omega_2$）：$(L\Lambda - \Lambda L)(\omega_1 + \omega_2) = L(2) - \Lambda(2\omega_1\wedge\omega_2) = 2(\omega_1+\omega_2) - 2(\omega_1+\omega_2) = 0 = (2-2)(\omega_1+\omega_2)$；
- $k = 2$（基 $\omega_1 - \omega_2$）：$(L\Lambda - \Lambda L)(\omega_1 - \omega_2) = L(0) - \Lambda(0) = 0 = (2-2)(\omega_1-\omega_2)$；
- $k = 4$（基 $\omega_1 \wedge \omega_2$）：$(L\Lambda - \Lambda L)(\omega_1 \wedge \omega_2) = L(\omega_1 + \omega_2) - 0 = 2(\omega_1 \wedge \omega_2) = (4 - 2)(\omega_1 \wedge \omega_2)$！

**核验 Hodge 指标定理**：在正交基 $\{\omega_1 + \omega_2,\; \omega_1 - \omega_2\}$ 下，相交型矩阵为对角矩阵 $\operatorname{diag}(+2, -2)$：$\int_X (\omega_1 + \omega_2)^2 = +2 \gt 0$（对应 $L P^0$），$\int_X (\omega_1 - \omega_2)^2 = -2 \lt 0$（对应 $P^2$），符号差精确为 $(1, 1)$！

</details>

2. **不使用第 4.3 节之外的额外工具，请独立完整写出 $B(X) + \mathrm{Hdg}(X) \implies D(X)$ 的证明（特别要清晰交代：为何能从任意 $i$ 归约到 $2i \le n$，以及为何构造的测试闭链 $\beta$ 能精确消去所有交叉项 $r \neq s$）。**

<details markdown="1">
<summary>点击显示答案</summary>

设 $X$ 维数为 $n$，$B(X)$ 与 $\mathrm{Hdg}(X)$ 均成立。先由 $B(X)$ 得 $A(X, L)$：对 $2j \le n$，逆映射 $(L^{n-2j})^{-1}$ 由代数对应诱导，故把代数闭链映到代数闭链，从而 $L^{n-2j}\colon A^j(X) \xrightarrow{\sim} A^{n-j}(X)$ 是同构。

要证 $D(X)$，即证对任意 $0 \le i \le n$，若 $\alpha \in A^i(X)$ 满足对一切 $\beta \in A^{n-i}(X)$ 均有 $\langle \alpha, \beta \rangle = 0$，则 $\alpha = 0$。

**第一步（归约到 $2i \le n$）**：若 $2i \gt n$，记 $j := n - i$，则 $2j \lt n$。由 $A(X, L)$ 存在唯一 $\gamma \in A^j(X)$ 使 $\alpha = L^{n-2j}\gamma$。任取 $\delta \in A^{n-j}(X) = A^i(X)$，同样由 $A(X, L)$ 写出 $\delta = L^{n-2j}\beta$（$\beta \in A^j(X) = A^{n-i}(X)$）。由杯积交换性（$L$ 偶次），

$$\langle \gamma, \delta \rangle = \langle \gamma, L^{n-2j}\beta \rangle = \langle L^{n-2j}\gamma, \beta \rangle = \langle \alpha, \beta \rangle = 0.$$

故 $\gamma \in A^j(X)$ 也数值为零；只要在 $2j \le n$ 情形证得 $\gamma = 0$，即立得 $\alpha = 0$。

**第二步（代数本原分解）**：现在假设 $2i \le n$。对 $i$ 归纳证明 $A^i(X) = \bigoplus_{r=0}^i L^r P^{i-r}_{\mathrm{alg}}(X)$：$i = 0$ 平凡；对 $i \ge 1$，任取 $\alpha \in A^i(X)$，则 $L^{n-2i+1}\alpha \in A^{n-i+1}(X)$，由 $A(X, L)$ 应用于 $i - 1$，存在唯一 $\eta \in A^{i-1}(X)$ 使 $L^{n-2(i-1)}\eta = L^{n-2i+1}\alpha$，即 $\alpha - L\eta \in \ker(L^{n-2i+1}) \cap A^i(X) = P^i_{\mathrm{alg}}(X)$，归纳完成。

**第三步（消去交叉项并应用正定性）**：写出 $\alpha = \sum_{r=0}^i L^r x_r$（$x_r \in P^{i-r}_{\mathrm{alg}}(X)$），定义测试闭链 $\beta := \sum_{s=0}^i (-1)^{i-s} L^{n-2i+s} x_s \in A^{n-i}(X)$。展开配对：

$$\langle \alpha, \beta \rangle = \sum_{r=0}^i \sum_{s=0}^i (-1)^{i-s}\, \langle x_r,\; L^{n-2i+r+s} x_s \rangle.$$

检查 $r \neq s$ 的交叉项：
- 若 $r \gt s$，则 $r \ge s + 1$，故 $n - 2i + r + s \ge n - 2i + 2s + 1 = n - 2(i - s) + 1$。因为 $x_s \in P^{i-s}_{\mathrm{alg}}(X) = \ker(L^{n-2(i-s)+1})$，立刻有 $L^{n-2i+r+s} x_s = 0$！
- 若 $r \lt s$，把 $L^{n-2i+r+s}$ 移到左端作用在 $x_r$ 上，由 $s \ge r + 1$ 得 $n - 2i + r + s \ge n - 2(i - r) + 1$，同样因 $x_r \in P^{i-r}_{\mathrm{alg}}(X)$ 而有 $L^{n-2i+r+s} x_r = 0$！

因此所有交叉项精确归零，仅余对角和：

$$0 = \langle \alpha, \beta \rangle = \sum_{r=0}^i (-1)^{i-r}\, \langle x_r,\; L^{n-2(i-r)} x_r \rangle.$$

由 $\mathrm{Hdg}(X)$，每一项均非负且仅在 $x_r = 0$ 时为零，故 $x_0 = \cdots = x_i = 0$，即 $\alpha = 0$！

</details>

3. **在有限域 $\mathbb{F}_q$ 上的椭圆曲线 $E$（$n = 1$）上，取 $E \times E$ 中的代数对应 $f = a\,\Delta_E + b\,\Gamma_F$（$a, b \in \mathbb{Z}$）。记 $a_q := \operatorname{Tr}(F^* \mid H^1(E))$，请用第 5 节的 Rosati 正定性 $\operatorname{Tr}((f^t)_* \circ f_* \mid H^1(E)) \ge 0$（等价于曲面 $E \times E$ 上本原分量满足 $-(f_1 \cdot f_1) \ge 0$）亲手推导出二次型不等式 $a^2 + a b\, a_q + b^2 q \ge 0$，并由此立刻证出 Hasse 界 $\lvert a_q \rvert \le 2\sqrt{q}$！**

<details markdown="1">
<summary>点击显示答案</summary>

对于 $n = 1$ 的椭圆曲线 $E$，其 $H^1(E) = P^1(E)$ 本身就是 $2$ 维本原上同调，且 $L^{1-1} = \mathrm{id}$，故在 $H^1(E)$ 上 Rosati 伴随恰好就是转置对应：$f'_* = (f^t)_*$！

对于 $f = a\,\Delta_E + b\,\Gamma_F$，其转置为 $f^t = a\,\Delta_E + b\,\Gamma_F^t$。回忆 $(\Delta_E)_* = \mathrm{id}$、$(\Gamma_F)_* = F_*$、$(\Gamma_F^t)_* = F^*$，并且：
- $\operatorname{Tr}(\mathrm{id} \mid H^1(E)) = b_1(E) = 2$；
- $\operatorname{Tr}(F^* \mid H^1(E)) = a_q$；因为 $F_*$ 是 $F^*$ 关于非退化 Weil 配对 $\langle -, - \rangle$ 的伴随，伴随不改变迹，故 $\operatorname{Tr}(F_* \mid H^1(E)) = \operatorname{Tr}(F^* \mid H^1(E)) = a_q$；
- $F^* \circ F_* = q \cdot \mathrm{id}$ 在 $H^1(E)$ 上成立（因 $\deg F = q$ 且 $F^*$ 可逆），故 $\operatorname{Tr}(F^* \circ F_* \mid H^1(E)) = 2q$。

另一方面，在曲面 $E \times E$ 中把 $f$ 写为 $f = d_1[\mathrm{pt}\times E] + f_1 + d_2[E\times\mathrm{pt}]$，其中 $f_1 \in H^1(E)\otimes H^1(E)$ 自动与丰沛除子 $[\mathrm{pt}\times E] + [E\times\mathrm{pt}]$ 正交（即本原！）。由曲面 Hodge 指标定理（$\mathrm{Hdg}(E \times E)$）与 Lefschetz 迹公式：

$$0 \le -(f_1 \cdot f_1) = \operatorname{Tr}\!\left((f^t)_* \circ f_* \;\middle\lvert\; H^1(E)\right).$$

直接展开右端：

$$\begin{aligned}
0 &\le \operatorname{Tr}\!\left((a\,\mathrm{id} + b\,F^*)(a\,\mathrm{id} + b\,F_*) \;\middle\lvert\; H^1(E)\right) \\
&= a^2 \operatorname{Tr}(\mathrm{id}) + ab\big(\operatorname{Tr}(F^*) + \operatorname{Tr}(F_*)\big) + b^2 \operatorname{Tr}(F^* \circ F_*) \\
&= 2a^2 + 2ab\,a_q + 2b^2 q = 2\left(a^2 + ab\,a_q + b^2 q\right).
\end{aligned}$$

两边除以 $2$，得对一切整数 $a, b \in \mathbb{Z}$（从而经齐次性与稠密性对一切实数 $a, b \in \mathbb{R}$）恒有：

$$a^2 + a b\, a_q + b^2 q \ge 0.$$

令 $b = 1$，这是一个关于实变量 $a$ 恒非负的二次多项式，其判别式必 $\le 0$：

$$a_q^2 - 4q \le 0 \implies \lvert a_q \rvert \le 2\sqrt{q}!$$

这就是著名的 **Hasse 定理**——它正是第 5 节一般维数 Weil 正定性论证在 $n = 1$ 的原型！

</details>

4. **利用有限域上射影空间的 Zeta 函数 $\zeta_{\mathbb{P}^n}(s) = \prod_{j=0}^n (1 - q^{j-s})^{-1}$，对所有 $0 \le p \le n$ 显式验证强 Tate 猜想（极点版本）：$-\operatorname{ord}_{s=p}\zeta_{\mathbb{P}^n}(s) = \operatorname{rank}\mathcal{Z}^p_{\mathrm{num}}(\mathbb{P}^n)$。**

<details markdown="1">
<summary>点击显示答案</summary>

**先核对 Zeta 函数公式**：射影空间在 $\mathbb{F}_{q^r}$ 上的点数为 $\lvert\mathbb{P}^n(\mathbb{F}_{q^r})\rvert = \frac{q^{(n+1)r} - 1}{q^r - 1} = \sum_{j=0}^n q^{jr}$。代入局部 Zeta 函数定义：

$$Z(\mathbb{P}^n, T) = \exp\!\left(\sum_{r \ge 1} \frac{1}{r}\sum_{j=0}^n (q^j T)^r\right) = \prod_{j=0}^n \exp\!\left(-\ln(1 - q^j T)\right) = \prod_{j=0}^n \frac{1}{1 - q^j T}.$$

令 $T = q^{-s}$ 即得 $\zeta_{\mathbb{P}^n}(s) = \prod_{j=0}^n (1 - q^{j-s})^{-1}$。

**计算左边 $-\operatorname{ord}_{s=p}\zeta_{\mathbb{P}^n}(s)$**：固定 $0 \le p \le n$。
- 对所有 $j \neq p$，在 $s = p$ 处有 $1 - q^{j-p} \neq 0$，贡献 $0$ 阶零点/极点；
- 对 $j = p$，展开 $1 - q^{p-s} = 1 - e^{-(s-p)\ln q} = (\ln q)(s - p) + O((s-p)^2)$，它在 $s = p$ 处有**一阶零点**！

因为该因子位于分母，所以 $\zeta_{\mathbb{P}^n}(s)$ 在 $s = p$ 处恰有**一阶极点**，即

$$-\operatorname{ord}_{s=p}\zeta_{\mathbb{P}^n}(s) = 1.$$

**计算右边 $\operatorname{rank}\mathcal{Z}^p_{\mathrm{num}}(\mathbb{P}^n)$**：回忆 $\mathbb{P}^n$ 的 Chow 环为 $\mathrm{CH}^*(\mathbb{P}^n) \cong \mathbb{Z}[H]/(H^{n+1})$，其中 $H$ 是超平面类。因此每个余维 $p$ 群 $\mathrm{CH}^p(\mathbb{P}^n) = \mathbb{Z}\cdot [H^p]$ 是秩为 $1$ 的自由阿贝尔群（由线性子空间 $\mathbb{P}^{n-p} \subset \mathbb{P}^n$ 生成）。

检查 $[H^p]$ 在数值等价下是否非零：与互补维数闭链 $[H^{n-p}] \in \mathrm{CH}^{n-p}(\mathbb{P}^n)$ 相交，得

$$[H^p] \cdot [H^{n-p}] = [H^n] = [\mathrm{pt}] = 1 \neq 0!$$

故 $[H^p]$ 数值非平凡，$\mathcal{Z}^p_{\mathrm{num}}(\mathbb{P}^n) \cong \mathbb{Z}$，秩精确为 **$1$**！左右两端对一切 $0 \le p \le n$ 完全吻合！

</details>

5. **证明在特征 $0$ 下，乘积簇 $X \times X$ 上的 Hodge 猜想蕴涵 Grothendieck 的 Lefschetz 标准猜想 $B(X)$（关键步骤：严格说明降次算子 $\Lambda$ 在 Künneth 与 Poincaré 对偶下对应的类 $[\Lambda] \in H^{2n-2}(X \times X, \mathbb{Q})$ 既是有理类，又是 Hodge $(n-1, n-1)$-类）。**

<details markdown="1">
<summary>点击显示答案</summary>

设 $X$ 是复维数为 $n$ 的光滑复射影簇，配备有理丰沛超平面类 $[\omega] = c_1(\mathcal{O}_X(1)) \in H^2(X, \mathbb{Q}) \cap H^{1,1}(X)$。

**第一步：把 $\Lambda$ 翻译成 $H^{2n-2}(X \times X)$ 中的上同调类。**  
算子 $\Lambda$ 是次数 $-2$ 的线性映射 $\Lambda = \bigoplus_{k=2}^{2n} \Lambda_k$，其中 $\Lambda_k\colon H^k(X, \mathbb{C}) \to H^{k-2}(X, \mathbb{C})$。由 Poincaré 对偶 $H^k(X)^\vee \cong H^{2n-k}(X)$ 与 Künneth 公式，有典范同构：

$$\bigoplus_{k=2}^{2n} \operatorname{Hom}_{\mathbb{C}}\!\left(H^k(X, \mathbb{C}),\; H^{k-2}(X, \mathbb{C})\right) \cong \bigoplus_{k=2}^{2n} H^{2n-k}(X, \mathbb{C}) \otimes H^{k-2}(X, \mathbb{C}) \subset H^{2n-2}(X \times X, \mathbb{C}).$$

记 $\Lambda$ 在此同构下对应的类为 $[\Lambda] \in H^{2n-2}(X \times X, \mathbb{C})$（它恰好满足 $[\Lambda]_*(\alpha) = (\mathrm{pr}_2)_*(\mathrm{pr}_1^*\alpha \smile [\Lambda]) = \Lambda(\alpha)$）。

**第二步：验证有理性 $[\Lambda] \in H^{2n-2}(X \times X, \mathbb{Q})$。**  
由于 $[\omega] \in H^2(X, \mathbb{Q})$，升次算子 $L\colon H^k(X, \mathbb{Q}) \to H^{k+2}(X, \mathbb{Q})$ 在有理上同调上有定义。从而 Hard Lefschetz 同构 $L^{n-k}\colon H^k(X, \mathbb{Q}) \xrightarrow{\sim} H^{2n-k}(X, \mathbb{Q})$、本原分解 $H^k(X, \mathbb{Q}) = \bigoplus_r L^r P^{k-2r}(X, \mathbb{Q})$ 以及由 $\mathfrak{sl}_2$-关系唯一确定的降次算子 $\Lambda$（在 $L^r x$ 上满足 $\Lambda(L^r x) = r(n - m - r + 1) L^{r-1} x$，其中 $x \in P^m$，系数全为整数！）全部定义在 $\mathbb{Q}$ 上！因为 Künneth 公式与 Poincaré 对偶也在 $\mathbb{Q}$-系数下成立，立得

$$[\Lambda] \in H^{2n-2}(X \times X, \mathbb{Q}).$$

**第三步：验证 Hodge 型 $[\Lambda] \in H^{n-1,\, n-1}(X \times X)$。**  
因为 $\omega$ 是 $(1,1)$-形式，$L$ 具有双次数 $(1,1)$，从而其伴随 $\Lambda$ 具有双次数 $(-1,-1)$，即对所有 $(p, q)$ 均有

$$\Lambda\!\left(H^{p,q}(X)\right) \subset H^{p-1,\, q-1}(X).$$

在 Poincaré 对偶配对 $\int_X \alpha \wedge \beta$ 下，一个 $(p,q)$-形式只与 $(n-p, n-q)$-形式配对非零，故 $H^{p,q}(X)^\vee \cong H^{n-p,\, n-q}(X)$。因此，任何双次数 $(-1,-1)$ 的线性映射 $\Lambda$ 在 Künneth 分解中落入：

$$\bigoplus_{p,q} H^{p,q}(X)^\vee \otimes H^{p-1,\, q-1}(X) \cong \bigoplus_{p,q} H^{n-p,\, n-q}(X) \otimes H^{p-1,\, q-1}(X) \subset H^{(n-p)+(p-1),\; (n-q)+(q-1)}(X \times X) = H^{n-1,\, n-1}(X \times X)!$$

**第四步：合并结论。**  
由第二、三步，$[\Lambda] \in H^{2n-2}(X \times X, \mathbb{Q}) \cap H^{n-1,\, n-1}(X \times X)$ 是 $X \times X$ 上的有理 Hodge 类。若 $X \times X$ 上的 Hodge 猜想成立，则 $[\Lambda]$ 必为余维 $n - 1$ 代数闭链的有理线性组合，即 $[\Lambda] \in A^{n-1}(X \times X)$——这正是 Grothendieck 的 Lefschetz 标准猜想 **$B(X)$**！

</details>

---

## 8. 参考

- S. L. Kleiman, *The Standard Conjectures*, in *Motives* (Proc. Sympos. Pure Math. **55**, Part 1), AMS (1994), pp. 3–20（标准猜想、蕴涵网络与 Weil 猜想推导的最经典权威综述）。
- J. S. Milne, *Motives — Grothendieck's Dream*（在线讲义，清晰串联标准猜想、纯动机范畴与 Tannaka 理论）。
- C. Voisin, *Hodge Theory and Complex Algebraic Geometry I & II*, Cambridge University Press (2002/2003)（I 卷第 6 章 Hard Lefschetz 与 Hodge–Riemann；II 卷第 11 章 Hodge 猜想与 Atiyah–Hirzebruch 障碍）。
- B. Totaro, *Recent Progress on the Tate Conjecture*, Bull. AMS **54** (2017), 575–590（Tate 猜想、Artin–Tate 公式与 K3/阿贝尔簇进展的极佳总览）。
- P. Griffiths & J. Harris, *Principles of Algebraic Geometry*, Wiley (1978), Ch. 0–1（$\mathfrak{sl}_2$-表示、本原分解与 Hodge 指标定理）。
- J. Baez, *Post-Millennium Problems* 系列（*Problem 3*: Hodge 猜想、Tate 猜想与 Grothendieck 纯动机纲领）。
