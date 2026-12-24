# Bose–Einstein 凝聚：凝聚温度、宏观占据与序参量图像

> 路线图位置：第 2 部分（统计力学基础）· 第 14 章
> 前置知识：[第 10 章](10-grand-canonical-ensemble.md)（巨正则系综、逸度 $z = e^{\beta\mu}$ 与涨落–压缩率定理）、[第 12 章](12-quantum-statistics.md)（Bose–Einstein 分布与热 de Broglie 波长 $\lambda_T$）、[第 13 章](13-photon-gas-blackbody.md)（光子气体的 $\mu = 0$ 物理机制与 Riemann $\zeta$ 积分）。
> 学习目标：厘清粒子数守恒理想玻色气体与光子气体的根本差别及 $\mu \le 0$ 约束；掌握连续态密度积分近似为何在低温下失效以及宏观基态分离 $N = N_0 + N_{\mathrm{ex}}$ 的处理；完整推导三维理想玻色气体的凝聚临界温度 $T_c$ 与宏观占据分数 $N_0/N = 1 - (T/T_c)^{3/2}$；推导凝聚相中的压强平台、等温压缩率发散与热容 $C_V(T)$ 在 $T_c$ 处的尖峰奇异性；从红外积分发散证明空间维度 $d \le 2$ 自由空间无有限温 BEC，并说明二维谐振子势阱如何改变态密度从而恢复凝聚；建立动量空间凝聚、宏观波函数与 $U(1)$ 对称性自发破缺序参量的物理图像，并对比稀释冷原子气体与强相互作用超流 $^4\mathrm{He}$。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**当粒子数守恒的理想玻色气体被冷却到热 de Broglie 波长 $\lambda_T$ 超过平均粒子间距时，化学势被无退路地逼向基态能级 $\mu \to 0^-$，三维空间中全部激发态的粒子容量达到一个有限上限 $N_{\mathrm{ex}}^{\max} = (V/\lambda_T^3)\zeta(3/2)$——多余的粒子无处可去，被迫如雪崩般跌落到唯一的零动量基态 $\vec{p} = \vec{0}$，形成无需任何粒子间吸引、纯由量子交换统计驱动的动量空间相变（Bose–Einstein 凝聚），并诞生出破缺 $U(1)$ 相位对称性的宏观量子波函数序参量。**

## 2. 粒子数守恒 vs 光子气体：为何 $\mu$ 必须满足 $\mu \le 0$

### 2.1 两种玻色气体的本质分水岭

在[第 13 章](13-photon-gas-blackbody.md)中，黑体空腔里的光子也是玻色子，却从未发生过 Bose–Einstein 凝聚（BEC）。冷却空腔时，光子只是越来越少（$N \propto T^3 \to 0$），并无任何"凝聚态"出现。原因在于一条看似平淡却决定命运的守恒律：

- **光子气体（粒子数不守恒）**：空腔壁可以自由发射和吸收光子，总光子数 $N$ 是由热平衡自动决定的自由变量，极小化 Helmholtz 自由能给出的平衡条件是 $\mu = (\partial F/\partial N)_{T,V} \equiv 0$ 恒成立。降温时系统只需把多余的光子"吃回"腔壁即可。
- **有质量理想玻色气体（粒子数严格守恒）**：对于 $^4\mathrm{He}$、$^{87}\mathrm{Rb}$、$^{23}\mathrm{Na}$ 等非相对论原子（$k_B T \ll m c^2$），体系中的原子既不能凭空湮灭，也不能被容器壁吸收。总粒子数 $N$ 是一个不可违背的硬约束，化学势 $\mu(T, n)$ 不再恒为零，而是必须由粒子数方程隐式确定：

$$N = \sum_{\vec{k}} \langle n_{\vec{k}}\rangle = \sum_{\vec{k}} \frac{1}{e^{\beta(\varepsilon_{\vec{k}} - \mu)} - 1}.$$

### 2.2 化学势的上限：$\mu \le \varepsilon_0 = 0$

考虑体积为 $V = L^3$ 的三维立方盒中 $N$ 个无自旋（$g_s = 1$；若自旋简并度为 $g_s = 2s + 1$，后文所有态密度与 $V/\lambda_T^3$ 乘以 $g_s$ 即可）无相互作用玻色子。取周期边界条件，单粒子动量量子化为 $\vec{p} = \frac{2\pi\hbar}{L}\vec{n}$（$\vec{n} \in \mathbb{Z}^3$），能量为

$$\varepsilon_{\vec{p}} = \frac{\vec{p}^2}{2m} \ge 0,$$

其中最低单粒子能级（基态）为 $\vec{p} = \vec{0}$，能量 $\varepsilon_0 = 0$（若取硬壁边界条件，$\varepsilon_0 = \frac{3\pi^2\hbar^2}{2mL^2} \to 0$，将能量零点平移至 $\varepsilon_0$ 后结论完全相同）。

对每一个单粒子态 $\vec{k}$，平均占据数 $\langle n_{\vec{k}}\rangle$ 必须非负。考察能量最低的基态 $\varepsilon_0 = 0$：

$$N_0 \equiv \langle n_0\rangle = \frac{1}{e^{-\beta\mu} - 1} = \frac{z}{1 - z} \ge 0,$$

其中 $z \equiv e^{\beta\mu} \gt 0$ 是逸度。若一旦出现 $\mu \gt \varepsilon_0 = 0$（即 $z \gt 1$），分母 $e^{-\beta\mu} - 1 \lt 0$ 将给出荒谬的**负占据数**（在巨配分函数 $\mathcal{Z}_0 = \sum_{n_0=0}^\infty z^{n_0}$ 的推导中，几何级数收敛也严格要求 $z \lt 1$）。因此，对任何有限粒子数 $N$，化学势与逸度必须严格受限于

$$\boxed{\;\mu \lt \varepsilon_0 = 0 \quad \Longleftrightarrow \quad 0 \lt z \lt 1\;}$$

在热力学极限 $N \to \infty$ 下，允许 $\mu \to 0^-$（$z \to 1^-$）。

### 2.3 降温时化学势的演化困境

在固定数密度 $n \equiv N/V$ 下，追踪化学势 $\mu(T)$ 随温度下降的轨迹：

1. **高温经典极限（$n\lambda_T^3 \ll 1$）**：热 de Broglie 波长

$$\lambda_T \equiv \sqrt{\frac{2\pi\hbar^2}{m k_B T}} = \frac{h}{\sqrt{2\pi m k_B T}}$$

远小于平均粒子间距 $n^{-1/3}$。由[第 10 章](10-grand-canonical-ensemble.md)经典理想气体结果，$z \simeq n\lambda_T^3 \ll 1$，$\mu \simeq k_B T \ln(n\lambda_T^3) \ll 0$，是一个绝对值很大的负数。
2. **持续降温**：随 $T$ 降低，单粒子态的平均热占据倾向下降；为了维持总粒子数 $N$ 不变，逸度 $z$ 必须单调增大、$\mu$ 必须单调升高并逼近天花板 $0^-$。

一个尖锐的问题随之浮现：**当 $\mu$ 在某个有限温度就撞上天花板 $0^-$ 之后，继续降温时粒子数方程该如何维持？**

## 3. 积分近似的失效、宏观基态分离与凝聚临界温度

### 3.1 连续态密度积分近似为何突然失灵

在常规统计计算中，我们习惯将动量空间离散求和替换为连续积分 $\sum_{\vec{k}} \to \int_0^\infty g(\varepsilon)\,\mathrm{d}\varepsilon$。对于三维无自旋自由粒子，单粒子态密度为

$$g(\varepsilon) = \frac{V}{(2\pi)^3}\cdot 4\pi k^2\frac{\mathrm{d}k}{\mathrm{d}\varepsilon} = \frac{V}{4\pi^2}\left(\frac{2m}{\hbar^2}\right)^{3/2}\varepsilon^{1/2}.$$

如果盲目把全部粒子数都写成这个积分，就会得到

$$N_{\text{naive}} = \int_0^\infty \frac{g(\varepsilon)\,\mathrm{d}\varepsilon}{z^{-1}e^{\beta\varepsilon} - 1} = \frac{V}{4\pi^2}\left(\frac{2m k_B T}{\hbar^2}\right)^{3/2} \int_0^\infty \frac{x^{1/2}\,\mathrm{d}x}{z^{-1}e^x - 1},$$

其中做了无量纲换元 $x \equiv \beta\varepsilon$。引入标准的**玻色–爱因斯坦函数**（多重对数函数 $\mathrm{Li}_\nu(z)$）：

$$g_\nu(z) \equiv \frac{1}{\Gamma(\nu)} \int_0^\infty \frac{x^{\nu - 1}\,\mathrm{d}x}{z^{-1}e^x - 1} = \sum_{\ell=1}^{\infty} \frac{z^\ell}{\ell^\nu} \qquad (0 \lt z \le 1,\; \nu \gt 0).$$

利用 $\Gamma(3/2) = \frac{\sqrt{\pi}}{2}$ 化简前置因子：

$$\frac{V}{4\pi^2}\left(\frac{2m k_B T}{\hbar^2}\right)^{3/2} \Gamma(3/2) = V\left(\frac{m k_B T}{2\pi\hbar^2}\right)^{3/2} = \frac{V}{\lambda_T^3},$$

于是天真积分给出 $N_{\text{naive}} = \frac{V}{\lambda_T^3} g_{3/2}(z)$。由于 $g_{3/2}(z)$ 是 $z \in (0, 1]$ 上的严格递增函数，它在 $z = 1$ 处达到**有限最大值**：

