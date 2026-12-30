# 同调代数、群上同调与谱序列入门

> 路线图位置：抽象代数 · 第四部分（同调代数与上同调工具）· 第 9 章
> 前置知识：[群、商群与群作用](01-groups-quotients-actions.md)、[群表示论基础：特征标与对偶表示](06-group-representations.md)、[模、张量积与范畴直觉](07-modules-tensors-categories.md)、[同调与上同调](../../topology/docs/03-homology-and-cohomology.md)、[伽罗瓦上同调、Selmer 群与欧拉系统](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)。
> 学习目标：从短正合列与蛇引理出发建立导函子 $\operatorname{Ext}/\operatorname{Tor}$ 与群上同调 $H^n(G, M)$ 的完整计算体系，精通 $H^2$（射影表示与中心扩张）、$H^3$（结合子与 type-I/II/III 上循环）、万有系数定理、Künneth 公式与 Bockstein 同态，并看透滤过、分次商群与谱序列如何产出“子商 $I/N$ + 扩张问题”的分类架构——直通[分类空间与 Eilenberg–MacLane 空间](../../topology/docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)、[SPT 群上同调与晶格反常](../../condensed-matter/docs/15-spt-group-cohomology-lattice-anomalies.md)及[广义对称性与高阶上同调分类](../../condensed-matter/docs/16-generalized-symmetries-statistics-classification.md)。

---

## 1. 一句话总结

**同调代数把“短正合列经由函子作用后失去的正合性”系统编码为导函子 $\operatorname{Ext}/\operatorname{Tor}$ 与群上同调 $H^n(G,M)$——其中 $H^2$ 分类射影表示与中心扩张、$H^3$ 分类对称性结合子与 't Hooft 反常、Bockstein 同态把模 $n$ 拓扑障碍提升为整系数或高一阶反常——而当问题按维数或群扩张分层时，谱序列把整座高维分类问题逐页压缩为 $E_2$ 页的子商 $I/N$ 与有限步群扩张。**

---

## 2. 从短正合列到导函子：蛇引理、投射消解与 Ext/Tor

在[第 7 章](07-modules-tensors-categories.md)我们见过正合列与链复形的预告，也在[拓扑学第 3 章](../../topology/docs/03-homology-and-cohomology.md)见过单纯复形上的同调。现在我们把这套语言提纯为适用于任意环 $R$ 上模范畴的代数引擎。下文默认 $R$ 是含幺结合环（群环 $\mathbb{Z}[G]$ 未必交换，故需区分左/右 $R$-模；交换环如 $\mathbb{Z}$ 上二者一致）。

### 2.1 链复形、上链复形与链同伦

一个（上）链复形是一串 $R$-模与模同态：

- **链复形（chain complex）** $(C_\bullet, d_\bullet)$：微分降阶 $d_n\colon C_n \to C_{n-1}$，满足 $d_{n-1} \circ d_n = 0$。第 $n$ 同调群为 $H_n(C) := \ker d_n / \operatorname{im} d_{n+1}$。
- **上链复形（cochain complex）** $(C^\bullet, \delta^\bullet)$：微分升阶 $\delta^n\colon C^n \to C^{n+1}$，满足 $\delta^{n} \circ \delta^{n-1} = 0$。第 $n$ 上同调群为 $H^n(C) := \ker \delta^n / \operatorname{im} \delta^{n-1}$。

上链复形之间的**链映射（cochain map）**是一族 $R$-模同态 $f^n\colon A^n \to B^n$，满足 $\delta_B^n \circ f^n = f^{n+1} \circ \delta_A^n$。它自动把上循环映入上循环、上边缘映入上边缘，因而诱导上同调上的同态 $f^*\colon H^n(A) \to H^n(B)$。

若两个链映射 $f, g\colon A^\bullet \to B^\bullet$ 之间存在一族降阶同态 $s^n\colon A^n \to B^{n-1}$ 满足

$$f^n - g^n = \delta_B^{n-1} \circ s^n + s^{n+1} \circ \delta_A^n,$$

则称 $f$ 与 $g$ **链同伦（chain homotopic）**。对任意上循环 $a \in \ker \delta_A^n$，有 $f^n(a) - g^n(a) = \delta_B^{n-1}(s^n(a)) \in \operatorname{im} \delta_B^{n-1}$，从而 $f^* = g^*\colon H^n(A) \to H^n(B)$。链同伦等价的复形拥有同构的上同调群。

### 2.2 蛇引理与长正合列的图追踪构造

**定理（蛇引理，Snake Lemma）**：设有 $R$-模的交换图，其上下两行正合：

- 第一行：$0 \to A' \xrightarrow{i} B' \xrightarrow{p} C' \to 0$；
- 第二行：$0 \to A'' \xrightarrow{i'} B'' \xrightarrow{p'} C'' \to 0$；
- 竖直同态：$\alpha\colon A' \to A''$，$\beta\colon B' \to B''$，$\gamma\colon C' \to C''$，满足 $\beta \circ i = i' \circ \alpha$ 且 $\gamma \circ p = p' \circ \beta$。

则存在自然的**连接同态（connecting homomorphism）** $\partial\colon \ker \gamma \to \operatorname{coker} \alpha$，使如下六项序列正合：

$$0 \to \ker \alpha \xrightarrow{\bar{i}} \ker \beta \xrightarrow{\bar{p}} \ker \gamma \xrightarrow{\partial} \operatorname{coker} \alpha \xrightarrow{\bar{i}'} \operatorname{coker} \beta \xrightarrow{\bar{p}'} \operatorname{coker} \gamma \to 0.$$

**显式“图追踪（diagram chasing）”构造 $\partial$**：

**1.** 任取 $c' \in \ker \gamma \subseteq C'$。因 $p$ 满射，取原像 $b' \in B'$ 使 $p(b') = c'$。

**2.** 向下映射得 $\beta(b') \in B''$。由交换性 $p'(\beta(b')) = \gamma(p(b')) = \gamma(c') = 0$，故 $\beta(b') \in \ker p' = \operatorname{im} i'$。

**3.** 因 $i'$ 单射，存在唯一的 $a'' \in A''$ 使得 $i'(a'') = \beta(b')$。定义 $\partial(c') := a'' + \operatorname{im}\alpha \in \operatorname{coker}\alpha$。

**4.** **良定义检验**：若另选原像 $b'_1 \in B'$ 满足 $p(b'_1) = c'$，则 $b'_1 - b' \in \ker p = \operatorname{im} i$，故存在 $a' \in A'$ 使 $b'_1 - b' = i(a')$。于是 $\beta(b'_1) - \beta(b') = \beta(i(a')) = i'(\alpha(a'))$，对应的 $a''_1 = a'' + \alpha(a')$ 与 $a''$ 在 $\operatorname{coker}\alpha = A''/\operatorname{im}\alpha$ 中相等。

**5.** **正合性核心验证（以 $\ker \gamma \xrightarrow{\partial} \operatorname{coker} \alpha$ 处为例）**：若 $c' = p(b')$ 且 $b' \in \ker \beta$，则 $\beta(b') = 0 \implies a'' = 0 \implies \partial(c') = 0$。反之若 $\partial(c') = 0$，则 $a'' = \alpha(a')$ 对某 $a' \in A'$ 成立；令 $\tilde{b}' = b' - i(a')$，立得 $p(\tilde{b}') = p(b') = c'$ 且 $\beta(\tilde{b}') = \beta(b') - i'(\alpha(a')) = 0$，即 $c' \in \operatorname{im} \bar{p}$。其余各处正合性同理逐点追踪即证。

**推论（短正合列导出长正合列）**：设 $0 \to A^\bullet \xrightarrow{i} B^\bullet \xrightarrow{p} C^\bullet \to 0$ 是上链复形的短正合列（即每个次数 $n$ 上 $0 \to A^n \to B^n \to C^n \to 0$ 正合，且 $i, p$ 为链映射）。对每个 $n$，把蛇引理施加到由 $\delta^n$ 诱导的交换图

- 第一行：$0 \to \operatorname{coker} \delta_A^{n-1} \to \operatorname{coker} \delta_B^{n-1} \to \operatorname{coker} \delta_C^{n-1} \to 0$（正合性由右正合与 $0\to A^{n-1}\to B^{n-1}\to C^{n-1}\to 0$ 检验），
- 第二行：$0 \to \ker \delta_A^{n+1} \to \ker \delta_B^{n+1} \to \ker \delta_C^{n+1} \to 0$，

竖直同态为 $\bar{\delta}^n\colon \operatorname{coker}\delta^{n-1} \to \ker \delta^{n+1}$。注意到 $\ker \bar{\delta}^n = \ker \delta^n / \operatorname{im} \delta^{n-1} = H^n$，而 $\operatorname{coker} \bar{\delta}^n = \ker \delta^{n+1} / \operatorname{im} \delta^n = H^{n+1}$！于是蛇引理直接拼出上同调**长正合列**：

$$\cdots \to H^n(A) \xrightarrow{i^*} H^n(B) \xrightarrow{p^*} H^n(C) \xrightarrow{\delta} H^{n+1}(A) \xrightarrow{i^*} H^{n+1}(B) \to \cdots.$$

操作口诀（后面计算 Bockstein 时要反复使用）：对 $[c] \in H^n(C)$，**一提升** $c = p^n(b)$，**二求微分** $\delta_B^n(b)$，**三拉回** $i^{n+1}(a) = \delta_B^n(b)$，即得 $\delta([c]) = [a] \in H^{n+1}(A)$。

### 2.3 投射模、投射消解与导函子 $\operatorname{Ext}$ / $\operatorname{Tor}$

考虑固定左 $R$-模 $M$ 对应的反变函子 $\operatorname{Hom}_R(-, M)$ 以及固定右 $R$-模 $M$ 对应的协变张量函子 $M \otimes_R -$（交换环上即 $- \otimes_R M$）。若 $0 \to A \xrightarrow{i} B \xrightarrow{p} C \to 0$ 是短正合列：

- $\operatorname{Hom}_R(-, M)$ **左正合**（反变，箭头反向）：$0 \to \operatorname{Hom}_R(C, M) \xrightarrow{p^*} \operatorname{Hom}_R(B, M) \xrightarrow{i^*} \operatorname{Hom}_R(A, M)$ 总是正合的，但 $i^*$ 未必满射！
  反例：对 $0 \to \mathbb{Z} \xrightarrow{\times m} \mathbb{Z} \to \mathbb{Z}_m \to 0$ 作用 $\operatorname{Hom}_{\mathbb{Z}}(-, \mathbb{Z})$，得 $0 \to 0 \to \mathbb{Z} \xrightarrow{\times m} \mathbb{Z}$，末尾的 $\times m$ 不是满射，其上核恰是 $\mathbb{Z}_m$。
- $- \otimes_R M$ **右正合**：$A \otimes_R M \xrightarrow{i\otimes 1} B \otimes_R M \xrightarrow{p\otimes 1} C \otimes_R M \to 0$ 总是正合的，但 $i \otimes 1$ 未必单射！
  反例：对同一短正合列作用 $- \otimes_{\mathbb{Z}} \mathbb{Z}_m$，得 $\mathbb{Z}_m \xrightarrow{\times m = 0} \mathbb{Z}_m \xrightarrow{\sim} \mathbb{Z}_m \to 0$，开头的映射核为 $\mathbb{Z}_m \ne 0$。

**投射模（projective module）**：称左 $R$-模 $P$ 是投射模，若对任意满同态 $f\colon B \twoheadrightarrow C$ 和任意同态 $g\colon P \to C$，都存在提升 $\tilde{g}\colon P \to B$ 使 $f \circ \tilde{g} = g$。这等价于：$\operatorname{Hom}_R(P, -)$ 是**正合函子**，也等价于 $P$ 是某个自由 $R$-模的直和项（特别地，**所有自由模都是投射模**）。

对任意左 $R$-模 $A$，总可取自由模满射 $P_0 \twoheadrightarrow A$，再对核取自由模满射 $P_1 \twoheadrightarrow \ker(P_0 \to A)$，归纳得到一条正合列

$$\cdots \to P_2 \xrightarrow{d_2} P_1 \xrightarrow{d_1} P_0 \xrightarrow{\varepsilon} A \to 0,$$

称为 $A$ 的**投射消解（projective resolution）**（记作 $P_\bullet \to A$）。同调代数的**比较定理（Comparison Theorem）**保证：$A$ 的任意两个投射消解 $P_\bullet, Q_\bullet$ 之间都存在覆盖 $\operatorname{id}_A$ 的链映射，且在链同伦意义下唯一，因此它们链同伦等价。

于是，截去增广项 $A$ 后分别施加 $\operatorname{Hom}_R(-, M)$ 与 $- \otimes_R M$ 并取（上）同调，所得结果与投射消解的选取无关（到自然同构为止），这就定义了两类核心导函子：

$$\operatorname{Ext}_R^n(A, M) := H^n\big(\operatorname{Hom}_R(P_\bullet, M)\big), \qquad \operatorname{Tor}_n^R(A, M) := H_n\big(P_\bullet \otimes_R M\big).$$

（记号提示：对非交换环，$P_\bullet$ 是左 $R$-模消解时，$\operatorname{Ext}_R^n(A, M)$ 中 $M$ 为左 $R$-模；$\operatorname{Tor}_n^R(M, A) := H_n(M \otimes_R P_\bullet)$ 中 $M$ 为右 $R$-模。）容易验证零阶退化为原函子：$\operatorname{Ext}_R^0(A, M) \cong \operatorname{Hom}_R(A, M)$，$\operatorname{Tor}_0^R(A, M) \cong A \otimes_R M$。

更重要的是，每给定一个模的短正合列 $0 \to A' \to A \to A'' \to 0$，**马蹄引理（Horseshoe Lemma）**可以拼出投射消解的短正合列，再用蛇引理导出 $\operatorname{Ext}$ 与 $\operatorname{Tor}$ 的长正合列——它们正好把丢失的右端/左端正合性全部补齐！

对偶地，若将“自由模/满射提升”反转箭头，即得**内射模（injective module）** $I$（$\operatorname{Hom}_R(-, I)$ 正合）。在主理想整环 $\mathbb{Z}$ 上，Baer 判据给出一个极好用的等价刻画：**一个阿贝尔群 $D$ 是内射 $\mathbb{Z}$-模，当且仅当它是可除群（divisible）**——即对任意 $d \in D$ 与非零整数 $m$，存在 $x \in D$ 使 $mx = d$。因此 $\mathbb{Q}$、$\mathbb{R}$、$U(1) \cong \mathbb{R}/\mathbb{Z}$ 都是内射 $\mathbb{Z}$-模，对任意阿贝尔群 $A$ 与 $n \ge 1$ 皆有 $\operatorname{Ext}_{\mathbb{Z}}^n(A, D) = 0$。

### 2.4 手算典范：$\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}_m, \mathbb{Z}_n)$ 与 $\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}_m, \mathbb{Z}_n)$

取 $\mathbb{Z}_m = \mathbb{Z}/m\mathbb{Z}$（$m \ge 1$）的最短自由 $\mathbb{Z}$-消解：

$$0 \to \underbrace{\mathbb{Z}}_{P_1} \xrightarrow{\times m} \underbrace{\mathbb{Z}}_{P_0} \to \mathbb{Z}_m \to 0, \qquad P_k = 0 \;\; (k \ge 2).$$

**1. 计算 $\operatorname{Ext}_{\mathbb{Z}}^k(\mathbb{Z}_m, \mathbb{Z}_n)$**：删去 $\mathbb{Z}_m$ 并作用 $\operatorname{Hom}_{\mathbb{Z}}(-, \mathbb{Z}_n)$，利用 $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}, \mathbb{Z}_n) \cong \mathbb{Z}_n$，得到上链复形

$$0 \to \underbrace{\mathbb{Z}_n}_{C^0} \xrightarrow{\times m} \underbrace{\mathbb{Z}_n}_{C^1} \to 0.$$

设 $d = \gcd(m, n)$。映射 $\times m\colon \mathbb{Z}_n \to \mathbb{Z}_n$ 的像为 $m\mathbb{Z}_n = d\mathbb{Z}_n$（阶为 $n/d$），核为 $\frac{n}{d}\mathbb{Z}_n$（阶为 $d$）。于是立刻读出：

$$\operatorname{Ext}_{\mathbb{Z}}^0(\mathbb{Z}_m, \mathbb{Z}_n) = \ker(\times m) \cong \mathbb{Z}_{\gcd(m,n)}, \qquad \operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}_m, \mathbb{Z}_n) = \frac{\mathbb{Z}_n}{m\mathbb{Z}_n} \cong \mathbb{Z}_{\gcd(m,n)},$$

