# 复乘（CM）椭圆曲线、形式群与 Chowla–Selberg 周期

> **路线图位置**：代数几何 第 2 章补充（椭圆曲线的算术对称性、形式群与周期）
> **前置知识**：[第 2 章：代数曲线、椭圆曲线与阿贝尔簇](./02-curves-elliptic-curves-abelian-varieties.md)、[第 4 章：点计数与 Hasse–Weil $\zeta$ 函数](./04-point-counting-hasse-weil-zeta.md)、[数域与 Dedekind $\zeta$ 函数](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)
> **学习目标**：理解椭圆曲线自同态环 $\operatorname{End}(E)$ 与复乘（CM）的定义，熟练掌握 $E_1\colon y^2=x^3-x$ 与 $E_2\colon y^2=x^3-1$ 两个典范 CM 算例；能亲手证明惰性素数约化迫使 Frobenius 迹 $a_p=0$（超奇异约化）；掌握原点附近的椭圆曲线形式群 $\hat{E}$、形式对数及其 $p$-进估值对高阶导数分母的控制；理解 CM 点处 $j(\tau)$ 的代数整性与 $q\frac{\mathrm{d}}{\mathrm{d}q}$ 保整性；建立二维格 Epstein $\zeta$ 函数、Kronecker 第一极限公式、Dedekind $\eta(\tau)$ 与 Chowla–Selberg 周期公式之间的定量桥梁。

---

## 1. 一句话总结

**复乘（CM）椭圆曲线在通常的整数倍点 $\mathbb{Z}$ 之外还拥有虚二次域序 $\mathcal{O}$ 的额外几何对称性，这一额外对称性在有限域上迫使惰性素数处的 Frobenius 迹精确归零（$a_p=0$），在形式邻域上刻画了高度为 $1$ 或 $2$ 的形式群与 $p$-进分母结构，并在复数域上通过 Kronecker 第一极限公式将格周期锁定为 $\Gamma$ 函数的代数乘积。**

---

## 2. 椭圆曲线的自同态环与复乘（CM）

### 2.1 从倍点映射 $[n]$ 到额外自同态

在[第 2 章](./02-curves-elliptic-curves-abelian-varieties.md)中，我们知道复椭圆曲线同构于复环面 $E(\mathbb{C}) \cong \mathbb{C}/\Lambda$，其中二维格 $\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2 = \omega_1(\mathbb{Z} + \mathbb{Z}\tau)$（$\operatorname{Im}(\tau)\gt 0$）。保持原点 $O$ 的全纯（也是代数）自映射 $\phi\colon E \to E$ 称为**自同态**（endomorphism），全体自同态在 pointwise 加法与复合乘法下构成环 $\operatorname{End}(E)$。

在复环面视角下，每个自同态都提升为 $\mathbb{C}$ 上的线性乘法 $z \mapsto \alpha z$ 且满足 $\alpha\Lambda \subseteq \Lambda$：

$$\operatorname{End}_{\mathbb{C}}(E) \cong \{\alpha \in \mathbb{C} \colon \alpha\Lambda \subseteq \Lambda\}.$$

对任意椭圆曲线，整数倍点 $[n]\colon z \mapsto nz$ 总是自同态，因此总有 $\mathbb{Z} \subseteq \operatorname{End}(E)$。什么时候存在 $\alpha \notin \mathbb{Z}$？由于 $\alpha$ 把 $\mathbb{Z}+\mathbb{Z}\tau$ 映入自身，存在整数 $a,b,c,d$ 使

$$\alpha \cdot 1 = a + b\tau, \qquad \alpha \cdot \tau = c + d\tau.$$

消去 $\alpha$ 得 $b\tau^2 + (a-d)\tau - c = 0$。若 $b = 0$，则 $\alpha = a \in \mathbb{Z}$；若 $b \neq 0$，则 $\tau$ 满足一个整系数二次方程，而 $\operatorname{Im}(\tau)\gt 0$ 迫使该方程判别式为负！因此：

1. $K = \mathbb{Q}(\tau) = \mathbb{Q}(\alpha)$ 是一个**虚二次域**（imaginary quadratic field）；
2. $\operatorname{End}_{\mathbb{C}}(E)$ 是 $K$ 中的一个**序**（order），即形如 $\mathcal{O} = \mathbb{Z} + f\mathcal{O}_K$（$f \in \mathbb{Z}_{\ge 1}$ 称为导体）的子环。

此时称椭圆曲线 $E$ 具有**复乘**（complex multiplication，简称 **CM**）——名字来源于 $z \mapsto \alpha z$ 用**非实复数**去“乘”环面上的点。

> **注记**：在特征 $0$ 下，$\operatorname{End}_{\overline{k}}(E)$ 只有两种可能：$\mathbb{Z}$ 或虚二次域中的某个序 $\mathcal{O}$。而在正特征 $p$ 下，还会出现第三种更丰富的情形——四元数代数中的极大序，这正是下一节“超奇异约化”的代数根源。

### 2.2 两个最经典的 CM 算例：$E_1$ 与 $E_2$

为了避免记号冲突，本小节用 $\varpi = \frac{\mathrm{d}x}{2y}$ 表示短 Weierstrass 曲线上的不变全纯微分形式，而用 $\omega = e^{2\pi i/3}$ 表示三次单位根。

**算例一：高斯整数曲线 $E_1\colon y^2 = x^3 - x$**

它的判别式 $\Delta = -16(4(-1)^3) = 64 = 2^6$（除 $p=2$ 外处处有好约化），$j$-不变量为 $j(E_1) = 1728$。定义映射

$$[i]\colon E_1 \longrightarrow E_1, \qquad (x, y) \longmapsto (-x, iy), \qquad O \longmapsto O.$$

直接验证它落在曲线上：

$$(iy)^2 = -y^2 = -(x^3 - x) = (-x)^3 - (-x).$$

它满足 $[i]^2(x,y) = (x,-y) = [-1](x,y)$，且对不变微分的拉回为

$$[i]^*\varpi = \frac{\mathrm{d}(-x)}{2iy} = \frac{-1}{i}\cdot\frac{\mathrm{d}x}{2y} = i\varpi.$$

因此 $[i]$ 对应复环面上的乘 $i$ 旋转，$E_1$ 的周期格是正方形格 $\Lambda_1 = \Omega_1(\mathbb{Z} + \mathbb{Z}i)$（即 $\tau = i$），且 $\operatorname{End}_{\mathbb{C}}(E_1) \cong \mathbb{Z}[i]$。

**算例二：艾森斯坦整数曲线 $E_2\colon y^2 = x^3 - 1$**

它的判别式 $\Delta = -16(27(-1)^2) = -432 = -2^4\cdot 3^3$（除 $p=2,3$ 外处处有好约化），$j$-不变量为 $j(E_2) = 0$。取 $\omega = e^{2\pi i/3}$（满足 $\omega^3 = 1$ 且 $\omega^2 + \omega + 1 = 0$），定义

$$[\omega]\colon E_2 \longrightarrow E_2, \qquad (x, y) \longmapsto (\omega x, y), \qquad O \longmapsto O.$$

