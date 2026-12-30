# 热方程、Stokes 算子与 Navier–Stokes 方程的数学理论

> 路线图位置：分析与偏微分方程 · 第 6 章
> 前置知识：[第 1 章](./01-measure-lebesgue-lp.md)（$L^p$ 空间、Fatou 引理、Fubini 定理）、[第 2 章](./02-hilbert-spaces-spectral-theory.md)（Hilbert 空间正交投影、紧自伴算子谱定理）、[第 5 章](./05-distributions-sobolev-elliptic-pde.md)（分布导数、Sobolev 空间、Poincaré 不等式、Rellich–Kondrachov 紧嵌入、Lax–Milgram 定理与椭圆正则性）、[理论力学第 16 章](../../classical-mechanics/docs/16-fluid-mechanics-navier-stokes.md)（不可压缩 Navier–Stokes 方程的物理推导与雷诺数）。
> 学习目标：以热方程的抛物平滑效应与能量耗散为起点，建立不可压缩流体力学的严格泛函分析框架——包括 Helmholtz–Leray 正交分解、Stokes 算子的紧预解与特征基构造、对流三线性型的反对称性、Leray–Hopf 弱解的 Faedo–Galerkin 存在性证明；通过标度不变性定量剖析 2D 能量临界与 3D 能量超临界的本质鸿沟，掌握 Ladyzhenskaya–Prodi–Serrin、Beale–Kato–Majda 与 Caffarelli–Kohn–Nirenberg 三大正则性定理，并看清 2026 年三维 Navier–Stokes 前沿进展如何推动 John Baez 在 Post-Millennium Problem 5 中转向"典型正则性 + 湍流第零定律"。

---

## 1. 一句话总结

**热方程用粘性耗散把任意粗糙初值瞬间熨成光滑函数，而三维不可压缩 Navier–Stokes 方程在投影到无散空间（Stokes 算子）后，虽然对流项严格守恒总动能并保证 Leray–Hopf 弱解全局存在，却因能量范数在三维是标度超临界的——涡旋可以带着趋近于零的总能量无限浓缩到极小尺度——导致能量不等式无法阻挡有限时间爆破，迫使现代数学流体理论走向正则性判据、部分正则性与统计意义上的典型行为。**

---

## 2. 热方程：抛物平滑效应与能量耗散

在迎战非线性的 Navier–Stokes 方程之前，先吃透它的线性粘性骨架——**热方程**（heat equation）：

$$\partial_t u = \nu \Delta u, \qquad u(\cdot, 0) = u_0,$$

其中 $\nu \gt 0$ 是扩散系数（在流体中即运动粘性系数 kinematic viscosity），$\Delta = \sum_{j=1}^d \partial_{x_j}^2$ 是 $d$ 维空间 Laplacian。热方程揭示了抛物型偏微分方程最迷人的两个特征：**瞬时无限次平滑效应**与**能量单调耗散**。

### 2.1 全空间 $\mathbb{R}^d$ 上的热核与瞬时平滑

在 $\mathbb{R}^d \times (0, \infty)$ 上，对空间变量 $x$ 作 Fourier 变换 $\hat{u}(\xi, t) = \int_{\mathbb{R}^d} e^{-i\xi\cdot x} u(x,t)\,\mathrm{d}x$，热方程变成对每个频率 $\xi \in \mathbb{R}^d$ 独立的一阶常微分方程：

$$\partial_t \hat{u}(\xi, t) = -\nu\lvert\xi\rvert^2 \hat{u}(\xi, t) \implies \hat{u}(\xi, t) = e^{-\nu\lvert\xi\rvert^2 t}\,\hat{u}_0(\xi).$$

利用高斯函数的逆 Fourier 变换公式 $\frac{1}{(2\pi)^d}\int_{\mathbb{R}^d} e^{i\xi\cdot x - \nu\lvert\xi\rvert^2 t}\,\mathrm{d}\xi = (4\pi\nu t)^{-d/2}\exp\!\left(-\frac{\lvert x\rvert^2}{4\nu t}\right)$（逐坐标配方法立得），卷积定理给出显式解

$$u(x, t) = (G_\nu(\cdot, t) * u_0)(x) = \int_{\mathbb{R}^d} G_\nu(x - y, t)\,u_0(y)\,\mathrm{d}y,$$

其中**热核**（heat kernel / 基本解）为

$$G_\nu(x, t) = \frac{1}{(4\pi\nu t)^{d/2}} \exp\!\left(-\frac{\lvert x\rvert^2}{4\nu t}\right), \qquad t \gt 0.$$

直接由高斯积分与逐点估计可验证热核的三条核心性质：

**1. 守恒与正性**：对所有 $t \gt 0$，有 $G_\nu(x, t) \gt 0$ 且 $\int_{\mathbb{R}^d} G_\nu(x, t)\,\mathrm{d}x = 1$。这立刻蕴含**极值原理**（若 $u_0 \ge 0$ 且不恒为零，则对任意 $t \gt 0$ 与任意 $x \in \mathbb{R}^d$ 都有 $u(x, t) \gt 0$——热方程以无穷大速度传播扰动，且 $\lVert u(t)\rVert_{L^\infty} \le \lVert u_0\rVert_{L^\infty}$）。

**2. 瞬时 $C^\infty$ 平滑**：只要 $t \gt 0$，无论初值 $u_0$ 多么粗糙（哪怕只是 $L^1(\mathbb{R}^d)$ 或 $L^2(\mathbb{R}^d)$ 函数，甚至是一个 Dirac $\delta$ 测度），卷积把所有空间导数都转移到光滑且急降的热核 $G_\nu(\cdot, t)$ 上：

$$\partial_x^\alpha u(x, t) = \int_{\mathbb{R}^d} \big(\partial_x^\alpha G_\nu(x - y, t)\big)\, u_0(y)\,\mathrm{d}y \in C^\infty(\mathbb{R}^d \times (0, \infty)).$$

**3. 定量平滑估计（Fourier 视角）**：由 Plancherel 定理，对任意整数阶导数 $m \ge 0$，

$$\lVert \nabla^m u(t)\rVert_{L^2(\mathbb{R}^d)}^2 = \frac{1}{(2\pi)^d} \int_{\mathbb{R}^d} \lvert\xi\rvert^{2m} e^{-2\nu\lvert\xi\rvert^2 t}\,\lvert\hat{u}_0(\xi)\rvert^2\,\mathrm{d}\xi.$$

函数 $s \mapsto s^m e^{-2s}$ 在 $s \ge 0$ 上的最大值在 $s = m/2$ 处取到，等于 $(m/(2e))^m$。令 $s = \nu\lvert\xi\rvert^2 t$，立即得到**抛物平滑界**：

$$\lVert \nabla^m u(t)\rVert_{L^2(\mathbb{R}^d)} \le \left(\frac{m}{2e}\right)^{m/2} (\nu t)^{-m/2}\,\lVert u_0\rVert_{L^2(\mathbb{R}^d)}, \qquad \forall t \gt 0.$$

注意到时间奇点 $(\nu t)^{-m/2}$ 反映了平滑需要"扩散时间"：高频 $\lvert\xi\rvert \gg (\nu t)^{-1/2}$ 被指数因子 $e^{-\nu\lvert\xi\rvert^2 t}$ 迅速抹平，而低频保持近乎不变。

### 2.2 有界区域上的特征展开、能量恒等式与指数衰减

现在转到物理与数学流体最常面对的场景：光滑或凸多面体有界开区域 $\Omega \subset \mathbb{R}^d$ 上的齐次 Dirichlet 初边值问题

$$\partial_t u = \nu \Delta u \quad \text{in }\Omega \times (0, \infty), \qquad u\rvert_{\partial\Omega} = 0, \qquad u(\cdot, 0) = u_0 \in L^2(\Omega).$$

由[第 5 章](./05-distributions-sobolev-elliptic-pde.md)的椭圆谱理论，Dirichlet Laplacian $-\Delta$ 在 $H_0^1(\Omega)$ 上具有离散正特征值 $0 \lt \lambda_1 \le \lambda_2 \le \cdots \to +\infty$ 与相应的 $L^2(\Omega)$ 标准正交特征基 $\{e_k\}_{k=1}^\infty \subset H_0^1(\Omega)$，满足 $-\Delta e_k = \lambda_k e_k$。将初值展开为 $u_0 = \sum_{k=1}^\infty c_k e_k$（其中 $c_k = \langle u_0, e_k\rangle_{L^2}$），则热方程的唯一解写为

$$u(x, t) = \sum_{k=1}^\infty c_k e^{-\nu\lambda_k t}\, e_k(x).$$

高频模态的衰减因子 $e^{-\nu\lambda_k t}$ 随 $\lambda_k \to +\infty$ 呈超快压制：对任意 $m \ge 1$ 和 $t \gt 0$，级数 $\sum_{k=1}^\infty \lambda_k^{2m} e^{-2\nu\lambda_k t}\lvert c_k\rvert^2 \lt \infty$ 立刻收敛，意味着 $u(t) \in D((-\Delta)^m)$ 对所有阶数成立（同样是瞬时平滑）。

即使不知道特征函数的具体表达式，只需用**能量方法**就能直击本质：在热方程两端同乘 $u$，在 $\Omega$ 上积分并对右边利用 $u\rvert_{\partial\Omega} = 0$ 做分部积分：

$$\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert u(t)\rVert_{L^2(\Omega)}^2 = \int_\Omega u\,\partial_t u\,\mathrm{d}x = \nu\int_\Omega u\,\Delta u\,\mathrm{d}x = -\nu\int_\Omega \lvert\nabla u\rvert^2\,\mathrm{d}x.$$

整理即得热方程的**能量恒等式**：

$$\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert u(t)\rVert_{L^2(\Omega)}^2 + \nu\lVert\nabla u(t)\rVert_{L^2(\Omega)}^2 = 0.$$

将它与[第 5 章](./05-distributions-sobolev-elliptic-pde.md)的 Poincaré 不等式（结合 Rayleigh 商的变分刻画）$\lVert\nabla u\rVert_{L^2}^2 \ge \lambda_1 \lVert u\rVert_{L^2}^2$ 联立：

$$\frac{\mathrm{d}}{\mathrm{d}t}\lVert u(t)\rVert_{L^2}^2 \le -2\nu\lambda_1 \lVert u(t)\rVert_{L^2}^2.$$

两边乘积分因子 $e^{2\nu\lambda_1 t}$ 并积分，得到**指数衰减估计**：

$$\lVert u(t)\rVert_{L^2(\Omega)} \le e^{-\nu\lambda_1 t}\,\lVert u_0\rVert_{L^2(\Omega)}, \qquad \forall t \ge 0.$$

这个最简模型把后文所有的戏码都预告清楚了：不可压缩 Navier–Stokes 方程正是在热方程上叠加了两个新机制——一是**不可压缩约束 $\nabla\cdot\mathbf{v} = 0$**（以及伴随的压力梯度 $-\nabla p$），需要用 Helmholtz–Leray 投影和 Stokes 算子处理；二是**二次非线性对流项 $(\mathbf{v}\cdot\nabla)\mathbf{v}$**，它会把能量搬向高频，与粘性平滑项 $\nu\Delta\mathbf{v}$ 展开殊死拉锯。

---

## 3. Helmholtz–Leray 分解与 Stokes 算子

从[理论力学第 16 章](../../classical-mechanics/docs/16-fluid-mechanics-navier-stokes.md)可知，常密度（记 $\rho \gt 0$ 为常数，或取归一化密度 $\rho = 1$ 并记运动学压力 $p = P/\rho$）不可压缩粘性流体在区域 $\Omega \subset \mathbb{R}^d$（$d=2,3$）中满足 **Navier–Stokes 方程组**：

$$\begin{cases}
\partial_t \mathbf{v} + (\mathbf{v}\cdot\nabla)\mathbf{v} = -\nabla p + \nu\Delta\mathbf{v} + \mathbf{f}, & \text{in }\Omega \times (0, T), \\
\nabla\cdot\mathbf{v} = 0, & \text{in }\Omega \times (0, T), \\
\mathbf{v}\rvert_{\partial\Omega} = \mathbf{0}, \qquad \mathbf{v}(\cdot, 0) = \mathbf{v}_0.
\end{cases}$$

这里的边界条件 $\mathbf{v}\rvert_{\partial\Omega} = \mathbf{0}$ 是粘性流体在刚性壁面上的**无滑移条件**（no-slip boundary condition）。要把它写成类似热方程的 Hilbert 空间演化方程，第一步就是把无散约束 $\nabla\cdot\mathbf{v} = 0$ 吸收到函数空间的定义里，并把压力梯度 $-\nabla p$ 正交投影掉。

### 3.1 无散函数空间 $H$ 与 $V$

设 $\Omega \subset \mathbb{R}^d$ 是有界连通开区域（边界足够正则，例如 $C^2$ 光滑区域或凸多面体，如三维立方体 $[0, L]^3$）。首先定义紧支光滑无散向量场空间：

$$\mathcal{V} = \big\{\mathbf{u} \in C_c^\infty(\Omega)^d \colon \nabla\cdot\mathbf{u} = 0\big\}.$$

分别取 $\mathcal{V}$ 在 $L^2(\Omega)^d$ 和 $H^1(\Omega)^d$ 范数下的完备闭包，得到不可压缩流体分析的两个核心 Hilbert 空间：

$$H = \overline{\mathcal{V}}^{\,L^2(\Omega)^d}, \qquad V = \overline{\mathcal{V}}^{\,H^1(\Omega)^d}.$$

利用分布散度与迹定理（[第 5 章](./05-distributions-sobolev-elliptic-pde.md)），这两个闭子空间有非常直观的刻画：

