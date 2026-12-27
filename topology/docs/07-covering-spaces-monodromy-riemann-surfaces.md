# 覆叠空间、单值性、黎曼面与 Riemann–Hurwitz 公式

> **路线图位置**：拓扑学 · 第三部分（低维流形拓扑与几何）· 第 7 章
> **前置知识**：[第 2 章 曲面、亏格与基本群](./02-surfaces-genus-fundamental-group.md)、[抽象代数第 5 章 伽罗瓦理论](../../abstract-algebra/docs/05-galois-theory.md)、[代数几何第 2、9 章（椭圆曲线与层上同调）](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)。
> **学习目标**：从维度与拓扑本质看透“为何复变函数有多值性而实函数没有”；掌握**单值性作用（monodromy）**、**覆叠空间分类定理**（作为拓扑学的伽罗瓦理论）及万有覆叠 $\exp\colon\mathbb{C}\to\mathbb{C}^*$；理解层论里的**芽（germ）与平展空间（étale space）**如何宣告“多值函数根本不存在”；亲手缝合 $\sqrt{z}$、椭圆曲线与超椭圆曲线的紧致黎曼面，**完整证明 Riemann–Hurwitz 公式**并推出次数-亏格公式 $g = \frac{(d-1)(d-2)}{2}$。

---

## 1. 一句话总结

**复变函数的“多值性”绝不是复数的代数怪癖，而是二维拓扑与解析刚性联手制造的错觉：实数轴去掉原点就断成两半，无法绕洞行走；复平面去掉原点却仍连通且 $\pi_1(\mathbb{C}\setminus\{0\}) \cong \mathbb{Z}$——只要把定义域从错误的 $\mathbb{C}$ 换成覆叠空间（黎曼面 / 层的平展空间），一切多值函数立刻变成干净的单值全纯函数，并由 Riemann–Hurwitz 公式精确算出它的亏格 $g$！**

---

## 2. 维度、单值性与“绕洞置换”

其实在实代数里，$y^2 = x$（$x \gt 0$）也同样有两个根 $\pm\sqrt{x}$。那为什么我们在微积分里从来不觉得 $\sqrt{x}$ 有“绕一圈变号”的多值危机？

- **一维实轴 $\mathbb{R}$**：挖掉奇点 $0$ 后，空间**断开**成两个互不相通的开区间 $(-\infty, 0) \sqcup (0, +\infty)$！你不可能在定义域内画一条连续闭合回路绕过 $0$，因此可以安安心心地选定正支 $\sqrt{x} \gt 0$。
- **二维复平面 $\mathbb{C} \cong \mathbb{R}^2$**：挖掉奇点 $0$ 后，空间**依然连通**，却不再单连通——基本群为 **$\pi_1(\mathbb{C}\setminus\{0\}) \cong \mathbb{Z}$**（[第 2 章](./02-surfaces-genus-fundamental-group.md)）！

现在再加上复变函数的**解析延拓刚性**（局部泰勒级数唯一决定整条路径上的函数值）：
1. **平方根 $w = \sqrt{z}$**：从 $z = 1$ 的主支 $w = +1$ 出发，沿单位圆 $z(\theta) = e^{i\theta}$ 逆时针走一圈（$\theta\colon 0 \to 2\pi$），函数值连续演化为 $w(\theta) = e^{i\theta/2}$。回到终点 $z = 1$ 时，函数值竟翻成了 **$w(2\pi) = e^{i\pi} = -1$**！再绕第二圈才回到 $+1$！
2. **对数 $w = \ln z$**：沿 $z(\theta) = e^{i\theta}$ 每绕原点一圈，函数值就永久增加 $+2\pi i$，绕无穷多圈都不会回到原点！

**单值性作用（Monodromy）**：设 $\mathcal{F}_{b_0}$ 是基点 $b_0$ 附近所有局部全纯分支的集合。沿着任意闭路 $[\gamma] \in \pi_1(B, b_0)$ 做解析延拓，都会把分支集合 $\mathcal{F}_{b_0}$ **双射置换**一次！这就定义了一个群同态（即**单值性表示**）：

