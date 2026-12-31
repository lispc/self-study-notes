# Ricci 流与几何分析：DeTurck 技巧、极大值原理与 Perelman 熵泛函

> **路线图位置**：分析与偏微分方程 · 第 9 章（第三部分：偏微分方程、Navier–Stokes 与几何分析；作为[拓扑学第 9 章：三维流形、Thurston 几何化与 Ricci 流概览](../../topology/docs/09-three-manifolds-geometrization-ricci-flow.md)的完整几何分析与 PDE 推导伴读）
> **前置知识**：[第 5 章 广义函数、Sobolev 空间与椭圆边值问题](05-distributions-sobolev-elliptic-pde.md)（椭圆算子、Sobolev 空间与紧性）、[第 6 章 热方程、Stokes 算子与 Navier–Stokes 方程的数学理论](06-heat-stokes-navier-stokes-pde.md)（热核平滑、能量估计与抛物 PDE 基础）、[广义相对论第 3 章 曲率](../../general-relativity/docs/03-curvature.md)（Christoffel 符号、Riemann/Ricci 曲率张量与 Bianchi 恒等式）、[拓扑学第 9 章 三维流形与几何化](../../topology/docs/09-three-manifolds-geometrization-ricci-flow.md)（素分解、JSJ 分解、Thurston 八种几何与庞加莱猜想）。
> **学习目标**：掌握 Ricci 流的弱抛物退化本质与 **DeTurck 技巧**如何恢复严格抛物性与短时存在唯一性；从第一性原理推导标量曲率演化方程 $\partial_t R = \Delta R + 2\lvert\mathrm{Ric}\rvert^2$，理解 Hamilton 张量极大值原理、三维正 Ricci 收敛定理与 Hamilton–Ivey 夹逼估式；完整推导 **Perelman $\mathcal{F}$-泛函与标度不变 $\mathcal{W}$-熵**的单调性公式（含 Bochner 公式与共轭热方程）及 **$\kappa$-无局部坍缩定理**；显式算出高斯、雪茄与 Bryant 三类 Ricci 孤子，看清它们如何托起三维 $\kappa$-解分类、标准邻域定理、带手术 Ricci 流与有限消光时间。
>
> **符号约定**：本章为黎曼几何（正定度规，号差 $(+,\dots,+)$），采用分析/几何学家的 Laplacian 符号 $\Delta f = g^{ij}\nabla_i\nabla_j f = \operatorname{div}(\nabla f)$（故热方程写作 $\partial_t u = +\Delta u$）；曲率符号取正球面 $S^n(r)$ 满足 $R_{ij} = \frac{n-1}{r^2}g_{ij}$、$R = \frac{n(n-1)}{r^2} \gt 0$。除特别说明外，流形 $M$ 为 $n$ 维闭（紧致无边）光滑流形。

---

## 1. 一句话总结

**Ricci 流 $\partial_t g_{ij} = -2R_{ij}$ 本质上是黎曼度规的非线性热传导方程：因微分同胚规范不变性它仅弱抛物，但 DeTurck 技巧减去规范零模后立刻变成严格抛物 PDE 给出短时存在唯一性；曲率沿流服从反应–扩散方程（$\partial_t R = \Delta R + 2\lvert\mathrm{Ric}\rvert^2$），由 Hamilton 极大值原理与 Hamilton–Ivey 夹逼锁死三维高曲率处自动非负；Perelman 发现的 $\mathcal{F}/\mathcal{W}$-熵泛函则把 Ricci 流改写成梯度流并导出单调性与 $\kappa$-无局部坍缩定理，一举排除雪茄孤子等坍缩奇点，将一切三维吹大极限压缩为圆球、圆柱与 Bryant 帽，最终通过带手术的 Ricci 流与有限消光时间完成庞加莱猜想与 Thurston 几何化猜想的证明。**

---

## 2. Ricci 流的弱抛物退化与 DeTurck 技巧（短时存在唯一性）

在[拓扑学第 9 章](../../topology/docs/09-three-manifolds-geometrization-ricci-flow.md)中，我们在调和坐标下直观地看到 $R_{ij} = -\frac{1}{2}\Delta g_{ij} + \text{低阶项}$，从而 $\partial_t g_{ij} = -2R_{ij}$ 看起来像热方程 $\partial_t g = \Delta g$。然而在**不预先固定坐标**的整体流形上，直接套用标准抛物 PDE 理论会立刻撞壁——我们需要先精确算出 Ricci 张量的一阶变分。

### 2.1 度规第一变分与 Ricci 张量的线性化

设 $g(s)$ 为单参数黎曼度规族，变分张量为 $h_{ij} := \left.\frac{\partial}{\partial s}\right\rvert_{s=0} g_{ij}$（对称 $(0,2)$-张量）。由 $g^{ik}g_{kj} = \delta^i_j$ 立得逆度规变分 $\delta g^{ij} = -h^{ij}$（指标用 $g$ 升降）。

虽然 Christoffel 符号 $\Gamma_{ij}^k$ 不是张量，但两个联络之差是张量，因此 $\delta \Gamma_{ij}^k$ 是 $(1,2)$-张量。在任意点 $p$ 取法坐标系（$\Gamma_{ij}^k(p) = 0$， $\partial_l g_{ij}(p) = 0$）计算，即得全球协变公式：

$$\delta \Gamma_{ij}^k = \frac{1}{2} g^{kl}\bigl(\nabla_i h_{jl} + \nabla_j h_{il} - \nabla_l h_{ij}\bigr).$$

特别地，缩并 $k = j$ 并利用对称性得：

$$\delta \Gamma_{ik}^k = \frac{1}{2} g^{kl}\nabla_i h_{kl} = \frac{1}{2}\nabla_i(\operatorname{tr}_g h).$$

在法坐标系下对 $R_{ij} = \partial_k \Gamma_{ij}^k - \partial_j \Gamma_{ik}^k + \Gamma_{kl}^k\Gamma_{ij}^l - \Gamma_{jl}^k\Gamma_{ik}^l$ 求导，二次 $\Gamma$ 项变分在 $p$ 点全为零，于是得 **Palatini 恒等式**：

$$\delta R_{ij} = \nabla_k(\delta \Gamma_{ij}^k) - \nabla_j(\delta \Gamma_{ik}^k).$$

代入 $\delta \Gamma$ 的表达式并记 $H := \operatorname{tr}_g h = g^{kl}h_{kl}$ 与 $(\operatorname{div} h)_j := \nabla^l h_{jl}$：

$$\delta R_{ij} = \frac{1}{2} g^{kl}\bigl(\nabla_k\nabla_i h_{jl} + \nabla_k\nabla_j h_{il} - \nabla_k\nabla_l h_{ij} - \nabla_j\nabla_i h_{kl}\bigr).$$

利用 Ricci 恒等式交换前两项的协变导数顺序 $[\nabla_k, \nabla_i] h_{jl} = -R_{kij}{}^m h_{ml} - R_{kil}{}^m h_{jm}$，可把 $\delta R_{ij}$ 整理成 **Lichnerowicz 拉普拉斯** $\Delta_L h_{ij} := \Delta h_{ij} + 2 R_{ikjl} h^{kl} - R_i{}^m h_{mj} - R_j{}^m h_{im}$ 加上规范导数项：

$$\delta R_{ij} = -\frac{1}{2}\Delta_L h_{ij} + \frac{1}{2}\bigl(\nabla_i(\operatorname{div} h)_j + \nabla_j(\operatorname{div} h)_i - \nabla_i\nabla_j H\bigr).$$

（注：此处取曲率约定使 $R_{ij} = g^{kl} R_{kilj}$，在球面上 $R_{kilj} = \frac{1}{r^2}(g_{kj}g_{il} - g_{kl}g_{ij})$，可验算对常数共形变分 $h_{ij} = c g_{ij}$ 有 $\Delta_L g = 0$ 与 $\delta R_{ij} = 0$！）

因此，Ricci 流右端 $-2 R_{ij}$ 的线性化算子 $L(h)_{ij} := -2\,\delta R_{ij}$ 领头二阶项为：

$$L(h)_{ij} = \Delta h_{ij} - \nabla_i(\operatorname{div} h)_j - \nabla_j(\operatorname{div} h)_i + \nabla_i\nabla_j H + \text{低阶项}.$$

### 2.2 主象征与微分同胚规范退化

对二阶线性微分算子 $L$，在任意非零余切向量 $\xi \in T_p^* M \setminus \{0\}$ 处将 $\nabla_k$ 替换为 $i\xi_k$（于是 $\Delta \mapsto -\lvert\xi\rvert^2$），即得**主象征（principal symbol）** $\sigma(L)(\xi)\colon S^2 T_p^*M \to S^2 T_p^*M$：

$$\bigl(\sigma(L)(\xi) h\bigr)_{ij} = -\lvert\xi\rvert^2 h_{ij} + \xi_i (\xi^l h_{jl}) + \xi_j (\xi^l h_{il}) - \xi_i \xi_j (\operatorname{tr}_g h).$$

一个二阶发展方程 $\partial_t g = P(g)$ 称作**严格抛物（strictly parabolic）**，若对一切 $\xi \neq 0$，主象征 $\sigma(DP)(\xi)$ 严格负定（即存在 $c \gt 0$ 使 $\langle \sigma(DP)(\xi) h, h\rangle \le -c\lvert\xi\rvert^2\lvert h\rvert^2$）。

然而，由于 Ricci 张量具有**微分同胚不变性** $\mathrm{Ric}(\varphi^* g) = \varphi^*\mathrm{Ric}(g)$，取单参数微分同胚族 $\varphi_s$（生成向量场 $X$），则变分 $h = \mathcal{L}_X g$（即 $h_{ij} = \nabla_i X_j + \nabla_j X_i$）给出的主象征在纯规范方向

$$h_{ij} = \xi_i v_j + \xi_j v_i \qquad (v \in T_p^* M)$$

