# 域扩张与代数数

> **路线图位置**：抽象代数 · 第 3 章（第一部分：群、环、域）
> **前置知识**：[交换环、理想与素理想](./02-rings-ideals-primes.md)（多项式环 $k[x]$ 为 PID、极大理想与商域）、线性代数（基、维数）
> **学习目标**：掌握域的特征与素域；熟练运用塔律计算扩张次数；理解极小多项式与单扩张 $K(\alpha) \cong K[x]/(f)$；掌握分裂域、可分性（导数判据）与正规扩张；熟悉代数数域 $\mathbb{Q}(\sqrt{d})$、分圆域 $\mathbb{Q}(\zeta_n)$ 及代数闭包 $\overline{\mathbb{Q}}$。

---

## 1. 一句话总结

**域扩张是用线性代数衡量"为了解出某个多项式方程，我们需要把数域扩大多少倍"的语言；它把多步求根过程拆解成一串单扩张的塔，并最终通向装下一切代数数的 $\overline{\mathbb{Q}}$。**

---

## 2. 域的特征与素域

任意一个域 $F$ 都自带一个唯一的从整数环 $\mathbb{Z}$ 出发的环同态

$$
\iota\colon \mathbb{Z} \to F, \qquad n \mapsto n \cdot 1_F = \underbrace{1_F + \cdots + 1_F}_{n \text{ 个}} \quad (n \gt 0).
$$

因为 $F$ 是域（整环），$\operatorname{im} \iota \cong \mathbb{Z}/\ker \iota$ 必须是整环，所以 $\ker \iota$ 是 $\mathbb{Z}$ 的素理想！而 $\mathbb{Z}$ 的素理想只有两种：$(0)$ 和 $(p)$（$p$ 为素数）。

**定义（特征与素域）**

- 若 $\ker \iota = (0)$，称 $F$ 的**特征**（characteristic）为 $0$，记作 $\operatorname{char}(F) = 0$。此时 $\mathbb{Z} \hookrightarrow F$，进一步把非零整数取逆元就嵌入了有理数域 $\mathbb{Q} \subseteq F$，称为 $F$ 的**素域**（prime subfield，即 $F$ 的最小子域）。
- 若 $\ker \iota = (p)$（$p$ 为素数），称 $F$ 的特征为 $p$，记作 $\operatorname{char}(F) = p$。此时 $\operatorname{im} \iota \cong \mathbb{Z}/p\mathbb{Z} = \mathbb{F}_p \subseteq F$ 成为 $F$ 的**素域**。

于是，**任何域都包含 $\mathbb{Q}$ 或某个 $\mathbb{F}_p$ 作为地基**，就像每栋大楼都建在两种标准地基之一上。在特征 $p$ 的域中，有一个改变直觉的恒等式（"新生之梦" Freshman's Dream）：

$$
(a + b)^p = a^p + \sum_{k=1}^{p-1} \binom{p}{k} a^{p-k} b^k + b^p = a^p + b^p,
$$

因为当 $1 \le k \le p - 1$ 时，$p$ 整除分子 $p!$ 却不整除分母 $k!(p-k)!$，故 $p \mid \binom{p}{k}$，中间所有项在特征 $p$ 下全等于 $0$！

---

## 3. 域扩张、次数与塔律

如果域 $K$ 是域 $L$ 的子域，我们称 $L/K$（读作"$L$ 在 $K$ 上"）是一个**域扩张**（field extension）。注意这里的斜杠不是作商！

关键视角：**$L$ 天然是 $K$ 上的一个向量空间**（向量加法就是 $L$ 的加法，标量乘法就是 $K$ 中元素左乘 $L$ 中元素）。这个向量空间的维数称为域扩张 $L/K$ 的**次数**（degree），记作

$$
[L \colon K] = \dim_K L.
$$

若 $[L \colon K] \lt \infty$，称 $L/K$ 为**有限扩张**；否则称为无限扩张。例如 $[\mathbb{C} \colon \mathbb{R}] = 2$（基为 $\{1, i\}$），而 $[\mathbb{R} \colon \mathbb{Q}] = \infty$（因为 $\mathbb{Q}$ 可数、$\mathbb{R}$ 不可数，有限维 $\mathbb{Q}$-向量空间必可数）。

**定理（塔律 / Tower Law）**　设 $K \subseteq L \subseteq M$ 是一串域扩张（称为域塔），则

$$
\boxed{\;[M \colon K] = [M \colon L]\,[L \colon K].\;}
$$

