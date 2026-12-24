# 2+2 分解与双零叶层：零锥几何、双零 Einstein 方程与角点荷

> 路线图位置：第 4 部分（选学专题）· 第 14 章
> 前置知识：[第 6 章（Schwarzschild 与 Kruskal）](06-schwarzschild.md)、[第 7 章（因果结构与因果菱形）](07-causal-structure.md)、[第 8 章（零超曲面几何与 Raychaudhuri 方程）](08-null-hypersurface-geometry.md)、第 9 章（特征初值问题）、[第 10 章（带边界的作用量）](10-boundary-terms-action.md)、第 11 章（ADM 3+1 分解）、[第 12 章（协变相空间与守恒荷）](12-covariant-phase-space.md)。
> 学习目标：理解 3+1 分解在零边界与引力辐射问题上的结构性局限；掌握 2+2 双零线元、零法矢归一化与局域 boost 规范；熟练构造二维横截面的诱导度规 $\gamma_{AB}$、两组零外曲率 $\chi_{AB},\bar\chi_{AB}$ 及法丛联络（twist 1-形式）$\omega_A$；看懂 2+2 版本 Gauss–Codazzi–Ricci 方程与双零 Einstein 方程的层次结构（ODE 约束 + 双曲演化）；会用双零语言分析 Kruskal 几何、MOTS 与捕获视界，并打通因果菱形角点荷与零锥量子引力的接口。

---

**单位约定**：度规号差 $\eta=\mathrm{diag}(-,+,+,+)$，$c=1$，显式保留 $G_N$。曲率约定沿用本书第 3、8、12 章：$2\nabla_{[\mu}\nabla_{\nu]}V^\rho = R^\rho{}_{\sigma\mu\nu}V^\sigma$，$R_{\mu\nu}=R^\rho{}_{\mu\rho\nu}$。零法矢默认取对称归一 $l\cdot n=-1$；为与 2+2 文献（d'Inverno–Smallwood、Hayward、Christodoulou）一致，本章用 $\gamma_{AB}$ 表示二维横截面 $S_{u,v}$ 的诱导度规（即第 8 章的 $q_{ab}$），用 $D_A$ 表示 $\gamma_{AB}$ 的 Levi-Civita 协变导数。

## 1. 一句话总结

**3+1 ADM 分解把时空切成一族类空三维超曲面，适合处理全局 Cauchy 问题，却在零边界上因诱导度规退化而失灵，且必须求解强耦合的非线性椭圆约束；2+2 双零叶层则把四维时空切成两族横截相交的零超曲面 $u=\mathrm{const}$ 与 $v=\mathrm{const}$，将全部物理几何压缩到交线二维类空球面 $S_{u,v}$ 的诱导度规 $\gamma_{AB}$、两组零外曲率 $(\chi_{AB},\bar\chi_{AB})$ 与法丛联络 $\omega_A$ 上——于是零锥上的引力约束退化为沿光线逐条可积的常微分输运方程，引力波的两个偏振直接显露为 $\gamma_{AB}$ 的共形自由度，而因果菱形角点上的面积 boost 荷与角动量荷也随之水落石出。**

## 2. 为什么需要 2+2 分解：3+1 的痛点与双零叶层图像

在 ADM 3+1 分解（第 11 章）中，时空被一族类空超曲面 $\Sigma_t$ 叶层化，单位类时法矢 $u^\mu$（$u^2=-1$）把四维张量拆为 $3+1$。这套语言非常成功，但在三类核心物理问题里显得格外别扭：

1. **零边界与事件视界**：类空超曲面逼近零超曲面时，诱导度规行列式 $\sqrt{\lvert h\rvert}\to 0$，法矢模方趋于零，lapse/shift 奇异，GHY 边界项直接坍缩（[第 10 章](10-boundary-terms-action.md) §4）。
2. **引力辐射与渐近无穷远**：引力波沿零测地线传播，其两个偏振是横截于传播方向的二维无迹模式；在 3+1 切片里，这两个真自由度与三维空间微分同胚及共形因子缠绕在一起，必须依赖繁琐的横无迹（TT）投影或无穷远处的 Bondi–Sachs 重组才能剥离。
3. **椭圆约束的求解代价**：ADM 的哈密顿约束与动量约束是三维 $\Sigma_t$ 上的**耦合非线性椭圆型偏微分方程**，给定自由数据后必须全局求解边值问题，难以构造局域有限区域的约化相空间。

**2+2 双零叶层的核心想法**：干脆顺着光锥切分时空。引入两个标量光学函数（optical functions）$u(x)$ 与 $v(x)$，使其等值面 $\Sigma_u=\{u=\mathrm{const}\}$ 与 $\bar\Sigma_v=\{v=\mathrm{const}\}$ 均为零超曲面：

$$g^{\mu\nu}\partial_\mu u\,\partial_\nu u = 0, \qquad g^{\mu\nu}\partial_\mu v\,\partial_\nu v = 0 .$$

两族零超曲面横截相交，交集构成一个双参数族的二维类空曲面（通常是拓扑球面 $S^2$）：

$$S_{u,v} \equiv \Sigma_u \cap \bar\Sigma_v .$$

在时空的每一点，切空间被正交分解为两个二维子空间的直和：

$$\boxed{\;T_p M = T_p S_{u,v} \oplus N_p(S_{u,v})\;}$$

其中 $T_p S_{u,v}$ 是类空二维切平面（号差 $(+,+)$），携带横截面度规 $\gamma_{AB}$；$N_p(S_{u,v})$ 是与 $S_{u,v}$ 正交的洛伦兹二维法平面（号差 $(-,+)$），恰好由两族零超曲面的零法矢 $(l^\mu, n^\mu)$ 张成。因果菱形 $D=I^+(p)\cap I^-(q)$（[第 7 章](07-causal-structure.md)）的两张零边界与交角 $S$，本身就是 2+2 双零叶层最天然的有限区域舞台。

## 3. 双零线元、零法矢标架与 boost 规范

### 3.1 对称双 shift 形式与单侧 shift 规范

在 $(u,v,x^A)$（$A,B\in\{2,3\}$）坐标下，最一般的 2+2 双零线元可写为**对称双 shift 形式**（Hayward 1993）：

$$\mathrm{d}s^2 = -2e^{-2f}\mathrm{d}u\,\mathrm{d}v + \gamma_{AB}\left(\mathrm{d}x^A + b^A\mathrm{d}u + \bar b^A\mathrm{d}v\right)\left(\mathrm{d}x^B + b^B\mathrm{d}u + \bar b^B\mathrm{d}v\right) .$$

其中 $e^{-f}$（文献中也常记作 $\Omega=e^{-f}$）是双零 lapse 因子，$\gamma_{AB}$ 是 $S_{u,v}$ 上的诱导度规，$b^A,\bar b^A$ 是两组二维 shift 矢量。定义适配余标架 $e^u=\mathrm{d}u$、$e^v=\mathrm{d}v$、$e^A=\mathrm{d}x^A + b^A\mathrm{d}u + \bar b^A\mathrm{d}v$，其对偶标架矢量为

$$E_u = \partial_u - b^A\partial_A, \qquad E_v = \partial_v - \bar b^A\partial_A, \qquad E_A = \partial_A .$$

立刻读出逆度规张量：

$$g^{-1} = -e^{2f}\left(E_u\otimes E_v + E_v\otimes E_u\right) + \gamma^{AB}\partial_A\otimes\partial_B .$$

由此直接验证 $g^{uu}=g^{vv}=0$ 且 $g^{uv}=-e^{2f}$（与 $b^A,\bar b^A$ 无关，详证见自检 1），确保无论 shift 取何值，两族超曲面 $u=\mathrm{const}$ 与 $v=\mathrm{const}$ 恒为零超曲面。

利用 $S_{u,v}$ 上的二维坐标变换 $x^A\to \tilde x^A(u,v,x^B)$，我们总可以把坐标 $x^A$ 沿 $\Sigma_u$ 的零生成元 $E_v$ 拖曳（求解 $E_v(\tilde x^A)=0$），从而令 $\bar b^A = 0$。这便得到 Christodoulou 与特征初值文献中最常用的**标准单 shift 形式**：

$$\boxed{\;\mathrm{d}s^2 = -2e^{-2f}\mathrm{d}u\,\mathrm{d}v + \gamma_{AB}\left(\mathrm{d}x^A + b^A\mathrm{d}u\right)\left(\mathrm{d}x^B + b^B\mathrm{d}u\right)\;}$$

此时 $E_v = \partial_v$、$E_u = \partial_u - b^A\partial_A$。**能否同时消去 $b^A$ 与 $\bar b^A$？** 一般不能：由 Frobenius 定理，二维法平面分布 $\mathrm{span}\{E_u,E_v\}$ 可积当且仅当对易子 $[E_u,E_v]$ 仍落在该分布内；而在单 shift 规范下 $[E_v,E_u]=-(\partial_v b^A)\partial_A$ 切于 $S_{u,v}$。只有当 $\partial_v b^A=0$（即下文法丛联络 $\omega_A=0$，如球对称时空）时，法平面才可积，才能同时消去两个 shift。

### 3.2 零法矢的三种归一化与局域 $SO(1,1)$ boost 规范

取 $u,v$ 沿未来方向递增（如 Minkowski 中 $u=(t-r)/\sqrt{2}$、$v=(t+r)/\sqrt{2}$），则未来指向的零法余矢正比于 $-\partial_\mu u$ 与 $-\partial_\mu v$。文献中常见三种归一化，必须厘清它们之间的因子差异：

