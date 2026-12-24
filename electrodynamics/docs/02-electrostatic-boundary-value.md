# 静电边值问题：唯一性、镜像法与分离变量

> **路线图位置**：第 1 部分（静电与静磁）· 第 2 章
> **前置知识**：[第 1 章：库仑定律与电场](01-coulomb-law-electric-field.md)、常微分方程与正交函数系。
> **学习目标**：掌握调和函数的几何性质与 Earnshaw 定理；能用 Green 恒等式严格证明第一、第二唯一性定理；熟练运用镜像法、分离变量法与 Legendre 多项式求解典型静电边值问题，并理解球谐函数与边值 Green 函数的统一框架。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。

## 1. 一句话总结

**静电学的核心难题往往不是"已知全部电荷求场"，而是"已知导体边界上的电势或总电荷，反求整个空间的场"；唯一性定理保证了只要拼凑出满足偏微分方程与边界条件的电势，它就必定是唯一的真解，而镜像法、分离变量法与边值 Green 函数正是实现这一构造的三把钥匙。**

## 2. 调和函数、平均值定理与 Earnshaw 定理

在[第 1 章](01-coulomb-law-electric-field.md)中我们得到静电势 $\phi(\mathbf{r})$ 满足高斯制下的 Poisson 方程；在不含电荷的区域（$\rho = 0$），它退化为 **Laplace 方程**：

$$\nabla^2 \phi(\mathbf{r}) = -4\pi\rho(\mathbf{r}) \quad \xrightarrow{\;\rho = 0\;} \quad \nabla^2 \phi(\mathbf{r}) = 0.$$

满足 Laplace 方程的二阶连续可微函数称为**调和函数**（harmonic function）。调和函数具有极强的刚性——它在局部不可能出现孤立的"鼓包"或"凹陷"，这一性质由平均值定理精确刻画。

### 2.1 平均值定理与极值原理

**平均值定理**：若 $\phi(\mathbf{r})$ 在包含闭球 $B_R(\mathbf{r}_0) = \{\mathbf{r} : \lvert\mathbf{r}-\mathbf{r}_0\rvert \le R\}$ 的无源区域内调和，则球心处的电势严格等于球面 $S_R(\mathbf{r}_0)$ 上电势的球面平均值：

$$\boxed{\phi(\mathbf{r}_0) = \frac{1}{4\pi R^2}\oint_{S_R(\mathbf{r}_0)} \phi(\mathbf{r})\,dS}$$

**证明**：以 $\mathbf{r}_0$ 为原点引入立体角元 $d\Omega$，令 $f(R)$ 为半径 $R$ 球面上的平均值：

$$f(R) = \frac{1}{4\pi R^2}\oint_{S_R} \phi(\mathbf{r}_0 + R\hat{\mathbf{n}})\,R^2 d\Omega = \frac{1}{4\pi}\oint \phi(\mathbf{r}_0 + R\hat{\mathbf{n}})\,d\Omega.$$

对 $R$ 求导并利用高斯散度定理：

$$\frac{df}{dR} = \frac{1}{4\pi}\oint \frac{\partial\phi}{\partial R}\,d\Omega = \frac{1}{4\pi R^2}\oint_{S_R} \nabla\phi\cdot\hat{\mathbf{n}}\,dS = \frac{1}{4\pi R^2}\int_{B_R} \nabla^2\phi\,d^3r = 0.$$

因此 $f(R)$ 与半径 $R$ 无关。令 $R \to 0^+$，由连续性立即得 $f(R) = \lim_{R\to 0^+} f(R) = \phi(\mathbf{r}_0)$。证毕。

**极值原理（最大/最小值原理）**：连通无源开区域 $V$ 内的非常数调和函数**不可能在内部取得局部极大值或局部极小值**，其最大值与最小值必在边界 $\partial V$ 上达到。

证明直接来自平均值定理：若内点 $\mathbf{r}_0$ 是局部极大值点，则存在足够小的 $R \gt 0$，使球面 $S_R(\mathbf{r}_0)$ 上处处有 $\phi(\mathbf{r}) \le \phi(\mathbf{r}_0)$。要使平均值仍等于 $\phi(\mathbf{r}_0)$，球面上必处处有 $\phi(\mathbf{r}) = \phi(\mathbf{r}_0)$；对半径连续缩小即可推出整个邻域内 $\phi$ 为常数，进而由连通性推知整个 $V$ 内 $\phi$ 恒为常数，矛盾。

### 2.2 Earnshaw 定理

**Earnshaw 定理（1842）**：**仅靠静电场不可能在无源空间中对点电荷实现三维稳定平衡束缚。**

证明极为简洁：检验电荷 $q$ 在静电场中的势能 $U(\mathbf{r}) = q\phi(\mathbf{r})$ 在无源区域内同样满足 $\nabla^2 U = 0$。三维稳定平衡要求平衡点 $\mathbf{r}_0$（$\nabla U(\mathbf{r}_0) = 0$）是 $U(\mathbf{r})$ 的严格局部极小值点，这直接违背调和函数的极值原理。从二阶导数角度看，平衡点处的 Hessian 矩阵 $H_{ij} = \partial_i\partial_j U\rvert_{\mathbf{r}_0}$ 满足无迹条件 $\mathrm{Tr}\,H = \nabla^2 U = 0$：只要不全为零，特征值必有正有负（鞍点）；即使全为零，平均值定理仍排除了严格极小值的可能。

> 物理注记：实验室中的离子阱并不违背 Earnshaw 定理——**Paul 阱**利用高频交变电场构造时间平均有效势（非静电场），**Penning 阱**叠加匀强静磁场利用 Lorentz 力横向约束，而原子与固体中的电荷稳定则是量子力学零点能（不确定性原理）的结果。

## 3. Green 恒等式与第一、第二唯一性定理

当边界上存在导体时，导体表面的自由电荷会重新分布以维持内部电场为零，电荷分布 $\rho(\mathbf{r})$ 本身是未知的，不能直接套用库仑积分。此时问题转化为**边值问题**：在区域 $V$ 内已知自由电荷密度 $\rho(\mathbf{r})$，并在边界 $\partial V$ 上给定电势或法向导数，求满足 Poisson 方程的 $\phi(\mathbf{r})$。

### 3.1 Green 第一与第二恒等式

