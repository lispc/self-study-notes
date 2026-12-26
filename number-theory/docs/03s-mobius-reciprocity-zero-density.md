# Möbius 反演、二次互反律与二次扭转零密度

> **路线图位置**：数论与自守形式 第 3 章补充（算术反演、特征和与 $L$-函数零密度）
> **前置知识**：[第 1 章：黎曼 $\zeta$ 函数与欧拉乘积](./01-riemann-zeta-euler-product.md)、[第 3 章：Dirichlet 特征与 $L$-函数](./03-dirichlet-characters-and-l-functions.md)、[复分析进阶工具](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)（Hadamard 三线定理、Jensen 公式）
> **学习目标**：掌握 Möbius 函数 $\mu(n)$ 的正交恒等式 $\sum_{d\mid n}\mu(d)=\mathbf{1}_{n=1}$ 并完整证明 Möbius 反演定理；熟悉 Gauss 二次互反律与本原二次特征 $\chi_d$；完整证明本原特征高斯和 $\lvert\tau(\chi)\rvert = \sqrt{q}$ 与 Pólya–Vinogradov 区间特征和不等式；完整证明 Dirichlet 多项式均方定理的核心估计；看懂 Möbius 平滑逆因子（mollifier）、Hadamard 三线定理 + Jensen 零点计数与坏集鸽笼平均如何合力推出二次扭转零密度定理，并理解其中的“反抵消”机制。

---

## 1. 一句话总结

**Möbius 函数 $\mu(n)$ 在算术上扮演 $\zeta(s)^{-1}$ 的角色，在解析上则充当平滑逆因子（mollifier）把 $L(s, \psi\chi_d)$ 锚定在 $1$ 附近；再把二次互反律、高斯和与 Dirichlet 多项式均方定理拼成一台二阶矩机器，就能证明在二次扭转族 $\mathcal{D}$ 里几乎所有判别式 $d$ 都让目标右半盒彻底无零点。**

---

## 2. 约数和、容斥原理与 Möbius 反演

### 2.1 Möbius 函数与正交恒等式

在算术函数的世界里，**Möbius 函数** $\mu\colon \mathbb{Z}_{\ge 1} \to \{-1, 0, 1\}$ 是把容斥原理编码成一个乘法函数的天才发明：

$$\mu(n) = \begin{cases} 1, & n = 1, \\ (-1)^r, & n = p_1 p_2 \cdots p_r \text{（}r\text{ 个互异素数的乘积）}, \\ 0, & \text{存在素数 } p \text{ 使 } p^2 \mid n. \end{cases}$$

显然它是积性函数：$\gcd(m, n) = 1 \implies \mu(mn) = \mu(m)\mu(n)$。在欧拉乘积视角下，它正是 $\zeta(s)$ 的倒数系数：

$$\frac{1}{\zeta(s)} = \prod_p \left(1 - p^{-s}\right) = \sum_{n=1}^{\infty} \frac{\mu(n)}{n^s} \qquad (\mathrm{Re}(s) \gt 1).$$

**引理 2.1**（Möbius 基本正交恒等式）：对任意正整数 $n \ge 1$，

$$\boxed{\;\sum_{d \mid n} \mu(d) = \mathbf{1}_{n = 1} = \begin{cases} 1, & n = 1, \\ 0, & n \gt 1. \end{cases}\;}$$

**证明**：当 $n = 1$ 时只有一个约数 $d = 1$，和为 $\mu(1) = 1$。

当 $n \gt 1$ 时，设 $n = p_1^{a_1} p_2^{a_2} \cdots p_r^{a_r}$ 为素因数分解（$r \ge 1$，$a_i \ge 1$）。只有**无平方因子**的约数 $d$ 才贡献非零 $\mu(d)$，它们与集合 $\{p_1, \dots, p_r\}$ 的子集一一对应！按子集大小 $k$ 分类求和（即二项式定理 / 容斥原理）：

$$\sum_{d \mid n} \mu(d) = \sum_{k=0}^{r} \binom{r}{k} (-1)^k = (1 - 1)^r = 0. \quad \square$$

### 2.2 Dirichlet 卷积与 Möbius 反演定理

对两个算术函数 $f, g\colon \mathbb{Z}_{\ge 1} \to \mathbb{C}$，定义它们的 **Dirichlet 卷积** $(f * g)(n) = \sum_{d \mid n} f(d) g(n/d)$。卷积满足交换律与结合律，单位元是 $\delta(n) = \mathbf{1}_{n=1}$。记恒常函数 $\mathbf{1}(n) = 1$，引理 2.1 用一句话写就是 **$\mu * \mathbf{1} = \delta$**！

**定理 2.2**（Möbius 反演定理）：设 $f, g\colon \mathbb{Z}_{\ge 1} \to \mathbb{C}$ 为算术函数，则

$$\boxed{\;g(n) = \sum_{d \mid n} f(d) \quad (\forall\, n \ge 1) \quad \Longleftrightarrow \quad f(n) = \sum_{d \mid n} \mu(d)\, g\!\left(\frac{n}{d}\right) \quad (\forall\, n \ge 1)\;}$$

**证明**：左端写成卷积是 $g = f * \mathbf{1}$，右端是 $f = \mu * g$。

- ($\Rightarrow$) 若 $g = f * \mathbf{1}$，两边与 $\mu$ 卷积并用结合律与 $\mu * \mathbf{1} = \delta$：
  $\mu * g = \mu * (f * \mathbf{1}) = f * (\mu * \mathbf{1}) = f * \delta = f$！
- ($\Leftarrow$) 若 $f = \mu * g$，两边与 $\mathbf{1}$ 卷积：
  $f * \mathbf{1} = (\mu * g) * \mathbf{1} = g * (\mu * \mathbf{1}) = g * \delta = g$！

（展开写就是双重求和 $\sum_{d\mid n}\mu(d)\sum_{c\mid (n/d)} f(c) = \sum_{c\mid n} f(c)\sum_{d\mid (n/c)}\mu(d) = f(n)$。）$\square$

