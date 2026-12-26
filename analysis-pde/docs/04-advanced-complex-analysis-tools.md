# 复分析进阶工具：三线定理、Jensen 公式与 Mellin 变换

> 路线图位置：分析与偏微分方程 · 第 4 章
> 前置知识：大学复变函数（Cauchy 积分定理与留数、最大模原理、幂级数展开）、[第 1 章](./01-measure-lebesgue-lp.md)（Tonelli/Fubini 换序与 $L^1$ 可积性）。
> 学习目标：掌握并完整证明解析数论与 $L$-函数理论最核心的四大复分析工具——Pringsheim 正系数定理（支撑 Landau 正性定理）、Hadamard 三线定理（支撑临界带凸性界）、Jensen 公式与 Littlewood 引理（圆盘与矩形盒内的零点计数），以及 Mellin 变换与平滑截断权（显式算出分母 $z(z+1)$）。

---

## 1. 一句话总结

**解析数论里几乎所有把"算术求和"翻译成"$L$-函数复分析"再翻译回"零点与误差界"的魔法，都靠这四把钥匙：Pringsheim 用非负性钉死正实轴奇点，三线定理用两条竖线的界插值整个条带，Jensen 与 Littlewood 把零点个数变成边界 $\log\lvert f\rvert$ 的积分，Mellin 变换则用平滑分母 $z(z+1)$ 让 Perron 换序彻底绝对收敛。**

---

## 2. Pringsheim 正系数定理

在复变函数里，幂级数 $f(z) = \sum_{n=0}^\infty a_n z^n$ 的收敛半径 $R$ 等于原点到最近奇点的距离，但那个奇点**不一定**在正实轴上。反例：$\frac{1}{1+z} = \sum_{n=0}^\infty (-1)^n z^n$ 收敛半径为 $1$，奇点在 $z = -1$，而在 $z = 1$ 处完全解析。

然而一旦要求所有系数 **$a_n \ge 0$**，在正实轴上所有项都"同向叠加"，没有任何相位抵消，奇点就被迫出现在正实点 $z = R$！

### 2.1 定理陈述与完整证明

> **定理（Pringsheim）**：设幂级数 $f(z) = \sum_{n=0}^\infty a_n z^n$ 满足 $a_n \ge 0$（对所有 $n\ge 0$），且收敛半径满足 $0 \lt R \lt \infty$。则正实点 **$z = R$ 必是 $f$ 的奇点**（即 $f$ 不可能解析延拓到任何以 $R$ 为中心的开圆盘 $D(R, \delta)$ 上）。

**证明**（反证法）：假设 $f$ 可以解析延拓到某个开圆盘 $D(R, \delta)$（$\delta \gt 0$）上，且在重叠区 $D(0, R) \cap D(R, \delta)$ 内与原幂级数相等。

**第 1 步（选定圆盘中心与更大半径）**：取一个足够小的正数 $\varepsilon$，满足 $0 \lt \varepsilon \lt \min\!\left(R, \frac{\delta}{3}\right)$，并令

$$x_0 = R - \varepsilon \in (0, R), \qquad r = 2\varepsilon.$$

检查包含关系：对任意 $z \in D(x_0, r)$，由**三角不等式**有

$$\lvert z - R\rvert \le \lvert z - x_0\rvert + \lvert x_0 - R\rvert \lt 2\varepsilon + \varepsilon = 3\varepsilon \lt \delta.$$

因此整个开圆盘 **$D(x_0, r) \subseteq D(R, \delta)$**！由于 $f$ 在 $D(R,\delta)$ 上全纯，它在 $x_0$ 处的 Taylor 级数在 $D(x_0, r)$ 内必然绝对收敛。

**第 2 步（向外迈过 $R$）**：取正实点 $x_1 = x_0 + \frac{3}{2}\varepsilon = R + \frac{1}{2}\varepsilon \gt R$。因为 $\lvert x_1 - x_0\rvert = \frac{3}{2}\varepsilon \lt 2\varepsilon = r$，所以 $x_1 \in D(x_0, r)$，Taylor 级数在 $x_1$ 处收敛：

$$f(x_1) = \sum_{k=0}^\infty \frac{f^{(k)}(x_0)}{k!}\,(x_1 - x_0)^k \lt \infty.$$

**第 3 步（非负二重级数换序）**：注意到 $x_0 \in D(0, R) \cap D(R, \delta)$，解析延拓在 $x_0$ 处的各阶导数恰好等于原幂级数在 $x_0$ 处逐项求导的结果：

$$\frac{f^{(k)}(x_0)}{k!} = \sum_{n=k}^\infty \binom{n}{k} a_n x_0^{n-k}.$$

代入 $f(x_1)$ 的展开式，得到

$$f(x_1) = \sum_{k=0}^\infty \sum_{n=k}^\infty \binom{n}{k} a_n x_0^{n-k} (x_1 - x_0)^k.$$

因为 $a_n \ge 0$、$x_0 \gt 0$、$x_1 - x_0 \gt 0$，**每一项都非负**！由 **Tonelli 定理**（非负二重级数换序，见[第 1 章](./01-measure-lebesgue-lp.md)）和二项式定理，

$$f(x_1) = \sum_{n=0}^\infty a_n \sum_{k=0}^n \binom{n}{k} x_0^{n-k}(x_1 - x_0)^k = \sum_{n=0}^\infty a_n \big(x_0 + (x_1 - x_0)\big)^n = \sum_{n=0}^\infty a_n x_1^n \lt \infty.$$

**第 4 步（导出矛盾）**：对任意 $\lvert z\rvert \lt x_1$，有 $\lvert a_n z^n\rvert \le a_n x_1^n$，故原幂级数在 $D(0, x_1)$ 内收敛，这意味着收敛半径至少为 $x_1 = R + \frac{1}{2}\varepsilon \gt R$，与假设矛盾！证毕。

（另一个经典表述是利用三角不等式 $\lvert f^{(k)}(z_0)\rvert \le f^{(k)}(\lvert z_0\rvert)$ 说明：对于任意满足 $\lvert z_0\rvert = R$ 的边界点，其局部 Taylor 半径绝不大于 $z=R$ 处的局部 Taylor 半径——上面针对 $z=R$ 的直接证明则更加干净利落。）

### 2.2 与数论 Landau 正性定理的无缝衔接

