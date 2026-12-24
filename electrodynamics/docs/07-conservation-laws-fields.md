# 场的守恒律：能量、动量与角动量

> 路线图位置：第 2 部分（Maxwell 方程组）· 第 7 章
> 前置知识：[第 6 章](06-induction-displacement-current.md)（完整 Maxwell 方程组与洛伦兹力）、[理论力学第 1 章](../../classical-mechanics/docs/01-newtonian-mechanics-review.md)与[第 6 章](../../classical-mechanics/docs/06-noether-theorem.md)（质点系守恒律与 Noether 定理）。
> 学习目标：理解电磁场作为携带能量、动量与角动量的独立物理实体；从 Maxwell 方程组与洛伦兹力密度严格导出 Poynting 定理、Maxwell 应力张量与场的动量/角动量守恒律；用场动量澄清两运动电荷间牛顿第三定律的表面失效；定量算清 Feynman 圆盘佯谬并揭示势角动量与场角动量的等价性；看清三维守恒量合并为四维能动张量 $T^{\mu\nu}$ 的结构前奏。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。

## 1. 一句话总结

**电磁场绝不是计算电荷间作用力的数学记账工具，而是像物质粒子一样携带局域能量密度 $u$、能流 $\mathbf{S}$、动量密度 $\mathbf{g}=\mathbf{S}/c^2$ 与角动量密度 $\boldsymbol{\ell}=\mathbf{r}\times\mathbf{g}$ 的真实物理实体：电荷之间的一切推拉与做功，本质上都是“粒子 $\leftrightarrow$ 场”之间的局域能动量交换；只有把场本身的守恒量算进去，能量、动量与角动量守恒才在每一时刻、每一空间点上严格成立。**

## 2. 从辅助工具到物理实体：为什么场必须带守恒量

在静电学与静磁学里，你大可以把 $\mathbf{E}$ 和 $\mathbf{B}$ 仅仅看成简化库仑定律与 Biot–Savart 定律的辅助记号：电荷 1 对电荷 2 施加瞬时超距力，作用力与反作用力大小相等、方向相反，质点系自身的能量、动量与角动量似乎已经自给自足。

但[第 6 章](06-induction-displacement-current.md)将 Maxwell 方程组闭合后，这个图景彻底崩塌。位移电流项使电磁扰动以有限速度 $c$ 在空间传播：若电荷 1 突然加速，电荷 2 要过时间 $\Delta t = r/c$ 才能感受到变化。在这段传播时间内，电荷 1 已经失去能量与动量，电荷 2 却尚未收到——如果守恒律在**每一时刻**都成立，这些“在路上”的能量、动量与角动量只能储存在它们之间的电磁场里。

本章的全部推导只用两组已经建立的基本方程（真空微观形式，高斯制）：

$$\nabla\cdot\mathbf{E} = 4\pi\rho, \qquad \nabla\cdot\mathbf{B} = 0,$$

$$\nabla\times\mathbf{E} = -\frac{1}{c}\frac{\partial\mathbf{B}}{\partial t}, \qquad \nabla\times\mathbf{B} = \frac{4\pi}{c}\mathbf{J} + \frac{1}{c}\frac{\partial\mathbf{E}}{\partial t},$$

以及作用在连续电荷电流分布 $(\rho,\mathbf{J})$ 上的**洛伦兹力密度**：

$$\mathbf{f} = \rho\mathbf{E} + \frac{1}{c}\mathbf{J}\times\mathbf{B}.$$

下面我们把源 $(\rho,\mathbf{J})$ 用 Maxwell 方程组消去，直接让方程自己吐出场的能量、动量与角动量表达式。

## 3. 能量守恒与 Poynting 定理

### 3.1 严格推导

对带电粒子系统，磁场力 $\frac{q}{c}\mathbf{v}\times\mathbf{B}$ 始终垂直于速度 $\mathbf{v}$，**不做功**；电磁场对电荷做功的局域功率密度（单位体积内场交给物质机械能的速率）完全来自电场：

$$\frac{\mathrm{d}w_{\text{mech}}}{\mathrm{d}t} = \mathbf{J}\cdot\mathbf{E}.$$

用 Ampère–Maxwell 方程解出电流密度 $\mathbf{J}$：

$$\mathbf{J} = \frac{c}{4\pi}\nabla\times\mathbf{B} - \frac{1}{4\pi}\frac{\partial\mathbf{E}}{\partial t}.$$

两边点乘 $\mathbf{E}$：

$$\mathbf{J}\cdot\mathbf{E} = \frac{c}{4\pi}\mathbf{E}\cdot(\nabla\times\mathbf{B}) - \frac{1}{4\pi}\mathbf{E}\cdot\frac{\partial\mathbf{E}}{\partial t}.$$

利用矢量恒等式 $\nabla\cdot(\mathbf{E}\times\mathbf{B}) = \mathbf{B}\cdot(\nabla\times\mathbf{E}) - \mathbf{E}\cdot(\nabla\times\mathbf{B})$，把第一项改写为

$$\mathbf{E}\cdot(\nabla\times\mathbf{B}) = \mathbf{B}\cdot(\nabla\times\mathbf{E}) - \nabla\cdot(\mathbf{E}\times\mathbf{B}).$$

代入 Faraday 电磁感应定律 $\nabla\times\mathbf{E} = -\frac{1}{c}\frac{\partial\mathbf{B}}{\partial t}$，得到

$$\mathbf{J}\cdot\mathbf{E} = -\frac{1}{4\pi}\left(\mathbf{E}\cdot\frac{\partial\mathbf{E}}{\partial t} + \mathbf{B}\cdot\frac{\partial\mathbf{B}}{\partial t}\right) - \nabla\cdot\left(\frac{c}{4\pi}\mathbf{E}\times\mathbf{B}\right).$$

注意到 $\mathbf{E}\cdot\partial_t\mathbf{E} = \frac{1}{2}\partial_t(E^2)$、$\mathbf{B}\cdot\partial_t\mathbf{B} = \frac{1}{2}\partial_t(B^2)$，移项即得 **Poynting 定理**的微分形式：

$$\boxed{\frac{\partial u}{\partial t} + \nabla\cdot\mathbf{S} = -\mathbf{J}\cdot\mathbf{E},}$$

其中**电磁场能量密度** $u$ 与 **Poynting 矢量**（电磁能流密度）$\mathbf{S}$ 分别为

$$\boxed{u = \frac{1}{8\pi}\left(E^2 + B^2\right), \qquad \mathbf{S} = \frac{c}{4\pi}\mathbf{E}\times\mathbf{B}.}$$

对任意固定体积 $V$ 积分并应用 Gauss 散度定理，得到积分形式：

$$\frac{\mathrm{d}}{\mathrm{d}t}\left(U_{\text{mech}} + \int_V u\,\mathrm{d}^3r\right) = -\oint_{\partial V} \mathbf{S}\cdot\mathrm{d}\mathbf{a}.$$

物理读法极其直观：体积 $V$ 内总能量（机械能 + 场能）的增加率，严格等于通过边界 $\partial V$ 流入的电磁能流 $-\oint_{\partial V}\mathbf{S}\cdot\mathrm{d}\mathbf{a}$；若没有能量穿过边界（例如孤立系统取 $V=\mathbb{R}^3$ 且辐射尚未到达无穷远），总能量严格守恒。与电荷连续性方程 $\partial_t\rho + \nabla\cdot\mathbf{J} = 0$ 对比，Poynting 定理就是带有“汇/源项” $-\mathbf{J}\cdot\mathbf{E}$ 的**局域能量连续性方程**。

### 3.2 直觉颠覆：电阻导线中的能量从哪来

