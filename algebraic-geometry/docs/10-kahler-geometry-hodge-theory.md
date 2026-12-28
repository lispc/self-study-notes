# Kähler 几何、Hodge 分解与 Hodge 菱形

> **路线图位置**：代数几何 · 第四部分（复几何与弦论/扭量几何基础）· 第 10 章
> **前置知识**：[第 8 章 动机上同调与 Beilinson 猜想](./08-motivic-cohomology-beilinson-conjectures.md)、[第 9 章 复流形、全纯向量丛与层上同调](./09-complex-manifolds-sheaves-cohomology.md)、[拓扑学第 3、6 章（上同调与示性类）](../../topology/docs/06-characteristic-classes-chern-weil.md)。
> **学习目标**：掌握 Hermitian 度规、Kähler 形式 $\omega$ 与 Kähler 条件 $\mathrm{d}\omega = 0$（局部 Kähler 势 $\omega = i\partial\bar\partial K$）；算通 **Fubini–Study 度规**在 $\mathbb{CP}^n$ 上的显式表达式；理解 Kähler 恒等式如何奇迹般推出 **$\Delta_{\mathrm{d}} = 2\Delta_{\partial} = 2\Delta_{\bar\partial}$**，从而诞生紧 Kähler 流形的 **Hodge 分解**与**Hodge 菱形**（并立刻证出 Hopf 曲面 $S^1\times S^3$ 绝无 Kähler 度规）；手算亏格 $g$ 曲线、复环面 $T^n$ 与 $\mathbb{CP}^n$ 的 Hodge 菱形，最后衔接 **Hodge 猜想**。

---

## 1. 一句话总结

**Kähler 流形是“黎曼度规、复结构、辛结构三者完美咬合”的黄金几何：仅仅加上一条闭合条件 $\mathrm{d}\omega = 0$，就迫使三个拉普拉斯算子全相等 $\Delta_{\mathrm{d}} = 2\Delta_{\partial} = 2\Delta_{\bar\partial}$，让拓扑上同调 $H^k(M,\mathbb{C})$ 干净裂解为对称的 Hodge 菱形 $\bigoplus_{p+q=k} H^{p,q}(M)$——这既是 [Calabi–Yau 紧化](./11-calabi-yau-manifolds-mirror-symmetry.md)数出四维粒子代数的账本，也是 Hodge 猜想的舞台！**

---

## 2. Hermitian 度规与 Kähler 条件

### 2.1 三位一体的结构：$(g, J, \omega)$

设 $M$ 是复 $n$ 维复流形（殆复结构 $J^2 = -\mathrm{id}$）。在其上给一个与 $J$ 相容的黎曼度规 $g$（即 $g(JX, JY) = g(X, Y)$），称为 **Hermitian 度规**。在局部全纯坐标 $(z^1, \dots, z^n)$ 下，它由一个正定 Hermitian 矩阵 $h_{i\bar j}(z) = \overline{h_{j\bar i}(z)}$ 描述：

$$\mathrm{d}s^2 = \sum_{i,j=1}^n h_{i\bar j}\,\mathrm{d}z^i \otimes \mathrm{d}\bar z^j.$$

与 $(g, J)$ 天然伴随一个实 **$(1,1)$-形式**（称为**基本 2-形式**）：

$$\omega(X, Y) := g(JX, Y) \implies \omega = \frac{i}{2} \sum_{i,j=1}^n h_{i\bar j}\,\mathrm{d}z^i \wedge \mathrm{d}\bar z^j.$$

（验算实性：$\overline{\omega} = \frac{-i}{2}\sum \overline{h_{i\bar j}}\,\mathrm{d}\bar z^i\wedge\mathrm{d}z^j = \frac{i}{2}\sum h_{j\bar i}\,\mathrm{d}z^j\wedge\mathrm{d}\bar z^i = \omega$！）

### 2.2 Kähler 条件 $\mathrm{d}\omega = 0$ 与局部 Kähler 势

**定义（Kähler 流形）**：称 Hermitian 流形 $(M, g, J, \omega)$ 为 **Kähler 流形**，如果 $\omega$ 是**闭形式**：

