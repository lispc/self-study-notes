# 弦假设、热力学 Bethe Ansatz（TBA）、Yang–Yang 变分原理与量子传递矩阵

> **路线图位置**：第 6 部分（精确可解模型与量子可积系统）· 第 29 章
> **前置知识**：[第 28 章：量子可积性、Bethe Ansatz 与 Yang–Baxter 方程](28-quantum-integrability-bethe-ansatz-yang-baxter.md)、[第 7 章：微正则系综](07-microcanonical-ensemble.md)、[第 8 章：正则系综](08-canonical-ensemble.md)、[第 18 章：平衡从何而来（ETH 与 GGE）](18-origin-of-equilibrium-eth.md)、[分析与 PDE 第 8 章：对数位势、平衡测度与复零点分布](../../analysis-pde/docs/08-logarithmic-potential-equilibrium-measure-complex-zeros.md)
> **下游衔接**：[凝聚态物理第 13s 章：一维 Luttinger 液体](../../condensed-matter/docs/13s-luttinger-liquid.md)（易面无能隙 XXZ 链的低能场论极限）
> **学习目标**：理解复 Bethe 根的物理本质（多磁振子束缚态）与 Gaudin–Takahashi 弦假设；掌握易面区 $0 \lt \Delta \lt 1$ 的 Takahashi–Suzuki 连分数分类算法并能手算有理各向异性的全部允许弦种；认识 Vladimirov 与 Essler–Korepin–Schoutens 反例所揭示的“单解失效 vs 典型性成立”的半世纪核心张力；完整推导 Bethe–Takahashi 方程、Yang–Yang 熵与 TBA 非线性积分方程及其 $Y$-系统，并在无穷大温度下做精确检验；掌握 Trotter–Suzuki 映射与量子传递矩阵（QTM）绕开弦假设求精确自由能的机理；读懂 Yuguan Li 与 M. T. Batchelor（2026）如何结合融合 Plücker 恒等式、带插入的 QTM、对数位势理论与共同围道辐角原理，严格证明 XXZ 链 Gibbs 典型本征态上的弦假设。

---

**单位与模型约定**：本章沿用本书惯例，显式保留 Boltzmann 常数 $k_B$（$\beta \equiv 1/(k_B T)$，熵 $S = k_B \ln \Omega$，自由能 $F = E - T S$），并取 $\hbar = 1$。我们研究周期边界条件下链长为 $L$ 的自旋-$1/2$ XXZ 链

$$H_L = \frac{J}{2} \sum_{j=1}^L \Bigl(\sigma_j^x \sigma_{j+1}^x + \sigma_j^y \sigma_{j+1}^y + \Delta \bigl(\sigma_j^z \sigma_{j+1}^z - 1\bigr)\Bigr) - h \sum_{j=1}^L \sigma_j^z, \qquad \boldsymbol{\sigma}_{L+1} \equiv \boldsymbol{\sigma}_1.$$

其中 $J \gt 0$ 对应反铁磁耦合，$J \lt 0$ 对应铁磁耦合（记 $J_{\mathrm{FM}} \equiv -J \gt 0$）；在正则系综的 Boltzmann 权重 $e^{-\beta H_L}$ 中，交换项前的无量纲约化耦合为 $b \equiv -\beta J/2$（这与第 5 节讨论的 Li–Batchelor（2026）记号直接衔接）。所有 Bethe Ansatz 方程仅由各向异性参数 $\Delta$ 决定，与 $J$ 的符号和大小无关。

## 1. 一句话总结

**弦假设把一维 XXZ 链的复 Bethe 根归纳为规则的磁振子束缚态（Takahashi–Suzuki 弦），由此通过 Yang–Yang 熵与变分原理导出了整套热力学 Bethe Ansatz（TBA）；尽管弦假设对个别低激发解严格失效，量子传递矩阵（QTM）先绕开弦假设证实了 TBA 自由能的精确性，而 Li–Batchelor（2026）最终在 Gibbs 典型本征态的层面上，用融合 Plücker 恒等式、对数位势与共同围道辐角原理严格证明了弦假设以趋于 $1$ 的概率逐根指数成立。**

## 2. 复 Bethe 根、磁振子束缚态与弦假设（String Hypothesis）

在[第 28 章](28-quantum-integrability-bethe-ansatz-yang-baxter.md)中，我们已经把 XXZ 链在 $M$ 个下自旋扇区（总自旋 $S^z = L/2 - M$）的本征值问题归约为 Bethe Ansatz 方程（BAE）。一个显而易见的计数事实立刻暴露出复根的必要性：全 Hilbert 空间维数是 $2^L$，仅靠实数 Bethe 根远远凑不够全部本征态。本节从最简单的两下自旋问题出发，揭示复 Bethe 根的物理本质与一般规律。

### 2.1 从 $M=2$ 的 XXX 链出发：二磁振子束缚态与 $2$-弦

先考察各向同性点 $\Delta = 1$（XXX 链），其快度（rapidity）形式的 BAE 为

$$\left(\frac{\lambda_j + i/2}{\lambda_j - i/2}\right)^L = \prod_{\substack{k=1 \\ k \neq j}}^M \frac{\lambda_j - \lambda_k + i}{\lambda_j - \lambda_k - i}, \qquad j = 1, \dots, M.$$

单个磁振子的准动量 $k(\lambda)$ 由 $e^{i k(\lambda)} = \frac{\lambda + i/2}{\lambda - i/2}$ 给出，据此

$$\cos k(\lambda) = \frac{1}{2}\left(\frac{\lambda + i/2}{\lambda - i/2} + \frac{\lambda - i/2}{\lambda + i/2}\right) = 1 - \frac{1/2}{\lambda^2 + 1/4}.$$

为直观观察束缚态，先取铁磁符号 $J = -J_{\mathrm{FM}} \lt 0$（$J_{\mathrm{FM}} \gt 0$）且外场 $h = 0$，此时全上态 $\lvert\Omega\rangle = \lvert\uparrow\uparrow\cdots\uparrow\rangle$ 为能量零点（真实基态）。单磁振子激发能量为

$$E_1(k) = 2 J_{\mathrm{FM}}(1 - \cos k) = \frac{J_{\mathrm{FM}}}{\lambda^2 + 1/4} \gt 0.$$

现在考察 $M = 2$ 扇区，两个快度满足

$$\left(\frac{\lambda_1 + i/2}{\lambda_1 - i/2}\right)^L = \frac{\lambda_1 - \lambda_2 + i}{\lambda_1 - \lambda_2 - i}, \qquad \left(\frac{\lambda_2 + i/2}{\lambda_2 - i/2}\right)^L = \frac{\lambda_2 - \lambda_1 + i}{\lambda_2 - \lambda_1 - i}.$$

假设存在非实数解，且不失一般性设 $\operatorname{Im}(\lambda_1) \gt 0$。计算左边底数的模平方：

$$\left\lvert\frac{\lambda_1 + i/2}{\lambda_1 - i/2}\right\rvert^2 = \frac{(\operatorname{Re}\lambda_1)^2 + (\operatorname{Im}\lambda_1 + 1/2)^2}{(\operatorname{Re}\lambda_1)^2 + (\operatorname{Im}\lambda_1 - 1/2)^2} \gt 1.$$

因此当链长 $L \to \infty$ 时，第一个方程的左边以指数速率发散（$\sim e^{c L}$，$c \gt 0$）。为使等式成立，右边分母必须以同样快的指数速率趋于零，即

$$\lambda_1 - \lambda_2 = i + O(e^{-cL}).$$

另一方面，若 $\{\lambda_1, \lambda_2\}$ 是 BAE 的解且能量为实数，通常配对出现复共轭对 $\lambda_2 = \lambda_1^*$。联立两者即得 $\operatorname{Im}(\lambda_1) = 1/2 + O(e^{-cL})$，于是两根构成一条居于复平面垂直线上的 **$2$-弦（2-string）**：

$$\lambda_1 = x + \frac{i}{2} + \delta, \qquad \lambda_2 = x - \frac{i}{2} + \delta^*, \qquad x \in \mathbb{R},\quad \lvert\delta\rvert = O(e^{-cL}).$$

这条 $2$-弦在物理上是什么？把它的实中心 $x$ 代入总动量与总能量（忽略指数小修正 $\delta$）：

**总动量**通过望远镜相消立刻化为实数：

$$e^{iP} = e^{i(k_1 + k_2)} = \frac{\lambda_1 + i/2}{\lambda_1 - i/2}\cdot\frac{\lambda_2 + i/2}{\lambda_2 - i/2} = \frac{x + i}{x}\cdot\frac{x}{x - i} = \frac{x + i}{x - i}.$$

由此 $\cot(P/2) = x$，且 $1 - \cos P = \frac{2}{x^2 + 1} = 2\sin^2(P/2)$。

**总能量**借助部分分式 $\frac{1}{\lambda^2 + 1/4} = \frac{1}{i}\bigl(\frac{1}{\lambda - i/2} - \frac{1}{\lambda + i/2}\bigr)$ 同样发生望远镜相消：

$$E_2(P) = J_{\mathrm{FM}}\left(\frac{1}{\lambda_1^2 + 1/4} + \frac{1}{\lambda_2^2 + 1/4}\right) = \frac{J_{\mathrm{FM}}}{i}\left(\frac{1}{x} - \frac{1}{x+i} + \frac{1}{x-i} - \frac{1}{x}\right) = \frac{2 J_{\mathrm{FM}}}{x^2 + 1} = J_{\mathrm{FM}}(1 - \cos P).$$

将 $E_2(P)$ 与两个总动量同样为 $P$ 的自由散射磁振子的最低能量 $2 E_1(P/2) = 4 J_{\mathrm{FM}}\bigl(1 - \cos(P/2)\bigr)$ 作差：

$$2 E_1\!\left(\frac{P}{2}\right) - E_2(P) = 4 J_{\mathrm{FM}}\left(1 - \cos\frac{P}{2}\right) - 2 J_{\mathrm{FM}}\left(1 - \cos^2\frac{P}{2}\right) = 2 J_{\mathrm{FM}}\left(1 - \cos\frac{P}{2}\right)^2 \gt 0 \qquad \bigl(P \not\equiv 0 \pmod{2\pi}\bigr).$$

可见 $E_2(P) \lt 2 E_1(P/2)$ 严格落在两自由磁振子连续谱之下！同时，波函数振幅 $\psi(x_1, x_2) \propto e^{ik_1 x_1 + ik_2 x_2}$ 中，因 $\operatorname{Im} k_1 \lt 0$、$\operatorname{Im} k_2 = -\operatorname{Im} k_1 \gt 0$，当两下自旋间距 $x_2 - x_1 \gt 0$ 增大时，波函数按 $e^{-\kappa(x_2 - x_1)}$（$\kappa = \operatorname{Im} k_2 \gt 0$）指数衰减。这清楚表明：**$2$-弦的物理本质正是两个自旋波通过近邻铁磁相互作用束缚在一起的二磁振子束缚态（two-magnon bound state）**。

### 2.2 一般 $n$-弦结构：Gaudin–Takahashi 分类

把上述发散–零点平衡论证推广到任意长度 $n \ge 1$，便得到 **Gaudin–Takahashi 弦假设（String Hypothesis）**：在热力学极限 $L \to \infty$ 下，BAE 的几乎所有解都可以分解为若干条互不相交的复合准粒子——**弦（strings）**，每条弦由沿虚轴等距排列、共享同一实中心的复根构成（允许指数级小偏差 $\delta$）。随各向异性 $\Delta$ 所在能区不同，允许的弦谱截然不同：

**情形一：各向同性点 $\Delta = 1$（XXX 链）**

任意正整数长度 $n = 1, 2, 3, \dots$ 的 $n$-弦均被允许：

$$\lambda_{n,\alpha} = x + i\frac{n + 1 - 2\alpha}{2} + \delta_\alpha, \qquad \alpha = 1, 2, \dots, n, \quad x \in \mathbb{R}.$$

与 $2$-弦同理，沿弦内求积的望远镜相消给出 $n$-磁振子束缚态的实动量与实能量：

$$e^{i P_n(x)} = \frac{x + i n/2}{x - i n/2}, \qquad E_n(x) = \frac{J_{\mathrm{FM}}\, n}{x^2 + n^2/4} = \frac{2 J_{\mathrm{FM}}}{n}\bigl(1 - \cos P_n\bigr).$$

对于反铁磁符号 $J \gt 0$ 并计入外磁场 $h$，每条 $n$-弦相对于参考态 $\lvert\Omega\rangle$ 的裸能量（bare energy）为 $\epsilon_n^{(0)}(x) = -2\pi J a_n(x) + 2 n h$，其中 $a_n(x) \equiv \frac{1}{2\pi}\frac{n}{x^2 + n^2/4}$。

**情形二：易轴能区 $\Delta \gt 1$（有能隙反铁磁 / 铁磁相）**

令 $\Delta = \cosh t$（$t = \operatorname{arcosh}\Delta \gt 0$），在周期变量 $w_j \in \mathbb{C}/2\pi\mathbb{Z}$（实部周期 $2\pi$）下，BAE 写为

$$\left(\frac{\sin\frac{w_j + it}{2}}{\sin\frac{w_j - it}{2}}\right)^L = \prod_{k \neq j}^M \frac{\sin\frac{w_j - w_k + 2it}{2}}{\sin\frac{w_j - w_k - 2it}{2}}.$$

由于模比 $\left\lvert\frac{\sin((w+it)/2)}{\sin((w-it)/2)}\right\rvert$ 在上半平面 $\operatorname{Im} w \gt 0$ 处处严格大于 $1$ 且虚轴方向无周期限制，**任意正整数长度 $n \ge 1$ 的弦同样全部允许**：

