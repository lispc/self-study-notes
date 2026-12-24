# ADM 哈密顿形式与约束：3+1 分解、超曲面形变代数与时间问题

> 路线图位置：第 3 部分（边界、约束与相空间）· 第 11 章
> 前置知识：[第 5 章（Einstein 方程与 EH 作用量）](05-einstein-equations-eh-action.md)、[第 10 章（带边界的作用量与 GHY 项）](10-boundary-terms-action.md)、[理论力学书第 12 章（约束系统与 Dirac 理论）](../../classical-mechanics/docs/12-constraints-dirac-theory.md)。
> 学习目标：掌握全局双曲时空的 3+1 叶层分解与 ADM 线元；会用 Gauss–Codazzi 恒等式把 Einstein–Hilbert 作用量改写为 ADM 形式并验证全散度与 GHY 边界项精确抵消；会完成 Legendre 变换导出共轭动量 $\pi^{ij}$、超哈密顿约束 $\mathcal{H}\approx 0$ 与动量约束 $\mathcal{H}_i\approx 0$ 并严格数出引力的 2 个物理自由度；理解 Dirac 超曲面形变代数中"场依赖结构函数"的几何意义与量子化障碍；能从渐近平直边界项读出 ADM 质量与动量，并把"哈密顿量纯为约束 ⇒ Wheeler–DeWitt 方程 ⇒ 时间问题"与参数化粒子玩具模型精确对接。

---

**单位约定**：度规号差 $\eta_{\mu\nu} = \mathrm{diag}(-,+,+,+)$，取 $c = 1$、显式保留 $G_N$；第 7 节讨论正则量子化时恢复 $\hbar$。希腊指标 $\mu,\nu,\dots \in \{0,1,2,3\}$ 为四维时空指标，拉丁指标 $i,j,\dots \in \{1,2,3\}$ 为类空超曲面 $\Sigma_t$ 上的空间指标；$\nabla_\mu$ 与 $D_i$ 分别表示四维度规 $g_{\mu\nu}$ 与三维诱导度规 $h_{ij}$ 的 Levi-Civita 协变导数。

## 1. 一句话总结

**把四维广义相对论改写成哈密顿力学（ADM 形式），本质上是把时空切成一族演化中的三维空间几何，结果发现 10 个度规分量中只有 6 个空间度规 $h_{ij}$ 具有动力学，时移 $N$ 与位移 $N^i$ 仅仅是拉格朗日乘子；体哈密顿量完全是四个第一类约束的线性组合 $H_{\mathrm{bulk}} = \int(N\mathcal{H} + N^i\mathcal{H}_i)\approx 0$，它既把 12 维相空间精确裁成 2 个引力子自由度，又在渐近边界上化为 ADM 质量与动量，更在正则量子化后给出不含时间的 Wheeler–DeWitt 方程 $\hat{\mathcal{H}}\Psi[h] = 0$——这是量子引力"时间问题"与超曲面形变代数量子化困难的直接源头。**

## 2. 3+1 叶层分解与 ADM 线元

### 2.1 全局双曲时空与时间叶层

要把协变的四维引力写成正则哈密顿系统，必须先打破明显的四维协变性，挑出一个全局时间函数 $t$。第 7 章已说明，能够存在良好初值问题的时空是**全局双曲时空**（globally hyperbolic spacetime），拓扑上可叶层分解（foliation）为

$$M \cong \mathbb{R} \times \Sigma,$$

其中每个等时切片 $\Sigma_t$ 都是类空 Cauchy 面。在每张切片 $\Sigma_t$ 上，定义指向未来的**单位类时法矢** $n^\mu$：

$$n_\mu = -N\,\nabla_\mu t, \qquad g_{\mu\nu}n^\mu n^\nu = -1,$$

这里的标量函数 $N \gt 0$ 称为**时移函数**（lapse），保证 $n_\mu$ 归一化（由此立即得到 $g^{tt} = -N^{-2}$）。负号使得 $n^\mu\nabla_\mu t = g^{t\nu}n_\nu = (-N^{-2})(-N) = N^{-1} \gt 0$，确为指向未来。

### 2.2 诱导度规、lapse 与 shift

用 $n^\mu$ 把四维切空间正交分解为法向与切于 $\Sigma_t$ 的三维子空间。投影张量与三维**诱导空间度规**为

$$h_{\mu\nu} \equiv g_{\mu\nu} + n_\mu n_\nu, \qquad h^\mu{}_\nu = \delta^\mu_\nu + n^\mu n_\nu,$$

满足 $h_{\mu\nu}n^\nu = 0$ 与 $h^\mu{}_\rho h^\rho{}_\nu = h^\mu{}_\nu$。

在切片上引入空间坐标 $x^i$ 并沿一族穿过各切片的曲线定义时间流矢量 $t^\mu \equiv (\partial/\partial t)^\mu$，它满足 $t^\mu\nabla_\mu t = 1$。将 $t^\mu$ 分解为沿法向与切于 $\Sigma_t$ 的两部分：

$$\boxed{\;t^\mu = N\,n^\mu + N^\mu, \qquad N^\mu n_\mu = 0.\;}$$

这里 $N^\mu = (0, N^i)$ 称为**位移矢量**（shift）。两者的几何意义极为直观：从切片 $\Sigma_t$ 沿坐标网格走到 $\Sigma_{t+\mathrm{d}t}$ 时，沿法线方向流逝的固有时为 $\mathrm{d}\tau = N\,\mathrm{d}t$，同时坐标原点在切片内相对法线横向滑移了 $N^i\,\mathrm{d}t$。

### 2.3 ADM 线元与体积元

由 $t^\mu = (1, 0, 0, 0) = N n^\mu + (0, N^i)$ 立得法矢的逆变与协变分量：

$$n^\mu = \left(\frac{1}{N},\; -\frac{N^i}{N}\right), \qquad n_\mu = (-N,\; 0).$$

将 $\mathrm{d}x^\mu$ 按法向与切向拆分，或直接用 $g_{00} = t_\mu t^\mu = -N^2 + h_{ij}N^i N^j$、$g_{0i} = N_i \equiv h_{ij}N^j$、$g_{ij} = h_{ij}$，得到著名的 **ADM 线元**（Arnowitt–Deser–Misner）：

$$\boxed{\;\mathrm{d}s^2 = -N^2\mathrm{d}t^2 + h_{ij}\left(\mathrm{d}x^i + N^i\mathrm{d}t\right)\left(\mathrm{d}x^j + N^j\mathrm{d}t\right).\;}$$

其四维矩阵形式及逆矩阵为（自检 1 验证）

$$g_{\mu\nu} = \begin{pmatrix} -N^2 + N_k N^k & N_j \\ N_i & h_{ij} \end{pmatrix}, \qquad g^{\mu\nu} = \begin{pmatrix} -N^{-2} & N^{-2}N^j \\ N^{-2}N^i & h^{ij} - N^{-2}N^i N^j \end{pmatrix},$$

其中 $h^{ij}$ 是 $3\times 3$ 空间矩阵 $h_{ij}$ 的逆（注意 $h^{ij} \neq g^{ij}$）。利用代数余子式关系 $g^{00} = \det(h_{ij})/\det(g_{\mu\nu}) = -N^{-2}$，即得四维体积元的分解：

$$\boxed{\;\sqrt{-g} = N\sqrt{h},\qquad h \equiv \det(h_{ij}).\;}$$

## 3. 外曲率与 Gauss–Codazzi 分解

### 3.1 外曲率与广义速度

三维切片 $\Sigma_t$ 的内禀弯曲由三维 Riemann 张量 ${}^{(3)}R^i{}_{jkl}[h]$ 刻画，而它在四维时空中的弯折程度由**外曲率**（extrinsic curvature）描述：

$$K_{\mu\nu} \equiv h_\mu{}^\rho h_\nu{}^\sigma \nabla_\rho n_\sigma = \frac{1}{2}\pounds_n h_{\mu\nu}.$$

（$n_\mu = -N\nabla_\mu t$ 满足超曲面正交条件，故 $K_{\mu\nu}$ 自动对称且纯空间，$K_{\mu\nu}n^\nu = 0$。）

因为 $N n^\mu = t^\mu - N^\mu$，且对纯空间张量 $h_{\mu\nu}$ 有 $\pounds_{Nn}h_{\mu\nu} = N\pounds_n h_{\mu\nu}$（$\nabla_\mu N$ 项与 $h_{\rho\nu}n^\rho = 0$ 缩并消失），而 $\pounds_t h_{ij} = \partial_t h_{ij} \equiv \dot h_{ij}$、$\pounds_{\vec N}h_{ij} = D_i N_j + D_j N_i$，于是空间分量为

$$\boxed{\;K_{ij} = \frac{1}{2N}\left(\dot h_{ij} - D_i N_j - D_j N_i\right).\;}$$