$$g_{3/2}(1) = \sum_{\ell=1}^{\infty} \frac{1}{\ell^{3/2}} = \zeta(3/2) \approx 2.612.$$

矛盾立刻爆发：当温度低到使 $\frac{V}{\lambda_T^3}\zeta(3/2) \lt N$ 时，方程 $N = \frac{V}{\lambda_T^3}g_{3/2}(z)$ 在合法区间 $z \in (0, 1]$ 内**彻底无解**！

**数学症结一目了然**：三维态密度 $g(\varepsilon) \propto \varepsilon^{1/2}$ 在 $\varepsilon = 0$ 处为零，因此连续积分把基态 $\varepsilon_0 = 0$ 的权重直接抹成了零。在高温下，每个单粒子态只容纳 $\mathcal{O}(1)$ 个粒子，丢掉一个基态对 $N \sim 10^{23}$ 毫无影响；但当 $z \to 1^-$ 时，基态占据数 $N_0 = \frac{z}{1 - z}$ 可以随 $1 - z \sim \mathcal{O}(1/N)$ 暴涨到 $\mathcal{O}(N)$ 量级，形成一个 $\varepsilon = 0$ 处的宏观 $\delta$ 峰，连续积分正是把这个藏了宏观数量粒子的"抽屉"漏算了。

**为什么只需分离基态、不必分离第一激发态？** 检验第一激发态 $\varepsilon_1 = \frac{(2\pi\hbar)^2}{2m L^2} = \frac{2\pi^2\hbar^2}{m V^{2/3}}$：即使把 $\mu$ 压到极限 $0^-$，其占据数也至多为

$$\langle n_1\rangle \le \frac{1}{e^{\beta\varepsilon_1} - 1} \simeq \frac{k_B T}{\varepsilon_1} = \frac{m k_B T}{2\pi^2\hbar^2} V^{2/3} = \frac{V^{2/3}}{\pi \lambda_T^2} = \mathcal{O}(N^{2/3}).$$

在热力学极限（$N, V \to \infty$ 而 $n = N/V$ 固定）下，$\langle n_1\rangle / N = \mathcal{O}(N^{-1/3}) \to 0$。唯有严格处于 $\varepsilon_0 = 0$ 的基态能够容纳宏观比例 $\mathcal{O}(1)$ 的粒子，全部激发态之和仍可无误差地用连续积分表示。

### 3.2 宏观基态分离与临界温度 $T_c$

按照 Einstein（1925）的处理，将总粒子数显式拆分为**基态（凝聚体）粒子数** $N_0$ 与**全部激发态（热云）粒子数** $N_{\mathrm{ex}}$ 两部分：

$$N = N_0 + N_{\mathrm{ex}} = \frac{z}{1 - z} + \frac{V}{\lambda_T^3}\,g_{3/2}(z).$$

在给定 $(T, V)$ 下，激发态所能容纳的粒子数存在一个不可逾越的物理上限（在 $z \to 1^-$ 时取到）：

$$N_{\mathrm{ex}}^{\max}(T, V) = \frac{V}{\lambda_T^3}\,\zeta(3/2), \qquad \zeta(3/2) \approx 2.612.$$

当 $N \le N_{\mathrm{ex}}^{\max}(T, V)$（高温或低密度）时，全部粒子均可安放在激发态中，逸度严格小于 $1$，基态占据数 $N_0 = \frac{z}{1-z} = \mathcal{O}(1)$，凝聚分数 $N_0/N \to 0$。

临界点发生在激发态恰好饱和的时刻 $N = N_{\mathrm{ex}}^{\max}(T_c, V)$，即

$$\boxed{\;n\lambda_{T_c}^3 = \zeta(3/2) \approx 2.612\;}$$

这一无量纲判据给出了极清晰的量子物理图像：凝聚恰好发生在热 de Broglie 波长与平均粒子间距 $d \equiv n^{-1/3}$ 相当之时（$\lambda_{T_c} = [\zeta(3/2)]^{1/3} d \approx 1.377\,d$）——相邻玻色子的物质波包开始全面交叠，全同粒子的对称交换效应接管整个宏观系统。

将 $\lambda_{T_c} = \sqrt{2\pi\hbar^2/(m k_B T_c)}$ 代入上式解出 $k_B T_c$，即得三维自由理想玻色气体的**Bose–Einstein 凝聚临界温度**：

$$\boxed{\;k_B T_c = \frac{2\pi\hbar^2}{m}\left(\frac{n}{\zeta(3/2)}\right)^{2/3}\;}$$

（若粒子有自旋简并度 $g_s$，上式中的 $n$ 替换为 $n/g_s$。）

### 3.3 宏观占据与化学势的"钉扎"

当温度降至 $T \lt T_c$ 时，激发态的容量继续随 $T^{3/2}$ 萎缩：

$$N_{\mathrm{ex}}(T) = \frac{V}{\lambda_T^3}\,\zeta(3/2) = N\left(\frac{T}{T_c}\right)^{3/2}.$$

多出来的粒子只能全部涌入 $\vec{p} = \vec{0}$ 基态，从而产生宏观占据：

$$\boxed{\;\frac{N_0}{N} = 1 - \left(\frac{T}{T_c}\right)^{3/2} \qquad (T \le T_c)\;}$$

相应地，逸度与化学势在 $T \lt T_c$ 整个温区内被**钉扎**在临界边界的微观邻域内：由 $N_0 = \frac{z}{1 - z}$ 反解得

$$z = \frac{N_0}{N_0 + 1} = 1 - \frac{1}{N_0 + 1} \simeq 1 - \frac{1}{N_0}, \qquad \mu = k_B T \ln z \simeq -\frac{k_B T}{N_0} = -\mathcal{O}\!\left(\frac{k_B T}{N}\right).$$

在 $N \sim 10^{23}$ 的热力学极限下，$\mu$ 在整个凝聚相 $0 \le T \le T_c$ 恒为零，而在 $T \gt T_c$ 时平滑地降为负值（且在 $T_c^+$ 处按 $(T - T_c)^2$ 趋零，详见自检第 3 题）。

**量级检验**：
- **液态 $^4\mathrm{He}$**：取 $m \approx 6.65\times 10^{-27}\,\mathrm{kg}$、数密度 $n \approx 2.18\times 10^{28}\,\mathrm{m}^{-3}$，代入理想公式得 $T_c \approx 3.13\,\mathrm{K}$。实验上液 $^4\mathrm{He}$ 的超流 $\lambda$ 相变温度为 $T_\lambda \approx 2.17\,\mathrm{K}$——尽管液氦是强相互作用液体，理想玻色模型竟然一举命中同一量级，这是 1938 年 F. London 认定超流 $^4\mathrm{He}$ 本质源于 BEC 的决定性线索。
- **超冷稀薄原子气体（$^{87}\mathrm{Rb}$）**：在磁光阱中 $n \sim 10^{19}\,\mathrm{m}^{-3}$、$m \approx 87\,\mathrm{u}$，理想公式给出 $T_c \sim 100\,\mathrm{nK}$ 量级，与 1995 年 JILA 与 MIT 实验在百纳开尔文实现冷原子 BEC 完全吻合。

## 4. 凝聚态的热力学奇异性：压强平台、发散压缩率与热容尖峰

### 4.1 巨势、压强与内能：凝聚体不产生压强

从巨正则系综（[第 10 章](10-grand-canonical-ensemble.md)）出发，理想玻色气体的巨势为

$$\Phi_G(T, V, \mu) = -PV = k_B T \sum_{\vec{k}} \ln\!\left(1 - z e^{-\beta\varepsilon_{\vec{k}}}\right).$$

同样把基态 $\varepsilon_0 = 0$ 单独拆出，激发态化为连续积分：

$$-PV = k_B T \ln(1 - z) + k_B T \int_0^\infty g(\varepsilon)\ln\!\left(1 - z e^{-\beta\varepsilon}\right)\mathrm{d}\varepsilon.$$

对第二项利用 $g(\varepsilon) = C\varepsilon^{1/2}$ 做分部积分（原函数 $\frac{2}{3}C\varepsilon^{3/2}$，边界项在 $\varepsilon = 0$ 与 $\varepsilon \to \infty$ 均消失）：

$$\int_0^\infty C\varepsilon^{1/2}\ln\!\left(1 - z e^{-\beta\varepsilon}\right)\mathrm{d}\varepsilon = -\frac{2}{3}\beta \int_0^\infty \frac{C\varepsilon^{3/2}}{z^{-1}e^{\beta\varepsilon} - 1}\,\mathrm{d}\varepsilon = -\frac{2}{3}\beta U,$$

其中 $U$ 是系统的总内能（基态能量 $\varepsilon_0 = 0$ 对内能无贡献）：

$$U = \int_0^\infty \frac{\varepsilon\,g(\varepsilon)\,\mathrm{d}\varepsilon}{z^{-1}e^{\beta\varepsilon} - 1} = \frac{3}{2} k_B T \frac{V}{\lambda_T^3}\,g_{5/2}(z),$$

这里用到了 $\Gamma(5/2) = \frac{3}{2}\Gamma(3/2) = \frac{3\sqrt{\pi}}{4}$。代回巨势得

$$P = -\frac{k_B T}{V}\ln(1 - z) + \frac{k_B T}{\lambda_T^3}\,g_{5/2}(z).$$

检验基态对压强的贡献 $P_0 \equiv -\frac{k_B T}{V}\ln(1 - z)$：即使在深度凝聚相 $N_0 = \mathcal{O}(N)$，仍有 $1 - z \simeq 1/N_0$，于是

