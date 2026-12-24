# 热平衡与温度：宏观态、第零定律与状态方程

> **路线图位置**：第 1 部分（现象热力学）· 第 1 章
> **前置知识**：微积分（偏导数、全微分）、普物热学
> **学习目标**：理解宏观唯象热力学如何用极少数状态变量刻画 $10^{23}$ 自由度系统；从热力学第零定律的等价关系导出经验温度与状态方程的存在性；严格区分广延量/强度量、态函数/过程量以及准静态/可逆过程；掌握理想气体与 van der Waals 状态方程，显式计算临界点并导出对应态定律。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**现象热力学之所以能用极少数宏观变量（$P, V, T, N$）绕开 $10^{23}$ 个微观自由度，根本在于平衡态抹去了微观细节：热力学第零定律通过热平衡的传递性保证标量温度的存在，状态方程将平衡态约束在低维曲面上，而包含排斥与吸引的 van der Waals 方程则进一步揭示了气液临界点与脱离物质细节的对应态定律。**

## 2. 现象热力学的定位与宏观状态描述

一摩尔气体包含 $N_A \approx 6.022 \times 10^{23}$ 个分子，若从经典力学出发需要追踪约 $6 N_A \sim 10^{24}$ 个相空间坐标，既不可能计算，也无从测量。现象热力学采取完全相反的视角：**放弃追踪微观轨迹，只关心宏观系统在达到平衡后少数可直接测量的、不随时间变化的宏观可观测量**。对单组分简单流体（无外电磁场与化学反应），平衡态只需压强 $P$、体积 $V$、温度 $T$ 与粒子数 $N$ 中任意三个独立变量即可完全确定；若考虑磁性介质或弹性棒，只需将机械功共轭对 $(P, V)$ 替换为磁场与磁化强度 $(H, M)$ 或拉力与长度 $(f, L)$。

现象热力学的力量在于“普适且不依赖微观模型”，代价则是无法从第一性原理计算状态方程或热容，必须依赖实验输入或第二部分的统计力学推导。先厘清两对核心概念：

### 2.1 广延量与强度量

设想将两个完全相同的平衡子系统合并（或将系统按比例 $\lambda \gt 0$ 缩放，即同时令 $V \to \lambda V$、$N \to \lambda N$ 而不改变局部物理状态），宏观物理量按其标度行为分为两类：

- **广延量（extensive quantity）**：与系统尺度成正比，具有可加性，即 $X(\lambda\text{系统}) = \lambda X$。典型例子包括体积 $V$、粒子数 $N$、内能 $U$、熵 $S$ 与总磁矩 $M$。
- **强度量（intensive quantity）**：与系统尺度无关，处处取局部值，即 $Y(\lambda\text{系统}) = Y$。典型例子包括压强 $P$、温度 $T$、化学势 $\mu$；此外，任意两个广延量之比均为强度量，例如数密度 $n \equiv N/V$、单粒子体积（比容）$v \equiv V/N$。

广延性的隐含物理前提是**微观相互作用为短程力**，使得两个子系统合并时界面能（$\propto V^{2/3}$）在热力学极限（$N \to \infty$、$V \to \infty$ 且 $n = N/V$ 保持有限）下相对体能量（$\propto V$）可忽略不计。对于引力主导的自引力天体等长程相互作用系统，能量不再满足可加性，标准广延热力学需要修正。

### 2.2 态函数与过程量

平衡态的全体构成一个低维的**热力学状态空间**（例如对固定 $N$ 的简单流体，$(P, V)$ 平面上的每一点代表一个平衡态）。定义在该空间上的物理量分为两类：

| 类别 | 定义与路径依赖性 | 微分记号与闭合积分 | 典型物理量 |
| :--- | :--- | :--- | :--- |
| 态函数（state function） | 仅由当前平衡态唯一决定，与达到该态的历史路径无关 | 全微分 $\mathrm{d}f$，沿任意闭合路径 $\oint \mathrm{d}f = 0$ | $P, V, T, U, S$ |
| 过程量（process quantity） | 刻画系统沿状态空间某条路径演化时的能量交换，依赖路径 | 非全微分 $\delta g$，闭合路径积分 $\oint \delta g$ 一般非零 | 功 $\delta W$、热量 $\delta Q$ |

从微积分角度看，给定二元微分形式 $\omega = M(x, y)\,\mathrm{d}x + N(x, y)\,\mathrm{d}y$，它是某个态函数 $f(x, y)$ 的全微分 $\mathrm{d}f = (\partial f/\partial x)_y\,\mathrm{d}x + (\partial f/\partial y)_x\,\mathrm{d}y$ 的局部充要条件（单连通区域上）是 **Euler 互易条件**（混合二阶偏导相等）：

$$\left(\frac{\partial M}{\partial y}\right)_x = \left(\frac{\partial N}{\partial x}\right)_y$$

热力学中大量非显而易见的恒等式（如第 4 章的 Maxwell 关系）本质上都是对态函数施加这一条件的结果。此外，对任意三个互为状态方程约束的变量 $(x, y, z)$（满足 $F(x, y, z) = 0$），将 $\mathrm{d}z = (\partial z/\partial x)_y\,\mathrm{d}x + (\partial z/\partial y)_x\,\mathrm{d}y$ 限制在 $\mathrm{d}z = 0$ 上，立即得到极其常用的**循环恒等式（triple product rule）**：

$$\left(\frac{\partial x}{\partial y}\right)_z \left(\frac{\partial y}{\partial z}\right)_x \left(\frac{\partial z}{\partial x}\right)_y = -1$$

需要特别注意热力学偏导数的下标：$(\partial x/\partial y)_z$ 中保持不变的变量 $z$ 必须显式标出，否则含义含混不清。

