# 代数曲线、椭圆曲线与阿贝尔簇

> 路线图位置：代数几何 第 2 章  
> 前置知识：[仿射簇与射影簇](./01-affine-and-projective-varieties.md)、[曲面、亏格与基本群](../../topology/docs/02-surfaces-genus-fundamental-group.md)、[同调与上同调入门](../../topology/docs/03-homology-and-cohomology.md)  
> 学习目标：掌握光滑射影平面曲线的次数-亏格公式 $g = (d-1)(d-2)/2$；掌握椭圆曲线 Weierstrass 方程、判别式光滑判据、弦切法群律并能亲手验算有理点倍点运算；理解 $E(\mathbb{C}) \cong \mathbb{C}/\Lambda$ 与 Betti 数 $(1,2,1)$；理解阿贝尔簇与高维复环面 $\mathbb{C}^g/\Lambda$；看懂 Jacobian 簇 $\operatorname{Jac}(C)$ 如何把任意亏格 $g$ 的曲线装进阿贝尔簇并保持 $H^1(C) \cong H^1(\operatorname{Jac}(C))$，直通“every abelian variety and curve of any genus over $\mathbb{Q}$ is modular”。

---

## 1. 一句话总结

**亏格 $g$ 把光滑射影代数曲线分成三种世界：$g=0$ 是球面 $\mathbb{P}^1$，$g=1$ 是带群律的椭圆曲线 $E(\mathbb{C})\cong\mathbb{C}/\Lambda$，$g\ge 2$ 自身不再是群，但总能通过 Jacobian 簇 $\operatorname{Jac}(C)$ 嵌入一个 $g$ 维阿贝尔簇并完整保留一维上同调 $H^1(C)\cong H^1(\operatorname{Jac}(C))$。**

---

## 2. 光滑射影代数曲线与次数-亏格公式

代数维数为 $1$ 的不可约光滑射影簇称为**光滑射影代数曲线**（smooth projective curve）。在 $\mathbb{C}$ 上，它是实维数为 $2$ 的连通紧复流形——即[拓扑学第 2 章](../../topology/docs/02-surfaces-genus-fundamental-group.md)中的闭可定向曲面 $\Sigma_g$！它的拓扑亏格 $g \in \mathbb{Z}_{\ge 0}$ 是最核心的不变量。

如果曲线 $C \subseteq \mathbb{P}^2_{\mathbb{C}}$ 是一条由**次数为 $d$ 的齐次多项式** $F(X,Y,Z)=0$ 定义的光滑射影平面曲线，它的亏格由著名的**次数-亏格公式**（degree–genus formula）完全决定：

$$\boxed{\;g = \frac{(d-1)(d-2)}{2}\;}$$

### 2.1 用 Riemann–Hurwitz 公式推导出次数-亏格公式

选一个不在 $C$ 上的点 $P \in \mathbb{P}^2_{\mathbb{C}}$（经坐标变换设为 $P = [0:1:0]$），从 $P$ 发出直线投影到无穷远直线以外的 $\mathbb{P}^1_{\mathbb{C}}$：

$$\pi\colon C \longrightarrow \mathbb{P}^1_{\mathbb{C}}, \qquad [X:Y:Z] \longmapsto [X:Z].$$

对一般的 $[X:Z] \in \mathbb{P}^1_{\mathbb{C}}$，方程 $F(X,Y,Z)=0$ 是关于 $Y$ 的 $d$ 次多项式，有 $d$ 个互异根，所以 $\pi$ 是一个 **$d$-叶分歧覆盖**。什么时候两片叶子重合（即发生**分歧** ramification）？正好在 $\partial_Y F(X,Y,Z) = 0$ 与 $F(X,Y,Z) = 0$ 的公共交点处！

曲线 $\partial_Y F = 0$ 的次数是 $d - 1$。对于一般位置的选择，所有交点都是简单相切（分歧指数 $e_x = 2$）；由 Bézout 定理，次数为 $d$ 和 $d-1$ 的两条曲线恰好相交于

$$R = \sum_{x \in C} (e_x - 1) = d(d - 1)$$

个分歧点！

回顾拓扑的 Euler 示性数：若没有分歧点，$d$-叶覆盖会使 $\chi(C) = d\cdot \chi(\mathbb{P}^1) = 2d$；每遇到一个简单分歧点，两叶粘成一个点，顶点总数就少 $1$（即 **Riemann–Hurwitz 公式**）：

$$\chi(C) = d\,\chi(\mathbb{P}^1) - R.$$

代入 $\chi(C) = 2 - 2g$、$\chi(\mathbb{P}^1) = 2$、$R = d(d-1)$：

$$2 - 2g = 2d - d(d - 1) = 3d - d^2 \implies 2g = d^2 - 3d + 2 = (d-1)(d-2).$$

除以 $2$，立得 $g = \dfrac{(d-1)(d-2)}{2}$！$\square$

### 2.2 前四个次数的对照表