且对所有 $k \ge 2$ 有 $\operatorname{Ext}_{\mathbb{Z}}^k(\mathbb{Z}_m, \mathbb{Z}_n) = 0$。同理把 $\mathbb{Z}_n$ 换成 $\mathbb{Z}$ 得 $\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}_m, \mathbb{Z}) \cong \mathbb{Z}_m$，换成 $\mathbb{R}/\mathbb{Z}$ 得 $\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}_m, \mathbb{R}/\mathbb{Z}) = (\mathbb{R}/\mathbb{Z})/m(\mathbb{R}/\mathbb{Z}) = 0$（印证可除群内射）。

**2. 计算 $\operatorname{Tor}_k^{\mathbb{Z}}(\mathbb{Z}_m, \mathbb{Z}_n)$**：删去 $\mathbb{Z}_m$ 并作用 $- \otimes_{\mathbb{Z}} \mathbb{Z}_n$，利用 $\mathbb{Z} \otimes_{\mathbb{Z}} \mathbb{Z}_n \cong \mathbb{Z}_n$，得链复形 $0 \to \mathbb{Z}_n \xrightarrow{\times m} \mathbb{Z}_n \to 0$（位于次数 $1$ 与 $0$）。因此：

$$\operatorname{Tor}_0^{\mathbb{Z}}(\mathbb{Z}_m, \mathbb{Z}_n) = \frac{\mathbb{Z}_n}{m\mathbb{Z}_n} \cong \mathbb{Z}_{\gcd(m,n)}, \qquad \operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}_m, \mathbb{Z}_n) = \ker(\times m) \cong \mathbb{Z}_{\gcd(m,n)},$$

且对所有 $k \ge 2$ 有 $\operatorname{Tor}_k^{\mathbb{Z}}(\mathbb{Z}_m, \mathbb{Z}_n) = 0$。顺带可见 $\mathbb{Z}$ 上任意模都有长度 $\le 1$ 的自由消解（自由阿贝尔群的子群仍自由），所以对任意阿贝尔群 $A, B$，高阶 $\operatorname{Ext}_{\mathbb{Z}}^k = 0$、$\operatorname{Tor}_k^{\mathbb{Z}} = 0$（$k \ge 2$）。

---

## 3. 群上同调 $H^n(G, M)$：Bar 消解与上循环计算

### 3.1 群环 $\mathbb{Z}[G]$、$G$-模与定义

对任意群 $G$，其**整群环（integral group ring）** $\mathbb{Z}[G]$ 是以 $G$ 的元素为基的自由阿贝尔群，乘法由群乘法线性延拓：

$$\left(\sum_{g \in G} a_g g\right)\left(\sum_{h \in G} b_h h\right) = \sum_{g, h \in G} a_g b_h (gh).$$

一个左 $\mathbb{Z}[G]$-模 $M$ 就是一个阿贝尔群 $M$ 连同一个左群作用 $G \times M \to M$（$(g, m) \mapsto g\cdot m$），满足 $g\cdot (m_1+m_2) = g\cdot m_1 + g\cdot m_2$、$(gh)\cdot m = g\cdot (h\cdot m)$ 与 $1\cdot m = m$，简称为 **$G$-模**。特别地，赋予整数群 $\mathbb{Z}$ 以**平凡作用** $g \cdot k = k$，称为平凡 $G$-模 $\mathbb{Z}$。

**定义（群上同调与群同调）**：对任意左 $G$-模 $M$，定义第 $n$ **群上同调群**与**群同调群**为

$$H^n(G, M) := \operatorname{Ext}_{\mathbb{Z}[G]}^n(\mathbb{Z}, M), \qquad H_n(G, M) := \operatorname{Tor}_n^{\mathbb{Z}[G]}(\mathbb{Z}, M)$$

（在 $H_n$ 中将 $\mathbb{Z}$ 视为平凡右 $\mathbb{Z}[G]$-模）。注意 $H^0(G, M) = \operatorname{Hom}_{\mathbb{Z}[G]}(\mathbb{Z}, M) \cong M^G := \{m \in M : g\cdot m = m \;\forall g \in G\}$（不动点子群），而 $H_0(G, M) = \mathbb{Z} \otimes_{\mathbb{Z}[G]} M \cong M_G := M / \langle g\cdot m - m \rangle$（余不变商群）。

### 3.2 齐次与不齐次 Bar 消解及低阶上边缘算子

要对一般群 $G$ 显式写出 $H^n(G, M)$，我们需要一个适用于任何群 $G$ 的标准自由 $\mathbb{Z}[G]$-消解——**Bar 消解**。

**1. 齐次 Bar 消解（homogeneous bar resolution）**：令 $F_n$ 是以全体 $(n+1)$-元组 $(g_0, g_1, \dots, g_n) \in G^{n+1}$ 为 $\mathbb{Z}$-基的自由阿贝尔群，赋予对角左 $G$-作用 $g \cdot (g_0, g_1, \dots, g_n) := (gg_0, gg_1, \dots, gg_n)$。

由于 $(g_0, g_1, \dots, g_n) = g_0 \cdot (1, g_0^{-1}g_1, \dots, g_0^{-1}g_n)$，$F_n$ 是以首元为 $1$ 的元组为基的**自由左 $\mathbb{Z}[G]$-模**。定义 $\mathbb{Z}[G]$-线性边缘算子 $d_n\colon F_n \to F_{n-1}$ 与增广 $\varepsilon\colon F_0 \to \mathbb{Z}$ 为

$$d_n(g_0, g_1, \dots, g_n) := \sum_{i=0}^n (-1)^i (g_0, \dots, \widehat{g_i}, \dots, g_n), \qquad \varepsilon(g_0) := 1,$$

其中 $\widehat{g_i}$ 表示删去第 $i$ 项。与单纯复形完全相同的代数抵消给出 $d_{n-1} d_n = 0$。更妙的是，作为阿贝尔群（忘记 $G$-作用），$s_n(g_0, \dots, g_n) := (1, g_0, \dots, g_n)$（及 $s_{-1}(1) = (1)$）满足 $d_{n+1} s_n + s_{n-1} d_n = \operatorname{id}_{F_n}$，这构成一个收缩同伦，一步证完 $F_\bullet \to \mathbb{Z}$ 的**正合性**！

**2. 不齐次 Bar 消解（inhomogeneous bar resolution）**：为每个 $n \ge 1$ 与 $(g_1, \dots, g_n) \in G^n$，引入**棒记号（bar notation）**作为 $F_n$ 的自由 $\mathbb{Z}[G]$-基：

$$[g_1 \mid g_2 \mid \cdots \mid g_n] := (1, \; g_1, \; g_1 g_2, \; \dots, \; g_1 g_2 \cdots g_n), \qquad [] := (1) \in F_0.$$

把齐次边缘 $d_n$ 翻译成棒记号：删去首项 $1$ 得 $(g_1, g_1 g_2, \dots) = g_1 \cdot [g_2 \mid \cdots \mid g_n]$；删去中间项 $g_1\cdots g_i$（$1 \le i \le n-1$）把相邻两步合并为 $g_i g_{i+1}$；删去末项得 $(-1)^n [g_1 \mid \cdots \mid g_{n-1}]$。于是：

$$d_n[g_1 \mid \cdots \mid g_n] = g_1 [g_2 \mid \cdots \mid g_n] + \sum_{i=1}^{n-1} (-1)^i [g_1 \mid \cdots \mid g_i g_{i+1} \mid \cdots \mid g_n] + (-1)^n [g_1 \mid \cdots \mid g_{n-1}].$$

**3. 上链复形与显式上边缘 $\delta^n$**：因 $F_n$ 是以 $G^n$ 为基的自由 $\mathbb{Z}[G]$-模，一个 $\mathbb{Z}[G]$-模同态 $f\colon F_n \to M$ 完全由它在基元上的取值决定，故 $C^n(G, M) := \operatorname{Hom}_{\mathbb{Z}[G]}(F_n, M) \cong \operatorname{Map}(G^n, M)$（其中 $C^0(G, M) \cong M$）。诱导的上边缘算子 $(\delta^n f)(g_1, \dots, g_{n+1}) := f(d_{n+1}[g_1 \mid \cdots \mid g_{n+1}])$ 显式为：

$$(\delta^n f)(g_1, \dots, g_{n+1}) = g_1 \cdot f(g_2, \dots, g_{n+1}) + \sum_{i=1}^n (-1)^i f(g_1, \dots, g_i g_{i+1}, \dots, g_{n+1}) + (-1)^{n+1} f(g_1, \dots, g_n).$$

我们称 $Z^n(G, M) := \ker \delta^n$ 的元素为 **$n$-上循环（$n$-cocycle）**，$B^n(G, M) := \operatorname{im} \delta^{n-1}$ 的元素为 **$n$-上边缘（$n$-coboundary）**，从而 $H^n(G, M) = Z^n(G, M) / B^n(G, M)$。逐阶展开 $n = 0, 1, 2, 3$（$M$ 写成加法群）：

- **$n = 0$**：$(\delta^0 m)(g_1) = g_1 \cdot m - m$。故 $H^0(G, M) = M^G$。
- **$n = 1$**：$(\delta^1 f)(g_1, g_2) = g_1 \cdot f(g_2) - f(g_1 g_2) + f(g_1)$。
  1-上循环即**交叉同态（crossed homomorphism）** $f(g_1 g_2) = f(g_1) + g_1 \cdot f(g_2)$，1-上边缘即主交叉同态 $g \mapsto g\cdot m - m$（这正是[伽罗瓦上同调](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)中 $H^1$ 的一般原型；当 $G$ 平凡作用在 $M$ 上时，$\delta^0 = 0$，直接给出 $H^1(G, M) = \operatorname{Hom}_{\mathrm{Grp}}(G, M)$）。
- **$n = 2$**：

$$(\delta^2 \omega)(g_1, g_2, g_3) = g_1 \cdot \omega(g_2, g_3) - \omega(g_1 g_2, g_3) + \omega(g_1, g_2 g_3) - \omega(g_1, g_2).$$

- **$n = 3$**：

$$(\delta^3 \alpha)(g_1, g_2, g_3, g_4) = g_1 \cdot \alpha(g_2, g_3, g_4) - \alpha(g_1 g_2, g_3, g_4) + \alpha(g_1, g_2 g_3, g_4) - \alpha(g_1, g_2, g_3 g_4) + \alpha(g_1, g_2, g_3).$$

**直接验算 $\delta^1 \delta^0 = 0$ 与 $\delta^2 \delta^1 = 0$**：

- $(\delta^1 \delta^0 m)(g_1, g_2) = g_1\cdot(g_2\cdot m - m) - (g_1 g_2\cdot m - m) + (g_1\cdot m - m) = 0$。
- 对任意 1-上链 $f\colon G \to M$，展开 $(\delta^2 \delta^1 f)(g_1, g_2, g_3)$ 的四组项：

$$g_1\big(g_2 f(g_3) - f(g_2 g_3) + f(g_2)\big) - \big(g_1 g_2 f(g_3) - f(g_1 g_2 g_3) + f(g_1 g_2)\big) + \big(g_1 f(g_2 g_3) - f(g_1 g_2 g_3) + f(g_1)\big) - \big(g_1 f(g_2) - f(g_1 g_2) + f(g_1)\big).$$

逐项配对：$g_1 g_2 f(g_3)$、$g_1 f(g_2 g_3)$、$g_1 f(g_2)$、$f(g_1 g_2 g_3)$、$f(g_1 g_2)$、$f(g_1)$ 各自一正一负全部抵消，严格等于 $0$！

**正规化上循环（normalized cocycle）**：若 $f \in C^n(G, M)$ 只要任一自变量 $g_i = 1$ 就满足 $f(g_1, \dots, g_n) = 0$（乘法群记号如 $U(1)$ 中则取 $1$），称 $f$ 为**正规化上链**。在 Bar 消解 $F_\bullet$ 中，由含至少一个 $g_i = 1$ 的基元 $[g_1 \mid \cdots \mid g_n]$ 生成的子复形 $D_\bullet$ 是可缩的，因此商复形 $\bar{F}_\bullet = F_\bullet / D_\bullet$ 仍是 $\mathbb{Z}$ 的自由 $\mathbb{Z}[G]$-消解且与 $F_\bullet$ 链同伦等价。由此立得：

> 每个上同调类 $[f] \in H^n(G, M)$ 都可以由一个**正规化 $n$-上循环**代表；且两个正规化上循环同调，当且仅当它们相差一个正规化 $(n-1)$-上链的上边缘。

例如对 $n=2$，任取 2-上循环 $\omega$：由 $(\delta^2\omega)(1,1,g) = 0$ 得 $\omega(1, g) = \omega(1, 1)$，由 $(\delta^2\omega)(g,1,1) = 0$ 得 $\omega(g, 1) = g\cdot \omega(1, 1)$；于是令常值 1-上链 $\lambda(g) \equiv \omega(1,1)$，修改后的 $\omega' = \omega - \delta^1 \lambda$ 自动满足 $\omega'(1, g) = \omega'(g, 1) = 0$！

### 3.3 完整算例：有限循环群 $G = \mathbb{Z}_m$ 与 $H^n(G, U(1)) \cong H^{n+1}(G, \mathbb{Z})$

Bar 消解通用但庞大；计算具体群时，比较定理允许我们任选**最简自由 $\mathbb{Z}[G]$-消解**！

设 $G = \mathbb{Z}_m = \langle g \mid g^m = 1 \rangle$，记**范数元（norm element）** $N := 1 + g + g^2 + \cdots + g^{m-1} \in \mathbb{Z}[G]$。构造 2-周期的自由 $\mathbb{Z}[G]$-消解：

$$\cdots \xrightarrow{\times N} \mathbb{Z}[G] \xrightarrow{\times (g-1)} \mathbb{Z}[G] \xrightarrow{\times N} \mathbb{Z}[G] \xrightarrow{\times (g-1)} \mathbb{Z}[G] \xrightarrow{\varepsilon} \mathbb{Z} \to 0.$$

**正合性验证**：

**1.** 增广映射 $\varepsilon(\sum c_k g^k) = \sum c_k$ 满射，且 $\varepsilon(g-1) = 0$。反之若 $\sum_{k=0}^{m-1} c_k = 0$，则 $\sum c_k g^k = \sum c_k (g^k - 1) = (g-1)\sum c_k(1 + g + \cdots + g^{k-1}) \in (g-1)\mathbb{Z}[G]$，故 $\ker \varepsilon = \operatorname{im}(g-1)$。

