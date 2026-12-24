# 特征初值问题：双零片、自由数据与局域存在性

> 路线图位置：第 2 部分（动力学与解）· 第 9 章
> 前置知识：[第 5 章](05-einstein-equations-eh-action.md)（Einstein 方程与 $10=6+4$ 计数）、[第 7 章](07-causal-structure.md)（因果结构、依赖域与因果菱形）、[第 8 章](08-null-hypersurface-geometry.md)（零超曲面几何、膨胀/剪切与 Raychaudhuri 方程）。
> 学习目标：能说清特征初值问题相比标准类空 Cauchy 初值问题的核心优势（椭圆约束退化为沿零生成元的 ODE）；会解平直时空标量波动方程在双零坐标下的 Goursat 问题；能在双零（double null）框架下将 10 个真空 Einstein 方程拆为超曲面约束、双曲演化与冗余传播三类，并证明 Bianchi 恒等式如何保约束；能列出双零片与角点 $S$ 上的全部自由初始数据；理解 Rendall 局域存在唯一性定理、焦散带来的局域限制、Luk 延拓以及“零锥无椭圆约束 ⇒ 因果菱形可局域缝合”对下游量子化的意义。

---

**单位约定**：$\eta_{\mu\nu} = \mathrm{diag}(-,+,+,+)$，$c = 1$，显式保留 $G_N$（本章主线讨论真空 Einstein 方程 $R_{\mu\nu} = 0$）。双零坐标记为 $(u, v, x^A)$，大写拉丁指标 $A, B \in \{2, 3\}$ 标记二维横向截面的坐标。曲率约定沿用第 8 章：$2\nabla_{[c}\nabla_{d]}v^a = R^a{}_{bcd}v^b$，$R_{bd} = R^a{}_{bad}$。

## 1. 一句话总结

**在标准类空 Cauchy 面上，广义相对论的初值必须满足耦合的非线性椭圆约束方程，自由数据难以显式分离且具有非局域关联；而把初始数据改放到两张相交于二维角点 $S$ 的零超曲面 $N_+ \cup N_-$ 上后，全部约束方程沿零生成元退化为可逐层积分的常微分方程（ODE）。只需在 $N_+$ 与 $N_-$ 上自由指定横向度规的共形类 $\bar q_{AB}$（恰好对应两个引力波偏振），再辅以角点 $S$ 上的有限几何数据，Raychaudhuri 与动量输运方程便自动解出整张零面上的其余度规分量，Rendall 定理进而保证角点未来小邻域内解的存在唯一性——正是“零锥上无椭圆约束”这一经典事实，使相邻因果菱形的自由数据得以在角点 $S$ 处局域缝合。**

## 2. 为什么需要特征初值问题

在[第 5 章](05-einstein-equations-eh-action.md)和[第 7 章](07-causal-structure.md)中，我们知道广义相对论的场方程是双曲型偏微分方程，但在类空 Cauchy 面 $\Sigma$ 上给定初值 $(h_{ij}, K_{ij})$ 时，初值并非自由的，必须满足 4 个约束方程（详述见第 11 章 ADM 形式）：

$${}^{(3)}R + K^2 - K_{ij}K^{ij} = 16\pi G_N\rho, \qquad D_j\!\left(K^{ij} - h^{ij}K\right) = 8\pi G_N J^i.$$

若用 York–Lichnerowicz 共形方法求解这些约束，比如设真空时间对称切片（$K_{ij} = 0$）上的度规为 $h_{ij} = \psi^4 \tilde h_{ij}$，Hamiltonian 约束就化为共形因子 $\psi$ 的椭圆型 PDE：

$$\tilde\nabla^2\psi - \frac{1}{8}{}^{(3)}\tilde R\,\psi = 0.$$

椭圆约束带来两个在物理和量子化中都极为棘手的后果：

1. **自由度难以显式分离**：物理上的两个引力波偏振埋在耦合的非线性椭圆系统里，无法直接把“自由辐射数据”与“受约束的库仑/势能部分”显式解耦。
2. **非局域的全局耦合**：椭圆方程的解通过 Green 函数依赖整个类空切片 $\Sigma$ 的全局构型。若把 $\Sigma$ 划为左、右两个子区域 $\Sigma_L \cup \Sigma_R$，你在 $\Sigma_L$ 内部局域拨动数据，会瞬间改变 $\Sigma_R$ 上满足约束的 $\psi$。因此无法独立构造相邻子区域的初值再直接粘合。

**特征初值问题（characteristic initial value problem）** 换了一种切片思路：不再把初值放在类空面上，而是放在两张相交的**零超曲面** $N_+ \cup N_-$ 上（二者交于一个二维类空曲面，即**角点** $S = N_+ \cap N_-$）。从第 7 章知道，因果菱形 $D$ 的边界天然由这样的双零片组成；从第 8 章知道，零超曲面的法矢切于自身，沿着零生成元的微分方程不再横向耦合。

| 对比维度 | 类空 Cauchy 初值问题 | 双零特征初值问题（$N_+ \cup N_-$） |
|---|---|---|
| 初始数据载体 | 单张类空超曲面 $\Sigma$ | 两张相交零超曲面 $N_+ \cup N_-$ + 角点 $S$ |
| 单张面上给的数据 | 场值 + 法向一阶导数（$h_{ij}, K_{ij}$） | 仅需自由场值本身（共形度规 $\bar q_{AB}$） |
| 约束方程的类型 | 耦合非线性**椭圆 PDE** | 沿零生成元的分层 **ODE**（无横向椭圆耦合） |
| 自由辐射数据 | 隐含于椭圆解中 | 显式分离为 $N_+$ 与 $N_-$ 上的 $\bar q_{AB}$（各 2 个分量） |
| 区域局域缝合 | 受椭圆约束阻碍 | 零片数据独立，仅在角点 $S$ 处局域匹配 |
| 典型几何障碍 | 切片选择与全局约束求解 | 零生成元聚焦形成**焦散**（caustics） |

## 3. 热身：平直时空标量波动方程的双零初值

在进入爱因斯坦方程之前，先用平直时空的无质量标量场 $\Box\phi = 0$ 建立特征初值问题（在数学文献中称 **Goursat 问题**）的精确直觉。

### 3.1 双零坐标下的波动方程

在 $(3+1)$ 维 Minkowski 时空中，引入双零坐标

$$u = \frac{t - x}{\sqrt{2}}, \qquad v = \frac{t + x}{\sqrt{2}},$$

横向坐标记为 $x^A = (y, z)$。线元与逆度规为

$$\mathrm{d}s^2 = -2\,\mathrm{d}u\,\mathrm{d}v + \delta_{AB}\,\mathrm{d}x^A\mathrm{d}x^B, \qquad g^{uv} = g^{vu} = -1, \quad g^{AB} = \delta^{AB},$$

其余逆度规分量为零。于是达朗贝尔算符 $\Box = g^{\mu\nu}\partial_\mu\partial_\nu$ 化为

$$\boxed{\;\Box\phi = -2\,\partial_u\partial_v\phi + \Delta_\perp\phi = 0, \qquad \Delta_\perp \equiv \partial_y^2 + \partial_z^2.\;}$$

选取两张相交于二维角点 $S = \{u = 0, v = 0\}$ 的未来零半平面：

$$N_+ = \{u = 0,\, v \ge 0\}, \qquad N_- = \{v = 0,\, u \ge 0\}.$$

它们的未来依赖域正是第一象限 $D^+(N_+ \cup N_-) = \{u \ge 0,\, v \ge 0\}$。

### 3.2 $(1+1)$ 维精确解：为什么不用给法向导数，又为什么需要两张零片

先关闭横向维度（$\Delta_\perp = 0$），方程简化为 $\partial_u\partial_v\phi = 0$，通解为左行波与右行波之叠加 $\phi(u,v) = f(u) + g(v)$。

若在 $N_+$ 上给定 $\phi(0, v) = \phi_+(v)$，在 $N_-$ 上给定 $\phi(u, 0) = \phi_-(u)$，并在角点 $S$ 处满足连续相容条件 $\phi_+(0) = \phi_-(0) \equiv \phi_S$，立刻得到**唯一解**：

$$\boxed{\;\phi(u, v) = \phi_-(u) + \phi_+(v) - \phi_S.\;}$$

这个最简单的公式揭示了特征初值问题的两条基本原则：

1. **无需给定法向导数**：在类空面 $t = 0$ 上必须同时给定 $\phi$ 和 $\partial_t\phi$；而在零片 $N_+$ 上只需给定 $\phi$ 本身，因为横向于 $N_+$ 的导数 $\partial_u\phi$ 已经沿着 $N_-$ 编码成了切向导数 $\partial_u\phi_-(u)$。
2. **单张零片不完备**：若只在 $N_+$ 上给 $\phi_+(v)$，函数 $f(u)$ 完全任意——沿 $N_+$ 平行传播的纯左行波永远不会触碰 $N_+$。因此必须使用两张相交的零超曲面 $N_+ \cup N_-$ 才能拦截所有方向的波。

### 3.3 $(3+1)$ 维的横向导数输运与能量唯一性

恢复横向维后，在 $N_+$ 上给定 $\phi_+(v, x^A)$、在 $N_-$ 上给定 $\phi_-(u, x^A)$（角点处连续匹配）。把波动方程限制在 $N_+$（$u = 0$）上：