| 次数 $d$ | 典型方程（仿射） | 亏格 $g$ | 复拓扑形状 | $(b_0, b_1, b_2)$ | 身份 |
| --- | --- | --- | --- | --- | --- |
| $1$ | $ax+by+c=0$ | $0$ | $S^2$ | $(1, 0, 1)$ | 射影直线 $\mathbb{P}^1$ |
| $2$ | $x^2+y^2=1$ | $0$ | $S^2$ | $(1, 0, 1)$ | 光滑圆锥曲线（同构于 $\mathbb{P}^1_{\overline{k}}$） |
| $3$ | $y^2=x^3+ax+b$ | $1$ | $T^2$ | $(1, 2, 1)$ | **椭圆曲线**（指定基点 $O$） |
| $4$ | $x^4+y^4=1$ | $3$ | $\Sigma_3$ | $(1, 6, 1)$ | 平面四次曲线（如 Klein 四次曲线） |

> **注记**：仔细看第三列：$0, 0, 1, 3, 6, 10, \dots$——**跳过了 $2$！** 所以没有任何光滑的**平面**射影曲线亏格为 $2$；亏格 $2$ 的曲线（如超椭圆曲线 $y^2 = x^5 + ax + b$）的仿射模型在无穷远点处是奇异的，必须光滑化/嵌入更高维射影空间 $\mathbb{P}^n$ 才得到光滑射影曲线。

---

## 3. 椭圆曲线：Weierstrass 方程与光滑判别式

### 3.1 定义与短 Weierstrass 标准型

域 $k$ 上的**椭圆曲线**（elliptic curve）定义为：一条定义在 $k$ 上的**亏格 $1$ 的光滑射影曲线 $E$**，连同一个指定的 $k$-有理点 $O \in E(k)$。

> **注意** · **椭圆曲线不是椭圆！** 椭圆是 $d=2$ 次曲线（亏格 $0$）。之所以叫“椭圆曲线”，是因为 18–19 世纪人们计算**椭圆弧长**时遇上了椭圆积分 $\int \frac{\mathrm{d}x}{\sqrt{x^3+ax+b}}$，其被积函数正是定义在曲线 $y^2 = x^3 + ax + b$ 上的全纯微分形式！

借助 Riemann–Roch 定理可以证明：当特征 $\operatorname{char}(k) \neq 2, 3$ 时，每一条椭圆曲线都可以嵌入 $\mathbb{P}^2_k$ 写成**短 Weierstrass 方程**的齐次化形式：

$$Y^2 Z = X^3 + a X Z^2 + b Z^3 \qquad (a, b \in k),$$

在仿射开片 $U_Z$（$Z = 1$）上即大家最熟悉的：

$$E\colon y^2 = x^3 + ax + b.$$

### 3.2 判别式光滑判据的完整推导

在[第 1 章](./01-affine-and-projective-varieties.md)我们算过：置 $f(x) = x^3 + ax + b$，$F(x,y) = y^2 - f(x)$。仿射开片上存在奇点，当且仅当联立方程组有 $\overline{k}$ 解：

$$2y = 0, \qquad f'(x) = 3x^2 + a = 0, \qquad y^2 - f(x) = 0.$$

第一式给出 $y = 0$，于是条件等价于 **$f(x) = 0$ 与 $f'(x) = 0$ 有公共根**（即三次多项式 $f(x)$ 有重根）！

我们来消去 $x$：
- 由 $3x^2 + a = 0$ 得 $x^2 = -a/3$。
- 将 $f(x) = x(x^2 + a) + b = 0$ 代入 $x^2 = -a/3$：

$$x\left(\frac{2a}{3}\right) + b = 0 \implies \frac{2a}{3}x = -b.$$

- 两边平方并再次代入 $x^2 = -a/3$：

$$\frac{4a^2}{9}\left(-\frac{a}{3}\right) = b^2 \implies -\frac{4a^3}{27} = b^2 \implies 4a^3 + 27b^2 = 0!$$

（当 $a=0$ 时，条件也直接化为 $b=0$，恰好包含在 $4a^3+27b^2=0$ 内。）

配合兼容特征 $2,3$ 的完整一般式系数，定义椭圆曲线的**判别式**（discriminant）为：

$$\boxed{\;\Delta = -16(4a^3 + 27b^2) \neq 0\;}$$

### 3.3 唯一的无穷远点 $O = [0 : 1 : 0]$

把齐次方程 $Y^2 Z = X^3 + a X Z^2 + b Z^3$ 与无穷远直线 $Z = 0$ 联立：

$$0 = X^3 \implies X = 0.$$

所以无穷远直线上只有**唯一一个点** $O = [0 : 1 : 0]$（且由于 $Z=0$ 交出三重根 $X^3=0$，无穷远直线恰好是 $E$ 在 $O$ 处的切线，说明 $O$ 是一个**拐点**！）。

检验 $O$ 处的光滑性：切换到仿射开片 $U_Y$（置 $Y=1$，坐标 $x=X/Y, z=Z/Y$），方程为：

$$g(x, z) = z - x^3 - a x z^2 - b z^3 = 0.$$

在 $O = (x,z) = (0,0)$ 处，$\frac{\partial g}{\partial z}(0,0) = 1 \neq 0$！因此只要 $\Delta \neq 0$，**整个射影曲线 $E$ 处处光滑！**

---

## 4. 弦切法群律与有理点算例

