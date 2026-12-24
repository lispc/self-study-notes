# 相互作用经典气体：团簇展开、位力系数与 van der Waals 方程的微观导出

> **路线图位置**：第 4 部分（相互作用与相变入门）· 第 22 章
> **前置知识**：[第 1 章](01-thermal-equilibrium-temperature.md)（van der Waals 方程、临界点与对应态定律）、[第 8 章](08-canonical-ensemble.md)（正则系综与 Helmholtz 自由能）、[第 9 章](09-classical-ideal-gas.md)（经典理想气体、热德布罗意波长 $\lambda_T$ 与 $1/N!$ 计数）、[第 10 章](10-grand-canonical-ensemble.md)（巨正则系综、逸度 $z$ 与巨势）、[第 16 章](16-axiomatic-thermodynamics.md)（自由能凸性与下凸包）
> **学习目标**：掌握经典相互作用流体配分函数的动量–位形分离，理解为何对势能直接微扰会失效；熟练运用 Mayer $f$-函数与巨正则系综严格导出连通团簇展开与位力（virial）展开；实战计算硬球气体与硬核加弱吸引势的第二位力系数 $B_2(T)$ 及 Boyle 温度；从位形积分的低密度展开与平均场近似两条路线微观导出 van der Waals 方程，回兑第 1 章的唯象参数 $a, b$；从化学势相等与自由能凸包严格推导气液共存的 Maxwell 等面积法则。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**经典分子间的短程强排斥使传统的势能微扰论彻底失灵，而 Mayer 用处处有界的 $f_{ij} = e^{-\beta u(r_{ij})} - 1$ 将位形积分重排为短程团簇图：在巨正则系综中取对数自动消去全部非连通图，再反演密度便得仅含单连通不可约图的位力展开——它在低密度与平均场近似下既从第一性原理回兑了 van der Waals 方程中的排斥体积 $b = 4v_0$ 与吸引参数 $a$，又揭示出均匀平均场在低温产生的力学失稳环必须经由化学势相等（自由能凸包）的 Maxwell 等面积法则截断为气液共存线。**

## 2. 从理想气体到相互作用流体：位形积分与微扰论的失效

第 9 章处理的经典理想气体忽略了一切分子间作用力，因而永远不会液化，也无从解释第 1 章凭唯象直觉写出的 van der Waals 方程。现在考虑体积为 $V$、温度为 $T$ 的容器内有 $N$ 个质量为 $m$ 的全同单原子经典分子，处于非简并经典区（$n\lambda_T^3 \ll 1$），分子间通过各向同性的两体中心对势 $u(r_{ij})$（$r_{ij} \equiv \lvert\mathbf{r}_i - \mathbf{r}_j\rvert$）相互作用。系统的经典哈密顿量为

$$H(\mathbf{r}^N, \mathbf{p}^N) = \sum_{i=1}^{N} \frac{\mathbf{p}_i^2}{2m} + U(\mathbf{r}_1, \dots, \mathbf{r}_N), \qquad U(\mathbf{r}_1, \dots, \mathbf{r}_N) = \sum_{1 \le i \lt j \le N} u(r_{ij}).$$

### 2.1 配分函数的动量–位形分离

由于动能仅依赖动量 $\mathbf{p}^N$、势能仅依赖坐标 $\mathbf{r}^N$，在正则配分函数中 $3N$ 维动量积分与 $3N$ 维坐标积分严格分离：

$$Z_N(T, V) = \frac{1}{N!\,h^{3N}} \left[\int_{\mathbb{R}^{3N}} \prod_{i=1}^{N}\mathrm{d}^3 p_i\,\exp\!\left(-\beta\sum_{i=1}^{N}\frac{\mathbf{p}_i^2}{2m}\right)\right] \left[\int_{V^N} \prod_{i=1}^{N}\mathrm{d}^3 r_i\,\exp\!\left(-\beta \sum_{1 \le i \lt j \le N} u(r_{ij})\right)\right].$$

动量积分与理想气体完全相同，直接给出 $\lambda_T^{-3N}$，其中 $\lambda_T = h/\sqrt{2\pi m k_B T}$ 为第 9 章定义的热德布罗意波长。由此定义核心统计对象——**位形积分**（configuration integral）：

$$\boxed{\;Q_N(V, T) \equiv \int_{V^N} \mathrm{d}^3 r_1 \cdots \mathrm{d}^3 r_N\,\exp\!\left(-\beta \sum_{1 \le i \lt j \le N} u(r_{ij})\right)\;}$$

于是相互作用流体的正则配分函数与 Helmholtz 自由能整齐地拆分为理想气体部分与相互作用剩余（excess）部分：

$$Z_N(T, V) = \frac{1}{N!\,\lambda_T^{3N}} Q_N(V, T) = Z_N^{\mathrm{id}}(T, V)\,\frac{Q_N(V, T)}{V^N},$$

$$F(T, V, N) = F_{\mathrm{id}}(T, V, N) + F_{\mathrm{ex}}(T, V, N), \qquad F_{\mathrm{ex}} = -k_B T \ln\!\left(\frac{Q_N(V, T)}{V^N}\right).$$

这一分离立刻给出一个重要物理事实：**在经典统计力学中，任意仅依赖坐标的分子间相互作用都不会改变单粒子的动量分布**——即使在稠密液体中，分子的速度分布依然严格服从 Maxwell–Boltzmann 分布，平均平动动能恒为 $\frac{3}{2} N k_B T$。一切非理想行为（状态方程偏离 $PV = N k_B T$、液化与相变）全部编码在 $3N$ 维耦合积分 $Q_N(V, T)$ 之中。

### 2.2 为何不能对 $\beta u(r)$ 直接展开？

面对耦合的 $Q_N(V, T)$，最朴素的想法是把 Boltzmann 因子按势能展开：$e^{-\beta u(r)} = 1 - \beta u(r) + \frac{1}{2}\beta^2 u(r)^2 - \cdots$。这一做法在真实分子流体中**彻底失败**：两个中性分子靠近到电子云交叠距离（$r \lesssim d$）时，Pauli 不相容原理产生极其陡峭的短程排斥壁，例如硬球势在 $r \lt d$ 时 $u(r) = +\infty$，或 Lennard–Jones 势 $u(r) = 4\epsilon[(\sigma/r)^{12} - (\sigma/r)^6]$ 在 $r \to 0$ 时以 $r^{-12}$ 发散。因此在任意温度下都存在 $\beta u(r) \gg 1$ 的核心区，积分 $\int u(r)\,\mathrm{d}^3 r$ 紫外发散，逐阶微扰根本无从谈起。

物理根源很清楚：相互作用弱的并非"势能本身"，而是**分子的数密度 $n = N/V$**——稀薄气体中分子绝大多数时间相距甚远，两体碰撞虽激烈却稀少，三体同时相遇则更罕见。我们需要一种以**密度**（而非势能强度）为展开小参量、同时能安全吞下无限高硬核排斥壁的数学工具。

## 3. Mayer $f$-函数、团簇展开与位力展开

### 3.1 Mayer $f$-函数：处处有界的短程基元

1937 年 Joseph Mayer 引入了统计力学史上最巧妙的变量代换之一——定义 **Mayer $f$-函数**：

$$\boxed{\;f_{ij} \equiv f(r_{ij}) \equiv e^{-\beta u(r_{ij})} - 1\;}$$

与发散的 $u(r)$ 截然不同，$f(r)$ 兼具三条极佳的解析性质：

1. **处处有界**：在短程强排斥核内（$u(r) \to +\infty$），$e^{-\beta u} \to 0$，故 $f(r) \to -1$，绝不发散；
2. **短程衰减**：在远距离处（$r \to \infty$），$u(r) \to 0$，故 $f(r) \simeq -\beta u(r) \to 0$。只要势能衰减快于 $r^{-3}$（例如中性分子的 van der Waals 弥散吸引 $u(r) \propto -r^{-6}$），三维积分 $\int f(r)\,\mathrm{d}^3 r$ 绝对收敛；
3. **符号清晰**：排斥区（$u \gt 0$）满足 $-1 \le f \lt 0$，吸引势阱区（$u \lt 0$）满足 $f \gt 0$。

利用 $e^{-\beta u_{ij}} = 1 + f_{ij}$，位形积分的被积函数展开为对所有粒子对的乘积：

