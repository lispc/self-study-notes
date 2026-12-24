# 狭义相对论运动学：Lorentz 变换、Minkowski 时空与四维矢量

> **路线图位置**：电动力学 · 第 3 部分（狭义相对论）· 第 11 章  
> **前置知识**：[第 10 章：Maxwell 理论与 Galileo 相对性的冲突](10-maxwell-vs-galileo.md)、线性代数（矩阵乘法、双线性型、特征值）  
> **学习目标**：从两条基本公设与时空对称性严格推导 Lorentz 变换、快度与相对论速度合成公式；利用 Minkowski 时空几何阐明钟慢效应、尺缩效应并彻底消解双生子佯谬；建立时空间隔、光锥因果分类与 Minkowski 度规（含与广义相对论号差对照）；掌握四维矢量/张量记号、Lorentz 群条件与 d'Alembert 算符；熟练运用四速度、四动量与质壳关系处理相对论多普勒效应、高能反应阈值与康普顿散射。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。本章**显式保留真空光速 $c$**；度规采用与粒子物理及 [QFT 书](../../qft-sm/README.md)一致的“mostly minus”号差 $\eta_{\mu\nu}=\mathrm{diag}(+1,-1,-1,-1)$，与[广义相对论书](../../general-relativity/docs/01-manifolds-and-tensors.md)号差 $(-,+,+,+)$ 的逐项对照见第 4.2 节。

## 1. 一句话总结

**狭义相对论的实质，是把牛顿力学中彼此割裂的“绝对时间”与“三维欧氏空间”，熔铸为一个配备不定度规 $\mathrm{d}s^2 = c^2\mathrm{d}t^2 - \mathrm{d}\mathbf{x}^2$ 的四维 Minkowski 时空：Lorentz 变换不过是保持光锥不变的四维双曲旋转，钟慢、尺缩与双生子佯谬都是伪欧几何的投影效应，而把物理量改写为四维矢量与张量（如 $x^\mu, u^\mu, p^\mu$），便让相对论运动学与下一章的 Maxwell 方程组一举呈现透明的几何协变性。**

## 2. Lorentz 变换、快度与速度合成

### 2.1 从两条公设与时空对称性推导 Lorentz 变换

设惯性系 $S'$ 相对惯性系 $S$ 沿 $+x$ 轴以恒定速度 $v$ 运动，两系坐标轴平行且在 $t = t' = 0$ 时原点重合。我们从以下公理出发严格推导坐标变换 $(t,x,y,z) \mapsto (t',x',y',z')$：

1. **时空均匀性 $\Rightarrow$ 变换必为线性**：若变换含非线性项，则某时刻某地测得的时钟快慢或尺长将依赖坐标绝对值，违背时空平移不变性。结合原点重合条件，变换是齐次线性映射。
2. **空间各向同性与轴对称性 $\Rightarrow$ 横向坐标不变**：绕 $x$ 轴旋转与镜面反射对称性迫使 $y' = \kappa(v) y$、$z' = \kappa(v) z$，且 $t', x'$ 不依赖 $y, z$。若 $\kappa(v) \neq 1$，由两系等价性与各向同性必有 $\kappa(v) = \kappa(-v)$；又由 $S\to S'\to S$ 往返还原得 $\kappa(v)\kappa(-v)=1$，结合 $v=0$ 时 $\kappa(0)=1$ 与连续性，立得 $\kappa(v)\equiv 1$，即 $y'=y,\; z'=z$。
3. **$S'$ 原点的运动轨迹**：$x'=0$ 对应 $x=vt$，故可设 $x' = \gamma(x - vt)$。类似地，由相对性原理（互换 $S$ 与 $S'$ 并将 $v\to -v$），必有 $x = \gamma(x' + vt')$，且因子 $\gamma = \gamma(\lvert v\rvert) \gt 0$ 仅依赖速率（空间各向同性）。
4. **光速不变原理确定 $\gamma$**：在 $t=t'=0$ 时从原点沿 $+x$ 方向发出一束光，其在两系中的轨迹分别为 $x = ct$ 与 $x' = ct'$。代入上述两式：

$$ct' = \gamma(c - v)t, \qquad ct = \gamma(c + v)t'$$

两式相乘并消去非零的 $c^2 t t'$，立即解出 **Lorentz 因子** $\gamma$（定义无量纲速度 $\beta \equiv v/c$，要求 $\lvert v\rvert \lt c$）：

$$\gamma^2\left(1 - \frac{v^2}{c^2}\right) = 1 \quad \Longrightarrow \quad \boxed{\gamma = \frac{1}{\sqrt{1 - \beta^2}}, \qquad \beta \equiv \frac{v}{c}}$$

将 $x' = \gamma(x - vt)$ 代回 $x = \gamma(x' + vt')$ 解出 $t'$，即得沿 $+x$ 方向的**标准 Lorentz 变换（boost）**：

$$\boxed{\begin{cases} ct' = \gamma(ct - \beta x) \\ x' = \gamma(x - \beta ct) \\ y' = y, \quad z' = z \end{cases}} \qquad \Longleftrightarrow \qquad \begin{cases} ct = \gamma(ct' + \beta x') \\ x = \gamma(x' + \beta ct') \\ y = y', \quad z = z' \end{cases}$$

当 $\beta \ll 1$ 时，$\gamma = 1 + \frac{1}{2}\beta^2 + O(\beta^4)$，变换退化为 Galileo 变换 $x' \approx x - vt$、$t' \approx t$；但在 $x$ 足够大时，时间变换中的交叉项 $-\gamma(v/c^2)x$ 仍不可忽略——它正是同时性相对性的根源。

### 2.2 快度（Rapidity）与双曲旋转

注意到 $\gamma^2 - (\gamma\beta)^2 = 1$，这与双曲恒等式 $\cosh^2\phi - \sinh^2\phi = 1$ 结构完全一致。引入**快度（rapidity）** $\phi \in (-\infty, +\infty)$：

$$\boxed{\tanh\phi \equiv \beta = \frac{v}{c} \quad \Longleftrightarrow \quad \gamma = \cosh\phi, \qquad \gamma\beta = \sinh\phi}$$

此时沿 $x$ 方向的 Lorentz boost 矩阵化为优雅的**双曲旋转**：

$$\begin{pmatrix} ct' \\ x' \end{pmatrix} = \begin{pmatrix} \cosh\phi & -\sinh\phi \\ -\sinh\phi & \cosh\phi \end{pmatrix} \begin{pmatrix} ct \\ x \end{pmatrix}$$

连续做两次共线 boost（$S \xrightarrow{\phi_1} S' \xrightarrow{\phi_2} S''$），只需做矩阵乘法并利用双曲函数和差公式：

