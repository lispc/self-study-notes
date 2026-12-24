# 经典理想气体：Maxwell 速率分布、能量均分及其失败与 Gibbs 佯谬

> **路线图位置**：第 2 部分（统计力学基础）· 第 9 章
> **前置知识**：第 6 章[概率与计数](06-probability-and-counting.md)、第 8 章[正则系综](08-canonical-ensemble.md)；[量子力学书：全同粒子](../../quantum-mechanics/docs/05s-identical-particles.md)与谐振子/刚性转子能级
> **学习目标**：从正则配分函数精确导出单原子经典理想气体的全部热力学量，引入热德布罗意波长 $\lambda_T$ 与量子简并判据 $n\lambda_T^3 \ll 1$；推导 Maxwell–Boltzmann 速率分布与小孔泻流速率；证明广义能量均分定理，并剖析双原子分子热容冻结与黑体辐射紫外灾难如何宣告经典统计的崩溃；导出 Sackur–Tetrode 熵公式，借 Gibbs 混合佯谬揭示 $1/N!$ 因子背后的量子全同粒子不可分辨性。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**经典理想气体既是正则系综最透明的精确可解范例，也是经典统计力学的试金石与分水岭——它一口气从第一性原理推出了理想气体状态方程、Maxwell 速率分布与能量均分定理，却又在低温分子热容冻结、黑体辐射紫外灾难与 Gibbs 混合佯谬三处正面撞上量子力学的墙壁，把普朗克常数 $h$ 与全同粒子不可分辨因子 $1/N!$ 永久刻进了经典极限的公式里。**

## 2. 单原子经典理想气体的正则配分函数与量子简并判据

考虑封闭在体积为 $V$ 的刚性容器中的 $N$ 个无相互作用、无内部激发的经典单原子分子，每个分子质量为 $m$。系统在 $6N$ 维相空间中的哈密顿量为

$$H(\mathbf{q}_1, \dots, \mathbf{q}_N; \mathbf{p}_1, \dots, \mathbf{p}_N) = \sum_{i=1}^{N} \frac{\mathbf{p}_i^2}{2m}, \qquad \mathbf{q}_i \in V.$$

### 2.1 配分函数与热德布罗意波长

根据第 6 章的半经典相空间计数规则（每个自由度以普朗克常数 $h$ 划分基本相格，使相空间体积无量纲化）与第 8 章的正则配分函数定义，并先引入全同粒子修正因子 $1/N!$（其严格物理来源将在第 6 节结合 Gibbs 佯谬深入剖析），$N$ 粒子正则配分函数为

$$Z_N(T, V) = \frac{1}{N!\,h^{3N}} \int_V \mathrm{d}^3 q_1 \cdots \mathrm{d}^3 q_N \int_{\mathbb{R}^{3N}} \mathrm{d}^3 p_1 \cdots \mathrm{d}^3 p_N \, \exp\left(-\beta \sum_{i=1}^{N} \frac{\mathbf{p}_i^2}{2m}\right).$$

由于粒子间无相互作用，被积函数完全分解为 $N$ 个相同单粒子积分的乘积：

$$Z_N(T, V) = \frac{1}{N!} \left[Z_1(T, V)\right]^N.$$

其中单粒子配分函数 $Z_1$ 只需计算三次相同的一维高斯积分（$\int_{-\infty}^{\infty} e^{-a x^2}\,\mathrm{d}x = \sqrt{\pi/a}$）：

$$Z_1(T, V) = \frac{1}{h^3} \left(\int_V \mathrm{d}^3 q\right) \left(\int_{-\infty}^{\infty} e^{-\beta p_x^2 / (2m)} \,\mathrm{d}p_x\right)^3 = \frac{V}{h^3} \left(\sqrt{\frac{2\pi m}{\beta}}\right)^3 = \frac{V}{\lambda_T^3}.$$

这里我们自然定义了一个具有长度量纲的关键物理量——**热德布罗意波长（thermal de Broglie wavelength）**：

$$\boxed{\lambda_T \equiv \frac{h}{\sqrt{2\pi m k_B T}} = \sqrt{\frac{2\pi \hbar^2}{m k_B T}}, \qquad Z_N(T, V) = \frac{1}{N!}\left(\frac{V}{\lambda_T^3}\right)^N.}$$

热德布罗意波长 $\lambda_T$ 的物理图像非常直观：温度为 $T$ 时粒子的典型热动量量级为 $p_{\mathrm{th}} \sim \sqrt{2\pi m k_B T}$，因此 $\lambda_T \sim h / p_{\mathrm{th}}$ 正是该粒子的特征量子波包尺度。于是 $Z_1 = V / \lambda_T^3$ 的意义一目了然：它数出了体积 $V$ 中能容纳多少个互不重叠的“热波包体积” $\lambda_T^3$，即单个粒子在温度 $T$ 下热可及的量子态总数。

### 2.2 热力学量的第一性原理导出

由 Helmholtz 自由能 $F = -k_B T \ln Z_N$ 及热力学极限下的 Stirling 近似 $\ln N! = N\ln N - N + O(\ln N)$，立即得到

$$F(T, V, N) = -k_B T \left(N \ln\frac{V}{\lambda_T^3} - N\ln N + N\right) = -N k_B T \left[\ln\left(\frac{V}{N \lambda_T^3}\right) + 1\right].$$

由此对各变量求偏导，现象热力学第一部分中必须依赖实验输入的全部公式悉数自动涌现：

1. **理想气体状态方程**：
   $$P = -\left(\frac{\partial F}{\partial V}\right)_{T, N} = \frac{N k_B T}{V} \implies PV = N k_B T.$$

2. **内能与定容热容**（注意 $\lambda_T \propto T^{-1/2} \propto \beta^{1/2}$，故 $\ln Z_N = -\frac{3}{2}N\ln\beta + \text{与 }\beta\text{ 无关项}$）：
   $$U = -\left(\frac{\partial \ln Z_N}{\partial \beta}\right)_{V, N} = \frac{3}{2} N k_B T, \qquad C_V = \left(\frac{\partial U}{\partial T}\right)_{V, N} = \frac{3}{2} N k_B.$$

3. **化学势**（令数密度 $n \equiv N / V$）：
   $$\mu = \left(\frac{\partial F}{\partial N}\right)_{T, V} = -k_B T \left[\ln\left(\frac{V}{N\lambda_T^3}\right) + 1 - 1\right] = k_B T \ln\left(n \lambda_T^3\right).$$

### 2.3 量子简并判据 $n\lambda_T^3 \ll 1$

经典理想气体的处理假设粒子可以视作局域化的经典质点，且各粒子的量子波包彼此不重叠。设气体平均粒子间距为 $d \equiv n^{-1/3} = (V/N)^{1/3}$，波包互不重叠的几何条件正是 $\lambda_T \ll d$，两边取立方即得无量纲的**经典（非简并）判据**：

$$\boxed{n \lambda_T^3 \ll 1.}$$

这一判据还有等价的统计读法：由化学势公式知逸度 $z \equiv e^{\beta \mu} = n \lambda_T^3$，它恰是单个量子态的平均热占据数量级（同时给出 $N / Z_1 = n \lambda_T^3 \ll 1$，即热可及单粒子态数远大于粒子总数）。当 $n\lambda_T^3 \ll 1$ 时，$\mu \lt 0$ 且 $-\beta \mu \gg 1$，几乎不存在两个粒子落入同一量子态的情形，Fermi–Dirac 统计与 Bose–Einstein 统计同时退化为经典 Maxwell–Boltzmann 统计。一旦降温或增密至 $n\lambda_T^3 \gtrsim 1$，波包交叠、量子交换对称性主导物理，系统进入**量子简并（quantum degeneracy）**区：

| 物理系统 | 典型条件（$T, n$） | 热德布罗意波长 $\lambda_T$ | 简并参数 $n\lambda_T^3$ | 统计行为 |
| :--- | :--- | :--- | :--- | :--- |
| 室温氮气（$\mathrm{N}_2$） | $300\,\mathrm{K},\; 2.5\times 10^{25}\,\mathrm{m}^{-3}$ | $\approx 1.9\times 10^{-11}\,\mathrm{m}$ | $\sim 2\times 10^{-7} \ll 1$ | 深度经典气体 |
| 液氦（$^4\mathrm{He}$） | $2.2\,\mathrm{K},\; 2.2\times 10^{28}\,\mathrm{m}^{-3}$ | $\approx 5.9\times 10^{-10}\,\mathrm{m}$ | $\sim 4.5 \gtrsim 1$ | 量子简并（超流 / BEC 起点） |
| 室温铜中传导电子 | $300\,\mathrm{K},\; 8.5\times 10^{28}\,\mathrm{m}^{-3}$ | $\approx 4.3\times 10^{-9}\,\mathrm{m}$ | $\sim 7\times 10^{3} \gg 1$ | 极端简并费米气体 |

室温金属中的自由电子虽处于“常温”，只因电子质量比原子小四个量级且密度高三个量级，$n\lambda_T^3$ 高达数千，完全不能用经典理想气体处理——这正是凝聚态书第 3 章必须从 Fermi–Dirac 统计出发重写金属电子论的直接原因。

