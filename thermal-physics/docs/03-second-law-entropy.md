# 第二定律与熵：热机、Carnot 循环与态函数

> **路线图位置**：第 1 部分（现象热力学）· 第 3 章
> **前置知识**：[第 1 章：热平衡与温度](01-thermal-equilibrium-temperature.md)、[第 2 章：热力学第一定律](02-first-law.md)
> **学习目标**：理解热力学第二定律的物理必要性，掌握 Kelvin–Planck 表述与 Clausius 表述的严格逻辑等价性；推导 Carnot 定理并建立不依赖测温物质的绝对热力学温标；从 Clausius 不等式定义态函数熵 $S$ 与孤立系熵增原理；理解热力学基本方程 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V$ 的普适适用范围，以及 $1/T$ 作为 $\delta Q_{\mathrm{rev}}$ 积分因子的数学与物理含义。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**第一定律只约束能量的总量守恒而不区分过程的方向；第二定律以“禁止单热源全额做功”或“禁止热量自发从冷传热”钉死自然界的方向性，经 Carnot 定理与 Clausius 不等式提炼出普适绝对温标 $T$ 和态函数熵 $S$，最终把宏观不可逆性浓缩成一条几何判据：孤立系统的总熵永不减少。**

## 2. 方向性的缺失与第二定律的两种经典表述

热力学第一定律 $\mathrm{d}U = \delta Q + \delta W$（本书微分方程约定：$\delta Q \gt 0$ 为系统吸热，$\delta W \gt 0$ 为外界对系统做功；对简单可压缩系统，准静态体积功 $\delta W = -P\,\mathrm{d}V$）是一张严格的能量守恒账本，但它对时间方向完全盲视。以下过程均严格满足第一定律，却从未在宏观自然界自发发生：

- 静止在桌面上的木块自发变冷，并将减少的内能全部转化为向上的宏观动能；
- 热量自发地从低温物体流向高温物体，使冷者更冷、热者更热；
- 充满整个刚性容器的气体自发收缩到容器的左半边，右半边留下真空。

这些现象揭示了宏观过程存在固有的**不可逆性（irreversibility）**。在陈述第二定律前，先明确定义**可逆过程（reversible process）**：若系统沿某路径从初态 $A$ 变到末态 $B$ 后，存在某种方式能同时将系统与外界全部恢复到各自初态，而不在宇宙中留下任何净变化，则该过程称为可逆过程；否则称为不可逆过程。可逆过程必然是无摩擦、无有限温差传热、无自由膨胀等耗散的准静态过程。

历史上，物理学家用两条看似不同的经验法则概括自然界的方向性（以下在讨论循环装置时，均用正数 $Q_H \gt 0$、$Q_C \gt 0$、$W \gt 0$ 表示吸收/放出的热量大小与对外做功大小）：

1. **Kelvin–Planck（KP）表述**：不可能制造出一种循环热机，其唯一效果是从单一恒温热源吸热并将其全部转化为对外做的机械功（禁止“第二类永动机”）。
2. **Clausius（C）表述**：不可能制造出一种循环装置，其唯一效果是将热量从低温热源传递到高温热源，而不伴随其他变化（如外界输入功）。

两条表述中的“循环”与“唯一效果”缺一不可。例如，理想气体的等温膨胀确实把吸收的热量 $Q$ 全部转化为对外做功 $W$（因 $\Delta U = 0$），但它不是循环——气体的体积增大了，留下了状态的净改变，因此并不违背 KP 表述。

### Kelvin–Planck 表述与 Clausius 表述的严格等价证明

我们用反证法证明 $\text{KP} \iff \text{C}$，即证 $(\neg\text{C} \implies \neg\text{KP})$ 与 $(\neg\text{KP} \implies \neg\text{C})$：

**第一步（$\neg\text{C} \implies \neg\text{KP}$，即 $\text{KP} \implies \text{C}$）**：假设存在违背 Clausius 表述的“免功制冷机”$X$，每循环不消耗外界功，即可将热量 $Q_C \gt 0$ 从低温热源传至高温热源。再取一台工作于同一对热源之间的普通热机 $E$，调节其工作规模，使它每循环恰好向低温热源放热 $Q_C$，从高温热源吸热 $Q_H \gt Q_C$，并对外做正功 $W = Q_H - Q_C \gt 0$。将 $X$ 与 $E$ 捆绑为复合循环机 $(X+E)$：

- 低温热源的净热交换为 $Q_C - Q_C = 0$，相当于未与低温热源发生作用；
- 高温热源净放出热量 $Q_H - Q_C = W \gt 0$；
- 复合机净对外做功 $W \gt 0$。

于是 $(X+E)$ 成为一台只从单一高温热源吸热并全额做功的循环机，违背 KP 表述。

**第二步（$\neg\text{KP} \implies \neg\text{C}$，即 $\text{C} \implies \text{KP}$）**：假设存在违背 KP 表述的“单热源热机”$Y$，每循环从高温热源吸热 $Q \gt 0$ 并全额转化为功 $W = Q$。将这份功 $W$ 直接输入一台工作于该两热源间的普通制冷机 $F$，使其每循环从低温热源吸热 $Q_C \gt 0$，并由第一定律向高温热源放热 $Q_C + W = Q_C + Q$。将 $Y$ 与 $F$ 捆绑为复合循环机 $(Y+F)$：

- 外界净输入功为 $W - W = 0$；
- 低温热源净失去热量 $Q_C \gt 0$；
- 高温热源净吸收热量 $(Q_C + Q) - Q = Q_C \gt 0$。

于是 $(Y+F)$ 在不消耗外界功的前提下，将热量 $Q_C$ 从低温热源搬运到高温热源，违背 Clausius 表述。两步合起来即证 $\text{KP} \iff \text{C}$。

## 3. Carnot 循环、Carnot 定理与绝对热力学温标

在引入绝对温标之前，我们先用第 1 章的任意经验温标 $\theta$ 标记高温热源 $\theta_H$ 与低温热源 $\theta_C$（$\theta_H \gt \theta_C$），以避免循环论证。

### Carnot 循环与热机效率

工作在两个恒温热源 $\theta_H$、$\theta_C$ 之间的热机，每循环从高温热源吸热 $Q_H \gt 0$，向低温热源放热 $Q_C \gt 0$，由第一定律（循环 $\Delta U = 0$）对外净做功 $W = Q_H - Q_C$。定义**热机效率**为：

$$\eta \equiv \frac{W}{Q_H} = 1 - \frac{Q_C}{Q_H}$$

