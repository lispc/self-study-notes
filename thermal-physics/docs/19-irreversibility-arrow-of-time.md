# 不可逆性与时间之箭：从两大经典佯谬到过去假设

> **路线图位置**：第 3 部分（公理化与基础问题）· 第 19 章
> **前置知识**：[第 3 章：第二定律与熵](03-second-law-entropy.md)、[第 7 章：微正则系综](07-microcanonical-ensemble.md)、第 18 章（平衡从何而来：各态历经、混合与典型性）；参考 Lebowitz 综述（Rev. Mod. Phys. 71, S346 (1999)）
> **学习目标**：掌握经典与量子微观动力学的时间反演对称性；精确陈述并剖析 Loschmidt 可逆性佯谬与 Zermelo–Poincaré 回归佯谬；严格区分守恒的细粒 Gibbs/von Neumann 熵与演化的粗粒 Boltzmann 熵；用高维相空间体积比、Poincaré 回归时间估算与混沌不稳定性定量理解宏观不可逆性；阐明为何仅凭动力学与概率论证必然得出时间对称的 U 形熵曲线，从而引入宇宙学边界条件——过去假设（Past Hypothesis），并理解引力低熵态、黑洞熵与诸支时间之箭的关系。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**微观动力学方程几乎完全对称地对待过去与未来，宏观不可逆性既非来自底层的“动力学破缺”，也非来自细粒分布熵的增长，而是三条要素共同作用的必然结果：高维相空间中平衡宏观态占据压倒性体积（典型性）、粗粒化观察视角，以及一条独立于动力学之外的宇宙学边界条件——宇宙诞生于引力自由度极其光滑的极低熵初始态（过去假设）。**

## 2. 微观时间反演对称性与宏观不可逆性的尖锐冲突

日常生活中，过去与未来的不对称一目了然：滴入清水的墨汁会均匀扩散，却从不会自发聚回一滴；热咖啡会冷却至室温，却不会自发吸热沸腾；打碎的玻璃杯不会自己拼合。在现象热力学中（[第 3 章](03-second-law-entropy.md)），这种单向性被浓缩为热力学第二定律——对孤立系统，熵永不减少：

$$\Delta S_{\mathrm{tot}} \ge 0$$

在宏观输运方程中，时间反演不对称性也赤裸地写在方程结构里。例如一维扩散方程 $\partial_t n = D \partial_x^2 n$ 或热传导方程 $\partial_t T = \kappa \partial_x^2 T$（$D, \kappa \gt 0$）：若做时间反演 $t \mapsto -t$，左侧变号而右侧不变，方程变为反扩散方程，其解不再描述现实过程。

然而，当我们把视线沉入构成宏观物体的分子、电磁场与量子态时，底层的微观基本定律却**严格满足时间反演对称性（time-reversal invariance）**：

1. **经典哈密顿力学**：设 $N$ 粒子系统的正则坐标与动量为 $X = (\mathbf{q}, \mathbf{p}) \in \Gamma$，哈密顿量满足 $H(\mathbf{q}, -\mathbf{p}) = H(\mathbf{q}, \mathbf{p})$（通常动能二次型与仅依赖坐标的势能皆满足）。定义相空间的时间反演对合映射：

$$\mathcal{T}: (\mathbf{q}, \mathbf{p}) \longmapsto (\mathbf{q}, -\mathbf{p}), \qquad \mathcal{T}^2 = \mathrm{id}$$

若 $X(t) = (\mathbf{q}(t), \mathbf{p}(t))$ 是正则方程 $\dot{\mathbf{q}} = \partial_{\mathbf{p}} H$、$\dot{\mathbf{p}} = -\partial_{\mathbf{q}} H$ 的解，直接代换 $t' = -t$ 可验证，轨迹 $\tilde{X}(t) \equiv \mathcal{T} X(-t) = (\mathbf{q}(-t), -\mathbf{p}(-t))$ 同样严格满足正则方程。（若存在外磁场 $\mathbf{B}$，只需连同磁场源电流一起反演 $\mathbf{B} \mapsto -\mathbf{B}$。）

2. **经典电动力学**：在变换 $t \mapsto -t$、$\mathbf{E} \mapsto \mathbf{E}$、$\mathbf{B} \mapsto -\mathbf{B}$、$\rho \mapsto \rho$、$\mathbf{J} \mapsto -\mathbf{J}$ 下，Maxwell 方程组与 Lorentz 力方程完全不变。

3. **量子力学**：含时薛定谔方程 $\mathrm{i}\hbar \frac{\partial}{\partial t}\lvert \psi(t)\rangle = \hat{H}\lvert \psi(t)\rangle$ 看似对 $t$ 是一阶导数，但存在反幺正的时间反演算符 $\hat{\Theta}$（满足 $\hat{\Theta}\mathrm{i}\hat{\Theta}^{-1} = -\mathrm{i}$，对无自旋粒子在坐标表象下即复共轭 $\psi(\mathbf{r}, t) \mapsto \psi^*(\mathbf{r}, -t)$）。只要 $[\hat{\Theta}, \hat{H}] = 0$，若 $\lvert \psi(t)\rangle$ 是解，则 $\lvert \tilde{\psi}(t)\rangle \equiv \hat{\Theta}\lvert \psi(-t)\rangle$ 必也是解：

$$\mathrm{i}\hbar \frac{\partial}{\partial t}\left(\hat{\Theta}\lvert \psi(-t)\rangle\right) = \hat{\Theta}\left(-\mathrm{i}\hbar \frac{\partial}{\partial t}\lvert \psi(-t)\rangle\right) = \hat{\Theta}\left(\mathrm{i}\hbar \frac{\partial}{\partial (-t)}\lvert \psi(-t)\rangle\right) = \hat{\Theta}\hat{H}\lvert \psi(-t)\rangle = \hat{H}\left(\hat{\Theta}\lvert \psi(-t)\rangle\right)$$

> **注（关于弱相互作用的 $T$ 破缺）**：粒子物理中中性 $K$、$B$ 介子衰变确实存在微弱的 $CP$ 与 $T$ 对称性破缺（维持 $CPT$ 守恒）。但这完全不能解释热力学时间之箭：气体扩散、热传导、化学反应与流体耗散完全由严格 $T$ 对称的电磁相互作用支配，弱相互作用甚至从未参与其中。

由此便形成了统计物理史上最尖锐的基础悖论：**如果驱动系统演化的每一条微观规律都完全不区分“向前”与“向后”，宏观世界不可逆的熵增究竟从何而来？**

## 3. 两大经典佯谬的精确表述

1872 年，Boltzmann 通过其输运方程导出了著名的 $H$ 定理，声称从力学出发证明了孤立气体的熵必单调递增。然而，这一雄心勃勃的宣称很快遭到两位物理学家从纯力学角度提出的致命质询。它们精准地划出了“纯力学”与“统计推理”之间的边界。

### 3.1 Loschmidt 可逆性佯谬（Umkehreinwand，1876）

设孤立系统的微观动力学由单参数哈密顿流 $\Phi_t: \Gamma_E \to \Gamma_E$ 描述，即初态 $X(0)$ 经时间 $t$ 演化至 $X(t) = \Phi_t(X(0))$。微观时间反演对称性的紧凑表述为：

$$\Phi_t \circ \mathcal{T} = \mathcal{T} \circ \Phi_{-t}$$

假设存在一条从低熵宏观态演化到高熵宏观态的轨线：在 $t = 0$ 时处于 $X(0)$，在 $t = \tau \gt 0$ 时到达 $X(\tau) = \Phi_\tau(X(0))$，满足

$$S\big(X(\tau)\big) \gt S\big(X(0)\big)$$

现在构造一个新初态 $Y(0) \equiv \mathcal{T} X(\tau)$——物理上相当于在 $t = \tau$ 瞬间保持所有分子位置不变，而将每个分子的速度严格反向。由时间反演对称性，经过同样时间 $\tau$ 后，系统必演化至

