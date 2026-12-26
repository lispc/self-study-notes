# 群、商群与群作用

> **路线图位置**：抽象代数 · 第 1 章（第一部分：群、环、域）
> **前置知识**：集合与映射（单射、满射、双射）、等价关系、整数整除与模运算、矩阵乘法与行列式
> **学习目标**：理解"群即对称性的代数抽象"；熟练掌握 $\mathbb{Z}/n\mathbb{Z}$、$(\mathbb{Z}/p\mathbb{Z})^\times$、$S_n$、$\mathrm{GL}_n(F)$ 与 $\mathrm{SL}_n(F)$ 等核心群例；能完整证明 Lagrange 定理、第一同构定理与轨道-稳定化子定理，并学会用共轭类分解有限群。

---

## 1. 一句话总结

**群就是把"可逆且可复合的对称变换"剥离出具体几何背景后得到的代数结构；商群用来"折叠"掉无关紧要的子对称性，而群作用则让抽象的群重新落回到具体对象上并帮我们精确计数。**

---

## 2. 从对称性出发：群公理

在工程与物理中，对称性无处不在：正方形的旋转与翻转、三维空间的刚体转动、线性方程组解空间的可逆线性变换、甚至复平面上 $n$ 次单位根的乘法。它们表面迥异，却共享三条核心规则：

1. 先做一次对称变换，再做一次，结果仍是对称变换（**封闭性**与**结合律**）；
2. "什么也不做"本身是一种对称变换（**单位元**）；
3. 每一次对称变换都能"撤销"回到原状（**逆元**）。

**定义（群）**　设 $G$ 是一个非空集合，配备一个二元运算 $G \times G \to G$，记 $(a,b) \mapsto ab$。如果满足以下三条公理，则称 $(G, \cdot)$ 为一个**群**（group）：

- **结合律**：对所有 $a,b,c \in G$，有 $(ab)c = a(bc)$；
- **单位元**：存在 $e \in G$，使得对所有 $a \in G$，有 $ea = ae = a$；
- **逆元**：对每个 $a \in G$，存在 $b \in G$，使得 $ab = ba = e$。

若运算还满足**交换律**（对所有 $a,b \in G$ 有 $ab = ba$），则称 $G$ 为**交换群**或**阿贝尔群**（abelian group）；此时运算常写作加法 $+$，单位元写作 $0$，逆元写作 $-a$。集合 $G$ 的元素个数称为群的**阶**（order），记作 $\lvert G \rvert$；元素个数有限称为**有限群**，否则称为**无限群**。

> **为什么没有把"封闭性"单列？** 因为把运算写成映射 $G \times G \to G$ 时，封闭性已经包含在定义里了。但在验证一个子集是否构成子群时，封闭性仍需显式检查。

### 群公理的三个直接推论

从三条公理可以立即推出我们熟悉的运算规则（证明极短，但值得亲手走一遍）：

1. **单位元唯一**：若 $e, e'$ 都是单位元，则 $e = ee' = e'$。
2. **逆元唯一**：若 $b, c$ 都是 $a$ 的逆元，则 $b = be = b(ac) = (ba)c = ec = c$。于是可将 $a$ 的唯一逆元记作 $a^{-1}$。
3. **消去律与穿脱袜子律**：若 $ab = ac$，左乘 $a^{-1}$ 得 $b = c$（右消去同理）。此外，$(ab)^{-1} = b^{-1}a^{-1}$，因为 $(ab)(b^{-1}a^{-1}) = a(bb^{-1})a^{-1} = aa^{-1} = e$，反方向同理。

最能体现"群 = 对称性"的原型是任意集合 $X$ 的所有双射构成的**对称群** $\operatorname{Sym}(X)$，运算为映射复合 $(f \circ g)(x) = f(g(x))$，单位元为恒等映射 $\mathrm{id}_X$，逆元为反函数 $f^{-1}$。后续我们会看到，**每一个群**都可以看作某个集合上的对称群的子群（Cayley 定理）。

---

## 3. 五类核心例子

抽象代数里，定理的理解几乎总取决于手里攒够了多少鲜活的例子。下面五个家族会贯穿整本抽象代数、数论与代数几何。

### 3.1 模 $n$ 加法群 $\mathbb{Z}/n\mathbb{Z}$

整数模 $n$（$n \ge 1$）的剩余类集合 $\mathbb{Z}/n\mathbb{Z} = \{\bar{0}, \bar{1}, \dots, \overline{n-1}\}$ 在模 $n$ 加法下构成 $n$ 阶阿贝尔群：单位元是 $\bar{0}$，$\bar{a}$ 的逆元是 $\overline{-a} = \overline{n-a}$。几何上，它可以想作正 $n$ 边形的旋转对称群（每次旋转 $2\pi/n$）。

若群 $G$ 可由单个元素 $g$ 的所有整数次幂（加法群中为倍数）生成，即 $G = \langle g \rangle = \{g^k \colon k \in \mathbb{Z}\}$，则称 $G$ 为**循环群**。$\mathbb{Z}$ 是无限循环群（由 $1$ 生成），$\mathbb{Z}/n\mathbb{Z}$ 是 $n$ 阶循环群（由 $\bar{1}$ 生成）。

