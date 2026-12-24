# 光子气体与黑体辐射：Planck 定律、辐射热力学与宇宙微波背景

> 路线图位置：第 2 部分（统计力学基础）· 第 13 章
> 前置知识：[第 12 章](12-quantum-statistics.md)（Bose–Einstein 分布与量子理想气体）、[量子力学书第 1 篇](../../quantum-mechanics/docs/01-old-quantum-theory.md)（Planck 量子假说与旧量子论前史）、[电动力学第 8 章](../../electrodynamics/docs/08-electromagnetic-waves.md)（真空电磁波的横向双偏振与线性色散 $\omega = ck$）。
> 学习目标：理解空腔电磁场作为无相互作用、粒子数不守恒的无质量玻色子气体为何严格满足 $\mu = 0$；掌握三维周期腔体的模式计数与双偏振态密度 $g(\omega) = V\omega^2/(\pi^2 c^3)$，直接导出 Planck 黑体辐射公式；熟练分析低频 Rayleigh–Jeans 极限、高频 Wien 极限、Wien 位移定律以及 Stefan–Boltzmann 定律（含小孔辐射几何因子 $c/4$）；系统推导光子气体的自由能、辐射压、熵、光子数密度与绝热膨胀律 $VT^3 = \mathrm{const}$；理解宇宙微波背景（CMB）在宇宙膨胀中保持黑体谱形不变的统计机制，并看清光子气体与固体声子 Debye 模型的数学同构。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$），本章同时显式保留真空光速 $c$。

## 1. 一句话总结

**黑体辐射不是电磁场的某种神秘新法则，而是把空腔电磁波的每个简正模视为量子谐振子——等价于一团无质量、双偏振、粒子数不守恒（因而化学势严格为 $\mu = 0$）的理想玻色子气体——所必然得到的平衡统计结果：三维线性色散态密度 $g(\omega) \propto \omega^2$ 乘以零化学势的 Bose–Einstein 占据数，一举给出 Planck 谱、化解经典均分的紫外灾难、锁死辐射热力学 $P = u/3$ 与 $u \propto T^4$，并使宇宙大爆炸遗留的光子在绝热红移 $T \propto 1/a$ 下历经百亿年仍保持近乎完美的黑体谱形。**

## 2. 空腔电磁场与光子气体：为何化学势严格为零

### 2.1 空腔热辐射与普适性

考虑一个内部抽成真空、器壁维持在恒定温度 $T$ 的封闭空腔。热运动中的器壁带电粒子不断发射电磁波，同时吸收腔内的电磁波；当发射与吸收达到细平衡时，腔内电磁场便处于温度为 $T$ 的热平衡态，称为**黑体辐射**（blackbody radiation）。

早在量子力学诞生之前，Kirchhoff（1859）就仅凭热力学第二定律证明了一条惊人的普适性定理：处于热平衡的空腔辐射，其单位体积、单位频率间隔内的能量密度 $u(\omega, T)$ **只依赖于频率 $\omega$ 与温度 $T$**，而与空腔的形状、体积（热力学极限下）以及器壁的材料化学性质完全无关。若有两只同温但材料不同的空腔产生不同的谱能量密度，用只透某频率 $\omega$ 的滤光片将二者连通，便会有净能量自发从高密度腔流向低密度腔，从而在不做功的情况下制造温差，违背热力学第二定律。

这一普适性意味着：为了计算 $u(\omega, T)$，我们可以任选最简单的几何形状（如边长为 $L$ 的立方体腔）和最简单的器壁作用——器壁只需充当能自由收发电磁辐射的热库，而不必在平衡分布中留下任何材料参数。

### 2.2 光子气体图像与 $\mu = 0$ 的双重证明

按量子电动力学（亦即把电磁场的每一简正模作为一维量子谐振子处理），体积 $V$ 内的自由电磁场由波矢 $\mathbf{k}$ 与偏振指标 $\lambda \in \{1, 2\}$ 标定的独立模式构成。模式 $(\mathbf{k}, \lambda)$ 的角频率由真空色散关系 $\omega_{\mathbf{k}} = c\lvert\mathbf{k}\rvert$ 给定，其能量本征值为

$$E_{n_{\mathbf{k},\lambda}} = \hbar\omega_{\mathbf{k}}\!\left(n_{\mathbf{k},\lambda} + \frac{1}{2}\right), \qquad n_{\mathbf{k},\lambda} = 0, 1, 2, \dots$$

把激发数 $n_{\mathbf{k},\lambda}$ 读作处于单粒子态 $(\mathbf{k}, \lambda)$ 的**光子数**，腔内电磁场便严格等价于一团无相互作用、无静止质量（$\varepsilon = \hbar\omega = pc$）、自旋为 $1$（仅有两个横向偏振态）的理想玻色子气体。

与普通分子或原子气体不同，**光子数 $N = \sum_{\mathbf{k},\lambda} n_{\mathbf{k},\lambda}$ 并不守恒**：器壁原子随时可以吸收一个光子跃迁到激发态，或把一个高频光子吸收后再发射两个低频光子。在给定温度 $T$ 与体积 $V$ 的热平衡态下，系统会自发调节光子总数 $N$ 使 Helmholtz 自由能 $F(T, V, N)$ 取极小值：

$$\left(\frac{\partial F}{\partial N}\right)_{T,V} = 0 \implies \boxed{\mu = 0}.$$

这一结论也可以不依赖热力学极值论证，直接从单模正则配分函数导出。暂且略去与温度无关的真空零点能 $\frac{1}{2}\hbar\omega_{\mathbf{k}}$（它对各模求和给出不随 $T$ 变化的真空能平移；在宏观固定体积下不贡献热辐射，但随极板间距变化可导致 Casimir 效应），由于各模式互不耦合且每个模式的激发数 $n_{\mathbf{k},\lambda}$ 可独立取遍所有非负整数，整个空腔电磁场的正则配分函数直接因子化为各单模配分函数之积：

$$Z(T, V) = \prod_{\mathbf{k},\lambda} Z_{\mathbf{k},\lambda}, \qquad Z_{\mathbf{k},\lambda} = \sum_{n=0}^{\infty} e^{-\beta\hbar\omega_{\mathbf{k}} n} = \frac{1}{1 - e^{-\beta\hbar\omega_{\mathbf{k}}}}.$$

由此立刻算出模式 $(\mathbf{k}, \lambda)$ 的平均光子占据数：

$$\langle n_{\mathbf{k},\lambda} \rangle = -\frac{1}{\hbar\omega_{\mathbf{k}}}\frac{\partial \ln Z_{\mathbf{k},\lambda}}{\partial \beta} = \frac{1}{e^{\beta\hbar\omega_{\mathbf{k}}} - 1}.$$

