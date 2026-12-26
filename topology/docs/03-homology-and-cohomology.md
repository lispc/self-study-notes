# 同调与上同调入门

> 路线图位置：拓扑学 第 3 章  
> 前置知识：[曲面、亏格与基本群](./02-surfaces-genus-fundamental-group.md)、线性代数（矩阵秩、零空间、商空间、对偶空间）、[模块、张量积与范畴直觉](../../abstract-algebra/docs/07-modules-tensors-categories.md)（链复形基础）  
> 学习目标：理解单纯复形、链群 $C_k$ 与边界算子 $\partial_k$ 并严格证明 $\partial^2=0$；掌握同调群 $H_k(X)$、Betti 数 $b_k$ 与 Euler–Poincaré 公式；亲手算通 $S^1, S^2, T^2, \Sigma_g$ 的同调群；理解对偶化得到的上同调群 $H^k(X)$、反变函子性、杯积与 Poincaré 对偶，并明白为何博客把 $H^k(X)$ 称为“形状 $X$ 的第 $k$ 维部分”。

---

## 1. 一句话总结

**同调群 $H_k = \ker\partial_k / \operatorname{im}\partial_{k+1}$ 把“边界为零但自身不是边界”的 $k$ 维洞线性代数化为易算的向量空间，其对偶上同调群 $H^k$ 更额外配备了反变拉回和杯积环结构，使我们能把一个几何形状干净地拆成第 $0, 1, 2, \dots, n$ 维的“零件”。**

---

## 2. 为何需要比基本群更好用的不变量

基本群 $\pi_1(X)$ 非常直观，但它有三个明显短板：

1. **非阿贝尔，难比较**：$\pi_1(\Sigma_g)$ 用生成元和关系式给出，一般群的“同构问题”在算法上甚至不可判定；而如果换成向量空间，只看一个整数——维数——就能彻底分类。
2. **只看得见一维回路**：$S^2$ 和 $S^3$ 的基本群都是平凡群 $\{1\}$，$\pi_1$ 根本分不出球壳里的“二维空腔”和“三维空腔”。
3. **高阶同伦群太狂野**：虽然存在高阶同伦群 $\pi_k(X)$，但它们极其难算（连球面的 $\pi_k(S^n)$ 至今都没全部算出来，例如 $\pi_4(S^2) \cong \mathbb{Z}_2$！）。

**同调理论**（homology）换了一个绝妙的思路：允许把几何块做**形式整数/有理线性组合**，并强制顺序无关（阿贝尔化）。代价是丢失了一些精细扭结信息，换来的回报是巨大的：**它既能探测任意 $k$ 维洞，又能直接用线性代数轻松算出！**

---

## 3. 单纯复形、链群与边界算子

### 3.1 单纯形与 $\Delta$-复形

在 $\mathbb{R}^N$ 中，取 $k+1$ 个仿射无关的顶点 $v_0, v_1, \dots, v_k$，它们的凸包称为一个 **$k$-单纯形**（$k$-simplex），记作 $[v_0, \dots, v_k]$：
- $0$-单纯形 $[v_0]$：点；
- $1$-单纯形 $[v_0, v_1]$：有向线段（从 $v_0$ 指向 $v_1$）；
- $2$-单纯形 $[v_0, v_1, v_2]$：带定向三角形（按 $v_0 \to v_1 \to v_2$ 绕行）；
- $3$-单纯形 $[v_0, v_1, v_2, v_3]$：带定向四面体。

按顺序约定：**奇排列交换顶点顺序会变号**（例如 $[v_1, v_0] = -[v_0, v_1]$）。去掉第 $i$ 个顶点后剩下的 $(k-1)$-单纯形称为它的一个面。

把许多单纯形沿着它们的面粘合在一起得到**单纯复形**（要求任意两个单纯形至多共用一个面）；若允许同一单纯形的顶点或边被粘合到一起（只要内部不撕裂），就得到计算起来轻便得多的 **$\Delta$-复形**（如用一个顶点、一条边拼成圆 $S^1$）。两者的同调群是完全同构的（更严格的奇异同调还能处理任意拓扑空间，不依赖三角剖分）。

### 3.2 链群 $C_k$ 与边界算子 $\partial_k$

固定系数环 $R$（常取整数 $\mathbb{Z}$ 或有理数 $\mathbb{Q}$；取 $\mathbb{Q}$ 时下面都是有限维向量空间）。定义第 $k$ **链群** $C_k(X, R)$ 为所有 $k$-单纯形生成的形式线性组合：

$$C_k(X, R) = \left\{\, \sum_\alpha r_\alpha \sigma_\alpha \;\colon\; r_\alpha \in R,\; \sigma_\alpha \text{ 为 } k\text{-单纯形}\,\right\}.$$

（约定 $k \lt 0$ 时 $C_k = 0$。）

定义一个 $R$-线性映射 $\partial_k\colon C_k(X,R) \to C_{k-1}(X,R)$，称为**边界算子**（boundary operator），它在生成元上的作用为：

$$\partial_k [v_0, v_1, \dots, v_k] = \sum_{i=0}^k (-1)^i [v_0, \dots, \widehat{v_i}, \dots, v_k],$$

