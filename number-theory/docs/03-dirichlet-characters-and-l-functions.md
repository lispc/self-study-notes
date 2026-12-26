# Dirichlet 特征与 Dirichlet $L$-函数

> **路线图位置**：数论与自守形式 第 3 章（第一部分：经典解析数论与 $L$-函数家族）
> **前置知识**：[第 1 章：黎曼 $\zeta$ 函数与欧拉乘积](./01-riemann-zeta-euler-product.md)、[第 2 章：解析延拓、完备化与函数方程](./02-analytic-continuation-functional-equation.md)、有限阿贝尔群与 1 维复表示（[抽象代数第 6 章](../../abstract-algebra/docs/06-group-representations.md)）
> **学习目标**：理解模 $q$ Dirichlet 特征、诱导与本原特征；掌握 $L(s,\chi)$ 的欧拉乘积与延拓；完整算出 $L(1,\chi_4)=\pi/4$ 并与代数几何中圆的 Zeta 函数对接；掌握 Gauss 和、完备化 $\Lambda(s,\chi)$ 与函数方程 $\Lambda(s,\chi)=\varepsilon(\chi)\Lambda(1-s,\bar\chi)$（首次引入**对偶特征 $\bar\chi$**）；理解 Dirichlet 算术级数定理思路与广义黎曼猜想（GRH）。

---

## 1. 一句话总结

**把欧拉乘积里的常数 $1$ 换成周期乘法特征 $\chi(p)$，就得到与 $\zeta(s)$ 平行的一大家族 Dirichlet $L$-函数；它们的完备函数方程第一次把一个函数连到它的“对偶” $L(1-s,\bar\chi)$，同时掌管着算术级数中的素数分布。**

---

## 2. 模 $q$ 乘法群特征与本原特征

### 2.1 从有限群特征到 Dirichlet 特征

设 $q \ge 1$ 为正整数。模 $q$ 的缩剩余系构成一个阶为 $\varphi(q)$（Euler 函数）的有限阿贝尔群 $(\mathbb{Z}/q\mathbb{Z})^\times$。它的一个**特征**（即 1 维复群表示，见[抽象代数第 6 章](../../abstract-algebra/docs/06-group-representations.md)）是指群同态

$$\chi\colon (\mathbb{Z}/q\mathbb{Z})^\times \to \mathbb{C}^\times, \qquad \chi(ab) = \chi(a)\chi(b).$$

由于群阶为 $\varphi(q)$，对任意 $a \in (\mathbb{Z}/q\mathbb{Z})^\times$ 都有 $\chi(a)^{\varphi(q)} = \chi(1) = 1$，因此 $\chi(a)$ 是单位根，特别地 $|\chi(a)| = 1$ 且 $\chi(a)^{-1} = \overline{\chi(a)}$。全体特征在逐点乘法下构成对偶群 $\widehat{(\mathbb{Z}/q\mathbb{Z})^\times}$，它与 $(\mathbb{Z}/q\mathbb{Z})^\times$ 同构（阶也为 $\varphi(q)$），单位元是平凡特征。

特征满足两条基本的**正交关系**：
1. $\sum_{a \in (\mathbb{Z}/q\mathbb{Z})^\times} \chi(a) = \varphi(q)$（若 $\chi$ 平凡）或 $0$（若 $\chi$ 非平凡）。
2. $\sum_{\chi \bmod q} \chi(a) = \varphi(q)$（若 $a \equiv 1\bmod q$）或 $0$（否则）。

（第一条的证明极短：若 $\chi$ 非平凡，取 $b$ 使 $\chi(b)\neq 1$，则 $\chi(b)\sum_a \chi(a) = \sum_a \chi(ba) = \sum_a \chi(a)$，故和必为 $0$；第二条同理，乘以某个 $\chi_1(a)\neq 1$ 即可。）

把特征扩充到全体整数 $\mathbb{Z}$ 就得到**模 $q$ 的 Dirichlet 特征** $\chi\colon \mathbb{Z} \to \mathbb{C}$：

$$\chi(n) = \begin{cases} \chi(n \bmod q), & \gcd(n, q) = 1, \\ 0, & \gcd(n, q) \gt 1. \end{cases}$$

它满足三条特征性属性：(a) 周期为 $q$，即 $\chi(n+q)=\chi(n)$；(b) **完全积性**，即 $\chi(mn)=\chi(m)\chi(n)$ 对所有 $m,n\in\mathbb{Z}$ 成立；(c) $\chi(n)\neq 0 \iff \gcd(n,q)=1$。其中取 $\chi_0(n)=1$（$\gcd(n,q)=1$）的称为**主特征**（principal character），在 $q=1$ 时 $\chi_0 \equiv 1$ 给出普通 $\zeta(s)$。

### 2.2 诱导、导子与本原特征

如果 $d \mid q$，存在自然满同态 $(\mathbb{Z}/q\mathbb{Z})^\times \twoheadrightarrow (\mathbb{Z}/d\mathbb{Z})^\times$。于是任何一个模 $d$ 的 Dirichlet 特征 $\chi_1$ 都可以“拉回”为一个模 $q$ 的 Dirichlet 特征 $\chi$：

$$\chi(n) = \begin{cases} \chi_1(n), & \gcd(n, q) = 1, \\ 0, & \gcd(n, q) \gt 1. \end{cases}$$

此时称 $\chi$ 是由 $\chi_1$ **诱导**（induced）的。能够诱导 $\chi$ 的最小正整数 $d \mid q$ 称为 $\chi$ 的**导子（conductor）**。如果导子等于模数本身（$d = q$），就称 $\chi$ 是**本原特征（primitive character）**。

