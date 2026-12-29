# 严格构造性重整化群：高斯测度、多尺度分解与 Balaban 纲领

> 路线图位置：第 4 阶段（QFT 核心）· 第 8 篇补充材料（构造性场论与严格重整化群），紧接 [08 篇](08-constructive-qft-triviality.md)（构造性场论与四维 $\phi^4$ 平凡性）并与 [09 篇](09-lattice-field-theory.md)（格点场论）配对阅读。
> 前置知识：[07 篇](07-path-integral.md)的欧氏路径积分与 Wick 转动；[08 篇](08-constructive-qft-triviality.md)的公理体系与 $\beta$ 函数符号；[09 篇](09-lattice-field-theory.md)的 Wilson 格点规范理论；[分析与 PDE 第 1 章](../../../analysis-pde/docs/01-measure-lebesgue-lp.md)的测度与积分；[分析与 PDE 第 2 章](../../../analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)的 Hilbert 空间与谱定理。
> 学习目标：用 Bochner–Minlos 定理严格构造欧氏高斯自由场测度并理解为何 $d \ge 2$ 时典型场构型必为分布而非函数；完整推导 Osterwalder–Schrader 反射正性如何经 GNS 商构造出物理 Hilbert 空间、正定 Hamiltonian $H \ge 0$ 与质量间隙的谱等价刻画；掌握有限程多尺度协方差分解、高斯卷积递推 RG 与聚合物/簇展开的核心逻辑；看懂 Balaban 纲领如何用规范协变块自旋与小场/大场拆分在四维格点 Yang–Mills 理论中证明紫外稳定性；清晰区分"子列存在性、唯一性、红外质量间隙"三道严格数学关卡。

---

## 1. 一句话总结

**要把物理学家的欧氏路径积分 $\int \mathcal{D}\varphi\, e^{-S_E[\varphi]}$ 变成真正的数学对象，靠的不是给无穷维空间硬造 Lebesgue 测度，而是把自由动能项吸收进分布空间 $\mathcal{S}'(\mathbb{R}^d)$ 上的严格高斯测度 $\mathrm{d}\mu_C$，再通过有限程多尺度协方差分解 $C = \sum_k \Gamma_k$ 把积分拆成逐能标的高斯卷积与聚合物簇展开；对于四维非阿贝尔规范理论，Balaban 纲领进一步用规范协变块自旋与"小场区微扰高斯积分 + 大场区作用量指数压制"的拆分，在渐近自由的护航下锁住了紫外稳定性——但 RG 跑到红外强耦合能标 $g_k \sim O(1)$ 时小场窗口关闭，因此从紧致性抽出的"子列存在性"离"唯一连续极限"与"正质量间隙 $\Delta \gt 0$"之间仍横亘着两道本质不同的数学高墙。**

全文采用自然单位 $\hbar = c = 1$（首次出现处说明），并默认在**欧氏时空**（度规号差 $(+,+,+,+)$）中工作；它通过 [07 篇](07-path-integral.md)的 Wick 转动 $x^0 = -i\tau$ 与本讲义其余各篇的闵氏度规 $\eta = \mathrm{diag}(+1,-1,-1,-1)$ 相衔接。

---

## 2. 欧氏自由场的严格测度与分布支撑

### 2.1 无穷维不存在平移不变的 Lebesgue 测度

在有限维 $\mathbb{R}^N$ 上，自由欧氏路径积分的测度 $\mathrm{d}\mu(\varphi) = Z_0^{-1} e^{-\frac{1}{2}\langle\varphi, C^{-1}\varphi\rangle}\prod_{i=1}^N \mathrm{d}\varphi_i$ 可以干净地拆成两块：平移不变的 Lebesgue 测度 $\prod_i \mathrm{d}\varphi_i$，乘以一个光滑概率密度函数。一旦取连续极限进入无穷维函数空间，这种拆分立即在数学上崩塌。

**定理（无穷维无 Lebesgue 测度）**：设 $E$ 是无穷维可分 Banach 空间（或无穷维 Hilbert 空间 $\mathcal{H}$），则 $E$ 上不存在非零、局部有限（即存在开球具有有限正测度）且平移不变的 Borel 测度 $\lambda$。

**证明思路**：取无穷维 Hilbert 空间中的一组标准正交基 $\{e_n\}_{n=1}^\infty$。任意两个不同基矢间距 $\lVert e_m - e_n\rVert = \sqrt{2}$。于是以 $e_n$ 为心、半径 $r = 1/2$ 的开球 $B(e_n, 1/2)$ 两两互不相交，并且全部落在大开球 $B(0, 2)$ 内部。若 $\lambda$ 平移不变且满足 $0 \lt \lambda(B(0, 1/2)) \lt \infty$，则由可数可加性（[分析与 PDE 第 1 章](../../../analysis-pde/docs/01-measure-lebesgue-lp.md)）得

$$\lambda(B(0, 2)) \ge \sum_{n=1}^{\infty} \lambda(B(e_n, 1/2)) = \sum_{n=1}^{\infty} \lambda(B(0, 1/2)) = +\infty.$$

把半径整体缩放到任意小的 $\epsilon \gt 0$，同一个论证说明**任何非空开球的测度要么全为 $0$，要么全为 $+\infty$**。因此，单独的 $\prod_x \mathrm{d}\varphi(x)$ 根本不是数学对象。

### 2.2 Bochner–Minlos 定理与高斯自由场测度

出路是把形式表达式里的 $\prod_x \mathrm{d}\varphi(x)$ 与自由高斯权重 $e^{-\frac{1}{2}\int \varphi(-\Delta+m^2)\varphi\,\mathrm{d}^d x}$ **捆绑在一起**，直接把整体定义成一个概率测度。为此，先回顾有限维高斯分布的特征函数：若 $\varphi \sim \mathcal{N}(0, C)$，则对任意试探向量 $f \in \mathbb{R}^N$，有 $\mathbb{E}[e^{i\langle\varphi, f\rangle}] = \exp(-\frac{1}{2}\langle f, C f\rangle)$。右端完全不出现 Lebesgue 测度，也不需要写出密度函数！

把这一想法搬到连续时空 $\mathbb{R}^d$，需要把试探函数取为 Schwartz 空间 $\mathcal{S}(\mathbb{R}^d)$（所有导数都快于任意多项式衰减的光滑函数，它是一个核 Fréchet 空间），而把场构型空间取为其连续对偶空间——**缓增分布空间** $\mathcal{S}'(\mathbb{R}^d)$。

**定理（Bochner–Minlos 定理）**：设泛函 $\Phi\colon \mathcal{S}(\mathbb{R}^d) \to \mathbb{C}$ 满足以下三条：

**1.** 归一化：$\Phi(0) = 1$；

**2.** 连续性：$\Phi$ 在 $\mathcal{S}(\mathbb{R}^d)$ 的拓扑下连续；

**3.** 正定性：对任意有限个 $f_1,\dots,f_n \in \mathcal{S}(\mathbb{R}^d)$ 与复数 $c_1,\dots,c_n \in \mathbb{C}$，均有 $\sum_{j,k=1}^n \bar c_j c_k\,\Phi(f_j - f_k) \ge 0$。

则 $\mathcal{S}'(\mathbb{R}^d)$ 上存在**唯一**的 Borel 概率测度 $\mu$，使得 $\Phi$ 恰好是它的特征泛函：