（若左侧为有限，则右侧两因子都有限且相等；反之若右侧都有限，则左侧有限且相等。）

**证明**　设 $[L \colon K] = m$，$[M \colon L] = n$。取 $L/K$ 的一组基 $\{v_1, \dots, v_m\} \subseteq L$，以及 $M/L$ 的一组基 $\{w_1, \dots, w_n\} \subseteq M$。我们证明乘积集合

$$
\mathcal{B} = \{v_i w_j \colon 1 \le i \le m, \; 1 \le j \le n\}
$$

是 $M$ 作为 $K$-向量空间的一组基（共 $mn$ 个元素）。

1. **张成性**：任取 $x \in M$。因 $\{w_j\}$ 张成 $M/L$，存在 $\ell_1, \dots, \ell_n \in L$ 使 $x = \sum_{j=1}^n \ell_j w_j$。再因 $\{v_i\}$ 张成 $L/K$，每个 $\ell_j$ 可写成 $\ell_j = \sum_{i=1}^m c_{ij} v_i$（$c_{ij} \in K$）。代入得

$$
x = \sum_{j=1}^n \sum_{i=1}^m c_{ij} (v_i w_j),
$$

   故 $\mathcal{B}$ 张成 $M/K$。
2. **线性无关性**：设 $\sum_{i,j} c_{ij} v_i w_j = 0$，其中 $c_{ij} \in K$。重新分组为

$$
\sum_{j=1}^n \left(\sum_{i=1}^m c_{ij} v_i\right) w_j = 0.
$$

   括号里的元素都在 $L$ 中。由 $\{w_j\}$ 在 $L$ 上线性无关，得对每个 $j$ 都有 $\sum_{i=1}^m c_{ij} v_i = 0$。再由 $\{v_i\}$ 在 $K$ 上线性无关，得对所有 $i, j$ 都有 $c_{ij} = 0$！

因此 $\mathcal{B}$ 是 $M/K$ 的基，故 $[M \colon K] = mn = [M \colon L][L \colon K]$。 $\square$

（如果 $[M \colon L]$ 或 $[L \colon K]$ 为无限，对应的线性无关集合也无限，故 $[M \colon K]$ 也为无限。）

塔律的威力立竿见影：例如 $[\mathbb{Q}(\sqrt{2}, \sqrt{3}) \colon \mathbb{Q}] = [\mathbb{Q}(\sqrt{2}, \sqrt{3}) \colon \mathbb{Q}(\sqrt{2})][\mathbb{Q}(\sqrt{2}) \colon \mathbb{Q}] = 2 \times 2 = 4$；又例如用尺规作图能得到的点坐标必然落在某个 $2^r$ 次扩张里，而 $\sqrt[3]{2}$ 所在扩张次数为 $3 \nmid 2^r$，一招就毙掉了"倍立方体"难题！

---

## 4. 代数元、极小多项式与单扩张

设 $L/K$ 是域扩张，$\alpha \in L$。用 $K(\alpha)$ 表示 $L$ 中包含 $K$ 与 $\alpha$ 的最小子域（称为由 $\alpha$ 生成的**单扩张**），而 $K[\alpha] = \{f(\alpha) \colon f \in K[x]\}$ 表示包含 $K$ 与 $\alpha$ 的最小子环。

**定义（代数元与超越元）**　若存在非零多项式 $f(x) \in K[x]$ 使 $f(\alpha) = 0$，称 $\alpha$ 在 $K$ 上是**代数的**（algebraic）；否则称 $\alpha$ 在 $K$ 上是**超越的**（transcendental）。例如 $\sqrt{2}, i, \sqrt[3]{5}$ 在 $\mathbb{Q}$ 上是代数的，而 $\pi$ 和 $e$ 在 $\mathbb{Q}$ 上是超越的（Lindemann / Hermite 定理）。

考虑赋值环同态

$$
\mathrm{ev}_\alpha\colon K[x] \to L, \qquad f(x) \mapsto f(\alpha),
$$

其像正是 $K[\alpha]$。由于 $K[x]$ 是 PID，核 $\ker(\mathrm{ev}_\alpha)$ 必由某个多项式生成：

- 若 $\alpha$ 超越，则 $\ker(\mathrm{ev}_\alpha) = (0)$，从而 $K[\alpha] \cong K[x]$，$K(\alpha) \cong K(x)$（有理函数域），$[K(\alpha) \colon K] = \infty$。
- 若 $\alpha$ 代数，则 $\ker(\mathrm{ev}_\alpha) \ne (0)$，存在唯一**首一**（最高次项系数为 $1$）多项式 $m_{\alpha, K}(x) \in K[x]$ 生成 $\ker(\mathrm{ev}_\alpha)$，称为 $\alpha$ 在 $K$ 上的**极小多项式**（minimal polynomial）。

