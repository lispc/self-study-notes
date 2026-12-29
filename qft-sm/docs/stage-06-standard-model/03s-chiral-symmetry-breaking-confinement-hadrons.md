# QCD 手征对称性破缺、动态夸克禁闭与低能强子谱

> 路线图位置：第 6 阶段（标准模型）· 第 3 篇补充（紧接 [QCD 主篇](03-qcd.md)，对应 John Baez *Post-Millennium Problem 4* "Confinement and Chiral Symmetry Breaking" 的核心物理与严格定理）
> 前置知识：[QCD 主篇](03-qcd.md)（色 $\mathrm{SU}(3)$、渐近自由、通量管与弦断裂）、[自发对称性破缺：Goldstone 定理与 Higgs 机制](../stage-05-symmetry-group-theory/03-ssb-goldstone-higgs.md)（真空流形、Goldstone 计数）、[反常相消与精细结构](05-anomalies-ckm-neutrinos-bsm.md)（ABJ 反常、Fujikawa 测度与三角反常匹配）、[格点场论](../stage-04-qft-core/09-lattice-field-theory.md)（欧氏路径积分、Wilson 圈与链接变量）、[构造性场论与四维 $\phi^4$ 的平凡性](../stage-04-qft-core/08-constructive-qft-triviality.md)（Wightman 公理与 Yang–Mills 千禧年难题）。
> 学习目标：理清两味无质量 QCD 经典对称群 $\mathrm{U}(2)_L\times\mathrm{U}(2)_R$ 四个因子在量子层面的精确命运；掌握非微扰 QCD 的三大严格支柱（Banks–Casher 关系、Vafa–Witten 定理与质量不等式、't Hooft 反常匹配）；理解动态夸克引发的弦断裂为何让纯 Yang–Mills 的 Wilson 圈面积律判据在完整 QCD 中失效，并据此读懂 Post-Millennium Problem 4 用"三个无质量 $\pi$ 介子 + 两个等质量有质量核子"重构禁闭与手征破缺的深意；会用低能有效场论（手征微扰论 $\chi$PT）推导 GOR 关系并解释 $\pi\pi$ 散射的 Adler 零点。

---

## 1. 一句话总结

**把两味无质量夸克（$u, d$）放进色 $\mathrm{SU}(3)$ Yang–Mills 理论，经典拉氏量拥有 $\mathrm{SU}(2)_L\times\mathrm{SU}(2)_R\times\mathrm{U}(1)_B\times\mathrm{U}(1)_A$ 整体对称性；在量子非微扰动力学下，$\mathrm{U}(1)_A$ 被色反常与瞬子显式破坏，$\mathrm{SU}(2)_L\times\mathrm{SU}(2)_R$ 被夸克凝聚 $\langle\bar q q\rangle \neq 0$ 自发破缺到同位旋 $\mathrm{SU}(2)_V$，而 $\mathrm{SU}(2)_V\times\mathrm{U}(1)_B$ 受 Vafa–Witten 定理保护绝不破缺——结果不是纯 Yang–Mills 式的"全谱质量间隙"，而是恰好 3 个严格无质量的自旋 $0$ 粒子（$\pi$ 介子）外加一对等质量、动力学获得 $\sim 940\ \mathrm{MeV}$ 质量的自旋 $1/2$ 核子（$p, n$）。同时，动态夸克会引发弦断裂、把 Wilson 圈面积律打回周长律，因此完整 QCD 的"禁闭与手征破缺"必须改由渐近强子谱本身来精确陈述——这正是 John Baez 的 Post-Millennium Problem 4。**

下文默认采用自然单位 $\hbar = c = 1$（质量、动量与能量同量纲，取 $\mathrm{MeV}/\mathrm{GeV}$ 单位，换算关系 $\hbar c \approx 0.197\ \mathrm{GeV\cdot fm}$），闵可夫斯基度规号差 $\eta_{\mu\nu} = \mathrm{diag}(+1,-1,-1,-1)$。第 3 节讨论 Banks–Casher 关系与 Vafa–Witten 定理时将显式转入欧氏时空（正定度规 $\delta_{\mu\nu}$），转换约定在对应小节单独说明。

---

## 2. 两味无质量 QCD 的经典对称群与量子命运

### 2.1 手征分解与经典拉氏量

真实世界里，最轻的两味夸克 $u, d$ 的流夸克质量只有 $m_u \approx 2.2\ \mathrm{MeV}$、$m_d \approx 4.7\ \mathrm{MeV}$，远小于强相互作用的特征非微扰能标 $\Lambda_{\mathrm{QCD}} \approx 200\text{–}300\ \mathrm{MeV}$。因此研究低能强子物理最自然的理论出发点是**两味手征极限**（$N_f = 2$，$m_u = m_d = 0$）：把夸克场排成味二重态 $q = (u, d)^T$，引入手征投影算符

$$P_L = \frac{1 - \gamma_5}{2}, \qquad P_R = \frac{1 + \gamma_5}{2},$$

将 Dirac 旋量分解为左手与右手 Weyl 分量 $q_L = P_L q$、$q_R = P_R q$。利用 $\gamma_5^\dagger = \gamma_5$ 与 $\{\gamma_5, \gamma^\mu\} = 0$，得 $\bar q_L = q_L^\dagger \gamma^0 = q^\dagger P_L \gamma^0 = \bar q P_R$ 及 $\bar q_R = \bar q P_L$，且 $P_L \gamma^\mu P_L = P_R \gamma^\mu P_R = 0$。代入 [QCD 主篇](03-qcd.md) 的拉氏量，动能项自动拆成完全解耦的左右两部分：

$$\mathcal{L}_{\mathrm{QCD}}^{(m_q=0)} = \bar q_L i\slashed{D} q_L + \bar q_R i\slashed{D} q_R - \frac{1}{4} G_{\mu\nu}^a G^{a\mu\nu},$$

其中协变导数 $D_\mu = \partial_\mu - i g_s A_\mu^a T^a$ 对味道"色盲"，仅作用在色指标上。

一旦引入夸克质量矩阵 $M = \operatorname{diag}(m_u, m_d)$，质量项写为

$$\mathcal{L}_{\mathrm{mass}} = -\bar q M q = -\bar q_L M q_R - \bar q_R M^\dagger q_L.$$

它把左手夸克与右手夸克直接耦合在一起。反过来说，只要 $M = 0$，左手二重态 $q_L$ 与右手二重态 $q_R$ 在经典拉氏量中互不通讯，可以各自独立做 $2\times 2$ 幺正味旋转：

$$q_L \to U_L q_L, \qquad q_R \to U_R q_R, \qquad (U_L, U_R) \in \mathrm{U}(2)_L \times \mathrm{U}(2)_R.$$

将每个 $\mathrm{U}(2)$ 拆成行列式为 $1$ 的 $\mathrm{SU}(2)$ 与相位 $\mathrm{U}(1)$（再把左右两个 $\mathrm{U}(1)$ 重组为同相的矢量变换与反相的轴矢变换），经典整体味对称群在李代数层面分解为四个因子（群层面相差离散中心认同）：

$$\mathrm{U}(2)_L \times \mathrm{U}(2)_R \simeq \mathrm{SU}(2)_L \times \mathrm{SU}(2)_R \times \mathrm{U}(1)_B \times \mathrm{U}(1)_A.$$

若打开等质量项 $M = m\mathbf{1}$，保持 $\bar q_L q_R + \bar q_R q_L$ 不变必须要求 $U_L = U_R$，对称群立刻显式降为对角子群 $\mathrm{SU}(2)_V \times \mathrm{U}(1)_B$；若进一步有 $m_u \neq m_d$，同位旋 $\mathrm{SU}(2)_V$ 也略微显式破缺到 $\mathrm{U}(1)_u \times \mathrm{U}(1)_d$。

### 2.2 四个对称因子的量子命运

在两味严格无质量（$M = 0$）的量子 QCD 中，上述四个经典对称因子各自走向截然不同的结局：

**1. $\mathrm{U}(1)_B$（重子数对称性）：严格保持。**
变换为 $q_L \to e^{i\alpha/3} q_L$、$q_R \to e^{i\alpha/3} q_R$，守恒流为 $J_B^\mu = \frac{1}{3}\bar q \gamma^\mu q$。它在 QCD 内部既无规范反常，又受第 3.2 节的 Vafa–Witten 定理保护而绝不自发破缺。其精确守恒荷是重子数

$$B = \frac{1}{3}(N_q - N_{\bar q}).$$

在强相互作用单独存在时，重子数守恒直接保证了最轻的 $B = 1$ 粒子（质子 $p$ 与中子 $n$）严格稳定，无法衰变为纯介子态（$B = 0$）。

**2. $\mathrm{U}(1)_A$（轴矢单态对称性）：被量子反常显式破坏。**
变换为 $q_L \to e^{-i\beta} q_L$、$q_R \to e^{+i\beta} q_R$（即 $q \to e^{i\beta\gamma_5} q$），经典轴矢单态流为 $J_A^\mu = \bar q \gamma^\mu \gamma_5 q$。然而正如[反常相消篇](05-anomalies-ckm-neutrinos-bsm.md)第 2 节用三角图与 Fujikawa 路径积分测度推导的，量子化后的色 $\mathrm{SU}(3)_c$ 胶子场给出非零的 Adler–Bell–Jackiw（ABJ）手征反常：

$$\partial_\mu J_A^\mu = \frac{N_f g_s^2}{16\pi^2}\, G_{\mu\nu}^a \widetilde{G}^{a\mu\nu}, \qquad \widetilde{G}^{a\mu\nu} = \frac{1}{2}\epsilon^{\mu\nu\rho\sigma} G_{\rho\sigma}^a.$$

尽管右边可写成 Chern–Simons 流的全散度，但非阿贝尔 Yang–Mills 场存在有限作用量的拓扑非平凡构型——**QCD 瞬子**（instanton），其拓扑荷

$$Q_{\mathrm{top}} = \frac{g_s^2}{32\pi^2}\int d^4x\, G_{\mu\nu}^a \widetilde{G}^{a\mu\nu} \in \mathbb{Z}$$

