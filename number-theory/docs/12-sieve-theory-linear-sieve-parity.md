# 筛法入门：Mertens 定理、线性筛与奇偶障碍

> 路线图位置：数论与自守形式 · 第五部分（筛法与加性数论）· 第 12 章
> 前置知识：[第 1 章 黎曼 $\zeta$ 函数与欧拉乘积](./01-riemann-zeta-euler-product.md)、[第 2s 章 经典素数定理](./02s-pnt-perron-zero-free-landau.md)、[第 3s 章 Möbius 反演](./03s-mobius-reciprocity-zero-density.md)；本科微积分（分部求和、微分方程）。
> 学习目标：完整推导 Mertens 三定理并算出筛法主项乘积 $V(z)$；看清 Eratosthenes–Legendre 筛为何因 $2^{\pi(z)}$ 误差项而崩溃；理解截断上下界权 $\lambda_d^\pm$、分布水平 $D$ 与筛选比 $s = \ln D / \ln z$；证明 Buchstab 恒等式并从微分-延迟方程亲手解出线性筛闭式函数 $F(s)$ 与 $f(s)$；通过 Selberg 反例透彻理解奇偶障碍为何拦住“1+1”却给“1+2”留出一条窄缝。

---

## 1. 一句话总结

**筛法的核心，是用待筛集合 $\mathcal{A}$ 在模 $d$ 剩余类中的平均分布信息 $\lvert\mathcal{A}_d\rvert \approx \frac{\omega(d)}{d}X$，反向估计“剔除所有小于 $z$ 的素因子后还剩多少元素”$S(\mathcal{A},\mathcal{P},z)$。** 朴素容斥（Möbius 函数）会产生 $2^{\pi(z)}$ 项误差而彻底失控；现代线性筛（Jurkat–Richert 定理）将筛权截断在分布水平 $d \lt D$ 上，给出由筛选比 $s = \frac{\ln D}{\ln z}$ 控制的上下界函数 $F(s)$ 与 $f(s)$——然而 **Selberg 奇偶障碍** 迫使 $f(s) = 0$ 于 $s \le 2$，使得仅靠纯筛法永远无法区分“1 个素因子（哥德巴赫 1+1）”与“2 个素因子（陈氏定理 1+2）”，这也正是后续第 14 章引入 Richert 加权筛与陈氏转换的根本动因。

---

## 2. Mertens 三定理：筛法主项的渐近尺子

筛法里反复出现一类乘积：

$$V(z) = \prod_{p \lt z} \left(1 - \frac{1}{p}\right).$$

它直观上衡量“随机整数不被任何小于 $z$ 的素数整除的概率”。为了算出它的精确渐近，我们不需要素数定理（PNT），只需比 PNT 浅得多的初等工具——**Mertens 三定理（1874）**。

### 2.1 Mertens 第一定理

$$\boxed{\;\sum_{p \le z} \frac{\ln p}{p} = \ln z + O(1).\;}$$

**证明**：回忆阶乘的素因子分解（Legendre 公式）：

$$\ln \lfloor z\rfloor! = \sum_{n \le z} \ln n = \sum_{p^k \le z} \left\lfloor \frac{z}{p^k} \right\rfloor \ln p.$$

由 Stirling 近似（或初等积分夹逼），左端满足 $\sum_{n\le z}\ln n = z\ln z - z + O(\ln z)$。右端拆成 $k = 1$ 与 $k \ge 2$ 两部分：

**1.** 对 $k \ge 2$，注意到 $\sum_{p}\sum_{k\ge 2}\frac{\ln p}{p^k} = \sum_p \frac{\ln p}{p(p-1)} = O(1)$，因此高次素数幂总贡献仅为 $O(z)$：

$$\sum_{\substack{p^k \le z \\ k \ge 2}} \left\lfloor \frac{z}{p^k} \right\rfloor \ln p \le z \sum_p \frac{\ln p}{p(p-1)} = O(z).$$

**2.** 对 $k = 1$，把 $\lfloor z/p\rfloor$ 写成 $z/p - \{z/p\}$，小数部分误差满足

$$0 \le \sum_{p \le z} \left\{\frac{z}{p}\right\} \ln p \le \sum_{p \le z} \ln p = \vartheta(z) = O(z)$$

（其中 $\vartheta(z) = O(z)$ 是 Chebyshev 初等上界，见[第 4s 章](./04s-minkowski-hermitian-lattices-determinant-ledger.md)的 $\binom{2n}{n}$ 账本）。

合并两式得 $z\sum_{p\le z}\frac{\ln p}{p} = z\ln z + O(z)$，两边除以 $z$ 即得 Mertens 第一定理。$\square$

### 2.2 Mertens 第二定理

$$\boxed{\;\sum_{p \le z} \frac{1}{p} = \ln\ln z + M + O\!\left(\frac{1}{\ln z}\right),\;}$$

其中 $M \approx 0.2614972$ 称为 **Meissel–Mertens 常数**。

**证明**：记 $S(t) = \sum_{p \le t}\frac{\ln p}{p} = \ln t + r(t)$，由第一定理有 $\lvert r(t)\rvert \le C$。对 $\sum_{p\le z}\frac{1}{p} = \sum_{p\le z}\frac{\ln p}{p}\cdot \frac{1}{\ln p}$ 做 Abel 分部求和：

$$\sum_{p \le z} \frac{1}{p} = \frac{S(z)}{\ln z} + \int_2^z \frac{S(t)}{t(\ln t)^2}\,\mathrm{d}t = 1 + \frac{r(z)}{\ln z} + \int_2^z \frac{\mathrm{d}t}{t\ln t} + \int_2^z \frac{r(t)}{t(\ln t)^2}\,\mathrm{d}t.$$

其中第一积分恰好等于 $\ln\ln z - \ln\ln 2$；第二积分因 $\lvert r(t)\rvert \le C$ 在 $[2,\infty)$ 上绝对收敛，写成 $\int_2^\infty - \int_z^\infty$，尾项满足

