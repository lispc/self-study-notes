# 概形与点函子入门

> 路线图位置：代数几何第 3 章（第二部分开篇）  
> 前置知识：[仿射簇与射影簇](./01-affine-and-projective-varieties.md)、[环、理想与素理想](../../abstract-algebra/docs/02-rings-ideals-primes.md)、[模、张量积与范畴](../../abstract-algebra/docs/07-modules-tensors-categories.md)  
> 学习目标：理解经典代数簇在算术几何中的局限；掌握仿射概形 $\operatorname{Spec} R$（素理想、Zariski 拓扑、闭点与一般点、结构层直觉）；读懂核心原型 $\operatorname{Spec}\mathbb{Z}$ 与"圆的素数"；掌握 $\mathbb{Z}$ 上有限型概形与点函子 $X(R) = \operatorname{Hom}(\operatorname{Spec} R, X)$，并对接 Serre 1965 年论文中关于有限环上点数与 Zeta 函数的表述。

---

## 1. 一句话总结

概形（scheme）把多项式方程组从"某个固定域里的点集"升级为"带结构层的素理想空间"：对任意交换环 $R$，$\operatorname{Spec} R$ 允许我们在**同一个几何对象**上同时在 $\mathbb{Q}$、$\mathbb{C}$ 与所有有限域 $\mathbb{F}_{p^n}$ 里解方程、追踪素数约化并保留重根信息；而终对象 $\operatorname{Spec}\mathbb{Z}$ 就是算术世界里的那个"点"，整数则是它上面的函数。

---

## 2. 经典代数簇为何不够用

在[第 1 章](./01-affine-and-projective-varieties.md)里，我们把经典仿射簇定义为代数闭域 $k$（比如 $\mathbb{C}$）上多项式方程组的零点集，并通过 Hilbert 零点定理将其与无幂零元的有限生成 $k$-代数（坐标环）一一对应。

一旦我们想做**数论与算术几何**——比如像 John Baez 在 *Post-Millennium Problem 1* 里那样研究整系数多项式方程的 Zeta 函数——经典代数簇立刻撞上四堵墙：

1. **想同时在不同数系里求解**。考虑圆的方程 $x^2 + y^2 = 1$。我们既关心它在 $\mathbb{C}$ 上的复点、在 $\mathbb{Q}$ 上的有理点（勾股数组），也关心它在每个有限域 $\mathbb{F}_{p^n}$ 里的解数。经典簇要求你一开始就选定一个域 $k$，每次换域都得重新建一个几何对象。
2. **想把"对素数 $p$ 取模"几何化**。整系数方程 $x^2 + y^2 = 1$ 放在 $\mathbb{Z}$ 上定义了一个整体对象，对不同的素数 $p$ 取模会得到一族有限域上的圆。我们希望把这些不同特征的圆看成**同一个空间上的一族纤维**，正如复几何里一族随参数 $t \in \mathbb{C}$ 变化的曲线。
3. **想保留重根与幂零元**。在经典代数簇的坐标环里，我们被迫对根理想 $\sqrt{I}$ 取商，从而把 $(x^2)$ 和 $(x)$ 混为一谈。但在算术里重根至关重要：方程 $x^2 = 0$ 描述的"带一阶无穷小厚度的原点"（坐标环 $\mathbb{Z}[x]/(x^2)$）与普通的原点 $\mathbb{Z}[x]/(x) = \mathbb{Z}$ 几何上不同。更戏剧性的是圆 $x^2 + y^2 - 1 = 0$ 模 $2$ 时变成

$$x^2 + y^2 - 1 \equiv (x + y - 1)^2 \pmod{2},$$

   这是一条"双倍直线"。经典簇只看到它的零点集 $x + y = 1$，完全看不出 $p = 2$ 是圆的**坏约化（非光滑）素数**；概形保留了幂零元 $x + y - 1$，从而精准捕获了这一退化！
4. **基环不是域**。整数环 $\mathbb{Z}$ 不是域，没有现成的 Hilbert 零点定理；我们需要一套适用于**任意交换环**（含 $\mathbb{Z}$、$\mathbb{Z}[i]$、$\mathbb{F}_p[t]$、$\mathbb{Z}/p^n\mathbb{Z}$ 等）的几何语言。

Grothendieck 的天才洞见是：**不要再纠结"点是坐标元组"，而是直接把交换环 $R$ 的素理想全体变成几何空间！**

---

## 3. 仿射概形 $\operatorname{Spec} R$

设 $R$ 是带单位元的交换环（约定 $1 \neq 0$，零环对应空概形）。回忆[抽象代数第 2 章](../../abstract-algebra/docs/02-rings-ideals-primes.md)：素理想 $\mathfrak{p} \subsetneq R$ 满足 $ab \in \mathfrak{p} \implies a \in \mathfrak{p}$ 或 $b \in \mathfrak{p}$，等价于商环 $R/\mathfrak{p}$ 是整环；极大理想 $\mathfrak{m}$ 满足 $R/\mathfrak{m}$ 是域（因此每个极大理想都是素理想）。

### 3.1 底层集合与"环元素作为函数"

定义 $R$ 的**素谱（prime spectrum）**：

$$\operatorname{Spec} R := \{\mathfrak{p} \subset R \colon \mathfrak{p}\text{ 是 } R \text{ 的素理想}\}.$$

