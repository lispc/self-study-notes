# 热力学势与 Maxwell 关系：Legendre 变换、响应函数与宏观热力学的边界

> 路线图位置：第 1 部分（现象热力学）· 第 4 章
> 前置知识：第 1–3 章（热平衡与状态方程、第一定律与热容、第二定律与熵）；理论力学中 Legendre 变换的直觉（见[理论力学书第 9 章](../../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md)）；多元微积分（全微分与二阶混合偏导对称性）。
> 学习目标：掌握粒子数可变时的热力学基本方程，由广延性导出 Euler 关系与 Gibbs–Duhem 关系；用 Legendre 变换构造五大热力学势，并由第二定律证明各自在对应外部约束下的极小值判据；熟练运用四组 Maxwell 关系严格推导 $C_P - C_V$、$C_P/C_V$ 与 $(\partial U/\partial V)_T$ 等响应函数恒等式；认清现象热力学答不了的三个根本问题，明确第二部分统计力学的出发点。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**一旦热力学基本方程 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V + \mu\,\mathrm{d}N$ 确立，全部宏观平衡态热力学就化作一台由两枚齿轮驱动的微分机器：Legendre 变换把难以控制的广延变量切换为实验可控的强度热源（把"孤立系熵极大"改写为"约束系势极小"），而二阶混合偏导对称性（Maxwell 关系）把所有宏观响应函数锁死在普适恒等式里。在这台精密机器的尽头，恰好横着三个它自身答不了的根本问题——它们直接开启统计力学。**

## 2. 粒子数可变时的热力学基本方程、Euler 关系与 Gibbs–Duhem 关系

### 2.1 化学势与热力学基本方程

第 2 章与第 3 章将第一定律（$\mathrm{d}U = \delta Q - \delta W$）与第二定律（可逆过程 $\delta Q_{\text{rev}} = T\,\mathrm{d}S$）结合，得到了封闭简单可压缩系统的基本热力学恒等式 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V$。若允许系统与外界交换粒子（如蒸发凝结、化学反应、扩散接触），内能 $U$ 除了依赖熵 $S$ 与体积 $V$，还依赖粒子数 $N$。对 $U = U(S, V, N)$ 取全微分，便得到单组分开放系统的**热力学基本方程**：

$$\boxed{\;\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V + \mu\,\mathrm{d}N\;}$$

其中三个强度量由 $U(S,V,N)$ 的一阶偏导定义：

$$T \equiv \left(\frac{\partial U}{\partial S}\right)_{V,N}, \qquad P \equiv -\left(\frac{\partial U}{\partial V}\right)_{S,N}, \qquad \mu \equiv \left(\frac{\partial U}{\partial N}\right)_{S,V}.$$

新登场的 $\mu$ 称为**化学势**（chemical potential），量纲为能量，物理上是在定熵定容下向系统加入一个粒子所需的内能增量。把它改写成熵表象 $\mathrm{d}S = \frac{1}{T}\mathrm{d}U + \frac{P}{T}\mathrm{d}V - \frac{\mu}{T}\mathrm{d}N$，立刻看出 $\mu/T = -(\partial S/\partial N)_{U,V}$：正如温差驱动热量流动、压差驱动体积膨胀，化学势差驱动粒子扩散；两个可交换热量与粒子的系统达到平衡的条件是 $T_1 = T_2$ 且 $\mu_1 = \mu_2$（粒子自发从高 $\mu$ 流向低 $\mu$）。

需要强调两点：第一，基本方程连接的是**相邻平衡态**之间的态函数微分，因此即使实际过程不可逆（如自由膨胀），只要始末态均为平衡态，上式依然成立——只是此时 $T\,\mathrm{d}S$ 不再等于 $\delta Q$，$-P\,\mathrm{d}V$ 也不再等于 $-\delta W$。第二，对含多种组分的混合物，只需将 $\mu\,\mathrm{d}N$ 推广为 $\sum_i \mu_i\,\mathrm{d}N_i$。

### 2.2 广延性、一次齐次与 Euler 关系

对于宏观均匀、相互作用为短程的系统（忽略表面能与长程引力效应），热力学量自然分成两类：随系统尺度按比例缩放的**广延量**（$U, S, V, N$）与尺度无关的**强度量**（$T, P, \mu$）。把系统整体放大 $\lambda \gt 0$ 倍，内能满足**一次齐次性**：

$$U(\lambda S, \lambda V, \lambda N) = \lambda\,U(S, V, N).$$

对等式两边关于 $\lambda$ 求导，利用链式法则：

$$\left(\frac{\partial U}{\partial (\lambda S)}\right) S + \left(\frac{\partial U}{\partial (\lambda V)}\right) V + \left(\frac{\partial U}{\partial (\lambda N)}\right) N = U(S, V, N).$$

令 $\lambda = 1$（即 Euler 齐次函数定理），并代回 $T, -P, \mu$ 的偏导定义，立得 **Euler 关系**：

$$\boxed{\;U = TS - PV + \mu N\;}$$

这一结果非同小可：热力学基本方程原本只是微分关系，而广延性这一条额外物理假设竟允许我们把它直接"积分"成代数关系！它说明广延函数 $U(S,V,N)$ 并非任意三元函数，其全部数值恰好等于三对共轭变量乘积的线性组合。需要注意适用边界：若体系存在显著表面张力（如纳米液滴）或长程引力（如自引力恒星），一次齐次性破缺，Euler 关系必须补充表面项或非广延修正。

### 2.3 Gibbs–Duhem 关系

对 Euler 关系取全微分：

$$\mathrm{d}U = T\,\mathrm{d}S + S\,\mathrm{d}T - P\,\mathrm{d}V - V\,\mathrm{d}P + \mu\,\mathrm{d}N + N\,\mathrm{d}\mu.$$

与热力学基本方程 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V + \mu\,\mathrm{d}N$ 相减，所有广延量的微分恰好消去，留下 **Gibbs–Duhem 关系**：

$$\boxed{\;S\,\mathrm{d}T - V\,\mathrm{d}P + N\,\mathrm{d}\mu = 0\;}$$

物理含义极其清晰：**三个强度量 $(T, P, \mu)$ 并不独立**。对单组分均匀相，除以 $N$ 引入单粒子熵 $s \equiv S/N$ 与单粒子体积 $v \equiv V/N$，得到 $\mathrm{d}\mu = -s\,\mathrm{d}T + v\,\mathrm{d}P$。这意味着一旦固定温度 $T$ 与压强 $P$，化学势 $\mu(T,P)$ 就被完全锁定——系统只有两个独立强度自由度。Gibbs 相律与两相共存线的 Clausius–Clapeyron 方程（见自检问题 1）都直接从这里长出来。

## 3. Legendre 变换与五大热力学势

### 3.1 为什么不能直接代入换元：Legendre 变换的本质

