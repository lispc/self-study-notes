# 模形式、Hecke 算子与椭圆曲线的模性

> **路线图位置**：数论与自守形式 · 第二部分 · 第 7 章
> **前置知识**：[第 2 章 解析延拓、完备化与函数方程](./02-analytic-continuation-functional-equation.md)、[代数几何第 2 章 曲线、椭圆曲线与阿贝尔簇](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[代数几何第 4 章 点计数与 Hasse–Weil Zeta 函数](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)
> **学习目标**：掌握模群 $\mathrm{SL}_2(\mathbb{Z})$、同余子群 $\Gamma_0(N)$ 与权 $k$ 尖点模形式的定义；熟悉 Ramanujan $\Delta$ 函数的构造；用 Hecke 算子导出傅里叶系数的积性与递推，并完整推导 Hecke $L$-函数的解析延拓与函数方程；理解椭圆曲线模性定理、费马大定理纲要以及对称幂 $L$-函数 $L(s,\operatorname{Sym}^m E)$。

---

## 1. 一句话总结

**权 $k$ 尖点模形式是上半平面上具有极大离散对称性且在无穷远与尖点处指数衰减的全纯函数；其 Hecke 特征值自带欧拉乘积与全平面函数方程，而模性定理惊人地断言：$\mathbb{Q}$ 上每一条椭圆曲线的算术 $L$-函数 $L(E,s)$，都恰好等于某个权 $2$ 尖点新形式的 $L$-函数 $L(s,f)$。**

---

## 2. 上半平面、模群与同余子群

### 2.1 上半平面上的 Möbius 作用

记复上半平面为

$$\mathbb{H} = \{\tau \in \mathbb{C} \colon \mathrm{Im}(\tau) \gt 0\}.$$

对任意矩阵 $\gamma = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in \mathrm{GL}_2^+(\mathbb{R})$（实 $2\times 2$ 矩阵且 $\det\gamma \gt 0$），定义分式线性（Möbius）变换：

$$\gamma\cdot\tau = \frac{a\tau + b}{c\tau + d}.$$

一个直接的代数计算给出虚部变换律：

$$\mathrm{Im}(\gamma\cdot\tau) = \frac{\det(\gamma)\,\mathrm{Im}(\tau)}{\lvert c\tau + d\rvert^2}.$$

由于 $\det\gamma \gt 0$，该作用保持 $\mathbb{H}$ 不变。定义**自守因子** $j(\gamma,\tau) := c\tau + d$，直接展开矩阵乘法可验证它满足**上循环恒等式**：

$$j(\gamma_1\gamma_2, \tau) = j(\gamma_1, \gamma_2\cdot\tau)\,j(\gamma_2,\tau).$$

由此，对任意整数 $k$，定义权重为 $k$ 的**斜杠算子（slash operator）**：

$$(f\mid_k \gamma)(\tau) := (\det\gamma)^{k/2}\,j(\gamma,\tau)^{-k}\,f(\gamma\cdot\tau).$$

上循环恒等式确保这是一个合法的右群作用：$(f\mid_k\gamma_1)\mid_k\gamma_2 = f\mid_k(\gamma_1\gamma_2)$。注意标量矩阵 $\lambda I$（$\lambda \gt 0$）作用为平凡恒等变换。

### 2.2 模群 $\mathrm{SL}_2(\mathbb{Z})$ 与同余子群 $\Gamma_0(N)$

**模群**是行列式为 $1$ 的整数矩阵群 $\mathrm{SL}_2(\mathbb{Z})$。它由两个极简的矩阵生成：

$$T = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\quad (\tau\mapsto\tau+1), \qquad S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}\quad \left(\tau\mapsto -\frac{1}{\tau}\right).$$

它在上半平面上有一个经典的基本域 $\mathcal{F} = \{\tau\in\mathbb{H}\colon \lvert\mathrm{Re}(\tau)\rvert \le \frac{1}{2},\ \lvert\tau\rvert \ge 1\}$（边界按 $T,S$ 成对粘合）。

为了处理一般导子 $N\in\mathbb{Z}_{\ge 1}$ 的算术对象，需要引入**同余子群**，最常用的是以下三个有限指数子群：

$$\begin{aligned}
\Gamma(N) &= \left\{\begin{pmatrix} a & b \\ c & d \end{pmatrix}\in\mathrm{SL}_2(\mathbb{Z}) \;\colon\; \begin{pmatrix} a & b \\ c & d \end{pmatrix} \equiv \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} \pmod N\right\}, \\
\Gamma_1(N) &= \left\{\begin{pmatrix} a & b \\ c & d \end{pmatrix}\in\mathrm{SL}_2(\mathbb{Z}) \;\colon\; c\equiv 0,\ a\equiv d\equiv 1 \pmod N\right\}, \\
\Gamma_0(N) &= \left\{\begin{pmatrix} a & b \\ c & d \end{pmatrix}\in\mathrm{SL}_2(\mathbb{Z}) \;\colon\; c\equiv 0 \pmod N\right\}.
\end{aligned}$$

显然 $\Gamma(N)\subseteq \Gamma_1(N)\subseteq \Gamma_0(N)\subseteq \mathrm{SL}_2(\mathbb{Z})$。我们称 $N$ 为**水平（level）**。

商空间 $\Gamma_0(N)\backslash\mathbb{H}$ 是非紧的 Riemann 面；为了将其紧致化，需要添入有限个**尖点（cusps）**，即 $\Gamma_0(N)\backslash(\mathbb{Q}\cup\{\infty\}) = \Gamma_0(N)\backslash\mathbb{P}^1(\mathbb{Q})$。紧致化后的 Riemann 面记作模曲线 $X_0(N)$。（对 $\mathrm{SL}_2(\mathbb{Z})$ 只有一个尖点，即 $\infty$。）

