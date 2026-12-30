# 湍流的数学理论：能量级串、Kolmogorov 标度与反常耗散

> 路线图位置：分析与偏微分方程 · 第 7 章
> 前置知识：[第 1 章](./01-measure-lebesgue-lp.md)（$L^p$ 空间、Hölder 与 Minkowski 不等式）、[第 2 章](./02-hilbert-spaces-spectral-theory.md)（Hilbert 空间与紧自伴算子谱定理）、[第 5 章](./05-distributions-sobolev-elliptic-pde.md)（分布、Sobolev 空间、Poincaré 不等式与磨光逼近）、[第 6 章](./06-heat-stokes-navier-stokes-pde.md)（Leray–Hopf 弱解、能量不等式与 Stokes 算子特征基）；物理背景参见[理论力学第 16 章](../../classical-mechanics/docs/16-fluid-mechanics-navier-stokes.md)（Navier–Stokes 方程与涡量）与[热统第 17 章](../../thermal-physics/docs/17-fluctuation-theory.md)（统计涨落与非平衡平均）。
> 学习目标：从不可压缩 Navier–Stokes 方程的涡量动力学出发，对比三维涡旋拉伸的正向能量级串与二维涡拟能守恒所迫使的 Fjørtoft 逆向能量级串；掌握 Richardson 级串图像、Kolmogorov 1941（K41）统计理论（耗散尺度 $\eta$、$-5/3$ 能谱、$4/5$ 精确律与阵发性修正）；完整证明无界或周期盒上 Doering–Foias（2002）能量耗散率的无条件严格上界，并剖析对应下界为何极其困难；完整证明 Onsager 猜想的正向（Constantin–E–Titi 1994 的 $C^\alpha$ 磨光交换子估计），理解凸积分对负向的解决及与物理无黏极限之间的鸿沟；最终精准陈述并剖析 John Baez 提出的 Post-Millennium Problem 5（"湍流第零定律"与通有全局正则性猜想）。

---

**符号与约定**：本章考虑常密度不可压缩流体，取密度 $\rho_0 \equiv 1$（吸收进压强 $p$ 与单位质量外力 $\mathbf{f}$ 中），于是不可压缩 Navier–Stokes 方程写作

$$\partial_t\mathbf{v} + (\mathbf{v}\cdot\nabla)\mathbf{v} + \nabla p = \nu\Delta\mathbf{v} + \mathbf{f}, \qquad \nabla\cdot\mathbf{v} = 0,$$

其中 $\nu \gt 0$ 为运动黏度，单位质量动能为 $\frac{1}{2}\lvert\mathbf{v}\rvert^2$，单位质量能量耗散率为 $\varepsilon = \nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle$。对两个 $3\times 3$ 矩阵（或二阶张量）$A, B$，记 Frobenius 内积 $A\colon B = \sum_{i,j=1}^3 A_{ij} B_{ij}$ 及范数 $\lvert A\rvert = (A\colon A)^{1/2}$；张量积 $(\mathbf{u}\otimes\mathbf{w})_{ij} = u_i w_j$，梯度矩阵 $(\nabla\mathbf{v})_{ij} = \partial_i v_j$。本章为数学分析讲义，物理书的自然单位与度规号差约定不适用。

---

## 1. 一句话总结

**高 Reynolds 数三维湍流的核心谜题叫"反常耗散"（湍流第零定律）：哪怕黏度 $\nu \to 0^+$，三维涡旋拉伸仍把动能一路压碎到 Kolmogorov 尺度 $\eta = (\nu^3/\varepsilon)^{1/4}$ 上耗散掉，使耗散率保持 $\varepsilon \asymp U^3/L \gt 0$；数学上，我们十行就能证明所有解的能量耗散都不超过 $c_1 U^3/L$（Doering–Foias），也已完全锁死无黏 Euler 弱解能量守恒的临界 Hölder 指数恰为 Onsager 的 $\alpha = 1/3$（与 K41 标度 $\lvert\delta_\ell\mathbf{v}\rvert \sim \ell^{1/3}$ 严丝合缝），但要证明物理无黏极限在"概率 $1$ 通有初值与外力"下既光滑不爆破又满足耗散下界 $\varepsilon \ge c\,U^3/L$，正是 Post-Millennium Problem 5 留给现代 PDE 的终极山峰。**

---

## 2. 三维涡旋拉伸与二维逆向级串：两个截然不同的湍流世界

在[第 6 章](./06-heat-stokes-navier-stokes-pde.md)中我们看到，二维不可压缩 Navier–Stokes 方程存在全局唯一光滑解，而三维的全局正则性至今悬而未决。令人惊叹的是，同样的维数鸿沟不仅支配着 PDE 的正则性，也彻底改写了湍流的物理图景：**三维湍流把能量送往小尺度并在那里剧烈耗散，而二维湍流却把能量送往大尺度，几乎无法实现反常能量耗散**。造成这两个世界天壤之别的，正是涡量方程中的唯一一项——**涡旋拉伸项**。

### 2.1 涡量方程与涡拟能平衡

定义三维速度场的**涡量**（vorticity）为 $\boldsymbol\omega = \nabla\times\mathbf{v}$，自动满足无散条件 $\nabla\cdot\boldsymbol\omega = 0$。利用向量微积分中的 Lamb 恒等式（分量验证：$(\boldsymbol\omega\times\mathbf{v})_i = \varepsilon_{ijk}\varepsilon_{jlm}(\partial_l v_m)v_k = -v_k\partial_i v_k + v_k\partial_k v_i$），可将非线性对流项改写为

$$(\mathbf{v}\cdot\nabla)\mathbf{v} = \frac{1}{2}\nabla(\lvert\mathbf{v}\rvert^2) + \boldsymbol\omega\times\mathbf{v}.$$

对 Navier–Stokes 方程两端取旋度 $\nabla\times$。梯度项 $\nabla p$ 与 $\frac{1}{2}\nabla(\lvert\mathbf{v}\rvert^2)$ 的旋度恒为零；至于 $\nabla\times(\boldsymbol\omega\times\mathbf{v})$，由恒等式 $\nabla\times(\mathbf{a}\times\mathbf{b}) = (\nabla\cdot\mathbf{b})\mathbf{a} - (\nabla\cdot\mathbf{a})\mathbf{b} + (\mathbf{b}\cdot\nabla)\mathbf{a} - (\mathbf{a}\cdot\nabla)\mathbf{b}$ 并结合 $\nabla\cdot\mathbf{v} = \nabla\cdot\boldsymbol\omega = 0$，立即得到 $\nabla\times(\boldsymbol\omega\times\mathbf{v}) = (\mathbf{v}\cdot\nabla)\boldsymbol\omega - (\boldsymbol\omega\cdot\nabla)\mathbf{v}$。于是压强彻底消去，得到**三维涡量方程**：

$$\boxed{\;\partial_t\boldsymbol\omega + (\mathbf{v}\cdot\nabla)\boldsymbol\omega = (\boldsymbol\omega\cdot\nabla)\mathbf{v} + \nu\Delta\boldsymbol\omega + \nabla\times\mathbf{f}.\;}$$

定义总动能 $E(t) = \frac{1}{2}\int_\Omega \lvert\mathbf{v}(\mathbf{x},t)\rvert^2\,\mathrm{d}x$ 与总**涡拟能**（enstrophy）$Z(t) = \frac{1}{2}\int_\Omega \lvert\boldsymbol\omega(\mathbf{x},t)\rvert^2\,\mathrm{d}x$。在周期盒 $\Omega = \mathbb{T}_L^3 = [0,L]^3_{\mathrm{per}}$（或带无滑移边界条件 $\mathbf{v}\rvert_{\partial\Omega} = \mathbf{0}$ 的有界区域，或 $\mathbb{R}^3$ 上快速衰减的流场）中，展开 $\lvert\nabla\times\mathbf{v}\rvert^2 = (\partial_j v_k)(\partial_j v_k) - (\partial_j v_k)(\partial_k v_j)$ 并对后一项分部积分两次，利用 $\nabla\cdot\mathbf{v} = 0$ 可得恒等式

$$\int_\Omega \lvert\boldsymbol\omega\rvert^2\,\mathrm{d}x = \int_\Omega \lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}x.$$

因此，能量耗散率与涡拟能直接成正比！在无外力（$\mathbf{f} = \mathbf{0}$）的自由衰减情形下，对速度方程与涡量方程分别与 $\mathbf{v}$ 和 $\boldsymbol\omega$ 作 $L^2(\mathbb{T}_L^3)$ 内积并分部积分（对流项因 $\nabla\cdot\mathbf{v} = 0$ 贡献为零），得到两条核心平衡律：

$$\frac{\mathrm{d}E}{\mathrm{d}t} = -\nu\int_{\mathbb{T}_L^3} \lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}x = -2\nu Z(t),$$

$$\frac{\mathrm{d}Z}{\mathrm{d}t} = \int_{\mathbb{T}_L^3} \boldsymbol\omega\cdot\big[(\boldsymbol\omega\cdot\nabla)\mathbf{v}\big]\,\mathrm{d}x - \nu\int_{\mathbb{T}_L^3} \lvert\nabla\boldsymbol\omega\rvert^2\,\mathrm{d}x.$$

注意被积函数 $\boldsymbol\omega\cdot[(\boldsymbol\omega\cdot\nabla)\mathbf{v}] = \sum_{i,j}\omega_i(\partial_i v_j)\omega_j = \boldsymbol\omega^\top S\,\boldsymbol\omega$，其中 $S_{ij} = \frac{1}{2}(\partial_i v_j + \partial_j v_i)$ 是对称的**应变率张量**（反对称部分在二次型中自动抵消）。

### 2.2 三维涡旋拉伸与正向能量级串

观察 $\frac{\mathrm{d}E}{\mathrm{d}t} = -2\nu Z(t)$：如果要在 $\nu \to 0^+$ 的极限下仍然维持有限的非零能量耗散率 $\varepsilon = \frac{2\nu}{L^3}\langle Z\rangle = O(1)$，流体**必须**自动把涡拟能放大到 $Z \sim \nu^{-1}$ 的量级！

在三维空间中，承担这一放大引擎的正是**涡旋拉伸项**（vortex stretching）$(\boldsymbol\omega\cdot\nabla)\mathbf{v}$。它的物理几何机制极其直观（详见[理论力学第 16 章](../../classical-mechanics/docs/16-fluid-mechanics-navier-stokes.md)）：取一段随流体运动的细涡管，截面积为 $A$、长度为 $\delta\ell$。当涡量 $\boldsymbol\omega$ 与应变率张量 $S$ 的正特征方向（拉伸方向）大致对齐时，$\boldsymbol\omega^\top S\boldsymbol\omega \gt 0$，流体把涡管拉长（$\delta\ell$ 增大）。由于流体不可压缩，体积 $A\,\delta\ell$ 守恒，涡管截面随之收窄（$A \propto (\delta\ell)^{-1}$）；在近无黏尺度上，由 Kelvin 环量定理（$\Gamma = \lvert\boldsymbol\omega\rvert A \approx \text{const}$），涡量幅值被迫成比例放大：

$$\lvert\boldsymbol\omega\rvert \propto \delta\ell, \qquad \text{横向特征尺度 } \propto (\delta\ell)^{-1/2}.$$

这一过程同时完成了两件事：**把涡量幅值拉高**（推动 $Z(t)$ 剧增）并且**把运动压缩到更小的空间尺度**（把大尺度动能不断泵向高波数，形成**正向能量级串**）。直到尺度细到黏性扩散项 $-\nu\int\lvert\nabla\boldsymbol\omega\rvert^2$ 足以刹住涡旋拉伸为止，动能便在极小尺度上被黏性转化为热。从 PDE 视角看，也正是这项二次非线性的涡旋拉伸项，使得三维 Navier–Stokes 方程至今无法得到独立于 $\nu$ 的 $H^1$ 先验界，既造就了绚烂的三维湍流，也卡住了千禧年正则性难题。

### 2.3 二维湍流与 Fjørtoft 定理（1953）

把场景切换到二维：设速度场 $\mathbf{v}(x,y,t) = (v_1(x,y,t), v_2(x,y,t), 0)$ 与 $z$ 无关。此时涡量 $\boldsymbol\omega = (0, 0, \omega(x,y,t))$ 处处垂直于流动平面（标量涡量 $\omega = \partial_x v_2 - \partial_y v_1$），因此

$$(\boldsymbol\omega\cdot\nabla)\mathbf{v} = \omega\,\partial_z\mathbf{v} \equiv \mathbf{0}!$$

**涡旋拉伸在二维中恒等于零！** 二维涡量方程退化为标量的对流–扩散方程：

$$\partial_t\omega + (\mathbf{v}\cdot\nabla)\omega = \nu\Delta\omega + \operatorname{curl}\mathbf{f}, \qquad \operatorname{curl}\mathbf{f} \equiv \partial_x f_2 - \partial_y f_1.$$

这一退化带来两条立竿见影的数学后果：

**第一，二维无黏流体同时守恒两个正定二次量。** 令 $\nu = 0, \mathbf{f} = \mathbf{0}$，不仅总动能 $E(t)$ 守恒，总涡拟能 $Z(t) = \frac{1}{2}\int_{\mathbb{T}_L^2}\omega^2\,\mathrm{d}x\,\mathrm{d}y$ 也严格守恒（事实上任意泛函 $\int F(\omega)\,\mathrm{d}x\,\mathrm{d}y$ 都是 Casimir 守恒量）。在 Fourier 空间展开 $\mathbf{v}(\mathbf{x},t) = \sum_{\mathbf{k}}\hat{\mathbf{v}}_{\mathbf{k}}(t) e^{i\mathbf{k}\cdot\mathbf{x}}$，由 $\mathbf{k}\cdot\hat{\mathbf{v}}_{\mathbf{k}} = 0$ 得 $\lvert\hat\omega_{\mathbf{k}}\rvert^2 = \lvert i\mathbf{k}\times\hat{\mathbf{v}}_{\mathbf{k}}\rvert^2 = k^2\lvert\hat{\mathbf{v}}_{\mathbf{k}}\rvert^2$（$k = \lvert\mathbf{k}\rvert$）。记各向同性化后的波数能谱为 $E(k)$，则二维无黏流动同时守恒

$$E = \int_0^\infty E(k)\,\mathrm{d}k = \text{const}, \qquad Z = \int_0^\infty k^2 E(k)\,\mathrm{d}k = \text{const}.$$

**第二，双守恒律用纯代数锁死了能量向高波数的转移——这就是 Fjørtoft 定理（1953）！**

> **定理（Fjørtoft 三波数代数定理，1953）**：设二维无黏不可压缩流中，非线性相互作用在三个波数 $0 \lt k_1 \lt k_2 \lt k_3$ 之间重新分配能量，能量改变量为 $\Delta E_1, \Delta E_2, \Delta E_3$。若能量从中间波数 $k_2$ 流出（即 $\Delta E_2 \lt 0$），则流入低波数 $k_1$ 与高波数 $k_3$ 的能量与涡拟能之比严格满足

$$\boxed{\;\frac{\Delta E_1}{\Delta E_3} = \frac{k_3^2 - k_2^2}{k_2^2 - k_1^2}, \qquad \frac{\Delta Z_3}{\Delta Z_1} = \frac{k_3^2(k_2^2 - k_1^2)}{k_1^2(k_3^2 - k_2^2)}.\;}$$