**经典算例：Euler $\varphi$ 函数**。把 $\{1, 2, \dots, n\}$ 按最大公因数 $d = \gcd(k, n)$ 分类，每类恰好有 $\varphi(n/d)$ 个元素，故 $n = \sum_{d\mid n}\varphi(n/d) = \sum_{d\mid n}\varphi(d)$。立即施加 Möbius 反演：

$$\varphi(n) = \sum_{d \mid n} \mu(d)\frac{n}{d} = n \prod_{p \mid n} \left(1 - \frac{1}{p}\right).$$

在 $n = 12$ 处手算核对：$\mu(1)\cdot 12 + \mu(2)\cdot 6 + \mu(3)\cdot 4 + \mu(4)\cdot 3 + \mu(6)\cdot 2 + \mu(12)\cdot 1 = 12 - 6 - 4 + 0 + 2 + 0 = 4 = \varphi(12)$（恰好是 $\{1, 5, 7, 11\}$）。

---

## 3. Gauss 二次互反律与本原二次特征 $\chi_d$

### 3.1 Legendre 符号与二次互反律

对奇素数 $p$ 与整数 $a$，**Legendre 符号** $\left(\frac{a}{p}\right)$ 定义为：$p \mid a$ 时取 $0$；$a$ 为模 $p$ 二次剩余时取 $+1$；否则取 $-1$。它由 Euler 判别法 $\left(\frac{a}{p}\right) \equiv a^{(p-1)/2} \pmod p$ 计算，且是关于 $a$ 的完全积性函数。

**定理 3.1**（Gauss 二次互反律）：对任意两个**互异奇素数** $p, q$，

$$\boxed{\;\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2}\cdot\frac{q-1}{2}}\;}$$

并附两个补充律：

$$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}}, \qquad \left(\frac{2}{p}\right) = (-1)^{\frac{p^2 - 1}{8}}.$$

直觉口诀：两个奇素数**至少有一个**是 $4k+1$ 型时，$\left(\frac{p}{q}\right) = \left(\frac{q}{p}\right)$；**两个都是** $4k+3$ 型时，符号相反！下表用前 $5$ 个奇素数逐对验算（表中填 $\left(\frac{p}{q}\right)$，对比对称位置 $\left(\frac{q}{p}\right)$）：

| $p \backslash q$ | $3$ ($4k+3$) | $5$ ($4k+1$) | $7$ ($4k+3$) | $11$ ($4k+3$) | $13$ ($4k+1$) |
| --- | --- | --- | --- | --- | --- |
| $3$ ($4k+3$) | — | $-1$（同 $-1$） | $-1$（异 $+1$） | $+1$（异 $-1$） | $+1$（同 $+1$） |
| $5$ ($4k+1$) | $-1$（同 $-1$） | — | $-1$（同 $-1$） | $+1$（同 $+1$） | $-1$（同 $-1$） |
| $7$ ($4k+3$) | $+1$（异 $-1$） | $-1$（同 $-1$） | — | $-1$（异 $+1$） | $-1$（同 $-1$） |
| $11$ ($4k+3$) | $-1$（异 $+1$） | $+1$（同 $+1$） | $+1$（异 $-1$） | — | $-1$（同 $-1$） |
| $13$ ($4k+1$) | $+1$（同 $+1$） | $-1$（同 $-1$） | $-1$（同 $-1$） | $-1$（同 $-1$） | — |

### 3.2 本原二次特征 $\chi_d$ 与二次互反律的“翻转”魔力

称整数 $d \neq 0, 1$ 为**基本判别式**（fundamental discriminant），如果它满足下列两者之一：

- $d$ 无平方因子且 $d \equiv 1 \pmod 4$；
- $d = 4m$，其中 $m$ 无平方因子且 $m \equiv 2$ 或 $3 \pmod 4$。

（恰好是全部二次域 $\mathbb{Q}(\sqrt{d})$ 的域判别式！）对基本判别式 $d$，**Kronecker 符号** $\chi_d(n) = \left(\frac{d}{n}\right)$ 是一个导体为 $\lvert d\rvert$ 的**本原实（二次）Dirichlet 特征**，且 $\chi_d(-1) = \operatorname{sgn}(d)$（$d \gt 0$ 时偶特征，$d \lt 0$ 时奇特征）。例如：

- $d = -4$：$\chi_{-4}(n) = \left(\frac{-4}{n}\right)$（模 $4$ 奇特征，控制 $p \equiv 1,3\pmod 4$）；
- $d = -3$：$\chi_{-3}(n) = \left(\frac{-3}{n}\right) = \left(\frac{n}{3}\right)$（模 $3$ 奇特征）；
- $d = 5$：$\chi_5(n) = \left(\frac{5}{n}\right) = \left(\frac{n}{5}\right)$（模 $5$ 偶特征）。

在解析数论中，二次互反律最大的威力是**变量翻转**：对于变动的素数 $d$（例如 $d \equiv 1 \pmod 4$），本来是“以 $d$ 为模”的特征 $\chi_d(n) = \left(\frac{d}{n}\right)$，经过互反律翻转就变成了“以 $n$ 为模”的周期函数 $\left(\frac{n}{d}\right)$！这使得我们可以对二次扭转族 $\{d \in \mathcal{D}\}$ 施展离散傅里叶分析与 Poisson 求和。

---

## 4. 高斯和 $\lvert\tau(\chi)\rvert = \sqrt{q}$ 与 Pólya–Vinogradov 不等式

### 4.1 本原特征高斯和的精确模长

设 $\chi$ 是模 $q$ 的 Dirichlet 特征，定义它的**高斯和**（Gauss sum）为

$$\tau(\chi) = \sum_{a = 1}^{q} \chi(a)\, e^{2\pi i a / q}.$$

它本质上是把乘性特征 $\chi$ 做了一遍离散傅里叶变换！

**定理 4.1**：设 $\chi \pmod q$ 是**本原** Dirichlet 特征，则对一切整数 $b \in \mathbb{Z}$ 均有**可分离恒等式**

$$\sum_{a = 1}^{q} \chi(a)\, e^{2\pi i ab / q} = \bar{\chi}(b)\,\tau(\chi),$$