内能 $U(S,V,N)$ 的**自然变量**是 $(S,V,N)$：只要知道 $U(S,V,N)$ 的具体解析式，所有强度量 $T, P, \mu$ 乃至全部热力学性质都能通过求偏导一次性导出。然而实验室里几乎无法直接控制熵 $S$——实验员控制的是恒温热源（固定 $T$）、大气活塞（固定 $P$）或粒子库（固定 $\mu$）。

一个朴素的想法是：从 $T = (\partial U/\partial S)_{V,N}$ 反解 $S(T,V,N)$，直接代回写成 $U(T,V,N)$。**这样做会丢失热力学信息！** 因为把 $T = \partial U/\partial S$ 当作关于 $S$ 的一阶偏微分方程去反推 $U(S,V,N)$ 时，必然遗留一个无法确定的任意积分函数 $f(V,N)$，导致你再也算不出熵 $S$ 和压强 $P$（例如理想气体 $U = \frac{3}{2}Nk_B T$ 里甚至连体积 $V$ 都消失了，当然推不出 $PV = Nk_B T$）。

无损替换自变量的唯一标准操作是 **Legendre 变换**（几何上与[理论力学书第 9 章](../../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md)中从 $L(q,\dot q)$ 变换到 $H(q,p) = p\dot q - L$ 完全同源，仅因热力学约定把势做成极小值而差一个整体负号）。设 $U(X)$ 是广延变量 $X$ 的凸函数，斜率 $Y \equiv \partial U/\partial X$。以斜率 $Y$ 为自变量时，若只记点值 $U(Y)$ 会丢掉曲线位置，而改记切线在纵轴上的截距

$$\Psi(Y) \equiv U - Y X$$

则微分 $\mathrm{d}\Psi = \mathrm{d}U - Y\,\mathrm{d}X - X\,\mathrm{d}Y = -X\,\mathrm{d}Y$ 自动把旧变量 $X = -\partial\Psi/\partial Y$ 保存在新函数的一阶偏导中，实现凸曲线的**双向无损编码**（第 16 章将从凸分析严格重读这一性质）。

### 3.2 四大热力学势与巨势的系统构造

对 $U(S,V,N)$ 依次替换不同的广延变量，得到热力学中最核心的五个势函数：

1. **内能** $U(S,V,N)$：自然变量 $(S,V,N)$，

   $$\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V + \mu\,\mathrm{d}N.$$

2. **焓（enthalpy）** $H(S,P,N) \equiv U - (-P)V = U + PV$：用压强 $P$ 换掉体积 $V$，

   $$\mathrm{d}H = T\,\mathrm{d}S + V\,\mathrm{d}P + \mu\,\mathrm{d}N.$$

   在定压封闭且无非膨胀功的可逆过程中 $\mathrm{d}H = T\,\mathrm{d}S = \delta Q_P$，因此定压吸热直接等于焓变（等压量热与化学反应热的核心量）。

3. **Helmholtz 自由能** $F(T,V,N) \equiv U - TS$：用温度 $T$ 换掉熵 $S$，

   $$\mathrm{d}F = -S\,\mathrm{d}T - P\,\mathrm{d}V + \mu\,\mathrm{d}N.$$

   $F = U - TS$ 把系统总内能扣除了"必须以热形式绑在熵里的那部分能量 $TS$"，剩余部分正是等温过程中最多能提取出的机械功（见自检问题 2）。

4. **Gibbs 自由能** $G(T,P,N) \equiv U - TS + PV = H - TS$：同时用 $(T,P)$ 换掉 $(S,V)$，

   $$\mathrm{d}G = -S\,\mathrm{d}T + V\,\mathrm{d}P + \mu\,\mathrm{d}N.$$

   将定义与 Euler 关系 $U = TS - PV + \mu N$ 对照，立得一个极为简洁的恒等式：

   $$\boxed{\;G(T,P,N) = \mu(T,P)\,N\;}$$

   即对单组分均匀系统，**化学势就是单粒子 Gibbs 自由能**。

5. **巨势（grand potential / Landau 势）** $\Phi_G(T,V,\mu) \equiv F - \mu N = U - TS - \mu N$：同时用 $(T,\mu)$ 换掉 $(S,N)$，

   $$\mathrm{d}\Phi_G = -S\,\mathrm{d}T - P\,\mathrm{d}V - N\,\mathrm{d}\mu.$$

   同样对照 Euler 关系，立得

   $$\boxed{\;\Phi_G(T,V,\mu) = -P(T,\mu)\,V\;}$$

   在统计力学第 10 章，巨势正是巨正则配分函数直接算出的热力学量：$\Phi_G = -k_B T \ln\mathcal{Z}$。

一个自然的问题是：为什么不再做一步 Legendre 变换，把 $(S,V,N)$ 三个广延变量**全部**换成 $(T,P,\mu)$？答案藏在 Euler 关系里：

$$U - TS + PV - \mu N \equiv 0.$$

全部换完后得到恒零函数！这与 Gibbs–Duhem 关系是一体两面：三个强度量不独立，必须至少保留**一个**广延变量（如 $G$ 中的 $N$ 或 $\Phi_G$ 中的 $V$）来标定系统的宏观大小。

下面汇总五个热力学势的完整对应表：

| 热力学势 | Legendre 定义 | 自然变量 | 全微分 | 一阶偏导（状态方程） | 平衡极小约束 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 内能 $U$ | 基本函数 | $(S,V,N)$ | $T\,\mathrm{d}S - P\,\mathrm{d}V + \mu\,\mathrm{d}N$ | $T=(\partial U/\partial S)_{V,N},\; -P=(\partial U/\partial V)_{S,N},\; \mu=(\partial U/\partial N)_{S,V}$ | 固定 $(S,V,N)$ |
| 焓 $H$ | $U + PV$ | $(S,P,N)$ | $T\,\mathrm{d}S + V\,\mathrm{d}P + \mu\,\mathrm{d}N$ | $T=(\partial H/\partial S)_{P,N},\; V=(\partial H/\partial P)_{S,N},\; \mu=(\partial H/\partial N)_{S,P}$ | 固定 $(S,P,N)$ |
| Helmholtz 自由能 $F$ | $U - TS$ | $(T,V,N)$ | $-S\,\mathrm{d}T - P\,\mathrm{d}V + \mu\,\mathrm{d}N$ | $-S=(\partial F/\partial T)_{V,N},\; -P=(\partial F/\partial V)_{T,N},\; \mu=(\partial F/\partial N)_{T,V}$ | 固定 $(T,V,N)$ |
| Gibbs 自由能 $G$ | $U - TS + PV$ | $(T,P,N)$ | $-S\,\mathrm{d}T + V\,\mathrm{d}P + \mu\,\mathrm{d}N$ | $-S=(\partial G/\partial T)_{P,N},\; V=(\partial G/\partial P)_{T,N},\; \mu=(\partial G/\partial N)_{T,P}$ | 固定 $(T,P,N)$ |
| 巨势 $\Phi_G$ | $U - TS - \mu N$ | $(T,V,\mu)$ | $-S\,\mathrm{d}T - P\,\mathrm{d}V - N\,\mathrm{d}\mu$ | $-S=(\partial \Phi_G/\partial T)_{V,\mu},\; -P=(\partial \Phi_G/\partial V)_{T,\mu},\; -N=(\partial \Phi_G/\partial \mu)_{T,V}$ | 固定 $(T,V,\mu)$ |