$$\left\lvert \int_z^\infty \frac{r(t)}{t(\ln t)^2}\,\mathrm{d}t \right\rvert \le C \int_z^\infty \frac{\mathrm{d}t}{t(\ln t)^2} = \frac{C}{\ln z}.$$

把常数项 $1 - \ln\ln 2 + \int_2^\infty \frac{r(t)}{t(\ln t)^2}\,\mathrm{d}t$ 合并记作 $M$，即证。$\square$

### 2.3 Mertens 第三定理

$$\boxed{\;\prod_{p \le z} \left(1 - \frac{1}{p}\right) = \frac{e^{-\gamma}}{\ln z}\left(1 + O\!\left(\frac{1}{\ln z}\right)\right),\;}$$

其中 $\gamma = \lim_{N\to\infty}\left(\sum_{n=1}^N \frac{1}{n} - \ln N\right) \approx 0.577216$ 为 Euler–Mascheroni 常数，于是

$$e^{-\gamma} \approx 0.561459, \qquad 2e^\gamma \approx 3.562145.$$

**证明思路**：取对数并展开 $-\ln(1 - 1/p) = \frac{1}{p} + \sum_{k=2}^\infty \frac{1}{k p^k}$：

$$-\ln \prod_{p\le z}\left(1 - \frac{1}{p}\right) = \sum_{p\le z}\frac{1}{p} + \sum_{p\le z}\sum_{k=2}^\infty \frac{1}{k p^k}.$$

后项是绝对收敛级数，故等于常数 $C_0 + O(1/z)$；结合第二定理立得 $\prod_{p\le z}(1 - 1/p) = \frac{c}{\ln z}\left(1 + O(1/\ln z)\right)$，其中常数 $c = e^{-M-C_0}$。

**为何 $c$ 恰好等于 $e^{-\gamma}$？** 考察 $\sigma \to 1^+$ 时的黎曼 $\zeta(\sigma)$：一方面 $\zeta(\sigma) \sim \frac{1}{\sigma - 1}$，另一方面由欧拉乘积：

$$\ln\zeta(\sigma) = \sum_p \frac{1}{p^\sigma} + \sum_p \sum_{k=2}^\infty \frac{1}{k p^{k\sigma}} = \sum_p \frac{1}{p^\sigma} + C_0 + o(1).$$

对 $\sum_p p^{-\sigma}$ 用第二定理做分部积分，记 $A(t) = \sum_{p\le t}\frac{1}{p} = \ln\ln t + M + O(1/\ln t)$，令 $u = (\sigma - 1)\ln t$：

$$\sum_p \frac{1}{p^\sigma} = (\sigma - 1)\int_2^\infty A(t) t^{-\sigma}\,\mathrm{d}t = \int_{(\sigma-1)\ln 2}^\infty \left(\ln\frac{u}{\sigma-1} + M\right) e^{-u}\,\mathrm{d}u + o(1) = \ln\frac{1}{\sigma-1} + M + \int_0^\infty (\ln u) e^{-u}\,\mathrm{d}u + o(1).$$

而经典恒等式 $\Gamma'(1) = \int_0^\infty (\ln u) e^{-u}\,\mathrm{d}u = -\gamma$！对比 $\ln\zeta(\sigma) = \ln\frac{1}{\sigma-1} + o(1)$，常数项必须抵消：

$$M + C_0 - \gamma = 0 \implies M + C_0 = \gamma \implies c = e^{-(M+C_0)} = e^{-\gamma}.\qquad\square$$

下表是 Mertens 三定理的数值核验，可以看到第三定理在 $z = 1000$ 时误差已不到 $0.4\%$：

| $z$ | $\sum_{p\le z} \frac{\ln p}{p}$ | $\ln z$ | $\sum_{p\le z}\frac{1}{p}$ | $\ln\ln z + M$ | $\prod_{p\le z}(1 - 1/p)$ | $e^{-\gamma}/\ln z$ |
|---:|---:|---:|---:|---:|---:|---:|
| $10$ | $1.3127$ | $2.3026$ | $1.1762$ | $1.0955$ | $0.22857$ | $0.24384$ |
| $100$ | $3.3695$ | $4.6052$ | $1.8028$ | $1.7887$ | $0.12032$ | $0.12192$ |
| $1000$ | $5.6095$ | $6.9078$ | $2.1981$ | $2.1941$ | $0.08097$ | $0.08128$ |
| $10000$ | $7.8909$ | $9.2103$ | $2.4831$ | $2.4818$ | $0.06088$ | $0.06096$ |

---

## 3. 筛法框架与 Eratosthenes–Legendre 筛的崩溃

### 3.1 筛问题的标准设定

给出一组待筛对象：

**1.** 一个有限非负整数多重集 $\mathcal{A}$（例如自然数区间 $\{1, 2, \dots, N\}$，或哥德巴赫问题里的 $\mathcal{A} = \{N - p \colon p \le N,\; p \nmid N\}$）；

**2.** 一个筛选素数集 $\mathcal{P}$ 与阈值 $z \ge 2$，记

$$P(z) := \prod_{\substack{p \lt z \\ p \in \mathcal{P}}} p;$$

**3.** 我们想估计**筛函数（sifting function）**：

$$\boxed{\;S(\mathcal{A}, \mathcal{P}, z) := \left\lvert \left\{a \in \mathcal{A} \colon \gcd\bigl(a, P(z)\bigr) = 1\right\} \right\rvert.\;}$$

对每个无平方因子整数 $d \mid P(z)$，记子集 $\mathcal{A}_d := \{a \in \mathcal{A} \colon d \mid a\}$。筛法的全部输入数据就是模 $d$ 的分布近似：

$$\lvert \mathcal{A}_d \rvert = \frac{\omega(d)}{d}\,X + r_d,$$

其中 $X$ 是 $\lvert\mathcal{A}\rvert$ 的主项近似，$\omega(d)$ 是积性函数且满足 $0 \le \omega(p) \lt p$（代表模 $p$ 时“被筛掉的剩余类个数”），$r_d$ 是**余项（remainder）**。与 $V(z)$ 对应地，定义一般主项乘积：

