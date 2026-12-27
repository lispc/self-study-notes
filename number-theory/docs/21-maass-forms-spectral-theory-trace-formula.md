# Maass 波形、双曲谱理论与迹公式

> **路线图位置**：数论与自守形式 · 第五篇（模形式、谱理论与自守表示）· 第 21 章
> **前置知识**：[第 7 章 模形式、Hecke 算子与椭圆曲线模性](./07-modular-forms-and-modularity.md)、[第 8 章 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 尖点自守表示](./08-cuspidal-automorphic-representations.md)、[第 15 章 指数和与 Hardy–Littlewood 圆法](./15-exponential-sums-circle-method.md)、[分析与偏微分方程第 2 章 Hilbert 空间与谱理论](../../analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)、[分析与偏微分方程第 4 章 复分析进阶工具](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)。
> **学习目标**：掌握双曲上半平面 $\mathbb{H}$ 上的不变度规、测度（**完整算出模群基本域面积 $\pi/3$**）与双曲拉普拉斯算子 $\Delta$；理解 Maass 波形的 Fourier–Whittaker 展开、Selberg $\lambda_1 \ge 1/4$ 特征值猜想、非全纯 Eisenstein 级数与 **Roelcke–Selberg 谱分解**；掌握 **Selberg 迹公式**（从核函数导出 Weyl 定律）与 **Kuznetsov 迹公式**（将 Hecke 特征值加权和精确对偶到 Kloosterman 和），并理解 $L$-函数**凸界与次凸界（Subconvexity）**的核心机制。

---

## 1. 一句话总结

**[第 7 章](./07-modular-forms-and-modularity.md)的全纯模形式只是模曲面 $\Gamma\backslash\mathbb{H}$ 上自守世界的“半边天”；Maass 波形补上了缺失的另一半——双曲拉普拉斯算子 $\Delta$ 的非全纯特征函数，而 Selberg 与 Kuznetsov 两大迹公式则如同量子力学中的“谱 = 几何”对偶，打通了 Hecke 特征值、闭测地线与 Kloosterman 和的底层隧道，成为现代解析自守理论与次凸界估计的核心重武器。**

---

## 2. 双曲几何与双曲拉普拉斯算子

在上半平面 $\mathbb{H} = \{z = x + iy \colon y \gt 0\}$ 上，群 $\mathrm{SL}_2(\mathbb{R})$ 通过分式线性变换 $g\cdot z = \frac{az+b}{cz+d}$ 传递作用（$g = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$）。

### 2.1 不变度规、不变测度与基本域面积 $\pi/3$

因为 $\mathrm{d}(g\cdot z) = \frac{\mathrm{d}z}{(cz+d)^2}$ 且 $\mathrm{Im}(g\cdot z) = \frac{y}{\lvert cz+d\rvert^2}$，比值 $\frac{\lvert \mathrm{d}z\rvert}{y}$ 严格在 $\mathrm{SL}_2(\mathbb{R})$ 下**不变**！因此 $\mathbb{H}$ 配备了常负曲率 $K = -1$ 的**双曲（Poincaré）度规**与相应的**不变面积元**：

$$\mathrm{d}s^2 = \frac{\mathrm{d}x^2 + \mathrm{d}y^2}{y^2}, \qquad \mathrm{d}\mu(z) = \frac{\mathrm{d}x\,\mathrm{d}y}{y^2}.$$

**完整算出模群 $\Gamma = \mathrm{SL}_2(\mathbb{Z})$ 基本域 $\mathcal{F} = \{z\in\mathbb{H}\colon \lvert x\rvert \le 1/2,\; x^2+y^2 \ge 1\}$ 的双曲面积**：

$$\mathrm{Area}(\mathcal{F}) = \int_{-1/2}^{1/2} \int_{\sqrt{1-x^2}}^{\infty} \frac{\mathrm{d}y}{y^2}\,\mathrm{d}x = \int_{-1/2}^{1/2} \frac{\mathrm{d}x}{\sqrt{1 - x^2}} = \Big[\arcsin x\Big]_{-1/2}^{1/2} = \frac{\pi}{6} - \left(-\frac{\pi}{6}\right) = \frac{\pi}{3}!$$

（几何验算：Gauss–Bonnet 公式说双曲三角形面积等于 $\pi - (\alpha+\beta+\gamma)$！$\mathcal{F}$ 两个底角都是 $\pi/3$、无穷远尖点角为 $0$，面积正是 $\pi - \frac{\pi}{3} - \frac{\pi}{3} - 0 = \frac{\pi}{3}$！）

### 2.2 双曲拉普拉斯算子 $\Delta$ 的不变性与自伴非负性

与双曲度规配套的 Laplace–Beltrami 算子称为**双曲拉普拉斯算子**：

$$\boxed{\;\Delta := -y^2\!\left(\frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2}\right).\;}$$