$$w_{n,k} = x + i(n + 1 - 2k)t + \delta_k, \qquad k = 1, \dots, n, \quad x \in \mathbb{R}/2\pi\mathbb{Z}.$$

**情形三：易面能区 $0 \lt \Delta \lt 1$（无能隙相）与 Takahashi–Suzuki 连分数规则**

令 $\Delta = \cos t$（$0 \lt t \lt \pi/2$；若推广到 $-1 \lt \Delta \lt 1$ 则 $0 \lt t \lt \pi$）。此时三角函数与双曲函数互换角色，在虚部以 $2\pi i$ 为周期的带状区域 $w_j \in \mathbb{R} + i(-\pi, \pi]$ 上，BAE 变为

$$\left(\frac{\sinh\frac{w_j + it}{2}}{\sinh\frac{w_j - it}{2}}\right)^L = \prod_{k \neq j}^M \frac{\sinh\frac{w_j - w_k + 2it}{2}}{\sinh\frac{w_j - w_k - 2it}{2}}.$$

现在出现了本质新现象：**虚轴方向具有周期 $2\pi i$**！一方面，除实轴 $\operatorname{Im} w = 0$ 外，直线 $\operatorname{Im} w = \pi$ 在复共轭与模 $2\pi i$ 意义下同样自共轭，因而弦中心可取两种**宇称（parity）** $v \in \{+1, -1\}$：

$$w_k = x + i(n + 1 - 2k)t + i\frac{1 - v}{2}\pi + \delta_k \pmod{2\pi i}, \qquad k = 1, \dots, n.$$

另一方面，并非所有长度 $n$ 与宇称 $v$ 都满足波函数可归一（即弦内耦合在 $L \to \infty$ 时真正按指数束缚）。对前 $m$ 根（$1 \le m \le n - 1$）将 BAE 左边连乘，望远镜相消给出

$$\left\lvert\prod_{k=1}^m \frac{\sinh\frac{w_k + it}{2}}{\sinh\frac{w_k - it}{2}}\right\rvert^2 = \left\lvert\frac{\sinh\frac{x + i(nt + \frac{1-v}{2}\pi)}{2}}{\sinh\frac{x + i((n-2m)t + \frac{1-v}{2}\pi)}{2}}\right\rvert^2 = \frac{\cosh x - v\cos(nt)}{\cosh x - v\cos\bigl((n-2m)t\bigr)}.$$

要使上式对一切 $x \in \mathbb{R}$ 与全部 $m = 1, \dots, n - 1$ 都严格大于 $1$（从而其 $L$ 次幂指数发散，强迫分母 $\sinh\frac{w_m - w_{m+1} - 2it}{2} = \sinh\frac{\delta_m - \delta_{m+1}}{2}$ 指数趋零以锁死整条弦），充要条件是分子恒大于分母，利用和差化积即得著名的 **Takahashi–Suzuki 可容许性判据（1972）**：

$$v\,\sin(m t)\,\sin\bigl((n - m)t\bigr) \gt 0, \qquad \forall m = 1, 2, \dots, n - 1.$$

这一纯数论不等式的全部解由 $\alpha \equiv t/\pi$（记倒数 $p_0 \equiv \pi/t = 1/\alpha \gt 1$）的**连分数展开**唯一确定！具体辗转相减算法如下：

**第一步（连分数与余数序列）**：置 $p_0 = \pi/t$，$p_1 = 1$；对 $i = 1, 2, \dots$ 递归计算

$$\nu_i = \left\lfloor\frac{p_{i-1}}{p_i}\right\rfloor, \qquad p_{i+1} = p_{i-1} - \nu_i p_i,$$

直到余数 $p_{r+1} = 0$ 终止（若 $t/\pi$ 为无理数则 $r = \infty$，存在无穷多种弦；若为有理数则 $r \lt \infty$，仅有有限种弦）。于是 $p_0 = [\nu_1; \nu_2, \dots, \nu_r]$。

**第二步（辅助整数 $y_i$ 与分层边界 $m_i$）**：置 $y_{-1} = 0$，$y_0 = 1$，$m_0 = 0$，递推

$$y_i = y_{i-2} + \nu_i y_{i-1}, \qquad m_i = \sum_{k=1}^i \nu_k \qquad (i = 1, \dots, r).$$

总共有 $m_r$ 种允许弦（$j = 1, 2, \dots, m_r$）。

**第三步（弦长 $n_j$、宇称 $v_j$ 与有效距离参数 $q_j$）**：对每一层级 $i = 1, \dots, r$：

- 对层内指标 $m_{i-1} \lt j \lt m_i$：

$$n_j = y_{i-2} + (j - m_{i-1}) y_{i-1}, \qquad q_j = (-1)^{i-1}\bigl(p_{i-1} - (j - m_{i-1}) p_i\bigr);$$

- 对层边界指标 $j = m_i$：

$$n_{m_i} = y_{i-1}, \qquad q_{m_i} = (-1)^i p_i.$$

宇称则由 $v_{m_1} = -1$ 以及对一切 $j \neq m_1$ 满足

$$v_j = (-1)^{\lfloor (n_j - 1)/p_0 \rfloor}$$

给出。这里 $q_j$ 具有清晰的几何含义：它衡量该弦裸动量极点到边界 $\pi$ 的有向距离（以 $t$ 为单位），恒满足 $\pi - \bigl(n_j t + \frac{1-v_j}{2}\pi\bigr) \equiv q_j t \pmod{2\pi}$；其符号 $\sigma_j \equiv \operatorname{sgn}(q_j)$ 决定裸动量导数 $P_j'(x) = -\frac{\sin(q_j t)}{\cosh x + \cos(q_j t)}$ 的正负。此外，最后两条弦（$j = m_r - 1$ 与 $j = m_r$）被称为**终端弦（terminal strings）**，它们总满足 $n_{m_r - 1} + n_{m_r} = y_r$ 且 $q_{m_r - 1} = -q_{m_r} = (-1)^{r-1} p_r$，在 $Y$-系统末尾形成对称分叉。

**具体手算示例：有理角 $\alpha = t/\pi = 3/7$（即 $\Delta = \cos(3\pi/7)$）**

此时 $p_0 = 7/3 = 2 + \frac{1}{3} = [2; 3]$，共 $r = 2$ 层：

- 第 $1$ 层：$p_0 = 7/3,\ p_1 = 1 \implies \nu_1 = 2,\ p_2 = 1/3$；$y_1 = 0 + 2 \cdot 1 = 2$，$m_1 = 2$。
- 第 $2$ 层：$p_1 = 1,\ p_2 = 1/3 \implies \nu_2 = 3,\ p_3 = 0$；$y_2 = 1 + 3 \cdot 2 = 7$，$m_2 = 2 + 3 = 5$。

由此得到恰好 $5$ 种允许弦（$n_1, n_2, n_3, n_4, n_5 = 1, 1, 3, 5, 2$），汇总如下表（虚部高度 $\theta_{j,k}$ 均约化到 $(-\pi, \pi]$）：

| 编号 $j$ | 弦长 $n_j$ | 宇称 $v_j$ | 参数 $q_j$ | 虚部高度 $\theta_{j,k} \in (-\pi, \pi]$ | 备注 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $1$ | $1$ | $+1$ | $+4/3$ | $0$ | 正宇称实根 |
| $2$ | $1$ | $-1$ | $-1$ | $\pi$ | 负宇称 $1$-弦 |
| $3$ | $3$ | $+1$ | $-2/3$ | $-6\pi/7,\ 0,\ +6\pi/7$ | 内部 $3$-弦 |
| $4$ | $5$ | $-1$ | $-1/3$ | $-5\pi/7,\ -\pi/7,\ +\pi/7,\ +5\pi/7,\ \pi$ | 终端弦之一（$n_4 + n_5 = 7$） |
| $5$ | $2$ | $+1$ | $+1/3$ | $-3\pi/7,\ +3\pi/7$ | 终端弦之二（$q_4 = -q_5$） |

不妨检验不在表中的 $n = 4$：对 $m = 1$ 有 $\sin(3\pi/7)\sin(9\pi/7) \lt 0$，但对 $m = 2$ 有 $\sin^2(6\pi/7) \gt 0$，无论取 $v = +1$ 还是 $v = -1$ 都不可能满足可容许性判据！而表中的 $n_4 = 5$ 对全部 $m = 1, 2, 3, 4$ 均有 $\sin(mt)\sin((5-m)t) \lt 0$，因而配上 $v_4 = -1$ 恰好完全可容许。

### 2.3 弦假设为何对单个解严格失效：经典反例与半世纪张力

如果把弦假设理解为“大 $L$ 时 BAE 的**每一个**解都指数逼近某组理想弦”，那么这一命题在数学上是**严格错误**的。历史上两个经典反例彻底粉碎了这种朴素乐观：

**反例一（Vladimirov，1984）**：回到最简单的周期 XXX 链（$\Delta = 1$）与 $M = 2$ 扇区。仔细分析 $M = 2$ 的精确 BAE 就会发现，除了虚部指数趋近 $\pm 1/2$ 的常规 $2$-弦之外，还存在一类**反常复根对（anomalous / collapsed pairs）** $\lambda_{1,2} = x_L \pm i y_L$，随着 $L$ 增大其虚部不但不趋于 $1/2$，反而发散增长：

$$y_L \sim \frac{\sqrt{L}}{\pi} \xrightarrow{L \to \infty} \infty.$$

此外，当实中心靠近原点或特定量子数区域时，某些本应是 $2$-弦的复根对会在有限临界链长处“坍缩”到实轴上，分裂成两个实根！

**反例二（Essler–Korepin–Schoutens，1992）**：他们对 $L = 25, M = 2$ 的 XXX 链逐一数值求解并精确计数了全部最高权 Bethe 本征态（总数由 $SU(2)$ 表示论锁定为 $\binom{25}{2} - 25 = 275$）。理想弦假设的 Bethe–Takahashi 量子数计数公式预言其中应有 **$22$ 个 $2$-弦解**与 **$253$ 个两实根解**；但实际精确求解的结果却是 **$20$ 个非实复根对**与 **$255$ 个两实根解**——有 $2$ 对本该成弦的解“坍缩”成了实根！更一般地，随着 $L$ 增大，在 $M = 2$ 扇区坍缩掉的 $2$-弦数目按 $\sim \sqrt{L}$ 增长（占比 $\sim L^{-1/2}$），甚至在 $M \sim O(L)$ 的反铁磁低激发态中也发现了成片偏离理想弦间距的“宽对（wide pairs）”与“窄对（narrow pairs）”。

由此形成了困扰数学物理界半个多世纪的**核心张力**：
1. **逐解层面失败**：弦假设对单个 BAE 解严格不成立，甚至连按弦种分类的精确态计数都会出错；
2. **热力学层面大获全胜**：把弦假设当作出发点推导出的热力学 Bethe Ansatz（TBA），其预言的比热、磁化率、自由能与精确对角化及实验测量吻合到机器精度！

解开这一悖论的钥匙，与[第 18 章](18-origin-of-equilibrium-eth.md)探讨的统计力学基础问题如出一辙——**典型性（typicality）**！请注意，$M = 2$ 整个扇区在 $2^L$ 维全空间里只占 $\binom{L}{2}/2^L \to 0$ 的微不足道测度；类似地，那些已知的坍缩解与宽对都是极低熵的特殊态。对统计力学真正致命的问题根本不是“是否**所有** $2^L$ 个本征态都满足弦假设”，而是：**在给定温度与磁场的 Gibbs 分布下，随机抽取一个典型本征态，它的 Bethe 根是否以趋于 $1$ 的概率满足弦假设？**

我们先推导出以弦假设为地基的 TBA 理论框架，再看量子传递矩阵如何绕道验证热力学，最后在第 5 节揭晓这一半世纪难题在 2026 年迎来的严格解答。

## 3. Bethe–Takahashi 方程、Yang–Yang 熵与热力学 Bethe Ansatz（TBA）

为保持公式最透明、推导完全闭环，本节主线以各向同性 XXX 链（$\Delta = 1$）展开，随后指出易轴（$\Delta \gt 1$）与易面（$0 \lt \Delta \lt 1$）的直接推广。

### 3.1 Bethe–Takahashi 方程与弦的泡利不相容原理

假设某个 $M$-下自旋本征态的 Bethe 根恰好分解为 $M_n$ 条长度为 $n$ 的弦（$\sum_{n=1}^\infty n M_n = M$），其中心记为 $x_\alpha^{(n)}$（$\alpha = 1, \dots, M_n$）。将同一条弦 $(n, \alpha)$ 内全部 $n$ 个成员 $\lambda_{\alpha,a}^{(n)} = x_\alpha^{(n)} + i\frac{n+1-2a}{2} + \delta_{\alpha,a}$ 的 BAE 乘在一起：

**左边**发生望远镜相消，只剩两端的因子：

$$\prod_{a=1}^n \left(\frac{\lambda_{\alpha,a}^{(n)} + i/2}{\lambda_{\alpha,a}^{(n)} - i/2}\right)^L = \left(\frac{x_\alpha^{(n)} + i n/2}{x_\alpha^{(n)} - i n/2}\right)^L.$$

**右边**分为弦内因子与弦间因子两部分。对于弦内相邻两根 $(a, a+1)$，它们互为源项产生的发散/趋零因子恰好精确抵消：

