# 信息热力学：Maxwell 妖、Landauer 原理与涨落定理

> 路线图位置：第 3 部分（公理化与基础问题）· 第 20 章
> 前置知识：[第 3 章](03-second-law-entropy.md)（第二定律与熵）、[第 7 章](07-microcanonical-ensemble.md)（微正则系综与 Liouville 定理）、[第 8 章](08-canonical-ensemble.md)（正则系综与自由能）、[第 11 章](11-quantum-ensembles-density-matrix.md)（密度算符与 von Neumann 熵）、第 19 章（不可逆性与时间之箭）；与[数字电路书](../../digital-design/README.md)联动。
> 学习目标：剖析 Maxwell 妖与 Szilard 单分子引擎如何挑战热力学第二定律；厘清 Shannon 信息熵、互信息与 Gibbs/von Neumann 熵的严格关系，破除“测量必然耗能”的历史误区；从相空间守恒与显式物理模型严格推导 Landauer 擦除原理 $Q_{\mathrm{erase}} \ge k_B T\ln 2$，理解 Bennett 对 Maxwell 妖的终结以及数字电路的终极能耗下限；在远离平衡态的随机热力学框架下推导 Jarzynski 等式、Crooks 涨落定理与含反馈控制的 Sagawa–Ueda 广义等式，将热力学第二定律升级为精确等式。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**信息不是抽象的数学符号，而是由物理载体编码的物理量：Maxwell 妖之所以能凭 1 bit 测量从单一热源提取 $k_B T\ln 2$ 的功，是因为它消耗了记忆体原有的低熵空白态；一旦将记忆体逻辑不可逆地重置回初态以闭合热力循环，相空间压缩必然迫使它向热库至少耗散 $Q_{\mathrm{erase}} \ge k_B T\ln 2$ 的热量（Landauer 原理），恰好补齐第二定律的账本；而在单分子与纳米尺度的非平衡过程中，宏观不等式 $\langle W\rangle \ge \Delta F$ 进一步升级为精确的 Jarzynski 等式、Crooks 涨落定理以及纳入信息反馈的 Sagawa–Ueda 等式 $\langle e^{-\beta(W-\Delta F)-I}\rangle = 1$，把“信息即热力学资源”与“微观瞬间违背第二定律的指数抑制”统一进同一套数学框架。**

## 2. Maxwell 妖与 Szilard 单分子引擎

### 2.1 Maxwell 妖：宏观第二定律遭遇微观情报

[第 3 章](03-second-law-entropy.md)的 Clausius 与 Kelvin–Planck 表述宣称：不可能把热量自发地从低温物体传到高温物体，也不可能从单一热源吸热并将其全部转化为功而不引起其他变化。1867 年，James Clerk Maxwell 提出了一个尖锐的思想实验，试图证明第二定律本质上只是统计性的：

设想一个绝热容器被隔板分为 $A$、$B$ 两室，装有处于相同温度 $T$ 的同种气体。隔板上有一扇无质量、无摩擦的小门，由一个能分辨单个分子速率的“小精灵”（后被 Kelvin 称为 **Maxwell 妖**）操控。每当 $A$ 室有高速分子飞向小门，小妖便开门放行至 $B$ 室；每当 $B$ 室有低速分子飞向小门，小妖便开门放行至 $A$ 室；其余情况门保持关闭。理想情况下开关小门几乎不做功，但经过一段时间后，$B$ 室变热、$A$ 室变冷——系统在无外界做功的条件下自发产生了温差，继而可以驱动 Carnot 热机对外做功，公然违背第二定律。

Maxwell 妖之所以棘手，是因为它不像永动机那样违背能量守恒，而是直指热力学与统计力学的接缝：**宏观热力学假定实验者只能操控宏观参量（$V, p, T$），却未对“掌握微观涨落信息并实施反馈控制”的智能体设限**。如果信息真的“免费”，第二定律就会在微观尺度全面坍塌。

### 2.2 Szilard 单分子引擎（1929）：把佯谬量化为 1 bit

为了剥离多体碰撞的复杂性、把“信息”与“功”的关系精确量化，Leo Szilard 在 1929 年将 Maxwell 妖简化为一个仅含**单个经典理想气体分子**的引擎（体积 $V$，与温度为 $T$ 的单一热库接触）。其四步操作循环如下：