$$H = \big\{\mathbf{u} \in L^2(\Omega)^d \colon \nabla\cdot\mathbf{u} = 0\text{ 在 }\mathcal{D}'(\Omega)\text{ 中},\; \mathbf{u}\cdot\mathbf{n}\rvert_{\partial\Omega} = 0\big\},$$

$$V = \big\{\mathbf{u} \in H_0^1(\Omega)^d \colon \nabla\cdot\mathbf{u} = 0\big\}.$$

（注：对一般 $\mathbf{u} \in L^2(\Omega)^d$ 且 $\nabla\cdot\mathbf{u} \in L^2(\Omega)$，法向迹 $\mathbf{u}\cdot\mathbf{n}\rvert_{\partial\Omega}$ 在对偶空间 $H^{-1/2}(\partial\Omega)$ 中严格有定义；而 $V$ 中的场不仅法向分量为零，切向分量也因 $H_0^1$ 而在壁面处归零，恰好对应无滑移边界条件。）

空间 $H$ 配备标准 $L^2$ 内积 $\langle\mathbf{u}, \mathbf{w}\rangle_H = \int_\Omega \mathbf{u}\cdot\mathbf{w}\,\mathrm{d}x$；在 $V \subset H_0^1(\Omega)^d$ 上，由有界区域上的 Poincaré 不等式 $\lVert\mathbf{u}\rVert_{L^2} \le C_P \lVert\nabla\mathbf{u}\rVert_{L^2}$，梯度内积（Dirichlet 内积）

$$\langle\mathbf{u}, \mathbf{w}\rangle_V = \int_\Omega \nabla\mathbf{u}\cdot\nabla\mathbf{w}\,\mathrm{d}x \equiv \sum_{i,j=1}^d \int_\Omega (\partial_j u_i)(\partial_j w_i)\,\mathrm{d}x$$

诱导的范数 $\lVert\mathbf{u}\rVert_V = \lVert\nabla\mathbf{u}\rVert_{L^2}$ 与完整 $H^1$ 范数等价，故 $(V, \langle\cdot,\cdot\rangle_V)$ 也是 Hilbert 空间。记 $V'$ 为 $V$ 的连续对偶空间，利用 $H \cong H'$ 可建立标准的 **Gelfand 三元组**：

$$V \hookrightarrow\hookrightarrow H \cong H' \hookrightarrow V',$$

其中 $V \hookrightarrow\hookrightarrow H$ 是**紧嵌入**（因为 $V$ 是 $H_0^1(\Omega)^d$ 的闭子空间，由[第 5 章](./05-distributions-sobolev-elliptic-pde.md)的 Rellich–Kondrachov 紧嵌入定理 $H_0^1(\Omega)^d \hookrightarrow\hookrightarrow L^2(\Omega)^d$ 直接推出）。

### 3.2 Helmholtz–Leray 正交分解与 Leray 投影 $\mathbb{P}$

> **定理（Helmholtz–Leray 正交分解）**：设 $\Omega \subset \mathbb{R}^d$ 为有界 Lipschitz 区域，记梯度场空间为
>
> $$G = \big\{\nabla p \colon p \in H^1(\Omega)\big\} = \nabla H^1(\Omega) \subset L^2(\Omega)^d.$$
>
> 则 $G$ 是 $L^2(\Omega)^d$ 的闭子空间，且 $L^2(\Omega)^d$ 具有正交直和分解
>
> $$L^2(\Omega)^d = H \oplus G = H \oplus \nabla H^1(\Omega).$$

**证明**：分两步验证 $H \perp G$ 与 $L^2(\Omega)^d = H + G$（这同时推出 $G = H^\perp$ 必为闭子空间）。

**第一步（正交性 $H \perp G$）**：任取 $\mathbf{u} \in \mathcal{V}$ 与 $p \in H^1(\Omega)$。由分部积分（$\mathbf{u}$ 在 $\Omega$ 内紧支，无边界项）得

$$\langle\mathbf{u}, \nabla p\rangle_{L^2} = \int_\Omega \mathbf{u}\cdot\nabla p\,\mathrm{d}x = -\int_\Omega (\nabla\cdot\mathbf{u})\,p\,\mathrm{d}x = 0.$$

因 $\mathcal{V}$ 在 $H$ 中稠密，内积连续性立刻给出 $\langle\mathbf{u}, \nabla p\rangle_{L^2} = 0$ 对所有 $\mathbf{u} \in H$ 和 $\nabla p \in G$ 成立，故 $G \subseteq H^\perp$。

**第二步（分解存在性 $L^2(\Omega)^d = H + G$）**：任取 $\mathbf{w} \in L^2(\Omega)^d$。我们想找一个标量势 $p \in H^1(\Omega)$ 使 $\mathbf{u} \equiv \mathbf{w} - \nabla p$ 满足 $\nabla\cdot\mathbf{u} = 0$ 且 $\mathbf{u}\cdot\mathbf{n}\rvert_{\partial\Omega} = 0$，这正是弱形式的 **Neumann Poisson 问题**：

$$\int_\Omega \nabla p \cdot \nabla\varphi\,\mathrm{d}x = \int_\Omega \mathbf{w}\cdot\nabla\varphi\,\mathrm{d}x, \qquad \forall \varphi \in H^1(\Omega).$$

为消除常数自由度，考虑零均值空间 $\dot{H}^1(\Omega) = \{q \in H^1(\Omega) \colon \int_\Omega q\,\mathrm{d}x = 0\}$。在连通有界 Lipschitz 区域上，Poincaré–Wirtinger 不等式 $\lVert q\rVert_{L^2} \le C \lVert\nabla q\rVert_{L^2}$ 表明双线性型 $a_N(p, \varphi) = \int_\Omega \nabla p\cdot\nabla\varphi\,\mathrm{d}x$ 在 $\dot{H}^1(\Omega)$ 上连续且强制；右端泛函 $\varphi \mapsto \int_\Omega \mathbf{w}\cdot\nabla\varphi\,\mathrm{d}x$ 在 $\dot{H}^1(\Omega)$ 上有界（由 Cauchy–Schwarz 不等式）。由[第 5 章](./05-distributions-sobolev-elliptic-pde.md)的 **Lax–Milgram 定理**（或直接由 Hilbert 空间的 Riesz 表示定理），存在唯一的 $p \in \dot{H}^1(\Omega)$ 满足上述弱等式。

记 $\mathbf{u} = \mathbf{w} - \nabla p \in L^2(\Omega)^d$，于是 $\int_\Omega \mathbf{u}\cdot\nabla\varphi\,\mathrm{d}x = 0$ 对所有 $\varphi \in H^1(\Omega)$ 成立。一方面取 $\varphi \in C_c^\infty(\Omega)$ 给出 $\nabla\cdot\mathbf{u} = 0$（分布意义）；另一方面对一般 $\varphi \in C^\infty(\bar{\Omega})$ 分部积分得 $\int_{\partial\Omega} (\mathbf{u}\cdot\mathbf{n})\varphi\,\mathrm{d}S = 0$，即 $\mathbf{u}\cdot\mathbf{n}\rvert_{\partial\Omega} = 0$，从而 $\mathbf{u} \in H$。这样就把任意 $\mathbf{w}$ 唯一拆成了 $\mathbf{w} = \mathbf{u} + \nabla p \in H \oplus G$。证毕。

由[第 2 章](./02-hilbert-spaces-spectral-theory.md)的正交投影定理，上述直和唯一确定了一个有界线性正交投影算子，称为 **Leray 投影**（Leray projection / Helmholtz 投影）：

$$\mathbb{P} \colon L^2(\Omega)^d \to H, \qquad \mathbb{P}^2 = \mathbb{P} = \mathbb{P}^*, \qquad \ker\mathbb{P} = \nabla H^1(\Omega), \qquad \operatorname{im}\mathbb{P} = H.$$

**在周期环面 $\mathbb{T}^d$ 或全空间 $\mathbb{R}^d$ 上的显式 Fourier 公式**：当没有边界时，用 Fourier 变换算 $\mathbb{P}$ 易如反掌！设 $\mathbf{u} \in L^2(\mathbb{R}^d)^d$（或 $\mathbb{T}^d$，对 $\mathbf{k} \ne \mathbf{0}$ 的 Fourier 系数），无散条件 $\nabla\cdot\mathbf{u} = 0$ 翻译为代数正交条件 $i\mathbf{k}\cdot\hat{\mathbf{u}}(\mathbf{k}) = 0$，而梯度场 $\nabla p$ 翻译为平行于波矢的向量 $i\mathbf{k}\,\hat{p}(\mathbf{k})$。因此，把 $\hat{\mathbf{u}}(\mathbf{k})$ 正交投影到垂直于 $\mathbf{k}$ 的超平面上，立得

$$(\widehat{\mathbb{P}\mathbf{u}})_j(\mathbf{k}) = \sum_{l=1}^d \left(\delta_{jl} - \frac{k_j k_l}{\lvert\mathbf{k}\rvert^2}\right)\hat{u}_l(\mathbf{k}), \qquad \mathbf{k} \ne \mathbf{0}.$$

（在 $\mathbb{T}^d$ 上零频常数模 $\mathbf{k}=\mathbf{0}$ 本身无散，若未限制零均值则 $\widehat{\mathbb{P}\mathbf{u}}(\mathbf{0}) = \hat{\mathbf{u}}(\mathbf{0})$。）不难一眼核验矩阵 $P_{jl}(\mathbf{k}) = \delta_{jl} - k_j k_l/\lvert\mathbf{k}\rvert^2$ 满足 $k_j P_{jl}(\mathbf{k}) = 0$、$P(\mathbf{k})^2 = P(\mathbf{k})$、$P(\mathbf{k})^\mathsf{T} = P(\mathbf{k})$，且对任意标量 $p$ 有 $P(\mathbf{k})(i\mathbf{k}\,\hat{p}) = \mathbf{0}$。

**压力的数学角色——瞬时非局部 Lagrange 乘子**：把 $\mathbb{P}$ 作用到原 Navier–Stokes 动量方程 $\rho\big(\partial_t\mathbf{v} + (\mathbf{v}\cdot\nabla)\mathbf{v}\big) = -\nabla P + \mu\Delta\mathbf{v} + \rho\mathbf{f}$ 上，压力梯度 $-\nabla P \in \ker\mathbb{P}$ 被**瞬间消灭**！反过来，只要知道当前时刻的速度场 $\mathbf{v}(\cdot, t)$，对动量方程两边取散度，利用 $\nabla\cdot\partial_t\mathbf{v} = 0$、$\nabla\cdot\Delta\mathbf{v} = 0$ 以及 $\partial_i(v_j\partial_j v_i) = \partial_i\partial_j(v_i v_j)$（因为 $\partial_j v_j = 0$），压力 $P$ 由一个纯空间椭圆 Poisson 方程**瞬时**决定：

$$-\Delta P = \rho\,\sum_{i,j=1}^d \partial_i\partial_j(v_i v_j) - \rho\,\nabla\cdot\mathbf{f}.$$

这揭示了一个深刻的物理与分析事实：不可压缩流体的压力 $P$ 不是带有独立初值的动力学变量，而是强制维持 $\nabla\cdot\mathbf{v} = 0$ 的 **Lagrange 乘子**；因为 $-\Delta$ 的逆是全空间卷积（Green 函数），所以一处流速变化通过压力场以**非局部、瞬时**的方式传遍整个区域 $\Omega$。这正是 Navier–Stokes 比一般局部抛物方程棘手得多的重要根源之一。

### 3.3 Stokes 边值问题与 Stokes 算子 $A = -\mathbb{P}\Delta$

为了在无散空间 $H$ 里构造 Laplacian 的精确替代品，考虑定常 **Stokes 边值问题**：给定 $\mathbf{f} \in H$（或更一般地 $\mathbf{f} \in V'$），求速度场 $\mathbf{u}$ 与压力 $p$ 满足

$$\begin{cases}
-\Delta\mathbf{u} + \nabla p = \mathbf{f}, & \text{in }\Omega, \\
\nabla\cdot\mathbf{u} = 0, & \text{in }\Omega, \\
\mathbf{u}\rvert_{\partial\Omega} = \mathbf{0}.
\end{cases}$$

**弱形式与 Lax–Milgram 适定性**：用任意测试函数 $\mathbf{w} \in V$ 与第一式作 $L^2$ 内积并分部积分。因为 $\mathbf{w} \in H_0^1(\Omega)^d$ 且 $\nabla\cdot\mathbf{w} = 0$，压力项 $\int_\Omega \nabla p\cdot\mathbf{w}\,\mathrm{d}x = -\int_\Omega p(\nabla\cdot\mathbf{w})\,\mathrm{d}x = 0$ 自动消失！于是 Stokes 问题的弱形式化简为：求 $\mathbf{u} \in V$ 使得

$$a(\mathbf{u}, \mathbf{w}) \equiv \int_\Omega \nabla\mathbf{u}\cdot\nabla\mathbf{w}\,\mathrm{d}x = \langle\mathbf{f}, \mathbf{w}\rangle_{L^2}, \qquad \forall \mathbf{w} \in V.$$

双线性型 $a(\cdot, \cdot)$ 正是 $V$ 上的内积 $\langle\cdot, \cdot\rangle_V$，显然有界且严格强制（$a(\mathbf{u}, \mathbf{u}) = \lVert\mathbf{u}\rVert_V^2$）；而对 $\mathbf{f} \in H$，由 Poincaré 不等式有 $\lvert\langle\mathbf{f}, \mathbf{w}\rangle_{L^2}\rvert \le \lVert\mathbf{f}\rVert_H \lVert\mathbf{w}\rVert_H \le C_P \lVert\mathbf{f}\rVert_H \lVert\mathbf{w}\rVert_V$。由 **Lax–Milgram 定理**（[第 5 章](./05-distributions-sobolev-elliptic-pde.md)），对每个 $\mathbf{f} \in H$ 存在**唯一**弱解 $\mathbf{u} = S\mathbf{f} \in V$，且满足连续依赖估计 $\lVert S\mathbf{f}\rVert_V \le C_P \lVert\mathbf{f}\rVert_H$。（若要反求压力，de Rham 定理保证由泛函 $\mathbf{w} \mapsto \langle -\Delta\mathbf{u} - \mathbf{f}, \mathbf{w}\rangle$ 在 $\mathcal{V}$ 上为零可唯一恢复 $p \in L^2(\Omega)/\mathbb{R}$。）

**Stokes 算子的定义与正则性**：将上述双射 $S \colon H \to D(A) \subset V$ 取逆，即定义 **Stokes 算子** $A = S^{-1}$：

$$D(A) = \big\{\mathbf{u} \in V \colon \exists\,\mathbf{f} \in H\text{ 使 } a(\mathbf{u}, \mathbf{w}) = \langle\mathbf{f}, \mathbf{w}\rangle_H,\;\forall\mathbf{w}\in V\big\}, \qquad A\mathbf{u} = \mathbf{f}.$$

当 $\mathbf{u} \in H^2(\Omega)^d \cap V$ 时，对任意 $\mathbf{w} \in V$ 分部积分得 $a(\mathbf{u}, \mathbf{w}) = \langle -\Delta\mathbf{u}, \mathbf{w}\rangle_{L^2} = \langle -\mathbb{P}\Delta\mathbf{u}, \mathbf{w}\rangle_H$，因此

$$A\mathbf{u} = -\mathbb{P}\Delta\mathbf{u}.$$

借助椭圆系统正则性理论（光滑区域上的 Cattabriga 定理 1961，以及凸多面体区域——特别是三维立方体 $[0, L]^3$——上的 Dauge 1989 / Grisvard 定理），只要 $\Omega$ 是 $C^2$ 光滑区域或三维凸多面体，就有精确的定义域刻画与二阶椭圆估计：

$$D(A) = H^2(\Omega)^d \cap V, \qquad \lVert\mathbf{u}\rVert_{H^2(\Omega)} \le C_\Omega \lVert A\mathbf{u}\rVert_{L^2(\Omega)}.$$

### 3.4 $A^{-1}$ 的紧自伴性与无散特征基 $\{\mathbf{w}_k\}$

> **定理（Stokes 算子的谱分解）**：在有界区域 $\Omega \subset \mathbb{R}^d$ 上，逆算子 $A^{-1} \colon H \to H$ 是**紧的、自伴的、严格正定**的有界线性算子。因此 Stokes 算子 $A$ 拥有一列趋于无穷的离散正特征值
>
> $$0 \lt \mu_1 \le \mu_2 \le \cdots \le \mu_k \to +\infty$$
>
> 以及对应的特征函数列 $\{\mathbf{w}_k\}_{k=1}^\infty \subset D(A) \subset V$，满足 $A\mathbf{w}_k = \mu_k\mathbf{w}_k$（即存在压力 $p_k$ 使 $-\Delta\mathbf{w}_k + \nabla p_k = \mu_k\mathbf{w}_k$、$\nabla\cdot\mathbf{w}_k = 0$、$\mathbf{w}_k\rvert_{\partial\Omega} = \mathbf{0}$），且 $\{\mathbf{w}_k\}$ 构成 $H$ 的标准正交基，同时 $\{\mu_k^{-1/2}\mathbf{w}_k\}$ 构成 $V$ 的标准正交基。

**证明**：把 $A^{-1} \colon H \to H$ 写成复合映射 $A^{-1} = \iota \circ S$，其中 $S \colon H \to V$ 是有界解算子，$\iota \colon V \hookrightarrow\hookrightarrow H$ 是由 Rellich–Kondrachov 定理保证的**紧嵌入**。有界算子与紧算子的复合必为紧算子（[第 2 章](./02-hilbert-spaces-spectral-theory.md)），故 $A^{-1} \colon H \to H$ 是紧算子！

**自伴性**：对任意 $\mathbf{f}, \mathbf{g} \in H$，记 $\mathbf{u} = A^{-1}\mathbf{f} \in V$、$\mathbf{w} = A^{-1}\mathbf{g} \in V$。由弱形式定义直接得

$$\langle A^{-1}\mathbf{f}, \mathbf{g}\rangle_H = \langle\mathbf{u}, A\mathbf{w}\rangle_H = a(\mathbf{u}, \mathbf{w}) = a(\mathbf{w}, \mathbf{u}) = \langle A\mathbf{u}, \mathbf{w}\rangle_H = \langle\mathbf{f}, A^{-1}\mathbf{g}\rangle_H.$$

（实 Hilbert 空间上对称有界算子即自伴。）

**严格正定性**：对任意非零 $\mathbf{f} \in H$，$\mathbf{u} = A^{-1}\mathbf{f} \ne \mathbf{0}$（因 $A\mathbf{u} = \mathbf{f} \ne \mathbf{0}$），从而

$$\langle A^{-1}\mathbf{f}, \mathbf{f}\rangle_H = a(\mathbf{u}, \mathbf{u}) = \lVert\nabla\mathbf{u}\rVert_{L^2}^2 \gt 0,$$

这也说明 $\ker(A^{-1}) = \{\mathbf{0}\}$。

于是应用[第 2 章](./02-hilbert-spaces-spectral-theory.md)的**紧自伴算子谱定理**，$H$ 存在由 $A^{-1}$ 的特征向量构成的标准正交基 $\{\mathbf{w}_k\}_{k=1}^\infty$，对应特征值 $\lambda_k(A^{-1}) = \mu_k^{-1} \gt 0$ 满足 $\mu_k^{-1} \to 0$（即 $\mu_k \to +\infty$）。显然 $\mathbf{w}_k = \mu_k A^{-1}\mathbf{w}_k \in D(A) \subset V$ 且 $A\mathbf{w}_k = \mu_k\mathbf{w}_k$。最后检验 $V$-正交性：

$$\langle\mathbf{w}_j, \mathbf{w}_k\rangle_V = a(\mathbf{w}_j, \mathbf{w}_k) = \langle A\mathbf{w}_j, \mathbf{w}_k\rangle_H = \mu_j\langle\mathbf{w}_j, \mathbf{w}_k\rangle_H = \mu_j \delta_{jk}.$$

若 $\mathbf{v} \in V$ 与所有 $\mathbf{w}_k$ 在 $V$ 中正交，则 $0 = \langle\mathbf{v}, \mathbf{w}_k\rangle_V = \mu_k\langle\mathbf{v}, \mathbf{w}_k\rangle_H$，由 $\mu_k \gt 0$ 和 $\{\mathbf{w}_k\}$ 在 $H$ 中完备推出 $\mathbf{v} = \mathbf{0}$，故 $\{\mu_k^{-1/2}\mathbf{w}_k\}$ 也是 $V$ 的标准正交基。证毕。

### 3.5 两个极易踩坑的关键辨析

**辨析（a）：有界区域上 $A\mathbf{u} = -\mathbb{P}\Delta\mathbf{u} \ne -\Delta\mathbf{u}$，而周期环面 $\mathbb{T}^3$ 上 $\mathbb{P}$ 与 $\Delta$ 可交换**。

初学流体 PDE 很容易误以为："既然 $\nabla\cdot\mathbf{u} = 0$，那么 $\nabla\cdot(\Delta\mathbf{u}) = \Delta(\nabla\cdot\mathbf{u}) = 0$，所以 $\Delta\mathbf{u}$ 已经无散了，怎么还需要 Leray 投影 $\mathbb{P}$？"

这个想法漏掉了**边界法向条件**！回顾 $H$ 的刻画：一个向量场属于 $H$ 不仅要求内部 $\nabla\cdot\mathbf{g} = 0$，还要求边界上法向迹 $\mathbf{g}\cdot\mathbf{n}\rvert_{\partial\Omega} = 0$。在有界区域（如三维立方体 $[0, L]^3$）上，即便 $\mathbf{u} \in D(A)$ 满足 $\mathbf{u}\rvert_{\partial\Omega} = \mathbf{0}$，它的二阶导数 $\Delta\mathbf{u}$ 在边界上的法向分量 $(\Delta\mathbf{u})\cdot\mathbf{n}\rvert_{\partial\Omega}$ **一般并不为零**！因此 $\Delta\mathbf{u} \notin H$，施加 $\mathbb{P}$ 时必须减掉一个非零调和压力梯度 $\nabla p$ 来把边界法向分量拉回零：

$$A\mathbf{u} = -\mathbb{P}\Delta\mathbf{u} = -\Delta\mathbf{u} + \nabla p \ne -\Delta\mathbf{u}.$$

相反，在没有边界的周期环面 $\mathbb{T}^3$（或全空间 $\mathbb{R}^3$）上，$\mathbb{P}$ 与 $\Delta$ 都是 Fourier 空间中的对角乘子（分别乘以 $\delta_{jl} - k_j k_l/\lvert\mathbf{k}\rvert^2$ 和 $-\lvert\mathbf{k}\rvert^2$），乘子矩阵当然与标量可交换！因此在 $\mathbb{T}^3$ 上 $\mathbb{P}\Delta = \Delta\mathbb{P}$，$A = -\Delta\rvert_H$，特征压力 $p_k \equiv 0$。正是这一边界差异，使得有界无滑移区域上的高阶估计比周期箱子微妙得多（我们将在第 5 节的 2D 涡量拟能估计中再次见到它）。

**辨析（b）：为什么 John Baez 在 Post-Millennium Problem 5 中专门选用 Stokes 特征基 $\{\mathbf{w}_1, \dots, \mathbf{w}_N\}$？**

在 John Baez 提出的 Post-Millennium Problem 5 中，流体被装在带无滑移壁面的三维立方体箱子 $\Omega = [0, L]^3$ 里，外力 $\mathbf{f}$ 和初值 $\mathbf{v}_0$ 并非人为精心设计的"最坏情况"，而是从**有限维高斯随机系综**里抽出的"典型"光滑无散场。要在一个无滑移箱子里构造既满足 $\nabla\cdot\mathbf{v} = 0$ 又满足 $\mathbf{v}\rvert_{\partial\Omega} = \mathbf{0}$ 的有限维随机场，最自然、最规范的基底不是普通的标量正弦余弦函数（它们无法同时维持无散与无滑移），而恰恰是本节刚刚证明存在的 **Stokes 算子前 $N$ 个特征函数 $\{\mathbf{w}_1, \dots, \mathbf{w}_N\}$**！以独立高斯随机系数展开 $\mathbf{v}_0 = \sum_{k=1}^N \xi_k \mathbf{w}_k$ 与 $\mathbf{f} = \sum_{k=1}^N \eta_k \mathbf{w}_k$，既自动保证光滑、无散、无滑移，又用特征值 $\mu_k$ 的大小自然定义了"大尺度驱动"与"小尺度截断"。

---

## 4. Navier–Stokes 的能量恒等式、三线性反对称性与 Leray–Hopf 弱解

有了 Leray 投影 $\mathbb{P}$ 和 Stokes 算子 $A = -\mathbb{P}\Delta$，现在可以把不可压缩 Navier–Stokes 方程（取 $\rho = 1$）投影到无散空间 $H$ 上，写成抽象演化方程：

$$\partial_t \mathbf{v} + \nu A\mathbf{v} + B(\mathbf{v}, \mathbf{v}) = \mathbb{P}\mathbf{f}, \qquad \mathbf{v}(0) = \mathbf{v}_0 \in H,$$

其中二次非线性算子定义为 $B(\mathbf{u}, \mathbf{v}) \equiv \mathbb{P}\big[(\mathbf{u}\cdot\nabla)\mathbf{v}\big]$。

### 4.1 三线性对流型 $b(\mathbf{u}, \mathbf{v}, \mathbf{w})$ 与反对称性证明

为分析非线性项 $B(\mathbf{u}, \mathbf{v})$ 与测试场 $\mathbf{w}$ 的配对，定义**三线性型**：

$$b(\mathbf{u}, \mathbf{v}, \mathbf{w}) \equiv \int_\Omega \big((\mathbf{u}\cdot\nabla)\mathbf{v}\big)\cdot\mathbf{w}\,\mathrm{d}x = \sum_{i,j=1}^d \int_\Omega u_j\,(\partial_j v_i)\,w_i\,\mathrm{d}x.$$

先检查它的有界性：在 $d = 2, 3$（乃至 $d = 4$）维中，由[第 5 章](./05-distributions-sobolev-elliptic-pde.md)的 Sobolev 嵌入定理有 $H_0^1(\Omega) \hookrightarrow L^4(\Omega)$（三维甚至嵌入到 $L^6(\Omega)$）。利用三项 Hölder 不等式（$\frac{1}{4} + \frac{1}{2} + \frac{1}{4} = 1$）立刻得

$$\lvert b(\mathbf{u}, \mathbf{v}, \mathbf{w})\rvert \le \lVert\mathbf{u}\rVert_{L^4}\,\lVert\nabla\mathbf{v}\rVert_{L^2}\,\lVert\mathbf{w}\rVert_{L^4} \le C\,\lVert\mathbf{u}\rVert_V\,\lVert\mathbf{v}\rVert_V\,\lVert\mathbf{w}\rVert_V.$$

故 $b \colon V \times V \times V \to \mathbb{R}$ 是连续三线性型（且对 $\mathbf{w} \in V$ 有 $\langle B(\mathbf{u}, \mathbf{v}), \mathbf{w}\rangle = b(\mathbf{u}, \mathbf{v}, \mathbf{w})$）。

接下来是整个流体数学理论中最核心的代数抵消——**反对称性**：

> **定理（三线性型的反对称性与能量抵消）**：对任意 $\mathbf{u} \in V$ 和 $\mathbf{v}, \mathbf{w} \in H_0^1(\Omega)^d$（或 $\mathbf{v}, \mathbf{w} \in H^1(\Omega)^d$），均有
>
> $$b(\mathbf{u}, \mathbf{v}, \mathbf{w}) = -b(\mathbf{u}, \mathbf{w}, \mathbf{v}).$$
>
> 特别地，取 $\mathbf{w} = \mathbf{v}$ 立得
>
> $$b(\mathbf{u}, \mathbf{v}, \mathbf{v}) = 0.$$

**证明**：因 $\mathcal{V}$ 在 $V$ 中稠密、$C^\infty(\bar{\Omega})^d$ 在 $H^1(\Omega)^d$ 中稠密，且 $b$ 在 $V \times H^1 \times H^1$ 上连续，只需对光滑场 $\mathbf{u} \in \mathcal{V}$ 和 $\mathbf{v}, \mathbf{w} \in C^\infty(\bar{\Omega})^d$ 证明即可。利用乘积求导法则 $\partial_j(v_i w_i) = (\partial_j v_i) w_i + v_i (\partial_j w_i)$，把两项相加后分部积分：

$$b(\mathbf{u}, \mathbf{v}, \mathbf{w}) + b(\mathbf{u}, \mathbf{w}, \mathbf{v}) = \sum_{i,j=1}^d \int_\Omega u_j\,\partial_j(v_i w_i)\,\mathrm{d}x = \int_{\partial\Omega} (\mathbf{u}\cdot\mathbf{n})(\mathbf{v}\cdot\mathbf{w})\,\mathrm{d}S - \int_\Omega (\nabla\cdot\mathbf{u})(\mathbf{v}\cdot\mathbf{w})\,\mathrm{d}x.$$

由于 $\mathbf{u} \in \mathcal{V}$ 在边界上满足 $\mathbf{u}\cdot\mathbf{n}\rvert_{\partial\Omega} = 0$（甚至 $\mathbf{u}\rvert_{\partial\Omega} = \mathbf{0}$）且在内部满足 $\nabla\cdot\mathbf{u} = 0$，边界积分与体积分**同时为零**！于是 $b(\mathbf{u}, \mathbf{v}, \mathbf{w}) + b(\mathbf{u}, \mathbf{w}, \mathbf{v}) = 0$。令 $\mathbf{w} = \mathbf{v}$ 得 $2\,b(\mathbf{u}, \mathbf{v}, \mathbf{v}) = 0$，即 $b(\mathbf{u}, \mathbf{v}, \mathbf{v}) = 0$。证毕。

**物理含义**：非线性对流项 $(\mathbf{v}\cdot\nabla)\mathbf{v}$ 对整个流体系统所做的总功 $b(\mathbf{v}, \mathbf{v}, \mathbf{v})$ 恒等于零！它既不凭空制造动能，也不直接消耗动能——它的唯一职责是**把动能在不同空间尺度（不同波数模态）之间保守地重新分配**（即湍流中的能量级串：大涡裂解把能量输送给小涡，最终在极小尺度上交由粘性项 $\nu\Delta\mathbf{v}$ 转化为热能）。

### 4.2 能量恒等式与长时间平均能量平衡

对光滑解 $\mathbf{v}(x, t)$，将投影后的 Navier–Stokes 方程与 $\mathbf{v}$ 作 $H$-内积：

$$\left\langle \partial_t \mathbf{v}, \mathbf{v}\right\rangle_H + \nu\langle A\mathbf{v}, \mathbf{v}\rangle_H + b(\mathbf{v}, \mathbf{v}, \mathbf{v}) = \langle\mathbb{P}\mathbf{f}, \mathbf{v}\rangle_H.$$

代入 $\langle\partial_t\mathbf{v}, \mathbf{v}\rangle_H = \frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert\mathbf{v}\rVert_{L^2}^2$、$\langle A\mathbf{v}, \mathbf{v}\rangle_H = \lVert\nabla\mathbf{v}\rVert_{L^2}^2$、反对称抵消 $b(\mathbf{v}, \mathbf{v}, \mathbf{v}) = 0$ 以及 $\langle\mathbb{P}\mathbf{f}, \mathbf{v}\rangle_H = \langle\mathbf{f}, \mathbf{v}\rangle_{L^2}$，即得 **Navier–Stokes 能量恒等式**：

$$\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert\mathbf{v}(t)\rVert_{L^2(\Omega)}^2 + \nu\lVert\nabla\mathbf{v}(t)\rVert_{L^2(\Omega)}^2 = \langle\mathbf{f}(t), \mathbf{v}(t)\rangle_{L^2(\Omega)}.$$

注意：当 $\mathbf{f} = \mathbf{0}$ 时，它和第 2 节的热方程能量恒等式长得**一模一样**！两边在 $[0, T]$ 上对时间积分，再除以总时间 $T$ 与区域体积 $\lvert\Omega\rvert$：

$$\frac{\lVert\mathbf{v}(T)\rVert_{L^2}^2 - \lVert\mathbf{v}_0\rVert_{L^2}^2}{2 T \lvert\Omega\rvert} + \frac{\nu}{T\lvert\Omega\rvert}\int_0^T \int_\Omega \lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}x\,\mathrm{d}t = \frac{1}{T\lvert\Omega\rvert}\int_0^T \int_\Omega \mathbf{f}\cdot\mathbf{v}\,\mathrm{d}x\,\mathrm{d}t.$$