$$Y(\tau) = \Phi_\tau\big(\mathcal{T} X(\tau)\big) = \mathcal{T}\Phi_{-\tau}\big(X(\tau)\big) = \mathcal{T} X(0)$$

注意到所有常规宏观热力学量（局域密度、温度、压强以及熵）在全体分子速度同时反向时保持不变，即 $S(\mathcal{T} X) = S(X)$。于是沿着轨线 $Y(t)$ 有：

$$S\big(Y(\tau)\big) = S\big(\mathcal{T} X(0)\big) = S\big(X(0)\big) \lt S\big(X(\tau)\big) = S\big(Y(0)\big)$$

这便是 **Loschmidt 可逆性佯谬**：**对于每一条熵增轨线，微观动力学都保证存在一条一一对应、且在相空间中占据完全相同 Liouville 体积的熵减轨线！** 因此，单靠哈密顿力学不可能排除熵减，任何宣称纯力学证明单调熵增的论证都必然在某处暗中引入了时间不对称的统计假设（在 Boltzmann $H$ 定理中，这一假设是碰撞前的“分子混沌假设”，详见第 26 章）。

### 3.2 Zermelo–Poincaré 回归佯谬（Wiederkehreinwand，1896）

1890 年，Poincaré 证明了一个仅依赖相空间有限性与保体积性的纯数学定理；六年后，Zermelo 将其作为射向热力学第二定律的第二支利箭。

> **Poincaré 回归定理**：设孤立系统的可及相空间区域 $\Gamma_E$ 具有有限的 Liouville 测度 $\mu(\Gamma_E) \lt \infty$（例如容器体积有限、总能量有限且势能有下界），$\Phi_\tau$ 为保持测度的演化映射（由 Liouville 定理，$\mu(\Phi_\tau(A)) = \mu(A)$）。则对任意正测度开集 $U \subset \Gamma_E$（$\mu(U) \gt 0$），几乎所有从 $U$ 出发的点都将在有限时间后重新回到 $U$（并且反复无限次返回）。

**证明**：固定任意步长 $\tau \gt 0$，定义 $U$ 中**永远不再返回 $U$** 的初态子集：

$$B \equiv U \setminus \bigcup_{k=1}^{\infty} \Phi_{-k\tau}(U) = \left\{ X \in U : \Phi_{k\tau}(X) \notin U,\ \forall k \in \mathbb{N}_+ \right\}$$

考察像集序列 $B, \Phi_\tau(B), \Phi_{2\tau}(B), \dots$。我们断言这些集合两两互不相交。反证法：若存在整数 $m \gt n \ge 0$ 及点 $Z \in \Phi_{m\tau}(B) \cap \Phi_{n\tau}(B)$，由于 $\Phi_{n\tau}$ 是双射，作用逆映射 $\Phi_{-n\tau}$ 得

$$\Phi_{-n\tau}(Z) \in \Phi_{(m-n)\tau}(B) \cap B$$

这意味着存在 $X \in B$ 使得 $\Phi_{(m-n)\tau}(X) \in B \subset U$（其中 $m - n \ge 1$），这与 $B$ 的定义（永不返回 $U$）直接矛盾！既然 $\{\Phi_{n\tau}(B)\}_{n=0}^{\infty}$ 两两不交且全部包含在 $\Gamma_E$ 中，结合测度可数可加性与 Liouville 保测性 $\mu(\Phi_{n\tau}(B)) = \mu(B)$，便有：

$$\sum_{n=0}^{\infty} \mu(B) = \sum_{n=0}^{\infty} \mu\big(\Phi_{n\tau}(B)\big) = \mu\!\left(\bigcup_{n=0}^{\infty} \Phi_{n\tau}(B)\right) \le \mu(\Gamma_E) \lt \infty$$

无穷多个相等的非负实数之和有限，唯一可能是 $\mu(B) = 0$。从而几乎所有 $X \in U$ 必在某个有限步 $k\tau$ 后返回 $U$。对剩余序列重复此论证，即得几乎所有点都会**无限次**返回 $U$。$\square$

Zermelo 据此尖锐发问：把 $U$ 取为初始低熵态（例如全部气体集中在容器左半边）的极小邻域。既然系统几乎必然会在有限时间后任意接近初态，如果熵是相空间上的连续函数，那么**熵绝不可能单调递增——无论现在涨了多少，它终究必须重新跌回初始的低值！**（在有限维希尔伯特空间的量子系统中，由于能谱离散，演化态 $\lvert\psi(t)\rangle = \sum_n c_n e^{-\mathrm{i}E_n t/\hbar}\lvert E_n\rangle$ 是时间的准周期函数，同样存在量子回归定理。）

## 4. Boltzmann 的概率解答：细粒熵、粗粒化与压倒性的相体积

要化解这两大佯谬，首先必须清理一个在热统学习中极易混淆的核心概念：**到底哪一个“熵”在增加？**

### 4.1 为什么细粒 Gibbs 熵在孤立演化下恒定不变？

在系综理论中，我们用相空间概率密度 $\rho(X, t)$（满足 $\int \rho\,\mathrm{d}\Gamma = 1$）描述系统的不确定性，并定义**细粒 Gibbs 熵（fine-grained Gibbs entropy）**：

$$S_G[\rho] \equiv -k_B \int_{\Gamma} \rho(X, t) \ln\!\big(h^{3N} \rho(X, t)\big)\,\mathrm{d}\Gamma$$

在孤立哈密顿演化下，$\rho$ 满足 Liouville 方程 $\partial_t \rho + \{\rho, H\} = 0$，即相空间流不可压缩（雅可比行列式 $\det(\partial X_t / \partial X_0) = 1$），且概率密度沿每条微观轨线守恒：$\rho(X_t, t) = \rho(X_0, 0)$。做变量替换 $X_t \mapsto X_0$ 立即得到：

$$\frac{\mathrm{d} S_G[\rho]}{\mathrm{d}t} = 0$$

在量子力学中，孤立系统的密度算符 $\hat{\rho}(t) = \hat{U}(t)\hat{\rho}(0)\hat{U}^\dagger(t)$ 经受幺正演化，利用迹的循环不变性，**细粒 von Neumann 熵**同样严格守恒：

$$S_{\mathrm{vN}}[\hat{\rho}(t)] = -k_B \operatorname{Tr}\!\big(\hat{\rho}(t)\ln\hat{\rho}(t)\big) = -k_B \operatorname{Tr}\!\big(\hat{U}\hat{\rho}(0)\ln\hat{\rho}(0)\hat{U}^\dagger\big) = S_{\mathrm{vN}}[\hat{\rho}(0)]$$

这个结果并非矛盾，而是提示我们：$S_G$ 度量的是**我们关于系统微观态精细知识的信息量**。就像一滴不溶于水的墨水滴入搅动的水杯中，相空间里代表系综的“液滴”在哈密顿流下总体积严格不变，但在混沌动力学驱动下，它被极度拉伸、折叠成极其纤细复杂的丝状网络（filamentation），逐渐渗透到整个可及能量壳的每一个角落。若拥有无限精度显微镜，液滴体积分毫不增；但按任何有限宏观分辨率看，它已经与整杯水均匀混为一体。

### 4.2 粗粒化与 Boltzmann 宏观态熵

真正对应实验室里用温度计、气压计测出的热力学熵，是 **Boltzmann 熵（Boltzmann entropy）**——它不依赖系综，而是赋予**单个宏观系统**在每一时刻的微观态 $X \in \Gamma_E$ 的属性。

具体构造如下（按 Lebowitz 的现代清晰表述）：用一组宏观变量 $M$（例如将容器划分为若干宏观小格后，各格内的粒子数密度、动量密度与能量密度剖面）将能量壳 $\Gamma_E$ 划分为互不相交的**宏观态区域（macrostate cells）** $\Gamma_M$：