其中 $\widehat{v_i}$ 表示删去顶点 $v_i$。

检查低维例子，几何意义瞬间清晰：
- $\partial_1 [v_0, v_1] = [v_1] - [v_0]$（终点减起点）；
- $\partial_2 [v_0, v_1, v_2] = [v_1, v_2] - [v_0, v_2] + [v_0, v_1] = [v_0, v_1] + [v_1, v_2] + [v_2, v_0]$（正好绕三角形边界转一圈！）；
- $\partial_0 [v_0] = 0$。

### 3.3 核心恒等式：$\partial_{k-1} \circ \partial_k = 0$

“**边界的边界一定是零**”——一段封闭曲线没有端点，一个四面体的表面也没有边线。我们用两行代数**严格证明**对任意 $k \ge 1$ 都有 $\partial_{k-1} \circ \partial_k = 0$：

对任意 $k$-单纯形 $[v_0, \dots, v_k]$，展开两次求边界：

$$\partial_{k-1}\bigl(\partial_k [v_0, \dots, v_k]\bigr) = \sum_{i=0}^k (-1)^i\, \partial_{k-1}[v_0, \dots, \widehat{v_i}, \dots, v_k].$$

在内层求和中，如果再删去一个顶点 $v_j$（$j \neq i$）：
- 当 **$j \lt i$** 时，$v_j$ 在 $[v_0,\dots,\widehat{v_i},\dots,v_k]$ 中的位置下标仍是 $j$，贡献符号为 $(-1)^i(-1)^j = (-1)^{i+j}$；
- 当 **$j \gt i$** 时，由于前面的 $v_i$ 已被删掉，$v_j$ 的位置下标前移了 $1$ 位变成 $j-1$，贡献符号为 $(-1)^i(-1)^{j-1} = -(-1)^{i+j}$！

于是整个双求和拆成两半：

$$\sum_{0 \le j \lt i \le k} (-1)^{i+j} [v_0,\dots,\widehat{v_j},\dots,\widehat{v_i},\dots,v_k] \;+\; \sum_{0 \le i \lt j \le k} (-1)^{i+j-1} [v_0,\dots,\widehat{v_i},\dots,\widehat{v_j},\dots,v_k].$$

在第二项中互换哑指标 $i \leftrightarrow j$，两项符号恰好相反、逐项抵消，结果严格等于 $0$！

满足 $\partial_{k-1}\circ\partial_k = 0$ 的代数序列

$$\cdots \longrightarrow C_{k+1} \xrightarrow{\;\partial_{k+1}\;} C_k \xrightarrow{\;\partial_k\;} C_{k-1} \longrightarrow \cdots \longrightarrow C_0 \xrightarrow{\;0\;} 0$$

就称为一个**链复形**（chain complex）。

---

## 4. 同调群、Betti 数与 Euler–Poincaré 公式

### 4.1 闭链、边缘链与同调群

由于 $\partial_k \circ \partial_{k+1} = 0$，所有 $k$ 维“边界”都自动没有边界：
- **$k$-闭链**（cycles）：$Z_k = \ker \partial_k$（没有边界的 $k$-链，像闭曲线或闭曲面）；
- **$k$-边缘链**（boundaries）：$B_k = \operatorname{im} \partial_{k+1}$（本身就是某个 $(k+1)$-链的边界）。

总有子空间包含 $B_k \subseteq Z_k$。把那些“能填成高一维实心块边界”的平庸闭链模掉，就定义了第 $k$ **同调群**（homology group）：

$$\boxed{\;H_k(X, R) = \frac{Z_k}{B_k} = \frac{\ker \partial_k}{\operatorname{im} \partial_{k+1}}\;}$$

在整数系数下，有限复形的 $H_k(X, \mathbb{Z})$ 是有限生成阿贝尔群，按分类定理可分解为自由部分 $\mathbb{Z}^{b_k}$ 加上有限**挠子群** $T_k$（例如 $\mathbb{R}P^2$ 的 $H_1(\mathbb{R}P^2, \mathbb{Z}) \cong \mathbb{Z}_2$）。一旦改用有理系数 $\mathbb{Q}$，挠元在 $\mathbb{Q}$ 上全部消失（因为 $2x=0 \implies x=0$），$H_k(X, \mathbb{Q})$ 就是一个纯向量空间！其维数称为第 $k$ **Betti 数**：

$$b_k(X) = \dim_{\mathbb{Q}} H_k(X, \mathbb{Q}).$$

几何直觉极其清晰：
- $b_0$ = $X$ 的道路连通分支个数；
- $b_1$ = $X$ 上独立的“1 维环/隧道”个数；
- $b_2$ = $X$ 上独立的“2 维封闭空腔”个数。

（此外，Hurewicz 定理指出：对任何道路连通空间，$H_1(X, \mathbb{Z}) \cong \pi_1(X, x_0)^{\mathrm{ab}}$——正是把上一章的基本群阿贝尔化！）

### 4.2 Euler–Poincaré 公式的完整证明