这正是 ADM 形式的核心运动学公式：**外曲率 $K_{ij}$ 就是空间度规 $h_{ij}$ 扣除位移滑移后的"协变时间导数"**（广义速度），且式中完全不出现 $\dot N$ 与 $\dot N^i$。记迹 $K \equiv h^{ij}K_{ij}$。

### 3.2 Gauss 方程与 Codazzi 方程

要将四维 Ricci 标量 $R$ 改写为三维量与 $K_{ij}$，需要把四维 Riemann 张量按法向和切向投影。对任意切于 $\Sigma_t$ 的矢量 $v^\mu$，四维协变导数与三维协变导数满足 $h_\alpha{}^\mu\nabla_\mu v^\nu = D_\alpha v^\nu + n^\nu K_{\alpha\sigma}v^\sigma$。再取一次导数并反对称化，便得 **Gauss 方程**：

$${}^{(3)}R^\beta{}_{\lambda\gamma\delta} = h^\beta{}_\nu h_\lambda{}^\alpha h_\gamma{}^\rho h_\delta{}^\sigma R^\nu{}_{\alpha\rho\sigma} - K_\gamma{}^\beta K_{\delta\lambda} + K_\delta{}^\beta K_{\gamma\lambda}.$$

对其缩并两次，利用 $h^{\nu\rho} = g^{\nu\rho} + n^\nu n^\rho$ 及 $R_{\nu\alpha\rho\sigma}n^\nu n^\alpha n^\rho n^\sigma = 0$，得到缩并版 Gauss 恒等式：

$${}^{(3)}R = R + 2 R_{\mu\nu}n^\mu n^\nu - K^2 + K_{ij}K^{ij}.$$

立刻注意到，由于 $2 G_{\mu\nu}n^\mu n^\nu = 2 R_{\mu\nu}n^\mu n^\nu + R$（因 $g_{\mu\nu}n^\mu n^\nu = -1$），上式等价于

$$\boxed{\;2 G_{\mu\nu}n^\mu n^\nu = {}^{(3)}R + K^2 - K_{ij}K^{ij}.\;}$$

同理，对 $2\nabla_{[\rho}\nabla_{\sigma]}n^\rho = R_{\sigma\mu}n^\mu$ 做空间投影（$h^\sigma{}_i$），整理即得缩并版 **Codazzi 方程**：

$$\boxed{\;G_{\mu\nu}h^\mu{}_i n^\nu = R_{\mu\nu}h^\mu{}_i n^\nu = D_j K_i{}^j - D_i K.\;}$$

这两条几何恒等式直接揭示了第 5 章末尾"10 = 6 + 4"初值计数的本质：Einstein 方程的 4 个分量 $G_{\mu\nu}n^\mu n^\nu$ 与 $G_{\mu\nu}h^\mu{}_i n^\nu$ 只含 $h_{ij}$ 的**至多一阶时间导数**（通过 $K_{ij}$），不含 $\ddot h_{ij}$——它们不是演化方程，而是单张切片 $\Sigma_t$ 上初值数据 $(h_{ij}, K_{ij})$ 必须满足的**约束方程**。

### 3.3 四维 Ricci 标量的分解与 GHY 项抵消

为了把 $R$ 写成纯由 ${}^{(3)}R$ 与 $K_{ij}$ 组成的拉氏量，需要把缩并 Gauss 方程里的 $R_{\mu\nu}n^\mu n^\nu$ 改写成全散度。由曲率定义 $R_{\sigma\mu}n^\sigma = (\nabla_\rho\nabla_\mu - \nabla_\mu\nabla_\rho)n^\rho$，与 $n^\mu$ 缩并并作分部积分式恒等变形：

$$R_{\sigma\mu}n^\sigma n^\mu = \nabla_\rho(n^\mu\nabla_\mu n^\rho) - (\nabla_\rho n^\mu)(\nabla_\mu n^\rho) - \nabla_\mu(n^\mu\nabla_\rho n^\rho) + (\nabla_\mu n^\mu)(\nabla_\rho n^\rho).$$

记法矢的 4-加速度 $a^\rho \equiv n^\mu\nabla_\mu n^\rho$（满足 $n_\rho a^\rho = 0$）。因为 $\nabla_\rho n^\mu = K_\rho{}^\mu - n_\rho a^\mu$，故 $\nabla_\rho n^\rho = K$ 且 $(\nabla_\rho n^\mu)(\nabla_\mu n^\rho) = K_{ij}K^{ij}$，从而

$$R_{\mu\nu}n^\mu n^\nu = K^2 - K_{ij}K^{ij} + \nabla_\mu\left(a^\mu - K n^\mu\right).$$

代回缩并 Gauss 方程解出 $R$，得到 ADM 作用量出发点的核心恒等式：

$$\boxed{\;R = {}^{(3)}R + K_{ij}K^{ij} - K^2 + 2\nabla_\mu\left(K n^\mu - a^\mu\right).\;}$$

下面看这个全散度项如何与[第 10 章](10-boundary-terms-action.md)的 GHY 边界项精确配对。考虑柱形时空区域 $M = [t_i, t_f]\times\Sigma$，其边界 $\partial M$ 由未来/过去类空端面 $\Sigma_{t_f}, \Sigma_{t_i}$ 与类时侧边界 $\mathcal{B} = [t_i, t_f]\times\partial\Sigma$ 组成（设 $\mathcal{B}$ 与 $\Sigma_t$ 正交，外指向类空单位法矢 $r^\mu$ 满足 $r_\mu r^\mu = +1$、$r_\mu n^\mu = 0$）。在号差 $(-,+,+,+)$ 下，散度定理为 $\int_M\sqrt{-g}\,\nabla_\mu V^\mu = \int_{\partial M}\epsilon\sqrt{\lvert\gamma_{\partial M}\rvert}\,s_\mu V^\mu$（$s^\mu$ 为外法矢，$\epsilon = s_\mu s^\mu = \pm 1$），而 GHY 项为 $S_{\mathrm{GHY}} = \frac{1}{8\pi G_N}\int_{\partial M}\epsilon\sqrt{\lvert\gamma_{\partial M}\rvert}\,K_{(s)}$：

1. **类空端面 $\Sigma_{t_f}, \Sigma_{t_i}$**（$\epsilon = -1$）：$\Sigma_{t_f}$ 上外法矢 $s^\mu = +n^\mu$，全散度贡献 $+\frac{1}{8\pi G_N}\int_{\Sigma_{t_f}}\sqrt{h}\,K$，而 GHY 项 $\epsilon K_{(s)} = -K$ 贡献 $-\frac{1}{8\pi G_N}\int_{\Sigma_{t_f}}\sqrt{h}\,K$；$\Sigma_{t_i}$ 上 $s^\mu = -n^\mu$，两项符号同反。**两端面上的二阶导数边界项与 GHY 项精确相消**。
2. **类时侧边界 $\mathcal{B}$**（$\epsilon = +1$）：记 $\mathcal{B}$ 上诱导度规为 $\gamma_{\mu\nu} = \sigma_{\mu\nu} - n_\mu n_\nu$（$\sigma_{AB}$ 为二维截面 $S_t = \Sigma_t\cap\mathcal{B}$ 的度规），其外曲率迹为 $\mathcal{K} = (\sigma^{\mu\nu} - n^\mu n^\nu)\nabla_\mu r_\nu = k + r_\mu a^\mu$，其中 $k = \sigma^{\mu\nu}D_\mu r_\nu$ 是 $S_t$ 嵌入 $\Sigma_t$ 的二维外曲率。于是全散度的 $-\frac{1}{8\pi G_N}\int_{\mathcal{B}}\sqrt{\lvert\gamma\rvert}\,r_\mu a^\mu$ 与 GHY 项中的 $+r_\mu a^\mu$ 抵消，净留 $+\frac{1}{8\pi G_N}\int\mathrm{d}t\oint_{S_t}\mathrm{d}^2y\,N\sqrt{\sigma}\,k$。

再减去平直参考背景的边界项 $S_0 = \frac{1}{8\pi G_N}\int_{\mathcal{B}}\sqrt{\lvert\gamma\rvert}\,\mathcal{K}_0$（保证平直时空作用量为零，见第 10 章 §3），完整引力作用量 $S_{\mathrm{grav}} = S_{\mathrm{EH}} + S_{\mathrm{GHY}} - S_0$ 最终化为严格只含一阶时间导数的 **ADM 作用量**：

$$\boxed{\;S_{\mathrm{ADM}} = \frac{1}{16\pi G_N}\int\mathrm{d}t\int_\Sigma\mathrm{d}^3x\,N\sqrt{h}\left({}^{(3)}R + K_{ij}K^{ij} - K^2\right) + \frac{1}{8\pi G_N}\int\mathrm{d}t\oint_{S_t}\mathrm{d}^2y\,N\sqrt{\sigma}\left(k - k_0\right).\;}$$

## 4. Legendre 变换与 ADM 哈密顿量

### 4.1 共轭动量与主约束