$$\Gamma_E = \bigsqcup_{M} \Gamma_M$$

每个宏观区域 $\Gamma_M$ 收集了所有在宏观测量精度下呈现相同宏观外观 $M$ 的微观态。对处于具体微观态 $X$ 的单系统，设其落入宏观区域 $\Gamma_{M(X)}$，定义其 **Boltzmann 熵**为该宏观区域无量纲相空间体积 $\lvert \Gamma_{M(X)} \rvert$（经典上指 $\frac{1}{N! h^{3N}}\int_{\Gamma_{M(X)}} \mathrm{d}\Gamma$，量子上指对应宏观子空间的维数）的对数：

$$\boxed{\;S_B(X) \equiv k_B \ln \lvert \Gamma_{M(X)} \rvert\;}$$

两种熵的本质差异总结如下：

| 对比维度 | 细粒 Gibbs / von Neumann 熵 $S_G$ | 粗粒 Boltzmann 熵 $S_B(X)$ |
| :--- | :--- | :--- |
| 作用对象 | 系综概率分布 $\rho(X,t)$ 或密度算符 $\hat{\rho}(t)$ | **单个系统**在时刻 $t$ 的微观态 $X(t)$ |
| 孤立演化行为 | 由 Liouville 定理 / 幺正性**严格守恒** | 随 $X(t)$ 跨入体积更大的宏观区域而**演化增长** |
| 粗粒化依赖 | 无粗粒化，保留全部微观关联细节 | 依赖宏观变量 $M$ 对能量壳的划分 |
| 平衡态关系 | 微正则均匀分布 $\rho_{\mathrm{eq}} = \lvert \Gamma_E\rvert^{-1}$ 下取极大值 | 落入平衡区 $\Gamma_{\mathrm{eq}}$ 时取 $k_B\ln\lvert\Gamma_{\mathrm{eq}}\rvert$，热力学极限下与 $S_G[\rho_{\mathrm{eq}}]$ 一致 |

### 4.3 压倒性的相体积比：$N$ 粒子自由膨胀的定量估算

为什么孤立系统的微观态 $X(t)$ 离开初始低熵区域 $\Gamma_{M_0}$ 后，几乎必然一路走进越来越大的宏观区域，并长久停留在平衡区 $\Gamma_{\mathrm{eq}}$ 内？关键不在于存在什么“把系统拉向平衡的神秘力量”，而在于当粒子数 $N \sim 10^{23}$ 时，**高维相空间中各宏观区域的体积差异达到超乎想象的指数级悬殊**。

考虑经典的绝热自由膨胀模型：容积为 $V$ 的绝热盒子被隔板等分为左右两半（各占 $V/2$）。初始时刻 $t = 0$，全部 $N$ 个理想气体分子都被限制在左半箱内（宏观态 $M_0$）。撤去隔板后，气体向整个容器自由膨胀，最终达到左右密度均匀的平衡态 $M_{\mathrm{eq}}$。

由于是理想气体且绝热，分子的动量分布约束（总动能 $E$ 所在的高维球壳）在撤去隔板前后完全相同，因此宏观态的相空间体积比就等于构型空间的体积比。设左半箱中的粒子数占比为 $f \equiv N_L / N$（$0 \le f \le 1$），对应宏观态的构型体积为：

$$\lvert \Gamma(f) \rvert \propto \binom{N}{N_L} \left(\frac{V}{2}\right)^N$$

1. **平衡态与初态的体积比**：所有构型总体积为 $V^N = 2^N (V/2)^N$，而几乎全部体积都集中在 $f \approx 1/2$ 的平衡区 $\Gamma_{\mathrm{eq}}$ 内。于是：

$$\frac{\lvert \Gamma_{\mathrm{eq}} \rvert}{\lvert \Gamma_0 \rvert} \approx \frac{V^N}{(V/2)^N} = 2^N$$

取 $N = 10^{23}$，这一相体积比高达 $2^{10^{23}} \approx 10^{3 \times 10^{22}}$！对应的 Boltzmann 熵增为：

$$\Delta S_B = S_B(M_{\mathrm{eq}}) - S_B(M_0) = k_B \ln(2^N) = N k_B \ln 2$$

这与现象热力学由可逆等温膨胀算出的 $\Delta S = N k_B \ln(V / (V/2)) = N k_B \ln 2$ 精确吻合。

2. **偏离平衡的大偏差指数压低**：对一般比例 $f$，应用 Stirling 公式 $\ln n! \approx n\ln n - n$，得到宏观态体积相对于平衡态的比值：

$$\frac{\lvert \Gamma(f) \rvert}{\lvert \Gamma(1/2) \rvert} \approx \exp\!\left\{-N\left[f\ln(2f) + (1-f)\ln\!\big(2(1-f)\big)\right]\right\}$$

在 $f = 1/2 + \delta$（$\lvert\delta\rvert \ll 1$）附近做 Taylor 展开，中括号内主项为 $2\delta^2$，故：

$$\boxed{\;\frac{\lvert \Gamma(1/2 + \delta) \rvert}{\lvert \Gamma(1/2) \rvert} \approx \exp\!\left(-2 N \delta^2\right)\;}$$

这个公式揭示了第 18 章所称的**典型性（typicality）**：能量壳 $\Gamma_E$ 并非由大小相近的宏观区域拼成，而是**几乎完全被单一的平衡区域 $\Gamma_{\mathrm{eq}}$ 独占**，所有肉眼可辨的非平衡态加在一起，也只是镶嵌在 $\Gamma_{\mathrm{eq}}$ 边角上的微不足道的尘埃。微观轨线之所以“走向平衡并留在平衡”，无非是因为只要动力学没有被多余守恒律锁死，从极小区域 $\Gamma_{M_0}$ 走出来的绝大多数轨线，在四面八方几乎全是 $\Gamma_{\mathrm{eq}}$ 的空间里，压根无处可去，只能一头扎进 $\Gamma_{\mathrm{eq}}$。

### 4.4 定量回应两大经典佯谬

借助上述图像，Boltzmann 对 Zermelo 与 Loschmidt 给出了极具穿透力的回应：

- **回应 Zermelo 回归佯谬**：Poincaré 回归定理在数学上完全正确——孤立盒中的全部气体**确实**会在足够长的时间后全部退回左半边！但“足够长”是多长？按照 Kac 引理的统计估算，若某低熵宏观态在能量壳中所占概率测度为 $P_0 = \lvert \Gamma_0\rvert / \lvert\Gamma_E\rvert$，系统每隔微观弛豫/穿越时间 $\tau_0$ 独立采样一次，则平均回归时间尺度为：

$$\tau_{\mathrm{rec}} \sim \frac{\tau_0}{P_0} = \tau_0 \cdot 2^N = \tau_0 \exp(N\ln 2)$$

取 $\tau_0 \sim 10^{-10}\,\mathrm{s}$。即使仅对 $N = 100$ 个分子，$\tau_{\mathrm{rec}} \sim 10^{-10}\times 2^{100} \approx 1.3\times 10^{20}\,\mathrm{s}$，已经超过当前宇宙年龄（$t_U \approx 4.3 \times 10^{17}\,\mathrm{s}$）数百倍！对于一摩尔宏观气体（$N \sim 10^{23}$），$\tau_{\mathrm{rec}} \sim \exp(10^{23})\,\mathrm{s}$——即便把单位从秒换成亿倍宇宙年龄，指数上的 $10^{23}$ 连最末位有效数字都不曾动摇。据传 Boltzmann 曾幽默回应 Zermelo：“**祝你活得够长，能亲眼看到它回来！**”反之，若系统极小（如 $N \sim 10$），回归时间不过亚微秒，熵确实会频繁自发下降——第二定律本来就是大 $N$ 意义下的压倒性概率定律，而非绝对机械禁令（小系统中的熵减概率将在第 20 章的涨落定理中精确量化）。

