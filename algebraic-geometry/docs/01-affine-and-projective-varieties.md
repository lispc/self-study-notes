# 仿射簇与射影簇

> 路线图位置：代数几何 第 1 章  
> 前置知识：[环、理想与素理想](../../abstract-algebra/docs/02-rings-ideals-primes.md)、[点集拓扑基础与局部紧致空间](../../topology/docs/01-point-set-topology.md)、多元微积分（偏导数、Jacobian 矩阵、隐函数定理）  
> 学习目标：理解仿射代数集 $V(I)$ 与消失理想 $I(X)$ 的对应关系；掌握 Zariski 拓扑及其为何非 Hausdorff；理解坐标环 $k[X]$ 与 Hilbert 零点定理（弱形式与强形式）；掌握射影空间 $\mathbb{P}^n$、齐次多项式、齐次化补无穷远点与复射影簇自动紧致的原因；能熟练运用 Jacobian 判据检查光滑性（对比尖点、节点与椭圆曲线）；彻底拆解博客中的 “smooth projective variety over $\mathbb{Q}$”。

---

## 1. 一句话总结

**经典代数几何用多项式方程组的零点集定义几何形状，用 Hilbert 零点定理在“几何子集”与“环论理想”之间建立词典，再用射影化补齐无穷远点（使复解空间自动紧致）并用 Jacobian 满秩确保处处光滑——合起来就是“smooth projective variety over $\mathbb{Q}$”。**

---

## 2. 仿射代数集与理想-簇对应

### 2.1 仿射空间与零点集

选定一个基域 $k$（读者最熟悉的可以是 $\mathbb{Q}, \mathbb{R}, \mathbb{C}$，但在数论中它也经常是有限域 $\mathbb{F}_p$ 或代数闭包 $\overline{\mathbb{Q}}, \overline{\mathbb{F}}_p$）。定义 $k$ 上的 $n$ 维**仿射空间**（affine space）为有序 $n$ 元组集合：

$$\mathbb{A}^n_k = \bigl\{(a_1, \dots, a_n) \colon a_i \in k\bigr\}.$$

与欧氏空间 $\mathbb{R}^n$ 不同，仿射空间强调“不预设内积与长度，只研究多项式函数”。给定多项式环 $k[x_1, \dots, x_n]$ 的任意子集 $S$（常取有限多个多项式 $f_1, \dots, f_m$），它的公共零点集称为**仿射代数集**（affine algebraic set）：

$$V(S) = \bigl\{P \in \mathbb{A}^n_k \colon f(P) = 0 \;\text{ 对所有 } f \in S\bigr\}.$$

如果 $I = (S)$ 是 $S$ 生成的理想，由于多项式的线性组合在公共零点处仍为零，有 $V(S) = V(I)$。而且由 **Hilbert 基定理**（$k[x_1,\dots,x_n]$ 是 Noether 环），任何理想 $I$ 都由**有限个**多项式生成！因此每个仿射代数集其实都是有限个多项式方程的公共解集。

### 2.2 消失理想与反序对应

反过来，给定任意子集 $X \subseteq \mathbb{A}^n_k$，收集所有在 $X$ 上处处为零的多项式，它们自动构成一个理想（验证：若 $f,g$ 在 $X$ 上为零，$f+g$ 与 $hf$ 也在 $X$ 上为零），称为 $X$ 的**消失理想**（vanishing ideal）：

$$I(X) = \bigl\{f \in k[x_1, \dots, x_n] \colon f(P) = 0 \;\text{ 对所有 } P \in X\bigr\}.$$

（关于理想、素理想与极大理想的复习，见[抽象代数：环、理想与素理想](../../abstract-algebra/docs/02-rings-ideals-primes.md)。）

$V(\cdot)$ 和 $I(\cdot)$ 构成一对**反序对应**（包含关系倒置）：
- $I_1 \subseteq I_2 \implies V(I_2) \subseteq V(I_1)$；$X_1 \subseteq X_2 \implies I(X_2) \subseteq I(X_1)$。
- $V(I_1 + I_2) = V(I_1) \cap V(I_2)$；更一般地，对任意理想族，$V\bigl(\sum_\alpha I_\alpha\bigr) = \bigcap_\alpha V(I_\alpha)$。
- $V(I_1 \cap I_2) = V(I_1 I_2) = V(I_1) \cup V(I_2)$（证明右向包含：若 $P \notin V(I_1)\cup V(I_2)$，则存在 $f\in I_1, g\in I_2$ 满足 $f(P)\neq 0, g(P)\neq 0$，于是 $fg \in I_1 I_2$ 满足 $(fg)(P)\neq 0$，故 $P \notin V(I_1 I_2)$）。
- $V(0) = \mathbb{A}^n_k$，$V(1) = \emptyset$。

