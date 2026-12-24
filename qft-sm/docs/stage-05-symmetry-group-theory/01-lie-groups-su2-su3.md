# 李群与李代数：从 SU(2) 到 SU(3) 的表示论

> 路线图位置：第 5 阶段（对称性与群论补课）· 第 1 篇
> 前置知识：线性代数、[量子力学书第 02 篇：SO(3)/SU(2) 与角动量](../../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)、第 4 阶段核心（[QED](../stage-04-qft-core/05-qed.md) 与 [单圈重整化](../stage-04-qft-core/06-one-loop-renormalization.md)）。
> 学习目标：把初等角动量理论拔高为一般紧致单李群与李代数的表示论；掌握基本、反基本与伴随表示及 Dynkin 指标、二次 Casimir 不变量的推导与规范场论接口；熟练操作 $SU(3)$ 的 Gell-Mann 矩阵、二维权图、三个 $SU(2)$ 子群，以及张量方法与 Young 表分解。

---

**单位约定**：沿用本册自然单位 $\hbar=c=1$ 与度规 $\eta_{\mu\nu}=\mathrm{diag}(+1,-1,-1,-1)$；李群生成元采用物理惯例（厄米矩阵）。

## 1. 一句话总结

**紧致矩阵李群在单位元附近的全部局域结构都由其李代数（厄米生成元与全反对称结构常数）锁定；粒子的内禀荷与多重态就是群的不可约表示，Dynkin 指标与二次 Casimir 把表示论浓缩为圈图色因子和 $\beta$ 函数里的纯数；从 $SU(2)$ 升到 $SU(3)$，秩从 1 增至 2，真复表示 $\mathbf{3}\neq\bar{\mathbf{3}}$、二维权图与张量/Young 表分解共同刻画了强子谱与八胶子色结构的全部骨骼。**

在[量子力学书第 02 篇](../../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)中，我们已从三维旋转与投影表示出发认识了 $SO(3)$ 与 $SU(2)$。本篇不再重复初等角动量细节，直接拔高到一般紧致矩阵李群 $SU(N)$ 与 $SU(3)$ 实操，为下一篇规范原理与第 6 阶段标准模型备齐全部群论零件。

## 2. 紧致矩阵李群与李代数

### 2.1 $SU(N)$ 的维数与指数映射

内禀对称群的主角是**特殊幺正群** $SU(N) = \{U \in \mathbb{C}^{N\times N} \mid U^\dagger U = \mathbb{I}_N,\; \det U = 1\}$。数一下实参数个数：$N\times N$ 复矩阵有 $2N^2$ 个实参数；幺正性 $U^\dagger U = \mathbb{I}_N$ 是厄米矩阵约束，去掉 $N^2$ 个实自由度；$\det U = 1$ 再去掉整体 $U(1)$ 相位的 1 个自由度，故

$$\dim SU(N) = N^2 - 1 \qquad (SU(2)\text{ 为 }3,\; SU(3)\text{ 为 }8).$$

同时 $U^\dagger U = \mathbb{I}_N$ 限制每个矩阵元模长有界（$\sum_j \lvert U_{ij}\rvert^2 = 1$），群流形闭合有界，即**紧致（compact）**。紧致性保证有限维表示皆可幺正化，且规范场动能项正定、不出现负模鬼态。把单位元附近的群元写成指数映射（物理惯例）：

$$\boxed{U(\theta) = \exp\big(i\,\theta^a T^a\big), \qquad \theta^a \in \mathbb{R},\quad a = 1,\dots,N^2-1.}$$

展开到 $\theta^a$ 的一阶：幺正性 $U^\dagger U = \mathbb{I} \iff (T^a)^\dagger = T^a$（**厄米矩阵**，物理惯例多写 $i$ 使生成元对应可观测量；数学惯例常省略 $i$ 而用反厄米矩阵）；由 $\det(\exp M) = \exp(\mathrm{Tr}\,M)$ 得 $\det U = 1 \iff \mathrm{Tr}\,T^a = 0$（**无迹**）。

### 2.2 李代数、结构常数与 Jacobi 恒等式

由 Baker–Campbell–Hausdorff 公式 $e^{iA}e^{iB} = \exp\big(iA + iB - \frac{1}{2}[A,B] + \cdots\big)$，群乘法在单位元附近封闭等价于生成元在对易子下封闭——即**李代数** $\mathfrak{su}(N)$：

$$\boxed{[T^a, T^b] = i\,f^{abc} T^c.}$$

**结构常数** $f^{abc}$ 满足两条核心性质：
- **实性**：对上式取厄米共轭，左边 $[T^b, T^a] = -[T^a, T^b]$，右边 $-i(f^{abc})^* T^c$，对比得 $(f^{abc})^* = f^{abc}$。
- **全反对称性**：对紧致半单李代数，总可选正交基使 $\mathrm{Tr}(T^a T^b) = T(R)\delta^{ab}$（$T(R) \gt 0$），右乘 $T^c$ 取迹得 $f^{abc} = -\frac{i}{T(R)}\mathrm{Tr}([T^a, T^b]T^c)$，由迹的循环不变性立见 $f^{abc}$ 对任意两指标交换变号。

矩阵乘法结合律恒给出 **Jacobi 恒等式** $[T^a,[T^b,T^c]] + [T^b,[T^c,T^a]] + [T^c,[T^a,T^b]] = 0$，代入对易关系并取 $T^e$ 系数得结构常数的二次约束：

$$\boxed{f^{bcd}f^{ade} + f^{cad}f^{bde} + f^{abd}f^{cde} = 0.}$$

## 3. 表示论核心：基本、共轭与伴随表示

群的 $d(R)$ 维**表示（representation）** $R$ 为每个生成元指派 $d(R)\times d(R)$ 厄米矩阵 $T^a_R$，保持 $[T^a_R, T^b_R] = i f^{abc}T^c_R$。若所有 $T^a_R$ 不能经同一相似变换同时块对角化，则称为**不可约表示（irrep）**。对紧致群，Weyl 定理保证任意有限维表示都完全约化为不可约表示的直和——每个基本粒子多重态就是一个不可约表示。

