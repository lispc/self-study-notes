# 经典素数定理：Perron 公式、无零点区域与 Landau 正性定理

> **路线图位置**：数论与自守形式 第 2 章补充（从解析延拓到素数定理的完整桥梁）
> **前置知识**：[第 1 章：黎曼 $\zeta$ 函数与欧拉乘积](./01-riemann-zeta-euler-product.md)、[第 2 章：解析延拓、完备化与函数方程](./02-analytic-continuation-functional-equation.md)、[复分析进阶工具](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)（Pringsheim 定理、留数与围道积分）
> **学习目标**：掌握 Dirichlet 级数的收敛轴 $\sigma_c$ 与绝对收敛轴 $\sigma_a$ 并证明 $\sigma_c \le \sigma_a \le \sigma_c + 1$；用 Pringsheim 定理完整证明 Landau 正性定理；推导截断 Perron 公式与平滑权 $(1/n - 1/y)_+$ 的围道移线；用 $3 + 4\cos\theta + \cos 2\theta = 2(1+\cos\theta)^2 \ge 0$ 完整证明 $\zeta(1+it)\neq 0$ 并推出定量无零点区域 $\sigma \gt 1 - \frac{c}{\ln(\lvert t\rvert + 2)}$；读懂 Riemann–von Mangoldt 显式公式、经典素数定理（PNT）误差项与固定模等差数列素数定理中的 Siegel 零点效应。

---

## 1. 一句话总结

