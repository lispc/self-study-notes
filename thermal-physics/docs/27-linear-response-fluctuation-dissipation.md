# 线性响应与涨落–耗散：Onsager 倒易关系、Brown 运动与 Einstein 关系

> 路线图位置：第 5 部分（非平衡浅尝）· 第 27 章（全书收官）
> 前置知识：[第 17 章 涨落理论](17-fluctuation-theory.md)（Einstein 涨落公式、高斯涨落与协方差）、第 26 章 Boltzmann 输运方程（`26-boltzmann-transport-equation.md`，近平衡输运与弛豫时间图像）；并与[量子力学书第 10 篇 线性响应与 Kubo 公式](../../quantum-mechanics/docs/10-linear-response-kubo.md)互补——那里讲严格量子 Kubo 公式，本篇讲经典近平衡不可逆热力学、随机微分方程与经典涨落–耗散定理。
> 学习目标：从局域平衡与守恒律导出熵产生率 $\dot S_{\mathrm{prod}} = \sum_i J_i X_i \ge 0$ 与线性本构关系 $J_i = \sum_j L_{ij} X_j$（以热电耦合为例）；结合 Einstein 涨落理论、Onsager 回归假说与微观时间反演对称性严格推导 Onsager–Casimir 倒易关系 $L_{ij}(\mathbf{B}) = \epsilon_i\epsilon_j L_{ji}(-\mathbf{B})$ 并导出热电 Kelvin 关系 $\Pi = T\mathcal{S}$；求解 Brown 运动的 Langevin 方程，由长时能量均分锁死噪声强度 $D_\xi = \gamma k_B T$，依次导出 Einstein 关系、Johnson–Nyquist 热噪声公式与 Green–Kubo 输运公式；厘清经典涨落–耗散定理如何升格为量子 Kubo 公式并衔接介观量子输运。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**近平衡态的宏观不可逆耗散与平衡态的自发微观涨落本质上是同一套微观动力学的两副面孔：微观时间反演对称性把看似无关的交叉输运锁进 Onsager 倒易关系，而驱动 Brown 粒子随机颤动的热库分子碰撞恰恰也是产生黏滞阻力的同一批碰撞，由此把摩擦、电阻、扩散系数与平衡态关联函数焊死在涨落–耗散定理与 Green–Kubo 公式之中。**

## 2. 近平衡线性不可逆热力学与热电耦合

### 2.1 局域平衡、熵产生率与广义流/热力学力

平衡热力学只比较始末平衡态，不回答"输运多快"。进入非平衡区，只要梯度足够缓和（宏观特征尺度远大于微观平均自由程 $\ell$、特征时间远大于碰撞时间 $\tau_c$），就可以引入**局域平衡假定**：把系统划分为足够小（宏观上可作点看）又足够大（包含大量粒子）的流体微元，每个微元内部的熵密度 $s$、内能密度 $u$ 与粒子数密度 $n$ 仍满足平衡热力学基本关系：

$$\mathrm{d}s = \frac{1}{T}\mathrm{d}u - \frac{\mu}{T}\mathrm{d}n.$$

考虑携带电荷 $q$ 的载流子在静电场 $\mathbf{E} = -\nabla\phi$ 中运动。引入**电化学势** $\tilde\mu \equiv \mu + q\phi$ 与总能量密度 $u_{\mathrm{tot}} = u + q n \phi$，则在固定外势下上述热力学微分等价于 $\mathrm{d}s = \frac{1}{T}\mathrm{d}u_{\mathrm{tot}} - \frac{\tilde\mu}{T}\mathrm{d}n$。粒子数与总能量满足局域守恒律：

$$\frac{\partial n}{\partial t} + \nabla\cdot\mathbf{J}_N = 0, \qquad \frac{\partial u_{\mathrm{tot}}}{\partial t} + \nabla\cdot\mathbf{J}_E = 0,$$

其中 $\mathbf{J}_N$ 是粒子流密度（电流密度 $\mathbf{J}_e = q\mathbf{J}_N$），$\mathbf{J}_E = \mathbf{J}_u + q\phi\mathbf{J}_N$ 是总能量流密度。将两个守恒律代入 $\partial_t s$ 并利用散度恒等式 $\nabla\cdot(f\mathbf{A}) = f\nabla\cdot\mathbf{A} + \mathbf{A}\cdot\nabla f$：

$$\frac{\partial s}{\partial t} = -\frac{1}{T}\nabla\cdot\mathbf{J}_E + \frac{\tilde\mu}{T}\nabla\cdot\mathbf{J}_N = -\nabla\cdot\!\left(\frac{\mathbf{J}_E - \tilde\mu\mathbf{J}_N}{T}\right) + \mathbf{J}_E\cdot\nabla\!\left(\frac{1}{T}\right) + \mathbf{J}_N\cdot\nabla\!\left(-\frac{\tilde\mu}{T}\right).$$

定义**热流密度** $\mathbf{J}_Q \equiv \mathbf{J}_E - \tilde\mu\mathbf{J}_N = \mathbf{J}_u - \mu\mathbf{J}_N$（总能量流扣除粒子输运携带的电化学势能）与**熵流密度** $\mathbf{J}_S \equiv \mathbf{J}_Q / T$。将 $\mathbf{J}_E = \mathbf{J}_Q + \tilde\mu\mathbf{J}_N$ 代入上式后两项，$\tilde\mu\mathbf{J}_N\cdot\nabla(1/T)$ 精确抵消，立得熵平衡方程：

$$\frac{\partial s}{\partial t} + \nabla\cdot\mathbf{J}_S = \sigma_s, \qquad \sigma_s = \mathbf{J}_Q\cdot\nabla\!\left(\frac{1}{T}\right) + \mathbf{J}_N\cdot\!\left(-\frac{\nabla\tilde\mu}{T}\right) \ge 0.$$

这里的非负源项 $\sigma_s$ 是局域熵产生率（热力学第二定律的局域形式）。一般地，对任意一组偏离平衡的广延量 $\alpha_i \equiv a_i - a_i^{\mathrm{eq}}$，孤立系总熵产生率总可以写成**广义流** $J_i \equiv \dot\alpha_i$ 与**共轭热力学力**（亲和势）$X_i \equiv \partial S / \partial \alpha_i$ 的双线性乘积之和：

$$\boxed{\;\dot S_{\mathrm{prod}} = \sum_i J_i X_i \ge 0\;}$$

### 2.2 线性本构关系与热电耦合

平衡态满足 $X_i = 0$ 且 $J_i = 0$。在**近平衡线性区**（热力学力很小），可将每个流按全部热力学力作一阶 Taylor 展开，得到**线性本构关系**：

$$\boxed{\;J_i = \sum_j L_{ij} X_j\;}$$

其中 $L_{ij}$ 称为**唯象输运系数**（或 Onsager 系数）。将本构关系代回第二定律 $\dot S_{\mathrm{prod}} = \sum_{i,j} L_{ij} X_i X_j \ge 0$，要求矩阵 $L$ 的对称部分 $\frac{1}{2}(L_{ij} + L_{ji})$ 半正定，特别地有 $L_{ii} \ge 0$ 与 $L_{ii}L_{jj} \ge \frac{1}{4}(L_{ij} + L_{ji})^2$。但需注意：第二定律对 $L_{ij}$ 的反对称部分 $\frac{1}{2}(L_{ij} - L_{ji})$ 毫无约束，因为反对称矩阵的二次型恒为零。

线性本构关系的精髓在于非对角项 $L_{ij}$ ($i \neq j$) 所描述的**交叉输运效应**。以各向同性导体中的**热电耦合**为例：取广义流为电流 $\mathbf{J}_e = q\mathbf{J}_N$ 与热流 $\mathbf{J}_Q$，由 $\sigma_s = \mathbf{J}_e\cdot\mathbf{X}_e + \mathbf{J}_Q\cdot\mathbf{X}_Q$ 读出共轭热力学力：

$$\mathbf{X}_e = -\frac{\nabla(\tilde\mu/q)}{T} \equiv \frac{\mathbf{E}^*}{T}, \qquad \mathbf{X}_Q = \nabla\!\left(\frac{1}{T}\right) = -\frac{\nabla T}{T^2},$$

其中 $\mathbf{E}^* \equiv -\nabla(\tilde\mu/q) = \mathbf{E} - \frac{1}{q}\nabla\mu$ 为实验电压表直接测得的有效电动势场（含化学势梯度贡献）。线性本构方程写为