---

## 3. 模形式、尖点形式与 Ramanujan $\Delta$ 函数

### 3.1 严格定义与 $q$-展开

设 $\Gamma$ 是同余子群（主要考虑 $\Gamma_0(N)$ 或 $\mathrm{SL}_2(\mathbb{Z})$），$k\in\mathbb{Z}$。上半平面上的函数 $f\colon\mathbb{H}\to\mathbb{C}$ 称为权 $k$ 的**全纯模形式**（记作 $f\in M_k(\Gamma)$），如果满足：
1. **全纯性**：$f$ 在 $\mathbb{H}$ 上全纯；
2. **弱模性**：对一切 $\gamma = \begin{pmatrix}a&b\\c&d\end{pmatrix}\in\Gamma$，有

$$\boxed{\;f\!\left(\frac{a\tau+b}{c\tau+d}\right) = (c\tau+d)^k f(\tau)\;}$$

（即 $f\mid_k\gamma = f$）；
3. **尖点处全纯**：对一切 $\alpha\in\mathrm{SL}_2(\mathbb{Z})$，函数 $(f\mid_k\alpha)(\tau)$ 当 $\mathrm{Im}(\tau)\to+\infty$ 时有界。

注意：当 $-I\in\Gamma$（例如 $\Gamma=\Gamma_0(N)$）时，代入 $\gamma=-I$ 得 $f(\tau)=(-1)^k f(\tau)$，因此对奇数权 $k$ 只有 $f\equiv 0$。

因为 $T = \begin{pmatrix}1&1\\0&1\end{pmatrix}\in\Gamma_0(N)$，所以 $f(\tau+1)=f(\tau)$。作换元 $q = e^{2\pi i\tau}$，这将 $\mathbb{H}$ 映到穿孔单位圆盘 $0\lt\lvert q\rvert\lt 1$，且 $\mathrm{Im}(\tau)\to+\infty \iff q\to 0$。因此条件 3 恰好意味着 $f$ 在 $q=0$ 处可去奇点，从而有收敛的 **傅里叶 $q$-展开**：

$$f(\tau) = \sum_{n=0}^\infty a_n q^n \qquad (q = e^{2\pi i\tau}).$$

同理，对每个尖点 $\alpha(\infty)$，$(f\mid_k\alpha)(\tau)$ 也有一个（按 $q^{1/h}$ 展开的）傅里叶级数，其常数项记为该尖点处的值。

**定义（尖点形式）**：若 $f\in M_k(\Gamma)$ 在**所有**尖点处的常数项都为零（对 $\mathrm{SL}_2(\mathbb{Z})$ 即 $a_0 = 0$，也就是 $f(\tau)=\sum_{n=1}^\infty a_n q^n$），则称 $f$ 为权 $k$ 的**尖点形式（cusp form）**，全体记作 $S_k(\Gamma)$。

尖点形式在所有尖点处都像 $O(e^{-2\pi y/h})$ 一样指数衰减——正是这一性质使得它们的 Mellin 变换可以全平面收敛！

### 3.2 经典范例：Eisenstein 级数与 Ramanujan $\Delta$ 函数

对于偶数 $k\ge 4$，定义 **Eisenstein 级数**：

$$G_k(\tau) = \sum_{(m,n)\in\mathbb{Z}^2\setminus\{(0,0)\}} \frac{1}{(m\tau + n)^k}.$$

由于 $k\ge 4\gt 2$，该二重级数绝对收敛。作换元 $\gamma\cdot\tau$ 只是重排格点 $\mathbb{Z}\tau+\mathbb{Z}$ 的求和次序，立刻得 $G_k\in M_k(\mathrm{SL}_2(\mathbb{Z}))$。归一化后记作 $E_k(\tau) = \frac{G_k(\tau)}{2\zeta(k)}$，其 $q$-展开为（$B_k$ 为 Bernoulli 数，$\sigma_{k-1}(n)=\sum_{d\mid n} d^{k-1}$）：

$$E_k(\tau) = 1 - \frac{2k}{B_k}\sum_{n=1}^\infty \sigma_{k-1}(n)\,q^n.$$

最著名的两个生成元是权 $4$ 和权 $6$（它们自由生成整个分次代数 $\bigoplus_{k} M_k(\mathrm{SL}_2(\mathbb{Z})) = \mathbb{C}[E_4, E_6]$）：

$$\begin{aligned}
E_4(\tau) &= 1 + 240\sum_{n=1}^\infty \sigma_3(n)\,q^n = 1 + 240q + 2160q^2 + 6720q^3 + \cdots, \\
E_6(\tau) &= 1 - 504\sum_{n=1}^\infty \sigma_5(n)\,q^n = 1 - 504q - 16632q^2 - 122976q^3 + \cdots.
\end{aligned}$$

由复分析留数定理可导出著名的价公式（valence formula），从而算得对 $\mathrm{SL}_2(\mathbb{Z})$：
- $M_0 = \mathbb{C}$，$M_2 = 0$；
- 对所有 $k\lt 12$ 都有 $S_k(\mathrm{SL}_2(\mathbb{Z})) = 0$；
- 权 $12$ 是**第一个出现非零尖点形式**的权重，且 $\dim S_{12}(\mathrm{SL}_2(\mathbb{Z})) = 1$！

因为 $E_4^3$ 与 $E_6^2$ 都是权 $12$ 的模形式且常数项都是 $1$，它们的差常数项为 $0$，必为尖点形式。除以 $q$ 的系数 $1728 = 12^3$，就得到历史上最著名的模形式——**模判别式 / Ramanujan 尖点形式 $\Delta(\tau)$**：