## 3. Maxwell–Boltzmann 速率分布与小孔泻流

### 3.1 速度分布与速率分布的完整推导

在正则系综中，单原子理想气体处于相空间微元 $\mathrm{d}\Gamma$ 的概率密度正比于 $e^{-\beta H}$。由于各粒子坐标与动量完全独立，对坐标 $\mathbf{q}_1, \dots, \mathbf{q}_N$ 及除粒子 1 外的其余 $N-1$ 个粒子动量积分后，利用 $\mathbf{p} = m\mathbf{v}$，立即得到单个分子的三维**速度（velocity）概率分布**：

$$P(\mathbf{v})\,\mathrm{d}^3 v = \left(\frac{m}{2\pi k_B T}\right)^{3/2} \exp\left(-\frac{m\mathbf{v}^2}{2 k_B T}\right)\mathrm{d}^3 v.$$

注意到三维速度分布自动分解为三个相互独立、均值为零、方差为 $k_B T / m$ 的一维正态分布之积：$P(\mathbf{v}) = P_1(v_x) P_1(v_y) P_1(v_z)$，其中

$$P_1(v_x)\,\mathrm{d}v_x = \sqrt{\frac{m}{2\pi k_B T}} \exp\left(-\frac{m v_x^2}{2 k_B T}\right)\mathrm{d}v_x.$$

历史上 Maxwell（1860）正是在尚未建立系综理论之前，仅凭“各向同性（$P(\mathbf{v})$ 仅依赖 $v^2$）”与“正交分量统计独立”两条对称性假设就唯一定出了高斯形式。

为求分子**速率（speed）** $v \equiv \lvert \mathbf{v} \rvert \ge 0$ 的概率分布 $f(v)$，将三维速度空间体积元化为球坐标并积去立体角（$\mathrm{d}^3 v = 4\pi v^2\,\mathrm{d}v$），得到著名的 **Maxwell–Boltzmann 速率分布**：

$$\boxed{f(v)\,\mathrm{d}v = 4\pi \left(\frac{m}{2\pi k_B T}\right)^{3/2} v^2 \exp\left(-\frac{m v^2}{2 k_B T}\right)\mathrm{d}v \qquad (v \ge 0).}$$

分布形状由两个因子的竞争决定：低速端由三维速度空间的球壳相空间权重 $4\pi v^2$ 压制（$v \to 0$ 时 $f(v) \to 0$），高速端由 Boltzmann 因子 $e^{-m v^2/(2k_B T)}$ 指数截断。

### 3.2 三个特征速率

令 $\alpha \equiv \frac{m}{2 k_B T}$，常用的半无穷高斯矩积分 $I_n \equiv \int_0^\infty v^n e^{-\alpha v^2}\,\mathrm{d}v$ 可由 $I_0 = \frac{1}{2}\sqrt{\frac{\pi}{\alpha}}$、$I_1 = \frac{1}{2\alpha}$ 经对 $\alpha$ 求导递推（$I_{n+2} = -\frac{\mathrm{d}I_n}{\mathrm{d}\alpha}$）全部算出：

$$I_2 = \frac{1}{4}\sqrt{\frac{\pi}{\alpha^3}}, \qquad I_3 = \frac{1}{2\alpha^2}, \qquad I_4 = \frac{3}{8}\sqrt{\frac{\pi}{\alpha^5}}.$$

首先检验归一化：$\int_0^\infty f(v)\,\mathrm{d}v = 4\pi (\alpha/\pi)^{3/2} I_2 = 1$。接着依次求出三个核心特征速率：

1. **最概然速率 $v_p$**（$f(v)$ 取极大值处）：
   $$\frac{\mathrm{d}f}{\mathrm{d}v} \propto \left(2v - 2\alpha v^3\right) e^{-\alpha v^2} = 0 \implies v_p = \frac{1}{\sqrt{\alpha}} = \sqrt{\frac{2 k_B T}{m}}.$$

2. **平均速率 $\bar{v}$**：
   $$\bar{v} \equiv \langle v \rangle = \int_0^\infty v f(v)\,\mathrm{d}v = 4\pi \left(\frac{\alpha}{\pi}\right)^{3/2} I_3 = \frac{2}{\sqrt{\pi \alpha}} = \sqrt{\frac{8 k_B T}{\pi m}}.$$

3. **方均根速率 $v_{\mathrm{rms}}$**：
   $$\langle v^2 \rangle = \int_0^\infty v^2 f(v)\,\mathrm{d}v = 4\pi \left(\frac{\alpha}{\pi}\right)^{3/2} I_4 = \frac{3}{2\alpha} = \frac{3 k_B T}{m} \implies v_{\mathrm{rms}} \equiv \sqrt{\langle v^2 \rangle} = \sqrt{\frac{3 k_B T}{m}}.$$

显然 $\frac{1}{2} m \langle v^2 \rangle = \frac{3}{2} k_B T$，与第 2 节从配分函数算出的内能 $U = \frac{3}{2} N k_B T$ 严格自洽。三个速率满足严格排序

$$v_p : \bar{v} : v_{\mathrm{rms}} = \sqrt{2} : \sqrt{\frac{8}{\pi}} : \sqrt{3} \approx 1 : 1.128 : 1.225,$$

因为分布曲线向高速端拖出不对称右尾，高阶矩对高速分子的加权越来越重。

### 3.3 小孔泻流（Effusion）速率

设温度为 $T$、数密度为 $n$、压强为 $P = n k_B T$ 的理想气体装在容器中，器壁上开有一面积为 $A$ 的微小孔洞通向真空。要求小孔线度远小于分子平均自由程（Knudsen 条件），使分子逐个弹道式飞出而不在孔口碰撞，容器内气体依然维持未受扰动的 Maxwell 平衡分布。

取小孔外法线方向为 $+z$ 轴。在极短时间 $\mathrm{d}t$ 内，速度处于 $\mathrm{d}^3 v$ 且满足 $v_z = v\cos\theta \gt 0$（极角 $\theta \in [0, \pi/2]$）的分子，只有位于底面积为 $A$、斜高为 $v\,\mathrm{d}t$、垂直高为 $v_z\,\mathrm{d}t$ 的斜柱体体积 $A v_z\,\mathrm{d}t$ 内者才能穿孔逸出。因此单位时间、单位面积逸出的分子数（粒子通量 $\Phi_N$）为

$$\Phi_N \equiv \frac{1}{A}\frac{\mathrm{d}N_{\mathrm{esc}}}{\mathrm{d}t} = n \int_{v_z \gt 0} v_z P(\mathbf{v})\,\mathrm{d}^3 v.$$

在球坐标下分离径向速率与立体角积分（$\int_0^{2\pi}\mathrm{d}\phi \int_0^{\pi/2} \cos\theta \sin\theta\,\mathrm{d}\theta = 2\pi \cdot \frac{1}{2} = \pi$，恰好贡献几何因子 $\frac{\pi}{4\pi} = \frac{1}{4}$）：

$$\Phi_N = n \left(\int_0^\infty v f(v)\,\mathrm{d}v\right) \left(\frac{1}{4\pi} \int_0^{2\pi}\mathrm{d}\phi \int_0^{\pi/2}\cos\theta\sin\theta\,\mathrm{d}\theta\right) = \frac{1}{4} n \bar{v}.$$

代入 $\bar{v} = \sqrt{8 k_B T / (\pi m)}$ 与 $n = P/(k_B T)$，即得著名的 **Hertz–Knudsen 泻流公式**：

$$\boxed{\Phi_N = \frac{1}{4} n \bar{v} = \frac{P}{\sqrt{2\pi m k_B T}}.}$$

也可以用直角坐标直接验算：$\Phi_N = n \int_0^\infty v_z P_1(v_z)\,\mathrm{d}v_z = n \sqrt{\frac{m}{2\pi k_B T}} \cdot \frac{k_B T}{m} = n\sqrt{\frac{k_B T}{2\pi m}} = \frac{1}{4} n \bar{v}$，简洁优雅。泻流公式有两个直接物理推论：

- **Graham 泻流定律**：同温同压下 $\Phi_N \propto m^{-1/2}$，轻分子逸出更快（这是气体扩散法分离铀同位素 $^{235}\mathrm{UF}_6$ 与 $^{238}\mathrm{UF}_6$ 的物理基础）。
- **速率筛选效应**：逸出分子束按 $v f(v) \propto v^3 e^{-m v^2/(2k_B T)}$ 分布，高速分子撞击器壁频率更高、更易逸出，因此逸出分子束的平均动能是 $2 k_B T$ 而非容器内的 $\frac{3}{2} k_B T$（详见自检问题 2）。

## 4. 广义能量均分定理与经典能量均分

单原子气体每个平动分量贡献 $\frac{1}{2} k_B T$ 的平均动能并非巧合，而是经典正则系综的一条普遍积分恒等式的特例。

### 4.1 广义能量均分定理的正则系综证明

考虑任意具有 $f$ 个自由度的经典系统，将全部 $2f$ 个正则相空间坐标统一记为 $\xi = (q_1, \dots, q_f, p_1, \dots, p_f)$，相空间测度记为 $\mathrm{d}\Gamma = \mathrm{d}\xi_1 \cdots \mathrm{d}\xi_{2f}$，哈密顿量为 $H(\xi)$。计算系综平均 $\left\langle \xi_i \frac{\partial H}{\partial \xi_j} \right\rangle$：