（用复导数写作 $\Delta = -4y^2 \partial_z \partial_{\bar{z}}$。验证 $\mathrm{SL}_2(\mathbb{R})$-不变性极其简洁：若 $w = g\cdot z$，则 $\partial_z = w'\partial_w$, $\partial_{\bar{z}} = \overline{w'}\partial_{\bar{w}}$，故 $-4y^2 \partial_z\partial_{\bar{z}} = -4(y\lvert w'\rvert)^2 \partial_w\partial_{\bar{w}} = -4\mathrm{Im}(w)^2 \partial_w\partial_{\bar{w}}$！）

在 Hilbert 空间 $L^2(\Gamma\backslash\mathbb{H}, \mathrm{d}\mu)$ 上（内积 $\langle f, g\rangle = \int_{\mathcal{F}} f(z)\overline{g(z)}\,\frac{\mathrm{d}x\,\mathrm{d}y}{y^2}$），由分部积分（对紧支光滑函数）：

$$\langle \Delta f, f \rangle = \int_{\mathcal{F}} \big(\lvert \partial_x f\rvert^2 + \lvert \partial_y f\rvert^2\big)\,\mathrm{d}x\,\mathrm{d}y \ge 0!$$

因此 $\Delta$ 在自守函数空间上是一个**非负自伴算子**（[分析第 2 章](../../analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)），它的所有特征值 $\lambda$ 必为**非负实数** $\lambda \ge 0$！注意全纯函数满足 $\partial_{\bar{z}} f = 0 \implies \Delta f = 0$，只有常数函数落在 $L^2(\Gamma\backslash\mathbb{H})$ 中——要捕捉非平凡的 $\lambda \gt 0$ 特征函数，必须彻底抛弃全纯性！

---

## 3. Maass 波形、Eisenstein 级数与 Roelcke–Selberg 谱分解

### 3.1 Maass 尖点波形与 Fourier–Whittaker 展开

一个同余子群 $\Gamma$（如 $\Gamma_0(N)$）上的 **Maass 尖点波形（Maass cusp form）** 是满足以下四条的非零光滑函数 $f\colon \mathbb{H} \to \mathbb{C}$：
1. **$\Gamma$-不变性**：$f(\gamma z) = f(z)$（$\forall \gamma\in\Gamma$）；
2. **$\Delta$-特征函数**：$\Delta f = \lambda f$，通常将特征值参数化为 **谱参数 $r$**：

$$\lambda = s(1 - s) = \frac{1}{4} + r^2 \qquad \left(s = \frac{1}{2} + ir\right);$$

3. **平方可积（有限范数）**：$\int_{\Gamma\backslash\mathbb{H}} \lvert f(z)\rvert^2\,\mathrm{d}\mu(z) \lt \infty$；
4. **尖点零常数项（尖点条件）**：在每个尖点（如 $i\infty$）处的零次 Fourier 系数恒为 $0$：$\int_0^1 f(x+iy)\,\mathrm{d}x = 0$。

**分离变量导出 $K$-Bessel 展开**：因 $f(x+1+iy) = f(x+iy)$，作 Fourier 展开 $f(z) = \sum_{n\ne 0} a_n(y) e(nx)$。代入 $\Delta f = (\frac{1}{4}+r^2)f$，得到每个 $a_n(y)$ 满足的常微分方程：

$$y^2 a_n''(y) + \left(\frac{1}{4} + r^2 - 4\pi^2 n^2 y^2\right) a_n(y) = 0.$$

令 $u = 2\pi\lvert n\rvert y$ 并设 $a_n(y) = \sqrt{y}\, g(u)$，方程化为**修正 Bessel 方程**：

$$u^2 g''(u) + u g'(u) - \big(u^2 + (ir)^2\big) g(u) = 0!$$

它的两个线性无关解是指数增长的 $I_{ir}(u)$（违背 $L^2$ 平方可积，舍弃！）与指数衰减的 **$K$-Bessel 函数** $K_{ir}(u) \sim \sqrt{\frac{\pi}{2u}} e^{-u}$（$u\to\infty$）！于是每个 Maass 尖点波形都有唯一的 **Fourier–Whittaker 展开**：

$$\boxed{\;f(x + iy) = \sqrt{y} \sum_{n \ne 0} \rho_f(n)\, K_{ir}(2\pi\lvert n\rvert y)\, e(nx).\;}$$

（在[第 8 章](./08-cuspidal-automorphic-representations.md)的 $\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q}})$ 语言中，全纯尖点形式对应无穷远位 $\pi_\infty$ 为**离散系列表示**，而 Maass 尖点波形恰好对应 $\pi_\infty$ 为**主系列（或补系列）表示**！而且 $f$ 同样是全体 Hecke 算子 $T_n$ 的共同特征函数，并带有同样满足函数方程的自守 $L$-函数 $L(s, f) = \sum_{n=1}^\infty \lambda_f(n) n^{-s}$！）

### 3.2 Selberg $1/4$ 特征值猜想

由 $\lambda = \frac{1}{4} + r^2 \ge 0$，谱参数 $r$ 只有两种可能：
- **调和/回火情形（$\lambda \ge 1/4$）**：$r \in \mathbb{R}$；
- **例外特征值（$0 \lt \lambda \lt 1/4$）**：$r = it$ 为纯虚数，$t \in (0, 1/2)$！

**Selberg 特征值猜想（1965）**：对一切同余子群 $\Gamma = \Gamma_0(N)$，不存在任何例外特征值，即首个非零特征值满足

$$\boxed{\;\lambda_1(\Gamma_0(N)\backslash\mathbb{H}) \ge \frac{1}{4}.\;}$$