以 $(N, N^i, h_{ij})$ 为 10 个广义坐标场。由 $K_{ij} = \frac{1}{2N}(\dot h_{ij} - D_i N_j - D_j N_i)$，对体拉氏量密度 $\mathcal{L}_{\mathrm{ADM}} = \frac{N\sqrt{h}}{16\pi G_N}({}^{(3)}R + K_{ij}K^{ij} - K^2)$ 求速度偏导：

1. **空间度规的共轭动量**（权 $+1$ 的对称张量密度）：

$$\boxed{\;\pi^{ij} \equiv \frac{\partial\mathcal{L}_{\mathrm{ADM}}}{\partial\dot h_{ij}} = \frac{\sqrt{h}}{16\pi G_N}\left(K^{ij} - K h^{ij}\right).\;}$$

2. **时移与位移的共轭动量**：因为 $\mathcal{L}_{\mathrm{ADM}}$ 不含 $\dot N$ 与 $\dot N^i$，直接给出 4 个**主约束**（primary constraints）：

$$\pi_N \equiv \frac{\partial\mathcal{L}_{\mathrm{ADM}}}{\partial\dot N} \approx 0, \qquad \pi_i \equiv \frac{\partial\mathcal{L}_{\mathrm{ADM}}}{\partial\dot N^i} \approx 0.$$

这就是[理论力学书第 12 章](../../classical-mechanics/docs/12-constraints-dirac-theory.md)所述的奇异拉氏量：Hessian 矩阵退化，无法由动量反解出 $\dot N, \dot N^i$。

对空间部分则可以顺利反解速度。取迹 $\pi \equiv h_{ij}\pi^{ij} = -\frac{\sqrt{h}}{8\pi G_N}K$，故

$$K^{ij} = \frac{16\pi G_N}{\sqrt{h}}\left(\pi^{ij} - \frac{1}{2}\pi h^{ij}\right),$$

进而把动能二次型写成动量形式：

$$K_{ij}K^{ij} - K^2 = \frac{(16\pi G_N)^2}{h}\left(\pi_{ij}\pi^{ij} - \frac{1}{2}\pi^2\right).$$

### 4.2 Legendre 变换与两个核心约束

计算哈密顿量 $H_{\mathrm{ADM}} = \int_\Sigma\mathrm{d}^3x\,\pi^{ij}\dot h_{ij} - L_{\mathrm{ADM}}$。利用 $\dot h_{ij} = 2N K_{ij} + D_i N_j + D_j N_i$ 以及 $\pi^{ij}K_{ij} = \frac{\sqrt{h}}{16\pi G_N}(K_{ij}K^{ij} - K^2)$，体部分给出

$$\int_\Sigma\mathrm{d}^3x\left[N\frac{\sqrt{h}}{16\pi G_N}\left(K_{ij}K^{ij} - K^2 - {}^{(3)}R\right) + 2\pi^{ij}D_i N_j\right].$$

把第二项作空间分部积分（$\pi^{ij}/\sqrt{h}$ 是真张量）：

$$\int_\Sigma\mathrm{d}^3x\,2\pi^{ij}D_i N_j = -\int_\Sigma\mathrm{d}^3x\,2 N_j D_i\pi^{ij} + 2\oint_{S_t}\mathrm{d}^2y\,\sqrt{\sigma}\,r_i N_j\frac{\pi^{ij}}{\sqrt{h}}.$$

再减去来自 $L_{\mathrm{ADM}}$ 的侧边界项 $+\frac{1}{8\pi G_N}\oint_{S_t}N\sqrt{\sigma}(k - k_0)$，便得到完整的 **ADM 哈密顿量**：

$$\boxed{\;H_{\mathrm{ADM}} = \int_\Sigma\mathrm{d}^3x\left(N\mathcal{H} + N^i\mathcal{H}_i\right) + H_{\mathrm{boundary}},\;}$$

其中**超哈密顿约束**（super-Hamiltonian constraint）与**动量约束**（momentum / diffeomorphism constraint）分别为

$$\boxed{\;\mathcal{H} = \frac{16\pi G_N}{\sqrt{h}}\left(\pi_{ij}\pi^{ij} - \frac{1}{2}\pi^2\right) - \frac{\sqrt{h}}{16\pi G_N}{}^{(3)}R = -\frac{\sqrt{h}}{8\pi G_N}G_{\mu\nu}n^\mu n^\nu \approx 0,\;}$$

$$\boxed{\;\mathcal{H}_i = -2 h_{ij} D_k\pi^{kj} = -\frac{\sqrt{h}}{8\pi G_N}G_{\mu\nu}h^\mu{}_i n^\nu \approx 0,\;}$$

而边界哈密顿量为

$$H_{\mathrm{boundary}} = \frac{1}{8\pi G_N}\oint_{S_t}\mathrm{d}^2y\,\sqrt{\sigma}\,N\left(k_0 - k\right) + 2\oint_{S_t}\mathrm{d}^2y\,\sqrt{\sigma}\,r_i N_j\frac{\pi^{ij}}{\sqrt{h}}.$$

在 $\mathcal{H}$ 中可以引入 **DeWitt 超度规**（DeWitt supermetric）：

$$G_{ijkl} \equiv \frac{1}{2\sqrt{h}}\left(h_{ik}h_{jl} + h_{il}h_{jk} - h_{ij}h_{kl}\right), \qquad \mathcal{H} = 16\pi G_N\,G_{ijkl}\pi^{ij}\pi^{kl} - \frac{\sqrt{h}}{16\pi G_N}{}^{(3)}R.$$

一个极富物理含义的事实是：$G_{ijkl}$ 作为 6 维对称张量空间上的度规**并非正定**，而是具有号差 $(-,+,+,+,+,+)$——对纯共形涨落 $\pi^{ij} = \alpha h^{ij}$，动能项 $\pi_{ij}\pi^{ij} - \frac{1}{2}\pi^2 = -\frac{3}{2}\alpha^2 \lt 0$ 为负！这正是引力中"共形因子动能为负"（以及路径积分不有界、迷你超空间宇宙标度因子扮演类时坐标）的根源。

### 4.3 Dirac–Bergmann 算法与物理自由度计数

按照[理论力学书第 12 章](../../classical-mechanics/docs/12-constraints-dirac-theory.md)的 Dirac–Bergmann 程序，构造总哈密顿量

$$H_T = H_{\mathrm{ADM}} + \int_\Sigma\mathrm{d}^3x\left(u\,\pi_N + u^i\,\pi_i\right),$$

$u, u^i$ 为任意乘子。要求主约束 $\pi_N \approx 0, \pi_i \approx 0$ 随时间保持：

$$\dot\pi_N = \{\pi_N, H_T\} = -\frac{\delta H_T}{\delta N} = -\mathcal{H} \approx 0, \qquad \dot\pi_i = \{\pi_i, H_T\} = -\frac{\delta H_T}{\delta N^i} = -\mathcal{H}_i \approx 0.$$

于是 $\mathcal{H} \approx 0$ 与 $\mathcal{H}_i \approx 0$ 正是 4 个**次级约束**（secondary constraints），而且恰与 §3.2 得到的 Gauss–Codazzi 投影方程一致。下一节将看到它们的 Poisson 括号互相封闭，不再产生三级约束，且全部 8 个约束（$\pi_N, \pi_i, \mathcal{H}, \mathcal{H}_i$）均为**第一类约束**。

由此可以严格数出每空间点的物理自由度 $N_{\mathrm{dof}} = (2n - 2F - S)/2$（此处无第二类约束，$S = 0$）：

- **在约化掉乘子的 12 维相空间 $(h_{ij}, \pi^{ij})$ 中**：$2n = 6 + 6 = 12$，第一类约束为 $\mathcal{H}, \mathcal{H}_i$ 共 $F = 4$ 个，每个第一类约束同时砍掉约束面 1 维与规范轨道 1 维，故

$$\boxed{\;N_{\mathrm{dof}} = \frac{12 - 2\times 4}{2} = 2.\;}$$

- **在扩充的 20 维相空间 $(N, N^i, h_{ij}; \pi_N, \pi_i, \pi^{ij})$ 中**：$2n = 20$，主约束与次级约束共 $F = 4 + 4 = 8$ 个第一类约束，同样得到 $N_{\mathrm{dof}} = (20 - 2\times 8)/2 = 2$。

这 2 个物理自由度正是广义相对论中无质量自旋-2 引力子的两个横向无迹偏振（$+$ 与 $\times$ 偏振）。剩下的 6 个哈密顿运动方程 $\dot h_{ij} = \{h_{ij}, H_{\mathrm{ADM}}\}$ 与 $\dot\pi^{ij} = \{\pi^{ij}, H_{\mathrm{ADM}}\}$ 等价于 Einstein 方程的 6 个空间分量 $G_{ij} = 0$。

## 5. 约束代数：Dirac 超曲面形变代数

### 5.1 涂抹约束与三组括号

基本等时正则 Poisson 括号为

$$\left\{h_{ij}(x), \pi^{kl}(y)\right\} = \delta_{(i}^k\delta_{j)}^l\,\delta^3(x - y),$$

