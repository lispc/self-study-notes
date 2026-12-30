# 对数位势理论、平衡测度与复零点分布

> 路线图位置：分析与偏微分方程 · 第 8 章
> 前置知识：[第 1 章](./01-measure-lebesgue-lp.md)（测度与 Lebesgue 积分）、[第 4 章](./04-advanced-complex-analysis-tools.md)（Jensen 公式、Littlewood 引理与复分析进阶）、[第 5 章](./05-distributions-sobolev-elliptic-pde.md)（分布、弱导数与调和/椭圆 PDE 基础）。
> 学习目标：建立复平面上的对数位势理论与分布 Poisson 方程 $\Delta V_\mu = 2\pi\mu$，严格证明跨光滑曲线的法向导数跳变公式与 Sokhotski–Plemelj 恒等式；掌握测度弱收敛、对数能量泛函与 Frostman 平衡测度变分原理，亲手导出 Chebyshev 反正弦律与 Wigner 半圆律；结合辐角原理、Rouché 定理与共同围道多平移配对技巧，打通从"全局弱极限密度"到"指数精度逐根定位"的严格桥梁。本章直接服务于[热统第 29 章](../../thermal-physics/docs/29-string-hypothesis-tba-yang-yang-qtm.md)（XXZ 弦假设严格证明，Li–Batchelor `arXiv:2612.46352` §5–§6）与[数论 08s2](../../number-theory/docs/08s2-langlands-group-rankin-selberg-converse-sato-tate.md)（半圆律与零点统计对照）。

---

## 1. 一句话总结

**把多项式（或解析函数）的复零点看成二维平面上的点电荷，其归一化对数模 $V_\mu(w) = \int \ln\lvert w - z\rvert\,\mathrm{d}\mu(z)$ 就是满足 $\Delta V_\mu = 2\pi\mu$ 的二维静电位势：在宏观层面上，跨曲线的法向导数跳变与能量变分直接还原零点平衡密度（反正弦律、Wigner 半圆律与 Bethe 弦密度）；在微观层面上，必须再叠合共同围道上的辐角原理与 Rouché 局域计数，才能把弱收敛的宏观密度升级为精度达 $e^{-cL}$ 的逐根无冲突配对。**

---

## 2. 复平面上的对数位势与分布 Poisson 方程 $\Delta V = 2\pi\mu$

### 2.1 从多项式零点到二维静电学

考虑复平面上的 $N$ 次首一多项式

$$Q(w) = \prod_{j=1}^N (w - z_j),$$

其中 $z_1, \dots, z_N \in \mathbb{C}$ 是它的全部零点（按重数计）。为了研究 $N \to \infty$ 时零点的整体分布，引入归一化的**经验零点测度**（empirical zero-counting measure）

$$\mu_N := \frac{1}{N}\sum_{j=1}^N \delta_{z_j},$$

它是 $\mathbb{C}$ 上的一个 Borel 概率测度。对 $Q(w)$ 取归一化对数模，便得到 $\mu_N$ 的**对数位势**（logarithmic potential）：

$$V_{\mu_N}(w) := \frac{1}{N}\ln\lvert Q(w)\rvert = \frac{1}{N}\sum_{j=1}^N \ln\lvert w - z_j\rvert = \int_{\mathbb{C}} \ln\lvert w - z\rvert\,\mathrm{d}\mu_N(z).$$

这一写法立刻揭示了复分析与二维静电学的完全同构：

**1. 点电荷与静电位势**：在二维欧氏平面 $\mathbb{R}^2 \cong \mathbb{C}$ 中，点电荷 $q$ 产生的库仑势是 $-q\ln\lvert w - z\rvert$（相差一个符号）。因此，$Q(w)$ 的每个零点 $z_j$ 恰好等价于位于 $z_j$、电荷量为 $1/N$ 的二维点电荷，而 $-V_{\mu_N}(w)$ 就是总静电位势。

**2. 符号约定说明**：文献中存在两种互为相反数的记号——Saff–Totik 与 Ransford 常用 $U^\mu(w) = \int \ln\frac{1}{\lvert w - z\rvert}\,\mathrm{d}\mu(z)$（上调和函数，满足 $-\Delta U^\mu = 2\pi\mu$），而复分析零点计数与可积系统（如 Bethe ansatz 中的 Baxter $Q$-函数）更直接地使用 $V_\mu(w) = \int \ln\lvert w - z\rvert\,\mathrm{d}\mu(z) = -U^\mu(w)$（次调和函数，满足 $\Delta V_\mu = +2\pi\mu$，直接对应 $\frac{1}{N}\ln\lvert Q\rvert$）。本章统一采用 $V_\mu$ 约定；换算到 $U^\mu$ 只需整体加负号。

**3. 电场与复对数**：在零点之外，$V_{\mu_N}(w) = \operatorname{Re}\!\left(\frac{1}{N}\ln Q(w)\right)$ 是全纯函数 $\frac{1}{N}\ln Q(w)$ 的实部（因而是调和函数），而其虚部 $\frac{1}{N}\arg Q(w)$ 则是调和共轭（静电通量函数）。对 $w$ 求复导数得到

$$2\partial_w V_{\mu_N}(w) = \frac{1}{N}\frac{Q'(w)}{Q(w)} = \frac{1}{N}\sum_{j=1}^N \frac{1}{w - z_j} = \int_{\mathbb{C}} \frac{\mathrm{d}\mu_N(z)}{w - z},$$

它正是二维电场向量 $\mathbf{E} = \nabla V_{\mu_N} = (\partial_x V_{\mu_N}, \partial_y V_{\mu_N})$ 的复共轭形式 $\partial_x V_{\mu_N} - i\partial_y V_{\mu_N}$。

### 2.2 基本解恒等式 $\Delta_w \ln\lvert w - z\rvert = 2\pi\delta_z$ 的完整证明

记二维拉普拉斯算子为 $\Delta_w = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} = 4\partial_w\partial_{\bar{w}}$（其中 $w = x + iy$）。在 $w \ne z$ 处，$\ln\lvert w - z\rvert$ 是光滑调和函数，故古典拉普拉斯处处为零；所有非零曲率都集中在奇点 $w = z$ 处，形成一个 Dirac 分布。

> **定理 2.1（二维拉普拉斯基本解）**：对任意固定 $z \in \mathbb{C}$，函数 $w \mapsto \ln\lvert w - z\rvert$ 属于 $L^1_{\mathrm{loc}}(\mathbb{R}^2)$，并在广义函数空间 $\mathcal{D}'(\mathbb{R}^2)$ 中严格满足

$$\boxed{\;\Delta_w \ln\lvert w - z\rvert = 2\pi\delta_z.\;}$$

**证明**：由平移不变性，不妨设 $z = 0$，记 $u(w) = \ln\lvert w\rvert$。

**第 1 步（局部可积性）**：对任意 $R \gt 0$，在极坐标 $w = re^{i\theta}$ 下有

$$\int_{B_R(0)} \lvert\ln\lvert w\rvert\rvert\,\mathrm{d}A(w) = 2\pi\int_0^R r\lvert\ln r\rvert\,\mathrm{d}r \lt \infty,$$

因为 $r \to 0^+$ 时 $r\ln r \to 0$。故 $u \in L^1_{\mathrm{loc}}(\mathbb{R}^2)$ 定义了一个正则分布。

**第 2 步（挖去奇点小圆盘并应用控制收敛）**：任取检验函数 $\varphi \in C_c^\infty(\mathbb{R}^2)$，选取充分大的 $R \gt 0$ 使 $\operatorname{supp}\varphi \subset B_R(0)$。由[第 5 章](./05-distributions-sobolev-elliptic-pde.md)的分布导数定义，

$$\langle \Delta u, \varphi\rangle = \int_{\mathbb{R}^2} u(w)\,\Delta\varphi(w)\,\mathrm{d}A(w) = \lim_{\varepsilon \to 0^+} \int_{B_R(0)\setminus \overline{B_\varepsilon(0)}} u(w)\,\Delta\varphi(w)\,\mathrm{d}A(w),$$

其中极限与积分的交换由控制收敛定理（[第 1 章](./01-measure-lebesgue-lp.md)）保证，控制函数为 $\lvert u(w)\rvert\cdot\lVert\Delta\varphi\rVert_\infty \in L^1(B_R(0))$。

**第 3 步（Green 第二恒等式与边界积分）**：在环形区域 $\Omega_\varepsilon := B_R(0)\setminus \overline{B_\varepsilon(0)}$ 上，$u$ 与 $\varphi$ 均无穷光滑，且在极坐标下

$$\Delta u = \frac{\partial^2}{\partial r^2}(\ln r) + \frac{1}{r}\frac{\partial}{\partial r}(\ln r) = -\frac{1}{r^2} + \frac{1}{r^2} = 0.$$

应用 Green 第二恒等式（即两次散度定理）：

$$\int_{\Omega_\varepsilon} (u\Delta\varphi - \varphi\Delta u)\,\mathrm{d}A = \oint_{\partial\Omega_\varepsilon} \left(u\frac{\partial\varphi}{\partial n} - \varphi\frac{\partial u}{\partial n}\right)\mathrm{d}s,$$

其中 $\frac{\partial}{\partial n}$ 是沿 $\Omega_\varepsilon$ **外法向**的方向导数。因为 $\operatorname{supp}\varphi \subset B_R(0)$，外边界 $\partial B_R(0)$ 上的积分严格为零。在内边界 $\partial B_\varepsilon(0)$ 上，$\Omega_\varepsilon$ 的外法向指向原点内部，即 $\mathbf{n} = -\hat{\mathbf{e}}_r$，从而 $\frac{\partial}{\partial n} = -\frac{\partial}{\partial r}$，弧长元 $\mathrm{d}s = \varepsilon\,\mathrm{d}\theta$。又 $\Delta u = 0$，于是

$$\int_{\Omega_\varepsilon} u(w)\,\Delta\varphi(w)\,\mathrm{d}A(w) = -\int_0^{2\pi} \left(\ln\varepsilon \cdot \frac{\partial\varphi}{\partial r}(\varepsilon e^{i\theta}) - \varphi(\varepsilon e^{i\theta})\cdot \frac{\partial}{\partial r}(\ln r)\Big\rvert_{r=\varepsilon}\right)\varepsilon\,\mathrm{d}\theta.$$

代入 $\frac{\partial}{\partial r}(\ln r)\Big\rvert_{r=\varepsilon} = \frac{1}{\varepsilon}$，将上式拆成两项：

$$\int_{\Omega_\varepsilon} u(w)\,\Delta\varphi(w)\,\mathrm{d}A(w) = -\varepsilon\ln\varepsilon \int_0^{2\pi} \frac{\partial\varphi}{\partial r}(\varepsilon e^{i\theta})\,\mathrm{d}\theta + \int_0^{2\pi} \varphi(\varepsilon e^{i\theta})\,\mathrm{d}\theta.$$

**第 4 步（取 $\varepsilon \to 0^+$ 极限）**：第一项的绝对值不超过 $2\pi\varepsilon\lvert\ln\varepsilon\rvert\lVert\nabla\varphi\rVert_\infty \to 0$；第二项因 $\varphi$ 在原点连续，有

$$\left\lvert \int_0^{2\pi} \varphi(\varepsilon e^{i\theta})\,\mathrm{d}\theta - 2\pi\varphi(0)\right\rvert \le 2\pi \sup_{\lvert w\rvert = \varepsilon} \lvert\varphi(w) - \varphi(0)\rvert \longrightarrow 0.$$

综上，对一切 $\varphi \in C_c^\infty(\mathbb{R}^2)$ 均有 $\langle \Delta u, \varphi\rangle = 2\pi\varphi(0) = \langle 2\pi\delta_0, \varphi\rangle$。证毕。

### 2.3 一般测度的对数位势、次调和性与分布 Poisson 方程

现在把点电荷和推广到一般的紧支测度。设 $\mu$ 是 $\mathbb{C}$ 上具有紧支集 $K = \operatorname{supp}\mu$ 的有限正 Borel 测度（总质量 $\mu(\mathbb{C}) \lt \infty$），定义其**对数位势**为

$$V_\mu(w) := \int_{\mathbb{C}} \ln\lvert w - z\rvert\,\mathrm{d}\mu(z) \in [-\infty, +\infty).$$

注意：当 $w$ 位于紧集 $K$ 附近时，$\ln\lvert w - z\rvert$ 有上界（如 $w \in B_R(0)$ 且 $K \subset B_R(0)$，则 $\ln\lvert w - z\rvert \le \ln(2R)$），故积分总是良定义的（允许取 $-\infty$）。

> **定理 2.2（Riesz 分布 Poisson 方程与唯一性）**：设 $\mu$ 为紧支有限正 Borel 测度。则：（1）$V_\mu \in L^1_{\mathrm{loc}}(\mathbb{C})$，特别地 $V_\mu(w) \gt -\infty$ 几乎处处成立；（2）$V_\mu$ 是 $\mathbb{C}$ 上的**次调和函数**（subharmonic）：上半连续，在 $\mathbb{C}\setminus\operatorname{supp}\mu$ 上调和，且对任意 $w_0 \in \mathbb{C}$ 与 $r \gt 0$ 满足次均值不等式 $V_\mu(w_0) \le \frac{1}{2\pi}\int_0^{2\pi} V_\mu(w_0 + re^{i\theta})\,\mathrm{d}\theta$；（3）在分布意义下 $\mathcal{D}'(\mathbb{C})$ 中成立如下分布 Poisson 方程；（4）**唯一性推论**：若两个紧支有限正 Borel 测度 $\mu_1, \mu_2$ 满足 $V_{\mu_1} = V_{\mu_2}$ 几乎处处成立（甚至允许相差一个全平面调和函数），则必有 $\mu_1 = \mu_2$。

$$\boxed{\;\Delta_w V_\mu = 2\pi\mu.\;}$$

**证明**：

**1. 局部可积性**：任取含 $K$ 的圆盘 $B_R(0)$。对任意 $z \in K \subset B_R(0)$，圆盘 $B_R(0)$ 含于以 $z$ 为中心、半径为 $2R$ 的圆盘 $B_{2R}(z)$ 中，从而

$$\int_{B_R(0)} \lvert\ln\lvert w - z\rvert\rvert\,\mathrm{d}A(w) \le \int_{B_{2R}(z)} \lvert\ln\lvert w - z\rvert\rvert\,\mathrm{d}A(w) = 2\pi\int_0^{2R} r\lvert\ln r\rvert\,\mathrm{d}r =: C_R \lt \infty.$$

由 Tonelli 定理，