$$\int_{\mathcal{S}'(\mathbb{R}^d)} e^{i\langle\varphi, f\rangle}\,\mathrm{d}\mu(\varphi) = \Phi(f), \qquad \forall f \in \mathcal{S}(\mathbb{R}^d),$$

其中 $\langle\varphi, f\rangle$ 表示分布 $\varphi \in \mathcal{S}'(\mathbb{R}^d)$ 作用在试探函数 $f \in \mathcal{S}(\mathbb{R}^d)$ 上的线性配对（形式上写作 $\int \varphi(x) f(x)\,\mathrm{d}^d x$）。

现在取实标量场的自由协方差算符 $C = (-\Delta + m^2)^{-1}$（$m \gt 0$）。在动量空间，$(-\Delta + m^2)$ 是严格正的乘法算符 $k^2 + m^2$，于是

$$\langle f, C f\rangle = \int_{\mathbb{R}^d} \frac{\mathrm{d}^d k}{(2\pi)^d}\,\frac{\lvert\hat f(k)\rvert^2}{k^2 + m^2} \ge 0$$

在 $\mathcal{S}(\mathbb{R}^d)$ 上连续且正定（详见 [分析与 PDE 第 2 章](../../../analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)的 Fourier 变换与 $L^2$ 算符理论）。容易验证 $\Phi_C(f) = \exp\!\left(-\frac{1}{2}\langle f, C f\rangle\right)$ 满足 Bochner–Minlos 定理的全部三条条件（正定性直接来自有限维正定高斯矩阵的 Schur 乘积性质）。由此便得到唯一的高斯概率测度 $\mathrm{d}\mu_C$，称为**质量为 $m$ 的欧氏高斯自由场（Gaussian Free Field, GFF）测度**：

$$\int_{\mathcal{S}'(\mathbb{R}^d)} e^{i\langle\varphi, f\rangle}\,\mathrm{d}\mu_C(\varphi) = \exp\!\left(-\frac{1}{2}\langle f, C f\rangle\right), \qquad C = (-\Delta + m^2)^{-1}.$$

对 $f = \sum_{j=1}^n t_j f_j$ 关于实参数 $t_j$ 求偏导并令 $t_j = 0$，立即得到自由场的全部关联函数（矩），且高阶矩自动服从 **Wick 定理**（全部成对收缩求和），两点函数即自由欧氏传播子

$$\mathbb{E}[\langle\varphi, f\rangle\langle\varphi, g\rangle] = \langle f, C g\rangle = \int_{\mathbb{R}^d \times \mathbb{R}^d} f(x)\,C(x - y)\,g(y)\,\mathrm{d}^d x\,\mathrm{d}^d y, \qquad C(x - y) = \int_{\mathbb{R}^d} \frac{\mathrm{d}^d k}{(2\pi)^d}\,\frac{e^{ik\cdot(x - y)}}{k^2 + m^2}.$$

### 2.3 为何 $d \ge 2$ 时典型场是分布而非函数

Bochner–Minlos 定理只保证测度 $\mathrm{d}\mu_C$ 支撑在分布空间 $\mathcal{S}'(\mathbb{R}^d)$ 上，那么一个典型样本 $\varphi$ 究竟是不是普通函数？我们引入光滑紫外截断 $\Lambda$，令 $\varphi_\Lambda(x) = \int_{\lvert k\rvert \le \Lambda} \frac{\mathrm{d}^d k}{(2\pi)^d} e^{ik\cdot x}\hat\varphi(k)$，直接计算它在单一点 $x$ 处的方差：

$$\sigma_\Lambda \equiv \mathbb{E}\!\left[\varphi_\Lambda(x)^2\right] = \int_{\lvert k\rvert \le \Lambda} \frac{\mathrm{d}^d k}{(2\pi)^d}\,\frac{1}{k^2 + m^2} = \frac{S_{d-1}}{(2\pi)^d}\int_0^\Lambda \frac{k^{d-1}\,\mathrm{d}k}{k^2 + m^2},$$

其中 $S_{d-1} = \frac{2\pi^{d/2}}{\Gamma(d/2)}$ 是单位球面 $S^{d-1}$ 的面积。逐维算出 $\Lambda \to \infty$ 的渐近行为：

| 维度 $d$ | 球面因子 $S_{d-1}/(2\pi)^d$ | 单点方差 $\sigma_\Lambda = \mathbb{E}[\varphi_\Lambda(x)^2]$ | $\Lambda \to \infty$ 渐近 | 典型构型正则性 |
|---|---|---|---|---|
| $d = 1$ | $\frac{1}{\pi}$ | $\frac{1}{\pi m}\arctan(\Lambda/m)$ | $\frac{1}{2m} \lt \infty$（有限） | 几乎必然连续函数（Ornstein–Uhlenbeck 路径） |
| $d = 2$ | $\frac{1}{2\pi}$ | $\frac{1}{4\pi}\ln\!\left(1 + \frac{\Lambda^2}{m^2}\right)$ | $\frac{1}{2\pi}\ln\frac{\Lambda}{m}$ | 严格分布（对数奇异，属于 $H^{-\epsilon}_{\mathrm{loc}}$） |
| $d = 3$ | $\frac{1}{2\pi^2}$ | $\frac{1}{2\pi^2}\left(\Lambda - m\arctan\frac{\Lambda}{m}\right)$ | $\frac{\Lambda}{2\pi^2}$ | 严格分布（属于 $H^{-1/2-\epsilon}_{\mathrm{loc}}$） |
| $d = 4$ | $\frac{1}{8\pi^2}$ | $\frac{1}{16\pi^2}\left(\Lambda^2 - m^2\ln\!\left(1+\frac{\Lambda^2}{m^2}\right)\right)$ | $\frac{\Lambda^2}{16\pi^2}$ | 严格分布（属于 $H^{-1-\epsilon}_{\mathrm{loc}}$） |

结论一目了然：

**1.** **$d = 1$（欧氏量子力学）**：单点方差有限！增量方差 $\mathbb{E}[(\varphi(t)-\varphi(s))^2] = \frac{1}{m}(1 - e^{-m\lvert t-s\rvert}) \sim \lvert t-s\rvert$，由 Kolmogorov 连续性定理可知样本路径几乎必然是连续（且任意 $\alpha \lt 1/2$ 阶 Hölder 连续）的函数。这正是 Wiener 测度 / Ornstein–Uhlenbeck 过程——一维量子力学路径积分无需任何紫外重整化。

**2.** **$d \ge 2$（真正量子场论）**：$\sigma_\Lambda \to \infty$，说明场在单一点的涨落方差无穷大，**连续函数（甚至局部可积函数 $L^2_{\mathrm{loc}}$）在整个空间 $\mathcal{S}'(\mathbb{R}^d)$ 中的 $\mathrm{d}\mu_C$-测度严格等于 $0$**。典型场是真分布，不能逐点取值，因而相互作用项 $\varphi(x)^4$ 从定义上就不存在——把两个分布逐点相乘是没有意义的。

### 2.4 $d = 2$ 的 Wick 排序奇迹与 $d = 3, 4$ 的真正重整化门槛

为了给相互作用 $\int_V \varphi(x)^4\,\mathrm{d}^d x$ 赋义，最简单的办法是把截断场 $\varphi_\Lambda(x)$ 按概率论 Hermite 多项式 $\mathrm{He}_n$ 做**正交化减除**，即**Wick 排序（正规序）**：

$$\colon\!\varphi_\Lambda^n(x)\!\colon \;\equiv\; \sigma_\Lambda^{n/2}\,\mathrm{He}_n\!\left(\frac{\varphi_\Lambda(x)}{\sqrt{\sigma_\Lambda}}\right),$$

其中 $\mathrm{He}_2(u) = u^2 - 1$，$\mathrm{He}_4(u) = u^4 - 6u^2 + 3$，展开即得

$$\colon\!\varphi_\Lambda^2(x)\!\colon = \varphi_\Lambda(x)^2 - \sigma_\Lambda, \qquad \colon\!\varphi_\Lambda^4(x)\!\colon = \varphi_\Lambda(x)^4 - 6\sigma_\Lambda\,\varphi_\Lambda(x)^2 + 3\sigma_\Lambda^2.$$

在图论上，Wick 排序恰好剔除了所有从同一顶点出发又回到同一顶点的自缠圈（tadpole），使得 $\mathbb{E}[\colon\!\varphi_\Lambda^n(x)\!\colon \colon\!\varphi_\Lambda^m(y)\!\colon] = \delta_{nm}\,n!\,C_\Lambda(x-y)^n$。现在检验它在 $\Lambda \to \infty$ 时是否在 $L^2(\mathrm{d}\mu_C)$ 中收敛——只需计算积分 $V_\Lambda = \int_\Omega \colon\!\varphi_\Lambda^4(x)\!\colon\,\mathrm{d}^d x$（$\Omega \subset \mathbb{R}^d$ 有界）的方差：

$$\mathbb{E}\!\left[V_\Lambda^2\right] = 24 \int_{\Omega \times \Omega} C_\Lambda(x - y)^4\,\mathrm{d}^d x\,\mathrm{d}^d y.$$

短距离 $r = \lvert x - y\rvert \to 0$ 时自由传播子的渐近行为决定了这个积分是否收敛：

**1.** **$d = 2$**：$C(r) \sim -\frac{1}{2\pi}\ln(mr)$，而 $\int_0^1 (\ln r)^4\, r\,\mathrm{d}r \lt \infty$！因此 $V_\Lambda$ 在 $L^2(\mathrm{d}\mu_C)$ 中有极限 $V = \int_\Omega \colon\!\varphi^4(x)\!\colon\,\mathrm{d}^2 x$。但这里藏着一个微妙陷阱：虽然 $\varphi_\Lambda^4 \ge 0$，减去 $-6\sigma_\Lambda \varphi_\Lambda^2$ 后 $\colon\!\varphi_\Lambda^4\!\colon = (\varphi_\Lambda^2 - 3\sigma_\Lambda)^2 - 6\sigma_\Lambda^2$ 的**下界是 $-6\sigma_\Lambda^2 \sim -(\ln\Lambda)^2 \to -\infty$**，看似会导致 $e^{-\lambda V_\Lambda}$ 爆炸！救场的是 **Nelson 超压缩估计**（hypercontractivity）：大负值区域的测度像高斯尾一样按 $\exp(-c\Lambda^\alpha)$ 衰减，压过了 $\exp(+6\lambda\lvert\Omega\rvert\sigma_\Lambda^2) \sim \exp(c'(\ln\Lambda)^2)$，从而 $e^{-\lambda V} \in L^p(\mathrm{d}\mu_C)$ 对所有 $p \lt \infty$ 成立！这正是 $P(\varphi)_2$（任意下有界多项式相互作用）一举建成的分析核心。

**2.** **$d = 3$ 与 $d = 4$**：在 $d = 3$，$C(r) = \frac{e^{-mr}}{4\pi r}$，于是 $C(r)^4 r^2\,\mathrm{d}r \sim r^{-2}\,\mathrm{d}r$ 发散——甚至三阶收缩 $C(r)^3 r^2\,\mathrm{d}r \sim r^{-1}\,\mathrm{d}r$ 也对数发散（这正是 $\phi^4_3$ 的二圈质量抵消项 $\delta m^2 \sim \lambda^2\ln\Lambda$）。在 $d = 4$，$C(r) \sim \frac{1}{4\pi^2 r^2}$，连 $C(r)^2 r^3\,\mathrm{d}r \sim r^{-1}\,\mathrm{d}r$ 都发散，且相互作用耦合 $\lambda$ 无量纲，每一阶都有新的发散。此时单靠一步 Wick 排序彻底失效，相互作用测度甚至与自由高斯测度 $\mathrm{d}\mu_C$ **相互奇异**（没有 Radon–Nikodym 密度）——必须动用**多尺度重整化群**逐壳层积分并同步调整抵消项。

---

## 3. Osterwalder–Schrader 反射正性、传递矩阵与质量间隙

在 [08 篇](08-constructive-qft-triviality.md)第 2.2 节，我们把 Osterwalder–Schrader（OS）公理作为欧氏与闵氏之间的黑盒桥梁引用。现在把这座桥里最关键的齿轮——**反射正性如何生出希尔伯特空间、正定 Hamiltonian 与质量间隙**——完全拆开推导。

### 3.1 时间反射与反射正性

将欧氏时空点写成 $x = (t, \vec x) \in \mathbb{R} \times \mathbb{R}^{d-1}$，定义关于 $t = 0$ 超平面的**时间反射** $\Theta(t, \vec x) = (-t, \vec x)$。它诱导了场泛函上的映射：

$$(\Theta F)[\varphi] \;\equiv\; F[\varphi \circ \Theta].$$

例如对单点抹开场 $F[\varphi] = \langle\varphi, f\rangle$，有 $(\Theta F)[\varphi] = \langle\varphi, f \circ \Theta\rangle$。记 $\mathcal{E}_+$ 为所有只依赖于正欧氏时间半空间 $\{t \gt 0\}$ 场构型的可测（例如多项式或有界）泛函代数。

设 $\mathrm{d}\mu$ 是 $\mathcal{S}'(\mathbb{R}^d)$ 上满足欧氏平移不变与时间反射不变（$\Theta_*\mu = \mu$）的概率测度，记期望值为 $\langle \cdot \rangle_{\mathrm{E}}$。称 $\mathrm{d}\mu$ 满足**反射正性（Reflection Positivity, RP）**，如果对任意 $F \in \mathcal{E}_+$，

$$\left\langle \overline{\Theta F},\, F \right\rangle_{\mathrm{E}} \;\ge\; 0.$$

**自由高斯场的验证**：取 $F[\varphi] = \sum_j c_j \langle\varphi, f_j\rangle$，其中 $f_j$ 支集都在 $t \gt 0$。则

$$\left\langle \overline{\Theta F},\, F \right\rangle_{\mathrm{E}} = \sum_{j,l} \bar c_j c_l \int_{t,s \gt 0} \overline{f_j(t, \vec x)}\,C(t + s, \vec x - \vec y)\,f_l(s, \vec y)\,\mathrm{d}t\,\mathrm{d}\vec x\,\mathrm{d}s\,\mathrm{d}\vec y.$$

利用留数定理把自由传播子对时间动量 $k_0$ 积出（对 $t + s \gt 0$）：

$$\int_{-\infty}^{\infty} \frac{\mathrm{d}k_0}{2\pi}\,\frac{e^{ik_0(t + s)}}{k_0^2 + \omega_{\vec k}^2} = \frac{1}{2\omega_{\vec k}}\,e^{-\omega_{\vec k}(t + s)} = \frac{1}{2\omega_{\vec k}}\,e^{-\omega_{\vec k} t}\,e^{-\omega_{\vec k} s}, \qquad \omega_{\vec k} = \sqrt{\lvert\vec k\rvert^2 + m^2}.$$

于是上式化为严格的模长平方积分：

$$\left\langle \overline{\Theta F},\, F \right\rangle_{\mathrm{E}} = \int_{\mathbb{R}^{d-1}} \frac{\mathrm{d}^{d-1}k}{(2\pi)^{d-1}}\,\frac{1}{2\omega_{\vec k}}\,\left\lvert \sum_j c_j \int_0^\infty e^{-\omega_{\vec k} t}\,\hat f_j(t, \vec k)\,\mathrm{d}t \right\rvert^2 \;\ge\; 0!$$

进而，对任意局域势能相互作用 $V = \int_{\mathbb{R}^d} P(\varphi(x))\,\mathrm{d}^d x$，总相互作用在 $t = 0$ 超平面处干净地裂成两半 $V = V_+ + V_-$，其中 $V_- = \Theta V_+$，于是 $e^{-V} = (\Theta e^{-V_+})\,e^{-V_+}$。把 $F$ 替换为 $F\,e^{-V_+}$ 后仍属于 $\mathcal{E}_+$，故局域相互作用自动保持反射正性！反过来说，**高阶导数项或非局域动量截断通常会破坏反射正性**，这正是正则化方案必须极其小心的原因。

### 3.2 GNS 商构造：物理 Hilbert 空间与收缩半群 $e^{-\tau H}$

在 $\mathcal{E}_+$ 上定义半正定半双线性型（采用物理惯例：第一变量共轭线性，第二变量线性）：

$$(F, G)_{\mathrm{OS}} \;\equiv\; \left\langle \overline{\Theta F},\, G \right\rangle_{\mathrm{E}}.$$

反射正性保证 $(F, F)_{\mathrm{OS}} \ge 0$，于是 Cauchy–Schwarz 不等式 $\lvert(F, G)_{\mathrm{OS}}\rvert^2 \le (F, F)_{\mathrm{OS}}(G, G)_{\mathrm{OS}}$ 立即成立。据此按 GNS 构造三步造出物理量子力学：

**1. 商掉零模并完备化**：定义零向量子空间 $\mathcal{N} \equiv \{F \in \mathcal{E}_+ \colon (F, F)_{\mathrm{OS}} = 0\}$。由 Cauchy–Schwarz，$\mathcal{N}$ 是线性子空间（若 $F \in \mathcal{N}$ 则对一切 $G \in \mathcal{E}_+$ 有 $(F, G)_{\mathrm{OS}} = 0$）。对商空间 $\mathcal{E}_+ / \mathcal{N}$ 赋予内积 $([F], [G])_{\mathrm{OS}} = (F, G)_{\mathrm{OS}}$ 并按范数 $\lVert[F]\rVert_{\mathrm{OS}} = \sqrt{(F, F)_{\mathrm{OS}}}$ 完备化，即得**物理 Hilbert 空间 $\mathcal{H}$**。常泛函 $1 \in \mathcal{E}_+$ 的等价类 $\Omega = [1]$ 满足 $\lVert\Omega\rVert_{\mathrm{OS}} = 1$，即为**物理真空态**。

**2. 欧氏时间平移成为对称算符**：对 $\tau \ge 0$，定义正方向欧氏时间平移 $(T_\tau F)[\varphi] \equiv F[\varphi(\cdot + (\tau, \vec 0))]$，它把支集在 $\{t \gt 0\}$ 的泛函推向 $\{t \gt \tau\} \subset \{t \gt 0\}$，因而保持 $\mathcal{E}_+$ 不变，且满足半群律 $T_{\tau_1} T_{\tau_2} = T_{\tau_1+\tau_2}$、$T_0 = \mathbf{1}$。直接核对它与反射 $\Theta$ 的交换关系：$\Theta T_\tau = T_{-\tau}\Theta$。利用欧氏测度的平移不变性（$T_\tau$ 在 $L^2(\mathrm{d}\mu)$ 上是幺正的，故 $T_\tau^\dagger = T_{-\tau}$），得到**对称性**：

$$(F, T_\tau G)_{\mathrm{OS}} = \left\langle \overline{\Theta F},\, T_\tau G \right\rangle_{\mathrm{E}} = \left\langle \overline{T_{-\tau}\Theta F},\, G \right\rangle_{\mathrm{E}} = \left\langle \overline{\Theta T_\tau F},\, G \right\rangle_{\mathrm{E}} = (T_\tau F, G)_{\mathrm{OS}}.$$

**3. 迭代 Cauchy–Schwarz 证明压缩性 $\lVert T_\tau\rVert \le 1$ 与 $H \ge 0$**：对任意 $F \in \mathcal{E}_+ \cap L^2(\mathrm{d}\mu)$，将对称性与 OS-Cauchy–Schwarz 结合：

$$\lVert T_\tau F\rVert_{\mathrm{OS}}^2 = (T_\tau F, T_\tau F)_{\mathrm{OS}} = (F, T_{2\tau} F)_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}\,\lVert T_{2\tau} F\rVert_{\mathrm{OS}},$$

即核心递推不等式

$$\lVert T_\tau F\rVert_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}^{1/2}\,\lVert T_{2\tau} F\rVert_{\mathrm{OS}}^{1/2}.$$

把 $\tau$ 依次换为 $2\tau, 4\tau, \dots, 2^{n-1}\tau$ 迭代 $n$ 次，得

$$\lVert T_\tau F\rVert_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}^{1 - 2^{-n}}\,\lVert T_{2^n\tau} F\rVert_{\mathrm{OS}}^{2^{-n}}.$$

