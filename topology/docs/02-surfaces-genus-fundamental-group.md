# 曲面、亏格与基本群

> 路线图位置：拓扑学 第 2 章  
> 前置知识：[点集拓扑基础与局部紧致空间](./01-point-set-topology.md)、群与商群直觉（[抽象代数](../../abstract-algebra/README.md)第 1 章）、复平面与基础复变函数  
> 学习目标：理解道路同伦与基本群 $\pi_1(X,x_0)$ 的定义与函子性；掌握覆盖空间提升性质并能严格证明 $\pi_1(S^1)\cong \mathbb{Z}$；理解闭可定向曲面的多边形粘合表示、分类定理、亏格 $g$ 与 Euler 示性数 $\chi = 2 - 2g$；打通复环面 $\mathbb{C}/\Lambda$、紧黎曼面与椭圆曲线/高亏格代数曲线之间的几何联系。

---

## 1. 一句话总结

**基本群 $\pi_1(X,x_0)$ 把空间里的"一维闭合回路"按连续形变分类成群，而亏格 $g$ 则彻底分类了所有闭可定向曲面，并通过紧黎曼面把纯粹的拓扑曲面与复数域上的代数曲线（特别是 $g=1$ 的椭圆曲线 $\mathbb{C}/\Lambda$）严丝合缝地焊接在一起。**

---

## 2. 道路同伦与基本群

### 2.1 为什么要把回路变成群？

判断两个拓扑空间是否同胚（"橡皮泥意义下相同"），光靠连通性和紧致性远远不够：球面 $S^2$ 和环面 $T^2$ 都是紧致、连通、无边的曲面，但你无法在不撕裂、不粘合的前提下把甜甜圈揉成球。本质差异在于**洞**：球面上任意一个套索都能顺着表面缩成一个点，而环面上绕着"甜甜圈孔"的套索怎么也缩不掉。

代数拓扑的核心策略是：给每个拓扑空间配一个代数不变量，使同胚的空间必然得到同构的代数对象。**基本群**（fundamental group）正是第一个、也是最直观的代数不变量。

### 2.2 道路同伦与拼接运算

设 $X$ 是拓扑空间，固定基点 $x_0 \in X$。一条以 $x_0$ 为起点和终点的**回路**（loop）是一个连续映射

$$\gamma\colon [0,1] \to X, \qquad \gamma(0) = \gamma(1) = x_0.$$

两条回路 $\gamma_0, \gamma_1$ 若能保持端点不动地连续形变彼此，就称它们**定端同伦**（path-homotopic），记作 $\gamma_0 \simeq \gamma_1$。严格地说，存在连续映射

$$H\colon [0,1] \times [0,1] \to X$$

满足：
- $H(s,0) = \gamma_0(s)$，$H(s,1) = \gamma_1(s)$（$s \in [0,1]$）；
- $H(0,t) = H(1,t) = x_0$（$t \in [0,1]$）。

可以验证 $\simeq$ 是等价关系（自反性取 $H(s,t)=\gamma(s)$；对称性翻转 $t\mapsto 1-t$；传递性将两段同伦沿时间参数拼接）。记 $\gamma$ 所在的同伦等价类为 $[\gamma]$。

定义两条回路的**拼接**（product）$\gamma * \eta$：先用两倍速走完 $\gamma$，再用两倍速走完 $\eta$：

$$(\gamma * \eta)(s) = \begin{cases} \gamma(2s), & 0 \le s \le \dfrac{1}{2}, \\[6pt] \eta(2s-1), & \dfrac{1}{2} \le s \le 1. \end{cases}$$

### 2.3 基本群 $\pi_1(X,x_0)$ 与函子性

在同伦等价类集合上定义乘法 $[\gamma]\cdot [\eta] = [\gamma * \eta]$。由于重参数化本身就是一种定端同伦，可以逐项验证它满足群公理：

1. **良定义**：若 $\gamma_0 \simeq \gamma_1$ 且 $\eta_0 \simeq \eta_1$，将两个同伦并排拼接即可得 $\gamma_0 * \eta_0 \simeq \gamma_1 * \eta_1$。
2. **结合律**：$(\gamma * \eta) * \xi$ 与 $\gamma * (\eta * \xi)$ 路径完全相同，只是分别以 $(1/4, 1/4, 1/2)$ 和 $(1/2, 1/4, 1/4)$ 分配时间；在参数区间 $[0,1]$ 上作线性插值即可同伦。
3. **单位元**：常值回路 $c_{x_0}(s) \equiv x_0$ 的类 $[c_{x_0}]$ 满足 $[c_{x_0}][\gamma] = [\gamma] = [\gamma][c_{x_0}]$。
4. **逆元**：反向回路 $\overline{\gamma}(s) = \gamma(1-s)$ 满足 $\gamma * \overline{\gamma} \simeq c_{x_0}$，具体同伦为 $H(s,t)$ 在 $s\in[0,1/2]$ 走到 $\gamma(2s(1-t))$，再原路退回，随着 $t\to 1$ 收缩到基点。

由此得到**基本群**：

$$\boxed{\;\pi_1(X,x_0) = \bigl\{\,[\gamma] \colon \gamma\colon [0,1]\to X \text{ 为基于 } x_0 \text{ 的回路}\,\bigr\}\;}$$

