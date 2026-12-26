# 解析延拓、完备化与函数方程

> **路线图位置**：数论与自守形式 第 2 章（第一部分：经典解析数论与 $L$-函数家族）
> **前置知识**：[第 1 章：黎曼 $\zeta$ 函数与欧拉乘积](./01-riemann-zeta-euler-product.md)、实变与复变微积分（傅里叶变换、留数、一致收敛）、基本概率/高斯积分
> **学习目标**：掌握 $\Gamma$ 函数与 Mellin 变换；用 Poisson 求和完整推出 Jacobi $\theta$ 函数的变换律；完整推导 Riemann 完备化函数 $\Lambda(s)$ 的积分表示与函数方程 $\Lambda(s)=\Lambda(1-s)$；精确区分平凡零点与非平凡零点，理解临界带、临界线与经典黎曼猜想（RH）。

---

## 1. 一句话总结

**通过 Mellin 变换把 $\zeta(s)$ 变成 Jacobi $\theta$ 函数的积分，再用 Poisson 求和揭示 $\theta(1/t)=\sqrt{t}\,\theta(t)$ 的对称性，我们一步同时得到 $\zeta(s)$ 的全平面亚纯延拓与函数方程 $\Lambda(s)=\Lambda(1-s)$。**

---

## 2. $\Gamma$ 函数与 Mellin 变换

为了把右半平面 $\mathrm{Re}(s)\gt 1$ 上的级数 $\zeta(s) = \sum_{n=1}^\infty n^{-s}$ 搬到整个复平面，我们需要一个能把 $n^{-s}$ 写成积分的工具——这就是 Euler 的 $\Gamma$ 函数。

### 2.1 $\Gamma$ 函数的基本性质

对 $\mathrm{Re}(s) \gt 0$，定义

$$\Gamma(s) = \int_0^\infty e^{-x} x^{s-1}\,\mathrm{d}x = \int_0^\infty e^{-x} x^s\,\frac{\mathrm{d}x}{x}.$$

注意末尾的测度 $\frac{\mathrm{d}x}{x}$：它是正实数乘法群 $(\mathbb{R}_{+}, \times)$ 上的不变测度（Haar 测度，作伸缩 $x \mapsto ax$ 时不变）。$\Gamma(s)$ 的四个核心性质是：

1. **递推与全平面延拓**：分部积分给出 $\Gamma(s+1) = s\Gamma(s)$（且 $\Gamma(1) = 1$，故 $\Gamma(n+1)=n!$）。反复应用得

$$\Gamma(s) = \frac{\Gamma(s + N + 1)}{s(s+1)\cdots(s+N)} \qquad (N = 0, 1, 2, \dots).$$

   由于右端在 $\mathrm{Re}(s) \gt -(N+1)$ 上亚纯，令 $N \to \infty$ 就把 $\Gamma(s)$ 亚纯延拓到了整个复平面 $\mathbb{C}$。
2. **极点位置**：$\Gamma(s)$ 的全部极点都是**简单极点**，位于非正整数 $s = 0, -1, -2, \dots$，在 $s = -n$ 处的留数为 $\frac{(-1)^n}{n!}$。
3. **余元公式与无零点**：Euler 余元公式

$$\Gamma(s)\Gamma(1-s) = \frac{\pi}{\sin(\pi s)}$$

   说明 $\Gamma(s)$ 在 $\mathbb{C}$ 上**没有零点**（若 $\Gamma(s_0)=0$，则因 $\sin(\pi s_0)\neq 0$，右边非零，而只有极点能抵消零点；但 $\Gamma(1-s_0)$ 的极点都在 $1-s_0 \in \mathbb{Z}_{\le 0}$ 即 $s_0 \in \mathbb{Z}_{\ge 1}$，此时 $\Gamma(s_0)=(s_0-1)!\neq 0$）。特别地，$1/\Gamma(s)$ 是一个**整函数**，其全部零点恰好是 $s = 0, -1, -2, \dots$（均为一阶零点）。
4. **特殊值**：在余元公式取 $s = 1/2$，得 $\Gamma(1/2)^2 = \pi$，结合正性有 $\Gamma(1/2) = \sqrt{\pi}$（即高斯积分 $\int_{-\infty}^\infty e^{-x^2}\,\mathrm{d}x = \sqrt{\pi}$）。

### 2.2 Mellin 变换与 $\zeta(s)$ 的积分原型

对定义在 $(0,\infty)$ 上适当衰减的函数 $f(t)$，它的 **Mellin 变换**定义为

