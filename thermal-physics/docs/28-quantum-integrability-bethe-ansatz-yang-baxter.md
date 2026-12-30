# 量子可积系统入门：Bethe Ansatz、Yang–Baxter 方程与 Baxter $T$–$Q$ 方程

> 路线图位置：第 6 部分（精确可解模型与量子可积系统）· 第 28 章
> 前置知识：[第 23 章 Ising 模型与平均场](23-ising-model-mean-field.md)（一维 Ising 传递矩阵精确解）、[凝聚态书第 7 章 磁性与自旋模型](../../condensed-matter/docs/07-magnetism.md)（Heisenberg 自旋交换模型与自旋波）、[凝聚态书 9s 二维 Ising 模型](../../condensed-matter/docs/09s-2d-ising-model.md)（二维 Ising 模型与传递矩阵）、[凝聚态书 13s Luttinger 液体](../../condensed-matter/docs/13s-luttinger-liquid.md)（一维 XXZ 链与 Luttinger 液体）、[量子力学书第 2 章 $SO(3)$、$SU(2)$ 与角动量](../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)（自旋 $1/2$ 与 Pauli 矩阵）。
> 学习目标：从一维自旋-$1/2$ XXZ 链的坐标 Bethe Ansatz 出发，完整推导两体散射 $S$-矩阵、Bethe Ansatz 方程（BAE）与三大相区的统一快度参数化；建立经典二维六顶点模型、$R$-矩阵与 Yang–Baxter 方程（YBE）之间的精确对应，由 RTT 关系证明传递矩阵对易族与无穷局域守恒荷的存在性；掌握代数 Bethe Ansatz（ABA）的本征态构造与本征值公式，了解开链的 Sklyanin 反射方程与双行传递矩阵；将本征值公式重写为 Baxter $T$–$Q$ 方程，导出量子 Wronskian、融合传递矩阵与 $T$-系统（Hirota 双线性 / Plücker 恒等式），为[第 29 章 弦假设、TBA、Yang–Yang 变分原理与 QTM](29-string-hypothesis-tba-yang-yang-qtm.md) 及[QFT 书 $\mathcal{N}=4$ SYM 单圈可积自旋链](../../qft-sm/docs/stage-07-amplitudes/02-n4-sym-hydrogen-atom.md)奠定完整的代数可积地基。

---

**单位与记号约定**：本书显式保留 Boltzmann 常数 $k_B$，涉及温度与热力学量时写作 $\beta \equiv 1/(k_B T)$；为书写简洁，本章对自旋算符取 $\hbar = 1$，使无量纲自旋-$1/2$ 算符满足 $S_j^a = \sigma_j^a / 2$（$a \in \{x, y, z\}$，$\sigma_j^a$ 为第 $j$ 个格点上的 Pauli 矩阵）与 $[S_j^a, S_k^b] = i\delta_{jk}\varepsilon^{abc} S_j^c$，需要还原物理量纲时将角动量乘回 $\hbar$ 即可。

## 1. 一句话总结

**一维量子可积系统的奇迹在于“多体散射完全因式分解为两体散射的乘积”：在物理层面，1931 年 Bethe 用平面波叠加写出了 Heisenberg 链的精确多体波函数并把本征值问题归结为 Bethe Ansatz 方程；在代数层面，二维六顶点模型的 $R$-矩阵所满足的 Yang–Baxter 方程造出了一族两两对易的传递矩阵 $\tau(u)$，其对数导数生成包含 XXZ 哈密顿量在内的无穷多个局域守恒荷；而在解析层面，Baxter $T$–$Q$ 方程把非线性根方程升格为射影多项式空间里的线性差分方程，并通过融合层次与 $2\times 2$ 行列式的 Plücker 恒等式直接引出统治热力学 Bethe Ansatz 的 $T$-系统与 $Y$-系统。**

## 2. 一维 XXZ 自旋链与坐标 Bethe Ansatz（1931）

### 2.1 XXZ 哈密顿量、边界条件与三大相区

在[第 23 章](23-ising-model-mean-field.md)和[凝聚态书 9s](../../condensed-matter/docs/09s-2d-ising-model.md)中，我们看到一维与二维经典 Ising 模型都能借助传递矩阵精确求解；然而 Ising 模型只保留自旋的 $z$ 分量，没有量子涨落。保留全部三个自旋分量并允许 $z$ 方向与 $xy$ 平面存在各向异性，就得到一维强关联量子磁性的原型模型——**自旋-$1/2$ XXZ 链**（交换耦合 $J \gt 0$ 取反铁磁约定，链长 $L$，格点指标 $j = 1, \dots, L$）：

$$\boxed{\;H_{\mathrm{AF}} = J \sum_{j=1}^{L} \Bigl(S_j^x S_{j+1}^x + S_j^y S_{j+1}^y + \Delta\, S_j^z S_{j+1}^z\Bigr) = \frac{J}{4}\sum_{j=1}^{L}\Bigl(\sigma_j^x \sigma_{j+1}^x + \sigma_j^y \sigma_{j+1}^y + \Delta\,\sigma_j^z \sigma_{j+1}^z\Bigr)\;}$$

其中实参数 $\Delta \in \mathbb{R}$ 为**各向异性参数**。利用升降算符 $\sigma_j^\pm \equiv \frac{1}{2}(\sigma_j^x \pm i\sigma_j^y)$（满足 $\sigma_j^+\lvert\downarrow\rangle_j = \lvert\uparrow\rangle_j$、$\sigma_j^-\lvert\uparrow\rangle_j = \lvert\downarrow\rangle_j$），横向交换项改写为 $\sigma_j^x \sigma_{j+1}^x + \sigma_j^y \sigma_{j+1}^y = 2(\sigma_j^+ \sigma_{j+1}^- + \sigma_j^- \sigma_{j+1}^+)$，直观地表示相邻格点间的自旋翻转（跳迁）过程。

为了兼顾周期拓扑（含 Aharonov–Bohm 磁通扭转）与真实有限链端点效应，本章同时关注两类保可积边界条件：

**1. 带扭转角 $\phi$ 的周期链**：定义边界相位因子 $\kappa_\phi \equiv e^{i\phi}$（$\phi \in \mathbb{R}$；无扭转周期链对应 $\phi = 0, \kappa_\phi = 1$），规定第 $L+1$ 号格点算符与第 $1$ 号格点满足

$$\sigma_{L+1}^+ = \kappa_\phi^{-1}\sigma_1^+, \qquad \sigma_{L+1}^- = \kappa_\phi\,\sigma_1^-, \qquad \sigma_{L+1}^z = \sigma_1^z.$$

跨过 $(L, 1)$ 键的横向项为 $\frac{J}{2}(\kappa_\phi \sigma_L^+ \sigma_1^- + \kappa_\phi^{-1}\sigma_L^- \sigma_1^+)$，其物理意义等价于穿过自旋环的等效磁通 $\phi$，在数学上则能打破部分谱简并、使后续的量子 Wronskian 保持非退化。

**2. 带纵向端场 $h_\pm$ 的开链**：截断 $(L, 1)$ 键并在两端施加沿 $z$ 轴的局域边界磁场，

$$H_{\mathrm{op}} = \frac{J}{4}\sum_{j=1}^{L-1}\Bigl(\sigma_j^x\sigma_{j+1}^x + \sigma_j^y\sigma_{j+1}^y + \Delta\,\sigma_j^z\sigma_{j+1}^z\Bigr) + h_- S_1^z + h_+ S_L^z.$$

无论是扭转周期链还是纵向端场开链，总 $z$ 方向自旋 $S_{\mathrm{tot}}^z = \sum_{j=1}^L S_j^z$ 都与哈密顿量严格对易（$U(1)$ 轴对称性），因此**下自旋总数**（磁振子数）

$$M \equiv \frac{L}{2} - \sum_{j=1}^{L} S_j^z \in \{0, 1, \dots, L\}$$

是好量子数。整个 $2^L$ 维 Hilbert 空间直和分解为 $L+1$ 个互不混合的子空间 $\mathcal{H} = \bigoplus_{M=0}^L \mathcal{H}_M$，每个扇区维数为 $\binom{L}{M}$。

随各向异性 $\Delta$ 变化，反铁磁 XXZ 链（$J \gt 0$）的零温基态展现三个性质迥异的量子相区（详见[凝聚态书 13s](../../condensed-matter/docs/13s-luttinger-liquid.md)）：

| 相区 | 参数范围 | 低能物理与激发谱 | 对称性与长程关联 |
| :--- | :--- | :--- | :--- |
| 易轴反铁磁相（massive） | $\Delta \gt 1$ | 有能隙（Néel 态与畴壁型自旋子激发） | 自发破缺平移/$\mathbb{Z}_2$ 对称，关联指数衰减 |
| 各向同性 Heisenberg 点（XXX） | $\Delta = 1$ | 无能隙，低能线性色散（含对数修正） | 增强为完整 $SU(2)$ 对称，幂律关联 |
| 易面临界相（massless） | $\lvert\Delta\rvert \lt 1$ | 无能隙，共形场论（$c=1$）与 Luttinger 液体 | 临界幂律关联，Luttinger 参数 $K = \frac{\pi}{2(\pi - \arccos\Delta)}$ |

当 $\Delta \lt -1$ 时，基态转变为铁磁 Ising 态（$M = 0$ 或 $M = L$ 简并），同样存在有限激发能隙。

### 2.2 $M=0$ 参考态与 $M=1$ 单磁振子

先对无扭转周期链（$\kappa_\phi = 1$）展开 Bethe 于 1931 年发明的**坐标 Bethe Ansatz**。选全上自旋态作为**伪真空（参考态）**：

$$\lvert 0\rangle \equiv \lvert\uparrow\uparrow\cdots\uparrow\rangle, \qquad M = 0.$$

直接作用 $H_{\mathrm{AF}}$ 得其精确本征能量 $E_0 = \frac{J}{4} L \Delta$。在反铁磁情形（$J \gt 0, \Delta \gt -1$）中，$\lvert 0\rangle$ 并非真正基态，反而是高能态；往里不断翻转自旋（增加 $M$）将把能量压低，直到 $M = L/2$ 构成反铁磁基态。为方便讨论激发能量，以下统一以 $E_0$ 为能量零点，考察 $H_{\mathrm{AF}} - E_0$。

进入 $M = 1$ 扇区，以第 $n$ 个格点翻转的基态 $\lvert n\rangle \equiv \sigma_n^-\lvert 0\rangle$（$n = 1, \dots, L$）展开本征态 $\lvert\Psi_1\rangle = \sum_{n=1}^L \psi(n)\lvert n\rangle$。检验 $(H_{\mathrm{AF}} - E_0)$ 作用在 $\lvert n\rangle$ 上：
- 纵向项 $\frac{J\Delta}{4}\sum_j (\sigma_j^z\sigma_{j+1}^z - 1)$ 在 $(n-1, n)$ 与 $(n, n+1)$ 两根键上由 $+1$ 变为 $-1$，总贡献 $2\times \frac{J\Delta}{4}(-2) = -J\Delta$；
- 横向项 $\frac{J}{2}\sum_j (\sigma_j^+\sigma_{j+1}^- + \sigma_j^-\sigma_{j+1}^+)$ 将下自旋以振幅 $+J/2$ 跳迁至 $n-1$ 或 $n+1$。

于是单粒子定态 Schrödinger 方程写为

$$E\,\psi(n) = -J\Delta\,\psi(n) + \frac{J}{2}\bigl[\psi(n-1) + \psi(n+1)\bigr].$$

由晶格平移不变性，代入平面波 $\psi(n) = e^{i p n}$，立即得到**单磁振子（magnon）色散关系**：

$$\boxed{\;E_1(p) = J(\cos p - \Delta)\;}$$

周期边界条件 $\psi(n+L) = \psi(n)$ 给出动量量子化 $e^{i p L} = 1$，即 $p = 2\pi I / L$（$I \in \mathbb{Z}$）。对于 $\Delta \gt 1$，所有 $p$ 都满足 $E_1(p) \lt 0$，证实了反铁磁链中向全上参考态注入磁振子确实降低能量；而在 $\Delta = 1$ 处，$p = 0$ 给出 $E_1(0) = 0$（全局 $S_{\mathrm{tot}}^-$ 作用在 $\lvert 0\rangle$ 上得到的 $SU(2)$ 简并态）。

### 2.3 $M=2$ 双磁振子与两体散射 $S$-矩阵的完整推导

真正考验多体相互作用的是 $M = 2$ 扇区。将双下自旋态按有序坐标展开：

$$\lvert\Psi_2\rangle = \sum_{1 \le n_1 \lt n_2 \le L} \psi(n_1, n_2)\,\lvert n_1, n_2\rangle, \qquad \lvert n_1, n_2\rangle \equiv \sigma_{n_1}^-\sigma_{n_2}^-\lvert 0\rangle.$$

根据两个下自旋是否相邻，Schrödinger 方程 $(H_{\mathrm{AF}} - E_0)\lvert\Psi_2\rangle = E\lvert\Psi_2\rangle$ 分为两种情形：

**情形一：非相邻构形（$n_2 \gt n_1 + 1$）**。两个下自旋各自破坏两根铁磁键，共四根键被破坏，对角势能为 $-2J\Delta$；两者独立向左右跳迁，无相互作用：

$$E\,\psi(n_1, n_2) = -2J\Delta\,\psi(n_1, n_2) + \frac{J}{2}\bigl[\psi(n_1-1, n_2) + \psi(n_1+1, n_2) + \psi(n_1, n_2-1) + \psi(n_1, n_2+1)\bigr].$$

只要取自由平面波的线性组合（**Bethe 拟设 / Bethe Ansatz**）：

$$\psi(n_1, n_2) = A_{12}\,e^{i(p_1 n_1 + p_2 n_2)} + A_{21}\,e^{i(p_2 n_1 + p_1 n_2)} \qquad (n_1 \lt n_2),$$

该式对任意复数 $A_{12}, A_{21}$ 都自动满足全部非相邻方程，且总能量严格可加：

$$E = E_1(p_1) + E_1(p_2) = J(\cos p_1 - \Delta) + J(\cos p_2 - \Delta).$$

**情形二：相邻构形（$n_2 = n_1 + 1$）**。此时 $(n_1, n_1+1)$ 键两侧都是 $\downarrow$，$\sigma_{n_1}^z\sigma_{n_1+1}^z = +1$ 未被破坏，仅有外侧两根键 $(n_1-1, n_1)$ 与 $(n_1+1, n_1+2)$ 被破坏，故对角能量升至 $-J\Delta$；同时因 Pauli 不相容（同一格点不能翻转两次），$n_1$ 不能右跳、$n_1+1$ 不能左跳，只剩外侧两个跳迁项：

$$E\,\psi(n_1, n_1+1) = -J\Delta\,\psi(n_1, n_1+1) + \frac{J}{2}\bigl[\psi(n_1-1, n_1+1) + \psi(n_1, n_1+2)\bigr].$$

现在施展 Bethe 的点睛技巧：将非相邻方程形式地延拓到 $n_2 = n_1 + 1$（利用拟设在 $n_1 = n_2$ 处的延拓值 $\psi(n_1, n_1)$ 与 $\psi(n_1+1, n_1+1)$），与上述真实相邻方程相减！左端与外侧跳迁项全部精确抵消，余下纯粹的接触边界条件：

$$0 = J\Delta\,\psi(n_1, n_1+1) - \frac{J}{2}\bigl[\psi(n_1, n_1) + \psi(n_1+1, n_1+1)\bigr],$$

整理即得

$$\psi(n_1, n_1) + \psi(n_1+1, n_1+1) - 2\Delta\,\psi(n_1, n_1+1) = 0.$$

将 $\psi(n_1, n_2) = A_{12} e^{i(p_1 n_1 + p_2 n_2)} + A_{21} e^{i(p_2 n_1 + p_1 n_2)}$ 代入，提出公共因子 $e^{i(p_1+p_2)n_1}$：

