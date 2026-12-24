# 热力学的公理化重构：Callen 熵公设、凸分析、稳定性与 Lieb–Yngvason 公理

> 路线图位置：第 3 部分（公理化与基础问题）· 第 16 章
> 前置知识：[第 1–4 章](04-thermodynamic-potentials-maxwell.md)（第一部分现象热力学：热平衡、第一/第二定律、热力学势与 Maxwell 关系）、[第 7–8 章](07-microcanonical-ensemble.md)（微正则与正则系综的统计背景）、多元微积分（Hessian 矩阵与正定性）与凸分析基础。
> 学习目标：理解从 Carnot 循环路线转向公理化重构的逻辑动机；熟练掌握 Callen 四条公设并由此严格演绎热/力/化学平衡条件、自发传热方向与热力学基本方程；由熵极大公设证明 $S(U,V,N)$ 的联合凹性与 $U(S,V,N)$ 的联合凸性，借 Hessian 判据严格导出热力学稳定性不等式与 Le Chatelier–Braun 原理；用凸分析中的 Legendre–Fenchel 变换统一解释各热力学势的凹凸性及 van der Waals 环的凸包（Maxwell 等面积法则）；了解 Lieb–Yngvason（1999）基于"绝热可达性"的现代无温度公理体系。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**Carnot 与 Clausius 的历史路线像考古一样从热机循环里一步步挖出熵，而公理化热力学直接倒转因果：Callen 将"平衡态总熵取极大"升格为原始公设，一次把平衡条件、热流方向、热力学稳定性（凹性/凸性）、Le Chatelier–Braun 原理与相共存（凸包构造）全部压缩进凸分析的几何结构里；Lieb–Yngvason 则更进一步，连温度与热量都不预设，仅凭机械意义上的"绝热可达性"偏序就把唯一的可加熵定理般地构造出来。**

## 2. 为何要公理化重读第一部分？

在第一部分（[第 1–4 章](03-second-law-entropy.md)）中，我们沿着 19 世纪的经典历史路线搭建了现象热力学：先借热平衡传递性引入经验温标（第零定律），再由功与热定义内能（第一定律），接着构造理想气体 Carnot 热机、诉诸 Kelvin–Planck 或 Clausius 表述证明 Carnot 定理，最终经 Clausius 不等式发现态函数 $S$。这条路线直觉亲切，但在逻辑结构上有三处明显短板：

1. **依赖具体热机构造**：将一条支配从恒星到黑洞的普适自然律绑在"理想气缸 + 两个热源的准静态循环"上，显得头重脚轻；
2. **稳定性与相变显得像外挂补丁**：在第一部分中，$C_V \ge 0$、$\kappa_T \ge 0$ 与 Maxwell 等面积法则似乎需要额外诉诸物理直觉或局部实验事实，未能与第二定律合成同一个数学命题；
3. **与统计力学的接口不对称**：在第二部分（[第 7 章](07-microcanonical-ensemble.md)）中，微正则系综一上来就由微观态数定义 $S = k_B \ln \Gamma(U,V,N)$，再通过 $\partial S/\partial U = 1/T$ 导出温度。宏观路线"先温度后熵"、微观路线"先熵后温度"，两套叙事恰好倒置。

Herbert Callen 在经典教材《Thermodynamics and an Introduction to Thermostatistics》中彻底翻转了宏观热力学的起点：**直接把平衡态与熵函数的存在及其极值性质列为公设**，把传统的第一、第二、第三定律和全部响应不等式统统变成公设的推论。这样一来，宏观热力学不仅结构极简、严密自洽，而且恰好成为微正则统计力学在热力学极限下的宏观投影。

## 3. Callen 四条公设与热力学定律的演绎

Callen 将研究对象聚焦于**简单系统**（macroscopically homogeneous, isotropic, uncharged, chemically inert, sufficiently large that surface effects can be neglected, and not acted on by electric, magnetic, or gravitational fields）。由若干简单系统通过可调内部约束（隔板）拼成的整体称为**复合系统**。

### 3.1 四条公设的严格表述

- **公设 I（平衡态的广延变量完备性）**：存在一类称为**平衡态**的宏观态，简单系统的平衡态完全由一组广延变量——内能 $U$、体积 $V$ 以及各化学组分的粒子数 $N_1, N_2, \dots, N_r$——唯一刻画。
- **公设 II（熵极值公设）**：对任意复合系统，存在定义在所有平衡态上、关于各子系统广延变量的函数 $S$，称为**熵**（entropy），其性质如下：当某个内部约束被撤除时，系统在新的约束流形上所达到的最终平衡态，恰使总熵 $S$ 取**极大值**。
- **公设 III（可加性、可微性与能量单调性）**：复合系统的熵等于各子系统熵之和，即 $S = \sum_{\alpha} S^{(\alpha)}(U^{(\alpha)}, V^{(\alpha)}, N_1^{(\alpha)}, \dots, N_r^{(\alpha)})$；每个简单系统的熵函数 $S(U,V,N_1,\dots,N_r)$ 连续、可微，且在固定其余广延变量时是内能 $U$ 的**严格单调递增函数**：$\left(\frac{\partial S}{\partial U}\right)_{V, N_1, \dots, N_r} \gt 0$。
- **公设 IV（Nernst / 第三定律）**：当 $\left(\frac{\partial U}{\partial S}\right)_{V, N_1, \dots, N_r} \to 0^+$ 时，任意系统的熵趋于零（至少趋于与体积、压强等无关的普适常数）：$\lim_{T \to 0^+} S = 0$。

立刻读出公设 III 暗藏的两条强力推论：

1. **一次齐次性与 Euler 关系**：将宏观均匀的简单系统复制 $\lambda$ 份拼成复合系统，可加性给出 $S(\lambda U, \lambda V, \lambda N) = \lambda S(U, V, N)$（对正有理数成立，由连续性延拓至一切 $\lambda \gt 0$）。这正是[第 4 章](04-thermodynamic-potentials-maxwell.md)中 Euler 关系与 Gibbs–Duhem 关系的公理源头。
2. **熵表象与能量表象的全局可逆性**：严格单调性 $(\partial S/\partial U)_{V,N} \gt 0$ 保证关系式 $S = S(U,V,N)$ 可以全局唯一反解为 $U = U(S,V,N)$（能量表象），且绝对温度必然为正。从统计力学看，只要系统哈密顿量无能量上界（如含动能项），微观态数 $\Gamma(U)$ 随 $U$ 严格递增，该性质自然成立；只有在能量有上界的局域自旋子系统中才可能局部违背单调性而出现负绝对温度。

### 3.2 基本方程、强度量与平衡条件

为简洁起见，以下以单组分简单系统 $(U,V,N)$ 为例（多组分只需把 $\mu\,\mathrm{d}N$ 换作 $\sum_i \mu_i\,\mathrm{d}N_i$）。由公设 III 的可微性，写出熵表象的基本微分式：

$$\mathrm{d}S = \left(\frac{\partial S}{\partial U}\right)_{V,N}\mathrm{d}U + \left(\frac{\partial S}{\partial V}\right)_{U,N}\mathrm{d}V + \left(\frac{\partial S}{\partial N}\right)_{U,V}\mathrm{d}N.$$

直接将三个偏导数**定义**为系统的强度量（热力学温度 $T$、压强 $P$ 与化学势 $\mu$）：

$$\boxed{\;\frac{1}{T} \equiv k_B \beta \equiv \left(\frac{\partial S}{\partial U}\right)_{V,N}, \qquad \frac{P}{T} \equiv \left(\frac{\partial S}{\partial V}\right)_{U,N}, \qquad -\frac{\mu}{T} \equiv \left(\frac{\partial S}{\partial N}\right)_{U,V}\;}$$

反解 $\mathrm{d}U$，立刻恢复熟知的热力学基本方程：

$$\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V + \mu\,\mathrm{d}N,$$

其中 $T = (\partial U/\partial S)_{V,N} \gt 0$、$P = -(\partial U/\partial V)_{S,N}$、$\mu = (\partial U/\partial N)_{S,V}$。注意在 Callen 体系里，这一步甚至还没有提过"温度计"或"热机"——$T, P, \mu$ 的物理身份是由下面公设 II 的极大值条件赋予的。

考察由两个简单子系统 $(1)$、$(2)$ 组成的孤立复合系统，总内能 $U_1 + U_2 = U_{\text{tot}}$、总体积 $V_1 + V_2 = V_{\text{tot}}$、总粒子数 $N_1 + N_2 = N_{\text{tot}}$ 守恒。由公设 III，$S_{\text{tot}} = S_1(U_1, V_1, N_1) + S_2(U_2, V_2, N_2)$。

**1. 热平衡与传热方向**：撤除绝热约束（换成刚性不透粒子导热壁），$V_1, V_2, N_1, N_2$ 固定，$\mathrm{d}U_2 = -\mathrm{d}U_1$。由公设 II，平衡态处一阶变分为零：

