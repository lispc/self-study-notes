# 玻色弦：Polyakov 作用量、临界维数 $D=26$ 与引力子涌现

> **路线图位置**：弦论、共形场论与扭量几何 · 第三部分（弦论、D-膜与全息对偶）· 第 6 章
> **前置知识**：[第 1 章 二维共形场论](./01-two-dimensional-cft.md)、[广义相对论第 5 章（Einstein–Hilbert 作用量）](../../general-relativity/docs/05-einstein-equations-eh-action.md)、[数论第 2 章（$\zeta(-1)=-1/12$）](../../number-theory/docs/02-analytic-continuation-functional-equation.md)。
> **学习目标**：从 Nambu–Goto 推导经典等价的 **Polyakov 作用量**并掌握其三大对称性（Poincaré、微分同胚、Weyl）；完成开/闭弦模式展开与光锥量子化，**用两种完全独立的方法（零点能 $\zeta(-1)=-1/12$ 与 2D CFT 鬼场中心荷 $c_{bc}=-26$）锁定临界维数 $D = 26$**；读懂闭弦无质量谱里的**引力子 $G_{\mu\nu}$ + $B$-场 + 伸缩子 $\Phi$**，并见证弦论最震撼的奇迹——**世界面一圈 $\beta$-函数为零直接吐出爱因斯坦场方程 $R_{\mu\nu}=0$！**

---

## 1. 一句话总结

**把零维点粒子换成一维橡皮筋（弦），它的运动轨迹是一张二维世界面；仅要求这张世界面在量子层面保持最基本的局部缩放（Weyl）对称性，不仅用两种独立路径锁死时空维数 $D = 26$，而且在闭弦第一激发态中无条件“自动吐出”一个自旋为 $2$ 的无质量引力子，甚至连它的低能运动方程——爱因斯坦场方程——都只是世界面一圈 $\beta$-函数为零的推论！**

---

## 2. 从点粒子到 Polyakov 作用量

（本章及第三部分统一采用广相与 Polchinski 弦论标准洛伦兹号差 $\eta = \mathrm{diag}(-, +, +, \dots, +)$；弦长尺度 $\ell_s := \sqrt{\alpha'}$，弦张力 $T := \frac{1}{2\pi\alpha'}$。）

### 2.1 Nambu–Goto 作用量 vs Polyakov 作用量

零维点粒子的作用量是世界线固有长度 $-m\int\mathrm{d}\tau$；自然地，一维弦的 **Nambu–Goto 作用量**就是它扫过的二维**世界面固有面积**：

$$S_{\mathrm{NG}} = -T \int \mathrm{d}^2\sigma\,\sqrt{-\det\!\big(\partial_a X^\mu \partial_b X_\mu\big)} \qquad (\sigma^0 = \tau,\; \sigma^1 = \sigma).$$

平方根在量子化（路径积分）时极其棘手。于是引入一个无动能项的辅助世界面度规 $h_{ab}(\tau,\sigma)$，写下**Polyakov 作用量**：