若一台热机在整个循环中只与这两个恒温热源接触且每一步都可逆，则吸热必在 $\theta_H$ 处等温可逆进行，放热必在 $\theta_C$ 处等温可逆进行（否则存在有限温差传热，不可逆），而两个等温段之间只能通过不换热的绝热可逆过程衔接。这便唯一确定了 **Carnot 循环**的四步结构：

1. **等温可逆膨胀**（温度 $\theta_H$）：工作物质从 $\theta_H$ 吸热 $Q_H \gt 0$；
2. **绝热可逆膨胀**（$\theta_H \to \theta_C$）：$\delta Q = 0$，温度降至 $\theta_C$；
3. **等温可逆压缩**（温度 $\theta_C$）：工作物质向 $\theta_C$ 放热 $Q_C \gt 0$；
4. **绝热可逆压缩**（$\theta_C \to \theta_H$）：$\delta Q = 0$，回到初态。

### Carnot 定理及其证明

**Carnot 定理**：
1. 工作于相同两恒温热源 $\theta_H$ 与 $\theta_C$ 之间的任意热机 $E$，其效率必不超过可逆热机 $R$ 的效率：$\eta_E \le \eta_R$；
2. 所有工作于相同两恒温热源之间的可逆热机效率完全相同，与工作物质的种类无关。

**证明**：设任意热机 $E$ 每循环从 $\theta_H$ 吸热 $Q_H$、向 $\theta_C$ 放热 $Q_C$、对外做功 $W_E = \eta_E Q_H$。取可逆热机 $R$ 并调节其工作物质份量，使其正转时每循环也从 $\theta_H$ 吸热 $Q_H$、向 $\theta_C$ 放热 $Q_{C,R}$、做功 $W_R = \eta_R Q_H$。因 $R$ 可逆，将其**反向运行**（作为制冷机）：外界输入功 $W_R$，它从 $\theta_C$ 吸热 $Q_{C,R}$，向 $\theta_H$ 放热 $Q_H$。

现将 $E$ 与反向运行的 $R$ 耦合为复合循环机。在一个复合循环中：

- 高温热源 $\theta_H$ 的净热交换为 $Q_H - Q_H = 0$；
- 复合机净对外做功 $W_{\mathrm{net}} = W_E - W_R = (\eta_E - \eta_R) Q_H$；
- 低温热源 $\theta_C$ 净放出的热量为 $Q_{C,R} - Q_C = (Q_H - W_R) - (Q_H - W_E) = (\eta_E - \eta_R) Q_H = W_{\mathrm{net}}$。

若 $\eta_E \gt \eta_R$，则 $W_{\mathrm{net}} \gt 0$，该复合循环机只从单一热源 $\theta_C$ 吸热并全额做功，违背 KP 表述！故必有：

$$\eta_E \le \eta_R$$

若 $E$ 本身也是可逆热机，只需互换 $E$ 与 $R$ 的角色，立得 $\eta_R \le \eta_E$，因此 $\eta_E = \eta_R$。定理证毕。

### 绝对热力学温标（Kelvin 温标）的建立

由 Carnot 定理，对工作在 $\theta_H$、$\theta_C$ 之间的任意可逆热机，热交换比值 $Q_C / Q_H = 1 - \eta_R$ 只依赖于两热源温度，而与工作物质无关，记作普适函数：

$$\frac{Q_C}{Q_H} = f(\theta_C, \theta_H)$$

现引入第三个中间热源 $\theta_2$（满足 $\theta_1 \gt \theta_2 \gt \theta_3$），把两台可逆 Carnot 热机串联：第一台在 $\theta_1$ 与 $\theta_2$ 间吸热 $Q_1$、放热 $Q_2$；第二台在 $\theta_2$ 与 $\theta_3$ 间恰好吸收这笔 $Q_2$，向 $\theta_3$ 放热 $Q_3$。串联整体构成一台工作在 $\theta_1$ 与 $\theta_3$ 之间的可逆循环机（$\theta_2$ 净换热为零），故满足函数方程：

$$f(\theta_3, \theta_1) = \frac{Q_3}{Q_1} = \frac{Q_3}{Q_2} \cdot \frac{Q_2}{Q_1} = f(\theta_3, \theta_2)\, f(\theta_2, \theta_1)$$

左端与中间温度 $\theta_2$ 无关，因此右端对 $\theta_2$ 的依赖必须完全抵消。任取一固定参考温度 $\theta_0$，令 $\phi(\theta) \equiv 1 / f(\theta_0, \theta)$（或直接解上述函数方程），立即得到变量分离形式：

$$f(\theta_C, \theta_H) = \frac{\phi(\theta_C)}{\phi(\theta_H)}$$

其中 $\phi(\theta) \gt 0$ 是严格单调递增的普适函数，仅差一个整体正比例常数。**Kelvin 定义绝对热力学温度** $T \equiv \phi(\theta)$，则对任意可逆 Carnot 循环恒有：

$$\boxed{\frac{Q_C}{Q_H} = \frac{T_C}{T_H}, \qquad \eta_{\mathrm{Carnot}} = 1 - \frac{T_C}{T_H}}$$

这个温标完全摆脱了任何具体测温物质（水银、气体、电阻）的性质，且自然给出了绝对零度 $T = 0$ 的概念：若存在 $T_C = 0$ 的热源，则 $\eta = 1$，单热源全额做功就会实现（实际上第三定律表明 $T=0$ 不可在有限步内达到）。固定比例常数的方法在历史上取水的三相点为 $T_{\mathrm{tp}} = 273.16\text{ K}$；2019 年 SI 新定义则直接规定 Boltzmann 常数精确值 $k_B = 1.380649 \times 10^{-23}\text{ J}\cdot\text{K}^{-1}$ 来锚定开尔文。

### 证明：绝对热力学温标与理想气体温标一致

由于 $Q_C / Q_H$ 与工作物质无关，我们可以选 $N$ 个分子的理想气体作为 Carnot 循环的工作物质，直接用理想气体温标 $T_{\mathrm{ig}}$（满足 $PV = N k_B T_{\mathrm{ig}}$ 且内能仅是温度的函数 $U = U(T_{\mathrm{ig}})$）计算 $Q_C / Q_H$：

1. **等温膨胀 $1 \to 2$**（恒温 $T_H^{\mathrm{ig}}$）：因 $\Delta U = 0$，吸热等于对外做功：

$$Q_H = \int_{V_1}^{V_2} P\,\mathrm{d}V = \int_{V_1}^{V_2} \frac{N k_B T_H^{\mathrm{ig}}}{V}\,\mathrm{d}V = N k_B T_H^{\mathrm{ig}} \ln \frac{V_2}{V_1}$$

