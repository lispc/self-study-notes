# 复流形、全纯向量丛与层上同调

> **路线图位置**：代数几何 · 第四部分（复几何与弦论/扭量几何基础）· 第 9 章
> **前置知识**：[第 1–2 章（仿射/射影簇与椭圆曲线）](./02-curves-elliptic-curves-abelian-varieties.md)、[拓扑学第 3、5 章（同调/上同调与纤维丛）](../../topology/docs/05-fiber-bundles-connections-gauge.md)、多变量微积分与复变函数。
> **学习目标**：掌握复流形与殆复结构、Newlander–Nirenberg 可积判据、$(p,q)$-形式与 Dolbeault 上同调 $H^{p,q}_{\bar\partial}(M)$；建立层（sheaf）与 Čech 上同调 $H^q(M, \mathcal{F})$ 的直觉与计算方法（含指数层正合列推出 Picard 群与 $c_1$）；理解 Dolbeault 同构定理 $H^q(M, \Omega^p) \cong H^{p,q}_{\bar\partial}(M)$；**完整手算 $\mathbb{CP}^1$ 上所有线丛的 $H^0(\mathbb{CP}^1,\mathcal{O}(n))$ 与 $H^1(\mathbb{CP}^1,\mathcal{O}(n))$**，并验算 Serre 对偶与 Riemann–Roch（为扭量 Penrose 变换直接铺平道路）。

---

## 1. 一句话总结

**把光滑流形的实转移函数换成全纯函数就得到复流形；把外微分 $\mathrm{d}$ 拆成全纯/反全纯两半 $\partial + \bar\partial$ 就诞生 Dolbeault 上同调，而把“局部解怎么粘成全局解”的障碍打包进 Čech 层上同调 $H^q(M, \mathcal{F})$——这套语言既是 [Kähler/Calabi–Yau 几何](./10-kahler-geometry-hodge-theory.md)的起点，也是[扭量 Penrose 变换](../../string-twistor/docs/03-twistor-space-penrose-transform.md)直接无方程解出一切无质量场的魔法容器！**

---

## 2. 复流形、殆复结构与 Dolbeault 上同调

### 2.1 复流形与可积复结构

一个复 $n$ 维**复流形（complex manifold）** 是一个实 $2n$ 维光滑流形 $M$，配备覆盖图册 $\{(U_\alpha, \varphi_\alpha)\}$，其中 $\varphi_\alpha\colon U_\alpha \to \mathbb{C}^n$ 且所有坐标转移函数 $\varphi_\beta \circ \varphi_\alpha^{-1}$ 都是**多变量全纯映射**（满足 Cauchy–Riemann 方程）。

每个复流形自动在其切空间上诱导一个线性自同态 $J\colon TM \to TM$（即局部乘以 $i$：$\partial/\partial x^j \mapsto \partial/\partial y^j,\; \partial/\partial y^j \mapsto -\partial/\partial x^j$），满足 **$J^2 = -\mathrm{id}$**——这样的算子称为**殆复结构（almost complex structure）**。

将切丛复化为 $T_{\mathbb{C}}M := TM \otimes_{\mathbb{R}} \mathbb{C}$，由于 $J^2 = -\mathrm{id}$ 的特征值为 $+i$ 和 $-i$，切丛精确分裂为全纯切丛与反全纯切丛：

$$T_{\mathbb{C}}M = T^{1,0}M \oplus T^{0,1}M,$$

局部基底分别为 $\frac{\partial}{\partial z^j} = \frac{1}{2}\big(\frac{\partial}{\partial x^j} - i\frac{\partial}{\partial y^j}\big) \in T^{1,0}$ 与 $\frac{\partial}{\partial \bar z^j} = \frac{1}{2}\big(\frac{\partial}{\partial x^j} + i\frac{\partial}{\partial y^j}\big) \in T^{0,1}$。

**逆命题何时成立？** 并非每个殆复结构都来自全纯坐标图册！（如 $S^6$ 有著名的殆复结构，却至今未知是否存在复结构。）衡量失败程度的是 **Nijenhuis 张量**：

$$N_J(X, Y) := [X, Y] + J[JX, Y] + J[X, JY] - [JX, JY].$$

**Newlander–Nirenberg 定理（1957）**：殆复结构 $J$ 可积（来自全纯坐标卡）$\iff$ **$N_J \equiv 0$**（等价于 $[T^{1,0}, T^{1,0}] \subseteq T^{1,0}$）！（在[扭量理论第 4 章](../../string-twistor/docs/04-ward-correspondence-nonlinear-graviton.md)中，Penrose 非线性引力子正是在弯曲扭量空间上形变 $J$ 并要求 $N_J = 0$！）