这正是[第 12 章](12-quantum-statistics.md)的 Bose–Einstein 分布 $\langle n\rangle = [e^{\beta(\varepsilon - \mu)} - 1]^{-1}$ 取 $\mu = 0$ 的特例。由此可见：**对光子气体而言，正则系综（不施加 $\sum n_{\mathbf{k},\lambda} = N$ 约束）与取 $\mu = 0$ 的巨正则系综在数学上完全同一**，因为模式本征态的求和本来就不限制总激发数。

## 3. 三维腔体态密度与 Planck 黑体辐射公式

### 3.1 周期边界条件与双偏振态密度

取边长为 $L$、体积 $V = L^3$ 的立方体空腔，对电磁场施加周期性边界条件（Born–von Kármán 边界条件），允许的波矢满足

$$\mathbf{k} = \frac{2\pi}{L}(n_x, n_y, n_z), \qquad n_x, n_y, n_z \in \mathbb{Z}.$$

在 $\mathbf{k}$ 空间中，每个允许的波矢点占据体积元 $(2\pi/L)^3 = (2\pi)^3/V$。在热力学极限（腔体线度远大于典型热波长，$L \gg \hbar c/(k_B T)$）下，离散求和可平滑替换为积分：

$$\sum_{\mathbf{k},\lambda} (\cdots) \longrightarrow 2 \cdot \frac{V}{(2\pi)^3}\int \mathrm{d}^3\mathbf{k}\,(\cdots),$$

其中因子 $2$ 来自真空电磁波的两个独立横向偏振方向（见[电动力学第 8 章](../../electrodynamics/docs/08-electromagnetic-waves.md)；无质量自旋 $1$ 场不存在纵向偏振）。若改用理想导体壁的驻波边界条件（$k_i = \pi m_i / L$，$m_i \in \mathbb{Z}_{+}$），波矢网格间距减半而只取第一卦限 $1/8$ 球壳，相乘后 $(1/8) \cdot 2^3 = 1$，所得态密度在热力学极限下分毫不差。

波数落在球壳 $[k, k + \mathrm{d}k]$ 内的电磁模式数为

$$g(k)\,\mathrm{d}k = 2 \cdot \frac{V}{(2\pi)^3} \cdot 4\pi k^2\,\mathrm{d}k = \frac{V k^2}{\pi^2}\,\mathrm{d}k.$$

代入线性色散关系 $\omega = ck$（$\mathrm{d}k = \mathrm{d}\omega / c$），即得空腔电磁场的角频率**态密度**（density of states）：

$$\boxed{g(\omega) = \frac{V\omega^2}{\pi^2 c^3}}.$$

### 3.2 Planck 黑体辐射能量密度公式

空腔在角频率区间 $[\omega, \omega + \mathrm{d}\omega]$ 内所含的总热辐射能量为模式数 $g(\omega)\,\mathrm{d}\omega$、单模平均光子数 $\langle n(\omega)\rangle$ 与单光子能量 $\hbar\omega$ 三者之积。除以体积 $V$，立得 **Planck 黑体辐射能量密度公式**：

$$\boxed{u(\omega, T) = \frac{1}{V} g(\omega)\,\hbar\omega\,\langle n(\omega)\rangle = \frac{\hbar\omega^3}{\pi^2 c^3}\frac{1}{e^{\hbar\omega/(k_B T)} - 1}}.$$

在光谱学与天文观测中，也常以线频率 $\nu = \omega/(2\pi)$ 或真空波长 $\lambda = 2\pi c/\omega$ 作为自变量。注意 $u(\omega, T)$ 是**密度**而非标量函数，变量代换必须保留 Jacobian 因子 $u(\omega, T)\,\mathrm{d}\omega = u_\nu(\nu, T)\,\mathrm{d}\nu = u_\lambda(\lambda, T)\,\lvert\mathrm{d}\lambda\rvert$：

$$u_\nu(\nu, T) = \frac{8\pi h\nu^3}{c^3}\frac{1}{e^{h\nu/(k_B T)} - 1}, \qquad u_\lambda(\lambda, T) = \frac{8\pi hc}{\lambda^5}\frac{1}{e^{hc/(\lambda k_B T)} - 1}.$$

后一式分母出现 $\lambda^5$（来自 $\omega^3 \propto \lambda^{-3}$ 乘以 $\lvert\mathrm{d}\omega/\mathrm{d}\lambda\rvert = 2\pi c/\lambda^2$），这一雅可比因子将直接导致频率谱峰值与波长谱峰值并不对应同一频率的光子（见第 4.2 节与自检问题 3）。

## 4. 两大极限、Wien 位移定律与 Stefan–Boltzmann 定律

引入无量纲频率变量 $x \equiv \frac{\hbar\omega}{k_B T}$，Planck 谱清楚地呈现出两个物理图像截然相反的渐近区，以及两条刻画全局特征的经典定律。

### 4.1 低频 Rayleigh–Jeans 极限与高频 Wien 极限

1. **低频极限（$x \ll 1$，即 $\hbar\omega \ll k_B T$）**：展开 $e^x - 1 = x + \frac{1}{2}x^2 + \cdots \simeq x$，得 **Rayleigh–Jeans 公式**：

   $$u(\omega, T) \simeq \frac{\hbar\omega^3}{\pi^2 c^3}\frac{k_B T}{\hbar\omega} = \frac{\omega^2}{\pi^2 c^3}\,k_B T.$$

   普朗克常数 $\hbar$ 在此处完全消去！物理含义极为透明：当量子能级间距远小于热能 $k_B T$ 时，每个电磁简正模的激发数 $\langle n\rangle \simeq k_B T/(\hbar\omega) \gg 1$，退化为经典谐振子；由经典能量均分定理，每个模式分得 $\frac{1}{2}k_B T$ 电场能与 $\frac{1}{2}k_B T$ 磁场能，合计 $k_B T$。然而若将此经典公式外推至全频段，三维态密度 $g(\omega) \propto \omega^2$ 无上限增长，总能量密度积分 $\int_0^\infty u_{\mathrm{RJ}}(\omega, T)\,\mathrm{d}\omega \to \infty$ 发散——这就是 19 世纪末的**紫外灾难**（ultraviolet catastrophe）。

2. **高频极限（$x \gg 1$，即 $\hbar\omega \gg k_B T$）**：此时 $e^x - 1 \simeq e^x$，得 **Wien 分布**：

   $$u(\omega, T) \simeq \frac{\hbar\omega^3}{\pi^2 c^3}\,e^{-\hbar\omega/(k_B T)}.$$

   量子化在这里起到了决定性的“冻结”作用：要激发哪怕一个频率 $\omega \gg k_B T/\hbar$ 的高频光子，热库一次涨落需支付远超 $k_B T$ 的能量代价，概率按 $e^{-\hbar\omega/(k_B T)}$ 指数压低，从而彻底截断紫外发散。同时，因平均占据数 $\langle n\rangle \simeq e^{-\beta\hbar\omega} \ll 1$，多光子占据同一模式的几率可忽略，玻色全同效应隐退，回归经典的 Boltzmann 指数衰减。