$$\boxed{\;\Delta(\tau) = \frac{E_4(\tau)^3 - E_6(\tau)^2}{1728} = q\prod_{n=1}^\infty (1 - q^n)^{24} = \sum_{n=1}^\infty \tau(n)\,q^n \in S_{12}(\mathrm{SL}_2(\mathbb{Z})).\;}$$

展开前几项检验（注意外面有一个 $q$）：
- $q\cdot 1 \implies \tau(1) = 1$；
- $q\cdot(-24q) \implies \tau(2) = -24$；
- $q\cdot\bigl(\binom{24}{2} - 24\bigr)q^2 = (276-24)q^3 \implies \tau(3) = 252$；
- $q\cdot\bigl(-\binom{24}{3} + (-24)(-24) - 24\bigr)q^3 = (-2024+576-24)q^4 \implies \tau(4) = -1472$。

Ramanujan 在 1916 年凭惊人直觉猜想了 $\tau(n)$ 的三个神奇性质：
1. 若 $\gcd(m,n)=1$，则 $\tau(mn)=\tau(m)\tau(n)$；
2. 对素数 $p$ 与 $r\ge 1$，有 $\tau(p^{r+1}) = \tau(p)\tau(p^r) - p^{11}\tau(p^{r-1})$；
3. 对所有素数 $p$，有 $\lvert\tau(p)\rvert \le 2p^{11/2}$。

前两条由 Mordell 在 1917 年利用 Hecke 算子原型迅速证明；而第三条（Ramanujan 猜想）直到 1974 年才由 Deligne 作为 [Weil 猜想](../../algebraic-geometry/docs/05-weil-conjectures.md) 的推论攻克！

---

## 4. Hecke 算子与归一化本征形式

### 4.1 Hecke 算子 $T_p$ 的定义与作用

为什么一个解析函数的傅里叶系数会有数论上的积性和递推？秘密在于 $M_k(\mathrm{SL}_2(\mathbb{Z}))$ 上有一族互相交换的线性算子——**Hecke 算子**。

对素数 $p$ 和 $f\in M_k(\mathrm{SL}_2(\mathbb{Z}))$，定义：

$$(T_p f)(\tau) := p^{k-1} f(p\tau) + \frac{1}{p}\sum_{j=0}^{p-1} f\!\left(\frac{\tau + j}{p}\right).$$

它恰好是对行列式为 $p$ 的整数矩阵集合 $M_2(\mathbb{Z})_p$ 在左乘 $\mathrm{SL}_2(\mathbb{Z})$ 下的一组完备代表系 $\left\{\begin{pmatrix}p&0\\0&1\end{pmatrix}\right\} \cup \left\{\begin{pmatrix}1&j\\0&p\end{pmatrix}\colon 0\le j\le p-1\right\}$ 求斜杠算子平均（乘以 $p^{k/2-1}$）。因此 $T_p$ 保持 $M_k(\mathrm{SL}_2(\mathbb{Z}))$ 与 $S_k(\mathrm{SL}_2(\mathbb{Z}))$ 不变！

（对于 $\Gamma_0(N)$：当 $p\nmid N$ 时 $T_p$ 的公式完全相同；当 $p\mid N$ 时去掉第一项，即 $(U_p f)(\tau) = \frac{1}{p}\sum_{j=0}^{p-1} f(\frac{\tau+j}{p})$。）

把 $f(\tau)=\sum_{m=0}^\infty a_m q^m$ 代入 $T_p f$，利用单位根正交性

$$\frac{1}{p}\sum_{j=0}^{p-1} e^{2\pi i m j / p} = \begin{cases} 1, & p\mid m, \\ 0, & p\nmid m, \end{cases}$$

我们立刻算出 $T_p f$ 的第 $n$ 个傅里叶系数：

$$\boxed{\;a_n(T_p f) = a_{pn}(f) + p^{k-1} a_{n/p}(f)\;}$$

（约定当 $p\nmid n$ 时 $a_{n/p}=0$）。

### 4.2 归一化本征形式推出积性与递推

假设非零尖点形式 $f\in S_k(\mathrm{SL}_2(\mathbb{Z}))$ 是所有 $T_p$ 的公共本征函数，即 $T_p f = \lambda_p f$，且**归一化**为 $a_1(f) = 1$（称为**归一化本征形式**，normalized eigenform）。

1. 在系数公式中取 $n=1$（显然 $p\nmid 1$）：

$$\lambda_p = \lambda_p a_1(f) = a_1(T_p f) = a_p(f).$$

也就是说，**特征值就是第 $p$ 个傅里叶系数本身**！
2. 取与 $p$ 互素的 $n$（$p\nmid n$）：

$$a_p a_n = a_{pn}.$$

重复使用并推广到 $T_{mn} = T_m T_n$（$\gcd(m,n)=1$），立即得到**积性**：

$$a_{mn} = a_m a_n \qquad (\gcd(m,n) = 1).$$

3. 取 $n = p^r$（$r\ge 1$）：

$$a_p a_{p^r} = a_{p^{r+1}} + p^{k-1} a_{p^{r-1}} \implies \boxed{\;a_{p^{r+1}} = a_p a_{p^r} - p^{k-1} a_{p^{r-1}}.\;}$$

现在回头看 $\Delta(\tau)$：由于 $\dim S_{12}(\mathrm{SL}_2(\mathbb{Z})) = 1$，而 $T_p$ 把 $S_{12}$ 映回自身，**$\Delta$ 被迫成为所有 $T_p$ 的公共本征形式**！而且 $\tau(1)=1$，所以 Ramanujan 的前两个猜想在三行之内就自动成立了！用刚才算过的数字验证 $p=2, r=1$：

$$\tau(2)^2 - 2^{11}\tau(1) = (-24)^2 - 2048 = 576 - 2048 = -1472 = \tau(4),$$

分毫不差！