**2.** $(g-1)N = g^m - 1 = 0$。若 $(g-1)\sum_{k=0}^{m-1} c_k g^k = 0$，比较 $g^k$ 系数得 $c_{k-1} = c_k$（下标模 $m$），故所有系数相等，即 $\ker(g-1) = \mathbb{Z}\cdot N = \operatorname{im} N$。

**3.** 若 $N\sum c_k g^k = (\sum c_k) N = 0$，则 $\sum c_k = 0$，即 $\sum c_k g^k \in \ker \varepsilon = \operatorname{im}(g-1)$，故 $\ker N = \operatorname{im}(g-1)$。

对任意 $G$-模 $M$ 施加 $\operatorname{Hom}_{\mathbb{Z}[G]}(-, M)$，由 $\operatorname{Hom}_{\mathbb{Z}[G]}(\mathbb{Z}[G], M) \cong M$（$f \mapsto f(1)$）得极简上链复形：

$$0 \to \underbrace{M}_{C^0} \xrightarrow{g-1} \underbrace{M}_{C^1} \xrightarrow{N} \underbrace{M}_{C^2} \xrightarrow{g-1} \underbrace{M}_{C^3} \xrightarrow{N} \cdots.$$

于是立刻读出有限循环群对**任意** $G$-模 $M$ 的全部群上同调：

$$H^n(\mathbb{Z}_m, M) \cong \begin{cases} M^G, & n = 0, \\ \ker(N\colon M \to M) / (g-1)M, & n \ge 1 \text{ 为奇数}, \\ M^G / NM, & n \ge 2 \text{ 为偶数}. \end{cases}$$

现在特化到**平凡作用**（此时 $g - 1 = 0$，$N = \times m$）：对 $M = \mathbb{Z}$，有 $\ker(\times m\colon \mathbb{Z} \to \mathbb{Z}) = 0$、$\mathbb{Z}/m\mathbb{Z} = \mathbb{Z}_m$；对 $M = U(1) \cong \mathbb{R}/\mathbb{Z}$（加法记号，$x \mapsto e^{2\pi i x}$），有 $\ker(\times m\colon \mathbb{R}/\mathbb{Z} \to \mathbb{R}/\mathbb{Z}) = \frac{1}{m}\mathbb{Z}/\mathbb{Z} \cong \mathbb{Z}_m$，而因 $\mathbb{R}/\mathbb{Z}$ 可除故 $m(\mathbb{R}/\mathbb{Z}) = \mathbb{R}/\mathbb{Z}$。汇总如下表：

| 次数 $n$ | $n = 0$ | $n = 1, 3, 5, \dots$（奇数） | $n = 2, 4, 6, \dots$（正偶数） |
| :---: | :---: | :---: | :---: |
| $H^n(\mathbb{Z}_m, \mathbb{Z})$ | $\mathbb{Z}$ | $0$ | $\mathbb{Z}_m$ |
| $H^n(\mathbb{Z}_m, U(1))$ | $U(1)$ | $\mathbb{Z}_m$ | $0$ |

对比上下两行，你会发现 $H^n(\mathbb{Z}_m, U(1)) \cong H^{n+1}(\mathbb{Z}_m, \mathbb{Z})$ 对所有 $n \ge 1$ 严格错一位同构！这绝非循环群的巧合：

**定理（有限群的 $U(1)$ 与 $\mathbb{Z}$ 移位同构）**：对**任意有限群** $G$（带任意 $G$-模结构于 $\mathbb{Z}$ 及其诱导于 $\mathbb{R}, \mathbb{R}/\mathbb{Z}$ 的作用，特别是平凡作用），对所有 $n \ge 1$ 皆有自然同构

$$\boxed{\;H^n(G, U(1)) \xrightarrow{\;\sim\;} H^{n+1}(G, \mathbb{Z}).\;}$$

**证明（群平均技巧）**：先证一个核心引理——对任意有限群 $G$、任意 $G$-模 $M$ 及任意 $n \ge 1$，有 $\lvert G \rvert \cdot H^n(G, M) = 0$。取 $f \in Z^n(G, M)$，定义 $(n-1)$-上链 $\tilde{h}(g_1, \dots, g_{n-1}) := \sum_{x \in G} f(g_1, \dots, g_{n-1}, x)$。由于 $x \mapsto g_n x$ 是 $G$ 上的双射，把 $0 = \sum_{x \in G} (\delta^n f)(g_1, \dots, g_n, x)$ 展开得：

$$0 = \sum_{x \in G}\left[g_1 \cdot f(g_2, \dots, g_n, x) + \sum_{i=1}^{n-1} (-1)^i f(g_1, \dots, g_i g_{i+1}, \dots, g_n, x) + (-1)^n f(g_1, \dots, g_{n-1}, g_n x) + (-1)^{n+1} f(g_1, \dots, g_n)\right].$$

将倒数第二项中 $g_n x$ 换元回 $x$，前三部分之和恰好等于 $(\delta^{n-1} \tilde{h})(g_1, \dots, g_n)$，而最后一项与 $x$ 无关，求和得 $(-1)^{n+1} \lvert G \rvert f(g_1, \dots, g_n)$。因此

$$\lvert G \rvert \cdot f = (-1)^n \delta^{n-1} \tilde{h} \in B^n(G, M).$$

当 $M = \mathbb{R}$ 时，$\mathbb{R}$ 上可除以 $\lvert G \rvert$，故 $f = \delta^{n-1}\!\left(\frac{(-1)^n}{\lvert G \rvert} \tilde{h}\right)$，从而对所有 $n \ge 1$ 皆有 $H^n(G, \mathbb{R}) = 0$！最后对短正合列 $0 \to \mathbb{Z} \to \mathbb{R} \to \mathbb{R}/\mathbb{Z} \to 0$ 写群上同调长正合列：

$$\cdots \to \underbrace{H^n(G, \mathbb{R})}_{=0} \to H^n(G, \mathbb{R}/\mathbb{Z}) \xrightarrow{\beta} H^{n+1}(G, \mathbb{Z}) \to \underbrace{H^{n+1}(G, \mathbb{R})}_{=0} \to \cdots,$$

立得连接同态 $\beta$ 对所有 $n \ge 1$ 是同构！（物理中常把 $d$-维空间、$(d+1)$-维时空的对称保护拓扑相 SPT 分类等价写作 $H^{d+1}(G, U(1)) \cong H^{d+2}(BG, \mathbb{Z})$，其源头正是这个定理；注意对无限离散群或连续李群，纯离散上链上 $H^n(G, \mathbb{R})$ 未必为零，需改用连续/Borel 上链或分类空间 $BG$ 上的拓扑上同调，详见[分类空间与 Eilenberg–MacLane 空间](../../topology/docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)。）

---

## 4. 低阶群上同调的物理与代数几何字典：$H^2$ 与 $H^3$

本节起，当系数为 $U(1)$ 且 $G$ 平凡作用其上时，我们常用**乘法记号**写上循环，此时上边缘算子变为交错乘积：

$$(\delta^1 \lambda)(g_1, g_2) = \frac{\lambda(g_1)\lambda(g_2)}{\lambda(g_1 g_2)}, \qquad (\delta^2 \omega)(g_1, g_2, g_3) = \frac{\omega(g_2, g_3)\,\omega(g_1, g_2 g_3)}{\omega(g_1 g_2, g_3)\,\omega(g_1, g_2)},$$

$$(\delta^3 \alpha)(g_1, g_2, g_3, g_4) = \frac{\alpha(g_2, g_3, g_4)\,\alpha(g_1, g_2 g_3, g_4)\,\alpha(g_1, g_2, g_3)}{\alpha(g_1 g_2, g_3, g_4)\,\alpha(g_1, g_2, g_3 g_4)}.$$

### 4.1 $H^2(G, A)$：群中心扩张与射影表示

设 $A$ 是阿贝尔群（视为平凡 $G$-模）。一个 $G$ 被 $A$ 的**中心扩张（central extension）**是一条群的短正合列

$$1 \to A \xrightarrow{\iota} E \xrightarrow{\pi} G \to 1, \qquad \iota(A) \subseteq Z(E).$$

称两个中心扩张 $E, E'$ **等价**，若存在群同态 $\phi\colon E \to E'$ 使 $\phi \circ \iota = \iota'$ 且 $\pi' \circ \phi = \pi$（由短五引理，$\phi$ 自动是同构）。

**定理**：$G$ 被 $A$ 的中心扩张等价类与群上同调 $H^2(G, A)$ 存在自然一一对应。

**完整证明**：

**1. 扩张 $\mapsto$ 上同调类**：任选一个集合论截面（section）$s\colon G \to E$，满足 $\pi(s(g)) = g$ 与 $s(1) = 1$（$s$ 未必是群同态）。因 $\pi(s(g)s(h)) = gh = \pi(s(gh))$，故 $s(g)s(h)s(gh)^{-1} \in \ker \pi = \operatorname{im} \iota$，存在唯一的 $\omega(g, h) \in A$ 使得

$$s(g) s(h) = \iota(\omega(g, h))\, s(gh), \qquad \omega(1, g) = \omega(g, 1) = 1.$$

利用 $E$ 的结合律计算 $(s(g)s(h))s(k) = s(g)(s(h)s(k))$，并用到 $\iota(A) \subseteq Z(E)$ 可与任意 $s(\cdot)$ 交换：

$$\iota\big(\omega(g,h)\,\omega(gh,k)\big)\, s(ghk) = (s(g)s(h))s(k) = s(g)(s(h)s(k)) = \iota\big(\omega(h,k)\,\omega(g,hk)\big)\, s(ghk).$$

由 $\iota$ 单射即得 $\omega(g,h)\,\omega(gh,k) = \omega(h,k)\,\omega(g,hk)$，这**正是 2-上循环条件 $\delta^2 \omega = 1$**！

**2. 更换截面 $\mapsto$ 差一个 2-上边缘**：若另选截面 $s'(g) = \iota(\lambda(g))\, s(g)$（其中 $\lambda\colon G \to A$ 且 $\lambda(1) = 1$），则

$$s'(g)s'(h) = \iota\big(\lambda(g)\lambda(h)\omega(g,h)\big)\, s(gh) = \iota\big(\lambda(g)\lambda(h)\lambda(gh)^{-1}\omega(g,h)\big)\, s'(gh),$$

于是 $\omega'(g,h) = \omega(g,h)\cdot (\delta^1 \lambda)(g,h)$，故 $[\omega] \in H^2(G, A)$ 与截面选取无关。若 $\phi\colon E \xrightarrow{\sim} E'$ 是扩张等价，则 $\phi \circ s$ 是 $E'$ 的截面且产生完全相同的 $\omega$。

**3. 逆构造（上循环 $\mapsto$ 扩张）**：给定正规化 2-上循环 $\omega \in Z^2(G, A)$，在集合 $E_\omega := A \times G$ 上定义乘法 $(a, g) \cdot (b, h) := \big(ab\,\omega(g, h),\; gh\big)$。直接检验：单位元为 $(1, 1)$（由正规化条件）；结合律恰好等价于 $\delta^2 \omega = 1$；$(a, g)$ 的逆元为 $\big(a^{-1}\omega(g, g^{-1})^{-1},\; g^{-1}\big)$；$A \times \{1\} \subseteq Z(E_\omega)$。若 $\omega' = \omega \cdot \delta^1\lambda$，则 $\phi(a, g) := (a\lambda(g)^{-1}, g)$ 给出 $E_\omega \xrightarrow{\sim} E_{\omega'}$ 的中心扩张等价（验证：$\phi(a,g)\phi(b,h) = (ab\lambda(g)^{-1}\lambda(h)^{-1}\omega'(g,h), gh) = (ab\omega(g,h)\lambda(gh)^{-1}, gh) = \phi((a,g)(b,h))$）。两方向互逆，证毕。

**量子力学视角——射影表示**：在希尔伯特空间 $\mathcal{H}$ 上，物理态对应射线 $\lvert\psi\rangle \sim e^{i\theta}\lvert\psi\rangle$，因此对称群 $G$ 的幺正作用只需满足**射影表示（projective representation）**条件：

$$\rho(g)\rho(h) = \omega(g, h)\,\rho(gh), \qquad \omega(g, h) \in U(1).$$

算符乘法结合律 $(\rho(g)\rho(h))\rho(k) = \rho(g)(\rho(h)\rho(k))$ 与上面一字不差地给出 $\delta^2 \omega = 1$；对每个群元重定义相位 $\rho'(g) = \lambda(g)\rho(g)$ 恰将因子系统 $\omega$ 乘以 $\delta^1 \lambda$。故**射影表示的因子系统等价类由 $H^2(G, U(1))$ 精确分类**（例如 $\mathrm{SO}(3)$ 的半整数自旋表示对应 $H^2(\mathrm{SO}(3), U(1))$ 的非平凡元，由中心扩张 $1 \to \mathbb{Z}_2 \to \mathrm{SU}(2) \to \mathrm{SO}(3) \to 1$ 线性化）。

### 4.2 完整手算：$H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$ 与 Pauli 射影表示

设 $G = \mathbb{Z}_2 \times \mathbb{Z}_2 = \{a = (a_1, a_2) : a_1, a_2 \in \{0, 1\}\}$（分量模 2 加法），生成元 $e_1 = (1, 0)$、$e_2 = (0, 1)$。

对任意阿贝尔群 $G$ 与 $\omega \in Z^2(G, U(1))$，定义**反对称化不变量（交换子配对）**：

$$\epsilon_\omega(g, h) := \frac{\omega(g, h)}{\omega(h, g)} \in U(1).$$

它有三条神奇性质：

**1. 仅依赖上同调类**：因 $G$ 阿贝尔，$(\delta^1 \lambda)(g, h) = \lambda(g)\lambda(h)/\lambda(gh)$ 关于 $g, h$ 对称，故 $\epsilon_{\omega\cdot \delta^1\lambda} = \epsilon_\omega$。

**2. 交替双特征标（alternating bicharacter）**：在中心扩张 $E_\omega$ 中直接计算换位子，有 $[s(g), s(h)] := s(g)s(h)s(g)^{-1}s(h)^{-1} = \iota(\epsilon_\omega(g, h))$。因 $\iota(U(1))$ 落入中心，换位子恒等式 $[xy, z] = x[y, z]x^{-1}[x, z] = [y, z][x, z]$ 立刻表明 $\epsilon_\omega(g_1 g_2, h) = \epsilon_\omega(g_1, h)\epsilon_\omega(g_2, h)$，且 $\epsilon_\omega(g, g) = 1$、$\epsilon_\omega(h, g) = \epsilon_\omega(g, h)^{-1}$。

**3. 精确刻画 $H^2(G, U(1))$**：$\epsilon_\omega \equiv 1$ 当且仅当中心扩张 $E_\omega$ 是**阿贝尔群**；此时 $0 \to U(1) \to E_\omega \to G \to 0$ 是阿贝尔群短正合列。由于 $U(1)$ 是可除群（内射 $\mathbb{Z}$-模，$\operatorname{Ext}_{\mathbb{Z}}^1(G, U(1)) = 0$），任何以 $U(1)$ 为核的阿贝尔扩张必然**分裂**，即 $[\omega] = 1 \in H^2(G, U(1))$！

回到 $G = \mathbb{Z}_2 \times \mathbb{Z}_2$：交替双特征标完全由单个值 $\epsilon_\omega(e_1, e_2)$ 决定，而 $\epsilon_\omega(e_1, e_2)^2 = \epsilon_\omega(e_1^2, e_2) = 1$，故 $\epsilon_\omega(e_1, e_2) \in \{+1, -1\}$，从而 $H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1))$ 最多 2 阶。另一方面，显式 2-上链 $\omega(a, b) := (-1)^{a_1 b_2}$ 满足 $(\delta^2 \omega)(a, b, c) = (-1)^{b_1 c_2 - (a_1+b_1)c_2 + a_1(b_2+c_2) - a_1 b_2} = (-1)^0 = 1$（利用指数只需模 2，故 $[x+y]_2 \equiv x+y \pmod{2}$），且 $\epsilon_\omega(e_1, e_2) = (-1)^{1\cdot 1} / (-1)^{0\cdot 0} = -1$。因此