### 3.1 基本表示 $\mathbf{N}$、共轭表示 $\bar{\mathbf{N}}$ 与真复表示

- **基本表示（$\mathbf{N}$）**：直接用定义 $SU(N)$ 的 $N\times N$ 矩阵作用在列矢量上，$\psi_i \to U_{ij}\psi_j = (e^{i\theta^a T^a})_{ij}\psi_j$（如夸克色态 $\mathbf{3}$、左手电弱二重态 $\mathbf{2}$）。
- **共轭/反基本表示（$\bar{\mathbf{N}}$）**：复共轭列矢量按 $\psi^*_i \to U^*_{ij}\psi^*_j$ 变换，而 $U^* = \exp\big(-i\theta^a (T^a)^*\big)$，因此共轭表示 $\bar{R}$ 的生成元为

$$\boxed{T^a_{\bar{R}} = -\big(T^a_R\big)^* = -\big(T^a_R\big)^T.}$$

容易验证 $[-(T^a_R)^*, -(T^b_R)^*] = ([T^a_R, T^b_R])^* = (if^{abc}T^c_R)^* = i f^{abc}(-(T^c_R)^*)$，满足同一李代数。

**核心区别：$SU(2)$ 伪实 vs $SU(3)$ 真复**。$R$ 与 $\bar{R}$ 等价当且仅当存在幺正矩阵 $S$ 使 $S T^a_R S^{-1} = -(T^a_R)^*$ 对一切 $a$ 成立：
- **$SU(2)$**：$T^a = \sigma^a/2$。取反对称幺正矩阵 $S = i\sigma^2 = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$，直接算得 $S\sigma^a S^{-1} = -(\sigma^a)^*$，故 $\mathbf{2} \cong \bar{\mathbf{2}}$。因 $S^T = -S$ 无法把 $U$ 化为实矩阵，称**伪实表示（pseudoreal）**——电弱理论正是借此用同一个 Higgs 二重态 $H$ 及其共轭 $\tilde{H} = i\sigma^2 H^*$ 给上下型夸克同时赋质量。
- **$SU(3)$（及一切 $N \ge 3$）**：$\mathbf{3}$ 与 $\bar{\mathbf{3}}$ **不等价**。一举证毕：第 5 节的对角生成元 $T^8 = \frac{1}{2\sqrt{3}}\mathrm{diag}(1,1,-2)$ 的本征值谱为 $\{\frac{1}{2\sqrt{3}}, \frac{1}{2\sqrt{3}}, -\frac{1}{\sqrt{3}}\}$，而 $-(T^8)^*$ 的本征值谱整体反号，相似变换保谱，故不存在 $S$。$\mathbf{3}$ 是**真复表示（complex）**——夸克与反夸克携带本质不同的色荷。

### 3.2 伴随表示 $\mathbf{A}$

直接由结构常数构造 $(N^2-1)\times(N^2-1)$ 矩阵：

$$\boxed{\big(T^a_{\mathrm{adj}}\big)_{bc} = -i\,f^{abc}.}$$

由 $f^{abc}$ 实且对 $b,c$ 反对称，立即得出 $(T^a_{\mathrm{adj}})^\dagger = T^a_{\mathrm{adj}}$（厄米）且 $-(T^a_{\mathrm{adj}})^* = T^a_{\mathrm{adj}}$（恒为**实表示**）。Jacobi 恒等式直接等价于 $[T^a_{\mathrm{adj}}, T^b_{\mathrm{adj}}] = i f^{abc} T^c_{\mathrm{adj}}$（详见自检问题 1）。在[Yang–Mills 笔记](../stage-06-standard-model/01-yang-mills.md)中，规范场在整体变换下按 $\delta A_\mu^a = -f^{abc}\theta^b A_\mu^c = i\theta^b (T^b_{\mathrm{adj}})_{ac} A_\mu^c$ 变换——**规范玻色子永远处于伴随表示**（如 $SU(3)$ 的 8 个胶子）。

## 4. 不变量与归一化：Dynkin 指标、Casimir 与色因子

### 4.1 二次 Casimir 算符与 Dynkin 指标

定义**二次 Casimir 算符** $C_2 \equiv \sum_a T^a_R T^a_R$。它与全部生成元对易：

$$[T^a_R T^a_R,\, T^b_R] = i f^{abc}\big(T^a_R T^c_R + T^c_R T^a_R\big) = 0$$

（反对称 $f^{abc}$ 与 $(a,c)$ 对称算符缩并恒为零）。由 **Schur 引理**，在任意不可约表示 $R$ 上它必正比于单位矩阵；另一方面，$\mathrm{Tr}(T^a_R T^b_R)$ 是李代数上的不变双线性型，在标准正交基下正比于 $\delta^{ab}$：

$$\boxed{T^a_R T^a_R = C_2(R)\,\mathbb{I}_{d(R)}, \qquad \mathrm{Tr}\big(T^a_R T^b_R\big) = T(R)\,\delta^{ab}.}$$

$T(R)$ 称为 **Dynkin 指标（index）**；粒子物理约定固定基本表示归一化 $T(F) = \frac{1}{2}$（与 $T^a=\sigma^a/2$、$\lambda^a/2$ 一致）。对第一式取迹并用第二式，得连接二者的**万能恒等式**；再利用 $\mathrm{Tr}(T^a_R)=0$ 与直积生成元 $T^a_{R_1\otimes R_2} = T^a_{R_1}\otimes\mathbb{I} + \mathbb{I}\otimes T^a_{R_2}$，得极实用的**指标运算律**：

$$\boxed{C_2(R)\,d(R) = T(R)\,d(A),} \qquad T(R_1\oplus R_2) = T(R_1)+T(R_2), \qquad T(R_1\otimes R_2) = d(R_2)T(R_1) + d(R_1)T(R_2).$$

### 4.2 $SU(N)$ 的 Fierz 完备性关系与 $C_2(F), C_2(A)$