更一般地，在 $S_k(\mathrm{SL}_2(\mathbb{Z}))$ 上配备 **Petersson 内积**：

$$\langle f, g\rangle := \int_{\mathcal{F}} f(\tau)\,\overline{g(\tau)}\,y^k\,\frac{\mathrm{d}x\,\mathrm{d}y}{y^2} \qquad (\tau = x+iy).$$

可以证明所有 $T_p$ 彼此交换，且关于 Petersson 内积是**自伴（Hermitian）算子**。由有限维谱定理，$S_k(\mathrm{SL}_2(\mathbb{Z}))$ 总有一组由归一化本征形式组成的正交基！（在 $\Gamma_0(N)$ 上，还要剔除从低水平 $M\mid N, M\lt N$ 通过 $f(d\tau)$ 嵌入的"旧形式"，其正交补称为**新形式子空间** $S_k^{\mathrm{new}}(\Gamma_0(N))$，上面的 Hecke 本征基由唯一的归一化**新形式 newform** 构成。）

---

## 5. Hecke $L$-函数、解析延拓与函数方程

### 5.1 欧拉乘积与收敛性

设 $f(\tau)=\sum_{n=1}^\infty a_n q^n \in S_k(\mathrm{SL}_2(\mathbb{Z}))$ 是归一化本征形式。定义它的 **Hecke $L$-函数**：

$$L(s, f) := \sum_{n=1}^\infty \frac{a_n}{n^s}.$$

先看收敛域。由于 $f$ 是尖点形式，函数 $\tau \mapsto y^{k/2}\lvert f(\tau)\rvert$ 在 $\mathrm{SL}_2(\mathbb{Z})$ 下不变（因为 $\mathrm{Im}(\gamma\tau)^{k/2}\lvert f(\gamma\tau)\rvert = \frac{y^{k/2}}{\lvert c\tau+d\rvert^k}\lvert c\tau+d\rvert^k\lvert f(\tau)\rvert = y^{k/2}\lvert f(\tau)\rvert$），且在尖点 $y\to\infty$ 处趋于 $0$，因此在整个 $\mathbb{H}$ 上有界：$\lvert f(x+iy)\rvert \le C y^{-k/2}$。提取傅里叶系数并取 $y = 1/n$：

$$\lvert a_n\rvert = \left\lvert\int_0^1 f(x+iy)\,e^{-2\pi i n(x+iy)}\,\mathrm{d}x\right\rvert \le C y^{-k/2} e^{2\pi n y} = C e^{2\pi}\, n^{k/2}.$$

这就是 **Hecke 界** $\lvert a_n\rvert \ll n^{k/2}$！因此 $L(s,f)$ 至少在右半平面 $\mathrm{Re}(s) \gt \frac{k}{2} + 1$ 上绝对收敛（由 Deligne 定理 $\lvert a_p\rvert\le 2p^{(k-1)/2}$，实际在 $\mathrm{Re}(s) \gt \frac{k+1}{2}$ 上绝对收敛）。

利用系数的积性与递推关系，检验局部级数乘积：

$$\left(\sum_{r=0}^\infty a_{p^r} X^r\right)(1 - a_p X + p^{k-1} X^2) = a_1 + (a_p - a_p a_1)X + \sum_{r=1}^\infty \underbrace{(a_{p^{r+1}} - a_p a_{p^r} + p^{k-1}a_{p^{r-1}})}_{=\,0} X^{r+1} = 1.$$

取 $X = p^{-s}$，得到 2 次欧拉乘积：

$$\boxed{\;L(s, f) = \prod_p \frac{1}{1 - a_p p^{-s} + p^{k-1-2s}}.\;}$$

（对于 $\Gamma_0(N)$ 上的归一化新形式 $f\in S_k^{\mathrm{new}}(\Gamma_0(N))$，坏素数 $p\mid N$ 处的因子改为 $(1 - a_p p^{-s})^{-1}$，其中 $a_p\in\{0, \pm p^{k/2-1}\}$.)

### 5.2 完备化与函数方程（$\mathrm{SL}_2(\mathbb{Z})$ 完整推导）

定义完备化 $L$-函数为 $f(iy)$ 的 **Mellin 变换**：

$$\Lambda(s, f) := \int_0^\infty f(iy)\,y^{s-1}\,\mathrm{d}y.$$

在收敛域 $\mathrm{Re}(s)\gt \frac{k}{2}+1$ 内，将 $f(iy) = \sum_{n=1}^\infty a_n e^{-2\pi ny}$ 代入并逐项积分（换元 $t = 2\pi ny$）：

$$\Lambda(s, f) = \sum_{n=1}^\infty a_n \int_0^\infty e^{-2\pi ny} y^{s-1}\,\mathrm{d}y = \sum_{n=1}^\infty a_n (2\pi n)^{-s}\Gamma(s) = (2\pi)^{-s}\Gamma(s)\,L(s,f).$$

现在利用 $S = \begin{pmatrix}0&-1\\1&0\end{pmatrix}$ 的模变换律 $f(-1/\tau) = \tau^k f(\tau)$。代入 $\tau = iy$，得到

$$f\!\left(\frac{i}{y}\right) = (iy)^k f(iy) = i^k y^k f(iy) = (-1)^{k/2} y^k f(iy)$$

（记住 $k$ 是偶数！）。将积分拆为 $\int_1^\infty + \int_0^1$，对第二段作倒数换元 $y\mapsto 1/y$（$\frac{\mathrm{d}y}{y}\mapsto -\frac{\mathrm{d}y}{y}$）：

$$\begin{aligned}
\Lambda(s, f) &= \int_1^\infty f(iy)\,y^{s-1}\,\mathrm{d}y + \int_1^\infty f\!\left(\frac{i}{y}\right) y^{-s-1}\,\mathrm{d}y \\
&= \int_1^\infty f(iy)\,\bigl(y^{s-1} + (-1)^{k/2} y^{k-s-1}\bigr)\,\mathrm{d}y.
\end{aligned}$$