1. **坐标适配法矢（Hayward 演化矢量）**：取 $L^\mu = E_v^\mu$、$\bar L^\mu = E_u^\mu$，降指标恰好得
   $$L_\mu = -e^{-2f}\partial_\mu u, \qquad \bar L_\mu = -e^{-2f}\partial_\mu v, \qquad L\cdot\bar L = -e^{-2f} .$$
   它们直接沿坐标 $(v,u)$ 推进，但内积为 $-e^{-2f}$ 而非 $-1$。
2. **对称归一标架（本章主线，$u\leftrightarrow v$ 显式对偶）**：
   $$\boxed{\;l_\mu = -e^{-f}\partial_\mu u, \qquad n_\mu = -e^{-f}\partial_\mu v, \qquad l\cdot n = -1\;}$$
   升指标得 $l^\mu = e^f E_v^\mu = e^f(\partial_v - \bar b^A\partial_A)^\mu$、$n^\mu = e^f E_u^\mu = e^f(\partial_u - b^A\partial_A)^\mu$，验证 $g^{\mu\nu}l_\mu n_\nu = e^{-2f}g^{uv}=-1$。
3. **单侧仿射归一**：若取 $l'_\mu = -\partial_\mu u$（正合 1-形式自动仿射，即 $l'^\nu\nabla_\nu l'^\mu=0$），则与之配对满足 $l'\cdot n'=-1$ 的是 $n'_\mu = -e^{-2f}\partial_\mu v$（此时 $l'^\mu = e^{2f}E_v^\mu$、$n'^\mu = E_u^\mu$）。

这后两种归一不过相差一次保持 $S_{u,v}$ 与 $l\cdot n=-1$ 不变的**法丛局域 $SO(1,1)$ boost 变换**：

$$l^\mu \to e^\lambda l^\mu, \qquad n^\mu \to e^{-\lambda} n^\mu, \qquad \lambda=\lambda(u,v,x^A) .$$

取 $\lambda=f$ 即从对称归一回到单侧仿射归一。在对称归一标架下，利用 $\nabla_\mu l_\nu = -(\partial_\mu f)l_\nu - e^{-f}\nabla_\mu\nabla_\nu u$ 及其反对称部分 $\nabla_{[\mu}l_{\nu]} = -(\partial_{[\mu}f)l_{\nu]}$，与 $l^\mu$ 缩并立得两组生成元的**非仿射度**（inaffinity）：

$$\boxed{\;l^\mu\nabla_\mu l^\nu = \kappa\,l^\nu,\quad \kappa = -l^\mu\partial_\mu f = -e^f E_v(f);\qquad n^\mu\nabla_\mu n^\nu = \bar\kappa\,n^\nu,\quad \bar\kappa = -n^\mu\partial_\mu f = -e^f E_u(f)\;}$$

## 4. 余维-2 几何量：诱导度规、零外曲率与法丛联络

### 4.1 诱导度规与两组零外曲率

在 $(l^\mu, n^\mu)$ 标架下，$S_{u,v}$ 的横向投影度规（即[第 8 章](08-null-hypersurface-geometry.md) §4 的 $q_{ab}$）为

$$\gamma_{\mu\nu} = g_{\mu\nu} + l_\mu n_\nu + n_\mu l_\nu, \qquad \gamma_{\mu\nu}l^\nu = \gamma_{\mu\nu}n^\nu = 0, \qquad \gamma^\mu{}_\mu = 2 .$$

将 $l_\nu$ 与 $n_\nu$ 的四维协变导数投影到 $TS_{u,v}$，定义**两组零外曲率**（第二基本形式）：

$$\boxed{\;\chi_{AB} \equiv e_A^\mu e_B^\nu \nabla_\mu l_\nu = \frac12\left(\mathcal{L}_l\gamma\right)_{AB}, \qquad \bar\chi_{AB} \equiv e_A^\mu e_B^\nu \nabla_\mu n_\nu = \frac12\left(\mathcal{L}_n\gamma\right)_{AB}\;}$$

因为 $\nabla_{[\mu}l_{\nu]}=-(\partial_{[\mu}f)l_{\nu]}$ 在投影到 $S_{u,v}$ 时恒为零，两组零外曲率自动对称（$\chi_{[AB]}=\bar\chi_{[AB]}=0$），即两族零生成元均为超曲面正交、无切向涡度。将它们按迹与无迹部分分解为**膨胀**（expansion）与**剪切**（shear）：

$$\chi_{AB} = \frac12\theta\,\gamma_{AB} + \sigma_{AB}, \qquad \bar\chi_{AB} = \frac12\bar\theta\,\gamma_{AB} + \bar\sigma_{AB} ,$$

其中 $\theta=\gamma^{AB}\chi_{AB}=\frac{1}{\sqrt\gamma}\mathcal{L}_l\sqrt\gamma$、$\bar\theta=\gamma^{AB}\bar\chi_{AB}=\frac{1}{\sqrt\gamma}\mathcal{L}_n\sqrt\gamma$，而 $\gamma^{AB}\sigma_{AB}=\gamma^{AB}\bar\sigma_{AB}=0$。在单 shift 规范（$\bar b^A=0$）下它们有极简的坐标表达：

$$\chi_{AB} = \frac12 e^f\partial_v\gamma_{AB}, \qquad \bar\chi_{AB} = \frac12 e^f\left(\partial_u\gamma_{AB} - D_A b_B - D_B b_A\right) .$$

从余维-2 子流形嵌入的角度，$S_{u,v}$ 的外曲率张量（形状张量）$K^\mu_{AB}\equiv(\nabla_A e_B^\mu)^\perp$ 满足 $l_\mu K^\mu_{AB}=-\chi_{AB}$、$n_\mu K^\mu_{AB}=-\bar\chi_{AB}$，故

$$K^\mu_{AB} = \bar\chi_{AB}l^\mu + \chi_{AB}n^\mu, \qquad H^\mu \equiv \gamma^{AB}K^\mu_{AB} = \bar\theta\,l^\mu + \theta\,n^\mu .$$

这里 $H^\mu$ 是 $S_{u,v}$ 的**平均曲率矢量**，其模方为

$$\boxed{\;H^\mu H_\mu = -2\theta\bar\theta\;}$$

这个标量在局域 boost 下完全不变，是下文判别陷俘面与 MOTS 的几何不变量。

### 4.2 法丛联络（twist 1-形式）与不可积性

除诱导度规与两组零外曲率外，余维-2 几何还独有一个在余维-1（3+1）超曲面里不存在的新几何量——**法丛联络**（又称 twist 1-形式或挠率 1-形式）：

$$\boxed{\;\omega_A \equiv -n_\mu\nabla_A l^\mu = +l_\mu\nabla_A n^\mu\;}$$

第二个等号直接由 $\nabla_A(l\cdot n)=0$ 得出。它在 $l\leftrightarrow n$ 交换下反号（$\omega_A\to-\omega_A$），并兼具三重核心身份：

1. **$SO(1,1)$ 规范联络**：在局域 boost 变换 $l\to e^\lambda l, n\to e^{-\lambda} n$ 下，
   $$\omega_A \to -(e^{-\lambda}n_\mu)\nabla_A(e^\lambda l^\mu) = \omega_A + D_A\lambda .$$
   因此 $\omega_A$ 正是法丛 $N(S_{u,v})$ 上的阿贝尔 boost 规范势，其外微分 $F_{AB}=D_A\omega_B-D_B\omega_A$ 是 boost 不变的法丛曲率。
2. **法平面不可积性的精确量度**：将 $\nabla_{[\nu}l_{\mu]}=-(\partial_{[\nu}f)l_{\mu]}$ 与 $n^\nu e_A^\mu$ 缩并，得 $e_A^\mu n^\nu\nabla_\nu l_\mu = -\omega_A - D_A f$；同理 $e_A^\mu l^\nu\nabla_\nu n_\mu = +\omega_A - D_A f$（二者分别对应 Christodoulou 记号中的 $\underline{\eta}_A$ 与 $\eta_A$）。两式相减，立即消去 $D_A f$：
   $$\boxed{\;g\left(e_A, [l,n]\right) = e_A^\mu\left(l^\nu\nabla_\nu n_\mu - n^\nu\nabla_\nu l_\mu\right) = 2\omega_A\;}$$
   在单 shift 规范（$\bar b^A=0$）与对称归一标架下，直接算得 $[l,n]^B = -e^{2f}\partial_v b^B$，于是
   $$\omega_A = -\frac12 e^{2f}\gamma_{AB}\partial_v b^B .$$
   可见 **$\omega_A = 0$ 等价于法平面分布 $\mathrm{span}\{l,n\}$ 可积**（Frobenius 条件）。
3. **准局域角动量密度**：正如 §6.3 与自检 5 将证明的，在角点 $S_{u,v}$ 上对切矢 $\xi^A$ 积分 $\frac{1}{8\pi G_N}\oint_S\xi^A\omega_A\,\mathrm{d}A$，恰好给出该区域的 Komar/Wald 角动量荷。

综合以上各分量，我们得到四维联络在 2+2 标架下的完整展开（可直接检验其反对称部分与迹 $\nabla_\mu l^\mu=\theta+\kappa$）：

$$\nabla_\mu l_\nu = \chi_{\mu\nu} + \omega_\mu l_\nu + l_\mu\left(\omega_\nu + D_\nu f\right) - \kappa\,n_\mu l_\nu + \bar\kappa\,l_\mu l_\nu ,$$

$$\nabla_\mu n_\nu = \bar\chi_{\mu\nu} - \omega_\mu n_\nu + n_\mu\left(-\omega_\nu + D_\nu f\right) - \bar\kappa\,l_\mu n_\nu + \kappa\,n_\mu n_\nu .$$