$$P_0 \simeq \frac{k_B T}{V}\ln N_0 \sim \frac{\ln N}{N}\cdot n k_B T \xrightarrow{N,V\to\infty} 0.$$

**物理图像极为直观**：凝聚在 $\vec{p} = \vec{0}$ 基态的粒子动量为零，既不撞击器壁也不传递动量，因此**对压强与内能的贡献严格为零**！全部压强与内能都只由处于激发态的热云承载。于是在热力学极限下，无论在 $T_c$ 之上还是之下，精确关系

$$P V = \frac{2}{3} U, \qquad P = \frac{k_B T}{\lambda_T^3}\,g_{5/2}(z)$$

处处成立。

### 4.2 凝聚相压强平台与等温压缩率发散

当 $T \le T_c$ 时，$z \to 1$，$g_{5/2}(1) = \zeta(5/2) \approx 1.3415$，状态方程坍缩为

$$\boxed{\;P(T) = \frac{k_B T}{\lambda_T^3}\,\zeta(5/2) = \zeta(5/2)\left(\frac{m}{2\pi\hbar^2}\right)^{3/2}(k_B T)^{5/2} \qquad (T \le T_c)\;}$$

这是一个高度非平庸的奇异性：**在凝聚相中，压强 $P(T)$ 完全不依赖于体积 $V$ 或总密度 $n$！**

为何恒温压缩一个理想玻色凝聚体不会升高压强？因为激发态的饱和数密度 $n_{\mathrm{ex}} = \zeta(3/2)/\lambda_T^3$ 仅由温度决定。当你推压活塞缩小体积 $V$ 时，多余的激发态粒子立刻被"挤进"零动量、零压强的基态凝聚体里，热云密度 $n_{\mathrm{ex}}$ 保持纹丝不动，器壁感受到的撞击压强自然分毫不增！

直接后果是等温压缩率在凝聚相内处处发散：

$$\left(\frac{\partial P}{\partial V}\right)_{T, N} = 0 \implies \kappa_T \equiv -\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_{T, N} = +\infty \qquad (T \lt T_c).$$

在 $P$–$v$ 图（$v \equiv V/N = 1/n$）上，临界曲线由 $P_c = P(T_c) \propto T_c^{5/2} \propto v^{-5/3}$ 给出；曲线下方，$T \lt T_c$ 的等温线全部拉平为水平直线 $P = P(T)$——表面上看酷似普通气液共存的饱和蒸气压平台（实际上也满足 Clausius–Clapeyron 方程，见自检第 4 题）。必须注意，这种 $\kappa_T = \infty$ 的极端"零刚度"是**无相互作用**理想玻色气体的特例；一旦引入哪怕极其微弱的粒子间排斥相互作用，凝聚体自身就会产生正比于 $n_0^2$ 的排斥压，立刻把 $\kappa_T$ 拉回有限值。

### 4.3 熵与定容热容 $C_V(T)$ 的尖峰奇异性

**低温凝聚相（$T \le T_c$）**：由 $V/\lambda_T^3 = \frac{N}{\zeta(3/2)}(T/T_c)^{3/2}$，内能写为

$$U(T) = \frac{3}{2} N k_B T \frac{\zeta(5/2)}{\zeta(3/2)}\left(\frac{T}{T_c}\right)^{3/2} \propto T^{5/2}.$$

利用 Euler 关系 $U = TS - PV + \mu N$，代入 $\mu = 0$ 与 $U = \frac{3}{2}PV$，立即得到熵：

$$S(T) = \frac{U + PV}{T} = \frac{5}{2} k_B \frac{V}{\lambda_T^3}\,\zeta(5/2) = \frac{5}{2} N_{\mathrm{ex}} k_B \frac{\zeta(5/2)}{\zeta(3/2)} \propto T^{3/2}.$$

注意两件事：(1) $T \to 0$ 时 $S \propto T^{3/2} \to 0$，自然服从热力学第三定律；(2) $S$ 严格正比于激发态粒子数 $N_{\mathrm{ex}}$——凝聚到唯一量子基态的 $N_0$ 个粒子宏观上处于单一纯态，**携带零熵**。

对内能求温度偏导，得到凝聚相的定容热容：

$$\boxed{\;C_V(T) = \left(\frac{\partial U}{\partial T}\right)_{V, N} = \frac{15}{4} N k_B \frac{\zeta(5/2)}{\zeta(3/2)}\left(\frac{T}{T_c}\right)^{3/2} \qquad (T \le T_c)\;}$$

在临界点 $T = T_c^-$ 处，热容达到其全局最大值：

$$C_V(T_c^-) = \frac{15}{4}\frac{\zeta(5/2)}{\zeta(3/2)} N k_B \approx 1.925\,N k_B \qquad (\text{更精确为 } 1.9257\,N k_B),$$

明显高出高温单原子经典极限 $\frac{3}{2} N k_B = 1.5\,N k_B$。物理上不难理解：在 $T_c$ 下方每升高一点温度，吸收的热量不仅要提高原有激发态粒子的平均动能，还要把大量处于 $\varepsilon_0 = 0$ 的凝聚粒子"蒸发"到激发态中，因此比经典气体多出一个巨大的"融化凝聚体"的吸热通道。

**高温正常相（$T \gt T_c$）**：此时 $N = \frac{V}{\lambda_T^3}g_{3/2}(z)$ 且 $U = \frac{3}{2} N k_B T \frac{g_{5/2}(z)}{g_{3/2}(z)}$。利用玻色函数的递推导数恒等式

$$z\frac{\mathrm{d} g_\nu(z)}{\mathrm{d}z} = g_{\nu - 1}(z),$$

在固定 $n = N/V$ 下对 $g_{3/2}(z) = n\lambda_T^3 \propto T^{-3/2}$ 求导：

$$g_{1/2}(z)\frac{1}{z}\frac{\mathrm{d}z}{\mathrm{d}T} = -\frac{3}{2T}g_{3/2}(z) \implies \frac{1}{z}\frac{\mathrm{d}z}{\mathrm{d}T} = -\frac{3}{2T}\frac{g_{3/2}(z)}{g_{1/2}(z)}.$$

代入 $C_V = \left(\frac{\partial U}{\partial T}\right)_{V,N}$ 展开：

$$\frac{C_V(T)}{N k_B} = \frac{3}{2}\frac{g_{5/2}}{g_{3/2}} + \frac{3}{2} T \frac{g_{3/2}^2 - g_{5/2}g_{1/2}}{g_{3/2}^2}\left(-\frac{3}{2T}\frac{g_{3/2}}{g_{1/2}}\right) = \frac{15}{4}\frac{g_{5/2}(z)}{g_{3/2}(z)} - \frac{9}{4}\frac{g_{3/2}(z)}{g_{1/2}(z)}.$$

检验两个关键极限：
1. **高温极限（$T \gg T_c,\; z \to 0$）**：$g_\nu(z) \simeq z$，故 $C_V/(N k_B) \to \frac{15}{4} - \frac{9}{4} = \frac{3}{2}$，平滑回到经典理想气体。
2. **逼近临界点（$T \to T_c^+,\; z = e^{-\alpha} \to 1^-$）**：由于 $g_{1/2}(e^{-\alpha}) \simeq \sqrt{\pi/\alpha} \to +\infty$，第二项 $-\frac{9}{4}\frac{g_{3/2}}{g_{1/2}}$ 连续归零，于是

$$C_V(T_c^+) = \frac{15}{4}\frac{\zeta(5/2)}{\zeta(3/2)} N k_B = C_V(T_c^-).$$

然而，$C_V(T)$ 的**一阶导数**在 $T_c$ 处发生有限跳变（完整推导见自检第 3 题）：

$$\left(\frac{\partial C_V}{\partial T}\right)_{T_c^-} - \left(\frac{\partial C_V}{\partial T}\right)_{T_c^+} = \frac{27[\zeta(3/2)]^2}{16\pi}\frac{N k_B}{T_c} \approx 3.666\,\frac{N k_B}{T_c}.$$

具体而言，斜率从 $T_c^-$ 一侧的正值 $+2.889\,N k_B / T_c$ 陡然折断为 $T_c^+$ 一侧的负值 $-0.777\,N k_B / T_c$。因此 $C_V(T)$ 曲线在 $T = T_c$ 处呈现出标志性的**连续但导数不连续的尖峰（cusp）**——在自由能的导数层面，等容线上的二阶导数（$C_V$）连续而三阶导数跳变，标志着一个真正的非解析热力学相变。

## 5. 维度的决定性作用：自由空间 vs 谐振子势阱

为什么非得在三维空间里才能看到激发态饱和？这取决于低能态密度 $g(\varepsilon)$ 在红外极限 $\varepsilon \to 0^+$ 的幂律行为。

### 5.1 $d$ 维自由空间理想玻色气体：一维与二维无有限温 BEC

在 $d$ 维体积为 $L^d$ 的自由空间中，非相对论自由粒子的色散仍为 $\varepsilon = \hbar^2 k^2/(2m)$。$d$ 维动量空间中半径为 $k$ 的球面面积正比于 $k^{d-1}$，故态密度精确为

$$g_d(\varepsilon) = \frac{L^d}{\Gamma(d/2)}\left(\frac{m}{2\pi\hbar^2}\right)^{d/2}\varepsilon^{d/2 - 1}.$$