$$\int_{B_R(0)} \lvert V_\mu(w)\rvert\,\mathrm{d}A(w) \le \int_K \left(\int_{B_R(0)} \lvert\ln\lvert w - z\rvert\rvert\,\mathrm{d}A(w)\right)\mathrm{d}\mu(z) \le C_R\,\mu(K) \lt \infty,$$

故 $V_\mu \in L^1_{\mathrm{loc}}(\mathbb{C})$。

**2. 次调和性**：先证上半连续性。对任意 $M \gt 0$，函数 $V_\mu^{(M)}(w) := \int_K \max(\ln\lvert w - z\rvert, -M)\,\mathrm{d}\mu(z)$ 因被积函数连续且 $K$ 紧而是连续函数。当 $M \uparrow +\infty$ 时，$\max(\ln\lvert w - z\rvert, -M)$ 逐点单调下降到 $\ln\lvert w - z\rvert$，由单调收敛定理 $V_\mu^{(M)}(w) \downarrow V_\mu(w)$。一族连续函数的逐点下确界必上半连续。

再证次均值不等式。回想[第 4 章](./04-advanced-complex-analysis-tools.md)的 Jensen 公式应用于一次多项式 $f(w) = w - z$：

$$\frac{1}{2\pi}\int_0^{2\pi} \ln\lvert w_0 + re^{i\theta} - z\rvert\,\mathrm{d}\theta = \max\big(\ln r,\; \ln\lvert w_0 - z\rvert\big) \ge \ln\lvert w_0 - z\rvert.$$

对 $z$ 关于 $\mathrm{d}\mu(z)$ 积分（由于在 $B_R$ 上 $\ln\lvert w-z\rvert \le \ln(2R)$ 有统一上界，可对非负函数 $\ln(2R) - \ln\lvert w-z\rvert$ 用 Tonelli 定理换序），立得

$$\frac{1}{2\pi}\int_0^{2\pi} V_\mu(w_0 + re^{i\theta})\,\mathrm{d}\theta = \int_K \max\big(\ln r,\; \ln\lvert w_0 - z\rvert\big)\,\mathrm{d}\mu(z) \ge V_\mu(w_0).$$

当 $w_0 \notin K$ 且 $r \lt \operatorname{dist}(w_0, K)$ 时，上述 $\max$ 恒取 $\ln\lvert w_0 - z\rvert$，等号成立，故 $V_\mu$ 在 $\mathbb{C}\setminus K$ 上调和。

**3. 分布 Poisson 方程**：任取 $\varphi \in C_c^\infty(\mathbb{C})$，令 $\operatorname{supp}\varphi \subset B_R(0)$。由第 1 步的绝对可积性，$\lvert\ln\lvert w - z\rvert\,\Delta\varphi(w)\rvert$ 在 $B_R(0)\times K$ 上关于 $\mathrm{d}A(w)\times\mathrm{d}\mu(z)$ 可积。应用 Fubini 定理与定理 2.1：

$$\langle \Delta V_\mu, \varphi\rangle = \int_{\mathbb{C}} V_\mu(w)\,\Delta\varphi(w)\,\mathrm{d}A(w) = \int_K \left(\int_{\mathbb{C}} \ln\lvert w - z\rvert\,\Delta\varphi(w)\,\mathrm{d}A(w)\right)\mathrm{d}\mu(z) = \int_K 2\pi\varphi(z)\,\mathrm{d}\mu(z) = 2\pi\langle \mu, \varphi\rangle.$$

**4. 唯一性推论**：若 $V_{\mu_1} - V_{\mu_2} = h$ 几乎处处成立且 $h$ 调和，则在 $\mathcal{D}'(\mathbb{C})$ 中 $2\pi(\mu_1 - \mu_2) = \Delta(V_{\mu_1} - V_{\mu_2}) = \Delta h = 0$。由于 $C_c^\infty(\mathbb{C})$ 在 $C_0(\mathbb{C})$ 中一致稠密，两个紧支有限 Borel 测度在 $C_c^\infty$ 上相等必蕴含 $\mu_1 = \mu_2$。证毕。

这一结论的反向版本同样成立，称为 **Riesz 分解定理**：任意区域 $\Omega \subset \mathbb{C}$ 上的次调和函数 $u \not\equiv -\infty$，其分布拉普拉斯 $\Delta u$ 都是一个非负 Radon 测度（记作 $2\pi\mu_u$，$\mu_u$ 称为 $u$ 的 Riesz 测度）；在任意相对紧子区域 $D \Subset \Omega$ 上，$u$ 都可以唯一分解为 $u = V_{\mu_u\rvert_D} + h$，其中 $h$ 在 $D$ 上调和。

在复零点问题中，定理 2.2 的威力无可替代：**只要我们能算出极限对数位势 $V(w) = \lim_{N\to\infty} \frac{1}{N}\ln\lvert Q_N(w)\rvert$，对它求一次分布拉普拉斯 $\frac{1}{2\pi}\Delta V$，就能 100% 唯一复原零点的宏观分布测度 $\mu$！**

### 2.4 跨越光滑曲线的法向导数跳变公式与 Sokhotski–Plemelj 恒等式

在许多核心问题中——包括正交多项式的实零点、随机矩阵特征值、临界线上的 $L$-函数零点，以及 XXZ 自旋链的 Bethe 弦根——零点并非铺满二维区域，而是凝聚在若干条一维光滑曲线（例如水平直线 $\operatorname{Im} w = \text{const}$）上。此时分布拉普拉斯 $\Delta V_\mu = 2\pi\mu$ 具体化为二维静电学中的 **Gauss 跳变定律**。

先看最基础的情形：测度 $\mu$ 支撑在实轴 $\mathbb{R}$ 上，具有紧支连续线密度 $\mathrm{d}\mu(t) = \rho(t)\,\mathrm{d}t$（更一般地，$\rho \in L^1(\mathbb{R})$ 有紧支集且在待考察点 $x$ 处连续）。

> **定理 2.3（法向导数跳变公式 / 二维 Gauss 定律）**：设 $\mathrm{d}\mu(t) = \rho(t)\,\mathrm{d}t$ 为实轴上具有紧支集的非负测度，且 $\rho \in L^1(\mathbb{R})$，记其对数位势为 $V_\mu(x + iy) = \int_{\mathbb{R}} \ln\sqrt{(x - t)^2 + y^2}\,\rho(t)\,\mathrm{d}t$。则：（1）若 $\rho$ 有界，则 $V_\mu$ 在整个复平面 $\mathbb{C}$ 上连续（跨过实轴无跳跃）；（2）在 $\rho$ 的每一个连续点 $x \in \mathbb{R}$ 处（对一般 $\rho \in L^1$ 则对几乎处处 $x$），法向导数 $\partial_y V_\mu$ 在实轴上下两侧存在有限单侧极限 $\lim_{y \to 0^\pm} \partial_y V_\mu(x + iy) = \pm\pi\rho(x)$，因而发生精确跳变：

$$\boxed{\;\frac{\partial V_\mu}{\partial y}\Big\rvert_{y=0^+} - \frac{\partial V_\mu}{\partial y}\Big\rvert_{y=0^-} = 2\pi\rho(x).\;}$$

**证明**：

**1. 连续性**：设 $\operatorname{supp}\rho \subset [-R, R]$ 且 $\lvert\rho\rvert \le M$。对任意 $w, w_0 \in B_R(0)$，拆分积分区域为 $\lvert t - x_0\rvert \lt \delta$ 与 $\lvert t - x_0\rvert \ge \delta$。在 $\lvert t - x_0\rvert \ge \delta$ 上，当 $\lvert w - w_0\rvert \lt \delta/2$ 时被积函数一致连续；而在 $\lvert t - x_0\rvert \lt \delta$ 上，由于 $\lvert w - t\rvert \ge \lvert x - t\rvert$，对数奇点沿一维线段可积：

$$\int_{\lvert t - x_0\rvert \lt \delta} \big\lvert\ln\lvert w - t\rvert\big\rvert\,\mathrm{d}t \le 2\int_0^{2\delta} \lvert\ln u\rvert\,\mathrm{d}u + O(\delta) \longrightarrow 0 \qquad (\delta \to 0^+),$$

且关于 $w$ 一致收敛到 $0$。由此立得 $V_\mu(w) \to V_\mu(w_0)$。

**2. 法向导数跳变**：对任意 $y \ne 0$，被积函数关于 $y$ 光滑且偏导数 $\frac{y}{(x - t)^2 + y^2}$ 有界，由控制收敛定理可在积分号下求导：

$$\frac{\partial V_\mu}{\partial y}(x + iy) = \int_{\mathbb{R}} \frac{y}{(x - t)^2 + y^2}\,\rho(t)\,\mathrm{d}t = \pi\operatorname{sgn}(y) \int_{\mathbb{R}} P_{\lvert y\rvert}(x - t)\,\rho(t)\,\mathrm{d}t,$$

其中 $P_\varepsilon(u) := \frac{1}{\pi}\frac{\varepsilon}{u^2 + \varepsilon^2}$（$\varepsilon \gt 0$）正是上半平面的 **Poisson 核**。直接检验 Poisson 核构成一个标准恒等逼近（approximate identity）：
$P_\varepsilon(u) \gt 0$；$\int_{-\infty}^\infty P_\varepsilon(u)\,\mathrm{d}u = \frac{1}{\pi}\big[\arctan(u/\varepsilon)\big]_{-\infty}^\infty = 1$；且对任意 $\delta \gt 0$，

$$\int_{\lvert u\rvert \ge \delta} P_\varepsilon(u)\,\mathrm{d}u = 1 - \frac{2}{\pi}\arctan\!\left(\frac{\delta}{\varepsilon}\right) \longrightarrow 0 \qquad (\varepsilon \to 0^+).$$

设 $\rho$ 在 $x$ 处连续。任给 $\eta \gt 0$，取 $\delta \gt 0$ 使 $\lvert t - x\rvert \lt \delta$ 时 $\lvert\rho(t) - \rho(x)\rvert \lt \eta$。将卷积误差写为

$$\int_{\mathbb{R}} P_\varepsilon(x - t)\big(\rho(t) - \rho(x)\big)\,\mathrm{d}t = \int_{\lvert x - t\rvert \lt \delta} + \int_{\lvert x - t\rvert \ge \delta}.$$

第一部分绝对值不超过 $\eta\int P_\varepsilon = \eta$；第二部分中，因为 $P_\varepsilon(u) \le \frac{\varepsilon}{\pi\delta^2}$（$\lvert u\rvert \ge \delta$），其绝对值不超过

$$\frac{\varepsilon}{\pi\delta^2}\lVert\rho\rVert_{L^1} + \lvert\rho(x)\rvert\int_{\lvert u\rvert \ge \delta} P_\varepsilon(u)\,\mathrm{d}u \longrightarrow 0 \qquad (\varepsilon \to 0^+).$$

因此 $\lim_{\varepsilon\to 0^+} (P_\varepsilon * \rho)(x) = \rho(x)$。带回符号 $\pi\operatorname{sgn}(y)$，立即得到 $y \to 0^\pm$ 时 $\partial_y V_\mu(x + iy) \to \pm\pi\rho(x)$，二者之差恰好为 $2\pi\rho(x)$。证毕。

**三个关键推广与补充**：

**第一，允许叠加背景调和位势**：若 $V = V_\mu + h$，其中 $h$ 在实轴某段 $(a, b)$ 的邻域内调和（例如来自远离该段的其他水平直线或外域电荷），则 $\partial_y h$ 跨过 $(a, b)$ 完全连续，在相减时自动抵消！因此法向导数跳变依然精确给出局域线密度：$\partial_y V\Big\rvert_{y=0^+} - \partial_y V\Big\rvert_{y=0^-} = 2\pi\rho(x)$。类似地，若曲线 $\Gamma$ 是一般光滑定向曲线（单位法向 $\mathbf{n}_+$ 指向 $+$ 侧），由旋转与局部拉直可知 $\partial_{n_+} V\Big\rvert_+ - \partial_{n_+} V\Big\rvert_- = 2\pi\rho(s)$。

**第二，Cauchy–Stieltjes 变换与 Sokhotski–Plemelj 公式**：对任意紧支有限测度 $\mu$，在 $w \in \mathbb{C}\setminus\operatorname{supp}\mu$ 上定义其 **Cauchy–Stieltjes 变换**（又称预解式）：

$$G_\mu(w) := \int_{\mathbb{C}} \frac{\mathrm{d}\mu(z)}{w - z}.$$

利用 Wirtinger 导数 $\partial_w = \frac{1}{2}(\partial_x - i\partial_y)$ 以及 $\ln\lvert w - z\rvert = \frac{1}{2}\big(\ln(w - z) + \ln(\bar{w} - \bar{z})\big)$，在支集外恒有

$$G_\mu(w) = 2\partial_w V_\mu(w) = \frac{\partial V_\mu}{\partial x}(w) - i\frac{\partial V_\mu}{\partial y}(w).$$

当 $\mathrm{d}\mu(t) = \rho(t)\,\mathrm{d}t$ 支撑在实轴上，且 $\rho$ 具紧支并局部 Hölder 连续（即存在 $\alpha \in (0, 1]$ 使 $\lvert\rho(t) - \rho(x)\rvert \le C\lvert t - x\rvert^\alpha$）时，将 $G_\mu(x \pm i\varepsilon)$（$\varepsilon \gt 0$）拆成实部与虚部：

$$G_\mu(x \pm i\varepsilon) = \int_{\mathbb{R}} \frac{x - t}{(x - t)^2 + \varepsilon^2}\,\rho(t)\,\mathrm{d}t \mp i\int_{\mathbb{R}} \frac{\varepsilon}{(x - t)^2 + \varepsilon^2}\,\rho(t)\,\mathrm{d}t.$$

虚部正是上文刚证过的 $\mp i\pi (P_\varepsilon * \rho)(x) \to \mp i\pi\rho(x)$；实部则收敛到 Cauchy 主值积分（即 $\pi$ 倍 Hilbert 变换）：

$$\lim_{\varepsilon \to 0^+} \int_{\mathbb{R}} \frac{x - t}{(x - t)^2 + \varepsilon^2}\,\rho(t)\,\mathrm{d}t = \mathrm{p.v.}\int_{\mathbb{R}} \frac{\rho(t)}{x - t}\,\mathrm{d}t := \lim_{\delta \to 0^+} \int_{\lvert x - t\rvert \ge \delta} \frac{\rho(t)}{x - t}\,\mathrm{d}t.$$

