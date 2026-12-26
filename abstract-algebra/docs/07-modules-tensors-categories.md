# 模、张量积与范畴直觉

> 路线图位置：抽象代数 · 第三部分（结构与范畴准备）· 第 7 章
> 前置知识：[群、商群与群作用](./01-groups-quotients-actions.md)、[交换环、理想与素理想](./02-rings-ideals-primes.md)、线性代数基础。
> 学习目标：把向量空间推广为环上的模，掌握张量积的泛性质与基扩张计算，看懂正合列与链复形的动机，并建立范畴、函子、自然变换与 Yoneda 引理的清晰直觉——直接打通代数几何中的"点函子"与"动机"。

---

## 1. 一句话总结

**模是"把标量从域换成环"的向量空间，张量积是把双线性关系与基扩张标准化的机器，正合列与链复形是度量代数障碍的语言，而范畴与 Yoneda 引理则完成一次视角跃迁：不再盯着对象内部有什么元素，而是通过"所有其他对象怎样映入它"来彻底刻画它。**

---

## 2. 环上的模：把标量从域推广到环

设 $R$ 是交换含幺环（如 $\mathbb{Z}$、$k[x]$、$\mathbb{Z}/n\mathbb{Z}$ 或代数簇的坐标环）。一个 **$R$-模**（$R$-module）是一个阿贝尔群 $(M, +)$ 连同一个标量乘法 $R \times M \to M$（记 $(r, m) \mapsto rm$），满足与向量空间**一模一样**的四条公理：

1. $r(m_1 + m_2) = rm_1 + rm_2$；
2. $(r_1 + r_2)m = r_1 m + r_2 m$；
3. $(r_1 r_2)m = r_1(r_2 m)$；
4. $1_R \cdot m = m$。

区别只有一个：**$R$ 里的非零元素未必可逆**。这个看似微小的松动，却把整个数学界几乎所有常见对象都收进了同一个屋檐下：

| 底环 $R$ | $R$-模是什么？ | 经典例子 |
| :---: | :---: | :---: |
| 域 $k$ | $k$-向量空间 | $\mathbb{R}^n, \mathbb{C}^n$ |
| 整数环 $\mathbb{Z}$ | **阿贝尔群**（$nm = m+\cdots+m$） | $\mathbb{Z}, \mathbb{Z}/6\mathbb{Z}, \mathbb{Q}$ |
| 多项式环 $k[x]$ | 向量空间 $V$ + **一个线性算子** $T\colon V \to V$（令 $x\cdot v = Tv$） | 若尔当标准型 |
| 任意交换环 $R$ | 理想 $I \subseteq R$、商环 $R/I$、自由模 $R^n$ | $k[x,y]/(x^2+y^2-1)$ |

子模、商模 $M/N$、$R$-模同态 $\operatorname{Hom}_R(M, N)$ 以及第一/第二/第三同构定理，定义与群/向量空间完全平行。

### 自由模 vs 挠模

向量空间永远有一组基（即同构于 $k^n$），但一般的 $R$-模未必有！

- **自由模（free module）**：拥有一组 $R$-线性无关的生成元（基），即同构于直和 $\bigoplus_{i \in I} R$。例如 $R^n$、$\mathbb{Z}^3$。
- **挠元与挠模（torsion）**：若存在非零 $r \in R$ 使 $rm = 0$，称 $m$ 为**挠元**。如果所有元素都是挠元，称 $M$ 为**挠模**。例如 $\mathbb{Z}/6\mathbb{Z}$ 是一个非零的有限生成 $\mathbb{Z}$-模，但因为 $6m = 0$ 对所有 $m$ 成立，它**没有基**，不是自由模！

### PID 上有限生成模的结构定理（威力总览）

当 $R$ 是主理想整环（PID，如 $\mathbb{Z}$ 或 $k[x]$，见[第 2 章](./02-rings-ideals-primes.md)）时，任意有限生成 $R$-模都完全可控：

**定理（结构定理）**：设 $R$ 是 PID，$M$ 是有限生成 $R$-模。则存在唯一整数 $r \ge 0$（称为**秩**）以及非零非单位元 $d_1 \mid d_2 \mid \cdots \mid d_s$（不变因子，到相伴为止唯一），使得

$$\boxed{\;M \cong R^r \;\oplus\; R/(d_1) \;\oplus\; \cdots \;\oplus\; R/(d_s).\;}$$