若外力 $\mathbf{f}$ 在时间上一致有界（例如定常外力 $\mathbf{f}(x) \in H$），由 Poincaré 不等式和 Cauchy–Schwarz 易证 $\lVert\mathbf{v}(t)\rVert_{L^2}$ 对所有 $t \ge 0$ 一致有界（见自检问题第 3 题），从而第一项随 $T \to \infty$ 趋于零！记时空平均为 $\langle g\rangle \equiv \lim_{T\to\infty} \frac{1}{T\lvert\Omega\rvert}\int_0^T\int_\Omega g(x,t)\,\mathrm{d}x\,\mathrm{d}t$，就得到统计定常态下的**长时间能量收支平衡**：

$$\varepsilon \equiv \nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle = \langle\mathbf{f}\cdot\mathbf{v}\rangle.$$

左端 $\varepsilon$ 是单位质量单位时间的**平均粘性耗散率**，右端是外力的**平均能量注入率**。在下一章[第 7 章](./07-turbulence-kolmogorov-anomalous-dissipation.md)中，这个简洁的等式将是 Kolmogorov 湍流理论与湍流第零定律（$\nu \to 0^+$ 时 $\varepsilon(\nu)$ 是否保持正下界）的直接出发点。

### 4.3 Leray–Hopf 弱解与 Faedo–Galerkin 存在性构造

