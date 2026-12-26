# Weil 上同调与 $\ell$-进平展上同调导览

> 路线图位置：代数几何第 6 章  
> 前置知识：[Weil 猜想](./05-weil-conjectures.md)、[同调与上同调](../../topology/docs/03-homology-and-cohomology.md)、[Lefschetz 不动点定理](../../topology/docs/04-lefschetz-fixed-point-theorem.md)、[Galois 理论](../../abstract-algebra/docs/05-galois-theory.md)  
> 学习目标：理解为何有限域上必须寻找全新的上同调理论；掌握 Weil 上同调公理与 Lefschetz 迹公式如何直接推出 Weil 猜想；建立平展态射与 $\ell$-进平展上同调 $H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)$ 的清晰直觉；亲手算透最具体的实例——椭圆曲线的 Tate 模 $T_\ell(E)$ 及绝对 Galois 群作用；读懂 $L(H^k(X), s)$ 的完整定义。

---

## 1. 一句话总结

为了让 Lefschetz 迹公式在有限域 $\mathbb{F}_p$ 上复活，Grothendieck 用“代数覆盖空间”（平展态射）替代开集，造出了 $\ell$-进平展上同调 $H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)$（$\ell \neq p$）：它不仅复刻了复奇异上同调的全部骨架，还天然携带绝对 Galois 群 $G_\mathbb{Q}$ 的线性表示，直接把每个 $L(H^k(X), s)$ 精确定义为 Frobenius 特征多项式的欧拉乘积。

---

## 2. 为什么需要全新的代数上同调？

在[第 5 章](./05-weil-conjectures.md)里，Weil 敏锐地察觉到：**有限域上的点计数长得太像拓扑学里的 [Lefschetz 不动点定理](../../topology/docs/04-lefschetz-fixed-point-theorem.md)了！**

原因在于：在特征 $p$ 的代数闭包 $\overline{\mathbb{F}}_p$ 上，存在 **Frobenius 态射** $F_q\colon X \to X$（把每个局部坐标 $x$ 送到 $x^q$）。而方程 $x^q = x$ 的解恰好就是 $\mathbb{F}_q$ 的全部元素！因此：

$$X(\mathbb{F}_{q^n}) = \operatorname{Fix}(F_q^n) = \text{（}F_q^n \text{ 的不动点集合）}!$$

如果有限域上的簇也有一套“类似复奇异上同调的理论 $H^k(X)$”，那么由 Lefschetz 迹公式，我们就会立刻得到：

$$\lvert X(\mathbb{F}_{q^n}) \rvert = \sum_{k=0}^{2d} (-1)^k \operatorname{Tr}\!\left((F_q^*)^n \;\middle\lvert\; H^k(X)\right)!$$

问题是，手边现有的两套上同调**全部阵亡**：

1. **奇异上同调（Singular cohomology）失效**：它需要从连续单形 $\Delta^k \subset \mathbb{R}^{k+1}$ 到空间的连续映射。在有限域 $\mathbb{F}_p$ 上根本没有实数区间 $[0, 1]$，无法定义奇异单形。
2. **Zariski 拓扑上的常数层上同调彻底坍塌**：在任何不可约代数簇 $X$ 上，Zariski 拓扑太粗——任意两个非空开集 $U, V$ 的交集必非空且仍连通！因此常数层 $\underline{A}$ 满足：对任意非空开集 $U \subseteq V$，限制映射 $\underline{A}(V) = A \xrightarrow{\mathrm{id}} A = \underline{A}(U)$ 总是**满射**（即 $\underline{A}$ 是“松弛层 / flasque sheaf”）。而层论的基本定理表明，松弛层的高阶上同调全部为零：

$$H^k_{\mathrm{Zar}}(X, \underline{A}) = 0 \qquad (\forall k \gt 0)!$$

所以，我们要找的是一个**既纯代数（能在特征 $p$ 上定义），又比 Zariski 拓扑更精细**的新上同调理论！

---

## 3. Weil 上同调公理与 Lefschetz 迹公式

Weil 把他梦想中的理论抽象成一套公理，称为 **Weil 上同调理论（Weil cohomology theory）**：它是从代数闭域 $\overline{k}$ 上的光滑射影簇范畴到分次向量空间（系数取某个**特征 $0$ 域** $K$）的反变函子 $X \mapsto H^*(X) = \bigoplus_{k=0}^{2d} H^k(X)$，满足：

