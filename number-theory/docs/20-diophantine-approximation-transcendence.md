# 丢番图逼近、超越数论与高亏格曲线

> **路线图位置**：数论与自守形式 · 第四篇（二次型、丢番图逼近与超越数论）· 第 20 章
> **前置知识**：[第 4 章 代数数域与 Dedekind $\zeta$ 函数](./04-number-fields-and-dedekind-zeta.md)、[第 4s 章 Minkowski 理论与 Hermitian 格](./04s-minkowski-hermitian-lattices-determinant-ledger.md)、[第 17 章 代数数论深化：Dirichlet 单位定理](./17-dedekind-domains-ramification-local-fields.md)、[第 19 章 二次型与 Hasse–Minkowski 定理](./19-quadratic-forms-hasse-minkowski.md)、[代数几何第 2 章 曲线、椭圆曲线与阿贝尔簇](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)。
> **学习目标**：掌握 Dirichlet 逼近定理、连分数与 Hurwitz 界、Lagrange 周期定理与 Pell 方程（算例 $\sqrt{7}$）；完整证明 Liouville 定理并构造 Liouville 超越数，理解 **Roth 定理（指数 $2+\varepsilon$）**的三板斧证明架构与 Thue 方程有限性推论；**完整证明 $e$ 的超越性**（Hilbert 辅助积分版），掌握 Lindemann–Weierstrass（$\pi$ 的超越性）与 **Baker 对数线性形式有效下界**；用 **Schmidt 子空间定理**与**曲线有理点三分律**（$g=0, 1, \ge 2$）衔接 Faltings 定理（Mordell 猜想）与 Vojta 猜想。

---

## 1. 一句话总结

**“一个无理数能被分母为 $q$ 的有理数逼近到多近？”——从抽屉原理给出的 $1/q^2$（Dirichlet），到代数数无法突破的 $1/q^{2+\varepsilon}$（Roth），再到用辅助多项式和复积分证出 $e$ 与 $\pi$ 的超越性（Hermite–Lindemann），最终在 Baker 对数线性形式与高亏格曲线 Faltings 定理中，丢番图逼近从“数轴上的游戏”升格为控制整数方程与代数曲线有理点有限性的核心引擎。**

---

## 2. 连分数、Dirichlet 逼近与 Pell 方程

### 2.1 Dirichlet 逼近定理的完整证明

**定理（Dirichlet，1842）**：设 $\alpha \in \mathbb{R}$ 且整数 $Q \ge 1$。存在整数 $a, q$ 满足 $1 \le q \le Q$ 且

$$\boxed{\;\left\lvert \alpha - \frac{a}{q} \right\rvert \lt \frac{1}{qQ}.\;}$$

特别地，若 $\alpha$ 是**无理数**，则存在**无穷多个**既约分数 $a/q$（$q \ge 1$）满足 $\left\lvert \alpha - \frac{a}{q} \right\rvert \lt \frac{1}{q^2}$。

**完整证明（仅需抽屉原理！）**：考虑 $Q + 1$ 个实数的小数部分 $\{k\alpha\} := k\alpha - \lfloor k\alpha\rfloor \in [0, 1)$（$k = 0, 1, \dots, Q$）。把半开区间 $[0, 1)$ 均匀切成 $Q$ 个左闭右开小格子 $\left[\frac{j}{Q}, \frac{j+1}{Q}\right)$（$j = 0, \dots, Q-1$）。

由抽屉原理（$Q+1$ 只鸽子落进 $Q$ 个笼子），必存在 $0 \le k_1 \lt k_2 \le Q$ 使 $\{k_1\alpha\}$ 与 $\{k_2\alpha\}$ 落在**同一个**小格子里！令 $q := k_2 - k_1$（显然 $1 \le q \le Q$）与 $a := \lfloor k_2\alpha\rfloor - \lfloor k_1\alpha\rfloor$，则：

$$\lvert q\alpha - a \rvert = \big\lvert \{k_2\alpha\} - \{k_1\alpha\} \big\rvert \lt \frac{1}{Q}.$$

两边同除以 $q$ 即得 $\lvert \alpha - a/q \rvert \lt \frac{1}{qQ}$！（若 $\alpha$ 无理，令 $Q$ 不断取大于已有逼近误差倒数 $\lvert q\alpha - a\rvert^{-1}$ 的值，即源源不断产生新的互异分数 $a/q$，且 $\frac{1}{qQ} \le \frac{1}{q^2}$。）证毕！

（顺带对比：在[第 15 章](./15-exponential-sums-circle-method.md)里，正是这条定理划出了 Hardy–Littlewood 圆法的主弧与劣弧！）

### 2.2 连分数、Hurwitz 最优界与 Pell 方程

每个实数 $\alpha \in \mathbb{R}$ 可唯一展开为**简单连分数** $\alpha = [a_0; a_1, a_2, \dots]$（$a_0 \in \mathbb{Z},\; a_k \in \mathbb{Z}_{\ge 1}$）。其第 $n$ 阶**渐近分数** $p_n/q_n = [a_0; a_1, \dots, a_n]$ 由递推式生成：

