# QCD：色 SU(3)、渐近自由与夸克禁闭

> 路线图位置：第 6 阶段（标准模型）· 第 3 篇
> 前置知识：Yang–Mills 理论（[第 6 阶段第 1 篇：Yang–Mills 规范理论](01-yang-mills.md)——β 函数、反屏蔽物理图像、三/四胶子顶点，本篇直接引用其结果）、QED（[第 4 阶段第 5 篇：QED](../stage-04-qft-core/05-qed.md)——尤其 $e^+e^-\to\mu^+\mu^-$ 截面）、群论基础（[量子力学书第 02 篇：SO(3)/SU(2) 与角动量](../../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)）。
> 学习目标：说清楚为什么夸克必须带三种"色"；写出 QCD 拉氏量并解释胶子为什么是 8 个；读懂渐近自由公式 $\alpha_s(Q^2)=4\pi/(b_0\ln(Q^2/\Lambda_{\mathrm{QCD}}^2))$ 的两个方向；理解禁闭的通量管与弦断裂图像；知道部分子模型、Bjorken 标度及其破坏如何一步步确立"质子由夸克组成、强相互作用是渐近自由的 SU(3) 规范理论"这一完整图景。

---

## 1. 一句话总结

**强相互作用是色 SU(3) 的 Yang–Mills 理论（量子色动力学，QCD）：夸克是色三重态，8 个带色的胶子传递相互作用；胶子自耦合产生的反屏蔽超过夸克的屏蔽，使耦合随能量升高而减小（渐近自由）——高能端微扰论合法（部分子模型、喷注），低能端耦合长到非微扰，把夸克和胶子永远锁在无色强子内部（禁闭）。**

下面把这句话逐层拆开。全文用自然单位 $\hbar=c=1$（质量与能量同量纲，用 eV 系单位），度规号差 $\eta_{\mu\nu}=\mathrm{diag}(+1,-1,-1,-1)$。

## 2. 为什么必须引入"色"

### 2.1 $\Delta^{++}$ 危机：夸克模型顶撞泡利原理

1960 年代夸克模型把强子谱整理得井井有条，但有一个刺眼的例外。$\Delta^{++}$ 重子（质量约 $1232\ \mathrm{MeV}$，自旋 $3/2$）由三个 u 夸克组成。在基态组态中检查波函数的每一部分：

- **味**：$uuu$，对任意两个夸克的交换完全对称；
- **自旋**：$J=3/2,\ m_J=+3/2$ 的态是 $|\uparrow\uparrow\uparrow\rangle$——三个自旋 $1/2$ 全部朝上，完全对称（由对称性可推出整个 $J=3/2$ 多重态的自旋部分都对称）；
- **空间**：基态 $L=0$，轨道波函数对交换对称。

三部分全对称 $\Rightarrow$ 总波函数对称。但夸克是自旋 $1/2$ 的费米子，泡利原理要求全同费米子的总波函数**反对称**。夸克模型在这里撞墙了。

出路（Greenberg 1964，Han–Nambu 1965 赋予动力学含义）：夸克还有一个隐藏的内部自由度，叫**色（color）**，每个夸克取三个值（习惯叫红、绿、蓝，只是标签）。$\Delta^{++}$ 的色波函数是完全反对称的单态

$$|\text{色部分}\rangle = \frac{1}{\sqrt 6}\,\epsilon_{ijk}\,|u^i u^j u^k\rangle,$$

其中 $\epsilon_{ijk}$ 是 Levi-Civita 符号，交换任意两个夸克变号。总波函数 $= \text{对称（味} \times \text{自旋} \times \text{空间）}\otimes \text{反对称（色）}$ 恢复反对称，泡利原理得救。

注意这个论证本身已经暗示色的数目是 **3**：$\epsilon_{ijk}$ 恰好需要三个指标值，才能从三个夸克构造出非零的反对称组合。

### 2.2 $R$ 值测量：直接数出 $N_c=3$

上面是逻辑必要性，下面是定量的实验证据。QED 篇算出了树图截面（见 [QED 笔记](../stage-04-qft-core/05-qed.md)）

$$\sigma(e^+e^-\to\mu^+\mu^-) = \frac{4\pi\alpha^2}{3s}.$$

把 $\mu^+$ 换成夸克：虚光子耦合到电荷（与色无关），每个味道 $q$ 贡献因子 $Q_q^2$，而每种夸克有 $N_c$ 个色、各自独立贡献。定义

