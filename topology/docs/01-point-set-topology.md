# 点集拓扑基础与局部紧致空间

> 路线图位置：拓扑学 · 第 1 章
> 前置知识：微积分（$\varepsilon$-$\delta$ 连续、开区间/闭区间、有界闭集）、[抽象代数第 1 章](../../abstract-algebra/docs/01-groups-quotients-actions.md)（群的基本概念）。
> 学习目标：完成从度量空间到一般拓扑空间的抽象跳跃，看清 Hausdorff 分离性（以及它为什么在 Zariski 拓扑中失效）、连通性与完全不连通性、紧致性与 Tychonoff 定理，并理解局部紧致拓扑群与 Haar 测度如何为 $\mathbb{R}$、$\mathbb{Q}_p$、阿代尔环 $\mathbb{A}_{\mathbb{Q}}$ 与 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上的分析铺路。

---

## 1. 一句话总结

**点集拓扑把"距离"抽掉，只留下"谁在谁的邻域里"这一套开集规则；一旦空间满足局部紧致 Hausdorff 条件，任何群（无论是 $\mathbb{R}$、$\mathbb{Q}_p$ 还是阿代尔群 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$）上都自动存在唯一的平移不变 Haar 测度，整个调和分析与自守表示的舞台就此搭成。**

---

## 2. 从度量空间到一般拓扑空间

在微积分里，"连续"依赖距离 $d(x, y)$：对每个 $\varepsilon \gt 0$ 存在 $\delta \gt 0$。但很快我们会遇到**没有天然距离**、或者**不想依赖具体距离**的空间：比如多项式零点集上的 Zariski 拓扑、无限多个集合的乘积、把正方形对边粘合成环面。点集拓扑的办法是把"开集"本身提炼成公理。

### 开集公理、闭集与基

集合 $X$ 上的一个**拓扑**是一个子集族 $\mathcal{T} \subseteq \mathcal{P}(X)$（成员称为**开集**），满足三条公理：

1. $\varnothing \in \mathcal{T}$ 且 $X \in \mathcal{T}$；
2. **任意并**封闭：若 $\{U_\alpha\}_{\alpha \in I} \subseteq \mathcal{T}$，则 $\bigcup_{\alpha \in I} U_\alpha \in \mathcal{T}$；
3. **有限交**封闭：若 $U_1, \dots, U_n \in \mathcal{T}$，则 $\bigcap_{i=1}^n U_i \in \mathcal{T}$。

（补集称为**闭集**，满足任意交封闭、有限并封闭。）

- **基（basis）**：一族开集 $\mathcal{B} \subseteq \mathcal{T}$，使得每个开集都能写成 $\mathcal{B}$ 中成员的并。例如 $\mathbb{R}^n$ 中所有开球构成标准拓扑的基。
- **典型例子**：
  - **度量拓扑**：任意度量空间 $(X, d)$ 上由开球 $B(x, r) = \{y \colon d(x, y) \lt r\}$ 生成；
  - **离散拓扑**：所有子集都开（每个单点集都是开集，比如有限群 $\mathbb{Z}/p^n\mathbb{Z}$）；
  - **平凡拓扑**：只有 $\varnothing$ 和 $X$ 开；
  - **余有限拓扑**：$\varnothing$ 以及所有补集为**有限集**的子集都开。

### 连续映射与同胚

映射 $f\colon X \to Y$ 称为**连续**，如果对 $Y$ 的每个开集 $U$，原像 $f^{-1}(U)$ 都是 $X$ 的开集。（在度量空间里，这与 $\varepsilon$-$\delta$ 定义完全等价！）双射 $f\colon X \to Y$ 如果 $f$ 与 $f^{-1}$ 都连续，称为**同胚（homeomorphism）**——这就是拓扑学里的"长得完全一样"（如咖啡杯面与游泳圈面，而球面与环面不同胚）。

### 三大基本构造

1. **子空间拓扑**：$A \subseteq X$ 的开集形如 $A \cap U$（$U$ 是 $X$ 中开集）。
2. **积拓扑（关键细节！）**：对任意一族空间 $\{X_\alpha\}_{\alpha \in I}$，乘积 $\prod_{\alpha \in I} X_\alpha$ 的**积拓扑**的基是形如