**证明**：能量守恒与涡拟能守恒分别给出两条线性约束

$$\Delta E_1 + \Delta E_2 + \Delta E_3 = 0, \qquad k_1^2\Delta E_1 + k_2^2\Delta E_2 + k_3^2\Delta E_3 = 0.$$

将第一式 $\Delta E_2 = -(\Delta E_1 + \Delta E_3)$ 代入第二式：

$$k_1^2\Delta E_1 - k_2^2(\Delta E_1 + \Delta E_3) + k_3^2\Delta E_3 = 0 \implies (k_3^2 - k_2^2)\Delta E_3 = (k_2^2 - k_1^2)\Delta E_1.$$

因 $0 \lt k_1 \lt k_2 \lt k_3$，有 $k_3^2 - k_2^2 \gt 0$ 与 $k_2^2 - k_1^2 \gt 0$。进一步解出 $\Delta E_1, \Delta E_3$ 关于 $\Delta E_2$ 的显式表达式：

$$\Delta E_1 = -\frac{k_3^2 - k_2^2}{k_3^2 - k_1^2}\,\Delta E_2, \qquad \Delta E_3 = -\frac{k_2^2 - k_1^2}{k_3^2 - k_1^2}\,\Delta E_2.$$

当 $\Delta E_2 \lt 0$ 时，$\Delta E_1 \gt 0$ 且 $\Delta E_3 \gt 0$（即中间波数向两侧同时输运能量，绝不可能单向只往高波数或只往低波数输运），二者之比恰为 $\frac{\Delta E_1}{\Delta E_3} = \frac{k_3^2 - k_2^2}{k_2^2 - k_1^2}$。再代入各波数的涡拟能增量 $\Delta Z_j = k_j^2\Delta E_j$，立刻得 $\frac{\Delta Z_3}{\Delta Z_1} = \frac{k_3^2\Delta E_3}{k_1^2\Delta E_1} = \frac{k_3^2(k_2^2 - k_1^2)}{k_1^2(k_3^2 - k_2^2)}$。证毕。

取等比波数间距（例如倍频程 $k_2/k_1 = k_3/k_2 = r \gt 1$）代入上述公式，几何反差一目了然：

$$\frac{\Delta E_1}{\Delta E_3} = \frac{r^2 k_2^2 - k_2^2}{k_2^2 - r^{-2}k_2^2} = r^2 \gt 1, \qquad \frac{\Delta Z_3}{\Delta Z_1} = r^4 \cdot r^{-2} = r^2 \gt 1.$$

以 $r = 2$（$k_1 = k_2/2,\; k_3 = 2k_2$）为例，从 $k_2$ 流出的能量中有 **$80\%$ 流向大尺度 $k_1$**，只有 $20\%$ 流向小尺度 $k_3$；而流出的涡拟能恰恰相反，**$80\%$ 流向小尺度 $k_3$**，只有 $20\%$ 流向 $k_1$！从连续能谱的角度，Chebyshev 型不等式也一行封死了二维正向能量级串的可能性：对任意高波数截断 $K \gt 0$，

$$\int_K^\infty E(k)\,\mathrm{d}k \le \frac{1}{K^2}\int_K^\infty k^2 E(k)\,\mathrm{d}k \le \frac{Z}{K^2} \xrightarrow{K\to\infty} 0.$$

因此，在二维湍流中，若在波数 $k_f$ 注入能量，便形成 Kraichnan（1967）与 Batchelor（1969）预言的**双级串**（dual cascade）：在 $k \lt k_f$ 出现向大尺度堆积的**逆向能量级串**（能谱 $E(k) \sim \varepsilon^{2/3}k^{-5/3}$，最终合并成系统尺度的大涡，如木星大红斑与行星大气急流），而在 $k \gt k_f$ 则是向小尺度输运的**正向涡拟能级串**（能谱 $E(k) \sim \eta_Z^{2/3}k^{-3}$，$\eta_Z$ 为涡拟能通量）。

### 2.4 与 Post-Millennium Problem 5 的直接联系

这一维数差异对三维湍流第零定律有一个至关重要的启示：**三维周期盒 $\mathbb{T}_L^3$ 上的二维对称流（初值与外力均不依赖 $z$，且 $v_3 = 0$）构成三维 Navier–Stokes 方程的一个严格不变子空间**！在这个子空间里：

**1.** 若无外力（$\mathbf{f} = \mathbf{0}$），由 $\frac{\mathrm{d}Z}{\mathrm{d}t} = -\nu\int\lvert\nabla\omega\rvert^2\,\mathrm{d}x \le 0$ 立得 $Z(t) \le Z(0)$ 一致于 $\nu$，于是能量耗散率满足

$$\varepsilon(t) = \frac{2\nu Z(t)}{L^3} \le \frac{2\nu Z(0)}{L^3} \xrightarrow{\nu\to 0^+} 0,$$

根本不存在反常能量耗散！

**2.** 即便加上定常光滑的二维外力 $\mathbf{f} = F\boldsymbol\phi(\mathbf{x}/L)$，利用二维涡拟能平衡也可严格证明（详见自检问题 5，Alexakis–Doering 2006）无量纲耗散因子满足 $\frac{\varepsilon}{U^3/L} \lesssim \mathrm{Re}^{-1/2} \to 0$，三维湍流第零定律依然**彻底失效**！

这从根本上解释了为什么第 6 节中 John Baez 的 Post-Millennium Problem 5 **不能**表述为"对一切初值与外力都成立"，而必须引入高斯随机系数、表述为**"以概率 $1$（通有地）成立"**的猜想——概率 $1$ 正好把二维对称流、精确层流等零测度例外子流形全部剔除出去。

---

## 3. Richardson 级串与 Kolmogorov 1941（K41）统计理论

现在回到真正的三维高 Reynolds 数湍流。在严格 PDE 证明诞生之前，物理学家通过尺度分析与统计对称性建立了一座惊人的唯象大厦——Kolmogorov 1941 理论（简称 K41）。

### 3.1 Richardson 级串与 Kolmogorov 耗散尺度

1922 年，Lewis Fry Richardson 用一首名诗描绘了三维湍流的多尺度画面：大涡套小涡，小涡吃大涡的能量，层层碎裂，直至黏性收尾。用数学语言定量刻画如下：

设外力或边界在宏观**积分尺度**（外尺度）$L$ 上注入能量，激发特征速度为 $U$ 的大涡，系统的全局 **Reynolds 数**定义为

$$\mathrm{Re} \equiv \frac{UL}{\nu}.$$

大涡的特征**翻转时间**（eddy turnover time）为 $\tau_L \sim L/U$。在 $\mathrm{Re} \gg 1$ 时，大尺度上的黏性项 $\nu\Delta\mathbf{v} \sim \nu U/L^2$ 比非线性惯性项 $(\mathbf{v}\cdot\nabla)\mathbf{v} \sim U^2/L$ 小 $\mathrm{Re}^{-1}$ 倍，可以忽略。大涡在约一个翻转时间 $\tau_L$ 内失稳破碎，把单位质量动能 $\sim U^2$ 向下传递给更小的涡，因此由大尺度设定的**能量级串通量**（亦即定常统计态下的能量耗散率）为

$$\varepsilon \sim \frac{U^2}{\tau_L} \sim \frac{U^3}{L}.$$

这一步极具物理穿透力：$\varepsilon$ 完全由大尺度搅拌参数 $(U, L)$ 决定，**与黏度 $\nu$ 无关**！黏度 $\nu$ 并不决定"耗散多少能量"，而只决定"能量要碎裂到多小的尺度才终于被黏性吃掉"。

记尺度 $\ell$ 上涡的特征速度差为 $u_\ell$，其翻转时间为 $\tau_\ell \sim \ell/u_\ell$。在无黏的中间尺度上，能量无损地逐级下传，通量守恒要求

$$\frac{u_\ell^2}{\tau_\ell} \sim \frac{u_\ell^3}{\ell} \sim \varepsilon \implies u_\ell \sim (\varepsilon\ell)^{1/3}, \qquad \tau_\ell \sim \varepsilon^{-1/3}\ell^{2/3}.$$

尺度 $\ell$ 上的**局域 Reynolds 数**随之随尺度单调减小：

$$\mathrm{Re}_\ell \equiv \frac{u_\ell\,\ell}{\nu} \sim \frac{\varepsilon^{1/3}\ell^{4/3}}{\nu}.$$

当尺度缩小到 $\mathrm{Re}_\ell \sim 1$（等价于涡翻转时间 $\tau_\ell$ 恰好等于黏性扩散时间 $\ell^2/\nu$）时，黏性耗散接管动力学，能量级串终止。这个终止尺度就是 **Kolmogorov 耗散尺度** $\eta$，连同相应的 Kolmogorov 速度 $u_\eta$ 与时间 $\tau_\eta$：

$$\boxed{\;\eta = \left(\frac{\nu^3}{\varepsilon}\right)^{1/4}, \qquad u_\eta = (\nu\varepsilon)^{1/4}, \qquad \tau_\eta = \left(\frac{\nu}{\varepsilon}\right)^{1/2}.\;}$$

（量纲核验：$[\nu] = L^2 T^{-1}$，$[\varepsilon] = L^2 T^{-3}$，故 $[\nu^3/\varepsilon] = L^6 T^{-3}/(L^2 T^{-3}) = L^4$，$\mathrm{Re}_\eta = u_\eta\eta/\nu = 1$。）将 $\varepsilon \sim U^3/L$ 代入，立得外尺度与耗散尺度之间的**尺度分离比**与三维湍流的**活跃空间自由度总数**：

$$\frac{L}{\eta} \sim L\left(\frac{U^3/L}{\nu^3}\right)^{1/4} = \mathrm{Re}^{3/4}, \qquad N_{\mathrm{dof}} \sim \left(\frac{L}{\eta}\right)^3 \sim \mathrm{Re}^{9/4}.$$

若再计入时间步长受 CFL 条件或 $\tau_\eta$ 限制（$T/\tau_\eta \sim \mathrm{Re}^{1/2}$ 至 $T/(\eta/U) \sim \mathrm{Re}^{3/4}$），对三维湍流做不带任何模型的直接数值模拟（DNS），总计算量高达 $O(\mathrm{Re}^{11/4})$ 至 $O(\mathrm{Re}^3)$！对于一架大型客机机翼（$\mathrm{Re} \sim 10^8$），仅空间网格点就需要 $\sim 10^{18}$ 个——这正是工程与地球物理流体中湍流模拟至今无比昂贵的数学根源。

### 3.2 惯性区、$-5/3$ 能谱与 $1/3$ 速度标度

当 $\mathrm{Re} \gg 1$ 时，$L/\eta \sim \mathrm{Re}^{3/4} \gg 1$，外尺度与耗散尺度之间裂开一个宽广的**惯性区**（inertial range）：

$$\eta \ll \ell \ll L \qquad (\text{波数空间：} L^{-1} \ll k \ll \eta^{-1}).$$

Kolmogorov 在 1941 年提出两条核心**相似性假设**：

**第一相似性假设（普适平衡区 $\ell \ll L$）**：经过多级破碎，小尺度涡忘却了大尺度几何形状与外力细节，呈现出局域均匀且各向同性的统计行为，其统计分布唯一由 $(\varepsilon, \nu)$ 决定。

**第二相似性假设（惯性区 $\eta \ll \ell \ll L$）**：在远大于耗散尺度的惯性区内，统计性质进一步与 $\nu$ 无关，唯一由能量通量 $\varepsilon$ 与尺度 $\ell$（或波数 $k$）决定。

由此通过量纲分析立得物理学中最著名的标度律之一——**Kolmogorov $-5/3$ 能谱**。能谱密度 $E(k)$ 满足 $\int_0^\infty E(k)\,\mathrm{d}k = \frac{1}{2}\langle\lvert\mathbf{v}\rvert^2\rangle$，故量纲为 $[E(k)] = L^3 T^{-2}$。设 $E(k) = C_K \varepsilon^a k^b$，比对量纲 $L^3 T^{-2} = (L^2 T^{-3})^a (L^{-1})^b = L^{2a-b} T^{-3a}$，唯一解出 $a = 2/3,\; b = -5/3$：

$$\boxed{\;E(k) = C_K\,\varepsilon^{2/3}\,k^{-5/3} \qquad (L^{-1} \ll k \ll \eta^{-1}),\;}$$

其中无量纲的 Kolmogorov 常数实验测得约为 $C_K \approx 1.5$。

在物理空间中，定义位移 $\boldsymbol\ell$（$\ell = \lvert\boldsymbol\ell\rvert$，单位方向 $\hat{\boldsymbol\ell} = \boldsymbol\ell/\ell$）上的**速度增量** $\delta_{\boldsymbol\ell}\mathbf{v}(\mathbf{x},t) = \mathbf{v}(\mathbf{x}+\boldsymbol\ell,t) - \mathbf{v}(\mathbf{x},t)$ 与**纵向速度增量** $\delta_\ell^\parallel v = \delta_{\boldsymbol\ell}\mathbf{v}\cdot\hat{\boldsymbol\ell}$，以及 $p$ 阶**结构函数**（structure function）：

$$S_p(\ell) = \langle\lvert\delta_{\boldsymbol\ell}\mathbf{v}\rvert^p\rangle, \qquad S_p^\parallel(\ell) = \langle(\delta_\ell^\parallel v)^p\rangle.$$

在惯性区内，K41 量纲分析给出

$$S_2(\ell) \sim (\varepsilon\ell)^{2/3}, \qquad S_p(\ell) \sim C_p\,(\varepsilon\ell)^{p/3}, \qquad \text{典型增量 } \lvert\delta_{\boldsymbol\ell}\mathbf{v}\rvert \sim (\varepsilon\ell)^{1/3}.$$

注意能谱与二阶结构函数完全自洽：尺度 $\ell$ 上包含的动能约等于波数 $k \sim \ell^{-1}$ 处的积分 $k E(k)\rvert_{k=\ell^{-1}} \sim \varepsilon^{2/3}\ell^{2/3}$。更值得铭记的是那个神秘的指数 **$1/3$**：速度场在惯性区里的典型增量像 $\ell^{1/3}$ 一样粗糙——这与第 5 节中 Onsager 纯粹从 Euler 方程推出来的临界 Hölder 指数 $C^{1/3}$ 竟然是**同一个数字**！

### 3.3 Kolmogorov $4/5$ 精确律与阵发性修正

上述 $-5/3$ 律与 $2/3$ 律都带有无法由量纲分析确定的常数，且依赖自相似假设。然而就在 1941 年的第三篇短文中，Kolmogorov 直接从 Navier–Stokes 方程推出了湍流理论中**几乎唯一的非平凡精确恒等式**——**$4/5$ 律**（Kolmogorov's 4/5 Law）：

> **定理（Kolmogorov 4/5 律，1941）**：对统计均匀、各向同性、定常的三维 Navier–Stokes 湍流，若存在有限正的耗散率极限 $\varepsilon = \lim_{\nu\to 0^+}\nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle \gt 0$，则在先取 $\nu \to 0^+$、再取 $\ell \to 0^+$（即 $\eta \ll \ell \ll L$）的惯性区极限下，三阶纵向结构函数精确等于