$$\boxed{\;H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2.\;}$$

**Pauli 矩阵实现**：在 $\mathbb{C}^2$ 上令 $\rho(a_1, a_2) := Z^{a_2} X^{a_1}$（即 $\rho(0,0)=I, \rho(1,0)=X, \rho(0,1)=Z, \rho(1,1)=ZX=-iY$）。利用 $X Z = -Z X$ 与 $X^2 = Z^2 = I$，立刻算出

$$\rho(a)\rho(b) = Z^{a_2} X^{a_1} Z^{b_2} X^{b_1} = (-1)^{a_1 b_2} Z^{a_2+b_2} X^{a_1+b_1} = (-1)^{a_1 b_2} \rho(a+b) = \omega(a, b)\,\rho(a+b).$$

换言之，Pauli 矩阵 $X$ 与 $Z$ 的反对易 $XZ = -ZX$ 正是 $H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$ 的非平凡元！在一维自旋链中，这恰是 Haldane 相 / 簇态（cluster state）SPT 的边界零模所携带的射影表示（详见[SPT 群上同调与晶格反常](../../condensed-matter/docs/15-spt-group-cohomology-lattice-anomalies.md)）。

### 4.3 $H^3(G, U(1))$：结合子、3-上循环与 Type-I / II / III 分类

从 $H^2$ 迈向 $H^3$，代数对象从“相乘差一个相位”升级为“**结合律差一个相位（结合子，associator）**”：在对称性缺陷融合（单群分级向量空间范畴 $\operatorname{Vec}_G^\omega$）或 Else–Nayak 边界局域对称算符的 $F$-矩阵中，$(g \cdot h) \cdot k \cong g \cdot (h \cdot k)$ 附带标量相位 $\omega(g, h, k) \in U(1)$。对四个群元 $g_1 g_2 g_3 g_4$ 的两种加括号路径写下 Mac Lane 五边形一致性条件，恰好等价于

$$\omega(g_2, g_3, g_4)\,\omega(g_1, g_2 g_3, g_4)\,\omega(g_1, g_2, g_3) = \omega(g_1 g_2, g_3, g_4)\,\omega(g_1, g_2, g_3 g_4) \iff \delta^3 \omega = 1.$$

改变融合顶点上的基底相位 $\lambda(g, h) \in U(1)$ 则将 $\omega$ 乘以 $\delta^2 \lambda$，因此等价类由 $H^3(G, U(1))$ 分类（在物理中，它同时分类 $(2+1)\mathrm{D}$ 玻色子 $G$-SPT 相与 $(1+1)\mathrm{D}$ 边界的 't Hooft 反常）。

**1. Type-I 3-上循环（$G = \mathbb{Z}_2$）**：由第 3.3 节已知 $H^3(\mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$。在 $\mathbb{Z}_2 = \{0, 1\}$ 上定义 $\omega_{\mathrm{I}}(a, b, c) := (-1)^{a b c}$。验证 3-上循环条件：令 $[x+y]_2 \in \{0, 1\}$ 为模 2 加法，因 $[x+y]_2 \equiv x+y \pmod{2}$，$(\delta^3 \omega_{\mathrm{I}})(a,b,c,d)$ 的指数模 2 等于 $bcd - (a+b)cd + a(b+c)d - ab(c+d) + abc = 0 \pmod{2}$，故 $\delta^3 \omega_{\mathrm{I}} = 1$。

**非平凡性的两行严密证明**：对**任意** 2-上链 $\lambda\colon \mathbb{Z}_2^2 \to U(1)$，直接代入计算

$$(\delta^2 \lambda)(1, 1, 1) = \frac{\lambda(1,1)\lambda(1,0)}{\lambda(0,1)\lambda(1,1)} = \frac{\lambda(1,0)}{\lambda(0,1)}, \qquad (\delta^2 \lambda)(1, 0, 1) = \frac{\lambda(0,1)\lambda(1,1)}{\lambda(1,1)\lambda(1,0)} = \frac{\lambda(0,1)}{\lambda(1,0)}.$$

两者之积恒为 $1$！但 $\omega_{\mathrm{I}}(1,1,1)\,\omega_{\mathrm{I}}(1,0,1) = (-1)\cdot (+1) = -1 \ne 1$，故 $\omega_{\mathrm{I}}$ 绝不可能是任何 2-上链的上边缘，它就是 $H^3(\mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$ 的唯一非平凡生成元（对应著名的 Levin–Gu $(2+1)\mathrm{D}$ $\mathbb{Z}_2$-SPT 与其反常 1D 边界）。

**2. 倾斜积（slant product）与 $G = \mathbb{Z}_2^3$ 上的 Type-I / II / III 分类**：

利用下一节的 Künneth 公式可算出 $H^3(\mathbb{Z}_2^3, U(1)) \cong \mathbb{Z}_2^7$，其 7 个 $\mathbb{Z}_2$ 生成元天然分成三类（设 $a = (a_1, a_2, a_3) \in \{0, 1\}^3$）：

| 类型 | 生成元公式 | 个数 | 耦合的 $\mathbb{Z}_2$ 因子数 |
| :---: | :---: | :---: | :---: |
| Type-I | $(-1)^{a_i b_i c_i}$（$i = 1, 2, 3$） | $3$ | 单个 $\mathbb{Z}_2$ |
| Type-II | $(-1)^{a_i b_j c_j}$（$1 \le i \lt j \le 3$） | $3$ | 两个 $\mathbb{Z}_2$ 互耦 |
| Type-III | $\omega_{\mathrm{III}}(a, b, c) := (-1)^{a_1 b_2 c_3}$ | $1$ | 三个 $\mathbb{Z}_2$ 三体耦合 |

（因指数模 2 对各分量线性，上述所有三线性单项式都以与 $\omega_{\mathrm{I}}$ 完全相同的抵消满足 $\delta^3 \omega = 1$。）

**Type-III 上循环 $\omega_{\mathrm{III}}(a,b,c) = (-1)^{a_1 b_2 c_3}$ 的独特印记**：把它限制到任意单个坐标子群 $\mathbb{Z}_2^{(i)}$ 甚至任意两个坐标子群之积 $\mathbb{Z}_2^{(i)} \times \mathbb{Z}_2^{(j)}$（$i \ne j$）上，总有至少一个坐标恒为 $0$，于是 $\omega_{\mathrm{III}} \equiv 1$ 完全平凡！那么它究竟如何暴露非平凡性？答案是**倾斜积（slant product）**！

对任意阿贝尔群 $G$ 与固定群元 $g \in G$，定义降阶映射 $i_g\colon C^3(G, U(1)) \to C^2(G, U(1))$：

$$(i_g \omega)(a, b) := \frac{\omega(g, a, b)\,\omega(a, b, g)}{\omega(a, g, b)}.$$

将四个 $\delta^3 \omega$ 交错相乘（把 $g$ 依次插入 $(a, b, c)$ 的四个位置），利用 $G$ 的交换性（$g+a = a+g$ 等），所有含和元的项两两抵消，精确得到

$$\delta^2(i_g \omega)(a, b, c) = \frac{\delta^3\omega(a, g, b, c)\,\delta^3\omega(a, b, c, g)}{\delta^3\omega(g, a, b, c)\,\delta^3\omega(a, b, g, c)} = 1.$$

同理若 $\omega = \delta^2 \lambda$，令 $(i_g \lambda)(a) := \lambda(g, a)/\lambda(a, g)$，直接展开可得 $i_g(\delta^2 \lambda) = (\delta^1(i_g \lambda))^{-1}$。因此 $i_g$ 诱导出良定义的群同态 $i_g\colon H^3(G, U(1)) \to H^2(G, U(1))$！

现在对 $g = e_1 = (1, 0, 0)$ 计算 $i_{e_1} \omega_{\mathrm{III}}$：

$$(i_{e_1}\omega_{\mathrm{III}})(a, b) = \frac{(-1)^{1\cdot a_2 b_3} \cdot (-1)^{a_1 b_2 \cdot 0}}{(-1)^{a_1 \cdot 0 \cdot b_3}} = (-1)^{a_2 b_3}.$$

这竟然**原封不动地变出了第 4.2 节中 $\mathbb{Z}_2^{(2)} \times \mathbb{Z}_2^{(3)}$ 上的非平凡 2-上循环**，其交换子不变量为 $\epsilon_{i_{e_1}\omega_{\mathrm{III}}}(e_2, e_3) = (-1)^{1\cdot 1} / (-1)^{0\cdot 0} = -1 \ne 1$！反观任意 Type-I 或 Type-II 上循环 $\omega$，展开 $\epsilon_{i_g \omega}(a, b) = \frac{i_g\omega(a, b)}{i_g\omega(b, a)}$（它是对 $(g, a, b)$ 的全反对称 6 项交错积），由于 Type-I/II 至多涉及 2 个坐标分量，每项成对抵消，**恒有 $\epsilon_{i_g\omega} \equiv 1$，即 $i_g\omega$ 在 $H^2(\mathbb{Z}_2^3, U(1))$ 中恒平凡**！这不仅证明了 $[\omega_{\mathrm{III}}]$ 非平凡且独立于全部 Type-I/II 类，还直接揭示了它的物理图像：在 Type-III $\mathbb{Z}_2^3$-SPT 中插入一个 $\mathbb{Z}_2^{(1)}$ 对称性磁通缺陷 $e_1$，该缺陷点上会束缚其余 $\mathbb{Z}_2^{(2)} \times \mathbb{Z}_2^{(3)}$ 的非平凡射影表示（简并度为 2，规范化后给出非阿贝尔拓扑序 $D_4$ 规范理论）。

---

## 5. 万有系数定理（UCT）、Künneth 公式与 Bockstein 同态

### 5.1 万有系数定理（上同调版）

设 $C_\bullet$ 是自由阿贝尔群组成的链复形（如单纯/奇异链复形，或群 $G$ 的 Bar 消解 $F_\bullet \otimes_{\mathbb{Z}[G]} \mathbb{Z}$），$A$ 是任意阿贝尔群，记上同调 $H^n(C; A) := H^n(\operatorname{Hom}_{\mathbb{Z}}(C_\bullet, A))$。

**定理（万有系数定理，UCT）**：存在自然的短正合列

$$\boxed{\;0 \to \operatorname{Ext}_{\mathbb{Z}}^1\big(H_{n-1}(C), A\big) \to H^n(C; A) \xrightarrow{\;h\;} \operatorname{Hom}_{\mathbb{Z}}\big(H_n(C), A\big) \to 0,\;}$$

其中求值映射 $h([f])([z]) := f(z)$。该短正合列**分裂**（即 $H^n(C; A) \cong \operatorname{Hom}_{\mathbb{Z}}(H_n(C), A) \oplus \operatorname{Ext}_{\mathbb{Z}}^1(H_{n-1}(C), A)$），但**分裂不自然**（依赖链复形中子群分裂的选取，未必与链映射交换）。

**推导主干**：设 $Z_n = \ker d_n$，$B_n = \operatorname{im} d_{n+1}$。因 $C_n$ 自由，$Z_n, B_n$ 作为自由阿贝尔群的子群仍自由。于是：

**1.** 短正合列 $0 \to Z_n \to C_n \xrightarrow{d_n} B_{n-1} \to 0$ 因 $B_{n-1}$ 自由而**分裂**（这正是“可裂但不自然”的根源），故对偶后 $0 \to \operatorname{Hom}(B_{n-1}, A) \to \operatorname{Hom}(C_n, A) \to \operatorname{Hom}(Z_n, A) \to 0$ 仍正合。

**2.** 将 $0 \to B_\bullet \to Z_\bullet \to H_\bullet(C) \to 0$ 视为 $H_n(C)$ 的长度 1 自由消解，作用 $\operatorname{Hom}_{\mathbb{Z}}(-, A)$ 得正合列

$$0 \to \operatorname{Hom}(H_n(C), A) \to \operatorname{Hom}(Z_n, A) \xrightarrow{\iota_n^*} \operatorname{Hom}(B_n, A) \to \operatorname{Ext}_{\mathbb{Z}}^1(H_n(C), A) \to 0.$$

**3.** 把 $B_\bullet$ 和 $Z_\bullet$ 看作微分为零的复形，对短正合列 $0 \to \operatorname{Hom}(B_{\bullet-1}, A) \to \operatorname{Hom}(C_\bullet, A) \to \operatorname{Hom}(Z_\bullet, A) \to 0$ 取长正合列，其连接同态恰是 $\iota_n^*$，故 $\operatorname{coker} \iota_{n-1}^* \cong \operatorname{Ext}_{\mathbb{Z}}^1(H_{n-1}(C), A)$ 与 $\ker \iota_n^* \cong \operatorname{Hom}(H_n(C), A)$ 夹出上述短正合列！

**立竿见影的推论**：取 $A = U(1)$，因 $U(1)$ 可除故 $\operatorname{Ext}_{\mathbb{Z}}^1(-, U(1)) = 0$，UCT 退化为自然同构

$$H^n(G, U(1)) \cong \operatorname{Hom}_{\mathbb{Z}}\big(H_n(G, \mathbb{Z}),\; U(1)\big)$$

（对有限群的 $n \ge 1$，$H_n(G, \mathbb{Z})$ 为有限阿贝尔群，故其 Pontryagin 对偶与其自身同构：$H^n(G, U(1)) \cong H_n(G, \mathbb{Z})$）。

### 5.2 Künneth 公式与 $H^*(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1))$ 的系统计算

设 $G, H$ 为群，$P_\bullet \to \mathbb{Z}$ 与 $Q_\bullet \to \mathbb{Z}$ 分别是自由 $\mathbb{Z}[G]$-消解与自由 $\mathbb{Z}[H]$-消解。则张量复形 $(P \otimes_{\mathbb{Z}} Q)_n := \bigoplus_{p+q=n} P_p \otimes_{\mathbb{Z}} Q_q$（带微分 $d(x \otimes y) = dx \otimes y + (-1)^{\deg x} x \otimes dy$）是 $\mathbb{Z}$ 的自由 $\mathbb{Z}[G \times H]$-消解。对两个自由阿贝尔链复形的张量积，代数拓扑与同调代数给出**Künneth 公式**：

$$0 \to \bigoplus_{p+q=n} H_p(G, \mathbb{Z}) \otimes_{\mathbb{Z}} H_q(H, \mathbb{Z}) \to H_n(G \times H, \mathbb{Z}) \to \bigoplus_{p+q=n-1} \operatorname{Tor}_1^{\mathbb{Z}}\big(H_p(G, \mathbb{Z}), H_q(H, \mathbb{Z})\big) \to 0,$$

且该短正合列分裂（不自然）。

**实战计算 $H^n(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1))$（$n = 1, 2, 3$）**：先由第 3.3 节 $\mathbb{Z}_2$ 的周期消解施加 $\mathbb{Z} \otimes_{\mathbb{Z}[\mathbb{Z}_2]} -$，得链复形 $\cdots \xrightarrow{\times 2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{\times 2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \to 0$，于是整系数群同调为 $H_0(\mathbb{Z}_2, \mathbb{Z}) = \mathbb{Z}$、$H_{2k-1}(\mathbb{Z}_2, \mathbb{Z}) = \mathbb{Z}_2$、$H_{2k}(\mathbb{Z}_2, \mathbb{Z}) = 0$（$k \ge 1$）。代入 Künneth 公式（记住 $\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}, -) = 0$ 与 $\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}_2, \mathbb{Z}_2) \cong \mathbb{Z}_2$）：