$$V(z) := \prod_{\substack{p \lt z \\ p \in \mathcal{P}}} \left(1 - \frac{\omega(p)}{p}\right).$$

若 $\omega(p)$ 在平均意义下接近常数 $\kappa$，称该筛问题的**筛维数（sieve dimension）**为 $\kappa$。当 $\kappa = 1$ 时称为**线性筛（linear sieve）**，严格条件是存在常数 $K \ge 1$ 使得对任意 $2 \le w \lt z$：

$$\boxed{\;\prod_{\substack{w \le p \lt z \\ p \in \mathcal{P}}} \left(1 - \frac{\omega(p)}{p}\right)^{-1} \le \frac{\ln z}{\ln w}\left(1 + \frac{K}{\ln w}\right).\;}$$

检验两个核心例子：
- **区间素数**：$\mathcal{A} = \{1, \dots, N\}$，$\omega(p) = 1$（模 $p$ 只有 $0$ 被整除），$\kappa = 1$；
- **哥德巴赫位移素数**：$\mathcal{A} = \{N - p \colon p \le N,\; p \nmid N\}$（$N$ 为偶数），$\mathcal{P} = \{p \colon p \nmid N\}$。对 $p \nmid N$，$p \mid (N - q) \iff q \equiv N \pmod p$，在 $\varphi(p) = p - 1$ 个与 $p$ 互素的剩余类中恰占 $1$ 个，故 $\frac{\omega(p)}{p} = \frac{1}{p-1}$，即 $\omega(p) = \frac{p}{p-1} \approx 1$，同样是**线性筛（$\kappa = 1$）**！（对比：孪生素数 $\mathcal{A} = \{n(n+2)\}$ 对奇素数有 $\omega(p) = 2$，是二维筛 $\kappa = 2$。）

### 3.2 Eratosthenes–Legendre 筛为何灾难性崩溃

利用 [第 3s 章](./03s-mobius-reciprocity-zero-density.md) 的 Möbius 正交性 $\mathbf{1}_{n=1} = \sum_{d \mid n} \mu(d)$，立得精确的 **Eratosthenes–Legendre 恒等式**：

$$S(\mathcal{A}, \mathcal{P}, z) = \sum_{a \in \mathcal{A}} \sum_{d \mid \gcd(a, P(z))} \mu(d) = \sum_{d \mid P(z)} \mu(d)\,\lvert \mathcal{A}_d \rvert = X\,V(z) + \sum_{d \mid P(z)} \mu(d)\,r_d.$$

看起来完美无缺？算一下误差项就笑不出来了：哪怕每项余项都极其微小（比如 $\lvert r_d\rvert \le 1$），求和范围 $d \mid P(z)$ 共有 **$2^{\pi(z)}$ 个约数**！

- 要筛出 $[1, N]$ 里的全部素数，必须取 $z = \sqrt{N}$；
- 此时 $\pi(\sqrt{N}) \sim \frac{2\sqrt{N}}{\ln N}$，误差项总和的上界高达 $2^{2\sqrt{N}/\ln N}$——远远大于主项 $N / \ln N$！
- 事实上，要想 $2^{\pi(z)} \ll N / (\ln N)^2$，只能取 $z \ll \ln N \ln\ln N$，筛掉的连小于 $\ln^2 N$ 的素数都不够。

这就是现代筛法的全部出发点：**绝不能把所有 $d \mid P(z)$ 都加起来，必须只用 $d \lt D$ 的截断信息！**

---

## 4. 截断筛权、Buchstab 恒等式与线性筛定理

### 4.1 截断上下界权与筛选参数 $s$

既然我们只能在某个**分布水平（level of distribution）** $D$ 以内控制余项总和 $R = \sum_{d \lt D} \mu^2(d)\lvert r_d\rvert$，Brun（1919）提出了一个划时代的退让：**放弃精确等式，改求上界和下界！**

只要构造两组支撑在 $d \lt D$ 上（且 $d \mid P(z)$）的实数权重 $\lambda_d^+$ 和 $\lambda_d^-$，使得对一切正整数 $n \mid P(z)$ 满足：

$$\boxed{\;\sum_{d \mid n} \lambda_d^- \;\le\; \mathbf{1}_{n=1} \;\le\; \sum_{d \mid n} \lambda_d^+,\;}$$

（分别称为**上界筛权**与**下界筛权**），立刻得到：

$$X\sum_{d \lt D}\lambda_d^- \frac{\omega(d)}{d} - \sum_{d \lt D}\lvert \lambda_d^-\rvert \lvert r_d\rvert \;\le\; S(\mathcal{A}, \mathcal{P}, z) \;\le\; X\sum_{d \lt D}\lambda_d^+ \frac{\omega(d)}{d} + \sum_{d \lt D}\lvert \lambda_d^+\rvert \lvert r_d\rvert.$$

在 Brun 组合筛和 Rosser–Iwaniec 线性筛中，权重 $\lambda_d^\pm$ 实际上都是 $\mu(d)$ 乘以一个只取 $0$ 或 $1$ 的截断示性函数（故 $\lvert \lambda_d^\pm\rvert \le 1$）！例如最简单的 Brun 截断就是要求 $d$ 的素因子个数 $\nu(d) \le 2k$（给出上界）或 $\nu(d) \le 2k-1$（给出下界）；而 Rosser–Iwaniec 筛则是根据 $d = p_1 p_2 \cdots p_r$（$p_1 \gt p_2 \gt \cdots \gt p_r$）的**逐层几何截断**条件 $p_1 \cdots p_{2j-1} p_{2j}^2 \lt D$（上界）和 $p_1 \cdots p_{2j} p_{2j+1}^2 \lt D$（下界）构造出来的，从而把误差模数严格锁死在 $d \lt D$ 内！

控制筛法紧致程度的唯一核心无量纲数，是**筛选参数（sifting parameter）**：

$$\boxed{\;s := \frac{\ln D}{\ln z}.\;}$$