设 $u(\mathbf{r}), v(\mathbf{r})$ 在闭区域 $\bar{V} = V\cup\partial V$ 上二阶连续可微，$\hat{\mathbf{n}}$ 为 $\partial V$ 的**外法向单位矢量**（指向 $V$ 外部）。将高斯散度定理应用于矢量场 $u\nabla v$，利用 $\nabla\cdot(u\nabla v) = u\nabla^2 v + \nabla u\cdot\nabla v$，得 **Green 第一恒等式**：

$$\int_V \left(u\nabla^2 v + \nabla u\cdot\nabla v\right)d^3r = \oint_{\partial V} u\frac{\partial v}{\partial n}\,dS.$$

交换 $u, v$ 后两式相减，消去 $\nabla u\cdot\nabla v$，得 **Green 第二恒等式**：

$$\int_V \left(u\nabla^2 v - v\nabla^2 u\right)d^3r = \oint_{\partial V} \left(u\frac{\partial v}{\partial n} - v\frac{\partial u}{\partial n}\right)dS.$$

### 3.2 第一（Dirichlet）与第二（Neumann）唯一性定理

设 $\phi_1, \phi_2$ 均为区域 $V$ 内同一 Poisson 方程 $\nabla^2 \phi = -4\pi\rho$ 的解。构造差函数 $w = \phi_1 - \phi_2$，则 $w$ 在 $V$ 内满足齐次 Laplace 方程 $\nabla^2 w = 0$。在 Green 第一恒等式中令 $u = v = w$，立刻得到核心能量恒等式：

$$\boxed{\int_V \lvert\nabla w\rvert^2\,d^3r = \oint_{\partial V} w\frac{\partial w}{\partial n}\,dS}$$

据此可直接判定两类经典边值问题的唯一性：

1. **第一唯一性定理（Dirichlet 边条件）**：若在边界 $\partial V$ 上指定电势值 $\phi\rvert_{\partial V} = f(\mathbf{r})$，则 $w\rvert_{\partial V} = 0$，右端面积分为零，故 $\int_V \lvert\nabla w\rvert^2\,d^3r = 0$。因被积函数非负连续，必有 $\nabla w \equiv 0$，即 $w$ 在 $V$ 内为常数；再由边界 $w\rvert_{\partial V} = 0$ 得 $w \equiv 0$，从而 $\phi_1 \equiv \phi_2$ 严格唯一。
2. **第二唯一性定理（Neumann 边条件）**：若在边界 $\partial V$ 上指定法向导数 $\frac{\partial\phi}{\partial n}\rvert_{\partial V} = g(\mathbf{r})$（等价于指定边界法向电场或导体面电荷密度），则 $\frac{\partial w}{\partial n}\rvert_{\partial V} = 0$，右端再次为零，同样得 $\nabla w \equiv 0$。于是 $\phi_1 - \phi_2 = \text{const}$，电场 $\mathbf{E} = -\nabla\phi$ 唯一，电势唯一到加性常数。注意 Neumann 边条件需满足高斯定理相容性约束 $\oint_{\partial V} g\,dS = -4\pi\int_V \rho\,d^3r$，不可随意指定。

> **拓展：混合边条件与导体总电荷边条件**。若 $\partial V$ 分成两块，分别给 Dirichlet 与 Neumann 边条件，右端积分为零，解仍唯一。更常见的是区域内含多个孤立导体，每个导体表面 $S_i$ 为等势面（电势值未知），但给定各导体总电荷 $Q_i$：此时 $w\rvert_{S_i} = c_i$ 为常数，而 $\oint_{S_i}\frac{\partial w}{\partial n}\,dS = 4\pi(Q_i - Q_i) = 0$，于是 $\sum_i c_i\oint_{S_i}\frac{\partial w}{\partial n}\,dS = 0$，电场依然唯一。对于无界区域，只要求无穷远处 $\phi \sim O(r^{-1})$，无穷远球面的边界积分贡献为 $O(r^{-1})\to 0$，定理照常成立。

**为什么"猜出一个解就一定是唯一解"？** 唯一性定理彻底改变了求解策略：我们无需追踪导体表面未知感应电荷的微观重排过程。无论借助何种数学技巧（虚构镜像电荷、拼凑级数展开），只要构造出的 $\phi(\mathbf{r})$ 在物理区域 $V$ 内满足 $\nabla^2\phi = -4\pi\rho$ 且在 $\partial V$ 上满足给定边条件，它就必定是物理上唯一的真解。

## 4. 镜像法实战

**镜像法**的核心思想是：在**物理区域 $V$ 之外**（例如导体内部）放置若干虚构的"镜像电荷"，使它们与真实电荷共同产生的电势恰好满足 $\partial V$ 上的边界条件。因为镜像电荷位于 $V$ 外，它们不改变 $V$ 内的 Poisson 方程 $\nabla^2\phi = -4\pi\rho$；由第一唯一性定理，这样构造的电势在 $V$ 内就是精确解（在 $V$ 外则无物理意义，导体内部真实电势恒为常数）。

### 4.1 接地无限大导体平面与点电荷

设 $z = 0$ 为接地（$\phi = 0$）的无限大导体平面，点电荷 $q$ 位于上半空间（物理区域 $V: z \gt 0$）的 $(0, 0, d)$ 处（$d \gt 0$）。在下半空间对称位置 $(0, 0, -d)$ 放置镜像电荷 $q' = -q$，构造电势（采用柱坐标 $\rho = \sqrt{x^2 + y^2}$）：

$$\phi(\rho, z) = \frac{q}{\sqrt{\rho^2 + (z - d)^2}} - \frac{q}{\sqrt{\rho^2 + (z + d)^2}}, \qquad z \ge 0.$$

验证：在 $z \gt 0$ 内仅在 $(0,0,d)$ 有点源 $q$；在 $z = 0$ 上 $\phi(\rho, 0) = 0$；当 $r\to\infty$ 时 $\phi \to 0$。由唯一性定理，此式即上半空间的唯一真解。

导体表面外法向（由导体指向真空）为 $+\hat{\mathbf{z}}$，由高斯定理知诱导面电荷密度为 $\sigma = \frac{1}{4\pi}E_z\rvert_{z=0^+} = -\frac{1}{4\pi}\frac{\partial\phi}{\partial z}\rvert_{z=0^+}$。求偏导得：

$$\left.\frac{\partial\phi}{\partial z}\right|_{z=0^+} = \left.\left[-\frac{q(z-d)}{(\rho^2+(z-d)^2)^{3/2}} + \frac{q(z+d)}{(\rho^2+(z+d)^2)^{3/2}}\right]\right|_{z=0^+} = \frac{2qd}{(\rho^2 + d^2)^{3/2}},$$

因此诱导面电荷密度与总感应电荷分别为：