$$A_{12}\bigl(1 + e^{i(p_1+p_2)} - 2\Delta\,e^{i p_2}\bigr) + A_{21}\bigl(1 + e^{i(p_1+p_2)} - 2\Delta\,e^{i p_1}\bigr) = 0.$$

令人惊叹的是，$n_1$ 完全消去！单个比值 $A_{21}/A_{12}$ 同时满足所有相邻方程，从而唯一锁定**两体散射 $S$-矩阵**：

$$\boxed{\;S(p_1, p_2) \equiv \frac{A_{21}}{A_{12}} = -\frac{1 + e^{i(p_1+p_2)} - 2\Delta\,e^{i p_2}}{1 + e^{i(p_1+p_2)} - 2\Delta\,e^{i p_1}}\;}$$

验证其基本物理性质：
1. **幺正性 / 反演律**：$S(p_1, p_2)\,S(p_2, p_1) = 1$；当 $p_1, p_2 \in \mathbb{R}$ 时分子与分母互为复共轭（乘以 $e^{-i(p_1+p_2)/2}$ 后立见），故 $\lvert S(p_1, p_2)\rvert = 1$，可写为纯散射相移 $S(p_1, p_2) = -e^{i\theta(p_1, p_2)}$；
2. **自由费米子点（XX 链，$\Delta = 0$）**：$S(p_1, p_2) = -1$，双磁振子退化为无相互作用的硬核玻色子 / Jordan–Wigner 自由费米子，与[凝聚态书 13s](../../condensed-matter/docs/13s-luttinger-liquid.md)完全一致；
3. **无衍射弹性散射**：碰撞前后动量集合 $\{p_1, p_2\}$ 保持不变，只是粒子交换顺序并附带相位 $S(p_1, p_2)$。

最后施加扭转周期边界条件。在 $\sigma_{L+1}^- = \kappa_\phi \sigma_1^-$ 的约定下，把第 $1$ 个下自旋绕环一周移到第 $2$ 个下自旋右侧，对应态矢关系 $\lvert n_1 + L, n_2\rangle = \kappa_\phi\lvert n_1, n_2\rangle$，因此波函数满足 $\psi(n_2, n_1 + L) = \kappa_\phi^{-1}\psi(n_1, n_2)$（对无扭转周期链 $\kappa_\phi = 1$ 即 $\psi(n_2, n_1+L) = \psi(n_1, n_2)$）。将拟设代入并比较 $e^{i(p_1 n_1 + p_2 n_2)}$ 与 $e^{i(p_2 n_1 + p_1 n_2)}$ 的系数：

$$A_{21}\,e^{i p_1 L} = \kappa_\phi^{-1} A_{12}, \qquad A_{12}\,e^{i p_2 L} = \kappa_\phi^{-1} A_{21}.$$

整理得 $M = 2$ 的周期量子化方程：

$$e^{-i p_1 L} = \kappa_\phi\, S(p_1, p_2), \qquad e^{-i p_2 L} = \kappa_\phi\, S(p_2, p_1).$$

### 2.4 一般 $M$ 磁振子的坐标 Bethe Ansatz 与统一快度参数化

对于任意 $M$ 个下自旋（$1 \le n_1 \lt n_2 \lt \dots \lt n_M \le L$），Bethe 拟设假设波函数是 $M!$ 个动量置换平面波的叠加：

$$\psi(n_1, \dots, n_M) = \sum_{\pi \in S_M} A_\pi \exp\!\left(i\sum_{j=1}^{M} p_{\pi(j)} n_j\right).$$

为何这个仅含两体散射的拟设对 $M \ge 3$ 竟然仍然精确？检查 $M = 3$ 构形：
- 当任意两个磁振子相邻（如 $n_2 = n_1 + 1 \lt n_3 - 1$）时，接触条件只要求相邻置换的振幅之比满足 $A_{\dots, \alpha, \beta, \dots} / A_{\dots, \beta, \alpha, \dots} = S(p_\beta, p_\alpha)$；
- 当三个磁振子同时相邻（$n_3 = n_2 + 1 = n_1 + 2$）时，将非相邻方程延拓后与真实三体相邻方程相减，所有三体项自动拆分回两个两体接触条件之和！由于此模型中 $S(p_a, p_b)$ 是标量（单组分自旋翻转），从 $(1,2,3)$ 到 $(3,2,1)$ 的两条两体散射路径给出相同的乘积 $S(p_2, p_3)S(p_1, p_3)S(p_1, p_2) = S(p_1, p_2)S(p_1, p_3)S(p_2, p_3)$，不存在三体衍射！

将第 $j$ 个磁振子绕环移过其余 $M-1$ 个磁振子，依次累积 $M-1$ 次两体散射相位，得到一般 $M$ 磁振子的动量形式 **Bethe Ansatz 方程（BAE）** 与总能量、总动量：

$$e^{-i p_j L} = \kappa_\phi \prod_{\substack{k=1 \\ k \neq j}}^{M} S(p_j, p_k) \qquad (j = 1, \dots, M),$$

$$E - E_0 = \sum_{j=1}^{M} J(\cos p_j - \Delta), \qquad P = \sum_{j=1}^{M} p_j \pmod{2\pi}.$$

动量形式的 $S(p_1, p_2)$ 既不是动量差函数，也不容易在复平面上做解析延拓。为了揭示隐藏的代数结构，我们引入**快度（rapidity）参数化**，用统一奇函数 $\varphi(u)$（满足 $\varphi(0) = 0, \varphi'(0) = 1, \varphi(-u) = -\varphi(u)$）和纯虚交叉参数 $\eta$ 覆盖全部三大相区，使 $\varphi'(\eta) = \Delta$ 恒成立：

| 相区 | $\Delta$ 范围 | 统一函数 $\varphi(u)$ | 交叉参数 $\eta$ | 检验 $\varphi'(\eta) = \Delta$ |
| :--- | :--- | :--- | :--- | :--- |
| 各向同性 XXX | $\Delta = 1$ | $\varphi(u) = u$ | $\eta = i$ | $\varphi'(i) = 1$ |
| 易轴反铁磁 | $\Delta \gt 1$ | $\varphi(u) = \sin u$ | $\eta = i\gamma,\ \gamma = \operatorname{arcosh}\Delta \gt 0$ | $\cos(i\gamma) = \cosh\gamma = \Delta$ |
| 易面临界相 | $\lvert\Delta\rvert \lt 1$ | $\varphi(u) = \sinh u$ | $\eta = i\gamma,\ \gamma = \arccos\Delta \in (0, \pi)$ | $\cosh(i\gamma) = \cos\gamma = \Delta$ |

建立动量 $p_j$ 到快度 $v_j$ 的莫比乌斯/三角映射：

$$\boxed{\;e^{-i p_j} = \frac{\varphi(v_j + \eta)}{\varphi(v_j)} \qquad \Longleftrightarrow \qquad e^{i p_j} = \frac{\varphi(v_j)}{\varphi(v_j + \eta)}\;}$$

（在动量反演 $p_j \mapsto -p_j$ 下，亦常见 $e^{i p_j} = \frac{\varphi(v_j+\eta)}{\varphi(v_j)}$ 的等价选取，它把 $S(p_1, p_2)$ 换成 $S(p_1, p_2)^{-1}$ 而保持能量与 BAE 完全不变；选取 $e^{-i p_j} = \varphi(v_j+\eta)/\varphi(v_j)$ 的好处是它直接等于下一节右移传递矩阵 $\tau(0)/\varphi(\eta)^L$ 的本征值！）

现在显式验证散射矩阵化为**快度差函数**！以易面相 $\varphi(u) = \sinh u$（$\Delta = \cosh\eta$）为例，将 $e^{i p_j} = \frac{\sinh v_j}{\sinh(v_j + \eta)}$ 代入 $S(p_1, p_2)$ 的分子，同乘 $\sinh(v_1+\eta)\sinh(v_2+\eta)$：

$$N = \sinh(v_1+\eta)\sinh(v_2+\eta) + \sinh v_1\sinh v_2 - 2\cosh\eta\,\sinh(v_1+\eta)\sinh v_2.$$

利用积化和差公式 $\sinh A\sinh B = \frac{1}{2}[\cosh(A+B) - \cosh(A-B)]$：前两项之和为 $\cosh(v_1+v_2+\eta)\cosh\eta - \cosh(v_1-v_2)$，第三项为 $-\cosh\eta[\cosh(v_1+v_2+\eta) - \cosh(v_1-v_2+\eta)]$。含 $v_1 + v_2$ 的项精确相消！剩余项为

$$N = \cosh\eta\cosh(v_1 - v_2 + \eta) - \cosh(v_1 - v_2).$$

再将 $\cosh(v_1-v_2) = \cosh\bigl((v_1-v_2+\eta) - \eta\bigr) = \cosh(v_1-v_2+\eta)\cosh\eta - \sinh(v_1-v_2+\eta)\sinh\eta$ 代入，立得

$$N = \sinh\eta\,\sinh(v_1 - v_2 + \eta) = \varphi(\eta)\,\varphi(v_1 - v_2 + \eta).$$

分母只需交换 $1 \leftrightarrow 2$：$D = \varphi(\eta)\,\varphi(v_2 - v_1 + \eta) = -\varphi(\eta)\,\varphi(v_1 - v_2 - \eta)$。加上 $S(p_1, p_2)$ 前面的负号，分子分母中的 $\varphi(\eta)$ 与负号一并抵消：

$$\boxed{\;S(p_1, p_2) = -\frac{N}{D} = \frac{\varphi(v_1 - v_2 + \eta)}{\varphi(v_1 - v_2 - \eta)}\;}$$

同样利用三角积化和差或取 $\gamma \to 0$ 极限，易轴相 $\varphi(u)=\sin u$ 与各向同性点 $\varphi(u)=u$ 严格满足完全相同的恒等式！由此，BAE 化为极简的**统一快度代数形式**：

$$\boxed{\;\left(\frac{\varphi(v_j + \eta)}{\varphi(v_j)}\right)^L = \kappa_\phi \prod_{\substack{k=1 \\ k \neq j}}^{M} \frac{\varphi(v_j - v_k + \eta)}{\varphi(v_j - v_k - \eta)} \qquad (j = 1, \dots, M)\;}$$

为了在复平面上显露关于实轴的对称性，通常引入**对称移位快度** $w_j \equiv 2v_j + \eta$（即 $v_j = \frac{w_j - \eta}{2}$），使实动量 $p_j \in \mathbb{R}$ 恰好对应实数 $w_j \in \mathbb{R}$（此时 $\overline{\varphi((w_j+\eta)/2)} = \varphi((w_j-\eta)/2)$，模长自动为 $1$）：

$$\left(\frac{\varphi\bigl((w_j + \eta)/2\bigr)}{\varphi\bigl((w_j - \eta)/2\bigr)}\right)^L = \kappa_\phi \prod_{\substack{k=1 \\ k \neq j}}^{M} \frac{\varphi\bigl((w_j - w_k)/2 + \eta\bigr)}{\varphi\bigl((w_j - w_k)/2 - \eta\bigr)}.$$

**检验 XXX 退化（$\Delta = 1$）**：取 $\varphi(u) = u, \eta = i$，并记 $\lambda_j \equiv w_j / 2 = v_j + i/2$，则 $(w_j \pm \eta)/2 = \lambda_j \pm i/2$、$(w_j - w_k)/2 \pm \eta = \lambda_j - \lambda_k \pm i$。在无扭转（$\kappa_\phi = 1$）下，上式精确退化为教科书中最经典的 XXX Bethe Ansatz 方程：

$$\left(\frac{\lambda_j + i/2}{\lambda_j - i/2}\right)^L = \prod_{\substack{k=1 \\ k \neq j}}^{M} \frac{\lambda_j - \lambda_k + i}{\lambda_j - \lambda_k - i}, \qquad E - E_0 = -\frac{J}{2}\sum_{j=1}^{M}\frac{1}{\lambda_j^2 + 1/4}.$$

检查单磁振子能量：由 $e^{\mp i p} = \frac{\lambda \pm i/2}{\lambda \mp i/2}$ 得 $\cos p = \frac{\lambda^2 - 1/4}{\lambda^2 + 1/4} = 1 - \frac{1/2}{\lambda^2 + 1/4}$，故 $J(\cos p - 1) = -\frac{J/2}{\lambda^2 + 1/4}$，丝毫不差。对一般 $\Delta$，利用三类函数共同满足的 Wronskian 恒等式 $\varphi'(u+\eta)\varphi(u) - \varphi(u+\eta)\varphi'(u) = -\varphi(\eta)$（例如 $\cos(u+\eta)\sin u - \sin(u+\eta)\cos u = -\sin\eta$、$\cosh(u+\eta)\sinh u - \sinh(u+\eta)\cosh u = -\sinh\eta$，以及 $\Delta = 1$ 时 $1\cdot u - (u+i)\cdot 1 = -i$），结合第 3.4 节的对数导数恒等式

$$2(\Delta - \cos p_j) = \varphi(\eta)\left(\frac{\varphi'(v_j + \eta)}{\varphi(v_j + \eta)} - \frac{\varphi'(v_j)}{\varphi(v_j)}\right) = -\frac{\varphi(\eta)^2}{\varphi(v_j)\,\varphi(v_j + \eta)},$$

立得对全部三大相区统一成立的精确能量公式（因 $\eta$ 为纯虚数，$\varphi(\eta)^2 \lt 0$，对实数 $w_j$ 有 $\varphi(v_j)\varphi(v_j+\eta) = \lvert\varphi((w_j+\eta)/2)\rvert^2 \gt 0$，故反铁磁激发能量为负）：

$$\boxed{\;E - E_0 = \frac{J}{2}\sum_{j=1}^{M}\frac{\varphi(\eta)^2}{\varphi(v_j)\,\varphi(v_j + \eta)}\;}$$

（在 $\Delta = 1$ 处 $\varphi(\eta)^2 = i^2 = -1$、$\varphi(v_j)\varphi(v_j+\eta) = \lambda_j^2 + 1/4$，立即退化为 $-\frac{J}{2}\sum_j (\lambda_j^2 + 1/4)^{-1}$；在易面相 $\lvert\Delta\rvert \lt 1$ 处给出 $-\frac{J}{2}\sum_j \frac{\sin^2\gamma}{\sinh^2(w_j/2)+\sin^2(\gamma/2)}$，在 $w_j = 0$ 即 $p_j = \pi$ 处精确等于 $-J(1 + \cos\gamma) = J(-1 - \Delta)$。）

---

## 3. 六顶点模型、$R$-矩阵与 Yang–Baxter 方程

坐标 Bethe Ansatz 虽然算出了精确本征态，却留下两个深刻谜题：第一，究竟是什么深层对称性阻止了多体散射产生衍射？第二，这种看似专为某一个一维量子哈密顿量量身定做的“猜波函数”技巧，与二维经典统计力学（如[凝聚态书 9s](../../condensed-matter/docs/09s-2d-ising-model.md)中的二维 Ising 模型）之间有什么联系？答案隐藏在一个诞生于水冰残余熵问题的二维经典格点模型里。

### 3.1 经典二维六顶点（冰）模型与 $R$-矩阵

1935 年 Pauling 为解释低温冰晶的残余熵（实验测得每摩尔冰在 $T \to 0$ 仍有 $S_0 \approx k_B N_A \ln(3/2)$ 的零点熵），提出水分子中的氢原子位于相邻氧原子连线上，每个氧原子周围的四个氢键必须满足**冰规则（ice rule）**：**两进两出**（两个质子靠近该氧原子，两个远离）。

把它抽象为二维正方晶格（$N_x \times N_y$）上的经典统计模型：每条格边放置一个指向箭头（$\uparrow/\downarrow$ 表示垂直边，$\rightarrow/\leftarrow$ 表示水平边，分别同构于自旋-$1/2$ 基矢 $\lvert\uparrow\rangle, \lvert\downarrow\rangle$）。在每个格点（顶点）处，四条相连边共有 $2^4 = 16$ 种箭头组合，冰规则“流入箭头数 = 流出箭头数 = 2”精确筛选出 **6 种允许顶点构形**，故名**六顶点模型（six-vertex model）**。按对称性将 6 种顶点配以 Boltzmann 权重 $w_\alpha = e^{-\beta \varepsilon_\alpha}$（$\beta \equiv 1/(k_B T)$，零外场对称六顶点模型满足箭头全反转不变 $w_1=w_2=a,\ w_3=w_4=b,\ w_5=w_6=c$）：