为什么素理想可以当作"点"？关键在于把每个环元素 $f \in R$ 看成定义在 $\operatorname{Spec} R$ 上的"函数"：在点 $\mathfrak{p} \in \operatorname{Spec} R$ 处，定义**剩余域（residue field）**

$$\kappa(\mathfrak{p}) := \operatorname{Frac}(R/\mathfrak{p}) = R_\mathfrak{p} / \mathfrak{p} R_\mathfrak{p},$$

这里 $R_\mathfrak{p}$ 是 $R$ 在素理想 $\mathfrak{p}$ 处的局部化（把不在 $\mathfrak{p}$ 里的元素都放进分母）。函数 $f \in R$ 在点 $\mathfrak{p}$ 处的"取值" $f(\mathfrak{p})$ 就是 $f$ 在映射 $R \to R/\mathfrak{p} \hookrightarrow \kappa(\mathfrak{p})$ 下的像。于是：

$$f(\mathfrak{p}) = 0 \iff f \in \mathfrak{p}.$$

注意一个惊人的差别：在经典几何里所有函数的取值都落在同一个域 $\mathbb{C}$ 中；而在 $\operatorname{Spec} R$ 上，**不同点处的函数值可以落在不同的域 $\kappa(\mathfrak{p})$ 里**！

### 3.2 Zariski 拓扑、闭点与一般点

对于任意理想 $I \subset R$，定义闭集

$$V(I) := \{\mathfrak{p} \in \operatorname{Spec} R \colon I \subseteq \mathfrak{p}\}.$$

容易验证三条拓扑公理：
- $V(0) = \operatorname{Spec} R$，$V(R) = \emptyset$；
- $\bigcap_\alpha V(I_\alpha) = V\!\left(\sum_\alpha I_\alpha\right)$；
- $V(I) \cup V(J) = V(I \cap J) = V(IJ)$（验证 $V(IJ) \subseteq V(I)\cup V(J)$ 正好用到素理想定义：若 $I \not\subseteq \mathfrak{p}$ 且 $J \not\subseteq \mathfrak{p}$，各取 $a \in I\setminus\mathfrak{p}$、$b \in J\setminus\mathfrak{p}$，则 $ab \in IJ\setminus\mathfrak{p}$）。

这赋予 $\operatorname{Spec} R$ **Zariski 拓扑**。它的基础开集是**主开集（distinguished open set）**

$$D(f) := \operatorname{Spec} R \setminus V((f)) = \{\mathfrak{p} \in \operatorname{Spec} R \colon f \notin \mathfrak{p}\},$$

即"函数 $f$ 不为零的地方"。

来看看一个单点 $\{\mathfrak{p}\}$ 的闭包是什么：包含 $\mathfrak{p}$ 的最小闭集是 $V(\mathfrak{p}) = \{\mathfrak{q} \in \operatorname{Spec} R \colon \mathfrak{p} \subseteq \mathfrak{q}\}$。于是：
- **闭点（closed point）**：$\overline{\{\mathfrak{p}\}} = \{\mathfrak{p}\}$ 当且仅当不存在真包含 $\mathfrak{p}$ 的素理想，即 **$\mathfrak{p}$ 是极大理想**。
- **一般点（generic point）**：如果 $R$ 是整环，$(0)$ 是素理想，它的闭包 $V((0)) = \operatorname{Spec} R$ 是**整个空间**！它不是通常意义下"某个位置上的一粒沙"，而是弥漫在整个不可约空间上的"泛型点"。

### 3.3 结构层 $\mathcal{O}_{\operatorname{Spec} R}$ 的直觉

光有拓扑空间还不能区分 $k[x]/(x^2)$ 和 $k[x]/(x)$——它们的素谱都只有一个点！概形还携带一个**结构层（structure sheaf）** $\mathcal{O}_X$，为每个开集 $U \subseteq X$ 指派一个交换环 $\mathcal{O}_X(U)$（理解为"$U$ 上的正则函数环"），满足局部粘合公理（函数可以在开覆盖上分别定义，只要交集上一致就能唯一拼回）。

对于仿射概形 $X = \operatorname{Spec} R$，结构层在基础开集 $D(f)$ 上恰好是局部化：

$$\mathcal{O}_X(D(f)) = R_f = R[f^{-1}].$$

特别地：
- 全局截面环 $\mathcal{O}_X(X) = \mathcal{O}_X(D(1)) = R$——**我们从概形里完整找回了原环 $R$（包括其中的幂零元）！**
- 在点 $\mathfrak{p}$ 处的茎（stalk，即 $\mathfrak{p}$ 附近所有局部函数的极限）恰好是局部环 $\mathcal{O}_{X,\mathfrak{p}} = R_\mathfrak{p}$。

仿射概形 $(X, \mathcal{O}_X) = \operatorname{Spec} R$ 与任意交换环 $R$ 构成**反变等价（anti-equivalence）**：每个环同态 $\varphi\colon R \to S$ 自动诱导反方向的概形态射

$$\varphi^\#\colon \operatorname{Spec} S \longrightarrow \operatorname{Spec} R, \qquad \mathfrak{q} \longmapsto \varphi^{-1}(\mathfrak{q}).$$

（素理想的原像一定是素理想！而且 $\varphi$ 诱导每个剩余域上的扩张 $\kappa(\varphi^{-1}(\mathfrak{q})) \hookrightarrow \kappa(\mathfrak{q})$。）

