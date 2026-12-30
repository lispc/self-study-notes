# 连续介质与流体力学：从物质导数到 Euler、Navier–Stokes 与涡旋定理

> 路线图位置：第 3 部分（深入与现代）· 第 16 章
> 前置知识：第 1 章（[牛顿力学回顾与批判](01-newtonian-mechanics-review.md)）、第 3 章（[刚体运动](03-rigid-body-motion.md)）、第 10 章（[正则变换与辛结构](10-canonical-transformations-symplectic.md)）、第 15 章（[经典场引子](15-classical-fields-intro.md)）；多元微积分（Gauss 散度定理、Stokes 定理）与笛卡尔张量指标记号。
> 学习目标：理解连续介质假设的尺度分离条件，掌握流映射、Lagrange/Euler 描述、物质导数与 Reynolds 输运定理的严格推导；由质量、动量与角动量守恒导出连续性方程、Cauchy 应力张量（含对称性证明）与 Cauchy 动量方程；建立理想流体 Euler 方程、Lamb 形式与 Bernoulli 定理，完整证明正压流体的 Kelvin 环量定理并理解涡量输运、Helmholtz 涡旋定理与涡拉伸几何图像；通过速度梯度分解与各向同性线性本构关系导出不可压缩 Navier–Stokes 方程，衔接动理论起源与无滑移边界条件；掌握雷诺数、动力学相似性以及黏性能量耗散的精确恒等式。

---

**单位约定**：本章保留国际单位制，显式保留流体密度 $\rho$、压强 $P$、动力黏度 $\mu$ 与运动黏度 $\nu = \mu/\rho$，不取自然单位 $\hbar=c=1$。三维矢量与张量分量运算默认在笛卡尔直角坐标系下采用爱因斯坦求和约定（重复拉丁指标 $i,j,k \in \{1,2,3\}$ 自动从 $1$ 求和到 $3$），不区分上下指标；梯度分量记为 $\partial_i \equiv \partial/\partial x_i$。

## 1. 一句话总结

**流体力学是将牛顿力学推向大变形连续介质的经典场论：以物质导数 $D/Dt = \partial_t + (\mathbf{v}\cdot\nabla)$ 把质点加速度转译为欧拉场方程，以对称 Cauchy 应力张量封装微观分子短程动量交换，由此在无黏极限分出由环量守恒与涡拉伸主宰的理想 Euler 动力学（几何上是保体积微分同胚群上的测地流），在牛顿线性耗散闭合下分出以雷诺数 $\mathrm{Re}=UL/\nu$ 控制惯性与耗散博弈的 Navier–Stokes 方程——它向下衔接着 Boltzmann 动理论，向上直通现代偏微分方程与湍流理论。**

## 2. 连续介质假设、Lagrange 与 Euler 描述及物质导数

### 2.1 连续介质假设与尺度分离

在[第 15 章](15-classical-fields-intro.md)中，我们通过一维弹簧链取晶格常数 $a\to 0$ 得到了弹性弦场。流体与弹性固体一样，微观上由约 $10^{23}$ 量级的离散分子构成；但流体在静止时不能承受任意微小的剪切应力，分子间没有固定的晶格平衡位置，流动过程中可以发生任意剧烈的扭曲、折叠与混合。

要绕开追踪每个分子的不可行任务，必须引入**连续介质假设（continuum hypothesis）**：将流体看作在空间中处处连续分布的物质，其基本单元称为**流体微团（fluid parcel）**。假设流体分子的平均自由程（或液体中的分子间距）为 $\ell_{\mathrm{mfp}}$，宏观流动的特征几何尺度（如管道直径、翼型弦长）为 $L$。连续介质描述成立的前提是存在清晰的**尺度分离**，即可以选取中间尺度 $\delta\ell$ 作为流体微团的线度，满足

$$\ell_{\mathrm{mfp}} \ll \delta\ell \ll L.$$

这一不等式等价于无量纲 **Knudsen 数**远小于 $1$：

$$\mathrm{Kn} \equiv \frac{\ell_{\mathrm{mfp}}}{L} \ll 1.$$

右侧 $\delta\ell \ll L$ 保证宏观场（密度 $\rho$、速度 $\mathbf{v}$、压强 $P$）在微团内部几乎均匀，可以合理地视作空间坐标 $\mathbf{x}$ 的光滑点函数；左侧 $\ell_{\mathrm{mfp}} \ll \delta\ell$ 保证每个微团包含极多分子（设数目为 $N \gg 1$），使热涨落的相对幅度 $O(N^{-1/2})$ 可以忽略。例如在标准大气压的空气中，$\ell_{\mathrm{mfp}} \approx 68\;\mathrm{nm}$；取微团边长 $\delta\ell = 1\;\mu\mathrm{m}$，内部已含约 $2.5\times 10^7$ 个分子（涨落仅约 $2\times 10^{-4}$），同时远小于毫米以上的宏观装置尺寸。当气体极其稀薄（高空航天器）或通道缩至纳米级（$\mathrm{Kn} \gtrsim 0.1$）时，连续介质假设失效，必须回到分子动理论的 Boltzmann 方程。

### 2.2 流映射、Lagrange 描述与 Euler 描述

追踪大变形流体有两套互补的运动学语言。

**Lagrange 描述（物质描述）**延续质点力学的习惯：用每个流体微团在初始时刻 $t=0$ 所处的空间位置 $\mathbf{X} \in \Omega_0$ 作为该微团的永久编号（称为**物质坐标**）。随着时间推移，初始位于 $\mathbf{X}$ 的微团在时刻 $t$ 到达空间位置

$$\mathbf{x} = \Phi_t(\mathbf{X}).$$

对固定的 $t$，映射 $\Phi_t\colon \Omega_0 \to \Omega(t)$ 将初始区域映为当前流体占据的区域，称为**流映射（flow map）**，满足 $\Phi_0(\mathbf{X}) = \mathbf{X}$。物理上两个不同微团不能同时占据空间同一点，且相邻微团不会瞬间撕裂，因此 $\Phi_t$ 构成一族可逆光滑映射（微分同胚）。该微团的 Lagrange 速度与加速度就是固定 $\mathbf{X}$ 对时间求偏导：

$$\mathbf{V}(\mathbf{X}, t) = \frac{\partial\Phi_t(\mathbf{X})}{\partial t}, \qquad \mathbf{A}(\mathbf{X}, t) = \frac{\partial^2\Phi_t(\mathbf{X})}{\partial t^2}.$$

**Euler 描述（空间描述）**则仿照场论，把目光固定在实验室坐标系的几何空间点 $\mathbf{x}$ 上，记录时刻 $t$ 恰好经过该点的流体微团的速度 $\mathbf{v}(\mathbf{x}, t)$、密度 $\rho(\mathbf{x}, t)$ 与压强 $P(\mathbf{x}, t)$。流映射与欧拉速度场通过常微分方程紧密相连：

$$\frac{\partial\Phi_t(\mathbf{X})}{\partial t} = \mathbf{v}\big(\Phi_t(\mathbf{X}), t\big), \qquad \Phi_0(\mathbf{X}) = \mathbf{X}.$$

反过来，若已知流映射的逆 $\mathbf{X} = \Phi_t^{-1}(\mathbf{x})$，欧拉速度场就是 $\mathbf{v}(\mathbf{x},t) = \mathbf{V}(\Phi_t^{-1}(\mathbf{x}), t)$。在[第 15 章](15-classical-fields-intro.md)的小振幅弹性弦中，位移极小，$\mathbf{x}$ 与 $\mathbf{X}$ 的差别是高阶小量，两种描述近乎重合；而在流体中，一滴墨水几秒内就被拉伸折叠成复杂细丝，Lagrange 坐标迅速变得极度扭曲，因此流体力学绝大多数时候在 **Euler 场框架**下写控制方程，却必须时刻记住牛顿第二定律作用在 **Lagrange 物质微团**上。

| 对比维度 | Lagrange 描述（物质观点） | Euler 描述（空间观点） |
| :--- | :--- | :--- |
| 自变量 | 初始标签 $\mathbf{X}$ 与时间 $t$ | 固定空间点 $\mathbf{x}$ 与时间 $t$ |
| 基本动力学变量 | 质点轨迹（流映射）$\mathbf{x}=\Phi_t(\mathbf{X})$ | 速度场 $\mathbf{v}(\mathbf{x},t)$、密度场 $\rho(\mathbf{x},t)$ |
| 物理图像 | 随波逐流的漂流浮标 | 河岸上固定测速仪的读数 |
| 牛顿定律形式 | 简单直接（$\partial_t^2\Phi_t$） | 出现非线性对流项 $(\mathbf{v}\cdot\nabla)\mathbf{v}$ |
| 大变形处理能力 | 网格迅速缠结失效 | 空间坐标固定，天然适合复杂流动 |

### 2.3 物质导数（随体导数）

设 $f(\mathbf{x}, t)$ 是定义在空间上的任意欧拉标量场（例如温度、密度，或速度的某一分量 $v_i$）。跟随一个特定流体微团 $\mathbf{X}$ 运动，它在时刻 $t$ 感受到的该物理量数值为 $f(\Phi_t(\mathbf{X}), t)$。此数值随时间的变化率称为 $f$ 的**物质导数（material derivative）**，又称随体导数，记作 $\frac{Df}{Dt}$。按多元函数链式法则计算：

$$\frac{Df}{Dt} \equiv \left(\frac{\partial}{\partial t} f\big(\Phi_t(\mathbf{X}), t\big)\right)_{\mathbf{X}} = \frac{\partial f}{\partial t} + \frac{\partial\Phi_{t,j}}{\partial t}\frac{\partial f}{\partial x_j} = \frac{\partial f}{\partial t} + v_j\partial_j f.$$

写成与坐标无关的算符形式：

$$\boxed{\;\frac{D}{Dt} \equiv \frac{\partial}{\partial t} + (\mathbf{v}\cdot\nabla).\;}$$

第一项 $\partial_t f$ 是**局域变化率**（固定空间点上场本身的非定常演化）；第二项 $(\mathbf{v}\cdot\nabla)f$ 是**对流变化率**（微团游向空间梯度下游所经历的变化）。将其作用于欧拉速度场 $\mathbf{v}(\mathbf{x},t)$ 的每个分量，立即得到流体微团的欧拉加速度场：

$$\mathbf{a}(\mathbf{x}, t) = \frac{D\mathbf{v}}{Dt} = \frac{\partial\mathbf{v}}{\partial t} + (\mathbf{v}\cdot\nabla)\mathbf{v}.$$

这一步极具威力，也是流体力学非线性的根本源头：即使整个流动是**定常的**（$\partial_t\mathbf{v} = \mathbf{0}$，每一点的流速读数永不改变），只要流速存在空间变化（例如水流经渐缩喷嘴时从宽处加速涌向窄处），对流项 $(\mathbf{v}\cdot\nabla)\mathbf{v}$ 依然不为零，流体微团依然在经历真实加速度。

### 2.4 Jacobian 演化与 Reynolds 输运定理

质量、动量、角动量守恒最初都是针对一整块由相同流体微团组成的**物质体积** $\Omega(t) = \Phi_t(\Omega_0)$ 陈述的。由于积分区域 $\Omega(t)$ 本身随流场变形和移动，我们需要一条把时间导数 $\frac{\mathrm{d}}{\mathrm{d}t}$ 移入积分号内的普适法则——**Reynolds 输运定理**。

先考察微小物质体积元在流动下的伸缩率。定义流映射的**变形梯度矩阵** $F_{ij}(\mathbf{X}, t) \equiv \frac{\partial x_i}{\partial X_j}$ 及其 **Jacobian 行列式**

$$J(\mathbf{X}, t) \equiv \det F(\mathbf{X}, t) = \det\!\left(\frac{\partial x_i}{\partial X_j}\right) \gt 0,$$

满足初始条件 $J(\mathbf{X}, 0) = 1$（由连续性与流映射可逆性，$J$ 恒正）。微元体积的变换关系为 $\mathrm{d}^3x = J(\mathbf{X}, t)\,\mathrm{d}^3X$。

下面计算固定 $\mathbf{X}$ 时 $J$ 的时间变化率。对任意可逆矩阵 $F(t)$，利用线性代数中的 **Jacobi 行列式微分公式** $\frac{\mathrm{d}}{\mathrm{d}t}\det F = (\det F)\,\mathrm{tr}\!\left(F^{-1}\frac{\mathrm{d}F}{\mathrm{d}t}\right)$（可通过对 $\ln\det F = \mathrm{tr}\ln F$ 求导或直接按行展开行列式验证）。另一方面，变形梯度的时间导数为

$$\frac{\partial F_{ij}}{\partial t} = \frac{\partial}{\partial X_j}\!\left(\frac{\partial x_i}{\partial t}\right) = \frac{\partial v_i(\mathbf{x}, t)}{\partial X_j} = \frac{\partial v_i}{\partial x_k}\frac{\partial x_k}{\partial X_j} = (\partial_k v_i) F_{kj}.$$

将矩阵乘积 $\partial_t F = (\nabla\mathbf{v}) F$ 左乘 $F^{-1}$ 并取迹（利用迹的循环不变性 $\mathrm{tr}(A B) = \mathrm{tr}(B A)$）：

$$\mathrm{tr}\!\left(F^{-1}\frac{\partial F}{\partial t}\right) = \mathrm{tr}\!\left(F^{-1}(\nabla\mathbf{v}) F\right) = \mathrm{tr}(\nabla\mathbf{v}) = \partial_k v_k = \nabla\cdot\mathbf{v}.$$

于是得到 **Euler 展开公式（Liouville 公式的流体版）**：

$$\boxed{\;\frac{\mathrm{d}J}{\mathrm{d}t} = (\nabla\cdot\mathbf{v})\,J.\;}$$

它的几何含义极为透明：**速度场的散度 $\nabla\cdot\mathbf{v}$ 精确等于流体微团体积的相对膨胀率** $\frac{1}{\delta V}\frac{\mathrm{d}(\delta V)}{\mathrm{d}t}$。

现在对任意光滑场 $f(\mathbf{x}, t)$ 在物质体积 $\Omega(t)$ 上的积分做变量替换 $\mathbf{x} = \Phi_t(\mathbf{X})$，拉回到固定的初始区域 $\Omega_0$ 上求导：

$$\begin{aligned}
\frac{\mathrm{d}}{\mathrm{d}t}\int_{\Omega(t)} f(\mathbf{x}, t)\,\mathrm{d}V &= \frac{\mathrm{d}}{\mathrm{d}t}\int_{\Omega_0} f\big(\Phi_t(\mathbf{X}), t\big)\,J(\mathbf{X}, t)\,\mathrm{d}^3X \\
&= \int_{\Omega_0}\left[\frac{Df}{Dt}\,J + f\,\frac{\mathrm{d}J}{\mathrm{d}t}\right]\mathrm{d}^3X \\
&= \int_{\Omega_0}\left[\frac{Df}{Dt} + f(\nabla\cdot\mathbf{v})\right] J\,\mathrm{d}^3X.
\end{aligned}$$