$$\boxed{\;\mathrm{d}\omega = 0 \iff \frac{\partial h_{i\bar j}}{\partial z^k} = \frac{\partial h_{k\bar j}}{\partial z^i} \quad (\forall\, i, j, k).\;}$$

（因为 $\mathrm{d}\omega = \partial\omega + \bar\partial\omega = 0$ 且 $\omega$ 实，故 $\partial\omega = 0$ 与 $\bar\partial\omega = 0$ 互为共轭等价！）

**两大极其好用的等价刻画**：
1. **局部 Kähler 势（Kähler potential）**：由 $\partial\bar\partial$-引理，Kähler 条件 $\iff$ 在每点邻域存在实光滑函数 $K(z, \bar z)$ 使得

$$\omega = i\,\partial\bar\partial K \iff h_{i\bar j} = 2\,\frac{\partial^2 K}{\partial z^i \partial \bar z^j}!$$

2. **二阶欧氏全纯坐标**：Kähler 条件 $\iff$ 在每一点 $p \in M$ 周围存在局部全纯坐标使 $h_{i\bar j}(p) = \delta_{ij}$ **且一阶偏导全为零** $\mathrm{d}h_{i\bar j}(p) = 0$！（这就是为何下文 Kähler 恒等式和 $\Delta_{\mathrm{d}} = 2\Delta_{\bar\partial}$ 只需在 $\mathbb{C}^n$ 平坦空间上算一遍就对所有 Kähler 流形自动成立！）

### 2.3 核心算例：Fubini–Study 度规与射影代数簇

1. **欧氏空间 $\mathbb{C}^n$ 与复环面 $\mathbb{C}^n/\Lambda$**：取 $K = \frac{1}{2}\sum_{j=1}^n \lvert z^j\rvert^2$，得标准平坦 Kähler 形式 $\omega = \frac{i}{2}\sum \mathrm{d}z^j\wedge\mathrm{d}\bar z^j$（在平移格 $\Lambda$ 下不变，故下降到复环面）。
2. **射影空间 $\mathbb{CP}^n$ 上的 Fubini–Study 度规**：在仿射坐标卡 $U_0 = \{Z_0 \ne 0\}$（$w^j = Z_j/Z_0$）上定义 Kähler 势 $K_0(w, \bar w) := \frac{1}{2\pi}\ln\!\big(1 + \sum_{j=1}^n \lvert w^j\rvert^2\big)$，得：

$$\boxed{\;\omega_{\mathrm{FS}} := \frac{i}{2\pi}\,\partial\bar\partial \ln\!\left(\sum_{j=0}^n \lvert Z_j\rvert^2\right).\;}$$

（**检验跨坐标卡全局良定性！** 换到 $U_1$ 时 $\sum\lvert Z_j\rvert^2 = \lvert Z_1/Z_0\rvert^2 \cdot \big(1 + \sum_{k\ne 0}\lvert Z_k/Z_0\rvert^2\big)$，取对数多出一个 $\ln\lvert w^1\rvert^2 = \ln w^1 + \ln\bar w^1$。因它是全纯函数与反全纯函数之和，被 **$\partial\bar\partial$ 一刀湮灭！** 而且系数 $\frac{1}{2\pi}$ 恰好使 $[\omega_{\mathrm{FS}}] = c_1(\mathcal{O}(1)) = H \in H^2(\mathbb{CP}^n, \mathbb{Z})$！）

3. **超级推论**：**一切光滑复射影代数簇 $X \subset \mathbb{CP}^n$ 自动是紧 Kähler 流形！**（只需把闭形式 $\omega_{\mathrm{FS}}$ 限制回 $X$ 上：拉回仍正定且 $\mathrm{d}(\iota^*\omega_{\mathrm{FS}}) = \iota^*\mathrm{d}\omega_{\mathrm{FS}} = 0$！）

---

## 3. Kähler 恒等式与三拉普拉斯算子相等

