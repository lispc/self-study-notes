# 二维共形场论：Virasoro 代数、OPE、鬼场与模不变性

> **路线图位置**：弦论、共形场论与扭量几何 · 第一部分（共形场论与超对称桥梁）· 第 1 章
> **前置知识**：[QFT 第 4 阶段（量子化与路径积分）](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)、[数论第 7 章（模形式与 $\mathrm{SL}_2(\mathbb{Z})$）](../../number-theory/docs/07-modular-forms-and-modularity.md)、本科复变函数（留数定理与 Laurent 展开）。
> **学习目标**：理解为何唯独在二维 ($d=2$) 时共形对称性突然膨胀为无限维 Witt/Virasoro 代数；熟练使用径向有序、OPE 与 Wick 定理**亲手算出自由玻色子（$c=1$）与自由费米子（$c=1/2$）的 $T(z)T(w)$ OPE、Virasoro 中心扩张与顶点算符共形权 $h = \alpha' k^2/4$**；掌握 $bc$/$\beta\gamma$ 鬼场中心荷公式，**一举推出魔法数字 $c_{bc} = -26$ 与 $c_{\beta\gamma} = +11$**；并算出环面配分函数 $Z(\tau,\bar\tau) = (\mathrm{Im}\,\tau)^{-1/2}\lvert\eta(\tau)\rvert^{-2}$，亲自验证其 $\mathrm{SL}_2(\mathbb{Z})$ 模不变性。

---

## 1. 一句话总结

**在大于二维的时空里，共形对称群只是有限维的 $\mathrm{SO}(d,2)$；唯独在二维平面（弦的世界面！）上，每一个全纯函数都是共形变换，把对称代数爆裂成无穷维的 Virasoro 代数——它不仅用中心荷抵消 $c_{\mathrm{matter}} + c_{\mathrm{ghost}} = 0$ 直接锁死玻色弦 $D=26$ 与超弦 $D=10$，更通过环面模不变性把量子场论和[数论第 7 章](../../number-theory/docs/07-modular-forms-and-modularity.md)的模形式 $\eta(\tau)$ 紧紧焊在一起！**

---

## 2. 为何二维共形对称如此特殊？

欧氏空间 $\mathbb{R}^d$ 上的**共形变换**是保持角度不变（即把度规缩放为 $g'_{\mu\nu}(x') = \Omega^2(x) g_{\mu\nu}(x)$）的坐标变换。
- 当 **$d \ge 3$** 时，共形 Killing 方程是严重超定的，只有有限维解：平移、旋转、缩放与特殊共形变换，构成 $\mathrm{SO}(d+1, 1)$（洛伦兹下 $\mathrm{SO}(d,2)$），维数为 $\frac{(d+1)(d+2)}{2}$。
- 当 **$d = 2$** 时，引入复坐标 $z = x^1 + ix^2,\; \bar z = x^1 - ix^2$（度规 $\mathrm{d}s^2 = \mathrm{d}z\,\mathrm{d}\bar z$）。共形 Killing 方程竟然**退化为标准的 Cauchy–Riemann 方程**！因此**任何局部全纯变换 $z \mapsto f(z),\; \bar z \mapsto \bar f(\bar z)$** 都是共形变换！

考察无穷小全纯变换 $z \mapsto z + \varepsilon_n z^{n+1}$（$n \in \mathbb{Z}$），其生成元微分算符为 $\ell_n := -z^{n+1}\partial_z$（及反全纯副本 $\bar\ell_n := -\bar z^{n+1}\partial_{\bar z}$）。直接算对易子：

$$[\ell_m, \ell_n] = \big[-z^{m+1}\partial_z,\; -z^{n+1}\partial_z\big] = \big((n+1) - (m+1)\big) z^{m+n+1}\partial_z = (m - n)\,\ell_{m+n}!$$

这个无穷维 Lie 代数就是 **Witt 代数**！（其中仅 $n = -1, 0, +1$ 三个生成元 $L_{-1}=-\partial_z,\; L_0=-z\partial_z,\; L_1=-z^2\partial_z$ 在整个黎曼球面 $\mathbb{CP}^1$ 上全局光滑良定，生成 Möbius 群 $\mathrm{SL}(2,\mathbb{C})/\mathbb{Z}_2$！）

---

## 3. 径向有序、OPE 与 Virasoro 代数