> **注记**：一般而言 $\pi_1(X,x_0)$ **未必是阿贝尔群**！例如“8 字形”空间 $S^1 \vee S^1$ 的基本群是两个生成元的自由群 $F_2 = \langle a, b \rangle$，绕左圈再绕右圈（$ab$）无法同伦于先右后左（$ba$）。

基本群具有极佳的**协变函子性**：任何连续映射 $f\colon (X,x_0) \to (Y,y_0)$ 都会诱导群同态

$$f_*\colon \pi_1(X,x_0) \to \pi_1(Y,y_0), \qquad f_*([\gamma]) = [f \circ \gamma].$$

它满足 $(\mathrm{id}_X)_* = \mathrm{id}$ 和 $(g \circ f)_* = g_* \circ f_*$。立刻得出两个推论：
- **拓扑不变性**：若 $f$ 是同胚，则 $f_*$ 是群同构（实际上**同伦等价**就足以保证群同构！）。
- **基点无关性**：若 $X$ 道路连通，取一条从 $x_0$ 到 $x_1$ 的道路 $\alpha$，则 $[\gamma]\mapsto [\overline{\alpha}*\gamma*\alpha]$ 给出同构 $\pi_1(X,x_0) \cong \pi_1(X,x_1)$，此时常简记为 $\pi_1(X)$。

若 $X$ 道路连通且 $\pi_1(X)=\{1\}$，称 $X$ **单连通**（simply connected）。例如 $\mathbb{R}^n$ 中任意凸集都单连通（用直线段同伦 $H(s,t)=(1-t)\gamma(s)+tx_0$ 直接收缩到 $x_0$）。二维球面 $S^2$ 也是单连通的——虽然球面上有像皮筋那样的回路，但只要稍微扰动让它避开北极点 $N$，由于 $S^2 \setminus \{N\} \cong \mathbb{R}^2$ 是凸的，它就能收缩成一个点。

---

## 3. 圆的基本群与覆盖空间

直觉上，圆周 $S^1 = \{z \in \mathbb{C} \colon \lvert z \rvert = 1\}$ 上绕 $n$ 圈的回路彼此不同伦，所以应当有 $\pi_1(S^1) \cong \mathbb{Z}$。如何严格证明这一点？最优雅的武器是**覆盖空间**（covering space）。

### 3.1 覆盖映射与提升引理

称连续满射 $p\colon \widetilde{X} \to X$ 为**覆盖映射**（covering map），如果每个点 $x \in X$ 都有开邻域 $U \ni x$，使得原像 $p^{-1}(U)$ 是 $\widetilde{X}$ 中互不相交的开集之并 $p^{-1}(U) = \bigsqcup_{\alpha} V_\alpha$，且限制 $p\rvert_{V_\alpha}\colon V_\alpha \to U$ 都是同胚。此时称 $U$ 被 $p$ **均匀覆盖**，称 $\widetilde{X}$ 是 $X$ 的覆盖空间。

最核心的例子是螺旋线覆盖圆周：

$$p\colon \mathbb{R} \to S^1, \qquad p(t) = e^{2\pi i t}.$$

$S^1$ 上任意真开弧 $U$ 的原像是一族彼此平移整数倍的开区间，每个开区间都被 $p$ 同胚映到 $U$。

覆盖映射拥有两项神奇的**提升性质**（lifting properties）：选定基点 $x_0 \in X$ 及纤维中的起点 $\widetilde{x}_0 \in p^{-1}(x_0)$。

1. **道路提升引理**：任意连续道路 $\gamma\colon [0,1] \to X$（$\gamma(0)=x_0$）都存在**唯一**的连续道路 $\widetilde{\gamma}\colon [0,1] \to \widetilde{X}$，满足 $\widetilde{\gamma}(0) = \widetilde{x}_0$ 且 $p \circ \widetilde{\gamma} = \gamma$。
2. **同伦提升引理**：若 $H\colon [0,1]\times[0,1]\to X$ 是定端同伦且 $H(0,t)=x_0$，则存在**唯一**的连续提升 $\widetilde{H}\colon [0,1]\times[0,1]\to \widetilde{X}$，满足 $\widetilde{H}(0,t)=\widetilde{x}_0$ 且 $p\circ \widetilde{H}=H$。特别是，**终点 $\widetilde{H}(1,t)$ 随 $t$ 连续变动但始终落在离散纤维 $p^{-1}(x_0)$ 内，因此必须保持恒定！**

> **提示**：证明提升引理的精髓是利用 $[0,1]$（或 $[0,1]^2$）的紧致性（Lebesgue 数引理），将其切成足够小的子区间/小方格，使每小块的像都落进某个均匀覆盖邻域 $U$；于是在每小块上直接用局部同胚逆映射 $(p\rvert_{V_\alpha})^{-1}$ 逐块拼接即可，唯一性则由小块连通性决定。

### 3.2 严格证明 $\pi_1(S^1, 1) \cong \mathbb{Z}$

对 $p\colon \mathbb{R} \to S^1$（$p(t)=e^{2\pi i t}$），取 $x_0 = 1$ 和 $\widetilde{x}_0 = 0$，纤维为 $p^{-1}(1) = \mathbb{Z}$。