- **回应 Loschmidt 可逆性佯谬**：时间反演的熵减轨线同样真实存在，但它们并不构成对热力学第二定律的威胁，原因有二。其一，在相体积意义下，从 $\Gamma_{\mathrm{eq}}$ 中挑中一条恰好能退回 $\Gamma_{M_0}$ 的反演态，其先验概率仅为 $\lvert \Gamma_{M_0}\rvert / \lvert\Gamma_{\mathrm{eq}}\rvert \sim 2^{-N}$，属于极端**非典型（atypical）**初态；除非人为精密制备，自然界不会“无缘无故”处于如此高度协调的微观关联之中。其二，更深刻的是**动力学混沌的极端不稳定性**：多体碰撞系统具有正的最大 Lyapunov 指数 $\lambda \gt 0$，相空间中任意微小偏差 $\delta X_0$ 都会按 $\lvert \delta X(t)\rvert \sim \lvert \delta X_0\rvert e^{\lambda t}$ 指数放大。1914 年 Borel 曾做过著名估算（详见自检题 4）：即使你真的将箱中 $10^{23}$ 个分子的速度完美反向，只要数光年外一颗恒星上移动了一千克质量，其引力场微扰传递过来所造成的极微小偏转，经由硬球碰撞的指数放大，在短短几十次碰撞（数纳秒）内便会彻底瓦解精密的逆向关联，使系统重新掉回熵增的典型轨道。

> **注（Hahn 自旋回波）**：在核磁共振实验中，如果体系的自由度被高度隔离且有效相互作用极弱，通过巧妙的射频 $\pi$ 脉冲反转自旋进动相位，确实可以在毫秒级时间尺度内让看似已经退相干的宏观磁化强度重新聚焦（**自旋回波 / Loschmidt echo**）。这一实验精彩地证明：微观动力学确实是时间可逆的，所谓“不可逆”归根结底是复杂多体关联在实践中不可控地逸散到了无法追踪的微观自由度之中。

## 5. 为什么还不够？时间对称的 U 形悖论与过去假设

行文至此，许多入门教材便宣告问题已经彻底解决。然而，一个更加深刻、也更具震撼力的逻辑漏洞正潜伏在刚才的概率论证背后。

### 5.1 仅靠概率与微观定律会推导出时间对称的 U 形熵曲线

设想你在今天正午 $t = t_0$ 走进房间，看见桌上的绝热杯中有一块**半融化的冰块**漂在温水里。这个系统此刻处于一个中等低熵的非平衡宏观态 $M(t_0)$。

现在请你严格依照第 4 节的逻辑做两项推演——只利用时间反演对称的微观动力学，并假设系统的微观态是在当前宏观态区域 $\Gamma_{M(t_0)}$ 内按 Liouville 测度**典型（均匀）随机选取**的：

1. **向未来预测（prediction，$t \gt t_0$）**：由于 $\Gamma_{M(t_0)}$ 周围被巨大的平衡区 $\Gamma_{\mathrm{eq}}$ 包围，从 $\Gamma_{M(t_0)}$ 均匀采样的几乎所有微观态，在 $t \gt t_0$ 时都会演化向更高熵的宏观态——冰块继续融化，最终变成一杯室温均匀的水：$S_B(t) \gt S_B(t_0)$。这完全符合经验。
2. **向过去逆推（retrodiction，$t \lt t_0$）**：请用完全相同的规则反推十分钟前（$t = t_0 - \Delta t$）发生了什么！因为宏观区域本身是速度反演不变的，即 $\mathcal{T}(\Gamma_{M(t_0)}) = \Gamma_{M(t_0)}$，且微观演化满足 $\Phi_{-\Delta t} = \mathcal{T}\circ \Phi_{\Delta t}\circ \mathcal{T}$，**只要一个微观态 $X \in \Gamma_{M(t_0)}$ 向未来演化会熵增，那么它的镜像态 $\mathcal{T} X \in \Gamma_{M(t_0)}$ 向过去演化也必然熵增！** 于是，单纯的典型性论证不可避免地推出：对 $\Gamma_{M(t_0)}$ 中几乎所有微观态，在 $t \lt t_0$ 时熵同样更高：

$$S_B(t_0 - \Delta t) \gt S_B(t_0) \quad \text{且} \quad S_B(t_0 + \Delta t) \gt S_B(t_0)$$

换言之，如果不附加任何额外条件，统计力学给出的根本不是单调上升的时间之箭，而是一条以“现在”为谷底的**时间对称 U 形熵曲线**！它预言：你眼前这块半融化的冰块，十分钟前并不是一块更大的冰块，而是从一杯完全热平衡的温水中靠极罕见的自发热涨落凭空凝结出来的！

把这一逻辑推演到整个宇宙，便会得到臭名昭著的 **Boltzmann 大脑悖论**：在无边界条件的纯平衡涨落图景中，通过热涨落直接随机拼出一个带有虚假历史记忆的孤立大脑，其熵代价远低于涨落出整片拥有百亿年演化史的低熵宇宙；因此任何观察者都应当以压倒性概率发现自己下一秒就消散在热平衡虚空中——这彻底摧毁了经验科学的根基。

### 5.2 过去假设（Past Hypothesis）与分枝系统

问题出在哪里？出在我们偷偷把“此刻在 $\Gamma_{M(t_0)}$ 上均匀采样”当成了对过去也适用的无条件假设。事实上，我们在 $t_0$ 看到的冰块**绝非** $\Gamma_{M(t_0)}$ 中的典型点——向未来看，它的确表现得像典型点（继续融化）；但向过去看，它属于 $\Gamma_{M(t_0)}$ 中一个极其特殊的子集，其过去轨线一路连向更低熵的冰箱、电站、太阳，乃至宇宙的开端！

由此，物理学必须承认：**单向的热力学时间之箭无法仅从时间对称的动力学定律中推导出来；必须额外追加一条关于宇宙初始态的全局非对称边界条件**（哲学家 David Albert 将其命名为 **Past Hypothesis**，核心思想最早由 Boltzmann 与 Feynman 清晰阐明）：

> **过去假设（Past Hypothesis）**：在遥远的过去（大爆炸时期 $t = t_{\mathrm{init}}$），我们的宇宙处于一个极其特殊的极低熵宏观态 $M_{\mathrm{past}}$（相空间体积 $\lvert \Gamma_{M_{\mathrm{past}}}\rvert \ll \lvert \Gamma_E\rvert$）。

加入过去假设后，我们在时刻 $t_0$ 对微观态 $X$ 所做的合理概率分布不再是 $\Gamma_{M(t_0)}$ 上的无条件均匀分布，而是**条件概率分布**——均匀分布在如下交集上：

$$\Gamma_{\mathrm{cond}}(t_0) \equiv \Gamma_{M(t_0)} \cap \Phi_{t_0 - t_{\mathrm{init}}}\!\left(\Gamma_{M_{\mathrm{past}}}\right)$$

这条约束一举斩断了 U 形曲线的左支：

- **向过去回溯**：所有满足条件的轨线被“钉死”在更低熵的起点 $\Gamma_{M_{\mathrm{past}}}$ 上，因此从 $t_{\mathrm{init}}$ 到 $t_0$，熵总体上是从更低值一路攀升至此的——半融化的冰块在十分钟前必然更大。
- **向未来演进**：未来端没有任何低熵终态约束，轨线依然自由地滑向体积大得多的平衡海 $\Gamma_{\mathrm{eq}}$，因此从 $t_0$ 向未来，熵继续增加——冰块继续融化。