由于 $f$ 是尖点形式，$y\to+\infty$ 时 $\lvert f(iy)\rvert = O(e^{-2\pi y})$ 指数衰减，压制住任何幂函数 $y^{s-1}$！因此右端积分在**整个复平面 $s\in\mathbb{C}$** 上绝对且内闭一致收敛，从而：
1. **$\Lambda(s,f)$（以及 $L(s,f)$）延拓为全平面整函数**；
2. 将 $s$ 替换为 $k-s$，右端乘上一个 $(-1)^{k/2}$，立刻导出**函数方程**：

$$\boxed{\;\Lambda(s, f) = (-1)^{k/2}\,\Lambda(k - s, f).\;}$$

> **$\Gamma_0(N)$ 的推广**：对于新形式 $f\in S_k^{\mathrm{new}}(\Gamma_0(N))$，利用 Fricke 对合 $W_N = \begin{pmatrix}0&-1\\N&0\end{pmatrix}$，它满足 $f\mid_k W_N = w_f f$（$w_f = \pm 1$）。定义 $\Lambda(s,f) = N^{s/2}(2\pi)^{-s}\Gamma(s)L(s,f)$，同样的换元 $y\mapsto 1/(Ny)$ 给出整延拓与函数方程：
>
> $$\Lambda(s, f) = i^k w_f\,\Lambda(k - s, f).$$
>
> 特别地，当 $k=2$ 时 $i^2 w_f = -w_f =: w_E \in \{\pm 1\}$（椭圆曲线的根数）。

### 5.3 解析归一化：把临界线搬到 $\mathrm{Re}(s) = \frac{1}{2}$

上面函数方程的对称中心是 $\mathrm{Re}(s) = \frac{k}{2}$，而不是黎曼 $\zeta$ 函数的 $\frac{1}{2}$。只需作一次简单的平移（称为**解析归一化**）：

$$s \longmapsto s + \frac{k-1}{2}, \qquad \tilde a_p := \frac{a_p}{p^{(k-1)/2}}.$$

检验一下平移后的欧拉因子与函数方程：
- 欧拉因子：$1 - a_p p^{-(s+(k-1)/2)} + p^{k-1-2(s+(k-1)/2)} = 1 - \tilde a_p p^{-s} + p^{-2s}$！
- 对称中心：$k - \bigl(s + \frac{k-1}{2}\bigr) = (1 - s) + \frac{k-1}{2}$，所以函数方程变成 $s \leftrightarrow 1 - s$，对称中心精确落到 **$\mathrm{Re}(s) = \frac{1}{2}$**！
- Deligne 界变为 $\lvert\tilde a_p\rvert \le 2$，正好意味着二次多项式 $1 - \tilde a_p X + X^2 = (1 - \tilde\alpha_p X)(1 - \tilde\beta_p X)$ 的两个根都在单位圆上（$\lvert\tilde\alpha_p\rvert = \lvert\tilde\beta_p\rvert = 1$）！

这个平移将在[第 8 章](./08-cuspidal-automorphic-representations.md)中化身为自守表示的"幺正归一化"，并在[第 9 章](./09-langlands-reciprocity-and-grh.md)中直接解释 $L(M,s) = L(s - k_{\mathrm{mot}}/2, \pi)$ 里的偏移！

---

## 6. 椭圆曲线的模性定理与费马大定理纲要

### 6.1 椭圆曲线的模性（Taniyama–Shimura–Wiles）

回顾[代数几何第 4 章](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)：设 $E$ 是定义在 $\mathbb{Q}$ 上的椭圆曲线，导子为 $N$。对好约化素数 $p\nmid N$，定义 $a_p(E) = p + 1 - \#E(\mathbb{F}_p)$。其 Hasse–Weil $L$-函数为

$$L(E, s) = \prod_{p\nmid N} \frac{1}{1 - a_p(E) p^{-s} + p^{1-2s}} \cdot \prod_{p\mid N} L_p(E, s).$$

对比前面权 $k=2$ 尖点新形式 $f\in S_2^{\mathrm{new}}(\Gamma_0(N))$ 的欧拉因子 $(1 - a_p(f)p^{-s} + p^{1-2s})^{-1}$——**长得一模一样！** 连 Hasse 界 $\lvert a_p(E)\rvert \le 2\sqrt{p}$ 都与 Deligne 界 $\lvert a_p(f)\rvert \le 2p^{(2-1)/2}$ 完全吻合。这绝非巧合：

**定理（模性定理：Wiles 1995；Taylor–Wiles 1995；Breuil–Conrad–Diamond–Taylor 2001）**：设 $E$ 是 $\mathbb{Q}$ 上任意导子为 $N$ 的椭圆曲线。则存在唯一的归一化权 $2$ 尖点新形式 $f\in S_2^{\mathrm{new}}(\Gamma_0(N))$（其傅里叶系数均为整数 $a_n(f)\in\mathbb{Z}$），使得

$$\boxed{\;L(E, s) = L(s, f), \qquad \text{即对所有素数 } p \text{ 有 } a_p(E) = a_p(f).\;}$$

从几何上看，这意味着存在一个非恒常的有理映射 $X_0(N) \to E$（模曲线的参数化）；从[第 5 章](./05-galois-representations-artin-l-functions.md)伽罗瓦表示的视角看，这意味着 $E$ 的 $\ell$-进 Tate 模表示 $\rho_{E,\ell}\colon\mathrm{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})\to\mathrm{GL}_2(\mathbb{Q}_\ell)$ 与 $f$ 附带的 $\ell$-进伽罗瓦表示 $\rho_{f,\ell}$ 同构！

