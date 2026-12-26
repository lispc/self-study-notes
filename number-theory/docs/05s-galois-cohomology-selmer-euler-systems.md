# Galois 上同调、Selmer 群与 Euler 系统入门

> **路线图位置**：数论与自守形式 · 第一部分 · 第 5s 章（第 5 章算术补充）
> **前置知识**：[第 5 章 伽罗瓦表示与 Artin $L$-函数](./05-galois-representations-artin-l-functions.md)、[抽象代数第 1 章 群、商群与群作用](../../abstract-algebra/docs/01-groups-quotients-actions.md)、[抽象代数第 5 章 Galois 理论](../../abstract-algebra/docs/05-galois-theory.md)、[拓扑学第 3 章 同调与上同调](../../topology/docs/03-homology-and-cohomology.md)
> **学习目标**：掌握 $G$-模的 $H^0(G,M)$ 与 $H^1(G,M)=Z^1/B^1$ 定义并完整验证 $\mathrm{d}^2=0$ 及短正合列诱导出长正合列开头；会计算 Hilbert 90 定理与 Kummer 理论两个经典算例；理解沿分解群的局部限制与 **Selmer 群**定义，并能在有限线性模型 $\mathbb{F}_p^d$ 和模 $\mathbb{Z}/25\mathbb{Z}$ 上直观计算局部条件对 Selmer 群的压制；掌握 **Deligne 定理**把模形式 Hecke 数据翻译为 2 维 $\ell$-进 Galois 表示及模 $\lambda$ 同余；理解 **Euler 系统**如何把 $L$-值转化为 Selmer 群上界。

---

## 1. 一句话总结

**Galois 上同调把“寻找满足群对称性的代数解及其局部-全局障碍”变成线性化的 $H^0, H^1$ 精确序列；Selmer 群是在每个素点施加局部合法性约束后的全局解空间，而 Deligne 定理与 Euler 系统则分别为这套机器提供几何来源的二维 Galois 表示与能压低 Selmer 群规模的相容上同调类族。**

---

## 2. $G$-模、$H^0$ 与 $H^1$

### 2.1 $G$-模与不变量 $H^0(G,M)$

设 $G$ 是一个群（在数论里通常是有限伽罗瓦群 $\operatorname{Gal}(K/F)$，或者是带 Krull 拓扑的射影有限群，如绝对伽罗瓦群 $G_F = \operatorname{Gal}(\overline{F}/F)$）。一个（左）**$G$-模**是一个阿贝尔群 $M$（常写成加法群，有时如 $M = \overline{K}^\times$ 写成乘法群），配备一个群作用 $G \times M \to M$，记作 $(\sigma, m) \mapsto \sigma m$，满足：

**1.** 单位元作用平凡：$1 \cdot m = m$；

**2.** 结合律：$(\sigma\tau)m = \sigma(\tau m)$；

**3.** 分配律（群自同构）：$\sigma(m_1 + m_2) = \sigma m_1 + \sigma m_2$。

若 $G$ 是绝对伽罗瓦群等射影有限群，我们通常要求作用是**连续的**（当 $M$ 取离散拓扑时，即每个 $m\in M$ 的稳定子是 $G$ 的开子群；当 $M$ 取 $\ell$-进拓扑时，即映射 $G\times M\to M$ 连续）。

定义 **0 阶上同调群**为全体 $G$-不变量：

$$H^0(G, M) := M^G = \{m \in M \colon \sigma m = m \text{ 对所有 } \sigma \in G\}.$$

注意 $H^0(G, -)$ 是一个**左正合函子**，但不一定是右正合的！也就是说，若

$$0 \longrightarrow A \xrightarrow{\;\iota\;} B \xrightarrow{\;\pi\;} C \longrightarrow 0$$

是 $G$-模的短正合列，则诱导列

$$0 \longrightarrow A^G \xrightarrow{\;\iota\;} B^G \xrightarrow{\;\pi\;} C^G$$

必然正合（若 $b\in B^G$ 满足 $\pi(b)=0$，则 $b=\iota(a)$ 且由 $\iota$ 单射及 $G$-等变性得 $a\in A^G$）；但 $\pi\colon B^G \to C^G$ **未必是满射**！原因是：对 $c\in C^G$，虽然能在 $B$ 中找到原像 $b$ 使 $\pi(b)=c$，却无法保证 $b$ 被 $G$ 固定。恰恰是“$\sigma b - b$ 测量了 $b$ 偏离 $G$-不变的程度”这一误差，催生了 1 阶上同调 $H^1(G,A)$。

### 2.2 1-上循环、1-上边缘与 $\mathrm{d}^2 = 0$

对（连续）$G$-模 $M$，我们按上链复形的方式定义 0-、1-、2-上链与余边缘算子 $\mathrm{d}$：

- **0-上链**：$C^0(G, M) = M$，余边缘 $\mathrm{d}^0\colon C^0(G,M) \to C^1(G,M)$ 为

$$(\mathrm{d}^0 m)(\sigma) = \sigma m - m.$$

- **1-上链**：$C^1(G, M) = \{\text{连续映射 } f\colon G \to M\}$，余边缘 $\mathrm{d}^1\colon C^1(G,M) \to C^2(G,M)$ 为

$$(\mathrm{d}^1 f)(\sigma, \tau) = \sigma f(\tau) - f(\sigma\tau) + f(\sigma).$$

由此定义 **1-上边缘（1-coboundaries）**与 **1-上循环（1-cocycles，又称交叉同态）**：

$$B^1(G, M) := \operatorname{im}(\mathrm{d}^0) = \{f\colon G \to M \colon \exists\, m\in M,\ f(\sigma) = \sigma m - m\},$$

$$Z^1(G, M) := \ker(\mathrm{d}^1) = \{f\colon G \to M \colon f(\sigma\tau) = f(\sigma) + \sigma f(\tau)\}.$$

（在乘法记号下，上循环条件写为 $f(\sigma\tau) = f(\sigma)\cdot \sigma(f(\tau))$，上边缘写为 $f(\sigma) = \sigma(m)/m$。）

**验证 $\mathrm{d}^1 \circ \mathrm{d}^0 = 0$（即 $B^1 \subseteq Z^1$）**：任取 $m \in M$，令 $f = \mathrm{d}^0 m$，即 $f(\sigma) = \sigma m - m$。直接代入 $\mathrm{d}^1$：

$$\begin{aligned}
(\mathrm{d}^1(\mathrm{d}^0 m))(\sigma, \tau) &= \sigma(\tau m - m) - \big((\sigma\tau)m - m\big) + (\sigma m - m) \\
&= (\sigma\tau)m - \sigma m - (\sigma\tau)m + m + \sigma m - m \\
&= 0.
\end{aligned}$$

六项两两精确抵消！于是 $B^1(G, M)$ 确为 $Z^1(G, M)$ 的子群，我们定义 **1 阶群上同调**为商群：

$$H^1(G, M) := Z^1(G, M) / B^1(G, M).$$

当 $G$ 在 $M$ 上**平凡作用**（$\sigma m = m$）时：
- $B^1(G,M) = 0$；
- $Z^1(G,M)$ 的条件变成 $f(\sigma\tau) = f(\sigma) + f(\tau)$，即连续群同态！

因此有极好用的特例公式：

$$H^1(G, M) = \operatorname{Hom}_{\mathrm{cont}}(G, M) \qquad (\text{当 } G \text{ 平凡作用在 } M \text{ 上}).$$