看两个具体例子就能秒懂：
- 模 $4$ 的主特征 $\chi_{0,4}$ 在奇数处为 $1$、偶数处为 $0$；它其实是被模 $1$ 的平凡特征 $\chi_{0,1}\equiv 1$ 诱导出来的（只多把 $2$ 的倍数改成了 $0$），所以导子为 $1$，**非本原**。
- 模 $4$ 的唯一非平凡特征 $\chi_4$（见第 4 节）不能来自模 $1$ 或模 $2$，所以它是**本原**的。但如果把它当成模 $12$ 的特征 $\chi_{12}(n)$（把 $3$ 的倍数也强行抹成 $0$），$\chi_{12}$ 就有导子 $4 \lt 12$，是非本原的。

### 2.3 奇偶性

由于 $(-1)^2 = 1$，必有 $\chi(-1) \in \{+1, -1\}$。通常记

$$\chi(-1) = (-1)^\kappa, \qquad \kappa \in \{0, 1\}.$$

若 $\chi(-1) = +1$（$\kappa=0$），称 $\chi$ 为**偶特征**（如 $\chi_{0,1}$、$\chi_5(n) = \left(\frac{n}{5}\right)$）；若 $\chi(-1) = -1$（$\kappa=1$），称 $\chi$ 为**奇特征**（如 $\chi_4$）。奇偶性决定完备化时搭配的 $\Gamma$ 因子，本质上就是无穷素点 $\infty$ 处的局部特征行为。

---

## 3. Dirichlet $L$-函数与欧拉乘积

对模 $q$ 的 Dirichlet 特征 $\chi$，定义 **Dirichlet $L$-函数**为

$$L(s, \chi) = \sum_{n=1}^\infty \frac{\chi(n)}{n^s} \qquad (\mathrm{Re}(s) \gt 1).$$

由于 $|\chi(n)| \le 1$，它的收敛性被 $\zeta(\sigma)$ 控制，因此在 $\mathrm{Re}(s) \gt 1$ 上绝对收敛、在 $\mathrm{Re}(s) \ge 1+\delta$ 上一致收敛，是全纯函数。更重要的是，$\chi(n) n^{-s}$ 关于 $n$ 完全积性，仿照[第 1 章](./01-riemann-zeta-euler-product.md)定理 3.1 的截断证明，立刻得到它的**欧拉乘积**：

$$\boxed{\;L(s, \chi) = \sum_{n=1}^\infty \frac{\chi(n)}{n^s} = \prod_{p\in\mathcal{P}} \frac{1}{1 - \chi(p)p^{-s}} \qquad (\mathrm{Re}(s) \gt 1).\;}$$

（在 $p \mid q$ 的有限个素数处 $\chi(p)=0$，对应局部因子退化为 $1$。）与 $\zeta(s)$ 同理，欧拉乘积立刻保证了 **$L(s,\chi)$ 在 $\mathrm{Re}(s) \gt 1$ 上无零点**（因为 $\lvert L(s,\chi)\rvert \ge \zeta(2\sigma)/\zeta(\sigma) \gt 0$）。

### 3.1 本原特征与非本原特征的差距

如果模 $q$ 的 $\chi$ 是由导子为 $d \mid q$ 的本原特征 $\chi_1$ 诱导的，比较两者的欧拉乘积，唯一不同的地方就是那些整除 $q$ 但不整除 $d$ 的素数 $p$：

$$L(s, \chi) = L(s, \chi_1) \prod_{p \mid q,\; p \nmid d} \left(1 - \chi_1(p)p^{-s}\right).$$

多出来的每个因子 $1 - \chi_1(p)p^{-s}$ 是整函数，但在 $\mathrm{Re}(s) = 0$ 上引入了额外的人工零点，从而破坏简洁的函数方程。例如模 $4$ 主特征给出 $L(s,\chi_{0,4}) = (1-2^{-s})\zeta(s)$。因此，谈函数方程与广义黎曼猜想时，我们总是归约到**本原特征**。

### 3.2 非主特征在 $\mathrm{Re}(s)\gt 0$ 的初等延拓

当 $\chi \neq \chi_0$ 为非主特征时，正交关系保证任意连续 $q$ 个整数上 $\chi(n)$ 之和为 $0$，所以部分和 $S(N) = \sum_{n=1}^N \chi(n)$ 一致有界（$|S(N)| \le \varphi(q)$）。用分部求和（Abel 变换）：

$$\sum_{n=M}^N \frac{\chi(n)}{n^s} = \frac{S(N)}{N^s} - \frac{S(M-1)}{M^s} + s \sum_{n=M}^{N-1} S(n)\int_n^{n+1} x^{-s-1}\,\mathrm{d}x.$$

在任意紧致子集 $K \subset \{s\in\mathbb{C}\colon \mathrm{Re}(s)\gt 0\}$ 上，上式趋于 $0$（因为 $\sigma \gt 0$），所以 Dirichlet 级数 $L(s,\chi)$ 本身就在整个右半平面 $\mathrm{Re}(s)\gt 0$ 上条件收敛且**全纯**——特别地，在 $s = 1$ 处**没有极点**，$L(1,\chi)$ 是一个有限的复数！

---

## 4. 核心算例：$\chi_4$、Leibniz 级数与圆的 Zeta 函数

模 $4$ 只有两个特征：主特征 $\chi_{0,4}$ 和唯一非平凡（且本原、奇）特征 $\chi_4$：

