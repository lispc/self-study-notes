# 大筛法、Vaughan 恒等式与 Bombieri–Vinogradov 定理

> 路线图位置：数论与自守形式 · 第五部分（筛法与加性数论）· 第 13 章
> 前置知识：[第 2s 章 经典素数定理](./02s-pnt-perron-zero-free-landau.md)、[第 3 章 Dirichlet 特征与 $L$-函数](./03-dirichlet-characters-and-l-functions.md)、[第 3s 章 高斯和与 Pólya–Vinogradov 界](./03s-mobius-reciprocity-zero-density.md)、[第 12 章 筛法入门](./12-sieve-theory-linear-sieve-parity.md)、[分析与偏微分方程第 2 章 Hilbert 空间与伴随算子](../../analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)。
> 学习目标：看清为什么固定模素数定理（Siegel–Walfisz）喂不饱线性筛；利用 Hilbert 空间对偶原则与 Gallagher 引理完整推导加法与乘法大筛法不等式；用 3 行代数推导出 Vaughan 恒等式并理解 Type I / Type II 拆解；梳理 Bombieri–Vinogradov 定理（“平均意义下的 GRH”，$\theta = 1/2$）的现代精简证明主线；理解潘承洞均值定理 / 双线性卷积版 BV 定理为何是陈氏转换落地的关键引擎。

---

## 1. 一句话总结

**线性筛在哥德巴赫问题里要求素数在模 $q$ 等差数列中的分布一直均匀到 $q \approx x^{1/2}$，单靠固定模素数定理（只能控到 $q \le (\ln x)^A$）远远不够；而 Bombieri–Vinogradov 定理把“所有模 $q \le x^{1/2}(\ln x)^{-B}$ 的误差取平均”，竟在完全不假设广义黎曼猜想（GRH）的前提下无条件达到了 $\theta = 1/2$！** 现代教材只用五页就能证完这一定理，靠的是两把极其锐利的刀：**大筛法不等式**（用 Hilbert 空间对偶把指数和与特征和的均方压到最优界 $N + Q^2$）与 **Vaughan 恒等式**（3 行 Möbius 拆解把 $\Lambda(n)$ 分解成 Type I 与 Type II 双线性型）；而把这套机器推广到卷积 $a_m * b_n$（**潘承洞均值定理**），就为下一章的陈氏转换备齐了全部解析燃料。

---

## 2. 为什么 Siegel–Walfisz 不够用：分布水平 $\theta$

在 [第 2s 章](./02s-pnt-perron-zero-free-landau.md) 中，我们见到固定模 $q$ 的等差数列素数定理：当 $(a, q) = 1$ 时，

$$\psi(x; q, a) := \sum_{\substack{n \le x \\ n \equiv a \pmod q}} \Lambda(n) \sim \frac{x}{\varphi(q)}.$$

如果允许 $q$ 随 $x$ 增长，经典无零点区域只能保证 **Siegel–Walfisz 定理**：对任意固定的 $A \gt 0$，存在（非有效）常数 $c(A) \gt 0$，使得对所有 $q \le (\ln x)^A$ 与 $(a, q) = 1$ 成立

$$\psi(x; q, a) = \frac{x}{\varphi(q)} + O_A\!\left(x \exp\!\bigl(-c\sqrt{\ln x}\bigr)\right).$$

**为什么 $q$ 不能更大？** 因为我们至今无法排除某些实特征 $\chi \bmod q$ 存在极其靠近 $1$ 的 **Siegel 例外实零点** $\beta = 1 - O(q^{-\varepsilon})$——只要存在一个这样的坏模 $q \approx x^{0.01}$，那一个模上的误差就会灾难性地破坏主项！

但在 [第 12 章](./12-sieve-theory-linear-sieve-parity.md) 的线性筛里，我们需要控制余项和 $\sum_{q \lt D} \lvert r_q\rvert$，其中 $D$ 必须是 $x$ 的**正幂次** $D = x^\theta$（如 $\theta = 1/2$）——$(\ln x)^A$ 对应 $\theta = 0$，连筛选比 $s = \ln D / \ln z$ 都撑不起来！

| 定理 / 猜想 | 适用方式 | 可达模数上界 $Q$ | 分布水平 $\theta$ | 状态 |
|---|---|---|---|---|
| Siegel–Walfisz 定理 | 逐模成立 | $(\ln x)^A$ | $0$ | 无条件已证 |
| 广义黎曼猜想（GRH） | 逐模成立 | $x^{1/2}(\ln x)^{-B}$ | $1/2$ | 开放（2026 形式化待评议） |
| **Bombieri–Vinogradov 定理** | **对 $q \le Q$ 求平均** | **$x^{1/2}(\ln x)^{-B}$** | **$1/2$** | **无条件已证（1965）** |
| Elliott–Halberstam 猜想 | 对 $q \le Q$ 求平均 | $x^{1-\varepsilon}$ | $1$ | 开放 |

筛法的绝妙之处在于：余项和 $R = \sum_{q \lt D}\lvert r_q\rvert$ 本身就是一个**对模数 $q$ 的平均**！哪怕个别坏模真的有例外零点（由 Page/Landau 定理，这种坏模极其稀少），只要它们在平均中被海量好模稀释掉，筛法就丝毫不受影响——这正是 Bombieri–Vinogradov 定理被称为“**平均意义下的 GRH**”的原因！

---

## 3. 大筛法不等式：Hilbert 空间对偶的威力

记 $e(t) := e^{2\pi i t}$。给定任意复系数序列 $\{a_n\}_{n=M+1}^{M+N}$，构造三角多项式