再换回当前坐标 $\mathbf{x}$，并展开 $\frac{Df}{Dt} + f(\nabla\cdot\mathbf{v}) = \partial_t f + (\mathbf{v}\cdot\nabla)f + f(\nabla\cdot\mathbf{v}) = \partial_t f + \nabla\cdot(f\mathbf{v})$，最后对散度项应用 Gauss 散度定理（记 $\mathbf{n}$ 为边界 $\partial\Omega(t)$ 的单位外法向量），即得 **Reynolds 输运定理**的三种等价形式：

$$\boxed{\;\frac{\mathrm{d}}{\mathrm{d}t}\int_{\Omega(t)} f\,\mathrm{d}V = \int_{\Omega(t)}\left[\frac{Df}{Dt} + f(\nabla\cdot\mathbf{v})\right]\mathrm{d}V = \int_{\Omega(t)}\left[\partial_t f + \nabla\cdot(f\mathbf{v})\right]\mathrm{d}V = \int_{\Omega(t)}\partial_t f\,\mathrm{d}V + \oint_{\partial\Omega(t)} f\,(\mathbf{v}\cdot\mathbf{n})\,\mathrm{d}S.\;}$$

最右侧的物理意义一目了然：瞬时与物质体积重合的固定空间控制体内，物理量总量的随体变化率等于控制体内部的局域增长率，加上流体携带该物理量穿出边界的净通量。

## 3. 质量守恒、Cauchy 应力张量与动量方程

### 3.1 质量守恒与连续性方程

在非相对论经典力学中，任意物质体积 $\Omega(t)$ 所包含的流体总质量不随时间改变：

$$\frac{\mathrm{d}}{\mathrm{d}t}\int_{\Omega(t)} \rho(\mathbf{x}, t)\,\mathrm{d}V = 0.$$

将 $f = \rho$ 代入 Reynolds 输运定理，得

$$\int_{\Omega(t)}\left[\partial_t\rho + \nabla\cdot(\rho\mathbf{v})\right]\mathrm{d}V = 0.$$

由于物质体积 $\Omega(t)$ 可以任意选取，且被积函数连续，被积函数必须处处为零。由此导出质量守恒的微分形式——**连续性方程（continuity equation）**：

$$\boxed{\;\frac{\partial\rho}{\partial t} + \nabla\cdot(\rho\mathbf{v}) = 0 \quad\Longleftrightarrow\quad \frac{D\rho}{Dt} + \rho(\nabla\cdot\mathbf{v}) = 0.\;}$$

连续性方程附带一条在后续推导中反复使用的极简推论。对任意单位质量物理量 $g(\mathbf{x},t)$（如速度分量 $v_i$、比动能 $\frac{1}{2}\lvert\mathbf{v}\rvert^2$），令 $f = \rho g$ 代入 Reynolds 输运定理：

$$\frac{\mathrm{d}}{\mathrm{d}t}\int_{\Omega(t)} \rho g\,\mathrm{d}V = \int_{\Omega(t)}\left[\frac{D(\rho g)}{Dt} + \rho g(\nabla\cdot\mathbf{v})\right]\mathrm{d}V = \int_{\Omega(t)}\left[\rho\frac{Dg}{Dt} + g\left(\frac{D\rho}{Dt} + \rho\nabla\cdot\mathbf{v}\right)\right]\mathrm{d}V = \int_{\Omega(t)} \rho\frac{Dg}{Dt}\,\mathrm{d}V.$$

也就是说，被积函数带有因子 $\rho$ 时，时间导数移入积分号后直接变成作用在 $g$ 上的物质导数，无需额外保留 $\nabla\cdot\mathbf{v}$ 项。

**不可压缩流动（incompressible flow）**定义为每个流体微团在运动过程中密度保持不变：$\frac{D\rho}{Dt} = 0$。由连续性方程立得其等价运动学约束：

$$\nabla\cdot\mathbf{v} = 0.$$

结合 Euler 展开公式 $\mathrm{d}J/\mathrm{d}t = (\nabla\cdot\mathbf{v})J$，不可压缩等价于 $J(\mathbf{X}, t) \equiv 1$，即流映射 $\Phi_t$ 严格保持三维空间体积——这正是[第 10 章](10-canonical-transformations-symplectic.md)相空间中 Liouville 定理在三维位形空间的精准镜像。需要略加区分的是：**均匀不可压缩**要求 $\rho(\mathbf{x},t) = \rho_0 = \text{const}$ 处处相同；而在海洋或大气的密度分层流体中，微团密度可随高度不同（$\nabla\rho \neq 0$），但只要每个微团沿轨迹保持自身密度（$D\rho/Dt=0$），依然满足 $\nabla\cdot\mathbf{v}=0$。在速度远小于声速 $c_s$（马赫数 $\mathrm{Ma} = U/c_s \ll 1$）且无剧烈加热的条件下，不仅液体，连低速空气流动都可以精确地近似为不可压缩流（密度相对涨落为 $O(\mathrm{Ma}^2)$）。

### 3.2 面力与 Cauchy 四面体论证

要对物质体积 $\Omega(t)$ 写出牛顿第二定律，必须列举它所受的全部外力。按作用程分为两类：

**1. 体积力（body force）**：作用于 $\Omega(t)$ 内部每一微元的远程力，记单位体积受力密度为 $\mathbf{F}(\mathbf{x}, t)$（例如重力 $\mathbf{F} = \rho\mathbf{g}$、电磁 Lorentz 力）。总体积力为 $\int_{\Omega(t)}\mathbf{F}\,\mathrm{d}V$。

**2. 表面力（surface force）**：由 $\Omega(t)$ 外部紧邻分子通过短程分子间相互作用跨越界面 $\partial\Omega(t)$ 施加的接触力。在连续介质极限下，接触力集中在边界上，用单位面积的**牵引力矢量（traction vector）** $\mathbf{t}(\mathbf{x}, t; \mathbf{n})$ 描述，它表示外法向为 $\mathbf{n}$ 的界面外侧流体对内侧流体施加的单位面积力。

表面上看，$\mathbf{t}$ 似乎可能以极其复杂的方式依赖界面的法向 $\mathbf{n}$ 乃至曲率。Augustin-Louis Cauchy 在 1823 年用著名的**四面体论证**证明：仅由牛顿动量平衡与尺度缩放，就能推出 $\mathbf{t}(\mathbf{x},t;\mathbf{n})$ 必然是法向量 $\mathbf{n}$ 的纯线性函数，且只依赖空间点 $(\mathbf{x},t)$ 上的一个二阶张量。

先取一个厚度为 $\delta$、底面积为 $A$、法向为 $\mathbf{n}$ 的极薄扁片（pillbox），在保持 $A$ 不变时令厚度 $\delta \to 0$。扁片体积 $V = A\delta \to 0$，动量变化率与体积力均正比于 $V$ 而趋于零，侧面面积亦趋于零，唯余上下两底面的面力之和为零：$\big(\mathbf{t}(\mathbf{n}) + \mathbf{t}(-\mathbf{n})\big)A = 0$。由此得到 **Cauchy 反作用律**：

$$\mathbf{t}(\mathbf{x}, t; -\mathbf{n}) = -\mathbf{t}(\mathbf{x}, t; \mathbf{n}).$$

再在点 $\mathbf{x}$ 附近构造一个极小的直角四面体，其三个直角面分别垂直于坐标轴基矢 $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$，因此外法向分别为 $-\mathbf{e}_1, -\mathbf{e}_2, -\mathbf{e}_3$；斜面位于第一象限，外法向为 $\mathbf{n} = (n_1, n_2, n_3)$（$n_j \gt 0$），面积为 $A$，四面体特征线度为 $\epsilon$。由初等立体几何投影关系，三个直角面的面积恰好为

$$A_j = n_j A \qquad (j = 1, 2, 3),$$

而四面体体积满足 $V \sim \epsilon A \sim \epsilon^3$，表面积 $A \sim \epsilon^2$。对该微元四面体写总动量定理：

$$\int_V \rho\frac{D\mathbf{v}}{Dt}\,\mathrm{d}V = \int_V \mathbf{F}\,\mathrm{d}V + \oint_{\partial V}\mathbf{t}\,\mathrm{d}S.$$

随着 $\epsilon \to 0$，惯性项与体积力项以 $O(\epsilon^3)$ 衰减，而四块面上的面力合力以 $O(\epsilon^2)$ 衰减。两边同除以面积 $A \sim \epsilon^2$ 并取 $\epsilon \to 0$ 极限，惯性与体积力项全部消失，只剩下四个面的牵引力精确平衡：

$$\mathbf{t}(\mathbf{n}) + \sum_{j=1}^{3} n_j\,\mathbf{t}(-\mathbf{e}_j) = \mathbf{0}.$$

代入 Cauchy 反作用律 $\mathbf{t}(-\mathbf{e}_j) = -\mathbf{t}(\mathbf{e}_j)$，立即得到

$$\mathbf{t}(\mathbf{n}) = \sum_{j=1}^{3} n_j\,\mathbf{t}(\mathbf{e}_j).$$

现在定义二阶 **Cauchy 应力张量（Cauchy stress tensor）**的分量 $\sigma_{ij}(\mathbf{x}, t)$ 为：外法向沿第 $j$ 坐标轴正方向的截面所受面力的第 $i$ 分量，即

$$\sigma_{ij} \equiv t_i(\mathbf{e}_j).$$

（物理上，对角元 $\sigma_{11}, \sigma_{22}, \sigma_{33}$ 为正应力，拉为正、压为负；非对角元 $\sigma_{ij}$ 为剪应力。）代入上式，即得 **Cauchy 应力定理**：

$$\boxed{\;t_i(\mathbf{x}, t; \mathbf{n}) = \sigma_{ij}(\mathbf{x}, t)\,n_j \qquad (\mathbf{t} = \boldsymbol\sigma\cdot\mathbf{n}).\;}$$

因为 $\mathbf{t}$ 与 $\mathbf{n}$ 均为真矢量，由商法则（quotient rule），$\sigma_{ij}$ 在空间旋转下严格按二阶笛卡尔张量变换。

### 3.3 Cauchy 动量方程

对任意有限物质体积 $\Omega(t)$ 写牛顿第二定律（总动量变化率等于总体积力与总表面力之和）：

$$\frac{\mathrm{d}}{\mathrm{d}t}\int_{\Omega(t)} \rho v_i\,\mathrm{d}V = \int_{\Omega(t)} F_i\,\mathrm{d}V + \oint_{\partial\Omega(t)} t_i(\mathbf{n})\,\mathrm{d}S.$$

左边利用 3.1 节由质量守恒得到的推论化为 $\int_{\Omega(t)}\rho\frac{Dv_i}{Dt}\,\mathrm{d}V$；右边将 $t_i = \sigma_{ij} n_j$ 代入，并应用 Gauss 散度定理 $\oint_{\partial\Omega(t)}\sigma_{ij} n_j\,\mathrm{d}S = \int_{\Omega(t)}\partial_j\sigma_{ij}\,\mathrm{d}V$：

$$\int_{\Omega(t)}\left(\rho\frac{Dv_i}{Dt} - \partial_j\sigma_{ij} - F_i\right)\mathrm{d}V = 0.$$

由 $\Omega(t)$ 的任意性，得到一切连续介质（无论是理想流体、黏性流体还是非线性弹性固体）共同服从的**Cauchy 动量方程**：

$$\boxed{\;\rho\frac{Dv_i}{Dt} = \partial_j\sigma_{ij} + F_i \qquad \left(\rho\frac{D\mathbf{v}}{Dt} = \nabla\cdot\boldsymbol\sigma + \mathbf{F}\right).\;}$$

结合连续性方程 $\partial_t\rho + \partial_j(\rho v_j) = 0$，可将左侧改写为 $\rho\frac{Dv_i}{Dt} = \partial_t(\rho v_i) + \partial_j(\rho v_i v_j)$，于是 Cauchy 动量方程呈现标准的守恒律（通量）形式：

$$\frac{\partial(\rho v_i)}{\partial t} + \frac{\partial\Pi_{ij}}{\partial x_j} = F_i, \qquad \Pi_{ij} \equiv \rho v_i v_j - \sigma_{ij}.$$

这里 $\Pi_{ij}$ 是**动量通量密度张量**：第一项 $\rho v_i v_j$ 表示流体宏观运动携带动量穿过的对流通量，第二项 $-\sigma_{ij}$ 表示分子微观运动与相互作用传递动量的应力通量（对比[第 15 章](15-classical-fields-intro.md)由空间平移 Noether 对称性导出的应力张量）。

### 3.4 角动量守恒与应力张量对称性

对于不含内禀体力偶和微结构自旋角动量的经典连续介质，物质体积 $\Omega(t)$ 绕坐标系原点的总角动量变化率必须等于体积力矩与表面力矩之和：

$$\frac{\mathrm{d}}{\mathrm{d}t}\int_{\Omega(t)} \varepsilon_{ijk} x_j \rho v_k\,\mathrm{d}V = \int_{\Omega(t)} \varepsilon_{ijk} x_j F_k\,\mathrm{d}V + \oint_{\partial\Omega(t)} \varepsilon_{ijk} x_j \sigma_{kl} n_l\,\mathrm{d}S.$$

利用 3.1 节推论处理左边：

$$\frac{D}{Dt}(\varepsilon_{ijk} x_j v_k) = \varepsilon_{ijk}\frac{Dx_j}{Dt} v_k + \varepsilon_{ijk} x_j \frac{Dv_k}{Dt} = \varepsilon_{ijk} v_j v_k + \varepsilon_{ijk} x_j \frac{Dv_k}{Dt} = \varepsilon_{ijk} x_j \frac{Dv_k}{Dt},$$

其中 $\varepsilon_{ijk} v_j v_k = 0$ 是因为反对称符号与对称乘积缩并恒为零。对右边最后一个面积分使用 Gauss 散度定理与乘积求导法则（注意 $\partial_l x_j = \delta_{jl}$）：

$$\oint_{\partial\Omega(t)} \varepsilon_{ijk} x_j \sigma_{kl} n_l\,\mathrm{d}S = \int_{\Omega(t)} \partial_l(\varepsilon_{ijk} x_j \sigma_{kl})\,\mathrm{d}V = \int_{\Omega(t)}\left(\varepsilon_{ijk}\sigma_{kj} + \varepsilon_{ijk} x_j \partial_l\sigma_{kl}\right)\mathrm{d}V.$$

将左右两边合并移项：

