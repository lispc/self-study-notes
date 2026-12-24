# 库仑定律与电场：从平方反比律到静电场方程

> **路线图位置**：电动力学 · 第 1 部分（静电与静磁）· 第 1 章  
> **前置知识**：多元微积分与矢量分析（梯度、散度、旋度、Gauss 散度定理、Stokes 定理）、大学普通物理电磁学、[理论力学：牛顿力学回顾](../../classical-mechanics/docs/01-newtonian-mechanics-review.md)  
> **学习目标**：掌握高斯制下库仑定律与静电场的叠加表述；通过立体角与三维 Dirac $\delta$ 函数将平方反比定律改写为局域方程 $\nabla\cdot\mathbf{E}=4\pi\rho$；厘清静电场无旋性 $\nabla\times\mathbf{E}=\mathbf{0}$ 的拓扑前提与静电势 $\phi$ 的引入；推导 Poisson/Laplace 方程及跨面电荷的边值跃变条件；从组装功推出静电能的场表达，并识别点电荷自能发散所暴露的经典理论边界。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。

## 1. 一句话总结

**静电学的全部内容，本质上是将“三维空间中的平方反比力”与“线性叠加原理”这两条实验规律，借助局域物理量“电场 $\mathbf{E}$”和奇异广义函数 $\delta^3(\mathbf{r})$，改写为一对等价的局域偏微分方程 $\nabla\cdot\mathbf{E}=4\pi\rho$ 与 $\nabla\times\mathbf{E}=\mathbf{0}$（即单标量 Poisson 方程 $\nabla^2\phi=-4\pi\rho$）；而将静电能改写为场能密度 $E^2/(8\pi)$ 的全空间积分时，点电荷模型的紫外自能发散早已埋下了经典电动力学在短距离失效的伏笔。**

## 2. 从超距作用到场：高斯制与库仑定律

### 2.1 高斯制（CGS-Gaussian）的构造逻辑

与 SI 制额外引入独立电学量纲“安培”并携带 $\varepsilon_0, \mu_0$ 不同，高斯制直接建立在力学 CGS 单位（$\mathrm{cm}, \mathrm{g}, \mathrm{s}$；力为 $\mathrm{dyn}=\mathrm{g\cdot cm/s^2}$，能量为 $\mathrm{erg}=\mathrm{dyn\cdot cm}$）之上，通过将真空中静电力比例系数设为无量纲常数 $1$ 来定义电荷单位（静电单位 $\mathrm{esu}$ 或 $\mathrm{statC}$）：

$$\boxed{\mathbf{F}_{12} = \frac{q_1 q_2}{\lvert\mathbf{r}_1 - \mathbf{r}_2\rvert^2}\hat{\mathbf{r}}_{12}, \qquad \hat{\mathbf{r}}_{12} = \frac{\mathbf{r}_1 - \mathbf{r}_2}{\lvert\mathbf{r}_1 - \mathbf{r}_2\rvert}}$$

其中 $\mathbf{F}_{12}$ 是位于 $\mathbf{r}_2$ 的静止点电荷 $q_2$ 作用在位于 $\mathbf{r}_1$ 的静止点电荷 $q_1$ 上的力。由此立得电荷与电场的力学量纲：

$$[q] = M^{1/2} L^{3/2} T^{-1}, \qquad [\mathbf{E}] = \frac{[\mathbf{F}]}{[q]} = M^{1/2} L^{-1/2} T^{-1}$$

高斯制的结构优势将在静磁学与狭义相对论中全面展现：电场 $\mathbf{E}$ 与磁场 $\mathbf{B}$ 具有**完全相同的量纲**，真空光速 $c$ 仅透明地出现在时间导数或速度比 $v/c$ 处，Maxwell 方程组的洛伦兹对称性不被 $\varepsilon_0, \mu_0$ 遮蔽。本章常用公式与 SI 制对照如下（完整换算见附录[第 16 章](16-units-conversion-appendix.md)）：