$$S(\alpha) := \sum_{n=M+1}^{M+N} a_n\, e(n\alpha).$$

由 Parseval 等式（[分析与偏微分方程第 2 章](../../analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)），它在整个周期 $[0, 1]$ 上的均方严格等于 $\int_0^1 \lvert S(\alpha)\rvert^2\,\mathrm{d}\alpha = \sum_{n=M+1}^{M+N} \lvert a_n\rvert^2$。现在问：**如果在 $[0, 1)$ 上取一组离散采样点 $\{\alpha_1, \dots, \alpha_R\}$，它们在模 $1$ 距离下两两间距至少为 $\delta \gt 0$（即 $\lVert \alpha_r - \alpha_s\rVert_{\mathbb{R}/\mathbb{Z}} \ge \delta$），那么离散平方和 $\sum_{r=1}^R \lvert S(\alpha_r)\rvert^2$ 至多有多大？**

### 3.1 Gallagher 局部 Sobolev 引理与加法大筛法

先证一个仅需大一微积分的小引理：

**引理（Gallagher 1967）**：设 $f \in C^1[\alpha - \delta/2, \alpha + \delta/2]$，则

$$\lvert f(\alpha) \rvert \le \frac{1}{\delta}\int_{\alpha-\delta/2}^{\alpha+\delta/2} \lvert f(t)\rvert\,\mathrm{d}t + \frac{1}{2}\int_{\alpha-\delta/2}^{\alpha+\delta/2} \lvert f'(t)\rvert\,\mathrm{d}t.$$

**证明**：对任意 $t \in [\alpha - \delta/2, \alpha + \delta/2]$，由微积分基本定理有 $f(\alpha) = f(t) + \int_t^\alpha f'(u)\,\mathrm{d}u$。将两边对 $t$ 在 $[\alpha - \delta/2, \alpha + \delta/2]$ 上求平均（即乘 $\frac{1}{\delta}$ 积分）：