$$p_n = a_n p_{n-1} + p_{n-2}, \qquad q_n = a_n q_{n-1} + q_{n-2}, \qquad p_n q_{n-1} - p_{n-1} q_n = (-1)^{n-1}.$$

- **最佳逼近性质**：连续两渐近分数夹住 $\alpha$，且 $\left\lvert \alpha - \frac{p_n}{q_n} \right\rvert \lt \frac{1}{q_n q_{n+1}} \lt \frac{1}{q_n^2}$；实际上**连续三个渐近分数中至少有一个**满足 **Hurwitz 定理**：

$$\left\lvert \alpha - \frac{p}{q} \right\rvert \lt \frac{1}{\sqrt{5}\,q^2}.$$

常数 $\sqrt{5}$ **不可再放大**，极值点恰好是黄金分割 $\phi = \frac{1+\sqrt{5}}{2} = [1; \overline{1, 1, 1, \dots}]$！

- **Lagrange 定理（1770）**：无理数 $\alpha$ 的连分数**最终周期** $\iff$ $\alpha$ 是**二次无理数**（某个整系数二次方程的根）。

**与 Pell 方程和实二次域基本单位的完美合龙**：设 $d \gt 0$ 非完全平方数。$\sqrt{d}$ 的连分数具有对称周期形式 $\sqrt{d} = [a_0; \overline{a_1, a_2, \dots, a_2, a_1, 2a_0}]$（设周期长为 $\ell$）。由 $p_n^2 - d q_n^2 = (-1)^{n+1} Q_{n+1}$ 推出，**Pell 方程 $x^2 - d y^2 = 1$** 的全部正整数解精确来自周期末尾的渐近分数：
- 若 $\ell$ 为偶数，最小正整数解为 $(p_{\ell-1}, q_{\ell-1})$；
- 若 $\ell$ 为奇数，$(p_{\ell-1}, q_{\ell-1})$ 解 $x^2 - dy^2 = -1$，最小正整数解为 $(p_{2\ell-1}, q_{2\ell-1})$。

**算例：$\sqrt{7}$ 与 Pell 方程 $x^2 - 7y^2 = 1$**：
计算 $\sqrt{7}$ 的连分数：
- $\sqrt{7} = 2 + (\sqrt{7}-2) \implies a_0 = 2$，$\frac{1}{\sqrt{7}-2} = \frac{\sqrt{7}+2}{3} = 1 + \frac{\sqrt{7}-1}{3} \implies a_1 = 1$；
- $\frac{3}{\sqrt{7}-1} = \frac{\sqrt{7}+1}{2} = 1 + \frac{\sqrt{7}-1}{2} \implies a_2 = 1$；
- $\frac{2}{\sqrt{7}-1} = \frac{\sqrt{7}+1}{3} = 1 + \frac{\sqrt{7}-2}{3} \implies a_3 = 1$；
- $\frac{3}{\sqrt{7}-2} = \sqrt{7}+2 = 4 + (\sqrt{7}-2) \implies a_4 = 4$（回到起点！）。

故 $\sqrt{7} = [2; \overline{1, 1, 1, 4}]$，周期 $\ell = 4$（偶数）！算前 4 个渐近分数：
- $p_0/q_0 = 2/1$；
- $p_1/q_1 = 3/1$；
- $p_2/q_2 = 5/2$；
- **$p_3/q_3 = 8/3$**！

验算 **$8^2 - 7\cdot 3^2 = 64 - 63 = 1$**！而在[第 17 章](./17-dedekind-domains-ramification-local-fields.md)的 Dirichlet 单位定理中（$K = \mathbb{Q}(\sqrt{7})$ 满足 $7 \equiv 3 \pmod 4$，故 $\mathcal{O}_K = \mathbb{Z}[\sqrt{7}]$，$r = 1$），**$u = 8 + 3\sqrt{7}$ 正是 $\mathbb{Q}(\sqrt{7})$ 的基本单位！**

---

## 3. 从 Liouville 到 Roth 定理：代数数有多“难逼近”？

Dirichlet 定理保证任何无理数都有无穷多 $1/q^2$ 逼近。反过来问：**对于一个 $d$ 次代数无理数 $\alpha$，有没有一个指数 $\mu$，使得 $\lvert \alpha - p/q \rvert \lt q^{-\mu}$ 只有有限个解？**

### 3.1 Liouville 定理完整证明与第一批超越数

**定理（J. Liouville，1844）**：设 $\alpha$ 是次数 $d \ge 2$ 的实代数数。则存在仅依赖 $\alpha$ 的有效常数 $c(\alpha) \gt 0$，使得对**一切**有理数 $p/q$（$q \ge 1$），