$N^2-1$ 个无迹厄米生成元 $T^a$ 加上 $T^0 = \frac{1}{\sqrt{2N}}\mathbb{I}_N$ 构成全体 $N\times N$ 复矩阵在内积 $\langle X,Y\rangle = 2\mathrm{Tr}(X^\dagger Y)$ 下的标准正交基，按此基展开任意矩阵即得 **Fierz 完备性关系**（推导见自检问题 2）：

$$\boxed{\big(T^a\big)_{ij}\big(T^a\big)_{kl} = \frac{1}{2}\left(\delta_{il}\delta_{jk} - \frac{1}{N}\delta_{ij}\delta_{kl}\right).}$$

由此立刻推出 $SU(N)$ 的全部核心常数：
- **基本表示**：由万能恒等式代入 $d(F)=N, d(A)=N^2-1, T(F)=\frac{1}{2}$（或在 Fierz 关系中令 $j=k$ 求和），得

$$C_2(F) = \frac{N^2 - 1}{2N} \qquad \left(SU(2):\;\frac{3}{4},\quad SU(3):\;\frac{4}{3}\right).$$

- **伴随表示**：由 $d(A)$ 相同必有 $C_2(A) = T(A)$。用指标运算律一行即得：对 $\mathbf{N}\otimes\bar{\mathbf{N}} = \mathbf{A}\oplus\mathbf{1}$，$T(A) + 0 = N\cdot T(\bar{F}) + N\cdot T(F) = N\cdot\frac{1}{2} + N\cdot\frac{1}{2} = N$（用 Fierz 关系直接算 $f^{acd}f^{bcd}$ 见自检问题 2），故

$$\boxed{f^{acd}f^{bcd} = N\,\delta^{ab} \;\Longrightarrow\; C_2(A) = T(A) = N.}$$

### 4.3 与 Yang–Mills $\beta$ 函数及 QCD 色因子的接口

这些群论纯数直接控制规范场论的动力学（见[Yang–Mills 笔记](../stage-06-standard-model/01-yang-mills.md)与[QCD 笔记](../stage-06-standard-model/03-qcd.md)）：
- **单圈 $\beta$ 函数**：一般紧致规范群配表示 $R_f$ 的 Dirac 费米子与表示 $R_s$ 的复标量场，单圈跑动为

$$\beta(g) = -\frac{g^3}{16\pi^2}\left[\frac{11}{3}\,C_2(A) - \frac{4}{3}\sum_f T(R_f) - \frac{1}{3}\sum_s T(R_s)\right].$$

  $C_2(A)$ 项来自规范玻色子与鬼场圈图（**反屏蔽**），$T(R)$ 项来自物质场真空极化（**屏蔽**）。对 $SU(N)$ 加 $n_f$ 味基本夸克，代入 $C_2(A)=N, T(F)=\frac{1}{2}$ 立得 $b_0 = \frac{11N - 2n_f}{3}$（QCD 在 $n_f \lt 16.5$ 时渐近自由）。
- **色因子与强子束缚**：胶子辐射相对于夸克辐射的强度比为 $C_2(A)/C_2(F) = 9/4$，解释了胶子喷注为何比夸克喷注更宽、粒子数更多；而两色荷 $R_1, R_2$ 在合成态 $R$ 中的单胶子交换势正比于 $T^a_{R_1}\cdot T^a_{R_2} = \frac{1}{2}[C_2(R) - C_2(R_1) - C_2(R_2)]$，负为吸引、正为排斥（自检问题 3 将用它算出介子吸引而色八重态排斥）。

## 5. $SU(3)$ 深入拆解：Gell-Mann 矩阵、权图与三个 $SU(2)$ 子群

### 5.1 8 个 Gell-Mann 矩阵

取 $T^a = \frac{1}{2}\lambda^a$（$\mathrm{Tr}(\lambda^a\lambda^b) = 2\delta^{ab}$），8 个 Gell-Mann 矩阵为：

$$\lambda^1 = \begin{pmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix},\quad
\lambda^2 = \begin{pmatrix} 0 & -i & 0 \\ i & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix},\quad
\lambda^3 = \begin{pmatrix} 1 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & 0 \end{pmatrix},\quad
\lambda^4 = \begin{pmatrix} 0 & 0 & 1 \\ 0 & 0 & 0 \\ 1 & 0 & 0 \end{pmatrix},$$

$$\lambda^5 = \begin{pmatrix} 0 & 0 & -i \\ 0 & 0 & 0 \\ i & 0 & 0 \end{pmatrix},\quad
\lambda^6 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix},\quad
\lambda^7 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & -i \\ 0 & i & 0 \end{pmatrix},\quad
\lambda^8 = \frac{1}{\sqrt{3}}\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & -2 \end{pmatrix}.$$

结构一目了然：$\lambda^{1,2,3}$ 是嵌在 $(1,2)$ 子空间的 Pauli 矩阵；$\lambda^{4,5}$ 与 $\lambda^{6,7}$ 分别耦合 $(1,3)$ 与 $(2,3)$ 子空间；$\lambda^8$ 是与 $\lambda^{1,2,3}$ 全对易的第二个对角无迹矩阵。独立非零结构常数为 $f^{123}=1$，$f^{147}=f^{246}=f^{257}=f^{345}=-f^{156}=-f^{367}=\frac{1}{2}$，$f^{458}=f^{678}=\frac{\sqrt{3}}{2}$。

### 5.2 Cartan 子代数、根与三个 $SU(2)$ 子群

李代数中**极大彼此对易子集**称为 **Cartan 子代数**，其维数为**秩（rank）**。$SU(2)$ 的 Cartan 子代数只有 $\{T^3\}$（秩 1）；$SU(3)$ 则有两个对角生成元 $\{T^3, T^8\}$（$[T^3, T^8]=0$），故**秩为 2**（一般地 $\mathrm{rank}\,SU(N) = N - 1$）。任意表示的基态可取为 $(T^3, T^8)$ 的共同本征态，本征值对 $\vec{\mu} = (t_3, t_8) \in \mathbb{R}^2$ 称为**权矢量（weight）**，其在平面上的点集就是**权图**（味 $SU(3)$ 中超荷 $Y = \frac{2}{\sqrt{3}}T^8$，电荷 $Q = T^3 + \frac{Y}{2}$）。