$$\boxed{\;S_{\mathrm{P}}[X, h] = -\frac{1}{4\pi\alpha'} \int \mathrm{d}^2\sigma\,\sqrt{-h}\, h^{ab}\,\partial_a X^\mu \partial_b X_\mu.\;}$$

**经典等价性一行验证**：对 $h^{ab}$ 变分得代数运动方程（世界面能动张量 $T_{ab} = 0$！）：

$$T_{ab} := -\frac{4\pi}{\sqrt{-h}}\frac{\delta S_{\mathrm{P}}}{\delta h^{ab}} = \frac{1}{\alpha'}\left(\partial_a X\cdot\partial_b X - \frac{1}{2} h_{ab}\, h^{cd}\partial_c X\cdot\partial_d X\right) = 0!$$

这说明 $h_{ab}$ 处处正比于诱导度规 $\gamma_{ab} := \partial_a X\cdot\partial_b X$（$h_{ab} = f\cdot\gamma_{ab}$）；代回 $S_{\mathrm{P}}$ 后缩放因子 $f$ 自动抵消，原样还原 $S_{\mathrm{NG}}$！

### 2.2 三大对称性与共形规范

Polyakov 作用量同时拥有：
1. **时空全局 Poincaré 对称性**：$X^\mu \mapsto \Lambda^\mu{}_\nu X^\nu + a^\mu$（从世界面视角看只是 $D$ 个标量场的内部对称性！）；
2. **世界面微分同胚（Diff）**：$\sigma^a \mapsto \sigma'^a(\sigma)$（**$2$** 个局部规范参数）；
3. **Weyl 局部缩放不变性**：$h_{ab}(\sigma) \mapsto e^{2\omega(\sigma)} h_{ab}(\sigma)$，$X^\mu$ 不变（**$1$** 个局部规范参数！）。

（检验二维 Weyl 不变性：在 $d$ 维世界面里 $\sqrt{-h}\,h^{ab}$ 缩放 $e^{(d-2)\omega}$——**唯独在 $d = 2$ 时严格不变！**）

由于二维对称矩阵 $h_{ab}$ 恰好有 $\frac{2\cdot 3}{2} = \mathbf{3}$ 个独立分量，而 Diff + Weyl 恰好提供 **$2 + 1 = 3$** 个局部规范自由度，因此（在局部上）总能将度规完全固定成**平坦共形规范** $h_{ab} = \eta_{ab} = \mathrm{diag}(-1, +1)$！此时 $S_{\mathrm{P}}$ 瞬间退化为我们在[第 1 章](./01-two-dimensional-cft.md)算透的 **$D$ 个自由二维玻色子 CFT**，外加两个 **Virasoro 约束方程**：

$$T_{++} = (\partial_+ X)^2 = 0, \qquad T_{--} = (\partial_- X)^2 = 0 \qquad (\sigma^\pm := \tau \pm \sigma).$$

---

## 3. 模式展开、光锥量子化与双路锁死 $D = 26$

在平坦规范下，运动方程就是一维波动方程 $(\partial_\tau^2 - \partial_\sigma^2)X^\mu = 0$。

### 3.1 闭弦与开弦模式展开

- **闭弦（周期边界 $X^\mu(\tau, \sigma + 2\pi) = X^\mu(\tau, \sigma)$）**：裂成左行波与右行波之和，

$$X^\mu(\tau,\sigma) = x^\mu + \alpha' p^\mu \tau + i\sqrt{\frac{\alpha'}{2}} \sum_{n \ne 0} \frac{1}{n}\Big(\alpha_n^\mu e^{-in(\tau-\sigma)} + \tilde\alpha_n^\mu e^{-in(\tau+\sigma)}\big).$$

- **开弦（自由端点 Neumann 边界条件 $\partial_\sigma X^\mu\rvert_{\sigma=0,\pi} = 0$）**：左行波与右行波在端点反射合二为一，只有一套振荡模 $\alpha_n^\mu$（且注意动量系数为 $2\alpha' p^\mu$，因子差 $2$！）。

**正则量子化**：由 $[X^\mu(\sigma), P^\nu(\sigma')] = i\eta^{\mu\nu}\delta(\sigma-\sigma')$ 得到一套**谐振子代数**（满足 $(\alpha_n^\mu)^\dagger = \alpha_{-n}^\mu$）：

$$\boxed{\;[\alpha_m^\mu, \alpha_n^\nu] = m\,\eta^{\mu\nu}\,\delta_{m+n,0}, \qquad [\tilde\alpha_m^\mu, \tilde\alpha_n^\nu] = m\,\eta^{\mu\nu}\,\delta_{m+n,0}, \qquad [\alpha_m^\mu, \tilde\alpha_n^\nu] = 0.\;}$$

（**警报！** 由于 $\eta^{00} = -1$，类时激发态 $\alpha_{-1}^0\lvert 0\rangle$ 具有**负范数** $\langle 0\rvert\alpha_1^0\alpha_{-1}^0\lvert 0\rangle = -1 \lt 0$！物理态必须用 Virasoro 约束 $L_n\lvert\psi\rangle = 0$（$n \gt 0$）和 $(L_0 - a)\lvert\psi\rangle = 0$ 把这些“鬼态”彻底剔除。）

### 3.2 光锥量子化与路径一：$\zeta(-1) = -\frac{1}{12} \implies D = 26$

为了直接看到真正的物理希尔伯特空间（全正定、零负范数态！），采用**光锥规范**：定义 $X^\pm := \frac{1}{\sqrt{2}}(X^0 \pm X^{D-1})$，利用剩余共形自由度把类光时间钉死为 $X^+(\tau,\sigma) = x^+ + 2\alpha' p^+\tau$（开弦）。于是 Virasoro 约束直接解出 $X^-$，**真正独立的物理振子只有 $D - 2$ 个横向方向 $i = 1, \dots, D-2$**！

**算质量shell 与零点能 $a$**（开弦）：把 $L_0 = \alpha' p^2 + \sum_{i=1}^{D-2} \sum_{n=1}^\infty \alpha_{-n}^i \alpha_n^i$ 按正规序重排（注意 $\frac{1}{2}(\alpha_{-n}^i\alpha_n^i + \alpha_n^i\alpha_{-n}^i) = \alpha_{-n}^i\alpha_n^i + \frac{n}{2}$！）：

$$L_0 = \alpha' p^2 + N - a, \qquad \text{其中 } N := \sum_{n=1}^\infty \alpha_{-n}^i \alpha_n^i, \qquad -a := \frac{D - 2}{2} \sum_{n=1}^{\infty} n!$$

调用[数论第 2 章](../../number-theory/docs/02-analytic-continuation-functional-equation.md)的**黎曼 $\zeta$ 函数解析延拓值 $\zeta(-1) = -\frac{1}{12}$**（或用物理上严格等效的热核正则化减去边界发散项！）：

$$-a = \frac{D - 2}{2}\left(-\frac{1}{12}\right) = -\frac{D - 2}{24} \implies \boxed{\;a = \frac{D - 2}{24}!}$$

于是**开弦质量谱**为 $\alpha' M^2 = N - a = N - \frac{D - 2}{24}$！

**现在看第一激发态 $N = 1$**：它精确包含 $\alpha_{-1}^i \lvert 0; p\rangle$（$i = 1, \dots, D-2$），**只有 $D - 2$ 个极化态！** 根据 Wigner 的 Poincaré 群不可约表示分类：
- 一个**有质量**矢量必须有 $D - 1$ 个极化态（在静止系形成 $\mathrm{SO}(D-1)$ 矢量）；
- 只有**严格无质量 ($M^2 = 0$)** 的矢量才能只有 $D - 2$ 个横极化态（形成 $\mathrm{SO}(D-2)$ 矢量）！

因此 Lorentz 不变性**铁血强制** $N = 1$ 态必须满足 $M^2 = 0$：

$$\alpha' M^2 = 1 - \frac{D - 2}{24} = 0 \implies \frac{D - 2}{24} = 1 \implies \boxed{\;D = 26!}$$

（也可以在光锥规范里直接算 Lorentz 对易子 $[J^{i-}, J^{j-}]$——它严格等于 $0$ 当且仅当 **$D = 26$ 且 $a = 1$**！）

### 3.3 路径二：2D CFT 鬼场中心荷 $c_{bc} = -26 \implies D = 26$

在协变 BRST 量子化（[第 1 章](./01-two-dimensional-cft.md)）中，不需要破坏明显的 Lorentz 不变性，直接看总中心荷：
- $D$ 个世界面标量 $X^\mu$ 贡献 $c_{\mathrm{matter}} = D$；
- Faddeev–Popov 重参数化鬼场 $(b, c)$（权重 $(2, -1)$）贡献 $c_{bc} = -26$。

要使 Weyl 反常彻底消失（BRST 算符幂零 **$Q_B^2 = 0$**！），充要条件恰好同样是：

$$c_{\mathrm{tot}} = D - 26 = 0 \implies \boxed{\;D = 26!}$$

（两条截然不同的数学道路——黎曼 $\zeta(-1)=-1/12$ 与二维 CFT 鬼场中心荷——像钟表一样咬死在同一个神奇整数 **$26$** 上！）

---

## 4. 闭弦能谱：快子与引力子的必然涌现

回到闭弦（$D = 26$，$a = \tilde a = 1$）。它的物理质量与左右匹配条件（Level Matching，来自闭弦 $\sigma$ 方向无偏好点的平移不变性 $L_0 - \tilde L_0 = 0$！）为：

$$\boxed{\;\frac{\alpha'}{4}\, M^2 = N + \tilde N - 2, \qquad N = \tilde N!}$$

逐层读出闭弦的粒子动物园：

| 能级 $(N, \tilde N)$ | 质量平方 $M^2$ | 物理态构造 | $\mathrm{SO}(24)$ 分解与粒子身份 |
| --- | --- | --- | --- |
| $(0, 0)$ | **$-4/\alpha' \lt 0$** | $\lvert 0; p\rangle$ | 标量快子（**$M^2 \lt 0$ 真空不稳定！** 须第 7 章超弦消除） |
| **$(1, 1)$** | **$0$（严格无质量！）** | **$\zeta_{ij}\,\alpha_{-1}^i \tilde\alpha_{-1}^j \lvert 0; p\rangle$** | **$24\times 24$ 张量裂成三块（见下！）** |
| $(2, 2)$ | $+4/\alpha'$ | 四阶振荡态 | 巨大无穷多高自旋有质量态（Regge 轨迹 $J \le \alpha' M^2/2 + 2$！） |

**盯紧 $(1, 1)$ 无质量层！** 任意极化矩阵 $\zeta_{ij}$（$(D-2)\times(D-2)$ 维）按小群 $\mathrm{SO}(D-2) = \mathrm{SO}(24)$ 唯一分解成**三个不可约表示**：

$$\zeta_{ij} = \underbrace{\left(\frac{\zeta_{ij}+\zeta_{ji}}{2} - \frac{\delta_{ij}}{D-2}\zeta^k{}_k\right)}_{G_{\mu\nu}\text{：对称无迹（引力子！）}} \;+\; \underbrace{\frac{\zeta_{ij}-\zeta_{ji}}{2}}_{B_{\mu\nu}\text{：反对称 }2\text{-形式}} \;+\; \underbrace{\frac{\delta_{ij}}{D-2}\zeta^k{}_k}_{\Phi\text{：标量（伸缩子！）}}!$$

- **自旋 $2$ 无质量粒子 $G_{\mu\nu}$**：根据 Weinberg 软引力子定理，任何一致的自相互作用无质量自旋 $2$ 场**必然就是爱因斯坦引力子**！弦论原本是为了描述强核力发明的，却无法避免地**自动预言了引力**！
- **Kalb–Ramond 2-形式场 $B_{\mu\nu}$**：像电磁势 $A_\mu$ 耦合到点粒子世界线一样，$B_{\mu\nu}$ 天然通过 $\int_{\Sigma} B$ 耦合到弦的二维世界面！
- **伸缩子 $\Phi$（dilaton）**：通过世界面 Euler 示性数项 $\frac{1}{4\pi}\int\sqrt{h}\,\Phi\,R^{(2)} = \Phi\,\chi(\Sigma) = \Phi(2 - 2g)$ 耦合到弦的拓扑亏格！因此它的真空期望值直接**动态决定了弦的微扰耦合常数 $g_s = e^{\langle\Phi\rangle}$**！（弦论里根本没有可调的“自由无量纲耦合常数”，一切耦合都是动力学场的期望值！）

（顺带对比开弦：$(N=1)$ 态 $\alpha_{-1}^i\lvert 0;p\rangle$ 是无质量自旋 $1$ **光子/胶子**！**闭弦 = 引力，开弦 = 规范场！**）

---

## 5. 惊天奇迹：从世界面一圈 $\beta$-函数推出爱因斯坦场方程！

如果把一根闭弦放进一个**弯曲的时空背景** $(G_{\mu\nu}(X), B_{\mu\nu}(X), \Phi(X))$ 中运动，Polyakov 作用量推广为二维非线性 $\sigma$ 模型：

$$S = -\frac{1}{4\pi\alpha'}\int \mathrm{d}^2\sigma\,\sqrt{-h}\Big[\big(h^{ab}G_{\mu\nu}(X) + \varepsilon^{ab}B_{\mu\nu}(X)\big)\partial_a X^\mu\partial_b X^\nu + \alpha' R^{(2)}\Phi(X)\Big].$$

注意，从二维量子场论的角度看，弯曲度规 $G_{\mu\nu}(X)$ 不过是**无穷多个依赖于场 $X$ 的耦合常数**！为了让弦论保持量子一致性（**Weyl 缩放不变性不能在圈图修正下被破坏！**），所有耦合常数的 **重整化群 $\beta$-函数必须严格为零**！

在微扰论 $\alpha'$ 展开下算出**一圈 $\beta$-函数**（Callan–Friedan–Martinec–Perry，1985）：

$$\beta^G_{\mu\nu} = \alpha'\!\left(R_{\mu\nu} + 2\nabla_\mu\nabla_\nu\Phi - \frac{1}{4}H_{\mu\lambda\rho}H_\nu{}^{\lambda\rho}\right) + O(\alpha'^2) = 0,$$

$$\beta^B_{\mu\nu} = \alpha'\!\left(-\frac{1}{2}\nabla^\lambda H_{\lambda\mu\nu} + (\nabla^\lambda\Phi)H_{\lambda\mu\nu}\right) + O(\alpha'^2) = 0,$$

$$\beta^\Phi = \frac{D - 26}{6} + \alpha'\!\left(-\frac{1}{2}\nabla^2\Phi + (\nabla\Phi)^2 - \frac{1}{24}H_{\mu\nu\rho}H^{\mu\nu\rho}\right) + O(\alpha'^2) = 0,$$

其中 $H := \mathrm{d}B$ 是 $B$-场的 3-形式场强！

**凝视第一个方程！** 当常伸缩子 $\Phi = \text{const}$ 且 $H = 0$ 时，它**原样退化为真空爱因斯坦场方程**：

$$\boxed{\;R_{\mu\nu} = 0!}$$

而且它比广义相对论还要强：
1. 三条 $\beta=0$ 方程正好是一个 26 维**时空有效作用量** $S_{\mathrm{eff}} = \frac{1}{2\kappa_0^2}\int\mathrm{d}^{26}X\sqrt{-G}\,e^{-2\Phi}\big(R + 4(\nabla\Phi)^2 - \frac{1}{12}H^2\big)$（即带物质场的 Einstein–Hilbert 作用量！）的 Euler–Lagrange 方程！
2. 更高圈的 $O(\alpha'^2), O(\alpha'^4)$ 修正自动给出了量子引力对 Einstein 方程的**高曲率修正**（如 $R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma}$ 等）！
3. $\beta^\Phi = 0$ 的领头常数项再次给出 **$\frac{D - 26}{6} = 0 \implies D = 26$！**