把幂级数 $z^n$ 换成 Dirichlet 级数 $n^{-s} = e^{-s\log n}$，完全平行的 Taylor 展开（以 $\sigma_0 = \sigma_c + \varepsilon$ 为中心，展开到 $\sigma_1 = \sigma_c - \frac{\varepsilon}{2}$）给出 **Landau 正性定理**：若 $a_n \ge 0$ 且 $F(s) = \sum_{n=1}^\infty a_n n^{-s}$ 的收敛横坐标 $\sigma_c$ 有限，则 **$s = \sigma_c$ 必是 $F$ 的奇点**！

这在[数论 02s Perron 公式、无零点区域与 Landau 定理](../../number-theory/docs/02s-pnt-perron-zero-free-landau.md)中直接用来证明：任何非负系数 Dirichlet 级数（例如用 Möbius/Dirichlet 特征构造的辅助级数）只要能在 $\sigma_c$ 左侧找到解析延拓，就一定迫使原级数比预想的更靠左收敛——这正是证明素数误差界 $\Omega_\pm$ 震荡乃至排除某些零点假设的利器。

---

## 3. Hadamard 三线定理

在有界圆盘上，最大模原理告诉我们函数的最大值出现在边界上；在两个同心圆环上，Hadamard 三圆定理告诉我们 $\log M(r)$ 是 $\log r$ 的凸函数。把圆环取对数拉直，就成了在**竖直条带**上极其好用的 **Hadamard 三线定理**！

### 3.1 定理陈述与完整证明

设闭竖条 $S = \{z = \sigma + it \in \mathbb{C} \colon 0 \le \sigma \le 1,\; t \in \mathbb{R}\}$。设函数 $f$ 在 $S$ 上连续、在开条带 $0 \lt \operatorname{Re}(z) \lt 1$ 内全纯，且在 $S$ 上**有界**（$\sup_{z\in S}\lvert f(z)\rvert = B \lt \infty$）。记每条竖线上的上确界为

$$M(\sigma) = \sup_{t\in\mathbb{R}} \lvert f(\sigma + it)\rvert \qquad (0 \le \sigma \le 1).$$

> **定理（Hadamard 三线定理）**：对于所有 $\sigma \in [0, 1]$，有

$$\boxed{\;M(\sigma) \le M(0)^{1-\sigma}\,M(1)^\sigma.\;}$$

（等价地，函数 $\sigma \mapsto \log M(\sigma)$ 在 $[0, 1]$ 上是**凸函数**。）

**证明**：简记 $M_0 = M(0)$，$M_1 = M(1)$。

**先处理平凡/退化情形**：若 $M_0 \gt 0$ 且 $M_1 = 0$（或反之），只需把值为 $0$ 的边界界限先放大成任意小正数 $\eta \gt 0$，套用下面一般情形的证明得到 $M(\sigma) \le M_0^{1-\sigma}\eta^\sigma$，对 $\sigma \in (0, 1]$ 令 $\eta \to 0^+$ 即得 $f \equiv 0$。故以下设 $M_0 \gt 0$ 且 $M_1 \gt 0$。

**第 1 步（指数归一化）**：构造函数

$$g(z) = M_0^{-(1-z)}\,M_1^{-z}\,f(z) = e^{-(1-z)\ln M_0 - z\ln M_1}\,f(z).$$

因为 $\lvert e^{\alpha + i\beta}\rvert = e^\alpha$，所以

$$\lvert g(\sigma + it)\rvert = M_0^{-(1-\sigma)}\,M_1^{-\sigma}\,\lvert f(\sigma + it)\rvert.$$

于是原结论等价于证明 $\lvert g(z)\rvert \le 1$ 对所有 $z\in S$ 成立。从已知条件读出：

- 左边界：$\lvert g(it)\rvert \le M_0^{-1}\cdot M_0 = 1$；
- 右边界：$\lvert g(1 + it)\rvert \le M_1^{-1}\cdot M_1 = 1$；
- 整个条带：$\lvert g(z)\rvert \le B' = \max(M_0^{-1}, M_1^{-1})\,B \lt \infty$。

**第 2 步（引入高斯衰减因子，切出有界矩形）**：由于条带 $S$ 在虚部方向无界，不能直接套用最大模原理。巧妙的办法是乘一个在虚部无穷远处飞速衰减的因子！对任意 $\varepsilon \gt 0$，定义

$$g_\varepsilon(z) = e^{\varepsilon z^2}\,g(z).$$

因为 $\operatorname{Re}(z^2) = \operatorname{Re}((\sigma+it)^2) = \sigma^2 - t^2$，所以

$$\lvert g_\varepsilon(\sigma + it)\rvert = e^{\varepsilon(\sigma^2 - t^2)}\,\lvert g(\sigma + it)\rvert.$$

逐条检查有界矩形 $R_T = \{z \in S \colon \lvert t\rvert \le T\}$ 的四条边：

- 左边 $\sigma = 0$：$\lvert g_\varepsilon(it)\rvert = e^{-\varepsilon t^2}\lvert g(it)\rvert \le 1 \le e^\varepsilon$；
- 右边 $\sigma = 1$：$\lvert g_\varepsilon(1+it)\rvert = e^{\varepsilon(1-t^2)}\lvert g(1+it)\rvert \le e^\varepsilon$；
- 上下边 $t = \pm T$：因 $\sigma^2 \le 1$，有 $\lvert g_\varepsilon(\sigma \pm iT)\rvert \le e^{\varepsilon(1 - T^2)}\,B'$。只要选 $T$ 充分大（使 $e^{-\varepsilon T^2} B' \le 1$），上下边同样满足 $\lvert g_\varepsilon(\sigma\pm iT)\rvert \le e^\varepsilon$！

**第 3 步（最大模原理与取极限）**：对有界矩形 $R_T$ 应用**最大模原理**，其内每一点都满足 $\lvert g_\varepsilon(z)\rvert \le e^\varepsilon$。固定任意 $z = \sigma + it \in S$，选 $T \gt \lvert t\rvert$ 且足够大，便得到

$$\lvert g(\sigma + it)\rvert\,e^{\varepsilon(\sigma^2 - t^2)} = \lvert g_\varepsilon(\sigma + it)\rvert \le e^\varepsilon \implies \lvert g(\sigma + it)\rvert \le e^{\varepsilon(1 - \sigma^2 + t^2)}.$$