| 公理 | 内容（$X$ 光滑射影、维数 $d$） |
| :--- | :--- |
| **有限维与截断** | 每个 $H^k(X)$ 是有限维 $K$-向量空间，且 $k \lt 0$ 或 $k \gt 2d$ 时为零；若 $X$ 连通，$H^0(X) \cong K$，$H^{2d}(X) \cong K$（带迹映射 $\operatorname{tr}\colon H^{2d}(X) \xrightarrow{\sim} K$） |
| **Poincaré 对偶** | 杯积配对 $H^k(X) \times H^{2d-k}(X) \to H^{2d}(X) \cong K$ 非退化，故 $H^{2d-k}(X) \cong H^k(X)^\vee$（计入 Tate 扭转记作 $H^k(X)^\vee(-d)$） |
| **Künneth 公式** | $H^n(X \times Y) \cong \bigoplus_{i+j=n} H^i(X) \otimes_K H^j(Y)$ |
| **循环类映射** | 存在环同态 $\mathrm{cl}\colon \mathrm{CH}^r(X) \to H^{2r}(X)$（把余维 $r$ 代数闭链映到 $H^{2r}$），将交乘积映成杯积 |
| **弱/强 Lefschetz** | 超平面截面的拉回与杯积具有经典复流形上的同构与单射性质（证明 Deligne 定理的关键工具） |

### 3.1 直接推导：Weil 上同调 $\implies$ 猜想 1（有理性）与猜想 2（函数方程）

只需两步纯线性代数！

**第一步：从 Lefschetz 迹公式推出有理性。**  
由于 $F_q$ 的微分在特征 $p$ 下恒为 $0$（$d(x^q) = q x^{q-1} dx = 0$），Frobenius 的图 $\Gamma_{F_q^n}$ 与对角线 $\Delta$ 在 $X \times X$ 中**处处横截相交**，因此每个不动点的交重数恰好为 $1$，交数等于点数 $\lvert X(\mathbb{F}_{q^n}) \rvert$。结合 Künneth 公式与 Poincaré 对偶，可得 **Lefschetz 迹公式**：

$$\lvert X(\mathbb{F}_{q^n}) \rvert = \sum_{k=0}^{2d} (-1)^k \operatorname{Tr}\!\left((F_q^*)^n \;\middle\lvert\; H^k(X)\right).$$

现在用一条 3 行就能证完的线性代数恒等式：对于任意有限维算子 $A$（设其在 $\overline{K}$ 中特征值为 $\alpha_1, \dots, \alpha_b$），有 $\operatorname{Tr}(A^n) = \sum_{i=1}^b \alpha_i^n$，故

$$\begin{aligned}
\exp\!\left(\sum_{n \ge 1} \frac{\operatorname{Tr}(A^n)}{n} T^n\right)
&= \exp\!\left(\sum_{i=1}^b \sum_{n \ge 1} \frac{(\alpha_i T)^n}{n}\right) \\
&= \exp\!\left(-\sum_{i=1}^b \ln(1 - \alpha_i T)\right)
= \prod_{i=1}^b \frac{1}{1 - \alpha_i T}
= \frac{1}{\det(I - T A)}.
\end{aligned}$$

把 $A = F_q^*\vert_{H^k(X)}$ 代入 $Z(X, T)$ 的定义，**有理性瞬间诞生**：

$$\boxed{\;Z(X, T) = \prod_{k=0}^{2d} \det\!\left(I - T\, F_q^* \;\middle\lvert\; H^k(X)\right)^{(-1)^{k+1}}.\;}$$

于是 $P_k(T) = \det\!\left(I - T\, F_q^* \;\middle\lvert\; H^k(X)\right)$ 就是 Frobenius 在 $H^k(X)$ 上的反特征多项式，且 $\deg P_k = \dim_K H^k(X)$！

**第二步：从 Poincaré 对偶推出函数方程。**  
由于 $F_q$ 是度数 $q^d$ 的态射，$F_q^*$ 在 $H^{2d}(X)$ 上表现为乘以 $q^d$。由 Poincaré 对偶配对的兼容性，对任意 $\alpha \in H^k(X)$ 与 $\beta \in H^{2d-k}(X)$ 有

$$\langle F_q^* \alpha,\; F_q^* \beta \rangle = q^d \langle \alpha,\; \beta \rangle.$$

所以如果 $\alpha_i$ 是 $F_q^*$ 在 $H^k(X)$ 上的特征值，那么 **$q^d / \alpha_i$** 正是 $F_q^*$ 在 $H^{2d-k}(X)$ 上的特征值！这立刻把 $P_k(1/(q^d T))$ 与 $P_{2d-k}(T)$ 联系起来，乘在一起恰好得到猜想 2 的函数方程（见[第 5 章自检题 1](./05-weil-conjectures.md)的同款计算）。

---

## 4. Grothendieck 的突破：平展态射与 $\ell$-进平展上同调

Zariski 拓扑之所以太粗，是因为“允许的测试邻域”仅限于空间里的**开子集**。Grothendieck 问了一个震撼性的问题：**如果允许“覆盖空间”也充当“开集”呢？**