其余括号为零。为避免分布乘积的歧义，引入光滑紧支测试函数 $N(x), M(x)$ 与空间矢量场 $N^i(x), M^i(x)$，定义**涂抹约束**（smeared constraints）：

$$H[N] \equiv \int_\Sigma\mathrm{d}^3x\,N(x)\mathcal{H}(x), \qquad D[\vec N] \equiv \int_\Sigma\mathrm{d}^3x\,N^i(x)\mathcal{H}_i(x).$$

先检验 $D[\vec N]$ 生成的变换：分部积分写 $D[\vec N] = \int_\Sigma\mathrm{d}^3x\,(D_i N_j + D_j N_i)\pi^{ij}$，立即得到

$$\left\{h_{ij}(x), D[\vec N]\right\} = D_i N_j + D_j N_i = \pounds_{\vec N}h_{ij},$$

同理 $\{\pi^{ij}(x), D[\vec N]\} = \pounds_{\vec N}\pi^{ij}$。也就是说，**动量约束 $D[\vec N]$ 正是切片 $\Sigma$ 上三维空间微分同胚的正则生成元**。

直接计算三组约束的 Poisson 括号（第三式的导数项推导见自检 4），便得到著名的 **Dirac 超曲面形变代数**（Dirac hypersurface deformation algebra）：

$$\boxed{\;\begin{aligned}
\left\{D[\vec N],\, D[\vec M]\right\} &= D\!\left[\pounds_{\vec N}\vec M\right], \\
\left\{D[\vec N],\, H[M]\right\} &= H\!\left[\pounds_{\vec N} M\right], \\
\left\{H[N],\, H[M]\right\} &= D\!\left[h^{ij}\left(N\partial_i M - M\partial_i N\right)\right].
\end{aligned}\;}$$

几何意义一目了然：

1. 第一式表明空间微分同胚闭合为 $\mathrm{Diff}(\Sigma)$ 的李代数（$[\vec N, \vec M] = \pounds_{\vec N}\vec M$）；
2. 第二式表明 $\mathcal{H}$ 在空间微分同胚下按标量密度变换；
3. 第三式表明：**先后沿两个不同法向时移 $N, M$ 形变超曲面，其不可交换性等于在超曲面内沿矢量 $h^{ij}(N\partial_i M - M\partial_i N)$ 做一次空间微分同胚**。

因为三组括号的右边都线性于约束 $\mathcal{H}, \mathcal{H}_i$，所以在约束面上全部弱为零——这严格证明了 $\mathcal{H}, \mathcal{H}_i$ 是一致封闭的**第一类约束**。

### 5.2 场依赖结构函数：不是真正的李代数

把第三式写成局域分布形式更能暴露它的反常结构：

$$\left\{\mathcal{H}(x),\,\mathcal{H}(y)\right\} = \left(h^{ij}(x)\mathcal{H}_j(x) + h^{ij}(y)\mathcal{H}_j(y)\right)\partial_i^{(x)}\delta^3(x - y).$$

这里出现了一个将广义相对论与 Yang–Mills 规范理论彻底划开的特征：

- 在 Yang–Mills 理论中，Gauss 约束满足 $\{G_a(x), G_b(y)\} = f_{ab}{}^c G_c(x)\delta^3(x-y)$，系数 $f_{ab}{}^c$ 是**结构常数**，构成真正的李代数；
- 在广义相对论中，$\{\mathcal{H}(x), \mathcal{H}(y)\}$ 右边出现的是**依赖动力学相空间变量 $h^{ij}(x)$ 的结构函数**（structure function），而非结构常数！

物理原因是：虽然经典在壳解空间上，4 维微分同胚群 $\mathrm{Diff}(M)$ 的作用构成李代数，但 ADM 把变换分解为依赖度规的"法向 + 切向"形变后，离开运动方程（off-shell）的约束代数就变成**度规依赖的开放代数**（李代数胚）。

这一特征在正则量子化时引发严重障碍：把 $h^{ij}$ 与 $\mathcal{H}_j$ 都提升为非对易算符后，右边的乘积 $\widehat{h^{ij}(x)}\hat{\mathcal{H}}_j(x)$ 存在**算符排序模糊性**——要使对易子 $[\hat{\mathcal{H}}(x), \hat{\mathcal{H}}(y)]$ 仍把 $\hat{\mathcal{H}}_j$ 排在最右边（否则物理态条件 $\hat{\mathcal{H}}\Psi = \hat{\mathcal{H}}_i\Psi = 0$ 会产生反常导致无非平凡解），就必须在无紫外截断的连续场论里精准控制排序与重整化。这正是[理论力学书第 12 章 §4.3](../../classical-mechanics/docs/12-constraints-dirac-theory.md)与[QFT 书第 8 阶段 01 篇](../../qft-sm/docs/stage-08-quantum-gravity/01-why-quantum-gravity-is-hard.md)指出"正则量子引力远比 Yang–Mills 困难"的技术核心。

## 6. 渐近平直边界项：ADM 质量与动量

回到 §4.2 的边界项 $H_{\mathrm{boundary}}$。对于**紧致无边**的空间切片（如闭合宇宙 $\Sigma \cong S^3$），$\partial\Sigma = \varnothing$，故 $H_{\mathrm{boundary}} = 0$，总哈密顿量在约束面上严格为零：$H_{\mathrm{ADM}} \approx 0$。

而对于**渐近平直时空**（例如孤立恒星或黑洞），$r \to \infty$ 处度规趋于闵氏度规，渐近保持平直结构的微分同胚对应渐近常数（或刚体转动）的时移与位移：

$$N \to N_\infty = \text{const}, \qquad N^i \to N^i_\infty = \text{const} \quad (r \to \infty).$$

此时在约束面上体项 $\int(N\mathcal{H} + N^i\mathcal{H}_i) \approx 0$ 消失，整个系统的总哈密顿量完全浓缩到无穷远二维球面 $S_\infty$ 上：

$$\boxed{\;H_{\mathrm{ADM}} \approx H_{\mathrm{boundary}} = N_\infty M_{\mathrm{ADM}} - N^i_\infty P_i^{\mathrm{ADM}},\;}$$

其中 **ADM 质量**与 **ADM 空间动量**分别为

$$\boxed{\;M_{\mathrm{ADM}} = \frac{1}{8\pi G_N}\oint_{S_\infty}\mathrm{d}^2y\,\sqrt{\sigma}\left(k_0 - k\right),\;}$$

$$\boxed{\;P_i^{\mathrm{ADM}} = -2\oint_{S_\infty}\mathrm{d}^2y\,\sqrt{\sigma}\,r_j\frac{\pi^j{}_i}{\sqrt{h}} = -\frac{1}{8\pi G_N}\oint_{S_\infty}\mathrm{d}^2y\,\sqrt{\sigma}\,r^j\left(K_{ij} - K h_{ij}\right).\;}$$

两点关键核对：

1. **与第 10 章精准衔接**：这里的 $M_{\mathrm{ADM}}$ 逐字复现了[第 10 章 §3](10-boundary-terms-action.md)由 Brown–York 张量给出的 ADM 质量公式（并在该章自检 5 中用 Schwarzschild 解算得 $M_{\mathrm{ADM}} = M$）。$H_{\mathrm{boundary}} = N_\infty M_{\mathrm{ADM}} - N^i_\infty P_i^{\mathrm{ADM}}$ 中的负号与平直时空动量沿 $t^\mu = (N_\infty, N^i_\infty)$ 的投影 $-p_\mu t^\mu = E N_\infty - P_i N^i_\infty$ 完全一致。若加入物质场，$\mathcal{H}_i + \mathcal{H}_{m,i} = -2 D_j\pi^j{}_i - p_i^{\mathrm{matter}} = 0$ 在全空间积分后立即给出 $P_i^{\mathrm{ADM}} = P_i^{\mathrm{matter}}$（含引力波携带的动量）。
2. **与第 12 章精准衔接**：若把任意无穷远对称性矢量 $\xi$ 换进边界项，这里看到的"体哈密顿量弱为零、物理能量与动量全住在边界上"并不是 ADM 坐标分解的巧合，而是广义协变理论的普适定理——下一章[第 12 章（协变相空间与守恒荷）](12-covariant-phase-space.md)将用不依赖叶层的辛语言证明 $\delta H_\xi = \int_{\partial\Sigma}(\delta\boldsymbol{Q}_\xi - i_\xi\boldsymbol{\theta})$，把 ADM 质量、Komar 荷、Wald 黑洞熵与角点 boost 荷统一起来。

此外，在 Regge–Teitelboim 视角下，如果漏掉 $H_{\mathrm{boundary}}$，对体哈密顿量做变分 $\delta\int N\mathcal{H}$ 时，来自 $\delta({}^{(3)}R)$ 的两次分部积分会在 $S_\infty$ 留下非零边界项，使变分 $\delta H/\delta h_{ij}$ **根本不存在**。加上 $H_{\mathrm{boundary}}$ 正是使哈密顿变分原理泛函可微的必要条件——它与作用量里加 GHY 项是同一件事的正则版。