（也可等效写成素数幂初等因子分解。）一箭双雕的两个经典推论：

- 取 $R = \mathbb{Z}$：**有限生成阿贝尔群基本定理** $A \cong \mathbb{Z}^r \oplus \bigoplus_i \mathbb{Z}/p_i^{e_i}\mathbb{Z}$。
- 取 $R = \mathbb{C}[x]$：有限维向量空间 $V$ 配线性算子 $T$ 是挠模（秩 $r=0$），结构定理直接推出**若尔当标准型定理**！

---

## 3. 双线性映射与张量积

在许多问题里，我们遇到的是**双线性映射** $B\colon M \times N \to P$（固定一个变量时对另一个变量是 $R$-线性的，如矩阵乘法、内积、楔积）。直接处理双线性映射不如把它**转化为普通线性映射**。张量积就是为此而生的通用机器。

### 泛性质定义

给定两个 $R$-模 $M$ 和 $N$，它们的**张量积**是一个 $R$-模 $M \otimes_R N$ 连同一个 $R$-双线性映射 $\otimes\colon M \times N \to M \otimes_R N$（记 $(m, n) \mapsto m \otimes n$），满足如下**泛性质（universal property）**：

> 对任意 $R$-模 $P$ 和任意 $R$-双线性映射 $B\colon M \times N \to P$，**存在唯一**的 $R$-线性映射 $\widetilde{B}\colon M \otimes_R N \to P$，使得 $B(m, n) = \widetilde{B}(m \otimes n)$ 对所有 $m \in M, n \in N$ 成立。

**存在性与唯一性**：构造方法是取由所有符号对 $(m, n) \in M \times N$ 生成的自由 $R$-模 $F(M \times N)$，再模掉由全部双线性关系生成的子模：

- $(m_1 + m_2, n) - (m_1, n) - (m_2, n)$，
- $(m, n_1 + n_2) - (m, n_1) - (m, n_2)$，
- $(rm, n) - r(m, n)$，
- $(m, rn) - r(m, n)$。

商模记为 $M \otimes_R N$，$(m, n)$ 的陪集记为 $m \otimes n$。注意：**张量积里的一般元素是有限和 $\sum_i m_i \otimes n_i$**，未必能写成单个纯张量 $m \otimes n$。泛性质则立刻保证满足同一性质的任意两个对象之间存在唯一的同构（这是第 6 节 Yoneda 引理的第一个影子！）。

### 必会计算规则（含挠相消算例）

1. $R \otimes_R N \cong N$（$r \otimes n \mapsto rn$）；
2. 交换律与结合律：$M \otimes_R N \cong N \otimes_R M$，$(M \otimes_R N) \otimes_R P \cong M \otimes_R (N \otimes_R P)$；
3. 分配律：$(M_1 \oplus M_2) \otimes_R N \cong (M_1 \otimes_R N) \oplus (M_2 \otimes_R N)$；
4. **自由模**：若 $M \cong R^m$（基 $\{e_i\}$）且 $N \cong R^n$（基 $\{f_j\}$），则 $M \otimes_R N \cong R^{mn}$，基为 $\{e_i \otimes f_j\}$，维数相乘！
5. **杀掉互素挠的经典算例**：

$$\boxed{\;(\mathbb{Z}/m\mathbb{Z}) \otimes_{\mathbb{Z}} (\mathbb{Z}/n\mathbb{Z}) \cong \mathbb{Z}/\gcd(m, n)\mathbb{Z}.\;}$$

**证明**：记 $d = \gcd(m, n)$，由 Bézout 等式存在整数 $u, v$ 使 $um + vn = d$。对任意纯张量 $a \otimes b$：

$$d(a \otimes b) = (um + vn)(a \otimes b) = u(ma \otimes b) + v(a \otimes nb) = 0 + 0 = 0!$$

又因所有纯张量都是 $1 \otimes 1$ 的整数倍，整个张量积是循环群，阶数整除 $d$；于是定义满同态 $\mathbb{Z}/d\mathbb{Z} \to (\mathbb{Z}/m\mathbb{Z})\otimes_{\mathbb{Z}}(\mathbb{Z}/n\mathbb{Z})$，$1 \mapsto 1\otimes 1$。反方向，双线性映射 $(a \bmod m, b \bmod n) \mapsto ab \bmod d$ 良定义，由泛性质诱导它的左逆！故同构。$\square$
   特别地，$(\mathbb{Z}/2\mathbb{Z}) \otimes_{\mathbb{Z}} (\mathbb{Z}/3\mathbb{Z}) = 0$——标量能从左边"滑动"到右边，把元素彻底拧死成 $0$！