### 4.1 平展态射 = 代数版的局部同胚 / 覆盖空间

在微分流形里，一个映射 $f\colon U \to X$ 是局部微分同胚，当且仅当它的 Jacobian 矩阵处处可逆。把这一概念纯代数化（用“平坦 + 非分歧”，光滑情形下恰好就是 **Jacobian 可逆**），就得到**平展态射（étale morphism）**！

**最直观的原型**：取 $X = \mathbb{A}^1 \setminus \{0\} = \operatorname{Spec} k[t, t^{-1}]$（挖掉原点的直线，在 $\mathbb{C}$ 上是 $\mathbb{C}^\times$），考虑 $n$ 次幂映射：

$$f\colon \mathbb{A}^1 \setminus \{0\} \longrightarrow \mathbb{A}^1 \setminus \{0\}, \qquad x \longmapsto x^n.$$

求导得 Jacobian 为 $\frac{d(x^n)}{dx} = n x^{n-1}$。
- 当 **$x \neq 0$ 且 $\operatorname{char}(k) \nmid n$** 时，$n x^{n-1} \neq 0$ 处处可逆，因此 $f$ 是**平展态射**——它就是 $\mathbb{C}^\times$ 上 $n$ 叶覆盖空间 $z \mapsto z^n$ 的纯代数化身！
- **如果包含 $x = 0$**：在 $x = 0$ 处导数为 $0$（$n$ 条枝干挤到一起，发生**分歧**），就不是平展的。
- **如果 $\operatorname{char}(k) = p$ 且 $p \mid n$**：导数 $n x^{n-1} \equiv 0$ **处处为零**！这提前剧透了为什么下面必须选素数 **$\ell \neq p$**！

### 4.2 平展站点与为何必须取 $\ell$-进极限 $\mathbb{Q}_\ell$

Grothendieck 把“拓扑空间”推广为**平展站点（étale site）$X_{\text{ét}}$**：
- 把“开集 $U \subseteq X$”替换为“平展态射 $U \to X$”；
- 把“开集交 $U \cap V$”替换为“纤维积 $U \times_X V$”；
- 把“开覆盖 $\{U_i\}$”替换为“联合满射的平展态射族 $\{U_i \to X\}$”。

在这套新拓扑上，常数层不再松弛，我们可以对任意有限阿贝尔群 $A$ 定义平展层上同调 $H^k_{\text{ét}}(X_{\overline{k}}, A)$。但要变成特征 $0$ 系数的 Weil 上同调，还有最后两步关键构造：

1. **为什么选 $\ell \neq p$ 的有限系数 $\mathbb{Z}/\ell^n\mathbb{Z}$？**  
   如果直接用特征 $0$ 常数层 $\mathbb{Q}$ 或 $\mathbb{Z}$，由于它们与平展拓扑上的挠现象脱节，得到的仍不是正确维数（例如在光滑曲线上 $H^1_{\text{ét}}(X, \mathbb{Z}) = 0$！）。而在特征 $p$ 下用 $\mathbb{Z}/p^n\mathbb{Z}$ 又会因为刚才看到的“$p$ 次幂导数为 $0$”而崩塌（例如椭圆曲线的 $p$-挠点个数最多为 $p$，永远凑不够 $p^2$ 个）。唯有选取一个与特征 $p$ 互素的素数 **$\ell \neq p$**，使用 $\mathbb{Z}/\ell^n\mathbb{Z}$，平展覆盖才能给出正确的几何秩！
2. **取逆向极限再张量 $\mathbb{Q}_\ell$**：

$$\boxed{\;H^k_{\text{ét}}(X_{\overline{k}}, \mathbb{Z}_\ell) := \varprojlim_{n \ge 1} H^k_{\text{ét}}(X_{\overline{k}}, \mathbb{Z}/\ell^n\mathbb{Z}), \qquad H^k_{\text{ét}}(X_{\overline{k}}, \mathbb{Q}_\ell) := H^k_{\text{ét}}(X_{\overline{k}}, \mathbb{Z}_\ell) \otimes_{\mathbb{Z}_\ell} \mathbb{Q}_\ell.\;}$$

这里 $\mathbb{Z}_\ell = \varprojlim_n \mathbb{Z}/\ell^n\mathbb{Z}$ 是 $\ell$-进整数环，$\mathbb{Q}_\ell = \operatorname{Frac}(\mathbb{Z}_\ell)$ 是 $\ell$-进数域（一个**特征 $0$** 的域！）。

Artin 与 Grothendieck 证明：$H^*_{\text{ét}}(X_{\overline{k}}, \mathbb{Q}_\ell)$（对任意 $\ell \neq \operatorname{char}(k)$）**精确满足全部 Weil 上同调公理**！