在紧复流形 $M$ 上配备 Hermitian 度规，就可以定义内积 $\langle\alpha, \beta\rangle = \int_M \alpha\wedge\star\bar\beta$ 与各微分算子的形式伴随 $\mathrm{d}^*, \partial^*, \bar\partial^*$，从而得到三个二阶椭圆 **Laplace 算子**：

$$\Delta_{\mathrm{d}} := \mathrm{d}\mathrm{d}^* + \mathrm{d}^*\mathrm{d}, \qquad \Delta_{\partial} := \partial\partial^* + \partial^*\partial, \qquad \Delta_{\bar\partial} := \bar\partial\bar\partial^* + \bar\partial^*\bar\partial.$$

根据紧流形 **Hodge 定理**，每个 de Rham 或 Dolbeault 上同调类里存在**唯一**的调和形式代表元：

$$H^k_{\mathrm{dR}}(M, \mathbb{C}) \cong \mathcal{H}^k_{\mathrm{d}}(M), \qquad H^{p,q}_{\bar\partial}(M) \cong \mathcal{H}^{p,q}_{\bar\partial}(M).$$

一般 Hermitian 流形上，这三个拉普拉斯算子毫无关系。**一旦加上 Kähler 条件 $\mathrm{d}\omega = 0$**，定义 Lefschetz 乘算子 $L(\alpha) := \omega \wedge \alpha$ 及其伴随 $\Lambda := L^*$，即可在每点的二阶欧氏全纯坐标里验证著名的 **Kähler 恒等式**：

$$\boxed{\;[\Lambda, \bar\partial] = -i\,\partial^*, \qquad [\Lambda, \partial] = +i\,\bar\partial^*.\;}$$

**3 行推出奇迹等式 $\Delta_{\mathrm{d}} = 2\Delta_{\partial} = 2\Delta_{\bar\partial}$！**
1. 先证 $\partial\bar\partial^* + \bar\partial^*\partial = 0$：代入 $\bar\partial^* = -i[\Lambda, \partial]$ 得 $\partial(\Lambda\partial - \partial\Lambda) + (\Lambda\partial - \partial\Lambda)\partial = \partial\Lambda\partial - \partial\Lambda\partial = 0$（因 $\partial^2 = 0$）！同理 $\bar\partial\partial^* + \partial^*\bar\partial = 0$！
2. 展开 $\Delta_{\mathrm{d}} = (\partial+\bar\partial)(\partial^*+\bar\partial^*) + (\partial^*+\bar\partial^*)(\partial+\bar\partial)$：交叉项全抵消，只剩 **$\Delta_{\mathrm{d}} = \Delta_{\partial} + \Delta_{\bar\partial}$**！
3. 再算 $\Delta_{\bar\partial} = \bar\partial\bar\partial^* + \bar\partial^*\bar\partial = -i\big(\bar\partial[\Lambda, \partial] + [\Lambda, \partial]\bar\partial\big)$。用 Jacobi 恒等式与 $\partial\bar\partial = -\bar\partial\partial$ 整理，它**精确等于** $+i\big(\partial[\Lambda, \bar\partial] + [\Lambda, \bar\partial]\partial\big) = \partial\partial^* + \partial^*\partial = \Delta_{\partial}$！

因此，在任何紧 Kähler 流形上：

$$\boxed{\;\Delta_{\mathrm{d}} = 2\,\Delta_{\partial} = 2\,\Delta_{\bar\partial}!\;}$$

（关键推论：**$\Delta_{\mathrm{d}}$ 严格保持 $(p,q)$-双次数！** 一个形式是 $\Delta_{\mathrm{d}}$-调和的，当且仅当它的每一个 $(p,q)$-分量都同时是 $\Delta_{\bar\partial}$-调和与 $\Delta_{\partial}$-调和的！）

---

## 4. Hodge 分解与 Hodge 菱形

把 $\Delta_{\mathrm{d}} = 2\Delta_{\bar\partial}$ 与 Hodge 定理联立，立刻得到紧 Kähler 流形的皇冠定理：

### 4.1 Hodge 分解定理

**定理（Hodge 分解）**：设 $M$ 是紧 Kähler $n$-流形。对于每个 $0 \le k \le 2n$，有典范直和分解（不依赖 Kähler 度规选取！）：