验证：$(\omega x)^3 - 1 = \omega^3 x^3 - 1 = x^3 - 1 = y^2$；对不变微分的拉回为 $[\omega]^*\varpi = \frac{\mathrm{d}(\omega x)}{2y} = \omega\varpi$。所以 $E_2$ 的周期格是正六边形格 $\Lambda_2 = \Omega_2(\mathbb{Z} + \mathbb{Z}\omega)$（即 $\tau = \omega$），且 $\operatorname{End}_{\mathbb{C}}(E_2) \cong \mathbb{Z}[\omega]$。

| 曲线方程 | 判别式 $\Delta$ | $j$-不变量 | 复模参数 $\tau$ | 自同态环 $\operatorname{End}_{\mathbb{C}}(E)$ | 额外自同态 | 单位群阶 $w$ |
| --- | --- | --- | --- | --- | --- | --- |
| $E_1\colon y^2=x^3-x$ | $2^6$ | $1728$ | $i$ | $\mathbb{Z}[i]$ | $[i](x,y)=(-x,iy)$ | $4$ |
| $E_2\colon y^2=x^3-1$ | $-2^4\cdot 3^3$ | $0$ | $e^{2\pi i/3}$ | $\mathbb{Z}[\omega]$ | $[\omega](x,y)=(\omega x,y)$ | $6$ |

（注：$E_1$ 和 $E_2$ 分别是仅有的两种自同构群阶大于 $2$ 的特征 $0$ 椭圆曲线，对应的 $w=4$ 与 $w=6$ 会在后文 Chowla–Selberg 公式的指数里直接出现。）

---

## 3. 惰性素数约化迫使 $a_p = 0$（超奇异约化）

回忆[代数几何第 4 章](./04-point-counting-hasse-weil-zeta.md)：椭圆曲线 $E$ 在好约化素数 $p$ 处的 **Frobenius 迹**定义为 $a_p = p + 1 - \lvert E(\mathbb{F}_p)\rvert$，满足 Hasse 界 $\lvert a_p\rvert \le 2\sqrt{p}$。对于 CM 椭圆曲线，素数 $p$ 在虚二次域 $K$ 中的分解方式直接支配了 $a_p$ 的行为。

### 3.1 直接数点证明：$E_1$ 在 $p \equiv 3 \pmod 4$ 时精确满足 $\lvert E_1(\mathbb{F}_p)\rvert = p + 1$

**定理 3.1**：设 $p \equiv 3 \pmod 4$ 为素数，则 $E_1\colon y^2 = x^3 - x$ 在 $\mathbb{F}_p$ 上精确有 $p + 1$ 个有理点，从而

$$\boxed{\;a_p(E_1) = 0 \qquad (p \equiv 3 \pmod 4)\;}$$

**证明**：由于 $p \equiv 3 \pmod 4$ 为奇素数，$E_1$ 在 $p$ 处有好约化。记 $f(x) = x^3 - x \in \mathbb{F}_p[x]$，它是一个**奇函数**：$f(-x) = -f(x)$。

我们按 $x \in \mathbb{F}_p$ 的取值逐一清点仿射点 $(x, y) \in E_1(\mathbb{F}_p)$：

**1.** $f(x) = 0$ 的解为 $x = 0, 1, -1$。因为 $p \ge 3$，这三者互不相同，每个给出唯一一点 $(x, 0)$，共贡献 **$3$ 个仿射点**。

**2.** 剩下的 $p - 3$ 个元素 $\mathbb{F}_p \setminus \{0, 1, -1\}$ 满足 $x \neq -x$（因为 $p$ 为奇数且 $x \neq 0$），因此恰好可以两两配成 $\frac{p-3}{2}$ 个互不相交的对 $\{x, -x\}$。

**3.** 对每一对 $\{x, -x\}$，都有 $f(x) \neq 0$ 且 $f(-x) = -f(x)$。由 Euler 判别法，$-1$ 在 $\mathbb{F}_p$ 中的 Legendre 符号为

$$\left(\frac{-1}{p}\right) = (-1)^{(p-1)/2} = -1 \qquad (p \equiv 3 \pmod 4).$$

因此 $-1$ 是二次非剩余，从而 $f(x)$ 与 $f(-x) = -f(x)$ **恰好一个**是 $\mathbb{F}_p^\times$ 中的平方元（给出 $y = \pm y_0$ 共 $2$ 个点），另一个是非平方元（给出 $0$ 个点）！于是这 $\frac{p-3}{2}$ 对共贡献 $2 \cdot \frac{p-3}{2} = p - 3$ 个仿射点。

**4.** 加上唯一的无穷远点 $O$，得到总点数：

$$\lvert E_1(\mathbb{F}_p)\rvert = 1 + 3 + (p - 3) = p + 1.$$

故 $a_p(E_1) = p + 1 - (p + 1) = 0$。$\square$

用同样初等的办法也能验证 $E_2\colon y^2 = x^3 - 1$ 在 $p \equiv 2 \pmod 3$（$p \ge 5$）处的 $a_p = 0$：此时 $\gcd(3, p-1) = 1$，映射 $x \mapsto x^3$ 是 $\mathbb{F}_p$ 上的双射！故 $x^3 - 1$ 恰好取遍 $\mathbb{F}_p$ 的每个值一次（一个 $0$，$(p-1)/2$ 个非零平方，$(p-1)/2$ 个非平方），加上 $O$ 得 $\lvert E_2(\mathbb{F}_p)\rvert = 1 + 1 + 2\cdot\frac{p-1}{2} = p + 1$，即 $a_p(E_2) = 0$。

### 3.2 一般 CM 曲线的机理：惰性素数迫使超奇异

注意到：$p \equiv 3 \pmod 4$ 恰是 $p$ 在 $\mathbb{Q}(i)$ 中**惰性**（inert）的条件；$p \equiv 2 \pmod 3$ 恰是 $p$ 在 $\mathbb{Q}(\omega)$ 中惰性的条件。这绝非巧合，而是由 **Deuring 判据**所刻画的一般规律：

**定理 3.2**（CM 曲线在惰性素数处的超奇异约化）：设定义在数域 $L$ 上的椭圆曲线 $E$ 具有虚二次域 $K$ 中的极大序 $\mathcal{O}_K$ 的复乘，且 $\mathfrak{p}$ 是 $L$ 在有理素数 $p \ge 5$ 上方的一个好约化素理想。如果 $p$ 在 $K$ 中**惰性**，则约化曲线 $E_{\mathfrak{p}}$ 是超奇异的；特别地，当 $L = \mathbb{Q}$ 时必有 $a_p(E) = 0$。

**论证思路（反证法）**：

设 $L = \mathbb{Q}$（或剩余域为 $\mathbb{F}_p$），Frobenius 自同态 $\pi_p \in \operatorname{End}(E_{\mathbb{F}_p})$ 满足特征方程 $\pi_p^2 - a_p\pi_p + p = 0$，其判别式为 $a_p^2 - 4p \lt 0$（由 Hasse 界 $\lvert a_p\rvert \lt 2\sqrt{p}$）。另一方面，好约化保持自同态的次数，故有环单射 $\mathcal{O}_K \hookrightarrow \operatorname{End}(E_{\mathbb{F}_p})$。

反设 $E_{\mathbb{F}_p}$ 是**寻常的**（ordinary，即 $p \nmid a_p$）。根据 Tate/Deuring 分类定理，寻常椭圆曲线在 $\mathbb{F}_p$ 上的自同态代数 $\operatorname{End}(E_{\mathbb{F}_p}) \otimes_{\mathbb{Z}} \mathbb{Q}$ 是一个**虚二次域**。既然它同时包含 $\pi_p$ 和 $K$，就必有 $\mathbb{Q}(\pi_p) = K$！