- **$n = 1$**：张量项 $(H_1 \otimes H_0) \oplus (H_0 \otimes H_1) = \mathbb{Z}_2 \oplus \mathbb{Z}_2$；$\operatorname{Tor}$ 项（$p+q=0$）为 $\operatorname{Tor}_1(\mathbb{Z}, \mathbb{Z}) = 0$。故 $H_1(\mathbb{Z}_2^2, \mathbb{Z}) \cong \mathbb{Z}_2^2 \implies H^1(\mathbb{Z}_2^2, U(1)) \cong \mathbb{Z}_2^2$。
- **$n = 2$**：张量项 $H_1 \otimes H_1 = \mathbb{Z}_2 \otimes_{\mathbb{Z}} \mathbb{Z}_2 \cong \mathbb{Z}_2$；$\operatorname{Tor}$ 项（$p+q=1$）全含自由群 $\mathbb{Z}$ 故为 $0$。故 $H_2(\mathbb{Z}_2^2, \mathbb{Z}) \cong \mathbb{Z}_2 \implies H^2(\mathbb{Z}_2^2, U(1)) \cong \mathbb{Z}_2$（与第 4.2 节完全吻合！）。
- **$n = 3$**：张量项 $(H_3 \otimes H_0) \oplus (H_0 \otimes H_3) = \mathbb{Z}_2^2$；$\operatorname{Tor}$ 项（$p+q=2$）贡献唯一非零项 $\operatorname{Tor}_1^{\mathbb{Z}}(H_1, H_1) = \operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}_2, \mathbb{Z}_2) \cong \mathbb{Z}_2$！因序列分裂，得 $H_3(\mathbb{Z}_2^2, \mathbb{Z}) \cong \mathbb{Z}_2^3 \implies H^3(\mathbb{Z}_2^2, U(1)) \cong \mathbb{Z}_2^3$（恰对应 2 个 Type-I 生成元 + 1 个 Type-II 生成元）。

再与第三个 $\mathbb{Z}_2$ 做一次 Künneth，立刻算出 $H_3(\mathbb{Z}_2^3, \mathbb{Z})$ 的张量项 $(H_3(\mathbb{Z}_2^2)\otimes H_0) \oplus (H_2(\mathbb{Z}_2^2)\otimes H_1) \oplus (H_0\otimes H_3) = \mathbb{Z}_2^3 \oplus \mathbb{Z}_2 \oplus \mathbb{Z}_2 = \mathbb{Z}_2^5$ 与 $\operatorname{Tor}$ 项 $\operatorname{Tor}_1(H_1(\mathbb{Z}_2^2), H_1) = \mathbb{Z}_2^2$，合计 $\mathbb{Z}_2^7$——其中那额外的一份 $H_2(\mathbb{Z}_2^2) \otimes H_1 \cong \mathbb{Z}_2$ 正是 Type-III 3-上循环的归宿！

### 5.3 Bockstein 同态与杯积：从 $\beta_2(a) = a \cup a$ 到 Bockstein 反常

凡系数群的短正合列 $0 \to A \to B \to C \to 0$，由于自由链复形 $C_\bullet$ 逐项投射，作用 $\operatorname{Hom}_{\mathbb{Z}}(C_\bullet, -)$ 严格保持短正合列 $0 \to \operatorname{Hom}(C_\bullet, A) \to \operatorname{Hom}(C_\bullet, B) \to \operatorname{Hom}(C_\bullet, C) \to 0$，从而长正合列给出的连接同态称为 **Bockstein 同态（Bockstein homomorphism）**。最常用的有两类：

**1. 整系数相位 Bockstein**：来自 $0 \to \mathbb{Z} \to \mathbb{R} \to \mathbb{R}/\mathbb{Z} \to 0$ 的连接同态 $\beta\colon H^k(-, \mathbb{R}/\mathbb{Z}) \to H^{k+1}(-, \mathbb{Z})$。如第 3.3 节已证，对任意有限群，因 $\mathbb{R}$ 无环（$H^k(G, \mathbb{R}) = 0, k \ge 1$），$\beta$ 对所有 $k \ge 1$ 是同构。

**2. 模 $n$ Bockstein $\beta_n$**：来自以下两个密切相关的系数短正合列

$$0 \to \mathbb{Z} \xrightarrow{\times n} \mathbb{Z} \xrightarrow{\bmod n} \mathbb{Z}_n \to 0, \qquad 0 \to \mathbb{Z}_n \xrightarrow{\times n} \mathbb{Z}_{n^2} \xrightarrow{\bmod n} \mathbb{Z}_n \to 0,$$

分别导出整提升 Bockstein $\tilde{\beta}_n\colon H^k(-, \mathbb{Z}_n) \to H^{k+1}(-, \mathbb{Z})$ 与模 $n$ Bockstein $\beta_n\colon H^k(-, \mathbb{Z}_n) \to H^{k+1}(-, \mathbb{Z}_n)$，两者满足 $\beta_n = (\bmod n) \circ \tilde{\beta}_n$。

按第 2.2 节的图追踪口诀，立刻写出**显式上链提升公式**：给定上循环 $a \in Z^k(C, \mathbb{Z}_n)$，把 $a$ 的每个取值任意提升为整数 $\tilde{a} \in C^k(C, \mathbb{Z})$（例如取 $\{0, 1, \dots, n-1\}$ 中的代表元）。因为 $\delta a \equiv 0 \pmod{n}$，整数上链 $\delta \tilde{a}$ 的每个值必为 $n$ 的倍数，于是拉回 $\times n$ 得到合法的整上链 $\frac{1}{n}\delta\tilde{a} \in Z^{k+1}(C, \mathbb{Z})$（$\delta(\frac{1}{n}\delta\tilde{a}) = \frac{1}{n}\delta^2\tilde{a} = 0$）：

$$\boxed{\;\tilde{\beta}_n([a]) = \left[\frac{1}{n}\,\delta \tilde{a}\right] \in H^{k+1}(C, \mathbb{Z}), \qquad \beta_n([a]) = \left[\frac{1}{n}\,\delta \tilde{a} \bmod n\right] \in H^{k+1}(C, \mathbb{Z}_n).\;}$$

顺手立见 $\beta_n^2 = 0$：把 $\beta_n([a])$ 提升回 $\mathbb{Z}$ 时，可直接取已经闭合的整上循环 $\frac{1}{n}\delta\tilde{a}$，其上边缘严格为零，故 $\beta_n(\beta_n([a])) = 0$！

**杯积与 $H^*(\mathbb{Z}_2, \mathbb{Z}_2)$ 上的显式演练**：对系数取自交换环 $R$（如 $\mathbb{Z}$ 或 $\mathbb{Z}_2$，带平凡 $G$-作用）的群上链 $u \in C^p(G, R)$、$v \in C^q(G, R)$，定义**杯积（cup product）** $(u \cup v)(g_1, \dots, g_{p+q}) := u(g_1, \dots, g_p)\, v(g_{p+1}, \dots, g_{p+q}) \in C^{p+q}(G, R)$。直接展开验证满足分次 Leibniz 律 $\delta(u \cup v) = (\delta u) \cup v + (-1)^p u \cup (\delta v)$，因而诱导出上同调环上的双线性乘法 $\cup\colon H^p(G, R) \times H^q(G, R) \to H^{p+q}(G, R)$。

现在取 $G = \mathbb{Z}_2 = \{0, 1\}$，$a \in Z^1(\mathbb{Z}_2, \mathbb{Z}_2)$ 为生成元 $a(g) = g \bmod 2$。将其提升为整上链 $\tilde{a}(0) = 0, \tilde{a}(1) = 1$，逐点计算 $(\delta^1 \tilde{a})(g_1, g_2) = \tilde{a}(g_2) - \tilde{a}([g_1+g_2]_2) + \tilde{a}(g_1)$：

- $(g_1, g_2) = (0,0), (1,0), (0,1)$ 时，分别为 $0 - 0 + 0 = 0$、$0 - 1 + 1 = 0$、$1 - 1 + 0 = 0$；
- $(g_1, g_2) = (1, 1)$ 时，$1 - 0 + 1 = 2$！

因此在上链层面就精确成立：

$$\left(\frac{1}{2}\,\delta^1 \tilde{a}\right)(g_1, g_2) = g_1 g_2 = a(g_1) a(g_2) = (a \cup a)(g_1, g_2) \pmod{2} \implies \beta_2([a]) = [a \cup a] \in H^2(\mathbb{Z}_2, \mathbb{Z}_2).$$

进一步与 $a$ 做杯积，即构造出 $H^3(\mathbb{Z}_2, \mathbb{Z}_2) \cong \mathbb{Z}_2$ 的非平凡元 $(a \cup \beta_2(a))(g_1, g_2, g_3) = a(g_1)\cdot (\beta_2(a))(g_2, g_3) = g_1 g_2 g_3 \pmod{2}$。把 $\mathbb{Z}_2$ 通过 $x \mapsto (-1)^x = e^{i\pi x}$ 嵌入 $U(1)$，得到的 $U(1)$-值 3-上循环正是

$$\omega(g_1, g_2, g_3) = (-1)^{(a \cup \beta_2(a))(g_1, g_2, g_3)} = (-1)^{g_1 g_2 g_3} = \omega_{\mathrm{I}}(g_1, g_2, g_3)!$$

更进一步，若对其再做一次整提升 Bockstein，由 Leibniz 律与 $\delta(\tilde{\beta}_2(a)) = 0$ 直接得到 $\frac{1}{2}\delta^3(\tilde{a}\cup \tilde{\beta}_2(a)) = \tilde{\beta}_2(a) \cup \tilde{\beta}_2(a) \in Z^4(\mathbb{Z}_2, \mathbb{Z})$，这正是 $\omega_{\mathrm{I}}$ 在同构 $\beta\colon H^3(\mathbb{Z}_2, U(1)) \xrightarrow{\sim} H^4(\mathbb{Z}_2, \mathbb{Z})$ 下的像！这就是高能与凝聚态物理中频繁出现的“**Bockstein 上循环 / Bockstein 反常**”的数学真身（例如 Steenrod 平方 $\mathrm{Sq}^1 = \beta_2$、费米子统计相位与广义对称性反常，见[广义对称性与高阶上同调分类](../../condensed-matter/docs/16-generalized-symmetries-statistics-classification.md)）。

---

## 6. 滤过、分次商群与谱序列入门

前几节我们处理的都是单个短正合列（把一个对象拆成两层）。但在高维拓扑相分类、群扩张塔或带多阶同伦群的广义上同调中，目标群 $H$ 往往被拆成 $N+1$ 层——这就是**滤过**与**谱序列**的舞台。

### 6.1 有限滤过、相伴分次对象与扩张问题

阿贝尔群（或 $R$-模）$H$ 上的一个**有限递增滤过（filtration）**是一串嵌套子群

$$0 = F_{-1} H \subseteq F_0 H \subseteq F_1 H \subseteq \cdots \subseteq F_N H = H,$$

其**相伴分次对象（associated graded object）**由逐层商群组成：

$$\operatorname{Gr}_p H := F_p H / F_{p-1} H \qquad (p = 0, 1, \dots, N).$$

（注：在上同调型谱序列中也常采用**递减滤过** $H = F^0 H \supseteq F^1 H \supseteq \cdots \supseteq F^{N+1} H = 0$，相伴分次为 $\operatorname{Gr}^p H := F^p H / F^{p+1} H$。二者本质完全相同——把下标反转令 $F_m H := F^{N-m} H$ 即把递减滤过变为递增滤过，只是从塔顶往下读还是从塔底往上读的区别。）

**核心警示——扩张问题（extension problem）**：即便你把所有相伴分次商群 $\operatorname{Gr}_p H$ 算得一清二楚，也**不能唯一确定群 $H$ 本身**，因为每一层之间都夹着短正合列 $0 \to F_{p-1} H \to F_p H \to \operatorname{Gr}_p H \to 0$。最经典的最小例子：已知 $\operatorname{Gr}_0 H = \mathbb{Z}_2$ 且 $\operatorname{Gr}_1 H = \mathbb{Z}_2$，短正合列 $0 \to \mathbb{Z}_2 \to H \to \mathbb{Z}_2 \to 0$ 存在**两个不同构的解**——分裂解 $H \cong \mathbb{Z}_2 \oplus \mathbb{Z}_2$ 与非分裂解 $H \cong \mathbb{Z}_4$，恰好由 $\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}_2, \mathbb{Z}_2) \cong \mathbb{Z}_2$ 分类！物理中这对应着“两层 $\mathbb{Z}_2$ 拓扑不变量堆叠后，两次叠加未必回到平凡，而是落入低一层给出 $\mathbb{Z}_4$ 群律”（群堆叠扩张）。

### 6.2 谱序列的核心机制：为何 $E_\infty^{p,q}$ 必是 $E_2^{p,q}$ 的子商 $I/N$

一个（第一象限、上同调型）**谱序列（spectral sequence）**像一本多页账本 $\{(E_r^{p,q}, d_r)\}_{r \ge r_0}$（通常从 $r_0 = 2$ 或 $1$ 开始，对 $p \lt 0$ 或 $q \lt 0$ 有 $E_r^{p,q} = 0$）：

**1.** 第 $r$ 页上有一个双分次阿贝尔群格点 $\{E_r^{p,q}\}_{p,q \ge 0}$，以及斜向微分 $d_r^{p,q}\colon E_r^{p,q} \to E_r^{p+r,\, q-r+1}$ 满足 $d_r \circ d_r = 0$（注意 $d_r$ 把总次数 $p + q$ 严格加 $1$：$(p+r)+(q-r+1) = p+q+1$）。

**2.** 翻到下一页的规则就是**取该页微分的上同调**：

$$E_{r+1}^{p,q} := \frac{\ker\big(d_r\colon E_r^{p,q} \to E_r^{p+r,\, q-r+1}\big)}{\operatorname{im}\big(d_r\colon E_r^{p-r,\, q+r-1} \to E_r^{p,q}\big)}.$$

**3.** **为何稳定页 $E_\infty^{p,q}$ 必然是 $E_2^{p,q}$ 的一个子商（subquotient）$I/N$？**

这是整套理论最值得刻在脑海里的结构定理。对固定格点 $(p, q)$，用数学归纳法在 $E_2^{p,q}$ 内部构造两条单调逼近的子群链：

$$0 = B_2^{p,q} \subseteq B_3^{p,q} \subseteq \cdots \subseteq B_r^{p,q} \subseteq \cdots \subseteq Z_r^{p,q} \subseteq \cdots \subseteq Z_3^{p,q} \subseteq Z_2^{p,q} = E_2^{p,q},$$

使得每一页都自然同构于 $E_r^{p,q} \cong Z_r^{p,q} / B_r^{p,q}$！归纳步清晰无比：

