# 补充材料：量子信道、优超理论、量子资源理论与催化

> **路线图位置**：量子力学书 · 尾声（测量、诠释与量子信息）· 第 14 篇补充材料（第 14s3 篇，紧接 [14s 量子信息初步](14s-quantum-information.md) 与 [14s2 量子计算初步](14s2-quantum-computing.md)）
> **前置知识**：[第 03 篇 形式体系：希尔伯特空间、算符与狄拉克记号](03-formalism-hilbert-dirac.md)（密度矩阵与偏迹）、[第 14s 篇 量子信息初步](14s-quantum-information.md)（Schmidt 分解、von Neumann 熵、迹距离与保真度）、[第 14s2 篇 量子计算初步](14s2-quantum-computing.md)（量子门与线路模型）、[热统书第 11 章 量子系综](../../thermal-physics/docs/11-quantum-ensembles-density-matrix.md)与[第 20 章 信息热力学](../../thermal-physics/docs/20-information-thermodynamics.md)。
> **横向接口**：[凝聚态第 14 章 FDQC、QCA 与 GNVW 指标](../../condensed-matter/docs/14-fdqc-qca-gnvw-index.md)（局域算符代数与通道演化视角）。
> **学习目标**：掌握量子信道（CPTP 映射）的三大等价刻画（Choi 矩阵、Kraus 表示、Stinespring 扩张）及保单位/噪声操作；精通优超偏序（Hardy–Littlewood–Pólya、Birkhoff–von Neumann、Schur–Horn 与 Uhlmann 定理）及 Rényi 熵家族 $H_\alpha$；理解量子资源理论的三要素框架、资源预算原理与纯度/相干性/热操作三大典型实例；亲手算通 Jonathan–Plenio 严格催化算例，掌握关联催化与 $d^2$ 维超算符空间上的 Cayley–Hamilton 不动点论证，并用以贯通理解前沿论文 *The memory cost of sequential quantum state preparation*（Li & Lipka-Bartosik, `arXiv:2611.14652`）。
>
> **记号约定**：本章用 $\mathcal{B}(\mathcal{H})$ 表示有限维希尔伯特空间 $\mathcal{H}$ 上的全体线性算符，$\mathcal{D}(\mathcal{H}) = \{\rho \in \mathcal{B}(\mathcal{H}) : \rho \ge 0,\; \operatorname{Tr}\rho = 1\}$ 表示密度矩阵集合；除热力学一节显式保留 $k_B$ 与 $\beta = 1/(k_B T)$ 外，熵默认取自然对数 $\ln$（注明时取 $\log_2$）。

---

## 1. 一句话总结

**开放量子系统里最一般的物理允许演化是完全正保迹映射（CPTP，即量子信道），它等价于“附加环境并做联合幺正后丢弃环境”；当物理操作受限于噪声混态环境（噪声操作）时，态转化充要条件恰好退化为本征谱的“优超”偏序，而能量守恒或热库则把优超升格为统一刻画纯度、相干性与热力学的量子资源理论（QRT）——借助“不消耗自身的催化剂”竟能突破原偏序的不可转化障碍，并经 $d^2$ 维算符空间上的 Cayley–Hamilton 定理与“用同一台有限维量子设备无限次序列制备目标态”建立精确等价。**

---

## 2. 量子信道（CPTP 映射）：Kraus 表示、Stinespring 扩张与 Choi 同构

在 [第 03 篇](03-formalism-hilbert-dirac.md) 与 [第 14s 篇](14s-quantum-information.md) 中，封闭系统的演化由幺正算符 $\rho \mapsto U\rho U^\dagger$ 给出。然而只要系统与存储器、热库或测量仪器发生相互作用，我们就必须描述**从输入算符空间 $\mathcal{B}(\mathcal{H}_A)$ 到输出算符空间 $\mathcal{B}(\mathcal{H}_B)$ 的一般线性演化 $\mathcal{E}$**。

### 2.1 为什么“正性”不够，必须要求“完全正性”？

一个合法的量子演化映射 $\mathcal{E}\colon \mathcal{B}(\mathcal{H}_A) \to \mathcal{B}(\mathcal{H}_B)$ 显然必须满足：
1. **线性性**：兼容概率混合 $\mathcal{E}(\sum_i p_i \rho_i) = \sum_i p_i \mathcal{E}(\rho_i)$；
2. **保迹性（Trace-Preserving, TP）**：总概率恒为 $1$，即 $\operatorname{Tr}[\mathcal{E}(X)] = \operatorname{Tr}(X)$；
3. **正性（Positive）**：半正定算符映成半正定算符，即 $X \ge 0 \implies \mathcal{E}(X) \ge 0$。

然而，仅有正性还**远远不够**！因为输入系统 $A$ 可能正与某个未参与演化的旁观参考系统 $R$ 处于纠缠态 $\rho_{RA}$。作用后的联合态 $(\mathrm{id}_R \otimes \mathcal{E})(\rho_{RA})$ 也必须是半正定的！因此物理演化必须满足**完全正性（Completely Positive, CP）**：对任意维数 $k \ge 1$ 的辅助空间 $\mathcal{H}_R \cong \mathbb{C}^k$，扩张映射 $\mathrm{id}_R \otimes \mathcal{E}$ 都是正映射。满足 CP 与 TP 的线性映射称为**量子信道（quantum channel / CPTP map）**。

**最经典的反例——矩阵转置 $T(\rho) = \rho^{\mathsf{T}}$**：
- 转置保持特征值不变，因此 $T$ 是正且保迹的线性映射；
- 但取两比特 Bell 态 $\lvert\Phi^+\rangle = \frac{1}{\sqrt{2}}(\lvert 00\rangle + \lvert 11\rangle)$，把 $\mathrm{id}_R \otimes T$ 作用在 $\rho_{RA} = \lvert\Phi^+\rangle\langle\Phi^+\rvert$ 上（称为**部分转置**）：

$$(\mathrm{id}_R \otimes T)\bigl(\lvert\Phi^+\rangle\langle\Phi^+\rvert\bigr) = \frac{1}{2}\sum_{i,j=0}^1 \lvert i\rangle\langle j\rvert \otimes \bigl(\lvert i\rangle\langle j\rvert\bigr)^{\mathsf{T}} = \frac{1}{2}\sum_{i,j=0}^1 \lvert i\rangle\langle j\rvert \otimes \lvert j\rangle\langle i\rvert = \frac{1}{2}\,\mathrm{SWAP}.$$

由于 $\mathrm{SWAP}$ 在反对称单态 $\lvert\Psi^-\rangle$ 上的本征值为 $-1$，部分转置矩阵出现了负本征值 $-\frac{1}{2} \lt 0$！故转置不是物理允许的量子信道（详见自检问题 1）。

### 2.2 Choi–Jamiołkowski 同构、Kraus 表示与 Stinespring 扩张

设 $\mathcal{H}_A \cong \mathbb{C}^{d_A}$ 并固定标准正交基 $\{\lvert i\rangle\}_{i=1}^{d_A}$，定义未归一化最大纠缠向量 $\lvert\Omega\rangle := \sum_{i=1}^{d_A} \lvert i\rangle_R \otimes \lvert i\rangle_A$（取副本 $\mathcal{H}_R \cong \mathcal{H}_A$）。线性映射 $\mathcal{E}\colon \mathcal{B}(\mathcal{H}_A) \to \mathcal{B}(\mathcal{H}_B)$ 的 **Choi 矩阵**定义为：

$$J(\mathcal{E}) := (\mathrm{id}_R \otimes \mathcal{E})\bigl(\lvert\Omega\rangle\langle\Omega\rvert\bigr) = \sum_{i,j=1}^{d_A} \lvert i\rangle\langle j\rvert_R \otimes \mathcal{E}\bigl(\lvert i\rangle\langle j\rvert_A\bigr) \in \mathcal{B}(\mathcal{H}_R \otimes \mathcal{H}_B).$$

映射 $\mathcal{E} \mapsto J(\mathcal{E})$ 给出线性空间 $\mathcal{L}(\mathcal{B}(\mathcal{H}_A), \mathcal{B}(\mathcal{H}_B))$ 与 $\mathcal{B}(\mathcal{H}_R \otimes \mathcal{H}_B)$ 之间的双射（**Choi–Jamiołkowski 同构**），逆变换为 $\mathcal{E}(X) = \operatorname{Tr}_R\bigl[(X^{\mathsf{T}} \otimes I_B)\,J(\mathcal{E})\bigr]$。

**定理 2.1（Choi–Kraus–Stinespring 三位一体定理，1975）**：对线性映射 $\mathcal{E}\colon \mathcal{B}(\mathcal{H}_A) \to \mathcal{B}(\mathcal{H}_B)$，以下四个条件等价：

1. $\mathcal{E}$ 是**完全正且保迹（CPTP）**的量子信道；
2. **Choi 矩阵判据**：$J(\mathcal{E}) \ge 0$ 且 $\operatorname{Tr}_B J(\mathcal{E}) = I_R$；
3. **Kraus 算符和表示**：存在有限族算符 $\{K_\alpha\}_{\alpha=1}^r \subset \mathcal{B}(\mathcal{H}_A, \mathcal{H}_B)$（可取 $r \le d_A d_B$）使得

$$\mathcal{E}(X) = \sum_{\alpha=1}^r K_\alpha X K_\alpha^\dagger, \qquad \sum_{\alpha=1}^r K_\alpha^\dagger K_\alpha = I_A;$$