### 基扩张（Extension of Scalars）

张量积在现代数学里最常见的用途是**把系数环变大或变小**。若 $R \to S$ 是环同态，$M$ 是 $R$-模，则 $M \otimes_R S$ 自然成为 **$S$-模**（靠 $s' \cdot (m \otimes s) = m \otimes (s's)$）。三个核心场景：

- **复化**：把 $\mathbb{Q}$-向量空间 $V$（如某个奇异同调群 $H_k(X; \mathbb{Q})$）变成复向量空间 $V \otimes_{\mathbb{Q}} \mathbb{C}$。若 $V$ 的基是 $\{e_1, \dots, e_d\}$，则 $V \otimes_{\mathbb{Q}} \mathbb{C}$ 仍是 $\{e_1\otimes 1, \dots, e_d\otimes 1\}$ 为基的 $d$ 维 $\mathbb{C}$-向量空间——"只是允许拿复数当系数"。
- **有理化（杀挠）**：$M \otimes_{\mathbb{Z}} \mathbb{Q}$。对任何挠元 $m$（$nm = 0, n \neq 0$），有 $m \otimes 1 = m \otimes (n \cdot \frac{1}{n}) = (nm) \otimes \frac{1}{n} = 0$！比如 $(\mathbb{Z}^r \oplus T) \otimes_{\mathbb{Z}} \mathbb{Q} \cong \mathbb{Q}^r$。
- **模 $p$ 约化**：$M \otimes_R (R/I) \cong M/IM$。例如把整数系数多项式环或群表示模掉素数 $p$：$R \otimes_{\mathbb{Z}} \mathbb{F}_p \cong R/pR$——这正是[代数几何](../../algebraic-geometry/docs/01-affine-and-projective-varieties.md)里"把圆 $x^2+y^2=1$ 模 $p$ 约化"的代数公式！

---

## 4. 正合列与链复形预告

### 正合列（Exact Sequences）

一串 $R$-模和同态 $\cdots \to A \xrightarrow{f} B \xrightarrow{g} C \to \cdots$ 称为在 $B$ 处**正合（exact）**，如果

$$\ker g = \operatorname{im} f.$$

如果处处正合，就称它为**正合列**。最常见的五项版本叫做**短正合列**：

$$0 \longrightarrow A \xrightarrow{\;i\;} B \xrightarrow{\;p\;} C \longrightarrow 0.$$

逐点翻译三条正合条件：在 $A$ 处正合 $\iff$ $i$ 单射；在 $C$ 处正合 $\iff$ $p$ 满射；在 $B$ 处正合 $\iff$ $\ker p = \operatorname{im} i$（故 $C \cong B / i(A)$）。短正合列是"用子模 $A$ 和商模 $C$ 拼出 $B$"的精确记号！例如：

$$0 \longrightarrow \mathbb{Z} \xrightarrow{\;\times n\;} \mathbb{Z} \xrightarrow{\;\bmod n\;} \mathbb{Z}/n\mathbb{Z} \longrightarrow 0.$$

注意：对一般的短正合列，**$B$ 未必同构于 $A \oplus C$**（上面就是反例：$\mathbb{Z} \not\cong \mathbb{Z} \oplus \mathbb{Z}/n\mathbb{Z}$）。它把 $B$ 拆成直和当且仅当存在 $R$-线性右逆 $s\colon C \to B$ 使 $p \circ s = \mathrm{id}_C$（**分裂引理**）。

### 链复形与同调：当"正合"差了一点点

把正合条件 $\operatorname{im} d_{n+1} = \ker d_n$ **放松为包含** $\operatorname{im} d_{n+1} \subseteq \ker d_n$（等价于 $d_n \circ d_{n+1} = 0$），就得到了**链复形（chain complex）**：

$$\cdots \longrightarrow C_{n+1} \xrightarrow{\;d_{n+1}\;} C_n \xrightarrow{\;d_n\;} C_{n-1} \longrightarrow \cdots, \qquad d_n \circ d_{n+1} = 0.$$

此时定义它的第 $n$ 个**同调模（homology）**：

$$\boxed{\;H_n(C_\bullet) = \frac{\ker d_n}{\operatorname{im} d_{n+1}}.\;}$$

