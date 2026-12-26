# Lefschetz 不动点定理

> 路线图位置：拓扑学 第 4 章  
> 前置知识：[同调与上同调入门](./03-homology-and-cohomology.md)、线性代数（迹、特征值、短正合列/分块上三角矩阵、外幂 $\bigwedge^k A$）  
> 学习目标：掌握连续自映射 $f\colon X\to X$ 的 Lefschetz 数 $L(f)$ 定义；独立复述并验证 Hopf 迹公式的完整线性代数证明；理解 Lefschetz 不动点定理及其局部指标形式；亲手算出球面 $S^n$ 与环面 $T^2$（及 $T^n$）上映射的 Lefschetz 数并核对不动点；看懂把 $f$ 换成 Frobenius 映射 $\mathrm{Frob}_p^n$ 后，本定理如何直接化身为 Weil 猜想的拓扑原型。

---

## 1. 一句话总结

**把自映射 $f\colon X\to X$ 在各阶上同调 $H^k(X,\mathbb{Q})$ 上的迹按 $(-1)^k$ 交错相加得到 Lefschetz 数 $L(f)$；只要 $L(f)\neq 0$，$f$ 就必有不动点——而把 $f$ 换成有限域上的 Frobenius 映射，这正是代数几何用上同调“数出方程解个数”的总发动机。**

---

## 2. 从不动点直觉到 Lefschetz 数

### 2.1 不动点问题与特例

给定空间 $X$ 上的连续自映射 $f\colon X \to X$，如果存在 $x \in X$ 使得 $f(x) = x$，称 $x$ 为 $f$ 的**不动点**（fixed point）。

大家最熟悉的例子是 **Brouwer 不动点定理**：闭圆盘 $D^2$ 上的任何连续自映射必有不动点（搅拌一杯咖啡后，总有一颗分子停留在原来的位置）。另一方面，球面 $S^2$ 上的对径映射 $f(x) = -x$ 就没有不动点。有没有一个统一的代数“探测器”，只要算一个整数就能判定 $f$ 有没有不动点？

### 2.2 Lefschetz 数的定义

设 $X$ 是有限单纯复形（或紧致光滑流形），使其各阶有理上同调 $H^k(X,\mathbb{Q})$ 都是有限维向量空间且只有有限阶非零。连续自映射 $f\colon X \to X$ 诱导反向线性算子 $f^*\colon H^k(X,\mathbb{Q}) \to H^k(X,\mathbb{Q})$。定义 $f$ 的 **Lefschetz 数**（Lefschetz number）为：

$$\boxed{\;L(f) = \sum_{k \ge 0} (-1)^k \operatorname{Tr}\bigl(f^* \mid H^k(X,\mathbb{Q})\bigr)\;}$$

因为上同调拉回 $f^*$ 正是同调前推 $f_*\colon H_k(X,\mathbb{Q}) \to H_k(X,\mathbb{Q})$ 的对偶转置，而矩阵与其转置的迹严格相等（$\operatorname{Tr}(A^T) = \operatorname{Tr}(A)$），所以用同调或上同调算出的 Lefschetz 数完全一致：

$$L(f) = \sum_{k \ge 0} (-1)^k \operatorname{Tr}\bigl(f_* \mid H_k(X,\mathbb{Q})\bigr).$$

此外，由于同伦的映射诱导**完全相同**的 $f_*$（和 $f^*$），$L(f)$ 是一个**同伦不变量**——如果 $f$ 可以连续形变成 $g$，那么 $L(f) = L(g)$！

立刻检查一个最简单的特例——恒等映射 $f = \mathrm{id}_X$：每阶上的算子都是恒等矩阵，其迹等于维数 $b_k(X) = \dim_{\mathbb{Q}} H^k(X,\mathbb{Q})$，因此：

$$L(\mathrm{id}_X) = \sum_{k \ge 0} (-1)^k b_k(X) = \chi(X).$$

**Euler 示性数就是恒等映射的 Lefschetz 数！**

> **注记**：在整数系数下可以证明 $L(f)$ 总是整数（因为 $f_*$ 在自由商 $H_k(X,\mathbb{Z})/\text{torsion} \cong \mathbb{Z}^{b_k}$ 上的表示矩阵全由整数组成，迹必为整数）。

---

## 3. Hopf 迹公式的完整线性代数证明

为了证明 Lefschetz 不动点定理，核心引擎是一条异常干净的纯线性代数定理——**Hopf 迹公式**（Hopf trace formula）：在链复形层面“按单纯形逐个算交错迹”，等于在同调层面“按洞的维数算交错迹”。

### 3.1 短正合列上的迹可加性引理

**引理**：设 $0 \to U \xrightarrow{\iota} V \xrightarrow{\pi} W \to 0$ 是有限维向量空间的短正合列（即 $\iota$ 单射、$\pi$ 满射、$\operatorname{im}\iota = \ker\pi$），且线性算子 $A\colon U\to U$、$B\colon V\to V$、$C\colon W\to W$ 使下图交换（即 $B\iota = \iota A$ 且 $C\pi = \pi B$）：
- 则必有 $\operatorname{Tr}(B) = \operatorname{Tr}(A) + \operatorname{Tr}(C)$。