$$\left\langle \xi_i \frac{\partial H}{\partial \xi_j} \right\rangle = \frac{1}{Z} \int \mathrm{d}\Gamma \, \xi_i \frac{\partial H}{\partial \xi_j} e^{-\beta H} = -\frac{1}{\beta Z} \int \mathrm{d}\Gamma \, \xi_i \frac{\partial}{\partial \xi_j}\left(e^{-\beta H}\right).$$

对其中的 $\xi_j$ 积分（设积分区间为 $[a_j, b_j]$）执行分部积分：

$$\int_{a_j}^{b_j} \xi_i \frac{\partial}{\partial \xi_j}\left(e^{-\beta H}\right)\mathrm{d}\xi_j = \left[\xi_i e^{-\beta H}\right]_{\xi_j = a_j}^{\xi_j = b_j} - \int_{a_j}^{b_j} \frac{\partial \xi_i}{\partial \xi_j} e^{-\beta H}\,\mathrm{d}\xi_j.$$

审视边界项 $\left[\xi_i e^{-\beta H}\right]_{a_j}^{b_j}$ 的消失条件：
- 若 $\xi_j$ 取值无界（如动量 $p \in (-\infty, +\infty)$ 或谐振子坐标 $q \in (-\infty, +\infty)$），通常 $H \to +\infty$ 足够快，使 $\xi_i e^{-\beta H} \to 0$；
- 若 $\xi_j$ 受限于刚性势阱（如容器壁外 $V_{\mathrm{wall}} = +\infty$），则边界处 $e^{-\beta H} = 0$（或对单侧刚性壁 $\xi_j = 0$ 且 $i = j$ 时，因子 $\xi_j = 0$ 同样令边界项归零）。

只要边界项为零，利用正则坐标独立性 $\frac{\partial \xi_i}{\partial \xi_j} = \delta_{ij}$，剩余积分恰好还原为配分函数 $Z$，从而证毕**广义能量均分定理（generalized equipartition theorem）**：

$$\boxed{\left\langle \xi_i \frac{\partial H}{\partial \xi_j} \right\rangle = \delta_{ij} k_B T.}$$

该定理与系统的相互作用形式无关，甚至不需要哈密顿量可分离。作为顺带收获，对受容器壁约束的 $N$ 粒子气体取 $\xi_i = \xi_j = q_{i\alpha}$ 并对全部 $3N$ 个空间坐标求和，利用 Hamilton 方程 $\frac{\partial H}{\partial \mathbf{q}_i} = -\mathbf{F}_i^{\mathrm{tot}} = -(\mathbf{F}_i^{\mathrm{int}} + \mathbf{F}_i^{\mathrm{wall}})$，立刻得到统计力学版的 **Clausius 维里定理（virial theorem）**：

$$\left\langle \sum_{i=1}^{N} \mathbf{q}_i \cdot \mathbf{F}_i^{\mathrm{tot}} \right\rangle = -3 N k_B T \implies PV = N k_B T + \frac{1}{3}\left\langle \sum_{i=1}^{N} \mathbf{q}_i \cdot \mathbf{F}_i^{\mathrm{int}} \right\rangle,$$

其中器壁力贡献 $-\frac{1}{3}\oint_{\partial V} \mathbf{r}\cdot(-P\,\mathrm{d}\mathbf{S}) = PV$。当 $\mathbf{F}_i^{\mathrm{int}} = 0$ 时立刻重现 $PV = N k_B T$；当存在分子间相互作用时，它正是第 22 章系统展开状态方程（virial 展开）的出发点。

### 4.2 推论：经典能量均分定理

如果哈密顿量可以分离出一个只依赖单个正则坐标 $\xi_k$ 的二次项 $H = c \xi_k^2 + H'(\text{其余坐标})$（$c \gt 0$，且 $\xi_k \in (-\infty, \infty)$），则 $\xi_k \frac{\partial H}{\partial \xi_k} = 2 c \xi_k^2$。代入 $i = j = k$ 的广义定理，立即得到**经典能量均分定理**：

$$\boxed{\left\langle c \xi_k^2 \right\rangle = \frac{1}{2} k_B T.}$$

更一般地，对任意单坐标幂律项 $c \lvert \xi_k \rvert^\alpha$（$c, \alpha \gt 0$），Euler 齐次函数定理给出 $\xi_k \frac{\partial}{\partial \xi_k}(c\lvert \xi_k \rvert^\alpha) = \alpha c \lvert \xi_k \rvert^\alpha$，故 $\langle c \lvert \xi_k \rvert^\alpha \rangle = \frac{1}{\alpha} k_B T$。

对经典多原子分子与谐振晶格，只需清点哈密顿量中独立的二次自由度数 $f_{\mathrm{quad}}$，即可一口报出热力学内能 $U = \frac{f_{\mathrm{quad}}}{2} N k_B T$ 与**与温度无关**的定容热容 $C_V = \frac{f_{\mathrm{quad}}}{2} N k_B$：

| 经典模型 | 二次自由度分解（平动 + 转动 + 振动） | 总二次项数 $f_{\mathrm{quad}}$ | 经典均分预言 $C_V / (N k_B)$ |
| :--- | :--- | :--- | :--- |
| 单原子理想气体 | $3$（$p_x, p_y, p_z$） | $3$ | $3/2$ |
| 刚性双原子分子气体 | $3$（平动）$+ 2$（绕两垂直轴转动） | $5$ | $5/2$ |
| 弹性振动双原子分子气体 | $3$（平动）$+ 2$（转动）$+ 2$（振动动能与势能） | $7$ | $7/2$ |
| 三维谐振固体（Dulong–Petit） | $3$（原子动能）$+ 3$（弹性势能） | $6$ | $3$ |

## 5. 能量均分定理的壮烈失败：经典统计撞上量子力学

能量均分定理优雅而严密，然而它的推论却带着致命的荒谬：它宣称**只要温度 $T \gt 0$，无论多么微小，任何存在于哈密顿量中的二次自由度都必须平分足额的 $\frac{1}{2} k_B T$ 能量**。倘若如此，分子内部不仅应当有振动、电子激发，甚至连原子核内部自由度乃至夸克自由度在室温下都应当被激活，气体的热容将发散至不可思议的数值！十九世纪末二十世纪初的精密实验在两条战线上彻底击穿了经典均分定理。

### 5.1 双原子分子热容的“冻结阶梯”

实验测得典型双原子气体（最典型如 $\mathrm{H}_2$）的定容热容 $C_V / (N k_B)$ 并非恒定为 $7/2$，而是随温度升高呈现清晰的阶梯跃升：

- 低温区（$\mathrm{H}_2$ 约 $T \lesssim 50\,\mathrm{K}$）：$C_V / (N k_B) \approx 3/2$，分子表现得像没有结构的单原子质点，转动与振动完全**冻结（frozen out）**；
- 室温区（$\mathrm{H}_2$ 约 $300\,\mathrm{K} \lesssim T \lesssim 1000\,\mathrm{K}$）：$C_V / (N k_B) \approx 5/2$，两个转动自由度解冻，振动仍被冻结；
- 高温区（$T \gtrsim 3000\,\mathrm{K}$，离解之前）：$C_V / (N k_B)$ 才逐步爬向 $7/2$。

经典统计对此束手无策，原因在于能量均分定理的证明依赖相空间的**连续性**（允许任意小的能量交换与分部积分）。量子力学给出了干净利落的解答：**束缚态能级是分立的**，只要热能尺度 $k_B T$ 远小于第一激发能隙 $\Delta E$，热涨落便以指数小概率 $e^{-\Delta E/(k_B T)}$ 才能越过能隙，该自由度就被锁死在基态，不再吸收热量。

1. **振动自由度的量子配分函数与冻结**：
   将双原子相对振动建模为一维量子谐振子，能级 $\varepsilon_n = (n + \frac{1}{2})\hbar\omega$（$n = 0, 1, 2, \dots$），定义**振动特征温度** $\Theta_{\mathrm{vib}} \equiv \frac{\hbar\omega}{k_B}$（对 $\mathrm{N}_2$ 约 $3350\,\mathrm{K}$，对 $\mathrm{H}_2$ 约 $6000\,\mathrm{K}$）。单分子振动配分函数是几何级数：

   $$Z_{\mathrm{vib}} = \sum_{n=0}^{\infty} e^{-\beta (n + 1/2)\hbar\omega} = \frac{e^{-\beta\hbar\omega/2}}{1 - e^{-\beta\hbar\omega}}.$$

   由此精确算出 $N$ 个分子的振动内能与振动热容：

   $$U_{\mathrm{vib}} = -N\frac{\partial \ln Z_{\mathrm{vib}}}{\partial \beta} = N\hbar\omega\left(\frac{1}{2} + \frac{1}{e^{\Theta_{\mathrm{vib}}/T} - 1}\right),$$

   $$\boxed{C_{V,\mathrm{vib}} = \left(\frac{\partial U_{\mathrm{vib}}}{\partial T}\right)_V = N k_B \left(\frac{\Theta_{\mathrm{vib}}}{T}\right)^2 \frac{e^{\Theta_{\mathrm{vib}}/T}}{\left(e^{\Theta_{\mathrm{vib}}/T} - 1\right)^2}.}$$

   - **高温极限**（$T \gg \Theta_{\mathrm{vib}}$）：展开 $e^{\Theta_{\mathrm{vib}}/T} - 1 \approx \Theta_{\mathrm{vib}}/T$，立刻恢复经典均分预言 $C_{V,\mathrm{vib}} \to N k_B$（对应振动动能与势能两个二次项）；
   - **低温极限**（$T \ll \Theta_{\mathrm{vib}}$）：$C_{V,\mathrm{vib}} \approx N k_B (\Theta_{\mathrm{vib}}/T)^2 e^{-\Theta_{\mathrm{vib}}/T} \to 0$，以指数速率冻结。