| 频段区域 | 条件 | 谱能量密度 $u(\omega, T)$ | 单模平均能量 | 物理主导机制 |
| --- | --- | --- | --- | --- |
| Rayleigh–Jeans 极限 | $\hbar\omega \ll k_B T$ | $\dfrac{\omega^2}{\pi^2 c^3} k_B T$ | $k_B T$ | 经典能量均分、多光子相干波 |
| 完整 Planck 谱 | 任意 $\omega$ | $\dfrac{\hbar\omega^3}{\pi^2 c^3}\dfrac{1}{e^{\hbar\omega/(k_B T)} - 1}$ | $\dfrac{\hbar\omega}{e^{\hbar\omega/(k_B T)} - 1}$ | 量子玻色统计（$\mu = 0$） |
| Wien 极限 | $\hbar\omega \gg k_B T$ | $\dfrac{\hbar\omega^3}{\pi^2 c^3} e^{-\hbar\omega/(k_B T)}$ | $\hbar\omega e^{-\hbar\omega/(k_B T)}$ | 量子能级冻结、稀疏单光子 |

### 4.2 Wien 位移定律

Planck 谱在低频按 $\omega^2$ 上升、在高频按 $\omega^3 e^{-\beta\hbar\omega}$ 衰减，必在中间某峰值频率 $\omega_{\max}$ 处取极大值。将 $u(\omega, T)$ 改写为

$$u(\omega, T) = \frac{(k_B T)^3}{\pi^2 \hbar^2 c^3}\,f(x), \qquad f(x) \equiv \frac{x^3}{e^x - 1}.$$

令 $f'(x) = 0$：

$$f'(x) = \frac{3x^2(e^x - 1) - x^3 e^x}{(e^x - 1)^2} = 0 \implies \frac{x e^x}{e^x - 1} = 3 \iff (3 - x)e^x = 3.$$

这一超越方程的唯一正根可用数值迭代求得 $x_{\max} \approx 2.82144$。由此得到角频率表象下的 **Wien 位移定律**：

$$\boxed{\hbar\omega_{\max} \approx 2.821\,k_B T \implies \frac{\omega_{\max}}{T} \approx 3.694 \times 10^{11}\,\mathrm{rad\cdot s^{-1}\cdot K^{-1}}}.$$

若改对波长密度 $u_\lambda(\lambda, T) \propto x^5/(e^x - 1)$ 求极大，则极值条件变为 $x_\lambda e^{x_\lambda}/(e^{x_\lambda} - 1) = 5$，数值解为 $x_\lambda \approx 4.96511$，从而给出更为人熟知的波长形式：

$$\lambda_{\max} T = \frac{hc}{x_\lambda k_B} \approx 2.898 \times 10^{-3}\,\mathrm{m\cdot K}.$$

温度越高，黑体谱峰向高频、短波移动：室温物体（$T \approx 300\,\mathrm{K}$）辐射峰值在 $\lambda_{\max} \approx 10\,\mu\mathrm{m}$ 的中红外波段；太阳表面（$T \approx 5770\,\mathrm{K}$）峰值落在 $\lambda_{\max} \approx 502\,\mathrm{nm}$ 的可见绿光区；大质量 O 型星（$T \sim 3 \times 10^4\,\mathrm{K}$）则呈耀眼蓝白色。

### 4.3 Stefan–Boltzmann 定律与小孔辐射通量

对 $u(\omega, T)$ 在全频段积分，求得腔内总辐射能量密度 $u(T) = U/V$：

$$u(T) = \int_0^\infty u(\omega, T)\,\mathrm{d}\omega = \frac{(k_B T)^4}{\pi^2 \hbar^3 c^3}\int_0^\infty \frac{x^3\,\mathrm{d}x}{e^x - 1}.$$

这一无量纲 Bose 积分可严格求值。在 $x \gt 0$ 时利用等比级数 $\frac{1}{e^x - 1} = \sum_{m=1}^\infty e^{-mx}$ 并逐项积分：

$$\int_0^\infty \frac{x^3\,\mathrm{d}x}{e^x - 1} = \sum_{m=1}^\infty \int_0^\infty x^3 e^{-mx}\,\mathrm{d}x = \sum_{m=1}^\infty \frac{1}{m^4}\int_0^\infty y^3 e^{-y}\,\mathrm{d}y = \Gamma(4)\,\zeta(4) = 6 \cdot \frac{\pi^4}{90} = \frac{\pi^4}{15},$$

其中用到了 Gamma 函数 $\Gamma(4) = 3! = 6$ 与 Riemann zeta 函数值 $\zeta(4) = \sum_{m=1}^\infty m^{-4} = \pi^4/90$。代入上式即得辐射能量密度的 $T^4$ 律：

$$\boxed{u(T) = a T^4, \qquad a \equiv \frac{\pi^2 k_B^4}{15 \hbar^3 c^3} \approx 7.5657 \times 10^{-16}\,\mathrm{J\cdot m^{-3}\cdot K^{-4}}}.$$

实验上直接测量的往往不是封闭腔内的 $u(T)$，而是腔壁开一个小孔（或理想黑体表面）向外辐射的**辐射出射度**（单位面积、单位时间辐射出的总能量）$j(T)$。由于腔内辐射各向同性，沿单位立体角 $\mathrm{d}\Omega = \sin\theta\,\mathrm{d}\theta\,\mathrm{d}\phi$ 方向传播的光子所携带的能量密度为 $\frac{u}{4\pi}\mathrm{d}\Omega$。在时间 $\mathrm{d}t$ 内，只有方向处于向外半球（极角 $0 \le \theta \le \pi/2$）且距小孔 $\mathrm{d}A$ 在斜柱体体积 $c\,\mathrm{d}t\cos\theta\,\mathrm{d}A$ 内的光子能够穿出小孔。对向外半球积分，得几何因子 $c/4$：

$$j(T) = \int_0^{2\pi}\mathrm{d}\phi \int_0^{\pi/2}\sin\theta\,\mathrm{d}\theta \left(\frac{u}{4\pi}\right) c\cos\theta = \frac{c u}{2}\int_0^{\pi/2}\sin\theta\cos\theta\,\mathrm{d}\theta = \frac{c}{4}\,u(T).$$

从而严格推出 **Stefan–Boltzmann 定律**，并将实验常数 $\sigma$ 还原为基本物理常数的组合：

$$\boxed{j(T) = \sigma T^4, \qquad \sigma \equiv \frac{a c}{4} = \frac{\pi^2 k_B^4}{60 \hbar^3 c^2} \approx 5.6704 \times 10^{-8}\,\mathrm{W\cdot m^{-2}\cdot K^{-4}}}.$$

## 5. 光子气体的完整热力学

从第 2 节的配分函数出发，光子气体的全部热力学性质只需一次分部积分便可倾囊而出。