$$\boxed{\;\left\lvert \alpha - \frac{p}{q} \right\rvert \ge \frac{c(\alpha)}{q^d}.\;}$$

**3 行完整证明**：设 $f(x) \in \mathbb{Z}[x]$ 是 $\alpha$ 的本原极小多项式（次数 $d$）。因 $f$ 在 $\mathbb{Q}$ 上不可约且 $d \ge 2$，它没有任何有理根，故 $f(p/q) \ne 0$！通分后 $q^d f(p/q)$ 是**非零整数**，因此

$$\left\lvert f\!\left(\frac{p}{q}\right) \right\rvert \ge \frac{1}{q^d}.$$

另一方面，不妨假设 $\lvert \alpha - p/q \rvert \le 1$（否则取 $c(\alpha)\le 1$ 自动成立）。由中值定理，存在 $\xi \in [\alpha - 1, \alpha + 1]$ 使

$$\left\lvert f\!\left(\frac{p}{q}\right) \right\rvert = \left\lvert f\!\left(\frac{p}{q}\right) - f(\alpha) \right\rvert = \lvert f'(\xi) \rvert \cdot \left\lvert \alpha - \frac{p}{q} \right\rvert \le M \left\lvert \alpha - \frac{p}{q} \right\rvert,$$

其中 $M := \max_{\lvert t-\alpha\rvert\le 1} \lvert f'(t)\rvert \gt 0$。合并两式立得 $\lvert \alpha - p/q \rvert \ge \frac{1}{M q^d}$！证毕。

**立刻造出人类历史上第一个被证明的超越数——Liouville 常数**：

$$L := \sum_{n=1}^{\infty} \frac{1}{10^{n!}} = 0.110001000000000000000001\dots$$

取截断分数 $p_k / q_k := \sum_{n=1}^k 10^{-n!}$（$q_k = 10^{k!}$），误差满足：

$$0 \lt L - \frac{p_k}{q_k} = \sum_{n=k+1}^\infty 10^{-n!} \lt \frac{2}{10^{(k+1)!}} = \frac{2}{q_k^{k+1}}!$$

无论假设 $L$ 是几次数 $d$ 的代数数，只要取 $k \ge d$，上式都击穿 Liouville 下界 $\frac{c}{q_k^d}$！故 **$L$ 必为超越数**。

### 3.2 Roth 定理（1955）：彻底封顶指数 $2 + \varepsilon$

Liouville 给出指数 $d$，随后 Thue（1909）降到 $\frac{d}{2}+1+\varepsilon$，Siegel（1921）降到 $2\sqrt{d}+\varepsilon$，Dyson（1947）降到 $\sqrt{2d}+\varepsilon$，最终由 Klaus Roth（1955，获 1958 年菲尔兹奖）一锤定音：

**定理（Roth 定理，1955）**：设 $\alpha$ 是任意实代数无理数，$\varepsilon \gt 0$。则不等式

$$\boxed{\;\left\lvert \alpha - \frac{p}{q} \right\rvert \lt \frac{1}{q^{2 + \varepsilon}}\;}$$

只有**有限个**既约有理数解 $p/q$（$q \ge 1$）。

对照 Dirichlet 的 $1/q^2$，**指数 $2$ 是绝对紧的！**（从“代数数”视角看，所有代数无理数在丢番图逼近里竟然都像黄金分割 $\phi$ 一样“极难逼近”！）

**Roth 证明的三板斧机制**：假设存在无穷多极佳逼近 $p/q$。选取一个极大整数 $m$，从中挑出**分母呈超指数增长**的 $m$ 个逼近 $\frac{p_1}{q_1}, \dots, \frac{p_m}{q_m}$（满足 $\ln q_{j+1} \gg \ln q_j$）。
1. **Siegel 引理构造多变量辅助多项式**：用抽屉原理（解整数齐次线性方程组，方程数略少于未知数个数）构造一个非零整系数 $m$ 元多项式 $P(X_1,\dots,X_m) \in \mathbb{Z}[X_1,\dots,X_m]$，它在 $(\alpha,\dots,\alpha)$ 处具有**极高的加权消没阶数** $\operatorname{ind}(P; \alpha,\dots,\alpha) \ge \theta m$，而系数高度受控！
2. **用良好逼近推出 $P(p_1/q_1,\dots,p_m/q_m) = 0$（以及低阶偏导全为 $0$）**：在 $(\alpha,\dots,\alpha)$ 处作多元泰勒展开。因 $\lvert \alpha - p_j/q_j \rvert \lt q_j^{-(2+\varepsilon)}$ 极小，每项都足够压低 $\lvert P(p_1/q_1,\dots,p_m/q_m)\rvert$，使其严格小于平凡分母倒数 $\prod_j q_j^{-d_j}$！因它是**有理数**，绝对值太小就只能**精确等于 $0$**！
3. **Roth 非消没引理（Dyson–Roth Lemma）导出矛盾**：只要 $q_{j+1}$ 比 $q_j$ 增速够猛且各次幂 $d_j$ 适配 $\ln q_j$，一个系数不太大的非零多项式**不可能**在有理点 $(p_1/q_1,\dots,p_m/q_m)$ 处具有高于 $\varepsilon' m$ 的加权消没指标！矛盾！