$$\begin{pmatrix} \cosh\phi_2 & -\sinh\phi_2 \\ -\sinh\phi_2 & \cosh\phi_2 \end{pmatrix} \begin{pmatrix} \cosh\phi_1 & -\sinh\phi_1 \\ -\sinh\phi_1 & \cosh\phi_1 \end{pmatrix} = \begin{pmatrix} \cosh(\phi_1+\phi_2) & -\sinh(\phi_1+\phi_2) \\ -\sinh(\phi_1+\phi_2) & \cosh(\phi_1+\phi_2) \end{pmatrix}$$

因此**共线 boost 下快度直接线性相加** $\boxed{\phi_3 = \phi_1 + \phi_2}$，正如二维平面绕同一轴的旋转角直接相加。快度把有限区间 $(-c, c)$ 映射到 $(-\infty, +\infty)$，自动保证任意多次有限 boost 的合成速率永远满足 $\lvert\tanh\phi_3\rvert \lt 1$，光速 $c$ 对应 $\phi \to \pm\infty$。

### 2.3 相对论速度合成公式

设一质点在 $S$ 系中的瞬时速度为 $\mathbf{u} = (\mathrm{d}x/\mathrm{d}t, \mathrm{d}y/\mathrm{d}t, \mathrm{d}z/\mathrm{d}t)$。对标准 boost 取微分 $\mathrm{d}t' = \gamma(\mathrm{d}t - \frac{v}{c^2}\mathrm{d}x)$、$\mathrm{d}x' = \gamma(\mathrm{d}x - v\,\mathrm{d}t)$、$\mathrm{d}y' = \mathrm{d}y$、$\mathrm{d}z' = \mathrm{d}z$，分子分母同除以 $\mathrm{d}t$，立得 $S'$ 系中的速度分量：