$$\boxed{\;\rho\colon \pi_1(B, b_0) \longrightarrow \operatorname{Sym}(\mathcal{F}_{b_0}).\;}$$

- 对 $w = \sqrt{z}$：$\mathbb{Z} \twoheadrightarrow \mathbb{Z}/2\mathbb{Z}$（生成元 $1$ 把两个分支 $\{+\sqrt{z}, -\sqrt{z}\}$ 对换！）；
- 对 $w = \ln z$：$\mathbb{Z} \xrightarrow{\sim} \mathbb{Z}$（生成元 $1$ 把第 $k$ 支平移到第 $k+1$ 支！）。

---

## 3. 覆叠空间分类定理：拓扑学的伽罗瓦理论

**Riemann 的核心洞见**：“根本没有什么多值函数，只是你选错了定义域！”把函数各个分支铺开成一张张“楼层”，沿正确边界粘起来，就得到了底空间 $X$ 的一个**覆叠空间（covering space）** $p\colon \widetilde{X} \twoheadrightarrow X$（每一点 $x\in X$ 都有邻域 $U$，使得原像 $p^{-1}(U)$ 是一族互不相交的开片之并，每一片都经 $p$ 同胚映回 $U$）。

### 3.1 万有覆叠与一般子群对应

对于局部道路连通且半局部单连通的空间 $X$（一切流形都满足！），存在唯一的单连通覆叠空间 $\widetilde{X}_{\mathrm{univ}} \to X$，称为**万有覆叠空间（universal cover）**。

**范例——$\ln z$ 的天然定义域**：考察全纯指数映射

$$\exp\colon \mathbb{C} \longrightarrow \mathbb{C}^*, \qquad w \longmapsto z = e^w.$$

这恰好是 $\mathbb{C}^* = \mathbb{C}\setminus\{0\}$ 的**万有覆叠空间**（将复平面卷成无限层螺旋楼梯！）。在楼上 $\mathbb{C}$ 里，函数 $w$ 本身就是**最干净的单值全局全纯函数**！

**覆叠空间分类定理（与伽罗瓦理论的惊天对偶！）**：
在“保持基点的连通覆叠空间 $p\colon (\widetilde{X}, \tilde x_0) \to (X, x_0)$”与“基本群的子群 $H \le \pi_1(X, x_0)$”之间存在严格的一一对应（$H = p_*\pi_1(\widetilde{X}, \tilde x_0)$）！而且：
- **正规子群 $\iff$ 正规（Galois）覆叠**：此时**覆叠变换群（deck transformation group）** $\operatorname{Deck}(\widetilde{X}/X) := \{\varphi\colon \widetilde{X}\xrightarrow{\sim}\widetilde{X} \colon p\circ\varphi = p\}$ 传递作用在每根纤维上，且精确同构于商群：

$$\boxed{\;\operatorname{Deck}(\widetilde{X}/X) \;\cong\; \pi_1(X, x_0) / H!}$$

**对照[抽象代数第 5 章](../../abstract-algebra/docs/05-galois-theory.md)的伽罗瓦理论字典**（这绝非比喻，而是 Grothendieck 发现的严格数学同构！）：

| 拓扑学（覆叠空间） | 代数学（伽罗瓦理论） | $\sqrt{z}$ / $w^2 - z = 0$ 实例 |
| --- | --- | --- |
| 底空间 $X$ | 基域 $K$ | $\mathbb{C}^*$ / 函数域 $\mathbb{C}(z)$ |
| 连通覆叠 $\widetilde{X} \to X$ | 域扩张 $L / K$ | 两叶覆叠 / $\mathbb{C}(z)[\sqrt{z}]$ |
| 万有覆叠 $\widetilde{X}_{\mathrm{univ}}$ | 可分闭包 $K^{\mathrm{sep}}$ | $\mathbb{C}$（对 $\mathbb{C}^*$） |
| 基本群 $\pi_1(X, x_0)$ | 绝对伽罗瓦群 $G_K$ | $\mathbb{Z}$ / $\operatorname{Gal}(\overline{\mathbb{C}(z)}/\mathbb{C}(z))$ |
| 正规覆叠变换群 $\operatorname{Deck}(\widetilde{X}/X)$ | 伽罗瓦群 $\operatorname{Gal}(L/K)$ | $\mathbb{Z}/2\mathbb{Z}$（换页 $w \mapsto -w$） |