$$\int_{\Omega(t)}\left[\varepsilon_{ijk} x_j\left(\rho\frac{Dv_k}{Dt} - \partial_l\sigma_{kl} - F_k\right) - \varepsilon_{ijk}\sigma_{kj}\right]\mathrm{d}V = 0.$$

圆括号内由 Cauchy 动量方程恒为零，余下 $\int_{\Omega(t)}\varepsilon_{ijk}\sigma_{kj}\,\mathrm{d}V = 0$。因 $\Omega(t)$ 任意，必有 $\varepsilon_{ijk}\sigma_{kj} = 0$，即 **Cauchy 应力张量严格对称**：

$$\boxed{\;\sigma_{ij} = \sigma_{ji}.\;}$$

从微观尺度的物理直觉也很容易理解这一结果：考察一个边长为 $\epsilon$ 的立方体微元，若相邻两对侧面上的剪应力不相等（$\sigma_{12} \neq \sigma_{21}$），它们产生的净力矩量级为 $(\sigma_{12}-\sigma_{21})\epsilon^3$，而该微元的转动惯量（见[第 3 章](03-rigid-body-motion.md)）仅为 $I \sim \rho\epsilon^5$；由此导致的角加速度 $\dot{\Omega} \sim (\sigma_{12}-\sigma_{21})/(\rho\epsilon^2)$ 将在 $\epsilon\to 0$ 时发散。唯有剪应力成对互等，微元才不会在无限小尺度上发生发散角加速。

## 4. 理想流体（Euler 方程）与涡旋动力学

Cauchy 动量方程对所有连续介质都成立，但包含 6 个独立的应力分量 $\sigma_{ij}$，方程尚未封闭。要得到可解的流体力学方程，必须给出应力张量与流场状态之间的**本构关系（constitutive relation）**。最简洁也最具几何深度的本构模型就是理想流体。

### 4.1 理想流体与 Euler 方程

**理想流体（ideal / inviscid fluid）**假设流体内部完全没有黏性摩擦，因此在运动状态下也无法承受任何切向剪应力。这意味着任意截面上的面力 $\mathbf{t}(\mathbf{n})$ 必须严格垂直于界面并指向内部（压力）：$\mathbf{t}(\mathbf{n}) = -P(\mathbf{x}, t)\mathbf{n}$，其中标量 $P(\mathbf{x},t)$ 称为**热力学压强（或静水压强）**。对照 $t_i = \sigma_{ij} n_j$，各向同性应力张量为

$$\sigma_{ij} = -P\,\delta_{ij}.$$

计算其散度 $\partial_j(-P\delta_{ij}) = -\partial_i P$，代入 Cauchy 动量方程，立即得到 Leonhard Euler 在 1757 年写下的 **Euler 方程**：

$$\boxed{\;\rho\left(\frac{\partial\mathbf{v}}{\partial t} + (\mathbf{v}\cdot\nabla)\mathbf{v}\right) = -\nabla P + \mathbf{F}.\;}$$

连同连续性方程，目前对 $(\rho, \mathbf{v}, P)$ 这 5 个未知场只有 4 条标量方程，仍需 1 条闭合条件：对不可压缩流体，闭合条件为 $\rho = \text{const}$（或 $D\rho/Dt = 0$，此时 $\nabla\cdot\mathbf{v} = 0$ 补足第 5 条方程，压强 $P$ 充当维持无散约束的未知场）；对可压缩无耗散绝热流，闭合条件为正压状态方程 $P = P(\rho)$（如理想气体等熵过程 $P \propto \rho^\gamma$）。

由于 Euler 方程关于空间坐标仅含一阶导数，在静止不可穿透的固体边界 $\partial\Omega$ 上，只能而且只需施加法向**无穿透边界条件（slip / impermeability condition）**：

$$\mathbf{v}\cdot\mathbf{n}\big\rvert_{\partial\Omega} = 0.$$

理想流体允许沿固壁以任意切向速度自由滑动——这一数学特征将在第 5–6 节与真实黏性流体的无滑移条件形成剧烈冲突。

### 4.2 涡量、Lamb 形式与 Bernoulli 定理

定义一个在流体动力学中地位堪比磁场的核心矢量场——**涡量（vorticity）**：

$$\boldsymbol\omega(\mathbf{x}, t) \equiv \nabla\times\mathbf{v}(\mathbf{x}, t).$$

我们在第 5.1 节会严格看到，$\boldsymbol\omega$ 恰好等于流体微团局部刚性旋转角速度的两倍。借助 Levi-Civita 符号的循环不变性与缩并恒等式 $\varepsilon_{ijk}\varepsilon_{jlm} = \varepsilon_{jki}\varepsilon_{jlm} = \delta_{kl}\delta_{im} - \delta_{km}\delta_{il}$，我们来拆解非线性对流项：

$$(\boldsymbol\omega\times\mathbf{v})_i = \varepsilon_{ijk}\omega_j v_k = \varepsilon_{jki}(\varepsilon_{jlm}\partial_l v_m) v_k = (\delta_{kl}\delta_{im} - \delta_{km}\delta_{il}) v_k\partial_l v_m = v_l\partial_l v_i - v_m\partial_i v_m.$$

注意到 $v_m\partial_i v_m = \partial_i\!\left(\frac{1}{2}\lvert\mathbf{v}\rvert^2\right)$，移项即得极其有用的矢量恒等式：

$$(\mathbf{v}\cdot\nabla)\mathbf{v} = \nabla\!\left(\frac{1}{2}\lvert\mathbf{v}\rvert^2\right) + \boldsymbol\omega\times\mathbf{v}.$$

考虑常密度（$\rho = \text{const}$）且体积力保守（$\mathbf{F} = -\rho\nabla\Phi$，例如重力势 $\Phi = gz$）的理想流体。将上式代入 Euler 方程并除以 $\rho$，整理为 **Lamb 形式**（又称 Gromeka–Lamb 形式）：

$$\boxed{\;\frac{\partial\mathbf{v}}{\partial t} + \boldsymbol\omega\times\mathbf{v} = -\nabla B, \qquad B \equiv \frac{P}{\rho} + \frac{1}{2}\lvert\mathbf{v}\rvert^2 + \Phi.\;}$$

这里 $B$ 称为 **Bernoulli 函数**（单位质量的压力能、动能与势能之和）。Lamb 形式直接把 **Bernoulli 定理**的两个经典版本一览无余地暴露出来：

**1. 定常流动（$\partial_t\mathbf{v} = \mathbf{0}$）**：方程简化为 $\boldsymbol\omega\times\mathbf{v} = -\nabla B$。两边与 $\mathbf{v}$ 点乘，因 $\mathbf{v}\cdot(\boldsymbol\omega\times\mathbf{v}) = 0$，立即得

$$\mathbf{v}\cdot\nabla B = 0.$$

也就是说，**在定常不可压缩理想流动中，$B = \frac{P}{\rho} + \frac{1}{2}\lvert\mathbf{v}\rvert^2 + \Phi$ 沿每一条流线保持常数**（流速越快处压强越低）。但必须注意：若流动有旋（$\boldsymbol\omega\neq\mathbf{0}$），不同流线上的常数可以不同！实际上，两边同时与 $\boldsymbol\omega$ 点乘亦得 $\boldsymbol\omega\cdot\nabla B = 0$，说明 $B$ 在由流线和涡线共同编织的二维曲面（Lamb 面）上是常数，垂直于该面则按 $-\boldsymbol\omega\times\mathbf{v}$ 变化。

**2. 无旋流动（$\boldsymbol\omega = \mathbf{0}$）**：在单连通区域内，无旋条件允许引入**速度势（velocity potential）** $\phi(\mathbf{x},t)$ 使 $\mathbf{v} = \nabla\phi$（连同不可压缩条件 $\nabla\cdot\mathbf{v}=0$ 立即化为线性 Laplace 方程 $\nabla^2\phi = 0$）。代入 Lamb 形式得 $\nabla(\partial_t\phi + B) = \mathbf{0}$，故甚至对非定常流动也在全流场一致成立：

$$\frac{\partial\phi}{\partial t} + \frac{P}{\rho} + \frac{1}{2}\lvert\mathbf{v}\rvert^2 + \Phi = C(t),$$

其中 $C(t)$ 仅依赖时间而与空间位置无关。

### 4.3 Kelvin 环量定理（正压流体的完整推导）

理想流体是否会无中生有地产生旋转？1869 年，Lord Kelvin（William Thomson）给出了一条在经典力学中与角动量守恒并肩的深刻守恒律。

设 $C_0$ 是初始流体区域 $\Omega_0$ 内的一条任意光滑闭合曲线，$C(t) = \Phi_t(C_0)$ 是由同一串流体质点在时刻 $t$ 构成的**随体闭合物质回路**。定义速度沿 $C(t)$ 的线积分为**环量（circulation）**：

$$\Gamma(t) \equiv \oint_{C(t)} \mathbf{v}(\mathbf{x}, t)\cdot\mathrm{d}\mathbf{l}.$$

由 Stokes 定理，若 $C(t)$ 围成一个光滑曲面 $S(t)$，则 $\Gamma(t) = \iint_{S(t)} \boldsymbol\omega\cdot\mathrm{d}\mathbf{S}$，即环量度量穿过回路的总涡通量。

**定理（Kelvin 环量定理）**：若理想流体满足两个条件——(i) 体积力保守，$\mathbf{F} = -\rho\nabla\Phi$（$\Phi$ 单值）；(ii) 流体是**正压的（barotropic）**，即压强仅为密度的函数 $P = P(\rho)$（常密度不可压缩流与等熵可压缩流均为特例）——则沿任意随体闭合物质回路的环量严格守恒：

$$\boxed{\;\frac{\mathrm{d}\Gamma}{\mathrm{d}t} = \frac{\mathrm{d}}{\mathrm{d}t}\oint_{C(t)} \mathbf{v}\cdot\mathrm{d}\mathbf{l} = 0.\;}$$

**严格证明**：首先处理正压条件。因 $P = P(\rho)$，可定义单值的**比压力势（对等熵流即比焓）**

$$h(\rho) \equiv \int_{\rho_{\mathrm{ref}}}^{\rho} \frac{P'(\tilde{\rho})}{\tilde{\rho}}\,\mathrm{d}\tilde{\rho}, \qquad \text{从而}\quad \frac{1}{\rho}\nabla P = \frac{P'(\rho)}{\rho}\nabla\rho = \nabla h.$$

（对常密度流体，$h = P/\rho$。）于是正压理想流体的 Euler 方程写作全梯度形式：

$$\frac{D\mathbf{v}}{Dt} = -\nabla(h + \Phi).$$

接着，为了精确地对移动且变形的积分路径 $C(t)$ 求时间导数，用周期参数 $s \in [0, 1]$ 将初始物质回路参数化为 $\mathbf{X}(s)$（满足 $\mathbf{X}(1) = \mathbf{X}(0)$）。时刻 $t$ 该闭合曲线的空间轨迹为 $\mathbf{x}(s, t) = \Phi_t(\mathbf{X}(s))$，切线微元为 $\mathrm{d}\mathbf{l} = \frac{\partial\mathbf{x}(s,t)}{\partial s}\,\mathrm{d}s$。这样环量写成定限积分，时间导数可以直接穿过积分号：

$$\frac{\mathrm{d}\Gamma}{\mathrm{d}t} = \frac{\mathrm{d}}{\mathrm{d}t}\int_0^1 \mathbf{v}\big(\mathbf{x}(s,t), t\big)\cdot\frac{\partial\mathbf{x}(s,t)}{\partial s}\,\mathrm{d}s = \int_0^1 \left[\frac{\partial}{\partial t}\mathbf{v}\big(\mathbf{x}(s,t), t\big)\cdot\frac{\partial\mathbf{x}}{\partial s} + \mathbf{v}\cdot\frac{\partial^2\mathbf{x}}{\partial t\partial s}\right]\mathrm{d}s.$$

仔细辨认方括号里的两项：

**第一项**：固定 $s$ 就是固定物质点 $\mathbf{X}(s)$，故 $\frac{\partial}{\partial t}\mathbf{v}(\mathbf{x}(s,t), t) = \frac{D\mathbf{v}}{Dt}$，代入正压 Euler 方程得

$$\frac{D\mathbf{v}}{Dt}\cdot\frac{\partial\mathbf{x}}{\partial s} = -\nabla(h + \Phi)\cdot\frac{\partial\mathbf{x}}{\partial s} = -\frac{\partial}{\partial s}\big(h + \Phi\big).$$

**第二项**：由于混合偏导可交换，$\frac{\partial^2\mathbf{x}}{\partial t\partial s} = \frac{\partial}{\partial s}\!\left(\frac{\partial\mathbf{x}}{\partial t}\right) = \frac{\partial\mathbf{v}}{\partial s}$，因此

$$\mathbf{v}\cdot\frac{\partial^2\mathbf{x}}{\partial t\partial s} = \mathbf{v}\cdot\frac{\partial\mathbf{v}}{\partial s} = \frac{\partial}{\partial s}\!\left(\frac{1}{2}\lvert\mathbf{v}\rvert^2\right).$$

合并两项，整个被积函数恰好是一个单值标量函数对弧参数 $s$ 的全导数：

$$\frac{\mathrm{d}\Gamma}{\mathrm{d}t} = \int_0^1 \frac{\partial}{\partial s}\!\left(\frac{1}{2}\lvert\mathbf{v}\rvert^2 - h - \Phi\right)\mathrm{d}s = \left[\frac{1}{2}\lvert\mathbf{v}\rvert^2 - h - \Phi\right]_{s=0}^{s=1} = 0.$$

证毕。$\square$

Kelvin 定理立刻给出一条重要推论（Lagrange 无旋保持定理）：若正压理想流体在初始时刻处处无旋（$\boldsymbol\omega = \mathbf{0}$），则所有闭合回路的初始环量均为零，此后任意时刻环量恒为零，从而流动**永远保持无旋**。反过来，自然界中产生旋涡必然借助破坏 Kelvin 定理假设的三大物理机制之一：**黏性耗散**（如绕翼型尾流与边界层分离）、**斜压效应**（非正压流体中 $\nabla\rho \times \nabla P \neq \mathbf{0}$，如海陆风和大气锋面气旋，见自检 2）、或**非保守体积力**（如地球自转参考系中的 Coriolis 力）。

### 4.4 涡量输运方程与 Helmholtz 涡旋定理

回到常密度不可压缩且体积力保守的理想流体，对 Lamb 形式 $\partial_t\mathbf{v} + \boldsymbol\omega\times\mathbf{v} = -\nabla B$ 两边取旋度。右端梯度之旋度恒为零，左端利用矢量恒等式

$$\nabla\times(\boldsymbol\omega\times\mathbf{v}) = (\mathbf{v}\cdot\nabla)\boldsymbol\omega - (\boldsymbol\omega\cdot\nabla)\mathbf{v} + \boldsymbol\omega(\nabla\cdot\mathbf{v}) - \mathbf{v}(\nabla\cdot\boldsymbol\omega).$$