模性定理的直接推论之一，是每条 $E/\mathbb{Q}$ 的 $L$-函数 $L(E,s)$ 都自动具有**全平面整延拓**和函数方程 $\Lambda(E,s) = w_E\,\Lambda(E, 2-s)$——否则连 BSD 猜想在中心点 $s=1$ 处都无法陈述！

### 6.2 通向费马大定理的逻辑链

1986 年至 1995 年间，著名的"反证法四步链"彻底解决了悬置 358 年的费马大定理（$x^p + y^p = z^p$ 对奇素数 $p\ge 3$ 无非零整数解）：

1. **Frey–Hellegouarch 曲线（1984）**：假设存在素数 $p\ge 5$ 与非零互素整数 $a,b,c$ 满足 $a^p + b^p = c^p$（不妨设 $a\equiv -1\pmod 4,\ 2\mid b$）。构造半稳定椭圆曲线

$$E_{a,b,c}\colon y^2 = x(x - a^p)(x + b^p).$$

它的判别式 $\Delta_E = 16(abc)^{2p}$ 是一个高次幂乘 $16$，导子 $N_E = \mathrm{rad}(abc)$（所有奇素因子都只出现一次）。
2. **Ribet 降水平定理（1986/1990，证明 Serre $\varepsilon$-猜想特例；Serre 猜想、Tate 曲线判别法与 $R=\mathbb{T}$ 的完整展开见[第 7s2 章](./07s2-mod-p-galois-representations-serre-conjecture.md)）**：若 $E_{a,b,c}$ 是模的，由于 $\Delta_E$ 几乎处处是 $p$ 次幂，它所给出的模 $p$ 伽罗瓦表示 $\bar\rho_{E,p}$ 可以把水平 $N_E$ 中的所有奇素因子全部剥掉，降为**来自权 $2$、水平 $2$ 的尖点新形式**：$f \in S_2(\Gamma_0(2))$！
3. **维度为零的致命矛盾**：算一下模曲线 $X_0(2)$ 的亏格，它是 $g(X_0(2)) = 0$，因此

$$\dim S_2(\Gamma_0(2)) = g(X_0(2)) = 0!$$

根本不存在这样的尖点形式 $f$！
4. **Wiles 与 Taylor–Wiles（1995）**：利用 $R = \mathbb{T}$ 形变环同构技巧，证明了 $\mathbb{Q}$ 上**所有半稳定椭圆曲线**都是模的。于是矛盾成立，费马大定理得证！

---

## 7. 对称幂 $L$-函数 $L(s, \operatorname{Sym}^m E)$

对椭圆曲线 $E/\mathbb{Q}$ 的好素数 $p\nmid N$，把局部欧拉多项式分解为根：

$$1 - a_p(E) X + p X^2 = (1 - \alpha_p X)(1 - \beta_p X), \qquad \alpha_p + \beta_p = a_p(E),\quad \alpha_p\beta_p = p.$$

在[抽象代数第 6 章](../../abstract-algebra/docs/06-group-representations.md)中，如果一个 2 维表示 $V$ 的 Frobenius 本征值是 $\{\alpha_p, \beta_p\}$，那么它的 **$m$ 次对称幂** $\operatorname{Sym}^m V$ 是 $m+1$ 维表示，本征值为 $\{\alpha_p^m, \alpha_p^{m-1}\beta_p, \dots, \beta_p^m\}$。据此定义**第 $m$ 个对称幂 $L$-函数**：

$$L(s, \operatorname{Sym}^m E) := \prod_{p\nmid N} \prod_{j=0}^m \frac{1}{1 - \alpha_p^j \beta_p^{m-j} p^{-s}} \cdot \prod_{p\mid N} L_p(s, \operatorname{Sym}^m E).$$

（当 $m=0$ 时是 $\zeta(s)$；$m=1$ 时是 $L(E,s)$；$m=2$ 时对应 3 维表示，其自守性由 Gelbart–Jacquet 于 1978 年建立！）

经过数十年的推进，**Newton 与 Thorne（2021）**利用强有力的自守提升定理，彻底证明了：对 $\mathbb{Q}$ 上任意无复乘（non-CM）的椭圆曲线 $E$（以及更一般地无 CM 权 $\ge 2$ 尖点本征形式），**所有**对称幂 $\operatorname{Sym}^m E$（$m=1,2,3,\dots$）都对应于 $\mathrm{GL}_{m+1}(\mathbb{A}_{\mathbb{Q}})$ 的尖点自守表示！（而 CM 曲线的 $\operatorname{Sym}^m$ 会分解为已知的 $\mathrm{GL}_1$ 和 $\mathrm{GL}_2$ 自守部分。）

由此，每个 $L(s,\operatorname{Sym}^m E)$ 都拥有全平面整延拓与函数方程（对称中心在 $\mathrm{Re}(s) = \frac{m+1}{2}$；做归一化 $\tilde\alpha_p = \alpha_p/\sqrt{p}, \tilde\beta_p = \beta_p/\sqrt{p}$ 后中心在 $\frac{1}{2}$）。这一系列 $L$-函数的解析性质不仅是证明 Sato–Tate 猜想（$a_p(E)/(2\sqrt{p})$ 满足半圆分布）的关键，也直接对应了 2026 年 12 月 19 日 OpenAI 所宣称的关于"椭圆曲线及其对称幂 GRH"的未审稿/争议性进展——我们将在[第 9 章](./09-langlands-reciprocity-and-grh.md)的展望中一并交代。

---

## 8. 小结

