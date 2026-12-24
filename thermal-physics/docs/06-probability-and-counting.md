# 概率与计数：大数定律、Stirling 渐近与高维相空间几何

> 路线图位置：第 2 部分（统计力学基础）· 第 6 章
> 前置知识：微积分、概率论基础、理论力学第 10 章（[正则变换与辛几何](../../classical-mechanics/docs/10-canonical-transformations-symplectic.md)，刘维尔定理）；本书第一部分（第 1–4 章现象热力学留下的微观问题）。
> 学习目标：理解为什么粒子数 $N \sim 10^{23}$ 反而把不可解的微观动力学简化为确定性的宏观规律；掌握二项分布、Stirling 渐近公式的高斯积分导出、中心极限定理与 $1/\sqrt{N}$ 相对涨落标度；通过 Einstein 固体热接触模型亲手算出一座宽度为 $1/\sqrt{N}$ 的极端高斯尖峰；掌握经典相空间中 Liouville 定理、量子相格 $h^{3N}$ 与全同粒子因子 $1/N!$ 的物理含义，严格推导 $d$ 维超球体积与理想气体态密度 $g(E) \propto E^{3N/2-1}$，并领会"高维球体积全部集中在表面薄壳"的几何奇迹。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**三体问题尚且混沌难解，而一摩尔气体（$N \sim 10^{23}$）的宏观行为却简单到只剩 $PV = N k_B T$，秘密不在力学方程突然变易，而在于大数统计与高维几何的联合暴政：所有微观态的组合分布都在极大值附近收窄成相对宽度仅 $1/\sqrt{N} \sim 10^{-12}$ 的尖针，高维相空间球体的体积几乎百分之百贴在表面薄壳上，使得"最概然""平均"与"实验必然观测"在热力学极限下彻底重合。**

## 2. 为什么 $N \sim 10^{23}$ 反而让问题变简单

第一部分（第 1–4 章）收官时留下了三个现象热力学答不了的问题：状态方程与热容从何而来、熵究竟在"数"什么、微观可逆力学如何涌现宏观不可逆。从本章起，我们正式跨入微观世界。面对一瓶普通气体（粒子数 $N \sim N_A \approx 6.02 \times 10^{23}$），人们的第一反应往往是绝望：写下 $6N \sim 10^{24}$ 个耦合哈密顿方程，连初始条件都无法记录，更谈何求解？

统计力学反其道而行之：**放弃追踪单个粒子的精确轨道，转而数清与同一宏观状态相容的微观态个数**。为此必须严格区分两个概念：

- **微观态（microstate）**：系统全部微观自由度的完整指定。在量子力学里是一个多体本征态（或希尔伯特空间中的一组正交基态），在经典力学里是 $6N$ 维相空间 $\Gamma$ 中的一个点 $(q_1,\dots,q_{3N}; p_1,\dots,p_{3N})$。
- **宏观态（macrostate）**：仅由少数几个宏观可观测量（如总能量 $E$、体积 $V$、粒子数 $N$、总磁矩 $M$）刻画的粗粒化状态。

同一个宏观态背后对应着海量微观态，其总数称为该宏观态的**微观态数（multiplicity / 统计权重）**，记作 $\Omega$。统计力学的核心魔法在于：当 $N \sim 10^{23}$ 时，不同宏观态对应的 $\Omega$ 之间不是差几倍，而是差出 $e^{10^{20}}$ 量级的鸿沟。在如此悬殊的权重对比下，只要孤立系统的微观动力学能够公平地遍历可达微观态（下一章的等概率原理），系统就会以压倒性概率停留在使 $\Omega$ 极大的唯一宏观态上，偏离它的概率小到在宇宙年龄内都不会发生一次。

这里有必要建立对**超大数层级**的直觉，因为在统计力学里我们几乎总在对 $\ln\Omega$ 做渐近近似：

| 数量级类型 | 典型例子（$N \sim 10^{23}$） | 取自然对数 $\ln(\cdot)$ | 物理角色 |
| :--- | :--- | :--- | :--- |
| 常规大数 $O(N)$ | $N \sim 10^{23}$ | $\ln N \approx 53$ | 粒子数、能量、广延熵 $S/k_B$ |
| 指数级大数 $O(e^N)$ | $2^N \sim 10^{3 \times 10^{22}}$ | $N\ln 2 \sim 10^{23}$ | 微观态数 $\Omega$、相空间体积 |
| 乘积混合 $N^a e^{bN}$ | $\sqrt{N}\,e^{cN}$ | $cN + a\ln N \approx cN$ | 幂次前因子对 $\ln\Omega$ 贡献仅 $O(10^{-21})$ |

最后一行是贯穿全书的计算护身符：只要我们关心的物理量是 $\ln\Omega$（例如 Boltzmann 熵 $S = k_B \ln\Omega$），**任何多项式级别的前因子（$N$、$\sqrt{2\pi N}$ 乃至 $N^{100}$）在取对数后都只是 $O(\ln N)$ 的零头，与主导项 $O(N)$ 相比小了二十多个数量级**。但在计算归一化概率密度本身（而非其对数）时，这些前因子仍然必须精确保留。

## 3. 二项分布、Stirling 渐近与大数定律

### 3.1 二项分布的精确矩

先看统计力学最简单的原型：由 $N$ 个相互独立的双态系统组成的集合（例如 $N$ 个无相互作用的自旋-$1/2$ 顺磁体，或 $N$ 次独立抛币）。单个个体处于"上"态的概率为 $p$，处于"下"态的概率为 $q = 1 - p$。恰好有 $n$ 个个体处于"上"态的概率服从**二项分布**：

$$P(n) = \binom{N}{n} p^n q^{N-n} = \frac{N!}{n!(N-n)!}\,p^n q^{N-n}, \qquad n = 0, 1, \dots, N.$$

为了求均值与方差，不必硬算阶乘求和，直接利用二项式定理 $F(p, q) \equiv (p + q)^N = \sum_{n=0}^N \binom{N}{n} p^n q^{N-n}$ 作为生成函数，对 $p$ 施加算符 $p\frac{\partial}{\partial p}$ 并最后令 $p + q = 1$：

$$\langle n \rangle = \left. p\frac{\partial}{\partial p}(p + q)^N \right\rvert_{p+q=1} = N p,$$

$$\langle n^2 \rangle = \left. \left(p\frac{\partial}{\partial p}\right)^2 (p + q)^N \right\rvert_{p+q=1} = Np + N(N-1)p^2.$$

由此立得精确方差 $\sigma_n^2 \equiv \langle n^2 \rangle - \langle n \rangle^2$ 与**相对涨落**：

$$\boxed{\;\mu = \langle n \rangle = Np, \qquad \sigma_n = \sqrt{Np(1-p)}, \qquad \frac{\sigma_n}{\mu} = \sqrt{\frac{1-p}{p}}\,\frac{1}{\sqrt{N}}\;}$$

当 $p = 1/2$ 时，$\Omega(N, n) = \binom{N}{n}$ 的峰值位于 $n = N/2$，而分布的特征宽度只有 $\sigma_n = \sqrt{N}/2$。取 $N = 10^{23}$，平均朝上的自旋数为 $5 \times 10^{22}$，典型涨落仅约 $1.6 \times 10^{11}$，相对宽度 $\sigma_n / \mu \sim 3 \times 10^{-12}$——相当于测量地球到太阳的距离时误差不到半毫米。

### 3.2 Stirling 渐近公式的高斯积分导出

要在 $N \gg 1$ 时解析处理 $\binom{N}{n}$、$\Omega(N,q)$ 以及高维球体积中的 Gamma 函数，必须掌握 **Stirling 渐近公式**。从阶乘的 Euler Gamma 积分表示出发：

$$N! = \Gamma(N + 1) = \int_0^\infty t^N e^{-t}\,\mathrm{d}t = \int_0^\infty \exp\bigl(f(t)\bigr)\,\mathrm{d}t, \qquad f(t) \equiv N\ln t - t.$$

当 $N \gg 1$ 时，被积函数 $e^{f(t)}$ 在 $f(t)$ 的极大值点附近极度尖锐，这就是渐近分析中大名鼎鼎的 **Laplace 方法（鞍点近似）**。求一阶与二阶导数：

$$f'(t) = \frac{N}{t} - 1 = 0 \implies t_0 = N, \qquad f''(t) = -\frac{N}{t^2} \implies f''(N) = -\frac{1}{N} \lt 0.$$