上**恒为零**（详见自检问题 1）。从特征值分解看，选正交基使 $\xi = (\lvert\xi\rvert, 0, \dots, 0)$，可将 $S^2 T_p^*M$ 分为三类分量（设 $\alpha, \beta \ge 2$）：
- 纯切向分块 $h_{\alpha\beta}$：$\bigl(\sigma(L)(\xi) h\bigr)_{\alpha\beta} = -\lvert\xi\rvert^2 h_{\alpha\beta} - 0$（注意当 $\alpha = \beta$ 时仍有 $H = h_{11} + \sum_\gamma h_{\gamma\gamma}$ 的迹耦合，无迹部分严格取特征值 $-\lvert\xi\rvert^2$）；
- 混合分量 $h_{1\alpha}$：$\bigl(\sigma(L)(\xi) h\bigr)_{1\alpha} = -\lvert\xi\rvert^2 h_{1\alpha} + \lvert\xi\rvert^2 h_{1\alpha} = 0$（全部为零特征值！）；
- 法向分量 $h_{11}$：$\bigl(\sigma(L)(\xi) h\bigr)_{11} = -\lvert\xi\rvert^2 h_{11} + 2\lvert\xi\rvert^2 h_{11} - \lvert\xi\rvert^2 H = -\lvert\xi\rvert^2 \sum_{\gamma \ge 2} h_{\gamma\gamma}$。

所以对任意 $\xi \neq 0$，$\sigma(L)(\xi)$ 至少有 $n$ 个零特征值（恰好对应切于微分同胚群轨道的 $n$ 维子空间 $\{\xi_i v_j + \xi_j v_i\}$）！这就是 Ricci 流**弱抛物（weakly parabolic）**而非严格抛物的根本原因，与广义相对论里 Einstein 方程因坐标协变性而退化、电磁学 Maxwell 方程因规范不变性而退化如出一辙。

### 2.3 DeTurck 技巧（1983）与短时存在唯一性

1982 年 Hamilton 先借助重型 Nash–Moser 隐函数定理证明了短时存在性；仅一年后，**Dennis DeTurck（1983）**用一个极其漂亮的“破规范再拉回”技巧，把整个证明压缩成半页标准抛物理论！

**第一步：引入背景度规与 DeTurck 向量场**。在闭流形 $M$ 上固定一个任意光滑背景黎曼度规 $\bar{g}$（例如初值 $\bar{g} = g_0$），构造全局光滑向量场：

$$W^k(\tilde{g}) := \tilde{g}^{pq}\bigl(\tilde{\Gamma}_{pq}^k - \bar{\Gamma}_{pq}^k\bigr).$$

由于两个仿射联络之差是真正的 $(1,2)$-张量，$W^k$ 是流形上良定义的全局向量场（不依赖坐标！）。几何上，$W(\tilde{g}) = 0$ 正是恒等映射 $\mathrm{id}\colon (M, \tilde{g}) \to (M, \bar{g})$ 为**调和映照**的条件（也是广义相对论里广义调和坐标规范的黎曼版本）。

**第二步：构造 Ricci–DeTurck 流并验证严格抛物性**。考虑修正方程：

$$\frac{\partial \tilde{g}_{ij}}{\partial t} = -2\tilde{R}_{ij} + \bigl(\mathcal{L}_{W(\tilde{g})} \tilde{g}\bigr)_{ij} = -2\tilde{R}_{ij} + \tilde{\nabla}_i W_j + \tilde{\nabla}_j W_i, \qquad \tilde{g}(0) = g_0.$$

对 $W^k$ 关于 $\tilde{g}_{ij}$ 取一阶变分（背景 $\bar{\Gamma}$ 固定不变），其领头一阶导数项为：

$$\delta W^k = \tilde{g}^{pq}\,\delta\tilde{\Gamma}_{pq}^k + \text{低阶项} = \tilde{g}^{kl}\bigl((\operatorname{div} h)_l - \tfrac{1}{2}\tilde{\nabla}_l H\bigr) + \text{低阶项}.$$

再求协变导数并对称化，得 DeTurck 项的领头二阶项：

$$\delta\bigl(\tilde{\nabla}_i W_j + \tilde{\nabla}_j W_i\bigr) = \tilde{\nabla}_i(\operatorname{div} h)_j + \tilde{\nabla}_j(\operatorname{div} h)_i - \tilde{\nabla}_i\tilde{\nabla}_j H + \text{低阶项}.$$

将其加到 $-2\,\delta\tilde{R}_{ij}$ 上，那三个讨厌的非对角二阶导数项**分毫不差地全部抵消**：

$$\delta\bigl(-2\tilde{R}_{ij} + \tilde{\nabla}_i W_j + \tilde{\nabla}_j W_i\bigr) = \tilde{\Delta} h_{ij} + \text{低阶项}!$$

主象征化为纯标量倍恒等算子 $-\lvert\xi\rvert^2 \operatorname{id}_{S^2 T_p^*M}$，**严格负定**！由经典拟线性严格抛物方程理论（Schauder / Banach 不动点定理），在某个 $T \gt 0$ 上存在**唯一**光滑解 $\tilde{g}(t)$，$t \in [0, T)$。

**第三步：沿微分同胚族拉回还原 Ricci 流**。给定 Ricci–DeTurck 解 $\tilde{g}(t)$，求解非自治常微分方程生成的单参数微分同胚族 $\varphi_t\colon M \to M$：

$$\frac{\partial \varphi_t}{\partial t} = -W\bigl(\tilde{g}(t)\bigr) \circ \varphi_t, \qquad \varphi_0 = \mathrm{id}_M.$$

（因为 $M$ 紧致无边，光滑含时向量场的积分曲线在 $[0, T)$ 上全球存在唯一，故 $\varphi_t$ 为光滑微分同胚族！）定义拉回度规 $g(t) := \varphi_t^* \tilde{g}(t)$，则 $g(0) = g_0$ 且：

$$\frac{\partial g}{\partial t} = \varphi_t^*\!\left(\frac{\partial \tilde{g}}{\partial t} + \mathcal{L}_{-W(\tilde{g})} \tilde{g}\right) = \varphi_t^*\!\bigl(-2\,\mathrm{Ric}(\tilde{g}) + \mathcal{L}_W \tilde{g} - \mathcal{L}_W \tilde{g}\bigr) = -2\,\mathrm{Ric}\bigl(\varphi_t^*\tilde{g}\bigr) = -2\,\mathrm{Ric}(g)!$$

**定理 2.1（Hamilton–DeTurck 短时存在唯一性）**：设 $(M, g_0)$ 为紧致无边光滑黎曼流形，则存在最大存在时间 $T_{\max} \in (0, +\infty]$ 与唯一的光滑 Ricci 流解 $g(t)$（$t \in [0, T_{\max})$）满足 $g(0) = g_0$；而且若 $T_{\max} \lt +\infty$，则曲率必爆破：

$$\lim_{t \uparrow T_{\max}} \sup_{x \in M} \bigl\lvert \mathrm{Rm}\bigl(g(t)\bigr)(x)\bigr\rvert_{g(t)} = +\infty.$$

**唯一性证明思路（逆用调和映照热流）**：若有两个同初值的 Ricci 流 $g_1(t), g_2(t)$，解从 $(M, g_a(t))$ 到固定背景 $(M, \bar{g})$ 的**调和映照热流** $\partial_t \psi_a = \Delta_{g_a(t), \bar{g}} \psi_a$（$\psi_a(0) = \mathrm{id}_M$，严格抛物 PDE，有唯一短时微分同胚解！）；则推前度规 $\tilde{g}_a(t) := (\psi_a^{-1})^* g_a(t)$ 恰满足同一个 Ricci–DeTurck 流且同初值 $g_0$，由严格抛物唯一性得 $\tilde{g}_1 = \tilde{g}_2$，进而 $W(\tilde{g}_1) = W(\tilde{g}_2)$、$\psi_1 = \psi_2$、$g_1 = g_2$！

---

## 3. 曲率演化方程、Hamilton 极大值原理与正 Ricci 曲率收敛定理

一旦短时存在唯一性到手，下一步就是问：曲率沿 Ricci 流怎样演化？它是变大还是变平？

### 3.1 标量曲率演化方程与有限时间爆破上界

在 Ricci 流 $\partial_t g_{ij} = -2 R_{ij}$ 下，设 $h_{ij} = -2 R_{ij}$，则 $H = \operatorname{tr}_g h = -2R$，逆度规演化为 $\partial_t g^{ij} = +2 R^{ij}$。代入标量曲率的通用第一变分公式：

$$\delta R = -h^{ij} R_{ij} + \operatorname{div}(\operatorname{div} h) - \Delta H.$$

逐项代入 $h_{ij} = -2R_{ij}$ 与缩并二次 Bianchi 恒等式 $\nabla^j R_{ij} = \frac{1}{2}\nabla_i R$：

- $-h^{ij} R_{ij} = +2 R^{ij} R_{ij} = +2\lvert\mathrm{Ric}\rvert^2$；
- $\operatorname{div}(\operatorname{div} h) = -2 \nabla^i(\nabla^j R_{ij}) = -2 \nabla^i\!\left(\frac{1}{2}\nabla_i R\right) = -\Delta R$；
- $-\Delta H = -\Delta(-2R) = +2\Delta R$。

三项相加，得到 Ricci 流中最著名的单行公式——**标量曲率演化方程**：

$$\boxed{\;\frac{\partial R}{\partial t} = \Delta R + 2\lvert \mathrm{Ric}\rvert^2.\;}$$

这正是典型的**半线性反应–扩散方程**：扩散项 $\Delta R$ 抹平高低差异，非负反应项 $+2\lvert\mathrm{Ric}\rvert^2 \ge 0$ 推动标量曲率整体向上抬升！

将 $\mathrm{Ric}$ 分解为迹部与无迹部 $\mathrm{Ric} = \frac{R}{n} g + \mathring{\mathrm{Ric}}$（其中 $\langle g, \mathring{\mathrm{Ric}}\rangle = 0$， $\lvert g\rvert^2 = n$），得 Cauchy–Schwarz 不等式：

