# Siegel 零点、Brauer–Siegel 定理与 Linnik 素数定理

> **路线图位置**：数论与自守形式 · 第二篇（解析数论与加性数论）· 第 16 章
> **前置知识**：[第 2s 章 经典素数定理](./02s-pnt-perron-zero-free-landau.md)、[第 3 章 Dirichlet 特征与 $L$-函数](./03-dirichlet-characters-and-l-functions.md)、[第 3s 章 Möbius 反演、二次互反律与二次扭转零密度](./03s-mobius-reciprocity-zero-density.md)、[第 4 章 代数数域与 Dedekind $\zeta$ 函数](./04-number-fields-and-dedekind-zeta.md)、[第 10 章 解析类数公式、Mordell–Weil 定理与 BSD 猜想](./10-elliptic-curves-bsd-conjecture.md)、[第 13 章 大筛法、Vaughan 恒等式与 Bombieri–Vinogradov 定理](./13-large-sieve-vaughan-bombieri-vinogradov.md)。
> **学习目标**：完整理解 Dirichlet $L(s,\chi)$ 一致无零点区域为何独独在**实本原特征**处漏出一个可能的“例外（Siegel）零点”；掌握 Landau 排斥定理的完整证明与 Siegel 定理（Estermann 精简版）的证明骨架，看清**非有效性（ineffectivity）**的逻辑根源并由此补全 **Siegel–Walfisz 定理**；串联虚二次域类数下界、一般数域 Brauer–Siegel 定理与 Goldfeld–Gross–Zagier 有效化突破；理解 Deuring–Heilbronn 排斥现象如何导出 Linnik 等差数列最小素数定理 $p(q,a)\ll q^L$。

---

## 1. 一句话总结

**如果不假定 GRH，解析数论头顶最阴森的一朵乌云就是假想的 Siegel 零点——某个实本原 Dirichlet 特征的 $L(s,\chi)$ 在 $s=1$ 左侧极其贴近 $1$ 的单实零点 $\beta_1$；本章证明这类“幽灵零点”极其稀少且相互排斥，用非有效的 Siegel 定理推出 Siegel–Walfisz 与 Brauer–Siegel 定理，又用“以毒攻毒”的 Deuring–Heilbronn 排斥现象征服 Linnik 最小素数定理。**

---

## 2. 一致无零点区域与例外零点的唯一性

在[第 2s 章](./02s-pnt-perron-zero-free-landau.md)中，我们用三角恒等式 $3 + 4\cos\theta + \cos 2\theta = 2(1+\cos\theta)^2 \ge 0$ 为 $\zeta(s)$ 推出了经典无零点区域 $\sigma \ge 1 - \frac{c}{\ln(\lvert t\rvert + 2)}$。把完全相同的技巧搬到模 $q$ Dirichlet 特征 $\chi$ 上，会立刻发生一次微妙的**复特征 vs 实特征**分叉。

### 2.1 三角不等式在复特征与实特征上的分叉

对任意非主特征 $\chi \bmod q$ 与 $\sigma \gt 1$，取对数实部：