$$\boxed{\;S_3^\parallel(\ell) = \left\langle \big[(\mathbf{v}(\mathbf{x}+\boldsymbol\ell) - \mathbf{v}(\mathbf{x}))\cdot\hat{\boldsymbol\ell}\big]^3 \right\rangle = -\frac{4}{5}\,\varepsilon\,\ell.\;}$$

**推导概要（从 Kármán–Howarth 方程出发）**：考虑两点速度关联张量 $R_{ij}(\boldsymbol\ell) = \langle v_i(\mathbf{x}) v_j(\mathbf{x}+\boldsymbol\ell)\rangle$。由均匀性、各向同性与不可压缩条件 $\partial_i R_{ij} = 0$，二阶张量 $R_{ij}$ 可完全由单个标量函数——纵向关联 $R_{LL}(\ell) = \langle v_\parallel(\mathbf{x})v_\parallel(\mathbf{x}+\boldsymbol\ell)\rangle$ 决定，且 $S_2^\parallel(\ell) = 2\big(R_{LL}(0) - R_{LL}(\ell)\big)$。同样，三阶两点关联张量完全由 $S_3^\parallel(\ell)$ 决定。将 Navier–Stokes 方程作用于两点乘积 $\partial_t\langle v_i(\mathbf{x}) v_j(\mathbf{x}+\boldsymbol\ell)\rangle$ 并投影到纵向方向（压力–速度关联项因各向同性与无散条件恒为零），在尺度 $\ell \ll L$（大尺度外力在两点关联上的贡献近似等于单点输入功率 $\langle\mathbf{f}(\mathbf{x})\cdot\mathbf{v}(\mathbf{x}+\boldsymbol\ell)\rangle \approx \langle\mathbf{f}\cdot\mathbf{v}\rangle = \varepsilon$）下，便得到精确的 **Kármán–Howarth–Monin 方程**：

$$\partial_t S_2^\parallel(\ell) + \frac{1}{3\ell^4}\frac{\partial}{\partial\ell}\big(\ell^4 S_3^\parallel(\ell)\big) = \frac{2\nu}{\ell^4}\frac{\partial}{\partial\ell}\left(\ell^4\frac{\partial S_2^\parallel}{\partial\ell}\right) - \frac{4}{3}\varepsilon \qquad (\ell \ll L).$$

在统计定常状态下 $\partial_t S_2^\parallel = 0$。两边乘以 $3\ell^4$ 后从 $0$ 到 $\ell$ 积分（利用 $\ell = 0$ 处光滑性边界条件 $\ell^4 S_3^\parallel\rvert_0 = 0$ 及 $\ell^4\partial_\ell S_2^\parallel\rvert_0 = 0$），再同除以 $\ell^4$，得到优美的积分形式：

$$S_3^\parallel(\ell) - 6\nu\,\frac{\mathrm{d}S_2^\parallel}{\mathrm{d}\ell} = -\frac{4}{5}\,\varepsilon\,\ell \qquad (\ell \ll L).$$

用两个极限检验该式的精确性：

**1.** **耗散区极限（$\ell \ll \eta$）**：此时流场光滑，$S_3^\parallel(\ell) = O(\ell^3)$ 可忽略，而 $S_2^\parallel(\ell) \approx \langle(\partial_1 v_1)^2\rangle\ell^2$。由各向同性 Taylor 关系 $\varepsilon = 15\nu\langle(\partial_1 v_1)^2\rangle$，得 $-6\nu\frac{\mathrm{d}S_2^\parallel}{\mathrm{d}\ell} = -6\nu\cdot\frac{2\varepsilon}{15\nu}\ell = -\frac{4}{5}\varepsilon\ell$，与右端丝毫不差！

**2.** **惯性区极限（固定 $\ell \ll L$ 令 $\nu \to 0^+$）**：只要 $S_2^\parallel(\ell)$ 及其导数在 $\nu \to 0^+$ 时保持有界（至少 $6\nu\frac{\mathrm{d}S_2^\parallel}{\mathrm{d}\ell} \to 0$），黏性项消失，立刻剩下 $S_3^\parallel(\ell) = -\frac{4}{5}\varepsilon\ell$！

$4/5$ 律是 K41 理论皇冠上的明珠，它蕴含着极其深刻的物理意义：

- **无任何待定参数**：系数 $-\frac{4}{5}$ 是纯几何有理数，对任何高 $\mathrm{Re}$ 三维均匀各向同性湍流普遍成立。
- **反常耗散的时间之箭**：无黏 Euler 方程在时间反演 $(t, \mathbf{v}) \mapsto (-t, -\mathbf{v})$ 下完全对称，而该变换会把奇数阶结构函数反号：$S_3^\parallel(\ell) \mapsto -S_3^\parallel(\ell)$。因此 $S_3^\parallel(\ell) = -\frac{4}{5}\varepsilon\ell \lt 0$ 这一**负号**正是三维正向能量级串不可逆性的精确统计签名——即便在 $\nu \to 0^+$ 的无黏极限中，时间反演对称性仍被反常耗散 $\varepsilon \gt 0$ 自发破缺！
- **阵发性（intermittency）与高阶标度偏离**：1944 年 Landau 在一份著名的脚注中指出，局域能量耗散率 $\varepsilon(\mathbf{x},t) = \nu\lvert\nabla\mathbf{v}(\mathbf{x},t)\rvert^2$ 在时空中并非均匀分布，而是高度稀疏地集中在细涡丝与剪切片上剧烈涨落（类似[热统第 17 章](../../thermal-physics/docs/17-fluctuation-theory.md)中远非高斯的强非平衡涨落）。实验与 DNS 证实：若写 $S_p(\ell) \sim \ell^{\zeta_p}$，三阶指数 $\zeta_3 = 1$ 因 $4/5$ 律而**绝对精确**，但对高阶 $p \gt 3$，真实标度指数系统性地低于 K41 线性预言（$\zeta_p \lt p/3$，称为**反常标度**），需要 Kolmogorov 1962（K62）对数正态模型或 Parisi–Frisch（1985）多重分形（multifractal）理论来修正。

---

## 4. 湍流第零定律与 Doering–Foias（2002）严格上界定理

K41 理论的全部大厦都建立在一个被当作前提的经验定律之上：**在 $\nu \to 0^+$ 极限下，能量耗散率 $\varepsilon$ 不趋于零，而是保持 $O(U^3/L)$ 的正值**。物理学家称这条定律为**湍流第零定律**（Zeroth Law of Turbulence），数学家称之为**反常耗散**（anomalous dissipation）。本节我们把它翻译成严格的 PDE 陈述，并完整证明其上界方向——Doering–Foias（2002）定理。

### 4.1 时空平均、无量纲耗散因子与第零定律的精确表述

在三维周期盒 $\Omega = \mathbb{T}_L^3 = [0,L]^3_{\mathrm{per}}$ 上，对任意时空可积函数 $g(\mathbf{x},t)$，定义有限时间 $[0,T]$ 上的时空平均与长时间上极限：

$$\langle g\rangle_T \equiv \frac{1}{T}\int_0^T \left(\frac{1}{L^3}\int_{\mathbb{T}_L^3} g(\mathbf{x},t)\,\mathrm{d}x\right)\mathrm{d}t, \qquad \langle g\rangle \equiv \limsup_{T\to\infty} \langle g\rangle_T.$$

由此定义均方根速度 $U$、平均能量耗散率 $\varepsilon$、Reynolds 数 $\mathrm{Re}$ 与**无量纲耗散因子** $\beta$：

$$U \equiv \langle\lvert\mathbf{v}\rvert^2\rangle^{1/2}, \qquad \varepsilon \equiv \nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle, \qquad \mathrm{Re} \equiv \frac{UL}{\nu}, \qquad \beta \equiv \frac{\varepsilon}{U^3/L}.$$

（在证明过程中我们先对有限时间平均 $U_T = \langle\lvert\mathbf{v}\rvert^2\rangle_T^{1/2}$ 与 $\varepsilon_T = \nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle_T$ 建立精确不等式，最后再取 $T \to \infty$，从而完全避开 $\limsup$ 不可加的陷阱。）

**湍流第零定律（反常耗散）**断言：对固定外力剖面（或定常搅拌），当 $\nu \to 0^+$（$\mathrm{Re} \to \infty$）时，通有三维湍流满足

$$\liminf_{\nu\to 0^+} \varepsilon(\nu) \gt 0, \qquad \text{更精确地，} \quad \beta = \frac{\varepsilon}{U^3/L} \asymp 1 \quad (\text{即 } 0 \lt c \le \beta \le C).$$

风洞实验、管流与泰勒–库埃特流观测均强烈支持：当 $\mathrm{Re} \gtrsim 10^4$ 后，无量纲耗散因子 $\beta$ 趋于一个独立于 $\mathrm{Re}$ 的正平台常数。令人震撼的是，**单边上界 $\beta \le C$ 可以对 Navier–Stokes 方程的所有解无条件严格证明，而且只需十行！**

### 4.2 Doering–Foias（2002）严格上界定理与完整证明

考虑 $\mathbb{T}_L^3$ 上的不可压缩 Navier–Stokes 方程，设初值 $\mathbf{v}_0 \in L^2_\sigma(\mathbb{T}_L^3)$ 与定常光滑无散外力 $\mathbf{f}$ 均具有零空间均值（$\int_{\mathbb{T}_L^3}\mathbf{v}_0\,\mathrm{d}x = \int_{\mathbb{T}_L^3}\mathbf{f}\,\mathrm{d}x = \mathbf{0}$，从而对一切 $t \ge 0$ 有 $\int_{\mathbb{T}_L^3}\mathbf{v}(\mathbf{x},t)\,\mathrm{d}x = \mathbf{0}$）。把外力写成"幅值 × 固定无量纲形状"的分离形式：

$$\mathbf{f}(\mathbf{x}) = F\,\boldsymbol\phi\!\left(\frac{\mathbf{x}}{L}\right), \qquad F \gt 0,$$

其中无量纲形状函数 $\boldsymbol\phi \in C^\infty(\mathbb{T}_1^3)^3$ 满足无散、零均值以及 $L^2$ 归一化：

$$\nabla_{\mathbf{y}}\cdot\boldsymbol\phi(\mathbf{y}) = 0, \qquad \int_{\mathbb{T}_1^3}\boldsymbol\phi(\mathbf{y})\,\mathrm{d}y = \mathbf{0}, \qquad \lVert\boldsymbol\phi\rVert_{L^2(\mathbb{T}_1^3)} \equiv \left(\int_{\mathbb{T}_1^3}\lvert\boldsymbol\phi(\mathbf{y})\rvert^2\,\mathrm{d}y\right)^{1/2} = 1.$$

> **定理（Doering–Foias，2002）**：设 $\mathbf{v}$ 是 $\mathbb{T}_L^3$ 上受上述定常光滑外力 $\mathbf{f}(\mathbf{x}) = F\,\boldsymbol\phi(\mathbf{x}/L)$ 驱动的不可压缩 Navier–Stokes 方程的**任意 Leray–Hopf 弱解**（无需假设解光滑，也无需假设统计定常或各向同性）。则对一切 $\nu \gt 0$，能量耗散率满足无条件严格上界

$$\boxed{\;\varepsilon \le c_1\,\frac{U^3}{L} + c_2\,\nu\,\frac{U^2}{L^2} = \frac{U^3}{L}\left(c_1 + \frac{c_2}{\mathrm{Re}}\right),\;}$$

其中仅依赖于外力形状 $\boldsymbol\phi$（与 $\nu, F, L, \mathbf{v}_0$ 均无关）的无量纲常数为

$$c_1 = \lVert\nabla\boldsymbol\phi\rVert_{L^\infty(\mathbb{T}_1^3)}, \qquad c_2 = \lVert\Delta\boldsymbol\phi\rVert_{L^2(\mathbb{T}_1^3)}.$$

**完整证明**：记 $\boldsymbol\psi(\mathbf{x}) \equiv \boldsymbol\phi(\mathbf{x}/L)$。作变量代换 $\mathbf{y} = \mathbf{x}/L$（$\mathrm{d}x = L^3\,\mathrm{d}y$，微分算子 $\nabla_{\mathbf{x}} = L^{-1}\nabla_{\mathbf{y}}$，$\Delta_{\mathbf{x}} = L^{-2}\Delta_{\mathbf{y}}$），立刻核对出三条精确归一化关系：

$$\frac{1}{L^3}\int_{\mathbb{T}_L^3}\lvert\boldsymbol\psi(\mathbf{x})\rvert^2\,\mathrm{d}x = \int_{\mathbb{T}_1^3}\lvert\boldsymbol\phi(\mathbf{y})\rvert^2\,\mathrm{d}y = 1, \qquad \sup_{\mathbf{x}\in\mathbb{T}_L^3}\lvert\nabla_{\mathbf{x}}\boldsymbol\psi(\mathbf{x})\rvert = \frac{\lVert\nabla\boldsymbol\phi\rVert_\infty}{L},$$

$$\left(\frac{1}{L^3}\int_{\mathbb{T}_L^3}\lvert\Delta_{\mathbf{x}}\boldsymbol\psi(\mathbf{x})\rvert^2\,\mathrm{d}x\right)^{1/2} = \frac{\lVert\Delta\boldsymbol\phi\rVert_{L^2(\mathbb{T}_1^3)}}{L^2}.$$

**第 0 步（固定 $\nu \gt 0$ 时的动能一致有界性）**：由[第 6 章](./06-heat-stokes-navier-stokes-pde.md)的 Leray–Hopf 能量不等式，对几乎处处 $t \ge 0$ 有 $\frac{1}{2}\frac{\mathrm{d}}{\mathrm{d}t}\lVert\mathbf{v}\rVert_{L^2}^2 + \nu\lVert\nabla\mathbf{v}\rVert_{L^2}^2 \le \int_{\mathbb{T}_L^3}\mathbf{f}\cdot\mathbf{v}\,\mathrm{d}x$。在 $\mathbb{T}_L^3$ 上对零均值函数应用 Poincaré 不等式（[第 5 章](./05-distributions-sobolev-elliptic-pde.md)），$\lVert\nabla\mathbf{v}\rVert_{L^2}^2 \ge \frac{4\pi^2}{L^2}\lVert\mathbf{v}\rVert_{L^2}^2$。再对右端用 Cauchy–Schwarz 与 Young 不等式：

$$\int_{\mathbb{T}_L^3}\mathbf{f}\cdot\mathbf{v}\,\mathrm{d}x \le \lVert\mathbf{f}\rVert_{L^2}\lVert\mathbf{v}\rVert_{L^2} \le \frac{2\pi^2\nu}{L^2}\lVert\mathbf{v}\rVert_{L^2}^2 + \frac{L^2}{8\pi^2\nu}\lVert\mathbf{f}\rVert_{L^2}^2.$$

代入能量不等式得 $\frac{\mathrm{d}}{\mathrm{d}t}\lVert\mathbf{v}\rVert_{L^2}^2 + \frac{4\pi^2\nu}{L^2}\lVert\mathbf{v}\rVert_{L^2}^2 \le \frac{L^2}{4\pi^2\nu}\lVert\mathbf{f}\rVert_{L^2}^2$。由 Gronwall 引理（积分因子 $e^{4\pi^2\nu t/L^2}$），动能对一切时间 $t \ge 0$ 一致有界：