于是 $\pi_p$ 是虚二次域 $K$ 中的代数整数，故 $\pi_p \in \mathcal{O}_K$。此时 $\pi_p$ 的域范数为

$$N_{K/\mathbb{Q}}(\pi_p) = \pi_p \bar{\pi}_p = p.$$

在 Dedekind 整环 $\mathcal{O}_K$ 中分解主理想，得到 $(p) = (\pi_p)(\bar{\pi}_p)$，其中两个理想范数均为 $p$，说明 $p$ 在 $K$ 中**分裂或分歧**——与“$p$ 在 $K$ 中惰性”矛盾！

因此 $E_{\mathbb{F}_p}$ 必为**超奇异**（supersingular），即 $p \mid a_p$。结合 Hasse 界 $\lvert a_p\rvert \le 2\sqrt{p}$，对一切 $p \ge 5$ 都有 $2\sqrt{p} \lt p$，唯一的整数倍只有 $a_p = 0$！（$p=3$ 时由 $E_1$ 的直接数点知亦为 $0$。）$\square$

作为对比，当 $p \equiv 1 \pmod 4$（在 $\mathbb{Q}(i)$ 中**分裂**）时，$p = \pi\bar{\pi}$ 唯一地（取主规约 $\pi \equiv 1 \pmod{2+2i}$）分解为高斯素数乘积，此时 $a_p(E_1) = \pi + \bar{\pi} = 2\,\mathrm{Re}(\pi)$。我们用小素数亲手核对两例：

| 素数 $p$ | 在 $\mathbb{Q}(i)$ 中的分解 | 实测点数 $\lvert E_1(\mathbb{F}_p)\rvert$ | $a_p = p+1-\lvert E_1(\mathbb{F}_p)\rvert$ | 理论预言 |
| --- | --- | --- | --- | --- |
| $3$ | 惰性 | $4$（$O,(0,0),(1,0),(2,0)$） | $0$ | $0$ |
| $5$ | 分裂：$(-1+2i)(-1-2i)$ | $8$ | $-2$ | $2\,\mathrm{Re}(-1+2i) = -2$ |
| $7$ | 惰性 | $8$ | $0$ | $0$ |
| $11$ | 惰性 | $12$ | $0$ | $0$ |
| $13$ | 分裂：$(3+2i)(3-2i)$ | $8$ | $6$ | $2\,\mathrm{Re}(3+2i) = 6$ |

（检验 $p=5$：$-1+2i - 1 = -2+2i = i(2+2i)$，满足主规约；而 $x=0,1,4$ 给出 $3$ 点，$x=2$ 得 $y^2=1$（$2$ 点），$x=3$ 得 $y^2=4$（$2$ 点），加 $O$ 共 $8$ 点，故 $a_5 = 6-8=-2$。检验 $p=13$：$3+2i - 1 = 2+2i$ 满足主规约；除 $x=0,1,12$ 外只有 $x=5$（$y^2\equiv 3$）和 $x=8$（$y^2\equiv 10$）有解，共 $1+3+4=8$ 点，故 $a_{13}=14-8=6$。）

---

## 4. 椭圆曲线的形式群 $\hat{E}$ 与 $p$-进估值控制

研究椭圆曲线在素数 $p$ 处的局部算术，最好的显微镜是把群律展开在无穷远点（群单位元）$O = [0:1:0]$ 附近的幂级数环里——这就是**形式群**（formal group）。

### 4.1 局部坐标 $(t, w)$ 与形式群律 $F(t_1, t_2)$

取一般 Weierstrass 方程（系数 $a_1, a_2, a_3, a_4, a_6 \in R$）：

$$y^2 + a_1 xy + a_3 y = x^3 + a_2 x^2 + a_4 x + a_6.$$

在无穷远点 $O = [0:1:0]$ 附近，$Y \neq 0$，引入仿射局部坐标

$$t = -\frac{x}{y} = -\frac{X}{Y}, \qquad w = -\frac{1}{y} = -\frac{Z}{Y},$$

从而 $x = t/w$、$y = -1/w$，且 $O$ 对应原点 $(t, w) = (0, 0)$。代入 Weierstrass 方程并两边同乘 $w^3$，得

$$w - a_1 tw - a_3 w^2 = t^3 + a_2 t^2 w + a_4 t w^2 + a_6 w^3,$$

整理为迭代不动点形式：

$$w = t^3 + a_1 tw + a_2 t^2 w + a_3 w^2 + a_4 t w^2 + a_6 w^3.$$

不断把右端的 $w$ 用整个右端替换，立即唯一地得到系数在 $\mathbb{Z}[a_1,\dots,a_6]$ 里的幂级数解：

$$w(t) = t^3 + a_1 t^4 + (a_1^2 + a_2)t^5 + (a_1^3 + 2a_1 a_2 + a_3)t^6 + \cdots \in \mathbb{Z}[a_1,\dots,a_6][[t]].$$

（因为 $t$ 在 $O$ 处的零点阶为 $1$，$w$ 为 $3$，所以 $t$ 是 $O$ 处的局部一致化子！）

现在用弦切法把两点 $(t_1, w(t_1))$ 与 $(t_2, w(t_2))$ 相加：穿过它们的直线 $w = \lambda t + \nu$（斜率 $\lambda = \frac{w(t_2)-w(t_1)}{t_2-t_1} = t_1^2 + t_1 t_2 + t_2^2 + \cdots$）与曲线交于第三个根 $t_3$，再取群逆 $i(t) = \frac{-t}{1 - a_1 t - a_3 w(t)} = -t - a_1 t^2 - a_1^2 t^3 - (a_1^3 + a_3)t^4 - \cdots$。由 Vieta 定理逐阶展开，就得到椭圆曲线的**一维交换形式群律** $F(t_1, t_2) = i(t_3)$：

$$\boxed{\;F(t_1, t_2) = t_1 + t_2 - a_1 t_1 t_2 - a_2(t_1^2 t_2 + t_1 t_2^2) - 2a_3(t_1^3 t_2 + t_1 t_2^3) + (a_1 a_2 - 3a_3)t_1^2 t_2^2 + \cdots\;}$$

（精确展开至 $4$ 次项的 $a_1, a_2, a_3$ 贡献已可直接核对：例如取 $a_1=a_2=a_3=a_6=0$、$a_4 \neq 0$ 时前 $4$ 阶全为零；取 $t_2=0$ 得 $F(t_1,0)=t_1$；并且全部系数落在 $\mathbb{Z}[a_1,\dots,a_6]$ 内！）

它满足形式群的全部公理：单位元 $F(t, 0) = t$、交换律 $F(t_1, t_2) = F(t_2, t_1)$、结合律 $F(F(t_1, t_2), t_3) = F(t_1, F(t_2, t_3))$。特别地，若 $E$ 定义在 $\mathbb{Z}_p$ 上且在 $p$ 处有好约化，则 $F(t_1, t_2)$ 模 $p$ 后仍是一个形式群。

### 4.2 形式对数、形式指数与 $E_1$ 的精确展开