将 $f(t)$ 在 $t_0 = N$ 处作 Taylor 展开，令偏移量 $u \equiv t - N$：

$$f(N + u) = N\ln N - N - \frac{u^2}{2N} + \frac{u^3}{3N^2} - \frac{u^4}{4N^3} + \cdots.$$

被积函数显著非零的区域宽度为 $|u| \sim \sqrt{N}$。在此区域内，高阶项的量级分别为 $\frac{u^3}{N^2} \sim N^{-1/2}$ 与 $\frac{u^4}{N^3} \sim N^{-1}$，当 $N \to \infty$ 时趋于零；同时积分下限 $u = -N$ 远离峰值达 $\sqrt{N}$ 倍标准差，可将下限安全延拓至 $-\infty$：

$$N! \approx e^{N\ln N - N} \int_{-\infty}^\infty \exp\!\left(-\frac{u^2}{2N}\right)\mathrm{d}u = \left(\frac{N}{e}\right)^N \sqrt{2\pi N}.$$

取自然对数，便得到统计力学最常用的 **Stirling 渐近公式**：

$$\boxed{\;N! \sim \sqrt{2\pi N}\left(\frac{N}{e}\right)^N, \qquad \ln N! = N\ln N - N + \frac{1}{2}\ln(2\pi N) + O\!\left(\frac{1}{N}\right)\;}$$

高阶修正项为 $+\frac{1}{12N} + O(N^{-3})$（见自检问题 1）。事实上即便 $N = 10$，带 $\sqrt{2\pi N}$ 的 Stirling 公式相对误差也已低于 $0.83\%$；而到 $N \sim 10^{23}$ 时，连 $\frac{1}{2}\ln(2\pi N) \approx 27.4$ 在 $\ln N! \approx 5.2 \times 10^{24}$ 中也只是 $5 \times 10^{-24}$ 的微末修正，因此计算宏观熵时常可进一步简写为 $\ln N! \approx N\ln N - N$。

### 3.3 高斯极限、中心极限定理与大数定律

把 Stirling 公式代回二项分布 $P(n) = \frac{N!}{n!(N-n)!} p^n q^{N-n}$，令偏离均值的量 $\delta \equiv n - Np$（设 $|\delta| \ll Np, Nq$）。先处理指数主导项的对数：

$$\ln P(n) \approx N\ln N - n\ln n - (N-n)\ln(N-n) + n\ln p + (N-n)\ln q + \frac{1}{2}\ln\frac{N}{2\pi n(N-n)}.$$

将 $n = Np(1 + \frac{\delta}{Np})$ 与 $N - n = Nq(1 - \frac{\delta}{Nq})$ 代入前五项，利用 $\ln(1 + x) = x - \frac{x^2}{2} + O(x^3)$，零阶项与一阶项精确抵消，只剩二次项：

$$-n\ln\!\left(1 + \frac{\delta}{Np}\right) - (N-n)\ln\!\left(1 - \frac{\delta}{Nq}\right) = -\frac{\delta^2}{2Np} - \frac{\delta^2}{2Nq} + O\!\left(\frac{\delta^3}{N^2}\right) = -\frac{\delta^2}{2Npq} + O\!\left(\frac{\delta^3}{N^2}\right).$$

同时，Stirling 前因子给出 $\sqrt{\frac{N}{2\pi (Np)(Nq)}} = \frac{1}{\sqrt{2\pi Npq}}$（可见 $\sqrt{2\pi N}$ 项正是确保高斯概率分布自动归一化的关键！）。于是得到 **De Moivre–Laplace 高斯近似**：

$$P(n) \approx \frac{1}{\sqrt{2\pi\sigma_n^2}} \exp\!\left(-\frac{(n - Np)^2}{2\sigma_n^2}\right), \qquad \sigma_n^2 = Np(1-p).$$

这一现象绝不仅限于二项分布。设 $x_1, x_2, \dots, x_N$ 是 $N$ 个独立同分布（i.i.d.）的随机变量，每个具有有限均值 $\mu_1$ 与有限方差 $\sigma_1^2 \gt 0$，记总和 $X = \sum_{i=1}^N x_i$、样本均值 $\bar{x} = X/N$。那么：

1. **中心极限定理（CLT）**：无论单变量分布 $p_1(x)$ 原本长什么样（方形、双峰甚至偏态），只要二阶矩有限，标准化变量 $Z_N \equiv \frac{X - N\mu_1}{\sqrt{N}\sigma_1}$ 在 $N \to \infty$ 时依分布收敛到标准正态分布 $\mathcal{N}(0, 1)$；等价地，总和 $X$ 在均值附近呈高斯分布，均值 $\mu_X = N\mu_1$、标准差 $\sigma_X = \sqrt{N}\sigma_1$。
2. **大数定律与 $1/\sqrt{N}$ 标度**：广延量 $X$ 的相对涨落为

$$\boxed{\;\frac{\sigma_X}{\mu_X} = \frac{\sigma_1}{\mu_1}\frac{1}{\sqrt{N}} \propto \frac{1}{\sqrt{N}}\;}$$

当 $N \sim 10^{23}$ 时，相对涨落压低到 $10^{-12}$ 量级。即便只要求出现百万分之一（$10^{-6}$）的相对偏离，也已经对应着 $10^{6}$ 倍标准差，其高斯尾部概率约为 $\exp(-10^{12}/2)$——在物理上与严格为零毫无区别。统计力学中**涨落与广延性并存**的根基就在这里：广延量正比于 $N$，其涨落正比于 $\sqrt{N}$，因此宏观平均值变成几乎确定的锐利数值（例外恰好发生在相变临界点附近，此时粒子间关联长度发散、独立性假设失效，详见第 24 章）。

## 4. 玩具模型实战：Einstein 固体与热接触的极端尖峰

为了在正式引入微正则系综与熵之前就亲眼看到"热平衡如何从纯组合计数中涌现"，我们用统计力学最经典的玩具模型——**Einstein 固体**——做一次端到端演练。

### 4.1 单个 Einstein 固体的微观态数

在 Einstein 模型中，由 $N_a$ 个原子组成的晶体被近似为 $N = 3N_a$ 个彼此独立、位置可分辨的一维量子谐振子，共有同一角频率 $\omega$。单个振子的能级为 $\varepsilon_k = (n_k + \frac{1}{2})\hbar\omega$（$n_k = 0, 1, 2, \dots$）。忽略固定的零点能 $\frac{1}{2}N\hbar\omega$，若整个固体携带 $q$ 份不可分辨的能量子（总激发能 $E = q\hbar\omega$），则一个微观态由满足约束

$$n_1 + n_2 + \cdots + n_N = q \qquad (n_k \in \mathbb{Z}_{\ge 0})$$

的整数数组 $(n_1,\dots,n_N)$ 唯一指定。用组合数学的**隔板法（stars and bars）**：把 $q$ 个相同的能量子圆点排成一列，再插入 $N - 1$ 块隔板将它们分成 $N$ 个（允许为空的）区间，分别对应 $N$ 个振子分得的量子数。在总共 $q + N - 1$ 个位置里任选 $q$ 个放能量子（其余放隔板），总微观态数为

$$\boxed{\;\Omega(N, q) = \binom{q + N - 1}{q} = \frac{(q + N - 1)!}{q!\,(N - 1)!}\;}$$

在大系统极限 $N \gg 1$、$q \gg 1$ 下，忽略 $N - 1$ 与 $N$ 的微小差别，直接套用 $\ln M! \approx M\ln M - M$，立得 Einstein 固体微观态数的对数渐近式：

$$\ln\Omega(N, q) \approx (q + N)\ln(q + N) - q\ln q - N\ln N = N\left[\left(1 + \frac{q}{N}\right)\ln\!\left(1 + \frac{q}{N}\right) - \frac{q}{N}\ln\frac{q}{N}\right].$$

特别地，在**高温经典极限** $q \gg N$（平均每个振子分得远超 1 份能量子）下，展开 $\ln(1 + N/q) \approx N/q$，得到极为简洁的幂律行为：

$$\ln\Omega(N, q) \approx N\ln\frac{q}{N} + N \implies \Omega(N, q) \approx \left(\frac{eq}{N}\right)^N \qquad (q \gg N \gg 1).$$

### 4.2 两块 Einstein 固体接触时的极窄高斯峰

现在将两块 Einstein 固体 $A$（$N_A$ 个振子）与 $B$（$N_B$ 个振子）置于热接触中，使能量子可在两者间自由交换，但总能量子数 $q = q_A + q_B$ 保持守恒。指定宏观态参数 $q_A$（固体 $A$ 分得的能量子数）后，由于 $A$ 的任一微观态可与 $B$ 的任一微观态任意组合，复合系统的总微观态数为乘积：