### 2.2 $(p,q)$-形式、$\mathrm{d} = \partial + \bar\partial$ 与 Dolbeault 上同调

对偶地，复化余切丛分解为 $T^*_{\mathbb{C}}M = \Lambda^{1,0} \oplus \Lambda^{0,1}$（基为 $\mathrm{d}z^j$ 与 $\mathrm{d}\bar z^j$）。取外幂得到 **$(p,q)$-形式**空间 $\mathcal{A}^{p,q}(M)$（含 $p$ 个 $\mathrm{d}z$ 与 $q$ 个 $\mathrm{d}\bar z$）：

$$\mathcal{A}^k_{\mathbb{C}}(M) = \bigoplus_{p+q=k} \mathcal{A}^{p,q}(M).$$

因为转移函数全纯（$\frac{\partial w}{\partial \bar z} = 0$），这个双分次是**全局坐标无关**的！而且外微分 $\mathrm{d}$ 严格拆成两部分：

$$\mathrm{d} = \partial + \bar\partial, \qquad \partial\colon \mathcal{A}^{p,q} \to \mathcal{A}^{p+1,q}, \qquad \bar\partial\colon \mathcal{A}^{p,q} \to \mathcal{A}^{p,q+1}.$$

将恒等式 $\mathrm{d}^2 = (\partial + \bar\partial)^2 = \partial^2 + (\partial\bar\partial + \bar\partial\partial) + \bar\partial^2 = 0$ 按双次数分开，立即得出三条金律：

$$\boxed{\;\partial^2 = 0, \qquad \bar\partial^2 = 0, \qquad \partial\bar\partial + \bar\partial\partial = 0.\;}$$

注意到函数 $f$ **全纯 $\iff \bar\partial f = 0$**（即 Cauchy–Riemann 方程！）。因此 $\bar\partial^2 = 0$ 构成**Dolbeault 链复形**，定义 **Dolbeault 上同调**：

$$\boxed{\;H^{p,q}_{\bar\partial}(M) := \frac{\ker\big(\bar\partial\colon \mathcal{A}^{p,q}(M) \to \mathcal{A}^{p,q+1}(M)\big)}{\operatorname{im}\big(\bar\partial\colon \mathcal{A}^{p,q-1}(M) \to \mathcal{A}^{p,q}(M)\big)}.\;}$$

（特例：$H^{0,0}_{\bar\partial}(M) = H^0(M, \mathcal{O}_M)$ 就是全局全纯函数空间；$H^{p,0}_{\bar\partial}(M)$ 就是全局全纯 $p$-形式空间！而且在任意小多圆盘 $D \subset \mathbb{C}^n$ 上有 **$\bar\partial$-Poincaré 引理**：$q \ge 1$ 时凡 $\bar\partial\alpha = 0$ 必局部有 $\alpha = \bar\partial\beta$！）

### 2.3 全纯向量丛

全纯向量丛 $E \to M$ 是过渡函数 $g_{\alpha\beta}\colon U_\alpha\cap U_\beta \to \mathrm{GL}(r, \mathbb{C})$ 全纯的复向量丛（例如[拓扑学第 5 章](../../topology/docs/05-fiber-bundles-connections-gauge.md)的 $\mathcal{O}(n) \to \mathbb{CP}^m$）。因为 $\bar\partial g_{\alpha\beta} = 0$，它天然携带一个全局良定的 **$\bar\partial_E$ 算子**（满足 $\bar\partial_E^2 = 0$），从而也能定义**取值于 $E$ 的 Dolbeault 上同调** $H^{0,q}_{\bar\partial}(M, E)$！

（逆定理——**Newlander–Nirenberg 的向量丛版 / Koszul–Malgrange 定理**：在光滑复向量丛上给一个满足 $\bar\partial_E^2 = 0$ 的算子，就唯一确定一个全纯结构！在[扭量理论 Ward 对应](../../string-twistor/docs/04-ward-correspondence-nonlinear-graviton.md)里，自对偶 Yang–Mills 方程 $F_{0,2} = 0$ 正是 $\bar\partial_E^2 = 0$！）

---

## 3. 层（Sheaf）与 Čech 上同调

在[代数几何第 3 章](./03-schemes-and-functor-of-points.md)我们见过概形上的结构层；在复流形上，**层**是记录“满足某类局部条件的对象（全纯函数、全纯截面、全纯微分形式……）”的最精准容器。

### 3.1 预层、层公理与核心例子