---

## 4. 核心原型：$\operatorname{Spec}\mathbb{Z}$ 与"圆的素数"

把刚才的机器套在最熟悉的环 $R = \mathbb{Z}$ 上，我们就得到算术几何里最最重要的空间：$\operatorname{Spec}\mathbb{Z}$。

### 4.1 为什么说"$\operatorname{Spec}\mathbb{Z}$ 是一个点，整数是它上面的函数"

$\mathbb{Z}$ 的素理想只有两类：
- 每个素数 $p \in \mathcal{P}$ 生成的极大理想 $(p)$：**闭点**，剩余域是有限域 $\kappa((p)) = \mathbb{Z}/(p) = \mathbb{F}_p$；
- 零理想 $(0)$：**一般点**，剩余域是有理数域 $\kappa((0)) = \operatorname{Frac}(\mathbb{Z}) = \mathbb{Q}$。

Zariski 拓扑长什么样？非平凡的闭集是 $V((n)) = \{(p) \colon p \mid n\}$，即**有限个闭点**；非空开集是它的补集，即去掉有限个素数后剩下的全部素数加上一般点 $(0)$。

现在就能逐字听懂 John Baez 博客里的两句名言：

1. **"黎曼 $\zeta$ 函数是一个点的 $\zeta$ 函数"**：在集合论和拓扑学里，"单点空间"是**终对象（terminal object）**——任何空间 $X$ 到单点空间都存在唯一映射。在带单位元的交换环范畴 $\mathrm{CRing}$ 里，整数环 $\mathbb{Z}$ 是**初对象（initial object）**——对任何交换环 $R$，存在唯一的环同态 $\mathbb{Z} \to R$（由 $1 \mapsto 1_R$ 强制决定）。因为 $\operatorname{Spec}$ 翻转箭头，**$\operatorname{Spec}\mathbb{Z}$ 是所有仿射概形乃至所有概形范畴的终对象**！任何概形 $X$ 都有唯一态射 $X \to \operatorname{Spec}\mathbb{Z}$。从范畴论视角看，$\operatorname{Spec}\mathbb{Z}$ 就是那个唯一的"点"（确切地说，是算术基空间意义下的"终对象点"），而它的闭点正好是全体素数 $p$，于是它的 $\zeta$ 函数就是

$$\zeta_{\operatorname{Spec}\mathbb{Z}}(s) = \prod_{p \in \mathcal{P}} \frac{1}{1 - p^{-s}} = \zeta(s)!$$

2. **"整数是这个点上的函数"**：$\operatorname{Spec}\mathbb{Z}$ 的全局正则函数环是 $\mathcal{O}(\operatorname{Spec}\mathbb{Z}) = \mathbb{Z}$。一个整数 $n \in \mathbb{Z}$ 被看成 $\operatorname{Spec}\mathbb{Z}$ 上的函数：
   - 在闭点 $(p)$ 处，它的值是 $n \bmod p \in \mathbb{F}_p$，所以 **"$n$ 在点 $(p)$ 处取零" $\iff$ $p \mid n$**！
   - 在一般点 $(0)$ 处，它的值是 $n \in \mathbb{Q}$。
   - 算术基本定理 $n = \pm \prod p_i^{e_i}$ 就是"这个函数的零点集合及其重数"（类似复变函数里的亚纯函数因式分解，把 $e_i$ 看作在 $p_i$ 处的阶）！

> **提示**：在几何直觉里，最好把 $\operatorname{Spec}\mathbb{Z}$ 画成一条"横轴"：上面排着一串点 $(2), (3), (5), (7), (11), \dots$，外加一个弥漫整条线的"泛型点" $(0)$。每个整数都是定义在这条横轴上的函数。与经典直线 $\mathbb{A}^1_\mathbb{C} = \operatorname{Spec}\mathbb{C}[t]$ 极其相似：那里的闭点是 $(t - a)$（剩余域 $\mathbb{C}$），多一个一般点 $(0)$（剩余域 $\mathbb{C}(t)$），多项式 $f(t)$ 在点 $(t-a)$ 处的取值就是 $f(a)$。

### 4.2 算术纤维与"圆的素数"

现在考虑整系数圆的仿射概形：

$$C := \operatorname{Spec}\mathbb{Z}[x, y]/(x^2 + y^2 - 1).$$

环同态 $\mathbb{Z} \to \mathbb{Z}[x,y]/(x^2+y^2-1)$ 诱导唯一的结构态射

$$\pi\colon C \longrightarrow \operatorname{Spec}\mathbb{Z}.$$

把 $\operatorname{Spec}\mathbb{Z}$ 画成横轴，把 $C$ 画成站在横轴上方的一个"二维算术曲面"，$\pi$ 是竖直投影。对横轴上的每个点 $\mathfrak{p} \in \operatorname{Spec}\mathbb{Z}$，**纤维** $C_\mathfrak{p} := \pi^{-1}(\mathfrak{p}) = C \times_{\operatorname{Spec}\mathbb{Z}} \operatorname{Spec}\kappa(\mathfrak{p})$ 就是把方程系数约化到剩余域 $\kappa(\mathfrak{p})$ 里得到的圆：