若非空代数集 $X$ 不能写成两个真代数闭子集的并 $X = X_1 \cup X_2$，称 $X$ 为**不可约的**（irreducible），经典教材常把不可约仿射代数集专称为**仿射簇**（affine variety）。直接检验可知：

$$X \text{ 不可约} \quad \Longleftrightarrow \quad I(X) \text{ 是素理想！}$$

（例如 $V(xy) = \{x=0\} \cup \{y=0\}$ 可约，正对应 $(xy)$ 不是素理想。）

---

## 3. Zariski 拓扑：没有“小开集”的拓扑

上一节刚验证完的三条性质——$\emptyset$ 与 $\mathbb{A}^n_k$ 是代数集、任意交是代数集、有限并是代数集——**恰好就是拓扑空间闭集的全部公理！**

由此定义的拓扑称为 **Zariski 拓扑**：闭集就是仿射代数集，开集就是形如 $D(f) = \{P \in \mathbb{A}^n_k \colon f(P) \neq 0\}$ 的集合（称为**主开集**）及其并集。

### 3.1 最简单的例子：仿射直线 $\mathbb{A}^1_k$

一元非零多项式在域 $k$ 上只有**有限个根**！因此 $\mathbb{A}^1_k$ 的 Zariski 闭集只能是：
- 整个 $\mathbb{A}^1_k$（零多项式的零点集），或
- 任意有限点集 $\{a_1, \dots, a_r\} = V\bigl((x-a_1)\cdots(x-a_r)\bigr)$。

反过来看，非空 Zariski 开集都是“全直线挖去有限个点”——这就是[点集拓扑基础](../../topology/docs/01-point-set-topology.md)里见过的**余有限拓扑**！

### 3.2 与欧氏拓扑的鲜明对比

当 $k$ 是无限域（如 $\mathbb{C}$ 或 $\mathbb{Q}$）时，Zariski 拓扑和我们熟悉的欧氏拓扑性格迥异：

| 性质 | $\mathbb{C}^n$ 上的欧氏拓扑 | $\mathbb{A}^n_{\mathbb{C}}$ 上的 Zariski 拓扑 |
| --- | --- | --- |
| 基本开集 | 小开球 $B_\varepsilon(x)$ | 挖去超曲面的主开集 $D(f) = \{f \neq 0\}$ |
| 开集大小 | 可以任意小、互相分离 | 每个非空开集都“巨大且稠密” |
| 任意两非空开集之交 | 可以为空 | **必非空！**（因为 $D(f)\cap D(g)=D(fg)\neq\emptyset$） |
| Hausdorff 性 | 是（$T_2$） | **否！**（仅满足 $T_1$：单点集是闭集） |
| 适用基域 | 必须有绝对值/度量（如 $\mathbb{R}, \mathbb{C}, \mathbb{Q}_p$） | **任意域**（$\mathbb{Q}, \mathbb{F}_p$ 全都一视同仁！） |

> **注记**：尽管 Zariski 拓扑“太粗糙”、非 Hausdorff，但它完全只依赖多项式运算，不需要距离函数。这使它成了统一研究 $\mathbb{Q}$、$\mathbb{C}$ 和有限域 $\mathbb{F}_p$ 上几何对象的通用语言。而在遇到 $k = \mathbb{C}$ 时，我们总是可以同时借用它更精细的**经典复拓扑**去算 Betti 数和紧致性！

---

## 4. 坐标环与 Hilbert 零点定理

### 4.1 坐标环与多项式函数

给定仿射代数集 $X \subseteq \mathbb{A}^n_k$，两个多项式 $f, g \in k[x_1,\dots,x_n]$ 在 $X$ 上取值完全相同，当且仅当 $f - g \in I(X)$。因此商环

$$k[X] = \frac{k[x_1, \dots, x_n]}{I(X)}$$

就是 $X$ 上全部多项式函数的环，称为 $X$ 的**坐标环**（coordinate ring）。

每一个点 $P = (a_1,\dots,a_n) \in X$ 都对应一个求值满同态 $\mathrm{ev}_P\colon k[X] \to k$，$f \mapsto f(P)$，它的核 $\mathfrak{m}_P = \{f \in k[X] \colon f(P) = 0\}$ 是一个**极大理想**。而且任何仿射簇之间的多项式映射（态射）$\varphi\colon X \to Y$ 都通过拉回 $\varphi^*(g) = g \circ \varphi$ 诱导一个 $k$-代数同态 $\varphi^*\colon k[Y] \to k[X]$。

### 4.2 Hilbert 零点定理（Nullstellensatz）