$$\chi_4(n) = \begin{cases} +1, & n \equiv 1 \pmod 4, \\ -1, & n \equiv 3 \pmod 4, \\ 0, & 2 \mid n. \end{cases}$$

它对应的 $L$-函数就是经典的交错奇数倒数级数：

$$L(s, \chi_4) = 1 - \frac{1}{3^s} + \frac{1}{5^s} - \frac{1}{7^s} + \cdots = \prod_{p\equiv 1\bmod 4} \frac{1}{1 - p^{-s}} \prod_{p\equiv 3\bmod 4} \frac{1}{1 + p^{-s}}.$$

### 4.1 精确求值：Leibniz 级数 $L(1,\chi_4) = \pi/4$

由上一节可知 $L(s,\chi_4)$ 在 $s=1$ 处收敛。我们直接用几何级数求和来计算它：对任意 $N \ge 1$，

$$\frac{1}{1 + x^2} = \sum_{k=0}^{N-1} (-1)^k x^{2k} + \frac{(-1)^N x^{2N}}{1 + x^2}.$$

在 $[0, 1]$ 上积分：

$$\frac{\pi}{4} = \arctan 1 = \int_0^1 \frac{\mathrm{d}x}{1 + x^2} = \sum_{k=0}^{N-1} \frac{(-1)^k}{2k + 1} + (-1)^N \int_0^1 \frac{x^{2N}}{1 + x^2}\,\mathrm{d}x.$$

余项绝对值满足 $\left\lvert \int_0^1 \frac{x^{2N}}{1+x^2}\,\mathrm{d}x \right\rvert \le \int_0^1 x^{2N}\,\mathrm{d}x = \frac{1}{2N+1} \to 0$。令 $N \to \infty$ 即得

$$\boxed{\;L(1, \chi_4) = 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots = \frac{\pi}{4}.\;} $$

这是一个里程碑式的算例：仅仅知道 $L(1,\chi_4) = \pi/4 \neq 0$，就已经能推出模 $4$ 同余类 $4k+1$ 与 $4k+3$ 里各有无穷多个素数！

### 4.2 与代数几何的遥相呼应：圆的 Zeta 函数

在[代数几何第 4 章：点计数与 Hasse–Weil Zeta 函数](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)中，我们研究单位圆 $C\colon x^2 + y^2 = 1$ 在有限域 $\mathbb{F}_p$ 上的点数 $N_p = |C(\mathbb{F}_p)|$：
- 当 $p = 2$ 时，$x^2+y^2 = (x+y)^2 = 1$ 给出 $x+y=1$，共 $2 = 2 - \chi_4(2)$ 个点。
- 当 $p$ 为奇素数时，从点 $(1,0)$ 做球极投影 $y = t(x-1)$，除 $(1,0)$ 外的点与 $\{t \in \mathbb{F}_p \colon 1 + t^2 \neq 0\}$ 一一对应。方程 $t^2 = -1$ 在 $\mathbb{F}_p$ 中的解个数恰好是 $1 + \left(\frac{-1}{p}\right) = 1 + \chi_4(p)$，因此

$$|C(\mathbb{F}_p)| = 1 + \big(p - (1 + \chi_4(p))\big) = p - \chi_4(p).$$

进一步在 $\mathbb{F}_{p^r}$ 上数点可得 $|C(\mathbb{F}_{p^r})| = p^r - \chi_4(p)^r$（注意 $\chi_4(p)=1$ 时是分裂环面 $\mathbb{G}_m$，$\chi_4(p)=-1$ 时是范为 $1$ 环面，点数分别是 $p^r-1$ 和 $p^r - (-1)^r$）。把局部 Hasse–Weil 因子乘起来，就得到

$$\zeta_C(s) = \prod_{p\in\mathcal{P}} \frac{1 - \chi_4(p)p^{-s}}{1 - p^{1-s}} = \frac{\zeta(s - 1)}{L(s, \chi_4)}.$$

圆的 Hasse–Weil Zeta 函数分子是移位的 $\zeta(s-1)$，分母正好就是我们的 $L(s,\chi_4)$！而在下一章中，我们还会看到同一个 $L(s,\chi_4)$ 再次现身于高斯整数域的 Dedekind $\zeta$ 函数 $\zeta_{\mathbb{Q}(i)}(s) = \zeta(s)L(s,\chi_4)$ 中。

---

## 5. Gauss 和、完备化与函数方程（对偶特征登场）

### 5.1 Gauss 和与模长 $|\tau(\chi)| = \sqrt{q}$

要给 $L(s,\chi)$ 做类似 Jacobi $\theta$ 的 Poisson 求和，必须把周期乘法特征 $\chi(n)$ 展开成加法特征 $e^{2\pi i an/q}$ 的线性组合——这就是模 $q$ 有限傅里叶变换。定义 $\chi$ 的 **Gauss 和**：

$$\tau(\chi) = \sum_{a=1}^q \chi(a)\, e^{2\pi i a/q}.$$

**定理 5.1**（Gauss 和的基本性质）
设 $\chi$ 为模 $q$ 的**本原** Dirichlet 特征，则：
1. 对任意整数 $n \in \mathbb{Z}$，有 $\sum_{a=1}^q \chi(a) e^{2\pi i an/q} = \overline{\chi(n)}\,\tau(\chi)$。
2. $\lvert \tau(\chi) \rvert = \sqrt{q}$，且 $\tau(\chi)\tau(\bar\chi) = \chi(-1)q = (-1)^\kappa q$。

