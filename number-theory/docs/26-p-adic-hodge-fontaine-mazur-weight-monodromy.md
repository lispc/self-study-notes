# $p$-进 Hodge 理论、Fontaine–Mazur 猜想与权重-单值性猜想

> **路线图位置**：数论与自守形式 · 第六篇（算术几何、特殊值与现代大猜想）· 第 26 章
> **前置知识**：[第 5 章 伽罗瓦表示与 Artin $L$-函数](./05-galois-representations-artin-l-functions.md)、[第 5s 章 Galois 上同调、Selmer 群与 Euler 系统入门](./05s-galois-cohomology-selmer-euler-systems.md)、[第 6 章 $p$-进数、阿代尔环与 Tate 论文直觉](./06-p-adic-numbers-adeles-tate-thesis.md)、[第 7s2 章 模 $p$ 伽罗瓦表示、Serre 模性猜想与 Taylor–Wiles 方法](./07s2-mod-p-galois-representations-serre-conjecture.md)、[第 8s 章 局部朗兰兹对应、Weil–Deligne 表示与 Arthur 参数](./08s-local-langlands-weil-deligne-arthur.md)、[第 9 章 朗兰兹互反律、大黎曼猜想与函子性](./09-langlands-reciprocity-and-grh.md)、[第 11 章 Bloch–Kato 猜想与 Tamagawa 数猜想](./11-bloch-kato-tamagawa-number-conjecture.md)、[第 17 章 代数数论深化：Dedekind 整环、分歧理论、局部域与单位定理](./17-dedekind-domains-ramification-local-fields.md)、[第 22 章 椭圆曲线算术进阶](./22-elliptic-curves-arithmetic-advanced.md)、[代数几何第 6 章 Weil 上同调与 étale 上同调](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)、[代数几何第 10 章 Kähler 几何、Hodge 分解与 Hodge 菱形](../../algebraic-geometry/docs/10-kahler-geometry-hodge-theory.md)
> **学习目标**：理解为何在同特征位 $\ell = p$ 时 Grothendieck $\ell$-进单值性定理彻底失效，必须建立 $p$-进 Hodge 理论；掌握 Tate 关于 $H^i(G_K, \mathbb{C}_p(k))$ 的奠基性计算与椭圆曲线的 Hodge–Tate 分解；完整建立 Fontaine 四大周期环 $B_{\mathrm{HT}}, B_{\mathrm{dR}}, B_{\mathrm{cris}}, B_{\mathrm{st}}$ 的构造与层级关系、Berger $p$-进单值性定理、比较同构及与 Bloch–Kato $H^1_f$ 的精确接口；准确陈述 Fontaine–Mazur 猜想、阿贝尔簇的权重 $\{0, 1\}$ 刻画及 Kisin/Emerton 突破；完整证明 Jacobson–Morozov 单值性过滤的存在唯一性，掌握 Deligne 权重-单值性猜想对坏约化局部 $L$-因子的全局推论，以及 Scholze 借助 Perfectoid 空间与倾斜等价攻克混合特征完全交的壮举。

---

## 1. 一句话总结

**在异特征位 $\ell \neq p$，局部伽罗瓦表示由 Grothendieck 单值性定理化归为离散的 Weil–Deligne 表示，并由 Deligne 权重-单值性猜想（Scholze 用 Perfectoid 倾斜等价在混合特征完全交上取得重大突破）锁死坏约化处的 Frobenius 权；而在同特征位 $\ell = p$，野惰性与 $p$-进拓扑发生剧烈共振，必须借 Fontaine 四大周期环（$B_{\mathrm{HT}}, B_{\mathrm{dR}}, B_{\mathrm{cris}}, B_{\mathrm{st}}$）将 $p$-进伽罗瓦表示翻译为带过滤与 $(\varphi, N)$-算子的半线性代数——Fontaine–Mazur 猜想进而预言，“几乎处处不分歧 + 在 $v \mid p$ 处 de Rham”这两条纯粹局部的条件，就足以刻画全部来自代数几何的全局 $p$-进伽罗瓦表示。**

在[第 11 章](./11-bloch-kato-tamagawa-number-conjecture.md)中，我们以黑箱方式引入了 $B_{\mathrm{cris}} \subset B_{\mathrm{dR}}$ 以定义 Bloch–Kato 局部条件 $H^1_f(\mathbb{Q}_p, V)$。本章将彻底打开这个黑箱，把 **$p$-进 Hodge 理论**（$\ell = p$）、**Fontaine–Mazur 猜想**（连接局部条件与全局几何/朗兰兹）以及 **Deligne 权重-单值性猜想**（$\ell \neq p$ 坏约化的终极纯性）拼成一幅严丝合缝的现代算术几何全景图。

---

## 2. 为什么 $\ell = p$ 时需要全新的 $p$-进 Hodge 理论？

### 2.1 异特征位（$\ell \neq p$）的温顺世界 vs 同特征位（$\ell = p$）的剧烈共振

设 $K/\mathbb{Q}_p$ 为有限扩张，剩余域为 $k_K \cong \mathbb{F}_q$（$q = p^f$），绝对伽罗瓦群为 $G_K := \operatorname{Gal}(\bar K / K)$。由[第 17 章](./17-dedekind-domains-ramification-local-fields.md)的分歧理论，$G_K$ 有标准短正合链

$$1 \longrightarrow P_K \longrightarrow I_K \longrightarrow I_K^{\mathrm{tame}} \longrightarrow 1, \qquad 1 \longrightarrow I_K \longrightarrow G_K \longrightarrow G_{k_K} \cong \widehat{\mathbb{Z}} \longrightarrow 1,$$

其中 $I_K$ 为惰性群，**野惰性群 $P_K$ 是一个 pro-$p$ 群**，而驯惰性商为 $I_K^{\mathrm{tame}} \cong \prod_{r \neq p} \mathbb{Z}_r(1)$。

现在考察一个 $n$ 维连续伽罗瓦表示 $\rho \colon G_K \to \mathrm{GL}_n(\mathbb{Q}_\ell)$（因为 $G_K$ 紧致，总可保格使像落入 $\mathrm{GL}_n(\mathbb{Z}_\ell)$）。根据素数 $\ell$ 与剩余特征 $p$ 是否相等，世界一分为二：

**1. 异特征位（$\ell \neq p$）**：同余子群 $1 + \ell M_n(\mathbb{Z}_\ell) \subset \mathrm{GL}_n(\mathbb{Z}_\ell)$ 是有限指数的 **pro-$\ell$ 群**。任何从 pro-$p$ 群 $P_K$ 映入 pro-$\ell$ 群的连续同态必平凡！因此 $\rho(P_K)$ 必然是**有限群**。进一步，**Grothendieck $\ell$-进单值性定理**（见[第 8s 章](./08s-local-langlands-weil-deligne-arthur.md)）指出：只要把 $K$ 换成某个有限扩张 $L/K$，整个惰性群 $I_L$ 就通过幂幺矩阵作用：

$$\rho(\sigma) = \exp\bigl(t_\ell(\sigma)\, N\bigr) \qquad (\forall\, \sigma \in I_L),$$

其中 $t_\ell \colon I_L \to \mathbb{Z}_\ell(1)$ 是 $\ell$-进驯特征，$N$ 是幂零矩阵。于是 $\ell \neq p$ 的全部连续表示信息都无损地退化成了离散线性代数对象——**Weil–Deligne 表示** $(r, N)$。

**2. 同特征位（$\ell = p$）**：一切保护机制瞬间崩塌！

- **野惰性群不再有限**：$\mathrm{GL}_n(\mathbb{Z}_p)$ 的有限指数开子群 $1 + p M_n(\mathbb{Z}_p)$ 恰好也是 **pro-$p$ 群**，它可以承接来自野惰性群 $P_K$ 的**无限像**！最简单的例子就是 $p$-进分圆特征 $\chi_{\mathrm{cyc}} \colon G_{\mathbb{Q}_p} \to \mathbb{Z}_p^\times$：它在 $P_{\mathbb{Q}_p}$ 上的像就是 $1 + p\mathbb{Z}_p \cong \mathbb{Z}_p$（无限不可约 pro-$p$ 群）。因此即使椭圆曲线 $E/\mathbb{Q}_p$ 有极好的**好约化**，其 $p$-进表示 $H^1_{\text{ét}}(E_{\overline{\mathbb{Q}}_p}, \mathbb{Q}_p)$ 仍然在 $p$ 处严重野分歧，Grothendieck 单值性定理完全失效！
- **系数拓扑与基域拓扑共振**：系数域 $\mathbb{Q}_p$ 与基域 $K/\mathbb{Q}_p$ 共享同一个 $p$-进赋值与拓扑。这意味着 $G_K$ 的连续表示能够“听见”基域 $K$ 的微分几何与分析结构（如 $p$-进周期、Hodge 过滤与切空间），而这些在 $\ell \neq p$ 时由于拓扑互不相通而完全不可见。

### 2.2 Tate 的奠基性计算（1967）：$\mathbb{C}_p(k)$ 的上同调与椭圆曲线分解

既然 $\mathbb{Q}_p$-表示的秘密藏在与 $K$ 共享的 $p$-进拓扑里，John Tate（1967，《$p$-divisible groups》）采取了复几何里最自然的第一步：把系数扩张到足够大的完备代数闭域 **$\mathbb{C}_p := \widehat{\overline{\mathbb{Q}}_p}$**（$\overline{\mathbb{Q}}_p$ 的 $p$-进完备化，既代数闭又 $p$-进完备，带有连续等距 $G_K$-作用）。

对任意整数 $k \in \mathbb{Z}$，记 **Tate 扭转** $\mathbb{C}_p(k) := \mathbb{C}_p \otimes_{\mathbb{Q}_p} \mathbb{Q}_p(k)$，即 $G_K$ 的作用乘上分圆特征的 $k$ 次幂：$g \cdot x := \chi_{\mathrm{cyc}}(g)^k g(x)$。

**定理（Ax–Sen–Tate 与 Tate 1967）**：设 $K/\mathbb{Q}_p$ 为有限扩张，$k \in \mathbb{Z}$。则连续伽罗瓦上同调满足

$$\boxed{\;H^0\bigl(G_K, \mathbb{C}_p(k)\bigr) = \begin{cases} K, & k = 0, \\ 0, & k \neq 0, \end{cases} \qquad H^1\bigl(G_K, \mathbb{C}_p(k)\bigr) = \begin{cases} K, & k = 0, \\ 0, & k \neq 0, \end{cases}\;}$$

且对一切 $i \ge 2$ 有 $H^i(G_K, \mathbb{C}_p(k)) = 0$。

**核心证明思路（为什么 $H^0(G_K, \mathbb{C}_p(k)) = 0$ 对 $k \neq 0$ 成立）**：

**1.** 记分圆塔 $K_n := K(\zeta_{p^n})$，$K_\infty := \bigcup_{n \ge 1} K_n$，$H_K := \operatorname{Gal}(\bar K / K_\infty)$，$\Gamma_K := \operatorname{Gal}(K_\infty / K)$。由分圆特征，$\Gamma_K$ 嵌入 $\mathbb{Z}_p^\times$ 为开子群，故对充分大的 $n$，子群 $\Gamma_n := \operatorname{Gal}(K_\infty / K_n) \cong \mathbb{Z}_p$ 由单个元素 $\gamma_n$ 拓扑生成，且 $\chi_{\mathrm{cyc}}(\gamma_n) \equiv 1 \pmod{p^n}$、$\chi_{\mathrm{cyc}}(\gamma_n) \neq 1$。

**2.** **Ax–Sen–Tate 定理**给出 $\mathbb{C}_p^{H_K} = \widehat{K_\infty}$（即 $K_\infty$ 的 $p$-进完备化——证明本身要用到 $K_\infty$ 作为深度分歧域的迹估计，排除极限过程混入新的不变量）。由此

$$H^0\bigl(G_K, \mathbb{C}_p(k)\bigr) = \bigl(\widehat{K_\infty}(k)\bigr)^{\Gamma_K}.$$

**3.** 若只看未完备化的 $K_\infty$，结论几乎平凡：若 $x \in K_n$ 满足 $\chi_{\mathrm{cyc}}(\gamma_n)^k \gamma_n(x) = x$，因为 $\gamma_n$ 固定 $K_n$，立得 $(\chi_{\mathrm{cyc}}(\gamma_n)^k - 1) x = 0$，由 $k \neq 0$ 迫使 $x = 0$。

**4.** 要把结论推广到完备化 $\widehat{K_\infty}$，Tate 构造了**归一化迹映射** $R_n \colon \widehat{K_\infty} \to K_n$（在 $K_{n+m}$ 上为 $p^{-m}\operatorname{Tr}_{K_{n+m}/K_n}$），给出 $\Gamma_n$-等变直和分解 $\widehat{K_\infty} = K_n \oplus X_n$（其中 $X_n := \ker R_n$）。关键估计在于：由于 $K_{n+1}/K_n$ 的不同理想（见[第 17 章](./17-dedekind-domains-ramification-local-fields.md)）的 $p$-进赋值接近 $1$，算子 $\gamma_n - 1$ 在 $X_n$ 上可逆且其逆的算子范数被一个**与 $n$ 无关**的常数 $C$ 一致控制（本质上由 $v_p(\zeta_p - 1) = \frac{1}{p-1}$ 控制）：

$$\lVert (\gamma_n - 1)^{-1} y \rVert \le C\,\lVert y \rVert \qquad (\forall\, y \in X_n).$$

现在设 $x = x_0 + x_1 \in (\widehat{K_\infty}(k))^{\Gamma_K}$（$x_0 \in K_n, x_1 \in X_n$）。则 $x_0 = 0$（由第 3 步），而在 $X_n$ 上有 $(\gamma_n - 1) x_1 = (\chi_{\mathrm{cyc}}(\gamma_n)^{-k} - 1) x_1$，从而

$$\lVert x_1 \rVert \le C \cdot \lvert \chi_{\mathrm{cyc}}(\gamma_n)^{-k} - 1 \rvert_p \cdot \lVert x_1 \rVert.$$

因为 $\chi_{\mathrm{cyc}}(\gamma_n) \equiv 1 \pmod{p^n}$，当 $n \to \infty$ 时 $\lvert \chi_{\mathrm{cyc}}(\gamma_n)^{-k} - 1 \rvert_p \to 0$。取充分大的 $n$ 使 $C\,\lvert \chi_{\mathrm{cyc}}(\gamma_n)^{-k} - 1 \rvert_p \lt 1$，立刻迫使 $x_1 = 0$！证毕。