**定理（极小多项式与单扩张结构）**　设 $\alpha \in L$ 在 $K$ 上代数，极小多项式为 $m(x) = m_{\alpha, K}(x)$，次数为 $d = \deg m$。则：

1. $m(x)$ 是 $K[x]$ 中满足 $m(\alpha) = 0$ 的**次数最低**的首一多项式，且整除一切满足 $f(\alpha) = 0$ 的 $f \in K[x]$；
2. $m(x)$ 在 $K[x]$ 中**不可约**；
3. $K[\alpha]$ 本身已经是域，因而 $K(\alpha) = K[\alpha]$，且有域同构

$$
\boxed{\;K(\alpha) \;\cong\; K[x] / (m(x)).\;}
$$

4. $[K(\alpha) \colon K] = d = \deg m$，且 $\{1, \alpha, \alpha^2, \dots, \alpha^{d-1}\}$ 是 $K(\alpha)/K$ 的一组基。

**证明**　(1) 因为 $\ker(\mathrm{ev}_\alpha) = (m(x))$，任何 $f$ 满足 $f(\alpha)=0 \iff f \in (m) \iff m \mid f$，故非零 $f$ 必有 $\deg f \ge \deg m$。

(2) $K[\alpha] = \operatorname{im}(\mathrm{ev}_\alpha)$ 是域 $L$ 的子环，故为整环。由第一同构定理 $K[x]/(m) \cong K[\alpha]$ 是整环，所以 $(m)$ 是 $K[x]$ 的素理想，即 $m$ 在 $K[x]$ 中不可约。

(3) 因为 $K[x]$ 是 PID，不可约多项式生成极大理想（上一章已证），故 $K[x]/(m)$ 是**域**！从而 $K[\alpha]$ 是 $L$ 中包含 $K$ 与 $\alpha$ 的子域，必有 $K(\alpha) = K[\alpha] \cong K[x]/(m)$。

(4) 任意 $f \in K[x]$ 用带余除法写成 $f = qm + r$（$\deg r \lt d$），故在 $K[x]/(m)$ 中每个元素都能唯一地写成 $c_0 + c_1 \bar{x} + \cdots + c_{d-1} \bar{x}^{d-1}$（唯一性：若差为 $0$，则 $m$ 整除一个次数 $\lt d$ 的多项式，必为 $0$）。映射 $\bar{x} \mapsto \alpha$ 即知 $\{1, \alpha, \dots, \alpha^{d-1}\}$ 是基，故 $[K(\alpha) \colon K] = d$。 $\square$

**反过来也能"无中生有"造根（Kronecker 定理）**：给定域 $K$ 上**任意**不可约多项式 $f(x) \in K[x]$，只需直接作商域 $L = K[x]/(f(x))$！其中 $K$ 通过常数多项式嵌入 $L$，而 $\alpha = \bar{x} \in L$ 恰好满足 $f(\alpha) = \overline{f(x)} = 0$！比如构造 $\mathbb{C} = \mathbb{R}[x]/(x^2+1)$，构造 $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2+1)$，全都靠这同一台机器。

> **推论（有限扩张必代数；代数元构成子域）**　若 $[L \colon K] = n \lt \infty$，任取 $\alpha \in L$，则 $n+1$ 个元素 $1, \alpha, \dots, \alpha^n$ 在 $K$ 上必线性相关，给出一个满足 $f(\alpha)=0$ 的非零多项式，故 $\alpha$ 代数（且 $\deg m_\alpha \mid n$）。反之，若 $\alpha, \beta \in L$ 在 $K$ 上代数，由塔律 $[K(\alpha, \beta) \colon K] = [K(\alpha)(\beta) \colon K(\alpha)][K(\alpha) \colon K] \le \deg m_\beta \cdot \deg m_\alpha \lt \infty$，故 $K(\alpha, \beta)/K$ 有限，其中的 $\alpha \pm \beta$、$\alpha\beta$、$\alpha/\beta$（$\beta \ne 0$）全在 $K$ 上代数！

---

## 5. 分裂域、可分扩张与正规扩张

解一个方程往往不止需要**一个**根，而是需要**全部**根。这引出通往伽罗瓦理论的三个核心概念。

### 5.1 分裂域