同时易得 $[l,n]^\mu = 2\omega^\mu + \bar\kappa\,l^\mu - \kappa\,n^\mu$，这是推导全部 2+2 曲率恒等式的总钥匙。

## 5. 2+2 Gauss–Codazzi–Ricci 与双零 Einstein 方程的层次结构

### 5.1 2+2 Gauss 方程

将四维 Riemann 张量全投影到 $S_{u,v}$ 上，利用 $D_A e_B^\mu = \nabla_A e_B^\mu - K^\mu_{AB}$ 与 $K_{\mu AD}K^\mu_{BC} = -(\bar\chi_{AD}\chi_{BC}+\chi_{AD}\bar\chi_{BC})$，由 $2\nabla_{[A}\nabla_{B]}V_D$ 即得 **2+2 Gauss 方程**：

$$\gamma_A{}^\alpha\gamma_B{}^\beta\gamma_C{}^\gamma\gamma_D{}^\delta R_{\alpha\beta\gamma\delta} = {}^{(2)}\!R_{ABCD} + \chi_{AC}\bar\chi_{BD} + \bar\chi_{AC}\chi_{BD} - \chi_{AD}\bar\chi_{BC} - \bar\chi_{AD}\chi_{BC} .$$

取双重迹 $\gamma^{AC}\gamma^{BD}$，并用 $\chi_{AB}\bar\chi^{AB}=\frac12\theta\bar\theta+\sigma_{AB}\bar\sigma^{AB}$，得到二维内禀曲率标量 ${}^{(2)}\!R$ 与四维曲率之间的关键恒等式：

$$\boxed{\;\gamma^{AC}\gamma^{BD}R_{ABCD} = {}^{(2)}\!R + \theta\bar\theta - 2\sigma_{AB}\bar\sigma^{AB}\;}$$

另一方面，展开投影度规 $\gamma^{\mu\nu}=g^{\mu\nu}+l^\mu n^\nu+n^\mu l^\nu$，有纯代数关系

$$\gamma^{AC}\gamma^{BD}R_{ABCD} = 2G_{\mu\nu}l^\mu n^\nu + 2R_{\mu\nu}l^\mu n^\nu - 2R_{\alpha\beta\gamma\delta}l^\alpha n^\beta l^\gamma n^\delta, \qquad \gamma^{AB}R_{AB} = 2G_{\mu\nu}l^\mu n^\nu .$$

这一组合将高维曲率优雅地与 Einstein 张量 $G_{\mu\nu}=8\pi G_N T_{\mu\nu}$ 挂钩。

### 5.2 双零 Einstein 方程的完整分解（10 = 2 + 1 + 1 + 4 + 2）

利用上节 $\nabla_\mu l_\nu,\nabla_\mu n_\nu$ 的展开式代入 Ricci 恒等式 $(\nabla_\mu\nabla_\nu-\nabla_\nu\nabla_\mu)V^\mu=R_{\sigma\nu}V^\sigma$，四维 Einstein 方程的 10 个独立分量自然分为五组层次分明的方程（其中 $\widehat{T}_{AB}\equiv T_{AB}-\frac12\gamma_{AB}(\gamma^{CD}T_{CD})$ 表示二维无迹部分）：

**（1）两组 Raychaudhuri（聚焦/约束）方程**（$R_{\mu\nu}l^\mu l^\nu$ 与 $R_{\mu\nu}n^\mu n^\nu$，2 分量）：

$$\boxed{\;\mathcal{L}_l\theta = \kappa\,\theta - \frac12\theta^2 - \sigma_{AB}\sigma^{AB} - 8\pi G_N T_{\mu\nu}l^\mu l^\nu\;}$$

$$\boxed{\;\mathcal{L}_n\bar\theta = \bar\kappa\,\bar\theta - \frac12\bar\theta^2 - \bar\sigma_{AB}\bar\sigma^{AB} - 8\pi G_N T_{\mu\nu}n^\mu n^\nu\;}$$

与[第 8 章](08-null-hypersurface-geometry.md) §5 一致（多了非仿射项 $\kappa\theta,\bar\kappa\bar\theta$）。引入面积振幅 $\varrho\equiv\gamma^{1/4}$ 与共形度规 $\bar\gamma_{AB}\equiv\varrho^{-2}\gamma_{AB}$（$\det\bar\gamma=1$），在仿射规范（$\kappa=0$）下真空 Raychaudhuri 方程立刻化为线性二阶 ODE $\ddot\varrho+\frac18\varrho(\partial_v\bar\gamma)^2=0$。

**（2）交叉聚焦方程**（来自 Gauss 方程与 $G_{\mu\nu}l^\mu n^\nu = \frac12\gamma^{AB}R_{AB}$，1 独立分量，沿 $l$ 与沿 $n$ 互为对偶）：

$$\boxed{\;\mathcal{L}_l\bar\theta + \kappa\,\bar\theta + \theta\bar\theta = -\frac12\,{}^{(2)}\!R + D_A\omega^A - D^2 f + (\omega_A - D_A f)(\omega^A - D^A f) + 8\pi G_N T_{\mu\nu}l^\mu n^\nu\;}$$

$$\mathcal{L}_n\theta + \bar\kappa\,\theta + \theta\bar\theta = -\frac12\,{}^{(2)}\!R - D_A\omega^A - D^2 f + (\omega_A + D_A f)(\omega^A + D^A f) + 8\pi G_N T_{\mu\nu}l^\mu n^\nu .$$

注意剪切交叉项 $\sigma_{AB}\bar\sigma^{AB}$ 在消去法丛曲率 $R(l,n,l,n)$ 时精确抵消！两式之差由 $[l,n]$ 作用于 $\sqrt\gamma$ 恒等给出，故只含 1 个独立 Einstein 分量。

**（3）法丛曲率 / $f$-演化方程**（$R_{\mu\nu}l^\mu n^\nu$，1 分量）：由 $R_{\alpha\beta\gamma\delta}l^\alpha n^\beta l^\gamma n^\delta = -(\mathcal{L}_l\bar\kappa+\mathcal{L}_n\kappa+2\kappa\bar\kappa)-3\omega_A\omega^A+(D_A f)(D^A f)$ 与 Gauss 方程联立得

$$\mathcal{L}_l\bar\kappa + \mathcal{L}_n\kappa + 2\kappa\bar\kappa = \frac12\,{}^{(2)}\!R + \frac12\theta\bar\theta - \sigma_{AB}\bar\sigma^{AB} - 3\omega_A\omega^A + (D_A f)(D^A f) - 8\pi G_N\left(T_{\mu\nu}l^\mu n^\nu + \frac12\gamma^{AB}T_{AB}\right) .$$

因为 $\mathcal{L}_l\bar\kappa+\mathcal{L}_n\kappa+2\kappa\bar\kappa = -2e^{2f}E_u E_v f$（无 shift 时），它正是双零 lapse 因子 $f$ 的 $1+1$ 维双曲波动方程；右端的 $\frac12\,{}^{(2)}\!R+\frac12\theta\bar\theta-\sigma_{AB}\bar\sigma^{AB}$ 正对应 Newman–Penrose Weyl 标量 $\mathrm{Re}\,\Psi_2$（潮汐库仑部分）。

**（4）Twist 输运（Codazzi / Damour–Navier–Stokes）方程**（$R_{\mu\nu}l^\mu e_A^\nu$ 与 $R_{\mu\nu}n^\mu e_A^\nu$，2+2 = 4 分量）：

$$\boxed{\;\left(\mathcal{L}_l\omega\right)_A + \theta\,\omega_A = -D^B\sigma_{AB} + \frac12 D_A\theta + \chi_A{}^B D_B f + D_A\kappa - \kappa D_A f + 8\pi G_N T_{\mu\nu}l^\mu e_A^\nu\;}$$

$$\left(\mathcal{L}_n\omega\right)_A + \bar\theta\,\omega_A = D^B\bar\sigma_{AB} - \frac12 D_A\bar\theta - \bar\chi_A{}^B D_B f - D_A\bar\kappa + \bar\kappa D_A f - 8\pi G_N T_{\mu\nu}n^\mu e_A^\nu .$$

这两组方程控制法丛联络 $\omega_A$（因而控制 shift $b^A$）沿零生成元的演化。在黑洞事件视界上，第一式呈现为黏性二维流体的 Navier–Stokes 方程（膜范式中的 Damour–Navier–Stokes 方程）。

**（5）剪切演化（双曲引力波）方程**（无迹部分 $\widehat{R}_{AB}=8\pi G_N\widehat{T}_{AB}$，2 分量，沿 $n$ 与沿 $l$ 互为对偶）：

$$\boxed{\;\left(\mathcal{L}_n\sigma_{AB}\right)_{\rm TF} + \bar\kappa\,\sigma_{AB} - \frac12\bar\theta\,\sigma_{AB} + \frac12\theta\,\bar\sigma_{AB} = -\left(D_{(A}\omega_{B)} + D_A D_B f - \omega_A\omega_B - D_A f D_B f\right)_{\rm TF} + 4\pi G_N\widehat{T}_{AB}\;}$$

对偶式只需作 $l\leftrightarrow n$（$\sigma\leftrightarrow\bar\sigma,\;\theta\leftrightarrow\bar\theta,\;\kappa\leftrightarrow\bar\kappa,\;\omega_A\to-\omega_A$）。因为 $\sigma_{AB}\sim\partial_v\gamma_{AB}^{\rm TF}$，左端主部就是 $\partial_u\partial_v\gamma_{AB}^{\rm TF}$——这正是**两个引力波偏振沿光锥传播的双曲波动方程**。

### 5.3 特征初值问题的层次求解结构