**证明**：选取 $U$ 的一组基 $\{u_1,\dots,u_r\}$，把它通过 $\iota$ 送到 $V$ 中（记作 $e_i = \iota(u_i)$），再补全成 $V$ 的一组基 $\{e_1,\dots,e_r, e_{r+1},\dots,e_n\}$。因为 $\ker\pi = \operatorname{im}\iota$，像集 $\{\pi(e_{r+1}),\dots,\pi(e_n)\}$ 恰好构成 $W$ 的一组基。

在这组适应基下写出 $B$ 的矩阵：
- 前 $r$ 列满足 $B e_i = B\iota(u_i) = \iota(A u_i) \in \operatorname{im}\iota$，所以左下角 $(n-r)\times r$ 块全是 $0$，左上角 $r\times r$ 块正好是 $A$ 的矩阵；
- 后 $n-r$ 列在模去 $\operatorname{im}\iota$（即施加 $\pi$）后满足 $\pi(B e_j) = C\pi(e_j)$，所以右下角 $(n-r)\times (n-r)$ 块正好是 $C$ 的矩阵。

因此 $B$ 呈块上三角形式：

$$[B] = \begin{pmatrix} [A] & * \\ 0 & [C] \end{pmatrix}.$$

迹只取决于主对角元之和，立得 $\operatorname{Tr}(B) = \operatorname{Tr}(A) + \operatorname{Tr}(C)$。$\square$

### 3.2 Hopf 迹公式的证明

**定理（Hopf 迹公式）**：设

$$0 \longrightarrow C_N \xrightarrow{\;\partial_N\;} C_{N-1} \xrightarrow{\;\partial_{N-1}\;} \cdots \xrightarrow{\;\partial_1\;} C_0 \longrightarrow 0$$

是有限维 $\mathbb{Q}$-向量空间的链复形，$f_\# = (f_k)_{k=0}^N$ 是一个**链映射**（即对每个 $k$ 都有 $\partial_k f_k = f_{k-1} \partial_k$）。记 $f_*$ 为它在同调空间 $H_k = Z_k / B_k$ 上诱导的线性映射（其中 $Z_k = \ker\partial_k$，$B_k = \operatorname{im}\partial_{k+1}$）。则：

$$\boxed{\;\sum_{k=0}^N (-1)^k \operatorname{Tr}(f_k \mid C_k) = \sum_{k=0}^N (-1)^k \operatorname{Tr}(f_* \mid H_k)\;}$$

**证明**：先确认 $f_k$ 确实把 $Z_k$ 映入 $Z_k$、把 $B_k$ 映入 $B_k$：
- 若 $z \in Z_k$，则 $\partial_k(f_k(z)) = f_{k-1}(\partial_k z) = 0$，故 $f_k(z) \in Z_k$；
- 若 $b = \partial_{k+1} c \in B_k$，则 $f_k(b) = f_k(\partial_{k+1} c) = \partial_{k+1}(f_{k+1} c) \in B_k$。

于是在每个度数 $k$（约定 $B_{-1} = B_N = 0$）上，都有两条自带交换线性算子的短正合列：

$$0 \longrightarrow Z_k \hookrightarrow C_k \xrightarrow{\;\partial_k\;} B_{k-1} \longrightarrow 0,$$

$$0 \longrightarrow B_k \hookrightarrow Z_k \twoheadrightarrow H_k \longrightarrow 0.$$

对两条短正合列分别应用上述引理：

$$\operatorname{Tr}(f_k \mid C_k) = \operatorname{Tr}(f_k \mid Z_k) + \operatorname{Tr}(f_{k-1} \mid B_{k-1}),$$

$$\operatorname{Tr}(f_k \mid Z_k) = \operatorname{Tr}(f_k \mid B_k) + \operatorname{Tr}(f_* \mid H_k).$$

把第二式代入第一式：

$$\operatorname{Tr}(f_k \mid C_k) = \operatorname{Tr}(f_* \mid H_k) + \operatorname{Tr}(f_k \mid B_k) + \operatorname{Tr}(f_{k-1} \mid B_{k-1}).$$

两边乘以 $(-1)^k$ 并从 $k=0$ 到 $N$ 求和。观察 $B$ 的贡献：

$$\sum_{k=0}^N (-1)^k \Bigl(\operatorname{Tr}(f_k \mid B_k) + \operatorname{Tr}(f_{k-1} \mid B_{k-1})\Bigr) = \sum_{k=0}^N (-1)^k \operatorname{Tr}(f_k \mid B_k) - \sum_{j=-1}^{N-1} (-1)^j \operatorname{Tr}(f_j \mid B_j).$$

