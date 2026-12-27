# 陈氏定理（1+2）：陈氏转换与现代精简证明

> 路线图位置：数论与自守形式 · 第五部分（筛法与加性数论）· 第 14 章
> 前置知识：[第 12 章 筛法入门（Mertens、线性筛与奇偶障碍）](./12-sieve-theory-linear-sieve-parity.md)、[第 13 章 大筛法、Vaughan 恒等式与 Bombieri–Vinogradov / 潘承洞均值定理](./13-large-sieve-vaughan-bombieri-vinogradov.md)；本科微积分（定积分与分部求和）。
> 学习目标：完整推导出哥德巴赫奇异级数 $\mathfrak{S}(N)$；用 Richert 加权筛不等式在参数 $z = N^{1/8}, y = N^{1/3}$ 下把“1+2”归约为三项估算；掌握整篇证明的灵魂——**陈氏转换（Chen's Switching Principle）**如何翻转待筛对象绕过奇偶障碍；亲手算完三项积分，亲眼看到总系数 $2\ln\frac{3}{2} - 2\int_{1/8}^{1/3}\frac{\ln(2-3u)}{u(1-u)}\,\mathrm{d}u \approx +0.08476 \gt 0$ 宣告“1+2”成立。

---

## 1. 一句话总结

**陈景润（1966 宣布，1973 完整发表）证明了每个充分大的偶数 $N$ 都能表为一个素数 $p$ 加一个至多两个素因子之积 $P_2$（简称“1+2”），至今仍是人类距离哥德巴赫猜想最近的一步。** 现代精简证法（Ross 1975 / Halberstam–Richert 1974 / Nathanson 第 10 章）只需把筛选阈值定在 $z = N^{1/8}$、$y = N^{1/3}$：前两项全部落在 [第 12 章](./12-sieve-theory-linear-sieve-parity.md) 线性筛的初等闭式解区间，合并给出 $+2\ln\frac{3}{2} \approx +0.81093$；对唯一漏网的“三素数乘积 $N - p = p_1 p_2 p_3$”，**陈氏转换**把问题反转成“在集合 $\mathcal{B} = \{N - p_1 p_2 p_3\}$ 中给**素数** $p$ 找**上界**”，从而彻底绕开奇偶障碍并借助 [第 13 章](./13-large-sieve-vaughan-bombieri-vinogradov.md) 的潘承洞双线性均值定理算出扣除项 $-0.72617$——最终留下严格为正的常数 $+0.08476 \gt 0$，一举收官！

---

## 2. 定理陈述与哥德巴赫奇异级数 $\mathfrak{S}(N)$

称正整数 $n$ 为**殆素数 $P_2$**（almost prime），如果 $n$ 至多有 $2$ 个素因子（计重数，即 $n = p$ 或 $n = p_1 p_2$，允许 $p_1 = p_2$）。对任意偶数 $N \ge 4$，记表示个数为

$$P_2(N) := \bigl\lvert\bigl\{p \le N \colon p\text{ 为素数且 } N - p \in P_2\bigr\}\bigr\rvert.$$

**定理（陈景润，1973；现代精简常数版）**：对一切充分大的偶数 $N$，有

$$\boxed{\;P_2(N) \ge 0.084\,\mathfrak{S}(N)\,\frac{N}{(\ln N)^2},\;}$$

其中**哥德巴赫奇异级数（singular series）**定义为

$$\boxed{\;\mathfrak{S}(N) := 2 C_2 \prod_{\substack{p \mid N \\ p \gt 2}} \frac{p - 1}{p - 2}, \qquad C_2 := \prod_{p \gt 2} \left(1 - \frac{1}{(p - 1)^2}\right) \approx 0.6601618.\;}$$

特别地，因 $\mathfrak{S}(N) \ge 2 C_2 \approx 1.32032 \gt 1$，当 $N \to \infty$ 时 $P_2(N) \to \infty$——充分大的偶数不仅**存在**“1+2”表示，而且有 $\gg \frac{N}{(\ln N)^2}$ 种不同表示！

### 2.1 待筛集合 $\mathcal{A}$ 与 $V(z)$ 的精确推导

固定充分大的偶数 $N$，定义待筛集合与筛选素数集：

$$\mathcal{A} := \bigl\{N - p \colon p \le N,\; p \nmid N\bigr\}, \qquad \mathcal{P} := \bigl\{p \text{ 为素数} \colon p \nmid N\bigr\}.$$

（为何把 $p \mid N$ 的素数从 $\mathcal{A}$ 和 $\mathcal{P}$ 里剔除？因为若 $p \mid N$，则 $p \mid (N - p)$，这部分只含 $O(\ln N)$ 个素数，剔除后每个 $a \in \mathcal{A}$ 自动与 $N$ 互素，包括因为 $2 \mid N$ 而**全部为奇数**！）

对每个无平方因子 $d \mid P(z)$（从而 $\gcd(d, N) = 1$）：

$$\lvert \mathcal{A}_d \rvert = \lvert\{p \le N \colon p \equiv N \pmod d\}\rvert = \pi(N; d, N) = \frac{\mathrm{li}(N)}{\varphi(d)} + r_d.$$

对照 [第 12 章](./12-sieve-theory-linear-sieve-parity.md) 的标准记号，有

$$X = \mathrm{li}(N) \sim \frac{N}{\ln N}, \qquad \frac{\omega(p)}{p} = \begin{cases} \dfrac{1}{p - 1}, & p \nmid N, \\ 0, & p \mid N. \end{cases}$$