由不可压缩性 $\nabla\cdot\mathbf{v} = 0$，以及任意旋度场天然无散 $\nabla\cdot\boldsymbol\omega = \nabla\cdot(\nabla\times\mathbf{v}) = 0$，后两项精确消失。由此得到三维不可压缩 Euler **涡量输运方程（vorticity equation）**：

$$\boxed{\;\frac{D\boldsymbol\omega}{Dt} \equiv \frac{\partial\boldsymbol\omega}{\partial t} + (\mathbf{v}\cdot\nabla)\boldsymbol\omega = (\boldsymbol\omega\cdot\nabla)\mathbf{v}.\;}$$

（若放宽为可压缩正压流体，保留 $\nabla\cdot\mathbf{v} = -\frac{1}{\rho}\frac{D\rho}{Dt}$ 一项，同理可得 Beltrami 方程 $\frac{D}{Dt}\!\left(\frac{\boldsymbol\omega}{\rho}\right) = \left(\frac{\boldsymbol\omega}{\rho}\cdot\nabla\right)\mathbf{v}$。）

把三维不可压缩涡量方程与一条无穷小**物质线元** $\delta\mathbf{l}(t) = \Phi_t(\mathbf{X}+\delta\mathbf{X}) - \Phi_t(\mathbf{X})$ 的演化方程并排对照，奇迹就会出现。对物质线元两端点速度做一阶展开：

$$\frac{D(\delta\mathbf{l})}{Dt} = \mathbf{v}(\mathbf{x}+\delta\mathbf{l}, t) - \mathbf{v}(\mathbf{x}, t) = (\delta\mathbf{l}\cdot\nabla)\mathbf{v} + O(\lvert\delta\mathbf{l}\rvert^2).$$

涡量矢量 $\boldsymbol\omega$ 与物质线元 $\delta\mathbf{l}$ 满足**完全相同的线性常微分方程**！由初值唯一性（显式解即 Cauchy 涡量公式 $\boldsymbol\omega(\Phi_t(\mathbf{X}), t) = F(\mathbf{X}, t)\boldsymbol\omega_0(\mathbf{X})$），如果初始时刻 $\boldsymbol\omega_0$ 沿某条曲线相切，那么在任意后续时刻 $\boldsymbol\omega$ 始终与这条随流体漂移变形的物质曲线相切。

这一几何事实连同 $\nabla\cdot\boldsymbol\omega = 0$ 与 Kelvin 定理，共同构成了 **Helmholtz 涡旋三定理**（1858）：

**1. 涡线冻结定理**：在正压理想流体中，由涡量切线编织而成的**涡线**始终由同一批流体质点构成，如同“冻结”在流体内部随波逐流。

**2. 涡管空间强度不变性**：由穿过某闭合小环的所有涡线围成的管状区域称为**涡管（vortex tube）**。由于 $\nabla\cdot\boldsymbol\omega = 0$，对一段涡管应用 Gauss 散度定理（侧面无涡通量），两截面的涡通量必然相等——即涡管环量强度 $\Gamma = \iint_S\boldsymbol\omega\cdot\mathrm{d}\mathbf{S}$ 沿管处处相同。由此推出：**涡管不能在流体内部凭空起止**，它必须自身闭合成涡环（如烟圈），或者延伸至流体边界或无穷远。

**3. 涡管时间强度守恒**：由 Kelvin 环量定理，随流体运动的涡管其环量强度 $\Gamma$ 永不随时间改变。

右端项 $(\boldsymbol\omega\cdot\nabla)\mathbf{v}$ 具有极其鲜明的几何意义——**涡拉伸（vortex stretching）**。设想一段细长不可压缩涡管，其横截面积为 $A(t)$、长度为 $\delta l(t)$。若局域速度场沿涡线方向存在正梯度，把这段物质线元拉长（$\delta l$ 增大），因为不可压缩体积 $A\,\delta l = \text{const}$ 必须守恒，涡管横截面 $A$ 必然成反比收缩；再由 Helmholtz 定理，涡管环量 $\Gamma \approx \lvert\boldsymbol\omega\rvert A = \text{const}$，于是涡量大小必须与拉伸长度成正比放大：

$$\lvert\boldsymbol\omega(t)\rvert \propto \frac{1}{A(t)} \propto \delta l(t).$$

（形象地说，就像花样滑冰运动员收拢双臂时转动惯量减小、角速度剧增。）特别注意维数的决定性差异：在**二维流动**中，速度在 $xy$ 平面内且不依赖 $z$，涡量 $\boldsymbol\omega = (0, 0, \omega_z)$ 严格垂直于流动平面，因此 $(\boldsymbol\omega\cdot\nabla)\mathbf{v} = \omega_z\partial_z\mathbf{v} \equiv \mathbf{0}$，**二维流体完全没有涡拉伸**，涡量沿质点直接守恒（$D\omega_z/Dt = 0$）！正是三维空间独有的涡拉伸机制，不断把大尺度旋涡撕扯成更细、更强的小尺度涡丝，成为三维湍流能量正向级串乃至三维 Euler/Navier–Stokes 方程是否会在有限时间爆破（blow-up）的核心难题。

### 4.5 几何附注：Arnold 的测地线诠释

站在理论力学全书的高度回望，理想流体并非孤立于拉格朗日与哈密顿体系之外。1966 年，V. I. Arnold 揭示了[第 3 章](03-rigid-body-motion.md)刚体力学与理想流体之间惊人的深层同构：

- 自由刚体的位形空间是有限维旋转群 $SO(3)$，动能 $T = \frac{1}{2}\boldsymbol\Omega\cdot\mathbf{I}\boldsymbol\Omega$ 在 $SO(3)$ 上定义了一个左不变黎曼度规，刚体自由转动的 Euler 方程就是 $SO(3)$ 上的测地线方程。
- 不可压缩理想流体的位形空间是所有保持体积元的流映射构成的无穷维 Lie 群 $\mathrm{SDiff}(\Omega)$（保体积微分同胚群，其 Lie 代数是无散且与边界相切的向量场空间）。流体的总动能 $T = \frac{1}{2}\rho\int_\Omega\lvert\mathbf{v}\rvert^2\,\mathrm{d}V$ 在 $\mathrm{SDiff}(\Omega)$ 上定义了一个**右不变黎曼度规**；不可压缩 Euler 方程恰好是该无穷维群上的**测地线方程**（Euler–Arnold 方程）！

在此几何图像中，压强 $P$ 不过是把流映射约束在“保体积子流形 $\mathrm{SDiff}(\Omega) \subset \mathrm{Diff}(\Omega)$”上的 Lagrange 乘子（呼应[第 12 章](12-constraints-dirac-theory.md)），而 **Kelvin 环量定理**的真正身份则是流映射右乘任意定常保体积变换（**粒子重标号对称性**，particle-relabelling symmetry：互换初始全同流体微团的标签不改变动能泛函）所对应的无穷维 Noether 守恒律。甚至连气候预报的极限也能在这个框架里算出来：Arnold 计算了 $\mathrm{SDiff}(\mathbb{T}^2)$ 的截面曲率，发现它在绝大多数方向上为负——负曲率流形上测地线的指数偏离，从几何根源上解释了流体流动对初值的极端敏感性（呼应[第 14 章](14-chaos-and-kam.md)的混沌）。

## 5. 牛顿黏性流体与 Navier–Stokes 方程

理想流体虽然优美，却会导出荒谬的 **d'Alembert 佯谬**：均匀定常不可压缩无旋流绕过任意封闭物体时，净阻力严格为零。解决这一佯谬、描绘真实流体拖曳与耗散的关键，是把被忽略的内部黏性摩擦重新请回本构关系。

### 5.1 速度梯度张量的分解：应变率与刚性旋转

黏性摩擦源于相邻流体层之间的相对滑动变形。考察空间点 $\mathbf{x}$ 附近相距 $\delta\mathbf{x}$ 两点之间的瞬时速度差：

$$\delta v_i = (\partial_j v_i)\,\delta x_j + O(\lvert\delta\mathbf{x}\rvert^2).$$

将二阶速度梯度张量 $\partial_j v_i$ 唯一地拆分为对称部分与反对称部分之和：

$$\partial_j v_i = S_{ij} + \Omega_{ij},$$

其中对称部分 $S_{ij}$ 称为**应变率张量（rate-of-strain tensor）**，反对称部分 $\Omega_{ij}$ 称为**旋转率张量（spin / vorticity tensor）**：

$$S_{ij} \equiv \frac{1}{2}(\partial_j v_i + \partial_i v_j) = S_{ji}, \qquad \Omega_{ij} \equiv \frac{1}{2}(\partial_j v_i - \partial_i v_j) = -\Omega_{ji}.$$

先看反对称部分 $\Omega_{ij}$ 的几何意义。三维反对称二阶张量只有 3 个独立分量，可以与涡量 $\omega_k = \varepsilon_{klm}\partial_l v_m$ 一一对应：利用 $\varepsilon_{ijk}\omega_k = \varepsilon_{ijk}\varepsilon_{klm}\partial_l v_m = \partial_i v_j - \partial_j v_i = -2\Omega_{ij}$，立即得到

$$\Omega_{ij} = -\frac{1}{2}\varepsilon_{ijk}\omega_k \quad\Longrightarrow\quad \Omega_{ij}\delta x_j = -\frac{1}{2}\varepsilon_{ijk}\omega_k\delta x_j = \left(\frac{1}{2}\boldsymbol\omega\times\delta\mathbf{x}\right)_i.$$

对照刚体运动学公式 $\delta\mathbf{v}_{\mathrm{rigid}} = \boldsymbol\Omega_{\mathrm{ang}}\times\delta\mathbf{x}$，可见 **$\Omega_{ij}$ 描述流体微团以瞬时角速度 $\boldsymbol\Omega_{\mathrm{ang}} = \frac{1}{2}\boldsymbol\omega$ 做纯粹的刚性旋转**——微团内任意两点间距离不变，分子层之间没有相对滑动。

真正改变流体微团形状和体积的，全部集中在对称的**应变率张量 $S_{ij}$** 中。将其进一步拆为迹（各向同性膨胀）与无迹（纯剪切变形）两部分：

$$S_{ij} = \underbrace{\left(S_{ij} - \frac{1}{3}(\nabla\cdot\mathbf{v})\delta_{ij}\right)}_{\text{纯剪切变形率（无迹）}} + \underbrace{\frac{1}{3}(\nabla\cdot\mathbf{v})\delta_{ij}}_{\text{各向同性体积膨胀率}},$$

其中迹 $S_{kk} = \partial_k v_k = \nabla\cdot\mathbf{v}$ 恰好是第 2.4 节给出的微元体积相对膨胀率。

### 5.2 各向同性线性牛顿本构关系

将总 Cauchy 应力张量分解为热力学各向同性压力与**黏性应力张量（viscous stress tensor）** $\tau_{ij}$：

$$\sigma_{ij} = -P\,\delta_{ij} + \tau_{ij}.$$

静止流体（$\mathbf{v}\equiv\mathbf{0}$）只存在静水压强，故 $\tau_{ij} = 0$。对于速度梯度不大、结构简单的常见流体（水、空气、甘油等，称为**牛顿流体**），基于四条基本物理原则即可唯一锁死 $\tau_{ij}$ 的数学形式：

**1. 线性响应**：在速度梯度一阶展开下，$\tau_{ij}$ 是 $\partial_l v_k$ 的齐次线性函数。

**2. 刚体旋转不产生黏性应力（参考系客观性）**：若整桶流体像刚体一样以恒定角速度整体旋转（$\mathbf{v} = \boldsymbol\Omega_0\times\mathbf{x}$），此时 $S_{ij} = 0$ 而 $\Omega_{ij} \neq 0$，流体分子间无任何相对滑动，不应产生耗散与黏性应力。因此 $\tau_{ij}$ 不能依赖反对称部分 $\Omega_{kl}$，只能是应变率张量 $S_{kl}$ 的线性函数：$\tau_{ij} = C_{ijkl} S_{kl}$。

**3. 空间各向同性**：流体在静止平衡态下没有优先方向，四阶比例系数张量 $C_{ijkl}$ 必须在三维旋转群 $SO(3)$ 下保持不变。群表示论（或直接张量分析）表明，最一般的各向同性四阶笛卡尔张量只能由 Kronecker 符号拼成三项线性组合：

$$C_{ijkl} = \lambda\,\delta_{ij}\delta_{kl} + \mu\,(\delta_{ik}\delta_{jl} + \delta_{il}\delta_{jk}) + \mu'\,(\delta_{ik}\delta_{jl} - \delta_{il}\delta_{jk}).$$

**4. 对称性缩并**：因 $S_{kl} = S_{lk}$ 对称，含 $\mu'$ 的反对称项与 $S_{kl}$ 缩并自动消失；同时其余两项天然保证 $\tau_{ij} = \tau_{ji}$，自动兼容角动量守恒！

由此唯一导出**牛顿流体本构方程**：

$$\boxed{\;\sigma_{ij} = -P\,\delta_{ij} + 2\mu S_{ij} + \lambda(\nabla\cdot\mathbf{v})\delta_{ij} = -P\,\delta_{ij} + \mu(\partial_j v_i + \partial_i v_j) + \lambda(\nabla\cdot\mathbf{v})\delta_{ij}.\;}$$

这里出现两个宏观物性系数：$\mu \gt 0$ 称为**动力剪切黏度（dynamic viscosity）**（单位 $\mathrm{Pa\cdot s} = \mathrm{kg\cdot m^{-1}\cdot s^{-1}}$），控制切向滑移阻力（例如在一维简单剪切流 $v_x(y)$ 中，$\tau_{xy} = \mu\,\partial_y v_x$，即牛顿内摩擦定律）；第二黏度 $\lambda$ 与**体积黏度（bulk viscosity）** $\zeta \equiv \lambda + \frac{2}{3}\mu \ge 0$ 相关，将上式按纯剪切与体积膨胀改写即得 $\tau_{ij} = 2\mu\big(S_{ij} - \frac{1}{3}(\nabla\cdot\mathbf{v})\delta_{ij}\big) + \zeta(\nabla\cdot\mathbf{v})\delta_{ij}$。对单原子理想气体，动理论给出 $\zeta = 0$（Stokes 假设 $\lambda = -\frac{2}{3}\mu$）；而在不可压缩流动中 $\nabla\cdot\mathbf{v} = 0$，$\lambda$ 项彻底退出舞台。

### 5.3 不可压缩 Navier–Stokes 方程的推导

考虑常密度（$\rho = \text{const}$）、常黏度（$\mu = \text{const}$）的不可压缩牛顿流体（$\nabla\cdot\mathbf{v} = \partial_k v_k = 0$）。此时应力张量简化为 $\sigma_{ij} = -P\delta_{ij} + 2\mu S_{ij}$。显式计算黏性应力张量的散度：