$$\partial_v\!\left(\partial_u\phi\right)\Big|_{u=0} = \frac{1}{2}\,\Delta_\perp\phi_+(v, x^A).$$

由于 $\phi_+$ 在 $N_+$ 上已知，右边是已知函数。这是关于法向导数 $\partial_u\phi$ 沿零生成元 $\partial_v$ 的一阶 **ODE**！初值 $\partial_u\phi|_{S} = \partial_u\phi_-(0, x^A)$ 已由 $N_-$ 上的数据决定，直接积分得

$$\partial_u\phi(0, v, x^A) = \partial_u\phi_-(0, x^A) + \frac{1}{2}\int_0^v \Delta_\perp\phi_+(v', x^A)\,\mathrm{d}v'.$$

反复对波动方程求 $\partial_u$ 并在 $u=0$ 积分，可逐阶定出 $N_+$ 上任意高阶的法向导数 $\partial_u^k\phi|_{u=0}$。

**唯一性来自能流守恒**：标量场能动张量 $T_{\mu\nu} = \partial_\mu\phi\,\partial_\nu\phi - \frac{1}{2}g_{\mu\nu}(\partial\phi)^2$ 对未来类时 Killing 矢量 $T = \partial_t = \frac{1}{\sqrt{2}}(\partial_u + \partial_v)$ 给出守恒流 $J^\mu = -T^\mu{}_\nu T^\nu$（$\nabla_\mu J^\mu = 0$）。在 $N_+ \cup N_-$ 与未来截面 $\Sigma_t$ 围成的区域积分 $\nabla_\mu J^\mu = 0$，得到能量恒等式

$$\int_{\Sigma_t} \frac{1}{2}\left[(\partial_t\phi)^2 + \lvert\nabla\phi\rvert^2\right]\mathrm{d}^3x = \frac{1}{\sqrt{2}}\int_{N_+}\left[(\partial_v\phi)^2 + \frac{1}{2}\lvert\nabla_\perp\phi\rvert^2\right]\mathrm{d}v\,\mathrm{d}^2x + \frac{1}{\sqrt{2}}\int_{N_-}\left[(\partial_u\phi)^2 + \frac{1}{2}\lvert\nabla_\perp\phi\rvert^2\right]\mathrm{d}u\,\mathrm{d}^2x.$$

注意右侧积分中**完全不含法向导数** $\partial_u\phi|_{N_+}$ 或 $\partial_v\phi|_{N_-}$！因此只要初始数据 $\phi_+ = \phi_- = 0$，任意未来截面上的能量恒为零，从而 $\phi \equiv 0$。这保证了 Goursat 问题解的唯一性与稳定性。

## 4. 引力的双零（Double Null）坐标与几何分解

现在把上述框架搬到四维真空广义相对论 $R_{\mu\nu} = 0$（Sachs 1962，Bondi–van der Burg–Metzner 1962，Rendall 1990）。

### 4.1 双零规范下的度规

设两张零超曲面 $N_+ = \{u = 0, v \ge 0\}$ 与 $N_- = \{v = 0, u \ge 0\}$ 相交于二维类空角点 $S = N_+ \cap N_-$。在 $S$ 的未来邻域内构造两族相交的零超曲面 $u = \text{const}$ 与 $v = \text{const}$。它们都是零的意味着其法余矢满足

$$g^{uu} = g^{\mu\nu}(\partial_\mu u)(\partial_\nu u) = 0, \qquad g^{vv} = g^{\mu\nu}(\partial_\mu v)(\partial_\nu v) = 0.$$

进一步，把角点 $S$ 上的局部坐标 $x^A$ 先沿 $N_-$ 延拓，再沿每张 $u = \text{const}$ 零面的零生成元恒定拖曳（即令 $\partial_v x^A = 0$），这等价于坐标条件 $g^{uA} = 0$。此时 4 个坐标规范自由度全部固定，度规具有标准的 **Sachs 双零形式**：

$$\boxed{\;\mathrm{d}s^2 = -2\Omega^2\,\mathrm{d}u\,\mathrm{d}v + q_{AB}\left(\mathrm{d}x^A - b^A\,\mathrm{d}u\right)\left(\mathrm{d}x^B - b^B\,\mathrm{d}u\right).\;}$$

对应的逆度规按 $(u, v, A)$ 分块为（自检 2 给出完整验算）：

$$g^{\mu\nu} = \begin{pmatrix} 0 & -\Omega^{-2} & 0 \\ -\Omega^{-2} & 0 & -\Omega^{-2}b^B \\ 0 & -\Omega^{-2}b^A & q^{AB} \end{pmatrix}, \qquad \sqrt{-g} = \Omega^2\sqrt{q}.$$

一般四维度规的 10 个分量经过 4 个规范条件后，剩下 **6 个未知函数**：

- **零缩放因子** $\Omega(u, v, x^A) \gt 0$（1 个）；
- **横向平移矢量** $b^A(u, v, x^A)$（2 个），它度量 $v = \text{const}$ 零生成元相对于坐标线 $x^A = \text{const}$ 的漂移；
- **二维横向度规** $q_{AB}(u, v, x^A)$（3 个），按[第 8 章](08-null-hypersurface-geometry.md)拆出面积振幅 $\varrho$ 与共形度规 $\bar q_{AB}$：

$$q_{AB} = \varrho^2\,\bar q_{AB}, \qquad \det\bar q_{AB} = \det\gamma_{AB}, \qquad \mathrm{d}A = \sqrt{q}\,\mathrm{d}^2x = \varrho^2\sqrt{\gamma}\,\mathrm{d}^2x,$$

其中 $\gamma_{AB}(x)$ 是 $S$ 上固定的参考度规（例如单位球面度规）。由此，$\varrho$（1 个）携带局域面积，$\bar q_{AB}$（2 个独立分量）携带横向截面的形状——即引力的两个物理偏振。

### 4.2 双零标架、运动学量与扭转

两族零超曲面的对称归一化零生成元为

$$e_4 = \Omega^{-1}\partial_v, \qquad e_3 = \Omega^{-1}\left(\partial_u + b^A\partial_A\right),$$

满足 $g(e_4, e_4) = g(e_3, e_3) = 0$、$g(e_4, e_3) = -1$，且二者都正交于二维切面 $S_{u,v}$ 的基矢 $\partial_A$。对应第 8 章的零超曲面运动学量：

1. **两个零方向的外曲率（形变张量）**：
   $$\chi_{AB} \equiv g(\nabla_A e_4, \partial_B) = \frac{1}{2\Omega}\,\partial_v q_{AB} = \frac{1}{2}\Theta_+ q_{AB} + \sigma^+_{AB},$$

   $$\underline\chi_{AB} \equiv g(\nabla_A e_3, \partial_B) = \frac{1}{2\Omega}\left(\partial_u q_{AB} + D_A b_B + D_B b_A\right) = \frac{1}{2}\Theta_- q_{AB} + \sigma^-_{AB},$$
   其中 $D_A$ 是二维截面度规 $q_{AB}$ 的 Levi-Civita 联络，$\Theta_\pm$ 是两个方向的膨胀，$\sigma^\pm_{AB}$ 是无迹剪切。
2. **二维法丛联络（扭转 1-形式 / twist）**：
   $$\boxed{\;\zeta_A \equiv g(\nabla_A e_4, e_3) = -\frac{1}{2\Omega^2}\,q_{AB}\,\partial_v b^B.\;}$$
   它衡量 $[e_4, e_3]$ 落在二维切面 $S_{u,v}$ 上的分量，反映了两族零生成元无法同时被同一套横向坐标 $x^A$ 静止标记的不可积性（推导见自检 2）。
3. **初始面上的规范化**：在初始零片 $N_+ = \{u=0\}$ 上，可重参数化 $v$ 令 $\Omega|_{N_+} = 1$，由 $\Gamma^v_{vv} = 2\partial_v\ln\Omega$（自检 2）可知此时 $v$ 正是 $N_+$ 上的**仿射参数**（$\kappa_+ = 0$），且 $e_4|_{N_+} = \partial_v$。同理在 $N_- = \{v=0\}$ 上可令 $\Omega|_{N_-} = 1$、$b^A|_{N_-} = 0$，使 $u$ 成为 $N_-$ 上的仿射参数。注意在体时空 $u \gt 0, v \gt 0$ 内不能继续强令 $\Omega = 1$ 或 $b^A = 0$，它们必须由爱因斯坦方程演化决定。

## 5. 10 个 Einstein 方程的分类与 Bianchi 恒等式

在双零规范下，真空爱因斯坦方程 $R_{\mu\nu} = 0$ 的 10 个分量按微分结构自然分为三类：**超曲面约束方程**、**体时空演化方程**与**冗余（补充）方程**。

### 5.1 沿初始零片 $N_+$ 的分层约束 ODE

先限制在初始零片 $N_+$（$u = 0$，仿射规范 $\Omega|_{N_+} = 1$，此时 $\Theta_+ = 2\partial_v\ln\varrho$）。三个超曲面方程不含任何对 $u$ 的二阶导数，按顺序构成一个完全解耦的 **ODE 层级**：

**第一层：$R_{vv} = 0$（Raychaudhuri 方程，1 个）**

正如[第 8 章](08-null-hypersurface-geometry.md) §5 所推导，代入 $q_{AB} = \varrho^2\bar q_{AB}$ 与 $\sigma^+_{AB}\sigma_+^{AB} = \frac{1}{4}(\partial_v\bar q)^{AB}(\partial_v\bar q)_{AB}$ 后，真空 Raychaudhuri 方程化为面积振幅 $\varrho$ 的线性二阶 ODE：

$$\boxed{\;\frac{\partial^2\varrho}{\partial v^2} + \frac{\varrho}{8}\left(\partial_v\bar q\right)^{AB}\left(\partial_v\bar q\right)_{AB} = 0.\;}$$

只要在 $N_+$ 上自由给定共形度规 $\bar q_{AB}(0, v, x^C)$，并在角点 $S$ 给定初值 $\varrho|_S$ 与 $\partial_v\varrho|_S$（等价于 $\Theta_+|_S$），沿每条零生成元 $x^A = \text{const}$ 独立积分即得整个 $N_+$ 上的 $\varrho$，进而完整确定横向度规 $q_{AB}$、膨胀 $\Theta_+$ 与剪切 $\sigma^+_{AB}$。

**第二层：$R_{vA} = 0$（Damour–Navier–Stokes / 扭转输运方程，2 个）**

由 Ricci 恒等式 $(\nabla_\mu\nabla_A - \nabla_A\nabla_\mu)e_4^\mu = R_{vA}$ 展开（利用 $\Omega|_{N_+} = 1$ 与 $\Theta_+ = 2\partial_v\ln\varrho$），可得关于扭转 1-形式 $\zeta_A = -\frac{1}{2}q_{AB}\partial_v b^B$ 的一阶线性 ODE：

$$\boxed{\;\partial_v\zeta_A + \Theta_+\,\zeta_A = D_B\sigma^+{}^B{}_A - \frac{1}{2}D_A\Theta_+ \quad\Longleftrightarrow\quad \partial_v\!\left(\varrho^2\zeta_A\right) = \varrho^2\left(D_B\sigma^+{}^B{}_A - \frac{1}{2}D_A\Theta_+\right).\;}$$

右端完全由第一层已经求出的 $q_{AB}$ 决定！给定角点初值 $\zeta_A|_S$，沿 $v$ 一次定积分即得整个 $N_+$ 上的 $\zeta_A$；再由 $\partial_v b^A = -2q^{AB}\zeta_B$ 结合角点 $b^A|_S = 0$ 再积分一次，即得整个 $N_+$ 上的平移矢量 $b^A$。

**第三层：$q^{AB}R_{AB} = 0$（横向迹方程，1 个）**

利用二维截面 $S_{u,v}$ 的 Gauss 方程与法向曲率投影，横向迹方程在 $\Omega|_{N_+} = 1$ 下化为另一方向膨胀 $\Theta_-$ 的输运方程：

$$\boxed{\;\partial_v\Theta_- + \Theta_+\Theta_- = -\frac{1}{2}\,{}^{(2)}R - D_A\zeta^A + \zeta_A\zeta^A \quad\Longleftrightarrow\quad \partial_v\!\left(\varrho^2\Theta_-\right) = \varrho^2\left(-\frac{1}{2}\,{}^{(2)}R - D_A\zeta^A + \zeta_A\zeta^A\right),\;}$$

其中 ${}^{(2)}R$ 是二维度规 $q_{AB}$ 的内禀标量曲率。右端全部量已在前两层求出，给定角点初值 $\Theta_-|_S$ 后直接沿 $v$ 积分即得整个 $N_+$ 上的 $\Theta_-$（从而确定 $\partial_u\varrho|_{N_+}$）。

对称地，在另一张初始零片 $N_-$（$v = 0$，仿射规范 $\Omega|_{N_-} = 1, b^A|_{N_-} = 0$）上，给定自由共形数据 $\bar q_{AB}(u, 0, x^C)$ 后，方程 $R_{uu} = 0$、$R_{uA} = 0$ 与 $q^{AB}R_{AB} = 0$ 按完全相同的三层 ODE 结构逐层解出整张 $N_-$ 上的 $\varrho$、$\zeta_A$ 与 $\Theta_+$。

### 5.2 体时空演化方程与冗余方程的完整计数

进入体时空内部（$u \gt 0, v \gt 0$），10 个真空方程 $R_{\mu\nu} = 0$ 精确划分为 **6 个主方程**（对应 6 个未知度规分量 $\bar q_{AB}, \varrho, \Omega, b^A$）与 **4 个冗余/约束方程**：

| 类别 | 分量 | 个数 | 主部导数结构 | 角色 |
|---|---|---|---|---|
| **体时空演化（主方程）** | $\widehat{R}_{AB} \equiv R_{AB} - \frac{1}{2}q_{AB}(q^{CD}R_{CD}) = 0$ | 2 | $\partial_u\partial_v \bar q_{AB}$ | 两个引力波偏振的双曲演化 |
| **体时空演化（主方程）** | $q^{AB}R_{AB} = 0$ | 1 | $\partial_u\partial_v \varrho$ | 面积振幅演化（在 $N_\pm$ 上退化为第三层 ODE） |
| **体时空演化（主方程）** | $R_{uv} = 0$ | 1 | $\partial_u\partial_v \ln\Omega$ | 零缩放因子 $\Omega$ 的演化 |
| **零面输运（主方程）** | $R_{vA} = 0$ | 2 | $\partial_v^2 b^A$ | 决定平移矢量 $b^A$（亦为 $N_+$ 第二层 ODE） |
| **冗余约束（沿 $u$ 保持）** | $R_{vv} = 0$ | 1 | $\partial_v^2 \varrho$ | 在 $N_+$ 上解一次，由 Bianchi 恒等式向体时空保持 |
| **冗余约束（沿 $v$ 保持）** | $R_{uA} = 0,\; R_{uu} = 0$ | 3 | $\partial_u$ 方向约束 | 在 $N_-$ 上解一次，由 Bianchi 恒等式向体时空保持 |

### 5.3 Bianchi 恒等式如何保证冗余方程自动保持

假设 6 个主方程（即 $R_{AB} = 0$、$R_{uv} = 0$、$R_{vA} = 0$）在体时空 $u \gt 0, v \gt 0$ 内全部成立。利用双零逆度规 $g^{uu} = g^{vv} = g^{uA} = 0$，立即算出 Ricci 标量

$$R = g^{\mu\nu}R_{\mu\nu} = 2g^{uv}R_{uv} + 2g^{vA}R_{vA} + q^{AB}R_{AB} = 0.$$

于是 $G_{\mu\nu} = R_{\mu\nu}$！将其用逆度规升指标（注意 $g^{\mu v} = -\Omega^{-2}L_-^\mu$，其中 $L_- \equiv \partial_u + b^A\partial_A$ 为 $v = \text{const}$ 的零生成元），非零的逆变 Einstein 张量仅包含三块：

$$G^{\mu\nu}_{(vv)} = \Omega^{-4}R_{vv}\,L_-^\mu L_-^\nu, \qquad G^{vA} = -\Omega^{-2}q^{AB}R_{uB}, \qquad G^{vv} = \Omega^{-4}\!\left(R_{uu} + 2b^A R_{uA}\right).$$

将其代入 4 个收缩第二 Bianchi 恒等式 $\nabla_\mu G^{\mu\nu} = \frac{1}{\sqrt{-g}}\partial_\mu(\sqrt{-g}\,G^{\mu\nu}) + \Gamma^\nu_{\mu\rho}G^{\mu\rho} = 0$（详见自检 3 完整推导）：

1. 取 $\nu = u$：因为 $\Gamma^u_{v\rho} = 0$ 对所有 $\rho$ 恒成立，方程中完全不含 $G^{vv}$ 与 $G^{vA}$，得到关于 $G^{uu} = \Omega^{-4}R_{vv}$ 沿零生成元 $L_- = \partial_u + b^A\partial_A$ 的齐次线性一阶输运方程：
   $$\left(\partial_u + b^A\partial_A\right)G^{uu} + \mathcal{C}\,G^{uu} = 0,$$
   其中 $\mathcal{C}$ 为光滑几何系数。因 $L_-$ 的每条积分曲线都横穿初始零面 $N_+$（$u = 0$），且 $N_+$ 上满足 $R_{vv}|_{u=0} = 0$，齐次 ODE 唯一性立刻保证体时空内 **$R_{vv} \equiv 0$**（从而整个 $G^{\mu\nu}_{(vv)} \equiv 0$）。
2. 既得 $G^{uu} \equiv 0$，再取 $\nu = A$：因为 $\Gamma^A_{vv} = 0$，得到关于 $G^{vA}$ 沿 $v$ 的齐次线性一阶 ODE：
   $$\partial_v\!\left(\sqrt{-g}\,G^{vA}\right) + 2\sqrt{-g}\,\Gamma^A_{vB}\,G^{vB} = 0.$$
   因 $N_-$（$v = 0$）上满足 $R_{uA}|_{v=0} = 0$，故体时空内 **$R_{uA} \equiv 0$**。
3. 最后 $G^{uu} = G^{vA} = 0$，取 $\nu = v$ 得关于 $G^{vv} = \Omega^{-4}R_{uu}$ 沿 $v$ 的齐次线性一阶 ODE：
   $$\partial_v\!\left(\sqrt{-g}\,G^{vv}\right) + \sqrt{-g}\,\Gamma^v_{vv}\,G^{vv} = 0.$$
   因 $N_-$（$v = 0$）上满足 $R_{uu}|_{v=0} = 0$，故体时空内 **$R_{uu} \equiv 0$**。

**结论**：只要两张初始零片各自满足沿自身生成元的约束 ODE，体时空内的 6 个主方程加上 Bianchi 恒等式就自动保证全部 10 个真空 Einstein 方程成立。

## 6. 自由初始数据清单与物理自由度对账

整理 §5 的全部层级结构，指定一个真空时空（在双零规范 $\Omega|_{N_+ \cup N_-} = 1, b^A|_{N_-} = 0$ 下）所需的**全部自由初始数据**完全显式、彼此独立：

1. **体零片辐射数据**（定义在三维零超曲面上）：
   - 在 $N_+ = \{u = 0, v \ge 0\}$ 上：单位行列式（相对 $\gamma_{AB}$）的二维共形度规 $\bar q_{AB}(0, v, x^C)$（**2 个自由函数**）；
   - 在 $N_- = \{v = 0, u \ge 0\}$ 上：单位行列式的二维共形度规 $\bar q_{AB}(u, 0, x^C)$（**2 个自由函数**），在角点 $S$ 处连续匹配 $\bar q_{AB}|_{N_+ \cap S} = \bar q_{AB}|_{N_- \cap S}$。
   （等价地，也可以指定无迹剪切 $\sigma^+_{AB}$ 与 $\sigma^-_{AB}$，它们正是共形度规沿零生成元的变化率。）
2. **角点数据（corner data）**（仅定义在余维 2 的交面 $S = N_+ \cap N_-$ 上）：
   - 面积振幅 $\varrho|_S$（1 个二维函数，决定角点面积元 $\mathrm{d}A = \varrho^2\sqrt{\gamma}\,\mathrm{d}^2x$）；
   - 两个零方向的初始膨胀 $\Theta_+|_S$ 与 $\Theta_-|_S$（2 个二维函数，作为两族 Raychaudhuri ODE 的初始斜率）；
   - 扭转 1-形式 $\zeta_A|_S$（2 个二维函数，作为 Damour–Navier–Stokes ODE 的初值）。
   （若不预先在角点固定 $\Omega|_S = 1$，角点上还出现两个零法矢的内积对数 $\ln(-\ell_+\cdot\ell_-/2)$，它编码相对 boost 自由度，见第 10、12 章。）

**自由度对账**：

- 在类空 Cauchy 面 $\Sigma$ 上，引力有 2 个物理偏振，每个偏振需要给定场值与共轭动量，共 $2 \times 2 = 4$ 个三维实函数（但隐含在椭圆约束里）。
- 在双零面 $N_+ \cup N_-$ 上，每张三维零片只给 2 个实函数（$\bar q_{AB}$ 本身，无需法向导数），两张零片合起来正好也是 **$2 + 2 = 4$ 个三维实函数**，分别代表从过去左、右两侧入射到未来依赖域的两组独立引力波偏振；外加余维 2 角点 $S$ 上有限个二维函数。

## 7. 存在唯一性定理与焦散的局域限制

### 7.1 Rendall (1990) 局域存在唯一性定理

给定两张相交零片 $N_+ \cup N_-$ 上的光滑自由数据（$\bar q_{AB}$）与角点 $S$ 上的相容数据（$\varrho|_S, \Theta_\pm|_S, \zeta_A|_S$），能否保证未来依赖域内确实存在唯一的真空爱因斯坦时空？答案由 **Rendall（1990）** 给出肯定回答：

> **定理（Rendall 1990）**：给定 $N_+ \cup N_-$ 与角点 $S$ 上满足相容条件的光滑特征初始数据，在角点 $S$ 的某个足够小的未来邻域 $U \subset D^+(N_+ \cup N_-)$ 内，存在唯一的（在微分同胚意义下）光滑真空爱因斯坦时空 $(U, g)$，其边界与给定的特征初始数据重合。

**证明的核心策略（化归为调和规范）**：双零规范下的方程组是混合双曲–输运型，直接建立非线性适定性理论较为繁琐。Rendall 的巧妙之处在于分三步转换：

1. **零面逐阶求解**：先用 §5.1 的分层 ODE 在 $N_+ \cup N_-$ 上求出全部度规分量，再对爱因斯坦方程反复求横向导数并在零面上积分，确定 $N_+ \cup N_-$ 上度规的各阶横向导数。
2. **转入调和坐标（harmonic gauge）**：在 $N_+ \cup N_-$ 附近引入满足波动方程 $\Box_g \tilde x^\mu = 0$（等价于 $\Gamma^\mu \equiv g^{\alpha\beta}\Gamma^\mu_{\alpha\beta} = 0$）的调和坐标。此时真空爱因斯坦方程化为拟线性波动方程组（约化爱因斯坦方程）：
   $$g^{\alpha\beta}\partial_\alpha\partial_\beta g_{\mu\nu} = F_{\mu\nu}(g, \partial g).$$
3. **借助辅助类空面求解并恢复约束**：利用各阶导数的相容性（Borel/Whitney 延拓），把 $N_+ \cup N_-$ 上的数据光滑延拓到一块穿过 $S$ 的辅助类空超曲面 $\Sigma_{\text{aux}}$ 上，调用标准双曲波动方程的局部存在唯一性定理（Choquet-Bruhat 1952）得到约化方程的解；再由于调和量 $\Gamma^\mu$ 本身满足齐次线性波动方程且在 $N_+ \cup N_-$ 上因特征约束为零，能量唯一性保证 $\Gamma^\mu \equiv 0$，从而该解严格满足完整的真空爱因斯坦方程。

### 7.2 为什么定理只是局域的：焦散（caustics）

Rendall 定理只保证在角点 $S$ 的**小邻域** $u \in [0, \epsilon],\, v \in [0, \epsilon]$ 内有解。即便初始数据光滑，沿初始零面延伸也面临一个根本几何障碍——**焦散（caustics）**。

回到 Raychaudhuri ODE：

$$\frac{\partial^2\varrho}{\partial v^2} = -\frac{\varrho}{8}\left(\partial_v\bar q\right)^{AB}\left(\partial_v\bar q\right)_{AB} \le 0.$$

因为 $\partial_v^2\varrho \le 0$，面积振幅 $\varrho(v)$ 是凹函数：只要存在非零引力波剪切（$\partial_v\bar q \neq 0$）或初始收缩（$\Theta_+|_S \lt 0$），$\varrho(v)$ 便可能在有限仿射参数 $v_*$ 处降到零（见自检 4 的平面引力波显式解）。在 $\varrho(v_*) = 0$ 处，$\Theta_+ \to -\infty$，相邻零测地线相交形成**焦散**（共轭点），横向度规 $q_{AB}$ 退化，双零坐标系崩溃，零超曲面失去光滑流形结构。

### 7.3 Luk (2012) 延拓定理简介

Rendall 定理要求两个零方向 $u, v$ 同时都很小，这在研究强引力波脉冲或黑洞形成时不够用。**Luk（2012）** 利用双零标架下的细化能量估计（不经过调和坐标延拓，直接对曲率分量做双零 Bianchi 能量估计）证明了显著更强的**半局域存在性定理**：

- 只要在给定的有限长初始零片 $N_+ = \{u=0, 0 \le v \le v_{\max}\}$ 与 $N_- = \{v=0, 0 \le u \le u_{\max}\}$ 上**没有焦散**，即使自由数据 $\bar q_{AB}$ 的振幅任意大（无小性假设），真空解至少存在在紧贴两张初始零片的 L 形细条带区域 $([0, \epsilon] \times [0, v_{\max}]) \cup ([0, u_{\max}] \times [0, \epsilon])$ 内。

这一延拓定理让我们可以把“大块无焦散零片”作为严格可靠的初始载体，也成为 Christodoulou（2009）证明纯真空引力波通过聚焦形成陷俘面（黑洞形成定理）的重要现代基石。

## 8. 伏笔：无椭圆约束与因果菱形的局域缝合

把本章放回整本书和下游量子引力的路线图中，它承担着承上启下的关键枢纽作用：

1. **为什么因果菱形的零锥边界可局域缝合**：考虑两个相邻的因果菱形 $D_L$ 与 $D_R$，共享二维角点 $S$。在类空 Cauchy 切片上，由于 Hamiltonian 与动量约束是椭圆 PDE，左右子区域的初值被非局域锁死，无法独立指定后直接拼接。而在双零特征初值框架下，约束全是沿每条零生成元独立的 **ODE**——零片之间完全没有横向椭圆耦合。因此：
   - 可以在 $D_L$ 的零边界与 $D_R$ 的零边界上**彼此独立地自由指定**共形辐射数据 $\bar q_{AB}$；
   - 两个菱形只在共享角点 $S$ 处通过有限个局域角点数据（$\bar q|_S, \varrho|_S, \Theta_\pm|_S, \zeta_A|_S$ 与相对 boost）发生耦合；
   - Rendall 定理保证只要这些数据在 $S$ 处相容，拼接后的时空在 $S$ 附近就存在唯一的经典真空解。
2. **通向[第 10 章](10-boundary-terms-action.md)（带边界的作用量）**：既然初值数据天然住在零片与角点 $S$ 上，变分原理也要搬到因果菱形上。第 10 章将看到，零边界上的外曲率项 $\int\sqrt{q}\,\Theta$ 是沿生成元的全导数，变分全部退化到角点 $S$ 上，化作角点 boost 项 $\int_S \sqrt{q}\ln(-\ell_+\cdot\ell_-/2)$。
3. **通向[第 12 章](12-covariant-phase-space.md)（协变相空间与守恒荷）**：本章识别出的自由数据 $(\bar q_{AB}, \sigma^{AB})$ 与角点数据 $(\varrho_S, \text{boost})$ 将在零边界预辛势中精确配对——剪切与共形度规共轭，角点面积密度 $\varrho_S^2/(8\pi G_N)$ 正是角点 boost 变换的守恒荷（边缘模）。
4. **通向 [QFT 书第 9 阶段](../../qft-sm/docs/stage-09-algebraic-quantum-gravity/04-null-canonical-gravity-black-hole-entropy.md)（零锥正则引力与黑洞熵）**：该专题直接在双零因果菱形上实施四维真空引力的非微扰量子化。之所以能绕开 ADM 形式里难以量子化的椭圆约束与“时间问题”，直接写出约化相空间并证明相邻区域沿角点 $S$ 缝合时共享 boost 荷相消，其经典存在性依据正是本章的 Sachs–Rendall 特征初值理论。

## 小结

- **特征初值的核心优势**：类空 Cauchy 面上的 4 个约束是耦合非线性椭圆 PDE；双零面 $N_+ \cup N_-$ 上的约束沿零生成元退化为可逐层积分的 ODE，无横向椭圆耦合。
- **标量场 Goursat 直觉**：$-2\partial_u\partial_v\phi + \Delta_\perp\phi = 0$ 在 $N_+ \cup N_-$ 上只需给定 $\phi$ 本身（不给法向导数），法向导数沿零面由一阶 ODE 积分给出，能流守恒给出依赖域内的唯一性。
- **双零线元与 10 方程分解**：$\mathrm{d}s^2 = -2\Omega^2\mathrm{d}u\mathrm{d}v + q_{AB}(\mathrm{d}x^A - b^A\mathrm{d}u)(\mathrm{d}x^B - b^B\mathrm{d}u)$ 留 6 个分量 $(\bar q_{AB}, \varrho, \Omega, b^A)$。10 个真空方程分为 6 个体时空主方程（$\widehat{R}_{AB}, q^{AB}R_{AB}, R_{uv}, R_{vA}$）与 4 个冗余约束（$R_{vv}$ 沿 $u$ 保持，$R_{uA}, R_{uu}$ 沿 $v$ 保持），由收缩 Bianchi 恒等式严格保证传播。
- **自由初始数据**：$N_+$ 与 $N_-$ 上各自由给定共形度规 $\bar q_{AB}$（各 2 个偏振分量，合计 $2+2=4$ 个三维自由函数），角点 $S$ 上给定 $(\varrho, \Theta_+, \Theta_-, \zeta_A)$。沿 $N_+$ 依次解 $R_{vv}=0$（Raychaudhuri 线性 ODE 求 $\varrho$）$\to$ $R_{vA}=0$（求 $\zeta_A$ 与 $b^A$）$\to$ $q^{AB}R_{AB}=0$（求 $\Theta_-$）。
- **存在性与局域限制**：Rendall（1990）借调和坐标证明角点未来小邻域的存在唯一性；焦散（$\varrho \to 0$）限制全局延拓；Luk（2012）将存在域推广至任意大数据的无焦散细条带。
- **下游接口**：零锥无椭圆约束 $\Rightarrow$ 相邻因果菱形可在角点 $S$ 局域缝合，直连第 10 章角点作用量、第 12 章边缘模与 QFT 书第 9 阶段零锥量子引力。

## 自检问题

**1.** 考虑 $(3+1)$ 维平直时空的双零坐标 $\mathrm{d}s^2 = -2\,\mathrm{d}u\,\mathrm{d}v + \delta_{AB}\,\mathrm{d}x^A\mathrm{d}x^B$ 与标量波动方程 $\Box\phi = 0$。
(a) 推导 $\Box\phi = -2\partial_u\partial_v\phi + \Delta_\perp\phi = 0$，并证明在 $(1+1)$ 维情形下，给在 $N_+=\{u=0, v\ge 0\}$ 与 $N_-=\{v=0, u\ge 0\}$ 上的相容数据唯一决定 $\phi(u,v) = \phi_-(u) + \phi_+(v) - \phi_S$；
(b) 对 $(3+1)$ 维情形，已知 $\phi_+(v, x^A)$ 与 $\phi_-(u, x^A)$，显式写出 $N_+$ 上一阶法向导数 $\partial_u\phi|_{u=0}$ 与二阶法向导数 $\partial_u^2\phi|_{u=0}$ 的积分表达式；
(c) 构造一个非零解，说明为何仅在单张零面 $N_+$ 上给定 $\phi|_{u=0} = 0$ 无法保证未来解为零。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 波动方程与 $(1+1)$ 维唯一解**

由 $u = (t-x)/\sqrt{2}$、$v = (t+x)/\sqrt{2}$，链式法则给出

$$\partial_t = \frac{1}{\sqrt{2}}(\partial_u + \partial_v), \qquad \partial_x = \frac{1}{\sqrt{2}}(-\partial_u + \partial_v).$$

因此

$$-\partial_t^2 + \partial_x^2 = -\frac{1}{2}(\partial_u^2 + 2\partial_u\partial_v + \partial_v^2) + \frac{1}{2}(\partial_u^2 - 2\partial_u\partial_v + \partial_v^2) = -2\partial_u\partial_v.$$

加上横向拉普拉斯算符 $\Delta_\perp = \partial_y^2 + \partial_z^2$，即得 $\Box\phi = -2\partial_u\partial_v\phi + \Delta_\perp\phi = 0$。

在 $(1+1)$ 维情形，方程为 $\partial_u(\partial_v\phi) = 0$。先对 $u$ 积分得 $\partial_v\phi(u,v) = h(v)$（与 $u$ 无关），再对 $v$ 积分得通解 $\phi(u,v) = f(u) + g(v)$。代入初始条件：

$$\phi(0, v) = f(0) + g(v) = \phi_+(v), \qquad \phi(u, 0) = f(u) + g(0) = \phi_-(u),$$

且在角点处 $f(0) + g(0) = \phi_S$。将前两式相加再减去角点式：

$$\phi(u, v) = f(u) + g(v) = \phi_-(u) + \phi_+(v) - \bigl(f(0) + g(0)\bigr) = \phi_-(u) + \phi_+(v) - \phi_S.$$

这不仅构造了解，而且因为每一步积分都由初值唯一确定，故解唯一。

**(b) $(3+1)$ 维法向导数的逐阶积分**

将 $-2\partial_u\partial_v\phi + \Delta_\perp\phi = 0$ 限制到 $u = 0$ 并对 $v$ 从 $0$ 积到 $v$：

$$\partial_u\phi(0, v, x^A) = \partial_u\phi_-(0, x^A) + \frac{1}{2}\int_0^v \Delta_\perp\phi_+(v', x^A)\,\mathrm{d}v',$$

其中 $\partial_u\phi(0, 0, x^A) = \partial_u\phi_-(0, x^A)$ 是沿 $N_-$ 的切向导数，完全已知。

为了求二阶法向导数，先对原波动方程作用一次 $\partial_u$：

$$\partial_v\!\left(\partial_u^2\phi\right) = \frac{1}{2}\Delta_\perp\!\left(\partial_u\phi\right).$$

将其限制到 $u = 0$ 并沿 $v$ 积分，初值 $\partial_u^2\phi(0, 0, x^A) = \partial_u^2\phi_-(0, x^A)$ 依然由 $N_-$ 的数据已知，于是

$$\partial_u^2\phi(0, v, x^A) = \partial_u^2\phi_-(0, x^A) + \frac{1}{2}\int_0^v \Delta_\perp\!\left[\partial_u\phi(0, v', x^A)\right]\mathrm{d}v'.$$

将上一步求得的 $\partial_u\phi(0, v', x^A)$ 代入即得显式表达式：

$$\partial_u^2\phi(0, v, x^A) = \partial_u^2\phi_-(0, x^A) + \frac{v}{2}\,\Delta_\perp\partial_u\phi_-(0, x^A) + \frac{1}{4}\int_0^v (v - v')\,\Delta_\perp^2\phi_+(v', x^A)\,\mathrm{d}v'.$$

同理可数学归纳地求出任意阶 $\partial_u^k\phi|_{u=0}$。

**(c) 单张零面的反例**

取任意光滑函数 $F(u)$ 满足 $F(0) = 0$ 但对 $u \gt 0$ 不恒为零（例如 $F(u) = u^2$ 或紧支在 $u \in (1, 2)$ 内的光滑鼓包函数），令 $\phi(u, v, x^A) = F(u)$。验证：$\partial_v\phi = 0$，$\Delta_\perp\phi = 0$，故严格满足 $\Box\phi = 0$，且在整张 $N_+$ 上 $\phi(0, v, x^A) = F(0) = 0$，但在 $u \gt 0$ 处非零。物理上这是一列沿 $u = \text{const}$ 传播的纯左行平面波，永远平行于 $N_+$ 而不会与 $N_+$ 相交，必须靠第二张零面 $N_-$ 来捕获它。$\square$

</details>

**2.** 对双零线元 $\mathrm{d}s^2 = -2\Omega^2\,\mathrm{d}u\,\mathrm{d}v + q_{AB}(\mathrm{d}x^A - b^A\,\mathrm{d}u)(\mathrm{d}x^B - b^B\,\mathrm{d}u)$：
(a) 显式求出逆度规矩阵 $g^{\mu\nu}$，并验证 $u = \text{const}$ 与 $v = \text{const}$ 均为零超曲面，写出其归一化零生成元 $e_4, e_3$；
(b) 直接计算 Christoffel 符号 $\Gamma^v_{vv}$ 与 $\Gamma^A_{vv}$，证明当 $\Omega|_{N_+} = 1$ 时，$v$ 是 $N_+$ 上的仿射参数；
(c) 推导对称归一化零标架下的扭转 1-形式 $\zeta_A \equiv g(\nabla_A e_4, e_3) = -\frac{1}{2\Omega^2}\,q_{AB}\,\partial_v b^B$。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 逆度规与双零生成元**

按 $(u, v, A)$ 分块写出度规矩阵（记 $b_A \equiv q_{AB}b^B$，$b^2 \equiv q_{AB}b^A b^B$）：

$$g_{\mu\nu} = \begin{pmatrix} b^2 & -\Omega^2 & -b_B \\ -\Omega^2 & 0 & 0 \\ -b_A & 0 & q_{AB} \end{pmatrix}.$$

验证如下对称矩阵是其精确逆矩阵：

$$g^{\mu\nu} = \begin{pmatrix} 0 & -\Omega^{-2} & 0 \\ -\Omega^{-2} & 0 & -\Omega^{-2}b^B \\ 0 & -\Omega^{-2}b^A & q^{AB} \end{pmatrix}.$$

逐块乘积检验 $g^{\mu\rho}g_{\rho\nu}$：
- $(u, u)$：$0\cdot b^2 + (-\Omega^{-2})(-\Omega^2) + 0 = 1$；
- $(u, v)$ 与 $(u, B)$：均只乘到零块，得 $0$；
- $(v, u)$：$(-\Omega^{-2})b^2 + 0 + (-\Omega^{-2}b^C)(-b_C) = 0$；
- $(v, v)$：$(-\Omega^{-2})(-\Omega^2) = 1$；
- $(v, B)$：$(-\Omega^{-2})(-b_B) + (-\Omega^{-2}b^C)q_{CB} = 0$；
- $(A, u)$：$(-\Omega^{-2}b^A)(-\Omega^2) + q^{AC}(-b_C) = b^A - b^A = 0$；
- $(A, v)$：$0$；$(A, B)$：$q^{AC}q_{CB} = \delta^A_B$。

由此 $g^{uu} = g^{vv} = 0$，说明 $\mathrm{d}u$ 与 $\mathrm{d}v$ 都是零余矢，即 $u = \text{const}$ 与 $v = \text{const}$ 皆为零超曲面。将法余矢升指标：

$$-\nabla^\mu u = -g^{\mu u} = \Omega^{-2}(\partial_v)^\mu, \qquad -\nabla^\mu v = -g^{\mu v} = \Omega^{-2}(\partial_u + b^A\partial_A)^\mu.$$

取 $e_4 = \Omega^{-1}\partial_v$ 与 $e_3 = \Omega^{-1}(\partial_u + b^A\partial_A)$，验算得 $g(e_4, e_4) = \Omega^{-2}g_{vv} = 0$，$g(e_3, e_3) = \Omega^{-2}(b^2 - 2b^2 + b^2) = 0$，$g(e_4, e_3) = \Omega^{-2}g_{vu} = -1$。

**(b) 仿射参数检验**

计算 $\Gamma^\mu_{vv} = \frac{1}{2}g^{\mu\sigma}(2\partial_v g_{v\sigma} - \partial_\sigma g_{vv})$。因 $g_{vv} \equiv 0$ 且 $g_{vA} \equiv 0$，仅有 $\sigma = u$ 时的 $g_{vu} = -\Omega^2$ 非零：

$$\Gamma^\mu_{vv} = g^{\mu u}\,\partial_v g_{vu} = g^{\mu u}\,\partial_v(-\Omega^2).$$

由逆度规第一列知 $g^{uu} = 0$、$g^{Au} = 0$、$g^{vu} = -\Omega^{-2}$，因此

$$\Gamma^u_{vv} = 0, \qquad \Gamma^A_{vv} = 0, \qquad \Gamma^v_{vv} = (-\Omega^{-2})\bigl(-2\Omega\partial_v\Omega\bigr) = 2\,\partial_v\ln\Omega.$$

于是 $\partial_v$ 满足测地线方程 $\nabla_{\partial_v}\partial_v = \Gamma^\mu_{vv}\partial_\mu = (2\partial_v\ln\Omega)\partial_v$。当 $\Omega|_{N_+} = 1$ 时，$\partial_v\ln\Omega|_{N_+} = 0$，即 $\nabla_{\partial_v}\partial_v = 0$，证明 $v$ 是 $N_+$ 上的仿射参数。

**(c) 扭转 1-形式推导**

记 $X = \partial_v$，$Y = \partial_u + b^B\partial_B$，$Z = \partial_A$。三者满足 $g(X, Z) = g(Y, Z) = 0$，$g(X, Y) = -\Omega^2$，且对易子为

$$[X, Y] = (\partial_v b^B)\partial_B, \qquad [Y, Z] = -(\partial_A b^B)\partial_B, \qquad [Z, X] = 0.$$

用无挠性 $\nabla_Z X = \nabla_X Z$ 和 $g(Z, Y) = 0$ 得 $g(\nabla_Z X, Y) = g(\nabla_X Z, Y) = -g(\nabla_X Y, Z)$。对 $g(\nabla_X Y, Z)$ 用 Koszul 公式：

$$2g(\nabla_X Y, Z) = X g(Y,Z) + Y g(Z,X) - Z g(X,Y) + g([X,Y], Z) - g([Y,Z], X) + g([Z,X], Y).$$

前两项与后两项全为零，第三项为 $-\partial_A(-\Omega^2) = \partial_A(\Omega^2)$，第四项为 $q_{AB}\partial_v b^B$。于是

$$g(\nabla_A \partial_v, \partial_u + b^B\partial_B) = -\frac{1}{2}\left[\partial_A(\Omega^2) + q_{AB}\,\partial_v b^B\right].$$

现在代入 $e_4 = \Omega^{-1}X$、$e_3 = \Omega^{-1}Y$：

$$\zeta_A = g(\nabla_A(\Omega^{-1}X), \Omega^{-1}Y) = \Omega^{-2}g(\nabla_A X, Y) + (\partial_A\Omega^{-1})\Omega^{-1}g(X, Y).$$

第二项为 $(-\Omega^{-2}\partial_A\Omega)\Omega^{-1}(-\Omega^2) = +\Omega^{-1}\partial_A\Omega = +\frac{1}{2\Omega^2}\partial_A(\Omega^2)$，与第一项中的 $-\frac{1}{2\Omega^2}\partial_A(\Omega^2)$ 精确抵消，留下

$$\zeta_A = -\frac{1}{2\Omega^2}\,q_{AB}\,\partial_v b^B. \qquad \square$$

</details>

**3.** 在双零规范下，假设 6 个主方程 $R_{AB} = 0$、$R_{uv} = 0$、$R_{vA} = 0$ 在体时空 $u \gt 0, v \gt 0$ 内全部成立。
(a) 证明 Ricci 标量 $R = 0$，且逆变 Einstein 张量 $G^{\mu\nu}$ 仅由零块 $\Omega^{-4}R_{vv}L_-^\mu L_-^\nu$（其中 $L_- = \partial_u + b^A\partial_A$）以及 $G^{vA}, G^{vv}$ 组成；
(b) 直接计算 $\Gamma^u_{v\rho}$ 并证明其对任意 $\rho \in \{u, v, A\}$ 恒为零；
(c) 依次写出收缩 Bianchi 恒等式 $\nabla_\mu G^{\mu\nu} = 0$ 的 $\nu = u$、$\nu = A$、$\nu = v$ 分量，证明若初始面满足 $R_{vv}|_{N_+} = 0$ 与 $R_{uA}|_{N_-} = R_{uu}|_{N_-} = 0$，则全部 10 个真空 Einstein 方程在体时空自动成立。

<details markdown="1"><summary>点击显示答案</summary>

**(a) Ricci 标量与非零 $G^{\mu\nu}$ 分量**

利用自检 2 得到的逆度规 $g^{uu} = g^{vv} = g^{uA} = 0$，展开标量曲率：

$$R = g^{\mu\nu}R_{\mu\nu} = 2g^{uv}R_{uv} + 2g^{vA}R_{vA} + q^{AB}R_{AB} = 0,$$

因为主方程已令 $R_{uv} = R_{vA} = R_{AB} = 0$。从而 $G_{\mu\nu} = R_{\mu\nu}$，仅有 $G_{vv} = R_{vv}$、$G_{uu} = R_{uu}$、$G_{uA} = R_{uA}$ 可能非零。

注意到逆度规的 $v$-列为 $g^{\mu v} = -\Omega^{-2}L_-^\mu$（其中 $L_-^u = 1, L_-^v = 0, L_-^A = b^A$），逐一计算 $G^{\mu\nu} = g^{\mu\alpha}g^{\nu\beta}G_{\alpha\beta}$：
- 由 $G_{vv} = R_{vv}$ 贡献的部分恰好是 $g^{\mu v}g^{\nu v}G_{vv} = \Omega^{-4}R_{vv}\,L_-^\mu L_-^\nu$，展开为
  $$G^{uu} = \Omega^{-4}R_{vv}, \qquad G^{uA} = b^A G^{uu}, \qquad G^{AB} = b^A b^B G^{uu};$$
- $G^{uv} = g^{uv}(g^{vu}G_{vu} + g^{vA}G_{vA}) = 0$；
- $G^{vA} = g^{vu}q^{AB}G_{uB} = -\Omega^{-2}q^{AB}R_{uB}$；
- $G^{vv} = g^{vu}g^{vu}G_{uu} + 2g^{vu}g^{vA}G_{uA} = \Omega^{-4}(R_{uu} + 2b^A R_{uA})$。

因此 $G^{\mu\nu}$ 确实仅由 $\Omega^{-4}R_{vv}L_-^\mu L_-^\nu$ 与 $G^{vA}, G^{vv}$ 三块构成。

**(b) 证明 $\Gamma^u_{v\rho} = 0$**

由定义 $\Gamma^u_{v\rho} = \frac{1}{2}g^{u\sigma}(\partial_v g_{\rho\sigma} + \partial_\rho g_{v\sigma} - \partial_\sigma g_{v\rho})$。由于 $g^{u\sigma}$ 仅在 $\sigma = v$ 时非零，立刻化简为

$$\Gamma^u_{v\rho} = \frac{1}{2}g^{uv}\bigl(\partial_v g_{\rho v} + \partial_\rho g_{vv} - \partial_v g_{v\rho}\bigr) = \frac{1}{2}g^{uv}\,\partial_\rho g_{vv} = 0,$$

因为 $g_{vv} \equiv 0$ 恒成立。

**(c) Bianchi 恒等式的逐级传播**

1. **取 $\nu = u$**：因为 $\Gamma^u_{v\rho} = 0$，所有含 $v$ 指标的分量 $G^{vv}, G^{vA}$ 都不进入 $\Gamma^u_{\mu\rho}G^{\mu\rho}$；又因 $G^{vu} = 0$，散度项 $\partial_\mu(\sqrt{-g}\,G^{\mu u})$ 只含 $\mu = u$ 与 $\mu = A$：
   $$\frac{1}{\sqrt{-g}}\left[\partial_u\!\left(\sqrt{-g}\,G^{uu}\right) + \partial_A\!\left(\sqrt{-g}\,b^A G^{uu}\right)\right] + \left(\Gamma^u_{uu} + 2\Gamma^u_{uA}b^A + \Gamma^u_{AB}b^A b^B\right)G^{uu} = 0.$$
   整理左边导数项，它正是沿零矢量场 $L_- \equiv \partial_u + b^A\partial_A$（即 $v = \text{const}$ 零面的生成元！）的一阶齐次线性输运方程：
   $$\left(\partial_u + b^A\partial_A\right)G^{uu} + \mathcal{C}(u, v, x^A)\,G^{uu} = 0,$$
   其中系数 $\mathcal{C}$ 为光滑几何函数。每条 $L_-$ 的积分曲线都从初始零面 $N_+$（$u = 0$）出发进入体时空，而初值 $G^{uu}|_{u=0} = \Omega^{-4}R_{vv}|_{u=0} = 0$。由齐次线性 ODE 沿特征线的唯一性，立得整个体时空内 $G^{uu} \equiv 0$，即 **$R_{vv} \equiv 0$**（同时 $G^{uA} \equiv 0$、$G^{AB} \equiv 0$）。

2. **取 $\nu = A$**：此时只剩 $G^{vv}$ 与 $G^{vB}$ 可能非零。利用自检 2 已证的 $\Gamma^A_{vv} = 0$，方程 $\nabla_\mu G^{\mu A} = 0$ 化为沿 $\partial_v$ 的齐次线性一阶 ODE 组：
   $$\partial_v\!\left(\sqrt{-g}\,G^{vA}\right) + 2\sqrt{-g}\,\Gamma^A_{vB}\,G^{vB} = 0.$$
   在初始零面 $N_-$（$v = 0$）上，$G^{vA}|_{v=0} = -\Omega^{-2}q^{AB}R_{uB}|_{v=0} = 0$。齐次线性 ODE 组唯一性立得体时空内 $G^{vA} \equiv 0$，从而 **$R_{uA} \equiv 0$**。

3. **取 $\nu = v$**：此时唯一可能非零的分量是 $G^{vv} = \Omega^{-4}R_{uu}$，方程 $\nabla_\mu G^{\mu v} = 0$ 化为
   $$\partial_v\!\left(\sqrt{-g}\,G^{vv}\right) + \sqrt{-g}\,\Gamma^v_{vv}\,G^{vv} = 0.$$
   在 $N_-$（$v = 0$）上初值 $G^{vv}|_{v=0} = \Omega^{-4}R_{uu}|_{v=0} = 0$，故体时空内 $G^{vv} \equiv 0$，即 **$R_{uu} \equiv 0$**。

至此，全部 10 个真空 Einstein 方程 $R_{\mu\nu} = 0$ 都在未来依赖域内严格成立。$\square$

</details>

**4.** （平面引力波零片上的显式求解与焦散）在初始零面 $N_+ = \{u = 0, v \ge 0\}$ 上取仿射规范 $\Omega|_{N_+} = 1$、平面参考度规 $\gamma_{AB} = \delta_{AB}$，给定横向均匀的引力波共形数据

$$\bar q_{AB}(v) = \mathrm{diag}\!\left(e^{2\omega v},\, e^{-2\omega v}\right), \qquad \omega \gt 0\ \text{为常数}.$$

角点 $S$（$v = 0$）的初值取 $\varrho(0) = 1$、$\partial_v\varrho(0) = 0$、$\zeta_A(0) = 0$、$\Theta_-(0) = 0$。
(a) 计算剪切平方 $\sigma^+_{AB}\sigma_+^{AB} = \frac{1}{4}(\partial_v\bar q)^{AB}(\partial_v\bar q)_{AB}$，并解 Raychaudhuri ODE 求出 $\varrho(v)$ 与膨胀 $\Theta_+(v)$；
(b) 求出焦散发生的位置 $v_*$，说明它如何限制 Rendall 定理的延拓范围；
(c) 继续解第二层与第三层 ODE，求出整张无焦散区间 $0 \le v \lt v_*$ 上的 $\zeta_A(v)$ 与 $\Theta_-(v)$。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 剪切平方与 Raychaudhuri 方程的精确解**

共形度规及其逆矩阵为

$$\bar q_{AB}(v) = \begin{pmatrix} e^{2\omega v} & 0 \\ 0 & e^{-2\omega v} \end{pmatrix}, \qquad \bar q^{AB}(v) = \begin{pmatrix} e^{-2\omega v} & 0 \\ 0 & e^{2\omega v} \end{pmatrix}.$$

对 $v$ 求导并升指标：

$$\partial_v\bar q_{AB} = \begin{pmatrix} 2\omega e^{2\omega v} & 0 \\ 0 & -2\omega e^{-2\omega v} \end{pmatrix}, \qquad (\partial_v\bar q)^{AB} = \bar q^{AC}\bar q^{BD}\partial_v\bar q_{CD} = \begin{pmatrix} 2\omega e^{-2\omega v} & 0 \\ 0 & -2\omega e^{2\omega v} \end{pmatrix}.$$

缩并得

$$(\partial_v\bar q)^{AB}(\partial_v\bar q)_{AB} = (2\omega)^2 + (-2\omega)^2 = 8\omega^2, \qquad \sigma^+_{AB}\sigma_+^{AB} = \frac{1}{4}(8\omega^2) = 2\omega^2.$$

代入真空 Raychaudhuri ODE：

$$\frac{\mathrm{d}^2\varrho}{\mathrm{d}v^2} + \frac{\varrho}{8}(8\omega^2) = 0 \quad\Longrightarrow\quad \frac{\mathrm{d}^2\varrho}{\mathrm{d}v^2} + \omega^2\varrho = 0.$$

通解为 $\varrho(v) = C_1\cos(\omega v) + C_2\sin(\omega v)$。代入角点初值 $\varrho(0) = 1$ 与 $\partial_v\varrho(0) = 0$，得 $C_1 = 1, C_2 = 0$，即

$$\varrho(v) = \cos(\omega v), \qquad \Theta_+(v) = \frac{2\partial_v\varrho}{\varrho} = -2\omega\tan(\omega v).$$

**(b) 焦散位置与延拓限制**

当 $v \to v_* = \frac{\pi}{2\omega}$ 时，$\varrho(v) \to 0$，横向面积元 $\mathrm{d}A = \cos^2(\omega v)\,\mathrm{d}x^2\mathrm{d}x^3 \to 0$，同时膨胀 $\Theta_+(v) \to -\infty$。这正是真空纯引力波剪切驱动的**焦散**（这正是 Penrose 1965 年证明平面引力波时空不存在全局 Cauchy 面的经典聚焦机制）。

在 $v = v_*$ 处，横向度规 $q_{AB}$ 退化为奇异矩阵，双零坐标崩溃，Rendall 定理所需的“光滑双零超曲面”前提被破坏。因此即使数据处处解析且没有任何物质，无焦散的初始零片长度也被严格限制在 $v_{\max} \lt \frac{\pi}{2\omega}$ 以内——而且引力波剪切 $\omega$ 越大，焦散来得越快。

**(c) 第二层与第三层 ODE 求解**

由于 $\bar q_{AB}(v)$ 与 $\varrho(v)$ 均与横向坐标 $x^A$ 无关，截面度规 $q_{AB}(v) = \cos^2(\omega v)\,\bar q_{AB}(v)$ 是平直的（${}^{(2)}R = 0$），且所有横向协变导数恒为零：$D_B\sigma^+{}^B{}_A = 0$、$D_A\Theta_+ = 0$。

代入第二层 Damour–Navier–Stokes 方程：

$$\partial_v\!\left(\varrho^2\zeta_A\right) = 0 \;\Longrightarrow\; \cos^2(\omega v)\,\zeta_A(v) = \zeta_A(0) = 0 \;\Longrightarrow\; \zeta_A(v) \equiv 0 \quad (0 \le v \lt v_*).$$

再代入第三层横向迹方程（此时 ${}^{(2)}R = 0$、$\zeta_A = 0$）：

$$\partial_v\!\left(\varrho^2\Theta_-\right) = 0 \;\Longrightarrow\; \cos^2(\omega v)\,\Theta_-(v) = \Theta_-(0) = 0 \;\Longrightarrow\; \Theta_-(v) \equiv 0 \quad (0 \le v \lt v_*).$$

这也直接验证了分层求解的威力：整张零面上的完整约束解仅用初等微积分便全部闭合。$\square$

</details>

**5.** 对比类空切片与双零特征面的约束结构，回答：
(a) 考虑类空 Cauchy 面 $\Sigma \cong \mathbb{R}^3$ 上时间对称（$K_{ij} = 0$）且共形平坦（$h_{ij} = \psi^4\delta_{ij}$）的初始数据，写出带静态能量密度 $\rho(\mathbf{x}) \ge 0$ 时的 Hamiltonian 约束方程，利用三维拉普拉斯算符的 Green 函数求出 $\psi(\mathbf{x})$（渐近条件 $\psi \to 1$），并据此说明为何在左半空间 $\Sigma_L = \{x \lt 0\}$ 内改变紧支的 $\rho(\mathbf{x})$ 必然影响右半空间 $\Sigma_R = \{x \gt 0\}$ 上的度规；
(b) 换到两个共享二维角点 $S$ 的相邻因果菱形 $D_L$ 与 $D_R$，结合本章的 ODE 层级与 Rendall 定理，说明为何两者的零片辐射数据可以完全独立指定，并在角点 $S$ 处只需匹配哪些局域数据即可缝合。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 类空切片的椭圆约束与非局域阻塞**

对三维共形平坦度规 $h_{ij} = \psi^4\delta_{ij}$，标准共形变换公式给出三维 Ricci 标量

$${}^{(3)}R = -8\psi^{-5}\nabla^2\psi,$$

其中 $\nabla^2 = \delta^{ij}\partial_i\partial_j$ 是平直拉普拉斯算符。将其代入时间对称（$K_{ij} = 0$）的 Hamiltonian 约束 ${}^{(3)}R = 16\pi G_N\rho$，得

$$\nabla^2\psi = -2\pi G_N\,\psi^5\,\rho(\mathbf{x}).$$

（记有效源 $\tilde\rho \equiv \psi^5\rho \ge 0$；在弱场近似下 $\psi = 1 + \delta\psi$，方程退化为牛顿泊松方程 $\nabla^2\delta\psi = -2\pi G_N\rho$，即 $\psi \approx 1 - \Phi$。）

利用三维拉普拉斯算符的 Green 函数 $\nabla^2\bigl(-\frac{1}{4\pi\lvert\mathbf{x}-\mathbf{x}'\rvert}\bigr) = \delta^{(3)}(\mathbf{x}-\mathbf{x}')$ 与渐近条件 $\psi(\infty) = 1$，得到积分表示：

$$\psi(\mathbf{x}) = 1 + \frac{G_N}{2}\int_{\mathbb{R}^3} \frac{\psi^5(\mathbf{x}')\,\rho(\mathbf{x}')}{\lvert\mathbf{x} - \mathbf{x}'\rvert}\,\mathrm{d}^3x'.$$

因为积分核 $\lvert\mathbf{x} - \mathbf{x}'\rvert^{-1}$ 在全空间严格为正且长程衰减，只要在左半空间 $\Sigma_L = \{x' \lt 0\}$ 的任意小区域内增加一团非负能量密度 $\Delta\rho \gt 0$，它对右半空间 $\Sigma_R = \{x \gt 0\}$ 任意一点 $\mathbf{x}$ 的 $\psi(\mathbf{x})$ 都会产生严格非零的正增量 $\Delta\psi(\mathbf{x}) \gt 0$。真空引力波也同理（${}^{(3)}\tilde R$ 与 $K_{ij}K^{ij}$ 充当有效源）。这就是**椭圆约束的非局域耦合**：在类空切片上，不能冻结右区域数据而只改变左区域数据。

**(b) 零锥 ODE 与角点 $S$ 处的局域缝合**

现在考虑共享二维角点 $S$ 的左、右两个因果菱形 $D_L$ 与 $D_R$，各自的特征初值给在从 $S$ 延伸出去的双零片 $(N_{L+}, N_{L-})$ 与 $(N_{R+}, N_{R-})$ 上。

1. **辐射数据的完全解耦**：在每张零片上，约束方程 $R_{vv} = 0$、$R_{vA} = 0$、$q^{AB}R_{AB} = 0$（及其 $u$ 方向对应方程）全是沿单条零生成元向前积分的 **ODE**，在任何固定生成元上完全不依赖另一侧零片的数据。因此，$D_L$ 零片上的自由共形度规 $\bar q_L$ 与 $D_R$ 零片上的自由共形度规 $\bar q_R$ 可以完全独立地任意选取，在 $D_L$ 的零片上加入一团引力波脉冲，对 $D_R$ 零片上的约束解毫无影响！
2. **角点 $S$ 的有限匹配条件**：为了使拼接后的度规在共享角点 $S$ 处连续可微并允许 Rendall 定理给出公共邻域的经典解，只需在余维 2 的角点 $S$ 上匹配以下局域几何量：
   - 横向度规（即 $\bar q_{AB}|_S$ 与面积振幅 $\varrho|_S$）连续；
   - 沿共同零方向的膨胀 $\Theta_\pm|_S$ 与扭转 1-形式 $\zeta_A|_S$ 匹配（若有规范相对 boost，则记录两区域法矢内积的对数 $\ln(-\ell_+\cdot\ell_-/2)$，它在第 10、12 章中恰好成为角点边缘模的共轭变量）。

由此可见，双零特征初值把引力的“全局椭圆耦合”彻底压缩成了“余维 2 角点 $S$ 上的局域匹配”，这正是零锥正则引力能够在局域因果菱形上定义可观测量代数并实现区域粘合的经典几何根基。$\square$

</details>

## 参考

- **Rendall, A. D.** (1990), *Reduction of the characteristic initial value problem to the Cauchy problem and its applications to the Einstein equations*, Proc. R. Soc. Lond. A 427, 221–239（双零特征初值局域存在唯一性定理的经典原论文）。
- **Sachs, R. K.** (1962), *On the characteristic initial value problem in gravitational theory*, J. Math. Phys. 3, 908–914（双零坐标、10 方程分类与自由初始数据的奠基文献）。
- **Luk, J.** (2012), *On the local existence for the characteristic initial value problem in general relativity*, Int. Math. Res. Not. 2012(20), 4625–4678（无小性假设的半局域延拓定理）。
- **Poisson, E.**, *A Relativist's Toolkit*, Chapter 2 & 3（零超曲面运动学、Damour–Navier–Stokes 方程与焦点聚焦的清晰推导）。
- **Wald, R. M.**, *General Relativity*, Chapter 10（标准类空 Cauchy 初值问题与调和规范适定性，作对比参照）。
- **本仓库上下游**：上游见[第 5 章](05-einstein-equations-eh-action.md)（10=6+4 计数）、[第 7 章](07-causal-structure.md)（因果菱形）与[第 8 章](08-null-hypersurface-geometry.md)（零超曲面与 Raychaudhuri 方程）；下游见[第 10 章](10-boundary-terms-action.md)（零边界与角点作用量）、[第 12 章](12-covariant-phase-space.md)（协变相空间与边缘模）及[零锥正则引力与黑洞熵](../../qft-sm/docs/stage-09-algebraic-quantum-gravity/04-null-canonical-gravity-black-hole-entropy.md)。
