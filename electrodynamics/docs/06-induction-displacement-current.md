# 电磁感应与位移电流：Maxwell 方程组的闭合与含时规范势

> **路线图位置**：第 2 部分（Maxwell 方程组）· 第 6 章  
> **前置知识**：[第 1 章（库仑定律与电场）](01-coulomb-law-electric-field.md)、[第 3 章（多极展开与电介质）](03-multipole-expansion-dielectrics.md)、[第 4 章（静磁场）](04-magnetostatics.md)、矢量微积分（Stokes 定理、Gauss 散度定理与 Helmholtz 分解）。  
> **学习目标**：理解动生电动势与感生电动势如何在磁通量定律中统一，并体会这一等价性背后指向狭义相对论的深层伏笔；掌握微分形式 Faraday 定律、互感与自感（Neumann 公式）及磁场能量 $W_B = \frac{1}{8\pi}\int B^2\,\mathrm{d}^3r$ 的严格导出；看清静磁 Ampère 定律与含时连续性方程的尖锐矛盾及 Maxwell 位移电流补丁的唯一性；完整掌握真空与介质中的高斯制 Maxwell 方程组；熟练使用含时电磁势、局域规范变换，以及 Lorenz 规范与 Coulomb 规范下的波动方程。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。

## 1. 一句话总结

**静电与静磁在静态世界里彼此解耦，而在含时世界里，Faraday 感应（变化磁场激发有旋电场）与 Maxwell 位移电流（为挽救电荷守恒而补入的变化电场源）将 $\mathbf{E}$ 与 $\mathbf{B}$ 死死咬合为一套自治闭合的耦合方程组——高斯制 Maxwell 方程组；它不仅直接孕育出以光速 $c$ 传播的电磁波，更通过“动生与感生电动势殊途同归”和含时规范自由度，为狭义相对论与现代规范场论埋下了决定性的种子。**

## 2. 动生电动势、感生电动势与 Faraday 定律

### 2.1 电动势与动生电动势：洛伦兹力驱动

在闭合导电回路 $C$ 中维持持续电流需要某种非保守驱动力。设单位电荷在回路上受到的总力（包含电场力、磁力及化学/机械等非电磁力）为 $\mathbf{f}$，定义沿闭合回路 $C$ 的**电动势**（electromotive force, EMF）为

$$\mathcal{E} \equiv \oint_C \mathbf{f}\cdot\mathrm{d}\mathbf{l}.$$

纯静电场满足 $\nabla\times\mathbf{E}=\mathbf{0}$，其环路积分恒为零，无法单独驱动稳恒电流。现在考虑第一种非静电机制：一条细导线构成的闭合回路 $C(t)$ 以速度 $\mathbf{v}(\mathbf{r},t)$ 在**恒定**磁场 $\mathbf{B}(\mathbf{r})$ 中运动（允许平动、转动乃至形变）。导线内自由电荷在实验室系的总速度为 $\mathbf{u} = \mathbf{v} + \mathbf{v}_{\mathrm{rel}}$，其中 $\mathbf{v}_{\mathrm{rel}}$ 是载流子沿导线切向的漂移速度（$\mathbf{v}_{\mathrm{rel}} \parallel \mathrm{d}\mathbf{l}$）。于是单位电荷所受的洛伦兹磁力沿线元 $\mathrm{d}\mathbf{l}$ 的投影为

$$\frac{1}{c}(\mathbf{u}\times\mathbf{B})\cdot\mathrm{d}\mathbf{l} = \frac{1}{c}(\mathbf{v}\times\mathbf{B})\cdot\mathrm{d}\mathbf{l} + \frac{1}{c}(\mathbf{v}_{\mathrm{rel}}\times\mathbf{B})\cdot\mathrm{d}\mathbf{l} = \frac{1}{c}(\mathbf{v}\times\mathbf{B})\cdot\mathrm{d}\mathbf{l},$$

第二项因 $\mathbf{v}_{\mathrm{rel}}\times\mathbf{B} \perp \mathrm{d}\mathbf{l}$ 严格为零。由此定义**动生电动势**（motional EMF）：

$$\mathcal{E}_{\mathrm{mot}} = \frac{1}{c}\oint_{C(t)} (\mathbf{v}\times\mathbf{B})\cdot\mathrm{d}\mathbf{l}.$$

将它与穿过回路的磁通量 $\Phi_B(t) \equiv \int_{S(t)} \mathbf{B}\cdot\mathrm{d}\mathbf{a}$ 联系起来。考察无穷小时间 $\mathrm{d}t$ 内回路从 $C(t)$ 移至 $C(t+\mathrm{d}t)$：底面 $S(t)$（取与 $C(t)$ 右手定则相反的内法向 $-\mathrm{d}\mathbf{a}$）、顶面 $S(t+\mathrm{d}t)$（外法向 $+\mathrm{d}\mathbf{a}$）与回路扫过的侧面带共同构成一个封闭曲面。侧面带的向外有向面元为 $\mathrm{d}\mathbf{a}_{\mathrm{side}} = \mathrm{d}\mathbf{l}\times(\mathbf{v}\,\mathrm{d}t)$（读者可用右手定则对正向闭合回路沿法向平移核对方向）。由于静磁场严格无散（$\nabla\cdot\mathbf{B}=0$），穿过整个封闭曲面的净磁通量为零：

$$\Phi_B(t+\mathrm{d}t) - \Phi_B(t) + \oint_{C(t)} \mathbf{B}\cdot\bigl(\mathrm{d}\mathbf{l}\times\mathbf{v}\,\mathrm{d}t\bigr) = 0.$$

利用标量三重积轮换性质 $\mathbf{B}\cdot(\mathrm{d}\mathbf{l}\times\mathbf{v}) = -\mathbf{v}\cdot(\mathrm{d}\mathbf{l}\times\mathbf{B}) = -(\mathbf{v}\times\mathbf{B})\cdot\mathrm{d}\mathbf{l}$，除以 $\mathrm{d}t$ 即得恒定磁场中运动回路的**磁通量法则**：

$$\mathcal{E}_{\mathrm{mot}} = \frac{1}{c}\oint_{C(t)} (\mathbf{v}\times\mathbf{B})\cdot\mathrm{d}\mathbf{l} = -\frac{1}{c}\frac{\mathrm{d}\Phi_B}{\mathrm{d}t}.$$

> **力学澄清：磁场不做功，动生电动势的能量从何而来？**  
> 洛伦兹磁力 $\mathbf{F}_B = \frac{q}{c}(\mathbf{v} + \mathbf{v}_{\mathrm{rel}})\times\mathbf{B}$ 对载流子的总功率恒为零：
> $$\mathbf{F}_B\cdot\mathbf{u} = \frac{q}{c}\bigl[(\mathbf{v}\times\mathbf{B})\cdot\mathbf{v}_{\mathrm{rel}} + (\mathbf{v}_{\mathrm{rel}}\times\mathbf{B})\cdot\mathbf{v}\bigr] = 0.$$
> 关键在于两项一正一负、精确抵消：第一项 $\frac{q}{c}(\mathbf{v}\times\mathbf{B})\cdot\mathbf{v}_{\mathrm{rel}} \gt 0$ 推动电流做正功；第二项 $\frac{q}{c}(\mathbf{v}_{\mathrm{rel}}\times\mathbf{B})\cdot\mathbf{v} \lt 0$ 则是垂直于导线的安培阻力。为了维持导线以速度 $\mathbf{v}$ 匀速前进，外部机械装置必须施加外力 $\mathbf{F}_{\mathrm{ext}}$ 平衡该安培阻力，其做功功率恰为 $+\frac{q}{c}(\mathbf{v}\times\mathbf{B})\cdot\mathbf{v}_{\mathrm{rel}}$。磁场就像无摩擦的齿轮，本身不提供能量，只把外力的机械功精准转运给电路。

### 2.2 感生电动势与 Faraday 定律的微分形式

现在换一个实验情景：让导电回路 $C$ 在实验室系中**完全静止**（$\mathbf{v}=\mathbf{0}$），但令磁场随时间变化（$\partial\mathbf{B}/\partial t \neq \mathbf{0}$）。此时导线内静止电荷速度为零，洛伦兹磁力根本不存在。然而 Faraday（1831）的实验表明，回路中依然产生了电动势，且其数值满足完全相同的公式：

$$\mathcal{E}_{\mathrm{ind}} = -\frac{1}{c}\frac{\mathrm{d}\Phi_B}{\mathrm{d}t} = -\frac{1}{c}\int_S \frac{\partial\mathbf{B}}{\partial t}\cdot\mathrm{d}\mathbf{a}.$$

既然静止电荷只能感受到电场力，这个实验事实迫使我们承认一条全新的物理规律：**随时间变化的磁场会在空间中激发一个非保守的感应电场 $\mathbf{E}$**，使得 $\mathcal{E}_{\mathrm{ind}} = \oint_C \mathbf{E}\cdot\mathrm{d}\mathbf{l}$。对任意静止闭合回路 $C$ 及其张成的曲面 $S$ 应用 Stokes 定理：

$$\int_S (\nabla\times\mathbf{E})\cdot\mathrm{d}\mathbf{a} = -\frac{1}{c}\int_S \frac{\partial\mathbf{B}}{\partial t}\cdot\mathrm{d}\mathbf{a}.$$

因为曲面 $S$ 完全任意（甚至空间中不需要真的放一根金属导线！），被积函数必须逐点相等，由此得到微分形式的 **Faraday 电磁感应定律**：

$$\boxed{\;\nabla\times\mathbf{E} = -\frac{1}{c}\frac{\partial\mathbf{B}}{\partial t}.\;}$$

该方程立刻把静电学的无旋约束 $\nabla\times\mathbf{E}=\mathbf{0}$ 推广到含时情形。公式中的负号对应 **Lenz 定律**：感应电流激发的次级磁场总是反抗引起它的磁通量变化（若为正号，微小扰动就会自我放大导致能量无中生有地爆炸）。同时可检验它与无磁单极方程的自洽性：两边取散度得 $0 = \nabla\cdot(\nabla\times\mathbf{E}) = -\frac{1}{c}\frac{\partial}{\partial t}(\nabla\cdot\mathbf{B})$，表明只要初始时刻 $\nabla\cdot\mathbf{B}=0$，Faraday 定律就自动在一切时刻护送无磁单极条件成立。