（验证要点：在 $\lvert t - x\rvert \lt 1$ 上，把 $\rho(t)$ 拆成 $\rho(x) + (\rho(t) - \rho(x))$；奇函数 $\frac{x-t}{(x-t)^2+\varepsilon^2}$ 对常数 $\rho(x)$ 在对称区间 $(x-1, x+1)$ 上的积分为零，而 $\frac{\lvert\rho(t) - \rho(x)\rvert}{\lvert x - t\rvert} \le C\lvert x - t\rvert^{\alpha - 1} \in L^1$，由控制收敛即得极限等于主值积分！）这就得到复分析与数学物理的基石——**Sokhotski–Plemelj 公式**：

$$\boxed{\;G_\mu(x \pm i0) := \lim_{\varepsilon \to 0^+} G_\mu(x \pm i\varepsilon) = \mathrm{p.v.}\int_{\mathbb{R}} \frac{\rho(t)}{x - t}\,\mathrm{d}t \mp i\pi\rho(x).\;}$$

于是实轴上的切向电场与线密度分别被 $G_\mu$ 的实部和虚部干净地读出：

$$\frac{\partial V_\mu}{\partial x}(x) = \mathrm{p.v.}\int_{\mathbb{R}} \frac{\rho(t)}{x - t}\,\mathrm{d}t = \operatorname{Re} G_\mu(x \pm i0),$$

$$\rho(x) = -\frac{1}{\pi}\operatorname{Im} G_\mu(x + i0) = \frac{1}{\pi}\operatorname{Im} G_\mu(x - i0) = \frac{1}{2\pi i}\big(G_\mu(x - i0) - G_\mu(x + i0)\big).$$

**第三，直连 XXZ 弦假设严格证明（Li–Batchelor `arXiv:2612.46352`, §5）**：在各向异性自旋-$1/2$ XXZ 链的严格弦假设证明中（见[热统第 29 章](../../thermal-physics/docs/29-string-hypothesis-tba-yang-yang-qtm.md)），作者并不直接从 Bethe 方程硬猜根的位置，而是先利用融合传递矩阵 $T_j(w)$ 的正性与 $T$-系递推，导出归一化 Baxter $Q$-多项式对数位势 $V(w) = \lim_{L\to\infty} \frac{1}{L}\ln\lvert Q_L(w)\rvert$ 满足一组精确的平移差分方程：

$$V(2u_j - \eta) - V(2u_i + \eta) = I_{j-i}(x, y),$$

其中右端 $I_{j-i}(x, y)$ 是由融合传递矩阵本征值渐近显式给出的分片光滑函数，在水平直线 $\operatorname{Im} w = \text{const}$（对应各类 $n$-弦的虚部高度）之外调和，而在这些水平线上具有显式已知的法向导数跳变。根据定理 2.2 与定理 2.3，水平线外的调和性立刻说明极限零点测度 $\mu$ 在弦线之外**恒为零**，而跨过每条水平线的法向导数跳变 $\partial_y V\Big\rvert_+ - \partial_y V\Big\rvert_- = 2\pi\rho_n(x)$ 则直接把各长度 Bethe 弦的宏观密度 $\rho_n(x)$ 一网打尽！

---

## 3. 测度弱收敛、对数能量与平衡测度（Wigner 半圆律与 Fekete 点）

上一节说明了"已知极限位势 $V_\mu$ 如何反推测度 $\mu$"；本节则回答两个紧接的问题：第一，一列经验零点测度 $\mu_N$ 何时以及在何种意义下收敛到极限测度 $\mu$，收敛后位势 $V_{\mu_N}$ 如何逼近 $V_\mu$？第二，当零点彼此排斥又受外场约束时，它们的极限测度为何自动锁定为某个唯一的**平衡测度**（如 Chebyshev 反正弦律与 Wigner 半圆律）？

### 3.1 测度弱收敛与 Helly–Prokhorov 紧性

设 $\mathcal{P}(\mathbb{C})$ 为 $\mathbb{C}$ 上全体 Borel 概率测度之集。

**定义（测度弱收敛）**：称一列测度 $\mu_N \in \mathcal{P}(\mathbb{C})$ **弱收敛**（概率论语境下称 weak convergence，泛函分析语境下称 $C_b^*$ 或 $C_0^*$ 中的弱星收敛）到 $\mu \in \mathcal{P}(\mathbb{C})$，记作 $\mu_N \Rightarrow \mu$，如果对一切有界连续函数 $f \in C_b(\mathbb{C})$ 都有

$$\lim_{N\to\infty} \int_{\mathbb{C}} f(z)\,\mathrm{d}\mu_N(z) = \int_{\mathbb{C}} f(z)\,\mathrm{d}\mu(z).$$

当所有 $\mu_N$ 都支撑在同一个紧集 $K \subset \mathbb{C}$ 上时，只需对一切 $f \in C(K)$ 检验即可。直观上，弱收敛允许点电荷做微小的连续移动（例如 $\delta_{x + 1/N} \Rightarrow \delta_x$），但不允许质量平白无故"逃到无穷远"。防止质量逃逸的条件叫做**紧性（tightness）**：对任意 $\varepsilon \gt 0$，存在紧集 $K_\varepsilon \subset \mathbb{C}$ 使 $\sup_N \mu_N(\mathbb{C}\setminus K_\varepsilon) \lt \varepsilon$。

> **定理 3.1（Helly–Prokhorov 紧性定理）**：设 $\{\mu_N\} \subset \mathcal{P}(\mathbb{C})$ 是一族紧的概率测度（特别地，若所有 $\mu_N$ 支撑于某个公共紧集 $K$）。则必存在子列 $\{\mu_{N_k}\}$ 与概率测度 $\mu \in \mathcal{P}(\mathbb{C})$，使得 $\mu_{N_k} \Rightarrow \mu$。

**证明思路（紧集情形）**：$C(K)$ 按上确界范数构成可分 Banach 空间（由 Stone–Weierstrass 定理，复系数多项式 $\sum c_{mn} z^m \bar{z}^n$ 稠密）。由 Riesz–Markov–Kakutani 表示定理，$\mathcal{P}(K)$ 是对偶空间 $C(K)^*$ 单位闭球中的弱星闭子集。应用 Banach–Alaoglu 定理的序列版本（可分空间的闭单位球在弱星拓扑下序列紧，可直接对稠密可数子集 $\{f_m\}$ 做对角线抽取），即得弱收敛子列。对于一般紧族 $\{\mu_N\}$，只需先在紧化空间 $\widehat{\mathbb{C}} = \mathbb{C}\cup\{\infty\}$ 上抽弱收敛子列，再由紧性条件排除无穷远点处聚集正质量。

弱收敛的等价几何刻画由 **Portmanteau 定理**给出：$\mu_N \Rightarrow \mu$ 当且仅当对一切闭集 $F$ 有 $\limsup \mu_N(F) \le \mu(F)$，当且仅当对一切开集 $U$ 有 $\liminf \mu_N(U) \ge \mu(U)$，且对一切满足 $\mu(\partial A) = 0$ 的 Borel 集 $A$ 有 $\mu_N(A) \to \mu(A)$。

### 3.2 位势收敛的精细结构：外域一致收敛、上半连续性与 $L^1_{\mathrm{loc}}$ 收敛

如果已经知道 $\mu_N \Rightarrow \mu$（设它们都支撑在公共紧集 $K$ 上），对数位势 $V_{\mu_N}(w) = \int_K \ln\lvert w - z\rvert\,\mathrm{d}\mu_N(z)$ 是否逐点收敛到 $V_\mu(w)$？答案呈现鲜明的**内外两重天**：

**1. 紧支集外部：一致收敛（连同所有导数）**。对任意紧集 $E \subset \mathbb{C}\setminus K$，距离 $d = \operatorname{dist}(E, K) \gt 0$，核函数 $(w, z) \mapsto \ln\lvert w - z\rvert$ 在 $E \times K$ 上一致连续（甚至无穷光滑）。因此 $\{z \mapsto \ln\lvert w - z\rvert\}_{w\in E}$ 在 $C(K)$ 中是等度连续且一致有界的紧族，由 Arzelà–Ascoli 与弱收敛立得

$$\sup_{w \in E} \big\lvert V_{\mu_N}(w) - V_\mu(w)\big\rvert \longrightarrow 0, \qquad \sup_{w \in E} \big\lvert G_{\mu_N}(w) - G_\mu(w)\big\rvert \longrightarrow 0.$$

**2. 支集内部：只保证上半连续包络（Descent Principle）**。当 $w \in K$ 时，$\ln\lvert w - z\rvert$ 在 $z = w$ 处发散到 $-\infty$，不再是有界连续函数！物理上极易理解：哪怕 $N$ 极大，只要有一颗离群点电荷 $z_1$ 悄悄靠近 $w$ 到距离 $\lvert w - z_1\rvert = e^{-N}$，它在 $w$ 点就能挖出一个深度为 $\frac{1}{N}\ln(e^{-N}) = -1$ 的狭深尖井，而这颗质量仅 $1/N$ 的点电荷完全不改变弱极限 $\mu$！因此，在支集内部**不可能**期待 $\liminf V_{\mu_N}(w) \ge V_\mu(w)$ 处处成立；我们只能严格控制上极限：

> **定理 3.2（位势上半连续性 / 下降原理与 $L^1_{\mathrm{loc}}$ 收敛）**：设 $\mu_N, \mu \in \mathcal{P}(K)$（$K$ 紧）且 $\mu_N \Rightarrow \mu$。则对任意点列 $w_N \to w \in \mathbb{C}$ 成立上包络不等式，且在任意有界圆盘 $B_R(0)$ 上 $V_{\mu_N}$ 在 $L^1$ 范数下强收敛到 $V_\mu$：

$$\limsup_{N\to\infty} V_{\mu_N}(w_N) \le V_\mu(w), \qquad \lim_{N\to\infty} \int_{B_R(0)} \big\lvert V_{\mu_N}(w) - V_\mu(w)\big\rvert\,\mathrm{d}A(w) = 0.$$

**证明**：

**第 1 部分**：对任意截断阈值 $M \gt 0$，引入连续截断核 $K_M(w, z) := \max(\ln\lvert w - z\rvert, -M)$。显然 $\ln\lvert w - z\rvert \le K_M(w, z)$，且 $K_M$ 在有界集上一致连续，故当 $w_N \to w$ 时 $\sup_{z\in K} \lvert K_M(w_N, z) - K_M(w, z)\rvert \to 0$。于是

$$\limsup_{N\to\infty} V_{\mu_N}(w_N) \le \limsup_{N\to\infty} \int_K K_M(w_N, z)\,\mathrm{d}\mu_N(z) = \int_K K_M(w, z)\,\mathrm{d}\mu(z).$$

令 $M \uparrow +\infty$，由于 $K_M(w, z)$ 在 $K$ 上有统一上界且单调下降到 $\ln\lvert w - z\rvert$，由单调收敛定理右端趋于 $V_\mu(w)$，即证 $\limsup V_{\mu_N}(w_N) \le V_\mu(w)$。

**第 2 部分**：取 $R$ 足够大使 $K \subset B_R(0)$，分解 $\ln\lvert w - z\rvert = K_M(w, z) + R_M(w, z)$，其中余项 $R_M(w, z) = \min(0, \ln\lvert w - z\rvert + M)$ 仅在 $\lvert w - z\rvert \le e^{-M}$ 上非零。对任意 $z \in K$，极坐标显式计算余项的 $L^1$ 面积分：

$$\int_{B_R(0)} \lvert R_M(w, z)\rvert\,\mathrm{d}A(w) \le 2\pi\int_0^{e^{-M}} (-\ln r - M)\,r\,\mathrm{d}r = 2\pi\left[\frac{r^2}{4} - \frac{r^2}{2}(\ln r + M)\right]_0^{e^{-M}} = \frac{\pi}{2}e^{-2M}.$$

由 Tonelli 定理，对任意概率测度 $\nu \in \mathcal{P}(K)$ 都有 $\int_{B_R(0)} \left\lvert \int_K R_M(w, z)\,\mathrm{d}\nu(z)\right\rvert\mathrm{d}A(w) \le \frac{\pi}{2}e^{-2M}$。结合三角不等式：

$$\lVert V_{\mu_N} - V_\mu\rVert_{L^1(B_R)} \le \int_{B_R(0)} \left\lvert\int_K K_M(w, z)\,\mathrm{d}(\mu_N - \mu)(z)\right\rvert\mathrm{d}A(w) + \pi e^{-2M}.$$

固定 $M$，对每个 $w \in B_R(0)$，被积函数因 $\mu_N \Rightarrow \mu$ 逐点趋于 $0$ 且被 $2(\ln(2R) + M)$ 统一控制，故由控制收敛定理第一项当 $N \to \infty$ 时趋于 $0$。于是 $\limsup_{N\to\infty} \lVert V_{\mu_N} - V_\mu\rVert_{L^1(B_R)} \le \pi e^{-2M}$。令 $M \to \infty$ 即得 $L^1_{\mathrm{loc}}$ 强收敛。证毕。

这个结果说明：点电荷造成的狭深尖井虽然能破坏个别点上的逐点收敛，但它们所占的面积微不足道，因此不影响 $L^1_{\mathrm{loc}}$ 收敛，也不影响分布意义下的极限 $\Delta V_{\mu_N} \to \Delta V_\mu$。

### 3.3 对数能量、Fekete 点与 Frostman 平衡测度

设 $K \subseteq \mathbb{C}$ 为闭集，给定**外场**（external field）$Q\colon K \to (-\infty, +\infty]$（假定 $Q$ 下半连续，在非零容量子集上有限，且若 $K$ 无界则满足增长条件 $\lim_{\lvert z\rvert \to \infty} (Q(z) - 2\ln\lvert z\rvert) = +\infty$，以保证电荷不会逃逸到无穷远）。对任意概率测度 $\mu \in \mathcal{P}(K)$，定义二维库仑气体的**加权对数能量泛函**：

$$I_Q[\mu] := -\iint_{K\times K} \ln\lvert x - y\rvert\,\mathrm{d}\mu(x)\,\mathrm{d}\mu(y) + \int_K Q(x)\,\mathrm{d}\mu(x) = \int_K \big(Q(x) - V_\mu(x)\big)\,\mathrm{d}\mu(x).$$

第一项是同号电荷之间的二维库仑排斥能（$x$ 与 $y$ 越近，$-\ln\lvert x - y\rvert$ 越正，能量越高，迫使电荷相互推开）；第二项是外场势能（把电荷拉向 $Q(x)$ 较低的区域）。

**与离散 Fekete 点和随机矩阵的联系**：