这一看似纯技术的消失定理，立刻催生了 $p$-进几何史上的第一个奇迹。对于 $K$ 上具有好约化的椭圆曲线 $E/K$（或一般的 $p$-可除群；后由 Raynaud 与 Faltings 推广到任意椭圆曲线与光滑真簇），Tate 利用形式群与 $H^1(G_K, \mathbb{C}_p(k))$ 证明了 **$p$-进 Hodge–Tate 分解**：

$$\boxed{\;H^1_{\text{ét}}(E_{\bar K}, \mathbb{Q}_p) \otimes_{\mathbb{Q}_p} \mathbb{C}_p \;\cong\; \bigl(H^1(E, \mathcal{O}_E) \otimes_K \mathbb{C}_p(0)\bigr) \oplus \bigl(H^0(E, \Omega^1_E) \otimes_K \mathbb{C}_p(-1)\bigr) \;\cong\; \mathbb{C}_p(0) \oplus \mathbb{C}_p(-1).\;}$$

（若改用对偶的 Tate 模 $V_p(E) := T_p(E)\otimes_{\mathbb{Z}_p}\mathbb{Q}_p \cong H^1_{\text{ét}}(E_{\bar K}, \mathbb{Q}_p)^\vee \cong H^1_{\text{ét}}(E_{\bar K}, \mathbb{Q}_p)(1)$，上式即变为 $V_p(E) \otimes_{\mathbb{Q}_p} \mathbb{C}_p \cong \mathbb{C}_p(1) \oplus \mathbb{C}_p(0)$。）

立刻将它与[代数几何第 10 章](../../algebraic-geometry/docs/10-kahler-geometry-hodge-theory.md)中复椭圆曲线的**经典复 Hodge 分解**并排对照：

$$H^1_B\bigl(E(\mathbb{C}), \mathbb{Q}\bigr) \otimes_{\mathbb{Q}} \mathbb{C} \;\cong\; H^{0,1}(E) \oplus H^{1,0}(E) \;\cong\; H^1(E, \mathcal{O}_E) \oplus H^0(E, \Omega^1_E).$$

| 维度 | 经典复 Hodge 分解（$\mathbb{C}$ 上） | $p$-进 Hodge–Tate 分解（$\mathbb{Q}_p$ 上） |
| :--- | :--- | :--- |
| 上同调来源 | Betti 上同调 $H^m_B(X(\mathbb{C}), \mathbb{Q})$ | $p$-进 étale 上同调 $H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_p)$ |
| 系数扩张域 | 复数域 $\mathbb{C}$ | 完备代数闭域 $\mathbb{C}_p$ |
| 凝聚层分解项 | $\bigoplus_{r+s=m} H^s(X, \Omega^r_X)$ | $\bigoplus_{r+s=m} H^s(X, \Omega^r_X) \otimes_K \mathbb{C}_p(-r)$ |
| 区分不同 $(r,s)$ 项的对称性 | 复共轭 $\overline{H^{r,s}} = H^{s,r}$ | 连续 $G_K$-作用与分圆扭转 $\mathbb{C}_p(-r)$ |
| 分解为何典范（无交叉映射） | $\Delta_{\mathrm{d}} = 2\Delta_{\bar\partial}$ 保持双次数 | Tate 定理：$H^0(G_K, \mathbb{C}_p(k)) = 0$（$k \neq 0$） |

看最后一行：由于 $\operatorname{Hom}_{G_K}(\mathbb{C}_p(-r), \mathbb{C}_p(-r')) = H^0(G_K, \mathbb{C}_p(r - r')) = 0$（当 $r \neq r'$ 时），不同的扭转分量之间**不存在任何非零 $G_K$-等变映射**！这正是为何 $G_K$-作用能像复几何里的拉普拉斯算子一样，把 étale 上同调干净、典范地劈开成代数微分形式的上同调！

---

## 3. Fontaine 周期环四重奏与 $p$-进表示层级

### 3.1 Fontaine 哲学：周期环与 $B$-容许表示

Tate 的分解只保留了 Hodge 数 $h^{r,s}$ 的“分次信息”，却丢掉了许多更深的算术数据（如 Hodge 过滤的相对位置、Frobenius 算子、约化类型等）。1970–1980 年代，Jean-Marc Fontaine 提出了一套极其宏大而统一的纲领：**要分类 $G_K$ 的连续 $\mathbb{Q}_p$-表示 $V$，就构造一个带有连续 $G_K$-作用与额外线性代数结构（分次、过滤、$\varphi$、$N$）的“周期环” $B$，然后通过取 $G_K$-不变量将 $V$ 变成线性代数对象！**

精确而言，称一个拓扑 $\mathbb{Q}_p$-整环 $B$（带连续 $G_K$-作用）为 **$G_K$-正则周期环**，如果：
**1.** 商域不变量与环不变量一致：$E := B^{G_K} = (\operatorname{Frac} B)^{G_K}$（因而 $E$ 是一个域）；
**2.** $B$ 中每一条 $G_K$-稳定的 $\mathbb{Q}_p$-直线都由 $B^\times$ 中的可逆元生成。

对任意有限维 $\mathbb{Q}_p$-表示 $V$，定义协变函子

$$D_B(V) := \bigl(V \otimes_{\mathbb{Q}_p} B\bigr)^{G_K}.$$

它是 $E$-向量空间，并且自动继承 $B$ 上与 $G_K$ 可交换的全部额外结构。Fontaine 证明了一个基本引理：对于任何 $G_K$-正则周期环 $B$，自然比较映射

$$\alpha_B(V) \colon D_B(V) \otimes_E B \longrightarrow V \otimes_{\mathbb{Q}_p} B$$

**总是单射**！由此立得维数不等式 $\dim_E D_B(V) \le \dim_{\mathbb{Q}_p} V$。

**定义（$B$-容许表示）**：称 $V$ 为 **$B$-容许的（$B$-admissible）**，如果等号成立：

$$\boxed{\;\dim_E D_B(V) = \dim_{\mathbb{Q}_p} V \iff \alpha_B(V) \colon D_B(V) \otimes_E B \xrightarrow{\;\sim\;} V \otimes_{\mathbb{Q}_p} B.\;}$$

直觉上，$B$-容许意味着“$B$ 里面装着足够多的 $p$-进周期，刚好能把 $V$ 上的 $G_K$-作用全部吸收、平凡化，并无损转存进 $D_B(V)$ 的线性代数结构里”！当 $B$ 越来越小（所含额外结构越强）时，$B$-容许的条件就越来越苛刻，从而刻画出一条精细的表示层级。

### 3.2 四大周期环的显式构造

下面我们逐一构造 Fontaine 的四大周期环：$B_{\mathrm{HT}}$、$B_{\mathrm{dR}}$、$B_{\mathrm{cris}}$ 与 $B_{\mathrm{st}}$。

#### (1) Hodge–Tate 周期环 $B_{\mathrm{HT}}$

定义分次代数

$$B_{\mathrm{HT}} := \bigoplus_{k \in \mathbb{Z}} \mathbb{C}_p(k) \;\cong\; \mathbb{C}_p[T, T^{-1}],$$

其中 $G_K$ 在 $\mathbb{C}_p$ 上自然作用，且 $g(T) = \chi_{\mathrm{cyc}}(g)\,T$（故 $T^k$ 生成 $\mathbb{C}_p(k)$）。由第 2.2 节的 Tate 定理，$(B_{\mathrm{HT}})^{G_K} = K$。对任意 $V$，

$$D_{\mathrm{HT}}(V) = \bigl(V \otimes_{\mathbb{Q}_p} B_{\mathrm{HT}}\bigr)^{G_K} = \bigoplus_{i \in \mathbb{Z}} \bigl(V \otimes_{\mathbb{Q}_p} \mathbb{C}_p(i)\bigr)^{G_K} =: \bigoplus_{i \in \mathbb{Z}} D_{\mathrm{HT}}^i(V)$$

是一个有限维**分次 $K$-向量空间**。$V$ 是 **$B_{\mathrm{HT}}$-容许（即 Hodge–Tate 表示）**当且仅当 $\sum_{i \in \mathbb{Z}} \dim_K D_{\mathrm{HT}}^i(V) = \dim_{\mathbb{Q}_p} V$，等价于存在 $G_K$-等变分解

$$V \otimes_{\mathbb{Q}_p} \mathbb{C}_p \;\cong\; \bigoplus_{i \in \mathbb{Z}} \mathbb{C}_p(-i)^{\,h_i}, \qquad h_i := \dim_K D_{\mathrm{HT}}^i(V).$$

> **本章固定符号约定（Hodge–Tate 权重，全章严格统一）**：称使得 $h_i = \dim_K D_{\mathrm{HT}}^i(V) \gt 0$ 的整数 $i$ 为 $V$ 的 **Hodge–Tate 权重**（重数为 $h_i$）。在这一**上同调 / Hodge 过滤跳变约定**下：
> - 分圆特征 $\mathbb{Q}_p(1)$ 的 Hodge–Tate 权重为 **$-1$**（因 $\mathbb{Q}_p(1) \otimes \mathbb{C}_p(-1) = \mathbb{C}_p(0)$ 有非零不变量）；一般地，$\mathbb{Q}_p(m)$ 的权重为 **$-m$**。
> - 光滑真簇 $X/K$ 的 étale 上同调 $H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_p)$ 的 Hodge–Tate 权重恰好落在 **$\{0, 1, \dots, m\}$** 中，权重 $r$ 的重数正是 Hodge 数 $h^{r, m-r} = \dim_K H^{m-r}(X, \Omega^r_X)$！
> - 特别地，椭圆曲线或阿贝尔簇 $A/K$ 的上同调 $H^1_{\text{ét}}(A_{\bar K}, \mathbb{Q}_p)$ 的 Hodge–Tate 权重为 **$\{0, 1\}$**（各自重数为 $\dim A$）；而其对偶 Tate 模 $V_p(A) = H^1_{\text{ét}}(A_{\bar K}, \mathbb{Q}_p)^\vee$ 的权重为 $\{0, -1\}$（与[第 11 章](./11-bloch-kato-tamagawa-number-conjecture.md)中 $D_{\mathrm{dR}}(\mathbb{Q}_p(1))/\mathrm{Fil}^0 = \mathbb{Q}_p$ 严格兼容！注：部分模形式/形变论文献采用相反符号，令 $\mathbb{Q}_p(1)$ 权重为 $+1$，阅读时只需对所有权重取负号即可换算）。

#### (2) de Rham 周期环 $B_{\mathrm{dR}}$ 与 $p$-进 $2\pi i$

$B_{\mathrm{HT}}$ 的致命弱点是它是“纯粹分次的”，无法区分不同构的非分裂扩张（也看不到过滤的连续变化）。为了还原带 **Hodge 过滤**的 de Rham 上同调，Fontaine 分四步构造了最核心的周期域 $B_{\mathrm{dR}}$：

**第一步：倾斜环（tilt）$\mathcal{O}_{\mathbb{C}_p}^\flat$**。考虑特征 $p$ 的完备赋值环

$$\mathcal{O}_{\mathbb{C}_p}^\flat := \varprojlim_{x \mapsto x^p} \mathcal{O}_{\mathbb{C}_p}/p.$$

作为乘法幺半群，它典范同构于 $\varprojlim_{x \mapsto x^p} \mathcal{O}_{\mathbb{C}_p}$：每个元素写成一个相容的 $p$ 次根序列 $x = (x^{(0)}, x^{(1)}, x^{(2)}, \dots)$，满足 $(x^{(n+1)})^p = x^{(n)}$；其加法定义为 $(x + y)^{(n)} = \lim_{m \to \infty}(x^{(n+m)} + y^{(n+m)})^{p^m}$。由于 $x \mapsto x^p$ 是双射，$\mathcal{O}_{\mathbb{C}_p}^\flat$ 是**特征 $p$ 的完全环（perfect ring）**！（这一步正是第 5 节 Scholze Perfectoid 空间“倾斜函子”的原点！）

**第二步：Witt 向量环 $A_{\mathrm{inf}}$ 与 Fontaine 满同态 $\theta$**。取 $p$-典型 Witt 向量环 $A_{\mathrm{inf}} := W(\mathcal{O}_{\mathbb{C}_p}^\flat)$。它是一个特征 $0$、$p$-进完备的环，每个元素唯一写成 $\sum_{n=0}^\infty [a_n] p^n$（其中 $[a]$ 是 $a \in \mathcal{O}_{\mathbb{C}_p}^\flat$ 的 Teichmüller 提升）。定义 $G_K$-等变满环同态

$$\theta \colon A_{\mathrm{inf}} \longrightarrow \mathcal{O}_{\mathbb{C}_p}, \qquad \sum_{n=0}^{\infty} [a_n]\, p^n \longmapsto \sum_{n=0}^{\infty} a_n^{(0)}\, p^n.$$

选取一组相容的 $p$ 幂次根 $p^\flat := (p, p^{1/p}, p^{1/p^2}, \dots) \in \mathcal{O}_{\mathbb{C}_p}^\flat$，则元素 $\xi := [p^\flat] - p$ 满足 $\theta(\xi) = p - p = 0$。事实上 **$\ker\theta = (\xi)$ 是主理想**！

**第三步：$\ker(\theta)$-进完备化 $B_{\mathrm{dR}}^+$**。把 $p$ 逆掉得到满射 $\theta \colon A_{\mathrm{inf}}[1/p] \twoheadrightarrow \mathbb{C}_p$，再对 $\ker\theta$ 做进完备化：

$$B_{\mathrm{dR}}^+ := \varprojlim_{n \ge 1} A_{\mathrm{inf}}[1/p] \big/ (\ker\theta)^n.$$

由于 $\ker\theta$ 是主理想且商环 $\mathbb{C}_p$ 是域，$B_{\mathrm{dR}}^+$ 是一个**完备离散赋值环（DVR）**，极大理想为 $\ker\theta = (\xi)$，剩余域为 $B_{\mathrm{dR}}^+/\ker\theta \cong \mathbb{C}_p$！

**第四步：$p$-进 $2\pi i$ 元素 $t$ 与周期域 $B_{\mathrm{dR}}$**。选取一组相容的本原 $p^n$ 次单位根 $\varepsilon := (1, \zeta_p, \zeta_{p^2}, \dots) \in \mathcal{O}_{\mathbb{C}_p}^\flat$。因为 $\theta([\varepsilon] - 1) = 1 - 1 = 0$，元素 $[\varepsilon] - 1$ 落入 $\ker\theta$，从而下面的对数级数在 $B_{\mathrm{dR}}^+$ 中收敛：