其余 6 个非对角生成元两两配对，嵌入**三个 $SU(2)$ 子群**：
- **I-spin（同位旋，$1\leftrightarrow 2$）**：$I_\pm = T^1 \pm iT^2$，$I_3 = T^3$；
- **V-spin（$1\leftrightarrow 3$）**：$V_\pm = T^4 \pm iT^5$，$V_3 = \frac{1}{2}T^3 + \frac{\sqrt{3}}{2}T^8$；
- **U-spin（$2\leftrightarrow 3$）**：$U_\pm = T^6 \pm iT^7$，$U_3 = -\frac{1}{2}T^3 + \frac{\sqrt{3}}{2}T^8$。

每个子群都满足标准代数 $[E_+, E_-] = 2E_3$。升降算符作为 Cartan 算符的本征算符 $[H_i, E_{\vec{\alpha}}] = \alpha_i E_{\vec{\alpha}}$ 定义了**根矢量（root）**：

$$\vec{\alpha}_I = (1,\, 0), \qquad \vec{\alpha}_V = \left(\frac{1}{2},\, \frac{\sqrt{3}}{2}\right), \qquad \vec{\alpha}_U = \left(-\frac{1}{2},\, \frac{\sqrt{3}}{2}\right),$$

连同 $-\vec{\alpha}_I, -\vec{\alpha}_V, -\vec{\alpha}_U$ 共 6 条等长根矢量（模长 1，相邻夹角 $60^\circ$），构成正六边形，且满足 $\vec{\alpha}_V = \vec{\alpha}_I + \vec{\alpha}_U$。升降算符作用在任意权态上即把权平移一个根：$E_{\pm\vec{\alpha}}\lvert\vec{\mu}\rangle \propto \lvert\vec{\mu}\pm\vec{\alpha}\rangle$。

### 5.3 $\mathbf{3}, \bar{\mathbf{3}}, \mathbf{8}$ 的二维权图坐标

直接读出 $T^3 = \frac{1}{2}\mathrm{diag}(1,-1,0)$ 与 $T^8 = \frac{1}{2\sqrt{3}}\mathrm{diag}(1,1,-2)$ 的对角元，即得三个核心表示在 $(t_3, t_8)$ 平面上的几何坐标：

1. **基本表示 $\mathbf{3}$**（夸克 $u,d,s$ 或色 $r,g,b$）：**顶点朝下的正三角形**（边长 1，中心在原点）：

$$\vec{\mu}_1 = \left(+\frac{1}{2},\, +\frac{1}{2\sqrt{3}}\right),\qquad \vec{\mu}_2 = \left(-\frac{1}{2},\, +\frac{1}{2\sqrt{3}}\right),\qquad \vec{\mu}_3 = \left(0,\, -\frac{1}{\sqrt{3}}\right).$$

   三边差矢量恰为 $\vec{\mu}_1-\vec{\mu}_2 = \vec{\alpha}_I$、$\vec{\mu}_1-\vec{\mu}_3 = \vec{\alpha}_V$、$\vec{\mu}_2-\vec{\mu}_3 = \vec{\alpha}_U$。

2. **反基本表示 $\bar{\mathbf{3}}$**（反夸克 $\bar{u},\bar{d},\bar{s}$）：权矢量全部反号，构成**顶点朝上的正三角形**：

$$\vec{\mu}_{\bar{1}} = \left(-\frac{1}{2},\, -\frac{1}{2\sqrt{3}}\right),\qquad \vec{\mu}_{\bar{2}} = \left(+\frac{1}{2},\, -\frac{1}{2\sqrt{3}}\right),\qquad \vec{\mu}_{\bar{3}} = \left(0,\, +\frac{1}{\sqrt{3}}\right).$$

   $SU(3)$ 的 Weyl 反射群（垂直于根的反射）只把朝下三角形映到自身，翻不成朝上三角形，从几何上再次印证 $\mathbf{3}\not\cong\bar{\mathbf{3}}$。

3. **伴随表示 $\mathbf{8}$**（8 胶子，或介子/重子八重态）：权恰好是全部 6 个根加 2 个零权：外圈 6 个点 $(\pm 1,0), (\pm\frac{1}{2}, \pm\frac{\sqrt{3}}{2})$ 构成正六边形（重数 1），**原点 $(0,0)$ 有 2 重简并**——对应 $T^3, T^8$（对胶子是 $A_\mu^3, A_\mu^8$；对味八重态，一个属于 $I=1$ 三重态如 $\pi^0/\Sigma^0$，另一个是与之正交的 $I=0$ 单态 $\eta/\Lambda$）。

## 6. 张量方法与 Young 表实操

### 6.1 张量指标法与三大经典分解

用**上指标** $v^i$ 表示 $\mathbf{3}$（$v'^i = U^i{}_j v^j$），**下指标** $w_i$ 表示 $\bar{\mathbf{3}}$（$w'_i = w_j(U^\dagger)^j{}_i$）。$SU(3)$ 下仅有两个基本不变张量：$\delta^i_j$（来自 $UU^\dagger = \mathbb{I}$）与 $\epsilon_{ijk}, \epsilon^{ijk}$（来自 $\det U = 1$）。因此任何张量直积的分解只需三招：**对称/反对称化**、**用 $\delta^i_j$ 抽迹**、**用 $\epsilon_{ijk}$ 把反对称双上指标换成单个下指标**。一个全对称 $p$ 上指标、全对称 $q$ 下指标且完全无迹的张量 $T^{i_1\cdots i_p}_{j_1\cdots j_q}$ 唯一对应 $SU(3)$ 的不可约表示 $(p,q)$。

1. **$\mathbf{3}\otimes\bar{\mathbf{3}} = \mathbf{8}\oplus\mathbf{1}$**（介子与胶子）：将 $M^i{}_j = u^i w_j$（9 分量）抽去不变迹：