## 3. 热平衡与热力学第零定律

### 3.1 平衡态、壁的分类与热接触

为了用操作性语言定义“热平衡”，先理想化两类器壁：

- **绝热壁（adiabatic wall）**：完全阻断热交换，仅允许通过移动活塞等机械方式改变外界约束；被刚性、不可渗透的绝热壁包围的系统称为**孤立系统**。
- **透热壁（diathermal wall）**：允许两系统在体积和粒子数均固定的情况下自发交换热能，这种耦合称为**热接触**。

实验表明，任意孤立系统在固定外部约束下经过足够长的弛豫时间后，必然趋向一个宏观性质不再随时间演化的**热力学平衡态**。必须将平衡态与**非平衡定态（non-equilibrium steady state）**区分开来：例如一根两端分别接触高温与低温热源的金属棒，虽然各点温度不随时间变化，但棒内存在持续的宏观热流；真正的平衡态既无时间演化，也无任何宏观的物质、能量或动量流。

将两个原本各自平衡的系统 $A$ 与 $B$ 通过透热壁接触：若二者的宏观状态均不发生任何变化，则称 $A$ 与 $B$ 处于**热平衡**，记为 $A \sim B$。

### 3.2 热力学第零定律与经验温度的存在性

经验事实给出了**热力学第零定律**：

> 若系统 $A$ 与系统 $C$ 处于热平衡（$A \sim C$），且系统 $B$ 与系统 $C$ 处于热平衡（$B \sim C$），则 $A$ 与 $B$ 必处于热平衡（$A \sim B$）。

看似平淡的陈述在数学上极其深刻：连同显而易见的自反性（$A \sim A$）与对称性（$A \sim B \iff B \sim A$），第零定律宣告热平衡关系 $\sim$ 是所有平衡态集合上的一个**等价关系**。任何等价关系都将集合划分为互不相交的等价类；在热力学中，每个等价类就是一条**等温面（isotherm）**，而给每个等价类赋予一个实数标签，便诞生了**经验温度（empirical temperature）$\theta$**。

这一存在性可以严格推导出来。为简化记号，考虑三个固定粒子数的简单流体 $A, B, C$，各自的状态由独立的力学坐标对 $(P_A, V_A)$、$(P_B, V_B)$、$(P_C, V_C)$ 描述。两系统处于热平衡构成它们状态变量间的一个标量约束：

$$A \sim C \iff F_{AC}(P_A, V_A; P_C, V_C) = 0, \qquad B \sim C \iff F_{BC}(P_B, V_B; P_C, V_C) = 0$$

假设局部可对 $P_C$ 求解，将两式改写为

$$P_C = f_{AC}(P_A, V_A; V_C), \qquad P_C = f_{BC}(P_B, V_B; V_C)$$

于是 $A \sim C$ 且 $B \sim C$ 蕴含等式

$$f_{AC}(P_A, V_A; V_C) = f_{BC}(P_B, V_B; V_C)$$

根据第零定律，该条件必须等价于 $A \sim B$ 的约束 $F_{AB}(P_A, V_A; P_B, V_B) = 0$——其中**完全不出现参考系统 $C$ 的变量 $V_C$**！因此，$V_C$ 在 $f_{AC}$ 与 $f_{BC}$ 中的依赖方式必然可以通过某个公共函数（例如公共因子或外部单调复合）完全消去，从而存在仅依赖于各自系统状态的标量函数 $\theta_A, \theta_B$ 使得

$$\theta_A(P_A, V_A) = \theta_B(P_B, V_B)$$

同理将 $C$ 纳入对称地位，每个处于热平衡的系统都共享同一个标量值 $\theta$：

$$\boxed{\theta_A(P_A, V_A) = \theta_B(P_B, V_B) = \theta_C(P_C, V_C) \equiv \theta}$$

由此一次收获两个核心结论：

1. **状态方程的存在性**：对任意平衡系统，宏观变量 $P, V$ 与经验温度 $\theta$ 之间必然存在确定函数关系 $f(P, V, \theta) = 0$（对可变粒子数则为 $f(P, V, T, N) = 0$），在 $(P, V)$ 平面上固定 $\theta$ 便勾勒出等温线。
2. **经验温标的规范自由度**：若 $\theta$ 满足第零定律，则任意严格单调函数 $\tilde{\theta} = g(\theta)$ 同样标记了完全相同的等价类。第零定律本身无法固定温度的标度，只能断言标量温度的存在；消除这种任意性需要借助具体测温物质（下一节的理想气体温标），最终则由第二定律给出不依赖任何物质的热力学绝对温标（第 3 章）以及微观定义 $\beta \equiv 1/(k_B T) = (\partial \ln \Gamma / \partial E)$（第 7 章）。

## 4. 准静态过程与可逆过程的精细区分

平衡态是状态空间中的孤立点，但热力学必须描述系统从一个平衡态过渡到另一个平衡态的**热力学过程**。在讨论功和热之前，必须把两个极易混淆的概念彻底厘清。

### 4.1 准静态过程（Quasistatic Process）

任何宏观系统受扰动后恢复平衡都需要一个特征**内部弛豫时间** $\tau_{\text{rel}}$（例如气体中声波穿越容器的时间 $L/c_s$ 或热扩散时间 $L^2/D_{\text{th}}$）。若外界控制参数（如活塞位置、外磁场）的变化时间尺度 $\tau_{\text{ext}}$ 满足

$$\tau_{\text{ext}} \gg \tau_{\text{rel}}$$

则系统在演化的每一瞬间都无限接近内部平衡态，整个过程可以近似为由一连串平衡态组成的连续轨迹，称为**准静态过程**。