4. **Stinespring 扩张（环境幺正实现）**：存在环境空间 $\mathcal{H}_E$、纯态 $\lvert 0\rangle_E \in \mathcal{H}_E$ 与等距算符 $V\colon \mathcal{H}_A \to \mathcal{H}_B \otimes \mathcal{H}_E$（当 $d_A = d_B$ 时可补为联合幺正 $U_{AE}$）使得

$$\mathcal{E}(X) = \operatorname{Tr}_E\!\bigl[V X V^\dagger\bigr] = \operatorname{Tr}_E\!\Bigl[U\bigl(X \otimes \lvert 0\rangle\langle 0\rvert_E\bigr)U^\dagger\Bigr].$$

**证明骨架（极简闭环）**：
- $(1) \implies (2)$：因 $\lvert\Omega\rangle\langle\Omega\rvert \ge 0$ 且 $\mathcal{E}$ 完全正，立得 $J(\mathcal{E}) \ge 0$；对 $\mathcal{H}_B$ 取偏迹，因 $\mathcal{E}$ 保迹得 $\operatorname{Tr}_B J(\mathcal{E}) = \sum_{i,j} \lvert i\rangle\langle j\rvert\,\operatorname{Tr}\mathcal{E}(\lvert i\rangle\langle j\rvert) = \sum_i \lvert i\rangle\langle i\rvert = I_R$。
- $(2) \implies (3)$：对半正定矩阵 $J(\mathcal{E}) \ge 0$ 作谱分解 $J(\mathcal{E}) = \sum_{\alpha=1}^r \lvert v_\alpha\rangle\langle v_\alpha\rvert$（把非负特征值吸进未归一化向量 $\lvert v_\alpha\rangle \in \mathcal{H}_R \otimes \mathcal{H}_B$）。定义线性算符 $K_\alpha\colon \mathcal{H}_A \to \mathcal{H}_B$ 使 $K_\alpha \lvert i\rangle := (\langle i\rvert_R \otimes I_B)\lvert v_\alpha\rangle$，则直接核验：

$$\sum_\alpha K_\alpha \lvert i\rangle\langle j\rvert K_\alpha^\dagger = \sum_\alpha (\langle i\rvert_R \otimes I_B)\lvert v_\alpha\rangle\langle v_\alpha\rvert(\lvert j\rangle_R \otimes I_B) = \mathcal{E}(\lvert i\rangle\langle j\rvert).$$

再由 $\operatorname{Tr}_B J(\mathcal{E}) = I_R$ 取 $(i, j)$ 矩阵元：$\langle j\rvert \bigl(\sum_\alpha K_\alpha^\dagger K_\alpha\bigr)\lvert i\rangle = \sum_\alpha \langle v_\alpha\rvert (\lvert j\rangle\langle i\rvert_R \otimes I_B)\lvert v_\alpha\rangle = \operatorname{Tr}[(\lvert j\rangle\langle i\rvert_R)\operatorname{Tr}_B J(\mathcal{E})] = \delta_{ij}$，故 $\sum_\alpha K_\alpha^\dagger K_\alpha = I_A$。
- $(3) \implies (4)$：取环境空间 $\mathcal{H}_E = \mathbb{C}^r$ 并定义 $V\colon \mathcal{H}_A \to \mathcal{H}_B \otimes \mathcal{H}_E$ 为 $V\lvert\psi\rangle := \sum_{\alpha=1}^r (K_\alpha\lvert\psi\rangle) \otimes \lvert\alpha\rangle_E$。验算 $V^\dagger V = \sum_\alpha K_\alpha^\dagger K_\alpha = I_A$（确实是等距！），且 $\operatorname{Tr}_E[V X V^\dagger] = \sum_\alpha K_\alpha X K_\alpha^\dagger = \mathcal{E}(X)$。
- $(4) \implies (1)$：共轭 $X \mapsto (I_R \otimes V) X (I_R \otimes V^\dagger)$ 显然保正且保迹，偏迹 $\operatorname{Tr}_E$ 亦保正且保迹，故复合 $\mathcal{E}$ 为 CPTP！

**对偶（Heisenberg 绘景）映射 $\mathcal{E}^*$**：通过 Hilbert–Schmidt 内积 $\operatorname{Tr}[Y^\dagger \mathcal{E}(X)] = \operatorname{Tr}[\mathcal{E}^*(Y)^\dagger X]$ 定义伴随映射，其 Kraus 形式为 $\mathcal{E}^*(Y) = \sum_\alpha K_\alpha^\dagger Y K_\alpha$。保迹性 $\operatorname{Tr}[\mathcal{E}(X)] = \operatorname{Tr}[X]$ 等价于伴随映射**保单位性（unital）**：$\mathcal{E}^*(I_B) = I_A$！

### 2.3 保单位信道（Unital）与噪声操作（Noisy Operations, NO）

若一个同维信道 $\mathcal{E}\colon \mathcal{B}(\mathcal{H}) \to \mathcal{B}(\mathcal{H})$ 自身也保持最大混态（单位算符）不变，即

$$\mathcal{E}(I) = I \quad \Longleftrightarrow \quad \sum_{\alpha=1}^r K_\alpha K_\alpha^\dagger = I,$$

称它为**保单位信道（unital channel）**。例如随机幺正信道 $\mathcal{E}(\rho) = \sum_\alpha p_\alpha U_\alpha \rho U_\alpha^\dagger$（$p_\alpha \ge 0, \sum_\alpha p_\alpha = 1$）与退极化信道都是保单位信道。

比保单位信道更受物理限制的一类操作是**噪声操作（Noisy Operations, NO）**：只允许借用任意有限维的**最大混态环境** $I_E / d_E$，对系统与环境施加全局幺正 $U$，再丢弃环境：

$$\mathcal{E}_{\mathrm{NO}}(\rho) := \operatorname{Tr}_E\!\left[U\left(\rho \otimes \frac{I_E}{d_E}\right)U^\dagger\right].$$

显然每个噪声操作都是保单位的（代 $\rho = I/d$ 即得 $\operatorname{Tr}_E[I/(d\,d_E)] = I/d$）。在 $d=2$ 维所有保单位信道都能写成随机幺正（属于 NO 的闭包），而在 $d \ge 3$ 维存在严格不在 NO 闭包内的保单位信道（$\mathrm{NO} \subsetneq \mathrm{Unital}$）。但下一节的 Uhlmann 定理会证明一个极其有用的事实：**对单个输入态到输出态的转化可达性而言，噪声操作与全体保单位信道完全等价！**

### 2.4 有限维超算符空间、不动点与 Cayley–Hamilton 引理

设量子存储器 $\mathcal{H}_C$ 的维数为 $d$。其上的算符空间 $\mathcal{B}(\mathcal{H}_C)$ 是一个维数为 **$d^2$** 的有限维复向量空间（矩阵有 $d^2$ 个矩阵元！）。任何作用在存储器上的量子信道 $\Lambda\colon \mathcal{B}(\mathcal{H}_C) \to \mathcal{B}(\mathcal{H}_C)$ 都是这个 $d^2$ 维空间上的线性算子（常称**超算符 superoperator**）。

由此立刻得到两个极其强力的代数结论（正是第 5 节“定常序列制备 $\iff$ 量子催化”的全部发动机）：

**1. 任意量子信道必有不动点态（Fixed-Point Theorem）**：任取初态 $\omega_0 \in \mathcal{D}(\mathcal{H}_C)$，构造 Cesàro 时间平均态序列：

$$\bar{\omega}_N := \frac{1}{N}\sum_{j=0}^{N-1} \Lambda^j(\omega_0) \in \mathcal{D}(\mathcal{H}_C).$$

由于有限维密度矩阵集合 $\mathcal{D}(\mathcal{H}_C)$ 紧致且凸，存在收敛子列 $\bar{\omega}_{N_k} \to \omega \in \mathcal{D}(\mathcal{H}_C)$。因为 CPTP 映射在迹范数下压缩（$\lVert\Lambda(X)\rVert_1 \le \lVert X\rVert_1$），有

$$\bigl\lVert \Lambda(\bar{\omega}_{N_k}) - \bar{\omega}_{N_k}\bigr\rVert_1 = \frac{1}{N_k}\bigl\lVert \Lambda^{N_k}(\omega_0) - \omega_0\bigr\rVert_1 \le \frac{2}{N_k} \xrightarrow{\ k \to \infty\ } 0.$$

由连续性立得 $\Lambda(\omega) = \omega$！

**2. Cayley–Hamilton 截断**：设 $\chi_\Lambda(x) = x^{d^2} + \sum_{r=0}^{d^2-1} c_r x^r$ 为超算符 $\Lambda$ 在 $d^2$ 维空间 $\mathcal{B}(\mathcal{H}_C)$ 上的特征多项式。由 Cayley–Hamilton 定理，

$$\Lambda^{d^2} = -\sum_{r=0}^{d^2-1} c_r \Lambda^r.$$

特别地，因 $\Lambda$ 保迹（等价于对偶映射 $\Lambda^*(I) = I$，即 $1$ 必是特征值！），必有 $\chi_\Lambda(1) = 0$，从而**系数之和恒等于 $1$**：

$$-\sum_{r=0}^{d^2-1} c_r = 1!$$

这意味着 $\Lambda^{d^2}$ 及一切更高次幂 $\Lambda^j$（$j \ge d^2$）都是 $\{I, \Lambda, \dots, \Lambda^{d^2-1}\}$ 的**仿射线性组合**！

---

## 3. 优超理论（Majorization）、噪声操作与 Rényi 熵家族