> **提示** · **理解 John Baez 博客里 "where we use algebraic numbers as coefficients" 的含义**：  
> 严格地说，平展上同调的自然系数域是 $\ell$-进数域 $\mathbb{Q}_\ell$（对不同的 $\ell$ 表面上是不同的域）。但是：
> 1. Deligne 证明每个好素数处 Frobenius 的特征多项式 $P_{k,p}(T)$ 是**整系数多项式**，且**不依赖于 $\ell$**！
> 2. 它的所有特征值 $\alpha_{k,i}(p)$ 都是**代数整数**（属于 $\overline{\mathbb{Q}}$），而代数闭包 $\overline{\mathbb{Q}}$ 可以同时嵌入 $\mathbb{C}$ 与每个 $\overline{\mathbb{Q}}_\ell$ 中，使我们能够在不同的 $\ell$ 之间和复数上同调之间统一比较这些特征值！

---

## 5. 最具体的实例：椭圆曲线的 Tate 模 $T_\ell(E)$

抽象的 $\ell$-进上同调听起来像太空机器，但在**椭圆曲线 $E$** 上，它完全可以用大二群论看得清清楚楚！

设 $E$ 是域 $k$ 上的椭圆曲线，选素数 $\ell \neq \operatorname{char}(k)$。在[第 2 章](./02-curves-elliptic-curves-abelian-varieties.md)里我们知道，复椭圆曲线 $E(\mathbb{C}) \cong \mathbb{C}/\Lambda \cong (\mathbb{R}/\mathbb{Z})^2$ 是二维环面，因此它的 $\ell^n$-挠点子群（满足 $\ell^n P = O$ 的点）同构于 $(\frac{1}{\ell^n}\mathbb{Z}/\mathbb{Z})^2 \cong (\mathbb{Z}/\ell^n\mathbb{Z})^2$。

奇迹在于：对于**任意**域 $k$（只要 $\ell \neq \operatorname{char}(k)$），在代数闭包 $\overline{k}$ 上同样成立：

$$E[\ell^n](\overline{k}) \cong (\mathbb{Z}/\ell^n\mathbb{Z})^2.$$

乘以 $\ell$ 给出满群同态 $E[\ell^{n+1}](\overline{k}) \xrightarrow{[\ell]} E[\ell^n](\overline{k})$。把所有层级串成一个逆向系统，定义椭圆曲线的 **$\ell$-进 Tate 模（Tate module）**：

$$\boxed{\;T_\ell(E) := \varprojlim_{n \ge 1} E[\ell^n](\overline{k}) \cong \mathbb{Z}_\ell^2, \qquad V_\ell(E) := T_\ell(E) \otimes_{\mathbb{Z}_\ell} \mathbb{Q}_\ell \cong \mathbb{Q}_\ell^2.\;}$$

一个元素就是一串相容的挠点序列 $(P_1, P_2, P_3, \dots)$，满足 $P_1 \in E[\ell]$ 且 $\ell P_{n+1} = P_n$。

它与平展上同调的精确关系是什么？直观上，$E[\ell^n]$ 对应第一**同调**群 $H_1(E, \mathbb{Z}/\ell^n\mathbb{Z})$（复环面上 $H_1(\mathbb{C}/\Lambda, \mathbb{Z}) = \Lambda$，模 $\ell^n$ 正好同构于 $\frac{1}{\ell^n}\Lambda / \Lambda = E[\ell^n]$！）。取对偶就得到第一**上同调**群：

$$\boxed{\;H^1_{\text{ét}}(E_{\overline{k}}, \mathbb{Q}_\ell) \cong V_\ell(E)^\vee = \operatorname{Hom}_{\mathbb{Q}_\ell}(V_\ell(E), \mathbb{Q}_\ell) \cong \mathbb{Q}_\ell^2.\;}$$

### 5.1 亲眼看见 $G_\mathbb{Q}$ 如何作用，以及 Frobenius 迹为什么是 $a_p$

设 $E$ 定义在 $\mathbb{Q}$ 上（由整系数 Weierstrass 方程给出）。取绝对 Galois 群 $G_\mathbb{Q} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ 中的任意域自同构 $\sigma \in G_\mathbb{Q}$。把 $\sigma$ 逐坐标作用在点 $P = (x, y) \in E[\ell^n](\overline{\mathbb{Q}})$ 上：

$$\sigma(P) = (\sigma(x), \sigma(y)).$$

因为椭圆曲线方程和群律加法公式全是**有理系数**，$\sigma(P)$ 仍在 $E[\ell^n](\overline{\mathbb{Q}})$ 中，并且 $\sigma$ 保持群加法和 $[\ell]$ 映射！这就自然诱导出一个连续的二维 $\ell$-进 Galois 表示：