准静态过程的直接数学好处是：系统的压强 $P$、温度 $T$ 等状态变量在过程的每一步都是良定义的，过程可以在 $(P, V)$ 图上画成一条连续实线；特别是当活塞无摩擦移动时，外界对流体做的元功可精确写为 $\delta W_{\text{on}} = -P\,\mathrm{d}V$（或系统对外做功 $\delta W_{\text{by}} = P\,\mathrm{d}V$）。与之相对，**非准静态过程**（如撤去隔板让气体自由膨胀到真空中）在中间阶段内部密度和压强极不均匀，系统根本不在平衡态流形上，无法用状态图上的实线表示。

### 4.2 可逆过程（Reversible Process）

如果一个过程不仅能使**系统**沿原路径精确逆行回到初态，而且能使**环境（热源、功源乃至整个宇宙）**也同时完全恢复到初始状态，不留下任何净的功热转化或状态残留，则称该过程为**可逆过程**。

核心判据是：**可逆过程必然是准静态的，但准静态过程未必可逆**。两者的精确关系为：

$$\text{可逆过程} \iff \text{准静态过程} + \text{无耗散（无摩擦、无有限温差传热、无滞后等）}$$

下面三个反例足以说明“无限慢”并不自动保证“可逆”：

1. **带干摩擦的缓慢活塞移动**：活塞以极低速率 $u \to 0$ 移动（满足 $\tau_{\text{ext}} \gg \tau_{\text{rel}}$），气缸内气体始终处于均匀平衡态，因此过程是准静态的。然而干摩擦力 $f$ 的大小不随 $u \to 0$ 消失，且方向永远阻碍运动：压缩与膨胀两个方向上摩擦力均把机械功不可逆地转化为热量 $f\lvert\mathrm{d}x\rvert \gt 0$ 排入环境，反转过程无法将该热量回收为机械功。相反，若是粘滞阻力 $f_{\text{visc}} = \gamma u$，单程耗散功 $\propto \gamma (\Delta x)^2/\tau_{\text{ext}}$ 在 $\tau_{\text{ext}} \to \infty$ 时趋于零，故粘滞流体在准静态极限下可以逼近可逆。
2. **通过极弱导热棒的有限温差传热**：将处于不同温度 $T_1 \gt T_2$ 的两热源用热导率极小的细杆相连，传热极其缓慢，两热源内部各自维持准静态平衡；但只要 $T_1 - T_2$ 有限，热量只能自发从高温流向低温而绝不会自行倒流，过程严格不可逆。
3. **铁磁体的缓慢磁滞回线**：即使外磁场 $H$ 变化无限缓慢，磁畴壁越过势垒时的瞬时不可逆跳跃（Barkhausen 效应）仍导致闭合回线面积 $\oint H\,\mathrm{d}M \neq 0$，能量以热的形式耗散。

因此，在书写现象热力学方程时，需时刻留意：准静态保证状态方程沿路径成立，而可逆则额外排除了所有耗散机制。

## 5. 状态方程：理想气体与 van der Waals 气体

### 5.1 理想气体状态方程与理想气体温标

实验发现，一切真实气体在稀薄极限（数密度 $n = N/V \to 0$，分子平均间距 $n^{-1/3}$ 远大于相互作用力程）下都趋近于同一普适状态方程——**理想气体状态方程**：

$$\boxed{P V = N k_B T}$$

其中 $k_B = 1.380649 \times 10^{-23}\,\mathrm{J\cdot K^{-1}}$ 是 Boltzmann 常数（2019 年 SI 单位制改版后定义为精确常数），$N$ 为粒子数。若用摩尔数 $\nu = N/N_A$ 与普适气体常数 $R \equiv N_A k_B \approx 8.3145\,\mathrm{J\cdot mol^{-1}\cdot K^{-1}}$ 书写，则得化学中常见的 $PV = \nu R T$；本书为了与微观统计力学无缝衔接，统一采用含 $N$ 与 $k_B$ 的写法。

理想气体在稀薄极限下的普适性直接催生了**理想气体温标**。使用定容气体温度计，先在参考态（历史上取水的三相点 $T_{\text{tp}} = 273.16\,\mathrm{K}$）测得压强 $P_{\text{tp}}$，再置于待测系统热平衡后测得压强 $P$；不断减少气体充装量并取稀薄极限，定义

$$T \equiv T_{\text{tp}} \lim_{P_{\text{tp}} \to 0} \frac{P}{P_{\text{tp}}}$$

实验证实，在 $P_{\text{tp}} \to 0$ 极限下，氦、氢、氮、氩等不同气体给出的读数收敛到完全相同的温度值 $T$，从而消除了第零定律中任意单调变换 $g(\theta)$ 的模糊性。第 3 章将证明，这一理想气体温标与不依赖任何工质的 Carnot 热力学绝对温标精确一致。

借助状态方程，我们可以定义刻画流体力学与热学响应的两个基本强度导数——**等温压缩率** $\kappa_T$ 与**等压热膨胀系数** $\alpha_P$：

$$\kappa_T \equiv -\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_{T, N}, \qquad \alpha_P \equiv \frac{1}{V}\left(\frac{\partial V}{\partial T}\right)_{P, N}$$

对理想气体，$V = N k_B T / P$，立即可得 $\kappa_T = 1/P$、$\alpha_P = 1/T$。利用第 2.2 节的循环恒等式，还能把不易直接测量的定容压强温度系数表达为二者之比：

$$\left(\frac{\partial P}{\partial T}\right)_{V, N} = -\frac{(\partial V/\partial T)_{P, N}}{(\partial V/\partial P)_{T, N}} = \frac{\alpha_P}{\kappa_T}$$