如果系统只能接受噪声操作或保单位信道，输入态 $\rho$ 什么时候能转化成输出态 $\sigma$？答案是 20 世纪不等式理论的皇冠之一——**优超（majorization）**。

### 3.1 优超偏序与三大经典矩阵定理

对任意实向量 $x = (x_1, \dots, x_d) \in \mathbb{R}^d$，将其分量按**降序排列**记作 $x^\downarrow = (x_1^\downarrow, \dots, x_d^\downarrow)$（即 $x_1^\downarrow \ge x_2^\downarrow \ge \cdots \ge x_d^\downarrow$）。

**定义 3.1（优超）**：给定 $p, q \in \mathbb{R}^d$，称 $p$ **优超** $q$，记作 $p \succeq q$（读作 "$p$ majorizes $q$"），若满足：

$$\sum_{i=1}^k p_i^\downarrow \ge \sum_{i=1}^k q_i^\downarrow \quad (k = 1, \dots, d-1), \qquad \sum_{i=1}^d p_i^\downarrow = \sum_{i=1}^d q_i^\downarrow.$$

直觉上，$p \succeq q$ 表示 **$p$ 的概率分布比 $q$ 更集中、更“有序/纯”**。在概率单纯形上，纯态向量 $e_1 = (1, 0, \dots, 0)$ 是唯一最大元，均匀分布 $u_d = (\frac{1}{d}, \dots, \frac{1}{d})$ 是唯一最小元：

$$(1, 0, \dots, 0) \succeq p \succeq \left(\frac{1}{d}, \dots, \frac{1}{d}\right).$$

**注意**：当 $d \ge 3$ 时，优超只是**偏序**而非全序——大量概率分布彼此**不可比较**（例如 $q = (0.5, 0.25, 0.25, 0)$ 与 $p = (0.4, 0.4, 0.1, 0.1)$，详见第 5 节！）。

一个非负方阵 $D = (D_{ij}) \in \mathbb{R}^{d\times d}$ 称为**双随机矩阵（doubly stochastic matrix）**，若其每行之和与每列之和全为 $1$：

$$D_{ij} \ge 0, \qquad \sum_{j=1}^d D_{ij} = 1, \qquad \sum_{i=1}^d D_{ij} = 1.$$

优超与矩阵代数的联系由三大黄金定理牢牢锁死：

**1. Hardy–Littlewood–Pólya 定理（1929）**：$p \succeq q$ 当且仅当存在双随机矩阵 $D$ 使得 $q = D p$。
- 充分性极简：对任意 $k$，选使 $q_1^\downarrow, \dots, q_k^\downarrow$ 对应的行下标集合 $S$（$\lvert S\rvert = k$），令 $t_j := \sum_{i \in S} D_{ij} \in [0, 1]$，则 $\sum_{j=1}^d t_j = k$，故

$$\sum_{i=1}^k q_i^\downarrow = \sum_{j=1}^d t_j p_j \le \sum_{j=1}^k p_j^\downarrow$$

（把有限预算 $k$ 的权重 $t_j \in [0, 1]$ 全部压在最大的 $k$ 个 $p_j^\downarrow$ 上达到最大！）。
- 必要性（$T$-变换构造）：每次挑出一段差值，通过只作用在两个分量上的凸平均矩阵（**$T$-变换 / Robin Hood 劫富济贫操作**）$T = \lambda I + (1-\lambda) P_{ab}$（$0 \le \lambda \le 1$，$P_{ab}$ 为对换矩阵），有限步（至多 $d-1$ 步）把 $p$ 变成 $q$；而 $T$-变换的乘积仍是双随机矩阵！

**2. Birkhoff–von Neumann 定理（1946）**：全体 $d \times d$ 双随机矩阵组成一个紧凸多胞体，其**极点恰好是全部 $d!$ 个置换矩阵** $P_\pi$！即任意双随机矩阵 $D$ 都可写成置换矩阵的凸组合：

$$D = \sum_{\pi \in S_d} w_\pi P_\pi, \qquad w_\pi \ge 0, \quad \sum_\pi w_\pi = 1.$$

**3. Schur–Horn 定理（1923/1954）**：对任意 $d \times d$ Hermitian 矩阵 $H$，其特征值向量 $\lambda(H)$ 优超其对角元向量 $d(H)$：$\lambda(H) \succeq d(H)$（因 $H = U\operatorname{diag}(\lambda)U^\dagger \implies d_i(H) = \sum_j \lvert U_{ij}\rvert^2 \lambda_j$，而 $D_{ij} = \lvert U_{ij}\rvert^2$ 正是**幺双随机矩阵**！）；反之，给定任意满足 $\lambda \succeq d$ 的向量，必存在以 $\lambda$ 为谱、$d$ 为对角元的 Hermitian 矩阵。

### 3.2 Uhlmann 定理：噪声操作 / 保单位信道 $\Longleftrightarrow$ 谱优超

**定理 3.2（Uhlmann 定理，1971）**：设 $\rho, \sigma \in \mathcal{D}(\mathbb{C}^d)$ 为同维密度矩阵，特征值向量记作 $\lambda(\rho), \lambda(\sigma)$。则以下三个条件完全等价：
1. 存在**噪声操作**（闭包意义下，即允许有限维环境或凸混合幺正）$\mathcal{E} \in \mathrm{NO}$ 使得 $\mathcal{E}(\rho) = \sigma$；
2. 存在**保单位量子信道** $\mathcal{E}$ 使得 $\mathcal{E}(\rho) = \sigma$；
3. **谱优超**：$\lambda(\rho) \succeq \lambda(\sigma)$。

**完整证明**：
- $(1) \implies (2)$：已验每个噪声操作保单位。
- $(2) \implies (3)$：作谱分解 $\rho = \sum_{j=1}^d p_j \lvert\phi_j\rangle\langle\phi_j\rvert$ 与 $\sigma = \sum_{i=1}^d q_i \lvert\psi_i\rangle\langle\psi_i\rvert$。定义矩阵元

$$D_{ij} := \bigl\langle\psi_i\bigr\rvert \mathcal{E}\bigl(\lvert\phi_j\rangle\langle\phi_j\rvert\bigr) \bigl\lvert\psi_i\bigr\rangle.$$

因 $\mathcal{E}$ 保正，故 $D_{ij} \ge 0$；因 $\mathcal{E}$ 保迹，列和 $\sum_i D_{ij} = \operatorname{Tr}[\mathcal{E}(\lvert\phi_j\rangle\langle\phi_j\rvert)] = 1$；因 $\mathcal{E}$ 保单位，行和 $\sum_j D_{ij} = \langle\psi_i\rvert \mathcal{E}(I)\lvert\psi_i\rangle = \langle\psi_i\rvert I\lvert\psi_i\rangle = 1$！所以 $D$ 是**双随机矩阵**。同时 $q_i = \langle\psi_i\rvert\mathcal{E}(\rho)\lvert\psi_i\rangle = \sum_j D_{ij} p_j$，由 Hardy–Littlewood–Pólya 定理立得 $\lambda(\rho) \succeq \lambda(\sigma)$！
- $(3) \implies (1)$：由 Hardy–Littlewood–Pólya 与 Birkhoff–von Neumann 定理，存在概率分布 $\{w_\pi\}$ 使 $q = \sum_\pi w_\pi P_\pi p$。先选取幺正 $V$ 把 $\rho$ 的本征基旋成 $\sigma$ 的本征基，再按概率 $w_\pi$ 施加对应置换幺正 $W_\pi$，即得随机幺正信道 $\mathcal{E}(\rho) = \sum_\pi w_\pi (W_\pi V)\rho(W_\pi V)^\dagger = \sigma$！而任意有理权重的随机幺正信道均可由噪声操作精确实现：取 $d_E$ 维最大混态环境（把每个 $w_\pi = m_\pi / d_E$ 分给 $m_\pi$ 个正交基态 $\lvert k\rangle_E$），施加受控幺正 $U = \sum_k U_k \otimes \lvert k\rangle\langle k\rvert_E$ 再偏迹掉 $E$ 即可！（无理权重可通过逼近进入闭包。）

**一个立竿见影的推论（最小本征值单调性）**：若 $\rho \xrightarrow{\mathrm{Unital}} \sigma$，则由 $q_i = \sum_j D_{ij} p_j \ge \bigl(\sum_j D_{ij}\bigr) p_{\min} = p_{\min}$ 对一切 $i$ 成立，立刻得出：

$$\lambda_{\min}(\sigma) \ge \lambda_{\min}(\rho)!$$

（注意这个看似不起眼的小不等式：保单位信道**绝对不能把系统的最小本征值压低**！它正是第 5 节“无界序列存储代价”的致命杀器！）

### 3.3 Schur 凹函数与 Rényi 熵家族 $H_\alpha(\rho)$

一个对称函数 $f\colon \mathbb{R}^d \to \mathbb{R}$ 称为 **Schur 凹函数（Schur-concave）**，若 $p \succeq q \implies f(p) \le f(q)$（直观：“越混杂、越接近均匀，函数值越大”）。如果 $g\colon [0, 1] \to \mathbb{R}$ 是任意普通凹函数，则可加和 $f(p) = \sum_{i=1}^d g(p_i)$ 必是 Schur 凹函数（由 Jensen 不等式：$\sum_i g(\sum_j D_{ij} p_j) \ge \sum_{i,j} D_{ij} g(p_j) = \sum_j g(p_j)$！）。

在量子信息中，最重要的 Schur 凹函数族是 **Rényi 熵家族（Rényi entropies）**：对 $\alpha \in (0, 1) \cup (1, \infty)$，定义

