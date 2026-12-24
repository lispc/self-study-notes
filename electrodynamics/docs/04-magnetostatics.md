# 静磁场：Biot–Savart 定律、矢势规范自由与磁介质

> 路线图位置：第 1 部分（静电与静磁）· 第 4 章
> 前置知识：第 1–3 章（静电场、边值问题、多极展开与电介质）、矢量分析（Stokes 定理与 Helmholtz 分解）。
> 学习目标：理解高斯制下洛伦兹力中 $1/c$ 因子与 $\mathbf{E},\mathbf{B}$ 同量纲的物理含义；能从 Biot–Savart 定律直接导出 $\nabla\cdot\mathbf{B}=0$ 与 Ampère 定律，并看清稳恒条件 $\nabla\cdot\mathbf{J}=0$ 的核心作用；掌握磁矢势、规范自由度与 Coulomb 规范下的矢量 Poisson 方程；会做磁多极展开并推导磁偶极场；理解磁化强度、束缚电流与辅助场 $\mathbf{H}$ 的物理意义。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。

## 1. 一句话总结

**静磁场是稳恒电流（$\nabla\cdot\mathbf{J}=0$）激发的无散有旋矢量场：$\nabla\cdot\mathbf{B}=0$ 宣告磁单极缺席并催生磁矢势 $\mathbf{B}=\nabla\times\mathbf{A}$，由此首次暴露出物理学中最深远的冗余——局域规范自由度 $\mathbf{A}\to\mathbf{A}+\nabla\Lambda$；而在磁介质中，把微观分子电流打包进磁化强度 $\mathbf{M}$ 后，束缚电流 $c\nabla\times\mathbf{M}$ 与辅助场 $\mathbf{H}=\mathbf{B}-4\pi\mathbf{M}$ 把复杂的介质问题重新化归为自由电流源的静磁方程。**

## 2. 洛伦兹力与稳恒电流

### 2.1 洛伦兹力与高斯制中的 $1/c$

实验表明，速度为 $\mathbf{v}$ 的点电荷 $q$ 在电磁场中受到的**洛伦兹力**（高斯制）为

$$\boxed{\;\mathbf{F} = q\left(\mathbf{E} + \frac{\mathbf{v}}{c}\times\mathbf{B}\right).\;}$$

在高斯制中，由于无量纲速度比 $\mathbf{v}/c$ 显式出现，**电场 $\mathbf{E}$ 与磁场 $\mathbf{B}$ 具有完全相同的量纲**（$\mathrm{erg}^{1/2}\cdot\mathrm{cm}^{-3/2}$，即高斯 $\mathrm{G}$ 与静伏/厘米在量纲上等价）。这绝非记号上的巧合，而是物理本质的剧透：磁场并非独立于电场的另一种力，而是运动电荷激发的相对论效应——两个低速运动电荷之间的磁力与静电力之比恰为 $(v/c)^2$ 量级。第 12 章将揭示，$\mathbf{E}$ 与 $\mathbf{B}$ 实际上是同一个四维反对称电磁场张量 $F_{\mu\nu}$ 的不同分量，高斯制从一开始就保留了这种对称性。

磁场力 $\mathbf{F}_B = \frac{q}{c}\mathbf{v}\times\mathbf{B}$ 恒垂直于速度 $\mathbf{v}$，因此**磁场对点电荷永不做功**：

$$\mathrm{d}W_B = \mathbf{F}_B\cdot\mathbf{v}\,\mathrm{d}t = 0.$$

磁场只改变带电粒子的运动方向而不改变其动能。例如，均匀磁场 $\mathbf{B}$ 中垂直于场线的粒子做半径 $R = mvc/(\lvert q \rvert B)$、回旋频率 $\omega_c = \lvert q \rvert B/(mc)$ 的匀速圆周运动。

### 2.2 电流密度与稳恒条件

对连续电荷分布，定义**体电流密度** $\mathbf{J}(\mathbf{r}) \equiv \rho(\mathbf{r})\mathbf{v}(\mathbf{r})$，即单位时间穿过单位垂直截面的电荷量；相应地，单位体积所受的洛伦兹力密度为

$$\mathbf{f} = \rho\mathbf{E} + \frac{1}{c}\mathbf{J}\times\mathbf{B}.$$

在退化几何下，体电流、面电流密度 $\mathbf{K}$（单位宽度流过的电流）与线电流 $I$ 之间的源元对应关系为

$$\mathbf{J}\,\mathrm{d}^3r \longleftrightarrow \mathbf{K}\,\mathrm{d}a \longleftrightarrow I\,\mathrm{d}\mathbf{l}.$$

电荷局域守恒由**连续性方程**刻画：单位体积内电荷的减少率等于流出边界的净电流通量，即

$$\frac{\partial\rho}{\partial t} + \nabla\cdot\mathbf{J} = 0.$$

**静磁学**研究的是**稳恒电流**情形：电荷密度与电流密度均不随时间变化（$\partial\rho/\partial t = 0,\ \partial\mathbf{J}/\partial t = 0$），于是连续性方程退化为**稳恒条件**：

$$\boxed{\;\nabla\cdot\mathbf{J} = 0.\;}$$

它的几何含义非常直观：电流线没有起点也没有终点，每一条稳恒电流线必须**自身闭合**或延伸至无穷远。下面将反复看到，$\nabla\cdot\mathbf{J}=0$ 是整个静磁学大厦得以自洽的基石。

## 3. Biot–Savart 定律与静磁基本方程

### 3.1 Biot–Savart 定律