并且高斯和的模长精确满足

$$\boxed{\;\lvert\tau(\chi)\rvert = \sqrt{q}\;}$$

**证明**：

**第一步（证明可分离恒等式）**：记左端和为 $S(b)$。

- 若 $\gcd(b, q) = 1$，随着 $a$ 跑遍模 $q$ 完全剩余系，$u = ab$ 也跑遍模 $q$ 完全剩余系，且 $\chi(a) = \chi(u b^{-1}) = \bar{\chi}(b)\chi(u)$（因为 $\lvert\chi(b)\rvert = 1$），所以 $S(b) = \bar{\chi}(b)\sum_u \chi(u) e^{2\pi i u/q} = \bar{\chi}(b)\tau(\chi)$。
- 若 $g = \gcd(b, q) \gt 1$，则目标右端为 $0$。置 $q_1 = q/g \lt q$。因为 $\chi$ **本原**模 $q$，它不能经 $(\mathbb{Z}/q_1\mathbb{Z})^\times$ 诱导，故必存在与 $q$ 互素的整数 $c \equiv 1 \pmod{q_1}$ 使 $\chi(c) \neq 1$！此时 $q = q_1 g \mid (c - 1)b$，即 $cb \equiv b \pmod q$。作变量代换 $a \mapsto ca$：

$$S(b) = \sum_{a = 1}^{q} \chi(ca)\, e^{2\pi i cab / q} = \chi(c)\sum_{a = 1}^{q} \chi(a)\, e^{2\pi i ab / q} = \chi(c)\, S(b).$$

由于 $\chi(c) \neq 1$，必有 $S(b) = 0 = \bar{\chi}(b)\tau(\chi)$！

**第二步（双重计算计算 $\lvert\tau(\chi)\rvert$）**：考察总量 $\Sigma = \sum_{b = 1}^q \lvert S(b)\rvert^2$。

- 一方面，直接代入第一步的可分离恒等式：$\Sigma = \sum_{b=1}^q \lvert\bar{\chi}(b)\tau(\chi)\rvert^2 = \varphi(q)\lvert\tau(\chi)\rvert^2$。
- 另一方面，展开模长平方并利用指数正交性 $\sum_{b=1}^q e^{2\pi i(a_1 - a_2)b/q} = q\,\mathbf{1}_{a_1 \equiv a_2 \pmod q}$：

$$\Sigma = \sum_{a_1, a_2 = 1}^{q} \chi(a_1)\bar{\chi}(a_2) \sum_{b = 1}^{q} e^{2\pi i (a_1 - a_2)b / q} = q \sum_{a = 1}^{q} \lvert\chi(a)\rvert^2 = q\,\varphi(q).$$

对比两端并约去 $\varphi(q) \gt 0$，立即得到 $\lvert\tau(\chi)\rvert^2 = q$，即 $\lvert\tau(\chi)\rvert = \sqrt{q}$！$\square$

### 4.2 Pólya–Vinogradov 区间特征和不等式

特征在一整个周期上的和是 $0$，那在一个**任意截断区间** $[M+1, M+N]$ 上的和有多大？显然平凡界是 $N$（至多 $q$）。Pólya 与 Vinogradov（1918）利用高斯和把界一口气从 $q$ 压到了 $\sqrt{q}\ln q$！

**定理 4.2**（Pólya–Vinogradov 不等式）：设 $\chi \pmod q$（$q \ge 3$）是本原（从而非主）Dirichlet 特征。则对任意整数 $M$ 与任意正整数 $N$，

$$\boxed{\;\left\lvert \sum_{n = M + 1}^{M + N} \chi(n) \right\rvert \le \sqrt{q}\,\ln q\;}$$

**证明**：将定理 4.1 的可分离恒等式应用于 $\bar{\chi}$（同样本原，故 $\lvert\tau(\bar{\chi})\rvert = \sqrt{q}$）：

$$\chi(n) = \frac{1}{\tau(\bar{\chi})} \sum_{b = 1}^{q - 1} \bar{\chi}(b)\, e^{2\pi i bn / q}$$

（$b = q$ 项因 $\bar{\chi}(q) = 0$ 而消失）。对 $n = M + 1, \dots, M + N$ 求和并交换次序：

$$\sum_{n = M + 1}^{M + N} \chi(n) = \frac{1}{\tau(\bar{\chi})} \sum_{b = 1}^{q - 1} \bar{\chi}(b) \sum_{n = M + 1}^{M + N} e^{2\pi i bn / q}.$$

内层是等比数列！对每个 $1 \le b \le q - 1$，有

$$\left\lvert \sum_{n = M + 1}^{M + N} e^{2\pi i bn / q} \right\rvert = \left\lvert \frac{1 - e^{2\pi i bN / q}}{1 - e^{2\pi i b / q}} \right\rvert \le \frac{2}{2\sin(\pi b / q)} = \frac{1}{\sin(\pi b / q)}.$$

取三角不等式并代入 $\lvert\tau(\bar{\chi})\rvert = \sqrt{q}$ 与 $\lvert\bar{\chi}(b)\rvert \le 1$：

$$\left\lvert \sum_{n = M + 1}^{M + N} \chi(n) \right\rvert \le \frac{1}{\sqrt{q}} \sum_{b = 1}^{q - 1} \frac{1}{\sin(\pi b / q)}.$$

利用 $\sin(\pi(q-b)/q) = \sin(\pi b/q)$ 的对称性（对于偶数 $q$，$b = q/2$ 处 $\bar{\chi}(q/2) = 0$，因为若 $q = 2^a m$ 且 $a = 1$ 则不存在模 $q$ 本原特征，若 $a \ge 2$ 则 $2 \mid q/2$ 与 $q$ 不互素！所以 $b = q/2$ 项自动为零！），故

$$\left\lvert \sum_{n = M + 1}^{M + N} \chi(n) \right\rvert \le \frac{2}{\sqrt{q}} \sum_{1 \le b \le (q-1)/2} \frac{1}{\sin(\pi b / q)}.$$