**经典素数定理的全部机制可以浓缩为一条三步流水线：Perron 公式把素数计数 $\psi(x)$ 翻译成 $-\frac{\zeta'(s)}{\zeta(s)}\frac{x^s}{s}$ 的竖直围道积分；三角不等式 $3+4\cos\theta+\cos 2\theta \ge 0$ 凿出一条无零点区域把围道向左推移；主极点 $s=1$ 吐出 $x$，而全部非平凡零点都严格落在主项的阴影之下。**

---

## 2. Dirichlet 级数的收敛轴 $\sigma_c$ 与绝对收敛轴 $\sigma_a$

形如 $F(s) = \sum_{n=1}^\infty a_n n^{-s}$（$a_n \in \mathbb{C}$，$s = \sigma + it$）的级数称为 **Dirichlet 级数**。与幂级数的“收敛圆盘”不同，它的自然定义域是**右半平面**。

### 2.1 分部求和与两个收敛轴

记部分和 $A(N) = \sum_{n=1}^N a_n$。假设级数在某一点 $s_0$ 处**收敛**，则其尾项 $R_N = \sum_{n=N}^\infty a_n n^{-s_0} \to 0$ 且有界 $\lvert R_N\rvert \le M$。对任意 $s$ 与任意 $1 \le N_1 \lt N_2$，作 Abel 分部求和：

$$\sum_{n=N_1}^{N_2} a_n n^{-s} = \sum_{n=N_1}^{N_2} (R_n - R_{n+1}) n^{-(s-s_0)} = R_{N_1} N_1^{-(s-s_0)} - R_{N_2+1} N_2^{-(s-s_0)} + \sum_{n=N_1+1}^{N_2} R_n\left(n^{-(s-s_0)} - (n-1)^{-(s-s_0)}\right).$$

利用积分估计 $\lvert n^{-z} - (n-1)^{-z}\rvert = \left\lvert z\int_{n-1}^n u^{-z-1}\,\mathrm{d}u\right\rvert \le \frac{\lvert z\rvert}{\mathrm{Re}(z)}\left((n-1)^{-\mathrm{Re}(z)} - n^{-\mathrm{Re}(z)}\right)$，当 $\mathrm{Re}(s) \gt \mathrm{Re}(s_0)$ 时上式关于 $N_1 \to \infty$ 是一致趋于 $0$ 的（在任何角域 $\lvert\arg(s-s_0)\rvert \le \theta \lt \frac{\pi}{2}$ 内甚至一致收敛）。

由此可以定义两个实轴边界（允许取 $\pm\infty$）：

- **条件收敛轴** $\sigma_c = \inf\{\sigma \in \mathbb{R} \colon F(\sigma)\text{ 收敛}\}$：在 $\mathrm{Re}(s) \gt \sigma_c$ 上级数收敛且定义全纯函数，在 $\mathrm{Re}(s) \lt \sigma_c$ 上发散；
- **绝对收敛轴** $\sigma_a = \inf\{\sigma \in \mathbb{R} \colon \sum_{n=1}^\infty \lvert a_n\rvert n^{-\sigma} \lt \infty\}$：在 $\mathrm{Re}(s) \gt \sigma_a$ 上绝对收敛。

### 2.2 定理：$\sigma_c \le \sigma_a \le \sigma_c + 1$ 与极限算例

**定理 2.1**：对任意 Dirichlet 级数，若 $\sigma_c$ 有限，则

$$\boxed{\;\sigma_c \le \sigma_a \le \sigma_c + 1\;}$$

**证明**：左不等式显然，因为绝对收敛必蕴含收敛。

对右不等式，任取 $\varepsilon \gt 0$，置 $s_0 = \sigma_c + \varepsilon$。因 $F(s_0)$ 收敛，通项必有界：存在常数 $M \gt 0$ 使 $\lvert a_n n^{-s_0}\rvert \le M$ 对一切 $n \ge 1$ 成立，即 $\lvert a_n\rvert \le M n^{\sigma_c + \varepsilon}$。于是对任意实数 $\sigma \gt \sigma_c + 1 + 2\varepsilon$，

$$\sum_{n=1}^{\infty} \lvert a_n\rvert n^{-\sigma} \le M \sum_{n=1}^{\infty} n^{-(\sigma - \sigma_c - \varepsilon)} \lt \infty,$$

因为指数 $\sigma - \sigma_c - \varepsilon \gt 1 + \varepsilon \gt 1$。这说明 $\sigma_a \le \sigma_c + 1 + 2\varepsilon$。令 $\varepsilon \to 0^+$ 立得 $\sigma_a \le \sigma_c + 1$。$\square$

**极限差 $1$ 真的能取到吗？** 考察 **Dirichlet $\eta$ 函数**（交错 $\zeta$ 函数）：

$$\eta(s) = \sum_{n=1}^{\infty} \frac{(-1)^{n-1}}{n^s} = \left(1 - 2^{1-s}\right)\zeta(s).$$

- 对 $\sigma = \mathrm{Re}(s) \gt 0$，部分和 $A(N) = \sum_{n=1}^N (-1)^{n-1} \in \{0, 1\}$ 有界，由 Abel 判别法知 $\eta(s)$ 收敛；而 $s = 0$ 时通项 $(-1)^{n-1}$ 不趋于 $0$，发散。故 **$\sigma_c = 0$**。
- 绝对值级数为 $\sum_{n=1}^\infty n^{-\sigma}$，仅在 $\sigma \gt 1$ 时收敛（$\sigma = 1$ 为调和级数发散）。故 **$\sigma_a = 1$**。

两者之差恰好为 $\sigma_a - \sigma_c = 1$！这正是 Dirichlet 级数与幂级数（幂级数收敛圆与绝对收敛圆总是重合）最大的区别之一。

---

## 3. Landau 正性定理

如果 Dirichlet 级数的系数（或 Mellin 积分的被积函数）最终**非负**，它就无法通过正负抵消来“掩盖”发散性——这迫使收敛轴与实轴的交点必须是解析奇点。

**定理 3.1**（Landau 正性定理）：设 $f\colon [1, \infty) \to \mathbb{R}$ 在每个有限区间上可积且满足 $f(t) \ge 0$（对充分大的 $t$ 成立；去掉有限区间不影响奇点位置，故不妨设对所有 $t \ge 1$ 有 $f(t) \ge 0$）。考虑 Mellin 积分

$$F(s) = \int_1^{\infty} f(t)\, t^{-s}\,\mathrm{d}t,$$

设其收敛横坐标 $\sigma_c \in \mathbb{R}$ 有限。则 $F(s)$ **不能**解析延拓到实点 $s = \sigma_c$ 的任何开邻域（即 $\sigma_c$ 必为 $F(s)$ 的奇点）。

（若取离散测度，即得经典级数版：若 $a_n \ge 0$ 且 $\sum a_n n^{-s}$ 的收敛横坐标 $\sigma_c$ 有限，则 $s = \sigma_c$ 必为奇点。）

**证明**（与[复分析进阶工具](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)中的 Pringsheim 定理完全平行）：

反设 $F(s)$ 在 $s = \sigma_c$ 附近全纯。不妨设 $\sigma_c = 0$（否则用 $f(t)t^{-\sigma_c}$ 替代 $f(t)$ 并平移变量 $s \mapsto s + \sigma_c$）。

取实点 $s_1 = 1 \gt 0$。由于 $F(s)$ 在右半平面 $\mathrm{Re}(s) \gt 0$ 上全纯，且在 $s = 0$ 的某个开邻域全纯，因此 $F(s)$ 在以 $s_1 = 1$ 为圆心、半径大于 $1$ 的某个开圆盘 $\lvert s - 1\rvert \lt 1 + 2\delta$（$\delta \gt 0$）内没有奇点！于是 $F(s)$ 在该圆盘内的 Taylor 级数收敛于 $F(s)$；特别地在实点 $s = -\delta$ 处绝对收敛：

$$F(-\delta) = \sum_{k=0}^{\infty} \frac{F^{(k)}(1)}{k!}(-\delta - 1)^k = \sum_{k=0}^{\infty} \frac{(-1)^k F^{(k)}(1)}{k!}(1 + \delta)^k.$$

另一方面，当 $\mathrm{Re}(s) \gt 0$ 时可在积分号下逐次求导（由控制收敛定理保障），得到

$$(-1)^k F^{(k)}(1) = \int_1^{\infty} f(t)\,(\ln t)^k\, t^{-1}\,\mathrm{d}t \ge 0.$$

这就是 Pringsheim 定理的核心结构：以 $z = 1 - s$ 为变量，所有幂级数系数 $\frac{(-1)^k F^{(k)}(1)}{k!} \ge 0$！将它代入 $s = -\delta$（即 $z = 1 + \delta \gt 0$），由于所有项**非负**，由 Tonelli 定理（单调收敛定理）可以无条件交换求和与积分号：

$$\infty \gt F(-\delta) = \sum_{k=0}^{\infty} \int_1^{\infty} f(t)\, t^{-1}\,\frac{((1+\delta)\ln t)^k}{k!}\,\mathrm{d}t = \int_1^{\infty} f(t)\, t^{-1} e^{(1+\delta)\ln t}\,\mathrm{d}t = \int_1^{\infty} f(t)\, t^{\delta}\,\mathrm{d}t.$$

这意味着原积分 $F(s)$ 在 $s = -\delta \lt 0$ 处仍然绝对收敛，与 $\sigma_c = 0$ 的定义矛盾！$\square$

> **注记**：注意它对证明 $\zeta(s)$ 零点分布的启示——由于 $-\frac{\zeta'(s)}{\zeta(s)} = \sum_{n=1}^\infty \Lambda(n) n^{-s}$ 的系数 $\Lambda(n) \ge 0$，它不仅可用于排除无极点时的虚构延拓，还可立即推出 Chebyshev 函数 $\psi(x) - x$ 必须无限次改变符号（因为若 $\psi(x) \le x + C x^\theta$ 最终成立，则 $\int_1^\infty (C t^\theta + t - \psi(t)) t^{-s-1}\,\mathrm{d}t$ 在 $\mathrm{Re}(s) \gt \theta$ 收敛而不会在某个实点外出现复零点 $\rho$ 引发的奇点！）。

---

## 4. 截断 Perron 公式与平滑围道移线

### 4.1 阶跃核的截断积分

Perron 公式的灵魂是一个只用留数定理就能算出的不连续积分：对任意 $c \gt 0$、$y \gt 0$ 和截断高度 $T \gt 0$，定义

$$I(y, T) = \frac{1}{2\pi i}\int_{c - iT}^{c + iT} \frac{y^s}{s}\,\mathrm{d}s.$$

**引理 4.1**：对任意 $c \gt 0,\; T \gt 0,\; y \gt 0$，

$$\left\lvert I(y, T) - \mathbf{1}_{y \gt 1} \right\rvert \le \begin{cases} y^c \min\!\left(1,\; \dfrac{1}{\pi T \lvert\ln y\rvert}\right), & y \neq 1, \\[10pt] \dfrac{1}{2} + \dfrac{c}{\pi T}, & y = 1. \end{cases}$$

**证明**：分 $y \gt 1$ 与 $0 \lt y \lt 1$ 两种情形闭合围道（设 $y \neq 1$）：

- **情形 $y \gt 1$**：向左构造矩形围道 $[c-iT, c+iT] \to [-R+iT, -R-iT] \to [c-iT]$（$R \to +\infty$），唯一内部极点为 $s = 0$，留数为 $\operatorname{Res}_{s=0}\frac{y^s}{s} = 1$。左竖边上 $\lvert y^{-R+it}\rvert = y^{-R} \to 0$ 消失；两条水平边（由共轭对称性模长相等）贡献为

$$\left\lvert \frac{1}{2\pi i}\int_{-\infty}^{c} \frac{y^{\sigma + iT}}{\sigma + iT}\,\mathrm{d}\sigma \right\rvert \le \frac{1}{2\pi T}\int_{-\infty}^{c} y^\sigma\,\mathrm{d}\sigma = \frac{y^c}{2\pi T \ln y}.$$

两条水平边相加即得 $\frac{y^c}{\pi T \ln y}$！

- **情形 $0 \lt y \lt 1$**：向右构造矩形围道至 $+R \to +\infty$，内部无极点，右竖边消失。两条水平边之和同样被 $\frac{1}{\pi T}\int_c^\infty y^\sigma\,\mathrm{d}\sigma = \frac{y^c}{\pi T \lvert\ln y\rvert}$ 控制。

（把原积分直接向右移到圆弧或改用半圆围道，还能得到常数界 $y^c \cdot 1$：例如在 $y \gt 1$ 时补向左半圆，在 $0 \lt y \lt 1$ 时补向右半圆，结合 $\sin\theta \ge 2\theta/\pi$ 即可验证 $\le y^c$；而在 $y = 1$ 时直接积分 $\frac{1}{2\pi i}\int_{c-iT}^{c+iT}\frac{\mathrm{d}s}{s} = \frac{1}{\pi}\arctan(T/c) = \frac{1}{2} - \frac{1}{\pi}\arctan(c/T)$，用 $\arctan u \le u$ 即得误差 $\le \frac{c}{\pi T}$！）$\square$

### 4.2 截断 Perron 公式

设 $F(s) = \sum_{n=1}^\infty a_n n^{-s}$ 在 $\mathrm{Re}(s) \gt \sigma_a$ 绝对收敛。取 $c \gt \max(0, \sigma_a)$，由于截断线段 $[c-iT, c+iT]$ 有限，可以无条件交换求和与积分：

$$\frac{1}{2\pi i}\int_{c - iT}^{c + iT} F(s)\frac{y^s}{s}\,\mathrm{d}s = \sum_{n=1}^{\infty} a_n\, I\!\left(\frac{y}{n}, T\right).$$

代入引理 4.1（取非整数 $y \gt 1$ 或一般 $y$，并在 $n = y$ 项单独用 $\lvert I(1, T)\rvert \le 1$），得到**截断 Perron 公式**：

$$\boxed{\;\sum_{n \le y}{}^{\prime} a_n = \frac{1}{2\pi i}\int_{c - iT}^{c + iT} F(s)\frac{y^s}{s}\,\mathrm{d}s + O\!\left(\sum_{n=1}^{\infty} \lvert a_n\rvert \left(\frac{y}{n}\right)^c \min\!\left(1,\; \frac{1}{T\lvert\ln(y/n)\rvert}\right)\right)\;}$$

其中撇号 $\sum'$ 表示若 $y$ 为正整数，末项 $a_y$ 只取一半系数 $\frac{1}{2}a_y$。

### 4.3 平滑截断权 $(1/n - 1/y)_+$ 与 $s(s+1)$ 加速收敛

原始 Perron 核 $\frac{y^s}{s}$ 在竖直线上只有 $O(1/\lvert t\rvert)$ 衰减，积分并非绝对收敛，必须小心控制截断高度 $T$ 与 $n \approx y$ 附近的尖峰误差。实际操作中，只需做一次**平滑（Cesàro 平均）**就能瞬间消除所有烦恼！

对 $u \gt 0$，考察带二阶分母的 Mellin 核：

$$\frac{1}{2\pi i}\int_{c - i\infty}^{c + i\infty} \frac{u^s}{s(s+1)}\,\mathrm{d}s = \begin{cases} 1 - \dfrac{1}{u}, & u \ge 1, \\[8pt] 0, & 0 \lt u \le 1. \end{cases}$$

验证极其简单：被积函数在 $\lvert t\rvert \to \infty$ 时以 $O(1/\lvert t\rvert^2)$ 衰减，积分**绝对收敛**！当 $u \gt 1$ 时向左移线，拾取 $s = 0$（留数 $1$）和 $s = -1$（留数 $-1/u$）两个简单极点，之和恰为 $1 - 1/u$；当 $0 \lt u \le 1$ 时向右移线，无极点得 $0$。

令 $u = y/n$ 并乘以 $1/n$，恰好得到截断权 $\left(\frac{1}{n} - \frac{1}{y}\right)_+ = \max\!\left(\frac{1}{n} - \frac{1}{y}, 0\right)$：

$$\boxed{\;\sum_{n \le y} a_n \left(\frac{1}{n} - \frac{1}{y}\right) = \frac{1}{2\pi i}\int_{c - i\infty}^{c + i\infty} F(s + 1)\,\frac{y^s}{s(s + 1)}\,\mathrm{d}s\;}$$

（同理，不乘 $1/n$ 而直接用 $\frac{y^{s+1}}{s(s+1)}$ 则得到 $\sum_{n \le y} a_n (y - n) = \int_0^y A(t)\,\mathrm{d}t = \frac{1}{2\pi i}\int_{c-i\infty}^{c+i\infty} F(s)\frac{y^{s+1}}{s(s+1)}\,\mathrm{d}s$。）分母从 $s$ 变成 $s(s+1)$ 后，围道积分在无穷远自动绝对收敛，可以放心地整体向左平移！

---

## 5. 经典无零点区域：$3 + 4\cos\theta + \cos 2\theta \ge 0$

### 5.1 定性定理：$\zeta(1 + it) \neq 0$

素数定理的最小逻辑充分条件，是证明黎曼 $\zeta$ 函数在直线 $\mathrm{Re}(s) = 1$ 上没有零点。Hadamard 与 de la Vallée Poussin 在 1896 年各自独立发现了下面这个惊为天人的三行证明。

核心武器是小学三角恒等式：

$$3 + 4\cos\theta + \cos 2\theta = 3 + 4\cos\theta + (2\cos^2\theta - 1) = 2(1 + \cos\theta)^2 \ge 0 \qquad (\forall\, \theta \in \mathbb{R}).$$

**引理 5.1**：对任意实数 $\sigma \gt 1$ 和 $t \in \mathbb{R}$，

$$\zeta(\sigma)^3\,\lvert\zeta(\sigma + it)\rvert^4\,\lvert\zeta(\sigma + 2it)\rvert \ge 1.$$

**证明**：在 $\mathrm{Re}(s) \gt 1$ 上利用欧拉乘积取对数实部：

$$\ln\lvert\zeta(\sigma + it)\rvert = \mathrm{Re}\sum_p -\ln(1 - p^{-\sigma - it}) = \sum_p \sum_{m=1}^{\infty} \frac{\cos(mt\ln p)}{m p^{m\sigma}}.$$

按系数 $(3, 4, 1)$ 线性组合 $\ln\lvert\zeta(\sigma)\rvert$、$\ln\lvert\zeta(\sigma+it)\rvert$ 与 $\ln\lvert\zeta(\sigma+2it)\rvert$：

$$\ln\!\left(\zeta(\sigma)^3\lvert\zeta(\sigma+it)\rvert^4\lvert\zeta(\sigma+2it)\rvert\right) = \sum_p \sum_{m=1}^{\infty} \frac{3 + 4\cos(mt\ln p) + \cos(2mt\ln p)}{m p^{m\sigma}} \ge 0.$$

两边取指数即得结论！$\square$

**定理 5.2**：对一切非零实数 $t \neq 0$，都有 $\zeta(1 + it) \neq 0$。

**证明**：反设某个 $t \neq 0$ 满足 $\zeta(1 + it) = 0$。令 $\sigma \to 1^+$，逐一检查左端三个因子的阶数：

**1.** $\zeta(s)$ 在 $s = 1$ 处有**简单极点**（留数为 $1$），所以 $\zeta(\sigma)^3 \sim (\sigma - 1)^{-3}$；

**2.** $\zeta(s)$ 在 $s = 1 + it$ 处全纯且为零（至少一阶零点），所以 $\lvert\zeta(\sigma + it)\rvert^4 = O\!\left((\sigma - 1)^4\right)$；

**3.** 因为 $t \neq 0$，故 $1 + 2it \neq 1$，$\zeta(s)$ 在 $s = 1 + 2it$ 处全纯，所以 $\lvert\zeta(\sigma + 2it)\rvert = O(1)$。

将三者相乘，得到

$$1 \le \zeta(\sigma)^3\lvert\zeta(\sigma+it)\rvert^4\lvert\zeta(\sigma+2it)\rvert = O\!\left((\sigma - 1)^{-3} \cdot (\sigma - 1)^4 \cdot 1\right) = O(\sigma - 1) \longrightarrow 0 \qquad (\sigma \to 1^+).$$

$1 \le 0$，矛盾！$\square$

### 5.2 定量无零点区域：$\sigma \gt 1 - \frac{c}{\ln(\lvert t\rvert + 2)}$

为了获得素数定理的**误差项**，我们必须知道零点不仅不能触碰 $\sigma = 1$，还必须与它保持定量的距离。把引理 5.1 中的 $\ln\lvert\zeta\rvert$ 换成它的导数 $-\mathrm{Re}\frac{\zeta'}{\zeta}(s) = \sum_{n=1}^\infty \Lambda(n) n^{-\sigma} \cos(t\ln n)$，立刻得到完全平行的正性不等式：

$$-3\frac{\zeta'(\sigma)}{\zeta(\sigma)} - 4\,\mathrm{Re}\frac{\zeta'(\sigma + it)}{\zeta(\sigma + it)} - \mathrm{Re}\frac{\zeta'(\sigma + 2it)}{\zeta(\sigma + 2it)} \ge 0 \qquad (\sigma \gt 1,\; t \in \mathbb{R}).$$

**定理 5.3**（de la Vallée Poussin 无零点区域）：存在绝对常数 $c \gt 0$，使得 $\zeta(s)$ 在区域

$$\boxed{\;\sigma \ge 1 - \frac{c}{\ln(\lvert t\rvert + 2)}\;}$$

内没有任何零点。

**证明**：设 $\rho = \beta + i\gamma$ 是 $\zeta(s)$ 的一个非平凡零点（$0 \lt \beta \lt 1$）。由于 $\zeta(s)$ 在紧集 $\{\sigma = 1, \lvert t\rvert \le 2\}$ 上无零点且在 $s = 1$ 处有极点，只需证明 $\lvert\gamma\rvert \ge 1$ 时的情形。取 $t = \gamma$ 及 $\sigma \in (1, 2]$（稍后选定）。

利用以下两个标准上界（前者来自 $s=1$ 的 Laurent 展开；后者来自 Hadamard 乘积 $\frac{\zeta'(s)}{\zeta(s)} = b - \frac{1}{s-1} - \frac{1}{2}\frac{\Gamma'(s/2+1)}{\Gamma(s/2+1)} + \sum_\rho \left(\frac{1}{s-\rho} + \frac{1}{\rho}\right)$ 及 Stirling 公式 $\mathrm{Re}\frac{\Gamma'}{\Gamma}(s/2+1) \ll \ln(\lvert t\rvert + 2)$）：

**1.** 在 $s = 1$ 附近，$-\frac{\zeta'(\sigma)}{\zeta(\sigma)} \le \frac{1}{\sigma - 1} + C_0$。

**2.** 对任意 $\sigma \in (1, 2]$ 与 $t \in \mathbb{R}$，

$$-\mathrm{Re}\frac{\zeta'(\sigma + it)}{\zeta(\sigma + it)} \le C_1 \ln(\lvert t\rvert + 2) - \sum_{\rho'} \mathrm{Re}\frac{1}{\sigma + it - \rho'}.$$

由于 $\sigma \gt 1 \gt \mathrm{Re}(\rho')$，求和中每一项 $\mathrm{Re}\frac{1}{\sigma + it - \rho'} = \frac{\sigma - \beta'}{(\sigma - \beta')^2 + (t - \gamma')^2}$ 都严格为**正**！因此在第二个项（$t = \gamma$）里我们可以只保留 $\rho' = \rho$ 这一项（丢弃其余负贡献只会放大右端），在第三个项（$t = 2\gamma$）里干脆丢弃全部零点项：

$$0 \le \frac{3}{\sigma - 1} - \frac{4}{\sigma - \beta} + C_2 \ln(\lvert\gamma\rvert + 2),$$

其中 $C_2 \gt 0$ 是合并常数 $C_0, C_1$ 后的绝对常数（同时吸收了 $\ln(2\lvert\gamma\rvert+2) \le 2\ln(\lvert\gamma\rvert+2)$）。移项得

$$\frac{4}{\sigma - \beta} \le \frac{3}{\sigma - 1} + C_2 \ln(\lvert\gamma\rvert + 2).$$

现在巧妙选取 $\sigma = 1 + \frac{\varepsilon}{\ln(\lvert\gamma\rvert + 2)}$（$\varepsilon \gt 0$ 待定），代入上式：

$$\frac{4}{\sigma - \beta} \le \left(\frac{3}{\varepsilon} + C_2\right)\ln(\lvert\gamma\rvert + 2) \implies \sigma - \beta \ge \frac{4\varepsilon}{3 + C_2\varepsilon}\cdot\frac{1}{\ln(\lvert\gamma\rvert + 2)}.$$

再减去 $\sigma - 1 = \frac{\varepsilon}{\ln(\lvert\gamma\rvert + 2)}$，得到

$$1 - \beta \ge \left(\frac{4\varepsilon}{3 + C_2\varepsilon} - \varepsilon\right)\frac{1}{\ln(\lvert\gamma\rvert + 2)} = \frac{\varepsilon(1 - C_2\varepsilon)}{3 + C_2\varepsilon}\cdot\frac{1}{\ln(\lvert\gamma\rvert + 2)}.$$

关键的胜利发生在分子的 $4 - 3 = 1 \gt 0$（正是极点对抗系数 $4 \gt 3$ 的定量回报！）。只需取 $\varepsilon = \frac{1}{2C_2}$，即得 $1 - \beta \ge \frac{1}{14 C_2}\cdot\frac{1}{\ln(\lvert\gamma\rvert + 2)}$！$\square$

---

## 6. 显式公式与经典素数定理（PNT）

### 6.1 Riemann–von Mangoldt 显式公式

引入 von Mangoldt 函数 $\Lambda(n)$（若 $n = p^k$ 则为 $\ln p$，否则为 $0$）及 Chebyshev 计数函数 $\psi(x) = \sum_{n \le x} \Lambda(n)$。当 $x$ 为素数幂时记中值 $\psi_0(x) = \frac{1}{2}(\psi(x^+) + \psi(x^-))$，其余处 $\psi_0(x) = \psi(x)$。

由欧拉乘积取对数导数得 $-\frac{\zeta'(s)}{\zeta(s)} = \sum_{n=1}^\infty \Lambda(n) n^{-s}$（$\mathrm{Re}(s) \gt 1$）。把它代入截断 Perron 公式，然后将竖直围道一路向左推至 $\mathrm{Re}(s) \to -\infty$（在合适高度 $T_m$ 避开零点以控制水平段），逐一收集所有极点的留数：

| 极点位置 $s$ | $-\frac{\zeta'(s)}{\zeta(s)}$ 的局部行为 | $\operatorname{Res}\!\left(-\frac{\zeta'(s)}{\zeta(s)}\frac{x^s}{s}\right)$ | 总贡献 |
| --- | --- | --- | --- |
| $s = 1$ | 简单极点 $\frac{1}{s - 1}$ | $+x$ | $x$（主项！） |
| $s = \rho$（非平凡零点，重数 $m_\rho$） | $-\frac{m_\rho}{s - \rho}$ | $-m_\rho \frac{x^\rho}{\rho}$ | $-\sum_\rho \frac{x^\rho}{\rho}$ |
| $s = 0$ | 全纯，值 $-\frac{\zeta'(0)}{\zeta(0)} = -\ln(2\pi)$ | $-\ln(2\pi)$ | $-\ln(2\pi)$ |
| $s = -2k$（$k \ge 1$，平凡零点） | $-\frac{1}{s + 2k}$ | $-\frac{x^{-2k}}{-2k} = +\frac{x^{-2k}}{2k}$ | $\sum_{k=1}^\infty \frac{x^{-2k}}{2k} = -\frac{1}{2}\ln(1 - x^{-2})$ |

由此得到连接素数与 $\zeta$ 零点最精确的公式——**Riemann–von Mangoldt 显式公式**（对一切 $x \gt 1$）：

$$\boxed{\;\psi_0(x) = x - \sum_{\rho} \frac{x^\rho}{\rho} - \ln(2\pi) - \frac{1}{2}\ln(1 - x^{-2})\;}$$

（其中关于非平凡零点的无穷级数并非绝对收敛，按对称截断 $\lim_{T\to\infty}\sum_{\lvert\mathrm{Im}(\rho)\rvert \le T}$ 理解。注意 $\zeta(0) = -\frac{1}{2}$、$\zeta'(0) = -\frac{1}{2}\ln(2\pi)$，故 $-\frac{\zeta'(0)}{\zeta(0)} = -\ln(2\pi)$！）

### 6.2 经典素数定理及其误差项

使用截断高度 $T$ 的有限版本显式公式（对 $2 \le T \le x$）：

$$\psi(x) = x - \sum_{\lvert\gamma\rvert \le T} \frac{x^\rho}{\rho} + O\!\left(\frac{x\ln^2 x}{T}\right).$$

利用无零点区域定理 5.3，对于所有满足 $\lvert\gamma\rvert \le T$ 的非平凡零点，都有 $\beta \le 1 - \frac{c}{\ln(T + 2)}$，所以 $\lvert x^\rho\rvert = x^\beta \le x\, e^{-c\ln x / \ln(T+2)}$。结合零点计数 $N(T) = \#\{\rho \colon 0 \lt \gamma \le T\} = O(T\ln T)$ 得 $\sum_{\lvert\gamma\rvert \le T} \frac{1}{\lvert\rho\rvert} \ll \ln^2 T$，于是

$$\psi(x) - x = O\!\left(x\ln^2 x \cdot e^{-c\ln x / \ln(T+2)} + \frac{x\ln^2 x}{T}\right).$$

为了平衡两项衰减因子 $e^{-c\ln x / \ln T}$ 和 $T^{-1} = e^{-\ln T}$，取最优选择 **$\ln T = \sqrt{c\ln x}$**！两项同时化为 $e^{-\sqrt{c\ln x}}$，吸收掉 $\ln^2 x$ 后（将常数稍微减小为 $c' \gt 0$），就得到了经典的 **de la Vallée Poussin 版素数定理**：

$$\boxed{\;\psi(x) = x + O\!\left(x\, e^{-c'\sqrt{\ln x}}\right), \qquad \pi(x) = \operatorname{li}(x) + O\!\left(x\, e^{-c'\sqrt{\ln x}}\right)\;}$$

其中 $\operatorname{li}(x) = \int_2^x \frac{\mathrm{d}t}{\ln t} \sim \frac{x}{\ln x}$。作为对比，如果**黎曼猜想（RH）**成立（即所有 $\beta = \frac{1}{2}$），取 $T = x$ 即可将误差压至 $O(x^{1/2}\ln^2 x)$——这正是从无零点区域到 RH 的惊人飞跃。

---

## 7. 固定模等差数列素数定理与 Siegel 零点

将问题推广到等差数列：固定正整数模 $q$ 及与 $q$ 互素的整数 $a$，定义

$$\psi(x; q, a) = \sum_{\substack{n \le x \\ n \equiv a \pmod q}} \Lambda(n).$$

利用 [Dirichlet 特征正交性](./03-dirichlet-characters-and-l-functions.md) $\mathbf{1}_{n\equiv a\pmod q} = \frac{1}{\varphi(q)}\sum_{\chi \bmod q} \bar{\chi}(a)\chi(n)$，把 $\psi(x; q, a)$ 拆成 $\varphi(q)$ 个特征求和的线性组合：

$$\psi(x; q, a) = \frac{1}{\varphi(q)}\sum_{\chi \bmod q} \bar{\chi}(a)\,\psi(x, \chi), \qquad \psi(x, \chi) = \sum_{n \le x} \Lambda(n)\chi(n).$$

- **主特征 $\chi_0$**：$L(s, \chi_0) = \zeta(s)\prod_{p\mid q}(1 - p^{-s})$ 在 $s = 1$ 处继承了 $\zeta(s)$ 的简单极点，贡献主项 $\frac{x}{\varphi(q)}$（加上低阶的 $-\frac{1}{\varphi(q)}\sum_{p^k \le x,\, p\mid q}\ln p = O(\ln x)$）；
- **非主特征 $\chi \neq \chi_0$**：$L(s, \chi)$ 整函数，在 $s = 1$ 处无极点，故 $\psi(x, \chi) = -\sum_{\rho_\chi} \frac{x^{\rho_\chi}}{\rho_\chi} + \text{低阶项}$。

对固定模 $q$，我们可以逐个证明每个 $L(s, \chi)$ 在 $\mathrm{Re}(s) = 1$ 上无零点（以及相应的无零点区域），因此得到**等差数列素数定理**：

$$\boxed{\;\psi(x; q, a) = \frac{x}{\varphi(q)} + O_q\!\left(x\, e^{-c_q\sqrt{\ln x}}\right)\;}$$

（即与 $q$ 互素的 $\varphi(q)$ 个剩余类**等概率**地分享全体素数！）。

**但是，为什么 $3$-$4$-$1$ 证明无法对实特征 $L(s, \chi)$ 排除极其靠近 $1$ 的实零点呢？** 让我们当场算一遍！若 $\chi$ 是非主**实特征**（二次特征），则 $\chi^2 = \chi_0$。在 $t = 0$ 处套用 $3$-$4$-$1$ 不等式：

$$L(\sigma, \chi_0)^3\, L(\sigma, \chi)^4\, L(\sigma, \chi^2) = L(\sigma, \chi_0)^4\, L(\sigma, \chi)^4 \ge 1.$$

看极点与零点的阶数对抗：左端有 **$4$ 阶极点**（来自 $L(\sigma, \chi_0)^4$）对阵 **$4$ 阶零点**（来自 $L(\sigma, \chi)^4$）——正好打成**平手**（$4 - 4 = 0$）！

因此，理论上不能单靠 $3$-$4$-$1$ 排除某个实特征 $\chi_1$ 存在一个异常靠近 $1$ 的**例外实零点**（**Siegel 零点**）$\beta_1 \in (1 - \frac{c}{\ln q}, 1)$。一旦存在这样的 $\beta_1$，它会在显式公式中留下一记显眼的次主项：

$$\psi(x; q, a) = \frac{x}{\varphi(q)} - \frac{\chi_1(a)}{\varphi(q)}\frac{x^{\beta_1}}{\beta_1} + O\!\left(\cdots\right) = \frac{x}{\varphi(q)}\left(1 - \frac{\chi_1(a)}{\beta_1}\, x^{\beta_1 - 1} + \cdots\right).$$

于是偏差以 $x^{\beta_1 - 1}$ 的极其缓慢的速度衰减，并导致二次非剩余（$\chi_1(a) = -1$）系统性地比二次剩余（$\chi_1(a) = +1$）包含更多素数！

---

## 8. 小结

- Dirichlet 级数 $\sum a_n n^{-s}$ 的收敛轴与绝对收敛轴满足 $\sigma_c \le \sigma_a \le \sigma_c + 1$，交错 $\eta(s) = \sum (-1)^{n-1}n^{-s}$ 恰好取到极限差 $1$。
- **Landau 正性定理**：最终非负的 Mellin 积分（或级数）的有限收敛横坐标 $\sigma_c$ 必为实奇点；核心是把 Pringsheim 正系数幂级数展开配合 Tonelli 定理跨过 $\sigma_c$。
- **截断 Perron 公式**将部分和表示为 $\frac{1}{2\pi i}\int_{c-iT}^{c+iT} F(s)\frac{y^s}{s}\,\mathrm{d}s$；平滑权 $(1/n - 1/y)_+$ 引入分母 $s(s+1)$ 使围道积分绝对收敛。
- 恒等式 $3 + 4\cos\theta + \cos 2\theta = 2(1+\cos\theta)^2 \ge 0$ 给出 $\zeta(1+it)\neq 0$（$3$ 阶极点不敌 $4$ 阶零点）以及定量无零点区域 $\sigma \ge 1 - \frac{c}{\ln(\lvert t\rvert + 2)}$。
- 显式公式 $\psi_0(x) = x - \sum_\rho \frac{x^\rho}{\rho} - \ln(2\pi) - \frac{1}{2}\ln(1 - x^{-2})$ 配合最优截断 $\ln T = \sqrt{c\ln x}$ 推出 $\psi(x) = x + O(x e^{-c'\sqrt{\ln x}})$；等差数列情形里实特征的例外实零点 $\beta_1 \lt 1$ 会制造按 $x^{\beta_1 - 1}$ 衰减的偏差。

---

## 自检问题

**1.** 判断 Dirichlet 级数 $F(s) = \sum_{n=2}^\infty \frac{(-1)^n}{\sqrt{n}\,\ln n}\, n^{-s}$ 的条件收敛轴 $\sigma_c$ 与绝对收敛轴 $\sigma_a$，并验证 $\sigma_a - \sigma_c \le 1$。

<details markdown="1"><summary>点击显示答案</summary>

将通项写成 $(-1)^n \frac{1}{\ln n} n^{-(s + 1/2)}$。

- **条件收敛轴 $\sigma_c$**：当 $s = \sigma \in \mathbb{R}$ 时，正项序列 $b_n = \frac{1}{n^{\sigma + 1/2}\ln n}$ 在 $\sigma \ge -\frac{1}{2}$ 时单调递减趋于 $0$（当 $\sigma = -\frac{1}{2}$ 时为 $\frac{1}{\ln n} \to 0$！），故由 Leibniz 交错级数判别法收敛；而当 $\sigma \lt -\frac{1}{2}$ 时，$n^{-\sigma - 1/2}/\ln n \to +\infty$，通项不趋于 $0$，发散。因此 $\sigma_c = -\frac{1}{2}$。
- **绝对收敛轴 $\sigma_a$**：绝对值级数为 $\sum_{n=2}^\infty \frac{1}{n^{\sigma + 1/2}\ln n}$。由积分判别法，当 $\sigma + \frac{1}{2} \gt 1$（即 $\sigma \gt \frac{1}{2}$）时收敛；当 $\sigma = \frac{1}{2}$ 时，$\int_2^\infty \frac{\mathrm{d}u}{u\ln u} = \infty$ 发散。因此 $\sigma_a = \frac{1}{2}$。

检验 $\sigma_a - \sigma_c = \frac{1}{2} - (-\frac{1}{2}) = 1$，再次取到定理 2.1 的上界！

</details>

**2.** 已知 Liouville 函数 $\lambda(n) = (-1)^{\Omega(n)}$（$\Omega(n)$ 为计重质因子个数）满足 $\sum_{n=1}^\infty \lambda(n) n^{-s} = \frac{\zeta(2s)}{\zeta(s)}$。试用 Landau 正性定理证明：如果 Pólya 猜想“对一切充分大的 $x$ 有 $L(x) = \sum_{n \le x}\lambda(n) \le 0$”成立，则黎曼猜想（RH）必成立！（提示：对 $g(t) = -L(t) \ge 0$ 作 Mellin 积分。）

<details markdown="1"><summary>点击显示答案</summary>

假设存在 $x_0 \ge 1$ 使 $L(t) \le 0$ 对一切 $t \ge x_0$ 成立。由分部积分（Abel 求和），对 $\mathrm{Re}(s) \gt 1$：

$$G(s) = \int_1^{\infty} \bigl(-L(t)\bigr)\, t^{-s-1}\,\mathrm{d}t = -\frac{1}{s}\sum_{n=1}^{\infty} \lambda(n) n^{-s} = -\frac{\zeta(2s)}{s\zeta(s)}.$$

注意到右端在实轴区间 $(\frac{1}{2}, 1]$ 上**没有奇点**（$\zeta(2s)$ 在 $s = \frac{1}{2}$ 有简单极点；$s \in (\frac{1}{2}, 1)$ 上 $\zeta(s) \neq 0$，因为 $(1 - 2^{1-s})\zeta(s) = \eta(s) = \sum_{k=1}^\infty \left(\frac{1}{(2k-1)^s} - \frac{1}{(2k)^s}\right) \gt 0$ 且 $1 - 2^{1-s} \lt 0$，所以实轴上 $\zeta(s) \lt 0$ 严格非零！而在 $s = 1$ 处 $\zeta(s)$ 的极点使 $1/\zeta(s)$ 取值为 $0$，也全纯！）。

因此 $G(s)$ 的实轴奇点横坐标最多到 $s = \frac{1}{2}$。因为被积函数 $-L(t) \ge 0$（对 $t \ge x_0$），由 Landau 正性定理，它的收敛横坐标 $\sigma_c$ 必为实轴奇点，故必有 $\sigma_c \le \frac{1}{2}$！

于是 $G(s) = -\frac{\zeta(2s)}{s\zeta(s)}$ 在整个右半平面 $\mathrm{Re}(s) \gt \frac{1}{2}$ 上**全纯**。但 $\zeta(2s)$ 在 $\mathrm{Re}(s) \gt \frac{1}{2}$ 上由欧拉乘积绝不为零，故 $\zeta(s)$ 在 $\mathrm{Re}(s) \gt \frac{1}{2}$ 上不能有任何零点——即 RH 成立！（事实上 Haselgrove 在 1958 年证明了 Pólya 猜想是**假**的，$L(x)$ 确实会变号。）

</details>

**3.** 验证当 $c \gt 0$ 且 $y \gt 0$ 时，平滑 Perron 核满足

$$\frac{1}{2\pi i}\int_{c - i\infty}^{c + i\infty} \frac{y^s}{s^2}\,\mathrm{d}s = \max(\ln y, 0),$$

并写出当 $F(s) = \sum a_n n^{-s}$ 时对应的平滑部分和表达式。

<details markdown="1"><summary>点击显示答案</summary>

被积函数在 $\mathrm{Re}(s) = c$ 上以 $O(1/\lvert t\rvert^2)$ 衰减，积分绝对收敛。

- 当 $0 \lt y \le 1$ 时，向右闭合围道至 $\mathrm{Re}(s) = R \to +\infty$。右半平面无极点，且 $\lvert y^s\rvert = y^R \le 1$ 而弧长与 $\lvert s\rvert^{-2}$ 之积按 $O(1/R) \to 0$，故积分值为 $0$。
- 当 $y \gt 1$ 时，向左闭合围道至 $\mathrm{Re}(s) = -R \to -\infty$。唯一内部极点为 $s = 0$（**二阶极点**），其留数为

$$\operatorname{Res}_{s=0}\frac{y^s}{s^2} = \left.\frac{\mathrm{d}}{\mathrm{d}s}\bigl(e^{s\ln y}\bigr)\right\rvert_{s=0} = \ln y.$$

因此综合两情形得到 $\max(\ln y, 0)$。

对 $F(s) = \sum_{n=1}^\infty a_n n^{-s}$（取 $c \gt \max(0, \sigma_a)$），逐项积分即得（著名的 Riesz 对数平均）：

$$\frac{1}{2\pi i}\int_{c - i\infty}^{c + i\infty} F(s)\,\frac{y^s}{s^2}\,\mathrm{d}s = \sum_{n \le y} a_n \ln\!\left(\frac{y}{n}\right) = \int_1^y \frac{A(t)}{t}\,\mathrm{d}t.$$

</details>

**4.** 证明一般三角正性不等式：若实系数三角多项式 $P(\theta) = \sum_{k=0}^K c_k \cos(k\theta) \ge 0$ 对所有 $\theta \in \mathbb{R}$ 成立，且 $c_1 \gt c_0 \gt 0$，则该多项式同样能证明 $\zeta(1+it) \neq 0$。检验 $P(\theta) = 3 + 4\cos\theta + \cos 2\theta$ 的比值 $c_1/c_0 = 4/3$，再检验更高阶例子 $(1 + 2\cos\theta)^2(1 + \cos\theta)$ 的 $c_1/c_0$ 能否更优！

<details markdown="1"><summary>点击显示答案</summary>

对 $\sigma \gt 1$ 与 $t \neq 0$，

$$\ln\prod_{k=0}^{K} \lvert\zeta(\sigma + kit)\rvert^{c_k} = \sum_p \sum_{m=1}^{\infty} \frac{P(mt\ln p)}{m p^{m\sigma}} \ge 0 \implies \prod_{k=0}^{K} \lvert\zeta(\sigma + kit)\rvert^{c_k} \ge 1.$$

若 $\zeta(1 + it) = 0$（重数至少 $1$），则当 $\sigma \to 1^+$ 时：

- $k = 0$ 项提供极点阶数 $(\sigma - 1)^{-c_0}$；
- $k = 1$ 项提供零点阶数 $O((\sigma - 1)^{c_1})$；
- 所有 $k \ge 2$ 项在 $s = 1 + kit \neq 1$ 处均全纯，贡献 $O(1)$。

乘积为 $O((\sigma - 1)^{c_1 - c_0})$。只要 $c_1 \gt c_0$，当 $\sigma \to 1^+$ 时乘积趋于 $0$，与 $\ge 1$ 矛盾！

对 $P(\theta) = 3 + 4\cos\theta + \cos 2\theta$，有 $c_0 = 3, c_1 = 4$，故 $c_1/c_0 = 4/3 \approx 1.333$。

再算 $Q(\theta) = (1 + 2\cos\theta)^2(1 + \cos\theta)$：明显 $Q(\theta) \ge 0$ 对所有 $\theta$ 成立（当 $\cos\theta \ge -1$）。展开：

$$(1 + 2\cos\theta)^2 = 1 + 4\cos\theta + 4\cos^2\theta = 3 + 4\cos\theta + 2\cos 2\theta.$$

再乘 $(1 + \cos\theta)$，并利用 $2\cos\theta\cos 2\theta = \cos 3\theta + \cos\theta$ 及 $4\cos^2\theta = 2 + 2\cos 2\theta$：

$$Q(\theta) = (3 + 4\cos\theta + 2\cos 2\theta) + (3\cos\theta + 2 + 2\cos 2\theta + \cos 3\theta + \cos\theta) = 5 + 8\cos\theta + 4\cos 2\theta + \cos 3\theta.$$

这里 $c_0 = 5, c_1 = 8$，比值为 $c_1/c_0 = 8/5 = 1.6 \gt 4/3$！（事实上还能用四次多项式进一步压榨无零点区域常数 $c$。）

</details>

**5.** 在显式公式 $\psi_0(x) = x - \sum_\rho \frac{x^\rho}{\rho} - \ln(2\pi) - \frac{1}{2}\ln(1 - x^{-2})$ 中，利用 $\zeta(s)$ 的函数方程解释为什么 $-\frac{1}{2}\ln(1 - x^{-2})$ 的确来自全部负偶整数处的平凡零点，并用 $\xi(s)$ 验证常数项 $-\ln(2\pi)$。

<details markdown="1"><summary>点击显示答案</summary>

对平凡零点：由 $\Lambda(s) = \pi^{-s/2}\Gamma(s/2)\zeta(s) = \Lambda(1-s)$，因为 $\Lambda(s)$ 在 $\mathrm{Re}(s) \lt 0$ 无极点且 $\Gamma(s/2)$ 在负偶整数 $s = -2k$（$k = 1, 2, \dots$）处有简单极点，所以 $\zeta(s)$ 在每个 $s = -2k$ 处必有一阶零点。于是 $-\frac{\zeta'(s)}{\zeta(s)}$ 在 $s = -2k$ 处有简单极点，留数为 $-1$。因此 $-\frac{\zeta'(s)}{\zeta(s)}\frac{x^s}{s}$ 在 $s = -2k$ 处的留数为

$$(-1)\cdot\frac{x^{-2k}}{-2k} = \frac{x^{-2k}}{2k}.$$

对所有 $k \ge 1$ 求和（当 $x \gt 1$ 时 $0 \lt x^{-2} \lt 1$，级数绝对收敛），利用 $-\ln(1 - u) = \sum_{k=1}^\infty \frac{u^k}{k}$：

$$\sum_{k=1}^{\infty} \frac{x^{-2k}}{2k} = -\frac{1}{2}\ln(1 - x^{-2}).$$

对常数项：在 $s = 0$ 处 $\zeta(s)$ 非零且全纯，故 $-\frac{\zeta'(s)}{\zeta(s)}\frac{x^s}{s}$ 在 $s = 0$ 处的留数是 $-\frac{\zeta'(0)}{\zeta(0)}$。取函数方程 $\Lambda(s) = \Lambda(1-s)$ 的对数导数：

$$-\frac{1}{2}\ln\pi + \frac{1}{2}\frac{\Gamma'(s/2)}{\Gamma(s/2)} + \frac{\zeta'(s)}{\zeta(s)} = -\left(-\frac{1}{2}\ln\pi + \frac{1}{2}\frac{\Gamma'((1-s)/2)}{\Gamma((1-s)/2)} + \frac{\zeta'(1-s)}{\zeta(1-s)}\right).$$

令 $s \to 0^+$：用 $\frac{\Gamma'(s/2)}{\Gamma(s/2)} = -\frac{2}{s} - \gamma + O(s)$、$\frac{\Gamma'(1/2)}{\Gamma(1/2)} = -\gamma - 2\ln 2$ 和 $\frac{\zeta'(1-s)}{\zeta(1-s)} = \frac{1}{s} - \gamma + O(s)$（因为 $\zeta(1-s) = -\frac{1}{s} + \gamma + O(s)$）：

- 左端 $= -\frac{1}{2}\ln\pi - \frac{1}{s} - \frac{\gamma}{2} + \frac{\zeta'(0)}{\zeta(0)} + O(s)$；
- 右端：注意到 $\zeta(1-s) = -\frac{1}{s} + \gamma + O(s)$，对 $\ln(-\zeta(1-s))$ 关于 $s$ 求导得 $-\frac{\zeta'(1-s)}{\zeta(1-s)} = -\frac{1}{s} - \gamma + O(s)$；连同 $-\frac{\Gamma'(1/2)}{2\Gamma(1/2)} = \frac{\gamma}{2} + \ln 2$ 与 $+\frac{1}{2}\ln\pi$，合得右端 $= -\frac{1}{s} + \frac{1}{2}\ln\pi - \frac{\gamma}{2} + \ln 2 + O(s)$。

两边 $-\frac{1}{s}$ 和 $-\frac{\gamma}{2}$ 同步抵消！立即解出

$$\frac{\zeta'(0)}{\zeta(0)} = \ln\pi + \ln 2 = \ln(2\pi) \implies -\frac{\zeta'(0)}{\zeta(0)} = -\ln(2\pi).$$

</details>

---

## 参考

- H. Davenport, *Multiplicative Number Theory* (3rd ed., Springer GTM 74), Ch. 13（无零点区域）、Ch. 17（显式公式）、Ch. 18（素数定理）、Ch. 20（等差数列素数定理与 Siegel 零点）。
- H. L. Montgomery & R. C. Vaughan, *Multiplicative Number Theory I: Classical Theory* (Cambridge Univ. Press), Ch. 1（Dirichlet 级数与 Landau 定理）、Ch. 5（Perron 公式）、Ch. 6（无零点区域与 PNT）、Ch. 11（等差数列）。
- H. Iwaniec & E. Kowalski, *Analytic Number Theory* (AMS Colloquium Vol. 53), §5.1–§5.5（显式公式与经典零点自由区）。
- T. Apostol, *Introduction to Analytic Number Theory* (Springer UTM), Ch. 11–13（Dirichlet 级数与初等/解析衔接）。