$$H_\alpha(\rho) := \frac{1}{1 - \alpha}\ln\operatorname{Tr}(\rho^\alpha) = \frac{1}{1 - \alpha}\ln\sum_{i=1}^d \lambda_i^\alpha.$$

**为什么 $H_\alpha$ 恒为 Schur 凹？**
- 当 $0 \lt \alpha \lt 1$ 时，$x \mapsto x^\alpha$ 是凹函数，故 $\sum \lambda_i^\alpha$ 是 Schur 凹；又 $\frac{1}{1-\alpha} \gt 0$ 且 $\ln$ 单调递增，复合后仍 Schur 凹！
- 当 $\alpha \gt 1$ 时，$x \mapsto x^\alpha$ 是凸函数，故 $\sum \lambda_i^\alpha$ 是 Schur 凸；乘上负系数 $\frac{1}{1-\alpha} \lt 0$ 后翻转回 **Schur 凹**！

于是，**若 $\rho \xrightarrow{\mathrm{NO}} \sigma$，则对全部 $\alpha \in [0, \infty]$ 必有 $H_\alpha(\rho) \le H_\alpha(\sigma)$！** 并且 $H_\alpha$ 严格满足**张量可加性**：$H_\alpha(\rho \otimes \tau) = H_\alpha(\rho) + H_\alpha(\tau)$，以及关于阶数 $\alpha$ 单调不增（详见自检问题 3）：

| 阶数 $\alpha$ | 表达式 | 物理与信息含义 |
| --- | --- | --- |
| $\alpha \to 0^+$ | $H_0(\rho) = \ln\operatorname{rank}(\rho)$ | 极大熵（Hartley 熵），只数非零本征值个数 |
| $\alpha \to 1$ | $H_1(\rho) = -\operatorname{Tr}(\rho\ln\rho) = S(\rho)$ | von Neumann 熵（渐近独立同分布速率） |
| $\alpha = 2$ | $H_2(\rho) = -\ln\operatorname{Tr}(\rho^2)$ | 碰撞熵，直接由纯度 $\operatorname{Tr}\rho^2$ 决定 |
| $\alpha \to +\infty$ | $H_\infty(\rho) = -\ln\lambda_{\max}(\rho)$ | 极小熵（单发最大猜中概率） |

（注：对满秩态还可以考虑 $\alpha \lt 0$ 情形，其极限为 $H_{-\infty}(\rho) = -\ln\lambda_{\min}(\rho)$！在 $\alpha \lt 0$ 时 $x \mapsto x^\alpha$ 为凸且 $\frac{1}{1-\alpha} \gt 0$，因此 $H_\alpha$ 变成 **Schur 凸**——即 $\rho \xrightarrow{\mathrm{NO}} \sigma \implies H_{-\infty}(\sigma) \le H_{-\infty}(\rho)$，精确复现了上面的 $\lambda_{\min}(\sigma) \ge \lambda_{\min}(\rho)$！此外，$p \succeq q$ 等价于 $H_\alpha(p) \le H_\alpha(q)$ 吗？**不！** 单凭全部 $\alpha \gt 0$ 的 $H_\alpha$ 不等式一般推不出 $p \succeq q$——必须看全部部分和或引入**催化**，见第 5 节！）

---

## 4. 量子资源理论（QRT）框架：纯度、相干性与热操作

把第 14s 篇的“纠缠作为资源”抽象化，我们就得到现代量子信息与量子热力学的统一语言——**量子资源理论（Quantum Resource Theory, QRT）**。

### 4.1 三要素与资源预算原理

一个量子资源理论由一个二元组 $(\mathcal{F}, \mathcal{O})$ 定义：
- **自由态（free states） $\mathcal{F}$**：无需代价即可免费制备的量子态集合；
- **自由操作（free operations） $\mathcal{O}$**：在给定物理限制下免费允许的量子信道集合，满足最基本公理 $\mathcal{E}(\mathcal{F}) \subseteq \mathcal{F}$（免费操作绝不能凭空造出资源！），且通常对复合、张量积及添加自由态封闭。

用来给资源“记账”的定量标尺叫作**资源单调量（resource monotone）**——即一个实值函数 $F\colon \mathcal{D}(\mathcal{H}) \to \mathbb{R}$，满足：
- **单调性**：对一切 $\mathcal{E} \in \mathcal{O}$，有 $F(\mathcal{E}(\rho)) \le F(\rho)$；
- （常用）**自由态归零**：$\omega \in \mathcal{F} \implies F(\omega) = 0$。

**命题 4.1（资源预算原理 / Budget Principle）**：设 $F$ 是一个同时满足**张量可加性** $F(\tau_1 \otimes \tau_2) = F(\tau_1) + F(\tau_2)$ 与**偏迹单调性**（即丢弃辅助系统不增资源，$F(\rho_A) \le F(\rho_{AB})$，例如纯度资源理论里的非均匀度 $F(\tau) = \ln d_\tau - S(\tau)$）的资源单调量。只要允许操作 $\mathcal{E} \in \mathcal{O}$ 把 $m$ 份输入 $\rho^{\otimes m}$ 和一块辅助存储器 $\omega$ 转化为边缘态为 $\sigma^{\otimes m}$ 的输出（允许输出与存储器**保持关联**！），就有：

$$m\,F(\sigma) = F(\sigma^{\otimes m}) \le F(\Omega_{B^m C}) = F\bigl(\mathcal{E}(\rho^{\otimes m}\otimes\omega)\bigr) \le F(\rho^{\otimes m} \otimes \omega) = m\,F(\rho) + F(\omega),$$

即**预算不等式**：

$$\boxed{\;m\bigl[F(\sigma) - F(\rho)\bigr] \le F(\omega).\;}$$

只要目标态比输入态“更有资源”（$F(\sigma) \gt F(\rho)$），存储器 $\omega$ 就必须自带至少 $m[F(\sigma)-F(\rho)]$ 的资源预算——且这一结论**对联合协议和序列协议同时成立**！

（典型例子：对纯度理论取非均匀度/负熵 $F(\tau) = \ln d_\tau - S(\tau)$，它同时满足可加性与超可加性 $F(\rho_{AB}) - F(\rho_A) - F(\rho_B) = I(A : B) \ge 0$（互信息非负！），因此偏迹丢掉存储器只会减小 $F$，精确满足预算原理！）

### 4.2 三大物理资源理论对照

| 资源理论 | 物理限制 | 自由态 $\mathcal{F}$ | 自由操作 $\mathcal{O}$ | 核心单调量与转化判据 |
| --- | --- | --- | --- | --- |
| **纯度（Purity）** | 无能量限制、仅有随机噪声 | 最大混态 $I/d$ | 噪声操作 NO | 谱优超 $\lambda(\rho)\succeq\lambda(\sigma)$；非均匀度 $I(\rho)=\ln d - S(\rho)$ 及 $\ln d - H_\alpha(\rho)$ |
| **不对称 / 能量相干性** | 能量严格守恒 $[U, H_{\mathrm{tot}}]=0$ | 能量本征基对角态 | 能量守恒幺正 EP / 协变信道 | 能量分布守恒 $\langle P_F\rangle$；相干相对熵、QFI |
| **非热性（Athermality）** | 恒温热库 $\beta = 1/(k_B T)$ | Gibbs 态 $\gamma = e^{-\beta H}/Z$ | 热操作 TO | 热优超；广义自由能 $F_\alpha(\rho) = k_B T D_\alpha(\rho\Vert\gamma) - k_B T\ln Z$ |

**重点补充 1：能量守恒幺正（EP）下的纯态转化准则**
设复合系统总哈密顿量谱分解为 $H_{\mathrm{tot}} = \sum_F F\,P_F$（$P_F$ 为总能量 $F$ 本征子空间的正交投影）。什么时候存在满足 $[V, H_{\mathrm{tot}}] = 0$ 的能量守恒幺正算符 $V$ 使 $V\lvert\phi\rangle = \lvert\varphi\rangle$？

$$\exists\,V\text{ 幺正且 }[V, H_{\mathrm{tot}}] = 0,\; V\lvert\phi\rangle = \lvert\varphi\rangle \quad \Longleftrightarrow \quad \langle\phi\rvert P_F\lvert\phi\rangle = \langle\varphi\rvert P_F\lvert\varphi\rangle \quad (\forall F).$$

证明几乎是一句话：$[V, H_{\mathrm{tot}}] = 0$ 等价于 $V$ 在每个能量子空间 $\operatorname{ran}(P_F)$ 内独立作幺正变换 $V_F$；而同一子空间内两个向量能被幺正算符互化，**当且仅当它们的模长平方相等**！这一看似平凡的引理，正是计算用能量守恒幺正制备相干纯态所需最小存储器维数的核心钥匙！

**重点补充 2：热操作（Thermal Operations, TO）与第二定律家族**
将噪声操作中的最大混态环境 $I_E/d_E$ 换成逆温度 $\beta = 1/(k_B T)$ 的 Gibbs 热库 $\gamma_B = e^{-\beta H_B}/Z_B$，并将全局幺正限制为能量守恒 $[U, H_S + H_B] = 0$，即得**热操作**：

$$\mathcal{E}_{\mathrm{TO}}(\rho) := \operatorname{Tr}_B\!\bigl[U(\rho \otimes \gamma_B)U^\dagger\bigr].$$