$$\rho_{E, \ell}\colon G_\mathbb{Q} \longrightarrow \operatorname{GL}(T_\ell(E)) \cong \operatorname{GL}_2(\mathbb{Z}_\ell) \subset \operatorname{GL}_2(\mathbb{Q}_\ell).$$

现在看**好约化素数 $p \neq \ell$** 处发生什么！此时表示在 $p$ 处非分歧（惰性群 $I_p$ 作用平凡），且由约化同构 $T_\ell(E) \xrightarrow{\sim} T_\ell(E_p)$，算术 Frobenius 元 $\mathrm{Frob}_p^{\text{arith}} \in G_\mathbb{Q}$ 在 $T_\ell(E)$ 上的作用恰好就是 $E_p$ 上的 $p$ 次幂 Frobenius 自同态 $\phi_p\colon (x, y) \mapsto (x^p, y^p)$。设它在一个 $\mathbb{Z}_\ell$-基下写作 $2 \times 2$ 矩阵 $M_p \in \operatorname{GL}_2(\mathbb{Z}_\ell)$：

1. **行列式**：由 Weil 配对 $e_\ell\colon T_\ell(E) \times T_\ell(E) \to \mathbb{Z}_\ell(1) = \varprojlim \mu_{\ell^n}$ 以及 $\mathrm{Frob}_p^{\text{arith}}(\zeta) = \zeta^p$（等价于 $\deg(\phi_p) = p$），得

$$\det(M_p) = p.$$

2. **迹**：因为 $\phi_p - 1$ 的微分为 $0 - 1 = -1 \neq 0$（可分自同态），它的核大小恰好等于它的次数！而 $\ker(\phi_p - 1)$ 正是 $E_p(\mathbb{F}_p)$。由 $2 \times 2$ 矩阵恒等式 $\det(M - I) = \det(M) - \operatorname{Tr}(M) + 1$（以及 $\det(M_p - I) = \deg(\phi_p - 1)$）：

$$\lvert E_p(\mathbb{F}_p) \rvert = \det(M_p - I) = p + 1 - \operatorname{Tr}(M_p) \implies \boxed{\;\operatorname{Tr}(M_p) = p + 1 - \lvert E_p(\mathbb{F}_p) \rvert = a_p.\;}$$

> **注记** · **算术 Frobenius vs 几何 Frobenius 的细微对照**：  
> 在 $\mathbb{Q}_\ell(1) = T_\ell(\mathbb{G}_m)$ 上，算术 Frobenius $\mathrm{Frob}_p^{\text{arith}}$ 作用为乘以 $p$；故在 $H^2_{\text{ét}}(\mathbb{P}^1) = \mathbb{Q}_\ell(-1) = \mathbb{Q}_\ell(1)^\vee$ 上，它作用为乘以 $p^{-1}$，而它的逆——**几何 Frobenius** $\mathrm{Frob}_p^{\text{geom}} = (\mathrm{Frob}_p^{\text{arith}})^{-1}$——才作用为乘以 $p$（精确对应拉回 $F_p^*$）！  
> 同理，在 $H^1_{\text{ét}}(E_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell) = V_\ell(E)^\vee$ 上，**几何 Frobenius $\mathrm{Frob}_p^{\text{geom}}$** 的作用与 $M_p$ 的特征值完全相同（和为 $a_p$、积为 $p$、模长为 $\sqrt{p}$），于是：
>
> $$\det\!\left(I - T\, \mathrm{Frob}_p^{\text{geom}} \;\middle\lvert\; H^1_{\text{ét}}(E_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)\right) = 1 - a_p T + p T^2!$$

就这样，我们在完全不用任何抽象层论黑箱的前提下，亲眼看见了 $L(E, s)$ 的第 $p$ 个因子就是 $2 \times 2$ 矩阵的特征多项式！

---

## 6. 比较定理与 $L(H^k(X), s)$ 的完整定义

对定义在 $\mathbb{Q}$ 上的任意光滑射影簇 $X$，有两座横跨复几何与算术几何的桥梁：

1. **Artin 比较定理**（把 $\ell$-进平展上同调连回复拓扑奇异上同调）：对任意嵌入 $\overline{\mathbb{Q}} \hookrightarrow \mathbb{C}$ 和任意素数 $\ell$，

$$H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell) \otimes_{\mathbb{Q}_\ell} \mathbb{C} \;\cong\; H^k_{\mathrm{sing}}(X(\mathbb{C}), \mathbb{Q}) \otimes_\mathbb{Q} \mathbb{C}.$$

2. **光滑与真基变换定理**（把特征 $0$ 连到好约化特征 $p$）：对任意好约化素数 $p$ 与任意 $\ell \neq p$，