例如，$H^1(G_{\mathbb{Q}}, \mathbb{Z}/\ell\mathbb{Z}) = \operatorname{Hom}_{\mathrm{cont}}(G_{\mathbb{Q}}, \mathbb{Z}/\ell\mathbb{Z})$ 就精确参数化了 $\mathbb{Q}$ 的全体（不超过 $\ell$ 阶的）循环伽罗瓦扩张！

### 2.3 从短正合列导出长正合列开头

设 $0 \to A \xrightarrow{\iota} B \xrightarrow{\pi} C \to 0$ 是 $G$-模的短正合列。我们构造**连接同态（connecting homomorphism）** $\delta\colon C^G \to H^1(G, A)$，并验证精确序列

$$0 \longrightarrow A^G \xrightarrow{\;\iota_*\;} B^G \xrightarrow{\;\pi_*\;} C^G \xrightarrow{\;\delta\;} H^1(G, A) \xrightarrow{\;\iota_*\;} H^1(G, B) \xrightarrow{\;\pi_*\;} H^1(G, C)$$

逐处正合。为简洁起见，把 $A$ 视为 $B$ 的子模（省略 $\iota$）。

**构造 $\delta$**：任取 $c \in C^G$。因 $\pi$ 满射，选一个提升 $b \in B$ 使 $\pi(b) = c$。对任意 $\sigma \in G$，利用 $\pi$ 的 $G$-等变性与 $c \in C^G$：

$$\pi(\sigma b - b) = \sigma \pi(b) - \pi(b) = \sigma c - c = 0.$$

由短正合列在 $B$ 处正合，存在唯一的 $a_\sigma \in A$ 等于 $\sigma b - b$。定义 $f_c(\sigma) := \sigma b - b \in A$，令 $\delta(c) := [f_c] \in H^1(G, A)$。

**验证关键性质**：

**1.** $f_c$ 是 1-上循环：由 $\mathrm{d}^1\mathrm{d}^0 = 0$（对 $B$ 而言），$\sigma f_c(\tau) - f_c(\sigma\tau) + f_c(\sigma) = 0$ 在 $B$ 中成立，因 $A \hookrightarrow B$ 单射，在 $A$ 中亦成立。

**2.** $\delta(c)$ 与提升 $b$ 的选择无关：若另一提升 $b'$ 也满足 $\pi(b')=c$，则 $a_0 := b' - b \in A$，于是 $f'_c(\sigma) - f_c(\sigma) = \sigma a_0 - a_0 \in B^1(G,A)$，故 $[f'_c] = [f_c]$。且显见 $\delta$ 是群同态。

**3.** $C^G$ 处正合（$\ker\delta = \operatorname{im}\pi_*$）：$\delta(c) = 0 \iff$ 存在 $a_0 \in A$ 使 $\sigma b - b = \sigma a_0 - a_0 \iff \sigma(b - a_0) = b - a_0$（即 $b' := b - a_0 \in B^G$），而 $\pi(b') = \pi(b) = c \iff c \in \operatorname{im}\pi_*$。

**4.** $H^1(G,A)$ 处正合（$\ker\iota_* = \operatorname{im}\delta$）：显然 $\iota_*\delta(c) = [\sigma b - b] = 0$ 在 $H^1(G,B)$ 中是上边缘。反之，若 $[f] \in H^1(G,A)$ 满足 $\iota_*([f]) = 0$，则存在 $b \in B$ 使 $f(\sigma) = \sigma b - b$；于是 $\sigma\pi(b) - \pi(b) = \pi(f(\sigma)) = 0$，故 $c := \pi(b) \in C^G$ 且 $\delta(c) = [f]$。

> **注记**：这里只手算了 0 阶与 1 阶。用同样的蛇引理或导出函子机制（参见[拓扑学第 3 章](../../topology/docs/03-homology-and-cohomology.md)的长正合列思路），上述序列会无限延伸到 $H^2(G,A) \to H^2(G,B) \to H^2(G,C) \to \cdots$，其中 $H^2$ 负责刻画 Brauer 群与扩张障碍。在射影有限群情形，要求 $C \to B$ 有连续截面（在数论中，如离散模 $A,B,C$ 时自动满足）。

---

## 3. 两个经典算例：Hilbert 90 与 Kummer 理论

### 3.1 Hilbert 90 定理

设 $K$ 是域，$\overline{K}$ 是其可分闭包（特征 0 时即代数闭包），$G_K = \operatorname{Gal}(\overline{K}/K)$。**Hilbert 90 定理**（Noether 推广形式）断言：

$$H^1(G_K, \overline{K}^\times) = 1.$$

（用乘法记号写，平凡群记为 $1$。）

**有限循环扩张的情形（古典证明）**：设 $L/K$ 是 $n$ 次循环扩张，$G = \operatorname{Gal}(L/K) = \langle \sigma \rangle$。任取 1-上循环 $f \in Z^1(G, L^\times)$。记 $a = f(\sigma) \in L^\times$，由上循环律反复递推得

$$f(\sigma^k) = a \cdot \sigma(a) \cdots \sigma^{k-1}(a) \qquad (1 \le k \le n),$$

并且由 $f(1)=f(\sigma^n)=1$ 知范数 $N_{L/K}(a) = a\cdot\sigma(a)\cdots\sigma^{n-1}(a) = 1$。我们希望找到 $b \in L^\times$ 使 $a = b/\sigma(b)$（即 $f(\tau) = b/\tau(b)$）。

考虑算子线性组合：

$$S(x) := \sum_{k=0}^{n-1} f(\sigma^k)\,\sigma^k(x) \qquad (x \in L).$$

由 Dedekind 自同构线性无关定理，不同的域自同构 $1, \sigma, \dots, \sigma^{n-1}$ 在 $L$ 上线性无关；而每个系数 $f(\sigma^k) \ne 0$，故存在 $x \in L$ 使 $b := S(x) \ne 0$。现在直接计算 $\sigma(b)$：

$$\begin{aligned}
a \cdot \sigma(b) &= f(\sigma)\sum_{k=0}^{n-1} \sigma\big(f(\sigma^k)\big)\,\sigma^{k+1}(x) \\
&= \sum_{k=0}^{n-1} f(\sigma^{k+1})\,\sigma^{k+1}(x) \\
&= \sum_{j=1}^{n} f(\sigma^j)\,\sigma^j(x) = b,
\end{aligned}$$

其中第二步用了上循环条件 $f(\sigma)\sigma(f(\sigma^k)) = f(\sigma^{k+1})$，最后一步用了 $f(\sigma^n)=f(1)=1$ 和 $\sigma^n=1$。因此 $a = b/\sigma(b)$，从而 $f$ 是 1-上边缘！

> **注记**：对一般有限伽罗瓦扩张 $L/K$，同一个 Poincaré 级数 $b = \sum_{\tau\in G} f(\tau)\,\tau(x)$ 的计算直接给出 $H^1(\operatorname{Gal}(L/K), L^\times) = 1$，完全无需循环性！再对所有有限伽罗瓦扩张 $L/K$ 取直极限（因为 $\overline{K}^\times$ 是离散 $G_K$-模，任何连续 1-上循环只依赖有限商群，且经膨胀-限制映射单射地来自某个 $H^1(\operatorname{Gal}(L/K), L^\times)$），立刻得到 $H^1(G_K, \overline{K}^\times) = 1$。

### 3.2 Kummer 理论