$$\boxed{u'_x = \frac{u_x - v}{1 - \frac{v u_x}{c^2}}, \qquad u'_y = \frac{u_y}{\gamma\left(1 - \frac{v u_x}{c^2}\right)}, \qquad u'_z = \frac{u_z}{\gamma\left(1 - \frac{v u_x}{c^2}\right)}}$$

逆变换只需将 $v \to -v$。对共线情形（$u_y=u_z=0$），令 $u_x/c = \tanh\phi_u$、$v/c = \tanh\phi_v$，上式正是 $\tanh(\phi_u - \phi_v) = \frac{\tanh\phi_u - \tanh\phi_v}{1 - \tanh\phi_u\tanh\phi_v}$。值得注意的是：(1) 即使 $y, z$ 坐标本身不变，横向速度 $u_y, u_z$ 仍会变换，因为时间间隔 $\mathrm{d}t' \neq \mathrm{d}t$；(2) 若 $\lvert\mathbf{u}\rvert = c$，直接计算可得 $u'^2_x + u'^2_y + u'^2_z = c^2$，任意方向的光速均严格不变。

## 3. 时钟、量杆与双生子佯谬

### 3.1 同时性的相对性、钟慢效应与尺缩效应

一切运动学“反直觉”现象都源于坐标变换的线性混合，必须严格区分**事件间隔**与**测量规程**：

- **同时性的相对性**：若两事件在 $S$ 系同时发生（$\Delta t = 0$）但空间相隔 $\Delta x \neq 0$，则在 $S'$ 系中它们并不同时：$\Delta t' = -\gamma\frac{v}{c^2}\Delta x$。特别地，在 $S$ 系看来，$S'$ 系中一排已按 $S'$ 规程校准的时钟满足 $t' = \gamma(t - vx/c^2)$，同一时刻 $t$ 下位置越靠前（$x$ 越大）的时钟读数 $t'$ 越落后（即“前钟慢于后钟”）。
- **钟慢效应（时间膨胀）**：考察固定在 $S'$ 系某一点的单一时钟（$\Delta x' = 0$），其自身记录的**固有时**间隔为 $\Delta\tau = \Delta t'$。由逆变换 $\Delta t = \gamma(\Delta t' + \frac{v}{c^2}\Delta x')$ 得：

$$\boxed{\Delta t = \gamma\,\Delta\tau \gt \Delta\tau}$$

  运动时钟走得更慢——这是用 $S$ 系中**两个不同地点**的同步时钟与 $S'$ 系的**同一个**时钟比对的结果，已在宇宙线 $\mu$ 子寿命延长与原子钟飞行实验中精确证实。
- **尺缩效应（Lorentz 收缩）**：考察静止在 $S'$ 系中沿 $x'$ 轴放置、固有长度为 $L_0 = x'_2 - x'_1$ 的刚尺。在 $S$ 系中测量其长度，必须在 $S$ 系**同一时刻**（$\Delta t = 0$）同时读取两端位置 $x_1, x_2$。代入 $\Delta x' = \gamma(\Delta x - v\Delta t)$ 得 $L_0 = \gamma L$，即：

$$\boxed{L = \frac{L_0}{\gamma} = L_0\sqrt{1 - \beta^2} \lt L_0}$$

  收缩仅沿相对运动方向发生，横向尺寸保持不变；且双方对称——$S$ 测 $S'$ 的尺变短，$S'$ 测 $S$ 的尺同样变短，并无矛盾，因为两系对“同时读取两端”的定义不同。

### 3.2 双生子佯谬与“直线最长”的几何消解

双胞胎兄妹中，甲留在地球惯性系 $S$，乙乘飞船以高速 $v$ 飞向距地球 $L$ 的恒星后调头返航，最终与甲重逢。重逢时谁更年轻？表面“佯谬”在于：若误以为两人完全对称，甲看乙钟慢、乙看甲钟也慢，似乎互相矛盾。

**根本破绽在于对称性已被破坏**：甲始终处于同一个惯性系（世界线为直线），而乙在恒星处经历了**加速折返**（从去程惯性系 $S'_1$ 切换到了返程惯性系 $S'_2$），加速过程可由飞船内的加速度计绝对探测。从 **Minkowski 时空图**（横轴 $x$，纵轴 $ct$）可以同时从两个视角彻底看清真相：

1. **固有时的“直线最长”定理（逆向三角不等式）**：任意类时世界线 $x^\mu(t) = (ct, \mathbf{x}(t))$ 上时钟记录的总固有时为

$$\boxed{\Delta\tau = \int_{t_A}^{t_B} \sqrt{1 - \frac{\mathbf{v}(t)^2}{c^2}}\,\mathrm{d}t \le t_B - t_A = \Delta\tau_{\text{惯性}}}$$

   等号仅当 $\mathbf{v}(t) \equiv \mathbf{0}$（即连接事件 $A, B$ 的惯性直线世界线）时成立。在欧氏平面里“两点之间直线最短”；由于 Minkowski 度规空间项带负号，在平直时空中**连接两类时事件的所有世界线中，无加速的惯性直线固有时最长**！偏离直线越剧烈（速度越接近 $c$），固有流逝时间越短。因此乙必然比甲年轻，这是不依赖任何坐标系的几何不变量。
2. **乙视角下同时面的跳变**：在 Minkowski 图中，惯性系 $S'$ 的等时线 $ct' = \text{const}$ 满足 $ct = \beta x + \text{const}$，斜率为 $\beta$。乙去程时（速度 $+v$），其同时线向上右倾斜（斜率 $+\beta$）；折返瞬间切换至返程系（速度 $-v$），同时线瞬间翻转为向下右倾斜（斜率 $-\beta$）。尽管去程与返程中乙都观测到甲的时钟比自己慢，但就在折返那一瞬间，乙的“此时此刻”超平面在地球世界线上向前扫过一大段正时间 $\Delta t_{\text{jump}} = \frac{2vL}{c^2}$，把甲多出来的年龄精确补足（定量验证见自检问题 2）。

## 4. 时空间隔、光锥与 Minkowski 度规

### 4.1 时空间隔不变性与因果结构

对任意两个相邻事件，定义**时空间隔平方**（线元）：

$$\boxed{\mathrm{d}s^2 \equiv c^2\mathrm{d}t^2 - \mathrm{d}x^2 - \mathrm{d}y^2 - \mathrm{d}z^2 = c^2\mathrm{d}t^2 - \mathrm{d}\mathbf{x}^2}$$

将标准 Lorentz 变换直接代入即可验算 $c^2\mathrm{d}t'^2 - \mathrm{d}x'^2 = \gamma^2(1-\beta^2)(c^2\mathrm{d}t^2 - \mathrm{d}x^2) = c^2\mathrm{d}t^2 - \mathrm{d}x^2$，结合三维旋转不变性可知 $\mathrm{d}s^2$ 是严格的 **Lorentz 不变量**。根据两事件差 $\Delta s^2 = c^2\Delta t^2 - \Delta\mathbf{x}^2$ 的符号，Minkowski 时空以某参考事件 $O$ 为顶点被光锥 $\Delta s^2 = 0$ 划分为三大绝对不变区域：

| 间隔类型 | 不变量判据（$(+,-,-,-)$） | 物理与因果含义 | 特殊参考系的存在性 |
| :--- | :--- | :--- | :--- |
| **类时（timelike）** | $\Delta s^2 \gt 0$ | $\lvert\Delta\mathbf{x}\rvert \lt c\lvert\Delta t\rvert$；亚光速信号可连接，可存在因果关联；时间顺序 $\mathrm{sgn}(\Delta t)$ 为正时 Lorentz 不变量 | 存在惯性系使两事件发生在**同一地点**（$\Delta\mathbf{x}'=\mathbf{0}$，$\Delta\tau = \sqrt{\Delta s^2}/c$） |
| **类光（null / lightlike）** | $\Delta s^2 = 0$ | $\lvert\Delta\mathbf{x}\rvert = c\lvert\Delta t\rvert$；位于过去或未来**光锥**面上，恰好由真空光信号连接 | 任何惯性系下 $\Delta\mathbf{x}'$ 与 $\Delta t'$ 均非零，且 $\Delta\tau = 0$ |
| **类空（spacelike）** | $\Delta s^2 \lt 0$ | $\lvert\Delta\mathbf{x}\rvert \gt c\lvert\Delta t\rvert$；位于光锥外，任何不超过 $c$ 的信号皆无法连接，**不可能有因果关系** | 存在惯性系使两事件**同时发生**（$\Delta t'=0$，固有距离 $\Delta L = \sqrt{-\Delta s^2}$）；时间先后可被 boost 反转 |

由此可见，光速上限并非可有可无的动力学巧合，而是维护**因果律**的刚性要求：若存在超光速信号（连接类空两事件），总能找到某个惯性系使结果先于原因发生，从而摧毁因果序。

### 4.2 Minkowski 度规与号差对照

记四维坐标为 $x^\mu = (x^0, x^1, x^2, x^3) = (ct, x, y, z)$（希腊指标 $\mu,\nu,\dots \in \{0,1,2,3\}$，拉丁指标 $i,j,\dots \in \{1,2,3\}$）。引入**Minkowski 度规张量**：

$$\eta_{\mu\nu} = \eta^{\mu\nu} = \mathrm{diag}(+1, -1, -1, -1) = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & -1 & 0 & 0 \\ 0 & 0 & -1 & 0 \\ 0 & 0 & 0 & -1 \end{pmatrix}$$

采用**爱因斯坦求和约定**（同一项中一上一下重复出现的哑指标自动对 $0,1,2,3$ 求和），线元紧凑地写为 $\mathrm{d}s^2 = \eta_{\mu\nu}\,\mathrm{d}x^\mu\mathrm{d}x^\nu$。物理文献存在两种等价但符号相反的度规号差：本书与 [QFT 书](../../qft-sm/README.md)用 $(+,-,-,-)$，[广义相对论书](../../general-relativity/docs/01-manifolds-and-tensors.md)（随 Wald/Carroll）用 $(-,+,+,+)$。跨书阅读时请牢记下表对照：

| 物理量或关系 | 本书 / QFT 书 $(+,-,-,-)$ | 广义相对论书 $(-,+,+,+)$ |
| :--- | :--- | :--- |
| 度规 $\eta_{\mu\nu}$ | $\mathrm{diag}(+1,-1,-1,-1)$ | $\mathrm{diag}(-1,+1,+1,+1)$ |
| 时空间隔 $\mathrm{d}s^2$ | $c^2\mathrm{d}t^2 - \mathrm{d}\mathbf{x}^2$ | $-c^2\mathrm{d}t^2 + \mathrm{d}\mathbf{x}^2$ |
| 固有时 $\mathrm{d}\tau^2$ | $+\mathrm{d}s^2/c^2$ | $-\mathrm{d}s^2/c^2$ |
| 类时 / 类空判据 | $\mathrm{d}s^2 \gt 0$ / $\mathrm{d}s^2 \lt 0$ | $\mathrm{d}s^2 \lt 0$ / $\mathrm{d}s^2 \gt 0$ |
| 协变矢量 $A_\mu = \eta_{\mu\nu}A^\nu$ | $(A^0,\; -\mathbf{A})$ | $(-A^0,\; +\mathbf{A})$ |
| 四速度模方 $u^\mu u_\mu$ | $+c^2$ | $-c^2$ |
| 质壳关系 $p^\mu p_\mu$ | $+m^2 c^2$ | $-m^2 c^2$ |
| d'Alembert 算符 $\Box = \partial_\mu\partial^\mu$ | $\frac{1}{c^2}\partial_t^2 - \nabla^2$ | $-\frac{1}{c^2}\partial_t^2 + \nabla^2$ |

## 5. 四维矢量、张量记号与 Lorentz 群

### 5.1 逆变、协变矢量与 Lorentz 群条件

将任意齐次坐标变换写作 $x'^\mu = \Lambda^\mu{}_\nu x^\nu$。要求它保持时空间隔 $\eta_{\mu\nu}\mathrm{d}x'^\mu\mathrm{d}x'^\nu = \eta_{\alpha\beta}\mathrm{d}x^\alpha\mathrm{d}x^\beta$ 对一切 $\mathrm{d}x^\alpha$ 恒成立，立得 **Lorentz 群的定义条件**：

$$\boxed{\eta_{\mu\nu}\Lambda^\mu{}_\alpha\Lambda^\nu{}_\beta = \eta_{\alpha\beta}} \qquad \Longleftrightarrow \qquad \Lambda^T \eta \Lambda = \eta$$

对矩阵方程两边取行列式得 $(\det\Lambda)^2 = 1 \Rightarrow \det\Lambda = \pm 1$；取 $\alpha=\beta=0$ 分量得 $(\Lambda^0{}_0)^2 - \sum_{i=1}^3(\Lambda^i{}_0)^2 = 1 \Rightarrow (\Lambda^0{}_0)^2 \ge 1$，故 $\Lambda^0{}_0 \ge 1$ 或 $\Lambda^0{}_0 \le -1$。全体满足上式的实矩阵构成 $6$ 维**齐次 Lorentz 群** $O(1,3)$（$3$ 个空间旋转 + $3$ 个 boost），它按 $\det\Lambda$ 与 $\mathrm{sgn}(\Lambda^0{}_0)$ 分成四个不连通分支；其中包含单位元的连续分支（$\det\Lambda = +1,\; \Lambda^0{}_0 \ge 1$）称为**固有正时 Lorentz 群** $SO^+(1,3)$，不含空间反演 $P$ 与时间反演 $T$。若再并入 $4$ 个时空平移 $x'^\mu = \Lambda^\mu{}_\nu x^\nu + a^\mu$，即构成 $10$ 维 **Poincaré 群**。

凡在 Lorentz 变换下与坐标微分 $\mathrm{d}x^\mu$ 按同一规律变换的四元组 $A^\mu = (A^0, \mathbf{A})$，称为**逆变四维矢量（contravariant 4-vector）**：

$$A'^\mu = \Lambda^\mu{}_\nu A^\nu$$

用度规张量**降指标**定义对应的**协变四维矢量（covariant 4-vector）**，用逆度规 $\eta^{\mu\nu}$ **升指标**（满足 $\eta^{\mu\rho}\eta_{\rho\nu} = \delta^\mu{}_\nu$）：

$$\boxed{A_\mu \equiv \eta_{\mu\nu}A^\nu = (A^0, -\mathbf{A}), \qquad A^\mu = \eta^{\mu\nu}A_\nu}$$

由此定义任意两四矢量的**Minkowski 内积**：

$$A\cdot B \equiv A_\mu B^\mu = \eta_{\mu\nu}A^\mu B^\nu = A^0 B^0 - \mathbf{A}\cdot\mathbf{B}$$

利用 $\Lambda^T\eta\Lambda = \eta$ 立刻证明 $A'\cdot B' = \eta_{\mu\nu}\Lambda^\mu{}_\alpha\Lambda^\nu{}_\beta A^\alpha B^\beta = \eta_{\alpha\beta}A^\alpha B^\beta = A\cdot B$，即任何一对上下指标缩并的结果都是 **Lorentz 标量**。反过来，要求 $A'_\mu B'^\mu = A_\nu B^\nu$ 迫使协变矢量按逆转置矩阵变换：$A'_\mu = (\Lambda^{-1})^\nu{}_\mu A_\nu \equiv \Lambda_\mu{}^\nu A_\nu$（其中 $\Lambda_\mu{}^\nu = \eta_{\mu\alpha}\eta^{\nu\beta}\Lambda^\alpha{}_\beta$，见自检问题 3）。推广到一般 $(r,s)$ 型**四维张量**，其每个上指标乘一个 $\Lambda$、每个下指标乘一个 $\Lambda^{-1}$，例如第 12 章核心对象——电磁场强张量 $F^{\mu\nu}$ 按 $F'^{\mu\nu} = \Lambda^\mu{}_\alpha\Lambda^\nu{}_\beta F^{\alpha\beta}$ 变换。

### 5.2 四维梯度与 d'Alembert 算符

考察标量场 $\varphi(x)$ 的全微分 $\mathrm{d}\varphi = \frac{\partial\varphi}{\partial x^\mu}\mathrm{d}x^\mu$。因 $\mathrm{d}\varphi$ 是标量而 $\mathrm{d}x^\mu$ 是逆变矢量，偏导算符天然携带**下指标**（协变四矢量）：

$$\boxed{\partial_\mu \equiv \frac{\partial}{\partial x^\mu} = \left(\frac{1}{c}\frac{\partial}{\partial t},\; +\nabla\right)}$$

请务必留意这里的符号陷阱：普通逆变矢量降指标时空间分量变负（$A_\mu = (A^0, -\mathbf{A})$），而**协变梯度 $\partial_\mu$ 的空间分量是正号 $+\nabla$**！相应地，升指标后的逆变梯度才带负号：

$$\partial^\mu = \eta^{\mu\nu}\partial_\nu = \left(\frac{1}{c}\frac{\partial}{\partial t},\; -\nabla\right)$$

将二者缩并，便得到 Lorentz 不变的二阶微分算符——**d'Alembert 算符（波算符）**：

$$\boxed{\Box \equiv \partial_\mu\partial^\mu = \eta^{\mu\nu}\partial_\mu\partial_\nu = \frac{1}{c^2}\frac{\partial^2}{\partial t^2} - \nabla^2}$$

回头看第 8 章真空电磁波方程 $\left(\frac{1}{c^2}\frac{\partial^2}{\partial t^2} - \nabla^2\right)\mathbf{E} = \mathbf{0}$，它正是 $\Box\mathbf{E} = \mathbf{0}$——在 Galileo 变换下会生出讨厌的交叉导数项，但在 Lorentz 变换下因其本身是标量算符而**天然保持形式不变**！同理，电荷连续性方程 $\partial_t\rho + \nabla\cdot\mathbf{J} = 0$ 将在第 12 章直接化为标量方程 $\partial_\mu J^\mu = 0$。

## 6. 相对论动力学与运动学

### 6.1 固有时、四速度与四动量

三维速度 $\mathbf{v} = \mathrm{d}\mathbf{x}/\mathrm{d}t$ 不是四矢量的一部分，因为分母 $\mathrm{d}t$ 随参考系变化。要构造真正的运动学四矢量，必须对**标量参数**——粒子自身的**固有时** $\mathrm{d}\tau = \frac{\mathrm{d}s}{c} = \frac{\mathrm{d}t}{\gamma}$ 求导，从而定义**四速度**：

$$\boxed{u^\mu \equiv \frac{\mathrm{d}x^\mu}{\mathrm{d}\tau} = \gamma\frac{\mathrm{d}x^\mu}{\mathrm{d}t} = \gamma(c,\; \mathbf{v})}$$

直接计算其模方（或在粒子瞬时静止系中 $\mathbf{v}=\mathbf{0}$ 立即看出）：

$$u^\mu u_\mu = \gamma^2(c^2 - v^2) = c^2 = \text{const}$$

对 $u^\mu u_\mu = c^2$ 两边关于 $\tau$ 求导得 $u_\mu a^\mu = 0$（其中四加速度 $a^\mu \equiv \mathrm{d}u^\mu/\mathrm{d}\tau$），即**四加速度在 Minkowski 意义下永远与四速度正交**。

用粒子的 Lorentz 不变静止质量 $m$ 乘以四速度，定义**四动量**：

$$\boxed{p^\mu \equiv m u^\mu = (\gamma m c,\; \gamma m \mathbf{v}) \equiv \left(\frac{E}{c},\; \mathbf{p}\right)}$$

其中相对论能量与三维动量分别为 $E = \gamma m c^2$、$\mathbf{p} = \gamma m \mathbf{v}$（它们满足 $\mathbf{v} = \mathbf{p}c^2/E$）。在低速极限 $\beta \ll 1$ 下做泰勒展开：

$$E = \frac{mc^2}{\sqrt{1 - v^2/c^2}} = mc^2 + \frac{1}{2}mv^2 + \frac{3}{8}m\frac{v^4}{c^2} + \cdots, \qquad \mathbf{p} = m\mathbf{v}\left(1 + \frac{1}{2}\frac{v^2}{c^2} + \cdots\right)$$

除牛顿动能 $\frac{1}{2}mv^2$ 外，多出的常数项 $E_0 = mc^2$ 正是**静止能量**——在粒子产生、湮灭与核结合能中，静止质量可与动能、辐射能直接转化（本书全程只使用不变静质量 $m$，摒弃易引起混淆的“运动质量 $\gamma m$”概念）。对 $p^\mu$ 取模方，立刻得到相对论运动学的基石——**质壳关系（色散关系）**：

$$\boxed{p^\mu p_\mu = m^2 c^2 \quad \Longleftrightarrow \quad E^2 = p^2 c^2 + m^2 c^4}$$

该式同样涵盖 $m = 0$ 的**无质量粒子**（如真空中的光子）：此时四速度无定义（$\mathrm{d}\tau = 0$），但四动量仍有良好定义且为类光矢量 $p^\mu p_\mu = 0 \Rightarrow E = pc$。对于频率 $\omega$、波矢 $\mathbf{k}$ 的平面电磁波，相位 $\Phi = \omega t - \mathbf{k}\cdot\mathbf{x} = k_\mu x^\mu$ 是波峰计数（标量），故**四波矢** $k^\mu = (\omega/c, \mathbf{k})$ 是类光四矢量（$k^\mu k_\mu = 0$），单光子四动量即 $p_\gamma^\mu = \hbar k^\mu$。

### 6.2 相对论多普勒效应

将真空中沿 $xy$ 平面、与 $+x$ 轴成夹角 $\theta$ 传播的平面光波四波矢 $k^\mu = \frac{\omega}{c}(1, \cos\theta, \sin\theta, 0)$ 代入沿 $+x$ 方向的 boost 变换 $k'^0 = \gamma(k^0 - \beta k^1)$，一行即得**相对论多普勒公式**：

$$\boxed{\omega' = \gamma\omega(1 - \beta\cos\theta)}$$

两个典型特例凸显了相对论与经典声波多普勒效应的本质差别：

- **纵向多普勒效应**（观察者沿光传播方向远离光源，$\theta = 0$）：$\omega' = \gamma\omega(1-\beta) = \omega\sqrt{\frac{1-\beta}{1+\beta}} \lt \omega$（红移；迎向光源取 $\theta = \pi$ 得蓝移 $\omega\sqrt{\frac{1+\beta}{1-\beta}}$），结果仅依赖相对速度，不存在“源动 vs 观察者动”的区别。
- **横向多普勒效应**：在观察者系 $S'$ 中垂直于相对运动方向接收光波（$\theta' = \pi/2$，即 $k'^1 = 0$），由逆变换 $\omega = \gamma(\omega' + \beta c k'^1) = \gamma\omega'$ 得 $\omega' = \omega/\gamma \lt \omega$（纯二阶红移 $\sim -\frac{1}{2}\beta^2$，完全源于运动光源的钟慢效应！注意：若改为在光源系 $S$ 中取 $\theta = \pi/2$，则 $\omega' = \gamma\omega \gt \omega$，因为光行差使观察者看到光源略偏前方）。

### 6.3 高能反应阈值与康普顿散射

在任何孤立散射或衰变过程中，总四动量守恒 $P_{\text{in}}^\mu = P_{\text{out}}^\mu$，因此总四动量模方 $P^\mu P_\mu$ 是不变量（高能物理中记 $s \equiv P^\mu P_\mu c^2$）。利用这一不变量，无需做繁琐的坐标系变换即可秒解两类经典问题：

**例 1（固定靶产生反质子的阈值能量）**：加速质子（质量 $m_p$）轰击静止质子靶，发生反应 $p + p \to p + p + p + \bar{p}$。在实验室系，$p_1^\mu = (E_1/c, \mathbf{p}_1)$、$p_2^\mu = (m_p c, \mathbf{0})$，故 $P^\mu P_\mu = (p_1 + p_2)^2 = p_1^2 + p_2^2 + 2p_1\cdot p_2 = 2m_p^2 c^2 + 2m_p E_1$。反应发生的**最低能量阈值**对应质心系（CM）中四个末态粒子全部静止，此时 $P_{\text{CM}}^\mu = (4m_p c, \mathbf{0})$，即 $P^\mu P_\mu = 16 m_p^2 c^2$。由不变量相等：

$$2m_p^2 c^2 + 2m_p E_1 = 16 m_p^2 c^2 \quad \Longrightarrow \quad E_1 = 7 m_p c^2, \qquad T_{\text{th}} = E_1 - m_p c^2 = 6 m_p c^2$$

尽管新产生的 $p\bar{p}$ 对静能仅为 $2m_p c^2$，固定靶却需要高达 $6m_p c^2$ 的入射动能——多余的 $4m_p c^2$ 被动量守恒锁定在末态整体的实验室动能中。这正是高能物理从固定靶转向**对撞机**的根本原因（对撞机中质心系即实验室系，阈值总动能仅为 $2m_p c^2$）。

**例 2（康普顿散射公式的四维速推）**：考虑光子与静止自由电子（质量 $m_e$）弹性散射 $\gamma(k) + e^-(p) \to \gamma(k') + e^-(p')$。将四动量守恒改写为 $p'^\mu = p^\mu + \hbar(k^\mu - k'^\mu)$（以消去不关心的反冲电子方向），两边取模方并代入 $p^2 = p'^2 = m_e^2 c^2$、$k^2 = k'^2 = 0$：

$$m_e^2 c^2 = m_e^2 c^2 + 2\hbar\, p\cdot(k - k') - 2\hbar^2 k\cdot k' \quad \Longrightarrow \quad p\cdot(k - k') = \hbar\, k\cdot k'$$

在电子初始静止系中 $p^\mu = (m_e c, \mathbf{0})$，$k^\mu = \frac{\omega}{c}(1,\hat{\mathbf{n}})$，$k'^\mu = \frac{\omega'}{c}(1,\hat{\mathbf{n}}')$，设散射角 $\hat{\mathbf{n}}\cdot\hat{\mathbf{n}}' = \cos\theta$，立得：

$$m_e(\omega - \omega') = \frac{\hbar\omega\omega'}{c^2}(1 - \cos\theta) \quad \Longrightarrow \quad \boxed{\lambda' - \lambda = \frac{h}{m_e c}(1 - \cos\theta)}$$

其中 $\lambda_C \equiv h/(m_e c)$ 为电子的 Compton 波长。四维不变量方法用三行代数取代了一整页三角函数消元，充分展示了协变记号的威力。

## 小结

- **核心脉络**：光速不变 + 相对性原理 $\longrightarrow$ Lorentz boost（快度双曲旋转 $\phi_3=\phi_1+\phi_2$）与速度合成 $\longrightarrow$ 时空间隔 $\mathrm{d}s^2 = \eta_{\mu\nu}\mathrm{d}x^\mu\mathrm{d}x^\nu$ 与光锥因果结构 $\longrightarrow$ Lorentz 群 $\Lambda^T\eta\Lambda=\eta$ 与四维张量语言 $\longrightarrow$ $u^\mu, p^\mu, k^\mu$ 及不变量 $p^2=m^2c^2$。
- **下游接口**：
  1. 下一章（第 12 章）将把电荷电流 $(\rho,\mathbf{J})$、电磁势 $(\phi,\mathbf{A})$ 与电磁场 $(\mathbf{E},\mathbf{B})$ 装入四维矢量 $J^\mu, A^\mu$ 和反对称张量 $F^{\mu\nu}$，把全部 Maxwell 方程组坍缩为两条协变张量方程，并与 [QFT 书协变电磁学](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)无缝衔接；
  2. 第 14–15 章研究高速运动电荷的推迟势与同步辐射聚束时，本章的四速度、光行差与多普勒公式将直接登场；
  3. [广义相对论书第 1 章](../../general-relativity/docs/01-manifolds-and-tensors.md)将把平直度规 $\eta_{\mu\nu}$ 推广为弯曲流形上的动力学度规 $g_{\mu\nu}(x)$，把狭义相对论升级为引力几何理论。

## 自检问题

**1.** 利用四波矢 $k^\mu = \frac{\omega}{c}(1, \cos\theta, \sin\theta, 0)$ 的 Lorentz 变换，推导**相对论光行差公式**（$\cos\theta'$ 与 $\cos\theta$ 及 $\sin\theta'$ 与 $\sin\theta$ 的关系）；进而证明：若运动光源在自身静止系 $S'$ 中各向同性地发射光子，在实验室系 $S$ 中当 $\gamma \gg 1$ 时，一半以上的光子将被聚焦在前进方向张角 $\theta \lesssim 1/\gamma$ 的窄锥内（“头灯效应”）。

<details markdown="1"><summary>点击显示答案</summary>

设 $S'$ 相对 $S$ 沿 $+x$ 方向以速度 $v = \beta c$ 运动。对 $k^\mu = \frac{\omega}{c}(1, \cos\theta, \sin\theta, 0)$ 做标准 boost：

$$k'^0 = \frac{\omega'}{c} = \gamma\frac{\omega}{c}(1 - \beta\cos\theta), \qquad k'^1 = \frac{\omega'}{c}\cos\theta' = \gamma\frac{\omega}{c}(\cos\theta - \beta), \qquad k'^2 = \frac{\omega'}{c}\sin\theta' = \frac{\omega}{c}\sin\theta$$

用后两式分别除以第一式，消去频率比 $\omega'/\omega$，立得**光行差公式**：

$$\cos\theta' = \frac{\cos\theta - \beta}{1 - \beta\cos\theta}, \qquad \sin\theta' = \frac{\sin\theta}{\gamma(1 - \beta\cos\theta)}$$

从光源静止系 $S'$ 反解实验室系角度 $\theta$，只需将 $\beta \to -\beta$：

$$\cos\theta = \frac{\cos\theta' + \beta}{1 + \beta\cos\theta'}, \qquad \sin\theta = \frac{\sin\theta'}{\gamma(1 + \beta\cos\theta')}$$

由于光源在 $S'$ 系各向同性发射，恰好有一半光子射入前向半球 $0 \le \theta' \le \pi/2$。其边界 $\theta' = \pi/2$（$\cos\theta' = 0,\; \sin\theta' = 1$）映射到实验室系的角度 $\theta_{1/2}$ 满足：

$$\cos\theta_{1/2} = \beta, \qquad \sin\theta_{1/2} = \frac{1}{\gamma}$$

当 $\gamma \gg 1$ 时，$\sin\theta_{1/2} = 1/\gamma \ll 1$，故 $\theta_{1/2} \approx 1/\gamma$。这表明原本分布在整个前半球（$2\pi$ 立体角）的辐射，在实验室系中全被压缩进了半张角约 $1/\gamma$ 的极窄前向锥内——这正是第 15 章同步辐射高度定向性的运动学根源。

</details>

**2.** 设双胞胎甲留在地球（$S$ 系，$x=0$），乙乘飞船以恒定速率 $v$ 飞往距地球静止距离为 $L$ 的恒星后瞬间掉头，以相同速率 $v$ 返回地球。请分别在地球系和乙的视角下（明确计算折返瞬间乙的同时面在地球世界线上的读数跳变 $\Delta t_{\text{jump}}$），定量计算重逢时甲、乙两人的总流逝时间，并验证二者完全自洽。

<details markdown="1"><summary>点击显示答案</summary>

**地球系 $S$ 的计算**：单程坐标时间为 $L/v$，往返总时间为 $\Delta\tau_{\text{甲}} = \frac{2L}{v}$。乙的飞船在去程和返程中速度大小均为 $v$，固有时流逝率均为 $\mathrm{d}\tau = \mathrm{d}t/\gamma$，故重逢时乙的总固有时为：

$$\Delta\tau_{\text{乙}} = \frac{2L}{\gamma v} = \frac{2L}{v}\sqrt{1 - \beta^2} \lt \Delta\tau_{\text{甲}}$$

**乙视角下的分段计算**：
1. **去程惯性系 $S'_1$（速度 $+v$）**：地球与恒星间距因尺缩变为 $L' = L/\gamma$，乙抵达恒星的自身时间为 $\tau_1 = L'/v = \frac{L}{\gamma v}$。在 $S$ 系中折返事件坐标为 $(t_T, x_T) = (L/v, L)$。经过该事件的 $S'_1$ 等时面满足 $t - \frac{v}{c^2}x = \frac{L}{v} - \frac{vL}{c^2} = \frac{L}{\gamma^2 v}$。令 $x = 0$ 即得折返前瞬间、与折返事件在 $S'_1$ 系同时的地球时钟读数：

$$t_{\text{前}} = \frac{L}{\gamma^2 v} = \frac{\tau_1}{\gamma}$$

   这恰好等于乙观察到地球钟慢的直接结果。
2. **返程惯性系 $S'_2$（速度 $-v$）**：经过同一折返事件 $(L/v, L)$ 的 $S'_2$ 等时面满足 $t + \frac{v}{c^2}x = \frac{L}{v} + \frac{vL}{c^2}$。令 $x = 0$ 得折返后瞬间地球时钟读数：

$$t_{\text{后}} = \frac{L}{v}\left(1 + \frac{v^2}{c^2}\right)$$

   因此，折返切换惯性系导致的地球同时读数跳变为：

$$\Delta t_{\text{jump}} = t_{\text{后}} - t_{\text{前}} = \frac{L}{v}\left(1 + \frac{v^2}{c^2}\right) - \frac{L}{v}\left(1 - \frac{v^2}{c^2}\right) = \frac{2vL}{c^2}$$

3. **返程段**：乙再次经历自身时间 $\tau_2 = \frac{L}{\gamma v}$，期间观察到地球时钟再走过 $\frac{\tau_2}{\gamma} = \frac{L}{\gamma^2 v}$。

汇总乙所追踪的地球总时间：

$$\Delta\tau_{\text{甲}} = t_{\text{前}} + \Delta t_{\text{jump}} + \frac{\tau_2}{\gamma} = \frac{2L}{v}\left(1 - \frac{v^2}{c^2}\right) + \frac{2vL}{c^2} = \frac{2L}{v}$$

与地球系计算完全一致。

</details>

**3.** 从 Lorentz 群定义 $\eta_{\mu\nu}\Lambda^\mu{}_\alpha\Lambda^\nu{}_\beta = \eta_{\alpha\beta}$ 出发：(a) 证明逆变换矩阵的分量为 $(\Lambda^{-1})^\alpha{}_\mu = \Lambda_\mu{}^\alpha \equiv \eta_{\mu\nu}\eta^{\alpha\beta}\Lambda^\nu{}_\beta$；(b) 利用链式法则证明四维梯度 $\partial_\mu \equiv \frac{\partial}{\partial x^\mu}$ 按协变四矢量变换，且 $\partial_\mu A^\mu$ 与 $\Box = \partial_\mu\partial^\mu$ 为 Lorentz 标量。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在定义式 $\eta_{\mu\nu}\Lambda^\mu{}_\alpha\Lambda^\nu{}_\beta = \eta_{\alpha\beta}$ 两边同时缩并 $\eta^{\rho\alpha}$：

$$\eta^{\rho\alpha}\eta_{\mu\nu}\Lambda^\mu{}_\alpha\Lambda^\nu{}_\beta = \eta^{\rho\alpha}\eta_{\alpha\beta} = \delta^\rho{}_\beta$$

将左边改写为 $\left(\eta_{\nu\mu}\eta^{\rho\alpha}\Lambda^\mu{}_\alpha\right)\Lambda^\nu{}_\beta = \Lambda_\nu{}^\rho \Lambda^\nu{}_\beta = \delta^\rho{}_\beta$（用到了度规对称性 $\eta_{\mu\nu}=\eta_{\nu\mu}$）。由矩阵左逆即右逆的唯一性，得：

$$(\Lambda^{-1})^\rho{}_\nu = \Lambda_\nu{}^\rho = \eta_{\nu\mu}\eta^{\rho\alpha}\Lambda^\mu{}_\alpha$$

**(b)** 由 $x'^\mu = \Lambda^\mu{}_\nu x^\nu$ 取逆得 $x^\nu = (\Lambda^{-1})^\nu{}_\mu x'^\mu$，故 $\frac{\partial x^\nu}{\partial x'^\mu} = (\Lambda^{-1})^\nu{}_\mu = \Lambda_\mu{}^\nu$。应用多元微积分链式法则：

$$\partial'_\mu = \frac{\partial}{\partial x'^\mu} = \frac{\partial x^\nu}{\partial x'^\mu}\frac{\partial}{\partial x^\nu} = (\Lambda^{-1})^\nu{}_\mu \partial_\nu = \Lambda_\mu{}^\nu \partial_\nu$$

这正是协变四矢量的定义变换律。对任意逆变矢量场 $A'^\mu = \Lambda^\mu{}_\alpha A^\alpha$，其四维散度变换为：

$$\partial'_\mu A'^\mu = (\Lambda^{-1})^\nu{}_\mu \Lambda^\mu{}_\alpha \partial_\nu A^\alpha = \delta^\nu{}_\alpha \partial_\nu A^\alpha = \partial_\nu A^\nu$$

同理，对 $\Box' = \eta^{\mu\nu}\partial'_\mu\partial'_\nu$：

$$\Box' = \eta^{\mu\nu}\Lambda_\mu{}^\alpha\Lambda_\nu{}^\beta\partial_\alpha\partial_\beta = \left(\eta^{\mu\nu}\eta_{\mu\rho}\eta^{\alpha\sigma}\Lambda^\rho{}_\sigma\Lambda_\nu{}^\beta\right)\partial_\alpha\partial_\beta = \eta^{\alpha\sigma}\Lambda^\nu{}_\sigma(\Lambda^{-1})^\beta{}_\nu\partial_\alpha\partial_\beta = \eta^{\alpha\beta}\partial_\alpha\partial_\beta = \Box$$

因此 $\partial_\mu A^\mu$ 与 $\Box$ 均严格为 Lorentz 标量。

</details>

**4.** 试利用四动量守恒与质壳不变量，证明：(a) 单个自由光子不可能在真空中自发衰变为正负电子对（$\gamma \to e^- + e^+$）；(b) 若高能光子轰击静止自由电子发生反应 $\gamma + e^- \to e^- + e^- + e^+$，求入射光子的最小阈值能量 $E_{\gamma,\text{th}}$（用电子静能 $m_e c^2$ 表示）。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 若 $\gamma \to e^- + e^+$ 在真空中发生，则四动量守恒要求 $p_\gamma^\mu = p_-^\mu + p_+^\mu$。两边取模方：左边为类光矢量 $p_\gamma^2 = 0$。对右边，由于电子与正电子均为有质量类时粒子，总四动量 $P^\mu = p_-^\mu + p_+^\mu$ 必为类时矢量，故存在该正负电子对的质心系（$\mathbf{p}_-^* + \mathbf{p}_+^* = \mathbf{0}$）。在质心系中估算模方：

$$(p_- + p_+)^2 = \frac{(E_-^* + E_+^*)^2}{c^2} \ge \frac{(2m_e c^2)^2}{c^2} = 4m_e^2 c^2 \gt 0$$

左右两边矛盾（左边为 $0$，右边不小于 $4m_e^2 c^2 \gt 0$），故真空中单光子对产生被四动量守恒严格禁止（实际对产生必须在原子核或另一粒子库仑场附近进行，由第三体吸收多余动量）。

**(b)** 实验室系中初态四动量为 $p_\gamma^\mu = \frac{E_\gamma}{c}(1, \hat{\mathbf{n}})$、$p_e^\mu = (m_e c, \mathbf{0})$。计算初态总四动量模方：

$$P_{\text{in}}^2 = (p_\gamma + p_e)^2 = p_\gamma^2 + p_e^2 + 2p_\gamma\cdot p_e = 0 + m_e^2 c^2 + 2m_e E_\gamma$$

阈值情形对应末态三个粒子（两个 $e^-$、一个 $e^+$）在质心系中全部静止，此时 $P_{\text{out,CM}}^\mu = (3m_e c, \mathbf{0})$，故 $P_{\text{out}}^2 = 9m_e^2 c^2$。由不变量守恒 $P_{\text{in}}^2 = P_{\text{out}}^2$：

$$m_e^2 c^2 + 2m_e E_{\gamma,\text{th}} = 9m_e^2 c^2 \quad \Longrightarrow \quad \boxed{E_{\gamma,\text{th}} = 4 m_e c^2}$$

（与重原子核靶相比：核质量 $M \gg m_e$ 时吸收反冲动能极小，阈值趋近于 $2m_e c^2$；而轻靶电子会带走大量反冲动能，使阈值翻倍至 $4m_e c^2$。）

</details>

**5.** 一艘飞船沿 $x$ 轴做**匀固有加速运动**（Rindler / 双曲运动）：在飞船每一瞬间的瞬时静止系中，乘客测得的加速度恒为常数 $g \gt 0$。(a) 用四加速度模方 $a^\mu a_\mu$ 表示该条件，结合快度参数化 $u^\mu = (c\cosh\phi(\tau), c\sinh\phi(\tau), 0, 0)$ 求解飞船世界线 $t(\tau), x(\tau)$（设初始条件 $t(0)=0,\; x(0)=c^2/g,\; \phi(0)=0$）；(b) 证明位于 $ct \gt x$ 区域内的任何光信号永远无法追上这艘飞船（因果视界的雏形）。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在瞬时静止系中，$u^\mu = (c, 0, 0, 0)$，由正交性 $a^\mu u_\mu = 0$ 知 $a^0 = 0$，三维加速度为 $g\hat{\mathbf{x}}$，故 $a^\mu = (0, g, 0, 0)$，由此得 Lorentz 不变条件 $a^\mu a_\mu = -g^2$。

采用快度参数化 $u^\mu(\tau) = (c\cosh\phi(\tau), c\sinh\phi(\tau), 0, 0)$（自动满足 $u^\mu u_\mu = c^2$），对固有时 $\tau$ 求导得四加速度 $a^\mu = \frac{\mathrm{d}u^\mu}{\mathrm{d}\tau} = c\frac{\mathrm{d}\phi}{\mathrm{d}\tau}(\sinh\phi,\; \cosh\phi,\; 0,\; 0)$。代入不变量条件 $a^\mu a_\mu = c^2\left(\frac{\mathrm{d}\phi}{\mathrm{d}\tau}\right)^2(\sinh^2\phi - \cosh^2\phi) = -c^2\left(\frac{\mathrm{d}\phi}{\mathrm{d}\tau}\right)^2 = -g^2$，取正向加速 $\frac{\mathrm{d}\phi}{\mathrm{d}\tau} = \frac{g}{c}$，结合 $\phi(0)=0$ 解得 $\phi(\tau) = \frac{g\tau}{c}$。

再对 $\frac{\mathrm{d}(ct)}{\mathrm{d}\tau} = c\cosh\left(\frac{g\tau}{c}\right)$ 与 $\frac{\mathrm{d}x}{\mathrm{d}\tau} = c\sinh\left(\frac{g\tau}{c}\right)$ 积分，代入初始条件 $t(0)=0,\; x(0)=c^2/g$，即得双曲世界线：

$$\boxed{ct(\tau) = \frac{c^2}{g}\sinh\left(\frac{g\tau}{c}\right), \qquad x(\tau) = \frac{c^2}{g}\cosh\left(\frac{g\tau}{c}\right)}$$

消去 $\tau$ 满足双曲线方程 $x^2 - (ct)^2 = (c^2/g)^2$。

**(b)** 沿飞船世界线，差值

$$x(\tau) - ct(\tau) = \frac{c^2}{g}\left(\cosh\frac{g\tau}{c} - \sinh\frac{g\tau}{c}\right) = \frac{c^2}{g}e^{-g\tau/c} \gt 0$$

对一切有限固有时 $\tau \in (-\infty, +\infty)$ 严格为正（仅在 $\tau \to +\infty$ 时渐近趋于 $0$）。另一方面，任何从区域 $ct_0 \gt x_0$（即 $x_0 - ct_0 \lt 0$）沿 $+x$ 方向发出的光信号满足 $x(t) - ct = x_0 - ct_0 \lt 0$（常数）。由于恒有 $x_{\text{光}}(t) - ct \lt 0 \lt x_{\text{船}}(\tau) - ct$，该光信号永远位于飞船后方，绝无可能与飞船世界线相交。因此类光面 $ct = x$ 构成了匀加速观测者的**事件视界（Rindler 视界）**——这一平直时空现象将在[广义相对论书](../../general-relativity/docs/07-causal-structure.md)中直接连接到黑洞视界与 Unruh 效应。

</details>

## 参考

- David J. Griffiths, *Introduction to Electrodynamics* (4th ed.), Ch. 12, Sec. 12.1–12.2（狭义相对论公设、Lorentz 变换、四维矢量与相对论运动学的入门经典推导）。
- John David Jackson, *Classical Electrodynamics* (3rd ed.), Ch. 11, Sec. 11.1–11.7（Lorentz 群矩阵结构、快度、Thomas 进动与相对论运动学严格处理）。
- L. D. Landau & E. M. Lifshitz, *The Classical Theory of Fields* (Vol. 2, 4th ed.), Ch. 1 (§1–§7 时空间隔、Lorentz 变换与四维张量) & Ch. 2 (§8–§14 相对论力学与高能碰撞)。
- 本仓库相关笔记：上游[第 10 章：Maxwell 理论与 Galileo 相对性的冲突](10-maxwell-vs-galileo.md)；下游[第 12 章：电动力学的协变形式](12-covariant-electrodynamics.md)、[QFT 书：协变电磁学](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)、[广义相对论书：流形与张量](../../general-relativity/docs/01-manifolds-and-tensors.md)及[第 16 章：单位制对照](16-units-conversion-appendix.md)。