### 3.3 外部约束下的极小值判据（由第二定律统一证明）

孤立系统的平衡判据是总熵极大（$\mathrm{d}S_{\text{tot}} \ge 0$）。当系统不再孤立，而是与巨大的外界热源/压源/粒子库（强度量恒为 $T_0, P_0, \mu_0$）接触时，把"系统 + 外界库"合看成一个大孤立系统，便可一次性推导出所有热力学势的极小值原理。

大库由于宏观无限大且内部始终准静态平衡，其熵变满足基本方程：

$$\mathrm{d}S_{\text{res}} = \frac{1}{T_0}\left(\mathrm{d}U_{\text{res}} + P_0\,\mathrm{d}V_{\text{res}} - \mu_0\,\mathrm{d}N_{\text{res}}\right).$$

由复合孤立系统的守恒律 $\mathrm{d}U_{\text{res}} = -\mathrm{d}U$、$\mathrm{d}V_{\text{res}} = -\mathrm{d}V$、$\mathrm{d}N_{\text{res}} = -\mathrm{d}N$（假设无额外机械/电功输入），总熵增条件 $\mathrm{d}S_{\text{tot}} = \mathrm{d}S + \mathrm{d}S_{\text{res}} \ge 0$ 立刻改写为：

$$\mathrm{d}S - \frac{1}{T_0}\left(\mathrm{d}U + P_0\,\mathrm{d}V - \mu_0\,\mathrm{d}N\right) \ge 0.$$

两边同乘 $-T_0 \lt 0$，整理得统一的**可用能（availability）单调递减判据**：

$$\boxed{\;\mathrm{d}\!\left(U - T_0 S + P_0 V - \mu_0 N\right) = -T_0\,\mathrm{d}S_{\text{tot}} \le 0\;}$$

逐一施加实验室常见的外部约束（且系统在边界上与环境保持相应强度量相等），各热力学势的极小值判据迎刃而解：

- **固定 $(S, V, N)$**（绝热定容封闭）：直接取热库温度等于系统温度并限制 $\mathrm{d}S = 0, \mathrm{d}V = 0, \mathrm{d}N = 0$（等价于允许系统向外释放机械功来降低内能，保持熵不变），得 $\mathrm{d}U \le 0$，平衡态使**内能 $U$ 取极小**。
- **固定 $(S, P_0, N)$**（绝热定压封闭）：$\mathrm{d}S = 0, \mathrm{d}N = 0$，得 $\mathrm{d}(U + P_0 V) = \mathrm{d}H \le 0$，平衡态使**焓 $H$ 取极小**。
- **固定 $(T_0, V, N)$**（等温定容封闭）：$\mathrm{d}V = 0, \mathrm{d}N = 0$，得 $\mathrm{d}(U - T_0 S) = \mathrm{d}F \le 0$，平衡态使 **Helmholtz 自由能 $F$ 取极小**。
- **固定 $(T_0, P_0, N)$**（等温定压封闭）：$\mathrm{d}N = 0$，得 $\mathrm{d}(U - T_0 S + P_0 V) = \mathrm{d}G \le 0$，平衡态使 **Gibbs 自由能 $G$ 取极小**。化学反应自发方向与恒温恒压下的两相平衡（$\mu_1(T,P) = \mu_2(T,P)$）均由此判定。
- **固定 $(T_0, V, \mu_0)$**（等温定容开放）：$\mathrm{d}V = 0$，得 $\mathrm{d}(U - T_0 S - \mu_0 N) = \mathrm{d}\Phi_G \le 0$，平衡态使**巨势 $\Phi_G$ 取极小**（由 $\Phi_G = -PV$ 可见，这也等价于压强 $P$ 取极大）。

特别值得玩味的是 $F = U - TS$ 中的**能量–熵竞争**：平衡态并非单纯追求最低能量 $U$（力学直觉），也不是单纯追求最大熵 $S$（孤立系直觉），而是在两者的权衡 $U - TS$ 中取极小。低温下 $T$ 小，能量 $U$ 主导，系统倾向有序低能态（如晶体、铁磁态）；高温下 $T$ 大，$-TS$ 项主导，系统倾向无序高熵态（如液体、顺磁态）。这正是相变物理最朴素的心跳。

## 4. 四组 Maxwell 关系与响应函数恒等式

### 4.1 四组 Maxwell 关系

只要系统处于同一均匀相内（未跨越一阶相变导数不连续线），四个固定粒子数 $N$ 的热力学势 $U, H, F, G$ 均为各自自然变量的二阶连续可微态函数。由微积分中的 Schwarz 定理（二阶混合偏导与求导次序无关，$\partial_x\partial_y \Psi = \partial_y\partial_x \Psi$），立刻得到**四组 Maxwell 关系**（下式全部在固定粒子数 $N$ 下成立）：

1. 由 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V$ 得 $\frac{\partial^2 U}{\partial V \partial S} = \frac{\partial^2 U}{\partial S \partial V}$：

   $$\boxed{\;\left(\frac{\partial T}{\partial V}\right)_{S} = -\left(\frac{\partial P}{\partial S}\right)_{V}\;}$$

2. 由 $\mathrm{d}H = T\,\mathrm{d}S + V\,\mathrm{d}P$ 得 $\frac{\partial^2 H}{\partial P \partial S} = \frac{\partial^2 H}{\partial S \partial P}$：

   $$\boxed{\;\left(\frac{\partial T}{\partial P}\right)_{S} = \left(\frac{\partial V}{\partial S}\right)_{P}\;}$$

3. 由 $\mathrm{d}F = -S\,\mathrm{d}T - P\,\mathrm{d}V$ 得 $\frac{\partial^2 F}{\partial V \partial T} = \frac{\partial^2 F}{\partial T \partial V}$：

   $$\boxed{\;\left(\frac{\partial S}{\partial V}\right)_{T} = \left(\frac{\partial P}{\partial T}\right)_{V}\;}$$

4. 由 $\mathrm{d}G = -S\,\mathrm{d}T + V\,\mathrm{d}P$ 得 $\frac{\partial^2 G}{\partial P \partial T} = \frac{\partial^2 G}{\partial T \partial P}$：

   $$\boxed{\;\left(\frac{\partial S}{\partial P}\right)_{T} = -\left(\frac{\partial V}{\partial T}\right)_{P}\;}$$

若粒子数 $N$ 也参与变化，同理可从巨势 $\Phi_G(T,V,\mu)$ 读出开放系 Maxwell 关系，例如 $(\partial N/\partial V)_{T,\mu} = (\partial P/\partial \mu)_{T,V}$ 与 $(\partial S/\partial \mu)_{T,V} = (\partial N/\partial T)_{V,\mu}$。