$$\mathcal{M}[f](s) = \int_0^\infty f(t)\, t^s\,\frac{\mathrm{d}t}{t}.$$

从群表示的角度看，它就是正实数乘法群 $(\mathbb{R}_{+}, \times)$ 上的傅里叶变换（把 $t \mapsto e^u$ 即化为普通双边 Laplace/Fourier 变换）。

现在在 $\Gamma(s/2)$ 的定义中做变量代换 $x = \pi n^2 t$（其中 $n \in \mathbb{Z}_{\ge 1}$，注意到 $\frac{\mathrm{d}x}{x} = \frac{\mathrm{d}t}{t}$）：

$$\Gamma\!\left(\frac{s}{2}\right) = \int_0^\infty e^{-\pi n^2 t} (\pi n^2 t)^{s/2}\,\frac{\mathrm{d}t}{t} = \pi^{s/2} n^s \int_0^\infty e^{-\pi n^2 t} t^{s/2}\,\frac{\mathrm{d}t}{t} \qquad (\mathrm{Re}(s) \gt 0).$$

移项得

$$\pi^{-s/2}\Gamma\!\left(\frac{s}{2}\right) \frac{1}{n^s} = \int_0^\infty e^{-\pi n^2 t} t^{s/2}\,\frac{\mathrm{d}t}{t}.$$

对所有 $n \ge 1$ 求和。当 $\sigma = \mathrm{Re}(s) \gt 1$ 时，非负积分之和

$$\sum_{n=1}^\infty \int_0^\infty \left\lvert e^{-\pi n^2 t} t^{s/2} \right\rvert \frac{\mathrm{d}t}{t} = \pi^{-\sigma/2}\Gamma(\sigma/2)\zeta(\sigma) \lt \infty,$$

因此由 Tonelli/Fubini 定理可以交换求和与积分号！定义

$$\psi(t) = \sum_{n=1}^\infty e^{-\pi n^2 t} \qquad (t \gt 0),$$

以及**完备化黎曼 $\zeta$ 函数**

$$\Lambda(s) = \pi^{-s/2}\Gamma\!\left(\frac{s}{2}\right)\zeta(s).$$

我们就得到了极为简洁的 Mellin 变换表达式：

$$\Lambda(s) = \int_0^\infty \psi(t)\, t^{s/2}\,\frac{\mathrm{d}t}{t} \qquad (\mathrm{Re}(s) \gt 1).$$

为什么偏偏选 $e^{-\pi n^2 t}$ 而不是 $e^{-nt}$？答案就在下一节：**高斯函数 $e^{-\pi x^2}$ 是傅里叶变换的不动点**，这赋予了 $\psi(t)$ 神奇的反演对称性 $t \leftrightarrow 1/t$。

---

## 3. Poisson 求和与 Jacobi $\theta$ 函数的变换律

本节采用如下傅里叶变换约定：

$$\hat{f}(\xi) = \int_{-\infty}^\infty f(x) e^{-2\pi i x \xi}\,\mathrm{d}x.$$

### 3.1 高斯函数的傅里叶变换

**引理 3.1**：令 $g(x) = e^{-\pi x^2}$，则 $\hat{g}(\xi) = e^{-\pi \xi^2}$。更一般地，对任意 $t \gt 0$，若 $f_t(x) = e^{-\pi t x^2}$，则

$$\hat{f}_t(\xi) = \frac{1}{\sqrt{t}}\, e^{-\pi \xi^2 / t}.$$

**证明**：由于 $x e^{-\pi x^2}$ 在 $\mathbb{R}$ 上绝对可积，可以在积分号下对 $\xi$ 求导，再分部积分（边界项 $e^{-\pi x^2} \to 0$ 消失）：

$$\hat{g}'(\xi) = \int_{-\infty}^\infty (-2\pi i x) e^{-\pi x^2} e^{-2\pi i x\xi}\,\mathrm{d}x = i \int_{-\infty}^\infty \left(\frac{\mathrm{d}}{\mathrm{d}x} e^{-\pi x^2}\right) e^{-2\pi i x\xi}\,\mathrm{d}x = -i \int_{-\infty}^\infty e^{-\pi x^2} (-2\pi i \xi) e^{-2\pi i x\xi}\,\mathrm{d}x = -2\pi \xi \hat{g}(\xi).$$