---

## 小结

- **Polyakov 作用量**：消去平方根，拥有 Diff（$2$）+ Weyl（$1$）对称性，精确把二维度规固定为平坦 $D$ 玻色子 CFT + Virasoro 约束。
- **双路锁死 $D = 26$**：光锥零点能 $a = (D-2)/24$ 配无质量矢量要求 $a=1\implies D=26$；BRST 鬼场中心荷要求 $D + c_{bc} = D - 26 = 0 \implies D = 26$。
- **闭弦无质量谱**：$(N,\tilde N)=(1,1)$ 分解出引力子 $G_{\mu\nu}$ + $B_{\mu\nu}$ + 伸缩子 $\Phi$（动态决定 $g_s = e^{\langle\Phi\rangle}$）；$(0,0)$ 为需要超弦消除的快子。
- **涌现广义相对论**：二维世界面量子 Weyl 不变性（一圈 $\beta^G_{\mu\nu} = \beta^B_{\mu\nu} = \beta^\Phi = 0$）直接吐出含高阶 $\alpha'$ 修正的爱因斯坦场方程！

---

## 自检问题

1. **直接对 Polyakov 作用量 $S_{\mathrm{P}} = -\frac{1}{4\pi\alpha'}\int\mathrm{d}^2\sigma\sqrt{-h}\,h^{ab}\partial_a X\cdot\partial_b X$ 关于逆度规 $h^{ab}$ 求变分（利用 $\delta\sqrt{-h} = -\frac{1}{2}\sqrt{-h}\,h_{ab}\,\delta h^{ab}$），导出世界面能动张量 $T_{ab} = 0$ 并验证它的迹 $h^{ab} T_{ab} \equiv 0$！**

<details markdown="1">
<summary>点击显示答案</summary>

对 $h^{ab}$ 做变分（记住 $\delta\sqrt{-h} = -\frac{1}{2}\sqrt{-h}\,h_{ab}\delta h^{ab}$）：

$$\delta S_{\mathrm{P}} = -\frac{1}{4\pi\alpha'}\int\mathrm{d}^2\sigma\,\sqrt{-h}\left(\partial_a X\cdot\partial_b X - \frac{1}{2}h_{ab}\,h^{cd}\partial_c X\cdot\partial_d X\right)\delta h^{ab}.$$

因此世界面能动张量为：

$$T_{ab} := -\frac{4\pi}{\sqrt{-h}}\frac{\delta S_{\mathrm{P}}}{\delta h^{ab}} = \frac{1}{\alpha'}\left(\partial_a X\cdot\partial_b X - \frac{1}{2}h_{ab}\,h^{cd}\partial_c X\cdot\partial_d X\right) = 0.$$

**验证无迹性（Weyl 不变性的 Noether 恒等式！）**：用 $h^{ab}$ 缩并，注意二维世界面中 $h^{ab} h_{ab} = \delta^a_a = \mathbf{2}$：

$$h^{ab} T_{ab} = \frac{1}{\alpha'}\left(h^{ab}\partial_a X\cdot\partial_b X - \frac{1}{2}\cdot 2\cdot h^{cd}\partial_c X\cdot\partial_d X\right) \equiv 0!$$

（若把世界面推广到 3 维膜即 $p \ge 2$，则 $h^{ab}h_{ab} = p + 1 \ne 2$，Weyl 不变性彻底消失——这正是为什么高维膜没有弦论那样简单的 2D CFT 微扰量子化！）

</details>

2. **用 $T_{ab} = 0$ 代回 $S_{\mathrm{P}}$ 严格验证它与 Nambu–Goto 作用量 $S_{\mathrm{NG}} = -T\int\mathrm{d}^2\sigma\sqrt{-\det\gamma_{ab}}$（$\gamma_{ab} := \partial_a X\cdot\partial_b X$）经典等价。**

<details markdown="1">
<summary>点击显示答案</summary>

运动方程 $T_{ab} = 0$ 表明 $\gamma_{ab} = \frac{1}{2}(h^{cd}\gamma_{cd})\, h_{ab}$。对这个 $2\times 2$ 矩阵等式两边取负行列式（记 $f := \frac{1}{2}h^{cd}\gamma_{cd} \gt 0$）：

$$-\det(\gamma_{ab}) = f^2\,(-\det h_{ab}) \implies \sqrt{-\det\gamma_{ab}} = f\,\sqrt{-h} = \frac{1}{2}\sqrt{-h}\,h^{cd}\gamma_{cd}!$$

将 $\sqrt{-h}\,h^{ab}\partial_a X\cdot\partial_b X = 2\sqrt{-\det\gamma_{ab}}$ 代回 $S_{\mathrm{P}}$：

$$S_{\mathrm{P}} = -\frac{1}{4\pi\alpha'}\int\mathrm{d}^2\sigma\, 2\sqrt{-\det\gamma_{ab}} = -\frac{1}{2\pi\alpha'}\int\mathrm{d}^2\sigma\,\sqrt{-\det\gamma_{ab}} = S_{\mathrm{NG}}!$$

（因弦张力 $T = \frac{1}{2\pi\alpha'}$！）

</details>

3. **在 $D = 26$ 玻色闭弦中，计算无质量层 $(N,\tilde N)=(1,1)$ 与第一有质量层 $(N,\tilde N)=(2,2)$ 的物理态个数！**

<details markdown="1">
<summary>点击显示答案</summary>

横向自由度个数为 $d_\perp = D - 2 = 24$（小群 $\mathrm{SO}(24)$）。
1. **无质量层 $(N,\tilde N) = (1, 1)$**：左行只能选 $\alpha_{-1}^i\lvert 0\rangle$（$24$ 态），右行同样 $24$ 态，总态数为 $24 \times 24 = \mathbf{576}$ 态！
   逐块核对 $\mathrm{SO}(24)$ 分解：
   - 引力子 $G_{\mu\nu}$（对称无迹）：$\frac{24\cdot 25}{2} - 1 = 300 - 1 = \mathbf{299}$ 态；
   - $B_{\mu\nu}$（反对称）：$\frac{24\cdot 23}{2} = \mathbf{276}$ 态；
   - 伸缩子 $\Phi$（标量迹）：$\mathbf{1}$ 态；
   验算总和：$299 + 276 + 1 = \mathbf{576}$！

2. **第一有质量层 $(N,\tilde N) = (2, 2)$**：左行 $N = 2$ 可由 $\alpha_{-2}^i\lvert 0\rangle$（$24$ 态）或 $\alpha_{-1}^i\alpha_{-1}^j\lvert 0\rangle$（对称 $2$-张量，$\frac{24\cdot 25}{2} = 300$ 态）组成，共 $24 + 300 = \mathbf{324}$ 态！（它精确组装成一个 $\mathrm{SO}(25)$ 对称无迹 $2$-张量：$\frac{25\cdot 26}{2}-1 = 324$！）左右张量积总态数为 $324^2 = \mathbf{104\,976}$ 个有质量态！

</details>

4. **用弦理论的零模与微扰论解释：为什么说“在弦论里，不存在可调的自由耦合常数 $g_s$”？并检验为何亏格 $g$ 的闭弦费曼图携带权重 $g_s^{2g - 2}$！**

<details markdown="1">
<summary>点击显示答案</summary>

伸缩子耦合项（也称 Fradkin–Tseytlin 项）为：

$$S_\Phi = \frac{1}{4\pi}\int_\Sigma \mathrm{d}^2\sigma\,\sqrt{h}\, R^{(2)}\,\Phi(X).$$

当伸缩子取常背景期望值 $\Phi(X) = \Phi_0$ 时，由二维 **Gauss–Bonnet 定理**（[拓扑学第 6 章](../../topology/docs/06-characteristic-classes-chern-weil.md)）：

$$\frac{1}{4\pi}\int_\Sigma \mathrm{d}^2\sigma\,\sqrt{h}\, R^{(2)} = \chi(\Sigma) = 2 - 2g$$

（其中 $g$ 是闭弦世界面的亏格——球面树图 $g=0\Rightarrow\chi=2$；环面单圈 $g=1\Rightarrow\chi=0$；双洞环面二圈 $g=2\Rightarrow\chi=-2$！）。

在欧氏路径积分权重 $e^{-S_\Phi}$ 里，它精确贡献：

$$e^{-\Phi_0\,\chi(\Sigma)} = \big(e^{\Phi_0}\big)^{2g - 2} = g_s^{2g - 2}, \qquad g_s := e^{\langle\Phi\rangle}!$$

- 球面树图（4 点振幅）权重 $g_s^{-2}$（每插 1 个顶点再乘 $g_s$，即 $g_s^{n-2}$）；
- 环面单圈（4 点）权重 $g_s^0 \cdot g_s^4$（相对树图多出 $g_s^2$，精确对应一圈微扰！）；
- 由于 $\Phi_0$ 本身是无质量动力学场 $\Phi(X)$ 的真空期望值，所以 $g_s$ 是理论动力学选定的**解（真空）参数**，而不是人为写死在拉氏量里的外部常数！

</details>

5. **结合第 5 节的时空有效作用量 $S_{\mathrm{eff}} \propto \int\mathrm{d}^{D}X\sqrt{-G}\,e^{-2\Phi}\big(R + 4(\nabla\Phi)^2 - \frac{1}{12}H^2\big)$，验证如何通过共形度规重定义（从弦标架 String Frame 转到爱因斯坦标架 Einstein Frame）$G_{\mu\nu}^E = e^{-\frac{4}{D-2}\Phi} G_{\mu\nu}$ 把 $e^{-2\Phi}$ 消掉并还原标准爱因斯坦–希尔伯特作用量 $\int\sqrt{-G^E}\,R^E$！**

<details markdown="1">
<summary>点击显示答案</summary>

记 $G_{\mu\nu} = e^{2\omega} G_{\mu\nu}^E$（其中 $\omega := \frac{2}{D-2}\Phi$）。在 $D$ 维时空做 Weyl 缩放：
- 体积元：$\sqrt{-G} = e^{D\omega}\sqrt{-G^E}$；
- Ricci 标量：$R = e^{-2\omega}\big(R^E - 2(D-1)\nabla^2\omega - (D-1)(D-2)(\nabla\omega)^2\big)$！

将两者与 $e^{-2\Phi}$ 相乘，盯着领头项 $R^E$ 前面的指数：

$$e^{-2\Phi}\cdot e^{D\omega}\cdot e^{-2\omega} = \exp\!\big(-2\Phi + (D - 2)\omega\big) = \exp\!\big(-2\Phi + 2\Phi\big) = \mathbf{1}!$$

（**因子 $\omega = \frac{2}{D-2}\Phi$ 正是为精确消掉 $e^{-2\Phi}$ 而选的！** 验算伸缩子动能项：去掉全导数 $\nabla^2\omega$ 后，系数为 $4 - (D-1)(D-2)\cdot\frac{4}{(D-2)^2} = 4 - \frac{4(D-1)}{D-2} = -\frac{4}{D-2} \lt 0$，即正定物理标量动能项 $-\frac{4}{D-2}(\nabla\Phi)^2$！得到标准 Einstein 标架作用量 $\int\sqrt{-G^E}\big(R^E - \frac{4}{D-2}(\nabla\Phi)^2 - \frac{1}{12}e^{-\frac{8}{D-2}\Phi}H^2\big)$！）

</details>

---

## 参考

- D. Tong, *Lectures on String Theory*, arXiv:0908.0333, Ch. 1–4, 7（全网最清晰流畅、零废话的弦论入门讲义）。
- J. Polchinski, *String Theory*, Vol. 1, Cambridge University Press (1998), Ch. 1–4（弦论标准圣经）。
- B. Zwiebach, *A First Course in String Theory*, 2nd ed., Cambridge University Press (2009), Ch. 6–13（本科友好、步步手算光锥量子化与 $D=26$）。