设 $n \ge 1$ 在域 $K$ 中可逆（例如 $\operatorname{char}(K) = 0$）。记 $\mu_n = \{\zeta \in \overline{K}^\times \colon \zeta^n = 1\}$ 为全体 $n$ 次单位根。因 $\overline{K}$ 代数闭且 $x^n - a$ 可分，我们有 $G_K$-模短正合列（**Kummer 正合列**）：

$$1 \longrightarrow \mu_n \longrightarrow \overline{K}^\times \xrightarrow{\;x \mapsto x^n\;} \overline{K}^\times \longrightarrow 1.$$

套用第 2.3 节的长正合列，并代入 $( \overline{K}^\times )^{G_K} = K^\times$：

$$1 \longrightarrow \mu_n(K) \longrightarrow K^\times \xrightarrow{\;x \mapsto x^n\;} K^\times \xrightarrow{\;\delta\;} H^1(G_K, \mu_n) \longrightarrow H^1(G_K, \overline{K}^\times).$$

由 **Hilbert 90 定理**，最右端 $H^1(G_K, \overline{K}^\times) = 1$！于是连接同态 $\delta$ 是满射，其核恰好是 $(K^\times)^n$，得到著名的 **Kummer 同构**：

$$H^1(G_K, \mu_n) \cong K^\times / (K^\times)^n.$$

连接同态的显式公式极其透明：对 $a \in K^\times$，任取一个 $n$ 次方根 $\alpha \in \overline{K}^\times$ 满足 $\alpha^n = a$，则 $\delta(a \bmod (K^\times)^n)$ 就是上循环

$$\sigma \longmapsto \frac{\sigma(\alpha)}{\alpha} \in \mu_n.$$

**算例（$K = \mathbb{Q}, n = 2$）**：此时 $\mu_2 = \{\pm 1\}$ 上 $G_{\mathbb{Q}}$ 平凡作用，故

$$H^1(G_{\mathbb{Q}}, \mu_2) = \operatorname{Hom}_{\mathrm{cont}}(G_{\mathbb{Q}}, \{\pm 1\}) \cong \mathbb{Q}^\times / (\mathbb{Q}^\times)^2.$$

这恰恰说明：$\mathbb{Q}$ 的全体（至多）二次扩张精确对应无平方因子整数 $d \ne 1$（通过 $d \mapsto \mathbb{Q}(\sqrt{d})$），且特征 $\chi_d(\sigma) = \sigma(\sqrt{d})/\sqrt{d}$ 就是一个 1-上循环！

---

## 4. 局部条件与 Selmer 群

### 4.1 沿分解群的局部限制映射

在数域 $K$（特别地 $K = \mathbb{Q}$）上，每一个位 $v$（包括所有素数 $p$ 与无穷位 $\infty$）都对应一个完备域 $\mathbb{Q}_v$。固定一个域嵌入 $\overline{\mathbb{Q}} \hookrightarrow \overline{\mathbb{Q}}_v$，它诱导了局部绝对伽罗瓦群到全局绝对伽罗瓦群的连续单射（其像就是第 5 章意义下的**分解群** $D_v \subset G_{\mathbb{Q}}$）：

$$G_{\mathbb{Q}_v} = \operatorname{Gal}(\overline{\mathbb{Q}}_v / \mathbb{Q}_v) \hookrightarrow G_{\mathbb{Q}}.$$

把全局 1-上循环 $f\colon G_{\mathbb{Q}} \to M$ 限制到 $G_{\mathbb{Q}_v}$ 上，就得到**局部限制映射**：

$$\operatorname{res}_v \colon H^1(G_{\mathbb{Q}}, M) \longrightarrow H^1(G_{\mathbb{Q}_v}, M).$$

直觉上，全局上同调类 $[f]$ 描述了某个需要全局解的代数/算术对象（例如椭圆曲线的挠点 torsor、或者某种 Galois 扩张/形变），而 $\operatorname{res}_v([f])$ 则是它“在局部域 $\mathbb{Q}_v$ 上看到的影子”。

### 4.2 局部条件子空间与 Selmer 群定义

一个**局部条件（local condition / Selmer structure）** $\mathcal{L} = \{L_v\}_v$ 是为每个位 $v$ 指定的一个子群（在向量空间情形是子空间）

$$L_v \subseteq H^1(G_{\mathbb{Q}_v}, M),$$

并且要求对几乎所有有限素数 $p$，它等于**未分歧子群**：

$$H^1_{\mathrm{ur}}(G_{\mathbb{Q}_p}, M) := \ker\!\Big(H^1(G_{\mathbb{Q}_p}, M) \xrightarrow{\;\mathrm{res}\;} H^1(I_p, M)\Big) = H^1\!\big(G_{\mathbb{Q}_p}/I_p,\, M^{I_p}\big),$$

其中 $I_p \triangleleft G_{\mathbb{Q}_p}$ 是惰性群。注意当 $p$ 未分歧于 $M$（即 $I_p$ 平凡作用在 $M$ 上）时，未分歧类恰好满足 $f(\sigma) = 0$（对所有 $\sigma \in I_p$），由 $G_{\mathbb{Q}_p}/I_p \cong \widehat{\mathbb{Z}}$（拓扑生成元是 $\mathrm{Frob}_p$），上循环完全由其在 $\mathrm{Frob}_p$ 处的值决定。

（更精细的几何/$\ell$-进情形中，对 $v = \ell$ 处需要用 $p$-进 Hodge 理论定义晶体/有限子空间 $H^1_f(G_{\mathbb{Q}_\ell}, M)$，称作 **Bloch–Kato 有限条件**；对几乎所有 $p \ne \ell$ 处，$H^1_f(G_{\mathbb{Q}_p}, M) = H^1_{\mathrm{ur}}(G_{\mathbb{Q}_p}, M)$。）

给定局部条件族 $\mathcal{L} = \{L_v\}_v$，**Selmer 群**定义为同时满足所有局部条件的全局 1-上同调类：

$$\operatorname{Sel}_{\mathcal{L}}(G_{\mathbb{Q}}, M) := \ker\!\left(H^1(G_{\mathbb{Q}}, M) \xrightarrow{\;\prod_v \operatorname{res}_v\;} \prod_v H^1(G_{\mathbb{Q}_v}, M) / L_v\right).$$

**示例（Kummer 理论中的无分歧 Selmer 群）**：取 $M = \mu_2$，$L_p = H^1_{\mathrm{ur}}(G_{\mathbb{Q}_p}, \mu_2)$（对所有奇素数 $p$），即在 Kummer 同构 $\mathbb{Q}^\times/(\mathbb{Q}^\times)^2 \xrightarrow{\sim} H^1(G_{\mathbb{Q}}, \mu_2)$ 下要求 $v_p(d) \equiv 0 \pmod 2$。若对 $p=2$ 也要求适当局部条件，例如在所有有限素数 $p$ 都满足 $v_p(d)$ 为偶数且 $d \equiv 1 \pmod 4$，则被允许的 $d$ 只剩 $d = 1$——因为 $\mathbb{Q}$ 没有非平凡的处处未分歧扩张（Minkowski 定理）！这就是“局部约束压扁全局解空间”的最早原型。

### 4.3 有限线性模型与 $\mathbb{Z}/25\mathbb{Z}$ 模模型

为了彻底看清“每加一条独立局部条件如何压低 Selmer 群”，看两个完全初等的代数模型。

