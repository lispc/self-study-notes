# 黎曼 $\zeta$ 函数与欧拉乘积

> **路线图位置**：数论与自守形式 第 1 章（第一部分：经典解析数论与 $L$-函数家族）
> **前置知识**：微积分（级数收敛、反常积分）、复变函数（全纯函数、一致收敛与留数定理）、初等数论（算术基本定理）
> **学习目标**：掌握 $\zeta(s)$ 在 $\mathrm{Re}(s)\gt 1$ 的解析性与欧拉乘积的完整证明；理解素数无穷多、$\sum_p 1/p$ 发散与 $\zeta(s)$ 在 $\mathrm{Re}(s)\gt 1$ 无零点这三个直接推论；掌握对数导数与 von Mangoldt 函数的联系，并建立从零点分布到素数定理误差项的直觉。

---

## 1. 一句话总结

**欧拉乘积把“所有正整数上的加法级数”改写为“所有素数上的乘法连乘”，从此素数的分布密码被完整编码进了复变函数 $\zeta(s)$ 的零点与极点之中。**

---

## 2. Dirichlet 级数与绝对收敛区域

对复变量 $s = \sigma + it$（$\sigma, t \in \mathbb{R}$），**黎曼 $\zeta$ 函数**在右半平面最初定义为如下 Dirichlet 级数：

$$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s} = 1 + \frac{1}{2^s} + \frac{1}{3^s} + \frac{1}{4^s} + \cdots.$$

这里 $n^{-s} = \exp(-s \ln n)$，因此每一项的模只取决于实部 $\sigma = \mathrm{Re}(s)$：

$$\left\lvert \frac{1}{n^s} \right\rvert = \left\lvert e^{-(\sigma+it)\ln n} \right\rvert = e^{-\sigma\ln n} = \frac{1}{n^\sigma}.$$

### 2.1 收敛性与全纯性

**定理 2.1**（收敛性与全纯性）
级数 $\zeta(s) = \sum_{n=1}^\infty n^{-s}$ 在半平面 $\mathrm{Re}(s)\gt 1$ 内绝对收敛，在任意闭半平面 $\mathrm{Re}(s) \ge 1+\delta$（$\delta \gt 0$）上一致收敛，从而在 $\mathrm{Re}(s)\gt 1$ 上定义了一个全纯函数，并可逐项求导：

$$\zeta^{(k)}(s) = (-1)^k \sum_{n=1}^\infty \frac{(\ln n)^k}{n^s} \qquad (k = 1, 2, \dots).$$

**证明**：当 $\sigma = \mathrm{Re}(s) \ge 1+\delta$ 时，函数 $x \mapsto x^{-\sigma}$ 在 $[1,\infty)$ 上单调递减，故对每个 $n \ge 2$ 有 $n^{-\sigma} \le \int_{n-1}^n x^{-\sigma}\,\mathrm{d}x$。求和得

$$\sum_{n=1}^\infty \left\lvert \frac{1}{n^s} \right\rvert = \sum_{n=1}^\infty \frac{1}{n^\sigma} \le 1 + \int_1^\infty x^{-\sigma}\,\mathrm{d}x = 1 + \frac{1}{\sigma - 1} \le 1 + \frac{1}{\delta} \lt \infty.$$

由 Weierstrass $M$-判别法，级数在 $\mathrm{Re}(s) \ge 1+\delta$ 上绝对且一致收敛。由于每个 $n^{-s}$ 都是整函数，而全纯函数列在紧致子集上的一致极限仍是全纯函数且可逐项求导，因此 $\zeta(s)$ 在 $\mathrm{Re}(s)\gt 1$ 上全纯（任何紧致子集都落在某个 $\mathrm{Re}(s)\ge 1+\delta$ 内），逐项求导即得 $\zeta^{(k)}(s)$。$\square$

### 2.2 实轴趋于 $1^+$ 的行为

当 $s = \sigma \gt 1$ 为实数时，把上面的积分估计补上下界 $\int_n^{n+1} x^{-\sigma}\,\mathrm{d}x \le n^{-\sigma}$，就得到夹逼不等式：

$$\frac{1}{\sigma - 1} = \int_1^\infty x^{-\sigma}\,\mathrm{d}x \le \zeta(\sigma) \le 1 + \frac{1}{\sigma - 1}.$$

这立刻带来两个重要信息：
1. 在 $s = 1$ 处级数发散（即调和级数 $\sum_{n=1}^\infty 1/n = +\infty$），且当 $\sigma \to 1^+$ 时 $\zeta(\sigma) \to +\infty$。
2. $\lim_{\sigma \to 1^+} (\sigma - 1)\zeta(\sigma) = 1$，这强烈预示了 $\zeta(s)$ 延拓到全平面后会在 $s = 1$ 处有一个留数为 $1$ 的简单极点（将在第 2 章严格证明）。

在几个偶正整数处，欧拉算出了令人惊叹的精确值（这里先作为熟悉感积累）：

$$\zeta(2) = \frac{\pi^2}{6}, \qquad \zeta(4) = \frac{\pi^4}{90}, \qquad \zeta(6) = \frac{\pi^6}{945}.$$