### 5.1 Helmholtz 自由能、辐射压与熵

因为 $\mu = 0$，光子气体的 Helmholtz 自由能 $F(T, V)$ 与巨势 $\Phi_G(T, V, \mu=0)$ 相等：

$$F(T, V) = -k_B T \ln Z(T, V) = k_B T \sum_{\mathbf{k},\lambda} \ln\!\left(1 - e^{-\beta\hbar\omega_{\mathbf{k}}}\right) = \frac{V k_B T}{\pi^2 c^3}\int_0^\infty \omega^2 \ln\!\left(1 - e^{-\beta\hbar\omega}\right)\mathrm{d}\omega.$$

令 $\mathrm{d}v = \omega^2\,\mathrm{d}\omega$（$v = \omega^3/3$）作分部积分。下限 $\omega \to 0$ 时 $\omega^3\ln(\beta\hbar\omega) \to 0$，上限 $\omega \to \infty$ 时 $-\omega^3 e^{-\beta\hbar\omega} \to 0$，边界项严格为零：

$$F(T, V) = -\frac{V k_B T}{3\pi^2 c^3}\int_0^\infty \omega^3 \frac{\beta\hbar e^{-\beta\hbar\omega}}{1 - e^{-\beta\hbar\omega}}\,\mathrm{d}\omega = -\frac{V}{3}\int_0^\infty \frac{\hbar\omega^3}{\pi^2 c^3}\frac{\mathrm{d}\omega}{e^{\beta\hbar\omega} - 1} = -\frac{1}{3} U(T, V).$$

代入 $U(T, V) = a V T^4$，得到光子气体最核心的热力学势：

$$\boxed{F(T, V) = -\frac{1}{3} a V T^4}.$$

对 $F(T, V)$ 求偏导，立即读出辐射压、熵与热容：

1. **辐射压（状态方程）**：

   $$\boxed{P = -\left(\frac{\partial F}{\partial V}\right)_T = \frac{1}{3} a T^4 = \frac{1}{3} u}.$$

   这与电动力学中各向同性电磁场的 Maxwell 应力张量以及极端相对论气体运动论给出的 $P = \frac{1}{3} n\langle p v\rangle = \frac{1}{3} u$ 完全一致（对比非相对论经典理想气体 $\varepsilon = p^2/(2m)$ 的 $P = \frac{2}{3} u$）。进一步检验 Gibbs 自由能：$G = F + PV = -\frac{1}{3}aVT^4 + \frac{1}{3}aVT^4 = 0$，恰好与欧拉关系 $G = \mu N$ 及 $\mu = 0$ 自洽！

2. **熵与热力学第三定律**：

   $$\boxed{S = -\left(\frac{\partial F}{\partial T}\right)_V = \frac{4}{3} a V T^3}.$$

   检验 Legendre 变换：$U = F + TS = (-\frac{1}{3} + \frac{4}{3})aVT^4 = aVT^4$，丝毫不差。当 $T \to 0$ 时 $S \propto T^3 \to 0$，自然满足热力学第三定律。

3. **热容**：定容热容为 $C_V = \left(\frac{\partial U}{\partial T}\right)_V = 4aVT^3 = 3S$。值得玩味的是定压热容 $C_P \to \infty$——因为辐射压 $P = \frac{1}{3}aT^4$ 只是温度的单值函数，维持压强不变就等价于维持温度不变；此时向空腔加热不会提高温度，而全部用于推动活塞膨胀体积并制造更多光子，这与气液两相共存区的等温等压相变完全类似。

### 5.2 光子数密度与单光子熵

虽然光子数不守恒，热平衡态下腔内仍有确定的平均总光子数 $N(T, V)$：

$$N = \int_0^\infty \frac{g(\omega)\,\mathrm{d}\omega}{e^{\beta\hbar\omega} - 1} = \frac{V}{\pi^2}\left(\frac{k_B T}{\hbar c}\right)^3 \int_0^\infty \frac{x^2\,\mathrm{d}x}{e^x - 1}.$$

同样展开等比级数求积分：$\int_0^\infty \frac{x^2\,\mathrm{d}x}{e^x - 1} = \Gamma(3)\,\zeta(3) = 2\zeta(3)$，其中 Apéry 常数 $\zeta(3) = \sum_{m=1}^\infty m^{-3} \approx 1.20206$。由此得到光子数密度：

$$\boxed{n = \frac{N}{V} = \frac{2\zeta(3)}{\pi^2}\left(\frac{k_B T}{\hbar c}\right)^3 \approx 0.2436\left(\frac{k_B T}{\hbar c}\right)^3 \propto T^3}.$$

将总能量 $U$ 和总熵 $S$ 分别除以总光子数 $N$，所有维度与温度因子全部抵消，只留下纯数字：

$$\frac{U}{N} = \frac{\pi^4}{30\zeta(3)}\,k_B T \approx 2.701\,k_B T, \qquad \frac{S}{N} = \frac{2\pi^4}{45\zeta(3)}\,k_B \approx 3.602\,k_B.$$

**黑体辐射中每个光子平均携带的熵是一个与温度、体积完全无关的普适常数 $3.602\,k_B$**。这使光子数成为宇宙学中极佳的“熵计数器”：在以辐射为主导或光子自由膨胀的宇宙中，共动体积内的总熵正比于总光子数。

### 5.3 准静态绝热膨胀规律

对于绝热壁（或全反射镜面壁）包裹的光子气体，准静态绝热过程保持总熵 $S = \frac{4}{3} a V T^3$ 守恒。结合 $P = \frac{1}{3} a T^4$，立即得出绝热过程方程：

$$\boxed{V T^3 = \mathrm{const}, \qquad P V^{4/3} = \mathrm{const}}.$$

光子气体的有效绝热指数为 $\gamma = 4/3$（与极端相对论单原子气体相同）。更耐人寻味的是：因为 $N \propto V T^3$，**在准静态绝热膨胀中，即使光子数没有基本守恒律，总光子数 $N$ 也自动保持不变**！微观上极易理解：当镜面腔壁缓慢向外扩张使线度 $L \propto V^{1/3}$ 增大时，腔内驻波波长按 $\lambda \propto L$ 拉长，每个模式的频率按 $\omega \propto V^{-1/3}$ 同步红移；根据量子绝热定理，模式占据数 $n_{\mathbf{k},\lambda}$ 不变，而新温度 $T \propto V^{-1/3}$ 使比值 $\hbar\omega/(k_B T)$ 严格不变——于是既无需与器壁交换光子，辐射分布又能自动保持为较低温度下的完美黑体谱。

## 6. 宇宙微波背景（CMB）与声子的数学同构

### 6.1 宇宙膨胀为何保持黑体谱形不变