### 3.2 模 $p$ 乘法群 $(\mathbb{Z}/p\mathbb{Z})^\times$

对任意整数 $n \ge 1$，模 $n$ 剩余类中关于乘法可逆的元素集合记为

$$
(\mathbb{Z}/n\mathbb{Z})^\times = \{\bar{a} \in \mathbb{Z}/n\mathbb{Z} \colon \gcd(a,n) = 1\},
$$

它在模 $n$ 乘法下构成阿贝尔群，其阶为欧拉函数 $\varphi(n)$。当 $n = p$ 为素数时，每个非零剩余类 $\bar{1}, \dots, \overline{p-1}$ 都与 $p$ 互素，由 Bézout 等式（存在 $u,v \in \mathbb{Z}$ 使 $au + pv = 1$，即 $\bar{a}\bar{u} = \bar{1}$）知它们全部可逆，故

$$
\lvert (\mathbb{Z}/p\mathbb{Z})^\times \rvert = p - 1.
$$

例如，在 $(\mathbb{Z}/7\mathbb{Z})^\times = \{\bar{1},\bar{2},\bar{3},\bar{4},\bar{5},\bar{6}\}$ 中，计算 $\bar{3}$ 的各次幂：$\bar{3}^1 = \bar{3}, \bar{3}^2 = \bar{2}, \bar{3}^3 = \bar{6}, \bar{3}^4 = \bar{4}, \bar{3}^5 = \bar{5}, \bar{3}^6 = \bar{1}$。它竟然遍历了全部 6 个元素！事实上，我们在第 4 章会严格证明：$(\mathbb{Z}/p\mathbb{Z})^\times$ 乃至任意有限域的乘法群 $\mathbb{F}_q^\times$ 都是循环群。

注意：一般 $(\mathbb{Z}/n\mathbb{Z})^\times$ 未必循环。如 $(\mathbb{Z}/8\mathbb{Z})^\times = \{\bar{1}, \bar{3}, \bar{5}, \bar{7}\}$ 满足 $\bar{3}^2 = \bar{5}^2 = \bar{7}^2 = \bar{1}$，没有 $4$ 阶元素，因此不是循环群。

### 3.3 置换群 $S_n$

有限集 $\{1, 2, \dots, n\}$ 的对称群 $\operatorname{Sym}(\{1,\dots,n\})$ 简记为 $S_n$，称为 $n$ 次**对称群**或**置换群**，其阶为 $\lvert S_n \rvert = n!$。

常用**轮换记号**表示置换：例如 $(1\,2\,3)$ 表示 $1 \mapsto 2 \mapsto 3 \mapsto 1$、其余元素不动；复合遵循函数规则**从右到左**计算。以 $S_3$（$6$ 阶）为例，它是最小的**非阿贝尔群**：

$$
(1\,2)(1\,2\,3) = (2\,3), \qquad (1\,2\,3)(1\,2) = (1\,3),
$$

两者并不相等！几何上，$S_3$ 正是正三角形的对称群（3 个旋转 + 3 个镜面反射）。

每个置换都可以唯一（不计次序）写成不相交轮换的乘积，并且可以进一步拆成**对换**（长度为 2 的轮换）的乘积：

$$
(a_1\,a_2\,\cdots\,a_k) = (a_1\,a_k)(a_1\,a_{k-1})\cdots(a_1\,a_2).
$$

虽然对换拆法不唯一，但对换个数的奇偶性唯一确定，从而定义**符号** $\mathrm{sgn}(\sigma) \in \{+1, -1\}$（偶置换取 $+1$，奇置换取 $-1$），满足 $\mathrm{sgn}(\sigma\tau) = \mathrm{sgn}(\sigma)\mathrm{sgn}(\tau)$。全部偶置换构成**交错群** $A_n$，当 $n \ge 2$ 时 $\lvert A_n \rvert = n!/2$。

### 3.4 矩阵群 $\mathrm{GL}_n(F)$ 与 $\mathrm{SL}_n(F)$

设 $F$ 是一个域（读者目前可将 $F$ 想作 $\mathbb{R}$、$\mathbb{C}$、$\mathbb{Q}$ 或模素数域 $\mathbb{F}_p = \mathbb{Z}/p\mathbb{Z}$）。所有 $n \times n$ 可逆矩阵在矩阵乘法下构成**一般线性群**：

$$
\mathrm{GL}_n(F) = \{A \in M_n(F) \colon \det(A) \ne 0\}.
$$

由于 $\det(AB) = \det(A)\det(B)$，行列式为 $1$ 的矩阵构成其重要子群，称为**特殊线性群**：

$$
\mathrm{SL}_n(F) = \{A \in M_n(F) \colon \det(A) = 1\}.
$$