于是 $\frac{\mathrm{d}}{\mathrm{d}\xi}\big(e^{\pi\xi^2}\hat{g}(\xi)\big) = 0$，故 $\hat{g}(\xi) = C e^{-\pi\xi^2}$。取 $\xi = 0$ 得 $C = \hat{g}(0) = \int_{-\infty}^\infty e^{-\pi x^2}\,\mathrm{d}x = 1$（由 $\Gamma(1/2)=\sqrt{\pi}$ 换元即得），因此 $\hat{g}(\xi) = e^{-\pi\xi^2}$。

对 $f_t(x) = g(\sqrt{t}\,x)$，做换元 $y = \sqrt{t}\,x$（$\mathrm{d}x = \mathrm{d}y/\sqrt{t}$）立得

$$\hat{f}_t(\xi) = \frac{1}{\sqrt{t}} \int_{-\infty}^\infty g(y) e^{-2\pi i y (\xi/\sqrt{t})}\,\mathrm{d}y = \frac{1}{\sqrt{t}}\, \hat{g}\!\left(\frac{\xi}{\sqrt{t}}\right) = \frac{1}{\sqrt{t}}\, e^{-\pi \xi^2 / t}. \quad \square$$

### 3.2 Poisson 求和公式

**定理 3.2**（Poisson 求和公式）
设 $f \in \mathcal{S}(\mathbb{R})$ 是 Schwartz 速降函数（即 $f$ 及其各阶导数衰减快于任意 $|x|^{-N}$；高斯函数 $e^{-\pi t x^2}$ 显然满足），则

$$\sum_{n=-\infty}^\infty f(n) = \sum_{k=-\infty}^\infty \hat{f}(k).$$

**证明**：构造周期为 $1$ 的函数 $F(x) = \sum_{n=-\infty}^\infty f(x+n)$。由于 $f$ 速降，该级数及其逐项导数在任何紧致区间上一致收敛，所以 $F$ 是周期为 $1$ 的 $C^\infty$ 函数，因此它的傅里叶级数绝对且一致收敛到 $F(x)$ 本身：

$$F(x) = \sum_{k=-\infty}^\infty c_k e^{2\pi i k x}.$$

计算第 $k$ 个傅里叶系数（利用一致收敛交换积分与求和，再拼合所有区间 $[n, n+1)$ 为整条实轴）：

$$c_k = \int_0^1 \left(\sum_{n=-\infty}^\infty f(x+n)\right) e^{-2\pi i k x}\,\mathrm{d}x = \sum_{n=-\infty}^\infty \int_n^{n+1} f(y) e^{-2\pi i k y}\,\mathrm{d}y = \int_{-\infty}^\infty f(y) e^{-2\pi i k y}\,\mathrm{d}y = \hat{f}(k).$$

在 $F(x) = \sum_{k=-\infty}^\infty \hat{f}(k) e^{2\pi i k x}$ 中令 $x = 0$，即得 $\sum_{n=-\infty}^\infty f(n) = \sum_{k=-\infty}^\infty \hat{f}(k)$。$\square$

### 3.3 Jacobi $\theta$ 函数的反演律

定义 **Jacobi $\theta$ 函数**（这里只用到实参数 $t \gt 0$）：

$$\vartheta(t) = \sum_{n=-\infty}^\infty e^{-\pi n^2 t} = 1 + 2\psi(t).$$

将 Poisson 求和公式应用于高斯函数 $f_t(x) = e^{-\pi t x^2}$，结合引理 3.1，立刻得到：

$$\vartheta(t) = \sum_{n=-\infty}^\infty f_t(n) = \sum_{k=-\infty}^\infty \hat{f}_t(k) = \frac{1}{\sqrt{t}} \sum_{k=-\infty}^\infty e^{-\pi k^2 / t} = \frac{1}{\sqrt{t}}\, \vartheta\!\left(\frac{1}{t}\right).$$

整理即得著名的 **Jacobi $\theta$ 变换律**：

$$\boxed{\;\vartheta\!\left(\frac{1}{t}\right) = \sqrt{t}\,\vartheta(t) \qquad (t \gt 0).\;}$$

代回 $\vartheta(t) = 1 + 2\psi(t)$，就是 $1 + 2\psi(1/t) = \sqrt{t}(1 + 2\psi(t))$，解出 $\psi(1/t)$：

$$\psi\!\left(\frac{1}{t}\right) = \sqrt{t}\,\psi(t) + \frac{\sqrt{t} - 1}{2}.$$

---

## 4. 完备化 $\Lambda(s)$ 的积分表示与函数方程

现在回到 $\mathrm{Re}(s)\gt 1$ 上的 Mellin 变换，在 $t = 1$ 处把积分劈成两半：