考虑一段半径为 $a$、长为 $L$、电阻为 $R$ 的均匀圆柱形直流导线，沿 $+\hat{\mathbf{z}}$ 方向通以稳恒电流 $I$，两端电压 $V = IR$。直觉往往以为电能像水流一样沿着导线内部流进电阻并变成焦耳热，但 Poynting 矢量给出了完全不同的图景：

- 导线表面切向电场连续，指向 $+\hat{\mathbf{z}}$，大小 $E = V/L$；
- 由 Ampère 定律，导线外表面 $r = a$ 处的磁场为 $\mathbf{B} = \frac{2I}{ca}\hat{\boldsymbol{\phi}}$；
- 于是表面处的 Poynting 矢量指向**径向内部**：

$$\mathbf{S}(r=a) = \frac{c}{4\pi}\left(\frac{V}{L}\hat{\mathbf{z}}\right)\times\left(\frac{2I}{ca}\hat{\boldsymbol{\phi}}\right) = -\frac{VI}{2\pi a L}\,\hat{\mathbf{r}}.$$

把 $-\mathbf{S}$ 对导线侧面面积 $2\pi a L$ 积分，单位时间从**外部空间场**径向涌入导线侧面的总功率恰好是

$$P_{\text{in}} = (2\pi a L)\cdot\frac{VI}{2\pi a L} = VI = I^2 R.$$

电池建立起遍布空间的电磁场，能量经由导线周围的空白空间传播，再从侧面垂直灌入电阻转化为热能——导线只是引导场线的“轨道”和消耗能量的“槽”。

> **注（能流的非唯一性）**：对任意矢量场 $\mathbf{C}$，把 $\mathbf{S}$ 替换为 $\mathbf{S}' = \mathbf{S} + \nabla\times\mathbf{C}$ 并不改变 $\nabla\cdot\mathbf{S}$ 与闭面积分 $\oint \mathbf{S}\cdot\mathrm{d}\mathbf{a}$。但在相对论框架下（第 6 节），$\mathbf{S}/c$ 与场动量密度 $c\mathbf{g}$ 共同构成对称能动张量 $T^{\mu\nu}$ 的非对角元，而广义相对论中 $T^{\mu\nu}$ 直接作为引力源，从而唯一锁定了物理的 Poynting 矢量就是 $\frac{c}{4\pi}\mathbf{E}\times\mathbf{B}$。

## 4. 动量守恒与 Maxwell 应力张量

### 4.1 从洛伦兹力密度出发的严格推导

现在对动量做完全平行的操作。单位体积内物质获得的机械动量变化率等于洛伦兹力密度 $\mathbf{f} = \rho\mathbf{E} + \frac{1}{c}\mathbf{J}\times\mathbf{B}$。用 Gauss 定理和 Ampère–Maxwell 方程消去 $\rho$ 和 $\mathbf{J}$：

$$\rho = \frac{1}{4\pi}\nabla\cdot\mathbf{E}, \qquad \frac{1}{c}\mathbf{J} = \frac{1}{4\pi}\nabla\times\mathbf{B} - \frac{1}{4\pi c}\frac{\partial\mathbf{E}}{\partial t}.$$

代入 $\mathbf{f}$：

$$\mathbf{f} = \frac{1}{4\pi}\left[(\nabla\cdot\mathbf{E})\mathbf{E} + (\nabla\times\mathbf{B})\times\mathbf{B} - \frac{1}{c}\frac{\partial\mathbf{E}}{\partial t}\times\mathbf{B}\right].$$

为了把时间导数凑成全时间导数，利用乘积法则与 Faraday 定律 $\frac{1}{c}\frac{\partial\mathbf{B}}{\partial t} = -\nabla\times\mathbf{E}$：

$$\frac{1}{c}\frac{\partial}{\partial t}(\mathbf{E}\times\mathbf{B}) = \frac{1}{c}\frac{\partial\mathbf{E}}{\partial t}\times\mathbf{B} + \mathbf{E}\times\left(\frac{1}{c}\frac{\partial\mathbf{B}}{\partial t}\right) = \frac{1}{c}\frac{\partial\mathbf{E}}{\partial t}\times\mathbf{B} - \mathbf{E}\times(\nabla\times\mathbf{E}).$$

于是

$$-\frac{1}{c}\frac{\partial\mathbf{E}}{\partial t}\times\mathbf{B} = -\frac{1}{c}\frac{\partial}{\partial t}(\mathbf{E}\times\mathbf{B}) + (\nabla\times\mathbf{E})\times\mathbf{E}.$$

再人为补上一个恒等于零的项 $(\nabla\cdot\mathbf{B})\mathbf{B} = \mathbf{0}$，使 $\mathbf{E}$ 与 $\mathbf{B}$ 完全对称：

$$\mathbf{f} + \frac{\partial}{\partial t}\left(\frac{1}{4\pi c}\mathbf{E}\times\mathbf{B}\right) = \frac{1}{4\pi}\left[(\nabla\cdot\mathbf{E})\mathbf{E} + (\nabla\times\mathbf{E})\times\mathbf{E} + (\nabla\cdot\mathbf{B})\mathbf{B} + (\nabla\times\mathbf{B})\times\mathbf{B}\right].$$

接下来把右边写成一个二阶张量的散度。对任意光滑矢量场 $\mathbf{V}$，用指标记号（对重复指标求和）展开 $[(\nabla\times\mathbf{V})\times\mathbf{V}]_i$：

$$\begin{aligned}
[(\nabla\times\mathbf{V})\times\mathbf{V}]_i &= \varepsilon_{ijk}(\nabla\times\mathbf{V})_j V_k = \varepsilon_{ijk}\varepsilon_{jlm}(\partial_l V_m)V_k \\
&= (\delta_{im}\delta_{kl} - \delta_{il}\delta_{km})(\partial_l V_m)V_k \\
&= V_k\partial_k V_i - V_k\partial_i V_k = V_k\partial_k V_i - \frac{1}{2}\partial_i(V^2).
\end{aligned}$$

加上 $(\nabla\cdot\mathbf{V})V_i = (\partial_k V_k)V_i$，正好凑成全导数：

$$(\nabla\cdot\mathbf{V})V_i + [(\nabla\times\mathbf{V})\times\mathbf{V}]_i = \partial_k(V_i V_k) - \frac{1}{2}\partial_i(V^2) = \partial_j\left(V_i V_j - \frac{1}{2}\delta_{ij}V^2\right).$$

对 $\mathbf{E}$ 与 $\mathbf{B}$ 分别应用此恒等式，立即得到**电磁场动量守恒方程**：

$$\boxed{f_i + \frac{\partial g_i}{\partial t} = \partial_j T_{ij}, \qquad \text{即} \qquad \mathbf{f} + \frac{\partial\mathbf{g}}{\partial t} = \nabla\cdot\mathbf{T},}$$

其中**电磁场动量密度** $\mathbf{g}$ 与 **Maxwell 应力张量** $T_{ij}$ 定义为

$$\boxed{\mathbf{g} = \frac{1}{4\pi c}\mathbf{E}\times\mathbf{B} = \frac{\mathbf{S}}{c^2},}$$

$$\boxed{T_{ij} = \frac{1}{4\pi}\left[E_i E_j + B_i B_j - \frac{1}{2}\delta_{ij}\left(E^2 + B^2\right)\right].}$$

### 4.2 Maxwell 应力张量的物理图像

把动量守恒方程对体积 $V$ 积分并应用散度定理：

$$\frac{\mathrm{d}}{\mathrm{d}t}\left(\mathbf{P}_{\text{mech}} + \mathbf{P}_{\text{em}}\right)_i = \oint_{\partial V} T_{ij}\,\mathrm{d}a_j, \qquad \mathbf{P}_{\text{em}} = \int_V \mathbf{g}\,\mathrm{d}^3r.$$

这里有两个互补的物理解读，切忌混淆正负号：