$$\Omega_{\text{tot}}(q_A) = \Omega_A(N_A, q_A)\,\Omega_B(N_B, q - q_A).$$

为求 $\Omega_{\text{tot}}(q_A)$ 的极大值与峰宽，对其取对数 $\ln\Omega_{\text{tot}}(q_A) = \ln\Omega_A(q_A) + \ln\Omega_B(q - q_A)$ 并关于 $q_A$ 求导。利用上面导出的对数渐近式，单项导数为

$$\frac{\partial \ln\Omega(N, q)}{\partial q} = \ln\!\left(1 + \frac{N}{q}\right), \qquad \frac{\partial^2 \ln\Omega(N, q)}{\partial q^2} = -\frac{N}{q(q + N)} \lt 0.$$

令总微观态数的一阶导数为零，得到**最概然能量分配 $q_A^*$** 满足的条件：

$$\frac{\partial \ln\Omega_A}{\partial q_A}\bigg\rvert_{q_A^*} = \frac{\partial \ln\Omega_B}{\partial q_B}\bigg\rvert_{q_B^*} \implies \frac{q_A^*}{N_A} = \frac{q_B^*}{N_B} = \frac{q}{N_A + N_B}.$$

结果完全符合直觉：两块同种固体达到热平衡时，**每个振子平均分得的能量子数相等**！更深一层地看，极值条件写的是 $\frac{\partial \ln\Omega_A}{\partial E_A} = \frac{\partial \ln\Omega_B}{\partial E_B}$——两系统在热平衡时相等的物理量是温度 $T$，而这正是下一章用 $k_B \ln\Omega$ 定义熵与 $1/(k_B T) = \partial\ln\Omega/\partial E$ 的直接伏笔！

接着将 $\ln\Omega_{\text{tot}}(q_A)$ 在 $q_A^*$ 附近展开到二阶（令 $\Delta q_A \equiv q_A - q_A^*$）：

$$\ln\Omega_{\text{tot}}(q_A) \approx \ln\Omega_{\text{tot}}(q_A^*) - \frac{1}{2}\left[\frac{N_A}{q_A^*(q_A^* + N_A)} + \frac{N_B}{q_B^*(q_B^* + N_B)}\right](\Delta q_A)^2.$$

取指数即得极窄的高斯分布：

$$\boxed{\;\Omega_{\text{tot}}(q_A) \approx \Omega_{\text{tot}}(q_A^*)\exp\!\left(-\frac{(q_A - q_A^*)^2}{2\sigma_{q_A}^2}\right), \qquad \frac{1}{\sigma_{q_A}^2} = \frac{N_A}{q_A^*(q_A^* + N_A)} + \frac{N_B}{q_B^*(q_B^* + N_B)}\;}$$

取对称特例 $N_A = N_B = N$、$q_A^* = q_B^* = q/2$，立刻算出峰的相对半宽：

$$\sigma_{q_A} = q_A^*\sqrt{\frac{1 + N/q_A^*}{2N}} \implies \frac{\sigma_{q_A}}{q_A^*} = \frac{1}{\sqrt{2N}}\sqrt{1 + \frac{N}{q_A^*}}.$$

代入具体数字便能感受统计力学的惊人威力：取两块各含 $N = 10^{20}$ 个振子的微小晶体，高温极限（$q_A^* \gg N$）下相对峰宽 $\sigma_{q_A}/q_A^* \approx 7 \times 10^{-11}$。即使两块晶体最初冷热悬殊（比如全部能量集中在 $A$ 中），一旦接触，系统随机游走到微观态数暴增了约 $2^{10^{20}}$ 倍的平衡峰后，就再也不可能自发退回冷热分离的状态——**没有引入任何不可逆的微观力学定律，纯组合计数就已经让热传导变成了单行道**。

## 5. 经典相空间计数：Liouville 定理、量子相格与理想气体态密度

Einstein 固体拥有离散的量子能级，直接数整数解即可。但对于在三维容器中自由运动的经典理想气体，粒子的坐标与动量是连续变量，连续点集有不可数无穷多个点——我们该怎么"数"经典微观态？

### 5.1 Liouville 定理：为什么相空间体积元是唯一自然测度

$N$ 个三维无自旋粒子的经典微观态由 $6N$ 维**相空间（$\Gamma$ 空间）**中的一点 $(q, p) \equiv (q_1,\dots,q_{3N}; p_1,\dots,p_{3N})$ 描述。要把连续区域里的微观态"数"出来，必须先选定相空间上的积分测度 $\mu(\mathrm{d}q,\mathrm{d}p)$。选错测度会导致灾难：如果不同时刻同一批物理轨迹占用的测度变大或变小，那么"微观态个数"就会随时间无端增减，等概率统计将彻底失去时间一致性。

分析力学给出了唯一的答案。我们在[理论力学书第 10 章](../../classical-mechanics/docs/10-canonical-transformations-symplectic.md)已证明，哈密顿正则演化 $\dot{q}_i = \frac{\partial H}{\partial p_i}, \dot{p}_i = -\frac{\partial H}{\partial q_i}$ 是一族单参数正则（辛）变换，其相流速度场 $\mathbf{v}_\Gamma = (\dot{q}, \dot{p})$ 在相空间中严格无散：

$$\nabla_\Gamma \cdot \mathbf{v}_\Gamma = \sum_{i=1}^{3N}\left(\frac{\partial \dot{q}_i}{\partial q_i} + \frac{\partial \dot{p}_i}{\partial p_i}\right) = \sum_{i=1}^{3N}\left(\frac{\partial^2 H}{\partial q_i \partial p_i} - \frac{\partial^2 H}{\partial p_i \partial q_i}\right) = 0.$$

这就是 **Liouville 定理**：相空间中的代表点云像不可压缩流体一样流动，任意相体积元 $\mathrm{d}\Gamma \equiv \mathrm{d}^{3N}q\,\mathrm{d}^{3N}p$ 沿哈密顿演化严格守恒，且在任意正则变换 $(q,p) \to (Q,P)$ 下保持不变（雅可比行列式恒为 $1$）。因此，$\mathrm{d}^{3N}q\,\mathrm{d}^{3N}p$ 是唯一满足正则协变性与时间演化不变性的相空间测度。

### 5.2 两项量子修正：相格 $h^{3N}$ 与全同粒子因子 $1/N!$

仅凭相体积 $\int \mathrm{d}^{3N}q\,\mathrm{d}^{3N}p$ 仍有两个致命缺陷：其一，它带有 $(\text{作用量})^{3N}$ 的量纲，不能直接当作无量纲的"状态数"放进 $\ln\Omega$；其二，经典力学把粒子贴上 $1, 2, \dots, N$ 的编号标签，把粒子互换视作不同微观态，后续会引发熵不具广延性的 Gibbs 佯谬。量子力学一次性补全了这两块拼图：

1. **量子相格 $h^{3N}$**：考虑一维无限深势阱 $[0, L]$ 中的单个量子粒子，定态动量大小为 $p_n = \frac{nh}{2L}$（$n = 1, 2, \dots$）。动量不超过 $p_{\max}$ 的量子本征态总数是 $n_{\max} = \frac{2L p_{\max}}{h}$。而在经典二维相空间 $(q, p)$ 中，该粒子占据的矩形区域 $q \in [0, L]$、$p \in [-p_{\max}, p_{\max}]$ 面积恰好是 $A = 2L p_{\max}$。两者相除：

   $$\text{每个量子态占有的相空间面积} = \frac{A}{n_{\max}} = h = 2\pi\hbar.$$

   推广到 $3N$ 个自由度，每个量子多体本征态对应经典相空间中一个体积为 **$h^{3N}$** 的基本相格（半经典 Bohr–Sommerfeld 量子化与周期边界条件给出完全相同的系数 $h^{3N}$，且与容器形状无关，见自检问题 3 的谐振子验证）。

2. **全同粒子因子 $1/N!$**：在量子力学中，全同粒子不可分辨，交换任意两个粒子的坐标与动量得到的是**同一个**量子态（波函数仅差 $\pm 1$ 相位因子）。在经典稀疏极限（绝大多数粒子占据彼此不同的单粒子态，多重占据可忽略）下，一个量子多体态恰好对应经典 $\Gamma$ 空间里 $N!$ 个由粒子标号置换相连的等价相格。因此必须乘以修正因子 $1/N!$，避免把同一个物理态重复数 $N!$ 次。