（数值验算：全模群 $\mathrm{SL}_2(\mathbb{Z})$ 的第一个 Maass 波形是奇对称的，**$\lambda_1 \approx 91.1413$**，对应 $r_1 \approx 9.5337$，远远大于 $1/4$！Selberg 在 1965 年靠 Kloosterman 和 Weil 界证出了历史性的 $\lambda_1 \ge \frac{3}{16} = 0.1875$；目前无条件最佳纪录由 Kim–Sarnak（2003，借助对称四次方函子提升）推进到 **$\lambda_1 \ge \frac{975}{4096} \approx 0.2380$**！）

> **与朗兰兹纲领的深层对接**：$\lambda \ge 1/4 \iff s = \frac{1}{2}+ir$ 落在临界线 $\mathrm{Re}(s)=1/2$ 上——**Selberg $1/4$ 猜想正是 $\mathrm{GL}_2$ 在无穷远素位 $v=\infty$ 处的广义 Ramanujan 猜想**（与有限素位 $p$ 上的 $\lvert \alpha_p \rvert = \lvert \beta_p \rvert = 1$ 完全对称）！

### 3.3 非全纯 Eisenstein 级数与 Roelcke–Selberg 谱分解

由于模曲面 $\Gamma\backslash\mathbb{H}$ 是**非紧**的（有尖点延伸到 $y \to \infty$），$\Delta$ 除了离散特征谱之外，还有一片**连续谱**——它恰由**非全纯（实解析）Eisenstein 级数**张成！对 $\Gamma = \mathrm{SL}_2(\mathbb{Z})$ 与 $\mathrm{Re}(s) \gt 1$，定义：

$$E(z, s) := \sum_{\gamma \in \Gamma_\infty \backslash \Gamma} \mathrm{Im}(\gamma z)^s = \frac{1}{2} \sum_{\substack{c, d \in \mathbb{Z} \\ \gcd(c,d)=1}} \frac{y^s}{\lvert cz + d \rvert^{2s}}.$$

显然 $\Delta E(z, s) = s(1-s) E(z, s)$！用 Poisson 求和算它的 Fourier 展开（[第 2 章](./02-analytic-continuation-functional-equation.md)），奇迹般地直接冒出**完备化黎曼 $\zeta$ 函数 $\Lambda(s) = \pi^{-s/2}\Gamma(s/2)\zeta(s)$**：

$$E(z, s) = y^s + \varphi(s)\, y^{1-s} + \frac{2\sqrt{y}}{\Lambda(2s)} \sum_{n\ne 0} \lvert n\rvert^{s - 1/2}\,\sigma_{1-2s}(\lvert n\rvert)\, K_{s-1/2}(2\pi\lvert n\rvert y)\, e(nx),$$

其中**散射矩阵（常数项比值）**为

$$\varphi(s) := \frac{\Lambda(2s - 1)}{\Lambda(2s)}!$$

由 $\Lambda(s) = \Lambda(1-s)$ 立得**函数方程** $E(z, s) = \varphi(s) E(z, 1-s)$（且在临界线 $s = 1/2 + ir$ 上 $\lvert \varphi(1/2+ir) \rvert = 1$！）。这同时说明：**黎曼 $\zeta$ 函数的非平凡零点控制了 $\Gamma\backslash\mathbb{H}$ 上 Eisenstein 级数的极点位置！**

**Roelcke–Selberg 谱分解定理**：希尔伯特空间 $L^2(\Gamma\backslash\mathbb{H}, \mathrm{d}\mu)$ 存在正交分解：

$$\boxed{\;L^2(\Gamma\backslash\mathbb{H}) = \mathbb{C} \;\oplus\; L^2_{\mathrm{cusp}}(\Gamma\backslash\mathbb{H}) \;\oplus\; L^2_{\mathrm{Eis}}(\Gamma\backslash\mathbb{H}).\;}$$

对于任意 $F \in L^2(\mathrm{SL}_2(\mathbb{Z})\backslash\mathbb{H})$，显式谱展开写作（以正交归一 Maass 尖点基 $\{u_j\}_{j\ge 1}$ 与连续谱 $E(z, 1/2+ir)$ 为基底）：

$$F(z) = \frac{\langle F, 1\rangle}{\mathrm{Area}(\mathcal{F})} + \sum_{j=1}^{\infty} \langle F, u_j \rangle\, u_j(z) + \frac{1}{4\pi} \int_{-\infty}^{\infty} \left\langle F, E\!\left(\cdot, \tfrac{1}{2}+ir\right) \right\rangle E\!\left(z, \tfrac{1}{2}+ir\right)\mathrm{d}r.$$

（注意连续谱系数 $\frac{1}{4\pi}$ 来自 Eisenstein 波包的 Plancherel 归一化！）

---

## 4. 两大迹公式：Selberg 迹公式与 Kuznetsov 迹公式

### 4.1 Selberg 迹公式与 Weyl 定律

先看一个**紧商**双曲曲面 $X = \Gamma\backslash\mathbb{H}$（无尖点，故无连续谱，$\Delta$ 仅有离散特征值 $0 = \lambda_0 \lt \lambda_1 \le \lambda_2 \le \cdots \to \infty$，记 $\lambda_j = \frac{1}{4} + r_j^2$）。