### 2.3 一般情形的统一与狭义相对论的伏笔

当回路 $C(t)$ 既以速度 $\mathbf{v}$ 运动、空间磁场又显含时间 $\mathbf{B}(\mathbf{r},t)$ 时，磁通量的全时间导数由两部分叠加而成：一部分来自曲面内每一点的局域时间变化 $\partial_t\mathbf{B}$，另一部分来自边界扫过磁感线（与第 2.1 节的几何论证相同，仅需在时刻 $t$ 冻结 $\mathbf{B}$）：

$$\frac{\mathrm{d}\Phi_B}{\mathrm{d}t} = \int_{S(t)} \frac{\partial\mathbf{B}}{\partial t}\cdot\mathrm{d}\mathbf{a} - \oint_{C(t)} (\mathbf{v}\times\mathbf{B})\cdot\mathrm{d}\mathbf{l}.$$

将 Faraday 定律 $\frac{\partial\mathbf{B}}{\partial t} = -c\nabla\times\mathbf{E}$ 代入第一项并应用 Stokes 定理，动生与感生两项竟然严丝合缝地合并为同一个统一的**磁通量定律**：

$$\boxed{\;\mathcal{E} = \oint_{C(t)} \left(\mathbf{E} + \frac{\mathbf{v}}{c}\times\mathbf{B}\right)\cdot\mathrm{d}\mathbf{l} = -\frac{1}{c}\frac{\mathrm{d}\Phi_B}{\mathrm{d}t}.\;}$$

须注意磁通量定律有一个隐含的几何前提：积分路径必须是**随同一批物质线元连续演化的单一细丝回路**。在 Faraday 圆盘或滑动触点跳跃切换路径的装置中，“回路”并非固定物质线，直接对某一瞬时闭合路径求 $\mathrm{d}\Phi_B/\mathrm{d}t$ 容易出错，必须回归最根本的局域洛伦兹力积分 $\oint \left(\mathbf{E}+\frac{\mathbf{v}}{c}\times\mathbf{B}\right)\cdot\mathrm{d}\mathbf{l}$。

更深远的问题隐藏在两个特例的对比之中：

- **情形 A**：磁铁静止，线圈以速度 $\mathbf{v}$ 靠近——无电场（$\mathbf{E}=\mathbf{0}$），电动势完全由磁力 $\frac{1}{c}\mathbf{v}\times\mathbf{B}$ 贡献；
- **情形 B**：线圈静止，磁铁以速度 $-\mathbf{v}$ 靠近——载流子静止、磁力为零，电动势完全由变化磁场激发的感应电场 $\mathbf{E}$ 贡献。

两套微观物理机制在旧理论中看似风马牛不相及，最终却给出了**一模一样**的电动势 $-\frac{1}{c}\frac{\mathrm{d}\Phi_B}{\mathrm{d}t}$，且实验结果只取决于磁铁与线圈的相对速度！这种“理论描述极不对称、物理现象却完全对称”的深刻裂痕，正是 Einstein 在 1905 年狭义相对论开山之作第一段直指的核心矛盾。本书第 10–12 章将揭示谜底：电场 $\mathbf{E}$ 与磁场 $\mathbf{B}$ 并非各自独立的物理实体，而是同一个四维反对称电磁场张量 $F_{\mu\nu}$ 在不同惯性参考系下的分量——从一个参考系切换到另一个参考系，纯磁场就会按洛伦兹变换转出感应电场，动生与感生本质上是**同一件事的两种视角**。

## 3. 电感、Neumann 公式与磁场能量

### 3.1 互感、自感与 Neumann 公式

考虑两个静止的刚性闭合细导线回路 $C_1$ 与 $C_2$，载有缓变（准静态）电流 $I_1$ 与 $I_2$。在准静态近似下，回路 $C_1$ 在空间激发的磁场仍由 Biot–Savart 定律给出，其在 Coulomb 规范下的磁矢势为（第 4 章）：

$$\mathbf{A}_1(\mathbf{r}_2) = \frac{I_1}{c}\oint_{C_1} \frac{\mathrm{d}\mathbf{l}_1}{\lvert\mathbf{r}_2 - \mathbf{r}_1\rvert}.$$

穿过回路 $C_2$ 的磁通量 $\Phi_{21}$ 可借助 Stokes 定理直接化为沿 $C_2$ 的矢势环路积分：

$$\Phi_{21} = \int_{S_2} (\nabla\times\mathbf{A}_1)\cdot\mathrm{d}\mathbf{a}_2 = \oint_{C_2} \mathbf{A}_1(\mathbf{r}_2)\cdot\mathrm{d}\mathbf{l}_2 = \frac{I_1}{c}\oint_{C_1}\oint_{C_2} \frac{\mathrm{d}\mathbf{l}_1\cdot\mathrm{d}\mathbf{l}_2}{\lvert\mathbf{r}_1 - \mathbf{r}_2\rvert}.$$

磁通量与电流 $I_1$ 成正比。在高斯制下，为使电路感应电动势公式保持简洁形式 $\mathcal{E}_2 = -\frac{1}{c}\frac{\mathrm{d}\Phi_{21}}{\mathrm{d}t} = -M_{21}\frac{\mathrm{d}I_1}{\mathrm{d}t}$，定义**互感系数**（mutual inductance）$M_{21}$ 满足 $\Phi_{21} \equiv c M_{21} I_1$（量纲为 $\mathrm{s}^2/\mathrm{cm}$，即静亨 $\mathrm{statH}$；部分教材如 Landau & Lifshitz 卷 8 则将几何因子 $c^2 M_{21}$ 直接记为互感，其量纲为长度 $\mathrm{cm}$，此时电动势带 $1/c^2$ 因子）。由此立即得到著名的 **Neumann 公式**：

$$\boxed{\;M_{12} = M_{21} = \frac{1}{c^2}\oint_{C_1}\oint_{C_2} \frac{\mathrm{d}\mathbf{l}_1\cdot\mathrm{d}\mathbf{l}_2}{\lvert\mathbf{r}_1 - \mathbf{r}_2\rvert}.\;}$$

Neumann 公式揭示了两个非平凡的性质：其一，互感完全由两回路的相对几何形状决定，与电流大小无关；其二，被积函数关于脚标 $1 \leftrightarrow 2$ 严格对称，故**互易定理 $M_{12} = M_{21}$ 自动成立**——无论两个线圈形状多么怪异不对称，给线圈 1 通 $1\;\text{单位电流}$ 在线圈 2 中产生的磁通量，永远等于给线圈 2 通 $1\;\text{单位电流}$ 在线圈 1 中产生的磁通量。

同样，单一回路的电流 $I$ 自身产生的磁场穿过本回路的磁通量 $\Phi = c L I$ 定义了**自感系数**（self-inductance）$L$，相应的**自感反电动势**为

$$\mathcal{E}_{\mathrm{self}} = -\frac{1}{c}\frac{\mathrm{d}\Phi}{\mathrm{d}t} = -L\frac{\mathrm{d}I}{\mathrm{d}t}.$$

自感扮演了电路中“电磁惯性”的角色，类比于牛顿力学中的质量 $m$。需要注意，若把细导线 Neumann 公式硬套到自身（$C_1 = C_2$），被积函数在 $\mathbf{r}_1 \to \mathbf{r}_2$ 处会出现对数紫外发散——物理上真实导线必有有限截面，计算自感（特别是含导线内部磁场的内自感）时必须采用体电流分布与磁场能量法。

### 3.2 磁场能量的严格导出

静磁场本身不对电荷做功，那么储存在磁场中的能量究竟来自哪里？答案由 Faraday 定律揭晓：**来自建立电流的过程中，电源克服感应反电动势所做的功**。