综上，对于由 $N$ 个全同无自旋经典粒子组成的孤立系统，能量不超过 $E$ 的无量纲微观态总数（又称**累积相空间态数**）为

$$\boxed{\;\Sigma(E, V, N) = \frac{1}{N!\,h^{3N}} \int_{H(q, p) \le E} \mathrm{d}^{3N}q\,\mathrm{d}^{3N}p\;}$$

### 5.3 $d$ 维超球体积公式与理想气体态密度

把上式应用到盛在体积 $V$ 中的 $N$ 粒子单原子理想气体，哈密顿量仅为动能之和：

$$H(q, p) = \sum_{i=1}^N \frac{\mathbf{p}_i^2}{2m} = \frac{1}{2m}\sum_{\alpha=1}^{3N} p_\alpha^2 \le E.$$

坐标积分与动量积分完全解耦：每个粒子坐标独立遍历体积 $V$，贡献 $V^N$；动量分量满足 $\sum_{\alpha=1}^{3N} p_\alpha^2 \le 2mE$，恰好是 $3N$ 维动量空间中一个半径为 $R = \sqrt{2mE}$ 的超球体 $B_{3N}(R)$！

因此，计算理想气体的相空间体积归结为计算 **$d$ 维超球体体积 $V_d(R)$**。由标度伸缩可知 $V_d(R) = C_d R^d$，其表面积为 $S_{d-1}(R) = \frac{\mathrm{d}V_d}{\mathrm{d}R} = d\,C_d R^{d-1}$。为求常数 $C_d$，用 $d$ 维高斯积分作两次计算——先在直角坐标下因式分解，再在 $d$ 维球坐标下按半径积分：

$$I_d \equiv \int_{\mathbb{R}^d} e^{-(x_1^2 + \cdots + x_d^2)}\,\mathrm{d}^d x = \left(\int_{-\infty}^\infty e^{-x^2}\,\mathrm{d}x\right)^d = \pi^{d/2},$$

$$I_d = \int_0^\infty e^{-r^2}\,S_{d-1}(r)\,\mathrm{d}r = d\,C_d \int_0^\infty r^{d-1} e^{-r^2}\,\mathrm{d}r \overset{u = r^2}{=} \frac{d\,C_d}{2}\int_0^\infty u^{d/2 - 1} e^{-u}\,\mathrm{d}u = \frac{d\,C_d}{2}\,\Gamma\!\left(\frac{d}{2}\right).$$

利用 Gamma 函数递推关系 $\frac{d}{2}\,\Gamma\!\left(\frac{d}{2}\right) = \Gamma\!\left(\frac{d}{2} + 1\right)$，两式相等立得 $C_d = \frac{\pi^{d/2}}{\Gamma(d/2 + 1)}$：

$$\boxed{\;V_d(R) = \frac{\pi^{d/2}}{\Gamma\!\left(\frac{d}{2} + 1\right)}\,R^d, \qquad S_{d-1}(R) = \frac{2\pi^{d/2}}{\Gamma\!\left(\frac{d}{2}\right)}\,R^{d-1}\;}$$

快速检验低维特例：$d = 1$ 时 $\Gamma(3/2) = \frac{\sqrt{\pi}}{2} \implies V_1(R) = 2R$；$d = 2$ 时 $\Gamma(2) = 1 \implies V_2(R) = \pi R^2$；$d = 3$ 时 $\Gamma(5/2) = \frac{3\sqrt{\pi}}{4} \implies V_3(R) = \frac{4}{3}\pi R^3$，全部丝毫不差。

将 $d = 3N$ 与 $R = \sqrt{2mE}$ 代入 $\Sigma(E, V, N)$，立即求得 $N$ 粒子理想气体的精确半经典相空间总态数：

$$\boxed{\;\Sigma(E, V, N) = \frac{V^N}{N!\,h^{3N}} \cdot \frac{\pi^{3N/2}}{\Gamma\!\left(\frac{3N}{2} + 1\right)}(2mE)^{3N/2} = \frac{V^N}{N!\,\Gamma\!\left(\frac{3N}{2} + 1\right)}\left(\frac{2\pi m E}{h^2}\right)^{3N/2}\;}$$

对能量 $E$ 求导，就得到单位能量区间内的微观态数——**态密度（density of states）** $g(E) \equiv \frac{\partial \Sigma}{\partial E}$：

$$\boxed{\;g(E) = \frac{\partial \Sigma(E,V,N)}{\partial E} = \frac{V^N}{N!\,\Gamma\!\left(\frac{3N}{2}\right)}\left(\frac{2\pi m}{h^2}\right)^{3N/2} E^{3N/2 - 1} \propto E^{3N/2 - 1}\;}$$

这正是理想气体在相空间中的核心骨架：态密度随能量以极其陡峭的幂次 $E^{3N/2 - 1}$ 暴涨。后面在正则系综里，正是这个 $E^{3N/2-1}$ 的暴涨与 Boltzmann 因子 $e^{-\beta E}$ 的指数衰减激烈对撞，把能量分布雕琢成一根极细的高斯针。

## 6. 高维几何奇迹：体积集中在表面薄壳

在微正则系综里，一个孤立系统的能量并不占据整个超球内部 $H \le E$，而是被限制在一个极薄的能量壳层 $E - \Delta E \le H \le E$（其中测量精度或能级间距决定的壳厚满足 $\Delta E \ll E$）内。按定义，落在这个能量壳里的微观态数为

$$\Omega(E, V, N; \Delta E) = \Sigma(E, V, N) - \Sigma(E - \Delta E, V, N) \approx g(E)\,\Delta E.$$

初学者在这里往往会提出一个极其尖锐的质疑：**壳厚 $\Delta E$ 是人为选取的任意小量，如果微观态数 $\Omega$ 正比于 $\Delta E$，那用 $S = k_B \ln\Omega$ 定义的熵岂不是会依赖人为选择的 $\Delta E$？更奇怪的是，为什么教科书经常直接用整个实心球的 $\Sigma(E)$ 去替代薄壳的 $\Omega(E; \Delta E)$？**

答案藏在一个彻底违背三维日常直觉的**高维几何奇迹**里。考虑 $d$ 维半径为 $R$ 的超球体，剥去表面一层相对厚度为 $\epsilon$（$0 \lt \epsilon \ll 1$）的薄皮，剩下内球半径为 $(1 - \epsilon)R$。外层薄皮所占的体积分数为

$$\frac{V_d(R) - V_d\bigl((1 - \epsilon)R\bigr)}{V_d(R)} = 1 - (1 - \epsilon)^d \approx 1 - e^{-d\epsilon}.$$

看看维度 $d$ 飙升时的戏剧性变化：

- 在三维（$d = 3$）中，剥掉 $1\%$（$\epsilon = 0.01$）厚度的橘子皮，皮只占总体积的 $1 - 0.99^3 \approx 3\%$，绝大部分果肉在内部；
- 在宏观气体相空间（$d = 3N \sim 10^{23}$）中，哪怕皮的厚度只有半径的百亿分之一（$\epsilon = 10^{-10}$），内球剩余体积占比也只是 $(1 - 10^{-10})^{10^{23}} \approx e^{-10^{13}} \approx 0$——**几乎 100% 的高维球体体积都紧贴在最外层那张薄如蝉翼的皮上，整个球体内部几乎是"空"的！**

把这个几何事实代回理想气体的能量壳层，立刻化解全部疑虑。对于 $\Sigma(E) \propto E^{3N/2}$，能量壳层与实心球的态数比值为

$$\frac{\Omega(E; \Delta E)}{\Sigma(E)} = 1 - \left(1 - \frac{\Delta E}{E}\right)^{3N/2}.$$

即便壳厚取到荒谬的微小值 $\Delta E / E = 10^{-15}$，$(1 - 10^{-15})^{10^{23}} \approx e^{-10^8} \approx 0$，因此 $\Omega(E; \Delta E)$ 与 $\Sigma(E)$ 在数值上都几乎相等！哪怕把 $\Delta E / E$ 进一步压低到比 $1/N$ 还小（例如 $\Delta E / E = 10^{-30}$，此时 $\Omega \approx \frac{3N}{2}\frac{\Delta E}{E}\,\Sigma(E)$），取对数后依然有

$$\ln\Omega(E; \Delta E) = \ln\Sigma(E) + \ln\!\left(\frac{3N}{2}\frac{\Delta E}{E}\right).$$