代数曲线最神奇的特例就在 $g = 1$：**椭圆曲线上所有点构成一个阿贝尔群！** 而且如果 $E$ 定义在 $\mathbb{Q}$ 上，它的有理点集 $E(\mathbb{Q})$ 还是一个**子群**！

### 4.1 几何规则：三点共线之和为 $O$

由 Bézout 定理，任意一条直线 $L \subset \mathbb{P}^2$ 与三次曲线 $E$ 按重数**恰好交于 3 个点** $P, Q, R$。我们定义加法规则，强制满足

$$P + Q + R = O.$$

具体画法称为**弦切法**（chord-and-tangent law）：
1. **求逆元 $-P$**：连结 $P$ 与 $O=[0:1:0]$ 的竖直线 $x = x_P$ 与 $E$ 的第三个交点正是关于 $x$ 轴的反射点 $(x_P, -y_P)$！所以 **$-(x, y) = (x, -y)$**，且 $-O = O$。
2. **点加 $P + Q$**：过 $P, Q$ 画割线（若 $P = Q$，则画 $E$ 在 $P$ 处的**切线**），找到它与 $E$ 的第三个交点 $R$，再把 $R$ 关于 $x$ 轴翻转，得到 $P + Q = -R$。
3. **验证群公理**：
   - **单位元 $O$**：过 $P$ 和 $O$ 的直线第三交点为 $-P$，再翻转回 $P$，故 $P + O = P$；
   - **逆元**：过 $P=(x,y)$ 和 $-P=(x,-y)$ 的竖直线第三交点为 $O$，再翻转仍是 $O$，故 $P + (-P) = O$；
   - **交换律**：过 $P, Q$ 的直线就是过 $Q, P$ 的直线，故 $P + Q = Q + P$；
   - **结合律** $(P+Q)+R = P+(Q+R)$：初等代数验证较繁琐，但下一节用 $E(\mathbb{C}) \cong \mathbb{C}/\Lambda$ 看，它就是复平面加法的结合律——瞬间显然！（在一般域上则由与 $\operatorname{Pic}^0(E)$ 的双射严格证明。）

### 4.2 显式代数公式推导

设 $P_1 = (x_1, y_1)$、$P_2 = (x_2, y_2)$ 为仿射点，且 $P_1 \neq -P_2$（否则 $P_1 + P_2 = O$）。过 $P_1, P_2$ 的直线设为 $y = \lambda x + \nu$，斜率 $\lambda$ 分两种情形：
- **不同点相加**（$x_1 \neq x_2$）：$\lambda = \dfrac{y_2 - y_1}{x_2 - x_1}$；
- **倍点运算**（$P_1 = P_2$ 且 $y_1 \neq 0$）：隐函数求导 $2y\,\mathrm{d}y = (3x^2+a)\,\mathrm{d}x$ 得 $\lambda = \dfrac{3x_1^2 + a}{2y_1}$。

截距 $\nu = y_1 - \lambda x_1$。把 $y = \lambda x + \nu$ 代入 $y^2 = x^3 + ax + b$ 整理得首一三次方程：

$$x^3 - \lambda^2 x^2 + (a - 2\lambda\nu)x + (b - \nu^2) = 0.$$

既然它已有两个根 $x_1, x_2$，第三个根 $x_3$ 由 **Vieta 定理**（三根之和 $= \lambda^2$）直接给出！再把第三交点 $(\lambda x_3 + \nu)$ 取反号得 $y_3$：

$$\boxed{\;x_3 = \lambda^2 - x_1 - x_2, \qquad y_3 = \lambda(x_1 - x_3) - y_1\;}$$

看这个公式的系数字段：只要 $a, b, x_1, y_1, x_2, y_2 \in \mathbb{Q}$，算出来的 $(x_3, y_3)$ **全是有理数**！这证明了 $E(\mathbb{Q})$ 确实是一个阿贝尔群！（Mordell–Weil 定理更证明了它是**有限生成**阿贝尔群：$E(\mathbb{Q}) \cong \mathbb{Z}^r \oplus E(\mathbb{Q})_{\mathrm{tors}}$，秩 $r$ 正是 BSD 猜想的主角！）

### 4.3 亲手验算一个具体有理点倍点算例

取著名的 Mordell 曲线：

$$E\colon y^2 = x^3 - 2 \qquad (a = 0,\; b = -2).$$

先验光滑性：$\Delta = -16(4\cdot 0^3 + 27\cdot(-2)^2) = -16 \cdot 108 = -1728 \neq 0$，光滑！

取最明显的整数点 $P = (3, 5)$（验算：$5^2 = 25 = 27 - 2$）。我们来算 **$2P = P + P$**：
1. 切线斜率：

$$\lambda = \frac{3x_1^2 + a}{2y_1} = \frac{3 \cdot 3^2 + 0}{2 \cdot 5} = \frac{27}{10}.$$

2. 横坐标：

$$x(2P) = \lambda^2 - 2x_1 = \frac{729}{100} - 6 = \frac{129}{100}.$$

3. 纵坐标：

$$y(2P) = \frac{27}{10}\left(3 - \frac{129}{100}\right) - 5 = \frac{27 \cdot 171}{1000} - 5 = \frac{4617 - 5000}{1000} = -\frac{383}{1000}.$$