$H_n(C_\bullet)$ 精确度量了复形在 $C_n$ 处**离正合还差多少**！如果把箭头全部向右递增编号（$d^n\colon C^n \to C^{n+1}$，$d^{n+1}\circ d^n = 0$），就得到**上链复形**与**上同调** $H^n(C^\bullet) = \ker d^n / \operatorname{im} d^{n-1}$。

这绝不是干瘪的代数游戏：

- 拓扑学里的"边界的边界为零"（$\partial^2 = 0$）给出一维一维的洞 $H_k(X)$；
- 微积分里的"外微分的平方为零"（$\mathrm{d}^2 = 0$，即 $\nabla \times (\nabla f) = 0$、$\nabla \cdot (\nabla \times \mathbf{A}) = 0$）给出 de Rham 上同调 $H^k_{\mathrm{dR}}(M)$；
- 代数几何里的[平展上同调](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)也是同一套机器，只不过换了一种能看到素数 $p$ 算术的复形！

---

## 5. 范畴、函子与自然变换

到这一步我们已经反复看到同一种模式：群、环、域、模、拓扑空间——每一类都有自己的"对象"和"保结构的映射"。**范畴论**把这套模式本身当成研究对象。

### 范畴（Category）

一个范畴 $\mathcal{C}$ 由三样东西组成：

1. 一类**对象**（objects）$X, Y, Z, \dots$；
2. 对每一对对象 $(X, Y)$，一个集合（严格说对局部小范畴）的**态射**（morphisms / arrows）$\operatorname{Hom}_{\mathcal{C}}(X, Y)$；
3. **复合运算** $\circ\colon \operatorname{Hom}(Y, Z) \times \operatorname{Hom}(X, Y) \to \operatorname{Hom}(X, Z)$，满足**结合律**，且每个对象 $X$ 都有**恒等态射** $\mathrm{id}_X \in \operatorname{Hom}(X, X)$（满足 $f \circ \mathrm{id}_X = f$ 与 $\mathrm{id}_Y \circ f = f$）。

| 范畴 | 对象 | 态射 |
| :---: | :---: | :---: |
| $\mathbf{Set}$ | 集合 | 普通函数 |
| $\mathbf{Grp}$ / $\mathbf{Ab}$ | 群 / 阿贝尔群 | 群同态 |
| $\mathbf{CRing}$ | 交换含幺环 | 保持 $1$ 的环同态 |
| $\mathbf{Vect}_k$ / $\mathbf{Mod}_R$ | $k$-向量空间 / $R$-模 | 线性映射 / $R$-模同态 |
| $\mathbf{Top}$ | 拓扑空间 | 连续映射 |
| 单对象群胚 $BG$ | 唯一一个点 $*$ | 群 $G$ 的元素（复合 = 群乘法） |

### 函子（Functor）：范畴之间的"同态"

给定两个范畴 $\mathcal{C}$ 和 $\mathcal{D}$：

- **协变函子** $F\colon \mathcal{C} \to \mathcal{D}$ 把每个对象 $X$ 映到 $F(X)$，把每个态射 $f\colon X \to Y$ 映到 $F(f)\colon F(X) \to F(Y)$，保持恒等与复合方向：$F(g \circ f) = F(g) \circ F(f)$。
- **反变函子** $F\colon \mathcal{C}^{\mathrm{op}} \to \mathcal{D}$ **反转箭头方向**：把 $f\colon X \to Y$ 映到 $F(f)\colon F(Y) \to F(X)$，且 $F(g \circ f) = F(f) \circ F(g)$。

经典例子：

- **遗忘函子** $\mathbf{Grp} \to \mathbf{Set}$、$\mathbf{CRing} \to \mathbf{Ab}$（协变，忘掉部分结构）；
- **固定左边的 Hom 函子** $\operatorname{Hom}_R(M, -)\colon \mathbf{Mod}_R \to \mathbf{Ab}$（协变：后复合 $f \circ -$）；
- **固定右边的 Hom 函子** $\operatorname{Hom}_R(-, N)\colon \mathbf{Mod}_R^{\mathrm{op}} \to \mathbf{Ab}$（**反变**：前复合 $- \circ f$）；
- **对偶空间** $(-)^* = \operatorname{Hom}_k(-, k)\colon \mathbf{Vect}_k^{\mathrm{op}} \to \mathbf{Vect}_k$（**反变**！）；
- **上同调** $H^k(-)\colon \mathbf{Top}^{\mathrm{op}} \to \mathbf{Ab}$（**反变**：连续映射 $X \to Y$ 诱导拉回 $H^k(Y) \to H^k(X)$）。