2. **等温压缩 $3 \to 4$**（恒温 $T_C^{\mathrm{ig}}$）：同理，向低温热源放出的热量为：

$$Q_C = -\int_{V_3}^{V_4} P\,\mathrm{d}V = N k_B T_C^{\mathrm{ig}} \ln \frac{V_3}{V_4}$$

3. **两条绝热可逆线 $2 \to 3$ 与 $4 \to 1$**：沿理想气体的可逆绝热线，$\delta Q = \mathrm{d}U + P\,\mathrm{d}V = C_V(T_{\mathrm{ig}})\,\mathrm{d}T_{\mathrm{ig}} + \frac{N k_B T_{\mathrm{ig}}}{V}\,\mathrm{d}V = 0$，分离变量得：

$$\frac{C_V(T_{\mathrm{ig}})}{N k_B T_{\mathrm{ig}}}\,\mathrm{d}T_{\mathrm{ig}} = -\frac{\mathrm{d}V}{V}$$

注意此式甚至不需要假设 $C_V$ 为常数！分别沿 $2 \to 3$ 与 $1 \to 4$ 从 $T_H^{\mathrm{ig}}$ 积到 $T_C^{\mathrm{ig}}$，左端积分完全相同，故右端必相等：

$$\ln \frac{V_3}{V_2} = \ln \frac{V_4}{V_1} \implies \frac{V_2}{V_1} = \frac{V_3}{V_4}$$

将体积比关系代回 $Q_C / Q_H$，对数因子精确消去：

$$\frac{Q_C}{Q_H} = \frac{T_C^{\mathrm{ig}}}{T_H^{\mathrm{ig}}}$$

对照绝对热力学温标的定义 $Q_C/Q_H = T_C/T_H$，即得 $T \propto T_{\mathrm{ig}}$。只要两温标取相同的单位定标，便有 $T \equiv T_{\mathrm{ig}}$。此后本书不再区分二者，统称绝对温度 $T$。

## 4. Clausius 不等式与态函数熵的引入

把 Carnot 定理改写成**带符号热量**形式（$\delta Q \gt 0$ 表示系统吸热）：对两热源循环，令 $Q_1 = Q_H \gt 0$、$Q_2 = -Q_C \lt 0$，则 $\eta = 1 + Q_2/Q_1 \le 1 - T_2/T_1$ 等价于：

$$\frac{Q_1}{T_1} + \frac{Q_2}{T_2} \le 0$$

下面将其推广到与任意多个热源接触的任意循环。

### Clausius 不等式的完整推导

考虑一个热力学系统 $\Sigma$ 经历任意闭合循环 $\mathcal{C}$（可逆或不可逆），在循环过程中先后与 $n$ 个恒温热源 $T_1, T_2, \dots, T_n$ 接触，分别从第 $i$ 个热源吸收热量 $\delta Q_i$（带符号）。

引入一个温度为 $T_0 \gt 0$ 的辅助大热源，以及 $n$ 台可逆 Carnot 辅助机 $R_1, \dots, R_n$。令第 $i$ 台辅助机 $R_i$ 工作在 $T_0$ 与 $T_i$ 之间，使其每循环向热源 $T_i$ 精确补充热量 $\delta Q_i$（从而热源 $T_i$ 在“放出 $\delta Q_i$ 给 $\Sigma$、收到 $R_i$ 送来的 $\delta Q_i$”后净热量变化为零）。因 $R_i$ 可逆，它必须从辅助热源 $T_0$ 吸收热量 $\delta Q_{0,i}$，满足：

$$\frac{\delta Q_{0,i}}{T_0} = \frac{\delta Q_i}{T_i} \implies \delta Q_{0,i} = T_0 \frac{\delta Q_i}{T_i}$$

现在把 $\Sigma$、所有辅助机 $R_i$ 以及所有净换热为零的中间热源 $T_i$ 打包成一个**复合循环系统**。整个复合系统完成一个循环后全部回到初态，它只与唯一的辅助热源 $T_0$ 交换热量，吸收的总热量为：

$$Q_0 = \sum_{i=1}^{n} \delta Q_{0,i} = T_0 \sum_{i=1}^{n} \frac{\delta Q_i}{T_i}$$

由第一定律，复合系统对外做的净功为 $W_{\mathrm{net}} = Q_0$。依据 Kelvin–Planck 表述，只与单一热源 $T_0$ 换热的循环装置不可能净对外做正功，因此必有 $W_{\mathrm{net}} = Q_0 \le 0$。由于 $T_0 \gt 0$，除以 $T_0$ 得：

$$\sum_{i=1}^{n} \frac{\delta Q_i}{T_i} \le 0$$

令 $n \to \infty$，使系统与连续分布的一系列热源交换微元热量 $\delta Q$，即得著名的 **Clausius 不等式**：

$$\boxed{\oint \frac{\delta Q}{T_{\mathrm{res}}} \le 0}$$

这里特意在分母写明 $T_{\mathrm{res}}$，以强调一个极易被忽略的要点：**公式中的温度是与系统交换热量的外界热源（或边界）的温度**。在不可逆过程中，系统内部可能根本没有统一的温度，但热源温度 $T_{\mathrm{res}}$ 始终明确定义。

**等号成立条件**：若循环 $\mathcal{C}$ 完全可逆，则每一步中系统与热源处于热平衡（$T = T_{\mathrm{res}}$），且整个循环可以精确逆向运行（$\delta Q_{\mathrm{rev}} \to -\delta Q_{\mathrm{rev}}$）。对逆循环再次应用 Clausius 不等式得 $-\oint \frac{\delta Q_{\mathrm{rev}}}{T} \le 0$，即 $\oint \frac{\delta Q_{\mathrm{rev}}}{T} \ge 0$。与原不等式联立，得 **Clausius 等式**：

$$\oint \frac{\delta Q_{\mathrm{rev}}}{T} = 0$$

### 态函数熵（Entropy）的定义

在平衡态空间中任取两个平衡态 $A$ 和 $B$，用两条不同的可逆路径 $R_1$ 与 $R_2$ 将 $A$ 连到 $B$。先沿 $R_1$ 从 $A$ 到 $B$，再沿 $R_2$ 的逆路径 $-R_2$ 从 $B$ 回到 $A$，构成一个可逆闭合循环。由 Clausius 等式：