“几何”与“代数”的对应到底严不严密？比如一个非真理想 $J \subsetneq k[x_1,\dots,x_n]$ 会不会出现 $V(J) = \emptyset$（没有公共解）？在非代数闭域上确实会！例如在 $\mathbb{R}$ 上，$J = (x^2 + 1)$ 没有实根，所以 $V_{\mathbb{R}}(x^2+1) = \emptyset$，但 $1 \notin J$。再如 $(x^2)$ 和 $(x)$ 在 $\mathbb{C}$ 上有完全相同的零点 $\{0\}$，所以 $I(V(J))$ 未必等于 $J$，而至少包含 $J$ 的**根理想**（radical）：

$$\sqrt{J} = \bigl\{f \in k[x_1,\dots,x_n] \colon \exists\, m \ge 1,\; f^m \in J\bigr\}.$$

Hilbert 证明了，只要基域 $k$ 是**代数闭域**（如 $\mathbb{C}, \overline{\mathbb{Q}}, \overline{\mathbb{F}}_p$），以上两个偏差全部消失！

> **重要** · **Hilbert 零点定理**（设 $k = \overline{k}$ 为代数闭域）：
> 1. **弱形式**：$k[x_1,\dots,x_n]$ 的每一个极大理想 $\mathfrak{m}$ 都恰好形如
>
> $$\mathfrak{m}_a = (x_1 - a_1, \dots, x_n - a_n)$$
>
>    （对应唯一一个点 $a = (a_1,\dots,a_n) \in \mathbb{A}^n_k$）。等价地说：任何真理想 $J \subsetneq k[x_1,\dots,x_n]$ 都有非空零点集 $V(J) \neq \emptyset$。
> 2. **强形式**：对任意理想 $J \subseteq k[x_1,\dots,x_n]$，都有
>
> $$\boxed{\;I\bigl(V(J)\bigr) = \sqrt{J}\;}$$

由此建立起经典代数几何的黄金词典（$k = \overline{k}$）：

| 几何世界（$\mathbb{A}^n_k$） | 代数世界（$k[x_1,\dots,x_n]$） |
| --- | --- |
| 仿射代数集 $X$ | 根理想 $I(X) = \sqrt{I(X)}$ |
| 仿射簇（不可约） | 素理想 $\mathfrak{p}$（坐标环 $k[X]$ 为整环） |
| 单个点 $P \in \mathbb{A}^n_k$ | 极大理想 $\mathfrak{m}_P = (x_1-a_1,\dots,x_n-a_n)$ |
| 态射 $\varphi\colon X \to Y$ | $k$-代数同态 $\varphi^*\colon k[Y] \to k[X]$ |

**重大伏笔**：既然“点 = 极大理想”，在下一部分学习**概形**（[概形与点函子入门](./03-schemes-and-functor-of-points.md)）时，Grothendieck 更进一步——干脆把任意交换环 $R$ 的全体素理想 $\operatorname{Spec} R$ 都当成“点”！这样一来，不仅能丢掉“$k$ 必须代数闭”的拐杖，还能把整数环 $\mathbb{Z}$ 也变成几何空间 $\operatorname{Spec}\mathbb{Z}$！

---

## 5. 射影空间与射影簇

### 5.1 为什么要补上无穷远点？

仿射空间有一个令人烦恼的缺陷：它“漏掉了边界”。
- 在 $\mathbb{A}^2$ 中，两条平行直线 $y = 0$ 与 $y = 1$ 不相交，打破了“任意两条不同直线恰好交于一点”的对称性。
- 抛物线 $y = x^2$ 与直线 $x = 0$ 在仿射平面只交于 $(0,0)$，可当斜率变化时，两个交点中有一个悄悄“逃到了无穷远”。
- 椭圆曲线 $y^2 = x^3 + ax + b$ 必须补上一个无穷远点 $O$ 才能成为群的单位元！

更一般地，**Bézout 定理**告诉我们：只有在**射影平面** $\mathbb{P}^2_{\overline{k}}$ 上，两条没有公共分量的 $d_1$ 次与 $d_2$ 次曲线才**按重数恰好相交于 $d_1 d_2$ 个点**（绝无“逃走”的点）。

### 5.2 射影空间 $\mathbb{P}^n_k$ 与齐次坐标

定义域 $k$ 上的 $n$ 维**射影空间**（projective space）为 $k^{n+1}$ 中所有过原点的直线之集：

$$\mathbb{P}^n_k = \bigl(k^{n+1} \setminus \{0\}\bigr) \big/ k^\times,$$

即把 $(X_0, \dots, X_n)$ 与任何非零倍数 $(\lambda X_0, \dots, \lambda X_n)$（$\lambda \in k^\times$）等同。等价类记作**齐次坐标** $[X_0 : X_1 : \cdots : X_n]$。

$\mathbb{P}^n_k$ 可以被 $n+1$ 个标准仿射开片覆盖：