$$\mathrm{d}S_{\text{tot}} = \left(\frac{1}{T_1} - \frac{1}{T_2}\right)\mathrm{d}U_1 = 0 \implies T_1 = T_2.$$

若初始时两子系统温差微小（$T_1 \gt T_2$），撤除隔热后系统向熵增方向演化，须满足 $\Delta S_{\text{tot}} \approx \left(\frac{1}{T_1} - \frac{1}{T_2}\right)\Delta U_1 \gt 0$。因 $T_1 \gt T_2 \gt 0$ 故 $\frac{1}{T_1} - \frac{1}{T_2} \lt 0$，从而必然有 $\Delta U_1 \lt 0$、$\Delta U_2 \gt 0$——**热量自发从高温物体流向低温物体**（Clausius 表述被直接证明）。

**2. 力学平衡**：若隔板既导热又可无摩擦移动（$\mathrm{d}U_2 = -\mathrm{d}U_1$，$\mathrm{d}V_2 = -\mathrm{d}V_1$），则

$$\mathrm{d}S_{\text{tot}} = \left(\frac{1}{T_1} - \frac{1}{T_2}\right)\mathrm{d}U_1 + \left(\frac{P_1}{T_1} - \frac{P_2}{T_2}\right)\mathrm{d}V_1 = 0 \implies T_1 = T_2,\quad P_1 = P_2.$$

同温下若 $P_1 \gt P_2$，则 $\Delta S_{\text{tot}} = \frac{P_1 - P_2}{T}\Delta V_1 \gt 0 \implies \Delta V_1 \gt 0$，高压区膨胀压缩低压区。

**3. 化学/扩散平衡**：若隔板导热、固定但透粒子（$\mathrm{d}N_2 = -\mathrm{d}N_1$），则

$$\mathrm{d}S_{\text{tot}} = \left(\frac{1}{T_1} - \frac{1}{T_2}\right)\mathrm{d}U_1 - \left(\frac{\mu_1}{T_1} - \frac{\mu_2}{T_2}\right)\mathrm{d}N_1 = 0 \implies T_1 = T_2,\quad \mu_1 = \mu_2.$$

同温下若 $\mu_1 \gt \mu_2$，则 $\Delta N_1 \lt 0$，粒子自发从高化学势流向低化学势。

### 3.3 熵极大原理与内能极小原理的等价性

用能量表象处理力学或热力学势问题往往更顺手。利用公设 III 的 $(\partial S/\partial U)_{V,N} \gt 0$，可以严格证明：

> **定理（极值原理等价性）**：对于孤立复合系统，**固定总内能使总熵取极大**（熵极大原理），与**固定总熵使总内能取极小**（内能极小原理）互为充要条件。

直觉几何一目了然：在 $(U, S)$ 平面上，平衡态对应于固定 $U$ 时位于允许区域上边界的点（最大 $S$）；由于边界曲线 $S_{\max}(U)$ 随 $U$ 严格递增，该点同时也是固定 $S$ 时位于允许区域最左端的点（最小 $U$）。严格反证推导留作自检问题 1。正是这一等价性，使得[第 4 章](04-thermodynamic-potentials-maxwell.md)中 Helmholtz 自由能 $F$、Gibbs 自由能 $G$ 等势函数的极小值原理全部顺理成章。

## 4. 凹性与热力学稳定性：Hessian 判据与 Le Chatelier–Braun 原理

公设 II 不仅给出平衡的一阶条件（$\mathrm{d}S = 0$），还锁死了二阶条件——平衡态必须是**极大值**而非极小值或鞍点。这直接赋予熵与内能强大的全局几何性质：**凹性与凸性**。

### 4.1 熵的联合凹性与内能的联合凸性

考虑两个完全相同的单组分简单系统，分别处于平衡态 $X_1 = (U_1, V_1, N_1)$ 与 $X_2 = (U_2, V_2, N_2)$，先用不可穿透的绝热刚性隔板拼成一个孤立复合系统。由可加性（公设 III），此时复合系统的总熵为 $S(X_1) + S(X_2)$。

现在撤除隔板，让两子系统充分交换能量、体积与粒子直至达到均匀平衡。总广延变量为 $X_1 + X_2$，由一次齐次性，最终均匀态的熵为 $S(X_1 + X_2) = 2 S\!\left(\frac{X_1 + X_2}{2}\right)$。由公设 II，撤除约束不能使熵减小，故

$$S(X_1) + S(X_2) \le S(X_1 + X_2) \iff S\!\left(\frac{X_1 + X_2}{2}\right) \ge \frac{1}{2}S(X_1) + \frac{1}{2}S(X_2).$$

此即**中点凹性**（midpoint concavity）。配合公设 III 的连续性，数学分析的标准结论立得对任意 $\lambda \in [0, 1]$ 成立**联合凹性**：

$$\boxed{\;S\!\left(\lambda X_1 + (1-\lambda) X_2\right) \ge \lambda S(X_1) + (1-\lambda) S(X_2)\;}$$

其物理本质极为深刻：**均匀混合/均一化不会降低熵**；反之，若某假想物态方程在某区间内使 $S$ 局部呈下凸（违背凹性），系统就会自发分裂成两相以抬高总熵——这正是下一节相分离的根源。

切换到能量表象：设状态 $1$ 与 $2$ 的广延量为 $(S_1, V_1, N_1)$ 与 $(S_2, V_2, N_2)$，按权重 $\lambda, 1-\lambda$ 混合。由上述凹性，

$$S\!\left(\lambda U_1 + (1-\lambda) U_2,\, \lambda V_1 + (1-\lambda) V_2,\, \lambda N_1 + (1-\lambda) N_2\right) \ge \lambda S_1 + (1-\lambda) S_2.$$

因为 $U(S, V, N)$ 对 $S$ 严格递增（$T \gt 0$），对不等式两端在相同的 $(V, N) = (\lambda V_1 + (1-\lambda)V_2,\, \lambda N_1 + (1-\lambda)N_2)$ 下同时作用单调增函数 $U(\,\cdot\,, V, N)$，立得内能的**联合凸性**：

$$\boxed{\;U\!\left(\lambda S_1 + (1-\lambda) S_2,\, \lambda V_1 + (1-\lambda) V_2,\, \lambda N_1 + (1-\lambda) N_2\right) \le \lambda U(S_1, V_1, N_1) + (1-\lambda) U(S_2, V_2, N_2)\;}$$

### 4.2 Hessian 矩阵与局域热力学稳定性不等式

对于二阶连续可微函数，联合凹性等价于 Hessian 矩阵处处负半定（$H_S \preceq 0$），联合凸性等价于 Hessian 矩阵处处正半定（$H_U \succeq 0$）。这里有一个容易踩坑的数学细节：因 $U(S,V,N)$ 满足一次齐次性 $U(\lambda S, \lambda V, \lambda N) = \lambda U(S,V,N)$，沿径向缩放方向 $(S,V,N)^T$ 的二阶导数恒为零，故完整 $3\times 3$ Hessian 矩阵必然奇异（见自检问题 2）。为消除这一平庸的尺缩自由度，必须**固定一个广延量**（最自然的是固定 $N$，或等价地改用单粒子密度 $u(s,v) \equiv U/N$，其中 $s \equiv S/N,\, v \equiv V/N$）。

固定 $N$ 后，考察 $U(S, V)$ 的 $2\times 2$ Hessian 矩阵（记偏导下标 $U_{SS} \equiv \partial^2 U/\partial S^2$ 等）：

$$H_U = \begin{pmatrix} U_{SS} & U_{SV} \\ U_{VS} & U_{VV} \end{pmatrix}, \qquad U_{SV} = U_{VS}.$$

写出各个矩阵元的物理含义：

$$U_{SS} = \left(\frac{\partial T}{\partial S}\right)_V = \frac{T}{C_V}, \qquad U_{VV} = -\left(\frac{\partial P}{\partial V}\right)_S = \frac{1}{V\kappa_S}, \qquad U_{SV} = \left(\frac{\partial T}{\partial V}\right)_S = -\left(\frac{\partial P}{\partial S}\right)_V,$$

其中 $C_V = T(\partial S/\partial T)_V$ 为定容热容，$\kappa_S = -\frac{1}{V}(\partial V/\partial P)_S$ 为绝热压缩率。

由 Sylvester 判据，$H_U$ 正半定当且仅当主对角元非负且行列式非负：

**1. 热稳定性（对角元 $U_{SS} \ge 0$）**：因 $T \gt 0$，

$$U_{SS} = \frac{T}{C_V} \ge 0 \implies C_V \ge 0.$$

在熵表象里等价于 $S_{UU} = \left(\frac{\partial (1/T)}{\partial U}\right)_V = -\frac{1}{T^2 C_V} \le 0$。若 $C_V \lt 0$，一小块涨落得热反而降温，会持续从周围吸热直至失控崩溃（长程引力系统如恒星之所以会出现负热容，正是因为违背了公设 III 的短程可加性）。

**2. 绝热力学稳定性（对角元 $U_{VV} \ge 0$）**：