设 $f(x) \in K[x]$ 为非常数多项式。若在扩域 $L/K$ 中，$f(x)$ 能完全分解为一次因子之积

$$
f(x) = c (x - \alpha_1)(x - \alpha_2)\cdots(x - \alpha_n), \qquad c \in K^\times, \; \alpha_i \in L,
$$

且 $L = K(\alpha_1, \dots, \alpha_n)$（恰好由 $f$ 的全部根生成，不多也不少），则称 $L$ 是 $f(x)$ 在 $K$ 上的**分裂域**（splitting field）。

**存在性**：对 $\deg f$ 作归纳。若 $f$ 在 $K$ 上已全是一次因子，取 $L = K$。否则取 $f$ 的一个次数 $\ge 2$ 的不可约因子 $p(x)$，由 Kronecker 定理造出 $K_1 = K[x]/(p(x))$ 使 $f$ 在 $K_1$ 中至少多出一个根 $\alpha_1$，将 $f$ 除掉 $(x - \alpha_1)$ 后对低次商多项式归纳即可。还可以证明分裂域在 $K$-同构意义下**唯一**。

例子对比：
- $f(x) = x^3 - 2 \in \mathbb{Q}[x]$ 的三个复根是 $\sqrt[3]{2}, \; \omega\sqrt[3]{2}, \; \omega^2\sqrt[3]{2}$（其中 $\omega = e^{2\pi i/3}$）。$\mathbb{Q}(\sqrt[3]{2})$ 只含 1 个实根，**不是**分裂域；它的分裂域是 $\mathbb{Q}(\sqrt[3]{2}, \omega)$，次数为 $3 \times 2 = 6$！
- $g(x) = x^2 - 2 \in \mathbb{Q}[x]$ 的两根为 $\pm\sqrt{2}$，故 $\mathbb{Q}(\sqrt{2})$ 本身就是它的分裂域。

### 5.2 可分性：导数判重根

对多项式 $f(x) = \sum_{k=0}^n a_k x^k \in K[x]$，不依赖任何极限概念，直接定义**形式导数**（formal derivative）为 $f'(x) = \sum_{k=1}^n k a_k x^{k-1} \in K[x]$。它照样满足线性性与乘法法则 $(gh)' = g'h + gh'$。

