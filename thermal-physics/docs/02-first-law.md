# 第一定律：功、热与内能

> **路线图位置**：第一部分（现象热力学）· 第 2 章
> **前置知识**：[第 1 章：热平衡与温度](01-thermal-equilibrium-temperature.md)、多元微积分（全微分与不恰当微分、隐函数求导）
> **学习目标**：理解绝热功的路径无关性如何操作性地定义态函数内能 $U$；掌握第一定律微分形式 $\mathrm{d}U = \delta Q + \delta W$ 与不恰当微分的本质；建立焓 $H$ 与热容 $C_V, C_P$ 的一般关系并导出 Mayer 公式；掌握准静态绝热方程及其几何意义；区分准静态绝热与不可逆绝热过程（焦耳自由膨胀与 Joule–Thomson 节流）。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**热力学第一定律并非机械能守恒的简单重述，而是借助“绝热功仅依赖初末态”这一经验事实操作性地定义了态函数内能 $U$，从而把宏观有序的做功（$\delta W$）与微观无序的传热（$\delta Q$）统一为同一守恒量的两条转移通道。**

## 2. 绝热壁、Joule 实验与内能的诞生

在纯宏观现象层面，我们不先验预设“分子动能与势能之和”，而是像第 1 章用热平衡定义温度那样，仅靠宏观可操作概念来确立能量守恒。

### 2.1 绝热壁与 Joule 实验

与第 1 章的**透热壁**相对，**绝热壁（adiabatic wall）**定义为：两平衡系统被绝热壁隔开时，改变一方的宏观参数不会对另一方的平衡态产生任何热学影响。完全由绝热壁包围的**绝热系统**不能通过温差交换热量，但外界仍可通过移动活塞、叶轮搅拌、通入电流或改变外场对其做功。

1843–1849 年，James Prescott Joule 通过落锤搅拌绝热水、压缩气体、电磁生热等系列实验测得热功当量（$1\text{ cal} \approx 4.184\text{ J}$），更重要的是确立了一条普遍经验规律：将任一绝热系统从初平衡态 $A$ 带到末平衡态 $B$，无论采用机械搅拌、压缩还是电加热，也不论过程是否准静态、是否可逆，外界所做的总功 $W_{\mathrm{ad}}(A \to B)$ **只取决于初态 $A$ 与末态 $B$，与具体路径无关**。（注：并非任意两态都能沿同一方向靠绝热功互达，例如叶轮搅拌只能使水温升高；反向差值取其相反数定义，这一方向性将在第 3 章由第二定律刻画。）

### 2.2 内能与热量的无循环定义

路径无关性立即保证：平衡态空间上存在一个单值的广延态函数——**内能（internal energy）** $U$（在相差任意参考常数的意义下唯一，不含系统整体平动动能与外场势能），满足：

$$\Delta U \equiv U(B) - U(A) = W_{\mathrm{ad}}(A \to B)$$

撤去绝热限制、允许系统经透热壁与外界接触后，一般过程 $A \to B$ 的外界做功 $W$ 通常不等于 $\Delta U$。我们把二者的差值**定义**为系统吸收的**热量（heat）** $Q \equiv \Delta U - W$，移项即得**热力学第一定律的积分形式**：

$$\boxed{\Delta U = Q + W}$$

这一定义链（绝热壁 $\to$ 绝热功路径无关 $\to$ 态函数 $U$ $\to$ 差值定义 $Q$）彻底避免了用热量表述第一定律、又用第一定律定义热量的循环论证。

## 3. 第一定律的微分形式：全微分与不恰当微分

本书采用如下**符号约定**：$Q \gt 0$ 为系统吸热，$W \gt 0$ 为外界对系统做功（凡令内能增加的能量流入均取正号）。对无穷小过程，第一定律写作：

$$\boxed{\mathrm{d}U = \delta Q + \delta W}$$

### 3.1 全微分 $\mathrm{d}U$ 与不恰当微分 $\delta Q, \delta W$

对粒子数 $N$ 固定的简单可压缩流体，平衡态由两个独立变量（如 $(T, V)$）唯一确定。由于 $U = U(T, V)$ 是态函数，$\mathrm{d}U$ 是**全微分（exact differential）**：

$$\mathrm{d}U = \left(\frac{\partial U}{\partial T}\right)_V \mathrm{d}T + \left(\frac{\partial U}{\partial V}\right)_T \mathrm{d}V$$

它等价于两条判据：沿任意闭合回路积分必为零（$\oint \mathrm{d}U = 0$），且混合偏导数对称：