所有中间项（$k = 0, \dots, N-1$）成对抵消！剩下的边界项是 $(-1)^N \operatorname{Tr}(f_N \mid B_N)$ 与 $-(-1)^{-1}\operatorname{Tr}(f_{-1}\mid B_{-1})$，因为 $B_N = B_{-1} = 0$ 而全为零！最终得到：

$$\sum_{k=0}^N (-1)^k \operatorname{Tr}(f_k \mid C_k) = \sum_{k=0}^N (-1)^k \operatorname{Tr}(f_* \mid H_k). \quad \square$$

> **提示**：把 $f_k$ 全取为恒等映射 $\mathrm{id}_{C_k}$，Hopf 迹公式就退化为上一章的 Euler–Poincaré 公式 $\sum (-1)^k \dim C_k = \sum (-1)^k b_k$！

### 3.3 从 Hopf 迹公式到不动点存在性（直觉与机制）

假定紧致复形 $X$ 上的连续自映射 $f\colon X \to X$ **没有不动点**。因为 $X$ 紧致，连续函数 $x \mapsto d(x, f(x))$ 必取得严格正的最小值 $\varepsilon \gt 0$。

对 $X$ 做足够细的重心细分（使每个单纯形直径 $\lt \varepsilon/3$），然后用**单纯逼近定理**找一个与 $f$ 同伦的单纯链映射 $g_\#\colon C_\bullet \to C_\bullet$。由于每个单纯形 $\sigma$ 与它的像 $f(\sigma)$ 距离都超过 $\varepsilon/3$，单纯逼近 $g(\sigma)$ 不可能与 $\sigma$ 相交！

在以单纯形为基的矩阵 $[g_k]$ 中，对角元恰好衡量“$\sigma$ 映到 $\pm \sigma$ 的系数”。既然没有任何单纯形映到自己，**每一阶链映射矩阵的对角元全都是 $0$**！从而 $\operatorname{Tr}(g_k \mid C_k) = 0$ 对所有 $k$ 成立。代入 Hopf 迹公式与同伦不变性：

$$L(f) = L(g) = \sum_{k=0}^N (-1)^k \operatorname{Tr}(g_k \mid C_k) = 0!$$

取逆否命题，就得到了拓扑学最璀璨的定理之一。

---

## 4. Lefschetz 不动点定理与局部指数

### 4.1 主定理与两大经典推论

**定理（Lefschetz 不动点定理）**：设 $X$ 是有限单纯复形（或紧致光滑流形），$f\colon X \to X$ 是连续映射。如果 $L(f) \neq 0$，则 $f$ 至少有一个不动点。

两个立竿见影的推论：
1. **Brouwer 不动点定理**：闭球 $D^n$ 可缩到一点，所以 $b_0 = 1$、其余 $b_k = 0$。任何连续映射 $f\colon D^n \to D^n$ 在 $H^0(D^n,\mathbb{Q}) \cong \mathbb{Q}$ 上必为恒等（常数函数 $1$ 拉回仍是 $1$），故 $L(f) = 1 \neq 0$，必有不动点！
2. **毛球定理**（Hairy Ball Theorem）：偶数维球面 $S^{2m}$ 上不存在处处非零的连续切向量场。反证：若存在向量场 $V$，将其单位化后沿着球面大圆推演一小段角度得映射 $f(x) = \cos\epsilon\cdot x + \sin\epsilon\cdot V(x)$（$0 \lt \epsilon \lt \pi$）。它显然无不动点，但把 $\epsilon \to 0$ 就连续同伦于 $\mathrm{id}_{S^{2m}}$，于是 $L(f) = L(\mathrm{id}_{S^{2m}}) = \chi(S^{2m}) = 1 + (-1)^{2m} = 2 \neq 0$，矛盾！

### 4.2 加强版：Lefschetz–Hopf 局部指标公式

不仅能判断“有没有不动点”，当 $X$ 是紧致无边光滑流形、且每个不动点都是**横截的**（transverse / non-degenerate，即在不动点 $x$ 处的切映射满足 $\det(I - \mathrm{d}f_x) \neq 0$，几何上说 $f$ 的图像与对角线 $\Delta \subset X\times X$ 横截相交）时，不动点一定是孤立有限个，而且 Lefschetz 数恰好等于所有不动点的**局部不动点指标**之和：

$$\boxed{\;L(f) = \sum_{f(x)=x} \operatorname{ind}(f, x), \qquad \operatorname{ind}(f, x) = \operatorname{sgn}\det(I - \mathrm{d}f_x) \in \{+1, -1\}\;}$$

> **重要**：仔细看这个符号 $\operatorname{sgn}\det(I - \mathrm{d}f_x)$！在实拓扑中，不同不动点可能贡献 $+1$ 或 $-1$，彼此抵消后 $L(f)$ 未必等于不动点总数。但是设想一下：**如果存在一种“奇妙的映射”，它在每个不动点处的微分 $\mathrm{d}f_x$ 都等于 $0$**，那么每个不动点的指标就恒等于 $\operatorname{sgn}\det(I - 0) = +1$！于是 $L(f)$ 就会**严格等于不动点的精确个数**！这正是第 6 节 Frobenius 映射的绝妙之处！