$$\partial_j(2\mu S_{ij}) = \mu\,\partial_j(\partial_j v_i + \partial_i v_j) = \mu\,\partial_j\partial_j v_i + \mu\,\partial_i(\partial_j v_j).$$

因为不可压缩条件保证了 $\partial_j v_j = \nabla\cdot\mathbf{v} = 0$，第二项精确为零，仅剩拉普拉斯算子 $\nabla^2 v_i = \partial_j\partial_j v_i$：

$$\partial_j(2\mu S_{ij}) = \mu\nabla^2 v_i.$$

代入 Cauchy 动量方程 $\rho\frac{Dv_i}{Dt} = -\partial_i P + \mu\nabla^2 v_i + F_i$，两边同除以常数密度 $\rho$，引入**运动黏度（kinematic viscosity）** $\nu \equiv \mu/\rho$（量纲为 $[L^2 T^{-1}]$，正是动量在空间中的扩散系数）与单位质量体积力 $\mathbf{f} \equiv \mathbf{F}/\rho$，得到流体力学的核心控制方程——**不可压缩 Navier–Stokes 方程**：

$$\boxed{\;\frac{\partial\mathbf{v}}{\partial t} + (\mathbf{v}\cdot\nabla)\mathbf{v} = -\frac{1}{\rho}\nabla P + \nu\nabla^2\mathbf{v} + \mathbf{f}, \qquad \nabla\cdot\mathbf{v} = 0.\;}$$

关于这组方程，有两条核心结构性质值得立即点明：

**1. 黏性涡量方程**：在保守外力（$\nabla\times\mathbf{f} = \mathbf{0}$）下对 Navier–Stokes 方程两边取旋度，由于旋度与拉普拉斯算子可交换，立即得到含黏性的涡量输运方程：

$$\frac{\partial\boldsymbol\omega}{\partial t} + (\mathbf{v}\cdot\nabla)\boldsymbol\omega = (\boldsymbol\omega\cdot\nabla)\mathbf{v} + \nu\nabla^2\boldsymbol\omega.$$

黏性项 $\nu\nabla^2\boldsymbol\omega$ 恰好是一个热传导型的**扩散项**：它使集中的涡量向外弥散、抹平尖锐速度梯度，从而破坏了理想流体的 Kelvin 环量守恒与涡线冻结。

**2. 压强的非局域椭圆角色**：对不可压缩 Navier–Stokes 方程两边取散度，因 $\nabla\cdot(\partial_t\mathbf{v}) = 0$ 且 $\nabla\cdot(\nabla^2\mathbf{v}) = 0$，黏性项和时间导数项全部消失，只留下关于压强的 **Poisson 方程**：

$$-\frac{1}{\rho}\nabla^2 P = \nabla\cdot\big((\mathbf{v}\cdot\nabla)\mathbf{v}\big) - \nabla\cdot\mathbf{f} = (\partial_i v_j)(\partial_j v_i) - \nabla\cdot\mathbf{f}.$$

这意味着在不可压缩模型中（等价于声速 $c_s \to \infty$ 的极限），压强不再由局域密度决定，而是通过求解椭圆型方程**瞬时感知整个流场与边界**，扮演把速度场实时投影回无散空间 $\nabla\cdot\mathbf{v} = 0$ 的 Lagrange 乘子。

### 5.4 微观起源：与 Boltzmann 输运方程的衔接

宏观连续介质力学仅靠对称性就能锁定牛顿本构律的形式，却无法预言黏度系数 $\mu$ 的大小，也无法回答它为何随温度变化。真正的微观闭合来自非平衡统计力学，详见 [热统书第 26 章](../../thermal-physics/docs/26-boltzmann-transport-equation.md)。

对于稀薄气体，单粒子相空间分布函数 $f(\mathbf{r}, \mathbf{p}, t)$ 满足 Boltzmann 输运方程。对 $f$ 取质量、动量与能量的速度矩，便能直接导出宏观守恒方程；动量方程中的微观应力张量正是分子相对热运动速度 $\mathbf{c} = \mathbf{v}_{\mathrm{mol}} - \mathbf{v}$ 的二阶动量通量 $\sigma_{ij} = -\int m c_i c_j f\,\mathrm{d}^3p$。当以 Knudsen 数 $\mathrm{Kn} = \ell_{\mathrm{mfp}}/L \ll 1$ 作为小参数做 **Chapman–Enskog 渐近展开** $f = f^{(0)} + f^{(1)} + \cdots$ 时，宏观流体力学呈现出清晰的层级结构：

- **零阶近似（$f = f^{(0)}$，局域 Maxwell–Boltzmann 平衡分布）**：热速度各向同性，非对角动量通量为零，$\sigma_{ij}^{(0)} = -P\delta_{ij}$，精确导出**无黏 Euler 方程**。
- **一阶近似（$f = f^{(0)} + f^{(1)}$）**：空间速度梯度使分布函数偏离局域平衡，碰撞项以平均碰撞时间 $\tau_{\mathrm{coll}}$ 将其拉回平衡，一阶修正满足 $f^{(1)} \propto -\tau_{\mathrm{coll}} c_i c_j S_{ij} f^{(0)}$。代入应力积分后，精确导出**牛顿本构关系** $\tau_{ij} = 2\mu S_{ij}$ 与 Navier–Stokes 方程，并给出稀薄气体剪切黏度的微观公式：

$$\mu \sim \rho \bar{v} \ell_{\mathrm{mfp}},$$

其中 $\bar{v} \sim \sqrt{k_B T / m}$ 为分子平均热速率。由于平均自由程 $\ell_{\mathrm{mfp}} \propto 1/n$ 与密度 $\rho = mn$ 乘积相消，动理论作出了一个曾震惊 19 世纪物理学界的反直觉预言（Maxwell 定律）：在宽广压强范围内，气体的动力黏度 $\mu$ 与压强无关，且随温度升高而增大（$\mu \propto \sqrt{T}$）；而液体黏性主要来自邻近分子越过势垒的活化跳跃，因此随温度升高呈指数下降。

### 5.5 无滑移边界条件的物理起源

从 Euler 方程过渡到 Navier–Stokes 方程，空间最高导数阶数从一阶跃升为二阶（$\nu\nabla^2\mathbf{v}$），因此仅规定法向速度 $\mathbf{v}\cdot\mathbf{n} = 0$ 不再足以唯一确定解，必须在固壁边界上对速度的全部三个分量施加条件。对于静止刚性壁面 $\partial\Omega$，宏观流体力学的标准边界条件是**无滑移条件（no-slip boundary condition）**：

$$\boxed{\;\mathbf{v}\big\rvert_{\partial\Omega} = \mathbf{0}\;}$$

（若壁面自身以速度 $\mathbf{u}_w$ 运动，则流体紧贴壁面处随之同步运动：$\mathbf{v}\rvert_{\partial\Omega} = \mathbf{u}_w$）。

无滑移条件不是纯数学假设，而是分子尺度碰撞平衡的宏观结果。真实固体表面在纳米尺度上凹凸不平，且壁面原子与近壁流体分子之间存在短程吸引作用（范德华力与吸附势阱）。碰撞到壁面的流体分子被短暂捕获并经历多次无规散射后重新释放，其出射方向近似失去入射前的切向动量记忆（漫反射热适应），因此在壁面处的平均切向速度趋近于壁面速度。

更精细的动理论分析表明，在紧贴壁面、厚度约为几个平均自由程的 **Knudsen 层**内，流体切向速度实际上存在一个微小的 **Maxwell 滑移速度** $u_{\mathrm{slip}} \sim \ell_{\mathrm{mfp}}\,\frac{\partial v_\parallel}{\partial n}$。将其与宏观流速 $U$ 比较（估计 $\partial_n v_\parallel \sim U/L$）：

$$\frac{u_{\mathrm{slip}}}{U} \sim \frac{\ell_{\mathrm{mfp}}}{L} = \mathrm{Kn}.$$

因此在连续介质极限 $\mathrm{Kn} \ll 1$ 下，相对滑移速度趋近于零，无滑移边界条件以极高精度成立。唯有在稀薄气体、超高海拔飞行器或超疏水微纳流道（$\mathrm{Kn} \gtrsim 0.01$）中，才需要改用带滑移长度 $b$ 的 Navier 滑移条件 $v_\parallel = b\,\partial_n v_\parallel$。

## 6. 动力学相似性、雷诺数与黏性能量耗散

### 6.1 无量纲化与雷诺数

Navier–Stokes 方程是非线性偏微分方程组，除极少数高度对称情形（见自检 4）外无法写出解析解。理解其物理行为的第一把钥匙是**量纲分析与无量纲化**。

考虑无外力（$\mathbf{f} = \mathbf{0}$）的不可压缩流动，设几何外形的典型长度为 $L$，来流或边界驱动的典型速度为 $U$。据此构造对流特征时间 $T = L/U$ 与惯性压力尺度 $P_0 = \rho U^2$，定义全部无量纲变量：

$$\tilde{\mathbf{x}} = \frac{\mathbf{x}}{L}, \qquad \tilde{t} = \frac{U}{L}t, \qquad \tilde{\mathbf{v}} = \frac{\mathbf{v}}{U}, \qquad \tilde{P} = \frac{P}{\rho U^2}.$$

利用链式法则 $\partial_t = \frac{U}{L}\partial_{\tilde{t}}$、$\nabla = \frac{1}{L}\tilde{\nabla}$、$\nabla^2 = \frac{1}{L^2}\tilde{\nabla}^2$，代入不可压缩 Navier–Stokes 方程：

$$\frac{U^2}{L}\left[\frac{\partial\tilde{\mathbf{v}}}{\partial\tilde{t}} + (\tilde{\mathbf{v}}\cdot\tilde{\nabla})\tilde{\mathbf{v}}\right] = -\frac{U^2}{L}\tilde{\nabla}\tilde{P} + \frac{\nu U}{L^2}\tilde{\nabla}^2\tilde{\mathbf{v}}.$$

两边同除以惯性加速度尺度 $U^2/L$，得到无量纲 Navier–Stokes 方程：

$$\boxed{\;\frac{\partial\tilde{\mathbf{v}}}{\partial\tilde{t}} + (\tilde{\mathbf{v}}\cdot\tilde{\nabla})\tilde{\mathbf{v}} = -\tilde{\nabla}\tilde{P} + \frac{1}{\mathrm{Re}}\tilde{\nabla}^2\tilde{\mathbf{v}}, \qquad \tilde{\nabla}\cdot\tilde{\mathbf{v}} = 0.\;}$$

方程中所有材料参数与几何尺寸合并为**唯一一个无量纲控制参数**——**雷诺数（Reynolds number）**（Osborne Reynolds, 1883）：

$$\mathrm{Re} \equiv \frac{U L}{\nu} = \frac{\rho U L}{\mu}.$$

比较方程中非线性对流项与黏性扩散项的量级，可见雷诺数的核心物理含义就是**惯性力与黏性力之比**：

$$\frac{\lvert(\mathbf{v}\cdot\nabla)\mathbf{v}\rvert}{\lvert\nu\nabla^2\mathbf{v}\rvert} \sim \frac{U^2/L}{\nu U/L^2} = \frac{UL}{\nu} = \mathrm{Re}.$$

这一无量纲化直接确立了**动力学相似性原理（dynamical similarity）**：只要两个几何形状相似的系统具有相同的雷诺数（以及相应的无量纲初边值条件），它们的无量纲速度场与压力系数分布就完全相同。工程师正是据此在风洞中用缩比飞机模型（增大风速或流体密度以匹配实机雷诺数）来准确测量真实升力与阻力。

### 6.2 低 $\mathrm{Re}$ 极限（Stokes 流）与高 $\mathrm{Re}$ 极限（边界层与湍流）

雷诺数的数量级横跨十余个量级（游动细菌 $\mathrm{Re}\sim 10^{-5}$，人体游泳 $\mathrm{Re}\sim 10^6$，大型客机机翼 $\mathrm{Re}\sim 10^7$），两个极端极限呈现出截然相反的物理世界：

**低雷诺数极限（$\mathrm{Re} \ll 1$，Stokes 蠕动流）**：此时黏性力完全压倒惯性力。由于压力梯度必须与黏性项而非惯性项平衡，应改取黏性压力尺度 $P_v = \mu U/L = \mathrm{Re}^{-1}\rho U^2$（即令 $\hat{P} = \mathrm{Re}\,\tilde{P}$）。将无量纲方程乘以 $\mathrm{Re}$ 后令 $\mathrm{Re} \to 0$，非线性对流项与局域惯性项全部消去，退化为完全线性的 **Stokes 方程**（写回有量纲形式）：

$$-\nabla P + \mu\nabla^2\mathbf{v} + \mathbf{F} = \mathbf{0}, \qquad \nabla\cdot\mathbf{v} = 0.$$

Stokes 方程不含时间导数且关于 $(\mathbf{v}, P)$ 线性，由此产生一条极其反直觉的性质——**运动学时间可逆性**：若将驱动边界的运动轨迹严格按时间倒放，流体质点会精确原路退回初始位置。E. M. Purcell 著名的“扇贝定理”即源于此：在低雷诺数微米世界里，只做往复对称开合动作的刚性扇贝永远无法净前进，微生物必须依靠打破时间反演对称性的螺旋鞭毛转动才能游动。

**高雷诺数极限（$\mathrm{Re} \gg 1$，奇异摄动与湍流）**：表面上看，当 $\mathrm{Re}\to\infty$ 时系数 $1/\mathrm{Re}\to 0$，似乎可以直接划掉黏性项回到 Euler 方程。然而，由于 $1/\mathrm{Re}$ 乘在**最高阶空间导数** $\tilde{\nabla}^2\tilde{\mathbf{v}}$ 之前，这是一个经典的**奇异摄动（singular perturbation）**问题：扔掉最高阶导数后，方程失去满足无滑移条件 $\mathbf{v}\rvert_{\partial\Omega}=\mathbf{0}$ 的能力！

Ludwig Prandtl 在 1904 年破解了这一矛盾：在大块主流区中黏性确实可以忽略，流动近似服从 Euler 方程；但在紧贴固壁的一层极薄区域——**边界层（boundary layer）**——内，法向速度梯度大到足以让黏性项重新与惯性项平起平坐。设边界层厚度为 $\delta$，由对流项 $U^2/L$ 与法向黏性扩散项 $\nu U/\delta^2$ 平衡，立得边界层厚度标度：

$$\frac{\delta}{L} \sim \frac{1}{\sqrt{\mathrm{Re}}}.$$

