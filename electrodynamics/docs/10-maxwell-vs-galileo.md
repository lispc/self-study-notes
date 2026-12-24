# Maxwell 理论与 Galileo 相对性的冲突：从以太困境到同时性的相对性

> 路线图位置：第 3 部分（狭义相对论）· 第 10 章
> 前置知识：[第 6 章](06-induction-displacement-current.md)（Maxwell 方程组的闭合）、[第 8 章](08-electromagnetic-waves.md)（真空与介质中的电磁波）、[理论力学第 1 章](../../classical-mechanics/docs/01-newtonian-mechanics-review.md)与[第 5 章](../../classical-mechanics/docs/05-least-action-principle.md)（Galileo 相对性原理）。
> 学习目标：能用链式法则严格证明一维波动方程在 Galileo 变换下不协变；理清面对冲突的三条历史出路及其实验判决；会完整推导 Michelson–Morley 实验的条纹移动量与 Fizeau 流水拖拽的物理意义；理解 Lorentz–FitzGerald 收缩补丁的局限与 Einstein"磁铁–导体相对运动"批判的深意；能从 Einstein 两条公设出发定量导出同时性的相对性，打开第 11 章 Lorentz 变换的大门。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。

## 1. 一句话总结

**19 世纪末物理学最尖锐的危机不在某个新奇实验，而在两套同样被反复验证的理论支柱迎面相撞：牛顿力学建立在 Galileo 相对性之上，Maxwell 方程组却预言了一个与参考系无关的真空光速 $c$，因而在 Galileo 变换下会显式变形。实验否定了"绝对静止以太"和"光速随光源叠加"之后，Einstein 指出唯一不需要特设补丁的出路是改写时空本身——一旦接受光速在所有惯性系中不变，绝对同时性便瞬间瓦解，狭义相对论由此诞生。**

## 2. 冲突的精确数学陈述

### 2.1 真空 Maxwell 方程组与裸露的常数 $c$

在[第 6 章](06-induction-displacement-current.md)与[第 8 章](08-electromagnetic-waves.md)中，我们得到真空无源区域的 Maxwell 方程组（高斯制）：

$$\nabla\cdot\mathbf E = 0, \qquad \nabla\cdot\mathbf B = 0,$$

$$\nabla\times\mathbf E = -\frac{1}{c}\frac{\partial\mathbf B}{\partial t}, \qquad \nabla\times\mathbf B = \frac{1}{c}\frac{\partial\mathbf E}{\partial t}.$$

对旋度方程再取旋度并消元，电场 $\mathbf E$ 与磁场 $\mathbf B$ 的每一个笛卡尔分量 $f(\mathbf r,t)$ 都满足齐次波动方程：

$$\left(\nabla^2 - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right)f = 0.$$

这里的 $c$ 原本只是静电单位与静磁单位之间的换算常数（在 SI 制里写为 $1/\sqrt{\varepsilon_0\mu_0}$），由纯实验室电磁测量即可定出，却直接作为电磁波的传播速度出现在方程里——**方程中没有任何符号标明这个速度是相对于谁测量的**。

对比牛顿力学（[理论力学第 5 章](../../classical-mechanics/docs/05-least-action-principle.md)）：两质点牛顿方程 $m_i\ddot{\mathbf r}_i = \mathbf F_{ij}(\mathbf r_i - \mathbf r_j)$ 在 Galileo 变换下严格保持形式不变，所有惯性系平权。那么 Maxwell 波动方程在 Galileo 变换下如何？

### 2.2 把 Galileo 变换直接代进一维波动方程

取两个惯性系 $S(x,t)$ 与 $S'(x',t')$，$S'$ 相对 $S$ 沿 $+x$ 方向以恒定速度 $v$ 运动。Galileo 变换为

$$x' = x - vt, \qquad t' = t.$$

设一维波动方程在 $S$ 系中成立：

$$\frac{\partial^2 f}{\partial x^2} - \frac{1}{c^2}\frac{\partial^2 f}{\partial t^2} = 0.$$

用多元链式法则把 $S$ 系的偏导算符换算成 $S'$ 系的偏导算符：

