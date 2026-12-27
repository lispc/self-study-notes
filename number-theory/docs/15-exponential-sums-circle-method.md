# 指数和与 Hardy–Littlewood 圆法

> **路线图位置**：数论与自守形式 · 第二篇（解析数论与加性数论）· 第 15 章
> **前置知识**：[第 1 章 黎曼 $\zeta$ 函数与欧拉乘积](./01-riemann-zeta-euler-product.md)、[第 2s 章 经典素数定理](./02s-pnt-perron-zero-free-landau.md)、[第 3 章 Dirichlet 特征与 $L$-函数](./03-dirichlet-characters-and-l-functions.md)、[第 3s 章 Möbius 反演、二次互反律与二次扭转零密度](./03s-mobius-reciprocity-zero-density.md)、[第 13 章 大筛法、Vaughan 恒等式与 Bombieri–Vinogradov 定理](./13-large-sieve-vaughan-bombieri-vinogradov.md)；本科复变函数与傅里叶分析。
> **学习目标**：掌握 Hardy–Littlewood 圆法把加性丢番图计数改写为圆周积分的框架，以及主弧/劣弧划分的定量逻辑；掌握三大经典指数和工具——Weyl 差分法（含二次和完整推导）、van der Corput A/B 过程、Kloosterman 和与 Weil 界；完整推导 Waring 问题与 Vinogradov 三素数定理的主弧奇异级数、奇异积分与劣弧估计（调用 Vaughan 恒等式），并看清为何圆法轻松攻克三元问题却在二元哥德巴赫猜想前止步。

---

## 1. 一句话总结

**如果说[第 12–14 章](./14-chen-theorem-switching-principle.md)的筛法是靠“整除性组合筛选”逼近哥德巴赫猜想，那么 Hardy–Littlewood 圆法则是加性数论的另一座主峰：它用单位圆上的正交积分 $\int_0^1 e(\alpha m)\,\mathrm{d}\alpha = \mathbf{1}_{m=0}$ 把整数解计数精确翻译成振荡指数和的积分，将圆周拆成“靠近有理点、共振强烈的主弧”与“噪声相互抵消的劣弧”，一举攻克 Waring 问题与 Vinogradov 三素数定理（弱哥德巴赫猜想）。**

---

## 2. 圆法总框架：正交性、主弧与劣弧

全章采用解析数论标准记号 $e(x) := e^{2\pi i x}$。它的基本魔术是圆周 $\mathbb{T} = \mathbb{R}/\mathbb{Z}$ 上的正交关系：

$$\int_0^1 e(\alpha m)\,\mathrm{d}\alpha = \begin{cases} 1, & m = 0, \\ 0, & m \in \mathbb{Z}\setminus\{0\}. \end{cases}$$

### 2.1 把加性计数变成圆周积分

设 $\mathcal{A} \subseteq \{1, 2, \dots, N\}$ 是某个我们关心的整数集合（例如 $k$ 次幂 $\{m^k\}$，或带 $\Lambda(n)$ 权的素数集合），定义对应的**指数和生成函数**：

$$S(\alpha) := \sum_{n \in \mathcal{A}} a_n e(\alpha n).$$

于是整数 $N$ 表为 $s$ 个 $\mathcal{A}$ 中元素之和的（加权）表示个数 $R_s(N)$ 精确等于：

$$R_s(N) = \sum_{\substack{n_1,\dots,n_s \in \mathcal{A} \\ n_1+\cdots+n_s = N}} a_{n_1}\cdots a_{n_s} = \int_0^1 S(\alpha)^s e(-\alpha N)\,\mathrm{d}\alpha.$$

### 2.2 Dirichlet 逼近定理与主弧/劣弧划分

并不是所有 $\alpha \in [0,1]$ 都对这个积分有同等贡献！当 $\alpha$ 极其接近分母很小的有理数 $a/q$（如 $\alpha = 0, 1/2, 1/3, 2/3, \dots$）时，序列 $e(\alpha n)$ 会按周期 $q$ 强烈**同相共振**，$\lvert S(\alpha)\rvert$ 急剧隆起成尖峰；而在远离所有小分母有理数的区域，相位 $2\pi\alpha n$ 像伪随机角一样在单位圆上均匀散布，产生剧烈的**相消干涉（cancellation）**。

这一直觉由 **Dirichlet 逼近定理**定量化：对任意实数 $\alpha$ 与参数 $Q \ge 1$，存在整数 $1 \le q \le Q$ 与 $a$（$\gcd(a,q)=1$）使得

$$\left\lvert \alpha - \frac{a}{q} \right\rvert \le \frac{1}{qQ}.$$

（证明见[第 20 章](./20-diophantine-approximation-transcendence.md)抽屉原理。）

在圆法中，我们选定一个远小于 $Q$ 的截断阈值 $P$（例如 $P = (\ln N)^A$ 或 $P = N^{\delta}$），把单位圆 $[1/Q,\, 1+1/Q]$ 划分为两块互不相交的集合：

- **主弧（major arcs）$\mathfrak{M}$**：所有落在小分母有理数邻域内的尖峰区间之并，

$$\mathfrak{M} := \bigcup_{1 \le q \le P} \bigcup_{\substack{1 \le a \le q \\ \gcd(a,q)=1}} \mathfrak{M}(q,a), \qquad \mathfrak{M}(q,a) := \left\{\alpha \colon \left\lvert \alpha - \frac{a}{q} \right\rvert \le \frac{1}{qQ}\right\}.$$