$$f(\alpha) = \frac{1}{\delta}\int_{\alpha-\delta/2}^{\alpha+\delta/2} f(t)\,\mathrm{d}t + \frac{1}{\delta}\int_{\alpha-\delta/2}^{\alpha+\delta/2} \left(\int_t^\alpha f'(u)\,\mathrm{d}u\right)\mathrm{d}t.$$

对第二项交换积分次序（Fubini 定理）：点 $u \in [\alpha, \alpha+\delta/2]$ 被 $t \in [u, \alpha+\delta/2]$ 覆盖，长度 $\alpha + \delta/2 - u \le \delta/2$；点 $u \in [\alpha-\delta/2, \alpha]$ 对称地被长度 $\le \delta/2$ 的 $t$ 覆盖。取绝对值立得上式！$\square$

现在把 $f(t) = \lvert S(t)\rvert^2$ 代入 Gallagher 引理（先通过平移把求和中心移到 $[-N/2, N/2]$，此时 $\lvert S(t)\rvert$ 不变，但导数 $S'(t) = 2\pi i \sum_{\lvert k\rvert \le N/2} k a_k e(kt)$ 的频率缩到 $\lvert k\rvert \le N/2$！）。由于以 $\alpha_r$ 为中心、宽 $\delta$ 的区间两两互不相交，对所有 $r = 1, \dots, R$ 求和，并利用 $f'(t) = 2\operatorname{Re}\bigl(\overline{S(t)} S'(t)\bigr)$ 与 Cauchy–Schwarz 不等式：

$$\sum_{r=1}^R \lvert S(\alpha_r)\rvert^2 \le \frac{1}{\delta}\int_0^1 \lvert S(t)\rvert^2\,\mathrm{d}t + \left(\int_0^1 \lvert S(t)\rvert^2\,\mathrm{d}t\right)^{1/2} \left(\int_0^1 \lvert S'(t)\rvert^2\,\mathrm{d}t\right)^{1/2}.$$

由 Parseval 等式，$\int_0^1 \lvert S(t)\rvert^2\,\mathrm{d}t = \sum \lvert a_n\rvert^2$，而 $\int_0^1 \lvert S'(t)\rvert^2\,\mathrm{d}t = 4\pi^2 \sum_{\lvert k\rvert \le N/2} k^2 \lvert a_k\rvert^2 \le \pi^2 N^2 \sum \lvert a_n\rvert^2$，立即给出 $\left(\pi N + \delta^{-1}\right)\sum \lvert a_n\rvert^2$！

用更精细的 Selberg 优函数（带限函数 $\operatorname{sinc}^2$）可把系数 $\pi$ 压到严格的 $1$，这就是著名的 **Montgomery–Vaughan 加法大筛法不等式**：

$$\boxed{\;\sum_{r=1}^R \left\lvert \sum_{n=M+1}^{M+N} a_n\, e(n\alpha_r) \right\rvert^2 \le \left(N - 1 + \delta^{-1}\right) \sum_{n=M+1}^{M+N} \lvert a_n\rvert^2.\;}$$

**Hilbert 空间对偶视角**（衔接 [分析与偏微分方程第 2 章](../../analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)）：把映射 $T\colon \mathbb{C}^N \to \mathbb{C}^R$ 定义为 $(Ta)_r = \sum_n a_n e(n\alpha_r)$。大筛法不等式就是说算子范数满足 $\lVert T\rVert^2 \le N - 1 + \delta^{-1}$。由伴随算子等范性 $\lVert T^*\rVert = \lVert T\rVert$，它完全等价于对偶不等式：对任意复数 $b_1, \dots, b_R$，

$$\sum_{n=M+1}^{M+N} \left\lvert \sum_{r=1}^R b_r\, e(-n\alpha_r) \right\rvert^2 \le \left(N - 1 + \delta^{-1}\right)\sum_{r=1}^R \lvert b_r\rvert^2.$$

在许多筛法与双线性估计中，直接估计对偶算子 $T^*$ 比估计 $T$ 容易得多！

### 3.2 乘法特征大筛法不等式

把点集 $\{\alpha_r\}$ 选为所有分母不超过 $Q$ 的既约分数（**Farey 分数**）：

$$\left\{\frac{a}{q} \colon 1 \le q \le Q,\; 1 \le a \le q,\; \gcd(a, q) = 1\right\}.$$

它们两两间距至少是多少？对任意两个不同既约分数 $\frac{a}{q} \neq \frac{a'}{q'}$：

$$\left\lvert \frac{a}{q} - \frac{a'}{q'} \right\rvert = \frac{\lvert a q' - a' q\rvert}{q q'} \ge \frac{1}{q q'} \ge \frac{1}{Q^2}!$$

所以 $\delta = Q^{-2}$，直接代入加法大筛法立即得到：

$$\sum_{q \le Q} \sum_{\substack{a=1 \\ (a,q)=1}}^q \left\lvert S\!\left(\frac{a}{q}\right) \right\rvert^2 \le \left(N - 1 + Q^2\right) \sum_{n=M+1}^{M+N} \lvert a_n\rvert^2.$$

现在回忆 [第 3s 章](./03s-mobius-reciprocity-zero-density.md) 本原 Dirichlet 特征 $\chi \bmod q$ 的**高斯和分离公式**：

$$\tau(\bar\chi)\,\chi(n) = \sum_{a=1}^q \bar\chi(a)\, e\!\left(\frac{an}{q}\right), \qquad \lvert\tau(\bar\chi)\rvert^2 = q.$$

两边乘以 $a_n$ 对 $n$ 求和，得

$$\tau(\bar\chi) \sum_{n=M+1}^{M+N} a_n \chi(n) = \sum_{\substack{a=1 \\ (a,q)=1}}^q \bar\chi(a)\, S\!\left(\frac{a}{q}\right).$$

对所有模 $q$ 的本原特征 $\chi^*$ 取模方求和（扩充到全部 $\varphi(q)$ 个特征只增不减！），由特征正交性 $\sum_{\chi \bmod q} \bar\chi(a)\chi(b) = \varphi(q)\,\mathbf{1}_{a\equiv b\pmod q}$ 立得：

$$q \sum_{\chi \bmod q}^* \left\lvert \sum_{n=M+1}^{M+N} a_n \chi(n) \right\rvert^2 \le \varphi(q) \sum_{\substack{a=1 \\ (a,q)=1}}^q \left\lvert S\!\left(\frac{a}{q}\right) \right\rvert^2.$$

两边除以 $\varphi(q)$ 再对 $q \le Q$ 求和，即证得极其强大的**乘法大筛法不等式**：

$$\boxed{\;\sum_{q \le Q} \frac{q}{\varphi(q)} \sum_{\chi \bmod q}^* \left\lvert \sum_{n=M+1}^{M+N} a_n \chi(n) \right\rvert^2 \le \left(N - 1 + Q^2\right) \sum_{n=M+1}^{M+N} \lvert a_n\rvert^2.\;}$$

**直觉读法**：左端一共加了约 $\frac{3}{\pi^2} Q^2$ 个本原特征；如果 $a_n$ 像随机序列，单个特征和的平方约为 $\sum \lvert a_n\rvert^2$，乘以个数给出 $Q^2 \sum \lvert a_n\rvert^2$，再加上对角项 $N \sum \lvert a_n\rvert^2$——乘法大筛法断言**平方根相消在所有本原特征平均下无条件成立**！

---

## 4. Vaughan 恒等式：三行把素数拆成双线性型

大筛法只能吃**双线性卷积**（如 $\sum_{m, k} \alpha_m \beta_k \chi(mk)$，再用 Cauchy–Schwarz 拆成两个独立的特征和），却不能直接吃单个素数和 $\sum_n \Lambda(n)\chi(n)$！

1977 年，R. C. Vaughan 用短短 3 行恒等式彻底打通了这一瓶颈。任取两个截断参数 $U, V \ge 1$，定义两个有限长度的 Dirichlet 多项式：

$$F(s) := \sum_{n \le U} \Lambda(n)\, n^{-s}, \qquad G(s) := \sum_{n \le V} \mu(n)\, n^{-s}.$$

利用 $-\frac{\zeta'(s)}{\zeta(s)} = \sum_{n=1}^\infty \Lambda(n) n^{-s}$ 与 $\zeta(s)^{-1} = \sum_{n=1}^\infty \mu(n) n^{-s}$，写下这个一眼可验证的代数恒等式：

$$\boxed{\;-\frac{\zeta'}{\zeta} = F - \zeta' G - \zeta F G + \left(-\frac{\zeta'}{\zeta} - F\right)(1 - \zeta G).\;}$$

（展开右端验证：$F - \zeta' G - \zeta F G - \frac{\zeta'}{\zeta} + \zeta' G - F + \zeta F G = -\frac{\zeta'}{\zeta}$，分毫不差！）

比较两边 $n^{-s}$ 的系数（注意 $1 - \zeta G$ 的系数是 $-\sum_{d\mid n, d\le V}\mu(d)$ 对 $n \gt 1$，对 $n \le V$ 时因 $\sum_{d\mid n}\mu(d) = \mathbf{1}_{n=1}$ 恰为 $0$！），对任意 $n \gt U$ 立即得到 **Vaughan 恒等式**：

$$\boxed{\;\Lambda(n) = a_2(n) + a_3(n) + a_4(n) \qquad (n \gt U),\;}$$

其中三项分别是：

**1. Type I-a（光滑对数一维和）**：来自 $-\zeta' G$，

$$a_2(n) = \sum_{\substack{d \ell = n \\ d \le V}} \mu(d) \ln \ell.$$

**2. Type I-b（短卷积一维和）**：来自 $-\zeta F G$，记 $c(m) = \sum_{d\le V, r\le U, dr=m}\mu(d)\Lambda(r)$（支撑在 $m \le UV$），

$$a_3(n) = -\sum_{\substack{m \ell = n \\ m \le UV}} c(m).$$

**3. Type II（真正双线性卷积！）**：来自 $\left(-\frac{\zeta'}{\zeta} - F\right)(1 - \zeta G)$，

$$a_4(n) = \sum_{\substack{r k = n \\ r \gt U,\; k \gt V}} \Lambda(r)\left(-\sum_{\substack{d \mid k \\ d \le V}} \mu(d)\right).$$

**这三行为什么是奇迹？**
- 在 $a_2, a_3$（**Type I 和**）里，变量 $\ell$ 可以自由跑满整个长区间 $[1, x/m]$ 且带光滑权重 $1$ 或 $\ln \ell$，遇到特征 $\chi(m\ell) = \chi(m)\chi(\ell)$ 时，$\sum_{\ell \le x/m}\chi(\ell)$ 直接被 Pólya–Vinogradov 界 $O(\sqrt{q}\ln q)$ 秒杀！
- 在 $a_4$（**Type II 双线性型**）里，两个变量 $r \gt U$ 和 $k \gt V$ **同时被推离边界**，谁都不能太小也不能太大！把它喂进 Cauchy–Schwarz + 乘法大筛法不等式，两端都能享受到大筛法的强力相消！

---

## 5. Bombieri–Vinogradov 定理：现代精简证明主线

**定理（Bombieri 1965；A. I. Vinogradov 1965）**：对任意固定的 $A \gt 0$，存在 $B = B(A) \gt 0$，使得对 $Q := x^{1/2}(\ln x)^{-B}$ 成立

$$\boxed{\;\sum_{q \le Q} \max_{(a, q) = 1} \max_{y \le x} \left\lvert \psi(y; q, a) - \frac{y}{\varphi(q)} \right\rvert \ll_A \frac{x}{(\ln x)^A}.\;}$$

下面走一遍现代 5 步精简证明（Vaughan 1980 路线），看清楚 **$\theta = 1/2$ 这个指数到底从哪来**：

### 第 1 步：正交展开并归约到本原特征

利用特征正交性，将 $\psi(y; q, a) - \frac{y}{\varphi(q)}$ 写成非主特征之和（主特征 $\chi_0$ 贡献 $\psi(y) + O(\ln q\ln x)$，由经典 PNT 与 $\frac{y}{\varphi(q)}$ 匹配）：

$$\psi(y; q, a) - \frac{y}{\varphi(q)} = \frac{1}{\varphi(q)} \sum_{\substack{\chi \bmod q \\ \chi \neq \chi_0}} \bar\chi(a)\,\psi(y, \chi) + O\!\left(\frac{\ln q \ln x}{\varphi(q)}\right).$$

每个非主特征 $\chi \bmod q$ 皆由唯一的本原特征 $\chi^* \bmod q_1$（$q_1 \mid q, q_1 \gt 1$）诱导而来，且 $\lvert\psi(y, \chi) - \psi(y, \chi^*)\rvert \le \ln q \ln y$。把所有共享同一个本原导子 $q_1$ 的模 $q = q_1 k$ 合并起来（注意到 $\sum_{k \le Q/q_1} \frac{1}{\varphi(q_1 k)} \ll \frac{\ln Q}{\varphi(q_1)}$），整个左端被归约成估计**本原特征总和**：

$$\mathcal{E}(x, Q) := \sum_{1 \lt q \le Q} \frac{1}{\varphi(q)} \sum_{\chi \bmod q}^* \max_{y \le x} \lvert \psi(y, \chi) \rvert.$$

只需证明 $\mathcal{E}(x, Q) \ll_A x (\ln x)^{-A-1}$ 即可！

### 第 2 步：小模交给 Siegel–Walfisz

取门槛 $Q_0 := (\ln x)^C$（$C$ 充分大）。对所有 $1 \lt q \le Q_0$，逐个直接套用 Siegel–Walfisz 定理：每个特征给出 $O(x \exp(-c\sqrt{\ln x}))$，哪怕乘上 $Q_0^2$ 也仍远小于 $x (\ln x)^{-A-1}$！

于是只需处理**大模区间 $Q_0 \lt q \le Q$**！

### 第 3 步：在大模区间使用 Vaughan 恒等式

取截断参数 $U = V$（后面选 $U = V = (\ln x)^{C_2}$ 或按二进块优化），把 $\psi(y, \chi)$ 拆成 Type I（$a_2, a_3$）和 Type II（$a_4$）。

### 第 4 步：Type I 与 Type II 的尺度对决（$x^{1/2}$ 的诞生！）

为了处理 $\max_{y \le x}$，标准技巧是把 $n \le y$ 的示性函数用 Perron 积分或截断傅里叶核改写为带轻微频率偏移的 $\sum_{n\le x} \cdots n^{it}$ 积分，仅多付一个 $O(\ln x)$ 因子。固定一个模数的二进块 $R \lt q \le 2R$（$Q_0 \lt R \le Q$），考察两类和的贡献：

**1. Type I 和**：以 $a_3$ 为例，变量 $m \le UV$，内层 $\sum_{\ell \le y/m} \chi(\ell)$ 由 Pólya–Vinogradov 界（[第 3s 章](./03s-mobius-reciprocity-zero-density.md)）知不超过 $O(R^{1/2}\ln R)$。乘以 $\frac{1}{\varphi(q)} \approx \frac{1}{R}$ 再对约 $R^2$ 个本原特征与 $m \le UV$ 求和，总贡献约为：

$$\frac{1}{R} \cdot R^2 \cdot (UV) \cdot R^{1/2}\ln R = R^{3/2}\, U V \ln R.$$

**2. Type II 双线性型**：把 $r \gt U, k \gt V$ 且 $rk \le x$ 划为 $O((\ln x)^2)$ 个二进矩形 $M \lt r \le 2M$、$K \lt k \le 2K$（其中 $MK \asymp x$，且 $M \gt U, K \gt V$）。对每一块，先用 Cauchy–Schwarz 把两个乘积拆开，再两端各套一次**乘法大筛法不等式**：

$$\sum_{R \lt q \le 2R} \frac{1}{\varphi(q)} \sum_{\chi \bmod q}^* \left\lvert \sum_{r \sim M} \alpha_r \chi(r) \right\rvert \left\lvert \sum_{k \sim K} \beta_k \chi(k) \right\rvert$$

$$\ll \frac{1}{R} \left[\sum_{q \le 2R} \frac{q}{\varphi(q)}\sum_{\chi}^* \left\lvert \sum_{r \sim M}\alpha_r\chi(r)\right\rvert^2\right]^{1/2} \left[\sum_{q \le 2R} \frac{q}{\varphi(q)}\sum_{\chi}^* \left\lvert \sum_{k \sim K}\beta_k\chi(k)\right\rvert^2\right]^{1/2}$$

$$\ll \frac{1}{R} \sqrt{(M + R^2) M}\, \sqrt{(K + R^2) K}\, (\ln x)^C = x\,(\ln x)^C \left(\frac{1}{R} + \frac{1}{\sqrt{M}} + \frac{1}{\sqrt{K}} + \frac{R}{\sqrt{x}}\right)!$$

**停下来欣赏最后括号里这四项！**

$$\boxed{\;\frac{1}{R} \;+\; \frac{1}{\sqrt{M}} \;+\; \frac{1}{\sqrt{K}} \;+\; \frac{R}{\sqrt{x}}\;}$$

它们每一项都必须 $\ll (\ln x)^{-A'}$ 才能压过前面多出的 $(\ln x)^C$：
- $\frac{1}{R}$ 足够小 $\iff R \gt Q_0 = (\ln x)^{C_1}$（正好被第 2 步的 Siegel–Walfisz 兜住！）；
- $\frac{1}{\sqrt{M}}$ 与 $\frac{1}{\sqrt{K}}$ 足够小 $\iff M, K \gt (\ln x)^{C_2}$，即只需取 $U = V = (\ln x)^{C_2}$！（此时回看 Type I：$R^{3/2} U V \ll Q^{3/2} (\ln x)^{2C_2} \ll x^{3/4} (\ln x)^{2C_2} \ll x (\ln x)^{-A}$，轻轻松松碾压！）；
- **最后一项 $\frac{R}{\sqrt{x}}$ 足够小 $\iff R \le x^{1/2} (\ln x)^{-B}$！**

这就是 Bombieri–Vinogradov 定理为何无条件精确止步于 **$Q = x^{1/2}(\ln x)^{-B}$**（分布水平 $\theta = 1/2$）的终极透明原因——它完全是由乘法大筛法里的 $Q^2$ 与双线性和长度 $MK = x$ 的几何平均 $\sqrt{Q^2 \cdot Q^2 / (MK)} = Q^2 / \sqrt{x}$ 除以 $Q$ 得出的！

### 第 5 步：从 $\psi(y; q, a)$ 翻译到 $\pi(y; q, a)$

通过一次标准 Abel 分部求和（把 $\Lambda(n)$ 换成素数示性函数 $\mathbf{1}_p$，并扣去素数幂 $p^k, k\ge 2$ 的微不足道贡献 $O(x^{1/2})$），立得筛法直接调用的等价版本：

$$\sum_{q \le x^{1/2}(\ln x)^{-B}} \max_{(a,q)=1} \max_{y \le x} \left\lvert \pi(y; q, a) - \frac{\mathrm{li}(y)}{\varphi(q)} \right\rvert \ll_A \frac{x}{(\ln x)^A}.$$

---

## 6. 潘承洞均值定理与双线性 Bombieri–Vinogradov

在下一章的陈氏定理（1+2）证明中，我们不仅要筛单素数集合 $\mathcal{A} = \{N - p\}$，还要做两件更精细的事：

**1.** 对 Richert 加权筛里的第二项 $\sum_{z \le q \lt y} S(\mathcal{A}_q, \mathcal{P}, z)$，每个子集 $\mathcal{A}_q$ 对应的余项模数是 $dq$（总模数仍不超过 $D = N^{1/2}(\ln N)^{-B}$），此时只需把经典 BV 里的误差按 $m = dq$ 合并（每个 $m$ 至多有 $7$ 个大于 $N^{1/8}$ 的素因子 $q$）即可直接控制。

**2.** 但做完**陈氏转换**之后，待筛集合变成了

$$\mathcal{B} = \bigl\{N - p_1 p_2 p_3 \colon z \le p_1 \lt y \le p_2 \le p_3,\; p_1 p_2 p_3 \lt N\bigr\}.$$

这里 $n = p_1 p_2 p_3$ **不再是单个素数**，而是三个素数的乘积！如果我们直接对 $n = p_1 p_2 p_3$ 套用经典 BV 定理，行不通——因为经典 BV 只证明了 $\Lambda(n)$ 的等差数列平均分布。

**陈景润（1973）原论文长达数十页的一大原因**，就是不得不从零开始用零密度和大筛法专门去硬推针对 $p_1 p_2 p_3$ 的均值定理。1975 年，中国数学家**潘承洞**（与丁夏畦、王元，以及国际上的 Bombieri–Friedlander–Iwaniec、Ross）发现了关键的统一结构：**我们压根不需要每次换一个序列就重证一次 BV！只要序列本身已经是双线性卷积 $f = \alpha * \beta$（且两个因子长度在适当区间内），就可以直接跳过 Vaughan 恒等式，一步送进大筛法！**

**定理（潘承洞均值定理 / 双线性卷积版 BV）**：设 $f(n) = (\alpha * \beta)(n) = \sum_{mk=n} \alpha(m)\beta(k)$，其中 $\alpha$ 支撑在 $M \lt m \le 2M$、$\beta$ 支撑在 $K \lt k \le 2K$（$MK \asymp x$），且满足：
- 两个因子都有合理大小界（如 $\lvert\alpha(m)\rvert \le \tau(m)^c$，$\lvert\beta(k)\rvert \le \tau(k)^c$）；
- 至少其中一个因子（例如 $\beta$，在陈氏转换中它就是素数 $p_3$ 的特征函数，或者 $p_2 p_3$！）满足小模上的 **Siegel–Walfisz 条件**（即对 $q \le (\ln x)^C$ 在互素剩余类上均匀分布）。

则对任意 $A \gt 0$，存在 $B = B(A) \gt 0$ 使 $Q = x^{1/2}(\ln x)^{-B}$ 满足：

$$\boxed{\;\sum_{q \le Q} \max_{(a, q)=1} \left\lvert \sum_{\substack{n \le x \\ n \equiv a \pmod q}} (\alpha * \beta)(n) - \frac{1}{\varphi(q)} \sum_{\substack{n \le x \\ (n, q)=1}} (\alpha * \beta)(n) \right\rvert \ll_A \frac{x}{(\ln x)^A}.\;}$$

**为什么证明甚至比经典 BV 更短？** 因为 $f = \alpha * \beta$ **天生就是 Type II 双线性型**！
- 对大模 $Q_0 \lt q \le Q$：直接套用第 5 节第 4 步的大筛法估计，立刻给出 $x (\ln x)^C \left(\frac{1}{Q_0} + \frac{1}{\sqrt{M}} + \frac{1}{\sqrt{K}} + \frac{Q}{\sqrt{x}}\right)$——只要 $M, K \ge (\ln x)^{C'}$（在陈氏转换里 $p_1 \ge N^{1/8}$、$p_2 p_3 \ge N^{2/3}$，两者都是 $N$ 的正幂次，比对数大得多！），所有项瞬间过关！
- 对小模 $1 \lt q \le Q_0$：固定 $m$ 后对内层 $\beta(k)$ 直接用它的 Siegel–Walfisz 条件即可！

**一举瘦身几十页！** 这就是为什么现代教材（Nathanson 第 10 章、Halberstam–Richert 改进版、潘承洞–潘承彪《哥德巴赫猜想》）能在大约 20 页内把“1+2”讲得行云流水。

---

## 7. 小结

- **为什么需要平均分布**：Siegel–Walfisz 只管到 $q \le (\ln x)^A$（$\theta = 0$），喂不饱线性筛；而筛法余项本来就是对模数求和，只需**平均意义**下的 $\theta = 1/2$。
- **大筛法不等式**：由 Gallagher 局部引理 + Parseval（与 Hilbert 空间伴随对偶）推出加法大筛法（系数 $N - 1 + \delta^{-1}$），再经 Farey 分数间距 $\delta = Q^{-2}$ 与本原高斯和推出乘法特征大筛法（系数 $N - 1 + Q^2$）。
- **Vaughan 恒等式**：3 行代数把 $\Lambda(n)$ 拆成 Type I（长一维和，交给 Pólya–Vinogradov）与 Type II（两中等变量卷积，交给大筛法）。
- **Bombieri–Vinogradov 定理**：把小模交给 Siegel–Walfisz、大模交给 Vaughan + 大筛法，括号里的核心项 $\frac{R}{\sqrt{x}}$ 自然定格出分布水平 $\theta = 1/2$。
- **潘承洞均值定理**：对天然已是双线性卷积的 $p_1 \cdot (p_2 p_3)$ 直接套用大筛法 + 小模 SW 条件，省去繁琐数值估计，直接支撑第 14 章的陈氏转换。

---

## 自检问题

**1.** 证明当 $\alpha_r$ 跑遍所有分母 $q \le Q$ 的 Farey 分数 $a/q$（$1 \le a \le q, (a,q)=1$）时，点集总数 $R = \sum_{q\le Q}\varphi(q)$ 的渐近量级为 $\frac{3}{\pi^2}Q^2$，并核对它们在模 $1$ 意义下的最小间距确实为 $\delta = \frac{1}{Q(Q-1)} \gt Q^{-2}$（$Q \ge 2$）。

<details markdown="1"><summary>点击显示答案</summary>

**间距下界**：任取两个不同的既约分数 $\frac{a}{q}$ 与 $\frac{a'}{q'}$（$1 \le q, q' \le Q$）。因为 $\frac{a}{q} \not\equiv \frac{a'}{q'} \pmod 1$，对任意整数 $m$ 都有 $a q' - a' q - m q q' \neq 0$，它是一个非零整数，绝对值至少为 $1$。因此

$$\left\lVert \frac{a}{q} - \frac{a'}{q'} \right\rVert_{\mathbb{R}/\mathbb{Z}} = \min_{m \in \mathbb{Z}} \frac{\lvert a q' - a' q - m q q'\rvert}{q q'} \ge \frac{1}{q q'}.$$

若 $q = q' = Q$，则因 $a \not\equiv a'\pmod Q$，上式分子至少为 $Q$，间距至少为 $\frac{1}{Q}$；若 $q, q'$ 不全等于 $Q$，则 $q q' \le Q(Q-1)$，间距至少为 $\frac{1}{Q(Q-1)} \gt \frac{1}{Q^2}$。故 $\delta \ge Q^{-2}$ 对所有 $Q \ge 1$ 严格成立。

**总数渐近**：由 Möbius 反演 $\varphi(q) = \sum_{d \mid q} \mu(d)\frac{q}{d}$：

$$\sum_{q \le Q} \varphi(q) = \sum_{d \le Q} \mu(d) \sum_{k \le Q/d} k = \sum_{d \le Q} \mu(d)\left(\frac{Q^2}{2d^2} + O\!\left(\frac{Q}{d}\right)\right) = \frac{Q^2}{2}\sum_{d=1}^\infty \frac{\mu(d)}{d^2} + O(Q\ln Q).$$

因 $\sum_{d=1}^\infty \frac{\mu(d)}{d^2} = \frac{1}{\zeta(2)} = \frac{6}{\pi^2}$，得 $R = \frac{3}{\pi^2}Q^2 + O(Q\ln Q)$。$\square$

</details>

**2.** 利用乘法大筛法不等式，固定长度 $N$ 和 $Q = \sqrt{N}$，验证若取 $a_n = 1$（$1 \le n \le N$），不等式左右两端的量级分别是多少？（提示：别忘了 $q = 1$ 的平凡本原特征 $\chi_0$！）

<details markdown="1"><summary>点击显示答案</summary>

当 $a_n = 1$（$1 \le n \le N$）时，右端为

$$\left(N - 1 + Q^2\right) \sum_{n=1}^N \lvert 1\rvert^2 = (2N - 1) N \sim 2N^2.$$

看左端：当 $q = 1$ 时，唯一的本原特征是平凡特征 $\chi_1 \equiv 1$，它单独一项的贡献就已经是

$$\frac{1}{\varphi(1)} \left\lvert \sum_{n=1}^N 1 \right\rvert^2 = N^2!$$

而对 $q \gt 1$ 的非平凡本原特征，$\lvert\sum_{n\le N}\chi(n)\rvert \le \sqrt{q}\ln q$，所有 $q \le \sqrt{N}$ 的总贡献仅约 $\sum_{q\le\sqrt{N}} q^2 (\ln q)^2 \ll N^{3/2}(\ln N)^2 = o(N^2)$。

因此左端 $\sim N^2$，右端 $\sim 2N^2$，相差仅一个常数因子 $2$——这说明乘法大筛法不等式的常数阶 $(N - 1 + Q^2)$ 是**彻底紧致、不可在阶数上继续压低的**！$\square$

</details>

**3.** 对 Vaughan 恒等式取 $U = V = 2$，显式计算 $n = 6$ 和 $n = 7$ 处的 $a_2(n), a_3(n), a_4(n)$，直接验证 $a_2(n) + a_3(n) + a_4(n) = \Lambda(n)$。

<details markdown="1"><summary>点击显示答案</summary>

当 $U = V = 2$ 时，$F(s) = \ln 2 \cdot 2^{-s}$，而 $G(s) = 1 - 2^{-s}$。从而 $c(m) = \sum_{dr=m, d\le 2, r\le 2} \mu(d)\Lambda(r)$ 仅在 $m = 2$ 取 $\ln 2$、在 $m = 4$ 取 $-\ln 2$，其余为 $0$。

**情形 $n = 6$**（目标 $\Lambda(6) = 0$）：
- $a_2(6) = \sum_{d \mid 6, d\le 2} \mu(d)\ln(6/d) = \ln 6 - \ln 3 = \ln 2$；
- $a_3(6) = -\sum_{m \mid 6, m\le 4} c(m) = -c(2) = -\ln 2$；
- $a_4(6) = \sum_{rk=6, r\gt 2, k\gt 2}$：不存在满足 $r \ge 3, k \ge 3$ 且 $rk = 6$ 的正整数对，故 $a_4(6) = 0$。
相加：$a_2(6) + a_3(6) + a_4(6) = \ln 2 - \ln 2 + 0 = 0 = \Lambda(6)$！

**情形 $n = 7$**（目标 $\Lambda(7) = \ln 7$）：
- $a_2(7) = \mu(1)\ln 7 = \ln 7$；
- $a_3(7) = 0$（$2, 4$ 均不整除 $7$）；
- $a_4(7) = 0$（$7$ 无 $\ge 3$ 的非平凡因子分解）。
相加：$a_2(7) + a_3(7) + a_4(7) = \ln 7 = \Lambda(7)$！

（若再验一个 $n = 9$：$a_2(9)=\ln 9$，$a_3(9)=0$，$a_4(9)$ 有唯一对 $(r,k)=(3,3)$，贡献 $\Lambda(3)\cdot(-\mu(1)) = -\ln 3$，总和 $\ln 9 - \ln 3 = \ln 3 = \Lambda(9)$！完全精准。）$\square$

</details>

**4.** 在第 5 节第 4 步的 Type II 估计中，如果大筛法不等式的右端不是 $N + Q^2$ 而是更弱的 $N + Q^3$，推导此时 Bombieri–Vinogradov 定理能达到的分布水平 $\theta$ 会退化到多少？这是否还够证明陈氏定理的 $z = N^{1/8}$ 方案？

<details markdown="1"><summary>点击显示答案</summary>

把第 5 节第 4 步中的 $R^2$ 替换为 $R^3$，Type II 的括号估计变为

$$\frac{1}{R}\sqrt{(M + R^3) M}\,\sqrt{(K + R^3) K} = MK \left(\frac{1}{R} + \frac{R^{1/2}}{\sqrt{M}} + \frac{R^{1/2}}{\sqrt{K}} + \frac{R^2}{\sqrt{x}}\right).$$

最后一项要求 $\frac{R^2}{\sqrt{x}} \ll (\ln x)^{-A'}$，即 $R \le x^{1/4}(\ln x)^{-B}$！因此分布水平会从 $\theta = 1/2$ 严重退化到 **$\theta = 1/4$**！

这还够做 $z = N^{1/8}$ 的陈氏定理吗？**完全不够！** 当 $\theta = 1/4$、$z = N^{1/8}$ 时，筛选参数骤降为

$$s = \frac{\ln(N^{1/4})}{\ln(N^{1/8})} = 2,$$

而 $f(2) = 0$——第 1 项主下界直接归零，整篇证明彻底崩塌！这说明大筛法的精确指数 $Q^2$（从而 BV 的 $\theta = 1/2$）对“1+2”而言不是锦上添花，而是生死攸关的底线。$\square$

</details>

**5.** 在陈氏转换的集合 $\mathcal{B} = \{N - p_1 p_2 p_3 \colon N^{1/8} \le p_1 \lt N^{1/3} \le p_2 \le p_3,\; p_1 p_2 p_3 \lt N\}$ 中，如何把 $n = p_1 p_2 p_3$ 写成满足潘承洞均值定理条件的双线性卷积 $\alpha * \beta$？其中哪一个因子负责提供小模 Siegel–Walfisz 均匀分布？

<details markdown="1"><summary>点击显示答案</summary>

把三素数乘积按第一素因子与后两素因子拆成 $n = m k$，其中：
- $m = p_1$，支撑在 $[N^{1/8}, N^{1/3})$ 上，定义 $\alpha(m) = \mathbf{1}_{m\text{ 为素数且 } N^{1/8} \le m \lt N^{1/3}}$；
- $k = p_2 p_3$，支撑在 $[N^{2/3}, N^{7/8}]$ 上（受条件 $p_1 p_2 p_3 \lt N$ 与 $p_2 \ge N^{1/3}$ 制约，先通过标准二进划分把乘法耦合 $mk \lt N$ 解除为矩形 $m \sim M, k \sim K$！），定义 $\beta(k) = \mathbf{1}_{k = p_2 p_3,\; N^{1/3}\le p_2 \le p_3}$。

核验两个条件：
1. **双变量长度**：$M \ge N^{1/8}$ 且 $K \ge N^{2/3}$，两者都是 $N$ 的正幂次，远大于 $(\ln N)^{C'}$，大筛法给出的 $\frac{1}{\sqrt{M}} + \frac{1}{\sqrt{K}} \ll N^{-1/16}$ 瞬间被压死！
2. **小模 Siegel–Walfisz 条件**：两个因子其实**各自都满足**小模 Siegel–Walfisz 均匀分布！最简单的是用 $\alpha(m) = \mathbf{1}_{m\text{ 为素数}}$——对任意 $q \le (\ln N)^C$ 和 $(a, q) = 1$，直接由经典 Siegel–Walfisz 定理即知素数 $p_1 \in [M, 2M]$ 在模 $q$ 互素剩余类中均匀分布（同样，固定 $p_2$ 后 $p_3$ 也满足 Siegel–Walfisz，所以 $\beta$ 同样满足！）。

因此潘承洞均值定理直接生效，赋予 $\mathcal{B}$ 完整的分布水平 $\theta = 1/2$！$\square$

</details>

---

## 参考

- H. Davenport, *Multiplicative Number Theory* (3rd ed., revised by H. L. Montgomery), Springer GTM 74 (2000), Ch. 24, 27, 28（Vaughan 路线证 Bombieri–Vinogradov 的最经典教科书）.
- H. Iwaniec & E. Kowalski, *Analytic Number Theory*, AMS Colloquium Publications 53 (2004), Ch. 7（大筛法）, Ch. 13（Vaughan 恒等式）, Ch. 17（Bombieri–Vinogradov 与双线性均值定理）.
- Melvyn B. Nathanson, *Additive Number Theory: The Classical Bases*, Springer GTM 164 (1996), Ch. 10（直接对接陈氏定理的精简均值定理）.
- 潘承洞、潘承彪：《哥德巴赫猜想》（第二版），科学出版社（2011），第 7–10 章（潘氏均值定理与陈氏定理简化史的权威中文专著）.