**把结果 $2P = \left(\dfrac{129}{100},\, -\dfrac{383}{1000}\right)$ 代回原方程验算**：
- 左边：$\left(-\dfrac{383}{1000}\right)^2 = \dfrac{146\,689}{1\,000\,000}$；
- 右边：$\left(\dfrac{129}{100}\right)^3 - 2 = \dfrac{2\,146\,689 - 2\,000\,000}{1\,000\,000} = \dfrac{146\,689}{1\,000\,000}$！

分子分母分毫不差！（而且分母越算越大——这正是 $P=(3,5)$ 在 $E(\mathbb{Q})$ 中生成**无限阶**循环子群 $\mathbb{Z}$ 的典型征兆！）

---

## 5. 复椭圆曲线与复环面 $E(\mathbb{C}) \cong \mathbb{C}/\Lambda$

回头连接[拓扑学第 2 章](../../topology/docs/02-surfaces-genus-fundamental-group.md)中的复环面 $\mathbb{C}/\Lambda$（其中格子 $\Lambda = \mathbb{Z}\omega_1 \oplus \mathbb{Z}\omega_2$）。在 $\mathbb{C}$ 上定义双周期亚纯函数——**Weierstrass $\wp$-函数**：

$$\wp(z) = \frac{1}{z^2} + \sum_{\omega \in \Lambda \setminus \{0\}} \left(\frac{1}{(z-\omega)^2} - \frac{1}{\omega^2}\right).$$

$\wp(z)$ 在 $\Lambda$ 的每个点处有二阶极点，在别处全纯；它的导数 $\wp'(z) = -2\sum_{\omega\in\Lambda}(z-\omega)^{-3}$ 有三阶极点。展开洛朗级数比较极点，发现 $(\wp'(z))^2$ 与 $4\wp(z)^3 - g_2\wp(z) - g_3$ 的极点主部完全抵消（常数项也抵消），于是差值是一个全纯双周期函数，由 Liouville 定理恒等于 $0$！即：