$$\boxed{\;t := \log([\varepsilon]) = \sum_{n=1}^{\infty} (-1)^{n-1}\,\frac{([\varepsilon] - 1)^n}{n} \in \ker(\theta) \subset B_{\mathrm{dR}}^+.\;}$$

容易验证 $t \notin (\ker\theta)^2$，故 **$t$ 也是 $B_{\mathrm{dR}}^+$ 的一致化子**！对任意 $g \in G_K$，因为 $g(\varepsilon) = \varepsilon^{\chi_{\mathrm{cyc}}(g)}$，立刻算得

$$g(t) = \log\bigl([\varepsilon]^{\chi_{\mathrm{cyc}}(g)}\bigr) = \chi_{\mathrm{cyc}}(g)\, t!$$

这正是复几何里 $2\pi i$ 的完美 $p$-进化身（回想复共轭 $c$ 作用在 $2\pi i$ 上是 $c(2\pi i) = -2\pi i = \chi_{\mathrm{cyc}}(c)\cdot 2\pi i$）！最后将 $t$ 逆掉，定义 **de Rham 周期域**及其离散赋值（递减、耗尽、分离）过滤：

$$B_{\mathrm{dR}} := B_{\mathrm{dR}}^+[1/t] = \operatorname{Frac}(B_{\mathrm{dR}}^+), \qquad \mathrm{Fil}^i B_{\mathrm{dR}} := t^i B_{\mathrm{dR}}^+ \quad (i \in \mathbb{Z}).$$

它的相伴分次环奇迹般地精确还原了 $B_{\mathrm{HT}}$：

$$\operatorname{Gr}^\bullet B_{\mathrm{dR}} = \bigoplus_{i \in \mathbb{Z}} \frac{t^i B_{\mathrm{dR}}^+}{t^{i+1} B_{\mathrm{dR}}^+} \;\cong\; \bigoplus_{i \in \mathbb{Z}} \mathbb{C}_p \cdot t^i \;\cong\; \bigoplus_{i \in \mathbb{Z}} \mathbb{C}_p(i) = B_{\mathrm{HT}}!$$

由 Tate 定理立刻推出 $(B_{\mathrm{dR}})^{G_K} = K$。对任意 $G_K$-表示 $V$，$D_{\mathrm{dR}}(V) = (V \otimes_{\mathbb{Q}_p} B_{\mathrm{dR}})^{G_K}$ 是一个**带递减过滤的 $K$-向量空间**，过滤由 $\mathrm{Fil}^i D_{\mathrm{dR}}(V) := (V \otimes_{\mathbb{Q}_p} \mathrm{Fil}^i B_{\mathrm{dR}})^{G_K}$ 给出。如果 $V$ 是 **de Rham 表示**，则它自动是 Hodge–Tate 表示，且 $\operatorname{Gr}^i D_{\mathrm{dR}}(V) \cong D_{\mathrm{HT}}^i(V)$——也就是说，$V$ 的 Hodge–Tate 权重恰好就是 $D_{\mathrm{dR}}(V)$ 上 **Hodge 过滤的跳变指标 $i$**！

#### (3) 晶体周期环 $B_{\mathrm{cris}}$ 与半稳定周期环 $B_{\mathrm{st}}$

尽管 $B_{\mathrm{dR}}$ 已经完美恢复了 Hodge 过滤，它却在 $\ker(\theta)$-进完备化时丢失了一个核心算子：**Frobenius 算子 $\varphi$**！在 $A_{\mathrm{inf}} = W(\mathcal{O}_{\mathbb{C}_p}^\flat)$ 上，由完全环 $\mathcal{O}_{\mathbb{C}_p}^\flat$ 的 $p$ 次幂同构自然诱导 Witt 向量 Frobenius $\varphi \colon A_{\mathrm{inf}} \xrightarrow{\sim} A_{\mathrm{inf}}$（满足 $\varphi([a]) = [a^p]$）。但 $\varphi(\xi) = [p^\flat]^p - p \notin \ker\theta$，所以 $\varphi$ 无法延拓到整个 $B_{\mathrm{dR}}^+$ 上！

**晶体周期环 $B_{\mathrm{cris}}$**：为了保住 $\varphi$，Fontaine 不对 $\ker\theta$ 做全完备化，而是只添加 $\ker\theta = (\xi)$ 的**分次幂（divided powers）** $\frac{\xi^n}{n!}$ 并做 **$p$-进完备化**：

$$A_{\mathrm{cris}} := \widehat{A_{\mathrm{inf}}\!\left[\frac{\xi^n}{n!} \;\Big|\; n \ge 1\right]}^{\,p\text{-adic}} \subset B_{\mathrm{dR}}^+.$$

关键在于：因为 $\varphi(\xi) = (\xi + p)^p - p \equiv \xi^p \pmod{p}$，而 $\frac{\xi^p}{p} = (p-1)!\,\frac{\xi^p}{p!} \in A_{\mathrm{cris}}$，所以 **$\varphi$ 保持 $A_{\mathrm{cris}}$ 不变**！而且 $t = \log([\varepsilon])$ 恰好落入 $A_{\mathrm{cris}}$ 中，并满足

$$\varphi(t) = \log\bigl([\varepsilon]^p\bigr) = p\,t.$$

于是定义

$$B_{\mathrm{cris}}^+ := A_{\mathrm{cris}}[1/p], \qquad B_{\mathrm{cris}} := B_{\mathrm{cris}}^+[1/t] \subset B_{\mathrm{dR}}.$$

记 $K_0 := W(k_K)[1/p]$ 为 $K/\mathbb{Q}_p$ 的最大未分歧子扩张（其上配有绝对 Frobenius 提升 $\sigma$）。可以证明 $(B_{\mathrm{cris}})^{G_K} = K_0$。若 $V$ 是 **$B_{\mathrm{cris}}$-容许的（称为晶体表示，crystalline）**，则 $D_{\mathrm{cris}}(V) := (V \otimes_{\mathbb{Q}_p} B_{\mathrm{cris}})^{G_K}$ 是一个**带过滤的 $\varphi$-模**：它是 $K_0$-向量空间，配备 $\sigma$-半线性双射 $\varphi$，且标量扩张 $D_{\mathrm{cris}}(V) \otimes_{K_0} K \xrightarrow{\sim} D_{\mathrm{dR}}(V)$ 赋予它一条 $K$-过滤。它专门捕捉**好约化**！

**半稳定周期环 $B_{\mathrm{st}}$**：要捕捉允许对数奇点的**半稳定约化**（如乘性坏约化的 Tate 椭圆曲线），还差一个**单值性算子 $N$**。固定 $K$ 的一致化子 $\varpi$ 及一组相容的 $p$ 幂次根 $\varpi^\flat := (\varpi, \varpi^{1/p}, \varpi^{1/p^2}, \dots) \in \mathcal{O}_{\mathbb{C}_p}^\flat$。在 $B_{\mathrm{dR}}^+$ 中，$\theta([\varpi^\flat]/\varpi) = 1$，故级数 $\log([\varpi^\flat]/\varpi)$ 在 $B_{\mathrm{dR}}^+$ 中收敛。选定分支 $\log\varpi = 0$，记 $u := \log([\varpi^\flat]/\varpi) \in B_{\mathrm{dR}}^+$（常简写为 $\log[\varpi^\flat]$，它在 $B_{\mathrm{cris}}$ 上代数超越），定义**半稳定周期环**：

$$B_{\mathrm{st}} := B_{\mathrm{cris}}[u] \subset B_{\mathrm{dR}}.$$

逐项核验 $u$ 上的三大结构：

**1. $G_K$-作用**：对 $g \in G_K$，$g(\varpi^\flat) = \varepsilon^{c(g)} \varpi^\flat$（其中 $c \colon G_K \to \mathbb{Z}_p$ 是 $\varpi$ 的 Kummer $1$-上循环），因此 $g(u) = u + c(g)\,t$，表明 $B_{\mathrm{st}}$ 是 $G_K$-稳定的，且 $(B_{\mathrm{st}})^{G_K} = K_0$。

**2. Frobenius $\varphi$**：由 $\varphi([\varpi^\flat]) = [\varpi^\flat]^p$，自然延拓为 $\varphi(u) = p\,u$。

**3. 单值性算子 $N$**：定义为唯一的 $B_{\mathrm{cris}}$-导子 $N := -\frac{\mathrm{d}}{\mathrm{d}u}$。因为 $N(t) = 0$，故 $N$ 与 $G_K$-作用可交换；它的核恰好回收晶体环 $B_{\mathrm{st}}^{N=0} = B_{\mathrm{cris}}$；并且对一切 $k \ge 1$ 有 $N(\varphi(u^k)) = N(p^k u^k) = -k p^k u^{k-1} = p\,\varphi(-k u^{k-1}) = p\,\varphi(N(u^k))$，从而满足核心对易关系：

$$\boxed{\;N\varphi = p\,\varphi N.\;}$$

若 $V$ 是 **$B_{\mathrm{st}}$-容许的（称为半稳定表示，semistable）**，则 $D_{\mathrm{st}}(V) := (V \otimes_{\mathbb{Q}_p} B_{\mathrm{st}})^{G_K}$ 是一个**带过滤的 $(\varphi, N)$-模**。

**与 Weil–Deligne 表示的精确桥梁（对照[第 8s 章](./08s-local-langlands-weil-deligne-arthur.md)）**：给定半稳定表示 $V$ 的过滤 $(\varphi, N)$-模 $D = D_{\mathrm{st}}(V)$，忘掉过滤后就自动得到一个 $W_K$ 的 **Weil–Deligne 表示** $\mathrm{WD}(V) = (r, N)$！其中惰性群平凡作用，几何 Frobenius 提升 $\Phi$ 的作用设为 **$K_0$-线性算子 $\varphi^f$**（因为 $f = [K_0 : \mathbb{Q}_p]$ 且 $\sigma^f = \mathrm{id}_{K_0}$），而单值性算子就是 $N$！核验两者对易关系：由 $N\varphi = p\,\varphi N$ 反复作用 $f$ 次得 $\varphi^f N \varphi^{-f} = p^{-f} N = q^{-1} N$，与几何 Frobenius 满足的 Weil–Deligne 关系 $\Phi N \Phi^{-1} = q^{-1} N$ **分毫不差**！

### 3.3 层级、三大里程碑定理与 Bloch–Kato 接口

由周期环的包含链 $B_{\mathrm{cris}} \subset B_{\mathrm{st}} \subset B_{\mathrm{dR}}$ 以及 $\operatorname{Gr}^\bullet B_{\mathrm{dR}} \cong B_{\mathrm{HT}}$，立刻得到 $p$-进伽罗瓦表示的**严格四层包含链**：

$$\boxed{\;\text{晶体（crystalline）} \;\subsetneq\; \text{半稳定（semistable）} \;\subsetneq\; \text{de Rham} \;\subsetneq\; \text{Hodge–Tate}.\;}$$

| 周期环 $B$ | 不变量域 $B^{G_K}$ | $D_B(V)$ 上的线性代数结构 | 几何对应 | 严格包含的反例（落在本层但不落入前一层） |
| :--- | :--- | :--- | :--- | :--- |
| $B_{\mathrm{cris}}$ | $K_0$ | 过滤 $\varphi$-模 | 好约化（光滑真模型） | （起点：如好约化椭圆曲线的 $H^1$） |
| $B_{\mathrm{st}}$ | $K_0$ | 过滤 $(\varphi, N)$-模（$N\varphi = p\varphi N$） | 半稳定约化 | 分裂乘性约化的 Tate 曲线（$N \neq 0$） |
| $B_{\mathrm{dR}}$ | $K$ | 过滤 $K$-向量空间 | 任意光滑真簇（潜在半稳定） | 有限阶分歧特征（如 $\mathbb{Q}_p(\zeta_p)/\mathbb{Q}_p$ 的二次特征） |
| $B_{\mathrm{HT}}$ | $K$ | 分次 $K$-向量空间 | Hodge–Tate 分解 | 非分裂扩张 $0 \to \mathbb{Q}_p(-1) \to V \to \mathbb{Q}_p \to 0$（见自检题 2） |

支撑现代 $p$-进 Hodge 理论的四座丰碑定理如下：

**定理 1（Colmez–Fontaine，2000，“弱容许 $\implies$ 容许”）**：函子 $D_{\mathrm{st}}$ 在**半稳定 $G_K$-表示**范畴与**弱容许过滤 $(\varphi, N)$-模**范畴之间给出等价！（其中“弱容许”是一条纯线性代数的不等式条件：对每个 $(\varphi, N)$-稳定子空间 $D' \subseteq D$，由 $\varphi$-斜率定出的 Newton 端点不低于由 $\mathrm{Fil}^\bullet$ 定出的 Hodge 端点 $t_H(D') \le t_N(D')$，且整体取等 $t_H(D) = t_N(D)$。）

**定理 2（Berger $p$-进单值性定理，2002；结合 André、Kedlaya、Mebkhout 关于 $p$-进微分方程的成果）**：对 $G_K$ 的任意连续 $\mathbb{Q}_p$-表示 $V$，

$$\boxed{\;V \text{ 是 de Rham 表示} \;\iff\; V \text{ 是潜在半稳定（potentially semistable）表示}\;}$$

（即存在有限扩张 $L/K$ 使得 $V\vert_{G_L}$ 是半稳定表示！）。这就是 **Grothendieck $\ell$-进单值性定理在 $\ell = p$ 处的完美镜像**！得益于 Berger 定理，**每一个 de Rham 表示**都先限制到 $L/K$ 上取 $D_{\mathrm{st}}(V\vert_{G_L})$ 再配回 $\operatorname{Gal}(L/K)$-作用，从而典范地对应一个 Weil–Deligne 表示 $\mathrm{WD}(V)$——这正是局部朗兰兹对应在 $\ell = p$ 处能照常运转的底层引擎！

**定理 3（$p$-进比较同构定理；Fontaine–Messing 1987，Faltings 1988，Tsuji 1999，Scholze 2013）**：设 $X/K$ 是光滑真代数簇。则对每个 $m \ge 0$，$V := H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_p)$ 是 **de Rham 表示**，且存在典范 $G_K$-等变、保过滤的 **de Rham 比较同构**：