实验室里一个个相对孤立的子系统（杯中冰块、正在扩散的气体、燃烧的蜡烛）之所以在形成瞬间就处于低熵初态，并不需要为每个杯子单独设定“过去假设”。Hans Reichenbach 将它们称为**分枝系统（branch systems）**：它们都从太阳–地球–宇宙这个宏大的非平衡低熵背景中“分枝”出来（太阳以约 $5800\,\mathrm{K}$ 的高能低熵光子照耀地球，地球再将同等能量以约 $300\,\mathrm{K}$ 的低能高熵红外光子辐射向寒冷深空，每吸收一个太阳光子大约向外发射约 $20$ 个红外光子，源源不断地为地球输出负熵流）。所有局域的不可逆过程，本质上都是大爆炸初始低熵资本在百亿年间层层兑现的“支票”。

### 5.3 早期宇宙为何熵极低？——引力自由度与黑洞熵的反转图像

过去假设立刻引出一个令初学者大惑不解的宇宙学反问：根据[第 13 章（光子气体与黑体辐射）](13-photon-gas-blackbody.md)，宇宙微波背景（CMB）展现出近乎完美的黑体谱，且空间温度涨落低至 $\delta T / T \sim 10^{-5}$。这说明大爆炸后约 $38$ 万年时的早期宇宙处于极度均匀、高度热平衡的炽热等离子体状态——**热平衡不就是最大熵态吗？为什么反而说早期宇宙熵极低？**

Roger Penrose 指出，这一表观矛盾的症结在于**遗漏了引力自由度**。普通短程作用气体与长程吸引引力系统的熵行为恰好完全相反：

- **普通气体（忽略引力）**：分子倾向于充满整个容器，**均匀分布是最大熵态**，聚集成团是低熵态。
- **自引力系统**：由于引力只有吸引没有排斥（负热容特征），把物质均匀平滑地摊在空间里意味着巨大的未释放引力势能，极不稳定；一旦发生轻微扰动，物质便自发坍缩成星云、恒星、星系，直至最终形成**黑洞**。因此，在包含引力的完整相空间中，**空间高度光滑均匀的时空（Weyl 曲率近乎为零）反而是极度特殊的极低熵态，而充满黑洞的极度团块化时空才是高熵态！**

我们可以用[广义相对论书第 13 章（黑洞热力学初步）](../../general-relativity/docs/13-black-hole-thermodynamics.md)的 Bekenstein–Hawking 熵公式把这一对比定量化：

$$S_{\mathrm{BH}} = \frac{k_B c^3 A}{4 G_N \hbar} = \frac{4\pi k_B G_N M^2}{\hbar c}$$

其中 $A = 4\pi r_s^2 = 16\pi G_N^2 M^2 / c^4$ 是质量为 $M$ 的 Schwarzschild 黑洞视界面积。由于 $S_{\mathrm{BH}} \propto M^2$（严格超广延），合并坍缩会令熵爆炸式增长：

1. **早期宇宙物质与辐射的总熵**：可观测宇宙中由 CMB 光子（及中微子）主导的非引力熵约为 $S_{\mathrm{CMB}} \sim 10^{88}\text{--}10^{90}\,k_B$（自检题 5 给出完整计算）。
2. **当前宇宙的黑洞熵**：仅凭星系中心的超大质量黑洞（如 $M \sim 10^8\text{--}10^{10}\,M_\odot$），引力熵已跃升至 $S_{\mathrm{SMBH}} \sim 10^{104}\,k_B$，比全部光子和重子熵高出十几个数量级。
3. **最大引力熵上限**：若将可观测宇宙的全部质能（$M_U \sim 10^{53}\,\mathrm{kg}$）坍缩成一个巨型黑洞，其熵高达 $S_{\max} \sim 10^{123}\,k_B$。

对比 $S_{\mathrm{init}} \sim 10^{89}\,k_B$ 与 $S_{\max} \sim 10^{123}\,k_B$，早期宇宙在大爆炸时所处的相空间体积占可及总体积的比例大约为：

$$\frac{\lvert \Gamma_{M_{\mathrm{past}}} \rvert}{\lvert \Gamma_{\max} \rvert} \sim \exp\!\left(\frac{S_{\mathrm{init}} - S_{\max}}{k_B}\right) \sim \exp\!\left(-10^{123}\right)$$

这正是 Penrose 的著名惊叹：早期宇宙的物质与辐射虽已接近局域热平衡，但其引力自由度却被“冻结”在近乎零熵的极度光滑态中，仿佛创世之初用针尖在相空间中精准刺中了占比仅 $10^{-10^{123}}$ 的一个微点。暴胀理论能否自然解释这一极低引力熵起点，抑或需要借助完整量子引力导出类似 Penrose 的“Weyl 曲率假说”，至今仍是基础物理最迷人的开放问题。

## 6. 几支“时间之箭”的关联与辨析

物理文献中常并列讨论多种表现出时间不对称性的现象，称为不同的“时间之箭”。在明确了“统计典型性 + 过去假设”的主干之后，它们之间的从属与区别便清晰可辨：

| 时间之箭 | 宏观表现 | 与热力学时间之箭的关系 |
| :--- | :--- | :--- |
| **热力学之箭** | 孤立系统熵增，耗散、扩散与热传导单向进行 | 核心主干：源于微观统计典型性与宇宙低熵过去假设 |
| **心理学 / 记忆之箭** | 我们拥有过去的可靠记录，却只能预测而不能“记住”未来 | **从属于热力学之箭**：形成稳定记忆记录是物理擦除/写入过程，必须伴随向环境排熵（见第 20 章 Landauer 原理）；同时唯有过去有低熵锚点，当前痕迹才能作为历史的可靠证据 |
| **电磁辐射之箭** | 加速电荷向外发射发散的推迟波，而非从无穷远相干汇聚的超前波 | **与热力学/宇宙学边界条件紧密耦合**：Maxwell 方程本身 $T$ 对称；宇宙早期无相干入射辐射（Sommerfeld 辐射条件）且低温吸收体充当熵汇，使超前波在宏观上无法自发协同出现 |
| **宇宙学之箭** | 宇宙空间尺度因子随时间膨胀（$\dot{a} \gt 0$） | **独立但早期耦合**：过去假设发生在宇宙高密起点（大爆炸），并不自动绑定于 $\dot{a} \gt 0$；若宇宙未来重新坍缩（$\dot{a} \lt 0$），只要末态不附加低熵终值条件，熵仍将继续增长（直至热寂或大挤压黑洞合并） |

## 小结

本章完整拆解了连接可逆微观力学与不可逆宏观热力学的四级逻辑阶梯：

1. **确立冲突**：哈密顿、Maxwell 与薛定谔方程全部时间反演对称；Loschmidt 可逆性佯谬与 Zermelo–Poincaré 回归佯谬严格证明，单靠微观动力学无法禁止熵减。
2. **区分两类熵**：孤立演化的细粒 Gibbs/von Neumann 熵严格守恒；真正随时间增长的是基于宏观粗粒划分、赋予单系统的 Boltzmann 熵 $S_B(X) = k_B \ln \lvert \Gamma_{M(X)}\rvert$。
3. **统计典型性与混沌**：高维相空间中平衡态占据压倒性体积（如自由膨胀体积比 $2^N$），使得 Poincaré 回归时间长达 $\sim \tau_0 e^{N\ln 2}$ 远超宇宙年龄，而混沌指数不稳定性令 Loschmidt 精确反演在极微弱外界扰动下瞬间瓦解。
4. **补齐边界条件**：仅凭对称动力学与典型性会推出时间对称的 U 形熵曲线；必须追加**过去假设**（宇宙诞生于引力自由度极光滑的低熵初态，其熵远低于黑洞熵上限 $S_{\max} \sim 10^{123}\,k_B$），才能真正钉死单向热力学时间之箭，并统摄记忆与辐射之箭。