$$U_i = \bigl\{[X_0 : \cdots : X_n] \colon X_i \neq 0\bigr\} \xrightarrow{\;\sim\;} \mathbb{A}^n_k, \qquad [X_0:\cdots:X_n] \mapsto \left(\frac{X_0}{X_i}, \dots, \widehat{\frac{X_i}{X_i}}, \dots, \frac{X_n}{X_i}\right).$$

以 $n=2$ 为例，写齐次坐标 $[X:Y:Z]$：
- 开片 $U_Z = \{Z \neq 0\}$ 上置 $Z=1$，坐标为 $(x,y) = (X/Z, Y/Z)$，这就是原来的仿射平面 $\mathbb{A}^2_k$；
- 补集 $H_\infty = \{Z = 0\} = \{[X:Y:0]\}$ 就是**无穷远直线**，它本身同构于 $\mathbb{P}^1_k$——每组斜率方向都唯一对应一个无穷远点！平行线 $y = mx + b_1$ 与 $y = mx + b_2$ 齐次化为 $Y = mX + b_i Z$，在 $Z=0$ 处完美交于同一点 $[1 : m : 0]$！

### 5.3 齐次多项式与射影簇

在射影空间里，一个普通多项式 $f(X,Y,Z)$ 的取值没有良定义（因为 $f(\lambda X,\lambda Y,\lambda Z)$ 会变）。但如果 $F$ 是 $d$ 次**齐次多项式**（每项总次数都是 $d$），那么

$$F(\lambda X_0, \dots, \lambda X_n) = \lambda^d F(X_0, \dots, X_n),$$

因此**“$F(P) = 0$”是一个完全良定义的条件**！由一族齐次多项式（或齐次理想 $I$）定义的公共零点集 $V_+(I) \subseteq \mathbb{P}^n_k$ 称为**射影代数集**（不可约时称为**射影簇**）。

从仿射方程到射影方程的操作叫**齐次化**（用额外变量 $Z$ 的幂把每项补到最高次数 $d$）；反过来在开片 $U_Z$ 令 $Z=1$ 叫**去齐次化**。看两个经典例子：
- **圆**：$x^2 + y^2 = 1 \;\leadsto\; X^2 + Y^2 - Z^2 = 0$。在 $Z=0$ 处得 $X^2 + Y^2 = 0$，在 $\mathbb{C}$ 上恰有两个无穷远点 $[1 : i : 0]$ 和 $[1 : -i : 0]$！（在 $\mathbb{R}$ 上没有无穷远点。）
- **抛物线**：$y = x^2 \;\leadsto\; YZ - X^2 = 0$。在 $Z=0$ 处得 $X^2 = 0$，唯一无穷远点是 $[0 : 1 : 0]$——抛物线正好与无穷远直线**相切**于此点！

### 5.4 为何复射影簇自动紧致？

当 $k = \mathbb{C}$ 时，给 $\mathbb{P}^n(\mathbb{C})$ 赋予来自 $\mathbb{C}^{n+1}\setminus\{0\}$ 的商拓扑（经典复拓扑）。由于每条复直线都与 $\mathbb{C}^{n+1} \cong \mathbb{R}^{2n+2}$ 中的单位球面

$$S^{2n+1} = \bigl\{(z_0, \dots, z_n) \in \mathbb{C}^{n+1} \colon \lvert z_0\rvert^2 + \cdots + \lvert z_n\rvert^2 = 1\bigr\}$$

相交，商映射限制到 $S^{2n+1}$ 依然是连续满射：

$$S^{2n+1} \twoheadrightarrow \mathbb{P}^n(\mathbb{C}).$$

单位球面 $S^{2n+1}$ 在欧氏空间中闭且有界，由 Heine–Borel 定理是**紧致的**；紧致空间的连续像必然紧致，故 **$\mathbb{P}^n(\mathbb{C})$ 自动紧致**（且可证是 Hausdorff 的）。

而任何复射影代数集 $X = V_+(F_1,\dots,F_m) \subseteq \mathbb{P}^n(\mathbb{C})$ 都是连续多项式函数的零点集，故在经典拓扑下是**闭子集**。紧致空间的闭子集必紧致！因此：

> **提示** · **每一个复射影簇 $X(\mathbb{C})$ 在经典拓扑下都是自动紧致的！** 对比仿射空间：复抛物线 $y = x^2$ 在 $\mathbb{C}^2$ 里无界、不紧致；补上唯一无穷远点 $[0:1:0]$ 后，就严丝合缝地变成了紧致的球面 $S^2 \cong \mathbb{P}^1(\mathbb{C})$！

---

## 6. Jacobian 判据与光滑性

### 6.1 奇点直觉与 Jacobian 判据

一条曲线什么时候算“光滑”？直观上，每个点周围都应该像一条没有折角、没有尖刺、没有自交叉的平整弧线——也就是说**在每个点处都能画出唯一的切线（切空间维数等于曲线维数）**。