$$\mathbf{J}_e = L_{ee}\,\frac{\mathbf{E}^*}{T} - L_{eQ}\,\frac{\nabla T}{T^2},$$

$$\mathbf{J}_Q = L_{Qe}\,\frac{\mathbf{E}^*}{T} - L_{QQ}\,\frac{\nabla T}{T^2}.$$

由此直接读出四个可测宏观系数：
1. **等温电导率**（$\nabla T = 0$）：$\mathbf{J}_e = \sigma\mathbf{E}^*$，故 $\sigma = L_{ee}/T$。
2. **Seebeck 系数（温差电动势率）** $\mathcal{S}$：开路条件（$\mathbf{J}_e = 0$）下温度梯度诱导出电势差 $\mathbf{E}^* = \mathcal{S}\nabla T$，令第一式为零立得

$$\mathcal{S} = \frac{L_{eQ}}{T L_{ee}}.$$

3. **Peltier 系数** $\Pi$：等温条件（$\nabla T = 0$）下通电流伴随可逆热流 $\mathbf{J}_Q = \Pi\,\mathbf{J}_e$，两式相比立得

$$\Pi = \frac{L_{Qe}}{L_{ee}}.$$

4. **开路热导率** $\kappa$：在 $\mathbf{J}_e = 0$ 条件下消去 $\mathbf{E}^*$ 代入第二式，得 $\mathbf{J}_Q = -\kappa\nabla T$，其中

$$\kappa = \frac{1}{T^2}\left(L_{QQ} - \frac{L_{Qe}L_{eQ}}{L_{ee}}\right).$$

仅从现象热力学看，温差生电的 $L_{eQ}$ 与通电致冷的 $L_{Qe}$ 是两种截然不同的实验现象，彼此毫无关联的理由。把它们绑在一起的，正是下一节的微观时间反演对称性。

## 3. Onsager 倒易关系的微观推导与 Kelvin 关系

### 3.1 涨落分布与静态协方差恒等式

回到[第 17 章](17-fluctuation-theory.md)的 Einstein 涨落理论。设一组宏观偏离量 $\boldsymbol{\alpha} = (\alpha_1, \dots, \alpha_n)$ 描述孤立系围绕平衡态的涨落，总熵在平衡态附近展开至二阶为

$$\Delta S(\boldsymbol{\alpha}) = -\frac{1}{2}\sum_{i,j} g_{ij}\,\alpha_i \alpha_j, \qquad P(\boldsymbol{\alpha}) = C\exp\!\left(\frac{\Delta S(\boldsymbol{\alpha})}{k_B}\right),$$

其中 $g_{ij} = g_{ji}$ 为正定对称矩阵。共轭热力学力是 $X_i \equiv \partial\Delta S/\partial\alpha_i = -\sum_j g_{ij}\alpha_j$。注意到 $\partial P/\partial \alpha_j = (X_j / k_B) P$，通过一次分部积分（无穷远处边界项指数衰减为零）立得关键静态恒等式：

$$\langle \alpha_i X_j \rangle = \int \mathrm{d}\boldsymbol{\alpha}\,\alpha_i \left(k_B \frac{\partial P}{\partial \alpha_j}\right) = -k_B \int \mathrm{d}\boldsymbol{\alpha}\,\frac{\partial \alpha_i}{\partial \alpha_j}\,P(\boldsymbol{\alpha}) = -k_B \delta_{ij}.$$

该式与具体矩阵 $g_{ij}$ 无关，是高斯平衡涨落的普适性质。

### 3.2 微观时间反演对称性与两时关联互易性

考察热平衡态下的两时关联函数 $C_{ij}(\tau; \mathbf{B}) \equiv \langle \alpha_i(0)\alpha_j(\tau)\rangle_{\mathbf{B}}$，其中 $\mathbf{B}$ 表示外磁场（若系统绕轴旋转，角速度 $\boldsymbol{\Omega}$ 同理）。在经典微观力学（或量子力学）中，施加时间反演操作 $\mathcal{T}$：所有粒子坐标不变 $\mathbf{r}_a \mapsto \mathbf{r}_a$，动量反号 $\mathbf{p}_a \mapsto -\mathbf{p}_a$，同时翻转外磁场 $\mathbf{B} \mapsto -\mathbf{B}$ 以保持 Lorentz 力 $q\mathbf{v}\times\mathbf{B}$ 方向不变。于是，若 $\Gamma(t)$ 是磁场 $\mathbf{B}$ 中的一条合法相空间轨迹，则 $\tilde\Gamma(t) \equiv \mathcal{T}\Gamma(-t)$ 必是磁场 $-\mathbf{B}$ 中的一条合法轨迹，且满足相空间体积守恒与能量不变 $H(\mathcal{T}\Gamma; -\mathbf{B}) = H(\Gamma; \mathbf{B})$。

设每个宏观观测量在时间反演下具有确定宇称 $\epsilon_i = \pm 1$（如能量、粒子数密度为偶 $\epsilon_i = +1$；动量、磁化强度、电流为奇 $\epsilon_i = -1$），即 $\alpha_i(\mathcal{T}\Gamma) = \epsilon_i \alpha_i(\Gamma)$。对平衡态系综取平均，把积分变量由 $\Gamma_0$ 换为 $\tilde\Gamma_0 = \mathcal{T}\Gamma_0$：

$$\langle \alpha_i(0)\alpha_j(\tau)\rangle_{\mathbf{B}} = \epsilon_i \epsilon_j \langle \alpha_i(0)\alpha_j(-\tau)\rangle_{-\mathbf{B}}.$$

再由平衡态的时间平移不变性（把时间轴整体右移 $\tau$），有 $\langle \alpha_i(0)\alpha_j(-\tau)\rangle_{-\mathbf{B}} = \langle \alpha_i(\tau)\alpha_j(0)\rangle_{-\mathbf{B}}$。由于经典观测量可交换顺序，最终得到**微观可逆性关联恒等式**：

$$\langle \alpha_i(0)\alpha_j(\tau)\rangle_{\mathbf{B}} = \epsilon_i \epsilon_j \langle \alpha_j(0)\alpha_i(\tau)\rangle_{-\mathbf{B}}.$$

### 3.3 Onsager 回归假说与倒易关系

如何把微观关联函数翻译成宏观唯象系数 $L_{ij}$？1931 年 Onsager 提出了著名的**回归假说**（regression hypothesis）：在宏观上，系统无法分辨一个微小的偏离态 $\boldsymbol{\alpha}(0)$ 是由外部微扰人为制造的，还是由平衡态热涨落自发产生的；因此，给定初值 $\boldsymbol{\alpha}(0)$ 后，自发涨落向平衡态回归的条件平均值 $\overline{\alpha_j(\tau)}^{\,\boldsymbol{\alpha}(0)}$ 服从与宏观非平衡弛豫完全相同的线性唯象方程。

选取粗粒时间步长 $\tau$ 满足时间尺度分离 $\tau_{\mathrm{micro}} \ll \tau \ll \tau_{\mathrm{macro}}$（远长于分子碰撞记忆时间，使马尔可夫唯象律成立；又远短于宏观弛豫时间，可用差商代替导数）：

$$\frac{\overline{\alpha_j(\tau)}^{\,\boldsymbol{\alpha}(0)} - \alpha_j(0)}{\tau} = \sum_k L_{jk}(\mathbf{B})\,X_k(0).$$

将上节的微观可逆性等式两端分别减去等时关联 $\langle \alpha_i(0)\alpha_j(0)\rangle_{\mathbf{B}} = \epsilon_i\epsilon_j\langle \alpha_j(0)\alpha_i(0)\rangle_{-\mathbf{B}}$，再同除以 $\tau$：

$$\left\langle \alpha_i(0)\,\frac{\alpha_j(\tau) - \alpha_j(0)}{\tau}\right\rangle_{\mathbf{B}} = \epsilon_i\epsilon_j \left\langle \alpha_j(0)\,\frac{\alpha_i(\tau) - \alpha_i(0)}{\tau}\right\rangle_{-\mathbf{B}}.$$

对等式两侧先固定初态 $\boldsymbol{\alpha}(0)$ 取条件平均（代入回归假说），再对初态做平衡平均：

$$\sum_k L_{jk}(\mathbf{B})\langle \alpha_i(0) X_k(0)\rangle_{\mathbf{B}} = \epsilon_i\epsilon_j \sum_k L_{ik}(-\mathbf{B})\langle \alpha_j(0) X_k(0)\rangle_{-\mathbf{B}}.$$