---

## 5. 经典算例：$S^n$ 与环面 $T^2$

### 5.1 算例一：球面 $S^n$ 上映射度为 $d$ 的自映射

$S^n$（$n \ge 1$）的非零有理上同调只有 $H^0 \cong \mathbb{Q}$ 和 $H^n \cong \mathbb{Q}$。设连续自映射 $f\colon S^n \to S^n$ 的**映射度**（degree）为 $d \in \mathbb{Z}$（即 $f^*$ 在 $H^n$ 上表现为乘以 $d$；在 $H^0$ 上恒为乘以 $1$）。立刻得到：

$$L(f) = 1 + (-1)^n d.$$

逐个检验：
- **常值映射**（$d = 0$）：$L(f) = 1 \neq 0$，确实有唯一不动点。
- **恒等映射**（$d = 1$）：$L(\mathrm{id}) = 1 + (-1)^n = \chi(S^n)$（偶数维为 $2$，奇数维为 $0$）。
- **对径映射** $x \mapsto -x$：每个坐标翻号一次，共翻 $n+1$ 次，行列式 $(-1)^{n+1}$，故 $d = (-1)^{n+1}$。代入得：

$$L(f) = 1 + (-1)^n (-1)^{n+1} = 1 + (-1)^{2n+1} = 1 - 1 = 0,$$

与对径映射毫无不动点完美吻合！
- **复射影空间提示**（对照）：在复平面 $S^2 \cong \mathbb{P}^1(\mathbb{C})$ 上，多项式/幂映射 $z \mapsto z^d$（$d \ge 2$）的度数为 $d$，故 $L(f) = 1 + d$。检查不动点方程 $z^d = z$：在 $\mathbb{C}$ 中有 $0$ 以及 $d-1$ 个单位根（共 $d$ 个），再加上无穷远点 $\infty$，**恰好 $d+1$ 个不动点**！而且在 $z=0$ 处导数为 $0$，在每个单位根 $\zeta$ 处 $f'(\zeta) = d\zeta^{d-1} = d \gt 1$，由于是全纯映射，实微分的行列式是 $\lvert 1 - f'(z)\rvert^2 \gt 0$，**每一个不动点的指标都是 $+1$**，总和恰为 $1 + d$！

### 5.2 算例二：环面 $T^2$ 上的整数线性自映射

把环面写成商群 $T^2 = \mathbb{R}^2 / \mathbb{Z}^2$。任意 $2\times 2$ 整数矩阵 $A \in M_2(\mathbb{Z})$ 都保持格子 $\mathbb{Z}^2$ 不变（$A(\mathbb{Z}^2) \subseteq \mathbb{Z}^2$），因此诱导一个光滑自映射

$$f_A\colon T^2 \to T^2, \qquad x + \mathbb{Z}^2 \mapsto Ax + \mathbb{Z}^2.$$

我们用**上同调与外代数**完整算出 $L(f_A)$：
- $H^0(T^2, \mathbb{Q}) \cong \mathbb{Q}$：$f_A^*$ 作用为标量 $1$，迹为 $1$；
- $H^1(T^2, \mathbb{Q}) \cong \mathbb{Q}^2$（由 $1$-形式 $\mathrm{d}x_1, \mathrm{d}x_2$ 的类张成）：拉回 $f_A^*$ 作用矩阵为 $A^T$，迹为 $\operatorname{Tr}(A^T) = \operatorname{Tr}(A)$；
- $H^2(T^2, \mathbb{Q}) \cong \bigwedge^2 H^1(T^2, \mathbb{Q}) \cong \mathbb{Q}$（由 $\mathrm{d}x_1 \wedge \mathrm{d}x_2$ 的类张成）：因为 $f_A^*(\mathrm{d}x_1 \wedge \mathrm{d}x_2) = f_A^*\mathrm{d}x_1 \wedge f_A^*\mathrm{d}x_2 = \det(A)\,(\mathrm{d}x_1 \wedge \mathrm{d}x_2)$，迹为 $\det(A)$！

交错相加，立刻得到极其优美的公式：

$$L(f_A) = 1 - \operatorname{Tr}(A) + \det(A) = \det(I - A).$$

直接用特征值 $\lambda_1, \lambda_2$ 核对：$\operatorname{Tr}(A) = \lambda_1 + \lambda_2$，$\det(A) = \lambda_1\lambda_2$，故 $(1-\lambda_1)(1-\lambda_2) = 1 - (\lambda_1+\lambda_2) + \lambda_1\lambda_2 = \det(I-A)$！