$$\left[\frac{\partial}{\partial V}\left(\frac{\partial U}{\partial T}\right)_V\right]_T = \left[\frac{\partial}{\partial T}\left(\frac{\partial U}{\partial V}\right)_T\right]_V$$

相反，$\delta Q$ 与 $\delta W$ 是**不恰当微分（inexact differentials，又称一次 Pfaff 形式）**，不是任何态函数的微分，沿闭合回路一般非零：$\oint \delta W \neq 0$，$\oint \delta Q = -\oint \delta W \neq 0$（热机循环对外做功正源于此）。物理上，“系统含有多少热量”或“系统储存了多少功”均无意义：热与功只刻画能量**跨越边界的传递过程**，进入系统后即统一并入内能 $U$。

### 3.2 准静态功与非准静态功

若简单流体经历**准静态**过程（每一步无限缓慢，内部压强 $P$ 均匀且与外压平衡），外界对系统做的体积功为：

$$\delta W_{\mathrm{qs}} = -P\,\mathrm{d}V$$

压缩时 $\mathrm{d}V \lt 0$，外界做正功 $\delta W_{\mathrm{qs}} \gt 0$；膨胀时 $\mathrm{d}V \gt 0$，系统对外做功 $\delta W_{\mathrm{qs}} \lt 0$。在 $(P, V)$ 坐标下将 $\delta W_{\mathrm{qs}}$ 写作 $0\cdot \mathrm{d}P + (-P)\,\mathrm{d}V$，直接检验 Schwarz 判据即见其不恰当性：

$$\frac{\partial (0)}{\partial V} = 0 \neq \frac{\partial (-P)}{\partial P} = -1$$

几何上，$W_{\mathrm{qs}} = -\int_A^B P\,\mathrm{d}V$ 是 $P\text{-}V$ 图曲线下的带符号面积，显然依赖路径。若含其他广义位移 $X_i$ 与广义力 $Y_i$（如表面张力 $\sigma\,\mathrm{d}A$、磁场 $\mu_0 H\,\mathrm{d}M$、电势 $\phi\,\mathrm{d}q$），则 $\delta W_{\mathrm{qs}} = -P\,\mathrm{d}V + \sum_i Y_i\,\mathrm{d}X_i$。若过程**非准静态**（快速压缩、激波或黏滞摩擦），系统内部压强不均匀，不能用 $-P\,\mathrm{d}V$ 计算，而应写 $\delta W = -P_{\mathrm{ext}}\,\mathrm{d}V + \delta W_{\mathrm{diss}}$；即便如此，$\Delta U = Q + W$ 仍严格成立。

留给第 3 章的预告：尽管 $\delta Q$ 不恰当，但对可逆过程，乘以积分因子 $1/T$ 后 $\delta Q_{\mathrm{rev}}/T = \mathrm{d}S$ 将成为全微分。

## 4. 焓与热容：$C_P - C_V$ 的一般关系与 Mayer 公式

沿给定路径 $\alpha$ 的**热容**定义为 $C_\alpha \equiv (\delta Q / \mathrm{d}T)_\alpha$。因为 $\delta Q$ 依赖路径，热容必须指明加热条件，最常用的是**等容**与**等压**。

### 4.1 等容热容 $C_V$、焓 $H$ 与等压热容 $C_P$

等容过程（$\mathrm{d}V = 0$，无非体积功）中 $\delta W = 0$，故 $\delta Q_V = \mathrm{d}U$，得**等容热容**：

$$C_V \equiv \left(\frac{\delta Q}{\mathrm{d}T}\right)_V = \left(\frac{\partial U}{\partial T}\right)_V$$

等压加热时系统膨胀对外做功，$\delta Q_P = \mathrm{d}U + P\,\mathrm{d}V$。为把等压吸热写成态函数增量，定义广延态函数**焓（enthalpy）**：

$$\boxed{H \equiv U + PV}$$

取全微分得 $\mathrm{d}H = \mathrm{d}U + P\,\mathrm{d}V + V\,\mathrm{d}P$。对仅含体积功的准静态过程，$\mathrm{d}H = \delta Q + V\,\mathrm{d}P$（且对任意初末压均等于恒定外压 $P$、无非体积功的等压过程——即便内部含不可逆化学反应——亦有 $\Delta H = \Delta U + P\Delta V = Q_P$）。于是 $\mathrm{d}P = 0$ 时立得**等压热容**：

$$C_P \equiv \left(\frac{\delta Q}{\mathrm{d}T}\right)_P = \left(\frac{\partial H}{\partial T}\right)_P$$