$$\frac{\lambda_a - \lambda_{a+1} + i}{\lambda_a - \lambda_{a+1} - i}\cdot\frac{\lambda_{a+1} - \lambda_a + i}{\lambda_{a+1} - \lambda_a - i} = \frac{2i + \delta_a - \delta_{a+1}}{\delta_a - \delta_{a+1}}\cdot\frac{\delta_{a+1} - \delta_a}{-2i + \delta_{a+1} - \delta_a} = 1,$$

其余弦内非近邻对同理配对乘积为 $1$！因此弦内发散项全部消失，只留下不同弦 $(n,\alpha)$ 与 $(m,\beta)$ 之间的有效散射矩阵 $S_{nm}\bigl(x_\alpha^{(n)} - x_\beta^{(m)}\bigr)$：

$$\bigl(e_n(x_\alpha^{(n)})\bigr)^L = \prod_{(m,\beta) \neq (n,\alpha)} S_{nm}\bigl(x_\alpha^{(n)} - x_\beta^{(m)}\bigr), \qquad e_k(x) \equiv \frac{x + i k/2}{x - i k/2},$$

其中两弦复合散射振幅是初等相因子的乘积（约去 $e_0 \equiv 1$）：

$$S_{nm}(x) = \bigl(e_{\lvert n-m \rvert}(x)\bigr)^{1-\delta_{nm}} e_{\lvert n-m \rvert + 2}^2(x)\cdots e_{n+m-2}^2(x)\, e_{n+m}(x).$$

引进实相移函数 $\theta_k(x) \equiv 2\arctan(2x/k) \in (-\pi, \pi)$，满足 $e_k(x) = -\exp\bigl(-i\theta_k(x)\bigr)$ 与导数关系

$$a_k(x) \equiv \frac{1}{2\pi}\frac{\mathrm{d}\theta_k(x)}{\mathrm{d}x} = \frac{1}{2\pi}\frac{k}{x^2 + k^2/4}, \qquad \int_{-\infty}^\infty a_k(x)\,\mathrm{d}x = 1.$$

对中心方程两边取 $i\ln(\cdot)$，即得著名的 **Bethe–Takahashi 对数方程**：

$$L\,\theta_n\bigl(x_\alpha^{(n)}\bigr) = 2\pi I_\alpha^{(n)} + \sum_{m=1}^\infty \sum_{\beta=1}^{M_m} \Theta_{nm}\bigl(x_\alpha^{(n)} - x_\beta^{(m)}\bigr),$$

其中总散射相移为

$$\Theta_{nm}(x) = (1 - \delta_{nm})\,\theta_{\lvert n-m \rvert}(x) + 2\theta_{\lvert n-m \rvert + 2}(x) + \dots + 2\theta_{n+m-2}(x) + \theta_{n+m}(x),$$

