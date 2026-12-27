# 四维流形奇异世界：怪异 $\mathbb{R}^4$、Donaldson 理论与 Seiberg–Witten 方程

> **路线图位置**：拓扑学 · 第三部分（低维流形拓扑与几何）· 第 10 章
> **前置知识**：[第 3 章 同调与上同调](./03-homology-and-cohomology.md)、[第 5 章 纤维丛与 BPST 瞬子](./05-fiber-bundles-connections-gauge.md)、[第 6 章 示性类与指标定理](./06-characteristic-classes-chern-weil.md)、[第 9 章 三维流形几何化](./09-three-manifolds-geometrization-ricci-flow.md)、[弦论与扭量第 4 章（Ward/ADHM）](../../string-twistor/docs/04-ward-correspondence-nonlinear-graviton.md)。
> **学习目标**：透彻理解为何唯独四维“既太大又太小”（**有限表示群同构不可判定性**与 **Whitney 技巧在 $2+2=4$ 失效**）；掌握单连通四维流形的灵魂——**相交形式 $Q_X$** 与 **$E_8$ 矩阵**；走通 **Freedman 定理（Casson 柄）** 与 **Donaldson 对角化定理（$\mathrm{SU}(2)$ 瞬子 5 维模空间 $\mathcal{M}_1$ + Uhlenbeck 紧化 + $\mathbb{CP}^2$ 锥奇点配边）** 的世纪碰撞如何生出**怪异 $\mathbb{R}^4$**；并理解 **Seiberg–Witten 方程**如何用阿贝尔 $\mathrm{U}(1)$ 磁单极子实现降维打击！

---

## 1. 一句话总结

**在所有维数中，四维空间是最荒诞也最迷人的孤岛：它大到能装下等价停机问题的任意基本群，又小到让消除交点的 Whitney 技巧在 $2+2=4$ 处彻底卡死——1980 年代，Freedman 的拓扑柔软性（$E_8$ 流形）与 Donaldson 从杨–米尔斯瞬子引爆的光滑刚性（正定相交形式必对角化）迎头相撞，炸出了全宇宙独一份的“怪异 $\mathbb{R}^4$”，并开启了物理反哺纯数学的黄金时代！**

---

## 2. 为什么唯独四维“彻底失控”？

在[第 8–9 章](./09-three-manifolds-geometrization-ricci-flow.md)中我们看到 2D 和 3D 都有宏伟的几何分类；而更令人意外的是，**维数 $n \ge 5$ 的流形反而比 4D 更容易分类**（高维庞加莱猜想早在 1961 年就被 Smale 率先攻克！）。四维卡在了“既太大、又太小”的致命夹缝里：

### 2.1 第一道绝壁：基本群的算法不可判定性

对于任意一个有限表示群 $G = \langle g_1, \dots, g_r \mid w_1 = 1, \dots, w_s = 1 \rangle$，只需取 $r$ 个 $S^1\times S^3$ 做连通和（给出自由群 $F_r$），再沿着代表关系词 $w_j$ 的圆周做 $s$ 次**二维割补手术（surgery）**，就能轻而易举构造出一个光滑闭可定向**四维流形 $M^4$** 使得 **$\pi_1(M^4) \cong G$**！

然而，数理逻辑里的 **Adyan–Rabin 定理（1955–1958）** 严格证明：判定两个有限表示群是否同构（甚至判定一个有限表示群是否平凡 $G \stackrel{?}{=} \{1\}$！）是**算法不可判定的（等价于图灵停机问题！）**。因此，从逻辑上讲，**人类永远不可能写出一个通用算法来完备分类所有闭四维流形！**

### 2.2 第二道绝壁：Whitney 技巧在 $2 + 2 = 4$ 处失效

高维流形（$n \ge 5$）能被代数拓扑和割补理论（surgery）征服，全靠一把核心手术刀——**Whitney 技巧（Whitney trick）**：想消除两个子流形之间一对符号相反（$+1$ 与 $-1$）的多余交点，只需拉出一条由两个弧段围成的**二维 Whitney 圆盘 $D^2$**，顺着圆盘把交点滑掉！
- **在 $n \ge 5$ 维**：一个 $2$ 维圆盘在 $n$ 维空间里泛指地**既不自交、也不撞上原二维曲面**，因为 **$2 + 2 \lt 5$**！所有多余交点被一扫而空，$h$-配边定理与割补分类全线畅通！
- **在 $n = 4$ 维**：**$2 + 2 = 4$ 的诅咒降临！** 两个二维圆盘在四维空间里泛指地会撞出一串**新的孤立交点**！为了消掉新交点又要搭新圆盘，陷入**无穷死循环**！