保持 $z = \sigma + it$ 固定，令 $\varepsilon \to 0^+$，右端趋于 $1$，从而 $\lvert g(\sigma + it)\rvert \le 1$！换回 $f$ 即得 $\lvert f(\sigma + it)\rvert \le M_0^{1-\sigma} M_1^\sigma$。证毕。

### 3.2 一般条带与数论凸性界

把变量线性换为 $w = \frac{z - \sigma_0}{\sigma_1 - \sigma_0}$，三线定理立刻推广到任意竖条 $\sigma_0 \le \operatorname{Re}(z) \le \sigma_1$：

$$M(\sigma) \le M(\sigma_0)^{\frac{\sigma_1 - \sigma}{\sigma_1 - \sigma_0}}\,M(\sigma_1)^{\frac{\sigma - \sigma_0}{\sigma_1 - \sigma_0}}.$$

> **注记（Phragmén–Lindelöf 凸性界）**：实际应用中的 $L$-函数如 $\zeta(s)$ 在临界带 $0\le \sigma\le 1$ 内并非有界，而是多项式增长（比如 $\lvert \zeta(s)\rvert \ll (1+\lvert t\rvert)^A$）。只需在证明前先除以一个在条带内非零且匹配边界增长率的因子（例如 $(s+2)^{-A}$），就可推广成 **Phragmén–Lindelöf 凸性原则**，直接给出 $\lvert\zeta(\sigma + it)\rvert \ll_\varepsilon \lvert t\rvert^{\frac{1-\sigma}{2}+\varepsilon}$（临界线上 $\lvert\zeta(1/2+it)\rvert \ll_\varepsilon \lvert t\rvert^{1/4+\varepsilon}$）。这正是[数论 03s 二次扭转零密度](../../number-theory/docs/03s-mobius-reciprocity-zero-density.md)里控制垂直线矩积分的标配工具。

---

## 4. Jensen 公式与 Littlewood 引理

知道函数在边界上有界还不够；解析数论最关心的问题是：**某块区域里到底有多少个零点？** Jensen 公式（针对圆盘）和 Littlewood 引理（针对矩形）把"看不见的内部零点"精准地翻译成"边界上 $\log\lvert f\rvert$ 的积分"。

### 4.1 Jensen 公式（完整推导）

> **定理（Jensen 公式）**：设 $f$ 在闭圆盘 $\overline{D(0, R)}$ 上全纯，$f(0) \ne 0$，且在开圆盘 $D(0, R)$ 内的全部零点（按重数计）为 $a_1, a_2, \dots, a_N$，圆周 $\lvert z\rvert = R$ 上无零点。则

$$\boxed{\;\log\lvert f(0)\rvert + \sum_{k=1}^N \log\frac{R}{\lvert a_k\rvert} = \frac{1}{2\pi}\int_0^{2\pi} \log\lvert f(Re^{i\theta})\rvert\,\mathrm{d}\theta.\;}$$

**证明**：核心想法是乘除一个**在圆周上模长恒为 $1$** 的有理函数，把圆盘里的零点全部"抠掉"而不改变边界模长！

对每个零点 $a_k$（$\lvert a_k\rvert \lt R$），定义 **Blaschke 因子**

$$B_k(z) = \frac{R(z - a_k)}{R^2 - \overline{a_k}\,z}.$$

核验它的三条绝妙性质：

1. **全纯性与零点**：分母零点在 $z = R^2/\overline{a_k}$，模长为 $R^2/\lvert a_k\rvert \gt R$（若 $a_k=0$ 则 $B_k(z) = z/R$），在闭圆盘外，因此 $B_k$ 在 $\overline{D(0,R)}$ 上全纯且只在 $a_k$ 有一个单零点；
2. **圆周上模长为 $1$**：当 $\lvert z\rvert = R$ 时有 $z\overline{z} = R^2$，故

$$\lvert B_k(z)\rvert = \frac{R\lvert z - a_k\rvert}{\lvert z\overline{z} - \overline{a_k}\,z\rvert} = \frac{R\lvert z - a_k\rvert}{\lvert z\rvert\,\lvert\overline{z - a_k}\rvert} = \frac{R\lvert z - a_k\rvert}{R\lvert z - a_k\rvert} = 1;$$

3. **原点取值**：$\lvert B_k(0)\rvert = \frac{\lvert a_k\rvert}{R}$。（注意：若 $f$ 在原点有零点，本定理已假设 $f(0) \ne 0$，故所有 $\lvert a_k\rvert \gt 0$。）

现在定义商函数

$$g(z) = \frac{f(z)}{\prod_{k=1}^N B_k(z)}.$$

所有零点被精确抵消，故 $g$ 在包含 $\overline{D(0,R)}$ 的某稍大开圆盘（单连通）上**全纯且处处非零**！因此存在一个全纯的对数函数 $h(z) = \log g(z)$，满足 $\operatorname{Re} h(z) = \log\lvert g(z)\rvert$。由 Cauchy 积分公式：

$$h(0) = \frac{1}{2\pi i}\oint_{\lvert z\rvert = R} \frac{h(z)}{z}\,\mathrm{d}z = \frac{1}{2\pi}\int_0^{2\pi} h(Re^{i\theta})\,\mathrm{d}\theta.$$

两边取实部：

$$\log\lvert g(0)\rvert = \frac{1}{2\pi}\int_0^{2\pi} \log\lvert g(Re^{i\theta})\rvert\,\mathrm{d}\theta.$$

在右端，因 $\lvert B_k(Re^{i\theta})\rvert = 1$，有 $\lvert g(Re^{i\theta})\rvert = \lvert f(Re^{i\theta})\rvert$；在左端，

$$\log\lvert g(0)\rvert = \log\lvert f(0)\rvert - \sum_{k=1}^N \log\lvert B_k(0)\rvert = \log\lvert f(0)\rvert + \sum_{k=1}^N \log\frac{R}{\lvert a_k\rvert}.$$

代入即得 Jensen 公式！证毕。（若圆周 $\lvert z\rvert = R$ 上有零点 $R e^{i\theta_j}$，只需把对应的因子 $(z - Re^{i\theta_j})$ 提出并验证 $\frac{1}{2\pi}\int_0^{2\pi}\log\lvert 1 - e^{i(\theta-\theta_j)}\rvert\,\mathrm{d}\theta = 0$——这是个绝对收敛的 Lebesgue 积分——公式依然精确成立！）