对照常见维度：
- $d = 3$：$g_3(\varepsilon) = \frac{V}{4\pi^2}\left(\frac{2m}{\hbar^2}\right)^{3/2}\varepsilon^{1/2}$（低能态密度趋于零）；
- $d = 2$：$g_2(\varepsilon) = \frac{A m}{2\pi\hbar^2} = \text{const}$（态密度为常数）；
- $d = 1$：$g_1(\varepsilon) = \frac{L}{\pi\hbar}\sqrt{\frac{m}{2\varepsilon}}$（低能态密度在 $\varepsilon \to 0^+$ 发散）。

令 $\mu \to 0^-$ 检验激发态容量上限，关键取决于无量纲积分的收敛性：

$$N_{\mathrm{ex}}^{\max}(d) = \frac{L^d}{\lambda_T^d}\cdot\frac{1}{\Gamma(d/2)}\int_0^\infty \frac{x^{d/2 - 1}\,\mathrm{d}x}{e^x - 1} \qquad (x \equiv \beta\varepsilon).$$

紫外端 $x \to \infty$ 有指数衰减 $e^{-x}$ 保驾护航，唯一危险来自红外端 $x \to 0^+$。在此处 $e^x - 1 \simeq x$，被积函数渐近为

$$\frac{x^{d/2 - 1}}{e^x - 1} \;\xrightarrow{x \to 0^+}\; x^{d/2 - 2}.$$

根据广义积分判别法，$\int_0^1 x^{d/2 - 2}\,\mathrm{d}x$ 收敛的充要条件是指数大于 $-1$：

$$\frac{d}{2} - 2 \gt -1 \quad \Longleftrightarrow \quad d \gt 2.$$

因此：
- **$d = 1$ 与 $d = 2$**：积分在红外端分别呈幂律（$\int x^{-3/2}\,\mathrm{d}x$）和对数（$\int x^{-1}\,\mathrm{d}x$）发散！这意味着在任何有限温度 $T \gt 0$ 下，激发态（特别是紧邻基态的低能长波模式）拥有**无限的粒子容量**。无论把温度降得多低、密度提得多高，总能找到一个严格负的化学势 $\mu(T) \lt 0$ 把全部粒子塞进激发态（对二维体系甚至有精确闭式解 $\mu(T) = k_B T\ln(1 - e^{-n\lambda_T^2}) \lt 0$，见自检第 5 题），故**一维与二维自由空间理想玻色气体不存在有限温 BEC**。
- **$d \ge 3$**：红外积分收敛至 $\Gamma(d/2)\zeta(d/2) \lt \infty$，激发态容量有限，必然在有限温度 $T_c \gt 0$ 发生 BEC。

**更深层的物理共鸣**：在真实相互作用玻色体系中，这一低维禁令升格为著名的 **Mermin–Wagner–Hohenberg 定理**——在 $d \le 2$ 维均匀系统中，长波相位涨落的红外发散会在任何 $T \gt 0$ 彻底摧毁连续 $U(1)$ 对称性的长程序（在二维相互作用玻色气体中，长程序被 Berezinskii–Kosterlitz–Thouless 拓扑相变与准长程超流取代）。

### 5.2 一般幂律判据与二维谐振子势阱中的 BEC

将上述判据推广至任意幂律态密度 $g(\varepsilon) = C\varepsilon^{\alpha - 1}$：令 $\mu \to 0^-$，激发态上限

$$N_{\mathrm{ex}}^{\max} = C (k_B T)^\alpha \int_0^\infty \frac{x^{\alpha - 1}\,\mathrm{d}x}{e^x - 1} = C (k_B T)^\alpha \Gamma(\alpha)\zeta(\alpha)$$

有限的充要条件是

$$\boxed{\;\alpha \gt 1\;}$$

这一推广立刻带来惊人的实验推论：**空间维度并非绝对禁令，外加束缚势阱可以通过改变态密度指数 $\alpha$ 挽救低维 BEC！**

考虑冷原子实验中常用的 $d$ 维各向同性谐振子势阱 $V(\vec{r}) = \frac{1}{2}m\omega^2 r^2$，其单粒子能级（扣除零点能）为 $\varepsilon_{n_1,\dots,n_d} = \hbar\omega(n_1 + \cdots + n_d)$（$n_i = 0, 1, 2, \dots$）。在半经典极限 $k_B T \gg \hbar\omega$ 下，能量不超过 $\varepsilon$ 的态总数是 $d$ 维单纯形体积 $\Omega(\varepsilon) = \frac{1}{d!}(\varepsilon/\hbar\omega)^d$，求导即得态密度：

$$g_{\mathrm{HO}, d}(\varepsilon) = \frac{\mathrm{d}\Omega}{\mathrm{d}\varepsilon} = \frac{\varepsilon^{d - 1}}{(d - 1)!(\hbar\omega)^d} \implies \alpha = d.$$

对比自由空间（$\alpha = d/2$），谐振子势阱把坐标空间的束缚也贡献给了态密度幂次，使 $\alpha$ 整整翻倍！
- **二维谐振子势阱（$d = 2$）**：$\alpha = 2 \gt 1$，态密度 $g_{\mathrm{HO}, 2}(\varepsilon) = \frac{\varepsilon}{(\hbar\omega)^2}$ 在 $\varepsilon \to 0$ 线性归零，彻底压制了红外发散！于是最大激发态粒子数为

$$N_{\mathrm{ex}}^{\max} = \int_0^\infty \frac{\varepsilon\,\mathrm{d}\varepsilon}{(\hbar\omega)^2(e^{\beta\varepsilon} - 1)} = \left(\frac{k_B T}{\hbar\omega}\right)^2 \Gamma(2)\zeta(2) = \frac{\pi^2}{6}\left(\frac{k_B T}{\hbar\omega}\right)^2.$$

令 $N_{\mathrm{ex}}^{\max}(T_c) = N$，立得二维谐振子势阱中的有限凝聚温度与宏观占据：

$$\boxed{\;k_B T_c^{(2\mathrm{D\,HO})} = \frac{\sqrt{6}}{\pi}\hbar\omega\sqrt{N}, \qquad \frac{N_0}{N} = 1 - \left(\frac{T}{T_c}\right)^2\;}$$

（注意此处热力学极限需按 $N \to \infty$、$\omega \to 0$ 而保持 $N\omega^2 = \text{const}$ 取法，确保 $T_c$ 趋于有限常数。）而在一维谐振子势阱中，$\alpha = 1$、$g(\varepsilon) = 1/(\hbar\omega)$ 仍为常数，红外对数发散依旧存在，严格热力学极限下仍无 BEC。三维谐振子势阱（$\alpha = 3$）的详细计算见自检第 1 题。

## 6. 物理图像延伸：动量空间凝聚、宏观波函数与 $U(1)$ 对称性破缺

### 6.1 动量空间凝聚 vs 实空间凝聚

普通气液相变是**实空间凝聚**：分子间 van der Waals 吸引把液体拉聚在容器底部，气相浮在上方，两相在实空间中以界面清晰分隔。

理想均匀盒中的 BEC 则截然相反——它是**动量空间凝聚**：
- 凝聚体处于动量本征态 $\vec{p} = \vec{0}$，对应的单粒子波函数 $\psi_0(\vec{r}) = 1/\sqrt{V}$ 均匀弥散在整个容器之中，与处于 $\vec{p} \neq \vec{0}$ 的热云在**实空间中完全互相穿透、均匀混合**；
- 只有在动量分布 $n(\vec{p})$ 上，凝聚体才表现为 $\vec{p} = \vec{0}$ 处一根拔地而起的宏观尖峰。

（在谐振子势阱中，基态波函数是势阱中心宽度为 $a_{\mathrm{ho}} = \sqrt{\hbar/(m\omega)}$ 的窄高斯包，而热云分布宽度为 $R_{\mathrm{th}} \sim \sqrt{k_B T/(m\omega^2)} \gg a_{\mathrm{ho}}$，因此冷原子 BEC 不仅在动量空间出现锐峰，在实空间中心也凸起一个高密度核心；撤去势阱做自由飞行时间成像时，动量分布的各向异性尖峰更是 BEC 的决定性实验铁证。）

### 6.2 宏观波函数与 $U(1)$ 对称性自发破缺

要看清 BEC 如何衔接现代凝聚态物理与量子场论，必须引入二次量子化的玻色场算符：