只要 $2P \lt Q$，各主弧两两不交：因为对不同的 $a/q \ne a'/q'$（$q,q' \le P$），有 $\lvert a/q - a'/q' \rvert \ge \frac{1}{qq'} \gt \frac{1}{qQ} + \frac{1}{q'Q}$。

- **劣弧（minor arcs）$\mathfrak{m}$**：补集 $\mathfrak{m} := [1/Q,\, 1+1/Q] \setminus \mathfrak{M}$。由 Dirichlet 逼近定理，任意 $\alpha \in \mathfrak{m}$ 都接近某个分母落在**中等区间** $P \lt q \le Q$ 的有理数 $a/q$，满足 $\lvert \alpha - a/q \rvert \le \frac{1}{qQ} \le \frac{1}{q^2}$。

### 2.3 为何三元可行、二元哥德巴赫被卡死？

圆法的标准杀招是用 $L^\infty$-$L^2$ 拆分来碾压劣弧：

$$\left\lvert \int_{\mathfrak{m}} S(\alpha)^s e(-\alpha N)\,\mathrm{d}\alpha \right\rvert \le \left(\sup_{\alpha \in \mathfrak{m}} \lvert S(\alpha)\rvert\right)^{s-2} \int_0^1 \lvert S(\alpha)\rvert^2\,\mathrm{d}\alpha.$$

由 **Parseval 恒等式**，$\int_0^1 \lvert S(\alpha)\rvert^2\,\mathrm{d}\alpha = \sum_{n\in\mathcal{A}} \lvert a_n\rvert^2$。对比三素数（$s=3$）与二素数（$s=2$）两种情形（这里 $a_n = \Lambda(n)$，主项规模约为 $N^{s-1}$）：

| 问题 | 主项量级 | Parseval $\int_0^1 \lvert S\rvert^2$ | 劣弧因子 $(\sup_{\mathfrak{m}}\lvert S\rvert)^{s-2}$ | 结论 |
| --- | --- | --- | --- | --- |
| 三素数 ($s=3$) | $\asymp N^2$ | $\sim N\ln N$ | 需要 $\sup_{\mathfrak{m}}\lvert S\rvert = o(N/\ln N)$ | **只需省去任意 $(\ln N)^B$ 即可获胜！** |
| 二素数 ($s=2$) | $\asymp N$ | $\sim N\ln N$ | 指数 $s-2 = 0$，**毫无节省因子** | **被 Parseval 卡死！** |

> **注记**：二元哥德巴赫猜想并非完全不能用圆法——我们可以证明“几乎所有”偶数都是两素数之和（例外集合大小 $E(X) \ll X/(\ln X)^A$），因为 Bessel 不等式 $\sum_{N\le X} \lvert \int_{\mathfrak{m}} S(\alpha)^2 e(-\alpha N)\,\mathrm{d}\alpha \rvert^2 \le \int_{\mathfrak{m}} \lvert S(\alpha)\rvert^4\,\mathrm{d}\alpha$ 再次凑出了 $4 \gt 2$ 个 $S(\alpha)$ 因子！但对于**每一个**充分大的偶数，圆法无力压住劣弧，必须改用[第 12–14 章](./14-chen-theorem-switching-principle.md)的筛法与陈氏转换。

---

## 3. 指数和三大工具

劣弧估计的全部艺术，在于证明当 $\lvert \alpha - a/q \rvert \le 1/q^2$ 且 $q$ 既不太小也不太大时，振荡和 $\sum_n e(\alpha f(n))$ 显著小于平凡上界（项数本身）。

### 3.1 Weyl 差分法（Weyl Differencing）

**核心思想**：复指数 $e(f(n))$ 取模平方后变成 $e(f(n+h) - f(n))$，**多项式的次数严格降低了 $1$ 次**！重复 $k-1$ 次后，任意 $k$ 次多项式都降为线性多项式，直接用几何级数求和公式：

$$\left\lvert \sum_{n=1}^{M} e(\beta n) \right\rvert \le \min\!\left(M,\; \frac{1}{2\lVert \beta \rVert}\right),$$

其中 $\lVert \beta \rVert := \min_{m\in\mathbb{Z}} \lvert \beta - m \rvert$ 表示 $\beta$ 到最近整数的距离（由 $\lvert 1 - e(\beta)\rvert = 2\lvert\sin(\pi\beta)\rvert \ge 4\lVert\beta\rVert$ 得出）。

**二次 Weyl 和的完整推导**：设 $T = \sum_{n=1}^M e(\alpha n^2 + \beta n)$。取模平方并作变量替换 $m = n + h$：

$$\lvert T\rvert^2 = \sum_{m=1}^M \sum_{n=1}^M e\big(\alpha(m^2 - n^2) + \beta(m - n)\big) = \sum_{\lvert h\rvert \lt M} e(\alpha h^2 + \beta h) \sum_{n \in I_h} e(2\alpha h n),$$

其中 $I_h = [1, M] \cap [1-h, M-h]$ 是长度不超过 $M$ 的整数区间。对内层几何级数应用三角估计：

$$\lvert T\rvert^2 \le \sum_{\lvert h\rvert \lt M} \min\!\left(M,\; \frac{1}{2\lVert 2\alpha h\rVert}\right) \le M + 2\sum_{1 \le h \lt M} \min\!\left(M,\; \frac{1}{2\lVert 2\alpha h\rVert}\right).$$

**倒数和引理（经典鸽巢估计）**：若 $\lvert \gamma - a/q \rvert \le 1/q^2$ 且 $\gcd(a,q)=1$，则对任意长度 $H \ge 1$ 与区间 $[1, H]$：

$$\sum_{1 \le h \le H} \min\!\left(M,\; \frac{1}{2\lVert \gamma h\rVert}\right) \ll \left(\frac{H}{q} + 1\right)(M + q\ln q).$$

**验证逻辑**：把 $h$ 按每段长度 $q$ 分成 $\lceil H/q \rceil$ 块。在每一块 $h = h_0 + r$（$1 \le r \le q$）内，由于 $\gamma h = \gamma h_0 + \frac{ar}{q} + \theta_r$ 且 $\lvert \theta_r \rvert \le \frac{q}{q^2} = \frac{1}{q}$，分点 $\gamma h \bmod 1$ 近似均匀分布在 $q$ 个等分格子里，每个小区间 $[j/q, (j+1)/q)$ 内至多落入 $O(1)$ 个点！其中靠近 $0$ 或 $1$ 的 $O(1)$ 个点贡献 $O(M)$，其余点按 $j=1,\dots,q/2$ 贡献 $\ll \sum_{j=1}^{q/2} \frac{q}{j} \ll q\ln q$。

代入 $\gamma = 2\alpha$（注意 $\gcd(a,q)=1$ 意味着 $2\alpha$ 的有理逼近分母为 $q$ 或 $q/2$，阶数不变）与 $H = M$，立得**二次 Weyl 不等式**：

$$\left\lvert \sum_{n=1}^M e(\alpha n^2 + \beta n) \right\rvert^2 \ll M + \left(\frac{M}{q} + 1\right)(M + q\ln q) \ll M^2 \left(\frac{1}{q} + \frac{1}{M} + \frac{q}{M^2}\right) \ln(2qM).$$

特别地，只要 $M^\delta \le q \le M^{2-\delta}$，就有幂次节省 $\lvert T\rvert \ll M^{1 - \delta/2 + \varepsilon}$！

**一般 $k$ 次 Weyl 不等式（$k \ge 2$）**：对任意 $k$ 次实多项式 $f(x) = \alpha x^k + \alpha_{k-1}x^{k-1} + \cdots + \alpha_1 x$，反复应用 Cauchy–Schwarz 与差分 $k-1$ 次可得：若 $\lvert \alpha - a/q \rvert \le 1/q^2$（$\gcd(a,q)=1$），记 $K = 2^{k-1}$，则对任意 $\varepsilon \gt 0$，

$$\boxed{\;\left\lvert \sum_{n=1}^M e(f(n)) \right\rvert \ll_{k,\varepsilon} M^{1+\varepsilon} \left(\frac{1}{q} + \frac{1}{M} + \frac{q}{M^k}\right)^{1/K}.\;}$$

（提示：在每次 Cauchy–Schwarz 中 $\lvert \sum_{h}\sum_n \rvert^2 \le 2M \sum_h \lvert \sum_n \rvert^2$，因此每升一次阶，指数上的节省就被开一次根号，这就是分母出现 $K = 2^{k-1}$ 的原因；现代 Vinogradov 均值定理的解耦突破，正是为了把指数 $2^{k-1}$ 改善为 $k(k-1)$ 量级。）

### 3.2 van der Corput 方法：A 过程与 B 过程

Weyl 差分法最适合多项式；对于一般的光滑相位 $e(f(n))$（例如 $\zeta(1/2+it)$ 里的 $f(n) = -\frac{t}{2\pi}\ln n$），主力工具是 **van der Corput 方法**，它由两个反复迭代的变换组成：

- **一阶导数测试（Kusmin–Landau 定理）**：若 $f'$ 在区间 $[a,b]$ 上单调，且始终远离整数，即 $\lambda \le \lVert f'(x) \rVert$（实际上 $\lambda \le f'(x) \le 1-\lambda$），则通过分部求和可证 $\left\lvert \sum_{a \lt n \le b} e(f(n)) \right\rvert \ll \lambda^{-1}$。
- **二阶导数测试**：若 $f''(x) \asymp \lambda \gt 0$ 在 $[a,b]$ 上成立（长度 $L = b - a$），将 $[a,b]$ 按 $f'(x)$ 的取值切分成 $O(L\lambda + 1)$ 个长度约为 $\lambda^{-1/2}$ 的“接近整数点”缓冲段与中间非整数段，对缓冲段用平凡界、对中间段用一阶导数测试求和，立得经典界：

$$\left\lvert \sum_{a \lt n \le b} e(f(n)) \right\rvert \ll L\lambda^{1/2} + \lambda^{-1/2}.$$

（检查量级：取 $f(x) = \frac{t}{2\pi}\ln x$ 在 $x \sim M$ 上，$f''(x) \asymp t/M^2 = \lambda$，得到 $M\cdot \frac{t^{1/2}}{M} + \frac{M}{t^{1/2}} = t^{1/2} + M t^{-1/2}$。当 $M = t^{1/2}$ 时给出 $t^{1/2}$——这刚好是凸界，再往前推进一点就诞生了 Weyl 的次凸界 $\zeta(1/2+it) \ll t^{1/6+\varepsilon}$！）

- **A 过程（Weyl–van der Corput 差分）**：对和式做截断长度为 $H$（$1 \le H \le L$）的短移位差分：

$$\left\lvert \sum_{n=a+1}^{a+L} e(f(n)) \right\rvert^2 \ll \frac{L^2}{H} + \frac{L}{H} \sum_{h=1}^{H-1} \left\lvert \sum_{n} e\big(f(n+h) - f(n)\big) \right\rvert.$$

新相位的导数相当于 $h f''(x)$，大小缩小了约 $H/L$ 倍，随后再次套用二阶导数测试并优化 $H$，即可得到经典的**指数对** $\left(\frac{1}{6}, \frac{2}{3}\right)$！

- **B 过程（Poisson 求和 / 稳相法）**：若 $f''(x) \asymp \lambda$ 太大（导致 $L\lambda^{1/2} \gt L$，普通界失效），利用 **Poisson 求和公式**（[第 2 章](./02-analytic-continuation-functional-equation.md)）把原和式 $\sum_{n\in(a,b]} e(f(n))$ 变换为对偶和 $\sum_{f'(b) \le m \le f'(a)} \int_a^b e(f(x) - mx)\,\mathrm{d}x$，再用**稳相法**计算驻点 $x_m$（满足 $f'(x_m)=m$），得到：

$$\sum_{a \lt n \le b} e(f(n)) = e\!\left(\tfrac{1}{8}\right) \sum_{f'(b) \le m \le f'(a)} \frac{e\big(f(x_m) - m x_m\big)}{\sqrt{\lvert f''(x_m)\rvert}} + \text{误差}.$$

注意对偶和的长度变成了 $\asymp L\lambda$——它正好与 $\lambda \gt 1$ 时原和式互补，把指数和的“频率尺度”与“长度尺度”对偶互换，类似于分析里的傅里叶变换！

### 3.3 Kloosterman 和与 Weil 界

在模形式、迹公式与除数问题中，最重要的**有限域完备指数和**是 **Kloosterman 和**。设正整数 $c \ge 1$，$m, n \in \mathbb{Z}$，定义：

$$S(m, n; c) := \sum_{\substack{a \bmod c \\ \gcd(a,c)=1}} e\!\left(\frac{ma + n\bar{a}}{c}\right),$$

其中 $\bar{a}$ 是 $a$ 模 $c$ 的乘法逆元（$a\bar{a}\equiv 1 \pmod c$）。

**基本性质**：
1. **实值性与对称性**：变量替换 $a \mapsto -a$ 知 $\overline{S(m,n;c)} = S(-m,-n;c) = S(m,n;c)$（实数！）；变量替换 $a \mapsto \bar{a}$ 知 $S(m,n;c) = S(n,m;c)$。
2. **退化情形**：当 $c \mid n$ 时，$S(m,0;c) = c_c(m)$ 退化为经典的 **Ramanujan 和** $\sum_{\gcd(a,c)=1} e(ma/c) = \sum_{d \mid \gcd(m,c)} d\,\mu(c/d)$。
3. **扭曲可乘性**：若 $\gcd(c_1, c_2) = 1$，取 $c_1\bar{c}_1 \equiv 1 \pmod{c_2}$ 与 $c_2\bar{c}_2 \equiv 1 \pmod{c_1}$，由中国剩余定理把 $a = a_1 c_2 \bar{c}_2 + a_2 c_1 \bar{c}_1$ 代入即得：

$$S(m, n; c_1 c_2) = S(m\bar{c}_2, n\bar{c}_2; c_1)\, S(m\bar{c}_1, n\bar{c}_1; c_2).$$

因此估计一般 $S(m,n;c)$ 可完全归约到素数幂 $c = p^k$。

**Weil 界（André Weil，1948）**：当 $p$ 为素数且 $p \nmid \gcd(m,n)$ 时，

$$\lvert S(m, n; p) \rvert \le 2\sqrt{p}.$$

结合素数幂的初等计算与扭曲可乘性，对一切正整数 $c \ge 1$ 有统一的 **Kloosterman–Weil 界**：

$$\boxed{\;\lvert S(m, n; c) \rvert \le \tau(c)\,\gcd(m, n, c)^{1/2}\, c^{1/2},\;}$$

其中 $\tau(c)$ 是 $c$ 的正约数个数（满足 $\tau(c) \ll_\varepsilon c^\varepsilon$）。

> **与代数几何的深层连接**：为什么 $S(m,n;p)$ 恰好有“平方根抵消” $2\sqrt{p}$？在[代数几何第 5 章](../../algebraic-geometry/docs/05-weil-conjectures.md)的 Weil 猜想框架下，$S(m,n;p)$ 是有限域 $\mathbb{F}_p$ 上由 $y^p - y = mx + nx^{-1}$ 给出的 **Artin–Schreier 曲线**（或者 Kloosterman 层）的 Frobenius 迹！它本质上是 2 维 $\ell$-进上同调群 $H^1_c$ 上的两个特征值之和 $\alpha_1 + \alpha_2$，而 Deligne/Weil 的黎曼猜想定理保证 $\lvert \alpha_1 \rvert = \lvert \alpha_2 \rvert = \sqrt{p}$，故 $\lvert S(m,n;p)\rvert = \lvert \alpha_1 + \alpha_2 \rvert \le 2\sqrt{p}$。这一界的威力，我们将在[第 21 章](./21-maass-forms-spectral-theory-trace-formula.md)的 Kuznetsov 迹公式中看到进一步超越！

---

## 4. 应用一：Waring 问题

Waring（1770）提问：给定整数 $k \ge 2$，是否存在只依赖 $k$ 的整数 $s$，使得每个充分大的正整数 $N$ 都能表为 $s$ 个正整数的 $k$ 次幂之和：

$$x_1^k + x_2^k + \cdots + x_s^k = N \quad (x_j \ge 1)?$$

设 $R_{s,k}(N)$ 为上述方程的正整数解个数。取 $M = \lfloor N^{1/k} \rfloor$，生成函数为

$$f(\alpha) := \sum_{x=1}^{M} e(\alpha x^k), \qquad R_{s,k}(N) = \int_0^1 f(\alpha)^s e(-\alpha N)\,\mathrm{d}\alpha.$$

### 4.1 劣弧估计：Weyl 不等式 + Hua 引理

选定主弧参数 $P = N^{\delta}$（其中 $0 \lt \delta \lt 1/5$ 充分小），$Q = N^{k - \delta}$。对于任意劣弧点 $\alpha \in \mathfrak{m}$，由 Dirichlet 逼近存在 $P \lt q \le Q$ 使 $\lvert \alpha - a/q \rvert \le 1/(qQ) \le 1/q^2$。代入第 3.1 节的 Weyl 不等式（$K = 2^{k-1}$）：

$$\lvert f(\alpha) \rvert \ll M^{1+\varepsilon} \left(\frac{1}{N^\delta} + \frac{1}{M} + \frac{N^{k-\delta}}{M^k}\right)^{1/K} \ll M^{1 - \delta/K + \varepsilon}.$$

为了给劣弧配对一个足够省的均值估计，我们不再只用 Parseval（那只能消耗 $2$ 个 $f$），而是使用 **Hua 引理（华罗庚，1938）**：对任意 $1 \le j \le k$，

$$\int_0^1 \lvert f(\alpha) \rvert^{2^j}\,\mathrm{d}\alpha \ll_{k,\varepsilon} M^{2^j - j + \varepsilon}.$$

（证明直觉：对 $j=1$ 就是 Parseval $\int_0^1 \lvert f\rvert^2 = M = M^{2-1}$；归纳时利用 Weyl 差分把 $\lvert f(\alpha)\rvert^{2^j}$ 展开，将 $\int_0^1 \lvert f\rvert^{2^j}$ 化为计数 $x_1^k+\cdots = y_1^k+\cdots$，再用除数界与 $j-1$ 步归约控制。）

取 $j = k$ 得 $\int_0^1 \lvert f(\alpha) \rvert^{2^k}\,\mathrm{d}\alpha \ll M^{2^k - k + \varepsilon}$。因此当 **$s \ge 2^k + 1$** 时，只要留出**哪怕 $1$ 个** $f(\alpha)$ 供 Weyl 不等式发力，劣弧积分便被彻底压倒：

$$\left\lvert \int_{\mathfrak{m}} f(\alpha)^s e(-\alpha N)\,\mathrm{d}\alpha \right\rvert \le \left(\sup_{\alpha\in\mathfrak{m}} \lvert f(\alpha)\rvert\right)^{s - 2^k} \int_0^1 \lvert f(\alpha)\rvert^{2^k}\,\mathrm{d}\alpha \ll M^{s - 2^k - \delta/K + \varepsilon} \cdot M^{2^k - k + \varepsilon} = M^{s - k - \delta/K + 2\varepsilon}.$$

注意 $M^{s-k} \asymp N^{s/k - 1}$ 正是主项量级，劣弧严格省下了一个幂次 $N^{-\delta/(kK) + o(1)}$！

### 4.2 主弧渐近：完全指数和、奇异级数与奇异积分

在主弧 $\mathfrak{M}(q,a)$ 上写 $\alpha = a/q + \beta$（$\lvert \beta \rvert \le 1/(qQ)$）。按剩余类 $x = qy + r$（$1 \le r \le q$）拆分：

$$f\!\left(\frac{a}{q} + \beta\right) = \sum_{r=1}^q e\!\left(\frac{ar^k}{q}\right) \sum_{y} e\big(\beta (qy+r)^k\big) \approx \frac{1}{q} S(q, a)\, v(\beta),$$

其中定义**完全 $k$ 次幂高斯和**与**连续积分核**：

$$S(q, a) := \sum_{r=1}^q e\!\left(\frac{ar^k}{q}\right), \qquad v(\beta) := \int_0^{N^{1/k}} e(\beta t^k)\,\mathrm{d}t.$$

把该近似代入主弧积分并把 $\beta$ 积分限延拓到 $(-\infty, +\infty)$、$q$ 求和限延拓到 $\infty$（因 $s \ge 2^k + 1$ 足够大确保绝对收敛），两变量自然分离成**算术因子**与**实分析因子**之积：

$$\int_{\mathfrak{M}} f(\alpha)^s e(-\alpha N)\,\mathrm{d}\alpha \sim \mathfrak{S}_{s,k}(N)\,\mathfrak{J}_{s,k}(N),$$

其中：

$$\mathfrak{S}_{s,k}(N) := \sum_{q=1}^\infty \sum_{\substack{1 \le a \le q \\ \gcd(a,q)=1}} \left(\frac{S(q,a)}{q}\right)^s e\!\left(-\frac{aN}{q}\right), \qquad \mathfrak{J}_{s,k}(N) := \int_{-\infty}^{\infty} v(\beta)^s e(-\beta N)\,\mathrm{d}\beta.$$

**1. 奇异积分 $\mathfrak{J}_{s,k}(N)$ 的精确闭式**

作换元 $u = t^k / N$（故 $t = N^{1/k} u^{1/k}$，$\mathrm{d}t = \frac{1}{k} N^{1/k} u^{1/k - 1}\,\mathrm{d}u$）与 $\gamma = N\beta$：

$$\mathfrak{J}_{s,k}(N) = N^{s/k - 1} \int_{-\infty}^{\infty} \left(\int_0^1 \frac{1}{k} u^{1/k - 1} e(\gamma u)\,\mathrm{d}u\right)^s e(-\gamma)\,\mathrm{d}\gamma.$$

这本质上是 $s$ 重 Beta 分布密度在 $1$ 处的卷积！借助傅里叶反演与 Dirichlet 积分公式（连续递推用 Beta 函数 $B(a,b) = \frac{\Gamma(a)\Gamma(b)}{\Gamma(a+b)}$），其精确值为：

$$\boxed{\;\mathfrak{J}_{s,k}(N) = \frac{\Gamma\!\left(1 + \frac{1}{k}\right)^s}{\Gamma\!\left(\frac{s}{k}\right)}\, N^{s/k - 1}.\;}$$

**算例核验（$k=2, s=4$，四平方和定理）**：
代入 $\Gamma(3/2) = \frac{\sqrt{\pi}}{2}$ 与 $\Gamma(2) = 1$：

$$\mathfrak{J}_{4,2}(N) = \frac{(\sqrt{\pi}/2)^4}{1}\, N^{4/2 - 1} = \frac{\pi^2}{16}\, N.$$

注意我们限制了 $x_j \ge 1$；若允许正负号（$2^4 = 16$ 个象限），实体积主项恰好是 $16 \cdot \frac{\pi^2}{16} N = \pi^2 N$！回顾 Jacobi 四平方和定理：$r_4(N) = 8 \sum_{d \mid N, 4 \nmid d} d$。它的平均阶可由生成 Dirichlet 级数 $\sum_{N=1}^\infty r_4(N) N^{-s} = 8(1 - 4^{1-s})\zeta(s)\zeta(s-1)$ 在 $s=2$ 处的留数读出：$8(1 - 1/4)\zeta(2) = 6 \cdot \frac{\pi^2}{6} = \pi^2$，即平均阶恰为 **$\pi^2 N$**，分毫不差！（几何直觉：$x_1^2+x_2^2+x_3^2+x_4^2 \le N$ 是四维半径 $\sqrt{N}$ 的球，体积为 $\frac{\pi^2}{2} (\sqrt{N})^4 = \frac{\pi^2}{2} N^2$，对 $N$ 求导即球壳面积 $\frac{\mathrm{d}}{\mathrm{d}N}\left(\frac{\pi^2}{2} N^2\right) = \pi^2 N$！）

**2. 奇异级数 $\mathfrak{S}_{s,k}(N)$ 的局部-全局意义**

由中国剩余定理，内层和 $A(q) := \sum_{\gcd(a,q)=1} (S(q,a)/q)^s e(-aN/q)$ 关于 $q$ 是**积性函数**，因此 $\mathfrak{S}_{s,k}(N)$ 展开为 Euler 乘积：

$$\mathfrak{S}_{s,k}(N) = \prod_p \chi_p(N), \qquad \chi_p(N) := \lim_{m\to\infty} \frac{\lvert\{x_1,\dots,x_s \in \mathbb{Z}/p^m\mathbb{Z} \colon x_1^k+\cdots+x_s^k \equiv N \pmod{p^m}\}\rvert}{p^{m(s-1)}}.$$

每个局部密度 $\chi_p(N)$ 正是方程在 $p$-进整数环 $\mathbb{Z}_p$ 上的解密度！因此：

$$\boxed{\;R_{s,k}(N) = \mathfrak{S}_{s,k}(N)\,\frac{\Gamma(1+1/k)^s}{\Gamma(s/k)}\,N^{s/k-1} + O\!\left(N^{s/k - 1 - \eta}\right) \qquad (s \ge 2^k + 1),\;}$$

而且只要 $s$ 足够大保证每个 $p$-进方程存在光滑解（利用 Hensel 引理，见[第 17 章](./17-dedekind-domains-ramification-local-fields.md)），就有统一正下界 $\mathfrak{S}_{s,k}(N) \gg_{s,k} 1$。这正是圆法中“局部-全局原理”的定量版本：**解个数 $\approx$ 实局部密度 $\times$ 所有素数 $p$-进局部密度之积！**

---

## 5. 应用二：Vinogradov 三素数定理

**定理（I. M. Vinogradov，1937）**：每个充分大的**奇数** $N$ 都能表为三个奇素数之和 $N = p_1 + p_2 + p_3$。更精确地，定义加权表示数 $R_3(N) := \sum_{n_1+n_2+n_3=N} \Lambda(n_1)\Lambda(n_2)\Lambda(n_3)$，则对任意 $A \gt 0$，

$$\boxed{\;R_3(N) = \frac{1}{2}\,\mathfrak{S}_3(N)\,N^2 + O_A\!\left(\frac{N^2}{(\ln N)^A}\right),\;}$$

其中三素数奇异级数为

$$\mathfrak{S}_3(N) := \prod_{p \mid N} \left(1 - \frac{1}{(p-1)^2}\right) \prod_{p \nmid N} \left(1 + \frac{1}{(p-1)^3}\right).$$

**奇偶检验（绝佳一致性核验）**：
- 若 $N$ 为**偶数**：$p=2 \mid N$ 的局部因子是 $1 - \frac{1}{(2-1)^2} = 1 - 1 = 0$，于是 $\mathfrak{S}_3(N) = 0$！（因为三个奇素数之和不可能为偶数。）
- 若 $N$ 为**奇数**：$p=2 \nmid N$ 的局部因子是 $1 + \frac{1}{(2-1)^3} = 2$，其余奇素数因子均严格为正且无穷乘积绝对收敛，故存在绝对常数 $c_0 \gt 0$ 使得对一切奇数 $N$ 都有 $\mathfrak{S}_3(N) \ge c_0 \gt 1$！（具体下界：$\prod_{p\gt 2}(1 - (p-1)^{-2}) = C_2 \approx 0.66016$，故 $\mathfrak{S}_3(N) \ge 2 C_2 \approx 1.32032$，与[第 14 章](./14-chen-theorem-switching-principle.md)里的哥德巴赫常数 $2C_2$ 竟是同一个数值！）

### 5.1 设定生成函数与弧段参数

定义带 von Mangoldt 权的指数和：

$$S(\alpha) := \sum_{n \le N} \Lambda(n) e(\alpha n), \qquad R_3(N) = \int_0^1 S(\alpha)^3 e(-\alpha N)\,\mathrm{d}\alpha.$$

选定任意固定常数 $B \gt 0$（足够大，由目标误差阶 $A$ 决定），令

$$P := (\ln N)^B, \qquad Q := N(\ln N)^{-B}.$$

### 5.2 主弧计算：调用 Siegel–Walfisz 定理

在主弧 $\mathfrak{M}(q,a)$（$1 \le q \le P$，$\gcd(a,q)=1$）上写 $\alpha = a/q + \beta$（$\lvert\beta\rvert \le 1/(qQ) \le (\ln N)^B / N$）。按剩余类 $n \equiv r \pmod q$ 分类，主贡献来自 $\gcd(r,q)=1$（$\gcd(r,q)\gt 1$ 的素数幂只贡献 $O(\ln^2 N)$）：

$$S\!\left(\frac{a}{q} + \beta\right) = \sum_{\substack{1 \le r \le q \\ \gcd(r,q)=1}} e\!\left(\frac{ar}{q}\right) \sum_{\substack{n \le N \\ n \equiv r \pmod q}} \Lambda(n) e(\beta n) + O(\ln^2 N).$$

因为 $q \le (\ln N)^B$ 落在对数幂范围内，**Siegel–Walfisz 定理**（将在[第 16 章](./16-siegel-zeros-brauer-siegel-linnik.md)完整阐述并说明其非有效性来源）告诉我们：对任意 $x \le N$ 与任意 $C \gt 0$，

$$\psi(x; q, r) = \frac{x}{\varphi(q)} + O_C\!\left(N e^{-c\sqrt{\ln N}}\right).$$

对 $\sum_{n\le N, n\equiv r} \Lambda(n) e(\beta n)$ 作分部求和，替换成光滑指数和 $v(\beta) := \sum_{n \le N} e(\beta n)$：

$$S\!\left(\frac{a}{q} + \beta\right) = \frac{1}{\varphi(q)} \left(\sum_{\substack{1 \le r \le q \\ \gcd(r,q)=1}} e\!\left(\frac{ar}{q}\right)\right) v(\beta) + O\!\left((1 + N\lvert\beta\rvert) N e^{-c\sqrt{\ln N}}\right).$$

注意括号里的和就是 **Ramanujan 和 $c_q(a)$**！当 $\gcd(a,q)=1$ 时，由 Möbius 反演立得经典值 **$c_q(a) = \mu(q)$**！代入并注意到 $\lvert\beta\rvert \le (\ln N)^B / N$ 使得 $(1+N\lvert\beta\rvert)e^{-c\sqrt{\ln N}}$ 远小于任何 $(\ln N)^{-100B}$，于是：

$$\int_{\mathfrak{M}} S(\alpha)^3 e(-\alpha N)\,\mathrm{d}\alpha = \left(\sum_{q \le P} \frac{\mu(q)^3}{\varphi(q)^3} c_q(-N)\right) \left(\int_{-\infty}^{\infty} v(\beta)^3 e(-\beta N)\,\mathrm{d}\beta\right) + O_A\!\left(\frac{N^2}{(\ln N)^A}\right).$$

分别计算这两个因子：
- **奇异积分**：$\int_0^1 v(\beta)^3 e(-\beta N)\,\mathrm{d}\beta$ 精确等于正整数解 $n_1+n_2+n_3=N$（$1\le n_j\le N$）的个数，即 $\binom{N-1}{2} = \frac{1}{2}N^2 + O(N)$！
- **奇异级数**：因为 $\mu(q)^3 = \mu(q)$ 且 $c_q(-N) = c_q(N)$ 关于 $q$ 是积性函数，将 $q$ 延长到 $\infty$（截断误差由 $\lvert c_q(N)\rvert \le \varphi(q)$ 与 $\sum_{q\gt P} \varphi(q)^{-2} \ll P^{-1}\ln P$ 控制），按素数 $p$ 展开欧拉乘积：
  - 若 $p \mid N$，则 $c_p(N) = \varphi(p) = p-1$，局部因子为 $1 + \frac{\mu(p)}{\varphi(p)^3} c_p(N) = 1 - \frac{1}{(p-1)^2}$；
  - 若 $p \nmid N$，则 $c_p(N) = \mu(p) = -1$，局部因子为 $1 + \frac{(-1)(-1)}{(p-1)^3} = 1 + \frac{1}{(p-1)^3}$。

于是主弧贡献**分毫不差**等于 $\frac{1}{2}\mathfrak{S}_3(N)N^2 + O_A(N^2(\ln N)^{-A})$！

### 5.3 劣弧估计：直接调用 Vaughan 恒等式

现在只需对任意满足 $\lvert \alpha - a/q \rvert \le 1/q^2$ 且 $(\ln N)^B \lt q \le N(\ln N)^{-B}$ 的劣弧点 $\alpha \in \mathfrak{m}$，证明：

$$\boxed{\;\lvert S(\alpha) \rvert \ll \frac{N}{(\ln N)^{A + 2}}.\;}$$

一旦成立，结合 Parseval 恒等式 $\int_0^1 \lvert S(\alpha)\rvert^2\,\mathrm{d}\alpha = \sum_{n\le N}\Lambda(n)^2 \ll N\ln N$，立即得到：

$$\left\lvert \int_{\mathfrak{m}} S(\alpha)^3 e(-\alpha N)\,\mathrm{d}\alpha \right\rvert \le \left(\sup_{\mathfrak{m}} \lvert S(\alpha)\rvert\right) \int_0^1 \lvert S(\alpha)\rvert^2\,\mathrm{d}\alpha \ll \frac{N^2}{(\ln N)^{A+1}},$$

圆满收官！

如何证明上述劣弧估计？**直接调用[第 13 章](./13-large-sieve-vaughan-bombieri-vinogradov.md)的 Vaughan 恒等式**！取截断参数 $U = V = N^{1/3}$，将 $S(\alpha)$ 拆成四项（一个平凡小项 + 两个 Type I 线性指数和 + 一个 Type II 双线性指数和）：

- **Type I 型和** $\sum_{m \le U^2} a_m \sum_{n \le N/m} e(\alpha m n)$（带 $\lvert a_m\rvert \le \tau(m)\ln N$ 或 $\ln n$ 权重）：内层是纯粹的**几何级数**！由第 3.1 节的倒数和引理直接给出：

$$\sum_{m \le N^{2/3}} \tau(m) \min\!\left(\frac{N}{m},\; \frac{1}{2\lVert \alpha m \rVert}\right) \ll (\ln N)^3 \left(\frac{N}{q} + N^{2/3} + q\right).$$

- **Type II 型双线性指数和** $\sum_{M \lt m \le 2M} \sum_{n \le N/m} a_m b_n e(\alpha m n)$（其中 $N^{1/3} \le M \le N^{2/3}$）：直接应用 Cauchy–Schwarz 消去未知系数 $a_m$，内层再次变成几何级数 $\sum_{n_1, n_2} b_{n_1}\bar{b}_{n_2} \sum_m e(\alpha m(n_1-n_2))$，配合 $\lVert b\rVert_2^2 \ll (N/M)(\ln N)^2$ 与倒数和引理，得到 **Vinogradov 经典双线性界**：

$$\lvert S_{\mathrm{II}}(\alpha) \rvert \ll (\ln N)^4 \left(\frac{N}{\sqrt{q}} + \frac{N}{\sqrt{M}} + \sqrt{N q} + \sqrt{N M}\right).$$

合并所有项（并注意到 $M, N/M \in [N^{1/3}, N^{2/3}]$），对一切满足 $\lvert \alpha - a/q\rvert \le 1/q^2$ 的 $\alpha$ 成立 **Vinogradov 指数和不等式**：

$$\boxed{\;\lvert S(\alpha) \rvert \ll (\ln N)^4 \left(\frac{N}{\sqrt{q}} + N^{4/5} + \sqrt{N q}\right).\;}$$

（精细化参数 $U = V = N^{2/5}$ 时第二项为 $N^{4/5}$；用 $U=V=N^{1/3}$ 给出更直观的 $N^{5/6}$，两者完全同样够用！）只要选取 $B = 2A + 12$，当 $(\ln N)^B \lt q \le N(\ln N)^{-B}$ 时，三项全部 $\ll N(\ln N)^{-A-2}$，**Vinogradov 三素数定理证毕！**

> **历史注记（Helfgott，2013）**：Vinogradov 1937 年只证明了“充分大的奇数”（大约 $N \ge e^{e^{11.5}}$）。2013 年 Harald Helfgott 利用大筛法强化版主弧分析、显式 $L$-函数零点验证与精细 Vaughan 估计，配合计算机验证到 $8.875\times 10^{30}$，彻底证明了**每个大于 $5$ 的奇数都是三个素数之和**（三元/弱哥德巴赫猜想）。

---

## 小结

- **圆法心法**：正交性 $\int_0^1 e(\alpha m)\,\mathrm{d}\alpha = \mathbf{1}_{m=0}$ 把加性解计数化为振荡积分；Dirichlet 逼近划出主弧 $\mathfrak{M}$（低分母共振）与劣弧 $\mathfrak{m}$（高分母相消）。
- **三大指数和工具**：Weyl 差分法（降多项式次数）、van der Corput A/B 过程（一般光滑相位，差分与 Poisson 求和）、Kloosterman 和与 Weil 界 $\lvert S(m,n;c)\rvert \le \tau(c)\gcd(m,n,c)^{1/2}c^{1/2}$。
- **两座里程碑**：
  - **Waring 问题**：Weyl 不等式 + Hua 引理在 $s \ge 2^k+1$ 时压倒劣弧，主弧给出局部-全局乘积 $\mathfrak{S}_{s,k}(N)\mathfrak{J}_{s,k}(N)$。
  - **Vinogradov 三素数定理**：主弧借 Siegel–Walfisz（[第 16 章](./16-siegel-zeros-brauer-siegel-linnik.md)）得 $\frac{1}{2}\mathfrak{S}_3(N)N^2$，劣弧借 Vaughan 恒等式（[第 13 章](./13-large-sieve-vaughan-bombieri-vinogradov.md)）+ Parseval 获胜。
- **边界认识**：由于 Parseval 的指数刚性，标准圆法在二元问题（$s=2$ 强哥德巴赫）处无法压低劣弧；这恰恰解释了为什么加性数论必须同时拥有“圆法”与“筛法”两翼。

---

## 自检问题

1. **为什么 Dirichlet 逼近中的不同主弧 $\mathfrak{M}(q,a)$ 只要满足 $2P \lt Q$ 就一定两两不交？**

<details markdown="1">
<summary>点击显示答案</summary>

设 $a/q \ne a'/q'$ 是两个不同的既约分数，满足 $1 \le q, q' \le P$。由于分子 $aq' - a'q$ 是非零整数，故 $\lvert aq' - a'q \rvert \ge 1$，从而

$$\left\lvert \frac{a}{q} - \frac{a'}{q'} \right\rvert \ge \frac{1}{qq'}.$$

另一方面，两主弧的半宽之和为

$$\frac{1}{qQ} + \frac{1}{q'Q} = \frac{q + q'}{qq'Q} \le \frac{2P}{qq'Q} \lt \frac{1}{qq'},$$

最后一步用到 $2P \lt Q$。由于中心距离严格大于半宽之和，两个闭区间 $\mathfrak{M}(q,a)$ 与 $\mathfrak{M}(q',a')$ 必定互不相交。

</details>

2. **用二次 Weyl 差分法证明：当 $\alpha = \sqrt{2}$ 时，对任意 $\varepsilon \gt 0$，高斯型部分和满足 $\left\lvert \sum_{n=1}^M e(\sqrt{2}\,n^2) \right\rvert \ll_\varepsilon M^{1/2 + \varepsilon}$。**

<details markdown="1">
<summary>点击显示答案</summary>

因为 $\sqrt{2}$ 是二次无理数，由 Liouville 定理（或连分数部分商有界，见[第 20 章](./20-diophantine-approximation-transcendence.md)）存在常数 $c \gt 0$，使得对一切整数 $q \ge 1$ 与 $a$ 都有 $\lvert \sqrt{2} - a/q \rvert \ge c/q^2$。

取 Dirichlet 逼近参数 $Q = M$，得 $1 \le q \le M$ 与 $\gcd(a,q)=1$ 使 $\lvert \sqrt{2} - a/q \rvert \le 1/(qM)$。联合下界得 $\frac{c}{q^2} \le \frac{1}{qM}$，于是 $q \ge cM$！即分母精确满足 $q \asymp M$。

代入第 3.1 节的二次 Weyl 不等式：

$$\left\lvert \sum_{n=1}^M e(\sqrt{2}\,n^2) \right\rvert^2 \ll M^2 \left(\frac{1}{q} + \frac{1}{M} + \frac{q}{M^2}\right) \ln(2qM) \ll M^2 \cdot \frac{1}{M} \cdot \ln(2M) = M \ln(2M).$$

开平方即得 $\left\lvert \sum_{n=1}^M e(\sqrt{2}\,n^2) \right\rvert \ll M^{1/2}(\ln M)^{1/2} \ll_\varepsilon M^{1/2+\varepsilon}$——这正是本质上最优的“平方根抵消”！

</details>

3. **直接验证 Kloosterman 和的扭曲可乘性：$S(m,n;c_1c_2) = S(m\bar{c}_2, n\bar{c}_2; c_1)\, S(m\bar{c}_1, n\bar{c}_1; c_2)$（$\gcd(c_1,c_2)=1$），并解释为何若 $p$ 奇且 $p\nmid ab$，有 $S(a,b;p) = S(1, ab; p)$。**

<details markdown="1">
<summary>点击显示答案</summary>

取整数 $\bar{c}_1, \bar{c}_2$ 使 $c_1\bar{c}_1 \equiv 1 \pmod{c_2}$ 且 $c_2\bar{c}_2 \equiv 1 \pmod{c_1}$。由中国剩余定理，当 $a_1$ 跑遍 $(\mathbb{Z}/c_1\mathbb{Z})^\times$、$a_2$ 跑遍 $(\mathbb{Z}/c_2\mathbb{Z})^\times$ 时，

$$a := a_1 c_2 \bar{c}_2 + a_2 c_1 \bar{c}_1$$

不重不漏跑遍 $(\mathbb{Z}/c_1c_2\mathbb{Z})^\times$，且因 $a \equiv a_1 \pmod{c_1}$、$a \equiv a_2 \pmod{c_2}$，其逆元满足 $\bar{a} \equiv \bar{a}_1 \pmod{c_1}$ 与 $\bar{a} \equiv \bar{a}_2 \pmod{c_2}$，故可写作 $\bar{a} \equiv \bar{a}_1 c_2 \bar{c}_2 + \bar{a}_2 c_1 \bar{c}_1 \pmod{c_1c_2}$。代入指数：

$$\frac{ma + n\bar{a}}{c_1 c_2} \equiv \frac{m\bar{c}_2 a_1 + n\bar{c}_2 \bar{a}_1}{c_1} + \frac{m\bar{c}_1 a_2 + n\bar{c}_1 \bar{a}_2}{c_2} \pmod 1.$$

对 $a_1, a_2$ 拆分乘积即得扭曲可乘性。

对于第二问：当 $p\nmid a$ 时，在模 $p$ 既约剩余系里作双射代换 $x = at$（则 $t \equiv \bar{a}x$，$\bar{x} \equiv \bar{a}\bar{t} \pmod p$）：

$$S(a,b;p) = \sum_{x \in \mathbb{F}_p^\times} e\!\left(\frac{ax + b\bar{x}}{p}\right) = \sum_{t \in \mathbb{F}_p^\times} e\!\left(\frac{t + ab\bar{t}}{p}\right) = S(1, ab; p).$$

</details>

4. **在 Waring 问题（$k=2, s=4$）中，为什么奇异积分公式给出 $\frac{\pi^2}{16}N$，而把四平方和个数 $r_4(N)$ 按 $N\le X$ 求平均得到的却是 $\pi^2 N$？请写出精确的因子对照。**

<details markdown="1">
<summary>点击显示答案</summary>

第 4 节定义的 $R_{4,2}(N)$ 只计**正整数**解 $x_1, x_2, x_3, x_4 \ge 1$，对应的实积分区域限制在第一卦限 $t_j \gt 0$，因此

$$\mathfrak{J}_{4,2}(N) = \frac{\Gamma(3/2)^4}{\Gamma(2)}\,N = \frac{(\sqrt{\pi}/2)^4}{1}\,N = \frac{\pi^2}{16}\,N.$$

而经典的四平方和计数函数 $r_4(N)$ 允许 $x_j \in \mathbb{Z}$ 取正负号（零解占比为 $O(N^{1/2})$ 可忽略）。四维空间共有 $2^4 = 16$ 个卦限，每个卦限的实体积密度相同，所以全部整数解对应的奇异积分为

$$16 \cdot \mathfrak{J}_{4,2}(N) = \pi^2 N.$$

另一方面，由四维球体积 $V_4(R) = \frac{\pi^2}{2}R^4$，半径 $R=\sqrt{N}$ 内的整点数为 $\frac{\pi^2}{2}N^2 + O(N^{3/2})$，其平均增量（导数）恰为 $\frac{\mathrm{d}}{\mathrm{d}N}\!\left(\frac{\pi^2}{2}N^2\right) = \pi^2 N$，与奇异积分完全吻合。

</details>

5. **验证 Vinogradov 三素数奇异级数 $\mathfrak{S}_3(N)$ 在奇数 $N$ 上的局部因子来自 $1 + \frac{\mu(p)}{\varphi(p)^3}c_p(N)$，并证明 $\mathfrak{S}_3(N) \ge 2C_2 \approx 1.32032$（$C_2 = \prod_{p\gt 2}(1 - (p-1)^{-2})$）。**

<details markdown="1">
<summary>点击显示答案</summary>

由于 $\mu(q)$ 在有平方因子处为 $0$，奇异级数 $\sum_{q=1}^\infty \frac{\mu(q)}{\varphi(q)^3} c_q(N)$ 可按无平方因子 $q$ 展开为欧拉乘积 $\prod_p \left(1 + \frac{\mu(p)}{\varphi(p)^3} c_p(N)\right)$。

对于任意素数 $p$，$\mu(p) = -1$、$\varphi(p) = p-1$，而 Ramanujan 和满足

$$c_p(N) = \sum_{a=1}^{p-1} e\!\left(\frac{aN}{p}\right) = \begin{cases} p - 1, & p \mid N, \\ -1, & p \nmid N. \end{cases}$$

因此局部因子为：
- $p \mid N$ 时：$1 + \frac{(-1)(p-1)}{(p-1)^3} = 1 - \frac{1}{(p-1)^2}$；
- $p \nmid N$ 时：$1 + \frac{(-1)(-1)}{(p-1)^3} = 1 + \frac{1}{(p-1)^3}$。

当 $N$ 为奇数时，$2 \nmid N$，故 $p=2$ 的因子是 $1 + \frac{1}{(2-1)^3} = 2$。对每个奇素数 $p \gt 2$，无论 $p\mid N$ 还是 $p\nmid N$，都有

$$1 + \frac{1}{(p-1)^3} \gt 1 \gt 1 - \frac{1}{(p-1)^2} \gt 0.$$

因此把每个奇素数的因子统一下放为 $1 - \frac{1}{(p-1)^2}$，立即得

$$\mathfrak{S}_3(N) \ge 2 \prod_{p \gt 2} \left(1 - \frac{1}{(p-1)^2}\right) = 2C_2 \approx 1.32032.$$

</details>

---

## 参考

- R. C. Vaughan, *The Hardy–Littlewood Method*, 2nd ed., Cambridge University Press (1997), Ch. 1–4（圆法标准圣经：Waring 问题、Weyl 不等式、Hua 引理与三素数定理）。
- M. B. Nathanson, *Additive Number Theory: The Classical Bases*, Springer GTM 164 (1996), Ch. 4–5, 8（清晰可读的 Waring 与 Vinogradov 三素数入门）。
- H. Iwaniec & E. Kowalski, *Analytic Number Theory*, AMS (2004), Ch. 8（Weyl 与 van der Corput 指数和）、Ch. 11（Kloosterman 和与 Weil 界）、Ch. 20（圆法）。
- H. Davenport, *Multiplicative Number Theory*, 3rd ed., Springer GTM 74 (2000), Ch. 25–26（三素数定理精讲）。