$$\boxed{\;H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_p) \otimes_{\mathbb{Q}_p} B_{\mathrm{dR}} \;\cong\; H^m_{\mathrm{dR}}(X/K) \otimes_K B_{\mathrm{dR}}.\;}$$

特别地，$D_{\mathrm{dR}}(H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_p)) \cong H^m_{\mathrm{dR}}(X/K)$ 作为带 Hodge 过滤的 $K$-向量空间；两边取 $\operatorname{Gr}^\bullet$ 立得一般光滑真簇的 Hodge–Tate 分解。更进一步：若 $X$ 在 $\mathcal{O}_K$ 上有**好约化**（resp. **半稳定约化**），则 $H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_p)$ 是**晶体**（resp. **半稳定**）表示，且 $D_{\mathrm{cris}}$（resp. $D_{\mathrm{st}}$）精确还原其晶体（resp. 对数晶体）上同调！

**定理 4（与[第 11 章](./11-bloch-kato-tamagawa-number-conjecture.md) Bloch–Kato 局部条件 $H^1_f$ 的精确接口）**：在周期环之间存在著名的 **Fontaine 基本短正合列**：

$$0 \longrightarrow \mathbb{Q}_p \longrightarrow B_{\mathrm{cris}}^{\varphi = 1} \longrightarrow B_{\mathrm{dR}} / B_{\mathrm{dR}}^+ \longrightarrow 0.$$

（直觉核验：左边的精确性在于 $B_{\mathrm{cris}}^{\varphi = 1} \cap B_{\mathrm{dR}}^+ = \mathbb{Q}_p$——唯一同时被 $\varphi$ 固定又在 $B_{\mathrm{dR}}^+$ 里没有 $t$-极点的周期只能是平凡标量 $\mathbb{Q}_p$！）将其与任意 de Rham 表示 $V$ 张量，再取 $G_K$-长正合上同调序列，连接同态直接生出[第 11 章](./11-bloch-kato-tamagawa-number-conjecture.md)中神秘的 **Bloch–Kato 指数映射**：

$$\exp_{\mathrm{BK}} \colon \frac{D_{\mathrm{dR}}(V)}{\mathrm{Fil}^0 D_{\mathrm{dR}}(V)} \longrightarrow H^1_e(K, V) \subseteq H^1_f(K, V) \subseteq H^1_g(K, V) \subseteq H^1(G_K, V),$$

其中三个 Bloch–Kato 子空间恰好对应着三个周期环：

- $H^1_e(K, V) := \ker\bigl(H^1(G_K, V) \to H^1(G_K, V \otimes_{\mathbb{Q}_p} B_{\mathrm{cris}}^{\varphi=1})\bigr)$（指数像）；
- $H^1_f(K, V) := \ker\bigl(H^1(G_K, V) \to H^1(G_K, V \otimes_{\mathbb{Q}_p} B_{\mathrm{cris}})\bigr)$（晶体扩张类，即第 11 章 Tamagawa 数猜想的主角！）；
- $H^1_g(K, V) := \ker\bigl(H^1(G_K, V) \to H^1(G_K, V \otimes_{\mathbb{Q}_p} B_{\mathrm{dR}})\bigr)$（de Rham 扩张类）。

---

## 4. Fontaine–Mazur 猜想与阿贝尔簇的权重 $\{0, 1\}$ 刻画

### 4.1 哪些全局 $p$-进伽罗瓦表示来自代数几何？

现在把视野从局部域 $K/\mathbb{Q}_p$ 抬升到**全局数域 $F$**。设 $\rho \colon G_F \to \mathrm{GL}_n(\overline{\mathbb{Q}}_p)$ 是一个不可约连续伽罗瓦表示（因为 $G_F$ 紧致，它实际定义在某个有限扩张 $E/\mathbb{Q}_p$ 上）。

**定义（几何来源表示，geometric）**：称 $\rho$ **来自几何**，如果存在 $F$ 上的光滑射影代数簇 $X/F$、整数 $m \ge 0$ 与 Tate 扭转 $r \in \mathbb{Z}$，使得 $\rho$ 同构于 $H^m_{\text{ét}}(X_{\bar F}, \overline{\mathbb{Q}}_p)(r)$ 的一个**子商（subquotient）**。

如果 $\rho$ 来自几何，我们立刻知道它必须满足两条纯粹**局部**的必要条件：
- **条件 (i)（几乎处处不分歧）**：由光滑真基变换定理（见[代数几何第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)），除掉 $p$ 以及 $X$ 具有坏约化的有限个素位之外，$\rho$ 在所有有限素位 $v$ 处均**不分歧**。
- **条件 (ii)（在 $p$ 上方 de Rham）**：由第 3.3 节的 $p$-进 de Rham 比较同构定理，对每个整除 $p$ 的素位 $v \mid p$，局部限制 $\rho\vert_{G_{F_v}}$ 必然是 **de Rham 表示**（等价于潜在半稳定）！

1995 年，Jean-Marc Fontaine 与 Barry Mazur 提出了当代数论最具雄心的猜想之一——**这两条局部必要条件竟然也是充分条件！**

**猜想（Fontaine–Mazur 猜想，1995）**：设 $F$ 是数域，$\rho \colon G_F \to \mathrm{GL}_n(\overline{\mathbb{Q}}_p)$ 是不可约连续表示。则

$$\boxed{\;\rho \text{ 来自几何} \;\iff\; \text{(i) }\rho \text{ 在有限个素位之外不分歧，且 (ii) 对每个 } v \mid p,\;\rho\vert_{G_{F_v}} \text{ 是 de Rham 表示。}\;}$$

这一猜想的震撼之处在于：$\rho$ 本身只是一个极其抽象的拓扑群同态，既没有给出多项式方程，也没有给出任何代数簇；仅仅检查它在每个有限素位 $v \nmid p$ 几乎处处不分歧、并在 $v \mid p$ 满足 $p$-进 Hodge 理论的 de Rham 条件，就必然有一座光滑射影代数簇 $X/F$ 在背后孕育了它！

> **为什么条件 (ii) 缺一不可？** 如果去掉“在 $v \mid p$ 处 de Rham”，甚至在 $n = 1, F = \mathbb{Q}$ 时就会出现无穷多非几何反例！因为 $\operatorname{Gal}(\mathbb{Q}(\zeta_{p^\infty})/\mathbb{Q}) \cong \mathbb{Z}_p^\times$，任何连续特征 $\chi_s \colon \mathbb{Z}_p^\times \to \mathbb{C}_p^\times$（例如 $x \mapsto \langle x \rangle^s$，其中 $s \in \mathbb{Z}_p \setminus \mathbb{Z}$ 是非整数 $p$-进数！）都在 $p$ 之外处处不分歧，却不是 Hodge–Tate（更非 de Rham），从而永远不可能来自任何代数簇！同理，Hida 族或 Coleman 特征簇上的非经典 $p$-进模形式给出了大量只在 $p$ 处分歧却不 de Rham 的二维表示。

### 4.2 阿贝尔簇的权重 $\{0, 1\}$ 刻画

在几何来源表示的浩瀚宇宙中，最亲切的一类莫过于来自**阿贝尔簇（特别是椭圆曲线）的 $H^1$**。根据第 3.2 节的 Hodge–Tate 权重约定，任意 $g$ 维阿贝尔簇 $A/F$ 的上同调 $H^1_{\text{ét}}(A_{\bar F}, \overline{\mathbb{Q}}_p)$ 的 Hodge–Tate 权重必然全部落在 **$\{0, 1\}$** 中（$0$ 与 $1$ 各自重数为 $g$）。反过来，在复几何中，Riemann 定理告诉我们：任何纯权 $1$、Hodge 型仅为 $\{(1,0), (0,1)\}$ 的极化有理 Hodge 结构都**必然**来自某个复阿贝尔簇！

将其翻译进 $p$-进世界，就得到 **Fontaine–Mazur 猜想的阿贝尔簇特化版**：

**预言（阿贝尔簇刻画）**：设 $\rho \colon G_F \to \mathrm{GL}_n(\overline{\mathbb{Q}}_p)$ 不可约、在有限个素位之外不分歧、在所有 $v \mid p$ 处 de Rham，且在所有 $v \mid p$ 处其 **Hodge–Tate 权重全部落在 $\{0, 1\}$ 中**（在适当对称性/极化条件下，例如 $F = \mathbb{Q}, n = 2$ 时加上奇性 $\det\rho(c) = -1$ 且权重恰好为 $\{0, 1\}$ 互异）。则 $\rho$ 应当作为子商出现在某个定义在 $F$ 上的**阿贝尔簇 $A/F$** 的 $H^1_{\text{ét}}(A_{\bar F}, \overline{\mathbb{Q}}_p)$ 中！

值得留意 **$n = 2$ 与一般维数 $n$ 的关键差异**：

- **当 $F = \mathbb{Q}, n = 2$ 且 $\rho$ 奇、Hodge–Tate 权重为 $\{0, 1\}$（互异）时**：由下文的 Kisin–Emerton 定理，$\rho$ 必然来自某个**权 $2$ 尖点新形式** $f \in S_2(\Gamma_1(N))$！而由 **Eichler–Shimura 构造**，每个权 $2$ 新形式 $f$ 都天然切出模雅可比簇 $J_1(N)$ 的一个商阿贝尔簇 $A_f/\mathbb{Q}$（维数等于 Hecke 系数域次数 $[K_f : \mathbb{Q}]$；当 $a_n(f) \in \mathbb{Q}$ 时 $A_f$ 就是一条椭圆曲线！），其 $H^1_{\text{ét}}(A_{f,\bar{\mathbb{Q}}}, \overline{\mathbb{Q}}_p)$ 精确实现 $\rho$！
- **当维数 $n \gt 2$ 或权重重合时**：
  - 若 $n = 2$ 且两个权重**相等**（如均为 $\{0, 0\}$），按 Fontaine–Mazur 猜想它应当是有限像 **Artin 表示**（对应权 $1$ 模形式，此时 $H^1$ 退化为 $0$ 维簇的 $H^0$，而非阿贝尔簇的 $H^1$！）。
  - 对高维 $n \ge 4$，光有权重 $\{0, 1\}$ 时，一般还需配合对偶性/辛性（如 $\rho^\vee \cong \rho(1)$）或通过全局朗兰兹 + 志村簇实现为高维阿贝尔簇的 $H^1$；值得注意的是，如果去掉“极化/对称性”，高维情形下目前仍远未完全解决。

### 4.3 已知突破：从 $n=1$ 到 Kisin–Emerton 与朗兰兹桥梁

**1. 一维情形（$n = 1$）**：在 $F = \mathbb{Q}$ 上几乎是[第 18 章](./18-class-field-theory-chebotarev.md)全局类域论的直接推论（见自检题 4）：满足条件的特征必形如 $\psi \cdot \chi_{\mathrm{cyc}}^{-k}$（$\psi$ 有限阶 Dirichlet 特征，$k \in \mathbb{Z}$），对应分圆动机 $\mathbf{1}(\psi)(-k)$。对一般数域 $F$，当 $\rho$ 是局部代数特征时，由 Weil 的 $A_0$ 型代数 Hecke 特征与 CM 阿贝尔簇理论亦已完全证明（注：对一般 $F$，“Hodge–Tate $\implies$ 局部代数”还涉及 $p$-进超越数论，但对 de Rham 特征已由 Serre 与 Waldschmidt/Henniart 证毕）。

**2. 二维奇表示（$F = \mathbb{Q}, n = 2$）的里程碑突破——Kisin (2009)、Emerton (2011) 与 Pan (2022)**：

**定理（Kisin 2009，Emerton 2011，Pan 2022）**：设 $p$ 为奇素数，$\rho \colon G_{\mathbb{Q}} \to \mathrm{GL}_2(\overline{\mathbb{Q}}_p)$ 连续、不可约、**奇**（$\det\rho(c) = -1$）、在有限个素数之外不分歧、在 $p$ 处 de Rham 且两个 Hodge–Tate 权重 $\{a, b\}$ 互异（$a \lt b$）。（在温和的剩余不可约条件下；剩余情形后由 Lue Pan 2022 借助局部解析表示理论基本收官。）则 $\rho$ 在扭转后必来自某个**经典权 $k = b - a + 1 \ge 2$ 的尖点 Hecke 新形式** $f \in S_k(\Gamma_1(N))$！由于 Deligne 早已将 $S_k(\Gamma_1(N))$ 的伽罗瓦表示实现于 Kuga–Sato 簇的上同调中，这直接证明了该情形下的 **Fontaine–Mazur 猜想**！

其证明引擎与[第 7s2 章](./07s2-mod-p-galois-representations-serre-conjecture.md)的 **Taylor–Wiles 补丁法**紧密咬合：

**第一步（模 $p$ 入口）**：将 $\rho$ 约化模 $p$ 得到 $\bar\rho \colon G_{\mathbb{Q}} \to \mathrm{GL}_2(\overline{\mathbb{F}}_p)$。因为 $\rho$ 是奇的，只要 $\bar\rho$ 不可约，**Khare–Wintenberger 定理（Serre 模性猜想）**立刻保证 $\bar\rho$ 来自某个模形式！

**第二步（$p$-进 Hodge 理论控制局部形变环）**：Kisin 利用 $p$-进 Hodge 理论中的**潜在半稳定形变环** $R^{\mathrm{pst}, \mathbf{v}}_{\bar\rho}$——它精确参数化 $\bar\rho$ 在 $p$ 处具有固定 Hodge–Tate 权重与固定惯性 Weil–Deligne 型的所有潜在半稳定提升——并通过 Breuil–Kisin 模精确算出该形变环的 Krull 维数！

**第三步（Taylor–Wiles–Kisin 补丁法）**：用补丁法证明 $R^{\mathrm{pst}, \mathbf{v}}_{\bar\rho}[1/p] \cong \mathbb{T}[1/p]$（即 $R = \mathbb{T}$ 定理），从而把 $\bar\rho$ 的模性一口气提升回特征 $0$ 的 $\rho$！

（顺带一提：当权重相等 $a = b$ 时，局部形变环维数太小无法跑通经典 $R = \mathbb{T}$；Lue Pan 2022 借助 Emerton 完备上同调与 Sen 理论攻克了这一奇异情形，证明了绝大多数奇二维权 $1$ 情形也来自权 $1$ 模形式或 Artin 表示！）

**3. 与[第 9 章](./09-langlands-reciprocity-and-grh.md)朗兰兹互反律的终极闭环**：