$$M^i{}_j = \underbrace{\left(M^i{}_j - \frac{1}{3}\delta^i_j M^k{}_k\right)}_{\mathbf{8}\text{（无迹，8 分量）}} + \underbrace{\frac{1}{3}\delta^i_j M^k{}_k}_{\mathbf{1}\text{（单态，1 分量）}}.$$

   物理上，色单态 $\mathbf{1}$ 对应无色介子，无迹 $\mathbf{8}$ 对应 8 个胶子（在味空间则是介子八重态与单态）。

2. **$\mathbf{3}\otimes\mathbf{3} = \mathbf{6}\oplus\bar{\mathbf{3}}$**（双夸克）：将 $T^{ij} = u^i v^j$ 拆成对称与反对称两部分：

$$T^{ij} = \underbrace{\frac{1}{2}(T^{ij}+T^{ji})}_{S^{ij},\;\mathbf{6}\text{（6 分量）}} + \underbrace{\frac{1}{2}(T^{ij}-T^{ji})}_{A^{ij},\;\text{反对称 3 分量}}.$$

   利用不变张量定义 $w_k \equiv \frac{1}{2}\epsilon_{ijk} A^{ij}$，它带一个下指标，按 $\bar{\mathbf{3}}$ 变换！所以反对称双夸克在色空间形同反夸克，可再与第三个夸克结成无色重子。

3. **$\mathbf{3}\otimes\mathbf{3}\otimes\mathbf{3} = \mathbf{10}\oplus\mathbf{8}\oplus\mathbf{8}\oplus\mathbf{1}$**（重子色单态与味八重/十重态）：套用前两式，

$$\mathbf{3}\otimes\mathbf{3}\otimes\mathbf{3} = (\mathbf{6}\oplus\bar{\mathbf{3}})\otimes\mathbf{3} = (\mathbf{6}\otimes\mathbf{3}) \oplus (\mathbf{8}\oplus\mathbf{1}).$$

   对 $\mathbf{6}\otimes\mathbf{3}$ 中的 $S^{ij}u^k$（18 分量），全对称部分 $S^{(ijk)}$ 有 $\binom{3+3-1}{3} = 10$ 个独立分量（$\mathbf{10}$）；余下 8 个混合对称分量可缩并为 $M^i{}_m \equiv \epsilon_{jkm} S^{ij}u^k$，因 $S^{ij}$ 对称而 $\epsilon_{jki}$ 反对称，其迹 $M^i{}_i \equiv 0$ 自动为零，恰为不可约表示 $\mathbf{8}$！于是

$$\boxed{\mathbf{3}\otimes\mathbf{3}\otimes\mathbf{3} = \mathbf{10}_S \oplus \mathbf{8}_{M_1} \oplus \mathbf{8}_{M_2} \oplus \mathbf{1}_A.}$$

   在**色 $SU(3)_C$** 中，唯一全反对称单态 $\mathbf{1}_A$（$\epsilon_{ijk}q^i q^j q^k$）给出无色重子并化解 $\Delta^{++}$ 的泡利危机（见[QCD 笔记第 2 节](../stage-06-standard-model/03-qcd.md)）；在**味 $SU(3)_f$** 中，$\mathbf{10}_S$ 是自旋 $3/2$ 重子十重态，$\mathbf{8}$ 配混合对称自旋 $1/2$ 构成重子八重态。

### 6.2 Young 表实操与维数公式

一般 $SU(N)$ 的纯上指标不可约对称性可用 **Young 图**表示：行长非递增的左对齐方格阵，**同行对称化、同列反对称化**；高度超过 $N$ 的图为零，高度恰为 $N$ 的整列对应 $\epsilon_{i_1\cdots i_N}$ 可直接删去。因此 $SU(3)$ 任意不可约 Young 图最多两行：第一行比第二行多 $p$ 格，第二行有 $q$ 格，恰好对应标记 $(p,q)$（$\mathbf{1}=(0,0),\;\mathbf{3}=(1,0),\;\bar{\mathbf{3}}=(0,1),\;\mathbf{6}=(2,0),\;\mathbf{8}=(1,1),\;\mathbf{10}=(3,0)$）。

由一般 $SU(N)$ 的**钩长公式** $d = \prod_x \frac{N + c(x) - r(x)}{h(x)}$（$r,c$ 为行列号，钩长 $h(x)$ 为格 $x$ 右方与下方格数之和加 1），代入 $N=3$ 的两行图即得 **$SU(3)$ 维数闭式**：

$$\boxed{d(p,q) = \frac{1}{2}(p+1)(q+1)(p+q+2).}$$

**Young 表直积四步法**（求 $Y_1\otimes Y_2$）：(1) 把 $Y_2$ 第 1 行标 $a$、第 2 行标 $b$（依此类推）；(2) 先 $a$ 后 $b$ 逐格贴到 $Y_1$ 上，每步保持合法 Young 图且总行数 $\le N$；(3) 同列不得有两个相同字母；(4) 从右到左、从上到下读出所贴字母，任一前缀中 $a$ 的个数 $\ge b$ 的个数；最后删去全部高为 $N$ 的整列。例如 $\mathbf{3}\otimes\bar{\mathbf{3}}$（$[1]\otimes[1,1]$）：先贴 $a$ 到第 1 行右边得 $[2]$，再贴 $b$ 只能放第 2 行第 1 列（放第 1 行右边会先读到 $b$）得 $[2,1]=\mathbf{8}$；先贴 $a$ 到第 2 行得 $[1,1]$，再贴 $b$ 只能放第 3 行得 $[1,1,1]$，删列即得 $\mathbf{1}$。更复杂的 $\mathbf{8}\otimes\mathbf{8}$ 见自检问题 5。

## 7. 展望：单李代数分类与标准模型的规范群

从根系几何出发，Cartan–Killing 分类定理给出**全部紧致单李代数**：四个经典无穷族 $A_n = \mathfrak{su}(n+1)$、$B_n = \mathfrak{so}(2n+1)$、$C_n = \mathfrak{sp}(2n)$、$D_n = \mathfrak{so}(2n)$（下标 $n$ 为秩），外加五个例外代数 $G_2(14), F_4(52), E_6(78), E_7(133), E_8(248)$。低秩处有物理常用的偶然同构：$A_1\cong B_1\cong C_1$、$D_2\cong A_1\oplus A_1$（洛伦兹代数 $\mathfrak{so}(1,3)$ 的欧氏版）、$D_3\cong A_3$（$\mathfrak{so}(6)\cong\mathfrak{su}(4)$）。