它是 [热统书第 20 章](../../thermal-physics/docs/20-information-thermodynamics.md) 在单发量子机制下的严格化：普通宏观第二定律 $F(\rho) = \operatorname{Tr}(\rho H) - k_B T S(\rho)$ 仅控制渐近大量拷贝的平均转化；而在**单发（one-shot）**或**严格催化**体制下，态转化必须同时满足一整个**广义自由能（Rényi 散度）家族**（Brandão 等人，2015）：

$$F_\alpha(\rho) := k_B T\, D_\alpha(\rho \Vert \gamma) - k_B T \ln Z, \qquad F_\alpha(\rho) \ge F_\alpha(\sigma) \quad (\forall \alpha \in [0, \infty]),$$

其中 $D_\alpha(\rho\Vert\gamma) = \frac{1}{\alpha - 1}\ln\operatorname{Tr}[\rho^\alpha \gamma^{1-\alpha}]$（对可对易态），在 $\alpha \to 1$ 时恰退化为标准非平衡自由能 $F_1(\rho) = \operatorname{Tr}(\rho H) - k_B T S(\rho)$！而当 $H = 0$（退化为纯度资源理论）时，$\gamma = I/d$，$F_\alpha(\rho) = k_B T[\ln d - H_\alpha(\rho)] - k_B T\ln d = -k_B T H_\alpha(\rho)$——热力学广义自由能精确退回 Rényi 熵单调量！

---

## 5. 量子催化与序列量子态制备前沿（对接 arXiv:2611.14652）

### 5.1 严格量子催化（Jonathan–Plenio, 1999）

化学里催化剂加速原本困难的反应且自身在反应后保持不变；在量子资源理论里，**竟然存在原本绝不可能发生的转化 $\rho \not\to \sigma$，在借用一份辅助态 $\omega$（催化剂）后变为可能 $\rho \otimes \omega \to \sigma \otimes \omega$，且转化完催化剂一字不差地还回来！**

**亲手验算 Jonathan–Plenio（1999）经典 4 维算例**（纯度资源理论 / 噪声操作 NO）：
取两个 $4$ 维对角密度矩阵（谱向量）：

$$q = (0.5,\; 0.25,\; 0.25,\; 0), \qquad p = (0.4,\; 0.4,\; 0.1,\; 0.1).$$

先检验部分和（检验能否直接转化）：
- $q$ 的部分和：$(0.50,\; 0.75,\; 1.00,\; 1.00)$；
- $p$ 的部分和：$(0.40,\; 0.80,\; 0.90,\; 1.00)$。

因为第 1 项 $0.50 \gt 0.40$ 而第 2 项 $0.75 \lt 0.80$，既不是 $q \succeq p$ 也不是 $p \succeq q$——**在噪声操作下 $q$ 与 $p$ 互相绝不可能直接转化！**

现在借入一个 $2$ 维催化剂 $c = (0.6,\; 0.4)$，把 $8$ 维张量积谱按降序排出来：
- $q \otimes c$ 降序：$(0.30,\; 0.20,\; 0.15,\; 0.15,\; 0.10,\; 0.10,\; 0,\; 0)$，部分和为 $(0.30,\; 0.50,\; 0.65,\; 0.80,\; 0.90,\; 1.00,\; 1.00,\; 1.00)$；
- $p \otimes c$ 降序：$(0.24,\; 0.24,\; 0.16,\; 0.16,\; 0.06,\; 0.06,\; 0.04,\; 0.04)$，部分和为 $(0.24,\; 0.48,\; 0.64,\; 0.80,\; 0.86,\; 0.92,\; 0.96,\; 1.00)$。

逐项比对：$q \otimes c$ 的全部 $8$ 个部分和**均大于等于** $p \otimes c$！故

$$q \otimes c \succeq p \otimes c \quad \Longrightarrow \quad q \otimes c \xrightarrow{\ \mathrm{NO}\ } p \otimes c!$$

催化剂 $c$ 在整个噪声操作中毫发无损，却解锁了原本被优超偏序禁止的转化！（同一个数学事实在二分纯态纠缠 LOCC 转化中也一字不差地成立——只需把 $q, p, c$ 当成 Schmidt 系数！）

### 5.2 Klimesh–Turgut 催化优超判据与关联催化

何时存在某个有限维催化剂 $c$ 使得 $p \otimes c \succeq q \otimes c$？**Klimesh（2007）与 Turgut（2007）**证明了令人惊叹的充要判据：对满秩且不等价的分布 $p \neq q$，存在严格催化剂 $c$ 使 $p \otimes c \succeq q \otimes c$，**当且仅当**满足全部 Rényi 熵的严格不等式（包括 $\alpha \in (-\infty, 0)$ 与 $\alpha \in (0, \infty)$，并补上 Burg 熵 $\sum \ln p_i \gt \sum \ln q_i$，即 $\det\rho \gt \det\sigma$！）。

更进一步，如果在演化结束后**允许输出系统与催化剂保留局域不可见的弱关联**（仅要求最终联合态 $\tau_{BC}$ 的两个边缘态分别等于目标态与原催化剂态）：

$$\operatorname{Tr}_C(\tau_{BC}) = \sigma, \qquad \operatorname{Tr}_B(\tau_{BC}) = \omega,$$

称 $\omega$ 为**关联催化剂（correlated catalyst）**。由于放宽了“严格直积 $\sigma \otimes \omega$”的枷锁，关联催化的威力剧增——例如在纯度与热力学理论里，许多原先需要无穷多条 Rényi 熵不等式把守的阻碍瞬间崩塌，**仅凭单个 von Neumann 熵 / 标准自由能单调量** $F_1$ 即可完成转化！（Wilming 2021；Shiraishi–Sagawa 2021。）

### 5.3 收束前沿：Li & Lipka-Bartosik（2026, `arXiv:2611.14652`）四大定理串讲

现在把本章全部工具拧成一股绳，就能一眼看透 Jian Li 与 Patryk Lipka-Bartosik（2026）的核心问题：**如果一台受资源限制的量子设备必须逐个依次（sequentially）把 $n$ 份独立输入 $\rho$ 加工成 $n$ 个目标输出 $\sigma$，与把 $n$ 份输入一起搬进来联合加工（collectively）相比，最小存储器维数 $D_{\mathrm{seq}}(n)$ 与 $D_{\mathrm{cmp}}(n)$ 差多少？**

- **序列协议**：每轮只作用在当前输入 $A_i$ 与 $d$ 维存储器 $C$ 上：$\mathcal{E}_i\colon A_i C \to B_i C$（$\mathcal{E}_i \in \mathcal{O}$），轮流吐出 $B_1, \dots, B_n$；
- **联合协议**：单个允许操作 $\Phi_n\colon A_1\cdots A_n C \to B_1\cdots B_n C$（$\Phi_n \in \mathcal{O}$）一次性加工全部 $n$ 份。

定义**序列惩罚（以量子比特计）**：$\Delta(n) := \log_2 D_{\mathrm{seq}}(n) - \log_2 D_{\mathrm{cmp}}(n)$。论文的四条核心结论恰好对应本章四件武器：

**1. 能量守恒幺正（EP）下的精确存储维数（Theorem 1 & Proposition 1）**
从能量本征态 $\lvert 0\rangle$ 制备含能级支持集 $E$ 的相干纯态 $\lvert\psi\rangle = \sum_{e \in E} \alpha_e \lvert e\rangle$（$\alpha_e \neq 0$）。借助第 4.2 节的能量子空间概率守恒引理，作者精确算出：

$$D_{\mathrm{cmp}}^{\mathrm{EP}}(n) = \bigl\lvert \{0\} \cup nE \bigr\rvert = \Theta(n^s), \qquad D_{\mathrm{seq}}^{\mathrm{EP}}(n) = \lvert\Gamma_n\rvert = \Theta(n^r) \quad (r \ge s),$$

其中 $nE$ 是 $E$ 的 $n$ 重 Minkowski 和集，而 $\Gamma_n$ 是能量转移途中必须经过的全部中间能级集合。取 $\log_2$ 换算为量子比特数，**序列惩罚 $\Delta(n) = (r - s)\log_2 n + O(1)$——要么有界，要么至多按对数缓慢增长！**

**2. 噪声操作（NO）下的极端鸿沟：1 比特联合 vs 无界序列（Theorem 2 & Corollaries 1–2）**
考虑满足如下两条“貌似矛盾”条件的同维满秩态对 $(\rho, \sigma)$（以谱 $p, q$ 记）：
- **(i)** 对一切 $\alpha \in (0, \infty]$ 有 $H_\alpha(\rho) \lt H_\alpha(\sigma)$，且 $\det\rho \lt \det\sigma$（即全部 Rényi 熵都在**严格增大**！例如 qutrit 态满足 $p_1 \gt q_1,\; q_2 \ge p_2,\; p_3 \gt q_3$ 且 $\det\rho \lt \det\sigma$）；
- **(ii)** 最小本征值却**反向排列**：$\lambda_{\min}(\rho) \gt \lambda_{\min}(\sigma)$！