$$R \equiv \frac{\sigma(e^+e^-\to\text{强子})}{\sigma(e^+e^-\to\mu^+\mu^-)} = N_c\sum_{q\ \text{开放}} Q_q^2.$$

逐段预言（$\sqrt s$ 低于对应夸克对阈值的味不计入）：

- $\sqrt s \approx 2\sim3\ \mathrm{GeV}$（$u,d,s$ 开放）：$R = N_c\left(\frac49+\frac19+\frac19\right) = \frac{2}{3}N_c$；
- $\sqrt s \approx 4\sim10\ \mathrm{GeV}$（加上 $c$）：$R = N_c\left(\frac49+\frac19+\frac19+\frac49\right) = \frac{10}{9}N_c$；
- $\sqrt s \approx 11\sim80\ \mathrm{GeV}$（再加 $b$）：$R = \frac{11}{9}N_c$。

实验在相应能区看到平台 $R\approx 2$ 与 $R\approx 10/3$，精确对应 $N_c = 3$。若 $N_c=1$，平台会是 $2/3$——差三倍，毫无歧义。这是对隐藏自由度的一次"人口普查"。（另一个独立证据：$\pi^0\to\gamma\gamma$ 衰变率正比于 $N_c^2$，实验值同样要求 $N_c=3$。）

## 3. QCD 拉氏量

把 QED 的构造原样升级到非阿贝尔群 SU(3)（构造细节见 Yang–Mills 篇），得到

$$\boxed{\;\mathcal L_{\mathrm{QCD}} = \sum_{f}\bar q_f\,\big(i\gamma^\mu D_\mu - m_f\big)\,q_f - \frac14 G^a_{\mu\nu}G^{a\mu\nu}, \qquad D_\mu = \partial_\mu - ig_s A_\mu^a T^a\;}$$

逐项说明：

- **夸克场** $q_f$：味道指标 $f = u,d,s,c,b,t$（QCD 对味道"色盲"，六项结构相同），每个 $q_f$ 携带色指标 $i=1,2,3$，是 SU(3) 的**基础表示 $\mathbf 3$（三重态）**。
- **生成元** $T^a = \lambda^a/2$（$a=1,\dots,8$），$\lambda^a$ 是 Gell-Mann 矩阵——泡利矩阵的 SU(3) 推广，满足 $[T^a, T^b] = if^{abc}T^c$。
- **胶子场** $A_\mu^a$：8 个规范玻色子，媒介强相互作用。
- 耦合常数 $g_s$，习惯写 $\alpha_s = g_s^2/4\pi$。

### 3.1 为什么是 8 个胶子而不是 9 个

味空间的直觉"夸克-反夸克组合传递作用"给出 $3\otimes\bar 3$，维数 $3\times3=9$。但 SU(3) 表示论分解是

$$\mathbf 3\otimes\bar{\mathbf 3} = \mathbf 8 \oplus \mathbf 1.$$

那个单态 $\mathbf 1$ 对应"色中性"的组合 $\propto \delta^i_j$——从矩阵语言看，$3\times3$ 复矩阵空间有 9 维，SU(3) 的李代数是**无迹**厄米矩阵，只有 $3^2-1=8$ 维；剩下的一维是单位矩阵（有迹），属于额外的 U(1) 而不是 SU(3)。规范玻色子与生成元一一对应，所以恰好 **8 个胶子**。换句话说：若规范群是 U(3) 就会有第 9 个"无色单态胶子"，它以同样强度耦合所有夸克、行为像第二个光子——自然界没有这种东西，这正是区分 SU(3) 与 U(3) 的物理判据。

### 3.2 场强与自耦合：与 QED 的本质区别

场强张量（推导见 Yang–Mills 篇）

$$G^a_{\mu\nu} = \partial_\mu A^a_\nu - \partial_\nu A^a_\mu + g_s f^{abc}A^b_\mu A^c_\nu.$$

关键是最后那一项：$\mathcal L$ 中的 $-\frac14 G^a_{\mu\nu}G^{a\mu\nu}$ 展开后除动能项外还含有三胶子顶点（$\sim g_s$）与四胶子顶点（$\sim g_s^2$）。**胶子自身携带色荷，因此互相直接作用**——光子不带电、无此性质。这一区别是后面两节全部物理（渐近自由与禁闭）的总根源。