**模型 A（$\mathbb{F}_p$ 向量空间模型）**：把全局上同调截断后的有限维空间模拟为 $V = \mathbb{F}_p^4$（例如允许在有限集 $S$ 外未分歧的 $H^1(G_{\mathbb{Q},S}, M)$），把各素点 $v \in S$ 上的“违反局部条件”商空间记作 $Q_v = H^1(G_{\mathbb{Q}_v}, M)/L_v \cong \mathbb{F}_p$，于是局部障碍映射是一个线性映射

$$\Phi\colon \mathbb{F}_p^4 \longrightarrow \bigoplus_{v\in S} Q_v, \qquad \operatorname{Sel}_{\mathcal{L}} = \ker(\Phi).$$

由线性代数的秩-零度定理，$\dim_{\mathbb{F}_p} \operatorname{Sel}_{\mathcal{L}} = \dim V - \operatorname{rank}(\Phi)$。逐条加入条件的结果如下：

| 施加的局部条件 | 约束矩阵行数 | 假设的秩 $\operatorname{rank}(\Phi)$ | $\dim_{\mathbb{F}_p} \operatorname{Sel}_{\mathcal{L}}$ | $\lvert \operatorname{Sel}_{\mathcal{L}}\rvert$ |
| :--- | :---: | :---: | :---: | :---: |
| 无条件（$L_v = H^1(G_{\mathbb{Q}_v}, M)$） | 0 | 0 | 4 | $p^4$ |
| 加入 $v_1$ 条件（方程 $x_1 = 0$） | 1 | 1 | 3 | $p^3$ |
| 再加 $v_2$ 条件（方程 $x_2 - x_3 = 0$） | 2 | 2 | 2 | $p^2$ |
| 再加 $v_3$ 条件（方程 $x_1 + x_2 - x_3 = 0$，线性相关） | 3 | 2 | 2 | $p^2$ |
| 再加 $v_4$ 条件（方程 $x_4 = 0$，线性无关） | 4 | 3 | 1 | $p$ |

这里的关键洞察是：**只有线性无关的局部障碍才会真正压低 Selmer 群的维数！**（在算术中，“验证局部条件真的线性无关”，恰恰需要借助 Poitou–Tate 全局对偶与 Chebotarev 密度定理来挑选合适的辅助素数。）

**模型 B（$\mathbb{Z}/25\mathbb{Z}$ 模模型——看“长度”而非“维数”）**：在 $\ell$-进 Galois 表示或变形理论中（例如 $\ell = 5$），Selmer 群的系数环往往是 $\mathbb{Z}_5$ 或其商环 $R = \mathbb{Z}/25\mathbb{Z}$，此时**不存在“向量空间维数”**，必须用**模长（length）** $\operatorname{length}(A) = \log_5 \lvert A\rvert$ 来度量大小。

考虑 $V = (\mathbb{Z}/25\mathbb{Z})^2$ 上的局部障碍映射 $\Phi\colon (\mathbb{Z}/25\mathbb{Z})^2 \to (\mathbb{Z}/25\mathbb{Z})^2$：

$$\Phi(x, y) = (x,\; 5y).$$

直接算核：
- 第一条条件 $x \equiv 0 \pmod{25}$：把总模长从 $4$ 压到 $2$，剩余 $x=0$、$y\in \mathbb{Z}/25\mathbb{Z}$；
- 第二条条件 $5y \equiv 0 \pmod{25}$：**它只杀死一半阶数**，剩余 $y \in 5\mathbb{Z}/25\mathbb{Z} \cong \mathbb{Z}/5\mathbb{Z}$！

于是

$$\operatorname{Sel} = \ker(\Phi) \cong \mathbb{Z}/5\mathbb{Z}, \qquad \operatorname{length}(\operatorname{Sel}) = 1 \quad (\text{而非 } 0).$$

如果只看模 $5$ 约化 $\bar\Phi(x,y) = (x, 0)$，你会以为两条条件合起来秩只有 $1$；但在 $\mathbb{Z}/25\mathbb{Z}$ 的精度下，第二条条件依然把 $25$ 个候选者压到了 $5$ 个！**在证明模性提升（$R = \mathbb{T}$）与控制 $\operatorname{Sel}$ 大小（例如用 Euler 系统控住 $\operatorname{length}_{\mathcal{O}}(\operatorname{Sel})$）时，记录“精确到哪一个素数幂 $\ell^k$ 的同余与模长”正是核心所在。**

---

## 5. Deligne 定理：把模形式变成二维 $\ell$-进 Galois 表示

第 5 章介绍的 Artin 表示是像有限的**复**表示 $\rho\colon G_{\mathbb{Q}} \to \mathrm{GL}_n(\mathbb{C})$。然而，大多数算术对象（椭圆曲线的 Tate 模、高权模形式、代数簇的平展上同调）产生的自然对称表示，其像都是无限的，无法连续地映入 $\mathrm{GL}_n(\mathbb{C})$，却能连续地映入 $\mathrm{GL}_n(\mathbb{Q}_\ell)$（关于 $\ell$-进拓扑，见[第 6 章](./06-p-adic-numbers-adeles-tate-thesis.md)与[代数几何第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)）。

### 5.1 Deligne 定理陈述

设 $f(\tau) = \sum_{n=1}^\infty a_n q^n \in S_k(\Gamma_1(N), \chi)$ 是一个权 $k \ge 2$、水平 $N$、Nebentypus 特征为 $\chi\colon (\mathbb{Z}/N\mathbb{Z})^\times \to \mathbb{C}^\times$ 的**规范化尖点新形式（normalized cuspidal newform）**（见[第 7 章](./07-modular-forms-and-modularity.md)）。由 Hecke 算子理论，所有傅里叶系数 $a_n$ 都是代数整数，生成一个有限数域 $K_f = \mathbb{Q}(\{a_n\})$，其整数环为 $\mathcal{O}_{K_f}$。

**定理（Deligne，1969；权 $k=2$ 时由 Eichler–Shimura 给出）**：任取有理素数 $\ell$ 与 $K_f$ 中位于 $\ell$ 之上的素理想 $\lambda \mid \ell$，记 $K_{f,\lambda}$ 为完备化。存在一个**连续、不可约的 2 维 $\lambda$-进 Galois 表示**

$$\rho_{f,\lambda} \colon G_{\mathbb{Q}} \longrightarrow \mathrm{GL}_2(K_{f,\lambda}),$$

满足：

**1.** 对所有不整除 $N\ell$ 的素数 $p$，$\rho_{f,\lambda}$ 在 $p$ 处**未分歧**；

**2.** 在这些素数处，Frobenius 元素的特征多项式精确由 Hecke 特征值与权给出：

$$\operatorname{Tr}\!\big(\rho_{f,\lambda}(\mathrm{Frob}_p)\big) = a_p, \qquad \det\!\big(\rho_{f,\lambda}(\mathrm{Frob}_p)\big) = \chi(p)\,p^{k-1}.$$

（注：这里 $\mathrm{Frob}_p$ 指算术 Frobenius 还是几何 Frobenius 随教材约定相差一个逆元，写作 $X^2 - a_p X + \chi(p)p^{k-1}$ 时按对应约定理解。）

一个极著名的推论是：结合 Deligne 对 Weil 猜想的证明（[代数几何第 4 章](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)与[第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)），上述特征多项式的两个复根绝对值均为 $p^{(k-1)/2}$，从而一举证明了 **Ramanujan–Petersson 猜想**：

$$\lvert a_p \rvert \le 2 p^{(k-1)/2} \qquad (p \nmid N).$$