大爆炸宇宙学最辉煌的观测支柱是**宇宙微波背景**（Cosmic Microwave Background, CMB）。在宇宙诞生后约 38 万年之前，温度高于 $T_{\mathrm{dec}} \approx 3000\,\mathrm{K}$，电子、质子与光子构成强烈耦合的电离等离子体，光子通过 Thomson 散射不断与物质热化，处于极高精度的黑体平衡态。当宇宙冷却至约 $3000\,\mathrm{K}$（红移 $z \approx 1100$）时，电子与质子结合成中性氢（复合时期），光子平均自由程陡增至超过宇宙视界，从此与物质**退耦**并在膨胀的时空中自由穿行至今。

一个自然的问题随之而来：退耦之后光子之间几乎不再相互作用（也不再接触热库），为什么今天观测到的 CMB 依然是精确到 $5 \times 10^{-5}$ 量级的完美 Planck 黑体谱？

为避免与前文的辐射常数 $a$ 混淆，本节用 $a(t)$ 记宇宙尺度因子。在空间膨胀过程中，自由传播的光子经受宇宙学红移，其波长随尺度因子同比拉长，因而频率按

$$\omega(t_2) = \omega(t_1)\,\frac{a(t_1)}{a(t_2)}$$

下降；同时，随宇宙一起膨胀的一个**共动体积**按 $V(t_2) = V(t_1)\left[\frac{a(t_2)}{a(t_1)}\right]^3$ 增大。由于退耦后没有净光子产生或湮灭，落在该共动体积、且频率处于对应红移区间内的光子数严格守恒。检视 $t_1$ 时刻的相空间光子数微分：

$$\mathrm{d}N = V(t_1)\,\frac{\omega_1^2\,\mathrm{d}\omega_1}{\pi^2 c^3}\,\frac{1}{e^{\hbar\omega_1/(k_B T_1)} - 1}.$$

将 $\omega_1 = \omega_2 \frac{a_2}{a_1}$、$\mathrm{d}\omega_1 = \mathrm{d}\omega_2 \frac{a_2}{a_1}$ 与 $V_1 = V_2\left(\frac{a_1}{a_2}\right)^3$ 代入，前置因子中的尺度因子恰好全部抵消：

$$V_1\,\omega_1^2\,\mathrm{d}\omega_1 = V_2\left(\frac{a_1}{a_2}\right)^3 \cdot \omega_2^2\left(\frac{a_2}{a_1}\right)^2 \cdot \mathrm{d}\omega_2\left(\frac{a_2}{a_1}\right) = V_2\,\omega_2^2\,\mathrm{d}\omega_2.$$

指数项中的 $\frac{\hbar\omega_1}{k_B T_1}$ 同步化为 $\frac{\hbar\omega_2}{k_B T_2}$，只要定义新的有效温度

$$\boxed{T(t) = T(t_1)\,\frac{a(t_1)}{a(t)} \propto \frac{1}{a(t)}}.$$

因此，**即使彻底失去热接触，宇宙学红移与体积膨胀的精确抵消仍将 Planck 分布严格映射为一个温度更低的 Planck 分布**——这正是第 5.3 节绝热律 $VT^3 = \mathrm{const}$ 在宇宙尺度上的自由传播实现。

代入 COBE/FIRAS 卫星测得的今日 CMB 温度 $T_0 \approx 2.725\,\mathrm{K}$，利用第 4–5 节的公式即可算出我们身处的宇宙背景辐射的各项实测数字：

- **光子数密度**：$\frac{k_B T_0}{\hbar c} \approx 1190\,\mathrm{m}^{-1}$，代入 $n_\gamma = \frac{2\zeta(3)}{\pi^2}\left(\frac{k_B T_0}{\hbar c}\right)^3$，得
  $$n_\gamma \approx 4.11 \times 10^8\,\mathrm{m}^{-3} \approx 411\,\mathrm{cm}^{-3}.$$
  此时此刻，你身边每立方厘米空间里都充盈着约 411 个来自宇宙 38 万岁时的遗迹光子（其数密度比宇宙平均重子数密度高出约 $1.6 \times 10^9$ 倍）。
- **能量密度与谱峰**：$u_0 = a T_0^4 \approx 4.17 \times 10^{-14}\,\mathrm{J\cdot m^{-3}} \approx 0.260\,\mathrm{eV\cdot cm}^{-3}$；波长峰值 $\lambda_{\max} = \frac{2.898 \times 10^{-3}}{2.725}\,\mathrm{m} \approx 1.06\,\mathrm{mm}$，频率峰值 $\nu_{\max} = \frac{2.821\,k_B T_0}{2\pi\hbar} \approx 160\,\mathrm{GHz}$，正好落在微波波段。

### 6.2 固体声子 Debye 模型的数学同构

最后顺带指出一条跨越量子场论与凝聚态物理的优美同构：三维晶体中的长波声学晶格振动量子化后形成的**声子**（phonon），同样是粒子数不守恒（$\mu = 0$）、满足线性色散 $\omega = v_s k$ 的无质量玻色准粒子，只需把真空光速 $c$ 换成声速 $v_s$、把电磁波的 2 个横向偏振换成晶格振动的 3 支声学模（2 横 1 纵），并因原子总数有限引入高频 Debye 截断 $\omega_D$，光子气体的整套计算便原封不动地迁移为固体的 Debye 模型——其在低温 $T \ll \Theta_D$ 下截断趋于无穷、给出声子比热 $C_V \propto T^3$，正是光子气体 $C_V = 4aVT^3$ 在晶体中的孪生兄弟（完整推导见[凝聚态书第 2 章](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)）。

## 小结

本章完整展示了量子统计的第一个历史性胜利——零化学势无质量玻色气体（光子气体）的精确解，全章逻辑链条凝练如下：

- **微观起点**：粒子数不守恒 $\Rightarrow \mu = 0$；三维周期腔体双偏振态密度 $g(\omega) = \frac{V\omega^2}{\pi^2 c^3}$ 与 Bose–Einstein 占据数相乘得 Planck 公式 $u(\omega, T) = \frac{\hbar\omega^3}{\pi^2 c^3}\frac{1}{e^{\hbar\omega/(k_B T)} - 1}$。
- **标度与定律**：低频回归经典均分 Rayleigh–Jeans 律，高频按 Wien 指数冻结从而消除紫外灾难；无量纲极大给出 Wien 位移律 $\hbar\omega_{\max} \approx 2.821\,k_B T$；积分 $\int_0^\infty \frac{x^3\,\mathrm{d}x}{e^x - 1} = \frac{\pi^4}{15}$ 与小孔几何因子 $c/4$ 共同给出 Stefan–Boltzmann 定律 $u = a T^4$、$j = \sigma T^4$。
- **热力学全貌**：$F = -\frac{1}{3}aVT^4$、$P = \frac{1}{3}u$、$S = \frac{4}{3}aVT^3$、$n \propto T^3$、单光子熵 $S/N \approx 3.602\,k_B$、绝热膨胀 $VT^3 = \mathrm{const}$；宇宙膨胀下该绝热律表现为 CMB 温度按 $T \propto 1/a(t)$ 红移且严格保形。
- **下游接口**：下一章（第 14 章 Bose–Einstein 凝聚）将讨论**有静止质量且粒子数守恒**的玻色子气体——当 $\mu$ 不能随意取零、而是在低温被压迫到 $\mu \to 0^{-}$ 时，多出来的粒子无法像光子那样消失在器壁里，只能集体涌入基态，引爆宏观量子相变；另一方面，本章的零化学势玻色场统计在[凝聚态书第 2 章](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)用于声子热容，在广义相对论与宇宙学中则直接构成了辐射主导期宇宙演化的状态方程 $w = P/u = 1/3$。