更一般地，对于 **$n$ 维环面** $T^n = \mathbb{R}^n/\mathbb{Z}^n$ 和 $A \in M_n(\mathbb{Z})$，由于 $H^k(T^n,\mathbb{Q}) \cong \bigwedge^k H^1(T^n,\mathbb{Q})$，特征值在 $k$ 阶外幂上就是所有 $k$ 个特征值的乘积 $\lambda_{i_1}\cdots\lambda_{i_k}$，于是：

$$\boxed{\;L(f_A) = \sum_{k=0}^n (-1)^k \operatorname{Tr}\!\left(\bigwedge\nolimits^{\!k} A\right) = \prod_{i=1}^n (1 - \lambda_i) = \det(I - A)\;}$$

让我们**亲手核对两个具体的 $T^2$ 算例**：

1. **Arnold 猫映射**：取 $A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$。$\operatorname{Tr}(A)=3$，$\det(A)=1$，所以

$$L(f_A) = 1 - 3 + 1 = -1 = \det\begin{pmatrix} -1 & -1 \\ -1 & 0 \end{pmatrix}.$$

直接解不动点方程 $(A - I)x \in \mathbb{Z}^2$：

$$\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = \begin{pmatrix} m \\ n \end{pmatrix} \in \mathbb{Z}^2 \implies x_1 = n \in \mathbb{Z},\quad x_2 = m - n \in \mathbb{Z}.$$

在 $[0,1)^2$ 内只有**唯一不动点** $(0,0)$！而在它处微分 $\mathrm{d}f_A = A$，局部指标为 $\operatorname{sgn}\det(I - A) = \operatorname{sgn}(-1) = -1$。总和 $= -1 = L(f_A)$！

2. **对角膨胀映射**：取 $A = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix}$。$\operatorname{Tr}(A)=5$，$\det(A)=6$，所以

$$L(f_A) = 1 - 5 + 6 = 2 = \det\begin{pmatrix} -1 & 0 \\ 0 & -2 \end{pmatrix}.$$

直接解不动点方程：
   - $2x_1 \equiv x_1 \pmod{1} \implies x_1 \in \mathbb{Z} \implies x_1 = 0$；
   - $3x_2 \equiv x_2 \pmod{1} \implies 2x_2 \in \mathbb{Z} \implies x_2 \in \{0, 1/2\}$。
   在 $[0,1)^2$ 内恰好有 **$2$ 个不动点**：$(0,0)$ 和 $(0, 1/2)$！每个点的指标都是 $\operatorname{sgn}\det(I - A) = \operatorname{sgn}((-1)(-2)) = +1$。总和 $= 1 + 1 = 2 = L(f_A)$！

（注意第二个例子：所有特征值都满足 $\lvert\lambda_i\rvert \gt 1$ 时，$L(f_A) = \prod (1 - \lambda_i)$ 的绝对值就严格等于不动点数 $\lvert\det(I - A)\rvert$，这简直和后面数有限域点一模一样！）

---

## 6. 算术几何大预告：从 $f$ 到 Frobenius

现在把本书第 1–4 章的所有线索拧成一股绳——这就是通往 John Baez *Post-Millennium Problem 1* 与 Weil 猜想的“惊天一跃”！

设 $X$ 是由整系数多项式定义的几何形状（光滑射影代数簇），$p$ 是一个好素数。把系数模 $p$ 约化后得到有限域 $\mathbb{F}_p$ 上的簇。在它的代数闭包 $\overline{\mathbb{F}}_p$ 上，存在一个特征 $p$ 特有的神奇自映射——**Frobenius 映射**：

$$\mathrm{Frob}_p\colon (x_1, x_2, \dots, x_N) \longmapsto (x_1^p, x_2^p, \dots, x_N^p).$$

（因为在特征 $p$ 下 $(a+b)^p = a^p + b^p$，整系数多项式方程组的解经过 $p$ 次幂后依然是解！）

把 Frobenius 迭代 $n$ 次得到 $\mathrm{Frob}_p^n(x_i) = x_i^{p^n}$。**什么时候一个点 $x \in X(\overline{\mathbb{F}}_p)$ 是 $\mathrm{Frob}_p^n$ 的不动点？**

$$x_i^{p^n} = x_i \quad \Longleftrightarrow \quad x_i \in \mathbb{F}_{p^n} \quad \Longleftrightarrow \quad x \in X(\mathbb{F}_{p^n})!$$

换言之：**代数方程在有限域 $\mathbb{F}_{p^n}$ 里的解的个数 $\#X(\mathbb{F}_{p^n})$，恰好就是 Frobenius 映射 $\mathrm{Frob}_p^n$ 的不动点个数！**

而且，由于特征 $p$ 下导数满足 $\frac{\mathrm{d}}{\mathrm{d}x}(x^{p^n}) = p^n x^{p^n - 1} = 0$，Frobenius 映射的切微分处处是零：$\mathrm{d}(\mathrm{Frob}_p^n)_x = 0$！于是每一个不动点处的指标全部强制为