对 Ramanujan 尖点形式 $\Delta \in S_{12}(\mathrm{SL}_2(\mathbb{Z}))$（$k=12, N=1, \chi=1$），这就给出 $\lvert \tau(p) \rvert \le 2 p^{11/2}$！

### 5.2 稳定格、模 $\lambda$ 约化与同余

因为 $G_{\mathbb{Q}}$ 是紧致群，连续表示 $\rho_{f,\lambda}$ 必定稳定某个 $\mathcal{O}_{K_{f,\lambda}}$-格 $\Lambda \subset K_{f,\lambda}^2$（取任意格 $\Lambda_0$，由于稳定子开且有限指数，有限多个平移之和 $\sum_{\sigma} \sigma\Lambda_0$ 就是 $G_{\mathbb{Q}}$-稳定格）。选定一组基后，可以把像压进整数矩阵群：

$$\rho_{f,\lambda} \colon G_{\mathbb{Q}} \longrightarrow \mathrm{GL}_2(\mathcal{O}_{K_{f,\lambda}}).$$

再对极大理想 $\lambda$ 取商，记剩余域为 $\mathbb{F}_\lambda = \mathcal{O}_{K_{f,\lambda}}/\lambda$，就得到**剩余（模 $\lambda$）Galois 表示**：

$$\bar\rho_{f,\lambda} \colon G_{\mathbb{Q}} \longrightarrow \mathrm{GL}_2(\mathbb{F}_\lambda),$$

满足对所有 $p \nmid N\ell$：

$$\operatorname{Tr}\!\big(\bar\rho_{f,\lambda}(\mathrm{Frob}_p)\big) \equiv a_p \pmod{\lambda}, \qquad \det\!\big(\bar\rho_{f,\lambda}(\mathrm{Frob}_p)\big) \equiv \chi(p)\,p^{k-1} \pmod{\lambda}.$$

（半简化后，$\bar\rho_{f,\lambda}^{\mathrm{ss}}$ 的同构类不依赖稳定格 $\Lambda$ 的选择，只由这些迹决定！）

**为什么同余如此强大？**
- 经典例子：Ramanujan 著名的同余 $\tau(n) \equiv \sigma_{11}(n) \pmod{691}$！它翻译成 Galois 表示语言就是：$\bar\rho_{\Delta, 691}^{\mathrm{ss}} \cong 1 \oplus \omega^{11}$（其中 $\omega$ 是模 $691$ 分圆特征），变成了可约表示！
- 当两个不同新形式 $f, g$ 的系数满足同余 $a_p(f) \equiv a_p(g) \pmod{\lambda}$ 时，它们的模 $\lambda$ 表示同构；在现代数论中，这类同余把“两个对象的 Selmer 群大小”、“$L$-值的素数幂整除性”（如 Bloch–Kato 猜想与主猜想）以及模性提升定理（$R = \mathbb{T}$）牢牢锁在一起。

---

## 6. Euler 系统核心思路

前面我们看到：Selmer 群 $\operatorname{Sel}_{\mathcal{L}}$ 测量“满足所有局部条件的全局障碍空间”；然而，**直接枚举全体全局上同调类几乎是不可能的**。如何从解析/几何侧面凭空造出一批精确的元素，去“压扁” Selmer 群呢？这就是 Thaine–Kolyvagin–Rubin 发展的 **Euler 系统（Euler systems）**。

### 6.1 范数相容关系

设 $T$ 是一个 $\mathbb{Z}_\ell$-格上的连续 $G_{\mathbb{Q}}$-表示（例如椭圆曲线的 $\ell$-进 Tate 模 $T_\ell E$，或者模形式 $\rho_{f,\lambda}$ 中的稳定格，再或者 $\mathbb{Z}_\ell(1) = \varprojlim \mu_{\ell^m}$）。取一族阿贝尔扩张域 $\{K_n\}$（例如分圆域 $K_n = \mathbb{Q}(\zeta_n)$，或虚二次域上的环类域）。

一个 **Euler 系统**就是一族上同调类

$$c_n \in H^1(G_{K_n}, T),$$

满足核心的**范数相容（Euler）关系**：对每个不落在固定坏素数集 $S$ 中的素数 $p$ 以及与 $p$ 互素的 $n$，

$$\operatorname{Cor}_{K_{np}/K_n}(c_{np}) = P_p\!\big(\mathrm{Frob}_p^{-1}\big)\, c_n,$$

其中：
- $\operatorname{Cor}_{K_{np}/K_n}\colon H^1(G_{K_{np}}, T) \to H^1(G_{K_n}, T)$ 是群上同调的**余限制（范数）映射**；
- $P_p(X) = \det\!\big(I - \mathrm{Frob}_p^{-1} X \big\rvert_{T^*(1)}\big)$ 恰好是**局部 Euler 因子的分子**！

**最经典的原型——分圆单位（Cyclotomic units）**：取 $T = \mathbb{Z}_\ell(1)$，$K_n = \mathbb{Q}(\zeta_n)$。由 Kummer 理论，$K_n^\times$ 的元素通过 $\delta$ 自然变成 $H^1(G_{K_n}, \mathbb{Z}_\ell(1))$ 中的类。取分圆单位 $c_n = 1 - \zeta_n$。经典多项式恒等式直接给出（对 $p \nmid n$）：

$$\prod_{j=0}^{p-1} \big(1 - \zeta_p^j \zeta_n\big) = 1 - \zeta_n^p \quad \Longrightarrow \quad N_{K_{np}/K_n}(1 - \zeta_{np}) = \frac{1 - \zeta_n^p}{1 - \zeta_n} = \big(1 - \mathrm{Frob}_p^{-1}\big)(1 - \zeta_n)!$$

（这里注意 $1 - \zeta_n^p$ 恰好是 $\mathrm{Frob}_p(1 - \zeta_n)$，移到商后对应范数公式里的 $(1 - \mathrm{Frob}_p^{-1})$，准确系数随 $\mathrm{Frob}_p$ 约定。）分圆单位与 Dirichlet $L$-函数在 $s=0$ 或 $s=1$ 处的特殊值紧密相连，而它们的范数关系把 $L$-函数的局部 Euler 因子 $(1 - \chi(p)p^{-s})$ 直接烙印在了 Galois 上同调类上！

### 6.2 如何把 $L$-值变成 Selmer 群上界？

Euler 系统的威力在于 Kolyvagin 的**导数构造方法（Kolyvagin derivatives）**与**全局互反律（Poitou–Tate 对偶）**的配合，核心流程只有四步：

**1.** **基类与 $L$-值挂钩**：最底层的类 $c_1 \in H^1(G_{\mathbb{Q}}, T)$（或它在某个局部条件商空间里的像）的非零性与某个 **Hecke / Dirichlet $L$-函数特殊值**（或导数值）成比例。具体来说，若 $L(f, s_0) \ne 0$，则对应的类 $c_1$ 的 $\ell$-进可除指数精确由 $\operatorname{ord}_\ell\big(L^{\mathrm{alg}}(f, s_0)\big)$ 控制！

**2.** **构造导数类 $\kappa_n$**：利用 $K_{np}/K_n$ 的循环伽罗瓦群算子（Kolyvagin 导数算子 $D_p$），从 $c_n$ 出发在模 $\ell^M$ 精度下造出降回到 $G_{\mathbb{Q}}$ 上的新类 $\kappa_n \in H^1(G_{\mathbb{Q}}, T/\ell^M T)$。因有 Euler 关系，这些 $\kappa_n$ 在**除 $n$ 的素因子外的所有素数处都自动满足局部条件 $H^1_f$**！