另一方面，对任意 $s \ge 0$，由普通 $L^2(\mathrm{d}\mu)$ 上的 Cauchy–Schwarz 不等式以及 $\Theta, T_s$ 保持测度 $\mathrm{d}\mu$，有完全不依赖 $s$ 的一致上界：

$$\lVert T_s F\rVert_{\mathrm{OS}}^2 = \left\langle \overline{\Theta T_s F},\, T_s F \right\rangle_{\mathrm{E}} \le \lVert \Theta T_s F\rVert_{L^2(\mathrm{E})}\,\lVert T_s F\rVert_{L^2(\mathrm{E})} = \lVert F\rVert_{L^2(\mathrm{E})}^2.$$

代入上式并令 $n \to \infty$（因 $\lVert F\rVert_{L^2(\mathrm{E})}^{2^{-n}} \to 1$），立即证得

$$\lVert T_\tau F\rVert_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}.$$

这一不等式一石二鸟：首先，它保证 $F \in \mathcal{N} \implies T_\tau F \in \mathcal{N}$，于是 $T_\tau$ 良定义地降到商空间并唯一延拓为 $\mathcal{H}$ 上的有界自伴算符；其次，因为 $T_\tau = T_{\tau/2}^2 \ge 0$ 且 $\lVert T_\tau\rVert \le 1$，算符谱满足 $\sigma(T_\tau) \subset [0, 1]$。由 Hille–Yosida 半群定理（配合强连续性），存在唯一的正定自伴算符（**物理 Hamiltonian**）$H \ge 0$，使得

$$T_\tau = e^{-\tau H}, \qquad H\Omega = 0.$$

这就是为什么欧氏时空里的一个几何不等式（反射正性），竟然等价于量子力学里**概率非负（Hilbert 空间正定内积）与能量下有界（$H \ge 0$）**两条最基本的物理支柱！

### 3.3 质量间隙 $\Delta \gt 0$ 的谱刻画与格点传递矩阵

设 $\mathcal{H}$ 上自伴算符 $H \ge 0$ 有唯一真空基态 $\Omega$（$H\Omega = 0$）。称理论具有**质量间隙 $\Delta \gt 0$**，是指 $H$ 的谱在真空之上存在正空隙：

$$\sigma(H) \subset \{0\} \cup [\Delta, \infty).$$

对任意 $F \in \mathcal{E}_+$，减去真空期望值得到正交于真空的向量 $\psi_F \equiv [F] - (\Omega, [F])_{\mathrm{OS}}\,\Omega \in \Omega^\perp$。根据自伴算符谱定理（[分析与 PDE 第 2 章](../../../analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)），存在支撑在 $\sigma(H) \setminus \{0\} \subset [\Delta, \infty)$ 上的正 Borel 谱测度 $\mathrm{d}\nu_F(E)$（总质量 $\int \mathrm{d}\nu_F(E) = \lVert\psi_F\rVert_{\mathrm{OS}}^2$），使得**连通两点关联函数**满足精确的谱表示与指数衰减上界：

$$\left\langle \overline{\Theta F},\, T_\tau F \right\rangle_{\mathrm{E},\,\mathrm{conn}} = (\psi_F,\, e^{-\tau H}\psi_F)_{\mathrm{OS}} = \int_{\Delta}^{\infty} e^{-\tau E}\,\mathrm{d}\nu_F(E) \le e^{-\Delta \tau}\,\lVert\psi_F\rVert_{\mathrm{OS}}^2.$$

反之亦然：若对 $\mathcal{H}$ 中稠密一族算符 $F$，连通关联函数 $\langle \overline{\Theta F}, T_\tau F\rangle_{\mathrm{E},\,\mathrm{conn}}$ 在 $\tau \to \infty$ 时以 $O(e^{-\Delta \tau})$ 指数衰减，则由上述正测度积分可知 $\nu_F((0, \Delta)) = 0$，从而 $\sigma(H) \cap (0, \Delta) = \emptyset$，必有质量间隙 $\ge \Delta$！因此：

$$\text{质量间隙 } \Delta \gt 0 \quad \Longleftrightarrow \quad \text{欧氏连通关联函数的指数衰减（短程关联）}.$$

在格距为 $a$ 的欧氏格点理论中（[09 篇](09-lattice-field-theory.md)），连续时间平移 $e^{-\tau H}$ 变为离散一步平移——**传递矩阵（transfer matrix）** $T = e^{-a H}$。Osterwalder–Seiler（1978）证明了 Wilson 格点规范作用量在格点超平面（或半格点超平面）反射下严格满足反射正性，从而存在正定自伴传递矩阵 $T$。记 $T$ 的最大本征值为 $\lambda_0(a)$（真空，对应 $E_0 = 0$），次大本征值为 $\lambda_1(a) \lt \lambda_0(a)$（第一激发态，即最轻胶球），则格点质量间隙为 $\Delta_{\mathrm{lat}}(a) = -\ln(\lambda_1(a)/\lambda_0(a))$，而**物理质量间隙**是连续极限下的比值：

$$\Delta_{\mathrm{phys}} = -\lim_{a \to 0}\frac{1}{a}\ln\!\left(\frac{\lambda_1(a)}{\lambda_0(a)}\right) = \lim_{a \to 0}\frac{\Delta_{\mathrm{lat}}(a)}{a}.$$

这一公式把千禧年难题的精准难度写在了纸面上：要让 $\Delta_{\mathrm{phys}} \in (0, \infty)$，在 $a \to 0$ 时必须让 $\lambda_1(a)/\lambda_0(a) = 1 - a\Delta_{\mathrm{phys}} + o(a)$——格点关联长度 $\xi_{\mathrm{lat}}(a) = \Delta_{\mathrm{lat}}(a)^{-1} \sim (a\Delta_{\mathrm{phys}})^{-1}$ 必须精确地按 $1/a$ 发散（趋近二阶相变临界点），但又不能发散得比 $1/a$ 更快（否则 $\Delta_{\mathrm{phys}} = 0$，退化为无质量理论）。

---

## 4. 严格多尺度重整化群：协方差分解、块自旋与簇展开

微扰论把所有动量一次性积掉，结果在 $d \ge 3$ 撞上发散与阶乘增长；单尺度的统计力学展开又只能在极强耦合或极大质量处收敛。为了把 Wilson 逐壳层积分的物理直觉变成可以写进定理的数学机器，现代构造性重整化群（以 Glimm–Jaffe 相胞展开、Rivasseau 多尺度分析以及 Bauerschmidt–Brydges–Slade（BBS）有限程 RG 为代表）建立在三块基石之上。

### 4.1 有限程多尺度协方差分解

在 Wilson 的教科书版本里，我们用尖锐动量截断把场分成快模式 $\Lambda/L \lt \lvert p\rvert \le \Lambda$ 与慢模式 $\lvert p\rvert \le \Lambda/L$。但尖锐动量截断在位置空间里像 $\sin(\Lambda r)/r$ 一样按幂律缓慢衰减并剧烈震荡——这会**彻底摧毁位置空间的局域性**，让远处的场强行耦合在一起，导致集群估计极难控制。

**BBS 有限程协方差分解**（Brydges–Guadagni–Mitter 2004；Bauerschmidt–Brydges–Slade 2019）从根本上解决了这一痛点。固定尺度因子 $L \gt 1$（通常取大整数），可以将自由协方差 $C = (-\Delta + m^2)^{-1}$（在连续空间或单位格点 $\mathbb{Z}^d$ 上）分解为无穷多个正半定算符之和：

$$C = \sum_{k=0}^{\infty} \Gamma_k,$$

使得每一层的涨落协方差 $\Gamma_k(x - y)$ 同时满足三条黄金性质：

**1. 正半定性**：每个 $\Gamma_k \ge 0$ 都是合法的高斯协方差算符，因而定义独立的自由涨落高斯测度 $\mathrm{d}\mu_{\Gamma_k}$。

**2. 严格有限程（Strictly finite range）**：

$$\Gamma_k(x - y) = 0, \qquad \forall \lvert x - y\rvert \gt \frac{1}{2} L^{k+1}.$$

这一条奇迹般地通过波动方程的有限传播速度来构造（利用恒等式 $(-\Delta + m^2)^{-1} = \int_0^\infty \cos(t\sqrt{-\Delta})\,\hat g_m(t)\,\mathrm{d}t$ 并将时间变量 $t$ 按区间 $[L^k, L^{k+1}]$ 分段切分——在时间 $t \le \frac{1}{2}L^{k+1}$ 内，波前绝对传不到 $\frac{1}{2}L^{k+1}$ 之外！）。严格有限程意味着：**在尺度 $k$ 上，距离超过 $\frac{1}{2}L^{k+1}$ 的两个区域的涨落场 $\zeta_k$ 是严格统计独立的**！

**3. 尺度标度估计**：$\Gamma_k$ 实质上集中在动量壳层 $L^{-k-1} \lesssim \lvert p\rvert \lesssim L^{-k}$ 内，其导数满足逐层标度界

$$\left\lvert \nabla^\alpha \Gamma_k(x - y) \right\rvert \le c_\alpha\, L^{-(d - 2 + \lvert\alpha\rvert) k}\,\left(1 + m^2 L^{2k}\right)^{-M},$$

其中 $M$ 可任意大（一旦长度尺度 $L^k$ 越过质量倒数 $m^{-1}$，涨落协方差立刻被迅速压死）。