$$\operatorname{ind}(\mathrm{Frob}_p^n, x) = \operatorname{sgn}\det(I - 0) = +1!$$

Grothendieck 与他的学派意识到：**只要能为有限域上的代数簇造出一套满足 Lefschetz 迹公式的“好上同调” $H^k_{\text{ét}}(X_{\overline{\mathbb{F}}_p}, \mathbb{Q}_\ell)$**（$\ell$-进平展上同调），那么不动点公式就会直接给出精确的点计数公式：

$$\boxed{\;\#X(\mathbb{F}_{p^n}) = \sum_{k=0}^{2\dim X} (-1)^k \operatorname{Tr}\!\left(\mathrm{Frob}_p^n \;\middle|\; H^k_{\text{ét}}(X_{\overline{\mathbb{F}}_p}, \mathbb{Q}_\ell)\right)\;}$$

先用两个最熟的例子（复数 Betti 数见上一章）抢先预览一下它的威力：

| 代数簇 $X$ | 复拓扑原型与 Betti 数 | $\mathrm{Frob}_p^n$ 在各阶 $H^k$ 上的特征值 | Lefschetz 迹公式算出的 $\#X(\mathbb{F}_{p^n})$ |
| --- | --- | --- | --- |
| 射影直线 $\mathbb{P}^1$ | $S^2$：$(b_0, b_1, b_2) = (1, 0, 1)$ | $H^0$: $1$；$H^2$: $p^n$ | $1 - 0 + p^n = p^n + 1$ |
| 椭圆曲线 $E$ | $T^2$：$(b_0, b_1, b_2) = (1, 2, 1)$ | $H^0$: $1$；$H^1$: $\alpha_p^n, \beta_p^n$；$H^2$: $p^n$ | $1 - (\alpha_p^n + \beta_p^n) + p^n$ |

看第二行！对于 $n=1$，把 $\alpha_p + \beta_p$ 记为 $a_p$，就是数论中最著名的公式 $\#E(\mathbb{F}_p) = p + 1 - a_p$；而“有限域黎曼猜想”（Deligne 证明的 Weil 猜想）说 $\lvert\alpha_p\rvert = \lvert\beta_p\rvert = \sqrt{p}$，立刻推得 Hasse 界 $\lvert a_p \rvert \le 2\sqrt{p}$！

这正是[代数几何书：Weil 猜想](../../algebraic-geometry/docs/05-weil-conjectures.md)与[Weil 上同调与 $\ell$-进平展上同调](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)将要全面展开的壮丽图景。

---

## 7. 小结

- 连续自映射 $f\colon X\to X$ 的 Lefschetz 数定义为 $L(f) = \sum (-1)^k \operatorname{Tr}(f^*\mid H^k(X,\mathbb{Q}))$，它与同调迹相等、是同伦不变量，且特例 $L(\mathrm{id}_X) = \chi(X)$。
- Hopf 迹公式通过链复形的两条短正合列与分块上三角矩阵的迹可加性严格证明：$\sum (-1)^k \operatorname{Tr}(f_k \mid C_k) = \sum (-1)^k \operatorname{Tr}(f_* \mid H_k)$。
- **Lefschetz 不动点定理**：$L(f) \neq 0 \implies f$ 至少有一个不动点；它立即推出 Brouwer 不动点定理和毛球定理；对于横截不动点，$L(f) = \sum \operatorname{sgn}\det(I - \mathrm{d}f_x)$。
- 经典算例：球面 $S^n$ 上度数 $d$ 映射满足 $L(f) = 1 + (-1)^n d$；环面 $T^n = \mathbb{R}^n/\mathbb{Z}^n$ 上矩阵 $A \in M_n(\mathbb{Z})$ 诱导的自映射满足 $L(f_A) = \sum (-1)^k \operatorname{Tr}(\bigwedge^k A) = \det(I - A)$。
- 把 $f$ 换成特征 $p$ 的 Frobenius 映射 $\mathrm{Frob}_p^n$，由于其不动点就是 $X(\mathbb{F}_{p^n})$ 且微分处处为零（每个指标都是 $+1$），Lefschetz 迹公式直接化身为 Weil 猜想的精确点计数公式。

---

## 自检问题

**1.** 设 $X = \Sigma_g$ 是亏格 $g \ge 2$ 的闭可定向曲面。能否在 $\Sigma_g$ 上找到一个与恒等映射同伦但**没有不动点**的自映射（即是否存在处处非零切向量场）？如果是 $T^2$（$g=1$）呢？

<details markdown="1"><summary>点击显示答案</summary>

对于 $\Sigma_g$（$g \ge 2$），若 $f$ 与 $\mathrm{id}$ 同伦，则

$$L(f) = L(\mathrm{id}) = \chi(\Sigma_g) = 2 - 2g \le -2 \neq 0.$$

由 Lefschetz 不动点定理，$f$ 必然至少有一个不动点！因此 $\Sigma_g$（$g \ge 2$）上不存在处处非零连续切向量场。

但对于环面 $T^2 = \mathbb{R}^2/\mathbb{Z}^2$（$g = 1$），$\chi(T^2) = 0$。确实可以找到与 $\mathrm{id}$ 同伦且无不动点的映射：例如平移 $f(x,y) = (x + 1/2, y) \pmod{\mathbb{Z}^2}$（沿常值切向量场 $(1,0)$ 流动即可与 $\mathrm{id}$ 同伦，显然无不动点）。这说明 $L(f) = 0$ 时不能断定一定有不动点，只是不保证有不动点。

</details>

**2.** 在证明 Hopf 迹公式时，假设有 3 项链复形 $0 \to C_2 \xrightarrow{\partial_2} C_1 \xrightarrow{\partial_1} C_0 \to 0$，具体取 $C_2=\mathbb{Q}^2, C_1=\mathbb{Q}^3, C_0=\mathbb{Q}^2$，边界矩阵为

$$\partial_2 = \begin{pmatrix} 1 & 0 \\ 0 & 0 \\ 0 & 0 \end{pmatrix}, \qquad \partial_1 = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \end{pmatrix}.$$

先验证 $\partial_1\partial_2=0$，再取链映射 $f_2 = \mathrm{diag}(2, 3)$，$f_1 = \mathrm{diag}(2, 5, 7)$，$f_0 = \mathrm{diag}(5, 11)$，验证它是链映射并左右两边分别算出交错迹进行核对。

<details markdown="1"><summary>点击显示答案</summary>

1. 验证 $\partial_1 \partial_2$：第 1 行第 1 列为 $0\cdot 1 + 1\cdot 0 + 0\cdot 0 = 0$，其余元素全为 $0$，故 $\partial_1\partial_2 = 0$。
2. 验证链映射条件：
   - $\partial_2 f_2$ 把 $(1,0)^T \mapsto 2 e_1$，$(0,1)^T \mapsto 0$；$f_1 \partial_2$ 把 $(1,0)^T \mapsto f_1(e_1) = 2 e_1$，$(0,1)^T \mapsto 0$。相等！
   - $\partial_1 f_1$ 把 $e_1\mapsto 0, e_2\mapsto 5 u_1, e_3\mapsto 0$；$f_0 \partial_1$ 把 $e_1\mapsto 0, e_2\mapsto f_0(u_1) = 5 u_1, e_3\mapsto 0$。相等！
3. **左边（链层交错迹）**：

$$\operatorname{Tr}(f_0) - \operatorname{Tr}(f_1) + \operatorname{Tr}(f_2) = (5+11) - (2+5+7) + (2+3) = 16 - 14 + 5 = 7.$$

4. **右边（同调层交错迹）**：
   - $H_2 = \ker\partial_2 = \mathrm{span}\{e_2^{(2)}\}$，特征值 $3 \implies \operatorname{Tr}(f_* \mid H_2) = 3$；
   - $H_1 = \ker\partial_1 / \operatorname{im}\partial_2 = \mathrm{span}\{e_1, e_3\} / \mathrm{span}\{e_1\} \cong \mathrm{span}\{[e_3]\}$，特征值 $7 \implies \operatorname{Tr}(f_* \mid H_1) = 7$；
   - $H_0 = C_0 / \operatorname{im}\partial_1 = \mathrm{span}\{u_1, u_2\} / \mathrm{span}\{u_1\} \cong \mathrm{span}\{[u_2]\}$，特征值 $11 \implies \operatorname{Tr}(f_* \mid H_0) = 11$。
   交错迹为 $11 - 7 + 3 = 7$！

两边严格相等，且可清晰看见：被杀死的 $B_0$（特征值 $5$）和 $B_1$（特征值 $2$）各自在相邻两项里正负精确抵消！

</details>

**3.** 设 $A = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} \in M_2(\mathbb{Z})$。算出 $f_A\colon T^2 \to T^2$ 的 Lefschetz 数 $L(f_A)$，并求出它在 $T^2 = \mathbb{R}^2/\mathbb{Z}^2$ 中的全部不动点集合。这个结果与 Lefschetz–Hopf 局部指标公式矛盾吗？