现在精确计算主项乘积 $V(z) = \prod_{p \lt z, p \nmid N}\left(1 - \frac{1}{p - 1}\right)$！利用 [第 12 章](./12-sieve-theory-linear-sieve-parity.md) 自检题 1 的推导，把乘积与 Mertens 第三定理 $\prod_{p \lt z}(1 - 1/p) \sim e^{-\gamma}/\ln z$ 作比（**特别注意 $p = 2 \mid N$ 不在 $V(z)$ 里，额外带来因子 $(1 - 1/2)^{-1} = 2$**！）：

$$\frac{V(z)}{\prod_{p \lt z}(1 - 1/p)} = 2 \prod_{\substack{2 \lt p \lt z \\ p \nmid N}} \frac{1 - \frac{1}{p-1}}{1 - \frac{1}{p}} \cdot \prod_{\substack{2 \lt p \lt z \\ p \mid N}} \frac{1}{1 - \frac{1}{p}} = 2 \prod_{2 \lt p \lt z} \left(1 - \frac{1}{(p-1)^2}\right) \cdot \prod_{\substack{2 \lt p \lt z \\ p \mid N}} \frac{p - 1}{p - 2}.$$

对每个奇素因子 $p \mid N$，因为 $N$ 的大于 $z = N^{1/8}$ 的素因子至多只有 $7$ 个，每个乘子 $\frac{p-1}{p-2} = 1 + O(N^{-1/8})$，补全全部 $p \mid N$ 与 $p \gt 2$ 只差 $1 + O(1/\ln z)$！于是立得：

$$\boxed{\;V(z) = \mathfrak{S}(N)\,\frac{e^{-\gamma}}{\ln z}\left(1 + O\!\left(\frac{1}{\ln z}\right)\right).\;}$$

---

## 3. Richert 加权筛不等式：精确筛出三素数坏项

回忆 [第 12 章](./12-sieve-theory-linear-sieve-parity.md) 的教训：在无条件分布水平 $D = N^{1/2}(\ln N)^{-B}$ 下，我们不能取 $z = N^{1/3}$（否则 $s = 3/2 \lt 2 \implies f(s) = 0$）。按照 P. M. Ross（1975）与 Nathanson 第 10 章的精简设计，选定两个临界阈值：

$$\boxed{\;z := N^{1/8}, \qquad y := N^{1/3}.\;}$$

（为何选 $1/8$ 而不是陈景润原论文的 $1/10$？因为 $\frac{1/2}{1/8} = 4$ 刚好踩在线性筛闭式下界 $f(s) = \frac{2e^\gamma \ln(s-1)}{s}$ 的右端点上，后面全篇不需要解任何高阶数值微分-延迟方程！）

### 3.1 剔除含平方因子的微量误差

对于所有通过 $z$-筛的元素 $a \in \mathcal{A}$（即 $\gcd(a, P(z)) = 1$），首先剔除那些被某个素数平方 $q^2$（$q \ge z$）整除的坏元素。这样的 $a$ 至多有多少个？

$$\sum_{q \ge z} \left\lfloor \frac{N}{q^2} \right\rfloor \le N \sum_{q \ge N^{1/8}} \frac{1}{q^2} \ll \frac{N}{N^{1/8}} = N^{7/8},$$

与我们要证明的主项 $\asymp N / (\ln N)^2$ 相比小了整整一个 $N^{1/8}$ 幂次，完全可忽略！

### 3.2 构造权重函数 $w(a)$ 并逐类穷举

剩下的元素 $a \in \mathcal{A}$ 满足：$\gcd(a, P(z)) = 1$、无平方因子、且 $a = N - p \lt N$。把唯一的“麻烦三素数组合”单独定义为一个集合：

$$\mathcal{C} := \bigl\{a = N - p \in \mathcal{A} \colon a = p_1 p_2 p_3,\; z \le p_1 \lt y \le p_2 \lt p_3\bigr\}.$$

对每个无平方因子且通过 $z$-筛的 $a \in \mathcal{A}$，赋予 **Richert–Chen 权重**：

$$w(a) := 1 - \frac{1}{2}\sum_{\substack{z \le q \lt y \\ q \mid a}} 1 - \frac{1}{2}\,\mathbf{1}_{a \in \mathcal{C}}.$$

下面逐一检查 $a$ 的总素因子个数 $\Omega(a)$ 与落在 $[z, y)$ 内的素因子个数 $t$：

| 总素因子个数 $\Omega(a)$ | 落在 $[z, y)$ 的个数 $t$ | 落在 $[y, N)$ 的个数 $u$ | 是否可能发生（由 $a \lt N$ 检验） | 权重 $w(a)$ |
|---:|---:|---:|---|---:|
| $1$ 或 $2$（即 $a \in P_2$！） | $0, 1, 2$ | $0, 1, 2$ | 可能 | $\le 1$ |
| $\ge 3$ | $t \ge 3$ | 任意 | 可能（最多 $7$ 个） | $1 - \frac{t}{2} \le -\frac{1}{2} \lt 0$ |
| $\ge 3$ | $t = 2$ | $u \ge 1$ | 可能 | $1 - \frac{2}{2} = 0$ |
| $\ge 4$ | $t = 1$ | $u \ge 3$ | **不可能！**（$z y^3 = N^{1/8 + 1} = N^{9/8} \gt N$） | — |
| $3$ | $t = 1$ | $u = 2$ | **可能，且恰等价于 $a \in \mathcal{C}$！** | $1 - \frac{1}{2} - \frac{1}{2} = 0$ |
| $\ge 3$ | $t = 0$ | $u \ge 3$ | **不可能！**（$y^3 = N$，而 $a \lt N$） | — |