$$-\mathrm{Re}\!\left[3\frac{\zeta'}{\zeta}(\sigma) + 4\frac{L'}{L}(\sigma+it, \chi) + \frac{L'}{L}(\sigma+2it, \chi^2)\right] = \sum_{n=1}^\infty \frac{\Lambda(n)}{n^\sigma} \big(3 + 4\cos(\alpha_n) + \cos(2\alpha_n)\big) \ge 0,$$

其中 $\alpha_n = \arg(\chi(n)) - t\ln n$。注意三个关键项在 $s=1$ 附近的行为：
- $-\frac{\zeta'}{\zeta}(\sigma) \le \frac{1}{\sigma - 1} + O(1)$（来自 $\zeta(s)$ 在 $s=1$ 的单极点）；
- 若 $\rho = \beta + i\gamma$ 是 $L(s,\chi)$ 的非平凡零点，则在 $\sigma + i\gamma$ 处 $-\mathrm{Re}\frac{L'}{L}(\sigma+i\gamma,\chi) \le -\frac{1}{\sigma - \beta} + O(\ln(q(\lvert\gamma\rvert+2)))$；
- **胜负手在第三项 $L(\sigma + 2it, \chi^2)$！**
  - **情形 A：$\chi$ 是复特征（$\chi^2 \ne \chi_0$）**。那么 $L(s, \chi^2)$ 在全平面**全纯无极点**！因此对一切 $t\in\mathbb{R}$ 都有 $-\mathrm{Re}\frac{L'}{L}(\sigma+2it,\chi^2) \le O(\ln(q(\lvert t\rvert+2)))$，毫无例外地得出标准无零点区域：

$$\beta \le 1 - \frac{c}{\ln\big(q(\lvert\gamma\rvert + 2)\big)}.$$

  - **情形 B：$\chi$ 是实特征（$\chi^2 = \chi_0$）**。那么 $L(s,\chi^2)$ 带有一个在 $s=1$ 处的单极点！当 $\lvert\gamma\rvert$ 远离 $0$ 时极点无碍；但当 $\gamma = 0$（即实轴上的零点 $\beta$）时，第三项也贡献一个 $+\frac{1}{\sigma - 1}$ 极点，方程变成：

$$\frac{3}{\sigma - 1} - \frac{4}{\sigma - \beta} + \frac{1}{\sigma - 1} + O(\ln q) \ge 0 \iff \frac{4}{\sigma - 1} \ge \frac{4}{\sigma - \beta} - O(\ln q),$$

**$3 + 1 = 4$ 恰好把 $4$ 抵消了！**

不过，如果实特征 $L(s,\chi)$ 在实轴靠近 $1$ 处有**两个**零点 $\beta_1, \beta_2$（或一个重零点），只需令 $t=0$ 直接观察 $-\frac{L'}{L}(\sigma,\chi) - \frac{\zeta'}{\zeta}(\sigma) = \sum \frac{\Lambda(n)}{n^\sigma}(1+\chi(n)) \ge 0$！左侧贡献：

$$\frac{1}{\sigma - 1} - \frac{1}{\sigma - \beta_1} - \frac{1}{\sigma - \beta_2} + O(\ln q) \ge 0.$$

这里 $1 - 2 = -1 \lt 0$，**不等号彻底赢回来了！** 由此得到**经典一致无零点区域定理（Page，1935）**：

存在绝对有效常数 $c_0 \gt 0$，使得对所有模 $q \ge 1$ 与所有 Dirichlet 特征 $\chi \bmod q$，函数 $L(s,\chi)$ 在区域

$$\sigma \ge 1 - \frac{c_0}{\ln\big(q(\lvert t\rvert + 2)\big)}$$

内至多只有一个零点；如果存在，它必是某个**实本原特征** $\chi_1 \bmod q_1$（$q_1 \mid q$）对应的**单实零点** $\beta_1$。这个假想中的幽灵零点就叫做 **Landau–Siegel 零点**（简称 **Siegel 零点**）。

### 2.2 Landau 排斥定理：两个 Siegel 零点不能共存

**定理（Landau，1918）**：存在绝对有效常数 $c_1 \gt 0$，使得如果 $\chi_1 \bmod q_1$ 与 $\chi_2 \bmod q_2$ 是两个**不同**的本原实 Dirichlet 特征，$L(s,\chi_1)$ 和 $L(s,\chi_2)$ 分别有实零点 $\beta_1, \beta_2$，则

$$\min(\beta_1, \beta_2) \le 1 - \frac{c_1}{\ln(q_1 q_2)}.$$

**完整证明**：构造二二次域 $K = \mathbb{Q}(\sqrt{D_1}, \sqrt{D_2})$（其中 $\chi_1, \chi_2$ 分别为两实/虚二次域的特征）的 Dedekind $\zeta$ 函数（[第 4 章](./04-number-fields-and-dedekind-zeta.md)）：

$$F(s) := \zeta(s)\, L(s, \chi_1)\, L(s, \chi_2)\, L(s, \chi_1\chi_2).$$

因为 $\chi_1 \ne \chi_2$ 且都是实特征，故 $\chi_1\chi_2$ 是非主特征（模 $q \le q_1 q_2$），因此 $F(s)$ 在全平面除 $s=1$ 处的**单极点**外处处全纯！更妙的是，对于每个素数 $p$，欧拉因子之积满足

$$\ln F(s) = \sum_{n=1}^\infty \frac{\Lambda(n)}{n^s \ln n} \big(1 + \chi_1(n)\big)\big(1 + \chi_2(n)\big),$$

其 Dirichlet 系数**处处非负**！（因为 $\chi_i(n) \in \{-1, 0, +1\} \implies 1 + \chi_i(n) \ge 0$！）

取对数导数负值，并代入实数 $\sigma \gt 1$：

$$0 \le -\frac{F'}{F}(\sigma) = -\frac{\zeta'}{\zeta}(\sigma) - \frac{L'}{L}(\sigma,\chi_1) - \frac{L'}{L}(\sigma,\chi_2) - \frac{L'}{L}(\sigma,\chi_1\chi_2).$$

由 Hadamard 乘积公式（[分析第 4 章](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)），极点 $s=1$ 贡献 $+\frac{1}{\sigma - 1}$，而 $\beta_1$ 与 $\beta_2$ 各自贡献 $-\frac{1}{\sigma - \beta_1}$ 与 $-\frac{1}{\sigma - \beta_2}$（其余非平凡零点因实部 $\lt \sigma$ 且共轭成对，实部贡献一律 $\le 0$，放心丢弃！）：

$$0 \le \frac{1}{\sigma - 1} - \frac{1}{\sigma - \beta_1} - \frac{1}{\sigma - \beta_2} + C\ln(q_1 q_2),$$

其中 $C \gt 0$ 为绝对有效常数。令 $\beta = \min(\beta_1, \beta_2)$，则 $\frac{1}{\sigma - \beta_1} + \frac{1}{\sigma - \beta_2} \ge \frac{2}{\sigma - \beta}$，不等式化为

$$\frac{2}{\sigma - \beta} - \frac{1}{\sigma - 1} \le C\ln(q_1 q_2).$$

取最优测试点 $\sigma = 1 + \frac{1}{2C\ln(q_1 q_2)}$（即令 $1/(\sigma - 1) = 2C\ln(q_1 q_2)$）：

$$\frac{2}{\sigma - \beta} \le 3C\ln(q_1 q_2) \implies \sigma - \beta \ge \frac{2}{3C\ln(q_1 q_2)}.$$

减去 $\sigma - 1 = \frac{1}{2C\ln(q_1 q_2)}$，立得

$$1 - \beta \ge \frac{1}{6C\ln(q_1 q_2)}.$$

证毕！

**震撼推论（Page 定理）**：在区间 $[1, Q]$ 内，至多只有**一个**“例外模” $q_1 \le Q$ 能拥有满足 $\beta_1 \gt 1 - \frac{c_1}{2\ln Q}$ 的 Siegel 零点！其他所有模 $q \le Q$（只要不是 $q_1$ 的倍数）全都享有完美无瑕的无零点区域。

---

## 3. Siegel 定理（1935）、非有效性之谜与 Siegel–Walfisz 定理

Landau 排斥定理已经把 Siegel 零点压到 $1 - \beta_1 \gg 1/\ln q$ 了——但对 **Siegel–Walfisz 定理**和**虚二次域类数问题**而言，$1/\ln q$ 还是不够强，我们需要 $1 - \beta_1 \gg_\varepsilon q^{-\varepsilon}$！

### 3.1 Siegel 定理（Estermann 精简版证明骨架）

**定理（C. L. Siegel，1935）**：对任意 $\varepsilon \gt 0$，存在仅依赖 $\varepsilon$ 的常数 $C(\varepsilon) \gt 0$，使得对任意模 $q$ 的实本原 Dirichlet 特征 $\chi$，

$$\boxed{\;L(1, \chi) \gt C(\varepsilon)\, q^{-\varepsilon}.\;}$$

结合中值定理 $L(1,\chi) = L(1,\chi) - L(\beta_1,\chi) = (1 - \beta_1) L'(\xi,\chi)$ 与平凡导数界 $\lvert L'(\xi,\chi)\rvert \ll (\ln q)^2$（$\xi \in [1 - 1/\ln q, 1]$），立即等价地给出 Siegel 零点排斥界：

$$1 - \beta_1 \gg_\varepsilon q^{-\varepsilon}.$$

**Estermann 精简版证明主干**（惊人地只需 15 行初等复分析！）：

1. **核心构造**：假设存在**两个**不同实本原特征 $\chi_1 \bmod q_1$ 与 $\chi_2 \bmod q_2$，构造与第 2.2 节完全相同的四重乘积

$$F(s) := \zeta(s)\, L(s, \chi_1)\, L(s, \chi_2)\, L(s, \chi_1\chi_2) = \sum_{n=1}^\infty a_n n^{-s}.$$

关键代数事实：因为 $F(s) = \zeta_K(s)$ 是某个四次域的 Dedekind $\zeta$ 函数，其 Dirichlet 系数满足 $a_n \ge 0$ 且 **$a_1 = 1$**！

2. **关键分叉（以是否出现 $\beta \in (1 - \varepsilon, 1)$ 分类）**：固定任意 $0 \lt \varepsilon \lt 1/2$。
   - **情形一**：对所有本原实特征 $\chi$，$L(s,\chi)$ 在实区间 $(1-\varepsilon, 1)$ 内都没有零点。那么 $L(1,\chi)$ 很容易直接证明 $\gg_\varepsilon q^{-\varepsilon}$！
   - **情形二**：至少存在**一个**本原实特征 $\chi_1 \bmod q_1$，使得 $L(s, \chi_1)$ 在区间 $(1 - \varepsilon, 1)$ 内有一个实零点 $\beta_1$！**（注意：此处我们完全不知道 $\chi_1$ 和 $q_1$ 具体是谁，只知道它存在！）**

3. **借助 $\chi_1$ 镇压一切更大的 $\chi_2$**：固定上述“神奇特征” $\chi_1$ 与其零点 $\beta_1 \in (1-\varepsilon, 1)$。现在任取另一个满足 $q_2 \gt q_1$ 的本原实特征 $\chi_2 \bmod q_2$，考虑 $F(s)$ 在 $s = \beta_1$ 处的值：因为 $L(\beta_1,\chi_1) = 0$，所以 **$F(\beta_1) = 0$**！

把 $F(s)$ 在点 $s_0 = 2$ 处作泰勒展开 $F(s) = \sum_{m=0}^\infty b_m (2-s)^m$，利用 $a_n \ge 0$ 与 $a_1 = 1$ 知道 $b_m = \frac{1}{m!}\sum_{n=1}^\infty a_n (\ln n)^m n^{-2} \ge 0$ 且 $b_0 \ge a_1 = 1$。更精确地，分离 $s=1$ 极点（留数为 $\lambda := L(1,\chi_1)L(1,\chi_2)L(1,\chi_1\chi_2)$），函数 $G(s) = F(s) - \frac{\lambda}{s-1}$ 在圆盘 $\lvert s - 2 \rvert \le 3/2$ 上全纯，且由凸界 $\lvert F(s)\rvert \ll (q_1 q_2)^{O(1)}$ 可用 Cauchy 估计控制高阶系数。于是对 $s = \beta_1 \in (1 - \varepsilon, 1)$：

$$0 = F(\beta_1) = \sum_{m=0}^\infty b_m (2-\beta_1)^m - \frac{\lambda}{1 - \beta_1} \cdot \text{(极点修正)} \implies \lambda \gg_{\chi_1, \beta_1} (1 - \beta_1)\cdot \text{正下界}\cdot (q_1 q_2)^{-A(1-\beta_1)}!$$

精准整理出经典 **Siegel 引理**：

$$\frac{1}{2} \le b_0 - \text{尾部} \le \frac{\lambda}{1 - \beta_1} + O\!\left((q_1 q_2)^{c(1-\beta_1)}\right) \implies \text{在 } q_2 \text{ 足够大时 } \lambda \gt \frac{1-\beta_1}{2}\,(q_1 q_2)^{-c(1-\beta_1)}!$$

由于 $1 - \beta_1 \lt \varepsilon$，再除以平凡上界 $L(1,\chi_1)L(1,\chi_1\chi_2) \ll (\ln(q_1 q_2))^2$，立即得到：

$$L(1, \chi_2) \gg_{\chi_1,\beta_1,\varepsilon} q_2^{-2c\varepsilon}!$$

把 $\varepsilon$ 换小即可任意逼近 $q_2^{-\varepsilon}$。对于有限个 $q_2 \le Q_0(\chi_1,\beta_1,\varepsilon)$，直接取它们中最小的 $L(1,\chi_2) q_2^{\varepsilon}$ 即可！

> **注记（非有效性之谜）**：看清上面证明里的那个“致命黑洞”了吗？常数 $C(\varepsilon)$ 依赖 $\chi_1, \beta_1$。可是 $\chi_1$ 的存在是通过**排中律（反证法）**假设“GRH 在实轴 $(1-\varepsilon, 1)$ 上不成立”凭空抓出来的！
> - 如果 GRH 为真（情形一），我们能写出显式常数；
> - 如果情形二成立，除非你真的找到了那个反例零点 $\beta_1$ 并测出 $1 - \beta_1$，否则你**永远无法算出 $C(\varepsilon)$ 的数值**！
>
> 这就是解析数论史上最著名的**非有效（ineffective）常数**：定理百分之百严格正确，但即使你给你一台无限算力的计算机，仅凭 Siegel 证明也给不出一个具体的 $C(1/4)$ 下界！

### 3.2 补全前置拼图：Siegel–Walfisz 定理

在[第 13 章](./13-large-sieve-vaughan-bombieri-vinogradov.md)（Bombieri–Vinogradov 证明）和[第 15 章](./15-exponential-sums-circle-method.md)（Vinogradov 三素数定理主弧）中，我们都用到了**Siegel–Walfisz 定理**：

**定理（Siegel–Walfisz，1936）**：对任意固定常数 $A \gt 0$，存在仅依赖 $A$ 的（非有效）常数 $c_A \gt 0$，使得对一切 $x \ge 2$、一切 $1 \le q \le (\ln x)^A$ 及一切 $\gcd(a,q)=1$，

$$\boxed{\;\psi(x; q, a) := \sum_{\substack{n \le x \\ n \equiv a \pmod q}} \Lambda(n) = \frac{x}{\varphi(q)} + O_A\!\left(x \exp\!\big(-c_A \sqrt{\ln x}\big)\right).\;}$$

**推导一行看透**：按[第 2s 章](./02s-pnt-perron-zero-free-landau.md)的围道移线法，误差项由最右边的零点 $\beta$ 控制，形如 $x^\beta$。
- 若无 Siegel 零点，则 $\beta \le 1 - \frac{c_0}{\ln(q(\lvert\gamma\rvert+2))}$。由于 $q \le (\ln x)^A$，$\ln q \le A\ln\ln x \ll \sqrt{\ln x}$，优化围道高度 $T = \exp(c'\sqrt{\ln x})$ 即得误差 $x\exp(-c_A\sqrt{\ln x})$！
- 若有 Siegel 零点 $\beta_1$，它贡献主误差项 $-\frac{\chi_1(a)}{\varphi(q)}\frac{x^{\beta_1}}{\beta_1}$。代入 Siegel 定理 $1 - \beta_1 \gt C(\varepsilon) q^{-\varepsilon}$ 并**选取 $\varepsilon = \frac{1}{2A}$**：

$$q^{-\varepsilon} \ge \big((\ln x)^A\big)^{-1/(2A)} = (\ln x)^{-1/2} \implies x^{\beta_1} = x \cdot x^{-(1-\beta_1)} \le x \exp\!\left(-C\!\left(\tfrac{1}{2A}\right)\sqrt{\ln x}\right)!$$

这正是为什么 Siegel–Walfisz 定理的模长上限卡死在 $q \le (\ln x)^A$（再大一步，如 $q = (\ln x)^{A+\delta}$，Siegel 定理的非有效指数就会彻底失效！），同时常数 $c_A$ 也是非有效的！

---

## 4. 虚二次域类数问题与 Brauer–Siegel 定理

Siegel 定理第一个轰动世界的推论，竟然落在**代数数论**的心脏——Gauss 类数问题！

### 4.1 虚二次域类数 $h(-d) \to \infty$

设 $K = \mathbb{Q}(\sqrt{-d})$ 是基本判别式为 $-d \lt 0$ 的虚二次域（$-d \lt -4$，故单位根个数 $w_K = 2$、调节子 $R_K = 1$）。回顾[第 10 章](./10-elliptic-curves-bsd-conjecture.md)的 **Dirichlet 解析类数公式**：

$$h(-d) = \frac{\sqrt{d}}{\pi}\, L(1, \chi_{-d}),$$

其中 $\chi_{-d}(n) = \left(\frac{-d}{n}\right)$ 是模 $d$ 的本原实特征（Kronecker 符号）。结合 Siegel 下界 $L(1,\chi_{-d}) \gg_\varepsilon d^{-\varepsilon}$ 与初等上界 $L(1,\chi_{-d}) \ll \ln d$，立得：

$$\boxed{\;d^{1/2 - \varepsilon} \ll_\varepsilon h(-d) \ll d^{1/2}\ln d \implies \frac{\ln h(-d)}{\ln\sqrt{d}} \longrightarrow 1 \quad (d \to \infty).\;}$$

特别地，**类数为 $1$（即 $\mathcal{O}_K$ 为唯一分解整环）的虚二次域只有有限多个**！

### 4.2 Brauer–Siegel 定理（1947）

Richard Brauer 把 Siegel 的结果推广到了一般代数数域：

**定理（Brauer–Siegel，1947）**：设 $\{K\}$ 是一列代数数域，满足 $\frac{[K\colon\mathbb{Q}]}{\ln\lvert D_K\rvert} \to 0$（例如所有固定次数的数域，或满足适当条件的 Galois 扩张塔）。记 $h_K$ 为类数、$R_K$ 为调节子、$D_K$ 为判别式，则：

$$\boxed{\;\lim \frac{\ln(h_K R_K)}{\ln\sqrt{\lvert D_K\rvert}} = 1.\;}$$

**直觉路线**：由 Dedekind 解析类数公式，$\mathrm{Res}_{s=1}\zeta_K(s) = \frac{2^{r_1}(2\pi)^{r_2} h_K R_K}{w_K \sqrt{\lvert D_K\rvert}}$。上界 $\mathrm{Res}_{s=1}\zeta_K(s) \le (c\ln\lvert D_K\rvert)^{n-1}$ 相对初等（用 $\zeta_K(\sigma)$ 在 $\sigma = 1 + 1/\ln\lvert D_K\rvert$ 的欧拉乘积即可）；全部难点都在**下界** $\mathrm{Res}_{s=1}\zeta_K(s) \gg_{n,\varepsilon} \lvert D_K\rvert^{-\varepsilon}$！Brauer 利用群表示论中的 **Brauer 诱导定理**（把任意 Galois 群特征表为循环子群诱导特征的整系数线性组合），将 $\zeta_K(s)$ 分解成若干二次数域 Dedekind $\zeta$ 函数的乘除组合，最终把下界重新归约到 Siegel 定理（以及 Hecke–Stark 对零点无例外区的精细处理）。

### 4.3 有效化突破：Goldfeld–Gross–Zagier 定理

因为 Siegel 定理是非有效的，直到 1970 年代人们虽知“每个类数 $h$ 只有有限个虚二次域”（如 $h=1$ 的九个 Heegner 数 $d=3,4,7,8,11,19,43,67,163$ 靠 Baker–Heegner–Stark 逐个攻克），却**无法对一般 $h$ 写下一个确定算法列出全部 $h(-d)=h$ 的域**！

惊人的转折来自**椭圆曲线与 BSD 猜想**（呼应[第 10 章](./10-elliptic-curves-bsd-conjecture.md)）：
- **Goldfeld（1976）**证明：只要能找到**哪怕一条**定义在 $\mathbb{Q}$ 上的椭圆曲线 $E$，其解析秩 $\operatorname{ord}_{s=1} L(E,s) \ge 3$，就能立刻通过 $L(E,s)L(E_{-d},s)$ 的二阶导数消去技巧给出**完全有效**的类数下界 $h(-d) \gt c_E \ln d / \prod_{p\mid d}(1 - \frac{2}{p+1})$！（关键：此时只需要 $E$ 本身存在，不需要假设 GRH！）
- **Gross–Zagier（1983/1986）**用 Heegner 点高度公式精确算出 $\operatorname{ord}_{s=1} L(E,s) = 3$ 的第一条椭圆曲线（导子 $N = 5077$ 的 $y^2+y=x^3-7x+6$），一举将有效下界 $h(-d) \gg_\varepsilon (\ln d)^{1-\varepsilon}$ 变成了现实定理！

这再次印证了现代数论的深层统一：看似纯粹属于解析数论的类数问题，竟被一条秩为 $3$ 的椭圆曲线破局！

---

## 5. Deuring–Heilbronn 排斥现象与 Linnik 素数定理

### 5.1 以毒攻毒：Siegel 零点越近，世界越干净

如果你问解析数论学家：“如果 Siegel 零点 $\beta_1$ **真的存在**，世界会崩塌吗？”回答出奇地令人兴奋：**恰恰相反！它会产生一种极其恐怖的全局排斥力，把其他所有 $L$-函数的所有零点远远推离 $\mathrm{Re}(s)=1$！**

**定理（Deuring–Heilbronn 排斥现象，1933–1944）**：设本原实特征 $\chi_1 \bmod q_1$ 具有一个极其靠近 $1$ 的实零点 $\beta_1 = 1 - \frac{\eta}{\ln Q}$（$\eta \gt 0$ 很小）。则存在绝对有效常数 $c_2, c_3 \gt 0$，使得对所有模 $q \le Q$ 的 Dirichlet 特征 $\chi$ 与 $L(s,\chi)$ 的**其他一切零点** $\rho = \beta + i\gamma$（$\rho \ne \beta_1$，且 $\lvert\gamma\rvert \le Q$），均有

$$\boxed{\;\beta \le 1 - \frac{c_2}{\ln Q}\,\ln\!\left(\frac{c_3}{\eta}\right).\;}$$

**直觉机制**（用二次数域系数非负性！）：若 $L(\beta_1,\chi_1) = 0$，且 $\beta_1$ 离 $1$ 极近，考察算术函数 $g(n) := (1 * \chi_1)(n) = \sum_{d \mid n} \chi_1(d) \ge 0$。由于 $\sum_{n \le X} g(n)/n \approx L(1,\chi_1)\ln X$ 极小，这意味着对**绝大多数素数 $p$**（只要 $p \ll Q^{1/\eta}$ 远小于 $e^{1/(1-\beta_1)}$），竟然都有

$$\boxed{\;\chi_1(p) = -1!\;}$$

这种近乎“完全反常的周期振荡”等价于 Möbius 函数 $\mu(n)$ 被锁死在 $\chi_1(n)$ 身上！一旦再拿它与任何其他 $L(s,\chi)$ 相乘（即考察 $\zeta(s)L(s,\chi_1)L(s,\chi)L(s,\chi\chi_1)$ 的非负性），它就像一块超导磁铁一样，把 $\rho$ 往左狠狠弹开 $\frac{\ln(1/\eta)}{\ln Q}$ 之远！

### 5.2 Linnik 定理（1944）：等差数列中的最小素数

**定理（Yu. V. Linnik，1944）**：存在绝对有效常数 $L \gt 0$（称为 **Linnik 常数**），使得对一切正整数 $q \ge 2$ 及一切 $\gcd(a,q)=1$，等差数列 $a, a+q, a+2q, \dots$ 中**最小的素数** $p(q,a)$ 满足

$$\boxed{\;p(q, a) \ll q^L.\;}$$

（历史记录：Linnik 1944 未算具体值 → Pan 1957 给出 $L \le 10000$ → Chen 1977 降至 $L \le 777$ → Heath-Brown 1992 降至 $L \le 5.5$ → **Xylouris 2011 降至目前最佳 $L \le 5$**；若 GRH 成立，则 $p(q,a) \ll (\varphi(q)\ln q)^2$，接近 $L = 2$。）

**为什么之前的工具够不到 Linnik？**
在 Siegel–Walfisz 中要求 $q \le (\ln x)^A$，反过来就是 $x \ge \exp(q^{1/A})$（指数级！）；在 Bombieri–Vinogradov（[第 13 章](./13-large-sieve-vaughan-bombieri-vinogradov.md)）中 $x \approx q^2$ 但只对“几乎所有” $q$ 成立。要对**每一个** $q$ 在 $x = q^L$ 这么短的区间里保底抓到素数，考虑光滑加权和（正交性展开）：

$$\sum_{\substack{n \equiv a \pmod q}} \Lambda(n)\, w\!\left(\frac{n}{x}\right) = \frac{1}{\varphi(q)} \left[ \hat{w}(0) x - \sum_{\chi \bmod q} \bar{\chi}(a) \sum_{\rho_\chi} \widetilde{w}(\rho_\chi) x^{\rho_\chi} \right] + O(\ln x).$$

若令 $x = q^L$，每个非平凡零点 $\rho = 1 - \frac{\lambda}{\ln q} + i\gamma$ 的贡献绝对值为 $e^{-L\lambda}$！要把所有零点的总贡献压到主项 $\hat{w}(0)x$ 的 $1/2$ 以下，你需要两件核武器联合出手：

1. **对数自由（log-free）零密度估计**：对于任意 $0 \le \lambda \le \frac{1}{2}\ln q$，

$$N^*(\lambda, q) := \sum_{\chi \bmod q} \Big\lvert\big\{\rho = \beta + i\gamma \colon L(\rho,\chi)=0,\; \beta \ge 1 - \tfrac{\lambda}{\ln q},\; \lvert\gamma\rvert \le q\big\}\Big\rvert \ll e^{C_1 \lambda}.$$

（**注意与[第 3s 章](./03s-mobius-reciprocity-zero-density.md)零密度的巨大区别**：这里前面**没有**任何 $(\ln q)^B$ 因子！这样求 $\sum_\rho e^{-L\lambda} \approx \int e^{(C_1 - L)\lambda}\,\mathrm{d}\lambda$ 时，只要 $L$ 稍微大于 $C_1$，靠近 $\lambda = 0$ 的贡献就严格受控！）

2. **两种情形分治（“无 Siegel” vs “有 Siegel”）**：
   - **情形一（无 Siegel 零点，即所有零点满足 $\lambda \ge c_0$）**：总误差 $\ll \sum e^{(C_1 - L)\lambda} \ll e^{-(L - C_1)c_0}$。只要选足够大的常数 $L \gt C_1$，它立刻严格小于主项的 $1/2$！
   - **情形二（存在 Siegel 零点 $\beta_1 = 1 - \frac{\eta}{\ln q}$，$\eta$ 极小）**：此时 $\beta_1$ 会从主项 $x$ 里挖走一个极其恐怖的 $-\chi_1(a) x^{\beta_1}$！若 $\chi_1(a) = -1$ 它是帮忙的；若 $\chi_1(a) = +1$，主项直接缩水成：

$$1 - x^{-(1-\beta_1)} = 1 - e^{-L\eta} \approx L\eta!$$

**奇迹降临了！** 虽然主项缩水到了 $L\eta$ 量级，但 **Deuring–Heilbronn 排斥现象**同时把**其他所有零点**推到了 $\lambda \ge c_2 \ln(c_3/\eta)$ 之外！于是其余所有零点的总误差锐减为：

$$\ll \exp\!\Big(-(L - C_1)\, c_2 \ln\!\big(\tfrac{c_3}{\eta}\big)\Big) = \left(\frac{\eta}{c_3}\right)^{c_2(L - C_1)}!$$

只要 $c_2(L - C_1) \gt 2$，高阶小量 $\eta^2$ 就把一次小量 $L\eta$ 碾得粉碎！Linnik 定理无论 Siegel 零点是否存在都稳稳成立——而且因为只需要二择一且所有常数都显式可算，**Linnik 常数 $L$ 是完全有效的！**

> **奇偶障碍的惊天插曲（Heath-Brown，1983）**：沿用同样的“$\chi_1(p) = -1$ 锁死”机制，D. R. Heath-Brown 证明了一个震动学界的反直觉结论——**如果存在无穷多个足够强的 Siegel 零点（满足 $1 - \beta_1 \ll q^{-c}$ 对适当大的定值），那么孪生素数猜想成立（存在无穷多对孪生素数 $p, p+2$）！** 因为 $\chi_1(n) = \mu(n)$ 破除了[第 12 章](./12-sieve-theory-linear-sieve-parity.md)的奇偶障碍。这也反向说明了排除 Siegel 零点的难度可能丝毫不亚于经典素数猜想！

---

## 小结

- **无零点区域分叉**：复特征 $\chi^2 \ne \chi_0$ 无极点故彻底无例外零点；实特征 $\chi^2 = \chi_0$ 因 $3+1=4$ 抵消而可能漏出至多一个单实零点 $\beta_1$（Siegel 零点）。
- **排斥与下界**：Landau 定理证出两个 Siegel 零点不能共存；Siegel 定理用反证法证出 $L(1,\chi)\gg_\varepsilon q^{-\varepsilon}$ 与 $1-\beta_1\gg_\varepsilon q^{-\varepsilon}$，付出**常数非有效**的代价，由此推出模长至 $q\le(\ln x)^A$ 的 Siegel–Walfisz 定理。
- **代数数论回响**：类数公式立即推出虚二次域 $h(-d)=d^{1/2+o(1)}\to\infty$ 与一般数域 Brauer–Siegel 定理；Goldfeld–Gross–Zagier 借助秩 3 椭圆曲线将类数下界有效化。
- **Deuring–Heilbronn 与 Linnik**：若 Siegel 零点真的存在，反而强力排斥所有其他零点；配合 log-free 零密度估计，无论 Siegel 零点是否存在均有效证明 $p(q,a)\ll q^L$（目前最佳 $L=5$）。

---

## 自检问题

1. **为什么在证明 Dirichlet $L$-函数的无零点区域时，若 $\chi$ 是实特征（$\chi^2 = \chi_0$）且零点在实轴上（$\gamma=0$），经典 $3+4\cos\theta+\cos 2\theta \ge 0$ 会失效，而复特征（$\chi^2 \ne \chi_0$）却不会？**

<details markdown="1">
<summary>点击显示答案</summary>

不等式涉及三项：$3\big(-\frac{\zeta'}{\zeta}(\sigma)\big) + 4\big(-\mathrm{Re}\frac{L'}{L}(\sigma+i\gamma,\chi)\big) + \big(-\mathrm{Re}\frac{L'}{L}(\sigma+2i\gamma,\chi^2)\big) \ge 0$。

当 $\rho = \beta + i\gamma$ 是 $L(s,\chi)$ 的零点时，第二项贡献 $-\frac{4}{\sigma - \beta}$；第一项因 $\zeta(s)$ 在 $s=1$ 有单极点贡献 $+\frac{3}{\sigma - 1}$。

- 若 $\chi$ 为复特征，$\chi^2 \ne \chi_0$ 非主特征，故 $L(s,\chi^2)$ 全纯无极点，第三项只有 $O(\ln(q(\lvert\gamma\rvert+2)))$，于是 $\frac{3}{\sigma-1} - \frac{4}{\sigma-\beta} + O(\ln)\ge 0$，因 $4 \gt 3$，能取适当 $\sigma = 1 + \frac{c}{\ln}$ 强制推出 $1 - \beta \gg \frac{1}{\ln}$。
- 若 $\chi$ 为实特征且 $\gamma = 0$，则 $\chi^2 = \chi_0$ 在 $s=1$ 有单极点，第三项也贡献 $+\frac{1}{\sigma - 1}$！不等式变为 $\frac{4}{\sigma - 1} - \frac{4}{\sigma - \beta} + O(\ln) \ge 0$。由于 $\beta \lt 1$，即使 $\beta \to 1^-$ 也有 $\frac{4}{\sigma-1} \gt \frac{4}{\sigma-\beta}$，无法推出任何矛盾！

</details>

2. **用 Landau 排斥定理的方法证明：单个实本原特征 $L(s,\chi)$ 在区间 $\left[1 - \frac{c}{\ln q}, 1\right)$ 内不可能有两个不同的实零点（或一个二重实零点）。**

<details markdown="1">
<summary>点击显示答案</summary>

考虑 $G(s) = \zeta(s) L(s,\chi) = \zeta_K(s)$（对应二次域 $K$）。对 $\sigma \gt 1$，其对数导数负值为

$$-\frac{G'}{G}(\sigma) = -\frac{\zeta'}{\zeta}(\sigma) - \frac{L'}{L}(\sigma,\chi) = \sum_{n=1}^\infty \frac{\Lambda(n)}{n^\sigma}\big(1 + \chi(n)\big) \ge 0,$$

因为实特征取值 $\chi(n)\in\{-1,0,+1\}$ 故 $1+\chi(n)\ge 0$。

假设 $L(s,\chi)$ 有两个实零点 $\beta_1, \beta_2 \in (0,1)$（允许 $\beta_1 = \beta_2$ 表示重零点）。由 Hadamard 乘积公式，除极点 $s=1$ 贡献 $+\frac{1}{\sigma-1}$ 及 $\beta_1,\beta_2$ 贡献 $-\frac{1}{\sigma-\beta_1}-\frac{1}{\sigma-\beta_2}$ 外，其余零点贡献非正，加上 $\Gamma$ 因子与导子估计得：

$$0 \le \frac{1}{\sigma - 1} - \frac{1}{\sigma - \beta_1} - \frac{1}{\sigma - \beta_2} + C\ln q.$$

记 $\beta = \min(\beta_1,\beta_2)$，则 $\frac{2}{\sigma-\beta} \le \frac{1}{\sigma-1} + C\ln q$。取 $\sigma = 1 + \frac{1}{2C\ln q}$ 得 $\frac{2}{\sigma-\beta} \le 3C\ln q \implies \sigma - \beta \ge \frac{2}{3C\ln q}$，减去 $\sigma - 1$ 得 $1 - \beta \ge \frac{1}{6C\ln q}$。因此不可能两个零点同时落在 $\left[1 - \frac{1}{6C\ln q}, 1\right)$ 内！

</details>

3. **结合 Siegel 定理 $L(1,\chi) \gt C(\varepsilon)q^{-\varepsilon}$ 与平凡界 $\lvert L'(\xi,\chi)\rvert \ll (\ln q)^2$（$\xi \in [1/2, 1]$），完整推出 $1 - \beta_1 \gg_\varepsilon q^{-\varepsilon}$。**

<details markdown="1">
<summary>点击显示答案</summary>

设 $\beta_1 \in (0,1)$ 是实本原特征 $L(s,\chi)$ 的实零点。若 $\beta_1 \le 1/2$，结论显然成立（因 $1 - \beta_1 \ge 1/2$）。

若 $\beta_1 \in (1/2, 1)$，由实函数 $L(\sigma,\chi)$ 的 Lagrange 中值定理，存在 $\xi \in (\beta_1, 1) \subset (1/2, 1)$ 使得

$$L(1, \chi) = L(1, \chi) - L(\beta_1, \chi) = (1 - \beta_1)\, L'(\xi, \chi).$$

代入导数上界 $\lvert L'(\xi,\chi)\rvert \le C_0 (\ln q)^2$（对 $q \ge 2$）与 Siegel 下界 $L(1,\chi) \gt C(\varepsilon/2)\,q^{-\varepsilon/2}$，得到

$$1 - \beta_1 = \frac{L(1,\chi)}{L'(\xi,\chi)} \gt \frac{C(\varepsilon/2)}{C_0}\,\frac{q^{-\varepsilon/2}}{(\ln q)^2}.$$

由于 $(\ln q)^2 \ll_\varepsilon q^{\varepsilon/2}$，吸收进常数后立得 $1 - \beta_1 \gg_\varepsilon q^{-\varepsilon}$！

</details>

4. **为什么在从 Siegel 定理推导 Siegel–Walfisz 定理时，模长上界卡死在 $q \le (\ln x)^A$ 而不能推广到 $q \le \exp((\ln x)^{1/2})$？**

<details markdown="1">
<summary>点击显示答案</summary>

假设存在 Siegel 零点 $\beta_1$，它在 $\psi(x; q, a)$ 中产生的误差项大小为 $x^{\beta_1} = x \cdot \exp\big(-(1-\beta_1)\ln x\big)$。

由 Siegel 定理，我们只知道 $1 - \beta_1 \gt C(\varepsilon) q^{-\varepsilon}$，于是误差项指数衰减因子为

$$\exp\!\big(-C(\varepsilon)\, q^{-\varepsilon} \ln x\big).$$

要使这一误差比主项 $x/\varphi(q)$ 更小，需要 $q^{-\varepsilon}\ln x \gg \ln q$。
- 当 $q \le (\ln x)^A$ 时，取 $\varepsilon = \frac{1}{2A}$，得 $q^{-\varepsilon}\ln x \ge (\ln x)^{-1/2} \cdot \ln x = \sqrt{\ln x} \gg A\ln\ln x \ge \ln q$，完美获胜！
- 若 $q = \exp((\ln x)^{1/2})$，则对任何固定 $\varepsilon \gt 0$，$q^{-\varepsilon}\ln x = \ln x \cdot \exp(-\varepsilon\sqrt{\ln x}) \to 0$，**衰减彻底消失**，无法压倒 $x/\varphi(q)$（甚至连 $o(x)$ 都保不住！）。

</details>

5. **在 Linnik 定理的“有 Siegel 零点”分支里，假设存在 $\beta_1 = 1 - \frac{\eta}{\ln q}$（$\eta \gt 0$ 极小），主项缩水到 $\approx L\eta$。为什么取 $x = q^L$ 且 $L$ 足够大时，其余零点总误差仍严格小于主项？**

<details markdown="1">
<summary>点击显示答案</summary>

设其余非平凡零点为 $\rho = 1 - \frac{\lambda}{\ln q} + i\gamma$。在 $x = q^L$ 处，单个零点相对 $x$ 的权重为 $x^{\rho - 1} = e^{-L\lambda}$。

由 Deuring–Heilbronn 排斥现象，存在绝对有效常数 $c_2, c_3 \gt 0$，使所有其他零点都满足

$$\lambda \ge \lambda_0 := c_2 \ln\!\left(\frac{c_3}{\eta}\right).$$

配合 log-free 零密度估计 $N^*(\lambda, q) \ll e^{C_1 \lambda}$，将 $\lambda \ge \lambda_0$ 区间分块（$\lambda_0 + k \le \lambda \lt \lambda_0 + k + 1$，$k=0,1,2,\dots$）求和：

$$\sum_{\rho \ne \beta_1} \lvert x^{\rho - 1} \rvert \ll \sum_{k=0}^\infty e^{C_1(\lambda_0 + k + 1)} e^{-L(\lambda_0 + k)} = \frac{e^{C_1}}{1 - e^{-(L - C_1)}}\, e^{-(L - C_1)\lambda_0}.$$

选定常数 $L \gt C_1 + \frac{2}{c_2}$，则 $(L - C_1)c_2 \gt 2$，代入 $\lambda_0$ 得到

$$e^{-(L - C_1)\lambda_0} = \left(\frac{\eta}{c_3}\right)^{c_2(L - C_1)} \ll \eta^2!$$

当 $\eta$ 足够小时，二次小量 $O(\eta^2)$ 严格小于一次小量主项 $c\,L\eta$！而当 $\eta$ 不够小时，直接落入“无 Siegel 零点”分支，同样选大 $L$ 即可获胜。

</details>

---

## 参考

- H. Davenport, *Multiplicative Number Theory*, 3rd ed., Springer GTM 74 (2000), Ch. 14（一致无零点区域与 Landau 定理）、Ch. 21（Siegel 定理 Estermann 证法）、Ch. 22（Siegel–Walfisz 定理）。
- H. Iwaniec & E. Kowalski, *Analytic Number Theory*, AMS (2004), Ch. 5（无零点区域与 Siegel 零点）、Ch. 18（Deuring–Heilbronn 现象与 Linnik 定理完整证明）。
- S. Lang, *Algebraic Number Theory*, 2nd ed., Springer GTM 110 (1994), Ch. XVI（Brauer–Siegel 定理）。
- D. Goldfeld, *Gauss's class number problem for imaginary quadratic fields*, Bull. AMS 13 (1985), 23–37（Goldfeld–Gross–Zagier 历史与方法总览）。