$$\sup_{t\ge 0} \frac{1}{L^3}\lVert\mathbf{v}(t)\rVert_{L^2}^2 \le \max\!\left(\frac{1}{L^3}\lVert\mathbf{v}_0\rVert_{L^2}^2,\; \frac{L^4 F^2}{16\pi^4\nu^2}\right) \equiv M_\nu \lt \infty.$$

**第 1 步（由能量平衡用 $F$ 与 $U_T$ 控制耗散率）**：将 Leray–Hopf 能量不等式在 $[0, T]$ 上积分并除以 $T L^3$，丢弃左端非负项 $\frac{1}{2T L^3}\lVert\mathbf{v}(T)\rVert_{L^2}^2 \ge 0$，并对 $\langle\mathbf{f}\cdot\mathbf{v}\rangle_T$ 使用时空 Cauchy–Schwarz 不等式（注意 $\langle\lvert\mathbf{f}\rvert^2\rangle_T^{1/2} = F$）：

$$\varepsilon_T = \nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle_T \le \langle\mathbf{f}\cdot\mathbf{v}\rangle_T + \frac{\lVert\mathbf{v}_0\rVert_{L^2}^2}{2T L^3} \le F\,U_T + \frac{\lVert\mathbf{v}_0\rVert_{L^2}^2}{2T L^3}.$$

注意此处出现的是外力幅值 $F$，而我们要的是用**流场响应 $U$**（而非 $F$）来控制 $\varepsilon$。下一步的精妙之处就是反过来用 $U$ 界住 $F$！

**第 2 步（用光滑外力形状 $\boldsymbol\psi$ 检验 Navier–Stokes 方程）**：由于 $\boldsymbol\psi(\mathbf{x}) = \boldsymbol\phi(\mathbf{x}/L)$ 是光滑无散的检验函数，直接代入 Leray–Hopf 弱解定义（在 $[0,T]\times\mathbb{T}_L^3$ 上积分并除以 $T L^3$）。压强项因 $\nabla\cdot\boldsymbol\psi = 0$ 精确消失；对非线性项 $\partial_i(v_i v_j)$ 分部积分一次、对黏性项 $\Delta\mathbf{v}$ 分部积分两次（周期边界项全为零），把所有空间导数全部甩到光滑函数 $\boldsymbol\psi$ 头上！左端外力项恰为 $\langle\mathbf{f}\cdot\boldsymbol\psi\rangle_T = \frac{F}{L^3}\int_{\mathbb{T}_L^3}\lvert\boldsymbol\psi\rvert^2\,\mathrm{d}x = F$，从而得到精确恒等式：

$$F = \frac{1}{T L^3}\int_{\mathbb{T}_L^3}\big(\mathbf{v}(\mathbf{x},T) - \mathbf{v}_0(\mathbf{x})\big)\cdot\boldsymbol\psi(\mathbf{x})\,\mathrm{d}x - \langle(\mathbf{v}\otimes\mathbf{v})\colon\nabla_{\mathbf{x}}\boldsymbol\psi\rangle_T - \nu\langle\mathbf{v}\cdot\Delta_{\mathbf{x}}\boldsymbol\psi\rangle_T.$$

**第 3 步（逐项估计外力幅值 $F$）**：对上式右端三项分别取绝对值估计。

**（i）时间边界项**：由 Cauchy–Schwarz 与第 0 步的一致动能界，$\left\lvert\frac{1}{T L^3}\int_{\mathbb{T}_L^3}(\mathbf{v}(T)-\mathbf{v}_0)\cdot\boldsymbol\psi\,\mathrm{d}x\right\rvert \le \frac{2\sqrt{M_\nu}}{T}$。

**（ii）非线性项**：由 Frobenius 内积的 Cauchy–Schwarz 不等式 $\lvert(\mathbf{v}\otimes\mathbf{v})\colon\nabla_{\mathbf{x}}\boldsymbol\psi\rvert \le \lvert\mathbf{v}\rvert^2\,\lvert\nabla_{\mathbf{x}}\boldsymbol\psi\rvert$ 及 $L^\infty$–$L^1$ 估计，

$$\big\lvert\langle(\mathbf{v}\otimes\mathbf{v})\colon\nabla_{\mathbf{x}}\boldsymbol\psi\rangle_T\big\rvert \le \left(\sup_{\mathbf{x}}\lvert\nabla_{\mathbf{x}}\boldsymbol\psi(\mathbf{x})\rvert\right)\langle\lvert\mathbf{v}\rvert^2\rangle_T = \frac{\lVert\nabla\boldsymbol\phi\rVert_\infty}{L}\,U_T^2.$$

**（iii）黏性项**：由时空 Cauchy–Schwarz 不等式，

$$\big\lvert\nu\langle\mathbf{v}\cdot\Delta_{\mathbf{x}}\boldsymbol\psi\rangle_T\big\rvert \le \nu\,U_T\left(\frac{1}{L^3}\int_{\mathbb{T}_L^3}\lvert\Delta_{\mathbf{x}}\boldsymbol\psi\rvert^2\,\mathrm{d}x\right)^{1/2} = \frac{\nu\,\lVert\Delta\boldsymbol\phi\rVert_{L^2(\mathbb{T}_1^3)}}{L^2}\,U_T.$$

汇总三项即得外力幅值的上界：

$$F \le \frac{\lVert\nabla\boldsymbol\phi\rVert_\infty}{L}\,U_T^2 + \frac{\nu\,\lVert\Delta\boldsymbol\phi\rVert_{L^2}}{L^2}\,U_T + \frac{2\sqrt{M_\nu}}{T}.$$

**第 4 步（合并并取长时间极限 $T \to \infty$）**：将第 3 步代入第 1 步，得

$$\varepsilon_T \le \frac{\lVert\nabla\boldsymbol\phi\rVert_\infty}{L}\,U_T^3 + \frac{\nu\,\lVert\Delta\boldsymbol\phi\rVert_{L^2}}{L^2}\,U_T^2 + \frac{2\sqrt{M_\nu}\,U_T}{T} + \frac{\lVert\mathbf{v}_0\rVert_{L^2}^2}{2T L^3}.$$

选取子列 $T_n \to \infty$ 使得 $\lim_{n\to\infty}\varepsilon_{T_n} = \limsup_{T\to\infty}\varepsilon_T = \varepsilon$。因 $U_{T_n} \le \sqrt{M_\nu}$ 有界且 $\limsup_{n\to\infty} U_{T_n} \le \limsup_{T\to\infty} U_T = U$，沿 $T_n \to \infty$ 取上极限，两个 $O(T_n^{-1})$ 余项归零，立刻得到

$$\varepsilon \le c_1\,\frac{U^3}{L} + c_2\,\nu\,\frac{U^2}{L^2} = \frac{U^3}{L}\left(c_1 + \frac{c_2}{\mathrm{Re}}\right).$$

证毕！

### 4.3 深刻的非对称性：十行上界 vs. 世纪下界

Doering–Foias 定理的两个渐近区完美吻合流体力学经验：
- **低 Reynolds 数层流区（$\mathrm{Re} \ll 1$）**：$\frac{c_2}{\mathrm{Re}}$ 主导，$\varepsilon \lesssim c_2 \nu U^2/L^2$，即无量纲耗散因子 $\beta \lesssim c_2\,\mathrm{Re}^{-1}$（经典的 Stokes/Poiseuille 层流摩擦律）。
- **高 Reynolds 数湍流区（$\mathrm{Re} \gg 1$）**：常数 $c_1$ 主导，$\beta = \frac{\varepsilon}{U^3/L} \le c_1 + O(\mathrm{Re}^{-1})$，与 K41 标度 $\varepsilon \sim U^3/L$ 完全一致！

然而，数学上却存在一道令人敬畏的**极度非对称性**：

- **上界 $\varepsilon \le c_1 U^3/L + c_2\nu U^2/L^2$ 对一切解无条件成立**，证明不过十行，只需要把导数通过分部积分转嫁到光滑外力上。
- **匹配下界 $\varepsilon \ge c\,U^3/L$（湍流第零定律）却完全开放！** 原因很简单：它**不可能**对所有解成立！例如，在 $\mathbb{T}_L^3$ 上取定常单模剪切流 $\mathbf{v}(x,y,z) = (\sqrt{2}\,U\sin(2\pi y/L), 0, 0)$，非线性项 $(\mathbf{v}\cdot\nabla)\mathbf{v} \equiv \mathbf{0}$ 精确抵消，只需外力 $\mathbf{f} = \frac{4\pi^2\nu}{L^2}\mathbf{v}$ 即可成为任意 $\nu \gt 0$ 下的精确层流定态解，而它的无量纲耗散率却是 $\beta = \frac{4\pi^2}{\mathrm{Re}} \to 0$！（详见自检问题 3。）

因此，想要证明下界 $\varepsilon \ge c\,U^3/L$，绝不可能靠任何简单的积分恒等式或能量估计——因为任何只依赖方程形式的先验恒等式，都会被精确层流解与二维不变流直接证伪！证明下界本质上要求我们从动力学上证明：**在高 $\mathrm{Re}$ 下，所有层流平衡点与低维不变流形都是强烈不稳定的，而且通有轨道不仅会逃离它们，还不会在相空间里找到其他低耗散的隐蔽角落，必然持续激发全三维级串**。这正是湍流理论真正的核心难题。

---

## 5. 无黏极限与 Onsager 猜想（1949）

现在换一个视角：假如反常耗散确实发生，在 $\nu \to 0^+$ 的无黏极限下，速度场本身会变成什么怪物？这个问题将把我们直接带入现代偏微分方程最精彩的传奇之一——**Onsager 猜想**。

### 5.1 反常耗散迫使无黏极限丧失光滑性

考虑 $\mathbb{T}_L^3$ 上无外力（$\mathbf{f} = \mathbf{0}$）的 Navier–Stokes 解族 $\{\mathbf{v}^\nu\}_{\nu \gt 0}$，初值固定为光滑无散场 $\mathbf{v}_0$。能量等式（或不等式）给出

$$\frac{1}{2}\lVert\mathbf{v}^\nu(T)\rVert_{L^2}^2 + \nu\int_0^T\lVert\nabla\mathbf{v}^\nu(\cdot,t)\rVert_{L^2}^2\,\mathrm{d}t \le \frac{1}{2}\lVert\mathbf{v}_0\rVert_{L^2}^2.$$

假设沿某个子列 $\nu_k \to 0^+$，$\mathbf{v}^{\nu_k}$ 在 $L^2([0,T]\times\mathbb{T}_L^3)$ 中强收敛于某个极限场 $\mathbf{v}$（且在时刻 $T$ 也强收敛）。把弱形式中的 $\nu_k\int\mathbf{v}^{\nu_k}\cdot\Delta\boldsymbol\varphi \to 0$ 与非线性项 $\mathbf{v}^{\nu_k}\otimes\mathbf{v}^{\nu_k} \to \mathbf{v}\otimes\mathbf{v}$ 逐项取极限，可知极限场 $\mathbf{v}$ 必然是**不可压缩 Euler 方程的弱解**：

$$\partial_t\mathbf{v} + \nabla\cdot(\mathbf{v}\otimes\mathbf{v}) + \nabla p = \mathbf{0}, \qquad \nabla\cdot\mathbf{v} = 0.$$

然而，若在此过程中发生了**反常耗散**，即 $\liminf_{k\to\infty}\nu_k\int_0^T\lVert\nabla\mathbf{v}^{\nu_k}\rVert_{L^2}^2\,\mathrm{d}t = \Delta E_{\mathrm{anom}} \gt 0$，则极限 Euler 弱解必然严格损失动能：

$$\frac{1}{2}\lVert\mathbf{v}(T)\rVert_{L^2}^2 \le \frac{1}{2}\lVert\mathbf{v}_0\rVert_{L^2}^2 - \Delta E_{\mathrm{anom}} \lt \frac{1}{2}\lVert\mathbf{v}_0\rVert_{L^2}^2!$$

可另一方面，任何经典光滑（哪怕只需 $C^1$）的 Euler 解，用 $\mathbf{v}$ 点乘方程再分部积分都严格满足 $\frac{\mathrm{d}}{\mathrm{d}t}\frac{1}{2}\lVert\mathbf{v}(t)\rVert_{L^2}^2 = 0$。由此得出一个惊人的逻辑推论：**一个能在 $\nu = 0$ 下依然耗散能量的 Euler 弱解，必然是非光滑的粗糙场！**

那么，它究竟必须**粗糙到什么程度**，才能在没有黏性的情况下把能量偷偷漏向无穷高波数？

### 5.2 Onsager 猜想（1949）：临界 Hölder 指数 $1/3$

1949 年，物理化学家 Lars Onsager 在一篇题为 *Statistical Hydrodynamics* 的名文中（没有给出完整证明，只在注记里点破了傅里叶级数的尺度论证）提出了一个极具先见之明的猜想：在 Hölder 连续空间 $C^\alpha(\mathbb{T}_L^3)$（定义半范数 $[\mathbf{v}]_{C^\alpha} = \sup_{\mathbf{x}\ne\mathbf{y}}\frac{\lvert\mathbf{v}(\mathbf{x})-\mathbf{v}(\mathbf{y})\rvert}{\lvert\mathbf{x}-\mathbf{y}\rvert^\alpha}$）中，**$\alpha = 1/3$ 是不可压缩 Euler 弱解能量守恒与反常耗散之间的精确分水岭**：

- **正向（能量守恒）**：若弱解 $\mathbf{v} \in C^0([0,T]; C^\alpha(\mathbb{T}_L^3))$ 且 **$\alpha \gt 1/3$**，则其动能 $\frac{1}{2}\lVert\mathbf{v}(t)\rVert_{L^2}^2$ 严格守恒。
- **负向（反常耗散）**：对任意 **$\alpha \lt 1/3$**，都存在弱解 $\mathbf{v} \in C^0([0,T]; C^\alpha(\mathbb{T}_L^3))$，其动能不守恒（甚至严格单调递减）。

请停下来欣赏这一刻：Onsager 纯粹从无黏 Euler 方程的非线性守恒律猜出的临界光滑度 $\alpha = 1/3$，恰好等于 Kolmogorov 八年前从高 $\mathrm{Re}$ 湍流量纲分析猜出的惯性区速度增量标度 $\lvert\delta_{\boldsymbol\ell}\mathbf{v}\rvert \sim (\varepsilon\ell)^{1/3}$！湍流并不是随机地变得任意粗糙，它恰好盘踞在**允许非零能量通量穿透到无穷小尺度的最光滑临界边界** $C^{1/3}$ 附近！

### 5.3 正向的完整证明：Constantin–E–Titi（1994）磨光交换子估计

Onsager 猜想的正向在 1994 年先由 Gregory Eyink 给出了 Fourier 空间版本，随即由 Peter Constantin、鄂维南（Weinan E）与 Edriss Titi 在一篇仅有四页的经典短文中用空间磨光交换子给出了极其优雅的初等证明。下面给出完整推导。

> **定理（Constantin–E–Titi，1994）**：设 $\mathbf{v} \in C^0([0,T]; C^\alpha(\mathbb{T}_L^3))$ 是不可压缩 Euler 方程的弱解，其中 $\alpha \gt 1/3$，且记 $M \equiv \sup_{t\in[0,T]}[\mathbf{v}(\cdot,t)]_{C^\alpha} \lt \infty$。则对一切 $t_1, t_2 \in [0,T]$，动能严格守恒：