| 顶点编号 | 左边（辅助入） | 下边（物理入） | 右边（辅助出） | 上边（物理出） | Boltzmann 权重 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | $\uparrow$（右指） | $\uparrow$（上指） | $\uparrow$（右指） | $\uparrow$（上指） | $a$ |
| 2 | $\downarrow$（左指） | $\downarrow$（下指） | $\downarrow$（左指） | $\downarrow$（下指） | $a$ |
| 3 | $\uparrow$（右指） | $\downarrow$（下指） | $\uparrow$（右指） | $\downarrow$（下指） | $b$ |
| 4 | $\downarrow$（左指） | $\uparrow$（上指） | $\downarrow$（左指） | $\uparrow$（上指） | $b$ |
| 5 | $\uparrow$（右指） | $\downarrow$（下指） | $\downarrow$（左指） | $\uparrow$（上指） | $c$ |
| 6 | $\downarrow$（左指） | $\uparrow$（上指） | $\uparrow$（右指） | $\downarrow$（下指） | $c$ |

经典配分函数为 $Z = \sum_{\text{构形}} \prod_{\text{顶点}} w(\text{顶点})$。把每个顶点的四条边看作两维辅助空间 $V_1 \cong \mathbb{C}^2$（水平边）与两维物理空间 $V_2 \cong \mathbb{C}^2$（垂直边）的输入与输出，这 6 个权重就组装成一个作用在 $\mathbb{C}^2 \otimes \mathbb{C}^2$ 上的 $4 \times 4$ 矩阵——**$R$-矩阵**（基矢序 $\{\lvert\uparrow\uparrow\rangle, \lvert\uparrow\downarrow\rangle, \lvert\downarrow\uparrow\rangle, \lvert\downarrow\downarrow\rangle\}$）：

$$R = \begin{pmatrix} a & 0 & 0 & 0 \\ 0 & b & c & 0 \\ 0 & c & b & 0 \\ 0 & 0 & 0 & a \end{pmatrix}.$$

冰规则的代数翻译就是 $R$ 保持总自旋 $z$ 分量守恒（呈分块对角 $1 \oplus 2 \oplus 1$ 结构）。现用第 2.4 节的统一函数 $\varphi(u)$ 对三个权重作**谱参数（spectral parameter）**参数化：

$$\boxed{\;R(u) = \begin{pmatrix} \varphi(u+\eta) & 0 & 0 & 0 \\ 0 & \varphi(u) & \varphi(\eta) & 0 \\ 0 & \varphi(\eta) & \varphi(u) & 0 \\ 0 & 0 & 0 & \varphi(u+\eta) \end{pmatrix}\;}$$

检查组合量 $\frac{a^2 + b^2 - c^2}{2ab}$！以 $\varphi(u) = \sinh u$ 为例：

$$\frac{\sinh^2(u+\eta) + \sinh^2 u - \sinh^2\eta}{2\sinh(u+\eta)\sinh u} = \frac{\cosh(2u+2\eta) + \cosh(2u) - \cosh(2\eta) - 1}{2\bigl[\cosh(2u+\eta) - \cosh\eta\bigr]} = \cosh\eta = \Delta,$$

其中利用了 $\cosh(2u+2\eta) + \cosh(2u) = 2\cosh(2u+\eta)\cosh\eta$ 与 $\cosh(2\eta) + 1 = 2\cosh^2\eta$！对 $\varphi(u) = \sin u$ 和 $\varphi(u) = u$ 同样恒等于 $\Delta$。换言之，固定模型各向异性 $\Delta$ 后，谱参数 $u$ 扫出一条一维的权重曲线 $(a(u), b(u), c(u))$——**整条曲线上的所有六顶点模型竟然共享同一组本征态！**

在讨论对易性之前，先检验 $R(u)$ 在 $u = 0$ 处的**正则性（regularity）**：由于 $\varphi(0) = 0$，

$$R(0) = \begin{pmatrix} \varphi(\eta) & 0 & 0 & 0 \\ 0 & 0 & \varphi(\eta) & 0 \\ 0 & \varphi(\eta) & 0 & 0 \\ 0 & 0 & 0 & \varphi(\eta) \end{pmatrix} = \varphi(\eta)\, P_{\mathrm{flip}},$$

其中 $P_{\mathrm{flip}}$ 是 $\mathbb{C}^2 \otimes \mathbb{C}^2$ 上的**置换算符**（$P_{\mathrm{flip}}\lvert\alpha\rangle\otimes\lvert\beta\rangle = \lvert\beta\rangle\otimes\lvert\alpha\rangle$）。这一看似不起眼的性质，正是把二维经典传递矩阵压缩成一维局域量子哈密顿量的关键齿轮。

### 3.2 Yang–Baxter 方程及其双重物理意义

在三重张量积空间 $V_1 \otimes V_2 \otimes V_3 \cong (\mathbb{C}^2)^{\otimes 3}$ 中，记 $R_{ab}(u)$ 表示 $R(u)$ 作用在第 $a, b$ 两个空间而在第三个空间为单位算符。上述六顶点 $R$-矩阵满足统计力学与数学物理中最著名的代数恒等式——**Yang–Baxter 方程（YBE）**：

$$\boxed{\;R_{12}(u - v)\, R_{13}(u)\, R_{23}(v) = R_{23}(v)\, R_{13}(u)\, R_{12}(u - v)\;}$$

YBE 拥有两副截然不同却彼此等价的物理面孔：

**1. 一维量子多体散射的因式分解条件（杨振宁 1967）**：把 $V_1, V_2, V_3$ 看作三个携带内部自由度（如自旋或味指标）的粒子，把 $R_{ab}(u_a - u_b)$ 看作粒子 $a$ 与 $b$ 的两体散射算符。三粒子碰撞可以按 $(12)\to(13)\to(23)$ 或 $(23)\to(13)\to(12)$ 两种时间顺序拆解为三次两体散射。当粒子携带内部指标时，两体散射矩阵彼此不再对易；YBE 正是要求两种拆解顺序给出完全相同的三体散射振幅，从而保证了多体散射可无衍射地因式分解为两体散射之积（对于单组分标量 $S$-矩阵，YBE 平凡成立；对于嵌套/多组分系统如 Hubbard 模型，YBE 则是真正的非平凡约束）。

**2. 二维经典传递矩阵的对易条件（Baxter 1972）**：把 $V_1, V_2$ 看作两行相邻的水平辅助空间，$V_3$ 看作一列垂直物理空间，$R_{12}(u-v)$ 充当把两行顺序互换的**交织算符（intertwiner）**。只要单列满足 YBE，就能像拉拉链一样把 $R_{12}(u-v)$ 从整条长链的左端拉到右端，一举证出不同谱参数的行传递矩阵彼此对易！

**显式验证 XXX 情形（$\varphi(u) = u, \eta = i$）的 YBE**：此时 $R(u) = u I + i P$（简记 $P_{\mathrm{flip}}$ 为 $P$）。将 YBE 左端展开：

$$R_{12}(u-v)R_{13}(u)R_{23}(v) = \bigl((u-v)I + i P_{12}\bigr)(uI + i P_{13})(vI + i P_{23})$$

$$= (u-v)uv\,I + i(u-v)v\,P_{13} + i(u-v)u\,P_{23} + i uv\,P_{12} - (u-v)P_{13}P_{23} - v\,P_{12}P_{13} - u\,P_{12}P_{23} - i\,P_{12}P_{13}P_{23}.$$

再将右端展开：

$$R_{23}(v)R_{13}(u)R_{12}(u-v) = (vI + i P_{23})(uI + i P_{13})\bigl((u-v)I + i P_{12}\bigr)$$

$$= (u-v)uv\,I + i(u-v)v\,P_{13} + i(u-v)u\,P_{23} + i uv\,P_{12} - (u-v)P_{23}P_{13} - v\,P_{13}P_{12} - u\,P_{23}P_{12} - i\,P_{23}P_{13}P_{12}.$$

对照各阶项：
- 零次与一次项（$I, P_{12}, P_{13}, P_{23}$）完全相同；
- 三次项：$P_{12}P_{13}P_{23}$ 与 $P_{23}P_{13}P_{12}$ 作用在任意基矢 $\lvert\alpha,\beta,\gamma\rangle$ 上均给出 $\lvert\gamma,\beta,\alpha\rangle = P_{13}\lvert\alpha,\beta,\gamma\rangle$，故相等；
- 二次项：记对称群 $S_3$ 的两个三循环为 $C_+ \equiv P_{12}P_{23} = P_{13}P_{12} = P_{23}P_{13}$（将 $\lvert\alpha,\beta,\gamma\rangle \mapsto \lvert\gamma,\alpha,\beta\rangle$）与 $C_- \equiv P_{13}P_{23} = P_{12}P_{13} = P_{23}P_{12}$（将 $\lvert\alpha,\beta,\gamma\rangle \mapsto \lvert\beta,\gamma,\alpha\rangle$）。于是左端二次项为 $-(u-v)C_- - v C_- - u C_+ = -u(C_+ + C_-)$，右端二次项为 $-(u-v)C_+ - v C_+ - u C_- = -u(C_+ + C_-)$，含 $v$ 的系数精确抵消，两端恒等！

一般三角/双曲六顶点 $R$-矩阵的 YBE 验证留给直接的 $8\times 8$ 分块核对（利用 $\varphi$ 的加法公式），本质完全相同。

### 3.3 单值矩阵、RTT 关系与对易传递矩阵族

引入一条长为 $L$ 的物理自旋链 $\mathcal{H} = \bigotimes_{k=1}^L V_k$（每个 $V_k \cong \mathbb{C}^2$），允许每个格点带有任意**非均匀性参数（inhomogeneity）** $\xi_k \in \mathbb{C}$。另取一个两维辅助空间 $V_a \cong \mathbb{C}^2$，构造整行的**单值矩阵（monodromy matrix）**：

$$T_a(u) \equiv R_{aL}(u - \xi_L)\, R_{a, L-1}(u - \xi_{L-1}) \cdots R_{a1}(u - \xi_1) = \begin{pmatrix} A(u) & B(u) \\ C(u) & D(u) \end{pmatrix}_a.$$

这里的 $A(u), B(u), C(u), D(u)$ 不再是数，而是作用在 $2^L$ 维物理量子空间 $\mathcal{H}$ 上的算符！现在取两个辅助空间 $V_a, V_b$，考察 $R_{ab}(u-v) T_a(u) T_b(v)$。由于 $R_{ak}$ 与 $R_{bl}$ 在 $k \neq l$ 时作用在不同的物理格点上而彼此对易，我们可以将 $T_a(u)T_b(v)$ 重排成逐格点乘积，再从第 $L$ 个格点到第 $1$ 个格点依次反复应用 YBE（$R_{ab}(u-v)R_{ak}(u-\xi_k)R_{bk}(v-\xi_k) = R_{bk}(v-\xi_k)R_{ak}(u-\xi_k)R_{ab}(u-v)$）：

$$R_{ab}(u-v)\, T_a(u)\, T_b(v) = R_{ab}(u-v)\prod_{k=L}^{1}\bigl(R_{ak}(u-\xi_k)R_{bk}(v-\xi_k)\bigr) = \prod_{k=L}^{1}\bigl(R_{bk}(v-\xi_k)R_{ak}(u-\xi_k)\bigr) R_{ab}(u-v),$$

从而得到量子逆散射方法（QISM）的核心代数方程——**RTT 关系**：

$$\boxed{\;R_{ab}(u - v)\, T_a(u)\, T_b(v) = T_b(v)\, T_a(u)\, R_{ab}(u - v)\;}$$

现在引入对角扭转矩阵 $K_\phi \equiv \operatorname{diag}(1, \kappa_\phi)$。因为 $R(u)$ 仅含 $\lvert\uparrow\uparrow\rangle\langle\uparrow\uparrow\rvert$ 等保持 $S_a^z + S_b^z$ 守恒的项，故 $[R_{ab}(u), K_{\phi, a} K_{\phi, b}] = 0$。定义扭转周期链的**行传递矩阵（row-to-row transfer matrix）**：

$$\tau(u) \equiv \operatorname{tr}_a\!\bigl(K_{\phi, a}\, T_a(u)\bigr) = A(u) + \kappa_\phi\, D(u).$$

只需两行代数即可证明**传递矩阵对易定理**：在 RTT 关系左侧同乘 $K_{\phi, a} K_{\phi, b}$、右侧乘以 $R_{ab}(u-v)^{-1}$（对非奇异 $u - v \neq \pm\eta$），对 $V_a \otimes V_b$ 取迹并利用迹的循环不变性与 $[R_{ab}, K_{\phi, a} K_{\phi, b}] = 0$：

$$\tau(u)\,\tau(v) = \operatorname{tr}_{ab}\!\bigl(K_{\phi, a}K_{\phi, b}\, T_a(u)\, T_b(v)\bigr) = \operatorname{tr}_{ab}\!\bigl(R_{ab}(u-v)^{-1} K_{\phi, a}K_{\phi, b}\, T_b(v)\, T_a(u)\, R_{ab}(u-v)\bigr)$$

$$= \operatorname{tr}_{ab}\!\bigl(K_{\phi, a}K_{\phi, b}\, T_b(v)\, T_a(u)\bigr) = \tau(v)\,\tau(u),$$

由关于 $u, v$ 的解析延拓，对一切复数 $u, v \in \mathbb{C}$ 严格成立

$$\boxed{\;\bigl[\tau(u),\, \tau(v)\bigr] = 0\;}$$

（物理意义上，经典二维六顶点模型在 $N_y$ 行周期链上的配分函数正是 $Z = \operatorname{tr}_{\mathcal{H}}\bigl(\tau(u)^{N_y}\bigr)$；而同一族对易矩阵 $\tau(u)$ 竟然同时编码了一维量子 XXZ 链的全部动力学！）

### 3.4 从传递矩阵对数导数提取 XXZ 哈密顿量与无穷守恒荷

回到**均匀链极限**（$\xi_1 = \dots = \xi_L = 0$），看看 $\tau(u)$ 在 $u = 0$ 附近隐藏着什么。

首先计算 $\tau(0)$：利用正则性 $R_{ak}(0) = \varphi(\eta) P_{ak}$，有 $T_a(0) = \varphi(\eta)^L P_{aL} P_{a, L-1}\cdots P_{a1}$。将其作用在任意计算基矢 $\lvert\alpha\rangle_a \otimes \lvert s_1, s_2, \dots, s_L\rangle$ 上：
- $P_{a1}$ 把 $a$ 与 $1$ 交换，辅助空间变成 $s_1$，格点 $1$ 变成 $\alpha$；
- $P_{a2}$ 把 $a$ 与 $2$ 交换，辅助空间变成 $s_2$，格点 $2$ 变成 $s_1$；
- 依此类推直至 $P_{aL}$，最终得到 $\lvert s_L\rangle_a \otimes \lvert\alpha, s_1, s_2, \dots, s_{L-1}\rangle$。

左乘 $K_{\phi, a}$ 后对辅助空间取迹，强制 $\alpha = s_L$ 并带出系数 $(K_\phi)_{s_L, s_L}$：

$$\tau(0)\lvert s_1, s_2, \dots, s_L\rangle = \varphi(\eta)^L (K_\phi)_{s_L, s_L}\,\lvert s_L, s_1, \dots, s_{L-1}\rangle.$$

也就是说，$\tau(0) = \varphi(\eta)^L \mathcal{U}\, K_{\phi, L}$，其中 $\mathcal{U}$ 是将整条链右移一格的**晶格平移算符**（动量算符的指数 $\mathcal{U} = e^{-i\hat{P}}$），因此 $\tau(0)^{-1} = \varphi(\eta)^{-L} K_{\phi, L}^{-1}\mathcal{U}^{-1}$。