**标准模型为何选了 $SU(3)_C \times SU(2)_L \times U(1)_Y$？** 三条群论约束共同收口：(1) **紧致性**确保规范场动能正定；(2) 自然界费米子是**手征**的（左右手表示不同），要求群拥有**复表示**——所有单李群中只有 $SU(N)$（$N\ge 3$）、$SO(4k+2)$ 与 $E_6$ 具备复表示（$SU(2)_L$ 虽伪实，但与 $U(1)_Y$ 乘积后可承载手征超荷）；(3) $SU(3)_C$ 提供渐近自由与禁闭，$SU(2)_L\times U(1)_Y$ 经 Higgs 机制破缺至 $U(1)_{\mathrm{em}}$，且每代夸克轻子恰好让全部规范反常精确相消。更引人遐想的是，标准模型规范群连同整代费米子严丝合缝地嵌入最小的无反常单群链 $SU(3)\times SU(2)\times U(1) \subset SU(5) \subset SO(10) \subset E_6$，开启了大统一理论（GUT）的探索。

## 小结

| 性质 | $SU(2)$ | $SU(3)$ | 一般 $SU(N)$（$N \ge 3$） |
|---|---|---|---|
| 维数 $d(A)$（规范场数） | $3$ | $8$ | $N^2 - 1$ |
| 秩（Cartan 生成元数） | $1$（$T^3$） | $2$（$T^3, T^8$） | $N - 1$ |
| 基本表示性质 | 伪实（$\mathbf{2}\cong\bar{\mathbf{2}}$） | 真复（$\mathbf{3}\not\cong\bar{\mathbf{3}}$） | 真复（$\mathbf{N}\not\cong\bar{\mathbf{N}}$） |
| Dynkin 指标 $T(F)$ | $1/2$ | $1/2$ | $1/2$ |
| 二次 Casimir $C_2(F)$ | $3/4$ | $4/3$ | $(N^2 - 1)/(2N)$ |
| 伴随不变量 $C_2(A)=T(A)$ | $2$ | $3$ | $N$ |
| 基本不变张量 | $\delta^i_j,\; \epsilon_{ij}$ | $\delta^i_j,\; \epsilon_{ijk}$ | $\delta^i_j,\; \epsilon_{i_1\cdots i_N}$ |

通向下游章节的接口：[第 5 阶段第 2 篇](02-global-vs-gauge-symmetry.md)将把常数参数 $\theta^a$ 局域化为 $\theta^a(x)$；[第 3 篇](03-ssb-goldstone-higgs.md)中破缺 $G\to H$ 的 Goldstone 玻色子数恰为 $\dim G - \dim H$；[Yang–Mills 篇](../stage-06-standard-model/01-yang-mills.md)与[QCD 篇](../stage-06-standard-model/03-qcd.md)直接调用本篇的伴随表示、Casimir/Dynkin 常数与 $SU(3)$ 张量分解。

## 自检问题

**1.** 从李代数的 Jacobi 恒等式出发，完整证明 $(T^a_{\mathrm{adj}})_{bc} = -if^{abc}$ 满足 $[T^a_{\mathrm{adj}}, T^b_{\mathrm{adj}}] = i f^{abc} T^c_{\mathrm{adj}}$，并验证 $T^a_{\mathrm{adj}}$ 是厄米的且伴随表示为实表示。

<details markdown="1"><summary>点击显示答案</summary>

将 $[T^a, T^b] = i f^{abc} T^c$ 代入 Jacobi 恒等式，第一项为 $[T^a, [T^b, T^c]] = [T^a, i f^{bcd} T^d] = -f^{bcd} f^{ade} T^e$。对 $(a,b,c)$ 循环求和，由 $T^e$ 线性无关得

$$f^{bcd} f^{ade} + f^{cad} f^{bde} + f^{abd} f^{cde} = 0.$$

计算伴随矩阵对易子的 $(c,e)$ 元：

$$\big[T^a_{\mathrm{adj}}, T^b_{\mathrm{adj}}\big]_{ce} = (-if^{acd})(-if^{bde}) - (-if^{bcd})(-if^{ade}) = f^{cad}f^{bde} + f^{bcd}f^{ade}.$$

由上面的 Jacobi 恒等式及全反对称性 $-f^{cde} = f^{dce}$，上式等于

$$-f^{abd}f^{cde} = f^{abd}f^{dce} = i f^{abd}\big(-i f^{dce}\big) = i f^{abd}\big(T^d_{\mathrm{adj}}\big)_{ce},$$

即 $[T^a_{\mathrm{adj}}, T^b_{\mathrm{adj}}] = i f^{abd} T^d_{\mathrm{adj}}$。厄米性：因 $f^{abc}$ 实且对后两指标反对称，$(T^a_{\mathrm{adj}})^\dagger_{bc} = (-if^{acb})^* = +if^{acb} = -if^{abc} = (T^a_{\mathrm{adj}})_{bc}$。实表示性：共轭生成元 $-(T^a_{\mathrm{adj}})^* = -(-if^{abc})^* = -if^{abc} = T^a_{\mathrm{adj}}$ 与自身全等，故 $\exp(i\theta^a T^a_{\mathrm{adj}})$ 是实正交矩阵。

</details>

**2.** 证明 $SU(N)$ 基本表示的 Fierz 完备性关系 $(T^a)_{ij}(T^a)_{kl} = \frac{1}{2}\big(\delta_{il}\delta_{jk} - \frac{1}{N}\delta_{ij}\delta_{kl}\big)$，并由此推出 $C_2(F) = \frac{N^2-1}{2N}$ 与 $C_2(A) = N$。

<details markdown="1"><summary>点击显示答案</summary>