## 7. 正则量子化、Wheeler–DeWitt 方程与时间问题

### 7.1 Dirac 量子化与 Wheeler–DeWitt 方程

按照 Dirac 对第一类约束的量子化纲领（恢复 $\hbar$），把空间度规与共轭动量提升为作用在位形波泛函 $\Psi[h_{ij}]$ 上的算符：

$$\hat h_{ij}(x)\,\Psi[h] = h_{ij}(x)\,\Psi[h], \qquad \hat\pi^{ij}(x)\,\Psi[h] = -i\hbar\frac{\delta}{\delta h_{ij}(x)}\Psi[h].$$

物理态必须被全部第一类约束算符湮灭：

1. **量子动量约束**：

$$\hat{\mathcal{H}}_i\,\Psi[h] = 2i\hbar\,h_{ij}D_k\frac{\delta\Psi[h]}{\delta h_{kj}} = 0.$$

由 $D[\vec N]$ 生成空间微分同胚可知，它要求 $\Psi[h + \pounds_{\vec N}h] = \Psi[h]$，即波泛函不依赖空间坐标选择，只依赖于三维几何等价类 $[h]$（所有三维几何构成的空间称为 **Wheeler 超空间** superspace）。

2. **Wheeler–DeWitt 方程**（量子超哈密顿约束）：

$$\boxed{\;\hat{\mathcal{H}}\,\Psi[h] = \left[-16\pi G_N\hbar^2\,G_{ijkl}\frac{\delta^2}{\delta h_{ij}\delta h_{kl}} - \frac{\sqrt{h}}{16\pi G_N}{}^{(3)}R\right]\Psi[h] = 0.\;}$$

（这里略去了泛函二阶导数在同一点处的正则化与排序细节。）

### 7.2 与参数化粒子玩具模型的精确对照

Wheeler–DeWitt 方程最令人震撼的特征是：**等式右边是零，而不是 $i\hbar\partial_t\Psi$**。宇宙波泛函 $\Psi[h]$ 中完全没有外部时间参数 $t$——这就是[QFT 书第 8 阶段 01 篇 §4.2](../../qft-sm/docs/stage-08-quantum-gravity/01-why-quantum-gravity-is-hard.md)提出的**时间问题**（problem of time）。

它的力学本质在[理论力学书第 12 章 §3.4](../../classical-mechanics/docs/12-constraints-dirac-theory.md)与[QFT 书第 8 阶段 01 篇自检 4](../../qft-sm/docs/stage-08-quantum-gravity/01-why-quantum-gravity-is-hard.md)的**参数化粒子玩具模型**中已完全暴露。把两者并排对照：

| 要素 | 参数化相对论粒子（$S = \int\mathrm{d}\tau(p_\mu\dot x^\mu - N\mathcal{H})$） | ADM 广义相对论（无边 / 闭合宇宙） |
|---|---|---|
| 冗余参数 | 世界线参数 $\tau$（重参数化规范） | 叶层坐标 $(t, x^i)$（四维微分同胚） |
| 位形变量 | 粒子坐标 $x^\mu(\tau) = (t(\tau), \mathbf{x}(\tau))$ | 三维空间度规 $h_{ij}(t, \mathbf{x})$ |
| 拉格朗日乘子 | einbein $N(\tau)$（$\pi_N \approx 0$） | lapse $N$ 与 shift $N^i$（$\pi_N, \pi_i \approx 0$） |
| 核心第一类约束 | 质壳约束 $\mathcal{H} = p_\mu p^\mu + m^2 \approx 0$ | 超哈密顿约束 $\mathcal{H} \approx 0$ 与动量约束 $\mathcal{H}_i \approx 0$ |
| 哈密顿量结构 | $H_T = N\mathcal{H} \approx 0$ | $H_{\mathrm{ADM}} = \int(N\mathcal{H} + N^i\mathcal{H}_i) \approx 0$ |
| 量子物理态方程 | Klein–Gordon 方程 $(-\hbar^2\Box + m^2)\psi(t,\mathbf{x}) = 0$ | Wheeler–DeWitt 方程 $\hat{\mathcal{H}}\Psi[h] = 0$ |
| 物理演化的恢复 | 取内部变量 $x^0 = t$ 为时钟，问 $\mathbf{x}$ 相对 $t$ 的关联 | 选几何体积/物质场作内部时钟（见自检 5），或转向边界/角点时钟 |

### 7.3 时间问题的实质与出路

对照表说明，时间问题并不是"算错了"，而是**广义协变性下坐标时间 $t$ 本身属于规范冗余**的必然推论。由于 $H_{\mathrm{bulk}}$ 是约束，沿 $t$ 的推进等价于规范变换，物理可观测量（Dirac 可观测量，即与所有约束对易的量）必须与 $H_{\mathrm{bulk}}$ 对易，看起来仿佛"冻结"不动。

目前处理时间问题主要有三条路径：

1. **内部时钟与关系性演化**：不在时空外找 $t$，而是利用 DeWitt 超度规的负号方向（如宇宙体积 $a$）或单调演化的物质场 $\phi$ 当作内部时钟（自检 5 的迷你超空间模型正是典型演示），把演化重新诠释为"某自由度相对于时钟自由度的条件概率"。但在一般弯曲时空中，不存在全局单调的好时钟，且不同时钟选择是否量子等价仍未解决。
2. **渐近边界时钟**：在渐近平直（或渐近 AdS）时空中，$H_{\mathrm{boundary}} \neq 0$，无穷远观测者的固有时间不是规范冗余，演化由非零边界哈密顿量 $H_{\mathrm{boundary}}$ 驱动（这正是 AdS/CFT 避开时间问题的关键机制）。
3. **先解约束 / 零锥与角点量子化**：绕过在全相空间里强加含结构函数的 $\hat{\mathcal{H}}\Psi = 0$，改用协变相空间（[第 12 章](12-covariant-phase-space.md)）或零超曲面初值（第 8–10 章），在约束解空间与角点面积/boost 荷上构造量子代数（直通[QFT 书第 9 阶段](../../qft-sm/docs/stage-09-algebraic-quantum-gravity/04-null-canonical-gravity-black-hole-entropy.md)）。

## 小结

| 模块 | 核心结果 | 物理与几何含义 |
|---|---|---|
| 3+1 分解 | $\mathrm{d}s^2 = -N^2\mathrm{d}t^2 + h_{ij}(\mathrm{d}x^i+N^i\mathrm{d}t)(\mathrm{d}x^j+N^j\mathrm{d}t)$，$\sqrt{-g} = N\sqrt{h}$ | $N$ 管法向固有时，$N^i$ 管切片内坐标滑移 |
| 外曲率与分解 | $K_{ij} = \frac{1}{2N}(\dot h_{ij} - D_i N_j - D_j N_i)$，$R = {}^{(3)}R + K_{ij}K^{ij} - K^2 + 2\nabla_\mu(Kn^\mu - a^\mu)$ | $K_{ij}$ 是广义速度；全散度与 GHY 边界项抵消 |
| 正则动量 | $\pi^{ij} = \frac{\sqrt{h}}{16\pi G_N}(K^{ij} - K h^{ij})$，$\pi_N \approx 0$，$\pi_i \approx 0$ | 仅 $h_{ij}$ 为动力学变量，$N, N^i$ 为拉格朗日乘子 |
| ADM 哈密顿量 | $H_{\mathrm{ADM}} = \int(N\mathcal{H} + N^i\mathcal{H}_i) + H_{\mathrm{boundary}}$ | 4 个第一类约束把 12 维相空间裁为 $(12 - 8)/2 = 2$ 个自由度 |
| 约束代数 | $\{H[N], H[M]\} = D[h^{ij}(N\partial_i M - M\partial_i N)]$ | 含场依赖结构函数 $h^{ij}(x)$，非真正李代数 |
| 边界与量子化 | $H_{\mathrm{boundary}} = N_\infty M_{\mathrm{ADM}} - N^i_\infty P_i^{\mathrm{ADM}}$；$\hat{\mathcal{H}}\Psi[h] = 0$ | 能量住在无穷远边界；无边时哈密顿量为零引发时间问题 |

**通向下游的接口**：本章走的是"先选 3+1 切片、再建正则相空间"的路线，清楚暴露了约束、边界荷与结构函数障碍；下一章[第 12 章（协变相空间与守恒荷）](12-covariant-phase-space.md)将放弃叶层切片，直接在解空间上构造协变辛形式 $\Omega$，从更一般、更优雅的角度重新推导边界荷（Komar、ADM、Wald 熵与角点荷），并作为[QFT 书第 8–9 阶段](../../qft-sm/docs/stage-08-quantum-gravity/01-why-quantum-gravity-is-hard.md)量子引力路线的直接起点。

## 自检问题