2. **转动自由度的量子冻结与对称轴之谜**：
   将双原子转动建模为转动惯量为 $I$ 的三维刚性转子，量子能级 $\varepsilon_\ell = \frac{\hbar^2}{2I}\ell(\ell+1)$（简并度 $2\ell + 1$），定义**转动特征温度** $\Theta_{\mathrm{rot}} \equiv \frac{\hbar^2}{2 I k_B}$（对 $\mathrm{H}_2$ 约 $85\,\mathrm{K}$，对较重的 $\mathrm{N}_2$ 仅约 $2.88\,\mathrm{K}$）。对异核双原子分子，转动配分函数为

   $$Z_{\mathrm{rot}} = \sum_{\ell=0}^{\infty} (2\ell + 1) e^{-\ell(\ell+1)\Theta_{\mathrm{rot}}/T}.$$

   （对于同核分子如 $\mathrm{H}_2$，全同原子核的交换对称性进一步把偶数 $\ell$ 与奇数 $\ell$ 分别耦合到正/仲核自旋态，使细节更丰富，但不改变冻结机制。）
   - **高温极限**（$T \gg \Theta_{\mathrm{rot}}$）：级数可由积分近似 $Z_{\mathrm{rot}} \approx \int_0^\infty (2\ell + 1) e^{-\ell(\ell+1)\Theta_{\mathrm{rot}}/T}\,\mathrm{d}\ell = \frac{T}{\Theta_{\mathrm{rot}}}$（令 $u = \ell(\ell+1)$），从而 $U_{\mathrm{rot}} = N k_B T$、$C_{V,\mathrm{rot}} = N k_B$，回归经典两轴转动均分；
   - **低温极限**（$T \ll \Theta_{\mathrm{rot}}$）：仅 $\ell = 0, 1$ 两项主导，$Z_{\mathrm{rot}} \approx 1 + 3 e^{-2\Theta_{\mathrm{rot}}/T}$，故 $C_{V,\mathrm{rot}} \approx 12 N k_B (\Theta_{\mathrm{rot}}/T)^2 e^{-2\Theta_{\mathrm{rot}}/T} \to 0$。

   这同时顺手解开了一个经典物理永远解释不清的疑案：**为何双原子分子绕键轴（对称轴）的第 3 个转动自由度在所有常规温度下都消失不见？** 因为绕键轴的质量集中在半径 $r \sim 10^{-15}\,\mathrm{m}$ 的原子核内，转动惯量 $I_\parallel$ 小得惊人，导致 $\Theta_{\mathrm{rot},\parallel} \sim 10^{10}\,\mathrm{K}$，在室温甚至恒星表面温度下都彻底锁死在基态。同理，固体低温下热容违背 Dulong–Petit 定律 $C_V = 3 N k_B$ 而趋于零（Einstein 与 Debye 声子模型），也是振动模量子冻结的直接体现（详见[凝聚态书第 2 章](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)）。

### 5.2 黑体辐射的紫外灾难

分子热容的失败尚且是“有限个自由度在低温下不该给那么多能量”，而将经典能量均分应用到连续电磁场时，引发的却是无穷大发散的**紫外灾难（ultraviolet catastrophe）**。

考虑边长为 $L$（体积 $V = L^3$）、内壁处于温度 $T$ 热平衡的理想导体空腔。腔内自由电磁场可按驻波条件分解为无穷多个相互独立的简正模，波矢为 $\mathbf{k} = \frac{\pi}{L}(n_x, n_y, n_z)$（$n_x, n_y, n_z \in \mathbb{Z}_{\gt 0}$），每个波矢对应两个独立偏振，角频率满足色散关系 $\omega = c\lvert \mathbf{k} \rvert$。在角频率区间 $[\omega, \omega + \mathrm{d}\omega]$ 内，单位体积的电磁模式数（模密度）为

$$g(\omega)\,\mathrm{d}\omega = \frac{2}{V} \cdot \frac{1}{8} \cdot \frac{4\pi k^2\,\mathrm{d}k}{(\pi/L)^3} = \frac{k^2\,\mathrm{d}k}{\pi^2} = \frac{\omega^2}{\pi^2 c^3}\,\mathrm{d}\omega.$$

在经典电动力学中，每一个频率为 $\omega$ 的电磁简正模在数学上都严格等价于一个一维谐振子（电场与磁场振幅扮演广义坐标与广义动量，含两个二次项）。经典能量均分定理毫不留情地给**每一个**模式分配相同的平均能量 $\langle \varepsilon_\omega \rangle = k_B T$，由此得出单位体积的光谱能量密度——**Rayleigh–Jeans 定律**：

$$u_{\mathrm{RJ}}(\omega, T)\,\mathrm{d}\omega = g(\omega) k_B T \,\mathrm{d}\omega = \frac{\omega^2 k_B T}{\pi^2 c^3}\,\mathrm{d}\omega.$$

在低频区（$\hbar\omega \ll k_B T$）它与实验吻合，但在高频区（紫外及更高频）$u_{\mathrm{RJ}} \propto \omega^2$ 无限制增长，总辐射能量密度发散为无穷大：

$$u_{\mathrm{total}}^{\mathrm{classical}} = \int_0^{\infty} \frac{\omega^2 k_B T}{\pi^2 c^3}\,\mathrm{d}\omega = \infty.$$

物理上这意味着经典热平衡下的任何有温度物体都会瞬间把全部热能倾泻到无穷高频的电磁场中，真空本身的热容将是无穷大——整个经典统计与经典电动力学的联姻在此彻底破产。

1900 年 Planck 发现，只要把经典谐振子的平均能量 $k_B T$ 替换为量子谐振子的热激发能量 $\frac{\hbar\omega}{e^{\beta\hbar\omega} - 1}$（舍去与温度无关的零点能，与上节 $U_{\mathrm{vib}}$ 完全同源），所有满足 $\hbar\omega \gg k_B T$ 的高频模式就被指数冻结，积分收敛并给出有限的总辐射能密度 $u \propto T^4$（完整量子推导留待第 13 章）。由此可见，双原子热容冻结与黑体辐射紫外灾难本质上是**同一枚硬币的两面**：能量均分定理只在 $k_B T \gg \Delta E$ 的连续极限成立。

## 6. Sackur–Tetrode 熵公式与 Gibbs 混合佯谬

### 6.1 Sackur–Tetrode 熵公式

回到第 2 节得到的单原子经典理想气体自由能 $F = -N k_B T \left[\ln\left(\frac{V}{N\lambda_T^3}\right) + 1\right]$。利用 $S = -\left(\frac{\partial F}{\partial T}\right)_{V,N} = k_B \ln Z_N + \frac{U}{T}$ 以及 $U = \frac{3}{2} N k_B T$，直接导出著名的 **Sackur–Tetrode 熵公式**：

$$\boxed{S_{\mathrm{ST}}(T, V, N) = N k_B \left[\ln\left(\frac{V}{N \lambda_T^3}\right) + \frac{5}{2}\right] = N k_B \left\{\ln\left[\frac{V}{N}\left(\frac{4\pi m U}{3 N h^2}\right)^{3/2}\right] + \frac{5}{2}\right\}.}$$

这一公式有三层极深的物理意义：

1. **严格满足广延性**：当 $(V, N, U) \to (\lambda V, \lambda N, \lambda U)$（固定 $T$ 或 $U/N$）时，对数内的 $V/N$ 与 $U/N$ 保持不变，故 $S_{\mathrm{ST}}(\lambda V, \lambda N, \lambda U) = \lambda S_{\mathrm{ST}}(V, N, U)$。
2. **首次定出绝对熵常数**：现象热力学（第 3–4 章）只能给出理想气体的熵差 $\Delta S = N k_B \ln(V_2/V_1) + \frac{3}{2} N k_B \ln(T_2/T_1)$，却永远无法确定熵的加性常数；Sackur–Tetrode 公式用普朗克常数 $h$ 精确锁定了这一常数，且与单原子气体（如 Ar、Ne、Hg 蒸气）的蒸气压及量热绝对熵实验高度吻合——这意味着**即便在宏观室温经典气体的熵里，也藏着量子力学常数 $h$ 的指纹**。
3. **自带失效警报**：当 $T \to 0$ 时 $\lambda_T \to \infty$，导致 $V/(N\lambda_T^3) \to 0$，Sackur–Tetrode 公式竟给出 $S_{\mathrm{ST}} \to -\infty$，公然违背热力学第三定律与离散态熵的非负性（$S \ge 0$）。原因毫不含糊：低温下经典判据 $n\lambda_T^3 \ll 1$ 早已失效，气体必须切换到量子统计（第 12、14 章），届时熵将在 $T \to 0$ 时平滑归零。