而 **Bethe 量子数** $I_\alpha^{(n)} \in \mathbb{Z} + \frac{L - M_n + 1}{2}$ 为整数或半奇数。关键的物理性质在于：**同一种弦内任意两条弦的量子数必须互不相同（$I_\alpha^{(n)} \neq I_{\alpha'}^{(n)}$）**——否则两弦中心重合，坐标 Bethe 波函数反对称抵消而恒为零！这意味着**每一类 $n$-弦在快度空间中都像无自旋费米子一样服从泡利不相容原理**（即便原始自旋算符并不是自由费米子）。

### 3.2 热力学极限：粒子密度、空穴密度与积分约束

引入单调递增的**计数函数（counting function）**

$$z_n(x) \equiv \frac{1}{2\pi}\left[\theta_n(x) - \frac{1}{L}\sum_{m=1}^\infty \sum_{\beta=1}^{M_m} \Theta_{nm}\bigl(x - x_\beta^{(m)}\bigr)\right],$$

则每一个实解中心恰好位于 $L z_n(x_\alpha^{(n)}) = I_\alpha^{(n)}$ 处。然而，并非每一个允许的整数/半奇数量子数槽位都被某条 $n$-弦占据：未被占据的允许量子数对应一个**空穴（hole）**。

在热力学极限 $L \to \infty$ 下，对微元区间 $[x, x + \mathrm{d}x]$ 定义：
- **已占据 $n$-弦（粒子）密度** $\rho_n(x)$：区间内实际存在的 $n$-弦数目为 $L\,\rho_n(x)\,\mathrm{d}x$；
- **未占据空穴密度** $\rho_n^h(x)$：区间内空置的允许量子数数目为 $L\,\rho_n^h(x)\,\mathrm{d}x$；
- **可用槽位总密度** $T_n(x) \equiv \rho_n(x) + \rho_n^h(x)$：区间内总量子数槽位数为 $L\bigl[z_n(x + \mathrm{d}x) - z_n(x)\bigr] = L\,z_n'(x)\,\mathrm{d}x$。

将计数函数 $z_n(x)$ 中的离散求和替换为连续积分并对 $x$ 求导，便得到 TBA 的**核心线性积分约束方程**：

$$T_n(x) \equiv \rho_n(x) + \rho_n^h(x) = a_n(x) - \sum_{m=1}^\infty (A_{nm} * \rho_m)(x),$$

其中卷积记为 $(f * g)(x) \equiv \int_{-\infty}^\infty f(x - y)g(y)\,\mathrm{d}y$，对称散射核为

$$A_{nm}(x) \equiv \frac{1}{2\pi}\frac{\mathrm{d}\Theta_{nm}(x)}{\mathrm{d}x} = (1 - \delta_{nm})\,a_{\lvert n-m \rvert}(x) + 2 a_{\lvert n-m \rvert + 2}(x) + \dots + 2 a_{n+m-2}(x) + a_{n+m}(x).$$

注意 $A_{nm}(x) = A_{mn}(x) = A_{nm}(-x)$。这一方程揭示了可积相互作用的深刻几何效应：不同于自由费米气体中动量槽位密度恒为常数 $1/(2\pi)$，**此处填入一条 $m$-弦会通过相移核 $A_{nm}$ 排挤并重整化所有其他种类弦的可用槽位总密度 $T_n(x)$**（正是这种密度依赖的相空间压缩，把全相互作用多体问题编码成了自洽的“穿衣费米子”）。

### 3.3 Yang–Yang 熵（1969）

在宏观热力学层面上，给定的连续密度剖面 $\{\rho_n(x), \rho_n^h(x)\}$ 并不对应单个微观本征态，而是对应海量共享同一粗粒化分布的 Bethe 本征态。在每个小区间 $\Delta x$ 内，共有 $N_{\mathrm{slot}} = L\,T_n(x)\,\Delta x$ 个互不相同的量子数槽位，需要从中选出 $N_p = L\,\rho_n(x)\,\Delta x$ 个填入 $n$-弦（其余 $N_h = L\,\rho_n^h(x)\,\Delta x$ 个为空穴）。由泡利不相容原理，该区间内的微观态数正是二项式系数

$$\Delta\Omega_n(x) = \binom{L\,T_n(x)\,\Delta x}{L\,\rho_n(x)\,\Delta x} = \frac{\bigl(L\,T_n(x)\,\Delta x\bigr)!}{\bigl(L\,\rho_n(x)\,\Delta x\bigr)!\,\bigl(L\,\rho_n^h(x)\,\Delta x\bigr)!}.$$

参照[第 7 章](07-microcanonical-ensemble.md)的微正则 Boltzmann 熵 $S = k_B \ln\Omega$，对全部弦种与全部区间求乘积再取对数，利用 Stirling 近似 $\ln N! = N\ln N - N + O(\ln N)$ 并令 $\Delta x \to 0$，立刻得到每格点的 **Yang–Yang 熵**（杨振宁与杨振平于 1969 年针对 Lieb–Liniger 玻色气体首创，Takahashi 1971 推广至自旋链）：

$$s_{\mathrm{YY}}\bigl[\{\rho_n, \rho_n^h\}\bigr] = k_B \sum_{n=1}^\infty \int_{-\infty}^\infty \Bigl[T_n(x)\ln T_n(x) - \rho_n(x)\ln\rho_n(x) - \rho_n^h(x)\ln\rho_n^h(x)\Bigr]\,\mathrm{d}x.$$

引入二元香农熵函数 $H_{\mathrm{bin}}(p) \equiv -p\ln p - (1 - p)\ln(1 - p)$，由于 $T_n = \rho_n + \rho_n^h$，上式可以写成极为直观的“槽位密度加权二元熵”形式：

$$s_{\mathrm{YY}}\bigl[\{\rho_n, \rho_n^h\}\bigr] = k_B \sum_{n=1}^\infty \int_{-\infty}^\infty T_n(x)\,H_{\mathrm{bin}}\!\left(\frac{\rho_n(x)}{T_n(x)}\right)\mathrm{d}x.$$

### 3.4 Yang–Yang 变分原理与 TBA 非线性积分方程

在正则系综（[第 8 章](08-canonical-ensemble.md)）中，热力学极限下的配分函数由鞍点主导：

$$Z_L(\beta, h) = \sum_{\text{宏观剖面}} \exp\Bigl(-L\beta\bigl(e - h m - T s_{\mathrm{YY}}\bigr)\Bigr),$$

因此平衡态的弦密度剖面由极小化每格点自由能泛函 $f = e_{\mathrm{ex}} - h m - T s_{\mathrm{YY}}$ 决定。以全上态为能量参考（$e_0 = -h$），每格点磁化强度 $m = 1 - 2\sum_{n=1}^\infty n\int \rho_n(x)\,\mathrm{d}x$，故每格点总能量为

$$e_{\mathrm{ex}} - h m = e_0 + \sum_{n=1}^\infty \int_{-\infty}^\infty \epsilon_n^{(0)}(x)\,\rho_n(x)\,\mathrm{d}x, \qquad \epsilon_n^{(0)}(x) = -2\pi J\,a_n(x) + 2 n h.$$

定义**空穴与粒子密度比**（等价于定义**穿衣能量 dressed energy** $\varepsilon_n(x)$）：

$$\eta_n(x) \equiv \frac{\rho_n^h(x)}{\rho_n(x)} \equiv e^{\beta\,\varepsilon_n(x)}, \qquad \frac{\rho_n(x)}{T_n(x)} = \frac{1}{1 + \eta_n(x)} = \frac{1}{e^{\beta\varepsilon_n(x)} + 1}.$$

看最后那个表达式——它酷似 Fermi–Dirac 分布！区别仅在于穿衣能量 $\varepsilon_n(x)$ 并非裸能量 $\epsilon_n^{(0)}(x)$，而是需要由变分方程自洽决定。

现在严格执行泛函变分 $\delta f = 0$。将 $\{\rho_m(x)\}$ 视为独立变分函数，由积分约束 $T_n = \rho_n + \rho_n^h = a_n - \sum_m A_{nm} * \rho_m$ 可知，空穴密度变分并非独立，而是通过散射核与粒子密度变分线性耦合：

$$\delta\rho_n^h(x) = -\delta\rho_n(x) - \sum_{m=1}^\infty (A_{nm} * \delta\rho_m)(x).$$

另一方面，对 Yang–Yang 熵直接求一阶变分，利用 $\frac{\partial}{\partial\rho}\bigl[(\rho+\rho^h)\ln(\rho+\rho^h) - \rho\ln\rho - \rho^h\ln\rho^h\bigr] = \ln\frac{\rho+\rho^h}{\rho} = \ln(1 + \eta)$ 与 $\frac{\partial}{\partial\rho^h}[\cdots] = \ln(1 + \eta^{-1})$：

$$\delta s_{\mathrm{YY}} = k_B \sum_{n=1}^\infty \int_{-\infty}^\infty \Bigl[\ln\bigl(1 + \eta_n(x)\bigr)\,\delta\rho_n(x) + \ln\bigl(1 + \eta_n^{-1}(x)\bigr)\,\delta\rho_n^h(x)\Bigr]\,\mathrm{d}x.$$

把 $\delta\rho_n^h$ 代入上式：
- 对角项合并为 $\bigl[\ln(1 + \eta_n) - \ln(1 + \eta_n^{-1})\bigr]\delta\rho_n = \ln\eta_n\,\delta\rho_n$；
- 卷积项借助对称性 $A_{nm}(x - y) = A_{mn}(y - x)$ 交换积分次序并重标 $m \leftrightarrow n$，化为 $-\sum_n \int \bigl(\sum_m A_{nm} * \ln(1 + \eta_m^{-1})\bigr)\delta\rho_n\,\mathrm{d}x$。

合在一起即得 $\beta\,\delta f = \beta\,\delta(e_{\mathrm{ex}} - h m) - k_B^{-1}\delta s_{\mathrm{YY}} = 0$ 的驻点方程：

$$\sum_{n=1}^\infty \int_{-\infty}^\infty \left[\beta\,\epsilon_n^{(0)}(x) - \ln\eta_n(x) + \sum_{m=1}^\infty \bigl(A_{nm} * \ln(1 + \eta_m^{-1})\bigr)(x)\right]\delta\rho_n(x)\,\mathrm{d}x = 0.$$

由于 $\delta\rho_n(x)$ 任意独立，方括号必须逐点为零，这就导出了著名的 **热力学 Bethe Ansatz（TBA）非线性积分方程**：

$$\ln\eta_n(x) = \beta\,\epsilon_n^{(0)}(x) + \sum_{m=1}^\infty \bigl(A_{nm} * \ln(1 + \eta_m^{-1})\bigr)(x), \qquad n = 1, 2, \dots$$

顺手算出驻点处的**平衡自由能密度** $f$！把 $s_{\mathrm{YY}}$ 改写为 $k_B\sum_n \int\bigl[\rho_n\ln(1+\eta_n) + \rho_n^h\ln(1+\eta_n^{-1})\bigr]\,\mathrm{d}x$，并把 TBA 方程 $\beta\epsilon_n^{(0)} = \ln\eta_n - \sum_m A_{nm}*\ln(1+\eta_m^{-1})$ 代入 $\beta(f - e_0)$：

$$\beta(f - e_0) = \sum_{n=1}^\infty \int_{-\infty}^\infty \left[\rho_n\bigl(\ln\eta_n - \ln(1+\eta_n)\bigr) - \rho_n^h\ln(1+\eta_n^{-1}) - \ln(1+\eta_n^{-1})\sum_{m=1}^\infty (A_{nm}*\rho_m)\right]\mathrm{d}x.$$

注意到 $\ln\eta_n - \ln(1 + \eta_n) = -\ln(1 + \eta_n^{-1})$，于是三项合并为 $-\sum_n \int \bigl[\rho_n + \rho_n^h + \sum_m A_{nm}*\rho_m\bigr]\ln(1 + \eta_n^{-1})\,\mathrm{d}x$。由约束方程，方括号恰等于裸密度 $a_n(x)$！因此平衡自由能与一维压强 $P_{\mathrm{press}} = -f$ 呈现出极其简洁的闭式表达：

$$f = -h - k_B T \sum_{n=1}^\infty \int_{-\infty}^\infty a_n(x)\,\ln\bigl(1 + \eta_n^{-1}(x)\bigr)\,\mathrm{d}x.$$

对于易轴区（$\Delta \gt 1$），只需把上述公式中的积分域改为 $(-\pi, \pi]$、$a_n$ 换为双曲三角核；对于易面区（$0 \lt \Delta \lt 1$），求和仅跑遍 Takahashi–Suzuki 允许的有限（或可数）种弦，并按 $\sigma_j = \operatorname{sgn}(q_j)$ 调整约束与卷积核符号。

### 3.5 局域化 TBA 与普适 $Y$-系统

上述 TBA 方程把每一条弦与无穷多其他弦全部耦合在一起，看似难以驾驭。然而在傅里叶空间中，核矩阵 $I + A$ 的逆居然是一个**近邻三对角算符**！具体验证如下：

定义基础反卷积核 $s(x) \equiv \frac{1}{2\cosh(\pi x)}$，其傅里叶变换为 $\hat{s}(k) = \frac{1}{2\cosh(k/2)}$，而 $\hat{a}_n(k) = e^{-n\lvert k\rvert/2}$。令 $q \equiv e^{-\lvert k\rvert/2}$，直接求和可见

$$\delta_{nm} + \hat{A}_{nm}(k) = \frac{1 + q^2}{1 - q^2}\bigl(q^{\lvert n-m\rvert} - q^{n+m}\bigr), \qquad \hat{s}(k) = \frac{q}{1 + q^2}.$$

于是对任意 $n, m \ge 1$（约定 $A_{0m} \equiv 0$），三对角组合满足

$$(\delta_{nm} + \hat{A}_{nm}) - \hat{s}\bigl(\delta_{n-1,m} + \hat{A}_{n-1,m} + \delta_{n+1,m} + \hat{A}_{n+1,m}\bigr) = \delta_{nm},$$

并且作用在裸核上给出 $\hat{a}_n - \hat{s}(\hat{a}_{n-1} + \hat{a}_{n+1}) = \delta_{n,1}\hat{s}(k)$，作用在线性磁场项 $2nh$ 上恰好为零（$2nh - \frac{1}{2}[2(n-1)h + 2(n+1)h] = 0$）。

将 TBA 方程改写为 $\ln(1 + \eta_n) = \beta\epsilon_n^{(0)} + \sum_m (\delta_{nm} + A_{nm}) * \ln(1 + \eta_m^{-1})$，两边同作用 $(I + A)^{-1}$，便把无穷耦合瞬间化简为**最近邻局域化的 TBA 方程**：

$$\ln\eta_n(x) = -2\pi\beta J\,\delta_{n,1}\,s(x) + s * \Bigl[\ln\bigl(1 + \eta_{n-1}\bigr) + \ln\bigl(1 + \eta_{n+1}\bigr)\Bigr](x), \qquad n \ge 1,$$

配以边界条件 $\eta_0(x) \equiv 0$ 以及渐近条件 $\lim_{n\to\infty}\frac{\ln\eta_n(x)}{n} = 2\beta h$（磁场完全退居到 $n \to \infty$ 的边界！）。

更进一步，在傅里叶空间中 $\hat{s}^{-1}(k) = e^{k/2} + e^{-k/2}$，对应坐标空间向复平面平移 $\pm i/2$。若引入重标快度 $u \equiv 2x$（此时弦间距为 $2i$ 而非 $i$），$\hat{s}^{-1}$ 就对应平移 $u \mapsto u \pm i$。于是对局域化 TBA 方程两边施以 $s^{-1}$ 并取指数，便得到可积系统与共形场论中无处不在的普适函数方程——**$Y$-系统（$Y$-system）**：

$$\eta_n(u + i)\,\eta_n(u - i) = \bigl(1 + \eta_{n-1}(u)\bigr)\bigl(1 + \eta_{n+1}(u)\bigr), \qquad n \ge 1,\quad \eta_0 \equiv 0.$$

在低温无能隙极限（如易面区 $0 \lt \Delta \lt 1$ 或各向同性反铁磁 $\Delta = 1$），TBA 方程低能标度化出的自由能与比热 $c_V = \frac{\pi k_B^2 T}{3 v_s}$ 精确吻合中心荷 $c = 1$ 的一维共形场论与[凝聚态第 13s 章](../../condensed-matter/docs/13s-luttinger-liquid.md)的 Luttinger 液体理论。

### 3.6 无穷大温度（$\beta = 0, h = 0$）精确检验：弦分布的基准数字

检验整套 TBA 理论最犀利的试金石是**无穷大温度、零外场极限（$\beta = 0, h = 0$）**：此时所有 $2^L$ 个本征态等概率，精确热力学熵必为 $s = k_B \ln 2$。让我们看看 TBA 方程如何给出这一结果，并顺便算出各长度弦的精确占比！

置 $\beta = 0, h = 0$，驱动项消失且 $\eta_n(x) = \eta_n$ 为与 $x$ 无关的常数，$Y$-系统退化为纯代数递推：

$$\eta_n^2 = (1 + \eta_{n-1})(1 + \eta_{n+1}), \qquad n \ge 1,\quad \eta_0 = 0, \qquad \lim_{n\to\infty}\frac{\ln\eta_n}{n} = 0.$$

直接代入检验即可确认其唯一正实数解为

$$\eta_n = (n + 1)^2 - 1 = n(n + 2) \qquad (\eta_1 = 3,\ \eta_2 = 8,\ \eta_3 = 15, \dots).$$

检验：左边 $\eta_n^2 = n^2(n+2)^2$，右边 $(1 + \eta_{n-1})(1 + \eta_{n+1}) = n^2 \cdot (n+2)^2$，恒等成立！此时每类 $n$-弦的占据率（粒子/总槽位）为

$$\frac{\rho_n(x)}{T_n(x)} = \frac{1}{1 + \eta_n} = \frac{1}{(n + 1)^2}.$$

**检验一：总熵**。代入自由能公式（由于 $\beta = 0$，有 $-\beta f = s/k_B$，且 $\int a_n(x)\,\mathrm{d}x = 1$）：

$$\frac{s}{k_B} = \sum_{n=1}^\infty \ln\left(1 + \eta_n^{-1}\right) = \sum_{n=1}^\infty \ln\frac{(n+1)^2}{n(n+2)} = \lim_{N\to\infty}\ln\prod_{n=1}^N \frac{n+1}{n}\cdot\frac{n+1}{n+2} = \lim_{N\to\infty}\ln\frac{2(N+1)}{N+2} = \ln 2!$$

无穷多条磁振子束缚态弦的贡献经由望远镜连乘，丝毫不差地拼出了 $s = k_B \ln 2$！

**检验二：各类弦的精确总数与 $2$-弦的 $1/6$ 占比**。对约束方程 $\rho_n^h + \sum_m (\delta_{nm} + A_{nm}) * \rho_m = a_n$ 两边作用三对角逆算符 $(I + A)^{-1}$，化为

$$\rho_n(x) + \rho_n^h(x) - s * \bigl(\rho_{n-1}^h + \rho_{n+1}^h\bigr)(x) = \delta_{n,1}\,s(x).$$

记总弦密度 $N_n \equiv \int_{-\infty}^\infty \rho_n(x)\,\mathrm{d}x$，总空穴密度 $H_n \equiv \int_{-\infty}^\infty \rho_n^h(x)\,\mathrm{d}x = n(n+2) N_n$，总槽位密度 $T_n^{\mathrm{tot}} = (n+1)^2 N_n = \frac{(n+1)^2}{n(n+2)} H_n$。对上式全轴积分并利用 $\int s(x)\,\mathrm{d}x = 1/2$：

$$\frac{(n+1)^2}{n(n+2)} H_n - \frac{1}{2}\bigl(H_{n-1} + H_{n+1}\bigr) = \frac{1}{2}\delta_{n,1}, \qquad H_0 \equiv 0.$$

试解 $H_n = c/(n+1)$：对所有 $n \ge 2$，右边 $H_{n-1} + H_{n+1} = c\bigl(\frac{1}{n} + \frac{1}{n+2}\bigr) = \frac{2(n+1)}{n(n+2)}c = \frac{2(n+1)^2}{n(n+2)} H_n$，恒等满足！再由 $n = 1$ 方程 $\frac{4}{3}\cdot\frac{c}{2} - \frac{1}{2}\cdot\frac{c}{3} = \frac{c}{2} = \frac{1}{2}$ 定出 $c = 1$。因此，在无穷大温度、零磁场的热力学极限下，我们得到了每类 $n$-弦的精确每格点个数：

$$N_n = \int_{-\infty}^\infty \rho_n(x)\,\mathrm{d}x = \frac{H_n}{n(n+2)} = \frac{1}{n(n+1)(n+2)}.$$

立即可读出几个令人震撼的精确数字：
- **总 Bethe 根密度**：$M/L = \sum_{n=1}^\infty n N_n = \sum_{n=1}^\infty \frac{1}{(n+1)(n+2)} = \frac{1}{2}$，对应零磁化 $m = 1 - 2(M/L) = 0$；
- **实根（$1$-弦）密度**：$N_1 = 1/6$，仅占全部 Bethe 根的 $\frac{1 \cdot (1/6)}{1/2} = \frac{1}{3}$——也就是说，在典型高温态中，高达 **$2/3$ 的 Bethe 根都是复数**！
- **$2$-弦密度**：$N_2 = \int_{\mathbb{R}} \rho_2(x)\,\mathrm{d}x = \frac{1}{2 \cdot 3 \cdot 4} = \frac{1}{24}$，每条 $2$-弦含 $2$ 个复根，故 $2$-弦恰好贡献 $\frac{2 \cdot (1/24)}{1/2} = \frac{1}{6}$ 的总 Bethe 根（这一经典数值正是第 5 节 Li–Batchelor（2026）开篇 §1.1 用来直观展示典型态弦结构的基准例子）。

## 4. 量子传递矩阵（QTM / 列传递矩阵）：不依赖弦假设的精确热力学

第 3 节的 TBA 推演虽美轮美奂，却始终悬着一把达摩克利斯之剑：**整套推导自始至终假定了弦假设成立**。在弦假设尚未被证明（甚至已知存在 Vladimirov 与 Essler–Korepin–Schoutens 反例）的几十年里，物理学家迫切需要一条**完全不依赖弦假设**的独立路径来严格计算一维量子可积系统的热力学自由能。这条奇迹般的绕道，就是由 Suzuki（1985）、Suzuki–Inoue（1987）与 Klümper（1992/1993）发展成熟的**量子传递矩阵（Quantum Transfer Matrix, QTM）**方法。

### 4.1 Trotter–Suzuki 映射：从 1D 量子配分函数到 2D 非均匀六顶点模型

回顾[第 28 章](28-quantum-integrability-bethe-ansatz-yang-baxter.md)的核心结论：由满足 Yang–Baxter 方程的六顶点 $R$-矩阵构造的行传递矩阵（row-to-row transfer matrix）

$$\tau(u) \equiv \operatorname{Tr}_a \Bigl(R_{a,L}(u)\cdots R_{a,2}(u)\,R_{a,1}(u)\Bigr)$$

在 $u = 0$ 处因 $R(0) = P$（置换算符）而恰好等于右移一格的平移算符 $U$，而其一阶对数导数正比于 XXZ 链的零场哈密顿量 $H_L^{(0)}$：

$$\tau(u) = U \exp\!\Bigl(-u\,\alpha_0 H_L^{(0)} + O(u^2)\Bigr),$$

其中 $\alpha_0$ 为仅依赖各向异性与耦合 $J$ 的已知常数（在[第 28 章](28-quantum-integrability-bethe-ansatz-yang-baxter.md)记号中与 $\varphi(\eta)^{-1}$ 成正比）。

为了抵消平移算符 $U$，构造对应的**反向（左移）传递矩阵** $\bar{\tau}(u)$（由反向排列并转置/交叉的 $\tilde{R}$-矩阵给出），满足

$$\bar{\tau}(u) = U^{-1}\exp\!\Bigl(-u\,\alpha_0 H_L^{(0)} + O(u^2)\Bigr).$$

两者相乘恰好消去 $U U^{-1} = \mathbf{1}$，且一阶项相加：

$$\tau(u)\,\bar{\tau}(u) = \exp\!\Bigl(-2 u\,\alpha_0 H_L^{(0)} + O(u^2)\Bigr).$$

现在将虚时间区间 $[0, \beta]$ 等分为 $2 M_{\mathrm{Tr}}$ 个切片（$M_{\mathrm{Tr}}$ 称为 **Trotter 数**），取切片谱参数 $u_{M_{\mathrm{Tr}}} \equiv \frac{\beta}{2\alpha_0 M_{\mathrm{Tr}}}$。由于磁场项 $-h\sum_j \sigma_j^z$ 与 $H_L^{(0)}$ 对易，正则配分函数精确表示为 **Trotter–Suzuki 极限**：

$$Z_L(\beta, h) = \operatorname{Tr}_{\mathcal{H}_L}\!\left(e^{-\beta H_L}\right) = \lim_{M_{\mathrm{Tr}} \to \infty} \operatorname{Tr}_{\mathcal{H}_L}\!\left[\Bigl(\tau(u_{M_{\mathrm{Tr}}})\,\bar{\tau}(u_{M_{\mathrm{Tr}}})\Bigr)^{M_{\mathrm{Tr}}} \prod_{j=1}^L e^{\beta h \sigma_j^z}\right].$$

把矩阵乘法画成二维格点图，括号内的迹正是定义在一个 **$L \times 2 M_{\mathrm{Tr}}$ 周期环面**上的**二维经典非均匀六顶点模型**配分函数：水平方向长 $L$（真实空间），竖直方向长 $2 M_{\mathrm{Tr}}$（虚时间），奇偶行交替携带 $R(u_{M_{\mathrm{Tr}}})$ 与 $\tilde{R}(u_{M_{\mathrm{Tr}}})$，且每条竖直线顶端的周期缝合处插入一个水平磁扭转因子 $e^{\beta h \sigma_j^z}$。

### 4.2 交换行迹与列迹：90 度旋转诞生 QTM

在标准统计力学里，求这个 $L \times 2 M_{\mathrm{Tr}}$ 经典格点的配分函数时，按行相乘对应把 $2^L \times 2^L$ 的行传递矩阵 $\tau\bar{\tau}$ 连乘 $M_{\mathrm{Tr}}$ 次——链长 $L \to \infty$ 时维数 $2^L$ 爆炸，必须同时处理全部 $2^L$ 个本征态（这正是为何直接用行传递矩阵不得不求助弦假设的原因）。

QTM 的天才转折简单得令人拍案叫绝：**把二维格点旋转 $90^\circ$，改按列相乘！**

每一列（对应物理自旋链的单个格点 $j$）沿着虚时间方向串联起 $2 M_{\mathrm{Tr}}$ 个顶点并在物理指标 $j$ 上求迹，定义一个作用在 $2^{2 M_{\mathrm{Tr}}}$ 维**虚时间辅助空间** $\mathcal{V}_{2 M_{\mathrm{Tr}}} \equiv (\mathbb{C}^2)^{\otimes 2 M_{\mathrm{Tr}}}$ 上的**列传递矩阵（Quantum Transfer Matrix, QTM）**：

$$\mathcal{T}_{\mathrm{QTM}}(w) \equiv \operatorname{Tr}_j\!\Bigl(e^{\beta h \sigma_j^z}\,R_{j, 2M_{\mathrm{Tr}}}(w - u_{M_{\mathrm{Tr}}})\,\tilde{R}_{j, 2M_{\mathrm{Tr}}-1}(w + u_{M_{\mathrm{Tr}}})\cdots R_{j,2}(w - u_{M_{\mathrm{Tr}}})\,\tilde{R}_{j,1}(w + u_{M_{\mathrm{Tr}}})\Bigr).$$

于是整个 $L$ 格点一维量子链的配分函数，精确化为 QTM 的 $L$ 次幂在虚时间空间里的迹：

$$Z_L(\beta, h) = \lim_{M_{\mathrm{Tr}} \to \infty} \operatorname{Tr}_{\mathcal{V}_{2 M_{\mathrm{Tr}}}}\!\Bigl(\bigl[\mathcal{T}_{\mathrm{QTM}}(0)\bigr]^L\Bigr).$$

### 4.3 谱隙奇迹、热力学极限交换与不依赖弦假设的 TBA/NLIE

为何 $90^\circ$ 旋转彻底改变了游戏规则？奇迹来自三个紧密咬合的数学事实：

**1. 维数与物理链长 $L$ 彻底脱钩**：对任意固定 Trotter 数 $M_{\mathrm{Tr}}$，$\mathcal{T}_{\mathrm{QTM}}(0)$ 只是一个固定维数 $2^{2 M_{\mathrm{Tr}}}$ 的矩阵，空间链长 $L$ 仅仅作为它的**幂次**出现！

**2. 唯一主本征值与严格能隙**：就像[第 23 章](23-ising-model-mean-field.md)的一维经典 Ising 传递矩阵一样，对于有限温度 $\beta \lt \infty$，可以证明 $\mathcal{T}_{\mathrm{QTM}}(0)$ 存在一个**唯一的、严格大于其余一切本征值模长的主本征值** $\Lambda_{\max}^{\mathrm{QTM}}(0)$，并且它与次大本征值 $\Lambda_2^{\mathrm{QTM}}(0)$ 之间存在**在 $M_{\mathrm{Tr}} \to \infty$ 极限下依然严格为正的能隙**（实际上，主次本征值之比的对数恰好给出该温度下量子自旋链的有限热关联长度 $\xi(\beta)^{-1} = -\lim_{M_{\mathrm{Tr}}\to\infty}\ln\lvert\Lambda_2^{\mathrm{QTM}}(0)/\Lambda_{\max}^{\mathrm{QTM}}(0)\rvert \gt 0$）！

**3. 极限可交换性（Suzuki 1985）**：由于该严格谱隙的存在，热力学极限 $L \to \infty$ 与 Trotter 极限 $M_{\mathrm{Tr}} \to \infty$ **严格可交换**！于是在取 $L \to \infty$ 时，其余 $2^{2 M_{\mathrm{Tr}}} - 1$ 个次主导本征值全部按指数消灭，每格点自由能被**唯一一个主本征值**锁死：

$$-\beta f = \lim_{L \to \infty}\frac{1}{L}\ln Z_L(\beta, h) = \lim_{M_{\mathrm{Tr}} \to \infty} \ln \Lambda_{\max}^{\mathrm{QTM}}(0).$$

**我们根本不需要知道物理哈密顿量 $H_L$ 的全部 $2^L$ 个本征态，只需解出 $\mathcal{T}_{\mathrm{QTM}}(w)$ 的那一个主本征态！**

更美妙的是，由于构成 $\mathcal{T}_{\mathrm{QTM}}(w)$ 的 $R$ 与 $\tilde{R}$ 同样满足 Yang–Baxter 方程，不同谱参数的 QTM 彼此对易（$\bigl[\mathcal{T}_{\mathrm{QTM}}(w), \mathcal{T}_{\mathrm{QTM}}(w')\bigr] = 0$），且 $\mathcal{T}_{\mathrm{QTM}}(w)$ 本身完美服从代数 Bethe Ansatz、Baxter $T$–$Q$ 方程以及融合 $T$-系统与 $Y$-系统！由此分出两条无需弦假设的严格通路：

- **通路 A（Klümper / Destri–de Vega 非线性积分方程，NLIE）**：QTM 主本征态的 $M_{\mathrm{Tr}}$ 个 Bethe 根全部干净地排布在复平面的一条简单闭合围道内（完全不涉及复弦分类！）。利用辅助函数 $\mathfrak{a}(w)$ 与 Cauchy 积分定理，在直接取 $M_{\mathrm{Tr}} \to \infty$ 解析极限后，只需解 **$1$ 个复函数（或 $2$ 个实函数）的有限维非线性积分方程**，即可把任意温度下的自由能与关联长度算到任意精度；
- **通路 B（QTM 融合 $Y$-系统直接导出 TBA）**：对 QTM 的融合传递矩阵族 $\mathcal{T}_n^{\mathrm{QTM}}(w)$ 构造 $Y$-函数 $Y_n^{\mathrm{QTM}}(w) \equiv \frac{\mathcal{T}_{n-1}^{\mathrm{QTM}}(w)\,\mathcal{T}_{n+1}^{\mathrm{QTM}}(w)}{\phi_-(w)\phi_+(w)}$，利用其在实轴附近带状区域的已知零点与极点解析结构做傅里叶/积分变换，并取 $M_{\mathrm{Tr}} \to \infty$，**不作任何弦假设就严格推导出与第 3 节一模一样的 TBA 方程与自由能公式**！

| 对比维度 | 传统 TBA（基于弦假设） | 量子传递矩阵（QTM） |
| :--- | :--- | :--- |
| 求解对象 | 物理行传递矩阵 $\tau(u)$ 的全部 $2^L$ 个本征态 | 虚时列传递矩阵 $\mathcal{T}_{\mathrm{QTM}}(w)$ 的**唯一**主本征态 |
| 是否依赖弦假设 | 依赖（假定几乎所有本征态按 TS 弦分类） | **完全不依赖** |
| 自由能表达式 | 无穷（或有限）组耦合 TBA 积分方程 | 仅需 $1$–$2$ 个 NLIE 或 QTM 融合 $Y$-系统 |
| 能否直接给出单个物理本征态的 Bethe 根结构 | 若弦假设成立则给出根的宏观分布 | **不能直接给出**（迹已把物理本征态求平均消掉了） |

至此，20 世纪末的局势一目了然：QTM 彻底坐实了 **TBA 算出的自由能是 100% 严格的**；但因为 QTM 绕开了物理哈密顿量的本征态，**物理本征态的 Bethe 根究竟是不是真的排成了 Takahashi–Suzuki 弦**，依然是一道横亘在数学物理面前的终极鸿沟。

## 5. 前沿收束：Li–Batchelor（2026）如何严格证明 XXZ 典型本征态的弦假设？

2026 年，Yuguan Li 与 Murray T. Batchelor（`arXiv:2612.46352`）终于跨越了这道半世纪鸿沟：他们在严格数学意义上证明，**对于 XXZ 自旋链在任意有限温度正则 Gibbs 系综（及固定磁化扇区）下的典型本征态，Takahashi–Suzuki 弦假设以趋于 $1$ 的概率逐根指数成立**。

这一证明之所以精彩绝伦，在于它把我们此前几章学过的四大核心武器——[第 28 章](28-quantum-integrability-bethe-ansatz-yang-baxter.md)的融合传递矩阵与 Plücker 恒等式、本章第 4 节的 QTM、本章第 3 节的 TBA 与 Yang–Yang 变分原理、以及[分析与 PDE 第 8 章](../../analysis-pde/docs/08-logarithmic-potential-equilibrium-measure-complex-zeros.md)的对数位势理论与辐角原理——无缝咬合成一套环环相扣的四步战略。

### 5.1 第一步：把单个本征态的 Bethe 根编码进融合算符本征值

QTM 之所以看不见单个本征态的根，是因为它只算了热力学配分函数 $\operatorname{Tr}(e^{-\beta H_L})$，把所有本征态混在一起求了迹。要窥探单个本征态 $\lvert\Psi\rangle$ 的 Bethe 根，同时又要能借用 QTM 计算 Gibbs 平均，必须找到一族**既与 $H_L$ 对易、又能把单个本征态的 $Q$-多项式（从而其全部 Bethe 根）完整编码进本征值里的算符**。

这正是[第 28 章](28-quantum-integrability-bethe-ansatz-yang-baxter.md)引入的**融合传递矩阵（fused transfer matrices）** $F_{ij}$！由量子 Wronskian 构造可知，$F_{ij}$ 既属于行传递矩阵的对易族（因而与 $H_L$ 共享同一组 Bethe 本征态 $\lvert\Psi\rangle$），又满足精确的二次**融合 Plücker 恒等式**（Hirota 双线性方程 / 量子 $T$-系统的代数化身）：

$$F_{0D}\,F_{1,D+1} = \varpi_0\,\varpi_D + F_{1D}\,F_{0,D+1},$$

其中 $\varpi_0, \varpi_D$ 是仅由链长 $L$ 与谱参数决定的已知标量函数（不含 Bethe 根）。这一步的妙处在于：**把高度非线性、难以直接求系综平均的离散代数方程（BAE），翻译成了对易算符之间的精确代数恒等式**。对任意单个本征态 $\lvert\Psi\rangle$，只要控制住 $F_{ij}$ 在该态上的本征值，就等价于抓住了该态的 $Q(w)$ 函数！

### 5.2 第二步：Gibbs 均方收缩 + 带插入算符的 QTM 接轨

接下来，Li–Batchelor 在固定下自旋数 $M$（磁化扇区）与约化耦合 $b = -\beta J/2$ 的 Gibbs 分布 $\mathbb{E}_M[\cdot]$ 下，把融合 Plücker 恒等式改写成比值形式，并证明其“误差项”在典型本征态上按链长 $L$ **指数级收缩**：

$$\mathbb{E}_M\!\left[\left\lvert\frac{F_{0D}\,F_{1,D+1}}{\varpi_0\,\varpi_D} - 1\right\rvert\right] \le C\,e^{-\gamma L} \qquad (C, \gamma \gt 0).$$

凭什么能在**不假设弦假设**的前提下严格算出 $\mathbb{E}_M\bigl[\lvert F_{0D}F_{1,D+1}/(\varpi_0\varpi_D) - 1\rvert\bigr]$（或相应的 $L^2$ 矩）？答案正是**带算符插入的量子传递矩阵（QTM with operator insertions）**！

在二维 $L \times 2M_{\mathrm{Tr}}$ 格点表示中，往 $\operatorname{Tr}\bigl(e^{-\beta H_L} \cdots\bigr)$ 里插入有限个行融合传递矩阵 $F_{ij}$，相当于在虚时间环面上额外塞入有限几行融合顶点——旋转 $90^\circ$ 后，它只是在列传递矩阵 $\mathcal{T}_{\mathrm{QTM}}$ 上多叠了有限个辅助空间维度，**完全不破坏 QTM 的唯一主本征值与严格谱隙**！由此产生的双重大收获是：
1. 由带插入 QTM 的主本征值与 Markov 不等式，严格证明了**单个典型本征态的融合本征值 $F_{ij}\lvert_\Psi$ 高度集中在 TBA 解所预言的确定性函数附近**；
2. 同步严格导出了固定扇区的 TBA 方程与 Yang–Yang 变分原理，首次把“QTM 只管自由能”推进到了“QTM 管住典型本征态的全部融合本征值”！

### 5.3 第三步：对数位势理论还原各水平线上的根密度

有了典型本征态上 $F_{ij}\lvert_\Psi$ 的精确渐近行为，如何反解出 Bethe 根 $\{w_k\}_{k=1}^M$ 在复平面上的分布？此时[分析与 PDE 第 8 章](../../analysis-pde/docs/08-logarithmic-potential-equilibrium-measure-complex-zeros.md)的**对数位势理论**登场！

对给定本征态 $\lvert\Psi\rangle$，其经验 Bethe 根测度 $\mu_L \equiv \frac{1}{L}\sum_{k=1}^M \delta_{w_k}$ 生成一个次调和对数位势 $V_L(w) = \frac{1}{L}\ln\lvert Q(w)\rvert$（除去平滑背景因子后满足分布意义下的二维 Poisson 方程 $\Delta_w V_L = 2\pi \mu_L$）。从第二步对融合算符本征值的控制出发，可以得到极限对数位势 $V(w)$ 在沿虚轴平移 $\pm\eta$ 时的精确差分恒等式：

$$V(2u_j - \eta) - V(2u_i + \eta) = I_{j-i}(x, y),$$

其中右端 $I_{j-i}(x, y)$ 由 TBA 解显式给定。依据分布 Poisson 方程 $\Delta_w V = 2\pi\mu$（见[分析与 PDE 第 8 章](../../analysis-pde/docs/08-logarithmic-potential-equilibrium-measure-complex-zeros.md)的跳变公式），在无体电荷的带状解析区域之间，**位势 $V$ 跨过水平线 $\operatorname{Im} w = \theta$ 时的法向（竖直）导数跳变 $\frac{1}{2\pi}\bigl[\partial_y V(x, \theta^+) - \partial_y V(x, \theta^-)\bigr]$ 正是该水平线上的线性根密度**！

逐一读取这些法向导数跳变，就严格锁定了典型本征态的经验测度极限：$\mu_L$ 弱收敛到完全支撑在 Takahashi–Suzuki 允许高度 $\theta_{j,k}$ 上的极限测度 $\mu_{\mathrm{TS}}$，且每条水平线上的极限密度精准等于所有经过该高度的 TBA 弦密度之和 $\sum_{(j,k):\,\theta_{j,k}=\theta} \rho_j(x)$！

### 5.4 第四步：共同围道上的辐角原理实现逐根指数匹配

做到第三步，是否已经证明了弦假设？**绝对还没有！这里隐藏着一个极易被误判的致命陷阱。**

**弱收敛不等于逐根成弦！** 考虑一个极简反例：设理想 $2$-弦应成对分布在两条水平线 $\operatorname{Im} w = \pm 1/2$ 上，密度同为区间 $[0, 1]$ 上的均匀分布。现在构造如下“横向错位半格”的点集：

$$w_m^+ = \frac{m}{L} + \frac{i}{2}, \qquad w_m^- = \frac{m + 1/2}{L} - \frac{i}{2}, \qquad m = 0, 1, \dots, L - 1.$$

容易验证，当 $L \to \infty$ 时，这套点集的经验测度 $\mu_L$ **精确弱收敛**到理想 $2$-弦的极限测度！然而，上排任意一根 $w_m^+$ 与下排任意一根 $w_{m'}^-$ 的实部之差都至少为 $\frac{1}{2L}$，因此无论如何选取公共中心 $x$，每一对的偏差至少达到 $\frac{1}{4L}$——不仅没有指数级贴合 $O(e^{-cL})$，连 $o(1/L)$ 都做不到！更糟糕的是，即便没有系统性错位，弱收敛也完全允许不同根的水平位置在 $O(1/L)$ 尺度上随机打乱。

**Li–Batchelor 如何克服这一陷阱？** 答案是把弱收敛升级为**共同围道上的精细辐角原理（joint-contour argument principle）**：

1. 在复平面上构造一族细密覆盖弦中心区域的小围道 $\Gamma$；
2. 利用第二步中 $F_{ij}$ 与 $Q$-函数平移乘积之间的精确恒等式（带有指数小误差 $O(e^{-\gamma L})$），**在同一条共同围道 $\Gamma$ 上同时对多组竖直平移后的 $Q(w + i\theta_{j,k})$ 计算对数导数环路积分** $\frac{1}{2\pi i}\oint_\Gamma \frac{Q'(w+i\theta)}{Q(w+i\theta)}\,\mathrm{d}w$；
3. 由于平移后的 $Q$ 之比被融合恒等式锁死到指数精度，只要某个微小盒子里出现了一颗位于高度 $\theta_{j,1}$ 的根，共同围道上的辐角变化（整数零点计数）就**被迫**在正下方其余所有高度 $\theta_{j,2}, \dots, \theta_{j,n_j}$ 的**同一极小水平窗口内**精确匹配出同样数目的零点，绝不允许横向错位 $1/(2L)$！再结合 BAE 本身对孤立候选弦的压缩估计，把横向与纵向偏差一举压到指数级小！

由此得到 Li–Batchelor（2026）的主定理（物理表述）：

> **XXZ 链典型本征态上的弦假设定理（Li–Batchelor, 2026）**：在固定温度（约化耦合 $b = -\beta J/2$）与磁化扇区（或外磁场）的正则 Gibbs 分布下，随着链长 $L \to \infty$，以趋于 $1$ 的 Gibbs 概率，随机抽取的 XXZ 链能量本征态的 Bethe 根可以分解为互不相交的 Takahashi–Suzuki 弦：
> 1. 这些弦覆盖除至多 $o(L)$ 个例外根之外的全部 Bethe 根，且每条弦的内部偏离均满足 $\lvert\delta\rvert \le e^{-h_L}$（其中 $h_L \to \infty$）；
> 2. 若允许丢弃任意固定小比例 $\varepsilon L$（$\varepsilon \gt 0$）的边缘/非典型根，则其余全部弦的偏离满足严格的**指数衰减界** $\lvert\delta\rvert \le e^{-c_\varepsilon L}$（$c_\varepsilon \gt 0$）；
> 3. 各类弦的经验中心密度以高概率收敛到 TBA 变分方程的唯一解 $\rho_j(x)$。

这一里程碑式的定理在半个多世纪后终于把两端的拼图严丝合缝地扣在了一起：Vladimirov 与 Essler–Korepin–Schoutens 的反例确实存在，但它们在 Gibbs 测度下只占据指数级消失的非典型角落；而在绝大多数承载热力学的典型本征态上，Gaudin、Takahashi 与 Yang–Yang 的直觉完全是数学真理！

最后值得指出当前仍敞开的**前沿问题**：上述严格证明针对的是由单个守恒量 $H_L$（及 $S^z$）定义的**热平衡 Gibbs 系综**。然而正如[第 18 章](18-origin-of-equilibrium-eth.md)所强调的，一维 XXZ 链是可积系统，不满足本征态热化假说（ETH），孤立量子淬火后的长期稳态并不落入 Gibbs 态，而是弛豫到包含无穷多个局域与准局域守恒荷 $Q_k$ 的**广义 Gibbs 系综（Generalized Gibbs Ensemble, GGE）** $\rho_{\mathrm{GGE}} \propto \exp\bigl(-\sum_k \beta_k Q_k\bigr)$。如何将带插入的 QTM 与融合收缩机制推广到一般 GGE（甚至广义流体力学 GHD 的局域平衡态）以严格证明 GGE 典型本征态上的弦假设，仍是量子可积系统最激动人心的开放前沿之一。

## 小结

1. **物理图像（弦 = 磁振子束缚态）**：在 $L \to \infty$ 下，复 Bethe 根为平衡 BAE 左边的指数发散必须沿虚轴成串排列，构成 $n$-磁振子束缚态。在 $\Delta = 1$ 与 $\Delta \gt 1$ 时任意正整数弦长均允许；在易面区 $0 \lt \Delta \lt 1$，因虚部 $2\pi i$ 周期限制，允许的弦长 $n_j$、宇称 $v_j$ 与有效距离参数 $q_j$ 由 $p_0 = \pi/\arccos\Delta$ 的 **Takahashi–Suzuki 连分数算法**严格确定。
2. **反例与典型性张力**：Vladimirov（1984）的反常发散复对与 Essler–Korepin–Schoutens（1992）在 $L = 25, M = 2$ 发现的 $20$ vs $22$ 弦坍缩证明弦假设对单个解严格不成立；真正正确的统计物理命题是“弦假设在 Gibbs 典型本征态上以概率 $1$ 成立”。
3. **TBA 与 Yang–Yang 变分原理**：将弦中心视作服从泡利不相容的穿衣费米子，由 Bethe–Takahashi 积分约束 $T_n = a_n - \sum_m A_{nm} * \rho_m$ 与 Yang–Yang 熵 $s_{\mathrm{YY}} = k_B \sum_n \int T_n H_{\mathrm{bin}}(\rho_n/T_n)\,\mathrm{d}x$ 极小化自由能，导出 TBA 方程 $\ln\eta_n = \beta\epsilon_n^{(0)} + \sum_m A_{nm}*\ln(1+\eta_m^{-1})$ 与普适 $Y$-系统。无穷大温度下 $\eta_n = n(n+2)$ 精确再现 $s = k_B\ln 2$ 与 $2$-弦占比 $1/6$。
4. **量子传递矩阵（QTM）**：借助 Trotter–Suzuki 映射将 1D 量子链变为 $L \times 2M_{\mathrm{Tr}}$ 二维六顶点模型并旋转 $90^\circ$，用虚时列传递矩阵 $\mathcal{T}_{\mathrm{QTM}}$ 的唯一有隙主本征值直接给出精确自由能 $-\beta f = \lim \ln\Lambda_{\max}^{\mathrm{QTM}}$，完全绕开弦假设验证了 TBA 热力学。
5. **Li–Batchelor（2026）四步证明**：融合传递矩阵与 Plücker 恒等式（编码单态根）$\to$ 带插入的 QTM 与 Gibbs 均方指数收缩（锁定典型态融合本征值与 TBA）$\to$ 对数位势法向导数跳变（定出各 TS 水平线根密度）$\to$ 共同围道辐角原理（克服弱收敛允许横向错位的缺陷，实现逐根指数匹配）。

## 自检问题

1. **二磁振子束缚态的色散与束缚能**：考虑铁磁各向同性 XXX 链（$\Delta = 1$，$J_{\mathrm{FM}} = -J \gt 0$，$h = 0$），单磁振子动量与能量为 $e^{ik} = \frac{\lambda + i/2}{\lambda - i/2}$ 与 $E_1(k) = 2 J_{\mathrm{FM}}(1 - \cos k) = \frac{J_{\mathrm{FM}}}{\lambda^2 + 1/4}$。对 $M = 2$ 的理想 $2$-弦 $\lambda_{1,2} = x \pm i/2$（$x \in \mathbb{R}$），计算总动量 $P = k_1 + k_2$ 与总能量 $E_2(P)$，并证明对所有 $P \not\equiv 0 \pmod{2\pi}$ 均有 $E_2(P) \lt 2 E_1(P/2)$，求出束缚能 $E_b(P) \equiv 2 E_1(P/2) - E_2(P)$ 的显式表达式。

<details markdown="1">
<summary>点击显示答案</summary>

先计算总动量 $P = k_1 + k_2$：

$$e^{iP} = e^{ik_1} e^{ik_2} = \frac{(x + i/2) + i/2}{(x + i/2) - i/2}\cdot\frac{(x - i/2) + i/2}{(x - i/2) - i/2} = \frac{x + i}{x}\cdot\frac{x}{x - i} = \frac{x + i}{x - i}.$$

由于分子分母互为复共轭，$\lvert e^{iP}\rvert = 1$，故总动量 $P \in (-\pi, \pi]$ 严格为实数。据此计算 $\cos P$：

$$\cos P = \frac{1}{2}\left(\frac{x + i}{x - i} + \frac{x - i}{x + i}\right) = \frac{x^2 - 1}{x^2 + 1} = 1 - \frac{2}{x^2 + 1} \implies \frac{2}{x^2 + 1} = 1 - \cos P = 2\sin^2\frac{P}{2}.$$

再计算总能量 $E_2(P) = E_1(\lambda_1) + E_1(\lambda_2)$。利用部分分式分解 $\frac{1}{\lambda^2 + 1/4} = \frac{1}{i}\left(\frac{1}{\lambda - i/2} - \frac{1}{\lambda + i/2}\right)$，代入 $\lambda_1 = x + i/2$ 与 $\lambda_2 = x - i/2$：

$$E_2(P) = \frac{J_{\mathrm{FM}}}{i}\left[\left(\frac{1}{x} - \frac{1}{x + i}\right) + \left(\frac{1}{x - i} - \frac{1}{x}\right)\right] = \frac{J_{\mathrm{FM}}}{i}\left(\frac{1}{x - i} - \frac{1}{x + i}\right) = \frac{2 J_{\mathrm{FM}}}{x^2 + 1}.$$

结合上面的动量关系即得 $2$-弦的精确色散关系：

$$E_2(P) = J_{\mathrm{FM}}(1 - \cos P) = 2 J_{\mathrm{FM}}\sin^2\frac{P}{2}.$$

另一方面，两个总动量为 $P$ 的自由磁振子（$k_1 + k_2 = P$）的总能量为 $E_1(k_1) + E_1(P - k_1) = 4 J_{\mathrm{FM}}\bigl(1 - \cos\frac{P}{2}\cos(k_1 - \frac{P}{2})\bigr)$，其连续谱下界在 $k_1 = k_2 = P/2$ 处取到，等于

$$2 E_1\!\left(\frac{P}{2}\right) = 4 J_{\mathrm{FM}}\left(1 - \cos\frac{P}{2}\right).$$

两者作差得束缚能（利用 $1 - \cos P = 2\sin^2\frac{P}{2} = 2\bigl(1 - \cos^2\frac{P}{2}\bigr)$）：

$$E_b(P) = 2 E_1\!\left(\frac{P}{2}\right) - E_2(P) = 4 J_{\mathrm{FM}}\left(1 - \cos\frac{P}{2}\right) - 2 J_{\mathrm{FM}}\left(1 - \cos\frac{P}{2}\right)\left(1 + \cos\frac{P}{2}\right) = 2 J_{\mathrm{FM}}\left(1 - \cos\frac{P}{2}\right)^2 = 8 J_{\mathrm{FM}}\sin^4\frac{P}{4}.$$

只要 $P \not\equiv 0 \pmod{2\pi}$，便有 $1 - \cos(P/2) \gt 0$，因此 $E_b(P) \gt 0$ 严格成立，即 $E_2(P) \lt 2 E_1(P/2)$，证实 $2$-弦确实是位于两磁振子散射连续谱之下的稳定束缚态。

</details>

2. **易面区 Takahashi–Suzuki 弦分类手算**：按第 2.2 节的 Takahashi–Suzuki 连分数规则，亲自手算易面有理各向异性角 $\alpha = t/\pi = 2/5$（$\Delta = \cos(2\pi/5)$）的全部允许弦长 $n_j$、有效距离参数 $q_j$、宇称 $v_j$ 与虚部高度 $\theta_{j,k} \in (-\pi, \pi]$，逐一用可容许性判据 $v\sin(mt)\sin((n-m)t) \gt 0$ 验算，并与正文中 $\alpha = 3/7$ 的结果对照（指出终端弦的共同规律）。

<details markdown="1">
<summary>点击显示答案</summary>

对 $\alpha = t/\pi = 2/5$，置 $p_0 = \pi/t = 5/2 = 2 + \frac{1}{2} = [2; 2]$，$p_1 = 1$，辗转相减分两层（$r = 2$）：

**第一步（连分数与辅助数列）**：
- 第 $1$ 层：$\nu_1 = \lfloor (5/2)/1 \rfloor = 2$，$p_2 = 5/2 - 2(1) = 1/2$；$y_1 = y_{-1} + \nu_1 y_0 = 0 + 2(1) = 2$，$m_1 = 2$。
- 第 $2$ 层：$\nu_2 = \lfloor 1/(1/2) \rfloor = 2$，$p_3 = 1 - 2(1/2) = 0$（终止）；$y_2 = y_0 + \nu_2 y_1 = 1 + 2(2) = 5$，$m_2 = 2 + 2 = 4$。

故共有 $m_2 = 4$ 种允许弦（$j = 1, 2, 3, 4$）：

**第二步（逐一计算 $n_j, q_j, v_j$ 与 $\theta_{j,k}$）**：

1. **$j = 1$**（第 $1$ 层内部，$0 \lt 1 \lt 2$）：
   $n_1 = y_{-1} + 1 \cdot y_0 = 1$；$q_1 = +(p_0 - 1\cdot p_1) = 5/2 - 1 = +3/2$；$v_1 = (-1)^{\lfloor 0 \rfloor} = +1$。
   虚部高度：$\theta_{1,1} = 0$。

2. **$j = 2 = m_1$**（第 $1$ 层边界）：
   $n_2 = y_0 = 1$；$q_2 = (-1)^1 p_1 = -1$；$v_2 = -1$。
   虚部高度：$\theta_{2,1} = \pi$。

3. **$j = 3$**（第 $2$ 层内部，$2 \lt 3 \lt 4$）：
   $n_3 = y_0 + (3 - 2) y_1 = 1 + 2 = 3$；$q_3 = (-1)^{2-1}(p_1 - 1\cdot p_2) = -(1 - 1/2) = -1/2$；$v_3 = (-1)^{\lfloor (3-1)/(5/2) \rfloor} = (-1)^{\lfloor 4/5 \rfloor} = +1$。
   虚部高度 $\theta_{3,k} = (4 - 2k)\frac{2\pi}{5}$：$k=1,2,3$ 给出 $+4\pi/5,\ 0,\ -4\pi/5$。

4. **$j = 4 = m_2$**（第 $2$ 层边界）：
   $n_4 = y_1 = 2$；$q_4 = (-1)^2 p_2 = +1/2$；$v_4 = (-1)^{\lfloor (2-1)/(5/2) \rfloor} = (-1)^0 = +1$。
   虚部高度 $\theta_{4,k} = (3 - 2k)\frac{2\pi}{5}$：$k=1,2$ 给出 $+2\pi/5,\ -2\pi/5$。

**第三步（可容许性判据检验）**：
- $n_1 = 1, n_2 = 1$：无 $1 \le m \le n - 1$ 约束，恒成立。
- $n_3 = 3, v_3 = +1$：$m = 1, 2$ 均给出 $v_3 \sin(2\pi/5)\sin(4\pi/5) \gt 0$（两角均在 $(0,\pi)$ 内），成立！
- $n_4 = 2, v_4 = +1$：$m = 1$ 给出 $v_4 \sin^2(2\pi/5) \gt 0$，成立！
- 反观不在表中的 $n = 4$：$m = 1$ 给 $\sin(2\pi/5)\sin(6\pi/5) \lt 0$，但 $m = 2$ 给 $\sin^2(4\pi/5) \gt 0$，正负冲突故被禁止。
- 同时验证几何距离关系 $\pi - (n_j t + \frac{1-v_j}{2}\pi) \equiv q_j t \pmod{2\pi}$：$j=1$ 为 $\pi - 2\pi/5 = 3\pi/5 = q_1 t$；$j=2$ 为 $\pi - (2\pi/5 + \pi) = -2\pi/5 = q_2 t$；$j=3$ 为 $\pi - 6\pi/5 = -\pi/5 = q_3 t$；$j=4$ 为 $\pi - 4\pi/5 = +\pi/5 = q_4 t$，全部精确吻合。

**与 $\alpha = 3/7$ 对照**：
- $\alpha = 2/5$（分母 $y_2 = 5$）的弦长序列为 $(1, 1, 3, 2)$，终端弦为 $j = 3, 4$，满足 $n_3 + n_4 = 3 + 2 = 5 = y_2$ 且 $q_3 = -q_4 = -1/2$；
- $\alpha = 3/7$（分母 $y_2 = 7$）的弦长序列为 $(1, 1, 3, 5, 2)$，终端弦为 $j = 4, 5$，满足 $n_4 + n_5 = 5 + 2 = 7 = y_2$ 且 $q_4 = -q_5 = -1/3$。
两者均体现统一结构：最后两条终端弦长度之和恒等于有理角分母 $y_r$，有效距离参数互为相反数（$q_{m_r - 1} = -q_{m_r}$），因而在零场下具有相反的裸能量并在 $Y$-系统末尾形成对称分叉。

</details>

3. **Yang–Yang 变分推导 TBA 方程**：已知总槽位密度约束 $T_n(x) = \rho_n(x) + \rho_n^h(x) = a_n(x) - \sum_{m=1}^\infty (A_{nm} * \rho_m)(x)$（核满足对称性 $A_{nm}(x) = A_{mn}(-x)$），能量与磁场项 $e_{\mathrm{ex}} - h m = e_0 + \sum_n \int \epsilon_n^{(0)}(x)\rho_n(x)\,\mathrm{d}x$，以及 Yang–Yang 熵 $s_{\mathrm{YY}} = k_B \sum_n \int \bigl[T_n\ln T_n - \rho_n\ln\rho_n - \rho_n^h\ln\rho_n^h\bigr]\,\mathrm{d}x$。请令 $\eta_n(x) \equiv \rho_n^h(x)/\rho_n(x)$，完整执行泛函变分 $\delta(e_{\mathrm{ex}} - h m - T s_{\mathrm{YY}}) = 0$，推导出标准 TBA 非线性积分方程，并进一步推导驻点处的自由能公式 $f = e_0 - k_B T \sum_n \int a_n(x)\ln(1 + \eta_n^{-1}(x))\,\mathrm{d}x$。

<details markdown="1">
<summary>点击显示答案</summary>

选取粒子密度 $\{\rho_n(x)\}$ 作为独立变分函数。首先对约束方程 $T_n = \rho_n + \rho_n^h = a_n - \sum_m A_{nm} * \rho_m$ 取一阶变分，解出空穴密度变分 $\delta\rho_n^h$ 与总槽位变分 $\delta T_n$：

$$\delta T_n(x) = -\sum_{m=1}^\infty (A_{nm} * \delta\rho_m)(x), \qquad \delta\rho_n^h(x) = -\delta\rho_n(x) - \sum_{m=1}^\infty (A_{nm} * \delta\rho_m)(x).$$

接着对 Yang–Yang 熵的被积函数 $g(\rho, \rho^h) \equiv (\rho + \rho^h)\ln(\rho + \rho^h) - \rho\ln\rho - \rho^h\ln\rho^h$ 求偏导：

$$\frac{\partial g}{\partial\rho} = \ln(\rho + \rho^h) + 1 - \ln\rho - 1 = \ln\frac{\rho + \rho^h}{\rho} = \ln(1 + \eta),$$

$$\frac{\partial g}{\partial\rho^h} = \ln(\rho + \rho^h) + 1 - \ln\rho^h - 1 = \ln\frac{\rho + \rho^h}{\rho^h} = \ln(1 + \eta^{-1}).$$

因此熵的一阶变分为

$$\frac{1}{k_B}\delta s_{\mathrm{YY}} = \sum_{n=1}^\infty \int_{-\infty}^\infty \Bigl[\ln(1 + \eta_n(x))\,\delta\rho_n(x) + \ln(1 + \eta_n^{-1}(x))\,\delta\rho_n^h(x)\Bigr]\,\mathrm{d}x.$$

代入 $\delta\rho_n^h(x)$ 的表达式：

$$\frac{1}{k_B}\delta s_{\mathrm{YY}} = \sum_{n=1}^\infty \int_{-\infty}^\infty \Bigl[\ln(1 + \eta_n) - \ln(1 + \eta_n^{-1})\Bigr]\delta\rho_n(x)\,\mathrm{d}x - \sum_{n,m=1}^\infty \iint \ln\bigl(1 + \eta_n^{-1}(x)\bigr)\,A_{nm}(x - y)\,\delta\rho_m(y)\,\mathrm{d}x\,\mathrm{d}y.$$

在第一项中，$\ln(1 + \eta_n) - \ln(1 + \eta_n^{-1}) = \ln\frac{1 + \eta_n}{1 + \eta_n^{-1}} = \ln\eta_n$。在第二项中，利用 $A_{nm}(x - y) = A_{mn}(y - x)$ 交换求和与积分次序，并互换哑指标 $m \leftrightarrow n$ 与 $x \leftrightarrow y$：

$$\sum_{n,m=1}^\infty \int_{-\infty}^\infty \delta\rho_m(y)\left(\int_{-\infty}^\infty A_{mn}(y - x)\ln\bigl(1 + \eta_n^{-1}(x)\bigr)\,\mathrm{d}x\right)\mathrm{d}y = \sum_{n=1}^\infty \int_{-\infty}^\infty \left[\sum_{m=1}^\infty \bigl(A_{nm} * \ln(1 + \eta_m^{-1})\bigr)(x)\right]\delta\rho_n(x)\,\mathrm{d}x.$$

将能量变分与熵变分代入自由能变分条件 $\beta\,\delta f = \beta\,\delta(e_{\mathrm{ex}} - h m) - k_B^{-1}\delta s_{\mathrm{YY}} = 0$（其中 $\beta = 1/(k_B T)$）：

$$\sum_{n=1}^\infty \int_{-\infty}^\infty \left[\beta\,\epsilon_n^{(0)}(x) - \ln\eta_n(x) + \sum_{m=1}^\infty \bigl(A_{nm} * \ln(1 + \eta_m^{-1})\bigr)(x)\right]\delta\rho_n(x)\,\mathrm{d}x = 0.$$

由 $\delta\rho_n(x)$ 的任意性，立刻导出标准 TBA 非线性积分方程：

$$\ln\eta_n(x) = \beta\,\epsilon_n^{(0)}(x) + \sum_{m=1}^\infty \bigl(A_{nm} * \ln(1 + \eta_m^{-1})\bigr)(x).$$

最后求驻点自由能。先将 $g(\rho, \rho^h)$ 恒等改写为 $\rho\ln(1+\eta) + \rho^h\ln(1+\eta^{-1})$，于是

$$\beta(f - e_0) = \sum_{n=1}^\infty \int_{-\infty}^\infty \Bigl[\beta\,\epsilon_n^{(0)}\rho_n - \rho_n\ln(1 + \eta_n) - \rho_n^h\ln(1 + \eta_n^{-1})\Bigr]\,\mathrm{d}x.$$

把 TBA 方程 $\beta\,\epsilon_n^{(0)} = \ln\eta_n - \sum_m A_{nm} * \ln(1 + \eta_m^{-1})$ 代入，利用 $\ln\eta_n - \ln(1+\eta_n) = -\ln(1+\eta_n^{-1})$ 并再次对卷积项转置 $A_{nm}(x-y) = A_{mn}(y-x)$：

$$\beta(f - e_0) = -\sum_{n=1}^\infty \int_{-\infty}^\infty \left[\rho_n(x) + \rho_n^h(x) + \sum_{m=1}^\infty (A_{nm} * \rho_m)(x)\right]\ln\bigl(1 + \eta_n^{-1}(x)\bigr)\,\mathrm{d}x.$$

由约束方程，方括号严格等于 $a_n(x)$，两边除以 $\beta = 1/(k_B T)$ 即得

$$f = e_0 - k_B T \sum_{n=1}^\infty \int_{-\infty}^\infty a_n(x)\,\ln\bigl(1 + \eta_n^{-1}(x)\bigr)\,\mathrm{d}x.$$

</details>

4. **无穷大温度 $Y$-系统精确解与熵检验**：在 $\Delta = 1, \beta = 0, h = 0$ 时，验证 $\eta_n = n(n+2)$ 满足 $Y$-系统代数方程 $\eta_n^2 = (1+\eta_{n-1})(1+\eta_{n+1})$（$\eta_0 = 0$）及次指数边界条件；由此给出每类 $n$-弦的占据率 $\rho_n/T_n$，并分别通过自由能公式与直接对 Yang–Yang 熵求和两种方式验证每格点总熵 $s = k_B \ln 2$，写出 $1$-弦与 $2$-弦的占据率数值。

<details markdown="1">
<summary>点击显示答案</summary>

**第一步：验证 $Y$-系统精确解**。将 $\eta_n = n(n+2) = (n+1)^2 - 1$ 代入：
- 边界条件：$\eta_0 = 0 \cdot 2 = 0$，且 $\lim_{n\to\infty}\frac{\ln\eta_n}{n} = \lim_{n\to\infty}\frac{\ln(n^2 + 2n)}{n} = 0$，与 $h = 0$ 的渐近条件吻合；
- 递推关系：对一切 $n \ge 1$，有 $1 + \eta_{n-1} = n^2$ 与 $1 + \eta_{n+1} = (n+2)^2$，故

$$(1 + \eta_{n-1})(1 + \eta_{n+1}) = n^2(n+2)^2 = \bigl[n(n+2)\bigr]^2 = \eta_n^2.$$

由此立刻得到所有 $n$-弦的常值占据率：

$$\frac{\rho_n(x)}{T_n(x)} = \frac{1}{1 + \eta_n} = \frac{1}{(n + 1)^2}.$$

特别地，$1$-弦（实根）的占据率为 $\rho_1/T_1 = 1/4$（对应 $\eta_1 = 3$），$2$-弦的占据率为 $\rho_2/T_2 = 1/9$（对应 $\eta_2 = 8$）。

**第二步：方式一（通过自由能公式检验 $s = k_B \ln 2$）**。在 $\beta = 0, h = 0$ 时，$e_0 = 0$ 且 $-\beta f = s/k_B$；又 $\int_{-\infty}^\infty a_n(x)\,\mathrm{d}x = 1$，且 $1 + \eta_n^{-1} = \frac{1 + \eta_n}{\eta_n} = \frac{(n+1)^2}{n(n+2)}$，故

$$\frac{s}{k_B} = \sum_{n=1}^\infty \ln\frac{(n+1)^2}{n(n+2)} = \lim_{N\to\infty}\ln\prod_{n=1}^N \left(\frac{n+1}{n}\cdot\frac{n+1}{n+2}\right) = \lim_{N\to\infty}\ln\left(\frac{N+1}{1}\cdot\frac{2}{N+2}\right) = \ln 2,$$

即 $s = k_B \ln 2$。

**第三步：方式二（直接对 Yang–Yang 熵求和检验）**。由第 3.6 节已求得总槽位积分 $T_n^{\mathrm{tot}} = \int T_n(x)\,\mathrm{d}x = \frac{n+1}{n(n+2)}$，因占据率 $p_n = (n+1)^{-2}$ 与 $x$ 无关，可直接提出积分号：

$$\frac{s_{\mathrm{YY}}}{k_B} = \sum_{n=1}^\infty T_n^{\mathrm{tot}}\Bigl[-p_n\ln p_n - (1 - p_n)\ln(1 - p_n)\Bigr] = \sum_{n=1}^\infty \frac{n+1}{n(n+2)}\left[\frac{2\ln(n+1)}{(n+1)^2} + \frac{n(n+2)}{(n+1)^2}\ln\frac{(n+1)^2}{n(n+2)}\right].$$

把方括号化简并拆成相邻项之差：

$$\frac{2\ln(n+1)}{n(n+1)(n+2)} + \frac{2\ln(n+1) - \ln n - \ln(n+2)}{n+1} = \frac{2(n+1)\ln(n+1)}{n(n+2)} - \frac{\ln n + \ln(n+2)}{n+1} = \left(\frac{\ln(n+1)}{n} - \frac{\ln n}{n+1}\right) - \left(\frac{\ln(n+2)}{n+1} - \frac{\ln(n+1)}{n+2}\right).$$

记 $b_n \equiv \frac{\ln(n+1)}{n} - \frac{\ln n}{n+1}$，上式通项恰为 $b_n - b_{n+1}$！因 $\lim_{n\to\infty} b_n = 0$，级数精确望远镜相消为

$$\frac{s_{\mathrm{YY}}}{k_B} = b_1 = \frac{\ln 2}{1} - \frac{\ln 1}{2} = \ln 2 \implies s_{\mathrm{YY}} = k_B \ln 2.$$

</details>

5. **弱收敛不足以推出弦假设的反例与共同围道辐角原理**：构造一组分布在水平线 $\operatorname{Im} w = \pm 1/2$ 上、横向错位 $1/(2L)$ 的复点列，严格证明：（a）其经验测度 $\mu_L$ 弱收敛到理想 $2$-弦的均匀极限测度；（b）无论怎样把上下两排点两两配对成 $2$-弦，每一对至少有一根偏离理想弦位置 $\ge 1/(4L)$。并简述 Li–Batchelor（2026）如何借助共同围道上的辐角原理克服弱收敛的这一本质缺陷。

<details markdown="1">
<summary>点击显示答案</summary>

**构造反例**：在区间 $[0, 1]$ 上构造 $2L$ 个复点，上排 $L$ 个与下排 $L$ 个彼此横向错位半格 $\frac{1}{2L}$：

$$w_m^+ = \frac{m}{L} + \frac{i}{2}, \qquad w_m^- = \frac{m + 1/2}{L} - \frac{i}{2}, \qquad m = 0, 1, \dots, L - 1.$$

记其归一化经验测度为 $\mu_L \equiv \frac{1}{2L}\sum_{m=0}^{L-1}\bigl(\delta_{w_m^+} + \delta_{w_m^-}\bigr)$。

**（a）证明弱收敛到理想 $2$-弦极限测度**：取复平面上任意连续有界测试函数 $\varphi \in C_b(\mathbb{C})$，计算积分

$$\int_{\mathbb{C}} \varphi(w)\,\mathrm{d}\mu_L(w) = \frac{1}{2}\left[\frac{1}{L}\sum_{m=0}^{L-1} \varphi\!\left(\frac{m}{L} + \frac{i}{2}\right) + \frac{1}{L}\sum_{m=0}^{L-1} \varphi\!\left(\frac{m + 1/2}{L} - \frac{i}{2}\right)\right].$$

右端两项分别是连续函数 $x \mapsto \varphi(x + i/2)$ 与 $x \mapsto \varphi(x - i/2)$ 在 $[0, 1]$ 上的左端点黎曼和与中点黎曼和，当 $L \to \infty$ 时同步收敛于

$$\lim_{L\to\infty}\int_{\mathbb{C}} \varphi(w)\,\mathrm{d}\mu_L(w) = \frac{1}{2}\int_0^1 \Bigl[\varphi\!\left(x + \frac{i}{2}\right) + \varphi\!\left(x - \frac{i}{2}\right)\Bigr]\,\mathrm{d}x = \int_{\mathbb{C}} \varphi(w)\,\mathrm{d}\mu_{\mathrm{ideal}}(w),$$

与未错位的理想 $2$-弦点列 $\{m/L \pm i/2\}$ 拥有**完全相同**的弱极限测度 $\mu_{\mathrm{ideal}}$！

**（b）证明最小匹配偏差 $\ge 1/(4L)$**：任取上排一点 $w_m^+$ 与下排任意一点 $w_{m'}^-$（$m, m' \in \{0, \dots, L-1\}$）尝试配成一条中心在 $x \in \mathbb{R}$ 的理想 $2$-弦 $\{x + i/2, x - i/2\}$。由于 $m - m'$ 是整数，两点的实部间距满足

$$\left\lvert\operatorname{Re}(w_m^+) - \operatorname{Re}(w_{m'}^-)\right\rvert = \frac{\lvert m - m' - 1/2 \rvert}{L} \ge \frac{1}{2L}.$$

由三角不等式，无论实中心 $x$ 取何值，两根到各自理想位置的偏差中较大者必满足

$$\max\Bigl(\lvert w_m^+ - (x + i/2)\rvert,\ \lvert w_{m'}^- - (x - i/2)\rvert\Bigr) \ge \frac{1}{2}\Bigl(\lvert \operatorname{Re}(w_m^+) - x\rvert + \lvert \operatorname{Re}(w_{m'}^-) - x\rvert\Bigr) \ge \frac{1}{2}\left\lvert\operatorname{Re}(w_m^+) - \operatorname{Re}(w_{m'}^-)\right\rvert \ge \frac{1}{4L}.$$

（当 $m' = m$ 且取中点 $x = \frac{m + 1/4}{L}$ 时等号恰好成立。）由此可见，单靠经验测度弱收敛完全无法排除所有根均存在 $\Omega(1/L)$ 级系统错位的病态构型，远不足以推出弦假设（更谈不上指数小偏差 $e^{-cL}$）。

**共同围道辐角原理如何克服该缺陷**：弱收敛只看见单个 $Q(w)$ 模长的粗粒化分布，丢掉了不同水平线之间零点的**相位与相对位置锁定信息**。Li–Batchelor（2026）不满足于单独检查 $\mu_L$，而是把由带插入 QTM 控制的融合 Plücker 恒等式转化为不同高度平移的 $Q(w + i\theta_{j,k})$ 之间的精确比值关系（误差为 $O(e^{-\gamma L})$），随后在复平面上围绕候选弦中心划出极小的**共同围道** $\Gamma$，同步计算多组平移 $Q$-函数沿同一条 $\Gamma$ 的辐角变化 $\frac{1}{2\pi i}\oint_\Gamma \frac{\mathrm{d}}{\mathrm{d}w}\ln Q(w + i\theta_{j,k})\,\mathrm{d}w$。因为辐角原理严格输出整数零点数，融合恒等式的指数精度强迫上下各层平移窗口内的零点个数**在每一个微小盒子里逐个精确相等**，彻底排除了横向错位 $1/(2L)$ 的可能，再配合 BAE 自身的局部压缩映射将弦内偏差一路压至指数级小。

</details>

## 参考

- M. Takahashi, *Thermodynamics of One-Dimensional Solvable Models*, Cambridge University Press (1999), Chapters 4, 8, 9（一维 XXX 与 XXZ 链弦假设、Takahashi–Suzuki 分类与 TBA 的权威专著）。
- C. N. Yang & C. P. Yang, *Thermodynamics of a One-Dimensional System of Bosons with Repulsive Delta-Function Interaction*, J. Math. Phys. **10**, 1115–1122 (1969)（Yang–Yang 熵与变分原理的奠基论文）。
- M. Takahashi, *One-Dimensional Heisenberg Model at Finite Temperature*, Prog. Theor. Phys. **46**, 401–415 (1971); M. Takahashi & M. Suzuki, *One-Dimensional Anisotropic Heisenberg Model at Finite Temperatures*, Prog. Theor. Phys. **48**, 2187–2209 (1972)（XXZ 链连分数弦分类与 TBA 原文）。
- A. A. Vladimirov, *Non-string two-magnon configurations in the isotropic Heisenberg magnet*, Phys. Lett. A **105**, 418–420 (1984); F. H. L. Essler, V. E. Korepin & K. Schoutens, *Fine structure of the Bethe ansatz for the spin-$1/2$ Heisenberg XXX model*, J. Phys. A **25**, 4115–4126 (1992)（弦假设逐解失效的经典反例）。
- A. Klümper, *Thermodynamics of the anisotropic spin-$1/2$ Heisenberg chain and related quantum chains*, Z. Phys. B **91**, 507–519 (1993); A. Klümper, *Integrability of Quantum Chains: Theory and Applications to the Spin-$1/2$ XXZ Chain*, Lecture Notes in Physics **645**, 349–379 (2004)（量子传递矩阵 QTM 与 NLIE 经典综述）。
- Yuguan Li & Murray T. Batchelor, *Proof of the string hypothesis for typical eigenstates of the XXZ spin chain*, `arXiv:2612.46352` (2026)（融合 Plücker 恒等式、带插入 QTM、对数位势与共同围道辐角原理严格证明典型态弦假设的突破性论文）。