**1.** 从 ADM 线元 $\mathrm{d}s^2 = -N^2\mathrm{d}t^2 + h_{ij}(\mathrm{d}x^i + N^i\mathrm{d}t)(\mathrm{d}x^j + N^j\mathrm{d}t)$ 出发，显式验证分块逆度规 $g^{\mu\nu}$、行列式关系 $\sqrt{-g} = N\sqrt{h}$，并验证 $n^\mu = (N^{-1}, -N^{-1}N^i)$ 满足 $g_{\mu\nu}n^\mu n^\nu = -1$ 与 $h^\mu{}_\nu n^\nu = 0$。

<details markdown="1"><summary>点击显示答案</summary>

展开 ADM 线元得 $g_{00} = -N^2 + N_k N^k$、$g_{0i} = N_i$、$g_{ij} = h_{ij}$（其中 $N_i \equiv h_{ij}N^j$）。验证分块乘积 $g_{\mu\rho}g^{\rho\nu}$：

- $(\mu,\nu) = (0,0)$：

$$(-N^2 + N_k N^k)(-N^{-2}) + N_k(N^{-2}N^k) = 1 - N^{-2}N_k N^k + N^{-2}N_k N^k = 1.$$

- $(\mu,\nu) = (0,j)$：

$$(-N^2 + N_k N^k)(N^{-2}N^j) + N_k(h^{kj} - N^{-2}N^k N^j) = -N^j + N^{-2}N_k N^k N^j + N^j - N^{-2}N_k N^k N^j = 0.$$

- $(\mu,\nu) = (i,0)$：

$$N_i(-N^{-2}) + h_{ik}(N^{-2}N^k) = -N^{-2}N_i + N^{-2}N_i = 0.$$

- $(\mu,\nu) = (i,j)$：

$$N_i(N^{-2}N^j) + h_{ik}(h^{kj} - N^{-2}N^k N^j) = N^{-2}N_i N^j + \delta_i^j - N^{-2}N_i N^j = \delta_i^j.$$

故分块逆度规完全正确。

**行列式**：利用矩阵逆的 $(0,0)$ 元素等于余子式与行列式之比：

$$g^{00} = \frac{\det(g_{ij})}{\det(g_{\mu\nu})} = \frac{h}{g}.$$

而由上已证 $g^{00} = -N^{-2}$，立即得 $g = -N^2 h$。因 $h_{ij}$ 正定（$h \gt 0$）且 $N \gt 0$，开方即得

$$\sqrt{-g} = N\sqrt{h}.$$

（也可以直接做初等行/列变换把 $g_{\mu\nu}$ 对角化为 $\mathrm{diag}(-N^2, h_{ij})$，结果相同。）

**单位法矢验证**：对 $n^\mu = (N^{-1}, -N^{-1}N^i)$，先计算其协变分量 $n_\mu = g_{\mu\nu}n^\nu$：

$$n_0 = (-N^2 + N_k N^k)\frac{1}{N} + N_k\left(-\frac{N^k}{N}\right) = -N,$$

$$n_i = N_i\frac{1}{N} + h_{ik}\left(-\frac{N^k}{N}\right) = 0.$$

于是 $g_{\mu\nu}n^\mu n^\nu = n_\mu n^\mu = (-N)(N^{-1}) + 0 = -1$。进一步，投影张量 $h^\mu{}_\nu = \delta^\mu_\nu + n^\mu n_\nu$ 作用在 $n^\nu$ 上：

$$h^\mu{}_\nu n^\nu = n^\mu + n^\mu(n_\nu n^\nu) = n^\mu - n^\mu = 0.$$

可见 $n^\mu$ 是垂直于一切空间切矢的单位类时法矢。

</details>

**2.** 从 $K_{\mu\nu} = \frac{1}{2}\pounds_n h_{\mu\nu}$ 与 $t^\mu = N n^\mu + N^\mu$ 严格推导 $K_{ij} = \frac{1}{2N}(\dot h_{ij} - D_i N_j - D_j N_i)$；再对平直空间切片的 FLRW 度规 $\mathrm{d}s^2 = -\mathrm{d}t^2 + a(t)^2\delta_{ij}\mathrm{d}x^i\mathrm{d}x^j$ 算出 $K_{ij}$、$\pi^{ij}$，并验证含物质超哈密顿约束 $\mathcal{H} + \sqrt{h}\,\rho = 0$ 精确给出 Friedmann 方程 $H^2 = \frac{8\pi G_N}{3}\rho$。

<details markdown="1"><summary>点击显示答案</summary>

**推导 $K_{ij}$**：由 Lie 导数定义，对任意函数 $N$ 与矢量 $n^\mu$，

$$\pounds_{N n} h_{\mu\nu} = N n^\rho\partial_\rho h_{\mu\nu} + h_{\rho\nu}\partial_\mu(N n^\rho) + h_{\mu\rho}\partial_\nu(N n^\rho) = N\pounds_n h_{\mu\nu} + (h_{\rho\nu}n^\rho)\partial_\mu N + (h_{\mu\rho}n^\rho)\partial_\nu N.$$

因为 $h_{\rho\nu}n^\rho = 0$，后两项恒为零，故 $N\pounds_n h_{\mu\nu} = \pounds_{N n} h_{\mu\nu}$。将 $N n^\mu = t^\mu - N^\mu$ 代入并取空间分量 $(i, j)$：

$$2N K_{ij} = \pounds_t h_{ij} - \pounds_{\vec N} h_{ij}.$$

在适配坐标 $(t, x^i)$ 下，$t^\mu = \delta^\mu_0$，故 $\pounds_t h_{ij} = \partial_t h_{ij} = \dot h_{ij}$；而 $N^\mu = (0, N^k)$ 纯空间，三维空间 Lie 导数为

$$\pounds_{\vec N} h_{ij} = N^k\partial_k h_{ij} + h_{kj}\partial_i N^k + h_{ik}\partial_j N^k = D_i N_j + D_j N_i,$$

其中第二步把普通导数换成三维协变导数（$D_k h_{ij} = 0$，且三维克氏符项自动相消）。两式相减除以 $2N$ 即得

$$K_{ij} = \frac{1}{2N}\left(\dot h_{ij} - D_i N_j - D_j N_i\right).$$

**FLRW 检验**：这里 $N = 1$、$N^i = 0$、$h_{ij} = a^2\delta_{ij}$、$h^{ij} = a^{-2}\delta^{ij}$、$\sqrt{h} = a^3$，空间曲率 ${}^{(3)}R = 0$。记 Hubble 参数 $H \equiv \dot a / a$：

$$K_{ij} = \frac{1}{2}\dot h_{ij} = a\dot a\,\delta_{ij} = H h_{ij}, \qquad K^{ij} = H h^{ij}, \qquad K = h^{ij}K_{ij} = 3H.$$

由此得 $K_{ij}K^{ij} = 3H^2$、$K^2 = 9H^2$，共轭动量为

$$\pi^{ij} = \frac{\sqrt{h}}{16\pi G_N}(K^{ij} - K h^{ij}) = -\frac{a^3 H}{8\pi G_N}h^{ij} = -\frac{a\dot a}{8\pi G_N}\delta^{ij}.$$

代入超哈密顿约束 $\mathcal{H} = \frac{\sqrt{h}}{16\pi G_N}(K_{ij}K^{ij} - K^2 - {}^{(3)}R)$：

$$\mathcal{H} = \frac{a^3}{16\pi G_N}(3H^2 - 9H^2) = -\frac{3a^3}{8\pi G_N}H^2.$$

加入能量密度为 $\rho$ 的物质后，总超哈密顿约束为 $\mathcal{H} + \sqrt{h}\,\rho = 0$：

$$-\frac{3a^3}{8\pi G_N}H^2 + a^3\rho = 0 \;\Longrightarrow\; H^2 = \frac{8\pi G_N}{3}\rho,$$

精确复现平直宇宙的 Friedmann 方程。

</details>

**3.** 从体拉氏量 $L_{\mathrm{bulk}} = \frac{1}{16\pi G_N}\int_\Sigma\mathrm{d}^3x\,N\sqrt{h}({}^{(3)}R + K_{ij}K^{ij} - K^2)$ 出发，完整走完 Legendre 变换：求出 $\pi^{ij}$、反解 $K^{ij}(\pi)$、代入 $\int\pi^{ij}\dot h_{ij} - L_{\mathrm{bulk}}$ 导出 $\mathcal{H}$ 与 $\mathcal{H}_i$；再解释为何在 12 维约化相空间和 20 维扩充相空间里数出的物理自由度都是 2。

<details markdown="1"><summary>点击显示答案</summary>

**求共轭动量**：保持 $h_{ij}, N, N^i$ 不变，只变分速度 $\dot h_{ij}$，则 $\delta K_{ij} = \frac{1}{2N}\delta\dot h_{ij}$。计算

$$\delta(K_{ij}K^{ij} - K^2) = 2K^{ij}\delta K_{ij} - 2K h^{ij}\delta K_{ij} = \frac{1}{N}(K^{ij} - K h^{ij})\,\delta\dot h_{ij}.$$