在 $N\times N$ 复矩阵空间中取内积 $\langle X, Y\rangle = 2\mathrm{Tr}(X^\dagger Y)$，则 $N^2-1$ 个无迹厄米生成元 $T^a$（$\mathrm{Tr}(T^a T^b)=\frac{1}{2}\delta^{ab}$）与 $T^0 = \frac{1}{\sqrt{2N}}\mathbb{I}_N$ 构成标准正交基。展开任意矩阵 $M$：

$$M_{ij} = 2\mathrm{Tr}(M T^0)(T^0)_{ij} + 2\mathrm{Tr}(M T^a)(T^a)_{ij} = \frac{1}{N}M_{lk}\delta_{kl}\delta_{ij} + 2 M_{lk}(T^a)_{kl}(T^a)_{ij}.$$

左边写为 $M_{lk}\delta_{il}\delta_{jk}$，因 $M_{lk}$ 任意，比较系数立得 $(T^a)_{ij}(T^a)_{kl} = \frac{1}{2}\big(\delta_{il}\delta_{jk} - \frac{1}{N}\delta_{ij}\delta_{kl}\big)$。

令 $j=k$ 求和（$\delta_{jj}=N$）即得 $C_2(F)$：

$$(T^a T^a)_{il} = \frac{1}{2}\left(N\,\delta_{il} - \frac{1}{N}\delta_{il}\right) = \frac{N^2-1}{2N}\,\delta_{il} \;\Longrightarrow\; C_2(F) = \frac{N^2-1}{2N}.$$

推 $C_2(A)$：用 Fierz 关系得 $(T^c T^b T^c)_{il} = \frac{1}{2}(\delta_{il}\mathrm{Tr}\,T^b - \frac{1}{N}(T^b)_{il}) = -\frac{1}{2N}(T^b)_{il}$。计算 $\mathrm{Tr}([T^a,T^c][T^b,T^c])$：一方面用对易子得 $-\frac{1}{2}f^{acd}f^{bcd} = -\frac{1}{2}T(A)\delta^{ab}$；另一方面展开得

$$2\mathrm{Tr}(T^a T^c T^b T^c) - 2\mathrm{Tr}(T^a T^b T^c T^c) = 2\left(-\frac{1}{2N}\right)\frac{1}{2}\delta^{ab} - 2\left(\frac{N^2-1}{2N}\right)\frac{1}{2}\delta^{ab} = -\frac{N}{2}\delta^{ab}.$$

对比两边得 $T(A)=N$，再由 $C_2(A)d(A)=T(A)d(A)$ 得 $C_2(A)=N$。

</details>

**3.** 对处于色表示 $R_1, R_2$ 的两粒子合成态 $R \subset R_1\otimes R_2$，证明单胶子交换色因子为 $T^a_{R_1}\cdot T^a_{R_2} = \frac{1}{2}[C_2(R)-C_2(R_1)-C_2(R_2)]$；先由指标法则算出 $C_2(\mathbf{6})$，再计算 $q\bar{q}$ 在 $\mathbf{1}, \mathbf{8}$ 态及 $qq$ 在 $\bar{\mathbf{3}}, \mathbf{6}$ 态的色因子并说明物理后果。

<details markdown="1"><summary>点击显示答案</summary>

总生成元 $T^a_{\mathrm{tot}} = T^a_{R_1} + T^a_{R_2}$（两项作用在不同粒子空间故对易），平方得 $(T^a_{\mathrm{tot}})^2 = (T^a_{R_1})^2 + (T^a_{R_2})^2 + 2T^a_{R_1}\cdot T^a_{R_2}$。在不可约合成态 $R$ 上取本征值即解出

$$T^a_{R_1}\cdot T^a_{R_2}\Big|_R = \frac{1}{2}\big[C_2(R) - C_2(R_1) - C_2(R_2)\big].$$

由 $\mathbf{3}\otimes\mathbf{3} = \mathbf{6}\oplus\bar{\mathbf{3}}$ 及指标运算律，$T(\mathbf{6}) + T(\bar{\mathbf{3}}) = 3T(\mathbf{3}) + 3T(\mathbf{3}) = 3$，因 $T(\bar{\mathbf{3}})=\frac{1}{2}$ 得 $T(\mathbf{6}) = \frac{5}{2}$，于是 $C_2(\mathbf{6}) = \frac{d(A)}{d(\mathbf{6})}T(\mathbf{6}) = \frac{8}{6}\cdot\frac{5}{2} = \frac{10}{3}$。结合 $C_2(\mathbf{1})=0, C_2(\mathbf{3})=C_2(\bar{\mathbf{3}})=\frac{4}{3}, C_2(\mathbf{8})=3$ 逐一代入：

- $q\bar{q}$ 处于 $\mathbf{1}$：$\frac{1}{2}(0 - \frac{4}{3} - \frac{4}{3}) = -\frac{4}{3} \lt 0$（强吸引，束缚成介子）；
- $q\bar{q}$ 处于 $\mathbf{8}$：$\frac{1}{2}(3 - \frac{4}{3} - \frac{4}{3}) = +\frac{1}{6} \gt 0$（排斥，不成束缚态）；
- $qq$ 处于 $\bar{\mathbf{3}}$：$\frac{1}{2}(\frac{4}{3} - \frac{4}{3} - \frac{4}{3}) = -\frac{2}{3} \lt 0$（吸引，强度为介子一半，利于形成双夸克并再结合第三个夸克成无色重子）；
- $qq$ 处于 $\mathbf{6}$：$\frac{1}{2}(\frac{10}{3} - \frac{4}{3} - \frac{4}{3}) = +\frac{1}{3} \gt 0$（排斥）。

</details>

**4.** 验证 $SU(3)$ 的 $U$-spin 生成元 $U_\pm = T^6 \pm iT^7$ 与 $U_3 = -\frac{1}{2}T^3 + \frac{\sqrt{3}}{2}T^8$ 满足标准 $\mathfrak{su}(2)$ 代数；计算 $U_+$ 对基本表示基态 $\lvert 1\rangle, \lvert 2\rangle, \lvert 3\rangle$ 的作用；并证明味 $SU(3)$ 电荷算符 $Q = T^3 + \frac{1}{\sqrt{3}}T^8$ 与整个 $U$-spin 子群对易。

<details markdown="1"><summary>点击显示答案</summary>