（这就是为什么在[代数几何第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)里，Grothendieck 能把基本群推广为纯代数的**平展基本群 $\pi_1^{\text{ét}}$**，把覆叠空间和伽罗瓦扩张彻底融为一体！）

---

## 4. 层论高观点：芽（Germ）与平展空间（Étale Space）

即便函数不是由简单代数方程 $P(z,w)=0$ 给出（比如一般超几何函数或 $\Gamma$ 函数积分），我们还能用[代数几何第 9 章](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)的**层（sheaf）**语言一次性给出最本质的定义：

1. **芽（germ）与茎（stalk）**：固定一点 $p \in \mathbb{C}$。如果两个在 $p$ 某邻域内全纯的函数 $f, g$ 在更小的邻域上完全相等，就把它们视为同一个等价类 $[f]_p$，称为 $f$ 在 $p$ 处的**全纯函数芽（germ）**。点 $p$ 处全体芽构成一个环，称为全纯函数层 $\mathcal{O}$ 在 $p$ 的**茎（stalk）** $\mathcal{O}_p$（本质上就是收敛幂级数环 $\mathbb{C}\{z - p\}$！）。
2. **平展空间（étale space）**：把复平面上**每一个点**的茎都竖直摆在它头顶上，拼成不交并：

$$\operatorname{Ét}(\mathcal{O}) := \bigsqcup_{p \in \mathbb{C}} \mathcal{O}_p, \qquad \pi([f]_p) := p.$$

给它装上自然拓扑（每个局部全纯函数 $f\in\mathcal{O}(U)$ 扫出的曲线 $\{[f]_q \colon q\in U\}$ 宣布为开集！），投影 $\pi\colon \operatorname{Ét}(\mathcal{O}) \to \mathbb{C}$ 成为一个**局部同胚**！

**“多值函数”的终极定义**：一个解析延拓得到的“完整多值解析函数”，**严格就是 $\operatorname{Ét}(\mathcal{O})$ 中的一个连通分支 $C$**（连同在 $C$ 上天然单值的求值函数 $[f]_p \mapsto f(p)$）！沿着路径做解析延拓，不过是在平展空间里顺着唯一的连续提升路径散步；所谓“多值”，纯粹是因为投影 $\pi\colon C \to \mathbb{C}$ 是**多对一**的！

---

## 5. 从割线缝合到紧致黎曼面与 Riemann–Hurwitz 公式

把复平面 $\mathbb{C}$ 补上无穷远点 $\infty$ 紧致化成**黎曼球面** $\mathbb{CP}^1 \cong S^2$。一个非恒定全纯映射 $f\colon X \to Y$（在两个紧致黎曼面之间）就像“允许在有限个**分歧点（branch points）**处几张页黏合在一起”的覆叠——称为**分歧覆叠（branched covering）**！在每一点 $p \in X$ 附近，选适当的局部全纯坐标 $z, w$，$f$ 总是写成幂函数 **$w = z^{e_p}$**，正整数 $e_p \ge 1$ 称为 $p$ 处的**分歧指数（ramification index）**（$e_p = 1$ 即普通未分歧点；$e_p \ge 2$ 即分歧点！）。

### 5.1 动手“缝”出亏格 $g$：三个经典例子