随着 $\mathrm{Re}$ 进一步升高，边界层内强烈集中的涡量在逆压梯度下从壁面剥离并进入主流，光滑的层流对微小扰动失稳，非线性对流项通过三维涡拉伸把动能从大尺度不断输运到极小尺度，最终涌现出在时空上高度无序、多尺度耦合的**湍流（turbulence）**。

### 6.3 动能平衡方程与黏性耗散的精确推导

黏性摩擦将宏观机械动能不可逆地转化为分子无规热运动（内能）。下面在一般三维有界固定区域 $\Omega$ 上严格推导不可压缩牛顿流体的总动能平衡方程。假设边界 $\partial\Omega$ 上满足静止**无滑移条件** $\mathbf{v}\rvert_{\partial\Omega} = \mathbf{0}$（或者流动定义在周期盒子 $\Omega = \mathbb{T}^3$ 上，所有边界面积分自动抵消）。

将 Cauchy 动量方程 $\rho\frac{Dv_i}{Dt} = \partial_j\sigma_{ij} + F_i$ 两边与速度分量 $v_i$ 缩并，并在 $\Omega$ 上积分：

$$\int_\Omega \rho v_i\frac{Dv_i}{Dt}\,\mathrm{d}V = \int_\Omega v_i\,\partial_j\sigma_{ij}\,\mathrm{d}V + \int_\Omega F_i v_i\,\mathrm{d}V.$$

**处理左边**：利用 $v_i\frac{Dv_i}{Dt} = \frac{D}{Dt}\!\left(\frac{1}{2}\lvert\mathbf{v}\rvert^2\right)$ 及不可压缩性 $\nabla\cdot\mathbf{v} = 0$，展开并应用 Gauss 散度定理：

$$\int_\Omega \rho\left[\partial_t\!\left(\frac{1}{2}\lvert\mathbf{v}\rvert^2\right) + \nabla\cdot\!\left(\frac{1}{2}\lvert\mathbf{v}\rvert^2\mathbf{v}\right)\right]\mathrm{d}V = \frac{\mathrm{d}}{\mathrm{d}t}\int_\Omega \frac{1}{2}\rho\lvert\mathbf{v}\rvert^2\,\mathrm{d}V + \oint_{\partial\Omega}\frac{1}{2}\rho\lvert\mathbf{v}\rvert^2(\mathbf{v}\cdot\mathbf{n})\,\mathrm{d}S.$$

由无滑移（或周期）边界条件，面积分严格为零，左边恰好等于流体总动能 $E_{\mathrm{kin}}(t) \equiv \int_\Omega \frac{1}{2}\rho\lvert\mathbf{v}\rvert^2\,\mathrm{d}V$ 的时间变化率。

**处理右边应力项**：利用乘积法则 $v_i\partial_j\sigma_{ij} = \partial_j(v_i\sigma_{ij}) - (\partial_j v_i)\sigma_{ij}$ 做分部积分：

$$\int_\Omega v_i\,\partial_j\sigma_{ij}\,\mathrm{d}V = \oint_{\partial\Omega} v_i\sigma_{ij} n_j\,\mathrm{d}S - \int_\Omega (\partial_j v_i)\sigma_{ij}\,\mathrm{d}V.$$

同样地，在无滑移（$v_i\rvert_{\partial\Omega} = 0$）或周期边界条件下，边界应力做功项 $\oint_{\partial\Omega} v_i\sigma_{ij} n_j\,\mathrm{d}S = 0$。接着将 $\partial_j v_i = S_{ij} + \Omega_{ij}$ 与不可压缩牛顿应力 $\sigma_{ij} = -P\delta_{ij} + 2\mu S_{ij}$ 代入体积分：

$$(\partial_j v_i)\sigma_{ij} = (S_{ij} + \Omega_{ij})(-P\delta_{ij} + 2\mu S_{ij}).$$

利用三条代数性质逐项化简：

1. 反对称张量 $\Omega_{ij}$ 与对称张量 $\sigma_{ij}$ 缩并恒为零（$\Omega_{ij}\sigma_{ij} = 0$）；
2. 压力项与应变率缩并得 $-P S_{ij}\delta_{ij} = -P S_{ii} = -P(\nabla\cdot\mathbf{v}) = 0$（不可压缩流中压力做总功为零，压力只在不同流体微团之间重新分配能量）；
3. 唯一存活的是黏性耗散密度 $2\mu S_{ij} S_{ij} = 2\mu\lvert S\rvert^2 \ge 0$（其中记 Frobenius 范数平方 $\lvert S\rvert^2 \equiv S_{ij} S_{ij}$）。

整合左右两边，即得不可压缩牛顿流体精确的**总动能平衡方程**：

$$\boxed{\;\frac{\mathrm{d}}{\mathrm{d}t}\int_\Omega \frac{1}{2}\rho\lvert\mathbf{v}\rvert^2\,\mathrm{d}V = -\mu\int_\Omega 2\lvert S\rvert^2\,\mathrm{d}V + \int_\Omega \mathbf{F}\cdot\mathbf{v}\,\mathrm{d}V.\;}$$

这一定理与热力学第二定律严丝合缝：因为 $\lvert S\rvert^2 = \sum_{i,j} S_{ij}^2 \ge 0$，保证孤立流体不会自发产生宏观动能（熵增要求耗散非负）的充要条件正是动力黏度 $\mu \ge 0$。在无外力驱动（$\mathbf{F} = \mathbf{0}$）时，总动能随时间单调衰减，直至速度场处处为零、机械能全部耗散为热。

### 6.4 耗散积分恒等式与单位质量能耗率 $\varepsilon$

上面导出的黏性耗散积分 $-\mu\int_\Omega 2\lvert S\rvert^2\,\mathrm{d}V$ 还可以借助分部积分改写成两种在偏微分方程分析与湍流理论中更为常用的等价形式。下面给出显式证明。

**第一步：证明 $2\int_\Omega \lvert S\rvert^2\,\mathrm{d}V = \int_\Omega \lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}V$**。按定义直接展开 $2\lvert S\rvert^2$（记 $\lvert\nabla\mathbf{v}\rvert^2 \equiv (\partial_j v_i)(\partial_j v_i)$）：

$$2\lvert S\rvert^2 = 2 S_{ij} S_{ij} = \frac{1}{2}(\partial_i v_j + \partial_j v_i)(\partial_i v_j + \partial_j v_i) = (\partial_j v_i)(\partial_j v_i) + (\partial_i v_j)(\partial_j v_i) = \lvert\nabla\mathbf{v}\rvert^2 + (\partial_i v_j)(\partial_j v_i).$$

考察交叉项 $(\partial_i v_j)(\partial_j v_i)$ 在 $\Omega$ 上的积分。改写为全散度并利用不可压缩条件 $\partial_i v_i = 0$：

$$(\partial_i v_j)(\partial_j v_i) = \partial_i(v_j\,\partial_j v_i) - v_j\,\partial_i\partial_j v_i = \partial_i(v_j\,\partial_j v_i) - v_j\,\partial_j(\partial_i v_i) = \partial_i(v_j\,\partial_j v_i).$$

对其在 $\Omega$ 上积分并应用 Gauss 散度定理：

$$\int_\Omega (\partial_i v_j)(\partial_j v_i)\,\mathrm{d}V = \oint_{\partial\Omega} n_i v_j(\partial_j v_i)\,\mathrm{d}S = 0,$$

因为无滑移边界上 $v_j\rvert_{\partial\Omega} = 0$（而周期边界上相对边面的法向相反、通量精确抵消）。因此立刻得到

$$2\int_\Omega \lvert S\rvert^2\,\mathrm{d}V = \int_\Omega \lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}V.$$

**第二步：证明 $\int_\Omega \lvert\boldsymbol\omega\rvert^2\,\mathrm{d}V = \int_\Omega \lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}V$**。直接展开涡量模方：

$$\lvert\boldsymbol\omega\rvert^2 = (\varepsilon_{ijk}\partial_j v_k)(\varepsilon_{ilm}\partial_l v_m) = (\delta_{jl}\delta_{km} - \delta_{jm}\delta_{kl})(\partial_j v_k)(\partial_l v_m) = (\partial_j v_k)(\partial_j v_k) - (\partial_j v_k)(\partial_k v_j).$$

也就是 $\lvert\boldsymbol\omega\rvert^2 = \lvert\nabla\mathbf{v}\rvert^2 - (\partial_j v_k)(\partial_k v_j)$。在 $\Omega$ 上积分，交叉项积分为零（与第一步完全相同的边界项），从而证明了无滑移或周期边界下不可压缩流的三重**全局耗散恒等式**：

$$\boxed{\;2\int_\Omega \lvert S\rvert^2\,\mathrm{d}V = \int_\Omega \lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}V = \int_\Omega \lvert\boldsymbol\omega\rvert^2\,\mathrm{d}V.\;}$$

（须特别提醒：这三个量仅在满足上述边界条件的**全区域积分**下相等，在局部逐点上并不相等，详见自检 5。）

记空间平均算符为 $\langle g\rangle \equiv \frac{1}{\lvert\Omega\rvert}\int_\Omega g\,\mathrm{d}V$，将总黏性耗散功率除以流体总质量 $\rho\lvert\Omega\rvert$，便得到**单位质量动能耗散率（energy dissipation rate per unit mass）** $\varepsilon$：

$$\boxed{\;\varepsilon \equiv 2\nu\langle\lvert S\rvert^2\rangle = \nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle = \nu\langle\lvert\boldsymbol\omega\rvert^2\rangle.\;}$$

这条精炼的公式直接打开了两扇通往现代数学与物理前沿的大门：

- **偏微分方程的正则性理论**：将无外力的动能平衡方程对时间从 $0$ 积分到 $T$ 并除以 $\rho$，立得能量恒等式 $\frac{1}{2}\int_\Omega\lvert\mathbf{v}(T)\rvert^2\,\mathrm{d}V + \nu\int_0^T\int_\Omega\lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}V\,\mathrm{d}t = \frac{1}{2}\int_\Omega\lvert\mathbf{v}_0\rvert^2\,\mathrm{d}V$。这正是 1934 年 Jean Leray 构造三维 Navier–Stokes 方程全局弱解的基石，也直指克雷数学研究所七大千禧年难题之一——三维不可压缩 Navier–Stokes 方程光滑解是否全局存在且唯一，详见 [分析与偏微分方程第 6 章](../../analysis-pde/docs/06-heat-stokes-navier-stokes-pde.md)。
- **湍流与反常耗散**：在极高雷诺数（$\nu\to 0$）的充分发展三维湍流中，实验和直接数值模拟一致表明，单位质量耗散率 $\varepsilon = \nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle$ 并**不**随 $\nu\to 0$ 而趋于零，反而趋近于一个与黏度无关的有限正常数 $\varepsilon \sim U^3/L \gt 0$——这就是**反常耗散（anomalous dissipation）**。由上式立即推出，随着 $\nu\to 0$，流体必须借助三维涡拉伸自动制造出越来越细小的旋涡，使得平均涡量平方（拟能 enstrophy）按 $\langle\lvert\boldsymbol\omega\rvert^2\rangle = \varepsilon/\nu \to \infty$ 发散！这一深刻现象正是 Kolmogorov 1941 年湍流标度理论与 Onsager 猜想的起点，详见 [分析与偏微分方程第 7 章](../../analysis-pde/docs/07-turbulence-kolmogorov-anomalous-dissipation.md)。

## 小结

本章从连续介质假设出发，沿着“运动学 → 普遍守恒律 → 本构闭合 → 几何与耗散结构”的主线，建立起经典流体力学的完整理论骨架：

| 核心模块 | 关键方程 / 定理 | 物理本质与适用条件 |
| :--- | :--- | :--- |
| 运动学与输运 | $\frac{D}{Dt} = \partial_t + (\mathbf{v}\cdot\nabla)$，$\frac{\mathrm{d}J}{\mathrm{d}t} = (\nabla\cdot\mathbf{v})J$ | 连接 Lagrange 质点追踪与 Euler 空间场描述；Reynolds 输运定理 |
| 普遍守恒律 | $\partial_t\rho + \nabla\cdot(\rho\mathbf{v})=0$；$\rho\frac{D\mathbf{v}}{Dt}=\nabla\cdot\boldsymbol\sigma+\mathbf{F}$；$\sigma_{ij}=\sigma_{ji}$ | 适用于一切无内禀力偶的连续介质；不可压缩即 $\nabla\cdot\mathbf{v}=0$ |
| 理想流体 | $\rho\frac{D\mathbf{v}}{Dt}=-\nabla P+\mathbf{F}$；$\frac{\mathrm{d}\Gamma}{\mathrm{d}t}=0$；$\frac{D\boldsymbol\omega}{Dt}=(\boldsymbol\omega\cdot\nabla)\mathbf{v}$ | $\sigma_{ij}=-P\delta_{ij}$；正压流环量守恒、涡线冻结、三维涡拉伸；$\mathrm{SDiff}(\Omega)$ 测地流 |
| 牛顿黏性流体 | $\partial_t\mathbf{v}+(\mathbf{v}\cdot\nabla)\mathbf{v}=-\frac{1}{\rho}\nabla P+\nu\nabla^2\mathbf{v}+\mathbf{f}$ | 线性各向同性本构 $\tau_{ij}=2\mu S_{ij}$；无滑移边界 $\mathbf{v}\rvert_{\partial\Omega}=\mathbf{0}$；Chapman–Enskog 一阶闭合 |
| 相似性与耗散 | $\mathrm{Re}=UL/\nu$；$\varepsilon = 2\nu\langle\lvert S\rvert^2\rangle = \nu\langle\lvert\nabla\mathbf{v}\rvert^2\rangle = \nu\langle\lvert\boldsymbol\omega\rvert^2\rangle$ | 低 $\mathrm{Re}$ 线性可逆 Stokes 流；高 $\mathrm{Re}$ 奇异摄动、边界层与反常耗散 |

## 自检问题

**1.** 考虑三维空间中的定常速度场 $\mathbf{v}(x, y, z) = (\alpha x,\, \alpha y,\, -2\alpha z)$，其中 $\alpha \gt 0$ 为常数（这是描述流体垂直撞击 $z=0$ 平面后向四周散开的轴对称驻点流模型）。(a) 验证该流场不可压缩；(b) 求解流映射 $\Phi_t(\mathbf{X})$ 并直接计算其 Jacobian 行列式 $J(\mathbf{X},t)$，核对 Euler 展开公式；(c) 分别用欧拉公式 $\mathbf{a} = (\mathbf{v}\cdot\nabla)\mathbf{v}$ 与 Lagrange 二阶时间导数计算质点加速度；(d) 假设该流体为常密度 $\rho$ 的无外力理想流体，求全空间的压强分布 $P(x,y,z)$（设原点压强为 $P_0$）。

<details markdown="1">
<summary>点击显示答案</summary>

**(a) 不可压缩验证**：直接求散度：