### 4.2 高斯卷积与精确递推 RG 映射

高斯测度有一条最朴素却威力无穷的代数性质——**卷积律**：若 $\varphi_1 \sim \mu_{C_1}$ 与 $\varphi_2 \sim \mu_{C_2}$ 是两个相互独立的高斯随机场，则它们的和服从协方差相加的高斯分布：

$$\varphi_1 + \varphi_2 \;\sim\; \mu_{C_1 + C_2}, \qquad \text{即} \quad \mu_{C_1} * \mu_{C_2} = \mu_{C_1 + C_2}.$$

（证明见自检问题 3。）将其反复应用于协方差分解 $C = \sum_{k=0}^\infty \Gamma_k$，记余项协方差 $C_{k+1} = \sum_{j=k+1}^\infty \Gamma_j$，则每一层的总场都可以严格拆分为"慢背景场 + 独立尺度-$k$ 涨落场"：

$$\varphi_k = \varphi_{k+1} + \zeta_k, \qquad \varphi_{k+1} \sim \mu_{C_{k+1}},\quad \zeta_k \sim \mu_{\Gamma_k}\text{（独立）}.$$

于是，交互理论的完整配分函数 $Z = \int Z_0(\varphi)\,\mathrm{d}\mu_C(\varphi)$（其中 $Z_0(\varphi) = e^{-V_0(\varphi)}$）被转化为一个**没有任何近似的精确递推重整化群映射**：

$$Z_{k+1}(\varphi_{k+1}) = \int Z_k(\varphi_{k+1} + \zeta_k)\,\mathrm{d}\mu_{\Gamma_k}(\zeta_k), \qquad k = 0, 1, 2, \dots$$

把无穷维的强奇异积分拆成一串良定义的、每次只跨过一个固定比率 $L$ 的**有界动量壳层积分**！在每一层 $k$，把 $Z_k$ 分解为显式的局域有效势（保留所有相关与边际耦合：质量 $m_k^2$、四次耦合 $g_k$、波函数重整化 $z_k$）与高阶无关余项；微扰计算只用于算清楚低阶耦合流 $(m_k^2, g_k, z_k) \mapsto (m_{k+1}^2, g_{k+1}, z_{k+1})$，而所有非微扰余项被统一打包进下面要讲的**聚合物坐标**中严格估计上界。

### 4.3 聚合物展开、Kotecký–Preiss 判据与簇展开

把尺度 $k$ 的时空网格按边长 $L^k$ 划分成不相交的超立方块 $B$（块自旋的几何载体）。把每一块上的误差从主导有效作用量 $e^{-V_k(B, \varphi)}$ 中剥离出来，利用恒等式 $\prod_B (e^{-V_k(B)} + R_B) = \sum_X (\prod_{B\notin X} e^{-V_k(B)}) \prod_{B\in X} R_B$，并按连通分支合并，就把配分函数改写成**聚合物气体的巨配分函数**（polymer representation）：

$$Z_k(\varphi) = \sum_{\{X_i\}\text{ 互不相交}} \left(\prod_{B \notin \bigcup_i X_i} e^{-V_k(B, \varphi)}\right) \prod_i K_k(X_i, \varphi).$$

这里每个 $X_i$ 是由若干相邻 $L^k$-块拼成的连通区域，称为**聚合物（polymer）**；权重 $K_k(X_i, \varphi)$ 称为**活性（activity）**，衡量该区域偏离主导有效作用量的程度。严格有限程分解 $\Gamma_k$ 的威力在这里完全爆发：因为相距超过 $\frac{1}{2}L^{k+1}$ 的两个聚合物所涉及的涨落场 $\zeta_k$ 严格独立，做完一步高斯积分 $\int (\cdots)\mathrm{d}\mu_{\Gamma_k}(\zeta_k)$ 后，远处聚合物直接**因式分解**，只有彼此距离在 $L^{k+1}$ 之内的聚合物才会融合成更大的下一层聚合物！

为了取对数 $\ln Z$（算出自由能密度与连通关联函数），我们用抽象聚合物气体理论的核心定理：

**定理（Kotecký–Preiss 簇展开收敛判据，1986）**：考虑聚合物配分函数 $\Xi = \sum_{\{X_i\}\text{ 相容}} \prod_i K(X_i)$（两聚合物相容指互不交叠/不邻接，记不相容为 $X \not\sim Y$）。若存在正函数 $a(X) \gt 0$，使得对任意聚合物 $Y$ 均有

$$\sum_{X \not\sim Y} \lvert K(X)\rvert\, e^{a(X)} \le a(Y),$$

则 $\ln \Xi$ 的形式级数（**簇展开 / Mayer 展开**）绝对收敛：

$$\ln \Xi = \sum_{n=1}^{\infty} \frac{1}{n!} \sum_{X_1,\dots,X_n} \phi^T(X_1,\dots,X_n)\prod_{i=1}^n K(X_i),$$

其中 Ursell 函数 $\phi^T(X_1,\dots,X_n)$ 仅当 $\{X_1,\dots,X_n\}$ 构成一个**连通簇**时才非零！

只要活性满足指数小上界 $\lvert K(X)\rvert \le e^{-c\lvert X\rvert}$（$c$ 足够大，足以压过连通聚合物的组合熵 $e^{c_0\lvert X\rvert}$），Kotecký–Preiss 判据立即成立，并直接送出两大物理定理：

**1. 无穷体积极限存在**：自由能密度 $\frac{1}{\lvert\Lambda\rvert}\ln Z_\Lambda$ 由局域连通簇的平移不变级数给出，边界修正项按表面积与体积比趋于零。