1. **力学应力（$T_{ij}$）**：$T_{ij}$ 是作用在法向为 $\hat{\mathbf{e}}_j$ 的单位面积上的电磁力沿 $i$ 方向的分量。对静场（$\partial_t\mathbf{g} = \mathbf{0}$），整个体积 $V$ 内所有电荷电流受到的总电磁力 $\mathbf{F} = \int_V \mathbf{f}\,\mathrm{d}^3r$ 完全等价于边界面上的应力积分 $\oint_{\partial V} T_{ij}\,\mathrm{d}a_j$——不必知道体内的电荷细节，只要看边界上的场就够了。
2. **动量流密度（$-T_{ij}$）**：把守恒律改写成连续性方程形式 $\partial_t(g_{\text{mech},i} + g_i) + \partial_j(-T_{ij}) = 0$，可见 **$-T_{ij}$ 才是沿 $j$ 方向流过单位面积的 $i$ 分量动量流**（场把动量从外向内输运进 $V$，等效于外界对 $V$ 施加了力）。

为了看清 $T_{ij}$ 的几何直觉，在某点取局部坐标系使 $\mathbf{E} = E\hat{\mathbf{z}}$ 且 $\mathbf{B} = \mathbf{0}$，此时 $T_{ij}$ 是对角阵：

$$T = \frac{E^2}{8\pi}\begin{pmatrix} -1 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & +1 \end{pmatrix}.$$

- 沿电场线方向：$T_{zz} = +\frac{E^2}{8\pi} \gt 0$，表示**张力**——电场线像拉紧的橡皮筋一样力图缩短；
- 垂直电场线方向：$T_{xx} = T_{yy} = -\frac{E^2}{8\pi} \lt 0$，表示**侧向压强**——相邻电场线彼此侧向排斥。

磁场给出完全相同的结构：沿磁感线有磁张力 $+\frac{B^2}{8\pi}$，垂直磁感线有磁压强 $\frac{B^2}{8\pi}$。Faraday 凭直觉想象的“弹性力线管”，在这里被 Maxwell 写成了一个精确的对称二阶张量。另外注意它的迹：

$$\mathrm{Tr}\,T = T_{ii} = \frac{1}{4\pi}\left[\left(E^2 + B^2\right) - \frac{3}{2}\left(E^2 + B^2\right)\right] = -\frac{1}{8\pi}\left(E^2 + B^2\right) = -u.$$

### 4.3 为什么牛顿第三定律在两运动电荷间表面失效

考虑真空中两个低速运动（$v_1, v_2 \ll c$）的点电荷，某瞬时：

- $q_1$ 位于原点 $(0,0,0)$，沿 $+\hat{\mathbf{x}}$ 方向以速度 $\mathbf{v}_1 = v_1\hat{\mathbf{x}}$ 运动；
- $q_2$ 位于 $(0,d,0)$，沿 $+\hat{\mathbf{y}}$ 方向以速度 $\mathbf{v}_2 = v_2\hat{\mathbf{y}}$ 运动。

按准静态公式计算该瞬时两电荷之间的磁相互作用力：

- $q_1$ 在 $q_2$ 处（$\mathbf{r}_{1\to 2} = d\hat{\mathbf{y}}$）产生的磁场为 $\mathbf{B}_1(\mathbf{r}_2) = \frac{q_1}{c}\frac{\mathbf{v}_1\times\hat{\mathbf{y}}}{d^2} = \frac{q_1 v_1}{c d^2}\hat{\mathbf{z}}$，因此 $q_1$ 对 $q_2$ 的磁力为

$$\mathbf{F}_{1\to 2}^B = \frac{q_2}{c}\mathbf{v}_2\times\mathbf{B}_1(\mathbf{r}_2) = \frac{q_1 q_2 v_1 v_2}{c^2 d^2}(\hat{\mathbf{y}}\times\hat{\mathbf{z}}) = +\frac{q_1 q_2 v_1 v_2}{c^2 d^2}\,\hat{\mathbf{x}}.$$

- 反过来，$q_2$ 的速度 $\mathbf{v}_2$ 与连线方向 $\mathbf{r}_{2\to 1} = -d\hat{\mathbf{y}}$ 共线，它在 $q_1$ 处产生的磁场严格为零（$\mathbf{B}_2(\mathbf{r}_1) = \mathbf{0}$），因此 $q_2$ 对 $q_1$ 的磁力为

$$\mathbf{F}_{2\to 1}^B = \mathbf{0}.$$

与此同时，两电荷间的库仑电场力完全沿 $\hat{\mathbf{y}}$ 方向，在 $x$ 方向没有分量。于是两个粒子系统的总机械动量沿 $x$ 方向竟然在不为零的净“内力”作用下改变：

$$\frac{\mathrm{d}P_{\text{mech},x}}{\mathrm{d}t} = F_{1\to 2,x}^B + F_{2\to 1,x}^B = +\frac{q_1 q_2 v_1 v_2}{c^2 d^2} \neq 0.$$

牛顿第三定律对“纯粒子系统”失效了！但这并不意味着动量不守恒——只是因为我们漏算了**场的动量**。对低速两电荷体系，交叉项电磁场动量 $\mathbf{P}_{\text{em}}^{(12)} = \frac{1}{4\pi c}\int(\mathbf{E}_1\times\mathbf{B}_2 + \mathbf{E}_2\times\mathbf{B}_1)\,\mathrm{d}^3r$（见自检题 5 的库仑规范公式）可精确算得：

$$\mathbf{P}_{\text{em}}^{(12)} = \frac{q_1 q_2}{2 c^2 r}\left[\mathbf{v}_1 + \mathbf{v}_2 + (\mathbf{v}_1\cdot\hat{\mathbf{r}})\hat{\mathbf{r}} + (\mathbf{v}_2\cdot\hat{\mathbf{r}})\hat{\mathbf{r}}\right], \qquad \mathbf{r} \equiv \mathbf{r}_2 - \mathbf{r}_1.$$

在该瞬时，$\mathbf{r} = d\hat{\mathbf{y}}$、$\dot{\mathbf{r}} = \mathbf{v}_2 - \mathbf{v}_1 = -v_1\hat{\mathbf{x}} + v_2\hat{\mathbf{y}}$，从而 $r_x = 0$、$\dot{r}_x = -v_1$、$\dot{r} = v_2$。对 $P_{\text{em},x}^{(12)} = \frac{q_1 q_2}{2c^2}\left[\frac{v_1}{r} + \frac{(\mathbf{v}_1\cdot\mathbf{r} + \mathbf{v}_2\cdot\mathbf{r})r_x}{r^3}\right]$ 求时间导数（到 $O(1/c^2)$ 阶）：

$$\frac{\mathrm{d}P_{\text{em},x}^{(12)}}{\mathrm{d}t} = \frac{q_1 q_2}{2c^2}\left(-\frac{v_1\dot{r}}{r^2} + \frac{(\mathbf{v}_2\cdot\mathbf{r})\dot{r}_x}{r^3}\right) = \frac{q_1 q_2}{2c^2}\left(-\frac{v_1 v_2}{d^2} - \frac{v_1 v_2}{d^2}\right) = -\frac{q_1 q_2 v_1 v_2}{c^2 d^2}.$$

两项精确相消：

$$\frac{\mathrm{d}}{\mathrm{d}t}\left(P_{\text{mech},x} + P_{\text{em},x}\right) = 0.$$

（事实上，若进一步计入运动电荷电场的相对论压缩效应 $O(v^2/c^2)$，$y$ 方向的机械动量与场动量变化率也同样精确抵消。）牛顿第三定律是瞬时超距作用的特例；在局域场论里，取代它的更深原理是**粒子 + 场的局域动量守恒**。