接下来求导 $\tau'(0) = \left.\frac{\mathrm{d}\tau(u)}{\mathrm{d}u}\right\rvert_{u=0}$。由乘积求导法则，

$$\tau'(0) = \varphi(\eta)^{L-1}\sum_{j=1}^{L} \operatorname{tr}_a\!\bigl(K_{\phi, a}\, P_{aL}\cdots P_{a, j+1}\, R'_{aj}(0)\, P_{a, j-1}\cdots P_{a1}\bigr),$$

其中

$$R'(0) = \begin{pmatrix} \varphi'(\eta) & 0 & 0 & 0 \\ 0 & \varphi'(0) & 0 & 0 \\ 0 & 0 & \varphi'(0) & 0 \\ 0 & 0 & 0 & \varphi'(\eta) \end{pmatrix} = \operatorname{diag}(\Delta, 1, 1, \Delta).$$

现在逐项计算 $\varphi(\eta)\tau'(0)\tau(0)^{-1}$ 作用在任意基矢 $\lvert t_1, \dots, t_L\rangle$ 上。先作用 $\tau(0)^{-1}$ 得到 $\varphi(\eta)^{-L}(K_\phi^{-1})_{t_1, t_1}\lvert t_2, \dots, t_L, t_1\rangle$：

**1. 体内项（$1 \le j \le L-1$）**：在第 $j$ 项中，$P_{a, j-1}\cdots P_{a1}$ 先将 $\lvert\alpha\rangle_a\lvert t_2,\dots,t_L,t_1\rangle$ 移成辅助空间为 $t_j$、第 $j$ 格点为 $t_{j+1}$ 的构形；对角矩阵 $R'_{aj}(0)$ 乘上系数 $r(t_j, t_{j+1})$（同向为 $\Delta$，反向为 $1$），而不交换 $t_j$ 与 $t_{j+1}$！随后剩余的 $P_{aL}\cdots P_{a, j+1}$ 恰将 $t_j$ 放到格点 $j+1$、将 $t_{j+1}$ 留在格点 $j$，并将 $t_1$ 送入辅助空间 $a$；最后 $K_{\phi, a}$ 给出 $(K_\phi)_{t_1, t_1}$ 与 $(K_\phi^{-1})_{t_1, t_1}$ 精确相消，取迹令 $\alpha = t_1$。净效果恰好是只作用于相邻格点 $(j, j+1)$ 的局域两体算符 $P_{j, j+1} R'_{j, j+1}(0)$！

**2. 边界项（$j = L$）**：$P_{a, L-1}\cdots P_{a1}$ 将辅助空间送入 $t_L$、格点 $L$ 仍为 $t_1$；$R'_{aL}(0)$ 乘上 $r(t_L, t_1)$；$K_{\phi, a}$ 乘上 $(K_\phi)_{t_L, t_L}$；取迹令 $\alpha = t_L$。合并前面的 $(K_\phi^{-1})_{t_1, t_1}$，当 $t_1 = t_L$ 时扭转因子抵消给出 $\Delta$，当 $t_1 = \uparrow, t_L = \downarrow$ 时给出 $\kappa_\phi\lvert\downarrow,\dots,\uparrow\rangle$，当 $t_1 = \downarrow, t_L = \uparrow$ 时给出 $\kappa_\phi^{-1}\lvert\uparrow,\dots,\downarrow\rangle$——这正是 $K_{\phi, L}^{-1} P_{L, 1} R'_{L, 1}(0) K_{\phi, L}$！

将 $P R'(0)$ 用 Pauli 矩阵展开：

$$P R'(0) = \begin{pmatrix} \Delta & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & \Delta \end{pmatrix} = \frac{1}{2}\bigl(\sigma^x\otimes\sigma^x + \sigma^y\otimes\sigma^y + \Delta\,\sigma^z\otimes\sigma^z + \Delta\,I\bigr).$$

对 $j = 1, \dots, L$ 求和，并记无量纲移位 XXZ 哈密顿量（使 $\lvert 0\rangle$ 能量为零，与反铁磁哈密顿量通过 $H_{\mathrm{AF}} = E_0 - \frac{J}{2} H_L$ 精确关联）为

$$H_L \equiv -\frac{1}{2}\sum_{j=1}^{L}\Bigl(\sigma_j^x \sigma_{j+1}^x + \sigma_j^y \sigma_{j+1}^y + \Delta(\sigma_j^z \sigma_{j+1}^z - 1)\Bigr) = \frac{2}{J}\bigl(E_0\,\mathrm{id} - H_{\mathrm{AF}}\bigr)$$

（采用第 2.1 节的扭转边界条件 $\sigma_{L+1}^+ = \kappa_\phi^{-1}\sigma_1^+, \sigma_{L+1}^- = \kappa_\phi\sigma_1^-$），立得**对数导数恒等式**：