$$\Lambda(s) = \int_0^1 \psi(t)\, t^{s/2}\,\frac{\mathrm{d}t}{t} + \int_1^\infty \psi(t)\, t^{s/2}\,\frac{\mathrm{d}t}{t}.$$

对前半段 $(0,1)$ 做倒数换元 $t = 1/u$（此时 $\frac{\mathrm{d}t}{t} = -\frac{\mathrm{d}u}{u}$，积分限从 $\infty$ 到 $1$，负号翻转积分限），并代入 $\psi(1/u) = \sqrt{u}\,\psi(u) + \frac{\sqrt{u}-1}{2}$：

$$\begin{aligned}
\int_0^1 \psi(t)\, t^{s/2}\,\frac{\mathrm{d}t}{t} &= \int_1^\infty \psi\!\left(\frac{1}{u}\right) u^{-s/2}\,\frac{\mathrm{d}u}{u} \\
&= \int_1^\infty \sqrt{u}\,\psi(u)\, u^{-s/2}\,\frac{\mathrm{d}u}{u} + \frac{1}{2}\int_1^\infty \left(u^{(1-s)/2} - u^{-s/2}\right)\frac{\mathrm{d}u}{u}.
\end{aligned}$$

对 $\mathrm{Re}(s) \gt 1$，由于 $\mathrm{Re}((1-s)/2) \lt 0$ 且 $\mathrm{Re}(-s/2) \lt 0$，第二项的积分在 $u = \infty$ 处趋于 $0$，可以直接算出：

$$\frac{1}{2}\int_1^\infty \left(u^{(1-s)/2 - 1} - u^{-s/2 - 1}\right)\mathrm{d}u = \frac{1}{2}\left[\frac{u^{(1-s)/2}}{(1-s)/2} - \frac{u^{-s/2}}{-s/2}\right]_1^\infty = -\frac{1}{1-s} - \frac{1}{s} = \frac{1}{s - 1} - \frac{1}{s} = \frac{1}{s(s-1)}.$$

把积分变量 $u$ 改回 $t$，合并 $(0,1)$ 与 $(1,\infty)$ 两部分，就得到了 Riemann（1859）的传世公式：

$$\boxed{\;\Lambda(s) = \pi^{-s/2}\Gamma\!\left(\frac{s}{2}\right)\zeta(s) = \frac{1}{s(s-1)} + \int_1^\infty \left(t^{s/2} + t^{(1-s)/2}\right)\psi(t)\,\frac{\mathrm{d}t}{t}.\;}$$

### 4.1 指数衰减与全平面全纯性

当 $t \ge 1$ 时，$n^2 \ge n$，因此

$$0 \lt \psi(t) = \sum_{n=1}^\infty e^{-\pi n^2 t} \le \sum_{n=1}^\infty e^{-\pi n t} = \frac{e^{-\pi t}}{1 - e^{-\pi t}} \le \frac{e^{-\pi t}}{1 - e^{-\pi}} \lt 2 e^{-\pi t}.$$

由于 $e^{-\pi t}$ 的衰减压制一切幂函数 $t^M$，在任意紧致子集 $K \subset \mathbb{C}$（设 $|s| \le R$）上，被积函数满足统一控制

$$\left\lvert \left(t^{s/2} + t^{(1-s)/2}\right)\frac{\psi(t)}{t} \right\rvert \le 4 t^{(R+1)/2 - 1} e^{-\pi t} \in L^1([1, \infty)).$$

因此该积分在**整个复平面 $\mathbb{C}$** 上定义了一个**整函数**！

### 4.2 四个立竿见影的推论

1. **亚纯延拓与极点**：$\Lambda(s)$ 亚纯延拓到整个复平面 $\mathbb{C}$，仅有两处**简单极点**：$s = 1$（留数为 $+1$）和 $s = 0$（留数为 $-1$）。
2. **函数方程**：积分表示的右端在替换 $s \leftrightarrow 1 - s$ 下显然一字未变（因为 $s(s-1) = (1-s)(-s)$，且 $t^{s/2}+t^{(1-s)/2}$ 对称）！因此：

$$\boxed{\;\Lambda(s) = \Lambda(1 - s) \qquad (\forall\, s \in \mathbb{C}).\;}$$