类比说法：色荷之于 QCD 如电荷之于 QED，但荷有 3 种、媒介子有 8 种且媒介子自己也带荷。后面会看到，就是"媒介子带荷"这一条让整个理论的低能行为翻了过来。

## 4. 渐近自由：QCD 的招牌性质

### 4.1 从 β 函数到跑动耦合

Yang–Mills 篇算出了一圈 β 函数

$$\beta(g_s) = -\frac{b_0\,g_s^3}{16\pi^2}, \qquad b_0 = \frac{11C_A - 4T_F n_f}{3} = \frac{11\cdot 3 - 2n_f}{3},$$

其中 $C_A=3$（SU(3) 伴随表示的 Casimir）、$T_F=1/2$、$n_f$ 是参与圈图的夸克味道数。$n_f = 6$ 时 $b_0 = (33-12)/3 = 7 > 0$。

回顾符号的物理（Yang–Mills 篇的反屏蔽图像）：费米子圈贡献 $-2n_f/3$ 是**屏蔽**（与 QED 同号，虚夸克对像电介质）；胶子圈贡献 $+11$ 是**反屏蔽**——带色媒介子自耦合的效果与直觉相反，它把色荷"抹开"到周围空间，使远处看到的荷比近处**更大**。只要 $n_f \le 16$，反屏蔽获胜，$\beta<0$。

解跑动方程 $d\alpha_s/d\ln Q^2 = -b_0\alpha_s^2/(2\pi)$，得一圈公式

$$\boxed{\;\alpha_s(Q^2) = \frac{4\pi}{b_0\,\ln\!\big(Q^2/\Lambda_{\mathrm{QCD}}^2\big)}, \qquad \Lambda_{\mathrm{QCD}}\approx 200\ \mathrm{MeV}\;}$$

$\Lambda_{\mathrm{QCD}}$ 是解微分方程时出现的积分常数：理论本没有固有能标，跑动把无量纲耦合 $g_s$"兑换"成了一个有量纲的标度——这叫**量纲嬗变（dimensional transmutation）**。质子质量、强子谱的整个能标最终都由它设定（注意不是来自夸克质量：u、d 夸克质量只有几 MeV）。

### 4.2 两个方向读这个公式

- **$Q^2 \to$ 大**：$\ln$ 增长，$\alpha_s\to 0$。**渐近自由（asymptotic freedom）**：能量越高，夸克行为越接近自由粒子，微扰论合法。这为第 6 节的部分子模型补上了迟到多年的理论基础（Gross–Wilczek 与 Politzer，1973；2004 年诺贝尔物理学奖）。
- **$Q^2 \to \Lambda_{\mathrm{QCD}}^2$**：$\alpha_s \sim 1$ 并继续增大（公式本身在 $Q^2\to\Lambda^2$ 的奇点当然是一圈近似外推失败，但方向是对的）：低能区是**强耦合、非微扰**的领地——禁闭就发生在这里。

数值感受：

$$\alpha_s(M_Z^2) \approx 0.118, \qquad \alpha_s\big((1\ \mathrm{GeV})^2\big) \approx 0.5.$$

对比一下：QED 的 $\alpha$ 从低能的 $1/137$ 跑到 $M_Z$ 处约 $1/128$，缓慢**增大**（屏蔽）；$\alpha_s$ 在同样的能区从 $\sim 0.5$ 降到 $0.118$，方向相反、幅度大得多（反屏蔽）。高能物理里 QCD 修正可算，低能强子物理里 QCD 几乎无从下手——同一枚硬币的两面。

## 5. 禁闭：为什么永远看不到自由夸克

### 5.1 观测事实

没有人见过孤立的夸克或胶子。所有在实验中直接出现的强子都是**色单态**，组合规则由表示论直接给出：

- **介子** $q\bar q$：$\mathbf 3\otimes\bar{\mathbf 3} = \mathbf 8\oplus\mathbf 1$，取单态 $\frac{1}{\sqrt3}\big(\lvert r\bar r\rangle + \lvert g\bar g\rangle + \lvert b\bar b\rangle\big)$；
- **重子** $qqq$：$\mathbf 3\otimes\mathbf 3\otimes\mathbf 3 = \mathbf 1\oplus\mathbf 8\oplus\mathbf 8\oplus\mathbf 10$，取单态 $\frac{1}{\sqrt6}\epsilon_{ijk}\lvert q^i q^j q^k\rangle$。

也就是说，自然界只实现那些能拼出 $\mathbf 1$ 的组合。

### 5.2 线性势、通量管与弦断裂