$$\int_{A,\, R_1}^{B} \frac{\delta Q_{\mathrm{rev}}}{T} + \int_{B,\, -R_2}^{A} \frac{\delta Q_{\mathrm{rev}}}{T} = 0 \implies \int_{A,\, R_1}^{B} \frac{\delta Q_{\mathrm{rev}}}{T} = \int_{A,\, R_2}^{B} \frac{\delta Q_{\mathrm{rev}}}{T}$$

积分 $\int_A^B \frac{\delta Q_{\mathrm{rev}}}{T}$ 与所选可逆路径无关，只取决于初末平衡态 $A$ 与 $B$！因此，系统必存在一个只由平衡态决定的**态函数**——**熵** $S$，其差值与全微分定义为：

$$\boxed{\Delta S \equiv S(B) - S(A) = \int_A^B \frac{\delta Q_{\mathrm{rev}}}{T}, \qquad \mathrm{d}S = \frac{\delta Q_{\mathrm{rev}}}{T}}$$

关于宏观熵 $S$ 的三点基本性质：

- **量纲**：$[S] = \mathrm{J\cdot K^{-1}}$，与 Boltzmann 常数 $k_B$ 完全相同；在微观统计力学中（第 7 章），无量纲的微观态数对数 $\ln \Gamma$ 正是乘上 $k_B$ 才构成熵。
- **广延性**：由于 $\delta Q_{\mathrm{rev}}$ 对相互独立（或弱耦合）的子系统具有可加性，而平衡温度 $T$ 是强度量，因此熵 $S$ 是广延量：$S(A \cup B) = S(A) + S(B)$。
- **零点未定**：现象热力学只定义了熵差 $\Delta S$，未定出绝对零点常数 $S_0$（这正是第 4 章将盘点的现象热力学留白之一，需由热力学第三定律与量子统计力学补全）。

## 5. 不可逆过程与熵增原理

设系统沿一条**任意过程 $I$（可逆或不可逆）**从平衡态 $A$ 演化到平衡态 $B$，再构造一条**可逆过程 $R$** 从 $B$ 回到 $A$，组成闭合循环 $I + R$。应用 Clausius 不等式：

$$\int_{A,\, I}^{B} \frac{\delta Q}{T_{\mathrm{res}}} + \int_{B,\, R}^{A} \frac{\delta Q_{\mathrm{rev}}}{T} \le 0$$

第二项正是 $S(A) - S(B) = -\Delta S$，移项即得任意过程的 **Clausius 熵不等式**：

$$\Delta S = S(B) - S(A) \ge \int_{A,\, I}^{B} \frac{\delta Q}{T_{\mathrm{res}}}, \qquad \mathrm{d}S \ge \frac{\delta Q}{T_{\mathrm{res}}}$$

当系统为**热孤立系统**（绝热，$\delta Q = 0$），特别是对包含一切相互作用物体的**孤立系统**，右端恒为零，立得**熵增原理**：

$$\boxed{\Delta S_{\mathrm{isolated}} \ge 0}$$

等号当且仅当过程可逆时成立；一切自发的宏观不可逆过程都使孤立系统的总熵严格增加。热力学平衡态正是孤立系统在给定宏观约束（固定 $U, V, N$）下**熵取极大值**的状态。

> **计算不可逆过程熵变的核心法则**：绝不要沿不可逆路径去算 $\int \delta Q/T$！因为 $S$ 是态函数，$\Delta S = S(B) - S(A)$ 只依赖于初末平衡态。正确做法是**抛开实际不可逆路径，人为构造一条最方便计算的可逆替代路径连接同一对初末平衡态 $A$ 与 $B$**，沿该替代路径积分 $\delta Q_{\mathrm{rev}}/T$。

### 算例 1：理想气体的绝热自由膨胀（Joule 膨胀）

一刚性绝热容器被隔板分为两部分，左侧装有 $N$ 个分子的理想气体（体积 $V_1$，温度 $T$），右侧为真空，总容积 $V_2 \gt V_1$。抽去隔板，气体迅速不可逆地膨胀充满整个容器。

- **确定末态**：容器绝热且刚性，故 $Q = 0$、$W = 0$，由第一定律 $\Delta U = 0$。因理想气体内能只依赖于温度，故末态温度仍为 $T$，末平衡态为 $(T, V_2)$。注意实际过程中 $\int \delta Q / T_{\mathrm{res}} = 0$，但这只是熵变的下界，并非 $\Delta S$。
- **构造可逆替代路径**：选用温度恒为 $T$ 的可逆等温膨胀从 $(T, V_1)$ 到 $(T, V_2)$。沿此替代路径 $\mathrm{d}U = 0$，故 $\delta Q_{\mathrm{rev}} = P\,\mathrm{d}V = \frac{N k_B T}{V}\,\mathrm{d}V$，积分得：

$$\Delta S = \int_{V_1}^{V_2} \frac{\delta Q_{\mathrm{rev}}}{T} = \int_{V_1}^{V_2} \frac{N k_B}{V}\,\mathrm{d}V = N k_B \ln \frac{V_2}{V_1} \gt 0$$

外界未发生任何变化（$\Delta S_{\mathrm{env}} = 0$），故孤立系总熵变 $\Delta S_{\mathrm{tot}} = N k_B \ln(V_2/V_1) \gt 0$，定量证实了自由膨胀的不可逆性。此式也已隐约透出微观本质：体积变为 $V_2/V_1$ 倍时，每个分子的可及位置数放大 $V_2/V_1$ 倍，$N$ 个独立分子的微观态数放大 $(V_2/V_1)^N$ 倍，取对数乘 $k_B$ 恰好就是 $N k_B \ln(V_2/V_1)$。

### 算例 2：两个有限热容物体的不可逆热接触

将两个定容热容为常数 $C_1, C_2 \gt 0$、初始温度为 $T_1 \lt T_2$ 的刚性物体放入绝热箱中使其热接触，最终达到共同平衡温度 $T_f$。

- **确定末态**：由绝热与能量守恒 $C_1(T_f - T_1) + C_2(T_f - T_2) = 0$，解得加权平均终温：

$$T_f = \frac{C_1 T_1 + C_2 T_2}{C_1 + C_2}$$

- **构造可逆替代路径**：将每个物体分别与一连串温度从 $T_i$ 缓变到 $T_f$ 的大热源可逆接触，其熵变为 $\Delta S_i = \int_{T_i}^{T_f} \frac{C_i\,\mathrm{d}T}{T} = C_i \ln(T_f / T_i)$。总熵变为：

$$\Delta S_{\mathrm{tot}} = C_1 \ln \frac{T_f}{T_1} + C_2 \ln \frac{T_f}{T_2}$$