3. **Riemann 的整函数 $\xi(s)$**：定义 $\xi(s) = \frac{1}{2}s(s-1)\Lambda(s)$，它消掉了 $s=0,1$ 两个极点，是一个**整函数**，并满足 $\xi(s) = \xi(1-s)$ 与 $\xi(0) = \xi(1) = \frac{1}{2}$。
4. **$\zeta(s)$ 本身的延拓与特殊值**：写回 $\zeta(s) = \frac{\pi^{s/2}}{\Gamma(s/2)}\Lambda(s)$。因为 $1/\Gamma(s/2)$ 是整函数，它在 $s = 0, -2, -4, \dots$ 处有一阶零点：
   - 在 $s = 0$ 处，$1/\Gamma(s/2) \sim s/2$ 恰好抵消了 $\Lambda(s) \sim \frac{1}{s(s-1)} \sim -\frac{1}{s}$ 的极点，给出有限值 $\zeta(0) = -\frac{1}{2}$！
   - 在 $s = 1$ 处，$\pi^{1/2}/\Gamma(1/2) = 1$，因此 $\zeta(s)$ 在 $s = 1$ 处保留唯一的简单极点，留数为 $1$。

如果把 $\Lambda(s)=\Lambda(1-s)$ 中的 $\Gamma$ 因子全部移到右边，再用余元公式 $\Gamma(s/2)\Gamma(1-s/2)=\frac{\pi}{\sin(\pi s/2)}$ 和 Legendre 倍元公式 $\Gamma(s/2)\Gamma((s+1)/2) = 2^{1-s}\sqrt{\pi}\,\Gamma(s)$ 化简，就得到教科书中常见的非对称形式：

$$\zeta(s) = 2^s \pi^{s-1} \sin\!\left(\frac{\pi s}{2}\right) \Gamma(1-s)\zeta(1-s).$$

代入 $s = -1$ 做个有趣的验算：

$$\zeta(-1) = 2^{-1}\pi^{-2}\sin\!\left(-\frac{\pi}{2}\right)\Gamma(2)\zeta(2) = \frac{1}{2\pi^2}(-1)(1)\frac{\pi^2}{6} = -\frac{1}{12}.$$

这就是解析延拓意义下著名的“$\zeta(-1) = -\frac{1}{12}$”（当然它不是发散级数 $1+2+3+\cdots$ 的普通和）。

---

## 5. 平凡零点、临界带与经典黎曼猜想

结合第 1 章的欧拉乘积与本章的函数方程，我们可以把整个复平面 $\mathbb{C}$ 上的 $\zeta(s)$ 零点分布画出一张清晰的地图：

| 区域 | $\Lambda(s)$ 的行为 | $\Gamma(s/2)$ 的行为 | $\zeta(s)$ 的零点与极点 |
| --- | --- | --- | --- |
| $\mathrm{Re}(s) \gt 1$ | 无零点、无极点 | 无零点、无极点 | **无零点**（欧拉乘积） |
| $s = 1$ | 简单极点（留数 $+1$） | 有限非零 $\sqrt{\pi}$ | **唯一简单极点**（留数 $+1$） |
| $0 \le \mathrm{Re}(s) \le 1$（临界带） | 含全部零点 | 无零点、无极点 | **非平凡零点**（与 $\Lambda(s)$ 零点重合） |
| $s = 0$ | 简单极点（留数 $-1$） | 简单极点 | 有限非零 $\zeta(0) = -1/2$ |
| $\mathrm{Re}(s) \lt 0$ | 无零点、无极点（由 $\Lambda(s)=\Lambda(1-s)$） | 在 $-2,-4,\dots$ 有简单极点 | **平凡零点** $s = -2,-4,-6,\dots$（全为一阶） |

逐条核对这张表的逻辑：
- 在 $\mathrm{Re}(s) \gt 1$ 上，欧拉乘积保证 $\zeta(s) \neq 0$，且 $\Gamma(s/2)$ 与 $\pi^{-s/2}$ 均非零有限，所以 $\Lambda(s) \neq 0$。
- 利用函数方程 $\Lambda(s) = \Lambda(1-s)$，立刻推出在 $\mathrm{Re}(s) \lt 0$ 上也有 $\Lambda(s) \neq 0$（此时 $1-s$ 落在 $\mathrm{Re}(1-s) \gt 1$ 内）。
- 于是当 $\mathrm{Re}(s) \lt 0$ 时，$\zeta(s) = \frac{\pi^{s/2}}{\Gamma(s/2)}\Lambda(s) = 0$ 当且仅当 $1/\Gamma(s/2) = 0$，即 $s = -2, -4, -6, \dots$（且均为一阶零点）。这些完全由 $\Gamma$ 因子决定的零点称为**平凡零点**（trivial zeros）。
- 所有其余零点必须落在**临界带（critical strip）** $0 \le \mathrm{Re}(s) \le 1$ 内，称为**非平凡零点**（non-trivial zeros）。（事实上结合素数定理的证明可知 $\zeta(1+it)\neq 0$，再由对称性知 $\zeta(it)\neq 0$，所以非平凡零点严格落在开带 $0 \lt \mathrm{Re}(s) \lt 1$ 内。）