代入静态恒等式 $\langle \alpha_i X_k\rangle = -k_B \delta_{ik}$，求和瞬间坍缩，交换指标 $i \leftrightarrow j$ 即得 **Onsager–Casimir 倒易关系**：

$$\boxed{\;L_{ij}(\mathbf{B}) = \epsilon_i\epsilon_j L_{ji}(-\mathbf{B})\;}$$

当外磁场为零且所有变量时间反演宇称相同时，化为对称的 **Onsager 倒易关系** $L_{ij} = L_{ji}$。这是非平衡统计物理的第一座丰碑——它证明了宏观不可逆矩阵的对称性源于微观动力学的时间可逆性。

### 3.4 立即推论：热电 Kelvin 关系

回到 2.2 节的热电耦合：电荷密度与能量密度在时间反演下均为偶（$\epsilon_e = \epsilon_Q = +1$）。在无外磁场时，Onsager 倒易关系直接断定 $L_{Qe} = L_{eQ}$。将此代回 $\mathcal{S} = L_{eQ}/(T L_{ee})$ 与 $\Pi = L_{Qe}/L_{ee}$，立刻得到热电学中著名的**第二 Kelvin 关系**：

$$\boxed{\;\Pi = T\mathcal{S}\;}$$

历史上，William Thomson（Kelvin 勋爵）早在 1854 年就凭准静态热机论证猜出此式，却始终无法在宏观热力学框架内给出无漏洞证明（因为伴随不可逆的焦耳热与热传导）；直到 77 年后 Onsager 倒易关系才为之奠定严格微观基础。此外，在存在外磁场 $\mathbf{B}$ 时，电导张量满足 $\sigma_{\alpha\beta}(\mathbf{B}) = \sigma_{\beta\alpha}(-\mathbf{B})$：对各向同性介质（$\sigma_{xy} = -\sigma_{yx}$），横向 Hall 电导必为 $\mathbf{B}$ 的奇函数，且对焦耳耗散 $\mathbf{J}_e\cdot\mathbf{E}$ 零贡献。

## 4. Brown 运动与 Langevin 方程

### 4.1 动力学拆解与高斯白噪声

从宏观连续介质转向单个介观粒子，最经典的非平衡模型是 1827 年发现的 **Brown 运动**：一个质量为 $m$ 的微粒浸没在温度为 $T$ 的液体中。液体分子的质量远小于微粒、碰撞频率极高（碰撞关联时间 $\tau_c \sim 10^{-13}\,\mathrm{s}$ 远小于微粒速度弛豫时间 $\tau_v$）。1908 年 Langevin 把流体分子作用在微粒上的总力拆成两部分：慢变的平均阻尼力 $-\gamma v$（对半径 $a$、黏度 $\eta$ 的球体即 Stokes 阻力 $\gamma = 6\pi\eta a$）与快变的零均值随机碰撞力 $\xi(t)$。一维 **Langevin 方程**写为

$$\boxed{\;m\frac{\mathrm{d}v}{\mathrm{d}t} = -\gamma v + \xi(t)\;}$$

在时间尺度 $t \gg \tau_c$ 上，不同时刻的分子碰撞统计独立，故可将 $\xi(t)$ 理想化为**高斯白噪声**：

$$\langle \xi(t)\rangle = 0, \qquad \langle \xi(t)\xi(t')\rangle = 2 D_\xi\,\delta(t - t'),$$

其中噪声强度 $D_\xi \gt 0$ 暂为待定常数。

### 4.2 速度自关联函数与噪声强度的锁死

记速度弛豫速率 $\Gamma \equiv \gamma / m = 1/\tau_v$。给定初速 $v(0) = v_0$，一阶线性常微分方程的精确形式解为

$$v(t) = v_0 e^{-\Gamma t} + \frac{1}{m}\int_0^t \mathrm{d}s\,e^{-\Gamma(t - s)}\xi(s).$$

对噪声系综取平均，立刻看到平均速度按指数衰减 $\langle v(t)\rangle_{v_0} = v_0 e^{-\Gamma t}$。再计算均方速度：由于 $\langle \xi(s)\rangle = 0$，交叉项消失，留下

$$\langle v^2(t)\rangle_{v_0} = v_0^2 e^{-2\Gamma t} + \frac{1}{m^2}\int_0^t \mathrm{d}s_1 \int_0^t \mathrm{d}s_2\,e^{-\Gamma(2t - s_1 - s_2)}\langle \xi(s_1)\xi(s_2)\rangle.$$

代入白噪声关联 $\langle \xi(s_1)\xi(s_2)\rangle = 2D_\xi\delta(s_1 - s_2)$ 完成积分：

$$\langle v^2(t)\rangle_{v_0} = v_0^2 e^{-2\Gamma t} + \frac{2 D_\xi}{m^2}\int_0^t \mathrm{d}s\,e^{-2\Gamma(t - s)} = v_0^2 e^{-2\Gamma t} + \frac{D_\xi}{m\gamma}\left(1 - e^{-2\Gamma t}\right).$$

物理约束在此刻登场：当 $t \gg \tau_v = m/\gamma$ 时，无论初速 $v_0$ 如何，微粒都必须与温度 $T$ 的热库达到热平衡，服从[第 9 章](09-classical-ideal-gas.md)的能量均分定理 $\frac{1}{2}m\langle v^2\rangle_{\mathrm{eq}} = \frac{1}{2}k_B T$。令 $t \to \infty$ 并对比 $\langle v^2\rangle_{\mathrm{eq}} = k_B T / m$，**噪声强度被热平衡条件唯一锁死**：

$$\boxed{\;D_\xi = \gamma k_B T \qquad\Longleftrightarrow\qquad \langle \xi(t)\xi(t')\rangle = 2\gamma k_B T\,\delta(t - t')\;}$$

这一关系称为**第二类涨落–耗散定理**：随机力的涨落方差 $2\gamma k_B T$ 与耗散阻尼系数 $\gamma$ 严格成正比。原因无比透明——耗散与涨落来自同一群热库分子的碰撞：若阻尼 $\gamma$ 增大，随机踢动必然同步增强，否则粒子要么冷却凝固，要么无限升温，违背热力学第二定律。

进一步，让初速 $v_0$ 也服从平衡 Maxwell 分布（$\langle v_0^2\rangle = k_B T / m$，且 $s \gt 0$ 时的噪声独立于 $v_0$），直接计算 $t \ge 0$ 时的稳态速度自关联函数 $\langle v(t)v(0)\rangle = \langle v_0^2\rangle e^{-\Gamma t}$。由时间平移与对称性，对任意时间差 $\tau$：

$$\boxed{\;\langle v(\tau)v(0)\rangle = \frac{k_B T}{m}\,e^{-\gamma\lvert\tau\rvert / m}\;}$$

（用同样方法可直接算出任意 $t_1, t_2 \gt 0$ 的稳态关联 $\langle v(t_1)v(t_2)\rangle = \frac{k_B T}{m}e^{-\Gamma\lvert t_1 - t_2\rvert}$，这正是经典的 Ornstein–Uhlenbeck 随机过程。）

### 4.3 均方位移：从短时弹道到长时扩散

设微粒初始位置 $x(0) = 0$，则 $x(t) = \int_0^t v(s)\,\mathrm{d}s$。在稳态速度分布下，均方位移完全由速度自关联函数的双重积分决定：

$$\langle x^2(t)\rangle = \int_0^t \mathrm{d}s_1 \int_0^t \mathrm{d}s_2\,\langle v(s_1)v(s_2)\rangle = 2\int_0^t \mathrm{d}\tau\,(t - \tau)\langle v(\tau)v(0)\rangle,$$

其中第二步利用了被积函数关于 $s_1 \leftrightarrow s_2$ 的对称性，并将积分变量换为 $\tau = s_1 - s_2$。代入 $\langle v(\tau)v(0)\rangle = \frac{k_B T}{m}e^{-\Gamma\tau}$ 逐项积分，得全时间段精确解：

$$\langle x^2(t)\rangle = \frac{2 k_B T}{\gamma}\left[t - \frac{m}{\gamma}\left(1 - e^{-\gamma t/m}\right)\right].$$

这一公式平滑连接了两种截然不同的动力学区间：
- **短时弹道区**（$t \ll m/\gamma$）：展开指数至二阶 $1 - e^{-\Gamma t} \approx \Gamma t - \frac{1}{2}\Gamma^2 t^2$，得 $\langle x^2(t)\rangle \simeq \frac{k_B T}{m} t^2 = \langle v^2\rangle t^2$——粒子尚未感受到流体阻尼，近似匀速直线运动；
- **长时扩散区**（$t \gg m/\gamma$）：指数项与常数项可忽略，得