特别地，当 $F = \mathbb{F}_p$ 是有限域时，$\mathrm{GL}_n(\mathbb{F}_p)$ 是有限群！以 $n = 2$ 为例，构造可逆 $2 \times 2$ 矩阵等价于依次选两个线性无关的列向量：第一列可以是除零向量外的任意向量，有 $p^2 - 1$ 种选择；第二列不能落在第一列张成的一维直线（含 $p$ 个向量）上，有 $p^2 - p$ 种选择。故

$$
\lvert \mathrm{GL}_2(\mathbb{F}_p) \rvert = (p^2 - 1)(p^2 - p).
$$

例如 $\lvert \mathrm{GL}_2(\mathbb{F}_2) \rvert = 3 \times 2 = 6$（它恰好同构于 $S_3$！）。在后续的群表示论与朗兰兹纲领中，$\mathrm{GL}_n$ 正是核心主角。

| 群 | 典型运算 | 阶 | 是否阿贝尔 | 几何/数论直觉 |
| :--- | :--- | :--- | :--- | :--- |
| $\mathbb{Z}/n\mathbb{Z}$ | 模 $n$ 加法 | $n$ | 是 | 正 $n$ 边形旋转对称 |
| $(\mathbb{Z}/p\mathbb{Z})^\times$ | 模 $p$ 乘法 | $p - 1$ | 是（且循环） | 模 $p$ 算术与原根 |
| $S_n$ | 置换复合 | $n!$ | $n \ge 3$ 否 | $n$ 个对象的全部重排 |
| $\mathrm{GL}_n(F)$ | 矩阵乘法 | 依 $F$ 而定 | $n \ge 2$ 否 | $F^n$ 的可逆线性对称 |
| $\mathrm{SL}_n(F)$ | 矩阵乘法 | $\lvert \mathrm{GL}_n(F) \rvert / \lvert F^\times \rvert$ | $n \ge 2$ 否 | 保体积/定向的线性对称 |

---

## 4. 子群、陪集与 Lagrange 定理

### 4.1 子群判据与元素的阶

设 $H$ 是群 $G$ 的非空子集。若 $H$ 在继承自 $G$ 的运算下本身构成群，则称 $H$ 是 $G$ 的**子群**，记作 $H \le G$。由于结合律自动继承，只需使用**一步子群判据**：

> $H \subseteq G$ 是子群 $\iff$ $H \ne \emptyset$，且对所有 $a,b \in H$ 都有 $ab^{-1} \in H$。

验证：($\Rightarrow$) 显然。($\Leftarrow$) 取 $h \in H$ 得 $e = hh^{-1} \in H$；对任意 $b \in H$ 得 $b^{-1} = eb^{-1} \in H$；对任意 $a,b \in H$ 得 $ab = a(b^{-1})^{-1} \in H$。

对元素 $g \in G$，若存在正整数 $m$ 使 $g^m = e$，则满足该条件的最小正整数称为 $g$ 的**阶**，记作 $\operatorname{ord}(g)$；否则称 $g$ 为无限阶元。容易验证 $g^k = e \iff \operatorname{ord}(g) \mid k$（带余除法），且 $\langle g \rangle = \{e, g, \dots, g^{m-1}\}$ 恰好是一个 $m = \operatorname{ord}(g)$ 阶循环子群。

### 4.2 陪集与 Lagrange 定理

设 $H \le G$。对每个 $g \in G$，定义 $H$ 关于 $g$ 的**左陪集**（left coset）为

$$
gH = \{gh \colon h \in H\}.
$$

类似可定义右陪集 $Hg = \{hg \colon h \in H\}$。左陪集其实是 $G$ 上等价关系 $a \sim b \iff a^{-1}b \in H$ 的等价类：

- **自反**：$a^{-1}a = e \in H$；
- **对称**：若 $a^{-1}b \in H$，则 $b^{-1}a = (a^{-1}b)^{-1} \in H$；
- **传递**：若 $a^{-1}b \in H$ 且 $b^{-1}c \in H$，则 $a^{-1}c = (a^{-1}b)(b^{-1}c) \in H$。

并且 $a$ 的等价类正好是 $\{b \in G \colon a^{-1}b \in H\} = \{ah \colon h \in H\} = aH$。因此，所有左陪集将 $G$ **划分**为两两不相交、并集为 $G$ 的子集。左陪集的个数称为 $H$ 在 $G$ 中的**指数**（index），记作 $[G \colon H]$。

**定理（Lagrange 定理）**　设 $G$ 是有限群，$H \le G$，则 $\lvert H \rvert$ 整除 $\lvert G \rvert$，且

$$
\boxed{\;\lvert G \rvert = [G \colon H] \cdot \lvert H \rvert.\;}
$$

**证明**　所有左陪集划分了 $G$，且共有 $[G \colon H]$ 个互不相同的左陪集。只需证明每个左陪集 $gH$ 与 $H$ 之间存在双射。定义映射 $\varphi\colon H \to gH$ 为 $\varphi(h) = gh$。

- **满射**：由 $gH$ 的定义，任一元素形如 $gh = \varphi(h)$。
- **单射**：若 $gh_1 = gh_2$，由左消去律得 $h_1 = h_2$。