能量恒等式天然指出了控制解的唯一先验范数：只要 $\mathbf{v}_0 \in H$ 且 $\mathbf{f} \in L^2(0, T; V')$，解就应当落在空间

$$\mathbf{v} \in L^\infty(0, T; H) \cap L^2(0, T; V)$$

之中。1934 年 Jean Leray（在全空间 $\mathbb{R}^3$ 上）和 1951 年 Eberhard Hopf（在任意有界区域 $\Omega \subset \mathbb{R}^3$ 上）首次证明了在这类空间中**全局弱解**对所有初值都存在！

**定义（Leray–Hopf 弱解）**：给定 $\mathbf{v}_0 \in H$ 和 $\mathbf{f} \in L^2(0, T; V')$，函数 $\mathbf{v} \in L^\infty(0, T; H) \cap L^2(0, T; V)$（且作为时间函数在 $H$ 中弱连续）称为 Navier–Stokes 方程的 **Leray–Hopf 弱解**，如果：

**1. 弱方程**：对所有光滑无散测试函数 $\boldsymbol\varphi \in C_c^\infty([0, T) \times \Omega)^d$（满足 $\nabla\cdot\boldsymbol\varphi = 0$），有

$$-\int_0^T \langle\mathbf{v}(t), \partial_t\boldsymbol\varphi(t)\rangle_H\,\mathrm{d}t + \nu\int_0^T \langle\nabla\mathbf{v}(t), \nabla\boldsymbol\varphi(t)\rangle_{L^2}\,\mathrm{d}t + \int_0^T b(\mathbf{v}(t), \mathbf{v}(t), \boldsymbol\varphi(t))\,\mathrm{d}t = \langle\mathbf{v}_0, \boldsymbol\varphi(0)\rangle_H + \int_0^T \langle\mathbf{f}(t), \boldsymbol\varphi(t)\rangle\,\mathrm{d}t.$$

**2. 全局能量不等式**：对几乎所有（事实上所有）$t \in [0, T]$，成立

$$\frac{1}{2}\lVert\mathbf{v}(t)\rVert_{L^2}^2 + \nu\int_0^t \lVert\nabla\mathbf{v}(s)\rVert_{L^2}^2\,\mathrm{d}s \le \frac{1}{2}\lVert\mathbf{v}_0\rVert_{L^2}^2 + \int_0^t \langle\mathbf{f}(s), \mathbf{v}(s)\rangle\,\mathrm{d}s.$$

> **为什么是能量"不等式"$\le$ 而非"等式"$=$？**
> 这是现代流体 PDE 最具戏剧性的细节之一！在取极限构造弱解时，近似解 $\mathbf{v}^{(N)}$ 在每一步都满足精确能量**等式**；但从 $\mathbf{v}^{(N)}$ 过渡到极限 $\mathbf{v}$ 时，我们只有 $L^2(0,T; V)$ 中的**弱收敛**和 $L^\infty(0,T; H)$ 中的**弱*收敛**。Hilbert 空间范数的平方只满足**弱下半连续性**（及[第 1 章](./01-measure-lebesgue-lp.md)的 Fatou 引理）：
>
> $$\lVert\mathbf{v}(t)\rVert_{L^2}^2 \le \liminf_{N\to\infty}\lVert\mathbf{v}^{(N)}(t)\rVert_{L^2}^2, \qquad \int_0^t \lVert\nabla\mathbf{v}(s)\rVert_{L^2}^2\,\mathrm{d}s \le \liminf_{N\to\infty}\int_0^t \lVert\nabla\mathbf{v}^{(N)}(s)\rVert_{L^2}^2\,\mathrm{d}s.$$
>
> 若高频振荡在 $N \to \infty$ 时带走了非零动能而未在弱极限中显现，不等式就会严格成立（$\lt$）！换言之，Leray–Hopf 能量不等式在数学上主动为**反常能量耗散**（甚至弱解的非唯一性）留出了门缝。

下面完整勾勒 **Faedo–Galerkin 逼近**如何从 Stokes 特征基构造出 Leray–Hopf 弱解——每一步都用上了前面铺垫的工具：

**第一步（有限维 Galerkin 截断）**：利用第 3 节的 Stokes 特征基 $\{\mathbf{w}_k\}_{k=1}^\infty$，记前 $N$ 阶子空间为 $V_N = \operatorname{span}\{\mathbf{w}_1, \dots, \mathbf{w}_N\}$，正交投影为 $P_N \colon H \to V_N$。寻找形如

$$\mathbf{v}^{(N)}(x, t) = \sum_{k=1}^N c_k^{(N)}(t)\,\mathbf{w}_k(x)$$

的近似解，要求它满足投影方程 $\partial_t\mathbf{v}^{(N)} + \nu A\mathbf{v}^{(N)} + P_N B(\mathbf{v}^{(N)}, \mathbf{v}^{(N)}) = P_N\mathbf{f}$ 且 $\mathbf{v}^{(N)}(0) = P_N\mathbf{v}_0$。展开到每个模态 $\mathbf{w}_k$ 上，这是一组 $N$ 维二次常微分方程组：

$$\dot{c}_k^{(N)}(t) + \nu\mu_k c_k^{(N)}(t) + \sum_{l,m=1}^N b(\mathbf{w}_l, \mathbf{w}_m, \mathbf{w}_k)\,c_l^{(N)}(t)\,c_m^{(N)}(t) = \langle\mathbf{f}(t), \mathbf{w}_k\rangle_H, \qquad k = 1, \dots, N.$$

由 Picard–Lindelöf 定理，该 ODE 局部存在唯一解。关键一步：把方程乘以 $c_k^{(N)}$ 并对 $k = 1, \dots, N$ 求和，由于 $\mathbf{v}^{(N)} \in V$，三线性反对称性 $b(\mathbf{v}^{(N)}, \mathbf{v}^{(N)}, \mathbf{v}^{(N)}) = 0$ 在**每一个有限维截断 $N$ 上精确成立**！于是 $\mathbf{v}^{(N)}$ 严格满足能量恒等式：

$$\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert\mathbf{v}^{(N)}(t)\rVert_{L^2}^2 + \nu\lVert\nabla\mathbf{v}^{(N)}(t)\rVert_{L^2}^2 = \langle\mathbf{f}(t), \mathbf{v}^{(N)}(t)\rangle.$$

**第二步（与 $N$ 无关的一致先验估计）**：用 Cauchy–Schwarz 和 Young 不等式把右端吸收掉：

$$\lvert\langle\mathbf{f}, \mathbf{v}^{(N)}\rangle\rvert \le \lVert\mathbf{f}\rVert_{V'}\lVert\mathbf{v}^{(N)}\rVert_V \le \frac{\nu}{2}\lVert\nabla\mathbf{v}^{(N)}\rVert_{L^2}^2 + \frac{1}{2\nu}\lVert\mathbf{f}\rVert_{V'}^2.$$

代入能量恒等式并积分，立刻得到对所有 $t \in [0, T]$ 一致成立（与 $N$ 无关！）的先验界：

$$\sup_{t \in [0, T]} \lVert\mathbf{v}^{(N)}(t)\rVert_{L^2}^2 + \nu\int_0^T \lVert\nabla\mathbf{v}^{(N)}(s)\rVert_{L^2}^2\,\mathrm{d}s \le \lVert\mathbf{v}_0\rVert_{L^2}^2 + \frac{1}{\nu}\int_0^T \lVert\mathbf{f}(s)\rVert_{V'}^2\,\mathrm{d}s \equiv M.$$

首先，这防止了有限维 ODE 发生爆破，从而每个 $\mathbf{v}^{(N)}$ 都全局存在于整个 $[0, T]$ 上；其次，序列 $\{\mathbf{v}^{(N)}\}$ 在 $L^\infty(0, T; H)$ 和 $L^2(0, T; V)$ 中一致有界。

**第三步（时间导数估计与 Aubin–Lions 紧性）**：若只有弱收敛，我们可以轻松把线性项 $\partial_t\mathbf{v}^{(N)}$ 与 $\nu A\mathbf{v}^{(N)}$ 取极限，但二次非线性项 $b(\mathbf{v}^{(N)}, \mathbf{v}^{(N)}, \boldsymbol\varphi)$ 需要把乘积 $v_j^{(N)} v_i^{(N)}$ 传递到极限——弱收敛乘弱收敛一般**不收敛于乘积**！我们需要在 $L^2(0, T; H)$ 中的**强收敛**。

为此，先估计时间导数 $\partial_t\mathbf{v}^{(N)}$ 在对偶空间 $V'$ 中的范数。在三维中，利用插值不等式 $\lVert\mathbf{u}\rVert_{L^3} \le C\lVert\mathbf{u}\rVert_{L^2}^{1/2}\lVert\nabla\mathbf{u}\rVert_{L^2}^{1/2}$ 与 Sobolev 嵌入 $V \hookrightarrow L^6$，对任意 $\mathbf{w} \in V$：

$$\lvert b(\mathbf{v}^{(N)}, \mathbf{v}^{(N)}, \mathbf{w})\rvert = \lvert b(\mathbf{v}^{(N)}, \mathbf{w}, \mathbf{v}^{(N)})\rvert \le \lVert\mathbf{v}^{(N)}\rVert_{L^3}\lVert\nabla\mathbf{w}\rVert_{L^2}\lVert\mathbf{v}^{(N)}\rVert_{L^6} \le C\lVert\mathbf{v}^{(N)}\rVert_{L^2}^{1/2}\lVert\nabla\mathbf{v}^{(N)}\rVert_{L^2}^{3/2}\lVert\mathbf{w}\rVert_V.$$

于是 $\lVert B(\mathbf{v}^{(N)}, \mathbf{v}^{(N)})\rVert_{V'}^{4/3} \le C \lVert\mathbf{v}^{(N)}\rVert_{L^2}^{2/3}\lVert\nabla\mathbf{v}^{(N)}\rVert_{L^2}^2$，在 $[0, T]$ 上积分有界！从而 $\{\partial_t\mathbf{v}^{(N)}\}$ 在 $L^{4/3}(0, T; V')$ 中一致有界（二维中甚至在 $L^2(0, T; V')$ 中一致有界）。

现在请出非线性演化 PDE 的紧性引擎——**Aubin–Lions 紧性引理**：设三个 Banach 空间满足 $X_0 \hookrightarrow\hookrightarrow X \hookrightarrow X_1$（第一个嵌入紧、第二个连续），若序列 $\{u_N\}$ 在 $L^p(0, T; X_0)$ 中一致有界（$1 \lt p \lt \infty$）且 $\{\partial_t u_N\}$ 在 $L^q(0, T; X_1)$ 中一致有界（$1 \lt q \lt \infty$），则 $\{u_N\}$ 在 $L^p(0, T; X)$ 中相对紧（必有**强收敛**子列）。

令 $X_0 = V$、$X = H$、$X_1 = V'$（紧嵌入 $V \hookrightarrow\hookrightarrow H$ 正是第 3.1 节的 Rellich–Kondrachov 推论！），$p = 2, q = 4/3$，立刻抽出子列 $\mathbf{v}^{(N_k)}$ 同时满足：

- $\mathbf{v}^{(N_k)} \rightharpoonup \mathbf{v}$ 于 $L^2(0, T; V)$ 弱收敛，且在 $L^\infty(0, T; H)$ 弱*收敛；
- $\mathbf{v}^{(N_k)} \to \mathbf{v}$ 于 $L^2(0, T; H)$ **强收敛**！

**第四步（取极限）**：把非线性项分部积分写成 $b(\mathbf{v}^{(N_k)}, \mathbf{v}^{(N_k)}, \boldsymbol\varphi) = -b(\mathbf{v}^{(N_k)}, \boldsymbol\varphi, \mathbf{v}^{(N_k)})$，利用强收敛 $\mathbf{v}^{(N_k)} \to \mathbf{v}$ 于 $L^2(0, T; H)$ 即可严丝合缝地将乘积传递到极限 $-b(\mathbf{v}, \boldsymbol\varphi, \mathbf{v}) = b(\mathbf{v}, \mathbf{v}, \boldsymbol\varphi)$！最后对精确能量等式取 $\liminf_{k\to\infty}$ 并应用弱下半连续性，即得全局能量不等式。

这就证明了 **Leray–Hopf 定理**：在 $d = 2$ 和 $d = 3$ 维中，对任意有限能量初值 $\mathbf{v}_0 \in H$，全局弱解**总是存在**的！于是真正悬而未决近百年的谜题并不是"弱解存不存在"，而是：**在三维中，这个 Leray–Hopf 弱解是否唯一？以及从光滑初值出发，它是否永远保持光滑（不爆破）？**

---

## 5. 标度不变性、超临界困境与 2D vs 3D 的本质鸿沟

为什么同样一套方程，二维 Navier–Stokes 早在 1959 年就被 Olga Ladyzhenskaya 彻底解决（全局唯一光滑），而三维却成为千禧年七大难题之一？答案不在繁琐的计算技巧里，而藏在一个小学生都能验算的**标度对称性**中。

### 5.1 Navier–Stokes 方程的精确标度不变性与临界空间

考察无外力不可压缩 Navier–Stokes 方程在全空间 $\mathbb{R}^d \times (0, \infty)$ 上的伸缩变换。设 $(\mathbf{v}, p)$ 是解，对任意正实数 $\lambda \gt 0$，定义重新标度后的速度场与压力场：

$$\mathbf{v}_\lambda(\mathbf{x}, t) = \lambda\,\mathbf{v}(\lambda\mathbf{x}, \lambda^2 t), \qquad p_\lambda(\mathbf{x}, t) = \lambda^2\,p(\lambda\mathbf{x}, \lambda^2 t).$$

逐项求导验算（记 $\mathbf{y} = \lambda\mathbf{x}$，$s = \lambda^2 t$）：

- 时间导数：$\partial_t \mathbf{v}_\lambda(\mathbf{x}, t) = \lambda^3 (\partial_s \mathbf{v})(\mathbf{y}, s)$；
- 对流项：$(\mathbf{v}_\lambda\cdot\nabla_\mathbf{x})\mathbf{v}_\lambda = \lambda\mathbf{v} \cdot (\lambda^2 \nabla_\mathbf{y}\mathbf{v}) = \lambda^3\big((\mathbf{v}\cdot\nabla_\mathbf{y})\mathbf{v}\big)(\mathbf{y}, s)$；
- 压力梯度：$\nabla_\mathbf{x} p_\lambda = \lambda^3 (\nabla_\mathbf{y} p)(\mathbf{y}, s)$；
- 粘性项：$\nu\Delta_\mathbf{x} \mathbf{v}_\lambda = \nu\lambda^3 (\Delta_\mathbf{y} \mathbf{v})(\mathbf{y}, s)$；
- 不可压缩性：$\nabla_\mathbf{x}\cdot\mathbf{v}_\lambda = \lambda^2 (\nabla_\mathbf{y}\cdot\mathbf{v}) = 0$。

方程的每一项都齐次地乘上 $\lambda^3$！因此 $(\mathbf{v}_\lambda, p_\lambda)$ 是**精确的新解**，其初值为 $\mathbf{v}_{\lambda,0}(\mathbf{x}) = \lambda\mathbf{v}_0(\lambda\mathbf{x})$。直观上，把 $\lambda \to +\infty$ 看作"把空间放大 $\lambda$ 倍、把时间放慢 $\lambda^2$ 倍（抛物标度），同时速度放大 $\lambda$ 倍"，此时局部雷诺数 $\mathrm{Re}_\ell \sim \frac{U\ell}{\nu} = \frac{(\lambda U)(\lambda^{-1}\ell)}{\nu}$ 保持绝对不变！

现在测试各类函数空间范数在这一精确对称变换下的伸缩指数。作变量替换 $\mathbf{y} = \lambda\mathbf{x}$（$\mathrm{d}\mathbf{x} = \lambda^{-d}\mathrm{d}\mathbf{y}$）与 $s = \lambda^2 t$（$\mathrm{d}t = \lambda^{-2}\mathrm{d}s$）：

**1. 动能范数（$L^\infty_t L^2_x$）**：

$$\lVert\mathbf{v}_\lambda(0)\rVert_{L^2(\mathbb{R}^d)} = \left(\int_{\mathbb{R}^d} \lambda^2 \lvert\mathbf{v}_0(\lambda\mathbf{x})\rvert^2\,\mathrm{d}\mathbf{x}\right)^{1/2} = \lambda^{1 - d/2}\,\lVert\mathbf{v}_0\rVert_{L^2(\mathbb{R}^d)}.$$

**2. 耗散范数（$L^2_t \dot{H}^1_x$）**：

$$\lVert\nabla\mathbf{v}_\lambda\rVert_{L^2_t L^2_x} = \left(\int_0^\infty \int_{\mathbb{R}^d} \lambda^4 \lvert\nabla_\mathbf{y}\mathbf{v}(\mathbf{y}, s)\rvert^2\,\lambda^{-d}\lambda^{-2}\,\mathrm{d}\mathbf{y}\,\mathrm{d}s\right)^{1/2} = \lambda^{1 - d/2}\,\lVert\nabla\mathbf{v}\rVert_{L^2_t L^2_x}.$$

**3. 一般混合时空范数（$L^p_t L^q_x$）**：

$$\lVert\mathbf{v}_\lambda\rVert_{L^p_t L^q_x} = \lambda^{1 - \frac{2}{p} - \frac{d}{q}}\,\lVert\mathbf{v}\rVert_{L^p_t L^q_x}.$$

**4. 齐次 Sobolev 范数（$\dot{H}^s(\mathbb{R}^d)$）**：$\nabla^s \mathbf{v}_\lambda$ 带来额外因子 $\lambda^s$，故

$$\lVert\mathbf{v}_\lambda(0)\rVert_{\dot{H}^s(\mathbb{R}^d)} = \lambda^{1 + s - d/2}\,\lVert\mathbf{v}_0\rVert_{\dot{H}^s(\mathbb{R}^d)}.$$

由此建立非线性 PDE 的**临界性分类**（关注小尺度放大极限 $\lambda \to +\infty$）：

- **次临界（subcritical）**：标度指数 $\gt 0$。当解试图在极小尺度 $\ell = \lambda^{-1} \to 0$ 集中爆破时，该范数必须趋于 $+\infty$；因此**只要该范数有界，小尺度奇点就绝对不可能发生**！
- **临界（critical）**：标度指数 $= 0$。范数在缩放下保持严格不变；典型的临界空间包括 $L^\infty_t L^d_x$、$L^\infty_t \dot{H}^{d/2 - 1}_x$ 以及满足 $\frac{2}{p} + \frac{d}{q} = 1$ 的 $L^p_t L^q_x$ 空间。临界先验界处于胜负边界，通常足以通过精细分析（或小初值）锁死正则性。
- **超临界（supercritical）**：标度指数 $\lt 0$。当解浓缩到极小尺度 $\lambda \to +\infty$ 时，该范数反而趋于 $0$！因此**无论该范数的全局上界有多小，它都对小尺度爆破完全失明**！

下表把二维与三维的标度行为并排对比，鸿沟一目了然：

| 范数 / 物理量 | 一般 $d$ 维标度因子 | $d = 2$ 状态 | $d = 3$ 状态 | 是否受能量不等式先验控制 |
| :--- | :--- | :--- | :--- | :--- |
| 动能 $\lVert\mathbf{v}\rVert_{L^\infty_t L^2_x}$ | $\lambda^{1 - d/2}$ | $\lambda^0$（**临界**） | $\lambda^{-1/2}$（**超临界**） | 是 |
| 耗散 $\lVert\nabla\mathbf{v}\rVert_{L^2_t L^2_x}$ | $\lambda^{1 - d/2}$ | $\lambda^0$（**临界**） | $\lambda^{-1/2}$（**超临界**） | 是 |
| 拟能 $\lVert\nabla\mathbf{v}\rVert_{L^\infty_t L^2_x}$ | $\lambda^{2 - d/2}$ | $\lambda^{+1}$（**次临界**） | $\lambda^{+1/2}$（**次临界**） | 否（仅 $2D$ 可由能量导出） |
| 临界 Lebesgue $\lVert\mathbf{v}\rVert_{L^\infty_t L^d_x}$ | $\lambda^0$ | $L^\infty_t L^2_x$（即动能！） | $L^\infty_t L^3_x$ | $2D$ 是 / $3D$ 否 |
| 临界 Sobolev $\lVert\mathbf{v}\rVert_{L^\infty_t \dot{H}^{d/2-1}_x}$ | $\lambda^0$ | $L^\infty_t L^2_x$（即动能！） | $L^\infty_t \dot{H}^{1/2}_x$ | $2D$ 是 / $3D$ 否 |

### 5.2 二维能量临界：Ladyzhenskaya 不等式与全局光滑唯一性

在 $d = 2$ 维中，动能与耗散范数正好踩在**临界线**（$\lambda^0$）上！这使能量不等式足以彻底掌控非线性对流项。核心分析工具是 1959 年 Olga Ladyzhenskaya 证明的二维插值不等式：

> **引理（二维 Ladyzhenskaya 不等式）**：对任意 $u \in H_0^1(\Omega)$（$\Omega \subset \mathbb{R}^2$），存在与区域无关的常数（实则可取 $C = \sqrt{2}$）使得
>
> $$\lVert u\rVert_{L^4(\Omega)}^2 \le \sqrt{2}\,\lVert u\rVert_{L^2(\Omega)}\,\lVert\nabla u\rVert_{L^2(\Omega)}.$$

**证明**：将 $u \in C_c^\infty(\Omega)$ 零延拓到全平面 $\mathbb{R}^2$。对任意 $(x_1, x_2) \in \mathbb{R}^2$，由微积分基本定理：

$$u(x_1, x_2)^2 = \int_{-\infty}^{x_1} \partial_1\big(u(y_1, x_2)^2\big)\,\mathrm{d}y_1 = 2\int_{-\infty}^{x_1} u(y_1, x_2)\,\partial_1 u(y_1, x_2)\,\mathrm{d}y_1 \le 2\int_{\mathbb{R}} \lvert u(y_1, x_2)\rvert\,\lvert\partial_1 u(y_1, x_2)\rvert\,\mathrm{d}y_1.$$

同理沿 $x_2$ 方向积分有 $u(x_1, x_2)^2 \le 2\int_{\mathbb{R}} \lvert u(x_1, y_2)\rvert\,\lvert\partial_2 u(x_1, y_2)\rvert\,\mathrm{d}y_2$。把两式相乘并在 $\mathbb{R}^2$ 上积分，注意到左边乘积的右端两因子分别只依赖 $x_2$ 和 $x_1$，用 Fubini 定理拆开再用 Cauchy–Schwarz：

$$\int_{\mathbb{R}^2} u^4\,\mathrm{d}x_1\mathrm{d}x_2 \le 4\left(\int_{\mathbb{R}^2} \lvert u\rvert\,\lvert\partial_1 u\rvert\,\mathrm{d}y_1\mathrm{d}x_2\right)\left(\int_{\mathbb{R}^2} \lvert u\rvert\,\lvert\partial_2 u\rvert\,\mathrm{d}x_1\mathrm{d}y_2\right) \le 4\,\lVert u\rVert_{L^2}^2\,\lVert\partial_1 u\rVert_{L^2}\,\lVert\partial_2 u\rVert_{L^2}.$$

利用初等不等式 $2\lVert\partial_1 u\rVert_{L^2}\lVert\partial_2 u\rVert_{L^2} \le \lVert\partial_1 u\rVert_{L^2}^2 + \lVert\partial_2 u\rVert_{L^2}^2 = \lVert\nabla u\rVert_{L^2}^2$，开平方即得 $\lVert u\rVert_{L^4}^2 \le \sqrt{2}\,\lVert u\rVert_{L^2}\lVert\nabla u\rVert_{L^2}$！证毕。

这个仅需 5 行证明的不等式，在二维中连破两关：

**第一关（2D Leray–Hopf 弱解的唯一性）**：设 $\mathbf{v}_1, \mathbf{v}_2$ 是同初值同外力的两个二维弱解，令差 $\mathbf{w} = \mathbf{v}_1 - \mathbf{v}_2$。相减后与 $\mathbf{w}$ 作内积，利用 $b(\mathbf{v}_2, \mathbf{w}, \mathbf{w}) = 0$，得

$$\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert\mathbf{w}\rVert_{L^2}^2 + \nu\lVert\nabla\mathbf{w}\rVert_{L^2}^2 = -b(\mathbf{w}, \mathbf{v}_1, \mathbf{w}) \le \lVert\mathbf{w}\rVert_{L^4}^2 \lVert\nabla\mathbf{v}_1\rVert_{L^2} \le \sqrt{2}\,\lVert\mathbf{w}\rVert_{L^2}\lVert\nabla\mathbf{w}\rVert_{L^2}\lVert\nabla\mathbf{v}_1\rVert_{L^2}.$$

用 Young 不等式把 $\lVert\nabla\mathbf{w}\rVert_{L^2}$ 吸收到左端：

$$\frac{\mathrm{d}}{\mathrm{d}t}\lVert\mathbf{w}\rVert_{L^2}^2 + \nu\lVert\nabla\mathbf{w}\rVert_{L^2}^2 \le \frac{2}{\nu}\lVert\nabla\mathbf{v}_1(t)\rVert_{L^2}^2\,\lVert\mathbf{w}(t)\rVert_{L^2}^2.$$

关键在于：能量不等式已保证系数 $t \mapsto \lVert\nabla\mathbf{v}_1(t)\rVert_{L^2}^2$ 属于 $L^1(0, T)$！由 Grönwall 引理，结合 $\mathbf{w}(0) = \mathbf{0}$，立得 $\lVert\mathbf{w}(t)\rVert_{L^2} \equiv 0$，唯一性完胜！

**第二关（2D 全局 $H^1$ 拟能正则性）**：为控制高阶导数，把二维 Navier–Stokes 方程（先设 $\mathbf{f} = \mathbf{0}$）与 $A\mathbf{v}$ 作 $H$-内积，利用 $\langle\partial_t\mathbf{v}, A\mathbf{v}\rangle_H = \frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert\nabla\mathbf{v}\rVert_{L^2}^2$，得**拟能演化方程**：

$$\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert\nabla\mathbf{v}\rVert_{L^2}^2 + \nu\lVert A\mathbf{v}\rVert_{L^2}^2 = -b(\mathbf{v}, \mathbf{v}, A\mathbf{v}).$$

在周期环面 $\mathbb{T}^2$ 或全平面 $\mathbb{R}^2$ 上，会发生一个二维独有的奇迹——**$b(\mathbf{v}, \mathbf{v}, A\mathbf{v}) = b(\mathbf{v}, \mathbf{v}, -\Delta\mathbf{v}) = 0$ 恒等成立**！从物理上看，这是因为二维标量涡量 $\omega = \partial_1 v_2 - \partial_2 v_1$ 满足纯平流-扩散方程

$$\partial_t\omega + (\mathbf{v}\cdot\nabla)\omega = \nu\Delta\omega$$

（没有任何涡旋拉伸项！），乘 $\omega$ 积分且利用 $\lVert\omega\rVert_{L^2} = \lVert\nabla\mathbf{v}\rVert_{L^2}$ 立刻说明二维拟能（enstrophy）$\frac{1}{2}\lVert\nabla\mathbf{v}\rVert_{L^2}^2$ 严格单调递减！（详见自检问题第 5 题的完整推导。）

即使在有界无滑移区域 $\Omega \subset \mathbb{R}^2$ 上（因第 3.5 节指出 $A \ne -\Delta$，故 $b(\mathbf{v}, \mathbf{v}, A\mathbf{v})$ 不再恒为零），二维 Ladyzhenskaya 不等式与 $H^2$ 估计 $\lVert\mathbf{v}\rVert_{H^2} \le C\lVert A\mathbf{v}\rVert_{L^2}$ 依然能轻松封口：

$$\lvert b(\mathbf{v}, \mathbf{v}, A\mathbf{v})\rvert \le \lVert\mathbf{v}\rVert_{L^4}\lVert\nabla\mathbf{v}\rVert_{L^4}\lVert A\mathbf{v}\rVert_{L^2} \le C\lVert\mathbf{v}\rVert_{L^2}^{1/2}\lVert\nabla\mathbf{v}\rVert_{L^2}\lVert A\mathbf{v}\rVert_{L^2}^{3/2}.$$

对乘积使用指数为 $(4, 4/3)$ 的 Young 不等式 $xy \le \frac{1}{4}\varepsilon^{-3}x^4 + \frac{3}{4}\varepsilon y^{4/3}$：

$$\lvert b(\mathbf{v}, \mathbf{v}, A\mathbf{v})\rvert \le \frac{\nu}{2}\lVert A\mathbf{v}\rVert_{L^2}^2 + \frac{C'}{\nu^3}\lVert\mathbf{v}\rVert_{L^2}^2 \lVert\nabla\mathbf{v}\rVert_{L^2}^4.$$

从而拟能 $y(t) \equiv \lVert\nabla\mathbf{v}(t)\rVert_{L^2}^2$ 满足

$$\frac{\mathrm{d}}{\mathrm{d}t} y(t) + \nu\lVert A\mathbf{v}(t)\rVert_{L^2}^2 \le \Big(\underbrace{\frac{2C'}{\nu^3}\lVert\mathbf{v}(t)\rVert_{L^2}^2 \lVert\nabla\mathbf{v}(t)\rVert_{L^2}^2}_{\in\, L^1(0, T)\text{（由能量不等式！）}}\Big)\, y(t).$$

又是标准的 Grönwall 闭合！于是 $\sup_{t\in[0,T]}\lVert\nabla\mathbf{v}(t)\rVert_{L^2} \lt \infty$ 对所有 $T \gt 0$ 成立，进而通过标准抛物靴带提升（bootstrap）得到二维解在所有时刻 $t \gt 0$ 都是 $C^\infty$ 光滑的。

### 5.3 三维能量超临界与三维拟能的六次方壁垒

现在把同样的逻辑搬到 $d = 3$ 维，灾难立刻降临。

**物理图像：为什么能量守恒拦不住三维爆破？** 设想一个特征尺度为 $\ell \ll 1$ 的局部小涡，为了保持局部雷诺数 $u_\ell \ell/\nu \sim 1$（即非线性对流与粘性耗散势均力敌，刚好维持自持伸缩），它的特征速度必须放大为 $u_\ell \sim \nu/\ell$。但这个小涡占据的体积仅为 $\ell^3$，于是它所携带的总动能只有

$$E_\ell \sim u_\ell^2 \cdot \ell^3 \sim \nu^2 \ell \xrightarrow{\ell \to 0} 0!$$

（这正是表中 $\lVert\mathbf{v}_\lambda(0)\rVert_{L^2}^2 = \lambda^{-1}\lVert\mathbf{v}_0\rVert_{L^2}^2 \to 0$ 的直觉版本！）也就是说，在三维空间里，流场完全可以把局部速度推向无穷大（$u_\ell \sim \ell^{-1} \to \infty$）、把局部涡量推向更恐怖的无穷大（$\omega_\ell \sim \ell^{-2} \to \infty$），而它消耗的总动能却随 $\ell \to 0$ 趋近于零！所以，哪怕你手握无比精确的全局能量上界 $\frac{1}{2}\lVert\mathbf{v}(t)\rVert_{L^2}^2 \le E_0$，它也根本看不见小尺度奇点的滋生——这就是**能量超临界困境**。

**定量推导：三维拟能的 $\lVert\nabla\mathbf{v}\rVert_{L^2}^6$ 微分不等式**。让我们硬算一遍三维拟能方程 $\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert\nabla\mathbf{v}\rVert_{L^2}^2 + \nu\lVert A\mathbf{v}\rVert_{L^2}^2 = -b(\mathbf{v}, \mathbf{v}, A\mathbf{v})$（设 $\mathbf{f} = \mathbf{0}$）。首先，三维中不再有 $b(\mathbf{v}, \mathbf{v}, A\mathbf{v}) = 0$，因为三维涡量 $\boldsymbol\omega = \nabla\times\mathbf{v}$ 满足带**涡旋拉伸项**（vortex stretching）的方程

$$\partial_t\boldsymbol\omega + (\mathbf{v}\cdot\nabla)\boldsymbol\omega = (\boldsymbol\omega\cdot\nabla)\mathbf{v} + \nu\Delta\boldsymbol\omega,$$

右端 $(\boldsymbol\omega\cdot\nabla)\mathbf{v}$ 当涡管被沿轴向拉长变细时，按角动量守恒把涡量剧烈放大（花样滑冰收臂加速的流体版！），正对应于拟能的潜在增长。

其次，尝试用三维 Sobolev 嵌入与插值去硬估 $\lvert b(\mathbf{v}, \mathbf{v}, A\mathbf{v})\rvert$。在三维区域上，有 Agmon 不等式 $\lVert\mathbf{v}\rVert_{L^\infty} \le C\lVert\nabla\mathbf{v}\rVert_{L^2}^{1/2}\lVert A\mathbf{v}\rVert_{L^2}^{1/2}$（等价地，也可以用 Hölder + $H^1 \hookrightarrow L^6$ 与 $\lVert\nabla\mathbf{v}\rVert_{L^3} \le C\lVert\nabla\mathbf{v}\rVert_{L^2}^{1/2}\lVert A\mathbf{v}\rVert_{L^2}^{1/2}$ 得到完全相同的幂次）：

$$\lvert b(\mathbf{v}, \mathbf{v}, A\mathbf{v})\rvert \le \lVert\mathbf{v}\rVert_{L^\infty}\lVert\nabla\mathbf{v}\rVert_{L^2}\lVert A\mathbf{v}\rVert_{L^2} \le C\,\lVert\nabla\mathbf{v}\rVert_{L^2}^{3/2}\,\lVert A\mathbf{v}\rVert_{L^2}^{3/2}.$$

对比二维的估计 $\lVert\mathbf{v}\rVert_{L^2}^{1/2}\lVert\nabla\mathbf{v}\rVert_{L^2}\lVert A\mathbf{v}\rVert_{L^2}^{3/2}$：三维里**整整丢掉了有界的 $\lVert\mathbf{v}\rVert_{L^2}^{1/2}$**，换成了多出半次幂的 $\lVert\nabla\mathbf{v}\rVert_{L^2}^{1/2}$！再用 $(4, 4/3)$ 的 Young 不等式把 $\lVert A\mathbf{v}\rVert_{L^2}^{3/2}$ 吸收到左端粘性项：

$$\lvert b(\mathbf{v}, \mathbf{v}, A\mathbf{v})\rvert \le \frac{\nu}{2}\lVert A\mathbf{v}\rVert_{L^2}^2 + \frac{C'}{\nu^3}\lVert\nabla\mathbf{v}\rVert_{L^2}^6.$$

代入拟能方程，便得到著名的**三维拟能微分不等式**：

$$\frac{\mathrm{d}}{\mathrm{d}t}\lVert\nabla\mathbf{v}\rVert_{L^2}^2 + \nu\lVert A\mathbf{v}\rVert_{L^2}^2 \le \frac{2C'}{\nu^3}\lVert\nabla\mathbf{v}\rVert_{L^2}^6.$$

记 $y(t) = \lVert\nabla\mathbf{v}(t)\rVert_{L^2}^2$ 与 $K = 2C'/\nu^3$，忽略左端正项后得到超线性比较 ODE $\dot{y} \le K y^3$。分离变量 $-\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}(y^{-2}) \le K$ 并积分，解得

$$y(t) \le \frac{y(0)}{\sqrt{1 - 2 K\, y(0)^2\, t}}.$$

这短短一条不等式立刻给出了三维 Navier–Stokes 最经典的两个肯定结果，以及那个最痛的局限：

**1. 局部强解存在性**：对**任意**初值 $\mathbf{v}_0 \in V$，至少在有限时间区间 $[0, T^*)$（其中 $T^* = \frac{\nu^3}{4C'\lVert\nabla\mathbf{v}_0\rVert_{L^2}^4}$）内，拟能保持有界，从而存在唯一光滑强解！

**2. 小初值全局正则性**：若把左端忽略掉的耗散项 $\nu\lVert A\mathbf{v}\rVert_{L^2}^2$ 留下来，在有界区域上由 Stokes 算子的第一特征值有 $\lVert A\mathbf{v}\rVert_{L^2}^2 \ge \mu_1 \lVert\nabla\mathbf{v}\rVert_{L^2}^2 = \mu_1 y$，故

$$\dot{y} \le \left(-\nu\mu_1 + \frac{2C'}{\nu^3} y^2\right) y.$$

一旦初值满足小性条件 $\lVert\nabla\mathbf{v}_0\rVert_{L^2}^2 = y(0) \lt \sqrt{\frac{\mu_1}{2C'}}\,\nu^2$（物理上即雷诺数足够小，处于层流区），右端括号在 $t = 0$ 处严格为负，于是 $y(t)$ 单调衰减至 $0$，解**对所有时间 $t \in [0, \infty)$ 全局光滑存在**！

**3. 大初值的僵局**：当初始雷诺数大到 $\lVert\nabla\mathbf{v}_0\rVert_{L^2} \gg \nu$ 时，系数 $y(t)^2 = \lVert\nabla\mathbf{v}(t)\rVert_{L^2}^4$ 不再属于 $L^1(0, T)$（能量不等式只管到 $\lVert\nabla\mathbf{v}\rVert_{L^2}^2 \in L^1_t$，差了一个平方！），Grönwall 引理彻底失灵，比较 ODE 在有限时间 $T^* \sim \nu^3/\lVert\nabla\mathbf{v}_0\rVert_{L^2}^4$ 爆破。这正是三维大雷诺数流体让数学家苦战近一个世纪的根本原因。

---

## 6. 正则性判据、原千禧年问题与 2026 年前沿格局

既然单靠能量不等式封不住三维拟能的口子，数学家们自然发问："除了能量之外，还需要补充多强的一点额外信息，就能彻底排除有限时间爆破？如果奇点真会发生，它在四维时空里最多能占多大地方？"由此诞生了三维 Navier–Stokes 理论的三座丰碑。

### 6.1 Ladyzhenskaya–Prodi–Serrin（LPS）临界正则性判据

回到第 5.1 节的临界关系 $\frac{2}{p} + \frac{3}{q} = 1$。我们刚才看到，三维拟能差的是把 $\lVert\mathbf{v}\rVert_{L^\infty}$ 换成某种受控范数。

> **定理（Ladyzhenskaya–Prodi–Serrin 判据，1959–1967；端点由 Escauriaza–Seregin–Šverák 2003 完成）**：设 $\mathbf{v}$ 是三维 Navier–Stokes 方程在 $[0, T]$ 上的 Leray–Hopf 弱解（初值光滑）。如果存在指数对 $(p, q)$ 满足
>
> $$\mathbf{v} \in L^p\big(0, T; L^q(\Omega)\big), \qquad \frac{2}{p} + \frac{3}{q} \le 1, \qquad 3 \le q \le \infty,$$
>
> 则 $\mathbf{v}$ 在 $(0, T]$ 上是**光滑且唯一**的（不存在爆破）。

**非端点情况（$3 \lt q \le \infty$）的证明核心**：只需把第 5.3 节里的 $\lVert\mathbf{v}\rVert_{L^\infty}$ 换成 $\lVert\mathbf{v}\rVert_{L^q}$！对三线性项应用指数满足 $\frac{1}{q} + \frac{1}{r} + \frac{1}{2} = 1$（即 $\frac{1}{r} = \frac{1}{2} - \frac{1}{q}$）的三项 Hölder 不等式：

$$\lvert b(\mathbf{v}, \mathbf{v}, A\mathbf{v})\rvert \le \lVert\mathbf{v}\rVert_{L^q}\,\lVert\nabla\mathbf{v}\rVert_{L^r}\,\lVert A\mathbf{v}\rVert_{L^2}.$$

因为 $q \gt 3$，有 $2 \lt r \lt 6$，由三维 Gagliardo–Nirenberg 插值（记 $\theta = \frac{3}{q} \in (0, 1)$）得 $\lVert\nabla\mathbf{v}\rVert_{L^r} \le C\,\lVert\nabla\mathbf{v}\rVert_{L^2}^{1-\theta}\lVert A\mathbf{v}\rVert_{L^2}^{\theta}$，代入后得到

$$\lvert b(\mathbf{v}, \mathbf{v}, A\mathbf{v})\rvert \le C\,\lVert\mathbf{v}\rVert_{L^q}\,\lVert\nabla\mathbf{v}\rVert_{L^2}^{1-\theta}\,\lVert A\mathbf{v}\rVert_{L^2}^{1+\theta}.$$

由于 $1 + \theta \lt 2$，应用共轭指数为 $\left(\frac{2}{1-\theta}, \frac{2}{1+\theta}\right)$ 的 Young 不等式吸收 $\lVert A\mathbf{v}\rVert_{L^2}^{1+\theta}$：

$$\lvert b(\mathbf{v}, \mathbf{v}, A\mathbf{v})\rvert \le \frac{\nu}{2}\lVert A\mathbf{v}\rVert_{L^2}^2 + C_\nu\,\lVert\mathbf{v}\rVert_{L^q}^{\frac{2}{1-\theta}}\,\lVert\nabla\mathbf{v}\rVert_{L^2}^2.$$

神奇之处立刻浮现！指数 $\frac{2}{1-\theta} = \frac{2}{1 - 3/q}$ 恰好等于临界时间指数 $p$（因为 $\frac{2}{p} + \frac{3}{q} = 1 \iff p = \frac{2}{1-3/q}$）！于是拟能满足线性 Grönwall 不等式 $\dot{y} \le C_\nu \lVert\mathbf{v}\rVert_{L^q}^p\,y$，而 $\mathbf{v} \in L^p_t L^q_x$ 正保证系数属于 $L^1(0, T)$！

**端点 $L^\infty(0, T; L^3)$ 的硬核突破**：当 $q = 3$ 时 $\theta = 1$、$1 + \theta = 2$，Young 不等式把系数卡死在常数，上述能量闭合失效。直到 2003 年，Escauriaza、Seregin 与 Šverák 才借助**抛物方程后向唯一性**（backward uniqueness）与吹胀（blow-up）分析攻克了这一临界端点：若三维解在时刻 $T$ 发生爆破，则必有 $\limsup_{t \to T^-} \lVert\mathbf{v}(t)\rVert_{L^3} = +\infty$！

### 6.2 Beale–Kato–Majda（BKM）涡量判据

如果说 LPS 判据盯住的是速度场，那么 1984 年 Beale、Kato 与 Majda 证明的判据则直指物理核心——**涡量** $\boldsymbol\omega = \nabla\times\mathbf{v}$：

> **定理（Beale–Kato–Majda 判据，1984）**：对三维无粘 Euler 方程（$\nu = 0$）以及三维粘性 Navier–Stokes 方程（$\nu \gt 0$）在 $\mathbb{R}^3$ 或 $\mathbb{T}^3$ 上的光滑解 $\mathbf{v} \in C([0, T); H^s)$（$s \ge 3$），解可以光滑延拓过时刻 $T$ 的充要条件是
>
> $$\int_0^T \lVert\boldsymbol\omega(t)\rVert_{L^\infty}\,\mathrm{d}t \lt \infty.$$

**核心机制**：高阶能量估计直接给出 $\frac{\mathrm{d}}{\mathrm{d}t}\lVert\mathbf{v}\rVert_{H^s}^2 \le C\lVert\nabla\mathbf{v}\rVert_{L^\infty}\lVert\mathbf{v}\rVert_{H^s}^2$，可见真正驱动爆破的因子是 $\lVert\nabla\mathbf{v}\rVert_{L^\infty}$。虽然从 $\boldsymbol\omega = \nabla\times\mathbf{v}$ 反求速度梯度 $\nabla\mathbf{v}$ 的 Biot–Savart 奇异积分算子在 $L^\infty$ 上无界，但它只差一个**对数因子**（Beale–Kato–Majda 对数 Sobolev 不等式）：

$$\lVert\nabla\mathbf{v}\rVert_{L^\infty} \le C\Big(1 + \lVert\boldsymbol\omega\rVert_{L^\infty}\big(1 + \log^+\lVert\mathbf{v}\rVert_{H^s}\big) + \lVert\boldsymbol\omega\rVert_{L^2}\Big).$$

代入高阶能量不等式并令 $Z(t) = \log(e + \lVert\mathbf{v}(t)\rVert_{H^s}^2)$，得到 $\dot{Z} \le C(1 + \lVert\boldsymbol\omega\rVert_{L^\infty}) Z$，由双重指数形式的 Grönwall 引理立刻封闭！物理上，BKM 判据宣判了一件事：**三维不可压缩流体若要爆破，涡量最大值必须在爆破时刻以至少 $(T - t)^{-1}$ 的速率冲向无穷大**——没有剧烈的涡旋拉伸，就没有奇点。

### 6.3 Caffarelli–Kohn–Nirenberg（CKN）部分正则性定理

如果三维弱解真的出现奇点，奇点集合能有多大？1982 年 Luis Caffarelli、Robert Kohn 与 Louis Nirenberg 建立了迄今为止最强的无条件正则性结果：

> **定理（Caffarelli–Kohn–Nirenberg 部分正则性定理，1982）**：设 $\mathbf{v}$ 是三维 Navier–Stokes 方程的**适当弱解**（suitable weak solution，即额外满足局部化能量不等式的 Leray–Hopf 弱解；对任意 $\mathbf{v}_0 \in H$ 总存在）。记奇异集 $\mathcal{S} \subset \Omega \times (0, T)$ 为所有使 $\mathbf{v}$ 在其任何时空邻域内都无界的时空点 $(x, t)$ 组成的闭集。则 $\mathcal{S}$ 的**一维抛物 Hausdorff 测度为零**：
>
> $$\mathcal{P}^1(\mathcal{S}) = 0.$$

（所谓 $k$ 维抛物 Hausdorff 测度 $\mathcal{P}^k$，是指用满足抛物标度的时空圆柱 $Q_r(x, t) = B_r(x) \times (t - r^2, t]$ 覆盖集合，并以半径的 $k$ 次幂 $\sum r_j^k$ 定义的测度。）

这条定理的几何威力惊人：在四维时空里，一条光滑的一维轨迹（哪怕只是一个孤立奇点在空间中持续移动了一小段时间！）具有正的一维抛物测度（甚至按抛物标度，时间轴本身就占 2 维！）。$\mathcal{P}^1(\mathcal{S}) = 0$ 意味着：**三维 Navier–Stokes 的奇点（即便存在）也绝不可能连成一条持续存在的时空曲线**；它们最多只能是极其稀疏、转瞬即逝的时空尘埃（其抛物 Hausdorff 维数不超过 $1$）。

### 6.4 原千禧年问题与 2026 年前沿格局：为什么转向 John Baez 的 Post-Millennium Problem 5

2000 年，Clay 数学研究所（由 Charles Fefferman 执笔）正式将三维 Navier–Stokes 正则性列为七大千禧年大奖难题之一：给定全空间 $\mathbb{R}^3$ 或环面 $\mathbb{T}^3$ 上光滑无散（且在 $\mathbb{R}^3$ 上急降）的初值 $\mathbf{v}_0$ 与光滑外力 $\mathbf{f}$（或无外力 $\mathbf{f} = \mathbf{0}$），证明**以下两者之一**：

- **（A）全局光滑性**：对所有这类光滑初值，光滑解永远存在于 $[0, \infty)$；
- **（B）有限时间爆破**：存在某个光滑初值（或外力），使得解在有限时间内丧失光滑性。

长达二十余年里，大多数研究者已越来越倾向于相信（B）在某种构造性意义下可能为真——Terence Tao 在 2016 年甚至为保留能量恒等式与标度律的"平均化 Navier–Stokes 方程"构造出了精确的有限时间爆破机器（通过自相似级联把能量一步步泵进越来越小的尺度）。

**2026 年的前沿剧变（附审慎说明）**：进入 2026 年秋，三维 Navier–Stokes 爆破研究迎来了历史性震荡：

- **2026 年 9 月**，OpenAI 发布了针对**带光滑外力驱动的三维 Navier–Stokes 方程**的有限时间爆破构造，且该证明已经过 **Lean 4 形式化验证**（从而在严格逻辑意义上确立了光滑外力版本下存在有限时间爆破）；
- **2026 年 11 月**，Tristan Buckmaster 与 Levent Alpöge 发表预印本，宣称构造出了**无外力（$\mathbf{f} = \mathbf{0}$）三维 Navier–Stokes 方程**从光滑初值出发的有限时间爆破解——必须以审慎的学术态度指出，这一无外力爆破声明目前**仍处于数学界同行评议与独立核验阶段**，尚未像形式化证明那样尘埃落定。

然而，即便最坏情况的爆破被完全确认，一个更深刻、也更贴近真实物理的问题马上浮出水面：那些能够触发爆破的初值与外力，必然是经过精密微调、高度非典型的"对抗性样本"（就像把一根铅笔精确竖立在针尖上，在相空间里只占测度为零的角落）。现实世界中的大气、海洋与管道水流，从未按对抗性剧本初始化。

这正是 **John Baez 在 Post-Millennium Problem 5** 中重新锚定问题核心的深刻洞见！回到第 3.5 节提到的设定——把流体放进带无滑移边界的三维立方体 $[0, L]^3$，用 Stokes 算子的前 $N$ 个特征函数 $\{\mathbf{w}_1, \dots, \mathbf{w}_N\}$ 构造独立高斯随机的"典型"初值 $\mathbf{v}_0$ 与外力 $\mathbf{f}$——Baez 将后千禧时代的流体数学聚焦到两个更本质的挑战：

**1. 典型（概率为 $1$）全局正则性**：在有限维高斯系综意义下，是否以**概率 $1$**（几乎必然地）不会发生有限时间爆破，解对所有 $t \gt 0$ 保持光滑？

**2. 湍流第零定律（反常耗散）**：当粘性 $\nu \to 0^+$（即雷诺数 $\mathrm{Re} \to \infty$）时，时间平均能量耗散率 $\varepsilon(\nu) = \nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle$ 是否不会趋于零，而是保持严格正的下极限 $\liminf_{\nu \to 0^+} \varepsilon(\nu) \gt 0$？

为了理解第二个问题为何既违背热方程直觉、又是整个湍流物理的基石，我们将在下一章[第 7 章：湍流的数学理论：Kolmogorov 标度律、反常耗散与 Onsager 猜想](./07-turbulence-kolmogorov-anomalous-dissipation.md)中，从能量耗散率出发，步入 Kolmogorov 1941 理论、结构函数与 Onsager $1/3$ 阈值的世界。

---

## 小结

- **热方程（线性基准）**：全空间热核 $G_\nu(x,t) = (4\pi\nu t)^{-d/2}e^{-\lvert x\rvert^2/(4\nu t)}$ 与有界区域特征展开 $u(x,t) = \sum c_k e^{-\nu\lambda_k t} e_k(x)$ 保证瞬时 $C^\infty$ 平滑与 Poincaré 指数衰减 $\lVert u(t)\rVert_{L^2} \le e^{-\nu\lambda_1 t}\lVert u_0\rVert_{L^2}$。
- **Helmholtz–Leray 分解与 Stokes 算子**：$L^2(\Omega)^d = H \oplus \nabla H^1(\Omega)$ 定义了正交 Leray 投影 $\mathbb{P}$（Fourier 空间为 $\delta_{jl} - k_j k_l/\lvert\mathbf{k}\rvert^2$），将作为瞬时非局部 Lagrange 乘子的压力梯度消去；Stokes 算子 $A = -\mathbb{P}\Delta$（有界无滑移区域上 $A \ne -\Delta$，而 $\mathbb{T}^3$ 上 $\mathbb{P}$ 与 $\Delta$ 可交换）由 Rellich–Kondrachov 紧嵌入拥有紧自伴正定逆 $A^{-1}$，从而给出无散无滑移标准正交特征基 $\{\mathbf{w}_k\}$。
- **三线性反对称性与 Leray–Hopf 弱解**：无散与边界条件给出 $b(\mathbf{u}, \mathbf{v}, \mathbf{w}) = -b(\mathbf{u}, \mathbf{w}, \mathbf{v})$ 和 $b(\mathbf{u}, \mathbf{v}, \mathbf{v}) = 0$，保证对流项严格守恒总动能；基于 Stokes 特征基的 Faedo–Galerkin 逼近配合 Aubin–Lions 紧性证明了任意维度 $d=2,3$ 下 Leray–Hopf 弱解的全局存在性，但弱下半连续性使能量等式退化为能量不等式。
- **标度临界性与 2D vs 3D 鸿沟**：在精确对称 $\mathbf{v}_\lambda(\mathbf{x}, t) = \lambda\mathbf{v}(\lambda\mathbf{x}, \lambda^2 t)$ 下，动能与耗散按 $\lambda^{1-d/2}$ 缩放——$d=2$ 恰好能量临界，配合二维 Ladyzhenskaya 不等式彻底封闭唯一性与全局拟能光滑性；$d=3$ 则是能量超临界（$\lambda^{-1/2}$），小涡能耗随 $\ell \to 0$ 趋零，三维拟能不等式 $\dot{y} \le C_\nu y^3$ 只能保证局部强解或小初值全局解。
- **正则性判据与 2026 前沿**：LPS 临界准则（$\frac{2}{p}+\frac{3}{q}\le 1$，含 $L^\infty_t L^3_x$ 端点）、BKM 涡量积分准则（$\int_0^T\lVert\boldsymbol\omega\rVert_{L^\infty}\mathrm{d}t \lt \infty$）与 CKN 部分正则性（$\mathcal{P}^1(\mathcal{S}) = 0$）刻画了奇点的必要条件与时空稀疏性；2026 年强迫爆破的 Lean 形式化验证与无外力爆破的待核验突破，共同凸显了 Baez Post-Millennium Problem 5 转向概率 $1$ 典型正则性与湍流第零定律的深远意义。

---

## 自检问题

**1.** 设 $u(x, t)$ 是全空间 $\mathbb{R}^d$ 上热方程 $\partial_t u = \nu\Delta u$ 的解，初值 $u_0 \in L^2(\mathbb{R}^d)$。利用 Fourier 变换与 Plancherel 定理证明：对所有 $t \gt 0$，有精确的抛物平滑估计

$$\lVert\nabla u(t)\rVert_{L^2(\mathbb{R}^d)} \le \frac{1}{\sqrt{2e\nu t}}\,\lVert u_0\rVert_{L^2(\mathbb{R}^d)},$$

并说明为什么常数 $(2e)^{-1/2}$ 是最优（无法再改小）的。

<details markdown="1">
<summary>点击显示答案</summary>

在 Fourier 空间中，热方程的解为 $\hat{u}(\xi, t) = e^{-\nu\lvert\xi\rvert^2 t}\hat{u}_0(\xi)$，其梯度对应的 Fourier 变换为 $i\xi\,\hat{u}(\xi, t)$。由 Plancherel 定理：

$$\lVert\nabla u(t)\rVert_{L^2(\mathbb{R}^d)}^2 = \frac{1}{(2\pi)^d}\int_{\mathbb{R}^d} \lvert\xi\rvert^2 e^{-2\nu\lvert\xi\rvert^2 t}\,\lvert\hat{u}_0(\xi)\rvert^2\,\mathrm{d}\xi.$$

令无量纲变量 $s = \nu\lvert\xi\rvert^2 t \ge 0$，则被积权重可写成

$$\lvert\xi\rvert^2 e^{-2\nu\lvert\xi\rvert^2 t} = \frac{1}{\nu t}\cdot s e^{-2s}.$$

对函数 $g(s) = s e^{-2s}$（$s \ge 0$）求导：$g'(s) = (1 - 2s)e^{-2s}$，故 $g(s)$ 在 $s = \frac{1}{2}$ 处达到唯一全局最大值 $g(1/2) = \frac{1}{2e}$。代入积分即得

$$\lVert\nabla u(t)\rVert_{L^2(\mathbb{R}^d)}^2 \le \frac{1}{2e\nu t}\cdot\frac{1}{(2\pi)^d}\int_{\mathbb{R}^d} \lvert\hat{u}_0(\xi)\rvert^2\,\mathrm{d}\xi = \frac{1}{2e\nu t}\,\lVert u_0\rVert_{L^2(\mathbb{R}^d)}^2.$$

开平方即证 $\lVert\nabla u(t)\rVert_{L^2} \le (2e\nu t)^{-1/2}\lVert u_0\rVert_{L^2}$。

**常数的最优性**：固定 $t \gt 0$，选取球壳频率 $k_* = (2\nu t)^{-1/2}$（使得 $\nu k_*^2 t = \frac{1}{2}$），取初值 $u_0^{(\delta)}$ 使其 Fourier 变换 $\hat{u}_0^{(\delta)}(\xi)$ 支集完全集中在窄球壳 $\big\lvert\lvert\xi\rvert - k_*\big\rvert \lt \delta$ 内。当 $\delta \to 0^+$ 时，积分中的权重 $\lvert\xi\rvert^2 e^{-2\nu\lvert\xi\rvert^2 t}$ 一致趋近于最大值 $\frac{1}{2e\nu t}$，从而比值 $\lVert\nabla u^{(\delta)}(t)\rVert_{L^2} / \lVert u_0^{(\delta)}\rVert_{L^2} \to (2e\nu t)^{-1/2}$，故常数 $(2e)^{-1/2}$ 不可再缩小。

</details>

**2.** 在三维周期环面 $\mathbb{T}^3 = [0, 2\pi]^3$ 上，考虑单波数向量场 $\mathbf{u}(\mathbf{x}) = \mathbf{a}\sin(\mathbf{k}\cdot\mathbf{x})$，其中 $\mathbf{a} \in \mathbb{R}^3$、$\mathbf{k} \in \mathbb{Z}^3 \setminus \{\mathbf{0}\}$ 为常向量。显式计算其 Leray 投影 $\mathbb{P}\mathbf{u}$ 与梯度分量 $(I - \mathbb{P})\mathbf{u} = \nabla p$（给出标量势 $p(\mathbf{x})$），并直接验证正交性 $\langle\mathbb{P}\mathbf{u}, \nabla p\rangle_{L^2(\mathbb{T}^3)} = 0$ 与勾股定理 $\lVert\mathbf{u}\rVert_{L^2}^2 = \lVert\mathbb{P}\mathbf{u}\rVert_{L^2}^2 + \lVert\nabla p\rVert_{L^2}^2$。

<details markdown="1">
<summary>点击显示答案</summary>

将 $\sin(\mathbf{k}\cdot\mathbf{x}) = \frac{e^{i\mathbf{k}\cdot\mathbf{x}} - e^{-i\mathbf{k}\cdot\mathbf{x}}}{2i}$ 写成 Fourier 模，其仅在波矢 $\pm\mathbf{k}$ 处非零。注意到投影矩阵 $P_{jl}(\pm\mathbf{k}) = \delta_{jl} - \frac{k_j k_l}{\lvert\mathbf{k}\rvert^2}$ 对 $\mathbf{k}$ 和 $-\mathbf{k}$ 取值完全相同！因此 $\mathbb{P}$ 直接把常向量 $\mathbf{a}$ 投影到垂直于 $\mathbf{k}$ 的方向：

$$\mathbb{P}\mathbf{u}(\mathbf{x}) = \left(\mathbf{a} - \frac{\mathbf{a}\cdot\mathbf{k}}{\lvert\mathbf{k}\rvert^2}\,\mathbf{k}\right)\sin(\mathbf{k}\cdot\mathbf{x}).$$

验证无散性：$\nabla\cdot(\mathbb{P}\mathbf{u}) = \left(\mathbf{a} - \frac{\mathbf{a}\cdot\mathbf{k}}{\lvert\mathbf{k}\rvert^2}\mathbf{k}\right)\cdot\mathbf{k}\cos(\mathbf{k}\cdot\mathbf{x}) = (\mathbf{a}\cdot\mathbf{k} - \mathbf{a}\cdot\mathbf{k})\cos(\mathbf{k}\cdot\mathbf{x}) = 0$。

余项（梯度分量）为

$$(I - \mathbb{P})\mathbf{u}(\mathbf{x}) = \frac{\mathbf{a}\cdot\mathbf{k}}{\lvert\mathbf{k}\rvert^2}\,\mathbf{k}\sin(\mathbf{k}\cdot\mathbf{x}) = \nabla p(\mathbf{x}),$$

其中标量势函数为（相差任意常数）

$$p(\mathbf{x}) = -\frac{\mathbf{a}\cdot\mathbf{k}}{\lvert\mathbf{k}\rvert^2}\cos(\mathbf{k}\cdot\mathbf{x}).$$

记 $\mathbf{a}_\perp = \mathbf{a} - \frac{\mathbf{a}\cdot\mathbf{k}}{\lvert\mathbf{k}\rvert^2}\mathbf{k}$ 与 $\mathbf{a}_\parallel = \frac{\mathbf{a}\cdot\mathbf{k}}{\lvert\mathbf{k}\rvert^2}\mathbf{k}$，显然 $\mathbf{a}_\perp \cdot \mathbf{a}_\parallel = 0$，且 $\int_{\mathbb{T}^3}\sin^2(\mathbf{k}\cdot\mathbf{x})\,\mathrm{d}\mathbf{x} = \frac{1}{2}(2\pi)^3 = 4\pi^3$。于是

$$\langle\mathbb{P}\mathbf{u}, \nabla p\rangle_{L^2(\mathbb{T}^3)} = (\mathbf{a}_\perp\cdot\mathbf{a}_\parallel)\int_{\mathbb{T}^3}\sin^2(\mathbf{k}\cdot\mathbf{x})\,\mathrm{d}\mathbf{x} = 0,$$

并且

$$\lVert\mathbb{P}\mathbf{u}\rVert_{L^2}^2 + \lVert\nabla p\rVert_{L^2}^2 = 4\pi^3\big(\lvert\mathbf{a}_\perp\rvert^2 + \lvert\mathbf{a}_\parallel\rvert^2\big) = 4\pi^3\lvert\mathbf{a}\rvert^2 = \lVert\mathbf{u}\rVert_{L^2}^2.$$

</details>

**3.** 考虑有界无滑移区域 $\Omega \subset \mathbb{R}^3$ 上带有线性摩擦阻尼（Ekman 阻尼）与定常外力的不可压缩 Navier–Stokes 方程：

$$\partial_t\mathbf{v} + \nu A\mathbf{v} + \alpha\mathbf{v} + B(\mathbf{v}, \mathbf{v}) = \mathbb{P}\mathbf{f}, \qquad \alpha \ge 0,\quad \mathbf{f} \in L^2(\Omega)^3.$$

利用三线性反对称性与 Stokes 算子第一特征值 $\mu_1 \gt 0$，推导其能量微分不等式，并证明光滑解满足长时间吸收球估计

$$\limsup_{t \to \infty} \lVert\mathbf{v}(t)\rVert_{L^2(\Omega)} \le \frac{\lVert\mathbb{P}\mathbf{f}\rVert_{L^2(\Omega)}}{\nu\mu_1 + \alpha}.$$

<details markdown="1">
<summary>点击显示答案</summary>

将方程与 $\mathbf{v}$ 作 $H$-内积，利用 $b(\mathbf{v}, \mathbf{v}, \mathbf{v}) = 0$ 与 $\langle A\mathbf{v}, \mathbf{v}\rangle_H = \lVert\nabla\mathbf{v}\rVert_{L^2}^2$，得

$$\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert\mathbf{v}\rVert_{L^2}^2 + \nu\lVert\nabla\mathbf{v}\rVert_{L^2}^2 + \alpha\lVert\mathbf{v}\rVert_{L^2}^2 = \langle\mathbb{P}\mathbf{f}, \mathbf{v}\rangle_H.$$

由 Stokes 算子的谱展开 $\mathbf{v} = \sum_{k=1}^\infty c_k\mathbf{w}_k$，有 $\lVert\nabla\mathbf{v}\rVert_{L^2}^2 = \sum_{k=1}^\infty \mu_k c_k^2 \ge \mu_1\sum_{k=1}^\infty c_k^2 = \mu_1\lVert\mathbf{v}\rVert_{L^2}^2$（这正是无散空间 $V$ 上的最佳 Poincaré 不等式）。对右端应用 Cauchy–Schwarz 不等式 $\langle\mathbb{P}\mathbf{f}, \mathbf{v}\rangle_H \le \lVert\mathbb{P}\mathbf{f}\rVert_{L^2}\lVert\mathbf{v}\rVert_{L^2}$，记 $\gamma = \nu\mu_1 + \alpha \gt 0$，得

$$\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert\mathbf{v}\rVert_{L^2}^2 + \gamma\lVert\mathbf{v}\rVert_{L^2}^2 \le \lVert\mathbb{P}\mathbf{f}\rVert_{L^2}\,\lVert\mathbf{v}\rVert_{L^2}.$$

记 $r(t) = \lVert\mathbf{v}(t)\rVert_{L^2}$（在 $r(t) \gt 0$ 处有 $\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}(r^2) = r\dot{r}$；对任意时刻可先对 $r_\varepsilon = \sqrt{\lVert\mathbf{v}\rVert^2 + \varepsilon^2}$ 推导再令 $\varepsilon \to 0^+$），两边消去 $r$ 得一阶线性微分不等式：

$$\frac{\mathrm{d}}{\mathrm{d}t}r(t) + \gamma r(t) \le \lVert\mathbb{P}\mathbf{f}\rVert_{L^2}.$$

两边乘积分因子 $e^{\gamma t}$ 并在 $[0, t]$ 上积分：

$$e^{\gamma t} r(t) - r(0) \le \lVert\mathbb{P}\mathbf{f}\rVert_{L^2}\cdot\frac{e^{\gamma t} - 1}{\gamma} \implies r(t) \le e^{-\gamma t}\lVert\mathbf{v}_0\rVert_{L^2} + \frac{1 - e^{-\gamma t}}{\gamma}\,\lVert\mathbb{P}\mathbf{f}\rVert_{L^2}.$$

令 $t \to \infty$，因 $e^{-\gamma t} \to 0$，立刻得到

$$\limsup_{t \to \infty}\lVert\mathbf{v}(t)\rVert_{L^2(\Omega)} \le \frac{\lVert\mathbb{P}\mathbf{f}\rVert_{L^2(\Omega)}}{\nu\mu_1 + \alpha}.$$

这表明 $H$ 中半径略大于 $\lVert\mathbb{P}\mathbf{f}\rVert_{L^2}/(\nu\mu_1 + \alpha)$ 的球是耗散系统的全局吸收球（顺便说明第 4.2 节中 $\lVert\mathbf{v}(T)\rVert_{L^2}^2 / T \to 0$ 严格成立！）。

</details>

**4.** 对 Navier–Stokes 的精确标度变换 $\mathbf{v}_\lambda(\mathbf{x}, t) = \lambda\mathbf{v}(\lambda\mathbf{x}, \lambda^2 t)$（$\mathbf{x} \in \mathbb{R}^d$）：
(a) 通过显式变量替换计算 $\lVert\mathbf{v}_\lambda\rVert_{L^p(0, \infty; L^q(\mathbb{R}^d))}$ 关于 $\lambda$ 的幂次，并由此导出临界条件 $\frac{2}{p} + \frac{d}{q} = 1$；
(b) 计算拟能范数 $\lVert\nabla\mathbf{v}_\lambda(0)\rVert_{L^2(\mathbb{R}^d)}$ 的标度幂次，求使拟能恰好成为**临界范数**的空间维数 $d_c$，并据此解释为何第 5.3 节说拟能在 $d = 2, 3$ 维都是次临界的。

<details markdown="1">
<summary>点击显示答案</summary>

**(a)** 写出混合时空范数的定义（$1 \le p, q \lt \infty$；$p=\infty$ 或 $q=\infty$ 时取本性上确界对应 $1/\infty = 0$，结论相同）：

$$\lVert\mathbf{v}_\lambda\rVert_{L^p_t L^q_x} = \left(\int_0^\infty \left(\int_{\mathbb{R}^d} \lambda^q \lvert\mathbf{v}(\lambda\mathbf{x}, \lambda^2 t)\rvert^q\,\mathrm{d}\mathbf{x}\right)^{p/q}\mathrm{d}t\right)^{1/p}.$$

作变量替换 $\mathbf{y} = \lambda\mathbf{x}$（故 $\mathrm{d}\mathbf{x} = \lambda^{-d}\mathrm{d}\mathbf{y}$）与 $s = \lambda^2 t$（故 $\mathrm{d}t = \lambda^{-2}\mathrm{d}s$）：

- 内层空间积分给出因子 $(\lambda^q \cdot \lambda^{-d})^{1/q} = \lambda^{1 - d/q}$；
- 外层时间积分的测度 $\mathrm{d}t = \lambda^{-2}\mathrm{d}s$ 开 $1/p$ 次方给出因子 $\lambda^{-2/p}$。

合并两个因子即得

$$\lVert\mathbf{v}_\lambda\rVert_{L^p_t L^q_x} = \lambda^{1 - \frac{2}{p} - \frac{d}{q}}\,\lVert\mathbf{v}\rVert_{L^p_t L^q_x}.$$

范数标度不变（临界）当且仅当指数为零，即

$$\frac{2}{p} + \frac{d}{q} = 1.$$

**(b)** 对拟能范数 $\lVert\nabla\mathbf{v}_\lambda(0)\rVert_{L^2(\mathbb{R}^d)}$，由链式法则 $\nabla_\mathbf{x}\mathbf{v}_\lambda(\mathbf{x}, 0) = \lambda^2 (\nabla_\mathbf{y}\mathbf{v}_0)(\lambda\mathbf{x})$，代入 $\mathbf{y} = \lambda\mathbf{x}$：

$$\lVert\nabla\mathbf{v}_\lambda(0)\rVert_{L^2(\mathbb{R}^d)} = \left(\int_{\mathbb{R}^d} \lambda^4 \lvert\nabla_\mathbf{y}\mathbf{v}_0(\mathbf{y})\rvert^2\,\lambda^{-d}\mathrm{d}\mathbf{y}\right)^{1/2} = \lambda^{2 - d/2}\,\lVert\nabla\mathbf{v}_0\rVert_{L^2(\mathbb{R}^d)}.$$

令标度指数 $2 - \frac{d_c}{2} = 0$，解得临界维数 **$d_c = 4$**！

当 $d = 2$ 时指数为 $+1 \gt 0$，当 $d = 3$ 时指数为 $+1/2 \gt 0$：因此拟能范数在二维和三维中都是**次临界**的！这意味着在三维里，只要能证明 $\sup_{t \in [0, T]}\lVert\nabla\mathbf{v}(t)\rVert_{L^2} \lt \infty$，就立刻彻底排除一切小尺度奇点并推出全局光滑性——三维难题的全部困难正在于：能量不等式只给了超临界的 $L^\infty_t L^2_x$ 界，而我们无法无条件把界提升到次临界的拟能 $L^\infty_t \dot{H}^1_x$。

</details>

**5.** 在二维周期环面 $\mathbb{T}^2$ 上，设 $\mathbf{v} = (v_1, v_2)$ 是光滑无散向量场（$\partial_1 v_1 + \partial_2 v_2 = 0$），记标量涡量为 $\omega = \partial_1 v_2 - \partial_2 v_1$。
(a) 证明恒等式 $\lVert\omega\rVert_{L^2(\mathbb{T}^2)}^2 = \lVert\nabla\mathbf{v}\rVert_{L^2(\mathbb{T}^2)}^2$，以及二维对流项的精确抵消 $b(\mathbf{v}, \mathbf{v}, -\Delta\mathbf{v}) = 0$；
(b) 对三维 Navier–Stokes 方程取旋度，写明三维涡量方程中多出的哪一项破坏了上述恒等式。

<details markdown="1">
<summary>点击显示答案</summary>

**(a)** 首先计算 $\lVert\omega\rVert_{L^2}^2$。直接展开并两次分部积分（周期边界无边界项）：

$$\int_{\mathbb{T}^2} (\partial_1 v_2 - \partial_2 v_1)^2\,\mathrm{d}x = \int_{\mathbb{T}^2} \big((\partial_1 v_2)^2 + (\partial_2 v_1)^2 - 2(\partial_1 v_2)(\partial_2 v_1)\big)\,\mathrm{d}x.$$

对交叉项分部积分两次：

$$-\int_{\mathbb{T}^2} (\partial_1 v_2)(\partial_2 v_1)\,\mathrm{d}x = \int_{\mathbb{T}^2} v_2\,\partial_1\partial_2 v_1\,\mathrm{d}x = -\int_{\mathbb{T}^2} (\partial_2 v_2)(\partial_1 v_1)\,\mathrm{d}x.$$

由无散条件 $\partial_1 v_1 = -\partial_2 v_2$，有 $-2(\partial_2 v_2)(\partial_1 v_1) = (\partial_1 v_1)^2 + (\partial_2 v_2)^2$！代回即得

$$\lVert\omega\rVert_{L^2(\mathbb{T}^2)}^2 = \int_{\mathbb{T}^2}\big((\partial_1 v_1)^2 + (\partial_2 v_1)^2 + (\partial_1 v_2)^2 + (\partial_2 v_2)^2\big)\,\mathrm{d}x = \lVert\nabla\mathbf{v}\rVert_{L^2(\mathbb{T}^2)}^2.$$

接下来证 $b(\mathbf{v}, \mathbf{v}, -\Delta\mathbf{v}) = 0$。对无散二维场，有向量恒等式 $-\Delta\mathbf{v} = \nabla^\perp \omega \equiv (-\partial_2\omega, \partial_1\omega)$（验证第一分量：$\partial_2(\partial_2 v_1 - \partial_1 v_2) = \partial_2^2 v_1 - \partial_1\partial_2 v_2 = \partial_2^2 v_1 + \partial_1^2 v_1 = \Delta v_1$，同理第二分量）。或者更直接地把 $b(\mathbf{v}, \mathbf{v}, \Delta\mathbf{v})$ 逐分量分部积分：

$$b(\mathbf{v}, \mathbf{v}, \Delta\mathbf{v}) = \sum_{i,j,k=1}^2 \int_{\mathbb{T}^2} v_j (\partial_j v_i)(\partial_k^2 v_i)\,\mathrm{d}x = -\sum_{i,j,k=1}^2 \int_{\mathbb{T}^2} (\partial_k v_j)(\partial_j v_i)(\partial_k v_i)\,\mathrm{d}x - \underbrace{\sum_{i,j,k=1}^2 \int_{\mathbb{T}^2} v_j (\partial_j\partial_k v_i)(\partial_k v_i)\,\mathrm{d}x}_{=0}.$$

后一项写成 $\frac{1}{2}\sum_{j,k,i}\int v_j \partial_j\big((\partial_k v_i)^2\big)\,\mathrm{d}x = -\frac{1}{2}\int (\nabla\cdot\mathbf{v})\lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}x = 0$。关键在于第一项：令速度梯度矩阵为 $M_{ij} = \partial_j v_i$（因 $\nabla\cdot\mathbf{v} = 0$，它是 $2\times 2$ **无迹矩阵** $\operatorname{tr} M = 0$！），第一项恰好是 $-\int_{\mathbb{T}^2} \sum_{i,j,k} M_{ik} M_{ij} M_{jk}\,\mathrm{d}x = -\int_{\mathbb{T}^2} \operatorname{tr}(M^\mathsf{T} M^2)\,\mathrm{d}x$。直接代入无迹矩阵 $M = \begin{pmatrix} a & b \\ c & -a \end{pmatrix}$ 计算：

$$M^2 = \begin{pmatrix} a^2 + bc & 0 \\ 0 & a^2 + bc \end{pmatrix} = (a^2 + bc) I_2!$$

因为任何 $2\times 2$ 无迹矩阵的平方都是单位矩阵的标量倍（Cayley–Hamilton 定理：$M^2 - (\operatorname{tr} M) M + (\det M) I_2 = 0$），所以

$$\operatorname{tr}(M^\mathsf{T} M^2) = (a^2 + bc)\operatorname{tr}(M^\mathsf{T}) = (a^2 + bc)\cdot 0 = 0!$$

被积函数甚至**逐点恒等于零**！故 $b(\mathbf{v}, \mathbf{v}, -\Delta\mathbf{v}) = 0$。（从涡量方程角度看，对二维 Navier–Stokes 取旋度得 $\partial_t\omega + (\mathbf{v}\cdot\nabla)\omega = \nu\Delta\omega$，与 $\omega$ 作内积同样立刻给出 $\int (\mathbf{v}\cdot\nabla)\omega\cdot\omega\,\mathrm{d}x = 0$！）

**(b)** 在三维中，对 $\partial_t\mathbf{v} + (\mathbf{v}\cdot\nabla)\mathbf{v} = -\nabla p + \nu\Delta\mathbf{v}$ 取旋度 $\nabla\times$，利用向量恒等式 $(\mathbf{v}\cdot\nabla)\mathbf{v} = \frac{1}{2}\nabla\lvert\mathbf{v}\rvert^2 - \mathbf{v}\times\boldsymbol\omega$ 与 $\nabla\times(\mathbf{v}\times\boldsymbol\omega) = (\boldsymbol\omega\cdot\nabla)\mathbf{v} - (\mathbf{v}\cdot\nabla)\boldsymbol\omega$（因为 $\nabla\cdot\mathbf{v} = \nabla\cdot\boldsymbol\omega = 0$），得到三维涡量方程：

$$\partial_t\boldsymbol\omega + (\mathbf{v}\cdot\nabla)\boldsymbol\omega = (\boldsymbol\omega\cdot\nabla)\mathbf{v} + \nu\Delta\boldsymbol\omega.$$

多出的右端项 $(\boldsymbol\omega\cdot\nabla)\mathbf{v}$ 即**涡旋拉伸项**。与 $\boldsymbol\omega$ 作内积后，$-b(\mathbf{v}, \mathbf{v}, -\Delta\mathbf{v})$ 恰好等于 $\int_{\mathbb{T}^3} \big((\boldsymbol\omega\cdot\nabla)\mathbf{v}\big)\cdot\boldsymbol\omega\,\mathrm{d}x$；在三维中 $3\times 3$ 无迹矩阵 $M$ 不再满足 $M^2 \propto I_3$（Cayley–Hamilton 方程是三次的，允许 $\operatorname{tr}(M^\mathsf{T} M^2) \ne 0$，对应着三个主应变率 $\lambda_1 + \lambda_2 + \lambda_3 = 0$ 可以取例如 $(-1, -1, +2)$ 沿正特征方向剧烈拉伸涡管！），因此该项不再抵消。

</details>

---

## 参考

- L. C. Evans, *Partial Differential Equations*（2nd ed., AMS, 2010）, Ch. 2.3（热方程与热核）& Ch. 7.1（抛物型方程的能量方法与 Galerkin 逼近）
- J. C. Robinson, *Infinite-Dimensional Dynamical Systems*（Cambridge University Press, 2001）, Ch. 9（Stokes 算子、Helmholtz–Leray 分解、Leray–Hopf 弱解与二维全局正则性）
- R. Temam, *Navier–Stokes Equations: Theory and Numerical Analysis*（AMS Chelsea, 2001）, Ch. I（Helmholtz 分解与定常 Stokes 问题）& Ch. III（非定常 Navier–Stokes 的存在唯一性与正则性）
- P. Constantin & C. Foias, *Navier–Stokes Equations*（University of Chicago Press, 1988）, Ch. 4–10（Stokes 算子谱理论、Aubin–Lions 紧性、2D vs 3D 拟能估计与部分正则性）
- A. J. Majda & A. L. Bertozzi, *Vorticity and Incompressible Flow*（Cambridge University Press, 2002）, Ch. 1 & Ch. 3（涡量动力学与 Beale–Kato–Majda 爆破判据）
- L. Caffarelli, R. Kohn & L. Nirenberg, *Partial regularity of suitable weak solutions of the Navier–Stokes equations*, Comm. Pure Appl. Math. 35 (1982), 771–831
- L. Escauriaza, G. Seregin & V. Šverák, *$L_{3,\infty}$-solutions of Navier–Stokes equations and backward uniqueness*, Russian Math. Surveys 58 (2003), 211–250
- C. L. Fefferman, *Existence and smoothness of the Navier–Stokes equation*, Clay Mathematics Institute Millennium Prize Problem Description (2000)