在任何特征 $0$ 环（如 $\mathbb{Q}$ 或 $\mathbb{Q}_p$）上，任何一维形式群 $\hat{E}$ 都同构于形式加法群 $\hat{\mathbb{G}}_a(x, y) = x + y$，实现同构的幂级数是**形式对数**（formal logarithm）：

$$\log_{\hat{E}}(t) = \int_0^t \varpi(t) = \sum_{n=1}^{\infty} \frac{c_n}{n} t^n \qquad (c_1 = 1,\; c_n \in \mathbb{Z}[a_1,\dots,a_6]),$$

其中 $\varpi(t) = \sum_{n=1}^\infty c_n t^{n-1}\,\mathrm{d}t$ 是不变全纯微分形式在 $t$ 坐标下的展开：

$$\varpi = \frac{\mathrm{d}x}{2y + a_1 x + a_3} = \frac{1 - t w'(t)/w(t)}{-2 + a_1 t + a_3 w(t)}\,\mathrm{d}t.$$

它满足 $\log_{\hat{E}}(F(t_1, t_2)) = \log_{\hat{E}}(t_1) + \log_{\hat{E}}(t_2)$。其复合逆称为**形式指数** $\exp_{\hat{E}}(z) = z + \cdots$。

让我们把我们的主角 $E_1\colon y^2 = x^3 - x$（$a_4 = -1$，其余 $a_i = 0$）亲手算到底！此时 $w$ 满足二次方程 $t w^2 + w - t^3 = 0$，取原点附近支得

$$w(t) = \frac{-1 + \sqrt{1 + 4t^4}}{2t} \implies 1 + 2tw(t) = \sqrt{1 + 4t^4}.$$

对 $w = t^3 - tw^2$ 求导并乘 $t$，得 $tw'(1 + 2tw) = 3t^3 - tw^2 = 3(w + tw^2) - tw^2 = 3w + 2tw^2$，于是

$$w(1 + 2tw) - tw'(1 + 2tw) = -2w \implies \varpi = \frac{w - tw'}{-2w}\,\mathrm{d}t = \frac{\mathrm{d}t}{1 + 2tw} = \frac{\mathrm{d}t}{\sqrt{1 + 4t^4}}.$$

用二项式定理展开，$(-1)^k \binom{-1/2}{k}(-4)^k = (-1)^k \binom{2k}{k}$，立即得到无比干净的封闭表达式：

$$\boxed{\;\log_{\hat{E}_1}(t) = \int_0^t \frac{\mathrm{d}u}{\sqrt{1 + 4u^4}} = \sum_{k=0}^{\infty} (-1)^k \binom{2k}{k} \frac{t^{4k+1}}{4k+1}\;}$$

### 4.3 $p$-进估值 $v_p(n)$、$v_p(n!)$ 如何控制高阶 CM 导数的素因子幂次

仔细看 $\log_{\hat{E}}(t) = \sum_{n\ge 1} \frac{c_n}{n} t^n$ 中的系数：虽然 $c_n$ 都是**整数**，但分母上出现了一个 **$n$**！在 $p$-进数域 $\mathbb{Q}_p$ 上（见[第 6 章：$p$-进数、阿代尔与 Tate 论题](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)）：

**1.** 形式对数第 $n$ 项的 $p$-进估值满足

$$v_p\!\left(\frac{c_n}{n}\right) = v_p(c_n) - v_p(n) \ge -v_p(n).$$

因此 $\log_{\hat{E}}(t)$ 在开圆盘 $\lvert t\rvert_p \lt 1$（即 $v_p(t)\gt 0$）上收敛。而对 $E_1$ 而言，当素数 $p \equiv 1 \pmod 4$（寻常）时，形式乘法 $[p](t)$ 在模 $p$ 后首项为 $u t^p$（高度 $1$），由 Honda/Lubin–Tate 理论知 $\hat{E}_1$ 在 $\mathbb{Z}_p$ 上同构于乘法形式群 $\hat{\mathbb{G}}_m$（其对数正是 $\ln(1+t) = \sum (-1)^{n-1}t^n/n$，指数是 $e^z - 1 = \sum z^n/n!$）；而当 $p \equiv 3 \pmod 4$（超奇异）时，$[p](t)$ 模 $p$ 首项为 $u t^{p^2}$（高度 $2$），此时只有在 $n = p^{2r}$ 时 $c_n$ 才免于被 $p$ 整除！

**2.** 形式指数 $\exp_{\hat{E}}(z) = \sum_{n\ge 1} \frac{d_n}{n!} z^n$ 的分母受 **$v_p(n!)$** 控制！由 Legendre 公式，

$$v_p(n!) = \sum_{k=1}^{\infty} \left\lfloor \frac{n}{p^k} \right\rfloor = \frac{n - s_p(n)}{p - 1} \lt \frac{n}{p - 1},$$

其中 $s_p(n)$ 是 $n$ 在 $p$ 进制下的各位数字之和。于是 $\exp_{\hat{E}}(z)$ 在 $v_p(z) \gt \frac{1}{p-1}$ 的圆盘上收敛。

**3.** 这正是 CM 算术与高阶导数估值估计的核心接口：当我们用形式群坐标把 CM 椭圆曲线上的函数或周期展开为泰勒级数 $f(t) = \sum_{n\ge 0} \frac{f^{(n)}(0)}{n!} t^n$ 并施加 CM 微分算子时，若已知 $f$ 沿形式参数是整系数幂级数（或满足 Eisenstein 型分母增长），那么把形式变量换成自然加法参数 $z = \log_{\hat{E}}(t)$ 后，高阶导数 $\frac{\mathrm{d}^n}{\mathrm{d}z^n}$ 的素因子分母就被 $v_p(n)$ 与 $v_p(n!)$ 精确封顶！

---

## 5. CM 点处 $j(\tau)$ 的代数整性与微分算子 $q\frac{\mathrm{d}}{\mathrm{d}q}$

### 5.1 模不变量 $j(\tau)$ 在 CM 点处的代数整性

设 $\mathfrak{H} = \{\tau \in \mathbb{C} \colon \operatorname{Im}(\tau)\gt 0\}$ 为上半平面，$q = e^{2\pi i \tau}$。椭圆曲线的模不变量（见[模形式与模性](../../number-theory/docs/07-modular-forms-and-modularity.md)）定义为

$$j(\tau) = \frac{E_4(\tau)^3}{\Delta(\tau)} = \frac{1}{q} + 744 + 196884 q + 21493760 q^2 + \cdots \in \mathbb{Z}((q)),$$

其中 $\Delta(\tau) = \eta(\tau)^{24} = q\prod_{n=1}^\infty (1 - q^n)^{24}$。它的系数全部是整数，且满足 $\mathrm{SL}_2(\mathbb{Z})$ 不变性 $j\!\left(\frac{a\tau+b}{c\tau+d}\right) = j(\tau)$。

一般而言，对超越复数 $\tau$，$j(\tau)$ 只是一个普通复数；但当 $\tau$ 对应 **CM 椭圆曲线**时，奇迹发生了：

**定理 5.1**（复乘主定理的核心结论）：设 $\tau \in \mathfrak{H}$ 是虚二次域 $K$ 中的数，使得格 $\mathbb{Z} + \mathbb{Z}\tau$ 的自同态环是 $K$ 中判别式为 $D$ 的序 $\mathcal{O}$。则：