**看这张表，每一行都严丝合缝！**
- 只要 $a$ 含 $\ge 3$ 个素因子，就必有 $w(a) \le 0$；
- 只要 $a \in P_2$，就有 $w(a) \le 1$！

对所有 $\gcd(a, P(z)) = 1$ 的 $a \in \mathcal{A}$ 求和（并加回被忽略的平方因子误差 $O(N^{7/8})$），立即得到陈氏定理的总起跑线——**核心加权下界不等式**：

$$\boxed{\;P_2(N) \ge S(\mathcal{A}, \mathcal{P}, z) - \frac{1}{2}\sum_{\substack{z \le q \lt y \\ q \nmid N}} S(\mathcal{A}_q, \mathcal{P}, z) - \frac{1}{2}\lvert \mathcal{C} \rvert - O(N^{7/8}).\;}$$

---

## 4. 前两项的解析计算：全程闭式解！

取分布水平 $D := N^{1/2}(\ln N)^{-B}$（$B$ 由 [第 13 章](./13-large-sieve-vaughan-bombieri-vinogradov.md) Bombieri–Vinogradov 定理按 $A = 10$ 选定）。把公共量级记作

$$M_0(N) := \mathfrak{S}(N)\,\frac{N}{(\ln N)^2}.$$

### 4.1 第 1 项：$S(\mathcal{A}, \mathcal{P}, z)$ 的线性筛下界

这里 $z = N^{1/8}$，筛选参数为

$$s = \frac{\ln D}{\ln z} = \frac{\frac{1}{2}\ln N - B\ln\ln N}{\frac{1}{8}\ln N} = 4 - o(1).$$

套用 [第 12 章](./12-sieve-theory-linear-sieve-parity.md) Jurkat–Richert 线性筛下界定理与闭式公式 $f(4) = \frac{2e^\gamma \ln(4 - 1)}{4} = \frac{e^\gamma \ln 3}{2}$，结合 $X \sim \frac{N}{\ln N}$ 与 $V(N^{1/8}) \sim \mathfrak{S}(N)\frac{8e^{-\gamma}}{\ln N}$：

$$S(\mathcal{A}, \mathcal{P}, z) \ge \bigl(X V(z) f(4) - o(M_0)\bigr) - \sum_{d \lt D} \lvert r_d\rvert.$$

余项和直接由 Bombieri–Vinogradov 定理压成 $O\bigl(N/(\ln N)^{10}\bigr) = o(M_0)$！于是第 1 项主常数（$e^{-\gamma}$ 与 $e^\gamma$ 精准相消！）为：

$$\boxed{\;C_1 = 8 e^{-\gamma} \cdot \frac{e^\gamma \ln 3}{2} = 4\ln 3 \approx 4.39445.\;}$$

### 4.2 第 2 项：$-\frac{1}{2}\sum_{z\le q\lt y} S(\mathcal{A}_q, \mathcal{P}, z)$ 的线性筛上界

对每个素数 $q \in [N^{1/8}, N^{1/3})$（$q \nmid N$），子集 $\mathcal{A}_q$ 的主项密度缩小为 $X_q = \frac{X}{q - 1} \sim \frac{N}{q\ln N}$，而它能承受的剩余分布水平变为 $D_q := D / q$（保证总模数 $dq \lt D$！）。写 $q = N^u$（$u \in [1/8, 1/3]$），对应的筛选参数为：

$$s_q = \frac{\ln(D/q)}{\ln z} = \frac{(\frac{1}{2} - u)\ln N - B\ln\ln N}{\frac{1}{8}\ln N} = 4 - 8u - o(1).$$

**见证奇迹的时刻**：当 $u$ 跑遍 $[1/8, 1/3]$ 时，

$$s_q \in \left[\frac{4}{3},\; 3\right] \subset (0, 3]!$$

也就是说，**$s_q$ 全程严格落在上界闭式解 $F(s) = \frac{2e^\gamma}{s}$ 的有效区间里**！代入 Jurkat–Richert 线性筛上界：

$$S(\mathcal{A}_q, \mathcal{P}, z) \le \frac{X}{q - 1}\,V(z)\,\bigl(F(s_q) + o(1)\bigr) + \sum_{d \lt D/q} \lvert r_{dq}\rvert.$$

先看余项总和：对所有 $z \le q \lt y$ 与 $d \lt D/q$ 求和，令 $m = dq \lt D$，每个 $m$ 至多有 $7$ 个大于 $N^{1/8}$ 的素因子 $q$，故 $\sum_{q}\sum_{d \lt D/q}\lvert r_{dq}\rvert \le 7 \sum_{m \lt D}\lvert r_m\rvert \ll N/(\ln N)^{10} = o(M_0)$（同样直接被经典 Bombieri–Vinogradov 秒杀！）。

再算主项对素数 $q = N^u$ 的求和。由素数定理（或 Mertens 第二定理的分部求和），对任意光滑函数 $g(u)$ 有替换规律 $\sum_{q = N^u} \frac{g(u)}{q} \sim \int \frac{g(u)}{u}\,\mathrm{d}u$（验证：$q = N^u \implies \frac{\mathrm{d}q}{q\ln q} = \frac{\ln N\,\mathrm{d}u}{u\ln N} = \frac{\mathrm{d}u}{u}$！）。代入 $X V(z) \sim 8 e^{-\gamma} M_0(N)$ 与 $F(4 - 8u) = \frac{2e^\gamma}{4 - 8u}$：