<details markdown="1"><summary>点击显示答案</summary>

计算 Lefschetz 数：$\operatorname{Tr}(A) = 2$，$\det(A) = 1$，故

$$L(f_A) = 1 - 2 + 1 = 0 = \det(I - A).$$

求不动点方程 $(A - I)x \in \mathbb{Z}^2$：

$$\begin{pmatrix} 0 & 2 \\ 0 & 0 \end{pmatrix}\begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = \begin{pmatrix} 2x_2 \\ 0 \end{pmatrix} \in \mathbb{Z}^2 \iff x_2 \in \left\{0, \tfrac{1}{2}\right\},\; x_1 \in \mathbb{R}/\mathbb{Z}.$$

不动点集合是**两条无穷多个点的圆周** $\{x_2 = 0\} \cup \{x_2 = 1/2\}$！

这与 Lefschetz–Hopf 局部指标公式**毫不矛盾**：因为该公式明确要求不动点是**横截的**（$\det(I - \mathrm{d}f_x) \neq 0$），而这里 $\det(I - A) = 0$，不动点完全退化、不孤立。这也印证了“$L(f)=0$”时不仅可能无不动点，还可能有一大族退化不动点。

</details>

**4.** 在三维环面 $T^3 = \mathbb{R}^3/\mathbb{Z}^3$ 上取整数矩阵 $A = \begin{pmatrix} 0 & 0 & -1 \\ 1 & 0 & 0 \\ 0 & 1 & 2 \end{pmatrix}$。直接用特征多项式计算 $L(f_A)$，并验证 $\sum_{k=0}^3 (-1)^k \operatorname{Tr}(\bigwedge^k A)$ 的每一项。