$$Q_N(V, T) = \int_{V^N} \prod_{i=1}^{N}\mathrm{d}^3 r_i \prod_{1 \le i \lt j \le N} (1 + f_{ij}) = \int_{V^N} \prod_{i=1}^{N}\mathrm{d}^3 r_i \left(1 + \sum_{i \lt j} f_{ij} + \sum f_{ij} f_{kl} + \cdots\right).$$

展开式中的每一项唯一对应一个具有 $N$ 个带标号顶点 $\{1, \dots, N\}$ 的无向图（称为 **Mayer 图**）：若因子 $f_{ij}$ 出现，就在顶点 $i$ 与 $j$ 之间连一条边。由于 $f_{ij}$ 短程，每连一条边就把两个粒子的相对坐标约束在作用力程以内，从而使该连通块的空间积分少一个宏观因子 $V$。

### 3.2 巨正则系综与连通团簇定理

直接对固定 $N$ 的 $Q_N$ 取对数并作大 $N$ 展开极其繁琐；借道[第 10 章](10-grand-canonical-ensemble.md)的巨正则系综，所有组合困难瞬间瓦解。引入具有数密度量纲的**有效逸度**（activity）

$$\zeta \equiv \frac{z}{\lambda_T^3} = \frac{e^{\beta\mu}}{\lambda_T^3},$$

则巨配分函数写为位形积分的指数型生成函数（约定 $Q_0 = 1$）：

$$\mathcal{Z}(T, V, \mu) = \sum_{N=0}^{\infty} z^N Z_N(T, V) = \sum_{N=0}^{\infty} \frac{\zeta^N}{N!} Q_N(V, T).$$

先显式算到 $\zeta^3$ 阶，亲眼见证神奇的抵消。记两体积分 $I_1 \equiv \int f(r)\,\mathrm{d}^3 r$ 以及三体闭合三角积分

$$\Delta_3 \equiv \iint f(\mathbf{r})\,f(\mathbf{r}')\,f(\mathbf{r}' - \mathbf{r})\,\mathrm{d}^3 r\,\mathrm{d}^3 r'.$$

在热力学极限下忽略器壁边界效应（平移不变性使每个连通图贡献一个整体因子 $V$），前三项位形积分分别为：

- $N = 1$：无边，$Q_1 = V$。
- $N = 2$：含 0 条边与 1 条边 $f_{12}$，$Q_2 = V^2 + V I_1$。
- $N = 3$：8 个标号图按边数分类——0 条边（1 个，贡献 $V^3$）；1 条边（3 个，如 $f_{12}$，顶点 3 自由，各贡献 $V^2 I_1$）；2 条边（3 个连通链，如 $f_{12} f_{23}$，各贡献 $V I_1^2$）；3 条边（1 个三角形 $f_{12} f_{23} f_{31}$，贡献 $V\Delta_3$）。合计

$$Q_3 = V^3 + 3 V^2 I_1 + 3 V I_1^2 + V \Delta_3.$$

利用 $\ln(1 + x) = x - \frac{1}{2}x^2 + \frac{1}{3}x^3 - \cdots$ 对 $\mathcal{Z} = 1 + \zeta Q_1 + \frac{\zeta^2}{2}Q_2 + \frac{\zeta^3}{6}Q_3 + \cdots$ 取对数：

$$\ln\mathcal{Z} = \zeta Q_1 + \frac{\zeta^2}{2}\left(Q_2 - Q_1^2\right) + \frac{\zeta^3}{6}\left(Q_3 - 3 Q_1 Q_2 + 2 Q_1^3\right) + \mathcal{O}(\zeta^4).$$

代入 $Q_1, Q_2, Q_3$：$\zeta^2$ 项中 $V^2 - V^2 = 0$；$\zeta^3$ 项中 $(1 - 3 + 2)V^3 = 0$ 且 $(3 - 3)V^2 I_1 = 0$！所有与 $V^2, V^3$ 成正比的非连通图精准归零，只剩下严格广延（$\propto V$）的**连通图**：

$$\frac{\ln\mathcal{Z}}{V} = \zeta + \left(\frac{1}{2} I_1\right)\zeta^2 + \left(\frac{1}{2} I_1^2 + \frac{1}{6}\Delta_3\right)\zeta^3 + \mathcal{O}(\zeta^4).$$

这一抵消对任意阶 $\ell$ 均严格成立，称为**连通团簇定理**（linked-cluster theorem，亦称 Ursell–Mayer 展开）。严格证明如下：任意 $N$ 顶点 Mayer 图均可唯一分解为若干互不相连的**连通团簇**（connected cluster）；设该图包含 $m_\ell$ 个 $\ell$-粒子连通团簇（$\ell = 1, 2, \dots$），则必满足约束 $\sum_{\ell=1}^{\infty} \ell m_\ell = N$。定义**$\ell$-阶团簇积分**（cluster integral）：

$$b_\ell(V, T) \equiv \frac{1}{\ell!\,V} \int_{V^\ell} \left(\sum_{G_c \in \mathcal{C}_\ell} \prod_{(i,j)\in G_c} f_{ij}\right) \mathrm{d}^3 r_1 \cdots \mathrm{d}^3 r_\ell,$$

其中 $\mathcal{C}_\ell$ 是 $\ell$ 个带标号顶点上全体连通图的集合（易见 $b_1 = 1$，$b_2 = \frac{1}{2}I_1$，$b_3 = \frac{1}{2}I_1^2 + \frac{1}{6}\Delta_3$）。将 $N$ 个带标号粒子划分成 $\{m_\ell\}$ 组（每类含 $m_\ell$ 个无序的 $\ell$-元子集）的方案数为 $N! / \prod_{\ell=1}^{\infty}\left[(\ell!)^{m_\ell} m_\ell!\right]$；对不同连通块各自独立积分后，每块贡献 $\ell!\,V b_\ell$，恰好消去分母中的 $(\ell!)^{m_\ell}$，于是

$$Q_N(V, T) = N! \sum_{\{m_\ell\}\;:\;\sum \ell m_\ell = N} \prod_{\ell=1}^{\infty} \frac{\left(V b_\ell\right)^{m_\ell}}{m_\ell!}.$$

代回巨配分函数 $\mathcal{Z} = \sum_{N=0}^{\infty} \frac{\zeta^N}{N!} Q_N$，因子 $N!$ 消去，且对 $N$ 求和彻底**解除了约束 $\sum \ell m_\ell = N$**（与[第 12 章](12-quantum-statistics.md)量子统计中巨正则系综解除总粒子数约束如出一辙！），将多重和拆成无穷个独立的指数级数之积：

$$\mathcal{Z}(T, V, \mu) = \sum_{m_1=0}^{\infty}\sum_{m_2=0}^{\infty}\cdots \prod_{\ell=1}^{\infty} \frac{\left(V b_\ell \zeta^\ell\right)^{m_\ell}}{m_\ell!} = \prod_{\ell=1}^{\infty} \exp\!\left(V b_\ell \zeta^\ell\right) = \exp\!\left(V \sum_{\ell=1}^{\infty} b_\ell(V, T)\,\zeta^\ell\right).$$

取对数并取热力学极限 $V \to \infty$（记 $b_\ell(T) \equiv \lim_{V\to\infty} b_\ell(V, T)$），结合[第 10 章](10-grand-canonical-ensemble.md)的桥接公式 $\ln\mathcal{Z} = PV/(k_B T)$ 与 $\langle N\rangle = \zeta (\partial \ln\mathcal{Z}/\partial \zeta)_{T,V}$，立得 **Mayer 团簇展开**：

$$\boxed{\;\frac{P}{k_B T} = \sum_{\ell=1}^{\infty} b_\ell(T)\,\zeta^\ell, \qquad n = \frac{\langle N\rangle}{V} = \sum_{\ell=1}^{\infty} \ell\,b_\ell(T)\,\zeta^\ell\;}$$

### 3.3 级数反演与位力（Virial）展开

团簇展开以有效逸度 $\zeta$ 为参数给出状态方程，而实验和热力学更需要压强 $P$ 直接作为数密度 $n$ 的幂级数——即 Kamerlingh Onnes 早在 1901 年唯象提出的**位力展开**（virial expansion）：

$$\boxed{\;\frac{P}{k_B T} = n + B_2(T)\,n^2 + B_3(T)\,n^3 + \cdots = \sum_{k=1}^{\infty} B_k(T)\,n^k \qquad (B_1 \equiv 1)\;}$$