**证明**：
1. 记左端为 $S(n)$。若 $\gcd(n,q)=1$，作变量替换 $b \equiv an \pmod q$，则 $\chi(a) = \chi(b)\overline{\chi(n)}$，立得 $S(n) = \overline{\chi(n)}\tau(\chi)$。若 $\gcd(n,q) \gt 1$，需证 $S(n) = 0$。令 $d = q/\gcd(n,q) \lt q$。因为 $\chi$ 本原（导子为 $q$），它不能通过 $(\mathbb{Z}/q\mathbb{Z})^\times \to (\mathbb{Z}/d\mathbb{Z})^\times$ 分解，故存在 $c$ 满足 $\gcd(c,q)=1$、$c \equiv 1 \pmod d$ 且 $\chi(c) \neq 1$。注意到 $cn \equiv n \pmod q$，替换 $a \mapsto ca$ 得

$$\chi(c) S(n) = \sum_{a=1}^q \chi(ca) e^{2\pi i (ca)n/q} = \sum_{a=1}^q \chi(ca) e^{2\pi i an/q} = S(n).$$

   因为 $\chi(c) \neq 1$，必有 $S(n) = 0 = \overline{\chi(n)}\tau(\chi)$。

2. 对 $n = 1, \dots, q$ 求 $|S(n)|^2$ 之和，用两种方式计算：
   - 利用 (1)：$\sum_{n=1}^q |S(n)|^2 = |\tau(\chi)|^2 \sum_{n=1}^q |\chi(n)|^2 = \varphi(q)\,|\tau(\chi)|^2$。
   - 直接展开：$\sum_{a,b=1}^q \chi(a)\overline{\chi(b)} \sum_{n=1}^q e^{2\pi i (a-b)n/q} = \sum_{a,b=1}^q \chi(a)\overline{\chi(b)}\, q\delta_{a,b} = q\varphi(q)$。

   约去 $\varphi(q)$ 得 $|\tau(\chi)|^2 = q$，即 $|\tau(\chi)| = \sqrt{q}$。最后，对 $\tau(\chi)$ 取共轭并用 $a \mapsto -a$ 替换：

$$\overline{\tau(\chi)} = \sum_{a=1}^q \bar\chi(a) e^{-2\pi i a/q} = \sum_{a=1}^q \bar\chi(-a) e^{2\pi i a/q} = \chi(-1)\tau(\bar\chi),$$

   故 $\tau(\chi)\tau(\bar\chi) = \chi(-1)|\tau(\chi)|^2 = \chi(-1)q$。$\square$

顺手验算 $\chi_4$（$q=4, \kappa=1$）：$\tau(\chi_4) = 1\cdot e^{i\pi/2} + (-1)\cdot e^{3i\pi/2} = i - (-i) = 2i$，确实 $|\tau(\chi_4)| = 2 = \sqrt{4}$ 且 $\tau(\chi_4)^2 = -4 = (-1)^1 \cdot 4$！

### 5.2 完备化与函数方程的推导

设 $\chi$ 为模 $q$ 的本原特征（$q \gt 1$，从而 $\chi$ 非平凡且 $\chi(0)=0$），奇偶性 $\chi(-1)=(-1)^\kappa$（$\kappa\in\{0,1\}$）。定义完备化 Dirichlet $L$-函数：

$$\Lambda(s, \chi) = \left(\frac{q}{\pi}\right)^{(s+\kappa)/2} \Gamma\!\left(\frac{s+\kappa}{2}\right) L(s, \chi).$$

定义**根数（root number）**

$$\varepsilon(\chi) = \frac{\tau(\chi)}{i^\kappa \sqrt{q}},$$

由定理 5.1 知 $|\varepsilon(\chi)| = 1$。我们现在推出完整的函数方程：

$$\boxed{\;\Lambda(s, \chi) = \varepsilon(\chi)\,\Lambda(1 - s, \bar\chi).\;}$$

**推导（按奇偶分两种情况，核心都是带特征的 Jacobi $\theta$ 函数）**：

首先注意，对定理 5.1(1) 取 $\chi \mapsto \bar\chi$ 并移项，就把 $\chi(n)$ 展开成指数和：

$$\chi(n) = \frac{1}{\tau(\bar\chi)} \sum_{a=1}^q \bar\chi(a)\, e^{2\pi i an/q} \qquad (\forall\, n \in \mathbb{Z}).$$

- **情形一：偶特征（$\kappa = 0$）**。令 $\vartheta(t,\chi) = \sum_{n=-\infty}^\infty \chi(n) e^{-\pi n^2 t/q} = 2\sum_{n=1}^\infty \chi(n) e^{-\pi n^2 t/q}$（因 $\chi(0)=0$ 且 $\chi(-n)=\chi(n)$）。由 Mellin 变换，$x = \pi n^2 t/q$ 给出

$$\Lambda(s, \chi) = \frac{1}{2}\int_0^\infty \vartheta(t,\chi)\, t^{s/2}\,\frac{\mathrm{d}t}{t} \qquad (\mathrm{Re}(s)\gt 1).$$

  将 $\chi(n)$ 代入并应用 Poisson 求和于 $h_a(x) = e^{-\pi t x^2/q + 2\pi i ax/q}$（其傅里叶变换为 $\hat{h}_a(k) = \sqrt{q/t}\, e^{-\pi (qk-a)^2/(qt)}$）：