### 5.1 对称性与经典黎曼猜想

注意到对实数 $s \gt 1$ 有 $\Lambda(s) \in \mathbb{R}$，由 Schwarz 反射原理（即唯一性定理应用于 $\overline{\Lambda(\bar{s})}$）可得

$$\Lambda(\bar{s}) = \overline{\Lambda(s)}.$$

连同函数方程 $\Lambda(s) = \Lambda(1-s)$，如果 $\rho$ 是一个非平凡零点，那么 $\bar{\rho}$、$1-\rho$、$1-\bar{\rho}$ 也都是非平凡零点。也就是说，非平凡零点既关于**实轴**对称，又关于**临界线（critical line）** $\mathrm{Re}(s) = \frac{1}{2}$ 对称。

**黎曼猜想（Riemann Hypothesis, RH）**（Riemann，1859）：
$\zeta(s)$ 的每一个非平凡零点都位于临界线 $\mathrm{Re}(s) = \frac{1}{2}$ 上。等价地，完备化函数 $\Lambda(s)$（或整函数 $\xi(s)$）的全部零点都满足 $\mathrm{Re}(s) = \frac{1}{2}$。

在几何上，这意味着零点不再以 4 个一组的矩形出现，而是全部精准地落在对称轴 $\mathrm{Re}(s) = \frac{1}{2}$ 上（以共轭对 $\frac{1}{2} \pm i\gamma$ 出现）。数值计算已经验证了前万亿量级个非平凡零点全都位于临界线上，前几个零点的虚部为 $\gamma_1 \approx 14.1347$、$\gamma_2 \approx 21.0220$、$\gamma_3 \approx 25.0109$。

> **背景注记**：2026 年 11 月，数学社区出现了关于黎曼猜想（或相关结果）的 Lean 形式化未审稿进展（在 John Baez 的博客讨论中曾作为时代背景提及）。在严格的同行评审与学术界正式确认完成之前，RH 在本书乃至整个数学文献中仍作为最核心的经典待解问题（千禧年大奖难题之一）陈述，而它向各种 $L$-函数的推广（GRH、ERH、朗兰兹互反律与大黎曼猜想）构成了本书的主线。

> **前瞻**：你也许好奇，为什么给 $\zeta(s)$ 乘上 $\pi^{-s/2}\Gamma(s/2)$ 就让一切变得如此对称？在[第 6 章：$p$-进数、阿代尔环与 Tate 论文直觉](./06-p-adic-numbers-adeles-tate-thesis.md)中，你会看到 $\pi^{-s/2}\Gamma(s/2)$ 根本不是人为凑出来的“修正因子”——它正是实数域 $\mathbb{R}$（即无穷素点 $\infty$）上的“局部 $\zeta$ 因子” $\zeta_\infty(s)$，和每个素数 $p$ 的 $\zeta_p(s) = (1-p^{-s})^{-1}$ 地位完全平等！

---

## 6. 小结

1. $\Gamma(s) = \int_0^\infty e^{-x} x^{s-1}\,\mathrm{d}x$ 亚纯延拓到 $\mathbb{C}$，无零点，在 $0,-1,-2,\dots$ 有简单极点；换元 $x=\pi n^2 t$ 把 $\Lambda(s)=\pi^{-s/2}\Gamma(s/2)\zeta(s)$ 写成 $\psi(t)=\sum_{n=1}^\infty e^{-\pi n^2 t}$ 的 Mellin 变换。
2. 高斯函数 $e^{-\pi x^2}$ 是傅里叶变换的不动点；结合 Poisson 求和得到 Jacobi $\theta$ 变换律 $\vartheta(1/t)=\sqrt{t}\,\vartheta(t)$。
3. 在 $t=1$ 拆分 Mellin 积分并应用 $\theta$ 变换律，一步得到 $\Lambda(s) = \frac{1}{s(s-1)} + \int_1^\infty (t^{s/2}+t^{(1-s)/2})\psi(t)\,\frac{\mathrm{d}t}{t}$。
4. 由此立得：$\Lambda(s)$ 全平面亚纯（仅 $s=0,1$ 简单极点）、$\Lambda(s)=\Lambda(1-s)$、$\xi(s)=\frac{1}{2}s(s-1)\Lambda(s)$ 为整函数、$\zeta(s)$ 仅在 $s=1$ 有留数 $1$ 的简单极点且 $\zeta(0)=-1/2$。
5. $\zeta(s)$ 的平凡零点为负偶数 $-2,-4,\dots$；非平凡零点全在临界带 $0\le\mathrm{Re}(s)\le 1$ 内且与 $\Lambda(s)$ 零点重合；经典黎曼猜想断言它们全部位于临界线 $\mathrm{Re}(s)=1/2$ 上。