拓扑空间 $M$ 上的一个（阿贝尔群）**预层 $\mathcal{F}$** 给每个开集 $U \subseteq M$ 分配一个阿贝尔群 $\mathcal{F}(U)$（元素叫 $U$ 上的**截面**），并给每个包含关系 $V \subseteq U$ 分配限制同态 $r_{UV}\colon \mathcal{F}(U) \to \mathcal{F}(V)$。若进一步对任意开集 $U = \bigcup_\alpha U_\alpha$ 满足以下两条，就叫**层（sheaf）**：
1. **局部决定（唯一性）**：若 $s \in \mathcal{F}(U)$ 在每个 $U_\alpha$ 上都满足 $s\rvert_{U_\alpha} = 0$，则 $s = 0$；
2. **粘贴公理（存在性）**：若一组局部截面 $s_\alpha \in \mathcal{F}(U_\alpha)$ 在所有两两交集上吻合（$s_\alpha\rvert_{U_\alpha\cap U_\beta} = s_\beta\rvert_{U_\alpha\cap U_\beta}$），则存在全局截面 $s \in \mathcal{F}(U)$ 使 $s\rvert_{U_\alpha} = s_\alpha$。

**常用复几何层清单**：
- $\mathcal{O}_M$：全纯函数层（全局截面 $\mathcal{O}_M(M) = H^0(M, \mathcal{O}_M)$）；
- $\mathcal{O}_M^*$：处处非零全纯函数层（乘法群）；
- $\Omega^p_M$：全纯 $p$-形式层；
- $\mathcal{O}(E)$：全纯向量丛 $E$ 的全纯截面层；
- $\mathbb{Z}, \mathbb{C}$：局部常值整数/复数层；
- $\mathcal{A}^{p,q}_M$：光滑 $(p,q)$-形式层（具有单位分解，称为**细层 / fine sheaf**）。

### 3.2 Čech 上同调 $\check{H}^q(\mathcal{U}, \mathcal{F})$ 与长正合列

选定 $M$ 的一个足够细的“好”开覆盖 $\mathcal{U} = \{U_\alpha\}$（要求任意有限交集 $U_{\alpha_0\cdots\alpha_q} := U_{\alpha_0}\cap\cdots\cap U_{\alpha_q}$ 都是 Stein / 合同多圆盘）。定义 **$q$-上链群**：

$$\check{C}^q(\mathcal{U}, \mathcal{F}) := \prod_{\alpha_0 \lt \cdots \lt \alpha_q} \mathcal{F}(U_{\alpha_0\cdots\alpha_q}),$$

以及 **Čech 边缘算子** $\delta\colon \check{C}^q \to \check{C}^{q+1}$：
- $q = 0$：$(\delta s)_{\alpha\beta} := s_\beta - s_\alpha$；
- $q = 1$：$(\delta t)_{\alpha\beta\gamma} := t_{\beta\gamma} - t_{\alpha\gamma} + t_{\alpha\beta}$；
- 一般 $q$：$(\delta t)_{\alpha_0\cdots\alpha_{q+1}} := \sum_{j=0}^{q+1} (-1)^j\, t_{\alpha_0\cdots\widehat{\alpha_j}\cdots\alpha_{q+1}}$.

直接验证 **$\delta^2 = 0$**！定义 **Čech 上同调**：

$$\boxed{\;H^q(M, \mathcal{F}) \cong \check{H}^q(\mathcal{U}, \mathcal{F}) := \frac{\ker(\delta\colon \check{C}^q \to \check{C}^{q+1})}{\operatorname{im}(\delta\colon \check{C}^{q-1} \to \check{C}^q)}.\;}$$

**几何直觉一秒通透**：
- **$H^0(M, \mathcal{F}) = \mathcal{F}(M)$**：全局截面（满足 $s_\beta = s_\alpha$）；
- **$H^1(M, \mathcal{F})$**：测量“给定相容差值 $t_{\alpha\beta}$（即 $t_{\beta\gamma}-t_{\alpha\gamma}+t_{\alpha\beta}=0$），却**拆不成** $s_\beta - s_\alpha$”的全局障碍！例如 $H^1(M, \mathcal{O}_M^*)$ 的每个上循环 $g_{\alpha\beta}$ 恰满足 $g_{\beta\gamma}g_{\alpha\gamma}^{-1}g_{\alpha\beta}=1$——**它精确分类了 $M$ 上所有全纯线丛（Picard 群 $\operatorname{Pic}(M) \cong H^1(M, \mathcal{O}_M^*)$）！**

**王牌工具——指数层正合列与第一 Chern 类 $c_1$！**
短正合层列 $0 \to \mathbb{Z} \to \mathcal{O}_M \xrightarrow{\exp(2\pi i\,\cdot)} \mathcal{O}_M^* \to 0$（注意局部上任意非零全纯函数都能取对数，故为层满射！）诱导出**长正合列**：