### 5.2 van der Waals 状态方程：排斥与吸引的极简模型

理想气体模型忽略了分子自身体积和分子间相互作用，因此等温线 $P = N k_B T / V$ 永远光滑单调，**绝对不可能描述气液相变**。真实中性分子间相互作用（例如 Lennard-Jones 势）兼具两个基本特征：极短距离的强排斥（电子云重叠与 Pauli 排斥）和中远距离的弱吸引（感生偶极色散力）。

1873 年，van der Waals 在理想气体方程上引入两个具有明确物理意义的唯象参数 $a \gt 0$ 与 $b \gt 0$：

1. **排斥体积修正（参数 $b$）**：将分子近似为直径 $d$（自身体积 $v_0 = \frac{1}{6}\pi d^3$）的硬球。两球心最近距离为 $d$，故每个分子周围有一个半径为 $d$、体积为 $\frac{4}{3}\pi d^3 = 8 v_0$ 的球形排斥区；为避免每对分子重复计数，平摊到每个分子的排斥体积为 $b = 4 v_0$。于是分子实际可自由探索的体积由 $V$ 缩减为 $V - Nb$（物理上要求 $V \gt Nb$）。
2. **平均场吸引压强修正（参数 $a$）**：流体内部的分子四周受力对称，合力平均为零；但临近器壁的分子只受到来自容器内部流体的向内净吸引力。该平均向内力正比于内部数密度 $n = N/V$，而处于壁层内受到拉力的分子数密度同样正比于 $n = N/V$。因此，器壁实际测得的宏观压强 $P$ 比内部热动压强 $P_{\text{kin}} = N k_B T/(V - Nb)$ 减小一个正比于 $n^2$ 的项：$\Delta P = a(N/V)^2$。

将两项修正合并，得到著名的 **van der Waals 状态方程**：

$$\boxed{\left(P + a \frac{N^2}{V^2}\right)(V - N b) = N k_B T}$$

引入单粒子体积（比容）$v \equiv V/N$，方程可写成纯粹的强度形式，直观展示其满足广延/强度标度不变性：

$$P = \frac{k_B T}{v - b} - \frac{a}{v^2}$$

在低密度极限（$b/v \ll 1$）下将方程按 $1/v$ 展开（virial 展开），得

$$\frac{P v}{k_B T} = \frac{1}{1 - b/v} - \frac{a}{k_B T v} = 1 + \left(b - \frac{a}{k_B T}\right)\frac{1}{v} + \frac{b^2}{v^2} + \mathcal{O}\!\left(\frac{b^3}{v^3}\right)$$

由此直接读出第二 virial 系数 $B_2(T) = b - a/(k_B T)$：当温度高于 **Boyle 温度** $T_B \equiv a/(k_B b)$ 时，$B_2 \gt 0$，短程排斥主导，气体比理想气体更难压缩；当 $T \lt T_B$ 时，$B_2 \lt 0$，长程吸引主导，压缩因子 $Pv/(k_B T) \lt 1$。第 22 章将从正则配分函数与 Mayer 集团展开给出 $a, b$ 与分子间势能 $u(r)$ 的微观对应关系。

## 6. 临界点、力学不稳定性与对应态定律

### 6.1 等温线形态与临界点条件

考察 van der Waals 方程在 $(v, P)$ 平面上的等温线族：

- 当温度较高时，$P(v)$ 随 $v$ 严格单调递减，表现接近理想气体（对应**超临界流体**，气液两相不可区分）。
- 当温度低于某一特征临界温度 $T_c$ 时，等温线出现一个局部极小值与一个局部极大值，形成所谓的 **van der Waals 回环（S 形曲线）**。在极小值与极大值之间的区段上，$(\partial P/\partial v)_T \gt 0$，即等温压缩率 $\kappa_T \lt 0$——体积减小时压强反而下降，任何微小密度涨落都会自发放大直至流体崩塌分相！这一区段称为**力学不稳定区（spinodal region）**。在真实热力学平衡中，系统不会沿着非物理的 S 形回环演化，而是通过气液两相共存的水平等压线跨越共存区（其准确位置将在第 4 章由 Gibbs 自由能相等的 Maxwell 等面积法则确定）。
- 恰在临界温度 $T = T_c$ 时，等温线的极小值与极大值合并为一个**水平拐点**，这就是**气液临界点** $(P_c, V_c, T_c)$。该点满足一阶与二阶导数同时为零：

$$\left(\frac{\partial P}{\partial V}\right)_{T, N} = 0, \qquad \left(\frac{\partial^2 P}{\partial V^2}\right)_{T, N} = 0$$

### 6.2 临界参数与普适压缩因子的显式求解

改用强度变量 $v = V/N$ 对 $P(v, T) = k_B T/(v - b) - a/v^2$ 求偏导，临界点 $(v_c, T_c, P_c)$ 满足

$$\left(\frac{\partial P}{\partial v}\right)_T = -\frac{k_B T_c}{(v_c - b)^2} + \frac{2a}{v_c^3} = 0 \implies k_B T_c = \frac{2a(v_c - b)^2}{v_c^3}$$

$$\left(\frac{\partial^2 P}{\partial v^2}\right)_T = \frac{2 k_B T_c}{(v_c - b)^3} - \frac{6a}{v_c^4} = 0 \implies k_B T_c = \frac{3a(v_c - b)^3}{v_c^4}$$

两式相等以消去 $k_B T_c$ 与 $a$（注意 $v_c \gt b$）：

$$\frac{2a(v_c - b)^2}{v_c^3} = \frac{3a(v_c - b)^3}{v_c^4} \implies 2 v_c = 3(v_c - b) \implies v_c = 3b$$