> **注（静态场中的“隐动量”）**：若把一个静止点电荷放在一个稳恒载流线圈旁，静态交叉场 $\mathbf{E}\times\mathbf{B}$ 可以给出非零的场动量 $\mathbf{P}_{\text{em}} \neq \mathbf{0}$。但孤立静止系统的能量中心不能移动，总动量必为零——缺少的 $-\mathbf{P}_{\text{em}}$ 藏在载流子受静电势调制后的相对论机械动量里，称为**隐动量（hidden momentum）**。这再次预告：电动力学与狭义相对论是不可分割的整体。

## 5. 场的角动量与 Feynman 圆盘佯谬

### 5.1 角动量守恒与应力张量的对称性

以坐标原点为参考点，单位体积内场对物质的力矩密度为 $\boldsymbol{\tau} = \mathbf{r}\times\mathbf{f}$，定义**电磁场角动量密度**为

$$\boxed{\boldsymbol{\ell} = \mathbf{r}\times\mathbf{g} = \frac{1}{4\pi c}\mathbf{r}\times(\mathbf{E}\times\mathbf{B}).}$$

用指标记号计算 $\tau_i + \partial_t\ell_i$，并代入动量守恒方程 $f_k + \partial_t g_k = \partial_m T_{km}$：

$$\begin{aligned}
\tau_i + \frac{\partial\ell_i}{\partial t} &= \varepsilon_{ijk} x_j\left(f_k + \frac{\partial g_k}{\partial t}\right) = \varepsilon_{ijk} x_j \partial_m T_{km} \\
&= \partial_m(\varepsilon_{ijk} x_j T_{km}) - \varepsilon_{ijk}(\partial_m x_j) T_{km} \\
&= \partial_m(\varepsilon_{ijk} x_j T_{km}) - \varepsilon_{imk} T_{km}.
\end{aligned}$$

关键一步来了：因为 Maxwell 应力张量是**对称张量**（$T_{km} = T_{mk}$），而 $\varepsilon_{imk}$ 对指标 $(m,k)$ 反对称，缩并项 $\varepsilon_{imk}T_{km}$ 恒等于零！定义角动量应力张量 $M_{im} = \varepsilon_{ijk} x_j T_{km}$（$-M_{im}$ 为角动量流密度），得到**局域角动量守恒方程**：

$$\boxed{\tau_i + \frac{\partial\ell_i}{\partial t} = \partial_m M_{im}, \qquad \frac{\mathrm{d}}{\mathrm{d}t}\left(\mathbf{L}_{\text{mech}} + \mathbf{L}_{\text{em}}\right)_i = \oint_{\partial V} M_{im}\,\mathrm{d}a_m.}$$

这揭示了一个深刻的对应：**$T_{ij} = T_{ji}$ 的对称性，在数学上等价于不存在内禀体分布力矩密度、角动量局域守恒。**

### 5.2 Feynman 圆盘佯谬的定量解答

角动量储存在**完全静止**的电磁场里，听起来极为反直觉。Feynman 设计了一个著名思想实验，把这种反直觉推到极致：

**装置**：一个质量轻、可绕 $z$ 轴无摩擦自由转动的水平绝缘圆盘，边缘半径 $b$ 处均匀镶嵌着总电荷为 $Q$ 的带电圆环；圆盘中心沿 $z$ 轴同轴放置一个细长螺线管（半径 $R \lt b$，长度 $H \gg b$，但为有限长），管内通以稳恒电流产生沿 $+\hat{\mathbf{z}}$ 方向的匀强磁场 $B_0$，磁通量 $\Phi_0 = \pi R^2 B_0$。初始时，圆盘静止、所有电荷宏观静止，系统处于静电场与静磁场的交叉之中。

**悖论的提出**：现在断开螺线管电源（设想电源和开关装在圆盘之外或理想超导线圈因升温失超），管内磁场从 $B_0$ 衰减到 $0$。根据 Faraday 定律，变化的磁通在半径 $b$ 处感应出沿 $+\hat{\boldsymbol{\phi}}$ 方向的涡旋电场：

$$\oint \mathbf{E}_{\text{ind}}\cdot\mathrm{d}\mathbf{l} = 2\pi b\,E_{\text{ind},\phi}(b) = -\frac{1}{c}\frac{\mathrm{d}\Phi}{\mathrm{d}t} \implies E_{\text{ind},\phi}(b) = -\frac{1}{2\pi c b}\frac{\mathrm{d}\Phi}{\mathrm{d}t}.$$

（由于 $\Phi$ 减小，$\mathrm{d}\Phi/\mathrm{d}t \lt 0$，故 $E_{\text{ind},\phi} \gt 0$，符合楞次定律。）该电场对半径 $b$ 上的总电荷 $Q$ 施加沿 $+\hat{\mathbf{z}}$ 方向的力矩：

$$\tau_z = b\,Q\,E_{\text{ind},\phi}(b) = -\frac{Q}{2\pi c}\frac{\mathrm{d}\Phi}{\mathrm{d}t}.$$

从断电开始（$\Phi=\Phi_0$）到磁场完全消失（$\Phi=0$）对时间积分，圆盘最终获得的机械角动量为

$$\boxed{L_{\text{mech},z} = \int_0^\infty \tau_z\,\mathrm{d}t = -\frac{Q}{2\pi c}\int_{\Phi_0}^0 \mathrm{d}\Phi = +\frac{Q\Phi_0}{2\pi c} = \frac{Q B_0 R^2}{2c}.}$$

结果令人震惊：无论断电过程快慢如何，也无论圆环半径 $b \gt R$ 多大，最初完全静止的圆盘最后都凭空转了起来！角动量是从哪儿来的？

**定量核算静态场的初始角动量**：我们来直接计算断电前静态交叉场在全空间储藏的角动量 $L_{\text{em},z}$。在柱坐标 $(s,\phi,z)$ 下，由轴对称性，电场只有 $(E_s, E_z)$ 分量，矢势只有角向分量 $\mathbf{A} = A_\phi(s,z)\hat{\boldsymbol{\phi}}$，由此产生的磁场为

$$\mathbf{B} = \nabla\times\mathbf{A} = -\frac{\partial A_\phi}{\partial z}\hat{\mathbf{s}} + \frac{1}{s}\frac{\partial(s A_\phi)}{\partial s}\hat{\mathbf{z}}.$$

于是动量密度 $\mathbf{g} = \frac{1}{4\pi c}\mathbf{E}\times\mathbf{B}$ 的角向分量为 $g_\phi = \frac{1}{4\pi c}(E_z B_s - E_s B_z)$，而角动量密度 $\ell_z = (\mathbf{r}\times\mathbf{g})_z = s g_\phi$ 满足一个极为干净的恒等式：

$$s(E_z B_s - E_s B_z) = -s E_z\frac{\partial A_\phi}{\partial z} - E_s\frac{\partial(s A_\phi)}{\partial s} = -\mathbf{E}\cdot\nabla(s A_\phi).$$

利用散度乘积法则 $-\mathbf{E}\cdot\nabla(s A_\phi) = (s A_\phi)(\nabla\cdot\mathbf{E}) - \nabla\cdot[(s A_\phi)\mathbf{E}]$，对全空间 $\mathbb{R}^3$ 积分并代入 Gauss 定理 $\nabla\cdot\mathbf{E} = 4\pi\rho$：

$$L_{\text{em},z} = \frac{1}{4\pi c}\int_{\mathbb{R}^3} (s A_\phi)(4\pi\rho)\,\mathrm{d}^3r - \frac{1}{4\pi c}\oint_{\infty}(s A_\phi)\mathbf{E}\cdot\mathrm{d}\mathbf{a}.$$

因为螺线管是**有限长**的，在无穷远处它是磁偶极子，满足 $A_\phi \sim r^{-2}$、$s \sim r$、$\lvert\mathbf{E}\rvert \sim r^{-2}$、$\mathrm{d}a \sim r^2$，所以无穷远处的面积分按 $O(r^{-1}) \to 0$ 严格消失！剩下的体积分立即给出：