## 自检问题

**1.** 已知地球公转轨道处垂直于阳光的太阳辐射通量（太阳常数）为 $S_\odot \approx 1.36 \times 10^3\,\mathrm{W\cdot m^{-2}}$，太阳半径 $R_\odot \approx 6.96 \times 10^8\,\mathrm{m}$，日地平均距离 $d \approx 1.50 \times 10^{11}\,\mathrm{m}$。将太阳与地球均近似视为理想黑体（设地球对太阳光的平均反照率为 $\alpha_A \approx 0.30$，暂不计大气温室效应），利用 Stefan–Boltzmann 定律分别估算太阳有效表面温度 $T_\odot$ 与地球平衡表面温度 $T_\oplus$。

<details markdown="1"><summary>点击显示答案</summary>

1. **太阳有效表面温度 $T_\odot$**：太阳总辐射光度 $L_\odot$ 既等于太阳表面出射度 $\sigma T_\odot^4$ 乘以太阳表面积 $4\pi R_\odot^2$，又等于日地距离球面上的通量 $S_\odot$ 乘以球面积 $4\pi d^2$：

   $$L_\odot = 4\pi R_\odot^2 \sigma T_\odot^4 = 4\pi d^2 S_\odot \implies T_\odot = \left(\frac{S_\odot}{\sigma}\right)^{1/4}\sqrt{\frac{d}{R_\odot}}.$$

   代入 $\sigma = 5.6704 \times 10^{-8}\,\mathrm{W\cdot m^{-2}\cdot K^{-4}}$、$d/R_\odot \approx 215.5$：

   $$\frac{S_\odot}{\sigma} \approx 2.398 \times 10^{10}\,\mathrm{K}^4, \qquad \left(\frac{S_\odot}{\sigma}\right)^{1/4} \approx 393.5\,\mathrm{K}, \qquad \sqrt{\frac{d}{R_\odot}} \approx 14.68.$$

   由此得 $T_\odot \approx 393.5 \times 14.68\,\mathrm{K} \approx 5777\,\mathrm{K}$（与太阳光球层有效温度 $5772\,\mathrm{K}$ 高度吻合）。

2. **地球平衡表面温度 $T_\oplus$**：地球截获阳光的有效截面积为 $\pi R_\oplus^2$，吸收功率为 $(1 - \alpha_A) S_\odot \pi R_\oplus^2$；在稳态热平衡下，地球通过整个球面 $4\pi R_\oplus^2$ 向太空辐射热能，功率为 $4\pi R_\oplus^2 \sigma T_\oplus^4$。联立消去 $R_\oplus$：

   $$(1 - \alpha_A) S_\odot \pi R_\oplus^2 = 4\pi R_\oplus^2 \sigma T_\oplus^4 \implies T_\oplus = \left[\frac{(1 - \alpha_A) S_\odot}{4\sigma}\right]^{1/4} = T_\odot\sqrt{\frac{R_\odot}{2d}}(1 - \alpha_A)^{1/4}.$$

   代入 $\alpha_A = 0.30$：

   $$T_\oplus = \left(\frac{0.70 \times 2.398 \times 10^{10}}{4}\right)^{1/4}\mathrm{K} = \left(4.197 \times 10^9\right)^{1/4}\mathrm{K} \approx 254.5\,\mathrm{K} \approx -18.6\,^\circ\mathrm{C}.$$

   地球实际平均地表温度约为 $288\,\mathrm{K}$（$+15\,^\circ\mathrm{C}$），二者之间约 $33\,\mathrm{K}$ 的差值正是水汽、二氧化碳等大气气体吸收地表红外黑体辐射所造成的温室效应。

</details>

**2.** 历史上的 Boltzmann（1884）并不知道 Planck 量子假说，却仅靠经典热力学与电动力学状态方程 $P = u(T)/3$ 就严格证明了 $u(T) = a T^4$。请你利用热力学内能方程 $\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial P}{\partial T}\right)_V - P$ 复现这一经典推导，并解释为何仅凭经典热力学无法确定辐射常数 $a$ 的数值。

<details markdown="1"><summary>点击显示答案</summary>

由热力学基本关系 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V$ 与 Maxwell 关系 $\left(\frac{\partial S}{\partial V}\right)_T = \left(\frac{\partial P}{\partial T}\right)_V$，对任意均匀系统恒有能量方程

$$\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial P}{\partial T}\right)_V - P.$$

对于空腔黑体辐射，Kirchhoff 普适性表明能量密度 $u = U/V$ 仅是温度 $T$ 的函数，即 $U(T, V) = V u(T)$，故 $\left(\frac{\partial U}{\partial V}\right)_T = u(T)$；再代入由经典电动力学 Maxwell 应力张量导出的辐射压公式 $P(T) = \frac{1}{3}u(T)$，上式立即化为关于 $u(T)$ 的一阶常微分方程：

$$u(T) = \frac{1}{3}T\frac{\mathrm{d}u}{\mathrm{d}T} - \frac{1}{3}u(T) \implies \frac{4}{3}u(T) = \frac{1}{3}T\frac{\mathrm{d}u}{\mathrm{d}T} \implies \frac{\mathrm{d}u}{u} = 4\,\frac{\mathrm{d}T}{T}.$$

两端积分即得

$$\ln u = 4\ln T + \mathrm{const} \implies u(T) = a T^4.$$

至于积分常数 $a$：从量纲分析即可看出经典热力学为何束手无策。在仅含经典电动力学与经典热力学的世界里，可用的基本常数只有光速 $c$ 与 Boltzmann 常数 $k_B$，它们的量纲为 $[c] = \mathrm{L\,T^{-1}}$、$[k_B] = \mathrm{E\,\Theta^{-1}}$，而 $[a] = [u/T^4] = \mathrm{E\,L^{-3}\,\Theta^{-4}}$。由于 $[a/k_B^4] = \mathrm{E^{-3}\,L^{-3}} = (\mathrm{E\cdot L})^{-3}$，仅凭 $c$ 和 $k_B$ 无论如何组合也凑不出“能量 $\times$ 长度”的量纲！只有引入普朗克常数 $\hbar$（$[\hbar c] = \mathrm{E\cdot L}$），才能构造出 $a \propto k_B^4/(\hbar c)^3$。因此，Stefan–Boltzmann 指数 $4$ 是相对论与热力学的必然产物，但常数 $a$（以及 $\sigma$）的有限数值本身就是量子力学的直接证据。