故 $\lvert gH \rvert = \lvert H \rvert$ 对所有 $g \in G$ 成立。把所有互异左陪集的元素个数相加即得 $\lvert G \rvert = [G \colon H] \cdot \lvert H \rvert$。 $\square$

### 4.3 三个立竿见影的推论

1. **元素阶整除群阶**：对有限群 $G$ 中任意 $g \in G$，取 $H = \langle g \rangle$，得 $\operatorname{ord}(g) \mid \lvert G \rvert$，进而必有 $g^{\lvert G \rvert} = e$。
2. **Euler 定理与 Fermat 小定理**：将推论 1 应用于 $G = (\mathbb{Z}/n\mathbb{Z})^\times$，立即得到：若 $\gcd(a,n) = 1$，则 $a^{\varphi(n)} \equiv 1 \pmod n$。特别当 $n = p$ 为素数且 $p \nmid a$ 时，$a^{p-1} \equiv 1 \pmod p$（两边同乘 $a$ 得对一切整数 $a$ 成立的 $a^p \equiv a \pmod p$）。
3. **素数阶群必循环**：若 $\lvert G \rvert = p$ 为素数，任取 $g \in G \setminus \{e\}$，则 $\operatorname{ord}(g) \mid p$ 且 $\operatorname{ord}(g) \gt 1$，只能有 $\operatorname{ord}(g) = p$，故 $G = \langle g \rangle \cong \mathbb{Z}/p\mathbb{Z}$。

> **小心逆命题不成立！** $\lvert G \rvert$ 的因数 $d$ 未必对应一个 $d$ 阶子群。最经典的反例是 $A_4$（阶为 $12$）：它没有 $6$ 阶子群。

---

## 5. 群同态、正规子群与第一同构定理

### 5.1 群同态、核与像

群之间的"保结构映射"称为**群同态**（homomorphism）：映射 $\varphi\colon G \to G'$ 满足对所有 $a,b \in G$ 有

$$
\varphi(ab) = \varphi(a)\varphi(b).
$$

自动推出 $\varphi(e_G) = e_{G'}$（因为 $\varphi(e_G)\varphi(e_G) = \varphi(e_G)e_{G'}$，消去即得）以及 $\varphi(a^{-1}) = \varphi(a)^{-1}$。若 $\varphi$ 还是双射，则称 $\varphi$ 为**同构**（isomorphism），记作 $G \cong G'$——在抽象代数意义下，同构的两个群结构完全相同（注意：同构的逆映射自动也是同态）。

与线性映射完全类似，同态自带两个子群：