$$\prod_{\alpha \in I} U_\alpha \qquad \text{其中 } U_\alpha \subseteq X_\alpha \text{ 开，且**只有有限个** } \alpha \text{ 满足 } U_\alpha \neq X_\alpha.$$

当 $I$ 无限时，不要用"允许所有 $U_\alpha$ 都缩小的箱拓扑"！积拓扑是让所有投影 $\pi_\alpha\colon \prod X_\beta \to X_\alpha$ 都连续的**最粗**拓扑，也只有它才让 Tychonoff 紧致性定理成立。
3. **商拓扑**：给定满射 $q\colon X \to Y$（如把 $X$ 中的某些点粘合起来），规定 $U \subseteq Y$ 开 $\iff$ $q^{-1}(U)$ 在 $X$ 中开。例子：$[0,1]/(0 \sim 1) \cong S^1$、$\mathbb{R}/\mathbb{Z} \cong S^1$、复平面模掉格点 $\mathbb{C}/\Lambda \cong T^2$（环面，见[第 2 章](./02-surfaces-genus-fundamental-group.md)）。

---

## 3. 分离公理与 Hausdorff 空间（对比 Zariski 拓扑）

只靠三条开集公理，空间可能"糊成一团"（比如平凡拓扑里序列可以同时收敛到每一个点！）。最常用的清醒剂是 **Hausdorff 公理（$T_2$）**：

> 对任意两个不同点 $x \neq y \in X$，存在**不相交**的开集 $U, V$ 使得 $x \in U$ 且 $y \in V$。

所有度量空间（如 $\mathbb{R}^n, \mathbb{Q}_p$）都是 Hausdorff 空间：取半径 $r = \frac{1}{2} d(x, y)$ 的两个开球即可分离！在 Hausdorff 空间中，数列极限唯一、每个单点集 $\{x\}$ 都是闭集。

### 反例：余有限拓扑与 Zariski 拓扑

取无限集合 $X$（例如 $\mathbb{R}$ 或 $\mathbb{C}$）并赋予**余有限拓扑**。任取两个非空开集 $U, V$：它们的补集 $X \setminus U$ 和 $X \setminus V$ 都是有限集，故

$$X \setminus (U \cap V) = (X \setminus U) \cup (X \setminus V)$$

仍是有限集。由于 $X$ 无限，$U \cap V$ 一定非空（甚至无限）！因此**没有任何两个非空开集不相交**，余有限拓扑**极度非 Hausdorff**。

这绝不是病态玩具：在[代数几何第 1 章](../../algebraic-geometry/docs/01-affine-and-projective-varieties.md)中，把闭集规定为多项式的公共零点集，就得到 **Zariski 拓扑**。在仿射直线 $\mathbb{A}^1_{\mathbb{C}} = \mathbb{C}$ 上，非零单变量多项式只有有限个根，因此 **$\mathbb{A}^1_{\mathbb{C}}$ 上的 Zariski 拓扑恰好就是余有限拓扑**！更进一步，在[代数几何第 3 章](../../algebraic-geometry/docs/03-schemes-and-functor-of-points.md)的概形 $\operatorname{Spec}\mathbb{Z}$ 里，闭集是有限个素数理想 $(p)$ 或全集，而**零理想 $(0)$（泛点）的闭包竟然是整个空间**——它连 $T_1$（单点闭）都算不上！

| 性质 | 度量 / 欧氏拓扑（$\mathbb{R}^n, \mathbb{Q}_p$） | 余有限 / Zariski 拓扑（$\mathbb{A}^1_{\mathbb{C}}, \operatorname{Spec}\mathbb{Z}$） |
| :---: | :---: | :---: |
| 开集大小 | 可以缩成任意小的球 | 非空开集极度"肥大"，彼此必相交 |
| Hausdorff 性 | 是 | 否（维数 $\ge 1$ 或无限时） |
| 单点集闭吗 | 是 | $\mathbb{A}^1_{\mathbb{C}}$ 是；$\operatorname{Spec}\mathbb{Z}$ 的泛点 $(0)$ 否 |
| 序列极限唯一 | 是 | 否（例如 $\{1,2,3,\dots\}$ 在余有限拓扑中收敛到**每个**点） |
| 核心用途 | 微分几何、分析、Haar 测度 | 代数几何、多项式零点、概形论 |

---

## 4. 连通性与道路连通性

