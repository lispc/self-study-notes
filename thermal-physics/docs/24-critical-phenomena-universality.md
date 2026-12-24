# 临界现象与普适性：序参量、临界指数与标度假说

> 路线图位置：第 4 部分（相互作用与相变入门）· 第 24 章
> 前置知识：[第 22 章](22-interacting-classical-gas.md)（van der Waals 方程与气液临界点）、[第 23 章](23-ising-model-mean-field.md)（Ising 模型、平均场近似与关联函数）、[第 17 章](17-fluctuation-theory.md)（涨落理论、关联函数与压缩率求和规则）。本章将序参量、临界指数、普适性与标度假说讲透后，把重整化群的完整计算交棒给[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)。
> 学习目标：厘清一级相变与连续相变的本质差异（发散的关联长度与自相似涨落）；掌握序参量与六大临界指数 $(\alpha, \beta, \gamma, \delta, \nu, \eta)$ 的严格定义及磁体–流体对应关系；理解跨越微观细节的普适性事实与 $O(n)$ 普适类分类；快速回顾 Landau 唯象理论、平均场指数及对称性允许项如何区分二阶与一级相变；从 Kadanoff 块自旋图像出发建立 Widom 标度假说，仅用两个标度维数 $(y_t, y_h)$ 严格推出 Rushbrooke、Widom、Fisher 与 Josephson 全部四大标度律，并看清通往 Wilson 重整化群与量子场论重整化的接口。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（热力学逆温度通常记作 $1/(k_B T)$；为避免与序参量临界指数 $\beta$ 发生符号冲突，本章通篇显式书写 $k_B T$ 而不用 $\beta$ 表示逆温度）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**连续相变的真正发动机是临界点处发散的关联长度 $\xi \to \infty$：当涨落跨越一切微观尺标并呈现分形般的自相似结构时，晶格几何与分子间作用力的千差万别被集体涨落彻底洗白，看似毫无关联的宏观系统坍缩进只由空间维度 $d$ 与序参量对称性 $n$ 决定的少数几个普适类；Kadanoff 块自旋图像与 Widom 标度假说将这种标度不变性编码进奇异自由能的广义齐次函数，仅凭两个标度维数 $(y_t, y_h)$ 便用四大标度律把六个临界指数死死锁在一起，从而为重整化群理论铺平了最后一公里。**

## 2. 一级相变与连续相变：发散的关联长度与自相似涨落

在平衡态热力学中，相变表现为热力学势（自由能 $F$ 或 Gibbs 自由能 $G$）作为温度、压强或外磁场等控制参数的函数出现**非解析性（奇异性）**。对有限粒子数 $N$ 的系统，配分函数 $Z = \sum_\nu \exp(-E_\nu / (k_B T))$ 是有限个（或一致收敛的）正光滑指数项之和，因此自由能 $-k_B T \ln Z$ 必然解析；只有取热力学极限 $N \to \infty$、$V \to \infty$（密度 $N/V$ 固定），自由能的导数才可能出现跳变或发散。

### 2.1 Ehrenfest 分类与现代本质判据

早期的 Ehrenfest 分类依据自由能最低阶出现不连续的导数阶数来划分相变：

- **一级相变（first-order phase transition）**：自由能本身连续，但其**一阶导数**（如熵 $S = -(\partial G/\partial T)_P$、体积 $V = (\partial G/\partial P)_T$、磁化强度 $M = -(\partial F/\partial H)_T$）在相变点发生有限跳变。其核心物理标志有三：
  1. 伴随非零**潜热** $L = T \Delta S$（或体积/磁化强度突变）；
  2. 相变点处两相可以稳定共存（如 1 atm、$373.15\ \mathrm{K}$ 下液态水与水蒸气共存，由分界面隔开），且存在过热、过冷等亚稳态；
  3. 涨落的**关联长度 $\xi$ 在相变点保持有限**（通常只有几个晶格常数或分子直径）。

- **连续相变（continuous / second-order phase transition）**：自由能及其一阶导数全部连续，因此**没有潜热、没有两相共存跳变、也没有亚稳过冷态**；奇异性出现在二阶导数（响应函数，如定压/定场比热、等温压缩率 $\kappa_T$、磁化率 $\chi_T$）的发散或跳变上。典型实例包括：van der Waals 气液共存曲线的终点（气液临界点）、铁磁体在零场下穿过 Curie 温度 $T_c$、液态 $^4\mathrm{He}$ 的超流 $\lambda$ 转变以及二元合金的有序–无序转变。

现代统计力学指出，相比按导数阶数机械分类，区分两类相变最深刻、最统一的物理判据是**关联长度 $\xi$ 的行为**：

$$\text{一级相变：}\xi(T_c) \lt \infty; \qquad \text{连续相变：}\lim_{T \to T_c} \xi(T) = \infty.$$

### 2.2 临界乳光与分形自相似涨落

在[第 17 章](17-fluctuation-theory.md)中，我们由涨落理论与压缩率求和规则看到，流体密度涨落的静态结构因子在零波矢处满足 $S(\mathbf{0}) = n k_B T \kappa_T$。远离临界点时，$\xi$ 处于埃（$10^{-10}\ \mathrm{m}$）量级，不同微小体元之间的密度或自旋涨落彼此独立，中心极限定理将宏观相对涨落压制在 $1/\sqrt{N}$ 水平，系统在宏观尺度上显得高度均匀。

当系统趋近连续相变的临界点时，情况发生戏剧性逆转：关联长度 $\xi$ 急剧增长，依次跨越纳米、百纳米乃至微米量级。在气液临界点附近，当 $\xi$ 增长到可见光波长（$\sim 400\text{–}700\ \mathrm{nm}$）时，原本透明的流体对可见光产生极强的 Rayleigh 散射，呈现出浑浊乳白色的**临界乳光（critical opalescence）**——这是微观热涨落在宏观尺度上的直接显影。

若在 $T = T_c$ 给二维或三维 Ising 铁磁体拍一张瞬时自旋快照，你会看到一幅令人震撼的画面：大片的"自旋向上"海洋中嵌套着"自旋向下"的岛屿，岛屿内部又有"自旋向上"的湖泊，湖泊里还有更小的"自旋向下"的岛……**从晶格常数 $a$ 到整个样品尺寸 $L$，所有中间尺度的涨落团簇同时存在，不存在任何特征尺度**。如果你把照片放大 $2$ 倍、$4$ 倍或 $10$ 倍（只要仍远大于微观截断 $a$ 且远小于系统尺寸 $L$），其统计形态看起来完全一样。这种**标度不变性（scale invariance）**或分形自相似结构，正是普适性与标度律背后的全部物理秘密。

## 3. 序参量与六大临界指数

### 3.1 序参量、对称破缺与约化温度

为了用统一语言描述截然不同的连续相变，Landau 引入了**序参量（order parameter）**的概念：它是一个在高温无序相中恒为零、在低温有序相中取非零值的宏观热力学量（或局域粗粒化场 $\phi(\mathbf{r})$），用以度量系统偏离对称无序态的有序程度。

序参量的出现通常伴随着**自发对称破缺（spontaneous symmetry breaking）**：系统的微观哈密顿量在某个对称群 $G$ 下保持不变（例如零场 Ising 模型在全局自旋翻转 $s_i \to -s_i$ 的 $\mathbb{Z}_2$ 群下不变；各向同性 Heisenberg 磁体在三维旋转群 $O(3)$ 下不变；超流体/超导体在复相位旋转群 $U(1)$ 下不变）。高温无序相的平衡态尊重整个对称群 $G$，因此序参量平均值为零；当温度降至 $T_c$ 以下，自由能极小值发生简并，系统必须自发挑选某一个特定的平衡态，只保留 $G$ 的某个真子群，从而涌现出非零的序参量。

为便于跨系统比较临界行为，定义无量纲的**约化温度（reduced temperature）**：

$$t \equiv \frac{T - T_c}{T_c},$$

临界点位于 $t = 0$；$t \gt 0$ 对应高温无序相，$t \lt 0$ 对应低温有序相。同时引入与序参量 $m$ 共轭的**外场（ordering field）** $h$，它在哈密顿量中以 $-h \int \mathrm{d}^d r\, \phi(\mathbf{r})$（离散格点写作 $-h \sum_i s_i$）耦合，显式破缺对称性，从而单值地选定序参量的方向。对磁体，每自旋（或单位体积）自由能密度 $f(T, h)$ 满足热力学关系：

$$m = -\left(\frac{\partial f}{\partial h}\right)_T, \qquad \chi_T = \left(\frac{\partial m}{\partial h}\right)_T = -\left(\frac{\partial^2 f}{\partial h^2}\right)_T, \qquad c_h = -T\left(\frac{\partial^2 f}{\partial T^2}\right)_h.$$

### 3.2 六大临界指数的严格定义

在临界点 $(t=0, h=0)$ 附近，各物理量的奇异主导行为普遍呈现幂律形式 $A(t) \sim \lvert t\rvert^\lambda$（严格数学定义是 $\lambda = \lim_{t\to 0} \frac{\ln \lvert A(t)\rvert}{\ln \lvert t\rvert}$）。描述临界行为的标准集合由**六个临界指数** $(\alpha, \beta, \gamma, \delta, \nu, \eta)$ 构成（其中四个热力学指数、两个关联指数）：