### 6.2 Gibbs 混合佯谬

现在回头追问第 2 节埋下的伏笔：**如果在写配分函数时，按纯经典直觉把 $N$ 个气体分子视作可分辨的粒子，漏掉因子 $1/N!$，会发生什么灾难？**

若令 $Z_N^{\mathrm{dist}} = Z_1^N = (V/\lambda_T^3)^N$，按同样步骤算出的“朴素熵”为

$$S_{\mathrm{naive}}(T, V, N) = N k_B \left[\ln\left(\frac{V}{\lambda_T^3}\right) + \frac{3}{2}\right].$$

一眼就能看出它的致命缺陷——**破坏广延性**：把完全相同的两份系统并在一起时，$S_{\mathrm{naive}}(T, 2V, 2N) = 2 S_{\mathrm{naive}}(T, V, N) + 2 N k_B \ln 2 \neq 2 S_{\mathrm{naive}}(T, V, N)$！

为把这一数学病态转化为锋利的物理矛盾，考虑如下思想实验：一个总体积为 $2V$ 的绝热刚性箱被可抽拉隔板均分为左右两室（各体积 $V$），两室装有相同温度 $T$、相同粒子数 $N$（从而相同压强 $P$ 与数密度 $n = N/V$）的单原子理想气体。现在缓慢抽去隔板：

- **情形 A（不同种气体 $A$ 与 $B$）**：两种气体互不干扰，各自从体积 $V$ 自由膨胀到 $2V$。无论用 $S_{\mathrm{naive}}$ 还是 $S_{\mathrm{ST}}$，系统的总熵增都是真实的**混合熵（entropy of mixing）**：
  $$\Delta S_{\mathrm{mix}} = \Delta S_A + \Delta S_B = N k_B \ln\frac{2V}{V} + N k_B \ln\frac{2V}{V} = 2 N k_B \ln 2 \gt 0.$$
  这一熵增完全符合热力学：不同气体的混合是不可逆过程，原则上可借助对 $A, B$ 分别透过的半透膜提取出最大等温功 $W_{\max} = T\Delta S_{\mathrm{mix}} = 2 N k_B T \ln 2$。

- **情形 B（完全相同的同种气体 $A$ 与 $A$）**：抽去隔板后再插回原处，宏观热力学状态未发生任何变化，也不可能从中提取任何功，过程严格可逆，因此热力学第二定律强制要求 $\Delta S = 0$。
  - 若使用不含 $1/N!$ 的 $S_{\mathrm{naive}}$，却算出荒谬的非零熵增：
    $$\Delta S_{\mathrm{naive}} = S_{\mathrm{naive}}(T, 2V, 2N) - 2 S_{\mathrm{naive}}(T, V, N) = 2 N k_B \ln 2 \gt 0,$$
    这就是著名的 **Gibbs 佯谬（Gibbs paradox）**。
  - 若引入 $1/N!$ 采用 Sackur–Tetrode 公式 $S_{\mathrm{ST}}$，由于合并后数密度不变（$\frac{2V}{2N} = \frac{V}{N}$），熵变精确归零：
    $$\Delta S_{\mathrm{ST}} = 2 N k_B \left[\ln\left(\frac{2V}{2N\lambda_T^3}\right) + \frac{5}{2}\right] - 2 N k_B \left[\ln\left(\frac{V}{N\lambda_T^3}\right) + \frac{5}{2}\right] = 0.$$

### 6.3 $1/N!$ 的深层根源：量子全同粒子的不可分辨性

Gibbs 本人（1902）在量子力学诞生前就以广延性与“交换两个同类粒子不产生新物理态”的理由引入了 $1/N!$（称为“约化相空间”计数），但在纯经典力学框架内，这一操作总显得有点事后补救：经典粒子有连续可追踪的轨道，原则上总能给每个分子贴上“1 号、2 号”标签，交换两粒子明明对应 $6N$ 维相空间中两个不同的点，凭什么必须除以 $N!$？况且，若气体 $A$ 与 $B$ 的性质差异连续趋近于零，为什么 $\Delta S_{\mathrm{mix}}$ 会保持恒定 $2 N k_B \ln 2$ 直到两者完全相同那一刻才突然跳变为 $0$？

量子力学（见[量子力学书：全同粒子](../../quantum-mechanics/docs/05s-identical-particles.md)）给出了彻底的终极解答：

1. **态计数从根本上就不存在 $N!$ 重冗余**：
   设单粒子量子本征态以指标 $\alpha$ 标记、能量为 $\varepsilon_\alpha$。全同玻色子或全同费米子的多体希尔伯特空间被严格限制在全对称或全反对称子空间中——一个 $N$ 粒子多体量子态**仅由各单粒子态的占据数集合 $\{n_\alpha\}$（满足 $\sum_\alpha n_\alpha = N$）唯一确定**，根本没有“哪个粒子在哪个态”之说。因此真正的量子正则配分函数是对占据数构型的无重复求和：

   $$Z_N^{\mathrm{BE/FD}} = \sum_{\{n_\alpha\},\; \sum_\alpha n_\alpha = N} \exp\left(-\beta \sum_\alpha n_\alpha \varepsilon_\alpha\right).$$

2. **在非简并极限 $n\lambda_T^3 \ll 1$ 下自动涌现 $1/N!$**：
   将上式与无限制的有序求和 $Z_1^N = \sum_{\alpha_1, \dots, \alpha_N} e^{-\beta(\varepsilon_{\alpha_1} + \cdots + \varepsilon_{\alpha_N})}$ 比较：
   - 对所有粒子占据**互不相同**的单粒子态（全部 $n_\alpha \in \{0, 1\}$）的构型，有序求和中恰好把同一个无序集合重复计数了 $N!$ 次，而在全同量子体系中它只对应**唯一一个**多体态（一个全对称积和式或一个 Slater 行列式）；
   - 对存在多重占据（某个 $n_\alpha \ge 2$）的构型，费米子权重为 $0$（Pauli 不相容原理），玻色子权重为 $1$，而有序求和中对应 $N!/\prod_\alpha n_\alpha!$ 项，彼此不再是简单的 $N!$ 倍关系。

   然而在稀薄高温极限 $n\lambda_T^3 = N / Z_1 \ll 1$ 下，热可及的单粒子态数目 $Z_1$ 远多于粒子数 $N$，任意两个粒子恰好撞进同一量子态的概率仅为 $O(N/Z_1) = O(n\lambda_T^3) \ll 1$。因此多重占据构型对配分函数的贡献可忽略不计，**无论玻色子还是费米子，其精确量子配分函数都渐近收敛到同一个经典表达式**：

   $$\boxed{Z_N^{\mathrm{BE/FD}} \xrightarrow{\;n\lambda_T^3 \ll 1\;} \frac{1}{N!} \sum_{\alpha_1, \dots, \alpha_N} e^{-\beta(\varepsilon_{\alpha_1} + \cdots + \varepsilon_{\alpha_N})} = \frac{Z_1^N}{N!}.}$$

3. **为何“混合熵跳变”不再是佯谬**：
   在量子力学中，两个微观粒子种类之间不存在“连续渐变旋钮”——电子与电子严格全同（波函数必须反对称化），电子与 $\mu$ 子（或 $^3\mathrm{He}$ 与 $^4\mathrm{He}$）的内部态严格正交（可区分），两类粒子之间本来就是离散的非此即彼。补充一点概念辨析（Jaynes 等人的操作论视角）：对于胶体颗粒等宏观上彼此略有差异、但实验操作无法区分的经典粒子，只要所允许的宏观热力学操作对颗粒差异不敏感，其操作热力学熵同样不会测出混合熵；而对微观全同原子气体，量子不可分辨性不仅保证了宏观广延性，更精确预言了在 $n\lambda_T^3 \sim 1$ 附近 $1/N!$ 近似自身也会失效——届时玻色统计与费米统计将正式分道扬镳（见第 12 章）。

## 小结

本章用单原子经典理想气体贯通了正则系综的完整计算链，并清晰标定了经典统计力学的适用边界：