### 自然变换（Natural Transformation）：函子之间的"同态"

设 $F, G\colon \mathcal{C} \to \mathcal{D}$ 是两个协变函子。一个**自然变换** $\eta\colon F \Rightarrow G$ 对每个对象 $X \in \mathcal{C}$ 指定一个态射 $\eta_X\colon F(X) \to G(X)$，使得对每个态射 $f\colon X \to Y$，下面这个方块都交换：

$$\eta_Y \circ F(f) = G(f) \circ \eta_X.$$

如果每个 $\eta_X$ 都是同构，称 $\eta$ 为**自然同构**。

**最经典的直觉对比**：对有限维向量空间 $V$，我们有 $\dim V = \dim V^* = \dim V^{**}$。

- $V \cong V^*$ **不是自然的**：必须先挑一组基才能构造同构，换个基就变了，不与线性映射 $f\colon V \to W$ 交换；
- **双对偶** $\mathrm{ev}_V\colon V \to V^{**}$（定义 $\mathrm{ev}_V(v)(\alpha) = \alpha(v)$）则是**完全自然的同构**：不依赖任何基的选择，只靠"把向量当成泛函的求值"这一本质定义！

---

## 6. Yoneda 引理：从"内部元素"到"外部探针"

在集合论里，判断两个对象相不相同，我们拆开它们比元素。但在代数几何、拓扑或抽象范畴里，对象未必是普通的集合，或者我们想用统一视角理解它。Yoneda 引理给出了一个震撼的回答。

固定一个（局部小）范畴 $\mathcal{C}$ 和一个对象 $A \in \mathcal{C}$，定义它的**可表反变函子（Hom 函子）**：

$$h_A = \operatorname{Hom}_{\mathcal{C}}(-, A)\colon \mathcal{C}^{\mathrm{op}} \longrightarrow \mathbf{Set}, \qquad X \longmapsto \operatorname{Hom}_{\mathcal{C}}(X, A).$$

对于任意态射 $f\colon X \to Y$，诱导的映射 $h_A(f)\colon \operatorname{Hom}(Y, A) \to \operatorname{Hom}(X, A)$ 就是前复合 $g \mapsto g \circ f$。直观上，$h_A$ 记录了"所有其他对象 $X$ 能以哪些方式映入 $A$"。

### Yoneda 引理（完整陈述与 6 行证明）

**引理（Yoneda）**：设 $\mathcal{C}$ 是局部小范畴，$A \in \mathcal{C}$，$F\colon \mathcal{C}^{\mathrm{op}} \to \mathbf{Set}$ 是任意反变函子。则自然变换的集合 $\operatorname{Nat}(h_A, F)$ 与集合 $F(A)$ 之间存在**自然双射**：

$$\boxed{\;\operatorname{Nat}\bigl(\operatorname{Hom}_{\mathcal{C}}(-, A),\, F\bigr) \;\cong\; F(A).\;}$$

**证明（短到不可思议）**：

1. 给定自然变换 $\eta\colon h_A \Rightarrow F$，我们手头有一个天然的特殊元素 $\mathrm{id}_A \in h_A(A) = \operatorname{Hom}(A, A)$。定义

$$\Phi(\eta) = \eta_A(\mathrm{id}_A) \in F(A).$$

2. 反过来，给定任意元素 $x \in F(A)$，我们需要为每个对象 $X$ 造一个映射 $\Psi(x)_X\colon \operatorname{Hom}(X, A) \to F(X)$。对任意 $f\colon X \to A$，函子 $F$ 给出了反变拉回 $F(f)\colon F(A) \to F(X)$，定义

$$\Psi(x)_X(f) = F(f)(x) \in F(X).$$

检验自然性：对任意 $u\colon X \to Y$ 和 $g\colon Y \to A$，

$$\Psi(x)_X(g \circ u) = F(g \circ u)(x) = F(u)(F(g)(x)) = F(u)\bigl(\Psi(x)_Y(g)\bigr).$$

3. 检验互逆：
   - $\Phi(\Psi(x)) = \Psi(x)_A(\mathrm{id}_A) = F(\mathrm{id}_A)(x) = x$；
   - 对任意 $\eta$ 和 $f\colon X \to A$，利用 $\eta$ 对 $f$ 的自然性方块作用在 $\mathrm{id}_A$ 上：