**通向下游的接口**：
- **第 20 章（信息热力学）**：当系统不再是宏观大 $N$，或引入“测量—反馈—擦除”的 Maxwell 妖时，小概率的局域熵减如何服从精确的 Jarzynski 等式与 Crooks 涨落定理，以及记忆之箭为何以 Landauer 擦除热 $k_B T \ln 2$ 为代价。
- **第 26 章（Boltzmann 输运方程）**：深入动力学方程层面，看分子混沌假设（Stosszahlansatz）如何在双体碰撞项里显式破缺时间反演对称并导出 $H$ 定理。
- **[广义相对论书第 13 章](../../general-relativity/docs/13-black-hole-thermodynamics.md)与[QFT 书第 8 阶段](../../qft-sm/README.md)**：黑洞熵的微观态计数与量子引力如何解释宇宙初始极低引力熵的终极起源。

## 自检问题

**1.** 证明在经典哈密顿力学中，细粒 Gibbs 熵 $S_G[\rho] = -k_B \int \rho \ln(h^{3N}\rho)\,\mathrm{d}\Gamma$ 在 Liouville 演化下严格守恒；并同样证明量子力学中的细粒 von Neumann 熵 $S_{\mathrm{vN}}[\hat{\rho}] = -k_B \operatorname{Tr}(\hat{\rho}\ln\hat{\rho})$ 在孤立幺正演化下严格守恒。

<details markdown="1">
<summary>点击显示答案</summary>

**经典情形（细粒 Gibbs 熵）**：

设相空间概率密度 $\rho(X, t)$ 满足 Liouville 方程 $\frac{\partial \rho}{\partial t} + \{\rho, H\} = 0$，并且 $\rho$ 在相空间无穷远处足够快地趋于零。对 $S_G[\rho]$ 关于时间求导：

$$\frac{\mathrm{d}S_G}{\mathrm{d}t} = -k_B \int_{\Gamma} \frac{\partial \rho}{\partial t} \Big[\ln\!\big(h^{3N}\rho\big) + 1\Big]\,\mathrm{d}\Gamma$$

利用归一性 $\int \rho\,\mathrm{d}\Gamma = 1$，常数项积分 $\int \frac{\partial \rho}{\partial t}\,\mathrm{d}\Gamma = \frac{\mathrm{d}}{\mathrm{d}t}(1) = 0$。将 $\frac{\partial \rho}{\partial t} = -\{\rho, H\} = -\nabla_\Gamma \cdot (\rho\,\mathbf{v}_\Gamma)$ 代入（其中相空间流速 $\mathbf{v}_\Gamma = (\dot{\mathbf{q}}, \dot{\mathbf{p}})$ 满足哈密顿不可压缩条件 $\nabla_\Gamma \cdot \mathbf{v}_\Gamma = \sum_i (\frac{\partial^2 H}{\partial q_i \partial p_i} - \frac{\partial^2 H}{\partial p_i \partial q_i}) = 0$），再做分部积分：

$$\frac{\mathrm{d}S_G}{\mathrm{d}t} = k_B \int_{\Gamma} \big(\mathbf{v}_\Gamma \cdot \nabla_\Gamma \rho\big)\ln\!\big(h^{3N}\rho\big)\,\mathrm{d}\Gamma = k_B \int_{\Gamma} \mathbf{v}_\Gamma \cdot \nabla_\Gamma\!\left[\rho\ln\!\big(h^{3N}\rho\big) - \rho\right]\mathrm{d}\Gamma$$

利用散度定理与 $\nabla_\Gamma \cdot \mathbf{v}_\Gamma = 0$：

$$\frac{\mathrm{d}S_G}{\mathrm{d}t} = k_B \int_{\Gamma} \nabla_\Gamma \cdot \!\Big(\mathbf{v}_\Gamma \big[\rho\ln(h^{3N}\rho) - \rho\big]\Big)\,\mathrm{d}\Gamma = 0$$

（亦可直接利用哈密顿流保测 $\mathrm{d}\Gamma_t = \mathrm{d}\Gamma_0$ 及 $\rho(X_t, t) = \rho(X_0, 0)$，做换元直接看出积分值与 $t$ 无关。）

**量子情形（细粒 von Neumann 熵）**：

在孤立量子系统中，密度算符随时间做幺正演化 $\hat{\rho}(t) = \hat{U}(t)\hat{\rho}(0)\hat{U}^\dagger(t)$，其中 $\hat{U}^\dagger \hat{U} = \hat{U}\hat{U}^\dagger = \hat{I}$。设 $\hat{\rho}(0)$ 的谱分解为 $\hat{\rho}(0) = \sum_n p_n \lvert n\rangle\langle n\rvert$，则 $\hat{\rho}(t) = \sum_n p_n \big(\hat{U}\lvert n\rangle\big)\big(\langle n\rvert\hat{U}^\dagger\big)$，其全部本征值 $\{p_n\}$ 在幺正相似变换下严格不变，且满足算符函数关系 $\ln\hat{\rho}(t) = \hat{U}(t)\big(\ln\hat{\rho}(0)\big)\hat{U}^\dagger(t)$。代入定义并利用迹的循环不变性：

$$S_{\mathrm{vN}}[\hat{\rho}(t)] = -k_B \operatorname{Tr}\!\Big(\hat{U}\hat{\rho}(0)\hat{U}^\dagger \hat{U}\big(\ln\hat{\rho}(0)\big)\hat{U}^\dagger\Big) = -k_B \operatorname{Tr}\!\Big(\hat{U}^\dagger \hat{U}\,\hat{\rho}(0)\ln\hat{\rho}(0)\Big) = S_{\mathrm{vN}}[\hat{\rho}(0)]$$

因此两种细粒熵在孤立演化下皆严格守恒。

</details>

**2.** 考虑容积为 $V$ 的绝热容器中装有 $N$ 个无相互作用经典理想气体分子。平衡态下左右两半容器（各占 $V/2$）各含约 $N/2$ 个分子。利用 Stirling 公式，推导自发涨落到左半容器粒子数为 $N_L = \left(\frac{1}{2} + \delta\right)N$（$\lvert\delta\rvert \ll 1$）时的 Boltzmann 熵变 $\Delta S_B(\delta)$ 与出现概率 $P(\delta)$；若取 $N = 10^{22}$、微小宏观偏离 $\delta = 10^{-6}$，估算 $P(\delta)$ 的数量级。

<details markdown="1">
<summary>点击显示答案</summary>

每个分子独立处于左半室或右半室的等概率均为 $1/2$，故左室恰好有 $N_L$ 个分子、右室有 $N_R = N - N_L$ 个分子的概率服从二项分布：

$$P(N_L) = \frac{1}{2^N}\binom{N}{N_L} = \frac{1}{2^N}\frac{N!}{N_L!\,N_R!}$$

代入含前因子的 Stirling 近似 $\ln n! \approx n\ln n - n + \frac{1}{2}\ln(2\pi n)$，得：

$$\ln P(N_L) \approx -N\ln 2 + N\ln N - N_L \ln N_L - N_R \ln N_R + \frac{1}{2}\ln\frac{N}{2\pi N_L N_R}$$

记 $N_L = (\frac{1}{2} + \delta)N$、$N_R = (\frac{1}{2} - \delta)N$，则 $N_L N_R \approx N^2 / 4$，对数主项化简为：

$$-N\ln 2 - N\left[\left(\frac{1}{2}+\delta\right)\ln\!\left(\frac{1}{2}+\delta\right) + \left(\frac{1}{2}-\delta\right)\ln\!\left(\frac{1}{2}-\delta\right)\right] = -N\left[\left(\frac{1}{2}+\delta\right)\ln(1+2\delta) + \left(\frac{1}{2}-\delta\right)\ln(1-2\delta)\right]$$

对小量 $\lvert\delta\rvert \ll 1$ 展开 $\ln(1 \pm 2\delta) = \pm 2\delta - 2\delta^2 + \mathcal{O}(\delta^3)$：