> **警告：Roth 定理也是非有效的！** 和[第 16 章](./16-siegel-zeros-brauer-siegel-linnik.md)的 Siegel 定理如出一辙，Roth 的反证法只证明了满足 $\lvert \alpha - p/q\rvert \lt q^{-(2+\varepsilon)}$ 的解**至多有限个**，却**无法给出分母 $q$ 的显式上界**！（你无法靠计算机穷举找出全部解。）

**经典推论——Thue 方程的有限性**：设 $F(X,Y) \in \mathbb{Z}[X,Y]$ 是次数 $d \ge 3$ 的不可约齐次多项式，$m \in \mathbb{Z}\setminus\{0\}$。则 **Thue 方程 $F(x, y) = m$** 只有有限个整数解 $(x, y) \in \mathbb{Z}^2$！
*3 行证明*：分解 $F(X,Y) = a_0 \prod_{i=1}^d (X - \alpha_i Y)$（各 $\alpha_i$ 互异且为 $d$ 次代数无理数）。若 $(x, y)$ 解 $F(x,y)=m$ 且 $\lvert y\rvert$ 极大，必有一根 $\alpha_i$ 最接近 $x/y$，其余因子 $\lvert x - \alpha_j y\rvert \ge c\lvert y\rvert$。于是

$$\left\lvert \frac{x}{y} - \alpha_i \right\rvert = \frac{\lvert m \rvert}{\lvert a_0\rvert \lvert y\rvert \prod_{j\ne i} \lvert x - \alpha_j y\rvert} \ll \frac{1}{\lvert y\rvert^d}!$$

因为 $d \ge 3 \gt 2$，由 Roth 定理（事实上 Thue 的指数 $\frac{d}{2}+1+\varepsilon$ 就已足够！），这样的 $(x, y)$ 只有有限个！

---

## 4. 超越数论三大里程碑

### 4.1 完整证明：$e$ 是超越数（Hermite 1873 / Hilbert 简化版）

**定理（Charles Hermite，1873）**：自然常数 $e$ 是超越数。

**完整证明（整套证明只需高数微积分！）**：反设 $e$ 是代数数，满足整系数非零方程

$$c_0 + c_1 e + c_2 e^2 + \cdots + c_n e^n = 0 \qquad (c_j \in \mathbb{Z},\; c_0 \ne 0,\; n \ge 1).$$

对任意待选的**大素数 $p \gt \max(n, \lvert c_0\rvert)$**，构造 **Hilbert 辅助多项式**：

$$f(x) := \frac{x^{p-1} \big((x-1)(x-2)\cdots(x-n)\big)^p}{(p-1)!}.$$

注意 $f$ 的次数为 $D := (n+1)p - 1$。定义**积分算子**

$$I(t) := e^t \int_0^t e^{-u} f(u)\,\mathrm{d}u = \sum_{j=0}^{D} \big(e^t f^{(j)}(0) - f^{(j)}(t)\big)$$

（对 $\int_0^t e^{-u} f(u)\,\mathrm{d}u$ 反复分部积分 $D$ 次，边界项逐一弹出来：$\int_0^t e^{-u} f(u)\,\mathrm{d}u = \big[-e^{-u}\sum_{j=0}^D f^{(j)}(u)\big]_0^t = \sum_{j=0}^D f^{(j)}(0) - e^{-t}\sum_{j=0}^D f^{(j)}(t)$，同乘 $e^t$ 即得！）。

现在按方程系数做线性组合，把 $J := \sum_{k=0}^n c_k I(k)$ 拆成两半：

$$J = \underbrace{\left(\sum_{k=0}^n c_k e^k\right)}_{=\,0!} \left(\sum_{j=0}^D f^{(j)}(0)\right) - \sum_{k=0}^n c_k \sum_{j=0}^D f^{(j)}(k) = -\sum_{k=0}^n \sum_{j=0}^D c_k f^{(j)}(k)!$$

**奇迹发生了！** 精确计算每个整数 $f^{(j)}(k)$ 模 $p$ 的余数（用 Leibniz 求导法看零点重数）：
1. **当 $k = 1, 2, \dots, n$ 时**：$x = k$ 是 $f(x)$ 的 **$p$ 重零点**！
   - $j \lt p$ 时，$f^{(j)}(k) = 0$；
   - $j \ge p$ 时，至少要对 $(x-k)^p$ 求导 $p$ 次才会非零，自动弹出因子 **$p!$**！除以分母 $(p-1)!$ 后，剩下 **$p \cdot (\text{整数})$**！故所有 $k \ge 1$ 的项均为 **$p$ 的整数倍**！