1. **$w^2 = z$（$g = 0$ 球面）**：把两张黎曼球面沿割线 $[0, \infty]$ 剪开，按“左唇缝右唇、右唇缝左唇”十字交叉粘合！直觉：每张剪开的球面拓扑上是一个**圆盘**，两个圆盘沿边界圆周粘在一起，精确得出一个**新球面 $S^2$（亏格 $g = 0$）**！
2. **$w^2 = z(z-1)(z-\lambda)$（$g = 1$ 椭圆曲线/环面）**：共 $4$ 个分歧点 $0, 1, \lambda, \infty$（检验 $\infty$：换元 $u = 1/z$ 得 $w^2 = u^{-3}(1-u)(1-\lambda u)$，乘 $u^4$ 得 $(u^2 w)^2 = u(1-u)(1-\lambda u)$，在 $u=0$ 处确为奇数次零点，故 **$\infty$ 是第 4 个分歧点！**）。两张球面各自沿 $[0,1]$ 和 $[\lambda,\infty]$ 剪开两道口子，每张变成一个**圆筒（圆柱面）**！把两个圆筒的两端圆周交叉粘起来，精确得出一个**甜甜圈（环面 $T^2$，亏格 $g = 1$）**！
3. **一般超椭圆曲线 $w^2 = \prod_{j=1}^{2g+2}(z - e_j)$（亏格 $g$）**：$2g + 2$ 个互异分歧点配对成 $g + 1$ 条不交割线，两张剪开 $g+1$ 个洞的球面沿 $g+1$ 条圆周粘合，精准缝出 **$g$ 个洞的曲面 $\Sigma_g$**！

### 5.2 Riemann–Hurwitz 公式的完整证明

**定理（Riemann–Hurwitz 公式）**：设 $f\colon X \to Y$ 是两个紧致黎曼面（亏格分别为 $g$ 和 $g_0$）之间次数（页数）为 $d$ 的非恒定全纯映射。则：

$$\boxed{\;2g - 2 = d\,(2g_0 - 2) + \sum_{p \in X} (e_p - 1).}$$

**完整证明（仅需 Euler 示性数 $\chi = V - E + F = 2 - 2g$！）**：
在底曲面 $Y$ 上取一个足够细的三角剖分，**使得所有分歧值（$f$ 映射分歧点的像）都落在顶点集合里**！记底三角剖分的顶点数、边数、面数为 $(V_0, E_0, F_0)$，故 $V_0 - E_0 + F_0 = 2 - 2g_0$。

现在把整个三角剖分经 $f^{-1}$ **拉回**到楼上曲面 $X$ 上，数 $(V, E, F)$：
- **面数 $F$**：每个三角形内部无任何分歧点，被精确拷贝 $d$ 份 $\implies$ **$F = d\, F_0$**！
- **边数 $E$**：每条边内部无任何分歧点，被精确拷贝 $d$ 份 $\implies$ **$E = d\, E_0$**！
- **顶点数 $V$**：对于底面上的普通顶点 $q$，原像恰好有 $d$ 个点；对于分歧值 $q$，因为每个原像点 $p \in f^{-1}(q)$ 吸收了 $e_p$ 张页（满足 $\sum_{p\in f^{-1}(q)} e_p = d$！），所以原像顶点数少了 $\sum_{p\in f^{-1}(q)} (e_p - 1)$ 个！汇总所有底顶点得：

$$V = d\, V_0 - \sum_{p \in X} (e_p - 1)!$$

代入 Euler 示性数公式 $2 - 2g = V - E + F$：

$$2 - 2g = d(V_0 - E_0 + F_0) - \sum_{p\in X}(e_p - 1) = d(2 - 2g_0) - \sum_{p\in X}(e_p - 1).$$

两边同乘 $-1$，**Riemann–Hurwitz 公式证毕！**