朗兰兹互反律（*Post-Millennium Problem 1*）预言了“几何动机表示”与“代数尖点自守表示”之间的双射，而 Fontaine–Mazur 猜想恰恰补上了伽罗瓦一侧的**纯内蕴刻画**：

$$\text{几乎处处不分歧 + } v \mid p \text{ 处 de Rham} \;\xleftrightarrow{\;\text{Fontaine–Mazur}\;}\; \text{代数几何（动机）} \;\xleftrightarrow{\;\text{Langlands 互反律}\;}\; \text{代数自守表示 }\pi.$$

事实上，在 Kisin、Emerton、Taylor、Barnet-Lamb–Gee–Geraghty–Taylor 等人的现代纲领中，**证明 Fontaine–Mazur 猜想的唯一现实路径，往往正是绕道直接证明 $\rho$ 是自守的（朗兰兹互反律）**，再借志村簇将自守表示送回代数几何！

---

## 5. Deligne 权重-单值性猜想与 Perfectoid 空间突破

现在我们把目光转回异特征位 **$\ell \neq p$**。在好约化素数处，Deligne 证明的 Weil 猜想（见[代数几何第 5 章](../../algebraic-geometry/docs/05-weil-conjectures.md)）指出 $H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_\ell)$ 是**纯权 $m$** 的：几何 Frobenius 的所有本征值模长皆为 $q^{m/2}$。但一旦 $X/K$ 在 $p$ 处出现**坏约化**，$N \neq 0$，Frobenius 本征值的模长就不再整齐等于 $q^{m/2}$——它们究竟该如何分布？

### 5.1 幂零算子的单值性过滤（Jacobson–Morozov 线性代数定理）

设 $X/K$ 是 $p$-进域 $K$（剩余域 $\mathbb{F}_q$）上的光滑射影代数簇，$\ell \neq p$，记 $V := H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_\ell)$。由 Grothendieck 单值性定理，经有限扩张后 $I_K$ 通过幂零算子 $N \colon V \to V$ 作用（精确说 $N \colon V(1) \to V$ 为 $G_K$-等变映射），且对任意几何 Frobenius 提升 $\Phi \in G_K$ 满足

$$\Phi N \Phi^{-1} = q^{-1} N.$$

为了刻画 $N$ 引起的权分裂，Deligne 首先建立了一条极其优雅的纯线性代数定理（源自 $\mathfrak{sl}_2$-表示论中的 Jacobson–Morozov 定理）：

**定理（单值性过滤的存在唯一性）**：设 $V$ 是特征 $0$ 域上的有限维向量空间，$N \colon V \to V$ 是幂零线性算子（满足 $N^{d+1} = 0$）。则存在**唯一**一条以 $0$ 为中心的递增耗尽分离过滤 $\{M_r V\}_{r \in \mathbb{Z}}$（满足 $M_{-d-1} V = 0$，$M_d V = V$），使得：

**1.** $N(M_r V) \subseteq M_{r-2} V$（对一切 $r \in \mathbb{Z}$）；

**2.** 对一切整数 $r \ge 0$，迭代映射

$$\boxed{\;N^r \colon \operatorname{Gr}^M_r V \xrightarrow{\;\sim\;} \operatorname{Gr}^M_{-r} V\;}$$

均为**同构**（其中 $\operatorname{Gr}^M_r V := M_r V / M_{r-1} V$）。

**完整证明（对 $d$ 做归纳，其中 $N^{d+1} = 0$）**：

**1. 奠基（$d = 0$，即 $N = 0$）**：对任意 $r \gt 0$，条件 2 要求零映射 $N^r = 0 \colon \operatorname{Gr}^M_r V \xrightarrow{\sim} \operatorname{Gr}^M_{-r} V$ 是同构，故迫使 $\operatorname{Gr}^M_r V = \operatorname{Gr}^M_{-r} V = 0$。于是唯一可能的过滤是 $M_{-1} V = 0$，$M_0 V = V$。

**2. 归纳步——唯一性（$d \ge 1$）**：设 $M_\bullet V$ 满足条件 1 和 2。若存在 $k \gt d$ 使 $\operatorname{Gr}^M_k V \neq 0$，取最大者，则由 $N^k = 0$ 违背条件 2，故 $M_d V = V$；同理 $M_{-d-1} V = 0$。由条件 1 反复作用 $d$ 次得 $\operatorname{im}(N^d) = N^d(M_d V) \subseteq M_{-d} V$，且 $N^d(M_{d-1} V) \subseteq M_{-d-1} V = 0$，故 $M_{d-1} V \subseteq \ker(N^d)$。另一方面，条件 2 给出同构

$$N^d \colon V / M_{d-1} V = \operatorname{Gr}^M_d V \xrightarrow{\;\sim\;} \operatorname{Gr}^M_{-d} V = M_{-d} V.$$

该映射满射迫使 **$M_{-d} V = \operatorname{im}(N^d)$**，单射迫使 **$M_{d-1} V = \ker(N^d)$**！于是首尾两步被 $N$ 唯一锁死。现在考察商空间 $V' := M_{d-1} V / M_{-d} V = \ker(N^d) / \operatorname{im}(N^d)$：因为 $N(\ker N^d) \subseteq \ker N^d$ 且 $N(\operatorname{im} N^d) \subseteq \operatorname{im} N^d$，$N$ 在 $V'$ 上诱导幂零算子 $N'$，且 $(N')^d = 0$！将 $M_\bullet V$ 限制诱导到 $V'$ 上（$M'_r V' := M_r V / M_{-d} V$，$-d + 1 \le r \le d - 1$），显然满足条件 1 与条件 2。由归纳假设，$M'_\bullet V'$ 唯一，从而整个 $M_\bullet V$ 唯一！

**3. 存在性**：由 $d \ge 1$ 有 $N^{2d} = 0$，故 $\operatorname{im}(N^d) \subseteq \ker(N^d)$ 自动成立！直接令 $M_{-d} V := \operatorname{im}(N^d)$、$M_{d-1} V := \ker(N^d)$，将 $V' = \ker(N^d)/\operatorname{im}(N^d)$ 上由归纳假设得到的过滤 $M'_\bullet V'$ 拉回至 $V$，立得所求过滤。（等价地，把 $V$ 分解为 Jordan 块之直和：对每个 $(k+1)$ 维 Jordan 块，取基 $e_k, e_{k-2}, \dots, e_{-k}$ 使 $N(e_j) = e_{j-2}$、$N(e_{-k}) = 0$——恰好对应 $\mathfrak{sl}_2$ 不可约表示 $\operatorname{Sym}^k(\mathrm{std})$ 的权空间——令 $M_r$ 为所有 $j \le r$ 的 $e_j$ 之张成即可！）证毕。

**立刻手算 $2$ 维 Jordan 块（对应坏约化椭圆曲线）**：设 $V = \operatorname{span}(e_{-1}, e_1)$，

$$N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, \qquad N(e_1) = e_{-1}, \quad N(e_{-1}) = 0.$$

这里 $d = 1$（$N^2 = 0$）。由上述公式：

$$M_{-2} V = 0, \qquad M_{-1} V = \operatorname{im}(N) = \operatorname{span}(e_{-1}), \qquad M_0 V = \ker(N) = \operatorname{span}(e_{-1}), \qquad M_1 V = V.$$

分次片为

$$\operatorname{Gr}^M_{-1} V = \operatorname{span}(e_{-1}), \qquad \operatorname{Gr}^M_0 V = 0, \qquad \operatorname{Gr}^M_1 V = V / \operatorname{span}(e_{-1}) = \operatorname{span}(\bar e_1).$$

显然 $N(M_1 V) = M_{-1} V$，且 $N^1 \colon \operatorname{Gr}^M_1 V \xrightarrow{\sim} \operatorname{Gr}^M_{-1} V$（$\bar e_1 \mapsto e_{-1}$）是同构！

现在让几何 Frobenius $\Phi$ 上场！由于 $\Phi N \Phi^{-1} = q^{-1} N$，过滤 $\Phi(M_\bullet V)$ 也满足条件 1 和 2，由**唯一性**知 $\Phi$ 必然保持 $M_\bullet V$！设 $\Phi(e_1) = \alpha e_1 + c e_{-1}$、$\Phi(e_{-1}) = \beta e_{-1}$，代入 $\Phi N(e_1) = q^{-1} N \Phi(e_1)$ 得

$$\beta e_{-1} = q^{-1} \alpha e_{-1} \;\implies\; \alpha = q \beta!$$

对于乘性坏约化的 Tate 椭圆曲线 $E/K$（$m = 1$），由 Weil 配对 $\det(\Phi) = \alpha\beta = q$，解得 $\beta = \pm 1$（分裂乘性约化为 $+1$，非分裂为 $-1$）、$\alpha = \pm q$！于是：
- 在 $\operatorname{Gr}^M_{-1} V$ 上，本征值模长为 $\lvert\beta\rvert = 1 = q^{(1 + (-1))/2}$——**纯权 $m - 1 = 0$**！
- 在 $\operatorname{Gr}^M_{+1} V$ 上，本征值模长为 $\lvert\alpha\rvert = q = q^{(1 + 1)/2}$——**纯权 $m + 1 = 2$**！

原本齐刷刷站在权 $m = 1$ 上的两个本征值，在单值性算子 $N$ 的拉扯下，以 $m = 1$ 为中心对称劈成了权 $m - 1 = 0$ 与权 $m + 1 = 2$！

### 5.2 Deligne 权重-单值性猜想（1970）与全局 $L$-函数的红利

上面的 $2 \times 2$ 奇迹对任意光滑射影簇是否普适？这就是 Pierre Deligne 在 1970 年尼斯 ICM 上提出的著名猜想：

**猜想（Deligne 权重-单值性猜想，Weight–Monodromy Conjecture，1970）**：设 $K/\mathbb{Q}_p$ 是有限扩张（剩余域 $\mathbb{F}_q$），$\ell \neq p$，$X/K$ 是光滑射影代数簇，$V := H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_\ell)$ 配有单值性过滤 $M_\bullet V$。则对每个整数 $r \in \mathbb{Z}$，分次片 $\operatorname{Gr}^M_r V$ 都是**纯权 $m + r$** 的——即对任意几何 Frobenius 提升 $\Phi \in G_K$ 与任意域嵌入 $\iota \colon \overline{\mathbb{Q}}_\ell \hookrightarrow \mathbb{C}$，$\Phi$ 在 $\operatorname{Gr}^M_r H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_\ell)$ 上的每个本征值 $\alpha$ 皆为代数数，且满足

$$\boxed{\;\lvert \iota(\alpha) \rvert = q^{(m+r)/2}.\;}$$

（当 $X$ 有好约化时 $N = 0$，仅存 $\operatorname{Gr}^M_0 V = V$，猜想精确退化为 Deligne 早已证明的 Weil 猜想纯性定理 $\lvert \iota(\alpha) \rvert = q^{m/2}$！同样，在 $\ell = p$ 且 $X$ 半稳定约化时，对 $D_{\mathrm{st}}(H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_p))$ 上的 $\varphi^f$ 与 $N$ 也有完全平行的 $p$-进权重-单值性猜想。）

**对全局 $L$-函数的重大红利（为什么数论学家拼命需要它？）**：

设 $X/F$ 是数域 $F$ 上的光滑射影代数簇，其全局 Hasse–Weil $L$-函数由所有有限素位 $v$ 的局部因子乘出：

$$L\bigl(H^m(X), s\bigr) = \prod_v L_v\bigl(H^m(X), s\bigr), \qquad L_v\bigl(H^m(X), s\bigr) := \det\!\Bigl(1 - q_v^{-s}\Phi_v \;\Big|\; H^m_{\text{ét}}(X_{\bar F}, \mathbb{Q}_\ell)^{I_v}\Bigr)^{-1}.$$

在坏约化素位 $v$，我们取的是惰性不变子空间 $V^{I_v}$。它位于单值性过滤的哪一层？注意 $V^{I_v} \subseteq \ker(N)$！现在验证一个极其精妙的包含关系：

$$\boxed{\;\ker(N) \subseteq M_0 V!\;}$$

**两行证明**：任取 $x \in \ker(N)$，假设 $x \in M_r V$ 且 $r \gt 0$。因为 $N(x) = 0$，必有 $N^r(x) = 0$；但 $N^r \colon \operatorname{Gr}^M_r V \xrightarrow{\sim} \operatorname{Gr}^M_{-r} V$ 是同构，故 $x$ 在 $\operatorname{Gr}^M_r V = M_r V / M_{r-1} V$ 中的像必为零，即 $x \in M_{r-1} V$！向下递推立得 $x \in M_0 V$！

这个两行推论的威力大得惊人：既然 $V^{I_v} \subseteq \ker(N) \subseteq M_0 V$，那么 $\Phi_v$ 在 $V^{I_v}$ 上的每一个本征值 $\alpha_j$ 都只能来自满足 **$r \le 0$** 的分次片 $\operatorname{Gr}^M_r V$！一旦权重-单值性猜想成立，便立即有

$$\lvert \iota(\alpha_j) \rvert = q_v^{(m+r)/2} \le q_v^{m/2},$$

从而坏约化局部因子 $L_v(H^m(X), s) = \prod_j (1 - \alpha_j q_v^{-s})^{-1}$ 的全部极点都安全地落在半平面

$$\mathrm{Re}(s) = \frac{m + r}{2} \le \frac{m}{2}!$$

这不仅保证了**任何坏约化素位都绝不会在临界线 $\mathrm{Re}(s) = \frac{m+1}{2}$ 右侧（甚至 $\frac{m}{2}$ 右侧）制造伪极点**，而且在所有素位一致维护了**广义 Ramanujan–Petersson 界** $\lvert \alpha_j \rvert \le q_v^{m/2}$——与[第 9 章](./09-langlands-reciprocity-and-grh.md)朗兰兹互反律预言的自守表示缓增性（temperedness）严丝合缝！

### 5.3 已知进展与 Scholze 的 Perfectoid 空间突破（2012）

在 Deligne 提出猜想后的半个世纪里，它一直抗拒着数学家在混合特征高维情形下的进攻。已知的核心版图如下：

**1. 等特征情形（$\operatorname{char} K = p$，如 $K \cong \mathbb{F}_q((t))$）**：**Deligne 在《Weil II》（1980）中已完全证明！** 关键原因是等特征局部域上的代数簇可以“展开”成有限域 $\mathbb{F}_q$ 上某条曲线上的代数族，从而动用 $\ell$-进层的权重理论、硬 Lefschetz 定理与 Deligne–Fourier 变换。