对任意回路 $\gamma\colon [0,1] \to S^1$（$\gamma(0)=\gamma(1)=1$），由道路提升引理得唯一提升 $\widetilde{\gamma}\colon [0,1] \to \mathbb{R}$，满足 $\widetilde{\gamma}(0)=0$。由于 $e^{2\pi i \widetilde{\gamma}(1)} = \gamma(1) = 1$，终点 $\widetilde{\gamma}(1)$ 必为整数，称之为 $\gamma$ 的**绕数**（winding number）。定义映射

$$\Phi\colon \pi_1(S^1, 1) \to \mathbb{Z}, \qquad \Phi([\gamma]) = \widetilde{\gamma}(1).$$

逐项验证 $\Phi$ 是群同构：
- **良定义**：若 $\gamma_0 \simeq \gamma_1$，同伦提升引理保证它们的提升终点相同，即 $\widetilde{\gamma}_0(1) = \widetilde{\gamma}_1(1)$。
- **群同态**：设 $\widetilde{\gamma}(1) = m$，$\widetilde{\eta}(1) = n$。将 $\widetilde{\eta}$ 平移得 $t \mapsto \widetilde{\eta}(t) + m$，它依然是 $\eta$ 的提升且起点为 $m = \widetilde{\gamma}(1)$。把 $\widetilde{\gamma}$ 与 $\widetilde{\eta}+m$ 拼接即得 $\gamma * \eta$ 的唯一提升，其终点为 $m + n$。故 $\Phi([\gamma][\eta]) = \Phi([\gamma]) + \Phi([\eta])$。
- **满射**：对任意 $n \in \mathbb{Z}$，直线段 $\widetilde{\omega}_n(s) = ns$ 是回路 $\omega_n(s) = e^{2\pi i n s}$ 的提升，终点为 $n$，故 $\Phi([\omega_n]) = n$。
- **单射**：若 $\Phi([\gamma]) = 0$，则提升 $\widetilde{\gamma}$ 本身是 $\mathbb{R}$ 中从 $0$ 到 $0$ 的回路。因 $\mathbb{R}$ 是凸集，作直线同伦 $\widetilde{H}(s,t) = (1-t)\widetilde{\gamma}(s)$，再投射下去 $H = p \circ \widetilde{H}$ 即给出 $\gamma$ 到常值回路 $c_1$ 的定端同伦，所以 $[\gamma] = [c_1]$。

因此我们严格确立：

$$\boxed{\;\pi_1(S^1, 1) \cong \mathbb{Z}\;}$$

### 3.3 万有覆盖与物理呼应：$\mathrm{SU}(2) \to \mathrm{SO}(3)$

更一般地，如果 $p\colon \widetilde{X} \to X$ 是覆盖映射且 $\widetilde{X}$ 单连通（称 $\widetilde{X}$ 为**万有覆盖空间**），上面的论证几乎原封不动地推广为：$\pi_1(X,x_0)$ 与纤维 $p^{-1}(x_0)$ 有一一对应；特别是当 $p$ 是李群同态且核为离散正规子群 $K$ 时，

$$\pi_1(X) \cong K.$$

这在物理中有一个极著名的化身：三维旋转群 $\mathrm{SO}(3)$ 与自旋群 $\mathrm{SU}(2) \cong S^3$。由于 $S^3$ 单连通，而伴随表示给出 $2\text{-对-}1$ 覆盖同态

$$p\colon \mathrm{SU}(2) \to \mathrm{SO}(3), \qquad \ker p = \{+I, -I\} \cong \mathbb{Z}_2,$$

立刻得到

$$\pi_1(\mathrm{SO}(3)) \cong \mathbb{Z}_2.$$

这就是著名的“皮带把戏”与量子力学中半整数自旋态转 $2\pi$ 变负号、转 $4\pi$ 才复原的拓扑根源（详参[量子力学书：$\mathrm{SO}(3)$、$\mathrm{SU}(2)$ 与角动量](../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)）。

---

## 4. 闭可定向曲面的分类与亏格

### 4.1 闭曲面与可定向性

**拓扑曲面**（2-维拓扑流形）是第二可数、Hausdorff 的拓扑空间，其中每个点都有开邻域同胚于 $\mathbb{R}^2$。若曲面紧致且无边界，称为**闭曲面**（closed surface）。

直观上，曲面分两类：
- **可定向**（orientable）：能在整个曲面上连续一致地指定“顺时针/逆时针”（或局部法向量），里面不会出现反转。代表例子：球面 $S^2$、环面 $T^2$、带 $g$ 个孔的游泳圈 $\Sigma_g$。
- **不可定向**（non-orientable）：存在一条回路，把一个小箭头沿它推回起点时方向翻转（即嵌入了 Möbius 带）。代表例子：实射影平面 $\mathbb{R}P^2$、Klein 瓶 $K$。

### 4.2 多边形粘合表示与亏格 $g$

任意闭曲面都可以看成把一个平面多边形的边**成对粘合**而成的商空间。把每条带箭头的边按逆时针（或统一方向）绕多边形边界读一圈，若方向相反记为逆元，就得到一个**边界词**（boundary word）：