- **出去的微分 $d_r\colon E_r^{p,q} \to E_r^{p+r, q-r+1}$ 切小分子**：其核是 $E_r^{p,q} = Z_r^{p,q}/B_r^{p,q}$ 的子群，由对应定理必形如 $Z_{r+1}^{p,q} / B_r^{p,q}$（其中 $B_r^{p,q} \subseteq Z_{r+1}^{p,q} \subseteq Z_r^{p,q}$）；
- **进来的微分 $d_r\colon E_r^{p-r, q+r-1} \to E_r^{p,q}$ 撑大分母**：因 $d_r^2 = 0$，其像落入 $\ker d_r$ 内，故形如 $B_{r+1}^{p,q} / B_r^{p,q}$（其中 $B_r^{p,q} \subseteq B_{r+1}^{p,q} \subseteq Z_{r+1}^{p,q}$）；
- 由群的第三同构定理，立得

$$E_{r+1}^{p,q} = \frac{\ker d_r}{\operatorname{im} d_r} = \frac{Z_{r+1}^{p,q} / B_r^{p,q}}{B_{r+1}^{p,q} / B_r^{p,q}} \cong \frac{Z_{r+1}^{p,q}}{B_{r+1}^{p,q}}!$$

在第一象限中，对任意固定 $(p, q)$，只要翻页到 $r \gt \max(p, q+1)$，进来的微分源头 $p - r \lt 0$ 为零，出去的微分终点 $q - r + 1 \lt 0$ 也为零，于是此后 $Z_r, B_r$ 不再变化，在有限步内稳定到 $E_\infty^{p,q}$：

$$\boxed{\;E_\infty^{p,q} \cong I / N, \qquad I := \bigcap_{r \ge 2} Z_r^{p,q} \subseteq E_2^{p,q}, \qquad N := \bigcup_{r \ge 2} B_r^{p,q} \subseteq I.\;}$$

所谓谱序列**收敛到**分次群 $H^*$（记作 $E_2^{p,q} \Longrightarrow H^{p+q}$），即指每个 $H^n$ 上存在有限滤过，使其相伴分次商群恰好是总次数 $p + q = n$ 那条斜对角线上的稳定页：$E_\infty^{p,q} \cong F^p H^{p+q} / F^{p+1} H^{p+q}$（等价地，按递增指标写作 $F_q H^{p+q} / F_{q-1} H^{p+q}$）。

**直击高维物理分类定理的底层逻辑**：当你看到诸如图论/同调物理文献中“$d$-维对称性或统计分类群存在有限滤过 $0 = F_{-1} \subseteq F_0 \subseteq \cdots \subseteq F_d = \mathcal{S}$，且每层商群 $F_m / F_{m-1} \cong I_m / N_m$ 是 $H^{d+1-m}(K(G, q), Q_m)$ 的一个子商”这样的定理时（如高阶对称性与统计分类，详见[广义对称性与高阶上同调分类](../../condensed-matter/docs/16-generalized-symmetries-statistics-classification.md)），你现在一眼就能看透它的全部几何与代数含义：

- $H^{d+1-m}(K(G, q), Q_m)$ 是 $E_2$ 页上的原始候选数据（$m$-维缺陷层携带的局部不变量 $Q_m$）；
- 分子子群 $I_m = \bigcap \ker d_r$ 是**无障碍子群**（所有往更高维/更低层去的反常障碍微分 $d_r$ 全部消失，该层数据能一致延伸到全系统）；
- 分母子群 $N_m = \bigcup \operatorname{im} d_r$ 是**平凡化子群**（能被更低维层上的局域形变或规范重定义吸收掉的冗余数据）；
- 最终把各层 $I_m / N_m$ 拼回总分类群 $\mathcal{S}$ 时，仍须逐层求解上述群扩张问题！

### 6.3 两个必知实例与广义上同调原型

**实例一：双复形谱序列（Double Complex Spectral Sequence）**

设 $K^{\bullet,\bullet} = \{K^{p,q}\}_{p,q \ge 0}$ 是第一象限双复形，配有水平微分 $d_h\colon K^{p,q} \to K^{p+1,q}$ 与竖直微分 $d_v\colon K^{p,q} \to K^{p,q+1}$，满足 $d_h^2 = 0$、$d_v^2 = 0$ 及**反对易条件** $d_h d_v + d_v d_h = 0$。构造其**全复形（total complex）** $\operatorname{Tot}^n(K) := \bigoplus_{p+q=n} K^{p,q}$ 与全微分 $D := d_h + d_v$（$D^2 = d_h^2 + d_h d_v + d_v d_h + d_v^2 = 0$）。

在 $\operatorname{Tot}(K)$ 上按列指标过滤 $F^p \operatorname{Tot}^n := \bigoplus_{i \ge p,\; i+j=n} K^{i,j}$ 与按行指标过滤 $F'^q \operatorname{Tot}^n := \bigoplus_{j \ge q,\; i+j=n} K^{i,j}$，导出**两个收敛到同一个全上同调 $H^{p+q}(\operatorname{Tot}(K))$ 的谱序列**：

$${}^{\mathrm{I}}E_2^{p,q} = H_h^p\big(H_v^q(K)\big) \Longrightarrow H^{p+q}(\operatorname{Tot}(K)), \qquad {}^{\mathrm{II}}E_2^{p,q} = H_v^p\big(H_h^q(K)\big) \Longrightarrow H^{p+q}(\operatorname{Tot}(K)).$$

高阶微分 $d_2\colon {}^{\mathrm{I}}E_2^{p,q} \to {}^{\mathrm{I}}E_2^{p+2, q-1}$ 其实就是**楼梯状的蛇引理图追踪**：取代表元 $x \in K^{p,q}$ 满足 $d_v x = 0$（从而定出 $E_1$ 类）且 $[d_h x] = 0 \in H_v^q$（从而定出 $E_2$ 类），于是存在 $y \in K^{p+1, q-1}$ 使 $d_h x = -d_v y$；接着看 $d_h y \in K^{p+2, q-1}$，它满足 $d_v(d_h y) = -d_h(d_v y) = d_h^2 x = 0$，故 $[d_h y]$ 给出良定义的类 $d_2([x]) := [d_h y] \in {}^{\mathrm{I}}E_2^{p+2, q-1}$！当一个方向的复形是正合的（${}^{\mathrm{II}}E_2$ 坍缩到单行或单列），比较两个谱序列即可立得同构——这是证明 de Rham 定理、Čech-de Rham 同构及 Grothendieck 复合函子谱序列的万能手法。

**实例二：Lyndon–Hochschild–Serre（LHS）谱序列**

设 $1 \to N \to G \to Q \to 1$（$Q = G/N$）是群的短正合列，$M$ 为 $G$-模。则 $H^q(N, M)$ 自然带有商群 $Q$ 的共轭作用，且存在收敛到 $H^{p+q}(G, M)$ 的第一象限谱序列：

$$\boxed{\;E_2^{p,q} = H^p\big(Q,\; H^q(N, M)\big) \Longrightarrow H^{p+q}(G, M).\;}$$

（直觉来源：不动点函子满足 $(-)^G = ((-)^N)^Q$，LHS 正是这两个左正合函子复合后的 Grothendieck 导函子谱序列。）

立即从 $E_2$ 页左下角 $(0,1), (1,0), (2,0)$ 读出著名的**五项低阶正合列（five-term exact sequence）**：

$$0 \to H^1(Q, M^N) \xrightarrow{\operatorname{Inf}} H^1(G, M) \xrightarrow{\operatorname{Res}} H^1(N, M)^Q \xrightarrow{\;d_2\;} H^2(Q, M^N) \xrightarrow{\operatorname{Inf}} H^2(G, M),$$

其中 $\operatorname{Inf}$ 为膨胀（拉回）、$\operatorname{Res}$ 为限制，连接同态 $d_2\colon E_2^{0,1} \to E_2^{2,0}$ 称为**越界同态（transgression）**。

**点睛对比实验：$G = \mathbb{Z}_2 \times \mathbb{Z}_2$ vs $G = \mathbb{Z}_4$（系数 $M = U(1)$，平凡作用）**

两个群都是 $1 \to \mathbb{Z}_2 \to G \to \mathbb{Z}_2 \to 1$ 的扩张（前者分裂，后者非分裂），因此它们的 LHS 谱序列拥有**完全一模一样的 $E_2$ 页**！利用第 3.3 节结果（$H^q(\mathbb{Z}_2, U(1))$ 依次为 $U(1), \mathbb{Z}_2, 0, \mathbb{Z}_2, \dots$，而对所有 $p \ge 0$ 有 $H^p(\mathbb{Z}_2, \mathbb{Z}_2) \cong \mathbb{Z}_2$），写出 $E_2^{p,q}$ 低阶格点表：

| $q \setminus p$ | $p = 0$ | $p = 1$ | $p = 2$ | $p = 3$ | $p = 4$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $q = 3$ | $\mathbb{Z}_2$ | $\mathbb{Z}_2$ | $\mathbb{Z}_2$ | $\mathbb{Z}_2$ | $\mathbb{Z}_2$ |
| $q = 2$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $q = 1$ | $\mathbb{Z}_2$ | $\mathbb{Z}_2$ | $\mathbb{Z}_2$ | $\mathbb{Z}_2$ | $\mathbb{Z}_2$ |
| $q = 0$ | $U(1)$ | $\mathbb{Z}_2$ | $0$ | $\mathbb{Z}_2$ | $0$ |

现在观察同一张表如何给出两个截然不同的答案：

**1. 分裂情形 $G = \mathbb{Z}_2 \times \mathbb{Z}_2$**：因 $G \to Q$ 有截面，边沿映射 $E_2^{p,0} = H^p(Q, U(1)) \to H^p(G, U(1))$ 必单射，故所有射向 $q = 0$ 行的微分皆为零！特别地，$d_2\colon E_2^{1,1} \to E_2^{3,0}$ 为零。于是 $p + q = 2$ 斜线上唯一非零项 $E_\infty^{1,1} = \mathbb{Z}_2$ 完好存活，再次给出 $H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$；而 $p + q = 1$ 给出分裂扩张 $H^1 \cong \mathbb{Z}_2 \oplus \mathbb{Z}_2$，$p + q = 3$ 上三个 $\mathbb{Z}_2$ 全部存活并分裂给出 $H^3 \cong \mathbb{Z}_2^3$！

**2. 非分裂情形 $G = \mathbb{Z}_4$**：第 3.3 节已算得 $H^1(\mathbb{Z}_4, U(1)) = \mathbb{Z}_4$、$H^2(\mathbb{Z}_4, U(1)) = 0$、$H^3(\mathbb{Z}_4, U(1)) = \mathbb{Z}_4$。这在谱序列中展现得淋漓尽致：
- 在 $p + q = 1$ 处，$d_2\colon E_2^{0,1} \to E_2^{2,0} = 0$ 为零，两个 $\mathbb{Z}_2$ 全部存活，但遭遇**非平凡扩张问题** $0 \to \mathbb{Z}_2 \to H^1(\mathbb{Z}_4, U(1)) \to \mathbb{Z}_2 \to 0$，拼成 $\mathbb{Z}_4$！
- 在 $p + q = 2$ 处，微分 $d_2\colon E_2^{1,1} = \mathbb{Z}_2 \xrightarrow{\sim} E_2^{3,0} = \mathbb{Z}_2$ 成为**同构**！它把 $(1,1)$ 处切空（$I = 0$，故 $H^2(\mathbb{Z}_4, U(1)) = 0$），同时把 $(3,0)$ 处商掉（$N = \mathbb{Z}_2$）！
- 在 $p + q = 3$ 处，$(3,0)$ 被 $d_2$ 消灭后只剩 $(2,1)$ 与 $(0,3)$ 两份 $\mathbb{Z}_2$ 存活，再经一次非平凡扩张拼成 $H^3(\mathbb{Z}_4, U(1)) \cong \mathbb{Z}_4$！

**广义上同调原型——Atiyah–Hirzebruch 谱序列（AHSS）**：把群扩张换成 CW 复形 $X$（特别是分类空间 $BG = K(G, 1)$ 或高阶 Eilenberg–MacLane 空间 $K(G, q)$）的骨架滤过，把普通上同调换成任意广义上同调理论 $E^*$（如复 $K$-理论、配边理论或可逆拓扑相分类谱），就得到 **Atiyah–Hirzebruch 谱序列**：

$$E_2^{p,q} = H^p\big(X,\; E^q(\mathrm{pt})\big) \Longrightarrow E^{p+q}(X).$$

它的 $E_2$ 页完全由普通上同调拼出，高阶微分 $d_r$ 由上同调运算（如 Bockstein $\beta_2$、Steenrod 平方 $\mathrm{Sq}^2$ 等）主导，而稳定页 $E_\infty^{p,q} = I/N$ 精确给出每层的相伴分次商群。这正是当代数学物理研究费米子 SPT、广义对称性与高阶反常分类的通用计算骨架（后续在[分类空间与 Eilenberg–MacLane 空间](../../topology/docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)与[广义对称性与高阶上同调分类](../../condensed-matter/docs/16-generalized-symmetries-statistics-classification.md)中全面展开）。

---

## 小结

1. **导函子引擎**：蛇引理把短正合列变为长正合列；用投射消解取代单模再施加 $\operatorname{Hom}_R(-, M)$ 或 $- \otimes_R M$，得到 $\operatorname{Ext}_R^n$ 与 $\operatorname{Tor}_n^R$。在 $\mathbb{Z}$ 上，$\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}_m, \mathbb{Z}_n) \cong \operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}_m, \mathbb{Z}_n) \cong \mathbb{Z}_{\gcd(m,n)}$，且可除群（如 $\mathbb{R}, U(1)$）为内射 $\mathbb{Z}$-模。
2. **群上同调与计算**：$H^n(G, M) = \operatorname{Ext}_{\mathbb{Z}[G]}^n(\mathbb{Z}, M)$ 可用 Bar 消解写显式上循环，也可用最简自由消解（如 $\mathbb{Z}_m$ 的 $(g-1, N)$ 周期消解）速算；对任意有限群，群平均论证给出 $H^n(G, \mathbb{R}) = 0$（$n \ge 1$），从而 $H^n(G, U(1)) \cong H^{n+1}(G, \mathbb{Z})$。
3. **低阶上同调字典**：$H^2(G, A)$ 一一对应中心扩张与射影表示（$H^2(\mathbb{Z}_2^2, U(1)) \cong \mathbb{Z}_2$ 由 Pauli 矩阵实现）；$H^3(G, U(1))$ 分类结合子与 2D SPT / 1D 反常（$\mathbb{Z}_2$ 上的 $\omega_{\mathrm{I}} = (-1)^{abc}$ 与 $\mathbb{Z}_2^3$ 上倾斜积非平凡的 $\omega_{\mathrm{III}} = (-1)^{a_1 b_2 c_3}$）。
4. **UCT、Künneth 与 Bockstein**：UCT 与 Künneth 将乘积群和任意系数归约到整系数群同调；系数短正合列导出的 Bockstein 同态 $\beta_n([a]) = [\frac{1}{n}\delta\tilde{a} \bmod n]$ 通过 $\beta_2(a) = a \cup a$ 与 $a \cup \beta_2(a)$ 直接产出物理中的 Bockstein 上循环。
5. **滤过与谱序列**：谱序列逐页取上同调保证 $E_\infty^{p,q} = I/N$ 恒为 $E_2^{p,q}$ 的子商（$I = \bigcap \ker d_r$ 为无障碍子群，$N = \bigcup \operatorname{im} d_r$ 为平凡化子群），并伴随有限步群扩张问题；LHS 与 AHSS 则是群扩张与高维拓扑分类的核心实例。

---

## 自检问题

### 问题 1：有限循环群上同调与反幺正（时间反演）作用的对比