物理上，$H = U + PV$ 是在恒定环境压强 $P$ 下“凭空造出该系统”所需的总能量（内能 $U$ 加排开环境腾出体积的功 $PV$）；数学上，它是 $U$ 对 $(V, -P)$ 的第一次 Legendre 变换（第 4 章系统展开）。

### 4.2 一般关系 $C_P - C_V$ 与理想气体 Mayer 关系

将 $U = U(T, V)$ 的全微分代入准静态热吸收式 $\delta Q = \mathrm{d}U + P\,\mathrm{d}V$：

$$\delta Q = \left(\frac{\partial U}{\partial T}\right)_V \mathrm{d}T + \left[P + \left(\frac{\partial U}{\partial V}\right)_T\right]\mathrm{d}V$$

沿等压线将 $V$ 视作 $V(T, P)$，恒压下 $\mathrm{d}V = (\partial V/\partial T)_P\,\mathrm{d}T$。代入并除以 $\mathrm{d}T$，即得对**任意**简单可压缩系统普遍成立的恒等式：

$$\boxed{C_P - C_V = \left[P + \left(\frac{\partial U}{\partial V}\right)_T\right]\left(\frac{\partial V}{\partial T}\right)_P}$$

右侧括号内两项物理分工明确：$P(\partial V/\partial T)_P$ 是等压膨胀克服外压对外做功所多消耗的热量；$(\partial U/\partial V)_T (\partial V/\partial T)_P$ 是膨胀拉大分子间距、克服分子间吸引势能（**内压强** $\pi_T \equiv (\partial U/\partial V)_T$）所多消耗的热量。单靠第一定律无法从状态方程 $P(T, V)$ 推出 $(\partial U/\partial V)_T$，这要等第 4 章用 Maxwell 关系证明 $(\partial U/\partial V)_T = T(\partial P/\partial T)_V - P$ 后才能打通。

对于由 $N$ 个粒子组成的经典理想气体，分子间无相互作用，满足 $PV = N k_B T$ 与焦耳定律 $U = U(T)$（即 $(\partial U/\partial V)_T = 0$）。由 $(\partial V/\partial T)_P = N k_B / P$ 代入普遍关系，立得 **Mayer 关系**：

$$\boxed{C_P - C_V = P \cdot \frac{N k_B}{P} = N k_B}$$

（按化学摩尔数 $n = N/N_A$ 与 $R = N_A k_B$ 记则写为 $C_P - C_V = nR$。）第 9 章能量均分定理将表明，具有 $f$ 个经典二次自由度的理想气体满足 $U = \frac{f}{2} N k_B T$，故 $C_V = \frac{f}{2} N k_B$、$C_P = \frac{f+2}{2} N k_B$，**绝热指数** $\gamma \equiv C_P / C_V = 1 + 2/f \gt 1$（单原子 $\gamma = 5/3$，常温双原子 $\gamma = 7/5$）。

## 5. 准静态绝热过程：Poisson 方程与斜率比较

本节要求过程同时满足**绝热（$\delta Q = 0$）与准静态（$\delta W = -P\,\mathrm{d}V$）**两个前提，缺一不可。

### 5.1 理想气体绝热方程

设理想气体在所考虑温区内 $C_V$ 为常数（$\mathrm{d}U = C_V\,\mathrm{d}T$）。由第一定律与 $PV = N k_B T$：

$$0 = \delta Q = C_V\,\mathrm{d}T + \frac{N k_B T}{V}\,\mathrm{d}V$$

同除以 $C_V T$，利用 Mayer 关系 $N k_B / C_V = (C_P - C_V)/C_V = \gamma - 1$，得：

$$\frac{\mathrm{d}T}{T} + (\gamma - 1)\frac{\mathrm{d}V}{V} = 0$$

积分并结合状态方程 $T = PV/(N k_B)$ 消元，得到理想气体准静态绝热方程（**Poisson 方程**）：

$$\boxed{T V^{\gamma - 1} = \mathrm{const}, \qquad P V^\gamma = \mathrm{const}, \qquad T^\gamma P^{1-\gamma} = \mathrm{const}}$$

此时外界做功全部转化为内能增量：

$$W_{\mathrm{ad}} = \Delta U = C_V(T_2 - T_1) = \frac{N k_B}{\gamma - 1}(T_2 - T_1) = \frac{P_2 V_2 - P_1 V_1}{\gamma - 1}$$

### 5.2 绝热线与等温线的斜率对比