乘以 $\frac{N\sqrt{h}}{16\pi G_N}$，因子 $N$ 消去，读出

$$\pi^{ij} = \frac{\delta L_{\mathrm{bulk}}}{\delta\dot h_{ij}} = \frac{\sqrt{h}}{16\pi G_N}(K^{ij} - K h^{ij}).$$

**反解 $K^{ij}$**：两边与 $h_{ij}$ 缩并，利用 $h_{ij}h^{ij} = 3$ 得

$$\pi \equiv h_{ij}\pi^{ij} = \frac{\sqrt{h}}{16\pi G_N}(K - 3K) = -\frac{\sqrt{h}}{8\pi G_N}K \;\Longrightarrow\; K = -\frac{8\pi G_N}{\sqrt{h}}\pi.$$

代回 $\pi^{ij}$ 定义式解出

$$K^{ij} = \frac{16\pi G_N}{\sqrt{h}}\pi^{ij} + K h^{ij} = \frac{16\pi G_N}{\sqrt{h}}\left(\pi^{ij} - \frac{1}{2}\pi h^{ij}\right).$$

于是

$$K_{ij}K^{ij} - K^2 = \frac{(16\pi G_N)^2}{h}\left[\left(\pi_{ij} - \frac{1}{2}\pi h_{ij}\right)\left(\pi^{ij} - \frac{1}{2}\pi h^{ij}\right) - \frac{1}{4}\pi^2\right]$$

$$= \frac{(16\pi G_N)^2}{h}\left(\pi_{ij}\pi^{ij} - \pi^2 + \frac{3}{4}\pi^2 - \frac{1}{4}\pi^2\right) = \frac{(16\pi G_N)^2}{h}\left(\pi_{ij}\pi^{ij} - \frac{1}{2}\pi^2\right).$$

**Legendre 变换**：由 $\dot h_{ij} = 2N K_{ij} + D_i N_j + D_j N_i$ 以及 $\pi^{ij}K_{ij} = \frac{\sqrt{h}}{16\pi G_N}(K_{ij}K^{ij} - K^2)$，

$$\pi^{ij}\dot h_{ij} - \mathcal{L}_{\mathrm{bulk}} = 2N\frac{\sqrt{h}}{16\pi G_N}(K_{ij}K^{ij} - K^2) + 2\pi^{ij}D_i N_j - N\frac{\sqrt{h}}{16\pi G_N}({}^{(3)}R + K_{ij}K^{ij} - K^2)$$

$$= N\left[\frac{16\pi G_N}{\sqrt{h}}\left(\pi_{ij}\pi^{ij} - \frac{1}{2}\pi^2\right) - \frac{\sqrt{h}}{16\pi G_N}{}^{(3)}R\right] - 2 N_j D_i\pi^{ij} + 2 D_i(\pi^{ij}N_j).$$

对 $\Sigma$ 积分，最后一项化为 $S_t$ 上的边界项，体项直接读出

$$\mathcal{H} = \frac{16\pi G_N}{\sqrt{h}}\left(\pi_{ij}\pi^{ij} - \frac{1}{2}\pi^2\right) - \frac{\sqrt{h}}{16\pi G_N}{}^{(3)}R, \qquad \mathcal{H}_i = -2 h_{ij}D_k\pi^{kj}.$$

**两种相空间的自由度计数**：

1. **20 维扩充相空间**：位形变量为全部 10 个度规分量 $(N, N^i, h_{ij})$，配 10 个动量 $(\pi_N, \pi_i, \pi^{ij})$，相空间每点 20 维。主约束 $\pi_N \approx 0, \pi_i \approx 0$ 共 4 个，一致性条件产生的次级约束 $\mathcal{H} \approx 0, \mathcal{H}_i \approx 0$ 共 4 个，总计 $F = 8$ 个第一类约束、$S = 0$ 个第二类约束。物理自由度 $N_{\mathrm{dof}} = (20 - 2\times 8)/2 = 2$。
2. **12 维约化相空间**：因为 $\pi_N \approx 0, \pi_i \approx 0$ 直接生成 $N, N^i$ 的任意平移规范变换，我们可以把 $(N, N^i)$ 降格为外部拉格朗日乘子（相当于先商掉这 4 对正则变量与 4 个主约束，砍掉 $2\times 4 = 8$ 维），留下 $(h_{ij}, \pi^{ij})$ 共 12 维相空间与 $F = 4$ 个第一类约束 $\mathcal{H}, \mathcal{H}_i$。物理自由度 $N_{\mathrm{dof}} = (12 - 2\times 4)/2 = 2$。

两者完全等价：每增加一对无动力学的乘子坐标及其主约束，相空间加 2 维，第一类约束加 1 个（砍 2 维），净自由度不变。

</details>

**4.** 显式计算涂抹超哈密顿约束的 Poisson 括号 $\{H[N], H[M]\}$，说明为何只有动能项与空间曲率项的交叉导数项存活（且含 $\pi D^2 N$ 的项如何精确抵消），由此推出 $\{H[N], H[M]\} = D[h^{ij}(N\partial_i M - M\partial_i N)]$，并讨论其中的结构函数 $h^{ij}(x)$ 为何阻碍正则量子化。

<details markdown="1"><summary>点击显示答案</summary>

将 $\mathcal{H} = T + V$ 拆成动能项 $T = \frac{16\pi G_N}{\sqrt{h}}(\pi_{ij}\pi^{ij} - \frac{1}{2}\pi^2)$ 与势能项 $V = -\frac{\sqrt{h}}{16\pi G_N}{}^{(3)}R$。在

$$\{H[N], H[M]\} = \int_\Sigma\mathrm{d}^3x\left(\frac{\delta H[N]}{\delta h_{ij}}\frac{\delta H[M]}{\delta\pi^{ij}} - \frac{\delta H[M]}{\delta h_{ij}}\frac{\delta H[N]}{\delta\pi^{ij}}\right)$$

中：

- $\{T[N], T[M]\} = 0$，因为 $T$ 不含导数，变分项均正比于 $N(x)M(x)$，对 $(N, M)$ 对称，相减恒为零；
- $\{V[N], V[M]\} = 0$，因为 $V$ 不含 $\pi^{ij}$；
- 在 $\{V[N], T[M]\}$ 中，所有不含 $N$ 空间导数的项同样正比于 $N(x)M(x)$，在反对称化 $(N \leftrightarrow M)$ 下全部抵消！因此**只需保留 $\delta V[N]/\delta h_{ij}$ 中带有 $N$ 二阶导数的项**。

由三维 Palatini 恒等式，$h^{ij}\delta{}^{(3)}R_{ij} = D^i D^j\delta h_{ij} - h^{ij}D^2\delta h_{ij}$。代入 $\delta V[N]$ 并做两次分部积分（$N, M$ 紧支，无边界项）：

$$\delta V[N] \supset -\frac{1}{16\pi G_N}\int_\Sigma\mathrm{d}^3x\,N\sqrt{h}\left(D^i D^j\delta h_{ij} - h^{ij}D^2\delta h_{ij}\right) = -\frac{1}{16\pi G_N}\int_\Sigma\mathrm{d}^3x\,\sqrt{h}\left(D^i D^j N - h^{ij}D^2 N\right)\delta h_{ij}.$$

而动能项对动量的变分为

$$\frac{\delta T[M]}{\delta\pi^{ij}} = \frac{16\pi G_N}{\sqrt{h}}\,M\left(2\pi_{ij} - \pi h_{ij}\right).$$

两者相乘，因子 $\frac{16\pi G_N}{\sqrt{h}}$ 恰好约去：

$$\left.\frac{\delta H[N]}{\delta h_{ij}}\right|_{\text{deriv}}\frac{\delta H[M]}{\delta\pi^{ij}} = -M\left(D^i D^j N - h^{ij}D^2 N\right)\left(2\pi_{ij} - \pi h_{ij}\right).$$

逐项展开括弧（利用 $h^{ij}\pi_{ij} = \pi$ 与 $h^{ij}h_{ij} = 3$）：

$$= -M\left(2\pi^{ij}D_i D_j N - \pi D^2 N - 2\pi D^2 N + 3\pi D^2 N\right) = -2M\pi^{ij}D_i D_j N.$$

可以看到，三个含 $\pi D^2 N$ 的项系数为 $-1 - 2 + 3 = 0$，精确抵消！再做 $(N \leftrightarrow M)$ 反对称化：

$$\{H[N], H[M]\} = \int_\Sigma\mathrm{d}^3x\,(-2\pi^{ij})\left(M D_i D_j N - N D_i D_j M\right).$$

因为 $(D_i M)(D_j N) - (D_i N)(D_j M)$ 对 $(i, j)$ 反对称而 $\pi^{ij}$ 对称，故 $M D_i D_j N - N D_i D_j M$ 可写作全散度 $D_i(M D_j N - N D_j M)$。再做一次分部积分：