其中 $B_k(T)$ 称为**第 $k$ 位力系数**（virial coefficient），量纲为 $V^{k-1}$。为将 $\zeta$ 消去，设反演级数为 $\zeta = n + c_2 n^2 + c_3 n^3 + \mathcal{O}(n^4)$，代入密度方程 $n = \zeta + 2b_2 \zeta^2 + 3b_3 \zeta^3 + \cdots$：

$$n = n + (c_2 + 2b_2)n^2 + (c_3 + 4b_2 c_2 + 3b_3)n^3 + \mathcal{O}(n^4).$$

逐阶令 $n^2, n^3$ 系数为零，解得 $c_2 = -2b_2$ 与 $c_3 = 8b_2^2 - 3b_3$。将其代回压强级数 $\frac{P}{k_B T} = \zeta + b_2 \zeta^2 + b_3 \zeta^3 + \cdots$：

$$\frac{P}{k_B T} = \left[n - 2b_2 n^2 + (8b_2^2 - 3b_3)n^3\right] + b_2\left(n^2 - 4b_2 n^3\right) + b_3 n^3 + \mathcal{O}(n^4) = n - b_2 n^2 + \left(4b_2^2 - 2b_3\right)n^3 + \mathcal{O}(n^4).$$

由此直接读出前两个非平凡位力系数：

$$\boxed{\;B_2(T) = -b_2(T) = -\frac{1}{2}\int \left(e^{-\beta u(r)} - 1\right)\mathrm{d}^3 r\;}$$