- **核**（kernel）：$\ker \varphi = \{g \in G \colon \varphi(g) = e_{G'}\} \le G$，衡量"被压扁成单位元"的信息；
- **像**（image）：$\operatorname{im} \varphi = \{\varphi(g) \colon g \in G\} \le G'$。

且 $\varphi$ 是单射 $\iff \ker \varphi = \{e_G\}$（若 $\varphi(a) = \varphi(b)$，则 $\varphi(ab^{-1}) = e_{G'}$）。

### 5.2 正规子群与商群

我们想把 $G$ 的左陪集集合 $G/N = \{gN \colon g \in G\}$ 本身变成一个群，自然想法是定义陪集乘法

$$
(g_1 N)(g_2 N) = (g_1 g_2) N.
$$

问题是：陪集的代表元不唯一！若换用 $g_1 n_1 \in g_1 N$ 和 $g_2 n_2 \in g_2 N$，乘积为 $g_1 n_1 g_2 n_2$，它不一定落在 $g_1 g_2 N$ 里，除非 $n_1 g_2 \in g_2 N$，即 $g_2^{-1} n_1 g_2 \in N$。这正是正规子群的来源。

**定义（正规子群）**　子群 $N \le G$ 称为**正规子群**（normal subgroup），记作 $N \trianglelefteq G$，如果对所有 $g \in G$ 都有

$$
gNg^{-1} = N \quad (\text{等价于 } gN = Ng, \text{ 也等价于 } \forall g \in G, \forall n \in N, \; gng^{-1} \in N).
$$

注：阿贝尔群的一切子群都是正规子群；任意群同态的核 $\ker \varphi$ 自动是正规子群，因为对 $g \in G, k \in \ker \varphi$ 有 $\varphi(gkg^{-1}) = \varphi(g)e_{G'}\varphi(g)^{-1} = e_{G'}$。

**命题（商群）**　当 $N \trianglelefteq G$ 时，定义在左陪集集合 $G/N$ 上的乘法 $(g_1 N)(g_2 N) = (g_1 g_2) N$ 良定义，且使 $G/N$ 成为一个群（称为**商群**），单位元为 $eN = N$，$(gN)^{-1} = g^{-1}N$。

**证明**　先证良定义：设 $g_1' N = g_1 N$ 且 $g_2' N = g_2 N$，则存在 $n_1, n_2 \in N$ 使 $g_1' = g_1 n_1$，$g_2' = g_2 n_2$。于是

$$
g_1' g_2' = g_1 n_1 g_2 n_2 = g_1 g_2 (g_2^{-1} n_1 g_2) n_2.
$$

由 $N \trianglelefteq G$，有 $g_2^{-1} n_1 g_2 \in N$，故 $(g_2^{-1} n_1 g_2) n_2 \in N$，从而 $g_1' g_2' \in g_1 g_2 N$，即 $g_1' g_2' N = g_1 g_2 N$。结合律、单位元与逆元均直接继承自 $G$：例如 $((g_1 N)(g_2 N))(g_3 N) = ((g_1 g_2) g_3) N = (g_1 (g_2 g_3)) N = (g_1 N)((g_2 N)(g_3 N))$，$(gN)(g^{-1}N) = (gg^{-1})N = N$。 $\square$

同时，**自然投射** $\pi\colon G \to G/N$，$g \mapsto gN$，是一个满群同态，其核恰为 $N$。因此"正规子群"与"同态的核"是同一枚硬币的两面！当 $G$ 有限时，$\lvert G/N \rvert = [G \colon N] = \lvert G \rvert / \lvert N \rvert$。

### 5.3 第一同构定理

**定理（群的第一同构定理）**　设 $\varphi\colon G \to G'$ 是群同态，则 $\ker \varphi \trianglelefteq G$，且存在唯一的群同构

$$
\boxed{\;G / \ker \varphi \;\cong\; \operatorname{im} \varphi, \qquad g(\ker \varphi) \mapsto \varphi(g).\;}
$$

**证明**　记 $N = \ker \varphi$，前已验证 $N \trianglelefteq G$。定义 $\bar{\varphi}\colon G/N \to \operatorname{im} \varphi$ 为 $\bar{\varphi}(gN) = \varphi(g)$。

1. **良定义与单射**（合写为等价链）：对任意 $g_1, g_2 \in G$，

$$
g_1 N = g_2 N \iff g_2^{-1} g_1 \in N \iff \varphi(g_2^{-1} g_1) = e_{G'} \iff \varphi(g_1) = \varphi(g_2).
$$

   向右箭头说明 $\bar{\varphi}$ 良定义，向左箭头说明 $\bar{\varphi}$ 是单射。
2. **满射**：对任意 $y \in \operatorname{im} \varphi$，存在 $g \in G$ 使 $y = \varphi(g) = \bar{\varphi}(gN)$。
3. **同态**：$\bar{\varphi}((g_1 N)(g_2 N)) = \bar{\varphi}(g_1 g_2 N) = \varphi(g_1 g_2) = \varphi(g_1)\varphi(g_2) = \bar{\varphi}(g_1 N)\bar{\varphi}(g_2 N)$。

故 $\bar{\varphi}$ 是群同构。唯一性由要求 $\bar{\varphi} \circ \pi = \varphi$ 确定。 $\square$

三个立即可读的实例：

- $\varphi\colon \mathbb{Z} \to \mathbb{Z}/n\mathbb{Z}$，$k \mapsto \bar{k}$，核为 $n\mathbb{Z}$，给出 $\mathbb{Z}/n\mathbb{Z}$ 本身的严格定义；
- $\det\colon \mathrm{GL}_n(F) \to F^\times$ 是满同态（因为 $\operatorname{diag}(c,1,\dots,1)$ 的行列式为 $c$），核为 $\mathrm{SL}_n(F)$，故 $\mathrm{GL}_n(F) / \mathrm{SL}_n(F) \cong F^\times$；
- $\mathrm{sgn}\colon S_n \to \{\pm 1\}$（$n \ge 2$）是满同态，核为 $A_n$，故 $S_n / A_n \cong \{\pm 1\} \cong \mathbb{Z}/2\mathbb{Z}$。

---

## 6. 群作用、轨道-稳定化子定理与共轭类

只靠群本身的乘法表看问题往往太抽象；把群"作用"在某个集合上，让群元素重新变回变换，才能看清它的几何与组合结构。

### 6.1 群作用、轨道与稳定化子

**定义（群作用）**　群 $G$ 在集合 $X$ 上的一个（左）**群作用**是指映射 $G \times X \to X$，记 $(g, x) \mapsto g \cdot x$，满足：

1. **单位元**：对所有 $x \in X$，$e \cdot x = x$；
2. **相容性**：对所有 $g, h \in G$ 和 $x \in X$，$(gh) \cdot x = g \cdot (h \cdot x)$。

这完全等价于给出一个群同态 $\Phi\colon G \to \operatorname{Sym}(X)$，其中 $\Phi(g)(x) = g \cdot x$（逆变换就是 $\Phi(g^{-1})$，故每个 $\Phi(g)$ 必为双射）。

给定作用，对每个 $x \in X$ 定义两个核心对象：

- **$x$ 的轨道**（orbit）：$\mathcal{O}_x = G \cdot x = \{g \cdot x \colon g \in G\} \subseteq X$，即 $x$ 在所有群变换下能到达的位置；
- **$x$ 的稳定化子**（stabilizer）：$\operatorname{Stab}_G(x) = \{g \in G \colon g \cdot x = x\} \le G$，即保持 $x$ 不动的群元素。

易验证 $\operatorname{Stab}_G(x)$ 是 $G$ 的子群（$e \cdot x = x$；若 $g,h$ 固定 $x$，则 $(gh^{-1}) \cdot x = g \cdot (h^{-1} \cdot x) = g \cdot x = x$），而不同轨道互不相交（$x \sim y \iff \exists g \in G, y = g \cdot x$ 是等价关系），因此 $X$ 被划分为轨道的不交并。

### 6.2 轨道-稳定化子定理

**定理（轨道-稳定化子定理）**　设群 $G$ 作用在集合 $X$ 上，$x \in X$。则左陪集集合 $G / \operatorname{Stab}_G(x)$ 与轨道 $\mathcal{O}_x$ 之间存在双射 $g\,\operatorname{Stab}_G(x) \mapsto g \cdot x$。特别地，若 $G$ 是有限群，则

$$
\boxed{\;\lvert \mathcal{O}_x \rvert = [G \colon \operatorname{Stab}_G(x)] = \frac{\lvert G \rvert}{\lvert \operatorname{Stab}_G(x) \rvert}.\;}
$$

**证明**　记 $H = \operatorname{Stab}_G(x)$，定义映射 $\psi\colon G/H \to \mathcal{O}_x$ 为 $\psi(gH) = g \cdot x$。

1. **良定义与单射**：对任意 $g_1, g_2 \in G$，

$$
g_1 \cdot x = g_2 \cdot x \iff (g_2^{-1} g_1) \cdot x = x \iff g_2^{-1} g_1 \in H \iff g_1 H = g_2 H.
$$

   这同时保证 $\psi$ 良定义且为单射。
2. **满射**：由轨道定义，$\mathcal{O}_x$ 的任意元素都形如 $g \cdot x = \psi(gH)$。

故 $\psi$ 是双射。当 $G$ 有限时，结合 Lagrange 定理即得 $\lvert \mathcal{O}_x \rvert = \lvert G/H \rvert = [G \colon H] = \lvert G \rvert / \lvert H \rvert$。 $\square$

**几何算例**：正方体的旋转群 $G$ 作用在正方体的 6 个面上。任选一面 $x$，所有面都能转到它的位置，故 $\lvert \mathcal{O}_x \rvert = 6$；固定面 $x$ 不动的旋转只有绕该面中心轴的 4 个旋转（$0^\circ, 90^\circ, 180^\circ, 270^\circ$），故 $\lvert \operatorname{Stab}_G(x) \rvert = 4$。立刻算出 $\lvert G \rvert = 6 \times 4 = 24$！

### 6.3 共轭作用与类方程

群 $G$ 还可以**通过共轭作用在自身上**：

$$
g \cdot x = gxg^{-1}.
$$

验证：$(gh) \cdot x = (gh)x(gh)^{-1} = g(hxh^{-1})g^{-1} = g \cdot (h \cdot x)$，$e \cdot x = x$。这个作用的：

- **轨道**称为 $x$ 的**共轭类**（conjugacy class）：$\mathrm{Cl}(x) = \{gxg^{-1} \colon g \in G\}$；
- **稳定化子**称为 $x$ 的**中心化子**（centralizer）：$C_G(x) = \{g \in G \colon gx = xg\}$；
- **单元素共轭类的并**恰好是 $G$ 的**中心**（center）：$Z(G) = \{x \in G \colon \forall g \in G, \; gx = xg\}$。

把有限群 $G$ 划分为互不相交的共轭类，每个非单元素共轭类选一个代表元 $x_1, \dots, x_r$，由轨道-稳定化子定理即得著名的**类方程**（class equation）：

$$
\boxed{\;\lvert G \rvert = \lvert Z(G) \rvert + \sum_{i=1}^{r} [G \colon C_G(x_i)].\;}
$$

类方程的威力远超表面：比如对任意**$p$-群**（阶为 $p^k$，$p$ 素数，$k \ge 1$），每个指数 $[G \colon C_G(x_i)] \gt 1$ 且整除 $p^k$，故必被 $p$ 整除。模 $p$ 即得 $p \mid \lvert Z(G) \rvert$，从而 $p$-群必有**非平凡中心**（$\lvert Z(G) \rvert \ge p$）。

在 $S_n$ 中，共轭的直观含义尤为美妙：若 $\sigma$ 把 $a_1 \mapsto a_2 \mapsto \cdots \mapsto a_k \mapsto a_1$，则

$$
\tau (a_1\,a_2\,\cdots\,a_k) \tau^{-1} = (\tau(a_1)\,\tau(a_2)\,\cdots\,\tau(a_k)).
$$

因此，两个置换在 $S_n$ 中共轭 $\iff$ 它们具有相同的轮换型！例如 $S_3$ 恰好分成 3 个共轭类：$\{e\}$（阶 1）、$\{(1\,2),(1\,3),(2\,3)\}$（阶 3）、$\{(1\,2\,3),(1\,3\,2)\}$（阶 2），核对类方程：$6 = 1 + 3 + 2$。我们在第 6 章研究群表示论时，会看到有限群的不可约表示个数正好等于它的共轭类个数。

---

## 7. 小结

- **群**是刻画可逆对称变换的三条公理（结合律、单位元、逆元），核心例子为 $\mathbb{Z}/n\mathbb{Z}$、$(\mathbb{Z}/p\mathbb{Z})^\times$、$S_n$、$\mathrm{GL}_n(F)$ 与 $\mathrm{SL}_n(F)$。
- **Lagrange 定理**表明子群陪集等大并划分全群，给出 $\lvert G \rvert = [G \colon H]\lvert H \rvert$，进而秒推 Euler 定理与 Fermat 小定理。
- **正规子群** $gNg^{-1} = N$ 恰是商群乘法良定义、也是成为群同态核的充要条件；**第一同构定理**给出 $G / \ker \varphi \cong \operatorname{im} \varphi$。
- **群作用**把抽象群变回对称变换，**轨道-稳定化子定理** $\lvert \mathcal{O}_x \rvert = \lvert G \rvert / \lvert \operatorname{Stab}_G(x) \rvert$ 将几何/算术计数化为子群指数。
- 共轭作用给出**类方程** $\lvert G \rvert = \lvert Z(G) \rvert + \sum [G \colon C_G(x_i)]$，为 $p$-群结构与表示论（参见 [群表示论基础：特征标与对偶表示](./06-group-representations.md)）埋下伏笔。

---

## 自检问题

**1.** 证明 $\mathrm{GL}_2(\mathbb{F}_2) \cong S_3$（提示：让 $\mathrm{GL}_2(\mathbb{F}_2)$ 作用在 $\mathbb{F}_2^2 \setminus \{0\}$ 上）。

<details markdown="1"><summary>点击显示答案</summary>

非零向量集合 $X = \mathbb{F}_2^2 \setminus \{0\} = \{(1,0)^\top, (0,1)^\top, (1,1)^\top\}$ 恰好有 $3$ 个元素。矩阵左乘 $A \cdot v = Av$ 给出 $\mathrm{GL}_2(\mathbb{F}_2)$ 在 $X$ 上的群作用（可逆矩阵把非零向量映为非零向量，满足 $Iv=v$ 和 $(AB)v = A(Bv)$）。

此作用等价于一个群同态 $\Phi\colon \mathrm{GL}_2(\mathbb{F}_2) \to \operatorname{Sym}(X) \cong S_3$。检验 $\ker \Phi$：若 $A \in \ker \Phi$，则 $A$ 固定所有三个非零向量，尤其固定标准基 $e_1 = (1,0)^\top$ 和 $e_2 = (0,1)^\top$，故 $A = I_2$。因此 $\Phi$ 是单射。

另一方面，在前文已算出 $\lvert \mathrm{GL}_2(\mathbb{F}_2) \rvert = (2^2 - 1)(2^2 - 2) = 6 = \lvert S_3 \rvert$。两个同阶有限集之间的单射必为双射，所以 $\Phi$ 是群同构，即 $\mathrm{GL}_2(\mathbb{F}_2) \cong S_3$。

</details>

**2.** 设 $G$ 是有限群，$H \le G$ 满足指数 $[G \colon H] = 2$。证明 $H$ 必是 $G$ 的正规子群（$H \trianglelefteq G$）。

<details markdown="1"><summary>点击显示答案</summary>

由于 $[G \colon H] = 2$，$G$ 只有两个左陪集：$H$ 本身和它的补集 $G \setminus H$；同理，$G$ 也只有两个右陪集：$H$ 本身和它的补集 $G \setminus H$。

对任意 $g \in G$：
- 若 $g \in H$，则 $gH = H = Hg$；
- 若 $g \notin H$，则 $gH$ 是不同于 $H$ 的左陪集，故必为 $G \setminus H$；同理 $Hg$ 是不同于 $H$ 的右陪集，故也必为 $G \setminus H$。因此 $gH = Hg$。

对所有 $g \in G$ 都有 $gH = Hg$，即 $H \trianglelefteq G$。例如 $A_n$ 在 $S_n$ 中的指数为 $2$，这不需使用符号同态也直接证明了 $A_n \trianglelefteq S_n$。

</details>

**3.** 计算 $(\mathbb{Z}/15\mathbb{Z})^\times$ 的阶，列出全部元素及每个元素的阶，并判断它是否为循环群。

<details markdown="1"><summary>点击显示答案</summary>

与 $15$ 互素的剩余类共有 $\varphi(15) = \varphi(3)\varphi(5) = 2 \times 4 = 8$ 个，即

$$
(\mathbb{Z}/15\mathbb{Z})^\times = \{\bar{1}, \bar{2}, \bar{4}, \bar{7}, \bar{8}, \overline{11}, \overline{13}, \overline{14}\}.
$$

逐一计算各元素的幂直至回到 $\bar{1}$：
- $\bar{1}$：阶 $1$；
- $\bar{4}^2 = \overline{16} = \bar{1}$，$\overline{11}^2 = \overline{121} = \bar{1}$，$\overline{14}^2 = (-1)^2 = \bar{1}$：阶均为 $2$；
- $\bar{2}^2 = \bar{4}, \bar{2}^3 = \bar{8}, \bar{2}^4 = \bar{1}$：阶 $4$；
- $\bar{8} = \bar{2}^3$，因 $\gcd(3,4) = 1$，阶也为 $4$（验证：$\bar{8}^2 = \bar{4}, \bar{8}^4 = \bar{1}$）；
- $\bar{7}^2 = \overline{49} = \bar{4}, \bar{7}^4 = \bar{1}$：阶 $4$；
- $\overline{13} = -\bar{2}$，故 $\overline{13}^2 = \bar{4}, \overline{13}^4 = \bar{1}$：阶 $4$。

群中最高元素阶为 $4 \lt 8$，不存在 $8$ 阶生成元，因此 $(\mathbb{Z}/15\mathbb{Z})^\times$ **不是**循环群。（事实上由下章中国剩余定理，它同构于 $(\mathbb{Z}/3\mathbb{Z})^\times \times (\mathbb{Z}/5\mathbb{Z})^\times \cong \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$。）

</details>

**4.** 设 $G$ 是群，$H$ 和 $K$ 是 $G$ 的子群。证明它们的交 $H \cap K$ 仍是子群；并通过 $S_3$ 中的例子说明 $H \cup K$ 未必是子群。最后证明：若 $H, K$ 是有限子群且 $\gcd(\lvert H \rvert, \lvert K \rvert) = 1$，则 $H \cap K = \{e\}$。

<details markdown="1"><summary>点击显示答案</summary>

1. **交是子群**：因 $e \in H$ 且 $e \in K$，故 $H \cap K \ne \emptyset$。任取 $a,b \in H \cap K$，则 $a,b \in H$ 且 $a,b \in K$。由 $H, K$ 都是子群得 $ab^{-1} \in H$ 且 $ab^{-1} \in K$，故 $ab^{-1} \in H \cap K$。由一步子群判据知 $H \cap K \le G$。
2. **并集反例**：在 $S_3$ 中取 $H = \langle (1\,2) \rangle = \{e, (1\,2)\}$ 与 $K = \langle (1\,3) \rangle = \{e, (1\,3)\}$。则 $(1\,2), (1\,3) \in H \cup K$，但它们的乘积 $(1\,2)(1\,3) = (1\,3\,2) \notin H \cup K$，故 $H \cup K$ 不是子群。
3. **互素阶子群交平凡**：$H \cap K$ 同时是 $H$ 和 $K$ 的子群，由 Lagrange 定理，$\lvert H \cap K \rvert$ 同时整除 $\lvert H \rvert$ 和 $\lvert K \rvert$，因此整除 $\gcd(\lvert H \rvert, \lvert K \rvert) = 1$。故 $\lvert H \cap K \rvert = 1$，即 $H \cap K = \{e\}$。

</details>

**5.** 设 $G$ 是阶为 $p^2$ 的有限群（$p$ 为素数）。利用类方程证明 $G$ 必为阿贝尔群。

<details markdown="1"><summary>点击显示答案</summary>

前文已由类方程证明任意 $p$-群都有非平凡中心，故 $\lvert Z(G) \rvert \in \{p, p^2\}$。若 $\lvert Z(G) \rvert = p^2$，则 $Z(G) = G$，$G$ 已是阿贝尔群。

假设 $\lvert Z(G) \rvert = p$，则商群 $G / Z(G)$ 的阶为 $p^2 / p = p$。由素数阶群必循环，可取某 $g \in G$ 使 $G / Z(G) = \langle g Z(G) \rangle$。

于是任意元素 $a, b \in G$ 都可写成 $a = g^m z_1$，$b = g^n z_2$，其中 $m, n \in \mathbb{Z}$，$z_1, z_2 \in Z(G)$。因为 $z_1, z_2$ 与 $G$ 中一切元素交换，且 $g^m$ 与 $g^n$ 交换，故

$$
ab = (g^m z_1)(g^n z_2) = g^{m+n} z_1 z_2 = g^{n+m} z_2 z_1 = (g^n z_2)(g^m z_1) = ba.
$$

这说明 $G$ 实际上是阿贝尔群（即 $Z(G) = G$，与 $\lvert Z(G) \rvert = p$ 矛盾）。因此只能有 $\lvert Z(G) \rvert = p^2$，故任何 $p^2$ 阶群都是阿贝尔群。

</details>

---

## 参考

- D. S. Dummit & R. M. Foote, *Abstract Algebra* (3rd ed.), Chapter 1 (Introduction to Groups), Chapter 2 (Subgroups), Chapter 3 (Quotient Groups and Homomorphisms), §4.1–§4.3 (Group Actions and Conjugacy).
- M. Artin, *Algebra* (2nd ed.), Chapter 2 (Groups), §6.1–§6.9 (Symmetry, Counting Formula, Class Equation).
- 物理侧的连续李群对照：参见本仓库 [SO(3)、SU(2) 与角动量](../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)。
