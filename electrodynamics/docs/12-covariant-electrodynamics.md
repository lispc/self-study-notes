# 电动力学的协变形式：从场强张量到相对论拉格朗日体系

> **路线图位置**：电动力学 · 第 3 部分（狭义相对论）· 第 12 章  
> **前置知识**：[第 6 章 电磁感应与位移电流](06-induction-displacement-current.md)、[第 7 章 场的守恒律](07-conservation-laws-fields.md)、[第 11 章 狭义相对论运动学](11-special-relativity-kinematics.md)、[理论力学：最小作用量原理](../../classical-mechanics/docs/05-least-action-principle.md)、[理论力学：哈密顿方程与 Poisson 括号](../../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md)  
> **学习目标**：在高斯制（显式保留 $c$）与 $(+,-,-,-)$ 度规下，将电荷流、电磁势与场强打包为四维对象 $J^\mu$、$A^\mu$、$F_{\mu\nu}$；将四条三维 Maxwell 方程压缩为两条协变张量方程；推导电磁场的洛伦兹变换与两个洛伦兹不变量；从相对论不变作用量出发，完整推出带电粒子的拉格朗日、协变洛伦兹力方程与哈密顿量；构造电磁场拉氏量密度与对称能动张量 $T^{\mu\nu}$，与第 7 章的 $u,\mathbf{S},T_{ij}$ 逐项对账，并打通通向 Heaviside–Lorentz 制与 QFT 书的换算接口。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。本章沿用第 11 章与 [QFT 书](../../qft-sm/README.md)的 Minkowski 度规号差 $\eta_{\mu\nu}=\mathrm{diag}(+1,-1,-1,-1)$（与[广义相对论书](../../general-relativity/README.md)的 $(-,+,+,+)$ 相反），四维坐标 $x^\mu=(ct,\mathbf{r})$，四维导数 $\partial_\mu=\frac{\partial}{\partial x^\mu}=(\frac{1}{c}\partial_t,\nabla)$、$\partial^\mu=\eta^{\mu\nu}\partial_\nu=(\frac{1}{c}\partial_t,-\nabla)$，显式保留光速 $c$。

## 1. 一句话总结

**三维电动力学把一个统一的四维反对称张量场 $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ 依参考系剖成了 $\mathbf{E}$ 和 $\mathbf{B}$ 两张切片；一旦回到四维时空，四条 Maxwell 方程坍缩为一条含源动力学方程 $\partial_\mu F^{\mu\nu}=\frac{4\pi}{c}J^\nu$ 与一条几何恒等式 $\partial_{[\lambda}F_{\mu\nu]}=0$，带电粒子运动与场能动量守恒则分别由两个极简的洛伦兹不变作用量统一产出。**

## 2. 四维流、四维势与规范自由度

回顾高斯制下真空中的四条三维 Maxwell 方程：

$$\nabla\cdot\mathbf{E} = 4\pi\rho, \qquad \nabla\times\mathbf{B} - \frac{1}{c}\frac{\partial\mathbf{E}}{\partial t} = \frac{4\pi}{c}\mathbf{J},$$

$$\nabla\cdot\mathbf{B} = 0, \qquad \nabla\times\mathbf{E} + \frac{1}{c}\frac{\partial\mathbf{B}}{\partial t} = \mathbf{0}.$$

第 10–11 章已经表明，Maxwell 方程天然满足洛伦兹不变性，而非 Galileo 不变性。三维写法之所以显得繁复，是因为它强行拆分了时空坐标 $(ct,\mathbf{r})$、源 $(\rho,\mathbf{J})$ 与场 $(\mathbf{E},\mathbf{B})$。下面逐一将其重组为四维张量。

### 2.1 四维流 $J^\mu$ 与电荷守恒

实验事实表明，**总电荷 $q$ 是洛伦兹标量**（高速运动的电子与静止电子带电量严格相等，否则高速加热的电中性气体将显电性）。考虑以速度 $\mathbf{v}$ 运动的微元电荷 $\mathrm{d}q = \rho\,\mathrm{d}^3 r = \rho_0\,\mathrm{d}^3 r_0$，其中下标 $0$ 表示瞬时静止系。由于沿运动方向的洛伦兹收缩 $\mathrm{d}^3 r = \mathrm{d}^3 r_0 / \gamma$（$\gamma=(1-v^2/c^2)^{-1/2}$），电荷密度必按 $\rho = \gamma\rho_0$ 变换，而电流密度 $\mathbf{J}=\rho\mathbf{v}=\gamma\rho_0\mathbf{v}$。对照四维速度 $u^\mu = \mathrm{d}x^\mu/\mathrm{d}\tau = \gamma(c,\mathbf{v})$，立即得到**四维电流密度**（四维流）：

$$\boxed{J^\mu = (c\rho,\,\mathbf{J}) = \rho_0 u^\mu, \qquad J_\mu = \eta_{\mu\nu}J^\nu = (c\rho,\,-\mathbf{J}).}$$

因为 $\rho_0$ 是标量、$u^\mu$ 是逆变四维矢量，$J^\mu$ 确为严格的四维矢量。用四维导数 $\partial_\mu=(\frac{1}{c}\partial_t,\nabla)$ 缩并，电荷守恒的连续性方程写成单一的洛伦兹标量方程：

$$\boxed{\partial_\mu J^\mu = \frac{1}{c}\frac{\partial(c\rho)}{\partial t} + \nabla\cdot\mathbf{J} = \frac{\partial\rho}{\partial t} + \nabla\cdot\mathbf{J} = 0.}$$

### 2.2 四维势 $A^\mu$、规范变换与 Lorenz 规范

两条齐次 Maxwell 方程不含源，直接保证了电磁势的存在（第 4、6 章）：

$$\mathbf{B} = \nabla\times\mathbf{A}, \qquad \mathbf{E} = -\nabla\phi - \frac{1}{c}\frac{\partial\mathbf{A}}{\partial t}.$$

在高斯制下，$\phi$ 与 $\mathbf{A}$ 具有完全相同的量纲（$[\phi]=[\mathbf{A}]=M^{1/2}L^{1/2}T^{-1}$），自然拼成**四维势**：

$$\boxed{A^\mu = (\phi,\,\mathbf{A}), \qquad A_\mu = \eta_{\mu\nu}A^\nu = (\phi,\,-\mathbf{A}).}$$

给定 $(\mathbf{E},\mathbf{B})$，四维势并不唯一。对任意二阶可微标量函数 $\Lambda(x)$，作**规范变换**

$$A_\mu \longrightarrow A'_\mu = A_\mu - \partial_\mu\Lambda \quad \Longleftrightarrow \quad \phi' = \phi - \frac{1}{c}\frac{\partial\Lambda}{\partial t},\quad \mathbf{A}' = \mathbf{A} + \nabla\Lambda,$$

（若记 $\alpha=-\Lambda$，即 [QFT 书](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md) 中的 $A_\mu\to A_\mu+\partial_\mu\alpha$），$\mathbf{E}$ 与 $\mathbf{B}$ 严格不变。利用这一冗余，总可以施加洛伦兹不变的 **Lorenz 规范条件**（由丹麦物理学家 Ludvig Lorenz 于 1867 年提出，不同于 Hendrik Lorentz）：

$$\boxed{\partial_\mu A^\mu = \frac{1}{c}\frac{\partial\phi}{\partial t} + \nabla\cdot\mathbf{A} = 0.}$$

若原势不满足该条件，只需取满足非齐次波动方程 $\Box\Lambda = \partial_\mu A^\mu$ 的 $\Lambda$ 即可切入 Lorenz 规范，其中 **d'Alembert 算符** $\Box \equiv \partial_\mu\partial^\mu = \frac{1}{c^2}\partial_t^2 - \nabla^2$ 是洛伦兹标量。将势代入两条含源 Maxwell 方程，Lorenz 条件消去交叉项，得到四个退耦的协变波动方程：

$$\boxed{\Box A^\mu = \frac{4\pi}{c} J^\mu, \qquad \text{即}\quad \left(\frac{1}{c^2}\frac{\partial^2}{\partial t^2} - \nabla^2\right)\phi = 4\pi\rho, \quad \left(\frac{1}{c^2}\frac{\partial^2}{\partial t^2} - \nabla^2\right)\mathbf{A} = \frac{4\pi}{c}\mathbf{J}.}$$

由于 $J^\mu$ 是四维矢量、$\Box$ 是标量算符，这反过来从动力学层面证实了 $A^\mu$ 的四维矢量身份。注意 Lorenz 规范并未耗尽全部规范自由度：再叠加任意满足齐次方程 $\Box\Lambda=0$ 的函数 $\Lambda$，仍保持 $\partial_\mu A'^\mu=0$；这股**剩余规范自由度**正是自由电磁波仅有 2 个（而非 4 个）独立横向偏振的根源。

## 3. 电磁场强张量与协变 Maxwell 方程

### 3.1 场强张量 $F_{\mu\nu}$ 的定义与显式矩阵

为了从 $A_\mu$ 中剥离规范冗余、提取纯物理场量，定义二阶反对称的**电磁场强张量**：

$$\boxed{F_{\mu\nu} \equiv \partial_\mu A_\nu - \partial_\nu A_\mu.}$$

立刻可核对两条基本性质：第一，反对称性 $F_{\mu\nu}=-F_{\nu\mu}$ 使其仅有 $\binom{4}{2}=6$ 个独立分量，恰好容纳 $\mathbf{E}$ 和 $\mathbf{B}$ 的 6 个分量；第二，规范不变性 $F'_{\mu\nu} = F_{\mu\nu} - (\partial_\mu\partial_\nu - \partial_\nu\partial_\mu)\Lambda = F_{\mu\nu}$。逐分量核对（注意 $A_0=\phi$、$A_i=-A^i$，三维矢量分量写为 $E_i, B_i, A^i$）：

- **时空混合分量**：$F_{0i} = \partial_0 A_i - \partial_i A_0 = -\frac{1}{c}\partial_t A^i - \partial_i\phi = E_i$；
- **纯空间分量**：$F_{ij} = \partial_i A_j - \partial_j A_i = -(\partial_i A^j - \partial_j A^i) = -\epsilon_{ijk} B_k$（验算：$\epsilon_{ijk}\epsilon_{klm}\partial_l A^m = \partial_i A^j - \partial_j A^i$）。