$$\boxed{\;H^k(M, \mathbb{C}) = \bigoplus_{p + q = k} H^{p,q}(M), \qquad \overline{H^{p,q}(M)} = H^{q,p}(M),\;}$$

其中 $H^{p,q}(M) \cong H^{p,q}_{\bar\partial}(M) \cong H^q(M, \Omega^p_M)$（[第 9 章](./09-complex-manifolds-sheaves-cohomology.md) Dolbeault 同构）。

记 **Hodge 数** $h^{p,q}(M) := \dim_{\mathbb{C}} H^{p,q}(M)$，**Betti 数** $b_k(M) := \dim_{\mathbb{C}} H^k(M,\mathbb{C})$。立得四大刚性约束：
1. **求和即 Betti 数**：$b_k = \sum_{p+q=k} h^{p,q}$；
2. **复共轭对称**：**$h^{p,q} = h^{q,p}$**；
3. **Serre / Poincaré 对偶对称**：**$h^{p,q} = h^{n-p,\, n-q}$**；
4. **奇数 Betti 数必为偶数！** 当 $k = 2m+1$ 为奇数时，$(p,q)$ 与 $(q,p)$ 必不相等而两两成对，故 **$b_{2m+1} = 2\sum_{p\lt q,\, p+q=2m+1} h^{p,q} \in 2\mathbb{Z}$！**

> **杀伤力验证——Hopf 曲面 $S^1 \times S^3$ 绝无 Kähler 度规！**
> 考虑商空间 $M := (\mathbb{C}^2\setminus\{0\}) / \langle z \mapsto 2z \rangle$。它显然是一个紧复 $2$-流形（微分同胚于 $S^1\times S^3$！）。用 Künneth 公式一算它的 Betti 数：$b_1(S^1\times S^3) = 1$（**奇数！**）。违背第 4 条，故 **Hopf 曲面虽然是光滑紧复流形，却永远不可能装备任何 Kähler 度规（也绝不能嵌入任何 $\mathbb{CP}^N$！）**！

### 4.2 三个经典 Hodge 菱形手算

将 $h^{p,q}$ 按 $p+q$ 排成菱形（第 $k$ 行之和就是 $b_k$，左右对称且上下对称！）：

**1. 亏格 $g$ 的光滑紧黎曼面 $\Sigma_g$（$n=1$）**
$h^{0,0}=h^{1,1}=1$，$h^{1,0}=g$（全纯 1-形式个数，如椭圆曲线 $g=1$ 为 $\mathrm{d}z$），由对称得 $h^{0,1}=g$：

```text
      1
   g     g
      1
```

验算：$b_0=1,\; b_1=2g,\; b_2=1$，$\chi = 2 - 2g$！

**2. 射影空间 $\mathbb{CP}^n$**
由 Fubini–Study 类 $[\omega_{\mathrm{FS}}]^p \in H^{p,p}(\mathbb{CP}^n)$ 生成所有偶次上同调，$h^{p,p}=1$ 其余全 $0$（例如 $\mathbb{CP}^2$）：

```text
        1
     0     0
  0     1     0
     0     0
        1
```

**3. 复环面 $T^n = \mathbb{C}^n/\Lambda$（如 $n=2$ 的 $T^4$）**
所有平移不变形式 $\mathrm{d}z^{i_1}\wedge\cdots\wedge\mathrm{d}z^{i_p}\wedge\mathrm{d}\bar z^{j_1}\wedge\cdots\wedge\mathrm{d}\bar z^{j_q}$ 都是调和的！故 **$h^{p,q}(T^n) = \binom{n}{p}\binom{n}{q}$**！（$n=2$ 时即 $1;\; 2,2;\; 1,4,1;\; 2,2;\; 1$，验算 $\chi = 1 - 4 + 6 - 4 + 1 = 0$！）

### 4.3 面向未来的接口：Hodge 猜想