$$\frac{1}{2}\sum_{z \le q \lt y} S(\mathcal{A}_q, \mathcal{P}, z) \le \left(\frac{1}{2}\int_{1/8}^{1/3} 8e^{-\gamma} \cdot \frac{2e^\gamma}{4 - 8u}\,\frac{\mathrm{d}u}{u} + o(1)\right) M_0(N).$$

这个积分可以**初等手算到底**！用部分分式 $\frac{8}{u(4-8u)} = \frac{2}{u(1-2u)} = 2\left(\frac{1}{u} + \frac{2}{1 - 2u}\right)$：

$$C_2 := \int_{1/8}^{1/3} 2\left(\frac{1}{u} + \frac{2}{1 - 2u}\right)\mathrm{d}u = 2\left[\ln\frac{u}{1 - 2u}\right]_{1/8}^{1/3} = 2\left(\ln\frac{1/3}{1/3} - \ln\frac{1/8}{3/4}\right) = 2\ln 6 \approx 3.58352!$$

把前两项一合，常数美得像艺术品：

$$\boxed{\;C_1 - C_2 = 4\ln 3 - 2\ln 6 = 2\ln\frac{9}{6} = 2\ln\frac{3}{2} \approx 0.81093.\;}$$

---

## 5. 陈氏转换（Chen's Switching）：翻转角色绕过奇偶障碍

现在只剩最后一只拦路虎：要给

$$\lvert \mathcal{C} \rvert = \bigl\lvert\bigl\{p \le N \colon N - p = p_1 p_2 p_3,\; N^{1/8} \le p_1 \lt N^{1/3} \le p_2 \lt p_3\bigr\}\bigr\rvert$$

找一个**足够小的上界**（只要 $\frac{1}{2}\lvert\mathcal{C}\rvert \lt 0.81093\,M_0(N)$，我们就赢了！）。

如果在原来的 $\mathcal{A} = \{N - p\}$ 上硬筛，我们根本没办法用线性筛精准抓住“恰为三个素数之积”——因为那是奇偶性问题。

**陈景润（1966/1973）的神来之笔**：既然方程 $p + p_1 p_2 p_3 = N$ 在左边和右边是完全对称的，**为什么不把角色反过来**？

定义**转换后的新待筛集合**：

$$\boxed{\;\mathcal{B} := \bigl\{N - p_1 p_2 p_3 \colon N^{1/8} \le p_1 \lt N^{1/3} \le p_2 \lt p_3,\; p_1 p_2 p_3 \lt N,\; \gcd(p_1 p_2 p_3, N) = 1\bigr\}.\;}$$

现在我们要在 $\mathcal{B}$ 中数的是**素数 $p = N - p_1 p_2 p_3$ 的个数**！而且这次我们需要的是**上界**，不是下界——**奇偶障碍只封杀下界（$f(s) = 0$），从不封杀上界（$F(s)$ 永远有限）！**

取筛选阈值 $z_B := N^{1/4}$。任何落在 $\mathcal{B}$ 里的素数 $p$，要么 $p \lt z_B$（至多 $N^{1/4}$ 个），要么 $p \ge z_B$ 从而不被任何小于 $z_B$ 的素数整除！于是立得：

$$\lvert \mathcal{C} \rvert \le S(\mathcal{B}, \mathcal{P}, z_B) + N^{1/4}.$$

### 5.1 集合 $\mathcal{B}$ 的大小 $\lvert\mathcal{B}\rvert$（精确二重积分）

先把 $\lvert\mathcal{B}\rvert$ 算清楚！固定 $p_1 = N^u$（$u \in [1/8, 1/3]$）与 $p_2 = N^v$。由 $p_2 \lt p_3$ 且 $p_1 p_2 p_3 \lt N$，必有 $p_2 \lt \sqrt{N/p_1} = N^{(1-u)/2}$，即 $v \in [1/3, (1-u)/2]$。对固定的 $(p_1, p_2)$，第三个素数 $p_3$ 跑遍 $(p_2, N/(p_1 p_2))$，由素数定理其个数为

$$\pi\!\left(\frac{N}{p_1 p_2}\right) - \pi(p_2) \sim \frac{N}{p_1 p_2 \ln\bigl(N/(p_1 p_2)\bigr)} = \frac{N^{1 - u - v}}{(1 - u - v)\ln N}.$$

（当 $p_2$ 极靠近 $\sqrt{N/p_1}$ 时减去 $\pi(p_2)$ 的边界层测度趋于 $0$。）现在依次对 $p_2 = N^v$（权重 $\frac{1}{p_2} \leftrightarrow \frac{\mathrm{d}v}{v}$）与 $p_1 = N^u$（权重 $\frac{1}{p_1} \leftrightarrow \frac{\mathrm{d}u}{u}$）用分部求和：

$$\lvert \mathcal{B} \rvert \sim \frac{N}{\ln N} \int_{1/8}^{1/3} \frac{\mathrm{d}u}{u} \int_{1/3}^{(1-u)/2} \frac{\mathrm{d}v}{v(1 - u - v)}.$$

**内层积分又是初等闭式解！** 由部分分式 $\frac{1}{v(1-u-v)} = \frac{1}{1-u}\left(\frac{1}{v} + \frac{1}{1-u-v}\right)$：