用逆变度规 $\eta^{\mu\alpha}\eta^{\nu\beta}$ 升指标，得 $F^{0i}=\eta^{00}\eta^{ii}F_{0i}=-E_i$ 与 $F^{ij}=\eta^{ii}\eta^{jj}F_{ij}=F_{ij}=-\epsilon_{ijk}B_k$。写成显式 $4\times 4$ 矩阵（行标 $\mu=0,1,2,3$，列标 $\nu=0,1,2,3$）：

$$\boxed{F^{\mu\nu} = \begin{pmatrix}
0 & -E_x & -E_y & -E_z \\
E_x & 0 & -B_z & B_y \\
E_y & B_z & 0 & -B_x \\
E_z & -B_y & B_x & 0
\end{pmatrix}, \qquad
F_{\mu\nu} = \begin{pmatrix}
0 & E_x & E_y & E_z \\
-E_x & 0 & -B_z & B_y \\
-E_y & B_z & 0 & -B_x \\
-E_z & -B_y & B_x & 0
\end{pmatrix}.}$$

**符号核对备忘**：$F^{\mu\nu}$ 到 $F_{\mu\nu}$ 相当于把 $\mathbf{E}\to -\mathbf{E}$、$\mathbf{B}\to +\mathbf{B}$（因为时间指标升降不变号，空间指标升降各翻一次号）。在 $(+,-,-,-)$ 下牢记 $F^{0i}=-E_i$、$F_{0i}=+E_i$、$F^{ij}=F_{ij}=-\epsilon_{ijk}B_k$，可避免绝大多数符号错误。

### 3.2 含源 Maxwell 方程与电荷守恒的自动蕴含

四条方程中的两条含源方程合并为单一协变张量方程：

$$\boxed{\partial_\mu F^{\mu\nu} = \frac{4\pi}{c} J^\nu.}$$

逐分量检验：

- **$\nu=0$**：因 $F^{00}=0$，仅剩空间项 $\partial_i F^{i0} = \partial_i(+E_i) = \nabla\cdot\mathbf{E} = \frac{4\pi}{c}(c\rho) = 4\pi\rho$，即 Gauss 定律；
- **$\nu=i$**：$\partial_0 F^{0i} + \partial_j F^{ji} = \frac{1}{c}\partial_t(-E_i) + \partial_j(+\epsilon_{ijk}B_k) = -\frac{1}{c}\partial_t E_i + (\nabla\times\mathbf{B})_i = \frac{4\pi}{c}J_i$，即 Ampère–Maxwell 定律。

若将 $F^{\mu\nu}=\partial^\mu A^\nu-\partial^\nu A^\mu$ 代入，立即得 $\Box A^\nu - \partial^\nu(\partial_\mu A^\mu) = \frac{4\pi}{c}J^\nu$，在 Lorenz 规范下回归第 2.2 节的波动方程。更深刻的是，对上式两边再取四维散度 $\partial_\nu$：

$$\frac{4\pi}{c}\partial_\nu J^\nu = \partial_\nu\partial_\mu F^{\mu\nu} \equiv 0,$$

因为对称算符 $\partial_\nu\partial_\mu$ 与反对称张量 $F^{\mu\nu}$ 的完全缩并恒为零。也就是说，**电荷守恒不是额外附加条件，而是协变场方程自洽性的必然推论**——历史上 Maxwell 补上位移电流的真实含义，正是为了闭合 $F^{\mu\nu}$ 的反对称结构以兼容 $\partial_\nu J^\nu=0$。

### 3.3 齐次 Maxwell 方程：Bianchi 恒等式与对偶张量

剩余两条齐次方程合写为 **Bianchi 恒等式**：

$$\boxed{\partial_\lambda F_{\mu\nu} + \partial_\mu F_{\nu\lambda} + \partial_\nu F_{\lambda\mu} = 0 \qquad (\text{简记 } \partial_{[\lambda}F_{\mu\nu]}=0).}$$

把 $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ 代入，六项二阶偏导两两抵消，故它是势存在性的直接几何恒等式（微分形式语言中的 $\mathrm{d}^2 A = 0$）。选取 $(\lambda\mu\nu)=(123)$ 得 $\partial_1(-B_x)+\partial_2(-B_y)+\partial_3(-B_z)=-\nabla\cdot\mathbf{B}=0$；选取 $(\lambda\mu\nu)=(0ij)$ 并用 $\epsilon_{ijk}$ 缩并，即得 $\nabla\times\mathbf{E}+\frac{1}{c}\partial_t\mathbf{B}=\mathbf{0}$。

引入四维全反对称 Levi-Civita 张量 $\epsilon^{\mu\nu\rho\sigma}$（约定 $\epsilon^{0123}=+1$，从而 $\epsilon_{0123}=-1$），定义**对偶场强张量**：

$$\tilde{F}^{\mu\nu} \equiv \frac{1}{2}\epsilon^{\mu\nu\rho\sigma} F_{\rho\sigma}.$$

逐项计算：$\tilde{F}^{0i}=\frac{1}{2}\epsilon^{0ijk}F_{jk}=\frac{1}{2}\epsilon_{ijk}(-\epsilon_{jkl}B_l)=-B_i$，$\tilde{F}^{ij}=\epsilon^{ij0k}F_{0k}=+\epsilon_{ijk}E_k$。对照 $F^{\mu\nu}$ 可见，**取对偶等价于作电磁对偶替换 $\mathbf{E}\to\mathbf{B},\ \mathbf{B}\to -\mathbf{E}$**。借助 $\tilde{F}^{\mu\nu}$，Bianchi 恒等式可等价改写为与含源方程完全平行的散度形式：

$$\boxed{\partial_\mu \tilde{F}^{\mu\nu} = 0.}$$

若自然界存在磁单极四维流 $J_m^\nu=(c\rho_m,\mathbf{J}_m)$，方程对称地推广为 $\partial_\mu\tilde{F}^{\mu\nu}=\frac{4\pi}{c}J_m^\nu$，但此时全局无奇点的单值四维势 $A^\mu$ 不再存在。

## 4. 电磁场的 Lorentz 变换与两个不变量

### 4.1 电磁场的显式 Lorentz 变换

既然 $F^{\mu\nu}$ 是二阶逆变张量，在惯性系 $S\to S'$ 的洛伦兹变换 $x'^\mu=\Lambda^\mu{}_\alpha x^\alpha$ 下必满足

$$F'^{\mu\nu} = \Lambda^\mu{}_\alpha \Lambda^\nu{}_\beta F^{\alpha\beta} \qquad (\text{矩阵写法 } F' = \Lambda F \Lambda^{\mathsf{T}}).$$

取 $S'$ 相对 $S$ 沿 $+x$ 方向以速度 $v$ 匀速运动的标准 boost，记 $\beta=v/c$、$\gamma=(1-\beta^2)^{-1/2}$，其变换矩阵为

$$\Lambda^\mu{}_\nu = \begin{pmatrix}
\gamma & -\gamma\beta & 0 & 0 \\
-\gamma\beta & \gamma & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix}.$$

逐分量展开矩阵乘积：

- $F'^{01} = (\Lambda^0{}_0\Lambda^1{}_1 - \Lambda^0{}_1\Lambda^1{}_0)F^{01} = \gamma^2(1-\beta^2)F^{01} = F^{01} \implies E'_x = E_x$；
- $F'^{23} = \Lambda^2{}_2\Lambda^3{}_3 F^{23} = F^{23} \implies B'_x = B_x$；
- $F'^{02} = \Lambda^0{}_0\Lambda^2{}_2 F^{02} + \Lambda^0{}_1\Lambda^2{}_2 F^{12} = \gamma(-E_y) + (-\gamma\beta)(-B_z) = -\gamma(E_y - \beta B_z) \implies E'_y = \gamma(E_y - \beta B_z)$；
- $F'^{03} = \gamma(-E_z) + (-\gamma\beta)(+B_y) = -\gamma(E_z + \beta B_y) \implies E'_z = \gamma(E_z + \beta B_y)$；
- $F'^{12} = (-\gamma\beta)(-E_y) + \gamma(-B_z) = -\gamma(B_z - \beta E_y) \implies B'_z = \gamma(B_z - \beta E_y)$；
- $F'^{13} = (-\gamma\beta)(-E_z) + \gamma(+B_y) = \gamma(B_y + \beta E_z) \implies B'_y = \gamma(B_y + \beta E_z)$。

将沿相对速度 $\mathbf{v}$ 方向与垂直于 $\mathbf{v}$ 的分量分别记为 $\parallel$ 与 $\perp$，立即得到任意方向 boost 的无坐标矢量形式：

$$\boxed{\begin{aligned}
\mathbf{E}'_\parallel &= \mathbf{E}_\parallel, & \mathbf{E}'_\perp &= \gamma\left(\mathbf{E}_\perp + \frac{\mathbf{v}}{c}\times\mathbf{B}_\perp\right), \\
\mathbf{B}'_\parallel &= \mathbf{B}_\parallel, & \mathbf{B}'_\perp &= \gamma\left(\mathbf{B}_\perp - \frac{\mathbf{v}}{c}\times\mathbf{E}_\perp\right).
\end{aligned}}$$

等价的紧凑写法为 $\mathbf{E}'=\gamma(\mathbf{E}+\boldsymbol{\beta}\times\mathbf{B})-\frac{\gamma^2}{\gamma+1}\boldsymbol{\beta}(\boldsymbol{\beta}\cdot\mathbf{E})$（将 $\mathbf{E}\to\mathbf{B},\mathbf{B}\to-\mathbf{E}$ 即得 $\mathbf{B}'$）。逆变换只需令 $\mathbf{v}\to -\mathbf{v}$。

**物理直觉**：设静止系 $S'$ 中只有纯静电场 $\mathbf{E}'$（$\mathbf{B}'=\mathbf{0}$），则实验室系 $S$（相对 $S'$ 以 $-\mathbf{v}$ 运动）看到的磁场恰为 $\mathbf{B} = \gamma\frac{\mathbf{v}}{c}\times\mathbf{E}' = \frac{\mathbf{v}}{c}\times\mathbf{E}$。这从根本上说明了**磁力是静电场的相对论效应**：运动电荷间的磁相互作用，本质上是库仑力与洛伦兹变换共同作用的产物（自检问题 1 将完整导出匀速运动点电荷的电磁场）。