由于函数 $u \mapsto \frac{1}{\sin(\pi u/q)}$ 在 $(0, q/2]$ 上严格递减，把 $b = 1$ 单独保留（用凹性不等式 $\sin(\pi/q) \ge 2/q$），其余项用积分控制：

$$\sum_{1 \le b \le (q-1)/2} \frac{1}{\sin(\pi b / q)} \le \frac{q}{2} + \int_1^{q/2} \frac{\mathrm{d}u}{\sin(\pi u / q)} = \frac{q}{2} + \frac{q}{\pi}\ln\cot\!\left(\frac{\pi}{2q}\right) \le \frac{q}{2} + \frac{q}{\pi}\ln\!\left(\frac{2q}{\pi}\right)$$

（最后一步用了 $\tan\theta \gt \theta$ 对 $\theta \in (0, \pi/2)$）。乘以 $\frac{2}{\sqrt{q}}$ 得

$$\frac{2}{\sqrt{q}}\sum_{1 \le b \le (q-1)/2} \frac{1}{\sin(\pi b / q)} \le \sqrt{q}\left(\frac{2}{\pi}\ln q + 1 - \frac{2}{\pi}\ln\frac{\pi}{2}\right).$$

数值检查：$1 - \frac{2}{\pi}\ln\frac{\pi}{2} \approx 0.7125$，而 $1 - \frac{2}{\pi} \approx 0.3634$，因此只要 $\ln q \ge \frac{0.7125}{0.3634} \approx 1.961$（即 $q \ge 8$），括号内严格不超过 $\ln q$！至于 $q \in \{3, 4, 5, 7\}$（$q = 6$ 无本原特征），直接代入有限和逐一验证：

- $q = 3$：$\frac{4}{3} \approx 1.33 \le \sqrt{3}\ln 3 \approx 1.90$；
- $q = 4$：$\sqrt{2} \approx 1.41 \le 2\ln 4 \approx 2.77$；
- $q = 5$：$\frac{2}{\sqrt{5}}(\csc\frac{\pi}{5} + \csc\frac{2\pi}{5}) \approx 2.46 \le \sqrt{5}\ln 5 \approx 3.60$；
- $q = 7$：$\frac{2}{\sqrt{7}}(\csc\frac{\pi}{7} + \csc\frac{2\pi}{7} + \csc\frac{3\pi}{7}) \approx 3.48 \le \sqrt{7}\ln 7 \approx 5.15$。

定理对一切 $q \ge 3$ 的本原特征完全成立！$\square$

---

## 5. Dirichlet 多项式均方定理

在控制 $L$-函数沿临界线（或右半平面）的二阶矩时，核心计算归结为：**一个有限 Dirichlet 多项式在区间 $[0, T]$ 上的均方值有多大？**

考虑 $D(t) = \sum_{n = 1}^N a_n n^{-it}$（$a_n \in \mathbb{C}$）。展开模长平方并在 $[0, T]$ 上积分，直接拆成**对角主项**与**非对角振荡项**：

$$\int_0^T \lvert D(t)\rvert^2\,\mathrm{d}t = \sum_{n = 1}^{N} \lvert a_n\rvert^2 \int_0^T 1\,\mathrm{d}t + \sum_{1 \le m \neq n \le N} a_m \bar{a}_n \int_0^T \left(\frac{n}{m}\right)^{it}\,\mathrm{d}t = T \sum_{n = 1}^{N} \lvert a_n\rvert^2 + \sum_{1 \le m \neq n \le N} a_m \bar{a}_n\,\frac{e^{iT\ln(n/m)} - 1}{i\ln(n/m)}.$$

**定理 5.1**（Dirichlet 多项式均方定理）：对任意复系数 $a_1, \dots, a_N$ 及任意 $T \gt 0$，

$$\boxed{\;\int_0^T \left\lvert \sum_{n = 1}^{N} a_n n^{-it} \right\rvert^2 \mathrm{d}t = \Bigl(T + O\bigl(N\ln(2N)\bigr)\Bigr)\sum_{n = 1}^{N} \lvert a_n\rvert^2\;}$$

（事实上由 Montgomery–Vaughan 锐利 Hilbert 不等式，误差可进一步压至 $O(N\sum_{n=1}^N \lvert a_n\rvert^2)$，乃至带权形式 $\sum_{n=1}^N (T + O(n))\lvert a_n\rvert^2$；下面给出误差为 $4N(1+\ln N)\sum \lvert a_n\rvert^2$ 的完全初等自足证明！）

**证明**：对非对角项取绝对值，并用 $\lvert e^{i\alpha} - 1\rvert \le 2$：

$$\left\lvert \sum_{1 \le m \neq n \le N} a_m \bar{a}_n\,\frac{e^{iT\ln(n/m)} - 1}{i\ln(n/m)} \right\rvert \le 2 \sum_{1 \le m \neq n \le N} \frac{\lvert a_m\rvert\,\lvert a_n\rvert}{\lvert\ln(n/m)\rvert}.$$

施加基本不等式 $\lvert a_m\rvert\,\lvert a_n\rvert \le \frac{1}{2}(\lvert a_m\rvert^2 + \lvert a_n\rvert^2)$ 并利用 $m \leftrightarrow n$ 对称性：

$$\le 2 \sum_{m = 1}^{N} \lvert a_m\rvert^2 \sum_{\substack{1 \le n \le N \\ n \neq m}} \frac{1}{\lvert\ln n - \ln m\rvert}.$$

对任意 $1 \le m \neq n \le N$，由拉格朗日中值定理存在 $\xi$ 介于 $m, n$ 之间使

$$\lvert\ln n - \ln m\rvert = \frac{\lvert n - m\rvert}{\xi} \ge \frac{\lvert n - m\rvert}{\max(m, n)} \ge \frac{\lvert n - m\rvert}{N}.$$

代入内层求和（将 $n \lt m$ 与 $n \gt m$ 两边各自按距离 $k = \lvert n - m\rvert \in \{1, \dots, N-1\}$ 放缩）：