在 $P\text{-}V$ 图任一点 $(P, V)$ 处，等温线（$PV = \mathrm{const}$）斜率为 $(\partial P/\partial V)_T = -P/V$，而准静态绝热线（$PV^\gamma = \mathrm{const}$）斜率为 $(\partial P/\partial V)_{\mathrm{ad}} = -\gamma P/V$，两者之比为：

$$\frac{(\partial P/\partial V)_{\mathrm{ad}}}{(\partial P/\partial V)_T} = \gamma \gt 1$$

因此**在交点处绝热线总是比等温线更陡**：绝热压缩时外界做功全留作内能使温度升高，热运动压强叠加密度增大导致压强急升；绝热膨胀时系统靠耗尽内能对外做功而降温，压强急跌。声波在气体中的压缩–稀疏振荡极快、来不及热传导，属绝热过程而非等温过程，由此 Laplace 将 Newton 等温声速修正为 $c_s = \sqrt{(\partial P/\partial \rho)_{\mathrm{ad}}} = \sqrt{\gamma P/\rho} = \sqrt{\gamma k_B T / m}$。

## 6. 不可逆绝热过程：焦耳自由膨胀与 Joule–Thomson 节流

把“绝热”等同于“$P V^\gamma = \mathrm{const}$”是常见误区。以下两个经典的**不可逆、非准静态绝热过程**既展示第一定律超越准静态假设的威力，也是探测实际气体分子间作用力的关键手段。

### 6.1 焦耳自由膨胀（Joule Free Expansion）

刚性绝热容器用隔板分为体积 $V_1$ 与 $V_2 - V_1$ 两室，左室装平衡态 $(T_1, V_1)$ 气体，右室为真空。突然抽去隔板，气体剧烈涌入右室并经激波、湍流耗散后，在总体积 $V_2 \gt V_1$ 中重新平衡于 $(T_2, V_2)$。

因容器绝热（$Q = 0$）且壁刚性、面向真空膨胀无外力做功（$W = 0$），第一定律直接给出**等内能过程**：

$$\Delta U = Q + W = 0 \implies U(T_2, V_2) = U(T_1, V_1)$$

过程中气体密度和速度剧烈不均，系统压强 $P$ 无定义，$\delta W = -P\,\mathrm{d}V$ 失效，故 $P V^\gamma = \mathrm{const}$ 完全不适用（第 3 章将指出 $PV^\gamma = \mathrm{const}$ 实为**等熵**过程，而自由膨胀伴随熵增 $\Delta S = N k_B \ln(V_2/V_1) \gt 0$）。

- **理想气体**：焦耳 1845 年实验发现自由膨胀前后水浴温度几乎不变，由此建立理想气体经验律 $U = U(T)$，即 $(\partial U/\partial V)_T = 0$，故 $\Delta T = 0$。
- **实际气体**：定义**焦耳系数** $\mu_J \equiv (\partial T/\partial V)_U$。由 $\mathrm{d}U = C_V\,\mathrm{d}T + (\partial U/\partial V)_T\,\mathrm{d}V = 0$ 得：

$$\mu_J \equiv \left(\frac{\partial T}{\partial V}\right)_U = -\frac{1}{C_V}\left(\frac{\partial U}{\partial V}\right)_T$$

实际气体分子间存在长程吸引势能（如 van der Waals 气体 $(\partial U/\partial V)_T = a N^2 / V^2 \gt 0$），自由膨胀增大分子间距会增加势能，在总内能守恒下必然扣除分子热动能，导致**降温**（$\mu_J \lt 0, \Delta T \lt 0$）。但因水浴热容远大于气体，焦耳实验难以测准这一微小温降。

### 6.2 Joule–Thomson 节流过程（Throttling Process）

1852 年，Joule 与 William Thomson 改用稳态流动实验克服热容灵敏度限制：让气体在绝热管道中缓慢持续地压过多孔塞（或节流阀），上游恒压 $P_1$，下游恒压 $P_2$（$P_1 \gt P_2$）。气体穿过狭窄孔道因黏滞摩擦产生不可逆压降。

追踪粒子数固定的气团（上游体积 $V_1$、温度 $T_1$，下游体积 $V_2$、温度 $T_2$）：管道绝热故 $Q = 0$；上游后续气体恒压推进对其做功 $W_1 = +P_1 V_1$；下游该气团推开前方气体，外界对其做功 $W_2 = -P_2 V_2$。在缓慢稳态流动下忽略宏观动能变化，总功 $W = P_1 V_1 - P_2 V_2$。代入第一定律 $U_2 - U_1 = P_1 V_1 - P_2 V_2$，移项得节流过程的守恒律——**等焓过程**：

$$\boxed{U_1 + P_1 V_1 = U_2 + P_2 V_2 \iff H_1 = H_2}$$