- **连通（connected）**：$X$ 不能写成两个非空不相交开集之并 $X = U \sqcup V$（等价于：既开又闭的子集只有 $\varnothing$ 和 $X$）。例如 $\mathbb{R}$ 中连通子集恰好就是区间。
- **连续像保持连通**：若 $f\colon X \to Y$ 连续且 $X$ 连通，则 $f(X)$ 连通（一维特例就是微积分里的**介值定理**！）。
- **道路连通（path-connected）**：任意两点 $x, y \in X$ 都能用连续道路 $\gamma\colon [0, 1] \to X$（$\gamma(0)=x, \gamma(1)=y$）连接。**道路连通必连通**（反证：若 $X = U \sqcup V$，取 $x \in U, y \in V$，则 $\gamma([0,1])$ 被切成两片，矛盾于 $[0,1]$ 连通）。注：逆命题不成立，著名反例是拓扑学家的正弦曲线 $\{(x, \sin(1/x))\colon x \gt 0\} \cup (\{0\} \times [-1,1])$。

### 另一个极端：完全不连通空间

若空间 $X$ 中唯一的非空连通子集就是单点集 $\{x\}$，称 $X$ 为**完全不连通（totally disconnected）**。

数论和抽象代数里满地都是完全不连通空间：

- **有理数 $\mathbb{Q}$**：任意两个不同有理数间都夹着一个无理数，可以把 $\mathbb{Q}$ 切开；
- **$p$-进整数 $\mathbb{Z}_p$ 与 $p$-进数 $\mathbb{Q}_p$**：因为满足超度量三角不等式 $\lvert x + y \rvert_p \le \max(\lvert x \rvert_p, \lvert y \rvert_p)$，**每个开球同时也是闭球**（clopen）！任意两点都能被一个既开又闭的球分开，所以 $\mathbb{Z}_p$ 和 $\mathbb{Q}_p$ **高度碎裂、完全不连通**（与连通的 $\mathbb{R}$ 截然相反！）；
- **投射有限群**（如[抽象代数第 5 章](../../abstract-algebra/docs/05-galois-theory.md)的绝对伽罗瓦群 $G_{\mathbb{Q}}$ 与 $\widehat{\mathbb{Z}}$）：同样由有限商群的开闭陪集构成，完全不连通。

---

## 5. 紧致性与 Tychonoff 定理

"紧致"是拓扑学里对"有限"最成功的模拟。一个拓扑空间 $X$ 称为**紧致（compact）**，如果它的**任意开覆盖都存在有限子覆盖**：

$$X = \bigcup_{\alpha \in I} U_\alpha \;\; (U_\alpha \text{ 开}) \quad \Longrightarrow \quad \exists\, \alpha_1, \dots, \alpha_n \in I,\;\; X = U_{\alpha_1} \cup \cdots \cup U_{\alpha_n}.$$

### 三条高频黄金性质（完整短证明）

1. **紧致空间的闭子集必紧致**：设 $F \subseteq X$ 闭，取 $F$ 的任意开覆盖 $\{U_\alpha\}$（在 $X$ 中开）。添上开集 $X \setminus F$ 得到 $X$ 的开覆盖，抽有限子覆盖再扔掉 $X \setminus F$，即得 $F$ 的有限子覆盖。$\square$
2. **紧致空间的连续像必紧致**：设 $f\colon X \to Y$ 连续、$X$ 紧致，取 $f(X)$ 的开覆盖 $\{U_\alpha\}$，则 $\{f^{-1}(U_\alpha)\}$ 是 $X$ 的开覆盖；抽有限子覆盖后映回去即得 $f(X)$ 的有限子覆盖。（取 $Y = \mathbb{R}$ 立得微积分里的**最值定理**！）$\square$
3. **Hausdorff 空间中的紧致子集必闭**：设 $K \subseteq X$ 紧致、$X$ Hausdorff，要证 $X \setminus K$ 开。任取 $x \in X \setminus K$，对每个 $y \in K$，用 Hausdorff 性取不相交开集 $U_y \ni x$ 与 $V_y \ni y$。$\{V_y\}_{y \in K}$ 覆盖紧致集 $K$，抽有限子覆盖 $V_{y_1}, \dots, V_{y_n}$。则 $U = \bigcap_{i=1}^n U_{y_i}$ 是包含 $x$ 的开集，且与 $K \subseteq \bigcup_{i=1}^n V_{y_i}$ **完全不相交**！故 $X \setminus K$ 开，$K$ 闭。$\square$