$$\boxed{\;\varphi(\eta)\,\tau'(0)\,\tau(0)^{-1} = \varphi(\eta)\left.\frac{\mathrm{d}}{\mathrm{d}u}\ln\tau(u)\right\rvert_{u=0} = L\Delta\,\mathrm{id} - H_L\;}$$

**量子可积性的真正本质**于此刻豁然开朗！因为 $[\tau(u), \tau(v)] = 0$，将 $\ln\tau(u)$ 在 $u = 0$ 附近做 Taylor 展开：

$$\ln\tau(u) = \ln\tau(0) + \sum_{n=1}^{\infty} \frac{u^n}{n!}\, Q_n, \qquad Q_n \equiv \left.\frac{\mathrm{d}^n}{\mathrm{d}u^n}\ln\tau(u)\right\rvert_{u=0},$$

那么：
- $Q_0 = \ln\tau(0)$ 给出总动量算符（除常数外为 $-i\hat{P}$）；
- $Q_1 = \tau'(0)\tau(0)^{-1}$ 给出两体最近邻 XXZ 哈密顿量 $H_L$（从而给出 $H_{\mathrm{AF}}$）；
- $Q_2$ 是三体局域算符（对应能量流算符），一般地 $Q_n$ 涉及至多 $n+1$ 个相邻格点，是一整串**局域、广延且两两对易的守恒荷**：

$$[Q_m, Q_n] = 0, \qquad [H_{\mathrm{AF}}, Q_n] = 0 \qquad (\forall\, m, n \ge 0).$$

正如经典 Liouville 可积系统拥有与自由度数目相等的对合守恒量一样，量子可积自旋链因为拥有一整族由 YBE 生成的局域守恒荷，在非平衡演化中不会热化到常规 Gibbs 系综（与[第 18 章](18-origin-of-equilibrium-eth.md)的本征态热化假说 ETH 形成鲜明对照），而是弛豫到包含全部守恒荷化学势的**广义 Gibbs 系综（GGE）**，同时在平衡热力学中允许我们完全绕开指数级维度灾难、精确求解自由能与激发谱。

---

## 4. 代数 Bethe Ansatz（ABA）与开链反射方程

有了 RTT 关系和 $[\tau(u), \tau(v)] = 0$，我们不再需要像 1931 年那样在 $2^L$ 维坐标空间里逐个检查相邻构形的波函数拼接，而是可以直接把 $B(u)$ 当作广义产生算符，在纯粹的代数层面一步到位同时求出 $\tau(u)$（因而也是 $H_{\mathrm{AF}}$ 与全部 $Q_n$）的精确本征态与本征值！这就是 Faddeev 学派于 1979 年建立的**代数 Bethe Ansatz（ABA）**。

### 4.1 从 RTT 关系提取核心对易规则

将 $4 \times 4$ 矩阵方程 $R_{ab}(u-v) T_a(u) T_b(v) = T_b(v) T_a(u) R_{ab}(u-v)$ 按矩阵元展开（简记 $a(u) = \varphi(u+\eta), b(u) = \varphi(u), c(u) = \varphi(\eta)$），其中

$$T_a(u)T_b(v) = \begin{pmatrix} A(u)A(v) & A(u)B(v) & B(u)A(v) & B(u)B(v) \\ A(u)C(v) & A(u)D(v) & B(u)C(v) & B(u)D(v) \\ C(u)A(v) & C(u)B(v) & D(u)A(v) & D(u)B(v) \\ C(u)C(v) & C(u)D(v) & D(u)C(v) & D(u)D(v) \end{pmatrix},$$

$$T_b(v)T_a(u) = \begin{pmatrix} A(v)A(u) & B(v)A(u) & A(v)B(u) & B(v)B(u) \\ C(v)A(u) & D(v)A(u) & C(v)B(u) & D(v)B(u) \\ A(v)C(u) & B(v)C(u) & A(v)D(u) & B(v)D(u) \\ C(v)C(u) & D(v)C(u) & C(v)D(u) & D(v)D(u) \end{pmatrix}.$$

我们只需要从中挑出三条关键关系：

**1. $(1, 4)$ 元**：$a(u-v) B(u) B(v) = B(v) B(u) a(u-v)$，故不同谱参数的产生算符彼此对易：

$$\bigl[B(u),\, B(v)\bigr] = 0.$$

**2. $(1, 3)$ 元**：$a(u-v) B(u) A(v) = c(u-v) B(v) A(u) + b(u-v) A(v) B(u)$。解出 $A(v)B(u)$ 再交换 $u \leftrightarrow v$，利用 $\varphi$ 的奇函数性质 $a(v-u)/b(v-u) = \varphi(u-v-\eta)/\varphi(u-v)$ 以及 $-c(v-u)/b(v-u) = \varphi(\eta)/\varphi(u-v)$，得到

$$A(u)\,B(v) = \underbrace{\frac{\varphi(u - v - \eta)}{\varphi(u - v)}\, B(v)\,A(u)}_{\text{wanted 项}} + \underbrace{\frac{\varphi(\eta)}{\varphi(u - v)}\, B(u)\,A(v)}_{\text{unwanted 项}}.$$

**3. $(3, 4)$ 元**：$c(u-v) B(u) D(v) + b(u-v) D(u) B(v) = a(u-v) B(v) D(u)$。直接解出 $D(u)B(v)$，得到

$$D(u)\,B(v) = \underbrace{\frac{\varphi(u - v + \eta)}{\varphi(u - v)}\, B(v)\,D(u)}_{\text{wanted 项}} - \underbrace{\frac{\varphi(\eta)}{\varphi(u - v)}\, B(u)\,D(v)}_{\text{unwanted 项}}.$$

仔细端详这两条交换规则的结构：在第一项（**wanted 项**）中，$A(u)$ 或 $D(u)$ 顺利穿过 $B(v)$ 并保持各自原来的谱参数不变；而在第二项（**unwanted 项**）中，$A/D$ 与 $B$ 交换了谱参数（变成了 $B(u)$）！若只有 wanted 项，那么 $\prod_j B(v_j)\lvert 0\rangle$ 立刻就是 $A(u)$ 和 $D(u)$ 各自的本征态；正是 unwanted 项把两者耦合起来，要求 $\tau(u) = A(u) + \kappa_\phi D(u)$ 的两类 unwanted 项精确抵消。

### 4.2 伪真空、Bethe 态构造与本征值公式

把单格点 $R$-矩阵写成辅助空间 $V_a$ 中的 $2\times 2$ 算符矩阵（矩阵元作用在物理格点 $V_k$ 上）：

$$R_{ak}(u - \xi_k) = \begin{pmatrix} \varphi(u-\xi_k+\eta)P_k^\uparrow + \varphi(u-\xi_k)P_k^\downarrow & \varphi(\eta)\,\sigma_k^- \\ \varphi(\eta)\,\sigma_k^+ & \varphi(u-\xi_k)P_k^\uparrow + \varphi(u-\xi_k+\eta)P_k^\downarrow \end{pmatrix}_a,$$

其中 $P_k^{\uparrow,\downarrow} = \frac{1}{2}(1 \pm \sigma_k^z)$。当它作用在单格点上自旋态 $\lvert\uparrow\rangle_k$ 时，左下角 $\sigma_k^+\lvert\uparrow\rangle_k = 0$，变成上三角矩阵；右上角 $\sigma_k^-\lvert\uparrow\rangle_k = \lvert\downarrow\rangle_k$ 则翻转一个自旋。将 $L$ 个上三角矩阵连乘，立即得到单值矩阵 $T_a(u)$ 在全上伪真空 $\lvert 0\rangle = \lvert\uparrow\cdots\uparrow\rangle$ 上的精确作用：

$$A(u)\lvert 0\rangle = \Phi(u+\eta)\lvert 0\rangle, \qquad D(u)\lvert 0\rangle = \Phi(u)\lvert 0\rangle, \qquad C(u)\lvert 0\rangle = 0,$$

其中定义了标量真空函数（对均匀链 $\xi_k = 0$ 即 $\Phi(u) = \varphi(u)^L$）：

$$\Phi(u) \equiv \prod_{k=1}^{L} \varphi(u - \xi_k).$$

而 $B(u)\lvert 0\rangle$ 正是携带谱参数 $u$ 的单个离壳（off-shell）磁振子叠加态。现构造 $M$-磁振子 **代数 Bethe 态**：

$$\lvert v_1, v_2, \dots, v_M\rangle \equiv B(v_1) B(v_2) \cdots B(v_M)\lvert 0\rangle.$$

将 $A(u)$ 从左向右依次推过全部 $M$ 个 $B(v_j)$ 直至作用在 $\lvert 0\rangle$ 上。每次穿过 $B(v_j)$ 都有 wanted 与 unwanted 两种分支，但结果必然形如

$$A(u)\prod_{j=1}^{M} B(v_j)\lvert 0\rangle = \Phi(u+\eta)\prod_{j=1}^{M}\frac{\varphi(u - v_j - \eta)}{\varphi(u - v_j)}\prod_{j=1}^{M} B(v_j)\lvert 0\rangle + \sum_{j=1}^{M} M_j^{(A)}\, B(u)\prod_{\substack{k=1 \\ k \neq j}}^{M} B(v_k)\lvert 0\rangle.$$

如何一口气算出系数 $M_j^{(A)}$ 而无需穷举 $2^M - 1$ 条中间路径？利用 $[B(v_a), B(v_b)] = 0$ 的神奇对称性！把我们要跟踪的 $B(v_j)$ 提前调换到最左端：$\prod_k B(v_k) = B(v_j)\prod_{k\neq j} B(v_k)$。此时，要想最终态里出现 $B(u)$ 而不出现 $B(v_j)$，**唯一可能的路径**就是在第一步穿过 $B(v_j)$ 时选择 unwanted 项（把 $A(u)B(v_j)$ 变成 $\frac{\varphi(\eta)}{\varphi(u-v_j)}B(u)A(v_j)$），然后在接下来穿过其余 $M-1$ 个 $B(v_k)$（$k \neq j$）时全部选择 wanted 项（否则 $v_j$ 又会被丢回 $B$ 算符里，无法消掉 $B(v_j)$）！因此无需任何组合繁算，瞬间读出精确系数：

$$M_j^{(A)} = \frac{\varphi(\eta)}{\varphi(u - v_j)}\,\Phi(v_j + \eta)\prod_{\substack{k=1 \\ k \neq j}}^{M}\frac{\varphi(v_j - v_k - \eta)}{\varphi(v_j - v_k)}.$$

完全同理，将 $\kappa_\phi D(u)$ 推过 $\prod_{j=1}^M B(v_j)$，得到

$$\kappa_\phi D(u)\prod_{j=1}^{M} B(v_j)\lvert 0\rangle = \kappa_\phi\Phi(u)\prod_{j=1}^{M}\frac{\varphi(u - v_j + \eta)}{\varphi(u - v_j)}\prod_{j=1}^{M} B(v_j)\lvert 0\rangle + \sum_{j=1}^{M} M_j^{(D)}\, B(u)\prod_{\substack{k=1 \\ k \neq j}}^{M} B(v_k)\lvert 0\rangle,$$

其中

$$M_j^{(D)} = -\kappa_\phi\,\frac{\varphi(\eta)}{\varphi(u - v_j)}\,\Phi(v_j)\prod_{\substack{k=1 \\ k \neq j}}^{M}\frac{\varphi(v_j - v_k + \eta)}{\varphi(v_j - v_k)}.$$

把两式相加，得 $\tau(u) = A(u) + \kappa_\phi D(u)$ 作用在 $\lvert v_1,\dots,v_M\rangle$ 上的结果。令每一项 unwanted 系数相消（$M_j^{(A)} + M_j^{(D)} = 0$，对 $j = 1, \dots, M$）：

$$\Phi(v_j + \eta)\prod_{k\neq j}\varphi(v_j - v_k - \eta) = \kappa_\phi\,\Phi(v_j)\prod_{k\neq j}\varphi(v_j - v_k + \eta),$$

即

$$\frac{\Phi(v_j + \eta)}{\Phi(v_j)} = \kappa_\phi \prod_{\substack{k=1 \\ k \neq j}}^{M} \frac{\varphi(v_j - v_k + \eta)}{\varphi(v_j - v_k - \eta)} \qquad (j = 1, \dots, M).$$

在均匀链 $\xi_k = 0$ 下，这就是第 2.4 节从坐标 Bethe Ansatz 辛苦推出的 Bethe Ansatz 方程！同时，wanted 项直接给出周期链传递矩阵的**精确本征值公式**：

$$\boxed{\;\Lambda^{\mathrm{per}}(u) = \Phi(u+\eta)\prod_{j=1}^{M}\frac{\varphi(u - v_j - \eta)}{\varphi(u - v_j)} + \kappa_\phi\,\Phi(u)\prod_{j=1}^{M}\frac{\varphi(u - v_j + \eta)}{\varphi(u - v_j)}\;}$$

**一致性验算（动量与能量）**：在均匀链（$L \ge 2$）中，$\Phi(u) = \varphi(u)^L$ 及其一阶导数在 $u = 0$ 处均为零，故 $\Lambda^{\mathrm{per}}(0)$ 与 $(\Lambda^{\mathrm{per}})'(0)$ 完全由第一项决定。直接求值与求对数导数：

$$\frac{\Lambda^{\mathrm{per}}(0)}{\varphi(\eta)^L} = \prod_{j=1}^{M}\frac{\varphi(-v_j-\eta)}{\varphi(-v_j)} = \prod_{j=1}^{M}\frac{\varphi(v_j+\eta)}{\varphi(v_j)} = e^{-i P},$$

$$\varphi(\eta)\frac{(\Lambda^{\mathrm{per}})'(0)}{\Lambda^{\mathrm{per}}(0)} = L\varphi'(\eta) + \varphi(\eta)\sum_{j=1}^{M}\left(\frac{\varphi'(-v_j-\eta)}{\varphi(-v_j-\eta)} - \frac{\varphi'(-v_j)}{\varphi(-v_j)}\right) = L\Delta - \sum_{j=1}^{M}\varphi(\eta)\left(\frac{\varphi'(v_j+\eta)}{\varphi(v_j+\eta)} - \frac{\varphi'(v_j)}{\varphi(v_j)}\right).$$

对照第 3.4 节的 $\varphi(\eta)\tau'(0)\tau(0)^{-1} = L\Delta\,\mathrm{id} - H_L$ 与第 2.4 节的恒等式 $\varphi'(v+\eta)\varphi(v) - \varphi(v+\eta)\varphi'(v) = -\varphi(\eta)$，立即读出 $H_L$ 与 $H_{\mathrm{AF}}$ 的精确本征能量：

$$\mathcal{E}_L = -\sum_{j=1}^{M}\frac{\varphi(\eta)^2}{\varphi(v_j)\varphi(v_j+\eta)} = \sum_{j=1}^{M} 2(\Delta - \cos p_j), \qquad E - E_0 = -\frac{J}{2}\mathcal{E}_L = \sum_{j=1}^{M} J(\cos p_j - \Delta).$$

两套截然不同的方法——坐标波函数拼接与纯代数 RTT 交换——在每一个符号与系数上严丝合缝地吻合。

### 4.3 开边界 XXZ 链与 Sklyanin 双行传递矩阵

上述构造严重依赖周期性边界（对辅助空间取迹把左端接回右端）。如果链是断开的，并在两端施加边界磁场 $h_\pm$，量子可积性会崩塌吗？1988 年 Sklyanin 给出了肯定回答：只需在两条边界引入满足**反射方程**的边界散射矩阵，就能构造一族对易的**双行传递矩阵**。

粒子撞到链的右端（或左端）时，快度从 $u$ 反射为 $-u$，其内部自旋经历边界反射矩阵 $K_-(u) \in \operatorname{End}(\mathbb{C}^2)$ 的作用。为了保证两个粒子先相互散射再撞墙与先撞墙再相互散射结果一致，反射矩阵必须满足 **Boundary Yang–Baxter Equation（BYBE，又称反射方程）**：

$$R_{12}(u - v)\, K_{-, 1}(u)\, R_{21}(u + v)\, K_{-, 2}(v) = K_{-, 2}(v)\, R_{12}(u + v)\, K_{-, 1}(u)\, R_{21}(u - v),$$

其中对我们的对称六顶点 $R$-矩阵有 $R_{21}(u) = P R_{12}(u) P = R_{12}(u)$。对应纵向端场 $h_-$ 的最简对角解为

$$K_-(u; \zeta_-) = \begin{pmatrix} \varphi(\zeta_- + u) & 0 \\ 0 & \varphi(\zeta_- - u) \end{pmatrix},$$

其中自由参数 $\zeta_-$ 控制左端磁场强度（在 XXX 情形 $K_-(u) = \operatorname{diag}(\zeta_- + u, \zeta_- - u)$，直接代入 BYBE 即可验证两端 $(2,3)$ 元均等于 $2u\varphi(\eta)(\zeta_-^2 - v^2)$）。另一端对应的对偶反射矩阵满足交叉对称形式的对偶反射方程，其解为 $K_+(u; \zeta_+) = K_-^{\mathrm{t}}(-u-\eta; \zeta_+) = \operatorname{diag}\bigl(\varphi(\zeta_+ - u - \eta), \varphi(\zeta_+ + u + \eta)\bigr)$。

利用前向单值矩阵 $U_a^\to(u) \equiv R_{aL}(u-\xi_L)\cdots R_{a1}(u-\xi_1)$ 与反向单值矩阵 $U_a^\leftarrow(u) \equiv R_{1a}(u+\xi_1)\cdots R_{La}(u+\xi_L)$，Sklyanin 定义了**双行传递矩阵（double-row transfer matrix）**：

$$\boxed{\;\tau^{\mathrm{op}}(u) \equiv \operatorname{tr}_a\!\Bigl(K_{+, a}(u)\, U_a^\to(u)\, K_{-, a}(u)\, U_a^\leftarrow(u)\Bigr)\;}$$

直观地看，辅助粒子从左向右穿过整条链，在右端经 $K_-$ 反射，再从右向左穿过整条链，在左端经 $K_+$ 反射闭合。Sklyanin 证明，由 YBE 与两端 BYBE 联合即可推出 $[\tau^{\mathrm{op}}(u), \tau^{\mathrm{op}}(v)] = 0$；在均匀极限 $\xi_k = 0$ 下，$\tau^{\mathrm{op}}(u)$ 在 $u = 0$ 处的一阶导数精确生成带纵向端场的开链 XXZ 哈密顿量 $H_{\mathrm{op}}$（其中端场强度与边界参数的关系为 $h_\pm \propto \varphi(\eta)\varphi'(\zeta_\pm)/\varphi(\zeta_\pm)$）。

借助与周期链平行的边界代数 Bethe Ansatz（把单行单值矩阵换成双行单值矩阵 $\mathcal{U}_a(u) = U_a^\to(u) K_{-, a}(u) U_a^\leftarrow(u)$），开链传递矩阵本征值具有反射对称性 $u \leftrightarrow -u - \eta$（即 $w = 2u + \eta \leftrightarrow -w$）。因此：
- 开链的 Bethe 根必然成对出现 $\pm w_j$（对应波函数中的入射波与墙面反射波配对）；
- 相应的 Baxter 多项式 $Q^{\mathrm{op}}(w) = \prod_{j=1}^M \varphi\bigl((w-w_j)/2\bigr)\varphi\bigl((w+w_j)/2\bigr)$ 是 $w$ 的**偶函数**，展开为单个偶变量（XXX 为 $w^2$、易轴为 $\cos w$、易面为 $\cosh w$）的 $M$ 次多项式。

这就导致了一个极其重要的几何事实：尽管开链的根成对出现、表面上次数翻倍，但受偶对称性约束，其容许 Baxter 多项式构成的线性空间维数**依然恰好是 $M + 1$**（射影空间同为 $\mathbb{CP}^M$），与周期链享有完全同构的多项式代数框架！

---

## 5. Baxter $T$–$Q$ 方程、融合传递矩阵与 Plücker 恒等式

在代数 Bethe Ansatz 中，本征值公式 $\Lambda^{\mathrm{per}}(u)$ 表面上带有极点 $u = v_j$，我们通过要求极点留数为零推出了 Bethe Ansatz 方程。1972 年 Baxter 提出了一个视角上的革命性翻转：与其死盯住分式里的单个根 $v_j$，不如把全部根打包进一个整函数/多项式 $Q(w)$，把极点消去条件整体改写成一条没有分母的**线性函数差分方程**。

### 5.1 从本征值公式到 Baxter $T$–$Q$ 方程

回到移位谱变量 $w \equiv 2u + \eta$ 与移位 Bethe 根 $w_j \equiv 2v_j + \eta$（使 $u - v_j = (w - w_j)/2$，$u - v_j \mp \eta = (w \mp 2\eta - w_j)/2$），定义 **Baxter $Q$-多项式**：

$$Q(w) \equiv \prod_{j=1}^{M} \varphi\!\left(\frac{w - w_j}{2}\right).$$

将其直接乘到第 4.2 节的本征值公式 $\Lambda^{\mathrm{per}}(u)$ 两端，分母中的 $\prod_{j=1}^M \varphi(u - v_j)$ 瞬间被干净消去，得到统领整个量子可积理论的 **Baxter $T$–$Q$ 方程**：

$$\boxed{\;\Lambda^{\mathrm{per}}(u)\, Q(w) = \Phi(u + \eta)\, Q(w - 2\eta) + \kappa_\phi\,\Phi(u)\, Q(w + 2\eta) \qquad (w = 2u + \eta)\;}$$

（在算符层面，Baxter 更进一步构造了与 $\tau(u)$ 对易的 **$Q$-算符** $\mathbf{Q}(w)$，满足算符方程 $\tau(u)\mathbf{Q}(w) = \Phi(u+\eta)\mathbf{Q}(w-2\eta) + \kappa_\phi\Phi(u)\mathbf{Q}(w+2\eta)$，上述方程即其在本征态上的本征值形式。）

为什么说 $T$–$Q$ 方程比单个 Bethe Ansatz 方程（BAE）**严格更强、更基本**？至少有两条核心理由：

**1. 无重根情形自动等价恢复 BAE**：因为矩阵元 $\tau(u)$ 是谱变量的整函数（多项式/三角多项式），其本征值 $\Lambda^{\mathrm{per}}(u)$ 在复平面上处处解析无极点。将 $w = w_j$（即 $u = v_j$）代入 $T$–$Q$ 方程，左端 $\Lambda^{\mathrm{per}}(v_j) Q(w_j) = 0$，于是右端必须为零：

$$\Phi(v_j + \eta)\, Q(w_j - 2\eta) + \kappa_\phi\,\Phi(v_j)\, Q(w_j + 2\eta) = 0.$$

只要 $Q(w)$ 没有重根且无“奇异根”（$w_j - w_k = \pm 2\eta$ 与 $\Phi(v_j)=0$ 碰撞），$Q(w_j \mp 2\eta)$ 均非零，利用 $\varphi(\eta)/\varphi(-\eta) = -1$ 约去公共因子，立即等价还原出第 4.2 节的 BAE。

**2. 根的退化与射影多项式空间 $\mathbb{CP}^M$ 的良定义性**：BAE 写成比值形式，一旦出现重根（$v_j = v_k$）、单位根共振（$\Delta = \cos(\pi p/q)$ 时精确弦与无穷远根）或简并本征空间（如 $\Delta = 1, \kappa_\phi = 1$ 时的 $SU(2)$ 多重态含无穷远根），BAE 就会出现 $0/0$ 奇异性，甚至出现满足 BAE 却不对应真实本征态的“伪解（unphysical solutions）”。相反，$T$–$Q$ 方程把问题转化成了**给定 $\Lambda^{\mathrm{per}}(u)$ 后在 $(M+1)$ 维多项式空间里求非零向量 $Q(w)$**（缩放 $Q \mapsto c\,Q$ 不改变方程，故解生活在紧致复射影空间 $\mathbb{CP}^M$ 中！）。在 $\mathbb{CP}^M$ 中，当外部参数（如扭转角 $\phi$、各向异性 $\Delta$ 或非均匀性 $\xi_k$）连续逼近奇异点或简并点时，多项式向量 $Q(w)$ 始终通过紧致性保持光滑或子序列收敛的良定义极限，永不发散！这一“以 $Q$-多项式的 $\mathbb{CP}^M$ 连续极限取代裸 BAE”的思想，正是 Li–Batchelor（2026，arXiv:2612.46352，§2 Lemma 2.1）严格处理根重合与简并情形的基石。

### 5.2 离散 Wronskian 与第二个线性无关解 $\widehat{Q}$

$T$–$Q$ 方程本质上是关于移位步长 $2\eta$ 的**二阶线性差分方程**！固定一条离散格点链（间距 $\eta$）：

$$u_i \equiv u_0 + i\eta, \qquad Q_i \equiv Q(2u_i - \eta) \qquad (i \in \mathbb{Z}).$$

对照 $w = 2u_i + \eta = 2u_{i+1} - \eta$，有 $Q(w) = Q_{i+1}$、$Q(w - 2\eta) = Q_i$、$Q(w + 2\eta) = Q_{i+2}$。记简写系数

$$a_i \equiv \Phi(u_i + \eta), \qquad d_i \equiv \kappa_\phi\,\Phi(u_i), \qquad \Lambda_i \equiv \Lambda^{\mathrm{per}}(u_i),$$

则 Baxter $T$–$Q$ 方程在这条离散链上写成一个清爽的三项二阶差分方程：

$$\boxed{\;d_i\, Q_{i+2} - \Lambda_i\, Q_{i+1} + a_i\, Q_i = 0\;}$$

正如二阶常微分方程有两个线性无关解一样，该二阶差分方程必定存在第二个线性无关解！它从哪里来？来自**全局自旋翻转对称性**（$\uparrow \leftrightarrow \downarrow$，将 $M$ 扇区映射到共轭扇区 $L - M$）！

具体地，如果改选全下自旋态 $\lvert\bar{0}\rangle = \lvert\downarrow\cdots\downarrow\rangle$ 为参考态，用 $L - M$ 个 $C$-算符构造同一个本征态（在物理空间中 $A$ 与 $D$ 互换角色，扭转权重相应变为 $\kappa_\phi^{-1}$），那么同一个本征值 $\Lambda^{\mathrm{per}}(u)$ 同时满足由度数为 $L - M$ 的共轭多项式 $\widehat{Q}(w)$ 写出的对偶 $T$–$Q$ 方程：

$$\Lambda^{\mathrm{per}}(u)\,\widehat{Q}(w) = \kappa_\phi\,\Phi(u+\eta)\,\widehat{Q}(w - 2\eta) + \Phi(u)\,\widehat{Q}(w + 2\eta).$$

在离散链上（记 $\widehat{Q}_i \equiv \widehat{Q}(2u_i - \eta)$），这正是

$$\Phi(u_i)\,\widehat{Q}_{i+2} - \Lambda_i\,\widehat{Q}_{i+1} + \kappa_\phi\,\Phi(u_i+\eta)\,\widehat{Q}_i = 0.$$

令 $\bar{Q}_i \equiv \kappa_\phi^{-i}\widehat{Q}_i$，易验证 $\bar{Q}_i$ 严格满足**原始** $T$–$Q$ 方程 $d_i\bar{Q}_{i+2} - \Lambda_i\bar{Q}_{i+1} + a_i\bar{Q}_i = 0$。现在构造 $Q$ 与 $\widehat{Q}$ 的**离散 Wronskian（Casoratian / 量子 Wronskian）**：

$$W_i \equiv \widehat{Q}_{i+1} Q_i - \kappa_\phi\,\widehat{Q}_i Q_{i+1}.$$

将两个差分方程相乘消去 $\Lambda_i$：

$$\Phi(u_i)\,W_{i+1} = \bigl(\Phi(u_i)\widehat{Q}_{i+2}\bigr) Q_{i+1} - \widehat{Q}_{i+1}\bigl(\kappa_\phi\Phi(u_i) Q_{i+2}\bigr)$$

$$= \bigl(\Lambda_i\widehat{Q}_{i+1} - \kappa_\phi\Phi(u_i+\eta)\widehat{Q}_i\bigr) Q_{i+1} - \widehat{Q}_{i+1}\bigl(\Lambda_i Q_{i+1} - \Phi(u_i+\eta) Q_i\bigr)$$

$$= \Phi(u_i+\eta)\bigl(\widehat{Q}_{i+1} Q_i - \kappa_\phi\,\widehat{Q}_i Q_{i+1}\bigr) = \Phi(u_{i+1})\, W_i.$$

因此比值 $W_i / \Phi(u_i)$ 与步数 $i$ 无关，是一个周期为 $\eta$ 的函数；再对照两端在复平面上的多项式次数（$Q$ 为 $M$ 次，$\widehat{Q}$ 为 $L-M$ 次，$\Phi$ 为 $L$ 次），它只能是一个与 $u_0$ 无关的常数 $C_W$！由此导出著名的**量子 Wronskian 恒等式**：

$$\boxed{\;\widehat{Q}_{i+1}\, Q_i - \kappa_\phi\,\widehat{Q}_i\, Q_{i+1} = C_W\,\Phi(u_i)\;}$$

当扭转角 $\kappa_\phi \neq 1$（或无简并）时，$C_W \neq 0$，表明 $Q$ 与 $\widehat{Q}$ 确实线性无关，而且单凭量子 Wronskian 本身即可反过来直接确定全部本征多项式 $(Q, \widehat{Q})$，甚至无需先知道 $\Lambda^{\mathrm{per}}(u)$！

### 5.3 融合传递矩阵、三项递推与 Plücker 恒等式（$T$-系统）

仅仅拥有基础自旋-$1/2$（$2$ 维辅助空间）的传递矩阵 $\tau(u)$，还不足以写出第 29 章热力学 Bethe Ansatz（TBA）所需的闭合函数方程体系。借助对称群的投影算符，可以把 $s$ 个自旋-$1/2$ 辅助空间对称化融合成高自旋 $s/2$（维数 $d = s+1$）的辅助空间，构造出一整串互相依然两两对易的**融合传递矩阵（fused transfer matrices）** $\tau^{(d)}(u)$（$d = 1, 2, 3, \dots$，其中 $d=1$ 对应平凡 $1$ 维自旋-$0$ 辅助空间，$d=2$ 对应基础 $2$ 维自旋-$1/2$ 传递矩阵 $\tau(u)$，$d=3$ 对应自旋-$1$ 辅助空间，以此类推）。

令人惊叹的是，这整套高自旋融合传递矩阵的本征值可以由一个极其紧凑的**融合行列式（fusion determinant）**统一写出，而且即使不借助 $\widehat{Q}$ 也能直接用单个 $Q$ 定义！

沿着离散链 $u_i = u_0 + i\eta$，先引入权重序列 $\varpi_k$（要求满足一阶递推 $d_k\,\varpi_{k+1} = a_k\,\varpi_k$）：代入 $a_k = \Phi(u_k+\eta) = \Phi(u_{k+1})$ 与 $d_k = \kappa_\phi\Phi(u_k)$，递推瞬间解出

$$\varpi_k \equiv \kappa_\phi^{-k}\,\Phi(u_k) \qquad \Longrightarrow \qquad d_k\,\varpi_{k+1} = a_k\,\varpi_k.$$

对任意整数 $i \lt j$，定义**融合行列式（或融合和）** $F_{ij}$：

$$\boxed{\;F_{ij} \equiv Q_i Q_j \sum_{k=i}^{j-1} \frac{\varpi_k}{Q_k Q_{k+1}} \qquad (i \lt j)\;}$$

并约定 $F_{ii} = 0$、$F_{ji} = -F_{ij}$。定义辅助部分和 $S_m$ 满足差分关系 $S_{m+1} - S_m = \frac{\varpi_m}{Q_m Q_{m+1}}$（取基点 $S_0 = 0$），则 $F_{ij}$ 立即写成纯粹的 $2 \times 2$ 行列式：

$$F_{ij} = Q_i Q_j (S_j - S_i) = \det\begin{pmatrix} Q_i & Q_j \\ Q_i S_i & Q_j S_j \end{pmatrix}.$$

（顺便一提：当存在非退化的共轭解 $\widehat{Q}$ 使 $C_W \neq 0$ 时，由量子 Wronskian 除以 $Q_k Q_{k+1}$ 得 $\frac{\bar{Q}_{k+1}}{Q_{k+1}} - \frac{\bar{Q}_k}{Q_k} = \frac{C_W}{\kappa_\phi}\frac{\varpi_k}{Q_k Q_{k+1}}$，求和立得 $F_{ij} = \frac{\kappa_\phi}{C_W}(Q_i\bar{Q}_j - Q_j\bar{Q}_i)$！这不仅立刻证明了尽管定义式分母含 $Q_k Q_{k+1}$，$F_{ij}$ 在 $Q_k = 0$ 处的全部表观极点实际上都严格相消、$F_{ij}$ 是谱变量的**整函数**，还说明它正是二维解空间里的广义 Wronskian。）

下面完整证明 $F_{ij}$ 的两大核心定理：

**定理一（三项递推与融合传递矩阵本征值）**：对一切 $i \le j$，$F_{ij}$ 满足与 $Q_j$ 完全相同的三项线性递推关系：

$$\boxed{\;d_j\, F_{i, j+2} = \Lambda(u_j)\, F_{i, j+1} - a_j\, F_{ij}\;}$$

**证明**：将 $F_{i, m} = Q_i Q_m (S_m - S_i)$ 代入 $d_j F_{i, j+2} - \Lambda_j F_{i, j+1} + a_j F_{ij}$，提出公共因子 $Q_i$：

$$Q_i\Bigl[d_j Q_{j+2}(S_{j+2} - S_i) - \Lambda_j Q_{j+1}(S_{j+1} - S_i) + a_j Q_j(S_j - S_i)\Bigr].$$

利用 $S_{j+2} = S_{j+1} + \frac{\varpi_{j+1}}{Q_{j+1}Q_{j+2}}$ 与 $S_j = S_{j+1} - \frac{\varpi_j}{Q_j Q_{j+1}}$，把括号内的 $S_m - S_i$ 全部对齐到 $(S_{j+1} - S_i)$：

$$= Q_i\Bigl[\bigl(d_j Q_{j+2} - \Lambda_j Q_{j+1} + a_j Q_j\bigr)(S_{j+1} - S_i) + d_j Q_{j+2}\frac{\varpi_{j+1}}{Q_{j+1}Q_{j+2}} - a_j Q_j\frac{\varpi_j}{Q_j Q_{j+1}}\Bigr].$$

方括号内第一项因 $T$–$Q$ 方程 $d_j Q_{j+2} - \Lambda_j Q_{j+1} + a_j Q_j = 0$ 而严格为零；后两项化简为 $\frac{d_j\varpi_{j+1} - a_j\varpi_j}{Q_{j+1}}$，因 $d_j\varpi_{j+1} = a_j\varpi_j$ 亦严格为零！证毕。

检验递推的初值（记跨度 $d \equiv j - i$）：
- $d = 0$：$F_{ii} = 0$；
- $d = 1$：$F_{i, i+1} = Q_i Q_{i+1}\cdot\frac{\varpi_i}{Q_i Q_{i+1}} = \varpi_i = \kappa_\phi^{-i}\Phi(u_i)$（自旋-$0$ 平凡传递矩阵本征值）；
- $d = 2$：令三项递推中 $j = i$，得 $d_i F_{i, i+2} = \Lambda(u_i) F_{i, i+1} - a_i F_{ii} = \Lambda(u_i)\varpi_i$，从而 $F_{i, i+2} = \frac{\varpi_i}{d_i}\Lambda(u_i) = \kappa_\phi^{-(i+1)}\Lambda(u_i)$（正是基础自旋-$1/2$ 传递矩阵本征值，无扭转时 $F_{i, i+2} = \Lambda(u_i)$！）；
- 一般 $d = j - i \ge 1$：以 $\Lambda(u_k)$ 和 $\varpi_k$ 为初值反复应用上述三项递推，这正是融合传递矩阵 $\tau^{(d)}(u_i)$（辅助空间维数 $d$，自旋 $s = (d-1)/2$）所满足的标准融合递推关系，故 $F_{i, i+d}$ 恰为高自旋融合传递矩阵 $\tau^{(d)}(u_i)$ 的精确本征值（差归一化因子 $\kappa_\phi$ 的幂次）！

**定理二（Plücker 恒等式与 $T$-系统 / Hirota 双线性方程）**：对任意整数 $D \ge 1$，融合传递矩阵本征值满足二次双线性恒等式：

$$\boxed{\;F_{0D}\, F_{1, D+1} = \varpi_0\,\varpi_D + F_{1D}\, F_{0, D+1} \qquad (D \ge 1)\;}$$

**证明**：将 $F_{ij} = \det(\mathbf{v}_i, \mathbf{v}_j)$ 视为二维复空间 $\mathbb{C}^2$ 中列向量 $\mathbf{v}_m \equiv \begin{pmatrix} Q_m \\ Q_m S_m \end{pmatrix}$ 构成的 $2\times 2$ 行列式。对 $\mathbb{C}^2$ 中任意四个向量 $\mathbf{v}_a, \mathbf{v}_b, \mathbf{v}_c, \mathbf{v}_d$，由于二维空间里任意三个向量线性相关，将 $\mathbf{v}_d$ 按基底 $(\mathbf{v}_a, \mathbf{v}_b)$ 展开（Cramer 法则：$\det(\mathbf{v}_a,\mathbf{v}_b)\mathbf{v}_d = \det(\mathbf{v}_d,\mathbf{v}_b)\mathbf{v}_a + \det(\mathbf{v}_a,\mathbf{v}_d)\mathbf{v}_b$），再与 $\mathbf{v}_c$ 取行列式，立得普适的 **Grassmann–Plücker 恒等式**：

$$F_{ab} F_{cd} - F_{ac} F_{bd} + F_{ad} F_{bc} = 0 \qquad \Longleftrightarrow \qquad F_{ac} F_{bd} = F_{ab} F_{cd} + F_{bc} F_{ad}.$$

取指标 $(a, b, c, d) = (0, 1, D, D+1)$，直接得到

$$F_{0D}\, F_{1, D+1} = F_{01}\, F_{D, D+1} + F_{1D}\, F_{0, D+1}.$$

最后代入相邻初值 $F_{01} = \varpi_0$ 与 $F_{D, D+1} = \varpi_D$，一行证毕！

稍作改写就能看见它通往现代可积热力学的壮阔前景：记 $T^{(D)}(u_i) \equiv F_{i, i+D}$ 为辅助空间维数 $D$ 的融合传递矩阵本征值，则 Plücker 恒等式就是可积场论与离散孤子理论中赫赫有名的 **$T$-系统（Hirota 双线性差分方程）**：

$$T^{(D)}(u_0)\, T^{(D)}(u_0 + \eta) = \varpi_0\,\varpi_D + T^{(D-1)}(u_0 + \eta)\, T^{(D+1)}(u_0) \qquad (D \ge 1).$$

若再定义规范不变的无量纲比率——**$Y$-函数**

$$Y_D(u_0) \equiv \frac{F_{1D}\, F_{0, D+1}}{\varpi_0\,\varpi_D},$$

那么 Plücker 恒等式立刻改写为 $1 + Y_D(u_0) = \frac{F_{0D}\,F_{1, D+1}}{\varpi_0\,\varpi_D}$，把相邻步长与相邻维数的 $Y$-函数闭合联立起来就构成 **$Y$-系统**！正如我们在[第 29 章](29-string-hypothesis-tba-yang-yang-qtm.md)将看到的，在复平面上对该函数方程取对数做 Fourier 变换，就无须依赖任何未经证明的弦假设而直接导出热力学 Bethe Ansatz（TBA）与量子传递矩阵（QTM）的非线性积分方程；同时，融合层次与 $T$–$Q$ 方程也是 Li–Batchelor（2026）给出有限温自由能严格证明的核心代数钥匙，并直接延伸到[QFT 书 $\mathcal{N}=4$ SYM 单圈反常维数自旋链](../../qft-sm/docs/stage-07-amplitudes/02-n4-sym-hydrogen-atom.md)的可积谱问题之中。

---

## 小结

本章完整搭建了一维量子可积自旋链的三层数学架构，从物理波函数一路抽象到代数组合与函数方程：

1. **物理层（坐标 Bethe Ansatz）**：对一维自旋-$1/2$ XXZ 链，相邻格点的接触边界条件给出两体散射 $S$-矩阵 $S(p_1, p_2) = -\frac{1 + e^{i(p_1+p_2)} - 2\Delta e^{i p_2}}{1 + e^{i(p_1+p_2)} - 2\Delta e^{i p_1}}$；通过统一奇函数 $\varphi(u)$（$\Delta = 1$ 为 $u$、$\Delta \gt 1$ 为 $\sin u$、$\lvert\Delta\rvert \lt 1$ 为 $\sinh u$）作快度参数化 $e^{-ip_j} = \varphi(v_j+\eta)/\varphi(v_j)$，散射相移化为快度差函数，BAE 统一为 $\left(\frac{\varphi(v_j+\eta)}{\varphi(v_j)}\right)^L = \kappa_\phi\prod_{k\neq j}\frac{\varphi(v_j-v_k+\eta)}{\varphi(v_j-v_k-\eta)}$。
2. **代数层（$R$-矩阵、YBE 与 ABA）**：经典二维六顶点模型的权重编码在 $R(u)$ 中；Yang–Baxter 方程导出单值矩阵的 RTT 关系与对易传递矩阵族 $[\tau(u), \tau(v)] = 0$；对数导数 $\varphi(\eta)\tau'(0)\tau(0)^{-1} = L\Delta\,\mathrm{id} - H_L$ 揭示了无穷局域守恒荷的存在；代数 Bethe Ansatz 用 $B(v_1)\cdots B(v_M)\lvert 0\rangle$ 由 unwanted 项相消直接推出 BAE 与本征值 $\Lambda^{\mathrm{per}}(u)$，而开链则通过 Sklyanin 反射矩阵 $K_\pm(u)$ 与双行传递矩阵保持可积性与 $\mathbb{CP}^M$ 维数不变。
3. **解析与融合层（Baxter $T$–$Q$ 与 $T$-系统）**：把本征值公式乘以 Baxter 多项式 $Q(w)$ 得到无极点的二阶线性差分方程 $\Lambda^{\mathrm{per}}(u)Q(w) = \Phi(u+\eta)Q(w-2\eta) + \kappa_\phi\Phi(u)Q(w+2\eta)$，既克服了 BAE 的重根/简并奇异性，又通过离散 Wronskian 与融合行列式 $F_{ij} = Q_i Q_j \sum_{k=i}^{j-1}\frac{\varpi_k}{Q_k Q_{k+1}}$ 一举导出高自旋融合传递矩阵的三项递推与 Plücker / Hirota $T$-系统 $F_{0D}F_{1, D+1} = \varpi_0\varpi_D + F_{1D}F_{0, D+1}$。

---

## 自检问题

### 问题 1
从反铁磁 XXZ 哈密顿量 $H_{\mathrm{AF}} - E_0$ 出发，完整推导 $M = 2$ 双磁振子扇区的相邻格点边界条件与两体散射 $S$-矩阵 $S(p_1, p_2) = -\frac{1 + e^{i(p_1+p_2)} - 2\Delta e^{i p_2}}{1 + e^{i(p_1+p_2)} - 2\Delta e^{i p_1}}$。在各向同性点 $\Delta = 1$ 下，分别代入快度代换 $e^{-i p_j} = \frac{\lambda_j + i/2}{\lambda_j - i/2}$ 与动量反演代换 $e^{i p_j} = \frac{\lambda_j + i/2}{\lambda_j - i/2}$，显式验证两者分别给出 $\frac{\lambda_1-\lambda_2+i}{\lambda_1-\lambda_2-i}$ 及其倒数，并说明为何两种约定导出完全相同的 XXX Bethe Ansatz 方程。

<details markdown="1">
<summary>点击显示答案</summary>

设双磁振子态为 $\lvert\Psi_2\rangle = \sum_{1 \le n_1 \lt n_2 \le L} \psi(n_1, n_2)\sigma_{n_1}^-\sigma_{n_2}^-\lvert 0\rangle$，其中 $E_0 = \frac{J}{4}L\Delta$。

**第一步：写出非相邻与相邻 Schrödinger 方程**。
对 $n_2 \gt n_1 + 1$，每个下自旋各自打断两根 $\sigma_j^z\sigma_{j+1}^z$ 键（共 $4$ 根，对角能量 $-2J\Delta$）并自由向左右跳迁（振幅 $+J/2$）：

$$E\,\psi(n_1, n_2) = -2J\Delta\,\psi(n_1, n_2) + \frac{J}{2}\bigl[\psi(n_1-1, n_2) + \psi(n_1+1, n_2) + \psi(n_1, n_2-1) + \psi(n_1, n_2+1)\bigr].$$

代入 Bethe 拟设 $\psi(n_1, n_2) = A_{12} e^{i(p_1 n_1 + p_2 n_2)} + A_{21} e^{i(p_2 n_1 + p_1 n_2)}$，立得 $E = J(\cos p_1 - \Delta) + J(\cos p_2 - \Delta)$。

对相邻构形 $n_2 = n_1 + 1$，键 $(n_1, n_1+1)$ 为 $\downarrow\downarrow$ 未被打断，仅外侧两根键被打断（对角能量 $-J\Delta$），且两磁振子不能相互跳到对方格点上：

$$E\,\psi(n_1, n_1+1) = -J\Delta\,\psi(n_1, n_1+1) + \frac{J}{2}\bigl[\psi(n_1-1, n_1+1) + \psi(n_1, n_1+2)\bigr].$$

将非相邻方程在 $n_2 = n_1 + 1$ 处的延拓式与上式相减，消去 $E$ 与外侧跳迁项，得接触条件：

$$\psi(n_1, n_1) + \psi(n_1+1, n_1+1) - 2\Delta\,\psi(n_1, n_1+1) = 0.$$

代入拟设并约去公共因子 $e^{i(p_1+p_2)n_1}$：

$$A_{12}\bigl(1 + e^{i(p_1+p_2)} - 2\Delta\,e^{i p_2}\bigr) + A_{21}\bigl(1 + e^{i(p_1+p_2)} - 2\Delta\,e^{i p_1}\bigr) = 0,$$

从而得出两体散射 $S$-矩阵：

$$S(p_1, p_2) \equiv \frac{A_{21}}{A_{12}} = -\frac{1 + e^{i(p_1+p_2)} - 2\Delta\,e^{i p_2}}{1 + e^{i(p_1+p_2)} - 2\Delta\,e^{i p_1}}.$$

**第二步：$\Delta = 1$ 的快度代换验证**。
先取正文中与 $\tau(0)$ 一致的约定 $e^{-i p_j} = \frac{\lambda_j + i/2}{\lambda_j - i/2}$，即 $e^{i p_j} = \frac{\lambda_j - i/2}{\lambda_j + i/2}$。将分子与分母同乘 $(\lambda_1 + i/2)(\lambda_2 + i/2)$：

$$\text{分子因子} = \left(\lambda_1 + \frac{i}{2}\right)\left(\lambda_2 + \frac{i}{2}\right) + \left(\lambda_1 - \frac{i}{2}\right)\left(\lambda_2 - \frac{i}{2}\right) - 2\left(\lambda_1 + \frac{i}{2}\right)\left(\lambda_2 - \frac{i}{2}\right)$$

$$= \left(2\lambda_1\lambda_2 - \frac{1}{2}\right) - \left(2\lambda_1\lambda_2 + i\lambda_2 - i\lambda_1 + \frac{1}{2}\right) = i(\lambda_1 - \lambda_2) - 1 = i(\lambda_1 - \lambda_2 + i).$$

分母只需交换 $1 \leftrightarrow 2$：

$$\text{分母因子} = i(\lambda_2 - \lambda_1 + i) = -i(\lambda_1 - \lambda_2 - i).$$

计入 $S(p_1, p_2)$ 前的负号，即得

$$S(p_1, p_2) = -\frac{i(\lambda_1 - \lambda_2 + i)}{-i(\lambda_1 - \lambda_2 - i)} = \frac{\lambda_1 - \lambda_2 + i}{\lambda_1 - \lambda_2 - i}.$$

相应地，无扭转周期边界条件 $e^{-i p_1 L} = S(p_1, p_2)$ 直接化为 $\left(\frac{\lambda_1 + i/2}{\lambda_1 - i/2}\right)^L = \frac{\lambda_1 - \lambda_2 + i}{\lambda_1 - \lambda_2 - i}$。

若改取动量反演约定 $e^{i p_j} = \frac{\lambda_j + i/2}{\lambda_j - i/2}$，等价于将上式中的 $i \mapsto -i$（或 $\lambda_j \mapsto -\lambda_j$），此时 $A_{21}/A_{12} = S(p_1, p_2) = \frac{\lambda_1 - \lambda_2 - i}{\lambda_1 - \lambda_2 + i}$，而出现在 $e^{i p_1 L} = A_{12}/A_{21} = S(p_2, p_1) = S(p_1, p_2)^{-1}$ 右端的散射因子恰好为

$$\frac{A_{12}}{A_{21}} = -\frac{1 + e^{i(p_1+p_2)} - 2 e^{i p_1}}{1 + e^{i(p_1+p_2)} - 2 e^{i p_2}} = \frac{\lambda_1 - \lambda_2 + i}{\lambda_1 - \lambda_2 - i}.$$

因此 $e^{i p_1 L} = A_{12}/A_{21}$ 同样化为完全相同的 XXX Bethe Ansatz 方程 $\left(\frac{\lambda_1 + i/2}{\lambda_1 - i/2}\right)^L = \frac{\lambda_1 - \lambda_2 + i}{\lambda_1 - \lambda_2 - i}$。

</details>

### 问题 2
对于各向同性 XXX 链的 $R$-矩阵 $R(u) = u I + i P$（其中 $P$ 为两体置换算符），通过直接展开三重张量积空间 $V_1 \otimes V_2 \otimes V_3$ 上的算符乘积，完整验证 Yang–Baxter 方程 $R_{12}(u - v)\, R_{13}(u)\, R_{23}(v) = R_{23}(v)\, R_{13}(u)\, R_{12}(u - v)$ 成立。

<details markdown="1">
<summary>点击显示答案</summary>

在 $V_1 \otimes V_2 \otimes V_3$ 上，置换算符 $P_{ab}$ 满足对称群 $S_3$ 的乘法表：对任意张量基矢 $\lvert\alpha, \beta, \gamma\rangle$，直接验证各个二次与三次乘积的作用结果：

- 三循环 $C_+$：
  $P_{12}P_{23}\lvert\alpha,\beta,\gamma\rangle = P_{12}\lvert\alpha,\gamma,\beta\rangle = \lvert\gamma,\alpha,\beta\rangle$，
  $P_{13}P_{12}\lvert\alpha,\beta,\gamma\rangle = P_{13}\lvert\beta,\alpha,\gamma\rangle = \lvert\gamma,\alpha,\beta\rangle$，
  $P_{23}P_{13}\lvert\alpha,\beta,\gamma\rangle = P_{23}\lvert\gamma,\beta,\alpha\rangle = \lvert\gamma,\alpha,\beta\rangle$，
  故 $P_{12}P_{23} = P_{13}P_{12} = P_{23}P_{13} \equiv C_+$。

- 逆三循环 $C_-$：
  $P_{13}P_{23}\lvert\alpha,\beta,\gamma\rangle = P_{13}\lvert\alpha,\gamma,\beta\rangle = \lvert\beta,\gamma,\alpha\rangle$，
  $P_{12}P_{13}\lvert\alpha,\beta,\gamma\rangle = P_{12}\lvert\gamma,\beta,\alpha\rangle = \lvert\beta,\gamma,\alpha\rangle$，
  $P_{23}P_{12}\lvert\alpha,\beta,\gamma\rangle = P_{23}\lvert\beta,\alpha,\gamma\rangle = \lvert\beta,\gamma,\alpha\rangle$，
  故 $P_{13}P_{23} = P_{12}P_{13} = P_{23}P_{12} \equiv C_-$。

- 三次乘积：
  $P_{12}P_{13}P_{23}\lvert\alpha,\beta,\gamma\rangle = P_{12}P_{13}\lvert\alpha,\gamma,\beta\rangle = P_{12}\lvert\beta,\gamma,\alpha\rangle = \lvert\gamma,\beta,\alpha\rangle$，
  $P_{23}P_{13}P_{12}\lvert\alpha,\beta,\gamma\rangle = P_{23}P_{13}\lvert\beta,\alpha,\gamma\rangle = P_{23}\lvert\gamma,\alpha,\beta\rangle = \lvert\gamma,\beta,\alpha\rangle$，
  故 $P_{12}P_{13}P_{23} = P_{23}P_{13}P_{12} = P_{13}$。

现在展开 Yang–Baxter 方程左端：

$$\mathrm{LHS} = \bigl((u-v)I + i P_{12}\bigr)(uI + i P_{13})(vI + i P_{23})$$

$$= (u-v)uv\,I + i\bigl[(u-v)v\,P_{13} + (u-v)u\,P_{23} + uv\,P_{12}\bigr] - \bigl[(u-v)P_{13}P_{23} + v\,P_{12}P_{13} + u\,P_{12}P_{23}\bigr] - i\,P_{12}P_{13}P_{23}.$$

代入 $P_{13}P_{23} = P_{12}P_{13} = C_-$、$P_{12}P_{23} = C_+$ 与 $P_{12}P_{13}P_{23} = P_{13}$，合并二次项系数：

$$-(u-v)C_- - v\,C_- - u\,C_+ = -u(C_+ + C_-).$$

再展开 Yang–Baxter 方程右端：

$$\mathrm{RHS} = (vI + i P_{23})(uI + i P_{13})\bigl((u-v)I + i P_{12}\bigr)$$

$$= (u-v)uv\,I + i\bigl[(u-v)v\,P_{13} + (u-v)u\,P_{23} + uv\,P_{12}\bigr] - \bigl[(u-v)P_{23}P_{13} + v\,P_{13}P_{12} + u\,P_{23}P_{12}\bigr] - i\,P_{23}P_{13}P_{12}.$$

代入 $P_{23}P_{13} = P_{13}P_{12} = C_+$、$P_{23}P_{12} = C_-$ 与 $P_{23}P_{13}P_{12} = P_{13}$，二次项系数为

$$-(u-v)C_+ - v\,C_+ - u\,C_- = -u(C_+ + C_-).$$

左端与右端的零次、一次、二次、三次项全部逐项相等，Yang–Baxter 方程得证。

</details>

### 问题 3
对均匀扭转周期链（$\xi_1 = \dots = \xi_L = 0$，扭转矩阵 $K_\phi = \operatorname{diag}(1, \kappa_\phi)$），利用正则性 $R(0) = \varphi(\eta) P_{\mathrm{flip}}$ 与导数矩阵 $R'(0) = \operatorname{diag}(\Delta, 1, 1, \Delta)$，通过算符代数显式计算 $\varphi(\eta)\tau'(0)\tau(0)^{-1}$，推出 XXZ 哈密顿量 $H_L$ 与 $H_{\mathrm{AF}}$ 的精确系数以及扭转边界项 $\kappa_\phi\sigma_L^+\sigma_1^- + \kappa_\phi^{-1}\sigma_L^-\sigma_1^+$。

<details markdown="1">
<summary>点击显示答案</summary>

均匀链传递矩阵为 $\tau(u) = \operatorname{tr}_a\bigl(K_{\phi, a} R_{aL}(u)\cdots R_{a1}(u)\bigr)$。

**第一步：计算 $\tau(0)$ 与 $\tau(0)^{-1}$**。
因 $R_{ak}(0) = \varphi(\eta) P_{ak}$，先验证 $P_{aL}\cdots P_{a1}\lvert\alpha\rangle_a\lvert s_1, \dots, s_L\rangle = \lvert s_L\rangle_a\lvert\alpha, s_1, \dots, s_{L-1}\rangle$。左乘 $K_{\phi, a}$ 并取迹 $\sum_\alpha \langle\alpha\rvert_a \cdots\lvert\alpha\rangle_a$，强制 $\alpha = s_L$ 并给出

$$\tau(0)\lvert s_1, \dots, s_L\rangle = \varphi(\eta)^L (K_\phi)_{s_L, s_L}\lvert s_L, s_1, \dots, s_{L-1}\rangle = \varphi(\eta)^L \mathcal{U} K_{\phi, L}\lvert s_1, \dots, s_L\rangle,$$

其中右移算符 $\mathcal{U}\lvert s_1, \dots, s_L\rangle = \lvert s_L, s_1, \dots, s_{L-1}\rangle$。因此

$$\tau(0)^{-1} = \varphi(\eta)^{-L} K_{\phi, L}^{-1}\mathcal{U}^{-1}, \qquad \tau(0)^{-1}\lvert t_1, \dots, t_L\rangle = \varphi(\eta)^{-L} (K_\phi^{-1})_{t_1, t_1}\lvert t_2, \dots, t_L, t_1\rangle.$$

**第二步：展开 $\varphi(\eta)\tau'(0)\tau(0)^{-1}$**。
由乘积法则，$\varphi(\eta)\tau'(0) = \varphi(\eta)^L \sum_{j=1}^L \operatorname{tr}_a\bigl(K_{\phi, a} P_{aL}\cdots P_{a, j+1} R'_{aj}(0) P_{a, j-1}\cdots P_{a1}\bigr)$。利用恒等式 $P_{a, j+1}\bigl(R'_{aj}(0) P_{aj}\bigr) = \bigl(R'_{j+1, j}(0) P_{j+1, j}\bigr) P_{a, j+1}$ 及 $R'(0) P = P R'(0)$（因 $R'(0) = \operatorname{diag}(\Delta, 1, 1, \Delta)$ 在两空间交换下不变）：

对任意 $1 \le j \le L-1$，在 $R'_{aj}(0)$ 右侧插入 $P_{aj}^2 = I$：

$$P_{aL}\cdots P_{a, j+1} R'_{aj}(0) P_{a, j-1}\cdots P_{a1} = P_{aL}\cdots P_{a, j+2} \bigl[P_{a, j+1} R'_{aj}(0) P_{aj}\bigr] P_{aj} P_{a, j-1}\cdots P_{a1}$$