2. **当 $k = 0$ 时**：$x = 0$ 是 $f(x)$ 的 **$(p-1)$ 重零点**！
   - $j \lt p-1$ 时，$f^{(j)}(0) = 0$；
   - $j \ge p$ 时，至少对 $x^{p-1}$ 求导 $p-1$ 次并留多导，同样弹出因子 $p \cdot (\text{整数})$！（仔细检查：展开 $f(x) = \frac{1}{(p-1)!}\sum_{r \ge p-1} a_r x^r$，其中 $a_r\in\mathbb{Z}$，故 $f^{(j)}(0) = \frac{j!}{(p-1)!} a_j$；当 $j \ge p$ 时 $\frac{j!}{(p-1)!}$ 被 **$p$ 整除**！）
   - **唯独剩下 $j = p - 1$ 这一项**！此时 $\frac{(p-1)!}{(p-1)!} = 1$，精确值为：

$$f^{(p-1)}(0) = \big((-1)(-2)\cdots(-n)\big)^p = (-1)^{np} (n!)^p!$$

汇总全部项：$J$ 是一个**整数**，且满足同余式

$$J \equiv -c_0 (-1)^{np} (n!)^p \pmod p!$$

因为选了素数 $p \gt \max(n, \lvert c_0\rvert)$，所以 $p \nmid c_0$ 且 $p \nmid n!$，故 **$J \not\equiv 0 \pmod p$**！特别地，$J \ne 0$，所以

$$\boxed{\;\lvert J \rvert \ge 1!\;}$$

**另一方面，用粗暴的积分不等式压死 $\lvert J\rvert$！** 对 $0 \le u \le k \le n$，有粗略上界 $\lvert f(u)\rvert \le \frac{n^{p-1} (n^n)^p}{(p-1)!} \le \frac{C^p}{(p-1)!}$（常数 $C = n^{n+1}$ **完全不依赖 $p$**！）。于是

$$\lvert I(k) \rvert \le e^k \int_0^k \lvert f(u)\rvert\,\mathrm{d}u \le k e^k \frac{C^p}{(p-1)!} \implies \lvert J \rvert \le \left(\sum_{k=0}^n \lvert c_k\rvert k e^k\right) \frac{C^p}{(p-1)!}!$$

当素数 $p \to \infty$ 时，阶乘 $(p-1)!$ 彻底碾压指数 $C^p$，故 $\lvert J \rvert \to 0$！取足够大的素数 $p$ 使 $\lvert J \rvert \lt 1$，与 $\lvert J \rvert \ge 1$ 矛盾！**$e$ 是超越数，证毕！**

### 4.2 Lindemann–Weierstrass 定理与 $\pi$ 的超越性

把上述 Hermite 技巧对称化到代数数共轭集合上，Lindemann（1882）与 Weierstrass（1885）证出了宏伟的推广：

**定理（Lindemann–Weierstrass）**：如果 $\alpha_1, \dots, \alpha_n$ 是互不相同的代数数，那么 $e^{\alpha_1}, \dots, e^{\alpha_n}$ 在代数数域 $\overline{\mathbb{Q}}$ 上**线性无关**！（等价表述：若 $\beta_1,\dots,\beta_m$ 是 $\mathbb{Q}$-线性无关的代数数，则 $e^{\beta_1},\dots,e^{\beta_m}$ 代数无关。）

**2 行证出 $\pi$ 是超越数**：反设 $\pi$ 是代数数。那么 $i\pi$ 也是非零代数数！由 Euler 恒等式：

$$e^{i\pi} + e^0 = -1 + 1 = 0,$$

这给出了 $e^{i\pi}$ 与 $e^0$（其中 $i\pi \ne 0$ 是两个互不相同的代数数！）的一个非平凡有理线性关系，直接违背 Lindemann–Weierstrass 定理！**故 $\pi$ 必为超越数**，一举终结古希腊三大几何难题之一的**化圆为方**（因为尺规作图只能作出某些 $2^k$ 次代数数，造不出超越数 $\sqrt{\pi}$）。

### 4.3 Gelfond–Schneider 与 Baker 对数线性形式有效下界

Hilbert 第 7 问题问：$2^{\sqrt{2}}$ 是超越数吗？1934 年 **Gelfond 与 Schneider** 独立证明：若 $\alpha \ne 0, 1$ 与 $\beta \notin \mathbb{Q}$ 均为代数数，则 $\alpha^\beta = e^{\beta\ln\alpha}$ 必为超越数！（这等价于断言：若 $\ln\alpha_1, \ln\alpha_2$ 关于 $\mathbb{Q}$ 线性无关，则它们关于 $\overline{\mathbb{Q}}$ 也线性无关！）

1966 年 **Alan Baker**（1970 年菲尔兹奖）完成了从“定性”到“定量有效”的飞跃：

**定理（Baker 对数线性形式定理，1966）**：设 $\alpha_1, \dots, \alpha_n$ 为非零代数数，$b_1, \dots, b_n \in \mathbb{Z}$ 为不全为零的整数，记 $B := \max(\lvert b_j\rvert, 2)$。若