### 2.3 全维度拓扑难度全景总表

| 维度 | 分类武器 | 代表定理 | $\mathbb{R}^n$ 的光滑结构个数 |
| --- | --- | --- | --- |
| **$n = 2$** | 复分析、单值化 | 曲面分类、Koebe–Poincaré | **$1$（唯一）** |
| **$n = 3$** | 几何化、Ricci 流 | Thurston 几何化、Perelman 庞加莱 | **$1$（唯一）** |
| **$n = 4$** | **Yang–Mills 瞬子 / Seiberg–Witten** | **Freedman、Donaldson（光滑分类仍开放！）** | **$\mathfrak{c}$（不可数无穷多个！）** |
| **$n \ge 5$** | Whitney 技巧、$h$-配边、割补理论 | Smale 高维庞加莱、Novikov 割补 | **$1$（唯一）** |

---

## 3. 相交形式 $Q_X$ 与 Freedman 定理（1982）

为了绕开不可判定的基本群，先聚焦在**单连通**（$\pi_1(X) = \{1\}$）的闭定向四维流形 $X$ 上。此时 $H_1(X) = H_3(X) = 0$，全部代数拓扑信息几乎都浓缩在一个整数对称双线性型里——**相交形式（intersection form）**：

$$\boxed{\;Q_X\colon H^2(X, \mathbb{Z}) \times H^2(X, \mathbb{Z}) \longrightarrow \mathbb{Z}, \qquad Q_X(\alpha, \beta) := \langle \alpha \smile \beta,\, [X] \rangle = \int_X \alpha \wedge \beta.\;}$$

（几何直觉：取 $\alpha, \beta$ 的 Poincaré 对偶闭二维曲面 $A, B \subset X$，因 $2 + 2 = 4$，$A$ 和 $B$ 横截相交于有限个带符号的点，$Q_X(\alpha, \beta)$ 正是这些交点的代数重数之和！）

由 Poincaré 对偶定理，$Q_X$ 必是**幺模矩阵（$\det Q_X = \pm 1$）**。如果所有对角元 $Q_X(\alpha,\alpha)$ 都是偶数，称 $Q_X$ 为**偶型（even）**（等价于 $X$ 是 Spin 流形！），否则称为**奇型（odd）**。

**四大经典例子**：
- $Q_{S^4}$：空矩阵（$b_2 = 0$）；
- $Q_{\mathbb{CP}^2} = (+1)$，$Q_{\overline{\mathbb{CP}^2}} = (-1)$（奇型；两份 $\mathbb{CP}^1$ 直线必相交 $1$ 点！）；
- $Q_{S^2 \times S^2} = H := \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$（偶型，符号差 $\sigma = 0$！）；
- **$E_8$ 矩阵**（著名的正定、偶、幺模 $8\times 8$ Cartan 矩阵！）：

$$E_8 = \begin{pmatrix} 2 & -1 & 0 & 0 & 0 & 0 & 0 & 0 \\ -1 & 2 & -1 & 0 & 0 & 0 & 0 & 0 \\ 0 & -1 & 2 & -1 & 0 & 0 & 0 & 0 \\ 0 & 0 & -1 & 2 & -1 & 0 & 0 & 0 \\ 0 & 0 & 0 & -1 & 2 & -1 & 0 & -1 \\ 0 & 0 & 0 & 0 & -1 & 2 & -1 & 0 \\ 0 & 0 & 0 & 0 & 0 & -1 & 2 & 0 \\ 0 & 0 & 0 & 0 & -1 & 0 & 0 & 2 \end{pmatrix}, \qquad \det E_8 = 1, \quad \sigma(E_8) = +8!$$

（注：正定矩阵在 $\mathbb{Z}$ 上**绝不可对角化**！因为若同构于 $\operatorname{diag}(1,\dots,1)$，它必须含长度为 $1$ 的向量，而偶型矩阵满足 $x^T E_8 x \in 2\mathbb{Z}$，**永远取不到 $1$！**）