格点 QCD 数值计算静态夸克-反夸克势，结果是

$$V(r) \approx -\frac{4}{3}\frac{\alpha_s}{r} + \sigma r, \qquad \sigma \approx 1\ \mathrm{GeV/fm}.$$

短距离是熟悉的库仑项（单胶子交换，因子 $4/3$ 是 SU(3) 色因子）；长距离是**线性增长**项，$\sigma$ 叫**弦张力**。物理图像：胶子带色、互相吸引，把色电场挤压成一根细长的**通量管**（类比第二类超导体中的磁通管），管中单位长度储能恒定 $\sigma$，于是能量随距离线性累积。

现在试着把一个介子拉开：$r$ 每增加 $1\ \mathrm{fm}$，势能存入约 $1\ \mathrm{GeV}$——拉长一两个 fm，储存的能量就足够从真空中产生一对新的轻夸克 $q'\bar q'$。于是弦**断裂**：原来的一对变成两个介子。再拉，再断。最终你手里永远只有更多的强子，绝无自由夸克。这就是**强子化（hadronization）**，也是"禁闭"一词的日常含义。

与 QED 库仑势的对照：

| 方面 | QED | QCD |
|---|---|---|
| 规范群 | $\mathrm{U}(1)$，阿贝尔 | $\mathrm{SU}(3)$，非阿贝尔 |
| 媒介子 | 光子，不带电荷 | 胶子，带色荷、自耦合 |
| 静态势 | $V(r) = -\alpha/r$ | $V(r) \approx -\frac{4}{3}\alpha_s/r + \sigma r$ |
| 大距离行为 | 势能趋于常数，电荷可孤立存在 | 势能线性增长，弦断裂产生新粒子对 |
| 孤立荷 | 自由电子随处可见 | 自由夸克/胶子从未出现 |

**格点证据一句话**：禁闭的判据是 Wilson 圈的**面积律**—— timelike 大矩形圈 $C$ 的真空期望值 $\langle W(C)\rangle \propto e^{-\sigma\,A(C)}$（$A$ 为圈围面积）等价于线性势；格点 Monte Carlo 模拟在纯规范理论中清楚看到面积律，并由此定出 $\sigma$，算出的强子谱与实验吻合到百分之几。

**诚实声明**：禁闭至今**没有**从 QCD 拉氏量出发的解析证明。紧密相关的命题——"四维 Yang–Mills 理论的存在性与质量间隙"——是 Clay 数学研究所千禧年大奖问题之一。渐近自由是严格算出来的，禁闭目前是数值证据 + 强物理直觉，这个不对称值得记住。这个千禧年难题的精确表述，以及为什么渐近自由让紫外端友好、质量间隙才是真正的深渊，见[构造性场论与四维 $\phi^4$ 的平凡性](../stage-04-qft-core/08-constructive-qft-triviality.md)。

## 6. 部分子模型与深度非弹散射（DIS）

渐近自由解释了"为什么高能下夸克近似自由"，但历史上顺序是反的：先有了实验看到质子内部像自由点粒子，后有了 QCD 追认。

### 6.1 实验与 Bjorken 标度

用高能电子轰击质子，虚光子携带四动量 $q$（$Q^2 = -q^2 > 0$），能量转移 $\nu = E - E'$。$Q^2$ 大（探针波长短）且 $\nu$ 大（质子被打碎而非弹性弹开）的过程叫**深度非弹散射**。定义无量纲变量

$$x = \frac{Q^2}{2m_p\nu}, \qquad 0 < x < 1.$$

1969 年 SLAC 实验发现：$Q^2$ 很大时，结构函数 $F_2$ **只依赖 $x$，不分别依赖 $Q^2$ 和 $\nu$**——这叫 **Bjorken 标度**。

为什么这事轰动？对比弹性散射：弹性 $ep\to ep$ 的截面由形状因子 $G(Q^2)$ 描述，实验上它按偶极形式 $\big(1 + Q^2/0.71\ \mathrm{GeV}^2\big)^{-2}$ 快速衰减——质子是有延展的，$Q^2$ 越大，整块东西被"完整弹开"的概率越小。如果质子内部是连续分布的电荷，非弹截面同样应随 $Q^2$ 幂次衰减。但实验上 $F_2$ 不衰减：**虚光子打到了质子内部无内部结构的点状组分**。Feynman 把这些组分命名为**部分子（parton）**。