**2. 关联函数指数衰减**：两点连通关联函数 $\langle O_x; O_y\rangle$ 对应 $\frac{\partial^2}{\partial h_x \partial h_y}\ln Z(h)\rvert_{h=0}$，只接收**同时碰触点 $x$ 与点 $y$ 的连通聚合物簇**的贡献。任何连接 $x$ 与 $y$ 的连通簇总尺寸至少为 $\lvert x - y\rvert$，因而总权重被 $e^{-c'\lvert x-y\rvert}$ 严格压制！

**这也彻底看清了 Osterwalder–Seiler 强耦合簇展开的成与败**：在 [09 篇](09-lattice-field-theory.md)第 4 节的 Wilson 格点规范理论中，当裸耦合极大（$\beta_L = 2N/g^2 \ll 1$）时，把每个 plaquette 权重展开成 $e^{\frac{\beta_L}{N}\mathrm{Re}\,\mathrm{Tr}\,U_p} = 1 + (e^{\frac{\beta_L}{N}\mathrm{Re}\,\mathrm{Tr}\,U_p} - 1)$，所得聚合物活性量级为 $\lvert K(X)\rvert \sim \beta_L^{\lvert X\rvert}$。只要 $\beta_L$ 足够小，Kotecký–Preiss 判据一步到位，直接严格证明了强耦合格点 Yang–Mills 的质量间隙与 Wilson 圈面积律！然而，连续极限受渐近自由支配，要求 $a \to 0$ 时 $g(a) \to 0$、即 $\beta_L \to \infty$——此时 $\beta_L^{\lvert X\rvert}$ 彻底爆炸，单尺度簇展开完全崩溃。要把簇展开救活到 $g(a) \to 0$ 的紫外区，必须先把标量场的多尺度 RG 改造成**尊重局域规范不变性的非阿贝尔版本**。

---

## 5. Balaban 纲领：四维格点规范理论的小场/大场拆分

为什么不能直接把第 4 节的标量场有限程 RG 照搬到四维 Yang–Mills 理论？面前拦着三座大山：

**1. 局域规范不变性**：天真地对规范势 $A_\mu$ 施加动量截断或线性协方差分解，会显式破坏局域规范对称性，在有效作用量里生出破坏规范不变性的胶子质量抵消项与非物理纵极化耦合。

**2. 非线性紧致流形**：Wilson 格点理论（[09 篇](09-lattice-field-theory.md)）的基本变量是紧致李群上的链接变量 $U_\mu(x) \in \mathrm{SU}(N)$，而不是线性向量空间 $\mathbb{R}$。你根本没法写 $U = U_{\text{slow}} + \zeta$，因为两个 $\mathrm{SU}(N)$ 矩阵相加不再属于 $\mathrm{SU}(N)$！

**3. 规范冗余零模**：Yang–Mills 作用量的二次型沿纯规范轨道恒为零，不做局域规范固定就没有可逆的涨落传播子。

Tadeusz Balaban 在 1984–1989 年间发展出一套极其精密的多尺度格点规范重整化群架构（后由 Jonathan Dimock 在 *The renormalization group according to Balaban I–III* 中系统重整与明晰化）。它的每一步 RG 粗粒化（从精细格点 $\mathbb{Z}^d$ 到粗化 $L$ 倍的格点 $L\mathbb{Z}^d$）由四个环环相扣的环节构成。

### 5.1 规范协变块自旋平均

对每个粗格点 $y \in L\mathbb{Z}^4$，划定以其为中心的 $L \times L \times L \times L$ 超立方块 $B(y)$。为了从精细链接构型 $U$ 构造粗格点上的链接变量 $V_\mu(y) \in \mathrm{SU}(N)$，我们不能把块内各条精细链接直接做算术平均——因为起点和终点不同，它们在定域规范变换 $U_\mu(x) \to \Omega(x)U_\mu(x)\Omega^\dagger(x+\hat\mu)$ 下带着不同的 $\Omega(x)$ 因子，相加后规范协变性全毁！

Balaban 的做法是**平行输运后再平均**：对 $B(y)$ 内的每个点 $x$，选定一条从 $y$ 走到 $x$ 的标准折线、再沿 $\hat\mu$ 方向走 $L$ 步到达 $x + L\hat\mu \in B(y + L\hat\mu)$、最后沿对称折线回到粗格点 $y + L\hat\mu$。把沿该路径的精细链接依次相乘得到路径有序积 $U(\gamma_x)$，它在规范变换下统一按粗格点两端变换：

$$U(\gamma_x) \;\longrightarrow\; \Omega(y)\,U(\gamma_x)\,\Omega^\dagger(y + L\hat\mu).$$

再对块内所有 $x \in B(y)$ 取平均并投影回 $\mathrm{SU}(N)$（在小场区，所有 $U(\gamma_x)$ 都紧挨在一起，群流形上的质心/投影唯一光滑），记此映射为 $Q(U)_\mu(y)$。接着把粗化约束（可以是 $\delta$-约束或带参数 $a_0$ 的高斯抹开核 $\exp\!\left(-\frac{a_0}{2g_k^2}\lVert V_\mu(y) - Q(U)_\mu(y)\rVert_{\mathrm{HS}}^2\right)$）插入路径积分。因为 $Q(U^\Omega) = \Omega V \Omega^\dagger$，**精确的格点定域规范不变性在每一个重整化能标 $k$ 上都被原封不动地保留了下来**！

### 5.2 块内规范固定与协变涨落传播子

给定粗格场 $V$，先求解受约束的经典格点 Yang–Mills 变分问题，找到使 Wilson 作用量取极小的经典插值背景场 $B = B[V]$（满足 $Q(B) = V$）。在小场区把精细链接写成背景场乘以李代数涨落指数：

$$U_\mu(x) = e^{i g_k A_\mu(x)}\,B_\mu(x), \qquad A_\mu(x) \in \mathfrak{su}(N).$$

为了消除块内精细规范自由度（同时不影响粗格点 $y$ 上的规范对称性），在每个块 $B(y)$ 内部施加**块内轴向规范（沿生成树把链接定为 $\mathbf{1}$）或背景 Landau 规范**，并严格引入相应的 **Faddeev–Popov 行列式** $\det M_{\mathrm{FP}}(B, A)$。

完成规范固定后，精细涨落 $A$ 的二次型变成一个严格正定的**背景协变拉普拉斯算符** $\Delta_B$（粗格块约束 $Q(U) \approx V$ 天然为它提供了尺度 $L^{-2}$ 的红外质量截断！）。其格林函数 $C_k(B) = \Delta_B^{-1}$ 在距离大于 $L$ 时按 $e^{-c\lvert x-y\rvert/L}$ 指数衰减——它就是规范场里取代标量 $\Gamma_k$ 的**规范协变涨落传播子**！

### 5.3 小场区与大场区拆分（Balaban 纲领的心脏）

上述指数映射 $U_\mu = e^{ig_k A_\mu} B_\mu$ 与高斯微扰展开，只有在场涨落很小时才合法；而路径积分毕竟要积遍整个紧致群 $\mathrm{SU}(N)$，总存在局部涨落极大、矩阵远离单位元的构型。Balaban 纲领最精彩的思想，就是在每一层 $k$ 上对每个时空块引入特征函数 $\chi_k$ 与 $1 - \chi_k$，把积分域干净地劈成两半——**小场区（Small-field region）$\Omega_k$** 与**大场区（Large-field region）$\Omega_k^c$**。

记重标度后的格点场强为 $F_p$（满足 $U_p = \exp(ig_k F_p)$，于是小场时 $\lVert U_p - \mathbf{1}\rVert_{\mathrm{HS}} \approx g_k \lVert F_p\rVert_{\mathrm{HS}}$），选取指数参数 $0 \lt \delta \lt 1$（例如 $\delta = 1/4$ 或 $p_0(g_k) = c\lvert\ln g_k\rvert^p$ 型的对数阈值），按如下判据划分：

**1. 小场区 $\Omega_k$（$\lVert F_p\rVert_{\mathrm{HS}} \le g_k^{-\delta}$，等价于 $\lVert U_p - \mathbf{1}\rVert_{\mathrm{HS}} \lesssim g_k^{1-\delta}$）**：

由于 $1 - \delta \gt 0$，只要跑动耦合 $g_k \ll 1$，就有 $g_k^{1-\delta} \ll 1$。这意味着小场区内的所有 plaquette 都紧贴单位矩阵 $\mathbf{1}$！此时：

- 指数映射 $U = e^{ig_k A}B$ 是良定义的局部微分同胚，紧致李群被安全地线性化，没有全局拓扑（如 Gribov 拷贝）干扰；
- 作用量里的非阿贝尔相互作用项 $g_k A^3, g_k^2 A^4$ 的大小最多被 $g_k^{1-3\delta}, g_k^{2-4\delta}$ 压制（取 $\delta \lt 1/3$ 即可），因而都是高斯测度 $\mathrm{d}\mu_{C_k(B)}(A)$ 的极小微扰；
- 积掉涨落场 $A$ 后，重整化流严格复现渐近自由的微扰 $\beta$ 函数（以 [08 篇](08-constructive-qft-triviality.md)记号 $\beta(g) = -\frac{b_0 g^3}{16\pi^2}$，纯规范 $b_0 = \frac{11}{3}N \gt 0$）：每向红外粗粒化一步（尺度放大 $L$ 倍），逆耦合平方减小

$$\frac{1}{g_{k+1}^2} = \frac{1}{g_k^2} - \frac{b_0}{8\pi^2}\ln L + O(g_k^2).$$

反过来从固定短距离物理标度（设耦合 $g_{\mathrm{phys}} \ll 1$）往紫外回推 $K$ 步到格距 $a = L^{-K} \to 0$，裸耦合按 $g_0^2(a) \sim \frac{8\pi^2}{b_0 K \ln L} \to 0$ 趋于零——**渐近自由保证了越往紫外走，小场微扰展开越精准**！

**2. 大场区 $\Omega_k^c$（存在 plaquette 满足 $\lVert F_p\rVert_{\mathrm{HS}} \gt g_k^{-\delta}$，即 $\lVert U_p - \mathbf{1}\rVert_{\mathrm{HS}} \gt g_k^{1-\delta}$）**：

在大场区，场可以跑到 $\mathrm{SU}(N)$ 的任何角落，微扰论彻底失效。Balaban 的策略极为干脆：**在大场区绝不做展开**，而是直接利用裸 Wilson 作用量的绝对正定性！注意对任意幺正矩阵 $U \in \mathrm{SU}(N)$，Hilbert–Schmidt 范数满足精确恒等式 $\lVert U - \mathbf{1}\rVert_{\mathrm{HS}}^2 = \mathrm{Tr}[(U-\mathbf{1})^\dagger(U-\mathbf{1})] = 2N(1 - \frac{1}{N}\mathrm{Re}\,\mathrm{Tr}\,U)$，因此 [09 篇](09-lattice-field-theory.md)的 Wilson 作用量（按定向 plaquette 求和）正是

$$S_W = \frac{1}{2g_k^2}\sum_{p\text{ 定向}} \lVert U_p - \mathbf{1}\rVert_{\mathrm{HS}}^2.$$

只要一块内出现一个大场 plaquette，其 Boltzmann 权重就被死死压在

$$\exp\!\left(-\frac{1}{2g_k^2}\lVert U_p - \mathbf{1}\rVert_{\mathrm{HS}}^2\right) \;\le\; \exp\!\left(-\frac{1}{2}g_k^{-2\delta}\right)$$

之下！因为 $\delta \gt 0$，当 $g_k \to 0$ 时，$e^{-\frac{1}{2}g_k^{-2\delta}}$ 比 $g_k$ 的任何幂次都小！这就像把所有稀有的大场时空孤岛（包括瞬子、大涨落等一切非微扰事件）封装成活性极小（$\sim e^{-c g_k^{-2\delta}}$）的**大场聚合物**，直接喂进第 4.3 节的簇展开里——大场聚合物因为过于稀有而无法连通渗流！

仔细品味这里的双重不等式 $0 \lt \delta \lt 1$：我们需要 $1 - \delta \gt 0$ 来让小场区线性化成功，同时需要 $\delta \gt 0$ 来让大场区被指数压死。**正是 $g_k \to 0$（渐近自由）才撑开了这道 $0 \lt \delta \lt 1$ 的黄金缝隙**！

### 5.4 紫外稳定性定理

经过数百页极其严苛的归纳估计，Balaban（1984–1989）在固定物理尺寸的有限四维环面 $T^4$ 上（尺寸小到满足全程 $g_k \ll 1$）建立了**一致紫外稳定性（Ultraviolet Stability）**：存在与格距 $a = L^{-K}$ 无关的有限常数 $c_-, c_+$，使得经过局部真空能减除后的配分函数满足

$$\exp\!\left(-c_- \lvert T^4\rvert\right) \;\le\; Z_{a, T^4} \;\le\; \exp\!\left(+c_+ \lvert T^4\rvert\right),$$

并且抹开的规范不变观测量生成泛函也满足与 $a \to 0$ 无关的一致界。（随后 Magnen–Rivasseau–Sénéor 在 1993 年使用相空间多尺度簇展开，在协变规范下独立给出了另一种四维 Yang–Mills 紫外稳定性证明。）这证明了一件极为深刻的事：四维非阿贝尔规范理论在紫外方向上确实是**严格良控的**——它不会像四维 $\phi^4$ 那样在 $a \to 0$ 时崩塌成自由场，也不会发生任何非微扰紫外失控。

---

## 6. 存在性、唯一性与质量间隙：三道关卡与 2026 前沿脉络

走到这里，我们终于具备足够的数学分辨率，来彻底厘清关于四维 Yang–Mills 与 QCD 严格构造中最容易被混淆的**三道独立数学关卡**。

### 6.1 三道关卡对照表

| 关卡 | 精确数学陈述 | 主要工具 / 证明机制 | 与前两关的逻辑关系 |
|---|---|---|---|
| **第一关：存在性（子列极限）** | 在递增盒子 $T^4_L$、格距 $a \to 0$ 下有一致 UV+IR 界，从而至少能抽出一个收敛子列，极限满足 OS/Wightman 公理 | Balaban 紫外稳定 + 红外一致界 + Prokhorov / Banach–Alaoglu 弱星紧致性 | 最低门槛：只保证极限点集合**非空** |
| **第二关：唯一性（全列收敛与方案无关）** | 所有子列收敛到**同一个**极限，且不依赖格点离散化方案（Wilson / Symanzik / 随机量化）或边界条件 | Cauchy 差估计、Schwinger–Dyson 方程唯一性、短距离 OPE / 全阶微扰匹配（注意重整子效应） | 紧致性**绝不**送出唯一性；没有它甚至无法断言构造出的对象就是唯一的物理 Yang–Mills |
| **第三关：质量间隙 $\Delta \gt 0$（与禁闭）** | 无穷体积极限下 Hamiltonian 谱满足 $\sigma(H) \subset \{0\} \cup [\Delta, \infty)$，连通关联函数以 $e^{-\Delta\tau}$ 指数衰减 | 需要横跨 $g_k \sim O(1)$ 强耦合红外的非微扰控制（在 $L \to \infty$ 与 $a \to 0$ 下全程保持衰减界） | 独立于前两关（自由无质量标量场存在且唯一，但 $\Delta = 0$）；正是 Clay 千禧年难题的核心卡点 |

逐关看清它们的数学实质：

**1. 为什么紧致性只给"存在性"，绝不给"唯一性"？**
只要一列欧氏概率测度 $\mu_{a, L}$（或对应的 Schwinger 函数列）对所有试探函数有一致矩界，泛函分析里的 Prokhorov 定理（概率测度的紧性）或 Banach–Alaoglu 定理（对偶空间闭单位球的弱星紧致性）就能直接抽出一串收敛子列 $(a_{n_j}, L_{n_j})$，其极限自动继承反射正性与欧氏协变性。但紧致性论证是一个纯存在性抽签机器：它既不排除两个不同子列收敛到两个不同理论，也不排除极限恰好退化成某个意料之外的平庸或无质量相——甚至如果不做额外的非平凡性验证（例如匹配渐近自由的短距离行为或高阶连通关联函数非零），一个自由高斯场也满足全部 OS 公理！

**2. Balaban 纲领究竟卡在哪里？——红外墙 $g_k \sim O(1)$**
回看第 5.3 节的小场/大场判据。随着 RG 步数 $k$ 增加、我们从极紫外 $a \to 0$ 向红外大尺度推进，跑动耦合 $g_k$ 不断增大。当长度尺度 $L^k$ 抵达动力学生成标度 $\Lambda_{\mathrm{YM}}^{-1}$ 时，耦合长到 $g_k \sim O(1)$。在这一瞬间，Balaban 机器的**两个引擎同时熄火**：

- **小场区失效**：阈值 $g_k^{1-\delta}$ 不再小，链接矩阵 $U_p$ 遍布整个 $\mathrm{SU}(N)$，指数线性化与微扰 $\beta$ 函数彻底崩塌；
- **大场区失效**：压制因子 $e^{-\frac{1}{2}g_k^{-2\delta}}$ 变成 $O(1)$ 常数，压不住连通聚合物的组合熵，大场孤岛开始互相接触并发生**渗流（percolation）**，簇展开停止收敛！

因此，Balaban 纲领打通了从 $a \to 0$ 到固定短距离（$L_{\mathrm{phys}} \ll \Lambda_{\mathrm{YM}}^{-1}$）的紫外前半程，而**红外强耦合后半程**（证明穿过 $g_k \sim O(1)$ 之后理论进入带质量间隙 $\Delta \sim \Lambda_{\mathrm{YM}} \gt 0$ 的禁闭相，且在无限体积 $L \to \infty$ 中保持稳定）至今没有公认的通用数学武器。

### 6.2 2026 年前沿脉络与 Post-Millennium Problem 4 升级

近年来的形式化证明与构造性场论进展，恰好把上述三道关卡的界线照得格外清晰：

**1. 2026 年底基于 Balaban 路线的 Lean 形式化纯 Yang–Mills 构造进展**
2026 年 10–11 月，出现了一系列基于 Balaban 多尺度格点 RG 框架、并结合 Lean 证明助手进行机器核验的四维纯 Yang–Mills 理论构造预印本。随后 Michael Douglas、Arthur Jaffe、Nissim 与 Rajasekaran 等学者对其数学含义作出了审慎而客观的评估：即便整套紫外与有限盒一致界经机器核验无误，这类通过紧致性论证（抽收敛子列）给出的构造，核心建立的是第一关的**子列存在性**（并探讨其短距离展开与各阶微扰 Yang–Mills 的匹配）；而**唯一性**（全序列收敛、不同子列与不同正则化方案给出同一理论）以及**红外质量间隙 $\Delta \gt 0$** 均依然悬而未决，并未解决 Clay 千禧年难题的全部要求。这也印证了机器形式化正在成为检验数百页构造性 RG 估计的新工具，但真正的概念障碍仍在红外强耦合物理本身。

**2. John Baez 的 *Post-Millennium Problem 4*：从纯 Yang–Mills 升级到两味无质量 QCD**
物理学家与数学物理学家 John Baez 在其 *Post-Millennium Problems* 系列中，将第四题（对应 Yang–Mills 千禧年难题）推向了更贴近真实自然界的高度：

- **主目标（两味无质量 QCD）**：不仅要在 $\mathbb{R}^4$ 上严格构造含两味无质量夸克（$u, d$ 夸克，$m_q = 0$）的 $\mathrm{SU}(3)$ 量子色动力学并证明其**唯一性**，还要严格证明它的两大红外非微扰支柱——**色禁闭（confinement）**与**手征对称性自发破缺（spontaneous chiral symmetry breaking）**（物理机制与有效拉氏量见 [QCD 手征对称性破缺与禁闭补充篇](../stage-06-standard-model/03s-chiral-symmetry-breaking-confinement-hadrons.md)）。注意一个关键的物理差别：在严格无质量两味 QCD 中，手征对称性自发破缺会产生严格无质量的 Goldstone 玻色子（$\pi$ 介子），因此整个理论**不再有正的质量间隙**（$\Delta = 0$），取而代之的是质子等重子获得动力学质量、而所有带色态从物理谱中彻底消失！
- **附加题（标准模型的非存在性）**：严格证明完整的四维**标准模型**（含 $\mathrm{U}(1)_Y$ 超荷规范场、$\mathrm{SU}(2)_L \times \mathrm{SU}(3)_c$、手征费米子与 Higgs 标量场）**不存在**非平凡的连续极限——把 [08 篇](08-constructive-qft-triviality.md)中已证的四维纯 $\phi^4$ 平凡性定理（Aizenman–Duminil-Copin 2021）推广到带规范场与手征 Yukawa 耦合的完整电弱–Higgs 扇区，从而以定理的形式盖章确认标准模型必然只是有效场论。

---

## 7. 小结

- **测度根基**：无穷维不存在平移不变 Lebesgue 测度；欧氏自由场由 Bochner–Minlos 定理直接定义为 $\mathcal{S}'(\mathbb{R}^d)$ 上的高斯测度 $\mathrm{d}\mu_C$（$C = (-\Delta+m^2)^{-1}$）。单点方差在 $d = 1$ 有限（连续轨道），在 $d \ge 2$ 发散（典型构型必为分布）；$d = 2$ 的对数发散可由 Wick 排序 + Nelson 超压缩驯服，$d = 3, 4$ 则必须引入多尺度重整化。
- **反射正性与质量间隙**：反射正性 $\langle\overline{\Theta F}, F\rangle_{\mathrm{E}} \ge 0$ 通过 GNS 商构造生出物理 Hilbert 空间 $\mathcal{H}$，并用迭代 Cauchy–Schwarz 证明时间平移构成自伴压缩半群 $T_\tau = e^{-\tau H}$（$H \ge 0$）。由谱定理，质量间隙 $\Delta \gt 0$ 严格等价于欧氏连通关联函数的指数衰减，并在格点上对应传递矩阵本征值比 $\Delta_{\mathrm{phys}} = -\lim_{a\to 0}\frac{1}{a}\ln(\lambda_1(a)/\lambda_0(a))$。
- **严谨多尺度 RG**：有限程协方差分解 $C = \sum_k \Gamma_k$ 配合高斯卷积律，将路径积分变成精确递推 RG 映射；再用聚合物表示与 Kotecký–Preiss 簇展开严格控制 $\ln Z$ 与指数衰减。单尺度强耦合簇展开（Osterwalder–Seiler）在连续极限 $g(a) \to 0$ 时失效。
- **Balaban 纲领**：用规范协变块自旋平均保持逐层格点规范不变性，块内规范固定得到局域协变传播子，核心是依靠渐近自由撑开 $0 \lt \delta \lt 1$ 窗口——小场区 $\lVert U_p - \mathbf{1}\rVert \lesssim g_k^{1-\delta}$ 做线性化高斯微扰积分，大场区靠裸 Wilson 作用量给出非微扰指数压制 $e^{-c g_k^{-2\delta}}$，由此在有限环面上证明一致紫外稳定性。
- **三道关卡**：由一致界加紧致性抽出的**子列存在性**，既不推出**唯一性**，也不解决红外 $g_k \sim O(1)$ 处的**质量间隙 $\Delta \gt 0$**；2026 年的 Balaban–Lean 形式化工作与 Baez 的 *Post-Millennium Problem 4* 清晰勾勒了从"纯规范存在性"通向"唯一性 + 质量间隙 + 两味无质量 QCD 禁闭与手征破缺"的路线图。

---

## 8. 自检问题

### 问题 1：紫外截断方差与场构型正则性的维度分水岭

计算带球形动量截断 $\lvert k\rvert \le \Lambda$ 的自由欧氏标量场单点方差

$$\mathbb{E}\!\left[\varphi_\Lambda(x)^2\right] = \int_{\lvert k\rvert \le \Lambda} \frac{\mathrm{d}^d k}{(2\pi)^d}\,\frac{1}{k^2 + m^2} \qquad (m \gt 0)$$

在 $d = 1, 2, 3, 4$ 时的精确表达式与 $\Lambda \to \infty$ 渐近行为，并结合增量方差解释为何 $d = 1$ 的高斯自由场几乎必然是连续函数，而 $d \ge 2$ 时必然严格是分布。

<details markdown="1">
<summary>点击显示答案</summary>

利用 $d$ 维球坐标 $\mathrm{d}^d k = S_{d-1} k^{d-1}\,\mathrm{d}k$，其中 $S_{d-1} = \frac{2\pi^{d/2}}{\Gamma(d/2)}$（具体为 $S_0 = 2,\ S_1 = 2\pi,\ S_2 = 4\pi,\ S_3 = 2\pi^2$），有

$$\sigma_\Lambda = \frac{S_{d-1}}{(2\pi)^d}\int_0^\Lambda \frac{k^{d-1}\,\mathrm{d}k}{k^2 + m^2}.$$

逐维精确积分如下：

**1.** **$d = 1$**：

$$\sigma_\Lambda = \frac{2}{2\pi}\int_0^\Lambda \frac{\mathrm{d}k}{k^2 + m^2} = \frac{1}{\pi m}\arctan\!\left(\frac{\Lambda}{m}\right) \;\xrightarrow{\Lambda\to\infty}\; \frac{1}{2m} \lt \infty.$$

**2.** **$d = 2$**：令 $u = k^2 + m^2$，

$$\sigma_\Lambda = \frac{2\pi}{(2\pi)^2}\int_0^\Lambda \frac{k\,\mathrm{d}k}{k^2 + m^2} = \frac{1}{4\pi}\ln\!\left(1 + \frac{\Lambda^2}{m^2}\right) = \frac{1}{2\pi}\ln\frac{\Lambda}{m} + O\!\left(\frac{m^2}{\Lambda^2}\right).$$

**3.** **$d = 3$**：将 $\frac{k^2}{k^2+m^2} = 1 - \frac{m^2}{k^2+m^2}$，

$$\sigma_\Lambda = \frac{4\pi}{(2\pi)^3}\left(\Lambda - m\arctan\frac{\Lambda}{m}\right) = \frac{\Lambda}{2\pi^2} - \frac{m}{4\pi} + O\!\left(\frac{m^2}{\Lambda}\right).$$

**4.** **$d = 4$**：将 $\frac{k^3}{k^2+m^2} = k - \frac{m^2 k}{k^2+m^2}$，

$$\sigma_\Lambda = \frac{2\pi^2}{(2\pi)^4}\left[\frac{\Lambda^2}{2} - \frac{m^2}{2}\ln\!\left(1 + \frac{\Lambda^2}{m^2}\right)\right] = \frac{\Lambda^2}{16\pi^2} - \frac{m^2}{8\pi^2}\ln\frac{\Lambda}{m} + O(m^2).$$

**为何 $d = 1$ 连续而 $d \ge 2$ 必为分布**：

在 $d = 1$，协方差函数为 $C(t - s) = \frac{1}{2m}e^{-m\lvert t - s\rvert}$，单点方差有限，且任意两点的增量是零均值高斯随机变量，方差为

$$\mathbb{E}\!\left[(\varphi(t) - \varphi(s))^2\right] = 2C(0) - 2C(t - s) = \frac{1}{m}\left(1 - e^{-m\lvert t - s\rvert}\right) \le \lvert t - s\rvert.$$

对任意偶数 $2p \ge 4$，高斯矩给出 $\mathbb{E}[\lvert\varphi(t) - \varphi(s)\rvert^{2p}] = (2p-1)!!\,(\mathbb{E}[(\varphi(t)-\varphi(s))^2])^p \le C_p \lvert t - s\rvert^p$。取 $p \gt 1$，由 **Kolmogorov 连续性定理**可知存在几乎必然连续（事实上对任意 $\alpha \lt \frac{p-1}{2p} \to \frac{1}{2}$ 均 Hölder 连续）的修正版本，即一维 Ornstein–Uhlenbeck 过程。

在 $d \ge 2$，由于 $\sigma_\Lambda \to \infty$，即使取有界光滑核 $f_\epsilon(x) = \epsilon^{-d}\eta(x/\epsilon)$ 去探测一点附近的平均场值 $\langle\varphi, f_\epsilon\rangle$，其方差也按 $\sim \ln(1/\epsilon)$（$d=2$）或 $\sim \epsilon^{-(d-2)}$（$d \ge 3$）发散到 $+\infty$。更严格地，若假设场落在 $L^2_{\mathrm{loc}}(\mathbb{R}^d)$ 中，则对任意有界开集 $U$ 必有 $\int_U \varphi_\Lambda(x)^2\,\mathrm{d}^d x$ 在 $\Lambda \to \infty$ 时依概率有界；但实际上其期望 $\lvert U\rvert\sigma_\Lambda \to \infty$，且其方差与期望平方之比（利用 Wick 定理）满足

$$\frac{\mathrm{Var}\!\left(\int_U \varphi_\Lambda(x)^2\,\mathrm{d}^d x\right)}{\left(\mathbb{E}\!\left[\int_U \varphi_\Lambda(x)^2\,\mathrm{d}^d x\right]\right)^2} = \frac{2\int_{U\times U} C_\Lambda(x-y)^2\,\mathrm{d}^d x\,\mathrm{d}^d y}{\lvert U\rvert^2 \sigma_\Lambda^2} \;\xrightarrow{\Lambda\to\infty}\; 0$$

（因为 $C_\Lambda(x-y)^2$ 的积分增长严格慢于 $\sigma_\Lambda^2$：例如 $d=2$ 时前者有界而后者 $\sim (\ln\Lambda)^2$；$d=4$ 时前者 $\sim \ln\Lambda$ 而后者 $\sim \Lambda^4$）。由 Chebyshev 不等式可知 $\int_U \varphi_\Lambda(x)^2\,\mathrm{d}^d x / (\lvert U\rvert \sigma_\Lambda) \to 1$ 依概率收敛，故 $\int_U \varphi(x)^2\,\mathrm{d}^d x = +\infty$ 几乎必然成立，典型样本不可能属于 $L^2_{\mathrm{loc}}(\mathbb{R}^d)$，只能作为 $\mathcal{S}'(\mathbb{R}^d)$ 中的真分布存在。

</details>

### 问题 2：从反射正性到压缩半群与 $H \ge 0$

设欧氏测度 $\mathrm{d}\mu$ 满足时间平移不变性、时间反射不变性以及反射正性 $\langle \overline{\Theta F}, F\rangle_{\mathrm{E}} \ge 0$（$\forall F \in \mathcal{E}_+$）。请完整推导：

**1.** 对所有 $F, G \in \mathcal{E}_+$ 和 $\tau \ge 0$，$(F, T_\tau G)_{\mathrm{OS}} = (T_\tau F, G)_{\mathrm{OS}}$；

**2.** 递推压缩不等式 $\lVert T_\tau F\rVert_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}^{1/2}\lVert T_{2\tau} F\rVert_{\mathrm{OS}}^{1/2}$；