第一项 $\ln\Sigma(E)$ 是 $O(N) \sim 10^{23}$ 量级，而第二项即使 $\Delta E / E$ 在 $10^{-5}$ 到 $10^{-30}$ 之间跨越 25 个数量级地任意改变，其对数也只变动区区 $\sim 58$，相对误差不到 $10^{-21}$！因此，在热力学极限 $N \to \infty$ 下，**实心球 $\Sigma(E)$、薄能量壳 $\Omega(E; \Delta E)$ 与能量超曲面态密度 $g(E)\,\delta_0$（$\delta_0$ 为任意固定能量标尺）给出的单粒子对数微观态数完全等价**：

$$\boxed{\;\lim_{N \to \infty}\frac{1}{N}\ln\Sigma(E, V, N) = \lim_{N \to \infty}\frac{1}{N}\ln\Omega(E, V, N; \Delta E) = \lim_{N \to \infty}\frac{1}{N}\ln\bigl[g(E)\,\delta_0\bigr]\;}$$

这就是高维几何给统计力学送上的终极礼物：微观态计数不仅在壳厚选择上彻底稳健，而且第 7 章一旦定义 $S = k_B \ln\Omega$，我们就可以按计算便利在 $\Sigma(E)$、$\Omega(E; \Delta E)$ 与 $g(E)$ 之间自由切换而丝毫不影响任何热力学结果。

## 小结

本章为第二部分统计力学铸好了全部数学与几何基石，四条主线环环相扣：

- **大数压制涨落**：对 $N$ 个独立单元的加和，中心极限定理与大数定律保证相对涨落 $\sigma/\mu \propto 1/\sqrt{N}$（$N \sim 10^{23}$ 时仅 $10^{-12}$），宏观态分布收窄成近乎确定性的尖峰。
- **渐近计数工具**：由 Laplace 鞍点高斯积分导出的 Stirling 公式 $\ln N! = N\ln N - N + \frac{1}{2}\ln(2\pi N) + O(N^{-1})$，是把阶乘与 Gamma 函数转化为广延热力学量的万能钥匙。
- **接触与尖峰原型**：Einstein 固体 $\Omega(N, q) = \binom{q+N-1}{q}$ 的热接触演示了最概然分配由 $\partial\ln\Omega_A/\partial q_A = \partial\ln\Omega_B/\partial q_B$ 锁定，且偏离平衡态的概率按宽度 $1/\sqrt{N}$ 高斯锐减。
- **连续相空间与高维几何**：Liouville 定理确立不变测度 $\mathrm{d}^{3N}q\,\mathrm{d}^{3N}p$，量子相格 $h^{3N}$ 与全同因子 $1/N!$ 将其化为无量纲态数 $\Sigma(E,V,N)$；$d$ 维球体积公式给出理想气体态密度 $g(E) \propto E^{3N/2-1}$，而高维球体积向表面薄壳的极端集中保证了 $\frac{1}{N}\ln\Sigma$、$\frac{1}{N}\ln\Omega$ 与 $\frac{1}{N}\ln(g\,\delta_0)$ 严格等价。

**通向下游与兄弟书的接口**：

- **直接开启第 7 章（微正则系综）**：将本章的 $\Omega$ 与等概率基本假设结合，立刻定义 Boltzmann 熵 $S = k_B \ln\Omega$；4.2 节中两块 Einstein 固体接触时的极值条件将正式升格为温度的微观定义 $1/T = (\partial S/\partial E)_{V,N}$，而 5.3 节的 $\Sigma(E,V,N)$ 将直接产出理想气体的 Sackur–Tetrode 熵公式（并将在第 9 章彻底清算 Gibbs 佯谬）。
- **直通第 8 章（正则系综）与第 17 章（涨落理论）**：本章的 Laplace 鞍点近似正是第 8 章证明微正则与正则系综等价的数学引擎，而二阶展开导出高斯涨落的套路将在第 17 章升级为普适的 Einstein 涨落理论。
- **与凝聚态书和 QFT 书的接口**：[凝聚态书第 2 章](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)把本章的 Einstein 固体推进到色散声子与 Debye 理论；[QFT 书路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)中的半经典稳相近似（$\hbar \to 0$）与本章 Stirling 导出中的 Laplace 鞍点近似（$N \to \infty$）共享同一套数学结构。

## 自检问题

**1.** 在 3.2 节利用 Gamma 函数 $N! = \int_0^\infty e^{N\ln t - t}\,\mathrm{d}t$ 导出 Stirling 公式时，我们只保留了指数的二阶展开项。请将 $f(t) = N\ln t - t$ 在 $t = N$ 处展开到四阶，通过变量代换 $t = N + \sqrt{N}\,x$ 与微扰高斯积分，严格推导出包含 $O(N^{-1})$ 修正项的 Stirling 渐近展开：

$$N! = \sqrt{2\pi N}\left(\frac{N}{e}\right)^N\left[1 + \frac{1}{12N} + O\!\left(\frac{1}{N^2}\right)\right],$$

并估算在 $N = 10$ 与 $N = 10^{23}$ 时，保留与舍弃 $\frac{1}{2}\ln(2\pi N)$ 对 $\ln N!$ 的相对误差。

<details markdown="1"><summary>点击显示答案</summary>

作变量代换 $t = N + \sqrt{N}\,x$，则 $\mathrm{d}t = \sqrt{N}\,\mathrm{d}x$，积分下限 $x = -\sqrt{N}$ 在大 $N$ 渐近展开中可延拓至 $-\infty$（截断误差呈指数级 $O(e^{-N/2})$ 小，远小于一切 $N^{-k}$ 幂次项）。展开指数：

$$N\ln(N + \sqrt{N}\,x) - (N + \sqrt{N}\,x) = N\ln N - N + N\ln\!\left(1 + \frac{x}{\sqrt{N}}\right) - \sqrt{N}\,x.$$

利用 $\ln(1 + u) = u - \frac{u^2}{2} + \frac{u^3}{3} - \frac{u^4}{4} + O(u^5)$（取 $u = x/\sqrt{N}$）：

$$N\ln\!\left(1 + \frac{x}{\sqrt{N}}\right) - \sqrt{N}\,x = -\frac{x^2}{2} + \frac{x^3}{3\sqrt{N}} - \frac{x^4}{4N} + O\!\left(N^{-3/2}\right).$$

将非高斯小项泰勒展开到 $O(N^{-1})$（注意 $x^3/\sqrt{N}$ 的平方项也是 $O(N^{-1})$，切勿遗漏！）：

$$\exp\!\left(\frac{x^3}{3\sqrt{N}} - \frac{x^4}{4N} + O(N^{-3/2})\right) = 1 + \frac{x^3}{3\sqrt{N}} + \left(\frac{x^6}{18} - \frac{x^4}{4}\right)\frac{1}{N} + O\!\left(N^{-3/2}\right).$$

代回积分并提取 $\sqrt{2\pi N}(N/e)^N$，化为标准正态分布的各阶矩 $\langle x^{2k} \rangle = \frac{1}{\sqrt{2\pi}}\int_{-\infty}^\infty x^{2k} e^{-x^2/2}\,\mathrm{d}x = (2k - 1)!!$（奇次矩 $\langle x^3 \rangle = 0$）：

$$N! = \sqrt{2\pi N}\left(\frac{N}{e}\right)^N \left[1 + \frac{1}{N}\left(\frac{\langle x^6 \rangle}{18} - \frac{\langle x^4 \rangle}{4}\right) + O\!\left(\frac{1}{N^2}\right)\right].$$

代入 $\langle x^4 \rangle = 3$ 与 $\langle x^6 \rangle = 15$：

$$\frac{15}{18} - \frac{3}{4} = \frac{5}{6} - \frac{3}{4} = \frac{10 - 9}{12} = \frac{1}{12}.$$

于是严格得证

$$N! = \sqrt{2\pi N}\left(\frac{N}{e}\right)^N\left[1 + \frac{1}{12N} + O\!\left(\frac{1}{N^2}\right)\right].$$