---

## 3. 欧拉乘积公式的完整证明

如果只看加法级数 $\sum n^{-s}$，它似乎只是普通的微积分对象。真正让 $\zeta(s)$ 成为数论核心的是欧拉（1737）发现的乘法结构。设 $\mathcal{P} = \{2, 3, 5, 7, 11, \dots\}$ 表示全体素数的集合。

先看一个直观展开：对每个素数 $p$，当 $\mathrm{Re}(s) \gt 1$ 时有 $|p^{-s}| = p^{-\sigma} \lt 1$，于是可以用几何级数展开：

$$(1 - p^{-s})^{-1} = 1 + \frac{1}{p^s} + \frac{1}{p^{2s}} + \frac{1}{p^{3s}} + \cdots.$$

把前几个素数的因子乘起来：

$$(1-2^{-s})^{-1}(1-3^{-s})^{-1}(1-5^{-s})^{-1} = \left(1 + \frac{1}{2^s} + \frac{1}{4^s} + \cdots\right)\left(1 + \frac{1}{3^s} + \frac{1}{9^s} + \cdots\right)\left(1 + \frac{1}{5^s} + \frac{1}{25^s} + \cdots\right).$$

按照**算术基本定理**（每个正整数都有唯一的素因子分解），把所有素数的这种级数相乘时，每个正整数 $n = p_1^{a_1} p_2^{a_2} \cdots p_r^{a_r}$ 会且只会出现一次，对应项恰好是 $(p_1^{a_1})^{-s}\cdots (p_r^{a_r})^{-s} = n^{-s}$。下面把这个直觉变成完全严格的证明。

**定理 3.1**（欧拉乘积公式）
对任意满足 $\mathrm{Re}(s) \gt 1$ 的复数 $s$，无穷乘积 $\prod_{p\in\mathcal{P}} (1-p^{-s})^{-1}$ 收敛且等于 $\zeta(s)$：

$$\boxed{\;\zeta(s) = \sum_{n=1}^\infty \frac{1}{n^s} = \prod_{p\in\mathcal{P}} \frac{1}{1 - p^{-s}} \qquad (\mathrm{Re}(s) \gt 1).\;}$$

**证明**：设 $\sigma = \mathrm{Re}(s) \gt 1$。对任意实数 $X \ge 2$，记 $S_X$ 为所有素因子都不超过 $X$ 的正整数集合（称为 $X$-光滑数，约定 $1 \in S_X$）。

1. **有限乘积展开**：由于 $p \le X$ 只有有限个素数，且每个几何级数 $\sum_{k=0}^\infty p^{-ks}$ 都绝对收敛，有限个绝对收敛级数相乘后可以任意重排求和顺序。根据算术基本定理，每个 $n \in S_X$ 唯一地写成 $n = \prod_{p\le X} p^{k_p}$（$k_p \ge 0$），因此

$$\prod_{p \le X} (1 - p^{-s})^{-1} = \prod_{p \le X} \left(\sum_{k=0}^\infty p^{-ks}\right) = \sum_{n \in S_X} \frac{1}{n^s}.$$

2. **截断误差估计**：显然每一个满足 $1 \le n \le X$ 的正整数都属于 $S_X$（它的任何素因子都不超过自身，更不超过 $X$）。因此差集 $\mathbb{Z}_{\ge 1} \setminus S_X$ 中的每个整数都严格大于 $X$：

$$\left\lvert \zeta(s) - \prod_{p\le X} (1 - p^{-s})^{-1} \right\rvert = \left\lvert \sum_{n \notin S_X} \frac{1}{n^s} \right\rvert \le \sum_{n \notin S_X} \frac{1}{n^\sigma} \le \sum_{n \gt X} \frac{1}{n^\sigma}.$$

3. **取极限**：因为级数 $\sum_{n=1}^\infty n^{-\sigma}$ 收敛（$\sigma \gt 1$），它的余项 $\sum_{n\gt X} n^{-\sigma}$ 在 $X \to \infty$ 时趋于 $0$。这就证明了

$$\lim_{X \to \infty} \prod_{p \le X} (1 - p^{-s})^{-1} = \zeta(s).$$

此外，由于 $\sum_{p\in\mathcal{P}} |p^{-s}| \le \sum_{n=1}^\infty n^{-\sigma} \lt \infty$，该无穷乘积还是绝对收敛的（因而与素数的排列顺序无关）。$\square$

> **视角注记**：在后面几章中，每个素数 $p$ 处的因子 $(1 - p^{-s})^{-1}$ 会反复以“局部欧拉因子”的身份出现——在 Dirichlet $L$-函数中变为 $(1 - \chi(p)p^{-s})^{-1}$，在 Dedekind $\zeta$ 函数中变为 $\prod_{\mathfrak{p}\mid p}(1 - N(\mathfrak{p})^{-s})^{-1}$，在 Artin $L$-函数中变为 $\det(I - \rho(\mathrm{Frob}_{\mathfrak{p}})|_{V^{I_{\mathfrak{p}}}} p^{-s})^{-1}$。所有 $L$-函数的定义本质上都是欧拉乘积的推广。