$$U_{VV} = \frac{1}{V\kappa_S} \ge 0 \implies \kappa_S \ge 0.$$

**3. 联合稳定性与 Schur 补（$\det H_U = U_{SS}U_{VV} - U_{SV}^2 \ge 0$）**：利用全微分 $\mathrm{d}T = U_{SS}\,\mathrm{d}S + U_{SV}\,\mathrm{d}V$ 与 $\mathrm{d}(-P) = U_{VS}\,\mathrm{d}S + U_{VV}\,\mathrm{d}V$，令 $\mathrm{d}T = 0$ 解出 $(\partial S/\partial V)_T = -U_{SV}/U_{SS}$，代入 $\mathrm{d}(-P)$ 得等温压缩率 $\kappa_T = -\frac{1}{V}(\partial V/\partial P)_T$ 的倒数：

$$\frac{1}{V\kappa_T} = -\left(\frac{\partial P}{\partial V}\right)_T = U_{VV} - \frac{U_{SV}^2}{U_{SS}} = \frac{\det H_U}{U_{SS}} \ge 0 \implies \kappa_T \ge 0.$$

对称地，令 $\mathrm{d}P = 0$ 解出 $(\partial V/\partial S)_P = -U_{SV}/U_{VV}$，代入 $\mathrm{d}T$ 得定压热容 $C_P$ 的倒数：

$$\frac{T}{C_P} = \left(\frac{\partial T}{\partial S}\right)_P = U_{SS} - \frac{U_{SV}^2}{U_{VV}} = \frac{\det H_U}{U_{VV}} \ge 0 \implies C_P \ge 0.$$

注意到 $\frac{U_{SV}^2}{U_{SS}} \ge 0$ 与 $\frac{U_{SV}^2}{U_{VV}} \ge 0$，上述两个 Schur 补恒等式一口气给出热力学响应函数的全部基本不等式链：

$$\boxed{\;C_P \ge C_V \ge 0, \qquad \kappa_T \ge \kappa_S \ge 0\;}$$

而且把行列式的两种写法 $\det H_U = \frac{T}{C_V V \kappa_T} = \frac{T}{C_P V \kappa_S}$ 直接画等号，一行即得[第 4 章](04-thermodynamic-potentials-maxwell.md)中用长串偏导变换才算出的普适比值：

$$\frac{C_P}{C_V} = \frac{\kappa_T}{\kappa_S}.$$

更进一步，由 $U_{SV} = -\left(\frac{\partial P}{\partial S}\right)_V = -\frac{T}{C_V}\left(\frac{\partial P}{\partial T}\right)_V = -\frac{T\alpha}{C_V \kappa_T}$（$\alpha \equiv \frac{1}{V}(\partial V/\partial T)_P$ 为等压热膨胀系数），代回 $\frac{T}{C_V} - \frac{T}{C_P} = \frac{U_{SV}^2}{U_{VV}} = V\kappa_S U_{SV}^2$ 并利用 $\kappa_S/\kappa_T = C_V/C_P$，立刻重现

$$C_P - C_V = \frac{T V \alpha^2}{\kappa_T} \ge 0.$$

### 4.3 Le Chatelier 原理与 Le Chatelier–Braun 原理

上述 Hessian 正半定性藏着两条著名的定性—定量物理法则，许多教材把两者混为一谈，但 Callen 清晰地区分了它们的层次：

**1. Le Chatelier 原理（一阶直接对抗）**：对处于稳定平衡的系统施加任意广延变量涨落 $\delta X_i$，其共轭强度量 $P_i \equiv \partial U/\partial X_i$ 的变化必满足

$$\delta P_i \cdot \delta X_i = U_{ii}\,(\delta X_i)^2 \ge 0.$$

即广延扰动激起的强度响应总倾向于**抵消**该扰动（体积缩小 $\delta V \lt 0$ 导致压强升高 $\delta(-P) \lt 0 \implies \delta P \gt 0$，推回原体积；输入熵 $\delta S \gt 0$ 导致温度升高 $\delta T \gt 0$，阻止继续吸热）。

**2. Le Chatelier–Braun 原理（二阶次级驰豫进一步削弱响应）**：考察耦合的两对变量 $(X_1, P_1)$ 与 $(X_2, P_2)$。若固定次级广延量 $X_2$，扰动 $\delta X_1$ 引起的直接强度变化为 $(\partial P_1/\partial X_1)_{X_2} = U_{11}$；若松开对 $X_2$ 的约束，允许系统通过次级过程调整 $X_2$ 以维持其共轭强度量 $P_2$ 不变，则总响应变为 Hessian 的 Schur 补：

$$\boxed{\;0 \le \left(\frac{\partial P_1}{\partial X_1}\right)_{P_2} = U_{11} - \frac{U_{12}^2}{U_{22}} \le U_{11} = \left(\frac{\partial P_1}{\partial X_1}\right)_{X_2}\;}$$

无论交叉耦合项 $U_{12}$ 是正还是负，平方 $U_{12}^2 \ge 0$ 永远削弱响应但不会使其反号！两个最直观的例子：

- **压缩气体**：快速绝热压缩（固定 $S$）时气体升温，压强剧增（高刚度 $1/(V\kappa_S)$）；若允许与热源导热（维持 $T$ 恒定），次级散热过程泄掉温升，压强增幅变小（更易压缩，$\kappa_T \ge \kappa_S$）。
- **加热气体**：定容加热（固定 $V$）全部能量转为内能，温升大（$T/C_V$ 大）；若允许等压膨胀（维持 $P$ 恒定），次级膨胀对外做功消耗部分热量，温升变小（$T/C_P \le T/C_V$，即 $C_P \ge C_V$）。

## 5. 凸分析视角下的 Legendre–Fenchel 变换与 Maxwell 等面积法则

在[第 4 章](04-thermodynamic-potentials-maxwell.md)和[理论力学书第 9 章](../../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md)中，我们以经典的微积分方式定义 Legendre 变换：要求通过 $p = f'(x)$ 反解 $x(p)$。然而，一旦系统发生**一阶相变**（如气液共存），自由能曲线出现线性平直段（$f'' = 0$），或者在平均场近似下出现非凸的 van der Waals 环（$f'' \lt 0$），经典反解 $x(p)$ 就不再唯一甚至失效。现代数学用**Legendre–Fenchel 变换**彻底解决了这一困难，并意外送给我们 Maxwell 等面积法则的严格几何证明。

### 5.1 Legendre–Fenchel 变换与热力学势的凹凸性规则

设 $f: \mathbb{R} \to \mathbb{R} \cup \{+\infty\}$ 为任意实函数（甚至不必凸、不必可微），其凸分析标准 **Legendre–Fenchel 变换**（又称凸共轭）定义为

$$f^*(p) \equiv \sup_{x} \left\{ p x - f(x) \right\}.$$

在热力学中，为与物理自由能符号对齐，我们将关于广延变量 $S$ 的变换写为下确界形式（本质只差整体负号）：固定 $V, N$，定义 **Helmholtz 自由能**为

$$\boxed{\;F(T, V, N) \equiv \inf_{S} \left\{ U(S, V, N) - T S \right\} = -U^*(T, V, N)\;}$$

同理，其余热力学势统一表现为多重下确界：

$$H(S, P, N) = \inf_{V} \left\{ U(S, V, N) + P V \right\}, \qquad G(T, P, N) = \inf_{S, V} \left\{ U(S, V, N) - T S + P V \right\},$$

$$\Omega(T, V, \mu) = \inf_{S, N} \left\{ U(S, V, N) - T S - \mu N \right\}.$$

这一写法立刻带来一条极其优雅的几何定理：**任意一族关于 $T$ 的仿射函数 $T \mapsto U(S,V,N) - T S$ 的逐点下确界，必然是 $T$ 的凹函数**（不依赖 $U$ 本身是否可微甚至是否凸！）；另一方面，若 $U(S,V,N)$ 关于 $(S,V)$ 联合凸，则对 $S$ 取下确界后关于剩余广延变量 $V$ 的**凸性得以保持**。证明只需两行：任取 $V_1, V_2$ 与任意 $S_1, S_2$，记 $V_\lambda = \lambda V_1 + (1-\lambda)V_2$、$S_\lambda = \lambda S_1 + (1-\lambda)S_2$，则

$$F(T, V_\lambda) \le U(S_\lambda, V_\lambda) - T S_\lambda \le \lambda [U(S_1, V_1) - T S_1] + (1-\lambda)[U(S_2, V_2) - T S_2],$$

对右端独立关于 $S_1, S_2$ 取下确界即得 $F(T, V_\lambda) \le \lambda F(T, V_1) + (1-\lambda) F(T, V_2)$。

由此得到 Callen 热力学势的**普遍凹凸性口诀**：**任意热力学势对其自变量中的广延变量是凸函数，对其强度变量是凹函数**。