$$\boxed{\;\frac{1}{2}\lVert\mathbf{v}(t_2)\rVert_{L^2(\mathbb{T}_L^3)}^2 = \frac{1}{2}\lVert\mathbf{v}(t_1)\rVert_{L^2(\mathbb{T}_L^3)}^2.\;}$$

（事实上，同样的证明无需假设空间一致 Hölder 连续，只需 Besov 空间条件 $\mathbf{v} \in L^3(0,T; B^{\alpha,\infty}_3(\mathbb{T}_L^3))$，见自检问题 4。）

**完整证明**：

**第 1 步（尺度 $\ell$ 空间磨光与亚格子 Reynolds 应力）**：选取标准光滑磨光核（[第 5 章](./05-distributions-sobolev-elliptic-pde.md)）$\eta \in C_c^\infty(\mathbb{R}^3)$，满足 $\eta \ge 0$、$\operatorname{supp}\eta \subset B(0,1)$、$\int_{\mathbb{R}^3}\eta(\mathbf{z})\,\mathrm{d}z = 1$，并作尺度伸缩 $\eta_\ell(\mathbf{y}) = \ell^{-3}\eta(\mathbf{y}/\ell)$（$\ell \gt 0$）。对周期函数定义尺度-$\ell$ 滤波场 $f^\ell(\mathbf{x}) \equiv (\eta_\ell * f)(\mathbf{x}) = \int_{\mathbb{R}^3}\eta_\ell(\mathbf{y})\,f(\mathbf{x}-\mathbf{y})\,\mathrm{d}y$。

将弱 Euler 方程与 $\eta_\ell$ 作空间卷积（等价于取形如 $\eta_\ell * \boldsymbol\varphi$ 的检验函数）。由于卷积与空间导数交换但与非线性乘积不交换，定义**亚格子 Reynolds 应力交换子** $R_\ell \equiv (\mathbf{v}\otimes\mathbf{v})^\ell - \mathbf{v}^\ell\otimes\mathbf{v}^\ell$，得到关于光滑场 $\mathbf{v}^\ell$ 的精确滤波方程：

$$\partial_t\mathbf{v}^\ell + \nabla\cdot(\mathbf{v}^\ell\otimes\mathbf{v}^\ell) + \nabla p^\ell = -\nabla\cdot R_\ell, \qquad \nabla\cdot\mathbf{v}^\ell = 0.$$

**第 2 步（滤波动能平衡与尺度-$\ell$ 能量通量）**：由于 $\mathbf{v}^\ell$ 在空间上无穷次光滑，由上式可知 $\partial_t\mathbf{v}^\ell$ 也连续（若对时间稍作磨光再取极限则严格无瑕），于是可将上式与 $\mathbf{v}^\ell$ 作 $L^2(\mathbb{T}_L^3)$ 内积。由 $\nabla\cdot\mathbf{v}^\ell = 0$ 与分部积分，左端对流项 $\int\mathbf{v}^\ell\cdot(\mathbf{v}^\ell\cdot\nabla)\mathbf{v}^\ell = \frac{1}{2}\int(\mathbf{v}^\ell\cdot\nabla)\lvert\mathbf{v}^\ell\rvert^2 = 0$ 与压强项 $\int\mathbf{v}^\ell\cdot\nabla p^\ell = 0$ 全部消去；右端分部积分一次得 $-\int v_j^\ell \partial_i(R_\ell)_{ij}\,\mathrm{d}x = +\int R_\ell\colon\nabla\mathbf{v}^\ell\,\mathrm{d}x$。因此：

$$\frac{\mathrm{d}}{\mathrm{d}t}\left(\frac{1}{2}\int_{\mathbb{T}_L^3}\lvert\mathbf{v}^\ell(\mathbf{x},t)\rvert^2\,\mathrm{d}x\right) = \int_{\mathbb{T}_L^3} R_\ell(\mathbf{x},t)\colon\nabla\mathbf{v}^\ell(\mathbf{x},t)\,\mathrm{d}x \equiv -\Pi_\ell(t).$$

物理上，$\Pi_\ell(t) = -\int_{\mathbb{T}_L^3} R_\ell\colon\nabla\mathbf{v}^\ell\,\mathrm{d}x$ 正是跨越尺度 $\ell$、从大尺度（$\gt\ell$）流向亚格子小尺度（$\lt\ell$）的**尺度-$\ell$ 能量通量**！

**第 3 步（核心二次交换子恒等式）**：若天真地逐项估计 $(\mathbf{v}\otimes\mathbf{v})^\ell - \mathbf{v}^\ell\otimes\mathbf{v}^\ell$，只能得到 $O(\ell^\alpha)$，乘上 $\nabla\mathbf{v}^\ell = O(\ell^{\alpha-1})$ 后是 $O(\ell^{2\alpha-1})$，只能推出 $\alpha \gt 1/2$ 守恒，差了一截！Constantin–E–Titi 的点睛之笔在于把 $R_\ell$ 改写为**速度增量的二次型**！

记 $\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x}) \equiv \mathbf{v}(\mathbf{x}-\mathbf{y}) - \mathbf{v}(\mathbf{x})$。直接展开以下积分（利用 $\int\eta_\ell(\mathbf{y})\,\mathrm{d}y = 1$）：

$$\int_{\mathbb{R}^3}\eta_\ell(\mathbf{y})\,\big[\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x})\otimes\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x})\big]\,\mathrm{d}y = (\mathbf{v}\otimes\mathbf{v})^\ell(\mathbf{x}) - \mathbf{v}^\ell(\mathbf{x})\otimes\mathbf{v}(\mathbf{x}) - \mathbf{v}(\mathbf{x})\otimes\mathbf{v}^\ell(\mathbf{x}) + \mathbf{v}(\mathbf{x})\otimes\mathbf{v}(\mathbf{x}).$$

再展开 $(\mathbf{v}(\mathbf{x}) - \mathbf{v}^\ell(\mathbf{x}))\otimes(\mathbf{v}(\mathbf{x}) - \mathbf{v}^\ell(\mathbf{x})) = \mathbf{v}\otimes\mathbf{v} - \mathbf{v}\otimes\mathbf{v}^\ell - \mathbf{v}^\ell\otimes\mathbf{v} + \mathbf{v}^\ell\otimes\mathbf{v}^\ell$。两式相减，交叉项与 $\mathbf{v}\otimes\mathbf{v}$ 精确抵消，立得**交换子二次恒等式**：

$$\boxed{\;R_\ell(\mathbf{x}) = \int_{\mathbb{R}^3}\eta_\ell(\mathbf{y})\,\big[\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x})\otimes\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x})\big]\,\mathrm{d}y - \big(\mathbf{v}(\mathbf{x}) - \mathbf{v}^\ell(\mathbf{x})\big)\otimes\big(\mathbf{v}(\mathbf{x}) - \mathbf{v}^\ell(\mathbf{x})\big).\;}$$

（概率直觉：把 $\eta_\ell(\mathbf{y})\,\mathrm{d}y$ 看作随机偏移 $\mathbf{Y}$ 的概率分布，记随机向量 $\mathbf{X} = \mathbf{v}(\mathbf{x}-\mathbf{Y})$，则 $R_\ell$ 正是协方差矩阵 $\mathbb{E}[\mathbf{X}\otimes\mathbf{X}] - \mathbb{E}[\mathbf{X}]\otimes\mathbb{E}[\mathbf{X}]$，上式不过是关于参考点 $\mathbf{v}(\mathbf{x})$ 的平行轴方差恒等式！）

**第 4 步（三条初等 Hölder 估计）**：对任意 $\mathbf{x}\in\mathbb{T}_L^3$ 与 $\lvert\mathbf{y}\rvert \le \ell$：

**1.** 速度增量满足 $\lvert\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x})\rvert = \lvert\mathbf{v}(\mathbf{x}-\mathbf{y}) - \mathbf{v}(\mathbf{x})\rvert \le M\lvert\mathbf{y}\rvert^\alpha \le M\ell^\alpha$。

**2.** 滤波误差满足 $\lvert\mathbf{v}(\mathbf{x}) - \mathbf{v}^\ell(\mathbf{x})\rvert = \left\lvert\int_{\lvert\mathbf{y}\rvert\le\ell}\eta_\ell(\mathbf{y})\big(-\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x})\big)\,\mathrm{d}y\right\rvert \le M\ell^\alpha$。代入第 3 步恒等式，由于两项全是**二次的**，我们一举赚到了 **$\ell^{2\alpha}$** 的衰减：

$$\lvert R_\ell(\mathbf{x},t)\rvert \le \int_{\lvert\mathbf{y}\rvert\le\ell}\eta_\ell(\mathbf{y})\,\lvert\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x})\rvert^2\,\mathrm{d}y + \lvert\mathbf{v}(\mathbf{x}) - \mathbf{v}^\ell(\mathbf{x})\rvert^2 \le 2 M^2\,\ell^{2\alpha}.$$

**3.** 滤波梯度满足 $\nabla_{\mathbf{x}}\mathbf{v}^\ell(\mathbf{x}) = \int_{\mathbb{R}^3}(\nabla\eta_\ell)(\mathbf{y})\,\mathbf{v}(\mathbf{x}-\mathbf{y})\,\mathrm{d}y$。利用紧支磨光核的零积分性质 $\int_{\mathbb{R}^3}\nabla\eta_\ell(\mathbf{y})\,\mathrm{d}y = \mathbf{0}$，可在被积函数里免费减去常数 $\mathbf{v}(\mathbf{x})$：

$$\nabla_{\mathbf{x}}\mathbf{v}^\ell(\mathbf{x}) = \int_{\lvert\mathbf{y}\rvert\le\ell}(\nabla\eta_\ell)(\mathbf{y})\,\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x})\,\mathrm{d}y.$$

因 $\nabla\eta_\ell(\mathbf{y}) = \ell^{-4}(\nabla\eta)(\mathbf{y}/\ell)$，有 $\int\lvert\nabla\eta_\ell(\mathbf{y})\rvert\,\mathrm{d}y = C_\eta\,\ell^{-1}$（其中 $C_\eta = \int_{\mathbb{R}^3}\lvert\nabla\eta(\mathbf{z})\rvert\,\mathrm{d}z$）。故

$$\lvert\nabla_{\mathbf{x}}\mathbf{v}^\ell(\mathbf{x},t)\rvert \le \int_{\lvert\mathbf{y}\rvert\le\ell}\lvert\nabla\eta_\ell(\mathbf{y})\rvert\,M\lvert\mathbf{y}\rvert^\alpha\,\mathrm{d}y \le C_\eta\,M\,\ell^{\alpha - 1}.$$

**第 5 步（通量标度与 $\ell \to 0^+$ 极限）**：把第 4 步的两个逐点界代回尺度-$\ell$ 能量通量 $\Pi_\ell(t)$：

$$\boxed{\;\lvert\Pi_\ell(t)\rvert = \left\lvert\int_{\mathbb{T}_L^3} R_\ell\colon\nabla\mathbf{v}^\ell\,\mathrm{d}x\right\rvert \le 2 C_\eta L^3 M^3\,\ell^{3\alpha - 1}.\;}$$

对第 2 步的滤波能量平衡在 $[t_1, t_2]$ 上积分：

$$\left\lvert\frac{1}{2}\lVert\mathbf{v}^\ell(t_2)\rVert_{L^2}^2 - \frac{1}{2}\lVert\mathbf{v}^\ell(t_1)\rVert_{L^2}^2\right\rvert = \left\lvert\int_{t_1}^{t_2}\Pi_\ell(t)\,\mathrm{d}t\right\rvert \le 2 C_\eta L^3(t_2 - t_1) M^3\,\ell^{3\alpha - 1}.$$

当 **$\alpha \gt 1/3$** 时，指数 **$3\alpha - 1 \gt 0$**，故当 $\ell \to 0^+$ 时右端趋于 $0$！同时因 $\mathbf{v}(\cdot,t)$ 连续，$\mathbf{v}^\ell(\cdot,t) \to \mathbf{v}(\cdot,t)$ 一致收敛（从而在 $L^2(\mathbb{T}_L^3)$ 中强收敛），于是左端趋于 $\left\lvert\frac{1}{2}\lVert\mathbf{v}(t_2)\rVert_{L^2}^2 - \frac{1}{2}\lVert\mathbf{v}(t_1)\rVert_{L^2}^2\right\rvert$。因此动能严格守恒！证毕。

顺带一提：恰好在临界值 $\alpha = 1/3$ 处，$\ell^{3\alpha - 1} = \ell^0 = 1$——通量上界恰好停止衰减，从而为非零的局域耗散分布（Duchon–Robert 耗散测度 $D[\mathbf{v}] = \lim_{\ell\to 0^+}\Pi_\ell(\mathbf{x},t)$）打开了第一道门缝！

### 5.4 负向的解决（凸积分）与通向第零定律的剩余鸿沟

Onsager 猜想的负向（构造 $\alpha \lt 1/3$ 的耗散 Euler 弱解）则经历了近七十年的漫长攻坚：

- **早期先驱**：Scheffer（1993）与 Shnirelman（1997）首次构造出时空紧支的 $L^2$ 弱 Euler 解（平白无故从静止加速又回到静止，彻底违背能量守恒），但正则性极低。
- **凸积分革命**：Camillo De Lellis 与 László Székelyhidi Jr.（2009–2013）把 Nash–Kuiper 等距嵌入与 Gromov $h$-原理中的**凸积分**（convex integration）方法系统引入流体 PDE。其核心思想是从一个不满足精确 Euler 方程、带有残余 Reynolds 应力 $R_q$ 的"亚解"出发，迭代叠加频率越来越高、振幅越来越小的局部化振荡块（Beltrami 波与后来的 Mikado 流），用新振荡块的自相互作用去逐步消去残余应力 $R_q \to 0$，同时精确控制 $C^\alpha$ 范数收敛。
- **终结 Onsager 猜想**：沿着这一路线，Phil Isett（2018，*Annals of Mathematics*）首次突破全部 $\alpha \lt 1/3$ 的指数壁垒构造出非平凡紧支弱 Euler 解，随后 Tristan Buckmaster、De Lellis、Székelyhidi 与 Vlad Vicol（2019，*CPAM*）构造出对任意 $\alpha \lt 1/3$ 动能严格单调递减的 $C^0([0,T]; C^\alpha(\mathbb{T}^3))$ 耗散弱 Euler 解，至此 **Onsager 猜想宣告彻底解决**！

然而，我们必须清醒地看到 **Onsager 猜想的解决 $\neq$ 湍流第零定律的证明**，二者之间仍横亘着一道深邃的鸿沟：

**1.** 凸积分构造出的是人工精细拼接的**孤立弱 Euler 解**，而非由真实有黏三维 Navier–Stokes 方程经 $\nu \to 0^+$ 演化出来的**物理无黏极限**。事实上，Buckmaster 与 Vicol（2019）甚至用凸积分证明了三维 Navier–Stokes 弱解（非 Leray–Hopf 类）的非唯一性——这说明"野弱解"太多了，而物理关心的是**从光滑初值与光滑外力出发的唯一 Navier–Stokes 解在 $\nu \to 0^+$ 下的归宿**。