### 4.2 两个洛伦兹不变量与电磁场的代数分类

将 $F_{\mu\nu}$ 与 $F^{\mu\nu}$、$\tilde{F}^{\mu\nu}$ 全部缩并，可构造出仅有的两个独立洛伦兹不变量：

$$\boxed{I_1 \equiv \frac{1}{2} F_{\mu\nu}F^{\mu\nu} = B^2 - E^2, \qquad I_2 \equiv -\frac{1}{4}\tilde{F}_{\mu\nu}F^{\mu\nu} = \mathbf{E}\cdot\mathbf{B}.}$$

逐项核对系数：

$$F_{\mu\nu}F^{\mu\nu} = 2 F_{0i}F^{0i} + F_{ij}F^{ij} = 2(E_i)(-E_i) + (-\epsilon_{ijk}B_k)(-\epsilon_{ijl}B_l) = 2(B^2 - E^2),$$

$$\tilde{F}_{\mu\nu}F^{\mu\nu} = F_{\mu\nu}\tilde{F}^{\mu\nu} = 2 F_{0i}\tilde{F}^{0i} + F_{ij}\tilde{F}^{ij} = 2(E_i)(-B_i) + (-\epsilon_{ijk}B_k)(\epsilon_{ijl}E_l) = -4\,\mathbf{E}\cdot\mathbf{B}.$$

注意二者在空间反演 $\mathcal{P}$（$\mathbf{r}\to -\mathbf{r}$）下的宇称不同：$\mathbf{E}$ 是极矢量、$\mathbf{B}$ 是轴矢量，故 $F_{\mu\nu}F^{\mu\nu}$ 是**真标量**（$\mathcal{P}$ 偶），而 $\tilde{F}_{\mu\nu}F^{\mu\nu}$ 是**赝标量**（$\mathcal{P}$ 奇）；因此自由 Maxwell 拉氏量密度只能由真标量 $F_{\mu\nu}F^{\mu\nu}$ 构造。

这两个不变量在某时空点直接决定了是否存在简化电磁场的特殊惯性系：

| 不变量条件 | 物理分类与参考系性质 | 典型物理实例 |
| :--- | :--- | :--- |
| $\mathbf{E}\cdot\mathbf{B} \neq 0$ | 任何惯性系中均同时存在 $\mathbf{E}'$ 与 $\mathbf{B}'$ 且不垂直；但总存在惯性系使 $\mathbf{E}'\parallel\mathbf{B}'$（见自检问题 3） | 平行或斜交的电磁场区域 |
| $\mathbf{E}\cdot\mathbf{B} = 0$ 且 $E^2 \gt B^2$ | 存在惯性系使 $\mathbf{B}'=\mathbf{0}$（纯电场系），$E'=\sqrt{E^2-B^2}$ | 匀速运动点电荷的场 |
| $\mathbf{E}\cdot\mathbf{B} = 0$ 且 $B^2 \gt E^2$ | 存在惯性系使 $\mathbf{E}'=\mathbf{0}$（纯磁场系），$B'=\sqrt{B^2-E^2}$ | 稳恒载流直导线的场 |
| $\mathbf{E}\cdot\mathbf{B} = 0$ 且 $E^2 = B^2$ | **零场（辐射场）**：在一切惯性系中恒有 $\mathbf{E}'\perp\mathbf{B}'$ 且 $\lvert\mathbf{E}'\rvert=\lvert\mathbf{B}'\rvert$ | 真空中的平面电磁波 |

## 5. 相对论带电粒子的拉格朗日与哈密顿形式

在[理论力学第 5 章](../../classical-mechanics/docs/05-least-action-principle.md)中，我们以对称性第一性原理从 Galileo 不变性推出了非相对论自由粒子拉氏量 $L=\frac{1}{2}mv^2$。现在将这套框架升级到狭义相对论，并把电磁场耦合进来。

### 5.1 洛伦兹不变作用量与拉格朗日量

带电粒子（静质量 $m$、电荷 $q$）在给定外场 $A_\mu(x)$ 中的作用量 $S$ 必须是洛伦兹标量、对世界线参数化不变，且对场 $A_\mu$ 线性耦合。沿世界线从事件 $a$ 到 $b$，最简洁的标量线积分由两项构成：

$$\boxed{S = S_{\text{free}} + S_{\text{int}} = \int_a^b \left(-mc\,\mathrm{d}s - \frac{q}{c} A_\mu\,\mathrm{d}x^\mu\right).}$$

核对各项的物理含义与符号：

1. **自由项 $-mc\,\mathrm{d}s$**：因 $\mathrm{d}s = \sqrt{\eta_{\mu\nu}\mathrm{d}x^\mu\mathrm{d}x^\nu} = c\sqrt{1-v^2/c^2}\,\mathrm{d}t$，自由粒子沿直线世界线使固有时 $\int\mathrm{d}\tau$ 取**极大值**，故加负号使作用量 $S_{\text{free}}$ 取**极小值**；低速展开 $-mc^2\sqrt{1-v^2/c^2} = -mc^2 + \frac{1}{2}mv^2 + O(v^4/c^2)$，除去常数静能 $-mc^2$ 后精确回归牛顿动能。
2. **耦合项 $-\frac{q}{c}A_\mu\mathrm{d}x^\mu$**：它是在规范变换 $A_\mu \to A_\mu - \partial_\mu\Lambda$ 下保持运动方程不变的唯一最低阶局域耦合——作用量仅附加端点边界项 $+\frac{q}{c}\int_a^b \mathrm{d}\Lambda = \frac{q}{c}(\Lambda(b)-\Lambda(a))$，变分为零。

用坐标时间 $t$ 参数化（$A_\mu\mathrm{d}x^\mu = c\phi\,\mathrm{d}t - \mathbf{A}\cdot\mathbf{v}\,\mathrm{d}t$），将 $S=\int_{t_a}^{t_b} L\,\mathrm{d}t$ 展开即得**相对论带电粒子拉氏量**：

$$\boxed{L(\mathbf{r},\mathbf{v},t) = -mc^2\sqrt{1 - \frac{v^2}{c^2}} - q\phi(\mathbf{r},t) + \frac{q}{c}\mathbf{v}\cdot\mathbf{A}(\mathbf{r},t).}$$

规范变换使 $L \to L + \frac{\mathrm{d}}{\mathrm{d}t}\!\left(\frac{q}{c}\Lambda(\mathbf{r},t)\right)$，这正是理论力学第 5 章“拉氏量相差一个坐标与时间的全导数不改变运动方程”的最重要物理实例。

### 5.2 洛伦兹力方程的三维推导与协变变分

**路线一：三维 Euler–Lagrange 方程**。先求广义动量（正则动量）：

$$\mathbf{P} \equiv \frac{\partial L}{\partial\mathbf{v}} = \frac{m\mathbf{v}}{\sqrt{1 - v^2/c^2}} + \frac{q}{c}\mathbf{A} = \mathbf{p} + \frac{q}{c}\mathbf{A},$$

其中 $\mathbf{p}=\gamma m\mathbf{v}$ 是粒子的相对论机械（动能）动量。再计算广义力 $\frac{\partial L}{\partial x_i} = -q\partial_i\phi + \frac{q}{c}v_j\partial_i A^j$。沿粒子轨迹对 $P_i$ 求全时间导数时，$\mathbf{A}(\mathbf{r}(t),t)$ 既有显含时间的偏导又有随位置移动的对流导数 $\frac{\mathrm{d}A^i}{\mathrm{d}t}=\frac{\partial A^i}{\partial t}+v_j\partial_j A^i$。代入 $\frac{\mathrm{d}P_i}{\mathrm{d}t}=\frac{\partial L}{\partial x_i}$：

$$\frac{\mathrm{d}p_i}{\mathrm{d}t} + \frac{q}{c}\left(\frac{\partial A^i}{\partial t} + v_j\partial_j A^i\right) = -q\partial_i\phi + \frac{q}{c}v_j\partial_i A^j.$$

移项并利用恒等式 $v_j(\partial_i A^j - \partial_j A^i) = \epsilon_{ijk} v_j (\nabla\times\mathbf{A})_k = (\mathbf{v}\times\mathbf{B})_i$，立得**相对论洛伦兹力方程**：

$$\boxed{\frac{\mathrm{d}\mathbf{p}}{\mathrm{d}t} = q\left(\mathbf{E} + \frac{\mathbf{v}}{c}\times\mathbf{B}\right), \qquad \mathbf{p} = \gamma m\mathbf{v}.}$$

**路线二：四维协变变分**。以任意单调参数 $\lambda$ 改写作用量 $S=\int \tilde{L}(x,\dot{x})\,\mathrm{d}\lambda$，其中 $\dot{x}^\mu=\mathrm{d}x^\mu/\mathrm{d}\lambda$，

$$\tilde{L}(x,\dot{x}) = -mc\sqrt{\eta_{\alpha\beta}\dot{x}^\alpha\dot{x}^\beta} - \frac{q}{c} A_\alpha(x)\dot{x}^\alpha.$$

对 $x^\mu(\lambda)$ 写 Euler–Lagrange 方程 $\frac{\mathrm{d}}{\mathrm{d}\lambda}\frac{\partial\tilde{L}}{\partial\dot{x}^\mu} = \frac{\partial\tilde{L}}{\partial x^\mu}$：

$$\frac{\mathrm{d}}{\mathrm{d}\lambda}\left(-mc\frac{\dot{x}_\mu}{\sqrt{\dot{x}^2}} - \frac{q}{c} A_\mu\right) = -\frac{q}{c}(\partial_\mu A_\nu)\dot{x}^\nu.$$

变分完毕后，取参数 $\lambda$ 为固有时 $\tau$（此时 $\dot{x}^\mu = u^\mu$ 且 $\sqrt{\dot{x}^2} = \sqrt{u_\alpha u^\alpha} = c$），用 $\frac{\mathrm{d}A_\mu}{\mathrm{d}\tau} = (\partial_\nu A_\mu)u^\nu$ 整理：