$$\{H[N], H[M]\} = \int_\Sigma\mathrm{d}^3x\,2(D_i\pi^{ij})\left(M D_j N - N D_j M\right)$$

$$= \int_\Sigma\mathrm{d}^3x\,\left(-2 D_i\pi^{ij}\right)\left(N\partial_j M - M\partial_j N\right) = \int_\Sigma\mathrm{d}^3x\,h^{ij}\left(N\partial_i M - M\partial_i N\right)\mathcal{H}_j = D\!\left[h^{ij}(N\partial_i M - M\partial_i N)\right].$$

**量子化障碍**：右边出现的是动力学场 $h^{ij}(x)$ 与约束 $\mathcal{H}_j(x)$ 的乘积。在经典力学里两者可交换，因此只要 $\mathcal{H}_j = 0$ 括号就弱为零。但在量子力学里 $\hat h^{ij}(x)$ 与 $\hat{\mathcal{H}}_j(x)$ 互不对易（因 $\hat{\mathcal{H}}_j$ 含 $\hat\pi^{kl}$）；为了使物理态 $\hat{\mathcal{H}}\Psi = \hat{\mathcal{H}}_j\Psi = 0$ 自洽，必须保证对易子 $[\hat{\mathcal{H}}(x), \hat{\mathcal{H}}(y)]$ 里的 $\hat{\mathcal{H}}_j$ 严格排在 $\hat h^{ij}$ 的右边，且不能出现反常中心荷。由于 $\hat{\mathcal{H}}$ 本身含同一点处二次泛函导数，任何正则化与算符排序的微小改变都会破坏这种封闭性，导致 Dirac 量子化程序在连续时空中极难严格闭合。

</details>

**5.** 考虑平直空间切片的均匀各向同性宇宙（迷你超空间模型）$\mathrm{d}s^2 = -N(t)^2\mathrm{d}t^2 + a(t)^2\delta_{ij}\mathrm{d}x^i\mathrm{d}x^j$（空间坐标体积取 $V_0$）耦合一个均匀无质量自由标量场 $\phi(t)$。写出总作用量、求出正则动量 $(p_a, p_\phi, p_N)$ 与哈密顿约束 $\mathcal{H}_{\mathrm{mini}} \approx 0$；引入变量 $\alpha = \ln a$ 写出 Wheeler–DeWitt 方程，并说明它如何与参数化相对论粒子精确对应，以及如何用 $\phi$ 作内部时钟恢复动力学演化。

<details markdown="1"><summary>点击显示答案</summary>

**总作用量**：由题设 $h_{ij} = a^2\delta_{ij}$、$\sqrt{h} = a^3$、${}^{(3)}R = 0$，外曲率为 $K_{ij} = \frac{1}{2N}\dot h_{ij} = \frac{a\dot a}{N}\delta_{ij}$，故 $K^i{}_j = \frac{\dot a}{Na}\delta^i_j$、$K = \frac{3\dot a}{Na}$、$K_{ij}K^{ij} - K^2 = -\frac{6\dot a^2}{N^2 a^2}$。代入 ADM 体作用量：

$$S_{\mathrm{grav}} = \frac{V_0}{16\pi G_N}\int\mathrm{d}t\,N a^3\left(-\frac{6\dot a^2}{N^2 a^2}\right) = -\frac{3 V_0}{8\pi G_N}\int\mathrm{d}t\,\frac{a\dot a^2}{N}.$$

无质量均匀标量场作用量 $S_\phi = \int\mathrm{d}^4x\,\sqrt{-g}\left(-\frac{1}{2}g^{\mu\nu}\partial_\mu\phi\partial_\nu\phi\right) = \frac{V_0}{2}\int\mathrm{d}t\,\frac{a^3\dot\phi^2}{N}$。于是总拉氏量为

$$L = \frac{V_0}{N}\left(-\frac{3}{8\pi G_N}a\dot a^2 + \frac{1}{2}a^3\dot\phi^2\right).$$

注意标度因子 $a$ 的动能项自带负号——它正是 DeWitt 超度规 $(-,+,+,+,+,+)$ 共形模负号在迷你超空间里的化身。

**正则动量与哈密顿约束**：

$$p_a = \frac{\partial L}{\partial\dot a} = -\frac{3 V_0}{4\pi G_N}\frac{a\dot a}{N}, \qquad p_\phi = \frac{\partial L}{\partial\dot\phi} = \frac{V_0 a^3\dot\phi}{N}, \qquad p_N = \frac{\partial L}{\partial\dot N} \approx 0.$$

反解速度 $\dot a = -\frac{4\pi G_N N}{3 V_0 a}p_a$、$\dot\phi = \frac{N}{V_0 a^3}p_\phi$，作 Legendre 变换：

$$H = p_a\dot a + p_\phi\dot\phi - L = N\,\frac{1}{V_0 a^3}\left(-\frac{2\pi G_N}{3}a^2 p_a^2 + \frac{1}{2}p_\phi^2\right) \equiv N\mathcal{H}_{\mathrm{mini}}.$$

一致性条件 $\dot p_N = \{p_N, H\} = -\mathcal{H}_{\mathrm{mini}} \approx 0$ 给出唯一的哈密顿约束（代入 $N=1$ 即还原 Friedmann 方程 $(\dot a/a)^2 = \frac{4\pi G_N}{3}\dot\phi^2$）。

**换元与 Wheeler–DeWitt 方程**：令 $\alpha = \ln a$，则共轭动量 $p_\alpha = a p_a$，约束化为极为对称的形式：

$$\mathcal{H}_{\mathrm{mini}} = \frac{e^{-3\alpha}}{V_0}\left(-\frac{2\pi G_N}{3}p_\alpha^2 + \frac{1}{2}p_\phi^2\right) \approx 0.$$

正则量子化 $p_\alpha \to -i\hbar\partial_\alpha$、$p_\phi \to -i\hbar\partial_\phi$（采用对 $\alpha$ 对称的自然排序，消去整体正因子 $e^{-3\alpha}/V_0$），得到迷你超空间的 Wheeler–DeWitt 方程：

$$\left(\frac{\partial^2}{\partial\phi^2} - \frac{4\pi G_N}{3}\frac{\partial^2}{\partial\alpha^2}\right)\Psi(\alpha, \phi) = 0.$$

**与参数化粒子的对照及内部时钟**：

上式在数学上与 1+1 维无质量相对论粒子的质壳/Klein–Gordon 方程 $(-\partial_t^2 + \partial_x^2)\psi(t, x) = 0$ **完全同构**！其中 $(\alpha, \phi)$ 对应粒子的二维时空坐标，lapse $N(t)$ 对应世界线 einbein，而原坐标时间 $t$ 彻底从方程中消失。

在经典解中，$\dot\phi = p_\phi / (V_0 a^3)$ 在 $p_\phi \neq 0$ 时严格单调不变号，因此可以把标量场 $\phi$ 选作**内部时钟**（关系性时间）：把波函数写成沿 $\phi$ 的正频解

$$\Psi(\alpha, \phi) = \int\mathrm{d}k\,c(k)\exp\!\left[i k\left(\alpha \pm \sqrt{\frac{4\pi G_N}{3}}\,\phi\right)\right],$$

就可以问"当标量场读数为 $\phi$ 时，宇宙对数尺度 $\alpha = \ln a$ 的概率分布是什么"，从而在不引入任何外部时间 $t$ 的前提下恢复出宇宙膨胀（或收缩）的关系性量子演化。

</details>

## 参考

- R. M. Wald, *General Relativity* (University of Chicago Press, 1984), Appendix E.2（3+1 分解、ADM 哈密顿量与边界项的严格推导）与 Chapter 11.2（渐近平直与 ADM 质量/动量）。
- E. Poisson, *A Relativist's Toolkit* (Cambridge University Press, 2004), Chapter 4.2–4.3（ADM 分解、全散度与 GHY 抵消、ADM 质量与动量的清晰计算）。
- S. Carroll, *Spacetime and Geometry* (Addison-Wesley, 2004), Appendix G（ADM 形式入门）。
- M. Henneaux & C. Teitelboim, *Quantization of Gauge Systems* (Princeton University Press, 1992), Chapter 1 & Chapter 4（第一类约束、结构函数与一般约束代数）。
- C. Kiefer, *Quantum Gravity* (Oxford University Press, 3rd ed., 2012), Chapter 4–5（Dirac 超曲面形变代数、Wheeler–DeWitt 方程、迷你超空间与时间问题）。
- 本仓库上下游关联：[第 5 章（EH 作用量）](05-einstein-equations-eh-action.md)、[第 10 章（带边界的作用量）](10-boundary-terms-action.md)、[第 12 章（协变相空间与守恒荷）](12-covariant-phase-space.md)；[理论力学书第 12 章（约束系统与 Dirac 理论）](../../classical-mechanics/docs/12-constraints-dirac-theory.md)；[QFT 书第 8 阶段 01 篇（为什么引力难量子化）](../../qft-sm/docs/stage-08-quantum-gravity/01-why-quantum-gravity-is-hard.md)。