**1.** $j(\tau)$ 是一个**代数整数**（algebraic integer），其最小多项式 $H_D(X) \in \mathbb{Z}[X]$（称为类多项式）首项系数为 $1$；

**2.** 域扩张的次数等于序 $\mathcal{O}$ 的理想类数 $[K(j(\tau)) : K] = h(\mathcal{O})$，且 $K(j(\tau))$ 是 $\mathcal{O}$ 的环类域（当 $\mathcal{O} = \mathcal{O}_K$ 时即 $K$ 的 Hilbert 类域）。

几个著名的类数 $1$ 例子（$j(\tau)$ 直接是普通有理整数，甚至是立方数！）：

- $D = -3$，$\tau = \frac{1+\sqrt{-3}}{2}$：$j(\tau) = 0$；
- $D = -4$，$\tau = i$：$j(\tau) = 1728 = 12^3$；
- $D = -7$，$\tau = \frac{1+\sqrt{-7}}{2}$：$j(\tau) = -3375 = (-15)^3$；
- $D = -8$，$\tau = \sqrt{-2}$：$j(\tau) = 8000 = 20^3$；
- $D = -163$，$\tau = \frac{1+\sqrt{-163}}{2}$：$j(\tau) = -262537412640768000 = (-640320)^3$（正因如此，$e^{\pi\sqrt{163}} \approx -j(\tau) + 744 = 262537412640768744$ 几乎是一个整数！）。

### 5.2 归一化微分算子 $\theta = q\frac{\mathrm{d}}{\mathrm{d}q}$ 保整性

在 $q$-展开上直接对 $\tau$ 求导 $\frac{\mathrm{d}}{\mathrm{d}\tau} = 2\pi i\, q\frac{\mathrm{d}}{\mathrm{d}q}$ 会冒出超越因子 $2\pi i$。把它除掉，定义**归一化微分算子**（Ramanujan–Serre 算子的前导项）：

$$\theta = q\frac{\mathrm{d}}{\mathrm{d}q} = \frac{1}{2\pi i}\frac{\mathrm{d}}{\mathrm{d}\tau}.$$

它作用在任何整系数 Laurent/幂级数 $f(q) = \sum_{n \ge n_0} a_n q^n \in \mathbb{Z}((q))$ 上，仅仅把第 $n$ 项乘以整数 $n$：

$$\theta^k(f)(q) = \sum_{n \ge n_0} n^k a_n q^n \in \mathbb{Z}((q)) \qquad (\forall\, k \in \mathbb{Z}_{\ge 0}).$$

不仅 $\theta^k$ 严格**保持系数整性**（对任意交换环 $R$ 均保持 $R((q))$），其**除法幂算子**

$$\theta^{[k]} = \frac{1}{k!}\prod_{j=0}^{k-1}(\theta - j) \colon \quad q^n \longmapsto \binom{n}{k} q^n$$

同样严格保持 $\mathbb{Z}((q))$ 的整性，因为二项式系数 $\binom{n}{k} \in \mathbb{Z}$！

在模形式理论中，如果 $f$ 是权 $k$ 模形式，修正后的 **Serre 导数** $\partial_k f = \theta f - \frac{k}{12} E_2 f$ 仍是一个权 $k+2$ 的全纯模形式（其中 $E_2(\tau) = 1 - 24\sum_{n\ge 1}\sigma_1(n) q^n$ 是拟模形式）。于是对权 $k$ 的整系数模形式不断施加 $\theta$ 或 $\partial_k$，我们能在保持 $q$-展开（以及经过适当 CM 周期归一化后的值）的代数整性的同时，生成全部高阶导数与 $p$-进模形式同余。

---

## 6. Epstein $\zeta$ 函数、Kronecker 第一极限公式与 Chowla–Selberg 周期

### 6.1 二维格 Epstein $\zeta$ 函数与 Dedekind $\eta$ 函数

对 $\tau = x + iy \in \mathfrak{H}$（$y = \operatorname{Im}(\tau)\gt 0$），考虑格 $\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\tau$。它的归一化二维 **Epstein $\zeta$ 函数**（即实解析 Eisenstein 级数的两倍）定义为

$$Z(\tau, s) = \sum_{(m, n) \in \mathbb{Z}^2 \setminus \{(0,0)\}} \frac{y^s}{\lvert m\tau + n\rvert^{2s}} \qquad (\mathrm{Re}(s) \gt 1).$$

注意到 $Z(\tau, s)$ 是 $\mathrm{SL}_2(\mathbb{Z})$ 不变的，且与[第 4 章](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)的 Dedekind $\zeta$ 函数直接相连：若 $\mathfrak{a}_j = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$（$\tau_j = \omega_2/\omega_1$，$y_j = \operatorname{Im}(\tau_j)$）是判别式为 $-D \lt 0$ 的虚二次域 $K$ 的理想类代表，则理想类上的部分 $\zeta$ 函数满足

$$\zeta_K(s, [\mathfrak{a}_j^{-1}]) = \frac{1}{w}\sum_{\alpha \in \mathfrak{a}_j \setminus \{0\}} \left(\frac{N(\mathfrak{a}_j)}{N(\alpha)}\right)^s = \frac{1}{w}\left(\frac{2}{\sqrt{D}}\right)^s Z(\tau_j, s),$$

其中 $w = \lvert\mathcal{O}_K^\times\rvert$ 是单位数（用到了格面积 $N(\mathfrak{a}_j)\frac{\sqrt{D}}{2} = \lvert\omega_1\rvert^2 y_j$）。

同时引入 **Dedekind $\eta$ 函数**：

$$\eta(\tau) = q^{1/24}\prod_{n=1}^{\infty} (1 - q^n) \qquad (q = e^{2\pi i \tau}),$$

它满足 $\eta(\tau + 1) = e^{\pi i/12}\eta(\tau)$ 与 $\eta(-1/\tau) = \sqrt{-i\tau}\,\eta(\tau)$，因此组合 $\sqrt{y}\,\lvert\eta(\tau)\rvert^2$ 在整个模群 $\mathrm{SL}_2(\mathbb{Z})$ 下严格不变！

### 6.2 Kronecker 第一极限公式

通过拆分 $m=0$ 与 $m\neq 0$ 并对 $n$ 作 Poisson 求和（见[解析延拓与函数方程](../../number-theory/docs/02-analytic-continuation-functional-equation.md)），可以证明 $Z(\tau, s)$ 在 $s = 1$ 处有一个留数为 $\pi$ 的简单极点，且其 Laurent 展开的常数项由 $\eta(\tau)$ 精确给出——这就是著名的 **Kronecker 第一极限公式**：

$$\boxed{\;Z(\tau, s) = \frac{\pi}{s - 1} + 2\pi\left(\gamma - \ln 2 - \ln\!\left(\sqrt{y}\,\lvert\eta(\tau)\rvert^2\right)\right) + O(s - 1)\;}$$

其中 $\gamma \approx 0.57721566$ 是 Euler–Mascheroni 常数。

### 6.3 推导 Chowla–Selberg 公式与 $\eta(i) = \frac{\Gamma(1/4)}{2\pi^{3/4}}$

设 $K$ 是基本判别式为 $-D \lt 0$ 的虚二次域，类数为 $h$，单位数为 $w$，特征为 $\chi_{-D}(a) = \left(\frac{-D}{a}\right)$。把 $h$ 个理想类代表的 Kronecker 第一极限公式相加：