**2. 混合特征低维情形（$K/\mathbb{Q}_p$）**：
- **曲线与阿贝尔簇（$m = 1$ 及任意阿贝尔簇）**：由 **Grothendieck（SGA 7 I）** 证明——借助半稳定约化定理与 Néron 模型的 Raynaud 精确序列，把 $H^1$ 显式拆成环面部分（权 $0$）、阿贝尔部分（权 $1$）与对偶环面部分（权 $2$）。
- **代数曲面（$\dim X \le 2$）**：由 **Rapoport–Zink（1982）** 配合 de Jong 变更定理（1996）证明，工具是严格半稳定模型的 Rapoport–Zink 权重谱序列与对偶相交复形上的 Hodge 指标定理。
- **一般维数 $\dim X \ge 3$ 的光滑射影簇**：在混合特征下至今仍整体开放！

**3. Peter Scholze 的 Perfectoid 空间革命（2012，《Perfectoid spaces》，Publ. Math. IHÉS）**：

既然猜想在**等特征 $p$** 已由 Deligne 完全攻克，而在**混合特征 $(0, p)$** 举步维艰，能不能造一座几何桥梁，把混合特征的代数簇直接搬运到等特征 $p$ 里面去？这听起来像天方夜谭——特征 $0$ 与特征 $p$ 的环之间连非零环同态都不存在！

Scholze 的惊天创举，正是把第 3.2 节 Fontaine 构造 $B_{\mathrm{dR}}$ 时的**倾斜环 $\mathcal{O}_{\mathbb{C}_p}^\flat = \varprojlim_{x \mapsto x^p} \mathcal{O}_{\mathbb{C}_p}/p$** 升级成了完整的几何理论：

- **Perfectoid 域与倾斜**：称一个完备非阿基米德域 $K$（剩余特征 $p$）为 **perfectoid 域**，如果其值群非离散，且 Frobenius $\mathcal{O}_K/p \to \mathcal{O}_K/p$（$x \mapsto x^p$）满射（典型例子：$\mathbb{C}_p$，以及 $\widehat{\mathbb{Q}_p(p^{1/p^\infty})}$）。它的**倾斜（tilt）** $K^\flat := \operatorname{Frac}(\mathcal{O}_K^\flat)$ 是一个**特征 $p$** 的 perfectoid 域（例如 $\mathbb{C}_p^\flat \cong \widehat{\overline{\mathbb{F}_p((t))}}$）。
- **Scholze 倾斜等价定理（2012）**：
  1. 推广 Fontaine–Wintenberger 定理：存在典范绝对伽罗瓦群同构 $G_K \cong G_{K^\flat}$；
  2. 在 $K$ 上的 **perfectoid 空间**范畴与 $K^\flat$ 上的 perfectoid 空间范畴之间存在范畴等价

$$\boxed{\;\mathrm{Perf}_K \;\xrightarrow{\;\sim\;}\; \mathrm{Perf}_{K^\flat}, \qquad \mathcal{X} \longmapsto \mathcal{X}^\flat,\;}$$

并且对每个 $\mathcal{X}$ 诱导 **étale 景（étale site）的等价** $\mathcal{X}_{\text{ét}} \simeq \mathcal{X}^\flat_{\text{ét}}$，从而保持全部 $\ell$-进 étale 上同调与伽罗瓦作用完全同构：

$$H^m_{\text{ét}}(\mathcal{X}, \mathbb{Q}_\ell) \;\cong\; H^m_{\text{ét}}(\mathcal{X}^\flat, \mathbb{Q}_\ell)!$$

**Scholze 如何攻克混合特征射影完全交的权重-单值性猜想**：

**第一步（射影空间的 perfectoid 覆盖）**：普通的射影代数簇 $X \subset \mathbb{P}^n_K$ 并不是 perfectoid 空间（坐标环缺少 $p$ 次根）。但射影空间 $\mathbb{P}^n_K$ 拥有天然的 **perfectoid 覆盖** $\widetilde{\mathbb{P}}^n_K := \varprojlim_{z_i \mapsto z_i^p} \mathbb{P}^n_K$（对全部齐次坐标取所有 $p$ 幂次根），它的倾斜恰恰是特征 $p$ 下的 perfectoid 射影空间 $\widetilde{\mathbb{P}}^n_{K^\flat} \to \mathbb{P}^n_{K^\flat}$！

**第二步（拉回、倾斜、逼近）**：设 $X \subset \mathbb{P}^n_K$ 是光滑**射影完全交**（由 $c$ 个齐次多项式截出；Scholze 更将其推广到环面簇中的光滑完全交）。将 $X$ 拉回到 $\widetilde{\mathbb{P}}^n_K$ 得到闭子空间 $\widetilde{X}$，借助倾斜等价送入特征 $p$ 得到 $\widetilde{X}^\flat \subset \widetilde{\mathbb{P}}^n_{K^\flat}$，再投影回特征 $p$ 的普通射影空间 $\mathbb{P}^n_{K^\flat}$。虽然投影之像只是解析闭集而非代数簇，但因为 $X$ 是**完全交**，Scholze 证明了可以用定义在**等特征局部域 $\mathbb{F}_q((t))$** 上的真实光滑代数完全交 $Y \subset \mathbb{P}^n_{\mathbb{F}_q((t))}$ 去 $p$-进逼近它！

**第三步（穿越回特征 $0$）**：借助 Huber 的 adic 空间管状邻域与上同调比较，Scholze 证明 $H^m_{\text{ét}}(X_{\bar K}, \mathbb{Q}_\ell)$ 以 $G_K$-等变方式嵌入到特征 $p$ 代数完全交 $Y$ 的上同调 $H^m_{\text{ét}}(Y_{\overline{\mathbb{F}_q((t))}}, \mathbb{Q}_\ell)$ 中（对非平凡的中间维度）。由于 **Deligne《Weil II》** 早已对特征 $p$ 的 $Y$ 证毕权重-单值性猜想，而纯性对子表示自动遗传，**混合特征射影完全交 $X/K$ 的权重-单值性猜想就此告破！**

回望全章，这一幕堪称现代数学最动人的首尾呼应：Fontaine 在 1980 年代为解决 $\ell = p$ 的 $p$-进周期环 $B_{\mathrm{dR}}$ 而发明的倾斜环 $\mathcal{O}_{\mathbb{C}_p}^\flat$，在三十年后化作 Scholze 的 Perfectoid 几何，反过来一举击穿了 $\ell \neq p$ 的 Deligne 权重-单值性猜想在混合特征高维代数簇上的壁垒！

---

## 6. 小结

- **$\ell \neq p$ 与 $\ell = p$ 的根本分叉**：异特征位上 pro-$p$ 野惰性群映入 pro-$\ell$ 群必有限，Grothendieck 单值性定理把局部表示化为 Weil–Deligne 表示 $(r, N)$；同特征位上野惰性群可具无限像且拓扑共振，必须发展 $p$-进 Hodge 理论。
- **Tate 计算与 Fontaine 四重奏**：Tate 证明 $H^0(G_K, \mathbb{C}_p(k)) = 0$（$k \neq 0$）奠定了 Hodge–Tate 分解；Fontaine 构造了四大周期环 $B_{\mathrm{cris}} \subset B_{\mathrm{st}} \subset B_{\mathrm{dR}}$ 与 $\operatorname{Gr}^\bullet B_{\mathrm{dR}} \cong B_{\mathrm{HT}}$（内含 $p$-进 $2\pi i$ 元素 $t = \log([\varepsilon])$），给出严格层级 $\text{晶体} \subsetneq \text{半稳定} \subsetneq \text{de Rham} \subsetneq \text{Hodge–Tate}$。Berger $p$-进单值性定理证明 $\text{de Rham} \iff \text{潜在半稳定}$，配合 $p$-进比较同构与 Fontaine 基本短正合列，精确支撑了 Bloch–Kato 局部条件 $H^1_f$。
- **Fontaine–Mazur 猜想**：断言不可约连续表示 $\rho \colon G_F \to \mathrm{GL}_n(\overline{\mathbb{Q}}_p)$ 来自几何当且仅当它几乎处处不分歧且在所有 $v \mid p$ 处 de Rham；其权重 $\{0, 1\}$ 特化刻画阿贝尔簇的 $H^1$；对 $G_{\mathbb{Q}}$ 的奇二维表示已由 Kisin、Emerton、Pan 借助 Serre 猜想与 Taylor–Wiles–Kisin 补丁法取得决定性突破。
- **Deligne 权重-单值性猜想与 Perfectoid 空间**：幂零算子 $N$ 唯一决定单值性过滤 $M_\bullet V$（$N^r \colon \operatorname{Gr}^M_r \xrightarrow{\sim} \operatorname{Gr}^M_{-r}$），Deligne 猜想 $\operatorname{Gr}^M_r H^m$ 纯权 $m + r$；由此由 $\ker(N) \subseteq M_0 V$ 推出坏约化局部 $L$-因子的极点恒满足 $\mathrm{Re}(s) \le m/2$。Scholze 利用 Perfectoid 空间的倾斜等价 $\mathrm{Perf}_K \simeq \mathrm{Perf}_{K^\flat}$，将混合特征射影完全交的权重-单值性猜想化归为 Deligne 在等特征 $p$ 已证的《Weil II》。

---

## 7. 自检问题

### 问题 1：$p$-进 $2\pi i$ 元素 $t$ 的变换律与 $D_{\mathrm{dR}}(\mathbb{Q}_p(m))$ 的过滤计算

设 $t = \log([\varepsilon]) \in A_{\mathrm{cris}} \subset B_{\mathrm{dR}}^+$，其中 $\varepsilon = (1, \zeta_p, \zeta_{p^2}, \dots) \in \mathcal{O}_{\mathbb{C}_p}^\flat$。验证 $g(t) = \chi_{\mathrm{cyc}}(g)\, t$（$\forall\, g \in G_K$）与 $\varphi(t) = p\,t$，并完整计算 $D_{\mathrm{dR}}(\mathbb{Q}_p(m))$、其过滤 $\mathrm{Fil}^i D_{\mathrm{dR}}(\mathbb{Q}_p(m))$ 以及在本章约定下 $\mathbb{Q}_p(m)$ 的 Hodge–Tate 权重。

<details markdown="1">
<summary>点击显示答案</summary>

**第一步：验证 $G_K$-作用与 $\varphi$-作用**。

对任意 $g \in G_K$，按分圆特征定义有 $g(\zeta_{p^n}) = \zeta_{p^n}^{\chi_{\mathrm{cyc}}(g)}$（把 $\chi_{\mathrm{cyc}}(g) \in \mathbb{Z}_p^\times$ 模 $p^n$ 约化）。因此在 $\mathcal{O}_{\mathbb{C}_p}^\flat$ 的乘法群中 $g(\varepsilon) = \varepsilon^{\chi_{\mathrm{cyc}}(g)}$，取 Teichmüller 提升得 $g([\varepsilon]) = [\varepsilon]^{\chi_{\mathrm{cyc}}(g)}$。

记 $x := [\varepsilon] - 1 \in \ker\theta$，则 $g([\varepsilon]) = (1 + x)^{\chi_{\mathrm{cyc}}(g)} = \sum_{k=0}^\infty \binom{\chi_{\mathrm{cyc}}(g)}{k} x^k$ 在 $B_{\mathrm{dR}}^+$ 中收敛，且形式幂级数恒等式 $\log((1+x)^a) = a \log(1+x)$ 在 $\ker(\theta)$-进完备环 $B_{\mathrm{dR}}^+$ 中成立，从而

$$g(t) = \log\bigl(g([\varepsilon])\bigr) = \log\bigl([\varepsilon]^{\chi_{\mathrm{cyc}}(g)}\bigr) = \chi_{\mathrm{cyc}}(g)\,\log([\varepsilon]) = \chi_{\mathrm{cyc}}(g)\, t.$$

对 Witt 向量 Frobenius $\varphi$，由 $\varphi([\varepsilon]) = [\varepsilon^p] = [\varepsilon]^p$，同样利用 $\log(y^p) = p\log(y)$ 得

$$\varphi(t) = \log\bigl(\varphi([\varepsilon])\bigr) = \log\bigl([\varepsilon]^p\bigr) = p\,t.$$

**第二步：计算 $D_{\mathrm{dR}}(\mathbb{Q}_p(m))$ 及其过滤**。

设 $e_m$ 是 $\mathbb{Q}_p(m)$ 的基向量，满足 $g(e_m) = \chi_{\mathrm{cyc}}(g)^m e_m$。则 $\mathbb{Q}_p(m) \otimes_{\mathbb{Q}_p} B_{\mathrm{dR}}$ 中任意元素形如 $e_m \otimes b$（$b \in B_{\mathrm{dR}}$），其被 $G_K$ 固定当且仅当对一切 $g \in G_K$ 有

$$\chi_{\mathrm{cyc}}(g)^m g(b) = b \iff g(t^m b) = \chi_{\mathrm{cyc}}(g)^m t^m g(b) = t^m b \iff t^m b \in (B_{\mathrm{dR}})^{G_K} = K.$$

因此 $b \in K \cdot t^{-m}$，即

$$D_{\mathrm{dR}}\bigl(\mathbb{Q}_p(m)\bigr) = K \cdot (e_m \otimes t^{-m}),$$

维数为 $1 = \dim_{\mathbb{Q}_p} \mathbb{Q}_p(m)$，说明 $\mathbb{Q}_p(m)$ 是 de Rham 表示（甚至晶体表示，因 $t^{-m} \in B_{\mathrm{cris}}$）。

再算过滤：$\mathrm{Fil}^i B_{\mathrm{dR}} = t^i B_{\mathrm{dR}}^+$。由于 $t$ 是 $B_{\mathrm{dR}}^+$ 的一致化子，$t^{-m} \in t^i B_{\mathrm{dR}}^+ \iff t^{-m-i} \in B_{\mathrm{dR}}^+ \iff -m - i \ge 0 \iff i \le -m$。因此

$$\mathrm{Fil}^i D_{\mathrm{dR}}\bigl(\mathbb{Q}_p(m)\bigr) = \begin{cases} K \cdot (e_m \otimes t^{-m}), & i \le -m, \\ 0, & i \gt -m. \end{cases}$$