| $\operatorname{Spec}\mathbb{Z}$ 上的点 | 剩余域 $\kappa(\mathfrak{p})$ | 纤维 $C_\mathfrak{p}$ 的方程与几何面貌 |
| :--- | :--- | :--- |
| 一般点 $(0)$ | $\mathbb{Q}$ | $C_\mathbb{Q} = \operatorname{Spec}\mathbb{Q}[x,y]/(x^2+y^2-1)$，光滑的有理圆 |
| 闭点 $(2)$ | $\mathbb{F}_2$ | $C_2 = \operatorname{Spec}\mathbb{F}_2[x,y]/((x+y-1)^2)$，**非光滑**（双倍直线，含幂零元） |
| 闭点 $(p)$，$p \equiv 1 \pmod 4$ | $\mathbb{F}_p$ | $C_p$ 光滑；且 $-1 = i^2$ 在 $\mathbb{F}_p$ 中存在，$x^2+y^2=(x+iy)(x-iy)$ 可分解 |
| 闭点 $(p)$，$p \equiv 3 \pmod 4$ | $\mathbb{F}_p$ | $C_p$ 光滑；$-1$ 在 $\mathbb{F}_p$ 中无平方根，$x^2+y^2$ 不可约 |

那么什么是 Baez 博客里说的**"圆的素数（primes of the circle）"**？正是概形 $C$ 的**闭点**，也就是环 $A = \mathbb{Z}[x,y]/(x^2+y^2-1)$ 的极大理想 $\mathfrak{m}$！

由 Zariski 引理（Nullstellensatz 的算术版），有限生成 $\mathbb{Z}$-代数的任何极大理想 $\mathfrak{m}$ 的剩余域 $A/\mathfrak{m}$ 必然是**有限域** $\mathbb{F}_{p^d}$（其中素数 $p$ 由 $\mathfrak{m} \cap \mathbb{Z} = (p)$ 唯一决定，即闭点 $\mathfrak{m}$ 落在纤维 $C_p$ 上）。所以，**$C$ 的所有闭点自然地按素数 $p$ 分层**：

$$\lvert C \rvert = \bigsqcup_{p \in \mathcal{P}} \lvert C_p \rvert.$$

来看两个具体的"圆的素数"：
- 取 $\mathfrak{m} = (3, x, y - 1)$：商环 $A/\mathfrak{m} \cong \mathbb{F}_3$（度数为 $1$，范数 $N(\mathfrak{m}) = 3$），它对应 $\mathbb{F}_3$ 上的点 $(0, 1)$。
- 取 $\mathfrak{m} = (3, x^2 + 1, y + x)$：模 $3$ 下 $x^2 + y^2 - 1 \equiv x^2 + (-x)^2 - 1 = 2x^2 - 1 \equiv 2(x^2 + 1) \in \mathfrak{m}$，且 $x^2 + 1$ 在 $\mathbb{F}_3[x]$ 中不可约！所以 $A/\mathfrak{m} \cong \mathbb{F}_3[x]/(x^2 + 1) \cong \mathbb{F}_9$！这个**单个闭点**（一个"度数为 $2$、范数为 $9$ 的圆素数"）把 $\mathbb{F}_9$ 上的一对共轭点 $(i, -i)$ 与 $(-i, i)$ 打包在了一起（验证：$i^2 + (-i)^2 = -2 \equiv 1 \pmod 3$）！

这就是"圆的素数"的全部秘密：正如整数环 $\mathbb{Z}$ 的极大理想 $(p)$ 对应 $\mathbb{F}_p$，高斯整数 $\mathbb{Z}[i]$ 的极大理想给出 $\mathbb{F}_p$ 或 $\mathbb{F}_{p^2}$，圆环 $\mathbb{Z}[x,y]/(x^2+y^2-1)$ 的极大理想就是"圆上的素数"，其范数定义就是剩余域的元素个数：

$$\boxed{\;N(\mathfrak{m}) := \lvert A/\mathfrak{m} \rvert = p^{\deg \mathfrak{m}}.\;}$$

---

## 5. 一般概形与 $\mathbb{Z}$ 上有限型概形

仿射概形如同欧氏空间 $\mathbb{R}^n$；一般概形如同**流形**——把仿射概形沿开子概形粘合起来：

> **定义（概形）**：一个**概形** $(X, \mathcal{O}_X)$ 是一个局部环化空间，使得每个点 $x \in X$ 都有一个开邻域 $U \subseteq X$，$(U, \mathcal{O}_X|_U)$ 同构于某个仿射概形 $\operatorname{Spec} R$。

最典型的非仿射概形是**整数上的射影直线 $\mathbb{P}^1_\mathbb{Z}$**：
- 取两个仿射直线 $U_0 = \operatorname{Spec}\mathbb{Z}[t]$ 和 $U_1 = \operatorname{Spec}\mathbb{Z}[s]$；
- 沿各自的主开集 $D(t) = \operatorname{Spec}\mathbb{Z}[t, t^{-1}]$ 与 $D(s) = \operatorname{Spec}\mathbb{Z}[s, s^{-1}]$ 通过环同构 $s \mapsto t^{-1}$ 粘合起来。

就像 $\mathbb{P}^1_\mathbb{C}$ 由两个 $\mathbb{C}$ 沿 $s = 1/t$ 粘成黎曼球面，这里我们在**没有任何域**的前提下，直接在 $\mathbb{Z}$ 上粘出了射影直线 $\mathbb{P}^1_\mathbb{Z}$！