在 $\mathbb{R}^n$ 中，**Heine–Borel 定理**告诉我们：子集紧致 $\iff$ 有界且闭。但在无穷维空间（如 Hilbert 空间 $\ell^2$）中，单位闭球虽有界且闭，却**不紧致**（标准正交基 $\{e_n\}$ 两两距离为 $\sqrt{2}$，找不到收敛子列）。

### Tychonoff 定理与 $\mathbb{Z}_p$ 的紧致性

**定理（Tychonoff）**：**任意一族**紧致拓扑空间 $\{X_\alpha\}_{\alpha \in I}$ 的乘积 $\prod_{\alpha \in I} X_\alpha$（赋予**积拓扑**）仍然是紧致空间！

这条定理看似抽象（等价于选择公理），却在数论里一击封神：

**黄金算例：为什么 $p$-进整数环 $\mathbb{Z}_p$ 是紧致的？**
记得每个 $p$-进整数都可以写成无穷模系相容序列：

$$\mathbb{Z}_p \cong \varprojlim_n \mathbb{Z}/p^n\mathbb{Z} = \left\{\,(a_n)_{n \ge 1} \in \prod_{n=1}^\infty \mathbb{Z}/p^n\mathbb{Z} \;\colon\; a_{n+1} \equiv a_n \pmod{p^n},\;\forall n \ge 1\,\right\}.$$

三步秒杀：

1. 每个 $\mathbb{Z}/p^n\mathbb{Z}$ 是**有限集**，配离散拓扑，显然**紧致**且 Hausdorff；
2. 由 **Tychonoff 定理**，乘积空间 $P = \prod_{n=1}^\infty \mathbb{Z}/p^n\mathbb{Z}$ 是**紧致**（且 Hausdorff）的；
3. 对每个 $n$，相容条件 $C_n = \{(a_k) \in P \colon a_{n+1} \equiv a_n \pmod{p^n}\}$ 是投影映射的等化子——由于离散空间 $\mathbb{Z}/p^n\mathbb{Z}$ 是 Hausdorff 的，每个 $C_n$ 都是 $P$ 中的**闭子集**，故交集 $\mathbb{Z}_p = \bigcap_{n=1}^\infty C_n$ 是紧致空间的闭子集，**必紧致**！

同样论证一字不改就能证明：投射有限整数 $\widehat{\mathbb{Z}} \cong \prod_p \mathbb{Z}_p$ 紧致，绝对伽罗瓦群 $G_{\mathbb{Q}}$ 紧致！（注：在[数论书第 6 章](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)里，你还会看到 $\mathbb{Z}_p$ 同时是 $\mathbb{Q}_p$ 的**开**子集，所以 $\mathbb{Z}_p$ 是紧致开子群。）

---

## 6. 局部紧致空间、拓扑群与 Haar 测度直觉

现实世界里最核心的群——$\mathbb{R}$、$\mathbb{R}^\times$、$\mathbb{Q}_p$、$\mathrm{GL}_n(\mathbb{R})$、$\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$——本身**不紧致**，但它们都在小尺度下表现得像紧致空间。

### 局部紧致 Hausdorff 空间（LCH）

如果 Hausdorff 空间 $X$ 中的每个点 $x$ 都至少拥有一个**紧致邻域**（即存在开集 $U$ 和紧致集 $K$ 使 $x \in U \subseteq K$），称 $X$ 为**局部紧致 Hausdorff 空间**。

- **是 LCH**：$\mathbb{R}^n$（闭球紧致）、所有紧致 Hausdorff 空间（包括 $\mathbb{Z}_p, S^1, \widehat{\mathbb{Z}}$）、**$\mathbb{Q}_p$**（每个点 $x$ 的邻域 $x + \mathbb{Z}_p$ 与 $\mathbb{Z}_p$ 同胚，紧致且开！）、所有有限维流形与李群（如 $\mathrm{GL}_n(\mathbb{R})$）。
- **不是 LCH**：
  - 有理数 $\mathbb{Q}$：任何开区间 $(a, b) \cap \mathbb{Q}$ 都挖掉了无数无理数洞，闭包永远不紧致；
  - 无穷维 Hilbert 空间 $\ell^2$（或 Banach 空间）：闭球不紧致——**这是为什么无穷维路径积分没有 Lebesgue/Haar 测度的根本拓扑障碍！**