$$\vartheta(t,\chi) = \frac{1}{\tau(\bar\chi)} \sqrt{\frac{q}{t}} \sum_{a=1}^q \bar\chi(a) \sum_{k=-\infty}^\infty e^{-\pi(qk-a)^2/(qt)}.$$

  令 $m = qk - a$；当 $k \in \mathbb{Z}$ 且 $a$ 取遍 $1,\dots,q$ 时，$m$ 恰好不重不漏地取遍全体整数 $\mathbb{Z}$，且 $\bar\chi(a) = \bar\chi(-m) = \bar\chi(m)$（因为偶！）。再由 $\tau(\chi)\tau(\bar\chi) = q$ 得 $\frac{\sqrt{q}}{\tau(\bar\chi)} = \frac{\tau(\chi)}{\sqrt{q}} = \varepsilon(\chi)$，故

$$\vartheta(t, \chi) = \frac{\varepsilon(\chi)}{\sqrt{t}}\, \vartheta\!\left(\frac{1}{t}, \bar\chi\right).$$

  由于 $\chi(0)=0$，$\vartheta(t,\chi)$ 和 $\vartheta(1/t,\bar\chi)$ 在 $t \to \infty$ 和 $t \to 0^+$ 两端都**指数衰减**（没有常数项，所以不产生极点！）。因此 $\Lambda(s,\chi)$ 是**整函数**！在 Mellin 积分中做换元 $t = 1/u$ 立得

$$\Lambda(s,\chi) = \frac{1}{2}\int_0^\infty \varepsilon(\chi) u^{1/2}\vartheta(u,\bar\chi)\, u^{-s/2}\,\frac{\mathrm{d}u}{u} = \varepsilon(\chi)\,\Lambda(1-s,\bar\chi).$$

- **情形二：奇特征（$\kappa = 1$）**。令 $\vartheta_1(t,\chi) = \sum_{n=-\infty}^\infty n\chi(n) e^{-\pi n^2 t/q} = 2\sum_{n=1}^\infty n\chi(n) e^{-\pi n^2 t/q}$（注意到 $n\chi(n)$ 是偶函数！）。做 Mellin 变换得

$$\Lambda(s,\chi) = \frac{1}{2}\int_0^\infty \vartheta_1(t,\chi)\, t^{(s+1)/2}\,\frac{\mathrm{d}t}{t} \qquad (\mathrm{Re}(s)\gt 1).$$

  对 $x e^{-\pi t x^2/q + 2\pi i ax/q}$ 做傅里叶变换（利用 $\widehat{x g}(\xi) = \frac{i}{2\pi}\hat{g}'(\xi)$），得 $\hat{h}_a(k) = -i\frac{q^{1/2}}{t^{3/2}}(qk-a)e^{-\pi(qk-a)^2/(qt)}$。同样令 $m = qk - a$，利用奇特征 $\bar\chi(a) = \bar\chi(-m) = -\bar\chi(m)$ 与 $\tau(\chi)\tau(\bar\chi) = -q$（从而 $\frac{i\sqrt{q}}{\tau(\bar\chi)} = \frac{\tau(\chi)}{i\sqrt{q}} = \varepsilon(\chi)$），得到

$$\vartheta_1(t,\chi) = \varepsilon(\chi)\, t^{-3/2}\, \vartheta_1\!\left(\frac{1}{t}, \bar\chi\right).$$

  这同样证明 $\Lambda(s,\chi)$ 是**整函数**，且换元 $t=1/u$ 立刻给出

$$\Lambda(s,\chi) = \varepsilon(\chi)\,\frac{1}{2}\int_0^\infty u^{3/2}\vartheta_1(u,\bar\chi)\, u^{-(s+1)/2}\,\frac{\mathrm{d}u}{u} = \varepsilon(\chi)\,\Lambda(1-s,\bar\chi). \quad \square$$

> **核心概念里程碑：对偶表示第一次登场！**
> 在 $\zeta(s)$ 中，$\Lambda(s)=\Lambda(1-s)$ 把函数连回自身。而当 $\chi$ 取复数值（即 $\bar\chi \neq \chi$，例如模 $5$ 的 4 阶特征 $\chi(2)=i$）时，函数方程把 $\Lambda(s,\chi)$ 连到的是它的**共轭特征 / 对偶表示** $\bar\chi$ 对应的 $\Lambda(1-s,\bar\chi)$！在[第 8 章](./08-cuspidal-automorphic-representations.md)的 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 自守表示中，这一结构将升格为 $\Lambda(s,\pi) = \varepsilon(s,\pi)\Lambda(1-s,\tilde\pi)$，其中 $\tilde\pi$ 正是 $\pi$ 的对偶（逆步）表示。

我们顺便用 $\chi_4$ 检验函数方程：$\chi_4$ 是实奇特征（$\bar\chi_4 = \chi_4, \kappa=1, q=4, \tau(\chi_4)=2i$），根数为 $\varepsilon(\chi_4) = \frac{2i}{i\sqrt{4}} = +1$，故 $\Lambda(s,\chi_4) = \Lambda(1-s,\chi_4)$。代入 $s = 1$：

$$\Lambda(1,\chi_4) = \frac{4}{\pi}\Gamma(1) L(1,\chi_4) = \frac{4}{\pi}\cdot 1 \cdot \frac{\pi}{4} = 1,$$

由此立刻预测 $L(0,\chi_4) = \Lambda(0,\chi_4) / \big((4/\pi)^{1/2}\Gamma(1/2)\big) = 1/2$（与经典的 Bernoulli 公式 $L(0,\chi) = -\frac{1}{q}\sum_{a=1}^q a\chi(a) = -\frac{1}{4}(1 - 3) = \frac{1}{2}$ 完全一致！）。

---

## 6. Dirichlet 算术级数定理与广义黎曼猜想

### 6.1 Dirichlet 定理的核心思路