**2.** 近年来数学界在反常耗散的"热身问题"上已取得振奋人心的突破：在**被动标量对流–扩散方程**（$\partial_t\theta^\kappa + \mathbf{v}\cdot\nabla\theta^\kappa = \kappa\Delta\theta^\kappa$）中，Drivas–Elgindi–Iyer–Jeong（2022）等人严格构造出了 $C^\alpha$ 无散速度场驱动的反常标量耗散；紧接着 Bruè 与 De Lellis（2023）对**受粗糙外力（空间 $C^\alpha$ 级或随尺度精细设计的时变外力）驱动的三维 Navier–Stokes 方程**首次严格证明了反常能量耗散。但对于**固定光滑定常外力**驱动的物理三维 Navier–Stokes 方程，证明无黏极限普遍发生反常耗散，至今仍是完全未破的处女地。

---

## 6. Post-Millennium Problem 5：通有正则性与第零定律猜想全景

2026 年底，数学物理学家 John Baez 在其 *Post-Millennium Problems* 系列文章中梳理了自 2000 年 Clay 七大千禧年问题以来浮现的下一代核心数学难题。其中第 5 号候选问题（**Problem 5: The Zeroth Law of Turbulence**）直接对准了 Clay 原版 Navier–Stokes 千禧年问题在物理上的"未竟之志"：原版千禧年问题只问"**是否每个光滑初值都不会在有限时间内爆破**"（最坏情形正则性），却对物理学家最关心的**湍流耗散行为**只字未提。Baez（综合多位流体 PDE 专家的视角）将其重塑为一个将**通有正则性**与**湍流第零定律**合二为一的宏大猜想。

### 6.1 猜想的精确陈述

设物理空间为边长 $L \gt 0$ 的三维立方体区域 $\Omega = [0, L]^3$，施加物理的**无滑移刚性边界条件**：

$$\mathbf{v}(\mathbf{x},t)\rvert_{\partial\Omega} = \mathbf{0}.$$

回忆[第 6 章](./06-heat-stokes-navier-stokes-pde.md)建立的 **Stokes 算子** $A = -\mathbb{P}\Delta$：它在无散平方可积空间 $H = L^2_\sigma(\Omega)$ 上是正定自伴无界算子，且因 $\Omega$ 有界、Sobolev 嵌入 $V = H_{0,\sigma}^1(\Omega) \hookrightarrow H$ 紧致，逆算子 $A^{-1}$ 是 $H$ 上的紧自伴正算子。由[第 2 章](./02-hilbert-spaces-spectral-theory.md)的紧自伴算子谱定理，$H$ 存在由 $A$ 的特征向量组成的标准正交基 $\{\mathbf{w}_1, \mathbf{w}_2, \dots\}$，满足

$$A\mathbf{w}_k = \lambda_k \mathbf{w}_k, \qquad 0 \lt \lambda_1 \le \lambda_2 \le \dots \to +\infty.$$

对任意固定的正整数截断 $N \ge 1$，把初值速度场 $\mathbf{v}_0$ 与定常外力 $\mathbf{f}$ 取为前 $N$ 个 Stokes 特征模态的随机线性组合：

$$\mathbf{v}_0(\mathbf{x}) = \sum_{k=1}^N a_k\,\mathbf{w}_k(\mathbf{x}), \qquad \mathbf{f}(\mathbf{x}) = \sum_{k=1}^N b_k\,\mathbf{w}_k(\mathbf{x}),$$

其中 $2N$ 个实系数 $a_1, \dots, a_N, b_1, \dots, b_N$ 是**独立同分布的标准高斯随机变量 $\mathcal{N}(0, 1)$**（注意：随机抽样完成之后，$(\mathbf{v}_0, \mathbf{f})$ 即被固定，不再随 $\nu$ 变化）。

> **猜想（Post-Millennium Problem 5：通有正则性与湍流第零定律）**：对任意正整数 $N \ge 1$，关于上述 $\mathbb{R}^{2N}$ 上的高斯概率测度，**以概率 $1$（几乎必然）**同时成立以下两条性质：
>
> **（1）通有全局正则性（Generic Global Regularity）**：对一切黏度 $\nu \gt 0$，立方体 $\Omega = [0,L]^3$ 上初值为 $\mathbf{v}_0$、定常外力为 $\mathbf{f}$、满足无滑移边界条件 $\mathbf{v}\rvert_{\partial\Omega} = \mathbf{0}$ 的三维不可压缩 Navier–Stokes 方程，存在对一切时间 $t \gt 0$ 均光滑的唯一全局解。
>
> **（2）湍流第零定律（Zeroth Law of Turbulence）**：存在仅依赖抽样 $(\mathbf{v}_0, \mathbf{f})$（而**与 $\nu$ 无关**）的正常数 $c \gt 0$，使得对一切充分小的 $\nu \gt 0$，时空平均能量耗散率满足下界

$$\boxed{\;\varepsilon \equiv \nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle \ge c\,\frac{U^3}{L}, \qquad U \equiv \langle\lvert\mathbf{v}\rvert^2\rangle^{1/2}.\;}$$

（注：为什么必须把第（1）条与第（2）条捆绑在一起？因为若某条轨道在有限时间内爆破，连光滑解的长时间平均 $\varepsilon$ 与 $U$ 都无法不依赖弱解选取而良好定义；同时，把"所有初值"放宽到"高斯概率 $1$"，也直击流体物理的核心关切——即便最坏情形下存在极端精细构造的奇异爆破解，只要它们落在零测度集上，真实自然界中的湍流演化就永远既正则又服从第零定律！）

### 6.2 立方体边界、边界层分离与 Kato 判据（1984）

细心的读者一定会立刻发现：第 4 节的 Doering–Foias 上界是在**无边界的周期盒 $\mathbb{T}_L^3$** 上证明的，而 Problem 5 却明确选在**带无滑移壁面的立方体 $\Omega = [0,L]^3$** 上！千万不要小看这一改动——**固体壁面的出现，甚至让上界 $\varepsilon \le C U^3/L$ 本身都陡然变得极其棘手！**

原因一目了然。回到 Doering–Foias 证明的第 2 步：若在有界区域 $\Omega$ 上用外力形状 $\boldsymbol\psi$ 检验 Navier–Stokes 方程并对黏性项 $-\nu\Delta\mathbf{v}$ 作两次分部积分，Green 公式会吐出一个边界项：

$$-\nu\int_\Omega (\Delta\mathbf{v})\cdot\boldsymbol\psi\,\mathrm{d}x = -\nu\int_\Omega \mathbf{v}\cdot(\Delta\boldsymbol\psi)\,\mathrm{d}x - \nu\int_{\partial\Omega}\big(\partial_{\mathbf{n}}\mathbf{v}\big)\cdot\boldsymbol\psi\,\mathrm{d}S + \nu\int_{\partial\Omega}\mathbf{v}\cdot(\partial_{\mathbf{n}}\boldsymbol\psi)\,\mathrm{d}S.$$

由于 $\mathbf{v}\rvert_{\partial\Omega} = \mathbf{0}$ 且 Stokes 特征模态也满足 $\boldsymbol\psi\rvert_{\partial\Omega} = \mathbf{0}$，看起来两个边界积分竟然**恰好消失**？先别急着欢呼——检查压强项！

$$\int_\Omega (\nabla p)\cdot\boldsymbol\psi\,\mathrm{d}x = -\int_\Omega p(\nabla\cdot\boldsymbol\psi)\,\mathrm{d}x + \int_{\partial\Omega} p(\boldsymbol\psi\cdot\mathbf{n})\,\mathrm{d}S = 0$$

确实也为零；非线性项边界项也因 $\mathbf{v}\rvert_{\partial\Omega} = \mathbf{0}$ 为零！那边界到底难在哪里？

**第一，壁面奇异性与立方体棱角**：在光滑有界区域上，Stokes 特征模态 $\mathbf{w}_k$ 满足 $A\mathbf{w}_k = -\mathbb{P}\Delta\mathbf{w}_k = \lambda_k\mathbf{w}_k$，即 $-\Delta\mathbf{w}_k + \nabla q_k = \lambda_k\mathbf{w}_k$（注意这里多出了一个非零的**内部压强梯度 $\nabla q_k$**！），而且 $\mathbf{w}_k$ 的二阶导数在立方体 $[0,L]^3$ 的 $12$ 条棱和 $8$ 个角点附近存在椭圆角点奇异性。更本质地，在带驱动壁面（如边界剪切 Couette 流、压力驱动管流）的真实壁面湍流中，边界上 $\mathbf{v}\rvert_{\partial\Omega} \ne \mathbf{0}$，壁面切应力 $\nu\partial_{\mathbf{n}}\mathbf{v}\rvert_{\partial\Omega}$ 无法消去，Doering–Constantin 必须动用精巧的"背景场变分法"（background field method）构造厚度 $O(\mathrm{Re}^{-1})$ 的边界层试探场才能勉强恢复 $\varepsilon \lesssim U^3/L$ 的上界！

**第二，壁面涡量生成、边界层分离与 Kato 判据（1984）**：在固体壁面附近，黏性边界条件 $\mathbf{v}\rvert_{\partial\Omega} = \mathbf{0}$ 与无黏 Euler 方程允许的滑移边界条件 $\mathbf{v}^E\cdot\mathbf{n}\rvert_{\partial\Omega} = 0$ 直接冲突，迫使流体在壁面形成厚度约为 Prandtl 尺度 $\delta_P \sim \mathrm{Re}^{-1/2} L$ 的**边界层**。边界层内的强速度剪切源源不断地在壁面产生高强度涡量，并发生**边界层分离**，把涡片抛射进立方体内部，剧烈搅动三维湍流。

关于壁面边界层与无黏极限的关系，Tosio Kato 在 1984 年证明了一个里程碑式的充要定理：

> **定理（Kato 边界层耗散判据，1984）**：设 $\Omega$ 为光滑有界区域，$\mathbf{v}_0$ 足够光滑，在 $[0,T]$ 上无黏 Euler 方程（带滑移边界条件 $\mathbf{v}^E\cdot\mathbf{n}\rvert_{\partial\Omega} = 0$）存在光滑解 $\mathbf{v}^E$，而 $\mathbf{v}^\nu$ 为带无滑移边界条件的 Navier–Stokes 解。则 $\mathbf{v}^\nu \to \mathbf{v}^E$ 在 $L^\infty(0,T; L^2(\Omega))$ 中成立，**当且仅当**在厚度仅为 $c\nu$（远薄于 Prandtl 厚度 $\nu^{1/2}$！）的极薄壁面边界层 $\Gamma_{c\nu} = \{\mathbf{x}\in\Omega \colon \operatorname{dist}(\mathbf{x},\partial\Omega) \lt c\nu\}$ 内的能量耗散趋于零：

$$\lim_{\nu\to 0^+} \nu\int_0^T\int_{\Gamma_{c\nu}}\lvert\nabla\mathbf{v}^\nu(\mathbf{x},t)\rvert^2\,\mathrm{d}x\,\mathrm{d}t = 0.$$

Kato 判据把壁面反常耗散的机制暴露得淋漓尽致：哪怕壁面内极薄的 $O(\nu)$ 层里出现 $O(\nu^{-1})$ 量级的速度梯度（形成涡片），仅凭这层肉眼不可见的薄膜就足以贡献 $O(1)$ 的反常耗散，从而彻底阻止 Navier–Stokes 解收敛到光滑 Euler 解！在带壁面的立方体中，体相的 Richardson 级串与壁面的边界层涡量脱落交织在一起，使 Problem 5 比纯周期盒情形既更贴近真实物理，又蕴含着更丰富的分析挑战。

### 6.3 为什么"高斯概率 1"不可或缺

回顾全文，不难看出高斯概率测度在 Problem 5 中一石三鸟的精妙作用：

**1. 排除了破坏第零定律的特殊对称解**：如第 2.4 节与第 4.3 节所证，二维不变流、轴对称无旋流以及精确一维层流平衡点均不满足 $\varepsilon \ge c\,U^3/L$；但它们在系数空间 $\mathbb{R}^{2N}$ 中只构成低维子空间，高斯测度严格为零。另外值得玩味的是 $N = 1$ 的极端情形：在无滑移立方体上，第一 Stokes 特征空间（由于六个壁面的三维约束）已不再是平庸的一维剪切流，但立方体对称群仍可能使单个特征模态具有离散反射对称性；对一般 $N$（尤其是充分大的 $N$），独立高斯抽样几乎必然打破一切几何对称性。

**2. 绕开了病态初值的"最坏情形陷阱"**：Clay 原版千禧年问题要求排除*任何*单个光滑初值的有限时间爆破。然而 Terence Tao（2016）对保持能量等式与标度不变性的"平均化 Navier–Stokes 方程"构造出了有限时间爆破解，Hou–Luo（2014）对带边界的 3D 轴对称 Euler 方程也给出了强有力的数值爆破证据。即便未来真有人在 3D Navier–Stokes 中构造出某个极度精细调谐的爆破初值，只要这类奇点像 Cantor 集一样测度为零，**通有全局正则性**依然巍然不动。

**3. 指向流体统计力学与遍历性**：对固定 $(\mathbf{v}_0, \mathbf{f})$ 的长时间平均 $\langle\cdot\rangle$，最终要回答的其实是 Navier–Stokes 动力系统在高 $\mathrm{Re}$ 下的**不变测度（统计定态）**是否具有遍历性，以及其支撑集是否远离所有低耗散层流态——这把偏微分方程、动力系统、谱理论与非平衡统计物理汇成了一体。

### 6.4 本章知识与全书接口总览

下表汇总了从经典流体方程走向 Post-Millennium Problem 5 的四大支柱及其在本仓库中的位置：

| 支柱方向 | 核心数学/物理对象 | 关键定理或标度律 | 仓库交叉接口 |
| :--- | :--- | :--- | :--- |
| 涡量与维数机理 | 三维涡旋拉伸 $(\boldsymbol\omega\cdot\nabla)\mathbf{v}$ vs. 二维 $Z$ 守恒 | Fjørtoft 三波数比 $\Delta E_1/\Delta E_3 = (k_3^2-k_2^2)/(k_2^2-k_1^2)$ | [理论力学第 16 章](../../classical-mechanics/docs/16-fluid-mechanics-navier-stokes.md) |
| K41 统计标度 | 惯性区、耗散尺度 $\eta = (\nu^3/\varepsilon)^{1/4}$ | $E(k) = C_K\varepsilon^{2/3}k^{-5/3}$，$S_3^\parallel(\ell) = -\frac{4}{5}\varepsilon\ell$ | [热统第 17 章](../../thermal-physics/docs/17-fluctuation-theory.md) |
| 严格耗散界与无黏极限 | Doering–Foias 上界、亚格子交换子 $R_\ell$ | $\varepsilon \le \frac{U^3}{L}(c_1 + c_2/\mathrm{Re})$，Onsager 临界 $\alpha = 1/3$ | [第 5 章](./05-distributions-sobolev-elliptic-pde.md) |
| Problem 5 完整表述 | 立方体无滑移 Stokes 特征基、高斯抽样、边界层 | 通有正则性 $+$ 第零定律 $\varepsilon \ge c\,U^3/L$，Kato 判据 | [第 6 章](./06-heat-stokes-navier-stokes-pde.md) |

---

## 小结