| 物理规律 | 高斯制（本书主线） | SI 制 |
| :--- | :--- | :--- |
| 库仑定律 | $\mathbf{F} = \frac{q_1 q_2}{r^2}\hat{\mathbf{r}}$ | $\mathbf{F} = \frac{1}{4\pi\varepsilon_0}\frac{q_1 q_2}{r^2}\hat{\mathbf{r}}$ |
| 连续电荷的电场 | $\mathbf{E}(\mathbf{r}) = \int \rho(\mathbf{r}')\frac{\mathbf{r}-\mathbf{r}'}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3}\,\mathrm{d}^3 r'$ | $\mathbf{E}(\mathbf{r}) = \frac{1}{4\pi\varepsilon_0}\int \rho(\mathbf{r}')\frac{\mathbf{r}-\mathbf{r}'}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3}\,\mathrm{d}^3 r'$ |
| Gauss 定理（微分） | $\nabla\cdot\mathbf{E} = 4\pi\rho$ | $\nabla\cdot\mathbf{E} = \rho/\varepsilon_0$ |
| Poisson 方程 | $\nabla^2\phi = -4\pi\rho$ | $\nabla^2\phi = -\rho/\varepsilon_0$ |
| 静电场能量密度 | $u_E = \frac{1}{8\pi} E^2$ | $u_E = \frac{1}{2}\varepsilon_0 E^2$ |

### 2.2 叠加原理与“场”的引入

要将两体库仑定律推广到任意电荷体系，必须引入第二条独立实验公理——**线性叠加原理**：$N$ 个静止源电荷 $q_1, \dots, q_N$ 对试探电荷 $q_0$（位于 $\mathbf{r}$）的总静电力，等于各源电荷单独作用力的矢量和，无三体或多体附加项：

$$\mathbf{F}(\mathbf{r}) = q_0 \sum_{i=1}^N q_i \frac{\mathbf{r} - \mathbf{r}_i}{\lvert\mathbf{r} - \mathbf{r}_i\rvert^3}$$

在经典电动力学中，叠加原理对应真空场方程的线性性（仅在 QED 极强场 $E \sim m_e^2 c^3/(e\hbar)$ 下，虚电子-正电子对真空极化才会诱导出微弱非线性）。剥离试探电荷 $q_0$（操作上取 $q_0 \to 0$ 以免扰动源分布），即定义仅依赖源电荷的**电场** $\mathbf{E}(\mathbf{r}) \equiv \lim_{q_0 \to 0}\mathbf{F}(\mathbf{r})/q_0$。在宏观尺度下将离散电荷平滑为体电荷密度 $\rho(\mathbf{r}')$（以及奇异极限下的面密度 $\sigma$、线密度 $\lambda$），求和化为积分：

$$\boxed{\mathbf{E}(\mathbf{r}) = \int_V \rho(\mathbf{r}')\frac{\mathbf{r} - \mathbf{r}'}{\lvert\mathbf{r} - \mathbf{r}'\rvert^3}\,\mathrm{d}^3 r'}$$

引入 $\mathbf{E}(\mathbf{r})$ 完成了从牛顿式**超距作用**向法拉第–麦克斯韦**局域场论**的范式跃迁：源电荷激发空间中的场，场在试探电荷所处的同一点局域施力 $\mathbf{F}=q_0\mathbf{E}(\mathbf{r})$。在静电学中这看似只是记账技巧；一旦电荷加速运动，电磁扰动只能以有限光速 $c$ 传播，场便显现为携带能量、动量与独立动力学自由度的物理实体。

## 3. 立体角、Dirac $\delta$ 函数与 Gauss 定理

库仑积分是**非局域**的，对一般几何极难直接求积。将平方反比律转化为局域微分方程的关键，在于立体角与三维 Dirac $\delta$ 函数。

### 3.1 立体角与单点电荷的电通量

考虑原点处的点电荷 $q$（$\mathbf{E} = q\hat{\mathbf{r}}/r^2$）与任意不经过原点的封闭可定向曲面 $S$（外法向面元 $\mathrm{d}\mathbf{a}=\hat{\mathbf{n}}\,\mathrm{d}a$）。面元对原点张的**有向立体角**为 $\mathrm{d}\Omega = \frac{\hat{\mathbf{r}}\cdot\mathrm{d}\mathbf{a}}{r^2} = \frac{\cos\theta\,\mathrm{d}a}{r^2}$。**三维面积元的 $r^2$ 增长与库仑场的 $1/r^2$ 衰减精确抵消**，使通量贡献只取决于立体角，而与曲面距原点的远近和形状无关：

- **原点在 $S$ 内部**：从原点发出的任意射线穿出 $S$ 奇数次，折返的穿入与穿出成对抵消，净立体角覆盖整个单位球面，总和为 $4\pi$；
- **原点在 $S$ 外部**：任意与 $S$ 相交的射线穿入与穿出偶数次，正负立体角两两抵消，净贡献为 $0$。

由此得精确几何恒等式：

$$\oint_S \frac{\hat{\mathbf{r}}\cdot\mathrm{d}\mathbf{a}}{r^2} = \begin{cases} 4\pi, & \text{原点在 } S \text{ 内部}, \\ 0, & \text{原点在 } S \text{ 外部}. \end{cases}$$

若平方反比律的指数偏离 $2$（如含屏蔽质量的 Yukawa 势），通量就会依赖曲面大小与形状，Gauss 定理随之失效——这正是检验光子静止质量上限的精密实验基础。

### 3.2 三维 Dirac $\delta$ 函数的几何化身

对 $\hat{\mathbf{r}}/r^2$ 在 $r \gt 0$ 处用球坐标直接求散度，得 $\nabla\cdot(\hat{\mathbf{r}}/r^2) = \frac{1}{r^2}\frac{\partial}{\partial r}(r^2\cdot r^{-2}) = 0$。这与 Gauss 散度定理给出球面通量 $4\pi$ 形成表面悖论：症结在于原点 $r=0$ 处场发散，普通求导失效。为此引入光滑**正则化矢量场**（截断参数 $\epsilon \gt 0$）：

$$\mathbf{v}_\epsilon(\mathbf{r}) = \frac{\mathbf{r}}{(r^2 + \epsilon^2)^{3/2}} \quad \Longrightarrow \quad \nabla\cdot\mathbf{v}_\epsilon(\mathbf{r}) = \frac{3}{(r^2+\epsilon^2)^{3/2}} - \frac{3r^2}{(r^2+\epsilon^2)^{5/2}} = \frac{3\epsilon^2}{(r^2+\epsilon^2)^{5/2}}$$

当 $\epsilon \to 0^+$ 时，$\nabla\cdot\mathbf{v}_\epsilon$ 在一切 $r \gt 0$ 处趋于 $0$，在 $r=0$ 处飙升至 $3/\epsilon^3 \to +\infty$，而全空间积分与 $\epsilon$ 无关（令 $r = \epsilon\tan\alpha$）：

$$\int_{\mathbb{R}^3} \frac{3\epsilon^2}{(r^2+\epsilon^2)^{5/2}}\,\mathrm{d}^3 r = 4\pi \int_0^\infty \frac{3\epsilon^2 r^2}{(r^2+\epsilon^2)^{5/2}}\,\mathrm{d}r = 12\pi \int_0^{\pi/2} \sin^2\alpha\cos\alpha\,\mathrm{d}\alpha = 4\pi$$

这正是三维 Dirac $\delta$ 函数的分布定义！在广义函数意义下（平移源点至 $\mathbf{r}'$，并结合 $\frac{\mathbf{r}-\mathbf{r}'}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3} = -\nabla\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}$）：

$$\boxed{\nabla\cdot\left(\frac{\hat{\mathbf{r}}}{r^2}\right) = 4\pi\delta^3(\mathbf{r})}, \qquad \boxed{\nabla^2\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right) = -4\pi\delta^3(\mathbf{r}-\mathbf{r}')}$$

后一式表明 $\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}$ 正是三维自由空间 Poisson 方程的基本解（Green 函数），是第 2 章求解边值问题的核心工具。

### 3.3 Gauss 定理的微分形式与积分形式