**Dirichlet 算术级数定理**（1837）：若正整数 $a, q$ 互素（$\gcd(a,q)=1$），则等差数列 $a, a+q, a+2q, \dots$ 中有无穷多个素数。

Dirichlet 的突破性想法正是引入特征的正交性把素数“筛选”进同余类 $p \equiv a \pmod q$：对 $\sigma \gt 1$，利用 $\frac{1}{\varphi(q)}\sum_{\chi\bmod q} \bar\chi(a)\chi(p) = \delta_{p\equiv a\bmod q}$，

$$\sum_{p\equiv a\bmod q} \frac{1}{p^\sigma} = \frac{1}{\varphi(q)} \sum_{\chi\bmod q} \bar\chi(a) \sum_{p\in\mathcal{P}} \frac{\chi(p)}{p^\sigma} = \frac{1}{\varphi(q)} \ln L(\sigma, \chi_0) + \frac{1}{\varphi(q)} \sum_{\chi \neq \chi_0} \bar\chi(a) \ln L(\sigma, \chi) + O(1),$$

其中高次素数幂项 $\sum_{p, k\ge 2} \frac{1}{kp^{k\sigma}}$ 一致有界（已吸收进 $O(1)$）。当 $\sigma \to 1^+$ 时，主特征项 $\ln L(\sigma,\chi_0) = \ln\zeta(\sigma) + O(1) \to +\infty$。如果每个非主特征都满足 **$L(1,\chi) \neq 0$**，那么所有 $\ln L(\sigma,\chi)$（$\chi\neq\chi_0$）在 $\sigma \to 1^+$ 时都保持有界，于是

$$\sum_{p\equiv a\bmod q} \frac{1}{p^\sigma} \xrightarrow{\sigma\to 1^+} +\infty,$$

从而 $p\equiv a\bmod q$ 的素数不仅无穷多，而且倒数之和也发散！

因此整个定理最关键的瓶颈只剩下一个命题：**对所有非主特征 $\chi$，都有 $L(1,\chi) \neq 0$。**
- **复特征（$\chi \neq \bar\chi$）非常容易**：注意到 $F(s) = \prod_{\chi\bmod q} L(s,\chi)$ 的对数 $\ln F(s) = \varphi(q)\sum_{p^k\equiv 1\bmod q} \frac{1}{kp^{ks}} \ge 0$（对实 $\sigma \gt 1$），所以 $F(\sigma) \ge 1$！如果某个非实特征 $\chi$ 满足 $L(1,\chi)=0$，则共轭特征也满足 $L(1,\bar\chi)=0$，给 $F(s)$ 带来至少二阶零点，这足以压倒主特征 $L(s,\chi_0)$ 的一阶极点，导致 $F(\sigma) \to 0$，与 $F(\sigma)\ge 1$ 矛盾！
- **实特征（$\chi = \bar\chi \neq \chi_0$）需要多一步巧思**：此时 $F(s)$ 最多有一个零点抵消一个极点，不能直接矛盾。经典证明是观察 $G(s) = \zeta(s)L(s,\chi) = \prod_p \frac{1}{(1-p^{-s})(1-\chi(p)p^{-s})}$ 的所有 Dirichlet 系数都**非负**，而且在完全平方数 $n=m^2$ 处系数 $\ge 1$（在第 4 章中我们会认出它就是某二次域的 $\zeta_K(s)$！），据此反证若 $L(1,\chi)=0$，则 $G(s)$ 在全平面全纯，与 Landau 定理（非负 Dirichlet 级数在收敛横坐标处必有奇点）和 $G(1/2) \ge \sum_{m=1}^\infty m^{-1} = +\infty$ 矛盾！

### 6.2 广义黎曼猜想（GRH）

对于任意本原 Dirichlet 特征 $\chi$，从函数方程 $\Lambda(s,\chi) = \varepsilon(\chi)\Lambda(1-s,\bar\chi)$ 与 $\mathrm{Re}(s)\gt 1$ 无零点可知：
- 当 $\mathrm{Re}(s) \lt 0$ 时，$L(s,\chi)$ 的零点全部来自 $\Gamma\!\left(\frac{s+\kappa}{2}\right)$ 的极点，即 $s = -\kappa, -\kappa-2, -\kappa-4, \dots$（偶特征为 $0,-2,-4,\dots$；奇特征为 $-1,-3,-5,\dots$），这些是**平凡零点**。
- 所有**非平凡零点**都在临界带 $0 \le \mathrm{Re}(s) \le 1$ 内，且与 $\Lambda(s,\chi)$ 的零点完全重合。

**广义黎曼猜想（Generalized Riemann Hypothesis, GRH）**：
对每一个本原 Dirichlet 特征 $\chi$，$L(s,\chi)$ 的所有非平凡零点都位于临界线 $\mathrm{Re}(s) = \frac{1}{2}$ 上。

与 RH 之于 $\pi(x)$ 类似，GRH 给出了算术级数素数定理的最优误差估计（对所有 $\gcd(a,q)=1$）：

$$\pi(x; q, a) = \frac{\mathrm{Li}(x)}{\varphi(q)} + O\!\left(\sqrt{x}\ln(qx)\right),$$

这在密码学（如寻找最小二次非剩余、素性测试）和解析数论中都有极其广泛的推论。