直觉：$D$ 是我们手里“看得清等差数列分布的最大模数”，$z$ 是我们要“筛掉的最大素因子”。$s$ 越大（$z$ 远小于 $D$），截断造成的损失越小，上下界越贴近真实主项 $X V(z)$；$s$ 越小，上下界分得越开。

### 4.2 Buchstab 恒等式

在写出精确的 $F(s), f(s)$ 之前，先证明筛法里最优雅、最有用的递归恒等式——**Buchstab 恒等式（1937）**。

**定理（Buchstab 恒等式）**：对任意 $2 \le z_1 \lt z$，有

$$\boxed{\;S(\mathcal{A}, \mathcal{P}, z) = S(\mathcal{A}, \mathcal{P}, z_1) - \sum_{\substack{z_1 \le p \lt z \\ p \in \mathcal{P}}} S(\mathcal{A}_p, \mathcal{P}, p).\;}$$

**证明**：考虑那些被 $S(\mathcal{A}, \mathcal{P}, z_1)$ 保留下来、却被 $S(\mathcal{A}, \mathcal{P}, z)$ 筛掉的元素 $a \in \mathcal{A}$。这些元素恰满足：
- 它们没有小于 $z_1$ 的 $\mathcal{P}$-素因子；
- 但它们至少有一个落在 $[z_1, z)$ 内的 $\mathcal{P}$-素因子。

对每一个这样的 $a$，取它的**最小 $\mathcal{P}$-素因子** $p$。这个 $p$ 是**唯一确定的**，且满足 $z_1 \le p \lt z$。因为 $p$ 是 $a$ 最小的 $\mathcal{P}$-素因子，所以 $a$ 恰等价于：$p \mid a$（即 $a \in \mathcal{A}_p$），且 $a$ 没有小于 $p$ 的 $\mathcal{P}$-素因子（即 $\gcd(a, P(p)) = 1$）！

按唯一最小素因子 $p \in [z_1, z)$ 作不相交划分，立即得到上式。$\square$

**为什么 Buchstab 恒等式如此威力惊人？** 因为它把**上界**和**下界**耦合在一起了：
- 要改进 $S(\mathcal{A}, \mathcal{P}, z)$ 的**下界**，可以在右端减号后面代入 $S(\mathcal{A}_p, \mathcal{P}, p)$ 的**上界**！
- 要改进 $S(\mathcal{A}, \mathcal{P}, z)$ 的**上界**，可以在右端减号后面代入 $S(\mathcal{A}_p, \mathcal{P}, p)$ 的**下界**！
而且注意到子集 $\mathcal{A}_p$ 的剩余分布水平变成了 $D / p$，对应的筛选参数变成

$$s_p = \frac{\ln(D/p)}{\ln p} = \frac{\ln D}{\ln p} - 1.$$

这正是下面微分-延迟方程中出现“$s - 1$”的几何来源！

### 4.3 Jurkat–Richert 线性筛基本定理与 $F(s), f(s)$ 的显式解

经过 Buchstab 迭代与极限优化（Jurkat–Richert 1965；Iwaniec 1980），线性筛（$\kappa = 1$）给出了**精确最优的渐近上下界**。

**定理（Jurkat–Richert 线性筛定理）**：设线性筛条件对 $\omega(p)$ 成立，分布水平 $D \ge z \ge 2$，记 $s = \frac{\ln D}{\ln z}$，余项和为 $R = \sum_{d \lt D, d \mid P(z)} \lvert r_d\rvert$（实际中对每个 $d$ 允许乘以至多 $3^{\nu(d)}$ 或按 Rosser–Iwaniec 权 $\lvert\lambda_d^\pm\rvert \le 1$ 计入）。则对充分大的 $D$ 有：

$$\boxed{\;S(\mathcal{A}, \mathcal{P}, z) \le X V(z)\bigl(F(s) + o(1)\bigr) + R, \qquad S(\mathcal{A}, \mathcal{P}, z) \ge X V(z)\bigl(f(s) - o(1)\bigr) - R,\;}$$

其中误差 $o(1)$ 随着 $D \to \infty$ 趋于 $0$（具体速度为 $O\bigl((\ln D)^{-1/14}\bigr)$ 级别，对陈氏定理足够用），而函数 $F(s)$ 与 $f(s)$ 是下面**Buchstab 微分-延迟方程组**的唯一连续解：

$$\begin{aligned}
F(s) &= \frac{2e^\gamma}{s}, & 0 \lt s \le 3, \\
f(s) &= 0, & 0 \lt s \le 2, \\
\bigl(s F(s)\bigr)' &= f(s - 1), & s \gt 3, \\
\bigl(s f(s)\bigr)' &= F(s - 1), & s \gt 2.
\end{aligned}$$

**为什么方程长这样？** 把 Buchstab 恒等式写成渐近形式（$p = D^{1/t}$ 使得 $s_p = t - 1$）：由 Mertens 定理，$V(z) \sim \frac{c}{\ln z} = \frac{c s}{\ln D}$；把 $S(\mathcal{A}, z) \approx X V(z) f(s)$ 代入恒等式两边除以 $X c / \ln D$，就得到 $s f(s) = s_1 f(s_1) - \int_s^{s_1} F(t - 1)\,\mathrm{d}t$，对 $s$ 求导立得 $(s f(s))' = F(s - 1)$！

**亲手求出陈氏定理用到的全部闭式解！**

**1. 区间 $0 \lt s \le 3$ 上的 $F(s)$**：直接由初值给出

$$\boxed{\;F(s) = \frac{2e^\gamma}{s} \qquad (0 \lt s \le 3).\;}$$

（在 $s = 1$ 时 $F(1) = 2e^\gamma \approx 3.56214$；在 $s = 2$ 时 $F(2) = e^\gamma \approx 1.78107$；注意 $X V(z) F(s) \sim X \cdot \frac{C e^{-\gamma}}{\ln z} \cdot \frac{2e^\gamma \ln z}{\ln D} = \frac{2 C X}{\ln D}$——**$e^\gamma$ 和 $\ln z$ 竟然双双精确抵消**！特别地，当 $\mathcal{A} = \{1, \dots, N\}$ 且 $D = N$、$z = \sqrt{N}$（$s = 2$）时，上界给出 $\pi(N) \le (2 + o(1))\frac{N}{\ln N}$，恰好比素数定理多出著名的 **2 倍因子**！）