$$H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell) \;\cong\; H^k_{\text{ét}}((X_p)_{\overline{\mathbb{F}}_p}, \mathbb{Q}_\ell),$$

且该同构将 $G_\mathbb{Q}$ 中的几何 Frobenius $\mathrm{Frob}_p^{\text{geom}}$ 作用精确对应到 $X_p$ 上 Frobenius 的拉回 $F_p^*$！

现在我们终于可以写出**包含全部素数（好素数 + 坏素数）的 $L(H^k(X), s)$ 的完整严格定义**！对于每个素数 $p \in \mathcal{P}$，取分解群 $D_p \subset G_\mathbb{Q}$ 与其惰性子群 $I_p \triangleleft D_p$（商群 $D_p/I_p \cong G_{\mathbb{F}_p}$ 由 $\mathrm{Frob}_p^{\text{geom}}$ 拓扑生成），另选一个素数 $\ell \neq p$，令 $V_\ell := H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)$，取惰性不变子空间 $V_\ell^{I_p}$：

$$\boxed{\;L(H^k(X), s) := \prod_{p \in \mathcal{P}} \det\!\left(I - p^{-s}\,\mathrm{Frob}_p^{\text{geom}} \;\middle\lvert\; H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)^{I_p}\right)^{-1}.\;} $$

- 当 $p$ 是**好约化素数**时，表示在 $p$ 处非分歧，惰性群作用平凡，$V_\ell^{I_p} = V_\ell$，这就精确还原了第 5 章的 $P_{k,p}(p^{-s})^{-1}$！
- 当 $p$ 是**坏约化素数**时，$V_\ell^{I_p}$ 是 $V_\ell$ 的真子空间，给出修正后的低次局部因子（例如对半稳定/乘性坏约化椭圆曲线，给出 $(1 \mp p^{-s})^{-1}$；对加性坏约化，给出 $1$）。
- **独立性猜想**：该局部因子被猜想与辅助素数 $\ell \neq p$ 的选择无关（对所有好素数、曲线、阿贝尔簇、以及坏素数处的大量情形已证明）。

---

## 7. 小结

1. **为什么需要新上同调**：复奇异上同调无法用于特征 $p$；Zariski 拓扑太粗，不可约簇上常数层的高阶上同调恒为零。
2. **Weil 上同调与 Lefschetz 迹公式**：一旦有一套满足 Poincaré 对偶、Künneth 与 Lefschetz 迹公式的上同调，公式 $Z(X, T) = \prod_{k=0}^{2d} \det(I - T F_q^* \mid H^k(X))^{(-1)^{k+1}}$ 直接给出 Weil 猜想 1 与 2。
3. **$\ell$-进平展上同调**：用“平展态射”（如 $x \mapsto x^n$，$p \nmid n$）替代开集，选 $\ell \neq p$ 取逆向极限 $\mathbb{Z}_\ell$ 再张量 $\mathbb{Q}_\ell$，得到特征 $0$ 的 Weil 上同调 $H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)$。
4. **具体原型 $T_\ell(E)$**：椭圆曲线的 $H^1_{\text{ét}}(E_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell) \cong V_\ell(E)^\vee$ 是二维 $\mathbb{Q}_\ell$ 空间，携带 $G_\mathbb{Q}$ 作用，好素数处 Frobenius 特征多项式恰好是 $1 - a_p T + p T^2$。
5. **$L(H^k(X), s)$ 的全局公式**：用惰性不变量 $H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)^{I_p}$ 统一定义所有好素数与坏素数的局部欧拉因子。

---

## 自检问题

**1.** 证明对于任意不可约拓扑空间 $X$ 和任意阿贝尔群 $A$，常数层 $\underline{A}$ 都是松弛层（对任意开集 $U \subseteq V$，限制映射 $\underline{A}(V) \to \underline{A}(U)$ 满射），从而 $H^k_{\mathrm{Zar}}(X, \underline{A}) = 0$（$k \gt 0$）。

<details markdown="1"><summary>点击显示答案</summary>

首先回忆：非空开集 $U \subseteq X$ 在不可约空间中必然**连通**。若 $U = U_1 \sqcup U_2$ 为两个不相交非空开集的并，则 $U_1, U_2$ 也是 $X$ 中两个不相交的非空开集，故闭集 $Z_i := X \setminus U_i$ 满足 $Z_1 \cup Z_2 = X \setminus (U_1 \cap U_2) = X$，由不可约性必有 $Z_1 = X$ 或 $Z_2 = X$，即 $U_1 = \emptyset$ 或 $U_2 = \emptyset$，矛盾！