- **正则配分函数与经典边界**：$Z_N = \frac{1}{N!}(V/\lambda_T^3)^N$，$\lambda_T = h/\sqrt{2\pi m k_B T}$；一举推出 $PV = N k_B T$、$U = \frac{3}{2} N k_B T$ 与 $\mu = k_B T \ln(n\lambda_T^3)$，并确立非简并判据 $n\lambda_T^3 \ll 1$。
- **速度分布与泻流**：Maxwell–Boltzmann 速率分布 $f(v) \propto v^2 e^{-m v^2/(2k_B T)}$ 给出 $v_p \lt \bar{v} \lt v_{\mathrm{rms}}$，小孔泻流通量 $\Phi_N = \frac{1}{4} n \bar{v} = P/\sqrt{2\pi m k_B T}$ 且对高速分子有筛选效应。
- **均分定理及其量子崩溃**：广义能量均分定理 $\langle \xi_i \partial H / \partial \xi_j \rangle = \delta_{ij} k_B T$ 给出每个二次自由度 $\frac{1}{2} k_B T$，但在 $k_B T \lesssim \Delta E$ 时遭遇双原子分子热容冻结与黑体辐射紫外灾难的双重失败。
- **Sackur–Tetrode 熵与 Gibbs 佯谬**：$S_{\mathrm{ST}} = N k_B[\ln(V/(N\lambda_T^3)) + 5/2]$ 靠 $1/N!$ 恢复广延性并消除同种气体混合熵，而 $1/N!$ 与相格 $h^{3N}$ 实为量子力学全同粒子态计数在 $n\lambda_T^3 \ll 1$ 极限下的投影。

**通向下游的接口**：化学势 $\mu = k_B T \ln(n\lambda_T^3)$ 直接接入[第 10 章：巨正则系综与化学势](10-grand-canonical-ensemble.md)；量子简并条件 $n\lambda_T^3 \gtrsim 1$ 与 $1/N!$ 近似的失效通往第 12 章 Fermi–Dirac / Bose–Einstein 统计（逻辑地基见[量子力学书 9s](../../quantum-mechanics/docs/09s-fermi-dirac-derivation.md)）及[凝聚态书第 3 章](../../condensed-matter/docs/03-free-electron-gas.md)；黑体辐射紫外灾难的完整量子解决在第 13 章光子气体；维里定理则通往第 22 章相互作用经典气体的 virial 展开。

## 自检问题

**1.** 考虑体积 $V$、温度 $T$ 中由 $N$ 个无相互作用经典极相对论粒子组成的理想气体，单粒子能量–动量关系为 $\varepsilon(\mathbf{p}) = c\lvert \mathbf{p} \rvert$（静止质量可忽略）。
(a) 用正则配分函数计算 $Z_1(T, V)$、Helmholtz 自由能 $F(T, V, N)$、压强 $P(T, V, N)$、内能 $U$ 与定容热容 $C_V$；
(b) 用广义能量均分定理独立验证 $U = 3 N k_B T$，并求出该气体的定压热容 $C_P$ 与绝热指数 $\gamma = C_P / C_V$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 单粒子配分函数在三维动量空间用球坐标积分（令 $p = \lvert \mathbf{p} \rvert$，$x = \beta c p$）：

$$Z_1(T, V) = \frac{V}{h^3} \int_{\mathbb{R}^3} e^{-\beta c \lvert \mathbf{p} \rvert}\,\mathrm{d}^3 p = \frac{4\pi V}{h^3} \int_0^\infty p^2 e^{-\beta c p}\,\mathrm{d}p = \frac{4\pi V}{h^3 (\beta c)^3} \int_0^\infty x^2 e^{-x}\,\mathrm{d}x.$$

利用 $\int_0^\infty x^2 e^{-x}\,\mathrm{d}x = 2! = 2$，得

$$Z_1(T, V) = \frac{8\pi V}{(h c \beta)^3} = 8\pi V \left(\frac{k_B T}{h c}\right)^3.$$

由 $Z_N = Z_1^N / N!$ 与 Stirling 近似，自由能为

$$F(T, V, N) = -k_B T \ln Z_N = -N k_B T \left\{\ln\left[\frac{8\pi V}{N}\left(\frac{k_B T}{h c}\right)^3\right] + 1\right\}.$$

由此计算压强、内能与定容热容：

$$P = -\left(\frac{\partial F}{\partial V}\right)_{T, N} = \frac{N k_B T}{V},$$

$$U = -\left(\frac{\partial \ln Z_N}{\partial \beta}\right)_{V, N} = -\frac{\partial}{\partial \beta}\left(-3 N \ln\beta\right) = \frac{3N}{\beta} = 3 N k_B T,$$

$$C_V = \left(\frac{\partial U}{\partial T}\right)_{V, N} = 3 N k_B.$$

注意到状态方程仍满足 $PV = N k_B T$，但压强与能量密度 $u \equiv U/V$ 满足极相对论关系 $P = \frac{1}{3} u$（对比非相对论的 $P = \frac{2}{3} u$）。

**(b)** 单个粒子哈密顿量 $H_i = c\sqrt{p_{ix}^2 + p_{iy}^2 + p_{iz}^2}$。对粒子 $i$ 的三个动量分量分别应用广义能量均分定理 $\langle p_{i\alpha} \partial H / \partial p_{i\alpha} \rangle = k_B T$ 并求和：

$$\sum_{\alpha \in \{x,y,z\}} \left\langle p_{i\alpha} \frac{\partial H_i}{\partial p_{i\alpha}} \right\rangle = \sum_{\alpha \in \{x,y,z\}} \left\langle p_{i\alpha} \cdot c \frac{p_{i\alpha}}{\lvert \mathbf{p}_i \rvert} \right\rangle = \left\langle c \frac{\mathbf{p}_i^2}{\lvert \mathbf{p}_i \rvert} \right\rangle = \left\langle c\lvert \mathbf{p}_i \rvert \right\rangle = 3 k_B T.$$

对 $N$ 个粒子求和立得 $U = 3 N k_B T$。由焓 $H_{\mathrm{enth}} = U + PV = 3 N k_B T + N k_B T = 4 N k_B T$，得 $C_P = (\partial H_{\mathrm{enth}}/\partial T)_{P, N} = 4 N k_B$，故绝热指数

$$\gamma = \frac{C_P}{C_V} = \frac{4}{3}.$$

</details>

**2.** 温度为 $T$ 的单原子经典理想气体通过器壁小孔向真空泻流。
(a) 推导逸出分子束的归一化速率分布 $f_{\mathrm{beam}}(v)$，并计算其最概然速率 $v_{p,\mathrm{beam}}$ 与平均平动动能 $\langle \varepsilon \rangle_{\mathrm{beam}}$；
(b) 若容器绝热且没有气体补充，气体分子通过小孔持续泻流时，容器内剩余气体的温度会升高还是降低？假设内部碰撞足以维持准静态热平衡，导出剩余气体温度 $T$ 与剩余分子数 $N$ 的定量关系。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由第 3.3 节，速率在 $[v, v + \mathrm{d}v]$ 内的逸出通量贡献为 $\mathrm{d}\Phi_N(v) = \frac{1}{4} n v f(v)\,\mathrm{d}v$，总通量 $\Phi_N = \frac{1}{4} n \bar{v}$。两者之比即为逸出分子束的归一化速率分布：

$$f_{\mathrm{beam}}(v) = \frac{v f(v)}{\bar{v}} = \frac{v \cdot 4\pi \left(\frac{m}{2\pi k_B T}\right)^{3/2} v^2 e^{-m v^2/(2 k_B T)}}{\sqrt{\frac{8 k_B T}{\pi m}}} = \frac{1}{2}\left(\frac{m}{k_B T}\right)^2 v^3 \exp\left(-\frac{m v^2}{2 k_B T}\right).$$

验证归一化：作换元 $u \equiv \frac{m v^2}{2 k_B T}$，则 $\mathrm{d}u = \frac{m v}{k_B T}\,\mathrm{d}v$ 且 $v^3\,\mathrm{d}v = 2\left(\frac{k_B T}{m}\right)^2 u\,\mathrm{d}u$，故

$$\int_0^\infty f_{\mathrm{beam}}(v)\,\mathrm{d}v = \int_0^\infty u e^{-u}\,\mathrm{d}u = 1! = 1.$$

求最概然速率 $v_{p,\mathrm{beam}}$：令 $\frac{\mathrm{d}}{\mathrm{d}v}\left(v^3 e^{-m v^2/(2k_B T)}\right) = 0$，得 $3 v^2 - \frac{m}{k_B T} v^4 = 0$，即

$$v_{p,\mathrm{beam}} = \sqrt{\frac{3 k_B T}{m}} = v_{\mathrm{rms}} \gt v_p.$$

利用同一换元 $u = \frac{m v^2}{2 k_B T} = \frac{\varepsilon}{k_B T}$，直接算出逸出分子束的平均动能：

$$\langle \varepsilon \rangle_{\mathrm{beam}} = \int_0^\infty \frac{1}{2} m v^2 f_{\mathrm{beam}}(v)\,\mathrm{d}v = k_B T \int_0^\infty u^2 e^{-u}\,\mathrm{d}u = 2!\,k_B T = 2 k_B T.$$

可见逸出分子束比容器内气体（平均动能 $\frac{3}{2} k_B T$）“更热”，因为高速分子撞击小孔的速率正比于 $v$。

**(b)** 剩余气体温度会**降低**（蒸发冷却机制）。设某时刻容器内剩余分子数为 $N$、温度为 $T$，内能为 $U = \frac{3}{2} N k_B T$。当有 $\mathrm{d}N_{\mathrm{esc}} = -\mathrm{d}N \gt 0$ 个分子逸出到真空时，由于绝热且无外界做功，能量守恒要求容器内能的减少等于逸出分子带走的动能：