把上述 10 个方程放到由两张相交零超曲面 $\Sigma_{u_0}\cup\bar\Sigma_{v_0}$ 构成的特征初值面上（交线为角点 $S_{u_0,v_0}$），2+2 分解的威力一览无余：

1. **自由初始数据**：在 $\Sigma_{u_0}$ 上自由给定二维共形度规 $\bar\gamma_{AB}(u_0,v,x^C)$（2 个引力波自由度），在 $\bar\Sigma_{v_0}$ 上自由给定 $\bar\gamma_{AB}(u,v_0,x^C)$，并在角点 $S_{u_0,v_0}$ 给定 $(\gamma_{AB}, f, \omega_A, \theta, \bar\theta)$ 的初值（以及规范选择 $f|_{\Sigma_{u_0}}, f|_{\bar\Sigma_{v_0}}$）。
2. **沿零超曲面解约束——纯常微分方程层次**：在 $\Sigma_{u_0}$ 上固定 $u_0$，沿每条零生成元（$v$ 方向）**按顺序逐条积分 ODE**：
   - 第 1 层：由 Raychaudhuri 方程解出面积因子 $\varrho$ 与膨胀 $\theta$（已知 $\bar\gamma_{AB}\implies\sigma_{AB}$）；
   - 第 2 层：由 twist 输运方程沿 $v$ 积分出 $\omega_A$（从而积分 $\partial_v b^A$ 解出 shift $b^A$）；
   - 第 3 层：由交叉聚焦方程沿 $v$ 积分出横向膨胀 $\bar\theta$；
   - 第 4 层：由对偶剪切演化方程沿 $v$ 积分出 $\bar\sigma_{AB}$。
   在 $\bar\Sigma_{v_0}$ 上沿 $u$ 方向完全对偶地执行同一套 ODE 层次。**全程不需要解任何椭圆型偏微分方程！**
3. **向时空内部演化**：从 $\Sigma_{u_0}\cup\bar\Sigma_{v_0}$ 进入依赖域 $u\gt u_0, v\gt v_0$，利用 $f$-演化方程与剪切演化方程（均为一阶/二阶双曲系统）即可推进求解，由 Bianchi 恒等式保证约束沿演化自动保持（Rendall 1990 局域存在唯一性定理）。

## 6. 三个核心几何应用

### 6.1 Kruskal 坐标系下的 Schwarzschild：最简球对称双零叶层

回顾[第 6 章](06-schwarzschild.md)的 Kruskal–Szekeres 线元（球对称、无 shift、无剪切、无 twist）：

$$\mathrm{d}s^2 = -\frac{32(G_NM)^3}{r}e^{-r/(2G_NM)}\mathrm{d}U\,\mathrm{d}V + r^2\left(\mathrm{d}\vartheta^2 + \sin^2\vartheta\,\mathrm{d}\varphi^2\right), \qquad UV = \left(1 - \frac{r}{2G_NM}\right)e^{r/(2G_NM)} .$$

直接对照标准 2+2 线元读出全部几何量：$e^{-2f} = \frac{16(G_NM)^3}{r}e^{-r/(2G_NM)}$，$b^A=\bar b^A=0$，$\gamma_{AB}=r^2\Omega_{AB}$，$\sigma_{AB}=\bar\sigma_{AB}=0$，$\omega_A=0$。对 $UV$ 关系微分得 $\mathrm{d}(UV) = -\frac{r}{4(G_NM)^2}e^{r/(2G_NM)}\mathrm{d}r$，由此立得两族零法矢 $l=e^f\partial_V, n=e^f\partial_U$ 对应的膨胀：

$$\boxed{\;\theta = -\frac{2\sqrt{G_NM}}{r^{3/2}}e^{-r/(4G_NM)}\,U, \qquad \bar\theta = -\frac{2\sqrt{G_NM}}{r^{3/2}}e^{-r/(4G_NM)}\,V\;}$$

二者乘积完全与 Kruskal 坐标的 boost 选择无关，直接还原 Schwarzschild 度规因子 $F(r)=1-2G_NM/r$：

$$\theta\bar\theta = -\frac{2}{r^2}\left(1 - \frac{2G_NM}{r}\right) .$$

由此瞬间看清四个 Kruskal 区域的几何本质：
- **区域 I（外部，$U\lt 0, V\gt 0$）**：$\theta\gt 0,\;\bar\theta\lt 0$，球面正常（$H^2=-2\theta\bar\theta\gt 0$）；
- **未来事件视界 $\mathcal{H}^+$（$U=0, V\gt 0$）**：$\theta=0,\;\bar\theta\lt 0$，每一截面都是边缘外陷俘面（MOTS）；
- **区域 II（黑洞内部，$U\gt 0, V\gt 0$）**：$\theta\lt 0,\;\bar\theta\lt 0$，每一球面都是陷俘面（$H^2\lt 0$）；
- **分岔球面（$U=0, V=0$）**：$\theta=\bar\theta=0$，是 $T=0$ 切片中的极小曲面。

进一步，在任意二维球面 $S_{u,v}$ 上定义 **Hawking 准局域质量**（球对称时即 Misner–Sharp 质量）：

$$\boxed{\;m_{\rm H}(S) \equiv \frac{1}{2G_N}\sqrt{\frac{A}{4\pi}}\left(1 + \frac{1}{8\pi}\oint_S\theta\bar\theta\,\mathrm{d}A\right) = \frac{1}{2G_N}\sqrt{\frac{A}{4\pi}}\left(1 - \frac{1}{16\pi}\oint_S H^\mu H_\mu\,\mathrm{d}A\right)\;}$$

代入上式立刻得 $m_{\rm H}(S_{U,V}) \equiv M$（在整个 Kruskal 流形上处处等于黑洞质量 $M$）；而在平直空间圆球面上 $\theta\bar\theta=-2/r^2$，故 $m_{\rm H}=0$；在任意 MOTS（$\theta=0$）上 $m_{\rm H}=\sqrt{A/(16\pi G_N^2)}$，恰好给出不可约质量。

### 6.2 陷俘面、MOTS 与捕获视界的精确刻画

借助 boost 不变量 $\theta\bar\theta$ 与双零方程，可以对黑洞局域边界给出不依赖渐近无穷远的严格刻画（Hayward 1994）：

- **正常面**：$\theta\gt 0, \bar\theta\lt 0$（$H^\mu$ 类空）；
- **陷俘面**：$\theta\lt 0, \bar\theta\lt 0$（$H^\mu$ 未来类时）；
- **边缘外陷俘面（MOTS）**：$\theta=0,\;\bar\theta\lt 0$（$H^\mu=\bar\theta l^\mu$ 零矢量，$H^2=0$）。

设一族 MOTS 扫出一个三维超曲面 $\mathcal{T}$（**外捕获视界**，满足稳定性条件 $\mathcal{L}_n\theta\lt 0$，即沿内行零方向迈入一步便进入陷俘区 $\theta\lt 0$）。两条深刻定理可直接从双零方程两行读出：

1. **捕获视界的因果性与面积递增律**：设切于 $\mathcal{T}$ 且正交于 $S$ 的演化矢量为 $V^\mu = a\,l^\mu + b\,n^\mu$（取 $a\gt 0$ 指向未来外侧）。沿 $\mathcal{T}$ 保持 $\theta=0$ 要求 $V(\theta)=a\mathcal{L}_l\theta + b\mathcal{L}_n\theta = 0$，即
   $$\frac{b}{a} = -\frac{\mathcal{L}_l\theta}{\mathcal{L}_n\theta} .$$
   在 MOTS 上 $\theta=0$，Raychaudhuri 方程化为 $\mathcal{L}_l\theta = -\sigma_{AB}\sigma^{AB} - 8\pi G_N T_{\mu\nu}l^\mu l^\nu \le 0$（零能量条件 NEC）。结合外捕获条件 $\mathcal{L}_n\theta\lt 0$，立得 $b\le 0$，于是
   $$V^\mu V_\mu = -2ab \ge 0, \qquad \mathcal{L}_V\sqrt{\gamma} = (a\theta + b\bar\theta)\sqrt{\gamma} = b\bar\theta\sqrt{\gamma} \ge 0 .$$
   物理结论：**每当有物质或引力波剪切穿过视界（$\sigma^2+8\pi G_N T(l,l)\gt 0$）时，捕获视界必为类空超曲面，且截面积严格单调递增；仅在无通量的孤立平衡态才退化为零超曲面（孤立视界 / 事件视界）**。
2. **Hawking 视界拓扑定理**：在闭合 MOTS（$\theta=0$）上积分第二条交叉聚焦方程（全散度项 $-D_A\omega^A-D^2 f$ 积分为零），由 Gauss–Bonnet 定理 $\oint_S {}^{(2)}\!R\,\mathrm{d}A = 8\pi(1-g)$（$g$ 为亏格）得
   $$4\pi(1-g) = \oint_S\left(-\mathcal{L}_n\theta + \lvert\omega + Df\rvert^2 + 8\pi G_N T_{\mu\nu}l^\mu n^\nu\right)\mathrm{d}A .$$
   若满足主能量条件（$T_{\mu\nu}l^\mu n^\nu\ge 0$）与严格外捕获条件（$\mathcal{L}_n\theta\lt 0$），右端严格大于零，故必有 $1-g\gt 0\implies g=0$，即 **4 维时空中的动力学黑洞截面拓扑必为二维球面 $S^2$**（仅当三项同时为零的临界情形才允许环面 $T^2$）。

### 6.3 因果菱形角点荷与零锥量子引力接口