**简单算例核验**：取 $f(z) = z - c$（$0 \lt \lvert c\rvert \lt R$）。唯一零点 $a_1 = c$，$\lvert f(0)\rvert = \lvert c\rvert$。左边 $= \log\lvert c\rvert + \log(R/\lvert c\rvert) = \log R$；右边是 $\frac{1}{2\pi}\int_0^{2\pi}\log\lvert Re^{i\theta} - c\rvert\,\mathrm{d}\theta$，而由 $\log\lvert 1 - (c/R)e^{-i\theta}\rvert = \operatorname{Re}\!\left(-\sum_{n\ge 1}\frac{(c/R)^n}{n}e^{-in\theta}\right)$ 逐项积分全为 $0$，故右边同样精确等于 $\log R$！

**直接推论（圆盘零点计数上界）**：记 $n(r)$ 为闭圆盘 $\overline{D(0,r)}$（$0 \lt r \lt R$）内的零点个数，$M(R) = \max_{\lvert z\rvert = R}\lvert f(z)\rvert$。因为每个 $\lvert a_k\rvert \le r$ 的零点都贡献 $\log(R/\lvert a_k\rvert) \ge \log(R/r) \gt 0$，其余项也全非负，Jensen 公式立刻给出

$$n(r)\,\log\frac{R}{r} \le \sum_{k=1}^N \log\frac{R}{\lvert a_k\rvert} = \frac{1}{2\pi}\int_0^{2\pi} \log\frac{\lvert f(Re^{i\theta})\rvert}{\lvert f(0)\rvert}\,\mathrm{d}\theta \le \log\frac{M(R)}{\lvert f(0)\rvert}.$$

特别取 $R = 2r$ 时，立即得到经典的零点个数上界：

$$\boxed{\;n(r) \le \frac{1}{\log 2}\log\frac{M(2r)}{\lvert f(0)\rvert}.\;}$$

只需知道函数在稍大圆周上的最大模，就能立即卡死内部零点个数！

### 4.2 Littlewood 引理与矩形盒内零点计数

$L$-函数在竖直临界带里活动，用矩形 $\mathcal{R} = [\sigma_0, \sigma_1] \times [T_1, T_2]$ 框零点比用圆盘自然得多。**Littlewood 引理**正是 Jensen 公式的矩形版！

> **定理（Littlewood 引理）**：设 $f$ 在闭矩形 $\mathcal{R} = [\sigma_0, \sigma_1] \times [T_1, T_2]$ 上全纯，且在边界 $\partial\mathcal{R}$ 上无零点（特别地在右边界 $\sigma = \sigma_1$ 上非零）。列出 $\mathcal{R}$ 内全部零点（按重数计）为 $\rho = \beta + i\gamma$。选取从每个零点 $\rho$ 水平向左切到 $\sigma_0 + i\gamma$ 的割缝，在割开后的单连通域上定出全纯支 $\log f(z)$。则

$$\boxed{\;2\pi \sum_{\rho \in \mathcal{R}} (\beta - \sigma_0) = \int_{T_1}^{T_2} \log\lvert f(\sigma_0 + it)\rvert\,\mathrm{d}t - \int_{T_1}^{T_2} \log\lvert f(\sigma_1 + it)\rvert\,\mathrm{d}t + \int_{\sigma_0}^{\sigma_1} \arg f(\sigma + iT_2)\,\mathrm{d}\sigma - \int_{\sigma_0}^{\sigma_1} \arg f(\sigma + iT_1)\,\mathrm{d}\sigma.\;}$$

**完整推导**：把矩形 $\mathcal{R}$ 沿每个零点 $\rho = \beta + i\gamma$ 向左水平切开（若两个零点同虚部，合并为同一条割缝按重数计），得到的区域 $\mathcal{R}'$ 上 $\log f(z)$ 单值全纯。由 Cauchy 积分定理，外边界 $\partial\mathcal{R}$（逆时针）的积分与各条割缝（按保持 $\mathcal{R}'$ 在左侧的方向，即**顺时针**）的积分之和为 $0$：

$$\oint_{\partial\mathcal{R}} \log f(z)\,\mathrm{d}z = -\sum_{\rho\in\mathcal{R}} \oint_{\text{slit}(\rho),\,\text{CW}} \log f(z)\,\mathrm{d}z.$$

**计算每条割缝的贡献**：沿割缝顺时针走，是从 $\sigma_0+i\gamma$ 沿着割缝**上方**向右走到 $\rho$（$\mathrm{d}z = +\mathrm{d}\sigma$），绕过 $\rho$（无穷小圆弧积分趋于 $0$），再沿着割缝**下方**向左走回 $\sigma_0+i\gamma$（$\mathrm{d}z = -\mathrm{d}\sigma$）。对于单零点 $\rho$，从上方绕过右侧走到下方是顺时针绕 $\rho$ 一圈，辐角减少 $2\pi$，即 $\log f\big|_{\text{above}} - \log f\big|_{\text{below}} = +2\pi i$！因此（按重数计）

$$-\oint_{\text{slit}(\rho),\,\text{CW}} \log f(z)\,\mathrm{d}z = -\int_{\sigma_0}^\beta \big(\log f\big|_{\text{above}} - \log f\big|_{\text{below}}\big)\,\mathrm{d}\sigma = -2\pi i\,(\beta - \sigma_0).$$

**计算外边界 $\partial\mathcal{R}$ 四条边的虚部**（$\log f = \log\lvert f\rvert + i\arg f$）：

- 右边（$z = \sigma_1 + it$，$t\colon T_1\to T_2$，$\mathrm{d}z = i\,\mathrm{d}t$）：虚部 $= +\int_{T_1}^{T_2} \log\lvert f(\sigma_1 + it)\rvert\,\mathrm{d}t$；
- 上边（$z = \sigma + iT_2$，$\sigma\colon \sigma_1\to \sigma_0$，$\mathrm{d}z = \mathrm{d}\sigma$）：虚部 $= -\int_{\sigma_0}^{\sigma_1} \arg f(\sigma + iT_2)\,\mathrm{d}\sigma$；
- 左边（$z = \sigma_0 + it$，$t\colon T_2\to T_1$，$\mathrm{d}z = i\,\mathrm{d}t$）：虚部 $= -\int_{T_1}^{T_2} \log\lvert f(\sigma_0 + it)\rvert\,\mathrm{d}t$；
- 下边（$z = \sigma + iT_1$，$\sigma\colon \sigma_0\to \sigma_1$，$\mathrm{d}z = \mathrm{d}\sigma$）：虚部 $= +\int_{\sigma_0}^{\sigma_1} \arg f(\sigma + iT_1)\,\mathrm{d}\sigma$。