$$\int_{1/3}^{(1-u)/2} \frac{\mathrm{d}v}{v(1 - u - v)} = \frac{1}{1 - u}\left[\ln\frac{v}{1 - u - v}\right]_{1/3}^{(1-u)/2} = \frac{1}{1 - u}\left(\ln 1 - \ln\frac{1/3}{2/3 - u}\right) = \frac{\ln(2 - 3u)}{1 - u}!$$

因此，集合 $\mathcal{B}$ 的渐近规模精确等于：

$$\boxed{\;\lvert \mathcal{B} \rvert \sim I \cdot \frac{N}{\ln N}, \qquad I := \int_{1/8}^{1/3} \frac{\ln(2 - 3u)}{u(1 - u)}\,\mathrm{d}u \approx 0.3630837.\;}$$

### 5.2 用线性筛上界 + 潘承洞均值定理估算 $S(\mathcal{B}, \mathcal{P}, z_B)$

检验 $\mathcal{B}$ 的局部密度与分布水平：
- 对每个不整除 $N$ 的素数 $p \lt z_B$，$p \mid (N - p_1 p_2 p_3) \iff p_1 p_2 p_3 \equiv N \pmod p$。因 $(N, p) = 1$，它落在模 $p$ 的 $\varphi(p) = p - 1$ 个互素剩余类之一，故局部密度仍是 $\frac{\omega(p)}{p} = \frac{1}{p - 1}$（对 $p \mid N$ 有 $\omega(p) = 0$），因此主项乘积依然满足：

$$V(z_B) = V(N^{1/4}) = \mathfrak{S}(N)\,\frac{4e^{-\gamma}}{\ln N}\bigl(1 + o(1)\bigr)!$$

- **分布水平**：令 $m = p_1 \in [N^{1/8}, N^{1/3})$、$k = p_2 p_3 \in [N^{2/3}, N^{7/8}]$。如 [第 13 章](./13-large-sieve-vaughan-bombieri-vinogradov.md) 第 6 节与自检题 5 所示，$p_1 \cdot (p_2 p_3)$ 天生是一个双线性卷积 $\alpha * \beta$，直接调用**潘承洞均值定理（双线性 Bombieri–Vinogradov）**，余项和在 $D = N^{1/2}(\ln N)^{-B}$ 以内满足 $\sum_{d \lt D}\lvert r_d(\mathcal{B})\rvert \ll N/(\ln N)^{10} = o(M_0)$！

现在套用 Jurkat–Richert 线性筛**上界**！此时 $z_B = N^{1/4}$、$D = N^{1/2}(\ln N)^{-B}$，筛选参数恰好为 $s_B = \frac{1/2}{1/4} = 2 - o(1)$，对应 $F(2) = e^\gamma$：

$$S(\mathcal{B}, \mathcal{P}, z_B) \le \lvert \mathcal{B} \rvert \cdot V(N^{1/4})\,\bigl(F(2) + o(1)\bigr) + o(M_0)$$

$$= \left(I\frac{N}{\ln N}\right)\left(\mathfrak{S}(N)\frac{4e^{-\gamma}}{\ln N}\right)\bigl(e^\gamma + o(1)\bigr) = \bigl(4I + o(1)\bigr)\,M_0(N)!$$

（顺便一提：因为对所有 $0 \lt s_B \le 3$ 都有 $F(s_B)/\ln z_B = 2e^\gamma / \ln D = 4e^\gamma / \ln N$，所以不管取 $z_B = N^{1/4}$、$N^{1/3}$ 还是 $N^{1/5}$，上界常数永远锁定在 $4I$！）

乘上 Richert 不等式里 $\lvert\mathcal{C}\rvert$ 前面的系数 $-\frac{1}{2}$，得到第 3 项扣除常数：

$$\boxed{\;C_3 = \frac{1}{2} \cdot 4I = 2I = 2\int_{1/8}^{1/3} \frac{\ln(2 - 3u)}{u(1 - u)}\,\mathrm{d}u \approx 0.72617.\;}$$

---

## 6. 决胜时刻与瘦身史：+0.08476 宣告“1+2”成立！

把三项主常数合在一起，代入第 3 节的核心加权下界不等式：

$$\frac{P_2(N)}{M_0(N)} \ge C_1 - C_2 - C_3 - o(1) = 4\ln 3 - 2\ln 6 - 2\int_{1/8}^{1/3} \frac{\ln(2 - 3u)}{u(1 - u)}\,\mathrm{d}u - o(1)$$

$$\boxed{\;= 2\ln\frac{3}{2} - 2I - o(1) \approx 0.81093 - 0.72617 - o(1) = +0.08476 - o(1) \gt 0!\;}$$

对一切充分大的偶数 $N$，当误差项 $o(1) \lt 0.00076$ 时即有 $P_2(N) \ge 0.084\,\mathfrak{S}(N)\frac{N}{(\ln N)^2} \gt 0$——**陈氏定理（1+2）证明完毕！** $\square$

### 6.1 为什么陈景润原论文几十页，现代教材只需二十页？

下表对比了“1+2”从 1973 年到现代教材的瘦身脉络：