Maxwell 关系的威力在哪里？**熵无法用温度计或气压计直接测量，但后两组 Maxwell 关系把熵对体积、压强的偏导 $(\partial S/\partial V)_T$、$(\partial S/\partial P)_T$ 精确翻译成了纯机械/热学可测的 $P$-$V$-$T$ 偏导**！凡是推不动的热力学证明，十有八九只需把难缠的熵偏导用 Maxwell 关系换掉即可豁然开朗。

### 4.2 响应函数的标准定义

实验中直接表征物质对加热、加压响应的五个二阶导数量（固定 $N$）定义为：

$$C_V \equiv T\left(\frac{\partial S}{\partial T}\right)_V = \left(\frac{\partial U}{\partial T}\right)_V, \qquad C_P \equiv T\left(\frac{\partial S}{\partial T}\right)_P = \left(\frac{\partial H}{\partial T}\right)_P,$$

$$\alpha \equiv \frac{1}{V}\left(\frac{\partial V}{\partial T}\right)_P, \qquad \kappa_T \equiv -\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_T, \qquad \kappa_S \equiv -\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_S.$$

它们分别是定容热容、定压热容、等压体胀系数、等温压缩率与绝热压缩率。下面用 Maxwell 关系把它们之间的刚性约束全部推出来。

### 4.3 推导一：内能对体积的偏导（热力学状态方程）与气体检验

在固定 $N$ 时对 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V$ 两边在恒温下对 $V$ 求偏导，再代入第 3 组 Maxwell 关系 $(\partial S/\partial V)_T = (\partial P/\partial T)_V$：

$$\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial S}{\partial V}\right)_T - P \implies \boxed{\;\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial P}{\partial T}\right)_V - P\;}$$

这个公式称为**热力学内能方程**，它在只知道物态方程 $P(T,V)$ 的情况下直接给出内能的体积依赖。立刻用两种气体检验：

- **理想气体**：物态方程 $P = \frac{N k_B T}{V}$，于是 $(\partial P/\partial T)_V = \frac{N k_B}{V}$，代入得

  $$\left(\frac{\partial U}{\partial V}\right)_T = T\cdot\frac{N k_B}{V} - \frac{N k_B T}{V} = 0.$$

  回看第 2 章：当初我们需要靠 Joule 自由膨胀实验来"经验地"假定理想气体内能只依赖温度；现在第二定律加 Maxwell 关系告诉我们，只要满足 $PV = N k_B T$，$U$ **必然**与 $V$ 无关——这是逻辑推论，而非独立假定！

- **van der Waals 气体**：取单粒子常数 $a, b \gt 0$，物态方程为

  $$P = \frac{N k_B T}{V - Nb} - a\frac{N^2}{V^2}.$$

  求偏导得 $(\partial P/\partial T)_V = \frac{N k_B}{V - Nb}$，代入热力学内能方程：

  $$\left(\frac{\partial U}{\partial V}\right)_T = T\cdot\frac{N k_B}{V - Nb} - \left(\frac{N k_B T}{V - Nb} - a\frac{N^2}{V^2}\right) = a\frac{N^2}{V^2} \gt 0.$$

  物理图像一目了然：代表硬核排斥体积的 $b$ 在内能偏导中**完全抵消**（硬球排斥只压缩可用空间，是纯粹的熵效应，不改变势能）；而代表分子间长程吸引的 $a$ 留了下来——等温膨胀把相互吸引的分子拉开，势能增加 $\Delta U = \int a N^2 V^{-2}\,\mathrm{d}V \gt 0$。因此在绝热自由膨胀（$U$ 守恒）中，势能升高必然吃掉分子动能，导致真实气体降温。

### 4.4 推导二：热容差 $C_P - C_V = TV\alpha^2/\kappa_T$

把熵看作 $(T,V)$ 的函数（固定 $N$），写全微分 $\mathrm{d}S = \left(\frac{\partial S}{\partial T}\right)_V \mathrm{d}T + \left(\frac{\partial S}{\partial V}\right)_T \mathrm{d}V$。两边在定压下对 $T$ 求偏导，再同乘 $T$：

$$C_P = T\left(\frac{\partial S}{\partial T}\right)_P = T\left(\frac{\partial S}{\partial T}\right)_V + T\left(\frac{\partial S}{\partial V}\right)_T \left(\frac{\partial V}{\partial T}\right)_P.$$

利用 $C_V = T(\partial S/\partial T)_V$ 以及第 3 组 Maxwell 关系 $(\partial S/\partial V)_T = (\partial P/\partial T)_V$：

$$C_P - C_V = T\left(\frac{\partial P}{\partial T}\right)_V \left(\frac{\partial V}{\partial T}\right)_P.$$

对状态方程 $P(T,V)$ 使用偏导循环恒等式（triple product rule）：

$$\left(\frac{\partial P}{\partial T}\right)_V \left(\frac{\partial T}{\partial V}\right)_P \left(\frac{\partial V}{\partial P}\right)_T = -1 \implies \left(\frac{\partial P}{\partial T}\right)_V = -\frac{(\partial V/\partial T)_P}{(\partial V/\partial P)_T} = \frac{\alpha}{\kappa_T}.$$

再代入 $(\partial V/\partial T)_P = V\alpha$，即得普适热容差公式：

$$\boxed{\;C_P - C_V = \frac{T V \alpha^2}{\kappa_T}\;}$$

这一恒等式蕴含三条深刻结论：

1. **普适不等式 $C_P \ge C_V$**：因为 $T \gt 0$、$V \gt 0$、$\alpha^2 \ge 0$，且力学稳定性要求 $\kappa_T \gt 0$（第 16 章将由凸性严格证明），所以对**一切**稳定热力学物质必有 $C_P \ge C_V$。即便液态水在 $0\text{–}4\,^\circ\mathrm{C}$ 之间反常收缩（$\alpha \lt 0$），因为公式里出现的是 $\alpha^2$，依然严格满足 $C_P \gt C_V$，仅在 $\alpha = 0$ 的最大密度点取等号。
2. **立即校验理想气体**：由 $V = N k_B T / P$ 得 $\alpha = 1/T$、$\kappa_T = 1/P$，代入得 $C_P - C_V = \frac{TV(1/T^2)}{1/P} = \frac{PV}{T} = N k_B$（Mayer 关系）。
3. **实验救星**：对固体和液体，升温时要想死死锁住体积不变需要上万大气压，直接测 $C_V$ 几乎不可能；实验只需测容易测的 $C_P, \alpha, \kappa_T$，再用上式反算出理论公式常给出的 $C_V$。

### 4.5 推导三：热容比与压缩率比 $C_P/C_V = \kappa_T/\kappa_S$

将体积看作 $(T,P)$ 的函数（固定 $N$），在定熵条件下对 $P$ 求偏导：