将 $v_c = 3b$ 回代第一式求临界温度 $T_c$：

$$k_B T_c = \frac{2a(3b - b)^2}{(3b)^3} = \frac{8a}{27b}$$

再将 $v_c$ 与 $k_B T_c$ 代入原状态方程求临界压强 $P_c$：

$$P_c = \frac{k_B T_c}{v_c - b} - \frac{a}{v_c^2} = \frac{8a/(27b)}{2b} - \frac{a}{9b^2} = \frac{4a}{27b^2} - \frac{3a}{27b^2} = \frac{a}{27b^2}$$

以总体积 $V_c = N v_c$ 写出三个临界参数：

$$\boxed{V_c = 3 N b, \qquad k_B T_c = \frac{8a}{27b}, \qquad P_c = \frac{a}{27b^2}}$$

立即计算无量纲的**临界压缩因子** $Z_c$：

$$\boxed{Z_c \equiv \frac{P_c V_c}{N k_B T_c} = \frac{\dfrac{a}{27b^2} \cdot 3b}{\dfrac{8a}{27b}} = \frac{3}{8} = 0.375}$$

这是一个惊人的预言：尽管不同气体的分子大小 $b$ 与相互作用强度 $a$ 相差数个数量级，van der Waals 方程预言所有流体在临界点的压缩因子恒为纯数 $3/8$！实验测得简单非极性流体（如 Ar, Kr, Xe, $\text{N}_2, \text{CH}_4$）的临界压缩因子确实高度聚集在 $Z_c \approx 0.29$ 附近——量级吻合并展现了显著普适性，而 $0.29$ 与 $0.375$ 的系统偏差恰恰暴露了 van der Waals 方程作为**平均场近似**的局限：在临界点附近，等温压缩率 $\kappa_T \to \infty$，宏观尺度的密度涨落剧烈发展（引发临界乳光），均匀平均场假设失效。

### 6.3 对应态定律（Law of Corresponding States）

临界参数的无量纲比值只是冰山一角。若用临界值作为天然标尺，定义无量纲的**约化压强、约化体积与约化温度**：

$$\tilde{P} \equiv \frac{P}{P_c}, \qquad \tilde{V} \equiv \frac{V}{V_c} = \frac{v}{v_c}, \qquad \tilde{T} \equiv \frac{T}{T_c}$$

将 $P = \frac{a}{27b^2}\tilde{P}$、$v = 3b\tilde{V}$ 与 $k_B T = \frac{8a}{27b}\tilde{T}$ 代入强度形式的 van der Waals 方程：

$$\left(\frac{a}{27b^2}\tilde{P} + \frac{a}{9b^2 \tilde{V}^2}\right)(3b\tilde{V} - b) = \frac{8a}{27b}\tilde{T}$$

方程两端同时乘以 $27b/a$，物质专属参数 $a, b$ 乃至 $k_B$ 彻底消去，得到**约化 van der Waals 方程**：

$$\boxed{\left(\tilde{P} + \frac{3}{\tilde{V}^2}\right)(3\tilde{V} - 1) = 8\tilde{T}}$$

这就是**对应态定律**：处于相同约化状态 $(\tilde{V}, \tilde{T})$ 的不同流体，必然具有相同的约化压强 $\tilde{P}$。从更深层的量纲分析看，只要一族流体的微观对势共享同一个两参数标度形式 $u(r) = \epsilon\,\phi(r/\sigma)$（能量标度 $\epsilon$、长度标度 $\sigma$，例如 Lennard-Jones 势），经典统计力学中无需做任何平均场近似即可严格推出约化状态方程 $\tilde{P} = \mathcal{F}(\tilde{V}, \tilde{T})$ 的普适性。van der Waals 方程只是给出了普适函数 $\mathcal{F}$ 的最简单解析近似。

## 小结

本章用四步搭起了现象热力学的骨架：

1. **宏观约化**：通过热力学极限将 $10^{23}$ 自由度压缩为少数广延量（$V, N, U, S$）与强度量（$P, T, \mu$），并以全微分 vs 非全微分严格区分态函数与过程量。
2. **第零定律与温度**：热平衡的传递性确立了等价类（等温面），从而保证标量经验温度 $\theta$ 与状态方程 $f(P, V, \theta) = 0$ 的存在。
3. **过程分类**：可逆 $=$ 准静态 $+$ 无耗散；无限慢（$\tau_{\text{ext}} \gg \tau_{\text{rel}}$）仅保证态函数沿途良定义，干摩擦与有限温差传热等耗散机制仍使准静态过程不可逆。
4. **状态方程与临界普适性**：稀薄极限的理想气体 $PV = N k_B T$ 提供了普适的理想气体温标；加入排斥体积 $b$ 与平均场吸引 $a$ 的 van der Waals 方程导出临界点 $(V_c, k_B T_c, P_c) = (3Nb, \frac{8a}{27b}, \frac{a}{27b^2})$、普适压缩因子 $Z_c = 3/8$ 与不含任何物质常数的对应态定律。

**向下游的接口**：本章留下了四个待解的核心问题，正对应后续章节的主线——（1）功与热的定量转换留待第 2 章（热力学第一定律）；（2）经验温标的任意性与不可逆性的定量判据留待第 3 章（第二定律与熵）；（3）van der Waals 回环的气液共存修正留待第 4 章（Gibbs 自由能与 Maxwell 法则）；（4）$a, b$ 的微观起源以及为何实验 $Z_c \approx 0.29$ 偏离平均场值 $3/8$，将在第 22–24 章（virial 展开、Ising 平均场与临界指数）以及[凝聚态书第 9 章：相变与临界现象](../../condensed-matter/docs/09-phase-transitions-criticality.md)的重整化群理论中得到彻底解答。