对于光滑复射影簇 $X$，一个余维 $p$ 的代数子簇 $Z \subset X$ 定义了一个基本类 $[Z] \in H^{2p}(X, \mathbb{Q})$；因为 $Z$ 是全纯的，它的积分只与 $(n-p, n-p)$-形式配对非零，所以 **$[Z]$ 必落在 $H^{p,p}(X)$ 中！**

**Hodge 猜想（Clay 千禧年难题之一；也是 John Baez *Post-Millennium Problem 3* 的预期核心！）**：每个**有理 Hodge 类** $\alpha \in H^{2p}(X, \mathbb{Q}) \cap H^{p,p}(X)$，都是代数子簇闭链类的**有理线性组合**！
- $p = 0, n$：显然；
- $p = 1$：即我们在[第 9 章](./09-complex-manifolds-sheaves-cohomology.md)用指数层正合列证明的 **Lefschetz $(1,1)$-定理**（已完全成立！）；
- 一般 $p \ge 2$：至今完全开放！（进一步的 Hard Lefschetz 与 Hodge–Riemann 双线性正定性、Tate 猜想、Grothendieck 标准猜想及其推出 Weil 猜想的概念证明，详见[第 12 章](./12-hodge-tate-standard-conjectures.md)；动机伽罗瓦群与 Mumford–Tate 群视角见[第 13 章](./13-tannakian-categories-motivic-galois-group.md)。）

---

## 小结

- **Kähler 条件**：实 $(1,1)$-形式 $\omega = \frac{i}{2}\sum h_{i\bar j}\mathrm{d}z^i\wedge\mathrm{d}\bar z^j$ 满足 $\mathrm{d}\omega = 0$（等价于局部 $\omega = i\partial\bar\partial K$）；$\mathbb{CP}^n$ 的 Fubini–Study 度规保证一切光滑射影代数簇自动是紧 Kähler 流形。
- **三拉普拉斯相等**：Kähler 恒等式 $[\Lambda, \bar\partial] = -i\partial^*$ 瞬间推出 $\Delta_{\mathrm{d}} = 2\Delta_{\partial} = 2\Delta_{\bar\partial}$，使调和形式保持 $(p,q)$-双次数。
- **Hodge 分解与菱形**：$H^k(M,\mathbb{C}) = \bigoplus_{p+q=k} H^{p,q}(M)$，满足 $h^{p,q}=h^{q,p}=h^{n-p,n-q}$ 与奇数 Betti 数必偶（直接排除 Hopf 曲面 $S^1\times S^3$）。
- **通向下游**：下一章[Calabi–Yau 流形与镜像对称](./11-calabi-yau-manifolds-mirror-symmetry.md)的主角正是三维 Kähler 菱形里仅有的两个自由数 $h^{1,1}$ 与 $h^{2,1}$！

---

## 自检问题

1. **验证 $\mathbb{CP}^1$ 上的 Fubini–Study 形式 $\omega_{\mathrm{FS}} = \frac{i}{2\pi}\partial\bar\partial\ln(1 + \lvert z\rvert^2)$ 的显式坐标表达式，并亲手算出总积分 $\int_{\mathbb{CP}^1} \omega_{\mathrm{FS}} = 1$！**

<details markdown="1">
<summary>点击显示答案</summary>

依次对 $\bar z$ 和 $z$ 求导：

$$\bar\partial \ln(1 + z\bar z) = \frac{z\,\mathrm{d}\bar z}{1 + z\bar z},$$

$$\partial\bar\partial \ln(1 + z\bar z) = \frac{(1 + z\bar z) - z\bar z}{(1 + z\bar z)^2}\,\mathrm{d}z\wedge\mathrm{d}\bar z = \frac{\mathrm{d}z\wedge\mathrm{d}\bar z}{(1 + \lvert z\rvert^2)^2}.$$

注意 $\mathrm{d}z\wedge\mathrm{d}\bar z = (\mathrm{d}x+i\mathrm{d}y)\wedge(\mathrm{d}x-i\mathrm{d}y) = -2i\,\mathrm{d}x\wedge\mathrm{d}y$！乘上 $\frac{i}{2\pi}$ 得正实面积元：