$$\sum_{\substack{1 \le n \le N \\ n \neq m}} \frac{1}{\lvert\ln n - \ln m\rvert} \le N \sum_{\substack{1 \le n \le N \\ n \neq m}} \frac{1}{\lvert n - m\rvert} \le 2N \sum_{k = 1}^{N - 1} \frac{1}{k} \le 2N(1 + \ln N).$$

乘以外层的 $2$，总非对角误差严格不超过 $4N(1 + \ln N)\sum_{n=1}^N \lvert a_n\rvert^2 = O(N\ln(2N))\sum_{n=1}^N \lvert a_n\rvert^2$！$\square$

直觉非常清晰：只要区间长度 $T$ 远大于 $N\ln(2N)$（不同频率 $\ln n$ 与 $\ln m$ 的最小间距约为 $1/N$，需要时间 $T \gg N$ 才能把它们分辨正交！），不同频率之间就会发生充分的**相消干涉**，只留下对角能量 $T\sum \lvert a_n\rvert^2$。

---

## 6. Möbius 平滑逆因子、二次扭转零密度与“反抵消”机制

现在把前四节的所有工具组装起来，证明解析数论中最有力的族平均定理之一：**二次扭转族的零密度定理**（zero-density estimate for quadratic twists）。

### 6.1 目标与 Möbius 平滑逆因子（Mollifier）

固定一个（或有限个）Dirichlet 特征 $\psi$，以及一大批基本判别式候选集 $\mathcal{D}$（例如大小在 $[Q, 2Q]$ 之间的负/正基本判别式，或者特定剩余类里的素数）。我们的目标是：证明在右侧矩形盒

$$\mathcal{R}(\sigma_0, T) = \{s = \sigma + it \colon \sigma_0 \le \sigma \le 1,\; \lvert t\rvert \le T\} \qquad \left(\frac{1}{2} \lt \sigma_0 \lt 1\right)$$

内，**几乎所有** $d \in \mathcal{D}$ 都使扭转 $L$-函数 $L(s, \psi\chi_d)$ **完全无零点**！

直接估计 $L(s, \psi\chi_d)$ 很难检测零点，因为它的模长本来就在 $0$ 附近剧烈起伏。绝妙的思路是给它乘上一个长度为 $X$ 的 **Möbius 平滑逆因子（mollifier）**：

$$M_{X, d}(s) = \sum_{n \le X} \frac{\mu(n)\, w(n)\,\psi(n)\chi_d(n)}{n^s},$$

其中平滑截断函数 $w(n)$ 在 $n \le X/2$ 时恒等于 $1$，在 $[X/2, X]$ 上平滑降到 $0$。注意 $M_{X, d}(s)$ 是有限和，**在整个复平面全纯**，因此 $L(s, \psi\chi_d)$ 的每个零点都是乘积

$$f_d(s) = L(s, \psi\chi_d)\, M_{X, d}(s)$$

的零点！再展开它们的 Dirichlet 级数乘积（$\mathrm{Re}(s) \gt 1$）：

$$f_d(s) = \sum_{n = 1}^{\infty} \frac{c_n\,\psi(n)\chi_d(n)}{n^s}, \qquad c_n = \sum_{\substack{ab = n \\ b \le X}} \mu(b)\, w(b).$$

看引理 2.1 在这里创造了什么奇迹：

- 当 $n = 1$ 时，$c_1 = \mu(1)w(1) = 1$；
- 当 **$2 \le n \le X/2$** 时，所有约数 $b \mid n$ 都满足 $w(b) = 1$，因此 $c_n = \sum_{b \mid n} \mu(b) = \mathbf{0}$！

所有低频振荡项被**精确抹平**，得到

$$f_d(s) = 1 + \sum_{n \gt X/2} \frac{c_n\,\psi(n)\chi_d(n)}{n^s}!$$

这就是 **mollifier 的核心哲学**：只要 $X$ 足够大，在右侧半平面里 $f_d(s)$ 被死死地**钉在 $1$ 附近**；而要想在某个点出现零点 $f_d(\rho) = 0$，就必须迫使尾部偏差 $\lvert f_d(\rho) - 1\rvert \ge 1$——这是一个极其罕见的大偏差事件！

### 6.2 三件套引擎：Hadamard 三线 + Jensen 零点计数 + 二次扭转二阶矩

把上述直觉变成严格定理只需要三步：

**第一步（Jensen 零点计数）**：在 [复分析进阶工具](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md) 中，设 $s_0 = 2 + it_0$（此处 $f_d(s_0) = 1 + O(X^{-1})$ 牢牢靠近 $1$，故 $-\ln\lvert f_d(s_0)\rvert$ 极小）。对以 $s_0$ 为圆心、包含目标小盒（半径 $r$）与外圈（半径 $R \gt r$）的同心圆应用 Jensen 公式：

$$\#\{\rho \in B(s_0, r) \colon f_d(\rho) = 0\} \cdot \ln\frac{R}{r} \le \frac{1}{2\pi}\int_0^{2\pi} \ln\lvert f_d(s_0 + R e^{i\theta})\rvert\,\mathrm{d}\theta - \ln\lvert f_d(s_0)\rvert.$$

利用 $\ln\lvert z\rvert = \frac{1}{2}\ln\lvert z\rvert^2 \le \frac{1}{2}(\lvert z\rvert^2 - 1)$（或者在 $f_d$ 靠近 $1$ 时用 $\ln\lvert f_d\rvert \le \lvert f_d - 1\rvert$ 及 Cauchy–Schwarz 不等式），只要控制住**$f_d(s) - 1$ 在竖直线上（或外圈上）的二阶矩**，就能压制出现零点的坏判别式个数！