## 自检问题

**1.** 已知流体的等压热膨胀系数 $\alpha_P \equiv \frac{1}{V}(\partial V/\partial T)_{P, N}$ 与等温压缩率 $\kappa_T \equiv -\frac{1}{V}(\partial V/\partial P)_{T, N}$。利用 $V(T, P)$ 是态函数这一事实，证明二者必满足相容性约束 $(\partial \alpha_P/\partial P)_{T, N} = -(\partial \kappa_T/\partial T)_{P, N}$，并用理想气体及一个非相容试探形式说明其物理意义。

<details markdown="1"><summary>点击显示答案</summary>

固定粒子数 $N$，将体积视为 $(T, P)$ 的函数 $V = V(T, P)$，则 $\ln V$ 同样是态函数，其全微分为

$$\mathrm{d}(\ln V) = \frac{1}{V}\left(\frac{\partial V}{\partial T}\right)_P \mathrm{d}T + \frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_T \mathrm{d}P = \alpha_P\,\mathrm{d}T - \kappa_T\,\mathrm{d}P$$

因为 $\mathrm{d}(\ln V)$ 是全微分，由 Euler 互易条件（混合二阶偏导数相等）立即得

$$\left(\frac{\partial \alpha_P}{\partial P}\right)_{T, N} = \frac{\partial^2 \ln V}{\partial P\,\partial T} = \frac{\partial^2 \ln V}{\partial T\,\partial P} = -\left(\frac{\partial \kappa_T}{\partial T}\right)_{P, N}$$

**检验与物理意义**：对理想气体，$\alpha_P = 1/T$ 与 $\kappa_T = 1/P$，等式两边分别为 $(\partial(1/T)/\partial P)_T = 0$ 与 $-(\partial(1/P)/\partial T)_P = 0$，显然成立。若有人提出一个经验模型 $\alpha_P = c_1 / T$、$\kappa_T = c_2 / (P + c_3 T)$（其中 $c_2, c_3 \neq 0$），则左边 $= 0$ 而右边 $= c_2 c_3 / (P + c_3 T)^2 \neq 0$，这立即表明该模型在数学上不可能对应任何自洽的状态方程 $V(T, P)$。

</details>

**2.** 不对 $P(v)$ 求任何导数，将 van der Waals 状态方程改写为关于单粒子体积 $v = V/N$ 的三次多项式方程，利用临界等温线 $T = T_c$ 与水平直线 $P = P_c$ 仅在 $v = v_c$ 处相交为**三重根**的性质，重新导出 $v_c, T_c, P_c$ 与 $Z_c$。

<details markdown="1"><summary>点击显示答案</summary>

从 $\left(P + a/v^2\right)(v - b) = k_B T$ 出发，两边同乘 $v^2/P$（$P \gt 0$）并按 $v$ 的降幂整理：

$$v^3 - \left(b + \frac{k_B T}{P}\right)v^2 + \frac{a}{P}v - \frac{ab}{P} = 0$$

在低于临界温度 $T \lt T_c$ 的两相共存压强下，水平线 $P = \text{const}$ 与 S 形等温线有三个实交点（液相、不稳定中间态、气相）。当 $T \to T_c^-$、$P \to P_c$ 时，三个实根合并为同一个三重根 $v_c$，因此该三次多项式在临界点必须恒等于

$$(v - v_c)^3 = v^3 - 3 v_c v^2 + 3 v_c^2 v - v_c^3 = 0$$

逐项比较 $v^2, v^1, v^0$ 的系数，得到三个代数方程：

$$b + \frac{k_B T_c}{P_c} = 3 v_c, \qquad \frac{a}{P_c} = 3 v_c^2, \qquad \frac{ab}{P_c} = v_c^3$$

将第三式除以第二式直接解出 $v_c$：

$$\frac{ab/P_c}{a/P_c} = \frac{v_c^3}{3 v_c^2} \implies v_c = 3b, \qquad P_c = \frac{a}{3 v_c^2} = \frac{a}{27 b^2}, \qquad k_B T_c = P_c (3 v_c - b) = \frac{8a}{27 b}$$

由此 $Z_c = P_c v_c / (k_B T_c) = \frac{(a/27b^2)(3b)}{8a/(27b)} = 3/8$，与求导法完全一致，且清楚揭示了临界点作为三重根合并的代数本质。

</details>

**3.** 从约化 van der Waals 对应态方程 $(\tilde{P} + 3/\tilde{V}^2)(3\tilde{V} - 1) = 8\tilde{T}$ 出发，在临界点附近引入小偏离量 $\tilde{T} = 1 + t$、$\tilde{V} = 1 + \phi$、$\tilde{P} = 1 + p$（$\lvert t\rvert, \lvert\phi\rvert \ll 1$）：
(a) 展开至最低非零阶，导出临界等温线（$t = 0$）上 $p$ 与 $\phi$ 的幂律关系（临界指数 $\delta$，定义为 $\lvert p\rvert \propto \lvert\phi\rvert^\delta$）；
(b) 沿临界等容线（$\phi = 0, t \gt 0$）计算等温压缩率 $\kappa_T$ 随 $t \to 0^+$ 的发散行为（临界指数 $\gamma$，定义为 $\kappa_T \propto t^{-\gamma}$）。

<details markdown="1"><summary>点击显示答案</summary>

将约化方程写为 $\tilde{P} = \dfrac{8\tilde{T}}{3\tilde{V} - 1} - \dfrac{3}{\tilde{V}^2}$，代入 $\tilde{T} = 1 + t$ 与 $\tilde{V} = 1 + \phi$。由于 $3\tilde{V} - 1 = 2\left(1 + \frac{3}{2}\phi\right)$，对 $\phi$ 做 Taylor 展开到 $\phi^3$ 阶：