**3.** **利用 Poitou–Tate 局部互反律**：任取一个对偶 Selmer 群元素 $s \in \operatorname{Sel}_{\mathcal{L}^*}(G_{\mathbb{Q}}, T^*(1)/\ell^M)$。全局互反律给出

$$\sum_{v} \langle \operatorname{res}_v(\kappa_n),\, \operatorname{res}_v(s)\rangle_v = 0.$$

因为 $\kappa_n$ 在所有 $p \nmid n$ 处都落在局部条件 $L_p$ 内，且 $L_p$ 与 $L_p^*$ 是局部正交补，几乎所有项瞬间归零！只剩下 $p \mid n$ 处的寥寥几项配对约束！

**4.** **用 Chebotarev 密度定理归纳消元**：通过精心挑选辅助素数 $p$（使 $\kappa_{np}$ 在 $p$ 处产生局部非零障碍），每一步都能逼迫对偶 Selmer 元素 $s$ 的阶数严格下降，直到被基类 $c_1$ 的 $\ell$-进整除指数彻底卡死！

最终得到的典型定理形如：

$$\operatorname{length}_{\mathcal{O}}\!\big(\operatorname{Sel}_{\mathcal{L}^*}(G_{\mathbb{Q}}, T^*(1) \otimes \mathbb{Q}_\ell/\mathbb{Z}_\ell)\big) \le \operatorname{ind}_{\mathcal{O}}(c_1) + O(1),$$

其中 $\operatorname{ind}_{\mathcal{O}}(c_1)$ 是基类 $c_1$ 的可除指数（往往就是解析 $L$-值的 $\ell$-进赋值！）。

### 6.3 与现代前沿的接口

这套“Galois 上同调 → Selmer 群 → Deligne 表示 → Euler 系统”的整套机器并不是孤立的技巧：

- 它直接支撑着 **Iwasawa 主猜想**、**BSD 猜想**（Kolyvagin 对解析秩 0、1 椭圆曲线的经典突破，由 Heegner 点组成 Euler 系统）以及 **Bloch–Kato 玉河数猜想**；
- 它也是 John Baez 所列 ***Post-Millennium Problem 2***（以算术 $L$-值与 Selmer 群/动机上同调的深层联系为核心）的共同引擎；
- 在 [Alpöge (2026) 黎曼猜想与 GRH 证明路线拆解](../../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md) 中，第 4 站的**定理 C**正是借由整形式、Deligne Galois 表示与 Euler 系统型的 Selmer/局部指数界，为 Hermitian 格的行列式账本提供关键的体积下界 $D(h - 3E) - 2\delta \le c$！

---

## 7. 小结

| 概念 | 核心公式 / 关系 | 扮演角色 | 下游去向 |
| :--- | :--- | :--- | :--- |
| $H^0$ 与 $H^1$ | $H^0=M^G$，$H^1=Z^1/B^1$ | 测量短正合列不保持 $G$-不变的障碍 | Kummer 理论、局部-全局序列 |
| Hilbert 90 | $H^1(G_K, \overline{K}^\times)=1$ | 消除乘性群 1 阶上同调障碍 | 推出 $H^1(G_K,\mu_n)\cong K^\times/(K^\times)^n$ |
| Selmer 群 | $\ker\big(H^1(G_{\mathbb{Q}},M)\to \prod_v H^1(G_{\mathbb{Q}_v},M)/L_v\big)$ | 满足所有局部合法条件的全局类 | 秩/模长控制、模性提升 |
| Deligne 定理 | $\operatorname{Tr}(\mathrm{Frob}_p)=a_p$，$\det=\chi(p)p^{k-1}$ | 把模形式翻译成 2 维 $\ell$-进表示 | 同余理论、Ramanujan 界 |
| Euler 系统 | $\operatorname{Cor}_{K_{np}/K_n}(c_{np})=P_p(\mathrm{Frob}_p^{-1})c_n$ | 把 $L$-值转化为 Selmer 群上界 | BSD、Bloch–Kato、Alpöge 定理 C |

---

## 自检问题

**1.** 设 $G = \langle \sigma \rangle$ 是 $n$ 阶循环群，$M$ 是一个 $G$-模。记范数算子 $N = 1 + \sigma + \cdots + \sigma^{n-1}$。直接利用 $H^1(G, M) = Z^1/B^1$ 证明同构：

$$H^1(G, M) \cong \frac{\ker(N\colon M\to M)}{(\sigma - 1)M}.$$

<details markdown="1"><summary>点击显示答案</summary>

定义一个映射 $\Phi\colon Z^1(G, M) \to M$，把每个 1-上循环 $f$ 映到它在生成元上的值 $f(\sigma)$。

**第一步：证明 $\operatorname{im}(\Phi) \subseteq \ker(N)$**。由上循环律 $f(\sigma\tau) = f(\sigma) + \sigma f(\tau)$ 对 $k$ 归纳可得

$$f(\sigma^k) = (1 + \sigma + \cdots + \sigma^{k-1}) f(\sigma).$$

取 $k = n$，因 $\sigma^n = 1$ 且上循环总满足 $f(1) = f(1\cdot 1) = f(1) + f(1) \implies f(1) = 0$，于是 $N(f(\sigma)) = f(\sigma^n) = f(1) = 0$。

**第二步：证明 $\Phi$ 满射到 $\ker(N)$**。任取 $m \in \ker(N)$，按 $f(\sigma^k) := (1 + \sigma + \cdots + \sigma^{k-1})m$ 定义映射。因 $Nm = 0$，对任意 $k$ 加 $n$ 不改变右侧值，故 $f$ 在 $G = \mathbb{Z}/n\mathbb{Z}$ 上良定。直接检验上循环律：

$$f(\sigma^j) + \sigma^j f(\sigma^k) = \sum_{r=0}^{j-1}\sigma^r m + \sum_{s=0}^{k-1}\sigma^{j+s} m = \sum_{r=0}^{j+k-1}\sigma^r m = f(\sigma^{j+k}).$$

因此 $f \in Z^1(G, M)$ 且 $\Phi(f) = m$。

**第三步：证明 $\Phi$ 单射且 $\Phi(B^1(G,M)) = (\sigma - 1)M$**。若 $f(\sigma) = 0$，则对所有 $k$ 有 $f(\sigma^k) = 0$，故 $\Phi$ 单射。对于 1-上边缘 $f_m(\tau) = (\tau - 1)m$，有 $\Phi(f_m) = (\sigma - 1)m$，恰好跑遍 $(\sigma - 1)M$。由群同构基本定理即得 $H^1(G,M) = Z^1/B^1 \cong \ker(N)/(\sigma - 1)M$。$\square$

</details>

**2.** 在 $K = \mathbb{Q}$ 上取 $n = 3$。利用 Kummer 理论证明 $H^1(G_{\mathbb{Q}}, \mu_3) \cong \mathbb{Q}^\times / (\mathbb{Q}^\times)^3$，并明确说明为什么此时 $G_{\mathbb{Q}}$ 在 $\mu_3$ 上**不是**平凡作用，从而 $H^1(G_{\mathbb{Q}}, \mu_3) \ne \operatorname{Hom}_{\mathrm{cont}}(G_{\mathbb{Q}}, \mu_3)$。

<details markdown="1"><summary>点击显示答案</summary>