回到[第 7 章](07-causal-structure.md)的因果菱形 $D=I^+(p)\cap I^-(q)$ 与[第 10 章](10-boundary-terms-action.md)、[第 12 章](12-covariant-phase-space.md)构建的"带边界引力 → 协变相空间 → 边缘模"链条，2+2 双零叶层恰为整条链提供了最精确的经典几何字典：

1. **零边界与角点作用量**：菱形的边界由两张相交零锥 $H_p\subset\{u=\mathrm{const}\}$ 与 $H_q\subset\{v=\mathrm{const}\}$ 在二维角点 $S=H_p\cap H_q$ 汇合而成。正如[第 10 章](10-boundary-terms-action.md) §4–5 所见，零片上的边界作用量 $\frac{1}{8\pi G_N}\int\sqrt{\gamma}\,\theta\,\mathrm{d}v\,\mathrm{d}^2x$ 是全导数，积分后只剩两端截面面积差；而在两张零片交汇的角点 $S$ 处，必须补充 Hayward/LMPS 角点项
   $$S_{\rm corner} = \frac{1}{8\pi G_N}\oint_S\sqrt{\gamma}\,\eta_{\rm corner}\,\mathrm{d}^2x,$$
   其中 $\eta_{\rm corner} = \ln\lvert L\cdot\bar L\rvert = -2f$（在标架描述中即两零片法标架之间的相对 boost 快度 $\lambda$）。变分 $S_{\rm corner}$ 立刻给出角点正则共轭对：**面积元 $\sqrt{\gamma}$ 与角点 boost 快度共轭**。
2. **角点 boost 荷与 twist 角动量荷**：在[第 12 章](12-covariant-phase-space.md)的协变相空间框架下，保持角点 $S$ 不变的边界微分同胚（边缘模）分解为两部分：
   - **法平面局域 boost**（$l\to e^\lambda l, n\to e^{-\lambda} n$）：单位 boost 的 Noether 荷正是面积荷
     $$\boxed{\;K = \frac{\mathcal{A}(S)}{8\pi G_N}\;}$$
     它既是引力时钟读数的共轭生成元，也是解析延拓半转给出 Gibbs 权重 $e^{-2\pi K}=e^{-\mathcal{A}/(4G_N\hbar)}$ 的起点；
   - **切于 $S$ 的二维微分同胚**（$\xi = \xi^A e_A$）：将第 12 章的 Noether 荷 2-形式 $(Q_\xi)_{ab}=-\frac{1}{16\pi G_N}\epsilon_{abcd}\nabla^c\xi^d$ 拉回到角点 $S$（详证见自检 5），$D_A f$ 项精确抵消，留下
     $$\boxed{\;J_\xi = \frac{1}{8\pi G_N}\oint_S \xi^A\omega_A\,\mathrm{d}A\;}$$
     这说明 2+2 几何里的法丛联络 $\omega_A$ 正是角点上切向边缘模（表面旋转与超转动）的正则动量密度！
3. **与[零锥代数量子引力论文摘要](../../paper-reading/docs/01-null-cone-quantum-gravity.md)的闭环呼应**：该论文的核心出发点（§3–4 第 1–3 步）之所以必须选择因果菱形而非类空 Cauchy 面，根本原因正是本节展示的 2+2 结构——自由辐射数据干净地落在两张零锥的共形度规 $\bar\gamma_{AB}$ 中，约束退化为沿生成元的 Raychaudhuri 与 twist ODE 可以直接解掉，从而把全部体相空间精确压到零边界辐射模与角点边缘模 $(K, J_\xi)$ 上，无需微扰背景也不必求解 ADM 椭圆约束。

## 小结

| 对比维度 | 3+1 ADM 分解（第 11 章） | 2+2 双零叶层（本章） |
|---|---|---|
| 叶层对象 | 一族类空三维超曲面 $\Sigma_t$ | 两族相交零超曲面 $\Sigma_u,\bar\Sigma_v$，交线为二维类空 $S_{u,v}$ |
| 度规变量 | $(N, N^i, h_{ij})$ | $(f, b^A, \bar b^A, \gamma_{AB})$，单 shift 规范可令 $\bar b^A=0$ |
| 外曲率与联络 | 单一三维外曲率 $K_{ij}$ | 两组零外曲率 $\chi_{AB},\bar\chi_{AB}$ + 法丛 boost 联络 $\omega_A$ |
| 约束方程类型 | 耦合非线性**椭圆型 PDE**（$\mathcal{H},\mathcal{H}_i$） | 沿零生成元的**分层 ODE**（Raychaudhuri + twist + 交叉聚焦） |
| 引力波真自由度 | 隐藏于 $h_{ij}$ 的横无迹部分 | 直接显露为 $\gamma_{AB}$ 的共形类 $\bar\gamma_{AB}$（2 偏振） |
| 典型应用舞台 | 全局 Cauchy 问题、数值相对论 | 特征初值、引力辐射、黑洞捕获视界、因果菱形与角点荷 |

**通向其他章节与专题的接口**：本章把[第 6 章（Schwarzschild）](06-schwarzschild.md)、[第 7 章（因果结构）](07-causal-structure.md)、[第 8 章（零超曲面几何）](08-null-hypersurface-geometry.md)、[第 10 章（边界与角点作用量）](10-boundary-terms-action.md)与[第 12 章（协变相空间与边缘模）](12-covariant-phase-space.md)统一进一套显式对偶的余维-2 几何框架，也是深入阅读[从零锥出发的代数量子引力](../../paper-reading/docs/01-null-cone-quantum-gravity.md)及 Christodoulou 黑洞形成严格数学理论的直接桥梁。

## 自检问题

**1.** 对一般对称双 shift 线元 $\mathrm{d}s^2 = -2e^{-2f}\mathrm{d}u\,\mathrm{d}v + \gamma_{AB}(\mathrm{d}x^A + b^A\mathrm{d}u + \bar b^A\mathrm{d}v)(\mathrm{d}x^B + b^B\mathrm{d}u + \bar b^B\mathrm{d}v)$，写出逆度规 $g^{\mu\nu}$ 的全部矩阵元并验证 $g^{uu}=g^{vv}=0$；说明如何用二维坐标变换设 $\bar b^A=0$，并在此规范与对称归一标架下，直接用克氏符（或李括号）导出 $\omega_A = -\frac12 e^{2f}\gamma_{AB}\partial_v b^B$。

<details markdown="1">
<summary>点击显示答案</summary>

1. **求逆度规**：定义余标架 $e^u=\mathrm{d}u$、$e^v=\mathrm{d}v$、$e^A=\mathrm{d}x^A + b^A\mathrm{d}u + \bar b^A\mathrm{d}v$，线元即
   $$g = -e^{-2f}\left(e^u\otimes e^v + e^v\otimes e^u\right) + \gamma_{AB}e^A\otimes e^B .$$
   对偶矢量基为 $E_u = \partial_u - b^A\partial_A$、$E_v = \partial_v - \bar b^A\partial_A$、$E_A = \partial_A$（可直接验证 $e^a(E_b)=\delta^a_b$）。因此逆度规必为
   $$g^{-1} = -e^{2f}\left(E_u\otimes E_v + E_v\otimes E_u\right) + \gamma^{AB}\partial_A\otimes\partial_B .$$
   将 $g^{\mu\nu}=g^{-1}(\mathrm{d}x^\mu,\mathrm{d}x^\nu)$ 逐项读出（利用 $E_u(x^A)=-b^A, E_v(x^A)=-\bar b^A$）：
   $$g^{uu}=0, \qquad g^{vv}=0, \qquad g^{uv}=-e^{2f},$$

   $$g^{uA}=e^{2f}\bar b^A, \qquad g^{vA}=e^{2f}b^A, \qquad g^{AB}=\gamma^{AB}-e^{2f}\left(b^A\bar b^B + \bar b^A b^B\right) .$$
   可见 $g^{uu}=g^{vv}=0$ 对任意 $b^A,\bar b^A$ 恒成立，两族超曲面 $u=\mathrm{const}$ 与 $v=\mathrm{const}$ 恒为零超曲面。

2. **消去单侧 shift**：作保持 $u,v$ 不变的坐标变换 $\tilde x^A = \tilde x^A(u,v,x^B)$。若选 $\tilde x^A$ 满足线性一阶输运方程 $E_v(\tilde x^A) = (\partial_v - \bar b^B\partial_B)\tilde x^A = 0$（局部总有解，几何上即把初值面 $v=v_0$ 上的球面坐标沿 $E_v$ 的积分曲线拖曳到各 $v$），则在新坐标下 $E_v = \tilde\partial_v$，对应 $\tilde{\bar b}^A = 0$。但此时另一 shift $\tilde b^A = -E_u(\tilde x^A)$ 一般非零，且无法再用与 $v$ 无关的变换消去，除非 $\partial_v \tilde b^A=0$。