$$\frac{8(1 + t)}{2\left(1 + \frac{3}{2}\phi\right)} = 4(1 + t)\left(1 - \frac{3}{2}\phi + \frac{9}{4}\phi^2 - \frac{27}{8}\phi^3 + \mathcal{O}(\phi^4)\right)$$

$$-\frac{3}{(1 + \phi)^2} = -3\left(1 - 2\phi + 3\phi^2 - 4\phi^3 + \mathcal{O}(\phi^4)\right) = -3 + 6\phi - 9\phi^2 + 12\phi^3 + \mathcal{O}(\phi^4)$$

两项相加，可见常数项给出 $4 - 3 = 1$，而 $t = 0$ 时的 $\phi^1$ 项（$-6 + 6 = 0$）与 $\phi^2$ 项（$9 - 9 = 0$）精确相消——这正是临界点满足一、二阶导数为零的直接体现！保留主阶项得

$$p = \tilde{P} - 1 = 4t - 6t\phi - \frac{3}{2}\phi^3 + \mathcal{O}(t\phi^2, \phi^4)$$

**(a)** 令 $t = 0$（临界等温线），立即得到

$$p = -\frac{3}{2}\phi^3 + \mathcal{O}(\phi^4) \implies \lvert p\rvert \propto \lvert\phi\rvert^3$$

故 van der Waals 理论预言的临界等温线指数为 $\delta = 3$。

**(b)** 对上式关于 $\phi$ 求偏导：

$$\left(\frac{\partial \tilde{P}}{\partial \tilde{V}}\right)_{\tilde{T}} = \left(\frac{\partial p}{\partial \phi}\right)_t = -6t - \frac{9}{2}\phi^2 + \mathcal{O}(t\phi, \phi^3)$$

沿临界等容线 $\phi = 0$（$t \gt 0$），$(\partial\tilde{P}/\partial\tilde{V})_{\tilde{T}, \phi=0} = -6t$。换回物理量 $P = P_c\tilde{P}$、$V = V_c\tilde{V}$，等温压缩率为

$$\kappa_T = -\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_T = -\frac{1}{P_c \tilde{V}}\left(\frac{\partial \tilde{V}}{\partial \tilde{P}}\right)_{\tilde{T}} = \frac{1}{6 P_c t} = \frac{T_c}{6 P_c (T - T_c)}$$

因此当 $T \to T_c^+$ 时 $\kappa_T \propto (T - T_c)^{-1}$，得到平均场压缩率临界指数 $\gamma = 1$（三维真实流体的实验值约为 $\delta \approx 4.8$、$\gamma \approx 1.24$，将在第 24 章解释这一差异）。

</details>

**4.** Dieterici 提出了另一种两参数真实气体状态方程：

$$P(V - N b) = N k_B T \exp\!\left(-\frac{a N}{k_B T V}\right)$$

(a) 检验其在标度变换 $(V, N) \to (\lambda V, \lambda N)$ 下是否满足广延/强度一致性，并求出低密度下的第二 virial 系数 $B_2(T)$；(b) 求解临界点 $(V_c, T_c, P_c)$ 与临界压缩因子 $Z_c$，并与 van der Waals 方程的 $3/8$ 比较。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在 $(V, N) \to (\lambda V, \lambda N)$（$P, T$ 不变）下，方程左端变为 $\lambda P(V - Nb)$，右端指数宗量 $-a(\lambda N)/(k_B T \lambda V) = -aN/(k_B T V)$ 保持不变，故右端整体乘以 $\lambda$；两侧公因子 $\lambda$ 约去，方程完全满足广延/强度一致性。引入 $v = V/N$，写为

$$P = \frac{k_B T}{v - b}\exp\!\left(-\frac{a}{k_B T v}\right)$$

在低密度极限（$b/v \ll 1$ 且 $a/(k_B T v) \ll 1$）展开：

$$\frac{P v}{k_B T} = \left(1 + \frac{b}{v} + \mathcal{O}(v^{-2})\right)\left(1 - \frac{a}{k_B T v} + \mathcal{O}(v^{-2})\right) = 1 + \left(b - \frac{a}{k_B T}\right)\frac{1}{v} + \mathcal{O}(v^{-2})$$

故其第二 virial 系数 $B_2(T) = b - a/(k_B T)$ 与 van der Waals 方程在低密度一阶修正上完全相同。

**(b)** 因 $P \gt 0$，对 $\ln P = \ln(k_B T) - \ln(v - b) - \frac{a}{k_B T v}$ 求导更为简便。一阶临界条件 $(\partial P/\partial v)_T = 0$ 等价于 $(\partial \ln P/\partial v)_T = 0$：

$$-\frac{1}{v_c - b} + \frac{a}{k_B T_c v_c^2} = 0 \implies \frac{a}{k_B T_c v_c^2} = \frac{1}{v_c - b}$$

在满足一阶条件处，二阶条件 $(\partial^2 P/\partial v^2)_T = 0$ 等价于 $(\partial^2 \ln P/\partial v^2)_T = 0$：

$$\frac{1}{(v_c - b)^2} - \frac{2a}{k_B T_c v_c^3} = 0 \implies \frac{2a}{k_B T_c v_c^3} = \frac{1}{(v_c - b)^2}$$

将第一式代入第二式消去 $a/(k_B T_c)$，解出 $v_c = 2b$（即 $V_c = 2Nb$），回代依次得 $k_B T_c$ 与 $P_c$：