$$\sigma(\rho) = -\frac{qd}{2\pi(\rho^2 + d^2)^{3/2}}, \qquad Q_{\text{ind}} = \int_0^\infty \sigma(\rho)\,2\pi\rho\,d\rho = -qd\left[-\frac{1}{\sqrt{\rho^2+d^2}}\right]_0^\infty = -q.$$

点电荷 $q$ 受到导体面电荷的静电力，等价于镜像电荷 $q'$ 对它的库仑吸引力：

$$\mathbf{F} = -\frac{q^2}{(2d)^2}\hat{\mathbf{z}} = -\frac{q^2}{4d^2}\hat{\mathbf{z}}.$$

但静电能**不是**两个真实电荷的互能 $-q^2/(2d)$，而是其一半：将 $q$ 从无穷远准静态移至 $z = d$ 所需外功为

$$W = -\int_\infty^d F_z\,dz' = \int_\infty^d \frac{q^2}{4z'^2}\,dz' = -\frac{q^2}{4d}.$$

因子 $1/2$ 的物理根源在于：真实电场仅存在于上半空间 $z \gt 0$，场能量积分 $\frac{1}{8\pi}\int_{z\gt 0} E^2\,d^3r$ 恰好是全空间偶极场能量的一半。

### 4.2 接地导体球与点电荷

设半径为 $a$ 的接地导体球球心在原点，点电荷 $q$ 位于 $z$ 轴上的 $\mathbf{d} = d\hat{\mathbf{z}}$（$d \gt a$）。物理区域为球外 $r \gt a$。由轴对称性，尝试在球内 $z$ 轴上的 $\mathbf{r}' = r'\hat{\mathbf{z}}$（$0 \lt r' \lt a$）处放置单个镜像电荷 $q'$，使球外电势为：