$$\cdots \longrightarrow H^1(M, \mathcal{O}_M) \longrightarrow \underbrace{H^1(M, \mathcal{O}_M^*)}_{\operatorname{Pic}(M)} \xrightarrow{\;c_1\;} H^2(M, \mathbb{Z}) \longrightarrow H^2(M, \mathcal{O}_M) \longrightarrow \cdots$$

中间那个连接同态正是[拓扑学第 6 章](../../topology/docs/06-characteristic-classes-chern-weil.md)的**第一 Chern 类 $c_1$**！
- 这立刻证明：一个整类 $\alpha \in H^2(M,\mathbb{Z})$ 是某全纯线丛的 $c_1$ $\iff$ 它映到 $H^2(M,\mathcal{O}_M) = H^{0,2}(M)$ 为 $0$（这就是 **Lefschetz $(1,1)$-定理**——Hodge 猜想在余维 $1$ 的完整证明！）；
- 同时核 $\ker(c_1) = H^1(M,\mathcal{O}_M)/H^1(M,\mathbb{Z})$ 是一个复环面（如亏格 $g$ 曲线的 **Jacobian 簇 $\operatorname{Jac}(C)$**，见[第 2 章](./02-curves-elliptic-curves-abelian-varieties.md)！）。

### 3.3 Dolbeault 同构定理

借助 $\bar\partial$-Poincaré 引理，光滑 $(p,q)$-形式层构成全纯 $p$-形式层 $\Omega^p_M$ 的**细层消解**：

$$0 \longrightarrow \Omega^p_M \longrightarrow \mathcal{A}^{p,0}_M \xrightarrow{\;\bar\partial\;} \mathcal{A}^{p,1}_M \xrightarrow{\;\bar\partial\;} \mathcal{A}^{p,2}_M \longrightarrow \cdots$$

因为细层（有单位分解）的所有高阶上同调 $H^k(M, \mathcal{A}^{p,q}_M) = 0$（$k \ge 1$），抽象上同调的“两条路算同一个对象”立即给出著名的 **Dolbeault 同构定理**：

$$\boxed{\;H^q(M, \Omega^p_M) \cong H^{p,q}_{\bar\partial}(M), \qquad H^q(M, \mathcal{O}(E)) \cong H^{0,q}_{\bar\partial}(M, E).\;}$$

（在[扭量理论第 3 章](../../string-twistor/docs/03-twistor-space-penrose-transform.md)中，这正是把 **Čech 上循环 Penrose 围道积分**与 **Dolbeault $(0,1)$-形式扭量场**自由切换的数学许可！）

---

## 4. 扭量理论的核心计算：手算 $H^0(\mathbb{CP}^1, \mathcal{O}(n))$ 与 $H^1(\mathbb{CP}^1, \mathcal{O}(n))$

这是整章最值得亲自动手算透的一次计算！在 $\mathbb{CP}^1$ 上，**两张**仿射开集 $U_0 = \{[1\colon z] \colon z\in\mathbb{C}\} \cong \mathbb{C}$ 与 $U_1 = \{[w\colon 1] \colon w\in\mathbb{C}\} \cong \mathbb{C}$（交集 $U_{01} = U_0\cap U_1 \cong \mathbb{C}^*$, 过渡坐标 $w = 1/z$）都是 Stein 域，满足 Leray 定理（所有高阶上同调在 $U_0, U_1, U_{01}$ 上全为零！），所以 **Čech 复形直接退化为只有两项的极简线性映射**！

$$0 \longrightarrow \check{C}^0(\mathcal{U}, \mathcal{O}(n)) \xrightarrow{\;\delta\;} \check{C}^1(\mathcal{U}, \mathcal{O}(n)) \longrightarrow 0.$$

回忆[拓扑学第 5 章](../../topology/docs/05-fiber-bundles-connections-gauge.md)的 $\mathcal{O}(n)$ 过渡律：$s_0(z) = z^n s_1(1/z)$。把所有截面都写进 $U_0$-平凡化里（以 $z$ 为变量！）：
- $s_0 \in \mathcal{O}(U_0)$：在 $z = 0$ 处全纯的**幂级数** $\sum_{k=0}^\infty a_k z^k$；
- $s_1 \in \mathcal{O}(U_1)$：在 $w = 1/z = 0$ 处全纯的幂级数 $\sum_{m=0}^\infty b_m w^m$，翻译到 $U_0$-标架后变为 **$z^n \sum_{m=0}^\infty b_m z^{-m} = \sum_{k = -\infty}^{n} b_{n-k} z^k$**！
- $t_{01} \in \mathcal{O}(U_{01})$：$\mathbb{C}^*$ 上的**任意双边 Laurent 级数** $\sum_{k=-\infty}^{+\infty} c_k z^k$！