$$\boxed{\;\langle x^2(t)\rangle \simeq \frac{2 k_B T}{\gamma}\,t = 2 D t\;}$$

在 $d$ 维空间中各分量独立，故 $\langle \mathbf{r}^2(t)\rangle \simeq 2 d D t$。均方位移与时间成线性关系而非平方关系，这正是微观无规行走与宏观 Fick 扩散方程 $\partial_t P = D\nabla^2 P$ 的标志。

## 5. 经典涨落–耗散定理的三副面孔

### 5.1 Einstein 关系与 Stokes–Einstein 公式

比较长时扩散 $\langle x^2(t)\rangle \sim 2Dt$ 与上节结果 $\frac{2k_B T}{\gamma}t$，立即读出 1905 年 Einstein 发现的里程碑式等式——**Einstein 关系**：

$$\boxed{\;D = \frac{k_B T}{\gamma} = \mu k_B T\;}$$

其中 $\mu \equiv 1/\gamma$ 是微粒的**迁移率**（施加恒定外力 $F_{\mathrm{ext}}$ 时的终端漂移速度为 $v_d = F_{\mathrm{ext}}/\gamma = \mu F_{\mathrm{ext}}$；若粒子带电 $q$，电迁移率 $\mu_e = q/\gamma$ 给出半导体物理中常用的 $D/\mu_e = k_B T / q$）。对半径为 $a$、流体黏度为 $\eta$ 的球形胶体粒子，代入 $\gamma = 6\pi\eta a$ 即得 **Stokes–Einstein 关系** $D = \frac{k_B T}{6\pi\eta a}$。

该关系也可以从纯平衡热力学直接验证：把悬浮粒子置于外势 $U(x)$ 中，稳态平衡时扩散流 $-D\partial_x n$ 与外力漂移流 $-\mu n\partial_x U$ 必须处处抵消。代入平衡 Boltzmann 分布 $n(x) \propto \exp[-U(x)/(k_B T)]$，立刻得到 $(D/(k_B T) - \mu) n\partial_x U = 0 \implies D = \mu k_B T$。历史上，Perrin 正是通过测量悬浮微粒的扩散系数 $D$，由 Stokes–Einstein 关系测定了 Boltzmann 常数 $k_B$ 与 Avogadro 常数 $N_A$，一举终结了关于原子是否真实存在的百年争论。

### 5.2 Johnson–Nyquist 热噪声公式

涨落–耗散的普适性远不止于机械粒子。考虑一个由电阻 $R$ 与电感 $L$ 串联而成的闭合电路，置于温度 $T$ 的热平衡环境中，不接任何外部电源。电阻内部载流子的热运动会产生一个等效的随机电动势 $\mathcal{E}(t)$，由 Kirchhoff 电压定律：

$$L\frac{\mathrm{d}I}{\mathrm{d}t} + R I = \mathcal{E}(t).$$

该方程与 Langevin 方程 $m\dot v + \gamma v = \xi(t)$ **数学完全同构**，只需作一一替换：$m \leftrightarrow L$、$\gamma \leftrightarrow R$、$v \leftrightarrow I$、$\xi \leftrightarrow \mathcal{E}$。平衡态下电感储存的磁能满足能量均分 $\frac{1}{2}L\langle I^2\rangle_{\mathrm{eq}} = \frac{1}{2}k_B T$，因此直接套用 4.2 节结果就锁死了热噪声电动势的白噪声关联：

$$\langle \mathcal{E}(t)\mathcal{E}(t')\rangle = 2 k_B T R\,\delta(t - t').$$

由 Wiener–Khinchin 定理，随机信号的双边功率谱密度是其自关联函数的 Fourier 变换：

$$S_V^{\mathrm{2\text{-}sided}}(\omega) = \int_{-\infty}^{\infty} \langle \mathcal{E}(t)\mathcal{E}(0)\rangle\,e^{i\omega t}\,\mathrm{d}t = 2 k_B T R.$$

电子学与实验测量中惯用**单边功率谱密度** $S_V(\omega) = 2 S_V^{\mathrm{2\text{-}sided}}(\omega)$（把正负频率 $\pm\omega$ 合并，使总均方电压按正频率积分 $\langle V^2\rangle = \int_0^\infty S_V(\omega)\,\frac{\mathrm{d}\omega}{2\pi} = \int_0^\infty S_V(f)\,\mathrm{d}f$），由此即得 **Johnson–Nyquist 热噪声公式**（1928 年）：

$$\boxed{\;S_V(\omega) = 4 k_B T R \qquad\Longleftrightarrow\qquad \langle V_{\mathrm{noise}}^2\rangle_{\Delta f} = 4 k_B T R\,\Delta f\;}$$

任何耗散元件（电阻 $R$）在有限温度下必然是噪声源，且噪声谱完全独立于电阻的微观材料细节（金属、碳膜、电解液皆然）。顺带指出，白噪声谱在 $\omega \to \infty$ 时积分发散——这正是一维传输线上经典黑体辐射的 Rayleigh–Jeans 紫外灾难；当 $\hbar\omega \gtrsim k_B T$ 时，经典因子 $k_B T$ 会被量子因子 $\frac{\hbar\omega}{2}\coth\!\left(\frac{\hbar\omega}{2 k_B T}\right)$（或扣除零点能的 $\frac{\hbar\omega}{e^{\beta\hbar\omega}-1}$）自然截断。

### 5.3 Green–Kubo 输运公式与一般经典 FDT

回头再看 4.3 节的均方位移积分式。将 $\langle x^2(t)\rangle / (2t)$ 取长时极限 $t \to \infty$：

$$D = \lim_{t\to\infty}\frac{\langle x^2(t)\rangle}{2t} = \lim_{t\to\infty}\int_0^t \left(1 - \frac{\tau}{t}\right)\langle v(\tau)v(0)\rangle_{\mathrm{eq}}\,\mathrm{d}\tau = \int_0^\infty \langle v(\tau)v(0)\rangle_{\mathrm{eq}}\,\mathrm{d}\tau.$$

只要速度自关联函数衰减得足够快（快于 $1/\tau$），上式就**不再依赖 Langevin 方程或白噪声假定**，对任意相互作用多体流体严格成立！这就是 **Green–Kubo 输运公式**（扩散情形）：

$$\boxed{\;D = \int_0^\infty \langle v(t)v(0)\rangle_{\mathrm{eq}}\,\mathrm{d}t\;}$$

这一范式对全部线性输运系数普适——任何宏观输运系数都等于相应微观流密度在平衡态下的时间自关联积分（表中各流均为体积 $V$ 上的空间平均值，如 $J_{e,x} = \frac{1}{V}\sum_a q_a v_{a,x}$）：

| 宏观输运系数 | 微观流密度 | Green–Kubo 表达式 |
|---|---|---|
| 自扩散系数 $D$ | 单粒子速度 $v_x$ | $D = \int_0^\infty \langle v_x(t)v_x(0)\rangle_{\mathrm{eq}}\,\mathrm{d}t$ |
| 直流电导率 $\sigma_{xx}$ | 电流密度 $J_{e,x}$ | $\sigma_{xx} = \frac{V}{k_B T}\int_0^\infty \langle J_{e,x}(t)J_{e,x}(0)\rangle_{\mathrm{eq}}\,\mathrm{d}t$ |
| 热导率 $\kappa$ | 热流密度 $J_{Q,x}$ | $\kappa = \frac{V}{k_B T^2}\int_0^\infty \langle J_{Q,x}(t)J_{Q,x}(0)\rangle_{\mathrm{eq}}\,\mathrm{d}t$ |
| 剪切黏度 $\eta$ | 动量流（应力）$\Pi_{xy}$ | $\eta = \frac{V}{k_B T}\int_0^\infty \langle \Pi_{xy}(t)\Pi_{xy}(0)\rangle_{\mathrm{eq}}\,\mathrm{d}t$ |

上述所有关系都可以收拢进一条统一的**一般经典涨落–耗散定理（第一类 FDT）**。考虑未微扰哈密顿量为 $H_0$ 的经典平衡体系，施加弱外场 $F(t)$ 耦合到可观测量 $A$，即 $H(t) = H_0 - A F(t)$。线性响应函数 $\chi(t)$ 定义为