### 6.2 $x$ 的物理意义与部分子模型公式

在**无穷动量系**（质子高速运动，内部横向运动因时间膨胀而"冻结"）中，质子可看作一束近乎自由的部分子的集合，虚光子与其中一个部分子做弹性散射。简单的运动学（部分子携带质子动量的份额 $\xi$，$2\xi P\cdot q \approx Q^2$）给出 $\xi = x$：

> **$x$ = 被击中的部分子所携带的质子纵向动量份额。**

于是结构函数直接是部分子动量分布的加权和（部分子模型 master 公式）：

$$F_2(x) = x\sum_q e_q^2\,\big[q(x) + \bar q(x)\big],$$

其中 $q(x)\,dx$ 是质子中动量份额在 $[x, x+dx]$ 内的夸克数（PDF，部分子分布函数），权重 $e_q^2$ 是电荷平方。

### 6.3 部分子就是夸克（还有胶子）的证据

- **自旋 $1/2$**：若组分是自旋 $1/2$ 费米子，角动量守恒禁止吸收纵向光子，给出 **Callan–Gross 关系** $F_2(x) = 2xF_1(x)$；自旋 0 组分的预言不同。实验支持前者。
- **电荷平方加权**：$F_2^{ep}$ 与中子靶 $F_2^{en}$ 的比值与夸克电荷赋值 $\{2/3, -1/3\}$ 一致。
- **动量账**：$\int_0^1 x\sum_q [q(x)+\bar q(x)]\,dx \approx 0.5$——夸克只带走质子动量的一半。另一半由**不参与电磁作用的胶子**携带。胶子就这样在动量守恒的账本里露了面。

## 7. QCD 对朴素部分子模型的修正

### 7.1 标度破坏：渐近自由的直接实验证据

精确测量发现 Bjorken 标度并不严格：$F_2$ 对 $Q^2$ 有微弱的**对数**依赖。QCD 给出自然的解释：$Q^2$ 越大的虚光子分辨率越高，能看到夸克在被打中之前辐射出的胶子、以及胶子劈裂成的 $q\bar q$ 对——所以"夸克携带多少动量"这个问题本身依赖于你用多大的 $Q^2$ 去问：$q(x) \to q(x, Q^2)$。演化规律是 **DGLAP 方程**

$$Q^2\frac{\partial q(x,Q^2)}{\partial Q^2} = \frac{\alpha_s(Q^2)}{2\pi}\,P\otimes q,$$

劈裂函数 $P$（夸克辐射胶子、胶子劈裂等概率）由 QCD 微扰计算。预言的定性特征——低 $x$ 处 $F_2$ 随 $Q^2$ 上升、高 $x$ 处下降——与实验定量吻合。注意标度是**对数**破坏而非幂次破坏，这正是跑动耦合 $\alpha_s \sim 1/\ln Q^2$ 的指纹：标度破坏的测量就是渐近自由的实验确认。

### 7.2 喷注：把夸克和胶子"看"在眼里

高能产生的夸克飞不出去（禁闭），它通过弦断裂一路产生新粒子，最终形成一锥准直的强子束——**喷注（jet）**。喷注继承了母夸克的方向和能量，是禁闭时代"夸克的可见化身"。两个标志性观测：

- $e^+e^-\to\text{强子}$ 的**两喷注**事件，角分布 $\propto 1+\cos^2\theta$——与 $e^+e^-\to\mu^+\mu^-$ 相同，证明源是自旋 $1/2$ 的点粒子（夸克）；
- 1979 年 PETRA 的**三喷注**事件：第三根喷注来自 $q$ 或 $\bar q$ 辐射的硬胶子，其角分布与流强性质证明母体是自旋 1 的粒子——胶子被直接"看到"了。

至此图景闭合：$R$ 值数出色，DIS 看到夸克，三喷注看到胶子，标度破坏确认渐近自由——QCD 的每个要素都有独立的实验锚点。

## 8. 小结

QED 与 QCD 是同一部规范理论机器的两种运行模式：