**两大经典算例一行验证**：
1. **超椭圆曲线 $w^2 = \prod_{j=1}^{2g+2}(z - e_j)$**：投到 $z \in \mathbb{CP}^1$（$g_0 = 0,\; d = 2$），共 $2g + 2$ 个分歧点且各 $e_p = 2$，代入得 $2g_X - 2 = 2(-2) + (2g + 2)(2 - 1) = 2g - 2 \implies g_X = g$！
2. **Fermat 曲线 $x^d + y^d = 1$（经典次数-亏格公式！）**：投到 $x \in \mathbb{CP}^1$（$g_0 = 0$，页数为 $d$）。什么时候 $d$ 个 $y$ 根重合？仅当 $1 - x^d = 0$（共 $d$ 个分歧值 $x = \zeta_d^k$，每个处只有唯一原像 $y = 0$ 故 **$e_p = d$**！）；检查 $x = \infty$：令 $x = 1/u, y = v/u$ 得 $1 + v^d = u^d$，在 $u=0$ 处有 $d$ 个互异根 $v = e^{i\pi(2k+1)/d}$，**$\infty$ 处完全非分歧！** 代入公式：

$$2g - 2 = d(-2) + d\,(d - 1) = d^2 - 3d \implies 2g = d^2 - 3d + 2 = (d-1)(d-2) \implies \boxed{\;g = \frac{(d - 1)(d - 2)}{2}!}$$

### 5.3 亏格 $g$ 为何统治积分与算术？

| 亏格 $g$ | 典型曲线 | 几何与曲率 | 积分与函数 | 有理点（[数论第 20 章](../../number-theory/docs/20-diophantine-approximation-transcendence.md)） |
| --- | --- | --- | --- | --- |
| **$g = 0$** | $w^2 = 1 - z^2$（球面） | 正曲率 ($K=+1$) | $\int\frac{\mathrm{d}z}{\sqrt{1-z^2}} = \arcsin z$（初等三角反函数！） | 空或无穷多（有理参数化） |
| **$g = 1$** | $w^2 = z^3 - z$（环面） | 零曲率 ($K=0$) | 环面有 **2 条独立闭路** $\Rightarrow$ 2 个线性无关周期 $\omega_1,\omega_2$ $\Rightarrow$ **双周期椭圆函数**！ | 有限生成阿贝尔群（Mordell–Weil / BSD） |
| **$g \ge 2$** | $w^2 = z^5 - z$（多孔环面） | 负曲率 ($K=-1$) | 不可用双周期函数表示，进入**自守函数**世界 | **恒有限！**（Faltings 定理） |

---

## 小结

- **多值性的根源**：一维 $\mathbb{R}\setminus\{0\}$ 断开，二维 $\mathbb{C}\setminus\{0\}$ 连通且 $\pi_1=\mathbb{Z}$；解析延拓刚性带来单值性群作用 $\pi_1(B)\to\operatorname{Sym}(\mathcal{F})$。
- **覆叠与伽罗瓦对偶**：连通覆叠对应 $\pi_1$ 的子群，正规覆叠满足 $\operatorname{Deck}(\widetilde{X}/X)\cong\pi_1/H$，是域扩张伽罗瓦群 $\operatorname{Gal}(L/K)$ 的拓扑双胞胎；层论里解析函数就是平展空间 $\operatorname{Ét}(\mathcal{O})$ 的连通分支。
- **Riemann–Hurwitz 公式**：$2g - 2 = d(2g_0 - 2) + \sum(e_p - 1)$，通过三角剖分直接数出来，一行验证超椭圆曲线与 Fermat 曲线次数-亏格公式 $g = (d-1)(d-2)/2$。
- **通向下一章**：亏格 $g=0, 1, \ge 2$ 精确划分出三种常曲率几何——下一章[单值化定理与双曲曲面](./08-uniformization-hyperbolic-surfaces-teichmuller.md)将证明这绝非巧合！

---

## 自检问题

1. **用第 2 节的单值性作用分析三元函数 $w = \sqrt{z(z-1)}$ 的分支点：当 $z$ 分别绕 $0$ 一圈、绕 $1$ 一圈、以及同时绕 $0$ 和 $1$ 的大圆一圈时，分支 $\{+w, -w\}$ 如何变化？这如何立刻解释为何 $\infty$ *不是*它的分歧点？**

<details markdown="1">
<summary>点击显示答案</summary>