利用第 3.3 节的 2-周期自由消解，完整计算：
(1) $H^n(\mathbb{Z}_m, \mathbb{Z})$ 与 $H^n(\mathbb{Z}_m, U(1))$（平凡作用），并核对 $H^n(\mathbb{Z}_m, U(1)) \cong H^{n+1}(\mathbb{Z}_m, \mathbb{Z})$ 对所有 $n \ge 1$ 成立；
(2) 若 $G = \mathbb{Z}_2 = \{1, T\}$ 通过**复共轭**非平凡作用在 $U(1)$ 上（记作 $U(1)_T$：乘法记号 $T\cdot z = z^{-1}$，加法记号 $\mathbb{R}/\mathbb{Z}$ 上 $T\cdot x = -x$），计算所有 $n \ge 0$ 的 $H^n(\mathbb{Z}_2, U(1)_T)$，并指出 $n = 2$ 的物理含义。

<details markdown="1">
<summary>点击显示答案</summary>

**(1) 平凡作用的情形**：

对 $G = \mathbb{Z}_m = \langle g \mid g^m = 1 \rangle$，2-周期自由消解施加 $\operatorname{Hom}_{\mathbb{Z}[G]}(-, M)$ 得上链复形 $0 \to M \xrightarrow{g-1} M \xrightarrow{N} M \xrightarrow{g-1} M \xrightarrow{N} \cdots$（其中 $N = 1 + g + \cdots + g^{m-1}$）。当作用平凡时，$g - 1 = 0$ 而 $N = \times m$：

- 对 $M = \mathbb{Z}$：复形为 $0 \to \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{\times m} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{\times m} \cdots$。
  - $n = 0$：$H^0(\mathbb{Z}_m, \mathbb{Z}) = \ker(0) = \mathbb{Z}$；
  - $n = 2k-1$（$k \ge 1$）：$H^{2k-1}(\mathbb{Z}_m, \mathbb{Z}) = \ker(\times m) / \operatorname{im}(0) = 0$；
  - $n = 2k$（$k \ge 1$）：$H^{2k}(\mathbb{Z}_m, \mathbb{Z}) = \ker(0) / \operatorname{im}(\times m) = \mathbb{Z}/m\mathbb{Z} = \mathbb{Z}_m$。
- 对 $M = U(1) \cong \mathbb{R}/\mathbb{Z}$：复形为 $0 \to \mathbb{R}/\mathbb{Z} \xrightarrow{0} \mathbb{R}/\mathbb{Z} \xrightarrow{\times m} \mathbb{R}/\mathbb{Z} \xrightarrow{0} \cdots$。
  - $n = 0$：$H^0(\mathbb{Z}_m, U(1)) = \mathbb{R}/\mathbb{Z} \cong U(1)$；
  - $n = 2k-1$（$k \ge 1$）：$H^{2k-1}(\mathbb{Z}_m, U(1)) = \ker(\times m\colon \mathbb{R}/\mathbb{Z} \to \mathbb{R}/\mathbb{Z}) = \frac{1}{m}\mathbb{Z}/\mathbb{Z} \cong \mathbb{Z}_m$；
  - $n = 2k$（$k \ge 1$）：因 $\mathbb{R}/\mathbb{Z}$ 可除，$m(\mathbb{R}/\mathbb{Z}) = \mathbb{R}/\mathbb{Z}$，故 $H^{2k}(\mathbb{Z}_m, U(1)) = (\mathbb{R}/\mathbb{Z})/(\mathbb{R}/\mathbb{Z}) = 0$。

逐阶核对：$n$ 为奇数时 $H^n(\mathbb{Z}_m, U(1)) = \mathbb{Z}_m = H^{n+1}(\mathbb{Z}_m, \mathbb{Z})$；$n \ge 2$ 为偶数时 $H^n(\mathbb{Z}_m, U(1)) = 0 = H^{n+1}(\mathbb{Z}_m, \mathbb{Z})$，对所有 $n \ge 1$ 完全吻合。

**(2) 时间反演作用 $M = U(1)_T \cong (\mathbb{R}/\mathbb{Z})_T$**：

此时 $T\cdot x = -x$，故两个算子互换角色：$(T - 1)x = -2x$，$Nx = (1 + T)x = 0$，上链复形变为

$$0 \to \mathbb{R}/\mathbb{Z} \xrightarrow{\times(-2)} \mathbb{R}/\mathbb{Z} \xrightarrow{0} \mathbb{R}/\mathbb{Z} \xrightarrow{\times(-2)} \mathbb{R}/\mathbb{Z} \xrightarrow{0} \cdots.$$

注意到 $\ker(\times(-2)) = \{0, \frac{1}{2}\} \cong \mathbb{Z}_2$，而 $\operatorname{im}(\times(-2)) = \mathbb{R}/\mathbb{Z}$（因 $\mathbb{R}/\mathbb{Z}$ 可被 2 整除）：

- $n = 0$：$H^0(\mathbb{Z}_2, U(1)_T) = \ker(\times(-2)) \cong \mathbb{Z}_2$（即实相位 $\{\pm 1\}$）；
- $n = 2k-1$（$k \ge 1$）：$H^{2k-1}(\mathbb{Z}_2, U(1)_T) = \ker(0)/\operatorname{im}(\times(-2)) = (\mathbb{R}/\mathbb{Z})/(\mathbb{R}/\mathbb{Z}) = 0$；
- $n = 2k$（$k \ge 1$）：$H^{2k}(\mathbb{Z}_2, U(1)_T) = \ker(\times(-2))/\operatorname{im}(0) \cong \mathbb{Z}_2$。

物理含义：$H^2(\mathbb{Z}_2, U(1)_T) \cong \mathbb{Z}_2$ 恰好分类时间反演对称性的反幺正射影表示 $T^2 = \pm 1$——其中非平凡元 $T^2 = -1$ 正是半整数自旋的 **Kramers 双重简并**（对应 1D 时间反演保护 SPT 的边界模式）。

</details>

---

### 问题 2：$H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1))$、Pauli 射影表示与 8 阶中心扩张

设 $G = \mathbb{Z}_2 \times \mathbb{Z}_2 = \{(a_1, a_2) \in \{0, 1\}^2\}$，$\omega(a, b) = (-1)^{a_1 b_2}$。
(1) 显式验证 $\delta^2 \omega = 1$ 并证明对任意 1-上链 $\lambda\colon G \to U(1)$，都无法把 $\omega$ 改写成 $\delta^1 \lambda$；
(2) 取 $\omega$ 取值于子群 $\{\pm 1\} \cong \mathbb{Z}_2 \subset U(1)$，按第 4.1 节乘法 $(u, a)(v, b) = (uv\omega(a,b), a+b)$ 构造 8 阶中心扩张群 $E_\omega = \{\pm 1\} \times \mathbb{Z}_2^2$。求 $E_\omega$ 中各元素的阶，判断它同构于 $D_4$ 还是 $Q_8$，并说明为何改取另一个 $\mathbb{Z}_2$-值 2-上循环可以得到另一个非阿贝尔 8 阶群，而两者在 $H^2(G, U(1))$ 中却属于同一个类。

<details markdown="1">
<summary>点击显示答案</summary>

**(1) 2-上循环与非平凡性验证**：

令 $[x+y]_2 \in \{0, 1\}$ 表示模 2 加法，因 $[x+y]_2 \equiv x + y \pmod{2}$，直接计算 $(\delta^2 \omega)(a, b, c)$：

$$(\delta^2 \omega)(a, b, c) = \frac{\omega(b, c)\,\omega(a, [b+c]_2)}{\omega([a+b]_2, c)\,\omega(a, b)} = (-1)^{b_1 c_2 + a_1(b_2+c_2) - (a_1+b_1)c_2 - a_1 b_2} = (-1)^0 = 1.$$

若存在 $\lambda\colon G \to U(1)$ 使得 $\omega(a, b) = (\delta^1 \lambda)(a, b) = \lambda(a)\lambda(b)/\lambda([a+b]_2)$，则对 $e_1 = (1, 0)$ 与 $e_2 = (0, 1)$ 有 $[e_1 + e_2]_2 = [e_2 + e_1]_2$，于是

$$\frac{\omega(e_1, e_2)}{\omega(e_2, e_1)} = \frac{\lambda(e_1)\lambda(e_2)/\lambda(e_1+e_2)}{\lambda(e_2)\lambda(e_1)/\lambda(e_2+e_1)} = 1.$$

但实际算出 $\omega(e_1, e_2)/\omega(e_2, e_1) = (-1)^{1\cdot 1} / (-1)^{0\cdot 0} = -1 \ne 1$，矛盾！故 $[\omega] \ne 1 \in H^2(\mathbb{Z}_2^2, U(1))$。

**(2) 8 阶中心扩张群 $E_\omega$ 的识别**：

在 $E_\omega = \{\pm 1\} \times \mathbb{Z}_2^2$ 中，设 $x = (1, e_1)$、$y = (1, e_2)$、$z = (-1, 0)$（中心元，$z^2 = 1$）：
- $x^2 = (\omega(e_1, e_1), 0) = ((-1)^{1\cdot 0}, 0) = (1, 0) = 1$（2 阶）；
- $y^2 = (\omega(e_2, e_2), 0) = ((-1)^{0\cdot 1}, 0) = (1, 0) = 1$（2 阶）；
- $xy = (\omega(e_1, e_2), e_1+e_2) = (-1, (1,1))$，而 $yx = (\omega(e_2, e_1), e_1+e_2) = (1, (1,1)) = z \cdot xy$，故 $xy \ne yx$（非阿贝尔）；
- 计算 $(xy)^2 = ((-1)^2 \omega((1,1), (1,1)), 0) = ((-1)^{1\cdot 1}, 0) = (-1, 0) = z$，故 $xy$ 是 **4 阶元**！

枚举全部 8 个元的阶：1 个 1 阶元 $(1,0)$；5 个 2 阶元（$z, x, zx, y, zy$）；2 个 4 阶元（$xy, yx$）。两个非阿贝尔 8 阶群中，$Q_8$ 只有 1 个 2 阶元和 6 个 4 阶元，而 $D_4$ 有 5 个 2 阶元和 2 个 4 阶元。因此 $E_\omega \cong D_4$（二面体群，对应关系 $r = xy, s = x$ 满足 $r^4 = s^2 = 1, srs = r^{-1}$）。

**如何得到 $Q_8$ 及其在 $U(1)$ 下的等价**：考虑另一个 $\mathbb{Z}_2$-值 2-上循环 $\omega'(a, b) = (-1)^{a_1 b_2 + a_1 b_1 + a_2 b_2}$（它仍是上循环，因 $a_1 b_1$ 与 $a_2 b_2$ 分别是两个单因子上 $H^2(\mathbb{Z}_2, \mathbb{Z}_2) \cong \mathbb{Z}_2$ 的非平凡上循环）。此时 $x^2 = (-1, 0) = z$、$y^2 = (-1, 0) = z$、$(xy)^2 = ((-1)^{1+1+1}, 0) = z$，恰有 6 个 4 阶元和 1 个 2 阶元，即 $E_{\omega'} \cong Q_8$！

但把系数从 $\mathbb{Z}_2 = \{\pm 1\}$ 放大到 $U(1)$ 后，因 $U(1)$ 中含有虚数单位 $i$，可取 1-上链 $\lambda(a_1, a_2) := i^{a_1 + a_2} \in U(1)$（不在 $\{\pm 1\}$ 内！）。检验对单个 $\mathbb{Z}_2$ 分量：

$$(\delta^1 (i^{a_1}))(a_1, b_1) = \frac{i^{a_1} i^{b_1}}{i^{[a_1+b_1]_2}} = i^{2 a_1 b_1} = (-1)^{a_1 b_1}$$

（因为 $a_1 + b_1 - [a_1+b_1]_2 = 2 a_1 b_1$ 对 $a_1, b_1 \in \{0, 1\}$ 恒成立！）。同理 $(\delta^1(i^{a_2}))(a_2, b_2) = (-1)^{a_2 b_2}$。于是 $\omega' = \omega \cdot \delta^1 \lambda$ 在 $U(1)$ 系数下只差一个 2-上边缘——这就是为何 $H^2(\mathbb{Z}_2^2, \mathbb{Z}_2) \cong \mathbb{Z}_2^3$ 区分 $D_4$ 与 $Q_8$，而投射到 $H^2(\mathbb{Z}_2^2, U(1)) \cong \mathbb{Z}_2$ 时二者合二为一！

</details>

---

### 问题 3：Type-III 3-上循环的验证与倾斜积判别

在 $G = \mathbb{Z}_2^3$（元素记为 $a = (a_1, a_2, a_3) \in \{0, 1\}^3$）上，考虑 $\omega_{\mathrm{III}}(a, b, c) = (-1)^{a_1 b_2 c_3}$。
(1) 显式验证 $\delta^3 \omega_{\mathrm{III}} = 1$；
(2) 计算倾斜积 $i_{e_2} \omega_{\mathrm{III}}$ 与反对称化不变量 $\epsilon_{i_{e_2} \omega_{\mathrm{III}}}(e_1, e_3)$；
(3) 证明任意 Type-I 上循环 $(-1)^{a_i b_i c_i}$ 与 Type-II 上循环 $(-1)^{a_i b_j c_j}$ 经倾斜积后都满足 $\epsilon_{i_g \omega}(a, b) = 1$，从而严格推出 $[\omega_{\mathrm{III}}]$ 非平凡且不属于 Type-I 与 Type-II 生成的子群。

<details markdown="1">
<summary>点击显示答案</summary>

**(1) 3-上循环验证**：

由 $[x+y]_2 \equiv x + y \pmod{2}$，计算 $(\delta^3 \omega_{\mathrm{III}})(a, b, c, d)$ 在 $(-1)$ 上的指数模 2：

$$b_1 c_2 d_3 - (a_1 + b_1) c_2 d_3 + a_1 (b_2 + c_2) d_3 - a_1 b_2 (c_3 + d_3) + a_1 b_2 c_3 \equiv 0 \pmod{2},$$

展开后 8 项两两抵消，故 $\delta^3 \omega_{\mathrm{III}}(a, b, c, d) = (-1)^0 = 1$。

**(2) 计算 $i_{e_2}\omega_{\mathrm{III}}$ 与 $\epsilon_{i_{e_2}\omega_{\mathrm{III}}}(e_1, e_3)$**：

代入 $e_2 = (0, 1, 0)$ 到倾斜积定义 $(i_g \omega)(a, b) = \omega(g, a, b)\omega(a, b, g) / \omega(a, g, b)$：
- $\omega_{\mathrm{III}}(e_2, a, b) = (-1)^{0 \cdot a_2 b_3} = 1$；
- $\omega_{\mathrm{III}}(a, b, e_2) = (-1)^{a_1 b_2 \cdot 0} = 1$；
- $\omega_{\mathrm{III}}(a, e_2, b) = (-1)^{a_1 \cdot 1 \cdot b_3} = (-1)^{a_1 b_3}$。

因此 $(i_{e_2}\omega_{\mathrm{III}})(a, b) = (-1)^{-a_1 b_3} = (-1)^{a_1 b_3}$。接着求交换子不变量：

$$\epsilon_{i_{e_2}\omega_{\mathrm{III}}}(e_1, e_3) = \frac{(i_{e_2}\omega_{\mathrm{III}})(e_1, e_3)}{(i_{e_2}\omega_{\mathrm{III}})(e_3, e_1)} = \frac{(-1)^{1\cdot 1}}{(-1)^{0\cdot 0}} = -1.$$

**(3) 证明 Type-I / II 的 $\epsilon_{i_g\omega} \equiv 1$ 及线性独立性**：