| | QED | QCD |
|---|---|---|
| 规范群 | $\mathrm{U}(1)$，阿贝尔 | $\mathrm{SU}(3)$，非阿贝尔 |
| 荷 | 电荷，1 种 | 色荷，3 种（$N_c=3$ 由 $R$ 值数出） |
| 媒介子 | 1 个光子，不带荷 | 8 个胶子（$\mathbf 3\otimes\bar{\mathbf 3} = \mathbf 8\oplus\mathbf 1$，单态除外），带荷自耦合 |
| β 函数一圈系数 | $b_0 < 0$，屏蔽 | $b_0 = (33-2n_f)/3 > 0$，反屏蔽 |
| 耦合跑动 | $\alpha$ 随 $Q^2$ 缓慢增大 | $\alpha_s = 4\pi/(b_0\ln(Q^2/\Lambda^2))$，随 $Q^2$ 减小 |
| 静态势 | $-\alpha/r$ | $-\frac{4}{3}\alpha_s/r + \sigma r$ |
| 孤立荷 | 存在（自由电子） | 禁闭：只有色单态强子（$\mathbf 1 \subset \mathbf 3\otimes\bar{\mathbf 3}$、$\mathbf 3\otimes\mathbf 3\otimes\mathbf 3$） |
| 微扰论适用区 | 全能区 | 仅高能/短距离（$\alpha_s(M_Z)\approx0.118$；$1\ \mathrm{GeV}$ 处约 $0.5$） |

要点回顾：

- 色是泡利原理逼出来的隐藏三态自由度（$\Delta^{++}$），$N_c=3$ 由 $R$ 值直接测量。
- QCD = 色 SU(3) 的 Yang–Mills 理论；胶子自耦合（三/四胶子顶点）是它区别于 QED 的全部根源。
- 渐近自由与禁闭是同一个 $b_0>0$ 的两端读法：高能自由可做微扰（部分子模型、DGLAP、喷注），低能强耦合只剩色单态。
- 禁闭有格点数值证据（Wilson 圈面积律、线性势、弦断裂），但解析证明仍是悬而未决的千禧年问题（关于含动态无质量夸克时的手征对称性破缺、弦断裂为何迫使禁闭改写进物理谱、Banks–Casher / Vafa–Witten / 't Hooft 反常匹配以及手征微扰论 $\chi$PT，详见补充章 [03s QCD 手征对称性破缺、动态夸克禁闭与低能强子谱](03s-chiral-symmetry-breaking-confinement-hadrons.md)）。

## 自检问题

**1.** 详细论证：为什么引入三种色以后，$\Delta^{++}$ 的波函数在泡利原理下变得合法？三色缺一不可体现在哪里？

<details markdown="1"><summary>点击显示答案</summary>

$\Delta^{++}$ 的组态是 $uuu$、$J=3/2$、$L=0$。逐一检查交换对称性：

- 味：三个夸克同为 u，交换任意两个，态不变——对称；
- 自旋：$m_J = +3/2$ 分量为 $|\uparrow\uparrow\uparrow\rangle$，全对称；由 SU(2) 对称性，$J=3/2$ 四重态的其他分量（如对称组合 $|\uparrow\uparrow\downarrow\rangle + \text{轮换}$）也都对称；
- 空间：$L=0$ 基态波函数只依赖相对距离，交换对称。

三部分全对称，而夸克是费米子，若无其他自由度，总波函数对称，违反泡利原理——这样的 $\Delta^{++}$ 不允许存在，但它明明被观测到了。

引入色自由度后，多夸克态在色空间取值 $\lvert i_1 i_2 i_3\rangle$（$i \in \{1,2,3\}$）。取色波函数为

$$\lvert C\rangle = \frac{1}{\sqrt6}\,\epsilon_{ijk}\lvert i\,j\,k\rangle,$$

交换任意两个夸克相当于交换 $\epsilon$ 的两个指标，$\lvert C\rangle \to -\lvert C\rangle$。总波函数 $=$ 对称 $\otimes$ 反对称 $=$ 反对称，泡利原理满足。

**三色的必要性**：要由 3 个夸克构造非零的全反对称色态，反对称化算符需要至少 3 个不同的色取值（两个指标取同一值时 $\epsilon_{ijk}=0$），故 $N_c \ge 3$；而 3 个夸克恰好完全反对称化也只消耗 3 个值，取 $N_c=3$ 最经济，且与 $R$ 值测量一致。$N_c=2$ 时 $\epsilon_{ij}$ 只有两个指标，三个夸克无法全反对称化，$\Delta^{++}$ 依然非法。

</details>

**2.** 从 $\mathbf 3\otimes\bar{\mathbf 3} = \mathbf 8\oplus\mathbf 1$ 出发解释胶子为什么是 8 个而不是 9 个。

<details markdown="1"><summary>点击显示答案</summary>