$$\Lambda := b_1 \ln\alpha_1 + \cdots + b_n \ln\alpha_n \ne 0,$$

则存在**完全有效可算**的常数 $C = C(\alpha_1,\dots,\alpha_n) \gt 0$，使得

$$\boxed{\;\lvert \Lambda \rvert \gt \exp\!\big(-C \ln B\big) = B^{-C}.\;}$$

（**威力爆炸！** ① **Thue 方程有效求解**：解 $F(x,y)=m$ 转化为单位群方程 $\alpha_1^{b_1}\cdots\alpha_r^{b_r} \approx 1$，取对数立刻把未知整数解 $(x, y)$ 的大小钉死在**完全可计算的上界**内！ ② **Gauss 类数 $h(-d) = 1$ 问题**：Baker 用它直接给出了全部 9 个 Heegner 数 $d = 3,4,7,8,11,19,43,67,163$ 的独立证明！）

---

## 5. Schmidt 子空间定理与曲线有理点三分律

### 5.1 Schmidt 子空间定理（高维 Roth 定理）

1972 年 Wolfgang Schmidt 把 Roth 定理从 $1$ 维推广到了任意 $n$ 维射影空间：

**定理（Schmidt 子空间定理）**：设 $L_1, \dots, L_n$ 是 $\mathbb{R}^n$ 上 $n$ 个线性无关的代数系数线性型，$\varepsilon \gt 0$。则满足不等式

$$\prod_{i=1}^n \lvert L_i(\mathbf{x}) \rvert \lt \lVert \mathbf{x} \rVert^{-\varepsilon}$$

的所有整向量 $\mathbf{x} \in \mathbb{Z}^n$，**全部落在有限多个真线性子空间内**！

（检查 $n = 2$：取 $L_1(x,y) = x - \alpha y$，$L_2(x,y) = y$，不等式即 $\lvert y\rvert \cdot \lvert x - \alpha y\rvert \lt y^{-\varepsilon} \iff \lvert x/y - \alpha \rvert \lt y^{-(2+\varepsilon)}$！“真线性子空间”就是过原点的直线，即固定比值 $x/y$，**分毫不差还原 Roth 定理！** 它的应用同样震撼，例如 $S$-单位方程 $u_1 + \cdots + u_k = 1$ 无退化子解的有限性。）

### 5.2 代数曲线有理点三分律与 Faltings 定理（Mordell 猜想）