**Freedman 定理（1982，获 1986 年菲尔兹奖）**：Michael Freedman 用无穷嵌套的 **Casson 柄（Casson handles）** 强行绕开了 Whitney 技巧失效，证明了**拓扑四维流形异常柔软！**
1. **任意**整数对称幺模矩阵 $Q$ 都实现为某个闭单连通**拓扑**四维流形的相交形式！（特别是存在 **$E_8$ 拓扑四维流形**！）
2. 特别地取 $Q = \emptyset$：**四维拓扑庞加莱猜想成立**——任何同伦等价于 $S^4$ 的拓扑四维流形必**同胚**于 $S^4$！

（注意 Casson 柄是无穷次构造的连续同胚，它**彻底抛弃了微分光滑结构**！）

---

## 4. Donaldson 对角化定理（1983）：用杨–米尔斯瞬子引爆光滑拓扑！

Freedman 刚宣布完拓扑分类，仅仅一年后，**Simon Donaldson（1983，同样获 1986 年菲尔兹奖）** 就把理论物理里的 **Yang–Mills 规范场与 BPST 瞬子**（[第 5–6 章](./05-fiber-bundles-connections-gauge.md)）砸进了纯四维拓扑学，发现**光滑四维流形竟然硬得像钻石！**

**定理（Donaldson 对角化定理，1983）**：设 $X$ 是一个闭、单连通、**光滑**定向四维流形。如果它的相交形式 $Q_X$ 是**正定的**（即 $\sigma(X) = b_2(X)$），那么 $Q_X$ 在整数环 $\mathbb{Z}$ 上**必定能对角化为单位矩阵**！