定义**Joule–Thomson 系数** $\mu_{\mathrm{JT}} \equiv (\partial T/\partial P)_H$，由 $\mathrm{d}H = C_P\,\mathrm{d}T + (\partial H/\partial P)_T\,\mathrm{d}P = 0$ 得：

$$\mu_{\mathrm{JT}} \equiv \left(\frac{\partial T}{\partial P}\right)_H = -\frac{1}{C_P}\left(\frac{\partial H}{\partial P}\right)_T$$

- **理想气体**：$H = U(T) + N k_B T$ 仅依赖 $T$，故 $(\partial H/\partial P)_T = 0 \implies \mu_{\mathrm{JT}} = 0$，节流后温度不变。
- **实际气体**：$\Delta H = \Delta U + \Delta(PV) = 0$ 存在两项竞争——膨胀克服分子间吸引势能倾向**降温**，而在高温或高压下分子硬核排斥使 $P_1 V_1 \gt P_2 V_2$（外界净做正功 $W \gt 0$）倾向**升温**。因此存在**反转温度** $T_{\mathrm{inv}}$：当 $T \lt T_{\mathrm{inv}}$ 时 $\mu_{\mathrm{JT}} \gt 0$，降压节流（$\Delta P \lt 0$）**制冷**（$\Delta T \lt 0$）；当 $T \gt T_{\mathrm{inv}}$ 时 $\mu_{\mathrm{JT}} \lt 0$，降压节流反而**升温**（$\Delta T \gt 0$）。室温下氮、氧低于反转温度可直接节流液化（Linde 工艺），而氢（最高反转温度约 $202\text{ K}$）与氦（约 $40\text{ K}$）须先预冷至反转温度以下。第 4 章将由 Maxwell 关系证明 $\mu_{\mathrm{JT}} = \frac{1}{C_P}[T(\partial V/\partial T)_P - V]$，从而单靠状态方程即可求得反转曲线。

### 6.3 四类典型过程对照

| 过程类型 | 准静态/可逆性 | 热与功特征 | 守恒量/方程（理想气体） | 温度变化（膨胀/降压） |
| :--- | :--- | :--- | :--- | :--- |
| 准静态等温膨胀 | 准静态、可逆 | $Q = -W = N k_B T \ln(V_2/V_1)$ | $PV = \mathrm{const}$ | $\Delta T = 0$ |
| 准静态绝热膨胀 | 准静态、可逆 | $Q = 0,\; W = \Delta U = -\int P\,\mathrm{d}V$ | $PV^\gamma = \mathrm{const},\; TV^{\gamma-1} = \mathrm{const}$ | 显著降温（$\Delta T \lt 0$） |
| 焦耳自由膨胀 | 非准静态、不可逆 | $Q = 0,\; W = 0$ | $U_1 = U_2$ | 理想气体 $\Delta T = 0$；实际气体通常 $\Delta T \lt 0$ |
| Joule–Thomson 节流 | 非准静态、不可逆 | $Q = 0,\; W = P_1 V_1 - P_2 V_2$ | $H_1 = H_2$ | 理想气体 $\Delta T = 0$；实际气体视 $T \lt T_{\mathrm{inv}}$ 或 $T \gt T_{\mathrm{inv}}$ |

## 小结

本章逻辑主线：绝热功路径无关性 $\to$ 态函数内能 $U$ $\to$ 第一定律 $\mathrm{d}U = \delta Q + \delta W$（全微分与不恰当微分之分）$\to$ 焓 $H = U + PV$、热容差 $C_P - C_V = [P + (\partial U/\partial V)_T](\partial V/\partial T)_P$ 及理想气体 Mayer 关系 $C_P - C_V = N k_B$ $\to$ 准静态绝热（$PV^\gamma = \mathrm{const}$）与不可逆绝热（自由膨胀 $U=\mathrm{const}$、节流 $H=\mathrm{const}$）。

**第一定律回答不了的三个问题（通向下游接口）**：（1）为何机械功可全部变为内能而反向过程不能自发发生？（第 3 章第二定律与熵）；（2）$(\partial U/\partial V)_T$ 与 $(\partial H/\partial P)_T$ 如何由状态方程 $P(T, V)$ 决定？（第 4 章 Maxwell 关系）；（3）热容具体数值的微观起源，以及低温下固体 $C_V \propto T^3$、金属电子 $C_V \propto T$ 为何违背经典均分？（第 9 章能量均分及其失败、第 12 章量子统计，及凝聚态书[晶格振动与声子](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)与[自由电子气](../../condensed-matter/docs/03-free-electron-gas.md)）。