$$-m\frac{\mathrm{d}u_\mu}{\mathrm{d}\tau} - \frac{q}{c}(\partial_\nu A_\mu)u^\nu = -\frac{q}{c}(\partial_\mu A_\nu)u^\nu \implies m\frac{\mathrm{d}u_\mu}{\mathrm{d}\tau} = \frac{q}{c}(\partial_\mu A_\nu - \partial_\nu A_\mu)u^\nu = \frac{q}{c} F_{\mu\nu}u^\nu.$$

升起自由指标 $\mu$（注意 $F^\mu{}_\nu u^\nu = F^{\mu\nu}u_\nu$），得到**协变洛伦兹力方程**：

$$\boxed{m\frac{\mathrm{d}u^\mu}{\mathrm{d}\tau} = \frac{q}{c} F^{\mu\nu} u_\nu.}$$

核对分量（$u^\mu=\gamma(c,\mathbf{v})$，$u_\nu=\gamma(c,-\mathbf{v})$）：

- **$\mu=0$**：$m\frac{\mathrm{d}u^0}{\mathrm{d}\tau} = \frac{\gamma}{c}\frac{\mathrm{d}(\gamma mc^2)}{\mathrm{d}t} = \frac{q}{c}F^{0i}u_i = \frac{q}{c}(-E_i)(-\gamma v_i) \implies \frac{\mathrm{d}\mathcal{E}}{\mathrm{d}t} = q\mathbf{E}\cdot\mathbf{v}$（能量功率定理：磁场不做功）；
- **$\mu=i$**：$m\frac{\mathrm{d}u^i}{\mathrm{d}\tau} = \gamma\frac{\mathrm{d}p_i}{\mathrm{d}t} = \frac{q}{c}(F^{i0}u_0 + F^{ij}u_j) = \gamma q\left(E_i + \frac{1}{c}\epsilon_{ijk}v_j B_k\right)$，重现三维洛伦兹力方程。

同时，以 $u_\mu$ 缩并方程两边得 $\frac{1}{2}m\frac{\mathrm{d}(u_\mu u^\mu)}{\mathrm{d}\tau} = \frac{q}{c}F^{\mu\nu}u_\mu u_\nu \equiv 0$（反对称张量与对称张量缩并为零），说明电磁力自动保持 $u_\mu u^\mu=c^2$，即**静质量 $m$ 恒定**（所谓“纯力”）。

### 5.3 正则动量、哈密顿量与最小耦合的起源

衔接[理论力学第 9 章](../../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md)，对 $L(\mathbf{r},\mathbf{v},t)$ 做 Legendre 变换 $H = \mathbf{P}\cdot\mathbf{v} - L$：

$$H = \left(\gamma m\mathbf{v} + \frac{q}{c}\mathbf{A}\right)\cdot\mathbf{v} - \left(-\frac{mc^2}{\gamma} - q\phi + \frac{q}{c}\mathbf{v}\cdot\mathbf{A}\right) = \gamma mc^2 + q\phi.$$

矢势项 $\frac{q}{c}\mathbf{v}\cdot\mathbf{A}$ 在 $H$ 的数值中精准抵消——磁场不贡献势能。然而在相空间中，哈密顿量必须写成正则变量 $(\mathbf{r},\mathbf{P})$ 的函数。利用 $\mathbf{p}=\mathbf{P}-\frac{q}{c}\mathbf{A}$ 及相对论色散关系 $(\gamma mc^2)^2 = p^2 c^2 + m^2 c^4$，得**相对论带电粒子哈密顿量**：

$$\boxed{H(\mathbf{r},\mathbf{P},t) = \sqrt{c^2\left(\mathbf{P} - \frac{q}{c}\mathbf{A}(\mathbf{r},t)\right)^2 + m^2 c^4} + q\phi(\mathbf{r},t).}$$

两点关键衔接：

1. **非相对论极限**（$\lvert\mathbf{P}-\frac{q}{c}\mathbf{A}\rvert \ll mc$）：展开平方根得 $H \approx mc^2 + \frac{1}{2m}\left(\mathbf{P}-\frac{q}{c}\mathbf{A}\right)^2 + q\phi$。
2. **协变质壳与最小耦合**：定义正则四维动量 $P^\mu \equiv (H/c,\,\mathbf{P}) = p^\mu + \frac{q}{c}A^\mu$，则哈密顿关系可改写为洛伦兹不变的质壳条件

$$\left(P_\mu - \frac{q}{c}A_\mu\right)\left(P^\mu - \frac{q}{c}A^\mu\right) = m^2 c^2.$$

在量子力学与 QFT 中，正则动量升格为微分算符 $P_\mu \to i\hbar\partial_\mu$，上述经典替换 $p_\mu \to P_\mu - \frac{q}{c}A_\mu$ 便直接演化为规范协变导数 $i\hbar D_\mu = i\hbar\partial_\mu - \frac{q}{c}A_\mu$——这就是整个量子电动力学“最小耦合”规则的经典源头。

## 6. 电磁场的拉氏量密度与对称能动张量

粒子拉氏量假定了外场给定；要闭合“源生场、场推源”的完整体系，还需写出电磁场自身的拉氏量密度，并导出场的能量-动量张量。

### 6.1 电磁场拉氏量密度与场方程的变分

自由电磁场的拉氏量密度须是洛伦兹真标量、规范不变、且对 $F_{\mu\nu}$ 至多二次（以保证线性场方程），因此除常数系数外唯一选定为 $-\frac{1}{16\pi}F_{\mu\nu}F^{\mu\nu}$。耦合给定的外源四维流 $J^\mu$，完整电磁场作用量 $S_{\text{EM}} = \frac{1}{c}\int \mathcal{L}\,\mathrm{d}^4x$（$\mathrm{d}^4x = c\,\mathrm{d}t\,\mathrm{d}^3r$）的拉氏量密度为：

$$\boxed{\mathcal{L} = -\frac{1}{16\pi} F_{\mu\nu}F^{\mu\nu} - \frac{1}{c} J_\mu A^\mu = \frac{E^2 - B^2}{8\pi} - \rho\phi + \frac{1}{c}\mathbf{J}\cdot\mathbf{A}.}$$

注意此处清晰呈现了经典力学的“$T - V$”结构：$\mathbf{E}$ 含广义速度 $\partial_t\mathbf{A}$，故 $+\frac{E^2}{8\pi}$ 充当动能密度；$\mathbf{B}=\nabla\times\mathbf{A}$ 仅含空间导数，故 $-\frac{B^2}{8\pi}$ 充当负势能密度；而 $-\rho\phi+\frac{1}{c}\mathbf{J}\cdot\mathbf{A}$ 正是单粒子耦合项 $-q\phi+\frac{q}{c}\mathbf{v}\cdot\mathbf{A}$ 的连续体推广。

以四维势 $A_\nu(x)$ 为广义场坐标，套用场论 Euler–Lagrange 方程 $\partial_\mu\frac{\partial\mathcal{L}}{\partial(\partial_\mu A_\nu)} - \frac{\partial\mathcal{L}}{\partial A_\nu} = 0$。利用 $\delta(F_{\alpha\beta}F^{\alpha\beta}) = 2F^{\alpha\beta}(\delta\partial_\alpha A_\beta - \delta\partial_\beta A_\alpha) = 4F^{\alpha\beta}\delta(\partial_\alpha A_\beta)$，算得：

$$\frac{\partial\mathcal{L}}{\partial(\partial_\mu A_\nu)} = -\frac{4}{16\pi} F^{\mu\nu} = -\frac{1}{4\pi} F^{\mu\nu}, \qquad \frac{\partial\mathcal{L}}{\partial A_\nu} = -\frac{1}{c} J^\nu.$$

代入即得含源 Maxwell 方程 $\partial_\mu F^{\mu\nu} = \frac{4\pi}{c}J^\nu$；而齐次方程 $\partial_{[\lambda}F_{\mu\nu]}=0$ 则因我们以 $A_\nu$ 为基本变分变量而自动满足。

### 6.2 对称能动张量 $T^{\mu\nu}$ 的构造与号差陷阱

对自由电磁场 $\mathcal{L}_0 = -\frac{1}{16\pi}F_{\alpha\beta}F^{\alpha\beta}$ 应用时空平移 Noether 定理，得正则能动张量

$$\Theta^{\mu\nu} = \frac{\partial\mathcal{L}_0}{\partial(\partial_\mu A_\alpha)}\partial^\nu A_\alpha - \eta^{\mu\nu}\mathcal{L}_0 = -\frac{1}{4\pi}F^{\mu\alpha}\partial^\nu A_\alpha + \frac{1}{16\pi}\eta^{\mu\nu}F_{\alpha\beta}F^{\alpha\beta}.$$

$\Theta^{\mu\nu}$ 有两个缺陷：它既**不对称**（$\Theta^{\mu\nu}\neq\Theta^{\nu\mu}$，妨碍构造守恒角动量与作为广义相对论引力源），也**不规范不变**（显含 $\partial^\nu A_\alpha$）。通过 Belinfante 改善，向 $\Theta^{\mu\nu}$ 加上一个反对称张量的全散度 $\Delta\Theta^{\mu\nu}=\frac{1}{4\pi}\partial_\alpha(F^{\mu\alpha}A^\nu)$（其四维散度 $\partial_\mu\Delta\Theta^{\mu\nu}\equiv 0$ 恒为零，不改变守恒律与总四维动量）。无源时 $\partial_\alpha F^{\mu\alpha}=0$，于是 $\Delta\Theta^{\mu\nu}=\frac{1}{4\pi}F^{\mu\alpha}\partial_\alpha A^\nu$，与 $\Theta^{\mu\nu}$ 合并出 $\partial_\alpha A^\nu - \partial^\nu A_\alpha = F_\alpha{}^\nu = -F^\nu{}_\alpha$，即得既对称又规范不变的**电磁场对称能动张量**：

$$\boxed{T^{\mu\nu} = \frac{1}{4\pi}\left(F^{\mu\alpha} F_\alpha{}^\nu + \frac{1}{4}\eta^{\mu\nu} F_{\alpha\beta}F^{\alpha\beta}\right) = \frac{1}{4\pi}\left(-F^{\mu\alpha} F^\nu{}_\alpha + \frac{1}{4}\eta^{\mu\nu} F_{\alpha\beta}F^{\alpha\beta}\right).}$$