因此，对任意非空开集 $W \subseteq X$，局部常值函数必为常值，故 $\underline{A}(W) = A$；而空集上 $\underline{A}(\emptyset) = \{0\}$。检查任意开集包含 $U \subseteq V$：
- 若 $U = \emptyset$：限制映射 $\underline{A}(V) \to \{0\}$ 当然是满射；
- 若 $U \neq \emptyset$：则 $V \neq \emptyset$，限制映射就是恒等映射 $A \xrightarrow{\mathrm{id}} A$，显然是满射！

所以 $\underline{A}$ 是松弛层（flasque sheaf）。由于任何松弛层都是非循环的（acyclic，可用 Godement 分解归纳证得），故对一切 $k \gt 0$ 都有 $H^k(X, \underline{A}) = 0$。

</details>

**2.** 设 $A$ 是 $b \times b$ 矩阵，其在 $\mathbb{C}$ 中的特征值为 $\alpha_1, \dots, \alpha_b$。证明在形式幂级数 $\mathbb{C}[[T]]$ 中有

$$\exp\!\left(\sum_{n \ge 1} \frac{\operatorname{Tr}(A^n)}{n} T^n\right) = \frac{1}{\det(I - T A)},$$

并由此验证：若某算术簇的 $H^1$ 上 Frobenius 矩阵为 $A = \begin{pmatrix} 0 & -p \\ 1 & a_p \end{pmatrix}$，它给出什么局部多项式 $P_1(T)$？

<details markdown="1"><summary>点击显示答案</summary>

将 $A$ 在 $\mathbb{C}$ 上三角化（Jordan 标准形），对角元为特征值 $\alpha_1, \dots, \alpha_b$。于是：
- $A^n$ 是上三角矩阵，对角元为 $\alpha_1^n, \dots, \alpha_b^n$，故 $\operatorname{Tr}(A^n) = \sum_{i=1}^b \alpha_i^n$；
- $I - TA$ 是上三角矩阵，对角元为 $1 - \alpha_1 T, \dots, 1 - \alpha_b T$，故 $\det(I - TA) = \prod_{i=1}^b (1 - \alpha_i T)$。

代入指数：

$$\exp\!\left(\sum_{n \ge 1} \frac{\operatorname{Tr}(A^n)}{n} T^n\right) = \prod_{i=1}^b \exp\!\left(\sum_{n \ge 1} \frac{(\alpha_i T)^n}{n}\right) = \prod_{i=1}^b \exp\!\left(-\ln(1 - \alpha_i T)\right) = \prod_{i=1}^b \frac{1}{1 - \alpha_i T} = \frac{1}{\det(I - TA)}.$$

对于 $A = \begin{pmatrix} 0 & -p \\ 1 & a_p \end{pmatrix}$：

$$P_1(T) = \det(I - TA) = \det\begin{pmatrix} 1 & pT \\ -T & 1 - a_p T \end{pmatrix} = (1 - a_p T) + p T^2 = 1 - a_p T + p T^2!$$

这正好是椭圆曲线局部 Zeta 函数的分子！

</details>

**3.** 检验下列哪些态射是平展态射（说明理由）：  
(a) $f\colon \operatorname{Spec} \mathbb{C}[x] \to \operatorname{Spec} \mathbb{C}[y]$，由 $y \mapsto x^2$ 给出；  
(b) $g\colon \operatorname{Spec} \mathbb{C}[x, x^{-1}] \to \operatorname{Spec} \mathbb{C}[y, y^{-1}]$，由 $y \mapsto x^2$ 给出；  
(c) $h\colon \operatorname{Spec} \mathbb{F}_2[x, x^{-1}] \to \operatorname{Spec} \mathbb{F}_2[y, y^{-1}]$，由 $y \mapsto x^2$ 给出。

<details markdown="1"><summary>点击显示答案</summary>

三者都是光滑一维簇之间的有限态射（因此自动平坦），判断平展等价于判断导数 $dy/dx = 2x$ 在源空间上是否**处处不为零**（等价于可逆）：
- (a) 在 $x = 0$ 处 $2x = 0$，发生分歧（$y=0$ 只有重根 $x=0$，没有两个不同原像），故**不是**平展态射；
- (b) 在源空间 $\mathbb{C}[x, x^{-1}]$ 中 $2 \neq 0$ 且 $x$ 可逆，故 $2x$ 是可逆元（处处不为零），因此 $g$ **是**平展态射（经典的 $\mathbb{C}^\times \to \mathbb{C}^\times$ 二叶覆盖）；
- (c) 在特征 $2$ 下 $2x = 0$ 在源空间上**处处为零**（这是纯不可分态射，每个 $y$ 只有一个重原像），因此 $h$ **不是**平展态射！

（对照：这也是为何在特征 $2$ 里做平展上同调不能取 $\ell = 2$。）

</details>