$$\left(\frac{\partial V}{\partial P}\right)_S = \left(\frac{\partial V}{\partial P}\right)_T + \left(\frac{\partial V}{\partial T}\right)_P \left(\frac{\partial T}{\partial P}\right)_S.$$

对 $(S,T,P)$ 用循环恒等式把 $(\partial T/\partial P)_S$ 换掉，再代入第 4 组 Maxwell 关系 $(\partial S/\partial P)_T = -(\partial V/\partial T)_P = -V\alpha$：

$$\left(\frac{\partial T}{\partial P}\right)_S = -\frac{(\partial S/\partial P)_T}{(\partial S/\partial T)_P} = -\frac{T}{C_P}\left(\frac{\partial S}{\partial P}\right)_T = \frac{T V \alpha}{C_P}.$$

代回上式，两边同除以 $-V$，立刻得到压缩率差公式：

$$\kappa_T - \kappa_S = \frac{T V \alpha^2}{C_P}.$$

结合 4.4 节已证的 $T V \alpha^2 = \kappa_T (C_P - C_V)$ 消去 $TV\alpha^2$：

$$\kappa_T - \kappa_S = \frac{\kappa_T(C_P - C_V)}{C_P} = \kappa_T - \kappa_T\frac{C_V}{C_P} \implies \boxed{\;\frac{C_P}{C_V} = \frac{\kappa_T}{\kappa_S}\;}$$

由于 $C_P \ge C_V$，立得 $\kappa_T \ge \kappa_S$（绝热压缩因伴随升温增压而比等温压缩更"硬"）。这一关系在声学里立竿见影：空气声速由绝热压缩率决定，$c_s = (\rho \kappa_S)^{-1/2} = \sqrt{\gamma / (\rho \kappa_T)}$（$\gamma \equiv C_P/C_V$），修正了 Newton 当年误用等温压缩率导致的 $18\%$ 偏差。

回头审视五个响应函数 $(C_P, C_V, \alpha, \kappa_T, \kappa_S)$：Maxwell 关系一口气消掉了两个自由度，只剩**三个独立响应函数**（例如 $C_P, \alpha, \kappa_T$）。无论对象是稀薄氦气、固态铁还是中子星核物质，只要处于宏观热平衡，就必须无条件服从这两条铁律。

## 5. 第一部分收官盘点：宏观热力学答不了的三个问题

至此，现象热力学（第 1–4 章）的逻辑大厦已经完全封顶。Einstein 曾高度评价热力学是"唯一一门我相信在基本概念适用范围内永远不会被推翻的普适物理理论"——恰恰因为它不依赖任何微观模型。但这份绝对的普适性也有其代价：**宏观热力学是一台只处理"输入–输出约束"的关系机器，却永远无法生成输入本身，也无法解释自身公理的来源**。收官之际，我们明确立下它回答不了的三个根本问题，作为后文全书的路线图路标：

1. **状态方程与热容的具体形式从哪来？**
   宏观热力学能从 $PV = Nk_B T$ 推出 $(\partial U/\partial V)_T = 0$ 与 $C_P - C_V = Nk_B$，却答不出**为什么**稀薄单原子气体服从 $PV = Nk_B T$ 且 $C_V = \frac{3}{2}Nk_B$；答不出为什么双原子分子的转动与振动自由度会在降温时逐级"冻结"；答不出为什么固体热容在高温趋近 $3Nk_B$（Dulong–Petit 定律）、低温却按 $T^3$ 衰减；也答不出 van der Waals 常数 $a, b$ 与分子间相互作用势的定量关系，更解释不了公式里那个 $k_B$ 究竟衡量着什么。
   *去向*：由**第二部分统计力学**（第 6–14 章，配分函数与量子统计）及**第四部分相互作用与相变**（第 22–24 章）正面作答；固体声子热容详见[凝聚态书第 2 章](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)。

2. **熵的绝对零点与物理本质是什么？**
   Clausius 的宏观定义 $\Delta S = \int \delta Q_{\text{rev}}/T$ 只规定了熵的**差值**，留下一个任意积分常数（甚至可依赖粒子数 $N$）。即使引入经验性的热力学第三定律（Nernst 定理：$T \to 0$ 时熵趋于与外参量无关的常数，通常取 $0$），宏观理论既说不清**为什么**绝对零度下熵必须消失（量子基态的非简并性），也说不清熵在物理上究竟在"数"什么，更无法处理混合熵引发的 Gibbs 佯谬。
   *去向*：由**第二部分**第 7 章（Boltzmann 熵 $S = k_B \ln\Gamma$）、第 9 章（Gibbs 佯谬与全同粒子计数）及第 11–12 章（von Neumann 熵与量子统计）揭示其微观本质。

3. **微观可逆力学怎么产生宏观不可逆熵增？**
   宏观第二定律宣告 $\Delta S_{\text{tot}} \ge 0$、热力学势单调滑向极小值，给出了鲜明的时间之箭。然而微观世界无论是经典哈密顿力学（时间反演 $t \to -t, \mathbf{p} \to -\mathbf{p}$ 不变，且相体积由刘维尔定理严格守恒）还是量子薛定谔演化（幺正算符 $e^{-i\hat H t/\hbar}$ 保信息），都完全时间对称！微观可逆方程如何涌现出宏观不可逆耗散（Loschmidt 反演佯谬与 Zermelo 回归佯谬）？孤立宏观系统凭什么一定会走向平衡态？宇宙又为何从低熵过去出发？
   *去向*：由**第三部分公理化与基础问题**（第 18 章各态历经与本征态热化假说 ETH、第 19 章不可逆性与时间之箭、第 20 章 Maxwell 妖与信息热力学）及**第五部分**第 26 章（Boltzmann $H$ 定理）直面解答。

## 小结

本章用三条主线收束了全部现象热力学：

- **广延性约束**：基本方程 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V + \mu\,\mathrm{d}N$ 与一次齐次性合推出 Euler 关系 $U = TS - PV + \mu N$ 和 Gibbs–Duhem 关系 $S\,\mathrm{d}T - V\,\mathrm{d}P + N\,\mathrm{d}\mu = 0$，导出 $G = \mu N$ 与 $\Phi_G = -PV$。
- **势函数与极值原理**：Legendre 变换构造出 $U, H, F, G, \Phi_G$ 五大热力学势，并由总熵增 $\mathrm{d}S_{\text{tot}} \ge 0$ 统一证明了各自在对应外部约束下的极小值判据。
- **Maxwell 机器**：二阶混合偏导对称性给出四组 Maxwell 关系，严格锁死了 $(\partial U/\partial V)_T = T(\partial P/\partial T)_V - P$、$C_P - C_V = TV\alpha^2/\kappa_T$ 与 $C_P/C_V = \kappa_T/\kappa_S$。

**通向下游与兄弟书的接口**：