两边同取虚部再整体乘 $-1$，立刻得到 Littlewood 引理！（若 $f$ 还有极点，只需把极点视作负重数零点即可。）

**如何给出矩形盒内零点计数上界？** 记 $N(\sigma; T_1, T_2)$ 为子矩形 $[\sigma, \sigma_1] \times [T_1, T_2]$ 内的零点个数（其中 $\sigma_0 \lt \sigma \lt \sigma_1$）。因为每个满足 $\beta \ge \sigma$ 的零点都贡献 $\beta - \sigma_0 \ge \sigma - \sigma_0 \gt 0$，其余项非负，直接截断左端求和：

$$2\pi(\sigma - \sigma_0)\,N(\sigma; T_1, T_2) \le 2\pi \sum_{\rho\in\mathcal{R}}(\beta - \sigma_0) = \int_{T_1}^{T_2}\log\frac{\lvert f(\sigma_0+it)\rvert}{\lvert f(\sigma_1+it)\rvert}\,\mathrm{d}t + \int_{\sigma_0}^{\sigma_1}\big(\arg f(\sigma+iT_1) - \arg f(\sigma+iT_2)\big)\,\mathrm{d}\sigma.$$

**直观比较**：Jensen 公式给出圆盘上的逐点上界（配合 $L$-函数在 $\sigma_1 \gt 1$ 处的下界 $\lvert f\rvert \ge c \gt 0$ 可以数单个高度窗口内的零点）；Littlewood 引理则把**整个高度区间 $[T_1, T_2]$** 上的零点个数直接和左边界 $\sigma_0$ 上的**积分平均值** $\int_{T_1}^{T_2}\log\lvert f(\sigma_0+it)\rvert\,\mathrm{d}t$ 挂钩——结合 Jensen 不等式 $\frac{1}{T}\int \log\lvert g\rvert \le \log\left(\frac{1}{T}\int\lvert g\rvert\right)$，就能用均值定理控制大范围零点密度（正是[数论 03s 二次扭转零密度](../../number-theory/docs/03s-mobius-reciprocity-zero-density.md)的核心套路）。

---

## 5. Mellin 变换与平滑权

### 5.1 定义与与 Fourier 变换的关系

对定义在 $(0, \infty)$ 上的适当函数 $f(t)$，其 **Mellin 变换**定义为

$$\mathcal{M}[f](z) = \int_0^\infty f(t)\,t^{z-1}\,\mathrm{d}t.$$

它并不是什么新发明：作变量代换 $t = e^{-u}$（$u \in \mathbb{R}$，$\frac{\mathrm{d}t}{t} = -\mathrm{d}u$）并写 $z = c + i\tau$，就变成了标准 Fourier 变换：

$$\mathcal{M}[f](c + i\tau) = \int_{-\infty}^\infty \big(f(e^{-u}) e^{-cu}\big)\,e^{-iu\tau}\,\mathrm{d}u.$$

直接抄 Fourier 逆变换公式，立即得到 **Mellin 逆变换**（沿竖直线 $\operatorname{Re}(z) = c$ 积分，记作 $\int_{(c)}$）：

$$\boxed{\;f(t) = \frac{1}{2\pi i}\int_{c - i\infty}^{c + i\infty} \mathcal{M}[f](z)\,t^{-z}\,\mathrm{d}z.\;}$$

| 原函数 $f(t)$ | Mellin 变换 $\mathcal{M}[f](z)$ | 收敛带 |
| --- | --- | --- |
| $f(t/y)$（$y \gt 0$ 伸缩） | $y^z\,\mathcal{M}[f](z)$ | 与 $f$ 相同 |
| $t^\alpha f(t)$（幂次平移） | $\mathcal{M}[f](z + \alpha)$ | 原收敛带左移 $\alpha$ |
| $e^{-t}$ | $\Gamma(z)$ | $\operatorname{Re}(z) \gt 0$ |
| 锐截断 $\mathbf{1}_{(0, y]}(t)$ | $\dfrac{y^z}{z}$ | $\operatorname{Re}(z) \gt 0$ |
| 平滑权 $\left(1 - \dfrac{t}{y}\right)_+$ | $\dfrac{y^z}{z(z+1)}$ | $\operatorname{Re}(z) \gt 0$ |
| 平滑权 $\left(\dfrac{1}{t} - \dfrac{1}{y}\right)_+$ | $\dfrac{y^{z-1}}{z(z-1)}$ | $\operatorname{Re}(z) \gt 1$ |

（这里 $u_+ = \max(u, 0)$ 表示正部函数。）

### 5.2 显式计算平滑截断权与分母 $z(z+1)$

**为什么要平滑截断？** 在数论中，我们想求部分和 $\sum_{n\le y} a_n$。若直接用锐指示函数 $w_0(t) = \mathbf{1}_{(0, y]}(t)$，它的 Mellin 变换是 $\frac{y^z}{z}$——沿竖线 $\operatorname{Re}(z) = c$，模长像 $O(1/\lvert\tau\rvert)$ 衰减，**不是 $L^1$ 可积的**！不能放心地把 Dirichlet 级数求和与竖线积分交换（需要手工截断高度 $T$ 并估尾项，即经典 Perron 公式）。

换成线性斜坡平滑权，衰减立刻从 $1/\lvert z\rvert$ 升级为 $1/\lvert z\rvert^2 \in L^1(c + i\mathbb{R})$！

**计算 1**：令 $w_1(t) = \left(1 - \frac{t}{y}\right)_+$（$y \gt 0$）。对 $\operatorname{Re}(z) \gt 0$ 直接积分：