3. **推导 $\omega_A = -\frac12 e^{2f}\gamma_{AB}\partial_v b^B$**：在单 shift 规范（$\bar b^A=0$）与对称归一标架下，$l=e^f\partial_v$、$n=e^f(\partial_u - b^B\partial_B)$。
   - **方法一（李括号）**：先算
     $$[l,n] = [e^f\partial_v,\; e^f(\partial_u - b^B\partial_B)] = e^{2f}[\partial_v,\; \partial_u - b^B\partial_B] + e^f(\partial_v e^f)(\partial_u - b^B\partial_B) - e^f E_u(e^f)\partial_v .$$
     其中 $[\partial_v,\; \partial_u - b^B\partial_B] = -(\partial_v b^B)\partial_B$ 切于 $S_{u,v}$，其余两项平行于 $n$ 与 $l$（正交于 $S_{u,v}$）。代入正文恒等式 $\omega_A = \frac12 g(e_A,[l,n])$ 即得
     $$\omega_A = \frac12 \gamma_{AB}\left(-e^{2f}\partial_v b^B\right) = -\frac12 e^{2f}\gamma_{AB}\partial_v b^B .$$
   - **方法二（直接克氏符验算）**：$l^\mu=e^f\delta^\mu_v$，$n_\mu=-e^{-f}\delta_\mu^v$，故
     $$\omega_A = -n_\mu\nabla_A l^\mu = e^{-f}\left(\partial_A e^f + \Gamma^v_{Av}e^f\right) = \partial_A f + \Gamma^v_{Av} .$$
     利用 $g_{uv}=-e^{-2f}, g_{vv}=g_{Av}=0, g_{uA}=\gamma_{AB}b^B, g^{vu}=-e^{2f}, g^{vB}=e^{2f}b^B$ 计算
     $$\Gamma^v_{Av} = \frac12 g^{vu}\left(\partial_A g_{uv} + \partial_v g_{uA}\right) + \frac12 g^{vB}\partial_v g_{BA} = -\partial_A f - \frac12 e^{2f}(\partial_v\gamma_{AB})b^B - \frac12 e^{2f}\gamma_{AB}\partial_v b^B + \frac12 e^{2f}b^B\partial_v\gamma_{BA} .$$
     $\partial_v\gamma_{AB}$ 项精确抵消，留下 $\Gamma^v_{Av} = -\partial_A f - \frac12 e^{2f}\gamma_{AB}\partial_v b^B$，与 $\partial_A f$ 相加同样得 $\omega_A = -\frac12 e^{2f}\gamma_{AB}\partial_v b^B$。

</details>

**2.** 在保持 $S_{u,v}$ 与 $l\cdot n=-1$ 不变的局域 boost 变换 $l'^\mu = e^\lambda l^\mu,\; n'^\mu = e^{-\lambda} n^\mu$（$\lambda=\lambda(u,v,x^A)$）下，推导 $\theta,\bar\theta,\kappa,\bar\kappa,\omega_A$ 以及 $\eta_A\equiv e_A^\mu l^\nu\nabla_\nu n_\mu$ 的变换律，并验证交叉聚焦方程左侧 $\mathcal{L}_l\bar\theta + \kappa\bar\theta + \theta\bar\theta$ 是严格 boost 不变的。

<details markdown="1">
<summary>点击显示答案</summary>

1. **膨胀与剪切**：因为 $l'^\mu$ 与 $n'^\mu$ 仅在 $l,n$ 上乘标量因子，且 $\gamma_{AB}l^\mu=0$，故
   $$\chi'_{AB} = e_A^\mu e_B^\nu\nabla_\mu(e^\lambda l_\nu) = e^\lambda e_A^\mu e_B^\nu\nabla_\mu l_\nu + e_A(\lambda)(e_B^\nu l_\nu) = e^\lambda\chi_{AB} .$$
   同理 $\bar\chi'_{AB} = e^{-\lambda}\bar\chi_{AB}$。取迹与无迹部分立刻得
   $$\theta' = e^\lambda\theta, \qquad \bar\theta' = e^{-\lambda}\bar\theta, \qquad \sigma'_{AB} = e^\lambda\sigma_{AB}, \qquad \bar\sigma'_{AB} = e^{-\lambda}\bar\sigma_{AB} .$$
   因此 $\theta\bar\theta$、$\sigma_{AB}\bar\sigma^{AB}$ 均 boost 不变。

2. **非仿射度 $\kappa,\bar\kappa$**：
   $$l'^\mu\nabla_\mu l'^\nu = e^\lambda l^\mu\nabla_\mu\left(e^\lambda l^\nu\right) = e^{2\lambda}\left(l(\lambda)+\kappa\right)l^\nu = e^\lambda\left(\kappa + l(\lambda)\right)l'^\nu,$$
   故 $\kappa' = e^\lambda(\kappa + l(\lambda))$。同理将 $\lambda\to-\lambda, l\to n$ 得 $\bar\kappa' = e^{-\lambda}(\bar\kappa - n(\lambda))$。

3. **法丛联络 $\omega_A$ 与 $\eta_A$**：
   $$\omega'_A = -n'_\mu\nabla_A l'^\mu = -e^{-\lambda}n_\mu\left(e^\lambda(\partial_A\lambda)l^\mu + e^\lambda\nabla_A l^\mu\right) = \omega_A + D_A\lambda,$$
   因为 $-n_\mu l^\mu = +1$。再算 $\eta'_A = e_A^\mu l'^\nu\nabla_\nu n'_\mu$：
   $$\eta'_A = e_A^\mu(e^\lambda l^\nu)\nabla_\nu(e^{-\lambda}n_\mu) = e_A^\mu l^\nu\nabla_\nu n_\mu - l(\lambda)(e_A^\mu n_\mu) = \eta_A .$$
   由于 $e_A^\mu n_\mu=0$，$\eta_A$（在对称规范中等于 $\omega_A - D_A f$）**严格 boost 不变**！同理 $\underline{\eta}_A = e_A^\mu n^\nu\nabla_\nu l_\mu$ 也严格 boost 不变。