**1. Fekete 点（极值电荷构型）**：无外场（$Q \equiv 0$）且 $K$ 为紧集时，离散 $N$ 点对数能量为 $-\frac{1}{N(N-1)}\sum_{1\le j \ne k \le N} \ln\lvert z_j - z_k\rvert$。使其取极小的点组 $\{z_1^*, \dots, z_N^*\} \subset K$（等价于使 Vandermonde 行列式模 $\prod_{j \lt k} \lvert z_j - z_k\rvert$ 取极大）称为 $K$ 的 **$N$ 阶 Fekete 点**。可以证明，随着 $N \to \infty$，Fekete 点的经验测度 $\frac{1}{N}\sum_{j=1}^N \delta_{z_j^*}$ 弱收敛到 $I_0[\mu]$ 的唯一极小元！

**2. 酉随机矩阵（GUE）**：$N\times N$ 高斯酉系综（GUE）的联合特征值概率密度为

$$p_N(\lambda_1, \dots, \lambda_N) = \frac{1}{Z_N}\prod_{1\le j \lt k \le N} (\lambda_j - \lambda_k)^2 \exp\!\left(-\frac{N}{2}\sum_{j=1}^N \lambda_j^2\right) = \frac{1}{Z_N}\exp\!\left(-N^2\left[-\frac{1}{N^2}\sum_{j\ne k}\ln\lvert\lambda_j - \lambda_k\rvert + \frac{1}{N}\sum_{j=1}^N \frac{\lambda_j^2}{2}\right]\right).$$

指数括号里恰好就是外场 $Q(x) = x^2/2$ 下的对数能量泛函 $I_Q[\mu_N]$（略去对角自能项）！$N \to \infty$ 时大偏差原理把典型特征值构型死死锁在 $I_Q[\mu]$ 的唯一极小元上。

**3. 严格凸性与唯一性**：为什么平衡测度总是唯一的？关键在于对数核在零质量符号测度上的**严格正定性**。设 $\sigma = \mu_1 - \mu_2$ 是两个紧支有限能量概率测度之差，则 $\sigma(\mathbb{C}) = 0$。在无穷远处，

$$V_\sigma(w) = \int \ln\lvert w - z\rvert\,\mathrm{d}\sigma(z) = \int \ln\left\lvert 1 - \frac{z}{w}\right\rvert\,\mathrm{d}\sigma(z) = O(\lvert w\rvert^{-1}), \qquad \lvert\nabla V_\sigma(w)\rvert = O(\lvert w\rvert^{-2}).$$

在大圆盘 $B_R(0)$ 上对（经光滑磨光后的）$V_\sigma$ 做分部积分并令 $R \to \infty$（边界项 $\oint_{\partial B_R} V_\sigma \partial_r V_\sigma\,\mathrm{d}s = O(R^{-2}) \to 0$），再代入 $\Delta V_\sigma = 2\pi\sigma$，立即得到静电总场能恒等式：

$$-\iint \ln\lvert x - y\rvert\,\mathrm{d}\sigma(x)\,\mathrm{d}\sigma(y) = -\int_{\mathbb{C}} V_\sigma\,\mathrm{d}\sigma = -\frac{1}{2\pi}\int_{\mathbb{C}} V_\sigma\,\Delta V_\sigma\,\mathrm{d}A = \frac{1}{2\pi}\int_{\mathbb{R}^2} \lvert\nabla V_\sigma\rvert^2\,\mathrm{d}A \ge 0.$$

等号成立当且仅当 $\nabla V_\sigma \equiv 0$ 几乎处处成立，结合无穷远处 $V_\sigma \to 0$ 得 $V_\sigma \equiv 0$，由定理 2.2 的唯一性得 $\sigma = 0$！这直接证明了泛函 $I_Q[\mu]$ 是**严格凸**的。

现在做一阶变分导出平衡条件。设 $\mu = \mu_{\mathrm{eq}}$ 为极小元，对任意有限能量测度 $\nu \in \mathcal{P}(K)$ 与 $\varepsilon \in (0, 1)$，令 $\mu_\varepsilon = (1 - \varepsilon)\mu + \varepsilon\nu = \mu + \varepsilon(\nu - \mu)$。展开 $I_Q[\mu_\varepsilon] \ge I_Q[\mu]$ 的一阶项：

$$0 \le \frac{\mathrm{d}}{\mathrm{d}\varepsilon} I_Q[\mu_\varepsilon]\Big\rvert_{\varepsilon=0^+} = \int_K \big(Q(x) - 2V_\mu(x)\big)\,\mathrm{d}(\nu - \mu)(x).$$

令常数 $C := \int_K \big(2V_\mu(x) - Q(x)\big)\,\mathrm{d}\mu(x)$，上式等价于对一切有限能量测度 $\nu \in \mathcal{P}(K)$ 均有 $\int_K \big(2V_\mu(x) - Q(x)\big)\,\mathrm{d}\nu(x) \le C$。这就引出了势论中最核心的变分定理（这里"拟处处" q.e. 指除去一个零对数容量集，即不承载任何有限能量测度的极小集合）：

> **定理 3.3（Frostman–Gauss 平衡测度定理）**：在上述条件下，能量泛函 $I_Q[\mu]$ 在 $\mathcal{P}(K)$ 中存在**唯一**极小元 $\mu_{\mathrm{eq}}$（称为带外场 $Q$ 的**平衡测度**），其支集 $\operatorname{supp}\mu_{\mathrm{eq}}$ 为紧集；并且存在唯一常数 $C \in \mathbb{R}$（修正 Robin 常数），使如下 Euler–Lagrange 变分条件成立。反之，若某紧支有限能量概率测度 $\mu \in \mathcal{P}(K)$ 满足这两条条件，则它必等于唯一的平衡测度 $\mu_{\mathrm{eq}}$。

$$\boxed{\;\begin{aligned} 2V_{\mu_{\mathrm{eq}}}(x) - Q(x) &\le C, && \text{对拟处处 } x \in K, \\ 2V_{\mu_{\mathrm{eq}}}(x) - Q(x) &= C, && \text{对 } x \in \operatorname{supp}\mu_{\mathrm{eq}}\text{（拟处处，且在连续点处处成立）}. \end{aligned}\;}$$

物理诠释一目了然：$-2V_\mu(x) + Q(x)$ 是单位检验电荷在总场中的有效势能。静电平衡时，导体（即电荷实际分布的支集 $\operatorname{supp}\mu_{\mathrm{eq}}$）内部必为**等势体**（否则电荷会沿电势下降方向流动），且导体外的有效势能绝不低于导体内部的势能（否则电荷会漏到外面去）！

特别地，当 $Q \equiv 0$ 且 $K$ 紧时，极小能量 $V_K := I_0[\mu_{\mathrm{eq}}] = -\frac{C}{2}$ 称为 $K$ 的 **Robin 常数**，而

$$\operatorname{cap}(K) := e^{-V_K} = e^{C/2}$$

称为紧集 $K$ 的**对数容量**（logarithmic capacity，衡量集合"容纳多少电荷而不让静电势爆破"的几何尺度；例如圆盘 $\overline{D(0, R)}$ 的对数容量恰好是半径 $R$）。

### 3.4 经典算例一：区间 $[-1, 1]$ 上的反正弦平衡测度与对数容量

取 $K = [-1, 1]$ 且无外场 $Q \equiv 0$。我们要找出满足 $V_\mu(x) = \text{const}$ 于 $[-1, 1]$ 的概率测度 $\mathrm{d}\mu(x) = \rho(x)\,\mathrm{d}x$。

**第 1 步（切向电场为零）**：在 $(-1, 1)$ 上对平衡条件 $V_\mu(x) = C_0$ 求 $x$ 导数，由 Sokhotski–Plemelj 公式（2.4 节）得到奇异积分方程

$$\operatorname{Re} G_\mu(x + i0) = \mathrm{p.v.}\int_{-1}^1 \frac{\rho(t)}{x - t}\,\mathrm{d}t = 0 \qquad \big(x \in (-1, 1)\big).$$

**第 2 步（构造 Cauchy–Stieltjes 变换）**：我们需要一个在 $\mathbb{C}\setminus[-1, 1]$ 上全纯的函数 $G(z)$，满足三条性质：（i）无穷远处 $G(z) = \frac{1}{z} + O(z^{-2})$（保证总质量为 $1$）；（ii）在 $(-1, 1)$ 上界值 $G(x + i0)$ 是纯虚数且虚部为负（保证实部为零且 $\rho \ge 0$）；（iii）在端点 $\pm 1$ 处奇点可积（比 $(z \mp 1)^{-1}$ 弱）。最简洁的候选者正是平方根倒数：

$$G(z) := \frac{1}{\sqrt{z^2 - 1}},$$

其中单值分支在 $\mathbb{C}\setminus[-1, 1]$ 上选取使 $z \to \infty$ 时 $\sqrt{z^2 - 1} = z + O(z^{-1})$。

**第 3 步（核验边界值与还原密度）**：当 $z = x + i\varepsilon$（$x \in (-1, 1)$，$\varepsilon \to 0^+$）时，$z - 1 \approx (1 - x)e^{i\pi}$ 而 $z + 1 \approx (1 + x)e^{i0}$，故 $\sqrt{z^2 - 1} \to e^{i\pi/2}\sqrt{1 - x^2} = +i\sqrt{1 - x^2}$。于是

$$G(x + i0) = \frac{1}{i\sqrt{1 - x^2}} = -\frac{i}{\sqrt{1 - x^2}}.$$

其虚部给出一维**反正弦律**（arcsine distribution）：

$$\rho_{\mathrm{eq}}(x) = -\frac{1}{\pi}\operatorname{Im} G(x + i0) = \frac{1}{\pi\sqrt{1 - x^2}} \qquad \big(x \in (-1, 1)\big).$$

容易检查 $\int_{-1}^1 \frac{\mathrm{d}x}{\pi\sqrt{1 - x^2}} = \frac{1}{\pi}\big[\arcsin x\big]_{-1}^1 = 1$；而且由 Cauchy 积分公式把围道拉到无穷远，立刻验证 $G(z) = \int_{-1}^1 \frac{\rho_{\mathrm{eq}}(t)}{z - t}\,\mathrm{d}t$（利用 $G(x - i0) - G(x + i0) = \frac{2i}{\sqrt{1-x^2}} = 2\pi i\rho_{\mathrm{eq}}(x)$）。

**第 4 步（显式求出对数位势与对数容量）**：利用 $2\partial_z V_{\mu_{\mathrm{eq}}}(z) = G(z) = \frac{1}{\sqrt{z^2 - 1}} = \frac{\mathrm{d}}{\mathrm{d}z}\ln\!\big(z + \sqrt{z^2 - 1}\big)$，取实部积分得

$$V_{\mu_{\mathrm{eq}}}(z) = \ln\big\lvert z + \sqrt{z^2 - 1}\big\rvert + c.$$

令 $z \to \infty$，一方面 $V_{\mu_{\mathrm{eq}}}(z) = \int_{-1}^1 \ln\lvert z - t\rvert\,\mathrm{d}\mu_{\mathrm{eq}}(t) = \ln\lvert z\rvert + o(1)$，另一方面 $\ln\lvert z + \sqrt{z^2 - 1}\rvert = \ln\lvert 2z + O(z^{-1})\rvert = \ln\lvert z\rvert + \ln 2 + o(1)$，因此常数 $c = -\ln 2$，即

$$\boxed{\;V_{\mu_{\mathrm{eq}}}(z) = \ln\left\lvert\frac{z + \sqrt{z^2 - 1}}{2}\right\rvert \qquad (z \in \mathbb{C}).\;}$$

在区间 $[-1, 1]$ 上令 $x = \cos\theta$（$\theta \in [0, \pi]$），则 $x + \sqrt{x^2 - 1} = \cos\theta + i\sin\theta = e^{i\theta}$ 模长恒为 $1$，所以 $V_{\mu_{\mathrm{eq}}}(x) \equiv -\ln 2$ 在整个 $[-1, 1]$ 上严格为常数！由定理 3.3 的充分性，$\mathrm{d}\mu_{\mathrm{eq}}(x) = \frac{\mathrm{d}x}{\pi\sqrt{1 - x^2}}$ 确为 $[-1, 1]$ 上唯一的平衡测度。其 Robin 常数与对数容量分别为

$$V_{[-1, 1]} = I_0[\mu_{\mathrm{eq}}] = -\int_{-1}^1 (-\ln 2)\,\mathrm{d}\mu_{\mathrm{eq}}(x) = \ln 2, \qquad \operatorname{cap}([-1, 1]) = e^{-\ln 2} = \frac{1}{2}.$$

物理上，电荷因为互相排斥被尽可能挤向区间两端 $\pm 1$，所以密度在端点处发散为 $(1 - x^2)^{-1/2}$——这正是 Chebyshev 多项式零点的极限分布（详见自检问题 3）！

### 3.5 经典算例二：高斯外场与 Wigner 半圆律

现在把集合放宽到整个实轴 $K = \mathbb{R}$，并施加二次谐振子外场 $Q(x) = \frac{x^2}{2}$。外场把电荷往原点拉，而库仑排斥把电荷往两边推；最终电荷将收敛到一个有限对称区间 $[-a, a]$ 上，且在端点 $\pm a$ 处密度平滑降为零（因为没有硬墙阻挡）。

**第 1 步（由 Euler–Lagrange 方程写出预解式条件）**：假设支集为单一区间 $[-a, a]$。在 $(-a, a)$ 上对 $2V_\mu(x) - \frac{x^2}{2} = C$ 求导，得到

$$2\operatorname{Re} G_\mu(x + i0) = 2\,\mathrm{p.v.}\int_{-a}^a \frac{\rho(t)}{x - t}\,\mathrm{d}t = Q'(x) = x \qquad \big(x \in (-a, a)\big).$$

**第 2 步（用跳变结构猜解并锁定端点 $a$）**：由于 $G_\mu(x + i0)$ 的实部等于 $\frac{x}{2}$、虚部等于 $-\pi\rho(x)$（在 $\pm a$ 处为零），考虑全纯函数

$$G(z) := \frac{1}{2}\left(z - \sqrt{z^2 - a^2}\right),$$

分支选取使 $z \to \infty$ 时 $\sqrt{z^2 - a^2} = z - \frac{a^2}{2z} + O(z^{-3})$。检查无穷远渐近展开：

$$G(z) = \frac{1}{2}\left(z - \left(z - \frac{a^2}{2z} + O(z^{-3})\right)\right) = \frac{a^2}{4z} + O(z^{-3}).$$

为了使总质量 $\mu(\mathbb{R}) = \lim_{z\to\infty} z G(z) = 1$，必须取