1. **三维与二维湍流的本质分水岭**：三维涡量方程中的涡旋拉伸项 $(\boldsymbol\omega\cdot\nabla)\mathbf{v}$ 通过拉长涡管、压缩尺度放大涡拟能 $Z$，驱动动能向小尺度正向级串，使 $\varepsilon = 2\nu Z/L^3$ 有可能在 $\nu \to 0^+$ 下维持 $O(1)$；而二维流中 $(\boldsymbol\omega\cdot\nabla)\mathbf{v} \equiv \mathbf{0}$，能量与涡拟能双守恒经由 Fjørtoft 定理迫使能量逆向流向大尺度、涡拟能正向流向小尺度，彻底扼杀了反常能量耗散。
2. **Kolmogorov 1941（K41）理论**：在 $\mathrm{Re} = UL/\nu \gg 1$ 时，级串通量 $\varepsilon \sim U^3/L$ 终止于 Kolmogorov 尺度 $\eta = (\nu^3/\varepsilon)^{1/4} \sim \mathrm{Re}^{-3/4}L$（三维自由度 $\sim \mathrm{Re}^{9/4}$）。在惯性区 $\eta \ll \ell \ll L$ 中，量纲分析给出 $-5/3$ 能谱与 $\lvert\delta_{\boldsymbol\ell}\mathbf{v}\rvert \sim (\varepsilon\ell)^{1/3}$；而由 Kármán–Howarth 方程严格导出的 $4/5$ 律 $S_3^\parallel(\ell) = -\frac{4}{5}\varepsilon\ell$ 既是无待定常数的精确恒等式，也刻画了正向级串打破时间反演对称性的统计箭头。
3. **Doering–Foias 上界与上下界的不对称性**：在周期盒上用定常光滑外力的形状函数 $\boldsymbol\phi$ 检验 Navier–Stokes 方程，分部积分将导数全部转移至 $\boldsymbol\phi$，十行即证所有 Leray–Hopf 弱解皆满足 $\varepsilon \le \frac{U^3}{L}(c_1 + c_2/\mathrm{Re})$。与之相反，匹配下界 $\varepsilon \ge c\,U^3/L$ 对层流与二维不变解失效，必须依靠对高 $\mathrm{Re}$ 通有动力学的深刻理解。
4. **Onsager 猜想**：若无黏极限发生反常耗散，极限 Euler 弱解必然非光滑。Constantin–E–Titi（1994）通过亚格子 Reynolds 应力的二次交换子恒等式证明尺度-$\ell$ 能量通量 $\lvert\Pi_\ell\rvert \lesssim \ell^{3\alpha-1}$，从而 $\alpha \gt 1/3$ 保证能量守恒；Isett（2018）与 Buckmaster–De Lellis–Székelyhidi–Vicol（2019）通过凸积分对全部 $\alpha \lt 1/3$ 构造出耗散弱解，彻底解决 Onsager 猜想，但凸积分孤立解与物理无黏极限之间仍有本质距离。
5. **Post-Millennium Problem 5**：在带无滑移壁面的立方体 $[0,L]^3$ 上，以 Stokes 算子前 $N$ 阶特征模态的独立高斯随机线性组合作为初值与定常外力，猜想以概率 $1$ 同时成立通有全局正则性与湍流第零定律 $\varepsilon \ge c\,U^3/L$。它将 Clay 正则性问题、壁面边界层（Kato 判据）、谱理论与非平衡统计物理融为一体。

---

## 自检问题

**1.** 在二维无黏不可压缩流中，设一次非线性三波数相互作用发生在 $k_1 = 1,\; k_2 = 2,\; k_3 = 4$ 三个波数之间，且中间波数 $k_2$ 净流失了 $\Delta E_2 = -10$ 单位的能量。

（a）精确计算流向 $k_1$ 与 $k_3$ 的能量增量 $\Delta E_1, \Delta E_3$，以及三个波数的涡拟能增量 $\Delta Z_1, \Delta Z_2, \Delta Z_3$，并验证总能量与总涡拟能守恒；
（b）对一般连续二维能谱 $E(k) \ge 0$，证明对任意截断波数 $K \gt 0$ 皆有 $\int_K^\infty E(k)\,\mathrm{d}k \le Z/K^2$，并由此解释为什么二维无黏流中有限份额的动能不可能转移到任意高的波数。

<details markdown="1">
<summary>点击显示答案</summary>

（a）直接代入第 2.3 节 Fjørtoft 公式（$k_1^2 = 1,\; k_2^2 = 4,\; k_3^2 = 16$，故 $k_3^2 - k_1^2 = 15,\; k_3^2 - k_2^2 = 12,\; k_2^2 - k_1^2 = 3$）：

$$\Delta E_1 = -\frac{k_3^2 - k_2^2}{k_3^2 - k_1^2}\,\Delta E_2 = -\frac{12}{15}(-10) = 8, \qquad \Delta E_3 = -\frac{k_2^2 - k_1^2}{k_3^2 - k_1^2}\,\Delta E_2 = -\frac{3}{15}(-10) = 2.$$

核验能量守恒：$\Delta E_1 + \Delta E_2 + \Delta E_3 = 8 - 10 + 2 = 0$。可以看到流出 $k_2$ 的能量中有 $80\%$ 去了更低波数（更大尺度）$k_1$，仅 $20\%$ 去了更高波数 $k_3$。

再计算各波数涡拟能增量 $\Delta Z_j = k_j^2 \Delta E_j$：$\Delta Z_1 = 1\times 8 = 8$，$\Delta Z_2 = 4\times(-10) = -40$，$\Delta Z_3 = 16\times 2 = 32$。核验涡拟能守恒：$\Delta Z_1 + \Delta Z_2 + \Delta Z_3 = 8 - 40 + 32 = 0$。恰好相反，流出 $k_2$ 的涡拟能中有 $32/40 = 80\%$ 去了更高波数（更小尺度）$k_3$，仅 $20\%$ 去了 $k_1$！

（b）对任意 $k \ge K \gt 0$，有 $1 \le k^2/K^2$。因为 $E(k) \ge 0$，在 $[K, \infty)$ 上积分立得

$$\int_K^\infty E(k)\,\mathrm{d}k \le \frac{1}{K^2}\int_K^\infty k^2 E(k)\,\mathrm{d}k \le \frac{1}{K^2}\int_0^\infty k^2 E(k)\,\mathrm{d}k = \frac{Z}{K^2}.$$

由于二维无黏流动中总涡拟能 $Z$（乃至黏性自由衰减时的 $Z(t) \le Z(0)$）保持有界常数，而总动能 $E \gt 0$ 固定，只要取 $K \gg \sqrt{Z/E}$，波数大于 $K$ 的区间里所能容纳的动能占比至多为 $Z/(K^2 E) \ll 1$。这从根本上禁止了像三维那样的正向能量级串把有限比例的动能一路送往 $k \to \infty$。

</details>

**2.** 在 K41 理论中，尺度 $\ell$ 上涡的翻转时间为 $\tau_\ell \sim \varepsilon^{-1/3}\ell^{2/3}$，而黏性在该尺度上抹平速度梯度所需的扩散时间为 $\tau_{\mathrm{visc}}(\ell) \sim \ell^2/\nu$。

（a）令 $\tau_\ell = \tau_{\mathrm{visc}}(\ell)$ 解出 Kolmogorov 耗散尺度 $\eta$，并进而推导出 Kolmogorov 速度 $u_\eta$ 与时间 $\tau_\eta$；
（b）对一架雷诺数 $\mathrm{Re} = 10^7$、特征翼弦长 $L = 1\,\mathrm{m}$ 的机翼绕流，估算耗散尺度 $\eta$、三维直接数值模拟所需的空间网格点数 $N_{\mathrm{dof}} \sim (L/\eta)^3$，以及大涡翻转时间与 Kolmogorov 时间之比 $\tau_L/\tau_\eta$。

<details markdown="1">
<summary>点击显示答案</summary>

（a）令两种特征时间相等：

$$\varepsilon^{-1/3}\eta^{2/3} = \frac{\eta^2}{\nu} \implies \eta^{4/3} = \nu\varepsilon^{-1/3} \implies \eta = \left(\frac{\nu^3}{\varepsilon}\right)^{1/4}.$$

将 $\eta$ 代回惯性区标度 $u_\ell \sim (\varepsilon\ell)^{1/3}$ 与 $\tau_\ell \sim \varepsilon^{-1/3}\ell^{2/3}$，立得

$$u_\eta = (\varepsilon\eta)^{1/3} = (\nu\varepsilon)^{1/4}, \qquad \tau_\eta = \frac{\eta}{u_\eta} = \left(\frac{\nu}{\varepsilon}\right)^{1/2}.$$

顺便核对局域 Reynolds 数：$\mathrm{Re}_\eta = u_\eta\eta/\nu = (\nu\varepsilon)^{1/4}(\nu^3\varepsilon^{-1})^{1/4}/\nu = 1$，与定义完全自洽。

（b）代入 $\varepsilon \sim U^3/L$ 与 $\mathrm{Re} = UL/\nu = 10^7$：

$$\frac{L}{\eta} \sim \mathrm{Re}^{3/4} = 10^{5.25} \approx 1.8\times 10^5 \implies \eta \approx 5.6\,\mu\mathrm{m}, \qquad N_{\mathrm{dof}} \sim \left(\frac{L}{\eta}\right)^3 \sim \mathrm{Re}^{9/4} = 10^{15.75} \approx 5.6\times 10^{15},$$

$$\frac{\tau_L}{\tau_\eta} \sim \frac{L/U}{(\nu L / U^3)^{1/2}} = \mathrm{Re}^{1/2} = 10^{3.5} \approx 3.2\times 10^3.$$

（若考虑数值格式中大涡以速度 $U$ 扫过单个耗散网格 $\eta$ 的 CFL 步长约束 $\Delta t \sim \eta/U$，单个大涡翻转周期内甚至需要 $L/\eta \sim \mathrm{Re}^{3/4} \approx 1.8\times 10^5$ 个时间步，总浮点运算量远超现代超算极限。）

</details>

**3.** 考虑周期盒 $\mathbb{T}_L^3$ 上的精确一维定常层流（Kolmogorov 剪切流）：

$$\mathbf{v}(x,y,z) = \left(\sqrt{2}\,U\sin\!\left(\frac{2\pi y}{L}\right),\; 0,\; 0\right),$$

其中 $U \gt 0$ 为常数。

（a）验证它满足 $\nabla\cdot\mathbf{v} = 0$、$(\mathbf{v}\cdot\nabla)\mathbf{v} = \mathbf{0}$ 且均方根速度恰为 $U$，并求出维持该定态流所需的定常外力 $\mathbf{f}(\mathbf{x}) = F\,\boldsymbol\phi(\mathbf{x}/L)$（要求 $\lVert\boldsymbol\phi\rVert_{L^2(\mathbb{T}_1^3)} = 1$）；
（b）计算该层流解的精确耗散率 $\varepsilon$ 与 Doering–Foias 定理给出的上界 $\varepsilon_{\mathrm{DF}} = c_1 U^3/L + c_2\nu U^2/L^2$，对比二者在 $\mathrm{Re} \ll 1$ 与 $\mathrm{Re} \gg 1$ 两个极限下的关系。

<details markdown="1">
<summary>点击显示答案</summary>

（a）显然 $\nabla\cdot\mathbf{v} = \partial_x v_1 = 0$，且 $(\mathbf{v}\cdot\nabla)\mathbf{v} = v_1(y)\,\partial_x\mathbf{v} = \mathbf{0}$。计算均方根速度：

$$\frac{1}{L^3}\int_{\mathbb{T}_L^3}\lvert\mathbf{v}\rvert^2\,\mathrm{d}x = \frac{1}{L}\int_0^L 2U^2\sin^2\!\left(\frac{2\pi y}{L}\right)\mathrm{d}y = U^2 \implies U_{\mathrm{rms}} = U.$$

取 $p \equiv 0$，定常 Navier–Stokes 方程退化为 $\mathbf{f} = -\nu\Delta\mathbf{v}$。因 $\partial_y^2\sin(2\pi y/L) = -\frac{4\pi^2}{L^2}\sin(2\pi y/L)$，故

$$\mathbf{f}(\mathbf{x}) = \frac{4\pi^2\nu U}{L^2}\left(\sqrt{2}\sin\!\left(\frac{2\pi y}{L}\right),\; 0,\; 0\right) = F\,\boldsymbol\phi\!\left(\frac{\mathbf{x}}{L}\right),$$

其中外力幅值与归一化无量纲形状函数分别为

$$F = \frac{4\pi^2\nu U}{L^2}, \qquad \boldsymbol\phi(\mathbf{y}) = \big(\sqrt{2}\sin(2\pi y_2),\; 0,\; 0\big), \qquad \int_{\mathbb{T}_1^3}\lvert\boldsymbol\phi(\mathbf{y})\rvert^2\,\mathrm{d}y = 1.$$

（b）直接计算精确能量耗散率：

$$\varepsilon = \nu\frac{1}{L}\int_0^L \left(\sqrt{2}\,U\,\frac{2\pi}{L}\cos\!\left(\frac{2\pi y}{L}\right)\right)^2\mathrm{d}y = \frac{4\pi^2\nu U^2}{L^2} = \frac{U^3}{L}\cdot\frac{4\pi^2}{\mathrm{Re}}.$$

再计算 Doering–Foias 定理的两个无量纲常数：

$$c_1 = \lVert\nabla\boldsymbol\phi\rVert_\infty = \sup_{y_2\in[0,1]}\lvert 2\sqrt{2}\pi\cos(2\pi y_2)\rvert = 2\sqrt{2}\pi, \qquad c_2 = \lVert\Delta\boldsymbol\phi\rVert_{L^2(\mathbb{T}_1^3)} = \left(\int_0^1 \big(-4\pi^2\sqrt{2}\sin(2\pi y_2)\big)^2\,\mathrm{d}y_2\right)^{1/2} = 4\pi^2.$$

于是 Doering–Foias 上界为

$$\varepsilon_{\mathrm{DF}} = 2\sqrt{2}\pi\,\frac{U^3}{L} + 4\pi^2\,\nu\,\frac{U^2}{L^2} = \frac{U^3}{L}\left(2\sqrt{2}\pi + \frac{4\pi^2}{\mathrm{Re}}\right).$$

对比结果极为精彩：
- 在**低 Reynolds 数极限（$\mathrm{Re} \ll 1$）**下，黏性项 $c_2\nu U^2/L^2 = 4\pi^2\nu U^2/L^2$ 与精确耗散率 $\varepsilon$ **完全相等**，连常数因子 $4\pi^2$ 都分毫不差（说明 Doering–Foias 上界的黏性项是绝对紧致的！）。
- 在**高 Reynolds 数极限（$\mathrm{Re} \gg 1$）**下，精确层流耗散 $\beta = 4\pi^2/\mathrm{Re} \to 0$，而上界 $\varepsilon_{\mathrm{DF}}/(U^3/L) \to 2\sqrt{2}\pi \gt 0$，比值 $\varepsilon/\varepsilon_{\mathrm{DF}} = O(\mathrm{Re}^{-1}) \to 0$。物理上，当 $\mathrm{Re}$ 超过临界值时该层流平衡态会发生线性失稳并转捩为三维湍流，其真实耗散率才会从 $O(\mathrm{Re}^{-1})$ 跃升到 $O(1)$ 平台。

</details>