**Čech 算子 $\delta(s_0, s_1) = z^n s_1(1/z) - s_0(z)$ 就是把幂级数减一下！**

$$\boxed{\;\delta\big((a_k)_{k\ge 0},\; (b_{n-k})_{k\le n}\big) = \sum_{k=-\infty}^{n} b_{n-k} z^k - \sum_{k=0}^{+\infty} a_k z^k.\;}$$

现在分两种情形，**一眼同时读出核 $H^0 = \ker\delta$ 与余核 $H^1 = \operatorname{coker}\delta$！**

### 情形 A：$n \ge 0$

两套指标区间 $[0, +\infty)$ 与 $(-\infty, n]$ **有重叠**，重叠部分恰好是 $\{0, 1, \dots, n\}$，而且并集覆盖**全体整数 $\mathbb{Z}$**！
- **核 $H^0(\mathbb{CP}^1, \mathcal{O}(n))$**：要使差为 $0$，重叠区间外系数全为 $0$，重叠区间内 $a_k = b_{n-k}$ 自由取值！基底为 $\{1, z, z^2, \dots, z^n\}$，维数为 **$n + 1$**！
- **余核 $H^1(\mathbb{CP}^1, \mathcal{O}(n))$**：因为并集覆盖全体 $\mathbb{Z}$，**每个**双边 Laurent 级数都能拆成 $(\le n)$ 与 $(\ge 0)$ 之差！即 $\delta$ 满射，**$H^1 = 0$！**

### 情形 B：$n \le -1$

两套指标区间 $(-\infty, n]$ 与 $[0, +\infty)$ **完全不交**！中间空出一个**缺口** $\{n+1, n+2, \dots, -1\}$（当 $n = -1$ 时缺口为空！）：
- **核 $H^0(\mathbb{CP}^1, \mathcal{O}(n))$**：不交，要使差为 $0$ 只能 $a_k = b_{n-k} = 0$ 全部为零！**$H^0 = 0$！**
- **余核 $H^1(\mathbb{CP}^1, \mathcal{O}(n))$**：无法被 $\operatorname{im}\delta$ 覆盖的项恰好就是**中间缺口**里的全部负幂次单项式！
  - $n = -1$：缺口为空 $\implies$ **$H^1(\mathbb{CP}^1, \mathcal{O}(-1)) = 0$！**
  - $n \le -2$：缺口为 $\{n+1, \dots, -2, -1\}$，共 **$-n - 1$** 项！基底为 $\big\{z^{-1}, z^{-2}, \dots, z^{n+1}\big\}$！

### 汇总总表 + 双重核验！

| 线丛 $\mathcal{O}(n)$ | $\dim H^0(\mathbb{CP}^1, \mathcal{O}(n))$ | $\dim H^1(\mathbb{CP}^1, \mathcal{O}(n))$ | $\chi = h^0 - h^1$ |
| --- | --- | --- | --- |
| $n \ge 0$ | $n + 1$（基：$1, z, \dots, z^n$） | $0$ | $n + 1$ |
| $n = -1$ | $0$ | $0$ | $0$ |
| $n \le -2$ | $0$ | $-n - 1$（基：$z^{-1}, \dots, z^{n+1}$） | $n + 1$ |

**两大惊人核验！**
1. **Serre 对偶**：对于任意紧复 $d$-流形 $M$ 与全纯向量丛 $E$，都有典范对偶 $H^q(M, E) \cong H^{d-q}(M, E^*\otimes K_M)^*$（$K_M = \Omega^d_M$ 是典范线丛）。在 $\mathbb{CP}^1$ 上 $d = 1$ 且 $K_{\mathbb{CP}^1} = T^*\mathbb{CP}^1 \cong \mathcal{O}(-2)$，故预言：

$$H^1(\mathbb{CP}^1, \mathcal{O}(n)) \cong H^0(\mathbb{CP}^1, \mathcal{O}(-n-2))^*.$$

对照上表：当 $n \le -2$ 时 $-n-2 \ge 0$，左边维数是 $-n-1$，右边维数是 $(-n-2)+1 = -n-1$，**分毫不差！**
2. **Riemann–Roch 公式**：全区间一致有 $\chi(\mathbb{CP}^1, \mathcal{O}(n)) = n + 1$，与[拓扑学第 6 章](../../topology/docs/06-characteristic-classes-chern-weil.md)用 Hirzebruch–Riemann–Roch 算出的结果分毫不差！