对于由 $m$ 个多项式 $f_1, \dots, f_m \in k[x_1,\dots,x_n]$ 定义的仿射代数集 $X = V(f_1,\dots,f_m) \subseteq \mathbb{A}^n_k$，在点 $P \in X(\overline{k})$ 处构造 $m \times n$ 的 **Jacobian 矩阵**：

$$J(P) = \left(\frac{\partial f_i}{\partial x_j}(P)\right)_{\substack{1 \le i \le m \\ 1 \le j \le n}}.$$

$P$ 处的代数切空间正是线性方程组 $J(P)\cdot v = 0$ 的解空间，其维数等于 $n - \operatorname{rank} J(P)$。总有 $n - \operatorname{rank} J(P) \ge \dim_P X$。当等号成立时，称 $X$ 在 $P$ 处**光滑**（smooth / non-singular）：

$$\boxed{\;\operatorname{rank} J(P) = n - \dim_P X\;}$$

（严格表述需以 $I(X)$ 的生成元为准；若 $X$ 是不可约超曲面 $V(f)$ 且 $f$ 无重因子，则 $n - \dim X = 1$，判据就简化为**梯度非零**：$\nabla f(P) \neq 0$！）

对于射影簇 $X \subseteq \mathbb{P}^n_k$，称 $X$ 是**光滑的**，当且仅当它在**每个标准仿射开片** $U_i$ 上（且在代数闭包 $\overline{k}$ 的所有点上！）都是光滑的。

### 6.2 三条经典平面曲线的 Jacobian 大比拼

固定平面曲线 $f(x,y) = 0$（假设特征 $\neq 2, 3$），判据为 $\bigl(\partial_x f(P),\, \partial_y f(P)\bigr) \neq (0,0)$。我们逐一计算三条极重要的三次曲线：

| 曲线 | 方程 $f(x,y)=0$ | 梯度 $(\partial_x f,\, \partial_y f)$ | 奇点检查（联立 $f=\partial_x f=\partial_y f=0$） | 几何形状 |
| --- | --- | --- | --- | --- |
| 尖点曲线 | $y^2 - x^3 = 0$ | $(-3x^2,\; 2y)$ | 在 $P=(0,0)$ 梯度为 $(0,0)$！**奇异** | 原点处长出尖刺 |
| 节点曲线 | $y^2 - x^3 - x^2 = 0$ | $(-3x^2-2x,\; 2y)$ | 在 $P=(0,0)$ 梯度为 $(0,0)$！**奇异** | 原点处自我交叉 |
| 椭圆曲线 | $y^2 - x^3 + x = 0$ | $(-3x^2+1,\; 2y)$ | **无解！处处光滑** | 平滑的环面 $T^2$ |

逐条细看算出的结果：

1. **尖点曲线** $f = y^2 - x^3$：$\partial_y f = 2y = 0 \implies y = 0$；$\partial_x f = -3x^2 = 0 \implies x = 0$。代入 $f(0,0)=0$ 成立！所以 $(0,0)$ 是奇点（称为**尖点** cusp，局部最低次项是 $y^2 = 0$，二重切线 $y=0$）。
2. **节点曲线** $f = y^2 - x^3 - x^2$：$\partial_y f = 0 \implies y = 0$；$\partial_x f = -x(3x+2) = 0 \implies x = 0$ 或 $x = -2/3$。检查 $f(0,0)=0$ 成立！所以 $(0,0)$ 是奇点（称为**节点** node，局部最低次项 $y^2 - x^2 = (y-x)(y+x)$ 分解出两条相交切线）。而 $x=-2/3$ 时 $f = -(-8/27) - 4/9 = -4/27 \neq 0$，不是曲线上的点。
3. **椭圆曲线** $f = y^2 - x^3 + x$：
   - 仿射开片 $U_Z$（$Z=1$）：$\partial_y f = 2y = 0 \implies y = 0$；$\partial_x f = -3x^2 + 1 = 0 \implies x = \pm 1/\sqrt{3}$。代入 $f$ 得 $f(\pm 1/\sqrt{3}, 0) = -x(x^2-1) = \mp \frac{2}{3\sqrt{3}} \neq 0$！故 $U_Z$ 上**没有任何奇点**。
   - 检验无穷远点：齐次化得 $F(X,Y,Z) = Y^2 Z - X^3 + X Z^2 = 0$。置 $Z = 0$ 得 $X^3 = 0 \implies X = 0$，故唯一无穷远点是 $O = [0 : 1 : 0]$。它落在仿射开片 $U_Y$（置 $Y=1$，坐标 $x=X/Y, z=Z/Y$）中，方程为：

$$g(x, z) = z - x^3 + x z^2 = 0.$$