**指标顺序与号差警示**：因为 $F_{\alpha\beta}$ 反对称，$F_\alpha{}^\nu = -F^\nu{}_\alpha$，第一项写作 $F^{\mu\alpha}F_\alpha{}^\nu$ 取正号，写作 $F^{\mu\alpha}F^\nu{}_\alpha$ 在 $(+,-,-,-)$ 度规下必须取**负号**（在 $(-,+,+,+)$ 度规下则整体翻号为 $\frac{1}{4\pi}(F^{\mu\alpha}F^\nu{}_\alpha - \frac{1}{4}\eta^{\mu\nu}F_{\alpha\beta}F^{\alpha\beta})$）。检查 $T^{00}\gt 0$ 是快速排错的黄金判据。

对 $T^{\mu\nu}$ 求迹，在四维时空中 $\eta_{\mu\nu}\eta^{\mu\nu}=4$：

$$T^\mu{}_\mu = \eta_{\mu\nu}T^{\mu\nu} = \frac{1}{4\pi}\left(-F^{\mu\alpha}F_{\mu\alpha} + \frac{1}{4}\cdot 4\, F_{\alpha\beta}F^{\alpha\beta}\right) = 0.$$

**能动张量无迹**（$T^\mu{}_\mu = 0$）是 $3+1$ 维经典 Maxwell 理论标度不变性（光子静质量为零）的直接反映，并直接导出各向同性热辐射的状态方程 $P = u/3$（见自检问题 4）。

### 6.3 与第 7 章 $u,\mathbf{S},T_{ij}$ 逐项对账及协变守恒律

将 $F^{0i}=-E_i$、$F^0{}_i=+E_i$、$F^{i0}=+E_i$、$F^i{}_0=+E_i$、$F^{ij}=-\epsilon_{ijk}B_k$、$F^i{}_j=+\epsilon_{ijk}B_k$ 代入 $T^{\mu\nu}$ 逐项核对：

1. **能量密度 $T^{00}$**：
   $$T^{00} = \frac{1}{4\pi}\left[-(-E_i)(+E_i) + \frac{1}{4}(+1)\cdot 2(B^2 - E^2)\right] = \frac{E^2 + B^2}{8\pi} = u.$$

2. **能流与动量密度 $T^{0i} = T^{i0}$**：
   $$T^{0i} = \frac{1}{4\pi}\left[-F^{0j}F^i{}_j\right] = \frac{1}{4\pi}\left[-(-E_j)(\epsilon_{ijk}B_k)\right] = \frac{1}{4\pi}(\mathbf{E}\times\mathbf{B})_i = \frac{S_i}{c} = c\,g_i.$$
   对称性 $T^{0i}=T^{i0}$ 以一句张量恒等式解释了第 7 章中“动量密度 $\mathbf{g}=\mathbf{S}/c^2$ 等于能流除以 $c^2$”的深刻事实（质能等价的场论版本）。

3. **动量流与 Maxwell 应力张量 $T^{ij}$**：
   $$T^{ij} = \frac{1}{4\pi}\left[-F^{i0}F^j{}_0 - F^{ik}F^j{}_k + \frac{1}{4}(-\delta_{ij})\cdot 2(B^2-E^2)\right] = \frac{1}{4\pi}\left[-E_i E_j - B_i B_j + \frac{1}{2}\delta_{ij}(E^2+B^2)\right] = -\sigma_{ij},$$
   其中 $\sigma_{ij} \equiv \frac{1}{4\pi}\left(E_i E_j + B_i B_j - \frac{1}{2}\delta_{ij}(E^2+B^2)\right)$ 正是[第 7 章](07-conservation-laws-fields.md)记作 $T_{ij}$ 的三维 Maxwell 应力张量（此处暂改记为 $\sigma_{ij}$ 以免与四维能动张量空间块 $T^{ij}$ 撞号；注意第 7 章已指出，$-T_{ij}^{\text{Max}} = -\sigma_{ij}$ 才是动量流密度，恰与 $T^{ij}$ 符号完全吻合）。

合写成分块矩阵：

$$T^{\mu\nu} = \begin{pmatrix}
u & S_x/c & S_y/c & S_z/c \\
c g_x & -\sigma_{xx} & -\sigma_{xy} & -\sigma_{xz} \\
c g_y & -\sigma_{yx} & -\sigma_{yy} & -\sigma_{yz} \\
c g_z & -\sigma_{zx} & -\sigma_{zy} & -\sigma_{zz}
\end{pmatrix}.$$

存在带电物质时，对 $T^{\mu\nu}$ 取四维散度，并利用含源 Maxwell 方程 $\partial_\mu F^{\mu\alpha}=\frac{4\pi}{c}J^\alpha$ 与 Bianchi 恒等式（具体代数消去见自检问题 4），得**电磁场能量-动量平衡的协变方程**：

$$\boxed{\partial_\mu T^{\mu\nu} = -\frac{1}{c} F^{\nu\alpha} J_\alpha \equiv -f^\nu,}$$

其中 $f^\nu = \left(\frac{1}{c}\mathbf{E}\cdot\mathbf{J},\ \rho\mathbf{E}+\frac{1}{c}\mathbf{J}\times\mathbf{B}\right)$ 是**洛伦兹四维力密度**。拆回三维：

- $\nu=0$：$\frac{1}{c}\frac{\partial u}{\partial t} + \nabla\cdot\frac{\mathbf{S}}{c} = -\frac{1}{c}\mathbf{E}\cdot\mathbf{J} \implies \frac{\partial u}{\partial t} + \nabla\cdot\mathbf{S} = -\mathbf{E}\cdot\mathbf{J}$（Poynting 定理）；
- $\nu=i$：$\frac{\partial g_i}{\partial t} - \partial_j\sigma_{ji} = -\left(\rho\mathbf{E}+\frac{1}{c}\mathbf{J}\times\mathbf{B}\right)_i \implies f_i + \frac{\partial g_i}{\partial t} = \partial_j\sigma_{ji}$（场与物质的局域动量守恒）。

若将物质的能动张量 $T_{\text{matter}}^{\mu\nu}$（满足 $\partial_\mu T_{\text{matter}}^{\mu\nu}=+f^\nu$）并入，则孤立“物质 + 场”闭合体系满足严格守恒 $\partial_\mu(T_{\text{EM}}^{\mu\nu}+T_{\text{matter}}^{\mu\nu})=0$。

## 7. 单位制接口：从高斯制到 Heaviside–Lorentz 制与 QFT

至此，经典电动力学在高斯制下的协变框架已经全部建成。在粒子物理与量子场论（[QFT 书](../../qft-sm/README.md)）中，为了消去 Maxwell 方程与拉氏量里的 $4\pi$，通常采用**有理化高斯制**（即 **Heaviside–Lorentz 制**），再令自然单位 $\hbar=c=1$。从高斯制（下标 $G$）到 Heaviside–Lorentz 制（下标 $HL$）的精确换算规则只需一组 $\sqrt{4\pi}$ 重标度：

| 物理量 / 方程 | 高斯制（本书主线） | Heaviside–Lorentz 制（保留 $c$） | QFT 自然单位（$HL,\ \hbar=c=1$） |
| :--- | :--- | :--- | :--- |
| 场与势换算 | $\mathbf{E}_G,\ \mathbf{B}_G,\ A_G^\mu,\ F_G^{\mu\nu}$ | $X_{HL} = X_G / \sqrt{4\pi}$ | $A^\mu,\ F^{\mu\nu}$ |
| 荷与流换算 | $q_G,\ \rho_G,\ J_G^\mu$ | $Y_{HL} = \sqrt{4\pi}\,Y_G$ | $q,\ J^\mu = (\rho,\mathbf{J})$ |
| 库仑定律 | $\mathbf{F} = \frac{q_1 q_2}{r^2}\hat{\mathbf{r}}$ | $\mathbf{F} = \frac{q_1 q_2}{4\pi r^2}\hat{\mathbf{r}}$ | $\mathbf{F} = \frac{q_1 q_2}{4\pi r^2}\hat{\mathbf{r}}$ |
| 含源 Maxwell 方程 | $\partial_\mu F^{\mu\nu} = \frac{4\pi}{c}J^\nu$ | $\partial_\mu F^{\mu\nu} = \frac{1}{c}J^\nu$ | $\partial_\mu F^{\mu\nu} = J^\nu$ |
| 电磁场拉氏量密度 | $-\frac{1}{16\pi}F_{\mu\nu}F^{\mu\nu}-\frac{1}{c}J_\mu A^\mu$ | $-\frac{1}{4}F_{\mu\nu}F^{\mu\nu}-\frac{1}{c}J_\mu A^\mu$ | $-\frac{1}{4}F_{\mu\nu}F^{\mu\nu}-J_\mu A^\mu$ |
| 洛伦兹力方程 | $m\frac{\mathrm{d}u^\mu}{\mathrm{d}\tau}=\frac{q}{c}F^{\mu\nu}u_\nu$ | $m\frac{\mathrm{d}u^\mu}{\mathrm{d}\tau}=\frac{q}{c}F^{\mu\nu}u_\nu$ | $\frac{\mathrm{d}p^\mu}{\mathrm{d}\tau}=q F^{\mu\nu}u_\nu$ |
| 精细结构常数 $\alpha$ | $\alpha = \frac{e^2}{\hbar c}$ | $\alpha = \frac{e^2}{4\pi\hbar c}$ | $\alpha = \frac{e^2}{4\pi}$ |

**跨书交接**：本章完成了经典三维电动力学与相对论粒子力学的协变化收官。接下来有两条并行去路：
- **继续在本书深入经典辐射**：第 14–15 章将直接使用 $\Box A^\mu=\frac{4\pi}{c}J^\mu$ 与协变工具推导推迟势、Liénard–Wiechert 势与加速电荷辐射，并直面经典辐射反作用与点电荷自能的理论边界；
- **进入量子场论主线**：关于规范势 $A_\mu$ 在量子力学中的物理实在性（Aharonov–Bohm 效应）、局域规范原理如何反推相互作用、以及自由电磁场的正则量子化与光子概念，请无缝移交至 [QFT 书：电磁学的协变形式](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)。