**第二步（Hadamard 三线定理插值）**：外圈 $B(s_0, R)$ 横跨不同实部 $\sigma$。在右侧 $\sigma = \sigma_1 \gt 1$ 上，级数绝对收敛给出 $\lvert f_d(\sigma_1 + it) - 1\rvert^2$ 极小（按 $X^{1 - 2\sigma_1}$ 衰减！）；在左侧临界线 $\sigma = \frac{1}{2}$ 上，二阶矩 $\sum_{d \in \mathcal{D}} \int_{-T}^{T} \lvert f_d(\frac{1}{2} + it)\rvert^2\,\mathrm{d}t$ 可由 Dirichlet 多项式均方定理与扭转正交性控制。由 **Hadamard 三线定理**（对数凸性），对任意 $\sigma \in (\frac{1}{2}, \sigma_1)$，

$$\mathcal{M}_2(\sigma) \le \mathcal{M}_2\!\left(\tfrac{1}{2}\right)^{1 - \theta}\, \mathcal{M}_2(\sigma_1)^{\theta}, \qquad \theta = \frac{\sigma - 1/2}{\sigma_1 - 1/2} \in (0, 1).$$

于是只要 $\sigma_0$ 严格大于 $\frac{1}{2}$，指数 $\theta \gt 0$ 就会把右端的 $X$-衰减指数拉下来，给出幂节约型的零密度上界：

$$\boxed{\;\sum_{d \in \mathcal{D}} N(\sigma_0, T;\, \psi\chi_d) \ll \lvert\mathcal{D}\rvert^{1 - \delta(\sigma_0)}\, T^{A}\;}$$

（其中 $N(\sigma_0, T; \psi\chi_d)$ 是 $L(s, \psi\chi_d)$ 在矩形盒 $\mathcal{R}(\sigma_0, T)$ 内的零点重数之和，且 $\delta(\sigma_0) \gt 0$！）。

**第三步（“反抵消” no-cancellation 机制）**：为什么二次扭转族 $\sum_{d \in \mathcal{D}} \chi_d(m)\chi_d(n) = \sum_{d \in \mathcal{D}} \chi_d(mn)$ 能算得出来？把双重求和拆成两类：

- **对角（反抵消）项 $mn = \square$（完全平方数）**：此时对所有与 $mn$ 互素的 $d$，恒有 $\chi_d(mn) = (+1)^2 = +1$！所有项**同号叠加、毫无抵消**（no-cancellation），精准吐出主项 $\lvert\mathcal{D}\rvert \cdot \sum_{mn=\square} \cdots$，恰好与期望的二阶矩主项匹配；
- **非对角项 $mn \neq \square$**：此时利用 **Gauss 二次互反律**把 $\chi_d(mn)$ 翻转成以 $mn$ 为模的非主实特征，再由 **Pólya–Vinogradov 不等式**（或更强的 Heath-Brown 大筛法）得到大幅相消，误差被压到比主项低一个幂次！

### 6.3 坏集平均与鸽笼原理：3 个候选 × 2 个特征的玩具模型

拿到零密度上界后，怎么保证存在一个**好**判别式 $d^*$ 让**同时**给定的一组特征 $\psi_1, \dots, \psi_K$ 的扭转 $L(s, \psi_j\chi_{d^*})$ 全部无零点？用最朴素的**坏集平均（联合界 / 鸽笼原理）**！

先看一个肉眼可见的**有限玩具模型**：设我们有 **$3$ 个候选判别式** $\{d_1, d_2, d_3\}$ 和 **$2$ 个固定特征** $\{\psi_1, \psi_2\}$。零密度定理告诉我们“每一行（每个特征 $\psi_j$）至多有 $1$ 个坏候选”（标记为 `BAD`，无零点标记为 `OK`）。哪怕对手极其狡猾地把坏候选尽量错开排布：

| 特征 \ 候选判别式 | $d_1$ | $d_2$ | $d_3$ | 该行坏集大小 |
| --- | --- | --- | --- | --- |
| $\psi_1$ | `BAD` | `OK` | `OK` | $1 \le 1$ |
| $\psi_2$ | `OK` | `BAD` | `OK` | $1 \le 1$ |
| **综合结论** | 淘汰 | 淘汰 | **全胜 `OK`！** | 总坏对 $= 2 \lt 3$ |

无论对手怎么摆放，两行总共最多标出 $2 \times 1 = 2$ 个 `BAD`，而我们有 $3$ 列，根据鸽笼原理，**至少有 $3 - 2 = 1$ 列（这里是 $d_3$）在两行同时是 `OK`！**

把玩具模型瞬间放大到一般情形：若有 $K$ 个特征 $\psi_1, \dots, \psi_K$、候选集 $\mathcal{D}$ 大小为 $\lvert\mathcal{D}\rvert$，且零密度定理对每个 $\psi_j$ 给出坏集上界

$$\#\mathcal{B}_j = \#\{d \in \mathcal{D} \colon N(\sigma_0, T;\, \psi_j\chi_d) \ge 1\} \le \sum_{d \in \mathcal{D}} N(\sigma_0, T;\, \psi_j\chi_d) \le \varepsilon\,\lvert\mathcal{D}\rvert.$$

只要选取足够大的候选集规模（使 $\varepsilon \lt \frac{1}{K}$），联合界给出

$$\left\lvert \bigcup_{j = 1}^{K} \mathcal{B}_j \right\rvert \le \sum_{j = 1}^{K} \#\mathcal{B}_j \le K\varepsilon\,\lvert\mathcal{D}\rvert \lt \lvert\mathcal{D}\rvert,$$

因此必存在（甚至**绝大多数**都是！）“好判别式” $d^* \in \mathcal{D} \setminus \bigcup_{j=1}^K \mathcal{B}_j$，使得所有 $L(s, \psi_j\chi_{d^*})$（$j = 1, \dots, K$）在目标右半盒 $\mathcal{R}(\sigma_0, T)$ 内同时无零点！

（这正是[《RH/GRH 证明导览》](../../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md)里用二次扭转制造无零点辅助 $L$-函数的核心算术机制：只要坏密度足够小，哪怕要同时躲开一堆特征的零点，好判别式依然随处可得。）

---

## 7. 小结