</details>

**3.** 分别从 $u(\omega, T)$ 与 $u_\lambda(\lambda, T)$ 出发，证明频率峰值与波长峰值满足 $\frac{\omega_{\max}\lambda_{\max}}{2\pi c} = \frac{x_\omega}{x_\lambda} \approx \frac{2.821}{4.965} \approx 0.568 \neq 1$，并说明为何两者不指向同一光子。若希望定义一个**不随 $\omega \leftrightarrow \lambda$ 变量代换移动峰值**的黑体谱分布函数，应该画什么量？此时峰值对应的无量纲数 $x_*$ 满足什么方程？

<details markdown="1"><summary>点击显示答案</summary>

1. **两个极值方程**：
   - 在角频率表象中，$u(\omega, T) \propto \frac{x^3}{e^x - 1}$（$x = \hbar\omega/(k_B T)$）。对 $x$ 求导令其为零：
     $$\frac{\mathrm{d}}{\mathrm{d}x}\!\left(\frac{x^3}{e^x - 1}\right) = 0 \implies \frac{x_\omega e^{x_\omega}}{e^{x_\omega} - 1} = 3 \implies x_\omega \approx 2.82144.$$
     从而 $\omega_{\max} = x_\omega k_B T / \hbar$。
   - 在波长表象中，令 $x = hc/(\lambda k_B T)$，则 $u_\lambda(\lambda, T) = \frac{8\pi hc}{\lambda^5}\frac{1}{e^{hc/(\lambda k_B T)} - 1} \propto \frac{x^5}{e^x - 1}$。对 $x$ 求导令其为零：
     $$\frac{\mathrm{d}}{\mathrm{d}x}\!\left(\frac{x^5}{e^x - 1}\right) = 0 \implies \frac{x_\lambda e^{x_\lambda}}{e^{x_\lambda} - 1} = 5 \implies x_\lambda \approx 4.96511.$$
     从而 $\lambda_{\max} = \frac{hc}{x_\lambda k_B T} = \frac{2\pi\hbar c}{x_\lambda k_B T}$。
   - 将两者相乘即得
     $$\frac{\omega_{\max}\lambda_{\max}}{2\pi c} = \frac{x_\omega}{x_\lambda} \approx \frac{2.82144}{4.96511} \approx 0.56825 \neq 1.$$

2. **物理与数学原因**：$u(\omega, T)$ 与 $u_\lambda(\lambda, T)$ 是能量分布的**密度**，而非每光子携带的能量。由于 $\mathrm{d}\omega$ 与 $\mathrm{d}\lambda$ 之间存在非线性雅可比因子 $\lvert\mathrm{d}\omega/\mathrm{d}\lambda\rvert = 2\pi c/\lambda^2$，单位波长区间在短波处对应的频率宽度要宽得多，因而 $u_\lambda(\lambda, T) = \frac{2\pi c}{\lambda^2}u(\omega, T)$ 的峰值被额外乘上的 $\lambda^{-2}$ 因子推向了更短的波长（更高的频率）。

3. **表象无关的谱密度**：改用对数坐标 $\ln\omega$ 或 $\ln\lambda$，因为 $\lvert\mathrm{d}(\ln\omega)\rvert = \lvert\mathrm{d}(\ln\lambda)\rvert$，每单位对数频宽（或对数波宽）内的能量密度为

   $$u_{\ln}(\omega, T) \equiv \omega\,u(\omega, T) = \lambda\,u_\lambda(\lambda, T) \propto \frac{x^4}{e^x - 1}.$$

   无论横轴画频率还是波长，$u_{\ln}$ 的峰值都严格落在同一个光子处！令 $\frac{\mathrm{d}}{\mathrm{d}x}\left(\frac{x^4}{e^x - 1}\right) = 0$，得

   $$\frac{x_* e^{x_*}}{e^{x_*} - 1} = 4 \implies x_* \approx 3.92069,$$

   正好介于 $x_\omega \approx 2.821$ 与 $x_\lambda \approx 4.965$ 之间。

</details>

**4.** 将黑体辐射推广到 $d$ 维平直空间（体积为 $V_d = L^d$，$d \ge 1$），设无质量“光子”具有线性色散 $\omega = ck$ 与 $g_s$ 个独立偏振态，且化学势 $\mu = 0$。推导：(a) 角频率态密度 $g_d(\omega)$；(b) 总能量密度 $u_d(T)$ 对温度的幂次依赖；(c) 辐射压状态方程 $P(u_d)$ 与准静态绝热膨胀律。

<details markdown="1"><summary>点击显示答案</summary>

1. **态密度 $g_d(\omega)$**：$d$ 维周期盒子中每个波矢点占体积 $(2\pi)^d/V_d$。$d$ 维单位球面的表面积为 $S_{d-1} = \frac{2\pi^{d/2}}{\Gamma(d/2)}$，半径为 $k$ 的球壳体积元为 $S_{d-1} k^{d-1}\,\mathrm{d}k$。计入偏振简并度 $g_s$ 并代入 $k = \omega/c$：

   $$g_d(\omega)\,\mathrm{d}\omega = g_s \frac{V_d}{(2\pi)^d}\,S_{d-1} k^{d-1}\,\mathrm{d}k = \frac{g_s S_{d-1}}{(2\pi c)^d}\,V_d\,\omega^{d-1}\,\mathrm{d}\omega \equiv C_d V_d \omega^{d-1}\,\mathrm{d}\omega,$$

   其中 $C_d = \frac{g_s}{2^{d-1}\pi^{d/2}\Gamma(d/2) c^d}$。验证 $d = 3$、$g_s = 2$ 时，$\Gamma(3/2) = \sqrt{\pi}/2$，得 $C_3 = \frac{2}{4\pi^{3/2}(\sqrt{\pi}/2)c^3} = \frac{1}{\pi^2 c^3}$，与正文一致。

2. **总能量密度 $u_d(T)$**：

   $$u_d(T) = \frac{1}{V_d}\int_0^\infty \frac{g_d(\omega)\hbar\omega\,\mathrm{d}\omega}{e^{\beta\hbar\omega} - 1} = C_d \hbar \left(\frac{k_B T}{\hbar}\right)^{d+1}\int_0^\infty \frac{x^d\,\mathrm{d}x}{e^x - 1} = C_d \hbar\,\Gamma(d+1)\zeta(d+1)\left(\frac{k_B T}{\hbar}\right)^{d+1} \propto T^{d+1}.$$

   可见广义 Stefan–Boltzmann 律的幂次为 $d + 1$（三维给出 $T^4$，一维传输线热噪声给出 $u_1 \propto T^2$）。