1. **比热指数 $\alpha$**（零场 $h = 0$）：
   $$c_h(t, 0) \sim \begin{cases} A_+ \, t^{-\alpha}, & t \to 0^+, \\ A_- \, (-t)^{-\alpha'}, & t \to 0^-. \end{cases}$$
   约定：若 $\alpha = 0$，它既可能代表有限跳变（如平均场理论），也可能代表对数发散 $c_h \sim -A \ln \lvert t\rvert$（如二维 Ising 模型），或尖点型有限极大（$\alpha \lt 0$，例如三维 $O(2)$、$O(3)$ 模型中的比热在 $T_c$ 处有限但斜率发散）。

2. **序参量指数 $\beta$**（零场 $h = 0$，仅在低温有序相 $t \to 0^-$ 有定义）：
   $$m(t, 0) \sim B \, (-t)^\beta, \qquad t \to 0^-.$$
   这里明确规定 $m(t, 0) \equiv \lim_{h \to 0^+} m(t, h)$，以在热力学极限中选出正支。

3. **磁化率 / 压缩率指数 $\gamma$**（零场 $h = 0$）：
   $$\chi_T(t, 0) \sim \begin{cases} C_+ \, t^{-\gamma}, & t \to 0^+, \\ C_- \, (-t)^{-\gamma'}, & t \to 0^-. \end{cases}$$

4. **临界等温线指数 $\delta$**（固定在临界温度 $t = 0$，外场 $h \to 0$）：
   $$h \sim D \, \lvert m\rvert^\delta \operatorname{sgn}(m) \quad \Longleftrightarrow \quad m(0, h) \sim \lvert h\rvert^{1/\delta} \operatorname{sgn}(h).$$

5. **关联长度指数 $\nu$**（零场 $h = 0$）：
   定义序参量的连通两点关联函数为
   $$G(\mathbf{r}) \equiv \langle \phi(\mathbf{r})\,\phi(\mathbf{0})\rangle - \langle \phi(\mathbf{r})\rangle \langle \phi(\mathbf{0})\rangle.$$
   在 $t \neq 0$、长程极限 $r \equiv \lvert\mathbf{r}\rvert \gg \xi$ 下，关联函数按指数衰减 $G(\mathbf{r}) \sim r^{-p} e^{-r/\xi}$，其中关联长度 $\xi$ 随 $t \to 0$ 幂律发散：
   $$\xi(t, 0) \sim \begin{cases} \xi_{0+} \, t^{-\nu}, & t \to 0^+, \\ \xi_{0-} \, (-t)^{-\nu'}, & t \to 0^-. \end{cases}$$

6. **反常维度 $\eta$**（严格在临界点 $t = 0, h = 0$）：
   当 $\xi = \infty$ 时，指数截断消失，两点关联函数退化为纯幂律衰减：
   $$G(\mathbf{r})\Big\rvert_{t=0, h=0} \sim \frac{1}{r^{d - 2 + \eta}}, \qquad a \ll r \ll L.$$
   为何把幂次写成 $d - 2 + \eta$ 而不是直接写一个字母？因为三维及一般 $d$ 维无相互作用高斯场（或静电 Poisson 方程 $-\nabla^2 G = \delta^{(d)}(\mathbf{r})$）的格林函数天然按 $r^{-(d-2)}$ 衰减。因此 $\eta$ 直接度量了临界涨落导致的关联函数幂次偏离自由场/平均场高斯结果的程度，称为**反常维度（anomalous dimension）**（它与量子场论中场强重整化导致的反常维度是完全相同的概念）。

下面将标度假说与重整化群一再证实：在连续相变两侧的临界指数总是相等的，即 $\alpha = \alpha'$、$\gamma = \gamma'$、$\nu = \nu'$（但振幅 $A_+/A_-$、$C_+/C_-$、$\xi_{0+}/\xi_{0-}$ 一般不等，且这些**普适振幅比**本身也是普适量）。因此下文不再区分带撇与不带撇的指数。

### 3.3 涨落–响应求和规则：关联长度与磁化率的绑定

承接[第 17 章](17-fluctuation-theory.md)中正则/巨正则系综的涨落–响应定理，设系统总序参量 $M = \int_V \mathrm{d}^d r\, \phi(\mathbf{r})$，由配分函数 $Z(T, h) = \operatorname{Tr}\exp[-(H_0 - h M)/(k_B T)]$ 对 $h$ 求二阶导数，并利用空间平移不变性，立得**静态磁化率求和规则**：

$$\boxed{\;\chi_T = \frac{1}{V}\left(\frac{\partial \langle M\rangle}{\partial h}\right)_T = \frac{\langle M^2\rangle - \langle M\rangle^2}{V k_B T} = \frac{1}{k_B T}\int_V \mathrm{d}^d r\, G(\mathbf{r})\;}$$

这一恒等式显式保留了 $k_B T$，清晰地展示了为何 $\chi_T$ 的发散与 $\xi \to \infty$ 是一体两面：由于局域涨落幅度 $G(\mathbf{0})$ 在物理上有界，积分 $\int \mathrm{d}^d r\, G(\mathbf{r})$ 之所以能发散，唯一可能是关联函数在越来越大的空间尺度上保持同号正相关，亦即 $\xi \to \infty$！气液系统中与之严格平行的则是压缩率求和规则 $n k_B T \kappa_T = 1 + n \int \mathrm{d}^d r\, [g(\mathbf{r}) - 1]$。

### 3.4 铁磁系统与气液系统的逐项对应表

气液相变在微观上并不存在明显的 $\mathbb{Z}_2$ 自旋翻转对称性，但在临界点附近，液体密度 $\rho_l$ 与气体密度 $\rho_g$ 围绕临界密度 $\rho_c$ 呈现渐近对称的共存曲线，其扮演的角色与铁磁体的 $\pm m$ 完全同构。下表列出两类物理系统全部核心量的逐项字典：

| 物理概念 | 单轴铁磁体（Ising 型） | 单组分气液系统（流体） |
| --- | --- | --- |
| 控制温度参数 | $t = (T - T_c)/T_c$ | $t = (T - T_c)/T_c$ |
| 序参量 $\phi$ | 磁化强度 $m$ | 密度偏离 $\rho - \rho_c$（或共存差 $\rho_l - \rho_g$） |
| 共轭外场 $h$ | 外磁场 $H$ | 化学势偏离 $\mu - \mu_c(T)$（或压强偏离 $P - P_c$） |
| 热力学势密度 | Helmholtz / Gibbs 自由能密度 $f(T, H)$ | 巨势密度 $\omega = -P(T, \mu)$ |
| 比热（指数 $\alpha$） | 零场定场比热 $c_H \sim \lvert t\rvert^{-\alpha}$ | 临界等容比热 $c_V \sim \lvert t\rvert^{-\alpha}$ |
| 序参量（指数 $\beta$） | 自发磁化 $m \sim (-t)^{\beta}$（$t \to 0^-$） | 共存密度差 $\rho_l - \rho_g \sim (-t)^{\beta}$（$t \to 0^-$） |
| 响应函数（指数 $\gamma$） | 等温磁化率 $\chi_T = (\partial m/\partial H)_T \sim \lvert t\rvert^{-\gamma}$ | 等温压缩率 $\kappa_T = \rho^{-1}(\partial \rho/\partial P)_T \sim \lvert t\rvert^{-\gamma}$ |
| 临界等温线（指数 $\delta$） | $H \sim \lvert m\rvert^{\delta} \operatorname{sgn}(m)$（$t = 0$） | $P - P_c \sim \lvert \rho - \rho_c\rvert^{\delta} \operatorname{sgn}(\rho - \rho_c)$（$t = 0$） |
| 关联长度（指数 $\nu$） | 自旋关联长度 $\xi \sim \lvert t\rvert^{-\nu}$ | 密度对关联长度 $\xi \sim \lvert t\rvert^{-\nu}$ |
| 临界关联（指数 $\eta$） | $\langle s(\mathbf{r})s(\mathbf{0})\rangle_c \sim r^{-(d-2+\eta)}$ | $\langle \delta\rho(\mathbf{r})\delta\rho(\mathbf{0})\rangle \sim r^{-(d-2+\eta)}$ |

## 4. 普适性的震撼事实与 $O(n)$ 普适类

### 4.1 跨越微观世界鸿沟的实验奇迹

20 世纪中叶以来，高精度临界实验揭示了统计物理学中最令人震撼的事实之一——**普适性（universality）**。试对比以下几种在微观物理上风马牛不相及的三维系统：

1. **简单流体与极性流体的气液临界点**：氙（Xe，$T_c \approx 289.7\ \mathrm{K}$）、二氧化碳（$\mathrm{CO}_2$，$T_c \approx 304.1\ \mathrm{K}$）、水（$\mathrm{H}_2\mathrm{O}$，$T_c \approx 647.1\ \mathrm{K}$）——微观相互作用分别是范德华色散力、四极矩作用和氢键，完全没有晶格结构；
2. **二元液体混合物的相分离临界点**：如异丁酸–水混合物；
3. **二元金属合金的有序–无序相变**：如 $\beta$-黄铜（CuZn，$T_c \approx 742\ \mathrm{K}$），铜原子与锌原子在体心立方晶格上发生子格有序化，相互作用由巡游电子介导；
4. **三维单轴铁磁体与反铁磁体**：如 $\mathrm{FeF}_2$、$\mathrm{DyAlO}_3$，主导作用是量子力学的自旋交换耦合。

这些系统的微观哈密顿量、粒子种类、晶格结构（甚至有没有晶格）以及临界温度 $T_c$ 截然不同；然而，一旦用约化温度 $t$ 度量并测量它们在临界点附近的临界指数，实验结果在测量精度内竟然**惊人地完全一致**：

$$\alpha \approx 0.110, \quad \beta \approx 0.326, \quad \gamma \approx 1.237, \quad \delta \approx 4.789, \quad \nu \approx 0.630, \quad \eta \approx 0.036.$$

甚至更进一步：哪怕把三维 Ising 模型的晶格从简单立方换成体心立方或面心立方，或者加入次近邻相互作用 $J_2$，临界温度 $T_c$ 会显著移动，但上述六个临界指数纹丝不动！

### 4.2 普适类与 $O(n)$ 模型家族

大量实验、精确解与数值模拟表明，连续相变的临界指数几乎对全部微观细节免疫，仅由少数几个全局特征决定（假设相互作用为**短程力**，即衰减快于 $r^{-(d+2)}$）：

1. **空间维度 $d$**；
2. **序参量的对称性（通常是序参量分量个数 $n$）**。

共享相同临界指数与普适标度函数的所有物理系统，组成一个**普适类（universality class）**。而像 $T_c$、晶格常数、耦合强度 $J$、临界指数前的绝对振幅（如 $B, C_+$ 本身，而非比值 $C_+/C_-$）则属于**非普适量（non-universal quantities）**。

最经典的一族普适类由 **$O(n)$ 经典矢量自旋模型**给出：每个 $d$ 维格点上放置一个 $n$ 维单位矢量 $\mathbf{s}_i = (s_i^1, \dots, s_i^n)$（$\lvert \mathbf{s}_i\rvert = 1$），最近邻哈密顿量为

$$H = -J \sum_{\langle i, j\rangle} \mathbf{s}_i \cdot \mathbf{s}_j - \mathbf{h} \cdot \sum_i \mathbf{s}_i, \qquad J \gt 0,$$

零场时具有全局 $O(n)$ 旋转对称性。下表汇总了最具代表性的普适类及其临界指数（其中 $d=2$ Ising 为 Onsager/Yang 等人的严格解析解；$d=3$ 各模型取自高精度共形自举与 Monte Carlo 数值结果；$d \ge 4$ 对应平均场解）：

| 普适类 $(d, n)$ | 典型物理系统 | $\alpha$ | $\beta$ | $\gamma$ | $\delta$ | $\nu$ | $\eta$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2D Ising $(d=2, n=1)$ | 二维单轴磁体、表面吸附单层膜 | $0$（对数发散） | $1/8 = 0.125$ | $7/4 = 1.75$ | $15$ | $1$ | $1/4 = 0.25$ |
| 3D Ising $(d=3, n=1)$ | 气液临界点、二元合金、3D 单轴磁体 | $0.110$ | $0.3265$ | $1.237$ | $4.789$ | $0.630$ | $0.036$ |
| 3D XY $(d=3, n=2)$ | 液氦 $^4\mathrm{He}$ 超流 $\lambda$ 转变、常规超导（无规范涨落） | $-0.015$ | $0.3485$ | $1.318$ | $4.780$ | $0.672$ | $0.038$ |
| 3D Heisenberg $(d=3, n=3)$ | 三维各向同性铁磁体（Fe、Ni、EuO） | $-0.12$ | $0.366$ | $1.396$ | $4.80$ | $0.711$ | $0.038$ |
| 3D 球模型 $(d=3, n\to\infty)$ | 大 $n$ 极限精确可解基准 | $-1$ | $1/2$ | $2$ | $5$ | $1$ | $0$ |
| 平均场 / Landau（$d \ge 4$） | 高维系统、长程相互作用磁体 | $0$（有限跳变） | $1/2$ | $1$ | $3$ | $1/2$ | $0$ |

仔细审视这张表，你会立刻发现两个关键现象：第一，三维物理系统的真实临界指数全部显著偏离平均场预测；第二，无论是精确的 2D Ising 解还是三维数值结果，这些看似杂乱的数字之间都暗藏着精确的代数恒等式（如 2D Ising 中 $\alpha + 2\beta + \gamma = 0 + 0.25 + 1.75 = 2$）。在揭示其原因之前，我们先简短回顾平均场与 Landau 理论为何给出了最后一行数字，以及它究竟错在哪里。

## 5. Landau 唯象理论与平均场临界指数的快速回顾

在[第 22 章](22-interacting-classical-gas.md)（van der Waals 气体）与[第 23 章](23-ising-model-mean-field.md)（Weiss 平均场）中，我们从两个截然不同的微观模型出发，却算出了完全一样的临界指数（$\beta=1/2, \gamma=1, \delta=3$）。Landau 在 1937 年指出，这绝非巧合：任何忽略涨落、假设自由能关于序参量**解析可展**的理论，都必然归结为同一套唯象框架。

### 5.1 对称性决定自由能展开与平均场六指数

对具有 $\mathbb{Z}_2$（$m \to -m$）对称性的标量序参量 $m$，假设在 $T_c$ 附近 $m$ 很小，将均匀体系的自由能密度 $f(T, m)$ 按 $m$ 做幂级数展开，对称性禁止一切奇次项出现，故保留到四次项并耦合外场 $h$ 得

$$f(T, m) = f_0(T) + \frac{1}{2} a_0 t \, m^2 + \frac{1}{4} u \, m^4 - h m, \qquad a_0 \gt 0,\ u \gt 0,$$

其中 $a_0 t$ 在 $t = 0$ 处线性变号是触发相变的开关，$u \gt 0$ 保证大 $m$ 时自由能有下界。平衡态由极小条件 $\partial f/\partial m = 0$ 决定，给出状态方程

$$a_0 t \, m + u \, m^3 = h.$$

由此一步读出全部四个热力学平均场临界指数：

- **$\beta = 1/2$**：零场 $h = 0$ 时，$t \gt 0$ 唯一极小在 $m = 0$；$t \lt 0$ 时 $m = 0$ 变为极大值，自由能化作对称双势阱，平衡序参量落入
  $$m(t, 0) = \pm \sqrt{\frac{a_0 (-t)}{u}} \propto (-t)^{1/2} \;\Longrightarrow\; \beta = \frac{1}{2}.$$
- **$\delta = 3$**：令 $t = 0$，状态方程退化为 $u m^3 = h$，故 $h \propto m^3 \;\Longrightarrow\; \delta = 3$。
- **$\gamma = 1$**：对状态方程关于 $h$ 求导，得 $\chi_T^{-1} = a_0 t + 3 u m^2$。代入 $t \gt 0$（$m=0$）与 $t \lt 0$（$u m^2 = -a_0 t$），分别得
  $$\chi_T(t, 0) = \begin{cases} \dfrac{1}{a_0} t^{-1}, & t \gt 0, \\[6pt] \dfrac{1}{2 a_0} (-t)^{-1}, & t \lt 0, \end{cases} \;\Longrightarrow\; \gamma = 1, \quad \frac{C_+}{C_-} = 2.$$
- **$\alpha = 0$**：将平衡解代回自由能，$t \gt 0$ 时 $f_{\min} = f_0(T)$；$t \lt 0$ 时 $f_{\min} = f_0(T) - \frac{a_0^2 t^2}{4u}$。利用 $c_h = -T \partial^2 f_{\min}/\partial T^2$，在 $T_c$ 处比热不发散，只发生有限跳变
  $$\Delta c \equiv c_h(T_c^-) - c_h(T_c^+) = \frac{a_0^2}{2 u T_c} \;\Longrightarrow\; \alpha = 0.$$

为了计算关联指数 $\nu$ 与 $\eta$，允许序参量随空间缓慢变化 $m(\mathbf{r})$，在自由能泛函中加入对称性允许的最低阶空间梯度代价项 $\frac{1}{2} K (\nabla m)^2$（$K \gt 0$），得到 **Landau–Ginzburg 自由能泛函**：

$$\mathcal{F}[m] = \int \mathrm{d}^d r \left[ f_0(T) + \frac{1}{2} K (\nabla m)^2 + \frac{1}{2} a_0 t \, m^2 + \frac{1}{4} u \, m^4 - h(\mathbf{r}) m(\mathbf{r}) \right].$$

在 $t \gt 0$ 时忽略高阶项 $u m^4$，由泛函变分 $\delta \mathcal{F}/\delta m(\mathbf{r}) = 0$ 得 $(-K\nabla^2 + a_0 t) m(\mathbf{r}) = h(\mathbf{r})$。结合线性响应关系 $G(\mathbf{r}) = k_B T \, \delta m(\mathbf{r})/\delta h(\mathbf{0})$（这是第 3.3 节静态求和规则的局域版本，注意显式因子 $k_B T$），在动量空间立得 **Ornstein–Zernike 关联函数**：

$$\tilde{G}(\mathbf{q}) = \frac{k_B T}{K q^2 + a_0 t} = \frac{k_B T / K}{q^2 + \xi^{-2}}, \qquad \xi = \sqrt{\frac{K}{a_0 t}} \propto t^{-1/2}.$$

由此读出 $\nu = 1/2$（$t \lt 0$ 时围绕 $m_0$ 展开，只需把 $a_0 t$ 换为 $2a_0\lvert t\rvert$，同样得 $\nu = 1/2$ 且振幅比 $\xi_{0+}/\xi_{0-} = \sqrt{2}$）。而在临界点 $t = 0$ 处，$\tilde{G}(\mathbf{q}) = k_B T/(K q^2)$，做 $d$ 维傅里叶逆变换得实空间幂律 $G(\mathbf{r}) \propto r^{-(d-2)}$，对照 $r^{-(d-2+\eta)}$ 立得 $\eta = 0$。

### 5.2 对称性允许项如何区分二阶与一级相变

Landau 理论最历久弥新的贡献，不是平均场指数数值本身，而是**利用对称性瞬间判断一个相变究竟能否是连续的**：

1. **对称性允许三次项 $\Longrightarrow$ 必然一级相变**。如果序参量所携带的对称群表示允许构造三次不变量，自由能中便必须写入 $-\frac{1}{3} w m^3$ 项（例如向列相液晶的序参量是无迹对称张量 $Q_{ij}$，允许 $\mathrm{tr}\,Q^3 \neq 0$；或者晶体液–固相变中满足 $\mathbf{G}_1 + \mathbf{G}_2 + \mathbf{G}_3 = \mathbf{0}$ 的三个倒格矢密度波振幅乘积）。此时，即便二次项系数 $a_0 t$ 仍为正，三次项也会在 $m \gt 0$ 处提前挖出一个局部极小值；随着降温，该极小值的自由能抢在 $t = 0$ 之前就低于 $m = 0$，导致序参量发生有限跳变并释放潜热——**相变必定是一级的**（详见自检第 2 题的精确计算）。
2. **对称性禁戒三次项，但四次项变负（$u \lt 0$）$\Longrightarrow$ 一级相变与三相临界点**。在 $\mathbb{Z}_2$ 对称下只剩偶次项，但如果由于耦合其他自由度（如晶格弹性应变或压力调节）使 $u \lt 0$，就必须引入正的六次项 $+\frac{1}{6} v m^6$（$v \gt 0$）来维持稳定。此时 $f(m)$ 出现三势阱结构，同样在 $t \gt 0$ 处触发一级跳变。当系统同时被调节至 $t = 0$ 且 $u = 0$ 时，连续相变线与一级相变线在此交汇，称为**三相临界点（tricritical point）**（详见自检第 4 题）。

### 5.3 平均场为何在 $d \lt 4$ 崩溃

既然 Landau 理论如此优雅，为什么它算出的六个指数在三维与二维实验中全军覆没？根源在于它把序参量场 $m(\mathbf{r})$ 冻结在了空间均匀的鞍点值，忽略了热涨落 $\delta m(\mathbf{r})$ 对自由能的重整化。

把一个关联体积 $V_\xi \sim \xi^d$ 内的平均序参量涨落方差与序参量平方本身比较（**Ginzburg 判据**，完整推导见[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)第 4 节）：由第 3.3 节涨落–响应关系，

$$\frac{\langle (\delta m)^2 \rangle_{V_\xi}}{m^2} \sim \frac{k_B T_c \, \chi_T / \xi^d}{m^2} \propto \frac{\lvert t\rvert^{-1} / \lvert t\rvert^{-d/2}}{\lvert t\rvert^{1}} = \lvert t\rvert^{(d - 4)/2}.$$

当 $t \to 0$ 时，**上临界维度（upper critical dimension）$d_c = 4$** 成为分水岭：
- 当 $d \gt 4$，比值趋于零，大关联体积内的中心极限定理压倒了发散的磁化率，平均场渐近精确；
- 当 $d \lt 4$，比值发散到无穷大，涨落彻底摧毁了均匀序参量图像，自由能不再是 $m$ 的解析函数，平均场临界指数失效！

既然无法做泰勒展开，在 $d \lt 4$ 的强涨落世界里，我们凭什么能抓住临界指数之间的内在规律？答案正是源于第 2.2 节看到的**临界自相似性**。

## 6. Kadanoff 块自旋图像与 Widom 标度假说

### 6.1 Kadanoff 块自旋图像：粗粒化与标度维数

1966 年，Leo Kadanoff 提出了一个天才的物理构想，将"临界点没有特征微观尺度"的直觉转化为了定量数学关系。考虑处于临界点附近（$\xi \gg a$）的 $d$ 维晶格自旋模型，原晶格常数为 $a$，无量纲控制参数为约化温度 $t$ 与外场 $h$。

任取一个缩放因子 $b \gt 1$，满足 $a \ll b a \ll \xi$，执行如下两步**块自旋变换（block-spin transformation）**：

1. **粗粒化（coarse-graining）**：把晶格划分为互不重叠的超立方区块，每个区块边长为 $ba$，包含 $b^d$ 个原始自旋。将每个区块 $I$ 内的 $b^d$ 个自旋打包成一个有效**块自旋** $S_I$（例如按多数表决或区块平均并重新归一化）。区块总数缩小为 $N' = b^{-d} N$。
2. **长度重标度（rescaling）**：把空间坐标按新晶格常数重新量度，$\mathbf{r}' = \mathbf{r}/b$，使粗粒化后的晶格间距重新回到 $a$。

Kadanoff 的核心物理洞见在于：既然 $ba \ll \xi$，单个区块内部的所有自旋几乎同向锁定，区块之间的有效相互作用形式应该与原模型相似，只是有效约化温度 $t'$ 与有效外场 $h'$ 发生了重新标度。因为重标度后长度单位放大了 $b$ 倍，以新晶格间距度量的关联长度必然缩短 $b$ 倍：

$$\xi(t', h') = b^{-1} \xi(t, h).$$

这一步极具启发性：如果系统原本严格处于临界点（$t = 0, h = 0$，$\xi = \infty$），粗粒化后 $\xi' = \infty / b = \infty$，系统必然停留在临界点（$t' = 0, h' = 0$）；如果系统稍微偏离临界点（$t, h$ 很小），粗粒化使无量纲关联长度变短，也就是把系统推得**更远离临界点**。在 $t, h$ 很小时，最简单的自洽（满足连续两次缩放 $b_1, b_2$ 等价于一次缩放 $b_1 b_2$ 的半群律）幂律变换是

$$\boxed{\;t' = b^{y_t} t, \qquad h' = b^{y_h} h, \qquad \xi(b^{y_t} t, b^{y_h} h) = b^{-1} \xi(t, h)\;}$$

其中两个正数 $y_t \gt 0$、$y_h \gt 0$ 分别称为温度场与外场的**标度维数（scaling dimensions）**（或重整化群本征指数）。

### 6.2 Widom 标度假说：奇异自由能的广义齐次函数

将每格点自由能 $f(t, h)$ 拆分为解析平滑的背景部分 $f_{\mathrm{reg}}(t, h)$ 与承载全部临界非解析行为的**奇异部分** $f_s(t, h)$：

$$f(t, h) = f_{\mathrm{reg}}(t, h) + f_s(t, h).$$

粗粒化只是对配分函数中的短波自由度先做部分求和，不会改变长程涨落所贡献的总奇异自由能，因此 $N f_s(t, h) = N' f_s(t', h')$。代入 $N'/N = b^{-d}$ 及 $(t', h') = (b^{y_t} t, b^{y_h} h)$，立得 **Widom 标度假说（scaling hypothesis）的广义齐次函数形式**：

$$\boxed{\;f_s(t, h) = b^{-d}\, f_s\!\left(b^{y_t} t,\; b^{y_h} h\right)\;}$$

此式对任意满足 $1 \lt b \ll \xi/a$ 的标度因子 $b$ 均成立。

进一步地，我们来写出序参量与两点关联函数在块自旋变换下的标度律。总自由能对 $h$ 的耦合项满足 $-h \sum_{i \in I} s_i = -h' S_I$；既然 $h' = b^{y_h} h$，单个区块内的总磁矩必然按 $\sum_{i \in I} s_i = b^{y_h} S_I$ 标度。因为一个区块占据 $b^d$ 个原格点，单位格点（或单位体积）的序参量密度 $\phi(\mathbf{r})$ 在重标度下满足

$$\phi(\mathbf{r}) \sim b^{-(d - y_h)} \phi'(\mathbf{r}/b).$$

这里的组合 $x_\phi \equiv d - y_h$ 正是**序参量场的标度维数**。将此代入连通两点关联函数 $G(\mathbf{r}; t, h) = \langle \phi(\mathbf{r})\phi(\mathbf{0})\rangle_c$，即得关联函数的广义齐次标度关系：

$$\boxed{\;G(\mathbf{r}; t, h) = b^{-2(d - y_h)}\, G\!\left(\frac{\mathbf{r}}{b};\; b^{y_t} t,\; b^{y_h} h\right)\;}$$

**自洽性检验**：把此式代入第 3.3 节的静态磁化率求和规则 $\chi_T(t, h) = \frac{1}{k_B T}\int \mathrm{d}^d r\, G(\mathbf{r}; t, h)$，作积分换元 $\mathbf{r}' = \mathbf{r}/b$（$\mathrm{d}^d r = b^d \mathrm{d}^d r'$），在 $T \approx T_c$ 处得

$$\chi_T(t, h) = b^{d - 2(d - y_h)} \frac{1}{k_B T_c}\int \mathrm{d}^d r'\, G(\mathbf{r}'; b^{y_t} t, b^{y_h} h) = b^{2y_h - d} \chi_T(b^{y_t} t, b^{y_h} h).$$

这与直接对 $f_s(t, h) = b^{-d} f_s(b^{y_t} t, b^{y_h} h)$ 关于 $h$ 求二阶偏导所得结果 $\chi_T(t, h) = b^{2y_h - d} \chi_T(b^{y_t} t, b^{y_h} h)$ 分毫不差！

### 6.3 仅用 $(y_t, y_h)$ 严格推出六大临界指数

核心技巧极为精炼：因为标度因子 $b$ 是任意的，我们只需**巧妙选择 $b$ 把其中一个自变量钉死在 $\pm 1$**，剩下的幂次就直接暴露了临界指数！

**1. 自由能的单变量标度形式与比热指数 $\alpha$**

在 $f_s(t, h) = b^{-d} f_s(b^{y_t} t, b^{y_h} h)$ 中，取 $b = \lvert t\rvert^{-1/y_t}$（使 $b^{y_t} t = \operatorname{sgn}(t) = \pm 1$），立即得到 Widom 著名的单变量标度形式：

$$f_s(t, h) = \lvert t\rvert^{d/y_t} \, \Phi_\pm\!\left(\frac{h}{\lvert t\rvert^{y_h/y_t}}\right), \qquad \Phi_\pm(x) \equiv f_s(\pm 1, x).$$

令 $h = 0$，有 $f_s(t, 0) = \lvert t\rvert^{d/y_t} \Phi_\pm(0)$。由于 $T = T_c(1 + t)$，对 $T$ 求二阶导数得零场比热的奇异部分：

$$c_h^{\mathrm{sing}}(t, 0) = -T \frac{\partial^2 f_s(t, 0)}{\partial T^2} = -\frac{T}{T_c^2} \frac{\partial^2 f_s(t, 0)}{\partial t^2} \propto \lvert t\rvert^{d/y_t - 2}.$$

对照 $c_h \sim \lvert t\rvert^{-\alpha}$，立得

$$\alpha = 2 - \frac{d}{y_t}.$$

（注意：若 $d/y_t = 2$，二阶导数前的系数消去而产生对数项 $\lvert t\rvert^2 \ln\lvert t\rvert$，对应 $\alpha = 0$ 的对数发散，恰如 2D Ising 模型。）

**2. 序参量指数 $\beta$**

将 $f_s(t, h) = b^{-d} f_s(b^{y_t} t, b^{y_h} h)$ 两边对 $h$ 求偏导（链式法则带出一个因子 $b^{y_h}$）：

$$m(t, h) = -\frac{\partial f_s}{\partial h} = b^{y_h - d}\, m\!\left(b^{y_t} t,\; b^{y_h} h\right).$$

令 $h = 0$、$t \lt 0$，取 $b = (-t)^{-1/y_t}$，则

$$m(t, 0) = (-t)^{(d - y_h)/y_t}\, m(-1, 0) \propto (-t)^{(d - y_h)/y_t} \;\Longrightarrow\; \beta = \frac{d - y_h}{y_t}.$$

**3. 磁化率指数 $\gamma$**

对 $m(t, h)$ 再关于 $h$ 求一次偏导（链式法则再带出一个因子 $b^{y_h}$）：

$$\chi_T(t, h) = \frac{\partial m}{\partial h} = b^{2y_h - d}\, \chi_T\!\left(b^{y_t} t,\; b^{y_h} h\right).$$

令 $h = 0$，取 $b = \lvert t\rvert^{-1/y_t}$，得

$$\chi_T(t, 0) = \lvert t\rvert^{-(2y_h - d)/y_t}\, \chi_T(\pm 1, 0) \;\Longrightarrow\; \gamma = \frac{2y_h - d}{y_t}.$$

顺带一提，由上式立即看到两侧振幅比 $C_+/C_- = \chi_T(+1, 0)/\chi_T(-1, 0)$ 只依赖于普适标度函数 $\Phi_\pm$，因而是一个普适常数！

**4. 临界等温线指数 $\delta$**

回到 $m(t, h) = b^{y_h - d}\, m(b^{y_t} t, b^{y_h} h)$，令 $t = 0$、$h \gt 0$，这次取 $b = h^{-1/y_h}$（使 $b^{y_h} h = 1$）：

$$m(0, h) = h^{(d - y_h)/y_h}\, m(0, 1) \propto h^{(d - y_h)/y_h}.$$

对照 $m \propto h^{1/\delta}$，立得

$$\delta = \frac{y_h}{d - y_h}.$$

**5. 关联长度指数 $\nu$**

在关联长度的标度关系 $\xi(t, 0) = b\,\xi(b^{y_t} t, 0)$ 中取 $b = \lvert t\rvert^{-1/y_t}$：

$$\xi(t, 0) = \lvert t\rvert^{-1/y_t}\, \xi(\pm 1, 0) \;\Longrightarrow\; \nu = \frac{1}{y_t}.$$

**6. 反常维度 $\eta$**

在关联函数的标度关系 $G(\mathbf{r}; 0, 0) = b^{-2(d - y_h)}\, G(\mathbf{r}/b; 0, 0)$ 中，把标度因子选为 $b = r \equiv \lvert\mathbf{r}\rvert$（使缩放后的距离为单位矢量 $\hat{\mathbf{r}}$）：

$$G(\mathbf{r}; 0, 0) = r^{-2(d - y_h)}\, G(\hat{\mathbf{r}}; 0, 0) \propto \frac{1}{r^{2(d - y_h)}}.$$

对照临界关联函数定义 $G(\mathbf{r}) \propto r^{-(d - 2 + \eta)}$，比较指数得 $d - 2 + \eta = 2(d - y_h)$，解出

$$\eta = d + 2 - 2 y_h.$$

### 6.4 全部四大标度律的严格推导与物理意义

六个临界指数全部由区区两个标度维数 $(y_t, y_h)$ 唯一确定：

$$\alpha = 2 - \frac{d}{y_t}, \quad \beta = \frac{d - y_h}{y_t}, \quad \gamma = \frac{2y_h - d}{y_t}, \quad \delta = \frac{y_h}{d - y_h}, \quad \nu = \frac{1}{y_t}, \quad \eta = d + 2 - 2y_h.$$

从这六个方程中消去 $(y_t, y_h)$，立即得到**全部四大标度律（scaling laws）**：

1. **Rushbrooke 标度律**：
   $$\alpha + 2\beta + \gamma = \left(2 - \frac{d}{y_t}\right) + \frac{2(d - y_h)}{y_t} + \frac{2y_h - d}{y_t} = 2.$$
   历史注记：1963 年 Rushbrooke 仅凭热力学稳定性（$C_H - C_M \ge 0$）就严格证明了不等式 $\alpha + 2\beta + \gamma \ge 2$（见自检第 1 题）；标度假说进一步将这一热力学下界锁紧为精确等式！

2. **Widom 标度律**：
   $$\beta(\delta - 1) = \frac{d - y_h}{y_t}\left(\frac{y_h}{d - y_h} - 1\right) = \frac{d - y_h}{y_t}\cdot\frac{2y_h - d}{d - y_h} = \frac{2y_h - d}{y_t} = \gamma.$$
   结合 Rushbrooke 律，还可改写为 $\beta\delta = \beta + \gamma = 2 - \alpha - \beta$，这正是 Widom 标度函数宗量 $h / \lvert t\rvert^{\Delta}$ 中的**能隙指数（gap exponent）** $\Delta \equiv y_h/y_t = \beta\delta$。

3. **Fisher 标度律**：
   $$(2 - \eta)\nu = \big[2 - (d + 2 - 2y_h)\big]\frac{1}{y_t} = \frac{2y_h - d}{y_t} = \gamma.$$
   此关系有极其直观的一行物理推导：在静态求和规则 $\chi_T = \frac{1}{k_B T}\int \mathrm{d}^d r\, G(\mathbf{r})$ 中，关联函数在 $r \lesssim \xi$ 内按 $r^{-(d-2+\eta)}$ 幂律衰减，在 $r \gtrsim \xi$ 处被指数截断，故
   $$\chi_T \sim \frac{1}{k_B T_c}\int_a^{\xi} r^{d-1}\mathrm{d}r \, r^{-(d-2+\eta)} \sim \xi^{2 - \eta} \sim \lvert t\rvert^{-\nu(2 - \eta)},$$
   直接读出 $\gamma = (2 - \eta)\nu$！它把宏观磁化率的发散完全翻译成了临界关联长度与反常维度的组合。

4. **Josephson 超标度律（hyperscaling relation）**：
   $$d\,\nu = \frac{d}{y_t} = 2 - \alpha.$$
   注意前三条标度律都不显式包含空间维度 $d$，唯有 Josephson 关系显式把 $d$ 卷了进来，因此称为**超标度律**。它的物理本质极其漂亮：由于关联长度 $\xi$ 是唯一相关的宏观尺度，每个关联体积 $\xi^d$ 相当于一个独立涨落的自由度，按能量均分直觉大约贡献 $\sim k_B T_c$ 的奇异自由能，因此单位体积的奇异自由能密度必然满足
   $$f_s(t, 0) \sim \frac{k_B T_c}{\xi^d} \propto \lvert t\rvert^{d\nu},$$
   对 $t$ 求两次导数即得 $c_h^{\mathrm{sing}} \propto \lvert t\rvert^{d\nu - 2}$，故 $2 - \alpha = d\nu$。

把四大标度律汇总成一张速查核心框：

$$\boxed{\begin{aligned}
\alpha + 2\beta + \gamma &= 2 && \text{（Rushbrooke）} \\
\gamma &= \beta(\delta - 1) && \text{（Widom）} \\
\gamma &= (2 - \eta)\nu && \text{（Fisher）} \\
d\nu &= 2 - \alpha && \text{（Josephson 超标度，仅限 } d \le d_c\text{）}
\end{aligned}}$$

**数值与精确解检验**：
- **2D Ising（$d = 2$）**：已知 $y_t = 1, y_h = 15/8$，代入公式立刻复现全部精确指数：$\alpha = 0$、$\beta = 1/8$、$\gamma = 7/4$、$\delta = 15$、$\nu = 1$、$\eta = 1/4$，四条标度律全部严格满足（如 $d\nu = 2 = 2 - 0$，$(2 - 1/4)\times 1 = 7/4$）。
- **3D Ising（$d = 3$）**：$\alpha + 2\beta + \gamma = 0.110 + 2(0.3265) + 1.237 = 2.000$；$\beta(\delta - 1) = 0.3265 \times 3.789 \approx 1.237 = \gamma$；$(2 - \eta)\nu = 1.964 \times 0.630 \approx 1.237 = \gamma$；$d\nu = 3 \times 0.630 = 1.890 = 2 - 0.110 = 2 - \alpha$。四条标度律全部精准吻合！

**重要警示（超标度律在 $d \gt 4$ 的失效）**：把平均场指数（$\alpha=0, \beta=1/2, \gamma=1, \delta=3, \nu=1/2, \eta=0$）代入前三条标度律，全部严格成立！然而代入 Josephson 超标度律 $d\nu = 2 - \alpha$ 却给出 $d/2 = 2$，只在 $d = 4$ 成立，在 $d \gt 4$ 失效。原因在于：在 $d \gt 4$ 时，Landau 理论中的四次耦合 $u$ 在重整化群意义下虽是"无关变量"（粗粒化下衰减），却不能在自由能标度函数中直接令 $u = 0$（因为自由能 $f_s \propto -a_0^2 t^2 / (4u)$ 含 $1/u$ 奇点！）。这种被称为**危险无关变量（dangerously irrelevant variable）**的机制打破了纯超标度律，也是重整化群理论的一段佳话。

## 7. 收官接口：从标度假说到重整化群

Kadanoff 块自旋图像与 Widom 标度假说取得了惊人的成功——它们把 6 个临界指数缩减为 2 个数 $(y_t, y_h)$，把热力学量与空间关联函数统一在同一把标尺下。但冷静审视，标度假说在本质上依然是一个**唯象假说**，留下了三个最深层的核心问题尚待回答：

1. **奇异自由能的齐次性从何而来？** 粗粒化一块自旋后，原本只有最近邻耦合 $J$ 的哈密顿量实际上会滋生出次近邻耦合 $J_2$、四自旋耦合 $J_4$ 等无穷多个新耦合常数，为什么自由能依然只受少数几个参数控制？
2. **普适性为何必然成立？** 为什么气液、合金、磁体这些位于耦合常数空间中相隔十万八千里的微观模型，会共享一模一样的 $(y_t, y_h)$？
3. **如何从第一性原理算出 $(y_t, y_h)$？** 标度假说本身无法告诉你 3D Ising 的 $\nu$ 为什么是 $0.630$ 而不是 $0.5$ 或 $1$。

1971 年，Kenneth Wilson 创立了**重整化群（Renormalization Group, RG）**理论，一举回答了全部三个问题。在 Wilson 的框架下，Kadanoff 的块自旋变换被精确化为无穷维耦合常数空间 $\mathbf{K} = (K_1, K_2, \dots)$ 上的动力学流 $\mathbf{K}' = \mathcal{R}_b(\mathbf{K})$：

- 连续相变的临界点对应于 RG 流的一个非平庸**不动点（fixed point）** $\mathbf{K}^* = \mathcal{R}_b(\mathbf{K}^*)$（只有 $\xi = \infty$ 才满足 $\xi' = \xi/b = \xi$）；
- 在不动点 $\mathbf{K}^*$ 附近线性化变换矩阵，本征值写作 $\lambda_i = b^{y_i}$。本征指数 $y_i \gt 0$ 的方向称为**相关方向（relevant）**，偏离会在粗粒化下指数放大（对于 Ising 普适类恰有且仅有两个相关方向：$t$ 与 $h$，其本征指数正是标度假说里的 $y_t$ 与 $y_h$！）；
- 无穷多个代表晶格结构、次近邻力等微观细节的本征方向全部满足 $y_i \lt 0$，称为**无关方向（irrelevant）**——在不断粗粒化过程中它们按 $b^{-\lvert y_i\rvert} \to 0$ 迅速衰减抹平，所有不同的微观模型都被吸引到同一个临界不动点 $\mathbf{K}^*$ 的临界超曲面上，**普适性由此从经验奇迹变成了数学必然**；
- 借助 Wilson–Fisher 的 $\varepsilon = 4 - d$ 展开，人们终于可以系统地微扰计算出 $d \lt 4$ 的临界指数，例如一阶展开给出 $O(n)$ 模型 $\nu = \frac{1}{2} + \frac{n+2}{4(n+8)}\varepsilon + \mathcal{O}(\varepsilon^2)$。

至此，热力学与统计力学书的相变入门篇圆满收官，接力棒正式交出：
- **凝聚态方向**：Ginzburg 判据的完整计算、Wilson 实空间与动量壳层重整化群、耦合常数流图以及 $\varepsilon$ 展开，请直接接读[凝聚态书第 9 章：相变与临界现象](../../condensed-matter/docs/09-phase-transitions-criticality.md)；二维 Ising 模型的精确解见[凝聚态书 9s](../../condensed-matter/docs/09s-2d-ising-model.md)。
- **量子场论方向**：统计力学的配分函数 $Z = \int \mathcal{D}\phi\,\exp(-\mathcal{F}[\phi]/(k_B T))$ 与量子场论的欧氏路径积分（见 [QFT 书路径积分](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)）在数学上是同一个对象——关联长度 $\xi$ 对应粒子静止质量的倒数 $m^{-1}$，临界点对应无质量标度不变场论，而 Kadanoff 粗粒化正是 QFT 中积分掉高动量紫外自由度、导出耦合常数随能标跑动的重整化群方程（Callan–Symanzik 方程与反常维度），见 [QFT 书单圈重整化](../../qft-sm/docs/stage-04-qft-core/06-one-loop-renormalization.md)。

## 小结

1. **连续相变的本质**：无潜热、一阶导数连续、关联长度 $\xi \to \infty$；临界点处涨落跨越一切微观尺标并呈现自相似分形结构，静态求和规则 $\chi_T = \frac{1}{k_B T}\int \mathrm{d}^d r\, G(\mathbf{r})$ 把响应函数发散与长程关联紧紧绑定。
2. **六大临界指数与普适性**：$(\alpha, \beta, \gamma, \delta, \nu, \eta)$ 刻画了热力学与关联奇异性；铁磁、气液、二元合金等微观迥异的系统只因共享空间维度 $d$ 与序参量对称性 $n$ 而落入同一普适类。
3. **Landau 唯象理论**：基于对称性写下自由能展开，对称性允许三次项（或负四次项配正六次项）时必为一级相变；$\mathbb{Z}_2$ 连续相变给出平均场指数 $(\alpha, \beta, \gamma, \delta, \nu, \eta) = (0, 1/2, 1, 3, 1/2, 0)$，但因忽略空间涨落而在 $d \lt 4$ 失效。
4. **标度假说与四大标度律**：由 $f_s(t, h) = b^{-d} f_s(b^{y_t} t, b^{y_h} h)$ 与 $G(\mathbf{r}; t, h) = b^{-2(d-y_h)} G(\mathbf{r}/b; b^{y_t} t, b^{y_h} h)$ 推出全部六指数仅依赖 $(y_t, y_h)$，严格给出 Rushbrooke（$\alpha + 2\beta + \gamma = 2$）、Widom（$\gamma = \beta(\delta - 1)$）、Fisher（$\gamma = (2-\eta)\nu$）与 Josephson 超标度律（$d\nu = 2 - \alpha$，$d \le 4$）。
5. **下游接口**：计算 $(y_t, y_h)$ 与从微观机制证明普适性的重整化群理论在[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)展开，并与 [QFT 书单圈重整化](../../qft-sm/docs/stage-04-qft-core/06-one-loop-renormalization.md)共享同一套数学内核。

## 自检问题

**1.** 仅利用热力学恒等式与热力学稳定性（不借助标度假说），严格证明磁系统在 $t \to 0^-$ 处满足 **Rushbrooke 不等式** $\alpha' + 2\beta + \gamma' \ge 2$。（提示：利用磁系统的定场与定磁化强度热容之差公式 $c_H - c_M = T \left(\frac{\partial m}{\partial T}\right)_H^2 / \chi_T$。）

<details markdown="1"><summary>点击显示答案</summary>

首先推导磁系统的热容差公式。将总自由能密度（Helmholtz 型，变量为 $T, m$）记作 $a(T, m)$，满足 $\mathrm{d}a = -s\,\mathrm{d}T + H\,\mathrm{d}m$；经 Legendre 变换得 Gibbs 型自由能密度 $f(T, H) = a - H m$，满足 $\mathrm{d}f = -s\,\mathrm{d}T - m\,\mathrm{d}H$，其中 $s$ 是熵密度。由此得 Maxwell 关系

$$\left(\frac{\partial s}{\partial H}\right)_T = \left(\frac{\partial m}{\partial T}\right)_H.$$

将熵密度 $s(T, H)$ 写成 $s(T, H(T, m))$，在固定 $m$ 下对 $T$ 求偏导并乘以 $T$：

$$c_M = T\left(\frac{\partial s}{\partial T}\right)_m = T\left(\frac{\partial s}{\partial T}\right)_H + T\left(\frac{\partial s}{\partial H}\right)_T \left(\frac{\partial H}{\partial T}\right)_m = c_H + T\left(\frac{\partial m}{\partial T}\right)_H \left(\frac{\partial H}{\partial T}\right)_m.$$

再利用三变量循环恒等式 $\left(\frac{\partial H}{\partial T}\right)_m = -\left(\frac{\partial m}{\partial T}\right)_H \Big/ \left(\frac{\partial m}{\partial H}\right)_T = -\left(\frac{\partial m}{\partial T}\right)_H / \chi_T$，代入即得

$$c_H - c_M = \frac{T}{\chi_T}\left(\frac{\partial m}{\partial T}\right)_H^2.$$

由热力学稳定性（[第 16 章](16-axiomatic-thermodynamics.md)），热容 $c_M \ge 0$ 且磁化率 $\chi_T \gt 0$，因此恒有

$$c_H \ge \frac{T}{\chi_T}\left(\frac{\partial m}{\partial T}\right)_H^2.$$

现在令外场 $H \to 0^+$，并在低温侧 $t = (T - T_c)/T_c \to 0^-$ 代入临界幂律行为（注意 $k_B$ 隐含于振幅与熵密度量纲中，两边量纲一致）：

- $c_H \sim A_- (-t)^{-\alpha'}$；
- $\chi_T \sim C_- (-t)^{-\gamma'}$；
- $m \sim B (-t)^\beta$，对 $T$ 求导得 $\left(\frac{\partial m}{\partial T}\right)_H = \frac{1}{T_c}\frac{\partial m}{\partial t} \sim -\frac{B\beta}{T_c}(-t)^{\beta - 1}$。

代入不等式并在 $T \to T_c^-$ 处化简：

$$A_- (-t)^{-\alpha'} \ge \frac{T_c}{C_- (-t)^{-\gamma'}} \cdot \frac{B^2 \beta^2}{T_c^2}(-t)^{2\beta - 2} = \frac{B^2 \beta^2}{C_- T_c}(-t)^{2\beta + \gamma' - 2}.$$

整理得

$$(-t)^{2 - \alpha' - 2\beta - \gamma'} \ge \frac{B^2 \beta^2}{A_- C_- T_c} \gt 0.$$

因为 $-t \to 0^+$，如果指数 $2 - \alpha' - 2\beta - \gamma' \gt 0$，不等式左端将趋于 $0$，与右端严格为正的常数矛盾！因此必然要求

$$2 - \alpha' - 2\beta - \gamma' \le 0 \quad \Longleftrightarrow \quad \alpha' + 2\beta + \gamma' \ge 2.$$

这证明了热力学稳定性本身就排除了三者之和小于 $2$ 的可能，而标度假说进一步表明涨落将不等号压紧为精确等号。

</details>

**2.** 考虑对称性允许三次项的 Landau 自由能密度（例如向列相液晶的简化标量模型）：

$$f(T, m) = f_0(T) + \frac{1}{2} a_0 t \, m^2 - \frac{1}{3} w \, m^3 + \frac{1}{4} u \, m^4, \qquad a_0 \gt 0,\ w \gt 0,\ u \gt 0.$$

求：（a）一级相变发生的精确转变温度 $t_1$ 与序参量跳变值 $m_1$；（b）单位体积的相变潜热密度 $L$（用 $a_0, w, u, T_c$ 表示）；（c）高温无序相 $m = 0$ 失稳的过冷极限 $t_-$ 与低温有序相失稳的过热极限 $t_+$。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 一级相变点 $t_1$ 与序参量跳变 $m_1$**

极值条件为 $\frac{\partial f}{\partial m} = m(a_0 t - w m + u m^2) = 0$。除了无序解 $m = 0$ 外，非零极值满足

$$u m^2 - w m + a_0 t = 0. \tag{1}$$

一级相变发生在有序相极小值与无序相自由能相等的瞬间，即 $f(t_1, m_1) = f(t_1, 0)$（且 $m_1 \neq 0$）：

$$\frac{1}{2} a_0 t_1 m_1^2 - \frac{1}{3} w m_1^3 + \frac{1}{4} u m_1^4 = 0 \;\Longrightarrow\; \frac{1}{2} a_0 t_1 - \frac{1}{3} w m_1 + \frac{1}{4} u m_1^2 = 0. \tag{2}$$

将式 (1) 乘以 $1/2$ 得 $\frac{1}{2} a_0 t_1 - \frac{1}{2} w m_1 + \frac{1}{2} u m_1^2 = 0$，与式 (2) 相减消去 $a_0 t_1$：

$$-\frac{1}{6} w m_1 + \frac{1}{4} u m_1^2 = 0 \;\Longrightarrow\; m_1 = \frac{2 w}{3 u}.$$

代回式 (1) 得转变约化温度：

$$a_0 t_1 = w m_1 - u m_1^2 = \frac{2 w^2}{3 u} - \frac{4 w^2}{9 u} = \frac{2 w^2}{9 u} \;\Longrightarrow\; t_1 = \frac{2 w^2}{9 a_0 u} \gt 0.$$

检验稳定性：在 $m_1$ 处，$\frac{\partial^2 f}{\partial m^2} = a_0 t_1 - 2 w m_1 + 3 u m_1^2 = \frac{2w^2}{9u} - \frac{4w^2}{3u} + \frac{4w^2}{3u} = \frac{2w^2}{9u} \gt 0$，确为极小值；且 $t_1 \gt 0$ 说明相变抢在二次项系数变号之前就以一级跳变的方式提前发生。

**(b) 单位体积潜热密度 $L$**

熵密度为 $s = -\left(\frac{\partial f}{\partial T}\right)_m = s_0(T) - \frac{a_0}{2 T_c} m^2$（利用平衡点处 $\partial f/\partial m = 0$，无需对 $m(T)$ 求全导）。因此在 $T_1 = T_c(1 + t_1)$ 处，无序相（$m=0$）转变为有序相（$m=m_1$）的熵跳变为 $\Delta s = s(0) - s(m_1) = \frac{a_0}{2 T_c} m_1^2 \gt 0$。故单位体积潜热为

$$L = T_1 \Delta s = T_c(1 + t_1)\frac{a_0}{2 T_c} m_1^2 = \frac{2 a_0 w^2}{9 u^2}\left(1 + \frac{2 w^2}{9 a_0 u}\right) \approx \frac{2 a_0 w^2}{9 u^2}$$

（后一近似在弱一级相变 $t_1 \ll 1$ 时成立）。

**(c) 过冷极限 $t_-$ 与过热极限 $t_+$**

- **过冷极限 $t_-$**：无序态 $m = 0$ 处的曲率为 $\frac{\partial^2 f}{\partial m^2}\big\rvert_{m=0} = a_0 t$。当 $t \gt 0$ 时 $m = 0$ 仍是局域极小（在 $0 \lt t \lt t_1$ 区间为过冷亚稳态），直到 $t_- = 0$ 时失稳。
- **过热极限 $t_+$**：由方程 (1)，非零实根存在的判别式要求 $\Delta = w^2 - 4 u a_0 t \ge 0$，等号取在

$$t_+ = \frac{w^2}{4 a_0 u} \gt t_1 = \frac{2 w^2}{9 a_0 u},$$

此时对应拐点序参量 $m_+ = \frac{w}{2u}$。当 $t \gt t_+$ 时，有序相的局域极小彻底消失。综上，在 $0 \lt t \lt \frac{w^2}{4a_0 u}$ 区间内存在两相亚稳共存与滞后回线，这是一级相变的典型特征。

</details>

**3.** 不使用块自旋缩放因子 $b$，直接从 Widom 单变量标度形式

$$f_s(t, h) = \lvert t\rvert^{2 - \alpha} \, \Phi_\pm\!\left(\frac{h}{\lvert t\rvert^{\Delta}}\right)$$

出发，要求当 $h \gt 0$ 固定而 $t \to 0$ 时，奇异自由能 $f_s(0, h)$ 保持有限且不为零。由此确定标度函数 $\Phi_\pm(x)$ 在 $x \to \infty$ 时的渐近幂律行为，并直接推出 $\Delta = \beta\delta$ 以及 Widom 标度律 $\gamma = \beta(\delta - 1)$。

<details markdown="1"><summary>点击显示答案</summary>

首先在零场极限 $h \to 0$（即 $x \equiv h/\lvert t\rvert^\Delta \to 0$）下，假设 $\Phi_\pm(x)$ 在 $x = 0$ 附近解析（在临界点以外的 $t \neq 0$ 处，零场附近自由能对 $h$ 的导数皆存在），做展开：

- 序参量（$t \lt 0$）：
  $$m(t, 0) = -\frac{\partial f_s}{\partial h}\Big\rvert_{h=0} = -\lvert t\rvert^{2 - \alpha - \Delta} \Phi_-'(0) \;\Longrightarrow\; \beta = 2 - \alpha - \Delta.$$
- 零场磁化率：
  $$\chi_T(t, 0) = -\frac{\partial^2 f_s}{\partial h^2}\Big\rvert_{h=0} = -\lvert t\rvert^{2 - \alpha - 2\Delta} \Phi_\pm''(0) \;\Longrightarrow\; -\gamma = 2 - \alpha - 2\Delta, \quad \text{即 } \gamma = 2\Delta - (2 - \alpha).$$

从上面两式消去 $\Delta$，立得 $\Delta = \beta + \gamma$ 且 $\alpha + 2\beta + \gamma = 2$。

现在考察临界等温线极限：固定 $h \gt 0$，令 $t \to 0$。此时自变量 $x = h / \lvert t\rvert^\Delta \to +\infty$。若 $\Phi_\pm(x)$ 在 $x \to \infty$ 时具有渐近幂律 $\Phi_\pm(x) \sim C \, x^p$，代入自由能表达式得

$$f_s(t, h) \sim C \, \lvert t\rvert^{2 - \alpha} \left(\frac{h}{\lvert t\rvert^{\Delta}}\right)^p = C \, \lvert t\rvert^{2 - \alpha - p\Delta} \, h^p.$$

物理上，在非零外场 $h \gt 0$ 存在时，对称性已被外场显式破缺，系统穿过 $t = 0$ 时不发生相变，自由能 $f_s(0, h)$ 必须是有限且非零的常数（与 $\lvert t\rvert$ 无关）。这就迫使 $\lvert t\rvert$ 的幂次严格为零：

$$2 - \alpha - p\Delta = 0 \;\Longrightarrow\; p = \frac{2 - \alpha}{\Delta}.$$

由此直接得到临界等温线上的奇异自由能与磁化强度：

$$f_s(0, h) \sim C \, h^{(2 - \alpha)/\Delta}, \qquad m(0, h) = -\frac{\partial f_s(0, h)}{\partial h} \propto h^{(2 - \alpha)/\Delta - 1}.$$

对照临界等温线定义 $m(0, h) \propto h^{1/\delta}$，比较指数得

$$\frac{1}{\delta} = \frac{2 - \alpha}{\Delta} - 1 = \frac{2 - \alpha - \Delta}{\Delta}.$$

回忆前面已经推出的 $\beta = 2 - \alpha - \Delta$，代入分子立得

$$\frac{1}{\delta} = \frac{\beta}{\Delta} \;\Longrightarrow\; \Delta = \beta\delta.$$

最后，把 $\Delta = \beta\delta$ 与前面得到的 $\Delta = \beta + \gamma$ 联立，立得 Widom 标度律：

$$\beta + \gamma = \beta\delta \;\Longrightarrow\; \gamma = \beta(\delta - 1).$$

这一推导展示了极强的自洽性：仅仅要求 $h \neq 0$ 时穿越 $t = 0$ 不出现非物理奇异性，就自动锁死了 $\Phi_\pm(x)$ 的无穷远渐近行为和临界等温线指数 $\delta$。

</details>

**4.** 当 $\mathbb{Z}_2$ 对称的 Landau–Ginzburg 自由能泛函被调节至四次项系数恰好为零（$u = 0$）的**三相临界点（tricritical point）**时，泛函写作

$$\mathcal{F}[m] = \int \mathrm{d}^d r \left[ f_0(T) + \frac{1}{2} K (\nabla m)^2 + \frac{1}{2} a_0 t \, m^2 + \frac{1}{6} v \, m^6 - h(\mathbf{r}) m(\mathbf{r}) \right], \qquad K, a_0, v \gt 0.$$

（a）计算三相临界点的全部六个平均场临界指数 $(\alpha, \beta, \gamma, \delta, \nu, \eta)$（注意比热 $c_h$ 在 $t \to 0^-$ 处的发散行为！）；（b）验证 Rushbrooke、Widom、Fisher 三条标度律是否成立；（c）利用 Josephson 超标度律 $d_c \nu = 2 - \alpha$ 确定三相临界点的**上临界维度 $d_c$**，并用 Ginzburg 判据独立核验该维度。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 三相临界点的六个平均场临界指数**

对均匀体系，极小条件 $\frac{\partial f}{\partial m} = 0$ 给出状态方程：

$$a_0 t \, m + v \, m^5 = h.$$

1. **序参量指数 $\beta$**：令 $h = 0$、$t \lt 0$，非零解满足 $v m^4 = a_0 (-t)$，因此
   $$m(t, 0) = \left(\frac{a_0}{v}\right)^{1/4} (-t)^{1/4} \;\Longrightarrow\; \beta = \frac{1}{4}.$$

2. **临界等温线指数 $\delta$**：令 $t = 0$，得 $v m^5 = h \;\Longrightarrow\; \delta = 5$。

3. **磁化率指数 $\gamma$**：对状态方程关于 $h$ 求导，得 $\chi_T^{-1} = a_0 t + 5 v m^4$。
   - $t \gt 0$ 时 $m = 0$，$\chi_T = \frac{1}{a_0} t^{-1}$；
   - $t \lt 0$ 时 $v m^4 = a_0 (-t)$，$\chi_T = \frac{1}{4 a_0} (-t)^{-1}$。
   两侧均给出 $\gamma = 1$（且振幅比变为 $C_+/C_- = 4$）。

4. **比热指数 $\alpha$**（注意这里不再是有限跳变！）：将 $t \lt 0$ 的平衡解 $m^2 = (a_0/v)^{1/2} (-t)^{1/2}$ 代回均匀自由能密度：
   $$f_{\min} - f_0 = \frac{1}{2} a_0 t \, m^2 + \frac{1}{6} v \, m^6 = \left(-\frac{1}{2} + \frac{1}{6}\right) \frac{a_0^{3/2}}{v^{1/2}} (-t)^{3/2} = -\frac{a_0^{3/2}}{3 v^{1/2}} (-t)^{3/2}.$$
   对 $T$ 求二阶导数（$t \to 0^-$）：
   $$c_h^{\mathrm{sing}} = -\frac{T}{T_c^2}\frac{\partial^2 (f_{\min} - f_0)}{\partial t^2} \approx \frac{a_0^{3/2}}{4 v^{1/2} T_c} (-t)^{-1/2} \;\Longrightarrow\; \alpha = \frac{1}{2}.$$
   可见在三相临界点，即使在平均场近似下，低温侧比热也已经按 $(-t)^{-1/2}$ 幂律发散！

5. **关联指数 $\nu$ 与 $\eta$**：在 $t \gt 0$ 的高斯近似下，$m^6$ 项不进入二次涨落核，故 Ornstein–Zernike 关联函数形式完全不变：$\tilde{G}(\mathbf{q}) = \frac{k_B T}{K q^2 + a_0 t}$，立得 $\nu = \frac{1}{2}$、$\eta = 0$。

汇总：$(\alpha, \beta, \gamma, \delta, \nu, \eta) = (1/2,\ 1/4,\ 1,\ 5,\ 1/2,\ 0)$。

**(b) 验证前三条标度律**

- Rushbrooke：$\alpha + 2\beta + \gamma = \frac{1}{2} + 2\left(\frac{1}{4}\right) + 1 = 2$，成立！
- Widom：$\beta(\delta - 1) = \frac{1}{4}(5 - 1) = 1 = \gamma$，成立！
- Fisher：$(2 - \eta)\nu = (2 - 0)\cdot \frac{1}{2} = 1 = \gamma$，成立！

**(c) 上临界维度 $d_c$**

将 $\alpha = 1/2$、$\nu = 1/2$ 代入 Josephson 超标度律 $d_c \nu = 2 - \alpha$：

$$d_c \cdot \frac{1}{2} = 2 - \frac{1}{2} = \frac{3}{2} \;\Longrightarrow\; d_c = 3.$$

用 Ginzburg 判据独立核验：在关联体积 $V_\xi \sim \xi^d$ 内，涨落与有序平方之比为

$$\frac{\langle (\delta m)^2\rangle_{V_\xi}}{m^2} \sim \frac{k_B T_c \, \chi_T / \xi^d}{m^2} \propto \frac{\lvert t\rvert^{-1} / \lvert t\rvert^{-d/2}}{\lvert t\rvert^{2\beta}} = \frac{\lvert t\rvert^{d/2 - 1}}{\lvert t\rvert^{1/2}} = \lvert t\rvert^{(d - 3)/2}.$$

当 $d \gt 3$ 时比值趋于零；当 $d \lt 3$ 时比值发散；恰好在 $d_c = 3$ 处于边缘！这一结论极具现实意义：因为我们生活的三维空间恰好等于三相临界点的上临界维度 $d = d_c = 3$，所以三维系统（如 $^3\mathrm{He}\text{–}^4\mathrm{He}$ 混合液）的三相临界点只需对平均场指数加上微小的对数修正就几乎严格精确！

</details>

**5.** （a）利用"每个关联体积 $\xi^d$ 贡献约 $k_B T_c$ 的奇异自由能"的物理图像，估算奇异自由能密度 $f_s(t, 0)$ 并由此导出 Josephson 超标度律 $d\nu = 2 - \alpha$；（b）已知二维 Ising 模型的关联指数为 $\nu = 1$、$\eta = 1/4$，仅利用四大标度律求出其余四个临界指数 $(\alpha, \beta, \gamma, \delta)$ 以及标度维数 $(y_t, y_h)$；（c）为什么 $d = 5$ 维 Ising 模型的平均场精确指数 $(\alpha=0, \nu=1/2)$ 违反 $d\nu = 2 - \alpha$？指出哪一步假设在 $d \gt 4$ 时不再成立。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 关联体积图像与 Josephson 超标度律**

在临界点附近，距离小于 $\xi$ 的微观自由度高度锁相、作为一个整体起伏，而距离大于 $\xi$ 的区域近似统计独立。因此整个体积 $V$ 可以近似划分为 $N_\xi \sim V / \xi^d$ 个独立的"关联块"。由统计力学能量均分与熵的量级估计，每个独立关联块承载的临界奇异自由能大约为 $k_B T_c$ 量级（无量纲常数系数为 $O(1)$），故总奇异自由能 $F_s \sim N_\xi k_B T_c = V k_B T_c / \xi^d$，单位体积奇异自由能密度为

$$f_s(t, 0) \sim \frac{k_B T_c}{\xi^d} \propto \frac{k_B T_c}{(\lvert t\rvert^{-\nu})^d} = k_B T_c \, \lvert t\rvert^{d\nu}.$$

对温度求二阶导数得零场比热的奇异部分：

$$c_h^{\mathrm{sing}} = -T\frac{\partial^2 f_s}{\partial T^2} = -\frac{T}{T_c^2}\frac{\partial^2 f_s}{\partial t^2} \propto \frac{k_B}{T_c}\lvert t\rvert^{d\nu - 2}.$$

对照 $c_h^{\mathrm{sing}} \propto \lvert t\rvert^{-\alpha}$，立即得到 Josephson 超标度律：

$$d\nu - 2 = -\alpha \;\Longrightarrow\; d\nu = 2 - \alpha.$$

**(b) 由 $\nu = 1, \eta = 1/4$ 反推二维 Ising（$d = 2$）全部指数**

1. 由 Josephson 律（$d = 2 \le 4$ 适用）：$\alpha = 2 - d\nu = 2 - 2\times 1 = 0$（具体表现为对数发散）；
2. 由 Fisher 律：$\gamma = (2 - \eta)\nu = \left(2 - \frac{1}{4}\right)\times 1 = \frac{7}{4}$；
3. 由 Rushbrooke 律：$\beta = \frac{2 - \alpha - \gamma}{2} = \frac{2 - 0 - 7/4}{2} = \frac{1}{8}$；
4. 由 Widom 律：$\delta = 1 + \frac{\gamma}{\beta} = 1 + \frac{7/4}{1/8} = 1 + 14 = 15$。

再由第 6.3 节关系求出两个标度维数：

$$y_t = \frac{1}{\nu} = 1, \qquad y_h = \frac{d + 2 - \eta}{2} = \frac{2 + 2 - 1/4}{2} = \frac{15}{8}.$$

全部六个临界指数均与 Onsager 与 Yang 的二维 Ising 严格解完全一致！

**(c) $d = 5$ 时 Josephson 超标度律失效的原因**

对 $d = 5$，平均场精确解给出 $d\nu = 5 \times \frac{1}{2} = \frac{5}{2}$，而 $2 - \alpha = 2 - 0 = 2$，两者不等。失效的根源在于第 6.2 节中我们把奇异自由能写成了仅含两个相关变量 $(t, h)$ 的函数 $f_s(t, h) = b^{-d} f_s(b^{y_t} t, b^{y_h} h)$，暗中假设一切无关变量 $u$ 都可以安全地直接设为零。

然而在 $d \gt 4$ 的 Landau–Ginzburg 理论中，四次项耦合 $u$ 的标度维数为 $y_u = 4 - d \lt 0$（无关变量），完整的自由能标度形式应写作

$$f_s(t, h, u) = b^{-d} f_s\!\left(b^{y_t} t,\; b^{y_h} h,\; b^{4-d} u\right).$$

在 $t \lt 0, h = 0$ 处，平均场自由能密度为 $f_s \propto -a_0^2 t^2 / u$，它对 $u$ 在 $u \to 0$ 处是**奇异发散**的（$f_s \propto u^{-1}$），绝不能把 $u$ 置零！把 $f_s(\pm 1, 0, b^{4-d} u) \propto (b^{4-d} u)^{-1}$ 代入标度式并取 $b = \lvert t\rvert^{-1/y_t} = \lvert t\rvert^{-1/2}$：

$$f_s(t, 0, u) \propto b^{-d} \cdot b^{-(4-d)} u^{-1} = b^{-4} u^{-1} = \lvert t\rvert^{2} u^{-1},$$

维度 $d$ 恰好与 $b^{-(4-d)}$ 精确抵消！于是 $\alpha$ 被锁定在 $0$ 而非 $2 - d/2$。这就是重整化群中"危险无关变量"打破超标度律的精确机制。

</details>

## 参考

- D. V. Schroeder, *An Introduction to Thermal Physics*, Ch. 8（相互作用系统、Ising 模型与相变入门）。
- R. K. Pathria & P. D. Beale, *Statistical Mechanics* (4th ed.), Ch. 12（相变：临界性、普适性与标度假说）& Ch. 13（Landau 理论与重整化群导引）。
- H. B. Callen, *Thermodynamics and an Introduction to Thermostatistics* (2nd ed.), Ch. 10（临界现象、临界指数与标度律）。
- M. Kardar, *Statistical Physics of Fields*, Ch. 1–4（Landau–Ginzburg 唯象理论、标度假说与重整化群）。
- L. P. Kadanoff, *Scaling laws for Ising models near $T_c$*, Physics Physique Fizika **2**, 263–272 (1966)（块自旋图像原始文献）。
- 本仓库相关笔记：
  - 上游：[第 22 章：相互作用经典气体](22-interacting-classical-gas.md)、[第 23 章：Ising 模型与平均场](23-ising-model-mean-field.md)、[第 17 章：涨落理论](17-fluctuation-theory.md)、[第 16 章：公理化热力学](16-axiomatic-thermodynamics.md)；
  - 下游：[凝聚态书第 9 章：相变与临界现象（Landau 理论与重整化群）](../../condensed-matter/docs/09-phase-transitions-criticality.md)、[凝聚态书 9s：二维 Ising 模型精确解](../../condensed-matter/docs/09s-2d-ising-model.md)、[QFT 书单圈重整化](../../qft-sm/docs/stage-04-qft-core/06-one-loop-renormalization.md)、[QFT 书路径积分](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)。