## 小结

本章把电动力学全部装进了 Minkowski 时空的张量骨架中：

1. **源与势**：$J^\mu=(c\rho,\mathbf{J})$ 满足 $\partial_\mu J^\mu=0$；$A^\mu=(\phi,\mathbf{A})$ 在 Lorenz 规范 $\partial_\mu A^\mu=0$ 下满足协变波动方程 $\Box A^\mu=\frac{4\pi}{c}J^\mu$。
2. **场与方程**：$F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$（$F^{0i}=-E_i,\ F^{ij}=-\epsilon_{ijk}B_k$）将四条 Maxwell 方程压缩为 $\partial_\mu F^{\mu\nu}=\frac{4\pi}{c}J^\nu$ 与 $\partial_{[\lambda}F_{\mu\nu]}=0$（即 $\partial_\mu\tilde{F}^{\mu\nu}=0$）。
3. **变换与分类**：$F'=\Lambda F\Lambda^{\mathsf{T}}$ 揭示 $\mathbf{E},\mathbf{B}$ 随观测者混合；$F_{\mu\nu}F^{\mu\nu}=2(B^2-E^2)$ 与 $\tilde{F}_{\mu\nu}F^{\mu\nu}=-4\mathbf{E}\cdot\mathbf{B}$ 刻画了场的洛伦兹不变结构。
4. **粒子与场的作用量**：粒子作用量 $S=\int(-mc\,\mathrm{d}s-\frac{q}{c}A_\mu\mathrm{d}x^\mu)$ 导出 $m\frac{\mathrm{d}u^\mu}{\mathrm{d}\tau}=\frac{q}{c}F^{\mu\nu}u_\nu$ 与正则哈密顿量 $H=\sqrt{c^2(\mathbf{P}-\frac{q}{c}\mathbf{A})^2+m^2c^4}+q\phi$；场拉氏量 $\mathcal{L}=-\frac{1}{16\pi}F_{\mu\nu}F^{\mu\nu}-\frac{1}{c}J_\mu A^\mu$ 导出含源方程与无迹对称能动张量 $T^{\mu\nu}$，将第 7 章的能量、Poynting 矢量与 Maxwell 应力统一为单一守恒方程 $\partial_\mu T^{\mu\nu}=-f^\nu$。

## 自检问题

**1.** 点电荷 $q$ 沿实验室系 $S$ 的 $+x$ 轴以恒定速度 $v$ 匀速运动，在 $t=0$ 时刻经过原点。利用第 4 节电磁场的洛伦兹变换与坐标的洛伦兹变换，从电荷静止系 $S'$ 的静电场出发，求 $S$ 系在任意时刻 $t$、位置 $\mathbf{r}=(x,y,z)$ 处的电场 $\mathbf{E}$ 与磁场 $\mathbf{B}$，并分析极端相对论极限 $\gamma\gg 1$ 下的场线分布特征。

<details markdown="1"><summary>点击显示答案</summary>

在电荷静止系 $S'$ 中，电荷固定在原点 $\mathbf{r}'=\mathbf{0}$，仅有纯静电场：

$$\mathbf{E}'(\mathbf{r}') = \frac{q\,\mathbf{r}'}{r'^3}, \qquad \mathbf{B}'(\mathbf{r}') = \mathbf{0}.$$

实验室系 $S$ 相对 $S'$ 以速度 $-\mathbf{v} = -v\hat{\mathbf{x}}$ 运动，因此将第 4.1 节变换公式中的 $\mathbf{v}\to -\mathbf{v}$ 即可由 $(\mathbf{E}',\mathbf{B}')$ 反推 $(\mathbf{E},\mathbf{B})$：

$$E_x = E'_x, \qquad E_y = \gamma E'_y, \qquad E_z = \gamma E'_z,$$

$$B_x = 0, \qquad B_y = -\gamma\beta E'_z = -\beta E_z, \qquad B_z = \gamma\beta E'_y = \beta E_y,$$

即磁场立即满足 $\mathbf{B} = \frac{\mathbf{v}}{c}\times\mathbf{E}$。

下面把 $S'$ 坐标 $(x',y',z')$ 用 $S$ 坐标 $(x,y,z,t)$ 表示。由洛伦兹变换：

$$x' = \gamma(x - vt), \qquad y' = y, \qquad z' = z.$$

记实验室系中从电荷瞬时位置 $(vt,0,0)$ 指向场点 $(x,y,z)$ 的位矢为 $\mathbf{R} \equiv (x-vt,\,y,\,z)$，其与速度方向 $\hat{\mathbf{x}}$ 的夹角为 $\theta$（满足 $x-vt = R\cos\theta$，$\sqrt{y^2+z^2}=R\sin\theta$）。则

$$r'^2 = x'^2 + y'^2 + z'^2 = \gamma^2(x-vt)^2 + y^2 + z^2 = \gamma^2 R^2\left(\cos^2\theta + \frac{\sin^2\theta}{\gamma^2}\right) = \gamma^2 R^2(1 - \beta^2\sin^2\theta).$$

代入电场分量：

$$E_x = \frac{q x'}{r'^3} = \frac{q\gamma(x-vt)}{\gamma^3 R^3(1-\beta^2\sin^2\theta)^{3/2}} = \frac{q(x-vt)}{\gamma^2 R^3(1-\beta^2\sin^2\theta)^{3/2}},$$

$$E_y = \gamma\frac{q y'}{r'^3} = \frac{q y}{\gamma^2 R^3(1-\beta^2\sin^2\theta)^{3/2}}, \qquad E_z = \frac{q z}{\gamma^2 R^3(1-\beta^2\sin^2\theta)^{3/2}}.$$

三个分量恰好合成沿**瞬时位矢 $\mathbf{R}$** 的径向场（而非沿推迟位置方向，这是因为匀速运动时电荷位置可精确外推）：

$$\boxed{\mathbf{E}(\mathbf{r},t) = \frac{q(1-\beta^2)\,\mathbf{R}}{R^3(1-\beta^2\sin^2\theta)^{3/2}}, \qquad \mathbf{B}(\mathbf{r},t) = \frac{\mathbf{v}}{c}\times\mathbf{E}(\mathbf{r},t).}$$

**极端相对论极限（$\gamma\gg 1$）**：
- 沿运动轴线（$\theta=0,\pi$）：$\sin\theta=0$，电场衰减为 $E_\parallel = \frac{q}{\gamma^2 R^2}$，纵向场被压制 $1/\gamma^2$；
- 垂直运动平面（$\theta=\pi/2$）：$1-\beta^2\sin^2\theta = 1/\gamma^2$，电场增强为 $E_\perp = \gamma\frac{q}{R^2}$，同时 $B_\perp \approx E_\perp$ 且 $\mathbf{E}\perp\mathbf{B}\perp\mathbf{v}$。

因此，高速带电粒子的电场线被洛伦兹压缩成垂直于运动方向、张角约为 $\Delta\theta \sim 1/\gamma$ 的极薄“薄饼”，在实验室看来几乎等同于一束沿 $\mathbf{v}$ 传播的横向平面电磁波脉冲（这正是 Fermi–Weizsäcker–Williams 等效光子近似的物理基础）。

</details>

**2.** 从第 5.3 节给出的相对论带电粒子哈密顿量 $H(\mathbf{r},\mathbf{P},t)=\sqrt{c^2\left(\mathbf{P}-\frac{q}{c}\mathbf{A}\right)^2+m^2c^4}+q\phi$ 出发，直接利用 Hamilton 正则方程 $\dot{x}_i=\frac{\partial H}{\partial P_i}$ 与 $\dot{P}_i=-\frac{\partial H}{\partial x_i}$，严格推导相对论洛伦兹力方程 $\frac{\mathrm{d}\mathbf{p}}{\mathrm{d}t}=q\left(\mathbf{E}+\frac{\mathbf{v}}{c}\times\mathbf{B}\right)$。

<details markdown="1"><summary>点击显示答案</summary>

记机械动量 $\mathbf{p}\equiv \mathbf{P}-\frac{q}{c}\mathbf{A}(\mathbf{r},t)$，粒子动能加静能 $\mathcal{E}\equiv\sqrt{c^2 p^2+m^2c^4}$，则 $H = \mathcal{E} + q\phi(\mathbf{r},t)$。注意求偏导时 $\mathbf{r}$ 与 $\mathbf{P}$ 是彼此独立的正则变量。

**第一步：第一组 Hamilton 方程（速度与机械动量的关系）**

$$v_i \equiv \dot{x}_i = \frac{\partial H}{\partial P_i} = \frac{c^2\left(P_i - \frac{q}{c}A^i\right)}{\sqrt{c^2\left(\mathbf{P}-\frac{q}{c}\mathbf{A}\right)^2 + m^2c^4}} = \frac{c^2 p_i}{\mathcal{E}}.$$

两边取平方得 $v^2 = c^4 p^2 / (c^2 p^2 + m^2c^4)$，解出 $1 - \frac{v^2}{c^2} = \frac{m^2c^4}{\mathcal{E}^2}$，即 $\mathcal{E}=\gamma mc^2$，从而回推 $\mathbf{p} = \frac{\mathcal{E}}{c^2}\mathbf{v} = \gamma m\mathbf{v}$。

**第二步：第二组 Hamilton 方程（正则动量的时间演化）**

由于 $\mathbf{A}(\mathbf{r},t)$ 与 $\phi(\mathbf{r},t)$ 均依赖坐标 $\mathbf{r}$：

$$\dot{P}_i = -\frac{\partial H}{\partial x_i} = -\frac{c^2 p_j}{\mathcal{E}}\left(-\frac{q}{c}\frac{\partial A^j}{\partial x_i}\right) - q\frac{\partial\phi}{\partial x_i} = \frac{q}{c} v_j \partial_i A^j - q\partial_i\phi,$$

其中第二步代入了 $\frac{c^2 p_j}{\mathcal{E}} = v_j$。

**第三步：换回机械动量 $\mathbf{p}$**

因为 $\mathbf{p}(t) = \mathbf{P}(t) - \frac{q}{c}\mathbf{A}(\mathbf{r}(t),t)$，对时间求全导数：