$$\boxed{\;B_3(T) = 4b_2^2 - 2b_3 = -\frac{1}{3}\iint f(\mathbf{r})\,f(\mathbf{r}')\,f(\mathbf{r}' - \mathbf{r})\,\mathrm{d}^3 r\,\mathrm{d}^3 r'\;}$$

**深层图论结构（通向 QFT 的暗线）**：留意 $B_3$ 中发生的第二次奇迹抵消！在 $b_3 = 2b_2^2 + \frac{1}{6}\Delta_3$ 中，代表"三粒子开链"（含一个割点 / articulation point，移除中间粒子图即断开）的项 $2b_2^2$ 在组合 $4b_2^2 - 2b_3$ 中被**精准消去**，只剩下双连通（不可约 / 星形）的闭合三角形 $\Delta_3$。一般地，Mayer 证明第 $k$ 位力系数 $B_k(T)$ 仅由所有**双连通（1-粒子不可约）**的 $k$-顶点图贡献。从团簇展开（$\ln\mathcal{Z}$ 仅含连通图）到密度展开（$F$ 与 $P(n)$ 仅含不可约星图）的变量替换 $\mu \leftrightarrow n$，正是量子场论中从连通生成泛函 $W[J] = \ln Z[J]$ 经 Legendre 变换到 1PI 有效作用量 $\Gamma[\phi]$ 的经典统计原型！

## 4. 第二位力系数 $B_2(T)$ 的实战计算

对球对称两体势 $u(r)$，在球坐标中积去立体角 $4\pi$，第二位力系数化为简单的一维积分：

$$B_2(T) = -2\pi \int_0^{\infty} \left(e^{-\beta u(r)} - 1\right) r^2\,\mathrm{d}r.$$

直观上，排斥区（$f \lt 0$）对 $B_2$ 给出**正贡献**（提高压强），吸引区（$f \gt 0$）对 $B_2$ 给出**负贡献**（拉低压强）。下面计算两个最经典的模型。

### 4.1 硬球气体：排斥体积为何是单球体积的 4 倍？

最简单的排斥相互作用模型是直径为 $d$ 的刚性**硬球气体**（hard-sphere gas）：

$$u(r) = \begin{cases} +\infty, & r \lt d, \\ 0, & r \ge d \end{cases} \quad \Longrightarrow \quad f(r) = \begin{cases} -1, & r \lt d, \\ 0, & r \ge d. \end{cases}$$

直接积分即得

$$\boxed{\;B_2^{\mathrm{hs}} = -2\pi \int_0^{d} (-1)\,r^2\,\mathrm{d}r = \frac{2\pi}{3} d^3 = 4 v_0, \qquad v_0 \equiv \frac{4\pi}{3}\left(\frac{d}{2}\right)^3 = \frac{\pi}{6} d^3\;}$$

其中 $v_0$ 是一个硬球自身的几何体积。为什么每个分子的**排斥体积**（excluded volume）$b \equiv B_2^{\mathrm{hs}} = 4v_0$ 恰好是自身体积的 **4 倍**而非 1 倍或 8 倍？几何原因一目了然：当两个直径为 $d$ 的球刚性接触时，它们的球心距离不能小于 $d$，因此粒子 1 的球心禁止粒子 2 的球心进入半径为 $d$ 的球形禁区，禁区体积为 $\frac{4\pi}{3} d^3 = 8 v_0$；但这一禁区由一对分子共享，平摊到每个分子身上须除以 2（避免重复计数），于是单粒子有效排斥体积恰好为 $\frac{1}{2} \times 8v_0 = 4v_0$。

顺带指出一个深刻的热力学推论：硬球气体的 $B_2^{\mathrm{hs}}$ 与温度无关，且位形积分 $Q_N(V)$ 仅依赖于几何空间约束而不含 $\beta$，因此其内能与理想气体毫无二致（$U = \frac{3}{2} N k_B T$）。硬球气体高于理想气体的额外压强 $\Delta P = k_B T B_2^{\mathrm{hs}} n^2 + \cdots$ 并非来自排斥势能，而是纯粹的**熵力**——压缩体积会削减硬球可排列的位形熵。

### 4.2 硬核 + 弱长程吸引与 Boyle 温度

真实的非极性分子同时具有短程硬核排斥与长程吸引尾。以最便于解析处理的 **Sutherland 势**为例：

$$u(r) = \begin{cases} +\infty, & r \lt d, \\ -u_0 \left(\dfrac{d}{r}\right)^6, & r \ge d \qquad (u_0 \gt 0), \end{cases}$$

其中 $-r^{-6}$ 正是量子力学二阶微扰给出的两中性原子瞬时偶极 van der Waals 吸引势。将 $B_2(T)$ 积分在 $r = d$ 处一分为二：

$$B_2(T) = -2\pi \int_0^{d} (-1)\,r^2\,\mathrm{d}r - 2\pi \int_d^{\infty} \left(e^{-\beta u(r)} - 1\right) r^2\,\mathrm{d}r.$$

第一项仍给出硬核排斥体积 $b = \frac{2\pi}{3} d^3 = 4v_0$。在**高温 / 弱吸引区**（$k_B T \gg u_0$，使得对所有 $r \ge d$ 均有 $\beta\lvert u(r)\rvert \ll 1$），对第二项展开 $e^{-\beta u(r)} - 1 \simeq -\beta u(r) = \lvert u(r)\rvert/(k_B T)$，得到对任意短程吸引尾普遍成立的高温渐近式：

$$\boxed{\;B_2(T) \simeq b - \frac{a}{k_B T}, \qquad b \equiv \frac{2\pi}{3} d^3 = 4v_0, \qquad a \equiv -2\pi \int_d^{\infty} u(r)\,r^2\,\mathrm{d}r = 2\pi \int_d^{\infty} \lvert u(r)\rvert\,r^2\,\mathrm{d}r \gt 0\;}$$

对 Sutherland 势显式积分，立得 $a$ 与微观势阱深度 $u_0$ 的精确关系：

$$a = 2\pi u_0 d^6 \int_d^{\infty} r^{-4}\,\mathrm{d}r = \frac{2\pi}{3} u_0 d^3 = b u_0.$$

由此自然引出刻画真实气体偏离理想性的特征温度——**Boyle 温度**（Boyle temperature）$T_B$，定义为使第二位力系数恰好为零的温度 $B_2(T_B) = 0$：

$$B_2(T_B) = b - \frac{a}{k_B T_B} = 0 \implies \boxed{\;k_B T_B = \frac{a}{b}\;}$$

对 Sutherland 势有 $k_B T_B \simeq u_0$；若换用更真实的光滑 Lennard–Jones 势 $u(r) = 4\epsilon\left[(\sigma/r)^{12} - (\sigma/r)^6\right]$，数值积分给出 $k_B T_B \approx 3.42\,\epsilon$。$T_B$ 将气体行为清晰地分为两区：

- **$T \gt T_B$**：$B_2(T) \gt 0$，热动能压倒吸引势阱，短程硬核排斥占主导，压强高于理想气体（$P \gt n k_B T$）；
- **$T = T_B$**：$B_2(T_B) = 0$，两体排斥与吸引在 $n^2$ 阶精确抵消，状态方程化为 $P/(k_B T) = n + B_3 n^3 + \cdots$，气体在相当宽的压强范围内表现出惊人的"类理想"行为（历史上 Boyle 在室温附近测空气得以发现 $PV = \text{const}$，正因空气的 Boyle 温度约 $347\,\mathrm{K}$ 恰好贴近室温！）；
- **$T \lt T_B$**：$B_2(T) \lt 0$，长程吸引占主导，分子互相拉扯使压强低于理想气体（$P \lt n k_B T$），继续降温便为气液相变埋下伏笔。

| 对势模型 $u(r)$ | 短程区与吸引区特征 | 第二位力系数 $B_2(T)$（高温形式） | Boyle 温度 $k_B T_B$ |
| :--- | :--- | :--- | :--- |
| 硬球势 | $r \lt d$ 时 $+\infty$；无吸引 | $b = \frac{2\pi}{3} d^3 = 4v_0$（与 $T$ 无关） | 不存在（恒 $B_2 \gt 0$） |
| Sutherland 势 | $r \lt d$ 硬核；$r \ge d$ 时 $-u_0(d/r)^6$ | $b - \frac{b u_0}{k_B T}$ | $\simeq u_0$（精确值略高） |
| Lennard–Jones 势 | $4\epsilon[(\sigma/r)^{12} - (\sigma/r)^6]$ | 高温下随 $T$ 缓变，$B_2 \propto \sigma^3$ | $\approx 3.42\,\epsilon$（数值精确） |

## 5. van der Waals 状态方程的微观导出

现在我们用微观统计力学正式回兑[第 1 章](01-thermal-equilibrium-temperature.md)留下的账：导出 van der Waals 状态方程并赋予唯象常数 $a, b$ 精确的微观含义。

### 5.1 路线一：低密度位力展开直接匹配

将高温近似 $B_2(T) = b - a/(k_B T)$ 代入截断到二阶的位力展开 $\frac{P}{k_B T} = n + B_2(T) n^2 + \mathcal{O}(n^3)$：

$$P = n k_B T \left[1 + \left(b - \frac{a}{k_B T}\right)n + \mathcal{O}(n^2)\right] = n k_B T (1 + b n) - a n^2 + \mathcal{O}(n^3).$$

在低密度条件 $b n \ll 1$ 下，有 $1 + b n = \frac{1}{1 - b n} + \mathcal{O}((bn)^2)$，于是上式在 $\mathcal{O}(n^2)$ 精度下等价于

$$P + a n^2 = \frac{n k_B T}{1 - b n} \iff \boxed{\;\left(P + a n^2\right)(1 - b n) = n k_B T\;}$$

写回总体积 $V$ 与总粒子数 $N$（$n = N/V$），即得[第 1 章](01-thermal-equilibrium-temperature.md)的经典形式 $\left(P + a N^2/V^2\right)(V - Nb) = N k_B T$。然而这条路线留有一个疑问：在 $\mathcal{O}(n^2)$ 精度下 $1 + bn$ 与 $(1 - bn)^{-1}$ 本无差别，为何偏偏选择 $(1 - bn)^{-1}$ 才能一直外推到高密度液相并预言气液临界点？下面从位形积分直接做平均场近似，答案立刻水落石出。

### 5.2 路线二：位形积分的平均场近似

仍然采用"硬核（$r \lt d$）+ 弱长程吸引尾（$r \ge d$）"对势，把位形积分 $Q_N(V, T)$ 拆成几何排斥与平均吸引两步估算：

1. **硬核排斥体积估算**：将 $N$ 个直径为 $d$ 的硬球依次放入容器 $V$。第 1 个球心可占据体积 $V$；第 2 个球心被排除在第 1 个球心周围体积为 $\frac{4\pi}{3}d^3 = 8v_0 = 2b$ 的球之外，可用体积为 $V - 2b$；若忽略多个排斥球彼此交叠的高阶修正，放入第 $k$ 个球时（已有 $k - 1$ 个球在容器内）可用体积约为 $V - 2(k - 1)b$。由此硬核位形积分近似为

$$\ln Q_N^{\mathrm{hc}} \approx \sum_{k=0}^{N-1} \ln(V - 2kb) = N\ln V + \sum_{k=0}^{N-1} \ln\!\left(1 - \frac{2kb}{V}\right).$$

展开对数至首阶并利用 $\sum_{k=0}^{N-1} k = \frac{1}{2}N(N-1) \approx \frac{1}{2}N^2$，得

$$\ln Q_N^{\mathrm{hc}} \approx N\ln V - \frac{b N^2}{V} \approx N\ln(V - Nb) \implies Q_N^{\mathrm{hc}}(V) \approx (V - Nb)^N.$$

这一形式不仅自动再现精确的 $B_2^{\mathrm{hc}} = b$，而且在物理上强制施加了密堆上限 $V \gt Nb$（防止系统在吸引下无限坍缩到零体积）。

2. **吸引尾的平均场近似**：在所有不发生硬核重叠的允许位形中，忽略局部密度关联，假设任一选定分子周围 $r \ge d$ 处的其余分子近似呈均匀分布，局域数密度恒为平均密度 $n = N/V$。则该分子感受到的平均吸引势能为

$$\bar{\phi} = \int_{r \ge d} u(r)\,n\,\mathrm{d}^3 r = 4\pi n \int_d^{\infty} u(r)\,r^2\,\mathrm{d}r = -2a n.$$

对全部 $N$ 个分子求和并乘以 $\frac{1}{2}$ 避免每对分子重复计数，得到总吸引势能的**平均场估计**：

$$U_{\mathrm{att}} \approx \frac{1}{2} N \bar{\phi} = -a \frac{N^2}{V}.$$

因为 $U_{\mathrm{att}}$ 在平均场近似下不再依赖具体位形坐标，因子 $e^{-\beta U_{\mathrm{att}}}$ 直接提出积分号外，得到 van der Waals 位形积分与 Helmholtz 自由能：

$$Q_N^{\mathrm{vdW}}(V, T) = (V - Nb)^N \exp\!\left(\frac{\beta a N^2}{V}\right),$$

$$\boxed{\;F_{\mathrm{vdW}}(T, V, N) = -N k_B T \left[\ln\!\left(\frac{V - Nb}{N\lambda_T^3}\right) + 1\right] - \frac{a N^2}{V}\;}$$

立即求偏导，一次收获 van der Waals 流体的全部热力学函数（令单粒子体积 $v \equiv V/N = 1/n$）：

- **状态方程**：$P_{\mathrm{vdW}} = -\left(\dfrac{\partial F_{\mathrm{vdW}}}{\partial V}\right)_{T,N} = \dfrac{N k_B T}{V - Nb} - \dfrac{a N^2}{V^2} = \dfrac{k_B T}{v - b} - \dfrac{a}{v^2}$；
- **内能与热容**：$U_{\mathrm{vdW}} = -\left(\dfrac{\partial \ln Z_N}{\partial \beta}\right)_{V,N} = \dfrac{3}{2} N k_B T - \dfrac{a N^2}{V}$，故 $C_V = \dfrac{3}{2} N k_B$ 与体积无关；
- **化学势**：$\mu_{\mathrm{vdW}}(T, v) = \left(\dfrac{\partial F_{\mathrm{vdW}}}{\partial N}\right)_{T,V} = k_B T \ln\!\left(\dfrac{\lambda_T^3}{v - b}\right) + \dfrac{k_B T b}{v - b} - \dfrac{2a}{v}$。

### 5.3 回兑第 1 章的账：平均场成败与 Kac 极限

至此，[第 1 章](01-thermal-equilibrium-temperature.md)悬而未决的微观起源全部水落石出：

- 唯象参数 $b = 4v_0 = \frac{2\pi}{3}d^3$ 定量刻画硬核排斥体积，$a = 2\pi \int_d^\infty \lvert u(r)\rvert r^2\,\mathrm{d}r$ 定量刻画长程吸引势阱的积分强度；
- 结合第 1 章导出的临界温度 $k_B T_c = \frac{8a}{27b}$ 与本章的 Boyle 温度 $k_B T_B = \frac{a}{b}$，立刻得到不含任何物质参数的普适比值 $T_B / T_c = 27/8 = 3.375$（对 Ar、$\mathrm{N}_2$、$\mathrm{CH}_4$ 等简单气体，实验测得 $T_B/T_c \approx 2.7\text{–}3.4$，量级与趋势吻合极佳）；
- 同时我们也看清了为何第 1 章中 van der Waals 临界压缩因子 $Z_c = 3/8 = 0.375$ 系统偏离实验值（$\approx 0.29$）：其一，高密度硬球的排除体积近似高估了高阶排斥（它预言 $B_3^{\mathrm{vdW}} = b^2$，而三维硬球精确解析值为 $B_3^{\mathrm{hs}} = \frac{5}{8} b^2$）；其二，更致命的是均匀平均场忽略了临界点附近的宏观密度涨落与长程关联。

值得一提的是统计力学中一个著名的严格定理——**Kac–Uhlenbeck–Hemmer（1963）极限**：若考虑极弱而极长程的吸引势 $u_{\mathrm{att}}(r) = -\gamma^3 \phi(\gamma r)$（保持总吸引积分 $\int u_{\mathrm{att}}\,\mathrm{d}^3 r = -2a$ 不变），**先取热力学极限 $V \to \infty$，再取力程无限长极限 $\gamma \to 0^+$**，则在一维硬杆体系中 van der Waals 状态方程连同下一节的 Maxwell 等面积法则**在数学上严格成立**！这为平均场理论确立了清晰的极限锚点。

## 6. 气液相变、力学失稳与 Maxwell 等面积构造

### 6.1 均匀平均场为何生出非物理回环？

在[第 1 章](01-thermal-equilibrium-temperature.md)我们已算出 van der Waals 方程的临界点 $v_c = 3b$、$k_B T_c = \frac{8a}{27b}$、$P_c = \frac{a}{27b^2}$。当温度低于临界温度（$T \lt T_c$）时，等温线 $P_{\mathrm{vdW}}(T, v)$ 呈非单调的 S 形回环：在极小点 $v_{s1}$ 与极大点 $v_{s2}$ 之间，斜率满足

$$\left(\frac{\partial P_{\mathrm{vdW}}}{\partial v}\right)_T \gt 0 \iff \kappa_T = -\frac{1}{v}\left(\frac{\partial v}{\partial P}\right)_T \lt 0.$$

这直接违背了[第 16 章](16-axiomatic-thermodynamics.md)的热力学力学稳定性条件 $\kappa_T \ge 0$——压缩容器体积压强反而下降，任何微小密度扰动都会指数级放大，系统根本无法以均匀单相存在。

**失稳环从何而来？** 严格统计力学（van Hove 定理）证明，只要两体势满足稳定性与短程条件，精确配分函数在热力学极限下给出的单粒子自由能 $f(T, v)$ 必然是 $v$ 的凸函数，因而精确等温线必定满足 $(\partial P/\partial v)_T \le 0$，**永远不会出现 van der Waals 回环**。回环的罪魁祸首，正是第 5.2 节中强行假定体系在整个容器 $V$ 内维持**空间均匀密度** $n = N/V$！当温度低到吸引能战胜混合熵时，系统更愿意打破空间均匀性，分裂成高密度的液相与低密度的气相共存；强迫它保持均匀，代价就是抬高自由能并制造出非凸的"驼峰"。

### 6.2 化学势相等、自由能凸包与 Maxwell 等面积法则

当系统被允许自由发生相分离时，真正的热力学平衡态由总自由能极小决定。在固定温度 $T \lt T_c$ 与压强 $P$ 下，平衡态使 Gibbs 自由能 $G(T, P, N) = N\mu(T, P)$ 取极小。沿着 van der Waals 等温线追踪化学势 $\mu_{\mathrm{vdW}}$ 随压强 $P$ 的变化：由 Gibbs–Duhem 关系（固定 $T$），

$$\left(\frac{\partial \mu}{\partial P}\right)_T = v \gt 0, \qquad \left(\frac{\partial^2 \mu}{\partial P^2}\right)_T = \left(\frac{\partial v}{\partial P}\right)_T.$$

在稳定/亚稳分支（$\partial P/\partial v \lt 0$）上 $\mu(P)$ 向下凹；而在力学不稳定段（$\partial P/\partial v \gt 0$）上 $P$ 反向折回且 $\mu(P)$ 向上凸。因此 $(P, \mu)$ 曲线形成一个经典的自交**燕尾环**（swallowtail），液相分支与气相分支在唯一的共存压强 $P = P_{\mathrm{coex}}(T)$ 处相交——交叉点处同时满足两相力学平衡与化学平衡：

$$P_{\mathrm{vdW}}(T, v_l) = P_{\mathrm{vdW}}(T, v_g) = P_{\mathrm{coex}}, \qquad \mu_{\mathrm{vdW}}(T, v_l) = \mu_{\mathrm{vdW}}(T, v_g).$$

高于该交叉点的两支（包括不稳定段及燕尾两翼）化学势均更高，被系统抛弃。现在沿 van der Waals 等温线从液相态 $v_l$ 积分到气相态 $v_g$，利用 $\mathrm{d}\mu = v\,\mathrm{d}P$ 与分部积分：

$$0 = \mu_g - \mu_l = \int_{l}^{g} \mathrm{d}\mu = \int_{l}^{g} v\,\mathrm{d}P_{\mathrm{vdW}} = \Big[P_{\mathrm{vdW}} v\Big]_{v_l}^{v_g} - \int_{v_l}^{v_g} P_{\mathrm{vdW}}(T, v)\,\mathrm{d}v.$$

因端点压强均为 $P_{\mathrm{coex}}$，边界项恰好等于 $P_{\mathrm{coex}}(v_g - v_l)$，移项即得 **Maxwell 等面积法则**（Maxwell equal-area construction）：

$$\boxed{\;\int_{v_l}^{v_g} \left[P_{\mathrm{vdW}}(T, v) - P_{\mathrm{coex}}\right] \mathrm{d}v = 0\;}$$

几何意义极为直观：在 $P\text{–}v$ 图上，用一条水平直线 $P = P_{\mathrm{coex}}$ 截断 van der Waals 的 S 形回环，使得水平线上方与下方围出的两块面积严格相等。

这一结论与[第 16 章](16-axiomatic-thermodynamics.md)的凸分析语言完全等价：单粒子 Helmholtz 自由能 $f_{\mathrm{vdW}}(T, v)$ 在区间 $(v_{s1}, v_{s2})$ 上满足 $\partial^2 f_{\mathrm{vdW}}/\partial v^2 = -(\partial P_{\mathrm{vdW}}/\partial v)_T \lt 0$（局部非凸）。当总比容 $v \in (v_l, v_g)$ 时，系统分裂为液相（粒子份额 $\lambda$，比容 $v_l$）与气相（份额 $1 - \lambda$，比容 $v_g$），满足**杠杆规则**（lever rule）

$$v = \lambda v_l + (1 - \lambda) v_g \implies \lambda = \frac{v_g - v}{v_g - v_l}, \qquad 1 - \lambda = \frac{v - v_l}{v_g - v_l}.$$

两相混合体的总自由能落在这条连接 $(v_l, f(v_l))$ 与 $(v_g, f(v_g))$ 的**双公切线**（即下凸包 $f^{**}(T, v) = \operatorname{conv} f_{\mathrm{vdW}}(T, v)$）上，斜率 $-\partial f/\partial v = P_{\mathrm{coex}}$ 处处恒定，纵截距 $f + P_{\mathrm{coex}}v = \mu$ 在两切点严格相等。由此，$T \lt T_c$ 的等温线被清晰划分为三个物理区域：

1. **稳定单相区**（$v \le v_l$ 稳定液相，$v \ge v_g$ 稳定气相）：自由能位于全局凸包上，力学与热力学均绝对稳定；
2. **亚稳区**（$v_l \lt v \lt v_{s1}$ 过热液体，$v_{s2} \lt v \lt v_g$ 过冷蒸气）：局部满足 $(\partial P/\partial v)_T \lt 0$，可抵抗微小涨落，实验上可短暂制备（如气泡室与云室原理），但需要克服成核势垒方能弛豫到全局稳定的两相共存态；
3. **旋节失稳区**（spinodal region，$v_{s1} \lt v \lt v_{s2}$）：$(\partial P/\partial v)_T \gt 0$，连局域稳定性都丧失，任意微小密度涨落无需势垒即自发放大（旋节分解，spinodal decomposition）。

## 小结

本章打通了从微观两体势 $u(r)$ 到宏观真实气体与气液相变的完整统计链条：

1. **位形积分与 Mayer $f$-函数**：经典相互作用流体配分函数拆分为理想动量部分与位形积分 $Q_N(V, T)$；短程有界的 $f_{ij} = e^{-\beta u(r_{ij})} - 1$ 克服了硬核势能发散，将 $Q_N$ 转化为 Mayer 图之和。
2. **连通团簇与位力展开**：巨正则系综取对数自动消去全部非连通图，得 $\frac{P}{k_B T} = \sum b_\ell \zeta^\ell$；反演密度消去含割点的可约图，得仅含双连通图的位力展开 $\frac{P}{k_B T} = n + B_2(T) n^2 + B_3(T) n^3 + \cdots$，其中 $B_2 = -\frac{1}{2}\int f\,\mathrm{d}^3 r$。
3. **实战与 van der Waals 导出**：硬球给出纯熵排斥 $B_2 = 4v_0$；叠加弱长程吸引得 $B_2(T) = b - a/(k_B T)$ 与 Boyle 温度 $k_B T_B = a/b$。由低密度匹配或位形积分平均场近似，均严格推出 $(P + an^2)(1 - bn) = nk_B T$，回兑第 1 章的 $a, b$。
4. **相共存与 Maxwell 法则**：均匀平均场导致的 $(\partial P/\partial v)_T \gt 0$ 旋节失稳区，被化学势相等 $\mu_l = \mu_g$（即 $F$ 的下凸包公切线）截断为满足等面积法则 $\int_{v_l}^{v_g} [P_{\mathrm{vdW}} - P_{\mathrm{coex}}]\,\mathrm{d}v = 0$ 的水平共存线。

**向下游的接口**：van der Waals 理论虽成功解释了气液相变与临界点的存在，却因平均场近似忽略长程关联而给出错误临界指数与 $Z_c = 3/8$。下一章（第 23 章 Ising 模型）将把相互作用相变抽象为更干净的格点自旋模型，正面检验一维精确解与平均场近似的成败；第 24 章及[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)则用标度假说与重整化群彻底破解临界涨落之谜。此外，本章“连通图 $\ln\mathcal{Z}$ $\to$ 不可约图位力展开”的图论结构，与[QFT 书路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)中的 Feynman 图展开一脉相承。

## 自检问题

**1.** 考虑**方势阱**（square-well）对势模型：当 $r \lt d$ 时 $u(r) = +\infty$；当 $d \le r \lt \lambda d$（$\lambda \gt 1$）时 $u(r) = -\epsilon$（$\epsilon \gt 0$）；当 $r \ge \lambda d$ 时 $u(r) = 0$。
(a) 不做高温展开，严格计算其第二位力系数 $B_2(T)$ 及精确的 Boyle 温度 $T_B^{\mathrm{exact}}$；
(b) 在高温极限 $\beta\epsilon \ll 1$ 下展开 $B_2(T)$，读出等效的 van der Waals 参数 $a, b$ 与线性化 Boyle 温度 $T_B^{\mathrm{vdW}} = a/(k_B b)$，并严格证明恒有 $T_B^{\mathrm{exact}} \gt T_B^{\mathrm{vdW}}$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 分段写出 Mayer $f$-函数：$r \lt d$ 时 $f = -1$；$d \le r \lt \lambda d$ 时 $f = e^{\beta\epsilon} - 1$；$r \ge \lambda d$ 时 $f = 0$。代入 $B_2(T) = -2\pi\int_0^\infty f(r) r^2\,\mathrm{d}r$：

$$B_2(T) = -2\pi\left[\int_0^d (-1)\,r^2\,\mathrm{d}r + \int_d^{\lambda d} \left(e^{\beta\epsilon} - 1\right) r^2\,\mathrm{d}r\right] = \frac{2\pi}{3} d^3 \left[1 - (\lambda^3 - 1)\left(e^{\beta\epsilon} - 1\right)\right].$$

记硬核排斥体积 $b \equiv \frac{2\pi}{3} d^3 = 4v_0$，则 $B_2(T) = b\left[1 - (\lambda^3 - 1)(e^{\beta\epsilon} - 1)\right]$。令 $B_2(T_B^{\mathrm{exact}}) = 0$：

$$e^{\epsilon / (k_B T_B^{\mathrm{exact}})} - 1 = \frac{1}{\lambda^3 - 1} \implies e^{\epsilon / (k_B T_B^{\mathrm{exact}})} = \frac{\lambda^3}{\lambda^3 - 1} \implies k_B T_B^{\mathrm{exact}} = \frac{\epsilon}{\ln\!\left(\dfrac{\lambda^3}{\lambda^3 - 1}\right)}.$$

**(b)** 当 $\beta\epsilon \ll 1$ 时，$e^{\beta\epsilon} - 1 = \beta\epsilon + \mathcal{O}((\beta\epsilon)^2)$，故

$$B_2(T) \simeq b - \frac{b(\lambda^3 - 1)\epsilon}{k_B T} \implies b = \frac{2\pi}{3}d^3, \qquad a = b(\lambda^3 - 1)\epsilon, \qquad k_B T_B^{\mathrm{vdW}} = \frac{a}{b} = (\lambda^3 - 1)\epsilon.$$

令 $x \equiv \frac{1}{\lambda^3 - 1} \gt 0$，由基本不等式 $\ln(1 + x) \lt x$（对一切 $x \gt 0$ 严格成立）立得

$$k_B T_B^{\mathrm{exact}} = \frac{\epsilon}{\ln(1 + x)} \gt \frac{\epsilon}{x} = (\lambda^3 - 1)\epsilon = k_B T_B^{\mathrm{vdW}}.$$

物理原因很直观：因指数函数是凸函数，$e^{\beta\epsilon} - 1 \gt \beta\epsilon$，线性近似低估了吸引势阱的 Boltzmann 权重增强效应，所以真实体系需要更高的温度才能让硬核排斥抵消吸引。

</details>

**2.** 考虑一维长度为 $L$ 的容器中的 $N$ 个刚性硬杆（**Tonks 气体**），每根杆长度为 $d$，两体势为 $u(\lvert x_i - x_j\rvert) = +\infty$（$\lvert x_i - x_j\rvert \lt d$）及 $0$（否则）。
(a) 直接计算位形积分 $Q_N(L)$，导出精确状态方程并展开到 $n^3$ 阶，读出精确的 $B_2$ 与 $B_3$；
(b) 改用本章的图论公式 $B_2 = -\frac{1}{2}\int_{-\infty}^\infty f(x)\,\mathrm{d}x$ 与 $B_3 = -\frac{1}{3}\iint f(x) f(y) f(y - x)\,\mathrm{d}x\,\mathrm{d}y$ 独立计算 $B_2$ 与 $B_3$，验证两者一致，并说明为何排斥体积公式在一维精确而在三维仅是近似。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在一维中，$N$ 根互不重叠的硬杆必然严格排成某种顺序。先固定顺序 $0 \lt x_1 \lt x_2 \lt \cdots \lt x_N \lt L$，硬核与器壁约束（取杆中心范围 $[d/2, L - d/2]$，热力学极限下边界差 $\mathcal{O}(d)$ 可忽略）要求 $x_{k+1} - x_k \ge d$。做坐标平移 $y_k \equiv x_k - (k - 1)d$（雅可比行列式为 1），约束变为自由单纯形 $0 \lt y_1 \lt y_2 \lt \cdots \lt y_N \lt L - Nd$，其体积为 $\frac{(L - Nd)^N}{N!}$。由于有 $N!$ 种粒子标号排列，位形积分精确为

$$Q_N(L) = N! \cdot \frac{(L - Nd)^N}{N!} = (L - Nd)^N.$$

由 $F = -k_B T \ln\frac{Q_N}{N!\,\lambda_T^N}$ 求压强（令一维数密度 $n = N/L$）：

$$P = k_B T \frac{\partial \ln Q_N}{\partial L} = \frac{N k_B T}{L - Nd} = \frac{n k_B T}{1 - nd} \implies \frac{P}{k_B T} = n + d\,n^2 + d^2 n^3 + \cdots$$

由此得精确值 $B_2 = d$，$B_3 = d^2$（一般地 $B_k = d^{k-1}$）。

**(b)** 一维硬杆的 Mayer 函数为 $f(x) = -1$（$\lvert x\rvert \lt d$），其余为 $0$。代入位力公式：

$$B_2 = -\frac{1}{2}\int_{-d}^{d} (-1)\,\mathrm{d}x = d.$$

$$B_3 = -\frac{1}{3}\int_{-d}^{d}\mathrm{d}x \int_{-d}^{d}\mathrm{d}y\,(-1)^3\,\mathbf{1}_{\lvert y - x\rvert \lt d} = \frac{1}{3}\,\operatorname{Area}\!\left\{(x, y) \in [-d, d]^2 : \lvert y - x\rvert \lt d\right\}.$$

正方形 $[-d, d]^2$ 的总面积为 $4d^2$；不满足 $\lvert y - x\rvert \lt d$ 的区域是左上角（$y - x \ge d$，顶点 $(-d, d), (0, d), (-d, 0)$）与右下角（$x - y \ge d$，顶点 $(d, -d), (d, 0), (0, -d)$）两个直角边长为 $d$ 的等腰直角三角形，总切除面积为 $2 \times \frac{1}{2}d^2 = d^2$。因此剩余面积为 $3d^2$，立得

$$B_3 = \frac{1}{3}(3d^2) = d^2,$$

与精确位形积分完全一致！一维中刚性杆无法互相绕过，自由空隙可以无损相加，故 $(L - Nd)^N$ 精确无误；而在三维空间中，球形排斥壳之间存在复杂的几何重叠，无法简单线性扣除，因此三维硬球的精确第三位力系数 $B_3^{\mathrm{hs}} = \frac{5}{8}b^2$ 小于简单排斥体积预言的 $b^2$。

</details>

**3.** 在低密度区保留到第二位力系数 $B_2(T)$：
(a) 从状态方程 $\frac{P}{k_B T} = n + B_2(T)n^2 + \mathcal{O}(n^3)$ 出发，积分导出 Helmholtz 自由能 $F(T, V, N)$、内能 $U(T, V, N)$ 与定容热容 $C_V$ 到 $\mathcal{O}(n)$ 阶的修正公式；
(b) 推导稀薄真实气体的 **Joule–Thomson 系数** $\mu_{\mathrm{JT}} \equiv (\partial T/\partial P)_H = \frac{1}{c_P}\left[T(\partial v/\partial T)_P - v\right]$ 与 $B_2(T)$ 的关系，并对 van der Waals 形式 $B_2(T) = b - a/(k_B T)$ 求出零压**转化温度**（inversion temperature）$T_{\mathrm{inv}}$ 与 $T_B$、$T_c$ 的精确比值。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 利用 $(\partial F_{\mathrm{ex}}/\partial V)_{T,N} = -(P - P_{\mathrm{id}}) = -k_B T B_2(T)\frac{N^2}{V^2} + \mathcal{O}(V^{-3})$，并以无限稀薄极限 $V \to \infty$ 时 $F_{\mathrm{ex}} \to 0$ 为边界条件积分：

$$F_{\mathrm{ex}}(T, V, N) = -\int_{\infty}^{V} \left(-k_B T B_2(T)\frac{N^2}{V'^2}\right)\mathrm{d}V' = N k_B T\,n\,B_2(T) + \mathcal{O}(n^2).$$

由 Gibbs–Helmholtz 关系 $U = \partial(\beta F)/\partial\beta$（注意 $\partial/\partial\beta = -k_B T^2 \partial/\partial T$），得

$$U = U_{\mathrm{id}} + \frac{\partial}{\partial\beta}\left[N n B_2(T)\right] = \frac{3}{2} N k_B T - N k_B T^2\,n\,\frac{\mathrm{d}B_2}{\mathrm{d}T} + \mathcal{O}(n^2),$$

$$C_V = \left(\frac{\partial U}{\partial T}\right)_{V,N} = \frac{3}{2} N k_B - N k_B n \left(2T\frac{\mathrm{d}B_2}{\mathrm{d}T} + T^2\frac{\mathrm{d}^2 B_2}{\mathrm{d}T^2}\right) + \mathcal{O}(n^2).$$

检验特例：硬球气体 $\mathrm{d}B_2/\mathrm{d}T = 0 \implies U = \frac{3}{2}N k_B T$；van der Waals 形式 $B_2 = b - a/(k_B T)$ 有 $\mathrm{d}B_2/\mathrm{d}T = a/(k_B T^2)$，代入得 $U = \frac{3}{2}N k_B T - a N n = \frac{3}{2}N k_B T - aN^2/V$，且 $2T B_2' + T^2 B_2'' = \frac{2a}{k_B T} - \frac{2a}{k_B T} = 0$，故 $C_V = \frac{3}{2}N k_B$ 与体积无关！

**(b)** 将 $P v = k_B T (1 + B_2(T)/v + \cdots)$ 用 $1/v = P/(k_B T) + \mathcal{O}(P^2)$ 改写为压强展开：

$$v(T, P) = \frac{k_B T}{P} + B_2(T) + \mathcal{O}(P).$$

固定 $P$ 对 $T$ 求导：$(\partial v/\partial T)_P = \frac{k_B}{P} + B_2'(T) + \mathcal{O}(P)$，于是 $P \to 0$ 极限下

$$\mu_{\mathrm{JT}} = \frac{1}{c_P}\left[T\left(\frac{\partial v}{\partial T}\right)_P - v\right] = \frac{1}{c_P}\left[T\frac{\mathrm{d}B_2}{\mathrm{d}T} - B_2(T)\right].$$

转化温度由 $\mu_{\mathrm{JT}} = 0$ 决定，即 $T_{\mathrm{inv}} B_2'(T_{\mathrm{inv}}) = B_2(T_{\mathrm{inv}})$。代入 $B_2(T) = b - a/(k_B T)$：

$$\frac{a}{k_B T_{\mathrm{inv}}} = b - \frac{a}{k_B T_{\mathrm{inv}}} \implies k_B T_{\mathrm{inv}} = \frac{2a}{b}.$$

结合 $k_B T_B = a/b$ 与 $k_B T_c = \frac{8a}{27b}$，立刻得到精确比值

$$T_{\mathrm{inv}} = 2 T_B = \frac{27}{4} T_c = 6.75\,T_c.$$

只有当气体初始温度低于 $T_{\mathrm{inv}}$ 时，$\mu_{\mathrm{JT}} \gt 0$，绝热节流膨胀才能实现制冷（氦气 $T_c \approx 5.2\,\mathrm{K}$，故 $T_{\mathrm{inv}}$ 仅约 $40\,\mathrm{K}$，室温下节流反而升温，液化前必须先用液氮/液氢预冷）。

</details>

**4.** 考虑三维经典气体中渐近服从幂律衰减的两体对势 $u(r) = \pm C / r^s$（$r \gt r_0$，$s \gt 0$）。
(a) 分析 $B_2(T)$ 积分在 $r \to \infty$ 处的收敛条件，确定使标准位力展开成立的临界指数 $s_c$；
(b) 对电中性的双组分经典库仑等离子体（$s = 1$，$u_{\alpha\beta}(r) = q_\alpha q_\beta / r$），说明为何电中性虽能消去 $f_{\alpha\beta}(r)$ 的一阶项 $-\beta u_{\alpha\beta}$，却仍然无法挽救二阶项的红外发散，从而解释为何等离子体状态方程不能按整数次幂 $n^k$ 展开。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在大距离处 $\beta\lvert u(r)\rvert \ll 1$，将 Mayer 函数展开为

$$f(r) = e^{-\beta u(r)} - 1 = -\beta u(r) + \frac{1}{2}\beta^2 u(r)^2 - \mathcal{O}\!\left(u(r)^3\right).$$

于是 $B_2(T)$ 的远区积分渐近行为由首项主导：

$$B_2^{\mathrm{far}}(T) \sim 2\pi\beta \int_{r_0}^{\infty} u(r)\,r^2\,\mathrm{d}r \propto \int_{r_0}^{\infty} r^{2 - s}\,\mathrm{d}r.$$

该广义积分收敛的充要条件是 $2 - s \lt -1$，即

$$s \gt s_c = 3.$$

中性原子间的 van der Waals 吸引满足 $s = 6 \gt 3$，积分绝对收敛；而静电力 $s = 1 \lt 3$ 与未屏蔽偶极–偶极作用 $s = 3$ 均在红外（$r \to \infty$）发散。

**(b)** 在整体电中性的双组分对称等离子体（密度 $n_+ = n_- = n/2$，电荷 $\pm q$）中，按组分加权平均的线性项确实因电中性而抵消：

$$\sum_{\alpha,\beta \in \{+,-\}} \frac{n_\alpha n_\beta}{n^2} u_{\alpha\beta}(r) \propto q^2 + q^2 - 2q^2 = 0.$$

但展开式的下一项 $\frac{1}{2}\beta^2 u_{\alpha\beta}(r)^2 = \frac{1}{2}\beta^2 q^4 / r^2$ **对所有电荷对恒为正**，绝不因电中性抵消！其三维积分表现为

$$\int_{r_0}^{\infty} \frac{1}{r^2} \cdot r^2\,\mathrm{d}r = \int_{r_0}^{\infty} \mathrm{d}r = +\infty.$$

事实上，对库仑势 $s = 1$，高阶环图（ring diagrams）携带越来越强的红外发散。物理上，带电粒子周围会自发聚集反号电荷云，将裸库仑势 $1/r$ 屏蔽为短程的 Yukawa / Debye 势 $e^{-\kappa_D r}/r$，屏蔽长度的倒数为 $\kappa_D = \sqrt{4\pi\beta n q^2} \propto n^{1/2}$。把全部最发散的环图重求和（Mayer 1950），便得到著名的 **Debye–Hückel 非解析修正** $\Delta\left(\frac{P}{k_B T}\right) = -\frac{\kappa_D^3}{24\pi} \propto -n^{3/2}$——因为出现了半整数幂 $n^{3/2}$，它不可能由关于 $n$ 的泰勒/位力级数逐阶微扰得出。

</details>

**5.** 利用[第 1 章](01-thermal-equilibrium-temperature.md)导出的约化 van der Waals 状态方程 $\left(\tilde{P} + 3/\tilde{V}^2\right)(3\tilde{V} - 1) = 8\tilde{T}$，在临界点下方附近令 $\tilde{T} = 1 - \tau$（$0 \lt \tau \ll 1$）、$\tilde{V} = 1 + \phi$、$\tilde{P} = 1 + p$（$\lvert\phi\rvert, \lvert p\rvert \ll 1$）：
(a) 展开得到主阶等温线 $p(\phi, \tau) = -4\tau + 6\tau\phi - \frac{3}{2}\phi^3$；
(b) 严格施加 Maxwell 等面积条件与两端压强相等条件，求共存压强 $\tilde{P}_{\mathrm{coex}}(\tau)$、液相与气相的约化体积 $\tilde{V}_l, \tilde{V}_g$ 以及两相密度差 $n_l - n_g$ 随 $\tau$ 的标度行为（读出平均场序参量临界指数 $\beta$）；
(c) 求出旋节失稳边界 $\phi_s$，并与气液共存边界（双节线）比较其宽度之比。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 将约化方程改写为 $\tilde{P} = \dfrac{8\tilde{T}}{3\tilde{V} - 1} - \dfrac{3}{\tilde{V}^2}$，代入 $\tilde{T} = 1 - \tau$ 与 $\tilde{V} = 1 + \phi$，按 $\phi$ 展开至 $\phi^3$ 阶：

$$\frac{8(1 - \tau)}{2\left(1 + \frac{3}{2}\phi\right)} = 4(1 - \tau)\left(1 - \frac{3}{2}\phi + \frac{9}{4}\phi^2 - \frac{27}{8}\phi^3 + \cdots\right),$$

$$-\frac{3}{(1 + \phi)^2} = -3\left(1 - 2\phi + 3\phi^2 - 4\phi^3 + \cdots\right) = -3 + 6\phi - 9\phi^2 + 12\phi^3 + \cdots$$

两式相加，常数项给 $4 - 3 = 1$；与 $\tau$ 无关的 $\phi^1$ 项（$-6 + 6 = 0$）与 $\phi^2$ 项（$9 - 9 = 0$）精确抵消，保留主阶项（注意 $\phi \sim \tau^{1/2}$，故 $\tau\phi \sim \phi^3 \sim \tau^{3/2}$ 同阶，而 $\tau\phi^2 \sim \tau^2$ 为高阶小量）：

$$p(\phi, \tau) = \tilde{P} - 1 = -4\tau + 6\tau\phi - \frac{3}{2}\phi^3 + \mathcal{O}(\tau^2).$$

**(b)** 记 $g(\phi) \equiv p(\phi, \tau) + 4\tau = 6\tau\phi - \frac{3}{2}\phi^3$，可见 $g(-\phi) = -g(\phi)$ 是关于 $\phi$ 的严格**奇函数**。因此共存压强必取在奇函数对称中心 $p_{\mathrm{coex}} = -4\tau$，两端点对称分布 $\phi_g = -\phi_l \equiv \phi_0 \gt 0$：

- **验证等面积条件**：$\int_{-\phi_0}^{\phi_0} [p(\phi, \tau) - p_{\mathrm{coex}}]\,\mathrm{d}\phi = \int_{-\phi_0}^{\phi_0} g(\phi)\,\mathrm{d}\phi = 0$，由奇函数在对称区间上的积分自动严格满足；
- **求解共存端点**：由 $p(\pm\phi_0, \tau) = p_{\mathrm{coex}}$ 得 $g(\phi_0) = 0$：

$$6\tau\phi_0 - \frac{3}{2}\phi_0^3 = 0 \implies \phi_0^2 = 4\tau \implies \phi_0 = 2\sqrt{\tau}.$$

于是得到临界点下方的全部主阶共存行为：

$$\tilde{P}_{\mathrm{coex}} = 1 - 4\tau = 1 - 4(1 - \tilde{T}), \qquad \tilde{V}_l = 1 - 2\sqrt{\tau}, \qquad \tilde{V}_g = 1 + 2\sqrt{\tau}.$$

转化为数密度 $n/n_c = 1/\tilde{V} \simeq 1 - \phi$，液相与气相的密度差（气液相变的序参量）为

$$\frac{n_l - n_g}{n_c} \simeq \phi_g - \phi_l = 4\sqrt{\tau} = 4\left(\frac{T_c - T}{T_c}\right)^{1/2}.$$

由此直接读出 van der Waals 平均场理论预言的序参量临界指数 $\beta = 1/2$（与实验三维流体的 $\beta \approx 0.326$ 存在显著差异，原因将在第 23–24 章阐明）。

**(c)** 旋节失稳边界由 $(\partial p/\partial\phi)_\tau = 0$ 确定：

$$\frac{\partial p}{\partial\phi} = 6\tau - \frac{9}{2}\phi_s^2 = 0 \implies \phi_s = \pm\sqrt{\frac{4}{3}\tau} = \pm\frac{2}{\sqrt{3}}\sqrt{\tau} = \pm\frac{\phi_0}{\sqrt{3}}.$$

因此临近临界点时，旋节失稳区的宽度恒为整个两相共存区（双节线）宽度的 $1/\sqrt{3} \approx 57.7\%$，其余约 $42.3\%$ 空间由对称分布的过热液体与过冷蒸气亚稳区占据。

</details>

## 参考

- R. K. Pathria & P. D. Beale, *Statistical Mechanics* (3rd ed.), Chapter 10（§10.1–10.3 团簇展开、位力展开与第二位力系数；§10.4–10.6 硬球与非理想流体）。
- D. V. Schroeder, *An Introduction to Thermal Physics*, §5.3（van der Waals 流体、Gibbs 自由能燕尾图与 Maxwell 构造）与 §8.1（弱相互作用气体、团簇展开与 $B_2(T)$ 实战）。
- M. Kardar, *Statistical Physics of Particles*, Chapter 5（§5.1–5.3 位形积分、Mayer 团簇展开、van der Waals 方程与 Debye–Hückel 屏蔽）。
- K. Huang, *Statistical Mechanics* (2nd ed.), Chapter 10（Mayer 连通团簇展开的严格组合证明）与 Chapter 14（相变与 Kac 极限简介）。
- 仓库上下游关联：[第 1 章（van der Waals 方程与临界点）](01-thermal-equilibrium-temperature.md)、[第 10 章（巨正则系综）](10-grand-canonical-ensemble.md)、[第 16 章（自由能凸性与下凸包）](16-axiomatic-thermodynamics.md)；下游衔接第 23–24 章（Ising 模型与临界现象）及[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)。