$$\nabla\cdot\mathbf{v} = \frac{\partial(\alpha x)}{\partial x} + \frac{\partial(\alpha y)}{\partial y} + \frac{\partial(-2\alpha z)}{\partial z} = \alpha + \alpha - 2\alpha = 0.$$

因此流动严格不可压缩。

**(b) 流映射与 Jacobian**：流映射满足常微分方程组 $\dot{x} = \alpha x$、$\dot{y} = \alpha y$、$\dot{z} = -2\alpha z$，初值 $(x(0), y(0), z(0)) = (X, Y, Z)$。直接积分得

$$\Phi_t(X, Y, Z) = \left(X\mathrm{e}^{\alpha t},\; Y\mathrm{e}^{\alpha t},\; Z\mathrm{e}^{-2\alpha t}\right).$$

变形梯度矩阵为对角阵 $F = \mathrm{diag}(\mathrm{e}^{\alpha t}, \mathrm{e}^{\alpha t}, \mathrm{e}^{-2\alpha t})$，其 Jacobian 行列式为

$$J(\mathbf{X}, t) = \det F = \mathrm{e}^{\alpha t}\cdot \mathrm{e}^{\alpha t}\cdot \mathrm{e}^{-2\alpha t} = 1,$$

满足 $\mathrm{d}J/\mathrm{d}t = 0 = (\nabla\cdot\mathbf{v})J$，与 Euler 展开公式完全吻合。

**(c) 加速度对比**：在 Euler 描述中，因 $\partial_t\mathbf{v} = \mathbf{0}$，加速度完全来自对流项：

$$a_x = (\mathbf{v}\cdot\nabla)v_x = (\alpha x)\alpha = \alpha^2 x, \qquad a_y = \alpha^2 y, \qquad a_z = (-2\alpha z)(-2\alpha) = 4\alpha^2 z.$$

在 Lagrange 描述中，对 $\Phi_t(\mathbf{X})$ 求二次时间导数：

$$\frac{\partial^2\Phi_t}{\partial t^2} = \left(\alpha^2 X\mathrm{e}^{\alpha t},\; \alpha^2 Y\mathrm{e}^{\alpha t},\; 4\alpha^2 Z\mathrm{e}^{-2\alpha t}\right) = \left(\alpha^2 x,\; \alpha^2 y,\; 4\alpha^2 z\right).$$

两者严格一致，直观展示了定常流中质点如何因空间速度梯度产生非零加速度。

**(d) 压强分布**：验证涡量 $\boldsymbol\omega = \nabla\times\mathbf{v} = \mathbf{0}$，故流动是定常无旋理想流。由 Bernoulli 定理，全空间处处有 $P/\rho + \frac{1}{2}\lvert\mathbf{v}\rvert^2 = \text{const}$。在原点 $(0,0,0)$ 处速度为零、压强为 $P_0$，因此

$$P(x,y,z) = P_0 - \frac{1}{2}\rho\lvert\mathbf{v}\rvert^2 = P_0 - \frac{1}{2}\rho\alpha^2\left(x^2 + y^2 + 4z^2\right).$$

也可直接核对 $-\nabla P = \rho(\alpha^2 x, \alpha^2 y, 4\alpha^2 z) = \rho\mathbf{a}$，完全满足 Euler 方程（驻点原点是压强极大点）。$\square$

</details>

**2.** 放宽第 4.3 节的正压假设，考虑一般的可压缩理想流体（压强 $P$ 与密度 $\rho$ 不再满足单一函数关系 $P(\rho)$，例如存在非均匀温度场），体积力仍为保守力 $\mathbf{F} = -\rho\nabla\Phi$。(a) 沿用第 4.3 节的参数化推导，证明随体闭合回路环量满足的 **Bjerknes 环量定理**：

$$\frac{\mathrm{d}\Gamma}{\mathrm{d}t} = -\oint_{C(t)} \frac{1}{\rho}\nabla P\cdot\mathrm{d}\mathbf{l} = \iint_{S(t)} \frac{\nabla\rho\times\nabla P}{\rho^2}\cdot\mathrm{d}\mathbf{S};$$

(b) 对 Euler 方程取旋度，写出含**斜压矩（baroclinic torque）** $\frac{\nabla\rho\times\nabla P}{\rho^2}$ 的可压缩涡量方程；(c) 用此公式简要解释白天海边为何会自发吹起从海面流向陆地的海风环流。

<details markdown="1">
<summary>点击显示答案</summary>

**(a) Bjerknes 环量定理**：沿用第 4.3 节参数化 $\mathbf{x}(s,t) = \Phi_t(\mathbf{X}(s))$，Euler 方程写作 $\frac{D\mathbf{v}}{Dt} = -\frac{1}{\rho}\nabla P - \nabla\Phi$。直接计算环量导数：

$$\frac{\mathrm{d}\Gamma}{\mathrm{d}t} = \int_0^1 \left[\frac{D\mathbf{v}}{Dt}\cdot\frac{\partial\mathbf{x}}{\partial s} + \frac{\partial}{\partial s}\!\left(\frac{1}{2}\lvert\mathbf{v}\rvert^2\right)\right]\mathrm{d}s = \oint_{C(t)} \left(-\frac{1}{\rho}\nabla P - \nabla\Phi\right)\cdot\mathrm{d}\mathbf{l} + \oint_{C(t)} \mathrm{d}\!\left(\frac{1}{2}\lvert\mathbf{v}\rvert^2\right).$$

单值势 $\Phi$ 与动能 $\frac{1}{2}\lvert\mathbf{v}\rvert^2$ 沿闭合回路的环积分皆为零，仅剩压力梯度项：

$$\frac{\mathrm{d}\Gamma}{\mathrm{d}t} = -\oint_{C(t)} \frac{1}{\rho}\nabla P\cdot\mathrm{d}\mathbf{l}.$$

对以 $C(t)$ 为边界的曲面 $S(t)$ 应用 Stokes 定理，并计算旋度 $\nabla\times\!\left(\frac{1}{\rho}\nabla P\right) = \nabla\!\left(\frac{1}{\rho}\right)\times\nabla P + \frac{1}{\rho}\nabla\times(\nabla P) = -\frac{\nabla\rho\times\nabla P}{\rho^2}$，代入即得

$$\frac{\mathrm{d}\Gamma}{\mathrm{d}t} = -\iint_{S(t)} \nabla\times\!\left(\frac{1}{\rho}\nabla P\right)\cdot\mathrm{d}\mathbf{S} = \iint_{S(t)} \frac{\nabla\rho\times\nabla P}{\rho^2}\cdot\mathrm{d}\mathbf{S}.$$

**(b) 含斜压矩的可压缩涡量方程**：将 Euler 方程写成 $\partial_t\mathbf{v} + \nabla(\frac{1}{2}\lvert\mathbf{v}\rvert^2) + \boldsymbol\omega\times\mathbf{v} = -\frac{1}{\rho}\nabla P - \nabla\Phi$，两边取旋度，利用 $\nabla\cdot\boldsymbol\omega = 0$ 得

$$\partial_t\boldsymbol\omega + (\mathbf{v}\cdot\nabla)\boldsymbol\omega - (\boldsymbol\omega\cdot\nabla)\mathbf{v} + \boldsymbol\omega(\nabla\cdot\mathbf{v}) = -\nabla\times\!\left(\frac{1}{\rho}\nabla P\right) = \frac{\nabla\rho\times\nabla P}{\rho^2},$$

即

$$\frac{D\boldsymbol\omega}{Dt} = (\boldsymbol\omega\cdot\nabla)\mathbf{v} - \boldsymbol\omega(\nabla\cdot\mathbf{v}) + \frac{\nabla\rho\times\nabla P}{\rho^2}.$$

当等密面与等压面不重合（$\nabla\rho \times \nabla P \neq \mathbf{0}$，称为斜压状态）时，即使初始处处无旋（$\boldsymbol\omega = \mathbf{0}$），右端的斜压矩也会直接充当涡量源项。

**(c) 海陆风物理解释**：白天陆地比热容远小于海水，受太阳照射升温更快，使陆地上空空气受热膨胀、密度低于海面上空同高度空气。设 $x$ 轴从海面指向陆地，$z$ 轴竖直向上：重力静平衡大致决定等压面接近水平，故 $\nabla P$ 近似竖直向下（沿 $-\mathbf{e}_z$）；而密度在海面大、陆地小且向下增大，故 $\nabla\rho$ 具有指向海面的水平分量（沿 $-\mathbf{e}_x$）。计算斜压矩方向：

$$\nabla\rho\times\nabla P \sim (-\mathbf{e}_x)\times(-\mathbf{e}_z) = -\mathbf{e}_y.$$

按右手定则（在 $+x$ 朝右、$+z$ 朝上的 $xz$ 截面中，$+\mathbf{e}_y$ 垂直纸面向里、$-\mathbf{e}_y$ 垂直纸面向外），沿 $-\mathbf{e}_y$ 方向的涡量 $\omega_y = \partial_z v_x - \partial_x v_z \lt 0$ 对应逆时针环流：贴近地面处风从海洋吹向陆地（沿 $+\mathbf{e}_x$），在陆地上空上升（沿 $+\mathbf{e}_z$），高空再由陆地流回海面下沉，这正是白天海风环流的力学机制。$\square$

</details>

**3.** (a) 证明在二维不可压缩理想流体中（$\mathbf{v} = (v_x(x,y,t), v_y(x,y,t), 0)$，无黏且外力保守），标量涡量 $\omega \equiv \partial_x v_y - \partial_y v_x$ 沿流体质点守恒（$\frac{D\omega}{Dt} = 0$），并由此证明对任意光滑函数 $G(\omega)$，积分 $I_G = \int_\Omega G(\omega)\,\mathrm{d}A$（特别地，拟能 $\mathcal{Z} = \frac{1}{2}\int_\Omega \omega^2\,\mathrm{d}A$）在无穿透边界下均为严格守恒量；(b) 考察二维定常轴对称 **Rankine 涡**模型：在圆柱坐标 $(r,\theta)$ 下，纯切向速度场定义为

$$v_\theta(r) = \begin{cases} \Omega r, & r \le R, \\ \dfrac{\Omega R^2}{r}, & r \gt R, \end{cases} \qquad v_r = 0,$$

其中 $\Omega, R \gt 0$ 为常数。求各区域的涡量 $\omega(r)$、沿半径为 $r$ 的同心圆回路的环量 $\Gamma(r)$，以及由径向无外力 Euler 方程决定的压强分布 $P(r)$（已知 $r\to\infty$ 处压强为 $P_\infty$）与涡心总压降 $P_\infty - P(0)$。

<details markdown="1">
<summary>点击显示答案</summary>

**(a) 二维涡量守恒与无穷多 Casimir 不变量**：在二维流中，涡量只有 $z$ 分量 $\boldsymbol\omega = (0,0,\omega)$，且所有场量与 $z$ 无关，因此涡拉伸项 $(\boldsymbol\omega\cdot\nabla)\mathbf{v} = \omega\partial_z\mathbf{v} \equiv \mathbf{0}$。代入三维不可压缩涡量方程立即得

$$\frac{D\omega}{Dt} = \partial_t\omega + (\mathbf{v}\cdot\nabla)\omega = 0.$$

对任意光滑函数 $G(\omega)$，由链式法则 $\frac{D G(\omega)}{Dt} = G'(\omega)\frac{D\omega}{Dt} = 0$。结合二维不可压缩条件 $\nabla\cdot\mathbf{v} = 0$，有 $\partial_t G(\omega) + \nabla\cdot(G(\omega)\mathbf{v}) = 0$。在固定区域 $\Omega$ 上积分并应用二维散度定理（边界满足无穿透条件 $\mathbf{v}\cdot\mathbf{n}\rvert_{\partial\Omega} = 0$）：

$$\frac{\mathrm{d}}{\mathrm{d}t}\int_\Omega G(\omega)\,\mathrm{d}A = -\oint_{\partial\Omega} G(\omega)(\mathbf{v}\cdot\mathbf{n})\,\mathrm{d}s = 0.$$

取 $G(\omega) = \frac{1}{2}\omega^2$ 即得二维拟能严格守恒。这一无穷族守恒量限制了二维湍流的能量传递方向，导致著名的二维“逆向能量级串”。

**(b) Rankine 涡的涡量、环量与压强**：在极坐标下，轴对称纯切向流的涡量为 $\omega(r) = \frac{1}{r}\frac{\mathrm{d}}{\mathrm{d}r}(r v_\theta)$。分别在涡核内外部计算：

- 当 $r \lt R$ 时（刚体旋转核心）：$r v_\theta = \Omega r^2$，故 $\omega(r) = \frac{1}{r}(2\Omega r) = 2\Omega$（均匀常数涡量）；
- 当 $r \gt R$ 时（外部势涡）：$r v_\theta = \Omega R^2 = \text{const}$，故 $\omega(r) = 0$（外部完全无旋）。

半径为 $r$ 的同心圆环量为 $\Gamma(r) = \oint v_\theta r\,\mathrm{d}\theta = 2\pi r v_\theta(r)$：

$$\Gamma(r) = \begin{cases} 2\pi\Omega r^2, & r \le R, \\ 2\pi\Omega R^2 = \text{const}, & r \gt R. \end{cases}$$

（恰好等于圆内总涡通量 $\int_0^r \omega(\tilde{r})\,2\pi\tilde{r}\,\mathrm{d}\tilde{r}$。）

定常轴对称纯切向流中，流体质点做匀速圆周运动，径向向心加速度为 $a_r = -v_\theta^2/r$，因此径向 Euler 方程为

$$\frac{\mathrm{d}P}{\mathrm{d}r} = \rho\frac{v_\theta^2}{r}.$$

- 在外部区域 $r \gt R$：$\frac{\mathrm{d}P}{\mathrm{d}r} = \frac{\rho\Omega^2 R^4}{r^3}$。从 $r$ 积分到 $\infty$ 并利用 $P(\infty) = P_\infty$ 得

$$P(r) = P_\infty - \frac{\rho\Omega^2 R^4}{2r^2} \qquad (r \ge R).$$

特别地，在涡核边界 $r = R$ 处压强连续，$P(R) = P_\infty - \frac{1}{2}\rho\Omega^2 R^2$（注意外部无旋，此式也可直接由 Bernoulli 定理 $P + \frac{1}{2}\rho v_\theta^2 = P_\infty$ 读出）。

- 在涡核内部 $r \le R$：$\frac{\mathrm{d}P}{\mathrm{d}r} = \rho\Omega^2 r$。从 $r$ 积分到 $R$ 并匹配 $P(R)$：

$$P(R) - P(r) = \frac{1}{2}\rho\Omega^2(R^2 - r^2) \;\Longrightarrow\; P(r) = P_\infty - \rho\Omega^2 R^2 + \frac{1}{2}\rho\Omega^2 r^2 \qquad (r \le R).$$