上一章说过 $\chi(X) = \sum_k (-1)^k (\text{第 } k \text{ 维胞腔数})$ 不依赖于剖分方式。用线性代数的**秩-零度定理**，三行就能证明它等于 Betti 数的交错和：

设有限复形在 $\mathbb{Q}$ 系数下的链群维数为 $c_k = \dim C_k$，$z_k = \dim Z_k$，$b_k' = \dim B_k$（注意区别于 Betti 数 $b_k$）。由秩-零度定理应用于 $\partial_k\colon C_k \to C_{k-1}$，有 $c_k = z_k + b_{k-1}'$；由商空间维数公式应用于 $H_k = Z_k / B_k$，有 $b_k = z_k - b_k'$。两式取交错和（有限项望远镜抵消，边界 $b_{-1}' = 0$ 且最高维 $b_N' = 0$）：

$$\sum_{k=0}^N (-1)^k c_k = \sum_{k=0}^N (-1)^k (z_k + b_{k-1}') = \sum_{k=0}^N (-1)^k z_k - \sum_{k=0}^N (-1)^k b_k' = \sum_{k=0}^N (-1)^k (z_k - b_k') = \sum_{k=0}^N (-1)^k b_k.$$

于是得到著名的 **Euler–Poincaré 公式**：

$$\boxed{\;\chi(X) = \sum_{k \ge 0} (-1)^k c_k = \sum_{k \ge 0} (-1)^k b_k(X)\;}$$

因为同调群是拓扑不变量，右边完全不依赖三角剖分，从而一举证明了 $\chi(X)$ 是纯粹的拓扑不变量！

---

## 5. 亲手算通四个经典空间

以下用 $\mathbb{Z}$ 系数直接计算（同时读出 $\mathbb{Q}$ 系数下的 Betti 数 $b_k$），感受一下它到底有多好算！

### 5.1 圆 $S^1$

用最简 $\Delta$-复形：$1$ 个顶点 $v$，$1$ 条有向边 $e$（起点和终点都是 $v$），没有 $2$-单纯形。链复形为：

$$0 \longrightarrow \mathbb{Z}\langle e \rangle \xrightarrow{\;\partial_1\;} \mathbb{Z}\langle v \rangle \longrightarrow 0.$$

计算边界：$\partial_1(e) = v - v = 0$，所以 $\partial_1 = 0$！于是：
- $H_0(S^1) = \mathbb{Z}\langle v \rangle / 0 \cong \mathbb{Z} \implies b_0 = 1$；
- $H_1(S^1) = \mathbb{Z}\langle e \rangle / 0 \cong \mathbb{Z} \implies b_1 = 1$；
- $H_k(S^1) = 0$（$k \ge 2$）。

核对 Euler 示性数：$c_0 - c_1 = 1 - 1 = 0$，$b_0 - b_1 = 1 - 1 = 0$。

### 5.2 球面 $S^2$

用两个 $2$-单纯形 $U, L$（上半球与下半球），它们的边界是同一圈三角形（3 个顶点 $v_0, v_1, v_2$、3 条边 $e_0=[v_1,v_2], e_1=[v_0,v_2], e_2=[v_0,v_1]$），取相同定向 $\partial_2 U = \partial_2 L = e_0 - e_1 + e_2$。

链复形为 $0 \to \mathbb{Z}^2 \xrightarrow{\partial_2} \mathbb{Z}^3 \xrightarrow{\partial_1} \mathbb{Z}^3 \to 0$：
1. **$H_2$**：$\partial_2(aU + bL) = (a+b)(e_0 - e_1 + e_2) = 0 \iff b = -a$。故 $\ker \partial_2 = \mathbb{Z}\langle U - L \rangle \cong \mathbb{Z}$，即 $H_2(S^2) \cong \mathbb{Z}$ ($b_2=1$)。这正是包裹球壳的定向面链 $U - L$！
2. **$H_1$**：$\operatorname{im}\partial_2 = \mathbb{Z}\langle e_0 - e_1 + e_2 \rangle$。而对任意 $1$-链 $x e_0 + y e_1 + z e_2$，

$$\partial_1(x e_0 + y e_1 + z e_2) = x(v_2 - v_1) + y(v_2 - v_0) + z(v_1 - v_0) = (-y-z)v_0 + (z-x)v_1 + (x+y)v_2 = 0$$

解得 $z = x, y = -x$，故 $\ker\partial_1 = \mathbb{Z}\langle e_0 - e_1 + e_2 \rangle = \operatorname{im}\partial_2$！于是 $H_1(S^2) = 0$ ($b_1 = 0$)。
3. **$H_0$**：$\operatorname{im}\partial_1$ 含 $v_1-v_0, v_2-v_0$，把所有顶点等同为 $v_0$，所以 $H_0(S^2) \cong \mathbb{Z}$ ($b_0=1$)。

核对：$c_0 - c_1 + c_2 = 3 - 3 + 2 = 2$，$b_0 - b_1 + b_2 = 1 - 0 + 1 = 2$。

### 5.3 环面 $T^2$

把正方形 $aba^{-1}b^{-1}$ 沿对角线 $c$ 切成两个三角形 $U$（左下）和 $L$（右上），所有四个角粘成一个顶点 $v$。共有：$V=1$（$v$），$E=3$（$a, b, c$），$F=2$（$U, L$）。

设定向使 $U$ 的边界为 $a + b - c$（先横 $a$、再竖 $b$、再逆对角线 $-c$），$L$ 的边界为 $b + a - c$（先竖 $b$、再横 $a$、再逆对角线 $-c$）。链复形为：

$$0 \longrightarrow \mathbb{Z}\langle U, L \rangle \xrightarrow{\;\partial_2\;} \mathbb{Z}\langle a, b, c \rangle \xrightarrow{\;\partial_1\;} \mathbb{Z}\langle v \rangle \longrightarrow 0.$$

逐阶计算：
1. **$\partial_1$**：因所有边的起点和终点都是 $v$，$\partial_1(a)=\partial_1(b)=\partial_1(c)=v-v=0$，故 $\partial_1 = 0$。立刻得 $H_0(T^2) \cong \mathbb{Z}$ ($b_0 = 1$)，且 $\ker\partial_1 = \mathbb{Z}\langle a, b, c \rangle$。
2. **$\partial_2$**：$\partial_2(U) = a + b - c$，$\partial_2(L) = a + b - c$（注意阿贝尔群里 $a+b=b+a$！）。
3. **$H_2$**：$\partial_2(mU + nL) = (m+n)(a+b-c) = 0 \iff n = -m$。所以 $\ker\partial_2 = \mathbb{Z}\langle U - L \rangle \cong \mathbb{Z} \implies H_2(T^2) \cong \mathbb{Z}$ ($b_2 = 1$)。
4. **$H_1$**：$\operatorname{im}\partial_2 = \mathbb{Z}\langle a+b-c \rangle$，它在商群中只是消掉了 $c \equiv a + b$，而 $a, b$ 彼此独立！于是：

$$H_1(T^2) = \frac{\mathbb{Z}\langle a, b, c \rangle}{\mathbb{Z}\langle a+b-c \rangle} \cong \mathbb{Z}\langle [a], [b] \rangle \cong \mathbb{Z}^2 \implies b_1 = 2.$$

核对：$c_0 - c_1 + c_2 = 1 - 3 + 2 = 0$，$b_0 - b_1 + b_2 = 1 - 2 + 1 = 0$。

### 5.4 亏格 $g$ 曲面 $\Sigma_g$

推广环面的做法，将 $4g$-边形 $\prod_{i=1}^g a_i b_i a_i^{-1} b_i^{-1}$ 从公共顶点 $v$ 画出 $4g-3$ 条对角线，切成 $4g-2$ 个三角形 $T_1, \dots, T_{4g-2}$，所有顶点粘成唯一一点 $v$。

（或者更省力：用等价的**胞腔同调**，直接取 1 个 $0$-胞腔 $v$、$2g$ 个 $1$-胞腔 $a_1,b_1,\dots,a_g,b_g$、1 个 $2$-胞腔 $F$，其链复形是 $0 \to \mathbb{Z}\langle F \rangle \xrightarrow{\partial_2} \mathbb{Z}^{2g} \xrightarrow{\partial_1} \mathbb{Z}\langle v \rangle \to 0$。）

因为每个 $a_i, b_i$ 两端都在 $v$，所以 $\partial_1 = 0$。最精彩的是 $\partial_2(F)$：绕 $4g$-边形读边界时，每条边 $a_i$ 与 $a_i^{-1}$ 正反各出现一次，$b_i$ 与 $b_i^{-1}$ 也正反各出现一次，在**阿贝尔**链群里全部抵消：

$$\partial_2(F) = \sum_{i=1}^g \bigl(a_i + b_i - a_i - b_i\bigr) = 0!$$

两个边界映射**全都是零**！于是同调群一眼读出：
- $H_0(\Sigma_g, \mathbb{Z}) \cong \mathbb{Z} \implies b_0 = 1$；
- $H_1(\Sigma_g, \mathbb{Z}) \cong \mathbb{Z}^{2g} \implies b_1 = 2g$；
- $H_2(\Sigma_g, \mathbb{Z}) \cong \mathbb{Z} \implies b_2 = 1$；
- $H_k(\Sigma_g, \mathbb{Z}) = 0$（$k \ge 3$）。

核对 Euler 示性数：$b_0 - b_1 + b_2 = 1 - 2g + 1 = 2 - 2g = \chi(\Sigma_g)$！

| 空间 $X$ | $H_0(X,\mathbb{Z})$ | $H_1(X,\mathbb{Z})$ | $H_2(X,\mathbb{Z})$ | $(b_0, b_1, b_2)$ | $\chi = \sum (-1)^k b_k$ |
| --- | --- | --- | --- | --- | --- |
| $S^1$ | $\mathbb{Z}$ | $\mathbb{Z}$ | $0$ | $(1, 1, 0)$ | $0$ |
| $S^2$ | $\mathbb{Z}$ | $0$ | $\mathbb{Z}$ | $(1, 0, 1)$ | $2$ |
| $T^2$ | $\mathbb{Z}$ | $\mathbb{Z}^2$ | $\mathbb{Z}$ | $(1, 2, 1)$ | $0$ |
| $\Sigma_g$ | $\mathbb{Z}$ | $\mathbb{Z}^{2g}$ | $\mathbb{Z}$ | $(1, 2g, 1)$ | $2-2g$ |

---

## 6. 上同调、函子性、杯积与 Poincaré 对偶

既然同调群已经这么好用了，为什么数学家和博客文章更爱写**上同调群** $H^k(X)$（指标在上面）？

### 6.1 对偶化与余链复形

把链复形 $C_\bullet(X,\mathbb{Q})$ 每一项都取对偶向量空间（即定义在 $k$-链上的线性泛函）：

$$C^k(X,\mathbb{Q}) = \operatorname{Hom}_{\mathbb{Q}}\bigl(C_k(X,\mathbb{Q}),\, \mathbb{Q}\bigr),$$

其元素称为 **$k$-余链**（$k$-cochains）。定义**上边界算子** $\delta^k\colon C^k \to C^{k+1}$ 为 $\partial_{k+1}$ 的对偶（转置）：

$$(\delta^k \varphi)(c) = \varphi(\partial_{k+1} c), \qquad c \in C_{k+1}.$$

立刻验证 $\delta^{k+1} \circ \delta^k = 0$：对任意 $c \in C_{k+2}$，

$$(\delta^{k+1}\delta^k \varphi)(c) = (\delta^k \varphi)(\partial_{k+2} c) = \varphi(\partial_{k+1}\partial_{k+2} c) = \varphi(0) = 0.$$

注意箭头方向**反过来了**（度数每次 $+1$），得到**余链复形**，从而定义第 $k$ **上同调群**（cohomology group）：

$$\boxed{\;H^k(X, \mathbb{Q}) = \frac{\ker \delta^k}{\operatorname{im} \delta^{k-1}}\;}$$

在**域系数**（如 $\mathbb{Q}, \mathbb{R}, \mathbb{C}$）下，泛函取商的精确性（泛系数定理）直接给出自然同构：

$$H^k(X, \mathbb{Q}) \cong \operatorname{Hom}_{\mathbb{Q}}\bigl(H_k(X,\mathbb{Q}),\, \mathbb{Q}\bigr) = H_k(X,\mathbb{Q})^\vee,$$

因此上同调的维数**依然是同一个 Betti 数** $b_k(X) = \dim_{\mathbb{Q}} H^k(X,\mathbb{Q})$！（在 $\mathbb{Z}$ 系数下则可能会把 $H_{k-1}$ 的挠部分移位到 $H^k$。）

### 6.2 与微分形式 de Rham 上同调的会师

如果你读过[广义相对论书：微分形式与积分](../../general-relativity/docs/04-differential-forms-and-integration.md)，上面的公式一定会让你拍案叫绝！在光滑流形 $M$ 上，把 $k$-余链换成**光滑 $k$-微分形式** $\omega \in \Omega^k(M)$，把 $\delta$ 换成**外微分** $\mathrm{d}$（同样满足 $\mathrm{d}^2 = 0$），就得到 **de Rham 上同调**：

$$H^k_{\mathrm{dR}}(M) = \frac{\ker(\mathrm{d}\colon \Omega^k \to \Omega^{k+1})}{\operatorname{im}(\mathrm{d}\colon \Omega^{k-1} \to \Omega^k)} = \frac{\text{闭 } k\text{-形式}}{\text{恰当 } k\text{-形式}}.$$

两者之间的桥梁正是广义 **Stokes 定理**：把微分形式 $\omega$ 对单纯形 $c$ 积分 $\langle \omega, c \rangle = \int_c \omega$，Stokes 定理说

$$\int_c \mathrm{d}\omega = \int_{\partial c} \omega \quad \Longleftrightarrow \quad \langle \mathrm{d}\omega, c \rangle = \langle \omega, \partial c \rangle!$$

de Rham 定理保证：这种配对诱导典范同构 $H^k_{\mathrm{dR}}(M) \cong H^k(M, \mathbb{R})$！这正是为何上同调在几何与物理中无处不在。

### 6.3 反变函子性与杯积环结构

上同调比同调多出来的两大超能力是：

1. **反变函子性**：正如函数总是“往回拉”，任何连续映射 $f\colon X \to Y$ 诱导一个**反向**线性映射（拉回，pullback）：

$$f^*\colon H^k(Y) \to H^k(X), \qquad (g \circ f)^* = f^* \circ g^*.$$

它恰好是同调前推 $f_*\colon H_k(X) \to H_k(Y)$ 的对偶转置。

2. **杯积**（cup product）：把两个余链 $\varphi \in C^p(X)$、$\psi \in C^q(X)$ 乘成一个 $(p+q)$-余链 $\varphi \smile \psi \in C^{p+q}(X)$，在单纯形上的定义（Alexander–Whitney 公式）为“前 $p$ 维给 $\varphi$，后 $q$ 维给 $\psi$”：

$$(\varphi \smile \psi)[v_0, \dots, v_{p+q}] = \varphi[v_0, \dots, v_p]\,\psi[v_p, \dots, v_{p+q}].$$

它满足 Leibniz 法则 $\delta(\varphi \smile \psi) = (\delta\varphi)\smile \psi + (-1)^p \varphi \smile (\delta\psi)$，所以能良定义地下降到上同调，使总上同调 $H^*(X) = \bigoplus_{k \ge 0} H^k(X)$ 成为一个**分次交换环**：

$$\alpha \smile \beta = (-1)^{pq} \beta \smile \alpha \qquad (\alpha \in H^p(X),\; \beta \in H^q(X)).$$

   （这正是微分形式楔积 $\omega \wedge \eta$ 的拓扑版本！）例如环面 $T^2$ 上，$H^1(T^2,\mathbb{Q})$ 由 $x, y$（对应经线、纬线对偶）张成，满足 $x\smile x = 0, y\smile y = 0$，而 $x\smile y = -y\smile x$ 正是 $H^2(T^2,\mathbb{Q})$ 的生成元——整个环结构是外代数 $H^*(T^2,\mathbb{Q}) \cong \Lambda(x,y)$。正因杯积环能分出更多差异（例如 $\mathbb{C}P^2$ 与 $S^2 \vee S^4$ 有完全相同的 Betti 数 $(1,0,1,0,1)$，但 $\mathbb{C}P^2$ 的 $H^2$ 生成元平方非零，后者为零），上同调比同调蕴含更强的几何信息。

### 6.4 Poincaré 对偶

对于紧致、可定向、无边界的 $n$ 维流形 $X$，杯积配对 $H^k(X,\mathbb{Q}) \times H^{n-k}(X,\mathbb{Q}) \to H^n(X,\mathbb{Q}) \cong \mathbb{Q}$ 是非退化的，由此产生惊人的对称性——**Poincaré 对偶**（Poincaré duality）：

$$H^k(X, \mathbb{Q}) \cong H_{n-k}(X, \mathbb{Q}) \implies \boxed{\;b_k(X) = b_{n-k}(X)\;}$$

回头核对刚才算过的三个闭可定向流形：
- $S^1$（$n=1$）：$(b_0, b_1) = (1, 1)$，回文对称！
- $S^2$（$n=2$）：$(b_0, b_1, b_2) = (1, 0, 1)$，回文对称！
- $T^2$（$n=2$）：$(b_0, b_1, b_2) = (1, 2, 1)$，回文对称！
- $\Sigma_g$（$n=2$）：$(b_0, b_1, b_2) = (1, 2g, 1)$，回文对称！

（一个小推论：任何奇数维闭可定向流形的 Euler 示性数必定为 $0$，因为 $b_k$ 与 $b_{n-k}$ 符号恰好相反、两两抵消！）

### 6.5 为何说 $H^k(X)$ 是“形状 $X$ 的第 $k$ 维部分”？

在 John Baez 的 *Post-Millennium Problem 1*（以及下游[代数几何书：Weil 上同调与 $\ell$-进平展上同调](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)）中，作者常常把 $H^k(X)$ 通俗地称为“形状 $X$ 的第 $k$ 维部分”（the $k$-dimensional part of $X$）。理由有三层：

1. **维数分解**：每个空间 $X$ 都能通过分次向量空间 $H^*(X) = \bigoplus_{k=0}^n H^k(X)$ 分层探测；$H^0$ 捕捉“点/连通性”，$H^1$ 捕捉“回路/1 维周期”，$H^2$ 捕捉“封闭曲面/2 维周期”，以此类推。
2. **携带算子作用**：如果 $X$ 上有一个自映射 $f\colon X \to X$，拉回 $f^*$ 会分别作用在每一层 $H^k(X)$ 上——第 $k$ 维部分对应一串独立的特征值！下一章的 **Lefschetz 迹公式**会证明，把这些特征值按交错符号 $(-1)^k$ 加起来，就能数出 $f$ 的不动点！
3. **跨世界桥接**：在算术几何里，对于 $\mathbb{Q}$ 上的光滑射影代数簇 $X$，它的 $H^k$ 既可以取复拓扑上同调（决定 Betti 数 $b_k$），也可以取 $\ell$-进平展上同调（携带伽罗瓦群作用、决定 $L$-函数 $L(H^k(X),s)$ 与临界线 $\mathrm{Re}(s)=(k+1)/2$）——这就是把几何“切片”成独立 $k$-维部分去对接朗兰兹纲领的威力！

---

## 7. 小结

- 单纯链复形的边界算子 $\partial_k$ 满足核心恒等式 $\partial_{k-1} \circ \partial_k = 0$，从而定义同调群 $H_k(X) = \ker\partial_k / \operatorname{im}\partial_{k+1}$。
- 有理系数下的维数 $b_k = \dim_{\mathbb{Q}} H_k(X,\mathbb{Q})$ 称为 Betti 数，通过秩-零度定理直接得到 Euler–Poincaré 公式 $\chi(X) = \sum (-1)^k b_k$。
- 手算结果：$S^1$ 为 $(1,1)$，$S^2$ 为 $(1,0,1)$，$T^2$ 为 $(1,2,1)$，$\Sigma_g$ 为 $(1,2g,1)$，全部吻合 $\chi(\Sigma_g)=2-2g$。
- 对偶化链复形得到上同调群 $H^k(X)$；它在域系数下与 $H_k(X)$ 对偶、与微分形式的 de Rham 上同调通过 Stokes 定理会师，并额外拥有反变拉回 $f^*$ 与杯积环结构。
- 紧可定向无边 $n$-流形满足 Poincaré 对偶 $b_k = b_{n-k}$；总上同调 $H^*(X) = \bigoplus_k H^k(X)$ 把几何形状干净地拆成各维“部分”。

---

## 自检问题

**1.** 在定义 $2$-单纯形边界算子后，直接展开 $\partial_1\bigl(\partial_2 [v_0, v_1, v_2]\bigr)$ 并逐项验算它确实等于 $0$；这和“三角形边界是闭合回路、没有端点”有什么对应？

<details markdown="1"><summary>点击显示答案</summary>

按定义：

$$\partial_2 [v_0, v_1, v_2] = [v_1, v_2] - [v_0, v_2] + [v_0, v_1].$$

再对其施加 $\partial_1$（终点减起点）：

$$\begin{aligned}
\partial_1\bigl(\partial_2[v_0, v_1, v_2]\bigr)
&= \bigl([v_2]-[v_1]\bigr) - \bigl([v_2]-[v_0]\bigr) + \bigl([v_1]-[v_0]\bigr) \\
&= ([v_0]-[v_0]) + ([v_1]-[v_1]) + ([v_2]-[v_2]) = 0.
\end{aligned}$$

三角形的三条边首尾相接形成闭合折线：每个顶点既作为一条边的终点（$+1$），又作为另一条边的起点（$-1$），净边界恰好抵消为 $0$。

</details>

**2.** 用两个 $2$-单纯形（或胞腔复形 $V=1, E=2, F=1$）计算实射影平面 $\mathbb{R}P^2$（边界词 $aa$）的整数系数同调群 $H_k(\mathbb{R}P^2, \mathbb{Z})$ 和有理系数 Betti 数 $b_k(\mathbb{R}P^2)$，并核对 $\chi(\mathbb{R}P^2)=1$。

<details markdown="1"><summary>点击显示答案</summary>

取 $\mathbb{R}P^2$ 的标准胞腔复形：$1$ 个顶点 $v$，$1$ 条边 $a$（两端都在 $v$），$1$ 个面 $F$（边界词为 $aa$）。链复形为：

$$0 \longrightarrow \mathbb{Z}\langle F \rangle \xrightarrow{\;\partial_2\;} \mathbb{Z}\langle a \rangle \xrightarrow{\;\partial_1\;} \mathbb{Z}\langle v \rangle \longrightarrow 0.$$

由于 $a$ 的首尾都是 $v$，$\partial_1(a) = v - v = 0$。由于 $F$ 的边界绕 $a$ 同向走了两次，

$$\partial_2(F) = a + a = 2a.$$

于是逐阶计算：
- $H_2(\mathbb{R}P^2,\mathbb{Z}) = \ker\partial_2 = 0$（因为 $2m=0 \implies m=0$）；
- $H_1(\mathbb{R}P^2,\mathbb{Z}) = \mathbb{Z}\langle a \rangle / \mathbb{Z}\langle 2a \rangle \cong \mathbb{Z}_2$（出现了 $2$-挠元！）；
- $H_0(\mathbb{R}P^2,\mathbb{Z}) = \mathbb{Z}\langle v \rangle / 0 \cong \mathbb{Z}$。

改用有理系数 $\mathbb{Q}$ 时，$\partial_2(F)=2a$ 是同构（因为 $2$ 在 $\mathbb{Q}$ 中可逆！），所以 Betti 数为 $(b_0, b_1, b_2) = (1, 0, 0)$。核对 Euler 示性数：

$$\chi(\mathbb{R}P^2) = c_0 - c_1 + c_2 = 1 - 1 + 1 = 1 = 1 - 0 + 0 = b_0 - b_1 + b_2.$$

（注意 $\mathbb{R}P^2$ 不可定向，所以 $b_0 = 1 \neq 0 = b_2$，Poincaré 对偶在 $\mathbb{Q}$ 系数下不成立！）

</details>

**3.** 计算两个不相交空间并集 $X \sqcup Y$ 以及“8 字形”空间 $S^1 \vee S^1$ 的 Betti 数 $(b_0, b_1, b_2)$，并验证 Euler–Poincaré 公式。

<details markdown="1"><summary>点击显示答案</summary>

1. 对于不相交并 $X \sqcup Y$，链复形直接分裂为直和 $C_k(X\sqcup Y) = C_k(X)\oplus C_k(Y)$，所以 $H_k(X\sqcup Y) \cong H_k(X)\oplus H_k(Y)$。若 $X=S^1, Y=S^1$，则 $(b_0, b_1, b_2) = (2, 2, 0)$，$\chi = 2 - 2 = 0$。
2. 对于 $S^1 \vee S^1$，取 $1$ 个顶点 $v$ 和 $2$ 条环边 $a, b$，没有面。链复形为 $0 \to \mathbb{Q}\langle a,b \rangle \xrightarrow{0} \mathbb{Q}\langle v \rangle \to 0$。所以 $H_0 \cong \mathbb{Q}$、$H_1 \cong \mathbb{Q}^2$、$H_2 = 0$，即 $(b_0, b_1, b_2) = (1, 2, 0)$。核对 $\chi = c_0 - c_1 = 1 - 2 = -1 = b_0 - b_1$。

（顺带对比上一章：$\pi_1(S^1\vee S^1)$ 是非阿贝尔自由群 $F_2$，但阿贝尔化后正是 $H_1(S^1\vee S^1, \mathbb{Z}) \cong \mathbb{Z}^2$！）

</details>

**4.** 证明：任何奇数维闭可定向流形 $M$（$\dim M = 2m+1$）的 Euler 示性数必为 $\chi(M) = 0$。为什么 $n=3$ 维球面 $S^3$ 和 $\mathbb{R}P^3$ 都是例子？

<details markdown="1"><summary>点击显示答案</summary>

由 Poincaré 对偶，对任意 $0 \le k \le 2m+1$ 都有 $b_k(M) = b_{2m+1-k}(M)$。因为 $2m+1$ 是奇数，$k$ 与 $2m+1-k$ 的奇偶性一定相反，于是 $(-1)^k = -(-1)^{2m+1-k}$。在 Euler–Poincaré 求和中把第 $k$ 项与第 $2m+1-k$ 项两两配对：

$$\chi(M) = \sum_{k=0}^{2m+1} (-1)^k b_k = \sum_{k=0}^{m} (-1)^k \bigl(b_k - b_{2m+1-k}\bigr) = 0.$$

例如 $S^3$ 的 Betti 数为 $(1, 0, 0, 1)$，$\chi = 1 - 0 + 0 - 1 = 0$；而 $\mathbb{R}P^3$ 是 $\mathrm{SO}(3)$，也可定向（因为球面 $S^3$ 上对径映射 $x\mapsto -x$ 在 $\mathbb{R}^4$ 中行列式为 $(-1)^4 = +1$，保持定向！），它的有理 Betti 数同样是 $(1, 0, 0, 1)$，$\chi = 0$。

</details>

**5.** 已知复射影平面 $\mathbb{C}P^2$ 的上同调为 $H^0 = H^2 = H^4 = \mathbb{Q}$（其余为 $0$），且杯积满足若 $h \in H^2(\mathbb{C}P^2,\mathbb{Q})$ 是生成元则 $h \smile h$ 是 $H^4$ 的生成元。问：是否存在连续映射让 $\mathbb{C}P^2$ 同伦等价于 $S^2 \vee S^4$（一个球面和一个四维球面在一点粘合）？用上同调环结构严格论证。

<details markdown="1"><summary>点击显示答案</summary>

不可能！尽管 $S^2 \vee S^4$ 的 Betti 数也是 $(b_0, b_1, b_2, b_3, b_4) = (1, 0, 1, 0, 1)$，与 $\mathbb{C}P^2$ 完全相同，但它们的**上同调杯积环**不同构：

设 $f\colon \mathbb{C}P^2 \to S^2 \vee S^4$ 是同伦等价，则拉回 $f^*\colon H^*(S^2 \vee S^4, \mathbb{Q}) \to H^*(\mathbb{C}P^2, \mathbb{Q})$ 不仅是各阶向量空间同构，还是保持杯积的**分次环同构**。

在 $S^2 \vee S^4$ 中，设 $p_2\colon S^2\vee S^4 \to S^2$ 是把 $S^4$ 捏扁为一点的坍缩映射。$H^2(S^2\vee S^4, \mathbb{Q})$ 的生成元 $u = p_2^*(\alpha)$（其中 $\alpha$ 是 $H^2(S^2,\mathbb{Q})$ 的生成元）。由拉回保持杯积：

$$u \smile u = p_2^*(\alpha) \smile p_2^*(\alpha) = p_2^*(\alpha \smile \alpha) = p_2^*(0) = 0,$$

因为 $H^4(S^2,\mathbb{Q}) = 0$！但 $f^*(u)$ 是 $H^2(\mathbb{C}P^2, \mathbb{Q})$ 的非零生成元 $c h$（$c \neq 0$），应满足 $f^*(u) \smile f^*(u) = c^2 (h\smile h) \neq 0$，与 $f^*(u \smile u) = 0$ 矛盾！

这个例子完美展示了为何上同调的**环结构**比单纯的 Betti 数列表更加强大。

</details>

---

## 参考

- Hatcher, *Algebraic Topology*, Ch. 2（§2.1：单纯与 $\Delta$-复形同调、Euler 示性数）；Ch. 3（§3.1–3.3：上同调、杯积、Poincaré 对偶）。
- Munkres, *Elements of Algebraic Topology*, Ch. 1–3, Ch. 5, Ch. 8。
- Bott & Tu, *Differential Forms in Algebraic Topology*, Ch. I（de Rham 上同调与 Poincaré 对偶的微分几何视角）。
- Fulton, *Algebraic Topology: A First Course*, Ch. 15–18。