$$\omega_{\mathrm{FS}} = \frac{i}{2\pi}\cdot\frac{-2i\,\mathrm{d}x\wedge\mathrm{d}y}{(1 + r^2)^2} = \frac{1}{\pi}\,\frac{r\,\mathrm{d}r\,\mathrm{d}\theta}{(1 + r^2)^2}!$$

全平面极坐标积分（注意 $\mathbb{CP}^1\setminus\mathbb{C} = \{\infty\}$ 零测度！）：

$$\int_{\mathbb{CP}^1} \omega_{\mathrm{FS}} = \frac{1}{\pi}\int_0^{2\pi}\mathrm{d}\theta \int_0^\infty \frac{r\,\mathrm{d}r}{(1+r^2)^2} = 2\left[-\frac{1}{2(1+r^2)}\right]_0^\infty = 1!$$

完美核验 $[\omega_{\mathrm{FS}}] = H = c_1(\mathcal{O}(1))$！

</details>

2. **证明任何 Kähler 形式 $\omega$ 的 $n$ 次外幂 $\frac{\omega^n}{n!}$ 正是该 Kähler 度规的黎曼体积元，从而在紧 Kähler $n$-流形上必有 $[\omega] \ne 0 \in H^2(M, \mathbb{R})$（进而 $b_{2k}(M) \ge 1$ 对一切 $0 \le k \le n$ 成立！）。**

<details markdown="1">
<summary>点击显示答案</summary>

在任意点 $p$ 取正交全纯坐标使 $h_{i\bar j}(p) = \delta_{ij}$。此时：

$$\omega = \frac{i}{2}\sum_{j=1}^n \mathrm{d}z^j\wedge\mathrm{d}\bar z^j = \sum_{j=1}^n \mathrm{d}x^j \wedge \mathrm{d}y^j.$$

因为各 2-形式 $\mathrm{d}x^j\wedge\mathrm{d}y^j$ 互相交换且自身外积为零，展开 $\omega^n$ 恰有 $n!$ 项相同的排序组合：

$$\frac{\omega^n}{n!} = \mathrm{d}x^1\wedge\mathrm{d}y^1\wedge\cdots\wedge\mathrm{d}x^n\wedge\mathrm{d}y^n = \mathrm{d}\mathrm{Vol}_g!$$

因此 $\int_M \omega^n = n!\,\mathrm{Vol}_g(M) \gt 0$。若 $[\omega]^k = 0 \in H^{2k}(M,\mathbb{R})$（$1 \le k \le n$），则 $[\omega]^n = [\omega]^k\smile[\omega]^{n-k} = 0$，由 Stokes 定理必有 $\int_M \omega^n = 0$，矛盾！故对一切 $0 \le k \le n$ 均有 $[\omega]^k \ne 0 \in H^{2k}(M,\mathbb{R})$，从而 **$b_{2k}(M) \ge 1$**！（这同时证明 $S^4$ 与 $S^6$ 绝不可能是 Kähler 流形，因为 $b_2(S^4)=b_2(S^6)=0$！）

</details>

3. **结合第 4.1 节的对称性，解释为什么对任意紧复曲面（$n = 2$），只要知道它的 $b_1$、$b_2$ 和几何亏格 $p_g := h^{2,0}$，就可以算出它*全部* 9 个 Hodge 数！（以 K3 曲面 $b_1=0, b_2=22, p_g=1$ 为例填完整个菱形。）**

<details markdown="1">
<summary>点击显示答案</summary>

紧 Kähler 复曲面共有 9 个 Hodge 数，按对称性 $h^{p,q}=h^{q,p}=h^{2-p,2-q}$ 约束：
- $h^{0,0} = h^{2,2} = 1$（连通紧流形）；
- $h^{1,0} = h^{0,1} = h^{2,1} = h^{1,2} = \frac{b_1}{2}$；
- $h^{2,0} = h^{0,2} = p_g$；
- $h^{1,1} = b_2 - h^{2,0} - h^{0,2} = b_2 - 2p_g$！

代入 **K3 曲面**（$b_1 = 0,\; b_2 = 22,\; p_g = 1$）：
- $h^{1,0} = h^{0,1} = h^{2,1} = h^{1,2} = 0$；
- $h^{2,0} = h^{0,2} = 1$；
- **$h^{1,1} = 22 - 2 = 20$**！