- **模形式与尖点形式**：上半平面上满足 $f(\frac{a\tau+b}{c\tau+d})=(c\tau+d)^k f(\tau)$ 且在尖点处常数项为 $0$ 的全纯函数；$\Delta(\tau)=q\prod(1-q^n)^{24}$ 张成 $S_{12}(\mathrm{SL}_2(\mathbb{Z}))$。
- **Hecke 算子与 $L$-函数**：归一化本征形式 $T_p f = a_p f$ 自动给出积性与三项递推，产出 2 次欧拉乘积 $L(s,f)=\prod_p(1-a_p p^{-s}+p^{k-1-2s})^{-1}$；Mellin 变换与 $S$ 变换直接证明 $\Lambda(s,f)=(-1)^{k/2}\Lambda(k-s,f)$ 的整延拓与函数方程，平移 $s\mapsto s+\frac{k-1}{2}$ 将对称中心移至 $\frac{1}{2}$。
- **模性定理与费马大定理**：每条 $E/\mathbb{Q}$ 都对应一个 $f\in S_2^{\mathrm{new}}(\Gamma_0(N))$ 使 $L(E,s)=L(s,f)$；结合 Frey 曲线与 Ribet 降水平直接导出费马大定理。
- **对称幂**：$L(s,\operatorname{Sym}^m E)$（$m+1$ 维欧拉因子）已由 Newton–Thorne（2021）证明自守性，为下一章的 $\mathrm{GL}_n$ 尖点自守表示埋下最鲜活的伏笔。

---

## 自检问题

**1.** 验证虚部变换公式 $\mathrm{Im}\!\left(\frac{a\tau+b}{c\tau+d}\right) = \frac{(ad-bc)\,\mathrm{Im}(\tau)}{\lvert c\tau+d\rvert^2}$ 和自守因子的上循环恒等式 $j(\gamma_1\gamma_2,\tau) = j(\gamma_1,\gamma_2\tau)j(\gamma_2,\tau)$。

<details markdown="1"><summary>点击显示答案</summary>

分子分母同乘 $c\bar\tau + d$：

$$\frac{a\tau+b}{c\tau+d} = \frac{(a\tau+b)(c\bar\tau+d)}{\lvert c\tau+d\rvert^2} = \frac{ac\lvert\tau\rvert^2 + bd + ad\tau + bc\bar\tau}{\lvert c\tau+d\rvert^2}.$$

由于 $a,b,c,d\in\mathbb{R}$，$ac\lvert\tau\rvert^2+bd$ 是实数，而 $\mathrm{Im}(ad\tau+bc\bar\tau) = (ad-bc)\,\mathrm{Im}(\tau)$，立刻得 $\mathrm{Im}(\gamma\tau) = \frac{\det(\gamma)\,\mathrm{Im}(\tau)}{\lvert c\tau+d\rvert^2}$。

对于上循环恒等式，设 $\gamma_1=\begin{pmatrix}a_1&b_1\\c_1&d_1\end{pmatrix}$，$\gamma_2=\begin{pmatrix}a_2&b_2\\c_2&d_2\end{pmatrix}$，注意到 $j(\gamma,\tau)$ 恰好是向量 $\gamma\binom{\tau}{1}$ 的第二个分量。于是

$$j(\gamma_1\gamma_2,\tau) = \text{第二分量 of }\gamma_1\bigl(\gamma_2\tbinom{\tau}{1}\bigr) = \text{第二分量 of }\gamma_1\bigl(j(\gamma_2,\tau)\tbinom{\gamma_2\tau}{1}\bigr) = j(\gamma_1,\gamma_2\tau)\,j(\gamma_2,\tau).$$

</details>

**2.** 证明 $\dim S_{12}(\mathrm{SL}_2(\mathbb{Z})) = 1$（或者更直接地，已知 $\Delta\in S_{12}$ 在 $\mathbb{H}$ 上无零点且在 $\infty$ 处恰有 $1$ 阶零点，证明任何 $f\in S_{12}(\mathrm{SL}_2(\mathbb{Z}))$ 必是 $\Delta$ 的常数倍）。

<details markdown="1"><summary>点击显示答案</summary>

设 $f\in S_{12}(\mathrm{SL}_2(\mathbb{Z}))$。考察商函数 $h(\tau) := f(\tau)/\Delta(\tau)$：
1. 因为 $\Delta(\tau) = q\prod_{n=1}^\infty (1-q^n)^{24}$ 对一切 $\lvert q\rvert\lt 1$（即一切 $\tau\in\mathbb{H}$）均非零，所以 $h(\tau)$ 在 $\mathbb{H}$ 上全纯；
2. $f$ 与 $\Delta$ 具有相同权重 $12$，故 $h(\gamma\tau) = h(\tau)$ 对一切 $\gamma\in\mathrm{SL}_2(\mathbb{Z})$ 成立（权 $0$ 模函数）；
3. 当 $q\to 0$ 时，$f(\tau) = a_1 q + a_2 q^2 + \cdots$ 而 $\Delta(\tau) = q + O(q^2)$，所以 $h(\tau) = a_1 + O(q)$ 在无穷远尖点处有界！

于是 $h$ 是紧致 Riemann 面 $X(1) = \mathrm{SL}_2(\mathbb{Z})\backslash\mathbb{H}^*$ 上的全纯函数。由最大模原理（或 Liouville 定理），紧致连通 Riemann 面上的全纯函数必为常数！故 $h(\tau) \equiv a_1$，即 $f = a_1 \Delta$。

</details>

**3.** 利用 $T_p$ 的系数公式和归一化条件，证明若 $f\in S_k(\mathrm{SL}_2(\mathbb{Z}))$ 满足 $T_p f = a_p f$（$a_1=1$），且 $E_4(\tau) = 1 + 240\sum \sigma_3(n)q^n$ 是 $T_p$ 的本征形式，请直接验证 $a_n(T_2 E_4) = \lambda_2 a_n(E_4)$（至少算 $n=0,1,2$），并求出 $\lambda_2$。

<details markdown="1"><summary>点击显示答案</summary>