$$\frac{\partial}{\partial x} = \frac{\partial x'}{\partial x}\frac{\partial}{\partial x'} + \frac{\partial t'}{\partial x}\frac{\partial}{\partial t'} = \frac{\partial}{\partial x'},$$

$$\frac{\partial}{\partial t} = \frac{\partial x'}{\partial t}\frac{\partial}{\partial x'} + \frac{\partial t'}{\partial t}\frac{\partial}{\partial t'} = \frac{\partial}{\partial t'} - v\frac{\partial}{\partial x'}.$$

再求二阶偏导：

$$\frac{\partial^2}{\partial x^2} = \frac{\partial^2}{\partial x'^2},$$

$$\frac{\partial^2}{\partial t^2} = \left(\frac{\partial}{\partial t'} - v\frac{\partial}{\partial x'}\right)^2 = \frac{\partial^2}{\partial t'^2} - 2v\frac{\partial^2}{\partial x'\partial t'} + v^2\frac{\partial^2}{\partial x'^2}.$$

代入原波动方程并合并同类项，立得 $S'$ 系中的方程：

$$\boxed{\;\left(1 - \frac{v^2}{c^2}\right)\frac{\partial^2 f}{\partial x'^2} + \frac{2v}{c^2}\frac{\partial^2 f}{\partial x'\partial t'} - \frac{1}{c^2}\frac{\partial^2 f}{\partial t'^2} = 0.\;}$$

与原方程对比，多出了两处本质畸变：

1. 空间二阶导数前的系数被乘上了**速度修正因子** $1 - v^2/c^2$；
2. 凭空冒出了**混合交叉导数项** $+\frac{2v}{c^2}\frac{\partial^2 f}{\partial x'\partial t'}$，直接破坏了空间反演 $x' \to -x'$ 的对称性。

把该算符因式分解（假设 $v \lt c$），物理含义一目了然：

$$\left(1 - \frac{v^2}{c^2}\right)\left(\frac{\partial}{\partial x'} + \frac{1}{c - v}\frac{\partial}{\partial t'}\right)\left(\frac{\partial}{\partial x'} - \frac{1}{c + v}\frac{\partial}{\partial t'}\right)f = 0.$$

其通解为 $f = f_1\left(x' - (c - v)t'\right) + f_2\left(x' + (c + v)t'\right)$：沿 $+x'$ 方向传播的波速度变成 $c - v$，沿 $-x'$ 方向传播的波速度变成 $c + v$。光速在 $S'$ 系中**各向异性**，因此 **Maxwell 方程组不具有 Galileo 协变性**（把 Galileo 变换直接代入完整的真空 Maxwell 旋度方程，即便允许重新线性组合 $\mathbf E$ 与 $\mathbf B$ 也无法消除矛盾，见自检 1）。

## 3. 面对冲突的三条历史出路

既然"相对性原理 + Maxwell 方程组 + Galileo 变换"三者不能同时成立，逻辑上恰好存在三条出路：

| 出路 | 放弃什么 | 保留什么 | 核心物理预言 | 最终命运 |
| --- | --- | --- | --- | --- |
| 一、绝对以太假说 | 电磁学的相对性原理 | Maxwell 方程（仅在以太系）+ Galileo 变换 | 存在唯一绝对静止系，地球运动应测出"以太风" | 被光行差、Fizeau 与 Michelson–Morley 实验夹击破产 |
| 二、发射理论（Ritz） | Maxwell 波动方程 | Galileo 相对性原理 | 光速相对光源为 $c$，相对观察者为 $\mathbf c + \mathbf v_{\text{源}}$ | 被 de Sitter 双星观测与高能 $\pi^0 \to 2\gamma$ 衰变证伪 |
| 三、狭义相对论（Einstein） | Galileo 变换（绝对时间） | 相对性原理 + Maxwell 方程组 | 真空光速在所有惯性系为 $c$，时空满足 Lorentz 变换 | 经受全部现代物理实验检验 |

关于**出路二（发射理论）**：1913 年荷兰天文学家 de Sitter 指出，若光速叠加光源速度，遥远双星系统在轨道上朝向地球运动时发出的"快光"就会追上早先远离地球时发出的"慢光"，导致地球上同时看到同一颗星的多个"鬼影"并观测到严重畸变的视轨道（定量估算见自检 3）。天文观测从未见过此类畸变；20 世纪高能物理中，以 $0.99975c$ 飞行的高能 $\pi^0$ 介子衰变放出的 $\gamma$ 光子速度依然是 $c$ 而非 $2c$，彻底宣判了发射理论的死刑。

19 世纪物理学界几乎一致押注的是**出路一**：类比声波方程只在空气静止系中具有 $\partial_x^2 f - c_s^{-2}\partial_t^2 f = 0$ 的形式，人们自然假设宇宙充满传播光波的弹性介质——**光以太**（luminiferous aether），Maxwell 方程组只在以太静止系中成立。

## 4. 以太假说的实验困境

要让以太成为严肃的物理对象，它必须回答一个基本问题：**宏观物体（特别是地球与透明介质）运动时，是否拖曳以太？**19 世纪的三类精密光学实验把以太逼进了死胡同。

### 4.1 恒星光行差：反对"完全拖曳"

1728 年 Bradley 发现，为了对准天顶方向的恒星，天文望远镜必须顺着地球公转方向前倾一个微小角度 $\alpha$，半年后随地球公转反向而反倾。以地球轨道速率 $v \approx 30\,\mathrm{km/s}$（$v/c \approx 10^{-4}$）计：

$$\tan\alpha \approx \alpha = \frac{v}{c} \approx 10^{-4}\,\mathrm{rad} \approx 20.5''.$$

在以太图像里，这意味着星光波前在进入望远镜筒时不随地球一起平移——地球与以太之间存在相对运动。如果地球把周围的以太**完全拖曳**着一起走，望远镜筒内外的以太同速运动，星光就会垂直射入镜筒，光行差将消失（Stokes 曾试图构造势流拖曳模型挽救，但在边界无滑移条件与无旋条件之间存在数学矛盾，且后续实验也否定了拖曳）。

### 4.2 Fizeau 流水拖拽实验：尴尬的"部分拖曳"系数 $1 - 1/n^2$

1851 年 Fizeau 用干涉仪测量光在流速为 $v$、折射率为 $n$ 的流水中的传播速度 $u$。按照两种朴素以太图像，顺流光速应为：

- 若水完全不拖曳以太：$u = c/n$；
- 若水完全拖曳以太：$u = c/n + v$。

然而 Fizeau 测得的结果两者皆非，而恰好验证了 Fresnel 早在 1818 年提出的**部分拖曳公式**：

$$\boxed{\;u = \frac{c}{n} + \left(1 - \frac{1}{n^2}\right)v + O\!\left(\frac{v^2}{c}\right).\;}$$

对水（$n \approx 4/3$），拖曳系数 $f = 1 - 1/n^2 \approx 7/16 \approx 0.4375$，与实验高度吻合。

Fresnel 的解释显得极其牵强：他假设介质内部以太密度正比于 $n^2$，介质运动时只拖曳"多出来的那部分以太"（占比 $(n^2 - 1)/n^2 = 1 - 1/n^2$）。但折射率 $n(\omega)$ 依赖光的频率——难道同一杯水里同时住着无数种不同密度的以太，每种只负责拖曳一种颜色的光？

真正干净的解释要等到[第 11 章](11-special-relativity-kinematics.md)的相对论速度叠加公式：在水的静止系中光速为 $u' = c/n$，变换回实验室系只需直接套用运动学叠加（无需任何以太！）：

$$u = \frac{c/n + v}{1 + \dfrac{(c/n)v}{c^2}} = \left(\frac{c}{n} + v\right)\left[1 - \frac{v}{nc} + O\!\left(\frac{v^2}{c^2}\right)\right] = \frac{c}{n} + \left(1 - \frac{1}{n^2}\right)v + O\!\left(\frac{v^2}{c^2}\right).$$

$1 - 1/n^2$ 根本不是"以太被拖走的比例"，而是狭义相对论时空几何在 $O(v/c)$ 阶留下的第一个签名。

### 4.3 Michelson–Morley 实验：决定性的零结果

既然光行差排除了地球完全拖曳以太，Fizeau 实验也指向真空中以太应几乎静止（$n \to 1$ 时 $f \to 0$），那么地球在绕日公转时必然迎面吹过速率至少为 $v \sim 30\,\mathrm{km/s}$ 的"以太风"。1887 年 Michelson 与 Morley 建造了漂浮在水银槽上的精密等臂干涉仪，企图测量 $O(v^2/c^2)$ 量级的光速各向异性。

设干涉仪两互相垂直的臂长均为 $L$，单色光波长为 $\lambda$。初始时臂 1 平行于以太风速度 $\mathbf v$，臂 2 垂直于 $\mathbf v$。在以太静止系中计算两束光的往返时间：

1. **平行臂（臂 1）**：去程逆风（或顺风）相对干涉仪速率为 $c - v$，回程为 $c + v$，往返总时间为

$$t_\parallel = \frac{L}{c - v} + \frac{L}{c + v} = \frac{2L/c}{1 - v^2/c^2} = \frac{2L}{c}\left[1 + \frac{v^2}{c^2} + O\!\left(\frac{v^4}{c^4}\right)\right].$$

2. **垂直臂（臂 2）**：光从分束镜出发到反射镜再返回分束镜时，分束镜已随地球横向移动距离 $v t_\perp$。由勾股定理，单程光路斜边满足 $(c\,t_\perp/2)^2 = L^2 + (v\,t_\perp/2)^2$，解得

$$t_\perp = \frac{2L/c}{\sqrt{1 - v^2/c^2}} = \frac{2L}{c}\left[1 + \frac{1}{2}\frac{v^2}{c^2} + O\!\left(\frac{v^4}{c^4}\right)\right].$$

两臂存在时间差：

$$\Delta t = t_\parallel - t_\perp = \frac{2L}{c}\left(\frac{1}{1 - v^2/c^2} - \frac{1}{\sqrt{1 - v^2/c^2}}\right) = \frac{L}{c}\frac{v^2}{c^2} + O\!\left(\frac{v^4}{c^4}\right).$$

实际装置中两臂几何长度无法保证绝对相等，故实验的精髓在于**把整台水银浮台缓慢旋转 $90^\circ$**，令两臂互换角色：旋转前时间差为 $+\Delta t$，旋转后变为 $-\Delta t$，总时间差变化量为 $2\Delta t$，对应光程差变化 $c\cdot 2\Delta t$，目镜中看到的干涉条纹移动数为

$$\boxed{\;\Delta N = \frac{c\cdot 2\Delta t}{\lambda} = \frac{2L}{\lambda}\frac{v^2}{c^2}.\;}$$

代入 1887 年实验的真实参数：经多次反射折叠后的有效臂长 $L \approx 11\,\mathrm{m}$，钠光波长 $\lambda \approx 5.5\times 10^{-7}\,\mathrm{m}$，取地球公转速率 $v/c \approx 10^{-4}$，理论预期条纹移动量为

$$\Delta N_{\text{预期}} \approx \frac{2 \times 11}{5.5\times 10^{-7}} \times 10^{-8} = 0.40\text{ 条}.$$

干涉仪的分辨精度达到 $0.01$ 条条纹，足以轻松捕获 $0.40$ 条的移动；而且即使某一季节地球的太阳系本动速度碰巧与公转速度抵消，半年后公转反向，两者必叠加出至少 $2v \approx 60\,\mathrm{km/s}$ 的相对速度。然而全年各季节、各方位角的观测给出了一致的**零结果**：实测移动远小于 $0.01$ 条（现代光学谐振腔实验已将光速各向异性上限压低至 $\Delta c/c \lt 10^{-18}$）。

## 5. 收缩补丁的局限与 Einstein 的对称性批判

### 5.1 Lorentz–FitzGerald 长度收缩假说及其困境

为了挽救绝对静止以太，FitzGerald（1889）与 Lorentz（1892）独立提出了一个大胆的特设补丁：物体沿相对以太运动的方向发生物理收缩，平行臂长度变为

$$L_\parallel = L\sqrt{1 - \frac{v^2}{c^2}}, \qquad L_\perp = L.$$

代入 $t_\parallel$ 立刻看到：

$$t_\parallel = \frac{2L_\parallel/c}{1 - v^2/c^2} = \frac{2L/c}{\sqrt{1 - v^2/c^2}} = t_\perp,$$

$\Delta t \equiv 0$，条纹移动恰好被消去。Lorentz 后来进一步把这套力学电子论发展到相当精致的程度（引入了"局域时间"与电子质量随速度变化）。

然而这种修补式路线的缺陷在原理上是致命的：

1. **只救得了等臂干涉仪**：若把两臂做成不等长（$L_1 \ne L_2$，即 1932 年的 Kennedy–Thorndike 实验），即便引入长度收缩，$\Delta t = \frac{2(L_1 - L_2)}{c\sqrt{1 - v^2/c^2}}$ 仍显含 $v$，随季节变化仍会产生条纹漂移——必须再追加一个独立补丁"运动时钟变慢"才能抵消（自检 2）。
2. **荒谬的"自然阴谋"**：每当实验测不到以太风，就必须在动力学里塞进一条新规则去精确抵消它，而且还必须要求不仅电磁力、连维系刚体尺子的分子间力乃至尚未发现的一切相互作用都共享完全相同的 $\sqrt{1 - v^2/c^2}$ 因子。正如 Poincaré 敏感地指出的：大自然似乎精心布置了一场阴谋，只为永远藏住绝对静止系——这强烈暗示**绝对静止系本来就不存在**。

### 5.2 Einstein 1905 年论文开篇：磁铁与导体的相对运动

1905 年 Einstein 发表《论动体的电动力学》，甚至没有以 Michelson–Morley 实验开篇，而是直接剑指 Maxwell 电动力学内部一个人人熟知、却被长期忽视的**理论不对称**。

考虑一块永磁铁与一个闭合导体线圈以相对恒定速度 $\mathbf v$ 相互靠近，考察两种等价的描述（高斯制）：

- **视角 A（磁铁运动，导体静止）**：运动的磁铁在空间制造出随时间变化的磁场 $\partial_t\mathbf B \ne 0$。按照 Faraday 电磁感应定律（[第 6 章](06-induction-displacement-current.md)）$\nabla\times\mathbf E = -\frac{1}{c}\frac{\partial\mathbf B}{\partial t}$，空间中激发出真实携带能量的感生涡旋电场 $\mathbf E$。该电场对静止导体中的自由电荷施力 $\mathbf F = q\mathbf E$，驱动出感应电动势 $\mathcal E = \oint\mathbf E\cdot\mathrm{d}\mathbf l = -\frac{1}{c}\frac{\mathrm{d}\Phi_B}{\mathrm{d}t}$ 与感应电流。
- **视角 B（磁铁静止，导体运动）**：磁场是静磁场（$\partial_t\mathbf B = 0$），空间中**不存在任何电场**（$\mathbf E = 0$）。导体中的自由电荷随导体以速度 $\mathbf v$ 在磁场中运动，受到磁 Lorentz 力 $\mathbf F = \frac{q}{c}\mathbf v\times\mathbf B$，给出动生电动势 $\mathcal E = \frac{1}{c}\oint(\mathbf v\times\mathbf B)\cdot\mathrm{d}\mathbf l = -\frac{1}{c}\frac{\mathrm{d}\Phi_B}{\mathrm{d}t}$。

实验上，两种情形测得的感应电流**完全相同**，只取决于磁铁与导体的**相对运动**。但在以绝对以太为背景的旧电动力学里，两种情形的物理本体论却截然不同：一个说"这里有电场"，另一个说"这里只有磁场"。

Einstein 的洞见一针见血：**这种不对称不在自然界里，而在我们对时空与场的错误理解里**。$\mathbf E$ 与 $\mathbf B$ 并非各自绝对独立的实体，而是同一个电磁场在不同惯性系下的不同投影（第 12 章将把它们统一进四维反对称场强张量 $F_{\mu\nu}$）；至于那个永远观测不到、还凭空制造理论不对称的"绝对静止以太"，则是多余的形而上学累赘，应当直接废除。

## 6. Einstein 的两条公设与同时性的相对性

### 6.1 两条公设：从动力学修补转向时空原理

Einstein 放弃从分子力和电磁动力学里凑补丁的做法，转而效仿热力学与牛顿力学，直接立下两条普适的原理作为新理论的公理起点：

1. **狭义相对性原理**：所有物理定律（包括力学、电动力学与光学）在一切惯性参考系中具有完全相同的数学形式；不存在任何力学或电磁学实验能区分不同的惯性系。
2. **光速不变原理**：真空中的光速 $c$ 在所有惯性参考系中都具有相同的数值，与光源和观察者的运动状态无关。

仔细审视两者的逻辑关系：若把公设 1 应用于真空 Maxwell 方程组，常数 $c$ 必然在一切惯性系中取同一值，因而公设 2 其实是"公设 1 + Maxwell 方程"的推论。Einstein 之所以把光速不变单独抽出来作为第二公设，是因为如此一来，**只需这两条纯运动学公设就能完全独立于电动力学细节重构整个时空变换**——狭义相对论不再是电磁学的附属品，而是制约一切相互作用的时空舞台（包括未来的弱、强相互作用与量子场论）。

### 6.2 火车闪电思想实验：同时性的相对性

Galileo 变换之所以看似"不证自明"，全靠一条被牛顿默认、从未接受检验的隐含前提：**绝对同时性**（$t' = t$），即"两个异地事件是否同时发生"与观察者无关。下面用著名的火车闪电思想实验定量证明：一旦接受光速不变原理，绝对同时性立即崩塌。

设一列直行火车（惯性系 $S'$）以恒定速度 $v$ 沿 $+x$ 方向驶过平直站台（惯性系 $S$）。记站台系测得的车厢半长为 $L$（刻意不预先假定它等于车厢固长，避免循环论证）。在 $S$ 系时刻 $t = 0$ 时，车厢中点 $M'$ 恰好与站台中点 $M$ 重合，同时有两道闪电击中车尾 $A$（$x_A = -L$）与车头 $B$（$x_B = +L$），在车体和铁轨上各留下焦痕。

**第一步：站台观察者（$S$ 系）的判断。**两道闪电发出的光信号均以速率 $c$ 朝中点 $M$ 传播，路程均为 $L$，因此在同一时刻 $t_M = L/c$ 到达 $M$。站台观察者据此判定：**事件 $A$ 与事件 $B$ 同时发生**。

**第二步：在 $S$ 系追踪两束光到达车厢中点 $M'$ 的时刻。**$M'$ 在 $S$ 系中的世界线为 $x_{M'}(t) = vt$。车头 $B$ 发出的左行光轨迹为 $x_B(t) = L - ct$，与 $M'$ 相遇满足 $L - ct_1 = vt_1$；车尾 $A$ 发出的右行光轨迹为 $x_A(t) = -L + ct$，与 $M'$ 相遇满足 $-L + ct_2 = vt_2$。解得

$$t_1 = \frac{L}{c + v}, \qquad t_2 = \frac{L}{c - v}.$$

显然 $t_1 \lt t_2$：车头光脉冲**先**击中 $M'$ 处的探测器，车尾光脉冲**后**击中它。两者在 $S$ 系中的时间间隔为

$$t_2 - t_1 = \frac{L}{c - v} - \frac{L}{c + v} = \frac{2Lv}{c^2 - v^2} = \frac{2Lv}{c^2}\frac{1}{1 - v^2/c^2}.$$

**第三步：切换至车厢观察者（$S'$ 系）的推断。**"光束击中 $M'$ 的探测器"发生在同一空间点，两束光抵达 $M'$ 的先后次序是客观事实，因此 $S'$ 系也完全同意车头光先到、车尾光后到。依据公设 2，在 $S'$ 系中从车头 $B$ 与车尾 $A$ 传向中点 $M'$ 的两束光具有**完全相同的速率 $c$**，而 $M'$ 到两处焦痕等距。等距、等速却一先一后抵达——车厢观察者被迫得出唯一结论：**在 $S'$ 系中，车头闪电 $B$ 比车尾闪电 $A$ 先发生！**

在低速极限 $v \ll c$ 下（此时时钟变慢与长度收缩的 $O(v^2/c^2)$ 效应尚未显露），记两事件在 $S$ 系的间距为 $\Delta x = x_B - x_A = 2L$，车厢系中两闪电的时间差为

$$\boxed{\;t'_A - t'_B \approx \frac{2Lv}{c^2} = \frac{v\,\Delta x}{c^2} \quad (v \ll c).\;}$$

（在[第 11 章](11-special-relativity-kinematics.md)导出完整 Lorentz 变换后，我们将看到精确公式只多出一个因子 $\gamma = (1 - v^2/c^2)^{-1/2}$，即 $t'_A - t'_B = \gamma\,\frac{v\Delta x}{c^2}$，其与上文 $t_2 - t_1 = \gamma^2\frac{2Lv}{c^2}$ 正好相差时钟变慢的一个 $\gamma$ 因子。）

### 6.3 通往第 11 章的钥匙

同时性的瓦解是一切相对论效应的多米诺第一张牌：

- 测量一根**运动尺子**的长度，操作定义就是"在同一时刻读出尺子两端的位置坐标"。既然不同惯性系对"同一时刻"意见不一，运动长度自然不再是绝对不变量——长度收缩不再是 Lorentz 的动力学补丁，而是时空投影的几何事实；
- 校准异地时钟需要交换光信号，光速不变立即牵动时间流逝速率——时间膨胀由此登场；
- 抛弃 $t' = t$ 后，坐标变换必须把时间与空间线性混合。下一章（[第 11 章](11-special-relativity-kinematics.md)）将直接从 Einstein 两条公设与时空均匀性出发，严密导出 **Lorentz 变换**与四维 Minkowski 时空几何。

## 小结

1. **核心数学冲突**：Galileo 变换 $x' = x - vt,\ t' = t$ 把一维电磁波动方程变为 $(1 - v^2/c^2)\partial_{x'}^2 f + \frac{2v}{c^2}\partial_{x'}\partial_{t'} f - \frac{1}{c^2}\partial_{t'}^2 f = 0$，光速变成各向异性的 $c \mp v$，Maxwell 方程组不具 Galileo 协变性。
2. **实验判决**：恒星光行差（$\alpha \approx v/c$）否定完全拖曳以太；Fizeau 实验测得 $u = c/n + (1 - 1/n^2)v$，暴露以太拖曳模型的荒谬；Michelson–Morley 实验以 $\Delta N = \frac{2L}{\lambda}\frac{v^2}{c^2}$ 的灵敏度测得零结果，给出静止以太的致命一击；de Sitter 双星观测否定发射理论。
3. **概念范式转换**：Lorentz–FitzGerald 长度收缩无法独自解释不等臂干涉实验，也无法消除"磁铁与导体相对运动"的本体论不对称。Einstein 用**狭义相对性原理**与**光速不变原理**取代绝对以太，立刻导出**同时性的相对性**（$\Delta t' \sim -v\Delta x/c^2$）。
4. **下游接口**：[第 11 章](11-special-relativity-kinematics.md)将把两条公设转化为精确的 Lorentz 变换与四维张量语言；第 12 章将把 Maxwell 方程组写成显式 Lorentz 协变形式，彻底消除磁铁–导体问题中的不对称，并与 [QFT 书的协变电磁学](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)无缝衔接。

## 自检问题

**1.** 考察真空无源 Maxwell 旋度方程（高斯制）：$\nabla\times\mathbf E = -\frac{1}{c}\partial_t\mathbf B$ 与 $\nabla\times\mathbf B = \frac{1}{c}\partial_t\mathbf E$（及 $\nabla\cdot\mathbf E = \nabla\cdot\mathbf B = 0$）。在 Galileo 变换 $\mathbf r' = \mathbf r - \mathbf v t,\ t' = t$ 下：（a）证明若令 $\mathbf E' = \mathbf E + \frac{\mathbf v}{c}\times\mathbf B$、$\mathbf B' = \mathbf B$，Faraday 定律形式保持不变；（b）检验同时要求 $\mathbf E' = \mathbf E + \frac{\mathbf v}{c}\times\mathbf B$ 与 $\mathbf B' = \mathbf B - \frac{\mathbf v}{c}\times\mathbf E$ 时，Faraday 定律在 $S'$ 系中会多出哪一项破坏项，并说明为何只要把时间变换修正到一阶 $t' = t - \frac{\mathbf v\cdot\mathbf r}{c^2}$（同时性的相对性！），该一阶破坏项恰好被完全抵消。

<details markdown="1"><summary>点击显示答案</summary>

（a）在 Galileo 变换 $\mathbf r' = \mathbf r - \mathbf v t,\ t' = t$ 下，偏导算符变换为

$$\nabla = \nabla', \qquad \frac{\partial}{\partial t} = \frac{\partial}{\partial t'} - (\mathbf v\cdot\nabla').$$

代入 Faraday 定律 $\nabla\times\mathbf E + \frac{1}{c}\partial_t\mathbf B = 0$：

$$\nabla'\times\mathbf E + \frac{1}{c}\frac{\partial\mathbf B}{\partial t'} - \frac{1}{c}(\mathbf v\cdot\nabla')\mathbf B = 0.$$

对常矢量 $\mathbf v$ 使用矢量恒等式 $\nabla'\times(\mathbf v\times\mathbf B) = \mathbf v(\nabla'\cdot\mathbf B) - (\mathbf v\cdot\nabla')\mathbf B$，结合 $\nabla'\cdot\mathbf B = \nabla\cdot\mathbf B = 0$，有 $-(\mathbf v\cdot\nabla')\mathbf B = \nabla'\times(\mathbf v\times\mathbf B)$。代入上式整理得

$$\nabla'\times\left(\mathbf E + \frac{\mathbf v}{c}\times\mathbf B\right) + \frac{1}{c}\frac{\partial\mathbf B}{\partial t'} = 0.$$

因此，只要取 $\mathbf E' = \mathbf E + \frac{\mathbf v}{c}\times\mathbf B$ 与 $\mathbf B' = \mathbf B$，Faraday 定律形式不变（这正是准静态磁感应情形下磁铁与导体视角等价的数学根源）。

（b）若仿照同样步骤处理 Ampère–Maxwell 定律 $\nabla\times\mathbf B - \frac{1}{c}\partial_t\mathbf E = 0$，因 $\nabla'\cdot\mathbf E = 0$，立得

$$\nabla'\times\left(\mathbf B - \frac{\mathbf v}{c}\times\mathbf E\right) - \frac{1}{c}\frac{\partial\mathbf E}{\partial t'} = 0.$$

这要求 $\mathbf B' = \mathbf B - \frac{\mathbf v}{c}\times\mathbf E$。然而如果同时采用 $\mathbf E' = \mathbf E + \frac{\mathbf v}{c}\times\mathbf B$ 与 $\mathbf B' = \mathbf B - \frac{\mathbf v}{c}\times\mathbf E$，回代到 $S'$ 系的 Faraday 定律，则出现非零剩余项：

$$\nabla'\times\mathbf E' + \frac{1}{c}\frac{\partial\mathbf B'}{\partial t'} = -\frac{1}{c}\frac{\partial\mathbf B}{\partial t'} + \frac{1}{c}\frac{\partial}{\partial t'}\left(\mathbf B - \frac{\mathbf v}{c}\times\mathbf E\right) = -\frac{\mathbf v}{c^2}\times\frac{\partial\mathbf E}{\partial t'} \ne 0.$$

对电磁波而言 $\lvert\mathbf E\rvert = \lvert\mathbf B\rvert$ 且 $\partial_{t'} \sim c\nabla'$，该破坏项量级为 $\frac{v}{c}\nabla' E$，已经是**一阶 $O(v/c)$ 的破坏**！

现在把时间变换修正为 $t' = t - \frac{\mathbf v\cdot\mathbf r}{c^2}$（保留到 $O(v/c)$ 阶）。链式法则给出空间梯度多出一项：

$$\nabla = \nabla' - \frac{\mathbf v}{c^2}\frac{\partial}{\partial t'}, \qquad \frac{\partial}{\partial t} = \frac{\partial}{\partial t'} - (\mathbf v\cdot\nabla').$$

再代入原 Faraday 定律 $\nabla\times\mathbf E + \frac{1}{c}\partial_t\mathbf B = 0$：

$$\nabla'\times\mathbf E - \frac{\mathbf v}{c^2}\times\frac{\partial\mathbf E}{\partial t'} + \frac{1}{c}\frac{\partial\mathbf B}{\partial t'} - \frac{1}{c}(\mathbf v\cdot\nabla')\mathbf B = 0.$$

由于 $\nabla\cdot\mathbf B = 0 \implies \nabla'\cdot\mathbf B = \frac{\mathbf v}{c^2}\cdot\partial_{t'}\mathbf B$，与 $\mathbf v/c$ 相乘仅为 $O(v^2/c^2)$，故在 $O(v/c)$ 精度下仍有 $-(\mathbf v\cdot\nabla')\mathbf B = \nabla'\times(\mathbf v\times\mathbf B) + O(v^2/c^2)$。上式立即重组为

$$\nabla'\times\left(\mathbf E + \frac{\mathbf v}{c}\times\mathbf B\right) + \frac{1}{c}\frac{\partial}{\partial t'}\left(\mathbf B - \frac{\mathbf v}{c}\times\mathbf E\right) = O\!\left(\frac{v^2}{c^2}\right).$$

多出的 $-\frac{\mathbf v}{c^2}\times\partial_{t'}\mathbf E$ 恰好与新定义 $\mathbf B'$ 中的 $-\frac{\mathbf v}{c}\times\mathbf E$ 严丝合缝地抵消！这直接说明：**位移电流与电磁波的对称性在 $O(v/c)$ 阶就强行要求同时性的相对性**；要进一步消去 $O(v^2/c^2)$ 阶余项，就必须引入完整的 Lorentz 因子 $\gamma$。

</details>

**2.** 考察不等臂干涉仪（Kennedy–Thorndike 实验）：两互相垂直的臂长分别为 $L_1$（平行于以太风 $\mathbf v$）与 $L_2$（垂直于以太风），且 $L_1 \ne L_2$。（a）假设仅引入 Lorentz–FitzGerald 长度收缩 $L_{1,\text{eff}} = L_1\sqrt{1 - v^2/c^2}$，但不引入时间膨胀，求两臂往返时间差 $\Delta t = t_1 - t_2$；（b）半年后地球公转速度改变，以太风速率从 $v_1$ 变为 $v_2$，计算不旋转仪器时干涉条纹的漂移量（展开到 $O(v^2/c^2)$）；（c）证明只有再补上时钟变慢（光源频率 $\nu = \nu_0\sqrt{1 - v^2/c^2}$），才能消除这一季节漂移。

<details markdown="1"><summary>点击显示答案</summary>

（a）代入收缩后的平行臂长 $L_{1,\text{eff}} = L_1\sqrt{1 - v^2/c^2}$，两臂往返时间分别为

$$t_1 = \frac{2L_{1,\text{eff}}/c}{1 - v^2/c^2} = \frac{2L_1}{c\sqrt{1 - v^2/c^2}}, \qquad t_2 = \frac{2L_2}{c\sqrt{1 - v^2/c^2}}.$$

因此时间差为

$$\Delta t(v) = t_1 - t_2 = \frac{2(L_1 - L_2)}{c\sqrt{1 - v^2/c^2}}.$$

当 $L_1 = L_2$（Michelson–Morley）时 $\Delta t \equiv 0$；但当 $L_1 \ne L_2$ 时，$\Delta t(v)$ 依然显式依赖速率 $v$。

（b）将 $(1 - v^2/c^2)^{-1/2} = 1 + \frac{1}{2}\frac{v^2}{c^2} + O(v^4/c^4)$ 展开，以太风速率由 $v_1$ 变为 $v_2$ 时，时间差变化为

$$\delta(\Delta t) = \Delta t(v_2) - \Delta t(v_1) \approx \frac{L_1 - L_2}{c}\frac{v_2^2 - v_1^2}{c^2}.$$

若没有时间膨胀（光源频率始终为固有频率 $\nu_0 = c/\lambda_0$），则对应的干涉条纹漂移数为

$$\Delta N = \nu_0\,\delta(\Delta t) \approx \frac{L_1 - L_2}{\lambda_0}\frac{v_2^2 - v_1^2}{c^2} \ne 0.$$

1932 年 Kennedy 与 Thorndike 用 $L_1 - L_2 \approx 16\,\mathrm{cm}$ 的超高稳定度石英干涉仪持续观测数月，测得零漂移。

（c）干涉条纹由两束光到达屏时的**相位差** $\Delta\phi = 2\pi\nu\,\Delta t$ 决定。若再补充时间膨胀假说，在以太系看来，以速率 $v$ 运动的光源内部原子钟变慢，发出的光频率降低为 $\nu(v) = \nu_0\sqrt{1 - v^2/c^2}$。于是相位差对应的波长数为

$$N = \nu(v)\,\Delta t(v) = \nu_0\sqrt{1 - \frac{v^2}{c^2}}\cdot\frac{2(L_1 - L_2)}{c\sqrt{1 - v^2/c^2}} = \frac{2(L_1 - L_2)}{\lambda_0},$$

因子 $\sqrt{1 - v^2/c^2}$ 精确约去，$N$ 与 $v$ 完全无关。这说明单一的长度收缩补丁远远不够，必须连同时间膨胀一起引入——合起来正好指向完整的 Lorentz 变换。

</details>

**3.** 用双星观测定量检验发射理论（假设光相对发射时刻光源的速度恒为 $c$）。考虑一颗做圆周轨道运动的恒星，轨道周期为 $T$、轨道速率为 $v \ll c$，轨道面与地球视线平行，系统距地球距离为 $D$。（a）比较恒星远离地球运动（速度 $-v$）时发出的光与半个周期后朝向地球运动（速度 $+v$）时发出的光到达地球的时刻之差 $\Delta t_{\text{arr}}$；（b）给出后发出的光追上甚至超越先发出的光（产生"鬼影"）的判据；（c）代入 $T = 10\,\text{天}$、$v = 30\,\mathrm{km/s}$、$D = 100\,\text{光年}$，验证该判据是否已被大幅突破。

<details markdown="1"><summary>点击显示答案</summary>

（a）取双星轨道平面内两个视向速度最大的位置（此时恒星分别位于轨道左右两端，到地球的距离均为 $D$）。按发射理论：在 $t_1 = 0$ 时恒星以速率 $v$ 远离地球，发出的光速为 $c - v$；半个周期后 $t_2 = T/2$ 恒星以速率 $v$ 朝向地球，发出的光速为 $c + v$。两束光到达地球的时刻分别为

$$t_{\text{arr},1} = \frac{D}{c - v}, \qquad t_{\text{arr},2} = \frac{T}{2} + \frac{D}{c + v}.$$

两束光到达地球的时间差为

$$\Delta t_{\text{arr}} = t_{\text{arr},2} - t_{\text{arr},1} = \frac{T}{2} - D\left(\frac{1}{c - v} - \frac{1}{c + v}\right) = \frac{T}{2} - \frac{2Dv}{c^2 - v^2} \approx \frac{T}{2} - \frac{2Dv}{c^2}.$$

（b）若 $\Delta t_{\text{arr}} \le 0$，则晚半个周期发出的光会同时甚至更早抵达地球，观测者将在天空中同时看到同一颗恒星处于不同轨道位置的"鬼影"，并且表观运动会违反 Kepler 定律。出现该现象的条件为

$$\frac{2Dv}{c^2} \ge \frac{T}{2} \;\Longleftrightarrow\; \frac{4Dv}{c^2 T} \ge 1.$$

（c）代入数值计算。注意到 $D = 100\,\text{光年} \implies D/c = 100\times 365.25\,\text{天} \approx 3.65\times 10^4\,\text{天}$，而 $v/c = (30\,\mathrm{km/s})/(3\times 10^5\,\mathrm{km/s}) = 10^{-4}$。因此时间追赶量为

$$\frac{2Dv}{c^2} = 2\cdot\frac{D}{c}\cdot\frac{v}{c} \approx 2 \times 3.65\times 10^4\,\text{天} \times 10^{-4} \approx 7.3\,\text{天}.$$

这已经大于半周期 $T/2 = 5\,\text{天}$，判据比值 $\frac{4Dv}{c^2 T} \approx 1.46 \gt 1$。银河系中大量距离达数千光年、周期仅数天的密近双星若服从发射理论，其光变与视向速度曲线将彻底混乱成无法辨认的叠影；实际观测却严格符合简洁的 Kepler 轨道，直接证伪了发射理论。

</details>

**4.** 在 Fizeau 流水拖拽实验中，两束相干光分别沿顺流和逆流方向穿过总长度为 $L$、流速为 $v$、折射率为 $n$ 的水柱后发生干涉。（a）设一般拖曳形式为 $u_\pm = c/n \pm fv$，求两束光的时间差 $\Delta t = t_{\text{逆}} - t_{\text{顺}}$（展开到 $O(v/c)$），并分别写出完全静止以太（$f = 0$）、完全拖曳（$f = 1$）与 Fresnel 部分拖曳（$f = 1 - 1/n^2$）的结果；（b）从相对论速度叠加公式 $u_\pm = \frac{c/n \pm v}{1 \pm v/(nc)}$ 导出 $O(v/c)$ 阶的 $f$；（c）解释 $n \to 1$ 与 $n \gg 1$ 两个极限下 $f$ 的物理含义。

<details markdown="1"><summary>点击显示答案</summary>

（a）两束光穿过水柱的传播时间差为

$$\Delta t = t_{\text{逆}} - t_{\text{顺}} = \frac{L}{c/n - fv} - \frac{L}{c/n + fv} = \frac{2Lfv}{(c/n)^2 - f^2v^2} = \frac{2Ln^2 f v}{c^2} + O\!\left(\frac{v^3}{c^3}\right).$$

代入三种假说：

- 完全静止以太（$f = 0$）：$\Delta t = 0$，条纹不动；
- 完全拖曳以太（$f = 1$）：$\Delta t \approx \frac{2Ln^2 v}{c^2}$；
- Fresnel 部分拖曳（$f = 1 - 1/n^2$）：$\Delta t \approx \frac{2L(n^2 - 1)v}{c^2}$。

（b）对相对论速度叠加公式做 $v/c \ll 1$ 泰勒展开：

$$u_\pm = \frac{c/n \pm v}{1 \pm \dfrac{v}{nc}} = \left(\frac{c}{n} \pm v\right)\left[1 \mp \frac{v}{nc} + O\!\left(\frac{v^2}{c^2}\right)\right] = \frac{c}{n} \pm v \mp \frac{v}{n^2} + O\!\left(\frac{v^2}{c}\right) = \frac{c}{n} \pm \left(1 - \frac{1}{n^2}\right)v + O\!\left(\frac{v^2}{c}\right).$$

立即读出 $f = 1 - 1/n^2$，与实验完全一致。（注：更精确的处理还要计入流水多普勒频移引起的色散修正项 $-\frac{\omega}{n}\frac{\mathrm{d}n}{\mathrm{d}\omega}$，这在 20 世纪初的 Zeeman 精密测量中也得到了证实。）

（c）两个极限的物理图像极为清晰：

- **$n \to 1$（真空极限）**：$f = 1 - 1/n^2 \to 0$，意味着真空中不存在任何"拖曳"，光速严格保持 $c$ 不变；
- **$n \gg 1$（慢光极限）**：$f = 1 - 1/n^2 \to 1$。此时光在介质中的固有速度 $c/n \ll c$，属于非相对论慢信号，相对论速度叠加退化为普通的 Galileo 速度叠加 $u_\pm \approx c/n \pm v$，自然表现为"完全随水漂移"。

</details>

**5.** 反向考察同时性的相对性与因果律：（a）在火车思想实验中，改为车厢中点 $M'$ 在 $t' = 0$ 发出一个闪光脉冲，照亮车尾 $A$ 与车头 $B$（故在 $S'$ 系中 $A, B$ 两事件同时发生）。设站台系 $S$ 测得车厢总长为 $L$，求 $S$ 系中闪光照亮 $A$ 与 $B$ 的时刻 $t_A, t_B$ 及时间差 $t_B - t_A$，并验证与正文情形的对称性；（b）假设存在某种速率为 $u \gt c$ 的超光速信号，在 $S$ 系中于 $t_1 = 0, x_1 = 0$ 发出，于 $t_2 = \Delta t \gt 0, x_2 = u\Delta t$ 被接收。利用一阶时间变换 $\Delta t' \approx \Delta t - \frac{v\Delta x}{c^2}$（在精确 Lorentz 变换中仅多乘正因子 $\gamma \gt 0$，不改变符号），证明总存在某个惯性系 $S'$（满足 $v \lt c$）看到信号"先被接收、后被发出"，从而破坏因果顺序。

<details markdown="1"><summary>点击显示答案</summary>

（a）在站台系 $S$ 中，设 $t = 0$ 时中点 $M'$ 位于 $x = 0$，则车尾 $A$ 与车头 $B$ 的轨迹为 $x_A(t) = -L/2 + vt$、$x_B(t) = +L/2 + vt$。向左右发出的两束光以速率 $c$ 传播，满足：

- 左行光到达车尾 $A$：$-ct_A = -L/2 + vt_A \implies t_A = \dfrac{L}{2(c + v)}$；
- 右行光到达车头 $B$：$+ct_B = +L/2 + vt_B \implies t_B = \dfrac{L}{2(c - v)}$。

显然 $t_A \lt t_B$：在站台系 $S$ 看来，**车尾 $A$ 先被照亮，车头 $B$ 后被照亮**，时间差为

$$t_B - t_A = \frac{L}{2}\left(\frac{1}{c - v} - \frac{1}{c + v}\right) = \frac{Lv}{c^2 - v^2}.$$

对称性检验：正文中 $S$ 系同时的闪电，被沿 $+x$ 运动的 $S'$ 系看成"前端 $B$ 先、后端 $A$ 后"；本题中 $S'$ 系同时的照亮事件，被相对于 $S'$ 沿 $-x'$ 运动的 $S$ 系看成"$A$ 先、$B$ 后"——而沿着 $S$ 的运动方向（$-x'$），$A$ 正是前端、$B$ 正是后端！两者在互换参考系并做 $v \to -v$ 下完全对称，完美体现相对性原理。

（b）对发射事件与接收事件，在 $S$ 系有 $\Delta t \gt 0$、$\Delta x = u\Delta t$。代入 $S'$ 系的时间间隔公式（精确公式为 $\Delta t' = \gamma(\Delta t - v\Delta x/c^2)$，因 $\gamma \gt 0$，符号完全由括号决定）：

$$\Delta t' = \gamma\left(\Delta t - \frac{v\cdot u\Delta t}{c^2}\right) = \gamma\,\Delta t\left(1 - \frac{uv}{c^2}\right).$$

若信号超光速（$u \gt c$），则临界速度 $v_c = c^2/u \lt c$。于是总可以选取一个物理上允许的惯性系，其速度满足

$$\frac{c^2}{u} \lt v \lt c.$$

在该参考系中，$uv/c^2 \gt 1$，故 $\Delta t' \lt 0$：观察者 $S'$ 看到信号先被接收、后被发出！如果再允许 $S'$ 发回一束超光速信号，甚至能在原发射事件之前把信息送回发射者手中（祖父悖论）。相反，只要一切因果信号满足 $u \le c$，对所有惯性系 $v \lt c$ 恒有 $uv/c^2 \lt 1$，从而 $\Delta t' \gt 0$ 永远保持不变。因此，**同时性的相对性与因果律合在一起，强制要求真空光速 $c$ 是一切信息传递的上限**。

</details>

## 参考

- Griffiths《Introduction to Electrodynamics》§12.1.1–12.1.2（Einstein 公设、同时性的相对性与历史实验简述）。
- Jackson《Classical Electrodynamics》§11.1–11.2（历史背景、Michelson–Morley、Kennedy–Thorndike、Fizeau 与 de Sitter 实验的精确评述）。
- Landau & Lifshitz 卷 2《场论》§1（相互作用的传播速度与相对性原理，从最小公理直接进入相对论运动学的经典写法）。
- 上游：[第 6 章](06-induction-displacement-current.md)、[第 8 章](08-electromagnetic-waves.md)、[理论力学第 1 章](../../classical-mechanics/docs/01-newtonian-mechanics-review.md)、[理论力学第 5 章](../../classical-mechanics/docs/05-least-action-principle.md)。
- 下游：[第 11 章](11-special-relativity-kinematics.md)（Lorentz 变换与四维矢量）、第 12 章（电动力学的协变形式）、[QFT 书协变电磁学](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)。