---

## 4. 三个直接推论

欧拉乘积几乎不费力气就能给出三个极其深刻的结论。

### 4.1 推论一：素数有无穷多个

如果素数集 $\mathcal{P}$ 是有限集，那么对任意实数 $\sigma \gt 1$，欧拉乘积

$$\zeta(\sigma) = \prod_{p\in\mathcal{P}} \frac{1}{1 - p^{-\sigma}}$$

就是有限个连续正函数的乘积。令 $\sigma \to 1^+$，右端趋于有限值 $\prod_{p\in\mathcal{P}} (1-1/p)^{-1} \lt \infty$，与左端 $\zeta(\sigma) \to +\infty$ 矛盾。因此 $\mathcal{P}$ 必为无穷集。

### 4.2 推论二：素数倒数之和发散

不仅素数有无穷多个，它们还“足够稠密”，使得 $\sum_{p\in\mathcal{P}} \frac{1}{p} = +\infty$（相比之下，平方数倒数之和 $\sum n^{-2} = \pi^2/6$ 是收敛的）。

**证明**：取实数 $\sigma \gt 1$，对欧拉乘积两端取自然对数（利用 $-\ln(1-u) = \sum_{k=1}^\infty u^k/k$ 对 $|u|\lt 1$ 成立）：

$$\ln \zeta(\sigma) = \sum_{p\in\mathcal{P}} \big(-\ln(1 - p^{-\sigma})\big) = \sum_{p\in\mathcal{P}} \sum_{k=1}^\infty \frac{1}{k p^{k\sigma}} = \sum_{p\in\mathcal{P}} \frac{1}{p^\sigma} + R(\sigma),$$

其中高次幂余项 $R(\sigma)$ 满足（注意到 $k \ge 2$ 且 $1 - p^{-\sigma} \ge 1 - 2^{-1} = \frac{1}{2}$）：

$$0 \le R(\sigma) = \sum_{p\in\mathcal{P}} \sum_{k=2}^\infty \frac{1}{k p^{k\sigma}} \le \frac{1}{2} \sum_{p\in\mathcal{P}} \frac{p^{-2\sigma}}{1 - p^{-\sigma}} \le \sum_{p\in\mathcal{P}} \frac{1}{p^2} \le \sum_{n=2}^\infty \frac{1}{n^2} = \frac{\pi^2}{6} - 1 \lt 1.$$

因此 $\sum_{p\in\mathcal{P}} p^{-\sigma} \ge \ln\zeta(\sigma) - 1$。令 $\sigma \to 1^+$，由于 $\zeta(\sigma) \to +\infty$，有 $\ln\zeta(\sigma) \to +\infty$，故 $\sum_{p\in\mathcal{P}} 1/p = +\infty$。$\square$

顺便一提，因为 $\zeta(\sigma) \sim \frac{1}{\sigma-1}$，上面这个等式还给出定量直觉：$\sum_p p^{-\sigma} \sim \ln\frac{1}{\sigma-1}$，这正是 Mertens 定理 $\sum_{p\le x} \frac{1}{p} \sim \ln\ln x$ 的分析原型。

### 4.3 推论三：$\zeta(s)$ 在 $\mathrm{Re}(s)\gt 1$ 上无零点

这一点初看有点反直觉：虽然每个因子 $(1-p^{-s})^{-1}$ 都不为 $0$，但一般而言无穷个非零复数的乘积仍可能收敛到 $0$（例如 $\prod_{n=2}^\infty (1 - 1/n) = 0$）。对于欧拉乘积，下面给出一个极简的初等证明，确保这种情况不会发生。

**命题 4.1**：对任意 $\mathrm{Re}(s) \gt 1$，都有 $\zeta(s) \neq 0$。

**证明**：设 $\sigma = \mathrm{Re}(s) \gt 1$。对每个素数 $p$，由三角不等式有 $|1 - p^{-s}| \le 1 + p^{-\sigma}$，从而

$$\left\lvert \frac{1}{1 - p^{-s}} \right\rvert \ge \frac{1}{1 + p^{-\sigma}} = \frac{1 - p^{-\sigma}}{1 - p^{-2\sigma}}.$$

对所有 $p \le X$ 连乘：

$$\left\lvert \prod_{p\le X} (1 - p^{-s})^{-1} \right\rvert \ge \frac{\prod_{p\le X} (1 - p^{-2\sigma})^{-1}}{\prod_{p\le X} (1 - p^{-\sigma})^{-1}}.$$

令 $X \to \infty$，利用定理 3.1（注意到 $2\sigma \gt \sigma \gt 1$），得到

$$\lvert \zeta(s) \rvert \ge \frac{\zeta(2\sigma)}{\zeta(\sigma)} \gt 0.$$

因为 $\zeta(2\sigma) \gt 1$ 且 $0 \lt \zeta(\sigma) \lt \infty$，所以 $\zeta(s) \neq 0$。$\square$