代入基本表示 $T^a = \lambda^a/2$：$U_+ = E_{23}$（第 2 行第 3 列为 1，其余为 0），$U_- = E_{32}$，且

$$U_3 = -\frac{1}{2}\mathrm{diag}\left(\frac{1}{2},-\frac{1}{2},0\right) + \frac{\sqrt{3}}{2}\cdot\frac{1}{2\sqrt{3}}\mathrm{diag}(1,1,-2) = \mathrm{diag}\left(0,\,\frac{1}{2},\,-\frac{1}{2}\right).$$

直接算得 $[U_+, U_-] = E_{22} - E_{33} = \mathrm{diag}(0,1,-1) = 2U_3$，$[U_3, U_\pm] = \pm U_\pm$，构成闭合 $\mathfrak{su}(2)$ 代数。对基态作用得 $U_+\lvert 1\rangle = 0$，$U_+\lvert 2\rangle = 0$，$U_+\lvert 3\rangle = \lvert 2\rangle$，即 $u$ 是 $U=0$ 单态，$(d,s)$ 是 $U=1/2$ 二重态，且 $\lvert 3\rangle\to\lvert 2\rangle$ 恰移动权矢量 $\vec{\alpha}_U = (-\frac{1}{2}, \frac{\sqrt{3}}{2})$。

计算电荷算符：$Q = \mathrm{diag}(\frac{1}{2}, -\frac{1}{2}, 0) + \mathrm{diag}(\frac{1}{6}, \frac{1}{6}, -\frac{1}{3}) = \mathrm{diag}(+\frac{2}{3}, -\frac{1}{3}, -\frac{1}{3})$。在 $(2,3)$ 子空间内 $Q$ 正比于单位矩阵 $-\frac{1}{3}\mathbb{I}_2$，而 $U_\pm, U_3$ 仅在 $(2,3)$ 子空间非零，故 $[Q, U_\pm] = [Q, U_3] = 0$。物理上，电磁作用破坏同位旋却严格保持 $U$-spin，同 $U$-spin 多重态的强子带同电荷且在味 $SU(3)$ 极限下磁矩相等（如 $\mu_{\Sigma^+}=\mu_p$）。

</details>

**5.** 用 Young 表四步法与 $SU(3)$ 维数公式 $d(p,q) = \frac{1}{2}(p+1)(q+1)(p+q+2)$ 完整分解双胶子色态直积 $\mathbf{8}\otimes\mathbf{8}$，核对维数守恒，并指出色单态胶球与两个八重态的物理对应。

<details markdown="1"><summary>点击显示答案</summary>

$\mathbf{8}$ 的 Young 图为两行 $[2,1]$。把第二个 $\mathbf{8}$ 的第一行标为 $a,a$，第二行标为 $b$，按四步法贴到 $[2,1]$ 上（总行数 $\le 3$、同列无重字母、右到左上到下任一前缀满足 $a$ 数 $\ge b$ 数）：

1. **两 $a$ 同贴第 1 行**得 $[4,1]$：贴 $b$ 至第 2 行得 $[4,2]=(2,2)$，维数 $\frac{1}{2}\cdot 3\cdot 3\cdot 6 = 27$（读出 `aab`）；贴 $b$ 至第 3 行得 $[4,1,1]$，删 1 列 3 格得 $[3,0]=(3,0)$，即 $\mathbf{10}$（读出 `aab`）。
2. **两 $a$ 分贴第 1、2 行**得 $[3,2]$（$a$ 分别在第 3、2 列）：贴 $b$ 至第 2 行第 3 列得 $[3,3]=(0,3)$，即 $\overline{\mathbf{10}}$（读出 `aba`）；贴 $b$ 至第 3 行第 1 列得 $[3,2,1]$，删 1 列 3 格得 $[2,1]=(1,1)$，即 $\mathbf{8}_1$（读出 `aab`）。
3. **两 $a$ 分贴第 1、3 行**得 $[3,1,1]$（第 3、1 列）：$b$ 只能贴第 2 行第 2 列得 $[3,2,1]$，删 1 列 3 格得 $(1,1)=\mathbf{8}_2$（读出 `aba`）。
4. **两 $a$ 分贴第 2、3 行**得 $[2,2,1]$（第 2、1 列）：$b$ 只能贴第 3 行第 2 列得 $[2,2,2]$，删 2 列 3 格得空图 $(0,0)=\mathbf{1}$（读出 `aba`）。

其余放 $a$ 方式均破坏行长非递增或同列不重规则，无解。汇总得

$$\mathbf{8}\otimes\mathbf{8} = \mathbf{27} \oplus \mathbf{10} \oplus \overline{\mathbf{10}} \oplus \mathbf{8}_S \oplus \mathbf{8}_A \oplus \mathbf{1}.$$

维数核对：$27 + 10 + 10 + 8 + 8 + 1 = 64 = 8\times 8$。其中 $\mathbf{1}$ 对应两胶子组成的色单态胶球（如 $G^a_{\mu\nu}G^{a\mu\nu}$），$\mathbf{8}_A$ 与 $\mathbf{8}_S$ 分别对应由反对称结构常数 $f^{abc}$ 与全对称常数 $d^{abc}$ 构造的两种八重态耦合。

</details>

## 参考

- Howard Georgi, *Lie Algebras in Particle Physics* (2nd ed.), Chapters 1–4, 7–9, 12–13
- Matthew D. Schwartz, *Quantum Field Theory and the Standard Model*, Chapter 25（Non-Abelian Lie Groups）
- Michael E. Peskin & Daniel V. Schroeder, *An Introduction to Quantum Field Theory*, Section 15.4
- 本仓库上游：[量子力学书第 02 篇：SO(3)/SU(2) 与角动量](../../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)
- 本仓库下游：[第 5 阶段第 2 篇：整体对称 vs 规范对称](02-global-vs-gauge-symmetry.md)、[第 6 阶段第 1 篇：Yang–Mills 规范理论](../stage-06-standard-model/01-yang-mills.md)、[第 6 阶段第 3 篇：QCD](../stage-06-standard-model/03-qcd.md)