$$\frac{\mathrm{d}p_i}{\mathrm{d}t} = \dot{P}_i - \frac{q}{c}\left(\frac{\partial A^i}{\partial t} + v_j\partial_j A^i\right) = q\left(-\partial_i\phi - \frac{1}{c}\frac{\partial A^i}{\partial t}\right) + \frac{q}{c}v_j(\partial_i A^j - \partial_j A^i).$$

识别出 $-\partial_i\phi - \frac{1}{c}\partial_t A^i = E_i$ 以及 $v_j(\partial_i A^j - \partial_j A^i) = \epsilon_{ijk} v_j B_k = (\mathbf{v}\times\mathbf{B})_i$，即得

$$\boxed{\frac{\mathrm{d}\mathbf{p}}{\mathrm{d}t} = q\left(\mathbf{E} + \frac{\mathbf{v}}{c}\times\mathbf{B}\right).}$$

整个推导清楚地展示了为什么磁场力会出现：尽管 $\mathbf{A}$ 不贡献势能，它通过正则动量组合 $\mathbf{P}-\frac{q}{c}\mathbf{A}$ 进入了“动能”平方根项，从而在 $-\partial H/\partial x_i$ 中贡献速度依赖的广义力。

</details>

**3.** 设某惯性系 $S$ 中某点的电场 $\mathbf{E}$ 与磁场 $\mathbf{B}$ 不满足零场条件（即两个不变量 $B^2-E^2$ 与 $\mathbf{E}\cdot\mathbf{B}$ 不同时为零）。证明：总可以找到一个沿 $\mathbf{E}\times\mathbf{B}$ 方向运动的惯性系 $S'$，使得在 $S'$ 中 $\mathbf{E}'$ 与 $\mathbf{B}'$ 平行（含其中之一为零的特例），并求出该 boost 速度 $\boldsymbol{\beta}=\mathbf{v}/c$ 满足的方程及验证 $\lvert\boldsymbol{\beta}\rvert\lt 1$。

<details markdown="1"><summary>点击显示答案</summary>

若原系已有 $\mathbf{E}\times\mathbf{B}=\mathbf{0}$，则 $\mathbf{E}\parallel\mathbf{B}$，取 $\boldsymbol{\beta}=\mathbf{0}$ 即满足要求。下面设 $\mathbf{E}\times\mathbf{B}\neq\mathbf{0}$。

选定 boost 速度 $\boldsymbol{\beta}=\mathbf{v}/c$ 沿 $\mathbf{E}\times\mathbf{B}$ 方向，则 $\boldsymbol{\beta}\cdot\mathbf{E}=\boldsymbol{\beta}\cdot\mathbf{B}=0$，即 $\mathbf{E}$ 和 $\mathbf{B}$ 全为垂直分量。由第 4.1 节变换公式：

$$\mathbf{E}' = \gamma(\mathbf{E} + \boldsymbol{\beta}\times\mathbf{B}), \qquad \mathbf{B}' = \gamma(\mathbf{B} - \boldsymbol{\beta}\times\mathbf{E}).$$

$\mathbf{E}'$ 与 $\mathbf{B}'$ 平行（或其中之一为零）的充要条件是 $\mathbf{E}'\times\mathbf{B}'=\mathbf{0}$。直接展开叉积：

$$\frac{1}{\gamma^2}\mathbf{E}'\times\mathbf{B}' = \mathbf{E}\times\mathbf{B} - \mathbf{E}\times(\boldsymbol{\beta}\times\mathbf{E}) + (\boldsymbol{\beta}\times\mathbf{B})\times\mathbf{B} - (\boldsymbol{\beta}\times\mathbf{B})\times(\boldsymbol{\beta}\times\mathbf{E}).$$

利用矢量三重积 $\mathbf{a}\times(\mathbf{b}\times\mathbf{c})=\mathbf{b}(\mathbf{a}\cdot\mathbf{c})-\mathbf{c}(\mathbf{a}\cdot\mathbf{b})$ 及 $\boldsymbol{\beta}\cdot\mathbf{E}=\boldsymbol{\beta}\cdot\mathbf{B}=0$ 逐项化简：
- $-\mathbf{E}\times(\boldsymbol{\beta}\times\mathbf{E}) = -\boldsymbol{\beta}E^2$；
- $(\boldsymbol{\beta}\times\mathbf{B})\times\mathbf{B} = -\mathbf{B}\times(\boldsymbol{\beta}\times\mathbf{B}) = -\boldsymbol{\beta}B^2$；
- 记 $\mathbf{u}=\boldsymbol{\beta}\times\mathbf{B}$，因 $\mathbf{u}\cdot\boldsymbol{\beta}=0$ 且 $\mathbf{u}\cdot\mathbf{E}=(\boldsymbol{\beta}\times\mathbf{B})\cdot\mathbf{E}=-\boldsymbol{\beta}\cdot(\mathbf{E}\times\mathbf{B})=-\beta\lvert\mathbf{E}\times\mathbf{B}\rvert$，故
  $$-(\boldsymbol{\beta}\times\mathbf{B})\times(\boldsymbol{\beta}\times\mathbf{E}) = -\boldsymbol{\beta}(\mathbf{u}\cdot\mathbf{E}) + \mathbf{E}(\mathbf{u}\cdot\boldsymbol{\beta}) = +\beta\lvert\mathbf{E}\times\mathbf{B}\rvert\,\boldsymbol{\beta} = +\beta^2(\mathbf{E}\times\mathbf{B}).$$

合并四项得：

$$\frac{1}{\gamma^2}\mathbf{E}'\times\mathbf{B}' = (1+\beta^2)(\mathbf{E}\times\mathbf{B}) - (E^2+B^2)\boldsymbol{\beta} = \mathbf{0},$$

由此解出 $\boldsymbol{\beta}$ 满足的方程：

$$\boxed{\frac{\boldsymbol{\beta}}{1+\beta^2} = \frac{\mathbf{E}\times\mathbf{B}}{E^2+B^2}.}$$

**验证亚光速条件 $\beta\lt 1$**：记右边模长为 $R \equiv \frac{\lvert\mathbf{E}\times\mathbf{B}\rvert}{E^2+B^2}$。借助 Lagrange 恒等式 $\lvert\mathbf{E}\times\mathbf{B}\rvert^2 = E^2B^2 - (\mathbf{E}\cdot\mathbf{B})^2$，计算判别式：

$$(E^2+B^2)^2 - 4\lvert\mathbf{E}\times\mathbf{B}\rvert^2 = (E^2+B^2)^2 - 4E^2B^2 + 4(\mathbf{E}\cdot\mathbf{B})^2 = (E^2-B^2)^2 + 4(\mathbf{E}\cdot\mathbf{B})^2.$$

按题意 $B^2-E^2$ 与 $\mathbf{E}\cdot\mathbf{B}$ 不同时为零，故上式严格大于 $0$，即 $0 \lt R \lt \frac{1}{2}$。二次方程 $R\beta^2 - \beta + R = 0$ 在区间 $(0,1)$ 内存在唯一实根：

$$\beta = \frac{1 - \sqrt{1 - 4R^2}}{2R} \lt 1$$

（另一根为其倒数，大于 $1$ 舍去）。特例检验：当 $\mathbf{E}\cdot\mathbf{B}=0$ 且 $E\gt B$ 时，$R=\frac{EB}{E^2+B^2}=\frac{B/E}{1+(B/E)^2}$，直接给出 $\beta=B/E\lt 1$，此时 $\mathbf{B}'=\mathbf{0}$（纯电场系）；当 $B\gt E$ 时，$\beta=E/B\lt 1$，此时 $\mathbf{E}'=\mathbf{0}$（纯磁场系）。反之，对零场（平面电磁波），$R=1/2$ 迫使 $\beta=1$，没有任何亚光速惯性系能把波场化为平行场。

</details>

**4.** 由第 6.2 节的电磁场对称能动张量 $T^{\mu\nu}=\frac{1}{4\pi}\left(F^{\mu\alpha}F_\alpha{}^\nu+\frac{1}{4}\eta^{\mu\nu}F_{\alpha\beta}F^{\alpha\beta}\right)$ 出发：(a) 严格推导四维散度公式 $\partial_\mu T^{\mu\nu}=-\frac{1}{c}F^{\nu\alpha}J_\alpha$，说明哪一步用到了含源方程、哪一步用到了 Bianchi 恒等式；(b) 对充满各向同性热辐射场（黑体辐射）的空腔取系综平均，利用 $T^\mu{}_\mu=0$ 导出光子气的状态方程 $P=\frac{1}{3}u$。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 四维散度的严格推导**

对 $T^{\mu\nu}$ 求 $\partial_\mu$：

$$\partial_\mu T^{\mu\nu} = \frac{1}{4\pi}\left[(\partial_\mu F^{\mu\alpha})F_\alpha{}^\nu + F^{\mu\alpha}\partial_\mu F_\alpha{}^\nu + \frac{1}{4}\eta^{\mu\nu}\partial_\mu(F_{\alpha\beta}F^{\alpha\beta})\right].$$

逐项处理：
1. 第一项直接代入**含源 Maxwell 方程** $\partial_\mu F^{\mu\alpha}=\frac{4\pi}{c}J^\alpha$：
   $$\frac{1}{4\pi}(\partial_\mu F^{\mu\alpha})F_\alpha{}^\nu = \frac{1}{c} J^\alpha F_\alpha{}^\nu = -\frac{1}{c} F^{\nu\alpha} J_\alpha.$$
2. 第三项利用 $\eta^{\mu\nu}\partial_\mu = \partial^\nu$ 与 $\partial^\nu(F_{\alpha\beta}F^{\alpha\beta}) = 2F^{\alpha\beta}\partial^\nu F_{\alpha\beta} = 2F^{\mu\alpha}\partial^\nu F_{\mu\alpha}$（哑指标重命名）：
   $$\frac{1}{4}\eta^{\mu\nu}\partial_\mu(F_{\alpha\beta}F^{\alpha\beta}) = \frac{1}{2} F^{\mu\alpha}\partial^\nu F_{\mu\alpha}.$$