| 性质 | $\zeta(s)$ | 本原非主 Dirichlet $L(s,\chi)$（模 $q$） |
| --- | --- | --- |
| 欧拉乘积 | $\prod_p (1-p^{-s})^{-1}$ | $\prod_p (1-\chi(p)p^{-s})^{-1}$ |
| 极点 | $s=1$ 简单极点 | **整函数**（无极点） |
| 完备化因子 | $\pi^{-s/2}\Gamma(s/2)$ | $(q/\pi)^{(s+\kappa)/2}\Gamma((s+\kappa)/2)$ |
| 函数方程 | $\Lambda(s)=\Lambda(1-s)$ | $\Lambda(s,\chi)=\varepsilon(\chi)\Lambda(1-s,\bar\chi)$ |
| 平凡零点 | $-2,-4,-6,\dots$ | $-\kappa,-\kappa-2,-\kappa-4,\dots$ |
| 对应猜想 | RH：非平凡零点在 $\mathrm{Re}(s)=1/2$ | GRH：非平凡零点在 $\mathrm{Re}(s)=1/2$ |

---

## 7. 小结

1. Dirichlet 特征 $\chi\colon \mathbb{Z}\to\mathbb{C}$ 是模 $q$ 乘法群 $(\mathbb{Z}/q\mathbb{Z})^\times$ 的 1 维复表示向 $\mathbb{Z}$ 的扩充；按最小诱导模数（导子）可归约为**本原特征**，并按 $\chi(-1)=(-1)^\kappa$ 分为偶（$\kappa=0$）与奇（$\kappa=1$）。
2. $L(s,\chi) = \sum_{n=1}^\infty \chi(n)n^{-s} = \prod_p(1-\chi(p)p^{-s})^{-1}$ 在 $\mathrm{Re}(s)\gt 1$ 绝对收敛且无零点；非主特征的 $L(s,\chi)$ 在 $\mathrm{Re}(s)\gt 0$ 上条件收敛且无极点。
3. 核心算例 $\chi_4$ 给出 $L(1,\chi_4) = 1-\frac{1}{3}+\frac{1}{5}-\cdots = \frac{\pi}{4}$，且与圆的 Hasse–Weil Zeta 函数 $\zeta_C(s)=\zeta(s-1)/L(s,\chi_4)$ 直接相连。
4. 本原特征的 Gauss 和满足 $|\tau(\chi)|=\sqrt{q}$；完备化函数 $\Lambda(s,\chi)$ 为整函数，满足 $\Lambda(s,\chi)=\varepsilon(\chi)\Lambda(1-s,\bar\chi)$（首次出现对偶表示 $\bar\chi$）。
5. $L(1,\chi)\neq 0$ 是 Dirichlet 算术级数定理的关键；GRH 断言所有本原 $L(s,\chi)$ 的非平凡零点都在 $\mathrm{Re}(s)=1/2$ 上。

---

## 自检问题

**1.** 写出模 $5$ 的全部 $4$ 个 Dirichlet 特征 $\chi\colon (\mathbb{Z}/5\mathbb{Z})^\times \to \mathbb{C}^\times$（提示：$2$ 是模 $5$ 的原根），判断它们的奇偶性与本原性，并找出其中的复特征对 $\{\chi, \bar\chi\}$。

<details markdown="1"><summary>点击显示答案</summary>

$(\mathbb{Z}/5\mathbb{Z})^\times = \langle 2 \rangle \cong \mathbb{Z}/4\mathbb{Z}$，元素依次为 $2^0\equiv 1, 2^1\equiv 2, 2^2\equiv 4\equiv -1, 2^3\equiv 3$。特征由 $\chi(2) \in \{1, -1, i, -i\}$ 唯一确定：

- $\chi_0$：$\chi_0(2)=1$，值 $(1,1,1,1)$ 于 $(1,2,3,4)$。$\chi_0(-1)=\chi_0(4)=1$（偶）；由模 $1$ 平凡特征诱导（**非本原**，导子 $1$）。
- $\chi_5$：$\chi_5(2)=-1$，值 $(1,-1,-1,1)$ 于 $(1,2,3,4)$。$\chi_5(-1)=1$（偶）；**本原**（即 Legendre 符号 $\left(\frac{\cdot}{5}\right)$）。
- $\psi$：$\psi(2)=i$，值 $(1,i,-i,-1)$ 于 $(1,2,3,4)$。$\psi(-1)=\psi(4)=i^2=-1$（奇）；**本原**。
- $\bar\psi$：$\bar\psi(2)=-i$，值 $(1,-i,i,-1)$ 于 $(1,2,3,4)$。$\bar\psi(-1)=-1$（奇）；**本原**。

$\{\psi, \bar\psi\}$ 是一对共轭复特征（$\psi \neq \bar\psi$），在函数方程中互相配对：$\Lambda(s,\psi) = \varepsilon(\psi)\Lambda(1-s,\bar\psi)$。

</details>

**2.** 设 $\chi_{12}$ 是由模 $4$ 本原特征 $\chi_4$ 诱导的模 $12$ 特征。写出 $L(s,\chi_{12})$ 与 $L(s,\chi_4)$ 的关系，并求 $L(1,\chi_{12})$。

<details markdown="1"><summary>点击显示答案</summary>

整除 $12$ 但不整除 $4$ 的素数只有 $p = 3$。因此

$$L(s, \chi_{12}) = \left(1 - \chi_4(3)\cdot 3^{-s}\right) L(s, \chi_4) = \left(1 + 3^{-s}\right) L(s, \chi_4).$$

由于 $\chi_4(3) = -1$，在 $s = 1$ 处代入 $L(1,\chi_4) = \pi/4$ 得

$$L(1, \chi_{12}) = \left(1 + \frac{1}{3}\right)\frac{\pi}{4} = \frac{4}{3}\cdot \frac{\pi}{4} = \frac{\pi}{3}.$$

</details>