$$\lvert\mathrm{Ric}\rvert^2 = \frac{1}{n} R^2 + \lvert\mathring{\mathrm{Ric}}\rvert^2 \ge \frac{1}{n} R^2,$$

等号成立当且仅当 $(M, g)$ 为 Einstein 流形（$R_{ij} = \frac{R}{n}g_{ij}$）。于是：

$$\frac{\partial R}{\partial t} \ge \Delta R + \frac{2}{n} R^2.$$

套用**标量抛物极大值原理**（在紧致流形 $M$ 的空间极小点 $x_0$ 处有 $\nabla R(x_0) = 0$ 且 $\Delta R(x_0) \ge 0$，因此只要与对应常微分方程比较即可！），立刻收获两条黄金推论：

**1. 标量曲率下界单调不减**：$R_{\min}(t) := \min_{x \in M} R(x, t)$ 随 $t$ 单调不减；特别地，**正标量曲率（$R \gt 0$）与非负标量曲率（$R \ge 0$）在 Ricci 流下严格保持**！

**2. 正标量曲率必在有限时间爆破**：考虑对比 ODE $\frac{\mathrm{d}\rho}{\mathrm{d}t} = \frac{2}{n}\rho^2$，初值 $\rho(0) = R_{\min}(0) \gt 0$。分离变量积分得：

$$\rho(t) = \frac{R_{\min}(0)}{1 - \frac{2}{n} R_{\min}(0)\,t},$$

因此一切满足 $R(\cdot, 0) \gt 0$ 的闭黎曼流形，其 Ricci 流必在有限时间

$$T_{\max} \le \frac{n}{2 R_{\min}(0)}$$

内发生曲率爆破！检验标准圆球 $S^n(r_0)$：$R_{\min}(0) = \frac{n(n-1)}{r_0^2}$，代入上界恰好得到 $\frac{n}{2 \cdot n(n-1)/r_0^2} = \frac{r_0^2}{2(n-1)}$——与[拓扑学第 9 章](../../topology/docs/09-three-manifolds-geometrization-ricci-flow.md)手算的精确坍缩时间**一分不差**！

### 3.2 曲率算子的反应–扩散结构与 Hamilton 张量极大值原理

完整 Riemann 曲率张量也服从类似的反应–扩散方程：

$$\frac{\partial \mathrm{Rm}}{\partial t} = \Delta \mathrm{Rm} + Q(\mathrm{Rm}),$$

其中 $Q(\mathrm{Rm})$ 是 $\mathrm{Rm}$ 的纯代数二次型（在正交标架下仅依赖于该点处的 $\mathrm{Rm}$ 值，不含任何导数！）。然而在 $R_{ij}$ 与 $\mathrm{Rm}$ 演化方程中，如果直接求导，还会冒出一堆关于度规变化 $\partial_t g$ 的附加项。

**Uhlenbeck 活动标架技巧（1982）**：引入一个与切丛 $TM$ 同构的固定向量丛 $V$ 配备固定纤维内积 $h$，选取随时间演化的丛等距 $u_t\colon (V, h) \xrightarrow{\sim} (TM, g(t))$，令其满足 $\partial_t u_t = \mathrm{Ric} \circ u_t$（抵消 $\partial_t g = -2\mathrm{Ric}$！）。拉回后的曲率算子 $\widehat{\mathrm{Rm}} \in \Gamma(\operatorname{Sym}^2(\Lambda^2 V^*))$ 活在一个**度规与内积都不随时间变化**的固定向量丛上，其反应–扩散方程变得无比干净：