**3.** 由此推出对一切 $F \in \mathcal{E}_+ \cap L^2(\mathrm{d}\mu)$ 有 $\lVert T_\tau F\rVert_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}$，进而得出 $T_\tau = e^{-\tau H}$ 且 $H \ge 0$。

<details markdown="1">
<summary>点击显示答案</summary>

**第 1 步：验证对称性。**
回忆 $(\Theta F)[\varphi] = F[\varphi\circ\Theta]$（$\Theta(t, \vec x) = (-t, \vec x)$）以及 $(T_\tau F)[\varphi] = F[\varphi\circ\tau_+]$（$\tau_+(t, \vec x) = (t+\tau, \vec x)$）。先核对复合映射：对任意测试构型 $\varphi$，

$$(\Theta T_\tau F)[\varphi] = (T_\tau F)[\varphi\circ\Theta] = F[(\varphi\circ\Theta)\circ\tau_+].$$

计算坐标复合：$((\varphi\circ\Theta)\circ\tau_+)(t, \vec x) = \varphi(-(t+\tau), \vec x) = \varphi(-t - \tau, \vec x) = ((\varphi\circ\tau_-)\circ\Theta)(t, \vec x)$，其中 $\tau_-(t, \vec x) = (t - \tau, \vec x)$。因此 $\Theta T_\tau = T_{-\tau}\Theta$。