$$\delta\langle A(t)\rangle = \int_{-\infty}^t \chi(t - t')F(t')\,\mathrm{d}t' \quad\Longleftrightarrow\quad \delta\langle A\rangle(\omega) = \chi(\omega)F(\omega), \quad \chi(\omega) \equiv \chi'(\omega) + i\chi''(\omega).$$

为导出 $\chi(t)$ 与平衡态关联函数 $C_{AA}(t) \equiv \langle \delta A(t)\delta A(0)\rangle_0$ 的精确关系，设想一个**阶跃外场实验**：在 $t \lt 0$ 时一直施加微弱恒定外场 $F_0$，使体系在 $t = 0$ 处于静态平衡 $\rho(0) = Z^{-1}e^{-\beta(H_0 - A F_0)}$；在 $t = 0$ 瞬间突然撤去外场（$F(t) = F_0\theta(-t)$）。把 $\rho(0)$ 对 $F_0$ 展开至一阶：

$$\rho(0) = \rho_0\left[1 + \beta F_0\,\delta A + \mathcal{O}(F_0^2)\right], \qquad \delta A \equiv A - \langle A\rangle_0.$$

在 $t \gt 0$ 时体系按自由哈密顿量 $H_0$ 演化，因此观测量的弛豫值为

$$\delta\langle A(t)\rangle = \int \mathrm{d}\Gamma\,\rho(0)\,A(\Gamma(t)) - \langle A\rangle_0 = \frac{F_0}{k_B T}\langle \delta A(t)\delta A(0)\rangle_0 = \frac{F_0}{k_B T}\,C_{AA}(t).$$

另一方面，直接把 $F(t') = F_0\theta(-t')$ 代入线性响应定义：