3. 第二项因 $F^{\mu\alpha}$ 反对称，可显式反对称化：
   $$F^{\mu\alpha}\partial_\mu F_\alpha{}^\nu = \frac{1}{2} F^{\mu\alpha}(\partial_\mu F_\alpha{}^\nu - \partial_\alpha F_\mu{}^\nu) = \frac{1}{2} F^{\mu\alpha}\eta^{\nu\lambda}(\partial_\mu F_{\alpha\lambda} + \partial_\alpha F_{\lambda\mu}).$$

将第二、三项合并：

$$\frac{1}{2} F^{\mu\alpha}\eta^{\nu\lambda}\left(\partial_\mu F_{\alpha\lambda} + \partial_\alpha F_{\lambda\mu} + \partial_\lambda F_{\mu\alpha}\right) = 0,$$

括号内恰好是 **Bianchi 恒等式** $\partial_{[\lambda}F_{\mu\alpha]}=0$！因此精确剩下：

$$\boxed{\partial_\mu T^{\mu\nu} = -\frac{1}{c} F^{\nu\alpha} J_\alpha = -f^\nu.}$$

**(b) 光子气状态方程 $P = \frac{1}{3}u$**

对处于静止系热平衡的各向同性电磁辐射场，系综平均后的能流为零（$\langle T^{0i}\rangle = \langle S_i\rangle / c = 0$），且空间应力部分必按旋转不变性正比于 $\delta^{ij}$：

$$\langle T^{ij}\rangle = P\,\delta^{ij}, \qquad \langle T^{00}\rangle = u,$$

其中 $P$ 为各向同性辐射压强（回忆 $T^{ij}=-\sigma_{ij}$，静流体应力张量 $\sigma_{ij}=-P\delta_{ij}$，故 $T^{ij}=+P\delta^{ij}$）。计算张量的迹 $\langle T^\mu{}_\mu\rangle = \eta_{\mu\nu}\langle T^{\mu\nu}\rangle$：

$$\langle T^\mu{}_\mu\rangle = \eta_{00}\langle T^{00}\rangle + \eta_{ij}\langle T^{ij}\rangle = (+1)u + (-\delta_{ij})(P\delta^{ij}) = u - 3P.$$

因为电磁场能动张量逐点严格满足无迹条件 $T^\mu{}_\mu = 0$，系综平均后仍有 $u - 3P = 0$，立即得到辐射状态方程：

$$\boxed{P = \frac{1}{3}u.}$$

无需计算任何立体角积分，仅凭洛伦兹协变性与无迹性一步即得（在[热统书](../../thermal-physics/README.md)的光子气体一章中，这将直接导向 Stefan–Boltzmann 定律 $u \propto T^4$）。

</details>

**5.** 考察规范变换与拓扑项对经典作用量的影响：(a) 在规范变换 $A_\mu \to A'_\mu = A_\mu - \partial_\mu\Lambda$ 下，证明带电粒子的正则动量 $\mathbf{P}$ 改变、机械动量 $\mathbf{p}$ 不变，且拉氏量仅多出一项全时间导数；(b) 若向电磁场拉氏量密度添加赝标量项 $\Delta\mathcal{L} = \kappa\,\tilde{F}_{\mu\nu}F^{\mu\nu}$（$\kappa$ 为常数），证明 $\tilde{F}_{\mu\nu}F^{\mu\nu} = \partial_\mu\!\left(2\epsilon^{\mu\nu\rho\sigma}A_\nu\partial_\rho A_\sigma\right)$，从而解释为何该项不改变经典 Maxwell 方程。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 规范变换下的粒子拉氏量与动量**

在 $A_\mu\to A'_\mu=A_\mu-\partial_\mu\Lambda$（即 $\phi'=\phi-\frac{1}{c}\partial_t\Lambda$、$\mathbf{A}'=\mathbf{A}+\nabla\Lambda$）下，新拉氏量为：

$$L' = -mc^2\sqrt{1-\frac{v^2}{c^2}} - q\left(\phi - \frac{1}{c}\frac{\partial\Lambda}{\partial t}\right) + \frac{q}{c}\mathbf{v}\cdot(\mathbf{A} + \nabla\Lambda) = L + \frac{q}{c}\left(\frac{\partial\Lambda}{\partial t} + \mathbf{v}\cdot\nabla\Lambda\right) = L + \frac{\mathrm{d}}{\mathrm{d}t}\!\left(\frac{q}{c}\Lambda(\mathbf{r},t)\right).$$

作用量变化 $\Delta S = \frac{q}{c}[\Lambda(\mathbf{r}_b,t_b)-\Lambda(\mathbf{r}_a,t_a)]$ 仅依赖固定端点，变分 $\delta(\Delta S)=0$，故运动方程严格不变。新正则动量为

$$\mathbf{P}' = \frac{\partial L'}{\partial\mathbf{v}} = \mathbf{P} + \frac{q}{c}\nabla\Lambda \neq \mathbf{P},$$

即正则动量**不是**规范不变量；但机械动量

$$\mathbf{p}' = \mathbf{P}' - \frac{q}{c}\mathbf{A}' = \left(\mathbf{P} + \frac{q}{c}\nabla\Lambda\right) - \frac{q}{c}(\mathbf{A} + \nabla\Lambda) = \mathbf{P} - \frac{q}{c}\mathbf{A} = \mathbf{p}$$

严格规范不变，符合其作为可观测物理量 $\gamma m\mathbf{v}$ 的身份。

**(b) 拓扑项 $\tilde{F}_{\mu\nu}F^{\mu\nu}$ 作为全四维散度**

直接计算四维散度 $\partial_\mu(\epsilon^{\mu\nu\rho\sigma} A_\nu F_{\rho\sigma})$：

$$\partial_\mu\left(\epsilon^{\mu\nu\rho\sigma} A_\nu F_{\rho\sigma}\right) = \epsilon^{\mu\nu\rho\sigma}(\partial_\mu A_\nu) F_{\rho\sigma} + \epsilon^{\mu\nu\rho\sigma} A_\nu (\partial_\mu F_{\rho\sigma}).$$

先看第二项：将反对称张量前两个指标互换得 $\epsilon^{\mu\nu\rho\sigma}\partial_\mu F_{\rho\sigma} = -\epsilon^{\nu\mu\rho\sigma}\partial_\mu F_{\rho\sigma} = -2\partial_\mu\tilde{F}^{\mu\nu} = 0$（Bianchi 恒等式）。

再看第一项：利用 $\epsilon^{\mu\nu\rho\sigma}$ 对 $(\mu,\nu)$ 的反对称性，将 $\partial_\mu A_\nu$ 替换为 $\frac{1}{2}(\partial_\mu A_\nu - \partial_\nu A_\mu) = \frac{1}{2}F_{\mu\nu}$：

$$\epsilon^{\mu\nu\rho\sigma}(\partial_\mu A_\nu) F_{\rho\sigma} = \frac{1}{2}\epsilon^{\mu\nu\rho\sigma} F_{\mu\nu} F_{\rho\sigma} = F_{\mu\nu}\left(\frac{1}{2}\epsilon^{\mu\nu\rho\sigma}F_{\rho\sigma}\right) = F_{\mu\nu}\tilde{F}^{\mu\nu} = \tilde{F}_{\mu\nu}F^{\mu\nu}.$$

最后利用 $F_{\rho\sigma}=\partial_\rho A_\sigma-\partial_\sigma A_\rho$ 及 $\epsilon^{\mu\nu\rho\sigma}$ 对 $(\rho,\sigma)$ 的反对称性，有 $\epsilon^{\mu\nu\rho\sigma}A_\nu F_{\rho\sigma} = 2\epsilon^{\mu\nu\rho\sigma}A_\nu\partial_\rho A_\sigma$，于是证得：

$$\boxed{\tilde{F}_{\mu\nu}F^{\mu\nu} = \partial_\mu\left(2\epsilon^{\mu\nu\rho\sigma} A_\nu \partial_\rho A_\sigma\right).}$$

当 $\kappa$ 为常数时，附加作用量 $\Delta S = \frac{\kappa}{c}\int \partial_\mu K^\mu\,\mathrm{d}^4x$（$K^\mu \equiv 2\epsilon^{\mu\nu\rho\sigma}A_\nu\partial_\rho A_\sigma$ 为 Chern–Simons 流）由四维 Gauss 定理化为无穷远边界上的三维超曲面积分。由于变分 $\delta A_\mu$ 在边界为零，其对体内的 Euler–Lagrange 方程贡献恒为零，因此经典 Maxwell 方程完全不变。（注：若将 $\kappa$ 提升为时空依赖的场 $\theta(x)$——如轴子电动力学或拓扑绝缘体表面——分部积分后出现非零的 $\partial_\mu\theta$，则会真正修正 Maxwell 方程，产生拓扑磁电效应。）

</details>

## 参考

- Landau & Lifshitz《场论》（理论物理教程卷 2）第 3–4 章（§15–§35）——从带电粒子与电磁场作用量出发一气贯通 $F_{\mu\nu}$、场变换、不变量与对称能动张量，与本章高斯制及 $(+,-,-,-)$ 号差完全一致。
- Jackson《Classical Electrodynamics》（第 3 版）第 11.9–11.10 节、第 12.1–12.10 节——协变电动力学、拉格朗日/哈密顿形式与 Belinfante 能动张量的严谨参考（第 11–12 章同样使用高斯制与 $(+,-,-,-)$ 号差）。
- Griffiths《Introduction to Electrodynamics》（第 4 版）第 12.3 节——以最平易的方式推导电磁场变换、场强张量与相对论电动力学（注意其采用 SI 制）。
- 仓库上游：[第 6 章 电磁感应与位移电流](06-induction-displacement-current.md)、[第 7 章 场的守恒律](07-conservation-laws-fields.md)、[第 11 章 狭义相对论运动学](11-special-relativity-kinematics.md)、[理论力学：最小作用量原理](../../classical-mechanics/docs/05-least-action-principle.md)、[理论力学：哈密顿方程与 Poisson 括号](../../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md)。
- 仓库下游：[第 14 章 推迟势与 Liénard–Wiechert 势](14-retarded-potentials-lienard-wiechert.md)、[第 16 章 单位制对照附录](16-units-conversion-appendix.md)、[QFT 书：电磁学的协变形式](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)。