### 拓扑群与 Haar 测度定理

一个**拓扑群**是同时装备了群结构和拓扑的集合 $G$，使得乘法 $(g, h) \mapsto gh$ 与求逆 $g \mapsto g^{-1}$ 都是连续映射。

**定理（Haar，1933）**：**每一个局部紧致 Hausdorff 拓扑群 $G$ 上，都存在一个非零的左平移不变 Radon 测度 $\mu$**（称为左 Haar 测度），即对所有 Borel 集 $E \subseteq G$ 和所有 $g \in G$，

$$\boxed{\;\mu(gE) = \mu(E),\;}$$

而且**在相差一个正常数的意义下唯一**！

直觉上，因为"局部紧致"保证处处能放进有限体积的小盒子，而"群平移"把任何一点的小盒子原样搬到别处去，所以整个群上可以一致性地定义体积！若右平移也不变，称为**幺模群（unimodular）**——所有紧致群、阿贝尔群以及 $\mathrm{GL}_n$（包括 $\mathrm{GL}_n(\mathbb{R}), \mathrm{GL}_n(\mathbb{Q}_p), \mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$）都是幺模群！

| 局部紧致群 $G$ | Haar 测度 $dg$ | 常见归一化 |
| :---: | :---: | :---: |
| 有限群 $G$ | 计数测度 | $\mu(G) = 1$（每个点权重 $1/\lvert G \rvert$） |
| 紧致群（如 $S^1, \mathrm{SU}(2), \mathbb{Z}_p^\times$） | 概率测度 | $\int_G dg = 1$ |
| 加群 $(\mathbb{R}, +)$ | Lebesgue 测度 $dx$ | $\mu([0, 1]) = 1$ |
| 乘群 $(\mathbb{R}^\times, \times)$ | $\dfrac{dx}{\lvert x \rvert}$ | 伸缩不变：$d(ax)/\lvert ax \rvert = dx/\lvert x \rvert$ |
| 加群 $(\mathbb{Q}_p, +)$ | $p$-进 Haar 测度 $dx_p$ | $\mu_p(\mathbb{Z}_p) = 1 \implies \mu_p(p^n \mathbb{Z}_p) = p^{-n}$ |
| 乘群 $(\mathbb{Q}_p^\times, \times)$ | $\dfrac{dx_p}{\lvert x \rvert_p}$ | 或归一化使 $\mu_p^\times(\mathbb{Z}_p^\times) = 1$ |

### 压轴一幕：为什么阿代尔环 $\mathbb{A}_{\mathbb{Q}}$ 必须用"受限直积"？

在[数论书第 6 章](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)里，为了把实数 $\mathbb{R}$ 和所有素数的 $p$-进域 $\mathbb{Q}_p$ 打包成一个能做分析的环，我们能直接取普通直积 $\mathbb{R} \times \prod_p \mathbb{Q}_p$ 吗？

**绝对不行！** 按积拓扑的定义，任意一点的开邻域都只限制**有限个**素数坐标，其余几乎所有坐标都是**整个 $\mathbb{Q}_p$**。由于 $\mathbb{Q}_p$ 不紧致，这样的邻域永远不可能包含在紧致集里——**普通直积 $\mathbb{R} \times \prod_p \mathbb{Q}_p$ 不是局部紧致的，上面没有 Haar 测度！**

解决办法漂亮到令人拍案叫绝：**受限直积（restricted direct product）**：

$$\boxed{\;\mathbb{A}_{\mathbb{Q}} = \mathbb{R} \times {\prod_p}' (\mathbb{Q}_p, \mathbb{Z}_p) = \left\{\,(x_\infty, x_2, x_3, x_5, \dots) \in \mathbb{R} \times \prod_p \mathbb{Q}_p \;\colon\; x_p \in \mathbb{Z}_p \text{ 对几乎所有 } p\,\right\}.\;}$$

它的基本开集形如 $U_\infty \times \prod_{p \in S} U_p \times \prod_{p \notin S} \mathbb{Z}_p$（$S$ 是有限素数集，$U_p$ 有紧致闭包）。现在它的紧致邻域就是 $K_\infty \times \prod_{p \in S} K_p \times \prod_{p \notin S} \mathbb{Z}_p$——因为有限个紧致集乘上 $\prod_{p \notin S} \mathbb{Z}_p$，由 **Tychonoff 定理**恰好**紧致**！

因此：

- $\mathbb{A}_{\mathbb{Q}}$、$\mathbb{A}_{\mathbb{Q}}^\times$ 与 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ **全部都是局部紧致 Hausdorff 拓扑群**；
- 它们上面存在唯一的 Haar 测度（因为 $\mu_p(\mathbb{Z}_p) = 1$，无穷乘积 $\prod_p 1 = 1$ 干净收敛！）；
- 一旦能积分，就能在 $\mathbb{A}_{\mathbb{Q}}$ 上做**傅里叶分析与 Poisson 求和**（这就是 Tate 论文重新证明 Riemann Zeta 函数函数方程的办法！），也能定义平方可积函数空间 $L^2(\mathrm{GL}_n(\mathbb{Q})\backslash\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}}))$，在上面研究[尖点自守表示](../../number-theory/docs/08-cuspidal-automorphic-representations.md)！