> **扭量理论的直接回声**：记下 **$H^1(\mathbb{CP}^1, \mathcal{O}(-2s-2))$** 的维数是 $2s + 1$——**它正好匹配自旋为 $s$ 的无质量场在某固定点 $x$ 处的分量数（如 $s=0$ 标量 $1$ 个、$s=\frac{1}{2}$ Weyl 旋量 $2$ 个、$s=1$ 自对偶 Maxwell $3$ 个、$s=2$ 自对偶 Weyl 曲率 $5$ 个！）**！而且 **$H^1(\mathbb{CP}^1, \mathcal{O}(-1)) = 0$** 与 **$H^1(\mathbb{CP}^1, \mathcal{O}(0)) = 0$** 正是 Ward 对应里“全纯丛沿直线 $L_x$ 可平凡化”无障碍的数学根源！

---

## 小结

- **复流形与 Dolbeault**：可积复结构（$N_J = 0$）把 $\mathrm{d}$ 拆成 $\partial + \bar\partial$，满足 $\partial^2=\bar\partial^2=\partial\bar\partial+\bar\partial\partial=0$，定义 Dolbeault 上同调 $H^{p,q}_{\bar\partial}(M)$。
- **层与 Čech 上同调**：$H^0$ 是全局截面，$H^1$ 测量局部粘合障碍（如 $\operatorname{Pic}(M) = H^1(M, \mathcal{O}^*)$）；指数层正合列直接产出第一 Chern 类 $c_1\colon \operatorname{Pic}(M)\to H^2(M,\mathbb{Z})$。
- **Dolbeault 同构**：$H^q(M, \Omega^p) \cong H^{p,q}_{\bar\partial}(M)$ 打通了代数层上同调与分析微分形式。
- **$\mathbb{CP}^1$ 线丛上同调**：两张开覆盖的 Laurent 级数拆分法一举算完所有 $H^0(\mathcal{O}(n))$ 与 $H^1(\mathcal{O}(n))$，精准验证 Serre 对偶 $H^1(\mathcal{O}(n))\cong H^0(\mathcal{O}(-n-2))^*$ 与 $\chi = n+1$。

---

## 自检问题

1. **证明在任意复流形上，外微分 $\mathrm{d} = \partial + \bar\partial$ 满足三条恒等式 $\partial^2 = 0,\; \bar\partial^2 = 0,\; \partial\bar\partial + \bar\partial\partial = 0$；并说明为什么 $(1,0)$-形式 $\alpha = f(z)\,\mathrm{d}z$ 是全纯 1-形式当且仅当 $\bar\partial\alpha = 0$。**

<details markdown="1">
<summary>点击显示答案</summary>

对任意 $(p,q)$-形式 $\eta \in \mathcal{A}^{p,q}(M)$，我们恒有 $\mathrm{d}^2\eta = 0$。将 $\mathrm{d} = \partial + \bar\partial$ 代入展开：

$$0 = (\partial + \bar\partial)^2 \eta = \underbrace{\partial^2\eta}_{\in\,\mathcal{A}^{p+2,q}} + \underbrace{(\partial\bar\partial + \bar\partial\partial)\eta}_{\in\,\mathcal{A}^{p+1,q+1}} + \underbrace{\bar\partial^2\eta}_{\in\,\mathcal{A}^{p,q+2}}.$$

由于复化形式空间是按双次数直和分解的 $\bigoplus_{r+s=p+q+2}\mathcal{A}^{r,s}$，三项分别落在三个**互不重合**的直和子空间中，因此各自必须独立等于 $0$！即 $\partial^2 = 0,\; \partial\bar\partial + \bar\partial\partial = 0,\; \bar\partial^2 = 0$。

对 $\alpha = f(z)\,\mathrm{d}z$：$\bar\partial\alpha = \sum_j \frac{\partial f}{\partial \bar z^j}\,\mathrm{d}\bar z^j \wedge \mathrm{d}z$。因各基元 $\mathrm{d}\bar z^j\wedge\mathrm{d}z$ 线性无关，$\bar\partial\alpha = 0 \iff \frac{\partial f}{\partial \bar z^j} = 0$（对所有 $j$）$\iff f$ 满足 Cauchy–Riemann 方程，即 $f$ 为全纯函数！

</details>

2. **用指数层长正合列证明：对于任意复环面 $T = \mathbb{C}/\Lambda$（即椭圆曲线），其“度为 $0$ 的全纯线丛空间” $\operatorname{Pic}^0(T) := \ker(c_1\colon \operatorname{Pic}(T)\to H^2(T,\mathbb{Z}))$ 精确同构于原椭圆曲线的对偶复环面 $\mathbb{C}/\Lambda^\vee$！**

<details markdown="1">
<summary>点击显示答案</summary>

写出指数层正合列 $0 \to \mathbb{Z} \to \mathcal{O}_T \xrightarrow{\exp(2\pi i\cdot)} \mathcal{O}_T^* \to 0$ 诱导的长正合列片段：