## 自检问题

**1.** 装有 $N$ 个单原子理想气体粒子（$U = \frac{3}{2} N k_B T$）的系统从 $(P_1, V_1)$ 经两条准静态路径到达 $(P_2, V_2)$：路径 A 先等容至 $(P_2, V_1)$ 再等压至 $(P_2, V_2)$；路径 B 先等压至 $(P_1, V_2)$ 再等容至 $(P_2, V_2)$。分别求两路径的 $\Delta U, W, Q$，验证 $\Delta U_A = \Delta U_B$，并给出 $Q_A - Q_B$ 的几何意义。

<details markdown="1"><summary>点击显示答案</summary>

由 $PV = N k_B T$ 得 $U = \frac{3}{2} PV$，故无论哪条路径，内能增量相同：

$$\Delta U_A = \Delta U_B = \frac{3}{2}(P_2 V_2 - P_1 V_1)$$

- **路径 A**：等容段 $W_{A1} = 0$，等压段 $W_{A2} = -P_2(V_2 - V_1)$，故 $W_A = -P_2(V_2 - V_1)$，吸热为：

$$Q_A = \Delta U_A - W_A = \frac{3}{2}(P_2 V_2 - P_1 V_1) + P_2(V_2 - V_1) = \frac{5}{2} P_2 V_2 - P_2 V_1 - \frac{3}{2} P_1 V_1$$

- **路径 B**：等压段 $W_{B1} = -P_1(V_2 - V_1)$，等容段 $W_{B2} = 0$，故 $W_B = -P_1(V_2 - V_1)$，吸热为：

$$Q_B = \Delta U_B - W_B = \frac{3}{2}(P_2 V_2 - P_1 V_1) + P_1(V_2 - V_1) = \frac{3}{2} P_2 V_2 + P_1 V_2 - \frac{5}{2} P_1 V_1$$

作差得 $Q_A - Q_B = -(W_A - W_B) = (P_2 - P_1)(V_2 - V_1)$。只要 $P_2 \neq P_1$ 且 $V_2 \neq V_1$，即有 $Q_A \neq Q_B$、$W_A \neq W_B$，印证其路径依赖性；差值恰好等于两路径在 $P\text{-}V$ 图上围成的矩形面积（即沿闭合回路 $A \cup (-B)$ 运动一周的净吸热与净对外做功）。

</details>

**2.** $N$ 粒子 van der Waals 气体满足 $P = \frac{N k_B T}{V - Nb} - \frac{a N^2}{V^2}$ 且 $(\partial U/\partial V)_T = \frac{a N^2}{V^2}$。利用本章公式推导 $C_P - C_V$ 的精确表达式，检验理想气体极限与低密度一阶修正，并指出临界点附近的特殊行为。

<details markdown="1"><summary>点击显示答案</summary>

第一项因子中分子间吸引项与内压强精确抵消：

$$P + \left(\frac{\partial U}{\partial V}\right)_T = \left(\frac{N k_B T}{V - Nb} - \frac{a N^2}{V^2}\right) + \frac{a N^2}{V^2} = \frac{N k_B T}{V - Nb}$$

利用隐函数偏导关系 $\left(\frac{\partial V}{\partial T}\right)_P = -\frac{(\partial P/\partial T)_V}{(\partial P/\partial V)_T}$，求得：

$$\left(\frac{\partial P}{\partial T}\right)_V = \frac{N k_B}{V - Nb}, \qquad \left(\frac{\partial P}{\partial V}\right)_T = -\frac{N k_B T}{(V - Nb)^2} + \frac{2 a N^2}{V^3}$$

代入后与第一项因子相乘，约去 $(V - Nb)$ 与 $N k_B T$，得精确表达式：

$$C_P - C_V = \frac{N k_B T}{V - Nb} \cdot \frac{N k_B (V - Nb)}{N k_B T - \frac{2 a N^2 (V - Nb)^2}{V^3}} = \frac{N k_B}{1 - \frac{2 a N (V - Nb)^2}{k_B T V^3}}$$

- **理想气体极限**：$a, b \to 0$ 时分母趋于 $1$，退化为 Mayer 关系 $C_P - C_V = N k_B$。
- **低密度一阶修正**（$n = N/V$ 满足 $nb \ll 1$ 且 $an/(k_B T) \ll 1$）：$(V - Nb)^2/V^3 \approx 1/V$，故 $C_P - C_V \approx N k_B\left(1 + \frac{2aN}{k_B T V}\right)$，一阶修正仅来自吸引参数 $a$。
- **临界点发散**：临界点满足 $(\partial P/\partial V)_T = 0$，即上式分母趋于零，导致 $C_P$ 在临界点发散（见第 24 章及[相变与临界现象](../../condensed-matter/docs/09-phase-transitions-criticality.md)）。