- **Möbius 函数 $\mu(n)$** 满足正交性 $\sum_{d\mid n}\mu(d) = \mathbf{1}_{n=1}$（卷积 $\mu * \mathbf{1} = \delta$），立即推出 Möbius 反演 $g = f * \mathbf{1} \iff f = \mu * g$；算例给出 $\varphi(n) = n\prod_{p\mid n}(1 - 1/p)$。
- **Gauss 二次互反律** $\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2}\frac{q-1}{2}}$ 不仅决定二次剩余，更在扭转族中把“模 $d$ 的特征”翻转成“模 $n$ 的周期函数”。
- 本原特征 $\chi \pmod q$ 的高斯和满足可分离性与精确模长 **$\lvert\tau(\chi)\rvert = \sqrt{q}$**，经离散傅里叶展开与正弦求和估计即得 **Pólya–Vinogradov 不等式** $\lvert\sum_{n=M+1}^{M+N}\chi(n)\rvert \le \sqrt{q}\ln q$。
- **Dirichlet 多项式均方定理**给出 $\int_0^T \lvert\sum_{n=1}^N a_n n^{-it}\rvert^2\,\mathrm{d}t = (T + O(N\ln(2N)))\sum_{n=1}^N \lvert a_n\rvert^2$，本质是频率间距 $\ge 1/N$ 导致的非对角相消。
- 乘上 Möbius 平滑逆因子 $M_{X,d}(s)$ 后，$L(s,\psi\chi_d)M_{X,d}(s) = 1 + \sum_{n \gt X/2} \cdots$；配合 Hadamard 三线插值、Jensen 零点计数与二次扭转族二阶矩（对角 $mn=\square$ 反抵消 + 非对角互反律相消），推出零密度上界与坏集鸽笼筛选（存在好 $d^*$ 使一组 $L(s, \psi_j\chi_{d^*})$ 在右半盒内同时无零点）。

---

## 自检问题

**1.** 用 Möbius 反演求出满足 $\sum_{d\mid n} f(d) = \tau(n)$（$\forall\, n \ge 1$，$\tau$ 为约数个数函数）的算术函数 $f(n)$，并在 $n = 12$ 处直接验算！

<details markdown="1"><summary>点击显示答案</summary>

注意到 $\tau(n) = \sum_{d\mid n} 1 = (\mathbf{1} * \mathbf{1})(n)$。既然已知 $g = f * \mathbf{1} = \tau = \mathbf{1} * \mathbf{1}$，由 Möbius 反演两边同卷 $\mu$：

$$f = \mu * \tau = \mu * (\mathbf{1} * \mathbf{1}) = (\mu * \mathbf{1}) * \mathbf{1} = \delta * \mathbf{1} = \mathbf{1}.$$

因此 **$f(n) = 1$ 对一切 $n \ge 1$ 成立**。直接用 $n = 12$ 验算：$\tau(1)=1,\;\tau(2)=2,\;\tau(3)=2,\;\tau(4)=3,\;\tau(6)=4,\;\tau(12)=6$。代入反演公式：

$$f(12) = \sum_{d\mid 12} \mu(d)\tau(12/d) = \mu(1)\tau(12) + \mu(2)\tau(6) + \mu(3)\tau(4) + \mu(4)\tau(3) + \mu(6)\tau(2) + \mu(12)\tau(1)$$

$$= (1)(6) + (-1)(4) + (-1)(3) + (0)(2) + (1)(2) + (0)(1) = 6 - 4 - 3 + 2 = 1!$$

再反向核对：$\sum_{d\mid 12} 1 = \tau(12) = 6$。完全吻合！

</details>

**2.** 利用二次互反律及补充律，亲手计算 Legendre 符号 $\left(\frac{15}{71}\right)$ 与 $\left(\frac{-2}{89}\right)$。

<details markdown="1"><summary>点击显示答案</summary>

**计算 $\left(\frac{15}{71}\right)$**：先利用完全积性拆分 $\left(\frac{15}{71}\right) = \left(\frac{3}{71}\right)\left(\frac{5}{71}\right)$。

- 对 $\left(\frac{3}{71}\right)$：$3 \equiv 3 \pmod 4$ 且 $71 \equiv 3 \pmod 4$，互反律变号：
  $\left(\frac{3}{71}\right) = -\left(\frac{71}{3}\right) = -\left(\frac{2}{3}\right) = -(-1) = +1$。
- 对 $\left(\frac{5}{71}\right)$：$5 \equiv 1 \pmod 4$，互反律不变号：
  $\left(\frac{5}{71}\right) = \left(\frac{71}{5}\right) = \left(\frac{1}{5}\right) = +1$。

相乘得 $\left(\frac{15}{71}\right) = (+1)(+1) = +1$。（直接验证：$21^2 = 441 = 6\times 71 + 15 \equiv 15 \pmod{71}$，确实是二次剩余！）

**计算 $\left(\frac{-2}{89}\right)$**：因为 $89 \equiv 1 \pmod 8$，故 $89 \equiv 1 \pmod 4$ 且 $\frac{89^2 - 1}{8} = \frac{88\times 90}{8} = 11\times 90$ 为偶数：

$$\left(\frac{-2}{89}\right) = \left(\frac{-1}{89}\right)\left(\frac{2}{89}\right) = (-1)^{44}\cdot(-1)^{990} = (+1)(+1) = +1.$$

</details>

**3.** 对模 $5$ 的唯一二次特征 $\chi_5(n) = \left(\frac{n}{5}\right)$（取值 $\chi_5(1)=\chi_5(4)=1,\; \chi_5(2)=\chi_5(3)=-1,\; \chi_5(5)=0$），直接计算高斯和 $\tau(\chi_5)$ 并验证 $\lvert\tau(\chi_5)\rvert = \sqrt{5}$。

<details markdown="1"><summary>点击显示答案</summary>

记 $\zeta = e^{2\pi i/5}$，则 $\zeta + \zeta^2 + \zeta^3 + \zeta^4 = -1$ 且 $\zeta^4 = \bar{\zeta},\; \zeta^3 = \bar{\zeta}^2$。

$$\tau(\chi_5) = \zeta - \zeta^2 - \zeta^3 + \zeta^4 = 2\cos\!\left(\frac{2\pi}{5}\right) - 2\cos\!\left(\frac{4\pi}{5}\right).$$