$$\left(\frac{1}{2}+\delta\right)(2\delta - 2\delta^2) + \left(\frac{1}{2}-\delta\right)(-2\delta - 2\delta^2) = (\delta + \delta^2) + (-\delta + \delta^2) + \mathcal{O}(\delta^4) = 2\delta^2 + \mathcal{O}(\delta^4)$$

由此立得宏观态相对于最概然态（$\delta = 0$）的 Boltzmann 熵变与概率分布：

$$\Delta S_B(\delta) = S_B(\delta) - S_B(0) = k_B \ln\frac{P(\delta)}{P(0)} \approx -2 N k_B \delta^2$$

$$P(\delta) \approx \sqrt{\frac{2}{\pi N}}\exp\!\left(-2 N \delta^2\right)$$

代入 $N = 10^{22}$ 与 $\delta = 10^{-6}$：

$$2 N \delta^2 = 2 \times 10^{22} \times 10^{-12} = 2 \times 10^{10}$$

换算为以 $10$ 为底的幂次（$\log_{10} e \approx 0.4343$），前因子 $\sqrt{2/(\pi N)} \sim 10^{-11}$ 相比指数微不足道：

$$P(\delta = 10^{-6}) \sim \exp\!\left(-2 \times 10^{10}\right) \approx 10^{-8.7 \times 10^{9}}$$

即使仅仅百万分之一的宏观密度涨落，其发生概率在宏观粒子数下也已被压低到彻底不可观测的程度。

</details>

**3.** 设容积为 $V$ 的孤立盒子内有 $N$ 个理想气体分子，单个分子在左右两半空间之间穿越的特征时间尺度为 $\tau_0 = 10^{-10}\,\mathrm{s}$。利用统计回归时间估算 $\tau_{\mathrm{rec}} \sim \tau_0 / P_0$（其中 $P_0 = 2^{-N}$ 为全部 $N$ 个分子同时退回左半盒的概率），分别估算 $N = 10$、$N = 50$ 与 $N = 10^{20}$ 时的平均回归时间（宇宙年龄取 $t_U \approx 4.3 \times 10^{17}\,\mathrm{s}$），并讨论这说明第二定律具有怎样的适用界限。

<details markdown="1">
<summary>点击显示答案</summary>

按估算公式 $\tau_{\mathrm{rec}} \sim \tau_0 \cdot 2^N = 10^{-10} \times 2^N\,\mathrm{s}$（利用 $\log_{10} 2 \approx 0.3010$）：

1. **$N = 10$**：

$$\tau_{\mathrm{rec}} \sim 10^{-10} \times 2^{10}\,\mathrm{s} = 10^{-10} \times 1024\,\mathrm{s} \approx 1.0 \times 10^{-7}\,\mathrm{s}$$

大约每 $0.1\,\mu\mathrm{s}$ 全部 $10$ 个分子就会自发汇集到左半边一次！在如此小的系统中，宏观不可逆性完全不成立，熵会剧烈且频繁地上下涨落。

2. **$N = 50$**：

$$\tau_{\mathrm{rec}} \sim 10^{-10} \times 2^{50}\,\mathrm{s} \approx 10^{-10} \times 1.13 \times 10^{15}\,\mathrm{s} \approx 1.1 \times 10^{5}\,\mathrm{s} \approx 1.3\,\text{天}$$

仅仅 $50$ 个分子，等待一次完全回归就已需要一天以上；若增至 $N = 100$，则 $\tau_{\mathrm{rec}} \sim 1.3 \times 10^{20}\,\mathrm{s} \approx 300\,t_U$，已远远超出当前宇宙年龄。

3. **$N = 10^{20}$**：

$$\tau_{\mathrm{rec}} \sim 10^{-10} \times 10^{0.301 \times 10^{20}}\,\mathrm{s} \approx 10^{3.01 \times 10^{19}}\,\mathrm{s}$$

与宇宙年龄 $t_U \approx 4.3 \times 10^{17}\,\mathrm{s}$ 相比，不仅 $\tau_{\mathrm{rec}} \gg t_U$，甚至连 $\log_{10}(\tau_{\mathrm{rec}}/\mathrm{s}) \approx 3\times 10^{19}$ 本身都比 $t_U$ 还要大两个数量级。

**物理结论**：热力学第二定律并非绝对的机械定律，而是在**热力学大 $N$ 极限**与**远小于 Poincaré 回归时间的观测窗口**内成立的统计定律。对微观小系统（纳米机器、生物分子马达、少数粒子阱），短时熵减不仅可能，而且常见；对宏观物体，回归时间呈指数发散，使概率意义上的“几乎必然”在物理实践中与“绝对定律”毫无差别。

</details>

**4.** （Borel 混沌微扰估算）考虑常温常压下的硬球气体：分子直径 $d \approx 3 \times 10^{-10}\,\mathrm{m}$，平均自由程 $\ell \approx 10^{-7}\,\mathrm{m}$，平均热速率 $\bar{v} \approx 500\,\mathrm{m/s}$。假设你在 $t = 0$ 将所有分子速度完美反向以实现 Loschmidt 逆演化，但距此 $R = 1\,\text{光年} \approx 10^{16}\,\mathrm{m}$ 处有一个质量 $m = 1\,\mathrm{kg}$ 的物体移动了 $\Delta R = 1\,\mathrm{m}$。
(a) 估算该位移引起的引力加速度变化 $\delta a \sim G_N m \Delta R / R^3$（取 $G_N \approx 6.67 \times 10^{-11}\,\mathrm{m^3/(kg\cdot s^2)}$），以及在单次自由飞行时间 $\tau_c = \ell / \bar{v}$ 内由此导致的下次硬球碰撞角初始偏差 $\delta\theta_0$；
(b) 证明硬球每次碰撞大致将角度误差放大约 $\ell / d$ 倍，据此估算经过多少次碰撞（以及多长时间）角度偏差会放大到 $\delta\theta_n \sim 1\,\mathrm{rad}$，从而彻底摧毁 Loschmidt 反演？

<details markdown="1">
<summary>点击显示答案</summary>

**(a) 初始引力微扰与首碰角偏差**：

质量 $m$ 在距离 $R$ 处产生的引力加速度大小为 $a = G_N m / R^2$，位置移动 $\Delta R$ 引起的加速度变化（差分阶）为：

$$\delta a \sim \frac{G_N m\,\Delta R}{R^3} \approx \frac{6.67 \times 10^{-11} \times 1 \times 1}{(10^{16})^3}\,\mathrm{m/s^2} \approx 6.7 \times 10^{-59}\,\mathrm{m/s^2}$$

分子的平均自由飞行时间为：

$$\tau_c = \frac{\ell}{\bar{v}} = \frac{10^{-7}}{500}\,\mathrm{s} = 2.0 \times 10^{-10}\,\mathrm{s}$$

在一次自由飞行内，该微扰加速度引起分子轨道的横向位移偏差约为：

$$\delta x_0 \sim \frac{1}{2}\,\delta a\,\tau_c^2 \approx \frac{1}{2} \times 6.7 \times 10^{-59} \times (2.0 \times 10^{-10})^2\,\mathrm{m} \approx 1.3 \times 10^{-78}\,\mathrm{m}$$

分子撞击下一个直径为 $d$ 的硬球时，撞击点在凸球面上的法线方向（因而反射出射角）的偏差为：

$$\delta\theta_0 \sim \frac{\delta x_0}{d} \approx \frac{1.3 \times 10^{-78}}{3 \times 10^{-10}}\,\mathrm{rad} \approx 4.4 \times 10^{-69}\,\mathrm{rad}$$

**(b) 碰撞放大倍数与失相时间**：