**2. 区间 $2 \le s \le 4$ 上的 $f(s)$**：当 $2 \le s \le 4$ 时，$1 \le s - 1 \le 3$，恰好全部落在 $F(u) = \frac{2e^\gamma}{u}$ 的闭式区间内！直接积分 $(t f(t))' = F(t - 1) = \frac{2e^\gamma}{t - 1}$ 从 $2$ 到 $s$（利用初值 $2 f(2) = 0$）：

$$s f(s) - 0 = \int_2^s \frac{2e^\gamma}{t - 1}\,\mathrm{d}t = 2e^\gamma \ln(s - 1).$$

两边除以 $s$，即得整个线性筛最著名的闭式下界公式：

$$\boxed{\;f(s) = \frac{2e^\gamma \ln(s - 1)}{s} \qquad (2 \le s \le 4).\;}$$

当 $s \gt 4$ 或 $s \gt 3$ 时，可继续分段积分，例如对 $3 \le s \le 5$ 有

$$s F(s) = 2e^\gamma + \int_3^s f(t - 1)\,\mathrm{d}t = 2e^\gamma\left(1 + \int_2^{s-1} \frac{\ln(u - 1)}{u}\,\mathrm{d}u\right),$$

而在 $s = 4$ 处数值积分给 $F(4) \approx 1.02164$；随着 $s \to \infty$，$F(s) \searrow 1$ 且 $f(s) \nearrow 1$ 超指数收敛！

| 筛选比 $s$ | 上界函数 $F(s)$ | 下界函数 $f(s)$ | 备注（在后续证明中的角色） |
|---:|---:|---:|---|
| $1.0$ | $2e^\gamma \approx 3.56214$ | $0$ | 分布水平 $\theta=1/2$ 下筛 $z = N^{1/2}$ 撞上奇偶障碍 |
| $2.0$ | $e^\gamma \approx 1.78107$ | $0$ | 下界刚要抬头的临界点；也是陈氏转换里 $z_B = N^{1/4}$ 的上界点 |
| $2.5$ | $1.42486$ | $0.57773$ | 下界开始为正 |
| $3.0$ | $\frac{2}{3}e^\gamma \approx 1.18738$ | $\frac{2}{3}e^\gamma\ln 2 \approx 0.82303$ | $F(s)$ 闭式区间的右端点 |
| $4.0$ | $\approx 1.02164$ | $\frac{1}{2}e^\gamma\ln 3 \approx 0.97835$ | $f(s)$ 闭式区间的右端点；**Ross/Nathanson 陈氏定理 $z=N^{1/8}$ 的主项点** |

---

## 5. Selberg 奇偶障碍：为什么纯筛法打不穿“1+1”？

看上面那张表，最扎眼的一行是 **$f(s) = 0$ 对所有 $0 \lt s \le 2$ 恒成立**！

这是不是因为数学家还不够聪明，没找到更优的筛权 $\lambda_d^-$？**不是！** Atle Selberg 在 1949 年证明了一个震动数论界的深刻障碍——**奇偶障碍（Parity Barrier / Parity Problem）**：即使把全部人类智慧都压进筛权，只要你只使用 $\lvert\mathcal{A}_d\rvert$（以及分布水平 $D$）的信息，$F(2) = e^\gamma$ 与 $f(2) = 0$ 在本质上就**不可改进**！

### 5.1 Selberg 的经典双序列反例

考虑 $[1, x]$ 中两套无平方因子整数序列（按素因子个数 $\Omega(n)$ 的奇偶性拆成两半）：

$$\mathcal{A}^+ := \bigl\{n \le x \colon \mu(n) = +1\bigr\} \quad (\text{偶数个不同素因子}),$$

$$\mathcal{A}^- := \bigl\{n \le x \colon \mu(n) = -1\bigr\} \quad (\text{奇数个不同素因子，包含全部素数}).$$

分别考察这两个集合的筛法输入数据 $\lvert\mathcal{A}^\pm_d\rvert$：对任意无平方因子 $d \le x^{1-\varepsilon}$，因 $\mu(dm) = \mu(d)\mu(m)$（当 $(d,m)=1$），有

$$\lvert \mathcal{A}^+_d \rvert - \lvert \mathcal{A}^-_d \rvert = \sum_{\substack{n \le x \\ d \mid n}} \mu(n) = \mu(d) \sum_{\substack{m \le x/d \\ (m, d) = 1}} \mu(m).$$

回忆 [第 2s 章](./02s-pnt-perron-zero-free-landau.md)：素数定理等价于 $\sum_{m \le y}\mu(m) = o(y)$！因此对几乎所有 $d$（甚至在平均意义下一直到 $D = x^{1-\varepsilon}$！），上式右端都比主项 $\frac{1}{2}\lvert\mathcal{A}_d\rvert$ 小一个任意高的 $\ln x$ 幂次！

换句话说：**在筛法能看见的全部信息（$\omega(p)$、$X$、以及一直到 $D = x^{1-\varepsilon}$ 的所有余项 $r_d$）面前，$\mathcal{A}^+$ 和 $\mathcal{A}^-$ 是完全无法区分的双胞胎！**

现在取 $z = x^{1/2}$，用任何合法的线性筛去筛这两个双胞胎（此时 $D = x^{1-\varepsilon} \implies s = \frac{\ln D}{\ln z} = 2 - 2\varepsilon$）：