| 版本 | 阈值参数 | 均值定理引擎 | 最终常数（相对于 $\mathfrak{S}(N)\frac{N}{(\ln N)^2}$） | 篇幅与特点 |
|---|---|---|---|---|
| 陈景润（1973） | $z = N^{1/10}, y = N^{1/3}$ | 从零手推专用于 $p_1 p_2 p_3$ 的均值定理 | $\approx 0.335$（即 $0.67\,C_2\prod\cdots$） | 约 40 页；$s=5$ 需数值逼近 Buchstab 方程，极繁琐 |
| Halberstam–Richert（1974）& Ross（1975） | $z = N^{1/8}, y = N^{1/3}$ | 简化版双线性均值定理 | $\approx 0.08476$（取 $1/10$ 可更大） | 约 20 页；全闭式初等积分，牺牲一点常数换极大清晰度 |
| 潘承洞、丁夏畦、王元（1975） | $z = N^{1/10}$ 等优化 | **潘承洞新均值定理**（统一双线性卷积） | 进一步优化 | 彻底模块化均值定理，不再为每个集合重造轮子 |
| Nathanson（1996，《Additive Number Theory》Ch. 10） | $z = N^{1/8}, y = N^{1/3}$ | 现代 Vaughan + 大筛法 + 双线性 BV | $\approx 0.084$ | 约 20 页；本讲义第 12–14 章即对应此现代标准路线 |

### 6.2 尾声：为何同样的方法跨不过“1+1”？

读完这一整套行云流水的证明，你可能会问：既然陈氏转换这么厉害，能不能再多转一次，或者调一调权重，把“1+2”推到哥德巴赫猜想“1+1”？

回顾 [第 12 章](./12-sieve-theory-linear-sieve-parity.md) 的 Selberg 奇偶障碍，答案清晰得令人叹服：
- 在“1+2”里，允许 $P_2$ 的存在**同时包含了奇数个素因子（$1$ 个：素数 $p$）和偶数个素因子（$2$ 个：$p_1 p_2$）**！也就是说，目标集合 $P_2$ 对素因子个数的奇偶性是“不挑食”的，从而绕开了奇偶障碍。
- 在陈氏转换的 $\mathcal{B} = \{N - p_1 p_2 p_3\}$ 里，虽然我们在筛素数（奇数个素因子），但我们要的是**上界**，上界也不怕奇偶障碍！
- 反过来，如果硬要证明“1+1”（只留 $1$ 个素因子，剔除 $2$ 个素因子），就必须给**纯奇数素因子集**找到一个**正下界**——哪怕假定极强的 Elliott–Halberstam 猜想（$\theta = 1 - \varepsilon$），筛选比也只够到 $s = 2$，而 $f(2) = 0$ 依然把大门死死焊住。

因此，要彻底攻克哥德巴赫猜想“1+1”，必须引入能够**打破奇偶障碍**的非筛法新输入（例如围绕自守形式、三元圆法推广或新型双线性和的突破）。而陈氏定理至今仍是加性数论史上一座绕过奇偶障碍的奇迹丰碑。

---

## 7. 小结

- **奇异级数**：偶数 $N$ 剔除 $p \mid N$ 后，主项乘积满足 $V(z) \sim \mathfrak{S}(N)\frac{e^{-\gamma}}{\ln z}$，其中 $\mathfrak{S}(N) = 2C_2\prod_{p\mid N, p\gt 2}\frac{p-1}{p-2}$。
- **Richert 加权筛**：选 $z = N^{1/8}, y = N^{1/3}$，通过权重 $w(a) = 1 - \frac{1}{2}\sum_{z\le q\lt y, q\mid a} 1 - \frac{1}{2}\mathbf{1}_{a\in\mathcal{C}}$，把所有含 $\ge 3$ 个素因子的合数压到 $\le 0$，只留下 $S(\mathcal{A}, z)$、$-\frac{1}{2}\sum S(\mathcal{A}_q, z)$ 与 $-\frac{1}{2}\lvert\mathcal{C}\rvert$ 三项。
- **前两项全闭式**：$s = 4$ 处 $f(4) = \frac{e^\gamma\ln 3}{2}$ 给 $C_1 = 4\ln 3$；$s_q = 4 - 8u \in [4/3, 3]$ 处 $F(s_q) = \frac{2e^\gamma}{s_q}$ 积出 $C_2 = 2\ln 6$，合并得 $2\ln(3/2) \approx 0.81093$。
- **陈氏转换**：改在 $\mathcal{B} = \{N - p_1 p_2 p_3\}$ 上用线性筛**上界**（配合潘承洞双线性均值定理）估计素数个数，积分算出 $C_3 = 2I \approx 0.72617$；最终正余量 $0.81093 - 0.72617 = +0.08476 \gt 0$ 证毕“1+2”。

---

## 自检问题

**1.** 为什么在陈氏定理（及哥德巴赫猜想）中，$N$ 必须是**偶数**？如果把本篇的奇异级数推导照搬到**奇数** $N \ge 9$ 上，在 $p = 2$ 处会发生什么？

<details markdown="1"><summary>点击显示答案</summary>

如果 $N$ 是奇数，那么 $2 \nmid N$，所以 $p = 2$ 必须进入筛选素数集 $\mathcal{P} = \{p \colon p \nmid N\}$！

此时考察 $p = 2$ 的局部密度：在 $\mathcal{A} = \{N - q \colon q \le N\}$ 中，几乎所有素数 $q$ 都是奇数，因此 $N - q$ 是**偶数**，被 $2$ 整除的概率是 $\frac{\omega(2)}{2} = \frac{1}{2 - 1} = 1$！于是主项乘积中 $p = 2$ 的因子变成

$$1 - \frac{\omega(2)}{2} = 1 - 1 = 0 \implies V(z) = 0!$$