这里 $k=4$，故 $p^{k-1} = 2^3 = 8$。系数公式为 $a_n(T_2 E_4) = a_{2n}(E_4) + 8 a_{n/2}(E_4)$。

先列出 $E_4$ 的前几个系数：$a_0 = 1$，$a_1 = 240\sigma_3(1) = 240$，$a_2 = 240\sigma_3(2) = 240(1+8) = 2160$，$a_4 = 240\sigma_3(4) = 240(1+8+64) = 240\times 73 = 17520$。

逐项检验：
- $n=0$：$a_0(T_2 E_4) = a_0 + 8 a_0 = 9 = 9\cdot a_0(E_4)$，提示特征值 $\lambda_2 = 9 = 1 + 2^3 = \sigma_3(2)$！
- $n=1$：$a_1(T_2 E_4) = a_2 + 0 = 2160 = 9\times 240 = 9\,a_1(E_4)$！
- $n=2$：$a_2(T_2 E_4) = a_4 + 8 a_1 = 17520 + 8\times 240 = 17520 + 1920 = 19440 = 9\times 2160 = 9\,a_2(E_4)$！

（注意：Eisenstein 级数未按 $a_1=1$ 归一化，所以它的特征值是 $\sigma_{k-1}(p) = 1 + p^{k-1}$，而不是 $a_p(E_k)$！若把它归一化为 $a_1=1$，则 $a_0 = -\frac{B_k}{2k}$ 而 $a_p = \sigma_{k-1}(p) = \lambda_p$，结论依然一致。）

</details>

**4.** 检验权 $12$ 的 Ramanujan 函数 $\Delta(\tau)$ 的函数方程：若 $\Lambda(s,\Delta) = (2\pi)^{-s}\Gamma(s)L(s,\Delta)$，写出它的对称中心与符号，并由此判定 $L(s,\Delta)$ 在哪些负整数处有平凡零点。

<details markdown="1"><summary>点击显示答案</summary>

对 $k = 12$，函数方程为

$$\Lambda(s, \Delta) = (-1)^{12/2}\,\Lambda(12 - s, \Delta) = +\Lambda(12 - s, \Delta).$$

因此对称中心是 $\mathrm{Re}(s) = \frac{12}{2} = 6$，符号为 $+1$。

因为 $\Lambda(s,\Delta) = (2\pi)^{-s}\Gamma(s)L(s,\Delta)$ 是**整函数**，而 $\Gamma(s)$ 在非正整数 $s = 0, -1, -2, -3, \dots$ 处有单极点，$(2\pi)^{-s}$ 永不为零，所以 $L(s,\Delta)$ 必须在全部非正整数 $s = 0, -1, -2, \dots$ 处有**平凡零点**，以抵消 $\Gamma(s)$ 的极点！（注意：这些点都对应 $12-s \ge 12 \gt 6+1 = 7$，落在右侧绝对收敛半平面内，所以 $\Lambda(12-s,\Delta)\neq 0$，从而每个非正整数都是恰好一阶零点。）

</details>

**5.** 验证归一化对称幂 $L$-函数 $L(s, \operatorname{Sym}^2 E)$ 在好素数 $p\nmid N$ 处的欧拉因子，可以直接用 $a_p(E)$ 与 $p$ 写出来（不需要求根 $\alpha_p,\beta_p$）。

<details markdown="1"><summary>点击显示答案</summary>

已知 $\alpha_p + \beta_p = a_p$ 且 $\alpha_p\beta_p = p$。$\operatorname{Sym}^2 E$ 的三个局部本征值为 $\alpha_p^2, \alpha_p\beta_p, \beta_p^2$。

显然中间项就是 $\alpha_p\beta_p = p$，而首尾两项满足：
- 和：$\alpha_p^2 + \beta_p^2 = (\alpha_p + \beta_p)^2 - 2\alpha_p\beta_p = a_p^2 - 2p$；
- 积：$\alpha_p^2\beta_p^2 = (\alpha_p\beta_p)^2 = p^2$。

因此好素数 $p\nmid N$ 处的局部欧拉因子为

$$L_p(s, \operatorname{Sym}^2 E) = \frac{1}{(1 - p\cdot p^{-s})\bigl(1 - (a_p^2 - 2p)p^{-s} + p^2 p^{-2s}\bigr)} = \frac{1}{(1 - p^{1-s})\bigl(1 - (a_p^2 - 2p)p^{-s} + p^{2-2s}\bigr)}.$$

将 $s$ 平移为 $s + 1$（即 $s \mapsto s + \frac{m}{2}$，这里 $m=2$），就得到对称中心为 $\frac{1}{2}$ 的归一化局部因子 $(1 - p^{-s})^{-1}(1 - (\tilde a_p^2 - 2)p^{-s} + p^{-2s})^{-1}$！

</details>

---

## 参考

- **F. Diamond & J. Shurman**, *A First Course in Modular Forms* (Springer GTM 228), Ch. 1–2（模群、模形式、Eisenstein 级数与 $\Delta$）, Ch. 5（Hecke 算子与 $L$-函数）, Ch. 8–9（模性定理与 FLT 概览）。
- **J.-P. Serre**, *A Course in Arithmetic* (Springer GTM 7), Ch. VII（$\mathrm{SL}_2(\mathbb{Z})$ 上的模形式、价公式与 $\Delta$ 的完整初等推导）。
- **H. Iwaniec & E. Kowalski**, *Analytic Number Theory* (AMS Colloquium Vol. 53), Ch. 14（模形式与 Hecke $L$-函数）。
- **J. Newton & J. A. Thorne**, *Symmetric power functoriality for holomorphic modular forms*, Publ. Math. Inst. Hautes Études Sci. 134 (2021), 1–116（对称幂自守性）。