$$\boxed{L_{\text{em},z} = \frac{1}{c}\int_{\mathbb{R}^3}\rho(\mathbf{r})\,s A_\phi(\mathbf{r})\,\mathrm{d}^3r = \frac{1}{c}\int_{\mathbb{R}^3}\rho(\mathbf{r})\,(\mathbf{r}\times\mathbf{A})_z\,\mathrm{d}^3r.}$$

对位于 $z=0$ 平面、半径 $s=b \gt R$ 的细带电圆环，由 $\oint \mathbf{A}\cdot\mathrm{d}\mathbf{l} = 2\pi b A_\phi(b,0) = \Phi_0$ 知 $A_\phi(b,0) = \frac{\Phi_0}{2\pi b}$，代入即得

$$L_{\text{em},z} = \frac{Q}{c}\cdot b\cdot\frac{\Phi_0}{2\pi b} = +\frac{Q\Phi_0}{2\pi c} = L_{\text{mech},z}!$$

圆盘并不是“凭空”转起来的：断电前，看似纹丝不动的静态交叉电磁场里早已储藏着恰好为 $+\frac{Q\Phi_0}{2\pi c}$ 的角动量；断电瞬间磁场坍缩，电磁场把自己携带的角动量通过感应电场转交给了圆盘。

从这一推导里可以提炼出两个常被忽略的深刻教训：

1. **无限长螺线管的陷阱**：如果你一开始把螺线管当成严格无限长（只保留管内 $\mathbf{B}=B_0\hat{\mathbf{z}}$、丢掉管外回流磁场），直接积分会得到 $L_{\text{em},z} = -\frac{B_0}{4\pi c}\int_0^R s\,\mathrm{d}s\int_0^{2\pi}\mathrm{d}\phi\int_{-\infty}^\infty E_s\,\mathrm{d}z = 0$——因为 $s \lt R \lt b$ 的圆柱面内部不含电荷，电通量为零！错误在于无限长近似让 $s A_\phi = \Phi_0/(2\pi)$ 在无穷远不衰减，破坏了边界面积分为零的条件。真实物理中，全部场角动量都储存在管外极弱但分布极广的**回流磁场**（$B_z \lt 0$ 与 $s \gt b$ 处的向外电场 $E_s \gt 0$ 乘出正的 $-s E_s B_z$）里。
2. **与 Noether 定理和正则角动量的合流**：在拉格朗日力学中，电磁场里带电粒子的正则动量是 $\mathbf{p} = m\mathbf{v} + \frac{q}{c}\mathbf{A}$，轴对称性通过[理论力学第 6 章](../../classical-mechanics/docs/06-noether-theorem.md)的 Noether 定理保护的是**正则角动量** $J_z^{\text{can}} = L_{\text{mech},z} + \frac{q}{c}(\mathbf{r}\times\mathbf{A})_z$。我们刚刚的积分证明揭示了“势角动量” $\frac{q}{c}(\mathbf{r}\times\mathbf{A})_z$ 的真实物理身份——它正是电磁场本身储藏的角动量！

## 6. 前瞻：走向四维能动张量 $T^{\mu\nu}$

回头审视本章推出的全部守恒量，你会发现它们之间的量纲与系数整齐得令人起疑：

- 能量密度 $u = \frac{1}{8\pi}(E^2+B^2)$；
- 能流除以 $c$ 与动量密度乘以 $c$ 恰好相等：$\frac{\mathbf{S}}{c} = c\mathbf{g} = \frac{1}{4\pi}\mathbf{E}\times\mathbf{B}$；
- Maxwell 应力张量 $T_{ij} = \frac{1}{4\pi}[E_i E_j + B_i B_j - \frac{1}{2}\delta_{ij}(E^2+B^2)]$。

这三类量具有**完全相同的量纲**（能量密度 = 动量流密度 = 压强），而且 $\mathbf{g} = \mathbf{S}/c^2$ 已经暗含了相对论质能关系：能量流 $\mathbf{S}$ 以速度 $c$ 输运能量密度 $u$ 时，携带着等效质量流 $\mathbf{S}/c^2$，即动量密度 $\mathbf{g}$。

在[第 12 章](12-covariant-electrodynamics.md)引入狭义相对论四维记号（度规 $\eta_{\mu\nu} = \mathrm{diag}(+1,-1,-1,-1)$，$x^0 = ct$）后，能量守恒与动量守恒不再是两条碰巧长得相似的方程，而是同一个**四维对称能动张量** $T^{\mu\nu}$ 的四个分量：

$$T^{\mu\nu} = \begin{pmatrix} u & S_x/c & S_y/c & S_z/c \\ c g_x & -T_{xx} & -T_{xy} & -T_{xz} \\ c g_y & -T_{yx} & -T_{yy} & -T_{yz} \\ c g_z & -T_{zx} & -T_{zy} & -T_{zz} \end{pmatrix}.$$

（注意空间块取动量流 $-T_{ij}$，使能量方程与动量方程符号完全统一。）利用它，本章的全部物理被压缩成三条结构性质：

1. **统一守恒方程**：$\partial_\mu T^{\mu\nu} = -f^\nu$，其中四维力密度 $f^\nu = \left(\frac{1}{c}\mathbf{J}\cdot\mathbf{E},\,\mathbf{f}\right)$。$\nu = 0$ 分量正是 Poynting 定理，$\nu = 1,2,3$ 分量正是 Maxwell 应力张量动量方程。
2. **对称性 $T^{\mu\nu} = T^{\nu\mu}$**：时空混合块的对称性 $T^{0i} = T^{i0}$ 就是 $\mathbf{S}/c = c\mathbf{g}$；空间块的对称性 $T^{ij} = T^{ji}$ 就是局域角动量守恒。
3. **无迹性 $T^\mu{}_\mu = 0$**：在度规 $(+,-,-,-)$ 下，$T^\mu{}_\mu = \eta_{\mu\nu}T^{\mu\nu} = T^{00} - \sum_i T^{ii} = u - (-T_{ii}) = u - u = 0$。这对应着经典 Maxwell 理论的标度不变性——在量子语言里，它反映**光子静质量为零**。

## 小结

| 物理量 | 高斯制表达式 | 局域守恒方程 | 物理含义 |
| :--- | :--- | :--- | :--- |
| 能量密度与能流 | $u = \frac{1}{8\pi}(E^2+B^2)$，$\mathbf{S} = \frac{c}{4\pi}\mathbf{E}\times\mathbf{B}$ | $\partial_t u + \nabla\cdot\mathbf{S} = -\mathbf{J}\cdot\mathbf{E}$ | 场能变化 + 能流散度 = 电场对电荷做功的相反数 |
| 动量密度与应力张量 | $\mathbf{g} = \frac{\mathbf{S}}{c^2}$，$T_{ij} = \frac{1}{4\pi}\left[E_i E_j + B_i B_j - \frac{1}{2}\delta_{ij}(E^2+B^2)\right]$ | $\partial_t g_i + \partial_j(-T_{ij}) = -f_i$ | $-T_{ij}$ 为动量流；沿场线张力、垂场线侧压 |
| 角动量密度与力矩流 | $\boldsymbol{\ell} = \mathbf{r}\times\mathbf{g}$，$M_{im} = \varepsilon_{ijk}x_j T_{km}$ | $\partial_t\ell_i + \partial_m(-M_{im}) = -\tau_i$ | 依赖 $T_{ij}=T_{ji}$；静态交叉场亦藏角动量 |

**通向下游的接口**：