在算术 Zeta 函数（Serre 1965 与 Baez 博客）里，主角是**$\mathbb{Z}$ 上有限型概形（scheme of finite type over $\mathbb{Z}$）**：

> **定义**：称概形 $X$ 是**$\mathbb{Z}$ 上有限型**的，如果它有一个**有限的**仿射开覆盖 $X = \bigcup_{i=1}^s U_i$，且每个 $U_i \cong \operatorname{Spec} A_i$ 中的环 $A_i$ 都是有限生成 $\mathbb{Z}$-代数，即
>
> $$A_i \cong \mathbb{Z}[x_1, \dots, x_{m_i}] / (f_1, \dots, f_{r_i})$$
>
> （其中 $f_j \in \mathbb{Z}[x_1, \dots, x_{m_i}]$ 是整系数多项式）。

直观地说，**$\mathbb{Z}$ 上有限型概形就是有限多组整系数多项式方程按代数规则粘合而成的几何对象**。它囊括了算术几何里几乎所有常见对象：
- 点 $\operatorname{Spec}\mathbb{Z}$；
- 仿射空间 $\mathbb{A}^d_\mathbb{Z} = \operatorname{Spec}\mathbb{Z}[x_1,\dots,x_d]$；
- 射影空间 $\mathbb{P}^d_\mathbb{Z}$（由 $d+1$ 个 $\mathbb{A}^d_\mathbb{Z}$ 粘合而成）；
- 圆 $C = \operatorname{Spec}\mathbb{Z}[x,y]/(x^2+y^2-1)$；
- 任何整系数 Weierstrass 方程定义的椭圆曲线模型 $\operatorname{Proj}\mathbb{Z}[X,Y,Z]/(Y^2 Z + a_1 XYZ + a_3 YZ^2 - X^3 - a_2 X^2 Z - a_4 XZ^2 - a_6 Z^3)$；
- 任何数域的整数环 $\operatorname{Spec}\mathcal{O}_K$（如高斯整数 $\operatorname{Spec}\mathbb{Z}[i] = \operatorname{Spec}\mathbb{Z}[x]/(x^2+1)$）。

---

## 6. 点函子（Functor of Points）与 Serre 1965 的观点

在学习概形时，初学者最常困惑的问题是："$\operatorname{Spec}\mathbb{Z}[x,y]/(x^2+y^2-1)$ 里的点是抽象的素理想，那我平时解的 $(3/5, 4/5) \in \mathbb{Q}^2$ 或 $(0,1) \in \mathbb{F}_3^2$ 跑哪儿去了？"

答案就是 Grothendieck 的另一大发明——**点函子（functor of points）**！

> **定义**：对于概形 $X$ 与任意交换环 $R$，定义 $X$ 的**$R$-值点（$R$-points）**集合为概形范畴里的态射集：
>
> $$\boxed{\;X(R) := \operatorname{Hom}_{\mathrm{Sch}}(\operatorname{Spec} R, X).\;}$$
>
> 这给出了一个从交换环范畴到集合范畴的协变函子 $R \mapsto X(R)$：任意环同态 $\varphi\colon R \to S$ 诱导出映射 $X(R) \to X(S)$。

用仿射概形一算，抽象瞬间落地为大一线性代数和中学解方程！设 $X = \operatorname{Spec}\mathbb{Z}[x_1,\dots,x_m]/(f_1,\dots,f_r)$，利用仿射概形与交换环的反变等价：

$$\begin{aligned}
X(R) &= \operatorname{Hom}_{\mathrm{Sch}}\!\left(\operatorname{Spec} R,\; \operatorname{Spec}\mathbb{Z}[x_1,\dots,x_m]/(f_1,\dots,f_r)\right) \\
&\cong \operatorname{Hom}_{\mathrm{CRing}}\!\left(\mathbb{Z}[x_1,\dots,x_m]/(f_1,\dots,f_r),\; R\right).
\end{aligned}$$

要给出一个从商环 $\mathbb{Z}[x_1,\dots,x_m]/(f_1,\dots,f_r)$ 到 $R$ 的环同态 $\psi$，**唯一需要决定的就是把每个变量 $x_i$ 送到哪个元素 $a_i = \psi(x_i) \in R$**，且满足全部关系被映到 $0$，即 $f_j(a_1,\dots,a_m) = 0$！因此存在自然双射：

$$\boxed{\;X(R) \cong \left\{(a_1, \dots, a_m) \in R^m \colon f_1(a_1,\dots,a_m) = \cdots = f_r(a_1,\dots,a_m) = 0\right\}.\;} $$

同一个概形 $C = \operatorname{Spec}\mathbb{Z}[x,y]/(x^2+y^2-1)$，喂给它不同的环 $R$，就吐出不同的解集：
- $C(\mathbb{R})$ = 经典单位圆 $S^1$；
- $C(\mathbb{C})$ = 复单位圆（拓扑上同胚于圆柱面 $\mathbb{C}^\times$）；
- $C(\mathbb{Q})$ = 有理点集（与本原勾股数组一一对应）；
- $C(\mathbb{Z}) = \{(\pm 1, 0), (0, \pm 1)\}$；
- $C(\mathbb{F}_3) = \{(\pm 1, 0), (0, \pm 1)\}$（共 $4$ 个点）；
- $C(\mathbb{F}_5) = \{(\pm 1, 0), (0, \pm 1)\}$（共 $4$ 个点）；
- $C(\mathbb{Z}/4\mathbb{Z})$ = 模 $4$ 满足 $x^2+y^2 \equiv 1 \pmod 4$ 的解集（同样有限！）。