若第 $k$ 次碰撞后出射角存在小偏差 $\delta\theta_k$，分子飞行距离 $\ell$ 到达下一次碰撞时，横向落点偏差放大为 $\delta x_{k+1} \approx \ell\,\delta\theta_k$。由于硬球表面曲率半径为 $d/2$，落点移动 $\delta x_{k+1}$ 使表面法线偏转 $\delta\phi \sim \delta x_{k+1} / (d/2)$，从而出射角偏差变为（略去量级 $1$ 几何因子）：

$$\delta\theta_{k+1} \sim \frac{\ell}{d}\,\delta\theta_k$$

单次碰撞的放大倍数为 $\Lambda \equiv \ell / d \approx 10^{-7} / (3 \times 10^{-10}) \approx 3.3 \times 10^2$。经过 $n$ 次碰撞后，角度误差按几何级数指数增长：

$$\delta\theta_n \sim \delta\theta_0 \left(\frac{\ell}{d}\right)^n$$

令 $\delta\theta_n \sim 1\,\mathrm{rad}$，两边取常用对数解出 $n$：

$$n \approx \frac{\log_{10}(1/\delta\theta_0)}{\log_{10}(\ell/d)} \approx \frac{\log_{10}(2.3 \times 10^{68})}{\log_{10}(333)} \approx \frac{68.4}{2.52} \approx 27$$

只需大约 **$27$ 次碰撞**，角度误差即达到 $1\,\mathrm{rad}$ 量级，分子完全错过原本应当发生逆向对撞的伙伴，精细的 Loschmidt 反向关联彻底瓦解！对应的真实物理时间仅为：

$$t \approx n\tau_c \approx 27 \times 2.0 \times 10^{-10}\,\mathrm{s} \approx 5.4 \times 10^{-9}\,\mathrm{s}$$

即大约 **$5$ 纳秒**！这定量展示了动力学混沌如何使 Loschmidt 反演在物理世界中对任意微小的外部扰动都极端脆弱。

</details>

**5.** （早期宇宙光子熵与黑洞最大熵的定量对比）利用黑体辐射熵密度公式 $s_\gamma = \frac{4}{3} a T^3$（其中辐射常数 $a = \frac{\pi^2 k_B^4}{15 \hbar^3 c^3}$）与 Bekenstein–Hawking 黑洞熵公式 $S_{\mathrm{BH}} = \frac{4\pi k_B G_N M^2}{\hbar c}$，取常数 $k_B = 1.381 \times 10^{-23}\,\mathrm{J/K}$、$\hbar c = 3.162 \times 10^{-26}\,\mathrm{J\cdot m}$、$G_N = 6.674 \times 10^{-11}\,\mathrm{m^3/(kg\cdot s^2)}$：
(a) 估算半径为 $R_U \approx 4.4 \times 10^{26}\,\mathrm{m}$ 的可观测宇宙中当前 CMB（$T \approx 2.73\,\mathrm{K}$）的总无量纲熵 $S_{\mathrm{CMB}} / k_B$；
(b) 估算若将可观测宇宙的总质量 $M_U \approx 10^{53}\,\mathrm{kg}$ 坍缩为一个 Schwarzschild 黑洞时的总无量纲熵 $S_{\max} / k_B$；
(c) 结合 (a)、(b) 的结果，说明为什么高度均匀热平衡的早期宇宙在计入引力后依然处于极低熵态。

<details markdown="1">
<summary>点击显示答案</summary>

**(a) 可观测宇宙的 CMB 光子熵**：

将辐射常数 $a = \frac{\pi^2 k_B^4}{15 \hbar^3 c^3}$ 代入光子熵密度公式，化为无量纲形式：

$$\frac{s_\gamma}{k_B} = \frac{4\pi^2}{45}\left(\frac{k_B T}{\hbar c}\right)^3$$

先计算特征热波数：

$$\frac{k_B T}{\hbar c} = \frac{1.381 \times 10^{-23} \times 2.73}{3.162 \times 10^{-26}}\,\mathrm{m^{-1}} \approx 1.19 \times 10^3\,\mathrm{m^{-1}}$$

代入熵密度公式（其中 $\frac{4\pi^2}{45} \approx 0.877$）：

$$\frac{s_\gamma}{k_B} \approx 0.877 \times \left(1.19 \times 10^3\right)^3\,\mathrm{m^{-3}} \approx 1.48 \times 10^9\,\mathrm{m^{-3}}$$

可观测宇宙的体积为 $V_U = \frac{4}{3}\pi R_U^3 \approx 4.189 \times (4.4 \times 10^{26})^3\,\mathrm{m^3} \approx 3.57 \times 10^{80}\,\mathrm{m^3}$。因此 CMB 总光子熵为：

$$\frac{S_{\mathrm{CMB}}}{k_B} = \frac{s_\gamma}{k_B}\,V_U \approx \left(1.48 \times 10^9\right) \times \left(3.57 \times 10^{80}\right) \approx 5.3 \times 10^{89}$$

（由于宇宙绝热膨胀近似守恒共动熵密度，这一数值亦代表早期复合时期辐射与物质的熵量级，约为 $10^{89}\text{--}10^{90}\,k_B$。）

**(b) 宇宙总质量坍缩为单个黑洞的最大熵**：

直接代入 Bekenstein–Hawking 公式：

$$\frac{S_{\max}}{k_B} = \frac{4\pi G_N M_U^2}{\hbar c} \approx \frac{4\pi \times 6.674 \times 10^{-11} \times (10^{53})^2}{3.162 \times 10^{-26}} \approx \frac{8.39 \times 10^{96}}{3.162 \times 10^{-26}} \approx 2.7 \times 10^{122} \sim 10^{123}$$

**(c) 物理意义**：

尽管早期宇宙中的光子与等离子体处于局域热平衡（贡献了约 $10^{90}\,k_B$ 的熵），但相比于引力自由度所能释放的熵上限 $S_{\max} \sim 10^{123}\,k_B$，两者在数值上竟相差超过 $32$ 个数量级！因为熵是微观态数的对数，对应的相空间体积占比仅为：

$$\frac{\lvert \Gamma_{\mathrm{init}} \rvert}{\lvert \Gamma_{\max} \rvert} = \exp\!\left(\frac{S_{\mathrm{CMB}} - S_{\max}}{k_B}\right) \sim \exp\!\left(-10^{123}\right)$$

这说明早期宇宙的引力场几乎完全没有被激发（空间极度均匀光滑），因此整个宇宙在包含引力的完整相空间中处于不可思议的极低熵初始态——这正是驱动宇宙百亿年间恒星形成、耗散演化乃至生命涌现的终极低熵源泉。

</details>

## 参考

- J. L. Lebowitz, *Statistical Mechanics: A Selective Review of Two Central Issues*, Rev. Mod. Phys. **71**, S346–S357 (1999)（Boltzmann 熵、典型性与不可逆性的权威现代综述）；另见其科普名篇 *Boltzmann's Entropy and Time's Arrow*, Physics Today **46**(9), 32–38 (1993)
- R. Penrose, *The Road to Reality*, Ch. 27（引力熵、Weyl 曲率假说与 $10^{123}$ 估算的经典讨论）
- D. Z. Albert, *Time and Chance*, Harvard University Press (2000), Ch. 3–4（时间对称 U 形悖论与“过去假设”的系统分析）
- R. P. Feynman, *The Character of Physical Law*, Ch. 5（*The Distinction of Past and Future*，对热力学时间之箭与宇宙低熵起点的直觉剖析）
- R. K. Pathria & P. D. Beale, *Statistical Mechanics*, 4th ed., §2.1–2.2（Liouville 定理与系综演化）
- 本仓库衔接：[第 3 章：第二定律与熵](03-second-law-entropy.md)、[第 7 章：微正则系综](07-microcanonical-ensemble.md)、[第 13 章：光子气体与黑体辐射](13-photon-gas-blackbody.md)、[广义相对论书第 13 章：黑洞热力学初步](../../general-relativity/docs/13-black-hole-thermodynamics.md)