等价地，用复对数也能看出无零点：在 $\mathrm{Re}(s)\gt 1$ 上，双重级数

$$g(s) = \sum_{p\in\mathcal{P}} \sum_{k=1}^\infty \frac{1}{k p^{ks}}$$

绝对且一致收敛于紧致子集（被 $\sum_p \frac{p^{-\sigma}}{1-p^{-\sigma}} \le 2\zeta(\sigma)$ 控制），从而定义一个全纯函数，并满足 $\exp(g(s)) = \lim_{X\to\infty} \prod_{p\le X} \exp(-\ln(1-p^{-s})) = \zeta(s)$。因为指数函数 $\exp$ 永不为零，所以 $\zeta(s) \neq 0$。这个函数 $g(s)$ 就是 $\ln\zeta(s)$ 在 $\mathrm{Re}(s)\gt 1$ 上的主值分支，下一节立刻要对它求导。

---

## 5. 对数导数与 von Mangoldt 函数

对数把连乘变成求和，求导则把 $\ln(1 - p^{-s})$ 变成有理分式。为了方便写出结果，定义 **von Mangoldt 函数** $\Lambda\colon \mathbb{Z}_{\ge 1} \to \mathbb{R}$：

$$\Lambda(n) = \begin{cases} \ln p, & \text{若 } n = p^k \text{（} p\in\mathcal{P},\; k \ge 1 \text{）}, \\ 0, & \text{其他情况}. \end{cases}$$

注意 $\Lambda(n)$ 只在**素数幂**处非零，并且在 $p, p^2, p^3, \dots$ 处取同样的权重 $\ln p$。它的前几项是：$\Lambda(1)=0, \Lambda(2)=\ln 2, \Lambda(3)=\ln 3, \Lambda(4)=\ln 2, \Lambda(5)=\ln 5, \Lambda(6)=0, \Lambda(7)=\ln 7, \Lambda(8)=\ln 2, \Lambda(9)=\ln 3$。

对上一节的全纯分支 $\ln\zeta(s) = \sum_{p\in\mathcal{P}} \sum_{k=1}^\infty \frac{1}{k p^{ks}}$ 在 $\mathrm{Re}(s)\gt 1$ 上逐项求导（由于 $\sum_p \sum_{k=1}^\infty \frac{\ln p}{p^{k\sigma}} \le \sum_{n=1}^\infty \frac{\ln n}{n^\sigma} \lt \infty$ 在任意 $\mathrm{Re}(s)\ge 1+\delta$ 上一致收敛，逐项求导完全合法）：