这正是 **米田引理（Yoneda Lemma）** 在几何里的华丽应用：一个概形 $X$ 由它的整个点函子 $R \mapsto X(R)$ **在同构意义下完全唯一确定**！有时候我们甚至不用写粘合细节，直接通过指明它在任意环 $R$ 上的解集来认识一个概形（例如 $\mathbb{G}_m(R) = R^\times$，群概形 $\operatorname{SL}_n(R) = \{A \in M_n(R) \colon \det A = 1\}$）。

### 与 Serre 1965 年论文的对照

在 John Baez 博客引用的 Serre 1965 年经典文章 *Zeta and L-functions* 中，Serre 恰恰用上述语言一行定义了一个算术对象的 Zeta 函数：

> 设 $X$ 是 **$\mathbb{Z}$ 上有限型概形**（scheme of finite type over $\mathbb{Z}$）。记 $\lvert X \rvert$ 为 $X$ 的**闭点**集合。对于任意闭点 $x \in \lvert X \rvert$，其剩余域 $\kappa(x)$ 是有限域，记 $N(x) = \lvert \kappa(x) \rvert$。定义 $X$ 的 **Zeta 函数**为
>
> $$\zeta_X(s) := \prod_{x \in \lvert X \rvert} \frac{1}{1 - N(x)^{-s}}.$$

此外，点函子立刻保证了一个核心有限性事实：

> **命题**：若 $X$ 是 $\mathbb{Z}$ 上有限型概形，$R$ 是有限交换环（特别是任意有限域 $\mathbb{F}_{p^n}$），则 $X(R)$ 必为**有限集**。

**证明**：设 $X = \bigcup_{i=1}^s U_i$ 是有限仿射开覆盖，其中 $U_i = \operatorname{Spec}\mathbb{Z}[x_1,\dots,x_{m_i}]/(f_{i,1},\dots,f_{i,r_i})$。当 $R = \mathbb{F}_{p^n}$ 是**域**时，$\operatorname{Spec} R$ 只含单个点，所以每个态射 $\operatorname{Spec}\mathbb{F}_{p^n} \to X$ 的像必然落入某个开集 $U_i$ 中，于是

$$X(\mathbb{F}_{p^n}) = \bigcup_{i=1}^s U_i(\mathbb{F}_{p^n}).$$

而每个 $U_i(\mathbb{F}_{p^n})$ 是 $\mathbb{F}_{p^n}^{m_i}$ 的子集，元素个数不超过 $\lvert \mathbb{F}_{p^n} \rvert^{m_i} = p^{n m_i}$。有限个有限集的并仍有限！（对于一般的有限交换环 $R$，需要利用 $R$ 是有限个局部环的直积这一结构定理：每个局部环只有唯一闭点，态射 $\operatorname{Spec} R_j \to X$ 仍必落入某个包含闭点像的仿射开集 $U_i$ 中，结论同样成立！）

这为我们下一章把闭点欧拉乘积转化为"数 $\lvert X(\mathbb{F}_{p^n}) \rvert$"的指数公式打下了严密地基。

---

## 7. 小结

1. **为什么需要概形**：同时在不同数系（$\mathbb{Q}, \mathbb{C}, \mathbb{F}_{p^n}$）里解同一组整系数方程、将模 $p$ 约化视作一族纤维、保留幂零元以识别坏约化（如圆在 $p=2$ 处的重直线 $(x+y-1)^2 = 0$）。
2. **仿射概形 $\operatorname{Spec} R$**：点是素理想（闭点对应极大理想，整环的 $(0)$ 是一般点），Zariski 拓扑以 $V(I)$ 为闭集、$D(f)$ 为基础开集，结构层满足 $\mathcal{O}(D(f)) = R_f$、$\mathcal{O}(X) = R$。
3. **$\operatorname{Spec}\mathbb{Z}$ 是算术世界的"点"**：$\mathbb{Z}$ 是交换环初对象，故 $\operatorname{Spec}\mathbb{Z}$ 是概形终对象；整数作为全局函数在 $(p)$ 处取值 $n \bmod p$。
4. **圆的素数**：圆 $C = \operatorname{Spec}\mathbb{Z}[x,y]/(x^2+y^2-1)$ 的闭点即极大理想，按素数 $p$ 分层落在纤维 $C_p$ 上，剩余域是有限域 $\mathbb{F}_{p^d}$，范数 $N(\mathfrak{m}) = p^d$。
5. **点函子**：$X(R) = \operatorname{Hom}_{\mathrm{Sch}}(\operatorname{Spec} R, X)$ 在仿射情形精确还原多项式方程组在 $R$ 中的解集；若 $X$ 在 $\mathbb{Z}$ 上有限型且 $R$ 为有限环，则 $X(R)$ 必有限。

---

## 自检问题

**1.** 证明在任意交换环 $R$ 上，$\operatorname{Spec} R$ 的基础开集满足 $D(f) \cap D(g) = D(fg)$，并说明 $\operatorname{Spec}\mathbb{Z}[x]/(x^2)$ 与 $\operatorname{Spec}\mathbb{Z}[x]/(x)$ 的底层拓扑空间相同，但作为概形不同构。

<details markdown="1"><summary>点击显示答案</summary>