---

## 7. 小结

- 拓扑空间用开集公理（空集/全集、任意并、有限交）取代距离；无限乘积必须用积拓扑。
- Hausdorff 空间用不相交开集分离不同点，保障极限唯一和紧致集必闭；余有限拓扑与 Zariski 拓扑是典型的非 Hausdorff 空间。
- 连通空间不可被拆成两片非空开集；而 $\mathbb{Q}$、$\mathbb{Z}_p$、$\mathbb{Q}_p$、$G_{\mathbb{Q}}$ 都是**完全不连通**的。
- 紧致性 = 任意开覆盖有有限子覆盖；**Tychonoff 定理**（任意积拓扑紧致）直接证明了 $\mathbb{Z}_p$ 与 $\widehat{\mathbb{Z}}$ 紧致。
- **Haar 定理**：每个局部紧致 Hausdorff 拓扑群都有唯一的平移不变测度。阿代尔环 $\mathbb{A}_{\mathbb{Q}}$ 通过要求几乎所有坐标落在紧致开子群 $\mathbb{Z}_p$ 内（受限直积）重获局部紧致性，使 $\mathbb{A}_{\mathbb{Q}}$ 与 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上的积分、傅里叶分析和 $L^2$ 表示成为可能。

---

## 自检问题

**1.** 证明在任意 Hausdorff 空间 $X$ 中，若 $K \subseteq X$ 紧致，则 $K$ 是闭集；并举例说明去掉 Hausdorff 条件后结论会失败。

<details markdown="1"><summary>点击显示答案</summary>

1. **证明**：取任意 $x \in X \setminus K$。对每个 $y \in K$，因 $x \neq y$ 且 $X$ Hausdorff，存在不相交开集 $U_y, V_y$ 使 $x \in U_y$、$y \in V_y$。族 $\{V_y\}_{y \in K}$ 是 $K$ 的开覆盖，由紧致性存在有限子覆盖 $V_{y_1}, \dots, V_{y_n}$。令 $U = \bigcap_{i=1}^n U_{y_i}$。这是**有限个**开集的交，故 $U$ 开且 $x \in U$；又对每个 $i$ 都有 $U \cap V_{y_i} = \varnothing$，故 $U \cap K \subseteq U \cap (\bigcup_{i=1}^n V_{y_i}) = \varnothing$。因此 $x \in U \subseteq X \setminus K$，说明 $X \setminus K$ 开，即 $K$ 闭。
2. **反例**：取无限集合 $X$ 配余有限拓扑（非 Hausdorff），取单点集 $K = \{x\}$？不对，余有限拓扑里单点集仍是闭集。换成 $X = \{0, 1\}$ 配平凡拓扑 $\{\varnothing, X\}$（不 Hausdorff）！单点集 $K = \{0\}$ 显然紧致（任何开覆盖都必须含有 $X$，取这 $1$ 个集合即可），但它的补集 $\{1\}$ 不是开集，故 $K$ **不是闭集**！

</details>

**2.** 证明无限集合 $X$ 配**余有限拓扑**是紧致的（尽管它不是 Hausdorff 的！）。

<details markdown="1"><summary>点击显示答案</summary>

任取 $X$ 的一个开覆盖 $\{U_\alpha\}_{\alpha \in I}$。挑出一个非空成员 $U_{\alpha_0}$。由余有限拓扑定义，补集 $X \setminus U_{\alpha_0}$ 是一个**有限集**，不妨记为 $\{x_1, \dots, x_m\}$。