$$\phi(r,\theta) = \frac{q}{\sqrt{r^2 + d^2 - 2rd\cos\theta}} + \frac{q'}{\sqrt{r^2 + r'^2 - 2rr'\cos\theta}}.$$

要求球面 $r = a$ 上对任意极角 $\theta$ 均有 $\phi(a,\theta) = 0$，即要求两个根号之比与 $\theta$ 无关：

$$\frac{a^2 + d^2 - 2ad\cos\theta}{a^2 + r'^2 - 2ar'\cos\theta} = \left(\frac{q}{q'}\right)^2 = \text{const}.$$

令分子分母的常数项之比等于 $\cos\theta$ 系数之比：

$$\frac{a^2 + d^2}{a^2 + r'^2} = \frac{d}{r'} \implies (d - r')(dr' - a^2) = 0.$$

因为 $r' \lt a \lt d$，舍去 $r' = d$，唯一解出镜像电荷的位置与电量（几何上 $r'$ 是 $d$ 关于半径 $a$ 球面的反演点）：

$$\boxed{r' = \frac{a^2}{d}, \qquad q' = -\frac{a}{d}\,q}$$

此时在球面 $r = a$ 上有恒等式 $a^2 + r'^2 - 2ar'\cos\theta = \frac{a^2}{d^2}(a^2 + d^2 - 2ad\cos\theta)$。对 $\phi(r,\theta)$ 求径向导数并在 $r = a$ 处求值：

$$\left.\frac{\partial\phi}{\partial r}\right|_{r=a} = \frac{-q(a - d\cos\theta) + q\frac{d^2}{a^2}\left(a - \frac{a^2}{d}\cos\theta\right)}{(a^2 + d^2 - 2ad\cos\theta)^{3/2}} = \frac{q(d^2 - a^2)}{a(a^2 + d^2 - 2ad\cos\theta)^{3/2}}.$$

注意 $\cos\theta$ 项在分子中精确相消！于是球面诱导面电荷密度为：

$$\sigma(\theta) = -\frac{1}{4\pi}\left.\frac{\partial\phi}{\partial r}\right|_{r=a} = -\frac{q(d^2 - a^2)}{4\pi a\left(a^2 + d^2 - 2ad\cos\theta\right)^{3/2}}.$$

作代换 $u = a^2 + d^2 - 2ad\cos\theta$（$du = 2ad\sin\theta\,d\theta$），积分得总感应电荷：

$$Q_{\text{ind}} = \int_0^\pi \sigma(\theta)\,2\pi a^2\sin\theta\,d\theta = -\frac{q(d^2 - a^2)}{4d}\int_{(d-a)^2}^{(d+a)^2} u^{-3/2}\,du = -\frac{a}{d}\,q = q'.$$

这一结果与高斯定理完全吻合：包裹导体球的高斯面内总电荷必等于等效镜像电荷 $q'$。点电荷 $q$ 所受总静电力为：

$$\mathbf{F} = \frac{q q'}{(d - r')^2}\hat{\mathbf{z}} = -\frac{q^2 a d}{(d^2 - a^2)^2}\hat{\mathbf{z}}.$$

两个极限检验：（1）$d \gg a$ 时，$F_z \approx -q^2 a / d^3$，即 $q$ 与总感应电荷 $q' = -qa/d$ 之间的单极引力；（2）令 $d = a + \delta$（$\delta \ll a$），则 $d^2 - a^2 \approx 2a\delta$，$F_z \approx -q^2/(4\delta^2)$，精确退化为无限大导体平面情形。

> 若导体球**不接地**，而是维持固定电势 $V_0$ 或固定总电荷 $Q$，只需在球心 $r = 0$ 处再叠加第二个镜像电荷 $q''$（不破坏 $r = a$ 为等势面）：定电势时取 $q'' = aV_0$；绝缘定电荷时取 $q'' = Q - q' = Q + qa/d$（详见自检问题第 2 题）。

## 5. 分离变量法：直角坐标与球坐标

镜像法只适用于具有高度反演/反射对称性的简单几何。面对一般的规则边界（矩形槽、圆柱、球壳），标准武器是**分离变量法**：将偏微分方程拆成若干常微分方程，得到完备正交本征函数系，再通过级数叠加匹配边界条件。

### 5.1 直角坐标二维槽问题

考虑沿 $z$ 方向无限长的半无限矩形金属槽：上下壁 $y = 0$ 与 $y = a$ 接地（$\phi = 0$），左底壁 $x = 0$ 保持给定电势 $V_0(y)$，槽内（$x \gt 0, 0 \lt y \lt a$）无电荷，且 $x \to +\infty$ 时 $\phi \to 0$。二维 Laplace 方程为：

$$\frac{\partial^2\phi}{\partial x^2} + \frac{\partial^2\phi}{\partial y^2} = 0.$$

设分离变量试探解 $\phi(x,y) = X(x)Y(y)$，代入并除以 $XY$ 得：

$$\frac{X''(x)}{X(x)} = -\frac{Y''(y)}{Y(y)} = k^2.$$

左端仅依赖 $x$，右端仅依赖 $y$，必同等于分离常数 $k^2$。这里必须选 $k^2 \gt 0$：若选负常数，则 $Y(y)$ 为双曲函数，无法在 $y = 0$ 与 $y = a$ 两端同时为零（除平庸零解外）。于是 $Y(y) = C\sin(ky) + D\cos(ky)$，由 $Y(0) = 0$ 得 $D = 0$，由 $Y(a) = 0$ 得离散本征值 $k_n = n\pi/a$（$n = 1, 2, 3, \dots$）。对应的 $X_n(x) = A_n e^{-k_n x} + B_n e^{k_n x}$ 由 $x \to +\infty$ 时 $\phi \to 0$ 迫使 $B_n = 0$。

由叠加原理，满足三条齐次边条件的一般解为：

$$\phi(x,y) = \sum_{n=1}^\infty C_n e^{-n\pi x/a}\sin\left(\frac{n\pi y}{a}\right).$$

在 $x = 0$ 处令 $\phi(0, y) = V_0(y)$，利用正弦函数系在 $[0, a]$ 上的正交性 $\int_0^a \sin\frac{n\pi y}{a}\sin\frac{m\pi y}{a}\,dy = \frac{a}{2}\delta_{nm}$，投影即得系数：

$$C_n = \frac{2}{a}\int_0^a V_0(y)\sin\left(\frac{n\pi y}{a}\right)dy.$$

特别地，若底壁为均匀电势 $V_0(y) \equiv V_0$，则偶数项积分为零，奇数项给出 $C_n = 4V_0/(n\pi)$：

$$\phi(x,y) = \frac{4V_0}{\pi}\sum_{n=1,3,5,\dots} \frac{1}{n}\,e^{-n\pi x/a}\sin\left(\frac{n\pi y}{a}\right).$$

高频空间分量（较大的 $n$）沿 $x$ 方向以 $e^{-n\pi x/a}$ 指数衰减得快得多——远离 $x = 0$ 处（$x \gg a$），电势迅速平滑并仅由基模 $n = 1$ 主导，这是椭圆型方程的典型"平滑效应"。

### 5.2 球坐标轴对称 Laplace 方程与 Legendre 多项式

当问题具有绕 $z$ 轴的旋转对称性（$\partial\phi/\partial\varphi = 0$）时，球坐标 Laplace 方程为：

$$\frac{1}{r^2}\frac{\partial}{\partial r}\left(r^2\frac{\partial\phi}{\partial r}\right) + \frac{1}{r^2\sin\theta}\frac{\partial}{\partial\theta}\left(\sin\theta\frac{\partial\phi}{\partial\theta}\right) = 0.$$

设 $\phi(r,\theta) = R(r)\Theta(\theta)$，代入并乘以 $r^2/(R\Theta)$，令分离常数为 $\ell(\ell+1)$：

$$\frac{1}{R}\frac{d}{dr}\left(r^2\frac{dR}{dr}\right) = -\frac{1}{\Theta\sin\theta}\frac{d}{d\theta}\left(\sin\theta\frac{d\Theta}{d\theta}\right) = \ell(\ell+1).$$

**径向方程**为 Cauchy–Euler 方程 $r^2 R'' + 2rR' - \ell(\ell+1)R = 0$，试探解 $R(r) = r^\alpha$ 给出 $\alpha(\alpha+1) = \ell(\ell+1)$，两根为 $\alpha = \ell$ 与 $\alpha = -(\ell+1)$，故 $R_\ell(r) = A_\ell r^\ell + B_\ell r^{-\ell-1}$。

**角向方程**作代换 $x = \cos\theta \in [-1, 1]$，化为 **Legendre 微分方程**：

$$\frac{d}{dx}\left[(1 - x^2)\frac{d\Theta}{dx}\right] + \ell(\ell+1)\Theta = 0.$$

该方程在两极 $x = \pm 1$（$\theta = 0, \pi$）处有正则奇点。幂级数展开表明，只有当 $\ell = 0, 1, 2, \dots$ 为**非负整数**时，级数才会截断为多项式并在两极保持有限（另一线性无关解 $Q_\ell(x)$ 在 $x = \pm 1$ 处对数发散，全空间问题中必须舍去）。按 $P_\ell(1) = 1$ 归一化的多项式解即 **Legendre 多项式** $P_\ell(x)$，由 Rodrigues 公式给出：

$$P_\ell(x) = \frac{1}{2^\ell \ell!}\frac{d^\ell}{dx^\ell}\left(x^2 - 1\right)^\ell, \qquad \int_{-1}^{1} P_\ell(x)P_{\ell'}(x)\,dx = \frac{2}{2\ell + 1}\,\delta_{\ell\ell'}.$$

前几项为 $P_0(x) = 1$，$P_1(x) = x$，$P_2(x) = \frac{1}{2}(3x^2 - 1)$，$P_3(x) = \frac{1}{2}(5x^3 - 3x)$。叠加所有本征模式，即得**球坐标轴对称 Laplace 方程的一般解**：

$$\boxed{\phi(r,\theta) = \sum_{\ell=0}^\infty \left(A_\ell r^\ell + \frac{B_\ell}{r^{\ell+1}}\right)P_\ell(\cos\theta)}$$

若区域包含原点 $r = 0$，由有限性必有 $B_\ell = 0$；若延伸至无穷远且 $\phi \to 0$，必有 $A_\ell = 0$。

### 5.3 实例：均匀电场中的导体球

将半径为 $a$ 的中性（或接地）导体球置于沿 $z$ 轴的匀强外电场 $\mathbf{E}_0 = E_0\hat{\mathbf{z}}$ 中，求球外电势 $\phi(r,\theta)$ 与球面诱导电荷分布。取球面电势 $\phi(a,\theta) = 0$，无穷远处趋近匀强场电势 $\phi(r,\theta) \to -E_0 z = -E_0 r P_1(\cos\theta)$。

将轴对称一般解与边界条件比对：无穷远极限迫使 $A_1 = -E_0$ 且所有 $\ell \ne 1$ 的 $A_\ell = 0$；球面条件 $\phi(a,\theta) = (-E_0 a + B_1/a^2)P_1(\cos\theta) + \sum_{\ell\ne 1}(B_\ell/a^{\ell+1})P_\ell(\cos\theta) = 0$ 由 Legendre 正交性迫使 $B_\ell = 0$（$\ell \ne 1$）与 $B_1 = E_0 a^3$。因此球外唯一解为：

$$\phi(r,\theta) = -E_0\left(r - \frac{a^3}{r^2}\right)\cos\theta = -E_0 r\cos\theta + \frac{E_0 a^3\cos\theta}{r^2}.$$

物理图像一目了然：第二项恰好是置于球心、电偶极矩为 $\mathbf{p} = a^3\mathbf{E}_0$ 的纯电偶极子电势（高斯制下导体球的电极化率为 $\alpha = a^3$）。球面诱导面电荷密度为：

$$\sigma(\theta) = -\frac{1}{4\pi}\left.\frac{\partial\phi}{\partial r}\right|_{r=a} = \frac{1}{4\pi}E_0\left(1 + \frac{2a^3}{a^3}\right)\cos\theta = \frac{3}{4\pi}E_0\cos\theta.$$

检验：球面总电荷 $\int_0^\pi \sigma(\theta)\,2\pi a^2\sin\theta\,d\theta = 0$（接地与绝缘中性给出相同解），而感应电偶极矩 $p_z = \int (a\cos\theta)\sigma(\theta)\,dS = \frac{3}{2}E_0 a^3\int_{-1}^1 x^2\,dx = E_0 a^3$，与势函数中的偶极项精确自洽。

## 6. 推广：球谐函数与边值 Green 函数

### 6.1 无轴对称情形与球谐函数 $Y_{\ell m}$

去掉轴对称假设后，球坐标分离变量 $\phi(r,\theta,\varphi) = R(r)\Theta(\theta)\Phi(\varphi)$ 在方位角方向给出周期解 $\Phi_m(\varphi) = e^{im\varphi}$（$m \in \mathbb{Z}$），极角方程化为连带 Legendre 方程，要求 $\lvert m\rvert \le \ell$。将两角部分合并归一化即得**球谐函数**（spherical harmonics）：

$$Y_{\ell m}(\theta,\varphi) = \sqrt{\frac{2\ell+1}{4\pi}\frac{(\ell - m)!}{(\ell + m)!}}\,P_\ell^m(\cos\theta)\,e^{im\varphi}, \qquad -\ell \le m \le \ell.$$

球谐函数在单位球面 $S^2$ 上满足完备正交归一关系 $\oint Y_{\ell m}^* Y_{\ell' m'}\,d\Omega = \delta_{\ell\ell'}\delta_{mm'}$，由此得到三维球坐标 Laplace 方程的最一般解：

$$\phi(r,\theta,\varphi) = \sum_{\ell=0}^\infty \sum_{m=-\ell}^{\ell} \left(A_{\ell m} r^\ell + \frac{B_{\ell m}}{r^{\ell+1}}\right)Y_{\ell m}(\theta,\varphi).$$

这组函数正是量子力学中轨道角动量算符 $\hat{\mathbf{L}}^2$ 与 $\hat{L}_z$ 的共同本征函数（见[量子力学书第 5 章](../../quantum-mechanics/docs/05-angular-momentum.md)），也将在下一章构成一般电荷分布多极展开的语言。

### 6.2 边值 Green 函数 $G(\mathbf{r},\mathbf{r}')$

当区域 $V$ 内同时存在自由电荷 $\rho(\mathbf{r})$ 与非齐次边界条件时，可借助 **Green 函数**给出统一的形式解。定义区域 $V$ 的静电 Green 函数 $G(\mathbf{r},\mathbf{r}')$ 满足点源方程：

$$\nabla'^2 G(\mathbf{r},\mathbf{r}') = -4\pi\delta^{(3)}(\mathbf{r} - \mathbf{r}'), \qquad G(\mathbf{r},\mathbf{r}') = \frac{1}{\lvert\mathbf{r} - \mathbf{r}'\rvert} + F(\mathbf{r},\mathbf{r}'),$$

其中 $\nabla'^2 F(\mathbf{r},\mathbf{r}') = 0$（$\mathbf{r}' \in V$）。物理上，$G(\mathbf{r},\mathbf{r}')$ 是位于 $\mathbf{r}$ 的单位正点电荷在给定边界下于 $\mathbf{r}'$ 处产生的电势，而调和函数 $F(\mathbf{r},\mathbf{r}')$ 正是边界感应电荷（或镜像电荷）的贡献。