把夸克色指标写成列矢量 $q^i$（$i=1,2,3$，按 $\mathbf 3$ 变换），反夸克 $\bar q_i$ 按 $\bar{\mathbf 3}$ 变换。二者并积 $q^i\bar q_j$ 有 $3\times3=9$ 个分量，是一个 $3\times3$ 矩阵 $M^i_{\ j}$。任何矩阵可唯一分解为**无迹部分**加**迹部分**：

$$M^i_{\ j} = \underbrace{\left(M^i_{\ j} - \frac13\,\delta^i_j\,M^k_{\ k}\right)}_{\text{无迹，}9-1=8\ \text{个独立分量}} + \underbrace{\frac13\,\delta^i_j\,M^k_{\ k}}_{\text{正比于单位矩阵，1 个分量}}.$$

在 SU(3) 变换 $M \to UMU^\dagger$ 下，迹 $M^k_k$ 不变（单态 $\mathbf 1$），无迹部分保持无迹（八重态 $\mathbf 8$），两部分各自封闭——这就是 $\mathbf 3\otimes\bar{\mathbf 3} = \mathbf 8\oplus\mathbf 1$。

规范玻色子与群生成元一一对应。SU(3) 的李代数 = 无迹厄米 $3\times3$ 矩阵，维数 $3^2-1=8$，所以**恰好 8 个胶子**。迹部分对应单位矩阵，它生成的是一个整体 U(1) 相位变换，不是 SU(3) 的元素。若把规范群取成 U(3)（9 个生成元），第 9 个"单态胶子"会与所有夸克以同一强度耦合、且自身不带色、无自耦合——行为与光子无异，是一种额外的长程无质量中性矢量玻色子，实验上不存在。胶子数 8 而非 9，正是"规范群是 SU(3) 而非 U(3)"的直接体现。

</details>

**3.** 用一圈跑动公式，从 $\alpha_s(M_Z^2) = 0.118$ 反推 $\Lambda_{\mathrm{QCD}}$ 的量级（取 $n_f=5$），$M_Z = 91.2\ \mathrm{GeV}$。

<details markdown="1"><summary>点击显示答案</summary>

$n_f = 5$ 时

$$b_0 = \frac{33 - 2\times 5}{3} = \frac{23}{3} \approx 7.667.$$

由 $\alpha_s(Q^2) = 4\pi/\big(b_0\ln(Q^2/\Lambda^2)\big)$ 反解：

$$\ln\frac{Q^2}{\Lambda^2} = \frac{4\pi}{b_0\,\alpha_s} = \frac{12.566}{7.667\times 0.118} = \frac{12.566}{0.905} \approx 13.9.$$

于是

$$\frac{Q^2}{\Lambda^2} = e^{13.9} \approx 1.1\times 10^{6}, \qquad \frac{Q}{\Lambda} = e^{6.95} \approx 1.04\times 10^{3},$$

$$\Lambda = \frac{91.2\ \mathrm{GeV}}{1.04\times 10^3} \approx 0.088\ \mathrm{GeV} \approx 10^2\ \mathrm{MeV}.$$

即一圈精度下 $\Lambda \sim 100\ \mathrm{MeV}$，与公认值 $\Lambda_{\mathrm{QCD}} \approx 200\ \mathrm{MeV}$ 同量级（一圈公式在 $\alpha_s$ 不小的区域精度有限，两圈以上修正把数值拉回到约 $200\ \mathrm{MeV}$；本题要的是量级）。要点：$\Lambda$ 对 $\alpha_s$ 的取值是**指数敏感**的——$\alpha_s$ 测得稍准一点，$\Lambda$ 就差出因子，所以现代文献精确报 $\Lambda$ 时必须同时声明圈数与 $n_f$ 方案。

</details>

**4.** 用能量账解释：为什么弦断裂阻止了自由夸克的产生？（取 $\sigma \approx 1\ \mathrm{GeV/fm}$。）

<details markdown="1"><summary>点击显示答案</summary>

设介子中 $q\bar q$ 由通量管连接，势能 $V(r) = \sigma r$。要"把夸克拉出来"，需将它们分开很大距离 $r$，代价是

$$\Delta E = \sigma\, r \approx (1\ \mathrm{GeV/fm})\times r.$$