于是出现戏剧性的极端分离：
- **联合制备仅需 1 个辅助比特**：由条件 (i) 的 Rényi 熵优势，当 $n \ge n_0$ 足够大时，借用 1 个纯态辅助比特 $e_2 = (1, 0)$ 变作最大混态 $u_2 = (\frac{1}{2}, \frac{1}{2})$ 就能触发多拷贝优超 $p^{\otimes n}\otimes e_2 \succeq q^{\otimes n}\otimes u_2$，因此由 Uhlmann 定理存在联合 NO 精确吐出 $n$ 份严格独立输出 $\sigma^{\otimes n}$——**$D_{\mathrm{cmp}}^{\mathrm{iid},\mathrm{NO}}(n) = 2$（永远只需 1 比特！）**；
- **序列制备必须无界膨胀**：每轮 NO 信道在独立输出要求下，受限于第 3.2 节的最小本征值单调性 $\lambda_{\min}(\text{输出}) \ge \lambda_{\min}(\text{输入})$，要造出 $\lambda_{\min}(\sigma) \lt \lambda_{\min}(\rho)$ 的输出，必须不断消耗有限维存储器自身携带的最小本征值/纯度预算！由预算原理（命题 4.1），任何固定维数 $d$ 的存储器在独立制备下的“寿命” $N_d$ 必有限，从而 **$D_{\mathrm{seq}}^{\mathrm{iid},\mathrm{NO}}(n) \to \infty$（$n \to \infty$）！**

**3. 渐近平均存储速率恒等（Theorem 3）**
尽管有限 $n$ 的序列惩罚可以无界发散，但在满足组合与并行封闭性假设的一般资源理论中，按每个输出平摊的**渐近存储速率严格相等**：

$$\lim_{n\to\infty}\frac{\log_2 D_{\mathrm{seq}}(n)}{n} = \lim_{n\to\infty}\frac{\log_2 D_{\mathrm{cmp}}(n)}{n} = R := \inf_{\ell \ge 1}\frac{\log_2 D_{\mathrm{cmp}}(\ell)}{\ell}.$$

直觉极简：将 $n$ 轮序列输出切成若干长度为 $\ell$ 的小段，每段内部用最优联合存储维数 $D_{\mathrm{cmp}}(\ell)$ 一次性准备完，段间不跨用或直接复用，即给出 $\limsup \frac{\log_2 D_{\mathrm{seq}}(n)}{n} \le \frac{\log_2 D_{\mathrm{cmp}}(\ell)}{\ell}$；取 $\ell$ 下确界夹逼立得 $\Delta(n) = o(n)$！

**4. 定常序列协议 $\Longleftrightarrow$ 量子关联催化（Theorem 4）**
若每轮都重复使用**同一个固定允许交互 $\mathcal{E}\colon A C \to B C$**，定义存储器转移信道 $\Lambda(X) := \operatorname{Tr}_B\mathcal{E}(\rho \otimes X)$ 与输出信道 $\Sigma(X) := \operatorname{Tr}_C\mathcal{E}(\rho \otimes X)$。在 $d$ 维存储器上，以下三件事**严格等价**：
1. 存在初态 $\omega_0$ 使前 **$d^2$ 轮**全部成功：$\Sigma(\Lambda^j(\omega_0)) = \sigma$（$j = 0, \dots, d^2 - 1$）；
2. 存在初态 $\omega_0$ 使它**永远成功**：$\Sigma(\Lambda^j(\omega_0)) = \sigma$（$\forall j \ge 0$）；
3. 存在 $d$ 维**关联量子催化剂** $\omega \in \mathcal{D}(\mathcal{H}_C)$ 满足 $\Lambda(\omega) = \omega$ 且 $\Sigma(\omega) = \sigma$！

第 2.4 节的 **Cayley–Hamilton 截断 + Cesàro 平均不动点**正是这一等价性的完整证明（详见自检问题 5）！这把“一台固定硬件能连续吐出多少个合格量子态”的工程寿命问题，一举变成了量子资源理论中的**关联催化判定问题**。

---

## 小结

- **量子信道（CPTP）**：正性不够，必须完全正性（转置反例）；Choi 矩阵 $J(\mathcal{E}) \ge 0$ 且 $\operatorname{Tr}_B J = I_R$、Kraus 和 $\sum K_\alpha^\dagger K_\alpha = I$、Stinespring 扩张三者严格等价。
- **优超与 Rényi 熵**：Hardy–Littlewood–Pólya、Birkhoff–von Neumann 与 Schur–Horn 奠定矩阵基础；**Uhlmann 定理**证明噪声操作/保单位信道转化 $\iff \lambda(\rho)\succeq\lambda(\sigma)$（特推 $\lambda_{\min}(\sigma) \ge \lambda_{\min}(\rho)$）；Rényi 熵家族 $H_\alpha$（$\alpha \ge 0$）均为 Schur 凹且张量可加。
- **量子资源理论（QRT）**：自由态 $\mathcal{F}$、自由操作 $\mathcal{O}$ 与单调量 $F$ 统一涵盖纯度（NO）、能量相干性（EP）与量子热力学（TO）；预算原理给出 $m[F(\sigma)-F(\rho)] \le F(\omega)$。
- **催化与序列态制备**：严格催化（Jonathan–Plenio 4 维例）突破优超偏序；关联催化放松为边缘态还原；结合 $d^2$ 维超算符空间上的 Cayley–Hamilton 定理与 Cesàro 不动点，可完整贯通 `arXiv:2611.14652` 的四大主定理。

---

## 自检问题

**1.** (a) 计算两比特 Bell 态 $\lvert\Phi^+\rangle\langle\Phi^+\rvert$ 在部分转置 $(\mathrm{id}\otimes T)$ 下的 $4\times 4$ 矩阵及全部特征值，说明为何转置是正映射但不是完全正映射；(b) 写出单比特退极化信道 $\mathcal{E}_p(\rho) = (1-p)\rho + p\frac{I}{2}$ 的 Kraus 算符与 Choi 矩阵 $J(\mathcal{E}_p)$，并求出 $\mathcal{E}_p$ 为完全正映射的精确参数范围。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在计算基 $\{\lvert 00\rangle, \lvert 01\rangle, \lvert 10\rangle, \lvert 11\rangle\}$ 下，

$$\lvert\Phi^+\rangle\langle\Phi^+\rvert = \frac{1}{2}\begin{pmatrix} 1 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 1 \end{pmatrix}.$$

部分转置 $\mathrm{id}\otimes T$ 对每个 $2\times 2$ 分块各自转置：两个非零非对角块 $\begin{pmatrix}0&1\\0&0\end{pmatrix}$ 与 $\begin{pmatrix}0&0\\1&0\end{pmatrix}$ 互相转置后交换了位置，得到

$$(\mathrm{id}\otimes T)\bigl(\lvert\Phi^+\rangle\langle\Phi^+\rvert\bigr) = \frac{1}{2}\begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}.$$

中间 $2\times 2$ 子块为 $\frac{1}{2}\sigma_x$，特征值为 $\pm\frac{1}{2}$；其余两个对角元为 $\frac{1}{2}$。故全部特征值为 $\bigl\{\frac{1}{2}, \frac{1}{2}, \frac{1}{2}, -\frac{1}{2}\bigr\}$。出现负特征值 $-\frac{1}{2} \lt 0$，证明 $\mathrm{id}\otimes T$ 不保持半正定性，故 $T$ 不是完全正映射（尽管 $T$ 保持任意单矩阵的特征值从而是正映射）。

**(b)** 利用 Pauli 旋转平均恒等式 $\frac{1}{4}(\rho + X\rho X + Y\rho Y + Z\rho Z) = \frac{\operatorname{Tr}(\rho)}{2} I$，对 $\operatorname{Tr}(\rho) = 1$ 有

$$\mathcal{E}_p(\rho) = (1 - p)\rho + \frac{p}{4}\bigl(\rho + X\rho X + Y\rho Y + Z\rho Z\bigr) = \left(1 - \frac{3p}{4}\right)\rho + \frac{p}{4}X\rho X + \frac{p}{4}Y\rho Y + \frac{p}{4}Z\rho Z.$$

故当 $0 \le p \le \frac{4}{3}$ 时可取 Kraus 算符 $K_0 = \sqrt{1 - \frac{3p}{4}}\,I,\; K_1 = \frac{\sqrt{p}}{2}X,\; K_2 = \frac{\sqrt{p}}{2}Y,\; K_3 = \frac{\sqrt{p}}{2}Z$，显然 $\sum_{\alpha=0}^3 K_\alpha^\dagger K_\alpha = \bigl(1 - \frac{3p}{4} + \frac{3p}{4}\bigr)I = I$。

对于任意线性延拓 $\mathcal{E}_p(M) = (1-p)M + \frac{p}{2}\operatorname{Tr}(M)I$，其 Choi 矩阵（$\lvert\Omega\rangle = \lvert 00\rangle + \lvert 11\rangle$）为

$$J(\mathcal{E}_p) = (1-p)\lvert\Omega\rangle\langle\Omega\rvert + \frac{p}{2} I_4 = \begin{pmatrix} 1 - p/2 & 0 & 0 & 1 - p \\ 0 & p/2 & 0 & 0 \\ 0 & 0 & p/2 & 0 \\ 1 - p & 0 & 0 & 1 - p/2 \end{pmatrix}.$$

因 $\lvert\Omega\rangle\langle\Omega\rvert$ 是秩 $1$ 算符且特征值为 $2$（其余三特征值为 $0$），故 $J(\mathcal{E}_p)$ 的四个特征值为 $2(1-p) + \frac{p}{2} = 2 - \frac{3p}{2}$（重数 $1$）和 $\frac{p}{2}$（重数 $3$）。由 Choi 定理，$J(\mathcal{E}_p) \ge 0$ 当且仅当 $\frac{p}{2} \ge 0$ 且 $2 - \frac{3p}{2} \ge 0$，即精确参数范围 **$0 \le p \le \frac{4}{3}$**！

</details>

**2.** 完整证明 Uhlmann 定理的必要性方向：若同维保单位量子信道 $\mathcal{E}$ 满足 $\mathcal{E}(\rho) = \sigma$，则 $\lambda(\rho) \succeq \lambda(\sigma)$；并由此直接推出 $\lambda_{\min}(\sigma) \ge \lambda_{\min}(\rho)$。

