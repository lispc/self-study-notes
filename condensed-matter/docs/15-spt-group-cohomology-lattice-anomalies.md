# SPT 相的群上同调构造、Else–Nayak 边缘指标与格点 't Hooft 反常

> 本书位置：凝聚态物理入门导论 第 15 章（从第 12 章的自由费米子拓扑相、12s 拓扑序四象限与第 14 章的 FDQC/QCA 理论出发，系统进入相互作用对称性保护拓扑相的群上同调构造与格点 't Hooft 反常理论）。
> 前置知识：[拓扑物态入门](12-topological-phases.md)（自由费米子拓扑相入门）；[拓扑序：长程纠缠、规范结构与弦网](12s-topological-order.md)（SRE 与 LRE 划分、SPT 四象限）；[FDQC、QCA 与 GNVW 指标](14-fdqc-qca-gnvw-index.md)（局域有限深度量子电路、量子元胞自动机与一维 GNVW 指标群 $Q_1$）；[同调代数、群上同调与谱序列](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)（群上同调 $H^2, H^3$、射影表示、Bockstein 与滤过）；[高阶同伦群、分类空间与 Eilenberg–MacLane 空间](../../topology/docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)（$BG = K(G,1)$ 与群上同调的拓扑诠释）；[反常、CKM 矩阵、中微子与 BSM](../../qft-sm/docs/stage-06-standard-model/05-anomalies-ckm-neutrinos-bsm.md)（连续场论中的量子反常）；[手征对称性破缺、禁闭与强子谱](../../qft-sm/docs/stage-06-standard-model/03s-chiral-symmetry-breaking-confinement-hadrons.md)（连续场论的 't Hooft 反常匹配）。
> 下游接口：[广义对称性、拓扑激发统计与反常分类](16-generalized-symmetries-statistics-classification.md)（高阶形式对称性与拓扑激发统计）；[论文导读：有限对称性的规范-时间对偶与全维分类](../../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)（arXiv:2607.06279 精读）。
> 学习目标：掌握对称 FDQC 等价下的 SPT 定义与一维簇态的边缘射影表示 $H^2(G, U(1))$；会从齐次 $(d+1)$-上循环完整构造 $d$ 维 Chen–Gu–Liu–Wen 固定点波函数，并推导带边界二维 Levin–Gu 模型诱导的一维非逐点 $\mathbb{Z}_2$ 边缘对称性；能独立完成 Else–Nayak 对称补丁截断、五边形恒等式证明 3-上循环条件与手算 $\omega(1,1,1) = -1$；理解格点 't Hooft 反常的三重等价视角（不可逐点化、无对称 SRE 基态、规范化障碍），认识一维完备性（Seifnashri–Shirley 2025）与二维圆盘边界 GNVW 障碍 $H^2(G, Q_1)$（Shirley–Zhang–Ji–Levin 2025）带来的高维分离。
>
> 记号约定：全章采用自旋/格点多体系统（有限维局域希尔伯特空间），自然单位 $\hbar = 1$；泡利算符记为 $X_i, Y_i, Z_i$，计算基满足 $Z_i \lvert 0\rangle = +\lvert 0\rangle$、$Z_i \lvert 1\rangle = -\lvert 1\rangle$；群上同调 $H^n(G, A)$ 除非特别说明均取有限群 $G$ 在系数阿贝尔群 $A$（如 $U(1)$ 或 $Q_1$）上的平凡作用。

---

## 1. 一句话总结

**对称性保护拓扑（SPT）相是“去掉对称性可被有限深度量子电路（FDQC）拆成直积态、但要求电路逐门守恒对称性却拆不动”的短程纠缠物态：体内的非平庸群上循环 $\nu \in H^{d+1}(G, U(1))$（Chen–Gu–Liu–Wen 构造）在闭流形上严格守恒逐点对称性，却在开边界上必然迫出无法局域逐点化的反常边缘对称性。对一维非逐点对称性做有限区间截断（Else–Nayak 指标），端点缺陷算符的结合律直接吐出受 FDQC 共轭保护的 3-上循环不变量 $[\omega] \in H^3(G, U(1))$，它在一维同时等价于“不可逐点化”“无对称短程纠缠基态（反常匹配）”与“不可规范化”三重障碍（Seifnashri–Shirley 2025 证明其完备性）；而进入二维后，圆盘截断的边界缺陷本身成为一维 QCA，额外携带着非平庸 GNVW 指标类 $[\nu] \in H^2(G, Q_1)$（Shirley–Zhang–Ji–Levin 2025），首次令“不可逐点化”与“禁止对称直积态的传统 't Hooft 反常”在格点上分道扬镳。**

---

## 2. 对称 FDQC 等价与一维 SPT 相的 $H^2(G, U(1))$ 分类

### 2.1 逐点对称性、对称 FDQC 与 SPT 相的严格定义

在[拓扑序补充材料](12s-topological-order.md)中，我们以“能否被有限深度局域量子电路拆解为直积态”把有能隙量子多体基态划分为**短程纠缠（SRE）**与**长程纠缠（LRE）**两大阵营。现在引入一个有限内部对称群 $G$。最基本、物理上最“无反常”的对称性实现是**逐点对称性（onsite symmetry）**：整个晶格希尔伯特空间为张量积 $\mathcal{H} = \bigotimes_x \mathcal{H}_x$，每个群元 $g \in G$ 表示为单格点幺正算符的张量积

$$S(g) = \bigotimes_x u_x(g), \qquad u_x(g) u_x(h) = u_x(gh).$$

逐点对称性不存在任何格点间纠缠，也不需要选定空间维数或边界条件就能局域地作用在任意子区域上。

回顾[第 14 章](14-fdqc-qca-gnvw-index.md)，一个深度为 $D$、局域门支撑半径有界的有限深度量子电路写作 $U = \prod_{\ell=1}^D \bigl(\bigotimes_{b \in \mathcal{B}_\ell} u_b\bigr)$，其中每一层 $\mathcal{B}_\ell$ 由两两不相交的有界局域块 $b$ 组成。我们称 $U$ 是一个**对称 FDQC（symmetric FDQC）**，当且仅当**每一个局域门 $u_b$ 自身都与对称性对易**：

$$u_b\, S(g) = S(g)\, u_b, \qquad \forall b,\; \forall g \in G.$$

务必分辨这里极其微妙的一字之差：**逐门对称**（每个局域门 $u_b$ 单独与 $S(g)$ 对易）远强于**整体对称**（仅要求总电路满足 $U S(g) = S(g) U$）。如果 $U$ 逐门对称，那么将每个门 $u_b = e^{-i h_b}$ 连续插值为 $u_b(s) = e^{-i s h_b}$（$s \in [0,1]$）便给出一条保持 $G$ 对称性且不关闭能隙的绝热路径；反之，若 $U$ 仅整体对称而不逐门对称，它的“拆解”就无法通过对称局域演化实现——第 2.2 节的簇态与第 3 节的 CGLW 构造全靠这一差别诞生。

据此，固定逐点对称性 $S(g)$ 后，我们可以给出玻色/自旋系统中 **SPT 相** 的精确定义：在允许并入携带 $G$ 线性表示的平庸辅助自由度（直积态 $\lvert\text{anc}\rangle$）的稳定等价意义下，两个 $G$-对称的 SRE 态 $\lvert\Psi_1\rangle$ 与 $\lvert\Psi_2\rangle$ 属于同一个 **SPT 相**，当且仅当存在**对称 FDQC** $U_{\mathrm{sym}}$ 使得

$$\lvert\Psi_2\rangle \otimes \lvert\text{anc}_2\rangle = U_{\mathrm{sym}} \bigl(\lvert\Psi_1\rangle \otimes \lvert\text{anc}_1\rangle\bigr).$$

若一个 $G$-对称的 SRE 态与平庸对称直积态不等价，就称它处于非平庸 SPT 相：它能被普通 FDQC 解缠为直积态（因而无内禀拓扑序、拓扑纠缠熵 $\gamma = 0$），却不能被任何**逐门对称**的 FDQC 解缠。

### 2.2 一维精确模型：$\mathbb{Z}_2 \times \mathbb{Z}_2$ 簇态

一维相互作用玻色 SPT 最简洁、完全可精确求解的典范模型是定义在量子比特链上的**一维簇态（1D cluster state）**。在包含 $2N$ 个格点（周期边界条件 $i + 2N \equiv i$）的一维环上，哈密顿量为

$$H_{\mathrm{cluster}} = -\sum_{i=1}^{2N} K_i, \qquad K_i \equiv Z_{i-1} X_i Z_{i+1}.$$

我们逐项验证它的全部性质。

**1. 对易稳定子与唯一有能隙基态。** 显然 $K_i^\dagger = K_i$ 且 $K_i^2 = I$。对于相邻两项 $K_i = Z_{i-1} X_i Z_{i+1}$ 与 $K_{i+1} = Z_i X_{i+1} Z_{i+2}$，它们在格点 $i$ 处有反对易对 $(X_i, Z_i)$，在格点 $i+1$ 处又有反对易对 $(Z_{i+1}, X_{i+1})$，两个负号相消故 $[K_i, K_{i+1}] = 0$；对 $\lvert i - j\rvert = 2$，两项仅在共同格点处均为 $Z$，同样对易。因此 $[K_i, K_j] = 0$ 对所有 $i, j$ 成立。闭链上 $2N$ 个独立对易稳定子唯一锁定基态 $K_i \lvert\Psi_{\mathrm{cluster}}\rangle = +\lvert\Psi_{\mathrm{cluster}}\rangle$，能隙 $\Delta = 2$。

**2. 显式 FDQC 解缠器证明它是 SRE。** 定义最近邻受控相位门（controlled-$Z$ 门）

$$CZ_{i,j} = \frac{1 + Z_i + Z_j - Z_i Z_j}{2} = \operatorname{diag}(1, 1, 1, -1).$$

所有 $CZ_{i,i+1}$ 在 $Z$ 基下均对角，彼此对易且满足 $CZ_{i,j}^2 = I$。在计算基 $\lvert s_i, s_j\rangle$（$s_i, s_j \in \{0,1\}$）上直接计算它对 $X_i$ 的共轭作用：

$$CZ_{i,j} X_i CZ_{i,j} \lvert s_i, s_j\rangle = (-1)^{s_i s_j + (1-s_i)s_j} \lvert 1-s_i, s_j\rangle = (-1)^{s_j} \lvert 1-s_i, s_j\rangle = X_i Z_j \lvert s_i, s_j\rangle.$$

于是 $CZ_{i,j} X_i CZ_{i,j} = X_i Z_j$。将所有最近邻 $CZ$ 门分成偶键层与奇键层，构成一个**深度为 2 的 FDQC**：

$$U_{CZ} \equiv \left(\prod_{k=1}^{N} CZ_{2k, 2k+1}\right) \left(\prod_{k=1}^{N} CZ_{2k-1, 2k}\right) = \prod_{i=1}^{2N} CZ_{i,i+1}.$$

将其共轭作用在平庸顺磁体 $H_0 = -\sum_{i=1}^{2N} X_i$（其基态为直积态 $\lvert +\dots +\rangle = \bigotimes_i \frac{\lvert 0\rangle + \lvert 1\rangle}{\sqrt{2}}$）上，立刻得到

$$U_{CZ} X_i U_{CZ}^\dagger = CZ_{i-1,i} CZ_{i,i+1}\, X_i\, CZ_{i,i+1} CZ_{i-1,i} = Z_{i-1} X_i Z_{i+1} = K_i,$$

因而

$$H_{\mathrm{cluster}} = U_{CZ} H_0 U_{CZ}^\dagger, \qquad \lvert\Psi_{\mathrm{cluster}}\rangle = U_{CZ} \lvert +\dots +\rangle.$$

这就严格证明了 $\lvert\Psi_{\mathrm{cluster}}\rangle$ 是短程纠缠态（SRE）。

**3. 逐点 $\mathbb{Z}_2^{\mathrm{even}} \times \mathbb{Z}_2^{\mathrm{odd}}$ 对称性与非逐门对称的 $U_{CZ}$。** 考虑偶格点与奇格点上各自独立的自旋翻转对称性：

$$S_e = \prod_{k=1}^{N} X_{2k}, \qquad S_o = \prod_{k=1}^{N} X_{2k+1}.$$

显然 $S_e^2 = S_o^2 = I$、$[S_e, S_o] = 0$，生成逐点对称群 $G = \mathbb{Z}_2 \times \mathbb{Z}_2$。检查它们与每个稳定子的对易关系：对偶数 $i = 2k$，$S_e$ 仅碰到 $K_{2k}$ 中的 $X_{2k}$（对易），$S_o$ 同时碰到 $Z_{2k-1}$ 与 $Z_{2k+1}$（两次反对易相消，对易）；对奇数 $i = 2k+1$ 角色互换，故 $[S_e, H_{\mathrm{cluster}}] = [S_o, H_{\mathrm{cluster}}] = 0$。

然而，单个局域门 $CZ_{2k, 2k+1}$ 并**不**与 $S_e$ 对易！由 $CZ_{i,j} X_i CZ_{i,j} = X_i Z_j$ 左右同乘 $X_i$ 得 $X_i CZ_{i,j} X_i = Z_j CZ_{i,j}$，于是

$$S_e\, CZ_{2k, 2k+1}\, S_e = Z_{2k+1}\, CZ_{2k, 2k+1} \neq CZ_{2k, 2k+1}.$$

只有在**闭链**上把所有门乘起来时，每个奇格点的 $Z_{2k+1}$ 恰从左右两条键各出现一次而平方消去：

$$S_e U_{CZ} S_e = U_{CZ} \prod_{k=1}^{N} (Z_{2k-1} Z_{2k+1}) = U_{CZ} \prod_{k=1}^{N} Z_{2k-1}^2 = U_{CZ}.$$

也就是说，$U_{CZ}$ 在闭链上只是**整体对称**，却不是**逐门对称**的 FDQC！下面我们通过开边界上的射影表示严格证明：不存在任何逐门对称的 FDQC 能把 $\lvert\Psi_{\mathrm{cluster}}\rangle$ 解缠为直积态。

### 2.3 开边界上的射影表示与 $H^2(G, U(1))$

把簇态哈密顿量截断到有限开链 $[1, 2N]$（$N \ge 2$），只保留全部支撑在链内的体稳定子：