- **与统计力学系综的一一对应**：第二部分的三大系综恰好对应本章的三个核心势——微正则系综给出 $S(U,V,N) = k_B \ln\Gamma$（第 7 章），正则系综给出 Helmholtz 自由能 $F(T,V,N) = -k_B T \ln Z$（第 8 章），巨正则系综给出巨势 $\Phi_G(T,V,\mu) = -k_B T \ln\mathcal{Z}$（第 10 章）。
- **与公理化热力学的呼应**：第 16 章将用 Callen 熵公设与凸函数理论重新审视 Legendre 变换，严格导出热力学稳定性条件（$C_V \gt 0, \kappa_T \gt 0$）。
- **与凝聚态与 QFT 的接口**：自由能 $F$ 与巨势 $\Phi_G$ 分别是[凝聚态书第 3 章](../../condensed-matter/docs/03-free-electron-gas.md)自由电子气与[第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md) Landau 相变理论的直接出发点；在[QFT 书路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)中，连通生成泛函 $W[J]$ 与有效作用量 $\Gamma[\phi]$ 之间的 Legendre 变换，正是自由能变换的场论翻版。

## 自检问题

**1.** 考虑单组分物质的两相共存（如固液或气液共存），平衡条件为两相温度、压强与化学势相等：$T_1 = T_2 = T$，$P_1 = P_2 = P$，$\mu_1(T,P) = \mu_2(T,P)$。请利用 Gibbs–Duhem 关系严格推导共存曲线斜率的 **Clausius–Clapeyron 方程** $\frac{\mathrm{d}P}{\mathrm{d}T} = \frac{L}{T\Delta V}$（其中 $L$ 为相变潜热），并解释为什么对冰施加高压反而会降低其熔点。

<details markdown="1"><summary>点击显示答案</summary>

对单组分均匀相，Gibbs–Duhem 关系为 $S\,\mathrm{d}T - V\,\mathrm{d}P + N\,\mathrm{d}\mu = 0$。两边除以粒子数 $N$，引入单粒子熵 $s = S/N$ 与单粒子体积 $v = V/N$，得

$$\mathrm{d}\mu = -s\,\mathrm{d}T + v\,\mathrm{d}P.$$

沿相图上的两相共存曲线移动无穷小步长 $(\mathrm{d}T, \mathrm{d}P)$ 时，两相始终保持平衡，故 $\mu_1(T,P) = \mu_2(T,P)$ 意味着 $\mathrm{d}\mu_1 = \mathrm{d}\mu_2$：

$$-s_1\,\mathrm{d}T + v_1\,\mathrm{d}P = -s_2\,\mathrm{d}T + v_2\,\mathrm{d}P.$$

移项整理得

$$\frac{\mathrm{d}P}{\mathrm{d}T} = \frac{s_2 - s_1}{v_2 - v_1} = \frac{\Delta S}{\Delta V},$$

其中 $\Delta S = N(s_2 - s_1)$、$\Delta V = N(v_2 - v_1)$ 为 $N$ 个粒子从相 1 转变为相 2 时的总熵变与总体积变。在恒温恒压下发生可逆相变时，系统吸收的相变潜热为 $L = \Delta H = T\Delta S$（因为 $\Delta G = \Delta H - T\Delta S = 0$），代入即得 Clausius–Clapeyron 方程：

$$\frac{\mathrm{d}P}{\mathrm{d}T} = \frac{L}{T\Delta V}.$$

**冰的熔点随压强降低的原因**：冰融化为液态水时吸热，$L \gt 0$；但由于冰的氢键四面体结构疏松，液态水密度大于冰，融化时体积收缩，$\Delta V = V_{\text{液}} - V_{\text{固}} \lt 0$。因此 $\mathrm{d}P/\mathrm{d}T \lt 0$，即增大压强（$\mathrm{d}P \gt 0$）必然导致共存熔点下降（$\mathrm{d}T \lt 0$）。

</details>

**2.** 设一封闭系统只与温度恒为 $T_0$ 的大热源交换热量，系统经历某一（可能不可逆的）过程，初末态温度均等于 $T_0$。
(a) 由热力学第一定律与 Clausius 不等式严格证明：系统对外所做的总功 $W$ 满足 $W \le -\Delta F$，并指出等号成立的条件；
(b) 若系统同时置于压强恒为 $P_0$ 的大气环境中（初末态压强均为 $P_0$），将总功拆为对抗大气的膨胀功 $P_0\Delta V$ 与其他有用功 $W_{\text{other}}$（如电池电功），证明 $W_{\text{other}} \le -\Delta G$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 设系统从温度为 $T_0$ 的热源吸收总热量 $Q$，对外做总功 $W$。由热力学第一定律，

$$\Delta U = Q - W \implies W = Q - \Delta U.$$

对"系统 + 热源"整体应用第二定律（等价于 Clausius 不等式），热源熵变为 $\Delta S_{\text{res}} = -Q/T_0$，总熵增要求

$$\Delta S_{\text{tot}} = \Delta S + \Delta S_{\text{res}} = \Delta S - \frac{Q}{T_0} \ge 0 \implies Q \le T_0 \Delta S.$$

将此不等式代入 $W = Q - \Delta U$：

$$W \le T_0 \Delta S - \Delta U = -(\Delta U - T_0 \Delta S).$$

因为系统初末态温度均为 $T_0$，Helmholtz 自由能的变化恰好是 $\Delta F = (U_f - T_0 S_f) - (U_i - T_0 S_i) = \Delta U - T_0 \Delta S$，故得

$$W \le -\Delta F.$$

等号成立的充要条件是 $\Delta S_{\text{tot}} = 0$，即整个过程为**可逆等温过程**。这说明 $-\Delta F$ 是等温过程中能从系统提取的**最大总功**。

**(b)** 当系统同时面对恒定外界压强 $P_0$ 时，体积变化 $\Delta V$ 对抗大气所做的膨胀功为 $W_{\text{exp}} = \int P_0\,\mathrm{d}V = P_0 \Delta V$，总功写为 $W = P_0 \Delta V + W_{\text{other}}$。代入 (a) 的结论：

$$P_0 \Delta V + W_{\text{other}} \le -(\Delta U - T_0 \Delta S) \implies W_{\text{other}} \le -(\Delta U - T_0 \Delta S + P_0 \Delta V).$$

因初末态均满足 $T = T_0$、$P = P_0$，右端括号内恰好是 Gibbs 自由能变 $\Delta G = \Delta(U - TS + PV) = \Delta U - T_0 \Delta S + P_0 \Delta V$，于是

$$W_{\text{other}} \le -\Delta G.$$

这正是电化学电池（恒温恒压下最大输出电功等于 $-\Delta G$）与生物 ATP 水解做功的热力学基础；若无非膨胀功（$W_{\text{other}} = 0$），上式退化为自发过程判据 $\Delta G \le 0$。

</details>