- [第 8 章（电磁波）](08-electromagnetic-waves.md)：立刻用 $\mathbf{S}$ 与 $T_{ij}$ 计算电磁波的能流、动量流与辐射压（光压）；
- [第 12 章（协变电动力学）](12-covariant-electrodynamics.md)与[QFT 书协变电磁学](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)：把 $u, \mathbf{S}, \mathbf{g}, T_{ij}$ 组装成由 $F^{\mu\nu}$ 构造的规范不变能动张量 $T^{\mu\nu} = \frac{1}{4\pi}\left(F^{\mu\alpha}F_\alpha{}^\nu + \frac{1}{4}\eta^{\mu\nu}F_{\alpha\beta}F^{\alpha\beta}\right)$；
- 第 15 章（辐射与场的反作用）：通过远区 Poynting 矢量积分导出 Larmor 辐射功率公式；
- [广义相对论书](../../general-relativity/README.md)：电磁场的 $T^{\mu\nu}$ 直接进入 Einstein 场方程右端，决定光与电磁场如何弯曲时空。

## 自检问题

**1.** 一个由两块半径为 $a$、间距 $d \ll a$ 的圆形平行金属板组成的电容器，正以恒定电流 $I$ 充电（忽略边缘效应）。求板间电场 $\mathbf{E}(t)$ 与位移电流激发的磁场 $\mathbf{B}(r,t)$，计算板间圆柱侧面 $r = a$ 处的 Poynting 矢量 $\mathbf{S}$，并验证流入板间的总电磁功率恰好等于电容器静电能的增长率 $\mathrm{d}U/\mathrm{d}t$。

<details markdown="1"><summary>点击显示答案</summary>

设下板带电荷 $+Q(t)$、上板带电荷 $-Q(t)$，电流 $I = \mathrm{d}Q/\mathrm{d}t \gt 0$，极板法向沿 $+\hat{\mathbf{z}}$。

1. **板间电场**：忽略边缘效应，极板面电荷密度 $\sigma = Q/(\pi a^2)$，高斯制下板间匀强电场为
   $$\mathbf{E}(t) = 4\pi\sigma\,\hat{\mathbf{z}} = \frac{4Q(t)}{a^2}\,\hat{\mathbf{z}}, \qquad \frac{\partial\mathbf{E}}{\partial t} = \frac{4I}{a^2}\,\hat{\mathbf{z}}.$$

2. **板间磁场**：板间无传导电流（$\mathbf{J} = \mathbf{0}$），由轴对称性与 Ampère–Maxwell 方程对半径 $r \le a$ 的同轴圆环积分：
   $$2\pi r\,B_\phi(r) = \frac{1}{c}\int \frac{\partial\mathbf{E}}{\partial t}\cdot\mathrm{d}\mathbf{a} = \frac{1}{c}(\pi r^2)\frac{4I}{a^2} \implies \mathbf{B}(r) = \frac{2Ir}{c a^2}\,\hat{\boldsymbol{\phi}}.$$

3. **侧面 $r = a$ 处的 Poynting 矢量与流入功率**：
   $$\mathbf{S}(r=a) = \frac{c}{4\pi}\mathbf{E}\times\mathbf{B}(a) = \frac{c}{4\pi}\left(\frac{4Q}{a^2}\hat{\mathbf{z}}\right)\times\left(\frac{2I}{ca}\hat{\boldsymbol{\phi}}\right) = -\frac{2QI}{\pi a^3}\,\hat{\mathbf{r}}.$$
   能流垂直指向板间内部。对圆柱侧面面积 $2\pi a d$ 积分，单位时间流入的总电磁能量为
   $$P_{\text{in}} = -\oint \mathbf{S}\cdot\mathrm{d}\mathbf{a} = (2\pi a d)\cdot\frac{2QI}{\pi a^3} = \frac{4QId}{a^2}.$$

4. **与静电能变化率核对**：板间总静电能为
   $$U(t) = \frac{1}{8\pi}E^2\cdot(\pi a^2 d) = \frac{1}{8}\left(\frac{4Q}{a^2}\right)^2 a^2 d = \frac{2Q^2 d}{a^2}.$$
   （也可由高斯制电容 $C = \frac{\pi a^2}{4\pi d} = \frac{a^2}{4d}$ 直接得 $U = \frac{Q^2}{2C} = \frac{2Q^2 d}{a^2}$。）对其求导：
   $$\frac{\mathrm{d}U}{\mathrm{d}t} = \frac{4Q\dot{Q}d}{a^2} = \frac{4QId}{a^2} = P_{\text{in}}.$$
   验证成立：充电时储存在电容器极板间的静电能，同样是通过极板间隙的侧面由周围空间场“灌”进去的。

</details>

**2.** 一个半径为 $R$、总电荷为 $Q$ 的均匀带电绝缘薄球壳，以赤道面（$z = 0$）分为南北两半球。直接用 Maxwell 应力张量计算北半球受到南半球的净静电力，并与面电荷自斥压强的初等方法核对。

<details markdown="1"><summary>点击显示答案</summary>

选取体积 $V$ 为整个上半空间 $z \gt 0$，它恰好包含整个北半球。由于体系为静电场（$\partial_t\mathbf{g} = \mathbf{0}$），北半球受到的总电磁力等于 $V$ 边界上的应力积分：

$$F_z = \oint_{\partial V} T_{zj}\,\mathrm{d}a_j.$$

边界 $\partial V$ 由两部分组成：无穷远上半球面（$r \to \infty$）与赤道平面（$z = 0$）。

1. **无穷远面贡献**：在 $r \to \infty$ 处 $\lvert\mathbf{E}\rvert \sim Q/r^2$，故 $T_{ij} \sim r^{-4}$，而面积元 $\mathrm{d}a \sim r^2$，积分按 $O(r^{-2}) \to 0$ 消失。
2. **赤道平面 $z = 0$ 贡献**：上半空间在 $z = 0$ 处的**外法向**为 $-\hat{\mathbf{z}}$，即 $\mathrm{d}\mathbf{a} = -\hat{\mathbf{z}}\,\mathrm{d}a$，于是
   $$F_z = -\int_{z=0} T_{zz}\,\mathrm{d}a.$$
   在 $z = 0$ 平面上，按距球心距离 $s$ 讨论电场：
   - 球壳内部（$s \lt R$）：$\mathbf{E} = \mathbf{0}$，故 $T_{zz} = 0$；
   - 球壳外部（$s \gt R$）：$\mathbf{E} = \frac{Q}{s^2}\hat{\mathbf{s}}$，全在赤道面内（$E_z = 0$），故
     $$T_{zz} = \frac{1}{4\pi}\left(E_z^2 - \frac{1}{2}E^2\right) = -\frac{Q^2}{8\pi s^4}.$$
   代入面积分（$\mathrm{d}a = 2\pi s\,\mathrm{d}s$）：
   $$F_z = -\int_R^\infty \left(-\frac{Q^2}{8\pi s^4}\right) 2\pi s\,\mathrm{d}s = \frac{Q^2}{4}\int_R^\infty \frac{\mathrm{d}s}{s^3} = \frac{Q^2}{4}\cdot\frac{1}{2R^2} = +\frac{Q^2}{8R^2}.$$
   净力沿 $+\hat{\mathbf{z}}$ 方向（南半球向上推斥北半球）。

3. **初等压强法核对**：面电荷密度 $\sigma = \frac{Q}{4\pi R^2}$，球壳内外电场分别为 $0$ 和 $\frac{Q}{R^2} = 4\pi\sigma$，作用在面电荷上的平均场为 $E_{\text{avg}} = 2\pi\sigma$，向外静电压强 $p = \sigma E_{\text{avg}} = 2\pi\sigma^2 = \frac{Q^2}{8\pi R^4}$。将 $p$ 投影到 $z$ 方向对北半球积分，等于压强乘以赤道投影圆面积 $\pi R^2$：
   $$F_z = p\cdot\pi R^2 = \frac{Q^2}{8\pi R^4}\cdot\pi R^2 = +\frac{Q^2}{8R^2}.$$
   两种方法完全一致；Maxwell 应力张量的威力在于把对球面电荷的二重矢量积分替换成了一个极其简单的一维标量积分。