求梯度：$\partial_x g = -3x^2 + z^2$，$\partial_z g = 1 + 2xz$。在 $O=(x,z)=(0,0)$ 处，梯度为 $(0, 1) \neq (0, 0)$！

   所以 $y^2 = x^3 - x$ 的射影闭包在**所有点（含无穷远点）上全都光滑！**

> **注意** · **两个极易忽略的算术细节**：
> 1. 判断定义在 $\mathbb{Q}$ 上的簇是否光滑，**必须检查 $\overline{\mathbb{Q}}$（或 $\mathbb{C}$）上的全部点**！例如 $x^2 + y^2 = 0$ 虽然没有非零有理点，但在原点 $(0,0)$ 处已奇异；即便去掉有理奇点，其他如 $(x^2 - 2)^2 + y^2 = 0$ 的奇点 $(\pm\sqrt{2},0)$ 也不在 $\mathbb{Q}$ 里，仍算奇异！
> 2. 即使在 $\mathbb{Q}$ 上光滑的曲线（如 $y^2 = x^3 - x$），把系数**模素数 $p$ 约化**后也可能变奇异！在 $p=2$ 时，梯度变成 $(x^2+1, 0)$，$(1,0)$ 处梯度为 $(0,0)$，出现奇点——这就是数论中“**坏约化素数**”的几何来源！

---

## 7. 逐词拆解 “smooth projective variety over $\mathbb{Q}$”

读到这里，你已经可以毫无障碍地看穿 John Baez *Post-Millennium Problem 1* 里反复出现的核心名词短语——**a smooth projective variety over $\mathbb{Q}$**（$\mathbb{Q}$ 上的光滑射影代数簇）：

| 英文关键词 | 中文 | 数学含义 | 为何对朗兰兹纲领与 Weil 猜想至关重要？ |
| --- | --- | --- | --- |
| **over $\mathbb{Q}$** | 定义在有理数域上 | 定义它的齐次多项式系数全部属于 $\mathbb{Q}$（通分后可取 $\mathbb{Z}$！） | 既能在 $\mathbb{C}$ 上谈复拓扑与 Betti 数，又能研究 $\mathbb{Q}$-有理点并模几乎所有素数 $p$ 约化到有限域 $\mathbb{F}_p$ |
| **variety** | 代数簇 | 多项式方程组定义的不可约零点集 | 只用纯粹的代数方程描述几何形状，完全不依赖微积分坐标系 |
| **projective** | 射影的 | 嵌入在射影空间 $\mathbb{P}^n$ 中（含无穷远点） | 在 $\mathbb{C}$ 上**自动紧致**（没有点逃到无穷远），确保 Poincaré 对偶、Bézout 定理和良好的函数方程成立 |
| **smooth** | 光滑的 | Jacobian 矩阵处处满秩（无尖点、无交叉奇点，含 $\overline{\mathbb{Q}}$ 与无穷远点） | 在 $\mathbb{C}$ 上成为真正的**紧复流形**（曲线就是 $\Sigma_g$！），保证好素数 $p$ 下的约化仍保持干净的 Betti 数与 Weil 猜想成立 |

一句话合起来：**它就是一个用有理系数齐次多项式定义的、在 $\mathbb{C}$ 上自动成为紧致光滑复流形、同时又能在有限域 $\mathbb{F}_p$ 上数解个数的“完美几何形状”！**

---

## 8. 小结

- 仿射代数集 $V(I)$ 是多项式理想 $I$ 的公共零点集；代数集构成 Zariski 拓扑的闭集，其开集“很大且稠密”、在无限域上非 Hausdorff，但适用于包括 $\mathbb{Q}$ 和 $\mathbb{F}_p$ 在内的任意基域。
- 坐标环 $k[X] = k[x_1,\dots,x_n]/I(X)$ 是 $X$ 上的多项式函数环；在代数闭域 $k=\overline{k}$ 上，Hilbert 零点定理确立“点 $\leftrightarrow$ 极大理想”与 $I(V(J)) = \sqrt{J}$ 的精确词典。
- 射影空间 $\mathbb{P}^n_k = (k^{n+1}\setminus\{0\})/k^\times$ 补齐了无穷远点；齐次多项式定义射影簇；复射影簇作为 $S^{2n+1}$ 连续像的闭子集**自动紧致**。
- 光滑性由 Jacobian 判据 $\operatorname{rank} J(P) = n - \dim_P X$（含 $\overline{k}$ 上及无穷远点）刻画：尖点曲线 $y^2=x^3$ 与节点曲线 $y^2=x^3+x^2$ 在原点奇异，而椭圆曲线 $y^2=x^3-x$ 射影全光滑。
- “smooth projective variety over $\mathbb{Q}$”把算术（$\mathbb{Q}$-系数、模 $p$ 约化）与完美几何（紧致、光滑、复流形）融为一体。