**相对误差估算**：
- 当 $N = 10$ 时，精确值 $\ln 10! \approx 15.1044$。不带 $\frac{1}{2}\ln(2\pi N)$ 的粗近似 $10\ln 10 - 10 \approx 13.0259$，相对误差高达 $13.8\%$；加上 $\frac{1}{2}\ln(20\pi) \approx 2.0702$ 后得 $15.0961$，绝对误差仅 $\frac{1}{120} \approx 0.0083$，相对误差骤降至 $0.055\%$。
- 当 $N = 10^{23}$ 时，$\ln N! \approx N\ln N - N \approx 5.20 \times 10^{24}$，而 $\frac{1}{2}\ln(2\pi N) \approx 27.4$，即便将其完全丢弃，相对误差也仅有 $27.4 / (5.20 \times 10^{24}) \approx 5.3 \times 10^{-24}$；再保留 $1/(12N)$ 项更是小到 $10^{-48}$ 量级。

</details>

**2.** 考虑 4.2 节中两块一般规模的 Einstein 固体 $A$（$N_A$ 个振子）与 $B$（$N_B$ 个振子）热接触，共享总能量子数 $q = q_A + q_B$（$N_A, N_B, q \gg 1$，不假定 $q \gg N$）。
(a) 证明高斯能量涨落的方差满足调和叠加关系 $\frac{1}{\sigma_{q_A}^2} = \frac{1}{\sigma_A^2} + \frac{1}{\sigma_B^2}$，其中 $\sigma_\alpha^2 \equiv \frac{q_\alpha^*(q_\alpha^* + N_\alpha)}{N_\alpha}$（$\alpha = A, B$）；
(b) 设固体 $B$ 充当远大于 $A$ 的"大热源"（$N_B \gg N_A$），引入平衡时每个振子的平均量子数 $\bar{n} \equiv q_A^*/N_A = q_B^*/N_B$，求出系统 $A$ 的相对能量涨落 $\sigma_{q_A}/q_A^*$，并分别讨论高温经典极限（$\bar{n} \gg 1$）与低温量子极限（$\bar{n} \ll 1$）的物理含义。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 对 $\ln\Omega_{\text{tot}}(q_A) = \ln\Omega_A(N_A, q_A) + \ln\Omega_B(N_B, q - q_A)$ 在最概然点 $q_A^*$ 附近作二阶展开。因 $q_B = q - q_A$，由链式法则得

$$\frac{\partial^2 \ln\Omega_{\text{tot}}}{\partial q_A^2}\bigg\rvert_{q_A^*} = \frac{\partial^2 \ln\Omega_A}{\partial q_A^2}\bigg\rvert_{q_A^*} + \frac{\partial^2 \ln\Omega_B}{\partial q_B^2}\bigg\rvert_{q_B^*}.$$

由 4.2 节对 $\ln\Omega(N, q) \approx (q + N)\ln(q + N) - q\ln q - N\ln N$ 的求导结果：

$$\frac{\partial \ln\Omega}{\partial q} = \ln(q + N) - \ln q \implies \frac{\partial^2 \ln\Omega}{\partial q^2} = \frac{1}{q + N} - \frac{1}{q} = -\frac{N}{q(q + N)}.$$

对照高斯分布 $\ln\Omega_{\text{tot}}(q_A) \approx \ln\Omega_{\text{tot}}(q_A^*) - \frac{(q_A - q_A^*)^2}{2\sigma_{q_A}^2}$，有 $\frac{1}{\sigma_{q_A}^2} = -\frac{\partial^2 \ln\Omega_{\text{tot}}}{\partial q_A^2}\big\rvert_{q_A^*}$，从而立得调和叠加关系：

$$\frac{1}{\sigma_{q_A}^2} = \frac{N_A}{q_A^*(q_A^* + N_A)} + \frac{N_B}{q_B^*(q_B^* + N_B)} = \frac{1}{\sigma_A^2} + \frac{1}{\sigma_B^2}, \qquad \sigma_\alpha^2 = \frac{q_\alpha^*(q_\alpha^* + N_\alpha)}{N_\alpha}.$$

**(b)** 用平衡时两固体共享的平均单振子量子数 $\bar{n} = q_A^*/N_A = q_B^*/N_B$ 改写 $\sigma_\alpha^2$：

$$\sigma_A^2 = N_A\,\bar{n}(\bar{n} + 1), \qquad \sigma_B^2 = N_B\,\bar{n}(\bar{n} + 1).$$

当 $B$ 是大热源（$N_B \gg N_A$）时，$\sigma_B^2 \gg \sigma_A^2$，故 $1/\sigma_B^2$ 可忽略，得 $\sigma_{q_A}^2 \approx \sigma_A^2 = N_A\,\bar{n}(\bar{n} + 1)$。于是系统 $A$ 的相对能量涨落为

$$\frac{\sigma_{q_A}}{q_A^*} = \frac{\sqrt{N_A\,\bar{n}(\bar{n} + 1)}}{N_A\,\bar{n}} = \frac{1}{\sqrt{N_A}}\sqrt{1 + \frac{1}{\bar{n}}}.$$

- **高温经典极限（$\bar{n} \gg 1$）**：$\frac{\sigma_{q_A}}{q_A^*} \approx \frac{1}{\sqrt{N_A}}$，与能量子分立性无关，完全由自由度数 $N_A$ 决定（正是经典能量均分对应的 $1/\sqrt{N}$ 涨落）。
- **低温量子极限（$\bar{n} \ll 1$）**：$\frac{\sigma_{q_A}}{q_A^*} \approx \frac{1}{\sqrt{N_A\,\bar{n}}} = \frac{1}{\sqrt{q_A^*}}$。此时能量子极其稀少，几乎所有振子都冻在基态，活跃激发态数约等于总能量子数 $q_A^*$，涨落退化为稀疏独立粒子的 **Poisson 散粒噪声** $\sigma_{q_A} \approx \sqrt{q_A^*}$；而单振子方差 $\bar{n}(\bar{n} + 1)$ 正是第 12 章玻色子占据数涨落的先声！

</details>

**3.** 把 5.3 节的经典相空间计数推广到另外两个基础模型，进一步验证量子相格 $h^{3N}$ 的精确性：
(a) **极端相对论理想气体**：体积 $V$ 内有 $N$ 个全同粒子，能量–动量色散关系为 $\varepsilon(\mathbf{p}) = c\lvert\mathbf{p}\rvert$。利用 Laplace 变换（或 Dirichlet 积分）计算能量不超过 $E$ 的半经典微观态总数 $\Sigma_{\text{rel}}(E, V, N)$ 与态密度 $g_{\text{rel}}(E)$ 的能量幂次；
(b) **三维经典简谐振子晶体**：$N$ 个可分辨定域原子，哈密顿量 $H = \sum_{i=1}^N \left(\frac{\mathbf{p}_i^2}{2m} + \frac{1}{2}m\omega^2 \mathbf{q}_i^2\right)$（无 $1/N!$ 因子）。通过相空间变量缩放将等能面化为 $6N$ 维超球，求 $\Sigma_{\text{HO}}(E, N)$，并证明在 $q \equiv E/(\hbar\omega) \gg 3N$ 的高能极限下，它与 $3N$ 个量子振子的 Einstein 固体累积态数 $\sum_{q'=0}^q \Omega(3N, q')$ 精确一致（连常数因子都分毫不差）。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 对极端相对论理想气体，坐标积分仍给出 $V^N$，动量积分区域为 $\sum_{i=1}^N p_i \le P \equiv E/c$（其中 $p_i = \lvert\mathbf{p}_i\rvert \ge 0$）：

$$\Sigma_{\text{rel}}(E, V, N) = \frac{V^N}{N!\,h^{3N}}\,I_N(P), \qquad I_N(P) \equiv (4\pi)^N \int_{\sum p_i \le P} p_1^2 \cdots p_N^2\,\mathrm{d}p_1 \cdots \mathrm{d}p_N.$$

对 $I_N(P)$ 关于 $P$ 作 Laplace 变换（$s \gt 0$），交换积分次序，对给定 $(p_1,\dots,p_N)$ 先积 $P$ 从 $\sum p_i$ 到 $\infty$：

$$\widetilde{I}_N(s) = \int_0^\infty e^{-sP} I_N(P)\,\mathrm{d}P = (4\pi)^N \int_0^\infty \cdots \int_0^\infty p_1^2 \cdots p_N^2 \left(\int_{\sum p_i}^\infty e^{-sP}\,\mathrm{d}P\right)\mathrm{d}p_1\cdots\mathrm{d}p_N.$$

内层积分等于 $\frac{1}{s}\prod_{i=1}^N e^{-s p_i}$，于是 $N$ 重积分完全因子化：

$$\widetilde{I}_N(s) = \frac{1}{s}\left(4\pi \int_0^\infty p^2 e^{-sp}\,\mathrm{d}p\right)^N = \frac{1}{s}\left(4\pi \cdot \frac{2!}{s^3}\right)^N = \frac{(8\pi)^N}{s^{3N+1}}.$$