对任意 3-上循环 $\omega \in Z^3(\mathbb{Z}_2^3, U(1))$，映射 $\Phi\colon H^3(\mathbb{Z}_2^3, U(1)) \to \{\pm 1\}$ 定义为 $\Phi([\omega]) := \epsilon_{i_{e_2}\omega}(e_1, e_3)$ 是良定义的群同态（因 $i_{e_2}\colon H^3 \to H^2$ 与 $\epsilon_{(-)}(e_1, e_3)\colon H^2 \to U(1)$ 均为群同态）。直接写出其全反对称公式：

$$\epsilon_{i_g \omega}(a, b) = \frac{\omega(g, a, b)\,\omega(a, b, g)\,\omega(b, g, a)}{\omega(a, g, b)\,\omega(g, b, a)\,\omega(b, a, g)}.$$

- 对 Type-I 生成元 $\omega(x, y, z) = (-1)^{x_i y_i z_i}$：分子指数与分母指数模 2 均为 $3 g_i a_i b_i$，相减恒为 $0 \pmod{2}$，故 $\epsilon_{i_g\omega}(a, b) = 1$。
- 对 Type-II 生成元 $\omega(x, y, z) = (-1)^{x_i y_j z_j}$：分子指数为 $g_i a_j b_j + a_i b_j g_j + b_i g_j a_j$，分母指数为 $a_i g_j b_j + g_i b_j a_j + b_i a_j g_j$，三项一一相等，相减恒为 $0 \pmod{2}$，故 $\epsilon_{i_g\omega}(a, b) = 1$！

因此所有 Type-I 与 Type-II 上循环的任意乘积都落入 $\ker \Phi$ 中（$\Phi = +1$）。然而 $\Phi([\omega_{\mathrm{III}}]) = -1 \ne +1$，立证 $[\omega_{\mathrm{III}}]$ 非平凡且绝不能表示为 Type-I 与 Type-II 上循环的乘积。

</details>

---

### 问题 4：模 2 Bockstein 显式计算与 $\beta_n^2 = 0$ 的双证法

(1) 对 $G = \mathbb{Z}_2 = \{0, 1\}$，设 $a \in Z^1(\mathbb{Z}_2, \mathbb{Z}_2)$ 为 $a(g) = g \bmod 2$，由上链提升公式 $\beta_2([a]) = [\frac{1}{2}\delta\tilde{a} \bmod 2]$ 计算 $\beta_2([a])$ 与 $\beta_2([a \cup a])$（其中 $(a \cup a)(g_1, g_2) = g_1 g_2 \bmod 2$），并检验结果是否与 $H^3(\mathbb{Z}_2, \mathbb{Z}_2)$ 中非平凡元 $a \cup a \cup a$ 区分开来；
(2) 对任意自由链复形 $C_\bullet$ 与任意正整数 $n \ge 2$，分别用“上链提升公式”和“长正合列”两种方法证明 $\beta_n \circ \beta_n = 0$。

<details markdown="1">
<summary>点击显示答案</summary>

**(1) 计算 $\beta_2([a])$ 与 $\beta_2([a \cup a])$**：

- 首先对 $a$ 取整提升 $\tilde{a}(g) = g \in \{0, 1\}$。如正文计算，$(\delta^1 \tilde{a})(g_1, g_2) = g_2 - [g_1 + g_2]_2 + g_1 = 2 g_1 g_2$，故 $\big(\frac{1}{2}\delta^1 \tilde{a}\big)(g_1, g_2) = g_1 g_2$，模 2 后得 $\beta_2([a]) = [a \cup a] \in H^2(\mathbb{Z}_2, \mathbb{Z}_2)$。
- 接着取整提升 $\widetilde{a \cup a}(g_1, g_2) := g_1 g_2 \in \{0, 1\} \subset \mathbb{Z}$。利用精确整恒等式 $[x + y]_2 = x + y - 2xy$（对 $x, y \in \{0, 1\}$ 严格成立），计算其整上边缘：

$$(\delta^2(\widetilde{a \cup a}))(g_1, g_2, g_3) = g_2 g_3 - (g_1 + g_2 - 2 g_1 g_2) g_3 + g_1(g_2 + g_3 - 2 g_2 g_3) - g_1 g_2 = 0!$$

这在整数上恒为零（因 $\widetilde{a \cup a} = \frac{1}{2}\delta^1 \tilde{a}$ 本身就是整上边缘的一半，自然满足 $\delta^2(\frac{1}{2}\delta^1 \tilde{a}) = 0$），故 $\beta_2([a \cup a]) = [\frac{1}{2}\cdot 0 \bmod 2] = 0 \in H^3(\mathbb{Z}_2, \mathbb{Z}_2)$，而不是非平凡元 $[a \cup a \cup a] = [a \cup \beta_2(a)]$。顺带用 Leibniz 律也能瞬间验证：$\beta_2(a \cup a) = \beta_2(a)\cup a + a \cup \beta_2(a) = 2a^3 \equiv 0 \pmod{2}$！

**(2) 证明 $\beta_n \circ \beta_n = 0$ 的两种方法**：

**方法一（上链提升公式直接验证）**：任取 $[x] \in H^k(C, \mathbb{Z}_n)$ 及整提升 $\tilde{x} \in C^k(C, \mathbb{Z})$。定义整上链 $y := \frac{1}{n}\delta\tilde{x} \in C^{k+1}(C, \mathbb{Z})$，则 $\beta_n([x]) = [y \bmod n]$。计算 $\beta_n(\beta_n([x]))$ 时，由于提升的选取不影响上同调类，我们直接选取 $y$ 本身作为 $(y \bmod n)$ 的整提升！于是

$$\delta y = \delta\!\left(\frac{1}{n}\delta\tilde{x}\right) = \frac{1}{n}\,\delta^2 \tilde{x} = 0 \implies \beta_n(\beta_n([x])) = \left[\frac{1}{n}\delta y \bmod n\right] = 0.$$

**方法二（长正合列验证）**：设 $r\colon H^*(C, \mathbb{Z}) \to H^*(C, \mathbb{Z}_n)$ 是模 $n$ 约化同态，它与整提升 Bockstein $\tilde{\beta}_n\colon H^k(C, \mathbb{Z}_n) \to H^{k+1}(C, \mathbb{Z})$ 共同出现在短正合列 $0 \to \mathbb{Z} \xrightarrow{\times n} \mathbb{Z} \xrightarrow{\bmod n} \mathbb{Z}_n \to 0$ 导出的长正合列中：

$$\cdots \to H^{k+1}(C, \mathbb{Z}) \xrightarrow{\;r\;} H^{k+1}(C, \mathbb{Z}_n) \xrightarrow{\;\tilde{\beta}_n\;} H^{k+2}(C, \mathbb{Z}) \to \cdots.$$

由长正合列相邻两步复合为零，必有 $\tilde{\beta}_n \circ r = 0$。而模 $n$ Bockstein 满足 $\beta_n = r \circ \tilde{\beta}_n$（因为短正合列 $0 \to \mathbb{Z}_n \to \mathbb{Z}_{n^2} \to \mathbb{Z}_n \to 0$ 可通过模 $n$ 约化映射接受 $0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}_n \to 0$ 的态射，由连接同态的自然性立得 $\beta_n = r \circ \tilde{\beta}_n$）。因此

$$\beta_n \circ \beta_n = (r \circ \tilde{\beta}_n) \circ (r \circ \tilde{\beta}_n) = r \circ (\tilde{\beta}_n \circ r) \circ \tilde{\beta}_n = r \circ 0 \circ \tilde{\beta}_n = 0.$$

</details>

---

### 问题 5：谱序列子商结构与 LHS 谱序列的扩张问题

(1) 设 $(E_r^{p,q}, d_r)_{r \ge 2}$ 是第一象限上同调谱序列。说明如何通过子群链 $0 = B_2 \subseteq B_3 \subseteq \cdots \subseteq Z_3 \subseteq Z_2 = E_2^{p,q}$ 把稳定页写成 $E_\infty^{p,q} \cong I/N$，并解释为何对任意给定格点 $(p, q)$，当 $r \gt \max(p, q+1)$ 时必有 $E_r^{p,q} = E_\infty^{p,q}$；
(2) 利用第 6.3 节 $1 \to \mathbb{Z}_2 \to G \to \mathbb{Z}_2 \to 1$ 的 LHS 谱序列（系数 $M = U(1)$），写出五项正合列对 $G = \mathbb{Z}_2 \times \mathbb{Z}_2$ 与 $G = \mathbb{Z}_4$ 分别化成的短正合列，说明 $H^1(G, U(1))$ 对应的扩张问题如何在这两个群上给出不同解，以及 $d_2\colon E_2^{1,1} \to E_2^{3,0}$ 的取值如何决定 $H^2(G, U(1))$。

<details markdown="1">
<summary>点击显示答案</summary>

**(1) 子商结构 $I/N$ 与有限步稳定证明**：

对固定 $(p, q)$，令 $Z_2 = E_2^{p,q}$、$B_2 = 0$，则 $E_2^{p,q} = Z_2/B_2$。归纳假设 $E_r^{p,q} \cong Z_r/B_r$（其中 $B_r \subseteq Z_r \subseteq E_2^{p,q}$）。
- 第 $r$ 页出去的微分 $d_r\colon E_r^{p,q} \to E_r^{p+r, q-r+1}$ 的核是 $Z_r/B_r$ 的子群，必唯一对应于满足 $B_r \subseteq Z_{r+1} \subseteq Z_r$ 的子群 $Z_{r+1}$ 使 $\ker d_r = Z_{r+1}/B_r$。
- 第 $r$ 页进来的微分 $d_r\colon E_r^{p-r, q+r-1} \to E_r^{p,q}$ 因 $d_r^2 = 0$，其像含于 $\ker d_r = Z_{r+1}/B_r$ 内，必唯一对应于满足 $B_r \subseteq B_{r+1} \subseteq Z_{r+1}$ 的子群 $B_{r+1}$ 使 $\operatorname{im} d_r = B_{r+1}/B_r$。
- 由第三同构定理，$E_{r+1}^{p,q} = \ker d_r / \operatorname{im} d_r = (Z_{r+1}/B_r)/(B_{r+1}/B_r) \cong Z_{r+1}/B_{r+1}$。

稳定性检查：对第 $r$ 页，进来微分的出发点是 $(p-r, q+r-1)$，当 $r \gt p$ 时 $p - r \lt 0$，由第一象限条件该出发点为 $0$，故 $B_{r+1} = B_r$；出去微分的落脚点是 $(p+r, q-r+1)$，当 $r \gt q + 1$ 时 $q - r + 1 \lt 0$，该落脚点为 $0$，故 $Z_{r+1} = Z_r$。因此只要 $r_1 \gt \max(p, q+1)$，此后所有微分在 $(p, q)$ 处进出皆为零，从而 $I = \bigcap_{r \ge 2} Z_r = Z_{r_1}$、$N = \bigcup_{r \ge 2} B_r = B_{r_1}$，得 $E_\infty^{p,q} = E_{r_1}^{p,q} \cong I/N$。

**(2) LHS 谱序列对比 $G = \mathbb{Z}_2 \times \mathbb{Z}_2$ 与 $G = \mathbb{Z}_4$**：

令 $N = \mathbb{Z}_2$、$Q = G/N = \mathbb{Z}_2$、$M = U(1)$（平凡作用）。此时 $M^N = U(1)$，$H^1(Q, U(1)) = \mathbb{Z}_2$，$H^1(N, U(1))^Q = \mathbb{Z}_2$，$H^2(Q, U(1)) = 0$。代入五项正合列：

$$0 \to \underbrace{H^1(Q, U(1))}_{\mathbb{Z}_2} \xrightarrow{\operatorname{Inf}} H^1(G, U(1)) \xrightarrow{\operatorname{Res}} \underbrace{H^1(N, U(1))^Q}_{\mathbb{Z}_2} \xrightarrow{d_2} \underbrace{H^2(Q, U(1))}_{0} \to H^2(G, U(1)).$$

由于 $H^2(Q, U(1)) = 0$，两个群都自动给出同一条短正合列 $0 \to \mathbb{Z}_2 \xrightarrow{\operatorname{Inf}} H^1(G, U(1)) \xrightarrow{\operatorname{Res}} \mathbb{Z}_2 \to 0$。直接由 $H^1(G, U(1)) = \operatorname{Hom}_{\mathrm{Grp}}(G, U(1))$ 验证扩张问题的两个不同解：
- 当 $G = \mathbb{Z}_2 \times \mathbb{Z}_2$ 时，每个特征标 $\chi\colon \mathbb{Z}_2^2 \to U(1)$ 满足 $\chi^2 = 1$，故 $H^1(\mathbb{Z}_2^2, U(1)) \cong \mathbb{Z}_2 \oplus \mathbb{Z}_2$（**分裂扩张**）；
- 当 $G = \mathbb{Z}_4 = \langle x \mid x^4 = 1 \rangle$ 时，存在 4 阶特征标 $\chi(x) = i$，其限制到 $N = \langle x^2 \rangle$ 为非平凡特征标 $\chi(x^2) = -1$，而 $\chi^2(x) = -1$ 恰好落在 $\operatorname{Inf}(H^1(Q, U(1)))$ 中且非零，故 $H^1(\mathbb{Z}_4, U(1)) \cong \mathbb{Z}_4$（**非分裂扩张**）！

再看总次数 $p + q = 2$ 斜线上的三个格点：$E_2^{2,0} = 0$、$E_2^{1,1} = \mathbb{Z}_2$、$E_2^{0,2} = 0$。唯一可能作用在 $E_2^{1,1}$ 上的非零微分是 $d_2\colon E_2^{1,1} = \mathbb{Z}_2 \to E_2^{3,0} = \mathbb{Z}_2$（$r \ge 3$ 均越界），故 $H^2(G, U(1)) \cong E_\infty^{1,1} = \ker(d_2\colon E_2^{1,1} \to E_2^{3,0})$：
- 对 $G = \mathbb{Z}_2 \times \mathbb{Z}_2$，扩张分裂保证了 $E_2^{3,0} = H^3(Q, U(1)) \hookrightarrow H^3(G, U(1))$ 单射，故 $d_2 = 0$，从而 $H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$；
- 对 $G = \mathbb{Z}_4$，已知 $H^2(\mathbb{Z}_4, U(1)) = 0$，这迫使 $d_2\colon E_2^{1,1} \to E_2^{3,0}$ 必为**非零同构**，同时消灭了 $(1,1)$ 与 $(3,0)$ 两个格点。

</details>

---

## 参考

- Charles A. Weibel, *An Introduction to Homological Algebra*, Cambridge University Press (1994): Ch. 1（链复形与蛇引理）、Ch. 2–3（投射消解、$\operatorname{Ext}$ 与 $\operatorname{Tor}$、UCT 与 Künneth）、Ch. 5（谱序列与双复形）、Ch. 6（群上同调与 LHS 谱序列）。
- Kenneth S. Brown, *Cohomology of Groups*, GTM 87, Springer (1982): Ch. I（Bar 消解与循环群计算）、Ch. III（群上同调、杯积与有限群的 $\lvert G\rvert$-挠定理）、Ch. IV（$H^2$ 与群扩张）、Ch. VII（LHS 谱序列）。
- Joseph J. Rotman, *An Introduction to Homological Algebra* (2nd ed.), Springer (2009): Ch. 6–7（$\operatorname{Ext}/\operatorname{Tor}$ 与群上同调）、Ch. 10（谱序列详尽入门与双复形例题）。
- John McCleary, *A User's Guide to Spectral Sequences* (2nd ed.), Cambridge University Press (2001): Ch. 1–2（滤过、子商与收敛性）、Ch. 8–9（群上同调与广义上同调谱序列）。