$$= P_{j, j+1} R'_{j, j+1}(0)\, P_{aL}\cdots P_{a1}.$$

因为 $P_{j, j+1} R'_{j, j+1}(0)$ 不含辅助空间指标 $a$，可直接提到 $\operatorname{tr}_a(K_{\phi, a}\cdots)$ 之外，于是第 $j$ 项（$1 \le j \le L-1$）乘以 $\tau(0)^{-1}$ 后就是 $P_{j, j+1} R'_{j, j+1}(0)$。

对边界项 $j = L$，直接作用在 $\tau(0)^{-1}\lvert t_1, \dots, t_L\rangle = \varphi(\eta)^{-L}(K_\phi^{-1})_{t_1, t_1}\lvert t_2, \dots, t_L, t_1\rangle$ 上：$P_{a, L-1}\cdots P_{a1}$ 将 $\lvert\alpha\rangle_a\lvert t_2, \dots, t_L, t_1\rangle$ 映为 $\lvert t_L\rangle_a\lvert\alpha, t_2, \dots, t_{L-1}, t_1\rangle$；对角算符 $R'_{aL}(0)$ 给出因子 $r(t_L, t_1)$（同向 $\Delta$，反向 $1$）；$K_{\phi, a}$ 给出 $(K_\phi)_{t_L, t_L}$；对 $a$ 取迹令 $\alpha = t_L$。合并系数得到