3. **状态方程与绝热律**：计算 Helmholtz 自由能并作一次分部积分（$\int \omega^{d-1}\,\mathrm{d}\omega = \omega^d/d$）：

   $$F_d(T, V_d) = C_d V_d k_B T \int_0^\infty \omega^{d-1}\ln\!\left(1 - e^{-\beta\hbar\omega}\right)\mathrm{d}\omega = -\frac{C_d V_d}{d}\int_0^\infty \frac{\hbar\omega^d\,\mathrm{d}\omega}{e^{\beta\hbar\omega} - 1} = -\frac{1}{d} U_d(T, V_d).$$

   于是立即得到辐射压状态方程与熵：

   $$P = -\left(\frac{\partial F_d}{\partial V_d}\right)_T = \frac{1}{d}\,u_d(T), \qquad S_d = -\left(\frac{\partial F_d}{\partial T}\right)_{V_d} = \frac{d+1}{d}\,\frac{U_d}{T} \propto V_d T^d.$$

   准静态绝热过程保持 $S_d = \mathrm{const}$，故得

   $$V_d T^d = \mathrm{const}, \qquad P V_d^{(d+1)/d} = \mathrm{const},$$

   有效绝热指数为 $\gamma_d = 1 + 1/d$（三维时 $\gamma_3 = 4/3$）。

</details>

**5.** （Einstein 的波粒二象性涨落公式）(a) 利用正则系综能量涨落公式 $\langle(\Delta E)^2\rangle = k_B T^2 C_V$，计算体积 $V$ 内黑体辐射总能量的相对均方根涨落 $\frac{\sqrt{\langle(\Delta E)^2\rangle}}{U}$，说明热力学极限下系综的等价性；(b) 对单个频率为 $\omega$ 的电磁模式，直接由单模配分函数 $Z_{\mathbf{k},\lambda} = (1 - e^{-\beta\hbar\omega})^{-1}$ 严格证明其光子数方差满足 $\langle(\Delta n)^2\rangle = \langle n\rangle + \langle n\rangle^2$，并阐明其两项在高低频极限下的物理意义。

<details markdown="1"><summary>点击显示答案</summary>

1. **总能量相对涨落**：对空腔光子气体，$U = a V T^4$，定容热容 $C_V = 4aVT^3$。代入正则系综涨落公式：

   $$\langle(\Delta E)^2\rangle = k_B T^2 C_V = 4 k_B a V T^5.$$

   因此相对均方根涨落为

   $$\frac{\sqrt{\langle(\Delta E)^2\rangle}}{U} = \frac{\sqrt{4 k_B a V T^5}}{a V T^4} = \frac{2}{\sqrt{V}}\sqrt{\frac{k_B}{a T^3}} = \frac{2}{\sqrt{V}}\sqrt{\frac{15}{\pi^2}\left(\frac{\hbar c}{k_B T}\right)^3} \propto \frac{1}{\sqrt{N}}.$$

   这里利用了 $n \propto (k_B T/\hbar c)^3$，故 $V(k_B T/\hbar c)^3 \sim N$。在热力学极限 $V \to \infty$（$N \to \infty$）下，总能量的相对涨落以 $N^{-1/2}$ 趋于零，正则系综与微正则系综严格等价。

2. **单模光子数涨落（Einstein 1909）**：对单个电磁模式（略去下标），配分函数对数为 $\ln Z = -\ln(1 - e^{-\beta\hbar\omega})$。记 $\varepsilon \equiv \hbar\omega$，平均光子数与方差分别由一阶和二阶导数给出：

   $$\langle n\rangle = -\frac{1}{\varepsilon}\frac{\partial \ln Z}{\partial \beta} = \frac{1}{e^{\beta\varepsilon} - 1},$$

   $$\langle(\Delta n)^2\rangle = \frac{1}{\varepsilon^2}\frac{\partial^2 \ln Z}{\partial \beta^2} = -\frac{1}{\varepsilon}\frac{\partial \langle n\rangle}{\partial \beta} = \frac{e^{\beta\varepsilon}}{(e^{\beta\varepsilon} - 1)^2}.$$

   利用恒等式 $e^{\beta\varepsilon} = (e^{\beta\varepsilon} - 1) + 1$，拆成两项：

   $$\langle(\Delta n)^2\rangle = \frac{1}{e^{\beta\varepsilon} - 1} + \frac{1}{(e^{\beta\varepsilon} - 1)^2} = \langle n\rangle + \langle n\rangle^2,$$

   等价地写作相对方差：

   $$\frac{\langle(\Delta n)^2\rangle}{\langle n\rangle^2} = \frac{1}{\langle n\rangle} + 1.$$

   **物理意义**：1909 年 Einstein 首次写出这一公式并指出它直接揭示了光的**波粒二象性**：
   - 在高频 Wien 极限（$\hbar\omega \gg k_B T$，$\langle n\rangle \ll 1$）下，第一项 $\langle n\rangle$ 占主导，$\langle(\Delta n)^2\rangle \simeq \langle n\rangle$，这是独立随机粒子服从 Poisson 分布的典型**粒子性（散粒噪声）**特征；
   - 在低频 Rayleigh–Jeans 极限（$\hbar\omega \ll k_B T$，$\langle n\rangle \gg 1$）下，第二项 $\langle n\rangle^2$ 占主导，$\langle(\Delta n)^2\rangle \simeq \langle n\rangle^2$，这正是经典随机相位电磁波相互干涉所产生的**波动性（聚束效应 / Hanbury Brown–Twiss 效应）**特征。

   顺带一提，把单模能量方差 $\varepsilon^2\langle(\Delta n)^2\rangle$ 对所有模式 $(\mathbf{k}, \lambda)$ 求和，恰好还原出第 (a) 问的 $\langle(\Delta E)^2\rangle = 4 k_B a V T^5$。

</details>

## 参考

- Daniel V. Schroeder, *An Introduction to Thermal Physics*, Section 7.4 ("Blackbody Radiation") —— 物理图像清晰、从 Planck 谱到 CMB 一步到位的主线参考。
- R. K. Pathria & Paul D. Beale, *Statistical Mechanics* (3rd/4th ed.), Section 7.3 ("Thermodynamics of the blackbody radiation") —— 配分函数、涨落与多维推广的严谨细节。
- L. D. Landau & E. M. Lifshitz, *Statistical Physics, Part 1* (§63, "Black-body radiation") —— 从自由能直接导出全套辐射热力学的经典精炼写法。
- 上游与关联笔记：[第 12 章：量子统计](12-quantum-statistics.md)、[量子力学书第 1 篇：旧量子论](../../quantum-mechanics/docs/01-old-quantum-theory.md)、[电动力学第 8 章：电磁波](../../electrodynamics/docs/08-electromagnetic-waves.md)、[凝聚态书第 2 章：晶格振动与声子](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)。