$$H^1(T, \mathbb{Z}) \longrightarrow H^1(T, \mathcal{O}_T) \longrightarrow \operatorname{Pic}(T) \xrightarrow{\;c_1\;} H^2(T, \mathbb{Z}).$$

由正合性，核 $\operatorname{Pic}^0(T) := \ker(c_1)$ 精确同构于商群 $H^1(T, \mathcal{O}_T) / \operatorname{im} H^1(T, \mathbb{Z})$！
- 由 Dolbeault 同构，$H^1(T, \mathcal{O}_T) \cong H^{0,1}_{\bar\partial}(T) = \mathbb{C}\cdot [\mathrm{d}\bar z]$ 是 **$1$ 维复向量空间 $\mathbb{C}$**！
- $H^1(T, \mathbb{Z}) \cong \mathbb{Z}^2$ 在 $H^1(T, \mathcal{O}_T) \cong \mathbb{C}$ 中作为满秩离散格嵌入（因为 $H^1(T,\mathbb{C}) = H^{1,0}\oplus H^{0,1}$ 是复共轭对，把 $\mathbb{Z}^2$ 投影到 $H^{0,1}$ 仍为满秩格 $\Lambda^\vee$！）！

因此 $\operatorname{Pic}^0(T) \cong \mathbb{C} / \Lambda^\vee$ 是一个 $1$ 维复环面（同构于原椭圆曲线 $T$）！

</details>

3. **在 $\mathbb{CP}^1$ 上用第 4 节的 Čech 1-上循环代表元直接计算 $H^1(\mathbb{CP}^1, \mathcal{O}(-2))$ 与 $H^1(\mathbb{CP}^1, \mathcal{O}(-4))$ 的维数与显式基，并说明为什么 $z^{-2}$ 在 $\mathcal{O}(-2)$ 中却是*平凡上同调类*！**

<details markdown="1">
<summary>点击显示答案</summary>

代入第 4 节结论：$H^1(\mathbb{CP}^1, \mathcal{O}(n))$（$n\le -2$）的基底为 $\{z^{-1}, z^{-2}, \dots, z^{n+1}\}$，维数 $-n-1$。
- **$n = -2$**：$n+1 = -1$，故维数为 **$1$**，显式基为 **$\{z^{-1}\}$**！
  **为何 $z^{-2}$ 平凡？** 在 $\mathcal{O}(-2)$ 的 Čech 边缘算子 $\delta(s_0, s_1) = z^{-2} s_1(1/z) - s_0(z)$ 中，取 $s_0 = 0$、$s_1(w) = 1 \in \mathcal{O}(U_1)$（常函数在 $w=0$ 处当然全纯！），立即得 $\delta(0, 1) = z^{-2} \cdot 1 - 0 = z^{-2}$！故 $z^{-2}$ 是上边缘，在上同调里为 **$0$**！
- **$n = -4$**：$n+1 = -3$，故维数为 **$3$**，显式基为 **$\{z^{-1}, z^{-2}, z^{-3}\}$**！

</details>

4. **在 $\mathbb{CP}^1$ 的两张标准覆盖下，验证：用 $t_{01}(z) = \frac{1}{z}$ 与 Dolbeault $(0,1)$-形式 $\alpha = \frac{\mathrm{d}\bar z}{(1+\lvert z\rvert^2)^2}$ 在 $H^1(\mathbb{CP}^1, \mathcal{O}(-2))$ 下确实给出非零上同调类（核验它对应的积分 $\frac{1}{2\pi i}\oint_{\lvert z\rvert=1} t_{01}(z)\,\mathrm{d}z = 1$ 与 $\int_{\mathbb{C}} \alpha\wedge\mathrm{d}z \ne 0$！）。**

<details markdown="1">
<summary>点击显示答案</summary>

1. **Čech 视角**：在 $U_0\cap U_1$ 上，对任意上边缘 $t_{01} = \delta(s_0, s_1) = z^{-2} s_1(1/z) - s_0(z)$ 做单位圆周积分 $\frac{1}{2\pi i}\oint_{\lvert z\rvert=1} t_{01}(z)\,\mathrm{d}z$：
   - 对 $s_0(z)$：在圆盘 $\lvert z\rvert \le 1$ 内全纯，由 Cauchy 定理积分为 $0$；
   - 对 $z^{-2} s_1(1/z)$：作换元 $w = 1/z$，则 $\mathrm{d}z = -w^{-2}\mathrm{d}w$，从而 $z^{-2}\mathrm{d}z = -\mathrm{d}w$，变为 $\frac{1}{2\pi i}\oint_{\lvert w\rvert=1} s_1(w)\,\mathrm{d}w = 0$（因 $s_1$ 在圆盘 $\lvert w\rvert\le 1$ 内全纯！）。
   所以 $\oint t_{01}\,\mathrm{d}z$ 是**上同调不变量**！而对 $t_{01}(z) = 1/z$，留数定理给出 $\frac{1}{2\pi i}\oint \frac{\mathrm{d}z}{z} = 1 \ne 0$，故非平凡！