| 热力学势 | 自然变量 | 广延变量方向（凸，$\partial^2 \ge 0$） | 强度变量方向（凹，$\partial^2 \le 0$） | 二阶导数与响应函数 |
| --- | --- | --- | --- | --- |
| 内能 $U$ | $(S, V, N)$ | $S, V$（固定 $N$ 联合凸） | 无 | $U_{SS} = T/C_V \ge 0,\; U_{VV} = 1/(V\kappa_S) \ge 0$ |
| 焓 $H$ | $(S, P, N)$ | $S$ | $P$ | $H_{SS} = T/C_P \ge 0,\; H_{PP} = -V\kappa_S \le 0$ |
| Helmholtz 自由能 $F$ | $(T, V, N)$ | $V$ | $T$ | $F_{TT} = -C_V/T \le 0,\; F_{VV} = 1/(V\kappa_T) \ge 0$ |
| Gibbs 自由能 $G$ | $(T, P, N)$ | 随 $N$ 线性 | $(T, P)$ 联合凹 | $G_{TT} = -C_P/T \le 0,\; G_{PP} = -V\kappa_T \le 0$ |
| 巨势 $\Omega$ | $(T, V, \mu)$ | 随 $V$ 线性 | $(T, \mu)$ 联合凹 | $\Omega_{TT} \le 0,\; \Omega_{\mu\mu} = -(\partial N/\partial \mu)_{T,V} \le 0$ |

注：对 $G(T,P,N) = N\mu(T,P)$ 与 $\Omega(T,V,\mu) = -V P(T,\mu)$，因 Euler 齐次性，关于剩下的唯一广延变量呈严格线性（同时满足凸与凹的边界情形），而对应的单粒子势 $\mu(T,P)$ 与压强 $-P(T,\mu)$ 关于两个强度变量是联合凹函数。

### 5.2 Fenchel–Moreau 定理、凸包构造与 Maxwell 等面积法则

当单粒子 Helmholtz 自由能 $f(T, v) \equiv F/N$ 是 $v$ 的真凸函数时，先做 Legendre–Fenchel 变换到 Gibbs 自由能（即化学势 $\mu(T, P) = \inf_v \{ f(T, v) + P v \}$），再逆变换回去：

$$f^{**}(T, v) \equiv \sup_{P} \left\{ \mu(T, P) - P v \right\},$$

**Fenchel–Moreau 对偶定理**保证：若 $f$ 下半连续且凸，则 $f^{**} = f$（变换完全可逆，无信息损失）；若 $f$ **非凸**（例如在平均场近似下强行假定体系保持空间均匀所算出的 $T \lt T_c$ 时的 van der Waals 自由能 $f_{\text{vdW}}(T,v)$），则二次变换 $f^{**}$ 给出 $f_{\text{vdW}}$ 的**最大凸下界**，即**下凸包**（lower convex envelope）：

$$\boxed{\;f^{**}(T, v) = \operatorname{conv} f_{\text{vdW}}(T, v)\;}$$

这在物理上恰恰是公设 II 的忠实执行！在 $T \lt T_c$ 的 van der Waals 等温线上，存在一段满足 $\partial^2 f_{\text{vdW}}/\partial v^2 = -(\partial P_{\text{vdW}}/\partial v)_T \lt 0$ 的**旋节不稳定区**（spinodal region），以及它两侧虽然局部凸但高于凸包的**亚稳区**（过热液体与过冷气体）。若系统被固定在平均单粒子体积 $v \in (v_l, v_g)$，保持均匀单相的自由能 $f_{\text{vdW}}(T, v)$ 高于公切线上的数值；系统必然自发相分离，分成单粒子体积为 $v_l$ 的液相（粒子份额 $\lambda$）与单粒子体积为 $v_g$ 的气相（粒子份额 $1-\lambda$），其中 $v = \lambda v_l + (1-\lambda) v_g$，从而把自由能压低到公切线（凸包）上的

$$f^{**}(T, v) = \lambda f_{\text{vdW}}(T, v_l) + (1-\lambda) f_{\text{vdW}}(T, v_g).$$

现在写下几何上的**双公切线条件**（公切线与曲线 $f_{\text{vdW}}(T,v)$ 在 $v_l$ 和 $v_g$ 处相切），看看它瞬间化作什么物理方程：

**1. 两切点斜率相等**（即压强相等）：

$$-\left(\frac{\partial f_{\text{vdW}}}{\partial v}\right)_T\Big|_{v_l} = -\left(\frac{\partial f_{\text{vdW}}}{\partial v}\right)_T\Big|_{v_g} = P_{\text{coex}}.$$

**2. 两切点共线（纵截距相等）**：切线方程为 $y(v) = f(v_l) - P_{\text{coex}}(v - v_l)$，要求过 $(v_g, f(v_g))$，即

$$f_{\text{vdW}}(T, v_g) - f_{\text{vdW}}(T, v_l) = -P_{\text{coex}}(v_g - v_l).$$

把等式移项，利用 $g = \mu = f + Pv$，得到两相**化学势相等**：

$$f_{\text{vdW}}(T, v_l) + P_{\text{coex}} v_l = f_{\text{vdW}}(T, v_g) + P_{\text{coex}} v_g \iff \mu_l(T, P_{\text{coex}}) = \mu_g(T, P_{\text{coex}}).$$

**3. Maxwell 等面积法则**：将左端写为沿 van der Waals 等温线的积分 $f_{\text{vdW}}(T, v_g) - f_{\text{vdW}}(T, v_l) = -\int_{v_l}^{v_g} P_{\text{vdW}}(T, v)\,\mathrm{d}v$，代回上式立刻得

$$\boxed{\;\int_{v_l}^{v_g} \left[ P_{\text{vdW}}(T, v) - P_{\text{coex}} \right] \mathrm{d}v = 0\;}$$

在 $P\text{–}v$ 图上，水平共存线 $P = P_{\text{coex}}$ 上方与下方由 van der Waals 环围出的两块面积必须严格相等！从凸分析的视角看，Maxwell 等面积法则不再是手工作图技巧，而是**热力学势必须通过 Legendre–Fenchel 双共轭取凸包**这一唯一数学原理的直接推论。在真实的热力学极限统计力学中（第 22–24 章），精确配分函数算出的自由能自动就是凸包，根本不会出现非物理的 van der Waals 环；环只是强行施加均匀性平均场近似的副产品。

## 6. Lieb–Yngvason 现代公理化（1999）简介

Callen 体系干净利落，但吹毛求疵的数学物理学家仍能挑出两个概念上的"预支"：其一，Callen 直接把可微熵函数 $S$ 写进了公设；其二，推平衡条件时仍然默认了"绝热壁/导热壁"与"热量流动"的前置概念。1999 年，Elliott Lieb 与 Jakob Yngvason 在《Physics Reports》发表里程碑长文 *The Physics and Mathematics of the Second Law of Thermodynamics*，彻底消除了这些前置概念——**既不提热机，也不提热量，甚至在一开始连温度都不出现**。

### 6.1 唯一原始概念：绝热可达性 $X \prec Y$

Lieb–Yngvason 将热力学的全部经验内容浓缩为平衡态空间 $\Gamma$ 上的一个纯机械二元关系——**绝热可达性**（adiabatic accessibility），记作 $X \prec Y$，其操作定义是：

> 状态 $Y$ 从状态 $X$ **绝热可达**（$X \prec Y$），当且仅当存在某个过程使系统从 $X$ 变为 $Y$，且该过程对系统以外的整个宇宙留下的**唯一净效果**是某个机械重物的升降（即只允许机械功交换，不允许与外界有任何传热，允许任意不可逆操作如 Joule 桨叶搅拌、自由膨胀、摩擦生热，甚至借助并最终复原的辅助装置）。

由此自然导出两个派生关系：

- **绝热等价**（可逆绝热相连）：$X \sim Y \iff (X \prec Y \text{ 且 } Y \prec X)$；
- **严格绝热可达**（不可逆绝热过程）：$X \prec\prec Y \iff (X \prec Y \text{ 且 } Y \not\prec X)$。

例如，Joule 桨叶搅拌使水升温满足 $X_{\text{冷}} \prec\prec X_{\text{热}}$；理想气体无外功自由膨胀满足 $(U, V_1) \prec\prec (U, V_2)$（$V_2 \gt V_1$）。注意这里完全没有使用"热"或"温度"二字，连绝热壁都可以被"没有热接触、仅靠机械重物作用"操作性地界定。

### 6.2 核心定理（熵原理）与 15 条公理的骨架

Lieb–Yngvason 追求的目标是将**熵原理**（Entropy Principle）作为**定理**而非公设来证明：

> **熵原理（目标定理）**：在所有平衡态空间上存在实值函数 $S$，同时满足：
> 1. **单调性**：对任意同一状态空间中可比较的两态 $X, Y$，$X \prec Y \iff S(X) \le S(Y)$；
> 2. **可加性**：对复合系统，$S((X, Y)) = S(X) + S(Y)$；
> 3. **广延性**：对任意缩放因子 $t \gt 0$，$S(t X) = t S(X)$。
> 而且这样的熵函数在固定普适常数尺度（即选定 $k_B$ 或开尔文温标）后，至多差一个仿射变换 $S \mapsto a S + b$（$a \gt 0$）唯一。