由此 $\operatorname{Gr}^i D_{\mathrm{dR}}(\mathbb{Q}_p(m)) \neq 0$ 当且仅当 $i = -m$，故在本章约定下 $\mathbb{Q}_p(m)$ 的 Hodge–Tate 权重为 **$-m$**（特别地 $\mathbb{Q}_p(1)$ 权重为 $-1$，$\mathbb{Q}_p(-1)$ 权重为 $+1$）。

</details>

---

### 问题 2：构造一个“Hodge–Tate 但非 de Rham”的二维 $\mathbb{Q}_p$-表示

利用 Tate 局部欧拉示性数公式、第 2.2 节 Tate 定理以及 Bloch–Kato 维数公式，证明存在非分裂短正合列 $0 \to \mathbb{Q}_p(-1) \to V \to \mathbb{Q}_p \to 0$，且任何这样的非分裂扩张 $V$ 都是 **Hodge–Tate 表示**，但**不是 de Rham 表示**。

<details markdown="1">
<summary>点击显示答案</summary>

**第一步：证明存在非分裂扩张（计算 $\dim_{\mathbb{Q}_p} H^1(G_{\mathbb{Q}_p}, \mathbb{Q}_p(-1)) = 1$）**。

记 $W := \mathbb{Q}_p(-1)$。对于 $G_{\mathbb{Q}_p}$-表示 $W$，扩张类由 $\operatorname{Ext}^1_{G_{\mathbb{Q}_p}}(\mathbb{Q}_p, W) \cong H^1(G_{\mathbb{Q}_p}, W)$ 参数化。

- 显然 $H^0(G_{\mathbb{Q}_p}, \mathbb{Q}_p(-1)) = 0$（因为 $\chi_{\mathrm{cyc}}^{-1}$ 非平凡）。
- 由局部 Tate 对偶，$H^2(G_{\mathbb{Q}_p}, \mathbb{Q}_p(-1)) \cong H^0(G_{\mathbb{Q}_p}, \mathbb{Q}_p(-1)^\vee(1))^\vee = H^0(G_{\mathbb{Q}_p}, \mathbb{Q}_p(2))^\vee = 0$。
- 由 Tate 局部欧拉示性数公式（$[\mathbb{Q}_p : \mathbb{Q}_p] = 1$）：

$$\dim H^0 - \dim H^1 + \dim H^2 = -[\mathbb{Q}_p : \mathbb{Q}_p]\cdot \dim_{\mathbb{Q}_p} W = -1,$$

立刻解得 $\dim_{\mathbb{Q}_p} H^1(G_{\mathbb{Q}_p}, \mathbb{Q}_p(-1)) = 1$！因此存在（在缩放意义下唯一的）非分裂扩张 $0 \to \mathbb{Q}_p(-1) \to V \to \mathbb{Q}_p \to 0$。

**第二步：证明 $V$ 是 Hodge–Tate 表示**。

将短正合列与 $\mathbb{C}_p$ 张量得到 $G_{\mathbb{Q}_p}$-等变正合列

$$0 \longrightarrow \mathbb{C}_p(-1) \longrightarrow V \otimes_{\mathbb{Q}_p} \mathbb{C}_p \longrightarrow \mathbb{C}_p(0) \longrightarrow 0.$$

它在 $\mathbb{C}_p$-半线性表示范畴里的扩张类落入 $H^1(G_{\mathbb{Q}_p}, \mathbb{C}_p(-1))$。由第 2.2 节的 **Tate 定理**，因为 $k = -1 \neq 0$，有

$$H^1\bigl(G_{\mathbb{Q}_p}, \mathbb{C}_p(-1)\bigr) = 0!$$

因此上述正合列必在 $G_{\mathbb{Q}_p}$-等变意义下分裂：$V \otimes_{\mathbb{Q}_p} \mathbb{C}_p \cong \mathbb{C}_p(-1) \oplus \mathbb{C}_p(0)$，故 $V$ 是 Hodge–Tate 表示（权重为 $\{0, 1\}$）。

**第三步：证明 $V$ 不是 de Rham 表示**。

若 $V$ 是 de Rham 表示，则它在 $H^1(G_{\mathbb{Q}_p}, \mathbb{Q}_p(-1))$ 中的扩张类必然落入 de Rham 扩张子空间 $H^1_g(\mathbb{Q}_p, \mathbb{Q}_p(-1)) := \ker\bigl(H^1(G_{\mathbb{Q}_p}, \mathbb{Q}_p(-1)) \to H^1(G_{\mathbb{Q}_p}, B_{\mathrm{dR}}(-1))\bigr)$。

直接计算 $H^1_g(\mathbb{Q}_p, \mathbb{Q}_p(-1))$ 的维数：由 Bloch–Kato 维数公式（等价地，对 $0 \to \mathbb{Q}_p(-1) \to V \to \mathbb{Q}_p \to 0$ 使用 $D_{\mathrm{dR}}$ 的正合性并借助 Fontaine 基本正合列与局部 Tate 对偶，已知 $H^1_f$ 与 $H^1_g$ 在 $W = \mathbb{Q}_p(-1)$ 处因 $D_{\mathrm{cris}}(W^*(1))^{\varphi=1} = D_{\mathrm{cris}}(\mathbb{Q}_p(2))^{\varphi=1} = 0$ 而重合，故 $H^1_g = H^1_f = H^1_e$）：

$$\dim_{\mathbb{Q}_p} H^1_g\bigl(\mathbb{Q}_p, \mathbb{Q}_p(-1)\bigr) = \dim_{\mathbb{Q}_p} \frac{D_{\mathrm{dR}}(\mathbb{Q}_p(-1))}{\mathrm{Fil}^0 D_{\mathrm{dR}}(\mathbb{Q}_p(-1))} + \dim_{\mathbb{Q}_p} H^0\bigl(G_{\mathbb{Q}_p}, \mathbb{Q}_p(-1)\bigr).$$

由问题 1，$m = -1$ 时 $\mathrm{Fil}^i D_{\mathrm{dR}}(\mathbb{Q}_p(-1))$ 在 $i \le +1$ 时均等于整个 $1$ 维空间，故 $\mathrm{Fil}^0 D_{\mathrm{dR}}(\mathbb{Q}_p(-1)) = D_{\mathrm{dR}}(\mathbb{Q}_p(-1))$，商空间为 $0$！同时 $H^0 = 0$，所以

$$H^1_g\bigl(\mathbb{Q}_p, \mathbb{Q}_p(-1)\bigr) = 0!$$

（也可以不借 Bloch–Kato 公式而直接算 $\dim H^1_g$：由问题 1 知 $t \cdot \mathbb{Q}_p(-1) \subset B_{\mathrm{dR}}$ 被 $G_{\mathbb{Q}_p}$ 固定，故 $B_{\mathrm{dR}}(-1) \cong B_{\mathrm{dR}}$，由 Tate 定理知 $\dim H^1(G_{\mathbb{Q}_p}, B_{\mathrm{dR}}(-1)) = 1$；再由局部对偶核验 $H^1_g(\mathbb{Q}_p, \mathbb{Q}_p(-1)) \perp H^1_e(\mathbb{Q}_p, \mathbb{Q}_p(2))$，而 $\dim H^1_e(\mathbb{Q}_p, \mathbb{Q}_p(2)) = \dim(D_{\mathrm{dR}}(\mathbb{Q}_p(2))/\mathrm{Fil}^0) = 1 = \dim H^1(G_{\mathbb{Q}_p}, \mathbb{Q}_p(2))$，故其正交补 $H^1_g(\mathbb{Q}_p, \mathbb{Q}_p(-1))$ 必为 $0$！）

因此没有任何非分裂扩张 $0 \to \mathbb{Q}_p(-1) \to V \to \mathbb{Q}_p \to 0$ 能是 de Rham 的！

</details>

---

### 问题 3：Tate 椭圆曲线的过滤 $(\varphi, N)$-模、弱容许性与 Weil–Deligne 表示

设 $E_q/\mathbb{Q}_p$ 是一条具有分裂乘性坏约化的 Tate 椭圆曲线（参数 $q \in p\mathbb{Z}_p \setminus \{0\}$，即 $v_p(q) \gt 0$），记 $V := H^1_{\text{ét}}(E_{q,\overline{\mathbb{Q}}_p}, \mathbb{Q}_p)$。已知其短正合列为 $0 \to \mathbb{Q}_p \to V \to \mathbb{Q}_p(-1) \to 0$，且其半稳定模 $D := D_{\mathrm{st}}(V) = \mathbb{Q}_p e_1 \oplus \mathbb{Q}_p e_2$ 满足 $\varphi(e_1) = e_1$，$\varphi(e_2) = p e_2$，$N(e_1) = 0$，$N(e_2) = e_1$，过滤为 $\mathrm{Fil}^0 D = D$，$\mathrm{Fil}^1 D = \mathbb{Q}_p(e_2 - \mathcal{L} e_1)$（$\mathcal{L} \in \mathbb{Q}_p$ 为 $\mathcal{L}$-不变量），$\mathrm{Fil}^2 D = 0$。

1. 验证 $N\varphi = p\varphi N$；
2. 证明 $D$ 对任意 $\mathcal{L} \in \mathbb{Q}_p$ 都是**弱容许**的；
3. 计算 $D_{\mathrm{cris}}(V)$ 并说明为何 $V$ 是半稳定表示但**不是**晶体表示；
4. 写出关联的 Weil–Deligne 表示 $\mathrm{WD}(V) = (\Phi, N)$ 及其单值性过滤各分次片的 Frobenius 权。

<details markdown="1">
<summary>点击显示答案</summary>

**1. 验证 $N\varphi = p\varphi N$**。

在基 $\{e_1, e_2\}$ 上逐一核验：
- 作用于 $e_1$：$N(\varphi(e_1)) = N(e_1) = 0$，而 $p\varphi(N(e_1)) = p\varphi(0) = 0$，相等。
- 作用于 $e_2$：$N(\varphi(e_2)) = N(p e_2) = p N(e_2) = p e_1$，而 $p\varphi(N(e_2)) = p\varphi(e_1) = p e_1$，精确相等！

**2. 证明弱容许性**。

对任意过滤 $(\varphi, N)$-模（或子空间）$D'$，定义其 Newton 端点 $t_N(D') := v_p(\det(\varphi\vert_{D'}))$，Hodge 端点 $t_H(D') := \sum_{i \in \mathbb{Z}} i \cdot \dim \operatorname{Gr}^i D'$（其中 $\mathrm{Fil}^i D' := D' \cap \mathrm{Fil}^i D$）。

- **整体 $D$**：$\det(\varphi) = 1 \cdot p = p$，故 $t_N(D) = v_p(p) = 1$；过滤跳变在 $i = 0$（$1$ 维）和 $i = 1$（$1$ 维），故 $t_H(D) = 0 \cdot 1 + 1 \cdot 1 = 1 = t_N(D)$。
- **非平凡 $(\varphi, N)$-稳定子空间 $D' \subsetneq D$**：任何 $1$ 维 $\varphi$-稳定子空间必为 $\varphi$ 的特征空间，只能是 $\mathbb{Q}_p e_1$ 或 $\mathbb{Q}_p e_2$。但 $N(e_2) = e_1 \notin \mathbb{Q}_p e_2$，故 $\mathbb{Q}_p e_2$ **不是** $N$-稳定的！唯一的真 $(\varphi, N)$-稳定子空间就是 $D' = \mathbb{Q}_p e_1$。
- 在 $D' = \mathbb{Q}_p e_1$ 上：$t_N(D') = v_p(1) = 0$。另一方面，对任意 $\mathcal{L} \in \mathbb{Q}_p$，向量 $e_2 - \mathcal{L} e_1$ 与 $e_1$ 线性无关，故 $D' \cap \mathrm{Fil}^1 D = 0$！于是 $D'$ 的诱导过滤只在 $i = 0$ 处跳变，得 $t_H(D') = 0 \le 0 = t_N(D')$。

因此对任意 $\mathcal{L} \in \mathbb{Q}_p$，$D$ 均满足弱容许条件（从而由 Colmez–Fontaine 定理确实对应真实的半稳定伽罗瓦表示！）。

**3. 计算 $D_{\mathrm{cris}}(V)$ 与非晶体性**。

因为 $B_{\mathrm{cris}} = B_{\mathrm{st}}^{N=0}$，取 $G_{\mathbb{Q}_p}$-不变量即得

$$D_{\mathrm{cris}}(V) = D_{\mathrm{st}}(V)^{N=0} = \ker(N) = \mathbb{Q}_p e_1.$$

于是 $\dim_{\mathbb{Q}_p} D_{\mathrm{cris}}(V) = 1 \lt 2 = \dim_{\mathbb{Q}_p} V$，故 $V$ **不是**晶体表示（它具有半稳定坏约化而非好约化）。

**4. Weil–Deligne 表示与权重**。

这里 $K = \mathbb{Q}_p$，故 $f = 1$，几何 Frobenius $\Phi = \varphi^1$ 与 $N$ 在基 $(e_1, e_2)$ 下的矩阵为

$$\Phi = \begin{pmatrix} 1 & 0 \\ 0 & p \end{pmatrix}, \qquad N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix},$$

核验 $\Phi N \Phi^{-1} = \begin{pmatrix} 0 & p^{-1} \\ 0 & 0 \end{pmatrix} = p^{-1} N$。单值性过滤为 $M_{-1} = M_0 = \mathbb{Q}_p e_1$，$M_1 = D$：
- $\operatorname{Gr}^M_{-1} D = \mathbb{Q}_p e_1$ 上 $\Phi$ 本征值为 $1$，模长 $1 = p^{0/2}$，纯权 $m - 1 = 0$；
- $\operatorname{Gr}^M_{+1} D = \mathbb{Q}_p \bar e_2$ 上 $\Phi$ 本征值为 $p$，模长 $p = p^{2/2}$，纯权 $m + 1 = 2$。

与第 5 节的 $p$-进权重-单值性预言完全吻合！

</details>

---

### 问题 4：一维情形（$F = \mathbb{Q}, n = 1$）的 Fontaine–Mazur 猜想完整证明

证明：设 $\rho \colon G_{\mathbb{Q}} \to \overline{\mathbb{Q}}_p^\times$ 是连续一维表示，在有限个素数之外不分歧，且 $\rho\vert_{G_{\mathbb{Q}_p}}$ 是 de Rham 表示。则存在整数 $k \in \mathbb{Z}$ 与有限阶 Dirichlet 特征 $\psi$，使得 $\rho = \psi \cdot \chi_{\mathrm{cyc}}^{-k}$，并说明为何 $\rho$ 来自几何。