---

## 自检问题

**1.** 证明 $\mathbb{A}^2_{\mathbb{C}}$ 在 Zariski 拓扑下不是 Hausdorff 空间（提示：证明任意两个非空 Zariski 开集必相交）。

<details markdown="1"><summary>点击显示答案</summary>

设 $U_1, U_2 \subseteq \mathbb{A}^2_{\mathbb{C}}$ 是任意两个非空 Zariski 开集。它们的补集 $Z_1 = \mathbb{A}^2_{\mathbb{C}}\setminus U_1$ 与 $Z_2 = \mathbb{A}^2_{\mathbb{C}}\setminus U_2$ 是两个真闭子集。若 $U_1 \cap U_2 = \emptyset$，则取补得

$$\mathbb{A}^2_{\mathbb{C}} = Z_1 \cup Z_2.$$

因为 $Z_1, Z_2$ 是真闭子集，必存在非零多项式 $f_1 \in I(Z_1)$ 和 $f_2 \in I(Z_2)$。那么乘积 $f_1 f_2$ 在 $Z_1 \cup Z_2 = \mathbb{A}^2_{\mathbb{C}}$ 上处处为零！

然而 $\mathbb{C}$ 是无限域，非零多项式不可能在 $\mathbb{C}^2$ 上处处为零；且多项式环 $\mathbb{C}[x,y]$ 是整环，$f_1 \neq 0, f_2 \neq 0 \implies f_1 f_2 \neq 0$，矛盾！（这也直接证明了 $\mathbb{A}^2_{\mathbb{C}}$ 是不可约的，因为 $I(\mathbb{A}^2_{\mathbb{C}}) = (0)$ 是素理想。）

既然任意两个非空开集都相交，当然不可能为两个不同点找到不相交的开邻域，所以 $\mathbb{A}^2_{\mathbb{C}}$ 的 Zariski 拓扑绝非 Hausdorff 空间。

</details>

**2.** 计算理想 $J = (y^2 - x,\, x^2) \subseteq \mathbb{C}[x,y]$ 的零点集 $V(J)$、消失理想 $I(V(J))$ 以及根理想 $\sqrt{J}$，验证 Hilbert 零点定理强形式。

<details markdown="1"><summary>点击显示答案</summary>

1. 求零点集 $V(J)$：解方程组 $x^2 = 0$ 且 $y^2 - x = 0$。第一式得 $x = 0$，代入第二式得 $y^2 = 0 \implies y = 0$。所以 $V(J) = \{(0, 0)\}$。
2. 求消失理想 $I(V(J))$：所有在原点为零的多项式恰好组成极大理想 $(x, y)$。
3. 求根理想 $\sqrt{J}$：显然 $x^2 \in J \implies x \in \sqrt{J}$。又因为 $y^2 = (y^2 - x) + x$，而 $y^2 - x \in J \subseteq \sqrt{J}$ 且 $x \in \sqrt{J}$，故 $y^2 \in \sqrt{J}$，从而 $y \in \sqrt{J}$！因此 $(x, y) \subseteq \sqrt{J}$。反过来，因 $(x,y)$ 是极大理想（必为根理想）且 $J \subseteq (x,y)$，必有 $\sqrt{J} \subseteq (x,y)$。

综上所述，$\sqrt{J} = (x, y) = I(V(J))$，与 Hilbert 零点定理强形式完美吻合（注意 $J$ 本身并不等于 $(x,y)$，它缺少了 $x$ 和 $y$，只含它们的高次幂/组合！）。

</details>

**3.** 将仿射双曲线 $xy = 1$ 和圆 $x^2 + y^2 = 1$ 各自齐次化到 $\mathbb{P}^2_{\mathbb{C}}$ 中，分别求出它们与无穷远直线 $Z = 0$ 的交点；并说明为什么从复射影视角看，双曲线和圆其实是“同一种”曲线！

<details markdown="1"><summary>点击显示答案</summary>

1. 双曲线 $xy = 1$ 齐次化为 $XY - Z^2 = 0$。置 $Z = 0$ 得 $XY = 0$，故在 $\mathbb{P}^2_{\mathbb{C}}$ 上交于两个无穷远点：$[1 : 0 : 0]$ 和 $[0 : 1 : 0]$。
2. 圆 $x^2 + y^2 = 1$ 齐次化为 $X^2 + Y^2 - Z^2 = 0$。置 $Z = 0$ 得 $X^2 + Y^2 = (X+iY)(X-iY) = 0$，故交于两个无穷远点：$[1 : i : 0]$ 和 $[1 : -i : 0]$。