$$\mathcal{M}[w_1](z) = \int_0^y \left(1 - \frac{t}{y}\right) t^{z-1}\,\mathrm{d}t = \int_0^y \left(t^{z-1} - \frac{t^z}{y}\right)\mathrm{d}t = \left[\frac{t^z}{z} - \frac{t^{z+1}}{y(z+1)}\right]_0^y = y^z\left(\frac{1}{z} - \frac{1}{z+1}\right) = \frac{y^z}{z(z+1)}.$$

（下限 $t=0$ 处因 $\operatorname{Re}(z) \gt 0$ 而 $\lvert t^z\rvert = t^{\operatorname{Re}(z)} \to 0$，收敛干净利落！）

**反向留数核验**（顺便体验逆 Mellin 变换如何把连续积分还原为分段函数）：对任意 $c \gt 0$ 与 $t \gt 0$，考察

$$I(t) = \frac{1}{2\pi i}\int_{c - i\infty}^{c + i\infty} \frac{(y/t)^z}{z(z+1)}\,\mathrm{d}z.$$

- 当 $t \gt y$ 时，底数 $y/t \lt 1$，在右半平面 $\operatorname{Re}(z) \gt c$ 上 $\lvert (y/t)^z\rvert = (y/t)^{\operatorname{Re}(z)}$ 衰减。向右闭合大圆弧，内部无极点，故 $I(t) = 0$。
- 当 $0 \lt t \lt y$ 时，底数 $y/t \gt 1$，在左半平面 $\operatorname{Re}(z) \lt c$ 上 $\lvert (y/t)^z\rvert$ 衰减。向左闭合大圆弧，内部恰好抓到两个单极点 $z = 0$ 与 $z = -1$！由留数定理：

$$I(t) = \operatorname{Res}_{z=0}\frac{(y/t)^z}{z(z+1)} + \operatorname{Res}_{z=-1}\frac{(y/t)^z}{z(z+1)} = \frac{1}{1} + \frac{(y/t)^{-1}}{-1} = 1 - \frac{t}{y}.$$

合起来恰好就是 $I(t) = \left(1 - \frac{t}{y}\right)_+$！

**计算 2**：令 $w_2(t) = \left(\frac{1}{t} - \frac{1}{y}\right)_+ = \frac{1}{t}\left(1 - \frac{t}{y}\right)_+$（$y \gt 0$）。对 $\operatorname{Re}(z) \gt 1$ 直接积分（也可直接套用表格里的幂次平移 $\mathcal{M}[t^{-1} w_1](z) = \mathcal{M}[w_1](z - 1)$）：

$$\mathcal{M}[w_2](z) = \int_0^y \left(\frac{1}{t} - \frac{1}{y}\right) t^{z-1}\,\mathrm{d}t = \int_0^y \left(t^{z-2} - \frac{t^{z-1}}{y}\right)\mathrm{d}t = \left[\frac{t^{z-1}}{z-1} - \frac{t^z}{y z}\right]_0^y = y^{z-1}\left(\frac{1}{z-1} - \frac{1}{z}\right) = \frac{y^{z-1}}{z(z-1)}.$$

**对接数论中的 $1/n - 1/y$ 与分母 $z(z+1)$**：假设 Dirichlet 级数 $F(s) = \sum_{n=1}^\infty a_n n^{-s}$ 在 $\operatorname{Re}(s) \gt \sigma_a$ 绝对收敛。取 $c \gt \max(0, \sigma_a - 1)$，利用 $w_2(n) = \frac{1}{n} w_1(n)$ 并对 $w_1$ 的逆 Mellin 积分（这里 $\frac{1}{\lvert z(z+1)\rvert} = O(\lvert\tau\rvert^{-2}) \in L^1$，配合 $\sum \lvert a_n\rvert n^{-1-c} \lt \infty$，合法调用[第 1 章](./01-measure-lebesgue-lp.md)的 **Fubini 定理**！）换序：

$$\boxed{\;\sum_{n \le y} a_n \left(\frac{1}{n} - \frac{1}{y}\right) = \sum_{n=1}^\infty \frac{a_n}{n}\left(1 - \frac{n}{y}\right)_+ = \frac{1}{2\pi i}\int_{c - i\infty}^{c + i\infty} F(1 + z)\,\frac{y^z}{z(z+1)}\,\mathrm{d}z.\;}$$

（从 $w_2$ 的 Mellin 变换 $\frac{y^{s-1}}{s(s-1)}$ 出发，只需做平移代换 $s = 1 + z$，$\operatorname{Re}(s) = 1 + c \gt 1$，同样落到分母 **$z(z+1)$** 上！）