取一个光滑、快速衰减的 $\mathrm{SL}_2(\mathbb{R})$-不变核函数 $k(z, w) = k(u(z,w))$（其中 $u(z,w) = \frac{\lvert z - w\rvert^2}{4\,\mathrm{Im}(z)\,\mathrm{Im}(w)}$ 是双曲距离的函数）。将核函数对群 $\Gamma$ 求和构成**自守积分核**：

$$K(z, w) := \sum_{\gamma \in \Gamma} k(z, \gamma w).$$

用**两种完全不同的方式**计算积分算子 $T_K f(z) = \int_X K(z, w) f(w)\,\mathrm{d}\mu(w)$ 的**迹（Trace）** $\int_X K(z, z)\,\mathrm{d}\mu(z)$（[分析第 3 章](../../analysis-pde/docs/03-integral-kernels-hilbert-schmidt.md)）！

- **谱侧（Spectral Side）**：每个特征函数 $u_j$ 都是 $T_K$ 的特征函数，特征值为 **Selberg 变换 $h(r_j)$**（由 $k$ 经 Abel/Harish-Chandra 变换得到，满足 $h$ 偶函数且全纯衰减）！故

$$\operatorname{Tr}(T_K) = \sum_{j=0}^{\infty} h(r_j).$$

- **几何侧（Geometric Side）**：直接把 $\sum_{\gamma\in\Gamma}$ 按 $\Gamma$ 的**共轭类 $\{\gamma\}$** 归类，用标准的“展开积分技巧（unfolding）”把对基本域 $X$ 的积分展开到中心化子商空间 $\Gamma_\gamma \backslash \mathbb{H}$ 上！

$$\int_X \sum_{\gamma\in\Gamma} k(z, \gamma z)\,\mathrm{d}\mu(z) = \sum_{\{\gamma\}} \int_{\Gamma_\gamma \backslash \mathbb{H}} k(z, \gamma z)\,\mathrm{d}\mu(z).$$

把共轭类按双曲分类拆成恒等元（$I$）、双曲元（对应 $X$ 上的**闭测地线**，长度 $\ell(\gamma_0)$，范数 $N(\gamma_0) = e^{\ell(\gamma_0)}$）和椭圆元（挠点，无挠紧群无此项）：

$$\boxed{\;\sum_{j=0}^{\infty} h(r_j) = \frac{\mathrm{Area}(X)}{4\pi} \int_{-\infty}^{\infty} h(r)\, r\tanh(\pi r)\,\mathrm{d}r \;+\; \sum_{\{\gamma\} \text{ 双曲}} \frac{\ln N(\gamma_0)}{N(\gamma)^{1/2} - N(\gamma)^{-1/2}}\, g\big(\ln N(\gamma)\big),\;}$$

其中 $g(x) = \frac{1}{2\pi}\int_{-\infty}^\infty h(r) e^{-irx}\,\mathrm{d}r$ 是 $h$ 的傅里叶变换！

**立刻收割 Weyl 定律！**（只需取高斯测试函数 $h(r) = e^{-t r^2}$ 并令 $t \to 0^+$！）
- 几何侧第一项（恒等元）在 $t \to 0^+$ 时主导（因 $\tanh(\pi r) \sim \operatorname{sgn}(r)$）：

$$\frac{\mathrm{Area}(X)}{4\pi} \int_{-\infty}^{\infty} e^{-tr^2} \lvert r\rvert\,\mathrm{d}r = \frac{\mathrm{Area}(X)}{4\pi} \cdot \frac{1}{t};$$

- 几何侧闭测地线项因为 $g(\ln N(\gamma)) \propto e^{-(\ln N(\gamma))^2 / (4t)}$ 而**指数衰减至 $0$**！
- 由 Tauberian 定理，立即推出 **Weyl 特征值计数定律**：

$$N_\Gamma(T) := \lvert\{j \colon \lvert r_j \rvert \le T\}\rvert \sim \frac{\mathrm{Area}(X)}{4\pi}\, T^2 \qquad (T \to \infty)!$$