**3.** 考虑单原子 van der Waals 气体，物态方程为 $P = \frac{Nk_B T}{V - Nb} - a\frac{N^2}{V^2}$（$a,b \gt 0$ 为单粒子常数），已知其在稀疏极限 $V \to \infty$ 下的定容热容为常数 $C_V^{(0)} = \frac{3}{2}Nk_B$。
(a) 用 Maxwell 关系证明 $C_V$ 与体积 $V$ 无关，从而对一切体积均有 $C_V = \frac{3}{2}Nk_B$；
(b) 积分求出内能 $U(T,V,N)$ 与熵 $S(T,V,N)$（固定 $N$，保留仅依赖 $N$ 的积分常数）；
(c) 计算热容差 $C_P - C_V$，验证 $a = 0$ 时的极限，并分析趋近临界点（$(\partial P/\partial V)_T \to 0^-$）时 $C_P$ 的行为。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 利用二阶混合偏导对称性与第 4.3 节已证的热力学内能方程：

$$\left(\frac{\partial C_V}{\partial V}\right)_T = \frac{\partial}{\partial V}\left(\frac{\partial U}{\partial T}\right)_V = \frac{\partial}{\partial T}\left(\frac{\partial U}{\partial V}\right)_T = \frac{\partial}{\partial T}\left[T\left(\frac{\partial P}{\partial T}\right)_V - P\right] = T\left(\frac{\partial^2 P}{\partial T^2}\right)_V.$$

对 van der Waals 气体，$P(T,V)$ 是 $T$ 的一次线性函数，故 $\left(\frac{\partial^2 P}{\partial T^2}\right)_V = 0$，即 $\left(\frac{\partial C_V}{\partial V}\right)_T = 0$。结合边界条件 $\lim_{V\to\infty} C_V = \frac{3}{2}Nk_B$，得对任意体积恒有 $C_V = \frac{3}{2}Nk_B$。

**(b)** 固定 $N$ 时，由 $\left(\frac{\partial U}{\partial T}\right)_V = \frac{3}{2}Nk_B$ 与 4.3 节算出的 $\left(\frac{\partial U}{\partial V}\right)_T = a\frac{N^2}{V^2}$，写全微分

$$\mathrm{d}U = \frac{3}{2}Nk_B\,\mathrm{d}T + a\frac{N^2}{V^2}\,\mathrm{d}V \implies U(T,V,N) = \frac{3}{2}N k_B T - a\frac{N^2}{V} + U_0(N).$$

对于熵 $S$，利用 $\left(\frac{\partial S}{\partial T}\right)_V = \frac{C_V}{T}$ 与第 3 组 Maxwell 关系 $\left(\frac{\partial S}{\partial V}\right)_T = \left(\frac{\partial P}{\partial T}\right)_V = \frac{N k_B}{V - Nb}$：

$$\mathrm{d}S = \frac{3}{2}N k_B \frac{\mathrm{d}T}{T} + \frac{N k_B}{V - Nb}\,\mathrm{d}V \implies S(T,V,N) = N k_B \ln\!\left[T^{3/2}(V - Nb)\right] + S_0(N).$$

注意一个精妙的分离：吸引力常数 $a$ 只进入内能 $U$、不进熵 $S$；排斥体积常数 $b$ 只进入熵 $S$、不进内能 $U$。

**(c)** 将 4.4 节的 $C_P - C_V = \frac{TV\alpha^2}{\kappa_T}$ 改写成直接用 $P(T,V)$ 偏导表示的形式：由 $\frac{\alpha}{\kappa_T} = \left(\frac{\partial P}{\partial T}\right)_V$ 与 $V\alpha = -\frac{(\partial P/\partial T)_V}{(\partial P/\partial V)_T}$，得

$$C_P - C_V = -T\frac{\left[(\partial P/\partial T)_V\right]^2}{(\partial P/\partial V)_T}.$$

算出两个偏导：

$$\left(\frac{\partial P}{\partial T}\right)_V = \frac{N k_B}{V - Nb}, \qquad \left(\frac{\partial P}{\partial V}\right)_T = -\frac{N k_B T}{(V - Nb)^2} + \frac{2a N^2}{V^3}.$$

代入化简：

$$C_P - C_V = \frac{T \cdot \frac{N^2 k_B^2}{(V - Nb)^2}}{\frac{N k_B T}{(V - Nb)^2} - \frac{2a N^2}{V^3}} = \frac{N k_B}{1 - \frac{2a N (V - Nb)^2}{k_B T V^3}}.$$

检验：$a = 0$ 时（即便硬核排斥 $b \ne 0$），$C_P - C_V = N k_B$，退化为 Mayer 关系（因为定容分子间距平移常数 $Nb$ 不影响膨胀功 $\mathrm{d}V$）。当 $a \gt 0$ 时，在力学稳定区分母满足 $0 \lt 1 - \frac{2aN(V-Nb)^2}{k_B T V^3} \lt 1$，故 $C_P - C_V \gt N k_B$。趋近气液临界点时（$V_c = 3Nb,\, k_B T_c = \frac{8a}{27b}$），$\left(\frac{\partial P}{\partial V}\right)_T \to 0^-$，分母趋于 $0^+$，于是 $C_P \to +\infty$ 发散，而 $C_V = \frac{3}{2}Nk_B$ 保持有限（反映临界点附近微小加热即可引起巨大密度涨落与体积膨胀）。

</details>

**4.** 气体经多孔塞作绝热稳定节流（Joule–Thomson 膨胀），前后态的**焓 $H$ 守恒**。定义 Joule–Thomson 系数 $\mu_{\text{JT}} \equiv \left(\frac{\partial T}{\partial P}\right)_H$。
(a) 用全微分与 Maxwell 关系严格证明 $\mu_{\text{JT}} = \frac{V}{C_P}(T\alpha - 1)$；
(b) 检验理想气体的 $\mu_{\text{JT}}$，并对稀薄 van der Waals 气体保留到 $1/v$ 一阶修正，求出低密度下的**反转温度** $T_{\text{inv}} = \frac{2a}{k_B b}$ 并解释其物理意义。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 对函数 $H(T,P)$（固定 $N$）应用偏导循环恒等式：

$$\mu_{\text{JT}} = \left(\frac{\partial T}{\partial P}\right)_H = -\frac{(\partial H/\partial P)_T}{(\partial H/\partial T)_P} = -\frac{1}{C_P}\left(\frac{\partial H}{\partial P}\right)_T.$$

对 $\mathrm{d}H = T\,\mathrm{d}S + V\,\mathrm{d}P$ 在恒温下对 $P$ 求偏导，再用第 4 组 Maxwell 关系 $\left(\frac{\partial S}{\partial P}\right)_T = -\left(\frac{\partial V}{\partial T}\right)_P = -V\alpha$：

$$\left(\frac{\partial H}{\partial P}\right)_T = T\left(\frac{\partial S}{\partial P}\right)_T + V = -T V \alpha + V = -V(T\alpha - 1).$$

代入 $\mu_{\text{JT}}$ 的表达式，立得

$$\mu_{\text{JT}} = \frac{V}{C_P}(T\alpha - 1).$$