- **严格验证 $\Delta S_{\mathrm{tot}} \gt 0$**：利用凹函数 $\ln x$ 的 Jensen 不等式（权重 $w_i = C_i / (C_1 + C_2) \gt 0$ 且 $w_1 + w_2 = 1$），当 $T_1 \neq T_2$ 时有严格不等式：

$$w_1 \ln T_1 + w_2 \ln T_2 \lt \ln(w_1 T_1 + w_2 T_2) = \ln T_f$$

两边同乘 $C_1 + C_2$ 并移项，立得 $\Delta S_{\mathrm{tot}} = (C_1 + C_2)\ln T_f - (C_1 \ln T_1 + C_2 \ln T_2) \gt 0$。在特例 $C_1 = C_2 = C$ 下，$T_f = (T_1 + T_2)/2$，化简结果尤为直观：

$$\Delta S_{\mathrm{tot}} = C \ln \frac{(T_1 + T_2)^2}{4 T_1 T_2} = C \ln\!\left[1 + \frac{(T_2 - T_1)^2}{4 T_1 T_2}\right] \gt 0$$

只要存在有限温差 $T_2 - T_1 \neq 0$，传热就必然伴随正的熵产生；只有准静态极限 $T_2 - T_1 \to 0$ 时，熵产生按二阶小量 $(T_2 - T_1)^2$ 趋于零，过程回归可逆。

## 6. 热力学基本方程与积分因子 $1/T$

### 热力学基本方程的导出与适用范围

对粒子数 $N$ 固定的简单可压缩系统，考虑任意微小的**可逆过程**，将第一定律 $\mathrm{d}U = \delta Q + \delta W$ 与可逆关系 $\delta Q_{\mathrm{rev}} = T\,\mathrm{d}S$、$\delta W_{\mathrm{rev}} = -P\,\mathrm{d}V$ 联立，即得**热力学基本方程（热力学恒等式）**：

$$\boxed{\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V}$$

**极其关键的概念辨析**：上述推导虽然借助了可逆路径，但最终方程里**只出现态函数（$U, S, V, T, P$）及其全微分**，没有任何路径相关的量！因此，**只要初态与末态是相邻的两个平衡态，无论连接它们的实际物理过程是否可逆，两态之差都严格服从 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V$**。

不可逆过程与可逆过程的区别，只在于热量与功不再分别等于方程中的单项：

| 物理量 | 可逆过程 | 不可逆过程（相邻平衡态间） |
| :--- | :--- | :--- |
| 传热项 | $\delta Q_{\mathrm{rev}} = T\,\mathrm{d}S$ | $\delta Q \lt T\,\mathrm{d}S$（若 $T = T_{\mathrm{res}}$） |
| 做功项 | $\delta W_{\mathrm{rev}} = -P\,\mathrm{d}V$ | $\delta W \gt -P\,\mathrm{d}V$（含额外耗散功） |
| 两者之和 $\mathrm{d}U$ | $T\,\mathrm{d}S - P\,\mathrm{d}V$ | $T\,\mathrm{d}S - P\,\mathrm{d}V$（两项偏差精确抵消） |

把 $U$ 视为 $(S, V)$ 的函数（能量表象），或改写为 $\mathrm{d}S = \frac{1}{T}\mathrm{d}U + \frac{P}{T}\mathrm{d}V$ 把 $S$ 视为 $(U, V)$ 的函数（熵表象），直接读出四个核心偏导关系：

$$T = \left(\frac{\partial U}{\partial S}\right)_V, \qquad P = -\left(\frac{\partial U}{\partial V}\right)_S, \qquad \frac{1}{T} = \left(\frac{\partial S}{\partial U}\right)_V, \qquad \frac{P}{T} = \left(\frac{\partial S}{\partial V}\right)_U$$

其中 $\frac{1}{T} = \left(\frac{\partial S}{\partial U}\right)_{V,N}$ 是连接宏观与微观的桥梁：在统计力学中，我们从微观态数先算出 $S(U, V, N) = k_B \ln \Gamma$，再通过这个偏导数反过来**定义**温度！

### 为何 $1/T$ 是 $\delta Q_{\mathrm{rev}}$ 的积分因子

从微分几何视角看，把 $\delta Q_{\mathrm{rev}} = \mathrm{d}U + P\,\mathrm{d}V$ 写成 $(T, V)$ 坐标下的 Pfaff 微分 1-形式：

$$\delta Q_{\mathrm{rev}} = C_V\,\mathrm{d}T + \left[\left(\frac{\partial U}{\partial V}\right)_T + P\right]\mathrm{d}V$$

检验全微分的 Euler 混合偏导条件：

$$\left(\frac{\partial C_V}{\partial V}\right)_T = \frac{\partial^2 U}{\partial V \partial T}, \qquad \frac{\partial}{\partial T}\left[\left(\frac{\partial U}{\partial V}\right)_T + P\right]_V = \frac{\partial^2 U}{\partial T \partial V} + \left(\frac{\partial P}{\partial T}\right)_V$$

因通常 $\left(\frac{\partial P}{\partial T}\right)_V \neq 0$，两式不相等，这就从数学上解释了为何 $\delta Q_{\mathrm{rev}}$ 是**非全微分**（热量不是态函数）。

乘以函数 $\lambda(T, V)$ 后若能使 $\lambda\,\delta Q_{\mathrm{rev}}$ 成为全微分，则称 $\lambda$ 为**积分因子**。这里必须分清数学必然性与物理定律的界线：

- **两变量情形（纯数学）**：对任意二维 Pfaff 形式 $M(x,y)\,\mathrm{d}x + N(x,y)\,\mathrm{d}y$，由常微分方程存在定理，局部**总存在**积分因子。因此对单个 $(T, V)$ 系统而言，存在积分因子本身不含新物理。
- **多变量情形（第二定律的真正物理内容）**：当系统具有 $n \ge 3$ 个独立态变量时（例如两个处于热平衡的流体组成的复合系统 $(T, V_1, V_2)$，或带磁化强度的系统 $(T, V, M)$），一般的 1-形式 $\omega$ **并不存在**积分因子（需满足非平凡的 Frobenius 可积条件 $\omega \wedge \mathrm{d}\omega = 0$）。热力学第二定律（在 Carathéodory 公理表述中为“任意平衡态的任意邻域内都存在绝热不可达态”）不仅保证了任意维数系统的 $\delta Q_{\mathrm{rev}}$ 皆存在积分因子，更进一步锁定了一个**普适的、仅依赖于温度的积分因子 $1/T$**，使 $\mathrm{d}S = \delta Q_{\mathrm{rev}} / T$ 成为全微分！