$$\delta\langle A(t)\rangle = F_0\int_{-\infty}^0 \chi(t - t')\,\mathrm{d}t' = F_0\int_t^\infty \chi(s)\,\mathrm{d}s.$$

比较两式并对 $t \gt 0$ 求导，立得**时域经典涨落–耗散定理**：

$$\boxed{\;\chi(t) = -\frac{\theta(t)}{k_B T}\frac{\mathrm{d}}{\mathrm{d}t}C_{AA}(t)\;}$$

对其作 Fourier 变换 $\chi(\omega) = \int_0^\infty e^{i\omega t}\chi(t)\,\mathrm{d}t$，经一次分部积分得 $\chi(\omega) = \frac{1}{k_B T}\left[C_{AA}(0) + i\omega\int_0^\infty e^{i\omega t}C_{AA}(t)\,\mathrm{d}t\right]$。因为经典关联函数实且偶（$C_{AA}(-t) = C_{AA}(t)$），取虚部 $\chi''(\omega) = \mathrm{Im}\,\chi(\omega)$ 并对照双边涨落功率谱 $S_{AA}(\omega) \equiv \int_{-\infty}^\infty e^{i\omega t}C_{AA}(t)\,\mathrm{d}t = 2\int_0^\infty \cos(\omega t)C_{AA}(t)\,\mathrm{d}t$，便得到**频域经典涨落–耗散定理**：

$$\boxed{\;S_{AA}(\omega) = \frac{2 k_B T}{\omega}\,\chi''(\omega)\;}$$

（注：此处取 $H' = -A F(t)$，耗散率正比于 $+\omega\chi''(\omega) = +\omega\,\mathrm{Im}\,\chi(\omega) \ge 0$；而在[量子力学书第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md)中取 $H' = +B F(t)$，故那里定义 $\chi'' \equiv -\mathrm{Im}\,\chi^R$，两者物理完全一致。）以 Brown 粒子位置 $A = x$ 检验：由 $m\ddot x + \gamma\dot x = F(t)$ 得 $\chi_{xx}(\omega) = (-m\omega^2 - i\gamma\omega)^{-1}$，故 $\chi''_{xx}(\omega) = \gamma / (m^2\omega^3 + \gamma^2\omega)$，代入经典 FDT 得速度谱 $S_{vv}(\omega) = \omega^2 S_{xx}(\omega) = \frac{2\gamma k_B T}{m^2\omega^2 + \gamma^2}$，与直接对 $C_{vv}(t) = \frac{k_B T}{m}e^{-\gamma\lvert t\rvert/m}$ 作 Fourier 变换的结果分毫不差！

## 6. 全书收官：从经典 FDT 到量子 Kubo 与介观输运

### 6.1 从 Poisson 括号到量子对易子：升格为量子 Kubo 公式

经典 FDT 与量子线性响应之间只有一步正则量子化之遥。在经典相空间里，利用 $\rho_0 \propto e^{-\beta H_0}$ 与分部积分恒等式 $\int \rho_0\{A, B\}_{\mathrm{PB}}\,\mathrm{d}\Gamma = -\int A\{\rho_0, B\}_{\mathrm{PB}}\,\mathrm{d}\Gamma = -\beta\langle A\dot B\rangle_0$，再结合稳态性质 $-\langle A(t)\dot B(0)\rangle_0 = \frac{\mathrm{d}}{\mathrm{d}t}\langle A(t)B(0)\rangle_0$，可将时域经典 FDT 改写为经典的 Poisson 括号形式：

$$\chi_{AB}(t) = -\frac{\theta(t)}{k_B T}\frac{\mathrm{d}}{\mathrm{d}t}\langle \delta A(t)\delta B(0)\rangle_0 = -\theta(t)\langle \{A(t), B(0)\}_{\mathrm{PB}}\rangle_0.$$

按照正则量子化规则 $\{A, B\}_{\mathrm{PB}} \longmapsto \frac{1}{i\hbar}[\hat A, \hat B]$，这一表达式立即升格为**量子 Kubo 公式**（对应 $H' = -\hat B F(t)$ 约定）：

$$\boxed{\;\chi^R_{AB}(t) = \frac{i}{\hbar}\theta(t)\langle [\hat A(t), \hat B(0)]\rangle_0\;}$$

严格微扰推导与谱表示见[量子力学书第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md)。在频域中，由于量子算符不对易导致 $S_{AA}(\omega)$ 不再是偶函数（它满足量子细致平衡 $S_{AA}(-\omega) = e^{-\beta\hbar\omega} S_{AA}(\omega)$），经典 FDT 升格为**量子涨落–耗散定理**：

$$S_{AA}(\omega) = \frac{2\hbar}{1 - e^{-\beta\hbar\omega}}\,\chi''(\omega), \qquad \bar S_{AA}(\omega) \equiv \frac{S_{AA}(\omega) + S_{AA}(-\omega)}{2} = \hbar\coth\!\left(\frac{\beta\hbar\omega}{2}\right)\chi''(\omega).$$

检验两个极限：
- **经典高温低频极限**（$\hbar\omega \ll k_B T$）：$\hbar\coth(\beta\hbar\omega/2) \approx 2 k_B T/\omega$，精确回到 $S_{AA}(\omega) = \frac{2 k_B T}{\omega}\chi''(\omega)$；
- **量子零温极限**（$T \to 0$）：热涨落彻底冻结，但对称化涨落谱并不归零，而是趋向 $\bar S_{AA}(\omega) \to \hbar\,\mathrm{sgn}(\omega)\,\chi''(\omega)$——零点涨落与自发辐射接管了耗散通道。

### 6.2 通向下游与全书回望

至此，《热力学与统计力学》主线全部收官。站在第 27 章向外望去，两条主要的下游高速公路清晰展开：
- **量子多体响应与凝聚态实验**：[量子力学书第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md)接过本篇末尾的量子 Kubo 公式，将其展开为 Drude 电导、自旋磁化率、介电屏蔽与中子散射动态结构因子四台通用机器，成为整个凝聚态书的实验接口。
- **介观量子输运**：当导体尺寸缩小到低于电子平均自由程 $\ell$ 与相位相干长度 $L_\phi$ 时，本章依赖的"局域平衡"与经典扩散图像瓦解，输运由散射矩阵透射率与量子 Kubo 公式接管（[凝聚态书第 10 章 量子输运](../../condensed-matter/docs/10-quantum-transport.md)）：电导量子化为 $2e^2/h$ 的整数倍，非平衡散粒噪声与平衡 Johnson–Nyquist 热噪声同台竞技，而无耗散的横向量子 Hall 电导正是 Onsager 关系允许的反对称无耗散通道的拓扑化身。

回望全书：第 1–4 章的现象热力学画出了宏观定律的轮廓，第 6–14 章的微观系综赋予其统计生命，第 16–20 章用公理化、涨落理论与不可逆性回答了"为什么"，第 22–24 章踏入相互作用与临界普适性，最终在第 26–27 章把平衡态的涨落与非平衡态的耗散重新合二为一——平衡态的熵函数不仅统治静态热力学，更通过时间反演对称性与涨落–耗散定理，悄悄决定了系统偏离平衡时的全部线性动力学。

## 小结

- **近平衡线性不可逆热力学**：局域熵产生率 $\dot S_{\mathrm{prod}} = \sum_i J_i X_i \ge 0$ 定义广义流 $J_i$ 与热力学力 $X_i$；线性本构关系 $J_i = \sum_j L_{ij} X_j$ 描述直接输运与交叉输运（如热电耦合）。
- **Onsager–Casimir 倒易关系**：结合 Einstein 高斯涨落（$\langle \alpha_i X_j\rangle = -k_B\delta_{ij}$）、微观时间反演对称性与 Onsager 回归假说，证得 $L_{ij}(\mathbf{B}) = \epsilon_i\epsilon_j L_{ji}(-\mathbf{B})$；对热电耦合直接导出 Kelvin 关系 $\Pi = T\mathcal{S}$。
- **Langevin 方程与 Brown 运动**：$m\dot v = -\gamma v + \xi(t)$ 结合长时能量均分 $\langle v^2\rangle = k_B T/m$ 唯一锁死白噪声强度 $D_\xi = \gamma k_B T$；速度自关联 $\langle v(\tau)v(0)\rangle = \frac{k_B T}{m}e^{-\gamma\lvert\tau\rvert/m}$，均方位移从短时弹道 $\frac{k_B T}{m}t^2$ 过渡到长时扩散 $2Dt$。
- **经典涨落–耗散定理的统一**：同一热库碰撞同时给出 Einstein 关系 $D = k_B T/\gamma = \mu k_B T$、Johnson–Nyquist 热噪声 $S_V(\omega) = 4 k_B T R$、Green–Kubo 公式 $D = \int_0^\infty \langle v(t)v(0)\rangle\,\mathrm{d}t$，以及一般经典 FDT $S_{AA}(\omega) = \frac{2k_B T}{\omega}\chi''(\omega)$。
- **量子与介观接口**：将经典 Poisson 括号替换为 $\frac{1}{i\hbar}[\hat A,\hat B]$ 即升格为量子 Kubo 公式（[量子力学书第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md)），并进一步通往介观量子输运（[凝聚态书第 10 章](../../condensed-matter/docs/10-quantum-transport.md)）。

## 自检问题

**1.** 从 2.2 节无磁场下的热电线性本构方程出发：（a）说明开路热导率 $\kappa \ge 0$ 如何等价于熵产生率非负给出的行列式条件；（b）将电流 $J_e$ 与温度梯度 $\partial_x T$ 选为自变量改写 $E^*$ 与 $J_Q$，结合局域能量守恒与第二 Kelvin 关系 $\Pi = T\mathcal{S}$ 推导出稳态一维导体中 Thomson 热的**第一 Kelvin 关系** $\tau_T = T\,\mathrm{d}\mathcal{S}/\mathrm{d}T$。

<details markdown="1"><summary>点击显示答案</summary>

**（a）热导率非负与第二定律**：无磁场时由 Onsager 倒易关系有 $L_{Qe} = L_{eQ}$。局域熵产生率 $\sigma_s = L_{ee} X_e^2 + 2 L_{eQ} X_e X_Q + L_{QQ} X_Q^2 \ge 0$ 对任意实数 $X_e, X_Q$ 成立，等价于实对称矩阵 $\begin{pmatrix} L_{ee} & L_{eQ} \\ L_{eQ} & L_{QQ} \end{pmatrix}$ 半正定，即

$$L_{ee} \ge 0, \qquad L_{QQ} \ge 0, \qquad L_{ee}L_{QQ} - L_{eQ}^2 \ge 0.$$

假设电导率 $\sigma = L_{ee}/T \gt 0$，则开路热导率 $\kappa = \frac{1}{T^2}\left(L_{QQ} - \frac{L_{eQ}^2}{L_{ee}}\right) = \frac{L_{ee}L_{QQ} - L_{eQ}^2}{T^2 L_{ee}} \ge 0$ 与上述行列式条件完全等价。$\checkmark$

**（b）第一 Kelvin 关系推导**：由 $J_e = L_{ee}\frac{E^*}{T} - L_{eQ}\frac{\partial_x T}{T^2}$ 与 $\sigma = L_{ee}/T$、$\mathcal{S} = L_{eQ}/(T L_{ee})$，解出有效电场：

$$E^* = \frac{J_e}{\sigma} + \mathcal{S}\,\partial_x T.$$

将 $\frac{E^*}{T} = \frac{J_e}{L_{ee}} + \frac{L_{eQ}}{L_{ee}}\frac{\partial_x T}{T^2}$ 代入 $J_Q = L_{Qe}\frac{E^*}{T} - L_{QQ}\frac{\partial_x T}{T^2}$，得

$$J_Q = \frac{L_{Qe}}{L_{ee}} J_e - \frac{1}{T^2}\left(L_{QQ} - \frac{L_{Qe}L_{eQ}}{L_{ee}}\right)\partial_x T = \Pi J_e - \kappa\,\partial_x T.$$

考虑一维均匀截面导体在稳态下通恒定电流（$\partial_x J_e = 0$）。由总能量流 $J_E = J_Q + (\tilde\mu/q)J_e$ 与 $-\partial_x(\tilde\mu/q) = E^*$，局域能量守恒 $\partial_t u + \partial_x J_E = 0$ 改写为

$$\frac{\partial u}{\partial t} + \partial_x J_Q = E^* J_e.$$

将 $J_Q = \Pi J_e - \kappa\partial_x T$ 与 $E^* = J_e/\sigma + \mathcal{S}\partial_x T$ 代入，并注意到 $\Pi = \Pi(T)$ 导致 $\partial_x(\Pi J_e) = J_e(\mathrm{d}\Pi/\mathrm{d}T)\partial_x T$：

$$\frac{\partial u}{\partial t} - \partial_x(\kappa\partial_x T) = \frac{J_e^2}{\sigma} + \left(\mathcal{S} - \frac{\mathrm{d}\Pi}{\mathrm{d}T}\right) J_e\,\partial_x T.$$

右边第一项是不可逆焦耳热 $J_e^2/\sigma$，第二项是随电流反向而变号的可逆 **Thomson 热** $-\tau_T J_e\,\partial_x T$。代入第二 Kelvin 关系 $\Pi = T\mathcal{S}$，有 $\frac{\mathrm{d}\Pi}{\mathrm{d}T} = \mathcal{S} + T\frac{\mathrm{d}\mathcal{S}}{\mathrm{d}T}$，因此

$$\tau_T = \frac{\mathrm{d}\Pi}{\mathrm{d}T} - \mathcal{S} = T\frac{\mathrm{d}\mathcal{S}}{\mathrm{d}T}. \qquad \blacksquare$$

</details>

**2.** 考虑一维谐振子浸在温度为 $T$ 的热库中，满足受迫 Langevin 方程 $m\ddot x + \gamma\dot x + m\omega_0^2 x = \xi(t)$，其中 $\langle \xi(t)\xi(t')\rangle = 2\gamma k_B T\,\delta(t - t')$。在频域求出位置涨落功率谱 $S_{xx}(\omega)$，直接验证经典 FDT $S_{xx}(\omega) = \frac{2k_B T}{\omega}\chi''_{xx}(\omega)$，并通过留数积分严格验证势能与动能均分 $\frac{1}{2}m\omega_0^2\langle x^2\rangle = \frac{1}{2}m\langle v^2\rangle = \frac{1}{2}k_B T$。

<details markdown="1"><summary>点击显示答案</summary>

**第一步（频域响应与功率谱）**：取 Fourier 变换 $\tilde x(\omega) = \int_{-\infty}^\infty e^{i\omega t} x(t)\,\mathrm{d}t$（故 $\mathrm{d}/\mathrm{d}t \mapsto -i\omega$），得

$$\big[m(\omega_0^2 - \omega^2) - i\gamma\omega\big]\tilde x(\omega) = \tilde\xi(\omega).$$

于是响应函数及其虚部为

$$\chi_{xx}(\omega) = \frac{1}{m(\omega_0^2 - \omega^2) - i\gamma\omega}, \qquad \chi''_{xx}(\omega) = \mathrm{Im}\,\chi_{xx}(\omega) = \frac{\gamma\omega}{m^2(\omega_0^2 - \omega^2)^2 + \gamma^2\omega^2}.$$

白噪声功率谱为 $S_{\xi\xi}(\omega) = 2\gamma k_B T$，因此位置涨落的双边功率谱为

$$S_{xx}(\omega) = \lvert\chi_{xx}(\omega)\rvert^2 S_{\xi\xi}(\omega) = \frac{2\gamma k_B T}{m^2(\omega_0^2 - \omega^2)^2 + \gamma^2\omega^2} = \frac{2 k_B T}{\omega}\,\chi''_{xx}(\omega). \qquad \checkmark$$

**第二步（留数积分验证能量均分）**：令 $\Gamma \equiv \gamma/m \gt 0$，需要计算积分族

$$I_n \equiv \int_{-\infty}^\infty \frac{\mathrm{d}\omega}{2\pi}\,\frac{2\Gamma\omega^{2n}}{(\omega^2 - \omega_0^2)^2 + \Gamma^2\omega^2}, \qquad n \in \{0, 1\},$$

则 $\langle x^2\rangle = \frac{k_B T}{m} I_0$，$\langle v^2\rangle = \int_{-\infty}^\infty \frac{\mathrm{d}\omega}{2\pi}\omega^2 S_{xx}(\omega) = \frac{k_B T}{m} I_1$。把分母因式分解为

$$(\omega^2 - \omega_0^2)^2 + \Gamma^2\omega^2 = (\omega^2 - i\Gamma\omega - \omega_0^2)(\omega^2 + i\Gamma\omega - \omega_0^2).$$

上半复平面（$\mathrm{Im}\,\omega \gt 0$）内恰有两个极点 $\omega_1, \omega_2$，它们是方程 $\omega^2 - i\Gamma\omega - \omega_0^2 = 0$ 的两根，由 Vieta 定理满足 $\omega_1 + \omega_2 = i\Gamma$、$\omega_1\omega_2 = -\omega_0^2$。在极点 $\omega = \omega_1$ 处，$\omega_1^2 - \omega_0^2 = i\Gamma\omega_1$，故第二个括号取值 $\omega_1^2 + i\Gamma\omega_1 - \omega_0^2 = 2i\Gamma\omega_1$，于是留数为

$$\mathrm{Res}_{\omega=\omega_1} = \frac{2\Gamma\omega_1^{2n}}{(\omega_1 - \omega_2)(2i\Gamma\omega_1)} = \frac{\omega_1^{2n-1}}{i(\omega_1 - \omega_2)}.$$

对称地，在 $\omega = \omega_2$ 处 $\mathrm{Res}_{\omega=\omega_2} = -\frac{\omega_2^{2n-1}}{i(\omega_1 - \omega_2)}$。在上半平面闭合围道（大圆弧贡献按 $\lvert\omega\rvert^{2n-4} \to 0$ 消失），由留数定理：

$$I_n = \frac{2\pi i}{2\pi}\left(\mathrm{Res}_{\omega=\omega_1} + \mathrm{Res}_{\omega=\omega_2}\right) = \frac{\omega_1^{2n-1} - \omega_2^{2n-1}}{\omega_1 - \omega_2}.$$

- 取 $n = 1$：$I_1 = 1 \implies \langle v^2\rangle = \frac{k_B T}{m} \implies \frac{1}{2}m\langle v^2\rangle = \frac{1}{2}k_B T$；
- 取 $n = 0$：$I_0 = \frac{\omega_1^{-1} - \omega_2^{-1}}{\omega_1 - \omega_2} = -\frac{1}{\omega_1\omega_2} = \frac{1}{\omega_0^2} \implies \langle x^2\rangle = \frac{k_B T}{m\omega_0^2} \implies \frac{1}{2}m\omega_0^2\langle x^2\rangle = \frac{1}{2}k_B T$。

可见无论欠阻尼、临界阻尼还是过阻尼，能量均分都与摩擦系数 $\gamma$ 无关且精确成立。$\blacksquare$

</details>

**3.** 考虑二维各向同性导体置于垂直外磁场 $\mathbf{B} = B\hat{\mathbf{z}}$ 中。（a）结合 Onsager–Casimir 关系与平面旋转对称性，证明纵向电导率 $\sigma_{xx}(B)$ 必为 $B$ 的偶函数而横向 Hall 电导率 $\sigma_{xy}(B)$ 必为 $B$ 的奇函数；（b）求解经典 Drude 磁输运方程 $m\dot{\mathbf{v}} = q(\mathbf{E} + \mathbf{v}\times\mathbf{B}) - m\mathbf{v}/\tau$ 的稳态电导张量，直接验证上述宇称关系，并证明 Hall 电导对焦耳热耗散率 $\mathbf{J}_e\cdot\mathbf{E}$ 的贡献恒为零。

<details markdown="1"><summary>点击显示答案</summary>

**（a）对称性与 Onsager–Casimir 约束**：由于电荷密度在时间反演下为偶（$\epsilon = +1$），Onsager–Casimir 关系对电导张量给出

$$\sigma_{\alpha\beta}(B) = \sigma_{\beta\alpha}(-B), \qquad \alpha,\beta \in \{x, y\}.$$

另一方面，绕 $z$ 轴逆时针旋转 $\pi/2$ 保持各向同性介质与磁场 $\mathbf{B} = B\hat{\mathbf{z}}$ 不变，并将坐标分量映为 $(x', y') = (y, -x)$，从而张量分量满足 $\sigma_{xx}(B) = \sigma_{yy}(B)$ 及 $\sigma_{xy}(B) = -\sigma_{yx}(B)$。联立两式：
- 取 $\alpha = \beta = x$：$\sigma_{xx}(B) = \sigma_{xx}(-B)$，即纵向电导率为 $B$ 的偶函数；
- 取 $\alpha = x, \beta = y$：$\sigma_{xy}(B) = \sigma_{yx}(-B) = -\sigma_{xy}(-B)$，即 Hall 电导率为 $B$ 的奇函数。

**（b）Drude 模型检验与无耗散性**：稳态下 $\dot{\mathbf{v}} = \mathbf{0}$，记回旋频率 $\omega_c \equiv qB/m$，分量方程为

$$v_x - \omega_c\tau v_y = \frac{q\tau}{m}E_x, \qquad \omega_c\tau v_x + v_y = \frac{q\tau}{m}E_y.$$

解此二元线性方程组并乘以 $nq$ 得 $\mathbf{J}_e = nq\mathbf{v} = \boldsymbol{\sigma}(B)\mathbf{E}$，记 $\sigma_0 \equiv nq^2\tau/m$：

$$\sigma_{xx}(B) = \sigma_{yy}(B) = \frac{\sigma_0}{1 + \omega_c^2\tau^2}, \qquad \sigma_{xy}(B) = -\sigma_{yx}(B) = \frac{\sigma_0\,\omega_c\tau}{1 + \omega_c^2\tau^2}.$$

显然 $\omega_c \propto B$，故 $\sigma_{xx}(-B) = \sigma_{xx}(B)$、$\sigma_{xy}(-B) = -\sigma_{xy}(B) = \sigma_{yx}(B)$，严格满足 Onsager–Casimir 关系。单位体积焦耳耗散功率为

$$\mathbf{J}_e\cdot\mathbf{E} = \sum_{\alpha,\beta}\sigma_{\alpha\beta}E_\alpha E_\beta = \sigma_{xx}(E_x^2 + E_y^2) + (\sigma_{xy} + \sigma_{yx})E_x E_y = \sigma_{xx}(E_x^2 + E_y^2),$$

因 $\sigma_{xy} + \sigma_{yx} = 0$，Hall 电流垂直于电场，对能量耗散与熵产生恒无贡献。$\blacksquare$

</details>

**4.** 一个电阻 $R$ 与电容 $C$ 串联成闭合回路（无外电源），置于温度 $T$ 的平衡环境中。用无噪电阻串联热噪声电动势源 $\mathcal{E}(t)$（双边功率谱 $S_V^{\mathrm{2\text{-}sided}}(\omega) = 2 k_B T R$）建模，求电容两端电压 $V_C(t)$ 的功率谱密度及总均方涨落 $\langle V_C^2\rangle$，验证结果与 $R$ 无关且精确符合静电能均分定理；再估算室温（$T = 300\,\mathrm{K}$）下 $C = 1\,\mathrm{pF}$ 电容上的均方根热噪声电压（$k_B = 1.38\times 10^{-23}\,\mathrm{J/K}$）。

<details markdown="1"><summary>点击显示答案</summary>

**第一步（回路方程与电压功率谱）**：回路电流 $I = C\,\mathrm{d}V_C/\mathrm{d}t$，Kirchhoff 电压方程为

$$R C\,\frac{\mathrm{d}V_C}{\mathrm{d}t} + V_C = \mathcal{E}(t).$$

转换至频域得 $(1 - i\omega R C)\tilde V_C(\omega) = \tilde{\mathcal{E}}(\omega)$，因此电容两端电压的双边功率谱密度为

$$S_{V_C}^{\mathrm{2\text{-}sided}}(\omega) = \frac{S_V^{\mathrm{2\text{-}sided}}(\omega)}{1 + (\omega R C)^2} = \frac{2 k_B T R}{1 + \omega^2 R^2 C^2}.$$

**第二步（总均方电压与能量均分）**：对全频率积分（作变量代换 $u = \omega R C$）：

$$\langle V_C^2\rangle = \int_{-\infty}^\infty \frac{\mathrm{d}\omega}{2\pi}\,\frac{2 k_B T R}{1 + \omega^2 R^2 C^2} = \frac{k_B T}{\pi C}\int_{-\infty}^\infty \frac{\mathrm{d}u}{1 + u^2} = \frac{k_B T}{\pi C}\cdot\pi = \frac{k_B T}{C}.$$

结果完全独立于电阻 $R$：虽然 $R$ 增大使白噪声谱密度按 $\propto R$ 增强，但 RC 低通滤波器的等效噪声带宽 $\Delta f_{\mathrm{eff}} = \frac{1}{4 R C}$ 按 $\propto 1/R$ 同步收窄，二者精确抵消！于是电容平均静电能为

$$\left\langle \frac{1}{2}C V_C^2 \right\rangle = \frac{1}{2}k_B T,$$

与经典能量均分定理严丝合缝。

**第三步（数值估算）**：在 $T = 300\,\mathrm{K}$、$C = 10^{-12}\,\mathrm{F}$ 下，$k_B T = 1.38\times 10^{-23}\times 300\,\mathrm{J} = 4.14\times 10^{-21}\,\mathrm{J}$，故

$$V_{\mathrm{rms}} = \sqrt{\frac{k_B T}{C}} = \sqrt{\frac{4.14\times 10^{-21}}{10^{-12}}}\,\mathrm{V} \approx 6.43\times 10^{-5}\,\mathrm{V} \approx 64\,\mu\mathrm{V}.$$

这就是模拟与混合信号集成电路中著名的 $k_B T/C$ 采样热噪声下限。$\blacksquare$

</details>

**5.** 从电流–电流 Green–Kubo 公式 $\sigma_{xx} = \frac{V}{k_B T}\int_0^\infty \langle J_{e,x}(t)J_{e,x}(0)\rangle_{\mathrm{eq}}\,\mathrm{d}t$ 出发，考虑体积 $V$ 内 $N$ 个无相互作用经典载流子（质量 $m$、电荷 $q$、数密度 $n = N/V$），假定不同粒子速度统计独立且单粒子速度自关联按指数弛豫 $\langle v_{a,x}(t)v_{b,x}(0)\rangle_{\mathrm{eq}} = \delta_{ab}\frac{k_B T}{m}e^{-t/\tau}$ ($t \ge 0$)。推导：（a）直流电导率 $\sigma_{xx}$ 的 Drude 公式；（b）交流电导实部 $\mathrm{Re}\,\sigma_{xx}(\omega) = \frac{V}{k_B T}\int_0^\infty \cos(\omega t)\langle J_{e,x}(t)J_{e,x}(0)\rangle_{\mathrm{eq}}\,\mathrm{d}t$，并验证长度为 $L$、截面积为 $A$ 的电阻器总电流噪声谱恰好回到 Johnson–Nyquist 定理的电流形式 $S_I(0) = 4 k_B T / R$。

<details markdown="1"><summary>点击显示答案</summary>

**（a）Drude 直流电导率**：体积平均电流密度为 $J_{e,x}(t) = \frac{q}{V}\sum_{a=1}^N v_{a,x}(t)$。其平衡态自关联函数为

$$\langle J_{e,x}(t)J_{e,x}(0)\rangle_{\mathrm{eq}} = \frac{q^2}{V^2}\sum_{a,b=1}^N \langle v_{a,x}(t)v_{b,x}(0)\rangle_{\mathrm{eq}} = \frac{N q^2}{V^2}\,\frac{k_B T}{m}\,e^{-t/\tau}.$$

代入 Green–Kubo 公式，因子 $k_B T$ 恰好消去：

$$\sigma_{xx} = \frac{V}{k_B T}\cdot\frac{N q^2 k_B T}{V^2 m}\int_0^\infty e^{-t/\tau}\,\mathrm{d}t = \frac{n q^2 \tau}{m}.$$

这正是经典的 Drude 直流电导率。

**（b）交流电导与 Johnson–Nyquist 电流噪声**：对余弦因子积分（利用 $\int_0^\infty e^{-t/\tau}\cos(\omega t)\,\mathrm{d}t = \frac{\tau}{1 + \omega^2\tau^2}$）：

$$\mathrm{Re}\,\sigma_{xx}(\omega) = \frac{V}{k_B T}\cdot\frac{n q^2 k_B T}{V m}\int_0^\infty e^{-t/\tau}\cos(\omega t)\,\mathrm{d}t = \frac{n q^2}{m}\,\frac{\tau}{1 + \omega^2\tau^2}.$$

另一方面，电流密度涨落的双边功率谱为

$$S_{J_e J_e}^{\mathrm{2\text{-}sided}}(\omega) = \int_{-\infty}^\infty e^{i\omega t}\langle J_{e,x}(t)J_{e,x}(0)\rangle_{\mathrm{eq}}\,\mathrm{d}t = 2\int_0^\infty \cos(\omega t)\langle J_{e,x}(t)J_{e,x}(0)\rangle_{\mathrm{eq}}\,\mathrm{d}t = \frac{2 k_B T}{V}\,\mathrm{Re}\,\sigma_{xx}(\omega).$$

对长度 $L$、截面积 $A$ 的均匀导体（体积 $V = AL$），总电流为 $I(t) = A J_{e,x}(t)$，交流电导的实部为 $\mathrm{Re}\,G(\omega) = \frac{A}{L}\mathrm{Re}\,\sigma_{xx}(\omega)$，故总电流双边噪声谱为

$$S_{II}^{\mathrm{2\text{-}sided}}(\omega) = A^2 S_{J_e J_e}^{\mathrm{2\text{-}sided}}(\omega) = 2 k_B T\,\frac{A}{L}\,\mathrm{Re}\,\sigma_{xx}(\omega) = 2 k_B T\,\mathrm{Re}\,G(\omega).$$

在直流极限 $\omega \to 0$ 下 $\mathrm{Re}\,G(0) = 1/R$，转为单边功率谱密度（乘以 2）立得

$$S_I(0) = 2 S_{II}^{\mathrm{2\text{-}sided}}(0) = \frac{4 k_B T}{R},$$

与戴维南–诺顿等效变换 $S_I = S_V / R^2 = 4 k_B T R / R^2 = 4 k_B T / R$ 完全一致。$\blacksquare$

</details>

## 参考

- Callen《Thermodynamics and an Introduction to Thermostatistics》（第 2 版）第 14 章（不可逆热力学：熵产生率、Onsager 倒易关系与热电 Kelvin 关系）。
- Pathria & Beale《Statistical Mechanics》（第 3 版）第 15 章（§15.1–15.6：Brown 运动、Langevin 方程、Einstein 关系、Johnson–Nyquist 噪声与涨落–耗散定理）。
- Kubo, Toda & Hashitsume《Statistical Physics II: Nonequilibrium Statistical Mechanics》第 1、4 章（Langevin 方程、线性响应与 Green–Kubo 公式的经典标准读本）。
- Landau & Lifshitz《统计物理学 I》第 XII 章（§118–126：对称动力学系数、Onsager 原理与经典涨落–耗散定理）。
- 仓库上下游衔接：[第 17 章 涨落理论](17-fluctuation-theory.md)（上游：Einstein 高斯涨落）、[量子力学书第 10 篇 线性响应与 Kubo 公式](../../quantum-mechanics/docs/10-linear-response-kubo.md)（互补：严格量子 Kubo 公式）、[凝聚态书第 10 章 量子输运](../../condensed-matter/docs/10-quantum-transport.md)（下游：介观弹道输运与 Landauer 公式）。