---

## 自检问题

**1.** 证明 $\Gamma(s)$ 在 $s = -n$（$n \in \mathbb{Z}_{\ge 0}$）处的极点是一阶的，且留数为 $\frac{(-1)^n}{n!}$。

<details markdown="1"><summary>点击显示答案</summary>

反复使用递推式 $\Gamma(s+1) = s\Gamma(s)$ 得

$$\Gamma(s) = \frac{\Gamma(s + n + 1)}{s(s+1)\cdots(s+n)}.$$

当 $s \to -n$ 时，分子 $\Gamma(s+n+1) \to \Gamma(1) = 1$（非零），分母中除因子 $(s+n)$ 外其余各因子趋于 $(-n)(-n+1)\cdots(-1) = (-1)^n n!$。因此 $s = -n$ 是简单极点，且留数为

$$\operatorname{Res}_{s=-n}\Gamma(s) = \lim_{s\to -n}(s+n)\Gamma(s) = \frac{\Gamma(1)}{(-n)(-n+1)\cdots(-1)} = \frac{(-1)^n}{n!}.$$

</details>

**2.** 在推导 $\Lambda(s) = \frac{1}{s(s-1)} + \int_1^\infty (t^{s/2}+t^{(1-s)/2})\psi(t)\,\frac{\mathrm{d}t}{t}$ 时，我们要求 $\mathrm{Re}(s) \gt 1$。请指出证明中具体哪一步使用了 $\mathrm{Re}(s) \gt 1$，并说明如果取 $0 \lt \mathrm{Re}(s) \lt 1$，该如何解释最后得到的等式。

<details markdown="1"><summary>点击显示答案</summary>

有两处直接使用了 $\mathrm{Re}(s) \gt 1$：
1. 将 $\Lambda(s) = \pi^{-s/2}\Gamma(s/2)\zeta(s)$ 写成 $\int_0^\infty \psi(t) t^{s/2}\,\frac{\mathrm{d}t}{t}$ 时，需要交换求和与积分号，这依赖 Dirichlet 级数 $\sum n^{-\sigma}$ 的绝对收敛（即 $\sigma \gt 1$）。
2. 计算反常积分 $\frac{1}{2}\int_1^\infty (u^{(1-s)/2} - u^{-s/2})\frac{\mathrm{d}u}{u}$ 时，为了保证上限 $u \to \infty$ 处两项 $u^{(1-s)/2}$ 与 $u^{-s/2}$ 都趋于 $0$，需要 $\mathrm{Re}((1-s)/2) \lt 0$ 且 $\mathrm{Re}(-s/2) \lt 0$，即 $\mathrm{Re}(s) \gt 1$。

当 $\mathrm{Re}(s) \le 1$（包括临界带 $0\lt \mathrm{Re}(s)\lt 1$）时，原来的 Dirichlet 级数和原积分都发散，但**右端最终表达式** $\frac{1}{s(s-1)} + \int_1^\infty (t^{s/2}+t^{(1-s)/2})\psi(t)\,\frac{\mathrm{d}t}{t}$ 仍在 $\mathbb{C}\setminus\{0,1\}$ 上处处收敛且全纯（因 $\psi(t) \lt 2e^{-\pi t}$）。根据全纯函数的唯一性定理（解析延拓原理），它就是 $\Lambda(s)$ 在全平面上的唯一亚纯延拓。

</details>

**3.** 利用 $\Lambda(s) = \Lambda(1-s)$ 和余元公式、Legendre 倍元公式 $\Gamma(s/2)\Gamma((s+1)/2) = 2^{1-s}\sqrt{\pi}\,\Gamma(s)$，完整推导出非对称函数方程 $\zeta(s) = 2^s\pi^{s-1}\sin\!\left(\frac{\pi s}{2}\right)\Gamma(1-s)\zeta(1-s)$。

<details markdown="1"><summary>点击显示答案</summary>

从 $\pi^{-s/2}\Gamma(s/2)\zeta(s) = \pi^{-(1-s)/2}\Gamma\!\left(\frac{1-s}{2}\right)\zeta(1-s)$ 出发，解出 $\zeta(s)$：