立竿见影的推论：对 $\mathrm{d}S = \frac{C_V}{T}\,\mathrm{d}T + \frac{1}{T}\left[\left(\frac{\partial U}{\partial V}\right)_T + P\right]\mathrm{d}V$ 施加混合偏导相等条件 $\frac{\partial^2 S}{\partial V \partial T} = \frac{\partial^2 S}{\partial T \partial V}$：

$$\frac{1}{T}\frac{\partial^2 U}{\partial V \partial T} = -\frac{1}{T^2}\left[\left(\frac{\partial U}{\partial V}\right)_T + P\right] + \frac{1}{T}\left[\frac{\partial^2 U}{\partial T \partial V} + \left(\frac{\partial P}{\partial T}\right)_V\right]$$

消去含 $\frac{\partial^2 U}{\partial V \partial T}$ 的项，即得威力强大的**热力学能量方程**：

$$\boxed{\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial P}{\partial T}\right)_V - P}$$

仅凭这一式，把理想气体状态方程 $P = N k_B T / V$ 代入，立刻得出 $\left(\frac{\partial U}{\partial V}\right)_T = T \cdot \frac{N k_B}{V} - \frac{N k_B T}{V} = 0$——第 2 章作为实验事实引入的 Joule 定律（理想气体内能只依赖温度），竟然是第二定律加上理想气体状态方程的必然数学推论！

## 小结

本章完整走通了现象热力学第二定律的演绎链条：

- **经验公理**：Kelvin–Planck 表述 $\iff$ Clausius 表述，确立宏观过程的方向性。
- **普适标尺**：Carnot 定理给出两热源间最大效率 $\eta_{\mathrm{Carnot}} = 1 - T_C/T_H$，由此定义不依赖测温物质的绝对热力学温标 $T$，并证得与理想气体温标一致。
- **核心态函数**：由 Clausius 不等式 $\oint \frac{\delta Q}{T_{\mathrm{res}}} \le 0$ 导出可逆循环的零积分性质，定义态函数熵 $\mathrm{d}S = \delta Q_{\mathrm{rev}} / T$ 与孤立系熵增原理 $\Delta S_{\mathrm{isolated}} \ge 0$。
- **微分结构**：热力学基本方程 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V$ 对任意相邻平衡态成立；$1/T$ 是 $\delta Q_{\mathrm{rev}}$ 的普适积分因子，直接锁死状态方程与内能之间的相容性约束 $\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial P}{\partial T}\right)_V - P$。

**通向下游的接口**：
- **第 4 章（热力学势与 Maxwell 关系）**：对基本方程 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V$ 施展 Legendre 变换并放开粒子数变化（引入 $\mu\,\mathrm{d}N$），建立 $F, H, G$ 势函数体系，并系统盘点现象热力学自身回答不了的三大问题。
- **第 7 章与第 16、19、20 章**：微正则系综用 $S = k_B \ln \Gamma$ 为本章的宏观熵提供微观本体，并由 $\frac{1}{T} = (\partial S/\partial U)_{V,N}$ 推导热接触与熵增；第 16 章按 Callen 公理化反过来以熵公设直接重构本章；第 19 章直面宏观不可逆性与微观时间反演对称性的冲突；第 20 章探讨 Maxwell 妖与 Landauer 原理（与[数字电路书](../../digital-design/README.md)中计算能耗的物理下限直接相连）。
- **跨书接口**：自由能极小化（来自熵极大原理）是[凝聚态书第 9 章：相变与临界现象](../../condensed-matter/docs/09-phase-transitions-criticality.md) Landau 理论的热力学起点。

## 自检问题

**1.** 一台循环热机工作于高温热源 $T_H$ 与低温热源 $T_C$ 之间，每循环从 $T_H$ 吸热 $Q_H \gt 0$、向 $T_C$ 放热 $Q_C$，但同时因保温不完美向室温环境 $T_0$（满足 $T_C \lt T_0 \lt T_H$）漏热 $Q_{\mathrm{leak}} = \alpha Q_H \gt 0$（设 $0 \lt \alpha \lt T_0/T_H$）。利用 Clausius 不等式求该热机的最大可能效率 $\eta_{\max}$，并检验 $\alpha \to 0$、$T_0 \to T_C$ 与 $T_0 \to T_H$ 三个极限的物理合理性。

<details markdown="1"><summary>点击显示答案</summary>

对热机一个完整循环，能量守恒给出对外净功：

$$W = Q_H - Q_C - Q_{\mathrm{leak}}$$

热机从三个热源吸收的带符号热量分别为 $+Q_H$（温度 $T_H$）、$-Q_C$（温度 $T_C$）和 $-Q_{\mathrm{leak}}$（温度 $T_0$）。应用 Clausius 不等式：

$$\frac{Q_H}{T_H} - \frac{Q_C}{T_C} - \frac{Q_{\mathrm{leak}}}{T_0} \le 0$$

解出 $Q_C$ 的下界：

$$Q_C \ge T_C \left(\frac{Q_H}{T_H} - \frac{Q_{\mathrm{leak}}}{T_0}\right)$$

（题设 $\alpha \lt T_0/T_H$ 保证右端为正，即确实向 $T_C$ 放热。）将此下界代入 $W$：

$$W = Q_H - Q_{\mathrm{leak}} - Q_C \le Q_H - Q_{\mathrm{leak}} - T_C \left(\frac{Q_H}{T_H} - \frac{Q_{\mathrm{leak}}}{T_0}\right) = Q_H\left(1 - \frac{T_C}{T_H}\right) - Q_{\mathrm{leak}}\left(1 - \frac{T_C}{T_0}\right)$$

两边同除以 $Q_H$ 并代入 $Q_{\mathrm{leak}} / Q_H = \alpha$，得最大效率（其余环节皆可逆时取等号）：

$$\eta_{\max} = \left(1 - \frac{T_C}{T_H}\right) - \alpha\left(1 - \frac{T_C}{T_0}\right)$$

检验三个极限：
- **$\alpha \to 0$**（无漏热）：$\eta_{\max} \to 1 - T_C/T_H$，回到理想 Carnot 效率。
- **$T_0 \to T_C$**（漏热给低温热源）：$\eta_{\max} \to 1 - T_C/T_H$，漏热与正常排热给 $T_C$ 无本质区别，不造成额外效率损失。
- **$T_0 \to T_H$**（在高温端刚吸热就漏走）：$\eta_{\max} \to (1 - \alpha)(1 - T_C/T_H)$，相当于有 $\alpha$ 比例的热量白白流失，只有 $(1-\alpha)Q_H$ 参与了 Carnot 循环做功。