利用 $\cos\frac{2\pi}{5} = \frac{\sqrt{5}-1}{4}$ 与 $\cos\frac{4\pi}{5} = \frac{-\sqrt{5}-1}{4}$（由 $u = 2\cos\frac{2\pi}{5}$ 满足 $u^2 + u - 1 = 0$，解得 $u = \frac{-1+\sqrt{5}}{2}$；$v = 2\cos\frac{4\pi}{5}$ 是另一根 $\frac{-1-\sqrt{5}}{2}$！）：

$$\tau(\chi_5) = u - v = \frac{-1 + \sqrt{5}}{2} - \frac{-1 - \sqrt{5}}{2} = \sqrt{5}.$$

因此 $\lvert\tau(\chi_5)\rvert = \sqrt{5}$，且因 $\chi_5$ 是偶特征，$\tau(\chi_5)$ 为正实数（这是 Gauss 二次高斯和符号定理的最小正例！）。

</details>

**4.** 在定理 5.1（Dirichlet 多项式均方定理）的证明中，若把 $D(t) = \sum_{n=1}^N a_n n^{-it}$ 换成带有**疏松支撑**的 Dirichlet 多项式 $D(t) = \sum_{k=1}^K b_k (2^k)^{-it}$（频率仅取 $2$ 的幂次），它的均方误差项会从 $O(N\ln(2N))$ 改进到什么量级？写出精确推导！

<details markdown="1"><summary>点击显示答案</summary>

此时不同频率之间的间距不是 $\ge 1/N$，而是常数级：对任意 $1 \le j \neq k \le K$，

$$\lvert\ln(2^k) - \ln(2^j)\rvert = \lvert k - j\rvert \ln 2.$$

完全重复定理 5.1 的证明，非对角误差上界变为

$$2 \sum_{j = 1}^{K} \lvert b_j\rvert^2 \sum_{\substack{1 \le k \le K \\ k \neq j}} \frac{1}{\lvert k - j\rvert\ln 2} \le \frac{4}{\ln 2}\left(\sum_{r = 1}^{K - 1} \frac{1}{r}\right) \sum_{j = 1}^{K} \lvert b_j\rvert^2 \le \frac{4(1 + \ln K)}{\ln 2}\sum_{j = 1}^{K} \lvert b_j\rvert^2.$$

注意到这里最大下标是 $N = 2^K$，故 $\ln K = \ln\log_2 N = O(\ln\ln N)$！误差项从 $O(N\ln N)$ 暴跌到了 **$O(\ln\ln N) = O(\ln K)$**（用锐利 Hilbert 不等式甚至只是常数 $O(1)$！）。这直观说明了为什么频率越稀疏（间距 $\delta_n = \min_{m\neq n}\lvert\lambda_m - \lambda_n\rvert$ 越大），Dirichlet 多项式的正交化时间阈值就越短！

</details>

**5.** 在第 6.3 节的坏集平均论证中，设有 $K = 10$ 个固定特征 $\psi_1, \dots, \psi_{10}$ 和候选判别式集合 $\mathcal{D}$（$\lvert\mathcal{D}\rvert = 1000$）。若零密度定理保证对每个 $\psi_j$ 有 $\sum_{d\in\mathcal{D}} N(\sigma_0, T;\, \psi_j\chi_d) \le 80$，请问至少保证存在多少个“好判别式” $d^* \in \mathcal{D}$ 使得所有 $10$ 个 $L(s, \psi_j\chi_{d^*})$ 同时在盒 $\mathcal{R}(\sigma_0, T)$ 内无零点？

<details markdown="1"><summary>点击显示答案</summary>

对每个 $j \in \{1, \dots, 10\}$，因为零点计数 $N(\sigma_0, T; \psi_j\chi_d)$ 取非负整数值，所以坏判别式集合 $\mathcal{B}_j = \{d \in \mathcal{D} \colon N(\sigma_0, T; \psi_j\chi_d) \ge 1\}$ 满足 Markov 不等式：

$$\#\mathcal{B}_j \le \sum_{d \in \mathcal{D}} N(\sigma_0, T;\, \psi_j\chi_d) \le 80.$$

对全部 $10$ 个特征取并集（联合界）：

$$\left\lvert \bigcup_{j = 1}^{10} \mathcal{B}_j \right\rvert \le \sum_{j = 1}^{10} \#\mathcal{B}_j \le 10 \times 80 = 800.$$

因此，同时对所有 $10$ 个特征都满足 $N(\sigma_0, T; \psi_j\chi_{d^*}) = 0$ 的“好判别式”个数至少为

$$\lvert\mathcal{D}\rvert - \left\lvert \bigcup_{j = 1}^{10} \mathcal{B}_j \right\rvert \ge 1000 - 800 = 200.$$

不仅保证存在，而且至少有 $20\%$ 的候选判别式同时胜出！

</details>

---

## 参考

- T. Apostol, *Introduction to Analytic Number Theory* (Springer UTM), Ch. 2（Möbius 反演）、Ch. 8（高斯和与 Pólya–Vinogradov）、Ch. 9（二次互反律）。
- H. Davenport, *Multiplicative Number Theory* (3rd ed., Springer GTM 74), Ch. 9（高斯和）、Ch. 23（Pólya–Vinogradov 不等式与大筛法）。
- H. L. Montgomery & R. C. Vaughan, *Multiplicative Number Theory I: Classical Theory* (Cambridge Univ. Press), Ch. 9（高斯和与字符和）、Ch. 15（零密度与大筛法入门）。
- H. Iwaniec & E. Kowalski, *Analytic Number Theory* (AMS Colloquium Vol. 53), §3.4（高斯和）、§9.1（Dirichlet 多项式均方与 Hilbert 不等式）、§10.1–§10.3（零密度与 mollifier）、§23（二次扭转族）。
- K. Soundararajan, *Nonvanishing of quadratic Dirichlet $L$-functions at $s = \frac{1}{2}$*, Ann. of Math. 152 (2000), 447–488（二次扭转族 mollifier 与正交性范例）。