因为 $\{U_\alpha\}$ 覆盖 $X$，对每个 $j \in \{1, \dots, m\}$ 都可以选一个开集 $U_{\alpha_j}$ 使得 $x_j \in U_{\alpha_j}$。于是

$$X = U_{\alpha_0} \cup U_{\alpha_1} \cup \cdots \cup U_{\alpha_m},$$

得到了一个至多 $m + 1$ 个集合的有限子覆盖！因此余有限空间总是紧致的。（同样道理可证任意环的素谱 $\operatorname{Spec} R$ 在 Zariski 拓扑下也是**准紧**的——代数几何里通常把"紧致但不必 Hausdorff"称为准紧 quasi-compact。）

</details>

**3.** 详细验证 $\mathbb{Z}_p = \{(a_n)_{n \ge 1} \in \prod_{n \ge 1} \mathbb{Z}/p^n\mathbb{Z} \colon a_{n+1} \equiv a_n \pmod{p^n}\}$ 在积拓扑 $P = \prod_{n \ge 1} \mathbb{Z}/p^n\mathbb{Z}$ 中是闭子集，从而紧致。

<details markdown="1"><summary>点击显示答案</summary>

只需证明补集 $P \setminus \mathbb{Z}_p$ 是开集。任取不在 $\mathbb{Z}_p$ 中的点 $a = (a_n)_{n \ge 1} \in P \setminus \mathbb{Z}_p$。则至少存在某个 $m \ge 1$ 使得 $a_{m+1} \not\equiv a_m \pmod{p^m}$。

考虑集合

$$U = \pi_m^{-1}(\{a_m\}) \cap \pi_{m+1}^{-1}(\{a_{m+1}\}) \subseteq P.$$

因为 $\mathbb{Z}/p^m\mathbb{Z}$ 与 $\mathbb{Z}/p^{m+1}\mathbb{Z}$ 都是离散空间，单点集 $\{a_m\}$ 和 $\{a_{m+1}\}$ 都是开集；又投影 $\pi_m, \pi_{m+1}$ 在积拓扑下连续，故 $U$ 是两个开集的有限交，因而 $U$ 是 $P$ 中包含 $a$ 的开邻域。

对 $U$ 中任意元素 $b = (b_n)$，都有 $b_m = a_m$ 与 $b_{m+1} = a_{m+1}$，故必有 $b_{m+1} \not\equiv b_m \pmod{p^m}$，即 $b \notin \mathbb{Z}_p$。所以 $a \in U \subseteq P \setminus \mathbb{Z}_p$。这证明 $P \setminus \mathbb{Z}_p$ 开，$\mathbb{Z}_p$ 闭。最后由 Tychonoff 定理 $P$ 紧致，紧致空间的闭子集 $\mathbb{Z}_p$ 必然紧致。

</details>

**4.** (a) 验证 $\mathbb{R}^\times$ 上的测度 $d^\times x = \frac{dx}{\lvert x \rvert}$ 在乘法平移 $x \mapsto ax$（$a \in \mathbb{R}^\times$）下不变；(b) 在 $\mathbb{Q}_p$ 上，若加性 Haar 测度归一化为 $\mu_p(\mathbb{Z}_p) = 1$，求任意 $p$-进开球 $a + p^n \mathbb{Z}_p$（$a \in \mathbb{Q}_p, n \in \mathbb{Z}$）的测度以及单位群 $\mathbb{Z}_p^\times$ 的测度。

<details markdown="1"><summary>点击显示答案</summary>

(a) 设 $E \subseteq \mathbb{R}^\times$ 是 Borel 集，$a \in \mathbb{R}^\times$。作变量代换 $y = ax$，则 $dy = \lvert a \rvert\,dx$（包含 $a \lt 0$ 翻转方向时的绝对值）。于是

$$\mu^\times(aE) = \int_{aE} \frac{dy}{\lvert y \rvert} = \int_E \frac{\lvert a \rvert\,dx}{\lvert a \rvert\,\lvert x \rvert} = \int_E \frac{dx}{\lvert x \rvert} = \mu^\times(E).$$

(b) 先由加法平移不变性，$\mu_p(a + p^n \mathbb{Z}_p) = \mu_p(p^n \mathbb{Z}_p)$。