</details>

**3.** （Griffiths 同轴圆筒角动量守恒）两个同轴长绝缘圆筒（长度 $L \gg b$）可绕共同的 $z$ 轴自由转动，内筒半径为 $a$、均匀带总电荷 $+Q$，外筒半径为 $b$、均匀带总电荷 $-Q$。两筒之间同轴放置一个半径为 $R$（满足 $a \lt R \lt b$）的长螺线管，管内产生沿 $+\hat{\mathbf{z}}$ 方向的匀强磁场 $B_0$（忽略端部效应）。
(a) 直接做体积分计算初始静态场储藏的角动量 $\mathbf{L}_{\text{em}}$；
(b) 断开螺线管电流使磁场缓慢降为零，分别计算两筒获得的机械角动量 $\mathbf{L}_a, \mathbf{L}_b$，验证 $\mathbf{L}_a + \mathbf{L}_b = \mathbf{L}_{\text{em}}$，并说明为什么这里不必考虑螺线管外的回流磁场。

<details markdown="1"><summary>点击显示答案</summary>

(a) **计算初始场角动量 $\mathbf{L}_{\text{em}}$**：
由高斯定理，电场仅存在于两圆筒之间的环形区域 $a \lt s \lt b$：
$$2\pi s L\,E_s = 4\pi Q \implies \mathbf{E} = \frac{2Q}{L s}\,\hat{\mathbf{s}} \quad (a \lt s \lt b),$$
在 $s \lt a$ 与 $s \gt b$ 处均有 $\mathbf{E} = \mathbf{0}$。磁场 $\mathbf{B} = B_0\hat{\mathbf{z}}$ 存在于 $s \lt R$。因此 $\mathbf{E}\times\mathbf{B}$ 仅在重叠区域 $a \lt s \lt R$ 内非零：
$$\mathbf{g} = \frac{1}{4\pi c}\mathbf{E}\times\mathbf{B} = \frac{1}{4\pi c}\left(\frac{2Q}{L s}\hat{\mathbf{s}}\right)\times(B_0\hat{\mathbf{z}}) = -\frac{Q B_0}{2\pi c L s}\,\hat{\boldsymbol{\phi}}.$$
角动量密度 $\boldsymbol{\ell} = \mathbf{r}\times\mathbf{g}$ 的 $z$ 分量为常数：
$$\ell_z = s g_\phi = -\frac{Q B_0}{2\pi c L}.$$
对柱壳体积 $V = \pi(R^2 - a^2)L$ 积分，得
$$\mathbf{L}_{\text{em}} = \left(-\frac{Q B_0}{2\pi c L}\right)\cdot\pi(R^2 - a^2)L\,\hat{\mathbf{z}} = -\frac{Q B_0}{2c}(R^2 - a^2)\,\hat{\mathbf{z}}.$$

(b) **断电后两筒的机械角动量**：
设断电过程中管内磁场按 $B(t)$ 从 $B_0$ 降到 $0$。由 Faraday 定律：
- 对内筒（$s = a \lt R$），所围磁通 $\Phi(a) = \pi a^2 B(t)$，感应电场为
  $$E_{\text{ind},\phi}(a) = -\frac{1}{2\pi c a}\pi a^2\dot{B} = -\frac{a}{2c}\dot{B}.$$
  内筒电荷为 $+Q$，所受力矩 $\tau_{a,z} = a(+Q)E_{\text{ind},\phi}(a) = -\frac{Q a^2}{2c}\dot{B}$，积分得
  $$L_{a,z} = \int_{B_0}^0 \left(-\frac{Q a^2}{2c}\right)\mathrm{d}B = +\frac{Q B_0 a^2}{2c}.$$
- 对外筒（$s = b \gt R$），所围磁通 $\Phi(b) = \pi R^2 B(t)$，感应电场为
  $$E_{\text{ind},\phi}(b) = -\frac{1}{2\pi c b}\pi R^2\dot{B} = -\frac{R^2}{2cb}\dot{B}.$$
  外筒电荷为 $-Q$，所受力矩 $\tau_{b,z} = b(-Q)E_{\text{ind},\phi}(b) = +\frac{Q R^2}{2c}\dot{B}$，积分得
  $$L_{b,z} = \int_{B_0}^0 \left(+\frac{Q R^2}{2c}\right)\mathrm{d}B = -\frac{Q B_0 R^2}{2c}.$$

两者相加：
$$L_{\text{mech},z} = L_{a,z} + L_{b,z} = \frac{Q B_0}{2c}(a^2 - R^2) = -\frac{Q B_0}{2c}(R^2 - a^2) = L_{\text{em},z}.$$
严格相等！与正文的 Feynman 圆盘不同，本模型中总净电荷为零，外筒之外（$s \gt b$）的静电场 $\mathbf{E}$ 严格为零，因此管外回流磁场所在区域与电场无交叠，全部场角动量都干净地局域在 $a \lt s \lt R$ 的有限空间内。

</details>

**4.** （预告第 8 章：电磁波的光压）真空中沿 $+\hat{\mathbf{z}}$ 传播的单色平面电磁波为 $\mathbf{E} = E_0\cos(kz-\omega t)\hat{\mathbf{x}}$、$\mathbf{B} = E_0\cos(kz-\omega t)\hat{\mathbf{y}}$（高斯制下二者振幅相等）。求时间平均能量密度 $\langle u\rangle$、时间平均能流 $\langle\mathbf{S}\rangle$ 与动量密度 $\langle\mathbf{g}\rangle$；再直接用 Maxwell 应力张量求该平面波垂直入射到 (a) 完全吸收面、(b) 理想导体完全反射面上的时间平均辐射压 $p_{\text{abs}}$ 和 $p_{\text{ref}}$。

<details markdown="1"><summary>点击显示答案</summary>

利用单周期平均 $\langle\cos^2(kz-\omega t)\rangle = \frac{1}{2}$：

1. **能量密度、能流与动量密度**：

   $$u = \frac{1}{8\pi}(E^2 + B^2) = \frac{E_0^2}{4\pi}\cos^2(kz-\omega t) \implies \langle u\rangle = \frac{E_0^2}{8\pi},$$

   $$\mathbf{S} = \frac{c}{4\pi}\mathbf{E}\times\mathbf{B} = \frac{c E_0^2}{4\pi}\cos^2(kz-\omega t)\,\hat{\mathbf{z}} \implies \langle\mathbf{S}\rangle = \frac{c E_0^2}{8\pi}\,\hat{\mathbf{z}} = c\langle u\rangle\,\hat{\mathbf{z}},$$

   $$\langle\mathbf{g}\rangle = \frac{\langle\mathbf{S}\rangle}{c^2} = \frac{\langle u\rangle}{c}\,\hat{\mathbf{z}}.$$

   （这正是单个光子能量动量关系 $p = E/c$ 的经典场论对应。）