非零，通过 't Hooft 效应使轴矢荷发生 $\Delta Q_A = 2 N_f Q_{\mathrm{top}} \neq 0$ 的量子跃迁。因此 $\mathrm{U}(1)_A$ 从根本上不是量子 QCD 的对称性！这就一举化解了历史上著名的 **$\mathrm{U}(1)_A$ 难题**：如果 $\mathrm{U}(1)_A$ 是真实对称性且被夸克凝聚自发破缺，强子谱里就该多出第 4 个无质量（或极轻）的同位旋单态赝标量 Goldstone 玻色子（在 $N_f = 3$ 情形下即要求 $\eta'$ 满足 Weinberg 上界 $m_{\eta'} \le \sqrt{3}\,m_\pi \approx 240\ \mathrm{MeV}$）；但实验上 $\eta'$ 介子高达 $\sim 958\ \mathrm{MeV}$，原因正是 $\mathrm{U}(1)_A$ 已被反常与瞬子显式打破，它从来就不对应 Goldstone 玻色子。

**3. $\mathrm{SU}(2)_L \times \mathrm{SU}(2)_R \to \mathrm{SU}(2)_V$（手征对称性自发破缺）。**
无反常的手征味群 $\mathrm{SU}(2)_L \times \mathrm{SU}(2)_R$ 是量子 QCD 的精确整体对称性，但强耦合 QCD 真空并不保持它不变——强相互作用把夸克与反夸克成对拉进真空，形成非零的**夸克凝聚**（quark condensate）：

$$\langle \Omega \rvert \bar q_L^i q_R^j \lvert \Omega \rangle = \frac{1}{2}\delta^{ij}\langle \bar q q \rangle \neq 0,$$

其中 $\langle \bar q q \rangle \equiv \langle \bar u u \rangle = \langle \bar d d \rangle \approx -(250\text{–}275\ \mathrm{MeV})^3$（标度依赖见第 5 节）。在 $(L, R) \in \mathrm{SU}(2)_L \times \mathrm{SU}(2)_R$ 变换下，算符矩阵 $\bar q_L^i q_R^j$ 变为 $(L \cdot \bar q_L q_R \cdot R^\dagger)^{ij}$。为了保持真空期望值 $\propto \delta^{ij}$ 不变，必须有 $L \mathbf{1} R^\dagger = \mathbf{1}$，即 $L = R$。因此对称群自发破缺到对角子群 $\mathrm{SU}(2)_V$：

$$\mathrm{SU}(2)_L \times \mathrm{SU}(2)_R \;\xrightarrow{\;\langle \bar q q \rangle \neq 0\;}\; \mathrm{SU}(2)_V.$$

按[自发对称性破缺篇](../stage-05-symmetry-group-theory/03-ssb-goldstone-higgs.md)的 Goldstone 定理计数，破缺的生成元数目为

$$\dim\big(\mathrm{SU}(2)_L \times \mathrm{SU}(2)_R\big) - \dim\mathrm{SU}(2)_V = 6 - 3 = 3,$$

全部对应轴矢流 $J_A^{a\mu} = \bar q \gamma^\mu \gamma_5 \frac{\tau^a}{2} q$（$a = 1, 2, 3$）。由于破缺生成元携带负宇称（轴矢荷 $Q_A^a$ 在空间反演下变号），这三个严格无质量的自旋 $0$ Goldstone 玻色子必为**赝标量**（$J^P = 0^-$）——它们正是同位旋三重态 $\pi^+, \pi^0, \pi^-$。

**4. 残余的 $\mathrm{SU}(2)_V$（同位旋对称性）：精确保持。**
同样受 Vafa–Witten 定理保护，$\mathrm{SU}(2)_V$ 在真空中不被破缺，整个强子谱按 $\mathrm{SU}(2)_V$ 的不可约表示分类：$\pi$ 介子构成同位旋三重态（$I = 1$），而最轻的 $B = 1$ 自旋 $1/2$ 重子构成同位旋二重态（$I = 1/2$），即质子 $p$ 与中子 $n$。在 $m_u = m_d = 0$（且忽略电磁作用）的纯 QCD 中，$\mathrm{SU}(2)_V$ 严格保证了 $m_p = m_n$ 精确简并。

将四个因子的命运汇总如下：

| 经典对称因子 | 守恒流 / 荷 | 量子命运 | 低能强子谱后果 |
| --- | --- | --- | --- |
| $\mathrm{U}(1)_B$ | $J_B^\mu = \frac{1}{3}\bar q \gamma^\mu q$ | 精确保持（Vafa–Witten） | 重子数守恒，最轻 $B=1$ 核子 $p,n$ 稳定 |
| $\mathrm{U}(1)_A$ | $J_A^\mu = \bar q \gamma^\mu \gamma_5 q$ | 被色反常 + 瞬子显式破坏 | 无第 4 个无质量玻色子，$\eta'$ 获重质量 |
| $\mathrm{SU}(2)_A$（陪集方向） | $J_A^{a\mu} = \bar q \gamma^\mu \gamma_5 \frac{\tau^a}{2} q$ | 被 $\langle\bar q q\rangle \neq 0$ 自发破缺 | 恰有 3 个严格无质量 $0^-$ Goldstone 玻色子（$\pi^+,\pi^0,\pi^-$） |
| $\mathrm{SU}(2)_V$（对角子群） | $J_V^{a\mu} = \bar q \gamma^\mu \frac{\tau^a}{2} q$ | 精确保持（Vafa–Witten） | 核子 $(p,n)$ 严格等质量，强子按同位旋多重态归类 |

---

## 3. 非微扰 QCD 三大严格支柱：Banks–Casher、Vafa–Witten 与 't Hooft 反常匹配

微扰论无法算出 $\langle\bar q q\rangle$ 或强子质量，但非微扰 QCD 并非一片黑暗。以下三条无需微扰展开、仅依靠路径积分结构与对称性的严格定理，共同把低能 QCD 的格局牢牢框死。

### 3.1 Banks–Casher 关系（1980）：夸克凝聚是 Dirac 零能谱密度

为使路径积分良好定义，转到四维欧氏时空（正定度规 $\delta_{\mu\nu}$，时空体积 $V$）。欧氏 $\gamma$ 矩阵取为厄米矩阵，满足 $\{\gamma_\mu^E, \gamma_\nu^E\} = 2\delta_{\mu\nu}$，$\gamma_5^\dagger = \gamma_5$ 且 $\{\gamma_5, \gamma_\mu^E\} = 0$。欧氏协变导数 $D_\mu = \partial_\mu - i g_s A_\mu^a T^a$ 是反厄米的（$D_\mu^\dagger = -D_\mu$），因此欧氏 Dirac 算符 $\slashed{D}_E = \gamma_\mu^E D_\mu$ 也是反厄米的：

$$(\slashed{D}_E)^\dagger = D_\mu^\dagger (\gamma_\mu^E)^\dagger = -\slashed{D}_E.$$

由此，算符 $i\slashed{D}_E[A]$ 对任意给定胶子背景场 $A_\mu$ 都是**厄米算符**，具有实本征值 $\lambda_n[A] \in \mathbb{R}$ 与完备正交本征态：

$$i\slashed{D}_E[A]\,\psi_n(x) = \lambda_n\,\psi_n(x).$$

更重要的是，因 $\{\gamma_5, \slashed{D}_E\} = 0$，把 $\gamma_5$ 作用在本征方程两边立刻得到

$$i\slashed{D}_E[A]\,(\gamma_5 \psi_n) = -\lambda_n\,(\gamma_5 \psi_n).$$

因此**所有非零本征值必定精确成 $\pm\lambda_n$ 对出现**（而 $\lambda_n = 0$ 的严格零模可以选为 $\gamma_5$ 的本征态，其手征差由 Atiyah–Singer 指标定理锁定为 $n_+ - n_- = Q_{\mathrm{top}}$）。

现在在有限体积 $V$ 中加入一个小而正的调节质量 $m \gt 0$，欧氏作用量为 $S_E = \int d^4x_E \big[\bar q(\slashed{D}_E + m) q + \frac{1}{4}G_{\mu\nu}^{a\,E} G_{\mu\nu}^{a\,E}\big]$。单味夸克的欧氏凝聚由配分函数对 $m$ 求导给出（注意 $\slashed{D}_E = -i(i\slashed{D}_E)$，故 $\slashed{D}_E + m$ 的本征值为 $-i\lambda_n + m$）：

$$\langle \bar q q \rangle_{V,m} = -\frac{1}{V}\left\langle \operatorname{Tr}\frac{1}{\slashed{D}_E[A] + m} \right\rangle_A = -\frac{1}{V}\left\langle \sum_n \frac{1}{-i\lambda_n + m} \right\rangle_A.$$

将分子分母同乘 $i\lambda_n + m$，得 $\frac{1}{-i\lambda_n + m} = \frac{m + i\lambda_n}{\lambda_n^2 + m^2}$。因为非零本征值成 $\pm\lambda_n$ 对出现，奇函数虚部 $\sum_n \frac{i\lambda_n}{\lambda_n^2 + m^2} = 0$ 严格抵消，只留下实部：

$$\langle \bar q q \rangle_{V,m} = -\frac{1}{V}\left\langle \sum_n \frac{m}{\lambda_n^2 + m^2} \right\rangle_A.$$

引入胶子场平均后、单位四维体积内 $i\slashed{D}_E$ 的本征值**谱密度**（在 $\lambda \in (-\infty, +\infty)$ 上偶对称，即 $\rho(-\lambda) = \rho(\lambda)$）：

$$\rho_V(\lambda) \equiv \frac{1}{V}\left\langle \sum_n \delta(\lambda - \lambda_n[A]) \right\rangle_A.$$

于是凝聚改写为积分

$$\langle \bar q q \rangle_{V,m} = -\int_{-\infty}^{\infty} d\lambda\,\rho_V(\lambda)\,\frac{m}{\lambda^2 + m^2}.$$

**最关键的一步是极限顺序**：如同统计力学中检验铁磁自发磁化必须先取热力学极限 $V \to \infty$、再撤掉外磁场 $h \to 0^+$，这里必须**先取无穷体积极限 $V \to \infty$**（使离散谱凝聚为连续谱密度 $\rho(\lambda) = \lim_{V\to\infty}\rho_V(\lambda)$），**再取手征极限 $m \to 0^+$**。利用分布恒等式（对 $m \gt 0$，有 $\int_{-\infty}^{\infty} \frac{m}{\lambda^2+m^2} d\lambda = \pi$）

$$\lim_{m\to 0^+} \frac{m}{\lambda^2 + m^2} = \pi\,\delta(\lambda),$$

立刻证得著名的 **Banks–Casher 关系**：

$$\boxed{\;\langle \bar q q \rangle \equiv \lim_{m\to 0^+} \lim_{V\to\infty} \langle \bar q q \rangle_{V,m} = -\pi\,\rho(0)\;}$$

这条极其简洁的等式揭示了手征对称性自发破缺的微观物理机制：

- **自由无质量费米子为什么不破缺？** 在四维欧氏空间中，自由 Dirac 算符 $i\slashed{\partial}_E$ 的本征值为 $\lambda = \pm \lvert p \rvert$，动量壳层体积元 $d^4 p \propto \lvert p \rvert^3 d\lvert p\rvert$，因此自由谱密度 $\rho_{\mathrm{free}}(\lambda) = \frac{N_c}{4\pi^2}\lvert\lambda\rvert^3$ 在 $\lambda \to 0$ 处按三次方迅速趋于零，给出 $\rho_{\mathrm{free}}(0) = 0$。在体积 $V = L^4$ 中，自由费米子最低能级间距按 $\Delta\lambda \sim 1/L = V^{-1/4}$ 缓慢缩小。
- **手征破缺需要近零模的宏观堆积**：要使 $\rho(0) \gt 0$ 保持有限非零常数，零点附近宽度 $\Delta\lambda$ 内的本征值个数 $V \rho(0)\Delta\lambda \sim 1$，这意味着低能 Dirac 本征值间距必须剧烈压缩到 $\Delta\lambda \sim \frac{1}{\rho(0)V} \propto 1/V$，比自由费米子密集 $V^{3/4}$ 倍！
- **严格零模本身不够**：典型胶子构型的拓扑荷涨落满足 $\langle Q_{\mathrm{top}}^2 \rangle \propto V$，故严格零模个数仅按 $n_0 \sim \sqrt{V}$ 增长，在先取 $V \to \infty$ 后对 $\rho(0)$ 的贡献 $\sim n_0 / (m V) \sim 1/(m\sqrt{V}) \to 0$。真正造就 $\rho(0) \gt 0$ 的是强耦合胶子涨落（例如瞬子–反瞬子液体模型中局域零模互相交叠劈裂）所形成的大量**离域近零模**（near-zero modes）。

### 3.2 Vafa–Witten 定理（1984）与强子质量不等式

在无 $\theta$ 项的欧氏 QCD 中，将夸克场积掉后得到有效路径积分测度 $d\mu[A] = \mathcal{D}A\,e^{-S_{\mathrm{YM}}^E[A]} \prod_{f=1}^{N_f} \det(\slashed{D}_E[A] + m_f)$。利用上面已经证明的 $\pm\lambda_n$ 配对性质，每一味 $m_f \gt 0$ 的费米子行列式都严格为正：

$$\det(\slashed{D}_E[A] + m_f) = m_f^{n_0} \prod_{\lambda_n \gt 0} (-i\lambda_n + m_f)(+i\lambda_n + m_f) = m_f^{n_0} \prod_{\lambda_n \gt 0} (\lambda_n^2 + m_f^2) \gt 0.$$

（这正是[格点场论篇](../stage-04-qft-core/09-lattice-field-theory.md)能够用 Monte Carlo 重要抽样模拟零重子密度 QCD 的根本原因——没有符号问题！）Vafa 与 Witten（1984）以及 Weingarten（1983）从这一**严格正定测度**出发，推出了两条极具威力的非微扰定理：

**定理一（矢量对称性绝不自发破缺）**：在任意 $m_u = m_d = m \gt 0$ 的矢量型规范理论中，$\mathrm{SU}(2)_V \times \mathrm{U}(1)_B$ 不可能自发破缺；假设 $m \to 0^+$ 极限连续，手征极限下 $\mathrm{SU}(2)_V \times \mathrm{U}(1)_B$ 亦保持不破缺。

证明的核心思想极为精妙：

**1.** 因为 $i\slashed{D}_E[A]$ 厄米，对任意胶子背景场 $A_\mu$，夸克传播子 $S_A(x,y) = \langle x \rvert (\slashed{D}_E[A] + m)^{-1} \lvert y \rangle$ 满足与 $A_\mu$ 无关的一致算符范数界 $\lVert (\slashed{D}_E[A] + m)^{-1} \rVert \le 1/m$；进一步通过积分表示或格点正则化下的跳跃展开，Vafa 与 Witten 证明在任意背景 $A_\mu$ 下，经局域抹平后的夸克传播子都满足一致指数衰减界 $\lvert S_A(x,y) \rvert \le C\,e^{-c m \lvert x - y\rvert}$（常数 $C, c \gt 0$ 不依赖 $A_\mu$）。

**2.** 如果 $\mathrm{SU}(2)_V$ 或 $\mathrm{U}(1)_B$ 在 $m \gt 0$ 时发生自发破缺，Goldstone 定理将迫使谱中在 **$m \gt 0$ 时就出现严格无质量的 Goldstone 玻色子**，从而对应携带非零同位旋或非零重子数的局域算符的两点关联函数必须按幂律 $1/\lvert x-y\rvert^2$ 缓慢衰减。但任何带非零同位旋或非零重子数的算符在 Wick 收缩后都没有纯胶子非连通图，其在背景 $A_\mu$ 下的关联函数完全由有限条连接 $x$ 与 $y$ 的夸克传播子 $S_A(x,y)$ 相乘而成。由于测度 $d\mu[A] \gt 0$ 不会发生正负相消，对一致指数界取平均后，完整两点关联函数必定以不慢于 $e^{-c' m\lvert x-y\rvert}$ 的速率指数衰减——**不可能存在无质量极点**！

**3.** 为什么这个论证不会错误地排除 $\pi$ 介子？关键在于 $m \gt 0$ 已经显式破缺了轴矢对称 $\mathrm{SU}(2)_A$，因此 $\pi$ 介子在 $m \gt 0$ 时并不需要严格无质量！事实上由第 5 节的 GOR 关系，$m_\pi \propto \sqrt{m\Lambda_{\mathrm{QCD}}}$，当 $m \ll \Lambda_{\mathrm{QCD}}$ 时有 $m_\pi \gg m$，完全满足指数衰减下界，只是在 $m \to 0^+$ 时随 $m$ 一起趋向于零。Vafa–Witten 定理精准地划出了矢量对称（禁止破缺）与轴矢对称（允许破缺）之间的分水岭。

**定理二（Weingarten / Vafa–Witten 强子质量不等式）**：在简并夸克质量 $m_u = m_d = m \gt 0$ 下，赝标量同位旋三重态 $\pi$ 介子是所有味非单态介子与重子中最轻的态：

$$m_\pi \le m_\rho, \qquad m_\pi \le m_{a_0}, \qquad m_\pi \le m_N.$$

推导直接而透明，完全依赖欧氏 Dirac 算符的 $\gamma_5$-厄米性。由 $\gamma_5(\slashed{D}_E + m)\gamma_5 = -\slashed{D}_E + m = (\slashed{D}_E + m)^\dagger$ 取逆，得

$$\gamma_5 S_A(x, y) \gamma_5 = \big[S_A(y, x)\big]^\dagger.$$

考察带电 $\pi$ 介子插值算符 $P^+(x) = \bar d(x)\gamma_5 u(x)$ 与 $P^-(y) = \bar u(y)\gamma_5 d(y)$（无非连通图），在固定背景 $A_\mu$ 下其两点关联函数为

$$C_\pi(x, y; A) \equiv \langle P^+(x)\,(-P^-(y))\rangle_A = \operatorname{Tr}\!\big[\gamma_5 S_A(x,y)\gamma_5 S_A(y,x)\big] = \operatorname{Tr}\!\big[S_A(y,x)^\dagger S_A(y,x)\big] = \lVert S_A(y,x)\rVert_F^2 \ge 0,$$

其中 $\lVert\cdot\rVert_F$ 是旋量–色矩阵的 Frobenius 范数。再看任意其他味非单态介子 $M_\Gamma(x) = \bar d(x)\Gamma u(x)$（例如 $\Gamma = \gamma_i$ 对应矢量介子 $\rho^+$，$\Gamma = \mathbf{1}$ 对应标量介子 $a_0^+$，均满足 $\Gamma^\dagger\Gamma = \mathbf{1}$）。代入 $\gamma_5$-厄米性并对矩阵迹使用 Cauchy–Schwarz 不等式，因 $\Gamma\gamma_5$ 与 $\gamma_5\bar\Gamma$ 皆为幺正矩阵，立得逐点不等式

$$\big\lvert C_\Gamma(x, y; A)\big\rvert = \big\lvert \operatorname{Tr}\!\big[(\Gamma\gamma_5) S_A(y,x)^\dagger (\gamma_5\bar\Gamma) S_A(y,x)\big]\big\rvert \le \operatorname{Tr}\!\big[S_A(y,x)^\dagger S_A(y,x)\big] = C_\pi(x, y; A).$$

因为测度 $d\mu[A] \gt 0$ 严格非负，两边对胶子场平均后不等号方向保持不变：$\lvert C_\Gamma(T)\rvert \le C_\pi(T)$。在大欧氏时间 $T = \lvert x_4 - y_4\rvert \to \infty$ 时，各道关联函数按各自最轻强子质量指数衰减 $C(T) \sim e^{-M T}$，由此直接读出 $m_\pi \le m_\rho$、$m_\pi \le m_{a_0}$！对三夸克重子关联函数 $C_B(T; A)$，Weingarten（1983）同样将三条传播子中的两条收进 $\operatorname{Tr}[S_A^\dagger S_A] = C_\pi(T; A)$、第三条用一致上界 $\lVert S_A\rVert \le \mathrm{const}$ 放缩，对正测度积分后同样得到 $m_\pi \le m_N$。这一不等式从第一性原理保证了：在 QCD 中，不可能出现比 $\pi$ 介子更轻的矢量介子或核子。

### 3.3 't Hooft 反常匹配（1980）：为何"禁闭"几乎迫使"手征破缺"

Banks–Casher 告诉我们手征破缺等价于 $\rho(0) \gt 0$，Vafa–Witten 告诉我们矢量对称不会破缺，但为什么手征对称 $\mathrm{SU}(N_f)_L \times \mathrm{SU}(N_f)_R$ 真的要自发破缺？能不能禁闭发生的同时、手征对称性完好保留、强子全部有质量间隙？

't Hooft（1980）用极其聪明的**旁观规范场论证**证明：答案是**绝对不能**！

考虑 $N_f$ 味无质量 QCD 中无色反常的精确整体味对称群

$$G_F = \mathrm{SU}(N_f)_L \times \mathrm{SU}(N_f)_R \times \mathrm{U}(1)_B.$$

虽然 $G_F$ 是整体对称性，但我们可以设想为 $G_F$ 引入极弱耦合（$g_{\mathrm{ext}} \to 0$）的背景**旁观规范场**（spectator gauge fields），同时额外加入一批不带色荷、仅与 $G_F$ 旁观规范场耦合的"旁观轻子"，使其 $G_F^3$ 三角规范反常恰好抵消 QCD 夸克的 $G_F^3$ 整体反常，从而整个扩展理论严格无规范反常、在一切能标下幺正自洽。由于 $g_{\mathrm{ext}} \to 0$，旁观部门完全不干扰 QCD 自身的强耦合禁闭动力学，但 $G_F$ 规范不变性要求总反常在重整化群流的所有能标上恒为零，因此 QCD 部门在**紫外（UV，夸克自由度）**与**红外（IR，禁闭后的无色强子自由度）**对 $G_F^3$ 反常的贡献必须严格相等：

$$\mathcal{A}_{\mathrm{IR}}(G_F^3) = \mathcal{A}_{\mathrm{UV}}(G_F^3).$$

这就是 **'t Hooft 反常匹配条件**。下面显式计算两味 QCD（$N_f = 2$）的紫外反常。对 $\mathrm{SU}(2)_L$，因泡利矩阵满足 $\{\tau^a, \tau^b\} = 2\delta^{ab}$ 且无迹，纯立方反常 $[\mathrm{SU}(2)_L]^3 \propto \delta^{ab}\operatorname{Tr}(\tau^c) = 0$。真正非零的是混合三角反常 **$\mathrm{SU}(2)_L^2 \mathrm{U}(1)_B$**（以及符号相反的 $\mathrm{SU}(2)_R^2 \mathrm{U}(1)_B$）。取 $\mathrm{SU}(2)_L$ 生成元 $t^a = \tau^a/2$（满足 $\operatorname{Tr}(t^a t^b) = \frac{1}{2}\delta^{ab}$）。在紫外，共有 $N_c$ 种色的左手二重态 $q_L = (u_L, d_L)^T$，每个携带重子数 $B_q = 1/3$（一般 $N_c$ 时为 $1/N_c$），故紫外反常系数为

$$\mathcal{A}_{\mathrm{UV}}^{ab}\big(\mathrm{SU}(2)_L^2 \mathrm{U}(1)_B\big) = \sum_{\text{LH 二重态}} B \cdot \operatorname{Tr}(t^a t^b) = N_c \cdot \frac{1}{3} \cdot \frac{1}{2}\delta^{ab} = \frac{N_c}{6}\delta^{ab}.$$

习惯上把二次指标归一化为 $2\operatorname{Tr}(t^a t^b) = \delta^{ab}$，则对 $N_c = 3$ 得到非零整数

$$\mathcal{A}_{\mathrm{UV}}\big(\mathrm{SU}(2)_L^2 \mathrm{U}(1)_B\big) = N_c \cdot \frac{1}{3} = 1 \neq 0.$$

仅仅因为这个数不为零，就推出了一条震撼人心的非微扰推论：**含无质量夸克的禁闭 QCD 绝不可能有质量间隙！** 若红外所有粒子都有正质量，将它们全部积掉后的有效理论在零能下空无一物，必有 $\mathcal{A}_{\mathrm{IR}} = 0 \neq \mathcal{A}_{\mathrm{UV}}$，与反常匹配矛盾。因此红外谱中**必然存在无质量粒子**来饱和这一非零反常，且机制只有两种可能（IR 匹配的二分法）：

- **分支（a）手征对称性自发破缺**：$\mathrm{SU}(2)_L \times \mathrm{SU}(2)_R \to \mathrm{SU}(2)_V$，产生无质量 Goldstone 玻色子（$\pi$ 介子）。此时 $\pi$ 介子通过轴矢流的无质量极点与低能 Wess–Zumino–Witten（WZW）拓扑项精确饱和全部三角反常（物理上正是 $\pi^0 \to \gamma\gamma$ 振幅的推广，见[反常相消篇](05-anomalies-ckm-neutrinos-bsm.md)第 2.3 节）。这一分支允许重子（核子 $p, n$）自由地获得动力学质量 $m_N \sim 940\ \mathrm{MeV} \gg m_u, m_d$。
- **分支（b）手征对称性保持不破缺**：谱中没有 Goldstone 玻色子，必须出现**严格无质量的自旋 $1/2$ 无色复合重子**，通过它们自身的费米子三角圈来匹配 $\mathcal{A}_{\mathrm{UV}}$。

两味情形有一个耐人寻味的微妙之处：对 $N_f = 2, N_c = 3$，如果存在一对严格无质量的复合核子二重态 $N_L = (p_L, n_L)^T \sim (\mathbf{2}, \mathbf{1})$ 与 $N_R = (p_R, n_R)^T \sim (\mathbf{1}, \mathbf{2})$（重子数 $B_N = 1$），它们的红外反常恰好等于 $\mathcal{A}_{\mathrm{IR}} = 1 \cdot B_N = 1 = \mathcal{A}_{\mathrm{UV}}$！也就是说，**单靠 $N_f = 2$ 的反常方程本身，分支（b）在代数上并非无解**。那么为什么自然界和 QCD 动力学仍然坚定选择了分支（a）？三条独立证据把分支（b）彻底判了死刑：

**1. $N_f = 3$ 的整除性障碍与持续质量条件（persistent mass condition）**：一旦有 $N_f = 3$ 味无质量夸克（$u, d, s$），任何 $N_c = 3$ 构成的整重子数无色复合费米子处于 $\mathrm{SU}(3)_L \times \mathrm{SU}(3)_R$ 的表示 $(\mathbf{r}_L, \mathbf{r}_R)$ 时，其对 $\mathrm{SU}(3)_L^2 \mathrm{U}(1)_B$ 的贡献（按 $T_2(\mathbf{3})=1$ 归一化）恒为 $3$ 的倍数（自检第 3 题将严格证明这一数论整除性！），而紫外反常为 $N_c \cdot \frac{1}{3} = 1 \not\equiv 0 \pmod 3$——分支（b）在 $N_f = 3$ 时**严格无解**，手征对称性**必须**自发破缺！进一步通过 Preskill–Weinberg 提出、Vafa–Witten 用正测度证明的**持续质量条件**（给奇异夸克加上质量 $m_s \gt 0$ 后，任何含 $s$ 夸克的复合重子都必须获得正质量而退耦），$N_f \ge 3$ 的非零反常约束与连续退耦至 $m_s \to \infty$ 的 $N_f = 2$ 理论无缝衔接，迫使两味 QCD 同样处于手征破缺相。

**2. 大 $N_c$ 极限下的 Coleman–Witten 定理（1980）**：在 't Hooft 大 $N_c$ 极限（$N_c \to \infty$、$g_s^2 N_c$ 固定、$N_f$ 固定）中，假定色禁闭成立，Coleman 与 Witten 严格证明对任意 $N_f \ge 1$（包括 $N_f = 2$），手征对称性**必然**自发破缺！直觉上，紫外三角反常随 $N_c$ 线性增长（$O(N_c)$），而在大 $N_c$ 展开中领头阶关联函数只由色单态介子极点饱和，重子质量发散如 $O(N_c)$ 根本退出了低能谱——唯一能以 $O(N_c)$ 量级饱和反常的只有无质量 Goldstone 介子极点。

**3. 格点 QCD 第一性原理模拟**：对 $N_c = 3, N_f = 2$ 的非微扰格点模拟直接测出了非零的 $\rho(0)$ 与 $\langle\bar q q\rangle$，同时证实了 $m_\pi^2 \propto m_q$ 趋于零而核子质量外推至手征极限仍高达 $m_N \approx 880\text{–}940\ \mathrm{MeV}$。

至此，一个看似矛盾的事实得到了完美统一的解释：同为低能强子，**为什么 $\pi$ 介子在手征极限下严格无质量，而质子、中子却凭空长出近 $1\ \mathrm{GeV}$ 的质量？** 答案正是：禁闭 + 反常匹配排除了全谱质量间隙，手征破缺让 $\pi$ 介子扮演无质量 Goldstone 玻色子去饱和反常，从而解放了核子，让它们从强耦合胶子场与夸克凝聚的相互作用能中动力学地获得 $m_N \sim \Lambda_{\mathrm{QCD}}$ 的巨大质量。

---

## 4. 为什么含动态夸克后"禁闭"如此难以精确陈述？

在[构造性场论篇](../stage-04-qft-core/08-constructive-qft-triviality.md)中我们看到，Clay 千禧年大奖问题陈述的是**纯 Yang–Mills 理论**（没有夸克）的存在性与质量间隙。许多人自然会问：把夸克放进来，把纯 Yang–Mills 的"Wilson 圈面积律"原样搬过来，不就是完整 QCD 的禁闭问题吗？答案是：**不行！一旦加入处于基础表示的动态夸克，纯 Yang–Mills 中所有精准的禁闭序参量都会瞬间失效。**

### 4.1 纯 Yang–Mills 的清晰序参量：面积律与 $\mathbb{Z}_3$ 中心对称性

在不含夸克的纯 $\mathrm{SU}(3)$ Yang–Mills 理论中，禁闭有两个严格而清晰的数学刻画（见[格点场论篇](../stage-04-qft-core/09-lattice-field-theory.md)与[QCD 主篇](03-qcd.md)）：

**1. 零温 Wilson 圈面积律**：取边长为空间 $R$、欧氏时间 $T$ 的大矩形闭合路径 $C$，Wilson 圈期望值满足

$$\langle W(R, T) \rangle = \left\langle \frac{1}{3}\operatorname{Tr}\,\mathcal{P}\exp\!\left(i g_s \oint_C A_\mu\,dx^\mu\right) \right\rangle \sim e^{-\sigma R T} \qquad (R, T \to \infty),$$

直接给出随距离线性增长的静态夸克–反夸克势 $V(R) = -\lim_{T\to\infty}\frac{1}{T}\ln\langle W(R,T)\rangle \sim \sigma R$，弦张力 $\sigma \gt 0$，把一对无穷重静态色荷拉开到无穷远需要无穷大能量。

**2. 有限温 $\mathbb{Z}_3$ 中心对称性与 Polyakov 圈**：在欧氏时间紧化为周期 $\beta = 1/T_{\mathrm{temp}}$ 的有限温理论中，将固定时间切片 $t = t_0$ 上所有时间方向格点链接变量同乘 $\mathrm{SU}(3)$ 的中心元 $z = e^{2\pi i k/3}\mathbf{1} \in \mathbb{Z}_3$，由于每个时间方向的 plaquette 同时包含一进一出两条时间链接，因子 $z z^* = 1$ 抵消，纯 Yang–Mills 作用量严格不变。但沿时间方向绕行一圈的 **Polyakov 圈**

$$P(\vec x) = \frac{1}{3}\operatorname{Tr}\,\mathcal{P}\exp\!\left(i g_s \int_0^\beta dt\,A_4(t, \vec x)\right)$$

按 $P(\vec x) \to z\,P(\vec x)$ 变换。因为 $\langle P \rangle = e^{-\beta F_q}$ 度量单个孤立静态重夸克的自由能 $F_q$，所以 $\mathbb{Z}_3$ 中心对称性未破缺（$\langle P \rangle = 0$）精确等价于 $F_q = +\infty$——**严格的静态色荷禁闭**。

### 4.2 动态夸克与弦断裂（String Breaking）

一旦把基础表示（$\mathbf{3}$）的动态轻夸克放进拉氏量，上述两把精密标尺同时碎裂：

**1. $\mathbb{Z}_3$ 中心对称性被显式破坏**：格点上的夸克时间跳跃项 $\bar q(x) U_4(x) q(x + \hat 4)$ 在中心变换下获得非平凡相位 $z \neq 1$，无法被任何单值夸克场变换吸收。因此中心对称性荡然无存，Polyakov 圈期望值 $\langle P \rangle$ 在任何温度下都非零，不再区分禁闭相与退禁闭相。

**2. Wilson 圈面积律被弦断裂打回周长律**：现在试着把一对无穷重的静态探测夸克–反夸克 $Q\bar Q$ 拉开到距离 $R$。当 $R$ 较小时，它们之间的色电通量管储存线性势能 $\sigma R$（$\sigma \approx (440\ \mathrm{MeV})^2 \approx 0.19\ \mathrm{GeV}^2 \approx 1\ \mathrm{GeV/fm}$）。但当 $R$ 超过临界**弦断裂距离** $R_c$ 时，通量管储存的能量超过了从真空中拉出一对动态轻夸克 $q\bar q$、形成两个无色重–轻介子（$Q\bar q$ 与 $q\bar Q$）所需的能量阈值 $2 m_{\mathrm{hl}}$（此处 $m_{\mathrm{hl}} = M_{Q\bar q} - M_Q \approx 0.5\text{–}0.6\ \mathrm{GeV}$ 是重–轻介子相对重夸克的束缚能），因此

$$R_c \approx \frac{2 m_{\mathrm{hl}}}{\sigma} \approx \frac{1.0\text{–}1.2\ \mathrm{GeV}}{1.0\ \mathrm{GeV/fm}} \approx 1.0\text{–}1.2\ \mathrm{fm},$$

与格点 QCD 直接测得的 $R_c \approx 1.2\ \mathrm{fm}$ 高度吻合。超过 $R_c$ 后，色电弦瞬间**断裂**为两只彼此色中性、互不拉扯的介子！静态势 $V(R)$ 在 $R \gt R_c$ 时不再线性增长，而是平坦饱和到常数 $2 m_{\mathrm{hl}}$。于是大距离下（$T \gg R \gt R_c$），Wilson 圈的行为必然从面积律翻转为**周长律**：

$$\langle W(R, T) \rangle \sim e^{-V(R)T} \sim e^{-2 m_{\mathrm{hl}} T} \sim e^{-\mu\,\mathrm{Perimeter}(C)}.$$

物理学家很早就发现了一个令人警醒的事实（Fradkin–Shenker 1979）：如果把基础表示物质场的规范理论放在相图上，由于没有局域序参量区分"禁闭相"与"Higgs 相"，在存在基础表示标量场时两相甚至可以解析连通而无相变！在完整 QCD 中，虽然 $\pi$ 介子的手征破缺提供了清晰的手征相变，但**"禁闭"本身却不能再用"Wilson 圈面积律"或"$\langle P\rangle = 0$"来定义**——面积律在真实 QCD 中压根就是错的！

### 4.3 Post-Millennium Problem 4 的精准重构

既然面积律与中心对称性都已失效，如何用无懈可击的数学语言同时刻画完整 QCD 中的"禁闭"与"手征对称性破缺"？John Baez 在其 *Post-Millennium Problem 4*（*Confinement and Chiral Symmetry Breaking*）中给出了极其凝练的**渐近强子谱表述**：

> **Post-Millennium Problem 4（禁闭与手征对称性破缺）**：证明四维时空中带有 $N_f = 2$ 味严格无质量基础表示夸克的 $\mathrm{SU}(3)$ 量子色动力学满足以下三条性质：
>
> **1. 存在性与唯一性**：该理论作为满足 Wightman 公理的相对论量子场论（除总体能标 $\Lambda_{\mathrm{QCD}}$ 的选择外）唯一存在；
>
> **2. $\pi$ 介子（手征破缺）**：其渐近希尔伯特空间中**唯一**的无质量粒子是恰好 **3 个自旋为 $0$ 的粒子**；
>
> **3. 核子（禁闭、重子谱与同位旋）**：其渐近谱中携带重子数 $B = 1$ 的最轻稳定粒子是恰好 **2 个等质量的自旋为 $1/2$ 的粒子**（质量严格大于零）。

细读这三条，就能体会到"以谱立论"的惊人穿透力——它不依赖任何会被弦断裂破坏的辅助序参量，却把非微扰 QCD 的全部精髓一网打尽：

- **它精准编码了禁闭**：如果存在自由胶子，无质量谱中就会出现自旋为 $1$ 的粒子，违反第 2 条；如果存在自由夸克，无质量谱中就会出现自旋为 $1/2$ 且重子数 $B = 1/3$ 的粒子，同时违反第 2 条与第 3 条。渐近态全部落在无色强子谱中，色荷完全禁闭！
- **它精准编码了手征对称性破缺与 $\mathrm{U}(1)_A$ 反常**：无质量粒子"恰好 3 个、自旋 0"直接等同于 $\mathrm{SU}(2)_L \times \mathrm{SU}(2)_R \to \mathrm{SU}(2)_V$ 的 3 个 Goldstone 玻色子计数，同时排除了第 4 个无质量单态玻色子（确认 $\mathrm{U}(1)_A$ 反常起作用）；而 $B = 1$ 核子严格有质量（$m_N \gt 0$），直接排除了 't Hooft 反常匹配中的"无破缺无质量重子"分支。
- **它精准编码了未破缺的矢量对称性**：最轻 $B = 1$ 态稳定（$\mathrm{U}(1)_B$ 精确守恒）且恰好 2 个等质量（$\mathrm{SU}(2)_V$ 同位旋严格未破缺，与 Vafa–Witten 定理呼应）。

最后回到真实世界：在 $N_f = 2$ 手征极限的这一严格理论基础上，微弱地打开自然界极小的流夸克质量（$m_u \approx 2.2\ \mathrm{MeV}$、$m_d \approx 4.7\ \mathrm{MeV}$，来自电弱 Higgs 机制），3 个无质量 $\pi$ 介子立刻获得很小的赝 Goldstone 质量 $m_\pi \approx 135\text{–}140\ \mathrm{MeV}$，从而让真实 QCD 出现一个由 $m_\pi$ 设定的小质量间隙；而质子与中子原本在 $m_q = 0$ 时就已动力学地拥有 $\sim 900\ \mathrm{MeV}$ 质量，微小夸克质量只在上面叠加上约 $1\text{–}2\%$ 的微调（并连同电磁作用共同造成 $m_n - m_p \approx 1.3\ \mathrm{MeV}$ 的同位旋劈裂）。日常可见物质超过 $98\%$ 的质量，来自 QCD 的量纲嬗变与手征对称性破缺，而非 Higgs 玻色子。

---

## 5. 低能有效场论：手征微扰论（$\chi$PT）与 GOR 关系

在远低于强子共振能标（$\Lambda_\chi \equiv 4\pi f_\pi \approx 1.16\ \mathrm{GeV}$，以及 $m_\rho \approx 775\ \mathrm{MeV}$）的低能区，所有重强子（$\rho, \omega, N, \Delta, \dots$）都冻结了，唯有 3 个（近似）无质量的 $\pi$ 介子作为活跃自由度留了下来。虽然底层的 QCD 在此能区完全非微扰，但**对称性本身足以唯一锁定 $\pi$ 介子的低能有效拉氏量**——这就是 Weinberg（1979）与 Gasser–Leutwyler（1984）发展的**手征微扰论**（Chiral Perturbation Theory, $\chi$PT）。

### 5.1 陪集流形与非线性 $\sigma$ 模型

自发破缺 $\mathrm{SU}(2)_L \times \mathrm{SU}(2)_R \to \mathrm{SU}(2)_V$ 的真空流形（陪集空间）是

$$\mathcal{M} = \frac{\mathrm{SU}(2)_L \times \mathrm{SU}(2)_R}{\mathrm{SU}(2)_V} \cong \mathrm{SU}(2) \cong S^3.$$

用 $2\times 2$ 幺正矩阵场 $U(x) \in \mathrm{SU}(2)$ 参数化真空流形上的涨落（$\pi$ 介子场）：

$$U(x) = \exp\!\left(\frac{i}{f_\pi}\,\vec\pi(x)\cdot\vec\tau\right),$$

其中 $\vec\tau = (\tau^1, \tau^2, \tau^3)$ 为泡利矩阵，电荷本征态为 $\pi^\pm = \frac{1}{\sqrt{2}}(\pi_1 \mp i\pi_2)$、$\pi^0 = \pi_3$，具有质量量纲的常数 $f_\pi \approx 92\ \mathrm{MeV}$ 是由轴矢流矩阵元 $\langle 0 \rvert J_A^{a\mu}(0) \lvert \pi^b(p)\rangle = i p^\mu f_\pi \delta^{ab}$ 定义的 **$\pi$ 介子衰变常数**（由 $\pi^+ \to \mu^+ \nu_\mu$ 衰变宽度直接测得）。在手征群元 $(L, R) \in \mathrm{SU}(2)_L \times \mathrm{SU}(2)_R$ 作用下，$U(x)$ 仿照夸克双线性算符 $\bar q_R q_L$ 变换：

$$U(x) \;\longrightarrow\; L\,U(x)\,R^\dagger.$$

易验证：当 $\vec\pi = 0$ 时，$U = \mathbf{1}$ 仅在 $L = R \in \mathrm{SU}(2)_V$ 下保持不变，此时 $\vec\pi$ 按同位旋伴随表示（三重态）线性变换；而轴矢变换 $L = R^\dagger$ 把 $\vec\pi$ 做非线性平移，精确体现了真空流形的弯曲几何。

### 5.2 领头阶 $O(p^2)$ 手征拉氏量

按低能动量 $p$ 的幂次（$p / \Lambda_\chi$）与夸克质量 $M$ 的幂次（记为 $O(p^2)$，因下文将看到 $m_\pi^2 \propto M$）系统展开，构造所有满足 Lorentz 不变性与手征对称性的项。由于 $U^\dagger U = \mathbf{1}$，不含导数且严格手征不变的项只是常数，因此手征极限下领头阶必须含两个导数：$\operatorname{Tr}(\partial_\mu U^\dagger \partial^\mu U)$。

为了纳入微小夸克质量 $M = \operatorname{diag}(m_u, m_d)$ 的显式破缺效应，采用**伪场（spurion）技巧**：注意到 QCD 质量项 $-\bar q_L M q_R - \bar q_R M^\dagger q_L$ 若形式上赋予 $M$ 变换律 $M \to L M R^\dagger$ 就恢复手征不变性！于是在有效拉氏量中构造 $M$ 与 $U$ 线性组合的手征不变量 $\operatorname{Tr}(M U^\dagger + U M^\dagger)$，由此唯一写出领头阶 $O(p^2)$ 手征拉氏量：

$$\boxed{\;\mathcal{L}_{\chi\mathrm{PT}}^{(2)} = \frac{f_\pi^2}{4}\operatorname{Tr}\!\left(\partial_\mu U^\dagger \partial^\mu U\right) + \frac{f_\pi^2 B_0}{2}\operatorname{Tr}\!\left(M U^\dagger + U M^\dagger\right)\;}$$

其中只出现两个无法由对称性决定的低能常数（LEC）：$f_\pi$ 与 $B_0$（均具有质量量纲），它们浓缩了全部高能非微扰 QCD 动力学。

### 5.3 展开到 $O(\pi^2)$：GOR 关系与数值检验

记 $\Phi \equiv \vec\pi\cdot\vec\tau$，利用泡利矩阵恒等式 $\Phi^2 = \vec\pi^2 \mathbf{1}$，矩阵指数可以闭式求和（记 $r \equiv \lvert\vec\pi\rvert/f_\pi$、$\hat n \equiv \vec\pi/\lvert\vec\pi\rvert$）：

$$U(x) = \cos r\,\mathbf{1} + i \sin r\,(\hat n\cdot\vec\tau) = \mathbf{1} + \frac{i}{f_\pi}\Phi - \frac{1}{2f_\pi^2}\vec\pi^2\mathbf{1} - \frac{i}{6f_\pi^3}\vec\pi^2\Phi + \frac{1}{24 f_\pi^4}(\vec\pi^2)^2\mathbf{1} + \cdots.$$

先将拉氏量展开到 $O(\pi^2)$：

**动能项**：$\partial_\mu U = \frac{i}{f_\pi}\partial_\mu\Phi + O(\pi^2)$，结合 $\operatorname{Tr}(\tau^a\tau^b) = 2\delta^{ab}$，得

$$\frac{f_\pi^2}{4}\operatorname{Tr}(\partial_\mu U^\dagger \partial^\mu U)\Big|_{O(\pi^2)} = \frac{1}{4}\operatorname{Tr}(\partial_\mu\Phi\,\partial^\mu\Phi) = \frac{1}{2}(\partial_\mu \vec\pi)^2,$$

恰好是 3 个实标量场的正则动能项（这正是系数 $f_\pi^2/4$ 的由来）。

**质量项**：因为 $M = \operatorname{diag}(m_u, m_d)$ 为实对角阵，有 $M U^\dagger + U M^\dagger = 2\cos r\,M + i\sin r\,[\hat n\cdot\vec\tau, M]$。对易子的迹恒为零，故质量项精确等于

$$\mathcal{L}_{\mathrm{mass}} = f_\pi^2 B_0 (m_u + m_d)\cos\!\left(\frac{\lvert\vec\pi\rvert}{f_\pi}\right) = f_\pi^2 B_0 (m_u + m_d)\left[1 - \frac{\vec\pi^2}{2f_\pi^2} + \frac{(\vec\pi^2)^2}{24 f_\pi^4} - \cdots\right].$$

逐阶读出两条核心物理结果：

**1. 确定低能常数 $B_0$**：$O(\pi^0)$ 项给出了夸克质量导致的真空能量密度偏移 $\Delta\mathcal{E}_{\mathrm{vac}} = -\mathcal{L}_{\mathrm{vac}} = -f_\pi^2 B_0 (m_u + m_d)$。对照底层 QCD 哈密顿量 $\Delta\mathcal{H}_{\mathrm{QCD}} = m_u \bar u u + m_d \bar d d$，按 Hellmann–Feynman 定理对 $m_u$ 求偏导并取手征极限（由同位旋不变性 $\langle\bar u u\rangle = \langle\bar d d\rangle$），立刻把 $B_0$ 锁定为夸克凝聚：

$$\langle \bar u u \rangle = \frac{\partial \mathcal{E}_{\mathrm{vac}}}{\partial m_u}\Big|_{M=0} = -f_\pi^2 B_0 \quad\Longrightarrow\quad B_0 = -\frac{\langle \bar u u \rangle}{f_\pi^2} \gt 0.$$

**2. Gell-Mann–Oakes–Renner（GOR）关系**：$O(\pi^2)$ 项给出 $-\frac{1}{2} B_0(m_u + m_d)\vec\pi^2$，读出三只 $\pi$ 介子的共同领头阶质量平方 $m_\pi^2 = B_0(m_u + m_d)$。消去 $B_0$ 即得著名的 **GOR 关系**：

$$\boxed{\;m_\pi^2 f_\pi^2 = -(m_u + m_d)\langle \bar u u \rangle\;}$$

注意其中的重整化标度一致性：流夸克质量 $m_q(\mu)$ 与夸克凝聚 $\langle\bar u u\rangle(\mu)$ 各自依赖重整化标度 $\mu$，但它们的乘积 $(m_u + m_d)\langle\bar u u\rangle$ 是重整化群不变量，直接等于物理可观测量 $-m_\pi^2 f_\pi^2$。取 $\mu \approx 1\ \mathrm{GeV}$ 处的典型值 $m_u + m_d \approx 10\ \mathrm{MeV}$、$\langle\bar u u\rangle \approx -(250\ \mathrm{MeV})^3$ 与 $f_\pi \approx 92\ \mathrm{MeV}$（或在现代格点 $\overline{\mathrm{MS}}(2\ \mathrm{GeV})$ 标度下取 $m_u + m_d \approx 7\ \mathrm{MeV}$、$\langle\bar u u\rangle \approx -(275\ \mathrm{MeV})^3$），代入立刻算出

$$m_\pi = \sqrt{\frac{-(m_u + m_d)\langle \bar u u \rangle}{f_\pi^2}} \approx \sqrt{\frac{10 \times (250)^3}{92^2}}\ \mathrm{MeV} \approx 136\ \mathrm{MeV},$$

与实验值 $m_{\pi^0} = 135.0\ \mathrm{MeV}$、$m_{\pi^\pm} = 139.6\ \mathrm{MeV}$ 惊人吻合！同时，$m_\pi^2 \propto m_q$（即 $m_\pi \propto \sqrt{m_q}$）而非线性于 $m_q$，是 $\pi$ 介子作为赝 Goldstone 玻色子的独特指纹——也正因如此，格点 QCD 才把验证 $m_\pi^2$ 随 $m_q$ 线性趋于零当作手征破缺的黄金判据。

### 5.4 展开到 $O(\pi^4)$：导数耦合与 Adler 零点

将 $\mathcal{L}_{\chi\mathrm{PT}}^{(2)}$ 继续展开到四场项 $O(\pi^4)$（具体代数推导见自检第 4 题），得到 $\pi\pi$ 散射的领头阶相互作用拉氏量：

$$\mathcal{L}_{\chi\mathrm{PT}}^{(2)}\Big|_{O(\pi^4)} = \frac{1}{6 f_\pi^2}\Big[(\vec\pi\cdot\partial_\mu\vec\pi)^2 - \vec\pi^2(\partial_\mu\vec\pi)^2\Big] + \frac{m_\pi^2}{24 f_\pi^2}(\vec\pi^2)^2.$$

这一表达式揭示了 Goldstone 玻色子动力学最核心的特征：**在手征极限 $m_\pi = 0$ 下，全部相互作用项都带有两个导数，耦合强度正比于 $p^2 / f_\pi^2$！** 由此直接推出两项深刻预言：

- **Adler 零点（Adler zero）**：当任意一条外线 $\pi$ 介子的四动量趋于零（$p_\mu \to 0$）时，$\pi\pi$ 散射振幅（以及任意带一条软 $\pi$ 介子的散射振幅）严格趋于零！物理上极好理解：零动量的 Goldstone 玻色子对应空间均匀的常数位移 $\vec\pi \to \vec\pi + \vec\alpha$，它仅仅把整个真空在简并流形 $S^3$ 上做了一次整体对称旋转，不可能产生任何物理散射。
- **低能微扰论为何有效**：虽然强相互作用本身在低能下处于强耦合（$\alpha_s \sim 1$），但作为 Goldstone 玻色子的 $\pi$ 介子在低能下彼此**弱相互作用**！$\chi$PT 的有效展开参数是 $p^2 / (4\pi f_\pi)^2$ 与 $m_\pi^2 / (4\pi f_\pi)^2$（约 $0.015$）。正是这种"底层强耦合、低能有效自由度弱耦合"的奇迹，使 Weinberg 早在 1966 年就能不解 QCD 就精确算出 $\pi\pi$ 散射长度，且与后来的高精度实验完全一致。

---

## 6. 小结

本篇把[QCD 主篇](03-qcd.md)遗留的低能非微扰谜题推进到了现代数学物理的前沿：

1. **经典对称群的量子分流**：两味无质量 QCD 的 $\mathrm{U}(2)_L\times\mathrm{U}(2)_R$ 拆为四个命运迥异的因子——$\mathrm{U}(1)_B$ 与 $\mathrm{SU}(2)_V$ 精确保持（稳定且等质量的核子二重态），$\mathrm{U}(1)_A$ 被色反常与瞬子显式破坏（消除第 4 个无质量玻色子），$\mathrm{SU}(2)_A$ 被夸克凝聚自发破缺（产生 3 个无质量 $0^-$ $\pi$ 介子）。
2. **三大非微扰严格支柱**：Banks–Casher 关系 $\langle\bar q q\rangle = -\pi\rho(0)$ 把手征破缺刻画为近零 Dirac 模的宏观堆积；Vafa–Witten 正测度定理禁止矢量对称性自发破缺并锁定 $\pi$ 介子为最轻强子（$m_\pi \le m_\rho, m_N$）；'t Hooft 反常匹配证明非零的 $\mathrm{SU}(2)_L^2\mathrm{U}(1)_B$ 反常排除了全谱质量间隙，并借助 $N_f = 3$ 整除性障碍与大 $N_c$ Coleman–Witten 定理指向手征破缺相。
3. **动态夸克与 Post-Millennium Problem 4**：基础表示夸克显式破坏 $\mathbb{Z}_3$ 中心对称性并触发弦断裂（$R_c \approx 1.2\ \mathrm{fm}$），使 Wilson 圈在大距离必然落入周长律；Baez 的 Post-Millennium Problem 4 于是改用渐近强子谱（唯一无质量粒子为 3 个自旋 $0$ 的 $\pi$，最轻稳定 $B=1$ 粒子为 2 个等质量自旋 $1/2$ 的核子）精确统一地陈述完整 QCD 的禁闭与手征破缺。
4. **低能有效场论**：$\chi$PT 将全部非微扰低能物理浓缩进陪集 $S^3$ 与两个常数 $(f_\pi, B_0)$，导出 GOR 关系 $m_\pi^2 f_\pi^2 = -(m_u+m_d)\langle\bar u u\rangle$ 与导数耦合主导的 Adler 零点。

---

## 7. 自检问题

### 题目 1：两味 QCD 拉氏量的手征分解与显式质量破缺

将两味 QCD 的夸克部分拉氏量 $\mathcal{L}_q = \bar q(i\slashed{D} - M)q$（$q = (u, d)^T$）用投影算符 $P_{L,R} = \frac{1\mp\gamma_5}{2}$ 分解为 $q_L, q_R$ 的表达式。严格证明：（1）当 $M = 0$ 时，$\mathcal{L}_q$ 在整体变换 $q_L \to U_L q_L$、$q_R \to U_R q_R$（$(U_L, U_R) \in \mathrm{U}(2)_L\times\mathrm{U}(2)_R$）下不变；（2）当 $M = m\mathbf{1}$（$m \neq 0$）时，精确对称群降为 $\mathrm{SU}(2)_V \times \mathrm{U}(1)_B$。

<details markdown="1">
<summary>点击显示答案</summary>

先验证投影算符的代数性质：由 $\gamma_5^2 = \mathbf{1}$、$\gamma_5^\dagger = \gamma_5$ 与 $\{\gamma_5, \gamma^\mu\} = 0$，立刻有

$$P_L^2 = P_L, \qquad P_R^2 = P_R, \qquad P_L P_R = P_R P_L = 0, \qquad P_L + P_R = \mathbf{1},$$

且 $\gamma^\mu P_L = P_R \gamma^\mu$、$\gamma^\mu P_R = P_L \gamma^\mu$。对共轭旋量，因 $P_L^\dagger = P_L$ 且 $P_L \gamma^0 = \gamma^0 P_R$，有

$$\bar q_L = (P_L q)^\dagger \gamma^0 = q^\dagger P_L \gamma^0 = \bar q P_R, \qquad \bar q_R = \bar q P_L.$$

将 $q = q_L + q_R$ 与 $\bar q = \bar q_L + \bar q_R$ 代入拉氏量。对动能项，交叉项消失：

$$\bar q_L i\slashed{D} q_R = \bar q P_R i\slashed{D} P_R q = \bar q P_R P_L i\slashed{D} q = 0, \qquad \bar q_R i\slashed{D} q_L = \bar q P_L P_R i\slashed{D} q = 0.$$

对质量项，对角项消失：

$$\bar q_L M q_L = \bar q P_R M P_L q = \bar q M P_R P_L q = 0, \qquad \bar q_R M q_R = \bar q M P_L P_R q = 0.$$

（此处用了味空间矩阵 $M$ 与旋量矩阵 $P_{L,R}$ 对易。）于是拉氏量精确分解为

$$\mathcal{L}_q = \bar q_L i\slashed{D} q_L + \bar q_R i\slashed{D} q_R - \bar q_L M q_R - \bar q_R M q_L.$$

**(1) $M = 0$ 情形**：在 $q_L \to U_L q_L$、$q_R \to U_R q_R$ 下，有 $\bar q_L \to \bar q_L U_L^\dagger$、$\bar q_R \to \bar q_R U_R^\dagger$。因 $U_L, U_R$ 为时空常数的味矩阵，既与 $\partial_\mu$ 对易也与色矩阵 $A_\mu^a T^a$ 及旋量矩阵 $\gamma^\mu$ 对易，故

$$\bar q_L i\slashed{D} q_L \to \bar q_L U_L^\dagger U_L i\slashed{D} q_L = \bar q_L i\slashed{D} q_L, \qquad \bar q_R i\slashed{D} q_R \to \bar q_R U_R^\dagger U_R i\slashed{D} q_R = \bar q_R i\slashed{D} q_R,$$

严格不变，对称群为 $\mathrm{U}(2)_L \times \mathrm{U}(2)_R$。

**(2) $M = m\mathbf{1}$ 情形**：质量项变为

$$-m(\bar q_L q_R + \bar q_R q_L) \longrightarrow -m\big(\bar q_L U_L^\dagger U_R q_R + \bar q_R U_R^\dagger U_L q_L\big).$$

要求对任意场构型不变，充要条件为 $U_L^\dagger U_R = \mathbf{1}$，即 $U_L = U_R \equiv U \in \mathrm{U}(2)_V$。把 $U$ 分解为行列式相位与特殊幺正矩阵 $U = e^{i\alpha/3} V$（$V \in \mathrm{SU}(2)_V$），对应的精确剩余对称群（李代数层面）即为 $\mathrm{SU}(2)_V \times \mathrm{U}(1)_B$，所有轴矢变换（$\mathrm{SU}(2)_A$ 与 $\mathrm{U}(1)_A$）均被质量项显式破缺。

</details>

### 题目 2：Banks–Casher 关系的逐步推导与极限次序的物理意义

在四维欧氏空间中，从 $\langle\bar q q\rangle_{V,m} = -\frac{1}{V}\left\langle\operatorname{Tr}(\slashed{D}_E + m)^{-1}\right\rangle$ 出发，逐步证明 Banks–Casher 关系 $\langle\bar q q\rangle = -\pi\rho(0)$。然后讨论：如果颠倒极限次序，先固定有限体积 $V$ 取 $m \to 0^+$、再取 $V \to \infty$，结果是什么？请同时考虑 $Q_{\mathrm{top}} = 0$ 与 $Q_{\mathrm{top}} \neq 0$ 扇区（针对 $N_f = 2$），并说明这体现了哪一条普遍的统计物理原则。

<details markdown="1">
<summary>点击显示答案</summary>

**第一部分：推导 Banks–Casher 关系。**

在欧氏空间中，取厄米矩阵 $\gamma_\mu^E = (\gamma_\mu^E)^\dagger$ 及反厄米协变导数 $D_\mu^\dagger = -D_\mu$，于是 $i\slashed{D}_E[A]$ 厄米，其本征值 $\lambda_n \in \mathbb{R}$ 实。因为 $\{\gamma_5, \slashed{D}_E\} = 0$，若 $i\slashed{D}_E \psi_n = \lambda_n \psi_n$，则 $i\slashed{D}_E (\gamma_5\psi_n) = -\lambda_n (\gamma_5\psi_n)$，非零本征值成对出现 $\pm\lambda_n$。

算符 $\slashed{D}_E + m = -i(i\slashed{D}_E) + m$ 的本征值为 $-i\lambda_n + m$，因此

$$\langle\bar q q\rangle_{V,m} = -\frac{1}{V}\left\langle \sum_n \frac{1}{-i\lambda_n + m}\right\rangle_A = -\frac{1}{V}\left\langle \sum_n \frac{m + i\lambda_n}{\lambda_n^2 + m^2}\right\rangle_A.$$

由于非零本征值 $\pm\lambda_n$ 严格配对，虚部和 $\sum_n \frac{i\lambda_n}{\lambda_n^2 + m^2} = 0$ 精确抵消（零模 $\lambda_n = 0$ 处虚部也为零）。保留实部并引入单位四维体积的谱密度 $\rho_V(\lambda) = \frac{1}{V}\left\langle\sum_n \delta(\lambda - \lambda_n)\right\rangle_A$，得

$$\langle\bar q q\rangle_{V,m} = -\frac{1}{V}\left\langle \sum_n \frac{m}{\lambda_n^2 + m^2}\right\rangle_A = -\int_{-\infty}^{\infty} d\lambda\,\rho_V(\lambda)\,\frac{m}{\lambda^2 + m^2}.$$

先取热力学极限 $V \to \infty$，设 $\rho_V(\lambda) \to \rho(\lambda)$ 在 $\lambda = 0$ 附近连续。再取 $m \to 0^+$，作变量代换 $\lambda = m u$：

$$\lim_{m\to 0^+}\int_{-\infty}^{\infty} d\lambda\,\rho(\lambda)\,\frac{m}{\lambda^2 + m^2} = \lim_{m\to 0^+}\int_{-\infty}^{\infty} du\,\rho(m u)\,\frac{1}{u^2 + 1} = \rho(0)\int_{-\infty}^{\infty} \frac{du}{u^2 + 1} = \pi\,\rho(0).$$

带回负号即证得 $\langle\bar q q\rangle = -\pi\,\rho(0)$。

**第二部分：颠倒极限次序（先 $m \to 0^+$，后 $V \to \infty$）。**

在有限体积 $V$ 中，Dirac 算符谱是离散的，存在最小非零本征值 $\lambda_{\min} \gt 0$：

- **非零模贡献**：对任意 $\lambda_n \neq 0$，固定 $V$ 取 $m \to 0^+$ 时，$\frac{m}{\lambda_n^2 + m^2} \to 0$。
- **严格零模贡献（$Q_{\mathrm{top}} \neq 0$ 扇区）**：设有 $n_0 \ge \lvert Q_{\mathrm{top}}\rvert \ge 1$ 个严格零模，单个背景构型下 $\operatorname{Tr}(\slashed{D}_E+m)^{-1}$ 含奇异项 $n_0/m$。但是对 $N_f = 2$ 味夸克，路径积分权重包含费米子行列式 $[\det(\slashed{D}_E + m)]^{N_f} \propto m^{N_f n_0} = m^{2 n_0}$！因此该扇区对分子（带 $\operatorname{Tr}(\slashed{D}_E+m)^{-1}$ 的积分）的贡献标度为 $m^{2 n_0} \cdot \frac{n_0}{m} = n_0 m^{2n_0 - 1}$。只要 $n_0 \ge 1$，便有 $2 n_0 - 1 \ge 1$，故在 $m \to 0^+$ 时**零模贡献也严格趋于零**！（注：唯有 $N_f = 1$ 且 $n_0 = 1$ 时 $m^{1-1} = O(1)$ 才不趋零，这正好对应 $N_f = 1$ 根本没有未反常手征对称性、瞬子直接显式诱导 $\langle\bar q q\rangle \neq 0$ 的事实。）

因此，对两味 QCD，固定有限体积先取 $m \to 0^+$ 必定得到 $\lim_{m\to 0^+}\langle\bar q q\rangle_{V,m} = 0$，之后再取 $V \to \infty$ 仍恒为 $0$。

**物理原则**：这正是统计力学中"**有限体积内不可能发生自发对称性破缺**"的普遍定理——有限体系会在所有简并真空之间以有限隧穿振幅叠加，基态唯一且保持全部对称性；只有先取热力学极限 $V \to \infty$ 压灭真空间隧穿、再用无穷小显式破缺场 $m \to 0^+$ 挑出一个超选择扇区，才能测出非零序参量。

</details>

### 题目 3：'t Hooft 反常匹配：对比 $N_f = 2$ 与 $N_f = 3$

（1）计算两味 $N_c$ 色 QCD 中紫外夸克对混合三角反常 $\mathrm{SU}(2)_L^2 \mathrm{U}(1)_B$ 的贡献，并验证当 $N_c = 3$ 时，若假设手征对称性不破缺，单个无质量左手核子二重态 $N_L = (p_L, n_L)^T$（$B = 1$）在代数上恰好匹配该反常。
（2）转向 $N_f = 3$、$N_c = 3$ 的三味无质量 QCD，利用 $\mathrm{SU}(3)$ 表示论的三性（triality）严格证明：**任意**整重子数 $B \in \mathbb{Z}$ 的无色复合费米子在 $\mathrm{SU}(3)_L \times \mathrm{SU}(3)_R$ 的任意不可约表示 $(\mathbf{r}_L, \mathbf{r}_R)$ 下，对归一化 $\mathrm{SU}(3)_L^2 \mathrm{U}(1)_B$ 反常的贡献皆为 $3$ 的倍数，从而永远无法匹配紫外反常 $1$。由此简述为何 $N_f = 2$ 也同样选择手征破缺相。

<details markdown="1">
<summary>点击显示答案</summary>

**(1) $N_f = 2$ 的紫外与红外核子反常计算。**

取 $\mathrm{SU}(2)_L$ 生成元 $t^a = \tau^a/2$，满足 $2\operatorname{Tr}(t^a t^b) = \delta^{ab}$。在紫外，左手夸克 $q_L = (u_L, d_L)^T$ 有 $N_c$ 种色，每色构成一个 $\mathrm{SU}(2)_L$ 基础二重态，单个夸克重子数为 $B_q = 1/3$（对 $N_c = 3$；更一般地 $B_q = 1/N_c$）。右手夸克在 $\mathrm{SU}(2)_L$ 下为单态，不贡献。因此紫外归一化反常系数为

$$\mathcal{A}_{\mathrm{UV}}\big(\mathrm{SU}(2)_L^2 \mathrm{U}(1)_B\big) = \sum_{\text{LH 态}} B \cdot 2\operatorname{Tr}(t^a t^b)\Big|_{\delta^{ab}\text{ 系数}} = N_c \cdot B_q \cdot 1 = \frac{N_c}{3}.$$

对 $N_c = 3$，有 $\mathcal{A}_{\mathrm{UV}} = 1$。

若假设红外手征对称性不破缺，引入一对无质量、色单态的自旋 $1/2$ 复合核子 $N_L = (p_L, n_L)^T \sim (\mathbf{2}, \mathbf{1})$ 与 $N_R = (p_R, n_R)^T \sim (\mathbf{1}, \mathbf{2})$（重子数 $B_N = 1$，宇称对称且禁止质量项 $\bar N_L N_R$）。右手核子 $N_R$ 在 $\mathrm{SU}(2)_L$ 下为单态无贡献，左手核子 $N_L$ 给出

$$\mathcal{A}_{\mathrm{IR}}\big(\mathrm{SU}(2)_L^2 \mathrm{U}(1)_B\big) = 1 \cdot B_N \cdot 1 = 1 = \mathcal{A}_{\mathrm{UV}}.$$

因此对 $N_f = 2, N_c = 3$，单个无质量核子二重态在代数上确实满足 't Hooft 反常匹配方程。

**(2) $N_f = 3, N_c = 3$ 的模 $3$ 整除性证明。**

在 $N_f = 3$ 时，紫外夸克给出归一化反常（以 $T_2(\mathbf{3}) = 1$ 计，即 $2\operatorname{Tr}_{\mathbf{3}}(T^a T^b) = \delta^{ab}$）：

$$\mathcal{A}_{\mathrm{UV}}\big(\mathrm{SU}(3)_L^2 \mathrm{U}(1)_B\big) = N_c \cdot \frac{1}{3} \cdot T_2(\mathbf{3}) = 3 \cdot \frac{1}{3} \cdot 1 = 1.$$

设红外任意一个由夸克与胶子组成的无色重子处于 $\mathrm{SU}(3)_L \times \mathrm{SU}(3)_R$ 的不可约表示 $(\mathbf{r}_L, \mathbf{r}_R)$，重子数为整数 $B$。它对 $\mathrm{SU}(3)_L^2 \mathrm{U}(1)_B$ 反常的贡献为

$$\Delta\mathcal{A} = \pm B \cdot T_2(\mathbf{r}_L)\cdot \dim(\mathbf{r}_R)$$

（左手取正、右手取负）。由于它是色单态，所含夸克净数 $N_q - N_{\bar q} = 3B \equiv 0 \pmod 3$，因此左右两个 $\mathrm{SU}(3)$ 表示的三性 $t_L, t_R \in \{0, 1, 2\}$（Dynkin 标记 $(p, q)$ 的三性定义为 $t \equiv p - q \pmod 3$）满足 $t_L + t_R \equiv 0 \pmod 3$。利用 $\mathrm{SU}(3)$ 不可约表示 $(p, q)$ 的维数与二次 Dynkin 指标公式（归一化 $T_2(1,0)=1$）：

$$\dim(p, q) = \frac{1}{2}(p+1)(q+1)(p+q+2), \qquad T_2(p, q) = \frac{1}{24}(p+1)(q+1)(p+q+2)(p^2 + pq + q^2 + 3p + 3q).$$

分两种情形检验：

- **情形 A：$t_L \not\equiv 0 \pmod 3$**。此时 $t_R \equiv -t_L \not\equiv 0 \pmod 3$，即 $\mathbf{r}_R = (p', q')$ 满足 $p' \not\equiv q' \pmod 3$。于是 $(p', q') \bmod 3$ 必取 $\{0,1\}$、$\{0,2\}$ 或 $\{1,2\}$ 之一：若取 $\{0,1\}$，则 $p' + q' + 2 \equiv 0 \pmod 3$；若含 $2$，则对应的 $(2+1) \equiv 0 \pmod 3$。总之必有 $3 \mid \dim(\mathbf{r}_R)$，故 $3 \mid \Delta\mathcal{A}$。
- **情形 B：$t_L \equiv 0 \pmod 3$**。令 $\mathbf{r}_L = (p, q)$ 且 $q = p + 3k$（$k\in\mathbb{Z}$）。分母 $24 = 8 \times 3$ 含一个因子 $3$，只需证分子含 $9$：若 $p \equiv 0 \pmod 3$，则 $p^2+pq+q^2+3p+3q \equiv 0 \pmod 9$；若 $p \equiv 1 \pmod 3$，则 $p^2+pq+q^2+3p+3q = 3p(p+2) + 9(pk+k^2+k) \equiv 3\cdot 1\cdot 3 \equiv 0 \pmod 9$；若 $p \equiv 2 \pmod 3$，则 $p+1$、$q+1$ 与 $p^2+pq+q^2+3p+3q$ 三项各自被 $3$ 整除，分子被 $27$ 整除。三种余数下均有 $3 \mid T_2(\mathbf{r}_L)$，故 $3 \mid \Delta\mathcal{A}$。

综上，任意有限组整重子数无色复合费米子的总红外反常必满足 $\mathcal{A}_{\mathrm{IR}} \equiv 0 \pmod 3$，**绝不可能等于 $\mathcal{A}_{\mathrm{UV}} = 1$**！因此 $N_f = 3$ 无质量 QCD 必须发生手征对称性自发破缺。

**通向 $N_f = 2$ 的结论**：结合持续质量条件（给奇异夸克加上 $m_s \gt 0$ 并推向 $m_s \to \infty$ 退耦，若中间不发生退破缺相变则手征破缺延续至 $N_f = 2$）、大 $N_c$ Coleman–Witten 定理（对任意 $N_f \ge 1$ 均强制破缺）以及格点 QCD 模拟，两味 QCD 同样处于手征破缺相，核子由此获得动力学质量而非保持无质量。

</details>

### 题目 4：手征拉氏量展开至 $O(\pi^4)$、GOR 关系与数值估算

取等质量矩阵 $M = m\mathbf{1}$ 与 $U(x) = \exp\!\left(\frac{i}{f_\pi}\vec\pi(x)\cdot\vec\tau\right)$，将领头阶手征拉氏量 $\mathcal{L}_{\chi\mathrm{PT}}^{(2)} = \frac{f_\pi^2}{4}\operatorname{Tr}(\partial_\mu U^\dagger \partial^\mu U) + \frac{f_\pi^2 B_0}{2}\operatorname{Tr}(M U^\dagger + U M^\dagger)$ 显式展开到 $O(\pi^2)$ 与 $O(\pi^4)$，导出 $m_\pi^2 = 2 B_0 m$ 并写出 $O(\pi^4)$ 的导数相互作用项。再对一般 $M = \operatorname{diag}(m_u, m_d)$ 代入 $f_\pi = 92\ \mathrm{MeV}$、$m_u + m_d = 7\ \mathrm{MeV}$、$\langle\bar u u\rangle = -(250\ \mathrm{MeV})^3$ 计算 $m_\pi$ 的数值估计，并解释其与实验值 $135\text{–}140\ \mathrm{MeV}$ 略有差异的重整化标度原因。

<details markdown="1">
<summary>点击显示答案</summary>

记 $\Phi = \vec\pi\cdot\vec\tau$，由泡利矩阵关系得 $\Phi^2 = \vec\pi^2 \mathbf{1}$、$\Phi^3 = \vec\pi^2 \Phi$、$\Phi^4 = (\vec\pi^2)^2 \mathbf{1}$。将 $U(x)$ 展开至四阶：

$$U = \mathbf{1} + \frac{i}{f_\pi}\Phi - \frac{1}{2 f_\pi^2}\vec\pi^2\mathbf{1} - \frac{i}{6 f_\pi^3}\vec\pi^2\Phi + \frac{1}{24 f_\pi^4}(\vec\pi^2)^2\mathbf{1} + O(\pi^5).$$

**1. 动能项展开至 $O(\pi^4)$**：先求导数

$$\partial_\mu U = \frac{i}{f_\pi}\partial_\mu\Phi - \frac{1}{f_\pi^2}(\vec\pi\cdot\partial_\mu\vec\pi)\mathbf{1} - \frac{i}{6 f_\pi^3}\Big[2(\vec\pi\cdot\partial_\mu\vec\pi)\Phi + \vec\pi^2\partial_\mu\Phi\Big] + O(\pi^4).$$

计算 $\operatorname{Tr}(\partial_\mu U^\dagger \partial^\mu U)$ 的 $O(\pi^2)$ 与 $O(\pi^4)$ 项（利用 $\operatorname{Tr}(\mathbf{1})=2$、$\operatorname{Tr}(\tau^a)=0$、$\operatorname{Tr}(\tau^a\tau^b)=2\delta^{ab}$）：

- $O(\pi^2)$ 项：$\frac{1}{f_\pi^2}\operatorname{Tr}(\partial_\mu\Phi\,\partial^\mu\Phi) = \frac{2}{f_\pi^2}(\partial_\mu\vec\pi)^2$。
- $O(\pi^4)$ 项来自 $(2\text{ 阶})\times(2\text{ 阶})$ 以及 $(1\text{ 阶})\times(3\text{ 阶}) + \text{h.c.}$：
  - $(2\text{ 阶})\times(2\text{ 阶})$：$\frac{1}{f_\pi^4}(\vec\pi\cdot\partial_\mu\vec\pi)^2 \operatorname{Tr}(\mathbf{1}) = \frac{2}{f_\pi^4}(\vec\pi\cdot\partial_\mu\vec\pi)^2$；
  - $(1\text{ 阶})\times(3\text{ 阶}) + \text{h.c.}$：$-\frac{2}{6 f_\pi^4}\operatorname{Tr}\!\big[\partial_\mu\Phi\big(2(\vec\pi\cdot\partial^\mu\vec\pi)\Phi + \vec\pi^2\partial^\mu\Phi\big)\big] = -\frac{1}{3 f_\pi^4}\big[4(\vec\pi\cdot\partial_\mu\vec\pi)^2 + 2\vec\pi^2(\partial_\mu\vec\pi)^2\big]$。

两项相加得 $\frac{2}{3 f_\pi^4}\big[(\vec\pi\cdot\partial_\mu\vec\pi)^2 - \vec\pi^2(\partial_\mu\vec\pi)^2\big]$。整体乘以系数 $\frac{f_\pi^2}{4}$：

$$\mathcal{L}_{\mathrm{kin}} = \frac{1}{2}(\partial_\mu\vec\pi)^2 + \frac{1}{6 f_\pi^2}\Big[(\vec\pi\cdot\partial_\mu\vec\pi)^2 - \vec\pi^2(\partial_\mu\vec\pi)^2\Big] + O(\pi^6).$$

**2. 质量项展开至 $O(\pi^4)$**：对 $M = m\mathbf{1}$，有 $U + U^\dagger = 2\mathbf{1} - \frac{1}{f_\pi^2}\vec\pi^2\mathbf{1} + \frac{1}{12 f_\pi^4}(\vec\pi^2)^2\mathbf{1} + O(\pi^6)$，取迹后乘以 $\frac{f_\pi^2 B_0 m}{2}$：

$$\mathcal{L}_{\mathrm{mass}} = 2 f_\pi^2 B_0 m - \frac{1}{2}(2 B_0 m)\vec\pi^2 + \frac{2 B_0 m}{24 f_\pi^2}(\vec\pi^2)^2 + O(\pi^6).$$

对比标准质量项 $-\frac{1}{2}m_\pi^2\vec\pi^2$，直接读出

$$m_\pi^2 = 2 B_0 m,$$

而完整的 $O(\pi^4)$ 相互作用拉氏量为

$$\mathcal{L}^{(4)} = \frac{1}{6 f_\pi^2}\Big[(\vec\pi\cdot\partial_\mu\vec\pi)^2 - \vec\pi^2(\partial_\mu\vec\pi)^2\Big] + \frac{m_\pi^2}{24 f_\pi^2}(\vec\pi^2)^2.$$

可见手征极限 $m \to 0$ 时只剩双导数项，保证振幅在 $p_\mu \to 0$ 处存在 Adler 零点。

**3. GOR 数值估算**：对 $M = \operatorname{diag}(m_u, m_d)$，$2m$ 换为 $m_u + m_d$，结合 $B_0 = -\langle\bar u u\rangle / f_\pi^2$ 得 $m_\pi^2 f_\pi^2 = -(m_u + m_d)\langle\bar u u\rangle$。代入题给数值 $f_\pi = 92\ \mathrm{MeV}$、$m_u + m_d = 7\ \mathrm{MeV}$、$\langle\bar u u\rangle = -(250\ \mathrm{MeV})^3 = -1.5625\times 10^7\ \mathrm{MeV}^3$：

$$m_\pi^2 = \frac{7 \times 1.5625\times 10^7}{92^2}\ \mathrm{MeV}^2 = \frac{1.09375\times 10^8}{8464}\ \mathrm{MeV}^2 \approx 1.292\times 10^4\ \mathrm{MeV}^2,$$

开方得

$$m_\pi \approx 114\ \mathrm{MeV}.$$

该值与实验 $135\text{–}140\ \mathrm{MeV}$ 同量级但低约 $15\text{–}20\%$，核心原因在于**重整化标度错配**：$m_u + m_d \approx 7\ \mathrm{MeV}$ 对应 $\overline{\mathrm{MS}}(\mu = 2\ \mathrm{GeV})$ 标度下的流夸克质量，而 $-(250\ \mathrm{MeV})^3$ 是早期在较低标度 $\mu \approx 1\ \mathrm{GeV}$ 下常用的凝聚估值。由于 $m_q(\mu)$ 随 $\mu$ 升高而减小、$\lvert\langle\bar u u\rangle(\mu)\rvert$ 随 $\mu$ 升高而增大（两者乘积为 RG 不变量），在统一标度 $\mu = 2\ \mathrm{GeV}$ 下格点 QCD 测得的 $\langle\bar u u\rangle \approx -(272\text{–}280\ \mathrm{MeV})^3$，代入立刻给出 $m_\pi \approx 130\text{–}136\ \mathrm{MeV}$，与实验精准吻合。

</details>

### 题目 5：动态夸克下的弦断裂估算与 Post-Millennium Problem 4 的动机

设 QCD 弦张力 $\sigma \approx (440\ \mathrm{MeV})^2 \approx 0.19\ \mathrm{GeV}^2$，重–轻（或典型低能）介子能量阈值为 $m_{\mathrm{meson}} \approx 0.5\text{–}1.0\ \mathrm{GeV}$。（1）换算 $\sigma$ 为 $\mathrm{GeV/fm}$ 单位，估算弦断裂临界距离 $R_c$（以 $\mathrm{fm}$ 为单位）；（2）推证为何大距离下完整 QCD 的 Wilson 圈 $\langle W(R,T)\rangle$ 必然从面积律转为周长律；（3）阐明为何 Baez 的 *Post-Millennium Problem 4* 采用"3 个无质量自旋 $0$ 的 $\pi$ 介子 + 2 个等质量有质量自旋 $1/2$ 的核子"这一渐近谱条件来替代面积律。

<details markdown="1">
<summary>点击显示答案</summary>

**(1) 弦张力换算与弦断裂距离 $R_c$ 估算。**

自然单位下 $\hbar c \approx 0.197\ \mathrm{GeV\cdot fm}$，故

$$\sigma = \frac{0.19\ \mathrm{GeV}^2}{0.197\ \mathrm{GeV\cdot fm}} \approx 0.96\ \mathrm{GeV/fm} \approx 1\ \mathrm{GeV/fm}.$$

拉开一对静态探针 $Q\bar Q$ 时，通量管储能 $V_{\mathrm{string}}(R) \approx \sigma R$。当该能量达到从真空激发一对动态轻夸克 $q\bar q$ 并组成两个无色介子所需的能量阈值 $2 m_{\mathrm{meson}}$ 时，弦发生断裂：

$$\sigma R_c \approx 2 m_{\mathrm{meson}} \quad\Longrightarrow\quad R_c \approx \frac{2 m_{\mathrm{meson}}}{\sigma}.$$

代入 $m_{\mathrm{meson}} \approx 0.5\text{–}1.0\ \mathrm{GeV}$ 与 $\sigma \approx 0.96\ \mathrm{GeV/fm}$：

- 若取静态–轻介子束缚能 $m_{\mathrm{hl}} \approx 0.5\text{–}0.6\ \mathrm{GeV}$（例如 $m_B - m_b \approx 0.5\text{–}0.6\ \mathrm{GeV}$），得 $R_c \approx 1.0\text{–}1.25\ \mathrm{fm}$（与格点 QCD 的实测值 $\approx 1.2\ \mathrm{fm}$ 吻合）；
- 若取较高介子质量 $m_{\mathrm{meson}} \approx 1.0\ \mathrm{GeV}$，得 $R_c \approx 2.1\ \mathrm{fm}$。

总之，弦断裂必然在强子尺度 $R_c \sim 1\text{–}2\ \mathrm{fm}$ 内发生。

**(2) Wilson 圈从面积律到周长律的转变。**

矩形 Wilson 圈 $\langle W(R, T)\rangle$ 的欧氏大时间行为由最低能量静态双荷态主导：$\langle W(R,T)\rangle \sim e^{-V(R)T}$。在存在动态基础表示夸克的理论中，系统的低能本征态包含两个候选通道：通量管态（能量 $\sim \sigma R$）与双介子态（能量 $\sim 2 m_{\mathrm{meson}}$，不随 $R$ 增长）。在 $R \lt R_c$ 的中等距离区，通量管态能量更低，Wilson 圈呈现近似面积律 $e^{-\sigma R T}$；但只要 $R \gt R_c$，双介子态的能量严格更低，静态势饱和于常数 $V(R) \to 2 m_{\mathrm{meson}}$，因此当 $T \gg R \gt R_c$ 时

$$\langle W(R, T)\rangle \sim e^{-2 m_{\mathrm{meson}} T} \sim e^{-m_{\mathrm{meson}}(2T + 2R)\big|_{T\gg R}},$$

退化为指数与圈周长 $2(R+T)$ 成正比的**周长律**（同时，基础表示夸克显式破坏 $\mathbb{Z}_3$ 中心对称性，Polyakov 圈 $\langle P\rangle$ 亦不再为零）。

**(3) Post-Millennium Problem 4 用渐近谱替代面积律的原因。**

既然面积律在含动态夸克的 QCD 中根本不成立，继续拿面积律当定理命题去证明就是南辕北辙。相对论量子场论最根本、不依赖规范选择或辅助序参量的物理对象，是满足 Wightman 公理的**渐近粒子希尔伯特空间与能谱**。Baez 的三条谱陈述以最小条件同时锁死了全部核心非微扰现象：

- **禁闭**：渐近谱中不存在自旋 $1$ 无质量胶子，也不存在分数重子数 $B = 1/3$ 的无质量夸克，所有物理渐近态都是无色强子；
- **手征对称性破缺与 $\mathrm{U}(1)_A$ 反常**：无质量粒子恰好是 3 个自旋 $0$ 态，精确对应 $\mathrm{SU}(2)_L\times\mathrm{SU}(2)_R \to \mathrm{SU}(2)_V$ 的 3 个 Goldstone 玻色子（排除了第 4 个无质量 $\mathrm{U}(1)_A$ 玻色子），且 $B = 1$ 核子有正质量（排除了无质量重子匹配反常的未破缺分支）；
- **矢量对称性保持**：最轻 $B=1$ 态稳定且恰好 2 个等质量，体现 $\mathrm{U}(1)_B \times \mathrm{SU}(2)_V$ 精确未破缺。

</details>

---

## 8. 参考

- **Steven Weinberg**, *The Quantum Theory of Fields, Vol. II: Modern Applications*, Chapter 19（自发对称性破缺、软 $\pi$ 定理、手征有效拉氏量与 GOR 关系）& Chapter 22（量子反常、$\mathrm{U}(1)_A$ 难题、't Hooft 反常匹配与持续质量条件）。
- **Matthew D. Schwartz**, *Quantum Field Theory and the Standard Model*, Chapters 28–30（手征对称性、手征微扰论、ABJ 反常、瞬子与 $\mathrm{U}(1)_A$ 问题）。
- **Michael E. Peskin & Daniel V. Schroeder**, *An Introduction to Quantum Field Theory*, Chapter 19（手征对称性破缺、轴矢反常与强子低能物理）。
- **T. Banks & A. Casher**, *Chiral Symmetry Breaking in Confining Theories*, Nucl. Phys. B **169** (1980) 103–125（Banks–Casher 关系 $\langle\bar q q\rangle = -\pi\rho(0)$ 的原始文献）。
- **C. Vafa & E. Witten**, *Restrictions on Symmetry Breaking in Vector-Like Gauge Theories*, Nucl. Phys. B **234** (1984) 173–188（正测度定理、矢量对称性不破缺证明与质量不等式）；另见 **D. Weingarten**, *Mass Inequalities for QCD*, Phys. Rev. Lett. **51** (1983) 1830。
- **G. 't Hooft**, *Naturalness, Chiral Symmetry, and Spontaneous Chiral Symmetry Breaking*, in *Recent Developments in Gauge Theories*, Cargèse 1979 (Plenum, 1980) 135–157（'t Hooft 反常匹配的奠基讲义）；另见 **S. Coleman & E. Witten**, *Chiral-Symmetry Breakdown in Large-$N$ Chromodynamics*, Phys. Rev. Lett. **45** (1980) 100。
- **John C. Baez**, *Post-Millennium Problems* 系列——*Problem 4: Confinement and Chiral Symmetry Breaking*（完整无质量两味 QCD 的 Wightman 强子谱精确表述）。