结合[代数几何第 2 章](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[第 10 章](./10-elliptic-curves-bsd-conjecture.md)与[第 19 章](./19-quadratic-forms-hasse-minkowski.md)，我们终于能画出一幅完整的**光滑射影代数曲线 $C/\mathbb{Q}$ 有理点三分律总图**：

| 亏格 $g$ | 几何代表 | 曲率 / 几何 | $C(\mathbb{Q})$ 的有理点结构 | 核心定理 |
| --- | --- | --- | --- | --- |
| **$g = 0$** | $\mathbb{P}^1$，圆锥曲线 | 正曲率（球面） | **空集或无穷多**（有 $1$ 点则参数化同构 $\mathbb{P}^1$） | **Hasse–Minkowski 定理**（[第 19 章](./19-quadratic-forms-hasse-minkowski.md)） |
| **$g = 1$** | 椭圆曲线 $E$ | 零曲率（环面） | **空集，或有限生成阿贝尔群** $\mathbb{Z}^r \oplus E(\mathbb{Q})_{\mathrm{tors}}$ | **Mordell–Weil 定理 / BSD 猜想**（[第 10 章](./10-elliptic-curves-bsd-conjecture.md)） |
| **$g \ge 2$** | 费马曲线 $x^n+y^n=z^n$ ($n\ge 4$) | 负曲率（多洞曲面） | **恒为有限集！** | **Faltings 定理（1983，Mordell 猜想）** |

**Faltings 定理（1983，1986 年菲尔兹奖）证明路线速写**：
- Gerd Faltings 没有直接分析曲线点，而是把 $C$ 放进它的 Jacobian 阿贝尔簇 $J(C)$ 里，通过 **Arakelov 高度与 Parshin 技巧**证明了两个惊人的阿贝尔簇定理：
  1. **Shafarevich 猜想**：给定数域 $K$、维数 $g$ 与有限坏素位集 $S$，只有**有限个**在 $S$ 外处处好约化的 $g$ 维主极化阿贝尔簇同构类；
  2. **Tate 同源猜想**：$\operatorname{Hom}_K(A, B)\otimes \mathbb{Z}_\ell \xrightarrow{\sim} \operatorname{Hom}_{G_K}(T_\ell A, T_\ell B)$（[代数几何第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md) Tate 模）。
- （与丢番图逼近的神奇统一：1991 年 **Paul Vojta** 给出 Faltings 定理的全新证明——它直接把高亏格曲线上的有理点当成 **Roth 定理里的“超好逼近”**！如果 $C(\mathbb{Q})$ 无穷多，就用高度理论在 $C \times C$ 上构造辅助线丛截面，像 Roth 证明那样用 Siegel 引理与非消没引理导出矛盾！这催生了至今仍是算术几何终极灯塔的 **Vojta 猜想**，它同时蕴含 Roth 定理、Schmidt 子空间定理、Faltings 定理与 ABC 猜想！）

---

## 小结

- **连分数与 Pell 方程**：Dirichlet 抽屉原理给出 $\lvert\alpha - a/q\rvert \lt 1/(qQ)$；连分数实现最优逼近，二次无理数周期展开直接算出 Pell 方程 $x^2-dy^2=1$ 的最小解与实二次域基本单位。
- **Liouville 与 Roth**：Liouville 给出指数 $d$ 并造出首个超越数；Roth 将代数无理数的逼近指数封顶于 $2+\varepsilon$（非有效），推出 Thue 方程有限性。
- **超越数论三大里程碑**：Hilbert 辅助积分完整证出 $e$ 的超越性；Lindemann–Weierstrass 证出 $\pi$ 的超越性（终结化圆为方）；Baker 对数线性形式将定性有限性化为**有效可算上界**。
- **高维与几何合龙**：Schmidt 子空间定理推广 Roth 到 $n$ 维；代数曲线按亏格 $g=0, 1, \ge 2$ 呈现“Hasse–Minkowski / Mordell–Weil / Faltings”完美三分律。

---

## 自检问题

1. **利用连分数展开求 $\sqrt{11}$ 的周期连分数，并据此算出 Pell 方程 $x^2 - 11y^2 = 1$ 的最小正整数解 $(x_1, y_1)$。**

<details markdown="1">
<summary>点击显示答案</summary>

逐步展开 $\sqrt{11}$：
- $a_0 = 3$：$\sqrt{11} = 3 + (\sqrt{11} - 3)$；
- $\frac{1}{\sqrt{11}-3} = \frac{\sqrt{11}+3}{2} = 3 + \frac{\sqrt{11}-3}{2} \implies a_1 = 3$；
- $\frac{2}{\sqrt{11}-3} = \sqrt{11}+3 = 6 + (\sqrt{11}-3) \implies a_2 = 6$（回到起点！）。

因此 $\sqrt{11} = [3; \overline{3, 6}]$，周期 $\ell = 2$（偶数）！最小正整数解即 $p_1/q_1$：

$$[3; 3] = 3 + \frac{1}{3} = \frac{10}{3} \implies (x_1, y_1) = (10, 3).$$

验算：$10^2 - 11\cdot 3^2 = 100 - 99 = 1$！且 $10 + 3\sqrt{11}$ 是 $\mathbb{Q}(\sqrt{11})$ 的基本单位。

</details>

2. **证明 $\alpha = \sqrt[3]{2}$ 满足 Liouville 不等式 $\left\lvert \sqrt[3]{2} - \frac{p}{q} \right\rvert \ge \frac{1}{9 q^3}$（对一切整数 $q \ge 1$ 与 $p$ 成立）。**

<details markdown="1">
<summary>点击显示答案</summary>

取极小多项式 $f(x) = x^3 - 2 \in \mathbb{Z}[x]$（不可约且次数 $d = 3$）。
- 若 $\lvert \sqrt[3]{2} - p/q \rvert \lt 0.4$：由于 $f$ 无有理根，$q^3 f(p/q) = p^3 - 2q^3$ 是非零整数，故 $\lvert f(p/q) \rvert \ge \frac{1}{q^3}$。另一方面，因 $\sqrt[3]{2} \lt 1.3$（$1.3^3 = 2.197 \gt 2$），中值点 $\xi$ 满足 $0 \lt \xi \lt 1.7$，故 $\lvert f'(\xi)\rvert = 3\xi^2 \lt 3\cdot 2.89 = 8.67 \lt 9$！由中值定理得 $\lvert \sqrt[3]{2} - p/q\rvert \ge \frac{1}{9q^3}$！
- 若 $\lvert \sqrt[3]{2} - p/q\rvert \ge 0.4$：对一切 $q \ge 1$ 显然有 $0.4 \gt \frac{1}{9} \ge \frac{1}{9q^3}$！

于是对**一切** $p \in \mathbb{Z}, q \ge 1$，都有 $\lvert \sqrt[3]{2} - p/q \rvert \ge \frac{1}{9 q^3}$！

</details>

3. **在 Hermite 证明 $e$ 是超越数的步骤里，如果我们不小心允许 $c_0 = 0$（即 $c_1 e + c_2 e^2 + \cdots + c_n e^n = 0$），证明会在哪一步失效？该如何立刻补救？**

<details markdown="1">
<summary>点击显示答案</summary>

同余式为 $J \equiv -c_0 (-1)^{np}(n!)^p \pmod p$。如果 $c_0 = 0$，那么右侧变成 $0 \pmod p$，我们就无法推出 $J \not\equiv 0 \pmod p$，也就得不到 $\lvert J \rvert \ge 1$ 的下界！

补救极度简单（1 秒钟）：因为方程非零，设 $c_m$ 是第一个非零系数（$c_0 = \cdots = c_{m-1} = 0,\; c_m \ne 0$）。在原方程两侧同除以 $e^m \ne 0$，立即化为 $c_m + c_{m+1} e + \cdots + c_n e^{n-m} = 0$，新的常数项 $c_m \ne 0$，证明照常无缝运行！

</details>

4. **用 Lindemann–Weierstrass 定理证明：对任意非零代数数 $\alpha \ne 0$，数字 $\sin\alpha$ 与 $\cos\alpha$ 都是超越数！（顺便推出 $\ln r$ 对一切有理数 $r \gt 0, r \ne 1$ 都是超越数。）**

<details markdown="1">
<summary>点击显示答案</summary>

**(1) $\cos\alpha$ 与 $\sin\alpha$**：反设 $\cos\alpha$ 是代数数。因为 $\alpha \ne 0$ 是代数数，所以 $i\alpha, -i\alpha, 0$ 是三个**互不相同**的代数数！由欧拉公式 $\cos\alpha = \frac{e^{i\alpha}+e^{-i\alpha}}{2}$，得到非平凡代数数线性关系：

$$e^{i\alpha} + e^{-i\alpha} - (2\cos\alpha)\, e^0 = 0,$$

直接违背 Lindemann–Weierstrass 定理！同理若 $\sin\alpha$ 是代数数，则 $e^{i\alpha} - e^{-i\alpha} - (2i\sin\alpha)e^0 = 0$ 同样违背定理！故二者均超越。

**(2) $\ln r$（$r\in\mathbb{Q}_{\gt 0}, r\ne 1$）**：反设 $\beta := \ln r$ 是代数数。因 $r \ne 1$，故 $\beta \ne 0$，所以 $\beta, 0$ 是两个互不相同的代数数！而 $e^\beta - r e^0 = r - r = 0$ 是非平凡有理线性关系，再次违背 Lindemann–Weierstrass 定理！故 $\ln r$ 必超越。

</details>

5. **结合曲线有理点三分律，解释费马方程 $x^n + y^n = z^n$（$n \ge 4$）在 Faltings 定理成立后的状态——为什么 Faltings 证明了“只有有限个本原整数解”，却没有立即等于 Wiles 证明的费马大定理？**

<details markdown="1">
<summary>点击显示答案</summary>

光滑射影平面曲线 $x^n + y^n = z^n$ 的亏格由次数-亏格公式给出：

$$g = \frac{(n - 1)(n - 2)}{2}.$$

- $n = 2$：$g = 0$，有无穷多本原毕达哥拉斯三元组（如 $(3,4,5)$ 参数化）；
- $n = 3$：$g = 1$（椭圆曲线，已知秩为 $0$，仅有限平凡解）；
- $n \ge 4$：$g \ge \frac{3\cdot 2}{2} = 3 \ge 2$！因此 **Faltings 定理**立刻保证了：对**每一个固定**的 $n \ge 4$，费马方程在 $\mathbb{Q}$ 上至多只有**有限个**本原整数解（例如 $(1,0,1),(0,1,1)$ 等平凡解之外至多有限个）！

但 Faltings 定理距离费马大定理还差**两座大山**：
1. **“有限”不等于“零”**：Faltings 证明是非有效的，不能给出解高度上界来排除非平凡解；
2. **不能对 $n$ 一致控制**：Faltings 只对每个固定的 $n$ 说“有限个”，不排除某个极其巨大的素数 $n = p$ 突然冒出一组非平凡解！

要彻底把“有限”压成“恰好零个非平凡解且对所有 $n$ 成立”，必须走 [第 7 章](./07-modular-forms-and-modularity.md) 的 Frey 曲线 + Ribet 降级 + Wiles 模性定理之路。

</details>

---

## 参考

- A. Baker, *Transcendental Number Theory*, Cambridge University Press (1975), Ch. 1–4（Hermite、Lindemann–Weierstrass、Gelfond–Schneider 与 Baker 对数线性形式原著作者亲笔）。
- M. Hindry & J. H. Silverman, *Diophantine Geometry: An Introduction*, Springer GTM 201 (2000), Part D（Roth 定理、Siegel 定理与 Vojta 猜想概览）。
- W. M. Schmidt, *Diophantine Approximation*, Springer LNM 785 (1980), Ch. I, V–VI（连分数、Roth 与 Schmidt 子空间定理）。
- E. Bombieri & W. Gubler, *Heights in Diophantine Geometry*, Cambridge University Press (2006), Ch. 6, 11（Roth 与 Faltings 定理的现代算术几何版本）。