4. **验证交叉聚焦方程左侧的 boost 不变性**：
   $$\mathcal{L}_{l'}\bar\theta' + \kappa'\bar\theta' + \theta'\bar\theta' = e^\lambda l\left(e^{-\lambda}\bar\theta\right) + e^\lambda\left(\kappa + l(\lambda)\right)\left(e^{-\lambda}\bar\theta\right) + \theta\bar\theta$$

   $$= \left(\mathcal{L}_l\bar\theta - l(\lambda)\bar\theta\right) + \left(\kappa\bar\theta + l(\lambda)\bar\theta\right) + \theta\bar\theta = \mathcal{L}_l\bar\theta + \kappa\bar\theta + \theta\bar\theta .$$
   $l(\lambda)\bar\theta$ 精确抵消！这同时解释了为什么交叉聚焦方程右侧完全由 boost 不变量 ${}^{(2)}\!R$、$\eta_A$ 与 $T_{\mu\nu}l^\mu n^\nu$ 组成。

</details>

**3.** 对 Schwarzschild 时空的 Kruskal 双零线元（§6.1），显式计算非仿射度 $\kappa,\bar\kappa$，把 $(\theta,\bar\theta,\kappa,\bar\kappa)$ 分别代入真空 Raychaudhuri 方程、交叉聚焦方程与 $f$-演化方程，验证三者全部成立，并计算 Hawking 准局域质量 $m_{\rm H}(S_{U,V})$。

<details markdown="1">
<summary>点击显示答案</summary>

记 $r_s \equiv 2G_NM$，Kruskal 线元为 $\mathrm{d}s^2 = -2e^{-2f}\mathrm{d}U\,\mathrm{d}V + r^2\mathrm{d}\Omega^2$，其中
$$e^{-2f} = \frac{2r_s^3}{r}e^{-r/r_s}, \qquad UV = \left(1-\frac{r}{r_s}\right)e^{r/r_s} .$$
先求 $r$ 对 $U,V$ 的偏导：$\mathrm{d}(UV) = -\frac{r}{r_s^2}e^{r/r_s}\mathrm{d}r$，故
$$\partial_V r = -\frac{r_s^2}{r}e^{-r/r_s}\,U, \qquad \partial_U r = -\frac{r_s^2}{r}e^{-r/r_s}\,V .$$
而 $e^f = \frac{\sqrt{r}}{\sqrt{2}\,r_s^{3/2}}e^{r/(2r_s)}$，因此 $\theta = \frac{2}{r}e^f\partial_V r = -\frac{\sqrt{2 r_s}}{r^{3/2}}e^{-r/(2r_s)}U$，$\bar\theta = -\frac{\sqrt{2 r_s}}{r^{3/2}}e^{-r/(2r_s)}V$（即 §6.1 公式）。

1. **计算 $\kappa$ 与 $\bar\kappa$**：取对数得 $-2f = \ln(2r_s^3) - \ln r - \frac{r}{r_s}$，微分得 $\frac{\mathrm{d}f}{\mathrm{d}r} = \frac{1}{2r} + \frac{1}{2r_s} = \frac{r+r_s}{2r r_s}$。于是
   $$\kappa = -e^f\partial_V f = -e^f\frac{\mathrm{d}f}{\mathrm{d}r}\partial_V r = \frac{r+r_s}{2\sqrt{2 r_s}\,r^{3/2}}e^{-r/(2r_s)}\,U = -\frac{r+r_s}{4r_s}\,\theta .$$
   同理 $\bar\kappa = -\frac{r+r_s}{4r_s}\,\bar\theta$。

2. **验证真空 Raychaudhuri 方程**（$\sigma_{AB}=0, T_{\mu\nu}=0$）：需证 $\mathcal{L}_l\theta = \kappa\theta - \frac12\theta^2$。固定 $U$ 对 $V$ 求导（$l=e^f\partial_V$）：
   $$\mathcal{L}_l\theta = e^f\partial_V\left(-\frac{\sqrt{2r_s}}{r^{3/2}}e^{-r/(2r_s)}U\right) = \theta\cdot e^f\left(-\frac{3}{2r}-\frac{1}{2r_s}\right)\partial_V r .$$
   利用 $e^f\partial_V r = \frac{r}{2}\theta$ 代入：
   $$\mathcal{L}_l\theta = \theta\cdot\frac{r}{2}\theta\left(-\frac{3}{2r}-\frac{1}{2r_s}\right) = \left(-\frac{3}{4} - \frac{r}{4r_s}\right)\theta^2 .$$
   另一方面，
   $$\kappa\theta - \frac12\theta^2 = \left(-\frac{r+r_s}{4r_s} - \frac12\right)\theta^2 = \left(-\frac{r}{4r_s}-\frac34\right)\theta^2 .$$
   两端完全相等！由 $U\leftrightarrow V$ 对称性，$\mathcal{L}_n\bar\theta = \bar\kappa\bar\theta-\frac12\bar\theta^2$ 亦成立。

3. **验证交叉聚焦方程**（$\omega_A=0, D_A f=0, {}^{(2)}\!R=2/r^2$）：计算 $\mathcal{L}_l\bar\theta$ 时注意 $\bar\theta$ 显含 $V$ 与 $r(U,V)$：
   $$\mathcal{L}_l\bar\theta = e^f\left[-\frac{\sqrt{2r_s}}{r^{3/2}}e^{-r/(2r_s)} + \left(-\frac{3}{2r}-\frac{1}{2r_s}\right)\bar\theta\,\partial_V r\right] = -\frac{1}{r r_s} + \left(-\frac{3}{4}-\frac{r}{4r_s}\right)\theta\bar\theta .$$
   再加上 $\kappa\bar\theta + \theta\bar\theta = \left(-\frac{r+r_s}{4r_s} + 1\right)\theta\bar\theta = \left(\frac34 - \frac{r}{4r_s}\right)\theta\bar\theta$：
   $$\mathcal{L}_l\bar\theta + \kappa\bar\theta + \theta\bar\theta = -\frac{1}{r r_s} - \frac{r}{2r_s}\theta\bar\theta = -\frac{1}{r r_s} - \frac{r}{2r_s}\left(-\frac{2}{r^2}\left(1-\frac{r_s}{r}\right)\right) = -\frac{1}{r r_s} + \frac{1}{r r_s} - \frac{1}{r^2} = -\frac{1}{r^2} = -\frac12\,{}^{(2)}\!R .$$
   精确成立！

4. **验证 $f$-演化方程并读出潮汐曲率**：右端在真空无剪切无 twist 时为
   $$\frac12\,{}^{(2)}\!R + \frac12\theta\bar\theta = \frac{1}{r^2} - \frac{1}{r^2}\left(1-\frac{r_s}{r}\right) = \frac{r_s}{r^3} = \frac{2G_NM}{r^3} .$$
   左端 $-2e^{2f}\partial_U\partial_V f$：先算 $\partial_V f = \frac{r+r_s}{2r r_s}\partial_V r = -\frac{r_s(r+r_s)}{2r^2}e^{-r/r_s}U$，对 $U$ 求偏导并整理：
   $$\partial_U\partial_V f = -\frac{r_s(r+r_s)}{2r^2}e^{-r/r_s} + U\frac{\mathrm{d}}{\mathrm{d}r}\left(-\frac{r_s(r+r_s)}{2r^2}e^{-r/r_s}\right)\partial_U r .$$
   注意 $\frac{\mathrm{d}}{\mathrm{d}r}\left(\frac{r+r_s}{r^2}e^{-r/r_s}\right) = -\frac{r^2+2r r_s+2r_s^2}{r^3 r_s}e^{-r/r_s}$ 且 $U\partial_U r = -\frac{r_s^2}{r}(UV e^{-r/r_s}) = -\frac{r_s(r_s-r)}{r}$，代回合并通分得
   $$\partial_U\partial_V f = -\frac{r_s e^{-r/r_s}}{2r^4}\left[r^2(r+r_s) + (r_s-r)(r^2+2r r_s+2r_s^2)\right] = -\frac{r_s e^{-r/r_s}}{2r^4}\left(2r_s^3\right) = -\frac{r_s^4}{r^4}e^{-r/r_s},$$
   再乘以 $-2e^{2f} = -\frac{r}{r_s^3}e^{r/r_s}$ 立得
   $$-2e^{2f}\partial_U\partial_V f = +\frac{r_s}{r^3} = \frac{2G_NM}{r^3} .$$
   两端完全相等，这正是 Schwarzschild 潮汐 Weyl 曲率（$-2\Psi_2 = 2G_NM/r^3$）。

5. **Hawking 质量**：$A=4\pi r^2\implies\sqrt{A/(4\pi)}=r$，而 $\frac{1}{8\pi}\oint\theta\bar\theta\,\mathrm{d}A = \frac{4\pi r^2}{8\pi}\left(-\frac{2}{r^2}(1-\frac{2G_NM}{r})\right) = -1 + \frac{2G_NM}{r}$，故
   $$m_{\rm H}(S_{U,V}) = \frac{r}{2G_N}\left(1 - 1 + \frac{2G_NM}{r}\right) = M .$$

</details>

**4.** 设三维超曲面 $\mathcal{T}$ 由一族闭二维 MOTS（$\theta=0,\;\bar\theta\lt 0$）叶层化构成，且满足外捕获稳定性条件 $\mathcal{L}_n\theta\lt 0$。假定物质场满足零能量条件（NEC：$T_{\mu\nu}l^\mu l^\nu\ge 0$）与主能量条件（DEC：$T_{\mu\nu}l^\mu n^\nu\ge 0$）。利用双零 Einstein 方程严格证明：（a）$\mathcal{T}$ 必为类空或零超曲面，且截面积沿外指演化方向单调不减；（b）每个 MOTS 截面的拓扑亏格必满足 $g=0$（球面），并指出允许 $g=1$（环面）所需的全部临界条件。

<details markdown="1">
<summary>点击显示答案</summary>

（a）**因果性与面积递增律**：在 $\mathcal{T}$ 上每一点，取正交于二维截面 $S$ 且切于 $\mathcal{T}$ 的非零演化矢量 $V^\mu = a\,l^\mu + b\,n^\mu$。不妨取定向使 $a\gt 0$（沿未来外行方向有正分量）。因为 $\mathcal{T}$ 上恒有 $\theta = 0$，故 $V$ 沿 $\mathcal{T}$ 的方向导数满足
$$V^\mu\partial_\mu\theta = a\,\mathcal{L}_l\theta + b\,\mathcal{L}_n\theta = 0 \;\Longrightarrow\; b = -a\,\frac{\mathcal{L}_l\theta}{\mathcal{L}_n\theta} .$$
在 $\theta=0$ 处代入沿 $l$ 的 Raychaudhuri 方程，并利用 NEC（$T_{\mu\nu}l^\mu l^\nu\ge 0$）与 $\sigma_{AB}\sigma^{AB}\ge 0$：
$$\mathcal{L}_l\theta = -\sigma_{AB}\sigma^{AB} - 8\pi G_N T_{\mu\nu}l^\mu l^\nu \le 0 .$$
又已知外捕获稳定性 $\mathcal{L}_n\theta\lt 0$ 且 $a\gt 0$，于是分子非正、分母严格为负，得
$$b = -a\,\frac{\mathcal{L}_l\theta}{\mathcal{L}_n\theta} \le 0 .$$
计算 $V^\mu$ 的模方（使用 $l^2=n^2=0, l\cdot n=-1$）：
$$V^\mu V_\mu = 2ab\,(l\cdot n) = -2ab \ge 0 .$$
因为 $S$ 本身是类空二维曲面，所以 $\mathcal{T}$ 的诱导度规号差必为 $(+,+,+)$（当 $b\lt 0$，即有引力波剪切或物质通量穿过时为**类空超曲面**）或 $(0,+,+)$（仅当 $\sigma_{AB}=0$ 且 $T_{\mu\nu}l^\mu l^\nu=0$ 使 $b=0$ 时为**零超曲面**），绝不可能是类时的。

再计算截面积 $A=\oint_S\sqrt{\gamma}\,\mathrm{d}^2x$ 沿 $V$ 的变化率：
$$\frac{\mathrm{d}A}{\mathrm{d}\tau} = \oint_S \mathcal{L}_V\sqrt{\gamma}\,\mathrm{d}^2x = \oint_S \left(a\theta + b\bar\theta\right)\sqrt{\gamma}\,\mathrm{d}^2x = \oint_S b\bar\theta\sqrt{\gamma}\,\mathrm{d}^2x .$$
由于 $b\le 0$ 且 $\bar\theta\lt 0$，被积函数 $b\bar\theta\ge 0$ 处处非负，故 $\frac{\mathrm{d}A}{\mathrm{d}\tau}\ge 0$；当 $\sigma^2+8\pi G_N T(l,l)\gt 0$ 时面积严格递增。

（b）**拓扑定理**：在 MOTS（$\theta=0$）上写出沿 $n$ 的交叉聚焦方程：
$$\mathcal{L}_n\theta = -\frac12\,{}^{(2)}\!R - D_A\omega^A - D^2 f + (\omega_A+D_A f)(\omega^A+D^A f) + 8\pi G_N T_{\mu\nu}l^\mu n^\nu .$$
对闭合无边界的二维曲面 $S$ 积分，由散度定理 $\oint_S(D_A\omega^A + D^2 f)\,\mathrm{d}A = 0$，并代入 Gauss–Bonnet 定理 $\oint_S {}^{(2)}\!R\,\mathrm{d}A = 4\pi\chi(S) = 8\pi(1-g)$：
$$4\pi(1-g) = \oint_S\left(-\mathcal{L}_n\theta + \gamma^{AB}(\omega_A+D_A f)(\omega_B+D_B f) + 8\pi G_N T_{\mu\nu}l^\mu n^\nu\right)\mathrm{d}A .$$
在严格外捕获条件（$-\mathcal{L}_n\theta\gt 0$）与 DEC（$T_{\mu\nu}l^\mu n^\nu\ge 0$）下，且 $\gamma_{AB}$ 正定保证 $\lvert\omega+Df\rvert^2\ge 0$，右端积分严格大于零。因而 $1-g\gt 0\implies g=0$，即 $S$ 的拓扑必为二维球面 $S^2$。

若将稳定性放宽到非严格条件 $\mathcal{L}_n\theta\le 0$，则 $g=1$（环面 $T^2$）仅在右端三项在 $S$ 上**处处同时为零**时才可能出现：
$$\mathcal{L}_n\theta = 0, \qquad \omega_A + D_A f = 0, \qquad T_{\mu\nu}l^\mu n^\nu = 0 .$$
此外若存在负宇宙学常数 $\Lambda\lt 0$（等价于向 $T_{\mu\nu}$ 引入违反 DEC 的有效负能压，在右端多出 $\Lambda\cdot A$ 负项），才可能出现环面或高亏格（$g\ge 2$）的拓扑黑洞。

</details>

**5.** 从[第 12 章](12-covariant-phase-space.md) §4 的引力 Noether 荷 2-形式 $(Q_\xi)_{\mu\nu} = -\frac{1}{16\pi G_N}\epsilon_{\mu\nu\rho\sigma}\nabla^\rho\xi^\sigma$ 出发，设 $\xi^\mu = \xi^A e_A^\mu$ 是切于角点 $S_{u,v}$ 的光滑矢量场。在双零标架下直接计算 $J_\xi \equiv \oint_{S_{u,v}} \boldsymbol{Q}_\xi$，证明 $D_A f$ 项精确抵消并得到 $J_\xi = \frac{1}{8\pi G_N}\oint_{S_{u,v}}\xi^A\omega_A\,\mathrm{d}A$；再验证当 $\xi^A$ 保持 $S_{u,v}$ 面积元不变（$D_A\xi^A=0$）时，$J_\xi$ 在法丛局域 boost 变换下严格不变。

<details markdown="1">
<summary>点击显示答案</summary>

1. **体体积形式在双零标架下的分解**：在角点 $S_{u,v}$ 的每一点选正交归一标架 $(e_{\hat 0}, e_{\hat 1}, e_{\hat 2}, e_{\hat 3})$，使 $e_{\hat 2}, e_{\hat 3}\in T S_{u,v}$ 构成二维正定向面积元 $\epsilon^{(2)}_{\hat 2\hat 3}=+1$，而零法矢为
   $$l = \frac{1}{\sqrt{2}}\left(e_{\hat 0} + e_{\hat 1}\right), \qquad n = \frac{1}{\sqrt{2}}\left(e_{\hat 0} - e_{\hat 1}\right),$$
   验证 $l^2=n^2=0$ 且 $l\cdot n = \frac12(-1-1)=-1$。取四维体积形式定向 $\epsilon_{\hat 0\hat 1\hat 2\hat 3}=+1$。因为 $(\hat 2,\hat 3,\hat 0,\hat 1)$ 是 $(\hat 0,\hat 1,\hat 2,\hat 3)$ 的偶置换，故 $\epsilon_{\hat 2\hat 3\hat 0\hat 1}=+1$。利用法双矢量恒等式
   $$e_{\hat 0}^\rho e_{\hat 1}^\sigma - e_{\hat 1}^\rho e_{\hat 0}^\sigma = n^\rho l^\sigma - l^\rho n^\sigma$$
   （验证：$n^\rho l^\sigma - l^\rho n^\sigma = \frac12[(e_{\hat 0}-e_{\hat 1})\otimes(e_{\hat 0}+e_{\hat 1}) - (e_{\hat 0}+e_{\hat 1})\otimes(e_{\hat 0}-e_{\hat 1})] = e_{\hat 0}\otimes e_{\hat 1} - e_{\hat 1}\otimes e_{\hat 0}$），注意指标升起时 $\nabla^{\hat 0}=-\nabla_{\hat 0}, \nabla^{\hat 1}=+\nabla_{\hat 1}$，可得四维体积形式拉回到 $S_{u,v}$ 时的精确缩并：
   $$\epsilon_{AB\rho\sigma}\nabla^\rho\xi^\sigma = \epsilon^{(2)}_{AB}\,\left(\epsilon_{\hat 0\hat 1\rho\sigma} g^{\rho\alpha} g^{\sigma\beta}\nabla_\alpha\xi_\beta\right) = \epsilon^{(2)}_{AB}\left(-\nabla_{\hat 0}\xi_{\hat 1} + \nabla_{\hat 1}\xi_{\hat 0}\right) .$$
   再把 $(e_{\hat 0}, e_{\hat 1})$ 换回 $(l,n)$：
   $$-\nabla_{\hat 0}\xi_{\hat 1} + \nabla_{\hat 1}\xi_{\hat 0} = -\left(e_{\hat 0}^\alpha e_{\hat 1}^\beta - e_{\hat 1}^\alpha e_{\hat 0}^\beta\right)\nabla_\alpha\xi_\beta = \left(l^\alpha n^\beta - n^\alpha l^\beta\right)\nabla_\alpha\xi_\beta .$$
   （检查符号：$l^\alpha n^\beta - n^\alpha l^\beta = -e_{\hat 0}^\alpha e_{\hat 1}^\beta + e_{\hat 1}^\alpha e_{\hat 0}^\beta$，完全吻合！）

2. **代入 $\xi^\mu = \xi^A e_A^\mu$ 并消去 $D_A f$**：由于 $\xi$ 正交于 $l$ 与 $n$（$n^\beta\xi_\beta = l^\beta\xi_\beta = 0$），将导数移到 $l,n$ 上：
   $$l^\alpha n^\beta\nabla_\alpha\xi_\beta - n^\alpha l^\beta\nabla_\alpha\xi_\beta = -\xi_\beta\left(l^\alpha\nabla_\alpha n^\beta\right) + \xi_\beta\left(n^\alpha\nabla_\alpha l^\beta\right) .$$
   代入正文 §4.2 导出的两式 $e_A^\beta l^\alpha\nabla_\alpha n_\beta = \omega_A - D_A f$ 与 $e_A^\beta n^\alpha\nabla_\alpha l_\beta = -\omega_A - D_A f$：
   $$-\xi^A(\omega_A - D_A f) + \xi^A(-\omega_A - D_A f) = -2\xi^A\omega_A .$$
   $D_A f$ 项精确抵消！

3. **读出角点荷并验证 boost 规范不变性**：将上式代入 $(Q_\xi)_{AB} = -\frac{1}{16\pi G_N}\epsilon_{AB\rho\sigma}\nabla^\rho\xi^\sigma$：
   $$(Q_\xi)_{AB} = -\frac{1}{16\pi G_N}\epsilon^{(2)}_{AB}\left(-2\xi^C\omega_C\right) = \frac{1}{8\pi G_N}\left(\xi^C\omega_C\right)\epsilon^{(2)}_{AB} .$$
   对闭曲面 $S_{u,v}$ 积分（回忆 $\frac12 (Q_\xi)_{AB}\mathrm{d}x^A\wedge\mathrm{d}x^B$ 对应面积元 $\mathrm{d}A = \frac12\epsilon^{(2)}_{AB}\mathrm{d}x^A\wedge\mathrm{d}x^B$），立即得
   $$J_\xi = \oint_{S_{u,v}}\boldsymbol{Q}_\xi = \frac{1}{8\pi G_N}\oint_{S_{u,v}}\xi^A\omega_A\,\mathrm{d}A .$$
   在法丛局域 boost 变换 $l\to e^\lambda l, n\to e^{-\lambda} n$ 下，$\omega_A\to\omega_A + D_A\lambda$，于是荷的变化为
   $$\Delta J_\xi = \frac{1}{8\pi G_N}\oint_{S_{u,v}}\xi^A D_A\lambda\,\mathrm{d}A = -\frac{1}{8\pi G_N}\oint_{S_{u,v}}\left(D_A\xi^A\right)\lambda\,\mathrm{d}A .$$
   当 $\xi^A$ 保面积（例如轴对称 Killing 矢量 $\partial_\varphi$ 或任意无散超转动矢量，$D_A\xi^A=0$）时，$\Delta J_\xi = 0$，荷严格 boost 规范不变。

</details>

## 参考

- R. A. d'Inverno & J. Smallwood, *Covariant 2+2 formulation of the initial-value problem in general relativity*, Phys. Rev. D **22** (1980) 1223–1232（2+2 分解的奠基文献）。
- S. A. Hayward, *Dual-null dynamics of the Einstein field*, Class. Quant. Grav. **10** (1993) 779–790；*General laws of black-hole dynamics*, Phys. Rev. D **49** (1994) 6467–6474（对称双零形式、捕获视界与面积/拓扑定律的标准母本）。
- D. Christodoulou, *The Formation of Black Holes in General Relativity*, EMS Monographs in Mathematics (2009), Ch. 1（单 shift 双零规范、特征初值结构方程与严格分析的标准参考）。
- E. Poisson, *A Relativist's Toolkit*, Ch. 2 & Ch. 4（零超曲面、Raychaudhuri 方程与角点项）；E. Gourgoulhon & J. L. Jaramillo, *A 3+1 perspective on null hypersurfaces and isolated horizons*, Phys. Rept. **423** (2006) 159（Damour–Navier–Stokes 方程与法丛联络的几何阐释）。
- 本仓库相关章节：[第 6 章 Schwarzschild 与 Kruskal](06-schwarzschild.md)、[第 7 章因果结构](07-causal-structure.md)、[第 8 章零超曲面几何](08-null-hypersurface-geometry.md)、[第 10 章带边界的作用量](10-boundary-terms-action.md)、[第 12 章协变相空间与守恒荷](12-covariant-phase-space.md)、[论文阅读第 1 篇：从零锥出发的代数量子引力](../../paper-reading/docs/01-null-cone-quantum-gravity.md)。