$$\eta_X(f) = \eta_X(\mathrm{id}_A \circ f) = \eta_X(h_A(f)(\mathrm{id}_A)) = F(f)(\eta_A(\mathrm{id}_A)) = \Psi(\Phi(\eta))_X(f).$$

故 $\Phi$ 和 $\Psi$ 互为逆映射！$\square$

### 推论（Yoneda 嵌入）

把 $F$ 取成另一个对象的 Hom 函子 $h_B$，立刻得到

$$\operatorname{Nat}(h_A, h_B) \cong \operatorname{Hom}_{\mathcal{C}}(A, B), \qquad \text{从而 } \boxed{\;h_A \cong h_B \;\Longleftrightarrow\; A \cong B.\;}$$

这句哲学格言值得背下来：**完全认识一个对象 $A$，等价于完全认识所有对象 $X$ 映入 $A$ 的方式！** 换句话说，对象就是它在整个范畴关系网中投下的全部影子。

### 直接通往代数几何的两座大桥

1. **点函子（Functor of Points）**：在[代数几何第 3 章](../../algebraic-geometry/docs/03-schemes-and-functor-of-points.md)里，一个仿射概形 $X = \operatorname{Spec} A$（如圆 $A = \mathbb{Z}[x,y]/(x^2+y^2-1)$）不再只看作一串素理想，而被看作一个**从交换环范畴到集合范畴的协变函子**（即 $\mathbf{CRing}^{\mathrm{op}}$ 上的可表反变函子！）：

$$R \longmapsto X(R) = \operatorname{Hom}_{\mathbf{CRing}}(A, R) \cong \{(a, b) \in R^2 \colon a^2 + b^2 = 1\}.$$

它同时给出了圆在 $\mathbb{R}$、$\mathbb{C}$、$\mathbb{Q}$、$\mathbb{F}_p$、$\mathbb{Q}_p$、$\mathbb{A}_{\mathbb{Q}}$ 上的全部点集！由 Yoneda 引理，这个函子不丢任何信息——**它和概形 $X$ 本身完全等价**。
2. **Grothendieck 动机（Motives）**：既然一个几何对象 $X$ 可以由映射它的方式来刻画，Grothendieck 更进一步：把代数簇之间的普通映射升级为"代数闭链/对应（correspondences）"，再通过范畴构造（Karoubi 完备化等）造出一个普适线性范畴——**动机范畴**（见[代数几何第 7 章](../../algebraic-geometry/docs/07-grothendieck-motives.md)），让奇异上同调、de Rham 上同调、$\ell$-进平展上同调统统成为从动机范畴出发的"实现函子"！

---

## 7. 小结

- 交换环 $R$ 上的模统一了向量空间（$R=k$）、阿贝尔群（$R=\mathbb{Z}$）和带单个算子的向量空间（$R=k[x]$）；PID 上有限生成模可分解为自由部分与挠部分之和。
- 张量积 $M \otimes_R N$ 通过泛性质把双线性映射线性化，是做基扩张（复化 $V \otimes_{\mathbb{Q}} \mathbb{C}$、杀挠 $M \otimes_{\mathbb{Z}} \mathbb{Q}$、模 $p$ 约化 $M \otimes_R (R/I)$）的标准工具。
- 正合列要求 $\ker g = \operatorname{im} f$；链复形放宽为 $\operatorname{im} d_{n+1} \subseteq \ker d_n$，其同调 $H_n = \ker d_n / \operatorname{im} d_{n+1}$ 度量偏离正合的程度。
- 范畴 = 对象 + 态射；函子 = 范畴之间的协变/反变映射；自然变换 = 函子之间不依赖人为选择的映射。
- Yoneda 引理 $\operatorname{Nat}(h_A, F) \cong F(A)$ 证明了对象完全由所有对象映入它的方式决定——这正是概形"点函子" $R \mapsto X(R)$ 的理论基石。

---

## 自检问题

**1.** 证明有理数加群 $\mathbb{Q}$ 作为 $\mathbb{Z}$-模不是自由模，也不是挠模（说明它卡在自由模和挠模之间的"无挠但非自由"地带）。

<details markdown="1"><summary>点击显示答案</summary>