- **球面 $S^2$**：二边形的边界词 $aa^{-1}$。把两根同向的弧拉链一样缝在一起，就鼓成球面。
- **环面 $T^2$**：正方形的边界词 $aba^{-1}b^{-1}$。先粘合相对的一对边 $a$ 得到圆柱面，再粘合两端圆周 $b$ 得到环面。
- **实射影平面 $\mathbb{R}P^2$**（不可定向对照）：二边形边界词 $aa$（对径粘合）。
- **Klein 瓶 $K$**（不可定向对照）：正方形边界词 $aba^{-1}b$。

把两个曲面各挖去一个小圆盘，再沿边界圆周粘合起来，称为**连通和**（connected sum），记作 $S_1 \# S_2$。它对应的多边形边界词就是把各自的边界词简单拼在一起！

将 $g$ 个环面做连通和，得到一个带有 $g$ 个“把手/孔洞”的闭可定向曲面，记作 $\Sigma_g = (T^2)^{\# g}$（约定 $\Sigma_0 = S^2$）。整数 $g \in \mathbb{Z}_{\ge 0}$ 称为曲面的**亏格**（genus）。$\Sigma_g$ 的标准 $4g$-边形边界词为：

$$a_1 b_1 a_1^{-1} b_1^{-1}\, a_2 b_2 a_2^{-1} b_2^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1} = \prod_{i=1}^g [a_i, b_i],$$

其中 $[a_i,b_i] = a_i b_i a_i^{-1} b_i^{-1}$ 是交换子。

> **重要** · **闭可定向曲面分类定理**：每一个连通的闭可定向曲面都同胚于唯一的 $\Sigma_g$（$g \ge 0$）。换言之，**亏格 $g$ 是闭可定向曲面的完全拓扑不变量**。