几何/算术含义一目了然：当 $N$ 为奇数时，除了 $q = 2$（仅给 $N - 2$ 一个数，最多出现一次）之外，全部 $N - q$ 都是偶数，所以奇数不可能有 $\gg N/(\ln N)^2$ 种 $p + P_2$ 表示（除非把 $2 \cdot p'$ 算作 $P_2$，但那只是 $N - 2p'$ 为素数的另一种问题；在 $\mathcal{P}$ 筛去 $2$ 时根本一个也不剩）。只有 $N$ 为偶数时，$2 \mid N$ 使得 $p = 2$ 自动退出筛选，反而在 $V(z)$ 里贡献因子 $(1 - 1/2)^{-1} = 2$！$\square$

</details>

**2.** 在第 3.2 节的权重表里，如果我们把 $y = N^{1/3}$ 改成 $y = N^{1/4}$（仍保持 $z = N^{1/8}$），表里哪一行会突然失效，导致权重不等式不再成立？

<details markdown="1"><summary>点击显示答案</summary>

检查最后两行（$t = 0$ 与 $t = 1$）：

1. 当 $t = 0$（全部素因子 $\ge y = N^{1/4}$）时，**3 个素因子**的乘积下界变成 $y^3 = N^{3/4} \lt N$，所以 $a = p_1 p_2 p_3$（$p_1, p_2, p_3 \ge N^{1/4}$）现在**完全可能发生**！但它的权重是 $w(a) = 1 - 0 - 0 = +1 \gt 0$，会把大量 $P_3$ 误算进 $P_2(N)$！
2. 当 $t = 1$（$1$ 个素因子在 $[N^{1/8}, N^{1/4})$）时，**4 个素因子**的乘积下界变成 $z y^3 = N^{1/8 + 3/4} = N^{7/8} \lt N$，所以 $P_4$ 也会混进来且权重为 $1 - \frac{1}{2} = +\frac{1}{2} \gt 0$！

因此，$y \ge N^{1/3}$ 是杀光 $t = 0$ 型三素数与 $t = 1$ 型四素数的**最低门槛**——取 $y = N^{1/3}$ 正好同时锁死 $y^3 = N$ 与 $z y^3 = N^{9/8} \gt N$！$\square$

</details>

**3.** 验证在第 4.2 节中，若把 $z$ 从 $N^{1/8}$ 改为 $N^{1/6}$（仍取 $y = N^{1/3}$、$D = N^{1/2}(\ln N)^{-B}$），前两项合并后的常数 $C_1 - C_2$ 变成多少？此时甚至还没扣第 3 项，结果怎么样？

<details markdown="1"><summary>点击显示答案</summary>

当 $z = N^{1/6}$ 时：

- **第 1 项**：$s = \frac{1/2}{1/6} = 3$，$V(N^{1/6}) \sim 6e^{-\gamma}\mathfrak{S}(N)/\ln N$，$f(3) = \frac{2e^\gamma\ln 2}{3}$，故

$$C_1 = 6 e^{-\gamma} \cdot \frac{2e^\gamma \ln 2}{3} = 4\ln 2 \approx 2.77259.$$

- **第 2 项**：对 $q = N^u$（$u \in [1/6, 1/3]$），$s_q = \frac{1/2 - u}{1/6} = 3 - 6u \in [1, 2] \subset (0, 3]$，仍全在闭式区间！

$$C_2 = \frac{1}{2}\int_{1/6}^{1/3} 6 e^{-\gamma}\cdot \frac{2e^\gamma}{3 - 6u}\,\frac{\mathrm{d}u}{u} = \int_{1/6}^{1/3} \frac{2\,\mathrm{d}u}{u(1 - 2u)} = 2\left[\ln\frac{u}{1 - 2u}\right]_{1/6}^{1/3} = 2\left(\ln 1 - \ln\frac{1/6}{2/3}\right) = 2\ln 4 = 4\ln 2!$$

于是两项一减：

$$C_1 - C_2 = 4\ln 2 - 4\ln 2 = 0!!$$

还没扣陈氏转换第 3 项就已经归零了！这道计算极具震撼力：它表明在 $y = N^{1/3}$ 下，$z = N^{1/6}$ 刚好跌破盈亏平衡点；必须把 $z$ 压得比 $N^{1/6}$ 更小（例如 $z = N^{1/8}$ 得 $2\ln(3/2) \approx 0.811$），才能攒出足够正余量去支付第 3 项陈氏转换的账单！$\square$

</details>

**4.** 试不用数值积分，仅用初等不等式 $\ln(1 + x) \le x$（对 $x \ge 0$）给第 5 节积分 $I = \int_{1/8}^{1/3} \frac{\ln(2 - 3u)}{u(1-u)}\,\mathrm{d}u$ 找一个粗糙但完全解析的上界，检验是否能不靠计算机就证明 $2\ln(3/2) - 2I \gt 0$？（若 $\ln(1+x)\le x$ 略松，试试二阶泰勒上界或分段！）

<details markdown="1"><summary>点击显示答案</summary>

先试一阶上界 $\ln(2 - 3u) = \ln(1 + (1 - 3u)) \le 1 - 3u$：

$$\int_{1/8}^{1/3} \frac{1 - 3u}{u(1 - u)}\,\mathrm{d}u = \int_{1/8}^{1/3}\left(\frac{1}{u} - \frac{2}{1 - u}\right)\mathrm{d}u = \Big[\ln u + 2\ln(1 - u)\Big]_{1/8}^{1/3} = \ln\frac{8}{3} + 2\ln\frac{16}{21} = \ln\frac{2048}{1323} \approx 0.43696.$$