**4.** 设椭圆曲线 $E$ 在素数 $p = 5$ 处有好约化，且满足 $\lvert E(\mathbb{F}_5) \rvert = 6$。设 $\ell \neq 5$，求 $\mathrm{Frob}_5^{\text{arith}}$ 在 $T_\ell(E) \cong \mathbb{Z}_\ell^2$ 上的迹、行列式与特征值，并验证它与 $\lvert E(\mathbb{F}_{25}) \rvert$ 的公式一致。

<details markdown="1"><summary>点击显示答案</summary>

由 $\lvert E(\mathbb{F}_5) \rvert = 5 + 1 - a_5 = 6$，得 $a_5 = 0$！（这是一条在 $p = 5$ 处**超奇异**的椭圆曲线。）
因此 $\mathrm{Frob}_5^{\text{arith}}$ 在 $T_\ell(E)$ 上的作用满足：

$$\operatorname{Tr}(M_5) = a_5 = 0, \qquad \det(M_5) = 5.$$

特征多项式为 $\lambda^2 - 0\cdot\lambda + 5 = \lambda^2 + 5 = 0$，特征值为 $\alpha_5 = i\sqrt{5}$ 和 $\bar{\alpha}_5 = -i\sqrt{5}$！（验证模长 $\lvert \alpha_5 \rvert = \sqrt{5}$。）
于是 $M_5^2$ 的特征值为 $\alpha_5^2 = -5$ 与 $\bar{\alpha}_5^2 = -5$，迹为 $-10$，行列式为 $25$。代入公式：

$$\lvert E(\mathbb{F}_{25}) \rvert = \det(M_5^2 - I) = 25 + 1 - (-10) = 36.$$

（恰好对应 $M_5^2 = -5 I$，所有 $2$ 个特征值都等于 $-5$！）

</details>

**5.** 为什么在 $L(H^k(X), s)$ 的全局定义中，坏素数 $p$ 处的局部因子要使用惰性不变量 $V_\ell^{I_p}$？请用“如果某个 Galois 表示在 $p$ 处非分歧，它的惰性群 $I_p$ 如何作用”以及椭圆曲线坏约化的三种可能维数来直观说明。

<details markdown="1"><summary>点击显示答案</summary>

对于任意素数 $p$，分解群 $D_p$ 存在短正合列 $1 \to I_p \to D_p \to G_{\mathbb{F}_p} \to 1$，其中 $G_{\mathbb{F}_p}$ 由 $\mathrm{Frob}_p^{\text{geom}}$ 拓扑生成。
- 只有当 $I_p$ 在子空间 $W$ 上作用平凡时，$\mathrm{Frob}_p^{\text{geom}}$ 在 $W$ 上的作用才是**良定义**的（否则把 Frobenius 的提升元乘上 $I_p$ 里的元素会改变矩阵与特征多项式！）。
- 因此，要从 $V_\ell$ 中提取出能良定义 $\mathrm{Frob}_p^{\text{geom}}$ 特征多项式的最大部分，自然的选择就是取**惰性不变子空间 $V_\ell^{I_p}$**！
- 当 $p$ 是好素数时，表示在 $p$ 处非分歧，即 $I_p$ 作用平凡，$V_\ell^{I_p} = V_\ell$（对椭圆曲线是 $2$ 维空间，给出二次多项式 $1 - a_p T + p T^2$）。
- 当 $p$ 是坏素数时，对椭圆曲线 $E$（$V_\ell$ 是 $2$ 维）：
  - **乘性坏约化（结点）**：$\dim V_\ell^{I_p} = 1$（几何上还留有一个环 $\mathbb{G}_m$ 的拓扑信息），$\mathrm{Frob}_p^{\text{geom}}$ 作用为 $+1$（分裂）或 $-1$（非分裂），给出局部因子 $(1 \mp p^{-s})^{-1}$；
  - **加性坏约化（尖点）**：$\dim V_\ell^{I_p} = 0$（几何上退化成一条直线 $\mathbb{A}^1$），给出局部因子 $1$。

这与 Tate 算法给出的经典椭圆曲线 $L$-函数坏素数定义**完全一致**！

</details>

---

## 参考

- Milne, *Lectures on Étale Cohomology*（平展态射、$\ell$-进上同调、Weil 猜想与比较定理）。
- Silverman, *The Arithmetic of Elliptic Curves*, Chapter III §7–8 & Chapter V §2（Tate 模 $T_\ell(E)$、Weil 配对与 Frobenius 特征多项式）。
- Serre, *Abelian $\ell$-Adic Representations and Elliptic Curves*, Chapter I（$L$-函数与惰性不变量 $V_\ell^{I_p}$）。
- Freitag & Kiehl, *Etale Cohomology and the Weil Conjecture*（Weil 上同调公理与 Deligne 证明）。