<details markdown="1"><summary>点击显示答案</summary>

求 $A$ 的特征多项式 $p(t) = \det(tI - A)$：

$$p(t) = \det\begin{pmatrix} t & 0 & 1 \\ -1 & t & 0 \\ 0 & -1 & t-2 \end{pmatrix} = t\cdot t(t-2) + 1\cdot (-1)(-1) = t^3 - 2t^2 + 1.$$

于是 $L(f_A) = \det(I - A) = p(1) = 1 - 2 + 1 = 0$。

逐项核对 $\operatorname{Tr}(\bigwedge^k A)$：
- $k=0$：$\operatorname{Tr}(\bigwedge^0 A) = 1$；
- $k=1$：$\operatorname{Tr}(A) = 0 + 0 + 2 = 2$；
- $k=2$：三个 $2\times 2$ 主子式之和：

$$\det\begin{pmatrix}0&0\\1&0\end{pmatrix} + \det\begin{pmatrix}0&-1\\0&2\end{pmatrix} + \det\begin{pmatrix}0&0\\1&2\end{pmatrix} = 0 + 0 + 0 = 0;$$

- $k=3$：$\det(A) = -p(0) = -1$。

交错和为 $1 - 2 + 0 - (-1) = 0$，分毫不差！

</details>

**5.** 设 $E$ 是定义在 $\mathbb{Q}$ 上的椭圆曲线，约化到好素数 $p$ 后，已知它在 $\mathbb{F}_p$ 上有 $p + 1 - a_p$ 个点。若 $\mathrm{Frob}_p$ 在 $H^1_{\text{ét}}(E_{\overline{\mathbb{F}}_p}, \mathbb{Q}_\ell)$（2 维）上的两个特征值是 $\alpha, \beta$（满足 $\alpha+\beta = a_p$，$\alpha\beta = p$），用 Lefschetz 迹公式推出 $\#E(\mathbb{F}_{p^2})$ 关于 $p$ 和 $a_p$ 的显式表达式！

<details markdown="1"><summary>点击显示答案</summary>

对于椭圆曲线 $E$（维度 $1$，拓扑原型 $T^2$），各阶上同调上 $\mathrm{Frob}_p^n$ 的特征值为：$H^0$ 上是 $1$，$H^1$ 上是 $\alpha^n, \beta^n$，$H^2$ 上是 $p^n$。

代入 $n=2$ 的 Lefschetz 迹公式：

$$\#E(\mathbb{F}_{p^2}) = 1 - (\alpha^2 + \beta^2) + p^2.$$

利用恒等式 $\alpha^2 + \beta^2 = (\alpha + \beta)^2 - 2\alpha\beta = a_p^2 - 2p$，立得：

$$\#E(\mathbb{F}_{p^2}) = p^2 + 1 - (a_p^2 - 2p) = (p + 1)^2 - a_p^2!$$

这是一个惊人的“免费推论”：只要知道 $E(\mathbb{F}_p)$ 的点数，就能一口气算出 $E(\mathbb{F}_{p^2})$（乃至所有 $E(\mathbb{F}_{p^n})$！）的点数。你可以用 $E\colon y^2 = x^3 - x$ 在 $p=5$ 处验证：$\mathbb{F}_5$ 上有 8 个点（含无穷远点），故 $a_5 = 5+1-8 = -2$，公式预言 $\#E(\mathbb{F}_{25}) = 6^2 - (-2)^2 = 32$！

</details>

---

## 参考

- Hatcher, *Algebraic Topology*, Ch. 2, §2C（Lefschetz 不动点定理与 Hopf 迹公式的完整证明）。
- Guillemin & Pollack, *Differential Topology*, Ch. 3, §4（横截不动点与局部指标 $\operatorname{sgn}\det(I-\mathrm{d}f_x)$）。
- Bredon, *Topology and Geometry*, Ch. IV, §23（Lefschetz–Hopf 定理）。
- Silverman, *The Arithmetic of Elliptic Curves* (2nd ed.), Ch. V, §2（椭圆曲线 Frobenius 映射与点计数公式预览）。