为推出该定理，Lieb 与 Yngvason 提出了 **15 条逻辑分工极其清晰的公理**，按功能可分为三层：

**第一层：绝热可达性的 6 条基本公理（A1–A6）**

- **A1 自反性**：$X \sim X$；
- **A2 传递性**：$X \prec Y$ 且 $Y \prec Z \implies X \prec Z$；
- **A3 一致性（复合相容）**：$X \prec X'$ 且 $Y \prec Y' \implies (X, Y) \prec (X', Y')$；
- **A4 缩放不变性**：$X \prec Y \implies t X \prec t Y$（$t \gt 0$）；
- **A5 剖分与重组**：对任意 $0 \lt \lambda \lt 1$，$X \sim ((1-\lambda)X, \lambda X)$（将均匀系统一分为二再无损合并，既无需做功也无不可逆性）；
- **A6 稳定性**：若存在一列 $\varepsilon \to 0^+$ 及固定状态 $Z_0, Z_1$ 使 $(X, \varepsilon Z_0) \prec (Y, \varepsilon Z_1)$，则 $X \prec Y$（排除一粒尘埃逆转整桶水的病理情形）。

**惊人定理（A1–A6 + 比较假设 $\implies$ 熵的存在与唯一构造）**：如果再加上**比较假设（CH）**——同一状态空间内任意两态 $X, Y$ 必有 $X \prec Y$ 或 $Y \prec X$——则仅凭 A1–A6 即可直接写出唯一的标准化熵函数！在状态空间内任取一对严格有序的参考态 $X_0 \prec\prec X_1$（定标 $S(X_0)=0,\, S(X_1)=1$），对任意态 $X$，熵由如下显式上确界公式给出：

$$\boxed{\;S(X) = \sup \left\{ \lambda \in \mathbb{R} : ((1-\lambda) X_0,\, \lambda X_1) \prec X \right\}\;}$$

（约定当 $\lambda \lt 0$ 或 $\lambda \gt 1$ 时，把带负系数的项移到 $\prec$ 的另一侧，例如 $\lambda \lt 0$ 时解释为 $((1-\lambda)X_0) \prec (X, (-\lambda)X_1)$）。这相当于用参考态 $X_0, X_1$ 的任意比例混合作为"熵天平"，去称量任意状态 $X$ 的绝热高度！

**第二层：简单系统的 3 条公理（S1–S3）——推导出比较假设与压强/温度**

- **S1 前向扇区凸性**：每个态 $X$ 的绝热可达集 $A_X = \{Y : X \prec Y\}$ 在坐标空间 $(U, V)$ 中是凸集；
- **S2 横截性**：对任意态 $X$，存在两个等价态 $X_0 \sim X_1$（同在绝热面上）且它们之间存在不可逆态位于其绝热面之上（保证绝热面不是退化点且处处有非零厚度，排除无热容的纯力学系统）；
- **S3 支撑面的光滑性（Lipschitz 连续性）**：$A_X$ 边界处的支撑超平面斜率（即广义压强 $P$）满足局部 Lipschitz 连续性。

仅靠 A1–A6 与 S1–S3，Lieb–Yngvason 严格证明了**单个简单系统内部必然满足比较假设 CH**，进而得到单系统的唯一可微凹熵 $S(U,V)$，并**事后定义**绝对温度为 $1/T \equiv (\partial S/\partial U)_V$！

**第三层：热接触与混合的 6 条公理（T1–T5 与 M）——统一不同物质的熵尺度**

- **T1–T5（热平衡公理）**：引入热接触复合态（第零定律的严格化），保证不同系统 $A, B$ 之间可通过热平衡比较温标，从而使复合空间 $\Gamma_A \times \Gamma_B$ 也满足比较假设 CH。由此把各自独立的乘法定标因子 $a_A, a_B$ 锁死为同一普适比例（物理上即统一使用同一个 Boltzmann 常数 $k_B$ 与开尔文温标）。
- **M（混合与化学反应公理，针对可变粒子数/多组分）**：确定不同物质混合态的熵常数基准，使熵在粒子数改变与化学反应中仍保持全局可加。

至此，传统热力学的整个逻辑金字塔被彻底翻转：

- **Clausius–Carnot**：温度 $T$、热量 $Q$、Carnot 热机 $\longrightarrow$ 熵 $S$；
- **Callen**：熵 $S$ 与极大值公设 $\longrightarrow$ 温度 $T$、凸性、稳定性与相平衡；
- **Lieb–Yngvason**：纯机械偏序 $X \prec Y$（15 条公理）$\longrightarrow$ 唯一可加凹熵 $S$ $\longrightarrow$ 温度 $T$ 与全部热力学。

## 小结

三种热力学重构路线的核心对比：

| 体系 | 原始核心概念 | 熵 $S$ 的地位 | 温度 $T$ 的地位 | 核心优势 |
| --- | --- | --- | --- | --- |
| Clausius–Carnot（第 1–4 章） | 热量、功、理想热机、第零定律 | 由 $\delta Q_{\text{rev}}/T$ 积分导出 | 由热平衡与 Carnot 效率先验引入 | 贴近实验历史与工程直觉 |
| Callen 公理化（本章第 3–5 节） | 平衡态广延量与熵极值四公设 | 原始公设 | 派生定义 $1/T = (\partial S/\partial U)_{V,N}$ | 结构极简，与微正则系综无缝对接，直通凸分析与稳定性 |
| Lieb–Yngvason（本章第 6 节） | 绝热可达性偏序 $X \prec Y$（15 条公理） | 由上确界公式严格证明存在且唯一 | 最后才由 $\partial S/\partial U$ 涌现 | 完全摆脱热机、热量与微积分预设，数学严密性登峰造极 |

本章确立的凸分析骨架是通往本书后续与下游多卷书的统一语言：

- **直通第 17 章（涨落理论）**：在平衡态附近把总熵二阶展开为 $\Delta S = \frac{1}{2}\,\delta X^T H_S\,\delta X$，Einstein 涨落公式 $P(\delta X) \propto \exp(\Delta S / k_B)$ 立刻表明，**热力学稳定性（$H_S \preceq 0$）恰恰是高斯涨落概率分布可归一化的充要条件**！
- **直通第 22–24 章（相变与临界现象）及[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)**：一级相变表现为自由能的 Legendre–Fenchel 凸包平直段（对应共轭势的一阶导数尖点），而二级相变临界点则对应严格凸性的边缘崩溃（$\det H_U \to 0$、$\kappa_T \to \infty$、关联长度发散）。
- **与[QFT 书](../../qft-sm/README.md)的深层同构**：在量子场论中，有效作用量 $\Gamma[\phi]$ 正是连通格林函数生成泛函 $W[J]$ 的 Legendre–Fenchel 变换；因此精确有效势 $V_{\text{eff}}(\phi)$ 在无限体积极限下必为凸函数，自发对称破缺时的双势阱同样会被凸包平直化（Maxwell 构造在场论中的翻版）。

## 自检问题

**1.** 依据 Callen 公设 I–III（特别注意严格单调性 $(\partial S/\partial U)_{V,N} \gt 0$），用严格的数学反证法证明：**对固定内部体积与粒子数约束的孤立系统，"在固定总内能 $U_0$ 下使总熵 $S$ 取极大"与"在固定总熵 $S_0$ 下使总内能 $U$ 取极小"互为充要条件**。进而分析：如果一个与晶格孤立的局域自旋子系统处于负绝对温度区间（$(\partial S/\partial U) \lt 0$），能量极值原理会如何改变？

<details markdown="1"><summary>点击显示答案</summary>

设系统内部无约束自由变量记为 $\xi$（如子系统 1 的内能或体积分配），总熵为 $S(U, \xi)$，反解出总内能为 $U(S, \xi)$。公设 III 保证在任意固定 $\xi$ 下，$\left(\frac{\partial S}{\partial U}\right)_\xi \gt 0$ 且 $\left(\frac{\partial U}{\partial S}\right)_\xi \gt 0$，即两者互相严格递增。

**(1) 熵极大 $\implies$ 内能极小**：设平衡态 $\xi^*$ 在固定总内能 $U_0$ 下使总熵达到极大值 $S_0 = S(U_0, \xi^*)$，即对一切允许的 $\xi$ 均有 $S(U_0, \xi) \le S_0$。假设反命题成立——存在某个 $\xi' \ne \xi^*$，在保持相同总熵 $S_0$ 时拥有更低的内能：

$$U' \equiv U(S_0, \xi') \lt U_0.$$