$$-\mathrm{d}U = \langle \varepsilon \rangle_{\mathrm{beam}}\,\mathrm{d}N_{\mathrm{esc}} = -2 k_B T\,\mathrm{d}N \implies \mathrm{d}U = 2 k_B T\,\mathrm{d}N.$$

另一方面对 $U = \frac{3}{2} N k_B T$ 取全微分：

$$\mathrm{d}U = \frac{3}{2} k_B T\,\mathrm{d}N + \frac{3}{2} N k_B\,\mathrm{d}T.$$

联立两式得

$$\frac{3}{2} N\,\mathrm{d}T = \left(2 - \frac{3}{2}\right) T\,\mathrm{d}N = \frac{1}{2} T\,\mathrm{d}N \implies \frac{\mathrm{d}T}{T} = \frac{1}{3}\frac{\mathrm{d}N}{N}.$$

积分即得定量关系

$$\frac{T}{T_0} = \left(\frac{N}{N_0}\right)^{1/3}.$$

由于 $N$ 不断减小，$T$ 严格下降：每个逃逸的分子都带走超出平均份额的 $\frac{1}{2} k_B T$ 额外能量，迫使留下的分子越变越冷。

</details>

**3.** 考虑置于均匀重力场 $g$ 中、处于温度 $T$ 热平衡的 $N$ 个无相互作用经典单原子分子组成的等温大气（位于底面积 $A$、高度 $z \in [0, \infty)$ 的半无限竖直柱体内，地面 $z = 0$ 为刚性壁），单粒子哈密顿量为 $H_1 = \frac{\mathbf{p}^2}{2m} + m g z$。
(a) 用广义能量均分定理计算单粒子平均重力势能 $\langle m g z \rangle$（请显式检查分部积分的上下边界项），并与直接由气压高度分布积分的结果对照；
(b) 写出该等温大气的总内能 $U$ 与热容 $C$，解释与无重力场理想气体的 $\frac{3}{2} N k_B$ 相比，多出来的那部分热容的物理来源。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 对高度坐标 $\xi_i = \xi_j = z \in [0, \infty)$ 应用广义能量均分定理的推导步骤：

$$\left\langle z \frac{\partial H_1}{\partial z} \right\rangle = \frac{1}{Z_1} \int \frac{\mathrm{d}^3 p\,\mathrm{d}x\,\mathrm{d}y}{h^3} \left(-\frac{1}{\beta}\right) \int_0^\infty z \frac{\partial}{\partial z}\left(e^{-\beta H_1}\right)\mathrm{d}z.$$

对 $z$ 分部积分：

$$\int_0^\infty z \frac{\partial}{\partial z}\left(e^{-\beta H_1}\right)\mathrm{d}z = \left[z e^{-\beta(\mathbf{p}^2/(2m) + m g z)}\right]_{z=0}^{z=\infty} - \int_0^\infty e^{-\beta H_1}\,\mathrm{d}z.$$

逐一检查两个边界：
- 上界 $z \to \infty$：指数衰减快于线性增长，$\lim_{z\to\infty} z e^{-\beta m g z} = 0$；
- 下界 $z = 0$：虽然 $e^{-\beta H_1}\rvert_{z=0} \neq 0$，但被积因子 $z$ 本身在 $z = 0$ 处为零，故下边界项也精确为零！

于是边界项消失，立刻得到

$$\left\langle z \frac{\partial H_1}{\partial z} \right\rangle = \langle m g z \rangle = \frac{1}{\beta} = k_B T.$$