2. **用 Maxwell 应力张量求辐射压**：
   设界面位于 $z = 0$，取包住单位面积界面的扁平高斯盒（前表面 $z = 0^-$ 外法向为 $-\hat{\mathbf{z}}$，后表面 $z = 0^+$ 在介质内部、场为零）。由时间平均后的动量守恒方程（周期场 $\langle\partial_t\mathbf{g}\rangle = \mathbf{0}$），界面单位面积受到的沿 $+\hat{\mathbf{z}}$ 方向的力（即辐射压）为
   $$p = \langle T_{zz}(0^-)\cdot(-1) + T_{zz}(0^+)\cdot(+1)\rangle = -\langle T_{zz}(0^-)\rangle.$$
   - **(a) 完全吸收面**：没有反射波，前表面只有入射波，$E_z = B_z = 0$，故
     $$T_{zz}(0^-) = -\frac{1}{8\pi}(E^2 + B^2) = -u \implies p_{\text{abs}} = -\langle T_{zz}(0^-)\rangle = \langle u\rangle = \frac{\langle S\rangle}{c}.$$
   - **(b) 理想导体完全反射面**：反射波与入射波叠加，理想导体表面切向电场为零（$\mathbf{E}(0^-) = \mathbf{0}$），而切向磁场加倍（$\mathbf{B}(0^-) = 2\mathbf{B}_{\text{inc}}(0^-) = 2E_0\cos(\omega t)\hat{\mathbf{y}}$）。于是
     $$T_{zz}(0^-) = -\frac{1}{8\pi}B^2(0^-) = -\frac{E_0^2}{2\pi}\cos^2(\omega t) \implies p_{\text{ref}} = -\langle T_{zz}(0^-)\rangle = \frac{E_0^2}{4\pi} = 2\langle u_{\text{inc}}\rangle = \frac{2\langle S_{\text{inc}}\rangle}{c}.$$
   反射面承受的光压恰好是吸收面的两倍，与动量反转 $\Delta p = 2p_{\text{inc}}$ 完全一致。

</details>

**5.** 设空间中存在局域静态电荷分布 $\rho(\mathbf{r})$ 与局域稳恒电流分布 $\mathbf{J}(\mathbf{r})$（无穷远处场按多极衰减）。证明在库仑规范（$\nabla\cdot\mathbf{A} = 0$，且无穷远处 $\mathbf{A} \to \mathbf{0}$）下，静态电磁场总动量满足
$$\mathbf{P}_{\text{em}} = \frac{1}{4\pi c}\int_{\mathbb{R}^3}\mathbf{E}\times\mathbf{B}\,\mathrm{d}^3r = \frac{1}{c}\int_{\mathbb{R}^3}\rho(\mathbf{r})\,\mathbf{A}(\mathbf{r})\,\mathrm{d}^3r.$$
并回答：(a) 若改用一般规范 $\mathbf{A}' = \mathbf{A} + \nabla\chi$，右端积分是否仍等于 $\mathbf{P}_{\text{em}}$？为什么？(b) 该恒等式与带电粒子正则动量 $\mathbf{p} = m\mathbf{v} + \frac{q}{c}\mathbf{A}$ 有何联系？

<details markdown="1"><summary>点击显示答案</summary>

**证明**：将 $\mathbf{B} = \nabla\times\mathbf{A}$ 代入 $(\mathbf{E}\times\mathbf{B})_i$ 并用 Levi-Civita 缩并恒等式展开：

$$(\mathbf{E}\times\mathbf{B})_i = \varepsilon_{ijk} E_j \varepsilon_{klm}\partial_l A_m = (\delta_{il}\delta_{jm} - \delta_{im}\delta_{jl})E_j\partial_l A_m = E_j\partial_i A_j - E_j\partial_j A_i.$$

对全空间 $\mathbb{R}^3$ 积分。由于源局域分布，无穷远处 $\lvert\mathbf{E}\rvert = O(r^{-2})$、$\lvert\mathbf{A}\rvert = O(r^{-2})$，乘积按 $O(r^{-4})$ 衰减，分部积分时的无穷远边界面项（$O(r^{-4})\cdot r^2 = O(r^{-2})$）严格为零：

1. 第一项分部积分：
   $$\int_{\mathbb{R}^3} E_j\partial_i A_j\,\mathrm{d}^3r = -\int_{\mathbb{R}^3}(\partial_i E_j)A_j\,\mathrm{d}^3r.$$
   因电场是静电场（$\nabla\times\mathbf{E} = \mathbf{0}$），有 $\partial_i E_j = \partial_j E_i$。再次分部积分并利用库仑规范 $\partial_j A_j = \nabla\cdot\mathbf{A} = 0$：
   $$-\int_{\mathbb{R}^3}(\partial_j E_i)A_j\,\mathrm{d}^3r = +\int_{\mathbb{R}^3} E_i(\partial_j A_j)\,\mathrm{d}^3r = 0.$$
2. 第二项分部积分并代入 Gauss 定理 $\partial_j E_j = 4\pi\rho$：
   $$-\int_{\mathbb{R}^3} E_j\partial_j A_i\,\mathrm{d}^3r = +\int_{\mathbb{R}^3}(\partial_j E_j)A_i\,\mathrm{d}^3r = 4\pi\int_{\mathbb{R}^3}\rho(\mathbf{r})A_i(\mathbf{r})\,\mathrm{d}^3r.$$

合并两项并除以 $4\pi c$，即得

$$\mathbf{P}_{\text{em}} = \frac{1}{c}\int_{\mathbb{R}^3}\rho(\mathbf{r})\,\mathbf{A}(\mathbf{r})\,\mathrm{d}^3r.$$

**(a) 规范依赖性**：在一般规范 $\mathbf{A}' = \mathbf{A} + \nabla\chi$ 下，右端多出 $\frac{1}{c}\int \rho\nabla\chi\,\mathrm{d}^3r = -\frac{1}{c}\int (\nabla\rho)\chi\,\mathrm{d}^3r$，一般**不为零**。左端 $\mathbf{P}_{\text{em}}$ 由可观测量 $\mathbf{E},\mathbf{B}$ 定义，本身严格规范不变；之所以能写成 $\frac{1}{c}\int \rho\mathbf{A}\,\mathrm{d}^3r$，是因为库仑规范（加无穷远衰减条件）唯一挑出了矢势的纯横向分量 $\mathbf{A}_\perp$。

**(b) 与正则动量的联系**：当一个点电荷 $q$ 置于稳恒电流产生的磁场中，库仑规范下它的正则动量 $\mathbf{p} = m\mathbf{v} + \frac{q}{c}\mathbf{A}$ 里的“势动量” $\frac{q}{c}\mathbf{A}$ 恰好等于该电荷与外部磁场交叉形成的**静态电磁场动量** $\mathbf{P}_{\text{em}}$。一旦撤去外部电流（$\mathbf{A}\to\mathbf{0}$），感应电场给予电荷的机械冲量正好等于初始的 $\frac{q}{c}\mathbf{A}$——这正是正文第 5 节 Feynman 圆盘中势角动量 $\frac{q}{c}(\mathbf{r}\times\mathbf{A})_z$ 的平移版本。

</details>

## 参考

- David J. Griffiths, *Introduction to Electrodynamics* (4th ed.), Ch. 8（Conservation Laws：§8.1 电荷与能量，§8.2 动量与 Maxwell 应力张量，Example 8.4 同轴圆筒角动量；注意 Griffiths 使用 SI 制，换算见附录[第 16 章](16-units-conversion-appendix.md)）。
- J. D. Jackson, *Classical Electrodynamics* (3rd ed.), §6.7–§6.9（Poynting 定理与复数表示、场动量与 Maxwell 应力张量的高斯制严格推导）。
- L. D. Landau & E. M. Lifshitz, *The Classical Theory of Fields* (Vol. 2), §31–§33（直接从作用量与四维能动张量 $T^{\mu\nu}$ 导出 Poynting 矢量与 Maxwell 应力张量）。
- Richard P. Feynman, *The Feynman Lectures on Physics*, Vol. II, §17-4, §27-4–§27-6（Feynman 圆盘佯谬与场的能流、动量流直觉）。
- 本仓库相关笔记：上游[第 6 章（电磁感应与位移电流）](06-induction-displacement-current.md)、[理论力学第 6 章（Noether 定理）](../../classical-mechanics/docs/06-noether-theorem.md)；下游[第 8 章（电磁波）](08-electromagnetic-waves.md)、[第 12 章（协变电动力学）](12-covariant-electrodynamics.md)、[QFT 书协变电磁学](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)。