因为 $S(U, \xi')$ 是 $U$ 的严格单调递增函数，将内能从 $U'$ 提高到 $U_0$（同时保持 $\xi'$ 不变）必然使熵严格增大：

$$S(U_0, \xi') \gt S(U', \xi') = S_0 = S(U_0, \xi^*).$$

这与 $\xi^*$ 在固定 $U_0$ 下使熵取极大矛盾！因此对一切 $\xi$ 必有 $U(S_0, \xi) \ge U(S_0, \xi^*) = U_0$，即 $\xi^*$ 在固定总熵 $S_0$ 下使总内能取极小。

**(2) 内能极小 $\implies$ 熵极大**：对称地，设 $\xi^*$ 在固定总熵 $S_0$ 下使总内能达到极小值 $U_0 = U(S_0, \xi^*)$。假设存在 $\xi'$ 满足 $S' \equiv S(U_0, \xi') \gt S_0$。由 $U(S, \xi')$ 对 $S$ 严格单调递增，把熵从 $S'$ 降回 $S_0$（保持 $\xi'$ 不变）会严格降低内能：

$$U(S_0, \xi') \lt U(S', \xi') = U_0 = U(S_0, \xi^*),$$

与 $\xi^*$ 使内能取极小矛盾！因此对一切 $\xi$ 必有 $S(U_0, \xi) \le S_0$。两原理互为充要条件，证毕。

**(3) 负绝对温度区的翻转**：在能量有上界的局域自旋系统中，高能区出现布居数反转，$\left(\frac{\partial S}{\partial U}\right)_\xi = \frac{1}{T} \lt 0$，即 $S(U, \xi)$ 随 $U$ 严格单调**递减**。重复上述反证：若存在 $\xi'$ 使 $U(S_0, \xi') \gt U_0$，则把内能从 $U'$ 降回 $U_0$ 会使熵严格增大，导出矛盾。因此，在负温度区，**熵极大原理等价于固定总熵下的内能极大原理**（物理上，负温度态能量比 $T \to +\infty$ 更高，自发弛豫倾向于释放能量以增大熵，而在等熵约束下平衡对应最高内能）。

</details>

**2.** 考虑单组分简单系统的内能 $U(S, V, N)$。
(a) 利用一次齐次性 $U(\lambda S, \lambda V, \lambda N) = \lambda U(S,V,N)$，证明其 $3\times 3$ Hessian 矩阵 $\mathbf{H}^{(3)}$ 必然满足 $\mathbf{H}^{(3)} \mathbf{X} = \mathbf{0}$（其中 $\mathbf{X} = (S, V, N)^T$），从而存在恒为零的特征值；
(b) 转而使用单粒子密度 $u(s, v) \equiv U/N$（$s = S/N,\, v = V/N$），由 $u(s, v)$ 的 $2\times 2$ Hessian 矩阵正半定性，显式写出与 $C_V, \kappa_S, \kappa_T, C_P$ 的对应关系，并证明 $C_V \ge 0$、$\kappa_T \ge 0$ 与 $C_P \ge C_V$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 记广延变量向量 $\mathbf{X} = (X_1, X_2, X_3)^T = (S, V, N)^T$。一次齐次性 $U(\lambda \mathbf{X}) = \lambda U(\mathbf{X})$ 两端对 $X_i$ 求偏导，得每个一阶偏导 $P_i(\mathbf{X}) \equiv \partial U/\partial X_i$ 均为**零次齐次函数**：

$$P_i(\lambda \mathbf{X}) = P_i(\mathbf{X}), \qquad i = 1, 2, 3.$$

对上式两端关于 $\lambda$ 求导并令 $\lambda = 1$：

$$\sum_{j=1}^{3} \frac{\partial P_i}{\partial X_j} X_j = \sum_{j=1}^{3} \frac{\partial^2 U}{\partial X_i \partial X_j} X_j = 0 \implies \mathbf{H}^{(3)} \mathbf{X} = \mathbf{0}.$$

因 $\mathbf{X} \ne \mathbf{0}$，故 $\mathbf{X} = (S, V, N)^T$ 是 $\mathbf{H}^{(3)}$ 对应特征值 $0$ 的特征向量，且 $\det \mathbf{H}^{(3)} = 0$ 恒成立。这说明整体等比例扩大或缩小系统尺度的方向上不存在任何曲率（物理上等价于 Gibbs–Duhem 关系 $S\,\mathrm{d}T - V\,\mathrm{d}P + N\,\mathrm{d}\mu = 0$ 消去了一个自由度）；要检验真正的内禀稳定性，必须固定 $N$（或用密度函数）把这一平庸零模投影出去。

**(b)** 令 $u(s, v) \equiv U(s, v, 1)$，其微分式为 $\mathrm{d}u = T\,\mathrm{d}s - P\,\mathrm{d}v$。定义单粒子热容 $c_V = C_V/N = T(\partial s/\partial T)_v$、$c_P = C_P/N = T(\partial s/\partial T)_P$，以及压缩率 $\kappa_S = -\frac{1}{v}(\partial v/\partial P)_s$、$\kappa_T = -\frac{1}{v}(\partial v/\partial P)_T$。$u(s, v)$ 的 $2\times 2$ Hessian 为

$$H_u = \begin{pmatrix} u_{ss} & u_{sv} \\ u_{sv} & u_{vv} \end{pmatrix} = \begin{pmatrix} T/c_V & u_{sv} \\ u_{sv} & 1/(v\kappa_S) \end{pmatrix}.$$

由 $U(S,V,N)$ 联合凸性立刻继承 $u(s,v)$ 联合凸性，故 $H_u \succeq 0$：

1. $u_{ss} = \frac{T}{c_V} \ge 0$，因 $T \gt 0$，得 $c_V \ge 0 \implies C_V \ge 0$；
2. $u_{vv} = \frac{1}{v\kappa_S} \ge 0 \implies \kappa_S \ge 0$；
3. $\det H_u = u_{ss} u_{vv} - u_{sv}^2 \ge 0$。

由 $\mathrm{d}T = u_{ss}\,\mathrm{d}s + u_{sv}\,\mathrm{d}v$ 与 $-\mathrm{d}P = u_{sv}\,\mathrm{d}s + u_{vv}\,\mathrm{d}v$：

令 $\mathrm{d}T = 0$ 得 $\mathrm{d}s = -(u_{sv}/u_{ss})\,\mathrm{d}v$，代入 $-\mathrm{d}P$ 得

$$\frac{1}{v\kappa_T} = -\left(\frac{\partial P}{\partial v}\right)_T = u_{vv} - \frac{u_{sv}^2}{u_{ss}} = \frac{\det H_u}{u_{ss}} \ge 0 \implies \kappa_T \ge 0.$$

令 $\mathrm{d}P = 0$ 得 $\mathrm{d}v = -(u_{sv}/u_{vv})\,\mathrm{d}s$，代入 $\mathrm{d}T$ 得

$$\frac{T}{c_P} = \left(\frac{\partial T}{\partial s}\right)_P = u_{ss} - \frac{u_{sv}^2}{u_{vv}} = \frac{\det H_u}{u_{vv}} \ge 0.$$

同时因 $u_{sv}^2 / u_{vv} \ge 0$，有 $0 \le \frac{T}{c_P} \le u_{ss} = \frac{T}{c_V}$，立即推出 $c_P \ge c_V \ge 0$，即 $C_P \ge C_V \ge 0$。

</details>

**3.** 将 Callen 凸性与 Le Chatelier–Braun 原理推广至顺磁/磁介质系统（忽略体积变化，基本方程为 $\mathrm{d}U = T\,\mathrm{d}S + B\,\mathrm{d}M$，其中 $M$ 为总磁矩、$B$ 为外磁场）。定义定磁矩热容 $C_M \equiv T(\partial S/\partial T)_M$、定外场热容 $C_B \equiv T(\partial S/\partial T)_B$、绝热磁化率 $\chi_S \equiv (\partial M/\partial B)_S$ 与等温磁化率 $\chi_T \equiv (\partial M/\partial B)_T$。
(a) 由 $U(S, M)$ 的 Hessian 正半定性严格证明 $C_B \ge C_M \ge 0$ 与 $\chi_T \ge \chi_S \ge 0$，并证明 $\frac{C_B}{C_M} = \frac{\chi_T}{\chi_S}$；
(b) 导出绝热去磁温度变化率 $\left(\frac{\partial T}{\partial B}\right)_S$ 与 $(\partial M/\partial T)_B$ 的关系，并对服从 Curie 定律 $M = C B / T$（$C \gt 0$）的顺磁盐验证绝热撤去磁场必然降温。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由基本方程 $\mathrm{d}U = T\,\mathrm{d}S + B\,\mathrm{d}M$，有 $T = (\partial U/\partial S)_M$、$B = (\partial U/\partial M)_S$。构造 $U(S, M)$ 的 Hessian 矩阵：

$$H_U = \begin{pmatrix} U_{SS} & U_{SM} \\ U_{SM} & U_{MM} \end{pmatrix}, \qquad U_{SS} = \left(\frac{\partial T}{\partial S}\right)_M = \frac{T}{C_M}, \qquad U_{MM} = \left(\frac{\partial B}{\partial M}\right)_S = \frac{1}{\chi_S}.$$

由熵极大公设等价推出的内能联合凸性，$H_U \succeq 0$，立即给出对角条件 $U_{SS} \ge 0 \implies C_M \ge 0$（$T \gt 0$）以及 $U_{MM} \ge 0 \implies \chi_S \ge 0$，且 $\det H_U = U_{SS}U_{MM} - U_{SM}^2 \ge 0$。

写出强度量全微分：

$$\mathrm{d}T = U_{SS}\,\mathrm{d}S + U_{SM}\,\mathrm{d}M, \qquad \mathrm{d}B = U_{SM}\,\mathrm{d}S + U_{MM}\,\mathrm{d}M.$$

固定 $T$（$\mathrm{d}T = 0 \implies \mathrm{d}S = -\frac{U_{SM}}{U_{SS}}\mathrm{d}M$），代入 $\mathrm{d}B$：

$$\frac{1}{\chi_T} = \left(\frac{\partial B}{\partial M}\right)_T = U_{MM} - \frac{U_{SM}^2}{U_{SS}} = \frac{\det H_U}{U_{SS}} \ge 0.$$

因为 $\frac{U_{SM}^2}{U_{SS}} \ge 0$，故 $0 \le \frac{1}{\chi_T} \le \frac{1}{\chi_S}$，即 $\chi_T \ge \chi_S \ge 0$（物理上，等温磁化时磁化放热可散入热源，不致因升温而削弱磁化，因此比绝热磁化更容易磁化——正是 Le Chatelier–Braun 原理）。

固定 $B$（$\mathrm{d}B = 0 \implies \mathrm{d}M = -\frac{U_{SM}}{U_{MM}}\mathrm{d}S$），代入 $\mathrm{d}T$：

$$\frac{T}{C_B} = \left(\frac{\partial T}{\partial S}\right)_B = U_{SS} - \frac{U_{SM}^2}{U_{MM}} = \frac{\det H_U}{U_{MM}} \ge 0.$$

因 $\frac{U_{SM}^2}{U_{MM}} \ge 0$，故 $0 \le \frac{T}{C_B} \le \frac{T}{C_M}$，即 $C_B \ge C_M \ge 0$。

将行列式的两种表达式画等号：

$$\det H_U = \frac{U_{SS}}{\chi_T} = \frac{T}{C_M \chi_T}, \qquad \det H_U = \frac{T U_{MM}}{C_B} = \frac{T}{C_B \chi_S} \implies \frac{C_B}{C_M} = \frac{\chi_T}{\chi_S}.$$

**(b)** 引入磁 Gibbs 自由能 $G(T, B) = \inf_{S,M} \{ U - TS - BM \}$，其全微分为 $\mathrm{d}G = -S\,\mathrm{d}T - M\,\mathrm{d}B$，由混合二阶偏导对称性得 Maxwell 关系 $\left(\frac{\partial S}{\partial B}\right)_T = \left(\frac{\partial M}{\partial T}\right)_B$。对 $S(T, B)$ 应用偏导循环恒等式：

$$\left(\frac{\partial T}{\partial B}\right)_S = -\frac{(\partial S/\partial B)_T}{(\partial S/\partial T)_B} = -\frac{T}{C_B}\left(\frac{\partial M}{\partial T}\right)_B.$$

对 Curie 顺磁盐 $M = C B / T$，有 $\left(\frac{\partial M}{\partial T}\right)_B = -\frac{C B}{T^2} \lt 0$（$B \gt 0$），代入上式得

$$\left(\frac{\partial T}{\partial B}\right)_S = +\frac{C B}{T C_B} \gt 0.$$

因此当绝热地降低磁场（$\Delta B \lt 0$）时，$\Delta T \lt 0$，系统温度必然下降。微观上，降低磁场使自旋趋向无序（磁熵上升），为保持总熵守恒，晶格热运动熵必须减少，从而实现毫开尔文温区的制冷。

</details>

**4.** 考察低温下（$T \lt T_c$）经典的 Landau 双势阱自由能密度 $f(m) = -\frac{1}{2}a m^2 + \frac{1}{4}b m^4$（其中 $a, b \gt 0$，$m$ 为序参量密度，令 $m_0 \equiv \sqrt{a/b}$）。
(a) 定义 Legendre–Fenchel 变换 $g(h) \equiv \inf_{m \in \mathbb{R}} \{ f(m) - h m \}$。求 $g(h)$ 在 $h \to 0^\pm$ 处的渐近展开至 $O(h^2)$，证明 $g(h)$ 在 $h = 0$ 处存在不可微尖点，并求出左右导数跳变 $g'(0^-) - g'(0^+)$；
(b) 严格计算二次 Legendre–Fenchel 变换（凸包）$f^{**}(m) \equiv \sup_{h \in \mathbb{R}} \{ h m + g(h) \}$，证明：当 $\lvert m \rvert \le m_0$ 时 $f^{**}(m) = -\frac{a^2}{4b}$ 为常数；当 $\lvert m \rvert \gt m_0$ 时 $f^{**}(m) = f(m)$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 将 $f(m)$ 配方改写为

$$f(m) = \frac{b}{4}(m^2 - m_0^2)^2 - \frac{a^2}{4b}, \qquad m_0 = \sqrt{\frac{a}{b}}.$$

在 $h = 0$ 时，$f(m)$ 在 $m = \pm m_0$ 处取到两个简并的全局极小值，故 $g(0) = -\frac{a^2}{4b}$。

当 $h \gt 0$ 极小时，$-h m$ 项压低正 $m$ 侧的势阱，全局极小值点位于 $+m_0$ 附近，记为 $m_+(h) = m_0 + \delta m$。由驻点条件 $f'(m_+) = h$，展开至一阶：

$$f'(m_0) + f''(m_0)\,\delta m + O(\delta m^2) = h.$$

因 $f'(m_0) = 0$ 且 $f''(m_0) = -a + 3 b m_0^2 = 2a$，故 $\delta m = \frac{h}{2a} + O(h^2)$。代入 $g(h) = f(m_+) - h m_+$：

$$g(h) = \left[-\frac{a^2}{4b} + \frac{1}{2}(2a)(\delta m)^2 + O(h^3)\right] - h\left(m_0 + \delta m + O(h^2)\right) = -\frac{a^2}{4b} - m_0 h - \frac{h^2}{4a} + O(h^3) \quad (h \to 0^+).$$

由于 $f(-m) = f(m)$ 是偶函数，$g(-h) = \inf_m \{ f(m) + h m \} = \inf_{m'} \{ f(m') - h m' \} = g(h)$ 也是偶函数。因此对 $h \to 0^-$ 只需将 $h$ 换作 $-h$：

$$g(h) = -\frac{a^2}{4b} + m_0 h - \frac{h^2}{4a} + O(h^3) \quad (h \to 0^-).$$

由此立得左右导数：

$$g'(0^+) = -m_0, \qquad g'(0^-) = +m_0 \implies g'(0^-) - g'(0^+) = 2 m_0 = 2\sqrt{\frac{a}{b}}.$$

$g(h)$ 是连续凹函数，但在 $h = 0$ 处存在折角尖点，对应外场过零时序参量 $m = -g'(h)$ 发生幅度为 $2m_0$ 的一阶相变跳变。

**(b)** 分两种情形严格求 $f^{**}(m) = \sup_{h \in \mathbb{R}} \{ h m + g(h) \}$：

**情形 1（$\lvert m \rvert \le m_0$）**：由 $g(h)$ 的下确界定义，对任意 $h \in \mathbb{R}$ 分别取试探点 $m' = +m_0$ 与 $m' = -m_0$，得

$$g(h) \le f(\pm m_0) \mp h m_0 = -\frac{a^2}{4b} \mp h m_0 \implies g(h) \le -\frac{a^2}{4b} - \lvert h \rvert m_0.$$

于是对任意 $h \in \mathbb{R}$：

$$h m + g(h) \le \lvert h \rvert \lvert m \rvert - \frac{a^2}{4b} - \lvert h \rvert m_0 = -\frac{a^2}{4b} - \lvert h \rvert (m_0 - \lvert m \rvert) \le -\frac{a^2}{4b}.$$

另一方面，取 $h = 0$ 恰好达到上界：$0 \cdot m + g(0) = -\frac{a^2}{4b}$。因此对一切 $\lvert m \rvert \le m_0$ 恒有

$$f^{**}(m) = -\frac{a^2}{4b}.$$

**情形 2（$\lvert m^* \rvert \gt m_0$）**：先证上界：由定义 $g(h) \le f(m^*) - h m^*$ 对一切 $h$ 成立，移项得 $h m^* + g(h) \le f(m^*)$，取上确界立得 $f^{**}(m^*) \le f(m^*)$。

再证下界：选特定外场 $h^* \equiv f'(m^*) = b (m^*)^3 - a m^* = b m^*((m^*)^2 - m_0^2)$。对任意 $m \in \mathbb{R}$ 计算差值：

$$\begin{aligned}
[f(m) - h^* m] - [f(m^*) - h^* m^*] &= \frac{b}{4}\left[ m^4 - (m^*)^4 - 2 m_0^2(m^2 - (m^*)^2) - 4 m^*((m^*)^2 - m_0^2)(m - m^*) \right] \\
&= \frac{b}{4}(m - m^*)^2 \left[ (m + m^*)^2 + 2\left((m^*)^2 - m_0^2\right) \right].
\end{aligned}$$

因 $\lvert m^* \rvert \gt m_0$，括号内两项均非负且第二项严格为正，故右端对所有 $m \in \mathbb{R}$ 非负！这说明 $m \mapsto f(m) - h^* m$ 的全局极小值恰好就在 $m = m^*$ 处达到，即 $g(h^*) = f(m^*) - h^* m^*$。从而

$$f^{**}(m^*) \ge h^* m^* + g(h^*) = f(m^*).$$

结合上下界得 $f^{**}(m^*) = f(m^*)$。综上，$f^{**}(m)$ 恰好用连接 $(-m_0, -a^2/(4b))$ 与 $(+m_0, -a^2/(4b))$ 的水平公切线抹平了双势阱中间的非凸峰，完整实现了凸包构造。

</details>

**5.** 用单原子理想气体检验 Lieb–Yngvason 的熵构造公式 $S_{\text{LY}}(X) = \sup \{ \lambda : ((1-\lambda)X_0, \lambda X_1) \prec X \}$。已知固定粒子数 $N$ 时，理想气体满足 $u \equiv U/N = \frac{3}{2}k_B T$、$Pv = k_B T$（$v \equiv V/N$），单个气体的绝热可达关系由组合量 $\phi(X) \equiv u^{3/2} v$ 控制：$X \prec Y \iff \phi(X) \le \phi(Y)$。
(a) 考虑两份按比例 $1-\lambda$ 与 $\lambda$（$0 \lt \lambda \lt 1$）划分的理想气体，初态分别为 $X_0 = (u_0, v_0)$ 与 $X_1 = (u_1, v_1)$（设 $\phi_0 \lt \phi_1$）。通过"先各自可逆绝热调容至同一比体积 $v_0$，再用可逆热机在两者间传热做功直至同温 $T_f$"的纯绝热复合过程，证明两份气体的可逆绝热合并态满足 $\phi_f = \phi_0^{1-\lambda}\phi_1^\lambda$；
(b) 将此结果代入 Lieb–Yngvason 上确界公式，显式求出 $S_{\text{LY}}(X)$，并解释为什么单调函数 $\phi(X)$ 本身不能作为熵，而惟有其对数（乘以 $N$ 后）才同时满足单调性、可加性与广延性。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 复合初态由子系统 $A$（粒子数 $N_A = (1-\lambda)N$，初始比内能 $u_0$、比体积 $v_0$）与子系统 $B$（粒子数 $N_B = \lambda N$，初始比内能 $u_1$、比体积 $v_1$）组成。设计如下两步**总过程完全绝热且可逆**的变换：

**第一步（各自可逆绝热调容）**：保持 $A$ 不动，对 $B$ 做可逆绝热压缩/膨胀使其比体积从 $v_1$ 变为 $v_0$。因绝热可逆线满足 $u^{3/2} v = \text{const}$（即 $T^{3/2} v = \text{const}$），$B$ 的温度变为 $\tilde{T}_1 = T_1 (v_1/v_0)^{2/3}$。

**第二步（两子系统间可逆传热至同温）**：保持 $A, B$ 体积均固定在比体积 $v_0$，在 $A$ 与 $B$ 之间接入一台理想可逆热机（对外仅升降机械重物，与外界零传热）。每一步无穷小循环中，若 $B$ 放出热量 $\delta Q_B = -N_B c_v\,\mathrm{d}T_B$、$A$ 吸收热量 $\delta Q_A = N_A c_v\,\mathrm{d}T_A$（单原子理想气体 $c_v = \frac{3}{2}k_B$ 为常数），可逆热机满足 $\frac{\delta Q_A}{T_A} + \frac{\delta Q_B}{T_B} = 0$，即

$$(1-\lambda)\frac{\mathrm{d}T_A}{T_A} + \lambda \frac{\mathrm{d}T_B}{T_B} = 0 \implies \mathrm{d}\!\left[ (1-\lambda)\ln T_A + \lambda \ln T_B \right] = 0.$$

从初态 $(T_0, \tilde{T}_1)$ 积分至最终共同温度 $(T_f, T_f)$：

$$(1-\lambda)\ln T_0 + \lambda \ln \tilde{T}_1 = \ln T_f \implies T_f = T_0^{1-\lambda} \tilde{T}_1^{\lambda}.$$

此刻 $A, B$ 同温 $T_f$ 且同比体积 $v_0$，撤去隔板无损合并为单份气体 $X_f = (u_f, v_0)$（由公理 A5 为绝热等价 $\sim$）。计算合并态的 $\phi_f$（利用 $u \propto T$）：

$$\phi_f = u_f^{3/2} v_0 = \left(\frac{3}{2}k_B\right)^{3/2} T_f^{3/2} v_0 = \left(\frac{3}{2}k_B\right)^{3/2} T_0^{\frac{3}{2}(1-\lambda)} \left[ T_1 \left(\frac{v_1}{v_0}\right)^{2/3} \right]^{\frac{3}{2}\lambda} v_0 = \left(u_0^{3/2} v_0\right)^{1-\lambda} \left(u_1^{3/2} v_1\right)^{\lambda} = \phi_0^{1-\lambda} \phi_1^{\lambda}.$$

因为上述全过程严格可逆，故 $((1-\lambda)X_0, \lambda X_1) \sim X_f$。

**(b)** 由传递性（A2）与单系统可达判据，对任意状态 $X = (u, v)$：

$$((1-\lambda)X_0, \lambda X_1) \prec X \iff X_f \prec X \iff \phi_0^{1-\lambda} \phi_1^{\lambda} \le \phi(X).$$

对不等式两端取自然对数，注意到 $\phi_1 \gt \phi_0 \implies \ln(\phi_1/\phi_0) \gt 0$：

$$(1-\lambda)\ln \phi_0 + \lambda \ln \phi_1 \le \ln \phi(X) \iff \lambda \le \frac{\ln \phi(X) - \ln \phi_0}{\ln \phi_1 - \ln \phi_0}.$$

取上确界立得 Lieb–Yngvason 标准化单粒子熵：

$$s_{\text{LY}}(X) = \sup\left\{\lambda : ((1-\lambda)X_0, \lambda X_1) \prec X\right\} = \frac{\ln \phi(X) - \ln \phi_0}{\ln \phi_1 - \ln \phi_0} = A \ln\!\left(u^{3/2} v\right) + B.$$

再由广延性乘以粒子数 $N$，并选取普适尺度常数 $A = k_B$（使 $1/T = (\partial S/\partial U)_{V,N} = \frac{3}{2} N k_B / U$ 与理想气体温标一致），便精确还原理想气体熵公式：

$$S(U, V, N) = N k_B \ln\!\left[\left(\frac{U}{N}\right)^{3/2}\left(\frac{V}{N}\right)\right] + N s_0.$$

**为何 $\phi$ 本身不能当熵**：在单个系统内，$\phi = u^{3/2}v$ 确实是单调的；但在复合系统中，可逆绝热合并服从**加权几何平均** $\phi_f = \phi_0^{1-\lambda}\phi_1^\lambda$，而可加性与广延性要求熵函数满足**加权算术平均** $s(\phi_f) = (1-\lambda)s(\phi_0) + \lambda s(\phi_1)$。在连续函数中，将几何平均映成算术平均的惟一函数族正是仿射对数 $s(\phi) = A \ln \phi + B$。这就是为何熵里必然出现对数——甚至不用数微观态数，仅凭宏观绝热组合律就能逼出对数函数！

</details>

## 参考

- H. B. Callen, *Thermodynamics and an Introduction to Thermostatistics* (2nd ed., Wiley, 1985), Ch. 1–2（四条公设与平衡条件）、Ch. 5（Legendre 变换）、Ch. 8–9（凹性、稳定性、Le Chatelier–Braun 原理与一阶相变）.
- E. H. Lieb & J. Yngvason, "The Physics and Mathematics of the Second Law of Thermodynamics," *Physics Reports* **310** (1999), 1–96（arXiv:cond-mat/9708200）；简明可读导览见二人同期发表的 *Physics Today* **53** (2000), 32–37.
- A. S. Wightman, "Convexity and the Notion of Equilibrium State in Thermodynamics and Statistical Mechanics," 引言于 R. B. Israel, *Convexity in the Theory of Lattice Gases* (Princeton University Press, 1979)（凸分析与 Legendre–Fenchel 对偶在热力学中的严格论述）.
- 本仓库上游笔记：[第 3 章 第二定律与熵](03-second-law-entropy.md)、[第 4 章 热力学势与 Maxwell 关系](04-thermodynamic-potentials-maxwell.md)、[第 7 章 微正则系综](07-microcanonical-ensemble.md)、[理论力学书第 9 章 Hamilton 方程与 Legendre 变换](../../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md).