这就是[数论 02s](../../number-theory/docs/02s-pnt-perron-zero-free-landau.md) 与 [03s](../../number-theory/docs/03s-mobius-reciprocity-zero-density.md) 中**无需手工估尾项**的平滑 Perron 恒等式：比如取 $a_n = \Lambda(n)$（von Mangoldt 函数），$F(1+z) = -\frac{\zeta'}{\zeta}(1+z)$，把竖线 $\operatorname{Re}(z)=c$ 向左推过 $z=0$ 和非平凡零点 $z = \rho - 1$，立刻读出主项 $\log y$ 与关于零点的绝对收敛显式公式！

---

## 6. 小结

- **Pringsheim 定理**：非负系数幂级数在有限收敛圆正实点 $R$ 必有奇性；核心是把 $x_0 = R - \varepsilon$ 处的 Taylor 级数展开到 $x_1 = R + \varepsilon/2$ 并用 Tonelli 交换非负二重级数。Dirichlet 级数版即为 Landau 正性定理。
- **Hadamard 三线定理**：有界竖条带上的全纯函数满足 $M(\sigma) \le M(0)^{1-\sigma} M(1)^\sigma$；关键技巧是乘以高斯衰减因子 $e^{\varepsilon z^2}$ 把无界条带压进有界矩形后用最大模原理。
- **Jensen 公式**用 Blaschke 因子挖去圆盘零点，**Littlewood 引理**用水平割缝积出矩形零点加权和 $2\pi\sum(\beta-\sigma_0)$；二者把内部零点计数转化为边界 $\log\lvert f\rvert$ 的积分。
- **Mellin 变换**是乘性群 $(0,\infty)$ 上的 Fourier 变换；平滑截断权 $(1 - t/y)_+$（以及配合 $F(1+z)$ 的 $(1/n - 1/y)_+$）给出绝对可积的核 $\frac{y^z}{z(z+1)}$，让 Perron 公式的 Fubini 换序彻底严格。

---

## 自检问题

**1.** 举例说明：如果去掉 Pringsheim 定理中"系数 $a_n \ge 0$"的条件（哪怕系数全部是**实数**），定理也会失效。然后再检验：若 $a_n = 0$（对所有奇数 $n$）且 $a_{2k} \ge 0$，收敛半径为 $R$，正实点 $R$ 是否仍有奇点？

<details markdown="1"><summary>点击显示答案</summary>

实系数反例：$f(z) = \frac{1}{1+z^2} = \sum_{k=0}^\infty (-1)^k z^{2k}$。所有系数都是实数（交替为 $\pm 1$），收敛半径 $R = 1$，奇点在 $z = \pm i$，在正实点 $z = 1$ 处完全解析（值为 $1/2$）。更简单的例子是 $f(z) = \frac{1}{1+z} = \sum_{n=0}^\infty (-1)^n z^n$，奇点在 $z = -1$。

对于只有偶次项且 $a_{2k} \ge 0$ 的级数：它仍然满足 Pringsheim 定理的全部条件（因为 $a_n = 0 \ge 0$ 对所有奇数 $n$ 也成立！），所以 $z = R$ 依然必是奇点。不仅如此，因为 $f(-z) = f(z)$ 偶对称，$z = -R$ 也同时是奇点！（一般地，若非零系数只出现在 $n \equiv 0 \pmod{d}$ 中，所有 $d$ 次单位根乘以 $R$ 都是奇点。）

</details>

**2.** 证明：如果一个**整函数** $f(z)$（全复平面全纯）满足：在某条竖条带 $S = \{0\le \operatorname{Re}(z)\le 1\}$ 上有界，且在左边界 $\sigma = 0$ 上恒为 $0$，则 $f(z) \equiv 0$。若去掉"在条带上有界"这个条件，结论是否还成立？请给出反例。

<details markdown="1"><summary>点击显示答案</summary>

由三线定理，已知 $M(0) = 0$ 且 $M(1) = B \lt \infty$（由有界性保证）。对任意 $\eta \gt 0$，因为 $\lvert f(it)\rvert = 0 \le \eta$，在三线定理的证明中用 $\eta$ 代替 $M(0)$，得对所有 $\sigma \in [0, 1]$：

$$\lvert f(\sigma + it)\rvert \le \eta^{1-\sigma} B^\sigma.$$

对任意 $\sigma \in [0, 1)$，有 $1 - \sigma \gt 0$，令 $\eta \to 0^+$ 得 $\lvert f(\sigma + it)\rvert = 0$。故 $f$ 在开条带 $0 \lt \operatorname{Re}(z) \lt 1$ 上恒为 $0$；由全纯函数的**唯一性定理**，$f(z) \equiv 0$ 在整个 $\mathbb{C}$ 上成立！

若去掉"在条带上有界"条件，**三线定理的结论失效**。经典反例是双指数函数 $f(z) = \exp\!\big(\sin(\pi z)\big)$：

- 在左边界 $\sigma = 0$ 上，$\sin(i\pi t) = i\sinh(\pi t)$ 是纯虚数，故 $\lvert f(it)\rvert = 1$ 处处成立；
- 在右边界 $\sigma = 1$ 上，$\sin(\pi + i\pi t) = -i\sinh(\pi t)$ 也是纯虚数，故 $\lvert f(1 + it)\rvert = 1$ 处处成立；
- 但在条带中线 $\sigma = 1/2$ 上，$\sin(\pi/2 + i\pi t) = \cosh(\pi t) \to +\infty$，于是 $\lvert f(1/2 + it)\rvert = e^{\cosh(\pi t)}$ **超指数爆发**！

（另需注意：在题目原有的"左边界 $\sigma = 0$ 整条虚轴上恒为 $0$"条件下，即便不假设有界，由全纯函数的唯一性定理也已直接推出 $f \equiv 0$；上述反例揭示的是为什么三线定理必须要求条带内部有界或至多满足 Phragmén–Lindelöf 增长控制。）

</details>

**3.** 设 $f(z)$ 在 $\overline{D(0, 2)}$ 上全纯，$f(0) = 1$，且 $\max_{\lvert z\rvert = 2} \lvert f(z)\rvert = 8$。利用 Jensen 公式证明：$f$ 在闭圆盘 $\overline{D(0, 1)}$ 内最多有 $3$ 个零点（按重数计），并问："最多 $3$ 个零点"这个上界能否被达到？

<details markdown="1"><summary>点击显示答案</summary>

应用第 4.1 节的圆盘零点计数上界（$r = 1, R = 2$）：

$$n(1)\,\log\frac{2}{1} \le \log\frac{M(2)}{\lvert f(0)\rvert} = \log\frac{8}{1} = \log(2^3) = 3\log 2.$$

两边除以 $\log 2 \gt 0$，立即得到 $n(1) \le 3$。

**能否达到？** 要取等号，需要：(1) 圆盘内所有零点都恰好落在圆周 $\lvert a_k\rvert = 1$ 上，(2) $\lvert f(z)\rvert$ 在 $\lvert z\rvert = 2$ 上恒等于 $8$，(3) 没有其他零点。检查 $f(z) = z^3$：不行，$f(0) = 0$。但取 Blaschke 乘积型的多项式 $f(z) = z^3 - 1$ 呢？$f(0) = -1$（$\lvert f(0)\rvert = 1$），三个零点全在 $\lvert z\rvert = 1$ 上，在 $\lvert z\rvert = 2$ 上 $\max\lvert z^3 - 1\rvert = 9 \gt 8$（因三角不等式在 $z=-2$ 达到 $9$）。

事实上，由 Jensen 公式取等号条件，必须有 $\lvert f(2e^{i\theta})\rvert \equiv 8$（恒为常数！）且所有三个零点都在 $\lvert z\rvert = 1$ 上。由 Blaschke 因子反推，唯一可能的形式（差常数相位）是

$$f(z) = 8 \prod_{k=1}^3 \frac{2(z - a_k)}{4 - \overline{a_k}\,z} \qquad (\lvert a_k\rvert = 1).$$

检查它的原点模长：$\lvert f(0)\rvert = 8 \cdot \left(\frac{2\cdot 1}{4}\right)^3 = 8 \cdot \frac{1}{8} = 1$！而且它的极点全在 $\lvert z\rvert = 4 \gt 2$，所以它在 $\overline{D(0,2)}$ 上**完全全纯**，三个零点都在 $\overline{D(0,1)}$ 内，在 $\lvert z\rvert = 2$ 上模长恒为 $8$！因此上界 **$3$ 是精确可达到的**！

</details>

**4.** 计算二阶平滑权 $w_2(t) = \frac{1}{2}\left(1 - \frac{t}{y}\right)_+^2$（$y \gt 0$）的 Mellin 变换，并说明为什么 $k$ 阶 Riesz 平滑权 $\frac{1}{k!}(1 - t/y)_+^k$ 会给出分母 $z(z+1)\cdots(z+k)$。

<details markdown="1"><summary>点击显示答案</summary>

对 $\operatorname{Re}(z) \gt 0$，利用分部积分计算 $w_2$ 的 Mellin 变换（边界项在 $t=0$ 因 $\operatorname{Re}(z)\gt 0$ 为 $0$，在 $t=y$ 因 $(1-t/y)^2 = 0$ 为 $0$）：

$$\mathcal{M}[w_2](z) = \int_0^y \frac{1}{2}\left(1 - \frac{t}{y}\right)^2 t^{z-1}\,\mathrm{d}t = \left[\frac{1}{2}\left(1-\frac{t}{y}\right)^2 \frac{t^z}{z}\right]_0^y + \frac{1}{y z}\int_0^y \left(1 - \frac{t}{y}\right) t^z\,\mathrm{d}t = \frac{1}{y z}\,\mathcal{M}[w_1](z + 1).$$

代入第 5.2 节算出的 $\mathcal{M}[w_1](z+1) = \frac{y^{z+1}}{(z+1)(z+2)}$，立即得

$$\mathcal{M}[w_2](z) = \frac{1}{y z}\cdot \frac{y^{z+1}}{(z+1)(z+2)} = \frac{y^z}{z(z+1)(z+2)}.$$

对一般的 $k$ 阶 Riesz 权 $W_k(t) = \frac{1}{k!}(1 - t/y)_+^k$，完全同样的分部积分给出递推公式

$$\mathcal{M}[W_k](z) = \frac{1}{y z}\,\mathcal{M}[W_{k-1}](z + 1).$$

结合初值 $\mathcal{M}[W_0](z) = \int_0^y t^{z-1}\,\mathrm{d}t = \frac{y^z}{z}$，数学归纳法立刻给出

$$\mathcal{M}[W_k](z) = \frac{y^z}{z(z+1)\cdots(z+k)} \qquad (\operatorname{Re}(z) \gt 0).$$

（阶数每加 $1$，竖线上的衰减就加速一阶 $O(\lvert z\rvert^{-(k+1)})$，极大改善显式公式中零点求和的收敛性！）

</details>

**5.** 利用 Littlewood 引理直接验证最简单的情形：$f(z) = z$，矩形 $\mathcal{R} = [-1, 2] \times [-1, 1]$。写出左端 $2\pi\sum(\beta - \sigma_0)$ 与右端四项积分的精确值并核对相等。

<details markdown="1"><summary>点击显示答案</summary>

矩形内唯一零点是 $\rho = 0$（即 $\beta = 0$），左边界 $\sigma_0 = -1$，故左端为

$$2\pi(\beta - \sigma_0) = 2\pi(0 - (-1)) = 2\pi.$$

再精确计算右端四条边的积分（取主支 $\arg z \in (-\pi, \pi)$，割缝恰好沿负实轴从 $0$ 到 $-1$）：

1. **左边界** $\sigma_0 = -1$：$\int_{-1}^1 \frac{1}{2}\ln(1+t^2)\,\mathrm{d}t = \left[\frac{t}{2}\ln(1+t^2) - t + \arctan t\right]_{-1}^1 = \ln 2 - 2 + \frac{\pi}{2}$；
2. **右边界** $\sigma_1 = 2$（带负号）：$-\int_{-1}^1 \frac{1}{2}\ln(4+t^2)\,\mathrm{d}t = -\left[\frac{t}{2}\ln(4+t^2) - t + 2\arctan(t/2)\right]_{-1}^1 = -\ln 5 + 2 - 4\arctan\frac{1}{2}$；
3. **上下边界**：因 $\arg(\sigma + i) = \frac{\pi}{2} - \arctan\sigma$ 且 $\arg(\sigma - i) = -\arg(\sigma + i)$，上下两项之和为

$$2\int_{-1}^2 \left(\frac{\pi}{2} - \arctan\sigma\right)\mathrm{d}\sigma = 3\pi - 2\left[\sigma\arctan\sigma - \frac{1}{2}\ln(1+\sigma^2)\right]_{-1}^2$$

$$= 3\pi - 2\left[\left(2\arctan 2 - \frac{1}{2}\ln 5\right) - \left(\frac{\pi}{4} - \frac{1}{2}\ln 2\right)\right] = 3\pi - 4\arctan 2 + \ln 5 + \frac{\pi}{2} - \ln 2.$$

把 (1)、(2)、(3) 全部相加：$\ln 2$、$\ln 5$、$-2+2$ 全部精确抵消！剩下

$$\left(\frac{\pi}{2} + 3\pi + \frac{\pi}{2}\right) - 4\left(\arctan\frac{1}{2} + \arctan 2\right) = 4\pi - 4\cdot\frac{\pi}{2} = 2\pi!$$

与左端精确相等！（这是一种检验 Littlewood 引理符号与系数是否写错的极好自查方法。）

</details>

---

## 参考

- E. M. Stein & R. Shakarchi, *Complex Analysis*（Princeton Lectures in Analysis II）, Ch. 5（Jensen 公式）& Ch. 6（Gamma 函数与 Mellin 变换）& Appendix（Hadamard 三线定理）
- E. C. Titchmarsh, *The Theory of the Riemann Zeta-Function*（2nd ed., rev. D. R. Heath-Brown）, Ch. 4 & §9.9（Littlewood 引理与矩形零点计数）
- H. L. Montgomery & R. C. Vaughan, *Multiplicative Number Theory I: Classical Theory*, Ch. 5（Perron/Mellin 公式）& §15.1（Landau 正性定理）