整个 K3 Hodge 菱形为：`1` / `0, 0` / `1, 20, 1` / `0, 0` / `1`！验算欧拉示性数 $\chi = 1 - 0 + (1+20+1) - 0 + 1 = 24$，与[拓扑学第 6 章](../../topology/docs/06-characteristic-classes-chern-weil.md)算出的 $\chi(\mathbb{CP}^3[4]) = 24$ 分毫不差！

</details>

4. **用 Kähler 恒等式证明的第 2 步验证：为何对任何紧 Kähler 流形，如果 $f\colon M\to\mathbb{C}$ 是全局全纯函数，则它在每个连通分支上必为常数？**

<details markdown="1">
<summary>点击显示答案</summary>

全局全纯函数满足 $\bar\partial f = 0$；因 $f$ 是 $0$-形式，自动有 $\bar\partial^* f = 0$，故 $\Delta_{\bar\partial} f = 0$。

由 Kähler 恒等式推出的 $\Delta_{\mathrm{d}} = 2\Delta_{\bar\partial}$，立即得到 **$\Delta_{\mathrm{d}} f = 0$**（即 $f$ 也是普通黎曼调和函数！）。与 $\bar f$ 做 $L^2$ 内积并分部积分：

$$0 = \langle \Delta_{\mathrm{d}} f, f \rangle = \langle \mathrm{d}f, \mathrm{d}f \rangle = \lVert \mathrm{d}f \rVert_{L^2}^2 \implies \mathrm{d}f \equiv 0!$$

故 $f$ 在每个连通分支上必为常数！（虽然用最大模原理对所有紧复流形都成立，但这个 2 行证明完美展现了 $\Delta_{\mathrm{d}} = 2\Delta_{\bar\partial}$ 的威力！）

</details>

5. **判断下列哪些流形允许装备 Kähler 度规，并各给出 1 句基于本章的理由：(a) $S^2\times S^2$；(b) $S^1\times S^3$；(c) $S^1\times S^5$；(d) 光滑三次超曲面 $\mathbb{CP}^4[3]$；(e) $S^6$。**

<details markdown="1">
<summary>点击显示答案</summary>

- **(a) $S^2\times S^2$**：**允许！** 它就是 $\mathbb{CP}^1\times\mathbb{CP}^1$，直接取两份 Fubini–Study 度规之和 $\mathrm{pr}_1^*\omega_{\mathrm{FS}} + \mathrm{pr}_2^*\omega_{\mathrm{FS}}$！
- **(b) $S^1\times S^3$（Hopf 曲面）**：**绝不允许！** 因为 $b_1(S^1\times S^3) = 1$ 为奇数，违背紧 Kähler 流形奇数 Betti 数必偶！
- **(c) $S^1\times S^5$**：**绝不允许！** 同理 $b_1 = 1$ 为奇数！
- **(d) 光滑三次超曲面 $\mathbb{CP}^4[3]$**：**允许！** 它是一光滑复射影代数簇，直接限制 $\mathbb{CP}^4$ 的 Fubini–Study 度规即得 Kähler 度规！
- **(e) $S^6$**：**绝不允许！** 因为 $b_2(S^6) = 0$，违背自检题 2 中任何紧 Kähler 流形必有 $b_2 \ge 1$（且 $S^6$ 甚至至今未知是否存在可积复结构）！

</details>

---

## 参考

- D. Huybrechts, *Complex Geometry: An Introduction*, Springer (2005), Ch. 3（Kähler 恒等式、Hodge 分解与 Lefschetz 定理最清晰现代的证明）。
- P. Griffiths & J. Harris, *Principles of Algebraic Geometry*, Wiley (1978), Ch. 0–1（Fubini–Study、Kähler 势与 Hodge 理论经典）。
- C. Voisin, *Hodge Theory and Complex Algebraic Geometry I*, Cambridge University Press (2002), Ch. 6–7（通往 Hodge 猜想与复几何深处）。