$$(K_\phi)_{t_L, t_L}(K_\phi^{-1})_{t_1, t_1}\, r(t_L, t_1)\,\lvert t_L, t_2, \dots, t_{L-1}, t_1\rangle = K_{\phi, L}^{-1}\, P_{L, 1} R'_{L, 1}(0)\, K_{\phi, L}\lvert t_1, \dots, t_L\rangle.$$

（验证：当 $t_1 = \uparrow, t_L = \downarrow$ 时，$(K_\phi)_{\downarrow\downarrow}(K_\phi^{-1})_{\uparrow\uparrow} = \kappa_\phi$，而 $K_{\phi, L}^{-1}\sigma_L^+\sigma_1^- K_{\phi, L} = \kappa_\phi\sigma_L^+\sigma_1^-$，完全一致。）

**第三步：写成 Pauli 矩阵形式**。
因为 $P R'(0) = \frac{1}{2}(\sigma^x\otimes\sigma^x + \sigma^y\otimes\sigma^y + \Delta\sigma^z\otimes\sigma^z + \Delta I) = \sigma^+\otimes\sigma^- + \sigma^-\otimes\sigma^+ + \frac{\Delta}{2}(\sigma^z\otimes\sigma^z + I)$，所以

$$\varphi(\eta)\tau'(0)\tau(0)^{-1} = \sum_{j=1}^{L-1}\left(\sigma_j^+\sigma_{j+1}^- + \sigma_j^-\sigma_{j+1}^+ + \frac{\Delta}{2}(\sigma_j^z\sigma_{j+1}^z + 1)\right) + \left(\kappa_\phi\sigma_L^+\sigma_1^- + \kappa_\phi^{-1}\sigma_L^-\sigma_1^+ + \frac{\Delta}{2}(\sigma_L^z\sigma_1^z + 1)\right).$$