$$\boxed{\;Q_X \;\cong_{\mathbb{Z}}\; \operatorname{diag}(1, 1, \dots, 1) \qquad \big(\text{即同伦/同胚于 } \#_r\,\mathbb{CP}^2\big)!}$$

### 4.1 为何偏偏是四维 Yang–Mills 方程？

回忆[第 5 章](./05-fiber-bundles-connections-gauge.md)：在 $n$ 维黎曼流形上，Hodge 星算子映 $\star\colon \Omega^k \to \Omega^{n-k}$。Yang–Mills 场强 $F$ 是 **2-形式**！**唯独在 $n = 4$ 维时 $4 - 2 = 2$**，Hodge 星才把 2-形式映回自己（而且还是**共形不变**的！），诞生出一阶椭圆 **反自对偶（ASD）瞬子方程**：

$$\star F = -F.$$

### 4.2 用五维瞬子模空间给四维流形“搭桥”（完整几何链！）

在光滑正定四维流形 $X$ 上选定一个拓扑荷 $k = 1$ 的 $\mathrm{SU}(2)$ 主丛 $P \to X$，把所有 ASD 联络模去规范变换，形成**瞬子模空间 $\mathcal{M}_1$**。按以下 4 步搭建一座惊天动地的 **5 维光滑配边桥**：

**1. 算出维数 = 5**
由 **Atiyah–Singer 指标定理**（[第 6 章](./06-characteristic-classes-chern-weil.md)），对荷为 $k$ 的 $\mathrm{SU}(2)$ ASD 联络，模空间期望维数是 $8k - 3(1 - b_1 + b_2^+)$！因 $X$ 单连通（$b_1 = 0$）且**负定/正定选取使 $b_2^+ = 0$**（注：取反定向使 $Q_X$ 负定时 $b_2^+ = 0$；或者选 SD 方程使 $b_2^- = 0$，逻辑完全对称！），代入 $k = 1$ 得：

$$\dim \mathcal{M}_1 = 8(1) - 3(1 - 0 + 0) = \mathbf{5}!$$

（物理直觉极其清晰：$4$ 个瞬子气泡中心坐标 $x_0 \in X$ + $1$ 个气泡半径 $\rho \gt 0$ = **$5$ 维！**）

**2. 外边界（半径 $\rho \to 0$）恰好就是原流形 $X$ 本身！**
当气泡半径 $\rho \to 0$ 时，瞬子能量像 $\delta$-函数一样全部集中在某个点 $x_0 \in X$ 上！由 **Uhlenbeck 紧性定理**（证明模空间只有这一种逃逸方式！）与 **Taubes 粘合定理**（证明在每一点 $x_0$ 附近都能把 [第 5 章](./05-fiber-bundles-connections-gauge.md) 的 BPST 瞬子平滑贴上去！），模空间 $\mathcal{M}_1$ 在紧化后的**外领口精确微分同胚于 $X \times (0, \varepsilon)$——边界就是 $X$！**

**3. 内部孤立奇点（可约 $\mathrm{U}(1)$ 联络）= $\mathbb{CP}^2$ 锥！**
某些特殊联络会退化成**可约联络（reducible connection）**：结构群从 $\mathrm{SU}(2)$ 约化为 $\mathrm{U}(1)$（即主丛分裂为 $L \oplus L^{-1}$，联络变成普通电磁场！）。
- 此类奇点共有多少个？算拓扑荷 $c_2(L\oplus L^{-1}) = -c_1(L)^2 = 1 \iff$ **$Q_X(e, e) = -1$**（负定约定下）！每对互反整类 $\{e, -e\}$ 精确给出一个孤立奇点！设总对数为 **$m$**。
- 每个奇点附近的稳定子是 $\mathrm{U}(1) \cong S^1$，作用在复 $3$ 维法空间 $\mathbb{C}^3$ 上，商空间 $\mathbb{C}^3 / S^1$ 恰好是一个以 **$\mathbb{CP}^2 = S^5 / S^1$ 为底的锥（cone over $\mathbb{CP}^2$）**！

**4. 切掉 $m$ 个锥顶 $\implies$ 5 维光滑配边锁定对角化！**
把 $m$ 个奇点周围的小锥体全挖掉，得到一个**紧致、有边、光滑定向的 5 维流形 $W^5$**，它的边界恰为：

$$\partial W^5 = X \;\sqcup\; \bigsqcup_{j=1}^m \big(\pm\mathbb{CP}^2\big)!$$

（即 $X$ 与 $m$ 个带定向的 $\mathbb{CP}^2$ **光滑配边**！）再经一番漂亮的整数格代数（利用“正定负定配对必含足够多 $\pm 1$ 向量”），证明 $m$ 个 $\pm e_j$ 恰好组成 $H^2(X,\mathbb{Z})$ 的一组正交规范基，即 **$Q_X \cong \operatorname{diag}(1, 1, \dots, 1)$！**

---

## 5. 世纪碰撞：怪异 $\mathbb{R}^4$ 与 Seiberg–Witten 方程

### 5.1 怪异 $\mathbb{R}^4$ 的诞生！

把 **Freedman 定理（1982）** 与 **Donaldson 定理（1983）** 拍在同一张桌子上，立刻炸出两声惊雷：

1. **$E_8$ 拓扑流形不可光滑化**：$E_8$ 是正定幺模矩阵却**不可对角化**！故 Freedman 造出的 $E_8$ 四维流形**绝不存在任何光滑结构**！（对比光滑 Spin 流形需满足 Rokhlin 定理 $16 \mid \sigma$，而 $\sigma(E_8) = 8$；Donaldson 甚至不需要 Spin 条件！）
2. **怪异 $\mathbb{R}^4$（Exotic $\mathbb{R}^4$）**：把光滑代数曲面 K3（其相交形式为 $(-E_8)^{\oplus 2} \oplus H^{\oplus 3}$）用 Freedman 拓扑手术切开，隔离出一块带 $S^3$ 边界的拓扑 $E_8$！因为 $E_8$ 不可光滑化，所以**K3 中绝不存在一个光滑嵌入的 $S^3$ 能把那块边界圈出来**——于是那个拓扑上等价于普通开球 $\mathbb{R}^4$ 的开子集，**虽然与标准 $\mathbb{R}^4$ 同胚，却绝对不与标准 $\mathbb{R}^4$ 微分同胚！**

- 这种“含有一个不能被任何光滑 $S^3$ 包裹的紧子集”的怪物叫**大怪异 $\mathbb{R}^4$**（随后 Taubes 证明 $\mathbb{R}^4$ 拥有**不可数无穷多个**互不微分同胚的光滑结构！）；
- 而全人类最后一个未解的庞加莱猜想——**四维光滑庞加莱猜想（是否存在怪异 $S^4$？）**——至今依然悬而未决！

### 5.2 1994 年降维打击：Seiberg–Witten 方程

Donaldson 理论威力滔天，但因为处理的是**非阿贝尔 $\mathrm{SU}(2)$** 规范场，要与 Uhlenbeck 气泡紧化搏斗几百页！1994 年，**Nathan Seiberg 与 Edward Witten** 从四维 $\mathcal{N}=2$ 超对称 Yang–Mills 的强弱对偶（[弦论第 2 章](../../string-twistor/docs/02-supersymmetry-high-dim-spinors.md)）中提取出一套神奇的**阿贝尔 $\mathrm{U}(1)$ 磁单极子方程**——**Seiberg–Witten 方程**：

$$\boxed{\;\slashed{D}_A\,\psi = 0, \qquad F_A^+ = q(\psi),\;}$$

其中 $A$ 是普通 **$\mathrm{U}(1)$ 电磁联络**，$\psi$ 是一个手性 $\mathrm{Spin}^c$ 旋量，$F_A^+ = \frac{1}{2}(F_A + \star F_A)$ 是自对偶场强，$q(\psi)$ 是旋量的二次型！

**奇迹降临**：利用 Weitzenböck–Lichnerowicz 公式（$\slashed{D}_A^2 = \nabla_A^*\nabla_A + \frac{R}{4} + \frac{1}{2}F_A^+$），可以直接导出旋量振幅 $\lvert\psi\rvert^2$ 的**先验逐点上界 $\lvert\psi\rvert^2 \le \max(0, -R)$！** 因此 **Seiberg–Witten 模空间天生紧致（绝无任何 Uhlenbeck 气泡！）**——原本 Donaldson 理论里耗时十几年、长达数百页的定理（包括对角化定理与 Thom 猜想！），用 Seiberg–Witten 方程只需**几页纸**就全部秒杀！

---

## 小结

- **四维为何失控**：有限表示群同构**不可判定**（等价停机问题）堵死一般分类；**Whitney 技巧在 $2+2=4$ 失效**堵死高维割补手术。
- **拓扑 vs 光滑的撕裂**：Freedman（Casson 柄）实现一切幺模相交形式（如 $E_8$ 拓扑流形与 4D 拓扑庞加莱）；Donaldson（$\mathrm{SU}(2)$ ASD 瞬子 5 维模空间配边）强制正定光滑 $Q_X$ 必在 $\mathbb{Z}$ 上对角化！
- **怪异 $\mathbb{R}^4$ 与光滑庞加莱**：两者碰撞立即证明 $E_8$ 无光滑结构并生出不可数多个**怪异 $\mathbb{R}^4$**；四维光滑庞加莱猜想（怪异 $S^4$）至今开放！
- **Seiberg–Witten 革命**：以阿贝尔 $\mathrm{U}(1)$ 磁单极子方程 $\slashed{D}_A\psi=0, F_A^+=q(\psi)$ 取代非阿贝尔瞬子，模空间自动紧致，数页重写全部四维光滑拓扑。

---

## 自检问题

1. **直接证明 $E_8$ 矩阵是正定、偶型、幺模的，且*绝对不可能*在整数环 $\mathbb{Z}$ 上对角化为 $\operatorname{diag}(1,\dots,1)$！**

<details markdown="1">
<summary>点击显示答案</summary>

1. **偶型**：$E_8$ 是对称矩阵，且对角线全为偶数 $2$！对任意整向量 $x \in \mathbb{Z}^8$：

$$x^T E_8 x = \sum_{i=1}^8 2 x_i^2 + 2 \sum_{i\lt j} (E_8)_{ij} x_i x_j \equiv 0 \pmod 2!$$

故 $x^T E_8 x$ **恒为偶数**！
2. **不可能 $\mathbb{Z}$-对角化为 $I_8$**：如果存在 $P \in \mathrm{GL}(8,\mathbb{Z})$ 使 $P^T E_8 P = I_8$，取 $P$ 的第一列向量 $v$，将满足 $v^T E_8 v = 1$（奇数！）——与偶型直接矛盾！
3. **正定与幺模（$\det E_8 = 1$）**：按标准 Dynkin 图递推计算 $A_n$ 主子式 $\det(A_n) = n + 1$（依次为 $2, 3, 4, 5, 6, 7, 8$，全正！）。对于最后的 $E_8$ 节点（连接在长链第 $5$ 个节点上，删掉它后分成 $A_4$ 与 $A_2$）：由 Laplace 展开得

$$\det(E_8) = 2\,\det(A_7) - \det(A_4)\,\det(A_2) = 2(8) - (5)(3) = 16 - 15 = \mathbf{1}!$$

（顺序主子式全为正：$2, 3, 4, 5, 6, 7, 8, 1$，由 Sylvester 判据知 **$E_8$ 严格正定**！）

</details>

2. **用 $E_8$ 的相交形式检查为什么 $S^2\times S^2$ 与 $\mathbb{CP}^2 \# \overline{\mathbb{CP}^2}$ 的相交形式虽然都是 $\mathbb{Z}$-幺模且 $\sigma = 0$，却彼此*不等价*！**

<details markdown="1">
<summary>点击显示答案</summary>

分别写出两者的相交形式：
- $Q_{S^2\times S^2} = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$：对任意 $(x, y) \in \mathbb{Z}^2$，二次型 $2xy$ **恒为偶数**（**偶型**）！
- $Q_{\mathbb{CP}^2 \# \overline{\mathbb{CP}^2}} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$：取 $(1, 0)$ 得 $1^2 - 0^2 = \mathbf{1}$（**奇型**）！

因为 $\mathbb{Z}$-合同变换 $P^T Q P$ 绝不改变“偶型 / 奇型”这一奇偶性，所以两者在 $\mathbb{Z}$ 上**绝不等价**！（顺带一提：$S^2\times S^2$ 是 Spin 流形，而 $\mathbb{CP}^2\#\overline{\mathbb{CP}^2}$ 是非 Spin 的——两者甚至连同伦等价都不是！）

</details>

3. **在 Donaldson 理论的 5 维瞬子模空间 $\mathcal{M}_1$ 中，为什么可约 $\mathrm{U}(1)$ 联络 $P = L \oplus L^{-1}$ 处的局部奇点是一个以 $\mathbb{CP}^2$ 为底的锥（cone over $\mathbb{CP}^2$），而且要求 $c_1(L)^2 = -1$？**

<details markdown="1">
<summary>点击显示答案</summary>

1. **为什么要求 $c_1(L)^2 = -1$？** 主丛 $P$ 的拓扑荷是 $k = \int_X c_2(P) = 1$。当 $P$ 约化为复线丛直和 $E = L \oplus L^{-1}$ 时，套用 Whitney 乘积公式（[第 6 章](./06-characteristic-classes-chern-weil.md)）：

$$c(L \oplus L^{-1}) = \big(1 + c_1(L)\big)\big(1 - c_1(L)\big) = 1 - c_1(L)^2 \implies c_2(E) = -c_1(L)^2!$$

积分得 $1 = -\int_X c_1(L)^2 = -Q_X\big(c_1(L), c_1(L)\big)$，即 **$Q_X(e, e) = -1$**（负定约定下的单位向量！注意 $L$ 与 $L^{-1}$ 互换给出同一 $\mathrm{SU}(2)$ 分裂，故每对 $\{e, -e\}$ 计 $1$ 个奇点！）。

2. **为什么是 $\mathbb{CP}^2$ 锥？** 对于一般不可约联络，规范变换群的稳定子是中心 $\{\pm I\}$（商去后不起作用）；而可约联络拥有额外的 **$\mathrm{U}(1) \cong S^1$** 稳定子！它非平凡地作用在模空间的局部切空间（由指标定理算得复维数为 $3$，即 $\mathbb{C}^3 \cong \mathbb{R}^6$）上，作用为标量相位 $e^{i\theta}\cdot(z_1, z_2, z_3)$！商去 $S^1$ 后（按半径分层）：

$$\mathbb{C}^3 / S^1 = \big\{(0)\big\} \cup \mathbb{R}_{\gt 0} \times \big(S^5 / S^1\big) = \operatorname{Cone}\big(\mathbb{CP}^2\big)!$$

（注意维数精确吻合：$\dim_{\mathbb{R}} \operatorname{Cone}(\mathbb{CP}^2) = 1 + 4 = \mathbf{5} = \dim\mathcal{M}_1$！）

</details>

4. **验证 Donaldson 理论里的“配边计数”如何迫使最小例子 $X$（假设负定且 $b_2(X) = 2$，若 $Q_X$ 满足有 $m$ 对 $\{e, -e\}$ 使 $Q_X(e,e)=-1$）满足 $m \ge b_2$——如果 $m = 0$ 会导出什么荒谬结果？**

<details markdown="1">
<summary>点击显示答案</summary>

假设 $m = 0$（即相交形式 $Q_X$ 中**没有任何**整类满足 $Q_X(e,e) = -1$，例如假想的光滑 $E_8$ 流形！）。

那么 5 维紧化模空间 $\overline{\mathcal{M}_1}$ **没有任何内部锥奇点**！它是一个光滑紧致定向的 5 维流形，且其**全部边界就只有 $X$ 本身**：$\partial\overline{\mathcal{M}_1} = X$！

这意味着 **$X$ 是零配边的（null-cobordant）**！而根据 Thom 配边定理，任何零配边闭定向 4-流形的**符号差（signature）必须精确等于 $0$**：

$$\sigma(X) = 0!$$

但对于负定流形，$\sigma(X) = -b_2(X) \lt 0$（对 $E_8$ 是 $-8 \ne 0$！）——**直接矛盾！**（更精确的格代数证明表明，为了能配边消掉 $X$，不仅 $m \gt 0$，而且必须 $Q_X \cong \operatorname{diag}(-1,\dots,-1)$，即对正定约定为 $\operatorname{diag}(+1,\dots,+1)$！）

</details>

5. **结合 Seiberg–Witten 方程的 Weitzenböck 公式 $\slashed{D}_A^2\psi = \nabla_A^*\nabla_A\psi + \frac{R}{4}\psi + \frac{1}{2}F_A^+\cdot\psi$（其中 $F_A^+ = q(\psi)$ 在 Clifford 作用下贡献 $+\frac{1}{2}\lvert\psi\rvert^2\psi$！），用极值原理 3 行证明：任何正标量曲率（$R \gt 0$）的闭四维流形都只存在平凡解 $\psi \equiv 0$！（这就是 Seiberg–Witten 不变量在正标量曲率流形上必为零的经典秒杀证明！）**

<details markdown="1">
<summary>点击显示答案</summary>

设 $(\psi, A)$ 解 Seiberg–Witten 方程 $\slashed{D}_A\psi = 0$ 与 $F_A^+ = q(\psi)$。取 $\lvert\psi\rvert^2$ 达到全局**最大值**的点 $p \in X$！

在极大值点 $p$ 处，拉普拉斯 $\Delta(\lvert\psi\rvert^2) \le 0$（符号约定 $\Delta = -\nabla^*\nabla$）。计算 $\Delta(\lvert\psi\rvert^2) = 2\,\mathrm{Re}\langle\psi, \Delta\psi\rangle + 2\lvert\nabla_A\psi\rvert^2$，代入 $\slashed{D}_A^2\psi = 0$ 与 Weitzenböck 公式 $\nabla_A^*\nabla_A\psi = -\frac{R}{4}\psi - \frac{1}{2}\lvert\psi\rvert^2\psi$（即 $-\mathrm{Re}\langle\psi,\nabla_A^*\nabla_A\psi\rangle = \frac{R}{4}\lvert\psi\rvert^2 + \frac{1}{2}\lvert\psi\rvert^4$）：

$$0 \ge \frac{1}{2}\Delta(\lvert\psi\rvert^2) = \lvert\nabla_A\psi\rvert^2 + \frac{R}{4}\lvert\psi\rvert^2 + \frac{1}{4}\lvert\psi\rvert^4$$

(正比系数依赖 $q(\psi)$ 归一化，核心符号均为正！)。

如果处处标量曲率 **$R(p) \gt 0$**，右边三项全都 $\ge 0$！要使之和 $\le 0$，唯一可能是 **$\lvert\psi(p)\rvert^2 = 0$**！因为 $p$ 是全局最大值点，故**$\psi \equiv 0$ 处处恒为零！**（同时顺手推出了普遍的紧致性先验界：即使 $R$ 有负区域，最大值点处也有 $\lvert\psi\rvert^2 \le \max(0, -R)$——绝不会像 $\mathrm{SU}(2)$ 瞬子那样爆炸成气泡！）

</details>

---

## 参考

- A. Scorpan, *The Wild World of 4-Manifolds*, AMS (2005)（图文直觉并茂、最好读的四维流形导览）。
- S. K. Donaldson & P. B. Kronheimer, *The Geometry of Four-Manifolds*, Oxford University Press (1990), Ch. 1–4（Donaldson 对角化定理与瞬子模空间权威原著）。
- J. D. Moore, *Lectures on Seiberg–Witten Invariants*, 2nd ed., Springer LNM 1629 (2001)（最简洁流畅的 Seiberg–Witten 讲义）。
- M. H. Freedman & F. Quinn, *Topology of 4-Manifolds*, Princeton University Press (1990)（Casson 柄与拓扑分类）。