$$\zeta(s) = \pi^{s - 1/2} \frac{\Gamma\!\left(\frac{1-s}{2}\right)}{\Gamma\!\left(\frac{s}{2}\right)} \zeta(1-s).$$

先对分母应用余元公式：$\frac{1}{\Gamma(s/2)} = \frac{1}{\pi}\sin\!\left(\frac{\pi s}{2}\right)\Gamma\!\left(1 - \frac{s}{2}\right)$。再对 $\Gamma\!\left(\frac{1-s}{2}\right)\Gamma\!\left(1-\frac{s}{2}\right)$ 应用 Legendre 倍元公式（将倍元公式中的 $s$ 替换为 $1-s$，得 $\Gamma\!\left(\frac{1-s}{2}\right)\Gamma\!\left(\frac{2-s}{2}\right) = 2^{s}\sqrt{\pi}\,\Gamma(1-s)$）。合并所有因子：

$$\zeta(s) = \pi^{s-1/2} \cdot \frac{1}{\pi}\sin\!\left(\frac{\pi s}{2}\right) \cdot 2^s \sqrt{\pi}\,\Gamma(1-s)\zeta(1-s) = 2^s \pi^{s-1}\sin\!\left(\frac{\pi s}{2}\right)\Gamma(1-s)\zeta(1-s).$$

</details>

**4.** 用非对称函数方程计算 $\zeta(-3)$，并验证 $\zeta(-2) = 0$。

<details markdown="1"><summary>点击显示答案</summary>

已知 $\zeta(4) = \pi^4/90$，取 $s = -3$：

$$\zeta(-3) = 2^{-3}\pi^{-4}\sin\!\left(-\frac{3\pi}{2}\right)\Gamma(4)\zeta(4) = \frac{1}{8\pi^4}\cdot (+1) \cdot 6 \cdot \frac{\pi^4}{90} = \frac{6}{720} = \frac{1}{120}.$$

取 $s = -2$：此时 $1-s = 3$，而 $\Gamma(3) = 2$ 与 $\zeta(3) \approx 1.202$ 都是有限值，因此 $\sin(-\pi) = 0$ 直接给出 $\zeta(-2) = 2^{-2}\pi^{-3} \cdot 0 \cdot 2 \cdot \zeta(3) = 0$。

</details>

**5.** 证明 $\xi(s) = \frac{1}{2}s(s-1)\Lambda(s)$ 在 $s = 1$ 处的取值等于 $\frac{1}{2}$，并求 $\zeta(s)$ 在 $s = 0$ 处的取值 $\zeta(0) = -\frac{1}{2}$。

<details markdown="1"><summary>点击显示答案</summary>

由积分表示

$$\xi(s) = \frac{1}{2} + \frac{s(s-1)}{2}\int_1^\infty \left(t^{s/2} + t^{(1-s)/2}\right)\psi(t)\,\frac{\mathrm{d}t}{t}.$$

由于积分在 $s=1$（及 $s=0$）处有限，令 $s = 1$ 立得 $\xi(1) = \frac{1}{2} + 0 = \frac{1}{2}$（同样 $\xi(0) = \frac{1}{2}$）。

另一方面，写出

$$\zeta(s) = \frac{\pi^{s/2}}{\Gamma(s/2)}\Lambda(s) = \frac{2\pi^{s/2}\xi(s)}{s(s-1)\Gamma(s/2)} = \frac{\pi^{s/2}\xi(s)}{(s-1)\Gamma(s/2 + 1)},$$

其中最后一步用了 $s\Gamma(s/2) = 2\Gamma(s/2+1)$。现在右端在 $s = 0$ 处连续非零，直接代入 $s = 0$：

$$\zeta(0) = \frac{\pi^0 \xi(0)}{(-1)\Gamma(1)} = \frac{1/2}{-1} = -\frac{1}{2}.$$

</details>

---

## 参考

- Stein & Shakarchi, *Complex Analysis*, 第 5–6 章（Poisson 求和、$\Gamma$ 函数、$\zeta$ 函数的解析延拓与函数方程，推导极其清晰）。
- Iwaniec & Kowalski, *Analytic Number Theory*, 第 4–5 章（函数方程与 Riemann $\xi$ 函数）。
- Davenport, *Multiplicative Number Theory*, 第 8–10 章（$\Gamma$ 函数、$\theta$ 变换与函数方程）。
- Neukirch, *Algebraic Number Theory*, 第 VII 章第 1 节（完备化 $\zeta$ 函数的统一观点）。