<details markdown="1"><summary>点击显示答案</summary>

将 $\rho$ 与 $\sigma$ 按各自特征值降序谱分解：

$$\rho = \sum_{j=1}^d p_j \lvert\phi_j\rangle\langle\phi_j\rvert, \qquad \sigma = \sum_{i=1}^d q_i \lvert\psi_i\rangle\langle\psi_i\rvert,$$

其中 $p_1 \ge \cdots \ge p_d \ge 0$ 且 $q_1 \ge \cdots \ge q_d \ge 0$，$\{\lvert\phi_j\rangle\}$ 与 $\{\lvert\psi_i\rangle\}$ 分别为 $\mathbb{C}^d$ 的两组标准正交基。定义实矩阵 $D_{ij} := \langle\psi_i\rvert\mathcal{E}(\lvert\phi_j\rangle\langle\phi_j\rvert)\lvert\psi_i\rangle$。

逐条检验 $D$ 是双随机矩阵：
1. **非负性**：因 $\lvert\phi_j\rangle\langle\phi_j\rvert \ge 0$ 且 $\mathcal{E}$ 为正映射，故 $\mathcal{E}(\lvert\phi_j\rangle\langle\phi_j\rvert) \ge 0$，从而 $D_{ij} \ge 0$；
2. **列和为 $1$**（保迹性）：

$$\sum_{i=1}^d D_{ij} = \operatorname{Tr}\!\Bigl[\Bigl(\sum_{i=1}^d \lvert\psi_i\rangle\langle\psi_i\rvert\Bigr)\mathcal{E}(\lvert\phi_j\rangle\langle\phi_j\rvert)\Bigr] = \operatorname{Tr}\!\bigl[\mathcal{E}(\lvert\phi_j\rangle\langle\phi_j\rvert)\bigr] = \operatorname{Tr}\bigl(\lvert\phi_j\rangle\langle\phi_j\rvert\bigr) = 1;$$

3. **行和为 $1$**（保单位性）：

$$\sum_{j=1}^d D_{ij} = \bigl\langle\psi_i\bigr\rvert \mathcal{E}\!\Bigl(\sum_{j=1}^d \lvert\phi_j\rangle\langle\phi_j\rvert\Bigr)\bigl\lvert\psi_i\bigr\rangle = \langle\psi_i\rvert \mathcal{E}(I)\lvert\psi_i\rangle = \langle\psi_i\rvert I\lvert\psi_i\rangle = 1.$$

又因 $q_i = \langle\psi_i\rvert\sigma\lvert\psi_i\rangle = \langle\psi_i\rvert\mathcal{E}(\rho)\lvert\psi_i\rangle = \sum_{j=1}^d D_{ij} p_j$，对任意 $1 \le k \le d$，记 $t_j := \sum_{i=1}^k D_{ij}$。由双随机性知 $0 \le t_j \le \sum_{i=1}^d D_{ij} = 1$ 且 $\sum_{j=1}^d t_j = \sum_{i=1}^k \sum_{j=1}^d D_{ij} = k$。于是：

$$\sum_{i=1}^k q_i - \sum_{j=1}^k p_j = \sum_{j=1}^d t_j p_j - \sum_{j=1}^k p_j = \sum_{j=1}^k (t_j - 1) p_j + \sum_{j=k+1}^d t_j p_j \le \sum_{j=1}^k (t_j - 1) p_k + \sum_{j=k+1}^d t_j p_k = p_k\left(\sum_{j=1}^d t_j - k\right) = 0.$$

（不等号用了：当 $j \le k$ 时 $t_j - 1 \le 0$ 且 $p_j \ge p_k$；当 $j \gt k$ 时 $t_j \ge 0$ 且 $p_j \le p_k$！）当 $k=d$ 时有等号 $\sum q_i = \sum p_j = 1$。故 $\lambda(\rho) \succeq \lambda(\sigma)$ 严格得证！

最后推最小本征值下界：对 $i = d$ 有

$$\lambda_{\min}(\sigma) = q_d = \sum_{j=1}^d D_{dj} p_j \ge \sum_{j=1}^d D_{dj}\, p_d = 1 \cdot p_d = \lambda_{\min}(\rho).$$

</details>

**3.** 对有限维密度矩阵 $\rho$（非零特征值为 $p_1, \dots, p_r \gt 0$，$\sum_{i=1}^r p_i = 1$），验证 Rényi 熵 $H_\alpha(\rho) = \frac{1}{1-\alpha}\ln\sum_{i=1}^r p_i^\alpha$ 满足：(a) $\lim_{\alpha\to 1} H_\alpha(\rho) = S(\rho) = -\sum_{i=1}^r p_i\ln p_i$；(b) $\lim_{\alpha\to+\infty} H_\alpha(\rho) = -\ln\lambda_{\max}(\rho)$；(c) $H_\alpha(\rho)$ 关于 $\alpha \gt 0$ 单调不增。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 当 $\alpha \to 1$ 时分子分母均趋于 $0$（$\ln\sum p_i^1 = \ln 1 = 0$）。使用 L'Hôpital 法则对 $\alpha$ 求导：

$$\lim_{\alpha\to 1}\frac{\ln\sum_{i=1}^r p_i^\alpha}{1 - \alpha} = \lim_{\alpha\to 1}\frac{\frac{\sum_i p_i^\alpha \ln p_i}{\sum_j p_j^\alpha}}{-1} = -\sum_{i=1}^r p_i\ln p_i = S(\rho).$$

**(b)** 记 $p_{\max} = \lambda_{\max}(\rho) \gt 0$，并设其重数为 $m \ge 1$。把 $p_{\max}^\alpha$ 提出对数：

$$H_\alpha(\rho) = \frac{1}{1-\alpha}\left[\alpha\ln p_{\max} + \ln\left(m + \sum_{p_i \lt p_{\max}}\left(\frac{p_i}{p_{\max}}\right)^\alpha\right)\right].$$

当 $\alpha \to +\infty$ 时，括号内第二项趋于 $\ln m$（有限常数），而 $\frac{\alpha}{1-\alpha} \to -1$， $\frac{\ln m}{1-\alpha} \to 0$，故 $\lim_{\alpha\to+\infty} H_\alpha(\rho) = -\ln p_{\max} = -\ln\lambda_{\max}(\rho)$。

**(c)** 对 $\alpha \in (0, 1)\cup(1, \infty)$ 直接求导，并引入辅助概率分布 $r_i(\alpha) := \frac{p_i^\alpha}{\sum_{j=1}^r p_j^\alpha}$（显然 $r_i \gt 0, \sum r_i = 1$）：

$$\frac{\mathrm{d}H_\alpha}{\mathrm{d}\alpha} = \frac{(1-\alpha)\sum_i r_i\ln p_i + \ln\sum_j p_j^\alpha}{(1-\alpha)^2}.$$

注意到 $\ln\frac{p_i^\alpha}{r_i} = \ln\sum_j p_j^\alpha$，对 $r$ 求期望得 $\ln\sum_j p_j^\alpha = \sum_i r_i(\alpha\ln p_i - \ln r_i)$。代回分子，含 $\alpha\ln p_i$ 的项精确相消：

$$\frac{\mathrm{d}H_\alpha}{\mathrm{d}\alpha} = \frac{\sum_i r_i(\ln p_i - \ln r_i)}{(1-\alpha)^2} = -\frac{1}{(1-\alpha)^2}\sum_{i=1}^r r_i\ln\frac{r_i}{p_i} = -\frac{D_{\mathrm{KL}}\bigl(r(\alpha)\Vert p\bigr)}{(1-\alpha)^2} \le 0$$

（最后一步是 KL 散度 / 相对熵非负性 $D_{\mathrm{KL}}(r\Vert p) \ge 0$，来自 $\ln t \le t - 1$！）。结合 $\alpha = 1$ 处的连续性，故 $H_\alpha(\rho)$ 在整个 $(0, +\infty)$ 上单调不增（且仅当非零谱全相等时为常数）。

</details>

**4.** 对 4 维概率分布 $q = (0.5, 0.25, 0.25, 0)$ 与 $p = (0.4, 0.4, 0.1, 0.1)$：(a) 证明两者在优超偏序下不可比较（故噪声操作下既不能 $q \to p$ 也不能 $p \to q$）；(b) 引入二维催化剂 $c = (0.6, 0.4)$，逐项计算并验证 $q \otimes c \succeq p \otimes c$ 严格成立；(c) 计算两态的 Shannon 熵 $H_1$ 与碰撞熵 $H_2$，检查是否与催化转化方向 $q \to p$ 相容。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 两者均已降序排列且分量和为 $1$：
- $q$ 的部分和：$S_1(q) = 0.50,\; S_2(q) = 0.75,\; S_3(q) = 1.00,\; S_4(q) = 1.00$；
- $p$ 的部分和：$S_1(p) = 0.40,\; S_2(p) = 0.80,\; S_3(p) = 0.90,\; S_4(p) = 1.00$。

因 $S_1(q) = 0.50 \gt 0.40 = S_1(p)$ 故 $p \not\succeq q$；因 $S_2(q) = 0.75 \lt 0.80 = S_2(p)$ 故 $q \not\succeq p$。两者不可比较，由 Uhlmann 定理在 NO 下不能直接互化。