对于素理想 $\mathfrak{p} \subset R$：
- 若 $fg \notin \mathfrak{p}$，则必有 $f \notin \mathfrak{p}$ 且 $g \notin \mathfrak{p}$（因为理想对乘法封闭）。
- 反之，若 $f \notin \mathfrak{p}$ 且 $g \notin \mathfrak{p}$，由**素理想的定义**必有 $fg \notin \mathfrak{p}$。

因此 $\mathfrak{p} \in D(fg) \iff \mathfrak{p} \in D(f) \cap D(g)$，即 $D(f) \cap D(g) = D(fg)$。

对于 $R_1 = \mathbb{Z}[x]/(x^2)$ 与 $R_2 = \mathbb{Z}[x]/(x) \cong \mathbb{Z}$：在 $R_1$ 中，任意素理想 $\mathfrak{p}$ 满足 $x \cdot x = 0 \in \mathfrak{p}$，由素性必有 $x \in \mathfrak{p}$。因此商映射 $R_1 \to R_1/(x) \cong R_2$ 在素谱上诱导出**同胚** $\operatorname{Spec} R_2 \xrightarrow{\sim} \operatorname{Spec} R_1$（底层拓扑空间完全相同）。但作为概形，如果它们同构，它们的全局截面环 $\mathcal{O}(X)$ 就必须同构，即 $R_1 \cong R_2$。这不可能，因为 $R_1$ 含有非零幂零元 $x$（$x \neq 0, x^2 = 0$），而 $R_2 = \mathbb{Z}$ 是整环，没有非零幂零元。

</details>

**2.** 在 $\operatorname{Spec}\mathbb{Z}$ 中，闭集 $V((12))$ 包含哪些点？开集 $D(12)$ 包含哪些点？全局截面环 $\mathcal{O}_{\operatorname{Spec}\mathbb{Z}}(D(12))$ 是什么环？

<details markdown="1"><summary>点击显示答案</summary>

素理想 $\mathfrak{p} \subset \mathbb{Z}$ 满足 $(12) \subseteq \mathfrak{p}$ 当且仅当 $12 = 2^2 \cdot 3 \in \mathfrak{p}$。由于 $(0)$ 不含 $12$，而素数 $p$ 满足 $p \mid 12$ 当且仅当 $p \in \{2, 3\}$，所以：

$$V((12)) = \{(2),\; (3)\}.$$

补集（主开集）为：

$$D(12) = \operatorname{Spec}\mathbb{Z} \setminus \{(2), (3)\} = \{(0)\} \cup \{(p) \colon p \ge 5 \text{ 为素数}\}.$$

其上的正则函数环是把 $12$（等价于把 $2$ 和 $3$）倒置后得到的局部化环：

$$\mathcal{O}_{\operatorname{Spec}\mathbb{Z}}(D(12)) = \mathbb{Z}[1/12] = \mathbb{Z}[1/6] = \left\{\frac{a}{2^j 3^k} \colon a \in \mathbb{Z},\; j, k \ge 0\right\}.$$

</details>

**3.** 对于概形 $C = \operatorname{Spec}\mathbb{Z}[x,y]/(x^2+y^2-1)$，验证 $C$ 在 $p=2$ 处的纤维 $C_2$ 的 Jacobian 矩阵处处为零，并求出 $C_2$ 的全部闭点（用 $\mathbb{F}_2[x,y]/(x^2+y^2-1)$ 的极大理想表示）。

<details markdown="1"><summary>点击显示答案</summary>

$C_2 = \operatorname{Spec}\mathbb{F}_2[x,y]/(f)$，其中 $f(x,y) = x^2 + y^2 - 1$。在特征 $2$ 下：

$$\frac{\partial f}{\partial x} = 2x = 0, \qquad \frac{\partial f}{\partial y} = 2y = 0.$$

所以 Jacobian 矩阵 $(0, 0)$ 处处为零（秩为 $0 \lt 1$），说明 $C_2$ 没有一个光滑点！

同时，在 $\mathbb{F}_2[x,y]$ 中 $(x + y - 1)^2 = x^2 + y^2 + 1 + 2xy - 2x - 2y = x^2 + y^2 - 1$。因此，任何素理想 $\mathfrak{p}$ 包含 $(x^2+y^2-1)$ 当且仅当它包含 $(x + y - 1)$。故 $C_2$ 的极大理想与商环

$$\mathbb{F}_2[x,y]/(x + y - 1) \cong \mathbb{F}_2[x]$$

的极大理想一一对应！而 $\mathbb{F}_2[x]$ 是主理想整环，其极大理想正是 $(g(x))$，其中 $g(x)$ 遍历 $\mathbb{F}_2[x]$ 中所有首一不可约多项式。拉回原环，$C_2$ 的全部闭点就是

$$\mathfrak{m}_g = (x + y - 1,\; g(x)), \qquad g \in \mathbb{F}_2[x] \text{ 首一不可约}.$$

例如 $g(x) = x$ 给 $(0, 1)$，$g(x) = x + 1$ 给 $(1, 0)$，$g(x) = x^2 + x + 1$ 给出一个剩余域为 $\mathbb{F}_4$ 的闭点（度数为 $2$，范数为 $4$）。

</details>