- 若 $n \ge 0$，$\mathbb{Z}_p$ 是 $p^n$ 个互不相交的陪集 $r + p^n\mathbb{Z}_p$（$r = 0, 1, \dots, p^n-1$）之并，故 $1 = \mu_p(\mathbb{Z}_p) = p^n \mu_p(p^n\mathbb{Z}_p)$，得 $\mu_p(p^n\mathbb{Z}_p) = p^{-n}$。
- 若 $n \lt 0$，记 $k = -n \gt 0$，则 $p^{-k}\mathbb{Z}_p$ 是 $p^k$ 个互不相交的 $\mathbb{Z}_p$-陪集之并，故 $\mu_p(p^{-k}\mathbb{Z}_p) = p^k = p^{-n}$。

统一公式：$\mu_p(a + p^n\mathbb{Z}_p) = p^{-n} = \lvert p^n \rvert_p$。至于单位群 $\mathbb{Z}_p^\times = \mathbb{Z}_p \setminus p\mathbb{Z}_p$，因 $p\mathbb{Z}_p \subseteq \mathbb{Z}_p$，立刻得

$$\mu_p(\mathbb{Z}_p^\times) = \mu_p(\mathbb{Z}_p) - \mu_p(p\mathbb{Z}_p) = 1 - \frac{1}{p}.$$

</details>

**5.** 解释为什么普通乘积 $X = \prod_p \mathbb{Q}_p$（按积拓扑）不是局部紧致的，而受限直积 $Y = {\prod_p}' (\mathbb{Q}_p, \mathbb{Z}_p)$ 是局部紧致的。

<details markdown="1"><summary>点击显示答案</summary>

1. **$X = \prod_p \mathbb{Q}_p$ 不局部紧致**：任取一点 $x \in X$，假设它有一个紧致邻域 $K$，则存在积拓扑基元 $U = \prod_{p \in S} U_p \times \prod_{p \notin S} \mathbb{Q}_p$（$S$ 为有限素数集）满足 $x \in U \subseteq K$。选任意一个不在 $S$ 中的素数 $q$，连续投影 $\pi_q\colon X \to \mathbb{Q}_q$ 把紧致集 $K$ 映到紧致集 $\pi_q(K) \subseteq \mathbb{Q}_q$；但 $\pi_q(U) = \mathbb{Q}_q$，故 $\pi_q(K) = \mathbb{Q}_q$！这与 $\mathbb{Q}_q$ 不紧致矛盾（如 $\mathbb{Q}_q = \bigcup_{n=0}^\infty q^{-n}\mathbb{Z}_q$ 无有限子覆盖）。
2. **$Y = {\prod_p}' (\mathbb{Q}_p, \mathbb{Z}_p)$ 局部紧致**：任取一点 $x = (x_p) \in Y$，按定义存在有限素数集 $S$ 使对所有 $p \notin S$ 都有 $x_p \in \mathbb{Z}_p$。考虑集合

$$K = \prod_{p \in S} (x_p + \mathbb{Z}_p) \times \prod_{p \notin S} \mathbb{Z}_p.$$

按受限直积的拓扑，$K$ 包含 $x$ 且本身是**开集**（因为每个 $x_p + \mathbb{Z}_p$ 和 $\mathbb{Z}_p$ 在 $\mathbb{Q}_p$ 中开）；同时每个因子 $x_p + \mathbb{Z}_p$ 与 $\mathbb{Z}_p$ 都紧致（同胚于 $\mathbb{Z}_p$），由 Tychonoff 定理 $K$ 在积拓扑（也是受限直积在 $K$ 上诱导的子空间拓扑）下**紧致**。故每个点都有紧致开邻域，$Y$ 是局部紧致 Hausdorff 空间。

</details>

---

## 参考

- Munkres, *Topology*, 第 2–3 章（点集拓扑、连通性、紧致性与局部紧致性）与第 5 章 §37（Tychonoff 定理）。
- Folland, *A Course in Abstract Harmonic Analysis*, 第 2 章 §2.2（Haar 测度定理）。
- Ramakrishnan & Valenza, *Fourier Analysis on Number Fields*, 第 1 章与第 5 章（局部紧致群、$\mathbb{Q}_p$ 与阿代尔环 $\mathbb{A}_{\mathbb{Q}}$）。
- Deitmar & Echterhoff, *Principles of Harmonic Analysis*, 第 1 章（拓扑群与 Haar 积分入门）。