**(b)** 乘出 $8$ 个分量并降序排列：
- $q \otimes c = (0.30, 0.20, 0.15, 0.10, 0.15, 0.10, 0, 0) \xrightarrow{\text{降序}} (0.30, 0.20, 0.15, 0.15, 0.10, 0.10, 0, 0)$；
- $p \otimes c = (0.24, 0.16, 0.24, 0.16, 0.06, 0.04, 0.06, 0.04) \xrightarrow{\text{降序}} (0.24, 0.24, 0.16, 0.16, 0.06, 0.06, 0.04, 0.04)$。

逐项核对部分和（差值 $\Delta_k = S_k(q\otimes c) - S_k(p\otimes c)$）：
- $k=1$：$0.30 - 0.24 = +0.06 \ge 0$；
- $k=2$：$0.50 - 0.48 = +0.02 \ge 0$；
- $k=3$：$0.65 - 0.64 = +0.01 \ge 0$；
- $k=4$：$0.80 - 0.80 = 0 \ge 0$；
- $k=5$：$0.90 - 0.86 = +0.04 \ge 0$；
- $k=6$：$1.00 - 0.92 = +0.08 \ge 0$；
- $k=7$：$1.00 - 0.96 = +0.04 \ge 0$；
- $k=8$：$1.00 - 1.00 = 0$。

全部非负且总和相等，故 $q \otimes c \succeq p \otimes c$ 严格成立！

**(c)** 因为 Rényi 熵可加且单调，$q \otimes c \succeq p \otimes c \implies H_\alpha(q) + H_\alpha(c) \le H_\alpha(p) + H_\alpha(c) \implies H_\alpha(q) \le H_\alpha(p)$。实际数值检验（取自然对数）：
- $H_1(q) = -0.5\ln 0.5 - 0.5\ln 0.25 = 1.5\ln 2 \approx 1.0397$；
- $H_1(p) = -0.8\ln 0.4 - 0.2\ln 0.1 \approx 0.7330 + 0.4605 = 1.1935 \gt H_1(q)$ ✓；
- $H_2(q) = -\ln(0.5^2 + 0.25^2 + 0.25^2) = -\ln 0.375 \approx 0.9808$；
- $H_2(p) = -\ln(0.4^2 + 0.4^2 + 0.1^2 + 0.1^2) = -\ln 0.34 \approx 1.0788 \gt H_2(q)$ ✓。

全部与 $q \to p$ 的催化转化方向完全相容！（注：$H_0(q) = \ln 3 \lt \ln 4 = H_0(p)$ 与 $H_\infty(q) = \ln 2 \lt \ln 2.5 = H_\infty(p)$ 亦全部严格成立！）

</details>

**5.** 完整证明 Li & Lipka-Bartosik（2026）定理 4 的核心链条：设 $d$ 维量子存储器 $C$ 上有固定 CPTP 交互 $\mathcal{E}\colon A C \to B C$，诱导存储器转移信道 $\Lambda(X) = \operatorname{Tr}_B\mathcal{E}(\rho\otimes X)$ 与输出信道 $\Sigma(X) = \operatorname{Tr}_C\mathcal{E}(\rho\otimes X)$。证明：若存在初态 $\omega_0 \in \mathcal{D}(\mathcal{H}_C)$ 使得 $\Sigma(\Lambda^j(\omega_0)) = \sigma$ 对 $j = 0, 1, \dots, d^2 - 1$ 成立，则 (a) 该等式对一切 $j \ge 0$ 成立；(b) 必存在 $d$ 维关联催化剂 $\omega \in \mathcal{D}(\mathcal{H}_C)$ 同时满足 $\Lambda(\omega) = \omega$ 与 $\Sigma(\omega) = \sigma$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 注意算符空间 $\mathcal{B}(\mathcal{H}_C)$ 是复数域上维数为 $d^2$ 的有限维线性空间，而 $\Lambda$ 是其上的线性变换。设 $\Lambda$ 的特征多项式为

$$\chi_\Lambda(x) = x^{d^2} + \sum_{r=0}^{d^2-1} c_r x^r.$$

由 Cayley–Hamilton 定理，$\chi_\Lambda(\Lambda) = 0$，即

$$\Lambda^{d^2} = -\sum_{r=0}^{d^2-1} c_r \Lambda^r.$$

先确定系数之和：将上式作用在任意密度矩阵 $\omega_0$（$\operatorname{Tr}\omega_0 = 1$）上并两边取迹。由于 $\Lambda$ 保迹，对一切 $k \ge 0$ 均有 $\operatorname{Tr}(\Lambda^k(\omega_0)) = \operatorname{Tr}(\omega_0) = 1$，因此：

$$1 = \operatorname{Tr}\bigl(\Lambda^{d^2}(\omega_0)\bigr) = -\sum_{r=0}^{d^2-1} c_r \operatorname{Tr}\bigl(\Lambda^r(\omega_0)\bigr) = -\sum_{r=0}^{d^2-1} c_r.$$

（等价地，因 $\Lambda^*(I) = I$，$1$ 必是 $\Lambda$ 的特征值，故 $\chi_\Lambda(1) = 0 \implies -\sum_{r=0}^{d^2-1} c_r = 1$。）

现对 $j$ 作强数学归纳：基础情形 $0 \le j \le d^2 - 1$ 已由题设给出。设 $j \ge d^2$，且假设对一切 $0 \le k \lt j$ 已有 $\Sigma(\Lambda^k(\omega_0)) = \sigma$。将 $\Lambda^j = \Lambda^{j-d^2}\Lambda^{d^2}$ 代入：

$$\Sigma\bigl(\Lambda^j(\omega_0)\bigr) = \Sigma\!\left(-\sum_{r=0}^{d^2-1} c_r \Lambda^{j-d^2+r}(\omega_0)\right) = -\sum_{r=0}^{d^2-1} c_r\,\Sigma\bigl(\Lambda^{j-d^2+r}(\omega_0)\bigr).$$

由于 $0 \le j - d^2 + r \le j - 1 \lt j$，归纳假设使每一项里的 $\Sigma(\Lambda^{j-d^2+r}(\omega_0))$ 都等于 $\sigma$！于是

$$\Sigma\bigl(\Lambda^j(\omega_0)\bigr) = \left(-\sum_{r=0}^{d^2-1} c_r\right)\sigma = 1 \cdot \sigma = \sigma.$$

归纳完成，等式对一切 $j \ge 0$ 成立！

**(b)** 对每个正整数 $N \ge 1$，构造 Cesàro 平均态：

$$\bar{\omega}_N := \frac{1}{N}\sum_{j=0}^{N-1} \Lambda^j(\omega_0).$$

因 $\Lambda^j(\omega_0) \in \mathcal{D}(\mathcal{H}_C)$ 且 $\mathcal{D}(\mathcal{H}_C)$ 是有限维空间中的紧凸集，故 $\bar{\omega}_N \in \mathcal{D}(\mathcal{H}_C)$ 必存在收敛子列 $\bar{\omega}_{N_k} \to \omega \in \mathcal{D}(\mathcal{H}_C)$。

1. **验证不动点**：由伸缩和与 CPTP 迹范数压缩性 $\lVert\Lambda^N(\omega_0)\rVert_1 = 1$，

$$\bigl\lVert \Lambda(\bar{\omega}_{N_k}) - \bar{\omega}_{N_k}\bigr\rVert_1 = \frac{1}{N_k}\bigl\lVert \Lambda^{N_k}(\omega_0) - \omega_0\bigr\rVert_1 \le \frac{2}{N_k} \xrightarrow{\ k \to \infty\ } 0,$$

由线性算符连续性得 $\Lambda(\omega) = \omega$。

2. **验证输出态**：由 (a) 与 $\Sigma$ 线性性，对每个 $N$ 都有

$$\Sigma(\bar{\omega}_N) = \frac{1}{N}\sum_{j=0}^{N-1}\Sigma\bigl(\Lambda^j(\omega_0)\bigr) = \frac{1}{N}\sum_{j=0}^{N-1}\sigma = \sigma.$$

取子列极限 $k \to \infty$，由 $\Sigma$ 连续性得 $\Sigma(\omega) = \sigma$！因此 $\omega$ 正是满足 $\operatorname{Tr}_B\mathcal{E}(\rho\otimes\omega) = \omega$ 且 $\operatorname{Tr}_C\mathcal{E}(\rho\otimes\omega) = \sigma$ 的 $d$ 维关联量子催化剂。

</details>

---

## 参考

- M. A. Nielsen & I. L. Chuang, *Quantum Computation and Quantum Information* (10th Anniv. Ed., Cambridge, 2010), Ch. 8（CPTP、Kraus、Stinespring 与量子信道）& §12.5（优超）.
- J. Watrous, *The Theory of Quantum Information* (Cambridge, 2018), Ch. 2（Choi–Kraus–Stinespring）& Ch. 4（优超与保单位信道）.
- A. W. Marshall, I. Olkin & B. C. Arnold, *Inequalities: Theory of Majorization and Its Applications* (2nd Ed., Springer, 2011).
- E. Chitambar & G. Gour, *Quantum resource theories*, Rev. Mod. Phys. 91, 025001 (2019), [arXiv:1806.06107](https://arxiv.org/abs/1806.06107).
- P. Lipka-Bartosik, H. Wilming & N. H. Y. Ng, *Catalysis in quantum information theory*, Rev. Mod. Phys. 96, 025005 (2024), [arXiv:2306.00798](https://arxiv.org/abs/2306.00798).
- J. Li & P. Lipka-Bartosik, *The memory cost of sequential quantum state preparation*, [arXiv:2611.14652](https://arxiv.org/abs/2611.14652) (2026).