**(b)** 对理想气体，$V = Nk_B T/P \implies \alpha = 1/T$，故 $T\alpha - 1 = 0$，$\mu_{\text{JT}} = 0$（理想气体节流前后温度不变，因为 $H = U + PV$ 只依赖 $T$）。

对稀薄 van der Waals 气体，引入单粒子体积 $v = V/N \gg b$，将状态方程改写为

$$P v = \frac{k_B T}{1 - b/v} - \frac{a}{v} \approx k_B T\left(1 + \frac{b}{v}\right) - \frac{a}{v} = k_B T + \frac{k_B T b - a}{v}.$$

在低密度一阶近似中把修正项里的 $v$ 用理想气体近似 $k_B T / P$ 替换，得

$$v \approx \frac{k_B T}{P} + b - \frac{a}{k_B T}.$$

由此计算 $T\left(\frac{\partial v}{\partial T}\right)_P - v$：

$$T\left(\frac{\partial v}{\partial T}\right)_P - v \approx T\left(\frac{k_B}{P} + \frac{a}{k_B T^2}\right) - \left(\frac{k_B T}{P} + b - \frac{a}{k_B T}\right) = \frac{2a}{k_B T} - b.$$

代入 $\mu_{\text{JT}} = \frac{N}{C_P}\left[T\left(\frac{\partial v}{\partial T}\right)_P - v\right]$ 得

$$\mu_{\text{JT}} \approx \frac{N}{C_P}\left(\frac{2a}{k_B T} - b\right).$$

令 $\mu_{\text{JT}} = 0$ 得低密度反转温度 $T_{\text{inv}} = \frac{2a}{k_B b}$。物理上，当 $T \lt T_{\text{inv}}$ 时分子吸引项 $a$ 占优，$\mu_{\text{JT}} \gt 0$，降压节流（$\Delta P \lt 0$）使气体降温（工业液化空气与氦气的核心步骤）；当 $T \gt T_{\text{inv}}$ 时硬核排斥项 $b$ 占优，$\mu_{\text{JT}} \lt 0$，降压节流反而使气体升温（这正是为什么液化氢气或氦气前必须先预冷到各自的反转温度以下）。

</details>

**5.** 热力学第三定律（Nernst 表述）指出：当 $T \to 0$ 时，系统的熵趋于与压强 $P$、体积 $V$ 无关的常数，因而在 $T \to 0$ 极限下 $\left(\frac{\partial S}{\partial P}\right)_T \to 0$ 且 $\left(\frac{\partial S}{\partial V}\right)_T \to 0$。
(a) 利用 Maxwell 关系证明：一切物质的等压体胀系数 $\alpha$ 与定容压力系数 $(\partial P/\partial T)_V$ 在 $T \to 0$ 时必趋于 $0$；
(b) 假设低温下系统熵具有幂律行为 $S(T,P) \simeq f(P)\,T^n$（$n \gt 0$，且 $f(P), f'(P)$ 有限非零），同时 $\kappa_T(0)$ 为有限正数。结合 $C_P - C_V = TV\alpha^2/\kappa_T$，求 $C_P - C_V$ 以及比值 $(C_P - C_V)/C_P$ 随温度 $T$ 趋于零的幂次，并给出 Debye 固体（$n = 3$）的具体标度。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由第 4 组与第 3 组 Maxwell 关系：

$$\alpha = \frac{1}{V}\left(\frac{\partial V}{\partial T}\right)_P = -\frac{1}{V}\left(\frac{\partial S}{\partial P}\right)_T \xrightarrow{T \to 0} 0,$$

$$\left(\frac{\partial P}{\partial T}\right)_V = \left(\frac{\partial S}{\partial V}\right)_T \xrightarrow{T \to 0} 0.$$

这就是绝对零度附近热膨胀必然"冻结"的严格热力学证明。

**(b)** 给定低温渐近形式 $S(T,P) \simeq f(P)\,T^n$（$n \gt 0$），直接计算定压热容与体胀系数：

$$C_P = T\left(\frac{\partial S}{\partial T}\right)_P \simeq n\,f(P)\,T^n \propto T^n,$$

$$\alpha = -\frac{1}{V}\left(\frac{\partial S}{\partial P}\right)_T \simeq -\frac{f'(P)}{V}\,T^n \propto T^n.$$

在 $T \to 0$ 时体积 $V \to V_0 \gt 0$、等温压缩率 $\kappa_T \to \kappa_T(0) \gt 0$ 均为有限常数，代入热容差公式：

$$C_P - C_V = \frac{T V \alpha^2}{\kappa_T} \simeq \frac{\left[f'(P)\right]^2}{V_0\,\kappa_T(0)}\,T^{2n+1} \propto T^{2n+1}.$$

由此得到相对热容差的低温标度：

$$\frac{C_P - C_V}{C_P} \propto \frac{T^{2n+1}}{T^n} = T^{n+1} \xrightarrow{T \to 0} 0.$$

这说明 $C_P - C_V$ 比 $C_P$ 和 $C_V$ 本身**高出整整 $n + 1$ 个幂次**趋于零，因此在极低温下 $C_P$ 与 $C_V$ 的差别完全可以忽略。

对于绝缘晶体的 Debye 声子模型，$S \propto (T/\Theta_D(P))^3$，即 $n = 3$，从而 $C_P \propto T^3$、$\alpha \propto T^3$，进而 $C_P - C_V \propto T^7$，相对差值 $(C_P - C_V)/C_P \propto T^4$（这也说明实验中测得的低温 $C_P$ 可直接与理论计算的声子 $C_V$ 比对）。

</details>

## 参考

- Daniel V. Schroeder, *An Introduction to Thermal Physics*, Chapter 5（Free Energy and Chemical Thermodynamics，重点 §5.1–5.3；化学势见 §3.5）。
- Herbert B. Callen, *Thermodynamics and an Introduction to Thermostatistics* (2nd ed.), Chapters 3, 5, 6, 7（Euler 关系、Legendre 变换、热力学势极值判据与 Maxwell 关系最系统的公理化处理）。
- R. K. Pathria & P. D. Beale, *Statistical Mechanics* (3rd/4th ed.), Chapter 1（现象热力学向统计力学的过渡与宏观理论的局限）。
- 仓库上游关联：[理论力学书第 9 章：哈密顿方程与 Poisson 括号](../../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md)（Legendre 变换的力学原型）。
- 仓库下游关联：本书第 7 章（微正则系综与 Boltzmann 熵）、第 8 章（正则系综与 $F = -k_B T \ln Z$）、第 10 章（巨正则系综与 $\Phi_G = -k_B T \ln\mathcal{Z}$）、第 16 章（Callen 公理化与稳定性）、第 18–20 章（平衡机制、时间之箭与信息热力学）；以及[凝聚态书第 2 章](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)、[第 3 章](../../condensed-matter/docs/03-free-electron-gas.md)、[第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)和[QFT 书路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)。