<details markdown="1">
<summary>点击显示答案</summary>

**第一步：全局类域论化归到 $\widehat{\mathbb{Z}}^\times$**。

因为 $\overline{\mathbb{Q}}_p^\times$ 是交换群，$\rho$ 必通过最大阿贝尔商 $G_{\mathbb{Q}}^{\mathrm{ab}}$ 分解。由 **Kronecker–Weber 定理**（[第 18 章](./18-class-field-theory-chebotarev.md)），

$$G_{\mathbb{Q}}^{\mathrm{ab}} = \operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}} / \mathbb{Q}) \;\cong\; \widehat{\mathbb{Z}}^\times = \prod_{\ell} \mathbb{Z}_\ell^\times,$$

其中每个因子 $\mathbb{Z}_\ell^\times$ 恰好是素数 $\ell$ 处的惯性群像 $I_\ell^{\mathrm{ab}}$，且投影到第 $p$ 个因子 $G_{\mathbb{Q}}^{\mathrm{ab}} \to \mathbb{Z}_p^\times$ 正是 $p$-进分圆特征 $\chi_{\mathrm{cyc}}$！

**第二步：处理 $p$ 以外的素数 $\ell \neq p$**。

假设 $\rho$ 在有限素数集合 $S$ 之外不分歧。对所有 $\ell \notin S \cup \{p\}$，$\rho(\mathbb{Z}_\ell^\times) = 1$。对每个 $\ell \in S \setminus \{p\}$，$\mathbb{Z}_\ell^\times$ 的主单位子群 $1 + \ell\mathbb{Z}_\ell$ 是 **pro-$\ell$ 群**，而 $\rho$ 是连续的，其像落入某个有限扩张 $E/\mathbb{Q}_p$ 的单位群 $\mathcal{O}_E^\times$ 中；因为 $\mathcal{O}_E^\times$ 含有限指数的 pro-$p$ 子群，任何从 pro-$\ell$ 群映入 $\mathcal{O}_E^\times$ 的连续同态必具有**有限像**！因此 $\rho$ 在 $\prod_{\ell \neq p} \mathbb{Z}_\ell^\times$ 上的限制具有有限像。

**第三步：利用 $p$ 处的 de Rham（实则只需 Hodge–Tate）条件**。

记 $\rho_p := \rho\vert_{G_{\mathbb{Q}_p}}$。因为 $\rho_p$ 是一维 Hodge–Tate 表示，存在唯一整数 $k \in \mathbb{Z}$（即 $\rho_p$ 的 Hodge–Tate 权重）使得

$$\rho_p \otimes_{\mathbb{Q}_p} \mathbb{C}_p \;\cong\; \mathbb{C}_p(-k) \iff \bigl(\rho_p \cdot \chi_{\mathrm{cyc}}^k\bigr) \otimes_{\mathbb{Q}_p} \mathbb{C}_p \;\cong\; \mathbb{C}_p(0).$$

令 $\psi := \rho \cdot \chi_{\mathrm{cyc}}^k \colon G_{\mathbb{Q}} \to \overline{\mathbb{Q}}_p^\times$。则 $\psi\vert_{G_{\mathbb{Q}_p}}$ 的 Hodge–Tate 权重为 $0$，且它也是 de Rham 的。由 **Berger $p$-进单值性定理**（对一维表示甚至只需 Sen 的经典定理：权重为 $0$ 的 Hodge–Tate 特征在惰性群上的像必有限！），存在有限扩张 $L/\mathbb{Q}_p$ 使 $\psi\vert_{G_L}$ 半稳定——而一维半稳定表示必无单值性（$N^2 = 0$ 在 $1$ 维上迫使 $N = 0$），故晶体且权重 $0$；更直接地，因为 $\psi$ 经过 $\mathbb{Z}_p^\times$ 分解，$\psi\vert_{I_p}$ 的像被包含在 $\mathcal{O}_E^\times$ 中，由 Sen 定理（权重 $0$ 即 Sen 算子 $\Theta = 0$，等价于局部解析导数为 $0$，即局部常值！）立得 **$\psi\vert_{I_p}$ 在 $\mathbb{Z}_p^\times$ 的某个开子群 $1 + p^m\mathbb{Z}_p$ 上恒等于 $1$**，因此 $\psi(I_p)$ 也是**有限群**！

**第四步：合并全局结论并验证几何来源**。

既然 $\psi$ 在有限集 $S \cup \{p\}$ 之外不分歧，且在每个 $\ell \in S \cup \{p\}$ 的惯性群像 $\psi(\mathbb{Z}_\ell^\times)$ 都是有限群，故 $\psi$ 通过某个有限商 $(\mathbb{Z}/N\mathbb{Z})^\times$ 分解——即 $\psi$ 是**有限阶 Dirichlet 特征**，且 $\rho = \psi \cdot \chi_{\mathrm{cyc}}^{-k}$！

为何它来自几何？设 $\psi$ 模 $N$ 分解，取 $0$ 维光滑射影簇 $X = \operatorname{Spec}(\mathbb{Q}(\zeta_N))/\mathbb{Q}$。则 $H^0_{\text{ét}}(X_{\bar{\mathbb{Q}}}, \overline{\mathbb{Q}}_p) \cong \overline{\mathbb{Q}}_p[\operatorname{Gal}(\mathbb{Q}(\zeta_N)/\mathbb{Q})]$ 是正则表示，包含了 $\psi$ 作为直和项；再作 Tate 扭转 $(-k)$，即见 $\rho = \psi \cdot \chi_{\mathrm{cyc}}^{-k}$ 是 $H^0_{\text{ét}}(X_{\bar{\mathbb{Q}}}, \overline{\mathbb{Q}}_p)(-k)$ 的直和项，严格来自几何！

</details>

---

### 问题 5：三维 Jordan 块上的单值性过滤与坏约化局部 $L$-因子极点

设 $X/K$ 是 $p$-进域 $K$（剩余域 $\mathbb{F}_q$）上的光滑射影曲面，$V := H^2_{\text{ét}}(X_{\bar K}, \mathbb{Q}_\ell)$（$\ell \neq p$，$m = 2$）中含有一个 $3$ 维单值性不可约子空间 $W = \operatorname{span}(v_1, v_2, v_3)$，其上幂零单值性算子为最大 Jordan 块

$$N = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{pmatrix}$$

（即 $N(v_3) = v_2$，$N(v_2) = v_1$，$N(v_1) = 0$）。

1. 显式写出 $W$ 上的唯一单值性过滤 $M_\bullet W$，并验证 $N^r \colon \operatorname{Gr}^M_r W \xrightarrow{\sim} \operatorname{Gr}^M_{-r} W$；
2. 写出 Deligne 权重-单值性猜想对各分次片 $\operatorname{Gr}^M_r W$ 预言的 Frobenius 权与本征值模长；
3. 设 $I_K$ 经 $\exp(t_\ell(\sigma) N)$ 作用在 $W$ 上，计算 $W^{I_K}$ 及其对局部因子 $\det(1 - q^{-s}\Phi \mid W^{I_K})^{-1}$ 的贡献，确定该局部因子极点的精确实部 $\mathrm{Re}(s)$。

<details markdown="1">
<summary>点击显示答案</summary>

**1. 显式构造单值性过滤 $M_\bullet W$**。

这里 $N^2 \neq 0$ 且 $N^3 = 0$，故 $d = 2$。按第 5.1 节归纳构造（或 $\mathfrak{sl}_2$-权对应：$v_3 \leftrightarrow +2$，$v_2 \leftrightarrow 0$，$v_1 \leftrightarrow -2$）：
- $M_{-3} W = 0$；
- $M_{-2} W = \operatorname{im}(N^2) = \operatorname{span}(v_1)$；
- $M_{-1} W = \operatorname{span}(v_1)$；
- $M_0 W = \operatorname{span}(v_1, v_2)$；
- $M_1 W = \ker(N^2) = \operatorname{span}(v_1, v_2)$；
- $M_2 W = W = \operatorname{span}(v_1, v_2, v_3)$。

非零分次片恰好有三个（偶数指标）：

$$\operatorname{Gr}^M_{-2} W = \operatorname{span}(v_1), \qquad \operatorname{Gr}^M_0 W = \operatorname{span}(\bar v_2), \qquad \operatorname{Gr}^M_{+2} W = \operatorname{span}(\bar v_3),$$

而 $\operatorname{Gr}^M_{-1} W = \operatorname{Gr}^M_{+1} W = 0$。

逐条验证公理：
- $N(M_2) = \operatorname{span}(v_1, v_2) = M_0$，$N(M_1) = \operatorname{span}(v_1) = M_{-1}$，$N(M_0) = \operatorname{span}(v_1) = M_{-2}$，$N(M_{-1}) = 0 = M_{-3}$，满足 $N(M_r) \subseteq M_{r-2}$。
- $r = 0$：$N^0 = \mathrm{id} \colon \operatorname{Gr}^M_0 W \xrightarrow{\sim} \operatorname{Gr}^M_0 W$；
- $r = 1$：两边均为 $0$，平凡同构；
- $r = 2$：$N^2 \colon \operatorname{Gr}^M_2 W \to \operatorname{Gr}^M_{-2} W$ 把 $\bar v_3$ 映到 $N^2(v_3) = v_1$，精确是同构！

**2. 权重-单值性猜想预言的 Frobenius 权**。

这里上同调次数 $m = 2$。设 $\Phi$ 在 $\operatorname{Gr}^M_{-2}, \operatorname{Gr}^M_0, \operatorname{Gr}^M_2$ 上的本征值分别为 $\alpha_{-2}, \alpha_0, \alpha_2$。先由 $\Phi N \Phi^{-1} = q^{-1} N$ 立即得到纯线性代数约束：

$$\alpha_0 = q\,\alpha_{-2}, \qquad \alpha_2 = q\,\alpha_0 = q^2\,\alpha_{-2}.$$

再由 Deligne 权重-单值性猜想（$\operatorname{Gr}^M_r W$ 纯权 $m + r = 2 + r$）：
- $\operatorname{Gr}^M_{-2} W$：**纯权 $2 + (-2) = 0$**，即 $\lvert \iota(\alpha_{-2}) \rvert = q^{0/2} = 1$；
- $\operatorname{Gr}^M_0 W$：**纯权 $2 + 0 = 2$**，即 $\lvert \iota(\alpha_0) \rvert = q^{2/2} = q$；
- $\operatorname{Gr}^M_{+2} W$：**纯权 $2 + 2 = 4$**，即 $\lvert \iota(\alpha_2) \rvert = q^{4/2} = q^2$。

（可见这三条模长条件自动与 $\alpha_2 = q\alpha_0 = q^2\alpha_{-2}$ 完全自洽！事实上对代数曲面 $m = 2$，这已由 Rapoport–Zink 定理无条件成立。）

**3. 坏约化局部 $L$-因子及其极点实部**。

因为 $I_K$ 通过 $\sigma \mapsto \exp(t_\ell(\sigma) N)$ 作用，惰性不变量恰为

$$W^{I_K} = \ker(N) = \operatorname{span}(v_1) = M_{-2} W = \operatorname{Gr}^M_{-2} W!$$

（恰好印证了 $W^{I_K} = \ker(N) \subseteq M_0 W$，而且这里沉得更深，落在了 $M_{-2} W$ 里！）于是局部因子为

$$\det\bigl(1 - q^{-s}\Phi \mid W^{I_K}\bigr)^{-1} = \bigl(1 - \alpha_{-2}\, q^{-s}\bigr)^{-1}.$$

其极点满足 $q^s = \alpha_{-2}$，取复绝对值得 $q^{\mathrm{Re}(s)} = \lvert \iota(\alpha_{-2}) \rvert = 1$，因此极点精确位于

$$\mathrm{Re}(s) = 0 \;\le\; \frac{m}{2} = 1!$$

它远远安全地留在临界线 $\mathrm{Re}(s) = \frac{m+1}{2} = \frac{3}{2}$ 左侧（甚至比好约化处的极点实部 $\mathrm{Re}(s) = 1$ 还要靠左一个单位！）。

</details>

---

## 8. 参考

- J.-M. Fontaine & Y. Ouyang, *Theory of $p$-adic Galois Representations*, 经典讲义（系统构造 $B_{\mathrm{HT}}, B_{\mathrm{dR}}, B_{\mathrm{cris}}, B_{\mathrm{st}}$ 与容许表示完整理论）.
- O. Brinon & B. Conrad, *CMI Summer School Notes on $p$-adic Hodge Theory* (2009), 第 1–11 章（极佳入门教材：Tate 定理完整证明、周期环与 Colmez–Fontaine 定理）.
- L. Berger, *An introduction to the theory of $p$-adic representations*, in *Geometric Aspects of Dwork Theory* (2004), 与 *Représentations $p$-adiques et équations différentielles*, Invent. Math. 148 (2002), 219–284（Berger $p$-进单值性定理原论文）.
- J. Tate, *$p$-divisible groups*, in *Proc. Conf. Local Fields (Driebergen, 1966)*, Springer (1967), 158–183（Tate 上同调计算与首个 Hodge–Tate 分解）.
- J.-M. Fontaine & B. Mazur, *Geometric Galois representations*, in *Elliptic Curves, Modular Forms, & Fermat's Last Theorem* (Hong Kong, 1993), International Press (1995), 41–78（Fontaine–Mazur 猜想原论文）.
- M. Kisin, *The Fontaine–Mazur conjecture for $\mathrm{GL}_2$*, J. Amer. Math. Soc. 22 (2009), 641–690；M. Emerton, *Local-global compatibility in the $p$-adic Langlands programme for $\mathrm{GL}_{2/\mathbb{Q}}$* (2011)；L. Pan, *The Fontaine–Mazur conjecture in the residually reducible case*, J. Amer. Math. Soc. 35 (2022), 1031–1169.
- P. Deligne, *Théorie de Hodge I*, Actes du Congrès International des Mathématiciens (Nice, 1970), Tome 1, 425–430；P. Deligne, *La conjecture de Weil II*, Publ. Math. IHÉS 52 (1980), 137–252（单值性过滤、权重-单值性猜想与等特征证明）.
- P. Scholze, *Perfectoid spaces*, Publ. Math. IHÉS 116 (2012), 245–313（倾斜等价与混合特征射影完全交的权重-单值性猜想突破）.