$$\frac{a^2}{4} = 1 \implies a = 2!$$

**第 3 步（Sokhotski–Plemelj 还原 Wigner 半圆律）**：令 $a = 2$，在 $x \in (-2, 2)$ 上取上半平面极限 $\sqrt{(x + i0)^2 - 4} = +i\sqrt{4 - x^2}$，得

$$G_{\mathrm{sc}}(x + i0) = \frac{x}{2} - i\frac{\sqrt{4 - x^2}}{2}.$$

于是实部恰好为 $\frac{x}{2} = \frac{1}{2}Q'(x)$，虚部立刻给出 **Wigner 半圆律**（semicircle law）：

$$\boxed{\;\mathrm{d}\mu_{\mathrm{sc}}(x) = \frac{\sqrt{4 - x^2}}{2\pi}\,\mathbf{1}_{[-2, 2]}(x)\,\mathrm{d}x.\;}$$

验证归一化：令 $x = 2\cos\theta$（$\theta \in [0, \pi]$），则 $\frac{\sqrt{4 - x^2}}{2\pi}\,\mathrm{d}x = \frac{2}{\pi}\sin^2\theta\,\mathrm{d}\theta$，积分显然为 $1$。

**第 4 步（验证支集外的变分不等式）**：要严格证明 $\mu_{\mathrm{sc}}$ 就是定理 3.3 所保证的全局平衡测度，不仅要检查 $[-2, 2]$ 内 $2V_{\mathrm{sc}}(x) - \frac{x^2}{2} = C$，还必须验证区间**外** $\lvert x\rvert \gt 2$ 满足 $2V_{\mathrm{sc}}(x) - \frac{x^2}{2} \le C$！

在 $x \gt 2$ 上，$V_{\mathrm{sc}}'(x) = G_{\mathrm{sc}}(x) = \frac{1}{2}(x - \sqrt{x^2 - 4})$，所以

$$\frac{\mathrm{d}}{\mathrm{d}x}\left(2V_{\mathrm{sc}}(x) - \frac{x^2}{2}\right) = 2G_{\mathrm{sc}}(x) - x = -\sqrt{x^2 - 4} \lt 0 \qquad (x \gt 2).$$

由偶对称性，在 $x \lt -2$ 上该导数为 $+\sqrt{x^2 - 4} \gt 0$。故函数 $2V_{\mathrm{sc}}(x) - \frac{x^2}{2}$ 在 $[-2, 2]$ 上保持极大常数 $C$，而在区间外严格单调下降！进一步，在 $x = 2\cosh\theta \ge 2$（$\theta \ge 0$）上积分 $G_{\mathrm{sc}}(x)\,\mathrm{d}x = (1 - e^{-2\theta})\,\mathrm{d}\theta$，配合无穷远渐近 $V_{\mathrm{sc}}(x) = \ln x + o(1) = \theta + o(1)$，可显式求出对数位势：

$$V_{\mathrm{sc}}(x) = \begin{cases} \dfrac{x^2}{4} - \dfrac{1}{2}, & \lvert x\rvert \le 2, \\ \theta + \dfrac{1}{2}e^{-2\theta}, & \lvert x\rvert = 2\cosh\theta \gt 2, \end{cases}$$

其中 $C = 2V_{\mathrm{sc}}(2) - 2 = -1$。至此，定理 3.3 的全部条件得到 100% 严格验证！

**跨领域统一图景**：同一个半圆测度 $\frac{\sqrt{4 - x^2}}{2\pi}\,\mathrm{d}x$ 同时统治了三大数学物理对象——（i）GUE 随机矩阵特征值的全局谱密度；（ii）经标度 $x_j / \sqrt{2N}$ 后的 $N$ 次 Hermite 正交多项式 $H_N$ 的零点分布；（iii）椭圆曲线 Frobenius 迹的 **Sato–Tate 半圆律**（经 $x = 2\cos\theta$ 变为 $\mathrm{SU}(2)$ 共轭类上的 Haar 测度 $\frac{2}{\pi}\sin^2\theta\,\mathrm{d}\theta$，详见[数论 08s2](../../number-theory/docs/08s2-langlands-group-rankin-selberg-converse-sato-tate.md)）。

---

## 4. 辐角原理、Rouché 定理与定量复零点计数

对数位势理论（第 2–3 节）极其擅长确定宏观极限测度 $\mu$，但在研究有限大 $L$ 时个别零点的精确位置（特别是多条相近直线上的零点配对）时，弱收敛存在本质盲区。本节引入复分析的硬核离散计数工具——辐角原理与 Rouché 定理，把宏观的渐近位势信息转化为微观的**整数零点锁死**与**指数精度定位**。

### 4.1 辐角原理、Rouché 定理与 Hurwitz 定理

> **定理 4.1（辐角原理，Argument Principle）**：设 $\gamma$ 是复平面上一条分段光滑、正向（逆时针）定向的简单闭围道，其内部区域记为 $\Omega$。设函数 $f$ 在包含 $\overline{\Omega}$ 的开集上亚纯，且在边界 $\gamma$ 上**既无零点也无极点**。记 $N_\gamma(f)$ 与 $P_\gamma(f)$ 分别为 $f$ 在 $\Omega$ 内的零点个数与极点个数（均按重数计）。则