- **在 $\mathcal{A}^+$ 中**：所有元素都有**偶数**个素因子，所以没有任何素数！而大于 $x^{1/2}$ 的两个素数之积已经 $\gt x$，因此 $S(\mathcal{A}^+, \mathcal{P}, x^{1/2}) = 1$（只有 $n = 1$）！于是**任何有效下界在 $s \le 2$ 处必有 $f(s) = 0$**！
- **在 $\mathcal{A}^-$ 中**：所有落在 $(x^{1/2}, x]$ 里的素数都被保留下来，所以 $S(\mathcal{A}^-, \mathcal{P}, x^{1/2}) = \pi(x) - \pi(x^{1/2}) \sim \frac{x}{\ln x}$。注意 $\mathcal{A}^-$ 的主项规模只有 $X = \frac{1}{2}x$，乘上 $V(x^{1/2}) \sim \frac{2e^{-\gamma}}{\ln x}$ 得 $X V(x^{1/2}) \sim \frac{e^{-\gamma} x}{\ln x}$，所以 $S / (X V) \to e^\gamma = F(2)$——**任何有效上界在 $s = 2$ 处不可能小于 $e^\gamma$（也就是 2 倍素数定理常数）**！

### 5.2 这对哥德巴赫“1+1”与陈氏“1+2”意味着什么？

把目光转回哥德巴赫集合 $\mathcal{A} = \{N - p \colon p \le N\}$：

**1. 为什么“1+1”彻底卡死？**
- 无条件情况下，下一章的 Bombieri–Vinogradov 定理给我们的最好分布水平是 $\theta = 1/2$（即 $D \approx N^{1/2}$）。
- 要证明 $N - p$ 是素数（1 个素因子），至少需要筛掉所有小于 $z = N^{1/2}$ 的素因子，此时 $s = \frac{\ln(N^{1/2})}{\ln(N^{1/2})} = 1 \le 2 \implies f(1) = 0$！
- **更震撼的是**：就算明天有人证明了极其强大的 **Elliott–Halberstam 猜想**（把分布水平推进到极限 $\theta = 1 - \varepsilon$，即 $D = N^{1-\varepsilon}$），在 $z = N^{1/2}$ 时也才刚好够到 $s = 2 - 2\varepsilon \le 2$——**$f(s)$ 依然是 $0$**！单靠线性筛永远攻不下“1+1”。

**2. 为什么“1+2”刚好出现一条活路？**
- 如果我们把目标稍微放宽一格，允许 $N - p$ 是 **$P_2$（至多 2 个素因子）**，就不再需要把 $z$ 推到 $N^{1/2}$！
- 取 $z = N^{1/8}$（或陈景润原论文的 $N^{1/10}$），在 $\theta = 1/2$ 下立刻获得 **$s = \frac{1/2}{1/8} = 4 \gt 2$**，线性筛下界直接给出高达 $f(4) \approx 0.978$ 的正密度！
- 代价是：留下的元素可能含有 $3$ 个甚至 $7$ 个落在 $[N^{1/8}, N)$ 里的素因子。怎么把含 $\ge 3$ 个素因子的坏元素扣掉，又不把正下界扣成负数？答案就是第 14 章的两把杀手锏：**Richert 加权筛 + 陈氏转换**！

---

## 6. 小结

- **Mertens 三定理**：$\sum_{p\le z}\frac{\ln p}{p} = \ln z + O(1)$、$\sum_{p\le z}\frac{1}{p} = \ln\ln z + M + O(1/\ln z)$、$\prod_{p\le z}(1 - 1/p) \sim e^{-\gamma}/\ln z$，无需素数定理即可定出筛法主项 $V(z)$ 的精确常数。
- **Eratosthenes–Legendre 筛的崩溃**：精准容斥产生 $2^{\pi(z)}$ 项余项，迫使现代筛法改用截断在 $d \lt D$ 上的上下界权 $\lambda_d^\pm$，核心参数是筛选比 $s = \ln D / \ln z$。
- **Buchstab 恒等式与线性筛**：按最小素因子划分给出 $S(\mathcal{A},\mathcal{P},z) = S(\mathcal{A},\mathcal{P},z_1) - \sum_{z_1\le p\lt z} S(\mathcal{A}_p,\mathcal{P},p)$，导出的微分-延迟方程在关键区间拥有完全初等的闭式解：$F(s) = 2e^\gamma/s$（$0\lt s\le 3$）与 $f(s) = 2e^\gamma\ln(s-1)/s$（$2\le s\le 4$）。
- **Selberg 奇偶障碍**：$\mu(n) = +1$ 与 $\mu(n) = -1$ 两个集合在筛法眼中完全不可区分，锁死了 $f(s) = 0$（$s \le 2$）和 $F(2) = e^\gamma$，使得纯线性筛拦不住“1+1”，却为“1+2”留下了 $s \ge 4$ 的操作窗口。

---

## 自检问题

**1.** 在 Mertens 第三定理的推导中，如果我们把筛选范围限制为**奇素数** $2 \lt p \le z$，乘积 $\prod_{2 \lt p \le z}(1 - 1/p)$ 的渐近式是什么？利用它验证当 $\omega(p) = \frac{p}{p-1}$（$p \gt 2$）时，乘积 $\prod_{2 \lt p \le z}\left(1 - \frac{1}{p-1}\right)$ 与孪生素数常数 $C_2 = \prod_{p\gt 2}\left(1 - \frac{1}{(p-1)^2}\right)$ 的精确关系。

<details markdown="1"><summary>点击显示答案</summary>

因为 $p = 2$ 对应的因子是 $1 - \frac{1}{2} = \frac{1}{2}$，从 Mertens 第三定理两边除以 $\frac{1}{2}$ 立得：

$$\prod_{2 \lt p \le z}\left(1 - \frac{1}{p}\right) = 2\prod_{p \le z}\left(1 - \frac{1}{p}\right) = \frac{2e^{-\gamma}}{\ln z}\left(1 + O\!\left(\frac{1}{\ln z}\right)\right).$$

现在将 $\prod_{2\lt p\le z}\left(1 - \frac{1}{p-1}\right)$ 与上式作比：对每个奇素数 $p$，有

$$\frac{1 - \frac{1}{p-1}}{1 - \frac{1}{p}} = \frac{\frac{p-2}{p-1}}{\frac{p-1}{p}} = \frac{p(p-2)}{(p-1)^2} = \frac{(p-1)^2 - 1}{(p-1)^2} = 1 - \frac{1}{(p-1)^2}.$$