将其整理为 $L\Delta\,\mathrm{id} - H_L$，即得

$$H_L = -\frac{1}{2}\sum_{j=1}^{L}\Bigl(\sigma_j^x\sigma_{j+1}^x + \sigma_j^y\sigma_{j+1}^y + \Delta(\sigma_j^z\sigma_{j+1}^z - 1)\Bigr), \qquad H_{\mathrm{AF}} = \frac{J}{4}L\Delta\,\mathrm{id} - \frac{J}{2}H_L,$$

且边界 $(L, 1)$ 键的横向项精确为 $-\frac{1}{2}(2\kappa_\phi\sigma_L^+\sigma_1^- + 2\kappa_\phi^{-1}\sigma_L^-\sigma_1^+)$（对 $H_{\mathrm{AF}}$ 为 $+\frac{J}{2}(\kappa_\phi\sigma_L^+\sigma_1^- + \kappa_\phi^{-1}\sigma_L^-\sigma_1^+)$），对应 $\sigma_{L+1}^- = \kappa_\phi\sigma_1^-$、$\sigma_{L+1}^+ = \kappa_\phi^{-1}\sigma_1^+$。

</details>

### 问题 4
在代数 Bethe Ansatz 中，针对 $M = 1$ 单磁振子态 $B(v_1)\lvert 0\rangle$，显式计算 $\tau(u) B(v_1)\lvert 0\rangle = (A(u) + \kappa_\phi D(u)) B(v_1)\lvert 0\rangle$，给出 unwanted 项相消条件与本征值 $\Lambda^{\mathrm{per}}(u)$；然后直接从 Baxter $T$–$Q$ 方程（取 $Q(w) = \varphi((w - w_1)/2)$，$w = 2u + \eta$）重新导出同一条 Bethe Ansatz 方程。

<details markdown="1">
<summary>点击显示答案</summary>

**第一步：代数 Bethe Ansatz 显式计算**。
利用 RTT 关系导出的两条交换规则：

$$A(u)B(v_1) = \frac{\varphi(u - v_1 - \eta)}{\varphi(u - v_1)} B(v_1)A(u) + \frac{\varphi(\eta)}{\varphi(u - v_1)} B(u)A(v_1),$$

$$D(u)B(v_1) = \frac{\varphi(u - v_1 + \eta)}{\varphi(u - v_1)} B(v_1)D(u) - \frac{\varphi(\eta)}{\varphi(u - v_1)} B(u)D(v_1).$$

将其作用在伪真空 $\lvert 0\rangle$ 上，并代入 $A(u)\lvert 0\rangle = \Phi(u+\eta)\lvert 0\rangle$ 与 $D(u)\lvert 0\rangle = \Phi(u)\lvert 0\rangle$：

$$\tau(u) B(v_1)\lvert 0\rangle = \left[\Phi(u+\eta)\frac{\varphi(u - v_1 - \eta)}{\varphi(u - v_1)} + \kappa_\phi\,\Phi(u)\frac{\varphi(u - v_1 + \eta)}{\varphi(u - v_1)}\right] B(v_1)\lvert 0\rangle$$

$$+ \frac{\varphi(\eta)}{\varphi(u - v_1)}\Bigl[\Phi(v_1 + \eta) - \kappa_\phi\,\Phi(v_1)\Bigr] B(u)\lvert 0\rangle.$$

要使 $B(v_1)\lvert 0\rangle$ 成为 $\tau(u)$ 对所有 $u$ 的精确本征态，第二行 unwanted 项的系数必须为零：

$$\Phi(v_1 + \eta) - \kappa_\phi\,\Phi(v_1) = 0 \qquad \Longleftrightarrow \qquad \frac{\Phi(v_1 + \eta)}{\Phi(v_1)} = \kappa_\phi.$$

在均匀链 $\Phi(u) = \varphi(u)^L$ 下即 $\left(\frac{\varphi(v_1+\eta)}{\varphi(v_1)}\right)^L = \kappa_\phi$（单磁振子扭转周期量子化 $e^{-i p_1 L} = \kappa_\phi$）。此时方括号直接给出本征值：

$$\Lambda^{\mathrm{per}}(u) = \Phi(u+\eta)\frac{\varphi(u - v_1 - \eta)}{\varphi(u - v_1)} + \kappa_\phi\,\Phi(u)\frac{\varphi(u - v_1 + \eta)}{\varphi(u - v_1)}.$$

**第二步：从 Baxter $T$–$Q$ 方程直接导出**。
取 $w = 2u + \eta$、$w_1 = 2v_1 + \eta$ 与 $Q(w) = \varphi\bigl((w - w_1)/2\bigr)$，代入 $T$–$Q$ 方程：

$$\Lambda^{\mathrm{per}}(u)\,\varphi\!\left(\frac{w - w_1}{2}\right) = \Phi(u + \eta)\,\varphi\!\left(\frac{w - w_1}{2} - \eta\right) + \kappa_\phi\,\Phi(u)\,\varphi\!\left(\frac{w - w_1}{2} + \eta\right).$$

由于 $\Lambda^{\mathrm{per}}(u)$ 是整函数，令 $u = v_1$（即 $w = w_1$），左端因 $\varphi(0) = 0$ 而严格为零，右端化为

$$0 = \Phi(v_1 + \eta)\,\varphi(-\eta) + \kappa_\phi\,\Phi(v_1)\,\varphi(\eta) = \varphi(\eta)\bigl[\kappa_\phi\,\Phi(v_1) - \Phi(v_1 + \eta)\bigr]$$

（利用 $\varphi(-\eta) = -\varphi(\eta)$）。因 $\varphi(\eta) \neq 0$，立即得到 $\frac{\Phi(v_1+\eta)}{\Phi(v_1)} = \kappa_\phi$，与 ABA 的 unwanted 项相消条件完全等价。

</details>

### 问题 5
沿离散链 $u_i = u_0 + i\eta$ 记 $Q_i = Q(2u_i - \eta)$、$a_i = \Phi(u_i+\eta)$、$d_i = \kappa_\phi\Phi(u_i)$ 与 $\varpi_i = \kappa_\phi^{-i}\Phi(u_i)$，并设辅助和 $S_m$ 满足 $S_{m+1} - S_m = \frac{\varpi_m}{Q_m Q_{m+1}}$。利用融合行列式表达式 $F_{ij} = \det\begin{pmatrix} Q_i & Q_j \\ Q_i S_i & Q_j S_j \end{pmatrix}$ 完整证明：(a) 三项递推关系 $d_j F_{i, j+2} = \Lambda(u_j) F_{i, j+1} - a_j F_{ij}$；(b) Plücker 恒等式 $F_{0D} F_{1, D+1} = \varpi_0\varpi_D + F_{1D} F_{0, D+1}$（$D \ge 1$）；并检验 $D = 1$ 与 $D = 2$ 时该恒等式的显式含义。

<details markdown="1">
<summary>点击显示答案</summary>

**(a) 证明三项递推关系**。
展开 $2\times 2$ 行列式得 $F_{ij} = Q_i Q_j (S_j - S_i)$。计算组合 $R \equiv d_j F_{i, j+2} - \Lambda(u_j) F_{i, j+1} + a_j F_{ij}$：

$$R = Q_i\Bigl[d_j Q_{j+2}(S_{j+2} - S_i) - \Lambda(u_j) Q_{j+1}(S_{j+1} - S_i) + a_j Q_j(S_j - S_i)\Bigr].$$

利用差分定义将 $S_{j+2}$ 与 $S_j$ 均表为 $S_{j+1}$ 加减单项：

$$S_{j+2} - S_i = (S_{j+1} - S_i) + \frac{\varpi_{j+1}}{Q_{j+1} Q_{j+2}}, \qquad S_j - S_i = (S_{j+1} - S_i) - \frac{\varpi_j}{Q_j Q_{j+1}}.$$

代入 $R$ 并按 $(S_{j+1} - S_i)$ 分组：

$$R = Q_i\bigl[d_j Q_{j+2} - \Lambda(u_j) Q_{j+1} + a_j Q_j\bigr](S_{j+1} - S_i) + Q_i\,\frac{d_j\varpi_{j+1} - a_j\varpi_j}{Q_{j+1}}.$$

由离散 $T$–$Q$ 方程，$d_j Q_{j+2} - \Lambda(u_j) Q_{j+1} + a_j Q_j = 0$；同时直接验算

$$d_j\varpi_{j+1} = \kappa_\phi\Phi(u_j)\cdot\kappa_\phi^{-(j+1)}\Phi(u_{j+1}) = \kappa_\phi^{-j}\Phi(u_j)\Phi(u_j+\eta) = a_j\varpi_j.$$

两部分各自为零，故 $R = 0$，即 $d_j F_{i, j+2} = \Lambda(u_j) F_{i, j+1} - a_j F_{ij}$。

**(b) 证明 Plücker 恒等式**。
记列向量 $\mathbf{v}_m = \begin{pmatrix} x_m \\ y_m \end{pmatrix} \equiv \begin{pmatrix} Q_m \\ Q_m S_m \end{pmatrix} \in \mathbb{C}^2$，则 $F_{ij} = x_i y_j - x_j y_i$。直接展开任意四个指标 $(a, b, c, d)$ 的二次组合：

$$F_{ac} F_{bd} - F_{ab} F_{cd} - F_{bc} F_{ad}$$

$$= (x_a y_c - x_c y_a)(x_b y_d - x_d y_b) - (x_a y_b - x_b y_a)(x_c y_d - x_d y_c) - (x_b y_c - x_c y_b)(x_a y_d - x_d y_a).$$

展开共 $12$ 项：
- 第一组：$x_a x_b y_c y_d - x_a x_d y_c y_b - x_c x_b y_a y_d + x_c x_d y_a y_b$；
- 第二组：$-x_a x_c y_b y_d + x_a x_d y_b y_c + x_b x_c y_a y_d - x_b x_d y_a y_c$；
- 第三组：$-x_b x_a y_c y_d + x_b x_d y_c y_a + x_c x_a y_b y_d - x_c x_d y_b y_a$。

每一项都两两精准抵消，总和严格为零！令 $(a, b, c, d) = (0, 1, D, D+1)$，得

$$F_{0D}\, F_{1, D+1} = F_{01}\, F_{D, D+1} + F_{1D}\, F_{0, D+1}.$$

再由定义算出相邻项 $F_{m, m+1} = Q_m Q_{m+1}(S_{m+1} - S_m) = \varpi_m$，代入 $F_{01} = \varpi_0$ 与 $F_{D, D+1} = \varpi_D$ 即得

$$F_{0D}\, F_{1, D+1} = \varpi_0\,\varpi_D + F_{1D}\, F_{0, D+1} \qquad (D \ge 1).$$

**(c) 检验 $D = 1$ 与 $D = 2$**。
- 当 $D = 1$ 时，$F_{11} = 0$，恒等式退化为 $F_{01} F_{12} = \varpi_0\varpi_1 + 0 = \varpi_0\varpi_1$，这与 $F_{01} = \varpi_0, F_{12} = \varpi_1$ 完全恒等。
- 当 $D = 2$ 时，恒等式给出 $F_{02} F_{13} = \varpi_0\varpi_2 + F_{12} F_{03}$。在无扭转情形 $\kappa_\phi = 1$ 下，有 $F_{02} = \Lambda(u_0)$、$F_{13} = \Lambda(u_1)$、$F_{12} = \Phi(u_1)$、$\varpi_0 = \Phi(u_0)$、$\varpi_2 = \Phi(u_2)$，从而直接解出融合自旋-$1$（$3$ 维辅助空间）传递矩阵的本征值：

$$F_{03} = \frac{\Lambda(u_0)\Lambda(u_1) - \Phi(u_0)\Phi(u_2)}{\Phi(u_1)}.$$

</details>

---

## 参考

- **R. J. Baxter**, *Exactly Solved Models in Statistical Mechanics* (Academic Press, 1982)：第 8–9 章（六顶点模型、对易传递矩阵、$T$–$Q$ 方程与 $Q$-算符的奠基之作）。
- **L. D. Faddeev**, *How Algebraic Bethe Ansatz works for integrable model*, Les Houches Lectures (1996), `hep-th/9605187`：代数 Bethe Ansatz 最清晰、自洽的入门讲义。
- **V. E. Korepin, N. M. Bogoliubov, A. G. Izergin**, *Quantum Inverse Scattering Method and Correlation Functions* (Cambridge University Press, 1993)：第 I 部分（坐标与代数 Bethe Ansatz、RTT 关系与量子逆散射系统教材）。
- **M. Takahashi**, *Thermodynamics of One-Dimensional Solvable Models* (Cambridge University Press, 1999)：第 1–4 章（一维 XXX / XXZ 链坐标 Bethe Ansatz、快度参数化与后续 TBA 的标准教材）。
- **E. K. Sklyanin**, *Boundary conditions for integrable quantum systems*, J. Phys. A: Math. Gen. **21**, 2375–2389 (1988)：开边界反射方程（BYBE）与双行传递矩阵的开创性论文。
- **Yuguan Li & M. T. Batchelor**, *arXiv:2612.46352* (2026), §2：射影多项式空间 $\mathbb{CP}^M$ 中的 Baxter $T$–$Q$ 方程、融合行列式 $F_{ij}$ 与 Plücker 恒等式在严格证明可积热力学中的现代应用。