1. **不是挠模**：对任意非零 $q \in \mathbb{Q}$ 和非零整数 $n \in \mathbb{Z}$，都有 $nq \neq 0$，故 $\mathbb{Q}$ 甚至没有任何非零挠元（它是无挠模）。
2. **不是自由模**：任何两个非零有理数 $\frac{a}{b}, \frac{c}{d} \in \mathbb{Q}$ 都是 $\mathbb{Z}$-线性相关的，因为 $(bc)\cdot\frac{a}{b} - (ad)\cdot\frac{c}{d} = 0$（系数非零）。因此任何自由子集至多只有 $1$ 个元素。如果 $\mathbb{Q}$ 是自由 $\mathbb{Z}$-模，它只能同构于 $\mathbb{Z}$（即循环群，由单个分数 $\frac{a}{b}$ 生成）。但 $\frac{a}{2b} \in \mathbb{Q}$ 不是 $\frac{a}{b}$ 的整数倍，矛盾！故 $\mathbb{Q}$ 不是自由 $\mathbb{Z}$-模。

</details>

**2.** 计算 $(\mathbb{Z}/6\mathbb{Z}) \otimes_{\mathbb{Z}} (\mathbb{Z}/10\mathbb{Z})$ 和 $(\mathbb{Z}/6\mathbb{Z}) \otimes_{\mathbb{Z}} \mathbb{Q}$，写出关键步。

<details markdown="1"><summary>点击显示答案</summary>

1. 因为 $\gcd(6, 10) = 2$，存在 $2 \cdot 6 + (-1) \cdot 10 = 2$。于是对任意 $a \otimes b$，

$$2(a \otimes b) = 2(6a \otimes b) - (a \otimes 10b) = 0.$$

结合双线性映射 $(a\bmod 6, b\bmod 10) \mapsto ab \bmod 2$ 诱导的逆映射，得

$$(\mathbb{Z}/6\mathbb{Z}) \otimes_{\mathbb{Z}} (\mathbb{Z}/10\mathbb{Z}) \cong \mathbb{Z}/2\mathbb{Z}.$$

2. 在 $(\mathbb{Z}/6\mathbb{Z}) \otimes_{\mathbb{Z}} \mathbb{Q}$ 中，任意纯张量满足

$$a \otimes q = a \otimes \left(6 \cdot \frac{q}{6}\right) = (6a) \otimes \frac{q}{6} = 0 \otimes \frac{q}{6} = 0.$$

故整个张量积是零模：$(\mathbb{Z}/6\mathbb{Z}) \otimes_{\mathbb{Z}} \mathbb{Q} = 0$。

</details>

**3.** 把短正合列 $0 \to \mathbb{Z} \xrightarrow{\times 2} \mathbb{Z} \to \mathbb{Z}/2\mathbb{Z} \to 0$ 张量上 $\mathbb{Z}/2\mathbb{Z}$，检查结果是否仍然正合。它揭示了张量积函子的什么性质？

<details markdown="1"><summary>点击显示答案</summary>

利用 $\mathbb{Z} \otimes_{\mathbb{Z}} (\mathbb{Z}/2\mathbb{Z}) \cong \mathbb{Z}/2\mathbb{Z}$ 和 $(\mathbb{Z}/2\mathbb{Z}) \otimes_{\mathbb{Z}} (\mathbb{Z}/2\mathbb{Z}) \cong \mathbb{Z}/2\mathbb{Z}$，张量后的序列变为：

$$0 \longrightarrow \mathbb{Z}/2\mathbb{Z} \xrightarrow{\;\times 2\;} \mathbb{Z}/2\mathbb{Z} \xrightarrow{\;\mathrm{id}\;} \mathbb{Z}/2\mathbb{Z} \longrightarrow 0.$$

第一个非平凡映射 $\times 2$ 在 $\mathbb{Z}/2\mathbb{Z}$ 上是**零映射**！因此它在左端**不再是单射**（$\ker(\times 2) = \mathbb{Z}/2\mathbb{Z} \neq 0$），序列在左侧失去正合性；但中间 $\ker(\mathrm{id}) = 0 = \operatorname{im}(\times 2)$ 和右侧满射依然正合。

这揭示了一般事实：**张量积函子 $- \otimes_R N$ 是右正合的，但未必左正合**！度量它左侧失效程度的导出函子正是同调代数里的 $\operatorname{Tor}_1^R(-, N)$。

</details>