</details>

**3.** 对 $C_V$ 为常数的理想气体：（a）沿准静态绝热过程 $P V^\gamma = \mathrm{const}$ 直接积分 $W = -\int_{V_1}^{V_2} P\,\mathrm{d}V$，验证其等于 $\Delta U = C_V(T_2 - T_1)$；（b）求一般多方过程 $P V^n = \mathrm{const}$（$n \neq 1$）的热容 $C_n \equiv (\delta Q/\mathrm{d}T)_n$，讨论 $C_n \lt 0$ 的条件与物理意义。

<details markdown="1"><summary>点击显示答案</summary>

**（a）** 记 $P V^\gamma = K = P_1 V_1^\gamma = P_2 V_2^\gamma$，直接积分：

$$W = -\int_{V_1}^{V_2} K V^{-\gamma}\,\mathrm{d}V = \frac{K V_2^{1-\gamma} - K V_1^{1-\gamma}}{\gamma - 1} = \frac{P_2 V_2 - P_1 V_1}{\gamma - 1}$$

另一方面，由 $PV = N k_B T$ 与 $\gamma - 1 = N k_B / C_V$ 得 $\Delta U = C_V(T_2 - T_1) = \frac{N k_B}{\gamma - 1}(T_2 - T_1) = \frac{P_2 V_2 - P_1 V_1}{\gamma - 1}$，两者完全一致。

**（b）** 由 $P V^n = \mathrm{const}$ 与 $PV = N k_B T$ 消去 $P$ 得 $T V^{n-1} = \mathrm{const}$，取对数微分得 $\frac{\mathrm{d}V}{V} = -\frac{1}{n-1}\frac{\mathrm{d}T}{T}$。代入 $\delta Q = C_V\,\mathrm{d}T + N k_B T \frac{\mathrm{d}V}{V}$ 并利用 $N k_B = C_V(\gamma - 1)$：

$$C_n = C_V - \frac{N k_B}{n - 1} = C_V \frac{n - \gamma}{n - 1}$$

特例检验：$n = 0 \implies C_P$；$n \to \infty \implies C_V$；$n = \gamma \implies 0$；$n \to 1 \implies \lvert C_n \rvert \to \infty$。当 $1 \lt n \lt \gamma$ 时有 $C_n \lt 0$：路径斜率介于等温线与绝热线之间，气体膨胀时虽吸收热量（$\delta Q \gt 0$），但对外做功 $P\,\mathrm{d}V$ 超过吸热量，不得不消耗自身内能补足差额，从而“边吸热边降温”（$\mathrm{d}T \lt 0$）。

</details>

**4.** 重力场 $g$ 中处于流体静力平衡的干空气满足 $\mathrm{d}P/\mathrm{d}z = -\rho g = -m P g / (k_B T)$（$m$ 为平均分子质量）。设垂直对流空气团经历准静态绝热过程，用 $m, g, k_B, \gamma$ 推导干绝热温度递减率 $\Gamma_d \equiv -\mathrm{d}T/\mathrm{d}z$，并取双原子空气 $\gamma = 7/5$、摩尔质量 $M = N_A m \approx 29\text{ g/mol}$、$g \approx 9.8\text{ m/s}^2$、$R = N_A k_B \approx 8.314\text{ J/(mol}\cdot\text{K)}$ 估算其数值。

<details markdown="1"><summary>点击显示答案</summary>

由流体静力平衡得 $\frac{\mathrm{d}P}{P} = -\frac{m g}{k_B T}\,\mathrm{d}z$。对准静态绝热方程 $T^\gamma P^{1-\gamma} = \mathrm{const}$ 取对数微分，得：

$$\frac{\mathrm{d}T}{T} = \frac{\gamma - 1}{\gamma}\frac{\mathrm{d}P}{P}$$

两式联立，$T$ 恰好消去，得干绝热递减率：

$$\Gamma_d \equiv -\frac{\mathrm{d}T}{\mathrm{d}z} = \frac{\gamma - 1}{\gamma}\frac{m g}{k_B} = \frac{m g}{c_P}$$

其中 $c_P \equiv C_P / N = \frac{\gamma}{\gamma - 1} k_B$ 为单分子定压热容（物理意义：上升 $\mathrm{d}z$ 增加的重力势能 $m g\,\mathrm{d}z$ 等于单分子焓的减少量 $-c_P\,\mathrm{d}T$）。利用 $m/k_B = M/R$ 及 $(\gamma - 1)/\gamma = 2/7$ 代入估算：