$$\frac{2}{v_c}\cdot\frac{1}{v_c - b} = \frac{1}{(v_c - b)^2} \implies v_c = 2b, \qquad k_B T_c = \frac{a(v_c - b)}{v_c^2} = \frac{a}{4b}$$

此时指数宗量 $a/(k_B T_c v_c) = 2$，于是临界压强 $P_c = \dfrac{k_B T_c}{2b - b}\,e^{-2} = \dfrac{a}{4 b^2 e^2}$，临界压缩因子为

$$Z_c = \frac{P_c v_c}{k_B T_c} = \frac{\dfrac{a}{4b^2 e^2}\cdot 2b}{\dfrac{a}{4b}} = \frac{2}{e^2} \approx 0.271$$

与 van der Waals 的 $3/8 = 0.375$ 相比，Dieterici 方程的 $0.271$ 明显更接近简单流体的实验值（$\approx 0.29$），但在极高密度极限下的行为不如硬球模型合理。

</details>

**5.** 透热气缸中装有 $N$ 个理想气体分子，浸在恒温 $T$ 的大热源中。活塞截面积为 $A$，与气缸壁之间存在恒定的干摩擦力 $f \gt 0$（假设整个过程中气体推力始终满足 $P A \gt f$）。现使活塞极其缓慢地（准静态）从体积 $V_1$ 等温压缩至 $V_2 \lt V_1$，然后再极其缓慢地等温膨胀回 $V_1$。计算压缩与膨胀两阶段外界推力对系统所做的功 $W_{\text{comp}}$、$W_{\text{exp}}$ 以及闭合循环的净功 $W_{\text{net}}$，并由此说明为何该准静态过程严格不可逆。

<details markdown="1"><summary>点击显示答案</summary>

设活塞坐标为 $x = V/A$，则 $\mathrm{d}V = A\,\mathrm{d}x$，初末位置满足 $x_1 = V_1/A \gt x_2 = V_2/A$。因过程极其缓慢且气缸壁透热，气体在每一步均处于温度为 $T$ 的平衡态，满足理想气体状态方程 $P = N k_B T / V$；活塞加速度可忽略，受力时刻平衡。以向气缸内侧为外力 $F_{\text{ext}}$ 正方向、外界对系统做功为正（$\delta W = F_{\text{ext}}(-\mathrm{d}x)$）：

- **等温压缩阶段（$x$ 从 $x_1$ 减至 $x_2$，$\mathrm{d}x \lt 0$）**：活塞向内运动，干摩擦力向外阻碍运动，与气体向外的推力 $PA$ 同向。力平衡给出 $F_{\text{ext}}^{\text{comp}} = PA + f$，外界做功为

$$W_{\text{comp}} = \int_{x_1}^{x_2} (PA + f)(-\mathrm{d}x) = -\int_{V_1}^{V_2} \left(\frac{N k_B T}{V} + \frac{f}{A}\right)\mathrm{d}V = N k_B T \ln\frac{V_1}{V_2} + \frac{f}{A}(V_1 - V_2)$$

- **等温膨胀阶段（$x$ 从 $x_2$ 增至 $x_1$，$\mathrm{d}x \gt 0$）**：活塞向外运动，干摩擦力转为向内，与外界挡力同向以抗衡气体推力。力平衡给出 $F_{\text{ext}}^{\text{exp}} + f = PA \implies F_{\text{ext}}^{\text{exp}} = PA - f \gt 0$。由于外力向内而位移向外，外界对系统做负功：

$$W_{\text{exp}} = \int_{x_2}^{x_1} (PA - f)(-\mathrm{d}x) = -\int_{V_2}^{V_1} \left(\frac{N k_B T}{V} - \frac{f}{A}\right)\mathrm{d}V = -N k_B T \ln\frac{V_1}{V_2} + \frac{f}{A}(V_1 - V_2)$$

将两阶段相加，理想气体的可逆功 $\pm N k_B T \ln(V_1/V_2)$ 精确抵消，整个闭合循环中外界所做的净功为

$$W_{\text{net}} = W_{\text{comp}} + W_{\text{exp}} = \frac{2f}{A}(V_1 - V_2) = 2 f (x_1 - x_2) \gt 0$$

**不可逆性结论**：循环结束时气体精确回到初态 $(V_1, T)$，但外界永久消耗了正机械功 $W_{\text{net}} = 2f(x_1 - x_2)$ 并将其全部转化为摩擦热排入恒温热源（环境留下了不可消除的变化）。更关键的是，无论把过程放慢多少倍（$\tau_{\text{ext}} \to \infty$），恒定干摩擦力 $f$ 都不趋于零，因此 $W_{\text{net}}$ 保持为有限正值——这定量地证明了“准静态”并不蕴含“可逆”。

</details>

## 参考

- D. V. Schroeder, *An Introduction to Thermal Physics* (Addison-Wesley, 2000), Ch. 1 (Sec. 1.1–1.2, 1.4) & Sec. 5.3 (van der Waals model).
- H. B. Callen, *Thermodynamics and an Introduction to Thermostatistics*, 2nd ed. (Wiley, 1985), Ch. 1 & Ch. 4 (quasistatic vs. reversible processes).
- R. K. Pathria & P. D. Beale, *Statistical Mechanics*, 4th ed. (Academic Press, 2021), Sec. 10.1 & Ch. 12 (virial expansion & critical phenomena).
- M. Kardar, *Statistical Physics of Particles* (Cambridge University Press, 2007), Ch. 1 (Sec. 1.1–1.3: zeroth law, equations of state, response functions).
- 本仓库总览与下游接口：[热力学与统计力学目录](../README.md)；[凝聚态物理导论第 9 章：相变与临界现象](../../condensed-matter/docs/09-phase-transitions-criticality.md)。