2. **Dolbeault 视角**：注意到 $\mathrm{d}z$ 是 $K_{\mathbb{CP}^1} \cong \mathcal{O}(-2)$ 的局部基，而 $\alpha \otimes \mathrm{d}z = \frac{\mathrm{d}\bar z\wedge\mathrm{d}z}{(1+\lvert z\rvert^2)^2}$ 在换元 $w = 1/z$ 下严格光滑良定（因 $\mathrm{d}\bar w\wedge\mathrm{d}w = \lvert z\rvert^{-4}\mathrm{d}\bar z\wedge\mathrm{d}z$ 恰好抵消 $(1+\lvert w\rvert^2)^2 = \lvert z\rvert^{-4}(1+\lvert z\rvert^2)^2$！）。由 Stokes 定理，若 $\alpha$ 为 $\bar\partial$-精确则 $\int_{\mathbb{CP}^1}\alpha\wedge\mathrm{d}z = 0$；但直接用极坐标算出：

$$\int_{\mathbb{C}} \frac{\mathrm{d}x\,\mathrm{d}y}{(1 + r^2)^2} = 2\pi \int_0^\infty \frac{r\,\mathrm{d}r}{(1+r^2)^2} = \pi \left[-\frac{1}{1+r^2}\right]_0^\infty = \pi \ne 0!$$

（二者正是 Serre 对偶配对 $\langle [t_{01}], 1\rangle = 1$ 的 Čech 与 Dolbeault 两种化身！）

</details>

5. **为什么对复流形 $M = \mathbb{C}^2\setminus\{0\}$ 而言，$H^1(M, \mathcal{O}_M) \ne 0$？（提示：仿照第 4 节，取两个开集 $U_0 = \{z_1\ne 0\}$ 与 $U_1 = \{z_2\ne 0\}$ 考察函数 $t_{01} = \frac{1}{z_1 z_2}$！）**

<details markdown="1">
<summary>点击显示答案</summary>

开覆盖 $U_0 = \{z_1\ne 0\} = \mathbb{C}^*\times\mathbb{C}$ 与 $U_1 = \{z_2\ne 0\} = \mathbb{C}\times\mathbb{C}^*$ 均是 Stein 域，交集为 $U_{01} = \mathbb{C}^*\times\mathbb{C}^*$。考察 Čech 1-上循环 $t_{01}(z_1, z_2) = \frac{1}{z_1 z_2} \in \mathcal{O}(U_{01})$。

展开任意 $s_0 \in \mathcal{O}(U_0)$ 与 $s_1 \in \mathcal{O}(U_1)$ 的 Laurent 级数：
- $s_0(z_1, z_2) = \sum_{j\in\mathbb{Z},\, k\ge 0} a_{jk} z_1^j z_2^k$（不含 $k \lt 0$ 的项！）；
- $s_1(z_1, z_2) = \sum_{j\ge 0,\, k\in\mathbb{Z}} b_{jk} z_1^j z_2^k$（不含 $j \lt 0$ 的项！）。

因此 $\delta(s_0, s_1) = s_1 - s_0$ 永远不可能出现 $j \lt 0$ 且 $k \lt 0$ 的双重负幂项！特别地，$t_{01} = z_1^{-1} z_2^{-1}$ 不在 $\operatorname{im}\delta$ 中，所以 **$[z_1^{-1}z_2^{-1}] \ne 0 \in H^1(\mathbb{C}^2\setminus\{0\}, \mathcal{O})$**！（实际上 $H^1(\mathbb{C}^2\setminus\{0\}, \mathcal{O})$ 是以 $\{z_1^{-m}z_2^{-n} \colon m,n\ge 1\}$ 为基的**无穷维**空间——它也是证明 Hartogs 延拓定理与解释扭量空间 $\mathbb{PT}^+$ 并非 Stein 流形的关键算例！）

</details>

---

## 参考

- P. Griffiths & J. Harris, *Principles of Algebraic Geometry*, Wiley (1978), Ch. 0（复流形、Dolbeault 定理、层与 Čech 上同调圣经）。
- D. Huybrechts, *Complex Geometry: An Introduction*, Springer (2005), Ch. 1–2（清晰现代、排版极佳）。
- R. O. Wells, *Differential Analysis on Complex Manifolds*, 3rd ed., Springer GTM 65 (2008), Ch. I–II（与扭量理论最贴合的层上同调入门）。