在 Green 第二恒等式（对带撇变量 $\mathbf{r}'$ 积分）中取 $u = \phi(\mathbf{r}')$、$v = G(\mathbf{r},\mathbf{r}')$，代入 $\nabla'^2\phi = -4\pi\rho$ 与 $\nabla'^2 G = -4\pi\delta^{(3)}(\mathbf{r}-\mathbf{r}')$，整理即得**电势的 Green 积分表示**：

$$\phi(\mathbf{r}) = \int_V \rho(\mathbf{r}')G(\mathbf{r},\mathbf{r}')\,d^3r' + \frac{1}{4\pi}\oint_{\partial V} \left[G(\mathbf{r},\mathbf{r}')\frac{\partial\phi(\mathbf{r}')}{\partial n'} - \phi(\mathbf{r}')\frac{\partial G(\mathbf{r},\mathbf{r}')}{\partial n'}\right]dS'.$$

为消去边界上未知的那一半数据，按边值类型对 $F$ 施加齐次边条件：

| 边值类型 | 已知边界数据 | Green 函数边条件 | 电势形式解 |
| :--- | :--- | :--- | :--- |
| Dirichlet | $\phi\rvert_{\partial V}$ | $G_D(\mathbf{r},\mathbf{r}')\rvert_{\mathbf{r}'\in\partial V} = 0$ | $\phi(\mathbf{r}) = \int_V \rho G_D\,d^3r' - \frac{1}{4\pi}\oint_{\partial V} \phi\frac{\partial G_D}{\partial n'}\,dS'$ |
| Neumann | $\frac{\partial\phi}{\partial n'}\rvert_{\partial V}$ | $\frac{\partial G_N}{\partial n'}\rvert_{\mathbf{r}'\in\partial V} = -\frac{4\pi}{S}$ | $\phi(\mathbf{r}) = \langle\phi\rangle_{\partial V} + \int_V \rho G_N\,d^3r' + \frac{1}{4\pi}\oint_{\partial V} G_N\frac{\partial\phi}{\partial n'}\,dS'$ |

（表中 $S$ 为 $\partial V$ 的总面积，$\langle\phi\rangle_{\partial V}$ 为 $\phi$ 在 $\partial V$ 上的面积平均值；Neumann 情形不能令 $\partial_{n'}G_N = 0$，因为高斯定理要求 $\oint_{\partial V}\frac{\partial G_N}{\partial n'}\,dS' = -4\pi$。）

由此可见，第 4 节的镜像法并非孤立技巧——它实质上是在特定几何下直接写出了 **Dirichlet Green 函数** $G_D(\mathbf{r},\mathbf{r}')$。例如接地导体球外区域的 Dirichlet Green 函数正是：

$$G_D(\mathbf{r},\mathbf{r}') = \frac{1}{\lvert\mathbf{r} - \mathbf{r}'\rvert} - \frac{a/r'}{\left\lvert\mathbf{r} - \frac{a^2}{r'^2}\mathbf{r}'\right\rvert},$$

它关于 $\mathbf{r} \leftrightarrow \mathbf{r}'$ 满足互易对称性 $G_D(\mathbf{r},\mathbf{r}') = G_D(\mathbf{r}',\mathbf{r})$；一旦求得 $G_D$，同一几何下**任意**自由电荷分布与**任意**球面电势分布的解都可一步积分得出。

## 小结

本章围绕 Laplace/Poisson 方程建立起静电边值问题的完整工具链：

- **结构性约束**：平均值定理 $\implies$ 极值原理 $\implies$ Earnshaw 定理（无源静电场无三维稳定平衡点）；Green 第一恒等式 $\implies$ Dirichlet/Neumann 唯一性定理（为"构造即真解"提供合法性保证）。
- **三种求解方法及其统一**：镜像法针对高对称导体边界（平面 $q' = -q$、球面 $r' = a^2/d, q' = -qa/d$）；分离变量法将偏微分方程化为正交函数系展开（直角坐标正弦/指数模、球坐标 $P_\ell(\cos\theta)$ 与 $Y_{\ell m}(\theta,\varphi)$）；边值 Green 函数 $G(\mathbf{r},\mathbf{r}')$ 将上述方法统一进线性叠加框架。
- **下游接口**：球谐函数与 Legendre 多项式直接通向第 3 章（多极展开与电介质）中一般电荷分布的远场展开，也与[量子力学书第 5 章](../../quantum-mechanics/docs/05-angular-momentum.md)角动量理论及[第 6 章](../../quantum-mechanics/docs/06-hydrogen-and-subshells.md)氢原子波函数无缝对接；Green 函数的思想将在第 14 章推广为含时的推迟 Green 函数。

## 自检问题

**1.** 考虑三维无源区的四极静电势 $\phi(x,y,z) = \alpha(x^2 + y^2 - 2z^2)$（$\alpha \gt 0$）。验证它满足 Laplace 方程，求原点平衡点处势能 $U = q\phi$（$q \gt 0$）的 Hessian 矩阵特征值，并结合 Earnshaw 定理说明：为何静态四极势无法三维束缚正电荷，而将 $\alpha$ 改为高频交变 $\alpha(t) = \alpha_0\cos(\omega t)$（Paul 阱）却可以？

<details markdown="1"><summary>点击显示答案</summary>

**（1）验证 Laplace 方程**：直接求二阶偏导得

$$\nabla^2\phi = \frac{\partial^2\phi}{\partial x^2} + \frac{\partial^2\phi}{\partial y^2} + \frac{\partial^2\phi}{\partial z^2} = 2\alpha + 2\alpha - 4\alpha = 0,$$

故 $\phi$ 在全空间均为调和函数。

**（2）平衡点与 Hessian 特征值**：$\nabla U = 2q\alpha(x, y, -2z)$，在原点 $(0,0,0)$ 处 $\nabla U = 0$。Hessian 矩阵为对角阵：

$$H = \operatorname{diag}(2q\alpha,\; 2q\alpha,\; -4q\alpha).$$

三个特征值为 $\lambda_x = \lambda_y = 2q\alpha \gt 0$ 与 $\lambda_z = -4q\alpha \lt 0$，满足 $\lambda_x + \lambda_y + \lambda_z = 0$。原点在 $xy$ 平面内为恢复势阱，但沿 $z$ 轴是倒扣势垒（鞍点），任何微小 $z$ 方向扰动都会导致电荷指数逃逸，无法三维稳定束缚——这正是 Earnshaw 定理的直接体现。

**（3）交变场为何绕开 Earnshaw 定理**：Earnshaw 定理仅适用于**静电场**。当 $\alpha(t) = \alpha_0\cos(\omega t)$ 时，粒子在高频交变非均匀场中做微振动，感受到的时间平均有质动力有效势正比于电场平方均值 $U_{\text{eff}} \propto \langle\lvert\mathbf{E}(\mathbf{r},t)\rvert^2\rangle \propto \alpha_0^2(x^2 + y^2 + 4z^2)$，该有效势满足 $\nabla^2 U_{\text{eff}} \gt 0$，在三个方向均为正定势阱，从而实现动态稳定束缚。

</details>

**2.** 半径为 $a$ 的**绝缘**导体球带固定总电荷 $Q$，在距球心 $d$（$d \gt a$）的 $z$ 轴上放置一点电荷 $q$。求球外电势 $\phi(r,\theta)$、导体球表面电势 $V_0$ 以及点电荷 $q$ 所受的力 $\mathbf{F}$。当导体球电中性（$Q = 0$）时，证明 $q$ 总是受到引力，并求出 $d \gg a$ 时的渐近力（与感应偶极子图像对比）。

<details markdown="1"><summary>点击显示答案</summary>

**（1）构造镜像电荷**：由第 4.2 节，位于 $r' = a^2/d$ 的镜像电荷 $q' = -qa/d$ 使球面 $r = a$ 电势为零，但总感应电荷为 $q' \ne Q$。在球心 $r = 0$ 处叠加第二个镜像电荷 $q'' = Q - q' = Q + qa/d$，不破坏球面等势性且使球内总镜像电荷等于 $Q$。由唯一性定理，球外（$r \ge a$）电势为：

$$\phi(r,\theta) = \frac{q}{\sqrt{r^2 + d^2 - 2rd\cos\theta}} - \frac{qa/d}{\sqrt{r^2 + a^4/d^2 - 2r(a^2/d)\cos\theta}} + \frac{Q + qa/d}{r}.$$

**（2）球面电势**：在 $r = a$ 处前两项严格相消，故球面为等势面，电势为 $V_0 = \phi(a,\theta) = \frac{q''}{a} = \frac{Q}{a} + \frac{q}{d}$（其中 $q/d$ 正是外电荷 $q$ 在球心处的电势，与平均值定理一致）。

**（3）点电荷受力**：$q$ 受到 $q''$ 与 $q'$ 的库仑力之和为：

$$F_z = \frac{q q''}{d^2} + \frac{q q'}{(d - a^2/d)^2} = \frac{qQ}{d^2} + \frac{q^2 a}{d^3} - \frac{q^2 a d}{(d^2 - a^2)^2} = \frac{qQ}{d^2} - \frac{q^2 a^3(2d^2 - a^2)}{d^3(d^2 - a^2)^2}.$$

**（4）中性球（$Q = 0$）与远场渐近**：当 $Q = 0$ 时，因 $d \gt a$ 有 $2d^2 - a^2 \gt 0$，故 $F_z = -\frac{q^2 a^3(2d^2 - a^2)}{d^3(d^2 - a^2)^2} \lt 0$，恒为引力。当 $d \gg a$ 时，$2d^2 - a^2 \approx 2d^2$、$(d^2 - a^2)^2 \approx d^4$，得：

$$F_z \approx -\frac{2q^2 a^3}{d^5}.$$

物理对比：$q$ 在球心处产生电场 $\mathbf{E}_0 = -(q/d^2)\hat{\mathbf{z}}$，由第 5.3 节知导体球感应出电偶极矩 $\mathbf{p} = a^3\mathbf{E}_0 = -(qa^3/d^2)\hat{\mathbf{z}}$；该偶极子在 $z = +d$ 处产生的电场为 $\mathbf{E}_p = 2\mathbf{p}/d^3 = -(2qa^3/d^5)\hat{\mathbf{z}}$，对 $q$ 的作用力 $q\mathbf{E}_p = -(2q^2 a^3/d^5)\hat{\mathbf{z}}$，完全吻合。

</details>

**3.** 两块接地导体半平面分别位于 $x = 0$（$y \ge 0$）与 $y = 0$（$x \ge 0$），在第一象限内 $(x_0, y_0, 0)$ 处放置一点电荷 $q$（$x_0 \gt 0, y_0 \gt 0$）。用镜像法写出第一象限内的电势，验证边界条件，并求点电荷 $q$ 所受静电力 $\mathbf{F} = (F_x, F_y, 0)$。

<details markdown="1"><summary>点击显示答案</summary>

**（1）镜像电荷配置**：先将 $q$ 关于 $x = 0$ 反射得 $(-x_0, y_0, 0)$ 处的 $-q$；再将这一对电荷整体关于 $y = 0$ 反射，在 $(x_0, -y_0, 0)$ 放 $-q$、在 $(-x_0, -y_0, 0)$ 放 $+q$。三个镜像电荷均在第一象限之外，第一象限（$x \gt 0, y \gt 0$）电势为：

$$\phi(x,y,z) = \frac{q}{\sqrt{(x-x_0)^2+(y-y_0)^2+z^2}} - \frac{q}{\sqrt{(x+x_0)^2+(y-y_0)^2+z^2}} - \frac{q}{\sqrt{(x-x_0)^2+(y+y_0)^2+z^2}} + \frac{q}{\sqrt{(x+x_0)^2+(y+y_0)^2+z^2}}.$$

**（2）边界条件验证**：在 $x = 0$ 上 $(x-x_0)^2 = (x+x_0)^2 = x_0^2$，第 1、2 项相消且第 3、4 项相消，故 $\phi(0,y,z) = 0$；同理在 $y = 0$ 上第 1、3 项与第 2、4 项分别相消，故 $\phi(x,0,z) = 0$；无穷远处 $\phi \to 0$，且第一象限内仅在 $(x_0,y_0,0)$ 处有点源 $q$。由第一唯一性定理，此式即唯一真解。

**（3）点电荷受力**：三个镜像电荷到 $(x_0, y_0, 0)$ 的位移矢量分别为 $(2x_0, 0, 0)$、$(0, 2y_0, 0)$、$(2x_0, 2y_0, 0)$，对应距离分别为 $2x_0$、$2y_0$、$2\sqrt{x_0^2+y_0^2}$。叠加库仑力得：

$$F_x = -\frac{q^2}{4}\left[\frac{1}{x_0^2} - \frac{x_0}{(x_0^2+y_0^2)^{3/2}}\right], \qquad F_y = -\frac{q^2}{4}\left[\frac{1}{y_0^2} - \frac{y_0}{(x_0^2+y_0^2)^{3/2}}\right].$$

检验：当 $y_0 \to \infty$ 时，$F_x \to -q^2/(4x_0^2)$、$F_y \to 0$，精确退化为单块接地平面情形。

</details>

**4.** 半径为 $a$ 的空心球壳上指定电势为 $\phi(a,\theta) = V_0\cos^2\theta$，球内（$r \lt a$）与球外（$r \gt a$）均无自由电荷。用球坐标分离变量法求球内外的电势 $\phi(r,\theta)$，以及球壳表面上的面电荷密度 $\sigma(\theta)$ 与总电荷 $Q$。

<details markdown="1"><summary>点击显示答案</summary>

**（1）按 Legendre 多项式分解边界电势**：由 $P_0(x) = 1$ 与 $P_2(x) = \frac{1}{2}(3x^2 - 1)$ 反解得 $x^2 = \frac{1}{3}P_0(x) + \frac{2}{3}P_2(x)$，故

$$\phi(a,\theta) = \frac{V_0}{3}P_0(\cos\theta) + \frac{2V_0}{3}P_2(\cos\theta).$$

**（2）球内与球外电势**：球内（$r \le a$）须在原点有限，取 $B_\ell = 0$，匹配 $r = a$ 处各 $\ell$ 系数得 $A_0 = V_0/3$、$A_2 = 2V_0/(3a^2)$；球外（$r \ge a$）须在无穷远趋于零，取 $A_\ell = 0$，匹配得 $B_0 = V_0 a/3$、$B_2 = 2V_0 a^3/3$（其余系数为零）：

$$\phi_{\text{in}}(r,\theta) = \frac{V_0}{3} + \frac{2V_0}{3}\left(\frac{r}{a}\right)^2 P_2(\cos\theta), \qquad \phi_{\text{out}}(r,\theta) = \frac{V_0}{3}\frac{a}{r} + \frac{2V_0}{3}\left(\frac{a}{r}\right)^3 P_2(\cos\theta).$$

**（3）面电荷密度与总电荷**：由法向电场跃变 $E_{r,\text{out}} - E_{r,\text{in}} = 4\pi\sigma$ 及 $E_r = -\partial\phi/\partial r$，计算两侧径向导数：

$$\left.\frac{\partial\phi_{\text{in}}}{\partial r}\right|_{r=a} = \frac{4V_0}{3a}P_2(\cos\theta), \qquad \left.\frac{\partial\phi_{\text{out}}}{\partial r}\right|_{r=a} = -\frac{V_0}{3a} - \frac{2V_0}{a}P_2(\cos\theta).$$

代入 $\sigma(\theta) = \frac{1}{4\pi}\left(\left.\frac{\partial\phi_{\text{in}}}{\partial r}\right|_{r=a} - \left.\frac{\partial\phi_{\text{out}}}{\partial r}\right|_{r=a}\right)$ 得：

$$\sigma(\theta) = \frac{V_0}{12\pi a}\left[1 + 10P_2(\cos\theta)\right] = \frac{V_0}{12\pi a}\left(15\cos^2\theta - 4\right).$$

因 $\int_0^\pi P_2(\cos\theta)\sin\theta\,d\theta = 0$，球壳总电荷仅来自 $\ell = 0$ 项：$Q = 4\pi a^2 \cdot \frac{V_0}{12\pi a} = \frac{aV_0}{3}$，与球外电势的单极项 $Q/r = \frac{aV_0}{3r}$ 完全一致。

</details>

**5.** 由第 4.1 节的平板镜像法写出上半空间（$z \gt 0$）的 Dirichlet Green 函数 $G_D(\mathbf{r},\mathbf{r}')$，利用第 6.2 节的 Green 积分公式求出：当 $z = 0$ 平面给定任意电势 $\phi(x',y',0) = V_0(x',y')$ 且上半空间无电荷时，$\phi(x,y,z)$ 的积分表达式；并验证当 $V_0(x',y') \equiv V_0$ 为常数时该积分确给出 $\phi(x,y,z) = V_0$。

<details markdown="1"><summary>点击显示答案</summary>

**（1）写出 $G_D(\mathbf{r},\mathbf{r}')$**：单位正电荷置于 $\mathbf{r}=(x,y,z)$（$z \gt 0$），镜像电荷 $-1$ 置于 $(x,y,-z)$，故

$$G_D(\mathbf{r},\mathbf{r}') = \frac{1}{\sqrt{(x-x')^2 + (y-y')^2 + (z-z')^2}} - \frac{1}{\sqrt{(x-x')^2 + (y-y')^2 + (z+z')^2}}.$$

显然 $G_D\rvert_{z'=0} = 0$，且在 $z' \gt 0$ 内满足 $\nabla'^2 G_D = -4\pi\delta^{(3)}(\mathbf{r}-\mathbf{r}')$。

**（2）计算边界法向导数**：上半空间 $V = \{z' \gt 0\}$ 在边界面 $z' = 0$ 上的**外法向**为 $\hat{\mathbf{n}}' = -\hat{\mathbf{z}}'$，故 $\frac{\partial}{\partial n'} = -\frac{\partial}{\partial z'}$。先对 $z'$ 求偏导：

$$\frac{\partial G_D}{\partial z'} = \frac{z - z'}{\left[(x-x')^2 + (y-y')^2 + (z-z')^2\right]^{3/2}} + \frac{z + z'}{\left[(x-x')^2 + (y-y')^2 + (z+z')^2\right]^{3/2}},$$

在 $z' = 0$ 处求值并取负号得：

$$\left.\frac{\partial G_D}{\partial n'}\right|_{z'=0} = -\left.\frac{\partial G_D}{\partial z'}\right|_{z'=0} = -\frac{2z}{\left[(x-x')^2 + (y-y')^2 + z^2\right]^{3/2}}.$$

**（3）代入 Dirichlet 积分公式**：无穷远半球面处 $G_D \sim O(r'^{-2})$ 贡献为零，由 $\phi(\mathbf{r}) = -\frac{1}{4\pi}\oint_{\partial V} \phi(\mathbf{r}')\frac{\partial G_D}{\partial n'}\,dS'$（$\rho = 0$）得半空间 Poisson 积分公式：

$$\phi(x,y,z) = \frac{z}{2\pi}\iint_{\mathbb{R}^2} \frac{V_0(x',y')}{\left[(x-x')^2 + (y-y')^2 + z^2\right]^{3/2}}\,dx'\,dy'.$$

**（4）常电势验证**：设 $V_0(x',y') \equiv V_0$，以 $(x,y)$ 为中心引入平面极坐标 $\rho^2 = (x-x')^2 + (y-y')^2$，$dx'\,dy' = \rho\,d\rho\,d\varphi$：

$$\phi(x,y,z) = \frac{z V_0}{2\pi}\int_0^{2\pi} d\varphi\int_0^\infty \frac{\rho\,d\rho}{(\rho^2 + z^2)^{3/2}} = z V_0\left[-\frac{1}{\sqrt{\rho^2 + z^2}}\right]_0^\infty = z V_0 \cdot \frac{1}{z} = V_0.$$

积分核 $\frac{z}{2\pi(\rho^2+z^2)^{3/2}}$ 恰好构成归一化的平滑权函数（且 $z \to 0^+$ 时趋于二维 $\delta$ 函数）。

</details>

## 参考

- David J. Griffiths, *Introduction to Electrodynamics* (4th ed.), Chapter 3（§3.1 Laplace 方程与唯一性定理、§3.2 镜像法、§3.3 分离变量法；注意原书采用 SI 制，系数转换见[第 16 章](16-units-conversion-appendix.md)）。
- John David Jackson, *Classical Electrodynamics* (3rd ed.), Chapter 1（§1.8–1.10 Green 恒等式与边值 Green 函数）、Chapter 2（镜像法与球面边值问题）、Chapter 3（球坐标分离变量、Legendre 多项式与球谐函数）。
- L. D. Landau & E. M. Lifshitz, *Course of Theoretical Physics, Vol. 8: Electrodynamics of Continuous Media*, §2–3（导体静电学与镜像法）；*Vol. 2: The Classical Theory of Fields*, §40–41（静电场基本方程）。
- 本仓库相关笔记：上游[第 1 章：库仑定律与电场](01-coulomb-law-electric-field.md)；下游[量子力学书第 5 章：角动量](../../quantum-mechanics/docs/05-angular-momentum.md)与[第 6 章：氢原子](../../quantum-mechanics/docs/06-hydrogen-and-subshells.md)。