（完整的不可定向版还包含 $(\mathbb{R}P^2)^{\# k}$，$k \ge 1$；用多边形剪贴归纳法可以把任意成对粘合的多边形规整到这三种标准型之一。）

### 4.3 $\Sigma_g$ 的基本群

在 $4g$-边形的粘合下，所有边都变成基于同一个顶点 $x_0$ 的回路 $a_1, b_1, \dots, a_g, b_g$，而整个 $4g$-边形的内部圆盘提供了一条把边界词 $\prod_{i=1}^g [a_i,b_i]$ 收缩为常值回路的同伦关系。由 Seifert–van Kampen 定理可得基本群的群展示：

$$\pi_1(\Sigma_g) \cong \left\langle a_1, b_1, \dots, a_g, b_g \;\middle|\; \prod_{i=1}^g [a_i, b_i] = 1 \right\rangle.$$

特别地：
- $g=0$：$\pi_1(S^2) = \{1\}$（单连通）。
- $g=1$：$\pi_1(T^2) = \langle a, b \mid aba^{-1}b^{-1} = 1 \rangle \cong \mathbb{Z}^2$（自由阿贝尔群；也可用万有覆盖 $\mathbb{R}^2 \to \mathbb{R}^2/\mathbb{Z}^2 = T^2$ 直接证得）。
- $g \ge 2$：$\pi_1(\Sigma_g)$ 是无限非阿贝尔群。

注意一个绝佳的伏笔：如果强行把 $\pi_1(\Sigma_g)$ **阿贝尔化**（令所有生成元彼此可交换），那么关系式 $\prod_{i=1}^g [a_i,b_i] = 1$ 就自动变成恒等式 $1 = 1$！于是剩下一个自由阿贝尔群 $\mathbb{Z}^{2g}$。这正是下一章的一维同调群 $H_1(\Sigma_g, \mathbb{Z}) \cong \mathbb{Z}^{2g}$。

---

## 5. Euler 示性数与多边形验证

对任何用多边形/三角形剖分出来的闭曲面，记顶点、边、面的数目分别为 $V, E, F$，定义 **Euler 示性数**（Euler characteristic）：

$$\chi(S) = V - E + F.$$

Euler（1752）对凸多面体发现 $V - E + F = 2$，后来人们意识到它**完全不依赖于剖分方式**，只依赖曲面的拓扑类型（下一章将用同调群与秩-零度定理严格证明这一拓扑不变性）。

我们来逐个用多边形粘合**亲手核对** $\chi(\Sigma_g) = 2 - 2g$：

### 5.1 球面 $S^2$（$g=0$）

- 正四面体：$V=4, E=6, F=4 \implies \chi = 4 - 6 + 4 = 2$。
- 正立方体：$V=8, E=12, F=6 \implies \chi = 8 - 12 + 6 = 2$。
- 二边形 $aa^{-1}$：边 $a$ 与 $a^{-1}$ 粘合后只剩 $E=1$ 条边；由于方向相反，头尾两个顶点仍各自独立，故 $V=2$；面数 $F=1$。同样 $\chi = 2 - 1 + 1 = 2$。

### 5.2 环面 $T^2$（$g=1$）

正方形边界词 $aba^{-1}b^{-1}$。按顺序标出四个顶点为 $v_1 \xrightarrow{a} v_2 \xrightarrow{b} v_3 \xrightarrow{a^{-1}} v_4 \xrightarrow{b^{-1}} v_1$：
- 粘合 $a$ 与 $a^{-1}$（注意反向）：$a$ 的起点 $v_1$ 粘到 $a^{-1}$ 的终点 $v_4$，即 $v_1 \sim v_4$；$a$ 的终点 $v_2$ 粘到 $a^{-1}$ 的起点 $v_3$，即 $v_2 \sim v_3$。
- 粘合 $b$ 与 $b^{-1}$：$v_2 \sim v_1$ 且 $v_3 \sim v_4$。

所有四个顶点全被等同为同一个点！因此 $V = 1$，$E = 2$（即 $a, b$），$F = 1$，得：

$$\chi(T^2) = 1 - 2 + 1 = 0.$$

### 5.3 双环面 $\Sigma_2$（$g=2$）

八边形边界词 $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$。沿着八边形顺时针追顶点（设起点为 $P$）：
- 经 $a_1$ 到 $Q$，经 $b_1$ 到 $R$，经 $a_1^{-1}$ 到 $S$，经 $b_1^{-1}$ 到 $T$；
- 再经 $a_2$ 到 $U$，经 $b_2$ 到 $V$，经 $a_2^{-1}$ 到 $W$，经 $b_2^{-1}$ 回到 $P$。

与环面那一段完全一样，第一组 $a_1, b_1$ 粘合迫使 $P \sim Q \sim R \sim S \sim T$；第二组 $a_2, b_2$ 粘合迫使 $T \sim U \sim V \sim W \sim P$。全部八个顶点汇合为 **$V = 1$** 个点！而边数 $E = 4$（即 $a_1, b_1, a_2, b_2$），面数 $F = 1$，于是：

$$\chi(\Sigma_2) = 1 - 4 + 1 = -2.$$

### 5.4 一般亏格 $g$ 的曲面 $\Sigma_g$

推广到 $4g$-边形 $\prod_{i=1}^g a_i b_i a_i^{-1} b_i^{-1}$（$g \ge 1$）：
- 第 $i$ 段 $a_i b_i a_i^{-1} b_i^{-1}$ 把它上面的 5 个相邻顶点全部等同于同一个点，从而把整圈 $4g$ 个顶点链式串联成唯一等价类，故 $V = 1$；
- $4g$ 条边两两配对粘合，故 $E = 2g$；
- 多边形内部只有 $F = 1$ 个面。

合起来（并涵盖 $g=0$ 的 $\chi(S^2)=2$）得到著名公式：

$$\boxed{\;\chi(\Sigma_g) = 2 - 2g\;}$$

| 曲面 | 可定向 | 亏格 $g$ | 标准边界词 | $(V, E, F)$ | $\chi = V-E+F$ | 基本群 $\pi_1$ |
| --- | --- | --- | --- | --- | --- | --- |
| $S^2$ | 是 | $0$ | $aa^{-1}$ | $(2, 1, 1)$ | $2$ | $\{1\}$ |
| $T^2$ | 是 | $1$ | $aba^{-1}b^{-1}$ | $(1, 2, 1)$ | $0$ | $\mathbb{Z}^2$ |
| $\Sigma_2$ | 是 | $2$ | $[a_1,b_1][a_2,b_2]$ | $(1, 4, 1)$ | $-2$ | $\langle a_1,b_1,a_2,b_2 \mid [a_1,b_1][a_2,b_2]=1 \rangle$ |
| $\Sigma_g$ | 是 | $g$ | $\prod_{i=1}^g [a_i,b_i]$ | $(1, 2g, 1)$ | $2-2g$ | $\langle a_i,b_i \mid \prod_{i=1}^g [a_i,b_i]=1 \rangle$ |
| $\mathbb{R}P^2$ | 否 | — | $aa$ | $(1, 1, 1)$ | $1$ | $\mathbb{Z}_2$ |
| Klein 瓶 | 否 | — | $aba^{-1}b$ | $(1, 2, 1)$ | $0$ | $\langle a,b \mid aba^{-1}b=1 \rangle$ |

> **注记**：注意环面 $T^2$ 与 Klein 瓶的 $\chi$ 都是 $0$，所以单独的 $\chi$ 只能区分所有可定向闭曲面，却不能把可定向与不可定向混在一起区分；必须同时标明可定向性。

---

## 6. 复环面、紧黎曼面与代数曲线的桥梁

为什么读数论和朗兰兹纲领时，人们动不动就说“一条亏格 $g$ 的光滑射影代数曲线是一个带 $g$ 个孔的甜甜圈”？这背后的数学桥梁叫做**黎曼面**（Riemann surface）。

### 6.1 复结构自动蕴含可定向

把二维实曲面升级为一维**复流形**——要求每个局部坐标卡都映到 $\mathbb{C}$ 中的开集，且坐标变换函数全都是**全纯函数**（holomorphic）——这样的空间称为**黎曼面**。

由于非退化全纯函数 $w = f(z)$ 在实坐标 $(x,y) \mapsto (u,v)$ 下的 Jacobian 行列式等于 $\lvert f'(z)\rvert^2 \gt 0$（由 Cauchy–Riemann 方程 $u_x=v_y, u_y=-v_x$ 立得），全纯坐标变换**自动保持定向**！因此，**任何连通紧黎曼面的底层拓扑曲面必是某个闭可定向曲面 $\Sigma_g$**，其亏格 $g$ 就是一个最核心的整数不变量。

### 6.2 复环面 $\mathbb{C}/\Lambda$ 与 $g=1$

最精妙的紧黎曼面构造来自**格子**（lattice）。在复平面 $\mathbb{C}$ 中取两个在 $\mathbb{R}$ 上线性无关的复数 $\omega_1, \omega_2 \in \mathbb{C}$，它们张成一个离散加法子群：

$$\Lambda = \mathbb{Z}\omega_1 \oplus \mathbb{Z}\omega_2 = \{m\omega_1 + n\omega_2 \colon m, n \in \mathbb{Z}\}.$$

考虑商群 $E_\Lambda = \mathbb{C}/\Lambda$。从拓扑上看，每个点都能唯一平移进基本平行四边形 $\{t_1\omega_1 + t_2\omega_2 \colon 0 \le t_1, t_2 \lt 1\}$，且对边按 $\omega_1$ 与 $\omega_2$ 等同——这正是正方形边界词 $aba^{-1}b^{-1}$ 的粘合！所以拓扑上：

$$\mathbb{C}/\Lambda \cong T^2 = \Sigma_1 \quad (g = 1).$$

但 $\mathbb{C}/\Lambda$ 不止是拓扑环面：由于平移 $z \mapsto z + \omega$ 是全纯映射，商映射 $\mathbb{C} \to \mathbb{C}/\Lambda$ 把 $\mathbb{C}$ 的复结构直接传递给了 $\mathbb{C}/\Lambda$，使其成为一个**亏格 $1$ 的紧黎曼面**，同时还是一个**复阿贝尔李群**（复平面加法直接下降到商空间）。

更妙的是，通过伸缩旋转 $\lambda = \omega_1^{-1}$，可把格子标准化为 $\Lambda_\tau = \mathbb{Z} \oplus \mathbb{Z}\tau$，其中 $\tau = \omega_2/\omega_1$ 落在上半复平面 $\mathbb{H} = \{\tau \in \mathbb{C} \colon \operatorname{Im}\tau \gt 0\}$。换一组生成基对应 $\mathrm{SL}_2(\mathbb{Z})$ 的 Möbius 变换 $\tau \mapsto \frac{a\tau+b}{c\tau+d}$。因此，复环面的复结构模空间恰好是商空间 $\mathbb{H}/\mathrm{SL}_2(\mathbb{Z})$——这正是**模形式**登上数论舞台的几何原点！

### 6.3 黎曼面与代数曲线、椭圆曲线及阿贝尔簇

19 世纪黎曼与 20 世纪代数几何的辉煌定理告诉我们：

> **紧黎曼面与光滑复射影代数曲线是一回事**（两个范畴等价）。

- **$g = 0$**：只有一种复结构，即黎曼球面 $\mathbb{C}\cup\{\infty\} \cong \mathbb{P}^1(\mathbb{C})$（复射影直线）。
- **$g = 1$**：每一条带指定基点 $O$ 的光滑复射影三次曲线（即**椭圆曲线** $E$），通过 Weierstrass $\wp$-函数都全纯群同构于某个复环面 $E(\mathbb{C}) \cong \mathbb{C}/\Lambda$（详参[代数几何书：代数曲线、椭圆曲线与阿贝尔簇](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)）。
- **$g \ge 2$**：一般紧黎曼面 $\Sigma_g$ 不再具有群结构，但它拥有一个天然的 $g$ 维复环面伴侣 $\mathbb{C}^g/\Lambda$（由 $g$ 个线性无关的全纯 1-形式在 $H_1(\Sigma_g,\mathbb{Z}) \cong \mathbb{Z}^{2g}$ 上积分产生），称为它的 **Jacobian 簇** $\operatorname{Jac}(C)$。带有代数结构（极化条件）的高维复环面 $\mathbb{C}^g/\Lambda$ 正是**阿贝尔簇**（abelian variety）在复数上的面孔。

至此，“拓扑亏格 $g$”就为后续阅读 John Baez *Post-Millennium Problem 1* 中“every abelian variety and curve of any genus over $\mathbb{Q}$ is modular”埋下了关键伏笔。

---

## 7. 小结

- 道路同伦等价类在拼接运算下构成基本群 $\pi_1(X,x_0)$；它是同伦不变量，且具有协变函子性 $f_*\colon \pi_1(X,x_0) \to \pi_1(Y,f(x_0))$。
- 覆盖空间的道路提升与同伦提升引理是计算基本群的核心工具：由 $\mathbb{R} \to S^1$ 证得 $\pi_1(S^1) \cong \mathbb{Z}$，由 $\mathrm{SU}(2) \to \mathrm{SO}(3)$ 证得 $\pi_1(\mathrm{SO}(3)) \cong \mathbb{Z}_2$。
- 每个连通闭可定向曲面都唯一同胚于某个 $g$ 孔环面 $\Sigma_g = (T^2)^{\# g}$，可用 $4g$-边形 $\prod_{i=1}^g [a_i,b_i]$ 粘合得到，且 Euler 示性数满足 $\chi(\Sigma_g) = V - E + F = 2 - 2g$。
- $\pi_1(\Sigma_g) = \langle a_i,b_i \mid \prod [a_i,b_i]=1 \rangle$ 在 $g\ge 2$ 时是非阿贝尔群，但其阿贝尔化简化为 $\mathbb{Z}^{2g}$。
- 紧黎曼面自动可定向，与复数域上的光滑射影代数曲线等价；其中 $g=0$ 是 $\mathbb{P}^1(\mathbb{C})$，$g=1$ 的复环面 $\mathbb{C}/\Lambda$ 正是椭圆曲线，而高维复环面 $\mathbb{C}^g/\Lambda$ 为阿贝尔簇与 Jacobian 簇铺平道路。

---

## 自检问题

**1.** 证明基本群 $\pi_1(X,x_0)$ 在拓扑空间乘积下满足 $\pi_1(X \times Y, (x_0, y_0)) \cong \pi_1(X, x_0) \times \pi_1(Y, y_0)$，并由此立即算出环面 $T^2 = S^1 \times S^1$ 的基本群。

<details markdown="1"><summary>点击显示答案</summary>

设两个投影映射为 $p_1\colon X\times Y \to X$ 与 $p_2\colon X\times Y \to Y$。由函子性，它们诱导群同态

$$\Phi\colon \pi_1(X\times Y, (x_0,y_0)) \to \pi_1(X,x_0) \times \pi_1(Y,y_0), \qquad [\gamma] \mapsto \bigl([p_1\circ\gamma],\, [p_2\circ\gamma]\bigr).$$

构造逆映射：给定 $[\alpha] \in \pi_1(X,x_0)$ 和 $[\beta] \in \pi_1(Y,y_0)$，定义回路 $\gamma(s) = (\alpha(s), \beta(s))$。若 $\alpha \simeq \alpha'$（通过 $H_1$）且 $\beta \simeq \beta'$（通过 $H_2$），则 $H(s,t) = (H_1(s,t), H_2(s,t))$ 是连续的定端同伦，所以 $\Psi([\alpha],[\beta]) = [(\alpha,\beta)]$ 良定义。显然 $\Phi \circ \Psi = \mathrm{id}$ 且 $\Psi \circ \Phi = \mathrm{id}$，故 $\Phi$ 是群同构。

应用到 $T^2 = S^1 \times S^1$，结合 $\pi_1(S^1) \cong \mathbb{Z}$，立得 $\pi_1(T^2) \cong \mathbb{Z} \times \mathbb{Z} = \mathbb{Z}^2$。

</details>

**2.** 在证明 $\pi_1(S^1, 1) \cong \mathbb{Z}$ 时，若把回路 $\omega_n(s) = e^{2\pi i n s}$ 换成先顺时针绕 2 圈再逆时针绕 5 圈的回路，它的唯一提升 $\widetilde{\gamma}(s)$ 终点是多少？为什么该回路必与 $\omega_3$ 定端同伦？

<details markdown="1"><summary>点击显示答案</summary>

顺时针绕 2 圈对应 $\gamma_1(s) = e^{-4\pi i s}$，提升为 $\widetilde{\gamma}_1(s) = -2s$，终点为 $-2$；逆时针绕 5 圈对应 $\gamma_2(s) = e^{10\pi i s}$，从 $-2$ 出发的提升为 $\widetilde{\gamma}_2(s) = -2 + 5s$，终点为 $-2 + 5 = 3$。

因此拼接回路 $\gamma = \gamma_1 * \gamma_2$ 的提升终点为 $\widetilde{\gamma}(1) = 3 = \widetilde{\omega}_3(1)$。在 $\mathbb{R}$ 中，两条从 $0$ 到 $3$ 的道路可通过直线插值

$$\widetilde{H}(s,t) = (1-t)\widetilde{\gamma}(s) + t(3s)$$

定端同伦（端点 $\widetilde{H}(0,t)=0$、$\widetilde{H}(1,t)=3$ 不动）。投射下去 $H(s,t) = e^{2\pi i \widetilde{H}(s,t)}$ 即为 $\gamma$ 到 $\omega_3$ 的定端同伦，这也印证了同构 $\Phi$ 的单射性。

</details>

**3.** 把正六边形的对边按边界词 $abca^{-1}b^{-1}c^{-1}$ 粘合，先求出粘合后的 $(V, E, F)$ 与 $\chi$，再判断这个闭曲面是否可定向以及同胚于哪一个标准曲面。

<details markdown="1"><summary>点击显示答案</summary>

将六边形六个顶点按边界顺序标为 $v_1 \xrightarrow{a} v_2 \xrightarrow{b} v_3 \xrightarrow{c} v_4 \xrightarrow{a^{-1}} v_5 \xrightarrow{b^{-1}} v_6 \xrightarrow{c^{-1}} v_1$。逐对粘合：
- $a$ 与 $a^{-1}$ 反向粘合：$v_1 \sim v_5$，$v_2 \sim v_4$；
- $b$ 与 $b^{-1}$ 反向粘合：$v_2 \sim v_6$，$v_3 \sim v_5$；
- $c$ 与 $c^{-1}$ 反向粘合：$v_3 \sim v_1$，$v_4 \sim v_6$。

整理等价类得到两组独立顶点：

$$\{v_1, v_3, v_5\} \quad \text{与} \quad \{v_2, v_4, v_6\}.$$

所以 $V = 2$。边数 $E = 3$（即 $a, b, c$），面数 $F = 1$。Euler 示性数为

$$\chi = V - E + F = 2 - 3 + 1 = 0.$$

可定向性检查：每对边在多边形边界上都一正一反出现，粘合时保持内部定向一致（可在多边形平面给每条边画指向内部的法向量，粘合后始终变成指向对方的切向），因此该曲面**可定向**。由闭可定向曲面分类定理，$\chi = 2 - 2g = 0 \implies g = 1$，故它同胚于**环面 $T^2$**！

</details>

**4.** 设两个格子 $\Lambda_1 = \mathbb{Z} + \mathbb{Z}i$ 和 $\Lambda_2 = \mathbb{Z}(1+i) + \mathbb{Z}(1-i)$。它们作为 $\mathbb{C}$ 的子群是否相等？对应的两个复环面 $\mathbb{C}/\Lambda_1$ 与 $\mathbb{C}/\Lambda_2$ 是否同构？

<details markdown="1"><summary>点击显示答案</summary>

先看子群是否相等：$1+i, 1-i \in \Lambda_1$，故 $\Lambda_2 \subseteq \Lambda_1$。反过来，$(1+i)+(1-i) = 2$，得不到 $1$（事实上所有 $a(1+i)+b(1-i) = (a+b) + (a-b)i$ 的实部与虚部奇偶性相同，故 $1 \notin \Lambda_2$）。所以 $\Lambda_2$ 是 $\Lambda_1$ 的指数为 $2$ 的真子群，两者**不相等**。

但看复环面是否同构：注意到 $1 - i = (1-i)\cdot 1$ 且 $1 + i = (1-i)\cdot i$，于是

$$\Lambda_2 = (1-i)\Lambda_1.$$

复数乘法 $z \mapsto (1-i)z$ 是 $\mathbb{C}$ 的双全纯群自同构，它把 $\Lambda_1$ 精确映到 $\Lambda_2$，因此诱导了复李群同构（双全纯群同构）

$$\mathbb{C}/\Lambda_1 \xrightarrow{\;\sim\;} \mathbb{C}/\Lambda_2.$$

（若用参数 $\tau$ 验证：$\tau_1 = i$，$\tau_2 = \frac{1+i}{1-i} = \frac{(1+i)^2}{2} = i$，完全相等！）

</details>

**5.** 若把一个紧黎曼面 $\Sigma_g$ 看成闭可定向曲面，为什么球面 $S^2$ 上存在非恒定亚纯函数却不存在非恒定全纯函数，而亏格 $g=1$ 的复环面 $\mathbb{C}/\Lambda$ 上至少需要什么样的极点才能造出非恒定双周期函数（椭圆函数）？

<details markdown="1"><summary>点击显示答案</summary>

第一问：任何紧黎曼面 $X$ 上的全纯函数 $f\colon X \to \mathbb{C}$ 连续且定义域紧致，故 $\lvert f(z)\rvert$ 在某点 $p \in X$ 取得全局最大值。在 $p$ 周围的局部复坐标卡中应用最大模原理，$f$ 在该邻域内必为常值；由连通性，整个 $X$ 上 $f$ 恒为常值。但允许极点后，$S^2 = \mathbb{P}^1(\mathbb{C})$ 上存在最简单的有理函数 $f(z)=z$（只有一个一阶极点在 $\infty$）。

第二问：设 $f$ 是 $\mathbb{C}/\Lambda$ 上的亚纯函数（双周期亚纯函数）。沿着基本平行四边形边界 $\partial P$（微移以避开极点）积分，由于对边取值相同而积分方向相反，

$$2\pi i \sum_{p \in P} \operatorname{Res}_p(f) = \oint_{\partial P} f(z)\,\mathrm{d}z = 0.$$

如果 $f$ 在一个周期平行四边形内**只有一个一阶极点** $p$，其留数必然非零，与留数之和为 $0$ 矛盾！因此非恒定椭圆函数在一个周期内至少要有**两个一阶极点**或**一个二阶极点**（比如 Weierstrass $\wp$-函数在 $\Lambda$ 上有唯一二阶极点，而 $\wp'$ 有唯一三阶极点——这正好支撑第 2 章代数几何里椭圆曲线 $E(\mathbb{C}) \cong \mathbb{C}/\Lambda$ 的映射！）。

</details>

---

## 参考

- Munkres, *Topology* (2nd ed.), Ch. 9（第 51–54 节：同伦、基本群、覆盖空间、$\pi_1(S^1)$）；Ch. 12（第 74–75 节：曲面分类与多边形粘合）。
- Hatcher, *Algebraic Topology*, Ch. 1, §1.1–1.3（基本群、van Kampen 定理、覆盖空间与提升性质）。
- Fulton, *Algebraic Topology: A First Course*, Ch. 11–14（基础拓扑与曲面分类直觉）。
- Silverman, *The Arithmetic of Elliptic Curves* (2nd ed.), Ch. VI, §1–2（格子 $\Lambda$ 与复环面 $\mathbb{C}/\Lambda$）。