先看单回路情形：将电流从 $0$ 缓慢增至 $I$，为克服自感反电动势 $\mathcal{E}_{\mathrm{self}} = -L\frac{\mathrm{d}I'}{\mathrm{d}t}$，外部电源在 $\mathrm{d}t$ 内必须做功 $\mathrm{d}W_B = -I'\mathcal{E}_{\mathrm{self}}\,\mathrm{d}t = L I'\,\mathrm{d}I'$，积分得 $W_B = \frac{1}{2}L I^2 = \frac{1}{2c}I\Phi$。

为了不依赖理想细导线模型，我们对任意局域化的连续体电流分布 $\mathbf{J}(\mathbf{r},t)$ 做严格推导。在准静态建立过程中（忽略位移电流与电磁辐射），外电源驱动电流克服感应电场 $\mathbf{E}_{\mathrm{ind}}$ 所需的单位时间做功为

$$\frac{\mathrm{d}W_B}{\mathrm{d}t} = -\int_V \mathbf{J}\cdot\mathbf{E}_{\mathrm{ind}}\,\mathrm{d}^3r.$$

利用准静态 Ampère 定律 $\mathbf{J} = \frac{c}{4\pi}\nabla\times\mathbf{B}$ 消去源电流，再应用矢量恒等式 $\nabla\cdot(\mathbf{E}_{\mathrm{ind}}\times\mathbf{B}) = \mathbf{B}\cdot(\nabla\times\mathbf{E}_{\mathrm{ind}}) - \mathbf{E}_{\mathrm{ind}}\cdot(\nabla\times\mathbf{B})$：

$$-\mathbf{J}\cdot\mathbf{E}_{\mathrm{ind}} = -\frac{c}{4\pi}\mathbf{E}_{\mathrm{ind}}\cdot(\nabla\times\mathbf{B}) = \frac{c}{4\pi}\nabla\cdot(\mathbf{E}_{\mathrm{ind}}\times\mathbf{B}) - \frac{c}{4\pi}\mathbf{B}\cdot(\nabla\times\mathbf{E}_{\mathrm{ind}}).$$

将 Faraday 定律 $\nabla\times\mathbf{E}_{\mathrm{ind}} = -\frac{1}{c}\frac{\partial\mathbf{B}}{\partial t}$ 代入右端第二项，并对全空间体积分（第一项用 Gauss 散度定理化为边界面积分）：

$$\frac{\mathrm{d}W_B}{\mathrm{d}t} = \frac{1}{4\pi}\int_V \mathbf{B}\cdot\frac{\partial\mathbf{B}}{\partial t}\,\mathrm{d}^3r + \frac{c}{4\pi}\oint_{\partial V} (\mathbf{E}_{\mathrm{ind}}\times\mathbf{B})\cdot\mathrm{d}\mathbf{a}.$$

对空间局域的准静态电流分布，在距离 $r \to \infty$ 处磁偶极场按 $B \sim 1/r^3$ 衰减、感应电场按 $E_{\mathrm{ind}} \sim \partial_t A \sim 1/r^2$ 衰减，而边界球面面积按 $r^2$ 增长，因此边界面积分以 $1/r^3 \to 0$ 迅速消失（顺便一提，这一边界面项 $\frac{c}{4\pi}\mathbf{E}\times\mathbf{B}$ 正是第 7 章将系统剖析的 Poynting 电磁能流矢量！）。留下的体积分就是全空间磁能的变化率 $\delta W_B = \frac{1}{4\pi}\int \mathbf{B}\cdot\delta\mathbf{B}\,\mathrm{d}^3r$。

从零场积分到终态磁场 $\mathbf{B}(\mathbf{r})$，即得真空中的**磁场能量**与**磁场能量密度**：

$$\boxed{\;W_B = \frac{1}{8\pi}\int_{\mathbb{R}^3} B^2\,\mathrm{d}^3r, \qquad u_B = \frac{B^2}{8\pi}.\;}$$

也可以把上式改写回源电流与矢势的表达式：利用 $\mathbf{B}=\nabla\times\mathbf{A}$ 与 $\nabla\cdot(\mathbf{A}\times\mathbf{B}) = B^2 - \mathbf{A}\cdot(\nabla\times\mathbf{B})$，丢弃在无穷远处按 $1/r^3$ 消失的边界面积分并代回 $\nabla\times\mathbf{B} = \frac{4\pi}{c}\mathbf{J}$，立得

$$W_B = \frac{1}{8\pi}\int_{\mathbb{R}^3} \mathbf{A}\cdot(\nabla\times\mathbf{B})\,\mathrm{d}^3r = \frac{1}{2c}\int \mathbf{J}\cdot\mathbf{A}\,\mathrm{d}^3r.$$

对一组 $N$ 个线电流回路，这正是 $W_B = \frac{1}{2}\sum_{i,j} M_{ij} I_i I_j$（其中 $M_{ii} = L_i$）。若空间存在线性磁介质（$\mathbf{B}=\mu\mathbf{H}$），只需在推导中将 $\mathbf{J}$ 换为自由电流 $\mathbf{J}_f = \frac{c}{4\pi}\nabla\times\mathbf{H}$，完全同法给出 $\delta W_B = \frac{1}{4\pi}\int \mathbf{H}\cdot\delta\mathbf{B}\,\mathrm{d}^3r$，积分得线性介质中的磁能密度 $u_B = \frac{1}{8\pi}\mathbf{H}\cdot\mathbf{B}$。

与第 1 章的静电能公式对照，高斯制下的对称美展露无遗：

$$u_E = \frac{E^2}{8\pi} \quad (\text{介质中 }\frac{\mathbf{E}\cdot\mathbf{D}}{8\pi}), \qquad u_B = \frac{B^2}{8\pi} \quad (\text{介质中 }\frac{\mathbf{B}\cdot\mathbf{H}}{8\pi}).$$

## 4. Ampère 定律的危机与 Maxwell 位移电流

### 4.1 数学危机：散度矛盾与电荷守恒

截至第 2 节，我们已经手握四条电磁场微分方程：

$$\nabla\cdot\mathbf{E} = 4\pi\rho, \qquad \nabla\cdot\mathbf{B} = 0, \qquad \nabla\times\mathbf{E} = -\frac{1}{c}\frac{\partial\mathbf{B}}{\partial t}, \qquad \nabla\times\mathbf{B} \stackrel{?}{=} \frac{4\pi}{c}\mathbf{J}.$$

前三条在含时情况下都高度自洽，唯独第四条（从静磁学沿袭下来的 Ampère 定律）藏着一颗致命炸弹。对第四条方程两边取散度：

$$0 \equiv \nabla\cdot(\nabla\times\mathbf{B}) = \frac{4\pi}{c}\nabla\cdot\mathbf{J} \implies \nabla\cdot\mathbf{J} = 0.$$

然而，电荷局域守恒的**连续性方程**（continuity equation）指出：

$$\frac{\partial\rho}{\partial t} + \nabla\cdot\mathbf{J} = 0 \implies \nabla\cdot\mathbf{J} = -\frac{\partial\rho}{\partial t}.$$

只要空间中任何一点的电荷密度随时间变化（$\partial\rho/\partial t \neq 0$），静磁 Ampère 定律就迫使一个非零量等于零！这不是实验精度的微小偏差，而是**纯数学上的不可解矛盾**。

### 4.2 物理危机：充电电容器的 Ampère 环路佯谬

这一数学矛盾在物理上表现为著名的**充电电容器佯谬**。考虑一个由两块平行金属板构成的电容器，细长直导线以恒定电流 $I$ 对其充电。在左极板外侧的导线周围取一个圆周 Ampère 环路 $C$。根据 Stokes 定理，环路积分 $\oint_C \mathbf{B}\cdot\mathrm{d}\mathbf{l}$ 应当等于穿过**任意**以 $C$ 为边界的曲面 $S$ 的旋度通量，而不应依赖曲面 $S$ 的具体挑法。现在挑选两个共边界曲面：

1. **平展圆盘 $S_1$**：直接截断导线，穿过的传导电流 $I_{\mathrm{enc}} = I$，于是旧 Ampère 定律预言 $\oint_C \mathbf{B}\cdot\mathrm{d}\mathbf{l} = \frac{4\pi}{c}I$；
2. **鼓袋曲面 $S_2$**：绕过左极板，穿过两极板之间的真空气隙。气隙中没有任何传导电荷流过（$I_{\mathrm{enc}} = 0$），于是旧 Ampère 定律预言 $\oint_C \mathbf{B}\cdot\mathrm{d}\mathbf{l} = 0$！

同一个线积分给出了两个截然不同的答案。症结十分清楚：在极板处，传导电流戛然而止，电荷不断堆积，稳恒条件 $\nabla\cdot\mathbf{J}=0$ 被彻底打破。

### 4.3 唯一补丁：Maxwell 位移电流

Maxwell（1861–1865）看出了修复这一矛盾的绝妙路径：既然 $\nabla\cdot\mathbf{J} = -\frac{\partial\rho}{\partial t}$，而 Gauss 定理又把电荷密度与电场散度直接挂钩（$\rho = \frac{1}{4\pi}\nabla\cdot\mathbf{E}$），不妨把 $\rho$ 替换掉：

$$\nabla\cdot\mathbf{J} = -\frac{\partial}{\partial t}\left(\frac{1}{4\pi}\nabla\cdot\mathbf{E}\right) = -\nabla\cdot\left(\frac{1}{4\pi}\frac{\partial\mathbf{E}}{\partial t}\right) \implies \nabla\cdot\left(\mathbf{J} + \frac{1}{4\pi}\frac{\partial\mathbf{E}}{\partial t}\right) = 0.$$

看括号里的组合！尽管真实传导电流 $\mathbf{J}$ 在含时过程中不再无散，但只要给它补上 $\mathbf{J}_D \equiv \frac{1}{4\pi}\frac{\partial\mathbf{E}}{\partial t}$，总电流 $\mathbf{J} + \mathbf{J}_D$ 就在一切含时过程中**恒满足无散条件**！Maxwell 把新添项称为**位移电流密度**（displacement current density），并将静磁 Ampère 定律修正为 **Ampère–Maxwell 定律**：

$$\boxed{\;\nabla\times\mathbf{B} = \frac{4\pi}{c}\mathbf{J} + \frac{1}{c}\frac{\partial\mathbf{E}}{\partial t}, \qquad \oint_C \mathbf{B}\cdot\mathrm{d}\mathbf{l} = \frac{4\pi}{c}I_{\mathrm{enc}} + \frac{1}{c}\frac{\mathrm{d}\Phi_E}{\mathrm{d}t}.\;}$$

立刻拿充电电容器检验这个补丁：设极板面积为 $A$、电荷为 $Q(t)$，忽略边缘效应时极板间均匀电场为 $E = 4\pi\sigma = \frac{4\pi Q(t)}{A}$。穿过鼓袋面 $S_2$ 的电通量 $\Phi_E = E A = 4\pi Q(t)$，于是其位移电流项为

$$\frac{1}{c}\frac{\mathrm{d}\Phi_E}{\mathrm{d}t} = \frac{4\pi}{c}\frac{\mathrm{d}Q}{\mathrm{d}t} = \frac{4\pi}{c}I,$$

与平展圆盘 $S_1$ 的传导电流项分毫不差！在极板处终止的传导电流线，在真空气隙中无缝衔接为位移电流线，总电流线重新处处闭合。

> **关于“唯一性”与名称澄清**  
> 1. **为何补丁是唯一的？** 单从散度恒等式出发，原则上还可以在右端附加任意无散矢量 $\nabla\times\mathbf{F}$。但要求方程在稳恒极限退化回静磁 Ampère 定律、关于场保持线性且只含一阶导数、满足三维旋转与空间反演对称性（更深层地，满足第 12 章的洛伦兹协变性），$\frac{1}{c}\partial_t\mathbf{E}$ 是唯一无额外自由参数的补丁。最终的物理仲裁来自实验：该项预言电磁扰动以速度 $c$ 在真空中自行传播，1887 年 Hertz 产生并探测到电磁波，一锤定音。  
> 2. **真空中并无电荷在“位移”**：Maxwell 当年受机械以太模型启发才起名“位移电流”。在现代场论观点下，真空中根本没有东西在发生机械位移——位移电流的物理实质极其干净：**变化的电场本身就是有旋磁场的源**，与 Faraday 定律（变化的磁场是有旋电场的源）形成完美镜像。

## 5. 完整的 Maxwell 方程组（真空与介质）

### 5.1 真空（微观）Maxwell 方程组

补上最后一块拼图后，高斯制下的完整真空 **Maxwell 方程组**正式闭合：

$$\boxed{\;\begin{aligned}
\nabla\cdot\mathbf{E} &= 4\pi\rho, & \qquad \nabla\times\mathbf{E} + \frac{1}{c}\frac{\partial\mathbf{B}}{\partial t} &= \mathbf{0}, \\
\nabla\cdot\mathbf{B} &= 0, & \qquad \nabla\times\mathbf{B} - \frac{1}{c}\frac{\partial\mathbf{E}}{\partial t} &= \frac{4\pi}{c}\mathbf{J}.
\end{aligned}\;}$$

配以决定场如何反作用于带电物质的洛伦兹力定律 $\mathbf{F} = q\left(\mathbf{E} + \frac{\mathbf{v}}{c}\times\mathbf{B}\right)$，整个经典电动力学的动力学体系就此完备。方程组展现出令人惊叹的数学结构：

1. **电荷守恒的自动内嵌**：对 Ampère–Maxwell 定律取散度并代入 Gauss 定律，直接推出 $\partial_t\rho + \nabla\cdot\mathbf{J} = 0$。电荷守恒不再是外加假设，而是 Maxwell 方程组的数学推论。
2. **电磁对偶性**：在无源真空区（$\rho=0,\ \mathbf{J}=\mathbf{0}$），方程组在离散替换 $\mathbf{E}\to\mathbf{B},\ \mathbf{B}\to -\mathbf{E}$（更一般地，连续对偶旋转 $\mathbf{E}+i\mathbf{B} \to e^{i\theta}(\mathbf{E}+i\mathbf{B})$）下严格不变。高斯制让 $\mathbf{E}$ 与 $\mathbf{B}$ 同量纲、系数全对称，把这一对称性毫无遮掩地呈现出来。
3. **光即电磁波的闪电预告**：在无源真空区，对 Faraday 定律取旋度并代入 Ampère–Maxwell 定律，利用 $\nabla\times(\nabla\times\mathbf{E}) = \nabla(\nabla\cdot\mathbf{E}) - \nabla^2\mathbf{E} = -\nabla^2\mathbf{E}$，立刻得到三维波动方程（对 $\mathbf{B}$ 同理）：
   $$\left(\nabla^2 - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right)\mathbf{E} = \mathbf{0}, \qquad \left(\nabla^2 - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right)\mathbf{B} = \mathbf{0}.$$
   原本仅作为静电与静磁单位换算常数的 $c$，竟然就是真空中电磁波的传播速度——且实验测值与光速吻合，光学从此并入电动力学（详见第 8 章）。

### 5.2 介质中的宏观 Maxwell 方程组

在宏观物质内部，为了避免追踪阿伏伽德罗常数级别的微观束缚电荷与分子电流，需要将总源 $(\rho, \mathbf{J})$ 拆分为自由源与束缚源。第 3 章与第 4 章已经建立了静态束缚源与电极化强度 $\mathbf{P}$、磁化强度 $\mathbf{M}$ 的关系：

$$\rho_b = -\nabla\cdot\mathbf{P}, \qquad \mathbf{J}_m = c\nabla\times\mathbf{M}.$$

在含时情形下，还会出现一个新成员：**极化电流**（polarization current）$\mathbf{J}_p$。当极化强度 $\mathbf{P}(\mathbf{r},t)$ 随时间变化时，束缚正负电荷的相对位移随之改变，构成宏观净电荷流动。考虑垂直于 $\mathbf{P}$ 的单位面积元，时间 $\mathrm{d}t$ 内因极化增强 $\mathrm{d}\mathbf{P}$ 而穿过该面的束缚电荷量恰为 $\mathrm{d}\mathbf{P}\cdot\mathrm{d}\mathbf{a}$，故极化电流密度为

$$\mathbf{J}_p = \frac{\partial\mathbf{P}}{\partial t}.$$

立刻检查束缚电荷守恒：$\frac{\partial\rho_b}{\partial t} + \nabla\cdot(\mathbf{J}_p + \mathbf{J}_m) = -\nabla\cdot\frac{\partial\mathbf{P}}{\partial t} + \nabla\cdot\frac{\partial\mathbf{P}}{\partial t} + c\nabla\cdot(\nabla\times\mathbf{M}) \equiv 0$，自动严格满足！于是总源分解为

$$\rho = \rho_f - \nabla\cdot\mathbf{P}, \qquad \mathbf{J} = \mathbf{J}_f + \frac{\partial\mathbf{P}}{\partial t} + c\nabla\times\mathbf{M}.$$

代入微观 Maxwell 方程的两条含源方程，将 $\mathbf{P}$ 与 $\mathbf{M}$ 项移至左边并沿用第 3、4 章定义的宏观辅助场 $\mathbf{D} \equiv \mathbf{E} + 4\pi\mathbf{P}$ 与 $\mathbf{H} \equiv \mathbf{B} - 4\pi\mathbf{M}$：

$$\nabla\cdot(\mathbf{E} + 4\pi\mathbf{P}) = 4\pi\rho_f, \qquad \nabla\times(\mathbf{B} - 4\pi\mathbf{M}) - \frac{1}{c}\frac{\partial}{\partial t}(\mathbf{E} + 4\pi\mathbf{P}) = \frac{4\pi}{c}\mathbf{J}_f.$$

由此得到高斯制下的**宏观 Maxwell 方程组**：

$$\boxed{\;\begin{aligned}
\nabla\cdot\mathbf{D} &= 4\pi\rho_f, & \qquad \nabla\times\mathbf{E} + \frac{1}{c}\frac{\partial\mathbf{B}}{\partial t} &= \mathbf{0}, \\
\nabla\cdot\mathbf{B} &= 0, & \qquad \nabla\times\mathbf{H} - \frac{1}{c}\frac{\partial\mathbf{D}}{\partial t} &= \frac{4\pi}{c}\mathbf{J}_f.
\end{aligned}\;}$$

对跨越两种介质分界面（法向量 $\hat{\mathbf{n}}$ 从介质 2 指向介质 1，界面载有自由面电荷 $\sigma_f$ 与自由面电流 $\mathbf{K}_f$）的无限扁高斯盒与无限狭长 Stokes 环路积分，只要 $\partial_t\mathbf{B}$ 与 $\partial_t\mathbf{D}$ 保持有限，厚度趋零时时间导数项的面积分便趋于零。因此**含时电磁场的界面边界条件与静场完全同形**：

| 对应方程 | 跨越介质分界面的边界条件（$\hat{\mathbf{n}}$ 由介质 2 指向介质 1） | 物理含义 |
| :--- | :--- | :--- |
| $\nabla\cdot\mathbf{D} = 4\pi\rho_f$ | $\hat{\mathbf{n}}\cdot(\mathbf{D}_1 - \mathbf{D}_2) = 4\pi\sigma_f$ | $\mathbf{D}$ 的法向分量由自由面电荷跃变 |
| $\nabla\cdot\mathbf{B} = 0$ | $\hat{\mathbf{n}}\cdot(\mathbf{B}_1 - \mathbf{B}_2) = 0$ | $\mathbf{B}$ 的法向分量处处连续 |
| $\nabla\times\mathbf{E} + \frac{1}{c}\partial_t\mathbf{B} = \mathbf{0}$ | $\hat{\mathbf{n}}\times(\mathbf{E}_1 - \mathbf{E}_2) = \mathbf{0}$ | $\mathbf{E}$ 的切向分量处处连续 |
| $\nabla\times\mathbf{H} - \frac{1}{c}\partial_t\mathbf{D} = \frac{4\pi}{c}\mathbf{J}_f$ | $\hat{\mathbf{n}}\times(\mathbf{H}_1 - \mathbf{H}_2) = \frac{4\pi}{c}\mathbf{K}_f$ | $\mathbf{H}$ 的切向分量由自由面电流跃变 |

须谨记：宏观方程组仅含 6 个独立矢量分量演化方程，却涉及 $\mathbf{E},\mathbf{B},\mathbf{D},\mathbf{H}$ 四个矢量场，因此必须补充反映材料微观响应的**本构关系**（例如各向同性线性非色散介质中 $\mathbf{D}=\varepsilon\mathbf{E},\ \mathbf{B}=\mu\mathbf{H},\ \mathbf{J}_f=\sigma\mathbf{E}$）才能闭合求解。

## 6. 含时电磁势、规范变换与波动方程

### 6.1 含时标势 $\phi$ 与矢势 $\mathbf{A}$

Maxwell 方程组包含四条耦合的一阶偏微分方程，利用电磁势可以把两条无源（齐次）方程自动满足掉，从而将问题大幅化简：

1. 无磁单极方程 $\nabla\cdot\mathbf{B} = 0$ 在单连通空间中充要于存在**磁矢势** $\mathbf{A}(\mathbf{r},t)$，使得 $\mathbf{B} = \nabla\times\mathbf{A}$。
2. 将其代入 Faraday 定律 $\nabla\times\mathbf{E} + \frac{1}{c}\frac{\partial\mathbf{B}}{\partial t} = \mathbf{0}$，交换空间与时间求导次序，得
   $$\nabla\times\left(\mathbf{E} + \frac{1}{c}\frac{\partial\mathbf{A}}{\partial t}\right) = \mathbf{0}.$$
   括号内的组合场旋度恒为零，因此必可表示为某个**标势** $\phi(\mathbf{r},t)$ 的负梯度：$-\nabla\phi$。

整理得到含时电磁场的势表示：

$$\boxed{\;\mathbf{B} = \nabla\times\mathbf{A}, \qquad \mathbf{E} = -\nabla\phi - \frac{1}{c}\frac{\partial\mathbf{A}}{\partial t}.\;}$$

在静态极限（$\partial_t\mathbf{A}=\mathbf{0}$）下，这组公式退化回第 1 章的 $\mathbf{E}=-\nabla\phi$ 与第 4 章的 $\mathbf{B}=\nabla\times\mathbf{A}$。在含时情形下，$\mathbf{E}$ 由标势梯度与矢势时间导数共同决定，这意味着**标势与矢势不再分属电与磁，而是联手编码完整的电磁场**。

### 6.2 含时局域规范变换

正如第 4 章静磁场中 $\mathbf{A}$ 不唯一一样，含时势 $(\phi,\mathbf{A})$ 同样存在巨大的冗余自由度。若对任意时空光滑标量函数 $\Lambda(\mathbf{r},t)$ 做变换 $\mathbf{A}' = \mathbf{A} + \nabla\Lambda$，磁场保持不变（$\nabla\times\mathbf{A}' = \mathbf{B}$）。但此时电场表达式变为

$$\mathbf{E}' = -\nabla\phi' - \frac{1}{c}\frac{\partial\mathbf{A}'}{\partial t} = -\nabla\left(\phi' + \frac{1}{c}\frac{\partial\Lambda}{\partial t}\right) - \frac{1}{c}\frac{\partial\mathbf{A}}{\partial t}.$$

欲使可观测电场 $\mathbf{E}' = \mathbf{E}$ 保持不变，标势 $\phi$ 必须同步补偿一个时间导数项！由此得到完整的**含时规范变换**（gauge transformation）：

$$\boxed{\;\mathbf{A} \longrightarrow \mathbf{A}' = \mathbf{A} + \nabla\Lambda(\mathbf{r},t), \qquad \phi \longrightarrow \phi' = \phi - \frac{1}{c}\frac{\partial\Lambda(\mathbf{r},t)}{\partial t}.\;}$$

这是一个极其深刻的结构统一：静电学里看似平庸的“全局常数平移” $\phi \to \phi + C$ 与静磁学里的空间冗余 $\mathbf{A} \to \mathbf{A} + \nabla\Lambda(\mathbf{r})$，在含时电动力学中合体为统一的时空局域 $U(1)$ 规范变换。第 12 章将把 $(\phi, \mathbf{A})$ 拼成四维规范势 $A^\mu$，使这一变换紧凑地写作四维梯度；而在量子力学（Aharonov–Bohm 效应）与 QFT 书中，这种规范冗余更将跃升为支配所有基本相互作用的**规范原理**。

### 6.3 势的动力学方程与两大规范选择

将势表示代入剩下的两条含源（非齐次）Maxwell 方程：

1. 代入 Gauss 定律 $\nabla\cdot\mathbf{E} = 4\pi\rho$，得
   $$\nabla^2\phi + \frac{1}{c}\frac{\partial}{\partial t}(\nabla\cdot\mathbf{A}) = -4\pi\rho.$$

2. 代入 Ampère–Maxwell 定律 $\nabla\times\mathbf{B} - \frac{1}{c}\frac{\partial\mathbf{E}}{\partial t} = \frac{4\pi}{c}\mathbf{J}$，利用 $\nabla\times(\nabla\times\mathbf{A}) = \nabla(\nabla\cdot\mathbf{A}) - \nabla^2\mathbf{A}$，整理得
   $$\left(\nabla^2\mathbf{A} - \frac{1}{c^2}\frac{\partial^2\mathbf{A}}{\partial t^2}\right) - \nabla\left(\nabla\cdot\mathbf{A} + \frac{1}{c}\frac{\partial\phi}{\partial t}\right) = -\frac{4\pi}{c}\mathbf{J}.$$

这两个方程目前相互耦合，颇为棘手；但我们手握一个任意函数 $\Lambda(\mathbf{r},t)$ 的规范自由度，恰可借机对 $(\phi,\mathbf{A})$ 施加一个附加约束（**规范固定**）来拆解耦合。电动力学中最常用的两种规范如下：

#### 1. Lorenz 规范（对称非齐次波动方程）

观察矢势方程中被梯度包裹的组合，最自然的简化莫过于令它直接为零——这就是 **Lorenz 规范条件**（以丹麦物理学家 Ludvig Lorenz 命名，勿与 Hendrik Lorentz 混淆）：

$$\boxed{\;\nabla\cdot\mathbf{A} + \frac{1}{c}\frac{\partial\phi}{\partial t} = 0.\;}$$

它总能实现吗？假设初始势 $(\phi,\mathbf{A})$ 不满足该条件，做规范变换后要求 $\nabla\cdot\mathbf{A}' + \frac{1}{c}\partial_t\phi' = 0$，只需 $\Lambda$ 满足非齐次波动方程

$$\left(\nabla^2 - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right)\Lambda = -\left(\nabla\cdot\mathbf{A} + \frac{1}{c}\frac{\partial\phi}{\partial t}\right).$$

该方程总存在解，因此 Lorenz 规范恒可达成；同时任何满足齐次波动方程 $\left(\nabla^2 - \frac{1}{c^2}\partial_t^2\right)\Lambda = 0$ 的函数仍构成**剩余规范自由度**。

把 $\nabla\cdot\mathbf{A} = -\frac{1}{c}\partial_t\phi$ 同时代入上述两条含源方程，耦合瞬间彻底消解，$\phi$ 与 $\mathbf{A}$ 满足一组完全解耦、高度对称的**非齐次波动方程**：

$$\boxed{\;\left(\nabla^2 - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right)\phi = -4\pi\rho, \qquad \left(\nabla^2 - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right)\mathbf{A} = -\frac{4\pi}{c}\mathbf{J}.\;}$$

Lorenz 规范的核心威力在于：**标势与矢势处于完全平等的地位**，都严格以光速 $c$ 响应各自的局域源，且规范条件本身在洛伦兹变换下保持不变（四维散度 $\partial_\mu A^\mu = 0$）。它是第 12 章协变电动力学与第 14 章推迟势求解的天然舞台。

#### 2. Coulomb 规范（瞬时标势与横向矢势）

另一种经典选择是沿用静磁学的 **Coulomb 规范**（又称横规范或辐射规范）：

$$\boxed{\;\nabla\cdot\mathbf{A} = 0.\;}$$

代入两条含源方程：标势方程立刻退化为不含时间导数的**瞬时 Poisson 方程**：

$$\nabla^2\phi(\mathbf{r},t) = -4\pi\rho(\mathbf{r},t) \implies \phi(\mathbf{r},t) = \int \frac{\rho(\mathbf{r}',t)}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3r'.$$

而矢势方程写作

$$\left(\nabla^2 - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right)\mathbf{A} = -\frac{4\pi}{c}\mathbf{J} + \frac{1}{c}\nabla\frac{\partial\phi}{\partial t}.$$

右端看起来仍含 $\phi$，其实它恰好剥离出了电流的纯横向部分！按 Helmholtz 分解将任意局域电流分为无旋纵部与无散横部：$\mathbf{J} = \mathbf{J}_\parallel + \mathbf{J}_\perp$（$\nabla\times\mathbf{J}_\parallel = \mathbf{0},\ \nabla\cdot\mathbf{J}_\perp = 0$）。考察矢量 $\mathbf{W} \equiv \mathbf{J}_\parallel - \frac{1}{4\pi}\nabla\frac{\partial\phi}{\partial t}$：它的旋度显然恒为零，而它的散度为

$$\nabla\cdot\mathbf{W} = \nabla\cdot\mathbf{J} - \frac{1}{4\pi}\nabla^2\frac{\partial\phi}{\partial t} = \nabla\cdot\mathbf{J} + \frac{\partial\rho}{\partial t} = 0.$$

在无穷远处趋于零且散度、旋度皆为零的矢量场必恒为零，从而严格证得 $\mathbf{J}_\parallel = \frac{1}{4\pi}\nabla\frac{\partial\phi}{\partial t}$！于是 Coulomb 规范下的矢势方程干净地化为

$$\boxed{\;\left(\nabla^2 - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right)\mathbf{A} = -\frac{4\pi}{c}\mathbf{J}_\perp.\;}$$

> **因果律警示：Coulomb 规范的“瞬时标势”违反相对论吗？**  
> 在 Coulomb 规范下，远方电荷刚一移动，$\phi(\mathbf{r},t)$ 就似乎瞬时改变，仿佛超光速传递了信号。但这纯粹是**非物理规范自由度的假象**！注意 $\mathbf{J}_\perp = \mathbf{J} - \mathbf{J}_\parallel$ 是空间非局域的（哪怕在无源处，$\mathbf{J}_\parallel = \frac{1}{4\pi}\nabla\partial_t\phi$ 也不为零，故 $\mathbf{J}_\perp = -\mathbf{J}_\parallel \neq \mathbf{0}$）。因此 $-\frac{1}{c}\partial_t\mathbf{A}$ 中也隐含了一个瞬时纵分量，在合成物理可观测量 $\mathbf{E} = -\nabla\phi - \frac{1}{c}\partial_t\mathbf{A}$ 时，它把 $-\nabla\phi$ 的超光速瞬时效应**精确抵消**，净电磁场严格服从光锥因果律。

下表总结两大规范的对照：

| 维度 | Lorenz 规范 | Coulomb（辐射）规范 |
| :--- | :--- | :--- |
| 规范条件 | $\nabla\cdot\mathbf{A} + \frac{1}{c}\partial_t\phi = 0$ | $\nabla\cdot\mathbf{A} = 0$ |
| 标势方程 | $\left(\nabla^2 - \frac{1}{c^2}\partial_t^2\right)\phi = -4\pi\rho$ | $\nabla^2\phi = -4\pi\rho$（瞬时库仑势） |
| 矢势方程 | $\left(\nabla^2 - \frac{1}{c^2}\partial_t^2\right)\mathbf{A} = -\frac{4\pi}{c}\mathbf{J}$ | $\left(\nabla^2 - \frac{1}{c^2}\partial_t^2\right)\mathbf{A} = -\frac{4\pi}{c}\mathbf{J}_\perp$ |
| 相对论协变性 | 显式洛伦兹协变 | 破坏显式协变性（依赖特定惯性系的同时面） |
| 典型优势场景 | 辐射与推迟势（第 14 章）、协变场论（第 12 章） | 原子物理、凝聚态低速近似、无源自由场正则量子化（仅剩两横向偏振） |

## 小结

本章完成了经典电动力学从静态拼图到动态闭合的决定性跨越：

1. **Faraday 感应**：动生电动势（洛伦兹力）与感生电动势（变化磁场激发的有旋电场 $\nabla\times\mathbf{E} = -\frac{1}{c}\partial_t\mathbf{B}$）统一为磁通量定律 $\mathcal{E} = -\frac{1}{c}\frac{\mathrm{d}\Phi_B}{\mathrm{d}t}$；二者的形式统一与机制割裂直指第 10 章的狭义相对论革命。
2. **电感与磁能**：由磁通量与 Neumann 公式定义互感与自感，通过对抗反电动势做功严格导出磁场能量 $W_B = \frac{1}{2c}\int\mathbf{J}\cdot\mathbf{A}\,\mathrm{d}^3r = \frac{1}{8\pi}\int B^2\,\mathrm{d}^3r$。
3. **位移电流与方程闭合**：静磁 Ampère 定律与含时连续性方程矛盾；引入位移电流 $\mathbf{J}_D = \frac{1}{4\pi}\partial_t\mathbf{E}$ 给出唯一局域补丁，完整闭合了真空与介质（含极化电流 $\mathbf{J}_p=\partial_t\mathbf{P}$）中的高斯制 Maxwell 方程组。
4. **含时规范势**：用 $\mathbf{B}=\nabla\times\mathbf{A}$、$\mathbf{E}=-\nabla\phi-\frac{1}{c}\partial_t\mathbf{A}$ 自动解出齐次方程，暴露时空局域规范变换；Lorenz 规范给出对称的非齐次波动方程，Coulomb 规范则清晰分离出瞬时库仑势与横向辐射场。

**通向下游的接口**：手握闭合的 Maxwell 方程组，第 7 章将立即导出电磁场的局域能量、动量与角动量守恒律（Poynting 矢量与 Maxwell 应力张量）；第 8 章求解无源与介质中的波动方程，全面展开电磁波理论；第 10–12 章回归本章埋下的“动生/感生统一”与“光速 $c$ 独立于参考系”两条线索，走入狭义相对论与四维协变电动力学；第 14 章则在 Lorenz 规范下求得推迟势，解锁运动电荷的辐射场。

## 自检问题

**1.** **Faraday 圆盘（单极发电机）**：一块半径为 $a$ 的均匀导体圆盘置于垂直盘面的均匀恒定磁场 $\mathbf{B}=B_0\hat{\mathbf{z}}$ 中，绕过圆心的 $z$ 轴以恒定角速度 $\omega$ 逆时针转动。两只静止滑动电刷分别接触圆心和边缘，并通过静止外电路（总电阻为 $R$，忽略圆盘自身电阻）相连。  
(a) 用局域洛伦兹力计算圆盘产生的动生电动势 $\mathcal{E}$ 与外电路稳恒电流 $I$；  
(b) 计算磁场对圆盘中径向电流施加的阻力矩 $\tau_B$，验证维持匀速转动所需外力矩做功功率 $\tau_{\mathrm{ext}}\omega$ 严格等于电路焦耳热功率 $I^2 R$；  
(c) 简要说明为何直接对“静止外电路加圆盘某条固定半径”套用 $\mathrm{d}\Phi_B/\mathrm{d}t$ 会看似得出零电动势，问题出在哪里？

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在柱坐标 $(s,\varphi,z)$ 下，圆盘上距圆心 $s$ 处质点的线速度为 $\mathbf{v} = \omega s\hat{\boldsymbol{\varphi}}$。单位电荷受到的动生有效场为

$$\mathbf{f}_{\mathrm{mot}} = \frac{1}{c}\mathbf{v}\times\mathbf{B} = \frac{1}{c}(\omega s\hat{\boldsymbol{\varphi}})\times(B_0\hat{\mathbf{z}}) = \frac{\omega B_0 s}{c}\hat{\mathbf{s}}.$$

静止外电路部分 $\mathbf{v}=\mathbf{0}$ 无贡献，因此电动势等于沿圆盘径向从圆心 $s=0$ 积到边缘 $s=a$ 的线积分：

$$\mathcal{E} = \int_0^a \frac{\omega B_0 s}{c}\,\mathrm{d}s = \frac{\omega B_0 a^2}{2c}.$$

由欧姆定律，外电路中流过的稳恒电流（从边缘经外电阻回到圆心，故圆盘内电流沿径向向外）为

$$I = \frac{\mathcal{E}}{R} = \frac{\omega B_0 a^2}{2cR}.$$

**(b)** 圆盘内总径向电流为 $I$（无论沿圆周如何分布，穿过半径 $s$ 圆周的总径向电流恒为 $I$）。取圆环微元 $\mathrm{d}s$，其中所有径向电流元合计为 $I\,\mathrm{d}s\,\hat{\mathbf{s}}$，受到的安培磁力为

$$\mathrm{d}\mathbf{F}_B = \frac{1}{c}(I\,\mathrm{d}s\,\hat{\mathbf{s}})\times(B_0\hat{\mathbf{z}}) = -\frac{I B_0}{c}\mathrm{d}s\,\hat{\boldsymbol{\varphi}},$$

方向与圆盘转动方向相反，形成阻碍转动的阻力矩：

$$\boldsymbol{\tau}_B = \int_0^a (s\hat{\mathbf{s}})\times\mathrm{d}\mathbf{F}_B = -\frac{I B_0}{c}\hat{\mathbf{z}}\int_0^a s\,\mathrm{d}s = -\frac{I B_0 a^2}{2c}\hat{\mathbf{z}}.$$

为保持圆盘匀速转动，外力矩必须满足 $\tau_{\mathrm{ext}} = \lvert\boldsymbol{\tau}_B\rvert = \frac{I B_0 a^2}{2c}$。外力矩的机械功率为

$$P_{\mathrm{ext}} = \tau_{\mathrm{ext}}\omega = I\cdot\frac{\omega B_0 a^2}{2c} = I\mathcal{E} = I^2 R.$$

这再次验证了第 2.1 节的结论：磁场不做净功，它只将外力矩的机械功率无损地转化为电路中的焦耳热功率。

**(c)** 如果把“闭合回路”取为几何位置固定不动的“外导线 + 电刷连线半径”，磁场恒定且该几何闭合线不动，穿过它的磁通量确实恒定（$\mathrm{d}\Phi_B/\mathrm{d}t = 0$）。但磁通量法则 $\mathcal{E}=-\frac{1}{c}\frac{\mathrm{d}\Phi_B}{\mathrm{d}t}$ 的推导前提是**积分曲线随同一批实体导体质点一起运动**。在 Faraday 圆盘中，电刷不断切向滑过新的金属半径，几何回路并不跟踪同一批导体质点；若真的跟踪圆盘内某一条实体半径在 $\mathrm{d}t$ 内转过角度 $\omega\,\mathrm{d}t$ 所扫过的扇形面积 $\mathrm{d}A = \frac{1}{2}a^2\omega\,\mathrm{d}t$，其切割磁通率恰为 $\frac{1}{c}\frac{B_0\,\mathrm{d}A}{\mathrm{d}t} = \frac{\omega B_0 a^2}{2c}$，与洛伦兹力结果完全一致。$\square$

</details>

**2.** **同轴电缆的自感（含内自感）**：一根很长的同轴电缆由半径为 $a$ 的实心圆柱内导体与半径为 $b$（$b \gt a$）的极薄圆柱壳外导体构成。内导体通有均匀分布于其整个横截面上的稳恒电流 $I$，外导体壳通有反向回流 $-I$。  
(a) 用 Ampère 定律求出空间各处（$s \lt a$、$a \lt s \lt b$、$s \gt b$）的磁场 $\mathbf{B}(s)$；  
(b) 利用磁场能量公式 $W_B = \frac{1}{8\pi}\int B^2\,\mathrm{d}^3r$ 与 $W_B = \frac{1}{2}L I^2$，严格导出单位长度总自感 $L/\ell$；  
(c) 如果直接按“两导体间磁通量 $\Phi_{\mathrm{ext}}$ 除以 $cI$”计算，结果少了哪一项？为什么？

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由柱对称性，磁场只有方位角分量 $\mathbf{B} = B(s)\hat{\boldsymbol{\varphi}}$。取半径为 $s$ 的同轴圆周应用 Ampère 定律 $2\pi s B(s) = \frac{4\pi}{c}I_{\mathrm{enc}}(s)$：

- 当 $s \lt a$ 时，内导体电流均匀分布，$I_{\mathrm{enc}}(s) = I\frac{s^2}{a^2}$，故
  $$B(s) = \frac{2 I s}{c a^2}.$$

- 当 $a \lt s \lt b$ 时，$I_{\mathrm{enc}}(s) = I$，故
  $$B(s) = \frac{2 I}{c s}.$$

- 当 $s \gt b$ 时，内外电流抵消，$I_{\mathrm{enc}}(s) = 0$，故 $B(s) = 0$。

**(b)** 取电缆长度 $\ell$，在全空间积分磁场能量密度 $u_B = B^2/(8\pi)$（体积元 $\mathrm{d}^3r = 2\pi s\,\mathrm{d}s\,\ell$）：

$$W_B = \frac{1}{8\pi}\int_0^a \left(\frac{2Is}{ca^2}\right)^2 2\pi s\ell\,\mathrm{d}s + \frac{1}{8\pi}\int_a^b \left(\frac{2I}{cs}\right)^2 2\pi s\ell\,\mathrm{d}s.$$

分别计算两项积分：

$$W_{\mathrm{in}} = \frac{I^2\ell}{c^2 a^4}\int_0^a s^3\,\mathrm{d}s = \frac{I^2\ell}{4 c^2}, \qquad W_{\mathrm{out}} = \frac{I^2\ell}{c^2}\int_a^b \frac{\mathrm{d}s}{s} = \frac{I^2\ell}{c^2}\ln\frac{b}{a}.$$

总磁能为

$$W_B = W_{\mathrm{in}} + W_{\mathrm{out}} = \frac{1}{2}\left[\frac{\ell}{c^2}\left(\frac{1}{2} + 2\ln\frac{b}{a}\right)\right]I^2.$$

对照 $W_B = \frac{1}{2}L I^2$，得单位长度总自感（高斯制）：

$$\frac{L}{\ell} = \frac{1}{c^2}\left(\frac{1}{2} + 2\ln\frac{b}{a}\right).$$

**(c)** 若仅计算内外导体之间（$a \lt s \lt b$）长 $\ell$ 矩形截面的磁通量：

$$\Phi_{\mathrm{ext}} = \int_a^b \frac{2I}{cs}\ell\,\mathrm{d}s = \frac{2I\ell}{c}\ln\frac{b}{a} \implies \frac{L_{\mathrm{ext}}}{\ell} = \frac{\Phi_{\mathrm{ext}}}{c I\ell} = \frac{2}{c^2}\ln\frac{b}{a}.$$

它恰好漏掉了常数项 $\frac{1}{2c^2}$（即**内自感**，而且惊人地与内导体半径 $a$ 无关！）。原因是内导体并非几何线而是有限截面体电流，内部 $s \lt a$ 区域的磁通量只链环了部分电流（半径 $s$ 以内的那一份 $I s^2/a^2$），不同半径处的电流丝所交链的磁通量各不相同。此时“单一磁通量 $\Phi$”概念不再良定，必须用能量法 $W_B = \frac{1}{8\pi}\int B^2\,\mathrm{d}^3r$（等价于按电流份额加权的平均磁链）才能严格计入内自感。$\square$

</details>

**3.** **充电平行板电容器的位移电流、磁场与电介质效应**：两块半径为 $a$、间距为 $d$（$d \ll a$，忽略边缘效应）的圆形平行金属板构成电容器，通过沿中心对称轴（$z$ 轴）连接的长直细导线以恒定电流 $I$ 充电。  
(a) 设极板间为真空，利用 Ampère–Maxwell 定律求极板间距轴线 $s \lt a$ 处的磁场 $\mathbf{B}(s)$，并验证在极板边缘 $s = a$ 处与外部无限长直导线磁场平滑衔接；  
(b) 计算穿过极板间完整圆面（$s \le a$）的总位移电流，检验其等于传导电流 $I$；  
(c) 若极板间充满相对介电常数为 $\varepsilon$ 的均匀线性各向同性电介质，仍保持外部充电电流 $I$ 不变，极板间的 $\mathbf{E}$、$\mathbf{D}$、极化电流密度 $\mathbf{J}_p$ 与磁场 $\mathbf{B}$ 分别变为多少？

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在忽略边缘效应的准静态近似下，极板电荷 $Q(t) = I t$ 均匀分布在半径 $a$ 的圆面上，面电荷密度 $\sigma(t) = Q(t)/(\pi a^2)$，极板间真空电场均匀沿 $\hat{\mathbf{z}}$ 方向：

$$\mathbf{E}(t) = 4\pi\sigma(t)\hat{\mathbf{z}} = \frac{4 Q(t)}{a^2}\hat{\mathbf{z}} \implies \frac{\partial\mathbf{E}}{\partial t} = \frac{4 I}{a^2}\hat{\mathbf{z}}.$$

由轴对称性，极板间磁场沿方位角方向 $\mathbf{B}(s) = B(s)\hat{\boldsymbol{\varphi}}$。取极板间半径为 $s$（$s \lt a$）的同轴圆周为 Ampère 环路，圆面内无传导电流，由积分形式 Ampère–Maxwell 定律：

$$2\pi s B(s) = \frac{1}{c}\int_{s' \lt s} \frac{\partial\mathbf{E}}{\partial t}\cdot\mathrm{d}\mathbf{a} = \frac{1}{c}\cdot\frac{4 I}{a^2}\cdot\pi s^2 = \frac{4\pi I s^2}{c a^2}.$$

解得极板间磁场：

$$\mathbf{B}(s) = \frac{2 I s}{c a^2}\hat{\boldsymbol{\varphi}} \qquad (s \lt a).$$

当 $s \to a$ 时，$B(a) = \frac{2I}{ca}$，与外部无限长直导线在距轴 $a$ 处产生的静磁场完全一致，在 $s \gt a$ 区域由于整个截面位移电流已达 $I$，磁场变为 $\mathbf{B}(s) = \frac{2I}{cs}\hat{\boldsymbol{\varphi}}$，二者在 $s=a$ 处连续衔接。

**(b)** 真空位移电流密度为 $\mathbf{J}_D = \frac{1}{4\pi}\frac{\partial\mathbf{E}}{\partial t} = \frac{I}{\pi a^2}\hat{\mathbf{z}}$，对整个极板圆面积分得总位移电流：

$$I_D = \int_{s \le a} \mathbf{J}_D\cdot\mathrm{d}\mathbf{a} = \frac{I}{\pi a^2}\cdot\pi a^2 = I,$$

与导线传导电流精确相等。

**(c)** 填入相对介电常数为 $\varepsilon$ 的线性电介质并保持充电电流 $I$ 不变时，极板上的自由面电荷仍为 $\sigma_f(t) = Q(t)/(\pi a^2)$。由宏观 Gauss 定律 $\nabla\cdot\mathbf{D} = 4\pi\rho_f$ 得：

$$\mathbf{D}(t) = 4\pi\sigma_f(t)\hat{\mathbf{z}} = \frac{4 Q(t)}{a^2}\hat{\mathbf{z}} \quad (\text{保持不变})。$$

由本构关系 $\mathbf{D} = \varepsilon\mathbf{E}$ 与 $\mathbf{P} = \frac{\varepsilon-1}{4\pi}\mathbf{E} = \frac{\varepsilon-1}{4\pi\varepsilon}\mathbf{D}$，电场缩小为原来的 $1/\varepsilon$，而介质中出现非零极化电流：

$$\mathbf{E}(t) = \frac{4 Q(t)}{\varepsilon a^2}\hat{\mathbf{z}}, \qquad \mathbf{J}_p = \frac{\partial\mathbf{P}}{\partial t} = \frac{\varepsilon - 1}{\varepsilon}\frac{I}{\pi a^2}\hat{\mathbf{z}}.$$

求磁场 $\mathbf{B}$（非磁介质 $\mathbf{H}=\mathbf{B}$）可直接用宏观 Ampère–Maxwell 定律 $\nabla\times\mathbf{H} = \frac{4\pi}{c}\mathbf{J}_f + \frac{1}{c}\frac{\partial\mathbf{D}}{\partial t}$：极板间 $\mathbf{J}_f=\mathbf{0}$，而 $\partial_t\mathbf{D} = \frac{4I}{a^2}\hat{\mathbf{z}}$ 与真空时的 $\partial_t\mathbf{E}$ 完全相同！从微观视角看，真空气隙项 $\frac{1}{4\pi}\partial_t\mathbf{E} = \frac{1}{\varepsilon}\frac{I}{\pi a^2}\hat{\mathbf{z}}$ 虽然减小为 $1/\varepsilon$，但加上极化电流 $\mathbf{J}_p = \frac{\varepsilon-1}{\varepsilon}\frac{I}{\pi a^2}\hat{\mathbf{z}}$ 后总和恰好恢复为 $\frac{I}{\pi a^2}\hat{\mathbf{z}}$。因此**极板间磁场 $\mathbf{B}(s) = \frac{2Is}{ca^2}\hat{\boldsymbol{\varphi}}$ 保持完全不变**。$\square$

</details>

**4.** **含时规范变换与单色平面波的剩余规范自由度**：在真空无源区，某单色电磁波由势 $\phi(\mathbf{r},t) = 0$、$\mathbf{A}(\mathbf{r},t) = A_0\cos(kz - \omega t)\hat{\mathbf{x}}$ 描述，其中常数 $k, \omega \gt 0$ 满足色散关系 $\omega = ck$。  
(a) 验证该势同时满足 Lorenz 规范与 Coulomb 规范，并求出它所描述的电场 $\mathbf{E}$ 与磁场 $\mathbf{B}$；  
(b) 选取规范函数 $\Lambda(\mathbf{r},t) = \Lambda_0\sin(kz - \omega t)$（$\Lambda_0$ 为实常数），验证它满足齐次波动方程 $\left(\nabla^2 - \frac{1}{c^2}\partial_t^2\right)\Lambda = 0$，并写出变换后的新势 $(\phi', \mathbf{A}')$；  
(c) 检验 $(\phi', \mathbf{A}')$ 仍满足 Lorenz 规范（但已破坏 Coulomb 规范），并直接计算新势给出的 $\mathbf{E}'$ 与 $\mathbf{B}'$，验证其与原场完全相同。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 因为 $\mathbf{A}$ 沿 $\hat{\mathbf{x}}$ 方向且仅依赖 $z$ 与 $t$，故

$$\nabla\cdot\mathbf{A} = \frac{\partial A_x}{\partial x} = 0, \qquad \frac{1}{c}\frac{\partial\phi}{\partial t} = 0.$$

于是 $\nabla\cdot\mathbf{A} = 0$（Coulomb 规范）与 $\nabla\cdot\mathbf{A} + \frac{1}{c}\partial_t\phi = 0$（Lorenz 规范）同时成立。计算对应的物理电磁场：

$$\mathbf{E} = -\nabla\phi - \frac{1}{c}\frac{\partial\mathbf{A}}{\partial t} = -\frac{\omega A_0}{c}\sin(kz - \omega t)\hat{\mathbf{x}} = -k A_0\sin(kz - \omega t)\hat{\mathbf{x}},$$

$$\mathbf{B} = \nabla\times\mathbf{A} = \frac{\partial A_x}{\partial z}\hat{\mathbf{y}} = -k A_0\sin(kz - \omega t)\hat{\mathbf{y}}.$$

可见 $\mathbf{E}\perp\mathbf{B}\perp\hat{\mathbf{z}}$ 且 $\lvert\mathbf{E}\rvert = \lvert\mathbf{B}\rvert$，这是一列沿 $+z$ 方向传播的横电磁平面波。

**(b)** 计算规范函数 $\Lambda(\mathbf{r},t) = \Lambda_0\sin(kz - \omega t)$ 的二阶导数：

$$\nabla^2\Lambda = -k^2\Lambda_0\sin(kz - \omega t), \qquad \frac{1}{c^2}\frac{\partial^2\Lambda}{\partial t^2} = -\frac{\omega^2}{c^2}\Lambda_0\sin(kz - \omega t).$$

由 $\omega = ck$ 得 $\left(\nabla^2 - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right)\Lambda = \left(-k^2 + \frac{\omega^2}{c^2}\right)\Lambda = 0$，确为齐次波动方程的解。按含时规范变换公式求新势：

$$\phi' = \phi - \frac{1}{c}\frac{\partial\Lambda}{\partial t} = \frac{\omega}{c}\Lambda_0\cos(kz - \omega t) = k\Lambda_0\cos(kz - \omega t),$$

$$\mathbf{A}' = \mathbf{A} + \nabla\Lambda = A_0\cos(kz - \omega t)\hat{\mathbf{x}} + k\Lambda_0\cos(kz - \omega t)\hat{\mathbf{z}}.$$

**(c)** 检验新势的规范条件：

$$\nabla\cdot\mathbf{A}' = \frac{\partial A'_z}{\partial z} = -k^2\Lambda_0\sin(kz - \omega t) \neq 0,$$

所以 Coulomb 规范已被破坏；但加上标势时间导数项：

$$\frac{1}{c}\frac{\partial\phi'}{\partial t} = \frac{\omega}{c}k\Lambda_0\sin(kz - \omega t) = +k^2\Lambda_0\sin(kz - \omega t) \implies \nabla\cdot\mathbf{A}' + \frac{1}{c}\frac{\partial\phi'}{\partial t} = 0,$$

Lorenz 规范完美保持！最后直接由 $(\phi',\mathbf{A}')$ 核算物理场：

$$\mathbf{E}' = -\nabla\phi' - \frac{1}{c}\frac{\partial\mathbf{A}'}{\partial t} = k^2\Lambda_0\sin(kz-\omega t)\hat{\mathbf{z}} - \frac{\omega}{c}\bigl[A_0\hat{\mathbf{x}} + k\Lambda_0\hat{\mathbf{z}}\bigr]\sin(kz-\omega t) = -k A_0\sin(kz-\omega t)\hat{\mathbf{x}} = \mathbf{E},$$

$$\mathbf{B}' = \nabla\times\mathbf{A}' = \frac{\partial A'_x}{\partial z}\hat{\mathbf{y}} + \nabla\times(A'_z\hat{\mathbf{z}}) = -k A_0\sin(kz-\omega t)\hat{\mathbf{y}} + \mathbf{0} = \mathbf{B}.$$

新势中多出的纵向分量 $\phi'$ 与 $A'_z$ 在计算 $\mathbf{E}'$ 时精确抵消，且不贡献任何磁场，直观展示了自由电磁波中纵向与标量模式只是纯粹的规范冗余。$\square$

</details>

**5.** **球对称含时电流与位移电流的精确抵消（无单极辐射定理）**：设原点为中心、半径为 $R$ 的薄球壳上均匀分布着随时间变化的电荷 $Q(t)$，该电荷由遍布球外空间（$r \gt R$）的严格球对称径向电流 $\mathbf{J}(\mathbf{r},t) = J_r(r,t)\hat{\mathbf{r}}$ 补给（球外体电荷密度 $\rho(r \gt R, t) = 0$）。  
(a) 由连续性方程求出球外区域（$r \gt R$）的径向电流密度 $\mathbf{J}(\mathbf{r},t)$ 与球对称电场 $\mathbf{E}(\mathbf{r},t)$；  
(b) 计算球外位移电流密度 $\mathbf{J}_D = \frac{1}{4\pi}\frac{\partial\mathbf{E}}{\partial t}$，证明 $\mathbf{J} + \mathbf{J}_D \equiv \mathbf{0}$ 处处成立，并由此论证全空间磁场 $\mathbf{B}(\mathbf{r},t) \equiv \mathbf{0}$；  
(c) 结合 Helmholtz 分解说明该球对称电流的横分量 $\mathbf{J}_\perp \equiv \mathbf{0}$，并解释这如何意味着任何严格球对称脉动的电荷分布都不可能向外辐射电磁波（电磁学中的 Birkhoff 式结论）。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在球外区域 $r \gt R$，$\rho = 0$，连续性方程化为

$$\nabla\cdot\mathbf{J} = \frac{1}{r^2}\frac{\partial}{\partial r}\bigl(r^2 J_r(r,t)\bigr) = 0 \implies r^2 J_r(r,t) = f(t).$$

取半径为 $r$（$r \gt R$）的同心球面 $S_r$，由电荷守恒，流出 $S_r$ 的总电流等于球内总电荷 $Q(t)$ 的减少率：

$$\oint_{S_r} \mathbf{J}\cdot\mathrm{d}\mathbf{a} = 4\pi r^2 J_r(r,t) = -\frac{\mathrm{d}Q}{\mathrm{d}t} \implies \mathbf{J}(\mathbf{r},t) = -\frac{\dot{Q}(t)}{4\pi r^2}\hat{\mathbf{r}}.$$

另一方面，由严格球对称性，电场必取径向形式 $\mathbf{E}(\mathbf{r},t) = E_r(r,t)\hat{\mathbf{r}}$。对同心球面 $S_r$ 应用 Gauss 定理（即使在含时情形下，$\nabla\cdot\mathbf{E}=4\pi\rho$ 仍严格成立）：

$$4\pi r^2 E_r(r,t) = 4\pi Q(t) \implies \mathbf{E}(\mathbf{r},t) = \frac{Q(t)}{r^2}\hat{\mathbf{r}} \qquad (r \gt R).$$

**(b)** 直接对球外电场求时间偏导，得位移电流密度：

$$\mathbf{J}_D(\mathbf{r},t) = \frac{1}{4\pi}\frac{\partial\mathbf{E}}{\partial t} = \frac{\dot{Q}(t)}{4\pi r^2}\hat{\mathbf{r}} = -\mathbf{J}(\mathbf{r},t).$$

因此总电流 $\mathbf{J} + \mathbf{J}_D \equiv \mathbf{0}$ 在 $r \gt R$ 处处精确成立！（在球内 $r \lt R$，$\mathbf{J}=\mathbf{0}$ 且 $\mathbf{E}=\mathbf{0}$，同样有 $\mathbf{J}+\mathbf{J}_D = \mathbf{0}$。）代入 Ampère–Maxwell 定律，得全空间 $\nabla\times\mathbf{B} = \mathbf{0}$。结合无磁单极方程 $\nabla\cdot\mathbf{B} = 0$ 以及无穷远处无外加场的边界条件（$\mathbf{B}\to\mathbf{0}$），由 Helmholtz 唯一性定理立得全空间

$$\mathbf{B}(\mathbf{r},t) \equiv \mathbf{0}.$$

（也可以直接从对称性看：径向磁场 $\mathbf{B}=B_r(r,t)\hat{\mathbf{r}}$ 被 $\nabla\cdot\mathbf{B}=0$ 迫使为 $0$，而球面上无法定义处处连续非零的切向矢量场——毛球定理——且球对称系统无优先旋转轴，因而磁场必严格为零。）

**(c)** 球对称径向矢量场 $\mathbf{J}(\mathbf{r},t) = J_r(r,t)\hat{\mathbf{r}}$ 可以写成径向函数的梯度，故其旋度恒为零（$\nabla\times\mathbf{J} = \mathbf{0}$），这说明该电流是**纯纵场**，其无散横向部分严格为零：$\mathbf{J}_\perp \equiv \mathbf{0}$。在 Coulomb 规范下，矢势波动方程 $\left(\nabla^2 - \frac{1}{c^2}\partial_t^2\right)\mathbf{A} = -\frac{4\pi}{c}\mathbf{J}_\perp = \mathbf{0}$ 无任何驱动源，若初始无自由入射波则 $\mathbf{A} \equiv \mathbf{0}$。

由于电磁辐射本质上是横向电磁波（同时需要横向 $\mathbf{E}$ 与非零 $\mathbf{B}$ 以携带 Poynting 能流 $\mathbf{S}=\frac{c}{4\pi}\mathbf{E}\times\mathbf{B}$），$\mathbf{B}\equiv\mathbf{0}$ 与 $\mathbf{J}_\perp\equiv\mathbf{0}$ 严格证明了**不存在电单极辐射**——无论球对称电荷如何剧烈脉动（例如球对称呼吸的带电星体），其外部磁场恒为零、无任何电磁波向外辐射；最低阶的电磁辐射必然从第 15 章的电偶极辐射开始。$\square$

</details>

## 参考

- Griffiths《Introduction to Electrodynamics》（第 4 版）第 7 章（§7.1–7.3：动生与感生电动势、Faraday 定律、电感、磁场能量、位移电流与 Maxwell 方程组）与第 10 章 §10.1（电磁势、规范变换、Coulomb 规范与 Lorenz 规范；注意 Griffiths 使用 SI 制，与本章高斯制换算见附录[第 16 章](16-units-conversion-appendix.md)）。
- Jackson《Classical Electrodynamics》（第 3 版）第 5 章 §5.15–5.17（高斯制 Faraday 定律、准静态磁场能量与电感 Neumann 公式）与第 6 章 §6.1–6.6（Maxwell 位移电流、含时电磁势、规范不变性、Lorenz 与 Coulomb 规范、宏观 Maxwell 方程）。
- Landau & Lifshitz 卷 2《场论》§18（规范不变性）、§26（第一对 Maxwell 方程）、§30（第二对 Maxwell 方程）与卷 8《连续介质电动力学》§33（电感与磁场能量）。
- 本仓库上下游笔记：上游[第 1 章（库仑定律与电场）](01-coulomb-law-electric-field.md)、[第 3 章（多极展开与电介质）](03-multipole-expansion-dielectrics.md)、[第 4 章（静磁场）](04-magnetostatics.md)；附录[第 16 章（单位制对照）](16-units-conversion-appendix.md)；下游通向 QFT 书[协变电磁学](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)与[整体对称与规范对称](../../qft-sm/docs/stage-05-symmetry-group-theory/02-global-vs-gauge-symmetry.md)。