$$\Gamma_d = \frac{2}{7} \times \frac{29 \times 10^{-3}\text{ kg/mol} \times 9.8\text{ m/s}^2}{8.314\text{ J/(mol}\cdot\text{K)}} \approx 9.77 \times 10^{-3}\text{ K/m} \approx 9.8\text{ K/km}$$

（实际对流层因水汽凝结放热，平均递减率约 $6.5\text{ K/km}$。）

</details>

**5.** 绝热汽缸中装有 $N$ 个理想气体粒子（绝热指数 $\gamma \gt 1$），初态 $(P_1, V_1, T_1)$。比较两种将压强增至 $P_2 \gt P_1$ 的绝热压缩：（a）准静态缓慢压缩至平衡压强 $P_2$；（b）突然压上重物使外压瞬间跃升为恒定值 $P_2$，经剧烈振荡耗散后静止于平衡压强 $P_2$。分别求末态温度 $T_{2a}$ 与 $T_{2b}$，严格证明 $T_{2b} \gt T_{2a}$，并解释多余内能的来源。

<details markdown="1"><summary>点击显示答案</summary>

记 $r \equiv P_2/P_1 \gt 1$ 及 $\alpha \equiv (\gamma - 1)/\gamma \in (0, 1)$。

- **（a）准静态绝热压缩**：由 $T^\gamma P^{1-\gamma} = \mathrm{const}$ 直接得 $T_{2a} = T_1 r^\alpha$。
- **（b）恒定外压 $P_2$ 突然压缩**：过程不可逆，$PV^\gamma = \mathrm{const}$ 失效，但第一定律仍成立。因 $Q = 0$、外压恒为 $P_2$，有 $W_b = -P_2(V_{2b} - V_1) = \Delta U_b = C_V(T_{2b} - T_1)$。代入 $C_V = \frac{N k_B}{\gamma - 1}$、$V_1 = \frac{N k_B T_1}{P_1}$ 与 $V_{2b} = \frac{N k_B T_{2b}}{P_2}$：

$$\frac{N k_B}{\gamma - 1}(T_{2b} - T_1) = -N k_B T_{2b} + N k_B T_1 \frac{P_2}{P_1}$$

消去 $N k_B$ 并合并 $T_{2b}$ 项，得 $T_{2b}\frac{\gamma}{\gamma - 1} = T_1\left(\frac{1}{\gamma - 1} + r\right)$，解出：

$$T_{2b} = T_1\left[\frac{1}{\gamma} + \frac{\gamma - 1}{\gamma} r\right] = T_1\left[(1 - \alpha)\cdot 1 + \alpha r\right]$$

**证明 $T_{2b} \gt T_{2a}$**：由加权算术–几何均值不等式（因 $0 \lt \alpha \lt 1$ 且 $r \neq 1$），有严格不等式：

$$(1 - \alpha)\cdot 1 + \alpha r \gt 1^{1-\alpha} r^\alpha = r^\alpha \implies T_{2b} \gt T_{2a}$$

（即使在突然降压膨胀 $0 \lt r \lt 1$ 时该严格不等式仍成立。）

**能量来源**：准静态压缩中外压从 $P_1$ 缓增至 $P_2$，而突然压缩全程以最大压强 $P_2$ 推动活塞，外界做的机械功显著更大；多出的功先激发出气体宏观振荡动能，随后经黏滞摩擦耗散为无序热运动，使末温与末态体积均高于可逆绝热压缩。

</details>

## 参考

- Daniel V. Schroeder, *An Introduction to Thermal Physics*, Chapter 1（1.4–1.6 节：热力学第一定律、压缩功、热容与焓）。
- Herbert B. Callen, *Thermodynamics and an Introduction to Thermostatistics* (2nd ed.), Chapter 1 & Chapter 3（内能公设、准静态功、热容与 Joule–Thomson 效应）。
- R. K. Pathria & Paul D. Beale, *Statistical Mechanics* (4th ed.), Chapter 1（现象热力学回顾与统计力学接口）。
- 本仓库上游与下游：[第 1 章：热平衡与温度](01-thermal-equilibrium-temperature.md)；第 3 章（第二定律与熵）；第 4 章（热力学势与 Maxwell 关系）；[凝聚态书第 2 章：晶格振动与声子](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)；[凝聚态书第 3 章：自由电子气](../../condensed-matter/docs/03-free-electron-gas.md)。