由于欧氏测度 $\mathrm{d}\mu$ 具有时间平移不变性，对任意 $A, B \in L^2(\mathrm{d}\mu)$ 有 $\langle A, T_\tau B\rangle_{\mathrm{E}} = \langle T_{-\tau} A, B\rangle_{\mathrm{E}}$。取 $A = \overline{\Theta F}$、$B = G$，利用 $\overline{T_{-\tau}\Theta F} = T_{-\tau}\overline{\Theta F}$ 得

$$(F, T_\tau G)_{\mathrm{OS}} = \left\langle \overline{\Theta F},\, T_\tau G \right\rangle_{\mathrm{E}} = \left\langle \overline{T_{-\tau}\Theta F},\, G \right\rangle_{\mathrm{E}} = \left\langle \overline{\Theta T_\tau F},\, G \right\rangle_{\mathrm{E}} = (T_\tau F, G)_{\mathrm{OS}}.$$

**第 2 步：推导递推不等式。**
因为 $( \cdot, \cdot )_{\mathrm{OS}}$ 是半正定半双线性型，Cauchy–Schwarz 不等式 $\lvert(A, B)_{\mathrm{OS}}\rvert \le \lVert A\rVert_{\mathrm{OS}}\lVert B\rVert_{\mathrm{OS}}$ 成立。结合第 1 步的对称性与半群律 $T_\tau T_\tau = T_{2\tau}$：

$$\lVert T_\tau F\rVert_{\mathrm{OS}}^2 = (T_\tau F, T_\tau F)_{\mathrm{OS}} = (F, T_\tau^2 F)_{\mathrm{OS}} = (F, T_{2\tau} F)_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}\,\lVert T_{2\tau} F\rVert_{\mathrm{OS}}.$$

两边开平方即得

$$\lVert T_\tau F\rVert_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}^{1/2}\,\lVert T_{2\tau} F\rVert_{\mathrm{OS}}^{1/2}.$$

**第 3 步：迭代推出 $\lVert T_\tau\rVert \le 1$ 与 $H \ge 0$。**
用数学归纳法证明对一切整数 $n \ge 1$ 有

$$\lVert T_\tau F\rVert_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}^{1 - 2^{-n}}\,\lVert T_{2^n \tau} F\rVert_{\mathrm{OS}}^{2^{-n}}.$$

$n=1$ 即第 2 步。假设对 $n$ 成立，将第 2 步应用于时间参数 $2^n\tau$ 得 $\lVert T_{2^n\tau} F\rVert_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}^{1/2}\lVert T_{2^{n+1}\tau} F\rVert_{\mathrm{OS}}^{1/2}$，代回归纳假设得

$$\lVert T_\tau F\rVert_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}^{1 - 2^{-n}}\left(\lVert F\rVert_{\mathrm{OS}}^{1/2}\,\lVert T_{2^{n+1}\tau} F\rVert_{\mathrm{OS}}^{1/2}\right)^{2^{-n}} = \lVert F\rVert_{\mathrm{OS}}^{1 - 2^{-(n+1)}}\,\lVert T_{2^{n+1}\tau} F\rVert_{\mathrm{OS}}^{2^{-(n+1)}},$$

归纳完成。

再估计尾项 $\lVert T_{2^n\tau} F\rVert_{\mathrm{OS}}$：对任意 $s \ge 0$，由 $L^2(\mathrm{d}\mu)$ 的 Cauchy–Schwarz 不等式以及 $\Theta, T_s$ 保持测度 $\mathrm{d}\mu$，有

$$\lVert T_s F\rVert_{\mathrm{OS}}^2 = \left\langle \overline{\Theta T_s F},\, T_s F \right\rangle_{\mathrm{E}} \le \lVert \Theta T_s F\rVert_{L^2(\mathrm{E})}\,\lVert T_s F\rVert_{L^2(\mathrm{E})} = \lVert F\rVert_{L^2(\mathrm{E})}^2.$$

若 $\lVert F\rVert_{L^2(\mathrm{E})} = 0$，则 $T_\tau F = 0$ 几乎处处成立，结论平凡；若 $\lVert F\rVert_{L^2(\mathrm{E})} \gt 0$，代入上式并令 $n \to \infty$，因 $\lim_{n\to\infty} \lVert F\rVert_{L^2(\mathrm{E})}^{2^{-n}} = 1$，立刻得到

$$\lVert T_\tau F\rVert_{\mathrm{OS}} \le \lVert F\rVert_{\mathrm{OS}}.$$

由此可见：$T_\tau$ 保持零空间 $\mathcal{N}$ 不变，降到商空间后延拓为 $\mathcal{H}$ 上有界自伴算符且 $\lVert T_\tau\rVert \le 1$；同时 $([F], T_\tau[F])_{\mathrm{OS}} = \lVert T_{\tau/2}[F]\rVert_{\mathrm{OS}}^2 \ge 0$，故 $T_\tau$ 正半定，其谱 $\sigma(T_\tau) \subset [0, 1]$。在强连续性下，由自伴收缩半群的谱表示（$T_\tau = e^{-\tau H}$），$H = -\frac{1}{\tau}\ln T_\tau$ 的谱满足 $\sigma(H) = -\frac{1}{\tau}\ln(\sigma(T_\tau)) \subset [0, \infty)$，即 $H \ge 0$。

</details>

### 问题 3：高斯卷积恒等式与精确多尺度 RG 递推

设 $\varphi_1 \sim \mu_{C_1}$ 与 $\varphi_2 \sim \mu_{C_2}$ 是 $\mathcal{S}'(\mathbb{R}^d)$ 上两个相互独立的零均值高斯随机场，协方差算符分别为 $C_1, C_2 \ge 0$。

**1.** 用特征泛函证明 $\varphi_1 + \varphi_2 \sim \mu_{C_1 + C_2}$；

**2.** 设 $C = \sum_{k=0}^{N} \Gamma_k$（每个 $\Gamma_k \ge 0$），证明配分函数 $Z = \int Z_0(\varphi)\,\mathrm{d}\mu_C(\varphi)$ 满足精确递推 $Z_{k+1}(\varphi_{k+1}) = \int Z_k(\varphi_{k+1} + \zeta_k)\,\mathrm{d}\mu_{\Gamma_k}(\zeta_k)$，且 $Z = Z_{N+1}(0)$。

<details markdown="1">
<summary>点击显示答案</summary>

**第 1 步：证明高斯卷积恒等式。**
对任意试探函数 $f \in \mathcal{S}(\mathbb{R}^d)$，计算随机场 $\varphi_1 + \varphi_2$ 的特征泛函。由于 $\varphi_1$ 与 $\varphi_2$ 相互独立，乘积测度为 $\mathrm{d}\mu_{C_1}(\varphi_1)\,\mathrm{d}\mu_{C_2}(\varphi_2)$，由 Fubini 定理（[分析与 PDE 第 1 章](../../../analysis-pde/docs/01-measure-lebesgue-lp.md)）：

$$\int e^{i\langle\varphi_1 + \varphi_2, f\rangle}\,\mathrm{d}\mu_{C_1}(\varphi_1)\,\mathrm{d}\mu_{C_2}(\varphi_2) = \left(\int e^{i\langle\varphi_1, f\rangle}\,\mathrm{d}\mu_{C_1}(\varphi_1)\right)\left(\int e^{i\langle\varphi_2, f\rangle}\,\mathrm{d}\mu_{C_2}(\varphi_2)\right).$$

代入各自的高斯特征泛函：

$$= \exp\!\left(-\frac{1}{2}\langle f, C_1 f\rangle\right)\exp\!\left(-\frac{1}{2}\langle f, C_2 f\rangle\right) = \exp\!\left(-\frac{1}{2}\langle f, (C_1 + C_2) f\rangle\right).$$

根据 Bochner–Minlos 定理的**唯一性**，特征泛函唯一决定 $\mathcal{S}'(\mathbb{R}^d)$ 上的 Borel 概率测度，因此 $\varphi_1 + \varphi_2$ 的分布严格等于 $\mu_{C_1 + C_2}$。等价地，对任意有界可测（或非负可测）泛函 $F$，均有卷积积分恒等式

$$\int F(\varphi)\,\mathrm{d}\mu_{C_1 + C_2}(\varphi) = \iint F(\varphi_1 + \varphi_2)\,\mathrm{d}\mu_{C_1}(\varphi_1)\,\mathrm{d}\mu_{C_2}(\varphi_2).$$

**第 2 步：推导精确多尺度 RG 递推。**
记部分和余项协方差为 $C_k = \sum_{j=k}^{N} \Gamma_j$（$k = 0, 1, \dots, N$），并约定 $C_{N+1} = 0$（对应的退化高斯测度 $\mu_0$ 是集中在零场 $\varphi = 0$ 上的 Dirac 测度 $\delta_0$）。显然 $C_0 = C$，且对每个 $k = 0, \dots, N$ 都有 $C_k = C_{k+1} + \Gamma_k$。

我们用归纳法证明：对一切 $k = 0, 1, \dots, N + 1$，均有

$$Z = \int Z_k(\varphi_k)\,\mathrm{d}\mu_{C_k}(\varphi_k).$$

当 $k = 0$ 时这正是 $Z$ 的定义。假设对 $k$ 成立，利用 $C_k = C_{k+1} + \Gamma_k$ 与第 1 步的卷积恒等式（以及 Fubini 定理）：

$$Z = \int Z_k(\varphi_k)\,\mathrm{d}\mu_{C_{k+1} + \Gamma_k}(\varphi_k) = \int \left(\int Z_k(\varphi_{k+1} + \zeta_k)\,\mathrm{d}\mu_{\Gamma_k}(\zeta_k)\right)\mathrm{d}\mu_{C_{k+1}}(\varphi_{k+1}) = \int Z_{k+1}(\varphi_{k+1})\,\mathrm{d}\mu_{C_{k+1}}(\varphi_{k+1}),$$

其中恰好定义了 $Z_{k+1}(\varphi_{k+1}) \equiv \int Z_k(\varphi_{k+1} + \zeta_k)\,\mathrm{d}\mu_{\Gamma_k}(\zeta_k)$。归纳至 $k = N + 1$ 时，$C_{N+1} = 0$，于是

$$Z = \int Z_{N+1}(\varphi_{N+1})\,\mathrm{d}\delta_0(\varphi_{N+1}) = Z_{N+1}(0).$$

这就严格证明了：只要自由协方差能分解成正半定分片之和，路径积分就可以无损地改写为逐尺度的 RG 递推。

</details>

### 问题 4：Balaban 小场/大场拆分的指数压制与红外失效机制

在 Balaban 纲领的第 $k$ 层 RG 中，记定向 plaquette 的 Wilson 作用量权重为 $\exp\!\left(-\frac{1}{2g_k^2}\lVert U_p - \mathbf{1}\rVert_{\mathrm{HS}}^2\right)$。设我们选定 $0 \lt \delta \lt 1$，规定一个块处于"大场区"当且仅当该块内存在 plaquette 满足重标度场强 $\lVert F_p\rVert_{\mathrm{HS}} \gt g_k^{-\delta}$（小场近似下对应 $\lVert U_p - \mathbf{1}\rVert_{\mathrm{HS}} \approx g_k\lVert F_p\rVert_{\mathrm{HS}} \gt g_k^{1-\delta}$）。