写极坐标 $z = r_0 e^{i\theta_0}$、$z - 1 = r_1 e^{i\theta_1}$，于是 $w = \sqrt{r_0 r_1}\, e^{i(\theta_0 + \theta_1)/2}$：
1. **只绕 $0$ 一圈**（$\theta_0\to\theta_0+2\pi,\; \theta_1\to\theta_1$）：$w$ 乘上 $e^{i\pi} = -1$（**两分支互换！** 故 $0$ 是分歧点）；
2. **只绕 $1$ 一圈**（$\theta_0\to\theta_0,\; \theta_1\to\theta_1+2\pi$）：$w$ 乘上 $e^{i\pi} = -1$（**两分支互换！** 故 $1$ 是分歧点）；
3. **沿大圆同时绕 $0$ 和 $1$ 一圈**（等价于在黎曼球面上绕 $\infty$ 一圈！此时 $\theta_0\to\theta_0+2\pi$ 且 $\theta_1\to\theta_1+2\pi$）：$w$ 乘上 $e^{i(2\pi+2\pi)/2} = e^{2\pi i} = \mathbf{+1}$！（**完全复原，无任何置换！** 故 $\infty$ 处两张页各自独立闭合，**绝不是分歧点**！）

（验算 Riemann–Hurwitz：仅 $0, 1$ 两个分歧点各 $e_p=2$，故 $2g-2 = 2(-2)+2 = -2 \implies g = 0$！）

</details>

2. **用单值化/割线方法检验 $w^3 = z(z-1)(z-2)$（3 叶分歧覆叠！）的黎曼面亏格 $g$（别忘了先检查 $\infty$ 是否为分歧点！）。**

<details markdown="1">
<summary>点击显示答案</summary>

页数 $d = 3$，投到底空间 $\mathbb{CP}^1$（$g_0 = 0$）。
- 有限分歧点：$z = 0, 1, 2$ 处各为单零点，绕一圈相位增加 $2\pi/3$，三张页按 $3$-轮换 $(123)$ 循环置换，故每处只有 $1$ 个原像且 **$e_p = 3$**！（各贡献 $e_p - 1 = 2$。）
- 检查 $z = \infty$：令 $u = 1/z$，方程为 $w^3 = u^{-3}(1-u)(1-2u)$，定义新坐标 $\tilde w := uw$ 得 $\tilde w^3 = (1-u)(1-2u)$！在 $u = 0$ 处右侧等于 $1 \ne 0$，拥有 $3$ 个互异立方根 $1, \omega, \omega^2$，故 **$\infty$ 处完全非分歧！**

代入 Riemann–Hurwitz 公式：

$$2g - 2 = 3(-2) + (2 + 2 + 2) = -6 + 6 = 0 \implies \mathbf{g = 1}!$$

（这竟又是一条**椭圆曲线**！一个隐蔽的环面！）

</details>

3. **为什么对覆叠映射 $\exp\colon \mathbb{C} \to \mathbb{C}^*$，它的覆叠变换群 $\operatorname{Deck}(\mathbb{C}/\mathbb{C}^*)$ 同构于 $\mathbb{Z}$？并验证它确实匹配 $\pi_1(\mathbb{C}^*) \cong \mathbb{Z}$。**

<details markdown="1">
<summary>点击显示答案</summary>

一个全纯/连续自同胚 $\varphi\colon \mathbb{C} \to \mathbb{C}$ 属于 $\operatorname{Deck}(\mathbb{C}/\mathbb{C}^*)$ 当且仅当对所有 $w \in \mathbb{C}$ 都有 $e^{\varphi(w)} = e^w$，即 $e^{\varphi(w) - w} = 1$！

于是连续函数 $\frac{\varphi(w) - w}{2\pi i}$ 在连通空间 $\mathbb{C}$ 上只取**整数值 $\mathbb{Z}$**，必为**常数 $k \in \mathbb{Z}$**！因此全部覆叠变换正是平移族：

$$\varphi_k(w) = w + 2\pi i k \qquad (k \in \mathbb{Z})!$$