该乘积随 $z \to \infty$ 绝对收敛（因 $\sum_p \frac{1}{(p-1)^2} \lt \infty$），尾项误差为 $1 + O(1/z)$。因此

$$\prod_{2 \lt p \le z}\left(1 - \frac{1}{p-1}\right) = \prod_{2 \lt p \le z}\left(1 - \frac{1}{p}\right) \cdot \prod_{2 \lt p \le z}\left(1 - \frac{1}{(p-1)^2}\right) = \frac{2 C_2\, e^{-\gamma}}{\ln z}\left(1 + O\!\left(\frac{1}{\ln z}\right)\right).$$

这正是第 14 章中哥德巴赫奇异级数 $\mathfrak{S}(N)$ 里的核心因子 $2 C_2$！$\square$

</details>

**2.** 用 Eratosthenes–Legendre 筛计算区间 $[1, 30]$ 中与 $P(7) = 2\cdot 3\cdot 5 = 30$ 互素的整数个数，并说明为什么对于 $x = 10^{10}$、$z = 10^5$ 时同样公式完全失效。

<details markdown="1"><summary>点击显示答案</summary>

当 $N = 30$ 且 $d \mid 30$ 时，$\lvert\mathcal{A}_d\rvert = \frac{30}{d}$ 是**精确整除**的，余项 $r_d = 0$！于是

$$S(\mathcal{A}, \mathcal{P}, 7) = \sum_{d \mid 30} \mu(d)\frac{30}{d} = 30\left(1 - \frac{1}{2}\right)\left(1 - \frac{1}{3}\right)\left(1 - \frac{1}{5}\right) = 30 \cdot \frac{1}{2}\cdot\frac{2}{3}\cdot\frac{4}{5} = 8.$$

直接核对 $[1, 30]$ 中与 $30$ 互素的数：$\{1, 7, 11, 13, 17, 19, 23, 29\}$，恰好 $8$ 个（也就是 $\varphi(30) = 8$）。

但当 $x = 10^{10}$、$z = \sqrt{x} = 10^5$ 时，一般的 $d \mid P(z)$ 并不整除 $x$，每个余项 $r_d = \lfloor x/d\rfloor - x/d$ 满足 $\lvert r_d\rvert \le 1$；然而 $\pi(10^5) = 9592$，所以 $P(10^5)$ 的约数个数高达

$$2^{\pi(10^5)} = 2^{9592} \approx 10^{2887},$$

比主项 $x V(z) \sim 10^{10} / \ln(10^5) \approx 8.7 \times 10^8$ 大出两千八百多个数量级！误差上界完全吞没了主项。$\square$

</details>

**3.** 验证 Buchstab 微分-延迟方程在 $3 \le s \le 5$ 上的积分公式，并证明对所有 $s \gt 3$，有 $F'(s) \lt 0$ 且 $f'(s) \gt 0$ 在 $2 \lt s \le 4$ 上成立（提示：先检查 $F$ 在 $s \in (0, 3]$ 与 $f$ 在 $s \in [2, 4]$ 的单调性）。

<details markdown="1"><summary>点击显示答案</summary>

对 $2 \le s \le 4$，已有 $f(s) = \frac{2e^\gamma \ln(s-1)}{s}$。直接求导：

$$f'(s) = 2e^\gamma \frac{\frac{s}{s-1} - \ln(s-1)}{s^2}.$$

令 $g(s) = \frac{s}{s-1} - \ln(s-1)$。在 $s \in (2, 4]$ 上，因 $s - 1 \le 3 \lt e^{4/3} \approx 3.79$，而 $\frac{s}{s-1} = 1 + \frac{1}{s-1} \ge \frac{4}{3}$ 且 $\ln(s-1) \le \ln 3 \approx 1.0986 \lt \frac{4}{3}$，故 $g(s) \gt 0$，即 **$f(s)$ 在 $[2, 4]$ 上严格递增**（从 $f(2) = 0$ 增至 $f(4) = \frac{1}{2}e^\gamma \ln 3 \approx 0.97835$）。

对 $3 \le s \le 5$，将 $(t F(t))' = f(t - 1)$ 从 $3$ 积到 $s$（利用 $3 F(3) = 2e^\gamma$）：

$$s F(s) - 2e^\gamma = \int_3^s f(t - 1)\,\mathrm{d}t = \int_2^{s-1} \frac{2e^\gamma \ln(u-1)}{u}\,\mathrm{d}u.$$

求导得 $s F'(s) + F(s) = f(s - 1)$，即

$$s F'(s) = f(s - 1) - F(s).$$

在 $s \in (3, 5]$ 上，$s - 1 \in (2, 4]$，故 $f(s - 1) \le f(4) \approx 0.978 \lt 1$；而事实上 $F(s) \gt 1 \gt f(s-1)$ 对一切 $s$ 成立（例如在 $s = 3^+$ 处 $f(2) - F(3) = -F(3) \lt 0$，且若首次出现 $F(s_0) = 1$ 与 $f(s_0-1) \lt 1$ 则导数仍负，用连续性归纳可证 $f(s) \lt 1 \lt F(s)$ 对一切 $s$ 成立）。由此立得 $F'(s) = \frac{f(s-1) - F(s)}{s} \lt 0$，即 $F(s)$ 严格递减逼近 $1$。$\square$

</details>

**4.** 设 $\mathcal{A} = \{1, 2, \dots, N\}$，取 $D = N$。利用线性筛上界证明著名的 **Brun–Titchmarsh 上界（简化版，模 $1$ 情形）**：$\pi(N) \le (2 + o(1))\frac{N}{\ln N}$；若改取 $z = N^{1/3}$ 并套用线性筛上下界，能得到关于 $S(\mathcal{A}, \mathcal{P}, N^{1/3})$ 的什么具体数值夹逼？

<details markdown="1"><summary>点击显示答案</summary>