$$\boxed{\;N_\gamma(f) - P_\gamma(f) = \frac{1}{2\pi i}\oint_\gamma \frac{f'(z)}{f(z)}\,\mathrm{d}z = \frac{1}{2\pi}\Delta_\gamma \arg f(z),\;}$$

其中 $\Delta_\gamma \arg f(z)$ 表示沿 $\gamma$ 绕行一周时 $\arg f(z)$ 连续分支的总增量（即 $f(\gamma)$ 绕原点的卷绕数乘以 $2\pi$）。

**证明**：考察对数导数 $g(z) := \frac{f'(z)}{f(z)}$。在 $f$ 的每一个非零全纯点处 $g$ 全纯。若 $z_0 \in \Omega$ 是 $f$ 的 $m$ 阶零点（$m \ge 1$），则局部写作 $f(z) = (z - z_0)^m h(z)$（$h$ 全纯且 $h(z_0) \ne 0$），从而

$$\frac{f'(z)}{f(z)} = \frac{m}{z - z_0} + \frac{h'(z)}{h(z)},$$

故 $g$ 在 $z_0$ 处为简单极点，留数恰好为 $+m$。同理，若 $z_0$ 是 $f$ 的 $p$ 阶极点，写作 $f(z) = (z - z_0)^{-p} h(z)$，则 $g$ 在 $z_0$ 处为简单极点，留数恰好为 $-p$。应用留数定理立得 $\frac{1}{2\pi i}\oint_\gamma \frac{f'}{f}\,\mathrm{d}z = N_\gamma(f) - P_\gamma(f)$。又在 $\gamma$ 的每一小段上 $\frac{f'}{f}\,\mathrm{d}z = \mathrm{d}(\ln\lvert f\rvert) + i\,\mathrm{d}(\arg f)$，绕闭曲线一周后单值实部 $\ln\lvert f\rvert$ 的总增量为 $0$，故该积分等于 $\frac{1}{2\pi}\Delta_\gamma \arg f$。证毕。

（对比[第 4 章](./04-advanced-complex-analysis-tools.md)：Jensen 公式与 Littlewood 引理积分的是 $\ln\lvert f\rvert$ 的边界值，给出零点到边界距离的加权和；辐角原理积分的是其调和共轭 $\arg f$ 的边界增量，直接给出精确的整数计数！）

辐角原理最强大的推论是把微扰下的零点个数彻底锁死的 Rouché 定理：

> **定理 4.2（Rouché 定理）**：设 $f, g$ 在包含 $\overline{\Omega}$ 的开集上全纯（$\partial\Omega = \gamma$ 为正向简单闭围道）。若在整条边界 $\gamma$ 上严格成立 $\lvert g(z)\rvert \lt \lvert f(z)\rvert$（$\forall z \in \gamma$），则 $f$ 与 $f + g$ 在 $\Omega$ 内的零点个数（计重数）严格相等：$N_\gamma(f + g) = N_\gamma(f)$。

**证明（同伦连续性法）**：对参数 $t \in [0, 1]$，构造单参数全纯函数族 $h_t(z) := f(z) + t g(z)$。对任意 $z \in \gamma$ 与 $t \in [0, 1]$，由反向三角不等式

$$\lvert h_t(z)\rvert \ge \lvert f(z)\rvert - t\lvert g(z)\rvert \ge \lvert f(z)\rvert - \lvert g(z)\rvert \gt 0.$$

因此 $h_t$ 在紧集 $\gamma$ 上一致远离 $0$。由辐角原理，

$$N(t) := N_\gamma(h_t) = \frac{1}{2\pi i}\oint_\gamma \frac{f'(z) + t g'(z)}{f(z) + t g(z)}\,\mathrm{d}z$$

是 $t \in [0, 1]$ 上的连续函数，同时又只能取整数值！区间 $[0, 1]$ 连通，故 $N(t)$ 必为常数，即 $N_\gamma(f + g) = N(1) = N(0) = N_\gamma(f)$。证毕。

立刻可得 **Hurwitz 定理**：若一列全纯函数 $f_n$ 在区域 $D$ 上内闭一致收敛到非恒为零的全纯函数 $f$，则对 $f$ 的任意 $m$ 阶零点 $z_0 \in D$ 和任意充分小半径 $r \gt 0$（使 $\overline{D(z_0, r)} \subset D$ 且 $f$ 在 $\partial D(z_0, r)$ 上非零），对一切充分大的 $n$ 有 $\sup_{\partial D(z_0, r)} \lvert f_n - f\rvert \lt \inf_{\partial D(z_0, r)} \lvert f\rvert$，故由 Rouché 定理 $f_n$ 在 $D(z_0, r)$ 内恰有 $m$ 个零点。

### 4.2 指数精度零点定位原理（为什么误差能压到 $e^{-cL}$？）

在 Bethe ansatz 与量子可积系统中，人们常常面临如下形式的渐近量化方程：

$$1 + \Psi_L(w) = r_L(w), \qquad \Psi_L(w) := e^{iL\phi(w)},$$

其中 $L \gg 1$ 是系统尺度，相位函数 $\phi(w)$ 在实区间 $I$ 的固定复邻域 $U$ 内全纯、在 $I$ 上取实值且导数有严格正下界 $\phi'(x) \ge c_0 \gt 0$，而余项 $r_L(w)$ 在 $U$ 内全纯并满足**指数衰减上界**

$$\lvert r_L(w)\rvert \le C e^{-\gamma L} \qquad (\gamma \gt 0).$$

理想未微扰方程 $1 + e^{iL\phi(w)} = 0$ 在 $I$ 上给出一串等相位候选网格点 $x_k$：

$$L\phi(x_k) = (2k + 1)\pi \qquad (k \in \mathbb{Z}),$$

相邻候选点的间距约为 $\Delta x_k \approx \frac{2\pi}{L\phi'(x_k)} = O(1/L)$。一个乍看令人惊讶的事实是：尽管相邻零点间距只有 $O(1/L)$，每个真实零点 $w_k$ 偏离候选网格点 $x_k$ 的误差却不是 $O(1/L)$，而是**指数小**的 $O(e^{-\gamma L})$！其背后的数学机制正是微小圆周上的定量 Rouché 估计。

> **命题 4.3（指数精度 Rouché 定位原理）**：沿用上述假设，记 $M_1 := \sup_{U} \lvert\phi'\rvert$，$M_2 := \sup_{U} \lvert\phi''\rvert$。设 $x_k \in I$ 满足 $1 + e^{iL\phi(x_k)} = 0$ 且 $\overline{D(x_k, \delta)} \subset U$。取小圆周 $\Gamma_k = \{w \colon \lvert w - x_k\rvert = \delta\}$，其中半径选为 $\delta = e^{-h_L}$，指数 $h_L$ 满足 $0 \lt h_L \lt \gamma L$、$L e^{-h_L} \to 0$ 且 $L e^{\gamma L - h_L} \to +\infty$（例如取 $h_L = \frac{\gamma}{2}L$，或紧贴阈值取 $\delta = \frac{8C}{c_0 L}e^{-\gamma L}$）。则对一切充分大的 $L$，方程 $1 + e^{iL\phi(w)} = r_L(w)$ 在开圆盘 $D(x_k, \delta)$ 内**恰存在唯一一个简单零点** $w_k$，满足

$$\boxed{\;\lvert w_k - x_k\rvert \lt \delta = e^{-h_L}\quad \big(\text{最紧可达 } O(L^{-1}e^{-\gamma L})\big).\;}$$

**证明**：令主项 $f(w) := 1 + e^{iL\phi(w)}$，微扰项 $g(w) := -r_L(w)$。

**第 1 步（主项在 $\Gamma_k$ 上的一阶泰勒下界）**：因为 $e^{iL\phi(x_k)} = -1$，记 $\zeta(w) := iL\big(\phi(w) - \phi(x_k)\big)$，则

$$f(w) = 1 - e^{\zeta(w)}.$$

在 $\overline{D(x_k, \delta)}$ 上做带 Lagrange/积分余项的泰勒展开：$\phi(w) - \phi(x_k) = \phi'(x_k)(w - x_k) + E_2(w)$，其中 $\lvert E_2(w)\rvert \le \frac{M_2}{2}\lvert w - x_k\rvert^2$。当 $L\delta \to 0$ 时，对充分大的 $L$，在 $\overline{D(x_k, \delta)}$ 上同时有 $\delta \le \frac{c_0}{M_2}$ 与 $\lvert\zeta(w)\rvert \le L\left(M_1\delta + \frac{M_2}{2}\delta^2\right) \le \frac{1}{2}$。

在复平面圆盘 $\lvert\zeta\rvert \le \frac{1}{2}$ 上，利用级数余项界 $\sum_{m=2}^\infty \frac{1}{m!} = e - 2 \lt 1$：

$$\lvert 1 - e^\zeta + \zeta\rvert = \left\lvert \sum_{m=2}^\infty \frac{\zeta^m}{m!}\right\rvert \le \lvert\zeta\rvert^2 \sum_{m=2}^\infty \frac{1}{m!} \lt \lvert\zeta\rvert^2 \le \frac{1}{2}\lvert\zeta\rvert.$$

由反向三角不等式，在 $\Gamma_k$（$\lvert w - x_k\rvert = \delta$）上：

$$\lvert f(w)\rvert = \lvert 1 - e^{\zeta(w)}\rvert \ge \frac{1}{2}\lvert\zeta(w)\rvert \ge \frac{1}{2}L\left(c_0\delta - \frac{M_2}{2}\delta^2\right) \ge \frac{c_0}{4}L\delta.$$

**第 2 步（确认 $f$ 在 $D(x_k, \delta)$ 内恰有唯一零点）**：注意到 $f_0(w) := -iL\phi'(x_k)(w - x_k)$ 在 $D(x_k, \delta)$ 内显然恰有唯一简单零点 $x_k$。在 $\Gamma_k$ 上估算 $f - f_0$：

$$\lvert f(w) - f_0(w)\rvert \le \lvert 1 - e^{\zeta} + \zeta\rvert + L\lvert E_2(w)\rvert \le \lvert\zeta\rvert^2 + \frac{M_2}{2}L\delta^2 \lt c_0 L\delta = \lvert f_0(w)\rvert$$

（只要 $L\delta$ 足够小）。由 Rouché 定理立得 $N_{\Gamma_k}(f) = N_{\Gamma_k}(f_0) = 1$（也可直接由 $\lvert\zeta(w)\rvert \le 1/2 \lt 2\pi$ 看到 $e^{\zeta(w)} = 1$ 只有 $\zeta(w) = 0$，且 $\phi(w) - \phi(x_k) = 0$ 在 $\delta \lt c_0/M_2$ 内唯一解为 $x_k$）。

**第 3 步（比较主项与指数小余项）**：在 $\Gamma_k$ 上，

$$\lvert g(w)\rvert = \lvert r_L(w)\rvert \le C e^{-\gamma L}, \qquad \lvert f(w)\rvert \ge \frac{c_0}{4}L e^{-h_L}.$$

因为 $L e^{\gamma L - h_L} \to +\infty$，对充分大的 $L$ 严格有 $\lvert g(w)\rvert \lt \lvert f(w)\rvert$（$\forall w \in \Gamma_k$）。再次应用 Rouché 定理，得

$$N_{\Gamma_k}(f + g) = N_{\Gamma_k}(f) = 1.$$

于是 $1 + \Psi_L(w) - r_L(w) = 0$ 在 $D(x_k, \delta)$ 内存在唯一解 $w_k$。证毕。

这段推导的几何直觉十分锋利：振荡相位因子 $e^{iL\phi(w)}$ 在候选零点 $x_k$ 处的导数斜率高达 $O(L)$，像一口极其陡峭的 V 形锥槽；因此哪怕把小圆半径缩到指数级 $\delta = e^{-h_L}$，槽壁高度 $L\delta$ 仍然远超指数级微扰 $e^{-\gamma L}$，Rouché 定理便把真实零点牢牢卡死在锥底。

### 4.3 为何单靠弱收敛无法给出精确配对（两排点反例）

回到物理动机：在 XXZ 自旋链的弦假设中，一个 $2$-弦由一对共轭复根 $x \pm ia$ 组成（实部完全一致，或至多差指数小量 $e^{-cL}$）。假设我们已经通过第 2–3 节的对数位势方法证明：经验零点测度 $\mu_L$ 弱收敛到两条水平线 $\operatorname{Im} w = \pm a$ 上具有相同密度 $\rho(x)$ 的测度！这足以证明上下两排根能一一配对成 $2$-弦吗？

**绝对不行！** 下面的初等反例把弱收敛的盲区暴露得淋漓尽致。

固定 $a \gt 0$。对每个正整数 $L$，在矩形 $[0, 2] \times \{-a, +a\}$ 上构造两组各含 $2L$ 个点的零点构型：

- **对齐构型**（真正的 $2$-弦）：上排点位于 $\frac{j}{L} + ia$，下排点位于 $\frac{j}{L} - ia$（$j = 1, \dots, L$），经验测度为

$$\mu_L^{(1)} := \frac{1}{2L}\sum_{j=1}^L \left(\delta_{j/L + ia} + \delta_{j/L - ia}\right).$$

- **半格错位构型**（完全无法配成 $2$-弦）：上排整体右移半个格距 $\frac{1}{2L}$，下排不动，经验测度为

$$\mu_L^{(2)} := \frac{1}{2L}\sum_{j=1}^L \left(\delta_{(j + 1/2)/L + ia} + \delta_{j/L - ia}\right).$$

不难检验以下两条截然相反的事实：

**1. 宏观弱极限完全相同**：对任意有界连续函数 $f \in C_b(\mathbb{C})$，它在紧集 $K_0 = [0, 2] \times \{-a, +a\}$ 上一致连续。记 $f$ 在 $K_0$ 上的连续模为 $\omega_f(\eta) := \sup\{\lvert f(u) - f(v)\rvert \colon u, v \in K_0,\, \lvert u - v\rvert \le \eta\}$，则

$$\left\lvert \int_{\mathbb{C}} f\,\mathrm{d}\mu_L^{(1)} - \int_{\mathbb{C}} f\,\mathrm{d}\mu_L^{(2)}\right\rvert \le \frac{1}{2L}\sum_{j=1}^L \left\lvert f\!\left(\frac{j}{L} + ia\right) - f\!\left(\frac{j + 1/2}{L} + ia\right)\right\rvert \le \frac{1}{2}\omega_f\!\left(\frac{1}{2L}\right) \longrightarrow 0.$$

由黎曼和极限，二者弱收敛到**完全相同**的极限测度 $\mu = \frac{1}{2}\big(\mathrm{d}x\Big\rvert_{[0,1]}\otimes\delta_{+ia} + \mathrm{d}x\Big\rvert_{[0,1]}\otimes\delta_{-ia}\big)$；甚至在两条直线之外，它们的对数位势之差也只有 $O(1/L)$！

**2. 微观配对截然不同**：在 $\mu_L^{(1)}$ 中，每个上排点与正下方点配对的实部偏差严格为 $0$。然而在 $\mu_L^{(2)}$ 中，任取上排点 $u_j = \frac{j + 1/2}{L} + ia$ 与下排点 $v_k = \frac{k}{L} - ia$（$1 \le j, k \le L$），它们的实部之差为

$$\lvert \operatorname{Re} u_j - \operatorname{Re} v_k\rvert = \frac{\lvert 2(j - k) + 1\rvert}{2L} \ge \frac{1}{2L},$$

因为任意整数的 $2$ 倍加 $1$ 必为非零奇数！所以**不存在任何跨排一一配对**使实部偏差小于 $\frac{1}{2L}$（更谈不上指数小误差 $e^{-cL}$；甚至连 $1/(4L)$ 都做不到）。

这个反例揭示了一条普遍原理：测度弱收敛（以及对数位势在 $O(1)$ 尺度上的收敛）对 $O(1/L)$ 级别的相位/格距平移是**完全盲视**的。要想区分对齐构型与错位构型、并把零点以 $e^{-cL}$ 精度配成弦，必须动用相位敏感的**辐角原理**！

### 4.4 共同围道上的多平移零点分配（Argument Principle Matching）

如何把两排（或 $n$ 排）不同虚部高度的根锁定在**同一个实部中心**上，并保证整个多项式 $Q(w)$ 的所有根被无重复、无遗漏地分配到各个弦里？这就是 Li–Batchelor（`arXiv:2612.46352`, §6 与 Appendix A）发展出来的**共同围道多平移匹配**方法。我们可以将其精髓提炼为清晰的四步框架：

**第 1 步（垂直平移到同一条实轴）**：设一条拟议的 $n$-弦由虚部高度为 $\theta_1, \theta_2, \dots, \theta_n$ 的 $n$ 个根组成（例如在各向异性参数 $\eta \gt 0$ 的 XXZ 链中，$\theta_k = \frac{n + 1 - 2k}{2}\eta$）。对同一个 Baxter 多项式 $Q(w)$，构造 $n$ 个垂直平移版本：

$$Q_k(w) := Q(w + i\theta_k) \qquad (k = 1, \dots, n).$$

于是，"$Q$ 存在一条中心在 $x_0 \in \mathbb{R}$、精度为 $\delta$ 的 $n$-弦"这一几何命题，等价于：**这 $n$ 个平移多项式 $Q_1, Q_2, \dots, Q_n$ 在同一个实轴小圆盘 $D(x_0, \delta)$ 内同时各自拥有一个零点！**

**第 2 步（在共同围道上写下比值的辐角变化）**：任取一条包围实轴上某段（或包围候选中心 $x_0$）的小闭围道 $\gamma$，使各 $Q_k$ 在 $\gamma$ 上皆无零点。对任意两层 $k, \ell$，同时应用辐角原理（定理 4.1）：

$$N_\gamma(Q_k) - N_\gamma(Q_\ell) = \frac{1}{2\pi}\Delta_\gamma \arg\!\left(\frac{Q_k(w)}{Q_\ell(w)}\right).$$

关键在于：来自宏观对数位势理论（第 2–3 节）的估计与 $T$-$Q$ 关系，给出的恰恰是移位比值 $\frac{Q(w + i\theta_k)}{Q(w + i\theta_\ell)}$ 在围道 $\gamma$ 上的显式渐近表达式，误差为指数小量 $O(e^{-\gamma L})$！而等式左端 $N_\gamma(Q_k) - N_\gamma(Q_\ell)$ 是一个**精确整数**！只要围道上的相位误差严格小于 $2\pi$（实际上小到 $O(e^{-\gamma L})$），整数刚性就彻底消除了所有渐近误差，把 $N_\gamma(Q_k) - N_\gamma(Q_\ell)$ 钉死为精确整数（在非退化弦中心处即为 $0$，保证上下层在该小围道内的零点数严格相等）！

**第 3 步（由 $T$-$Q$ 方程触发指数精度 Rouché 锁定）**：进一步，在 $T$-$Q$ 方程（即 Bethe 方程的分母清零形式）中，围绕每个候选中心 $x_j$ 的小圆周 $\Gamma_j = \partial D(x_j, \delta)$（$\delta = e^{-h_L}$）上，移位比值的乘积化为命题 4.3 的标准型 $1 + e^{iL\phi_n(w)} = r_L(w)$（其中余项 $\lvert r_L\rvert \le C e^{-\gamma L}$ 由 §5 的对数位势差严格控制）。应用命题 4.3，不仅确定小圆盘内恰好有解，而且把各层平移多项式 $Q_k$ 在**同一个圆盘** $D(x_j, \delta)$ 内的零点逐一锁死，直接排除了 4.3 节中的半格错位反例！

**第 4 步（无冲突全局分配与总根数守恒）**：由于各候选中心间距为 $O(1/L)$ 而锁定半径仅为 $\delta = e^{-h_L} \ll 1/L$，同一弦族的锁定圆盘彼此严格不相交；对于不同长度 $n$ 的弦（它们在相同实部可能共享某些虚部高度 $\theta_k$），利用共同围道上各 $Q_k$ 的零点数**整数可加性**与不等式链（追踪每次跨越弦线时总零点数的精确增减，并与多项式总次数 $\deg Q = M$ 核对），便可将 $Q(w)$ 的全部 $M$ 个根无重复、无遗漏地分配到互不相交的弦中，且每一颗根的偏离都被压制在指数级 $O(e^{-h_L})$ 以内。

下面用一张对照表总结本章两大工具层的分工与互补关系：

| 维度 | 宏观层：对数位势与平衡测度（第 2–3 节） | 微观层：辐角原理与共同围道匹配（第 4 节） |
| :--- | :--- | :--- |
| 核心对象 | 归一化对数模 $V_\mu(w) = \frac{1}{L}\ln\lvert Q(w)\rvert$（实部） | 相位增量 $\Delta_\gamma \arg Q_k(w)$ 与比值 $Q_k/Q_\ell$（虚部） |
| 核心方程 | 分布 Poisson 方程 $\Delta V_\mu = 2\pi\mu$ 与法向跳变 $2\pi\rho$ | 辐角原理 $N_\gamma - P_\gamma = \frac{1}{2\pi}\Delta_\gamma\arg f$ 与 Rouché 定理 |
| 空间分辨尺度 | 宏观 $O(1)$ 与弱收敛（对 $O(1/L)$ 平移盲视） | 微观逐根定位，精度可达指数级 $O(e^{-h_L})$ |
| 核心产出 | 确定零点聚集曲线（弦线）与宏观平衡密度 $\rho_n(x)$ | 锁定跨层精确配对、无冲突分配全套根并给出指数偏差界 |
| 典型应用 | Chebyshev 反正弦律、Wigner 半圆律、Li–Batchelor §5 | 量子化根定位、排除半格错位、Li–Batchelor §6 与 Appendix A |

---

## 小结

1. **复零点即二维点电荷**：归一化对数模 $V_{\mu_N}(w) = \frac{1}{N}\ln\lvert Q(w)\rvert$ 是满足分布 Poisson 方程 $\Delta V_\mu = 2\pi\mu$ 的次调和函数，因此极限位势唯一决定宏观零点分布；跨光滑曲线的法向导数跳变 $\partial_y V\Big\rvert_{0^+} - \partial_y V\Big\rvert_{0^-} = 2\pi\rho(x)$ 与 Sokhotski–Plemelj 公式 $\rho(x) = -\frac{1}{\pi}\operatorname{Im} G_\mu(x + i0)$ 是还原一维零点线密度的标准手术刀。
2. **能量变分选出唯一平衡测度**：在紧集或约束外场下，经验零点测度由 Helly–Prokhorov 紧性存在弱收敛子列；虽然支集内部位势只有上半连续包络与 $L^1_{\mathrm{loc}}$ 收敛，但对数能量泛函 $I_Q[\mu]$ 的严格凸性保证唯一平衡测度 $\mu_{\mathrm{eq}}$ 由 Frostman 等势条件 $2V_\mu - Q \le C$（支集上取等）唯一刻画，亲手解出 $[-1, 1]$ 上的 Chebyshev 反正弦律（$\operatorname{cap}([-1, 1]) = 1/2$）与高斯外场下的 Wigner 半圆律。
3. **宏观密度到微观配对的最后一步**：两排半格错位点反例说明弱收敛无法保证零点跨排配对；必须借助辐角原理的整数刚性、Rouché 定理在 $\delta = e^{-h_L}$ 小圆上的指数精度锁定，以及平移多项式 $Q(w + i\theta_k)$ 在共同围道上的零点计数比较，才能严格完成无冲突的逐根定位与配对（直通[热统第 29 章](../../thermal-physics/docs/29-string-hypothesis-tba-yang-yang-qtm.md)）。

---

## 自检问题

**1.** 用 Green 第二恒等式完整证明：在二维广义函数空间 $\mathcal{D}'(\mathbb{R}^2)$ 中，对任意固定点 $z \in \mathbb{C}$，成立分布基本解恒等式 $\Delta_w \ln\lvert w - z\rvert = 2\pi\delta_z$。（注意写清局部可积性、控制收敛换序与内边界外法向符号。）

<details markdown="1">
<summary>点击显示答案</summary>

由平移不变性，令 $w' = w - z$，只需证明 $z = 0$ 的情形，即对 $u(w) = \ln\lvert w\rvert$ 与任意检验函数 $\varphi \in C_c^\infty(\mathbb{R}^2)$，有

$$\int_{\mathbb{R}^2} \ln\lvert w\rvert\,\Delta\varphi(w)\,\mathrm{d}A(w) = 2\pi\varphi(0).$$

**第 1 步（局部可积性与挖去小圆盘）**：选取 $R \gt 0$ 使 $\operatorname{supp}\varphi \subset B_R(0)$。在极坐标下 $\int_{B_R(0)} \lvert\ln\lvert w\rvert\rvert\,\mathrm{d}A = 2\pi\int_0^R r\lvert\ln r\rvert\,\mathrm{d}r \lt \infty$，故 $u\,\Delta\varphi \in L^1(\mathbb{R}^2)$。令 $\Omega_\varepsilon = B_R(0)\setminus \overline{B_\varepsilon(0)}$（$0 \lt \varepsilon \lt R$），由 Lebesgue 控制收敛定理，

$$\langle \Delta u, \varphi\rangle = \int_{B_R(0)} u\,\Delta\varphi\,\mathrm{d}A = \lim_{\varepsilon\to 0^+} \int_{\Omega_\varepsilon} u\,\Delta\varphi\,\mathrm{d}A.$$

**第 2 步（在 $\Omega_\varepsilon$ 上应用 Green 第二恒等式）**：在 $\Omega_\varepsilon$ 上 $u = \ln r$ 光滑，且

$$\Delta u = \frac{1}{r}\frac{\partial}{\partial r}\!\left(r\frac{\partial}{\partial r}\ln r\right) = \frac{1}{r}\frac{\partial}{\partial r}(1) = 0.$$

由 Green 第二恒等式，

$$\int_{\Omega_\varepsilon} u\,\Delta\varphi\,\mathrm{d}A = \int_{\Omega_\varepsilon} (u\,\Delta\varphi - \varphi\,\Delta u)\,\mathrm{d}A = \oint_{\partial\Omega_\varepsilon} \left(u\frac{\partial\varphi}{\partial n} - \varphi\frac{\partial u}{\partial n}\right)\mathrm{d}s.$$

因为 $\varphi$ 在 $\partial B_R(0)$ 附近恒为零，外边界积分为 $0$。在内边界 $\partial B_\varepsilon(0)$ 上，$\Omega_\varepsilon$ 的**外法向**指向圆心，故 $\frac{\partial}{\partial n} = -\frac{\partial}{\partial r}$，而 $\mathrm{d}s = \varepsilon\,\mathrm{d}\theta$。代入 $\frac{\partial u}{\partial r}\Big\rvert_{r=\varepsilon} = \frac{1}{\varepsilon}$：

$$\int_{\Omega_\varepsilon} u\,\Delta\varphi\,\mathrm{d}A = \int_0^{2\pi} \left(-\ln\varepsilon \cdot \frac{\partial\varphi}{\partial r}(\varepsilon e^{i\theta}) + \frac{1}{\varepsilon}\varphi(\varepsilon e^{i\theta})\right)\varepsilon\,\mathrm{d}\theta = -\varepsilon\ln\varepsilon \int_0^{2\pi} \frac{\partial\varphi}{\partial r}(\varepsilon e^{i\theta})\,\mathrm{d}\theta + \int_0^{2\pi} \varphi(\varepsilon e^{i\theta})\,\mathrm{d}\theta.$$

**第 3 步（取 $\varepsilon \to 0^+$）**：由于 $\varphi \in C_c^\infty(\mathbb{R}^2)$，梯度有界 $\lvert\partial_r\varphi\rvert \le \lVert\nabla\varphi\rVert_\infty$，第一项绝对值 $\le 2\pi\varepsilon\lvert\ln\varepsilon\rvert\lVert\nabla\varphi\rVert_\infty \to 0$。第二项由 $\varphi$ 在 $0$ 处的连续性满足 $\sup_{\theta} \lvert\varphi(\varepsilon e^{i\theta}) - \varphi(0)\rvert \to 0$，因此

$$\lim_{\varepsilon\to 0^+} \int_0^{2\pi} \varphi(\varepsilon e^{i\theta})\,\mathrm{d}\theta = 2\pi\varphi(0).$$

从而 $\langle \Delta_w \ln\lvert w - z\rvert, \varphi\rangle = 2\pi\varphi(z) = \langle 2\pi\delta_z, \varphi\rangle$。

</details>

**2.** 对实轴区间 $[-1, 1]$ 上的均匀线密度 $\rho(x) = \mathbf{1}_{[-1, 1]}(x)$，显式计算其对数位势 $V(x + iy) = \int_{-1}^1 \ln\lvert x + iy - t\rvert\,\mathrm{d}t$ 的法向偏导数 $\partial_y V(x + iy) = \int_{-1}^1 \frac{y}{(x - t)^2 + y^2}\,\mathrm{d}t$，并分 $\lvert x\rvert \lt 1$、$\lvert x\rvert \gt 1$ 与端点 $x = \pm 1$ 三种情形取 $y \to 0^\pm$，验证跳变公式 $\partial_y V\Big\rvert_{y=0^+} - \partial_y V\Big\rvert_{y=0^-} = 2\pi\rho(x)$。

<details markdown="1">
<summary>点击显示答案</summary>

对任意 $y \ne 0$，在积分号下关于 $y$ 求导得

$$\frac{\partial V}{\partial y}(x + iy) = \int_{-1}^1 \frac{y}{(x - t)^2 + y^2}\,\mathrm{d}t.$$

作变量替换 $u = \frac{t - x}{y}$（注意 $\mathrm{d}t = y\,\mathrm{d}u$，而无论 $y \gt 0$ 还是 $y \lt 0$，都有 $\frac{y\,\mathrm{d}t}{(t - x)^2 + y^2} = \frac{\mathrm{d}u}{u^2 + 1}$！），精确积分出原函数：

$$\frac{\partial V}{\partial y}(x + iy) = \left[\arctan\!\left(\frac{t - x}{y}\right)\right]_{t=-1}^{t=1} = \arctan\!\left(\frac{1 - x}{y}\right) - \arctan\!\left(\frac{-1 - x}{y}\right) = \arctan\!\left(\frac{1 - x}{y}\right) + \arctan\!\left(\frac{1 + x}{y}\right).$$

（也可直接从复对数角度确认：$\partial_y V = -\operatorname{Im} G(x+iy) = -\operatorname{Im} \ln\frac{x+iy+1}{x+iy-1}$，正好等于线段 $[-1, 1]$ 对观测点 $x + iy$ 张成的有向视角！）

下面分三种情形取 $y \to 0^+$ 与 $y \to 0^-$：

**情形 1（$\lvert x\rvert \lt 1$）**：此时 $1 - x \gt 0$ 且 $1 + x \gt 0$。
- 当 $y \to 0^+$ 时，$\frac{1 - x}{y} \to +\infty$，$\frac{1 + x}{y} \to +\infty$，故 $\partial_y V(x + iy) \to \frac{\pi}{2} + \frac{\pi}{2} = +\pi$。
- 当 $y \to 0^-$ 时，$\frac{1 - x}{y} \to -\infty$，$\frac{1 + x}{y} \to -\infty$，故 $\partial_y V(x + iy) \to -\frac{\pi}{2} - \frac{\pi}{2} = -\pi$。

因此跳变为 $(+\pi) - (-\pi) = 2\pi = 2\pi\rho(x)$，与定理 2.3 完全吻合。

**情形 2（$\lvert x\rvert \gt 1$）**：此时 $1 - x$ 与 $1 + x$ 异号（例如 $x \gt 1$ 时 $1 - x \lt 0 \lt 1 + x$）。
- 当 $y \to 0^+$ 时，两项分别趋于 $-\frac{\pi}{2}$ 与 $+\frac{\pi}{2}$，和为 $0$。
- 当 $y \to 0^-$ 时，两项分别趋于 $+\frac{\pi}{2}$ 与 $-\frac{\pi}{2}$，和仍为 $0$。

因此跳变为 $0 - 0 = 0 = 2\pi\rho(x)$（线段外无电荷，位势光滑调和）。

**情形 3（端点 $x = \pm 1$）**：以 $x = 1$ 为例，$1 - x = 0$ 而 $1 + x = 2 \gt 0$，于是
- $y \to 0^+$ 时，$\partial_y V(1 + iy) = 0 + \arctan(2/y) \to +\frac{\pi}{2}$；
- $y \to 0^-$ 时，$\partial_y V(1 + iy) \to -\frac{\pi}{2}$。

跳变为 $\pi = 2\pi\cdot\frac{\rho(1^-) + \rho(1^+)}{2}$，恰好取左右极限平均值——正如 Fourier/Poisson 核在第一类间断点处的经典收敛规律！

</details>

**3.** 设 $T_n(x) = \cos(n\arccos x)$ 为第 $n$ 阶第一类 Chebyshev 多项式，其 $n$ 个单零点为 $x_k = \cos\frac{(2k - 1)\pi}{2n}$（$k = 1, \dots, n$）。
（a）证明经验零点测度 $\mu_n = \frac{1}{n}\sum_{k=1}^n \delta_{x_k}$ 弱收敛到反正弦平衡测度 $\mathrm{d}\mu_{\mathrm{eq}}(x) = \frac{\mathrm{d}x}{\pi\sqrt{1 - x^2}}$；
（b）利用恒等式 $T_n(z) = \frac{1}{2}\left(\big(z + \sqrt{z^2 - 1}\big)^n + \big(z - \sqrt{z^2 - 1}\big)^n\right)$（主支 $\sqrt{z^2 - 1} \sim z$）与 $T_n$ 的首项系数 $2^{n-1}$，直接计算首一多项式 $\widetilde{T}_n(z) = 2^{-(n-1)} T_n(z)$ 的极限对数位势 $V_{\mu_{\mathrm{eq}}}(z)$（$z \in \mathbb{C}\setminus[-1, 1]$）并由此推出 $\operatorname{cap}([-1, 1]) = \frac{1}{2}$。

<details markdown="1">
<summary>点击显示答案</summary>

**（a）经验测度弱收敛到反正弦律**：
任取连续函数 $f \in C([-1, 1])$。把零点坐标代换为均匀角度网格 $\theta_k = \frac{(2k - 1)\pi}{2n} \in (0, \pi)$（$k = 1, \dots, n$），它们是把 $[0, \pi]$ 均分为 $n$ 等份的小区间 $\left[\frac{(k-1)\pi}{n}, \frac{k\pi}{n}\right]$ 的中点。于是

$$\int_{-1}^1 f(x)\,\mathrm{d}\mu_n(x) = \frac{1}{n}\sum_{k=1}^n f(\cos\theta_k) = \frac{1}{\pi}\sum_{k=1}^n f(\cos\theta_k)\cdot\frac{\pi}{n}.$$

因为 $\theta \mapsto f(\cos\theta)$ 在 $[0, \pi]$ 上连续，上式是标准中点黎曼和，当 $n \to \infty$ 时收敛到

$$\lim_{n\to\infty} \int_{-1}^1 f(x)\,\mathrm{d}\mu_n(x) = \frac{1}{\pi}\int_0^\pi f(\cos\theta)\,\mathrm{d}\theta.$$

令 $x = \cos\theta$，则 $\theta = \arccos x$，$\mathrm{d}\theta = -\frac{\mathrm{d}x}{\sqrt{1 - x^2}}$，区间从 $\theta \in [0, \pi]$ 变为 $x \in [1, -1]$，调换上下限即得

$$\lim_{n\to\infty} \int_{-1}^1 f(x)\,\mathrm{d}\mu_n(x) = \int_{-1}^1 f(x)\,\frac{\mathrm{d}x}{\pi\sqrt{1 - x^2}}.$$

故 $\mu_n \Rightarrow \mu_{\mathrm{eq}}$。

**（b）外围对数位势与对数容量**：
令 $\Phi(z) := z + \sqrt{z^2 - 1}$（$z \in \mathbb{C}\setminus[-1, 1]$），它是把 $\mathbb{C}\setminus[-1, 1]$ 共形映射到单位圆外部 $\{w \colon \lvert w\rvert \gt 1\}$ 的 Joukowsky 逆映射。注意到 $(z + \sqrt{z^2 - 1})(z - \sqrt{z^2 - 1}) = z^2 - (z^2 - 1) = 1$，故 $z - \sqrt{z^2 - 1} = \Phi(z)^{-1}$。

于是对任意 $z \in \mathbb{C}\setminus[-1, 1]$，有 $\lvert\Phi(z)\rvert \gt 1$，且

$$T_n(z) = \frac{1}{2}\left(\Phi(z)^n + \Phi(z)^{-n}\right) = \frac{1}{2}\Phi(z)^n \left(1 + \Phi(z)^{-2n}\right).$$

因为 $T_n(z) = 2^{n-1} z^n + \cdots$（对 $n \ge 1$），首一化多项式为 $\widetilde{T}_n(z) = 2^{-(n-1)} T_n(z) = \prod_{k=1}^n (z - x_k)$，其对数位势就是

$$V_{\mu_n}(z) = \frac{1}{n}\ln\lvert\widetilde{T}_n(z)\rvert = \frac{1}{n}\ln\left\lvert 2^{-n}\Phi(z)^n\big(1 + \Phi(z)^{-2n}\big)\right\rvert = \ln\left\lvert\frac{\Phi(z)}{2}\right\rvert + \frac{1}{n}\ln\big\lvert 1 + \Phi(z)^{-2n}\big\rvert.$$

由于 $\lvert\Phi(z)\rvert \gt 1$，当 $n \to \infty$ 时 $\Phi(z)^{-2n} \to 0$，第二项趋于 $0$。又由第 3.2 节，外域上 $\mu_n \Rightarrow \mu_{\mathrm{eq}}$ 蕴含 $V_{\mu_n}(z) \to V_{\mu_{\mathrm{eq}}}(z)$，因此对一切 $z \in \mathbb{C}\setminus[-1, 1]$：

$$V_{\mu_{\mathrm{eq}}}(z) = \ln\left\lvert\frac{z + \sqrt{z^2 - 1}}{2}\right\rvert.$$

当 $z$ 趋近 $[-1, 1]$ 上任意一点 $x = \cos\theta$ 时，$\lvert\Phi(z)\rvert \to \lvert e^{\pm i\theta}\rvert = 1$，而 $V_{\mu_{\mathrm{eq}}}$ 在 $[-1, 1]$ 上连续（因为 $\frac{1}{\sqrt{1-x^2}} \in L^p$ 对 $p \lt 2$），故 $V_{\mu_{\mathrm{eq}}}(x) \equiv -\ln 2$ 于 $[-1, 1]$。由定理 3.3 充分性，$\mu_{\mathrm{eq}}$ 正是 $[-1, 1]$ 的平衡测度，其 Robin 常数 $V_{[-1, 1]} = -(-\ln 2) = \ln 2$，对数容量

$$\operatorname{cap}([-1, 1]) = e^{-V_{[-1, 1]}} = e^{-\ln 2} = \frac{1}{2}.$$

</details>

**4.** 设 $\phi(w)$ 在实点 $x_0$ 的固定邻域 $U$ 内全纯，满足 $\phi'(x_0) \ge c_0 \gt 0$ 与 $\sup_U \lvert\phi'\rvert = M_1$、$\sup_U \lvert\phi''\rvert = M_2$，且 $1 + e^{iL\phi(x_0)} = 0$。设 $r_L(w)$ 在 $U$ 内全纯，在圆周 $\Gamma_\delta = \{\lvert w - x_0\rvert = \delta\}$ 上满足 $\lvert r_L(w)\rvert \le C e^{-\gamma L}$（$\gamma \gt 0$），其中 $\delta = e^{-h_L}$ 且正数序列 $h_L$ 满足 $h_L \to +\infty$、$L e^{-h_L} \to 0$ 以及 $h_L \ll \gamma L$（即 $\gamma L - h_L \to +\infty$）。用 Rouché 定理严格证明：对一切充分大的 $L$，方程 $1 + e^{iL\phi(w)} = r_L(w)$ 在圆盘 $D(x_0, \delta)$ 内恰有唯一解。

<details markdown="1">
<summary>点击显示答案</summary>

令 $f(w) := 1 + e^{iL\phi(w)}$，$g(w) := -r_L(w)$，目标方程即 $f(w) + g(w) = 0$。

**第 1 步（确定小半径尺度）**：因 $\delta = e^{-h_L} \to 0$ 且 $L\delta = L e^{-h_L} \to 0$，取 $L$ 充分大使得 $\overline{D(x_0, \delta)} \subset U$，并同时满足三条不等式：

$$\delta \le \frac{c_0}{M_2}, \qquad L\left(M_1\delta + \frac{M_2}{2}\delta^2\right) \le \frac{1}{2}, \qquad \frac{c_0}{4}L e^{-h_L} \gt C e^{-\gamma L}.$$

（第三条等价于 $\frac{c_0}{4} L e^{\gamma L - h_L} \gt C$，因为 $\gamma L - h_L \to +\infty$，对充分大的 $L$ 必然成立。）

**第 2 步（估算 $f(w)$ 在 $\Gamma_\delta$ 上的下界与 $D(x_0, \delta)$ 内的零点数）**：由于 $e^{iL\phi(x_0)} = -1$，记 $\zeta(w) := iL(\phi(w) - \phi(x_0))$，则 $f(w) = 1 - e^{\zeta(w)}$。对任意 $w \in \overline{D(x_0, \delta)}$，由二阶泰勒展开（沿连接 $x_0$ 与 $w$ 的线段积分）：

$$\phi(w) - \phi(x_0) = \phi'(x_0)(w - x_0) + E_2(w), \qquad \lvert E_2(w)\rvert \le \frac{M_2}{2}\lvert w - x_0\rvert^2.$$

于是在整个闭圆盘 $\overline{D(x_0, \delta)}$ 上有上界 $\lvert\zeta(w)\rvert \le L\left(M_1\delta + \frac{M_2}{2}\delta^2\right) \le \frac{1}{2}$；而在边界圆周 $\Gamma_\delta$（$\lvert w - x_0\rvert = \delta$）上，结合 $\delta \le c_0 / M_2$ 得到下界

$$\lvert\zeta(w)\rvert \ge L\left(\lvert\phi'(x_0)\rvert\delta - \frac{M_2}{2}\delta^2\right) \ge L\left(c_0\delta - \frac{c_0}{2}\delta\right) = \frac{c_0}{2}L\delta.$$

利用幂级数恒等式 $1 - e^\zeta = -\zeta - \sum_{m=2}^\infty \frac{\zeta^m}{m!}$，在 $\lvert\zeta\rvert \le \frac{1}{2}$ 上有

$$\lvert 1 - e^\zeta + \zeta\rvert \le \lvert\zeta\rvert^2 \sum_{m=2}^\infty \frac{1}{m!} = (e - 2)\lvert\zeta\rvert^2 \lt \lvert\zeta\rvert^2 \le \frac{1}{2}\lvert\zeta\rvert.$$

因此，一方面在圆周 $\Gamma_\delta$ 上

$$\lvert f(w)\rvert = \lvert 1 - e^{\zeta(w)}\rvert \ge \lvert\zeta(w)\rvert - \lvert 1 - e^{\zeta(w)} + \zeta(w)\rvert \ge \frac{1}{2}\lvert\zeta(w)\rvert \ge \frac{c_0}{4}L\delta = \frac{c_0}{4}L e^{-h_L};$$

另一方面，在闭圆盘 $\overline{D(x_0, \delta)}$ 上，$\lvert\zeta(w)\rvert \le \frac{1}{2} \lt 2\pi$，故 $f(w) = 1 - e^{\zeta(w)} = 0 \iff \zeta(w) = 0 \iff \phi(w) = \phi(x_0)$。而对任意 $w \in \overline{D(x_0, \delta)}\setminus\{x_0\}$，

$$\lvert\phi(w) - \phi(x_0)\rvert \ge \left(c_0 - \frac{M_2}{2}\lvert w - x_0\rvert\right)\lvert w - x_0\rvert \ge \frac{c_0}{2}\lvert w - x_0\rvert \gt 0,$$

并且 $f'(x_0) = -iL\phi'(x_0) \ne 0$，所以 $f$ 在 $D(x_0, \delta)$ 内**恰有唯一一个一阶零点** $x_0$（即 $N_{\Gamma_\delta}(f) = 1$）。

**第 3 步（应用 Rouché 定理）**：对一切 $w \in \Gamma_\delta$，

$$\lvert g(w)\rvert = \lvert r_L(w)\rvert \le C e^{-\gamma L} \lt \frac{c_0}{4}L e^{-h_L} \le \lvert f(w)\rvert.$$

由于 $f, g$ 均在包含 $\overline{D(x_0, \delta)}$ 的开集 $U$ 上全纯，由 Rouché 定理（定理 4.2），

$$N_{\Gamma_\delta}(f + g) = N_{\Gamma_\delta}(f) = 1.$$

即方程 $1 + e^{iL\phi(w)} = r_L(w)$ 在 $D(x_0, \delta)$ 内恰有唯一解（计重数为 $1$，故为简单根）。

</details>

**5.** 固定 $a \gt 0$，考虑复平面上的两列概率测度：

$$\mu_L^{(1)} = \frac{1}{2L}\sum_{j=1}^L \left(\delta_{j/L + ia} + \delta_{j/L - ia}\right), \qquad \mu_L^{(2)} = \frac{1}{2L}\sum_{j=1}^L \left(\delta_{(j+1/2)/L + ia} + \delta_{j/L - ia}\right).$$

（a）利用紧集上连续函数的一致连续性，严格证明 $\mu_L^{(1)}$ 与 $\mu_L^{(2)}$ 弱收敛到完全相同的极限测度 $\mu$（并写出 $\mu$ 的显式表达）；
（b）严格证明：对于 $\mu_L^{(2)}$ 的上排点集 $U_L = \left\{\frac{j+1/2}{L} + ia \colon 1 \le j \le L\right\}$ 与下排点集 $D_L = \left\{\frac{k}{L} - ia \colon 1 \le k \le L\right\}$，不存在任何双射配对 $\sigma\colon \{1, \dots, L\} \to \{1, \dots, L\}$ 使得所有点对的实部差 $\left\lvert \operatorname{Re} u_j - \operatorname{Re} v_{\sigma(j)}\right\rvert$ 均小于 $\frac{1}{2L}$。

<details markdown="1">
<summary>点击显示答案</summary>

**（a）证明两列测度具有相同的弱极限**：
所有 $\mu_L^{(1)}$ 与 $\mu_L^{(2)}$ 的支集都包含在公共紧集 $K_0 := [0, 2]\times\{-a, +a\} \subset \mathbb{C}$ 内。定义极限概率测度 $\mu$ 为两条水平线段 $[0, 1] \pm ia$ 上的均匀分布（各占一半总质量）：对任意 $f \in C_b(\mathbb{C})$，

$$\int_{\mathbb{C}} f\,\mathrm{d}\mu := \frac{1}{2}\int_0^1 f(x + ia)\,\mathrm{d}x + \frac{1}{2}\int_0^1 f(x - ia)\,\mathrm{d}x.$$

先证 $\mu_L^{(1)} \Rightarrow \mu$：任取 $f \in C_b(\mathbb{C})$，函数 $x \mapsto f(x \pm ia)$ 在 $[0, 1]$ 上连续，故黎曼和收敛：

$$\int_{\mathbb{C}} f\,\mathrm{d}\mu_L^{(1)} = \frac{1}{2}\left(\frac{1}{L}\sum_{j=1}^L f\!\left(\frac{j}{L} + ia\right)\right) + \frac{1}{2}\left(\frac{1}{L}\sum_{j=1}^L f\!\left(\frac{j}{L} - ia\right)\right) \longrightarrow \int_{\mathbb{C}} f\,\mathrm{d}\mu.$$

再比较 $\mu_L^{(1)}$ 与 $\mu_L^{(2)}$：由于 $f$ 在紧集 $K_0$ 上连续，由 Heine–Cantor 定理 $f$ 在 $K_0$ 上**一致连续**，即对任意 $\varepsilon \gt 0$，存在 $\eta \gt 0$，使对一切 $u, v \in K_0$，只要 $\lvert u - v\rvert \le \eta$ 就有 $\lvert f(u) - f(v)\rvert \lt \varepsilon$。注意到两测度的下排项完全抵消，只剩上排差：

$$\left\lvert \int_{\mathbb{C}} f\,\mathrm{d}\mu_L^{(2)} - \int_{\mathbb{C}} f\,\mathrm{d}\mu_L^{(1)}\right\rvert = \frac{1}{2L}\left\lvert \sum_{j=1}^L \left(f\!\left(\frac{j + 1/2}{L} + ia\right) - f\!\left(\frac{j}{L} + ia\right)\right)\right\rvert \le \frac{1}{2L}\sum_{j=1}^L \left\lvert f\!\left(\frac{j + 1/2}{L} + ia\right) - f\!\left(\frac{j}{L} + ia\right)\right\rvert.$$

当 $L \ge \frac{1}{2\eta}$ 时，每一对点的距离为 $\left\lvert \left(\frac{j+1/2}{L} + ia\right) - \left(\frac{j}{L} + ia\right)\right\rvert = \frac{1}{2L} \le \eta$，从而每项绝对值 $\lt \varepsilon$，于是总差值 $\lt \frac{\varepsilon}{2}$。由此

$$\lim_{L\to\infty} \int_{\mathbb{C}} f\,\mathrm{d}\mu_L^{(2)} = \lim_{L\to\infty} \int_{\mathbb{C}} f\,\mathrm{d}\mu_L^{(1)} = \int_{\mathbb{C}} f\,\mathrm{d}\mu,$$

即 $\mu_L^{(2)} \Rightarrow \mu$，与 $\mu_L^{(1)}$ 有完全相同的弱极限。

**（b）不存在实部差小于 $\frac{1}{2L}$ 的跨排配对**：
实际上，不仅不存在全满足的双射，**连单独一对**满足实部差严格小于 $\frac{1}{2L}$ 的点 $(u_j, v_k)$ 都不存在！对任意 $j, k \in \{1, \dots, L\}$，直接计算：

$$\lvert \operatorname{Re} u_j - \operatorname{Re} v_k\rvert = \left\lvert \frac{j + 1/2}{L} - \frac{k}{L}\right\rvert = \frac{\lvert 2(j - k) + 1\rvert}{2L}.$$

因为 $j - k \in \mathbb{Z}$，所以 $2(j - k) + 1$ 是一个奇数，绝不能为 $0$，从而 $\lvert 2(j - k) + 1\rvert \ge 1$。因此对**一切** $j, k \in \{1, \dots, L\}$ 统一成立

$$\lvert \operatorname{Re} u_j - \operatorname{Re} v_k\rvert \ge \frac{1}{2L}.$$

故对任何双射 $\sigma\colon \{1, \dots, L\} \to \{1, \dots, L\}$，甚至有 $\min_{1\le j \le L} \lvert \operatorname{Re} u_j - \operatorname{Re} v_{\sigma(j)}\rvert \ge \frac{1}{2L}$，不可能小于 $\frac{1}{2L}$。这严格说明：单靠经验测度的弱收敛，无法排除 $O(1/L)$ 级别的跨排错位。

</details>

---

## 参考

- E. B. Saff & V. Totik, *Logarithmic Potentials with External Fields*, Grundlehren der mathematischen Wissenschaften 316, Springer (1997), Ch. I–II（对数位势、外场平衡测度、Frostman 定理与 Fekete 点的权威专著）。
- T. Ransford, *Potential Theory in the Complex Plane*, Cambridge University Press (1995), Ch. 2–5（次调和函数、Riesz 分解、分布 Poisson 方程与对数容量的精炼入门教材）。
- P. Deift, *Orthogonal Polynomials and Random Matrices: A Riemann–Hilbert Approach*, Courant Lecture Notes 3, AMS (1999), Ch. 6（带外场平衡测度、Wigner 半圆律与正交多项式零点分布的完整变分推导）。
- L. V. Ahlfors, *Complex Analysis* (3rd ed.), McGraw-Hill (1979), Ch. 4；E. M. Stein & R. Shakarchi, *Complex Analysis*, Princeton University Press (2003), Ch. 3（辐角原理、Rouché 定理与 Hurwitz 定理）。
- Y. Li & M. T. Batchelor, *Rigorous proof of the string hypothesis for the spin-1/2 XXZ chain* (`arXiv:2612.46352`, 2026), §5–§6 & Appendix A（对数位势法向跳变提取弦密度，以及共同围道多平移辐角原理实现指数精度弦配对的直接应用文献）。