考虑 $\overline{\mathbb{Q}}^\times$ 上的立方映射 $x \mapsto x^3$。由于 $\operatorname{char}(\mathbb{Q}) = 0$，对任意 $a \in \overline{\mathbb{Q}}^\times$，多项式 $X^3 - a$ 有三个互异复根，故立方映射是满射，核为 $\mu_3 = \{1, \omega, \omega^2\}$（其中 $\omega = e^{2\pi i/3}$）。因此有 $G_{\mathbb{Q}}$-模短正合列

$$1 \longrightarrow \mu_3 \longrightarrow \overline{\mathbb{Q}}^\times \xrightarrow{\;x\mapsto x^3\;} \overline{\mathbb{Q}}^\times \longrightarrow 1.$$

取长正合列开头：

$$1 \longrightarrow \mu_3(\mathbb{Q}) \longrightarrow \mathbb{Q}^\times \xrightarrow{\;x\mapsto x^3\;} \mathbb{Q}^\times \xrightarrow{\;\delta\;} H^1(G_{\mathbb{Q}}, \mu_3) \longrightarrow H^1(G_{\mathbb{Q}}, \overline{\mathbb{Q}}^\times).$$

注意到 $\mu_3(\mathbb{Q}) = \{1\}$（因为 $\omega \notin \mathbb{Q}$），且由 Hilbert 90 定理 $H^1(G_{\mathbb{Q}}, \overline{\mathbb{Q}}^\times) = 1$。因此 $\delta$ 诱导同构 $\mathbb{Q}^\times/(\mathbb{Q}^\times)^3 \xrightarrow{\sim} H^1(G_{\mathbb{Q}}, \mu_3)$。

**非平凡作用与对比**：复共轭 $c \in G_{\mathbb{Q}}$ 满足 $c(\omega) = \bar\omega = \omega^2 = \omega^{-1} \ne \omega$，故 $G_{\mathbb{Q}}$ 在 $\mu_3$ 上非平凡作用。具体取 $a = 2 \in \mathbb{Q}^\times$ 及其根 $\alpha = \sqrt[3]{2}$，对应的 1-上循环是 $f(\sigma) = \sigma(\alpha)/\alpha$。它满足 $f(c) = 1$，而对满足 $\tau(\alpha) = \omega\alpha$ 的 $\tau \in \operatorname{Gal}(\mathbb{Q}(\omega,\sqrt[3]{2})/\mathbb{Q}(\omega))$ 有 $f(\tau) = \omega$。检验是否为普通同态：因 $c\tau c^{-1} = \tau^{-1}$，若 $f$ 是群同态且值为阿贝尔群 $\mu_3$，必有 $f(\tau) = f(c\tau c^{-1}) = f(\tau^{-1}) = f(\tau)^{-1} = \omega^2$，与 $f(\tau)=\omega$ 矛盾！真实满足的是交叉同态律 $f(c\tau) = f(c)\cdot c(f(\tau)) = 1\cdot \omega^2 = f(\tau^{-1})\cdot \tau^{-1}(1) = f(\tau^{-1}c)$。$\square$

</details>

**3.** 设在局部线性模型中，全局空间为 $V = \mathbb{Z}/125\mathbb{Z} \oplus \mathbb{Z}/25\mathbb{Z}$，两条局部约束映射 $\Phi\colon V \to \mathbb{Z}/125\mathbb{Z} \oplus \mathbb{Z}/25\mathbb{Z}$ 定义为 $\Phi(x, y) = (5x + 5y,\; 5y)$。精确计算 $\operatorname{Sel} = \ker(\Phi)$ 的同构型与模长 $\operatorname{length}_{\mathbb{Z}_5}(\operatorname{Sel})$（注意不要混淆模 $5$ 的秩）。

<details markdown="1"><summary>点击显示答案</summary>

条件 $\Phi(x,y) = (0,0)$ 等价于两条同余方程：

$$5x + 5y \equiv 0 \pmod{125}, \qquad 5y \equiv 0 \pmod{25}.$$

注意 $y \in \mathbb{Z}/25\mathbb{Z}$，第二条方程 $5y \equiv 0 \pmod{25}$ 等价于 $y \equiv 0 \pmod{5}$，因此可写 $y = 5k$（其中 $k \in \mathbb{Z}/5\mathbb{Z}$ 恰好跑遍 $5$ 个不同值）。

再代入第一条方程：注意 $5y = 25k$ 在 $\mathbb{Z}/125\mathbb{Z}$ 中**良定**（因为 $y$ 改变 $25$ 时，$5y$ 改变 $125 \equiv 0 \pmod{125}$）。方程变成

$$5x + 25k \equiv 0 \pmod{125} \iff x + 5k \equiv 0 \pmod{25}.$$

写成一般解：$x = -5k + 25m$，其中 $k \in \{0,1,2,3,4\}$、$m \in \{0,1,2,3,4\}$！由于 $x \in \mathbb{Z}/125\mathbb{Z}$ 且 $y = 5k \in \mathbb{Z}/25\mathbb{Z}$：

- 任意 $(k, m)$ 确定唯一的解 $(x, y) = (-5k + 25m \bmod 125,\; 5k \bmod 25)$；
- $(k, m) = (1, 0)$ 给出元素 $(-5, 5)$，检验其阶：$5(-5, 5) = (-25, 25) \equiv (-25, 0) \ne (0,0)$，而 $25(-5,5) = (-125, 125) \equiv (0,0)$，因此它的阶恰好是 **$25$**！
- 总解数恰为 $5 \times 5 = 25$。

因此 $\operatorname{Sel} = \ker(\Phi) \cong \mathbb{Z}/25\mathbb{Z}$ 是 25 阶循环群，其模长为

$$\operatorname{length}_{\mathbb{Z}_5}(\operatorname{Sel}) = \log_5(25) = 2.$$

（对比：若只模 $5$ 约化，$\bar\Phi = 0$，误以为有 2 维空间，实则结构是一个阶 25 的循环模。）$\square$

</details>

**4.** 设 $f \in S_k(\Gamma_1(N), \chi)$ 是规范化新形式。利用 Deligne 定理写出 $p \nmid N\ell$ 处 $\rho_{f,\lambda}(\mathrm{Frob}_p)$ 的特征多项式，并解释为什么该多项式与 Artin $L$-函数中的局部欧拉因子 $L_p(s,\rho) = \det(I - \rho(\mathrm{Frob}_p)p^{-s})^{-1}$ 结合后，正好还原出 Hecke $L$-函数 $L(s,f)$ 的第 $p$ 个局部因子；再以 $f = \Delta$（$k=12$）在 $p=2$ 处代入检验。

<details markdown="1"><summary>点击显示答案</summary>

由 Deligne 定理，对于 $p \nmid N\ell$，$\rho_{f,\lambda}$ 在 $p$ 处未分歧，且 $\operatorname{Tr}(\rho_{f,\lambda}(\mathrm{Frob}_p)) = a_p$、$\det(\rho_{f,\lambda}(\mathrm{Frob}_p)) = \chi(p)p^{k-1}$。对于任意 $2\times 2$ 矩阵 $A$，有恒等式

$$\det(I - A X) = 1 - \operatorname{Tr}(A)\,X + \det(A)\,X^2.$$

代入 $A = \rho_{f,\lambda}(\mathrm{Frob}_p)$ 与 $X = p^{-s}$，得到局部欧拉因子：

$$L_p(s, \rho_{f,\lambda}) = \det\!\big(I - \rho_{f,\lambda}(\mathrm{Frob}_p)p^{-s}\big)^{-1} = \big(1 - a_p p^{-s} + \chi(p)p^{k-1-2s}\big)^{-1}.$$