$$\frac{\zeta'(s)}{\zeta(s)} = \sum_{p\in\mathcal{P}} \sum_{k=1}^\infty \frac{-k \ln p}{k p^{ks}} = -\sum_{p\in\mathcal{P}} \sum_{k=1}^\infty \frac{\ln p}{p^{ks}}.$$

把所有的素数幂 $n = p^k$ 按整数 $n$ 重新排列，就得到解析数论中最常用的恒等式之一：

$$\boxed{\;-\frac{\zeta'(s)}{\zeta(s)} = \sum_{n=1}^\infty \frac{\Lambda(n)}{n^s} \qquad (\mathrm{Re}(s) \gt 1).\;}$$

### 5.1 相关 Dirichlet 级数对照

为了感受各种算术函数与 $\zeta(s)$ 的对应关系，把最常用的四个 Dirichlet 级数放在一起（这里 $\mu(n)$ 是 Möbius 函数：若 $n$ 含平方素因子则为 $0$，否则为 $(-1)^{\omega(n)}$，其中 $\omega(n)$ 是不同素因子个数；$d(n)$ 是正因子个数）：

| Dirichlet 级数 | 与 $\zeta(s)$ 的关系 | 系数含义 |
| --- | --- | --- |
| $\sum_{n=1}^\infty n^{-s}$ | $\zeta(s)$ | 恒为 $1$ |
| $\sum_{n=1}^\infty \mu(n) n^{-s}$ | $1/\zeta(s)$ | $\prod_p (1-p^{-s})$ 的展开，控制无平方因子数与素数分布 |
| $\sum_{n=1}^\infty d(n) n^{-s}$ | $\zeta(s)^2$ | $n = ab$ 的有序分解个数（Dirichlet 卷积 $1 * 1$） |
| $\sum_{n=1}^\infty \Lambda(n) n^{-s}$ | $-\zeta'(s)/\zeta(s)$ | 只在素数幂 $p^k$ 处取 $\ln p$，素数计数器的母函数 |

> **关键观察**：函数 $-\zeta'(s)/\zeta(s)$ 在全平面亚纯延拓（下一章建立）之后，它的**极点**恰好出现在 $\zeta(s)$ 的极点和零点处：
> - 若 $\zeta(s)$ 在 $s_0$ 处有 $m$ 阶极点，则 $-\zeta'(s)/\zeta(s)$ 在 $s_0$ 处有留数为 $+m$ 的简单极点（特别地，在 $s = 1$ 处留数为 $+1$）；
> - 若 $\zeta(s)$ 在 $\rho$ 处有 $m_\rho$ 阶零点，则 $-\zeta'(s)/\zeta(s)$ 在 $\rho$ 处有留数为 $-m_\rho$ 的简单极点。
>
> 正是这一点，让复变函数的留数定理可以直接“读出”素数的分布！

---

## 6. 素数定理与显式公式直觉

记 $\pi(x)$ 为不超过 $x$ 的素数个数，**对数积分**为

$$\mathrm{Li}(x) = \int_2^x \frac{\mathrm{d}t}{\ln t} = \frac{x}{\ln x} + O\!\left(\frac{x}{(\ln x)^2}\right).$$

**素数定理（PNT）**（Hadamard 与 de la Vallée Poussin，1896）断言：

$$\pi(x) \sim \mathrm{Li}(x) \sim \frac{x}{\ln x} \qquad (x \to \infty).$$

从技术上看，与其直接统计 $\pi(x)$，解析数论中更自然的对象是 **Chebyshev 函数**

$$\psi(x) = \sum_{n \le x} \Lambda(n) = \sum_{p^k \le x} \ln p,$$

因为素数定理等价于 $\psi(x) \sim x$，而且 $\psi(x)$ 和 $-\zeta'(s)/\zeta(s)$ 之间直接通过积分（下一章的 Mellin 变换）相连：对 $\mathrm{Re}(s) \gt 1$，

$$-\frac{\zeta'(s)}{\zeta(s)} = \sum_{n=1}^\infty \Lambda(n) n^{-s} = \sum_{n=1}^\infty \Lambda(n) \left(s \int_n^\infty x^{-s-1}\,\mathrm{d}x\right) = s \int_1^\infty \psi(x)\, x^{-s-1}\,\mathrm{d}x.$$

### 6.1 Perron 公式与显式公式

在反演上述变换时（Perron 公式），对 $c \gt 1$ 和非整数 $x \gt 1$，可以得到（记 $\psi_0(x) = \frac{1}{2}(\psi(x^+)+\psi(x^-))$，在非整数点就是 $\psi(x)$）：

$$\psi_0(x) = \frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} \left(-\frac{\zeta'(s)}{\zeta(s)}\right) \frac{x^s}{s}\,\mathrm{d}s.$$

这里的核函数机制非常简单：对 $y \gt 0$，积分 $\frac{1}{2\pi i}\int_{c-i\infty}^{c+i\infty} \frac{y^s}{s}\,\mathrm{d}s$ 在 $y \gt 1$ 时等于 $1$（向左闭合围道拾取 $s=0$ 留数），在 $0 \lt y \lt 1$ 时等于 $0$（向右闭合围道无极点）。取 $y = x/n$ 再按 $\Lambda(n)$ 求和，恰好只保留 $n \le x$ 的项！

如果把竖直积分线 $\mathrm{Re}(s) = c$ 往左推过所有极点（这一步需要第 2 章建立的 $\zeta(s)$ 的亚纯延拓和竖直带状区域内的增长估计），留数定理就给出著名的 **Riemann–von Mangoldt 显式公式**：

$$\boxed{\;\psi_0(x) = x - \sum_{\rho} \frac{x^\rho}{\rho} - \ln(2\pi) - \frac{1}{2}\ln(1 - x^{-2}) \qquad (x \gt 1).\;}$$

这里的每一个项都有清晰的留数来源：
1. **$x$**：来自 $\zeta(s)$ 在 $s = 1$ 处的简单极点（$-\zeta'/\zeta$ 留数为 $+1$，乘以 $x^1/1$）。
2. **$-\sum_{\rho} x^\rho/\rho$**：来自 $\zeta(s)$ 在临界带 $0 \le \mathrm{Re}(s) \le 1$ 内的全体**非平凡零点** $\rho = \beta + i\gamma$（按对称配对求和 $\lim_{T\to\infty}\sum_{\lvert\gamma\rvert\le T}$；按重数计入）。
3. **$-\ln(2\pi)$**：来自 $s = 0$ 处的极点，值为 $-\zeta'(0)/\zeta(0) = -\ln(2\pi)$。
4. **$-\frac{1}{2}\ln(1-x^{-2})$**：来自 $\zeta(s)$ 在负偶数 $s = -2m$（$m=1,2,\dots$）处的平凡零点，它们的留数之和为 $\sum_{m=1}^\infty \frac{x^{-2m}}{2m} = -\frac{1}{2}\ln(1-x^{-2})$。

### 6.2 为什么零点实部直接决定素数分布的误差？

观察显式公式中的振荡项 $-x^\rho/\rho$：写 $\rho = \beta + i\gamma$，则

$$\frac{x^\rho}{\rho} = \frac{x^\beta}{\rho}\, e^{i\gamma \ln x}.$$

它的**振幅**是 $x^\beta = x^{\mathrm{Re}(\rho)}$，**频率**（在对数尺度 $\ln x$ 上）是虚部 $\gamma = \mathrm{Im}(\rho)$！
- 这意味着 $\zeta(s)$ 的每个非平凡零点都可以想象成一个“素数波”的泛音：$\mathrm{Im}(\rho)$ 是音高，$\mathrm{Re}(\rho)$ 决定这个泛音随 $x$ 增长得有多快。
- 素数定理 $\psi(x) \sim x$ 的核心难点，就是证明没有零点落在 $\mathrm{Re}(s) = 1$ 上，从而所有波动项 $x^\beta$ 都严格小于主项 $x$。
- 记 $\Theta = \sup\{\mathrm{Re}(\rho)\colon \rho \text{ 为非平凡零点}\}$。由于函数方程（第 2 章）保证若 $\rho$ 是零点则 $1-\rho$ 也是零点，零点总是关于 $\mathrm{Re}(s) = 1/2$ 左右对称的，所以必然有 $\Theta \ge 1/2$。
- 可能的最小振幅正是所有非平凡零点都严格排成一条竖直线 $\mathrm{Re}(s) = 1/2$，即**黎曼猜想（RH）**！

在 RH 成立时，由显式公式（配合零点计数 $N(T) = \#\{\rho\colon 0 \le \mathrm{Im}(\rho) \le T\} \sim \frac{T}{2\pi}\ln T$ 估计截断求和 $\sum_{|\gamma|\le T} \frac{1}{|\rho|} = O(\ln^2 T)$ 并取 $T = x$），von Koch（1901）证明了：

$$\psi(x) - x = O\!\left(\sqrt{x}\ln^2 x\right),$$

再利用分部求和从 $\psi(x)$ 回到 $\pi(x)$（去除 $k \ge 2$ 的素数幂贡献 $O(\sqrt{x})$ 并除以 $\ln x$），得到

$$\pi(x) - \mathrm{Li}(x) = O\!\left(\sqrt{x}\ln x\right).$$

反过来，如果 $\pi(x) - \mathrm{Li}(x) = O(\sqrt{x}\ln x)$（甚至哪怕只是 $O(x^{1/2+\varepsilon})$ 对任意 $\varepsilon \gt 0$），通过 Mellin 变换反推就能证明 $-\zeta'(s)/\zeta(s)$ 在 $\mathrm{Re}(s) \gt 1/2$ 上除 $s=1$ 外全纯，从而 $\zeta(s)$ 在 $\mathrm{Re}(s) \gt 1/2$ 无零点，结合对称性推出所有非平凡零点必满足 $\mathrm{Re}(s) = 1/2$。因此：

$$\text{RH} \iff \pi(x) - \mathrm{Li}(x) = O\!\left(\sqrt{x}\ln x\right) \iff \psi(x) - x = O\!\left(x^{1/2+\varepsilon}\right)\;\; (\forall\, \varepsilon \gt 0).$$

从概率直觉看，这恰恰对应“素数的随机性到达了中心极限定理级别的平方根抵消 $\sqrt{x}$”。

---

## 7. 小结

1. $\zeta(s) = \sum_{n=1}^\infty n^{-s}$ 在 $\mathrm{Re}(s) \gt 1$ 上绝对收敛、在 $\mathrm{Re}(s) \ge 1+\delta$ 上一致收敛，是全纯函数，且 $\lim_{\sigma\to 1^+}(\sigma-1)\zeta(\sigma)=1$。
2. 依托算术基本定理与截断余项估计，在 $\mathrm{Re}(s)\gt 1$ 上有欧拉乘积 $\zeta(s) = \prod_{p\in\mathcal{P}}(1-p^{-s})^{-1}$。
3. 欧拉乘积立即推出：素数无穷多、$\sum_p 1/p$ 发散、以及 $\zeta(s)$ 在 $\mathrm{Re}(s)\gt 1$ 上无零点（$\lvert\zeta(s)\rvert \ge \zeta(2\sigma)/\zeta(\sigma) \gt 0$）。
4. 对数导数 $-\zeta'(s)/\zeta(s) = \sum_{n=1}^\infty \Lambda(n)n^{-s}$ 把 $\zeta(s)$ 的零点/极点转化为 Chebyshev 函数 $\psi(x)$ 的母函数极点。
5. 显式公式把 $\psi(x)-x$ 写成对非平凡零点的波动和 $-\sum_\rho x^\rho/\rho$，使黎曼猜想 $\mathrm{Re}(\rho)=1/2$ 等价于平方根级误差估计 $\pi(x)-\mathrm{Li}(x) = O(\sqrt{x}\ln x)$。

下一步在[第 2 章：解析延拓、完备化与函数方程](./02-analytic-continuation-functional-equation.md)中，我们将把 $\zeta(s)$ 的定义域从 $\mathrm{Re}(s)\gt 1$ 延拓到整个复平面，正式进入临界带 $0\le \mathrm{Re}(s)\le 1$。

---

## 自检问题

**1.** 证明：对任意固定的 $\sigma_0 \gt 1$，级数 $\sum_{n=1}^\infty \frac{\ln n}{n^s}$ 在半平面 $\mathrm{Re}(s) \ge \sigma_0$ 上一致收敛，并据此验证 $\zeta'(s) = -\sum_{n=1}^\infty \frac{\ln n}{n^s}$。

<details markdown="1"><summary>点击显示答案</summary>

取 $\varepsilon = \frac{\sigma_0 - 1}{2} \gt 0$。因为 $\lim_{n\to\infty} \frac{\ln n}{n^\varepsilon} = 0$，存在常数 $C \gt 0$ 使得对所有 $n \ge 1$ 都有 $\ln n \le C n^\varepsilon$。于是当 $\mathrm{Re}(s) \ge \sigma_0$ 时：

$$\left\lvert \frac{\ln n}{n^s} \right\rvert = \frac{\ln n}{n^{\mathrm{Re}(s)}} \le \frac{C n^\varepsilon}{n^{\sigma_0}} = \frac{C}{n^{1+\varepsilon}}.$$

由于 $1+\varepsilon \gt 1$，级数 $\sum_{n=1}^\infty C n^{-(1+\varepsilon)}$ 收敛。由 Weierstrass $M$-判别法，$\sum_{n=1}^\infty \frac{\ln n}{n^s}$ 在 $\mathrm{Re}(s)\ge \sigma_0$ 上一致且绝对收敛。又因为 $\frac{\mathrm{d}}{\mathrm{d}s}(n^{-s}) = -(\ln n) n^{-s}$，且原级数在 $\mathrm{Re}(s)\gt 1$ 内一致收敛于紧致子集，全纯函数级数可逐项求导，故 $\zeta'(s) = -\sum_{n=1}^\infty \frac{\ln n}{n^s}$。

</details>

**2.** 仿照欧拉乘积的证明，推导并证明 $1/\zeta(s) = \sum_{n=1}^\infty \mu(n)n^{-s}$ 在 $\mathrm{Re}(s)\gt 1$ 上成立，其中 $\mu(n)$ 是 Möbius 函数。

<details markdown="1"><summary>点击显示答案</summary>

对 $\mathrm{Re}(s)\gt 1$，由定理 3.1 取倒数得

$$\frac{1}{\zeta(s)} = \lim_{X\to\infty} \prod_{p\le X} (1 - p^{-s}).$$

展开有限乘积 $\prod_{p\le X}(1-p^{-s})$ 时，对每个素数 $p \le X$ 我们只能在 $1$ 和 $-p^{-s}$ 中二选一。因此展开后出现的恰好是所有素因子 $\le X$ 且**无平方因子**的正整数 $n$（记该集合为 $Q_X$），若 $n = p_1\cdots p_r$ 为 $r$ 个不同素数之积，则对应系数为 $(-1)^r = \mu(n)$。故

$$\prod_{p\le X} (1 - p^{-s}) = \sum_{n \in Q_X} \frac{\mu(n)}{n^s}.$$

另一方面，对于所有正整数 $n$ 均有 $|\mu(n)| \le 1$，因此 $\sum_{n=1}^\infty \mu(n)n^{-s}$ 在 $\mathrm{Re}(s)\gt 1$ 上绝对收敛。由于所有无平方因子的 $n \le X$ 都在 $Q_X$ 中，而含平方因子的 $n$ 满足 $\mu(n)=0$，故

$$\left\lvert \sum_{n=1}^\infty \frac{\mu(n)}{n^s} - \prod_{p\le X}(1-p^{-s}) \right\rvert = \left\lvert \sum_{n\notin Q_X} \frac{\mu(n)}{n^s} \right\rvert \le \sum_{n \gt X} \frac{1}{n^\sigma} \xrightarrow{X\to\infty} 0.$$

这就证明了 $1/\zeta(s) = \sum_{n=1}^\infty \mu(n)n^{-s}$。

</details>

**3.** 设 $\mathcal{P}_1$ 是某个素数子集。假设已知 $\prod_{p\in\mathcal{P}_1} (1 - p^{-s})^{-1}$ 在 $s \to 1^+$ 时趋于 $+\infty$，能否推出 $\sum_{p\in\mathcal{P}_1} \frac{1}{p} = +\infty$？请给出完整证明。

<details markdown="1"><summary>点击显示答案</summary>

可以。对实数 $\sigma \gt 1$，记 $P(\sigma) = \prod_{p\in\mathcal{P}_1}(1-p^{-\sigma})^{-1}$（由于被 $\zeta(\sigma)$ 控制，该乘积在 $\sigma \gt 1$ 上收敛）。取自然对数得

$$\ln P(\sigma) = \sum_{p\in\mathcal{P}_1} \sum_{k=1}^\infty \frac{1}{k p^{k\sigma}} = \sum_{p\in\mathcal{P}_1} \frac{1}{p^\sigma} + R_1(\sigma),$$

其中高次余项满足

$$0 \le R_1(\sigma) \le \sum_{p\in\mathcal{P}} \sum_{k=2}^\infty \frac{1}{k p^{k\sigma}} \le \sum_{p\in\mathcal{P}} \frac{1}{p^2} \lt 1.$$

因此 $\sum_{p\in\mathcal{P}_1} \frac{1}{p} \ge \sum_{p\in\mathcal{P}_1} \frac{1}{p^\sigma} \ge \ln P(\sigma) - 1$。因为 $P(\sigma) \to +\infty$（$\sigma \to 1^+$），有 $\ln P(\sigma) - 1 \to +\infty$，所以 $\sum_{p\in\mathcal{P}_1} \frac{1}{p} = +\infty$。事实上，这正是第 3 章证明 Dirichlet 算术级数定理中“某同余类下素数倒数之和发散”的核心逻辑。

</details>

**4.** 试验证恒等式 $\sum_{d\mid n} \Lambda(d) = \ln n$，并由此说明为什么 $\zeta(s) \cdot \left(-\frac{\zeta'(s)}{\zeta(s)}\right) = -\zeta'(s)$。

<details markdown="1"><summary>点击显示答案</summary>

将 $n$ 做素因子分解 $n = \prod_{i=1}^r p_i^{a_i}$（$a_i \ge 1$）。只有形如 $d = p_i^k$（$1 \le k \le a_i$）的因子才满足 $\Lambda(d) \neq 0$，且其值为 $\ln p_i$。因此

$$\sum_{d\mid n} \Lambda(d) = \sum_{i=1}^r \sum_{k=1}^{a_i} \Lambda(p_i^k) = \sum_{i=1}^r a_i \ln p_i = \ln\!\left(\prod_{i=1}^r p_i^{a_i}\right) = \ln n.$$

在 $\mathrm{Re}(s)\gt 1$ 上，将两个绝对收敛的 Dirichlet 级数 $\zeta(s) = \sum_{m=1}^\infty m^{-s}$ 与 $-\frac{\zeta'(s)}{\zeta(s)} = \sum_{d=1}^\infty \Lambda(d)d^{-s}$ 相乘（Dirichlet 卷积，令 $n = md$）：

$$\zeta(s) \left(-\frac{\zeta'(s)}{\zeta(s)}\right) = \sum_{n=1}^\infty \left(\sum_{d\mid n} 1 \cdot \Lambda(d)\right) \frac{1}{n^s} = \sum_{n=1}^\infty \frac{\ln n}{n^s} = -\zeta'(s).$$

这也反向验证了 $-\frac{\zeta'(s)}{\zeta(s)} = \sum_{n=1}^\infty \Lambda(n)n^{-s}$ 的系数必须满足 $\sum_{d\mid n}\Lambda(d) = \ln n$，从而唯一确定了 von Mangoldt 函数。

</details>

**5.** 若 $\zeta(s)$ 的前两个非平凡零点在 $\mathrm{Re}(s)=1/2$ 上为 $\rho_1 = \frac{1}{2} + i\gamma_1$ 和 $\bar{\rho}_1 = \frac{1}{2} - i\gamma_1$（其中 $\gamma_1 \approx 14.1347$），试把它们对显式公式 $\psi_0(x)$ 的贡献合并成一个实数三角函数表达式，并指出它的振幅和关于 $u = \ln x$ 的振荡角频率。

<details markdown="1"><summary>点击显示答案</summary>

将这一对共轭零点相加：

$$-\left(\frac{x^{\rho_1}}{\rho_1} + \frac{x^{\bar{\rho}_1}}{\bar{\rho}_1}\right) = -2\,\mathrm{Re}\!\left(\frac{x^{1/2 + i\gamma_1}}{\frac{1}{2} + i\gamma_1}\right).$$

写出 $\frac{1}{2} + i\gamma_1 = r_1 e^{i\theta_1}$，其中 $r_1 = \lvert\rho_1\rvert = \sqrt{\frac{1}{4} + \gamma_1^2}$，$\theta_1 = \arctan(2\gamma_1)$。又 $x^{1/2+i\gamma_1} = \sqrt{x}\, e^{i\gamma_1 \ln x}$，于是

$$-\left(\frac{x^{\rho_1}}{\rho_1} + \frac{x^{\bar{\rho}_1}}{\bar{\rho}_1}\right) = -\frac{2\sqrt{x}}{\sqrt{\frac{1}{4} + \gamma_1^2}} \cos(\gamma_1 \ln x - \theta_1).$$

因此这一对零点贡献了一个关于 $u = \ln x$ 的余弦波：其振幅随 $x$ 按 $\frac{2\sqrt{x}}{\lvert\rho_1\rvert}$ 增长，角频率正是虚部 $\gamma_1 \approx 14.1347$，初相位为 $-\arctan(2\gamma_1)$。

</details>

---

## 参考

- Iwaniec & Kowalski, *Analytic Number Theory*, 第 1 章（1.1–1.3 节：Dirichlet 级数与欧拉乘积）与第 5 章（显式公式）。
- Apostol, *Introduction to Analytic Number Theory*, 第 11 章（Dirichlet 级数、欧拉乘积与 von Mangoldt 函数）与第 13 章（素数定理导论）。
- Davenport, *Multiplicative Number Theory*, 第 17 章（$\psi(x)$ 的显式公式）。
- Edwards, *Riemann's Zeta Function*, 第 1 章（Riemann 1859 年原始论文导读与素数计数公式）。