利用 $\mathcal{L}\bigl[P^{3N}/(3N)!\bigr](s) = s^{-(3N+1)}$ 作逆变换，立得 $I_N(P) = \frac{(8\pi)^N}{(3N)!}\,P^{3N}$。代回 $P = E/c$：

$$\Sigma_{\text{rel}}(E, V, N) = \frac{1}{N!\,(3N)!}\left(\frac{8\pi V E^3}{h^3 c^3}\right)^N, \qquad g_{\text{rel}}(E) = \frac{\partial \Sigma_{\text{rel}}}{\partial E} = \frac{3N}{N!\,(3N)!}\left(\frac{8\pi V}{h^3 c^3}\right)^N E^{3N - 1} \propto E^{3N - 1}.$$

对比非相对论气体的 $g_{\text{NR}}(E) \propto E^{3N/2 - 1}$，能量幂次恰好翻倍（反映了 $\varepsilon \propto p$ 与 $\varepsilon \propto p^2$ 的色散差异）。

**(b)** 将 $3N$ 维坐标与动量统一记作 $(q_\alpha, p_\alpha)$（$\alpha = 1,\dots,3N$），作无交叉的线性缩放：

$$\tilde{p}_\alpha \equiv \frac{p_\alpha}{\sqrt{2m}}, \qquad \tilde{q}_\alpha \equiv \sqrt{\frac{m\omega^2}{2}}\,q_\alpha \implies \mathrm{d}q_\alpha\,\mathrm{d}p_\alpha = \frac{2}{\omega}\,\mathrm{d}\tilde{q}_\alpha\,\mathrm{d}\tilde{p}_\alpha.$$

于是能量条件 $H \le E$ 化为 $6N$ 维超球 $\sum_{\alpha=1}^{3N}(\tilde{q}_\alpha^2 + \tilde{p}_\alpha^2) \le E$，半径 $R = \sqrt{E}$。套用 5.3 节的 $d = 6N$ 维球体积公式 $V_{6N}(\sqrt{E}) = \frac{\pi^{3N}}{\Gamma(3N + 1)}\,E^{3N} = \frac{\pi^{3N}}{(3N)!}\,E^{3N}$，再除以量子相格 $h^{3N} = (2\pi\hbar)^{3N}$：

$$\Sigma_{\text{HO}}(E, N) = \frac{1}{(2\pi\hbar)^{3N}}\left(\frac{2}{\omega}\right)^{3N} \frac{\pi^{3N}}{(3N)!}\,E^{3N} = \frac{1}{(3N)!}\left(\frac{E}{\hbar\omega}\right)^{3N}.$$