### 3.1 从柱面到复平面与径向有序

闭合弦的世界面是欧氏柱面 $w = \tau + i\sigma$（$\sigma \sim \sigma + 2\pi$）。做指数共形映射 **$z = e^w = e^{\tau + i\sigma}$**：
- 过去无穷远 $\tau \to -\infty$ 缩成原点 **$z = 0$**；
- 等时切片 $\tau = \text{const}$ 变成以原点为圆心的**同心圆 $\lvert z\rvert = e^\tau$**；
- 时间排序 $\mathcal{T}$ 精确变成**径向排序（radial ordering）$\mathcal{R}$**：把半径更大的算符放在左边！

### 3.2 算符乘积展开（OPE）与自由玻色子 $c = 1$

在二维 CFT 里，两个局域算符靠得很近（$z \to w$）时，它们的乘积可以按奇异度展开成单点算符的线性组合，称为 **OPE（Operator Product Expansion）**：

$$\mathcal{R}\big\{\mathcal{O}_i(z)\mathcal{O}_j(w)\big\} \sim \sum_k \frac{C_{ij}^k}{(z - w)^{h_i + h_j - h_k}}\,\mathcal{O}_k(w),$$

其中“$\sim$”表示忽略所有 $z \to w$ 时有限正则的非奇异项！