复合律为 $\varphi_{k_1}\circ\varphi_{k_2} = \varphi_{k_1+k_2}$，显然同构于加法群 $(\mathbb{Z}, +) = \pi_1(\mathbb{C}^*) / \{0\}$（因为 $\mathbb{C}$ 单连通，故子群 $H = \pi_1(\mathbb{C}) = \{0\}$！）。

</details>

4. **从“平展空间”视角解释：在函数 $f(z) = \sum_{n=0}^\infty z^n = \frac{1}{1-z}$（圆心 $0$，收敛半径 $1$）与其在圆心 $z_0 = i$ 处的解析延拓 $g(z) = \frac{1}{1-i}\sum_{n=0}^\infty \left(\frac{z-i}{1-i}\right)^n$ 之间，为什么它们在 $\mathbb{C}$ 上的交集非空时必然对应平展空间 $\operatorname{Ét}(\mathcal{O})$ 中*同一个*点？**

<details markdown="1">
<summary>点击显示答案</summary>

先检验两收敛圆盘是否有交集：第二个级数的收敛半径为 $\lvert 1 - i\rvert = \sqrt{2} \approx 1.414 \gt 1$，它覆盖了包含 $z_1 = \frac{1}{2}i$ 在内的一大块区域（满足 $\lvert z_1\rvert = 0.5 \lt 1$ 且 $\lvert z_1 - i\rvert = 0.5 \lt \sqrt{2}$）！

在这个公共开邻域 $V$ 上，直接用几何级数求和知两者都精确等于同一个有理函数 $\frac{1}{1-z}$！按照**芽（germ）的等价关系**定义：只要两全纯函数在 $z_1$ 的某个开邻域 $V$ 上相等，它们的芽就**严格相同**：$[f]_{z_1} = [g]_{z_1} \in \mathcal{O}_{z_1}$！因此 $f$ 与 $g$ 所确定的两条开曲线在平展空间 $\operatorname{Ét}(\mathcal{O})$ 中于 $[f]_{z_1}$ 处重合，落在**同一个连通分支**里——它们只是同一张单值曲面的两块相邻瓦片。

</details>

5. **结合 Riemann–Hurwitz 公式证明一个惊人的刚性定理：不存在从黎曼球面 $\mathbb{CP}^1$（$g = 0$）到环面 $T^2$（$g_0 = 1$）或高亏格曲面 $\Sigma_{g_0}$（$g_0 \ge 2$）的非恒定全纯映射！（顺带解释为何“双周期椭圆函数不可能有有理参数化”！）**

<details markdown="1">
<summary>点击显示答案</summary>

反设存在非恒定全纯映射 $f\colon X \to Y$，其中 $g_X = 0$、$g_Y = g_0 \ge 1$，映射次数 $d \ge 1$。代入 Riemann–Hurwitz 公式：

$$\underbrace{2(0) - 2}_{=\,-2} = \underbrace{d\,(2g_0 - 2)}_{\ge\,0} + \underbrace{\sum_{p\in X}(e_p - 1)}_{\ge\,0}!$$

左边严格为负数 $-2$，右边两项全是非负整数之和 $\ge 0$！**$-2 \ge 0$，直接矛盾！**

因此任何非恒定全纯映射必满足 **$g_X \ge g_Y$**（高亏格只能映向低亏格，绝不能反过来！）。特别地，不可能存在 $\mathbb{CP}^1 \to E$（$g=1$ 椭圆曲线）的非恒定有理映射，彻底从纯拓扑高度证明了 $y^2 = x^3 - x$ 绝无有理参数化！

</details>

---

## 参考

- A. Hatcher, *Algebraic Topology*, Cambridge University Press (2002), Ch. 1.3（覆叠空间分类定理与伽罗瓦对偶经典）。
- R. Miranda, *Algebraic Curves and Riemann Surfaces*, AMS GSM 5 (1995), Ch. I–III（极清晰可读的黎曼面与 Riemann–Hurwitz 公式）。
- O. Forster, *Lectures on Riemann Surfaces*, Springer GTM 81 (1981), Ch. 1（芽、平展空间与分歧覆叠严格版）。