$$\zeta_K(s) = \frac{1}{w}\left(\frac{2}{\sqrt{D}}\right)^s \sum_{j=1}^h Z(\tau_j, s) = \frac{2\pi h}{w\sqrt{D}}\left[\frac{1}{s - 1} + 2\gamma - \ln(2\sqrt{D}) - \frac{2}{h}\sum_{j=1}^h \ln\!\left(\sqrt{y_j}\,\lvert\eta(\tau_j)\rvert^2\right) + O(s - 1)\right].$$

另一方面，由理想分解规律 $\zeta_K(s) = \zeta(s) L(s, \chi_{-D})$，在 $s = 1$ 处的常数项与留数之比为 $\gamma + \frac{L'(1, \chi_{-D})}{L(1, \chi_{-D})}$。利用奇本原特征 $L(s,\chi_{-D})$ 的函数方程（及 Hurwitz $\zeta$ 函数的 Lerch 公式 $\zeta'(0, a) = \ln\Gamma(a) - \frac{1}{2}\ln(2\pi)$ 和类数公式 $L(0, \chi_{-D}) = \frac{2h}{w}$）：

$$\frac{L'(1, \chi_{-D})}{L(1, \chi_{-D})} = \gamma + \ln(2\pi) - \frac{w}{2h}\sum_{a=1}^{D-1} \chi_{-D}(a)\ln\Gamma\!\left(\frac{a}{D}\right).$$

将两次展开的常数项/留数之比画等号，**$2\gamma$ 干净消去**！整理后两边指数化，即得辉煌的 **Chowla–Selberg 周期公式**：

$$\boxed{\;\prod_{j=1}^h \left(\sqrt{y_j}\,\lvert\eta(\tau_j)\rvert^2\right) = \left(4\pi\sqrt{D}\right)^{-h/2} \prod_{a=1}^{D-1} \Gamma\!\left(\frac{a}{D}\right)^{\frac{w}{4}\chi_{-D}(a)}\;}$$

**立刻代入 $D = 4$（$K = \mathbb{Q}(i)$，$h = 1$，$w = 4$，$\tau_1 = i$，$y_1 = 1$）验算！**

左端是 $\eta(i)^2$。右端是：

$$(4\pi\cdot 2)^{-1/2} \cdot \Gamma\!\left(\frac{1}{4}\right)^{1} \Gamma\!\left(\frac{3}{4}\right)^{-1} = \frac{1}{2\sqrt{2\pi}} \cdot \frac{\Gamma(1/4)}{\Gamma(3/4)}.$$

利用 Euler 余元公式 $\Gamma(1/4)\Gamma(3/4) = \frac{\pi}{\sin(\pi/4)} = \pi\sqrt{2}$，代换 $\frac{1}{\Gamma(3/4)} = \frac{\Gamma(1/4)}{\pi\sqrt{2}}$：

$$\eta(i)^2 = \frac{1}{2\sqrt{2\pi}} \cdot \frac{\Gamma(1/4)^2}{\pi\sqrt{2}} = \frac{\Gamma(1/4)^2}{4\pi^{3/2}} \implies \boxed{\;\eta(i) = \frac{\Gamma(1/4)}{2\pi^{3/4}}\;}$$

数值核对：$q = e^{-2\pi} \approx 0.00186744$，所以 $q^{1/24}(1 - q)\cdots \approx 0.769665 \times 0.998133 \approx 0.768225$；而 $\frac{\Gamma(1/4)}{2\pi^{3/4}} \approx \frac{3.625610}{2\times 2.359730} \approx 0.768225$，分毫不差！

### 6.4 与 CM 椭圆曲线周期和高斯范数 $\lVert z^j\rVert^2 = j!$ 的对齐

再回头算高斯曲线 $E_1\colon y^2 = x^3 - x$ 的真实复周期（椭圆积分）：作换元 $u = x^{-2}$ 并利用 Beta 函数 $B(1/4, 1/2) = \frac{\Gamma(1/4)\Gamma(1/2)}{\Gamma(3/4)}$，

$$\Omega_1 = \int_1^\infty \frac{\mathrm{d}x}{\sqrt{x^3 - x}} = \frac{1}{2}\int_0^1 u^{-3/4}(1-u)^{-1/2}\,\mathrm{d}u = \frac{\Gamma(1/4)\sqrt{\pi}}{2\Gamma(3/4)} = \frac{\Gamma(1/4)^2}{2\sqrt{2\pi}} = \pi\sqrt{2}\,\eta(i)^2.$$

这揭示了 Chowla–Selberg 公式的几何本质：对任意在 $\overline{\mathbb{Q}}$ 上定义、具有 $\mathcal{O}_K$ 复乘的椭圆曲线 $E$，其基本周期 $\Omega_E$ 直至一个非零代数数因子 $\overline{\mathbb{Q}}^\times$ 都等于 $\sqrt{\pi}$ 乘以同一组 $\Gamma(a/D)$ 的有理次幂！

而在解析/Bargmann–Fock 复平面模型里，带高斯权 $\frac{1}{\pi}e^{-\lvert z\rvert^2}\,\mathrm{d}A(z)$ 的单变量解析空间中，单项式 $z^j$ 彼此正交且范数平方恰好是 $\Gamma$ 函数的整数取值：

$$\lVert z^j\rVert^2 = \frac{1}{\pi}\int_{\mathbb{C}} \lvert z\rvert^{2j} e^{-\lvert z\rvert^2}\,\mathrm{d}A(z) = \frac{2\pi}{\pi}\int_0^\infty r^{2j+1} e^{-r^2}\,\mathrm{d}r = \int_0^\infty t^j e^{-t}\,\mathrm{d}t = \Gamma(j + 1) = j!.$$

当把这套高斯正交范数与 CM 周期的 $\Gamma$-因子积（以及形式群指数 $\exp_{\hat{E}}(z)$ 中的 $1/n!$）放在一起比较时，所有超越因子 $\pi$ 与 $\Gamma(a/D)$ 的幂次彼此精准对齐，这正是 [RH/GRH 证明导览](../../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md) 中 `formal-groups` 与 `cm` 模块之间互相咬合的算术骨架。

---

## 7. 小结

- 复椭圆曲线 $E(\mathbb{C}) \cong \mathbb{C}/\Lambda$ 的自同态环 $\operatorname{End}_{\mathbb{C}}(E)$ 严格大于 $\mathbb{Z}$ 时，必为某个虚二次域 $K$ 中的序 $\mathcal{O}$，称为复乘（CM）。典范例子是 $E_1\colon y^2=x^3-x$（$\mathbb{Z}[i]$）与 $E_2\colon y^2=x^3-1$（$\mathbb{Z}[\omega]$）。
- CM 曲线在 $K$ 的**惰性素数** $p$ 处发生超奇异约化并迫使 Frobenius 迹 $a_p = 0$；对 $E_1$ 与 $p\equiv 3\pmod 4$，这只需用 $\left(\frac{-1}{p}\right)=-1$ 对 $x$ 与 $-x$ 配对即可一行数出。
- 在无穷远点局部坐标 $t=-x/y$、$w=-1/y$ 下，Weierstrass 群律展开为整系数形式群 $F(t_1, t_2) \in \mathbb{Z}[a_1,\dots,a_6][[t_1,t_2]]$；其形式对数 $\log_{\hat{E}}(t)=\sum \frac{c_n}{n}t^n$ 与形式指数的分母受 $v_p(n)$ 与 $v_p(n!)=\frac{n-s_p(n)}{p-1}$ 控制。
- CM 点处的 $j(\tau)$ 是代数整数；归一化微分算子 $\theta = q\frac{\mathrm{d}}{\mathrm{d}q}$ 及其除法幂 $\theta^{[k]}$ 保持 $q$-展开系数整性。
- Kronecker 第一极限公式将 Epstein $\zeta$ 函数的常数项锁定为 $-\ln(\sqrt{y}\lvert\eta(\tau)\rvert^2)$；与 Dedekind $\zeta_K(s)=\zeta(s)L(s,\chi_{-D})$ 对比得到 Chowla–Selberg 周期公式，特例给出 $\eta(i)=\frac{\Gamma(1/4)}{2\pi^{3/4}}$ 与 $E_1$ 的周期 $\Omega_1 = \frac{\Gamma(1/4)^2}{2\sqrt{2\pi}}$。

---

## 自检问题

**1.** 对曲线 $E_2\colon y^2 = x^3 - 1$，验证 $\operatorname{End}_{\mathbb{C}}(E_2) \cong \mathbb{Z}[\omega]$（其中 $\omega = e^{2\pi i/3}$），并亲手算出 $E_2(\mathbb{F}_{11})$ 的点数与 $a_{11}(E_2)$，再算出 $E_2(\mathbb{F}_7)$ 的点数与 $a_7(E_2)$（说明 $7$ 在 $\mathbb{Q}(\omega)$ 中是否分裂）。

<details markdown="1"><summary>点击显示答案</summary>

首先，映射 $[\omega](x,y)=(\omega x,y)$ 满足 $(\omega x)^3 - 1 = x^3 - 1 = y^2$ 且固定无穷远点 $O$，故为 $E_2$ 的自同态。它满足 $[\omega]^2 + [\omega] + [1] = 0$（可在不变微分 $\varpi = \frac{\mathrm{d}x}{2y}$ 上核验：$[\omega]^*\varpi = \omega\varpi$，且 $\omega^2+\omega+1=0$，而特征 $0$ 下 $\operatorname{End}_{\mathbb{C}}(E_2)$ 忠实作用在一维全纯微分空间 $\mathbb{C}\varpi$ 上）。由于 $\mathbb{Z}[\omega]$ 是 $\mathbb{Q}(\omega)$ 的极大序，不存在严格包含它的虚二次序，故 $\operatorname{End}_{\mathbb{C}}(E_2) \cong \mathbb{Z}[\omega]$。

对于 $p = 11$：因为 $11 \equiv 2 \pmod 3$，$11$ 在 $\mathbb{Q}(\omega)$ 中惰性，且 $\gcd(3, 10) = 1$，所以 $x \mapsto x^3$ 是 $\mathbb{F}_{11}$ 上的双射。因此 $x^3 - 1$ 取遍 $\mathbb{F}_{11}$ 每个值恰好一次：$0$ 贡献 $1$ 点，$(11-1)/2 = 5$ 个非零平方各贡献 $2$ 点，其余 $5$ 个非平方贡献 $0$ 点；加上 $O$ 共 $1 + 1 + 10 = 12$ 点，故 $a_{11}(E_2) = 11 + 1 - 12 = 0$。

对于 $p = 7$：因为 $7 \equiv 1 \pmod 3$，$7$ 在 $\mathbb{Q}(\omega)$ 中分裂（$7 = (3+\omega)(3+\omega^2)$）。$\mathbb{F}_7$ 上的立方为 $0^3=0$，$1^3=2^3=4^3=1$，$3^3=5^3=6^3=6\equiv -1$。于是 $x^3-1$ 的取值为：

- $x=0$：$x^3-1 \equiv 6$（$7$ 的二次剩余为 $1,2,4$，故 $6$ 非平方，$0$ 点）；
- $x=1,2,4$：$x^3-1 = 0$（各 $1$ 点，共 $3$ 点）；
- $x=3,5,6$：$x^3-1 \equiv 5$（$5$ 非平方，$0$ 点）。

加上无穷远点 $O$，共 $\lvert E_2(\mathbb{F}_7)\rvert = 1 + 3 = 4$ 点，因此 $a_7(E_2) = 7 + 1 - 4 = 4$。

</details>

**2.** 在证明定理 3.2（惰性素数迫使 $a_p = 0$）时，为什么条件“$p \ge 5$”能从超奇异条件 $p \mid a_p$ 立即推出 $a_p = 0$？如果 $p = 2$ 或 $p = 3$ 呢？

<details markdown="1"><summary>点击显示答案</summary>

Hasse 界给出 $\lvert a_p\rvert \le 2\sqrt{p}$。要使 $p \mid a_p$ 强制推出 $a_p = 0$，只需满足 $2\sqrt{p} \lt p$，即两边平方 $4p \lt p^2 \iff p \gt 4$，对素数而言恰好就是 $p \ge 5$。

当 $p = 2$ 时，$2\sqrt{2} \approx 2.83 \gt 2$，所以满足 $2 \mid a_2$ 的 Hasse 允许值有 $a_2 \in \{-2, 0, 2\}$，超奇异曲线不一定有 $a_2 = 0$；当 $p = 3$ 时，$2\sqrt{3} \approx 3.46 \gt 3$，允许值有 $a_3 \in \{-3, 0, 3\}$，也不必自动为 $0$（例如 $y^2 = x^3 + x$ 在 $\mathbb{F}_3$ 上满足 $a_3 = 0$，而它在 $\mathbb{F}_3$ 的二次扭转 $y^2 = x^3 - x$ 也是 $a_3 = 0$；但一般超奇异曲线如 $y^2 = x^3 + x^2 + 1$ over $\mathbb{F}_3$ 等等需具体数点，一般定理在 $p=2,3$ 时只能保证 $p \mid a_p$）。

</details>

**3.** 利用 $w(t) = t^3 + a_1 tw + a_2 t^2 w + a_3 w^2 + a_4 t w^2 + a_6 w^3$，求 $E_2\colon y^2 = x^3 - 1$ 的形式群局部参数 $w(t)$ 展开到 $t^9$ 阶，并写出它的形式对数 $\log_{\hat{E}_2}(t)$ 的前三个非零项，验证系数满足 $c_n \in \mathbb{Z}$。

<details markdown="1"><summary>点击显示答案</summary>

对 $E_2\colon y^2 = x^3 - 1$，Weierstrass 系数为 $a_6 = -1$，其余全为 $0$。因此方程化为

$$w = t^3 - w^3.$$

逐阶迭代：

- $w = t^3 + O(t^9)$；
- 代入右端：$w = t^3 - (t^3 + O(t^9))^3 = t^3 - t^9 + O(t^{15})$。

所以到 $t^9$ 阶为 $w(t) = t^3 - t^9 + O(t^{15})$。

再求不变微分 $\varpi = \frac{1 - t w'(t)/w(t)}{-2}\,\mathrm{d}t = \frac{tw' - w}{2w}\,\mathrm{d}t$。对 $w = t^3 - w^3$ 求导并乘 $t$，得 $tw'(1 + 3w^2) = 3t^3 = 3(w + w^3)$，于是

$$(tw' - w)(1 + 3w^2) = 3w + 3w^3 - w - 3w^3 = 2w \implies \varpi = \frac{\mathrm{d}t}{1 + 3w^2}.$$

展开 $w^2 = (t^3 - t^9 + \cdots)^2 = t^6 - 2t^{12} + \cdots$，故

$$\frac{1}{1 + 3w^2} = 1 - 3w^2 + 9w^4 - \cdots = 1 - 3t^6 + 15t^{12} - \cdots.$$

逐项积分得 $\log_{\hat{E}_2}(t)$ 的前三个非零项：

$$\log_{\hat{E}_2}(t) = t - \frac{3}{7}t^7 + \frac{15}{13}t^{13} - \cdots.$$

这里 $c_1 = 1,\; c_7 = -3,\; c_{13} = 15$ 均为整数，且分母分别为 $1, 7, 13$，恰符合 $\sum_{n\ge 1} \frac{c_n}{n}t^n$ 的结构（还可以注意到 $p=7, 13$ 都是 $p \equiv 1 \pmod 3$ 的寻常素数，这与 Hasse 不变量有关！）。

</details>

**4.** 设 $p$ 为素数，计算 $v_p(n!)$ 在 $n = p^k - 1$ 处的精确值，并说明为何对任意正整数 $n$ 都有 $v_p(n) \le \frac{\ln n}{\ln p}$ 与 $v_p(n!) \lt \frac{n}{p-1}$。

<details markdown="1"><summary>点击显示答案</summary>

在 $p$ 进制下，$n = p^k - 1 = (p-1) + (p-1)p + \cdots + (p-1)p^{k-1}$，各位数字之和为 $s_p(n) = k(p-1)$。代入 Legendre 公式：

$$v_p\!\left((p^k - 1)!\right) = \frac{n - s_p(n)}{p - 1} = \frac{p^k - 1}{p - 1} - k = \sum_{j=0}^{k-1} p^j - k.$$

（例如 $p=2, k=3, n=7$：$v_2(7!) = 3+1 = 4$，而 $7 - 3 = 4$，完全一致。）

对于任意正整数 $n$：一方面，$p^{v_p(n)} \mid n$ 推出 $p^{v_p(n)} \le n$，取对数立得 $v_p(n) \le \frac{\ln n}{\ln p}$。另一方面，因为 $n \ge 1$ 在 $p$ 进制下至少有一位非零数字，故 $s_p(n) \ge 1 \gt 0$，于是

$$v_p(n!) = \frac{n - s_p(n)}{p - 1} \le \frac{n - 1}{p - 1} \lt \frac{n}{p - 1}.$$

</details>

**5.** 利用本节推出的 Chowla–Selberg 公式，在 $D = 3$（$K = \mathbb{Q}(\omega)$，$h = 1$，$w = 6$，$\tau_1 = \omega = e^{2\pi i/3}$）处完整计算 $\lvert\eta(\omega)\rvert$ 的 $\Gamma(1/3)$ 封闭表达式，并用 $q = e^{2\pi i\omega} = -e^{-\pi\sqrt{3}}$ 的首项做数量级核对。

<details markdown="1"><summary>点击显示答案</summary>

对 $D = 3$，有 $h = 1$，$w = 6$，$y_1 = \operatorname{Im}(\omega) = \frac{\sqrt{3}}{2}$，且特征取值为 $\chi_{-3}(1) = 1,\; \chi_{-3}(2) = -1$。代入 Chowla–Selberg 公式：

$$\sqrt{\frac{\sqrt{3}}{2}}\,\lvert\eta(\omega)\rvert^2 = \left(4\pi\sqrt{3}\right)^{-1/2} \left(\frac{\Gamma(1/3)}{\Gamma(2/3)}\right)^{6/4} = \frac{1}{2\sqrt{\pi}\cdot 3^{1/4}}\left(\frac{\Gamma(1/3)}{\Gamma(2/3)}\right)^{3/2}.$$

由 Euler 余元公式，$\Gamma(1/3)\Gamma(2/3) = \frac{\pi}{\sin(\pi/3)} = \frac{2\pi}{\sqrt{3}}$，从而 $\frac{\Gamma(1/3)}{\Gamma(2/3)} = \frac{\sqrt{3}\,\Gamma(1/3)^2}{2\pi}$。代入右端：

$$\left(\frac{\Gamma(1/3)}{\Gamma(2/3)}\right)^{3/2} = \frac{3^{3/4}\,\Gamma(1/3)^3}{2\sqrt{2}\,\pi^{3/2}}.$$

因此

$$\frac{3^{1/4}}{\sqrt{2}}\,\lvert\eta(\omega)\rvert^2 = \frac{3^{3/4}\,\Gamma(1/3)^3}{4\sqrt{2}\,\pi^2\cdot 3^{1/4}} = \frac{3^{1/2}\,\Gamma(1/3)^3}{4\sqrt{2}\,\pi^2}.$$

消去 $\sqrt{2}$ 并除以 $3^{1/4}$，得

$$\lvert\eta(\omega)\rvert^2 = \frac{3^{1/4}\,\Gamma(1/3)^3}{4\pi^2} \implies \lvert\eta(\omega)\rvert = \frac{3^{1/8}\,\Gamma(1/3)^{3/2}}{2\pi}.$$

数量级核对：$\lvert q\rvert = e^{-\pi\sqrt{3}} \approx e^{-5.4414} \approx 0.004333$，故 $\lvert q\rvert^{1/24} = e^{-\pi\sqrt{3}/24} \approx e^{-0.2267} \approx 0.7971$，且 $\lvert 1 - q\rvert = 1 + e^{-\pi\sqrt{3}} \approx 1.00433$，所以 $\lvert\eta(\omega)\rvert \approx 0.7971 \times 1.00433 \approx 0.8006$。另一边，$\Gamma(1/3) \approx 2.67894$，$\Gamma(1/3)^{3/2} \approx 4.3849$，$3^{1/8} \approx 1.1472$，故 $\frac{1.1472\times 4.3849}{2\times 3.1416} \approx \frac{5.0304}{6.2832} \approx 0.8006$，高度一致！

</details>

---

## 参考

- J. H. Silverman, *The Arithmetic of Elliptic Curves* (2nd ed., Springer GTM 106), Ch. III §9（自同态环）、Ch. IV §1–§4（形式群、形式对数与高度）、Ch. V §3（超奇异曲线与 $p=3\pmod 4$ 算例）。
- J. H. Silverman, *Advanced Topics in the Arithmetic of Elliptic Curves* (Springer GTM 151), Ch. II（复乘理论主定理与 $j(\tau)$ 代数整性）。
- D. A. Cox, *Primes of the Form $x^2 + ny^2$* (2nd ed., Wiley), §§10–11（虚二次序、类多项式与 $j(\tau)$）。
- S. Lang, *Elliptic Functions* (2nd ed., Springer GTM 112), Ch. 20 §4（Kronecker 第一极限公式与 Dedekind $\eta$）。
- H. Iwaniec & E. Kowalski, *Analytic Number Theory* (AMS Colloquium Vol. 53), §22.2（Epstein $\zeta$ 函数与 Chowla–Selberg 公式）。