**4.** 第 5.3 节在一致 Hölder 空间 $C^0([0,T]; C^\alpha(\mathbb{T}_L^3))$ 中证明了 Onsager 猜想的正向。试把该证明推广到更弱、更贴近湍流 $S_3(\ell)$ 统计的 Besov 型空间 $L^3(0,T; B^{\alpha,\infty}_3(\mathbb{T}_L^3))$：假设存在非负函数 $M \in L^3(0,T)$ 使得对几乎处处 $t \in [0,T]$ 与任意 $\mathbf{y} \in \mathbb{R}^3$，有

$$\lVert\delta_{\mathbf{y}}\mathbf{v}(\cdot,t)\rVert_{L^3(\mathbb{T}_L^3)} \le M(t)\,\lvert\mathbf{y}\rvert^\alpha, \qquad \alpha \gt \frac{1}{3}.$$

利用 Minkowski 积分不等式与 $L^{3/2}$–$L^3$ Hölder 不等式，逐步证明尺度-$\ell$ 能量通量满足 $\lvert\Pi_\ell(t)\rvert \le 2 C_\eta\,M(t)^3\,\ell^{3\alpha - 1}$，并推出弱解动能守恒。

<details markdown="1">
<summary>点击显示答案</summary>

沿用第 5.3 节记号 $\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x},t) = \mathbf{v}(\mathbf{x}-\mathbf{y},t) - \mathbf{v}(\mathbf{x},t)$ 与交换子恒等式

$$R_\ell(\mathbf{x},t) = \int_{\lvert\mathbf{y}\rvert\le\ell}\eta_\ell(\mathbf{y})\,\big[\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x},t)\otimes\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x},t)\big]\,\mathrm{d}y - \big(\mathbf{v}(\mathbf{x},t) - \mathbf{v}^\ell(\mathbf{x},t)\big)\otimes\big(\mathbf{v}(\mathbf{x},t) - \mathbf{v}^\ell(\mathbf{x},t)\big).$$

**第 1 步（估计 $\lVert\mathbf{v} - \mathbf{v}^\ell\rVert_{L^3}$）**：写成 $\mathbf{v}(\mathbf{x}) - \mathbf{v}^\ell(\mathbf{x}) = -\int_{\lvert\mathbf{y}\rvert\le\ell}\eta_\ell(\mathbf{y})\,\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x})\,\mathrm{d}y$，由 Minkowski 积分不等式（[第 1 章](./01-measure-lebesgue-lp.md)），

$$\lVert\mathbf{v}(\cdot,t) - \mathbf{v}^\ell(\cdot,t)\rVert_{L^3} \le \int_{\lvert\mathbf{y}\rvert\le\ell}\eta_\ell(\mathbf{y})\,\lVert\delta_{\mathbf{y}}\mathbf{v}(\cdot,t)\rVert_{L^3}\,\mathrm{d}y \le M(t)\,\ell^\alpha\int\eta_\ell(\mathbf{y})\,\mathrm{d}y = M(t)\,\ell^\alpha.$$

**第 2 步（估计 $\lVert R_\ell\rVert_{L^{3/2}}$）**：注意对任意向量场 $\mathbf{w}$，$\lvert\mathbf{w}\otimes\mathbf{w}\rvert = \lvert\mathbf{w}\rvert^2$，故 $\lVert\mathbf{w}\otimes\mathbf{w}\rVert_{L^{3/2}} = \left(\int\lvert\mathbf{w}\rvert^3\,\mathrm{d}x\right)^{2/3} = \lVert\mathbf{w}\rVert_{L^3}^2$。对 $R_\ell$ 的两项分别用 Minkowski 积分不等式与上述等式：

$$\lVert R_\ell(\cdot,t)\rVert_{L^{3/2}} \le \int_{\lvert\mathbf{y}\rvert\le\ell}\eta_\ell(\mathbf{y})\,\lVert\delta_{\mathbf{y}}\mathbf{v}(\cdot,t)\rVert_{L^3}^2\,\mathrm{d}y + \lVert\mathbf{v}(\cdot,t) - \mathbf{v}^\ell(\cdot,t)\rVert_{L^3}^2 \le M(t)^2\,\ell^{2\alpha} + M(t)^2\,\ell^{2\alpha} = 2 M(t)^2\,\ell^{2\alpha}.$$

**第 3 步（估计 $\lVert\nabla\mathbf{v}^\ell\rVert_{L^3}$）**：对 $\nabla\mathbf{v}^\ell(\mathbf{x},t) = \int_{\lvert\mathbf{y}\rvert\le\ell}(\nabla\eta_\ell)(\mathbf{y})\,\delta_{\mathbf{y}}\mathbf{v}(\mathbf{x},t)\,\mathrm{d}y$ 应用 Minkowski 积分不等式：

$$\lVert\nabla\mathbf{v}^\ell(\cdot,t)\rVert_{L^3} \le \int_{\lvert\mathbf{y}\rvert\le\ell}\lvert\nabla\eta_\ell(\mathbf{y})\rvert\,\lVert\delta_{\mathbf{y}}\mathbf{v}(\cdot,t)\rVert_{L^3}\,\mathrm{d}y \le M(t)\,\ell^\alpha\int_{\mathbb{R}^3}\lvert\nabla\eta_\ell(\mathbf{y})\rvert\,\mathrm{d}y = C_\eta\,M(t)\,\ell^{\alpha - 1}.$$

**第 4 步（$L^{3/2}$–$L^3$ Hölder 不等式与积分）**：因 $\frac{1}{3/2} + \frac{1}{3} = 1$，应用空间 Hölder 不等式得

$$\lvert\Pi_\ell(t)\rvert = \left\lvert\int_{\mathbb{T}_L^3} R_\ell\colon\nabla\mathbf{v}^\ell\,\mathrm{d}x\right\rvert \le \lVert R_\ell(\cdot,t)\rVert_{L^{3/2}}\,\lVert\nabla\mathbf{v}^\ell(\cdot,t)\rVert_{L^3} \le 2 C_\eta\,M(t)^3\,\ell^{3\alpha - 1}.$$

对时间在 $[t_1, t_2] \subset [0, T]$ 上积分，得

$$\left\lvert\frac{1}{2}\lVert\mathbf{v}^\ell(t_2)\rVert_{L^2}^2 - \frac{1}{2}\lVert\mathbf{v}^\ell(t_1)\rVert_{L^2}^2\right\rvert \le 2 C_\eta\,\ell^{3\alpha - 1}\int_0^T M(t)^3\,\mathrm{d}t.$$

由于 $M \in L^3(0,T)$ 保证右端时间积分有限，且 $\alpha \gt 1/3$ 保证 $\ell^{3\alpha - 1} \to 0$，令 $\ell \to 0^+$ 即得对几乎处处 $t_1, t_2 \in [0,T]$ 有 $\lVert\mathbf{v}(t_2)\rVert_{L^2}^2 = \lVert\mathbf{v}(t_1)\rVert_{L^2}^2$（结合弱连续性对一切 $t$ 成立）。这表明 Onsager 正向只需三阶结构函数的 $L^3$ 空间平均规律，无需处处一致的 Hölder 连续性——从而与阵发性湍流完全兼容！

</details>

**5.** 考虑二维周期盒 $\mathbb{T}_L^2$ 上受定常光滑无散外力 $\mathbf{f}(\mathbf{x}) = F\,\boldsymbol\phi(\mathbf{x}/L)$（$\lVert\boldsymbol\phi\rVert_{L^2(\mathbb{T}_1^2)} = 1$）驱动的不可压缩 Navier–Stokes 方程。

（a）证明二维无散速度场在 $\mathbb{T}_L^2$ 上满足 $\lvert\nabla\omega\rvert^2 = \lvert\Delta\mathbf{v}\rvert^2$ 以及 $\int_{\mathbb{T}_L^2}(\operatorname{curl}\mathbf{f})\,\omega\,\mathrm{d}x = -\int_{\mathbb{T}_L^2}(\Delta\mathbf{f})\cdot\mathbf{v}\,\mathrm{d}x$；
（b）结合二维涡拟能平衡 $\nu\langle\lvert\nabla\omega\rvert^2\rangle = \langle(\operatorname{curl}\mathbf{f})\,\omega\rangle$、插值不等式 $\langle\lvert\nabla\mathbf{v}\rvert^2\rangle \le U\langle\lvert\Delta\mathbf{v}\rvert^2\rangle^{1/2}$ 与第 4.2 节的 Doering–Foias 外力上界，严格证明二维定常受迫流的无量纲能量耗散率满足（Alexakis–Doering，2006）

$$\frac{\varepsilon}{U^3/L} \le \frac{c_2^{1/2}}{\mathrm{Re}^{1/2}}\left(c_1 + \frac{c_2}{\mathrm{Re}}\right)^{1/2} \xrightarrow{\mathrm{Re}\to\infty} 0,$$

其中 $c_1 = \lVert\nabla\boldsymbol\phi\rVert_{L^\infty(\mathbb{T}_1^2)}$，$c_2 = \lVert\Delta\boldsymbol\phi\rVert_{L^2(\mathbb{T}_1^2)}$。

<details markdown="1">
<summary>点击显示答案</summary>

（a）记标量涡量 $\omega = \partial_1 v_2 - \partial_2 v_1$。利用无散条件 $\partial_1 v_1 + \partial_2 v_2 = 0$ 直接求导：

$$\partial_2\omega = \partial_2\partial_1 v_2 - \partial_2^2 v_1 = \partial_1(-\partial_1 v_1) - \partial_2^2 v_1 = -\Delta v_1,$$

$$-\partial_1\omega = -\partial_1^2 v_2 + \partial_1\partial_2 v_1 = -\partial_1^2 v_2 + \partial_2(-\partial_2 v_2) = -\Delta v_2.$$

两式平方相加即得逐点恒等式 $\lvert\nabla\omega\rvert^2 = (\partial_1\omega)^2 + (\partial_2\omega)^2 = (\Delta v_1)^2 + (\Delta v_2)^2 = \lvert\Delta\mathbf{v}\rvert^2$。完全同理，对无散外力 $\mathbf{f}$ 记 $g = \operatorname{curl}\mathbf{f} = \partial_1 f_2 - \partial_2 f_1$，有 $\partial_2 g = -\Delta f_1$ 且 $-\partial_1 g = -\Delta f_2$。在 $\mathbb{T}_L^2$ 上分部积分（无边界项）：

$$\int_{\mathbb{T}_L^2} g\,\omega\,\mathrm{d}x = \int_{\mathbb{T}_L^2} g\,(\partial_1 v_2 - \partial_2 v_1)\,\mathrm{d}x = \int_{\mathbb{T}_L^2}\big[-(\partial_1 g) v_2 + (\partial_2 g) v_1\big]\,\mathrm{d}x = -\int_{\mathbb{T}_L^2}(\Delta\mathbf{f})\cdot\mathbf{v}\,\mathrm{d}x.$$

（b）先对有限时间平均 $\langle\cdot\rangle_T$ 推导（最后沿同一时间子列 $T_n \to \infty$ 取极限；对固定 $\nu \gt 0$，Poincaré 不等式与 Gronwall 引理保证涡拟能 $Z(t)$ 对一切 $t \ge 0$ 一致有界，故时间导数项为 $O(T^{-1}) \to 0$）。用 $\omega$ 乘以二维涡量方程 $\partial_t\omega + (\mathbf{v}\cdot\nabla)\omega = \nu\Delta\omega + \operatorname{curl}\mathbf{f}$ 并取时空平均，代入（a）的第二个恒等式并用 Cauchy–Schwarz 不等式：

$$\nu\langle\lvert\nabla\omega\rvert^2\rangle = \langle(\operatorname{curl}\mathbf{f})\,\omega\rangle = -\langle(\Delta\mathbf{f})\cdot\mathbf{v}\rangle \le \frac{F\,\lVert\Delta\boldsymbol\phi\rVert_{L^2(\mathbb{T}_1^2)}}{L^2}\,U = \frac{c_2 F U}{L^2}.$$

另一方面，对 $\langle\lvert\nabla\mathbf{v}\rvert^2\rangle = -\langle\mathbf{v}\cdot\Delta\mathbf{v}\rangle$ 应用 Cauchy–Schwarz 并代入 $\lvert\Delta\mathbf{v}\rvert = \lvert\nabla\omega\rvert$，得 $\langle\lvert\nabla\mathbf{v}\rvert^2\rangle \le U\,\langle\lvert\nabla\omega\rvert^2\rangle^{1/2}$。两边乘以 $\nu$ 并代入上式：

$$\varepsilon = \nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle \le \nu^{1/2}\,U\,\big(\nu\langle\lvert\nabla\omega\rvert^2\rangle\big)^{1/2} \le \frac{\nu^{1/2} c_2^{1/2} U^{3/2} F^{1/2}}{L}.$$

注意到第 4.2 节第 3 步的外力幅值上界在二维 $\mathbb{T}_L^2$ 上原封不动成立：$F \le \frac{U^2}{L}\left(c_1 + \frac{c_2}{\mathrm{Re}}\right)$。将其代入上式并除以 $U^3/L$（利用 $\mathrm{Re} = UL/\nu$），立刻得到

$$\frac{\varepsilon}{U^3/L} \le \left(\frac{\nu}{UL}\right)^{1/2} c_2^{1/2}\left(c_1 + \frac{c_2}{\mathrm{Re}}\right)^{1/2} = \frac{c_2^{1/2}}{\mathrm{Re}^{1/2}}\left(c_1 + \frac{c_2}{\mathrm{Re}}\right)^{1/2} = O(\mathrm{Re}^{-1/2}) \xrightarrow{\mathrm{Re}\to\infty} 0.$$

这就以完全严格的方式证明了：在二维（以及三维周期盒中的二维不变子空间）中，哪怕加上定常光滑外力，湍流第零定律 $\varepsilon/(U^3/L) \ge c \gt 0$ 依然**必然失效**！

</details>

---

## 参考

- U. Frisch, *Turbulence: The Legacy of A. N. Kolmogorov*（Cambridge University Press, 1995）, Ch. 5–8（Richardson 级串、K41 标度律、Kolmogorov $4/5$ 律、阵发性与多重分形、二维双级串与 Fjørtoft 定理）
- C. R. Doering & C. Foias, "Energy dissipation in body-forced turbulence", *Journal of Fluid Mechanics* **467** (2002), 289–306（无条件耗散率上界定理）；A. Alexakis & C. R. Doering, *Physics of Fluids* **18** (2006), 085106（二维定常受迫流的 $O(\mathrm{Re}^{-1/2})$ 上界）
- P. Constantin, W. E & E. S. Titi, "Onsager's conjecture on the energy conservation for solutions of Euler's equation", *Communications in Mathematical Physics* **165** (1994), 207–209（$C^\alpha$ 与 Besov 空间磨光交换子证明）
- P. Isett, "A proof of Onsager's conjecture", *Annals of Mathematics* **188** (2018), 871–963；T. Buckmaster, C. De Lellis, L. Székelyhidi Jr. & V. Vicol, "Onsager's conjecture for admissible weak solutions", *Communications on Pure and Applied Mathematics* **72** (2019), 229–274（凸积分与耗散弱解构造）
- T. Kato, "Remarks on zero viscosity limit for nonstationary Navier–Stokes flows with boundary", *Seminar on Nonlinear PDE*（MSRI, 1984）, 85–98（壁面边界层耗散判据）
- J. C. Baez, *Post-Millennium Problems*（2026）, Problem 5: "The Zeroth Law of Turbulence"（立方体无滑移 Stokes 特征基高斯随机抽样与通有正则性–反常耗散联合猜想）