$$\bigl(\wp'(z)\bigr)^2 = 4\wp(z)^3 - g_2 \wp(z) - g_3,$$

其中 Eisenstein 级数 $g_2 = 60\sum_{\omega\neq 0}\omega^{-4}$、$g_3 = 140\sum_{\omega\neq 0}\omega^{-6}$，且判别式 $g_2^3 - 27 g_3^2 \neq 0$。

换元 $x = \wp(z),\; y = \wp'(z)/2$ 就得到一条光滑椭圆曲线 $E_\Lambda\colon y^2 = x^3 - \frac{g_2}{4}x - \frac{g_3}{4}$！反过来，**单值化定理**保证 $\mathbb{C}$ 上任意一条椭圆曲线 $E\colon y^2 = x^3+ax+b$ 都来自某个唯一（差伸缩）的格子 $\Lambda$，且映射

$$\Phi\colon \mathbb{C}/\Lambda \xrightarrow{\;\sim\;} E(\mathbb{C}), \qquad z \longmapsto \begin{cases} \bigl[\wp(z) : \tfrac{1}{2}\wp'(z) : 1\bigr], & z \notin \Lambda, \\ [0 : 1 : 0] = O, & z \in \Lambda \end{cases}$$

不仅是一个**双全纯同构**（紧黎曼面同构），而且还是一个**群同构**！（证明核心：直线 $y = \lambda x + \nu$ 对应椭圆函数 $\frac{1}{2}\wp'(z) - \lambda\wp(z) - \nu$，它在基本平行四边形内只有 $z=0$ 一个三重极点；由留数定理 $\sum z_i \equiv \sum p_j = 0 \pmod{\Lambda}$，故三交点 $z_1 + z_2 + z_3 \equiv 0 \pmod{\Lambda}$——**完美翻译了弦切法！**）

> **提示**：立刻读出复椭圆曲线的拓扑不变量：作为光滑曲面，$E(\mathbb{C}) \cong T^2 = S^1 \times S^1$，因此它的 Betti 数是
>
> $$\boxed{\;b_0(E) = 1, \qquad b_1(E) = 2, \qquad b_2(E) = 1\;}$$
>
> （这正是上一章预览 Weil 猜想时 $H^0, H^1, H^2$ 的维数来源！）同时注意：复拓扑对所有椭圆曲线都一样（都是甜甜圈），区分不同复同构类的代数不变量是 **$j$-不变量** $j(E) = 1728\,\dfrac{4a^3}{4a^3+27b^2} = 1728\,\dfrac{g_2^3}{g_2^3-27g_3^2}$！

---

## 6. 阿贝尔簇：高维的椭圆曲线

椭圆曲线是 $1$ 维的“既是光滑射影簇、又是群”的对象。把维度从 $1$ 推广到任意 $g \ge 1$，就得到了**阿贝尔簇**（abelian variety）！

### 6.1 定义与自动交换性

域 $k$ 上的 **$g$ 维阿贝尔簇**定义为：$k$ 上一个 $g$ 维连通（几何不可约）的**光滑射影代数簇** $A$，同时配备一个群结构，使得乘法 $m\colon A \times A \to A$ 和求逆 $\mathrm{inv}\colon A \to A$ 都是代数簇态射（即局部由多项式/有理函数给出）。

最让人惊奇的性质是：**阿贝尔簇的群律一定是交换的（abelian）**，根本不需要额外假设！直觉来自**刚性引理**（Rigidity Lemma）：由于 $A$ 是射影簇（在 $\mathbb{C}$ 上紧致），任何以 $A$ 为定义域的全纯/正则映射如果把某一族纤维缩为一点，就必须对整族参数都是常值。把这招用在共轭映射 $c(x, y) = xyx^{-1}$ 上（当 $x=e$ 时 $c(e,y)=y$，当 $y=e$ 时 $c(x,e)=e$），推出 $c(x,y)$ 根本不依赖于 $x$，即 $xyx^{-1} = y \implies xy = yx$！

### 6.2 复数上的阿贝尔簇：带极化的复环面

在 $k = \mathbb{C}$ 上，一个 $g$ 维紧致连通复李群必形如 **$g$ 维复环面**（complex torus）：

$$A(\mathbb{C}) \cong \mathbb{C}^g / \Lambda,$$

其中 $\Lambda \cong \mathbb{Z}^{2g}$ 是 $\mathbb{C}^g \cong \mathbb{R}^{2g}$ 中的满秩格子（拓扑上就是一个 $2g$ 维实环面 $T^{2g} = (S^1)^{2g}$！）。

- 当 **$g = 1$** 时，**每个**复环面 $\mathbb{C}/\Lambda$ 都能通过 $\wp$-函数嵌入 $\mathbb{P}^2(\mathbb{C})$，所以 1 维阿贝尔簇与椭圆曲线完全等价。
- 当 **$g \ge 2$** 时，出现了一个微妙差异：**并不是每个 $g$ 维复环面都能代数嵌入某个射影空间 $\mathbb{P}^N(\mathbb{C})$！** 一个复环面 $\mathbb{C}^g/\Lambda$ 是阿贝尔簇，当且仅当它满足 **Riemann 双线性关系**（也称拥有一个**极化** polarization：即在 $\mathbb{C}^g$ 上存在正定 Hermitian 形式 $H$，使其虚部 $E = \operatorname{Im} H$ 在格子 $\Lambda \times \Lambda$ 上取整数值）。

### 6.3 阿贝尔簇的 Betti 数与上同调

既然复数上 $A(\mathbb{C}) \cong (S^1)^{2g}$，由 Künneth 公式（或外代数结构），它的上同调环就是由 $H^1$ 生成的外代数：

$$H^*(A, \mathbb{Q}) \cong \bigwedge\nolimits^{\!*} H^1(A, \mathbb{Q}), \qquad \boxed{\;b_k(A) = \binom{2g}{k}\;}$$

特别地，$H^1(A, \mathbb{Q})$ 的维数是 $b_1(A) = 2g$！而且整套上同调的算术信息其实几乎全都浓缩在 $H^1(A)$ 这一层里——因为高阶 $H^k(A)$ 全是它的外幂 $\bigwedge^k H^1(A)$！

---

## 7. Jacobian 簇 $\operatorname{Jac}(C)$ 与模性全景

现在面对一个最尖锐的问题：**亏格 $g \ge 2$ 的光滑射影曲线 $C$（比如双环面 $\Sigma_2$）本身根本没有群结构，那为什么在朗兰兹纲领里它总是和阿贝尔簇绑在一起出现？**

答案是 19 世纪 Jacobi 与 Abel 发明的神器——**Jacobian 簇** $\operatorname{Jac}(C)$！

### 7.1 解析构造：周期积分造出 $g$ 维复环面

在复数域 $\mathbb{C}$ 上，一条亏格 $g$ 的紧黎曼面 $C = \Sigma_g$ 上恰好有 **$g$ 个线性无关的全纯 1-形式** $\omega_1, \dots, \omega_g \in H^0(C, \Omega^1)$（例如在 $g=1$ 的 $E = \mathbb{C}/\Lambda$ 上，唯一的那个就是 $\omega_1 = \mathrm{d}z = \frac{\mathrm{d}x}{2y}$！）。

沿着 $C$ 的 $2g$ 个独立一维闭合回路（即同调群 $H_1(C, \mathbb{Z}) \cong \mathbb{Z}^{2g}$ 的基 $\gamma_1, \dots, \gamma_{2g}$）做积分，每个回路 $\gamma \in H_1(C, \mathbb{Z})$ 都对应 $\mathbb{C}^g$ 中的一个**周期向量**：

$$\Pi(\gamma) = \left(\int_\gamma \omega_1,\; \int_\gamma \omega_2,\; \dots,\; \int_\gamma \omega_g\right) \in \mathbb{C}^g.$$

可以证明这 $2g$ 个周期向量在 $\mathbb{R}$ 上线性无关，张成一个满秩格子 $\Lambda \subset \mathbb{C}^g$，而且天然满足 Riemann 极化关系！因此商空间

$$\boxed{\;\operatorname{Jac}(C) = \mathbb{C}^g \big/ \Lambda\;}$$

是一个 **$g$ 维阿贝尔簇**，称为曲线 $C$ 的 **Jacobian 簇**！

（代数构造：在任意域 $k$ 上无需积分，把 $\operatorname{Jac}(C)$ 构造为**零次除子群模去主除子群** $\operatorname{Pic}^0(C) = \operatorname{Div}^0(C) / \operatorname{Prin}(C)$——即形式整数线性组合 $\sum n_i P_i$（满足 $\sum n_i = 0$）模去亚纯函数的零点减极点除子！如果 $C$ 定义在 $\mathbb{Q}$ 上，$\operatorname{Jac}(C)$ 也是一个**定义在 $\mathbb{Q}$ 上的 $g$ 维阿贝尔簇**！）

### 7.2 Abel–Jacobi 映射与 $H^1$ 同构

在曲线 $C$ 上固定一个基点 $P_0 \in C$，把任意一点 $P \in C$ 映为从 $P_0$ 积到 $P$ 的向量：

$$\mathrm{AJ}\colon C \hookrightarrow \operatorname{Jac}(C), \qquad P \longmapsto \left(\int_{P_0}^P \omega_1,\; \dots,\; \int_{P_0}^P \omega_g\right) \pmod{\Lambda}.$$

（由于换一条从 $P_0$ 到 $P$ 的路径恰好差一个闭回路 $\gamma$，积分差正好落在格子 $\Lambda$ 里，所以 $\mathrm{AJ}$ 良定义！代数版本则是 $P \mapsto [P - P_0] \in \operatorname{Pic}^0(C)$。）

对于 $g \ge 1$，$\mathrm{AJ}$ 是一个光滑闭嵌入（当 $g=1$ 时，它正是同构 $E \xrightarrow{\;\sim\;} \operatorname{Jac}(E)$！），而且它的诱导同调映射 $H_1(C, \mathbb{Z}) \to H_1(\operatorname{Jac}(C), \mathbb{Z}) \cong \Lambda$ **恰好是恒等/同构**！取对偶就得到那条决定命运的典范同构：

$$\boxed{\;\mathrm{AJ}^*\colon H^1\bigl(\operatorname{Jac}(C),\, \mathbb{Q}\bigr) \xrightarrow{\;\sim\;} H^1(C,\, \mathbb{Q})\;}$$

（且在 $\ell$-进平展上同调上同样成立：$H^1_{\text{ét}}(\operatorname{Jac}(C)_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell) \cong H^1_{\text{ét}}(C_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)$，是 $2g$ 维的绝对伽罗瓦表示！）

### 7.3 直通博客中的大命题

现在再读 John Baez *Post-Millennium Problem 1* 里那句震撼人心的话：

> “every abelian variety and curve of any genus over $\mathbb{Q}$ is modular”

一切豁然开朗！
- **椭圆曲线 $E/\mathbb{Q}$**（$g=1$）：$H^1(E)$ 是 $2$ 维的，Wiles（及 BCDT）已证明它是模的——对应权重 $2$ 的模形式（详参[数论书：模形式与模性定理](../../number-theory/docs/07-modular-forms-and-modularity.md)）。
- **任意亏格 $g$ 的光滑射影曲线 $C/\mathbb{Q}$**：它的 $H^1(C)$ 是 $2g$ 维的，**完全等于它的 Jacobian 簇 $\operatorname{Jac}(C)$（一个 $g$ 维阿贝尔簇）的 $H^1$**，因此 $L(H^1(C), s) = L(H^1(\operatorname{Jac}(C)), s)$！所以“所有曲线都是模的”其实被“所有阿贝尔簇都是模的”完整包办了！
- **任意 $g$ 维阿贝尔簇 $A/\mathbb{Q}$**：它的 $H^1(A)$ 是 $2g$ 维的（对应 $\mathrm{GL}_{2g}$ 上的自守表示），这正是未来“后千禧年问题 1”宏伟朗兰兹互反律要攻克的前沿堡垒！

---

## 8. 小结

- 光滑射影平面 $d$ 次曲线的亏格由次数-亏格公式 $g = (d-1)(d-2)/2$ 决定（可通过向 $\mathbb{P}^1$ 投影和 Riemann–Hurwitz 公式直接推出）：$d=1,2$ 为 $g=0$，$d=3$ 为 $g=1$，$d=4$ 为 $g=3$。
- 椭圆曲线由短 Weierstrass 方程 $y^2 = x^3 + ax + b$（配唯一无穷远点 $O=[0:1:0]$）给出；判别式 $\Delta = -16(4a^3+27b^2)\neq 0$ 等价于射影全光滑；弦切法赋予 $E$（及有理点 $E(\mathbb{Q})$）阿贝尔群结构。
- 在复数上，Weierstrass $\wp$-函数给出全纯群同构 $E(\mathbb{C}) \cong \mathbb{C}/\Lambda$，其拓扑是环面 $T^2$，Betti 数为 $(1,2,1)$。
- 阿贝尔簇是兼有群结构的光滑射影簇；它自动交换，复数上是带极化条件的 $g$ 维复环面 $\mathbb{C}^g/\Lambda$，Betti 数为 $b_k = \binom{2g}{k}$。
- 任意亏格 $g$ 的光滑射影曲线 $C$ 都通过 Abel–Jacobi 映射嵌入其 $g$ 维 Jacobian 阿贝尔簇 $\operatorname{Jac}(C)$，并给出典范同构 $H^1(\operatorname{Jac}(C)) \cong H^1(C)$——把“任意亏格曲线的模性”统一归结为“阿贝尔簇的模性”。

---

## 自检问题

**1.** 用次数-亏格公式计算 $d=1,2,3,4,5$ 次光滑平面射影曲线的亏格 $g$，并结合 $b_1 = 2g$ 核对每条曲线在 $\mathbb{C}$ 上的 Euler 示性数 $\chi(C)$。

<details markdown="1"><summary>点击显示答案</summary>

代入公式 $g = \dfrac{(d-1)(d-2)}{2}$ 以及 $\chi(C) = 2 - 2g = 3d - d^2$：
- $d = 1$：$g = 0$，$b_1 = 0$，$\chi = 2$；
- $d = 2$：$g = 0$，$b_1 = 0$，$\chi = 2$；
- $d = 3$：$g = 1$，$b_1 = 2$，$\chi = 0$；
- $d = 4$：$g = 3$，$b_1 = 6$，$\chi = -4$；
- $d = 5$：$g = \dfrac{4 \cdot 3}{2} = 6$，$b_1 = 12$，$\chi = -10$。

检验 $\chi = 3d - d^2$：对 $d=5$，$3(5) - 25 = -10 = 2 - 2(6)$，完全一致！（注意到每次 $d$ 增加 $1$，亏格的增量是 $d-1$。）

</details>

**2.** 对椭圆曲线 $E\colon y^2 = x^3 - x$（$a=-1, b=0$），计算判别式 $\Delta$ 与 $j$-不变量，再找出它在 $\mathbb{Q}$ 上所有的 $2$-挠点（满足 $2P = O$ 的点，含无穷远点 $O$）并验证它们构成群 $\mathbb{Z}_2 \times \mathbb{Z}_2$。

<details markdown="1"><summary>点击显示答案</summary>

1. 计算不变量：

$$\Delta = -16\bigl(4(-1)^3 + 27\cdot 0^2\bigr) = 64 \neq 0, \qquad j(E) = 1728\,\frac{4(-1)^3}{4(-1)^3 + 0} = 1728.$$

2. 求所有 $2$-挠点：$2P = O \iff P = -P$。对于无穷远点 $O$ 显然成立；对于仿射点 $P = (x,y)$，

$$(x, y) = (x, -y) \iff y = 0 \iff x^3 - x = x(x-1)(x+1) = 0.$$

因此恰好有 4 个有理 $2$-挠点：

$$O,\quad P_1 = (0, 0),\quad P_2 = (1, 0),\quad P_3 = (-1, 0).$$

3. 验证群结构：每个非零元阶都是 $2$（例如切线在 $(0,0)$ 处为竖直线 $x=0$，交 $E$ 于 $(0,0)$ 二重和 $O$，故 $2P_1=O$）；且过 $P_1, P_2$ 的直线是 $x$ 轴 $y=0$，它恰好过第三个点 $P_3$，翻转后仍为 $P_3$，故 $P_1 + P_2 = P_3$！这正是 Klein 四元群 $\mathbb{Z}_2 \times \mathbb{Z}_2$。

</details>

**3.** 在椭圆曲线 $E\colon y^2 = x^3 - 2$ 上，我们已算出 $P = (3, 5)$ 和 $2P = \left(\dfrac{129}{100}, -\dfrac{383}{1000}\right)$。请验证有理点 $Q = (3, -5)$ 是否等于 $-P$，并用 $P + (2P)$ 算出 $3P$ 的横坐标 $x(3P)$（可只算到最简分数）。

<details markdown="1"><summary>点击显示答案</summary>

首先 $-(3,5) = (3,-5) = Q$，因为过两点的竖直线 $x=3$ 与 $E$ 的第三交点为 $O$，故 $P + Q = O$。

再算 $3P = P + 2P$，其中 $P = (3, 5)$，$2P = (129/100, -383/1000)$：
1. 计算斜率 $\lambda$：

$$x_2 - x_1 = \frac{129}{100} - 3 = -\frac{171}{100}, \qquad y_2 - y_1 = -\frac{383}{1000} - 5 = -\frac{5383}{1000}.$$

于是

$$\lambda = \frac{y_2 - y_1}{x_2 - x_1} = \frac{-5383/1000}{-171/100} = \frac{5383}{1710}.$$

（注意 $171 = 9\times 19$；检查 $5383$ 的数字和为 $19$ 不被 $3$ 整除，$5383 = 19\times 283 + 6$ 不被 $19$ 整除，$5383$ 为奇数且末位为 $3$，故 $\frac{5383}{1710}$ 已是最简分数！）
2. 计算 $x(3P)$：

$$x(3P) = \lambda^2 - x_1 - x_2 = \left(\frac{5383}{1710}\right)^2 - \frac{429}{100} = \frac{28\,976\,689}{2\,924\,100} - \frac{12\,544\,389}{2\,924\,100} = \frac{16\,432\,300}{2\,924\,100} = \frac{164\,323}{29\,241}.$$

（检查分母变化：$171^2 = 29\,241$，约去了公因子 $100$！分子：$5383^2 = 28\,976\,689$，$429 \times 29\,241 = 12\,544\,389$，差为 $16\,432\,300$，除以 $100$ 得 $164\,323$；注意 $29\,241 = 3^4 \cdot 19^2$，检查 $164\,323$ 数字和为 $19$ 不被 $3$ 整除，除以 $19$ 余 $11$，故已是精确最简分数！）

你可以明显看到“高度”暴增：$x(P)=3$，$x(2P)=129/100$，$x(3P)=164323/29241$——正是无限阶有理点的标志！

</details>

**4.** 写出 $g = 2$ 与 $g = 3$ 维阿贝尔簇 $A$ 的全部 Betti 数 $b_k(A)$，并验证 Euler 示性数 $\chi(A) = 0$（提示：二项式定理 $(1-1)^{2g} = 0$）。

<details markdown="1"><summary>点击显示答案</summary>

利用 $b_k(A) = \binom{2g}{k}$：
- **$g = 2$**（复 $2$ 维，实 $4$ 维，拓扑原型 $T^4$）：

$$(b_0, b_1, b_2, b_3, b_4) = \bigl(1,\; 4,\; 6,\; 4,\; 1\bigr).$$

核对 $\chi = 1 - 4 + 6 - 4 + 1 = 0$。
- **$g = 3$**（复 $3$ 维，实 $6$ 维，拓扑原型 $T^6$）：

$$(b_0, b_1, b_2, b_3, b_4, b_5, b_6) = \bigl(1,\; 6,\; 15,\; 20,\; 15,\; 6,\; 1\bigr).$$

核对 $\chi = 1 - 6 + 15 - 20 + 15 - 6 + 1 = 0$。

一般地，对任何 $g \ge 1$ 维阿贝尔簇：

$$\chi(A) = \sum_{k=0}^{2g} (-1)^k \binom{2g}{k} = (1 - 1)^{2g} = 0.$$

这与阿贝尔簇是李群（存在处处非零的平移不变向量场）完全吻合！

</details>

**5.** 设 $C$ 是一条亏格为 $g = 3$ 的光滑射影曲线（如 Fermat 四次曲线 $X^4 + Y^4 = Z^4$）。它的 $H^1(C, \mathbb{Q})$ 维数是多少？它的 Jacobian 簇 $\operatorname{Jac}(C)$ 的复维数是多少？$H^2(C, \mathbb{Q})$ 与 $H^2(\operatorname{Jac}(C), \mathbb{Q})$ 的维数还相等吗？

<details markdown="1"><summary>点击显示答案</summary>

- **$H^1(C, \mathbb{Q})$ 的维数**：曲线 $C$ 在 $\mathbb{C}$ 上是 $\Sigma_3$，所以 $\dim H^1(C, \mathbb{Q}) = b_1(\Sigma_3) = 2g = 6$。
- **$\operatorname{Jac}(C)$ 的复维数**：等于亏格 $g = 3$（实维数 $6$）。其一维上同调 $H^1(\operatorname{Jac}(C), \mathbb{Q}) \cong H^1(C, \mathbb{Q})$，维数也是 $2g = 6$！
- **$H^2$ 的维数不再相等！** 因为曲线 $C$ 只有实 $2$ 维，所以 $\dim H^2(C, \mathbb{Q}) = b_2(\Sigma_3) = 1$；而 $\operatorname{Jac}(C)$ 是复 $3$ 维阿贝尔簇（实 $6$ 维），所以

$$\dim H^2\bigl(\operatorname{Jac}(C), \mathbb{Q}\bigr) = \binom{6}{2} = 15 \neq 1!$$

只有 $g = 1$ 时 $C \cong \operatorname{Jac}(C)$ 使各阶上同调全部相等；当 $g \ge 2$ 时，Abel–Jacobi 映射专门把 $H^1$ 精确搬运过去（事实上曲线 $C$ 的 $H^0$ 是 $1$、$H^1$ 是 $2g$、$H^2$ 是 $1$，而 $\operatorname{Jac}(C)$ 把 $H^1$ 不断做外幂铺成 $\binom{2g}{k}$）。

</details>

---

## 参考

- Silverman, *The Arithmetic of Elliptic Curves* (2nd ed.), Ch. III（Weierstrass 方程、判别式、弦切法群律、$j$-不变量）；Ch. VI（复椭圆曲线、Weierstrass $\wp$-函数、$E(\mathbb{C}) \cong \mathbb{C}/\Lambda$）。
- Silverman & Tate, *Rational Points on Elliptic Curves* (2nd ed.), Ch. 1–2（最直观的有理点算例与群律入门）。
- Milne, *Abelian Varieties* & *Jacobian Varieties*（线上讲义：刚性引理、复环面极化条件、Abel–Jacobi 映射与 $\operatorname{Jac}(C)$）。
- Griffiths & Harris, *Principles of Algebraic Geometry*, Ch. 2（紧黎曼面、Riemann–Hurwitz 公式、全纯 1-形式与 Jacobian 簇）。