直接验证：单粒子高度概率密度为 $P(z) = \frac{e^{-\beta m g z}}{\int_0^\infty e^{-\beta m g z'}\,\mathrm{d}z'} = \beta m g e^{-\beta m g z}$（即气压高度公式），其平均高度 $\langle z \rangle = \int_0^\infty z (\beta m g) e^{-\beta m g z}\,\mathrm{d}z = \frac{1}{\beta m g} = \frac{k_B T}{m g}$，因而 $\langle m g z \rangle = k_B T$，完全一致。这也印证了线性势能（$\alpha = 1$）贡献 $\frac{1}{\alpha} k_B T = k_B T$ 而非 $\frac{1}{2} k_B T$。

**(b)** 结合三个平动动能二次自由度，每分子总平均能量为 $\langle H_1 \rangle = \frac{3}{2} k_B T + k_B T = \frac{5}{2} k_B T$，故系统总内能与热容为

$$U = \frac{5}{2} N k_B T, \qquad C = \left(\frac{\partial U}{\partial T}\right)_A = \frac{5}{2} N k_B.$$

多出来的 $N k_B$ 热容的物理来源十分清晰：当等温大气受热升温 $\mathrm{d}T$ 时，除分子热运动动能增加 $\frac{3}{2} N k_B\,\mathrm{d}T$ 外，大气标高 $h_s = k_B T / (m g)$ 随之向上膨胀，整个气柱的重心高度 $\langle z \rangle = h_s$ 抬升 $\mathrm{d}\langle z \rangle = \frac{k_B}{m g}\,\mathrm{d}T$，克服重力所增加的势能恰好是 $N m g\,\mathrm{d}\langle z \rangle = N k_B\,\mathrm{d}T$（在固定重力压强分布下，这与理想气体等压膨胀对外做功导致 $C_P - C_V = N k_B$ 具有完全相同的物理机制）。

</details>

**4.** 已知氮气分子（$\mathrm{N}_2$）的振动特征温度 $\Theta_{\mathrm{vib}} \equiv \hbar\omega/k_B \approx 3350\,\mathrm{K}$，转动特征温度 $\Theta_{\mathrm{rot}} \equiv \hbar^2/(2Ik_B) \approx 2.88\,\mathrm{K}$。
(a) 从量子谐振子配分函数出发，证明 $N$ 个双原子分子的振动热容可写为
$$C_{V,\mathrm{vib}}(T) = N k_B \left[\frac{\Theta_{\mathrm{vib}}/(2T)}{\sinh\left(\Theta_{\mathrm{vib}}/(2T)\right)}\right]^2,$$
并分别导出高温极限（$T \gg \Theta_{\mathrm{vib}}$）精确至次领头阶 $O((\Theta_{\mathrm{vib}}/T)^2)$ 的展开式与低温极限（$T \ll \Theta_{\mathrm{vib}}$）的领头渐近式；
(b) 数值估算室温 $T = 300\,\mathrm{K}$ 时 $\mathrm{N}_2$ 的振动热容贡献 $C_{V,\mathrm{vib}}/(N k_B)$，说明为何室温下干燥空气的摩尔定容热容极为接近 $\frac{5}{2} R$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 令无量纲变量 $x \equiv \beta\hbar\omega = \Theta_{\mathrm{vib}} / T$。单分子振动配分函数为

$$Z_{\mathrm{vib}} = \sum_{n=0}^{\infty} e^{-(n + 1/2)x} = \frac{e^{-x/2}}{1 - e^{-x}} = \frac{1}{2\sinh(x/2)}.$$

$N$ 个分子的振动内能为

$$U_{\mathrm{vib}} = -N\frac{\partial \ln Z_{\mathrm{vib}}}{\partial \beta} = N\hbar\omega\frac{\partial}{\partial x}\ln\left(2\sinh\frac{x}{2}\right) = \frac{1}{2} N\hbar\omega \coth\frac{x}{2}.$$

利用 $\frac{\partial x}{\partial T} = -\frac{\Theta_{\mathrm{vib}}}{T^2} = -\frac{x}{T}$ 与 $\frac{\mathrm{d}}{\mathrm{d}u}\coth u = -\frac{1}{\sinh^2 u}$，求得振动热容：

$$C_{V,\mathrm{vib}} = \left(\frac{\partial U_{\mathrm{vib}}}{\partial T}\right)_V = \frac{1}{2} N\hbar\omega \left(-\frac{1}{2\sinh^2(x/2)}\right)\left(-\frac{x}{T}\right) = N k_B \left[\frac{x/2}{\sinh(x/2)}\right]^2.$$

- **高温极限**（$x = \Theta_{\mathrm{vib}}/T \ll 1$）：利用 $\sinh u = u + \frac{u^3}{6} + O(u^5)$，对 $u = x/2$ 展开：
  $$\frac{u}{\sinh u} = \frac{1}{1 + u^2/6 + O(u^4)} = 1 - \frac{u^2}{6} + O(u^4) \implies \left(\frac{u}{\sinh u}\right)^2 = 1 - \frac{u^2}{3} + O(u^4).$$
  代回 $u = \Theta_{\mathrm{vib}}/(2T)$，得
  $$C_{V,\mathrm{vib}}(T) = N k_B \left[1 - \frac{1}{12}\left(\frac{\Theta_{\mathrm{vib}}}{T}\right)^2 + O\left(\left(\frac{\Theta_{\mathrm{vib}}}{T}\right)^4\right)\right].$$
  可见量子振动热容总是从**下方**渐近趋近经典能量均分值 $N k_B$。

- **低温极限**（$x = \Theta_{\mathrm{vib}}/T \gg 1$）：$\sinh(x/2) = \frac{1}{2} e^{x/2}(1 - e^{-x}) \approx \frac{1}{2} e^{x/2}$，故
  $$C_{V,\mathrm{vib}}(T) \approx N k_B \left(\frac{\Theta_{\mathrm{vib}}}{T}\right)^2 e^{-\Theta_{\mathrm{vib}}/T}.$$

**(b)** 在室温 $T = 300\,\mathrm{K}$ 下：
- 对转动自由度，$\Theta_{\mathrm{rot}}/T = 2.88 / 300 \approx 9.6\times 10^{-3} \ll 1$，两个转动自由度早已完全解冻，充分贡献经典值 $N k_B$；
- 对振动自由度，$x = \Theta_{\mathrm{vib}}/T = 3350 / 300 \approx 11.17 \gg 1$，使用低温渐近式：
  $$x^2 \approx 124.7, \qquad e^{-11.17} = 10^{-11.17 / \ln 10} \approx 10^{-4.85} \approx 1.41 \times 10^{-5},$$
  因此
  $$\frac{C_{V,\mathrm{vib}}}{N k_B} \approx 124.7 \times 1.41 \times 10^{-5} \approx 1.76 \times 10^{-3}.$$

振动贡献不足千分之二！空气主要成分为 $\mathrm{N}_2$（约 $78\%$）与 $\mathrm{O}_2$（约 $21\%$，$\Theta_{\mathrm{vib}} \approx 2270\,\mathrm{K}$，室温贡献也仅约 $2.9\%$），故室温下空气总定容热容主要由 3 个平动与 2 个转动自由度提供，摩尔定容热容极为接近 $\frac{5}{2} R$。

</details>

**5.** 将 Gibbs 混合思想实验推广到不等体积、不等粒子数情形：绝热刚性箱被隔板分为体积 $V_1, V_2$ 两室，初态分别装有相同温度 $T$ 的 $N_1, N_2$ 个单原子理想气体分子（初态压强不一定相等）。设总体积 $V = V_1 + V_2$，总粒子数 $N = N_1 + N_2$。
(a) 抽去隔板达到平衡后，分别用 Sackur–Tetrode 公式计算两室装有**不同种气体**与**同种气体**时的总熵变 $\Delta S_{\mathrm{diff}}$ 与 $\Delta S_{\mathrm{same}}$；
(b) 证明 $\Delta S_{\mathrm{same}} \ge 0$，且等号成立的充要条件是两室初态数密度（即压强）相等 $N_1/V_1 = N_2/V_2$，同时写出 $\Delta S_{\mathrm{diff}} - \Delta S_{\mathrm{same}}$ 并说明其物理意义；
(c) 仅凭量子离散态熵必然非负的要求 $S_{\mathrm{ST}} \ge 0$，求 Sackur–Tetrode 公式必然彻底崩溃的 $n\lambda_T^3$ 阈值。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 理想气体总内能仅取决于温度：$U = \frac{3}{2}(N_1 + N_2) k_B T$。由于箱体绝热且无外界做功，抽去隔板前后总内能守恒，因此平衡后的末态温度仍为 $T$，热德布罗意波长 $\lambda_T$ 保持不变。

- **不同种气体**：两种气体互不干扰地分别从 $V_1, V_2$ 等温膨胀至总体积 $V$，由 Sackur–Tetrode 公式（各物种粒子数 $N_1, N_2$ 各自守恒）：
  $$\Delta S_{\mathrm{diff}} = \left[S_{\mathrm{ST}}(T, V, N_1) - S_{\mathrm{ST}}(T, V_1, N_1)\right] + \left[S_{\mathrm{ST}}(T, V, N_2) - S_{\mathrm{ST}}(T, V_2, N_2)\right] = N_1 k_B \ln\frac{V}{V_1} + N_2 k_B \ln\frac{V}{V_2}.$$

- **同种气体**：末态是 $(T, V, N)$ 的单一全同气体，故
  $$\Delta S_{\mathrm{same}} = S_{\mathrm{ST}}(T, V, N) - S_{\mathrm{ST}}(T, V_1, N_1) - S_{\mathrm{ST}}(T, V_2, N_2).$$
  由于 $N = N_1 + N_2$，三项中的 $\left(\frac{5}{2} - \ln\lambda_T^3\right)$ 项精确抵消，留下
  $$\Delta S_{\mathrm{same}} = k_B \left[N \ln\frac{V}{N} - N_1 \ln\frac{V_1}{N_1} - N_2 \ln\frac{V_2}{N_2}\right] = k_B \left[N_1 \ln\frac{n_1}{\bar{n}} + N_2 \ln\frac{n_2}{\bar{n}}\right],$$
  其中 $n_1 \equiv N_1/V_1$、$n_2 \equiv N_2/V_2$ 为两室初态数密度，$\bar{n} \equiv N/V$ 为末态均匀数密度。

**(b)** 引入体积分数 $w_1 \equiv V_1/V \gt 0$、$w_2 \equiv V_2/V \gt 0$（满足 $w_1 + w_2 = 1$），显然 $\bar{n} = w_1 n_1 + w_2 n_2$。把 $\Delta S_{\mathrm{same}}$ 除以 $V k_B$ 改写为

$$\frac{\Delta S_{\mathrm{same}}}{V k_B} = w_1 n_1 \ln n_1 + w_2 n_2 \ln n_2 - \bar{n} \ln \bar{n}.$$

考察函数 $\phi(x) \equiv x\ln x$（$x \gt 0$），其二阶导数 $\phi''(x) = 1/x \gt 0$，故 $\phi(x)$ 在 $(0, \infty)$ 上**严格凸**。由 Jensen 不等式：

$$w_1 \phi(n_1) + w_2 \phi(n_2) \ge \phi(w_1 n_1 + w_2 n_2) = \phi(\bar{n}),$$

从而立得 $\Delta S_{\mathrm{same}} \ge 0$。因 $\phi$ 严格凸，等号成立当且仅当 $n_1 = n_2$，即 $N_1/V_1 = N_2/V_2$（等温条件下等价于初态压强相等 $P_1 = P_2$）。只要初态存在压差，即便同种气体也会因高压室向低压室的不可逆自由膨胀而产生正熵增。

将两式相减，记摩尔分数 $x_i \equiv N_i / N$（$x_1 + x_2 = 1$）：

$$\Delta S_{\mathrm{diff}} - \Delta S_{\mathrm{same}} = k_B\left(N_1 \ln\frac{N}{N_1} + N_2 \ln\frac{N}{N_2}\right) = -N k_B (x_1 \ln x_1 + x_2 \ln x_2) \gt 0.$$

这一差值恰好是与初态压差无关的**纯粹混合熵**（香农熵形式）：不同种气体混合的总熵变自然分解为“压强均衡引起的熵增 $\Delta S_{\mathrm{same}}$”与“可区分组分相互扩散引起的纯粹混合熵”之和。

**(c)** Sackur–Tetrode 熵非负要求

$$S_{\mathrm{ST}} = N k_B \left[\ln\left(\frac{1}{n\lambda_T^3}\right) + \frac{5}{2}\right] \ge 0 \iff -\ln(n\lambda_T^3) + \frac{5}{2} \ge 0 \iff n\lambda_T^3 \le e^{5/2} \approx 12.18.$$

因此一旦 $n\lambda_T^3 \gt e^{5/2} \approx 12.2$，Sackur–Tetrode 公式就会给出物理上荒谬的**负熵**，宣告经典理想气体模型彻底崩溃（实际上当 $n\lambda_T^3 \sim 1$ 时量子简并修正就已达到 $O(1)$ 量级）。

</details>

## 参考

- D. V. Schroeder, *An Introduction to Thermal Physics* (Addison-Wesley, 2000), Sec. 1.3 (equipartition), Sec. 2.5–2.6 (Sackur–Tetrode & ideal gas), Sec. 6.2–6.7 (rotational/vibrational partition functions, Maxwell speed distribution, ideal gas & Gibbs paradox).
- R. K. Pathria & P. D. Beale, *Statistical Mechanics*, 4th ed. (Academic Press, 2021), Sec. 1.5 (Gibbs paradox), Sec. 3.5–3.7 (classical ideal gas, equipartition & virial theorem, Sackur–Tetrode).
- M. Kardar, *Statistical Physics of Particles* (Cambridge University Press, 2007), Sec. 4.2 & 4.6 (canonical ideal gas, equipartition, Gibbs paradox).
- E. T. Jaynes, "The Gibbs Paradox", in *Maximum Entropy and Bayesian Methods*, ed. C. R. Smith et al. (Kluwer, 1992), pp. 1–22.
- 本仓库上下游关联：[热力学与统计力学目录](../README.md)；[第 6 章：概率与计数](06-probability-and-counting.md)；[第 8 章：正则系综](08-canonical-ensemble.md)；[第 10 章：巨正则系综与化学势](10-grand-canonical-ensemble.md)；[量子力学书：全同粒子](../../quantum-mechanics/docs/05s-identical-particles.md)；[量子力学书 9s：Fermi–Dirac 分布的逻辑地基](../../quantum-mechanics/docs/09s-fermi-dirac-derivation.md)；[凝聚态物理导论第 2 章：晶格振动与声子](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)；[凝聚态物理导论第 3 章：自由电子气](../../condensed-matter/docs/03-free-electron-gas.md)。