静磁学对应于静电学库仑定律的实验定律是 **Biot–Savart 定律**。空间分布的稳恒电流 $\mathbf{J}(\mathbf{r}')$ 在场点 $\mathbf{r}$ 处激发的磁场（高斯制）为

$$\boxed{\;\mathbf{B}(\mathbf{r}) = \frac{1}{c}\int \frac{\mathbf{J}(\mathbf{r}')\times(\mathbf{r}-\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3}\,\mathrm{d}^3r'.\;}$$

对细导线（线电流 $I$），上式退化为 $\mathbf{B}(\mathbf{r}) = \frac{I}{c}\oint \frac{\mathrm{d}\mathbf{l}'\times(\mathbf{r}-\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3}$。

为了从中提取微分方程，利用场点梯度恒等式 $\frac{\mathbf{r}-\mathbf{r}'}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3} = -\nabla\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)$。因为 $\nabla$ 只对场点 $\mathbf{r}$ 作用而不作用于 $\mathbf{J}(\mathbf{r}')$，由 $\nabla\times(f\mathbf{C}) = (\nabla f)\times\mathbf{C}$（$\mathbf{C}$ 相对 $\mathbf{r}$ 为常矢量）可将 Biot–Savart 定律改写成一个极其紧凑的旋度形式：

$$\mathbf{B}(\mathbf{r}) = \frac{1}{c}\int \left[-\mathbf{J}(\mathbf{r}')\times\nabla\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)\right]\mathrm{d}^3r' = \frac{1}{c}\nabla\times\int \frac{\mathbf{J}(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r'.$$

### 3.2 导出静磁两条基本方程

从上面的旋度形式出发，静磁场的散度与旋度呼之欲出：

**1. 散度方程（无磁单极）**：任何矢量场旋度的散度恒为零，因此立刻有

$$\boxed{\;\nabla\cdot\mathbf{B} = 0.\;}$$

积分形式为 $\oint_S \mathbf{B}\cdot\mathrm{d}\mathbf{a} = 0$：穿过任意闭合曲面的磁通量恒为零，磁感线总是闭合的（或延伸至无穷远），自然界中不存在孤立的经典磁荷。

**2. 旋度方程（Ampère 定律）**：对 $\mathbf{B}(\mathbf{r})$ 取旋度，利用矢量恒等式 $\nabla\times(\nabla\times\mathbf{F}) = \nabla(\nabla\cdot\mathbf{F}) - \nabla^2\mathbf{F}$：

$$\nabla\times\mathbf{B}(\mathbf{r}) = \frac{1}{c}\nabla\int \mathbf{J}(\mathbf{r}')\cdot\nabla\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)\mathrm{d}^3r' - \frac{1}{c}\int \mathbf{J}(\mathbf{r}')\,\nabla^2\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)\mathrm{d}^3r'.$$

分别计算两项：

- **第二项**：由第 1 章已证的 Green 函数恒等式 $\nabla^2\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right) = -4\pi\delta^{(3)}(\mathbf{r}-\mathbf{r}')$，该项直接给出 $\frac{4\pi}{c}\mathbf{J}(\mathbf{r})$。
- **第一项**：利用对称性 $\nabla\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right) = -\nabla'\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)$，对源点 $\mathbf{r}'$ 做分部积分：

$$\int_V \mathbf{J}(\mathbf{r}')\cdot\nabla'\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)\mathrm{d}^3r' = \oint_{\partial V} \frac{\mathbf{J}(\mathbf{r}')\cdot\mathrm{d}\mathbf{a}'}{\lvert\mathbf{r}-\mathbf{r}'\rvert} - \int_V \frac{\nabla'\cdot\mathbf{J}(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r'.$$

对有限区域内的局域电流分布（或无穷远处衰减快于 $1/r'$ 的电流），边界面积分在边界推向无穷远时为零；体积分因为**稳恒条件 $\nabla'\cdot\mathbf{J} = 0$** 而严格为零。于是第一项消失，得到微分与积分形式的 **Ampère 定律**：

$$\boxed{\;\nabla\times\mathbf{B} = \frac{4\pi}{c}\mathbf{J}, \qquad \oint_C \mathbf{B}\cdot\mathrm{d}\mathbf{l} = \frac{4\pi}{c}I_{\mathrm{enc}}.\;}$$

这里用到了 Stokes 定理 $\oint_C \mathbf{B}\cdot\mathrm{d}\mathbf{l} = \int_S (\nabla\times\mathbf{B})\cdot\mathrm{d}\mathbf{a}$，其中 $I_{\mathrm{enc}} = \int_S \mathbf{J}\cdot\mathrm{d}\mathbf{a}$ 是穿过以闭合曲线 $C$ 为边界的曲面 $S$ 的总电流。

> **自洽性警报**：对 Ampère 定律两边取散度得 $0 = \nabla\cdot(\nabla\times\mathbf{B}) = \frac{4\pi}{c}\nabla\cdot\mathbf{J}$。这说明静磁 Ampère 定律与稳恒条件 $\nabla\cdot\mathbf{J}=0$ 绑死在一起；一旦电流非稳恒（$\nabla\cdot\mathbf{J} = -\partial\rho/\partial t \neq 0$，例如充电电容器极板间），该方程便在数学上自相矛盾——这正是第 6 章 Maxwell 引入位移电流的逻辑起点。

下表总结了高斯制下静电学与静磁学的结构对偶：

| 物理量 / 方程 | 静电学（第 1 章） | 静磁学（本章） |
| --- | --- | --- |
| 场源与约束 | 电荷密度 $\rho$（无约束） | 稳恒电流 $\mathbf{J}$（满足 $\nabla\cdot\mathbf{J}=0$） |
| 散度方程 | $\nabla\cdot\mathbf{E} = 4\pi\rho$ | $\nabla\cdot\mathbf{B} = 0$ |
| 旋度方程 | $\nabla\times\mathbf{E} = 0$ | $\nabla\times\mathbf{B} = \frac{4\pi}{c}\mathbf{J}$ |
| 势的引入 | 标势 $\mathbf{E} = -\nabla\phi$ | 矢势 $\mathbf{B} = \nabla\times\mathbf{A}$ |
| 势的冗余 | 全局常数 $\phi \to \phi + C$ | 局域规范 $\mathbf{A} \to \mathbf{A} + \nabla\Lambda(\mathbf{r})$ |
| Poisson 方程 | $\nabla^2\phi = -4\pi\rho$ | $\nabla^2\mathbf{A} = -\frac{4\pi}{c}\mathbf{J}$（Coulomb 规范） |
| 积分定律 | $\mathbf{E} = \int \frac{\rho(\mathbf{r}-\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3}\,\mathrm{d}^3r'$ | $\mathbf{B} = \frac{1}{c}\int \frac{\mathbf{J}\times(\mathbf{r}-\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3}\,\mathrm{d}^3r'$ |

## 4. 磁矢势与规范自由度的初现

### 4.1 磁矢势与局域规范变换

由矢量微积分的 Poincaré 引理，在单连通空间中 $\nabla\cdot\mathbf{B}=0$ 充要于存在**磁矢势**（vector potential）$\mathbf{A}(\mathbf{r})$，使得

$$\boxed{\;\mathbf{B} = \nabla\times\mathbf{A}.\;}$$

对比第 3.1 节的改写，一个显式构造已经摆在眼前：$\mathbf{A}(\mathbf{r}) = \frac{1}{c}\int \frac{\mathbf{J}(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r'$。

但 $\mathbf{A}$ 并非唯一！对任意二次连续可微的标量函数 $\Lambda(\mathbf{r})$，因为梯度的旋度恒为零（$\nabla\times(\nabla\Lambda) \equiv 0$），做如下**规范变换**（gauge transformation）：

$$\boxed{\;\mathbf{A}(\mathbf{r}) \longrightarrow \mathbf{A}'(\mathbf{r}) = \mathbf{A}(\mathbf{r}) + \nabla\Lambda(\mathbf{r})\;}$$

所给出的磁场完全不变：$\nabla\times\mathbf{A}' = \nabla\times\mathbf{A} = \mathbf{B}$。

这一现象称为**规范自由度**（gauge freedom），这是它在本书中的首次登场。与静电势 $\phi \to \phi + \text{const}$ 仅差一个全局实常数不同，$\Lambda(\mathbf{r})$ 是空间中每一点都可以独立选取的**局域函数**。在经典静磁学里，规范自由度像是一种"选坐标系的便利"——它允许我们附加额外条件把方程化简；但进入量子力学后，Aharonov–Bohm 效应将证明即使在 $\mathbf{B}=0$ 的区域，$\oint \mathbf{A}\cdot\mathrm{d}\mathbf{l}$ 也能产生可观测的干涉相移，矢势 $\mathbf{A}$ 配合波函数相位变换成为比 $\mathbf{B}$ 更底层的对象，最终在现代场论中升华为决定所有基本相互作用形式的**规范原理**。

### 4.2 Coulomb 规范与矢量 Poisson 方程

把 $\mathbf{B} = \nabla\times\mathbf{A}$ 代入 Ampère 定律 $\nabla\times\mathbf{B} = \frac{4\pi}{c}\mathbf{J}$：

$$\nabla(\nabla\cdot\mathbf{A}) - \nabla^2\mathbf{A} = \frac{4\pi}{c}\mathbf{J}.$$

由于 $\mathbf{A}$ 的散度尚未被物理约束，我们可以利用规范变换将其消去。若初始矢势 $\mathbf{A}_0$ 满足 $\nabla\cdot\mathbf{A}_0 \neq 0$，只需选取规范函数 $\Lambda$ 为标量 Poisson 方程

$$\nabla^2\Lambda = -\nabla\cdot\mathbf{A}_0$$

的解（静电学第 1 章保证了该方程总有解 $\Lambda(\mathbf{r}) = \frac{1}{4\pi}\int \frac{\nabla'\cdot\mathbf{A}_0(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r'$），则新矢势 $\mathbf{A} = \mathbf{A}_0 + \nabla\Lambda$ 严格满足 **Coulomb 规范**（又称横向规范）：

$$\nabla\cdot\mathbf{A} = 0.$$

在此规范下，Ampère 定律化为**矢量 Poisson 方程**：

$$\boxed{\;\nabla^2\mathbf{A} = -\frac{4\pi}{c}\mathbf{J}.\;}$$

在直角坐标系下，它直接解耦为三个互不干扰的标量 Poisson 方程 $\nabla^2 A_i = -\frac{4\pi}{c}J_i\ (i=x,y,z)$，与静电学方程 $\nabla^2\phi = -4\pi\rho$ 形式完全一致。对局域电流分布且要求无穷远处 $\mathbf{A}\to 0$，其唯一解立刻写出：

$$\boxed{\;\mathbf{A}(\mathbf{r}) = \frac{1}{c}\int \frac{\mathbf{J}(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r'.\;}$$

自洽性检验：该解确实满足 $\nabla\cdot\mathbf{A} = 0$（推导见自检问题 2，关键一步再次是稳恒条件 $\nabla'\cdot\mathbf{J}=0$）。若存在对称的无限长电流（如无限长直导线），此积分发散，则直接解微分方程 $\nabla\times\mathbf{A}=\mathbf{B}$ 或 $\nabla^2\mathbf{A}=-\frac{4\pi}{c}\mathbf{J}$ 即可（见自检问题 1）。

### 4.3 磁场的界面边值条件

设界面两侧为区域 1 与区域 2，单位法矢 $\hat{\mathbf{n}}$ 从区域 1 指向区域 2，界面上有面电流密度 $\mathbf{K}$：

- 对跨越界面的扁平高斯柱面应用 $\oint \mathbf{B}\cdot\mathrm{d}\mathbf{a} = 0$，得磁场**法向分量连续**：

$$B_{2\perp} - B_{1\perp} = 0.$$

- 对垂直于 $\mathbf{K}$ 跨越界面的扁平 Ampère 矩形回路应用 $\oint \mathbf{B}\cdot\mathrm{d}\mathbf{l} = \frac{4\pi}{c}I_{\mathrm{enc}}$，得磁场**切向分量发生跳变**：

$$\hat{\mathbf{n}}\times(\mathbf{B}_2 - \mathbf{B}_1) = \frac{4\pi}{c}\mathbf{K} \qquad \Longleftrightarrow \qquad \mathbf{B}_{2\parallel} - \mathbf{B}_{1\parallel} = \frac{4\pi}{c}\mathbf{K}\times\hat{\mathbf{n}}.$$

对应地，在 Coulomb 规范下，磁矢势本身跨越界面连续（$\mathbf{A}_2 = \mathbf{A}_1$，否则旋度出现 $\delta$ 函数奇异性），而其法向导数跳变：$\frac{\partial\mathbf{A}_2}{\partial n} - \frac{\partial\mathbf{A}_1}{\partial n} = -\frac{4\pi}{c}\mathbf{K}$。

## 5. 磁多极展开与磁偶极子

### 5.1 远场展开与磁单极的缺席

考虑局限于原点附近有限区域内的稳恒电流分布 $\mathbf{J}(\mathbf{r}')$。在远场 $r \gg r'$ 处，利用第 3 章已有的 Taylor 展开

$$\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert} = \frac{1}{r} + \frac{\mathbf{r}\cdot\mathbf{r}'}{r^3} + O\!\left(\frac{r'^2}{r^3}\right),$$

代入磁矢势积分公式，得到**磁多极展开**：

$$\mathbf{A}(\mathbf{r}) = \frac{1}{cr}\int \mathbf{J}(\mathbf{r}')\,\mathrm{d}^3r' + \frac{1}{cr^3}\int (\mathbf{r}\cdot\mathbf{r}')\mathbf{J}(\mathbf{r}')\,\mathrm{d}^3r' + O\!\left(\frac{1}{r^3}\right).$$

稳恒条件 $\nabla'\cdot\mathbf{J}=0$ 对上述积分施加了强约束。对任意光滑标量函数 $f(\mathbf{r}')$，由散度定理及边界上 $\mathbf{J}=0$ 得

$$\int_V (\nabla' f)\cdot\mathbf{J}\,\mathrm{d}^3r' = \int_V \nabla'\cdot(f\mathbf{J})\,\mathrm{d}^3r' - \int_V f(\nabla'\cdot\mathbf{J})\,\mathrm{d}^3r' = \oint_{\partial V} f\mathbf{J}\cdot\mathrm{d}\mathbf{a}' = 0.$$

依次选取两个最简单的测试函数：

1. **取 $f(\mathbf{r}') = x'_i$**：则 $\nabla' f = \hat{\mathbf{e}}_i$，立刻得出

$$\int \mathbf{J}(\mathbf{r}')\,\mathrm{d}^3r' = 0.$$

因此展开式的 $1/r$ 首项严格为零——**磁单极项恒缺席**！静态局域电流在远场最快也只能给出 $1/r^2$ 的矢势与 $1/r^3$ 的磁场。

2. **取 $f(\mathbf{r}') = x'_i x'_j$**：则 $\nabla' f = x'_j\hat{\mathbf{e}}_i + x'_i\hat{\mathbf{e}}_j$，立刻得出张量 $T_{ij} \equiv \int x'_i J_j\,\mathrm{d}^3r'$ 是**纯反对称**的：

$$\int (x'_i J_j + x'_j J_i)\,\mathrm{d}^3r' = 0 \implies \int x'_i J_j\,\mathrm{d}^3r' = \frac{1}{2}\int (x'_i J_j - x'_j J_i)\,\mathrm{d}^3r'.$$

由此可把 $1/r^2$ 项（磁偶极项）的分量改写为叉积形式：

$$\int (\mathbf{r}\cdot\mathbf{r}')J_j\,\mathrm{d}^3r' = \sum_i x_i \cdot \frac{1}{2}\int (x'_i J_j - x'_j J_i)\,\mathrm{d}^3r' = \left[\left(\frac{1}{2}\int \mathbf{r}'\times\mathbf{J}(\mathbf{r}')\,\mathrm{d}^3r'\right)\times\mathbf{r}\right]_j.$$

### 5.2 磁偶极矩与磁偶极场

定义体系的**磁偶极矩**（magnetic dipole moment，高斯制）：

$$\boxed{\;\mathbf{m} \equiv \frac{1}{2c}\int \mathbf{r}'\times\mathbf{J}(\mathbf{r}')\,\mathrm{d}^3r'.\;}$$

对闭合平面线电流 $I$，替换 $\mathbf{J}\,\mathrm{d}^3r' \to I\,\mathrm{d}\mathbf{l}'$，注意到 $\frac{1}{2}\oint \mathbf{r}'\times\mathrm{d}\mathbf{l}' = \mathbf{a}$ 正是回路所围的有向面积矢量（右手定则），于是

$$\mathbf{m} = \frac{I}{c}\mathbf{a}.$$

（注：由稳恒条件与 $\int \mathbf{J}\,\mathrm{d}^3r' = 0$，将坐标原点平移 $\mathbf{r}' \to \mathbf{r}' - \mathbf{r}_0$ 不改变 $\mathbf{m}$ 的值——磁偶极矩是原点无关的。）

于是远场主导项即**磁偶极矢势**：

$$\boxed{\;\mathbf{A}_{\mathrm{dip}}(\mathbf{r}) = \frac{\mathbf{m}\times\mathbf{r}}{r^3} = \frac{\mathbf{m}\times\hat{\mathbf{r}}}{r^2}.\;}$$

对 $r \gt 0$ 处求旋度 $\mathbf{B}_{\mathrm{dip}} = \nabla\times\mathbf{A}_{\mathrm{dip}}$（利用 $\nabla\times\left(\frac{\mathbf{m}\times\mathbf{r}}{r^3}\right) = -\nabla\times\left(\mathbf{m}\times\nabla\frac{1}{r}\right) = -(\mathbf{m}\cdot\nabla)\nabla\frac{1}{r} + \mathbf{m}\nabla^2\frac{1}{r}$），在 $r \gt 0$ 处得到与电偶极场同形的**磁偶极场**：

$$\boxed{\;\mathbf{B}_{\mathrm{dip}}(\mathbf{r}) = \frac{3(\mathbf{m}\cdot\hat{\mathbf{r}})\hat{\mathbf{r}} - \mathbf{m}}{r^3} \qquad (r \gt 0).\;}$$

> **原点奇异项（Fermi 接触项）**：若把点磁偶极子看作半径趋于零的微小电流环（或均匀磁化小球，见自检问题 3），包含原点在内完整的分布表达式为
>
> $$\mathbf{B}_{\mathrm{dip}}(\mathbf{r}) = \frac{3(\mathbf{m}\cdot\hat{\mathbf{r}})\hat{\mathbf{r}} - \mathbf{m}}{r^3} + \frac{8\pi}{3}\mathbf{m}\delta^{(3)}(\mathbf{r}).$$
>
> 与第 3 章电偶极场的 $-\frac{4\pi}{3}\mathbf{p}\delta^{(3)}(\mathbf{r})$ 相比，系数从 $-\frac{4\pi}{3}$ 变成了 $+\frac{8\pi}{3}$：因为电荷对内部的电场从正电荷指向负电荷（与 $\mathbf{p}$ 反平行），而电流环内部的磁场方向与 $\mathbf{m}$ 同向！这一差异不仅是几何细节，在量子力学中直接决定了氢原子基态 $s$ 轨道的超精细结构劈裂（21 cm 谱线）。

最后，将小磁偶极子 $\mathbf{m}$ 置于外磁场 $\mathbf{B}(\mathbf{r})$ 中，由洛伦兹力 $\mathbf{F} = \frac{1}{c}\int \mathbf{J}\times\mathbf{B}\,\mathrm{d}^3r'$ 对 $\mathbf{B}$ 做一阶 Taylor 展开并再次运用反对称积分恒等式，可得偶极子所受的**力矩**、**合力**与**有效势能**：

$$\boldsymbol{\tau} = \mathbf{m}\times\mathbf{B}, \qquad \mathbf{F} = \nabla(\mathbf{m}\cdot\mathbf{B}), \qquad U = -\mathbf{m}\cdot\mathbf{B}.$$

均匀磁场中磁偶极子合力为零，只受力矩趋向于与外场对齐；非均匀磁场（如 Stern–Gerlach 实验）中，偶极子朝磁场梯度方向加速。

## 6. 磁介质：磁化强度、束缚电流与辅助场 $\mathbf{H}$

### 6.1 磁化强度与束缚电流的导出

宏观物质由大量原子/分子组成，每个微观单元都可能携带由电子轨道运动或自旋贡献的磁偶极矩。在宏观尺度的体积元 $\mathrm{d}^3r'$ 内做平均，定义**磁化强度**（magnetization）$\mathbf{M}(\mathbf{r}')$ 为单位体积的净磁偶极矩密度：$\mathrm{d}\mathbf{m} = \mathbf{M}(\mathbf{r}')\,\mathrm{d}^3r'$。

整个磁介质在场点 $\mathbf{r}$ 处产生的磁矢势等于所有体积元磁偶极势的叠加：

$$\mathbf{A}(\mathbf{r}) = \int_V \frac{\mathbf{M}(\mathbf{r}')\times(\mathbf{r}-\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert^3}\,\mathrm{d}^3r' = \int_V \mathbf{M}(\mathbf{r}')\times\nabla'\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)\mathrm{d}^3r'.$$

利用矢量恒等式 $\nabla'\times\left(\frac{\mathbf{M}}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right) = \frac{\nabla'\times\mathbf{M}}{\lvert\mathbf{r}-\mathbf{r}'\rvert} - \mathbf{M}\times\nabla'\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)$，把被积函数拆开，再应用旋度体积分公式 $\int_V (\nabla'\times\mathbf{F})\,\mathrm{d}^3r' = \oint_{\partial V} (\hat{\mathbf{n}}'\times\mathbf{F})\,\mathrm{d}a' = -\oint_{\partial V} (\mathbf{F}\times\hat{\mathbf{n}}')\,\mathrm{d}a'$（$\hat{\mathbf{n}}'$ 为介质表面外法矢）：

$$\mathbf{A}(\mathbf{r}) = \frac{1}{c}\int_V \frac{c\nabla'\times\mathbf{M}(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r' + \frac{1}{c}\oint_{\partial V} \frac{c\mathbf{M}(\mathbf{r}')\times\hat{\mathbf{n}}'}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}a'.$$

与第 4.2 节的磁矢势公式逐项对照，磁化介质产生的宏观磁场**完全等价于**以下两类**束缚电流**（bound current）在真空中产生的磁场：

$$\boxed{\;\mathbf{J}_b = c\nabla\times\mathbf{M}, \qquad \mathbf{K}_b = c\mathbf{M}\times\hat{\mathbf{n}}.\;}$$

物理图像一目了然：在均匀磁化区域内部，相邻分子电流在公共边界处方向相反、两两抵消（$\nabla\times\mathbf{M}=0$）；只有磁化不均匀时，抵消不完全才残留净**体束缚电流** $\mathbf{J}_b$；而在介质外表面，最外层分子电流外侧没有邻居抵消，汇合成**面束缚电流** $\mathbf{K}_b$。显然 $\nabla\cdot\mathbf{J}_b = c\nabla\cdot(\nabla\times\mathbf{M}) \equiv 0$，束缚电流自动满足稳恒条件。

### 6.2 辅助场 $\mathbf{H}$ 与介质中的静磁方程

将空间中的总电流分解为我们可以直接控制的**自由电流**（传导电流）$\mathbf{J}_f$ 与介质响应产生的束缚电流 $\mathbf{J}_b$：

$$\mathbf{J} = \mathbf{J}_f + \mathbf{J}_b = \mathbf{J}_f + c\nabla\times\mathbf{M}.$$

代入基本方程 $\nabla\times\mathbf{B} = \frac{4\pi}{c}\mathbf{J}$ 并移项合并旋度：

$$\nabla\times(\mathbf{B} - 4\pi\mathbf{M}) = \frac{4\pi}{c}\mathbf{J}_f.$$

由此自然定义**辅助场** $\mathbf{H}$（高斯制下 $\mathbf{B}$、$\mathbf{H}$、$\mathbf{M}$ 三者同量纲，历史上有高斯 $\mathrm{G}$ 与奥斯特 $\mathrm{Oe}$ 的不同名称，量纲完全相同）：

$$\boxed{\;\mathbf{H} \equiv \mathbf{B} - 4\pi\mathbf{M}.\;}$$

介质中的静磁方程组随之写作：

$$\boxed{\;\nabla\times\mathbf{H} = \frac{4\pi}{c}\mathbf{J}_f, \qquad \nabla\cdot\mathbf{B} = 0 \implies \nabla\cdot\mathbf{H} = -4\pi\nabla\cdot\mathbf{M}.\;}$$

积分形式为 $\oint_C \mathbf{H}\cdot\mathrm{d}\mathbf{l} = \frac{4\pi}{c}I_{f,\mathrm{enc}}$；跨越含自由面电流 $\mathbf{K}_f$ 的界面时，边值条件为 $B_{2\perp} = B_{1\perp}$ 与 $\hat{\mathbf{n}}\times(\mathbf{H}_2 - \mathbf{H}_1) = \frac{4\pi}{c}\mathbf{K}_f$。

> **不要混淆 $\mathbf{B}$ 与 $\mathbf{H}$**：物理上唯一的基本磁场是 $\mathbf{B}$（进入洛伦兹力且恒满足 $\nabla\cdot\mathbf{B}=0$）；$\mathbf{H}$ 是为了隐藏未知的束缚电流而构造的辅助场。注意 $\nabla\cdot\mathbf{H} = -4\pi\nabla\cdot\mathbf{M}$ 一般**不为零**——$\mathbf{H}$ 既有自由电流作为旋度源，又有等效"磁荷" $\rho_m = -\nabla\cdot\mathbf{M}$（及表面磁荷 $\sigma_m = \mathbf{M}\cdot\hat{\mathbf{n}}$）作为散度源。因此在无自由电流的永磁体内部，$\mathbf{H}$ 并不为零，反而与 $\mathbf{M}$ 反向（称为**退磁场**，见自检问题 3）。

### 6.3 线性磁介质与磁性分类

在弱场下，对各向同性线性磁介质，磁化强度正比于辅助场：

$$\mathbf{M} = \chi_m \mathbf{H} \implies \mathbf{B} = (1 + 4\pi\chi_m)\mathbf{H} \equiv \mu\mathbf{H},$$

其中 $\chi_m$ 为无量纲磁化率，$\mu = 1 + 4\pi\chi_m$ 为无量纲磁导率（与 SI 制的换算为 $\chi_m^{\mathrm{SI}} = 4\pi\chi_m^{\mathrm{G}}$，而 $\mu$ 数值相同）。此时介质内部 $\mathbf{J}_b = c\nabla\times(\chi_m\mathbf{H}) = 4\pi\chi_m\mathbf{J}_f$。

宏观磁性按响应行为可分为三类：

| 类型 | 磁化率 $\chi_m$ 特征 | 宏观现象学特征 | 典型代表 |
| --- | --- | --- | --- |
| 抗磁性 | $\chi_m \lt 0$（$\lvert\chi_m\rvert \sim 10^{-6}\text{–}10^{-5}$） | 外场诱导出反抗外场的感生磁矩；一切物质均具备的本底响应 | 铋、铜、水、超导体（完全抗磁 $\chi_m = -1/(4\pi)$） |
| 顺磁性 | $\chi_m \gt 0$（$\chi_m \sim 10^{-5}\text{–}10^{-3}$） | 原子具有固有磁矩，外场取向与热运动竞争，满足 Curie 定律 $\chi_m \propto 1/T$ | 铝、铂、液氧 |
| 铁磁性 | 强非线性、无单值 $\chi_m$ | 居里温度 $T_C$ 以下发生自发磁化（$\mathbf{M}\neq 0$），呈现磁畴与磁滞回线 | 铁、钴、镍 |

经典统计力学的 **Bohr–van Leeuwen 定理**证明，在严格经典热平衡下，正则动量平移可以完全消去配分函数中的磁矢势 $\mathbf{A}$，因此经典世界不可能存在任何净磁化（$\mathbf{M} \equiv 0$）。顺磁、抗磁与铁磁的真正微观机制纯粹是量子效应——涉及电子自旋、Landau 抗磁轨道量子化、泡利不相容原理以及导致铁磁序的海森堡交换相互作用，详述见凝聚态书[磁性与自旋波](../../condensed-matter/docs/07-magnetism.md)。

## 小结

本章从洛伦兹力与 Biot–Savart 定律出发，建立起高斯制静磁学的完整体系：

- **基本方程**：$\nabla\cdot\mathbf{B}=0$ 与 $\nabla\times\mathbf{B}=\frac{4\pi}{c}\mathbf{J}$，二者自洽依赖稳恒条件 $\nabla\cdot\mathbf{J}=0$；
- **势与规范**：无散条件引入磁矢势 $\mathbf{B}=\nabla\times\mathbf{A}$ 与局域规范自由度 $\mathbf{A}\to\mathbf{A}+\nabla\Lambda$，固定 Coulomb 规范 $\nabla\cdot\mathbf{A}=0$ 后化为矢量 Poisson 方程 $\nabla^2\mathbf{A}=-\frac{4\pi}{c}\mathbf{J}$；
- **多极与介质**：远场无磁单极，首项为磁偶极矩 $\mathbf{m}=\frac{1}{2c}\int \mathbf{r}'\times\mathbf{J}\,\mathrm{d}^3r'$；介质的磁化等价于束缚电流 $\mathbf{J}_b=c\nabla\times\mathbf{M}$、$\mathbf{K}_b=c\mathbf{M}\times\hat{\mathbf{n}}$，引入 $\mathbf{H}=\mathbf{B}-4\pi\mathbf{M}$ 得到 $\nabla\times\mathbf{H}=\frac{4\pi}{c}\mathbf{J}_f$。

**向下游的接口**：
1. **通向第 6 章**：解除 $\nabla\cdot\mathbf{J}=0$ 的限制后，静磁 Ampère 定律的散度矛盾迫使我们引入位移电流，与 Faraday 电磁感应共同闭合完整的 Maxwell 方程组。
2. **通向第 12 章**：洛伦兹力中同量纲的 $(\mathbf{E},\mathbf{B})$ 将合并为四维场强张量 $F_{\mu\nu}$，标势 $\phi$ 与矢势 $\mathbf{A}$ 合并为四维规范势 $A^\mu = (\phi,\mathbf{A})$。
3. **通向 QFT 书**：本章初现的 $\mathbf{A}\to\mathbf{A}+\nabla\Lambda$ 将在[协变电磁学](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)与[整体对称与规范对称](../../qft-sm/docs/stage-05-symmetry-group-theory/02-global-vs-gauge-symmetry.md)中升级为支配基本粒子相互作用的局域规范原理。

## 自检问题

**1.** 半径为 $R$ 的无限长直圆柱导线沿 $+\hat{\mathbf{z}}$ 方向通有均匀分布的稳恒总电流 $I$。用高斯制求空间各处（$s \lt R$ 与 $s \gt R$）的磁场 $\mathbf{B}$ 与满足 Coulomb 规范的磁矢势 $\mathbf{A}$（取参考点 $\mathbf{A}(R)=0$），并验证 $\mathbf{A}$ 在柱面 $s=R$ 处连续、法向导数连续且满足矢量 Poisson 方程 $\nabla^2\mathbf{A} = -\frac{4\pi}{c}\mathbf{J}$。

<details markdown="1"><summary>点击显示答案</summary>

柱坐标系 $(s,\phi,z)$ 下，体电流密度为

$$\mathbf{J}(s) = \begin{cases} \dfrac{I}{\pi R^2}\hat{\mathbf{z}}, & s \lt R, \\ 0, & s \gt R. \end{cases}$$

由柱对称性与右手定则，$\mathbf{B} = B_\phi(s)\hat{\boldsymbol{\phi}}$。取半径为 $s$ 的同轴圆周应用 Ampère 定律 $\oint \mathbf{B}\cdot\mathrm{d}\mathbf{l} = \frac{4\pi}{c}I_{\mathrm{enc}}$：

- 当 $s \lt R$ 时，$I_{\mathrm{enc}} = I\frac{s^2}{R^2}$，故 $2\pi s B_\phi = \frac{4\pi}{c}I\frac{s^2}{R^2} \implies \mathbf{B} = \dfrac{2Is}{cR^2}\hat{\boldsymbol{\phi}}$；
- 当 $s \gt R$ 时，$I_{\mathrm{enc}} = I$，故 $2\pi s B_\phi = \frac{4\pi}{c}I \implies \mathbf{B} = \dfrac{2I}{cs}\hat{\boldsymbol{\phi}}$。

设磁矢势沿电流方向且仅依赖 $s$：$\mathbf{A} = A_z(s)\hat{\mathbf{z}}$。自动满足 Coulomb 规范 $\nabla\cdot\mathbf{A} = \partial_z A_z(s) = 0$。由柱坐标旋度公式 $\nabla\times\mathbf{A} = -\frac{\mathrm{d}A_z}{\mathrm{d}s}\hat{\boldsymbol{\phi}} = B_\phi\hat{\boldsymbol{\phi}}$，即 $\frac{\mathrm{d}A_z}{\mathrm{d}s} = -B_\phi(s)$。结合边界条件 $A_z(R)=0$ 积分：

- $s \lt R$：$A_z(s) = -\int_R^s \frac{2Is'}{cR^2}\,\mathrm{d}s' = \dfrac{I}{c}\left(1 - \dfrac{s^2}{R^2}\right)$；
- $s \gt R$：$A_z(s) = -\int_R^s \frac{2I}{cs'}\,\mathrm{d}s' = -\dfrac{2I}{c}\ln\!\left(\dfrac{s}{R}\right)$。

验证连续性与 Poisson 方程：
1. 在 $s=R$ 处，$A_z(R^-) = 0 = A_z(R^+)$，连续；法向导数 $A_z'(R^-) = -\frac{2I}{cR} = A_z'(R^+)$，同样连续（因为柱面上没有面电流 $\mathbf{K}=0$）。
2. 在柱坐标下拉普拉斯算符作用于 $A_z(s)$ 为 $\nabla^2 A_z = \frac{1}{s}\frac{\mathrm{d}}{\mathrm{d}s}\left(s\frac{\mathrm{d}A_z}{\mathrm{d}s}\right)$：
   - $s \lt R$：$\nabla^2 A_z = \frac{1}{s}\frac{\mathrm{d}}{\mathrm{d}s}\left(-\frac{2Is^2}{cR^2}\right) = -\frac{4I}{cR^2} = -\frac{4\pi}{c}\left(\frac{I}{\pi R^2}\right) = -\frac{4\pi}{c}J_z$；
   - $s \gt R$：$\nabla^2 A_z = \frac{1}{s}\frac{\mathrm{d}}{\mathrm{d}s}\left(-\frac{2I}{c}\right) = 0$。

处处严格满足矢量 Poisson 方程。$\square$

</details>

**2.** 对局域稳恒电流分布（无穷远处 $\mathbf{J}=0$ 且 $\nabla'\cdot\mathbf{J}=0$），证明磁矢势积分公式 $\mathbf{A}(\mathbf{r}) = \frac{1}{c}\int \frac{\mathbf{J}(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r'$ 自动满足 Coulomb 规范 $\nabla\cdot\mathbf{A} = 0$。若电流不再稳恒（$\nabla'\cdot\mathbf{J} = -\partial\rho/\partial t \neq 0$），静磁 Biot–Savart 积分公式计算的 $\mathbf{B}(\mathbf{r})$ 还会满足 Ampère 定律吗？请直接给出误差项。

<details markdown="1"><summary>点击显示答案</summary>

对 $\mathbf{A}(\mathbf{r})$ 取场点散度，并把 $\nabla\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)$ 换成 $-\nabla'\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)$：

$$\nabla\cdot\mathbf{A}(\mathbf{r}) = \frac{1}{c}\int_V \mathbf{J}(\mathbf{r}')\cdot\nabla\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)\mathrm{d}^3r' = -\frac{1}{c}\int_V \mathbf{J}(\mathbf{r}')\cdot\nabla'\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)\mathrm{d}^3r'.$$

利用乘积法则 $\nabla'\cdot\left(\frac{\mathbf{J}(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right) = \frac{\nabla'\cdot\mathbf{J}(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert} + \mathbf{J}(\mathbf{r}')\cdot\nabla'\left(\frac{1}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\right)$ 并做分部积分：

$$\nabla\cdot\mathbf{A}(\mathbf{r}) = -\frac{1}{c}\oint_{\partial V} \frac{\mathbf{J}(\mathbf{r}')\cdot\mathrm{d}\mathbf{a}'}{\lvert\mathbf{r}-\mathbf{r}'\rvert} + \frac{1}{c}\int_V \frac{\nabla'\cdot\mathbf{J}(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r'.$$

将积分区域 $V$ 取到包含全部电流的外部，边界上 $\mathbf{J}=0$，第一项为零；又因稳恒条件 $\nabla'\cdot\mathbf{J}=0$，第二项亦为零。因此 $\nabla\cdot\mathbf{A}=0$ 严格成立。

若电流非稳恒，令 $\nabla'\cdot\mathbf{J} = -\frac{\partial\rho}{\partial t}$，沿用第 3.2 节的推导，Biot–Savart 积分给出的场满足 $\mathbf{B} = \nabla\times\mathbf{A}$，其旋度为

$$\nabla\times\mathbf{B} = \nabla(\nabla\cdot\mathbf{A}) - \nabla^2\mathbf{A} = \frac{4\pi}{c}\mathbf{J}(\mathbf{r}) + \frac{1}{c}\nabla\int_V \frac{\nabla'\cdot\mathbf{J}(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r'.$$

将 $\nabla'\cdot\mathbf{J} = -\frac{\partial\rho}{\partial t}$ 代入，注意到静电场 $\mathbf{E}_{\mathrm{C}}(\mathbf{r}) = -\nabla\int \frac{\rho(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r'$，误差项恰为

$$\frac{1}{c}\nabla\int_V \frac{-\partial_t\rho(\mathbf{r}')}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r' = \frac{1}{c}\frac{\partial\mathbf{E}_{\mathrm{C}}}{\partial t} \neq 0.$$

因此静磁 Biot–Savart 定律在非稳恒情形下不再满足 $\nabla\times\mathbf{B} = \frac{4\pi}{c}\mathbf{J}$——误差项恰好预告了第 6 章的 Maxwell 位移电流 $\frac{1}{c}\frac{\partial\mathbf{E}}{\partial t}$！$\square$

</details>

**3.** 考虑半径为 $R$ 的均匀磁化球体，其内部磁化强度为常矢量 $\mathbf{M} = M_0\hat{\mathbf{z}}$，空间无自由电流（$\mathbf{J}_f = 0$）。求球内（$r \lt R$）与球外（$r \gt R$）的磁场 $\mathbf{B}$ 与辅助场 $\mathbf{H}$；验证界面上 $\mathbf{B}$ 的切向跳变恰与束缚面电流 $\mathbf{K}_b = c\mathbf{M}\times\hat{\mathbf{r}}$ 吻合，并说明为何球内磁场与第 5.2 节的 Fermi 接触项 $\frac{8\pi}{3}\mathbf{m}\delta^{(3)}(\mathbf{r})$ 直接相连。

<details markdown="1"><summary>点击显示答案</summary>

因全空间 $\mathbf{J}_f = 0$，有 $\nabla\times\mathbf{H} = 0$，故可引入磁标势 $\mathbf{H} = -\nabla\Phi_m$。又由 $\nabla\cdot\mathbf{H} = -4\pi\nabla\cdot\mathbf{M}$：

- 球内与球外均满足 $\nabla\cdot\mathbf{M} = 0$，故 $\nabla^2\Phi_m = 0$；
- 球面 $r=R$ 处，由 $B_{\mathrm{out},r} = B_{\mathrm{in},r}$ 得 $H_{\mathrm{out},r} - H_{\mathrm{in},r} = 4\pi M_0\cos\theta$，等效于带有表面"磁荷" $\sigma_m = \mathbf{M}\cdot\hat{\mathbf{r}} = M_0\cos\theta$ 的球壳。

这与第 3 章均匀极化球体（$\sigma_b = P_0\cos\theta$）的边值问题在数学上完全同构。取球谐 $l=1$ 试探解（球内有限、球外衰减）：

$$\Phi_m(r,\theta) = \begin{cases} A r\cos\theta, & r \lt R, \\ \dfrac{C}{r^2}\cos\theta, & r \gt R. \end{cases}$$

由 $\Phi_m$ 在 $r=R$ 连续得 $A R = C/R^2 \implies C = A R^3$；由法向跳变 $-\frac{\partial\Phi_m}{\partial r}\big\rvert_{R^+} + \frac{\partial\Phi_m}{\partial r}\big\rvert_{R^-} = 4\pi M_0\cos\theta$ 得

$$\frac{2C}{R^3} + A = 3A = 4\pi M_0 \implies A = \frac{4\pi}{3}M_0, \qquad C = \frac{4\pi}{3}R^3 M_0 = m,$$

其中 $\mathbf{m} = \frac{4\pi}{3}R^3\mathbf{M}$ 是球体的总磁偶极矩。由此立刻得：

- **球内（$r \lt R$）**：

$$\mathbf{H}_{\mathrm{in}} = -\nabla(A z) = -\frac{4\pi}{3}\mathbf{M}, \qquad \mathbf{B}_{\mathrm{in}} = \mathbf{H}_{\mathrm{in}} + 4\pi\mathbf{M} = \frac{8\pi}{3}\mathbf{M}.$$

（注意球内 $\mathbf{H}$ 与 $\mathbf{M}$ 反向，是典型的退磁场；而 $\mathbf{B}$ 与 $\mathbf{M}$ 同向！）

- **球外（$r \gt R$）**：$\mathbf{M}=0$，故 $\mathbf{B}_{\mathrm{out}} = \mathbf{H}_{\mathrm{out}} = -\nabla\left(\frac{\mathbf{m}\cdot\hat{\mathbf{r}}}{r^2}\right) = \dfrac{3(\mathbf{m}\cdot\hat{\mathbf{r}})\hat{\mathbf{r}} - \mathbf{m}}{r^3}$，为严格的纯偶极场。

**验证界面跳变**：在 $r=R$ 处，束缚面电流 $\mathbf{K}_b = c\mathbf{M}\times\hat{\mathbf{r}} = c M_0(\cos\theta\,\hat{\mathbf{r}} - \sin\theta\,\hat{\boldsymbol{\theta}})\times\hat{\mathbf{r}} = c M_0\sin\theta\,\hat{\boldsymbol{\phi}}$。另一方面，切向磁场分量为 $B_{\mathrm{in},\theta} = -\frac{8\pi}{3}M_0\sin\theta$ 与 $B_{\mathrm{out},\theta} = \frac{m\sin\theta}{R^3} = \frac{4\pi}{3}M_0\sin\theta$，跳变为

$$\mathbf{B}_{\mathrm{out},\parallel} - \mathbf{B}_{\mathrm{in},\parallel} = \left(\frac{4\pi}{3} + \frac{8\pi}{3}\right)M_0\sin\theta\,\hat{\boldsymbol{\theta}} = 4\pi M_0\sin\theta\,\hat{\boldsymbol{\theta}} = \frac{4\pi}{c}\mathbf{K}_b\times\hat{\mathbf{r}},$$

完全吻合！

**与接触项的联系**：将球内磁场在球体积分得 $\int_{r \lt R} \mathbf{B}_{\mathrm{in}}\,\mathrm{d}^3r = \frac{4\pi}{3}R^3 \cdot \frac{8\pi}{3}\mathbf{M} = \frac{8\pi}{3}\mathbf{m}$。固定 $\mathbf{m}$ 而令 $R \to 0$，球内贡献就坍缩为原点处的分布 $\frac{8\pi}{3}\mathbf{m}\delta^{(3)}(\mathbf{r})$——这正是物理磁偶极子 Fermi 接触项的几何来源。$\square$

</details>

**4.** 均匀静磁场 $\mathbf{B} = B_0\hat{\mathbf{z}}$ 在量子力学（Landau 能级）中常用两种不同的磁矢势表示：对称规范 $\mathbf{A}_S = \frac{1}{2}\mathbf{B}\times\mathbf{r}$ 与 Landau 规范 $\mathbf{A}_L = B_0 x\,\hat{\mathbf{y}}$。
(a) 验证二者给出相同的磁场 $\mathbf{B}$，且均满足 Coulomb 规范 $\nabla\cdot\mathbf{A} = 0$；
(b) 显式求出将 $\mathbf{A}_S$ 变为 $\mathbf{A}_L$ 的规范函数 $\Lambda(\mathbf{r})$；
(c) 为什么已经施加了 Coulomb 规范条件 $\nabla\cdot\mathbf{A}=0$，磁矢势仍然不唯一？

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 写出分量形式：

$$\mathbf{A}_S = \frac{B_0}{2}(-y\hat{\mathbf{x}} + x\hat{\mathbf{y}}), \qquad \mathbf{A}_L = B_0 x\hat{\mathbf{y}}.$$

分别计算旋度与散度：

$$\nabla\times\mathbf{A}_S = \left[\frac{\partial}{\partial x}\left(\frac{B_0}{2}x\right) - \frac{\partial}{\partial y}\left(-\frac{B_0}{2}y\right)\right]\hat{\mathbf{z}} = B_0\hat{\mathbf{z}}, \qquad \nabla\cdot\mathbf{A}_S = 0.$$

$$\nabla\times\mathbf{A}_L = \frac{\partial}{\partial x}(B_0 x)\hat{\mathbf{z}} = B_0\hat{\mathbf{z}}, \qquad \nabla\cdot\mathbf{A}_L = 0.$$

两者确为同一均匀磁场的矢势，且均满足 Coulomb 规范。

**(b)** 求差 $\mathbf{A}_L - \mathbf{A}_S = \nabla\Lambda$：

$$\mathbf{A}_L - \mathbf{A}_S = \frac{B_0}{2}(y\hat{\mathbf{x}} + x\hat{\mathbf{y}}) = \nabla\left(\frac{1}{2}B_0 xy\right).$$

因此规范函数为（相差任意常数）：

$$\Lambda(x,y) = \frac{1}{2}B_0 xy.$$

**(c)** 对满足 Coulomb 规范 $\nabla\cdot\mathbf{A}=0$ 的矢势再做规范变换 $\mathbf{A}' = \mathbf{A} + \nabla\Lambda$，新矢势仍满足 Coulomb 规范的条件是

$$\nabla\cdot\mathbf{A}' = \nabla\cdot\mathbf{A} + \nabla^2\Lambda = 0 \iff \nabla^2\Lambda = 0.$$

也就是说，所有**调和函数** $\Lambda$ 都构成了 Coulomb 规范下的**剩余规范自由度**（本例中 $\nabla^2(\frac{1}{2}B_0 xy) = 0$ 恰是调和函数）。仅当同时要求无穷远处边界条件 $\mathbf{A}(\mathbf{r})\to 0$（从而 $\nabla\Lambda\to 0$，由 Liouville 定理调和函数只能是常数）时，Coulomb 规范才能唯一确定 $\mathbf{A}$；而均匀磁场充满全空间、矢势在无穷远处线性发散，因此允许非平凡的调和剩余规范变换。$\square$

</details>

**5.** 半径为 $R$ 的圆形细导线置于 $xy$ 平面、圆心在原点，沿逆时针方向通有稳恒电流 $I$。用 Biot–Savart 定律严格求出 $z$ 轴上的磁场 $\mathbf{B}(0,0,z)$；再在 $\lvert z \rvert \gg R$ 下展开到次领头阶，验证领头项与磁偶极公式 $\mathbf{B}_{\mathrm{dip}}$ 一致，并解释为何 $1/\lvert z \rvert^4$ 阶（磁四极）项严格为零。

<details markdown="1"><summary>点击显示答案</summary>

取柱坐标描述圆环：源点 $\mathbf{r}' = R\hat{\mathbf{s}}'$，线元 $\mathrm{d}\mathbf{l}' = R\,\mathrm{d}\phi'\,\hat{\boldsymbol{\phi}}'$；场点 $\mathbf{r} = z\hat{\mathbf{z}}$，故

$$\mathbf{r} - \mathbf{r}' = z\hat{\mathbf{z}} - R\hat{\mathbf{s}}', \qquad \lvert\mathbf{r}-\mathbf{r}'\rvert = \sqrt{R^2 + z^2}.$$

计算叉积（利用 $\hat{\boldsymbol{\phi}}'\times\hat{\mathbf{z}} = \hat{\mathbf{s}}'$ 与 $\hat{\boldsymbol{\phi}}'\times\hat{\mathbf{s}}' = -\hat{\mathbf{z}}$）：

$$\mathrm{d}\mathbf{l}'\times(\mathbf{r}-\mathbf{r}') = R\,\mathrm{d}\phi'\,(z\hat{\mathbf{s}}' + R\hat{\mathbf{z}}).$$

代入 Biot–Savart 定律对 $\phi' \in [0,2\pi)$ 积分，径向分量 $\int_0^{2\pi}\hat{\mathbf{s}}'\,\mathrm{d}\phi' = 0$，只剩 $z$ 分量：

$$\mathbf{B}(0,0,z) = \frac{I}{c}\int_0^{2\pi} \frac{R^2\hat{\mathbf{z}}}{(R^2+z^2)^{3/2}}\,\mathrm{d}\phi' = \frac{2\pi I R^2}{c(R^2+z^2)^{3/2}}\hat{\mathbf{z}}.$$

当 $\lvert z \rvert \gg R$ 时，提出 $\lvert z \rvert^3$ 并做二项式展开：

$$B_z(z) = \frac{2\pi I R^2}{c\lvert z \rvert^3}\left(1 + \frac{R^2}{z^2}\right)^{-3/2} = \frac{2\pi I R^2}{c\lvert z \rvert^3}\left[1 - \frac{3}{2}\frac{R^2}{z^2} + O\!\left(\frac{R^4}{z^4}\right)\right].$$

另一方面，圆环磁偶极矩为 $\mathbf{m} = \frac{I\pi R^2}{c}\hat{\mathbf{z}}$；在 $z$ 轴上 $\hat{\mathbf{r}} = \pm\hat{\mathbf{z}}$，磁偶极公式给出

$$\mathbf{B}_{\mathrm{dip}}(0,0,z) = \frac{3(\mathbf{m}\cdot\hat{\mathbf{r}})\hat{\mathbf{r}} - \mathbf{m}}{\lvert z \rvert^3} = \frac{2m}{\lvert z \rvert^3}\hat{\mathbf{z}} = \frac{2\pi I R^2}{c\lvert z \rvert^3}\hat{\mathbf{z}},$$

与严格解的领头项完全一致！

次领头修正是 $O(1/\lvert z \rvert^5)$ 阶（磁八极项），$1/\lvert z \rvert^4$ 阶（磁四极项）严格为零。原因在于**空间反演（宇称）对称性**：圆环在 $\mathbf{r}'\to -\mathbf{r}'$ 下几何重合，而电流方向反向，即 $\mathbf{J}(-\mathbf{r}') = -\mathbf{J}(\mathbf{r}')$。磁矢势多极展开中 $1/r^3$ 的四极项被积函数形如 $x'_i x'_j J_k(\mathbf{r}')$，在反演下变号（为奇函数），全空间积分必严格为零，故 $z$ 轴上不会出现 $1/\lvert z \rvert^4$ 阶磁场。$\square$

</details>

## 参考

- Griffiths《Introduction to Electrodynamics》第 5 章（静磁学：洛伦兹力、Biot–Savart 定律、Ampère 定律、磁矢势与磁多极展开）、第 6 章（物质中的磁场：磁化、束缚电流与辅助场 $\mathbf{H}$；注意 Griffiths 采用 SI 制，与本章高斯制公式换算见第 16 章）。
- Jackson《Classical Electrodynamics》（第 3 版）第 5 章（§5.1–5.10：高斯制静磁学、矢势与规范、多极展开、均匀磁化球体与介质边界条件）。
- Landau & Lifshitz 卷 2《场论》§43–44（恒定磁场、磁矩）与卷 8《连续介质电动力学》§29–30（介质中的静磁场）。
- 本仓库上下游笔记：附录[单位制对照](16-units-conversion-appendix.md)；凝聚态书[磁性与自旋波](../../condensed-matter/docs/07-magnetism.md)；QFT 书[协变电磁学](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)与[整体对称与规范对称](../../qft-sm/docs/stage-05-symmetry-group-theory/02-global-vs-gauge-symmetry.md)。