（对于非紧商如 $\mathrm{SL}_2(\mathbb{Z})\backslash\mathbb{H}$，迹公式只需在几何侧补上抛物共轭类与散射矩阵对数导数 $-\frac{1}{4\pi}\int h(r)\frac{\varphi'}{\varphi}(1/2+ir)\,\mathrm{d}r$ 的连续谱修正！而把 $\mathrm{SL}_2$ 推广到任意约化群 $G(\mathbb{A}_{\mathbb{Q}})$，就是现代朗兰兹纲领的核心重炮——**Arthur–Selberg 迹公式**！）

### 4.2 Kuznetsov 迹公式：Hecke 特征值与 Kloosterman 和的精确对偶

Selberg 迹公式对的是特征值 $\lambda_j$ 的“频率分布”；如果我们把两个 Hecke 特征值 $\overline{\rho_j(m)}\rho_j(n)$ 插进去，就在算术上诞生了更贴合解析数论需求的 **Kuznetsov 迹公式（1977）**（与 Petersson 迹公式是全纯/非全纯孪生兄弟）：

对任意足够好的偶检验函数 $h(r)$ 与任意正整数 $m, n \ge 1$（以 $\Gamma = \mathrm{SL}_2(\mathbb{Z})$ 为例）：

$$\boxed{\;\sum_{j=1}^{\infty} \frac{\overline{\rho_j(m)}\,\rho_j(n)}{\cosh(\pi r_j)}\, h(r_j) \;+\; \text{连续谱项} \;=\; \delta_{m,n}\,\frac{1}{\pi^2}\int_{-\infty}^\infty h(r)\,r\tanh(\pi r)\,\mathrm{d}r \;+\; \sum_{c=1}^{\infty} \frac{S(m, n; c)}{c}\, H\!\left(\frac{4\pi\sqrt{mn}}{c}\right),\;}$$

其中 $S(m,n;c)$ 正是[第 15 章](./15-exponential-sums-circle-method.md)隆重登场的 **Kloosterman 和**，而 $H(x) := \frac{2i}{\pi}\int_{-\infty}^\infty J_{2ir}(x) \frac{h(r)\,r}{\cosh(\pi r)}\,\mathrm{d}r$ 是 $h$ 的 Bessel 变换！

**这一公式的震撼威力**：
- 在[第 15 章](./15-exponential-sums-circle-method.md)中，单个 Kloosterman 和的 Weil 界只能给到 $\lvert S(m,n;c)\rvert \ll c^{1/2+\varepsilon}$，对 $c \le X$ 直接加绝对值只能得 $\sum_{c\le X} S(m,n;c)/c \ll X^{1/2+\varepsilon}$。
- **但 Kuznetsov 迹公式直接把 $\sum_c S(m,n;c)/c$ 翻译成谱特征值求和！** 只要利用 Selberg 谱下界 $\lambda_1 \ge 1/4$（或无条件 $\ge 975/4096$），就能在**对 $c$ 求和**时榨取远超单点 Weil 界的**额外平方根抵消**（Linnik–Selberg 猜想的突破！）！

---

## 5. 凸界与次凸界（Subconvexity Problem）

在解析数论里，判断一个 $L$-函数 $L(s, \pi)$ 理论究竟有多强，有一个硬核标尺——**临界线中心点 $s = 1/2$ 处的尺寸估计！**

### 5.1 解析导子与凸界（Convexity Bound）

设 $L(s, \pi)$ 是 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上满足函数方程 $\Lambda(s,\pi) = \varepsilon(\pi)\Lambda(1-s,\tilde\pi)$ 的自守 $L$-函数（[第 8 章](./08-cuspidal-automorphic-representations.md)）。把它在临界点 $s = 1/2 + it$ 处的**所有复杂度**（算术导子 $q(\pi)$、高度 $t$、无穷远谱参数 $\mu_j$）打包成一个正数，称为 **解析导子（analytic conductor）** $C(\pi, t)$：

- 对 $\zeta(1/2 + it)$：$C \asymp (\lvert t\rvert + 2)$；
- 对 Dirichlet $L(1/2, \chi)$（模 $q$）：$C \asymp q$；
- 对权 $k$ 模形式 $L(1/2, f)$（导子 $N$）：$C \asymp N k^2$；
- 对 Maass 波形 $L(1/2, u_j)$（水平 $1$，谱参数 $r_j$）：$C \asymp (\lvert r_j\rvert + 1)^2$。

**推导凸界（仅需[分析第 4 章](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)的 Phragmén–Lindelöf 原理！）**：
1. 在收敛半平面右边缘 $\mathrm{Re}(s) = 1 + \varepsilon$ 上，欧拉乘积绝对收敛，故 $\lvert L(1+\varepsilon + it, \pi) \rvert \ll_\varepsilon 1$；
2. 在左侧边缘 $\mathrm{Re}(s) = -\varepsilon$ 上，利用**函数方程**与 $\Gamma$ 因子的 Stirling 公式，得 $\lvert L(-\varepsilon + it, \pi) \rvert \ll_\varepsilon C(\pi, t)^{1/2 + \varepsilon}$；
3. 在临界带 $-\varepsilon \le \mathrm{Re}(s) \le 1 + \varepsilon$ 的正中 $\mathrm{Re}(s) = \frac{1}{2}$ 处，Phragmén–Lindelöf 线性插值指数 $\frac{1}{2}\cdot 0 + \frac{1}{2}\cdot\left(\frac{1}{2}+\varepsilon\right) = \frac{1}{4}+\varepsilon$！

于是立得任何自守 $L$-函数的通用**凸界（convexity / trivial bound）**：

$$\boxed{\;\lvert L(1/2 + it, \pi) \rvert \ll_\varepsilon C(\pi, t)^{1/4 + \varepsilon}.\;}$$

（对比：GRH / Lindelöf 猜想预言真正的尺寸是 $O_\varepsilon(C(\pi,t)^\varepsilon)$！）

### 5.2 次凸界（Subconvexity）：只要省下一丝丝 $\delta \gt 0$！

一旦证明存在某个绝对常数 $\delta \gt 0$ 使得

$$\boxed{\;\lvert L(1/2 + it, \pi) \rvert \ll_\varepsilon C(\pi, t)^{1/4 - \delta + \varepsilon},\;}$$

就称为突破了**次凸界**！不要小看哪怕 $\delta = 1/1000$——在等分布、量子唯一遍历性（QUE）、Hilbert 第 11 问题（二次型表数）和算术几何里，往往**只要严格打破 $1/4$ 门槛，整座大定理就会瞬间坍塌！**

| $L$-函数 | 凸界指数 $1/4$ | 著名次凸界突破 | 核心方法 |
| --- | --- | --- | --- |
| $\zeta(1/2 + it)$ | $t^{1/4 + \varepsilon}$ | **$t^{1/6 + \varepsilon}$**（Weyl, 1921；Bourgain $13/84$） | van der Corput / Weyl 指数和（[第 15 章](./15-exponential-sums-circle-method.md)） |
| $L(1/2, \chi)$（模 $q$） | $q^{1/4 + \varepsilon}$ | **$q^{3/16 + \varepsilon}$**（Burgess, 1962；Conrey–Iwaniec $1/6$ 实特征） | 特征和 + Weil 界 / 三次矩 |
| $L(1/2, f)$（$\mathrm{GL}_2$ 水平 $N$） | $N^{1/4+\varepsilon}$ | Duke–Friedlander–Iwaniec（$\delta \gt 0$） | **放大法 + Kuznetsov 迹公式** |
| 一般 $\mathrm{GL}_2$ 数域 $L(1/2, \pi)$ | $C^{1/4+\varepsilon}$ | **Michel–Venkatesh (2010)** 全方面突破 | 周期积分 + 遍历理论 |

**放大法（Amplification Method）2 行直觉**：单独估计 $\lvert L(1/2, f_0)\rvert$ 无从下手。于是把 $f_0$ 放进一整个自守族 $\mathcal{F}$ 里求均方矩，并乘上一个巧妙设计的短 Dirichlet 多项式“**放大器**” $A(f) = \sum_{\ell \le L} c_\ell \lambda_f(\ell)$（使 $\lvert A(f_0)\rvert$ 很大而其余 $f$ 平均不大！）：

$$\lvert A(f_0)\rvert^2\,\lvert L(1/2, f_0)\rvert^2 \le \sum_{f \in \mathcal{F}} \lvert A(f)\rvert^2\,\lvert L(1/2, f)\rvert^2.$$

展开右侧后，利用 **Kuznetsov 迹公式**将对谱族 $\mathcal{F}$ 的求和精确转成对角主项 + 含 Kloosterman 和的非对角项；只要精细控制参数 $L = C^\eta$ 使非对角项不超主项，最后除以 $\lvert A(f_0)\rvert^2 \asymp L^2$ 就凭空从凸界 $1/4$ 里省下了 $\delta \gt 0$！

---

## 小结

- **双曲几何与 $\Delta$**：$\mathrm{d}\mu = \mathrm{d}x\,\mathrm{d}y/y^2$ 给出 $\mathrm{SL}_2(\mathbb{Z})$ 基本域面积 $\pi/3$；双曲拉普拉斯算子 $\Delta = -y^2(\partial_x^2+\partial_y^2)$ 在 $L^2(\Gamma\backslash\mathbb{H})$ 上非负自伴。
- **Maass 波形与谱分解**：非全纯特征函数满足 $\Delta f = (\frac{1}{4}+r^2)f$，Fourier 展开含 $K_{ir}(2\pi\lvert n\rvert y)$；非全纯 Eisenstein 级数展开含 $\Lambda(2s-1)/\Lambda(2s)$；Roelcke–Selberg 分解出常数 $\oplus$ 尖点波形 $\oplus$ 连续谱。
- **两大迹公式**：Selberg 迹公式连接谱特征值与闭测地线（导出 Weyl 定律 $N_\Gamma(T)\sim \frac{\mathrm{Area}}{4\pi}T^2$）；Kuznetsov 迹公式连接 Hecke 特征值加权和与 Kloosterman 和，突破单点 Weil 界。
- **次凸界**：Phragmén–Lindelöf 给出通用凸界 $C(\pi,t)^{1/4+\varepsilon}$；突破哪怕一丝 $\delta \gt 0$（如 Weyl $1/6$、Burgess $3/16$、放大法+Kuznetsov）都是现代解析数论的核心引擎。

---

## 自检问题

1. **直接验证双曲拉普拉斯算子 $\Delta = -y^2(\partial_x^2 + \partial_y^2)$ 与 $\mathrm{SL}_2(\mathbb{R})$ 的作用可交换，并计算函数 $f(z) = y^s$ 的特征值。**

<details markdown="1">
<summary>点击显示答案</summary>

记 $z = x+iy$，$\partial_z = \frac{1}{2}(\partial_x - i\partial_y)$，$\partial_{\bar{z}} = \frac{1}{2}(\partial_x + i\partial_y)$，则 $4\partial_z\partial_{\bar{z}} = \partial_x^2 + \partial_y^2$，故 $\Delta = -4y^2 \partial_z\partial_{\bar{z}}$。

对任意 $g = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in \mathrm{SL}_2(\mathbb{R})$，记 $w = g\cdot z = \frac{az+b}{cz+d}$。因为 $w$ 关于 $z$ 全纯且 $w'(z) = \frac{1}{(cz+d)^2}$，链式法则给出 $\partial_z(f(w)) = w'(z)(\partial_w f)(w)$，再求 $\partial_{\bar{z}}$（注意 $w'(z)$ 全纯故 $\partial_{\bar{z}} w'(z) = 0$！）得：

$$\partial_z\partial_{\bar{z}}(f(w)) = \lvert w'(z)\rvert^2 (\partial_w\partial_{\bar{w}} f)(w) = \frac{1}{\lvert cz+d\rvert^4}(\partial_w\partial_{\bar{w}} f)(w).$$

另一方面，$\mathrm{Im}(w) = \frac{y}{\lvert cz+d\rvert^2}$，故 $y^2 = \lvert cz+d\rvert^4\,\mathrm{Im}(w)^2$！相乘后 $\lvert cz+d\rvert^4$ 恰好完美抵消：

$$(\Delta(f\circ g))(z) = -4\,\mathrm{Im}(w)^2 (\partial_w\partial_{\bar{w}} f)(w) = (\Delta f)(g\cdot z)!$$

对 $f(z) = y^s$（与 $x$ 无关）：$\Delta(y^s) = -y^2 \frac{\mathrm{d}^2}{\mathrm{d}y^2}(y^s) = -y^2 \cdot s(s-1) y^{s-2} = s(1-s)\, y^s$！特征值恰为 $\lambda = s(1-s)$（当 $s = \frac{1}{2}+ir$ 时即为 $\frac{1}{4} + r^2$）。

</details>

2. **用 Gauss–Bonnet 原理与直接积分两种方法，计算同余子群 $\Gamma_0(2)$ 或主同余子群 $\Gamma(2)$ 在 $\mathbb{H}$ 上的基本域面积（已知 $[\mathrm{PSL}_2(\mathbb{Z})\colon \overline{\Gamma_0(2)}] = 3$）。**

<details markdown="1">
<summary>点击显示答案</summary>

对于任意有限指标子群 $\Gamma' \subseteq \mathrm{SL}_2(\mathbb{Z})$，基本域 $\mathcal{F}'$ 由 $d := [\mathrm{PSL}_2(\mathbb{Z})\colon \overline{\Gamma'}]$ 个 $\mathrm{SL}_2(\mathbb{Z})$-基本域平移拼接而成，故面积严格等于 $d \cdot \mathrm{Area}(\mathcal{F}) = \frac{d\pi}{3}$！

以 $\Gamma_0(2)$ 为例（$d = 3$）：$\mathrm{Area}(\Gamma_0(2)\backslash\mathbb{H}) = 3 \cdot \frac{\pi}{3} = \pi$！
独立验证 $\overline{\Gamma(2)}$（指标 $d = 6$）：$\Gamma(2)$ 的经典基本域是理想双曲四边形，四个顶点全在边界 $\mathbb{R}\cup\{\infty\}$ 上（即 $-1, 0, 1, \infty$，四个内角全为 $0$）！由 Gauss–Bonnet 公式，理想双曲 $4$-边形的面积为 $(4 - 2)\pi = 2\pi$，恰好等于 $6 \cdot \frac{\pi}{3} = 2\pi$！

</details>

3. **在非全纯 Eisenstein 级数 $E(z,s)$ 的散射系数 $\varphi(s) = \frac{\Lambda(2s-1)}{\Lambda(2s)}$ 中，验证：(a) 函数方程 $\varphi(s)\varphi(1-s) = 1$；(b) 在临界线 $s = \frac{1}{2} + ir$（$r\in\mathbb{R}$）上 $\lvert \varphi(s)\rvert = 1$；(c) $E(z,s)$ 在 $s=1$ 处有单极点且留数为常数 $\frac{3}{\pi} = \frac{1}{\mathrm{Area}(\mathcal{F})}$！**

<details markdown="1">
<summary>点击显示答案</summary>

**(a)** 利用 $\Lambda(w) = \Lambda(1-w)$：

$$\varphi(1 - s) = \frac{\Lambda(1 - 2s)}{\Lambda(2 - 2s)} = \frac{\Lambda(2s)}{\Lambda(2s - 1)} = \frac{1}{\varphi(s)} \implies \varphi(s)\varphi(1-s) = 1!$$

**(b)** 当 $s = \frac{1}{2} + ir$（$r\in\mathbb{R}$）时，$\bar{s} = \frac{1}{2} - ir = 1 - s$。因 $\Lambda$ 在实轴上取实值，故 $\overline{\Lambda(w)} = \Lambda(\bar{w})$，从而 $\lvert \varphi(s)\rvert^2 = \varphi(s)\overline{\varphi(s)} = \varphi(s)\varphi(\bar{s}) = \varphi(s)\varphi(1-s) = 1 \implies \lvert \varphi(s)\rvert = 1$！

**(c)** 当 $s \to 1$ 时，Fourier 展开里 $n\ne 0$ 项与 $y^s$ 均全纯，唯一极点来自 $\varphi(s) y^{1-s}$ 中 $\Lambda(2s-1)$ 在 $2s-1 = 1$（即 $s=1$）处的单极点！算留数：
- $\Lambda(w) = \pi^{-w/2}\Gamma(w/2)\zeta(w)$ 在 $w=1$ 的留数为 $\pi^{-1/2}\Gamma(1/2)\cdot 1 = 1$；故 $\mathrm{Res}_{s=1}\Lambda(2s-1) = \frac{1}{2}$；
- 分母 $\Lambda(2) = \pi^{-1}\Gamma(1)\zeta(2) = \frac{1}{\pi}\cdot 1 \cdot \frac{\pi^2}{6} = \frac{\pi}{6}$；
- 故 $\mathrm{Res}_{s=1} E(z, s) = \frac{1/2}{\pi/6}\, y^0 = \frac{3}{\pi} = \frac{1}{\mathrm{Area}(\mathcal{F})}$！

</details>

4. **用 $\mathrm{SL}_2(\mathbb{Z})$ 的 Weyl 定律估算：前 $100$ 个 Maass 尖点波形（计入奇偶）的谱参数 $r_{100}$ 大约有多大？（注：$\mathrm{SL}_2(\mathbb{Z})$ 上还要加上连续谱的微小对数贡献，忽略之做阶数估计。）**

<details markdown="1">
<summary>点击显示答案</summary>

代入 Weyl 定律 $N_\Gamma(T) \sim \frac{\mathrm{Area}(\mathcal{F})}{4\pi} T^2$，其中 $\mathrm{Area}(\mathcal{F}) = \frac{\pi}{3}$：

$$\frac{\pi / 3}{4\pi} T^2 = \frac{T^2}{12} \approx 100 \implies T^2 \approx 1200 \implies T \approx 34.6!$$

（实际由于模群有一个尖点，连续谱修正是 $-\frac{1}{\pi} T\ln T$，为负修正！所以实际 $r_{100}$ 会比 $34.6$ 略大一点，约在 $39$–$40$ 左右，数量级吻合得非常好！）

</details>

5. **推导任意权 $k$ 全纯模形式（固定 $k$、变水平 $N$）与固定模 $q$ 的 Dirichlet $L$-函数 $L(1/2, \chi)$ 的凸界：为什么前者的解析导子是 $N$（凸界 $N^{1/4+\varepsilon}$），而后者是 $q$（凸界 $q^{1/4+\varepsilon}$）？**

<details markdown="1">
<summary>点击显示答案</summary>

凸界的本质是函数方程因子在左侧边缘 $\mathrm{Re}(s) = -\varepsilon$ 处相对于右侧 $\mathrm{Re}(s) = 1+\varepsilon$ 多乘出来的模长因子（称为导子幂次 $C^{1/2 + \varepsilon}$）：

- **Dirichlet $L(s,\chi)$（本原模 $q$）**：完备化为 $\Lambda(s,\chi) = \left(\frac{q}{\pi}\right)^{(s+a)/2} \Gamma\!\left(\frac{s+a}{2}\right) L(s,\chi)$，满足 $\Lambda(s,\chi) = \varepsilon(\chi)\Lambda(1-s,\bar{\chi})$（$\lvert\varepsilon(\chi)\rvert = 1$）。整理得 $L(s,\chi)$ 与 $L(1-s,\bar\chi)$ 之间的比率含 $q$ 的幂次为：

$$\frac{q^{(1-s+a)/2}}{q^{(s+a)/2}} = q^{1/2 - s}.$$

在 $\mathrm{Re}(s) = -\varepsilon$ 处，其模长恰好为 $q^{1/2 + \varepsilon}$！由 Phragmén–Lindelöf 在 $\mathrm{Re}(s) = -\varepsilon$ 与 $\mathrm{Re}(s) = 1+\varepsilon$ 之间做线性插值，中点 $\mathrm{Re}(s) = 1/2$ 处得到 $\lvert L(1/2,\chi)\rvert \ll_\varepsilon q^{1/4 + \varepsilon}$！

- **全纯新形式 $L(s,f)$（水平 $N$，固定权 $k$）**：完备化为 $\Lambda(s,f) = \left(\frac{\sqrt{N}}{2\pi}\right)^s \Gamma\!\left(s + \frac{k-1}{2}\right) L(s,f)$（已做解析归一化使中心点为 $s=1/2$！），满足 $\Lambda(s,f) = \varepsilon_f \Lambda(1-s,f)$。关于 $N$ 的比率恰好同样是：

$$\frac{N^{(1-s)/2}}{N^{s/2}} = N^{1/2 - s}!$$

在 $\mathrm{Re}(s)=-\varepsilon$ 处模长为 $N^{1/2+\varepsilon}$，线性插值到 $s=1/2$ 立得 $\lvert L(1/2,f)\rvert \ll_\varepsilon N^{1/4+\varepsilon}$！（若变权 $k$、固定 $N$，用 Stirling 公式算 $\left\lvert\frac{\Gamma(1-s+(k-1)/2)}{\Gamma(s+(k-1)/2)}\right\rvert \asymp k^{1 - 2\sigma}$，在 $\sigma=-\varepsilon$ 处给出 $k^{1+2\varepsilon} = (k^2)^{1/2+\varepsilon}$，故解析导子为 $Nk^2$，凸界为 $(Nk^2)^{1/4+\varepsilon}$！）

</details>

---

## 参考

- H. Iwaniec, *Spectral Methods of Automorphic Forms*, 2nd ed., AMS GSM 53 (2002), Ch. 1–10（双曲拉普拉斯、Maass 波形、Eisenstein 级数、Roelcke–Selberg、Kuznetsov 与 Selberg 迹公式）。
- D. Bump, *Automorphic Forms and Representations*, Cambridge University Press (1997), Ch. 2（Maass 波形与 Whittaker 展开的清晰入门）。
- H. Iwaniec & E. Kowalski, *Analytic Number Theory*, AMS (2004), Ch. 15–16（Kuznetsov 迹公式、凸界与次凸界方法总览）。
- P. Sarnak, *Spectra of Hyperbolic Surfaces*, Bull. AMS 40 (2003), 441–478（Selberg $1/4$ 猜想与量子混沌精彩综述）。