$$H_{\mathrm{open}} = -\sum_{i=2}^{2N-1} Z_{i-1} X_i Z_{i+1}.$$

链上共有 $2N$ 个量子比特，而体稳定子仅有 $2N - 2$ 个独立对易项，因此基态子空间维度为 $2^{2N - (2N-2)} = 4$（4 重精确简并）。容易直接验证以下局域在左右两端的算符与全部体稳定子 $K_2, \dots, K_{2N-1}$ 对易，且各自构成一对完整的有效自旋-$1/2$ 泡利代数：

$$\tilde{X}_L = X_1 Z_2, \qquad \tilde{Y}_L = Y_1 Z_2, \qquad \tilde{Z}_L = Z_1,$$

$$\tilde{X}_R = Z_{2N-1} X_{2N}, \qquad \tilde{Y}_R = Z_{2N-1} Y_{2N}, \qquad \tilde{Z}_R = Z_{2N}.$$

验证例如 $\tilde{X}_L$：它与 $K_2 = Z_1 X_2 Z_3$ 在格点 $1, 2$ 两处均反对易因而对易，与 $K_3 = Z_2 X_3 Z_4$ 共享 $Z_2$ 因而对易，与其余体项不相交；且 $\tilde{X}_L \tilde{Y}_L = (X_1 Z_2)(Y_1 Z_2) = X_1 Y_1 = i Z_1 = i \tilde{Z}_L$。

现在把整体对称算符 $S_e = \prod_{k=1}^{N} X_{2k}$ 与 $S_o = \prod_{k=0}^{N-1} X_{2k+1}$ 限制到基态子空间（所有 $K_i = +1$，$2 \le i \le 2N-1$）。分别将全部偶数指标与奇数指标的体稳定子连乘，内部 $Z$ 算符成对消去：

$$\prod_{k=1}^{N-1} K_{2k} = \prod_{k=1}^{N-1} (Z_{2k-1} X_{2k} Z_{2k+1}) = Z_1 \left(\prod_{k=1}^{N-1} X_{2k}\right) Z_{2N-1},$$

$$\prod_{k=1}^{N-1} K_{2k+1} = \prod_{k=1}^{N-1} (Z_{2k} X_{2k+1} Z_{2k+2}) = Z_2 \left(\prod_{k=1}^{N-1} X_{2k+1}\right) Z_{2N}.$$

将两式分别与 $S_e$、$S_o$ 对比，立即得到恒等式

$$S_e = Z_1 \left(\prod_{k=1}^{N-1} K_{2k}\right) (Z_{2N-1} X_{2N}), \qquad S_o = (X_1 Z_2) \left(\prod_{k=1}^{N-1} K_{2k+1}\right) Z_{2N}.$$

在体基态子空间 $K_i = +1$ 中，体部分坍缩为恒等算符，对称性完全分解为左右两端有效边缘算符的张量积：

$$S_e\big|_{\mathrm{GS}} = \tilde{Z}_L \otimes \tilde{X}_R, \qquad S_o\big|_{\mathrm{GS}} = \tilde{X}_L \otimes \tilde{Z}_R.$$

惊人的现象发生了：尽管全局算符 $S_e$ 与 $S_o$ 严格对易（$S_e S_o = S_o S_e = \tilde{Y}_L \otimes \tilde{Y}_R$），**单独看任意一个端点，对称性生成元却彼此反对易**：

$$U_L(e) = \tilde{Z}_L, \qquad U_L(o) = \tilde{X}_L \implies U_L(e)\, U_L(o) = - U_L(o)\, U_L(e).$$

将 $G = \mathbb{Z}_2 \times \mathbb{Z}_2$ 记为 $\{(a, b) : a, b \in \{0, 1\}\}$，令 $U_L(a, b) = \tilde{Z}_L^a \tilde{X}_L^b$，则它们在左边缘实现了一个**射影表示（projective representation）**：

$$U_L(g)\, U_L(h) = \omega(g, h)\, U_L(gh), \qquad \omega\bigl((a_1, b_1), (a_2, b_2)\bigr) = (-1)^{b_1 a_2}.$$

回忆[群上同调章](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)，射影表示的因子组 $\omega(g, h) \in U(1)$ 满足 2-上循环条件 $\omega(g, h)\omega(gh, k) = \omega(h, k)\omega(g, hk)$，改变基态相位选择 $U_L(g) \mapsto \alpha(g) U_L(g)$ 仅使 $\omega$ 乘上一个 2-上边缘 $\alpha(g)\alpha(h)/\alpha(gh)$，因此射影表示的等价类由二阶群上同调群 $H^2(G, U(1))$ 分类。对阿贝尔群 $G$，交换子比值 $\omega(g, h)/\omega(h, g)$ 在 2-上边缘变换下严格不变；这里

$$\frac{\omega(e, o)}{\omega(o, e)} = -1 \neq +1,$$

证明左边缘实现了 $H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$ 的**唯一非平庸元素**（右边缘携带互逆类 $\omega^{-1} = \omega$，故左右拼合后总表示退回线性表示）。

这也一举说明了为什么 4 重简并受对称性保护，且簇态不可能由对称 FDQC 解缠为直积态：任何保留 $G$ 对称性的局域微扰（包括在左端作用任意对称 FDQC）都只能把边缘希尔伯特空间映射到一个具有**相同射影类** $[\omega]$ 的表示上；由 Schur 引理，携带着 $\omega(e, o)/\omega(o, e) = -1$ 的任何不可约表示维数至少为 2，故两端简并度在不断开体能隙、不破坏 $G$ 对称性的前提下不可能被消除。事实上，一维一般对称群 $G$ 的玻色 SPT 相完全由二阶群上同调 $H^2(G, U(1))$ 分类（通过矩阵乘积态 MPS 的虚拟指标射影表示可严格证明，参见[第 12s 章](12s-topological-order.md)与计算多体书的 DMRG 章节）。

| 经典一维 SPT 模型 | 对称群 $G$ | 分类群 $H^2(G, U(1))$ | 边缘射影表示 | 边缘自由度 |
|---|---|---|---|---|
| 一维簇态 $H = -\sum Z_{i-1} X_i Z_{i+1}$ | $\mathbb{Z}_2 \times \mathbb{Z}_2$ | $\mathbb{Z}_2$ | $U_L(e) U_L(o) = - U_L(o) U_L(e)$ | 每端一个自旋-$1/2$ |
| Haldane / AKLT 自旋-$1$ 链 | $\mathrm{SO}(3)$ | $\mathbb{Z}_2$ | $\mathrm{SU}(2)$ 半整数自旋表示（转 $2\pi$ 得 $-1$） | 每端一个自旋-$1/2$ |
| 含时间反演的自旋-$1$ 链 | $\mathbb{Z}_2^T$（反幺正） | $\mathbb{Z}_2$ | $\mathcal{T}_L^2 = -1$（Kramers 简并） | 每端一个 Kramers 双重态 |

---

## 3. 高维 SPT 的群上同调构造（Chen–Gu–Liu–Wen, 2011）与 Levin–Gu 模型

一维 SPT 的分类群是 $H^2(G, U(1))$，而 $d$ 维空间（$(d+1)$ 维时空）中的玻色 SPT 相是否对应更高阶的群上同调 $H^{d+1}(G, U(1))$？Chen、Gu、Liu 与 Wen（2011/2013）给出了肯定的系统构造：对任意有限群 $G$ 与任意 $(d+1)$-上循环 $\nu \in Z^{d+1}(G, U(1))$，都可以直接在 $d$ 维三角剖分晶格上写出一个精确可解的固定点波函数与对角 FDQC 解缠器。

### 3.1 齐次与非齐次 $(d+1)$-上循环

为了把群上同调直接翻译为三角剖分上的几何相位，最方便的是**齐次（homogeneous）上循环**记号。回顾[群上同调章](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)，一个齐次 $n$-上链是函数 $\nu: G^{n+1} \to U(1)$，满足左 $G$-不变性（齐次条件）：

$$\nu(g g_0, g g_1, \dots, g g_n) = \nu(g_0, g_1, \dots, g_n), \qquad \forall g, g_0, \dots, g_n \in G.$$

上边缘算符 $\mathrm{d}$ 把 $n$-上链映为 $(n+1)$-上链：

$$(\mathrm{d}\nu)(g_0, g_1, \dots, g_{n+1}) \equiv \prod_{k=0}^{n+1} \nu(g_0, \dots, \widehat{g_k}, \dots, g_{n+1})^{(-1)^k},$$

其中 $\widehat{g_k}$ 表示省去该自变量。满足 $\mathrm{d}\nu = 1$ 的齐次 $n$-上链称为齐次 $n$-上循环，记作 $\nu \in Z^n(G, U(1))$。它与标准的**非齐次（inhomogeneous）** $n$-上循环 $\omega: G^n \to U(1)$ 之间是一一对应的：

$$\omega(h_1, h_2, \dots, h_n) = \nu(1, h_1, h_1 h_2, \dots, h_1 h_2 \cdots h_n),$$

$$\nu(g_0, g_1, \dots, g_n) = \omega(g_0^{-1} g_1, g_1^{-1} g_2, \dots, g_{n-1}^{-1} g_n).$$

以 $n = 3$ 为例，取 $(g_0, g_1, g_2, g_3, g_4) = (1, g, gh, ghk, ghkl)$，齐次条件 $(\mathrm{d}\nu)(g_0, g_1, g_2, g_3, g_4) = 1$ 立刻化为非齐次 3-上循环方程

$$\delta\omega(g, h, k, l) \equiv \frac{\omega(h, k, l)\,\omega(g, hk, l)\,\omega(g, h, k)}{\omega(gh, k, l)\,\omega(g, h, kl)} = 1.$$

在[分类空间章](../../topology/docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)的视角下，$H^{d+1}(G, U(1)) \cong H^{d+1}(BG, U(1))$ 正是 $(d+1)$ 维拓扑项（Dijkgraaf–Witten 响应作用量）的分类群；CGLW 的绝妙之处，在于把 $(d+1)$ 维单纯形上的拓扑作用量“压扁”为 $d$ 维空间波函数的相位因子。

### 3.2 一般 $d$ 维 CGLW 固定点波函数与闭流形对称性证明

取一个定向的 $d$ 维三角剖分流形 $X$，并赋予它一个**分支结构（branching structure）**——即给所有顶点指定局部无圈偏序，使每个 $d$-单纯形 $\Delta$ 的顶点按序排列为 $\Delta = [i_0, i_1, \dots, i_d]$（$i_0 \lt i_1 \lt \dots \lt i_d$）。比较该顶点排序诱导的定向与流形 $X$ 的给定定向，每个 $d$-单纯形附带定向符号 $s(\Delta) \in \{+1, -1\}$。

在每个顶点 $i$ 上放置以群元为正交基的局域希尔伯特空间 $\mathcal{H}_i = \mathbb{C}[G] = \operatorname{span}\{\lvert g_i\rangle : g_i \in G\}$。定义逐点左乘对称性

$$S(g)\,\lvert \{g_i\}\rangle = \lvert \{g g_i\}\rangle, \qquad g \in G.$$

平庸 $G$-对称直积态是所有顶点上的等权叠加：

$$\lvert \Psi_0\rangle = \bigotimes_i \left(\frac{1}{\sqrt{\lvert G\rvert}} \sum_{g_i \in G} \lvert g_i\rangle\right), \qquad S(g)\lvert\Psi_0\rangle = \lvert\Psi_0\rangle.$$

给定齐次 $(d+1)$-上循环 $\nu \in Z^{d+1}(G, U(1))$，定义在计算基 $\lvert \{g_i\}\rangle$ 下严格对角的局域幺正算符

$$U_\nu = \sum_{\{g_i\}} \left(\prod_{\Delta = [i_0 \dots i_d] \in X} \nu(1, g_{i_0}, \dots, g_{i_d})^{s(\Delta)}\right) \lvert \{g_i\}\rangle\langle \{g_i\}\rvert.$$

因为每个因子 $\nu(1, g_{i_0}, \dots, g_{i_d})^{s(\Delta)}$ 都是对角相门且支撑在单个 $d$-单纯形 $\Delta$ 上，彼此完全对易，按单纯形着色的有限层数排布即构成一个**有限深度对角量子电路（FDQC）**。由此构造的 **CGLW 固定点波函数** 为

$$\lvert\Psi_\nu\rangle \equiv U_\nu \lvert\Psi_0\rangle = \frac{1}{\lvert G\rvert^{N_v/2}} \sum_{\{g_i\}} \left(\prod_{\Delta = [i_0 \dots i_d] \in X} \nu(1, g_{i_0}, \dots, g_{i_d})^{s(\Delta)}\right) \lvert \{g_i\}\rangle,$$

对应的精确可解父哈密顿量为 $H_\nu = U_\nu H_0 U_\nu^\dagger$（其中 $H_0 = -\sum_i \lvert +_i\rangle\langle +_i\rvert$，$\lvert +_i\rangle = \lvert G\rvert^{-1/2}\sum_{g_i}\lvert g_i\rangle$）。显然 $\lvert\Psi_\nu\rangle$ 是短程纠缠态（由 FDQC $U_\nu$ 产生）。

现在我们完整证明：当 $X$ 是**闭流形**（$\partial X = \emptyset$）时，$\lvert\Psi_\nu\rangle$ 与 $U_\nu$ 严格满足 $G$ 对称性，尽管构成 $U_\nu$ 的**单个单纯形门并不对称**！

考察共轭算符 $U_\nu^{-1} S(g) U_\nu S(g)^{-1}$ 在任意计算基态 $\lvert \{g'_i\}\rangle$ 上的本征值。首先计算 $S(g) U_\nu S(g)^{-1} \lvert \{g'_i\}\rangle$：

$$S(g) U_\nu S(g)^{-1} \lvert \{g'_i\}\rangle = \left(\prod_{\Delta = [i_0 \dots i_d]} \nu(1, g^{-1} g'_{i_0}, \dots, g^{-1} g'_{i_d})^{s(\Delta)}\right) \lvert \{g'_i\}\rangle.$$

利用齐次条件 $\nu(1, g^{-1} g'_{i_0}, \dots, g^{-1} g'_{i_d}) = \nu(g, g'_{i_0}, \dots, g'_{i_d})$，再左乘 $U_\nu^{-1}$，得到该对角算符的精确本征相位：