乘以 $2$ 得 $0.87392 \gt 0.81093$，一阶上界略微松了一点点！

改用同样完全初等的三阶截断上界 $\ln(1 + x) \le x - \frac{x^2}{2} + \frac{x^3}{3}$（对所有 $x \ge 0$ 严格成立！）。在 $u \in [1/8, 1/3]$ 上 $x = 1 - 3u \in [0, 5/8]$，且对 $x \in [0, 5/8]$ 显然有 $\frac{x^2}{2} - \frac{x^3}{3} = x^2\left(\frac{1}{2} - \frac{x}{3}\right) \ge x^2\left(\frac{1}{2} - \frac{5}{24}\right) = \frac{7}{24}x^2$，即

$$\ln(1 + x) \le x - \frac{7}{24}x^2 \qquad \left(0 \le x \le \frac{5}{8}\right).$$

把减去的修正项积出来：因 $x = 1 - 3u$，

$$\int_{1/8}^{1/3} \frac{(1 - 3u)^2}{u(1 - u)}\,\mathrm{d}u = \int_{1/8}^{1/3}\left(\frac{1}{u} + \frac{4}{1 - u} - 9\right)\mathrm{d}u = \ln\frac{8}{3} - 4\ln\frac{16}{21} - \frac{15}{8} \approx 0.98083 + 1.08774 - 1.87500 = 0.19356.$$

乘以 $\frac{7}{24}$ 得修正至少 $0.05646$！于是

$$I \le 0.43696 - 0.05646 = 0.38051 \implies 2I \le 0.76101 \lt 0.81093 = 2\ln\frac{3}{2}!$$

差值至少 $+0.0499 \gt 0$——完全不用任何数值积分表，纯纸笔就能严格证完陈氏定理！$\square$

</details>

**5.** 在陈氏转换的第 5.2 节中，我们取了 $z_B = N^{1/4}$ 来上界估计 $\lvert\mathcal{C}\rvert \le S(\mathcal{B}, \mathcal{P}, z_B) + z_B$。如果我们把 $z_B$ 改成 $N^{1/2}$ 或 $N^{1/6}$，主项上界系数 $4I$ 会改变吗？实际证明中为什么不能随便把 $z_B$ 取得太小（比如 $N^{1/10}$）或太大（比如 $N^{3/4}$）？

<details markdown="1"><summary>点击显示答案</summary>

由线性筛上界定理，$S(\mathcal{B}, \mathcal{P}, z_B)$ 的主项是 $\lvert\mathcal{B}\rvert V(z_B) F(s_B)$，其中 $s_B = \frac{\ln D}{\ln z_B} = \frac{\frac{1}{2}\ln N}{\ln z_B}$。

只要 $0 \lt s_B \le 3$（等价于 **$N^{1/6} \le z_B \lt N^{1/2}$**），就有闭式解 $F(s_B) = \frac{2e^\gamma}{s_B} = \frac{4e^\gamma \ln z_B}{\ln N}$！乘以 $V(z_B) \sim \mathfrak{S}(N)\frac{e^{-\gamma}}{\ln z_B}$ 后，$\ln z_B$ 与 $e^\gamma$ **完全相消**：

$$V(z_B) F(s_B) \sim \frac{4\,\mathfrak{S}(N)}{\ln N},$$

与 $z_B$ 无关，因此上界常数恒为 $4I$！

- **若 $z_B$ 取得太小（如 $z_B = N^{1/10}$）**：此时 $s_B = 5 \gt 3$，由第 12 章知 $s F(s)$ 在 $s \gt 3$ 时**严格递增**（因 $(sF(s))' = f(s-1) \gt 0$），所以 $V(z_B)F(s_B) = \frac{s_B F(s_B)}{e^\gamma}\cdot\frac{2\mathfrak{S}(N)}{\ln N}$ 反而**变大**（上界变松了，因为允许了更多合数混过 $z_B$-筛！）。
- **若 $z_B$ 取得太大（如 $z_B \ge D = N^{1/2}(\ln N)^{-B}$）**：违反线性筛定理要求 $z_B \le D$（且误差项 $z_B$ 会超过主项 $N/(\ln N)^2$！）。

因此 $z_B = N^{1/4}$（$s_B = 2$）既稳稳落在最优平台 $[N^{1/6}, D]$ 的正中央，又把 $z_B = N^{1/4}$ 误差压到可以忽略，是最干净的教科书选择。$\square$

</details>

---

## 参考

- J.-R. Chen（陈景润）, *On the representation of a larger even integer as the sum of a prime and the product of at most two primes*, Scientia Sinica 16 (1973), 157–176（原始经典论文）.
- P. M. Ross, *On Chen's theorem that each large even number has the form $p_1 + p_2$ or $p_1 + p_2 p_3$*, J. London Math. Soc. (2) 10 (1975), 500–506（大幅精简证法）.
- H. Halberstam & H.-E. Richert, *Sieve Methods*, Academic Press (1974), Ch. 11（陈氏定理的现代筛法表述）.
- Melvyn B. Nathanson, *Additive Number Theory: The Classical Bases*, Springer GTM 164 (1996), Ch. 10（约 20 页完整自足的现代教材版证明）.
- 潘承洞、潘承彪：《哥德巴赫猜想》（第二版），科学出版社（2011），第 10 章.