对 $\mathcal{A} = \{1, \dots, N\}$，$\omega(p) = 1$，$X = N$，余项 $\lvert r_d\rvert = \lvert \lfloor N/d\rfloor - N/d\rvert \le 1$，故取 $D = N / (\ln N)^2$ 时余项和 $R \le D = \frac{N}{(\ln N)^2} = o\!\left(\frac{N}{\ln N}\right)$。

**第一问**：取 $z = N^{1/2}$。因每个落在 $(N^{1/2}, N]$ 内的素数都不被任何小于 $N^{1/2}$ 的素数整除，故 $\pi(N) \le S(\mathcal{A}, \mathcal{P}, N^{1/2}) + N^{1/2}$。此时 $s = \frac{\ln D}{\ln z} = 2 - o(1)$，$F(2) = e^\gamma$，$V(N^{1/2}) \sim \frac{e^{-\gamma}}{\ln(N^{1/2})} = \frac{2e^{-\gamma}}{\ln N}$，代入上界定理：

$$\pi(N) \le N \cdot \frac{2e^{-\gamma}}{\ln N}\bigl(e^\gamma + o(1)\bigr) + O\!\left(\frac{N}{(\ln N)^2}\right) = (2 + o(1))\frac{N}{\ln N}.$$

**第二问**：取 $z = N^{1/3}$，则 $s = \frac{\ln D}{\ln z} = 3 - o(1)$，$V(N^{1/3}) \sim \frac{3e^{-\gamma}}{\ln N}$。由 $F(3) = \frac{2}{3}e^\gamma$ 与 $f(3) = \frac{2}{3}e^\gamma\ln 2$，得

$$\left(2\ln 2 - o(1)\right)\frac{N}{\ln N} \;\le\; S(\mathcal{A}, \mathcal{P}, N^{1/3}) \;\le\; \bigl(2 + o(1)\bigr)\frac{N}{\ln N}.$$

其中 $2\ln 2 \approx 1.3863$。作为核对：$S(\mathcal{A}, \mathcal{P}, N^{1/3})$ 实际计数的是素数（$\sim N/\ln N$）加上两素数乘积 $p_1 p_2 \le N$（$N^{1/3} \le p_1 \le p_2$），后者个数为 $\frac{N}{\ln N}\int_{1/3}^{1/2}\frac{\mathrm{d}u}{u(1-u)} = \frac{N}{\ln N}\ln 2$，总精确系数恰为 $1 + \ln 2 \approx 1.6931$，稳稳落在 $[1.3863, 2.0000]$ 中间！$\square$

</details>

**5.** 假定某一天数学家证明了比 Bombieri–Vinogradov 更强的“分布水平 $\theta = 3/4$”（即 $D = N^{3/4}$）。此时只用不加权的线性筛去筛哥德巴赫集合 $\mathcal{A} = \{N - p\}$：
- (a) 能否直接证明哥德巴赫猜想“1+1”（即 $z = N^{1/2}$）？为什么？
- (b) 能否直接（无需加权与陈氏转换）证明“1+2”（即取 $z = N^{1/3}$，因为任何无小于 $N^{1/3}$ 素因子的数 $a \lt N$ 至多含 2 个素因子）？给出具体下界系数！

<details markdown="1"><summary>点击显示答案</summary>

**(a) 不能！** 取 $z = N^{1/2}$ 时，筛选参数为

$$s = \frac{\ln(N^{3/4})}{\ln(N^{1/2})} = \frac{3}{2} \lt 2.$$

由线性筛下界定理与奇偶障碍，$f(3/2) = 0$，因此纯线性筛依然给不出正下界——即使分布水平升到 $\theta = 3/4$（甚至 $\theta = 1 - \varepsilon$ 时的 $s = 2 - 2\varepsilon$），“1+1”仍然撞在奇偶障碍上。

**(b) 能！** 若只要求 $N - p \in P_2$，只需取 $z = N^{1/3}$（因为若有 3 个素因子均 $\ge N^{1/3}$，乘积就 $\ge N$，矛盾！）。此时筛选参数为

$$s = \frac{\ln(N^{3/4})}{\ln(N^{1/3})} = \frac{9}{4} = 2.25 \gt 2!$$

由于 $s = 9/4 \in (2, 4]$，直接代入闭式下界 $f(s) = \frac{2e^\gamma \ln(s-1)}{s}$：

$$f\!\left(\frac{9}{4}\right) = \frac{2e^\gamma \ln(5/4)}{9/4} = \frac{8}{9}e^\gamma \ln\frac{5}{4} \gt 0.$$

乘上主项 $X V(N^{1/3}) \sim \frac{N}{\ln N}\cdot \mathfrak{S}(N)\frac{3e^{-\gamma}}{\ln N}$，即得正下界：

$$P_2(N) \ge \left(\frac{8}{3}\ln\frac{5}{4} - o(1)\right)\mathfrak{S}(N)\frac{N}{(\ln N)^2} \approx 0.5950\,\mathfrak{S}(N)\frac{N}{(\ln N)^2} \to \infty.$$

这道题一针见血地说明了**分布水平 $\theta = 1/2$ 与 $\theta \gt 2/3$ 之间的质变**：现实中无条件只能做到 $\theta = 1/2$（在 $z = N^{1/3}$ 时 $s = 3/2 \lt 2$ 仍为 $0$），所以我们才不得不把 $z$ 降到 $N^{1/8}$ 再靠 Richert 加权与陈氏转换把缺口补回来！$\square$

</details>

---

## 参考

- H. Halberstam & H.-E. Richert, *Sieve Methods*, Academic Press (1974), Ch. 1, 2, 8（线性筛与 Buchstab 方程经典母本）.
- Melvyn B. Nathanson, *Additive Number Theory: The Classical Bases*, Springer GTM 164 (1996), Ch. 9（线性筛的现代精简处理）.
- H. Iwaniec & E. Kowalski, *Analytic Number Theory*, AMS Colloquium Publications 53 (2004), Ch. 6（筛法、Rosser–Iwaniec 权与奇偶障碍）.
- J. Friedlander & H. Iwaniec, *Opera de Cribro*, AMS Colloquium Publications 57 (2010), Ch. 11–12 & Ch. 16（奇偶问题的专题剖析）.