**命题（重根判据）**　设 $f(x) \in K[x]$ 非常数，在其分裂域 $L$ 中有分解。则 $f$ 在 $L$ 中**无重根** $\iff \gcd(f, f') = 1$（在 $K[x]$ 中互素）。

**证明**　注意 $\gcd(f, f')$ 用欧几里得算法计算，不依赖扩域，故在 $K[x]$ 中与在 $L[x]$ 中完全相同！只需在 $L[x]$ 中验证：$f$ 在 $L$ 中有重根 $\alpha$ $\iff$ 可写 $f(x) = (x - \alpha)^2 g(x)$（若仅是单根，则 $f(x)=(x-\alpha)g(x)$ 且 $g(\alpha)\ne 0$）。求导得

$$
f'(x) = g(x) + (x - \alpha) g'(x),
$$

于是 $f'(\alpha) = g(\alpha)$。因此 $\alpha$ 是 $f$ 的重根 $\iff f(\alpha) = 0$ 且 $f'(\alpha) = 0 \iff (x-\alpha)$ 同时整除 $f$ 和 $f' \iff \gcd(f, f') \ne 1$。 $\square$

若不可约多项式 $f \in K[x]$ 无重根，称它为**可分的**（separable）。由于 $f$ 不可约，它与 $f'$ 的最大公因式只能是 $1$ 或 $f$；后者要求 $f' = 0$（因为 $\deg f' \lt \deg f$）！

- **特征 $0$ 时**：若 $f = \sum a_k x^k$ 非常数（某 $a_k \ne 0, k \ge 1$），则 $k a_k \ne 0$，故 $f' \ne 0$！因此**特征 $0$ 域上的一切不可约多项式自动可分**（无重根）。
- **特征 $p$ 时**：$f' = 0$ 确有可能！例如取域 $K = \mathbb{F}_p(t)$（有理函数域），$f(x) = x^p - t \in K[x]$ 不可约，但 $f'(x) = p x^{p-1} = 0$！在分裂域中 $x^p - t = (x - t^{1/p})^p$，只有一个 $p$ 重根（称为**不可分**多项式）。幸运的是，下一章的**有限域** $\mathbb{F}_{p^n}$ 虽然特征为 $p$，却也是完美的——每个不可约多项式都可分！

若代数扩张 $L/K$ 中每个元素的极小多项式都可分，称 $L/K$ 为**可分扩张**。

### 5.3 正规扩张

代数扩张 $L/K$ 称为**正规扩张**（normal extension），如果每个在 $L$ 中**至少有一个根**的不可约多项式 $f \in K[x]$，都在 $L$ 中**完全分裂**成一次因子之积。等价地，对**有限扩张**来说：

$$
L/K \text{ 正规} \iff L \text{ 是 } K[x] \text{ 中某个多项式的分裂域}.
$$

| 扩张 | 次数 $[L \colon K]$ | 可分？ | 正规？ | 简短理由 |
| :--- | :--- | :--- | :--- | :--- |
| $\mathbb{Q}(\sqrt{2}) / \mathbb{Q}$ | $2$ | 是 | 是 | $x^2 - 2$ 的分裂域 |
| $\mathbb{Q}(\sqrt[3]{2}) / \mathbb{Q}$ | $3$ | 是 | **否** | $x^3 - 2$ 有 1 实根，另 2 复根不在内 |
| $\mathbb{Q}(\sqrt[3]{2}, \omega) / \mathbb{Q}$ | $6$ | 是 | 是 | $x^3 - 2$ 的分裂域 |
| $\mathbb{F}_p(t^{1/p}) / \mathbb{F}_p(t)$ | $p$ | **否** | 是 | $x^p - t = (x - t^{1/p})^p$ 的分裂域 |

**既正规又可分**的代数扩张，就是第 5 章的主角——**伽罗瓦扩张**（Galois extension）！

---

## 6. 代数数域与代数闭包 $\overline{\mathbb{Q}}$

### 6.1 代数数域

$\mathbb{Q}$ 的任意有限扩张 $K/\mathbb{Q}$ 称为**代数数域**（algebraic number field，简称**数域**）。由于特征 $0$，数域自动可分；而且由本原元定理，每个数域其实都可以写成单扩张 $K = \mathbb{Q}(\alpha)$！两类最重要的例子：

**（1）二次域 $\mathbb{Q}(\sqrt{d})$**：其中 $d \ne 0, 1$ 是无平方因子整数。因 $x^2 - d$ 无有理根而不可约，$[\mathbb{Q}(\sqrt{d}) \colon \mathbb{Q}] = 2$，基为 $\{1, \sqrt{d}\}$。注意它在数论中的"整数环" $\mathcal{O}_K$ 有一个著名的小陷阱：当 $d \equiv 2, 3 \pmod 4$ 时 $\mathcal{O}_K = \mathbb{Z}[\sqrt{d}]$，但当 $d \equiv 1 \pmod 4$ 时 $\mathcal{O}_K = \mathbb{Z}\bigl[\tfrac{1+\sqrt{d}}{2}\bigr]$（因为 $\alpha = \tfrac{1+\sqrt{d}}{2}$ 满足首一整系数方程 $\alpha^2 - \alpha + \tfrac{1-d}{4} = 0$！）。详情见数论书 [数域、整数环与 Dedekind Zeta 函数](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)。

**（2）分圆域 $\mathbb{Q}(\zeta_n)$**：设 $\zeta_n = e^{2\pi i / n}$ 为本原 $n$ 次单位根。它是 $x^n - 1$ 的根，但真正的极小多项式是**第 $n$ 个分圆多项式**（cyclotomic polynomial）：

$$
\Phi_n(x) = \prod_{\substack{1 \le k \le n \\ \gcd(k,n)=1}} (x - \zeta_n^k) \in \mathbb{Z}[x], \qquad \deg \Phi_n = \varphi(n).
$$

因为每个 $n$ 次单位根按确切阶 $d \mid n$ 分类，有经典分解 $x^n - 1 = \prod_{d \mid n} \Phi_d(x)$，由此逐个算出前几个：

- $\Phi_1(x) = x - 1$；
- $\Phi_2(x) = x + 1$；
- $\Phi_3(x) = x^2 + x + 1$；
- $\Phi_4(x) = x^2 + 1$；
- $\Phi_5(x) = x^4 + x^3 + x^2 + x + 1$；
- $\Phi_6(x) = x^2 - x + 1$。

Gauss 证明了 $\Phi_n(x)$ 在 $\mathbb{Q}[x]$ 中总不可约，故 $[\mathbb{Q}(\zeta_n) \colon \mathbb{Q}] = \varphi(n)$！且所有 $n$ 次单位根都是 $\zeta_n$ 的幂，故 $\mathbb{Q}(\zeta_n)$ 自动是 $x^n - 1$ 的分裂域（正规 + 可分 = 伽罗瓦扩张）。

### 6.2 代数闭包 $\overline{\mathbb{Q}}$

若域 $\Omega$ 上每个非常数多项式都在 $\Omega$ 中有根（等价地，完全分解成一次因子），称 $\Omega$ 为**代数闭域**（algebraically closed）。最著名的例子是复数域 $\mathbb{C}$（代数基本定理）。如果 $\overline{K}/K$ 既是代数扩张又是代数闭域，称 $\overline{K}$ 是 $K$ 的**代数闭包**（algebraic closure）。

在 $\mathbb{C}$ 内部收集全部在 $\mathbb{Q}$ 上代数的复数：

$$
\boxed{\;\overline{\mathbb{Q}} = \{\alpha \in \mathbb{C} \colon \exists f \in \mathbb{Q}[x] \setminus \{0\}, \; f(\alpha) = 0\}.\;}
$$

1. **$\overline{\mathbb{Q}}$ 是域**：由第 4 节推论，任意两个代数数的和、差、积、商（除数非零）仍代数。
2. **$\overline{\mathbb{Q}}$ 代数闭**：设 $g(x) = \sum_{k=0}^n \alpha_k x^k \in \overline{\mathbb{Q}}[x]$ 非常数。由代数基本定理，它在 $\mathbb{C}$ 中有一个根 $\beta$。考虑有限扩张塔 $\mathbb{Q} \subseteq F = \mathbb{Q}(\alpha_0, \dots, \alpha_n) \subseteq F(\beta)$：每个 $\alpha_k$ 在 $\mathbb{Q}$ 上代数，故 $[F \colon \mathbb{Q}] \lt \infty$；$\beta$ 满足 $g(\beta) = 0$，故在 $F$ 上代数，$[F(\beta) \colon F] \lt \infty$。由**塔律** $[F(\beta) \colon \mathbb{Q}] \lt \infty$，故 $\beta$ 在 $\mathbb{Q}$ 上代数，即 $\beta \in \overline{\mathbb{Q}}$！
3. **$\overline{\mathbb{Q}}$ 是无限扩张但仍可数**：因为 $\mathbb{Q}[x]$ 可数，每个多项式只有有限个根，故 $\overline{\mathbb{Q}}$ 是可数集（远远小于不可数的 $\mathbb{C}$）；但对任意 $n$ 都有 $n$ 次不可约多项式如 $x^n - 2$（Eisenstein 判别法），故 $[\overline{\mathbb{Q}} \colon \mathbb{Q}] = \infty$。

在朗兰兹纲领与 *Post-Millennium Problem 1* 里，研究所有数域上的伽罗瓦对称性，最终被浓缩进**绝对伽罗瓦群** $G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$——它将在第 5 章正式现身。

---

## 7. 小结

- 任何域的特征只能是 $0$ 或素数 $p$，对应素域 $\mathbb{Q}$ 或 $\mathbb{F}_p$；特征 $p$ 下有 $(a+b)^p = a^p + b^p$。
- **塔律**：$[M \colon K] = [M \colon L][L \colon K]$。
- 代数元 $\alpha$ 有唯一首一不可约极小多项式 $m_{\alpha, K}(x)$，且 $K(\alpha) \cong K[x]/(m_{\alpha, K}(x))$，扩张次数等于 $\deg m_{\alpha, K}$。
- **分裂域**装下某多项式的全部根；形式导数判据 $\gcd(f, f') = 1 \iff$ 无重根；特征 $0$ 下一切代数扩张自动可分；**正规 + 可分 = 伽罗瓦扩张**。
- $\mathbb{Q}$ 的有限扩张称为代数数域（如 $\mathbb{Q}(\sqrt{d})$ 与分圆域 $\mathbb{Q}(\zeta_n)$），所有代数数构成 $\mathbb{Q}$ 的代数闭包 $\overline{\mathbb{Q}} \subsetneq \mathbb{C}$。

---

## 自检问题

**1.** 证明 $\mathbb{Q}(\sqrt{2}, \sqrt{3})$ 的次数为 $4$，并验证 $\alpha = \sqrt{2} + \sqrt{3}$ 满足 $\mathbb{Q}(\alpha) = \mathbb{Q}(\sqrt{2}, \sqrt{3})$，求出 $\alpha$ 在 $\mathbb{Q}$ 上的极小多项式。

<details markdown="1"><summary>点击显示答案</summary>

先看 $[\mathbb{Q}(\sqrt{2}) \colon \mathbb{Q}] = 2$（$\sqrt{2} \notin \mathbb{Q}$）。接着证明 $\sqrt{3} \notin \mathbb{Q}(\sqrt{2})$：反设 $\sqrt{3} = a + b\sqrt{2}$（$a,b \in \mathbb{Q}$），平方得 $3 = a^2 + 2b^2 + 2ab\sqrt{2}$。因 $\sqrt{2}$ 无理，必有 $ab = 0$。若 $b = 0$ 则 $\sqrt{3} = a \in \mathbb{Q}$（矛盾）；若 $a = 0$ 则 $2b^2 = 3 \implies \sqrt{6} = 2b \in \mathbb{Q}$（矛盾）。故 $x^2 - 3$ 在 $\mathbb{Q}(\sqrt{2})$ 上不可约，$[\mathbb{Q}(\sqrt{2}, \sqrt{3}) \colon \mathbb{Q}(\sqrt{2})] = 2$。由塔律 $[\mathbb{Q}(\sqrt{2}, \sqrt{3}) \colon \mathbb{Q}] = 2 \times 2 = 4$。

显然 $\alpha = \sqrt{2} + \sqrt{3} \in \mathbb{Q}(\sqrt{2}, \sqrt{3})$。反过来，注意到

$$
\frac{1}{\alpha} = \frac{1}{\sqrt{3} + \sqrt{2}} = \sqrt{3} - \sqrt{2} \in \mathbb{Q}(\alpha),
$$

于是 $\sqrt{3} = \tfrac{1}{2}(\alpha + \alpha^{-1}) \in \mathbb{Q}(\alpha)$，$\sqrt{2} = \tfrac{1}{2}(\alpha - \alpha^{-1}) \in \mathbb{Q}(\alpha)$。故 $\mathbb{Q}(\alpha) = \mathbb{Q}(\sqrt{2}, \sqrt{3})$！

由 $\alpha^2 = 5 + 2\sqrt{6}$ 得 $(\alpha^2 - 5)^2 = 24$，即 $\alpha^4 - 10\alpha^2 + 1 = 0$。这是首一的 $4$ 次多项式；而 $[\mathbb{Q}(\alpha) \colon \mathbb{Q}] = 4$ 说明极小多项式次数恰为 $4$。由唯一性，极小多项式正是 $x^4 - 10x^2 + 1$。

</details>

**2.** 求 $f(x) = x^4 - 2 \in \mathbb{Q}[x]$ 的分裂域 $L$，并计算扩张次数 $[L \colon \mathbb{Q}]$。

<details markdown="1"><summary>点击显示答案</summary>

设 $\alpha = \sqrt[4]{2} \gt 0$ 为正实四次方根，则 $f(x)$ 的四个复根为 $\alpha, \; i\alpha, \; -\alpha, \; -i\alpha$。因此分裂域为

$$
L = \mathbb{Q}(\alpha, i\alpha, -\alpha, -i\alpha) = \mathbb{Q}(\alpha, i).
$$

用塔律计算次数：
- $[\mathbb{Q}(\alpha) \colon \mathbb{Q}] = 4$，因为 $x^4 - 2$ 由 $p = 2$ 的 Eisenstein 判别法在 $\mathbb{Q}[x]$ 上不可约；
- 由于 $\mathbb{Q}(\alpha) \subseteq \mathbb{R}$ 而 $i \notin \mathbb{R}$，故 $i \notin \mathbb{Q}(\alpha)$，从而 $x^2 + 1$ 在 $\mathbb{Q}(\alpha)$ 上不可约，得 $[L \colon \mathbb{Q}(\alpha)] = [\mathbb{Q}(\alpha)(i) \colon \mathbb{Q}(\alpha)] = 2$。

由塔律得 $[L \colon \mathbb{Q}] = 2 \times 4 = 8$。

</details>

**3.** 设 $[L \colon K] = p$ 为素数。证明不存在严格位于 $K$ 与 $L$ 之间的中间域 $E$（即若 $K \subseteq E \subseteq L$，则 $E = K$ 或 $E = L$）。

<details markdown="1"><summary>点击显示答案</summary>

由塔律，$p = [L \colon K] = [L \colon E][E \colon K]$。因此 $[E \colon K]$ 是素数 $p$ 的正因数，只能取 $1$ 或 $p$：
- 若 $[E \colon K] = 1$，则作为 $K$-向量空间 $E$ 的维数为 $1$，且已包含 $1$-维子空间 $K$，故 $E = K$；
- 若 $[E \colon K] = p$，则 $[L \colon E] = 1$，同理 $E = L$。

因此不存在真中间域。例如 $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ 没有任何非平凡中间域。

</details>

**4.** 检验多项式 $f(x) = x^3 + x + 1$ 在 $\mathbb{F}_2$ 上是否不可约且可分；再检验 $g(x) = x^3 - 3x + 2$ 在 $\mathbb{Q}$ 上是否有重根，用形式导数判据计算 $\gcd(g, g')$。

<details markdown="1"><summary>点击显示答案</summary>

1. 对于 $f(x) = x^3 + x + 1 \in \mathbb{F}_2[x]$：次数为 $3$，可约必有一次因子（即 $\mathbb{F}_2$ 中有根）。代入 $f(0) = 1 \ne 0$，$f(1) = 1 + 1 + 1 = 1 \ne 0$，无根，故 $f$ 不可约。计算形式导数（注意特征 $2$ 下 $3 \equiv 1$）：$f'(x) = x^2 + 1 = (x+1)^2$。因 $f(1) = 1 \ne 0$，故 $\gcd(f, f') = 1$，$f$ 可分（事实上 $\mathbb{F}_2[x]/(x^3+x+1)$ 正是下一章的 $\mathbb{F}_8$）。

2. 对于 $g(x) = x^3 - 3x + 2 \in \mathbb{Q}[x]$：求导得 $g'(x) = 3x^2 - 3 = 3(x^2 - 1)$。做欧几里得除法：

$$
g(x) = \frac{1}{3}x \cdot g'(x) + (-2x + 2) = \frac{1}{3}x \cdot g'(x) - 2(x - 1).
$$

   再检 $g'(1) = 3(1-1) = 0$，故 $(x - 1) \mid g'(x)$，从而 $\gcd(g, g') = x - 1 \ne 1$。因此 $g$ 有重根 $x = 1$（验证：$g(x) = (x - 1)^2(x + 2)$）。

</details>

**5.** 设 $f(x) = \Phi_5(x) = x^4 + x^3 + x^2 + x + 1$，验证它在 $\mathbb{Q}[x]$ 上不可约（提示：作代换 $x = y + 1$ 后用 Eisenstein 判别法），并写出 $[\mathbb{Q}(\zeta_5) \colon \mathbb{Q}]$。

<details markdown="1"><summary>点击显示答案</summary>

注意到 $\Phi_5(x) = \frac{x^5 - 1}{x - 1}$。作可逆代换 $x = y + 1$（$\Phi_5(x)$ 不可约 $\iff \Phi_5(y+1)$ 不可约）：

$$
\Phi_5(y + 1) = \frac{(y + 1)^5 - 1}{y} = \frac{y^5 + 5y^4 + 10y^3 + 10y^2 + 5y}{y} = y^4 + 5y^3 + 10y^2 + 10y + 5.
$$

对素数 $p = 5$ 应用 Eisenstein 判别法：
- 首项系数 $1$ 不被 $5$ 整除；
- 其余系数 $5, 10, 10, 5$ 全部被 $5$ 整除；
- 常数项 $5$ 不被 $5^2 = 25$ 整除。

因此 $\Phi_5(y + 1)$ 在 $\mathbb{Q}[y]$ 上不可约，从而 $\Phi_5(x)$ 在 $\mathbb{Q}[x]$ 上不可约！因为 $\zeta_5$ 是 $\Phi_5(x)$ 的根且 $\Phi_5$ 首一不可约，故 $\Phi_5$ 是 $\zeta_5$ 的极小多项式，于是 $[\mathbb{Q}(\zeta_5) \colon \mathbb{Q}] = \deg \Phi_5 = 4 = \varphi(5)$。（同一招可证明对一切素数 $p$ 都有 $[\mathbb{Q}(\zeta_p) \colon \mathbb{Q}] = p - 1$。）

</details>

---

## 参考

- D. S. Dummit & R. M. Foote, *Abstract Algebra* (3rd ed.), §13.1–§13.6 (Field Extensions, Algebraic Extensions, Splitting Fields, Separable Extensions, Cyclotomic Polynomials).
- M. Artin, *Algebra* (2nd ed.), Chapter 15 (Fields).
- 下一章：[有限域与 Frobenius 自同构](./04-finite-fields.md)。
- 数论侧接口：[数域、整数环与 Dedekind Zeta 函数](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)。