**1.** 验证大场块获得的指数压制因子为 $\exp(-\frac{1}{2}g_k^{-2\delta})$，并检查它为何比 $g_k$ 的任意正幂次衰减得更快；

**2.** 给出为什么必须同时要求 $0 \lt \delta$ 与 $\delta \lt 1$（考虑非线性相互作用展开项的量级）；

**3.** 定量解释当 RG 推进到红外能标 $g_k \sim O(1)$ 时，为何小场区与大场区的控制会**同时**崩溃。

<details markdown="1">
<summary>点击显示答案</summary>

**第 1 步：验证指数压制与超幂次衰减。**
在大场块中，至少存在一个定向 plaquette $p$ 满足 $\lVert U_p - \mathbf{1}\rVert_{\mathrm{HS}} \gt g_k^{1-\delta}$。由于所有其他 plaquette 的作用量贡献均非负（$\lVert U_{p'} - \mathbf{1}\rVert_{\mathrm{HS}}^2 \ge 0$），单这一块 plaquette 给出的 Boltzmann 权重上界就是

$$\exp\!\left(-\frac{1}{2g_k^2}\lVert U_p - \mathbf{1}\rVert_{\mathrm{HS}}^2\right) \;\le\; \exp\!\left(-\frac{1}{2g_k^2}\cdot g_k^{2 - 2\delta}\right) = \exp\!\left(-\frac{1}{2}g_k^{-2\delta}\right).$$

对任意正整数 $M \gt 0$，令 $x = \frac{1}{2}g_k^{-2\delta}$。当 $g_k \to 0^+$ 且 $\delta \gt 0$ 时，$x \to +\infty$，于是

$$\frac{\exp\!\left(-\frac{1}{2}g_k^{-2\delta}\right)}{g_k^M} = (2x)^{\frac{M}{2\delta}}\,e^{-x} \;\xrightarrow{x \to +\infty}\; 0.$$

因此大场活性是非微扰小的（比微扰论的任何高阶项 $O(g_k^M)$ 都小），可以安全地塞进簇展开里。

**第 2 步：双侧约束 $0 \lt \delta \lt 1$ 的根源。**
在小场区 $\Omega_k$，我们把链接变量写成 $U_\mu = e^{ig_k A_\mu} B_\mu$ 并按 $g_k$ 展开作用量。

- **上界约束（$\delta \lt 1$，更紧地 $\delta \lt 1/3$）**：首先，为了使指数映射 $U = e^{ig_k A}B$ 是局部单射且远离群流形的割迹（避免 Gribov 型非线性多值问题），必须要求 $\lVert g_k A\rVert \lesssim g_k^{1-\delta} \to 0$，即 $1 - \delta \gt 0$。进一步，Yang–Mills 作用量中的三次与四次相互作用项分别形如 $g_k A^2 \partial A$ 与 $g_k^2 A^4$；在小场区边界 $\lvert A\rvert \sim g_k^{-\delta}$ 处，它们的大小分别为

$$g_k \lvert A\rvert^3 \sim g_k^{1 - 3\delta}, \qquad g_k^2 \lvert A\rvert^4 \sim g_k^{2 - 4\delta}.$$

要使微扰相互作用在整个小场区内依然一致趋于零（被高斯二次项 $\lvert\partial A\rvert^2$ 压制），必须取 $\delta \lt 1/3$（例如 $\delta = 1/4$，此时三次项 $\sim g_k^{1/4} \to 0$，四次项 $\sim g_k \to 0$）。

- **下界约束（$\delta \gt 0$）**：若 $\delta \le 0$，则大场压制因子 $e^{-\frac{1}{2}g_k^{-2\delta}}$ 在 $g_k \to 0$ 时不趋于 $0$（$\delta = 0$ 时只是常数 $e^{-1/2}$），根本无法压过空间中连通大场聚合物的组合熵 $e^{c_0 \lvert X\rvert}$，簇展开立即发散。

**第 3 步：红外能标 $g_k \sim O(1)$ 处的双重崩溃。**
根据四维纯 Yang–Mills 一圈 RG 流 $\frac{1}{g_{k+1}^2} = \frac{1}{g_k^2} - \frac{b_0}{8\pi^2}\ln L + O(g_k^2)$，当向红外推进了 $k \sim \frac{8\pi^2}{b_0 g_0^2 \ln L}$ 步后，有效长度尺度抵达 $\Lambda_{\mathrm{YM}}^{-1}$，跑动耦合增长到 $g_k \sim O(1)$。此时：

**1.** 小场区边界 $g_k^{1-\delta} \sim O(1)$，链接偏离单位元的幅度与群流形 $\mathrm{SU}(N)$ 本身的直径同量级，且三次/四次项 $g_k^{1-3\delta} \sim O(1)$ 不再是小量——线性化与微扰高斯积分彻底失效；

**2.** 大场区压制因子 $e^{-\frac{1}{2}g_k^{-2\delta}} \sim e^{-1/2} \approx 0.61$，远大于 Kotecký–Preiss 判据所要求的指数小阈值 $e^{-c_0}$（在四维超立方格点上，仅连通块的晶格动物计数常数就已经让 $e^{-c_0} \ll 1$）——大场块不再是稀有孤岛，而是连成宏观渗流网络，聚合物展开完全发散。

这正是为何 Balaban 的紫外稳定性定理在到达 $\Lambda_{\mathrm{YM}}^{-1}$ 之前必须止步，红外质量间隙必须依靠全新的非微扰机制来攻克。

</details>

### 问题 5：紧致性存在性为何既不推出唯一性、也不推出质量间隙？

结合具体数学模型（例如实数有界序列与低温 $T \lt T_c$ 的铁磁 Ising 模型），严格阐明：在递增有限环面 $T^4_L$ 上获得一致界并借由紧致性抽出收敛子列，为什么**只证明存在性，既不能证明无穷体积极限的唯一性，也不能证明存在正质量间隙 $\Delta \gt 0$**？

<details markdown="1">
<summary>点击显示答案</summary>

分两个层次用严格反例说清：

**1. 为何紧致性（存在性）不推出唯一性？**

- **最简实分析类比**：考虑有界实数列 $x_n = (-1)^n \in [-1, 1]$。区间 $[-1, 1]$ 紧致（Bolzano–Weierstrass 定理，相当于泛函分析里的 Prokhorov / Banach–Alaoglu 紧致性），因此必然存在收敛子列——偶子列 $x_{2k} \to +1$，奇子列 $x_{2k+1} \to -1$。紧致性保证了极限点集合 $\{+1, -1\}$ 非空，但原序列**不是 Cauchy 列**，全序列不收敛，极限不唯一！要把存在性升级为唯一性，必须证明任意两个不同子列之差趋于零（或证明极限满足仅有唯一解的刻画方程）。

- **统计力学 / 场论中的真实反例（低温 Ising 模型 $T \lt T_c$）**：考虑二维或三维有限盒子 $\Lambda_L = [-L, L]^d$ 上的铁磁 Ising 模型。在 $T \lt T_c$ 时，分别施加全 $+$ 边界条件与全 $-$ 边界条件，所得有限体积 Gibbs 测度列 $\mu_L^+$ 与 $\mu_L^-$ 都满足一致有界性与反射正性。若构造交替序列 $\nu_{2k} = \mu_{2k}^+$、$\nu_{2k+1} = \mu_{2k+1}^-$，由紧致性抽出的不同子列会分别收敛到正磁化纯相 $\mu^+$（$\langle\sigma_0\rangle = +m_* \gt 0$）与负磁化纯相 $\mu^-$（$\langle\sigma_0\rangle = -m_* \lt 0$）——它们甚至代表两个互相奇异的无穷体积理论！而在四维 Yang–Mills 构造中，若只知道某套格点族 $\{\mu_{a, L}\}$ 在 $a \to 0, L \to \infty$ 时有界，紧致性既不保证沿着不同的格距序列 $a_n \to 0$ 收敛到同一个 Schwinger 函数族，也不保证换一种离散化（例如把 Wilson 作用量换成 Symanzik 改进作用量）不会收敛到另一个极限点。

**2. 为何存在性（甚至加上唯一性！）仍不推出质量间隙 $\Delta \gt 0$？**

- **直接反例一（无质量自由标量场 / 电磁场）**：取 $d = 4$ 的无质量高斯自由场 $\mathrm{d}\mu_{(-\Delta)^{-1}}$（或在有限盒上取周期/Dirichlet 边界后令 $a \to 0, L \to \infty$）。该极限**存在且唯一**，满足反射正性与全部 OS 公理（甚至微扰显式可解），但它的两点函数按幂律 $C(x - y) = \frac{1}{4\pi^2\lvert x - y\rvert^2}$ 衰减，而非指数衰减，对应的物理 Hamiltonian 谱是 $\sigma(H) = [0, \infty)$——质量间隙 $\Delta = 0$！

- **直接反例二（临界点 $T = T_c$ 的二维 Ising 模型）**：在临界温度 $T_c$，无穷体积极限存在且唯一（无相共存），且标度极限是严格存在的共形场论，但由于关联长度发散，两点关联函数按 $\lvert x - y\rvert^{-1/4}$ 幂律衰减，同样没有质量间隙（$\Delta = 0$）。

- **机制总结**：紧致性只要求关联函数有**一致上界**（不发散），对远距离 $\tau \to \infty$ 的衰减速率没有任何要求——它允许极限理论衰减得像 $e^{-\Delta\tau}$（有质量间隙），也允许它衰减得像 $\tau^{-2}$（无质量共形场论或自由胶子），甚至允许它不衰减（相共存 / 对称性自发破缺的混合态）。要证 $\Delta \gt 0$，必须额外给出**在 $a \to 0$ 与 $L \to \infty$ 下全程一致的指数衰减估计** $\lvert\langle \overline{\Theta F}, T_\tau F\rangle_{\mathrm{E},\,\mathrm{conn}}\rvert \le C_F e^{-\Delta\tau}$，而这恰恰被红外强耦合墙 $g_k \sim O(1)$ 拦在门外。

</details>

---

## 9. 参考

- James Glimm & Arthur Jaffe, *Quantum Physics: A Functional Integral Point of View*, 2nd ed., Springer (1987) — 第 6 章（高斯测度、Bochner–Minlos 与 OS 反射正性重构）、第 8–10 章（$P(\varphi)_2$ 与 Wick 排序）、第 18 章（簇展开）。
- Barry Simon, *The $P(\varphi)_2$ Euclidean (Quantum) Field Theory*, Princeton University Press (1974) — 第 I–V 章（高斯过程、Hermite 多项式 Wick 排序与 Nelson 超压缩估计的经典教材）。
- Vincent Rivasseau, *From Perturbative to Constructive Renormalization*, Princeton University Press (1991) — 多尺度相空间展开、簇展开与从微扰论走向构造性场论的桥梁；另见 J. Magnen, V. Rivasseau & R. Sénéor, *Construction of $\mathrm{YM}_4$ with an infrared cutoff*, Comm. Math. Phys. 155 (1993) 325–383。
- Roland Bauerschmidt, David C. Brydges & Gordon Slade, *Introduction to a Renormalisation Group Method*, Lecture Notes in Mathematics 2242, Springer (2019) — 有限程多尺度协方差分解、高斯卷积递推 RG 与聚合物展开最清晰易读的现代导引。
- Jonathan Dimock, *The renormalization group according to Balaban I: Small fields* (Rev. Math. Phys. 25, 2013, arXiv:1108.1335); *II: Large fields* (J. Math. Phys. 54, 2013, arXiv:1212.5562); *III: Convergence* (Ann. Henri Poincaré 15, 2014, arXiv:1304.0705) — 将 Balaban 1984–1989 年系列原著提炼为清晰可读架构的标准入门文献。
- Konrad Osterwalder & Robert Schrader, *Axioms for Euclidean Green's Functions I & II*, Comm. Math. Phys. 31 (1973) 83–112; 42 (1975) 281–305；Konrad Osterwalder & Erhard Seiler, *Gauge Field Theories on the Lattice*, Ann. Phys. 110 (1978) 440–471（格点规范理论的反射正性与强耦合簇展开）。
- John C. Baez, *Post-Millennium Problem 4*（关于构造性 QFT 阅读路线、纯 Yang–Mills 三道关卡与两味无质量 QCD / 标准模型平凡性前沿综述）。