所有的因子 $2$ 与 $\pi$ 完美消去！另一方面，对于 $3N$ 个一维量子谐振子，总能量子数不超过 $q = E/(\hbar\omega)$ 的精确量子微观态总数为（利用组合恒等式 $\sum_{q'=0}^q \binom{q' + M - 1}{q'} = \binom{q + M}{M}$）：

$$\Sigma_{\text{quantum}}(3N, q) = \sum_{q'=0}^q \binom{q' + 3N - 1}{q'} = \binom{q + 3N}{3N} = \frac{(q + 3N)(q + 3N - 1)\cdots(q + 1)}{(3N)!}.$$

当 $q \gg 3N$ 时，分子近似为 $q^{3N}$，故 $\Sigma_{\text{quantum}}(3N, q) \approx \frac{q^{3N}}{(3N)!} = \frac{1}{(3N)!}\left(\frac{E}{\hbar\omega}\right)^{3N}$，与经典相空间除以 $h^{3N}$ 算出的 $\Sigma_{\text{HO}}(E, N)$ 精确重合！这直接证明量子相格的大小必须是 $h^{3N}$ 而非 $\hbar^{3N}$。

</details>

**4.** 探索高维超球体的反直觉几何及其通向 Maxwell 速度分布的捷径：
(a) 证明对固定半径 $R = 1$，$d$ 维单位球体积 $V_d(1) = \frac{\pi^{d/2}}{\Gamma(d/2 + 1)}$ 在 $d \to \infty$ 时趋于 $0$，并求使 $V_d(1)$ 取得极大值的整数维度 $d$；
(b) 计算 $d$ 维单位球 $B_d(1)$ 在其外切超立方体 $[-1, 1]^d$ 中所占的体积比，说明高维立方体的体积几乎全集中在"尖角"；
(c) 在 $d$ 维单位球面 $S_{d-1}(1)$ 上按面积均匀随机取一点 $\mathbf{u} = (u_1, \dots, u_d)$，求单坐标 $u_1 \in [-1, 1]$ 的概率密度 $p(u_1) \propto (1 - u_1^2)^{(d-3)/2}$；证明在 $d \gg 1$ 时 $u_1$ 渐近服从方差为 $1/d$ 的高斯分布，并指出把 $d = 3N$、$u_1 = p_1/\sqrt{2mE}$ 与 $E = \frac{3}{2}N k_B T$ 代入后得到了什么著名物理公式。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 利用 Stirling 公式 $\Gamma(d/2 + 1) \sim \sqrt{\pi d}\left(\frac{d}{2e}\right)^{d/2}$，得 $d \gg 1$ 时的渐近行为：

$$V_d(1) = \frac{\pi^{d/2}}{\Gamma(d/2 + 1)} \sim \frac{1}{\sqrt{\pi d}}\left(\frac{2\pi e}{d}\right)^{d/2}.$$

由于底数 $2\pi e / d \lt 1$（一旦 $d \gt 2\pi e \approx 17.08$），且指数为 $d/2$，故 $V_d(1)$ 随 $d \to \infty$ 以超指数速度趋于 $0$。

要找整数极大值，考察步长为 $2$ 的递推比 $V_{d+2}(1)/V_d(1) = \frac{\pi}{(d/2 + 1)} = \frac{2\pi}{d + 2}$：可见偶数维在 $d = 4 \to 6$ 时增大（$2\pi/6 \gt 1$），$d = 6 \to 8$ 时减小（$2\pi/8 \lt 1$），故偶数维极大值在 $d = 6$；奇数维在 $d = 3 \to 5$ 时增大（$2\pi/5 \gt 1$），$d = 5 \to 7$ 时减小（$2\pi/7 \lt 1$），故奇数维极大值在 $d = 5$。直接比较两者数值：

$$V_5(1) = \frac{\pi^{5/2}}{\Gamma(7/2)} = \frac{8\pi^2}{15} \approx 5.2638, \qquad V_6(1) = \frac{\pi^3}{\Gamma(4)} = \frac{\pi^3}{6} \approx 5.1677.$$

因此 $V_d(1)$ 在 **$d = 5$** 维取得唯一极大值！

**(b)** 边长为 $2$ 的 $d$ 维外切超立方体 $[-1, 1]^d$ 体积为 $2^d$，故内切单位球所占体积比为

$$\frac{V_d(1)}{2^d} = \frac{(\pi/4)^{d/2}}{\Gamma(d/2 + 1)} \sim \frac{1}{\sqrt{\pi d}}\left(\frac{\pi e}{2d}\right)^{d/2} \xrightarrow{d \to \infty} 0.$$

几何原因在于：超立方体中心到面心的距离恒为 $1$，而中心到顶点的距离为 $\sqrt{d}$；随维度升高，立方体的 $2^d$ 个"尖角"远远伸出单位球之外，几乎吸干了全部体积。

**(c)** 在单位球面 $u_1^2 + \cdots + u_d^2 = 1$ 上，固定 $u_1 = \cos\theta$（$\theta \in [0, \pi]$）截出一个半径为 $r_\perp = \sin\theta = \sqrt{1 - u_1^2}$ 的 $(d - 2)$ 维球面，其 $(d - 2)$ 维面积正比于 $r_\perp^{d-2} = (1 - u_1^2)^{(d-2)/2}$。而球面上对应 $\mathrm{d}u_1$ 切片的倾斜弧长带宽为 $\mathrm{d}\theta = \frac{\mathrm{d}u_1}{\sin\theta} = \frac{\mathrm{d}u_1}{\sqrt{1 - u_1^2}}$。两者相乘即得带状面积元与 $u_1$ 的边缘概率密度：

$$p(u_1)\,\mathrm{d}u_1 \propto (1 - u_1^2)^{(d-2)/2} \cdot \frac{\mathrm{d}u_1}{\sqrt{1 - u_1^2}} = (1 - u_1^2)^{(d-3)/2}\,\mathrm{d}u_1.$$

（检验：$d = 3$ 时 $p(u_1) = \frac{1}{2}$ 为均匀分布，即阿基米德球带定理！）当 $d \gg 1$ 时，分布高度集中在赤道 $|u_1| \sim O(1/\sqrt{d}) \ll 1$ 附近，利用 $\ln(1 - u_1^2) = -u_1^2 + O(u_1^4)$：

$$p(u_1) \propto \exp\!\left[\frac{d - 3}{2}\ln(1 - u_1^2)\right] \approx \exp\!\left(-\frac{d}{2}\,u_1^2\right) = \exp\!\left(-\frac{u_1^2}{2\,(1/d)}\right).$$

这就是均值为 $0$、方差为 $1/d$ 的高斯分布（高维几何中的"赤道集中现象"）。现在把单原子理想气体固定总动能 $E = \frac{3}{2}N k_B T$ 的等能面代入：$d = 3N$，$u_1 = p_1/\sqrt{2mE}$，指数变为

$$-\frac{d}{2}\,u_1^2 = -\frac{3N}{2} \cdot \frac{p_1^2}{2m \cdot \frac{3}{2} N k_B T} = -\frac{p_1^2}{2m k_B T} \implies p(p_1) \propto \exp\!\left(-\frac{p_1^2}{2m k_B T}\right).$$

**这就是经典理想气体单粒子动量的 Maxwell–Boltzmann 分布！**从微正则几何视角看，Maxwell 分布不过是 $3N$ 维等能超球面上的均匀测度往单坐标轴上的投影！

</details>

**5.** 用本章 5.3 节导出的理想气体相空间态数 $\Sigma(E, V, N) = \frac{V^N}{N!\,\Gamma(3N/2 + 1)}\left(\frac{2\pi m E}{h^2}\right)^{3N/2}$，提前检验 Boltzmann 熵 $S \equiv k_B \ln\Sigma$（第 7 章核心定义）与全同粒子因子 $1/N!$ 的关系：
(a) 用 Stirling 渐近公式化简 $S(E, V, N) = k_B \ln\Sigma(E, V, N)$，保留全部 $O(N)$ 项，写出显式公式并验证它满足一次齐次广延性 $S(\lambda E, \lambda V, \lambda N) = \lambda\,S(E, V, N)$；
(b) 若删去全同粒子因子 $1/N!$（记为 $\Sigma_{\text{dist}} = N!\,\Sigma$，$S_{\text{dist}} \equiv k_B \ln\Sigma_{\text{dist}}$），计算两份全同的 $(E, V, N)$ 理想气体合并为 $(2E, 2V, 2N)$ 时的熵变 $\Delta S_{\text{mix}} = S_{\text{dist}}(2E, 2V, 2N) - 2 S_{\text{dist}}(E, V, N)$，解释这为何构成物理矛盾（Gibbs 佯谬）以及 $1/N!$ 如何修复它。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 对 $\Sigma(E, V, N)$ 取自然对数：

$$\ln\Sigma = N\ln V - \ln N! - \ln\Gamma\!\left(\frac{3N}{2} + 1\right) + \frac{3N}{2}\ln\!\left(\frac{2\pi m E}{h^2}\right).$$

当 $N \gg 1$ 时，应用 Stirling 近似 $\ln N! = N\ln N - N + O(\ln N)$ 以及 $\ln\Gamma\!\left(\frac{3N}{2} + 1\right) = \frac{3N}{2}\ln\frac{3N}{2} - \frac{3N}{2} + O(\ln N)$，合并全部 $O(N)$ 项：

$$\begin{aligned}
\ln\Sigma &= N\ln\frac{V}{N} + N + \frac{3N}{2}\ln\!\left(\frac{2\pi m E}{h^2} \cdot \frac{2}{3N}\right) + \frac{3N}{2} + O(\ln N) \\
&= N\left[\ln\!\left(\frac{V}{N}\left(\frac{4\pi m E}{3N h^2}\right)^{3/2}\right) + \frac{5}{2}\right] + O(\ln N).
\end{aligned}$$

乘以 $k_B$ 即得著名的 **Sackur–Tetrode 熵公式**（将在第 7 章进一步讨论）：

$$S(E, V, N) = N k_B \left[\ln\!\left(\frac{V}{N}\left(\frac{4\pi m E}{3N h^2}\right)^{3/2}\right) + \frac{5}{2}\right].$$

检验广延性：将 $(E, V, N) \to (\lambda E, \lambda V, \lambda N)$（$\lambda \gt 0$）代入，对数内部只含强度比值 $V/N$ 与 $E/N$，在标度变换下严格不变，而对数外乘着 $N$，故严格满足 $S(\lambda E, \lambda V, \lambda N) = \lambda\,S(E, V, N)$。顺带一提，对 $E$ 求偏导 $\frac{1}{T} = \left(\frac{\partial S}{\partial E}\right)_{V,N} = \frac{3N k_B}{2E}$ 立得 $E = \frac{3}{2} N k_B T$！

**(b)** 若去掉 $1/N!$，则 $\ln\Sigma_{\text{dist}} = \ln\Sigma + \ln N! = \ln\Sigma + N\ln N - N + O(\ln N)$，于是

$$S_{\text{dist}}(E, V, N) = N k_B \left[\ln\!\left(V\left(\frac{4\pi m E}{3N h^2}\right)^{3/2}\right) + \frac{3}{2}\right].$$

注意对数里变成了裸的 $V$ 而非 $V/N$！计算两份完全相同的 $(E, V, N)$ 气体抽去隔板合并成 $(2E, 2V, 2N)$ 时的熵变（其中 $E/N$ 保持不变，全部消去）：

$$\Delta S_{\text{mix}} = S_{\text{dist}}(2E, 2V, 2N) - 2 S_{\text{dist}}(E, V, N) = k_B \bigl[2N\ln(2V) - 2N\ln V\bigr] = 2N k_B \ln 2 \gt 0.$$

**物理矛盾（Gibbs 佯谬）**：隔板两侧是同种、同温、同压的相同气体，抽掉隔板再插回去是一个完全可逆的平凡操作，宏观状态没有任何变化，熵变必须严格为零！如果得出 $\Delta S_{\text{mix}} = 2N k_B \ln 2 \gt 0$，意味着仅靠反复插拔隔板就能无休止地凭空制造熵，且熵不再是广延态函数。引入量子全同性修正因子 $1/N!$ 后，由于合并前后 $\frac{(2N)!}{(N!)^2} \approx 2^{2N}$，它恰好精确抵消了体积翻倍多算出来的 $2^{2N}$ 倍相空间冗余计数，使 $\Delta S_{\text{mix}} = 0$，恢复了熵的广延性（第 9 章将对 Gibbs 佯谬做更彻底的辨析）。

</details>

## 参考

- Daniel V. Schroeder, *An Introduction to Thermal Physics*, Chapter 2（The Second Law：§2.1 双态系统、§2.2 Einstein 固体、§2.4 大系统极限与 Stirling 近似、§2.5 理想气体相空间与高维球体积；本章内容最流畅的本科入门读本）。
- R. K. Pathria & P. D. Beale, *Statistical Mechanics* (3rd/4th ed.), Chapter 1（§1.4 经典理想气体相空间体积与 Gibbs 佯谬）与 Appendix C（$n$ 维球体积与 Gamma 函数）。
- Mehran Kardar, *Statistical Physics of Particles*, Chapter 2（Probability：矩母函数、中心极限定理与大偏差直觉）与 Chapter 3（Liouville 定理）。
- Joel L. Lebowitz, "Statistical mechanics: A selective review of two central issues", *Rev. Mod. Phys.* **71**, S346 (1999)（大数典型性与微观态计数作为热力学基石的深刻阐释）。
- 仓库上游关联：[理论力学书第 10 章：正则变换与辛几何](../../classical-mechanics/docs/10-canonical-transformations-symplectic.md)（Liouville 定理的辛几何证明）；本书[第 4 章：热力学势与 Maxwell 关系](04-thermodynamic-potentials-maxwell.md)（第一部分收官留下的三个微观问题）。
- 仓库下游关联：本书第 7 章（微正则系综与 Boltzmann 熵）、第 8 章（正则系综与鞍点等价）、第 9 章（经典理想气体与 Gibbs 佯谬）、第 17 章（涨落理论）；以及[凝聚态书第 2 章](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)（Einstein 与 Debye 声子模型）。