这与[第 7 章](./07-modular-forms-and-modularity.md)中由 Hecke 算子递推 $a_{p^{r+1}} = a_p a_{p^r} - \chi(p)p^{k-1} a_{p^{r-1}}$ 导出的 Hecke $L$-函数局部因子完全一致！

**在 $f = \Delta$、$p=2$ 处检验**：权 $k=12$、水平 $N=1$、特征 $\chi=1$，且[第 7 章](./07-modular-forms-and-modularity.md)算过 $\tau(2) = -24$。代入得特征多项式为

$$X^2 + 24X + 2^{11} = X^2 + 24X + 2048.$$

判别式为 $24^2 - 4\times 2048 = 576 - 8192 = -7616 \lt 0$，因此两个特征根是一对共轭复数 $\alpha_2, \bar\alpha_2$，其模平方为 $\lvert\alpha_2\rvert^2 = 2^{11}$，即 $\lvert\alpha_2\rvert = 2^{11/2}$！这也直接验证了 Ramanujan 界 $\lvert\tau(2)\rvert = 24 \le 2\cdot 2^{11/2} = 64\sqrt{2} \approx 90.51$。$\square$

</details>

**5.** 设 $p$ 是奇素数，$n$ 与 $p$ 互素，$\zeta_n, \zeta_p$ 分别是本原 $n$ 次、$p$ 次单位根。请通过展开多项式 $X^p - 1 = \prod_{j=0}^{p-1}(X - \zeta_p^j)$ 完整推导分圆单位的范数关系

$$N_{\mathbb{Q}(\zeta_{np})/\mathbb{Q}(\zeta_n)}(1 - \zeta_{np}) = (1 - \zeta_n^p)(1 - \zeta_n)^{-1},$$

并说明等式右侧如何体现 Euler 系统范数公式里的局部因子 $(1 - \mathrm{Frob}_p^{-1})$。

<details markdown="1"><summary>点击显示答案</summary>

因 $\gcd(n, p) = 1$，有 $\mathbb{Q}(\zeta_{np}) = \mathbb{Q}(\zeta_n, \zeta_p)$，且伽罗瓦群 $\operatorname{Gal}(\mathbb{Q}(\zeta_{np})/\mathbb{Q}(\zeta_n)) \cong (\mathbb{Z}/p\mathbb{Z})^\times$ 保持 $\zeta_n$ 不变，把本原 $p$ 次单位根 $\zeta_p$ 映遍所有非平凡 $p$ 次单位根 $\zeta_p^j$（$1 \le j \le p-1$）。不妨选本原 $np$ 次单位根 $\zeta_{np} = \zeta_n \zeta_p$（注意任一 $\zeta_{np}$ 都可写成此形式，因为 $1 \equiv u p + v n \pmod{np}$ 给出 $\zeta_{np} = \zeta_{np}^{up}\zeta_{np}^{vn}$）。

于是范数展开为

$$N_{\mathbb{Q}(\zeta_{np})/\mathbb{Q}(\zeta_n)}(1 - \zeta_n \zeta_p) = \prod_{j=1}^{p-1} (1 - \zeta_n \zeta_p^j) = \frac{\prod_{j=0}^{p-1}(1 - \zeta_n \zeta_p^j)}{1 - \zeta_n}.$$

在多项式恒等式 $X^p - 1 = \prod_{j=0}^{p-1}(X - \zeta_p^j)$ 中代入 $X = \zeta_n^{-1}$，两边同乘 $\zeta_n^p$（把 $\zeta_n$ 分配到 $p$ 个括号中）：

$$\prod_{j=0}^{p-1}(1 - \zeta_n \zeta_p^j) = \prod_{j=0}^{p-1}\big(\zeta_n(\zeta_n^{-1} - \zeta_p^j)\big) = \zeta_n^p(\zeta_n^{-p} - 1) = 1 - \zeta_n^p.$$

代回分式立刻得

$$N_{\mathbb{Q}(\zeta_{np})/\mathbb{Q}(\zeta_n)}(1 - \zeta_{np}) = \frac{1 - \zeta_n^p}{1 - \zeta_n}.$$

（注：若 $n=1$ 需另行处理，上式对 $n \gt 1$ 保证分母 $1-\zeta_n \ne 0$。）

**如何体现 $(1 - \mathrm{Frob}_p^{-1})$**：按通常记号，在 $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q})$ 中 $\mathrm{Frob}_p(\zeta_n) = \zeta_n^p$，因此分子 $1 - \zeta_n^p = \mathrm{Frob}_p(1 - \zeta_n)$。写成加法群作用记号时，右侧是 $(\mathrm{Frob}_p - 1)\cdot c_n$；如果把上同调类的编号约定为 $c'_n := \mathrm{Frob}_p^{-1}(c_n)$，或使用**几何 Frobenius** $\mathrm{Frob}_p^{\mathrm{geom}} = (\mathrm{Frob}_p^{\mathrm{arith}})^{-1}$（即 $\mathrm{Frob}_p^{\mathrm{geom}}(\zeta_n) = \zeta_n^{p^{-1}}$），或者把 $c_n$ 与反演兼容地重新标准化（如在 Rubin 的表述里，取 $c_n = (1 - \zeta_n)$ 且用 $\mathrm{Frob}_p$ 作用在 $\zeta_n \mapsto \zeta_n^p$ 上），就会严格写出范数公式 $\operatorname{Cor}(c_{np}) = (1 - \mathrm{Frob}_p^{-1})c_n$（注意在 $T = \mathbb{Z}_\ell(1)$ 情形，几何 Frobenius 在 $T^*(1) = \mathbb{Z}_\ell$ 上作用为 $1$，所以 $P_p(X) = 1 - X$，代入 $X = \mathrm{Frob}_p^{-1}$ 正好给出局部因子 $1 - \mathrm{Frob}_p^{-1}$ 的逆向/正向配对）。无论符号约定如何，其本质是完全一致的：**分圆单位的范数恰好被 $p$ 处的局部 Euler 多项式 $P_p(\mathrm{Frob}_p^{\pm 1})$ 整除！** $\square$

</details>

## 参考

- J. Neukirch, A. Schmidt, K. Wingberg, *Cohomology of Number Fields*, 2nd ed., Springer (2008), Ch. I–II & VIII（群上同调、局部/全局对偶、Selmer 群）.
- K. Rubin, *Euler Systems*, Annals of Mathematics Studies 147, Princeton University Press (2000), Ch. I–III（Euler 系统、Kolyvagin 导数、Selmer 群上界）.
- J.-P. Serre, *Galois Cohomology*, Springer (1997), Ch. I–II（Hilbert 90、Kummer 理论、连续上同调）.
- F. Diamond & J. Shurman, *A First Course in Modular Forms*, Springer (2005), Ch. 9（Deligne 定理与 2 维 $\ell$-进 Galois 表示）.
- K. Buzzard, *Modularity of Galois representations*（以及 R. Taylor, *Galois representations*, Ann. Fac. Sci. Toulouse 2004）.
- 本仓库相关章节：[第 5 章 伽罗瓦表示与 Artin $L$-函数](./05-galois-representations-artin-l-functions.md)、[第 6 章 $p$-进数、阿德勒与 Tate 论文](./06-p-adic-numbers-adeles-tate-thesis.md)、[第 7 章 模形式、Hecke 算子与椭圆曲线的模性](./07-modular-forms-and-modularity.md)、[代数几何第 6 章 Weil 上同调与平展上同调](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)。