$$\Phi_g(\{g'_i\}) \equiv \langle \{g'_i\}\rvert U_\nu^{-1} S(g) U_\nu S(g)^{-1} \lvert \{g'_i\}\rangle = \prod_{\Delta = [i_0 \dots i_d] \in X} \left(\frac{\nu(g, g'_{i_0}, \dots, g'_{i_d})}{\nu(1, g'_{i_0}, \dots, g'_{i_d})}\right)^{s(\Delta)}.$$

对每一个 $d$-单纯形 $\Delta = [i_0, \dots, i_d]$，几何上把参考群元 $1$ 与 $g$ 视为两个锥顶点，在 $(d+2)$-元组 $(1, g, g'_{i_0}, \dots, g'_{i_d})$ 上应用 $(d+1)$-上循环条件 $(\mathrm{d}\nu)(1, g, g'_{i_0}, \dots, g'_{i_d}) = 1$：

$$\nu(g, g'_{i_0}, \dots, g'_{i_d})\, \nu(1, g'_{i_0}, \dots, g'_{i_d})^{-1} \prod_{m=0}^{d} \nu(1, g, g'_{i_0}, \dots, \widehat{g'_{i_m}}, \dots, g'_{i_d})^{(-1)^{m+2}} = 1.$$

移项立刻得到单个单纯形上的核心恒等式：

$$\frac{\nu(g, g'_{i_0}, \dots, g'_{i_d})}{\nu(1, g'_{i_0}, \dots, g'_{i_d})} = \prod_{m=0}^{d} \nu(1, g, g'_{i_0}, \dots, \widehat{g'_{i_m}}, \dots, g'_{i_d})^{-(-1)^m}.$$

注意边界算符 $\partial \Delta = \sum_{m=0}^{d} (-1)^m [i_0, \dots, \widehat{i_m}, \dots, i_d]$。将上式对全部 $d$-单纯形 $\Delta \in X$ 带定向指数 $s(\Delta)$ 连乘时，每一个**内部 $(d-1)$-单纯形** $\sigma$ 都恰好被两个相邻 $d$-单纯形 $\Delta_+, \Delta_-$ 共享，并且二者诱导在 $\sigma$ 上的边界定向严格相反，因而其贡献一正一负**精确抵消**！只剩下流形边界 $\partial X = \sum_{\sigma \in \partial X} s(\sigma)\sigma$ 上的项存活：

$$\Phi_g(\{g'_i\}) = \prod_{\sigma = [j_0 \dots j_{d-1}] \in \partial X} \nu(1, g, g'_{j_0}, \dots, g'_{j_{d-1}})^{-s(\sigma)}.$$

当 $X$ 是**闭流形**（$\partial X = \emptyset$）时，右端为空积 $\Phi_g(\{g'_i\}) \equiv 1$，因此 $S(g) U_\nu S(g)^{-1} = U_\nu$，于是

$$S(g) \lvert\Psi_\nu\rangle = S(g) U_\nu \lvert\Psi_0\rangle = U_\nu S(g) \lvert\Psi_0\rangle = U_\nu \lvert\Psi_0\rangle = \lvert\Psi_\nu\rangle.$$

这在任意维数 $d$ 下完成了 CGLW 波函数对称性的严格证明。注意：对单个单纯形 $\Delta$ 而言，$\frac{\nu(g, g'_{i_0}, \dots)}{\nu(1, g'_{i_0}, \dots)}$ 并不等于 $1$（它等于边界 $(d-1)$-面上的相位之积），故 $U_\nu$ 如同簇态的 $U_{CZ}$ 一样，**仅在闭流形上整体对称，而不逐门对称**。若把 $\nu$ 改为上边缘 $\nu' = \nu \cdot \mathrm{d}\alpha$，则多余的 $\mathrm{d}\alpha$ 项同样在体内抵消，仅对应局域相位规范变换，因此不同的固定点相由上同调类 $[\nu] \in H^{d+1}(G, U(1))$ 标记。

### 3.3 带边界流形与二维 Levin–Gu $\mathbb{Z}_2$ SPT 的非逐点边界对称性

现在让 $X$ 是一个**带边界**的二维定向三角剖分流形（例如圆盘 $D^2$），其边界 $\partial X$ 是一维闭环，由一系列定向边 $\sigma = [i, i+1]$（取 $s(\sigma) = +1$）首尾相连构成。从上面已经证明的精确公式直接读出：

$$U_\nu^{-1} S(g) U_\nu = \Phi_g\, S(g) = V_{\partial X}(g)\, S(g),$$

其中 $V_{\partial X}(g)$ 是**完全支撑在一维边界 $\partial X$ 上**的对角局域相位电路：

$$V_{\partial X}(g) \lvert \{g_i\}\rangle = \left(\prod_{\sigma = [i, i+1] \in \partial X} \nu(1, g, g_i, g_{i+1})^{-s(\sigma)}\right) \lvert \{g_i\}\rangle.$$

它的物理含义极为深刻：如果我们用 $U_\nu^{-1}$ 把体内的自由度全部解缠回平庸直积态（冻结体能隙以上的激发），那么原本作用在整个二维系统上的**逐点对称性** $S(g)$，投影到一维有效边界低能理论后，必然变形为一个**非逐点的局域电路对称性**：

$$S_{\mathrm{edge}}(g) = V_{\partial X}(g)\, S_{\partial X}(g).$$

由于 $U_\nu^{-1} S(g) U_\nu$ 本身是整体对称表示的幺正共轭，在闭合的一维边界 $\partial X$ 上，它自动满足精确的群乘法 $S_{\mathrm{edge}}(g) S_{\mathrm{edge}}(h) = S_{\mathrm{edge}}(gh)$。这也可以直接由 3-上循环条件在 $\partial X$ 上验证：把 $S_{\mathrm{edge}}(g) S_{\mathrm{edge}}(h)$ 作用在基态 $\lvert \{g_i\}\rangle$ 上，利用齐次性与 $(\mathrm{d}\nu)(1, g, gh, gh g_i, gh g_{i+1}) = 1$ 得

$$\nu(1, g, gh g_i, gh g_{i+1})^{-1}\, \nu(1, h, h g_i, h g_{i+1})^{-1} = \nu(1, gh, gh g_i, gh g_{i+1})^{-1}\, \frac{\nu(1, g, gh, gh g_i)}{\nu(1, g, gh, gh g_{i+1})}.$$

对闭环 $\partial X$ 上的所有边连乘时，顶点因子 $\nu(1, g, gh, gh g_i)$ 首尾相消！

现在取最简单的非平庸例子：二维 **Levin–Gu 模型**，$G = \mathbb{Z}_2 = \{0, 1\}$（加法模 2），其分类群为 $H^3(\mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$。非平庸正规化非齐次 3-上循环为 $\omega(a, b, c) = (-1)^{abc}$（仅当 $a = b = c = 1$ 时取 $-1$，其余全为 $+1$；模 2 展开立即验证 $\delta\omega = 1$）。相应的齐次 3-上循环为

$$\nu(g_0, g_1, g_2, g_3) = \omega(g_0 \oplus g_1,\, g_1 \oplus g_2,\, g_2 \oplus g_3) = (-1)^{(g_0 \oplus g_1)(g_1 \oplus g_2)(g_2 \oplus g_3)},$$

其中 $\oplus$ 表示模 2 加法。在二维圆盘的 1D 边界环（$N$ 个量子比特，$s_i \in \{0, 1\}$，周期边界 $s_{N+1} \equiv s_1$）上，代入 $g = 1$ 计算每条边 $[i, i+1]$ 的边界相位因子：

$$\nu(0, 1, s_i, s_{i+1})^{-1} = (-1)^{1 \cdot (1 - s_i) \cdot (s_i \oplus s_{i+1})} = (-1)^{(1 - s_i) s_{i+1}}.$$

该因子仅在 $(s_i, s_{i+1}) = (0, 1)$（从 $0$ 跳到 $1$ 的畴壁）处取 $-1$，其余三种构型均为 $+1$。注意到在**闭合一维环**上，每出现一次 $0 \to 1$ 的畴壁就必然伴随一次 $1 \to 0$ 的畴壁，故 $0 \to 1$ 畴壁总数 $N_{01}$ 恰好等于总畴壁数 $N_{\mathrm{dw}} = \sum_{i=1}^N \frac{1 - Z_i Z_{i+1}}{2}$ 的一半！因此，在任意闭环上我们有三条完全等价的写法：

$$V_{\partial X}(1) = \prod_{i=1}^{N} (-1)^{(1 - s_i) s_{i+1}} = (-1)^{N_{01}} = (-1)^{N_{\mathrm{dw}}/2} = \prod_{i=1}^{N} i^{(1 - Z_i Z_{i+1})/2}.$$

还可以用 $CZ$ 门改写它：因为 $(1 - s_i) s_{i+1} = s_{i+1} - s_i s_{i+1}$，故 $(-1)^{(1-s_i) s_{i+1}} = (-1)^{s_{i+1}} (-1)^{s_i s_{i+1}} = Z_{i+1} CZ_{i,i+1}$；或者直接利用 $\frac{1 - Z_i Z_{i+1}}{2} = s_i + s_{i+1} - 2 s_i s_{i+1}$ 化出 $i^{(1-Z_i Z_{i+1})/2} = i^{s_i} i^{s_{i+1}} CZ_{i,i+1}$，绕环一周每个格点收集到 $i^{2 s_i} = Z_i$，从而得到精确算符恒等式：

$$S_{\mathrm{LG}} \equiv S_{\mathrm{edge}}(1) = \left(\prod_{i=1}^{N} X_i\right) \left(\prod_{i=1}^{N} i^{(1 - Z_i Z_{i+1})/2}\right) = \left(\prod_{i=1}^{N} X_i Z_i\right) \left(\prod_{i=1}^{N} CZ_{i,i+1}\right).$$

我们来**逐项验算** $S_{\mathrm{LG}}^2 = +I$ 对任意环长 $N \ge 2$ 精确成立：

**1. 对易性。** 记 $X_{\mathrm{all}} = \prod_{i=1}^{N} X_i$ 与 $U_{\mathrm{dw}} = \prod_{i=1}^{N} i^{(1 - Z_i Z_{i+1})/2}$。由于同时翻转所有自旋把 $Z_i Z_{i+1}$ 映为 $(-Z_i)(-Z_{i+1}) = Z_i Z_{i+1}$，故 $X_{\mathrm{all}}$ 与每一个键算符 $i^{(1 - Z_i Z_{i+1})/2}$ 严格对易，即 $[X_{\mathrm{all}}, U_{\mathrm{dw}}] = 0$。

**2. 平方计算。** 在单条键上直接检验对角恒等式 $i^{1 - Z_i Z_{i+1}} = (-1)^{(1 - Z_i Z_{i+1})/2} = Z_i Z_{i+1}$（当 $Z_i Z_{i+1} = +1$ 时左右均为 $+1$；当 $Z_i Z_{i+1} = -1$ 时左右均为 $-1$）。于是

$$S_{\mathrm{LG}}^2 = X_{\mathrm{all}}^2\, U_{\mathrm{dw}}^2 = \prod_{i=1}^{N} i^{1 - Z_i Z_{i+1}} = \prod_{i=1}^{N} (Z_i Z_{i+1}) = \prod_{i=1}^{N} Z_i^2 = +I.$$

这里顺带揭示了一个文献中常被忽略的细节：如果去掉单比特 $Z_i$ 因子，写成 CZX 风格的无相位版本 $S_{\mathrm{CZX}} = \bigl(\prod_{i=1}^N X_i\bigr)\bigl(\prod_{i=1}^N CZ_{i,i+1}\bigr)$，由 $X_i X_{i+1} CZ_{i,i+1} X_i X_{i+1} = - Z_i Z_{i+1} CZ_{i,i+1}$ 可算出 $S_{\mathrm{CZX}}^2 = (-1)^N I$，它仅在偶数环长 $N$ 上才构成 $\mathbb{Z}_2$ 表示；而加上 $\prod_i Z_i$ 后得到的 $S_{\mathrm{LG}}$（等价于畴壁相位形式 $\prod_i i^{(1-Z_i Z_{i+1})/2}$）对**任意奇偶环长 $N$** 都严格满足 $S_{\mathrm{LG}}^2 = +I$！

---

## 4. Else–Nayak（2014）截断指标：从非逐点对称性读出 $H^3(G, U(1))$

上一节我们从二维体 SPT 的 3-上循环出发，“自上而下”推导出了边界上的一维非逐点对称性 $S_{\mathrm{edge}}(g)$。现在反过来问一个纯一维的、完全不提及二维体的问题：

> 给你一条一维量子自旋链和一组由 FDQC（或局域性保持幺正算符 QCA）实现的整体对称性 $\{S(g)\}_{g \in G}$（满足 $S(g) S(h) = S(gh)$，$S(1) = I$）。你怎么只在一维链内部做计算，就判断它能不能通过 FDQC 共轭变回逐点对称性？能否直接读出它背后的 3-上同调类 $[\omega] \in H^3(G, U(1))$？

Else 与 Nayak（2014）给出了极其优美的解答：**把对称性截断到有限长区间上，观察区间两端点的缺陷算符如何违反结合律！**

### 4.1 对称补丁算符与端点缺陷因子分解

设一维链上对称性 $\{S(g)\}_{g \in G}$ 由传播半径（因果光锥宽度）有界于 $\xi$ 的 FDQC 实现。选取一个远长于 $\xi$ 的有限区间 $I = [L, R]$（$\lvert I\rvert = R - L \gg \xi$）。我们把 $S(g)$ 截断到区间 $I$ 上（例如只保留支撑与 $I$ 相交的局域门），得到一个支撑在 $I$ 的 $O(\xi)$-邻域内的幺正算符 $P_I(g)$，称为**对称补丁算符（symmetry patch operator）**，满足：

- 对任何支撑深藏在 $I$ 内部（距端点 $L, R$ 均大于 $\xi$）的局域算符 $O$，有 $P_I(g) O P_I(g)^{-1} = S(g) O S(g)^{-1}$；
- 对任何支撑在 $I$ 外部（距 $I$ 大于 $\xi$）的局域算符 $O$，有 $P_I(g) O P_I(g)^{-1} = O$；
- 约定 $P_I(1) = I$。

如果 $S(g)$ 是逐点对称性，自然可以取 $P_I(g) = \bigotimes_{x \in I} u_x(g)$，它严格满足群乘法 $P_I(g) P_I(h) = P_I(gh)$。但对一般的非逐点对称性，截断切开了跨过端点 $L$ 与 $R$ 的局域门，因此 $P_I(g) P_I(h)$ 与 $P_I(gh)$ 不再相等。

尽管如此，考察偏差算符 $P_I(g) P_I(h) P_I(gh)^{-1}$ 对任意局域算符 $O$ 的共轭作用：

- 当 $O$ 深藏在 $I$ 内部时，共轭作用为 $S(g) S(h) S(gh)^{-1} = \mathrm{id}$；
- 当 $O$ 位于 $I$ 外部时，共轭作用同样为 $\mathrm{id}$。

也就是说，$P_I(g) P_I(h) P_I(gh)^{-1}$ 与所有远离两端点 $L, R$ 的算符对易！在自旋/玻色格点系统的张量积希尔伯特空间中，任何仅在两个相距甚远的有界区域 $B_L$（$L$ 的 $O(\xi)$-邻域）与 $B_R$（$R$ 的 $O(\xi)$-邻域）上非平庸作用的幺正算符，必然**因子分解**为两个互相对易的局域幺正算符之积：

$$P_I(g)\, P_I(h) = \Omega_L(g, h)\, \Omega_R(g, h)\, P_I(gh),$$

其中 $\Omega_L(g, h)$ 支撑在 $B_L$，$\Omega_R(g, h)$ 支撑在 $B_R$，且 $[\Omega_L(g, h), \Omega_R(g', h')] = 0$。

这里埋着整个机制的**关键自由度**：方程只固定了乘积 $\Omega_L(g, h)\Omega_R(g, h)$，因此 $\Omega_L(g, h)$ 自身仅在相差一个 $U(1)$ 整体相位的意义下唯一确定——我们随时可以做规范重定义

$$\Omega_L(g, h) \mapsto \lambda(g, h)\, \Omega_L(g, h), \qquad \Omega_R(g, h) \mapsto \lambda(g, h)^{-1}\, \Omega_R(g, h), \qquad \lambda(g, h) \in U(1).$$

### 4.2 结合律导出 3-上循环与五边形恒等式证明

为了书写紧凑，对任意支撑在左端点 $L$ 附近的局域算符 $O_L$，记 $P_I(g)$ 对它的共轭作用为

$${}^g O_L \equiv P_I(g)\, O_L\, P_I(g)^{-1}.$$

由于 $P_I(g)$ 的因果传播半径有界于 $\xi$，${}^g O_L$ 依然局域在左端点 $L$ 附近（与右端点 $R$ 仍相距甚远），从而与所有右端算符对易。同时，连续做两次共轭并非简单的 ${}^{gh} O_L$，而是差一次 $\Omega_L(g, h)$ 共轭：

$${}^g({}^h O_L) = P_I(g) P_I(h)\, O_L\, P_I(h)^{-1} P_I(g)^{-1} = \Omega_L(g, h) \Omega_R(g, h)\, ({}^{gh} O_L)\, \Omega_R(g, h)^{-1} \Omega_L(g, h)^{-1} = \Omega_L(g, h)\, ({}^{gh} O_L)\, \Omega_L(g, h)^{-1},$$

改写为推过公式（下面五边形证明的关键引理）：

$$\Omega_L(g, h)\, ({}^{gh} O_L) = \bigl({}^g({}^h O_L)\bigr)\, \Omega_L(g, h).$$

现在考察三重乘积 $P_I(g) P_I(h) P_I(k)$ 的**结合律**。按两种方式结合展开：

**1. 先左结合：**

$$\bigl(P_I(g) P_I(h)\bigr) P_I(k) = \Omega_L(g, h)\Omega_R(g, h)\, P_I(gh) P_I(k) = \bigl[\Omega_L(g, h)\Omega_L(gh, k)\bigr]\, \bigl[\Omega_R(g, h)\Omega_R(gh, k)\bigr]\, P_I(ghk).$$

**2. 先右结合：**

$$\begin{aligned}
P_I(g)\bigl(P_I(h) P_I(k)\bigr) &= P_I(g)\, \Omega_L(h, k)\Omega_R(h, k)\, P_I(hk) = \bigl({}^g \Omega_L(h, k)\bigr)\bigl({}^g \Omega_R(h, k)\bigr)\, P_I(g) P_I(hk) \\
&= \bigl[({}^g \Omega_L(h, k))\,\Omega_L(g, hk)\bigr]\, \bigl[({}^g \Omega_R(h, k))\,\Omega_R(g, hk)\bigr]\, P_I(ghk).
\end{aligned}$$

右端约去可逆算符 $P_I(ghk)$ 后，左端点算符与右端点算符分别作用在不相交的张量因子空间上。对于张量积空间上的可逆算符，$A_L \otimes A_R = B_L \otimes B_R$ 当且仅当存在**唯一纯相位** $\omega(g, h, k) \in U(1)$ 使得 $A_L = \omega(g, h, k)\, B_L$ 且 $A_R = \omega(g, h, k)^{-1}\, B_R$！这就提取出左端点上的定义方程：

$$\Omega_L(g, h)\,\Omega_L(gh, k) = \omega(g, h, k)\, \bigl(P_I(g)\,\Omega_L(h, k)\,P_I(g)^{-1}\bigr)\,\Omega_L(g, hk).$$

下面利用四重结合律（Mac Lane **五边形恒等式**）严格证明 $\omega(g, h, k)$ 必然满足 3-上循环条件 $\delta\omega(g, h, k, l) = 1$！

考虑左端点算符三重积 $M \equiv \Omega_L(g, h)\,\Omega_L(gh, k)\,\Omega_L(ghk, l)$，我们沿五边形的**两条不同路径**把它全部化简为标准序 $\bigl({}^g({}^h \Omega_L(k, l))\bigr)\bigl({}^g \Omega_L(h, kl)\bigr)\Omega_L(g, hkl)$：

**路径一（先重结合后两项）：** 对后两项 $\Omega_L(gh, k)\Omega_L(ghk, l)$ 用定义方程，再把 $\Omega_L(g, h)$ 用推过公式移过 ${}^{gh}\Omega_L(k, l)$，最后重结合 $\Omega_L(g, h)\Omega_L(gh, kl)$：

$$\begin{aligned}
M &= \omega(gh, k, l)\; \Omega_L(g, h)\, \bigl({}^{gh}\Omega_L(k, l)\bigr)\, \Omega_L(gh, kl) \\
&= \omega(gh, k, l)\; \bigl({}^g({}^h \Omega_L(k, l))\bigr)\; \Omega_L(g, h)\,\Omega_L(gh, kl) \\
&= \omega(gh, k, l)\,\omega(g, h, kl)\; \bigl({}^g({}^h \Omega_L(k, l))\bigr)\,\bigl({}^g \Omega_L(h, kl)\bigr)\,\Omega_L(g, hkl).
\end{aligned}$$

**路径二（先重结合前两项）：** 对前两项 $\Omega_L(g, h)\Omega_L(gh, k)$ 用定义方程，再重结合 $\Omega_L(g, hk)\Omega_L(ghk, l)$，最后因为共轭 $O \mapsto {}^g O$ 是代数自同构，把 ${}^g\bigl(\Omega_L(h, k)\Omega_L(hk, l)\bigr)$ 内部再展开一次：

$$\begin{aligned}
M &= \omega(g, h, k)\; \bigl({}^g \Omega_L(h, k)\bigr)\; \Omega_L(g, hk)\,\Omega_L(ghk, l) \\
&= \omega(g, h, k)\,\omega(g, hk, l)\; {}^g\!\bigl(\Omega_L(h, k)\,\Omega_L(hk, l)\bigr)\,\Omega_L(g, hkl) \\
&= \omega(g, h, k)\,\omega(g, hk, l)\,\omega(h, k, l)\; \bigl({}^g({}^h \Omega_L(k, l))\bigr)\,\bigl({}^g \Omega_L(h, kl)\bigr)\,\Omega_L(g, hkl).
\end{aligned}$$

比较两条路径前方的标量系数（后面的幺正算符完全相同且非零），立得 **3-上循环方程**：

$$\delta\omega(g, h, k, l) = \frac{\omega(h, k, l)\,\omega(g, hk, l)\,\omega(g, h, k)}{\omega(gh, k, l)\,\omega(g, h, kl)} = 1.$$

### 4.3 规范不变性与 FDQC 共轭不变性

$\omega$ 究竟是计算过程中人为选择的副产品，还是对称性 $\{S(g)\}$ 本质的物理不变量？我们逐一检验三种任意选择：

**1. 相位重定义 $\Omega'_L(g, h) = \lambda(g, h)\,\Omega_L(g, h)$。** 因为标量 $\lambda(h, k)$ 与 $P_I(g)$ 对易，代入定义方程立刻得到

$$\omega'(g, h, k) = \omega(g, h, k)\,\frac{\lambda(g, h)\,\lambda(gh, k)}{\lambda(h, k)\,\lambda(g, hk)} = \omega(g, h, k)\,(\delta\lambda)(g, h, k)^{-1},$$

恰好相差一个 3-上边缘 $\delta(\lambda^{-1})$，因此上同调类 $[\omega] \in H^3(G, U(1))$ 严格不变。

**2. 截断方式的重选 $P'_I(g) = V_L(g) V_R(g) P_I(g)$。** 同一对称性 $S(g)$ 的任意两种有效截断仅在端点附近相差一对局域幺正算符 $V_L(g), V_R(g)$。直接展开 $P'_I(g) P'_I(h) = V_L(g)({}^g V_L(h))\Omega_L(g, h) V_L(gh)^{-1} \cdot [\cdots]_R \cdot P'_I(gh)$，可读出新缺陷算符（允许差一相位）

$$\Omega'_L(g, h) = V_L(g)\,({}^g V_L(h))\,\Omega_L(g, h)\,V_L(gh)^{-1}.$$

计算左边乘积 $\Omega'_L(g, h)\Omega'_L(gh, k)$，中间的 $V_L(gh)^{-1} V_L(gh)$ 消去后，再用推过公式把 $\Omega_L(g, h)$ 移过 ${}^{gh} V_L(k)$：

$$\begin{aligned}
\Omega'_L(g, h)\Omega'_L(gh, k) &= V_L(g)\,({}^g V_L(h))\,\bigl({}^g({}^h V_L(k))\bigr)\,\Omega_L(g, h)\,\Omega_L(gh, k)\,V_L(ghk)^{-1} \\
&= \omega(g, h, k)\, V_L(g)\,({}^g V_L(h))\,\bigl({}^g({}^h V_L(k))\bigr)\,({}^g \Omega_L(h, k))\,\Omega_L(g, hk)\,V_L(ghk)^{-1}.
\end{aligned}$$

而计算右边 $\bigl(P'_I(g)\Omega'_L(h, k)P'_I(g)^{-1}\bigr)\Omega'_L(g, hk)$ 时，展开 $P'_I(g)\Omega'_L(h, k)P'_I(g)^{-1} = V_L(g)({}^g\Omega'_L(h, k))V_L(g)^{-1}$，尾部因子 $({}^g V_L(hk))^{-1} V_L(g)^{-1}$ 与 $\Omega'_L(g, hk)$ 头部的 $V_L(g)({}^g V_L(hk))$ 精确对消，剩下与上面**完全相同的算符**！故 $\omega'(g, h, k) = \omega(g, h, k)$（连上边缘都不变）。

**3. 任意 FDQC 共轭与并入平庸辅助系统。** 设 $S'(g) = W S(g) W^{-1}$，其中 $W$ 是任意 FDQC（或 QCA）。取 $P'_I(g) = W P_I(g) W^{-1}$ 作为 $S'(g)$ 的有效截断，则 $\Omega'_L(g, h) = W \Omega_L(g, h) W^{-1}$ 仍局域在左端点附近；将定义方程整体用 $W(\cdot)W^{-1}$ 共轭，纯相位 $\omega(g, h, k)$ 丝毫不变。同理，张量并入任何携带逐点表示的辅助自旋链只贡献 $\Omega_{L,\mathrm{anc}} = I$，同样不改变 $[\omega]$。

综上，**Else–Nayak 指标 $[\omega] \in H^3(G, U(1))$ 是一维局域对称性在稳定 FDQC 共轭等价下的严格拓扑不变量！** 特别地，逐点对称性取 $P_I(g) = \bigotimes_{x \in I} u_x(g)$ 时 $\Omega_L(g, h) = I$，故 $[\omega] = 0$。

### 4.4 显式手算：一维 Levin–Gu $\mathbb{Z}_2$ 反常对称性的 $\omega(1, 1, 1) = -1$

现在把整套机器开动起来，亲手对第 3.3 节导出的一维反常 $\mathbb{Z}_2$ 对称性

$$S(0) = I, \qquad S(1) = \left(\prod_i X_i\right)\left(\prod_i i^{(1 - Z_i Z_{i+1})/2}\right)$$

做 Else–Nayak 截断计算！

**第一步：写出有限区间 $I = [L, R]$（$R - L \ge 4$）上的截断算符。** 保留全部 $j \in [L, R]$ 上的 $X_j$ 与全部落在区间内部的键 $(j, j+1)$（$L \le j \le R - 1$）：

$$P_I(0) = I, \qquad P_I(1) = \left(\prod_{j=L}^{R} X_j\right) \left(\prod_{j=L}^{R-1} i^{(1 - Z_j Z_{j+1})/2}\right).$$

验证它是合法截断：任何支撑在 $[L+1, R-1]$ 内部的算符碰到的全部 $X_j$ 与全部相邻键相门都被完整保留；而任何支撑在 $[L, R]$ 外部的算符均与 $P_I(1)$ 对易。同时，每条键 $(j, j+1)$ 的两个端点都在 $[L, R]$ 内，故 $\prod_{j=L}^R X_j$ 依然与 $\prod_{j=L}^{R-1} i^{(1 - Z_j Z_{j+1})/2}$ 严格对易。

**第二步：计算 $P_I(1)^2$ 并读出端点缺陷算符。** 利用对易性与键恒等式 $i^{1 - Z_j Z_{j+1}} = Z_j Z_{j+1}$：

$$P_I(1)^2 = \left(\prod_{j=L}^{R} X_j\right)^2 \left(\prod_{j=L}^{R-1} i^{1 - Z_j Z_{j+1}}\right) = \prod_{j=L}^{R-1} (Z_j Z_{j+1}) = Z_L \left(\prod_{j=L+1}^{R-1} Z_j^2\right) Z_R = Z_L Z_R.$$

所有内部 $Z_j$ 平方抵消，唯独在左右两端露出了裸露的 $Z_L$ 与 $Z_R$！对比 $P_I(g) P_I(h) = \Omega_L(g, h)\Omega_R(g, h) P_I(gh)$，立刻读出

$$\Omega_L(0, 0) = \Omega_L(0, 1) = \Omega_L(1, 0) = I, \qquad \Omega_L(1, 1) = Z_L, \qquad \Omega_R(1, 1) = Z_R.$$

**第三步：计算左端共轭并求 $\omega(1, 1, 1)$。** 计算 $P_I(1)$ 对 $\Omega_L(1, 1) = Z_L$ 的共轭作用：$Z_L$ 与全部对角键相门对易，也与所有 $j \gt L$ 的 $X_j$ 对易，只与 $X_L$ 反对易：

$${}^1 \Omega_L(1, 1) = P_I(1)\, Z_L\, P_I(1)^{-1} = X_L Z_L X_L = - Z_L.$$

把 $(g, h, k) = (1, 1, 1)$ 代入 Else–Nayak 定义方程 $\Omega_L(1, 1)\Omega_L(0, 1) = \omega(1, 1, 1)({}^1\Omega_L(1, 1))\Omega_L(1, 0)$：

$$Z_L \cdot I = \omega(1, 1, 1)\, (-Z_L) \cdot I \implies \omega(1, 1, 1) = -1!$$

对其余 7 个三元组（至少有一个分量为 $0$），同样直接验算得 $\omega(g, h, k) = +1$。为彻底排除“$\omega(1, 1, 1) = -1$ 能否被某个非正规化的 3-上边缘 $\delta\lambda$ 消掉”的疑虑，检查任意 $\lambda: \mathbb{Z}_2^2 \to U(1)$ 的 3-上边缘：

$$(\delta\lambda)(1, 1, 1) = \frac{\lambda(1, 1)\,\lambda(1, 0)}{\lambda(1, 1)\,\lambda(0, 1)} = \frac{\lambda(1, 0)}{\lambda(0, 1)}, \qquad (\delta\lambda)(1, 0, 1) = \frac{\lambda(0, 1)\,\lambda(1, 1)}{\lambda(1, 0)\,\lambda(1, 1)} = \frac{\lambda(0, 1)}{\lambda(1, 0)}.$$

二者乘积恒等于 $1$！因此组合 $I_{\mathbb{Z}_2}[\omega] \equiv \omega(1, 1, 1)\,\omega(1, 0, 1)$ 在**一切** 3-上边缘变换下严格不变（由 $\delta\omega = 1$ 还可证 $I_{\mathbb{Z}_2}[\omega]^2 = 1$）。对 $S_{\mathrm{LG}}$ 而言，$I_{\mathbb{Z}_2}[\omega] = (-1)(+1) = -1$，铁证如山地宣告它携带了 $H^3(\mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$ 的非平庸类，绝不可能由任何一维 FDQC 变为逐点对称性！

---

## 5. 格点 't Hooft 反常的三重面孔与二维 QCA 边界障碍

### 5.1 格点 't Hooft 反常的三重等价视角

在连续量子场论中（参见[反常章](../../qft-sm/docs/stage-06-standard-model/05-anomalies-ckm-neutrinos-bsm.md)与[手征对称性破缺章](../../qft-sm/docs/stage-06-standard-model/03s-chiral-symmetry-breaking-confinement-hadrons.md)），'t Hooft 反常被定义为“把整体对称性耦合到背景规范场后无法保持规范不变性”的障碍，它在重整化群流下严格守恒，从而禁止系统在红外流向平庸有能隙对称真空。回到紫外严格定义的格点多体系统，Else–Nayak 指标 $[\omega] \in H^3(G, U(1))$ 恰把 't Hooft 反常刻画为**三张彼此贯通的面孔**：

**第一张面孔：非逐点化障碍（obstruction to onsiteability）。** 任何逐点对称性都满足 $[\omega] = 0$，且 $[\omega]$ 在 FDQC 共轭下不变。因此只要 $[\omega] \neq 0$，就不存在任何 FDQC $W$ 能把 $S(g)$ 化为逐点形式 $S_{\mathrm{onsite}}(g)$。对称性的“非局域缠结”是内禀的，无法通过局域基变换拆开。

**第二张面孔：无对称短程纠缠基态（格点 't Hooft 反常匹配 / 广义 LSM 定理）。** 下面我们用短短五步给出严格反证：**如果存在一个 $G$-对称的 SRE 态 $\lvert\Psi\rangle$，则必有 $[\omega] = 0 \in H^3(G, U(1))$。**

**1.** 因为 $\lvert\Psi\rangle$ 是 SRE 态，存在某个（不必对称的）FDQC $W$ 将其解缠为直积态 $W\lvert\Psi\rangle = \lvert\Phi_0\rangle = \bigotimes_i \lvert 0_i\rangle$。

**2.** 变换后的对称性 $S'(g) = W S(g) W^{-1}$ 与 $S(g)$ 共享相同的 Else–Nayak 类 $[\omega]$，且令直积态 $\lvert\Phi_0\rangle$ 成为其本征态：$S'(g)\lvert\Phi_0\rangle = \alpha(g)\lvert\Phi_0\rangle$。

**3.** 取 $S'(g)$ 在大区间 $I = [L, R]$ 上的截断 $P_I(g)$。在 $I$ 内部远离端点处与 $I$ 外部远离端点处，$P_I(g)\lvert\Phi_0\rangle$ 的局域约化密度矩阵都与 $\lvert\Phi_0\rangle$ 相同（纯态 $\lvert 0_i\rangle\langle 0_i\rvert$）；且 $P_I(g)$ 因果半径 $\xi \ll \lvert I\rvert$，不能在远隔的 $B_L$ 与 $B_R$ 间制造纠缠。因此 $P_I(g)\lvert\Phi_0\rangle = \lvert\psi_L(g)\rangle \otimes \lvert\Phi_{0,\mathrm{rest}}\rangle \otimes \lvert\psi_R(g)\rangle$。选取支撑在 $B_L, B_R$ 上的局域幺正算符 $V_L(g), V_R(g)$ 分别把 $\lvert\psi_L(g)\rangle, \lvert\psi_R(g)\rangle$ 映回直积态限制 $\lvert\phi_L\rangle, \lvert\phi_R\rangle$，则修正截断 $\widetilde{P}_I(g) = V_L(g) V_R(g) P_I(g)$ 仍给出同一个 $[\omega]$，并且严格满足 $\widetilde{P}_I(g)\lvert\Phi_0\rangle = \lvert\Phi_0\rangle$。

**4.** 将 $\widetilde{P}_I(g)\widetilde{P}_I(h) = \widetilde{\Omega}_L(g, h)\widetilde{\Omega}_R(g, h)\widetilde{P}_I(gh)$ 作用在 $\lvert\Phi_0\rangle$ 上，得 $\widetilde{\Omega}_L(g, h)\widetilde{\Omega}_R(g, h)\lvert\Phi_0\rangle = \lvert\Phi_0\rangle$。由于 $\lvert\Phi_0\rangle$ 在左端与右端之间是直积态，必存在相位 $c(g, h) \in U(1)$ 使 $\widetilde{\Omega}_L(g, h)\lvert\Phi_0\rangle = c(g, h)\lvert\Phi_0\rangle$。吸收该相位令 $\widehat{\Omega}_L(g, h) = c(g, h)^{-1}\widetilde{\Omega}_L(g, h)$（仅改 3-上边缘），即有 $\widehat{\Omega}_L(g, h)\lvert\Phi_0\rangle = \lvert\Phi_0\rangle$。

**5.** 把 Else–Nayak 定义方程 $\widehat{\Omega}_L(g, h)\widehat{\Omega}_L(gh, k) = \widehat{\omega}(g, h, k)\,\widetilde{P}_I(g)\widehat{\Omega}_L(h, k)\widetilde{P}_I(g)^{-1}\widehat{\Omega}_L(g, hk)$ 作用在 $\lvert\Phi_0\rangle$ 上：左边等于 $\lvert\Phi_0\rangle$，右边等于 $\widehat{\omega}(g, h, k)\lvert\Phi_0\rangle$，立得 $\widehat{\omega}(g, h, k) \equiv 1$，故 $[\omega] = 0$！

取逆否命题：只要 $[\omega] \neq 0$，**任何保持该反常对称性的局域哈密顿量都不可能有唯一的有能隙对称短程纠缠基态**！在一维格点自旋系统中不存在无对称性的内禀拓扑序，因此一维反常系统（例如 Levin–Gu 模型的边缘）只能落入两种命运之一：**无能隙（如共形场论）**或**自发对称性破缺（简并基态）**；到了高维还多出第三条出路——**对称富化长程拓扑序（SET）**。这正是体-边对应（bulk–boundary correspondence）的严格证明：非平庸体 SPT 迫出反常边界对称性，而反常边界对称性禁止平庸有能隙对称边缘态。

**第三张面孔：规范化障碍（obstruction to gauging）。** 要把整体对称性 $S(g)$ 提升为局域规范对称性，需要在格点间的键上引入规范场自由度，并施加局域 Gauss 定律算符 $G_x(g)$，把整体对称性拆成彼此兼容的局域变换。对于逐点对称性，$G_x(g)$ 由单点对称算符 $u_x(g)$ 与邻接键上的电通量算符拼成，天然满足 $G_x(g) G_x(h) = G_x(gh)$ 且 $[G_x(g), G_y(h)] = 0$。而对非逐点反常对称性，任何局域截断 $P_I(g)$ 在端点都吐出不可消除的缺陷算符 $\Omega_L(g, h)$，且其结合律被非平庸 3-上循环 $\omega(g, h, k)$ 扭曲，直接阻碍了局域规范约束互相对易并闭合为一致的规范群——这正是格点版本的规范反常。

### 5.2 从“找不变量”到“完备性”：Seifnashri–Shirley（2025）的一维完备性定理

回头审视前四节，我们实际上只做了分类问题中的**两半工作**：

- **模型构造（第 3 节）**：给出映射 $A = H^3(G, U(1)) \to \mathcal{M}_1 / {\sim}$（把每个上同调类映到一维局域对称性的稳定 FDQC 等价类）；
- **不变量提取（第 4 节）**：给出逆向映射 $\mathcal{M}_1 / {\sim} \to H^3(G, U(1))$（Else–Nayak 指标），并验证了复合 $A \to \mathcal{M}_1 / {\sim} \to A$ 是恒等映射（这只说明 $A \to \mathcal{M}_1 / {\sim}$ 是**单射**、$\mathcal{M}_1 / {\sim} \to A$ 是**满射**）。

数学上，这还不足以断言 $\mathcal{M}_1 / {\sim} \cong H^3(G, U(1))$！核心悬案是**不变量的完备性（单射性）**：如果某个一维局域对称性 $\{S(g)\}$ 的 Else–Nayak 指标平庸（$[\omega] = 0$），是否**一定**存在某个一维 FDQC（加上可能的平庸辅助自由度）把它共轭变回逐点对称性？换言之，会不会隐藏着某种 $[\omega] = 0$ 却依然无法逐点化的“怪异反常”？

直到 2025 年，Seifnashri 与 Shirley（arXiv:2503.09717）才彻底解决了这一维问题，证明了**一维完备性定理**：对任意有限群 $G$ 在一维自旋链上由 FDQC（更一般地，GNVW 指标为零的局域对称性）实现的对称表示，

$$[\omega] = 0 \in H^3(G, U(1)) \iff \{S(g)\}\text{ 可经由稳定一维 FDQC 共轭化为逐点对称性}.$$

他们的核心思路，是利用 $[\omega] = 0$ 保证截断算符的端点缺陷 $\Omega_L(g, h)$ 可经局域修饰满足严格 1-上循环条件，从而把无限链分割为足够长的“超级格点”块，在每个块上显式构造一个局域等距/解缠电路，把纠缠在块边界处的非逐点对称性一步步重组成逐块（即逐点）的线性表示。至此，在一维中，格点 't Hooft 反常的三重面孔（不可逐点化、无对称 SRE 态、不可规范化）以及 Else–Nayak 指标 $[\omega] \in H^3(G, U(1))$ 全部精确闭合。

### 5.3 二维的新障碍：Shirley–Zhang–Ji–Levin（2025）的圆盘边界 GNVW 指标 $H^2(G, Q_1)$

人们曾自然期待：到了二维空间，是不是只要把 Else–Nayak 方案照搬一遍，得到传统 4-上循环指标 $H^4(G, U(1))$ 就万事大吉了？2025 年 Shirley、Zhang、Ji 与 Levin（arXiv:2507.21267）给出了一个震撼性的否定回答：**二维空间里冒出了一个纯粹源于 QCA 拓扑的全新障碍，落在 $H^2(G, Q_1)$ 中！**

让我们顺着 Else–Nayak 的截断逻辑，把维数从 $d = 1$ 抬升到 $d = 2$，亲眼看看新障碍从何而来。

设二维自旋晶格上有一组由二维 FDQC（或可截断的二维局域性保持幺正算符）实现的有限群对称性 $\{S(g)\}_{g \in G}$，满足 $S(g) S(h) = S(gh)$ 与 $S(1) = I$，传播半径有界于 $\xi$。取一个半径 $R \gg \xi$ 的大圆盘 $D \subset \mathbb{R}^2$，将 $S(g)$ 截断到圆盘 $D$ 上得到对称补丁算符 $P_D(g)$：

- 对深藏在圆盘 $D$ 内部的局域算符 $O$，$P_D(g) O P_D(g)^{-1} = S(g) O S(g)^{-1}$；
- 对远离圆盘 $D$ 外部的局域算符 $O$，$P_D(g) O P_D(g)^{-1} = O$。

现在考察乘法缺陷算符

$$V_{\partial D}(g, h) \equiv P_D(g)\, P_D(h)\, P_D(gh)^{-1}.$$

和一维完全一样，$V_{\partial D}(g, h)$ 在圆盘深内部和圆盘远外部的共轭作用均为恒等，因而它必然**完全支撑在圆盘边界 $\partial D \cong S^1$ 的 $O(\xi)$-加厚环状带中**。

但是，与一维情形出现了一个**质的飞跃**：一维区间 $I$ 的边界 $\partial I = \{L, R\}$ 是 $0$ 维的两个孤立点，上面支撑的幺正算符只有有限维矩阵（没有非平庸拓扑指数，拆开时只有 $U(1)$ 相位歧义）；而二维圆盘 $D$ 的边界 $\partial D \cong S^1$ 是**一维闭环**！支撑在加厚环带 $\partial D$ 上的局域性保持幺正算符 $V_{\partial D}(g, h)$ 本身是一个**一维 QCA**！

回顾[第 14 章](14-fdqc-qca-gnvw-index.md)，一维 QCA 并非都是 FDQC——它们按净量子信息流由 **GNVW 指标群** $Q_1 \equiv \mathrm{QCA}_1 / \mathrm{FDQC}_1 \cong \mathbb{Q}_{\gt 0}^\times$（取对数后写成自由阿贝尔加法群 $\bigoplus_{p\text{ 素数}} \mathbb{Z}\log p$）分类。记加法形式的 GNVW 指标同态为 $\operatorname{ind}: \mathrm{QCA}_1(\partial D) \to Q_1$（满足 $\operatorname{ind}(U_1 U_2) = \operatorname{ind}(U_1) + \operatorname{ind}(U_2)$，且 $\operatorname{ind}(U) = 0$ 当且仅当 $U$ 稳定等价于一维 FDQC）。对每对群元 $(g, h) \in G \times G$，定义边界 QCA 的 GNVW 指标：

$$\nu(g, h) \equiv \operatorname{ind}\bigl(V_{\partial D}(g, h)\bigr) = \operatorname{ind}\bigl(P_D(g)\, P_D(h)\, P_D(gh)^{-1}\bigr) \in Q_1.$$

我们来严格证明：**$\nu$ 是一个 $Q_1$ 系数的 2-上循环，且其上同调类 $[\nu] \in H^2(G, Q_1)$ 是二维 FDQC 对称性的严格不变量！**

**第一步：结合律导出 2-上循环条件。** 对三重积 $P_D(g) P_D(h) P_D(k)$ 分别做左结合与右结合：

$$\bigl(P_D(g) P_D(h)\bigr) P_D(k) = V_{\partial D}(g, h)\, V_{\partial D}(gh, k)\, P_D(ghk),$$

$$P_D(g)\bigl(P_D(h) P_D(k)\bigr) = \bigl(P_D(g)\, V_{\partial D}(h, k)\, P_D(g)^{-1}\bigr)\, V_{\partial D}(g, hk)\, P_D(ghk).$$

右端约去 $P_D(ghk)$，得到边界环带上的精确一维 QCA 恒等式：

$$V_{\partial D}(g, h)\, V_{\partial D}(gh, k) = \bigl(P_D(g)\, V_{\partial D}(h, k)\, P_D(g)^{-1}\bigr)\, V_{\partial D}(g, hk).$$

关键的一步来了：如何计算 $\operatorname{ind}\bigl(P_D(g)\, V_{\partial D}(h, k)\, P_D(g)^{-1}\bigr)$？由于 $V_{\partial D}(h, k)$ 仅支撑在 $\partial D$ 附近宽度 $O(\xi)$ 的窄环带内，而 $P_D(g)$ 是半径有界于 $\xi$ 的二维 FDQC，计算共轭 $P_D(g)\, V_{\partial D}(h, k)\, P_D(g)^{-1}$ 时，所有距离 $\partial D$ 超过 $O(\xi)$ 的圆盘深内部局域门全部对易消去！保留下来的门只位于略宽的环带内，恰好构成一个**一维 FDQC** $P_{\mathrm{strip}}(g)$，满足

$$P_D(g)\, V_{\partial D}(h, k)\, P_D(g)^{-1} = P_{\mathrm{strip}}(g)\, V_{\partial D}(h, k)\, P_{\mathrm{strip}}(g)^{-1}.$$

因为 $P_{\mathrm{strip}}(g)$ 是一维 FDQC，其 GNVW 指标为零，由 $\operatorname{ind}$ 到阿贝尔群 $Q_1$ 的同态性立得

$$\operatorname{ind}\bigl(P_D(g)\, V_{\partial D}(h, k)\, P_D(g)^{-1}\bigr) = \operatorname{ind}\bigl(V_{\partial D}(h, k)\bigr) = \nu(h, k).$$

对上述 QCA 恒等式两边取 $\operatorname{ind}$，立刻获得加法形式的 **2-上循环条件**（$G$ 平凡作用在 $Q_1$ 上）：

$$\nu(g, h) + \nu(gh, k) = \nu(h, k) + \nu(g, hk),$$

即 $(\delta\nu)(g, h, k) = \nu(h, k) - \nu(gh, k) + \nu(g, hk) - \nu(g, h) = 0$，故 $\nu \in Z^2(G, Q_1)$！

**第二步：截断重选仅差 2-上边缘。** 设 $P'_D(g)$ 是同一对称性 $S(g)$ 在圆盘 $D$ 上的另一种合法截断。那么偏差 $U_{\partial D}(g) \equiv P'_D(g) P_D(g)^{-1}$ 同样是支撑在 $\partial D$ 环带内的一维 QCA，记其指标为 $\mu(g) \equiv \operatorname{ind}\bigl(U_{\partial D}(g)\bigr) \in Q_1$。计算新缺陷：

$$V'_{\partial D}(g, h) = P'_D(g) P'_D(h) P'_D(gh)^{-1} = U_{\partial D}(g)\, \bigl(P_D(g)\, U_{\partial D}(h)\, P_D(g)^{-1}\bigr)\, V_{\partial D}(g, h)\, U_{\partial D}(gh)^{-1}.$$

再次利用环带局域化消去 $P_D(g)$ 共轭对 GNVW 指标的影响，两边取 $\operatorname{ind}$ 得

$$\nu'(g, h) = \nu(g, h) + \mu(g) + \mu(h) - \mu(gh) = \nu(g, h) + (\delta\mu)(g, h).$$

故不同的截断选择仅改变一个 2-上边缘 $\delta\mu \in B^2(G, Q_1)$！同理，若用任意二维 FDQC $W$ 共轭对称性 $S'(g) = W S(g) W^{-1}$，取 $P'_D(g) = W P_D(g) W^{-1}$ 同样把 $V_{\partial D}(g, h)$ 共轭成 $W_{\mathrm{strip}} V_{\partial D}(g, h) W_{\mathrm{strip}}^{-1}$，保持 $\nu(g, h)$ 丝毫不变。因此

$$[\nu] \in H^2(G, Q_1)$$

是二维有限对称性在稳定 FDQC 共轭下的严格拓扑不变量！对于任何逐点对称性，$P_D(g) = \bigotimes_{x \in D} u_x(g)$ 给 $V_{\partial D}(g, h) = I$，必有 $[\nu] = 0$。

**令人震撼的物理后果：二维中“不可逐点化”与“传统 't Hooft 反常”分道扬镳！**

拿最简单的有限群 $G = \mathbb{Z}_2$ 来检验。一方面，在二维空间（$2+1$ 维时空）中，传统群上同调 't Hooft 反常群完全消失：

$$H^4(\mathbb{Z}_2, U(1)) = 0.$$

另一方面，由短正合列 $0 \to \mathbb{Z} \to \mathbb{R} \to U(1) \to 0$ 诱导的 Bockstein 同构 $H^2(G, \mathbb{Z}) \cong H^1(G, U(1))$（见[群上同调章](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)），对 $Q_1 \cong \bigoplus_{p\text{ 素数}} \mathbb{Z}\log p$ 立即算出

$$H^2(\mathbb{Z}_2, Q_1) \cong \bigoplus_{p\text{ 素数}} \mathbb{Z}_2 \neq 0!$$

具体地，如果某个二维 $\mathbb{Z}_2$ 对称性的圆盘截断满足 $P_D(1)^2 = V_{\partial D}(1, 1)$ 恰好是沿边界圆环 $\partial D$ 平移一个量子比特的一维平移 QCA，其指标为 $\nu(1, 1) = \log 2$（而 $\nu(0,0)=\nu(0,1)=\nu(1,0)=0$），则任何 2-上边缘都满足 $(\delta\mu)(1, 1) = 2\mu(1) \in 2 Q_1$，绝不可能等于 $\log 2$（因为 $Q_1$ 中不存在 $\frac{1}{2}\log 2$，即不存在“平移半个量子比特”的一维 QCA）。所以 $[\nu] \neq 0$！

更深刻的是：一维平移 QCA $V_{\partial D}(1, 1)$ **完全可以保持一个均匀直积态 $\lvert 0\dots 0\rangle$ 不变**！Shirley–Zhang–Ji–Levin（2025）显式构造出携带非平庸 $[\nu] \in H^2(\mathbb{Z}_2, Q_1)$ 的二维 $\mathbb{Z}_2$ FDQC 对称性，它**居然允许存在唯一的有能隙 $G$-对称直积基态**（也就是说它不触发传统的 't Hooft 反常匹配禁止定理），**却依然不可能通过任何二维 FDQC 化为逐点对称性，也无法按常规局域 Gauss 定律规范化**（因为边界缺陷是不可局域截断的一维平移 QCA，无法拆分成零维局域规范约束）！

最后，俯瞰整个维数下降的几何图景，一切豁然开朗：

| 空间维数 $d$ | 截断几何降维链 | 逐层吐出的障碍上同调群 | 物理含义 |
|---|---|---|---|
| $d = 1$ | 区间 $I \to$ 端点 $\partial I$（$0$ 维） | $H^3(G, U(1))$ | 唯一的格点反常：三重面孔完全重合（Seifnashri–Shirley 2025） |
| $d = 2$ | 圆盘 $D \to$ 边界环 $\partial D$（$1$ 维） | 第一层：$H^2(G, Q_1)$ | 边界 1D QCA 障碍：可容忍对称直积态，但不可逐点化/不可常规规范化 |
| $d = 2$（若 $[\nu]=0$） | 边界环 $\partial D \to$ 弧 $A \to$ 端点 $\partial A$（$0$ 维） | 第二层：$H^4(G, U(1))$ | 仅当 $[\nu]=0$ 时 $V_{\partial D}$ 可进一步截断到弧 $A$，端点再吐出传统 't Hooft 反常 |

看清这张表，就看到了通往全维分类定理的大门：当 $[\nu] = 0 \in H^2(G, Q_1)$ 时，我们才能通过修改边界截断把 $V_{\partial D}(g, h)$ 全部变成一维 FDQC，进而把它**再次截断**到边界圆环上的一段一维弧 $A \subset \partial D$ 上，此时弧的端点 $\partial A$ 又是 $0$ 维点，其四重结合律才进一步吐出传统的 4-上循环 $[\omega_4] \in H^4(G, U(1))$！这正是一个**滤过（filtration）**结构（参见[群上同调与谱序列章](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)）：在任意空间维数 $d$ 中，有限格点对称性模 FDQC 的完整分类不是单一的上同调群，而是逐层由低维 QCA 群 $Q_k$ 与 $U(1)$ 组装而成的层次结构——这正是[第 16 章](16-generalized-symmetries-statistics-classification.md)与[规范-时间对偶论文导读](../../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)即将彻底展开的主战场。

---

## 小结

- **对称 FDQC 与一维 SPT**：SPT 相是逐点对称性下短程纠缠态在**逐门对称 FDQC** 等价下的分类；一维 $\mathbb{Z}_2 \times \mathbb{Z}_2$ 簇态 $H = -\sum Z_{i-1} X_i Z_{i+1}$ 由整体对称但非逐门对称的 $U_{CZ}$ 构造，开链上迫出 4 重简并边缘零模，实现 $H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$ 的非平庸射影表示。
- **高维 CGLW 构造与非逐点边界对称性**：齐次 $(d+1)$-上循环 $\nu \in Z^{d+1}(G, U(1))$ 构造的对角电路 $U_\nu$ 在闭流形上因 $\mathrm{d}\nu = 1$ 严格保持逐点对称性，但在带边界流形上把边界的对称性扭曲为非逐点电路 $S_{\mathrm{edge}}(g) = V_{\partial X}(g) S_{\partial X}(g)$；二维 Levin–Gu 模型诱导的一维反常 $\mathbb{Z}_2$ 对称性 $S_{\mathrm{LG}} = \bigl(\prod_i X_i\bigr)\bigl(\prod_i i^{(1-Z_i Z_{i+1})/2}\bigr)$ 对任意闭链长度精确满足 $S_{\mathrm{LG}}^2 = +I$。
- **Else–Nayak 截断指标**：一维对称补丁 $P_I(g)$ 的端点缺陷满足 $P_I(g) P_I(h) = \Omega_L(g, h)\Omega_R(g, h) P_I(gh)$，三重结合律抽离纯相位 $\omega(g, h, k)$，五边形恒等式证 $\delta\omega = 1$，给出 FDQC 不变量 $[\omega] \in H^3(G, U(1))$；对 $S_{\mathrm{LG}}$ 手算得 $P_I(1)^2 = Z_L Z_R$ 与 $\omega(1, 1, 1) = -1$。
- **反常的三重面孔与二维新障碍**：在一维中，不可逐点化、无对称 SRE 基态（格点反常匹配）与不可规范化完全等价于 $[\omega] \neq 0$（Seifnashri–Shirley 2025 完备性）；在二维中，圆盘截断的边界缺陷 $V_{\partial D}(g, h)$ 是一维 QCA，其 GNVW 指标给出新障碍 $[\nu] \in H^2(G, Q_1)$（Shirley–Zhang–Ji–Levin 2025），在 $G = \mathbb{Z}_2$ 处即便 $H^4(\mathbb{Z}_2, U(1)) = 0$ 且存在对称直积态，对称性仍不可逐点化。

---

## 自检问题

**1.** 考虑有限开链 $[1, 2N]$（$N \ge 2$）上的一维簇态哈密顿量 $H_{\mathrm{open}} = -\sum_{i=2}^{2N-1} Z_{i-1} X_i Z_{i+1}$。请显式构造左右两端的独立边缘零模算符，验证它们满足泡利代数且与全部体稳定子对易，并推导整体对称性 $S_e = \prod_{k=1}^N X_{2k}$ 与 $S_o = \prod_{k=0}^{N-1} X_{2k+1}$ 在基态子空间上的有效边缘作用，进而证明左边缘实现了 $H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$ 的非平庸射影表示。

<details markdown="1">
<summary>点击显示答案</summary>

**1. 边缘零模算符的构造与验证**：在左端与右端分别定义

$$\tilde{X}_L = X_1 Z_2, \quad \tilde{Y}_L = Y_1 Z_2, \quad \tilde{Z}_L = Z_1; \qquad \tilde{X}_R = Z_{2N-1} X_{2N}, \quad \tilde{Y}_R = Z_{2N-1} Y_{2N}, \quad \tilde{Z}_R = Z_{2N}.$$

直接检验泡利代数：$\tilde{X}_L^2 = \tilde{Y}_L^2 = \tilde{Z}_L^2 = I$，$\tilde{X}_L \tilde{Y}_L = (X_1 Z_2)(Y_1 Z_2) = X_1 Y_1 Z_2^2 = i Z_1 = i \tilde{Z}_L$，且 $\tilde{X}_L \tilde{Z}_L = -\tilde{Z}_L \tilde{X}_L$；右端同理，且当 $2N \ge 4$ 时左右算符支撑不相交故互相对易。检验与体稳定子 $K_i = Z_{i-1} X_i Z_{i+1}$（$2 \le i \le 2N-1$）的对易性：

- $\tilde{Z}_L = Z_1$ 仅与 $K_2 = Z_1 X_2 Z_3$ 重叠于 $Z_1$，显然对易；
- $\tilde{X}_L = X_1 Z_2$ 与 $K_2 = Z_1 X_2 Z_3$ 在格点 $1$（$X_1$ 与 $Z_1$）和格点 $2$（$Z_2$ 与 $X_2$）处共有两次反对易，负号相消故对易；与 $K_3 = Z_2 X_3 Z_4$ 仅重叠于 $Z_2$，对易；与 $i \ge 4$ 的 $K_i$ 不相交；
- $\tilde{Y}_L = -i \tilde{Z}_L \tilde{X}_L$ 随之对易；右端由左右对称性同理成立。

由于 $2N$ 个量子比特受 $2N-2$ 个独立对易稳定子约束，基态子空间为 $2^2 = 4$ 维，恰好被上述两套边缘泡利代数张成。

**2. 对称性在基态子空间上的分解**：分别将全部偶数指标与奇数指标的体稳定子连乘，利用内部 $Z_j^2 = I$ 消去中间的 $Z$ 算符：

$$\prod_{k=1}^{N-1} K_{2k} = Z_1 \left(\prod_{k=1}^{N-1} X_{2k}\right) Z_{2N-1}, \qquad \prod_{k=1}^{N-1} K_{2k+1} = Z_2 \left(\prod_{k=1}^{N-1} X_{2k+1}\right) Z_{2N}.$$

在第一式两侧同乘 $Z_1 Z_{2N-1} X_{2N}$（注意 $Z_1, Z_{2N-1}$ 与所有偶格点上的 $X_{2k}$ 对易），第二式两侧同乘 $X_1 Z_2 Z_{2N}$（注意 $X_1, Z_2, Z_{2N}$ 与所有 $k \ge 1$ 的 $X_{2k+1}$ 对易），得到精确算符恒等式：

$$S_e = Z_1 \left(\prod_{k=1}^{N-1} K_{2k}\right) (Z_{2N-1} X_{2N}), \qquad S_o = (X_1 Z_2) \left(\prod_{k=1}^{N-1} K_{2k+1}\right) Z_{2N}.$$

限制到基态子空间（所有体稳定子 $K_i = +1$）即得

$$S_e\big|_{\mathrm{GS}} = \tilde{Z}_L \otimes \tilde{X}_R, \qquad S_o\big|_{\mathrm{GS}} = \tilde{X}_L \otimes \tilde{Z}_R.$$

**3. 射影表示与非平庸上同调类**：在左边缘取 $U_L(a, b) = \tilde{Z}_L^a \tilde{X}_L^b$（$a, b \in \{0, 1\}$）。直接乘法得

$$U_L(a_1, b_1) U_L(a_2, b_2) = (-1)^{b_1 a_2} U_L(a_1 \oplus a_2, b_1 \oplus b_2),$$

故因子组 $\omega\bigl((a_1, b_1), (a_2, b_2)\bigr) = (-1)^{b_1 a_2}$。其规范不变交换子比值为

$$\frac{\omega\bigl((1,0),(0,1)\bigr)}{\omega\bigl((0,1),(1,0)\bigr)} = \frac{+1}{-1} = -1.$$

因为对任意 2-上边缘 $\delta\alpha(g, h) = \alpha(g)\alpha(h)/\alpha(gh)$ 与阿贝尔群元 $g, h$ 恒有 $\delta\alpha(g, h)/\delta\alpha(h, g) = +1$，该比值 $-1$ 严格证明 $[\omega]$ 是 $H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$ 的非平庸元。

</details>

**2.** 设 $X$ 是带分支结构的二维定向三角剖分流形，$\nu \in Z^3(G, U(1))$ 是齐次 3-上循环，CGLW 解缠电路定义为 $U_\nu = \sum_{\{g_i\}} \bigl(\prod_{\Delta = [i_0 i_1 i_2]} \nu(1, g_{i_0}, g_{i_1}, g_{i_2})^{s(\Delta)}\bigr) \lvert \{g_i\}\rangle\langle \{g_i\}\rvert$。请严格证明：（a）当 $X$ 是闭曲面（$\partial X = \emptyset$）时，$\lvert\Psi_\nu\rangle = U_\nu \lvert\Psi_0\rangle$ 严格满足 $S(g)\lvert\Psi_\nu\rangle = \lvert\Psi_\nu\rangle$；（b）当 $X$ 带有一维边界 $\partial X$ 时，$U_\nu^{-1} S(g) U_\nu$ 在边界上诱导额外的对角局域相位电路，并写出它的精确表达式。

<details markdown="1">
<summary>点击显示答案</summary>

**1. 计算单三角形的相位比值**：由逐点左乘 $S(g)\lvert\{g_i\}\rangle = \lvert\{g g_i\}\rangle$，将 $S(g) U_\nu S(g)^{-1}$ 作用在任意计算基态 $\lvert\{g'_i\}\rangle$ 上，并利用齐次性 $\nu(1, g^{-1} g'_{i_0}, g^{-1} g'_{i_1}, g^{-1} g'_{i_2}) = \nu(g, g'_{i_0}, g'_{i_1}, g'_{i_2})$，得

$$U_\nu^{-1} S(g) U_\nu S(g)^{-1} \lvert\{g'_i\}\rangle = \left[\prod_{\Delta = [i_0 i_1 i_2] \in X} \left(\frac{\nu(g, g'_{i_0}, g'_{i_1}, g'_{i_2})}{\nu(1, g'_{i_0}, g'_{i_1}, g'_{i_2})}\right)^{s(\Delta)}\right] \lvert\{g'_i\}\rangle.$$

对单个三角形 $\Delta = [i_0, i_1, i_2]$，展开 3-上循环条件 $(\mathrm{d}\nu)(1, g, g'_{i_0}, g'_{i_1}, g'_{i_2}) = 1$：

$$\nu(g, g'_{i_0}, g'_{i_1}, g'_{i_2})\, \nu(1, g'_{i_0}, g'_{i_1}, g'_{i_2})^{-1}\, \nu(1, g, g'_{i_1}, g'_{i_2})\, \nu(1, g, g'_{i_0}, g'_{i_2})^{-1}\, \nu(1, g, g'_{i_0}, g'_{i_1}) = 1.$$

移项写成该三角形三条边界边 $\partial[i_0, i_1, i_2] = [i_1, i_2] - [i_0, i_2] + [i_0, i_1]$ 上的相位乘积：

$$\frac{\nu(g, g'_{i_0}, g'_{i_1}, g'_{i_2})}{\nu(1, g'_{i_0}, g'_{i_1}, g'_{i_2})} = \nu(1, g, g'_{i_1}, g'_{i_2})^{-1}\, \nu(1, g, g'_{i_0}, g'_{i_2})^{+1}\, \nu(1, g, g'_{i_0}, g'_{i_1})^{-1} = \prod_{\sigma = [j_0 j_1] \in \partial\Delta} \nu(1, g, g'_{j_0}, g'_{j_1})^{-s_\Delta(\sigma)}.$$

**2. 全流形连乘与内部边抵消**：对所有三角形 $\Delta \in X$ 带定向指数 $s(\Delta)$ 连乘。每一条**内部边** $\sigma = [j_0, j_1]$ 恰好属于两个相邻三角形 $\Delta_+, \Delta_-$，且由于 $X$ 定向一致，它们诱导在共享边 $\sigma$ 上的定向符号满足 $s(\Delta_+) s_{\Delta_+}(\sigma) + s(\Delta_-) s_{\Delta_-}(\sigma) = 0$，因此全部内部边的相位因子精确相消，只余边界边 $\sigma \in \partial X$：

$$U_\nu^{-1} S(g) U_\nu S(g)^{-1} \lvert\{g'_i\}\rangle = \left(\prod_{\sigma = [j_0 j_1] \in \partial X} \nu(1, g, g'_{j_0}, g'_{j_1})^{-s(\sigma)}\right) \lvert\{g'_i\}\rangle.$$

**3. 结论（a）与（b）**：当 $\partial X = \emptyset$ 时，右端为空积 $= 1$，故 $U_\nu^{-1} S(g) U_\nu = S(g)$，即 $S(g) U_\nu = U_\nu S(g)$；结合平庸直积态的对称性 $S(g)\lvert\Psi_0\rangle = \lvert\Psi_0\rangle$，立得 $S(g)\lvert\Psi_\nu\rangle = S(g) U_\nu \lvert\Psi_0\rangle = U_\nu S(g)\lvert\Psi_0\rangle = \lvert\Psi_\nu\rangle$。当 $\partial X \neq \emptyset$ 时，右乘 $S(g)$ 得到 $U_\nu^{-1} S(g) U_\nu = V_{\partial X}(g)\, S(g)$，其中额外诱导的边界对角局域电路为

$$V_{\partial X}(g) = \sum_{\{g_j\}} \left(\prod_{\sigma = [j_0 j_1] \in \partial X} \nu(1, g, g_{j_0}, g_{j_1})^{-s(\sigma)}\right) \lvert\{g_j\}\rangle\langle\{g_j\}\rvert.$$

</details>

**3.** 考虑一维闭环（$N$ 个量子比特，$Z_{N+1} \equiv Z_1$）上的算符 $S = \bigl(\prod_{i=1}^N X_i\bigr)\bigl(\prod_{i=1}^N i^{(1 - Z_i Z_{i+1})/2}\bigr)$。（a）严格证明对任意环长 $N \ge 2$ 均有 $S^2 = +I$；（b）利用 Else–Nayak 区间截断法，显式计算该 $\mathbb{Z}_2$ 对称性的 3-上循环值 $\omega(1, 1, 1)$，并证明它不能被任何 3-上边缘消除。

<details markdown="1">
<summary>点击显示答案</summary>

**1. 证明 $S^2 = +I$**：记 $X_{\mathrm{all}} = \prod_{i=1}^N X_i$，$U_{\mathrm{dw}} = \prod_{i=1}^N i^{(1 - Z_i Z_{i+1})/2}$。对每条键 $(i, i+1)$，有

$$X_{\mathrm{all}} (Z_i Z_{i+1}) X_{\mathrm{all}} = (X_i Z_i X_i)(X_{i+1} Z_{i+1} X_{i+1}) = (-Z_i)(-Z_{i+1}) = Z_i Z_{i+1},$$

因而 $[X_{\mathrm{all}}, U_{\mathrm{dw}}] = 0$。其次，在 $Z_i Z_{i+1}$ 的两个本征值 $\pm 1$ 上直接检验，恒有 $i^{1 - Z_i Z_{i+1}} = (-1)^{(1 - Z_i Z_{i+1})/2} = Z_i Z_{i+1}$。故

$$S^2 = X_{\mathrm{all}}^2\, U_{\mathrm{dw}}^2 = \prod_{i=1}^{N} i^{1 - Z_i Z_{i+1}} = \prod_{i=1}^{N} (Z_i Z_{i+1}) = \prod_{i=1}^{N} Z_i^2 = +I,$$

对任意偶数或奇数环长 $N \ge 2$ 均精确成立。

**2. Else–Nayak 截断计算 $\omega(1, 1, 1)$**：在区间 $I = [L, R]$（$R - L \ge 4$）上定义截断算符

$$P_I(0) = I, \qquad P_I(1) = \left(\prod_{j=L}^{R} X_j\right) \left(\prod_{j=L}^{R-1} i^{(1 - Z_j Z_{j+1})/2}\right).$$

区间内每条键 $(j, j+1)$ 的两个端点均在 $[L, R]$ 内，故两括号依然互相对易，平方得

$$P_I(1)^2 = \left(\prod_{j=L}^{R} X_j\right)^2 \left(\prod_{j=L}^{R-1} i^{1 - Z_j Z_{j+1}}\right) = \prod_{j=L}^{R-1} (Z_j Z_{j+1}) = Z_L Z_R.$$

与 $P_I(g) P_I(h) = \Omega_L(g, h)\Omega_R(g, h) P_I(gh)$ 对照，可选取正规化缺陷算符：

$$\Omega_L(0,0) = \Omega_L(0,1) = \Omega_L(1,0) = I, \qquad \Omega_L(1,1) = Z_L, \qquad \Omega_R(1,1) = Z_R.$$

计算左端共轭作用：由于 $Z_L$ 与全部对角键相门及 $j \gt L$ 的 $X_j$ 对易，仅与 $X_L$ 反对易，故

$$P_I(1)\,\Omega_L(1, 1)\,P_I(1)^{-1} = X_L Z_L X_L = - Z_L.$$

代入 Else–Nayak 方程 $\Omega_L(g, h)\Omega_L(gh, k) = \omega(g, h, k)\bigl(P_I(g)\Omega_L(h, k)P_I(g)^{-1}\bigr)\Omega_L(g, hk)$ 于 $(1, 1, 1)$：

$$Z_L \cdot I = \omega(1, 1, 1)\, (-Z_L) \cdot I \implies \omega(1, 1, 1) = -1,$$

而当 $(g, h, k)$ 至少含一个 $0$ 时易检 $\omega(g, h, k) = +1$（特别地 $\omega(1, 0, 1) = +1$）。

**3. 证明非上边缘**：对任意 2-上链 $\lambda: \mathbb{Z}_2^2 \to U(1)$，其 3-上边缘 $(\delta\lambda)(g, h, k) = \frac{\lambda(h, k)\lambda(g, hk)}{\lambda(g, h)\lambda(gh, k)}$ 满足

$$(\delta\lambda)(1, 1, 1) \cdot (\delta\lambda)(1, 0, 1) = \frac{\lambda(1, 1)\lambda(1, 0)}{\lambda(1, 1)\lambda(0, 1)} \cdot \frac{\lambda(0, 1)\lambda(1, 1)}{\lambda(1, 0)\lambda(1, 1)} = 1.$$

因此 $\omega(1, 1, 1)\omega(1, 0, 1)$ 在任意 3-上边缘变换下严格不变；此处其值为 $(-1)(+1) = -1 \neq +1$，故 $[\omega]$ 为 $H^3(\mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$ 的非平庸类。

</details>

**4.** 在 Else–Nayak 构造中，从左端点缺陷算符的结合律定义方程 $\Omega_L(g, h)\Omega_L(gh, k) = \omega(g, h, k)\,({}^g\Omega_L(h, k))\,\Omega_L(g, hk)$ 出发，完整证明：（a）先导出引理 $\Omega_L(g, h)({}^{gh} O_L) = \bigl({}^g({}^h O_L)\bigr)\Omega_L(g, h)$，再通过四重结合律（Mac Lane 五边形恒等式）证明 $\delta\omega(g, h, k, l) = 1$；（b）证明相位重定义 $\Omega'_L(g, h) = \lambda(g, h)\Omega_L(g, h)$ 仅使 $\omega$ 改变一个 3-上边缘。

<details markdown="1">
<summary>点击显示答案</summary>

**1. 证明推过引理**：由 $P_I(g) P_I(h) = \Omega_L(g, h)\Omega_R(g, h) P_I(gh)$，对任意支撑在左端点 $L$ 附近的算符 $O_L$（从而 ${}^{gh} O_L$ 仍局域在左端并与 $\Omega_R(g, h)$ 对易），有

$${}^g({}^h O_L) = P_I(g) P_I(h)\, O_L\, P_I(h)^{-1} P_I(g)^{-1} = \Omega_L(g, h)\Omega_R(g, h)\, ({}^{gh} O_L)\, \Omega_R(g, h)^{-1}\Omega_L(g, h)^{-1} = \Omega_L(g, h)\, ({}^{gh} O_L)\, \Omega_L(g, h)^{-1}.$$

右乘 $\Omega_L(g, h)$ 即得 $\Omega_L(g, h)({}^{gh} O_L) = \bigl({}^g({}^h O_L)\bigr)\Omega_L(g, h)$。

**2. 五边形恒等式证明 $\delta\omega = 1$**：将左端点三重积 $M = \Omega_L(g, h)\Omega_L(gh, k)\Omega_L(ghk, l)$ 沿两条路径化简。

**路径一**（依次应用 $(gh, k, l)$ 的定义方程、推过引理以及 $(g, h, kl)$ 的定义方程）：

$$\begin{aligned}
M &= \omega(gh, k, l)\,\Omega_L(g, h)\bigl({}^{gh}\Omega_L(k, l)\bigr)\Omega_L(gh, kl) \\
&= \omega(gh, k, l)\,\bigl({}^g({}^h\Omega_L(k, l))\bigr)\,\Omega_L(g, h)\Omega_L(gh, kl) \\
&= \omega(gh, k, l)\,\omega(g, h, kl)\,\bigl({}^g({}^h\Omega_L(k, l))\bigr)\bigl({}^g\Omega_L(h, kl)\bigr)\Omega_L(g, hkl).
\end{aligned}$$

**路径二**（依次应用 $(g, h, k)$ 的定义方程、$(g, hk, l)$ 的定义方程，以及共轭自同构下对 $(h, k, l)$ 应用定义方程）：

$$\begin{aligned}
M &= \omega(g, h, k)\,\bigl({}^g\Omega_L(h, k)\bigr)\Omega_L(g, hk)\Omega_L(ghk, l) \\
&= \omega(g, h, k)\,\omega(g, hk, l)\,{}^g\!\bigl(\Omega_L(h, k)\Omega_L(hk, l)\bigr)\Omega_L(g, hkl) \\
&= \omega(g, h, k)\,\omega(g, hk, l)\,\omega(h, k, l)\,\bigl({}^g({}^h\Omega_L(k, l))\bigr)\bigl({}^g\Omega_L(h, kl)\bigr)\Omega_L(g, hkl).
\end{aligned}$$

比较两条路径中相同非零幺正算符前的标量相位，即得

$$\delta\omega(g, h, k, l) = \frac{\omega(h, k, l)\,\omega(g, hk, l)\,\omega(g, h, k)}{\omega(gh, k, l)\,\omega(g, h, kl)} = 1.$$

**3. 相位重定义给出 3-上边缘**：令 $\Omega'_L(g, h) = \lambda(g, h)\Omega_L(g, h)$，其中 $\lambda: G \times G \to U(1)$。由于标量在共轭 ${}^g(\cdot)$ 下不变，计算

$$\begin{aligned}
\Omega'_L(g, h)\Omega'_L(gh, k) &= \lambda(g, h)\lambda(gh, k)\,\Omega_L(g, h)\Omega_L(gh, k) \\
&= \lambda(g, h)\lambda(gh, k)\,\omega(g, h, k)\,({}^g\Omega_L(h, k))\Omega_L(g, hk) \\
&= \omega(g, h, k)\,\frac{\lambda(g, h)\lambda(gh, k)}{\lambda(h, k)\lambda(g, hk)}\,({}^g\Omega'_L(h, k))\Omega'_L(g, hk).
\end{aligned}$$

因此 $\omega'(g, h, k) = \omega(g, h, k)\,(\delta\lambda)(g, h, k)^{-1}$，与 $\omega$ 仅差一个 3-上边缘 $\delta(\lambda^{-1})$，故上同调类 $[\omega] \in H^3(G, U(1))$ 严格不变。

</details>

**5.** 在二维空间中，将由二维 FDQC 实现的有限对称性 $\{S(g)\}_{g \in G}$ 截断到大圆盘 $D$ 上得到 $P_D(g)$，并定义边界一维 QCA 缺陷 $V_{\partial D}(g, h) = P_D(g) P_D(h) P_D(gh)^{-1}$ 及其加法 GNVW 指标 $\nu(g, h) = \operatorname{ind}(V_{\partial D}(g, h)) \in Q_1$。（a）严格证明 $\nu(g, h) + \nu(gh, k) = \nu(h, k) + \nu(g, hk)$（务必说明为何 $P_D(g)$ 的共轭不改变边界 QCA 的 GNVW 指标）；（b）证明改变截断 $P_D(g) \mapsto U_{\partial D}(g) P_D(g)$ 仅给 $\nu$ 加上一个 2-上边缘，从而定义不变量 $[\nu] \in H^2(G, Q_1)$；（c）解释为何对 $G = \mathbb{Z}_2$ 这给出了传统反常 $H^4(\mathbb{Z}_2, U(1)) = 0$ 之外的新障碍。

<details markdown="1">
<summary>点击显示答案</summary>

**1. 证明 2-上循环条件（a）**：将三重积 $P_D(g) P_D(h) P_D(k)$ 分别左结合与右结合：

$$\bigl(P_D(g) P_D(h)\bigr) P_D(k) = V_{\partial D}(g, h)\, V_{\partial D}(gh, k)\, P_D(ghk),$$

$$P_D(g)\bigl(P_D(h) P_D(k)\bigr) = \bigl(P_D(g)\, V_{\partial D}(h, k)\, P_D(g)^{-1}\bigr)\, V_{\partial D}(g, hk)\, P_D(ghk).$$

右端约去 $P_D(ghk)$，得到边界加厚圆环 $\partial D$ 上的精确一维 QCA 恒等式：

$$V_{\partial D}(g, h)\, V_{\partial D}(gh, k) = \bigl(P_D(g)\, V_{\partial D}(h, k)\, P_D(g)^{-1}\bigr)\, V_{\partial D}(g, hk).$$

考察共轭项 $P_D(g)\, V_{\partial D}(h, k)\, P_D(g)^{-1}$：由于 $V_{\partial D}(h, k)$ 支撑在 $\partial D$ 的 $O(\xi)$-邻域环带内，而 $P_D(g)$ 是因果半径有界于 $\xi$ 的二维 FDQC，凡距 $\partial D$ 超过 $O(\xi)$ 的圆盘深内部局域门均与 $V_{\partial D}(h, k)$ 对易并相互抵消。余下参与共轭的局域门全部落在围绕 $\partial D$ 的有限宽环带内，构成一个**一维 FDQC** $P_{\mathrm{strip}}(g)$，使

$$P_D(g)\, V_{\partial D}(h, k)\, P_D(g)^{-1} = P_{\mathrm{strip}}(g)\, V_{\partial D}(h, k)\, P_{\mathrm{strip}}(g)^{-1}.$$

因为一维 FDQC 的 GNVW 指标为零，且 $\operatorname{ind}: \mathrm{QCA}_1(\partial D) \to Q_1$ 是到阿贝尔群 $Q_1$ 的群同态，故

$$\operatorname{ind}\bigl(P_D(g)\, V_{\partial D}(h, k)\, P_D(g)^{-1}\bigr) = \operatorname{ind}\bigl(P_{\mathrm{strip}}(g)\bigr) + \operatorname{ind}\bigl(V_{\partial D}(h, k)\bigr) - \operatorname{ind}\bigl(P_{\mathrm{strip}}(g)\bigr) = \nu(h, k).$$

对 QCA 恒等式两边取 $\operatorname{ind}$，立刻得

$$\nu(g, h) + \nu(gh, k) = \nu(h, k) + \nu(g, hk),$$

即 $\nu \in Z^2(G, Q_1)$（系数群 $Q_1$ 带平凡 $G$-作用）。

**2. 证明截断改变给出 2-上边缘（b）**：设另一合法截断为 $P'_D(g) = U_{\partial D}(g) P_D(g)$，其中 $U_{\partial D}(g)$ 是支撑在 $\partial D$ 环带内的一维 QCA，记 $\mu(g) = \operatorname{ind}(U_{\partial D}(g)) \in Q_1$。计算新缺陷：

$$V'_{\partial D}(g, h) = U_{\partial D}(g)\, P_D(g)\, U_{\partial D}(h)\, P_D(h)\, P_D(gh)^{-1}\, U_{\partial D}(gh)^{-1} = U_{\partial D}(g)\,\bigl(P_D(g) U_{\partial D}(h) P_D(g)^{-1}\bigr)\, V_{\partial D}(g, h)\, U_{\partial D}(gh)^{-1}.$$

同样以环带局域化消去 $P_D(g)$ 共轭对指标的影响，两边取 $\operatorname{ind}$ 得

$$\nu'(g, h) = \mu(g) + \mu(h) + \nu(g, h) - \mu(gh) = \nu(g, h) + (\delta\mu)(g, h).$$

由于 $\delta\mu \in B^2(G, Q_1)$ 是 2-上边缘，上同调类 $[\nu] \in H^2(G, Q_1)$ 不依赖截断选择（同样也不依赖二维 FDQC 共轭），从而是二维对称性的严格不变量。

**3. 二维 $G = \mathbb{Z}_2$ 的新障碍（c）**：一方面，循环群的偶数阶 $U(1)$ 上同调为零，$H^4(\mathbb{Z}_2, U(1)) = 0$，因此不存在传统的群上同调 't Hooft 反常。另一方面，$Q_1 \cong \bigoplus_{p\text{ 素数}} \mathbb{Z}\log p$，利用 $H^2(\mathbb{Z}_2, \mathbb{Z}) \cong H^1(\mathbb{Z}_2, U(1)) \cong \mathbb{Z}_2$ 得

$$H^2(\mathbb{Z}_2, Q_1) \cong \bigoplus_{p\text{ 素数}} \mathbb{Z}_2 \neq 0.$$

具体地，若 $V_{\partial D}(1, 1)$ 是一维量子比特平移 QCA（$\nu(1, 1) = \log 2$），则因 $\log 2 \notin 2 Q_1$，它不可能写成任何 2-上边缘 $(\delta\mu)(1, 1) = 2\mu(1)$，故 $[\nu] \neq 0$。由于逐点对称性必满足 $[\nu] = 0$，该障碍严格禁止此二维 $\mathbb{Z}_2$ 对称性通过二维 FDQC 变为逐点对称性，也阻碍常规局域规范化——即使一维平移 QCA 仍允许均匀直积态 $\lvert 0\dots 0\rangle$ 保持不变（从而不违背传统 't Hooft 反常对对称直积态的禁令）。

</details>

---

## 参考

- X. Chen, Z.-C. Gu, Z.-X. Liu, and X.-G. Wen, *Symmetry protected topological orders and the group cohomology of their symmetry group*, Phys. Rev. B **87**, 155114 (2013), arXiv:1106.4772（高维玻色 SPT 群上同调构造与固定点波函数的奠基长文，第 3 节主参考）。
- M. Levin and Z.-C. Gu, *Braiding statistics approach to symmetry-protected topological phases*, Phys. Rev. B **86**, 115109 (2012), arXiv:1202.3120（二维 $\mathbb{Z}_2$ SPT 模型与一维非逐点边界对称性的经典构造）。
- D. V. Else and C. Nayak, *Classifying symmetry-protected topological phases through the anomalous action of the symmetry on the edge*, Phys. Rev. B **90**, 235137 (2014), arXiv:1409.5436（通过区间截断提取 $H^3(G, U(1))$ 指标与格点反常匹配的原论文，第 4 节与第 5.1 节主参考）。
- S. Seifnashri and W. Shirley, *Disentangling anomalous symmetries in 1+1D*, arXiv:2503.09717 (2025)（一维格点有限对称性 Else–Nayak 指标完备性定理：$[\omega] = 0 \iff$ 可稳定 FDQC 逐点化）。
- W. Shirley, C. Zhang, W. Ji, and M. Levin, *QCA obstructions to onsiteability and gauging in 2+1D*, arXiv:2507.21267 (2025)（二维圆盘截断的边界 GNVW 指标障碍 $H^2(G, Q_1)$ 与“不可逐点化 vs 传统 't Hooft 反常”分离的原始发现，第 5.3 节主参考）。