$$\frac{\partial \widehat{\mathrm{Rm}}}{\partial t} = \widehat{\Delta} \widehat{\mathrm{Rm}} + \widehat{\mathrm{Rm}}^2 + \widehat{\mathrm{Rm}}^{\#},$$

其中 $\widehat{\mathrm{Rm}}^{\#}$ 是李代数 $\mathfrak{so}(n)$ 上的 Lie 括号二次型（在三维 $n=3$ 中，因 $\mathfrak{so}(3) \cong (\mathbb{R}^3, \times)$，若把 $\widehat{\mathrm{Rm}}$ 对角化为三个主曲率 $\lambda \ge \mu \ge \nu$，则整个 ODE 系统 $\frac{\mathrm{d}\widehat{\mathrm{Rm}}}{\mathrm{d}t} = \widehat{\mathrm{Rm}}^2 + \widehat{\mathrm{Rm}}^{\#}$ 直接退化为三行中学代数方程！）：

$$\frac{\mathrm{d}\lambda}{\mathrm{d}t} = \lambda^2 + \mu\nu, \qquad \frac{\mathrm{d}\mu}{\mathrm{d}t} = \mu^2 + \lambda\nu, \qquad \frac{\mathrm{d}\nu}{\mathrm{d}t} = \nu^2 + \lambda\mu.$$

**定理 3.1（Hamilton 张量极大值原理，1982/1986）**：设 $K \subset \operatorname{Sym}^2(\Lambda^2 V^*)$ 是一个在 $\mathrm{O}(n)$ 作用下不变的**闭凸子集**（例如正曲率算子锥 $\{\widehat{\mathrm{Rm}} \ge 0\}$，或三维正 Ricci 锥 $\{\mu+\nu \ge 0\}$）。如果 $K$ 在纯代数 **ODE 系统** $\frac{\mathrm{d}M}{\mathrm{d}t} = M^2 + M^{\#}$ 下正向不变（即从 $K$ 出发的 ODE 解一直留在 $K$ 内），那么 $K$ 在整个 **Ricci 流 PDE** 下也正向不变！

这一原则威力惊人：几何上极难控制的二阶偏微分方程保正性问题，瞬间降维成了有限维代数锥上的常微分方程检查！

### 3.3 Hamilton 三维正 Ricci 曲率定理与 Hamilton–Ivey 夹逼

在三维（$n=3$）中，Weyl 共形曲率张量恒为零，曲率完全由 Ricci 张量决定。记三个主特征值满足 $\lambda \ge \mu \ge \nu$（此时 Ricci 特征值恰好是 $r_1 = \mu+\nu \le r_2 = \lambda+\nu \le r_3 = \lambda+\mu$，标量曲率 $R = 2(\lambda+\mu+\nu)$）。

**1. 1982 年里程碑：三维正 Ricci 曲率收敛定理**
- 由三行 ODE 直接检验：若初始 $r_1 = \mu+\nu \gt 0$，则 Ricci 曲率严格保持正性（$\frac{\mathrm{d}(\mu+\nu)}{\mathrm{d}t} = \mu^2 + \nu^2 + \lambda(\mu+\nu) \gt 0$）！
- Hamilton 构造夹逼函数 $f_\delta = \frac{\lvert\mathrm{Ric} - \frac{R}{3}g\rvert^2}{R^{2-\delta}}$（$\delta \gt 0$ 足够小），利用极大值原理证明它在流下有统一上界：当曲率爆破 $R \to +\infty$ 时，无迹部分与总曲率之比按

$$\frac{\bigl\lvert\mathrm{Ric} - \frac{R}{3}g\bigr\rvert}{R} \le C R^{-\delta/2} \longrightarrow 0$$

趋近于零！这意味着**体积归一化 Ricci 流** $\partial_t \hat{g} = -2\mathrm{Ric}(\hat{g}) + \frac{2}{3}\bar{R}\,\hat{g}$ 在 $[0, +\infty)$ 上全球存在，并光滑指数收敛到一个常正截面曲率度规——故闭三维流形 $M$ 必微分同胚于球面空间形式 $S^3/\Gamma$！（若 $M$ 单连通，立刻得 $M \cong S^3$！）

**2. Hamilton–Ivey 夹逼估式（1993，三维奇点结构的护身符）**
在一般闭三维流形上，初值可以包含大量负曲率。奇迹在于三维 ODE $\dot{\lambda}=\lambda^2+\mu\nu, \dot{\mu}=\mu^2+\lambda\nu, \dot{\nu}=\nu^2+\lambda\mu$ 有一个神奇的**渐近夹逼性质**：只要将初始度规缩放使初始时刻最负截曲率满足 $\nu(0) \ge -1$，那么在任意时刻 $t \gt 0$、任意满足 $\nu(x, t) \lt 0$ 的点处，必有

$$R \ge \lvert\nu\rvert \bigl(\ln\lvert\nu\rvert + \ln(1+t) - 3\bigr).$$

这意味着：**在高曲率奇点处（$R \to +\infty$），最负曲率特征值相对总曲率的比值 $\nu / R \to 0$**！因此，无论初始流形长得多么奇形怪状，只要把三维 Ricci 流的有限时间奇点按最大曲率重新放大（blow-up），得到的极限流形**自动具有非负截面曲率 $\mathrm{Rm} \ge 0$**！（这一性质在四维及以上彻底失效——正是三维 Ricci 流能够彻底分类奇点而高维困难重重的分水岭！）

---

## 4. Perelman 熵泛函 $\mathcal{F}$、$\mathcal{W}$ 与 $\kappa$-无局部坍缩定理

Hamilton 在 1990 年代基本搞清了三维奇点放大极限必须非负曲率，但还卡在一道死关上：**如果放大极限是二维雪茄孤子 $\times \mathbb{R}$ 呢？** 雪茄孤子曲率处处为正且有界，却在无穷远处越缩越细（局域坍缩），既不能用颈缩手术切掉，也阻碍了有限维紧性收敛。

2002 年，**Grigori Perelman** 挂上 arXiv 的第一篇短文（`math/0211159`）用一个令全球几何学家震惊的发现击穿了这道死关：Ricci 流竟然是**梯度流**！

### 4.1 Perelman $\mathcal{F}$-泛函与共轭热方程

在闭光滑流形 $M$ 上，引入一个光滑实函数（物理上源自弦论低能有效作用量中的 **dilaton 场**）$f\colon M \to \mathbb{R}$，定义 **Perelman $\mathcal{F}$-泛函**：

$$\mathcal{F}(g, f) := \int_M \bigl(R + \lvert\nabla f\rvert^2\bigr)\, e^{-f}\, dV_g.$$

（注：分部积分可见 $\int_M \lvert\nabla f\rvert^2 e^{-f} dV_g = 4\int_M \lvert\nabla\psi\rvert^2 dV_g$（$\psi = e^{-f/2}$），所以 $\mathcal{F}(g, f) = \int_M (4\lvert\nabla\psi\rvert^2 + R\psi^2)\,dV_g$ 的极小值 $\lambda(g) := \inf_{\int\psi^2=1}\mathcal{F}(g, f)$ 正是 Schrödinger 算子 $-4\Delta + R$ 的最低特征值！）

**完整推导 $\mathcal{F}$ 的第一变分**：设 $\delta g_{ij} = h_{ij}$，$H = \operatorname{tr}_g h$，$\delta f = \phi$，并记加权测度变分为 $\delta(e^{-f} dV_g) = m\, e^{-f} dV_g$，其中 $m := \frac{1}{2}H - \phi$。则：

$$\delta\mathcal{F} = \int_M \Bigl[\delta R + \delta(\lvert\nabla f\rvert^2) + \bigl(R + \lvert\nabla f\rvert^2\bigr) m\Bigr]\, e^{-f}\, dV_g.$$

利用第 2–3 节的变分公式逐项分部积分（闭流形无边界项！）：

**1. 变分 $\delta R = -\Delta H + \nabla_i\nabla_j h^{ij} - \langle h, \mathrm{Ric}\rangle$**：
- 对 $-\Delta H$ 分部积分：

$$\int_M (-\Delta H)\, e^{-f}\, dV_g = -\int_M \langle\nabla H, \nabla f\rangle\, e^{-f}\, dV_g = \int_M H\bigl(\Delta f - \lvert\nabla f\rvert^2\bigr)\, e^{-f}\, dV_g.$$

- 对 $\nabla_i\nabla_j h^{ij}$ 两次分部积分：

$$\int_M (\nabla_i\nabla_j h^{ij})\, e^{-f}\, dV_g = \int_M (\nabla_j h^{ij})(\nabla_i f)\, e^{-f}\, dV_g = -\int_M h^{ij}\bigl(\nabla_i\nabla_j f - \nabla_i f\,\nabla_j f\bigr)\, e^{-f}\, dV_g.$$

**2. 变分 $\delta(\lvert\nabla f\rvert^2) = -h^{ij}\nabla_i f\nabla_j f + 2\langle\nabla f, \nabla\phi\rangle$**：
- 第一项 $-h^{ij}\nabla_i f\nabla_j f$ 恰好把上面分部积分生出的 $+h^{ij}\nabla_i f\nabla_j f$ **精确抵消**！
- 第二项分部积分得：

$$\int_M 2\langle\nabla f, \nabla\phi\rangle\, e^{-f}\, dV_g = -2\int_M \phi\bigl(\Delta f - \lvert\nabla f\rvert^2\bigr)\, e^{-f}\, dV_g.$$

把含 $(\Delta f - \lvert\nabla f\rvert^2)$ 的两项合并（$H - 2\phi = 2m$），得到 Perelman 极其优美的第一变分公式：

$$\boxed{\;\delta\mathcal{F}(g, f)[h, \phi] = \int_M \Bigl[-\bigl\langle h,\, \mathrm{Ric} + \nabla^2 f\bigr\rangle + m\bigl(2\Delta f - \lvert\nabla f\rvert^2 + R\bigr)\Bigr]\, e^{-f}\, dV_g.\;}$$

**一举证出梯度流与单调性**：固定背景测度 $d\mu = e^{-f} dV_g$ 不变（即强令 $m = 0 \iff \phi = \frac{1}{2}H$），$\mathcal{F}$ 的 $L^2(d\mu)$-梯度流方程正是：

$$\frac{\partial g_{ij}}{\partial t} = -2\bigl(R_{ij} + \nabla_i\nabla_j f\bigr), \qquad \frac{\partial f}{\partial t} = -\Delta f - R.$$

沿着此流，立即得：

$$\frac{\mathrm{d}\mathcal{F}}{\mathrm{d}t} = 2\int_M \bigl\lvert R_{ij} + \nabla_i\nabla_j f\bigr\rvert^2\, e^{-f}\, dV_g \ge 0!$$

（注：也可用 **Bochner 公式** $\frac{1}{2}\Delta\lvert\nabla f\rvert^2 = \lvert\nabla^2 f\rvert^2 + \langle\nabla\Delta f, \nabla f\rangle + \mathrm{Ric}(\nabla f, \nabla f)$ 从演化的角度逐点计算 $\partial_t(R + \lvert\nabla f\rvert^2)$ 直接得到同一个非负平方项！）

最后，由于 $\mathcal{F}$ 是微分同胚不变的，用由 $-\nabla f$ 生成的微分同胚族将上面的修正流拉回（加回 $\mathcal{L}_{\nabla f} g_{ij} = 2\nabla_i\nabla_j f$ 与 $\mathcal{L}_{\nabla f} f = \lvert\nabla f\rvert^2$），就得到**原 Ricci 流耦合反向热方程**：

$$\frac{\partial g_{ij}}{\partial t} = -2 R_{ij}, \qquad \frac{\partial f}{\partial t} = -\Delta f + \lvert\nabla f\rvert^2 - R,$$

其单调性**完全保持不变**：

$$\boxed{\;\frac{\mathrm{d}}{\mathrm{d}t}\mathcal{F}\bigl(g(t), f(t)\bigr) = 2\int_M \bigl\lvert R_{ij} + \nabla_i\nabla_j f\bigr\rvert^2\, e^{-f}\, dV_g \ge 0.\;}$$

令 $u := e^{-f} \gt 0$，则 $f$ 的反向热方程等价于线性的**共轭热方程（conjugate heat equation）**：

$$\square^* u := -\frac{\partial u}{\partial t} - \Delta u + R u = 0$$

（它是正向热算子 $\square = \partial_t - \Delta$ 关于时空测度 $dV_{g(t)}\,dt$ 的形式伴随算子！），并且总质量严格守恒：$\frac{\mathrm{d}}{\mathrm{d}t}\int_M u\,dV_g = 0$（见自检问题 3）。

### 4.2 标度不变的 Perelman $\mathcal{W}$-熵

$\mathcal{F}$-泛函在度规缩放 $g \mapsto c g$ 下按 $c^{n/2 - 1}$ 缩放，因此**无法分辨有限时间奇点处的吹大自相似解**（如圆球收缩）。为此，Perelman 引入一个正的尺度参数 $\tau \gt 0$（具有长度平方 / 时间量纲，演化满足 $\frac{\mathrm{d}\tau}{\mathrm{d}t} = -1$），把测度改成归一化概率测度 $u\,dV_g = (4\pi\tau)^{-n/2} e^{-f}\,dV_g$（要求 $\int_M (4\pi\tau)^{-n/2} e^{-f}\,dV_g = 1$），定义 **Perelman $\mathcal{W}$-熵**：

$$\boxed{\;\mathcal{W}(g, f, \tau) := \int_M \Bigl[\tau\bigl(R + \lvert\nabla f\rvert^2\bigr) + f - n\Bigr]\,(4\pi\tau)^{-n/2} e^{-f}\, dV_g.\;}$$

**标度不变性与微分同胚不变性**：对任意常数 $c \gt 0$ 与微分同胚 $\varphi$，有

$$\mathcal{W}\bigl(c\,\varphi^* g,\, \varphi^* f,\, c\tau\bigr) = \mathcal{W}(g, f, \tau)!$$

**物理直觉**：若视 $u = (4\pi\tau)^{-n/2} e^{-f}$ 为逆温度 $\beta = \tau^{-1}$ 下的“热核概率密度”，则 $\mathcal{W}$ 恰好对应经典统计力学中熵的负值（减去平直高斯核基准值 $n$，故在 $\mathbb{R}^n$ 标准高斯热核处恰有 $\mathcal{W} = 0$，详见自检问题 4）。

耦合**共轭热方程**（$\dot{\tau} = -1$）：

$$\frac{\partial g_{ij}}{\partial t} = -2 R_{ij}, \qquad \frac{\partial f}{\partial t} = -\Delta f + \lvert\nabla f\rvert^2 - R + \frac{n}{2\tau}$$

（易验 $u = (4\pi\tau)^{-n/2} e^{-f}$ 依然精确满足 $\partial_t u + \Delta u - R u = 0$ 且总积分保持为 $1$！），经过与 $\mathcal{F}$-泛函平行的积分计算，Perelman 证明了划时代的 **$\mathcal{W}$-熵单调性公式**：

$$\boxed{\;\frac{\mathrm{d}}{\mathrm{d}t}\mathcal{W}\bigl(g(t), f(t), \tau(t)\bigr) = 2\tau \int_M \left\lvert R_{ij} + \nabla_i\nabla_j f - \frac{1}{2\tau} g_{ij}\right\rvert^2 (4\pi\tau)^{-n/2} e^{-f}\, dV_g \ge 0.\;}$$

（注：为了从 $\frac{\mathrm{d}\mathcal{W}}{\mathrm{d}t} = 0$ 看清刚性，令右端平方为零即得 $R_{ij} + \nabla_i\nabla_j f = \frac{1}{2\tau} g_{ij}$——这恰是**梯度收缩 Ricci 孤子**方程！因此 $\mathcal{W}$-熵严格递增，除非流形本身就是自相似收缩的孤子！）

进一步定义只依赖度规与尺度的极小熵不变量：

$$\mu(g, \tau) := \inf\left\{\mathcal{W}(g, f, \tau) : f \in C^\infty(M),\; \int_M (4\pi\tau)^{-n/2} e^{-f}\,dV_g = 1\right\}.$$

由反向热方程存在正光滑解（给定 $t_1$ 处的极小化子 $f(t_1)$，向后求解共轭热方程到 $t_0 \lt t_1$ 得 $f(t_0)$），立刻得到 **$\mu$ 的单调性**：对任意 $0 \le t_0 \lt t_1$ 与 $\tau_0 = \tau_1 + (t_1 - t_0)$，必有

$$\mu\bigl(g(t_0),\, \tau_0\bigr) \le \mu\bigl(g(t_1),\, \tau_1\bigr)!$$

（注意这是**固定初值 $\mu(g_0, \tau_0)$ 给出全时段 $\mu(g(t), \tau)$ 的一致性下界**！）

### 4.3 $\kappa$-无局部坍缩定理（No Local Collapsing）

先给出严格定义：设 $(M, g)$ 为 $n$ 维黎曼流形，$\kappa \gt 0$。称 $g$ 在尺度 $r$ 上是 **$\kappa$-无局部坍缩（$\kappa$-noncollapsed）**的，如果对任意点 $x \in M$：

$$\sup_{y \in B_g(x, r)} \bigl\lvert\mathrm{Rm}(y)\bigr\rvert \le r^{-2} \quad \Longrightarrow \quad \frac{\operatorname{Vol}_g\bigl(B_g(x, r)\bigr)}{r^n} \ge \kappa.$$

换句话说：**在曲率已经缩放归一化到 $O(1)$ 的球内，体积绝不允许比标准欧氏单位球小得离谱（不能瘪成细针或薄饼）！**

**定理 4.1（Perelman $\kappa$-无局部坍缩定理，2002）**：设 $g(t)$ 是闭流形 $M$ 上在有限时间 $[0, T)$（$T \lt +\infty$）内存在的 Ricci 流。则存在仅依赖初值 $(M, g_0)$ 与 $T$ 的常数 $\kappa = \kappa(g_0, T) \gt 0$，使得对一切 $t \in [0, T)$ 与一切尺度 $r \in (0, \sqrt{T}]$，$g(t)$ 在尺度 $r$ 上都是 $\kappa$-无局部坍缩的！

**证明主干（反证法 + 截断测试函数代入 $\mathcal{W}$-熵）**：
1. 假设在某时刻 $t_1 \in (0, T)$、点 $x_1$ 与尺度 $r_1 \le \sqrt{T}$ 处，球 $B := B_{g(t_1)}(x_1, r_1)$ 上满足 $\lvert\mathrm{Rm}\rvert \le r_1^{-2}$，而体积比极小：$\varepsilon := \operatorname{Vol}(B)/r_1^n \to 0$。
2. 选取尺度 $\tau_1 := r_1^2$，并在 $B$ 上构造径向光滑截断函数 $\psi(y) := e^{c_0}\,\eta\bigl(d(x_1, y)/r_1\bigr)$（在 $r \le r_1/2$ 上取常值 $e^{c_0}$，在 $r \ge r_1$ 上为零，中间平滑过渡），调节常数 $c_0$ 使 $\int_M \psi^2\,dV_{g(t_1)} = 1$。
3. 粗算量级：因 $\operatorname{Vol}(B) = \varepsilon r_1^n$，归一化迫使 $e^{2c_0} \sim \varepsilon^{-1} r_1^{-n}$，故 $c_0 \sim -\frac{1}{2}\ln(\varepsilon r_1^n)$。
4. 令 $(4\pi\tau_1)^{-n/2} e^{-f_1} = \psi^2$，即 $f_1 = -\ln\psi^2 - \frac{n}{2}\ln(4\pi r_1^2) \sim \ln\varepsilon + \text{常数}$！代入 $\mathcal{W}(g(t_1), f_1, r_1^2)$：
   - 曲率项：$\tau_1 \int_M R \psi^2\,dV \le C r_1^2 \cdot r_1^{-2} = O(1)$；
   - 梯度项：$\tau_1 \int_M \lvert\nabla f_1\rvert^2 e^{-f_1} dV = 4 r_1^2 \int_M \lvert\nabla\psi\rvert^2 dV \le C'$（控制 $\int_B \lvert\nabla\psi\rvert^2$ 用到 $B(x_1, r_1)$ 与 $B(x_1, r_1/2)$ 的体积比控制，细处选使 $\operatorname{Vol}(B(x_1, r))/\operatorname{Vol}(B(x_1, r/2)) \le 3^n$ 的尺度即可保证有界！）；
   - **致命的熵项**：$\int_M f_1 \psi^2\,dV \approx \ln\varepsilon \longrightarrow -\infty$！
5. 因此当 $\varepsilon \to 0$ 时，$\mu(g(t_1), r_1^2) \le \mathcal{W}(g(t_1), f_1, r_1^2) \to -\infty$！
6. **矛盾**！由 $\mu$-单调性，$\mu(g(t_1), r_1^2) \ge \mu(g_0, t_1 + r_1^2)$。由于 $t_1 + r_1^2 \in (0, 2T]$ 落在紧致有限区间内，初值流形上的对数 Sobolev 常数给出一致下界 $\inf_{\tau \in (0, 2T]} \mu(g_0, \tau) \gt -\infty$！矛盾立刻锁定存在统一常数 $\kappa \gt 0$！

---

## 5. Ricci 孤子、$\kappa$-解分类、标准邻域与带手术 Ricci 流

有了 Hamilton–Ivey 夹逼与 $\kappa$-无局部坍缩定理，我们就拿到了解剖三维 Ricci 流奇点的全套显微镜。

### 5.1 三类 Ricci 孤子与三个黄金精确解

若流形上的 Ricci 流仅通过**微分同胚拉回与整体缩放**演化（$g(t) = c(t)\,\varphi_t^* g_0$），称它为 **Ricci 孤子（Ricci soliton）**。当生成向量场为梯度场 $X = \nabla f$ 时，它满足**梯度 Ricci 孤子方程**：

$$R_{ij} + \nabla_i\nabla_j f = \lambda g_{ij},$$

按常数 $\lambda$ 的符号分为三类：
- **收缩（shrinking）**：$\lambda \gt 0$（对应 $\mathcal{W}$-熵单调公式中的驻点 $\lambda = \frac{1}{2\tau}$！）；
- **稳定（steady）**：$\lambda = 0$（对应 $\mathcal{F}$-泛函单调公式中的驻点！）；
- **膨胀（expanding）**：$\lambda \lt 0$。

以下三个精确解构成了三维奇点分类的全部地标：

| 精确孤子解 | 维数与类型 | 度规 / 势函数 | 曲率与体积增长 | 是否 $\kappa$-无坍缩 |
| --- | --- | --- | --- | --- |
| 高斯孤子 $(\mathbb{R}^n, g_{\mathrm{eucl}})$ | 任意 $n$，收缩（$\lambda = \frac{1}{2\tau}$） | $g_{\mathrm{eucl}},\; f = \frac{\lvert x\rvert^2}{4\tau}$ | $R = 0$，$\operatorname{Vol}(B_R) = \omega_n R^n$ | 是 |
| 收缩圆柱 $S^2 \times \mathbb{R}$ | $n=3$，收缩（$\lambda = \frac{1}{2\tau}$） | $2\tau\, g_{S^2(1)} + dz^2,\; f = \frac{z^2}{4\tau}$ | $R = \frac{1}{\tau}$，$\operatorname{Vol}(B_R) \sim c R^3$（大尺度） | 是（有限尺度） |
| **雪茄孤子**（Witten 黑洞） | $n=2$，稳定（$\lambda = 0$） | $\frac{dr^2 + r^2 d\theta^2}{1+r^2},\; f = -\ln(1+r^2)$ | $K = \frac{2}{1+r^2}$，$\operatorname{Area}(B_\rho) \sim 2\pi\rho$ | **否（坍缩！）** |
| **Bryant 孤子** | $n=3$，稳定（$\lambda = 0$） | 旋转对称完备度规（拓扑 $\mathbb{R}^3$） | $R(\rho) \sim c/\rho$，$\operatorname{Vol}(B_\rho) \sim c'\rho^2$ | 是 |

**为什么雪茄孤子 $\times \mathbb{R}$ 必须被排除？**
作极坐标代换 $r = \sinh\rho$，二维雪茄孤子度规瞬间化简为极其优美的测地极坐标形式：

$$ds^2 = d\rho^2 + \tanh^2\rho\,d\theta^2.$$

在无穷远处 $\tanh\rho \to 1$，度规渐近于**固定周长 $2\pi$ 的圆柱面**（一根永不扩宽的“雪茄”！）。其高斯曲率 $K = -\frac{(\tanh\rho)''}{\tanh\rho} = \frac{2}{\cosh^2\rho} \gt 0$，且半径 $\rho_0$ 的测地球面积仅为 $\operatorname{Area}(B(0, \rho_0)) = 2\pi\ln\cosh\rho_0 \sim 2\pi\rho_0$，**远低于二维欧氏面积 $\pi\rho_0^2$**！在距原点 $\rho_0$ 处取半径 $R = \rho_0/2$ 的球，其内曲率满足 $K \le R^{-2}$，却有 $\operatorname{Area}/R^2 \le C/R \to 0$（详见自检问题 5）。

**雪茄孤子违反二维 $\kappa$-无局部坍缩！** 因此，Perelman 的定理 4.1 一锤定音：任何有限时间奇点的吹大极限**绝不可能是雪茄孤子 $\times \mathbb{R}$**！

与之形成鲜明对比的是三维旋转对称的 **Bryant 稳定孤子**（拓扑 $\mathbb{R}^3$，大尺度渐近为三维抛物面，在远离顶点的横截面上是半径按 $\sqrt{\rho}$ 缓慢增大的 $S^2$）：由于球面面积按 $\rho$ 增长，半径 $R$ 的测地球体积仍达到 $\sim R^2 \cdot \dots$ 并因曲率按 $1/\rho$ 衰减满足 $\kappa$-无坍缩（取 $R = \sqrt{\rho}$ 使 $K \sim R^{-2}$，则横截球面积 $\sim R^2$，乘以径向长度 $R$ 恰好得到三维体积 $\sim R^3$！）。正是它充当了三维细颈封口帽（$\varepsilon$-cap）的标准几何模型。

### 5.2 三维 $\kappa$-解分类与标准邻域定理

把前面的全部部件拼在一起，我们在有限时间奇点 $T_{\max} \lt +\infty$ 附近取一列曲率极大点 $(x_k, t_k)$（记 $Q_k := R(x_k, t_k) \to +\infty$），作抛物吹大重标度：

$$g_k(t) := Q_k\, g\bigl(t_k + Q_k^{-1} t\bigr), \qquad t \in \bigl[-Q_k t_k,\, 0\bigr].$$

1. 由 Hamilton–Ivey 夹逼，极限度规满足**非负曲率算子** $\mathrm{Rm} \ge 0$；
2. 由 $\kappa$-无局部坍缩，极限在所有点与尺度上满足统一的非坍缩下界 $\kappa \gt 0$，从而满足 Gromov–Hausdorff / Cheeger–Gromov 紧性定理（有统一单射半径下界！）；
3. 抽取子列即光滑收敛到一个定义在全部过去时间 $(-\infty, 0]$ 上的非平坦三维完备解——称为 **$\kappa$-解（$\kappa$-solution）**！

**定理 5.1（Perelman 三维 $\kappa$-解与标准邻域定理，2002–2003）**：任何三维非平坦 $\kappa$-解 $(M_\infty, g_\infty(t))$（$t \le 0$）要么是紧正曲率空间形式 $S^3/\Gamma$（或非紧商），要么其每一点都落在如下两者之一中：
- 一个 **$\varepsilon$-颈（$\varepsilon$-neck）**：重标度后在 $C^{\lfloor\varepsilon^{-1}\rfloor}$ 意义下 $\varepsilon$-接近标准圆柱 $S^2 \times (-\varepsilon^{-1}, \varepsilon^{-1})$；
- 一个 **$\varepsilon$-帽（$\varepsilon$-cap）**：拓扑为 $B^3$ 或 $\mathbb{RP}^3 \setminus B^3$，且边界是一个 $\varepsilon$-颈（其典范模型即 Bryant 稳定孤子帽）。

（后人 Brendle 2020 更进一步证明：非紧三维 $\kappa$-解的完备分类**恰好只有收缩圆柱 $S^2\times\mathbb{R}$、其 $\mathbb{Z}_2$ 商与 Bryant 稳定孤子**三者！）

由此反推回手术前的原始三维 Ricci 流：只要某点曲率足够大（$R(x, t) \ge r_0^{-2}$），它在重标度 $R(x,t)$ 下的邻域必定是 $\varepsilon$-颈、$\varepsilon$-帽或整个闭流形已是 $S^3/\Gamma$（或 $S^2\times S^1$ 等标准拓扑件）！

### 5.3 闭环收官：带手术 Ricci 流与有限消光时间

把 PDE 引擎与[拓扑学第 9 章](../../topology/docs/09-three-manifolds-geometrization-ricci-flow.md)的拓扑结论严丝合缝地扣上：

1. **精准外科手术**：当奇点时刻 $T_1$ 临近时，高曲率区域被分解成有限个连通分量：纯正曲率闭分支（$S^3/\Gamma$ 等）直接舍弃并记录拓扑；含 $\varepsilon$-颈的长角（horn）在指定曲率尺度 $R \sim h^{-2}$ 处的 $\varepsilon$-颈上沿中间球面 $S^2$ 切开，丢掉深入高曲率端的残余，并在留在主体上的断口平滑粘上一顶标准 Bryant 帽 $B^3$，再继续开跑 Ricci 流！
2. **手术时间离散（不会堆积成无穷次）**：每次手术都在尺度 $\delta(t)$ 上精确切除至少一份 $\sim c\,\delta^3$ 的体积（因为 $\kappa$-无坍缩保证了被切掉的颈帽体积下界！），而 Ricci 流本身在有限时间 $[0, T]$ 内总体积变化率 $\frac{\mathrm{d}}{\mathrm{d}t}\operatorname{Vol} = -\int_M R\,dV_g$ 有界（因为 $R_{\min}(t)$ 有下界！），因此有限时间内最多只能动**有限次手术**！
3. **单连通有限消光（庞加莱猜想）**：若原始闭三维流形 $M$ 单连通（$\pi_1(M) = \{1\}$），由 Perelman（2003, `math/0307245`）与 Colding–Minicozzi（2005）的**宽度（width）变分估计**：取非平凡 1-参数 2-球面扫掠族的极小极大面积 $W(g(t))$，利用 $\partial_t g = -2\mathrm{Ric}$、Gauss 方程与 Gauss–Bonnet 定理（$\int_{S^2} K\,dA = 4\pi$），证明

$$\frac{\mathrm{d}^+ W(t)}{\mathrm{d}t} \le -4\pi + \frac{3}{4(t + c)} W(t).$$

对比线性 ODE 可知 **$W(t)$ 必须在某个有限时间 $T_{\mathrm{ext}} \lt +\infty$ 处严格归零**！而手术只切掉 $S^2$ 颈并封上 $B^3$ 帽（等价于把流形逆向拆成连通和），因此当所有残块消光时，流形必然是由有限个 $S^3$ 作连通和组装而成——故 $M \cong S^3$！

---

## 小结

- **短时存在唯一性（DeTurck 技巧）**：微分同胚不变性令 $\sigma(\delta(-2\mathrm{Ric}))(\xi)$ 在纯规范方向 $\xi_i v_j + \xi_j v_i$ 退化为零（弱抛物）；加入 DeTurck 项 $\mathcal{L}_W g$（$W^k = g^{pq}(\Gamma_{pq}^k - \bar{\Gamma}_{pq}^k)$）后主象征化为纯热传导 $-\lvert\xi\rvert^2 \operatorname{id}$，拉回微分同胚即得唯一短时解。
- **曲率反应–扩散与极大值原理**：$\partial_t R = \Delta R + 2\lvert\mathrm{Ric}\rvert^2$ 给出 $R_{\min}$ 单调不减及有限时间爆破界 $T_{\max} \le \frac{n}{2R_{\min}(0)}$；Hamilton 张量极大值原理把 PDE 保正性归结为代数 ODE；三维特有的 **Hamilton–Ivey 夹逼**保证高曲率奇点吹大极限必满足 $\mathrm{Rm} \ge 0$。
- **Perelman 熵泛函与无局部坍缩**：$\mathcal{F}$-泛函与标度不变 $\mathcal{W}$-熵在耦合共轭热方程 $\partial_t u + \Delta u - R u = 0$ 下严格单调递增（驻点即收缩 Ricci 孤子）；由 $\mu$-单调性与截断测试函数导出 **$\kappa$-无局部坍缩定理**，一举排除了面积仅线性增长的雪茄孤子。
- **奇点模型与收官**：三维高曲率吹大极限必为 $\kappa$-解（仅含 $\varepsilon$-颈、Bryant $\varepsilon$-帽与 $S^3/\Gamma$），结合离散手术与宽度消光估计，将[拓扑学第 9 章](../../topology/docs/09-three-manifolds-geometrization-ricci-flow.md)的三维拓扑结论彻底落地。

| 对象 | 关键方程 / 公式 | 核心几何与 PDE 作用 |
| --- | --- | --- |
| Ricci–DeTurck 流 | $\partial_t \tilde{g} = -2\mathrm{Ric}(\tilde{g}) + \mathcal{L}_W\tilde{g}$ | 消去规范零模，化为严格抛物 PDE |
| 标量曲率演化 | $\partial_t R = \Delta R + 2\lvert\mathrm{Ric}\rvert^2$ | 保持 $R \gt 0$ 并锁定 $T_{\max} \le \frac{n}{2R_{\min}(0)}$ |
| Perelman $\mathcal{F}$-泛函 | $\frac{\mathrm{d}\mathcal{F}}{\mathrm{d}t} = 2\int \lvert R_{ij}+\nabla_i\nabla_j f\rvert^2 e^{-f} dV$ | 揭示 Ricci 流是梯度流 |
| Perelman $\mathcal{W}$-熵 | $\frac{\mathrm{d}\mathcal{W}}{\mathrm{d}t} = 2\tau\int \lvert R_{ij}+\nabla_i\nabla_j f - \frac{1}{2\tau}g_{ij}\rvert^2 u\,dV$ | 标度不变单调量，证 $\kappa$-无局部坍缩 |
| 雪茄孤子 | $ds^2 = d\rho^2 + \tanh^2\rho\,d\theta^2$ | $\operatorname{Area}(B_\rho)\sim 2\pi\rho$，被 $\kappa$-无坍缩排除 |

---

## 自检问题

**1.** 已知 Ricci 流右端 $-2R_{ij}$ 的线性化算子领头二阶项为 $L(h)_{ij} = \Delta h_{ij} - \nabla_i(\operatorname{div} h)_j - \nabla_j(\operatorname{div} h)_i + \nabla_i\nabla_j(\operatorname{tr}_g h) + \text{低阶}$。(a) 写出其主象征 $\sigma(L)(\xi) h$ 并显式验证它作用在任意纯规范方向 $h_{ij} = \xi_i v_j + \xi_j v_i$ 上恒为零；(b) 计算 DeTurck 向量场 $W^k = g^{pq}(\Gamma_{pq}^k - \bar{\Gamma}_{pq}^k)$ 诱导的项 $\delta(\nabla_i W_j + \nabla_j W_i)$ 的领头二阶项，验证加上它后主象征化为 $-\lvert\xi\rvert^2 h_{ij}$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在任意非零余切向量 $\xi \in T_p^* M$ 处作替换 $\nabla_k \mapsto i\xi_k$（故 $\Delta = g^{kl}\nabla_k\nabla_l \mapsto -\lvert\xi\rvert^2$， $\nabla_i\nabla_j \mapsto -\xi_i\xi_j$），逐项代入得：

$$\bigl(\sigma(L)(\xi) h\bigr)_{ij} = -\lvert\xi\rvert^2 h_{ij} + \xi_i (\xi^l h_{jl}) + \xi_j (\xi^l h_{il}) - \xi_i\xi_j (\operatorname{tr}_g h).$$

现取纯规范对称张量 $h_{ij} = \xi_i v_j + \xi_j v_i$（其中 $v \in T_p^* M$ 任意）。先算两个缩并：

$$\xi^l h_{jl} = \xi^l(\xi_j v_l + \xi_l v_j) = (\xi \cdot v)\,\xi_j + \lvert\xi\rvert^2 v_j,$$

$$\operatorname{tr}_g h = g^{kl}(\xi_k v_l + \xi_l v_k) = 2(\xi \cdot v).$$

代回主象征表达式：

$$\bigl(\sigma(L)(\xi) h\bigr)_{ij} = -\lvert\xi\rvert^2(\xi_i v_j + \xi_j v_i) + \xi_i\bigl((\xi\cdot v)\xi_j + \lvert\xi\rvert^2 v_j\bigr) + \xi_j\bigl((\xi\cdot v)\xi_i + \lvert\xi\rvert^2 v_i\bigr) - 2(\xi\cdot v)\xi_i\xi_j.$$

合并同类项：$-\lvert\xi\rvert^2(\xi_i v_j + \xi_j v_i)$ 与 $+\lvert\xi\rvert^2(\xi_i v_j + \xi_j v_i)$ 相消，$2(\xi\cdot v)\xi_i\xi_j$ 与 $-2(\xi\cdot v)\xi_i\xi_j$ 相消，结果恒为零！

**(b)** 因为背景联络 $\bar{\Gamma}_{pq}^k$ 与 $g$ 无关，变分 $W^k$ 的最高阶（一阶导数）项仅来自 $g^{pq}\delta\Gamma_{pq}^k$：

$$\delta W^k = g^{pq}\cdot\frac{1}{2}g^{kl}\bigl(\nabla_p h_{ql} + \nabla_q h_{pl} - \nabla_l h_{pq}\bigr) + \text{零阶项} = g^{kl}\!\left((\operatorname{div} h)_l - \frac{1}{2}\nabla_l(\operatorname{tr}_g h)\right) + \text{零阶项}.$$

降指标得 $\delta W_j = (\operatorname{div} h)_j - \frac{1}{2}\nabla_j(\operatorname{tr}_g h) + \text{零阶项}$。于是 DeTurck 项的领头二阶变分为：

$$\delta\bigl(\nabla_i W_j + \nabla_j W_i\bigr) = \nabla_i(\operatorname{div} h)_j + \nabla_j(\operatorname{div} h)_i - \nabla_i\nabla_j(\operatorname{tr}_g h) + \text{低阶项}.$$

与 $L(h)_{ij}$ 相加后，除 $\Delta h_{ij}$ 外其余三个二阶项逐项完全抵消，主象征精确化为 $-\lvert\xi\rvert^2 h_{ij}$，对所有非零 $\xi$ 严格负定！

</details>

**2.** 从 Ricci 流 $\partial_t g_{ij} = -2R_{ij}$ 与缩并二次 Bianchi 恒等式 $\nabla^j R_{ij} = \frac{1}{2}\nabla_i R$ 出发，完整推导标量曲率演化方程 $\partial_t R = \Delta R + 2\lvert\mathrm{Ric}\rvert^2$，并由此证明：若闭 $n$ 维流形初始满足 $R_{\min}(0) \gt 0$，解必在有限时间 $T_{\max} \le \frac{n}{2 R_{\min}(0)}$ 内爆破。

<details markdown="1"><summary>点击显示答案</summary>

首先对 $R = g^{ij} R_{ij}$ 求时间导数：

$$\frac{\partial R}{\partial t} = \left(\frac{\partial g^{ij}}{\partial t}\right) R_{ij} + g^{ij}\frac{\partial R_{ij}}{\partial t}.$$

由 $g^{ik}g_{kj} = \delta^i_j$ 求导得 $\partial_t g^{ij} = -g^{ik}g^{jl}\partial_t g_{kl} = +2 R^{ij}$，故第一项为 $+2 R^{ij} R_{ij} = 2\lvert\mathrm{Ric}\rvert^2$。

对第二项，使用 Palatini 恒等式 $\partial_t R_{ij} = \nabla_k(\partial_t \Gamma_{ij}^k) - \nabla_j(\partial_t \Gamma_{ik}^k)$，代入 $h_{ij} = \partial_t g_{ij} = -2 R_{ij}$ 与 $H = \operatorname{tr}_g h = -2R$：

$$\partial_t \Gamma_{ij}^k = -g^{kl}\bigl(\nabla_i R_{jl} + \nabla_j R_{il} - \nabla_l R_{ij}\bigr), \qquad \partial_t \Gamma_{ik}^k = -\nabla_i R.$$

缩并 $g^{ij}$：

$$g^{ij}\nabla_k(\partial_t\Gamma_{ij}^k) = -\nabla^l\bigl(2\nabla^j R_{jl} - \nabla_l R\bigr), \qquad -g^{ij}\nabla_j(\partial_t\Gamma_{ik}^k) = +\nabla^i\nabla_i R = +\Delta R.$$

利用缩并二次 Bianchi 恒等式 $\nabla^j R_{jl} = \frac{1}{2}\nabla_l R$，括号内的 $2\nabla^j R_{jl} - \nabla_l R$ 竟然**恒为零**！于是 $g^{ij}\partial_t R_{ij} = \Delta R$。两项相加即得：

$$\frac{\partial R}{\partial t} = \Delta R + 2\lvert\mathrm{Ric}\rvert^2.$$

现证爆破上界：记 $\mathring{R}_{ij} = R_{ij} - \frac{R}{n}g_{ij}$，则 $\lvert\mathrm{Ric}\rvert^2 = \frac{1}{n}R^2 + \lvert\mathring{\mathrm{Ric}}\rvert^2 \ge \frac{1}{n}R^2$，故

$$\frac{\partial R}{\partial t} \ge \Delta R + \frac{2}{n} R^2.$$

设 $\rho(t) = \frac{R_{\min}(0)}{1 - \frac{2}{n}R_{\min}(0)t}$ 是 ODE $\dot{\rho} = \frac{2}{n}\rho^2$、$\rho(0) = R_{\min}(0) \gt 0$ 的精确解（定义在 $[0, T_0)$，$T_0 = \frac{n}{2R_{\min}(0)}$）。考察差函数 $w(x,t) := R(x,t) - \rho(t) + \varepsilon e^{Mt}$（对任意 $\varepsilon \gt 0$ 及大常数 $M$）。假设在 $[0, T_1]$（$T_1 \lt \min(T_{\max}, T_0)$）内 $w$ 首次在 $(x_0, t_0)$（$t_0 \gt 0$）取到零，则该点处有 $R(x_0,t_0) \lt \rho(t_0)$、$\partial_t w(x_0, t_0) \le 0$ 且 $\Delta w(x_0, t_0) = \Delta R(x_0, t_0) \ge 0$。于是：

$$0 \ge \partial_t w - \Delta w \ge \frac{2}{n}\bigl(R^2 - \rho^2\bigr) + M\varepsilon e^{Mt_0} = \left(M - \frac{2}{n}(R+\rho)\right)\varepsilon e^{Mt_0}.$$

因 $[0, T_1]$ 上 $R, \rho$ 有界，取 $M \gt \frac{2}{n}\sup(R+\rho)$ 即得右端严格为正，矛盾！令 $\varepsilon \downarrow 0$ 得 $R(x, t) \ge \rho(t)$。由于 $t \uparrow T_0$ 时 $\rho(t) \to +\infty$，光滑解不可能延拓超过 $T_0$，故 $T_{\max} \le \frac{n}{2R_{\min}(0)}$。

</details>

**3.** 验证沿 Ricci 流 $\partial_t g_{ij} = -2R_{ij}$，若光滑函数 $f$ 满足反向热方程 $\partial_t f = -\Delta f + \lvert\nabla f\rvert^2 - R$，则 $u := e^{-f}$ 精确满足共轭热方程 $\partial_t u + \Delta u - R u = 0$，且总积分 $\int_M u\,dV_g$ 随时间严格守恒。

<details markdown="1"><summary>点击显示答案</summary>

直接对 $u = e^{-f}$ 计算时间导数和 Laplacian：

$$\frac{\partial u}{\partial t} = -e^{-f}\frac{\partial f}{\partial t} = u\bigl(\Delta f - \lvert\nabla f\rvert^2 + R\bigr),$$

$$\nabla u = -e^{-f}\nabla f \implies \Delta u = \operatorname{div}(-e^{-f}\nabla f) = -e^{-f}\Delta f + e^{-f}\lvert\nabla f\rvert^2 = u\bigl(-\Delta f + \lvert\nabla f\rvert^2\bigr).$$

两式相加：

$$\frac{\partial u}{\partial t} + \Delta u - R u = u\bigl(\Delta f - \lvert\nabla f\rvert^2 + R - \Delta f + \lvert\nabla f\rvert^2 - R\bigr) = 0.$$

再验总积分守恒：利用体积元第一变分 $\partial_t(dV_g) = \frac{1}{2}g^{ij}(\partial_t g_{ij})\,dV_g = -R\,dV_g$，

$$\frac{\mathrm{d}}{\mathrm{d}t}\int_M u\,dV_g = \int_M \left(\frac{\partial u}{\partial t} - R u\right) dV_g = \int_M (-\Delta u)\,dV_g = 0$$

（最后一步为闭流形上的散度定理 $\int_M \operatorname{div}(\nabla u)\,dV_g = 0$）。这说明若 $t_1$ 时刻 $u$ 是概率密度（$u \gt 0, \int_M u\,dV_g = 1$），则向后演化到任意 $t_0 \lt t_1$ 后它依然保持为概率密度（正性由抛物强极大值原理保证）！

</details>

**4.** 对平直欧氏空间 $(\mathbb{R}^n, g_{\mathrm{eucl}})$ 与高斯函数 $f(x) = \frac{\lvert x\rvert^2}{4\tau}$（$\tau \gt 0$），验证：(a) $(g_{\mathrm{eucl}}, f)$ 满足梯度收缩孤子方程 $R_{ij} + \nabla_i\nabla_j f = \frac{1}{2\tau} g_{ij}$；(b) $u = (4\pi\tau)^{-n/2}e^{-f}$ 是归一化概率密度；(c) 直接计算其 Perelman 熵 $\mathcal{W}(g_{\mathrm{eucl}}, f, \tau) = 0$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 平直欧氏空间中 $R_{ij} = 0$、$\nabla_i = \partial_i$ 且 $g_{ij} = \delta_{ij}$。直接求导：

$$\partial_i f = \frac{x_i}{2\tau}, \qquad \nabla_i\nabla_j f = \partial_i\partial_j f = \frac{\delta_{ij}}{2\tau} = \frac{1}{2\tau} g_{ij}.$$

故 $R_{ij} + \nabla_i\nabla_j f = \frac{1}{2\tau} g_{ij}$ 严格成立（若取 $\tau(t) = T - t$，它正是 $\mathcal{W}$-熵单调公式中的驻点，且满足 $\partial_t f = \frac{\lvert x\rvert^2}{4\tau^2} = -\Delta f + \lvert\nabla f\rvert^2 - R + \frac{n}{2\tau}$！）。

**(b)** 利用一维高斯积分 $\int_{-\infty}^{\infty} e^{-x^2/(4\tau)}\,dx = \sqrt{4\pi\tau}$ 与 Fubini 定理：

$$\int_{\mathbb{R}^n} (4\pi\tau)^{-n/2} e^{-\lvert x\rvert^2/(4\tau)}\,dx = \prod_{i=1}^n \left((4\pi\tau)^{-1/2}\int_{-\infty}^{\infty} e^{-x_i^2/(4\tau)}\,dx_i\right) = 1.$$

**(c)** 此时 $u(x)$ 恰好是 $n$ 个独立同分布正态随机变量 $X_i \sim \mathcal{N}(0, 2\tau)$ 的联合概率密度（因为方差 $\sigma^2 = 2\tau$ 对应 $\frac{1}{\sqrt{2\pi\sigma^2}}e^{-x^2/(2\sigma^2)} = (4\pi\tau)^{-1/2}e^{-x^2/(4\tau)}$！），故 $\mathbb{E}[X_i^2] = 2\tau$， $\mathbb{E}[\lvert X\rvert^2] = 2n\tau$。另外 $R = 0$、$\lvert\nabla f\rvert^2 = \frac{\lvert x\rvert^2}{4\tau^2}$。直接代入 $\mathcal{W}$ 定义：

$$\mathcal{W}(g_{\mathrm{eucl}}, f, \tau) = \mathbb{E}\!\left[\tau\bigl(0 + \frac{\lvert X\rvert^2}{4\tau^2}\bigr) + \frac{\lvert X\rvert^2}{4\tau} - n\right] = \mathbb{E}\!\left[\frac{\lvert X\rvert^2}{2\tau} - n\right] = \frac{2n\tau}{2\tau} - n = 0.$$

（也可由欧氏对数 Sobolev 不等式进一步证明：平直空间上 $\mu(g_{\mathrm{eucl}}, \tau) = 0$，即高斯函数是全局极小化子！）

</details>

**5.** 对二维雪茄孤子 $ds^2 = \frac{dr^2 + r^2 d\theta^2}{1 + r^2}$：(a) 通过代换 $r = \sinh\rho$ 将其化为测地极坐标形式 $ds^2 = d\rho^2 + \tanh^2\rho\,d\theta^2$，显式算出高斯曲率 $K(\rho) = \frac{2}{\cosh^2\rho}$ 并验证它满足稳定梯度孤子方程 $R_{ij} + \nabla_i\nabla_j f = 0$（取 $f = -2\ln\cosh\rho$）；(b) 计算原点测地球面积 $\operatorname{Area}(B(0, \rho_0))$，证明它在远处存在半径 $R \to \infty$、曲率 $\lvert\mathrm{Rm}\rvert \le R^{-2}$ 而面积比 $\operatorname{Area}(B(x_0, R))/R^2 \to 0$ 的球，从而违反二维 $\kappa$-无局部坍缩。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 令 $r = \sinh\rho$（$\rho \ge 0$），则 $dr = \cosh\rho\,d\rho$ 且 $1 + r^2 = \cosh^2\rho$。代入度规：

$$ds^2 = \frac{\cosh^2\rho\,d\rho^2 + \sinh^2\rho\,d\theta^2}{\cosh^2\rho} = d\rho^2 + \tanh^2\rho\,d\theta^2.$$

对于正交翘曲度规 $ds^2 = d\rho^2 + \phi(\rho)^2 d\theta^2$，经典 Gauss 公式给出 $K = -\frac{\phi''(\rho)}{\phi(\rho)}$。对 $\phi(\rho) = \tanh\rho$ 求导：$\phi' = \operatorname{sech}^2\rho$、$\phi'' = -2\operatorname{sech}^2\rho\tanh\rho$，因此

$$K(\rho) = -\frac{-2\operatorname{sech}^2\rho\tanh\rho}{\tanh\rho} = \frac{2}{\cosh^2\rho} = \frac{2}{1 + r^2} \gt 0.$$

二维中 $R_{ij} = K g_{ij}$。取 $f(\rho) = -2\ln\cosh\rho$，则 $f'(\rho) = -2\tanh\rho$、$f''(\rho) = -2\operatorname{sech}^2\rho$。因非零 Christoffel 符号为 $\Gamma_{\theta\theta}^\rho = -\phi\phi'$ 与 $\Gamma_{\rho\theta}^\theta = \phi'/\phi$，算得 Hessian 各分量为：

$$\nabla_\rho\nabla_\rho f = f''(\rho) = -2\operatorname{sech}^2\rho = -R_{\rho\rho},$$

$$\nabla_\theta\nabla_\theta f = -\Gamma_{\theta\theta}^\rho f'(\rho) = \phi\phi' f' = -2\operatorname{sech}^2\rho\tanh^2\rho = -K\phi^2 = -R_{\theta\theta},$$

且 $\nabla_\rho\nabla_\theta f = 0 = -R_{\rho\theta}$。故 $R_{ij} + \nabla_i\nabla_j f = 0$ 处处成立！

**(b)** 面积元为 $dA = \tanh\rho\,d\rho\,d\theta$，故原点测地球面积为：

$$\operatorname{Area}\bigl(B(0, \rho_0)\bigr) = 2\pi\int_0^{\rho_0} \tanh\rho\,d\rho = 2\pi\ln(\cosh\rho_0) \le 2\pi\rho_0.$$

任取距离原点 $\rho_0 \gg 1$ 的点 $x_0$，并取半径 $R := \frac{1}{2}\rho_0$。由三角不等式，对一切 $y \in B(x_0, R)$ 都有 $\frac{1}{2}\rho_0 \le \rho(y) \le \frac{3}{2}\rho_0$。于是在 $B(x_0, R)$ 上曲率满足指数衰减上界：

$$0 \lt K(y) \le \frac{2}{\cosh^2(\rho_0/2)} \le 8 e^{-\rho_0} = 8 e^{-2R}.$$

当 $R$ 足够大时，显然 $8 e^{-2R} \le R^{-2}$（满足无坍缩检验前提 $\lvert\mathrm{Rm}\rvert \le R^{-2}$！；注：二维标量曲率或曲率算子范数与 $K$ 只差常数因子，同样指数小于 $R^{-2}$）。然而由于 $B(x_0, R) \subset B(0, 3R)$，其面积被严格压住：

$$\frac{\operatorname{Area}\bigl(B(x_0, R)\bigr)}{R^2} \le \frac{\operatorname{Area}\bigl(B(0, 3R)\bigr)}{R^2} \le \frac{6\pi R}{R^2} = \frac{6\pi}{R} \xrightarrow{\ R \to \infty\ } 0.$$

因此不存在任何正常数 $\kappa \gt 0$ 能使雪茄孤子在所有尺度上 $\kappa$-无局部坍缩！

</details>

---

## 参考

- B. Chow & D. Knopf, *The Ricci Flow: An Introduction*, AMS Mathematical Surveys and Monographs Vol. 110 (2004)（Ch. 1–4：DeTurck 技巧、极大值原理与三维正 Ricci 曲率定理）.
- P. Topping, *Lectures on the Ricci Flow*, LMS Lecture Note Series 325 (2006)（极其精炼清晰的研究生讲义，重点 Ch. 5–8：Perelman $\mathcal{F}/\mathcal{W}$-熵与无局部坍缩）.
- B. Kleiner & J. Lott, *Notes on Perelman's papers*, Geometry & Topology 12 (2008), 2587–2855, [arXiv:math/0605667](https://arxiv.org/abs/math/0605667)（Perelman 三篇原稿的标准完整补证）.
- J. Morgan & G. Tian, *Ricci Flow and the Poincaré Conjecture*, Clay Mathematics Monographs Vol. 3 (2007).
- R. S. Hamilton, *Three-manifolds with positive Ricci curvature*, J. Differential Geom. 17 (1982), 255–306.
- G. Perelman, *The entropy formula for the Ricci flow and its geometric applications* ([math/0211159](https://arxiv.org/abs/math/0211159), 2002); *Ricci flow with surgery on three-manifolds* ([math/0303109](https://arxiv.org/abs/math/0303109), 2003); *Finite extinction time for the solutions to the Ricci flow on certain three-manifolds* ([math/0307245](https://arxiv.org/abs/math/0307245), 2003).