$$\hat{\psi}(\vec{r}) = \frac{1}{\sqrt{V}}\hat{a}_0 + \sum_{\vec{k} \neq \vec{0}} \frac{e^{i\vec{k}\cdot\vec{r}}}{\sqrt{V}}\hat{a}_{\vec{k}}, \qquad [\hat{a}_{\vec{k}}, \hat{a}_{\vec{k}'}^\dagger] = \delta_{\vec{k},\vec{k}'}.$$

多体哈密顿量 $\hat{H}$ 在整体 $U(1)$ 相位变换

$$\hat{\psi}(\vec{r}) \longrightarrow e^{i\alpha}\hat{\psi}(\vec{r}) \qquad (\alpha \in \mathbb{R})$$

下严格不变（由 Noether 定理，这一连续对称性的守恒荷正是总粒子数算符 $\hat{N} = \int \hat{\psi}^\dagger\hat{\psi}\,\mathrm{d}^3r$）。

当 $T \lt T_c$ 时，基态产生湮灭算符满足 $\langle\hat{a}_0^\dagger \hat{a}_0\rangle = N_0 \gg 1$，而它们的对易子 $[\hat{a}_0, \hat{a}_0^\dagger] = 1 \ll N_0$ 相比宏观粒子数微不足道。按照 Bogoliubov 近似，可以将算符 $\hat{a}_0$ 替换为经典复数 $\sqrt{N_0}\,e^{i\theta}$，于是玻色场算符获得了非零的宏观期望值——**复序参量（宏观波函数）**：

$$\boxed{\;\Psi(\vec{r}) \equiv \langle\hat{\psi}(\vec{r})\rangle = \sqrt{n_0(\vec{r})}\,e^{i\theta(\vec{r})}, \qquad n_0 = \lvert\Psi\rvert^2 = \frac{N_0}{V}\;}$$

这一步具有深远的普适意义：
- **自发对称性破缺（SSB）**：虽然 $\hat{H}$ 对任意相位旋转 $\theta \to \theta + \alpha$ 保持对称，但热力学极限下的凝聚态必须在圆周 $S^1$ 上自发选定一个确定的宏观相位 $\theta$（$\langle\hat{\psi}\rangle \neq 0$ 破坏了整体 $U(1)$ 对称性）。凝聚分数 $n_0(T) = \lvert\Psi\rvert^2$ 在 $T \gt T_c$ 为零、在 $T \lt T_c$ 连续生长，扮演着 Landau 相变理论中序参量幅值的角色（详见第 24 章及凝聚态书[第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)）。
- **整体 $U(1)$ vs 局域规范 $U(1)$ 的分叉路口**：
  - 在中性玻色原子（$^4\mathrm{He}$、冷原子）中，破缺的是**整体 $U(1)$ 对称性**。根据 Goldstone 定理（详见 QFT 书[自发对称性破缺](../../qft-sm/docs/stage-05-symmetry-group-theory/03-ssb-goldstone-higgs.md)），沿相位方向的长波缓变 $\delta\theta(\vec{r}, t)$ 产生一个严格无能隙的 Goldstone 集体激发模式——在弱相互作用 BEC 中，它正是线性色散的 Bogoliubov 声子 $\omega_k = c_s k$！由 Landau 超流判据，非零声速 $c_s \gt 0$ 赋予了体系无耗散流动的超流性（顺便点破一个经典误区：**严格无相互作用的理想 BEC 并不是超流体**！因为它的色散是 $\varepsilon_k = \hbar^2 k^2/(2m)$，Landau 临界速度 $v_c = \min_k(\varepsilon_k/\hbar k) = 0$，且压缩率 $\kappa_T = \infty$；正是弱排斥相互作用把低能色散掰直为线性声子，才同时稳定了凝聚体并造就超流）。
  - 在金属超导体中，电子结成带电 $2e$ 的 Cooper 对发生凝聚，破缺的 $U(1)$ 对称性与电磁规范场耦合，成为**局域 $U(1)$ 规范对称性**的破缺。此时相位 Goldstone 模式被电磁场吸收，光子在超导体内获得有效质量，磁场被指数排拒（Meissner 效应）——这正是凝聚态版的 Anderson–Higgs 机制，详见凝聚态书[第 8 章](../../condensed-matter/docs/08-superconductivity.md)与 QFT 书[自发对称性破缺](../../qft-sm/docs/stage-05-symmetry-group-theory/03-ssb-goldstone-higgs.md)。

### 6.3 两种真实凝聚体对照：稀释冷原子气体 vs 超流 $^4\mathrm{He}$

实验物理中有两类里程碑式的玻色凝聚体系，对比二者最能看清理想模型与强相互作用现实的距离：

| 物理特征 | 稀释超冷原子气体（$^{87}\mathrm{Rb}$, $^{23}\mathrm{Na}$） | 液态超流 $^4\mathrm{He}$ |
| --- | --- | --- |
| 典型数密度 $n$ | $10^{19}\text{--}10^{21}\,\mathrm{m}^{-3}$（极稀薄气体） | $2.18 \times 10^{28}\,\mathrm{m}^{-3}$（稠密液体） |
| 临界温度 $T_c$ | $100\,\mathrm{nK}\text{--}1\,\mu\mathrm{K}$ | $T_\lambda \approx 2.17\,\mathrm{K}$（理想估计 $3.13\,\mathrm{K}$） |
| 相互作用无量纲参数 $n a_s^3$ | $10^{-6}\text{--}10^{-4} \ll 1$（弱相互作用） | $\sim 1$（强相互作用液体） |
| $T \to 0$ 凝聚分数 $N_0/N$ | $\gt 99\%$（量子损耗 $\propto \sqrt{n a_s^3}$ 极小） | 仅约 $8\%\text{--}10\%$（强排斥导致严重量子损耗） |
| $T \to 0$ 超流分数 $\rho_s/\rho$ | $\approx 100\%$ | $100\%$（凝聚分数与超流分数不可混为一谈） |
| 热容 $C_V(T)$ 在临界点行为 | 势阱中呈有限跳变（接近理想谐振子预测） | $\lambda$ 形对数发散（三维 $XY$ 普适类） |
| 热力学稳定性 | 亚稳气态（极低密度抑制三体复合固化） | 基态稳定液相（零点能阻止常压凝固） |

尤其值得铭记表中第四、五行的区分：在液态 $^4\mathrm{He}$ 中，强短程排斥把绝大部分原子在 $T = 0$ 时就散射出了 $\vec{p} = \vec{0}$ 态（量子损耗），导致真正占据 $\vec{p} = \vec{0}$ 的凝聚分数 $N_0/N$ 只有约 $10\%$；但这丝毫不影响整个液氦在 $T \to 0$ 时 $100\%$ 成为无黏滞超流体——**BEC（宏观单一量子态占据）是超流性的微观发动机，但凝聚密度 $n_0$ 与超流密度 $\rho_s/m$ 是两个不同的物理量**。

## 小结

- **核心判据与临界公式**：粒子数守恒强制 $\mu \le 0$；三维自由理想玻色气体激发态容量上限为 $N_{\mathrm{ex}}^{\max} = (V/\lambda_T^3)\zeta(3/2)$，在 $n\lambda_{T_c}^3 = \zeta(3/2) \approx 2.612$ 处触发 BEC：

$$k_B T_c = \frac{2\pi\hbar^2}{m}\left(\frac{n}{\zeta(3/2)}\right)^{2/3}, \qquad \frac{N_0}{N} = 1 - \left(\frac{T}{T_c}\right)^{3/2}\quad (T \le T_c).$$

- **热力学奇异性**：凝聚体处于 $\vec{p} = \vec{0}$ 单纯态，贡献零压强与零熵；凝聚相内 $P(T) = (k_B T/\lambda_T^3)\zeta(5/2)$ 与体积无关（$\kappa_T = \infty$），$C_V(T)$ 在 $T_c$ 处连续但斜率折断，形成峰值约 $1.925\,N k_B$ 的尖峰。
- **维度与势阱**：对于态密度 $g(\varepsilon) \propto \varepsilon^{\alpha - 1}$，有限温 BEC 的充要条件是 $\alpha \gt 1$。自由空间（$\alpha = d/2$）要求 $d \gt 2$，故一维、二维自由玻色气体无有限温 BEC；而谐振子势阱（$\alpha = d$）将二维提升至 $\alpha = 2 \gt 1$，使二维势阱中可实现 BEC。
- **向下游的桥梁**：理想 BEC 提供了量子统计中最简洁的相变与序参量原型。下文第 4 部分（第 23 章 Ising 模型与平均场、第 24 章临界现象与普适性）将系统发展相互作用相变、临界指数与普适性；宏观波函数与 $U(1)$ 对称性破缺直接通向凝聚态书[第 8 章超导](../../condensed-matter/docs/08-superconductivity.md)（Cooper 对凝聚与规范对称破缺）以及 QFT 书[自发对称性破缺](../../qft-sm/docs/stage-05-symmetry-group-theory/03-ssb-goldstone-higgs.md)（Goldstone 定理与 Higgs 机制）。

## 自检问题

**1.** 考察置于三维各向同性谐振子势阱 $V(\vec{r}) = \frac{1}{2}m\omega^2 r^2$ 中的 $N$ 个无自旋理想玻色子（冷原子实验的标准几何），在半经典近似 $k_B T \gg \hbar\omega$ 下：
(a) 推导态密度 $g(\varepsilon) = \frac{\varepsilon^2}{2(\hbar\omega)^3}$，进而求出凝聚临界温度 $k_B T_c$ 与凝聚分数 $N_0/N$；
(b) 分别求出 $T \le T_c$ 与 $T \gt T_c$ 时的定容（定势阱频率 $\omega$）热容 $C_\omega(T)$；
(c) 证明与三维自由空间的连续尖峰不同，三维谐振子势阱中的 $C_\omega(T)$ 在 $T = T_c$ 处出现**有限跳变不连续**，并精确计算跳变高度 $\Delta C_\omega / (N k_B)$（已知 $\zeta(2) = \pi^2/6 \approx 1.645$，$\zeta(3) \approx 1.202$，$\zeta(4) = \pi^4/90 \approx 1.082$）。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 三维各向同性谐振子的单粒子能级（扣除零点能 $\frac{3}{2}\hbar\omega$）为 $\varepsilon_{n_x, n_y, n_z} = \hbar\omega(n_x + n_y + n_z)$，$n_x, n_y, n_z \in \{0, 1, 2, \dots\}$。在连续近似下，能量满足 $\varepsilon' \le \varepsilon$ 的非负整点个数等于第一卦限四面体 $n_x + n_y + n_z \le \varepsilon/(\hbar\omega)$ 的体积：

$$\Omega(\varepsilon) = \frac{1}{6}\left(\frac{\varepsilon}{\hbar\omega}\right)^3 \implies g(\varepsilon) = \frac{\mathrm{d}\Omega}{\mathrm{d}\varepsilon} = \frac{\varepsilon^2}{2(\hbar\omega)^3}.$$

分离基态后，激发态粒子数为

$$N_{\mathrm{ex}} = \int_0^\infty \frac{\varepsilon^2\,\mathrm{d}\varepsilon}{2(\hbar\omega)^3(z^{-1}e^{\beta\varepsilon} - 1)} = \left(\frac{k_B T}{\hbar\omega}\right)^3 \cdot \frac{1}{2}\int_0^\infty \frac{x^2\,\mathrm{d}x}{z^{-1}e^x - 1} = \left(\frac{k_B T}{\hbar\omega}\right)^3 g_3(z),$$

其中利用了 $\Gamma(3) = 2$。在 $z = 1$ 时取得激发态容量上限 $N_{\mathrm{ex}}^{\max} = \left(\frac{k_B T}{\hbar\omega}\right)^3\zeta(3)$。令 $N_{\mathrm{ex}}^{\max}(T_c) = N$ 得

$$k_B T_c = \hbar\omega\left(\frac{N}{\zeta(3)}\right)^{1/3}, \qquad \frac{N_0}{N} = 1 - \left(\frac{T}{T_c}\right)^3 \quad (T \le T_c).$$

**(b)** 内能为

$$U = \int_0^\infty \frac{\varepsilon^3\,\mathrm{d}\varepsilon}{2(\hbar\omega)^3(z^{-1}e^{\beta\varepsilon} - 1)} = 3 k_B T \left(\frac{k_B T}{\hbar\omega}\right)^3 g_4(z),$$

利用了 $\Gamma(4)/2 = 3$。
- **对于 $T \le T_c$**（$z = 1$）：代入 $\left(\frac{k_B T}{\hbar\omega}\right)^3 = \frac{N}{\zeta(3)}\left(\frac{T}{T_c}\right)^3$ 得

$$U(T) = 3 N k_B T \frac{\zeta(4)}{\zeta(3)}\left(\frac{T}{T_c}\right)^3 \implies \frac{C_\omega(T)}{N k_B} = 12\frac{\zeta(4)}{\zeta(3)}\left(\frac{T}{T_c}\right)^3.$$

- **对于 $T \gt T_c$**：$N = \left(\frac{k_B T}{\hbar\omega}\right)^3 g_3(z)$，故 $U = 3 N k_B T \frac{g_4(z)}{g_3(z)}$。固定 $N$ 与 $\omega$ 对 $g_3(z) \propto T^{-3}$ 求导，用 $z g_\nu'(z) = g_{\nu - 1}(z)$：

$$g_2(z)\frac{1}{z}\frac{\mathrm{d}z}{\mathrm{d}T} = -\frac{3}{T}g_3(z) \implies \frac{1}{z}\frac{\mathrm{d}z}{\mathrm{d}T} = -\frac{3}{T}\frac{g_3(z)}{g_2(z)}.$$

代入 $\frac{C_\omega}{N k_B} = \frac{1}{N k_B}\left(\frac{\partial U}{\partial T}\right)_{\omega, N}$：

$$\frac{C_\omega(T)}{N k_B} = 3\frac{g_4}{g_3} + 3 T \frac{g_3^2 - g_4 g_2}{g_3^2}\left(-\frac{3}{T}\frac{g_3}{g_2}\right) = 12\frac{g_4(z)}{g_3(z)} - 9\frac{g_3(z)}{g_2(z)}.$$

（高温极限 $z \to 0$ 时 $g_\nu(z) \simeq z$，得 $C_\omega/(N k_B) \to 12 - 9 = 3$，恰好与三维谐振子 6 个二次自由度的能量均分一致。）

**(c)** 当 $T \to T_c^+$（$z \to 1^-$）时，与三维自由空间中 $g_{1/2}(1) = \infty$ 不同，此处分母 $g_2(1) = \zeta(2) = \pi^2/6$ 是**有限正数**！因此第二项不再归零，在 $T_c$ 两侧留下有限跳变：

$$\frac{C_\omega(T_c^-)}{N k_B} = 12\frac{\zeta(4)}{\zeta(3)} \approx 10.805, \qquad \frac{C_\omega(T_c^+)}{N k_B} = 12\frac{\zeta(4)}{\zeta(3)} - 9\frac{\zeta(3)}{\zeta(2)} \approx 4.228,$$

跳变高度为

$$\frac{\Delta C_\omega}{N k_B} \equiv \frac{C_\omega(T_c^-) - C_\omega(T_c^+)}{N k_B} = 9\frac{\zeta(3)}{\zeta(2)} = \frac{54\,\zeta(3)}{\pi^2} \approx 6.577.$$

可见在 Ehrenfest 分类下，谐振子势阱把自由空间的三阶相变（$C_V$ 连续、斜率跳变）提升为了真正的二阶相变（$C_\omega$ 本身发生有限跳变）。

</details>

**2.** 考虑粒子数守恒的极端相对论理想玻色气体（色散关系 $\varepsilon = c p$，无自旋，忽略反粒子产生）：
(a) 在三维体积 $V$ 中，推导态密度 $g(\varepsilon)$、激发态最大粒子数 $N_{\mathrm{ex}}^{\max}$、凝聚临界温度 $k_B T_c$ 以及凝聚分数 $N_0/N$；
(b) 将体系改为二维面积 $A$ 的自由空间，证明极端相对论色散 $\varepsilon = c p$ 允许在二维自由空间中发生有限温 BEC，并求出 $k_B T_c^{(2\mathrm{D})}$。对比非相对论二维自由玻色气体，解释为何色散指数的改变逆转了维度判据。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 三维动量空间态数为 $\frac{V}{(2\pi\hbar)^3}\cdot 4\pi p^2\,\mathrm{d}p$。代入 $p = \varepsilon/c$、$\mathrm{d}p = \mathrm{d}\varepsilon/c$ 得态密度：

$$g_3(\varepsilon) = \frac{V\varepsilon^2}{2\pi^2(\hbar c)^3}.$$

令 $\mu \to 0^-$，激发态容量上限为

$$N_{\mathrm{ex}}^{\max} = \frac{V}{2\pi^2(\hbar c)^3}(k_B T)^3 \int_0^\infty \frac{x^2\,\mathrm{d}x}{e^x - 1} = \frac{V}{2\pi^2(\hbar c)^3}(k_B T)^3 \Gamma(3)\zeta(3) = \frac{V\zeta(3)}{\pi^2}\left(\frac{k_B T}{\hbar c}\right)^3.$$

（对比[第 13 章](13-photon-gas-blackbody.md)的光子数公式，乘以 2 个偏振自由度后两者完全一致。）由 $N_{\mathrm{ex}}^{\max}(T_c) = N$ 解得临界温度与凝聚分数：

$$k_B T_c = \hbar c\left(\frac{\pi^2 n}{\zeta(3)}\right)^{1/3}, \qquad \frac{N_0}{N} = 1 - \left(\frac{T}{T_c}\right)^3 \quad (T \le T_c).$$

**(b)** 在二维自由空间中，动量空间态数为 $\frac{A}{(2\pi\hbar)^2}\cdot 2\pi p\,\mathrm{d}p$。对 $\varepsilon = c p$，态密度为

$$g_2(\varepsilon) = \frac{A\varepsilon}{2\pi(\hbar c)^2} \propto \varepsilon^1,$$

其幂律指数为 $\alpha = 2 \gt 1$！于是激发态容量上限收敛且有限：

$$N_{\mathrm{ex}}^{\max} = \frac{A}{2\pi(\hbar c)^2}(k_B T)^2 \int_0^\infty \frac{x\,\mathrm{d}x}{e^x - 1} = \frac{A}{2\pi}\left(\frac{k_B T}{\hbar c}\right)^2 \Gamma(2)\zeta(2) = \frac{\pi A}{12}\left(\frac{k_B T}{\hbar c}\right)^2,$$

其中用到了 $\zeta(2) = \pi^2/6$。令 $N_{\mathrm{ex}}^{\max}(T_c) = N = n A$ 得有限凝聚温度

$$k_B T_c^{(2\mathrm{D})} = \hbar c\sqrt{\frac{12 n}{\pi}}.$$

**物理原因**：对一般色散 $\varepsilon \propto p^s$，$d$ 维动量空间态密度按 $g(\varepsilon)\,\mathrm{d}\varepsilon \propto p^{d - 1}\,\mathrm{d}p \propto \varepsilon^{d/s - 1}\,\mathrm{d}\varepsilon$ 标度，因此幂律指数为 $\alpha = d/s$，有限温 BEC 的普遍判据是 $d \gt s$。非相对论粒子 $s = 2$，要求 $d \gt 2$；极端相对论粒子 $s = 1$（线性色散使低能态更稀疏，$g_2(\varepsilon) \propto \varepsilon$ 在 $\varepsilon \to 0$ 归零），判据放宽为 $d \gt 1$，故二维已足以支撑有限温 BEC。

</details>

**3.** 考察三维自由理想玻色气体在临界点上方 $T \to T_c^+$ 的精细渐近行为。令 $\alpha \equiv -\beta\mu = -\ln z \to 0^+$，约化温度 $\tau \equiv \frac{T - T_c}{T_c} \to 0^+$：
(a) 从积分定义推导渐近展开 $g_{1/2}(e^{-\alpha}) \simeq \sqrt{\frac{\pi}{\alpha}}$ 与 $g_{3/2}(e^{-\alpha}) \simeq \zeta(3/2) - 2\sqrt{\pi\alpha}$；
(b) 利用粒子数方程 $g_{3/2}(e^{-\alpha}) = \zeta(3/2)(T_c/T)^{3/2}$，证明化学势在 $T_c^+$ 附近按二次幂趋近于零：

$$\mu(T) \simeq -\frac{9[\zeta(3/2)]^2}{16\pi} k_B T_c \left(\frac{T - T_c}{T_c}\right)^2;$$

(c) 将上述展开代入 $T \gt T_c$ 的热容公式，严格推导 $C_V(T)$ 在 $T = T_c$ 处的斜率跳变

$$\left(\frac{\partial C_V}{\partial T}\right)_{T_c^-} - \left(\frac{\partial C_V}{\partial T}\right)_{T_c^+} = \frac{27[\zeta(3/2)]^2}{16\pi}\frac{N k_B}{T_c} \approx 3.666\,\frac{N k_B}{T_c}.$$

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由 $g_{1/2}(e^{-\alpha}) = \frac{1}{\Gamma(1/2)}\int_0^\infty \frac{x^{-1/2}\,\mathrm{d}x}{e^{x+\alpha} - 1}$，当 $\alpha \to 0^+$ 时积分由 $x \sim \alpha \ll 1$ 的红外区主导，在此处 $e^{x + \alpha} - 1 \simeq x + \alpha$。作换元 $x = \alpha u^2$（$\mathrm{d}x = 2\alpha u\,\mathrm{d}u$）：

$$g_{1/2}(e^{-\alpha}) \simeq \frac{1}{\sqrt{\pi}}\int_0^\infty \frac{2\sqrt{\alpha}\,\mathrm{d}u}{\alpha(u^2 + 1)} = \frac{2}{\sqrt{\pi\alpha}}\cdot\frac{\pi}{2} = \sqrt{\frac{\pi}{\alpha}}.$$

又因 $\frac{\mathrm{d}}{\mathrm{d}\alpha} g_\nu(e^{-\alpha}) = -z\frac{\mathrm{d} g_\nu(z)}{\mathrm{d}z} = -g_{\nu - 1}(e^{-\alpha})$，从 $0$ 到 $\alpha$ 对 $-g_{1/2}(e^{-\alpha'})$ 积分得

$$g_{3/2}(e^{-\alpha}) = g_{3/2}(1) - \int_0^\alpha g_{1/2}(e^{-\alpha'})\,\mathrm{d}\alpha' \simeq \zeta(3/2) - \int_0^\alpha \sqrt{\frac{\pi}{\alpha'}}\,\mathrm{d}\alpha' = \zeta(3/2) - 2\sqrt{\pi\alpha}.$$

**(b)** 当 $\tau = (T - T_c)/T_c \to 0^+$ 时，将粒子数方程右端展开至一阶：

$$g_{3/2}(e^{-\alpha}) = \zeta(3/2)(1 + \tau)^{-3/2} = \zeta(3/2)\left(1 - \frac{3}{2}\tau + \mathcal{O}(\tau^2)\right).$$

与 (a) 式比对系数：

$$2\sqrt{\pi\alpha} \simeq \frac{3}{2}\zeta(3/2)\tau \implies \sqrt{\alpha} \simeq \frac{3\zeta(3/2)}{4\sqrt{\pi}}\tau \implies \alpha \simeq \frac{9[\zeta(3/2)]^2}{16\pi}\tau^2.$$

由 $\mu = -k_B T\alpha \simeq -k_B T_c\alpha$，即得

$$\mu(T) \simeq -\frac{9[\zeta(3/2)]^2}{16\pi} k_B T_c \left(\frac{T - T_c}{T_c}\right)^2.$$

这表明 $\mu(T)$ 不仅在 $T_c$ 处连续，连一阶导数 $(\partial\mu/\partial T)_{T_c^+} = 0$ 也与 $T_c^-$ 侧平滑相切。

**(c)** 对 $g_{5/2}(e^{-\alpha})$ 积分一次得 $g_{5/2}(e^{-\alpha}) = \zeta(5/2) - \zeta(3/2)\alpha + \mathcal{O}(\alpha^{3/2}) = \zeta(5/2) + \mathcal{O}(\tau^2)$，**不含 $\tau$ 的线性项**。而 $g_{3/2} = \zeta(3/2)(1 - \frac{3}{2}\tau + \mathcal{O}(\tau^2))$，$g_{1/2} \simeq \sqrt{\pi/\alpha} \simeq \frac{4\pi}{3\zeta(3/2)\tau}$。将三者代入 4.3 节的 $T \gt T_c$ 热容公式并保留至 $\mathcal{O}(\tau)$：

$$\frac{C_V(T_c^+)}{N k_B} = \frac{15}{4}\frac{g_{5/2}}{g_{3/2}} - \frac{9}{4}\frac{g_{3/2}}{g_{1/2}} = \frac{15}{4}\frac{\zeta(5/2)}{\zeta(3/2)}\left(1 + \frac{3}{2}\tau\right) - \frac{9}{4}\zeta(3/2)\cdot\frac{3\zeta(3/2)\tau}{4\pi} + \mathcal{O}(\tau^2).$$

另一方面，在 $T \to T_c^-$ 侧，$\frac{C_V}{N k_B} = \frac{15}{4}\frac{\zeta(5/2)}{\zeta(3/2)}(1 + \tau)^{3/2} = \frac{15}{4}\frac{\zeta(5/2)}{\zeta(3/2)}\left(1 + \frac{3}{2}\tau\right) + \mathcal{O}(\tau^2)$，与上式第一项的线性系数**完全抵消**！于是左右导数之差全部来自第二项：

$$\left(\frac{\partial C_V}{\partial T}\right)_{T_c^-} - \left(\frac{\partial C_V}{\partial T}\right)_{T_c^+} = \frac{27[\zeta(3/2)]^2}{16\pi}\frac{N k_B}{T_c} \approx \frac{27 \times (2.6124)^2}{16\pi}\frac{N k_B}{T_c} \approx 3.666\,\frac{N k_B}{T_c}.$$

</details>

**4.** 考察三维自由理想玻色气体的两相类比与绝热过程：
(a) 将 $T \lt T_c$ 的凝聚相看作"零熵、零有效体积的凝聚相"与"饱和激发态气相"的共存：每个激发态粒子占据的有效体积为 $v_{\mathrm{ex}} = 1/n_{\mathrm{ex}} = \lambda_T^3/\zeta(3/2)$，携带熵 $s_{\mathrm{ex}} = S/N_{\mathrm{ex}}$。计算相变潜热 $l \equiv T(s_{\mathrm{ex}} - 0)$，并验证饱和压强曲线 $P(T) = \frac{k_B T}{\lambda_T^3}\zeta(5/2)$ 精确满足热力学 Clausius–Clapeyron 方程 $\frac{\mathrm{d}P}{\mathrm{d}T} = \frac{l}{T\Delta v}$；
(b) 证明三维理想玻色气体在可逆绝热（等熵）过程中，无论处于 $T \lt T_c$ 还是 $T \gt T_c$，都严格服从 $V T^{3/2} = \text{const}$ 与 $P V^{5/3} = \text{const}$；由此判断能否通过纯可逆绝热膨胀把处于正常态的理想玻色气体降入 BEC 相？

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由 4.3 节已证公式 $S = \frac{5}{2}N_{\mathrm{ex}} k_B \frac{\zeta(5/2)}{\zeta(3/2)}$，每个粒子从凝聚态（$s_0 = 0$）转入激发态的熵变为

$$\Delta s = s_{\mathrm{ex}} - s_0 = \frac{5}{2} k_B \frac{\zeta(5/2)}{\zeta(3/2)} \implies l = T\Delta s = \frac{5}{2} k_B T \frac{\zeta(5/2)}{\zeta(3/2)}.$$

由于凝聚体处于零压状态、等效占有体积 $v_0 = 0$，比容变化为 $\Delta v = v_{\mathrm{ex}} - 0 = \frac{\lambda_T^3}{\zeta(3/2)}$。代入 Clausius–Clapeyron 方程右端：

$$\frac{l}{T\Delta v} = \frac{\Delta s}{\Delta v} = \frac{\frac{5}{2} k_B \zeta(5/2)/\zeta(3/2)}{\lambda_T^3/\zeta(3/2)} = \frac{5}{2}\frac{k_B}{\lambda_T^3}\,\zeta(5/2).$$

另一方面，对 $P(T) = \frac{k_B T}{\lambda_T^3}\zeta(5/2) \propto T^{5/2}$ 直接求导：

$$\frac{\mathrm{d}P}{\mathrm{d}T} = \frac{5}{2}\frac{P(T)}{T} = \frac{5}{2}\frac{k_B}{\lambda_T^3}\,\zeta(5/2) = \frac{l}{T\Delta v},$$

精确成立！（注意等温线上确实存在"等温压缩放热"的潜热 $l$，但等容线上穿过 $T_c$ 时凝聚分数从 $0$ 连续启动，故等容相变无潜热。）

**(b)** 分别考察两个温区：
- **$T \le T_c$**：由 $S = \frac{5}{2} k_B \frac{V}{\lambda_T^3}\zeta(5/2) \propto V T^{3/2}$，等熵（$\mathrm{d}S = 0$）立即给出 $V T^{3/2} = \text{const}$。又 $P \propto T^{5/2} \propto (V^{-2/3})^{5/2} = V^{-5/3}$，故 $P V^{5/3} = \text{const}$。
- **$T \gt T_c$**：由 Euler 关系 $TS = U + PV - \mu N$，利用 $U = \frac{3}{2}PV = \frac{3}{2}N k_B T \frac{g_{5/2}(z)}{g_{3/2}(z)}$ 与 $\mu = k_B T\ln z$，得到每个粒子的熵为

$$\frac{S}{N k_B} = \frac{5}{2}\frac{g_{5/2}(z)}{g_{3/2}(z)} - \ln z.$$

关键在于：**$S/(N k_B)$ 仅是逸度 $z$ 的单调函数**（直接求导可验：$\frac{\mathrm{d}}{\mathrm{d}z}(S/Nk_B) = \frac{1}{z}\left[\frac{5}{2}\frac{g_{3/2}^2 - g_{5/2}g_{1/2}}{g_{3/2}^2} - 1\right] = -\frac{C_V/(Nk_B)}{z\cdot \frac{3}{2}g_{3/2}/g_{1/2}} \lt 0$）。因此在固定粒子数 $N$ 下，等熵条件 $S = \text{const}$ 等价于 $z = \text{const}$！再代入粒子数方程 $\frac{V}{\lambda_T^3} = \frac{N}{g_{3/2}(z)} = \text{const}$，立得 $V T^{3/2} = \text{const}$；而 $P = \frac{k_B T}{\lambda_T^3}g_{5/2}(z) \propto T^{5/2} \propto V^{-5/3}$，故 $P V^{5/3} = \text{const}$ 同样严格成立！

**结论**：BEC 相边界本身正是 $n\lambda_T^3 = \zeta(3/2)$，即 $V T^{3/2} = \text{const}$（对应 $z = 1$ 的那条等熵线）。因此，所有可逆绝热曲线与相边界完全平行、永不相交——**纯可逆绝热膨胀绝对无法把正常理想玻色气体带入 BEC 相**（因为相空间密度 $n\lambda_T^3$ 在等熵膨胀中恒定不变）。这也是冷原子实验必须借助激光冷却与蒸发冷却等**排熵（非绝热）手段**来提高相空间密度的根本原因。

</details>

**5.** （巨正则涨落灾难与二维精确解）
(a) 在巨正则系综中，由单态巨配分函数 $\mathcal{Z}_0 = (1 - z)^{-1}$ 计算理想玻色气体基态占据数的方差 $\langle(\Delta n_0)^2\rangle$，证明 $\langle(\Delta n_0)^2\rangle = \langle n_0\rangle(\langle n_0\rangle + 1)$，进而说明在 $T \lt T_c$ 时相对涨落 $\frac{\sqrt{\langle(\Delta n_0)^2\rangle}}{\langle n_0\rangle} \to 1$（所谓"巨正则涨落灾难"）。结合第 4 节的 $\kappa_T = \infty$ 解释这一异常的根源及消除机制；
(b) 对二维自由空间中面积为 $A$、面密度为 $n = N/A$ 的无自旋理想玻色气体，直接解析积分求解激发态粒子数方程，导出化学势的精确公式 $\mu(T) = k_B T\ln(1 - e^{-n\lambda_T^2})$，并估算在含 $N$ 个粒子的**有限大**二维盒中基态开始显著占据的交叉温度 $T^*$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 对 $\varepsilon_0 = 0$ 的基态，巨配分函数为 $\mathcal{Z}_0 = \sum_{n_0=0}^\infty z^{n_0} = \frac{1}{1 - z}$，故 $\ln\mathcal{Z}_0 = -\ln(1 - z)$。由巨正则系综生成函数恒等式（[第 10 章](10-grand-canonical-ensemble.md)）：

$$\langle n_0\rangle = z\frac{\partial\ln\mathcal{Z}_0}{\partial z} = \frac{z}{1 - z},$$

$$\langle(\Delta n_0)^2\rangle = z\frac{\partial\langle n_0\rangle}{\partial z} = z\frac{(1 - z) + z}{(1 - z)^2} = \frac{z}{(1 - z)^2} = \frac{z}{1 - z}\cdot\frac{1}{1 - z} = \langle n_0\rangle\left(\langle n_0\rangle + 1\right).$$

在凝聚相 $T \lt T_c$ 下，$\langle n_0\rangle = N_0 = \mathcal{O}(N) \gg 1$，于是基态占据数的相对涨落为

$$\frac{\sqrt{\langle(\Delta n_0)^2\rangle}}{\langle n_0\rangle} = \sqrt{1 + \frac{1}{N_0}} \xrightarrow{N_0 \to \infty} 1!$$

这意味着在巨正则系综里，基态粒子数以 $\mathcal{O}(N)$ 的宏观幅度剧烈摇摆（概率分布 $P(n_0) = (1 - z)z^{n_0} \simeq \frac{1}{N_0}e^{-n_0/N_0}$ 是一条毫无峰值的纯指数衰减曲线），彻底违背了常规系统 $1/\sqrt{N}$ 的系综等价性。

**根源与消除**：由[第 10 章](10-grand-canonical-ensemble.md)的涨落–压缩率定理，$\langle(\Delta N)^2\rangle = \frac{N^2}{V} k_B T\kappa_T$。理想玻色凝聚体在 $T \lt T_c$ 时具有 $\kappa_T = \infty$（压入或抽出基态粒子不花任何自由能代价），把这种"零刚度"系统接入巨正则粒子库，粒子库当然会毫无阻拦地把宏观数量的粒子来回倾倒。消除这一病态有两条物理路径：(1) 对封闭理想气体改用粒子数严格守恒的**正则系综**，此时 $\langle(\Delta n_0)^2\rangle_{\mathrm{can}} = \langle(\Delta N_{\mathrm{ex}})^2\rangle_{\mathrm{can}}$ 受限于热云涨落，按 $\mathcal{O}(N^{4/3})$（$T \lt T_c$）增长，相对涨落 $\propto N^{-1/3} \to 0$；(2) 引入真实的**弱排斥相互作用**，使压强随密度上升、$\kappa_T$ 恢复有限，巨正则系综与正则系综立即重新等价。

**(b)** 二维自由无自旋粒子的态密度为常数 $g_2(\varepsilon) = \frac{A m}{2\pi\hbar^2}$。令 $x = \beta\varepsilon$，注意 $\frac{m k_B T}{2\pi\hbar^2} = \frac{1}{\lambda_T^2}$，直接求定积分：

$$N = \frac{A}{\lambda_T^2}\int_0^\infty \frac{\mathrm{d}x}{z^{-1}e^x - 1} = \frac{A}{\lambda_T^2}\int_0^\infty \frac{z e^{-x}\,\mathrm{d}x}{1 - z e^{-x}} = \frac{A}{\lambda_T^2}\Big[\ln(1 - z e^{-x})\Big]_0^\infty = -\frac{A}{\lambda_T^2}\ln(1 - z).$$

两边除以 $A$ 并反解 $z$：

$$n\lambda_T^2 = -\ln(1 - z) \implies 1 - z = e^{-n\lambda_T^2} \implies z = 1 - e^{-n\lambda_T^2}.$$

由于对任何有限温度 $T \gt 0$ 都有 $n\lambda_T^2 \lt \infty$，故 $e^{-n\lambda_T^2} \gt 0$、$z \lt 1$ 严格成立，从而化学势精确为

$$\mu(T) = k_B T\ln z = k_B T\ln\!\left(1 - e^{-n\lambda_T^2}\right) \lt 0 \qquad (\forall\,T \gt 0),$$

再次确认二维自由空间不存在有限温相变。但在**有限大**的二维盒（总粒子数 $N$ 有限）中，基态占据数 $N_0 = \frac{z}{1 - z} \simeq e^{n\lambda_T^2}$ 会在 $e^{n\lambda_T^2} \sim N$、即 $n\lambda_T^2 \sim \ln N$ 时达到宏观可观量级，对应的有限尺度交叉温度为

$$k_B T^* \sim \frac{2\pi\hbar^2 n}{m\ln N}.$$

在真正的热力学极限 $N \to \infty$（$n$ 固定）下，$T^* \propto 1/\ln N \to 0$，有限温凝聚彻底消失。

</details>

## 参考

- **主线教材**：
  - D. V. Schroeder, *An Introduction to Thermal Physics*, §7.6（Bose–Einstein 凝聚的简明物理推导与冷原子实验联系）。
  - R. K. Pathria & P. D. Beale, *Statistical Mechanics* (3rd ed.), Chapter 7（§7.1 三维理想玻色气体热力学与热容尖峰的严格解析推导、Appendix D 玻色–爱因斯坦函数 $g_\nu(z)$ 的渐近展开、§7.2–7.4 谐振子势阱与液氦超流讨论）。
  - K. Huang, *Statistical Mechanics* (2nd ed.), Chapter 12（热力学极限下的严格处理与两相共存图像）。
  - C. J. Pethick & H. Smith, *Bose–Einstein Condensation in Dilute Gases* (2nd ed.), Chapters 1–2（冷原子势阱 BEC、宏观波函数与弱相互作用 Bogoliubov 图像）。
- **本仓库上下游笔记**：
  - 上游：[第 10 章 巨正则系综与化学势](10-grand-canonical-ensemble.md)、[第 12 章 量子统计](12-quantum-statistics.md)、[第 13 章 光子气体与黑体辐射](13-photon-gas-blackbody.md)。
  - 下游：凝聚态书[第 8 章 超导](../../condensed-matter/docs/08-superconductivity.md)（Cooper 对凝聚与规范 $U(1)$ 破缺）、凝聚态书[第 9 章 相变与临界现象](../../condensed-matter/docs/09-phase-transitions-criticality.md)（序参量与普适性）、QFT 书[自发对称性破缺：Goldstone 定理与 Higgs 机制](../../qft-sm/docs/stage-05-symmetry-group-theory/03-ssb-goldstone-higgs.md)（整体与规范 $U(1)$ 破缺的场论结构）。