在 $\mathbb{C}$ 上做线性射影变换 $U = X + iY,\; V = X - iY,\; Z = Z$，圆的方程 $X^2 + Y^2 - Z^2 = 0$ 直接变成 $UV - Z^2 = 0$，正是双曲线的方程！（在实数域 $\mathbb{R}$ 上看不到这点，因为 $i \notin \mathbb{R}$；但在复射影平面上，所有光滑二次曲线彼此都射影等价，全都是 $\mathbb{P}^1(\mathbb{C}) \cong S^2$！）

</details>

**4.** 使用 Jacobian 判据检查射影曲线 $C\colon X^3 + Y^3 + Z^3 = 0$（Fermat 三次曲线）在 $\mathbb{C}$ 上是否处处光滑。如果在有限域 $\mathbb{F}_3$ 上呢？

<details markdown="1"><summary>点击显示答案</summary>

对于齐次多项式 $F(X,Y,Z) = X^3 + Y^3 + Z^3$，Euler 恒等式 $X\partial_X F + Y\partial_Y F + Z\partial_Z F = 3F$ 表明在特征 $\neq 3$ 时，检查各仿射片光滑性等价于检查梯度 $(\partial_X F, \partial_Y F, \partial_Z F)$ 在 $\mathbb{P}^2$ 上无公共零点（即方程组只在 $(0,0,0)$ 有解）。

计算偏导数：

$$\frac{\partial F}{\partial X} = 3X^2, \qquad \frac{\partial F}{\partial Y} = 3Y^2, \qquad \frac{\partial F}{\partial Z} = 3Z^2.$$

- **在 $\mathbb{C}$ 上**（特征 $0$，$3 \neq 0$）：联立 $3X^2 = 3Y^2 = 3Z^2 = 0$ 唯一解为 $(X,Y,Z) = (0,0,0)$，不属于 $\mathbb{P}^2(\mathbb{C})$。因此 Fermat 三次曲线在 $\mathbb{C}$ 上**处处光滑**！（它其实也是一条亏格 $1$ 的椭圆曲线。）
- **在 $\mathbb{F}_3$ 上**（特征 $3$，$3 = 0$）：所有偏导数恒等于 $0$！而且 $X^3+Y^3+Z^3 = (X+Y+Z)^3$，它退化成了一条重数为 $3$ 的直线，**处处奇异**！（所以 $p=3$ 是它的坏约化素数。）

</details>

**5.** 检查曲线 $E\colon y^2 = x^3 - 3x + 2$ 是否光滑；如果存在奇点，判断它是节点还是尖点（提示：把方程因式分解，平移奇点到原点看最低次项）。

<details markdown="1"><summary>点击显示答案</summary>

令 $f(x,y) = y^2 - (x^3 - 3x + 2)$。求偏导数：

$$\partial_x f = -3x^2 + 3 = -3(x-1)(x+1) = 0 \implies x = \pm 1, \qquad \partial_y f = 2y = 0 \implies y = 0.$$

逐个代入 $f(x,y)$ 检查是否在曲线上：
- $(x,y) = (-1, 0)$：$f(-1,0) = 0 - (-1 + 3 + 2) = -4 \neq 0$（不在曲线上）；
- $(x,y) = (1, 0)$：$f(1,0) = 0 - (1 - 3 + 2) = 0$（在曲线上！）。

因此 $E$ **不光滑**，有唯一奇点 $P = (1, 0)$。

判断奇点类型：做坐标平移 $u = x - 1,\; v = y$。先把右侧因式分解：

$$x^3 - 3x + 2 = (x-1)^2(x+2) = u^2(u + 3) = 3u^2 + u^3.$$

于是曲线在奇点附近的方程为：

$$v^2 - 3u^2 - u^3 = 0.$$

最低次项（二次项）分解为 $v^2 - 3u^2 = (v - \sqrt{3}\,u)(v + \sqrt{3}\,u)$，给出**两条不同的实切线** $v = \pm\sqrt{3}\,u$！因此 $(1,0)$ 是一个**节点**（node）。

（验证：$x^3-3x+2$ 有重根 $x=1$，正好对应下一章判别式 $\Delta = -16(4(-3)^3 + 27\cdot 2^2) = -16(-108 + 108) = 0$！）

</details>

---

## 参考

- Shafarevich, *Basic Algebraic Geometry 1* (3rd ed.), Ch. 1, §1–4（仿射/射影簇、Hilbert 零点定理、光滑性与 Jacobian 判据）。
- Fulton, *Algebraic Curves*, Ch. 1–4（最友好的平面曲线、Zariski 拓扑、射影平面与奇点入门）。
- Hartshorne, *Algebraic Geometry*, Ch. I, §1–2, §5（经典簇标准表述与非奇异性）。
- Silverman, *The Arithmetic of Elliptic Curves* (2nd ed.), Ch. I, §1–2（面向算术几何的射影簇与光滑性复习）。