对连续分布电场公式直接取散度（$\nabla$ 仅作用于场点 $\mathbf{r}$，可直接移入积分号内）：

$$\nabla\cdot\mathbf{E}(\mathbf{r}) = \int \rho(\mathbf{r}')\,\nabla\cdot\left(\frac{\mathbf{r}-\mathbf{r}'}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3}\right)\mathrm{d}^3 r' = 4\pi\int \rho(\mathbf{r}')\delta^3(\mathbf{r}-\mathbf{r}')\,\mathrm{d}^3 r' = 4\pi\rho(\mathbf{r})$$

对其在任意体积 $V$ 积分并应用 Gauss 散度定理，即得 **Gauss 定理**的微分与积分形式（$Q_{\text{enc}} = \int_V \rho\,\mathrm{d}^3 r$）：

$$\boxed{\nabla\cdot\mathbf{E} = 4\pi\rho}, \qquad \boxed{\oint_{\partial V} \mathbf{E}\cdot\mathrm{d}\mathbf{a} = 4\pi Q_{\text{enc}}}$$

须注意两点：(1) 积分形式对任意电荷分布永远成立，但仅在球、无限长柱、无限大平面等高对称性下能直接反解 $\mathbf{E}$；(2) 微分形式完全**局域**，因而当电荷运动导致库仑定律因推迟效应失效时，$\nabla\cdot\mathbf{E}=4\pi\rho$ 仍原封不动地作为第一条 Maxwell 方程成立。

## 4. 静电场的无旋性、拓扑前提与标量静电势

### 4.1 无旋性与静电场方程的完备性

由 $\frac{\mathbf{r}-\mathbf{r}'}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3} = -\nabla\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)$，静电场本身可写为某标量函数的负梯度。利用 $\nabla\times(\nabla f) \equiv \mathbf{0}$（对奇点用正则化 $(r^2+\epsilon^2)^{-1/2}$ 先求旋度再取 $\epsilon\to 0^+$，旋度处处严格为零，不残存 $\delta$ 奇点），立刻得到静电场的无旋性及其环路积分形式：

$$\boxed{\nabla\times\mathbf{E} = \mathbf{0}}, \qquad \boxed{\oint_C \mathbf{E}\cdot\mathrm{d}\mathbf{l} = 0}$$

物理上这体现了库仑有心力的保守性。由矢量分析的 **Helmholtz 分解定理**，若三维矢量场在全空间的散度与旋度均给定且无穷远充分快衰减，则该场被**唯一确定**。因此 $\{\nabla\cdot\mathbf{E}=4\pi\rho,\, \nabla\times\mathbf{E}=\mathbf{0}\}$ 加上无穷远边界条件，与“库仑定律 + 叠加原理”完全等价。进入时变场后，Faraday 定律（第 6 章）将把无旋条件修正为 $\nabla\times\mathbf{E} = -\frac{1}{c}\frac{\partial\mathbf{B}}{\partial t}$。

### 4.2 “旋度为零”的拓扑含义

一个关键数学辨析是：若区域 $\Omega \subset \mathbb{R}^3$ 内处处满足 $\nabla\times\mathbf{F}=\mathbf{0}$，是否必然存在全局单值标量势 $\phi$ 使 $\mathbf{F}=-\nabla\phi$？答案取决于 $\Omega$ 的**拓扑连通性**（Poincaré 引理）：

- **单连通区域**（$\Omega$ 内任意闭合回路均可不离开 $\Omega$ 而连续缩为一点）：任意回路 $C$ 必可张成全在 $\Omega$ 内的曲面 $S$，由 Stokes 定理 $\oint_C \mathbf{F}\cdot\mathrm{d}\mathbf{l} = \iint_S (\nabla\times\mathbf{F})\cdot\mathrm{d}\mathbf{a} = 0$，路径无关性成立，全局单值势 $\phi$ 必存在。
- **非单连通区域**（存在“洞”或被挖去的轴线）：$\nabla\times\mathbf{F}=\mathbf{0}$ **不能**保证环流为零。经典反例是 $\Omega = \mathbb{R}^3\setminus\{z\text{ 轴}\}$ 上的涡旋场 $\mathbf{F} = \frac{-y\hat{\mathbf{x}}+x\hat{\mathbf{y}}}{x^2+y^2} = \frac{\hat{\boldsymbol{\varphi}}}{s}$：它在 $\Omega$ 内处处无旋，但绕 $z$ 轴一周的环流为 $\oint \mathbf{F}\cdot\mathrm{d}\mathbf{l} = 2\pi \neq 0$，其“势” $\varphi$ 每绕一圈跳变 $2\pi$，不是单值函数。

静电场由全空间库仑积分给出，即便在有洞区域环流仍为零；但上述拓扑机制将在第 4 章（长直载流导线外静磁场）、第 6 章（长螺线管外感生电场）与量子力学 **Aharonov–Bohm 效应**中成为核心物理。

### 4.3 标量静电势与参考零点

由路径无关性，选定固定参考点 $\mathbf{r}_0$ 定义**标量静电势**：

$$\phi(\mathbf{r}) \equiv -\int_{\mathbf{r}_0}^{\mathbf{r}} \mathbf{E}(\mathbf{r}')\cdot\mathrm{d}\mathbf{l}' \quad \Longleftrightarrow \quad \boxed{\mathbf{E}(\mathbf{r}) = -\nabla\phi(\mathbf{r})}$$

对局域分布电荷，取 $\mathbf{r}_0 \to \infty$ 且 $\phi(\infty)=0$，从库仑定律积分得：

$$\boxed{\phi(\mathbf{r}) = \int \frac{\rho(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3 r'}$$

两点注意：(1) 对无限长线电荷或无限大面电荷，上述积分在无穷远发散，必须改取有限参考点 $\mathbf{r}_0$（如线电荷取 $s_0=a$ 得 $\phi(s)=-2\lambda\ln(s/a)$）；(2) $\phi \to \phi + C$（加任意常数）不改变 $\mathbf{E}$，这是完整电动力学局部**规范自由**（第 4、12 章）的静态雏形。

## 5. Poisson 方程、Laplace 方程与界面边值条件

### 5.1 Poisson 方程与 Laplace 方程

将 $\mathbf{E}=-\nabla\phi$ 代入 $\nabla\cdot\mathbf{E}=4\pi\rho$，三个分量的矢量方程组凝练为单个二阶线性标量偏微分方程——**Poisson 方程**；在无电荷区（$\rho=0$）退化为 **Laplace 方程**：

$$\boxed{\nabla^2\phi = -4\pi\rho} \quad (\text{Poisson 方程}), \qquad \boxed{\nabla^2\phi = 0} \quad (\text{Laplace 方程})$$

Laplace 方程的解（**调和函数**）满足**平均值定理**（球心电势等于无源区内任意同心球面上电势的平均值），由此推出**极值原理**：无电荷区域内部不存在电势的严格极大或极小值。物理上直接导出 **Earnshaw 定理**——纯静电场中不存在自由点电荷的稳定平衡点（稳定平衡要求三维势能极小值，与 $\nabla^2\phi=0$ 矛盾）。当导体边界上的电荷分布事先未知时，求解 Poisson/Laplace 边值问题（第 2 章）成为核心手段。

### 5.2 跨面电荷层的跃变条件

设光滑曲面 $S$ 携带面电荷密度 $\sigma(\mathbf{r})$，单位法矢量 $\hat{\mathbf{n}}$ 从区域 $2$ 指向区域 $1$。

1. **法向跃变**：跨 $S$ 取底面积 $\Delta A$、高 $h \to 0$ 的极扁平圆柱 Gauss 盒，侧面通量按 $O(h)\to 0$，上下底面通量等于盒内电荷 $4\pi\sigma\Delta A$：
   $$\boxed{E_{1\perp} - E_{2\perp} = 4\pi\sigma} \quad \Longleftrightarrow \quad \frac{\partial\phi_1}{\partial n} - \frac{\partial\phi_2}{\partial n} = -4\pi\sigma$$
2. **切向连续**：在垂直于 $S$ 的平面内取跨界面的极窄矩形回路（平行边长 $\Delta l$，垂直边高 $h\to 0$），由 $\oint\mathbf{E}\cdot\mathrm{d}\mathbf{l}=0$ 且短边积分按 $O(h)\to 0$ 得：
   $$\boxed{\mathbf{E}_{1\parallel} - \mathbf{E}_{2\parallel} = \mathbf{0}} \quad (\text{即 } \hat{\mathbf{n}}\times(\mathbf{E}_1-\mathbf{E}_2)=\mathbf{0})$$
3. **电势连续与矢量合写**：跨厚度 $h\to 0$ 积分 $\phi_1-\phi_2 = -\int_2^1 \mathbf{E}\cdot\mathrm{d}\mathbf{l}$，因单层电荷两侧 $\mathbf{E}$ 有限（无 $\delta$ 奇性），故 $\phi_1 = \phi_2$（唯有第 3 章的电偶极层才会使 $\phi$ 跳变）。法向与切向条件合写为：
   $$\boxed{\mathbf{E}_1 - \mathbf{E}_2 = 4\pi\sigma\hat{\mathbf{n}}}$$

**面电荷自身受力**：将一小块面元 $\sigma\,\mathrm{d}a$ 与其余电荷分开，面元自身在两侧产生对称反向场 $\pm 2\pi\sigma\hat{\mathbf{n}}$（对自身合力为零），故其余电荷在面元处产生的有效外场恰为两侧电场的平均值 $\mathbf{E}_{\text{avg}} = \frac{1}{2}(\mathbf{E}_1+\mathbf{E}_2)$，单位面积受力为 $\mathbf{f} = \sigma\mathbf{E}_{\text{avg}}$。对静电平衡导体表面（$\mathbf{E}_2=\mathbf{0}, \mathbf{E}_1=4\pi\sigma\hat{\mathbf{n}}$），向外静电压强为 $P = \frac{1}{2}\sigma E_1 = 2\pi\sigma^2 = \frac{E_1^2}{8\pi}$。

## 6. 静电能、场能量密度与点电荷自能发散

### 6.1 离散点电荷系统的组装功

将 $N$ 个点电荷 $q_1, \dots, q_N$ 从无穷远逐个缓慢移至 $\mathbf{r}_1, \dots, \mathbf{r}_N$：移入 $q_1$ 做功 $W_1=0$，移入 $q_k$ 需对抗前 $k-1$ 个电荷做功 $W_k = q_k\sum_{j \lt k}\frac{q_j}{r_{jk}}$（$r_{ij}\equiv\lvert\mathbf{r}_i-\mathbf{r}_j\rvert$）。利用对称性 $r_{ij}=r_{ji}$ 改写为所有有序对 $(i\neq j)$ 求和：

$$\boxed{W = \sum_{k=1}^N \sum_{j \lt k} \frac{q_j q_k}{r_{jk}} = \frac{1}{2}\sum_{i=1}^N \sum_{\substack{j=1 \\ j \neq i}}^N \frac{q_i q_j}{r_{ij}} = \frac{1}{2}\sum_{i=1}^N q_i \phi_i(\mathbf{r}_i)}$$

其中 $\phi_i(\mathbf{r}_i) = \sum_{j\neq i}\frac{q_j}{r_{ij}}$ 仅是**其余电荷**在 $\mathbf{r}_i$ 处的电势，不含 $q_i$ 自身。

### 6.2 连续电荷分布与场的能量密度

对处处有限的连续分布 $\rho(\mathbf{r})$，微小体元 $\Delta V_i$ 自身相互作用能按 $(\Delta q_i)^2/(\Delta V_i)^{1/3}\propto(\Delta V_i)^{5/3}$ 衰减，全空间求和按 $(\Delta V)^{2/3}\to 0$ 消失，故可直接写成 $W = \frac{1}{2}\int_V \rho\phi\,\mathrm{d}^3 r$。代入 $\rho = \frac{1}{4\pi}\nabla\cdot\mathbf{E}$ 并利用恒等式 $\nabla\cdot(\phi\mathbf{E}) = \phi(\nabla\cdot\mathbf{E}) - E^2$：

$$W = \frac{1}{8\pi}\int_V (\nabla\cdot\mathbf{E})\phi\,\mathrm{d}^3 r = \frac{1}{8\pi}\int_V E^2\,\mathrm{d}^3 r + \frac{1}{8\pi}\oint_{\partial V} \phi\mathbf{E}\cdot\mathrm{d}\mathbf{a}$$

取 $V$ 为半径 $R \to \infty$ 的大球，对局域源有 $\phi\sim R^{-1}$、$E\sim R^{-2}$、面积 $\sim R^2$，边界面积分按 $O(R^{-1})\to 0$ 消失，得**场能公式**：

$$\boxed{W = \frac{1}{8\pi}\int_{\mathbb{R}^3} E^2\,\mathrm{d}^3 r}, \qquad \boxed{u_E(\mathbf{r}) = \frac{E^2(\mathbf{r})}{8\pi}}$$

这一改写完成了能量观的根本跃迁：能量不再“附着在电荷上”，而是以密度 $u_E=E^2/(8\pi)$ 存储在电场占据的全部空间中。在静电学里两种表达等价；但到第 7 章（Poynting 定理），真空中传播的电磁波在 $\rho=0$ 处真实输运能量，彻底证实了场能量密度的物理实在性。

### 6.3 点电荷的自能发散：经典电动力学的早期警报

场能公式 $W = \frac{1}{8\pi}\int E^2\,\mathrm{d}^3 r \ge 0$ 永远非负，而离散组装功 $\frac{1}{2}\sum_{i\neq j}\frac{q_i q_j}{r_{ij}}$ 对异号电荷（$q_1 q_2 \lt 0$）却可为负！将双电荷总场 $\mathbf{E}=\mathbf{E}_1+\mathbf{E}_2$ 代入场能积分即揭开谜底：

$$\frac{1}{8\pi}\int_{\mathbb{R}^3} (\mathbf{E}_1 + \mathbf{E}_2)^2\,\mathrm{d}^3 r = \underbrace{\frac{1}{8\pi}\int_{\mathbb{R}^3} E_1^2\,\mathrm{d}^3 r}_{W_{\text{self},1}} + \underbrace{\frac{1}{8\pi}\int_{\mathbb{R}^3} E_2^2\,\mathrm{d}^3 r}_{W_{\text{self},2}} + \underbrace{\frac{1}{4\pi}\int_{\mathbb{R}^3} \mathbf{E}_1\cdot\mathbf{E}_2\,\mathrm{d}^3 r}_{W_{\text{int}} = q_1 q_2 / r_{12}}$$

交叉项精确还原了可正可负的相互作用能 $q_1 q_2/r_{12}$（见自检问题 5），而离散公式省略了把每个点电荷自身聚拢起来所需的**自能** $W_{\text{self},i}$。对单个点电荷 $q$（$E=q/r^2$），自能遭遇经典场论首次**紫外（短距离）发散**：

$$W_{\text{self}} = \frac{1}{8\pi}\int_0^\infty \left(\frac{q}{r^2}\right)^2 4\pi r^2\,\mathrm{d}r = \frac{q^2}{2}\int_0^\infty \frac{\mathrm{d}r}{r^2} = +\infty$$

将点电荷正则化为半径 $a$ 的带电球壳得 $W_{\text{self}} = \frac{q^2}{2a}$；令其等于电子静能 $m_e c^2$ 即定义**经典电子半径** $r_e \equiv \frac{e^2}{m_e c^2} \approx 2.82\times 10^{-13}\,\mathrm{cm}$。静电学里扔掉与位置无关的无穷大常数 $W_{\text{self}}$ 看似无害，但一旦电荷加速辐射，自场反作用（第 15 章辐射阻尼）将直接撞上此 $r\to 0$ 奇异性，引发失控解与预加速等因果律危机；最终唯有借助量子电动力学（QED，见 [QFT 书第 4 阶段](../../qft-sm/README.md)）的**质量重整化**方能自洽化解。

## 小结

本章在高斯制下将静电学归结为四层闭环结构：
1. **积分源-场关系**：库仑定律与叠加原理给出 $\mathbf{E}(\mathbf{r}) = \int \rho(\mathbf{r}')\frac{\mathbf{r}-\mathbf{r}'}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3}\,\mathrm{d}^3 r'$；
2. **局域场方程**：由 $\nabla\cdot(\hat{\mathbf{r}}/r^2)=4\pi\delta^3(\mathbf{r})$ 与有心力保守性得 $\nabla\cdot\mathbf{E}=4\pi\rho$、$\nabla\times\mathbf{E}=\mathbf{0}$；
3. **势与界面条件**：引入 $\mathbf{E}=-\nabla\phi$ 得 Poisson/Laplace 方程 $\nabla^2\phi=-4\pi\rho$ 及跨面电荷跃变 $\mathbf{E}_1-\mathbf{E}_2=4\pi\sigma\hat{\mathbf{n}}$、$\phi_1=\phi_2$；
4. **场能与边界警示**：静电能化为 $W=\frac{1}{8\pi}\int E^2\,\mathrm{d}^3 r$，点电荷自能 $W_{\text{self}}\propto\int \mathrm{d}r/r^2$ 发散敲响经典点粒子模型的警钟。

**下游接口**：第 2 章直接基于 $\nabla^2\phi=-4\pi\rho$、跃变条件与基本解 $\nabla^2(1/\lvert\mathbf{r}-\mathbf{r}'\rvert)=-4\pi\delta^3(\mathbf{r}-\mathbf{r}')$ 展开唯一性定理、镜像法与 Green 函数；第 3 章展开 $1/\lvert\mathbf{r}-\mathbf{r}'\rvert$ 并引入偶极层；第 6–7 章将无旋性推广为 Faraday 定律，并将 $u_E$ 升级为 $(E^2+B^2)/(8\pi)$；第 15 章将直面此处埋下的自能与辐射反作用困难。

## 自检问题

**1.** 利用正则化矢量场 $\mathbf{v}_\epsilon(\mathbf{r}) = \frac{\mathbf{r}}{(r^2+\epsilon^2)^{3/2}}$（$\epsilon \gt 0$），证明：对任意在原点连续且在无穷远充分快衰减的测试函数 $f(\mathbf{r})$，均有 $\lim_{\epsilon\to 0^+} \int_{\mathbb{R}^3} f(\mathbf{r})\,\nabla\cdot\mathbf{v}_\epsilon(\mathbf{r})\,\mathrm{d}^3 r = 4\pi f(\mathbf{0})$，并据此严格推导 $\nabla^2(1/r) = -4\pi\delta^3(\mathbf{r})$。

<details markdown="1"><summary>点击显示答案</summary>

将 $\nabla\cdot\mathbf{v}_\epsilon(\mathbf{r}) = \frac{3\epsilon^2}{(r^2+\epsilon^2)^{5/2}}$ 代入积分，作缩放换元 $\mathbf{r} = \epsilon\mathbf{u}$（$\mathrm{d}^3 r = \epsilon^3\mathrm{d}^3 u$，$u=\lvert\mathbf{u}\rvert$）：

$$\int_{\mathbb{R}^3} f(\mathbf{r})\frac{3\epsilon^2}{(r^2+\epsilon^2)^{5/2}}\,\mathrm{d}^3 r = \int_{\mathbb{R}^3} f(\epsilon\mathbf{u})\frac{3\epsilon^5}{\epsilon^5(u^2+1)^{5/2}}\,\mathrm{d}^3 u = \int_{\mathbb{R}^3} f(\epsilon\mathbf{u})\frac{3}{(u^2+1)^{5/2}}\,\mathrm{d}^3 u$$

因 $f$ 有界（$\lvert f\rvert \le M$），被积函数受可积函数 $3M(u^2+1)^{-5/2}$ 控制，由控制收敛定理可将 $\epsilon\to 0^+$ 移入积分号，利用 $f$ 在原点连续性并令 $u = \tan\alpha$：

$$\lim_{\epsilon\to 0^+} \int_{\mathbb{R}^3} f(\mathbf{r})\,\nabla\cdot\mathbf{v}_\epsilon\,\mathrm{d}^3 r = f(\mathbf{0})\cdot 4\pi\int_0^\infty \frac{3u^2}{(u^2+1)^{5/2}}\,\mathrm{d}u = 4\pi f(\mathbf{0})\int_0^{\pi/2} 3\sin^2\alpha\cos\alpha\,\mathrm{d}\alpha = 4\pi f(\mathbf{0})$$

这就按分布定义证明了 $\nabla\cdot(\hat{\mathbf{r}}/r^2) = 4\pi\delta^3(\mathbf{r})$。再构造正则化势 $\psi_\epsilon(\mathbf{r}) = (r^2+\epsilon^2)^{-1/2}$，直接求导得 $\nabla\psi_\epsilon = -\mathbf{v}_\epsilon$，取散度有 $\nabla^2\psi_\epsilon = -\nabla\cdot\mathbf{v}_\epsilon$。由于 $\psi_\epsilon \to 1/r$ 局部可积收敛、分布微商连续，令 $\epsilon\to 0^+$ 即得 $\nabla^2(1/r) = -4\pi\delta^3(\mathbf{r})$。

</details>

**2.** 在 $\Omega = \mathbb{R}^3 \setminus \{(0,0,z)\}$ 上定义 $\mathbf{F}(x,y,z) = \frac{-y\hat{\mathbf{x}} + x\hat{\mathbf{y}}}{x^2+y^2}$。(a) 在直角坐标下证明 $\Omega$ 内处处 $\nabla\times\mathbf{F}=\mathbf{0}$；(b) 计算 $\mathbf{F}$ 沿 $xy$ 平面内半径 $R$、逆时针绕原点的圆周 $C$ 的环流 $\oint_C \mathbf{F}\cdot\mathrm{d}\mathbf{l}$；(c) 为何与 Stokes 定理不矛盾？列举对应物理场景。

<details markdown="1"><summary>点击显示答案</summary>

(a) 记 $s^2 = x^2+y^2 \gt 0$，各分量与 $z$ 无关且 $F_z=0$，故 $(\nabla\times\mathbf{F})_x = (\nabla\times\mathbf{F})_y = 0$；对 $z$ 分量直接求偏导：

$$(\nabla\times\mathbf{F})_z = \frac{\partial}{\partial x}\left(\frac{x}{s^2}\right) - \frac{\partial}{\partial y}\left(\frac{-y}{s^2}\right) = \frac{s^2 - 2x^2}{s^4} + \frac{s^2 - 2y^2}{s^4} = \frac{2s^2 - 2(x^2+y^2)}{s^4} = 0$$

(b) 参数化 $C$：$x = R\cos\varphi, y = R\sin\varphi$（$\varphi\in[0,2\pi]$），则 $\mathrm{d}\mathbf{l} = R(-\sin\varphi\hat{\mathbf{x}}+\cos\varphi\hat{\mathbf{y}})\,\mathrm{d}\varphi$，$\mathbf{F} = R^{-1}(-\sin\varphi\hat{\mathbf{x}}+\cos\varphi\hat{\mathbf{y}})$，故：

$$\oint_C \mathbf{F}\cdot\mathrm{d}\mathbf{l} = \int_0^{2\pi} (\sin^2\varphi + \cos^2\varphi)\,\mathrm{d}\varphi = 2\pi \neq 0$$

(c) Stokes 定理要求以 $C$ 为边界的曲面 $S$ 完全落在场光滑定义域 $\Omega$ 内，但任何张在 $C$ 上的曲面都必然穿过被挖去的 $z$ 轴奇异线（分布意义下 $\nabla\times\mathbf{F} = 2\pi\delta(x)\delta(y)\hat{\mathbf{z}}$），故无矛盾。物理场景：无限长稳恒直导线外的静磁场 $\mathbf{B}=\frac{2I}{c}\mathbf{F}$；磁通量随时间均匀变化的长螺线管外感生电场；量子 Aharonov–Bohm 效应中长螺线管外的磁矢势 $\mathbf{A}=\frac{\Phi_B}{2\pi}\mathbf{F}$。

</details>

**3.** 半径为 $R$、总电荷为 $Q$ 的均匀带电实心球（$\rho = \frac{3Q}{4\pi R^3}$）。(a) 用 Gauss 定理求球内外 $\mathbf{E}(r)$ 与 $\phi(r)$（取 $\phi(\infty)=0$）；(b) 分别用 $W = \frac{1}{2}\int\rho\phi\,\mathrm{d}^3 r$ 和 $W = \frac{1}{8\pi}\int_{\mathbb{R}^3} E^2\,\mathrm{d}^3 r$ 求静电能，验证相等并求球内与球外能量之比；(c) 讨论 $R\to 0$ 的含义。

<details markdown="1"><summary>点击显示答案</summary>

(a) 由球对称性取同心球 Gauss 面：$r \gt R$ 时 $Q_{\text{enc}}=Q$，得 $E(r)=\frac{Q}{r^2}$；$r \lt R$ 时 $Q_{\text{enc}}=Q(r/R)^3$，得 $E(r)=\frac{Qr}{R^3}$。积分 $\phi(r)=\int_r^\infty E(r')\,\mathrm{d}r'$ 得：$r \ge R$ 时 $\phi(r)=\frac{Q}{r}$；$r \lt R$ 时

$$\phi(r) = \int_r^R \frac{Qr'}{R^3}\,\mathrm{d}r' + \frac{Q}{R} = \frac{Q}{2R}\left(3 - \frac{r^2}{R^2}\right)$$

(b) **源公式**：

$$W = \frac{1}{2}\int_0^R \frac{3Q}{4\pi R^3}\cdot\frac{Q}{2R}\left(3 - \frac{r^2}{R^2}\right) 4\pi r^2\,\mathrm{d}r = \frac{3Q^2}{4R^4}\left(R^3 - \frac{R^3}{5}\right) = \frac{3Q^2}{5R}$$

**场能公式**：拆为球内与球外两段积分，

$$W_{\text{in}} = \frac{1}{8\pi}\int_0^R \left(\frac{Qr}{R^3}\right)^2 4\pi r^2\,\mathrm{d}r = \frac{Q^2}{10R}, \qquad W_{\text{out}} = \frac{1}{8\pi}\int_R^\infty \left(\frac{Q}{r^2}\right)^2 4\pi r^2\,\mathrm{d}r = \frac{Q^2}{2R}$$

总能量 $W = W_{\text{in}} + W_{\text{out}} = \frac{3Q^2}{5R}$，两种方法严格一致；球内外场能之比为 $W_{\text{in}}:W_{\text{out}} = 1:5$。

(c) 固定 $Q$ 令 $R\to 0$，$W=\frac{3Q^2}{5R}\to +\infty$，与球壳模型 $\frac{Q^2}{2R}$ 同为 $R^{-1}$ 紫外发散，反映点电荷自能发散不依赖具体的短距电荷形状。

</details>

**4.** 半径为 $R$、均匀带电（$\sigma = \frac{Q}{4\pi R^2}$）的薄球壳。(a) 写出球壳内外紧邻处的 $\mathbf{E}_{\text{in}}$ 与 $\mathbf{E}_{\text{out}}$ 并检验跃变条件；(b) 分别用**局部场叠加法**与**虚功原理**证明球壳单位面积承受的向外静电压强为 $P = 2\pi\sigma^2$（而非 $\sigma E_{\text{out}} = 4\pi\sigma^2$）。

<details markdown="1"><summary>点击显示答案</summary>

(a) 由球对称 Gauss 定理，$\mathbf{E}_{\text{in}}=\mathbf{0}$，$\mathbf{E}_{\text{out}}=\frac{Q}{R^2}\hat{\mathbf{r}}=4\pi\sigma\hat{\mathbf{r}}$。法向跃变 $E_{\text{out},\perp}-E_{\text{in},\perp}=4\pi\sigma$、切向连续，满足 $\mathbf{E}_1-\mathbf{E}_2=4\pi\sigma\hat{\mathbf{n}}$。

(b) **方法一（局部场叠加法）**：在球壳上取半径 $a \ll R$ 的极小圆形面元，总场拆为小圆盘自场 $\mathbf{E}_{\text{patch}}$ 与其余电荷场 $\mathbf{E}_{\text{rest}}$ 之和。小圆盘在紧邻外侧与内侧分别产生 $+2\pi\sigma\hat{\mathbf{r}}$ 与 $-2\pi\sigma\hat{\mathbf{r}}$，而 $\mathbf{E}_{\text{rest}}$ 跨过圆盘连续，故：

$$\mathbf{E}_{\text{out}} = \mathbf{E}_{\text{rest}} + 2\pi\sigma\hat{\mathbf{r}}, \qquad \mathbf{E}_{\text{in}} = \mathbf{E}_{\text{rest}} - 2\pi\sigma\hat{\mathbf{r}} \quad \Longrightarrow \quad \mathbf{E}_{\text{rest}} = \frac{1}{2}(\mathbf{E}_{\text{out}}+\mathbf{E}_{\text{in}}) = 2\pi\sigma\hat{\mathbf{r}}$$

面元不受自场净力，故单位面积受力（压强）为 $P = \sigma E_{\text{rest}} = 2\pi\sigma^2 = \frac{1}{2}\sigma E_{\text{out}}$。

**方法二（虚功原理）**：球壳静电能 $W(R) = \frac{1}{8\pi}\int_R^\infty (Q/r^2)^2 4\pi r^2\,\mathrm{d}r = \frac{Q^2}{2R}$。固定 $Q$ 使半径微膨 $\mathrm{d}R$（$\mathrm{d}V = 4\pi R^2\,\mathrm{d}R$），静电力虚功等于势能减少 $P\,\mathrm{d}V = -\mathrm{d}W$：

$$P = -\frac{1}{4\pi R^2}\frac{\mathrm{d}W}{\mathrm{d}R} = \frac{Q^2}{8\pi R^4} = \frac{(4\pi R^2\sigma)^2}{8\pi R^4} = 2\pi\sigma^2$$

</details>

**5.** 空间中在 $\mathbf{r}_1 \neq \mathbf{r}_2$ 处固定点电荷 $q_1, q_2$，各自场为 $\mathbf{E}_1, \mathbf{E}_2$。请不借助组装功，直接利用分部积分计算场能交叉项 $W_{\text{int}} = \frac{1}{4\pi}\int_{\mathbb{R}^3} \mathbf{E}_1\cdot\mathbf{E}_2\,\mathrm{d}^3 r$，证明其等于 $\frac{q_1 q_2}{\lvert\mathbf{r}_1-\mathbf{r}_2\rvert}$，并说明在两个奇点周围挖去极小球腔 $\epsilon\to 0^+$ 时为何不产生发散。

<details markdown="1"><summary>点击显示答案</summary>

取区域 $V_{R,\epsilon}$ 为半径 $R\to\infty$ 的大球 $B_R$ 挖去分别以 $\mathbf{r}_1, \mathbf{r}_2$ 为中心、半径 $\epsilon\to 0^+$ 的小球 $B_\epsilon(\mathbf{r}_1), B_\epsilon(\mathbf{r}_2)$。在 $V_{R,\epsilon}$ 内两场光滑且 $\nabla\cdot\mathbf{E}_2=0$，代入 $\mathbf{E}_1=-\nabla\phi_1$ 得 $\mathbf{E}_1\cdot\mathbf{E}_2 = -\nabla\cdot(\phi_1\mathbf{E}_2)$，由 Gauss 散度定理（内边界球面法向 $\mathrm{d}\mathbf{a}$ 取背离各自球心，与 $V_{R,\epsilon}$ 外法向相反）：

$$W_{\text{int}} = \lim_{\substack{R\to\infty \\ \epsilon\to 0^+}} \frac{1}{4\pi}\left(-\oint_{\partial B_R} + \oint_{\partial B_\epsilon(\mathbf{r}_1)} + \oint_{\partial B_\epsilon(\mathbf{r}_2)}\right)\phi_1\mathbf{E}_2\cdot\mathrm{d}\mathbf{a}$$

分别估计三个球面：
1. **$\partial B_R$**：$\phi_1\sim R^{-1}$，$E_2\sim R^{-2}$，面积 $\sim R^2$，积分按 $O(R^{-1})\to 0$；
2. **$\partial B_\epsilon(\mathbf{r}_1)$**：$\phi_1 = q_1/\epsilon$，而因 $\mathbf{r}_1\neq\mathbf{r}_2$，$\mathbf{E}_2(\mathbf{r})$ 在 $\mathbf{r}_1$ 处光滑有限，故积分满足 $\left\lvert\oint_{\partial B_\epsilon(\mathbf{r}_1)} \phi_1\mathbf{E}_2\cdot\mathrm{d}\mathbf{a}\right\rvert \le \frac{\lvert q_1\rvert}{\epsilon}\lvert\mathbf{E}_2(\mathbf{r}_1)\rvert\cdot 4\pi\epsilon^2 = O(\epsilon) \to 0$；
3. **$\partial B_\epsilon(\mathbf{r}_2)$**：$\mathbf{E}_2\cdot\mathrm{d}\mathbf{a} = q_2\,\mathrm{d}\Omega$，而 $\phi_1(\mathbf{r}) = \frac{q_1}{\lvert\mathbf{r}_2-\mathbf{r}_1\rvert} + O(\epsilon)$ 光滑连续，故：

$$\lim_{\epsilon\to 0^+} \frac{1}{4\pi}\oint_{\partial B_\epsilon(\mathbf{r}_2)} \phi_1\mathbf{E}_2\cdot\mathrm{d}\mathbf{a} = \frac{1}{4\pi}\cdot\frac{q_1}{\lvert\mathbf{r}_1-\mathbf{r}_2\rvert}\cdot 4\pi q_2 = \frac{q_1 q_2}{\lvert\mathbf{r}_1-\mathbf{r}_2\rvert}$$

汇总三项得 $W_{\text{int}} = \frac{q_1 q_2}{\lvert\mathbf{r}_1-\mathbf{r}_2\rvert}$。由于两奇点分离，交叉项被积函数 $\mathbf{E}_1\cdot\mathbf{E}_2$ 在任一奇点处仅发散如 $\epsilon^{-2}$（被体积元 $\epsilon^2\mathrm{d}\epsilon$ 抵消），故交叉能严格收敛；发散只属于 $\epsilon^{-4}$ 奇性的自能项 $\mathbf{E}_1^2, \mathbf{E}_2^2$。

</details>

## 参考

- David J. Griffiths, *Introduction to Electrodynamics* (4th ed.), Ch. 1 (Sec. 1.5 Dirac $\delta$ function) & Ch. 2 (Sec. 2.1–2.4 Electrostatics, Electric Potential, Work and Energy)（原书用 SI 制，对照见附录[第 16 章](16-units-conversion-appendix.md)）。
- John David Jackson, *Classical Electrodynamics* (3rd ed.), Ch. 1 (Sec. 1.1–1.11，静电基本方程、边值条件与静电能；Gaussian 单位制见书末 Appendix)。
- L. D. Landau & E. M. Lifshitz, *The Classical Theory of Fields* (Vol. 2, 4th ed.), §36–§37（高斯制下的静电场与电荷体系能量）。
- 本仓库相关笔记：上游[理论力学：第 1 章 牛顿力学回顾](../../classical-mechanics/docs/01-newtonian-mechanics-review.md)；单位换算附录[第 16 章：单位制对照](16-units-conversion-appendix.md)；自能发散与重整化下游见[电动力学路线图](../README.md)第 15 章及[QFT 书路线图](../../qft-sm/README.md)第 4 阶段。