拉到 $r \approx 1\ \mathrm{fm}$，已存入约 $1\ \mathrm{GeV}$。而真空中产生一对轻夸克（如 $u\bar u$、$d\bar d$，组分质量约 $300\ \mathrm{MeV}$ 量级）只需约 $2\times 300\ \mathrm{MeV} \sim 0.6\ \mathrm{GeV}$，外加两个新强子的动能与结合能修正，总共 $\sim 1\ \mathrm{GeV}$ 上下。也就是说，**弦还没拉到远超强子尺寸，储存的能量就足够支付一对新夸克**：

$$q\ \overbrace{\text{——————}}^{\text{弦被拉长}}\ \bar q \;\longrightarrow\; q\,\bar q' \;+\; q'\,\bar q \qquad (\text{两个色单态介子}).$$

新产生的 $q'$ 与原来的 $\bar q$ 配对、$\bar q'$ 与 $q$ 配对，两端各自恢复色单态，通量管断成两截。继续注入能量只会重复这一过程——能量全部转化为更多强子（强子化/喷注）。要让夸克"自由"，需 $r\to\infty$，代价 $\sigma r \to \infty$，在有限能量的实验中永远付不起。对比 QED：库仑势趋于常数，把电子从原子核拉到无穷远只需有限的电离能，所以自由电荷存在；线性势无界增长，自由夸克不存在。这就是禁闭的能量学表述。

</details>

**5.** 为什么 Bjorken 标度意味着质子内部有点状组分？请与弹性散射形状因子的行为对比说明。

<details markdown="1"><summary>点击显示答案</summary>

截面（结构函数）对 $Q^2$ 的依赖直接反映靶的内部结构。考虑两个对照情形：

**弹性散射** $ep\to ep$：截面正比于形状因子平方 $\lvert G(Q^2)\rvert^2$。实验给出偶极形式

$$G(Q^2) \approx \left(1 + \frac{Q^2}{0.71\ \mathrm{GeV}^2}\right)^{-2},$$

$Q^2$ 大时按 $Q^{-4}$ 衰减，截面按 $Q^{-8}$ 骤降。物理解读：虚光子波长 $\sim 1/Q$ 变短后，看到的是质子内部电荷的**延展分布**，各部分的散射振幅相互抵消（形状因子就是电荷分布的傅里叶变换）；要让整个质子作为一个整体反冲越来越难。

**深度非弹散射**：若质子内部同样是连续介质，非弹截面也应随 $Q^2$ 幂次衰减。但 SLAC 发现 $F_2$ 在 $Q^2 \gtrsim$ 几 $\mathrm{GeV}^2$ 后只依赖 $x = Q^2/(2m_p\nu)$，对 $Q^2$ 本身（固定 $x$）基本不变。这意味着：无论探针分辨率多高，截面都不衰减——虚光子遇到的是**没有内部结构、没有固有尺度**的东西，即点状组分。点粒子的散射没有形状因子可衰减（QED 篇里 $\sigma(e^+e^-\to\mu^+\mu^-) \propto 1/s$ 之外无任何形式因子，正是同一逻辑）。

再进一步，标度函数只含无量纲变量 $x$ 而不含任何有量纲标度（如 $1\ \mathrm{fm}$），这本身就是"组分无尺寸"的表述。Feynman 的部分子模型把这一点状组分与夸克等同，并由 Callan–Gross 关系确认其自旋为 $1/2$。后来观测到的微弱 $\ln Q^2$ 标度破坏也不是回到延展结构，而是 QCD 辐射修正（第 7 节）——点状结论反而被渐近自由加固了。

</details>

## 参考

- Peskin & Schroeder《An Introduction to Quantum Field Theory》：第 16 章（非阿贝尔规范理论量子化、渐近自由）、第 17 章（$e^+e^-$ 湮灭、深度非弹散射与部分子模型）。
- Schwartz《Quantum Field Theory and the Standard Model》：第 26 章（QCD 与渐近自由）、第 32 章（深度非弹散射、PDF 与 DGLAP 方程）。
- Griffiths《Introduction to Elementary Particles》：第 8–9 章（夸克模型、色的引入、QCD 的粒子物理视角与实验证据，含 $\Delta^{++}$ 与 $R$ 值）。
- Cheng & Li《Gauge Theory of Elementary Particle Physics》：第 6 章（QCD）与第 7 章（硬散射过程与标度破坏）。
- Georgi《Lie Algebras in Particle Physics》：SU(3) 表示论章节（$\mathbf 3\otimes\bar{\mathbf 3}$、$\mathbf 3\otimes\mathbf 3\otimes\mathbf 3$ 分解的系统推导）。