（注意在涡核内部虽然流动定常，但因有旋，Bernoulli 常数随流线半径变化：$B(r) = \frac{P(r)}{\rho} + \frac{1}{2}\Omega^2 r^2 = \frac{P_\infty}{\rho} - \Omega^2 R^2 + \Omega^2 r^2$，不再是全局常数！）

在涡心 $r = 0$ 处压强达到最低值 $P(0) = P_\infty - \rho\Omega^2 R^2$，总压降为 $\Delta P = P_\infty - P(0) = \rho\Omega^2 R^2$（恰好一半压降发生在涡核之外，另一半发生在涡核之内；这也是台风眼和龙卷风中心气压骤降的经典力学原型）。$\square$

</details>

**4.** 考虑两块无限大静止平行平板（位于 $y = -h$ 与 $y = +h$）之间不可压缩牛顿流体（常密度 $\rho$、常动力黏度 $\mu$、无体积力）的定常层流（**平面 Poiseuille 流**）。沿 $x$ 方向施加恒定压降梯度 $\partial_x P = -G$（$G \gt 0$ 为常数），寻求纯平行流解 $\mathbf{v} = (u(y), 0, 0)$。(a) 验证不可压缩性与对流项自动消失，由 Navier–Stokes 方程及无滑移边界条件解出速度剖面 $u(y)$、中心最大流速 $u_{\max}$ 及截面平均流速 $\bar{u}$；(b) 在沿 $x$ 方向取单位长度、沿 $z$ 方向取单位宽度的槽道控制体内，直接计算压差输入功率 $\mathcal{P}_{\mathrm{in}}$、黏性耗散功率 $\mu\int_{-h}^{h} 2\lvert S\rvert^2\,\mathrm{d}y$ 以及涡量耗散功率 $\mu\int_{-h}^{h} \lvert\boldsymbol\omega\rvert^2\,\mathrm{d}y$，验证三者精确相等。

<details markdown="1">
<summary>点击显示答案</summary>

**(a) 速度剖面求解**：对 $\mathbf{v} = (u(y), 0, 0)$，有 $\nabla\cdot\mathbf{v} = \partial_x u(y) = 0$（自动不可压缩），且非线性对流项 $(\mathbf{v}\cdot\nabla)\mathbf{v} = u(y)\partial_x(u(y),0,0) = \mathbf{0}$ 精确消失。$y$ 与 $z$ 方向动量方程给出 $\partial_y P = \partial_z P = 0$，即压强仅依赖 $x$；$x$ 方向定常 Navier–Stokes 方程化为线性常微分方程：

$$\mu\frac{\mathrm{d}^2 u}{\mathrm{d}y^2} = \frac{\mathrm{d}P}{\mathrm{d}x} = -G.$$

积分两次得 $u(y) = -\frac{G}{2\mu}y^2 + C_1 y + C_2$。代入两壁面的无滑移边界条件 $u(+h) = u(-h) = 0$，得 $C_1 = 0$、$C_2 = \frac{Gh^2}{2\mu}$，于是得到经典的抛物线速度剖面：

$$u(y) = \frac{G}{2\mu}(h^2 - y^2).$$

槽道中心（$y = 0$）的最大速度与截面平均速度分别为

$$u_{\max} = \frac{G h^2}{2\mu}, \qquad \bar{u} = \frac{1}{2h}\int_{-h}^{h} u(y)\,\mathrm{d}y = \frac{G}{4\mu h}\left[h^2 y - \frac{y^3}{3}\right]_{-h}^{h} = \frac{G h^2}{3\mu} = \frac{2}{3}u_{\max}.$$

**(b) 功率与黏性耗散核对**：沿 $x$ 取单位长度 $\Delta x = 1$，入口（$x=0$）与出口（$x=1$）压差为 $\Delta P = P(0) - P(1) = G$，压力在两端面对流体做的净输入功率为

$$\mathcal{P}_{\mathrm{in}} = \int_{-h}^{h} \big(P(0) - P(1)\big) u(y)\,\mathrm{d}y = G\cdot (2h\bar{u}) = \frac{2 G^2 h^3}{3\mu}.$$

（也可看作等效体积力 $F_x = -\partial_x P = G$ 的做功功率 $\int_{-h}^{h} G u(y)\,\mathrm{d}y$。）

现在计算应变率张量 $S_{ij}$ 与涡量 $\boldsymbol\omega$。唯一非零速度导数为 $u'(y) = -\frac{G}{\mu}y$，因此

$$S_{xy} = S_{yx} = \frac{1}{2}u'(y) = -\frac{G}{2\mu}y, \qquad \text{其余分量均为 } 0.$$

于是 $2\lvert S\rvert^2 = 2(S_{xy}^2 + S_{yx}^2) = 2\cdot 2\left(\frac{u'}{2}\right)^2 = (u'(y))^2 = \frac{G^2}{\mu^2}y^2$。积分得黏性耗散功率：

$$\mu\int_{-h}^{h} 2\lvert S\rvert^2\,\mathrm{d}y = \mu\int_{-h}^{h} \frac{G^2}{\mu^2}y^2\,\mathrm{d}y = \frac{G^2}{\mu}\left[\frac{y^3}{3}\right]_{-h}^{h} = \frac{2 G^2 h^3}{3\mu}.$$

再计算涡量：$\boldsymbol\omega = \nabla\times\mathbf{v} = (0, 0, -u'(y)) = \left(0, 0, \frac{G}{\mu}y\right)$，因此 $\lvert\boldsymbol\omega\rvert^2 = (u'(y))^2 = \frac{G^2}{\mu^2}y^2$，积分得

$$\mu\int_{-h}^{h} \lvert\boldsymbol\omega\rvert^2\,\mathrm{d}y = \frac{2 G^2 h^3}{3\mu}.$$

三者严格相等，完美印证定常流动下压差输入功率全部转化为黏性热耗散，且满足第 6.4 节的全局耗散恒等式。$\square$

</details>

**5.** 第 6.4 节证明了在不可压缩流体满足无滑移（或周期）边界条件时，$2\int_\Omega\lvert S\rvert^2\,\mathrm{d}V = \int_\Omega\lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}V = \int_\Omega\lvert\boldsymbol\omega\rvert^2\,\mathrm{d}V$。本题剖析为何该等式**仅在全局积分且满足特定边界条件时成立**。(a) 考虑二维平面驻点流（纯拉伸流）$\mathbf{v}(x,y) = (\alpha x, -\alpha y, 0)$（$\alpha \gt 0$），逐点计算 $S_{ij}$、$\boldsymbol\omega$、$2\lvert S\rvert^2$、$\lvert\nabla\mathbf{v}\rvert^2$ 与 $\lvert\boldsymbol\omega\rvert^2$，说明为何严格无旋的牛顿流体依然存在非零的局域黏性耗散密度；(b) 将该流场限制在正方形区域 $\Omega = [-L, L]^2$ 上（此时边界上 $\mathbf{v}\neq\mathbf{0}$），显式计算三个面积分 $2\int_\Omega\lvert S\rvert^2\,\mathrm{d}A$、$\int_\Omega\lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}A$、$\int_\Omega\lvert\boldsymbol\omega\rvert^2\,\mathrm{d}A$，以及边界线积分 $I_{\partial\Omega} = \oint_{\partial\Omega} n_i v_j(\partial_j v_i)\,\mathrm{d}s$，验证恒等式 $2\int_\Omega\lvert S\rvert^2\,\mathrm{d}A - \int_\Omega\lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}A = \int_\Omega\lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}A - \int_\Omega\lvert\boldsymbol\omega\rvert^2\,\mathrm{d}A = I_{\partial\Omega}$。

<details markdown="1">
<summary>点击显示答案</summary>

**(a) 局域点值比较**：速度梯度矩阵为对角阵 $\partial_j v_i = \mathrm{diag}(\alpha, -\alpha, 0)$，它本身严格对称（$\Omega_{ij} = 0$），故

$$S_{11} = \alpha, \qquad S_{22} = -\alpha, \qquad \text{其余 } S_{ij} = 0; \qquad \boldsymbol\omega = \nabla\times\mathbf{v} = \mathbf{0}.$$

逐点计算三个平方量：

- $2\lvert S\rvert^2 = 2(S_{11}^2 + S_{22}^2) = 2(\alpha^2 + \alpha^2) = 4\alpha^2$；
- $\lvert\nabla\mathbf{v}\rvert^2 = (\partial_x v_x)^2 + (\partial_y v_y)^2 = \alpha^2 + \alpha^2 = 2\alpha^2$；
- $\lvert\boldsymbol\omega\rvert^2 = 0$。

可见在局部点上三者截然不同（$4\alpha^2 \neq 2\alpha^2 \neq 0$）！物理上，涡量为零仅说明流体微团没有发生刚性旋转，但微团沿 $x$ 方向被剧烈拉长、沿 $y$ 方向被剧烈压扁（纯应变拉伸），相邻流体分子层之间依然发生相对位移并伴随内摩擦，因此局域黏性耗散密度 $2\mu\lvert S\rvert^2 = 4\mu\alpha^2 \gt 0$ 严格非零（提示：若把此势流代入无外力不可压缩 Navier–Stokes 方程，因 $\nabla^2\mathbf{v} = \mathbf{0}$，黏性力散度 $\nabla\cdot\boldsymbol\tau = \mathbf{0}$ 确实为零，但边界上必须有外加牵引力 $\mathbf{t}_{\mathrm{visc}} = 2\mu S\cdot\mathbf{n}$ 做功以源源不断补充区域内部耗散掉的能量！）。

**(b) 有界正方形上的边界项核对**：正方形 $\Omega = [-L, L]^2$ 的面积为 $4L^2$，由于三个被积函数均为常数，面积分直接得出：

$$2\int_\Omega\lvert S\rvert^2\,\mathrm{d}A = 4\alpha^2\cdot 4L^2 = 16\alpha^2 L^2, \qquad \int_\Omega\lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}A = 8\alpha^2 L^2, \qquad \int_\Omega\lvert\boldsymbol\omega\rvert^2\,\mathrm{d}A = 0.$$

接着显式计算矢量场 $w_i \equiv v_j(\partial_j v_i)$：$w_x = v_x\partial_x v_x = \alpha^2 x$，$w_y = v_y\partial_y v_y = \alpha^2 y$，即 $\mathbf{w} = (\alpha^2 x, \alpha^2 y)$。沿正方形四条边计算外法向通量积分 $I_{\partial\Omega} = \oint_{\partial\Omega} \mathbf{w}\cdot\mathbf{n}\,\mathrm{d}s$：

- 右边 $x = +L$（$\mathbf{n} = +\mathbf{e}_x$）：$\int_{-L}^{L} \alpha^2 L\,\mathrm{d}y = 2\alpha^2 L^2$；
- 左边 $x = -L$（$\mathbf{n} = -\mathbf{e}_x$）：$\int_{-L}^{L} (-\alpha^2(-L))\,\mathrm{d}y = 2\alpha^2 L^2$；
- 上边 $y = +L$（$\mathbf{n} = +\mathbf{e}_y$）：$\int_{-L}^{L} \alpha^2 L\,\mathrm{d}x = 2\alpha^2 L^2$；
- 下边 $y = -L$（$\mathbf{n} = -\mathbf{e}_y$）：$\int_{-L}^{L} (-\alpha^2(-L))\,\mathrm{d}x = 2\alpha^2 L^2$。

四边相加得 $I_{\partial\Omega} = 8\alpha^2 L^2$。核对差值：

$$2\int_\Omega\lvert S\rvert^2\,\mathrm{d}A - \int_\Omega\lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}A = 16\alpha^2 L^2 - 8\alpha^2 L^2 = 8\alpha^2 L^2 = I_{\partial\Omega},$$

$$\int_\Omega\lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}A - \int_\Omega\lvert\boldsymbol\omega\rvert^2\,\mathrm{d}A = 8\alpha^2 L^2 - 0 = 8\alpha^2 L^2 = I_{\partial\Omega}.$$

两者完全吻合。由此深刻理解：正是无滑移或周期边界条件令边界通量 $I_{\partial\Omega}$ 消失，才使得整体耗散与全区域拟能 $\int\lvert\boldsymbol\omega\rvert^2\,\mathrm{d}V$ 严格画上等号；也解释了为何光滑无旋势流不可能在静止无滑移封闭容器内非平凡存在（若 $\mathbf{v}\rvert_{\partial\Omega}=\mathbf{0}$ 且 $\boldsymbol\omega=\mathbf{0}$，由恒等式立得 $\int\lvert\nabla\mathbf{v}\rvert^2\,\mathrm{d}V = 0 \implies \mathbf{v} \equiv \mathbf{0}$）。$\square$

</details>

## 参考

- Landau & Lifshitz，卷 6《流体动力学》（*Fluid Mechanics*，第 2 版），第 1 章（理想流体）与第 2 章（黏性流体）：以极简而深刻的物理洞察建立连续性方程、Euler 方程、Kelvin 环量定理、Navier–Stokes 方程、雷诺数相似律与能量耗散。
- G. K. Batchelor, *An Introduction to Fluid Dynamics*，第 1–4 章：流体力学经典标准教材，对 Cauchy 应力张量、速度梯度分解、无滑移边界条件与涡旋动力学有极为透彻的阐述。
- A. J. Chorin & J. E. Marsden, *A Mathematical Introduction to Fluid Mechanics*（第 3 版），第 1 章：面向数学与物理读者的严密导引，清晰呈现流映射、Euler 展开公式、Kelvin/Helmholtz 定理与投影分解。
- V. I. Arnold & B. A. Khesin, *Topological Methods in Hydrodynamics*，第 1 章：不可压缩 Euler 方程作为保体积微分同胚群 $\mathrm{SDiff}(\Omega)$ 上测地流（Euler–Arnold 方程）的几何理论源头。
- 仓库上游章节：[第 1 章：牛顿力学回顾与批判](01-newtonian-mechanics-review.md)、[第 3 章：刚体运动](03-rigid-body-motion.md)、[第 10 章：正则变换与辛结构](10-canonical-transformations-symplectic.md)、[第 15 章：经典场引子](15-classical-fields-intro.md)。
- 仓库跨书接口：[热统书第 26 章：Boltzmann 输运方程](../../thermal-physics/docs/26-boltzmann-transport-equation.md)（Chapman–Enskog 展开与黏度微观起源）；[分析与偏微分方程第 6 章：热方程、Stokes 与 Navier–Stokes 方程](../../analysis-pde/docs/06-heat-stokes-navier-stokes-pde.md)（Leray 弱解与全局正则性问题）；[分析与偏微分方程第 7 章：湍流、Kolmogorov 标度律与反常耗散](../../analysis-pde/docs/07-turbulence-kolmogorov-anomalous-dissipation.md)。