**3.** 对于第 1 题中模 $5$ 的实偶特征 $\chi_5$，直接计算 Gauss 和 $\tau(\chi_5)$，验证 $|\tau(\chi_5)|=\sqrt{5}$ 和 $\varepsilon(\chi_5) = 1$。

<details markdown="1"><summary>点击显示答案</summary>

记 $\zeta_5 = e^{2\pi i/5}$。因为 $\chi_5(1)=\chi_5(4)=1$ 且 $\chi_5(2)=\chi_5(3)=-1$：

$$\tau(\chi_5) = \zeta_5 + \zeta_5^4 - \zeta_5^2 - \zeta_5^3 = 2\cos\!\left(\frac{2\pi}{5}\right) - 2\cos\!\left(\frac{4\pi}{5}\right).$$

利用 $1 + \zeta_5 + \zeta_5^2 + \zeta_5^3 + \zeta_5^4 = 0$，记 $u = \zeta_5 + \zeta_5^4$、$v = \zeta_5^2 + \zeta_5^3$，则 $u + v = -1$ 且 $uv = \zeta_5^3 + \zeta_5^4 + \zeta_5 + \zeta_5^2 = -1$。因此 $u, v$ 是方程 $t^2 + t - 1 = 0$ 的两根，且 $u = 2\cos(2\pi/5) \gt 0 \gt v = 2\cos(4\pi/5)$，故

$$u = \frac{-1+\sqrt{5}}{2}, \qquad v = \frac{-1-\sqrt{5}}{2}, \qquad \tau(\chi_5) = u - v = \sqrt{5}.$$

于是 $|\tau(\chi_5)| = \sqrt{5}$，且因 $\kappa = 0$，根数 $\varepsilon(\chi_5) = \frac{\tau(\chi_5)}{i^0\sqrt{5}} = +1$。

</details>

**4.** 为什么对任意模 $q$ 的本原特征 $\chi$，函数方程 $\Lambda(s,\chi)=\varepsilon(\chi)\Lambda(1-s,\bar\chi)$ 与自身再次复合（应用两次）不会产生矛盾？请直接验算 $\varepsilon(\chi)\varepsilon(\bar\chi) = 1$。

<details markdown="1"><summary>点击显示答案</summary>

对函数方程再作用一次（把 $(s,\chi)$ 替换为 $(1-s,\bar\chi)$）：

$$\Lambda(s,\chi) = \varepsilon(\chi)\Lambda(1-s,\bar\chi) = \varepsilon(\chi)\varepsilon(\bar\chi)\Lambda(s,\chi).$$

一致性要求 $\varepsilon(\chi)\varepsilon(\bar\chi) = 1$。直接用定理 5.1(2) 验证（注意到 $\chi$ 与 $\bar\chi$ 有相同的奇偶性 $\kappa$）：

$$\varepsilon(\chi)\varepsilon(\bar\chi) = \frac{\tau(\chi)}{i^\kappa \sqrt{q}}\cdot \frac{\tau(\bar\chi)}{i^\kappa \sqrt{q}} = \frac{\tau(\chi)\tau(\bar\chi)}{i^{2\kappa} q} = \frac{(-1)^\kappa q}{(-1)^\kappa q} = 1.$$

如果函数方程里漏掉了 $i^\kappa$，奇特征就会得出 $-1$ 而产生矛盾——$i^\kappa$ 恰好保证了根数满足对偶自洽性。

</details>

**5.** 试说明：对于实非主特征 $\chi$，乘积 $G(s) = \zeta(s)L(s,\chi)$ 的 Dirichlet 级数系数 $a_n = \sum_{d\mid n}\chi(d)$ 都是非负整数，且当 $n = m^2$ 为完全平方数时 $a_n \ge 1$。

<details markdown="1"><summary>点击显示答案</summary>

因为 $\chi$ 是完全积性函数，卷积 $a_n = \sum_{d\mid n}\chi(d)$ 是积性函数。只要对任意素数幂 $n = p^k$ 验证即可：

$$a_{p^k} = \sum_{j=0}^k \chi(p)^j = \begin{cases} k + 1, & \chi(p) = +1, \\ 1, & \chi(p) = 0, \\ 1, & \chi(p) = -1 \text{ 且 } k \text{ 为偶数}, \\ 0, & \chi(p) = -1 \text{ 且 } k \text{ 为奇数}. \end{cases}$$

可见对一切素数幂都有 $a_{p^k} \ge 0$，且当 $k$ 为偶数时 $a_{p^k} \ge 1$。由积性知，对所有正整数 $n$ 都有 $a_n \ge 0$；当 $n = m^2$ 时所有素因子指数 $k$ 皆为偶数，故 $a_{m^2} \ge 1$。顺便注意：在下一章中，这些系数 $a_n$ 恰好就是对应二次域 $\mathcal{O}_K$ 中范数为 $n$ 的理想个数！

</details>

---

## 参考

- Davenport, *Multiplicative Number Theory*, 第 4 章（Dirichlet 特征与 $L(1,\chi)\neq 0$）、第 9 章（Gauss 和与 Dirichlet $L$-函数的函数方程）。
- Iwaniec & Kowalski, *Analytic Number Theory*, 第 3–4 章（特征、Gauss 和、函数方程）与第 5 章（GRH）。
- Apostol, *Introduction to Analytic Number Theory*, 第 6–7 章（Dirichlet 特征与算术级数定理）与第 12 章（$L(s,\chi)$ 的函数方程）。
- Serre, *A Course in Arithmetic*, 第 VI 章（用 $L(s,\chi)$ 证明算术级数定理的优雅短篇）。