1. **插入隔板**：在容器正中央无摩擦、准静态地插入一块无质量可动隔板，将体积均分为左室（$L$）与右室（$R$），各占 $V/2$。分子等概率地落入左室或右室：$p(L) = p(R) = 1/2$。此步做功为零。
2. **测量并记录**：小妖探测分子究竟在哪一侧，并将结果 $m \in \{L, R\}$ 写入一个 1 bit 的物理记忆体 $M$。
3. **反馈膨胀做功**：根据记录 $m$，小妖在**空的那一侧**挂上滑轮与重物，令隔板在分子热碰撞的推动下向空室一侧准静态等温膨胀，直到占据整个体积 $V$。尽管容器里只有一个分子，但它持续与温度 $T$ 的容器壁碰撞热化，其时间平均压强仍服从单分子理想气体状态方程 $p(V') = k_B T / V'$。因此膨胀过程提取的功为

$$\boxed{\;W_{\mathrm{ext}} = \int_{V/2}^{V} \frac{k_B T}{V'}\,\mathrm{d}V' = k_B T \ln 2\;}$$

理想气体内能仅依赖温度，等温过程 $\Delta U = 0$，由热力学第一定律，气体从单一热库吸收的热量恰好等于对外做的功：$Q = W_{\mathrm{ext}} = k_B T\ln 2$。
4. **抽出隔板**：膨胀结束后隔板已抵壁，将其无功抽出。

表面看来，单分子气体回到了初始宏观态 $(T, V)$，却凭空将单一热库的热量 $k_B T\ln 2$ 百分之百转化成了机械功！然而仔细核对“不引起其他变化”这一条件，破绽立现：**气体虽然完成了循环，小妖的记忆体 $M$ 却没有完成循环**。循环开始前，记忆体处于确定的空白初态 `0`（熵为零）；循环结束后，记忆体随机地处于 `L` 或 `R`（各占 $50\%$），其无序度上升了 1 bit。若想让引擎持续循环运行，小妖最终必须清空有限容量的记忆体——这正是后面 Landauer 原理登场的地方。

## 3. Shannon 信息熵、Gibbs 熵与互信息

### 3.1 Shannon 熵与热力学熵的形式同一性

要精确核算“记忆体里到底存了多少熵”，需要引入 Claude Shannon（1948）创立的信息论语言。对取值于离散集合 $\mathcal{X}$、概率分布为 $\{p(x)\}$ 的随机变量 $X$，定义其 **Shannon 信息熵**：

$$H(X) \equiv -\sum_{x \in \mathcal{X}} p(x)\ln p(x) \quad (\text{单位：nat}), \qquad H_2(X) \equiv -\sum_{x \in \mathcal{X}} p(x)\log_2 p(x) = \frac{H(X)}{\ln 2} \quad (\text{单位：bit}).$$

$H(X)$ 度量揭晓 $X$ 的具体取值前我们对它的**平均不确定度**（等价于无损压缩 $X$ 所需的最小平均码长）。对比 [第 7 章](07-microcanonical-ensemble.md)、[第 8 章](08-canonical-ensemble.md)与[第 11 章](11-quantum-ensembles-density-matrix.md)中的 Gibbs 熵 $S = -k_B \sum_i p_i\ln p_i$（以及量子情形的 von Neumann 熵 $S = -k_B\mathrm{Tr}(\hat\rho\ln\hat\rho)$），两者在数学上仅差一个量纲转换常数 $k_B$：

$$\boxed{\;S = k_B H = (k_B \ln 2)\,H_2\;}$$

这绝非巧合。正如 E. T. Jaynes 所强调的，平衡统计力学中的热力学熵本质上就是在给定宏观约束下对微观态缺失信息的度量；而 $k_B \ln 2 \approx 9.57 \times 10^{-24}\ \mathrm{J/K}$ 正是**热力学熵与信息比特之间的汇率**——抹平 1 bit 的微观不确定度，对应将物理熵降低 $k_B\ln 2$。

### 3.2 互信息与“测量不必耗能”的 Bennett 论证

设系统微观状态为 $X$，小妖记忆体状态为 $M$，联合分布为 $p(x, m)$。定义条件熵 $H(X\lvert M) \equiv -\sum_{x,m} p(x,m)\ln p(x\lvert m) = H(X,M) - H(M)$，以及刻画两者关联强度的**互信息（mutual information）**：

$$\boxed{\;I(X:M) \equiv H(X) - H(X\lvert M) = H(M) - H(M\lvert X) = \sum_{x,m} p(x,m)\ln\frac{p(x,m)}{p(x)p(m)} \ge 0\;}$$

互信息非负（由 Jensen 不等式即得），且具有对称性：$I(X:M)$ 既表示“知道测量结果 $M$ 后，系统 $X$ 的不确定度减少了多少”，也表示“$M$ 忠实记录了多少关于 $X$ 的信息”。对无误差测量，$H(M\lvert X) = 0$，于是 $I(X:M) = H(M) = H(X)$。

在 1929 至 1960 年代的三十余年间，包括 Szilard 本人与 Léon Brillouin（1951）在内的多数物理学家曾认为，拯救第二定律的代价出在**测量环节**——例如 Brillouin 分析说，小妖为了在温度 $T$ 的黑体辐射背景中“看见”分子，必须发射频率满足 $h\nu \gg k_B T$ 的探测光子，从而耗散远超 $k_B T\ln 2$ 的自由能。

1973–1982 年，Charles Bennett 彻底推翻了“测量必然耗能”的观点。关键在于区分**已知初态的拷贝**与**覆盖旧记忆**：

- 若记忆体 $M$ 事先已处于确定的标准空白态 $m = 0$，则将系统态 $x \in \{0, 1\}$ 无误差写入记忆体的映射为 $(0, 0) \mapsto (0, 0)$、$(1, 0) \mapsto (1, 1)$。这一操作是一一对应的，可自然延拓为定义在全部四个联合态上的可逆受控非门（`CNOT`）：$(x, m) \mapsto (x, m \oplus x)$。
- 物理上，把记忆体建模为对称双势阱中的一个粒子，初始锁定在左阱（`0` 态）。测量时，先准静态缓慢降低中间势垒，再施加一个由系统状态 $x$ 决定的微小偏置场将粒子准静态引导至与 $x$ 对应的势阱，最后重新升起势垒并撤去偏置场。在准静态极限下，每一步都与热库保持平衡，**测量过程消耗的净功与耗散的热量均可任意趋近于零**。
- 从熵账本看，测量前 $H(X, M)_{\mathrm{init}} = H(X) + H(M)_{\mathrm{init}} = \ln 2 + 0 = \ln 2$；测量后 $H(X, M)_{\mathrm{final}} = H(X) + H(M) - I(X:M) = \ln 2 + \ln 2 - \ln 2 = \ln 2$。联合系统的总熵在测量中**完全守恒**！测量并未压缩相空间，只是把 $X$ 与 $M$ 原本独立的自由度锁定成了强关联态。

## 4. Landauer 原理与 Bennett 对 Maxwell 妖的终结

### 4.1 逻辑不可逆性与相空间压缩：Landauer 原理（1961）

既然测量可以可逆无耗散地完成，真正不可避免的热力学代价隐藏在循环的最后一步：**重置/擦除记忆体**（`RESET` 操作）。

所谓擦除 1 bit 记忆，是指无论记忆体当前处于 `0` 还是 `1`，都用同一套不依赖当前内容的确定性协议将其强制归零：

$$\{0, 1\} \longrightarrow \{0\}.$$

这是一个**多对一的逻辑不可逆映射**（仅凭输出 `0` 无法反推擦除前的输入是 `0` 还是 `1`）。Rolf Landauer 在 1961 年指出，逻辑不可逆操作必然伴随物理相空间压缩，从而存在不可逾越的最低耗散热下限。我们可以用两条相互印证的路径严格证明 **Landauer 原理**：

**路径一：Liouville 定理（或量子幺正性）证明**

将“1 bit 记忆体 $M$ + 温度为 $T$ 的热库 $B$”视为一个孤立的哈密顿复合系统。根据 [第 7 章](07-microcanonical-ensemble.md)的经典 Liouville 定理（或 [第 11 章](11-quantum-ensembles-density-matrix.md)的量子幺正演化），孤立复合系统的细粒化相空间总体积 $\Omega_{\mathrm{tot}}$（或总细粒化熵）严格守恒。

擦除前，记忆体等概率处于两个宏观可分辨的等体积相空间单元之一（分别代表 `0` 和 `1`），所占有效相空间体积为 $\Omega_{M,\mathrm{init}} = 2\Omega_0$；擦除后，所有相点都被强制压缩进代表 `0` 的单个单元，体积缩减为 $\Omega_{M,\mathrm{final}} = \Omega_0$。因此记忆体的熵变化为

$$\Delta S_M = k_B \ln\!\left(\frac{\Omega_0}{2\Omega_0}\right) = -k_B \ln 2.$$

由于总熵不能减少（$\Delta S_{\mathrm{tot}} = \Delta S_M + \Delta S_B \ge 0$），相空间体积在记忆体自由度上被压掉的因子 $2$，必须以热库相空间体积至少膨胀 $2$ 倍的方式补偿，即 $\Delta S_B = Q_{\mathrm{erase}}/T \ge k_B\ln 2$，立得 **Landauer 原理**：

$$\boxed{\;Q_{\mathrm{erase}} \ge k_B T \ln 2\;}$$

若擦除前记忆体服从一般概率分布 $\{p_i\}$（初始熵 $S_M = k_B H(M)$），将其重置为确定纯态（末态熵为 $0$）的广义 Landauer 下限即为

$$Q_{\mathrm{erase}} \ge k_B T\,H(M) = -k_B T \sum_i p_i \ln p_i.$$

**路径二：单分子记忆盒显式实现**

直接用另一个单分子盒子作 1 bit 记忆体（分子在左半盒 $V/2$ 记为 `0`，右半盒记为 `1`），且擦除协议不知道分子当前在哪一侧（$p_0 = p_1 = 1/2$）：

1. **抽去中央隔板**：由于记忆体初始分布已是左、右各半，抽去隔板前后概率密度 $\rho(x)$ 在整个体积 $V$ 上本来就是均匀的，因此此步不做功、不放热、不改变分布熵。
2. **等温准静态压缩**：用活塞从右端向左端缓慢将盒子由体积 $V$ 压缩至 $V/2$，同时保持与热库 $T$ 接触。外界对记忆体做的最小功为

$$W_{\mathrm{erase}} = -\int_{V}^{V/2} \frac{k_B T}{V'}\,\mathrm{d}V' = k_B T\ln 2.$$

由于单分子理想气体等温过程 $\Delta U_M = 0$，外界输入的功全部转化为耗散进热库的热量：$Q_{\mathrm{erase}} = W_{\mathrm{erase}} = k_B T\ln 2$。
3. **插回隔板**：此时右半盒为空，分子必定位于左半盒，记忆体确定归零。

若压缩速度有限（非准静态），摩擦与不可逆耗散会使 $W_{\mathrm{erase}} = Q_{\mathrm{erase}} \gt k_B T\ln 2$，从而验证 $k_B T\ln 2$ 确实是可达到的紧下界。

### 4.2 账本结算：Bennett 对 Maxwell 妖的终结

1982 年，Bennett 将可逆测量与 Landauer 原理拼在一起，彻底终结了延续百年的 Maxwell 妖佯谬。下表逐项核对“单分子气体 + 1 bit 记忆体 $M$ + 温度 $T$ 热库 $B$”在完整闭合循环中的熵与功账本（理想准静态极限）：

| 循环步骤 | 气体熵变 $\Delta S_{\mathrm{gas}}$ | 记忆体熵变 $\Delta S_M$ | 联合熵变 $\Delta S_{\mathrm{gas},M}$ | 热库熵变 $\Delta S_B$ | 提取的功 $W_{\mathrm{ext}}$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 1. 中央插入隔板 | $0$ | $0$ | $0$ | $0$ | $0$ |
| 2. 可逆测量写入 $M$ | $0$ | $+k_B\ln 2$ | $0$（关联抵消） | $0$ | $0$ |
| 3. 反馈等温膨胀至 $V$ | $0$ | $0$ | $+k_B\ln 2$（关联耗尽） | $-k_B\ln 2$ | $+k_B T\ln 2$ |
| 4. 抽出隔板 | $0$ | $0$ | $0$ | $0$ | $0$ |
| 5. Landauer 擦除 $M \to 0$ | $0$ | $-k_B\ln 2$ | $-k_B\ln 2$ | $+k_B\ln 2$ | $-k_B T\ln 2$ |
| **完整循环净计** | **$0$** | **$0$** | **$0$** | **$\ge 0$** | **$\le 0$** |

表中的深层物理图景极其清晰：

- 若不执行第 5 步，Maxwell 妖看似从单一热库白赚了 $k_B T\ln 2$ 的功，但代价是把一条低熵空白存储带写满了随机比特——**一条写满 `0` 的空白磁带本身就是一种低熵热力学燃料（信息库）**，它能像高能燃料一样驱动热机从单一热库提功，直到空白带耗尽。
- 一旦执行第 5 步清空记忆以闭合循环，至少须耗功 $W_{\mathrm{erase}} \ge k_B T\ln 2$ 并向热库放热 $Q_{\mathrm{erase}} \ge k_B T\ln 2$，恰好完全抵消第 3 步赚取的功。最终净提取功 $W_{\mathrm{net}} \le 0$、宇宙总熵变 $\Delta S_{\mathrm{tot}} \ge 0$，热力学第二定律完好无损。

### 4.3 联动数字电路：不可逆计算的终极能耗下限与可逆计算

Landauer 原理直接为[数字电路书](../../digital-design/README.md)中讨论的所有经典数字计算机划定了不可突破的物理底线。

在常规 CMOS 组合逻辑与时序逻辑中，绝大多数基础逻辑门（如 `AND`、`OR`、`NAND`、`NOR`、`XOR`）都是**二进一出**的逻辑不可逆门，而触发器与寄存器每次时钟沿写入新数据都会覆写并擦除旧比特。每擦除 1 bit 信息，在室温 $T = 300\ \mathrm{K}$ 下必然耗散至少

$$E_{\mathrm{Landauer}}(300\ \mathrm{K}) = k_B T \ln 2 \approx 1.3806 \times 10^{-23}\ \mathrm{J/K} \times 300\ \mathrm{K} \times 0.6931 \approx 2.87 \times 10^{-21}\ \mathrm{J} \approx 17.9\ \mathrm{meV}.$$

作为对照，当代先进制程 CMOS 晶体管单次翻转的动态功耗 $E_{\mathrm{sw}} \sim \frac{1}{2} C V_{DD}^2$ 仍在 $10^{-16}\text{–}10^{-15}\ \mathrm{J}$ 量级，距 Landauer 极限尚有约 $4\text{–}5$ 个数量级的工程裕度（主要消耗在克服热噪声误码所需的电压裕量、互连寄生电容充放电与静态漏电流上）。但随着器件尺度逼近分子极限，Landauer 原理指出了根本出路：**只有擦除信息才必然耗散，计算本身并不必然耗散**。

若改用输入输出一一映射的**可逆逻辑门**（例如三比特可逆通用的 Toffoli 门 $(a,b,c) \mapsto (a, b, c \oplus ab)$ 或 Fredkin 受控交换门），配合 Bennett 提出的“正向计算 $\to$ 拷贝结果 $\to$ 逆向反计算回收垃圾比特”范式，逻辑电路在原则上可以不擦除任何比特，从而在绝热准静态操作下突破 $k_B T\ln 2$ 的每步能耗壁垒。这一思想不仅催生了绝热 CMOS 电路，更构成了幺正量子计算线路（所有量子门必须可逆幺正）的物理基石。

## 5. 随机热力学与涨落定理

Szilard 引擎把热力学带入了单分子领域：当系统能量尺度只有几个 $k_B T$、远离热力学极限 $N \to \infty$ 时，功 $W$、热量 $Q$ 和熵产生 $\Delta S_{\mathrm{tot}}$ 不再是确定数，而是随微观初态与热库随机碰撞剧烈起伏的**随机变量**。那么，在任意快、任意远离平衡态的驱动过程中，热力学第二定律还成立吗？20 世纪 90 年代末发展起来的**随机热力学（stochastic thermodynamics）**给出了震撼的回答：第二定律不仅依然成立，而且从粗糙的不等式升级为了一组**精确等式**——**涨落定理（fluctuation theorems）**。

### 5.1 Jarzynski 等式（1997）：从非平衡功重构平衡自由能

考虑一个受外部可控参数 $\lambda(t)$ 调控的经典系统，哈密顿量为 $H(\Gamma; \lambda)$，其中 $\Gamma = (\mathbf{q}, \mathbf{p})$ 为系统相空间点。在 $t = 0$ 时，$\lambda(0) = A$，系统先与温度为 $T$ 的热库充分接触达到正则平衡态：

$$\rho_A(\Gamma_0) = \frac{e^{-\beta H(\Gamma_0; A)}}{Z_A}, \qquad Z_A = \int \mathrm{d}\Gamma_0\,e^{-\beta H(\Gamma_0; A)}, \qquad F_A = -k_B T \ln Z_A.$$

随后从 $t = 0$ 到 $t = \tau$，按某条确定性协议 $\lambda(t)$ 将参数由 $A$ 驱动至 $\lambda(\tau) = B$。驱动速度可以**任意快**，使末态严重偏离平衡态。为使推导最透明，先假定在驱动时段 $(0, \tau)$ 内系统与热库断开、按哈密顿方程孤立演化（稍后 5.2 节将推广至全程耦合热库的随机动力学）。

孤立哈密顿演化决定了一个从初态 $\Gamma_0$ 到末态 $\Gamma_\tau = \Phi_\tau(\Gamma_0)$ 的一一正则变换，且全程无热交换，故沿单条轨线外界对系统做的功严格等于系统能量增量：

$$W(\Gamma_0) = H(\Gamma_\tau; B) - H(\Gamma_0; A).$$

由于初态 $\Gamma_0$ 从正则系综 $\rho_A$ 中随机抽样，$W$ 是随机变量。现在计算指数平均 $\langle e^{-\beta W}\rangle$：

$$\big\langle e^{-\beta W} \big\rangle = \int \mathrm{d}\Gamma_0\,\rho_A(\Gamma_0)\,e^{-\beta[H(\Gamma_\tau; B) - H(\Gamma_0; A)]} = \int \mathrm{d}\Gamma_0\,\frac{e^{-\beta H(\Gamma_0; A)}}{Z_A}\,e^{-\beta H(\Gamma_\tau; B) + \beta H(\Gamma_0; A)} = \frac{1}{Z_A} \int \mathrm{d}\Gamma_0\,e^{-\beta H(\Gamma_\tau; B)}.$$

关键一步来了：根据 Liouville 定理，哈密顿流保相空间体积，雅可比行列式 $\lvert \partial \Gamma_\tau / \partial \Gamma_0 \rvert = 1$，故可将积分变量无损地替换为 $\Gamma_\tau$：

$$\big\langle e^{-\beta W} \big\rangle = \frac{1}{Z_A} \int \mathrm{d}\Gamma_\tau\,e^{-\beta H(\Gamma_\tau; B)} = \frac{Z_B}{Z_A} = e^{-\beta(F_B - F_A)}.$$

记末态若重新与温度 $T$ 的热库平衡时的平衡自由能差为 $\Delta F \equiv F_B - F_A$，便得到著名的 **Jarzynski 等式（Jarzynski equality）**：

$$\boxed{\;\big\langle e^{-\beta W} \big\rangle = e^{-\beta \Delta F}\;}$$

这一短短四行推导出的等式蕴含三个惊人推论：

1. **一行推出热力学第二定律**：因为函数 $f(x) = e^{-x}$ 严格凸（$f''(x) = e^{-x} \gt 0$），应用 **Jensen 不等式** $\langle e^{-\beta W}\rangle \ge e^{-\beta\langle W\rangle}$，立得

$$e^{-\beta\Delta F} = \big\langle e^{-\beta W} \big\rangle \ge e^{-\beta\langle W\rangle} \implies \boxed{\;\langle W \rangle \ge \Delta F\;}$$

等号仅当 $W$ 无涨落（准静态可逆过程）时成立。定义平均**耗散功** $W_{\mathrm{diss}} \equiv \langle W\rangle - \Delta F \ge 0$。
2. **微观瞬间“违背”第二定律的存在性与指数抑制**：改写 Jarzynski 等式为 $\langle e^{-\beta(W - \Delta F)}\rangle = 1$。只要过程不可逆（$\langle W\rangle \gt \Delta F$），就**必然存在**若干轨线满足 $W \lt \Delta F$（否则每条轨线都有 $e^{-\beta(W-\Delta F)} \lt 1$，其平均不可能等于 $1$！）。这些“瞬间反常”轨线的概率有多大？对非负随机变量 $Y = e^{-\beta(W-\Delta F)}$ 用 Markov 不等式，对任意违背幅度 $\zeta \gt 0$：

$$\boxed{\;P(W \le \Delta F - \zeta) = P\!\left(e^{-\beta(W - \Delta F)} \ge e^{\beta\zeta}\right) \le e^{-\beta\zeta}\,\big\langle e^{-\beta(W-\Delta F)}\big\rangle = e^{-\zeta/(k_B T)}\;}$$

可见，在微观单分子实验中，$\zeta \sim k_B T$ 级别的“暂态违背”具有 $O(1)$ 的可观测概率；而在宏观尺度，$\zeta \sim N k_B T$ 的违背概率被压制到 $\sim e^{-N}$，在宇宙年龄内绝无可能发生。
3. **非平衡测量平衡量**：即使系统末态从未达到平衡，只要反复做快速非平衡拉伸（例如用光镊快速拉开单条 RNA 分子）并统计 $e^{-\beta W}$ 的系综平均，原则上就能精确还原平衡自由能差 $\Delta F$。不过实际应用中，当 $\beta W_{\mathrm{diss}} \gg 1$ 时，指数平均由极罕见的 $W \lt \Delta F$ 尾部轨线主导，采样收敛会变得极慢。

### 5.2 Crooks 涨落定理（1999）：正向与逆向过程的时间反演对称性

现在把热库耦合全程纳入，并在单条随机轨线层面揭示时间反演对称性如何主宰熵产生。设系统与温度 $T$ 的热库持续接触，采用离散时间步 $n = 1, 2, \dots, N$ 描述演化：在第 $n$ 步，先固定微观态 $x_{n-1}$ 将外参从 $\lambda_{n-1}$ 切换为 $\lambda_n$（外界做功 $\delta W_n = E(x_{n-1}; \lambda_n) - E(x_{n-1}; \lambda_{n-1})$），再固定 $\lambda_n$ 让系统在热库驱动下按马尔可夫转移概率 $T_{\lambda_n}(x_{n-1} \to x_n)$ 跃迁（系统从热库吸热 $\delta Q_n = E(x_n; \lambda_n) - E(x_{n-1}; \lambda_n)$）。沿整条轨线 $\mathbf{x} = (x_0, x_1, \dots, x_N)$，轨迹级第一定律严格成立：

$$W[\mathbf{x}] + Q[\mathbf{x}] = \sum_{n=1}^{N}\big(\delta W_n + \delta Q_n\big) = E(x_N; B) - E(x_0; A) = \Delta E[\mathbf{x}].$$

由于热库始终处于温度 $T$ 的平衡态，每一步热跃迁满足**局域细致平衡（微观可逆性）**：

$$\frac{T_{\lambda_n}(x_{n-1} \to x_n)}{T_{\lambda_n}(x_n \to x_{n-1})} = \exp\!\Big[-\beta\big(E(x_n;\lambda_n) - E(x_{n-1};\lambda_n)\big)\Big] = e^{-\beta\,\delta Q_n}.$$

现在对比两个实验协议：

- **正向过程 $F$**：从 $A$ 处平衡态 $\rho_A(x_0) = e^{-\beta E(x_0;A)}/Z_A$ 出发，按 $\lambda_0 = A \to \lambda_1 \to \dots \to \lambda_N = B$ 驱动，实现轨线 $\mathbf{x} = (x_0, \dots, x_N)$ 的概率为 $\mathcal{P}_F[\mathbf{x}] = \rho_A(x_0)\prod_{n=1}^{N} T_{\lambda_n}(x_{n-1}\to x_n)$。
- **逆向过程 $R$**：从 $B$ 处平衡态 $\rho_B(x_N) = e^{-\beta E(x_N;B)}/Z_B$ 出发，按时间反演协议 $\lambda_N = B \to \dots \to \lambda_0 = A$ 驱动，实现时间反演轨线 $\tilde{\mathbf{x}} = (x_N, \dots, x_0)$ 的概率为 $\mathcal{P}_R[\tilde{\mathbf{x}}] = \rho_B(x_N)\prod_{n=1}^{N} T_{\lambda_n}(x_n\to x_{n-1})$。注意逆向轨线所做的功恰好反号：$W_R[\tilde{\mathbf{x}}] = -W_F[\mathbf{x}]$。

直接求两条共轭轨线的路径概率之比：

$$\frac{\mathcal{P}_F[\mathbf{x}]}{\mathcal{P}_R[\tilde{\mathbf{x}}]} = \frac{e^{-\beta E(x_0;A)}/Z_A}{e^{-\beta E(x_N;B)}/Z_B}\prod_{n=1}^{N} e^{-\beta\,\delta Q_n} = \frac{Z_B}{Z_A}\,e^{\beta(\Delta E[\mathbf{x}] - Q[\mathbf{x}])} = e^{\beta(W_F[\mathbf{x}] - \Delta F)}.$$

注意到右端仅依赖于轨线总功 $W_F[\mathbf{x}]$！将所有满足 $W_F[\mathbf{x}] = W$ 的正向轨线求和（同时对应 $W_R[\tilde{\mathbf{x}}] = -W$ 的逆向轨线）：

$$P_F(W) = \sum_{\mathbf{x}}\mathcal{P}_F[\mathbf{x}]\,\delta\big(W - W_F[\mathbf{x}]\big) = e^{\beta(W-\Delta F)}\sum_{\tilde{\mathbf{x}}}\mathcal{P}_R[\tilde{\mathbf{x}}]\,\delta\big(-W - W_R[\tilde{\mathbf{x}}]\big) = e^{\beta(W-\Delta F)} P_R(-W).$$

于是得到 **Crooks 涨落定理（Crooks fluctuation theorem）**：

$$\boxed{\;\frac{P_F(W)}{P_R(-W)} = e^{\beta(W - \Delta F)}\;}$$

Crooks 定理比 Jarzynski 等式更强、更直观：

1. **一步还原 Jarzynski 等式**：移项并对 $W \in (-\infty, +\infty)$ 积分，利用 $\int P_R(-W)\,\mathrm{d}W = 1$，立刻得 $\langle e^{-\beta W}\rangle_F = \int P_F(W)e^{-\beta W}\,\mathrm{d}W = e^{-\beta\Delta F}$。
2. **自由能测量的交点法**：正向分布 $P_F(W)$ 与翻转后的逆向分布 $P_R(-W)$ 必然在 **$W^* = \Delta F$ 处唯一相交**。在单分子实验中（如 Collin et al. 2005 拉伸 RNA 发夹），直接找两条直方图的交点比计算指数平均 $\langle e^{-\beta W}\rangle$ 稳定得多。
3. **时间之箭的信息论度量**：当端点均为平衡态时，耗散功对应的总熵产生恰为 $\Delta S_{\mathrm{tot}}[\mathbf{x}] = (W_F[\mathbf{x}] - \Delta F)/T = k_B \ln(\mathcal{P}_F[\mathbf{x}]/\mathcal{P}_R[\tilde{\mathbf{x}}])$。对所有正向轨线求平均，便把热力学**时间之箭**（第 19 章）精确写成了正向与逆向轨线分布之间的 **Kullback–Leibler 散度（相对熵）**：

$$\langle \Delta S_{\mathrm{tot}} \rangle = k_B \sum_{\mathbf{x}} \mathcal{P}_F[\mathbf{x}]\ln\frac{\mathcal{P}_F[\mathbf{x}]}{\mathcal{P}_R[\tilde{\mathbf{x}}]} \equiv k_B\,D_{\mathrm{KL}}\!\big(\mathcal{P}_F \,\lVert\, \mathcal{P}_R\big) \ge 0.$$

宏观不可逆性的本质一目了然：**熵产生越大，正向演化与时间反演演化在统计上越容易被区分**；当且仅当 $\mathcal{P}_F \equiv \mathcal{P}_R$（可逆准静态过程）时，熵产生才为零。

## 6. 含反馈控制的广义涨落定理：Sagawa–Ueda 等式

前半章讨论了 Maxwell 妖利用互信息提功，后半章推导了无反馈过程的 Jarzynski 与 Crooks 定理。2010 年，Takahiro Sagawa 与 Masahito Ueda 将这两条主线完美合龙，导出了包含测量与反馈控制的**广义 Jarzynski 等式**。

设想系统初始处于平衡态 $\rho_A(x_0)$。在 $t = 0$ 时，反馈控制器对 $x_0$ 做一次（可能带误差的）测量，以条件概率 $p(m\lvert x_0)$ 测得结果 $m$（边缘分布 $p(m) = \sum_{x_0}\rho_A(x_0)p(m\lvert x_0)$）。随后控制器**依据结果 $m$ 选择专属协议 $\lambda^{(m)}(t)$** 将系统由 $A$ 驱动至 $B_m$（自由能差记为 $\Delta F_m = F_{B_m} - F_A$）。

对单次实现的初态 $x_0$ 与测量值 $m$，定义**随机互信息（stochastic mutual information）**：

$$I(x_0, m) \equiv \ln\frac{p(m\lvert x_0)}{p(m)} = \ln\frac{p(x_0, m)}{\rho_A(x_0)\,p(m)},$$

它的系综平均恰好就是第 3 节定义的 Shannon 互信息 $\langle I\rangle = I(X_0:M)$。

现在固定结果 $m$，考察对应的逆向协议 $\lambda^{(m)}_R$（不带反馈，仅从末态平衡分布 $\rho_{B_m}(x_\tau)$ 出发按时间反演驱动）。由于给定 $m$ 后协议 $\lambda^{(m)}$ 是确定的，热库耦合动力学的局域细致平衡关系依然成立：

$$\frac{\mathcal{P}_F[\mathbf{x}\lvert x_0, m]}{\mathcal{P}_R[\tilde{\mathbf{x}}\lvert x_\tau, m]} = e^{-\beta Q[\mathbf{x}]}, \qquad \frac{\rho_A(x_0)}{\rho_{B_m}(x_\tau)} = e^{\beta(\Delta E[\mathbf{x}] - \Delta F_m)}.$$

两式相乘并利用轨迹第一定律 $W = \Delta E - Q$，得到联合概率 $\mathcal{P}_F[\mathbf{x}, m] = \rho_A(x_0)p(m\lvert x_0)\mathcal{P}_F[\mathbf{x}\lvert x_0, m]$ 满足

$$\mathcal{P}_F[\mathbf{x}, m]\,e^{-\beta(W[\mathbf{x}] - \Delta F_m) - I(x_0, m)} = \rho_A(x_0)p(m\lvert x_0)\mathcal{P}_F[\mathbf{x}\lvert x_0, m]\,e^{-\beta(W[\mathbf{x}] - \Delta F_m)}\frac{p(m)}{p(m\lvert x_0)} = p(m)\,\rho_{B_m}(x_\tau)\,\mathcal{P}_R[\tilde{\mathbf{x}}\lvert x_\tau, m].$$

假设每条逆向轨线都能由某个带非零概率 $p(m\lvert x_0) \gt 0$ 的正向初态到达（无绝对不可逆支集缺失），对所有轨线 $\mathbf{x}$ 与测量结果 $m$ 求和，右端按归一化积分为 $\sum_m p(m) \cdot 1 = 1$，立刻导出 **Sagawa–Ueda 广义 Jarzynski 等式**：

$$\boxed{\;\big\langle e^{-\beta(W - \Delta F) - I} \big\rangle = 1\;}$$

再次施展 Jensen 不等式，便得到**含信息反馈的广义热力学第二定律**：

$$\boxed{\;\langle W \rangle \ge \Delta F - k_B T\,I(X_0:M)\;}$$

在等温循环过程（$\Delta F = 0$）中，外界可提取的平均功 $W_{\mathrm{ext}} \equiv -\langle W\rangle$ 严格受限于所获取的互信息：

$$W_{\mathrm{ext}} \le k_B T\,I(X_0:M).$$

这一不等式优雅地把整章内容串成闭环：

- 对理想无误差的对称 Szilard 引擎，$I(X_0:M) = \ln 2$，给出紧上界 $W_{\mathrm{ext}} \le k_B T\ln 2$；若测量有噪声，互信息下降，可提取功上限随之平滑下降。
- 将此式与记忆体擦除的广义 Landauer 下限 $W_{\mathrm{erase}} \ge k_B T\,H(M)$ 联立，利用信息论恒等式 $H(M) - I(X_0:M) = H(M\lvert X_0) \ge 0$，立刻得到整个闭合循环的净功上限：

$$W_{\mathrm{ext}} - W_{\mathrm{erase}} \le k_B T\big[I(X_0:M) - H(M)\big] = -k_B T\,H(M\lvert X_0) \le 0.$$

只有当测量既无误差（$H(M\lvert X_0) = 0$）又全程准静态时，净功才能触及 $0$；任何测量噪声不仅白白浪费了记忆容量，还会使全循环产生额外的不可逆熵增 $k_B H(M\lvert X_0)$。2010 年，Toyabe 等人利用旋转电场中的单个胶体微珠与高速摄像反馈系统，首次在实验上直接检验了 Sagawa–Ueda 等式，真正把“Maxwell 妖”从纸面思想实验搬进了实验室。

## 小结

本章从 Maxwell 妖的思想实验出发，打通了信息论与非平衡统计力学的核心脉络：

1. **信息与熵的同一性**：Gibbs/von Neumann 热力学熵与 Shannon 信息熵仅差汇率 $k_B$（$1\ \mathrm{bit} \leftrightarrow k_B\ln 2$）；测量本身可以逻辑可逆地完成而不必耗散，真正锁定相空间压缩的是多对一的擦除操作。
2. **Landauer 原理与计算能耗下限**：重置 1 bit 记忆至少耗散 $Q_{\mathrm{erase}} \ge k_B T\ln 2$，既彻底终结了 Maxwell 妖佯谬，也为[数字电路书](../../digital-design/README.md)中的不可逆逻辑门划定了终极物理能耗极限，并指向可逆计算与幺正量子线路。
3. **非平衡涨落定理**：在远离平衡态的微观尺度，第二定律升级为精确等式——Jarzynski 等式 $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$、Crooks 定理 $P_F(W)/P_R(-W) = e^{\beta(W-\Delta F)}$ 与 Sagawa–Ueda 等式 $\langle e^{-\beta(W-\Delta F)-I}\rangle = 1$——既导出平均不等式，又定量刻画了反常涨落的指数抑制以及时间之箭的相对熵度量。

**通向下游的接口**：本章结束了全书“公理化与基础问题”部分。在后续第五部分（第 26–27 章非平衡浅尝）中，我们将看到 Jarzynski 与 Crooks 等式在近平衡线性响应极限下如何退化为经典的**涨落–耗散定理**（详见自检问题第 3 题）与 Onsager 倒易关系；而在量子力学书 [第 14 篇](../../quantum-mechanics/docs/14-measurement-epr-bell.md)中，经典互信息与 Landauer 原理还将进一步推广到量子纠缠与量子测量热力学。

## 自检问题

**1.** **不对称 Szilard 引擎**：假设隔板不是插在容器正中央，而是将体积 $V$ 分为左室 $pV$ 与右室 $(1-p)V$（$0 \lt p \lt 1$）。
(a) 设单分子处于左、右室的概率分别为 $p$ 与 $1-p$。小妖做无误差测量后，按结果令隔板向空室方向准静态等温膨胀至总体积 $V$，求单次循环提取的平均功 $\langle W_{\mathrm{ext}}\rangle$；
(b) 记忆体在膨胀后以概率 $p$ 处于 `L`、以概率 $1-p$ 处于 `R`，求将其无条件重置回标准态 `0` 所需的最小擦除热 $Q_{\mathrm{erase}}^{\min}$；
(c) 验证在任意 $p \in (0, 1)$ 下闭合循环的净功均满足 $\langle W_{\mathrm{ext}}\rangle - Q_{\mathrm{erase}}^{\min} = 0$，并指出 $p \to 0$ 与 $p = 1/2$ 两个极限的物理意义。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 平均提取功**：

- 若分子落在左室（概率 $p$），左室由初始体积 $pV$ 等温准静态膨胀至 $V$，提取的功为

$$W_L = \int_{pV}^{V} \frac{k_B T}{V'}\,\mathrm{d}V' = k_B T \ln\frac{1}{p} = -k_B T \ln p.$$

- 若分子落在右室（概率 $1-p$），右室由 $(1-p)V$ 膨胀至 $V$，提取的功为

$$W_R = \int_{(1-p)V}^{V} \frac{k_B T}{V'}\,\mathrm{d}V' = k_B T \ln\frac{1}{1-p} = -k_B T \ln(1-p).$$

按概率取系综平均，得

$$\langle W_{\mathrm{ext}} \rangle = p W_L + (1-p) W_R = -k_B T\big[p\ln p + (1-p)\ln(1-p)\big] = k_B T\,H(p),$$

其中 $H(p) \equiv -p\ln p - (1-p)\ln(1-p)$ 为二元 Shannon 熵（以 nat 计）。

**(b) 最小擦除热**：

测量后记忆体的状态分布为 $\{p, 1-p\}$，初始熵为 $S_{M,\mathrm{init}} = k_B H(p)$；擦除归零后处于确定纯态，末态熵 $S_{M,\mathrm{final}} = 0$。由广义 Landauer 原理（总熵增 $\Delta S_M + Q_{\mathrm{erase}}/T \ge 0$），最小擦除热为

$$Q_{\mathrm{erase}}^{\min} = -T\,\Delta S_M = k_B T\,H(p) = -k_B T\big[p\ln p + (1-p)\ln(1-p)\big].$$

（物理实现上，可设计一个不对称记忆盒，先撤掉处于 $pV$ 处的隔板，此时分子分布已是均匀的，无需做功；再等温压缩盒子至对应熵减的体积，或先用无损霍夫曼编码批量压缩记忆带再逐比特擦除，最小平均耗功恰为 $k_B T H(p)$。）

**(c) 闭合循环结算与极限检验**：

$$\langle W_{\mathrm{ext}} \rangle - Q_{\mathrm{erase}}^{\min} = k_B T\,H(p) - k_B T\,H(p) = 0,$$

对一切 $0 \lt p \lt 1$ 严格抵消，第二定律始终成立。

- 当 $p = 1/2$ 时，$H(1/2) = \ln 2$ 达到极大值，还原标准 Szilard 引擎结果 $k_B T\ln 2$。
- 当 $p \to 0$ 时，分子几乎确定在右室，测量几乎不提供新信息，$H(p) \to 0$，可提取的平均功与擦除代价同时趋于零（尽管极罕见落入左室时单次可提取极大功 $-k_B T\ln p$，但被极小概率 $p$ 乘积压制：$\lim_{p\to 0}(-p\ln p) = 0$）。

</details>

**2.** **不可逆逻辑门的 Landauer 最小能耗**：考察一个两输入、一输出的经典逻辑与门（`AND`），设两个输入比特独立且等概率取 `0` 或 `1`（各 $50\%$），电路在室温 $T = 300\ \mathrm{K}$ 下运行。
(a) 计算输入熵 $H_2(\mathrm{in})$、输出熵 $H_2(\mathrm{out})$ 以及每次 `AND` 运算不可逆丢失的比特数 $\Delta H_2$；
(b) 计算每次 `AND` 运算的 Landauer 最小耗散热（同时以 $k_B T$ 和焦耳 $\mathrm{J}$ 表示）；
(c) 对比一进一出的 `NOT` 门与二进二出的 `CNOT` 门，说明为何它们的 Landauer 下限为零。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 输入/输出熵与信息丢失**：

两个输入比特独立等概率，四个输入组合 `00`, `01`, `10`, `11` 各以概率 $1/4$ 出现，故输入熵为

$$H_2(\mathrm{in}) = -\sum_{i=1}^{4} \frac{1}{4}\log_2\frac{1}{4} = 2\ \mathrm{bit}.$$

`AND` 门仅在输入 `11` 时输出 `1`（概率 $1/4$），其余三种情况输出 `0`（概率 $3/4$），故输出熵为

$$H_2(\mathrm{out}) = -\frac{1}{4}\log_2\frac{1}{4} - \frac{3}{4}\log_2\frac{3}{4} = \frac{1}{4}\cdot 2 - \frac{3}{4}(\log_2 3 - 2) = 2 - \frac{3}{4}\log_2 3 \approx 0.8113\ \mathrm{bit}.$$

因此每次 `AND` 运算不可逆销毁的信息量为

$$\Delta H_2 = H_2(\mathrm{in}) - H_2(\mathrm{out}) = \frac{3}{4}\log_2 3 \approx 1.1887\ \mathrm{bit}.$$

**(b) Landauer 最小耗散热**：

转换回自然对数（nat），$\Delta H = (\ln 2)\,\Delta H_2 = \frac{3}{4}\ln 3 \approx 0.8240\ \mathrm{nat}$。由广义 Landauer 原理，每次 `AND` 运算向热库耗散的最小热量为

$$Q_{\mathrm{AND}}^{\min} = k_B T\,\Delta H = \left(\frac{3}{4}\ln 3\right) k_B T \approx 0.8240\,k_B T = 1.1887\,(k_B T\ln 2).$$

代入室温 $T = 300\ \mathrm{K}$ 与 $k_B = 1.3806 \times 10^{-23}\ \mathrm{J/K}$：

$$Q_{\mathrm{AND}}^{\min} \approx 0.8240 \times 1.3806 \times 10^{-23} \times 300 \approx 3.41 \times 10^{-21}\ \mathrm{J}.$$

**(c) 与 `NOT` 门及 `CNOT` 门的对比**：

- `NOT` 门（`0` $\leftrightarrow$ `1`）与 `CNOT` 门（$(a,b) \mapsto (a, a\oplus b)$）都是输入空间到输出空间的**双射（一一映射）**，即逻辑可逆门。
- 对任意输入分布，双射仅仅重排概率标签，满足 $H_2(\mathrm{out}) = H_2(\mathrm{in})$，因而 $\Delta H_2 = 0$，物理相空间体积无需压缩，Landauer 最小耗散热严格为零。

</details>

**3.** **高斯功分布、涨落–耗散定理与反常涨落概率**：在近平衡线性响应区间的缓慢驱动过程中，随机功 $W$ 通常近似服从高斯分布：

$$P(W) = \frac{1}{\sqrt{2\pi\sigma_W^2}}\exp\!\left[-\frac{(W - \langle W\rangle)^2}{2\sigma_W^2}\right].$$

(a) 将该分布代入 Jarzynski 等式 $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$，严格推导出耗散功与功方差的精确关系（涨落–耗散关系）：

$$W_{\mathrm{diss}} \equiv \langle W\rangle - \Delta F = \frac{\beta}{2}\sigma_W^2 = \frac{\sigma_W^2}{2 k_B T};$$

(b) 验证只要存在非零功涨落（$\sigma_W \gt 0$），就必然存在有限概率观测到 $W \lt \Delta F$，并求当 $\sigma_W = 2 k_B T$ 时该反常概率 $P(W \lt \Delta F)$ 的精确表达式（用误差函数 $\mathrm{erfc}$）与数值近似。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 由 Jarzynski 等式导出涨落–耗散关系**：

直接计算高斯分布的指数矩（令 $u = W - \langle W\rangle$ 并配方）：

$$\big\langle e^{-\beta W} \big\rangle = e^{-\beta\langle W\rangle} \int_{-\infty}^{\infty} \frac{\mathrm{d}u}{\sqrt{2\pi\sigma_W^2}}\exp\!\left(-\frac{u^2}{2\sigma_W^2} - \beta u\right).$$

对指数项配方：

$$-\frac{u^2}{2\sigma_W^2} - \beta u = -\frac{1}{2\sigma_W^2}\left(u + \beta\sigma_W^2\right)^2 + \frac{1}{2}\beta^2\sigma_W^2.$$

完成标准高斯积分后得

$$\big\langle e^{-\beta W} \big\rangle = \exp\!\left(-\beta\langle W\rangle + \frac{1}{2}\beta^2\sigma_W^2\right).$$

将其与 Jarzynski 等式 $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$ 比较指数部分：

$$-\beta\langle W\rangle + \frac{1}{2}\beta^2\sigma_W^2 = -\beta\Delta F \implies \langle W\rangle - \Delta F = \frac{\beta}{2}\sigma_W^2 = \frac{\sigma_W^2}{2 k_B T}.$$

这正是近平衡线性响应区间的**涨落–耗散定理**：不可逆耗散功 $W_{\mathrm{diss}}$ 严格正比于功的涨落方差 $\sigma_W^2$，且耗散为零当且仅当涨落消失。

**(b) 瞬间违背第二定律的概率**：

由 (a)，$\Delta F = \langle W\rangle - \frac{\beta}{2}\sigma_W^2$，于是

$$P(W \lt \Delta F) = \int_{-\infty}^{\Delta F} \frac{\mathrm{d}W}{\sqrt{2\pi\sigma_W^2}}\exp\!\left[-\frac{(W-\langle W\rangle)^2}{2\sigma_W^2}\right].$$

作变量替换 $t = (\langle W\rangle - W)/(\sqrt{2}\sigma_W)$，积分下限对应 $t_0 = (\langle W\rangle - \Delta F)/(\sqrt{2}\sigma_W) = \beta\sigma_W / (2\sqrt{2})$：

$$P(W \lt \Delta F) = \frac{1}{\sqrt{\pi}}\int_{t_0}^{\infty} e^{-t^2}\,\mathrm{d}t = \frac{1}{2}\,\mathrm{erfc}\!\left(\frac{\beta\sigma_W}{2\sqrt{2}}\right).$$

由于 $\mathrm{erfc}(x) \gt 0$ 对一切有限 $x$ 成立，只要 $\sigma_W \gt 0$，必有 $P(W \lt \Delta F) \gt 0$（且随 $\sigma_W \to 0^+$ 趋近于 $1/2$，随 $\beta\sigma_W \gg 1$ 按高斯尾部指数压制）。

当 $\sigma_W = 2 k_B T$（即 $\beta\sigma_W = 2$）时，$t_0 = 2/(2\sqrt{2}) = 1/\sqrt{2} \approx 0.7071$，此时 $W_{\mathrm{diss}} = 2 k_B T$，反常概率为

$$P(W \lt \Delta F) = \frac{1}{2}\,\mathrm{erfc}\!\left(\frac{1}{\sqrt{2}}\right) = \Phi(-1) \approx 0.1587 \quad (\text{约 } 15.9\%),$$

其中 $\Phi$ 为标准正态累积分布函数。在纳米尺度下，竟有近六分之一的实验轨线表现为“瞬间耗散为负”！

</details>

**4.** **含测量误差的 Szilard 引擎与 Sagawa–Ueda 上界饱和**：在对称 Szilard 引擎（初始隔板在中央 $V/2$，$p(L) = p(R) = 1/2$）中，小妖的测量存在对称比特翻转误差 $\varepsilon \in (0, 1/2)$，即

$$p(m = L \lvert x = L) = p(m = R \lvert x = R) = 1 - \varepsilon, \qquad p(m = R \lvert x = L) = p(m = L \lvert x = R) = \varepsilon.$$

若测错时仍把隔板推到底，分子会被压缩进零体积导致耗散发散。为此，小妖采用保守反馈协议：若测得 $m = L$，就将隔板缓慢向右推至左室体积为 $\alpha V$（$1/2 \le \alpha \lt 1$，右室体积为 $(1-\alpha)V$），再抽出隔板；若测得 $m = R$，对称地向左推至右室体积为 $\alpha V$。
(a) 计算该协议下的平均提取功 $\langle W_{\mathrm{ext}}(\alpha)\rangle$；
(b) 求使平均提取功最大的最优膨胀比 $\alpha^*$ 及最大平均提取功 $\langle W_{\mathrm{ext}}\rangle_{\max}$；
(c) 直接计算互信息 $I(X:M)$，验证 $\langle W_{\mathrm{ext}}\rangle_{\max} = k_B T\,I(X:M)$ 恰好饱和 Sagawa–Ueda 不等式。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 平均提取功**：

- **测量正确（概率 $1 - \varepsilon$）**：分子所在隔室由 $V/2$ 准静态等温膨胀至 $\alpha V$，提取的功为

$$W_{\mathrm{ok}} = \int_{V/2}^{\alpha V} \frac{k_B T}{V'}\,\mathrm{d}V' = k_B T\ln(2\alpha).$$

- **测量错误（概率 $\varepsilon$）**：分子实际在另一侧，其隔室反被压缩，体积由 $V/2$ 缩至 $(1-\alpha)V$，提取的功（实为负值）为

$$W_{\mathrm{err}} = \int_{V/2}^{(1-\alpha)V} \frac{k_B T}{V'}\,\mathrm{d}V' = k_B T\ln\big[2(1-\alpha)\big].$$

因此平均提取功为

$$\langle W_{\mathrm{ext}}(\alpha) \rangle = (1-\varepsilon)W_{\mathrm{ok}} + \varepsilon W_{\mathrm{err}} = k_B T\Big[(1-\varepsilon)\ln(2\alpha) + \varepsilon\ln\big(2(1-\alpha)\big)\Big].$$

**(b) 最优膨胀比与最大平均提取功**：

对 $\alpha$ 求导并令其为零：

$$\frac{\mathrm{d}\langle W_{\mathrm{ext}}\rangle}{\mathrm{d}\alpha} = k_B T\left(\frac{1-\varepsilon}{\alpha} - \frac{\varepsilon}{1-\alpha}\right) = 0 \implies (1-\varepsilon)(1-\alpha^*) = \varepsilon\alpha^* \implies \alpha^* = 1 - \varepsilon.$$

检查二阶导数：$\frac{\mathrm{d}^2\langle W_{\mathrm{ext}}\rangle}{\mathrm{d}\alpha^2} = -k_B T\left[\frac{1-\varepsilon}{\alpha^2} + \frac{\varepsilon}{(1-\alpha)^2}\right] \lt 0$，确为唯一极大值（且因 $\varepsilon \lt 1/2$，满足 $1/2 \lt \alpha^* \lt 1$）。代入 $\alpha^* = 1 - \varepsilon$ 得

$$\langle W_{\mathrm{ext}}\rangle_{\max} = k_B T\Big[(1-\varepsilon)\ln\big(2(1-\varepsilon)\big) + \varepsilon\ln(2\varepsilon)\Big] = k_B T\Big[\ln 2 + (1-\varepsilon)\ln(1-\varepsilon) + \varepsilon\ln\varepsilon\Big].$$

**(c) 与互信息对照**：

由于对称性，测量结果的边缘分布为 $p(L) = p(R) = 1/2$，故 $H(M) = \ln 2$。给定分子真实位置 $x$ 时，测量结果分布为 $\{1-\varepsilon, \varepsilon\}$，条件熵为

$$H(M\lvert X) = -\big[(1-\varepsilon)\ln(1-\varepsilon) + \varepsilon\ln\varepsilon\big] \equiv h(\varepsilon).$$

于是互信息为

$$I(X:M) = H(M) - H(M\lvert X) = \ln 2 - h(\varepsilon) = \ln 2 + (1-\varepsilon)\ln(1-\varepsilon) + \varepsilon\ln\varepsilon.$$

与 (b) 的结果完全一致：

$$\langle W_{\mathrm{ext}}\rangle_{\max} = k_B T\,I(X:M),$$

精确饱和 Sagawa–Ueda 上界！直觉上，最优终点体积比 $\alpha^* : (1-\alpha^*) = (1-\varepsilon) : \varepsilon$ 正好等于测量后分子落在两室的后验概率之比——抽出隔板前两侧概率密度已经拉平，从而避免了任何不可逆的自由膨胀混合。

</details>

**5.** **一维谐振子瞬时淬火：Jarzynski 等式的精确解析检验**：考虑一维经典谐振子 $H(q, p; \kappa) = \frac{p^2}{2m} + \frac{1}{2}\kappa q^2$，初始处于温度 $T$、劲度系数 $\kappa_0$ 的正则平衡态。在 $t = 0$ 瞬间将劲度系数突变为 $\kappa_1$（瞬时淬火，坐标与动量来不及变化，极端远离准静态）。
(a) 写出单条轨线的功 $W(q_0)$，并在 $\kappa_1 \gt \kappa_0$ 时求出功的概率密度分布 $P(W)$；
(b) 分别计算平均功 $\langle W\rangle$ 与平衡自由能差 $\Delta F = F(\kappa_1) - F(\kappa_0)$，利用不等式 $x - 1 \ge \ln x$（$x \gt 0$）验证 $\langle W\rangle \ge \Delta F$；
(c) 直接对初始正则分布求积分，显式验证 Jarzynski 等式 $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$ 对任意 $\kappa_1 / \kappa_0 \gt 0$ 严格成立，并指出 $\kappa_1 \gt \kappa_0$ 时哪些初始相点贡献了 $W \lt \Delta F$ 的“反常”轨线。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 随机功及其概率分布**：

瞬时淬火时 $q_0, p_0$ 不变，动能项不变，外界做功完全等于势能突变：

$$W(q_0) = H(q_0, p_0; \kappa_1) - H(q_0, p_0; \kappa_0) = \frac{1}{2}(\kappa_1 - \kappa_0)q_0^2.$$

初始正则分布中坐标 $q_0$ 的边缘概率密度为高斯分布

$$\rho_0(q_0) = \sqrt{\frac{\beta\kappa_0}{2\pi}}\exp\!\left(-\frac{1}{2}\beta\kappa_0 q_0^2\right).$$

当 $\kappa_1 \gt \kappa_0$ 时，必有 $W \ge 0$。每个 $W \gt 0$ 对应两个对称位置 $q_0 = \pm\sqrt{2W/(\kappa_1 - \kappa_0)}$，由概率变换公式 $P(W)\,\mathrm{d}W = 2\rho_0(q_0)\,\mathrm{d}q_0$ 及 $\frac{\mathrm{d}q_0}{\mathrm{d}W} = \frac{1}{\sqrt{2(\kappa_1 - \kappa_0)W}}$，得

$$P(W) = 2\sqrt{\frac{\beta\kappa_0}{2\pi}}\exp\!\left(-\frac{\beta\kappa_0}{\kappa_1 - \kappa_0}W\right)\frac{1}{\sqrt{2(\kappa_1 - \kappa_0)W}} = \sqrt{\frac{\beta\kappa_0}{\pi(\kappa_1 - \kappa_0)W}}\exp\!\left(-\frac{\beta\kappa_0}{\kappa_1 - \kappa_0}W\right) \quad (W \gt 0).$$

**(b) 平均功、自由能差与第二定律**：

由经典能量均分定理，$\frac{1}{2}\kappa_0\langle q_0^2\rangle_0 = \frac{1}{2}k_B T$，即 $\langle q_0^2\rangle_0 = (\beta\kappa_0)^{-1}$，故平均功为

$$\langle W\rangle = \frac{1}{2}(\kappa_1 - \kappa_0)\langle q_0^2\rangle_0 = \frac{k_B T}{2}\left(\frac{\kappa_1}{\kappa_0} - 1\right).$$

一维经典谐振子的正则配分函数为

$$Z(\kappa) = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty}\frac{\mathrm{d}q\,\mathrm{d}p}{h}\exp\!\left[-\beta\left(\frac{p^2}{2m} + \frac{1}{2}\kappa q^2\right)\right] = \frac{2\pi}{h\beta}\sqrt{\frac{m}{\kappa}} \propto \kappa^{-1/2},$$

故平衡自由能差为

$$\Delta F = F(\kappa_1) - F(\kappa_0) = -k_B T\ln\frac{Z(\kappa_1)}{Z(\kappa_0)} = \frac{k_B T}{2}\ln\frac{\kappa_1}{\kappa_0}.$$

令 $x \equiv \kappa_1/\kappa_0 \gt 0$，耗散功为

$$W_{\mathrm{diss}} = \langle W\rangle - \Delta F = \frac{k_B T}{2}(x - 1 - \ln x) \ge 0,$$

因为函数 $g(x) = x - 1 - \ln x$ 在 $x = 1$ 处取唯一极小值 $0$（$g'(x) = 1 - 1/x$，$g''(x) = 1/x^2 \gt 0$），严格满足 $\langle W\rangle \ge \Delta F$，等号仅当 $\kappa_1 = \kappa_0$（无淬火）时成立。

**(c) 精确验证 Jarzynski 等式与反常轨线来源**：

直接对初始坐标分布计算指数平均（注意对一切 $\kappa_1 \gt 0$ 积分均收敛，因为合并后的指数系数为 $-\frac{1}{2}\beta\kappa_1 \lt 0$）：

$$\big\langle e^{-\beta W} \big\rangle = \sqrt{\frac{\beta\kappa_0}{2\pi}}\int_{-\infty}^{\infty}\mathrm{d}q_0\,\exp\!\left[-\frac{1}{2}\beta\kappa_0 q_0^2 - \frac{1}{2}\beta(\kappa_1 - \kappa_0)q_0^2\right] = \sqrt{\frac{\beta\kappa_0}{2\pi}}\int_{-\infty}^{\infty}\mathrm{d}q_0\,\exp\!\left(-\frac{1}{2}\beta\kappa_1 q_0^2\right) = \sqrt{\frac{\beta\kappa_0}{2\pi}}\sqrt{\frac{2\pi}{\beta\kappa_1}} = \sqrt{\frac{\kappa_0}{\kappa_1}}.$$

而右侧 $e^{-\beta\Delta F} = \exp\!\left(-\frac{1}{2}\ln\frac{\kappa_1}{\kappa_0}\right) = \sqrt{\frac{\kappa_0}{\kappa_1}}$，两者对任意淬火幅度 $\kappa_1/\kappa_0 \gt 0$ 恒等！

当 $\kappa_1 \gt \kappa_0$ 时，$\Delta F = \frac{k_B T}{2}\ln(\kappa_1/\kappa_0) \gt 0$。那些在淬火瞬间恰好位于势阱底部附近、满足

$$\frac{1}{2}(\kappa_1 - \kappa_0)q_0^2 \lt \frac{k_B T}{2}\ln\frac{\kappa_1}{\kappa_0} \iff \lvert q_0 \rvert \lt \sqrt{\frac{k_B T}{\kappa_1 - \kappa_0}\ln\frac{\kappa_1}{\kappa_0}}$$

的初始相点，由于瞬时位移很小，外力对它们做的功 $W \lt \Delta F$，正是它们贡献了满足 $W \lt \Delta F$ 的“反常”轨线并把指数平均拉回到 $e^{-\beta\Delta F}$。

</details>

## 参考

- R. Landauer, *Irreversibility and Heat Generation in the Computing Process*, IBM J. Res. Dev. **5**, 183–191 (1961)（Landauer 擦除原理奠基论文）.
- C. H. Bennett, *The Thermodynamics of Computation—a Review*, Int. J. Theor. Phys. **21**, 905–940 (1982)（可逆测量、可逆计算与 Maxwell 妖的彻底解答）.
- H. S. Leff & A. F. Rex (eds.), *Maxwell's Demon 2: Entropy, Classical and Quantum Information, Computing* (IOP Publishing, 2003)（Szilard、Brillouin、Landauer、Bennett 原始文献合集与评述）.
- C. Jarzynski, *Nonequilibrium Equality for Free Energy Differences*, Phys. Rev. Lett. **78**, 2690 (1997); *Equalities and Inequalities: Irreversibility and the Second Law of Thermodynamics at the Nanoscale*, Annu. Rev. Condens. Matter Phys. **2**, 329–351 (2011).
- G. E. Crooks, *Entropy Production Fluctuation Theorem and the Nonequilibrium Work Relation for Free Energy Differences*, Phys. Rev. E **60**, 2721 (1999).
- J. M. R. Parrondo, J. M. Horowitz & T. Sagawa, *Thermodynamics of Information*, Nature Physics **11**, 131–139 (2015)（现代信息热力学与 Sagawa–Ueda 广义涨落定理权威综述）.
- L. Peliti & S. Pigolotti, *Stochastic Thermodynamics: An Introduction* (Princeton University Press, 2021)（随机热力学与信息热力学系统教材）.
- 本仓库上下游与联动笔记：[第 3 章 第二定律与熵](03-second-law-entropy.md)、[第 7 章 微正则系综](07-microcanonical-ensemble.md)、[第 8 章 正则系综](08-canonical-ensemble.md)、[第 11 章 量子系综与密度矩阵](11-quantum-ensembles-density-matrix.md)、[数字电路设计](../../digital-design/README.md)、量子力学书 [第 14 篇 测量、EPR 与 Bell 不等式](../../quantum-mechanics/docs/14-measurement-epr-bell.md)。