</details>

**2.** 考虑 $N$ 个分子的 van der Waals 气体，状态方程为 $\left(P + \frac{a N^2}{V^2}\right)(V - Nb) = N k_B T$，且其定容热容 $C_V$ 为常数。利用热力学能量方程 $\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial P}{\partial T}\right)_V - P$，推导该气体的内能 $U(T, V)$ 与熵 $S(T, V)$（保留积分常数），并解释为何分子排斥体积 $b$ 不出现在 $U$ 中却出现在 $S$ 中，而吸引参数 $a$ 恰好相反。

<details markdown="1"><summary>点击显示答案</summary>

由状态方程解出压强 $P(T, V)$：

$$P = \frac{N k_B T}{V - Nb} - \frac{a N^2}{V^2}$$

对 $T$ 求定容偏导得 $\left(\frac{\partial P}{\partial T}\right)_V = \frac{N k_B}{V - Nb}$，代入能量方程：

$$\left(\frac{\partial U}{\partial V}\right)_T = T \cdot \frac{N k_B}{V - Nb} - \left(\frac{N k_B T}{V - Nb} - \frac{a N^2}{V^2}\right) = \frac{a N^2}{V^2}$$

结合 $\left(\frac{\partial U}{\partial T}\right)_V = C_V$（注意 $\frac{\partial^2 U}{\partial T \partial V} = 0$，与 $C_V$ 独立于体积自洽），对全微分 $\mathrm{d}U = C_V\,\mathrm{d}T + \frac{a N^2}{V^2}\,\mathrm{d}V$ 直接积分，得内能：

$$U(T, V) = C_V T - \frac{a N^2}{V} + U_0$$

再由热力学基本方程 $\mathrm{d}S = \frac{\mathrm{d}U + P\,\mathrm{d}V}{T}$：

$$\mathrm{d}S = \frac{1}{T}\left[C_V\,\mathrm{d}T + \frac{a N^2}{V^2}\,\mathrm{d}V + \left(\frac{N k_B T}{V - Nb} - \frac{a N^2}{V^2}\right)\mathrm{d}V\right] = \frac{C_V}{T}\,\mathrm{d}T + \frac{N k_B}{V - Nb}\,\mathrm{d}V$$

注意含 $a$ 的两项精确抵消！直接积分得熵：

$$S(T, V) = C_V \ln T + N k_B \ln(V - Nb) + S_0$$

**物理解释**：
- 排斥体积 $b$ 刻画硬球排斥：两分子中心距离小于硬球直径时势能为 $+\infty$（禁止进入），其余允许构型的硬球势能恒为 $0$，因此不贡献平均势能（不进入 $U$），但它把单分子可及的构型空间体积从 $V$ 压缩到 $V - Nb$，直接降低了微观态数与熵 $S$。
- 吸引参数 $a$ 在平均场意义下提供一个随密度均匀变化的背景吸引势，将系统内能降低 $-aN^2/V$；但在这个平均场近似中，该均匀势场并未改变分子在给定 $(T, V)$ 下在空间中的均匀分布概率（不改变可及构型数），因而从 $\mathrm{d}S$ 中完全消去。

</details>

**3.** 两个定容热容均为常数 $C$、初始温度为 $T_1$ 与 $T_2$（$T_1 \lt T_2$）的刚性物体，不用直接热接触，而是通过在它们之间运行一台可逆热机对外做功，直至两物体达到共同终温 $T_f'$。求 $T_f'$ 与可提取的最大总功 $W_{\max}$，并与直接热接触的终温 $T_f = (T_1 + T_2)/2$ 比较，解释为何 $T_f' \lt T_f$。

<details markdown="1"><summary>点击显示答案</summary>

将“两物体 + 可逆热机”视为热孤立系统（对外只输出纯机械功 $W$，不与外界换热）。整个过程结束后热机回到初态，故 $\Delta S_{\mathrm{engine}} = 0$。由于整个过程可逆，总熵变为零：