**经典范例——自由玻色子（即弦的世界面坐标 $X(z, \bar z)$！）**
欧氏 Polyakov 作用量为 $S = \frac{1}{2\pi\alpha'}\int \mathrm{d}^2 z\,\partial X \bar\partial X$（单个标量场）。解二维 Green 方程 $\partial\bar\partial G(z,w) = -\pi\delta^{(2)}(z-w)$ 得**基本传播子**：

$$\langle X(z,\bar z)\, X(w,\bar w) \rangle = -\frac{\alpha'}{2}\ln\lvert z - w\rvert^2 \implies \langle \partial X(z)\, \partial X(w) \rangle = -\frac{\alpha'}{2}\,\frac{1}{(z - w)^2}!$$

（求导验算：$\partial_z\big(-\frac{\alpha'}{2}\ln(z-w)\big) = -\frac{\alpha'}{2(z-w)}$，再求 $\partial_w$ 弹出 $+\frac{1}{(z-w)^2}$！负号来自 $\partial_w\frac{1}{z-w} = +\frac{1}{(z-w)^2}$ 乘前面的负号，精确得 $-\frac{\alpha'}{2(z-w)^2}$！）

**正规序全纯能动张量**定义为 $T(z) := -\frac{1}{\alpha'}\colon\!\partial X(z)\partial X(z)\!\colon$！现在用 **Wick 定理**（两两收缩：双收缩 + 单收缩）**亲手完整算出 $T(z)T(w)$ 的 OPE**：

1. **双收缩**（$2$ 种配对方式）：

$$\left(-\frac{1}{\alpha'}\right)^2 \cdot 2 \cdot \left(-\frac{\alpha'}{2(z-w)^2}\right)^2 = \frac{1}{\alpha'^2}\cdot 2\cdot \frac{\alpha'^2}{4(z-w)^4} = \frac{1/2}{(z - w)^4}!$$

2. **单收缩**（$4$ 种配对方式）：

$$\left(-\frac{1}{\alpha'}\right)^2 \cdot 4 \cdot \left(-\frac{\alpha'}{2(z-w)^2}\right)\colon\!\partial X(z)\partial X(w)\!\colon = -\frac{2}{\alpha'}\,\frac{\colon\!\partial X(w)\partial X(w)\!\colon + (z-w)\colon\!\partial^2 X(w)\partial X(w)\!\colon}{(z-w)^2} = \frac{2T(w)}{(z-w)^2} + \frac{\partial T(w)}{z - w}!$$

合并两项，**分毫不差得到二维 CFT 最神圣的 OPE**：

$$\boxed{\;T(z)\, T(w) \;\sim\; \frac{c/2}{(z - w)^4} + \frac{2\,T(w)}{(z - w)^2} + \frac{\partial T(w)}{z - w},\;}$$

其中四阶极点系数直接读出自由玻色子的**中心荷（central charge） $c = 1$**！（若为 $D$ 个独立玻色子 $X^\mu$，因互不收缩，中心荷直接相加为 **$c = D$**！同理，单个自由 Majorana 费米子 $\psi(z)$ 满足 $\langle\psi(z)\psi(w)\rangle = \frac{1}{z-w}$，$T(z) = -\frac{1}{2}\colon\!\psi\partial\psi\!\colon$，双收缩系数少一半给出 **$c = \frac{1}{2}$**！）

### 3.3 从 $T(z)T(w)$ 导出 Virasoro 代数

对 $T(z)$ 作 Laurent 模式展开（指数 $-n-2$ 来自 $T(z)$ 共形权为 $2$）：

$$T(z) = \sum_{n=-\infty}^{\infty} \frac{L_n}{z^{n+2}} \iff L_n = \frac{1}{2\pi i}\oint_0 \mathrm{d}z\, z^{n+1} T(z).$$

两个等时圆周积分的径向对易子 $[L_m, L_n]$ 恰好等于“固定 $w$，让 $z$ 绕 $w$ 转一小圈”的留数积分！代入 $T(z)T(w)$ 的 OPE：

$$[L_m, L_n] = \frac{1}{2\pi i}\oint_0 \mathrm{d}w\, w^{n+1} \left[\frac{1}{2\pi i}\oint_w \mathrm{d}z\, z^{m+1} \left(\frac{c/2}{(z-w)^4} + \frac{2T(w)}{(z-w)^2} + \frac{\partial T(w)}{z-w}\right)\right].$$

**逐项算留数**（利用 $\mathrm{Res}_{z=w}\frac{f(z)}{(z-w)^{k+1}} = \frac{f^{(k)}(w)}{k!}$）：
- 第一项（$k=3$）：$\frac{c}{2}\cdot\frac{(m+1)m(m-1)}{6}\, w^{m-2} = \frac{c}{12}m(m^2-1) w^{m-2}$；乘 $w^{n+1}$ 得 $w^{m+n-1}$，绕 $0$ 积分吐出 **$\frac{c}{12}m(m^2-1)\delta_{m+n,0}$**！
- 第二项（$k=1$）：$2(m+1) w^m T(w)$；
- 第三项（$k=0$）：$w^{m+1}\partial T(w)$，乘 $w^{n+1}$ 分部积分变为 $-(m+n+2) w^{m+n+1} T(w)$！合并二、三项系数：$2(m+1)-(m+n+2) = m - n$！

于是诞生了统治二维 CFT 与弦论的 **Virasoro 代数**：

$$\boxed{\;[L_m, L_n] = (m - n)\,L_{m+n} + \frac{c}{12}\,m(m^2 - 1)\,\delta_{m+n,0}!}$$

（注意中心扩张项在 $m = -1, 0, +1$ 处自动为 $0$——**全局 Möbius 子代数 $\mathfrak{sl}(2,\mathbb{C})$ 永远无反常！** 量子反常只在无穷维高阶模上现身！）

---

## 4. 主算符、顶点算符与态-算符对应

如果一个局域算符 $\mathcal{O}(z, \bar z)$ 在共形变换 $z \mapsto w(z)$ 下严格按 $\mathcal{O}'(w,\bar w) = \left(\frac{\partial w}{\partial z}\right)^{-h}\left(\frac{\partial\bar w}{\partial\bar z}\right)^{-\bar h}\mathcal{O}(z,\bar z)$ 变换，称它为共形权 $(h, \bar h)$ 的**主算符（primary operator）**。等价地，它与 $T(z)$ 的 OPE 最多只有二阶极点：

$$T(z)\,\mathcal{O}(w) \sim \frac{h\,\mathcal{O}(w)}{(z - w)^2} + \frac{\partial\mathcal{O}(w)}{z - w}.$$

**弦论最重要的算例——快子顶点算符 $V_k(z, \bar z) := \colon\!e^{ik\cdot X(z,\bar z)}\!\colon$！**
用 Wick 定理计算 $T(z)\, V_k(w,\bar w)$（记住 $\partial X(z)$ 与 $e^{ik\cdot X(w)}$ 的一次收缩为 $ik\cdot\langle\partial X(z)X(w)\rangle = -\frac{i\alpha' k}{2(z-w)}$！）：
- **双收缩**（把两个 $\partial X$ 都收缩进指数里！）：

$$-\frac{1}{\alpha'} \cdot \left(-\frac{i\alpha' k}{2(z-w)}\right)^2 V_k(w) = -\frac{1}{\alpha'}\cdot\left(-\frac{\alpha'^2 k^2}{4(z-w)^2}\right) V_k(w) = \frac{\alpha' k^2 / 4}{(z - w)^2}\, V_k(w)!$$

- **单收缩**（$2$ 种方式）：$\frac{ik\cdot\partial X(w)}{z-w} V_k(w) = \frac{\partial V_k(w)}{z-w}$！

立刻读出闭弦顶点算符的共形权（在 $(-,+,\dots,+)$ 下 $k^2 = -M^2$！）：

$$\boxed{\;h = \bar h = \frac{\alpha' k^2}{4} = -\frac{\alpha' M^2}{4}!}$$

在弦论里，只有共形权 **$(h, \bar h) = (1, 1)$** 的主算符才能作为世界面面积积分 $\int\mathrm{d}^2 z\, V(z,\bar z)$ 的 Weyl 不变微扰！代入 $h = 1$：

$$-\frac{\alpha' M^2}{4} = 1 \implies M^2 = -\frac{4}{\alpha'}!$$

**闭弦快子的质量公式直接从 OPE 二阶极点掉了出来！**（同理，引力子顶点算符 $\zeta_{\mu\nu}\colon\partial X^\mu \bar\partial X^\nu e^{ik\cdot X}\colon$ 多了两个共形权 $1$ 的导数因子，要求 $1 + \frac{\alpha' k^2}{4} = 1 \implies$ **$k^2 = 0$（严格无质量引力子！）**！）

**态-算符对应（State–Operator Correspondence）**：由于 $z = e^{\tau + i\sigma}$ 把无限过去 $\tau = -\infty$ 压成原点 $z = 0$，每一个在原点插入的主算符 $\mathcal{O}(0)$ 都唯一对应 Hilbert 空间中的一个能量本征态 $\lvert\mathcal{O}\rangle := \lim_{z\to 0}\mathcal{O}(z)\lvert 0\rangle$，满足 **$L_0\lvert\mathcal{O}\rangle = h\lvert\mathcal{O}\rangle$** 且 **$L_n\lvert\mathcal{O}\rangle = 0$（$\forall n \gt 0$）**！反过来，每一个物理粒子态也都对应一个顶点算符！

---

## 5. $bc$-鬼场与魔法数字 $-26$、$+11$

在路径积分中固定 Polyakov 世界面度规 $h_{ab} = \eta_{ab}$ 时，Faddeev–Popov 行列式引入了一对反交换（**费米子**）鬼场 $b(z), c(z)$，作用量为 $S_{bc} = \frac{1}{2\pi}\int\mathrm{d}^2 z\, b\bar\partial c$，其中 $b$ 的共形权为 $\lambda$，$c$ 的共形权为 $1 - \lambda$（对于重参数化鬼场，$\lambda = 2$：$b_{zz}$ 是对称无迹 2-张量，$c^z$ 是无穷小坐标变换矢量场！）。

### 5.1 通用鬼场中心荷公式

基本传播子为 $b(z)c(w) \sim \frac{1}{z-w}$，$c(z)b(w) \sim \frac{\epsilon}{z-w}$（费米鬼场 $bc$ 取 $\epsilon = +1$；玻色超鬼场 $\beta\gamma$ 取 $\epsilon = -1$！）。能动张量为 $T(z) = -\lambda\colon b\partial c\colon + (1-\lambda)\colon (\partial b)c\colon$。

计算 $T(z)T(w)$ 的四阶极点（两对单导数与双导数收缩合并，并留心反交换符号）：

$$\boxed{\;c_{bc}(\lambda) = -2(6\lambda^2 - 6\lambda + 1) \quad (\text{费米 } bc), \qquad c_{\beta\gamma}(\lambda) = +2(6\lambda^2 - 6\lambda + 1) \quad (\text{玻色 } \beta\gamma).\;}$$

### 5.2 代入核验三个震撼数字！

| 场类型 | 统计性 | 共形权 $(\lambda, 1-\lambda)$ | 代入公式计算中心荷 | 物理角色 |
| --- | --- | --- | --- | --- |
| 单个自由 Majorana 费米子 | 费米 | $(1/2, 1/2)$ | $\frac{1}{2}\cdot(-2(\frac{3}{2}-3+1)) = \mathbf{+\frac{1}{2}}$ | 世界面超伴子 $\psi^\mu$ |
| 重参数化鬼场 $(b, c)$ | 费米 | $(2, -1)$ | $-2(24 - 12 + 1) = \mathbf{-26}$ | **锁死玻色弦 $D = 26$！** |
| 超共形鬼场 $(\beta, \gamma)$ | 玻色 | $(3/2, -1/2)$ | $+2(\frac{27}{2} - 9 + 1) = \mathbf{+11}$ | **总鬼场 $-26+11=-15$，锁死超弦 $D=10$！** |

**一秒锁定两大临界维数**：
- **玻色弦**：物质中心荷 $c_{\mathrm{matter}} = D$，要求 Weyl 反常相消 $c_{\mathrm{tot}} = D - 26 = 0 \implies$ **$D = 26$！**
- **超弦（RNS）**：每维含 $1$ 个玻色子 $X^\mu$（$c=1$）与 $1$ 个费米子 $\psi^\mu$（$c=1/2$），共 $c_{\mathrm{matter}} = \frac{3}{2}D$；要求 $\frac{3}{2}D - 26 + 11 = \frac{3}{2}D - 15 = 0 \implies$ **$D = 10$！**

---

## 6. 环面配分函数与模不变性（链接数论第 7 章！）

在弦论一圈（单环）计算中，世界面是一个复模参数为 $\tau = \tau_1 + i\tau_2 \in \mathbb{H}$ 的**环面 $T^2 = \mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$**！其配分函数定义为（扣除 Casimir 能量 $-c/24$）：

$$Z(\tau, \bar\tau) := \operatorname{Tr}\!\left(q^{L_0 - c/24}\,\bar q^{\bar L_0 - c/24}\right), \qquad q := e^{2\pi i \tau}.$$

**亲手算单个非紧致自由玻色子（$c = 1$）的配分函数！**
- **非零振荡模**（左行 $\alpha_{-n}$ 与右行 $\tilde\alpha_{-n}$，$n = 1, 2, \dots$）：每个模就是普通谐振子，求和 $\prod_{n=1}^\infty (1 - q^n)^{-1}$；乘上 Casimir 因子 $q^{-1/24}$，恰好拼出[数论第 7 章](../../number-theory/docs/07-modular-forms-and-modularity.md)里大名鼎鼎的 **Dedekind $\eta$ 函数**的倒数！

$$\eta(\tau) := q^{1/24} \prod_{n=1}^{\infty} (1 - q^n) \implies \text{振荡贡献} = \frac{1}{\lvert \eta(\tau) \rvert^2}!$$

- **零模动量积分**（连续动量 $p \in \mathbb{R}$，$L_0^{\mathrm{zero}} = \bar L_0^{\mathrm{zero}} = \frac{\alpha'}{4}p^2$）：

$$\int_{-\infty}^{\infty} \frac{\mathrm{d}p}{2\pi}\, \exp\!\left(-2\pi\tau_2 \cdot \frac{\alpha'}{2}p^2\right) \propto \frac{1}{\sqrt{\tau_2}}!$$

合在一起得到单玻色子环面配分函数：

$$\boxed{\;Z_X(\tau, \bar\tau) = \frac{1}{\sqrt{\tau_2}\,\lvert \eta(\tau)\rvert^2}!}$$

**验证 $\mathrm{SL}_2(\mathbb{Z})$ 模不变性！**（一个环面的两套等价周期基通过 $\tau \mapsto \frac{a\tau+b}{c\tau+d}$ 联系，物理上必须严格不变！）
1. **$T$ 变换 $\tau \mapsto \tau + 1$**：$\tau_2$ 不变，$q \mapsto q$，而 $\eta(\tau+1) = e^{i\pi/12}\eta(\tau)$，取模平方相位抵消！故 **$Z_X(\tau+1) = Z_X(\tau)$！**
2. **$S$ 变换 $\tau \mapsto -1/\tau$**：已知经典模变换律（来自 Poisson 求和！）：

$$\tau_2 \longmapsto \frac{\tau_2}{\lvert\tau\rvert^2}, \qquad \eta(-1/\tau) = \sqrt{-i\tau}\,\eta(\tau) \implies \lvert\eta(-1/\tau)\rvert^2 = \lvert\tau\rvert\,\lvert\eta(\tau)\rvert^2!$$

代回分母：$\sqrt{\tau_2/\lvert\tau\rvert^2} \cdot \lvert\tau\rvert\lvert\eta(\tau)\rvert^2 = \sqrt{\tau_2}\,\lvert\eta(\tau)\rvert^2$！**$\lvert\tau\rvert$ 奇迹般地精确抵消，$Z_X(-1/\tau) = Z_X(\tau)$！**

（在弦论里，正是这同一个 $\mathrm{SL}_2(\mathbb{Z})$ 模不变性把环面模参数积分区域从整个上半平面削减为**基本域 $\mathcal{F}$**（见[数论第 21 章](../../number-theory/docs/21-maass-forms-spectral-theory-trace-formula.md)），**彻底切掉了紫外区域 $\tau_2 \to 0$，一举消灭了量子引力微扰紫外发散！**）

---

## 小结

- **二维无穷维对称**：全纯映射保角，生成元满足 Witt 代数；量子化后由 $T(z)T(w)$ 四阶极点生出中心扩张 **Virasoro 代数** $[L_m, L_n]=(m-n)L_{m+n}+\frac{c}{12}m(m^2-1)\delta_{m+n,0}$。
- **核心数值**：自由玻色子 $c=1$、Majorana 费米子 $c=1/2$、重参数化鬼场 $c_{bc}=-26$（$\Rightarrow D=26$）、超共形鬼场 $c_{\beta\gamma}=+11$（$\Rightarrow D=10$）。
- **态-算符与质量壳**：顶点算符 $\colon e^{ik\cdot X}\colon$ 共形权 $h = \alpha' k^2/4$，要求 $(h,\bar h)=(1,1)$ 直接吐出弦论质壳条件。
- **模不变性**：环面配分函数 $Z_X = \tau_2^{-1/2}\lvert\eta(\tau)\rvert^{-2}$ 在 $\mathrm{SL}_2(\mathbb{Z})$ 下严格不变，既链接数论模形式，又导出弦论天然紫外有限性及 Cardy 黑洞熵公式。

---

## 自检问题

1. **直接用 Wick 定理计算单个自由 Majorana 费米子 $\psi(z)$（传播子 $\langle\psi(z)\psi(w)\rangle = \frac{1}{z-w}$，能动张量 $T(z) = -\frac{1}{2}\colon\!\psi(z)\partial\psi(z)\!\colon$，注意费米子反交换！）的 $T(z)T(w)$ 四阶极点，验证中心荷 $c = \frac{1}{2}$！**

<details markdown="1">
<summary>点击显示答案</summary>

首先算出含导数的传播子（注意对 $z, w$ 求导）：
- $\langle\partial\psi(z)\psi(w)\rangle = -\frac{1}{(z-w)^2}$；
- $\langle\psi(z)\partial\psi(w)\rangle = +\frac{1}{(z-w)^2}$；
- $\langle\partial\psi(z)\partial\psi(w)\rangle = -\frac{2}{(z-w)^3}$。

计算 $T(z)T(w) = \frac{1}{4}\colon\psi(z)\partial\psi(z)\colon\,\colon\psi(w)\partial\psi(w)\colon$ 的两种完全双收缩（小心反交换符号！）：
1. **$\psi(z)$ 配 $\psi(w)$、$\partial\psi(z)$ 配 $\partial\psi(w)$**：把 $\partial\psi(z)$ 跨过 $\psi(w)$ 需乘一个负号 $(-1)$！

$$(-1)\cdot\langle\psi(z)\psi(w)\rangle\langle\partial\psi(z)\partial\psi(w)\rangle = (-1)\cdot\frac{1}{z-w}\cdot\left(-\frac{2}{(z-w)^3}\right) = +\frac{2}{(z-w)^4}.$$

2. **$\psi(z)$ 配 $\partial\psi(w)$、$\partial\psi(z)$ 配 $\psi(w)$**：直接相邻收缩，无需跨过（符号 $+1$）！

$$(+1)\cdot\langle\partial\psi(z)\psi(w)\rangle\langle\psi(z)\partial\psi(w)\rangle = \left(-\frac{1}{(z-w)^2}\right)\left(+\frac{1}{(z-w)^2}\right) = -\frac{1}{(z-w)^4}.$$

两项相加再乘总系数 $\frac{1}{4}$：

$$\frac{1}{4}\left(\frac{2}{(z-w)^4} - \frac{1}{(z-w)^4}\right) = \frac{1/4}{(z-w)^4} = \frac{c/2}{(z-w)^4} \implies c = \frac{1}{2}!$$

</details>

2. **利用 Virasoro 代数验证：$\mathrm{SL}(2,\mathbb{C})$ 生成元 $\{L_{-1}, L_0, L_1\}$ 在任意中心荷 $c$ 下都不受中心扩张影响，且其对易关系同构于 $\mathfrak{sl}(2,\mathbb{C})$。**

<details markdown="1">
<summary>点击显示答案</summary>

查看中心扩张项 $\frac{c}{12}m(m^2 - 1)\delta_{m+n,0}$。把三个指标逐一代入多项式 $m(m^2 - 1) = (m-1)m(m+1)$：
- $m = -1$：$(-2)(-1)(0) = 0$；
- $m = 0$：$(-1)(0)(1) = 0$；
- $m = +1$：$(0)(1)(2) = 0$！

因此无论 $c$ 取何值，三个生成元严格闭合成有限维 Lie 代数：

$$[L_1, L_{-1}] = 2L_0, \qquad [L_0, L_1] = -L_1, \qquad [L_0, L_{-1}] = +L_{-1},$$

这恰是标准 $\mathfrak{sl}(2,\mathbb{C})$ 对易关系（对应 $L_0 \leftrightarrow H/2,\; L_{-1}\leftrightarrow E,\; L_1\leftrightarrow -F$）！

</details>

3. **检验对于 $(b, c)$ 费米鬼场，当 $\lambda = 1$（共形权 $(1, 0)$）和 $\lambda = \frac{1}{2}$（Dirac 复费米子！）时，公式 $c_{bc}(\lambda) = -2(6\lambda^2 - 6\lambda + 1)$ 各自给出多少中心荷？为什么 $\lambda = 1/2$ 时给出 $+1$ 而不是 $-1$？**

<details markdown="1">
<summary>点击显示答案</summary>

- **$\lambda = \frac{1}{2}$**：代入得 $c_{bc}(1/2) = -2\big(6\cdot\frac{1}{4} - 3 + 1\big) = -2\left(-\frac{1}{2}\right) = \mathbf{+1}$！这恰好是**一对**实 Majorana 费米子（即一个复 Dirac 费米子 $\psi = \frac{1}{\sqrt{2}}(b + ic)$）的中心荷 $\frac{1}{2} + \frac{1}{2} = 1$！（同时说明普通物质费米子就是 $\lambda=1/2$ 的特殊 $bc$ 系统！）
- **$\lambda = 1$**：代入得 $c_{bc}(1) = -2(6 - 6 + 1) = \mathbf{-2}$！（对应两个无质量反交换标量场的 symplectic fermion 系统。）
- **$\lambda = 2$**：代入得 $c_{bc}(2) = -2(24 - 12 + 1) = \mathbf{-26}$！（重参数化鬼场！）

（而且该公式关于 $\lambda \leftrightarrow 1-\lambda$ 完全对称，反映交换 $b, c$ 角色不改变中心荷！）

</details>

4. **用径向有序的 Virasoro 关系证明：若 $\lvert h\rangle$ 是最高权主态（$L_0\lvert h\rangle = h\lvert h\rangle$，$L_n\lvert h\rangle = 0$ 对所有 $n\gt 0$），在幺正 CFT（$L_n^\dagger = L_{-n}$）中必有 $h \ge 0$ 与 $c \ge 0$！**

<details markdown="1">
<summary>点击显示答案</summary>

1. **证 $h \ge 0$**：考察一阶后代态 $L_{-1}\lvert h\rangle$ 的模平方（假设 $\langle h\vert h\rangle = 1$）：

$$0 \le \lVert L_{-1}\lvert h\rangle \rVert^2 = \langle h\rvert L_1 L_{-1}\lvert h\rangle = \langle h\rvert [L_1, L_{-1}]\lvert h\rangle = \langle h\rvert 2L_0\lvert h\rangle = 2h \implies h \ge 0!$$

（$h = 0 \iff L_{-1}\lvert h\rangle = 0$，恰对应 $\mathrm{SL}(2,\mathbb{C})$-不变真空 $\lvert 0\rangle$！）

2. **证 $c \ge 0$**：把 $L_{-n}$ 作用在真空 $\lvert 0\rangle$（$h = 0$，$L_n\lvert 0\rangle = 0$ 对一切 $n \ge -1$）上，取 $n \ge 2$：

$$0 \le \lVert L_{-n}\lvert 0\rangle \rVert^2 = \langle 0\rvert [L_n, L_{-n}]\lvert 0\rangle = \langle 0\rvert \left(2nL_0 + \frac{c}{12}n(n^2-1)\right)\lvert 0\rangle = \frac{c}{12}n(n^2 - 1)!$$

因 $n \ge 2$ 时 $n(n^2 - 1) \gt 0$，故必有 **$c \ge 0$**！（这同时解释了为什么 $c_{bc} = -26 \lt 0$ 的鬼场必然包含**负范数态**，是非幺正的，必须在 BRST 商空间里彻底消掉！）

</details>

5. **由环面模不变性推出著名的 Cardy 黑洞熵公式（预热[第 9 章](./09-calabi-yau-compactification-ads-cft.md) Strominger–Vafa 计算！）：对中心荷为 $c$ 的幺正 2D CFT，证明高温极限（$\beta = 2\pi\tau_2 \to 0^+$）配分函数满足 $\ln Z(\beta) \sim \frac{\pi^2 c}{3\beta}$，再做 Legendre 变换导出高能态密度熵 $S(L_0) \sim 2\pi\sqrt{\frac{c}{6} L_0}$！**

<details markdown="1">
<summary>点击显示答案</summary>

取纯虚模参数 $\tau = i\tau_2$，记逆温度 $\beta := 2\pi\tau_2$（只看全纯手性一侧：$Z(\beta) = \operatorname{Tr} e^{-\beta(L_0 - c/24)}$）。

**第一步（模 $S$-变换化高温为低温！）**：由模不变性 $Z(\tau) = Z(-1/\tau)$，高温极限 $\tau_2 \to 0^+$ 等价于**低温极限 $\tilde\tau_2 := 1/\tau_2 = \frac{2\pi}{\beta} \to +\infty$**！在低温极限里，只有基态能量 $L_0 = 0$（Casimir 能 $-c/24$）主导：

$$Z(\beta) = Z\!\left(\frac{4\pi^2}{\beta}\right) = \operatorname{Tr} e^{-\frac{4\pi^2}{\beta}(L_0 - c/24)} \;\sim\; e^{+\frac{4\pi^2}{\beta}\cdot\frac{c}{24}} = \exp\!\left(\frac{\pi^2 c}{6\beta}\right)!$$

（双侧手性之和即 $\frac{\pi^2 c}{3\beta}$；这里精确保留单侧手性 $\ln Z(\beta) \sim \frac{\pi^2 c}{6\beta}$。）

**第二步（Legendre 变换 / 鞍点求熵）**：由 $L_0 = -\frac{\partial\ln Z}{\partial\beta} \approx \frac{\pi^2 c}{6\beta^2}$，反解出鞍点逆温度：

$$\beta_* = \pi\sqrt{\frac{c}{6 L_0}}.$$

代入热力学熵 $S = \ln Z(\beta_*) + \beta_* L_0$：

$$S(L_0) \sim \frac{\pi^2 c}{6\beta_*} + \beta_* L_0 = 2\beta_* L_0 = 2\pi\sqrt{\frac{c}{6}\, L_0}!$$

（代入 Strominger–Vafa 的 $c = 6Q_1Q_5,\; L_0 = n$，一秒吐出 $S = 2\pi\sqrt{Q_1Q_5 n}$！）

</details>

---

## 参考

- P. Di Francesco, P. Mathieu & D. Sénéchal, *Conformal Field Theory*, Springer (1997), Ch. 5–6, 10（二维 CFT “黄宝书”）。
- R. Blumenhagen & E. Plauschinn, *Introduction to Conformal Field Theory*, Springer LNP 779 (2009), Ch. 2–4（精简可读、极适合自学）。
- J. Polchinski, *String Theory*, Vol. 1, Cambridge University Press (1998), Ch. 2（OPE、鬼场与弦论无缝对接）。