**4.** 设 $k$ 是域。对有限维向量空间 $V$，定义 $\mathrm{ev}_V\colon V \to V^{**}$ 为 $\mathrm{ev}_V(v)(\alpha) = \alpha(v)$（$\alpha \in V^*$）。显式证明 $\mathrm{ev}$ 是从恒等函子 $\mathrm{Id}_{\mathbf{Vect}_k}$ 到双对偶函子 $(-)^{**}$ 的自然变换。

<details markdown="1"><summary>点击显示答案</summary>

首先记住反变对偶函子对线性映射 $f\colon V \to W$ 的作用：$f^*\colon W^* \to V^*$ 定义为 $(f^*(\beta))(v) = \beta(f(v))$（$\beta \in W^*$）。再对偶一次得到协变作用 $f^{**}\colon V^{**} \to W^{**}$：

$$\bigl(f^{**}(\Phi)\bigr)(\beta) = \Phi(f^*(\beta)) \qquad (\Phi \in V^{**},\;\beta \in W^*).$$

现在检验自然性方块 $f^{**} \circ \mathrm{ev}_V = \mathrm{ev}_W \circ f$：任取 $v \in V$ 和 $\beta \in W^*$，

$$\bigl(f^{**}(\mathrm{ev}_V(v))\bigr)(\beta) = \mathrm{ev}_V(v)(f^*(\beta)) = (f^*(\beta))(v) = \beta(f(v)) = \bigl(\mathrm{ev}_W(f(v))\bigr)(\beta).$$

由于对所有 $v \in V$ 与 $\beta \in W^*$ 均成立，故 $f^{**} \circ \mathrm{ev}_V = \mathrm{ev}_W \circ f$，自然性得证。（在有限维情况下 $\mathrm{ev}_V$ 还逐点是双射，故为自然同构。）

</details>

**5.** 设 $A = \mathbb{Z}[x, y]/(x^2 + y^2 - 1)$。证明圆的"点函子"在任意交换含幺环 $R$ 上满足

$$\operatorname{Hom}_{\mathbf{CRing}}\bigl(\mathbb{Z}[x, y]/(x^2 + y^2 - 1),\, R\bigr) \cong \{\,(a, b) \in R^2 \colon a^2 + b^2 = 1\,\},$$

并说明这如何与 Yoneda 引理和圆在 $\mathbb{F}_p$ 上的点数联系起来。

<details markdown="1"><summary>点击显示答案</summary>

由多项式环的泛性质，保持 $1$ 的环同态 $\tilde{\varphi}\colon \mathbb{Z}[x, y] \to R$ 与有序对 $(a, b) = (\tilde{\varphi}(x), \tilde{\varphi}(y)) \in R^2$ 一一对应（因为 $\mathbb{Z}$ 是 $\mathbf{CRing}$ 的初始对象，整数系数被唯一固定）。

再由商环的泛性质，$\tilde{\varphi}$ 通过商环 $A = \mathbb{Z}[x,y]/(x^2+y^2-1)$ 分解，当且仅当它把理想生成元 $x^2+y^2-1$ 映到 $0$，即

$$\tilde{\varphi}(x^2 + y^2 - 1) = a^2 + b^2 - 1 = 0 \iff a^2 + b^2 = 1.$$

于是 $\varphi \mapsto (\varphi(\bar{x}), \varphi(\bar{y}))$ 建立双射，且关于环同态 $R \to S$ 是自然的。

联系：在反对范畴 $\mathbf{CRing}^{\mathrm{op}}$（即仿射概形范畴 $\mathbf{Aff}$）里，这个函子恰好就是圆概形 $X = \operatorname{Spec} A$ 的 Hom 函子 $h_X$。由 Yoneda 引理，这个"给每个环 $R$ 输出方程在 $R$ 中解集"的规则无损地唯一确定了圆概形本身；特别地取 $R = \mathbb{F}_p$ 就得到统计圆的 Hasse–Weil Zeta 函数所需的模 $p$ 点数！

</details>

---

## 参考

- Dummit & Foote, *Abstract Algebra*, 第 10 章（Modules，10.1–10.5）与第 12 章（Modules over a PID）。
- Mac Lane, *Categories for the Working Mathematician*, 第 I–III 章（Yoneda 引理经典源头）。
- Leinster, *Basic Category Theory*, 第 1–4 章（清晰友好，非常适合工科背景自学）。
- Eisenbud & Harris, *The Geometry of Schemes*, 第 VI 章（Functor of Points）。