$$\Delta S_{\mathrm{tot}} = \Delta S_1 + \Delta S_2 = C \ln \frac{T_f'}{T_1} + C \ln \frac{T_f'}{T_2} = C \ln \frac{(T_f')^2}{T_1 T_2} = 0$$

因此 $(T_f')^2 = T_1 T_2$，终温为两初温的几何平均：

$$T_f' = \sqrt{T_1 T_2}$$

由第一定律，热机对外输出的最大功等于两物体内能的净减少量：

$$W_{\max} = -\Delta U_{\mathrm{bodies}} = C(T_1 - T_f') + C(T_2 - T_f') = C(T_1 + T_2 - 2\sqrt{T_1 T_2}) = C\left(\sqrt{T_2} - \sqrt{T_1}\right)^2 \gt 0$$

由算术–几何平均不等式（因 $T_1 \neq T_2$），恒有：

$$T_f' = \sqrt{T_1 T_2} \lt \frac{T_1 + T_2}{2} = T_f$$

且可写成 $W_{\max} = 2C(T_f - T_f')$。物理上，直接热接触中高温物体放出的热量全部留在两物体内部，使最终平均温度达到 $T_f$；而在可逆热机方案中，原本用于将系统额外加热到 $T_f$ 的那部分内能 $2C(T_f - T_f')$ 被转化为宏观机械功输出到了外界，系统剩余内能更少，因此终温 $T_f'$ 更低。

</details>

**4.** $N$ 个分子的理想气体初始处于 $(T_0, V_0)$，考虑两种把体积翻倍至 $(T_0, 2V_0)$ 的过程：（a）与恒温热源 $T_0$ 接触的可逆等温膨胀；（b）绝热自由膨胀进入真空。分别计算两种过程的系统熵变 $\Delta S_{\mathrm{sys}}$、环境熵变 $\Delta S_{\mathrm{env}}$ 与宇宙总熵变 $\Delta S_{\mathrm{tot}}$；并结合此例说明热力学基本方程 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V$ 在绝热自由膨胀中为何仍然有效。

<details markdown="1"><summary>点击显示答案</summary>

两种过程连接的是**完全相同的初态 $(T_0, V_0)$ 与末态 $(T_0, 2V_0)$**。因熵 $S$ 是态函数，两个过程的系统熵变完全相同：

$$\Delta S_{\mathrm{sys}}^{(a)} = \Delta S_{\mathrm{sys}}^{(b)} = \int_{V_0}^{2V_0} \frac{N k_B}{V}\,\mathrm{d}V = N k_B \ln 2$$

分别计算环境熵变与总熵变：
- **过程（a）（可逆等温膨胀）**：系统内能不变（$\Delta U = 0$），从恒温热源 $T_0$ 吸热 $Q = \int_{V_0}^{2V_0} P\,\mathrm{d}V = N k_B T_0 \ln 2$。热源放出等量热量，其熵变为 $\Delta S_{\mathrm{env}}^{(a)} = -Q / T_0 = -N k_B \ln 2$。于是总熵变：

$$\Delta S_{\mathrm{tot}}^{(a)} = \Delta S_{\mathrm{sys}}^{(a)} + \Delta S_{\mathrm{env}}^{(a)} = N k_B \ln 2 - N k_B \ln 2 = 0$$

- **过程（b）（绝热自由膨胀）**：系统与外界无热量交换（$Q = 0$）且外界无任何状态变化，故 $\Delta S_{\mathrm{env}}^{(b)} = 0$。于是总熵变：

$$\Delta S_{\mathrm{tot}}^{(b)} = \Delta S_{\mathrm{sys}}^{(b)} + \Delta S_{\mathrm{env}}^{(b)} = N k_B \ln 2 \gt 0$$

**关于 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V$ 在自由膨胀中的有效性**：沿平衡态空间中恒温路径 $T = T_0$ 把基本方程从 $(T_0, V_0)$ 积到 $(T_0, 2V_0)$，得：

$$\int T\,\mathrm{d}S = N k_B T_0 \ln 2, \qquad \int P\,\mathrm{d}V = N k_B T_0 \ln 2, \qquad \Delta U = \int T\,\mathrm{d}S - \int P\,\mathrm{d}V = 0$$

这与绝热自由膨胀的真实内能变化 $\Delta U = Q + W = 0 + 0 = 0$ 精确一致。关键在于：自由膨胀中 $Q = 0 \neq \int T\,\mathrm{d}S$ 且 $W = 0 \neq -\int P\,\mathrm{d}V$，因为两项分别偏离了 $\pm N k_B T_0 \ln 2$，但它们作为整体相加时偏差正好抵消，故纯态函数关系 $\mathrm{d}U = T\,\mathrm{d}S - P\,\mathrm{d}V$ 依然精确给出初末平衡态之间的内能差。

</details>

**5.** 在第 3 节证明 Carnot 定理时，我们反转了可逆热机 $R$ 来证明任意热机 $E$ 满足 $\eta_E \le \eta_R$。请回答：（1）为什么不能把任意热机 $E$ 反转来证明 $\eta_R \le \eta_E$？（2）若已知 $E$ 是**不可逆**热机，如何严格证明效率必满足严格不等号 $\eta_E \lt \eta_R$（请分别给出不依赖熵概念的直接反证法，以及基于熵增原理的证明）？

<details markdown="1"><summary>点击显示答案</summary>

**（1）为何不能反转不可逆热机 $E$**：
所谓不可逆热机，是指其循环中包含摩擦、有限温差传热或气体节流等耗散步骤。这些过程无法在所有热交换和功恰好反号的条件下逆向进行——若强行让活塞倒推，摩擦只会继续生热而不是“吸热变功”，热量也不能自行逆温差倒流。因此不存在“输入功 $W_E$、从 $\theta_C$ 吸热 $Q_C$、向 $\theta_H$ 放热 $Q_H$”的逆向 $E$ 机，无法互换 $E$ 与 $R$ 的角色去构造违背 KP 表述的复合机。

**（2）证明不可逆热机严格满足 $\eta_E \lt \eta_R$**：

- **方法一（不依赖熵，直接由不可逆性定义反证）**：由 Carnot 定理已知 $\eta_E \le \eta_R$。假设反面成立，即不可逆热机 $E$ 达到了 $\eta_E = \eta_R$。如第 3 节所述，将 $E$ 与反向运行的可逆热机 $R$（匹配相同的 $Q_H$）耦合。当 $\eta_E = \eta_R$ 时：
  - 净功 $W_{\mathrm{net}} = (\eta_E - \eta_R)Q_H = 0$；
  - 高温热源净换热 $Q_H - Q_H = 0$；
  - 低温热源净换热 $Q_{C,R} - Q_C = (\eta_E - \eta_R)Q_H = 0$；
  - $E$ 与 $R$ 各自完成一个循环回到初态。
  这意味着，借由可逆装置 $R$ 的逆向运行，整个宇宙（系统、两热源与功源）在 $E$ 完成循环后被完全复原，未留下任何净变化。按定义，这说明 $E$ 的循环是**可逆的**，与题设“$E$ 不可逆”矛盾！故必有严格不等式 $\eta_E \lt \eta_R$。

- **方法二（基于熵增原理）**：$E$ 完成一个循环后自身熵变 $\Delta S_E = 0$，宇宙总熵变等于两热源熵变之和：

$$\Delta S_{\mathrm{tot}} = \Delta S_{T_H} + \Delta S_{T_C} = -\frac{Q_H}{T_H} + \frac{Q_C}{T_C}$$

因 $E$ 不可逆，由熵增原理必有严格不等式 $\Delta S_{\mathrm{tot}} \gt 0$，移项得：

$$\frac{Q_C}{Q_H} \gt \frac{T_C}{T_H} \implies \eta_E = 1 - \frac{Q_C}{Q_H} \lt 1 - \frac{T_C}{T_H} = \eta_R$$

</details>

## 参考

- D. V. Schroeder, *An Introduction to Thermal Physics*, 第 4 章（4.1–4.2 节：热机、制冷机与 Carnot 循环）、第 2.6 节与第 3.1–3.4 节（熵与热力学恒等式）。
- E. Fermi, *Thermodynamics*, 第 3–4 章（第二定律、Carnot 定理、绝对温标与 Clausius 不等式的经典严密宏观演绎）。
- H. B. Callen, *Thermodynamics and an Introduction to Thermostatistics* (2nd ed.), 第 4 章（最大功定理、Carnot 循环与从熵公设反推经典热机理论）。
- R. K. Pathria & P. D. Beale, *Statistical Mechanics* (3rd ed.), 第 1.1–1.3 节（现象热力学与微观统计力学的接口）。
- 仓库内上下游笔记：上游 [第 1 章：热平衡与温度](01-thermal-equilibrium-temperature.md)、[第 2 章：热力学第一定律](02-first-law.md)；下游第 4 章（热力学势与 Maxwell 关系）、第 7 章（微正则系综与 Boltzmann 熵）、第 16 章（热力学的公理化重构）、第 19 章（不可逆性与时间之箭）。