**4.** 设 $X = \operatorname{Spec}\mathbb{Z}[i] = \operatorname{Spec}\mathbb{Z}[x]/(x^2+1)$。利用点函子直接计算 $X(\mathbb{F}_2)$、$X(\mathbb{F}_3)$、$X(\mathbb{F}_5)$ 与 $X(\mathbb{F}_9)$ 的元素个数。

<details markdown="1"><summary>点击显示答案</summary>

由仿射概形的点函子公式：

$$X(R) \cong \{a \in R \colon a^2 + 1 = 0\}.$$

逐一检查：
- $R = \mathbb{F}_2$：$a^2 + 1 = (a+1)^2 = 0 \implies a = 1$（重根算一个解），所以 $\lvert X(\mathbb{F}_2) \rvert = 1$。
- $R = \mathbb{F}_3$：计算 $0^2=-0, 1^2=1, 2^2=1$，均不等于 $-1 = 2$，所以 $\lvert X(\mathbb{F}_3) \rvert = 0$。
- $R = \mathbb{F}_5$：$2^2 = 4 \equiv -1$ 且 $3^2 = 9 \equiv -1$，其余不为 $-1$，所以 $X(\mathbb{F}_5) = \{2, 3\}$，$\lvert X(\mathbb{F}_5) \rvert = 2$。
- $R = \mathbb{F}_9$：$\mathbb{F}_9^\times$ 是 $8$ 阶循环群，$-1$ 的阶为 $2$，由于 $4 \mid 8$，存在恰好 $2$ 个元素满足 $a^2 = -1$（它们是阶为 $4$ 的元素），所以 $\lvert X(\mathbb{F}_9) \rvert = 2$。

（对照下一章：$X(\mathbb{F}_{p^n})$ 的个数恰好是 $1 + \chi_4(p)^n$！）

</details>

**5.** 解释为什么对一般的交换环 $R$（不一定是域），如果 $X$ 是通过两个仿射开集 $U_0 \cup U_1$ 粘成的 $\mathbb{P}^1_\mathbb{Z}$，我们**不能**直接断言 $\mathbb{P}^1_\mathbb{Z}(R) = U_0(R) \cup U_1(R)$，并以 $R = \mathbb{Z}$ 为例找出一个不属于 $U_0(\mathbb{Z}) \cup U_1(\mathbb{Z})$ 的 $\mathbb{Z}$-点。

<details markdown="1"><summary>点击显示答案</summary>

点函子是 $\operatorname{Hom}_{\mathrm{Sch}}(\operatorname{Spec} R, \mathbb{P}^1_\mathbb{Z})$。一个态射 $\operatorname{Spec} R \to \mathbb{P}^1_\mathbb{Z}$ 落入 $U_0$ 中，等价于**$\operatorname{Spec} R$ 的所有点**的像都落在 $U_0$ 里。当 $R$ 是域时 $\operatorname{Spec} R$ 只有一个点，它要么在 $U_0$ 里要么在 $U_1$ 里；但当 $R = \mathbb{Z}$ 时，$\operatorname{Spec}\mathbb{Z}$ 有无穷多个点，完全可能**一部分素数落在 $U_0$ 里，另一部分素数落在 $U_1$ 里**！

构造具体反例：取有理点 $[3 : 5] \in \mathbb{P}^1(\mathbb{Q})$。它延拓成态射 $f\colon \operatorname{Spec}\mathbb{Z} \to \mathbb{P}^1_\mathbb{Z}$（因为 $\gcd(3, 5) = 1$，在每个素数 $p$ 处至少有一个坐标模 $p$ 不为零！）：
- 在 $D(5) = \operatorname{Spec}\mathbb{Z}[1/5]$ 上，$f$ 落入 $U_0 = \operatorname{Spec}\mathbb{Z}[t]$，对应环同态 $t \mapsto 3/5 \in \mathbb{Z}[1/5]$；
- 在 $D(3) = \operatorname{Spec}\mathbb{Z}[1/3]$ 上，$f$ 落入 $U_1 = \operatorname{Spec}\mathbb{Z}[s]$，对应环同态 $s \mapsto 5/3 \in \mathbb{Z}[1/3]$；
- 在交集 $D(15)$ 上两者满足 $s = t^{-1}$，成功粘合！

但是 $f((5)) = [3:0] = \infty \notin U_0$（因为 $5$ 在分母上），同时 $f((3)) = [0:5] = 0 \notin U_1$（因为 $3$ 在分母上）！所以 $f \notin U_0(\mathbb{Z}) \cup U_1(\mathbb{Z})$。顺便一提，这正是为什么对任意整环（更精确地说是任意唯一分解整环）$\mathbb{P}^1_\mathbb{Z}(\mathbb{Z}) = \mathbb{P}^1(\mathbb{Q})$（射影簇的**赋值判别法 / 正常性**）！

</details>

---

## 参考

- Eisenbud & Harris, *The Geometry of Schemes*, Chapters I–II（仿射概形、结构层、一般概形与点函子）。
- Vakil, *The Rising Sea: Foundations of Algebraic Geometry*, Chapters 3–6（$\operatorname{Spec}\mathbb{Z}$ 直觉、一般点/闭点、有限型态射与点函子）。
- Shafarevich, *Basic Algebraic Geometry 2*, Chapter V（概形与纤维观点）。
- Serre, *Zeta and L-functions*, in *Arithmetical Algebraic Geometry* (1965)（$\mathbb{Z}$ 上有限型概形的 Zeta 函数原始定义）。
