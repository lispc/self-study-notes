# 高维旋量、Clifford 代数、超对称与 BPS 态

> **路线图位置**：弦论、共形场论与扭量几何 · 第一部分（共形场论与超对称桥梁）· 第 2 章
> **前置知识**：[QFT 第 3 阶段（Dirac 方程）](../../qft-sm/docs/stage-03-relativistic-qm/01-klein-gordon-and-dirac.md)、[QFT 第 7 阶段（$\mathcal{N}=4$ SYM）](../../qft-sm/docs/stage-07-amplitudes/02-n4-sym-hydrogen-atom.md)、[抽象代数第 6 章（群表示论）](../../abstract-algebra/docs/06-group-representations.md)。
> **学习目标**：掌握任意时空维数 $D$ 中的 Clifford 代数与旋量分类（**Bott 周期模 8**），亲眼验证为何 **$D = 10$（与 $D=2$）是唯一存在 Majorana–Weyl 旋量并使壳上玻色/费米自由度精确相等为 $8 = 8$ 的高维时空**；掌握 4D $\mathcal{N}=1$ 超 Poincaré 代数、能量非负与 $\operatorname{Tr}(-1)^F = 0$ 定理、Grassmann 超空间与手性超场；掌握中心荷与 **BPS 界 $M \ge \lvert Z\rvert$**（理解为何 BPS 态受到量子保护、支撑 D-膜稳定性与黑洞熵计数）。

---

## 1. 一句话总结

**超对称（SUSY）是绕过 Coleman–Mandula 定理的唯一非平凡时空–内部混合对称性，它把玻色子与费米子配成一对；而在任意维时空中，Clifford 代数的模 8 周期律精准地让 $D = 10$ 成为拥有最瘦身 Majorana–Weyl 旋量（$8$ 个壳上自由度 = 矢量场 $10 - 2 = 8$！）的天选之维，并通过 BPS 界 $M \ge \lvert Z\rvert$ 赋予 D-膜与极值黑洞抵御一切量子涨落的铁甲护盾！**

---

## 2. 任意维 Clifford 代数与 Bott 周期模 8

（本章默认采用弦论与广相统一的洛伦兹号差 $\eta = \mathrm{diag}(-, +, +, \dots, +)$；涉及 4D 旋量螺旋度对接时会在相应章节显式注明。）

在 $D$ 维 Minkowski 时空中，**Clifford 代数**由 $D$ 个矩阵 $\Gamma^\mu$（$\mu = 0, 1, \dots, D-1$）生成，满足反对易关系：

$$\{\Gamma^\mu, \Gamma^\nu\} = 2\,\eta^{\mu\nu}\,\mathbf{I}.$$

（在 $(-,+,\dots,+)$ 下，$(\Gamma^0)^2 = -\mathbf{I}$ 为反厄米矩阵，而所有空间分量 $(\Gamma^i)^2 = +\mathbf{I}$ 为厄米矩阵。）

### 2.1 构造 Dirac 与 Weyl 旋量（维数 $2^{\lfloor D/2\rfloor}$）

对偶数维 $D = 2k$，把 $2k$ 个 $\Gamma$ 矩阵两两配对成 $k$ 对**费米升降算符**：

$$\Gamma_a^{\pm} := \frac{1}{2}\big(\Gamma^{2a} \pm \Gamma^{2a+1}\big) \quad (a = 1, \dots, k-1), \qquad \Gamma_0^{\pm} := \frac{1}{2}\big(\pm \Gamma^0 + \Gamma^1\big).$$

直接检验 $\{\Gamma_a^+, \Gamma_b^-\} = \delta_{ab}$ 且 $\{\Gamma_a^\pm, \Gamma_b^\pm\} = 0$！它们在“空真空” $\lvert -\cdots -\rangle$ 上作用，生成 $2^k$ 维的不可约 **Dirac 旋量**表示（奇数维 $D = 2k+1$ 只需补上 $\Gamma_*$，维数仍为 $2^k$）。

在偶数维 $D = 2k$ 里，定义**手性算符（chirality matrix）**：

$$\Gamma_* := (-i)^{k-1}\,\Gamma^0 \Gamma^1 \cdots \Gamma^{2k-1}, \qquad (\Gamma_*)^2 = +\mathbf{I}, \qquad \{\Gamma_*, \Gamma^\mu\} = 0.$$

因为 $\Gamma_*$ 与一切 Lorentz 生成元 $\Sigma^{\mu\nu} = \frac{i}{4}[\Gamma^\mu, \Gamma^\nu]$ **严格对易**，所以 Dirac 旋量可 Lorentz-不变地拆成两个 $2^{k-1}$ 维的 **Weyl（手性）旋量** $S_+ \oplus S_-$（分别对应 $\Gamma_* = \pm 1$）！

### 2.2 Majorana（实性）条件与 Bott 周期表

什么时候还可以给旋量同时施加**洛伦兹不变的实性（Majorana）条件** $\psi^* = B\psi$？这取决于在洛伦兹号差 $(1, D-1)$ 下矩阵 $\Gamma^\mu$ 能否全部取为实数（或纯虚数），其结果**严格只依赖 $(D - 2) \bmod 8$**（著名 Bott 周期性！）：

| $D \bmod 8$ | 代表维数 | Weyl？ | Majorana？ | Majorana–Weyl (MW)？ | 最小旋量实分量数 |
| --- | --- | --- | --- | --- | --- |
| $0$ | $8$ | 是 | 是 | 否（共轭翻手性！） | $16$ |
| $1$ | $9$ | 否 | 是 | 否 | $16$ |
| **$2$** | **$2, 10$** | **是** | **是** | **是！（双倍瘦身！）** | **$1$ ($D=2$), $16$ ($D=10$)** |
| $3$ | $3, 11$ | 否 | 是 | 否 | $2$ ($D=3$), $32$ ($D=11$) |
| $4$ | $4$ | 是 | 是 | 否（共轭翻手性！） | $4$ |
| $5, 6, 7$ | $5, 6, 7$ | 仅 $D=6$ | 否（可 symplectic-Majorana） | 否 | $8$ ($D=6$) |

**盯着 $D = 10$ 那一行看！**
- 10 维 Dirac 旋量有 $2^5 = 32$ 个复分量 = **$64$ 个实分量**；
- 施加 **Weyl** 条件砍一半 $\to 32$ 个实分量；
- 施加 **Majorana** 条件再砍一半 $\to$ **$16$ 个实分量**；
- 代入无质量 Dirac 方程 $\slashed{p}\psi = 0$（**壳上自由度**）再砍一半 $\to$ **$8$ 个实物理自由度！**

对比 10 维无质量矢量场（规范场 $A_\mu$）：$D - 2 = 10 - 2 = \mathbf{8}$ 个横极化态！**$8 = 8$ 精确相等！**（而且检验 $D = 4$：最小旋量 $4$ 个实分量 $\to$ 壳上 $2$ 个自由度，匹配光子 $4-2=2$；$D = 6$：最小 $8$ 个 $\to$ 壳上 $4$ 个，匹配 $6-2=4$；$D = 10$：最小 $16$ 个 $\to$ 壳上 $8$ 个，匹配 $10-2=8$；**而 $D = 11$ 只有 $32$ 分量 Majorana 旋量，壳上 $16$ 分量，没有 11 维规范理论的超对称多重态——它却恰好与 11 维超引力（引力子 $44$ + 三形式 $84 = 128$ = 壳上 gravitino $128$！）精准匹配！**）

---

## 3. 超 Poincaré 代数、能量非负与 $\operatorname{Tr}(-1)^F = 0$

Coleman–Mandula 定理（1967）曾经断言：任何四维有质量隙的交互量子场论，其 $S$-矩阵的李代数对称性只能是 Poincaré 代数与内部李代数的**平凡直积**。**Haag–Łopuszański–Sohnius 定理（1975）**指出该定理的唯一漏洞——它只允许了普通对易子，只要放进**反对易子（$\mathbb{Z}_2$-分次 Lie 超代数）**，就唯一允许加入**旋量超荷 $Q_\alpha^I$**！

### 3.1 四维 $\mathcal{N}=1$ 超代数与两大基石定理

在 4D $\mathcal{N}=1$ 中，只有一个左手 Weyl 超荷 $Q_\alpha$（及其共轭右手 $\bar Q_{\dot\alpha} = (Q_\alpha)^\dagger$），满足：

$$\boxed{\;\{Q_\alpha, \bar Q_{\dot\alpha}\} = 2\,\sigma^\mu_{\alpha\dot\alpha}\, P_\mu, \qquad \{Q_\alpha, Q_\beta\} = \{\bar Q_{\dot\alpha}, \bar Q_{\dot\beta}\} = 0, \qquad [P_\mu, Q_\alpha] = 0,\;}$$

其中 $\sigma^\mu = (1, \vec{\sigma})$（此处为使能量正定显式清晰，取 $\sigma^0 = +\mathbf{I}$ 且 $P^0 = H$）。

**定理 1（能量非负与真空判据）**：把 $\alpha = \dot\alpha$ 取迹并求和（因为 $\operatorname{Tr}(\sigma^0) = 2$ 且 $\operatorname{Tr}(\sigma^i) = 0$！）：

$$\sum_{\alpha=1}^2 \big(Q_\alpha Q_\alpha^\dagger + Q_\alpha^\dagger Q_\alpha\big) = 4 H \implies \boxed{\;H = \frac{1}{4}\sum_{\alpha=1}^2 \big(\{Q_\alpha, Q_\alpha^\dagger\}\big) \ge 0!\;}$$

对任意态 $\lvert\psi\rangle$，期望值 $\langle\psi\rvert H\lvert\psi\rangle = \frac{1}{4}\sum_\alpha\big(\lVert Q_\alpha\lvert\psi\rangle\rVert^2 + \lVert Q_\alpha^\dagger\lvert\psi\rangle\rVert^2\big) \ge 0$！由此立得超对称自发破缺的黄金判据：**真空能量 $E_0 = 0 \iff Q_\alpha\lvert 0\rangle = \bar Q_{\dot\alpha}\lvert 0\rangle = 0$（超对称未破缺）**！

**定理 2（玻色与费米态数目严格相等！）**：定义费米数算符 $(-1)^F$（玻色态取 $+1$，费米态取 $-1$，故 $\{(-1)^F, Q_\alpha\} = 0$）。在任意固定正能量 $E \gt 0$ 的有限维子空间 $\mathcal{H}_E$ 上，利用迹的循环性：

$$\operatorname{Tr}_{\mathcal{H}_E}\!\big[(-1)^F \{Q_\alpha, Q_\alpha^\dagger\}\big] = \operatorname{Tr}\!\big[(-1)^F Q_\alpha Q_\alpha^\dagger + (-1)^F Q_\alpha^\dagger Q_\alpha\big] = \operatorname{Tr}\!\big[(-1)^F Q_\alpha Q_\alpha^\dagger - Q_\alpha (-1)^F Q_\alpha^\dagger\big] = 0!$$

另一方面，左边恰好等于 $4E \operatorname{Tr}_{\mathcal{H}_E}(-1)^F$（对求和后的迹）！由于 $E \gt 0$，必有：

$$\boxed{\;\operatorname{Tr}_{\mathcal{H}_E}(-1)^F = n_B(E) - n_F(E) = 0 \implies n_B(E) = n_F(E)!}$$

（这就是为什么每一代标准模型粒子在 SUSY 里都有超伴子，也解释了为何 **Witten 指标 $\operatorname{Tr}(-1)^F$** 只接收零能基态的贡献，是绝佳的拓扑不变量！）

---

## 4. Grassmann 变量、超空间与手性超场

为了像写普通场论一样明显保持超对称，Salam–Strathdee（1974）引入了**超空间（superspace）**：在普通时空坐标 $x^\mu$ 外加上两对**反交换 Grassmann 坐标** $\theta_\alpha, \bar\theta_{\dot\alpha}$（$\{\theta_\alpha, \theta_\beta\} = 0$，特别地 $\theta_1^2 = \theta_2^2 = 0$！）。

### 4.1 Berezin 积分与泰勒展开截断

Grassmann 变量的幂级数在二阶自动**精确截断**！对于单变量 $\theta$，定义 **Berezin 积分**（等同于求导！）：

$$\int \mathrm{d}\theta\, 1 = 0, \qquad \int \mathrm{d}\theta\, \theta = 1, \qquad \int \mathrm{d}^2\theta\, \theta^2 = 1, \qquad \int \mathrm{d}^4\theta\, \theta^2\bar\theta^2 = 1.$$

### 4.2 手性超场与 Wess–Zumino 模型

一个最基本的 4D $\mathcal{N}=1$ **手性超场（chiral superfield）** $\Phi$ 满足协变约束 $\bar D_{\dot\alpha}\Phi = 0$。在手性坐标 $y^\mu = x^\mu + i\theta\sigma^\mu\bar\theta$ 下，它精确展开成只有**三项**的有限多项式：

$$\Phi(y, \theta) = \phi(y) + \sqrt{2}\,\theta\psi(y) + \theta^2 F(y),$$

包含一个复标量 $\phi$（$2$ 个实自由度）、一个左手 Weyl 费米子 $\psi$（壳上 $2$ 个自由度）和一个无动能项的**辅助复标量场 $F$**（用来在壳外也保持 $4 = 4$ 自由度相等！）。

**最简相互作用超对称场论——Wess–Zumino 拉氏量**：

$$\boxed{\;\mathcal{L}_{\mathrm{WZ}} = \int \mathrm{d}^4\theta\;\Phi^\dagger \Phi \;+\; \left(\int \mathrm{d}^2\theta\; W(\Phi) + \text{h.c.}\right).\;}$$

第一项（**Kähler 势 $K(\Phi^\dagger,\Phi) = \Phi^\dagger\Phi$**）直接吐出 $\lvert\partial_\mu\phi\rvert^2 + i\bar\psi\bar\sigma^\mu\partial_\mu\psi + \lvert F\rvert^2$！
第二项（**全纯超势 $W(\Phi) = \frac{1}{2}m\Phi^2 + \frac{1}{3}g\Phi^3$**）消去辅助场 $F = -\big(\frac{\partial W}{\partial\phi}\big)^*$ 后吐出标量势 $V(\phi) = \left\lvert\frac{\partial W}{\partial\phi}\right\rvert^2 \ge 0$ 与 Yukawa 耦合！

**超对称的两大奇迹**：
1. **费曼图二次发散精准抵消**（标量质量环里玻色子与费米子贡献一正一负，完美解决层次问题直觉）；
2. **Seiberg 全纯性 / 非重整化定理**：超势 $W(\Phi)$ 在微扰论**任意高圈**下绝不受量子重整化修正！

---

## 5. 扩张超对称、中心荷与 BPS 界

在 4D $\mathcal{N} \ge 2$ 扩张超对称里（含 $I, J = 1, \dots, \mathcal{N}$ 多套超荷），超代数允许出现一个与所有生成元对易的复**中心荷（central charge）**反对称矩阵 $Z^{IJ} = -Z^{JI}$：

$$\{Q_\alpha^I, Q_\beta^J\} = \varepsilon_{\alpha\beta}\, Z^{IJ}, \qquad \{Q_\alpha^I, \bar Q_{\dot\alpha J}\} = 2\,\delta^I_J\,\sigma^\mu_{\alpha\dot\alpha}\, P_\mu.$$

### 5.1 2 行推导 BPS 不等式 $M \ge \lvert Z \rvert$

取最简情形 **$\mathcal{N} = 2$**（此时 $Z^{12} = -Z^{21} = Z \in \mathbb{C}$，不妨经相位转动使 $Z \ge 0$ 实非负），在粒子**静止系** $P_\mu = (-M, \mathbf{0})$ 中构造两组新的费米升降算符：

$$A_\alpha^\pm := \frac{1}{\sqrt{2}}\big(Q_\alpha^1 \pm \varepsilon_{\alpha\beta} (Q_\beta^2)^\dagger\big).$$

直接算它们的正定反对易子：

$$\boxed{\;\big\{A_\alpha^\pm, (A_\beta^\pm)^\dagger\big\} = 2\,\delta_{\alpha\beta}\,(M \pm Z) \ge 0!}$$

（验算交叉项：$\varepsilon_{\alpha\gamma}\{(Q_\gamma^2)^\dagger, (Q_\beta^1)^\dagger\} = \varepsilon_{\alpha\gamma}\varepsilon_{\gamma\beta} Z^* = -\delta_{\alpha\beta} Z^*$ 与另一项合在一起恰好吐出 $\pm 2Z\,\delta_{\alpha\beta}$！）

由于任意算符组合 $A A^\dagger + A^\dagger A$ 在希尔伯特空间中半正定，从 $A^-$ 立刻读出著名的 **Bogomol'nyi–Prasad–Sommerfield（BPS）界**：

$$\boxed{\;M \ge \lvert Z \rvert!}$$

### 5.2 短多重态与量子护盾（为什么 D-膜与黑洞熵可信？）

对比两种截然不同的表示：
- **长多重态（非 BPS，$M \gt \lvert Z\rvert$）**：所有 $A_\alpha^+$ 与 $A_\alpha^-$ 都是非平凡升降算符！共 $4$ 对费米产生算符，多重态总维数为 $2^4 = 16$（一般 $\mathcal{N}$ 为 $2^{2\mathcal{N}}$）；
- **短多重态（BPS 态，$M = \lvert Z\rvert$）**：此时 $\{A_\alpha^-, (A_\alpha^-)^\dagger\} = 0$，故 **$A_\alpha^-\lvert\text{BPS}\rangle = (A_\alpha^-)^\dagger\lvert\text{BPS}\rangle = 0$（整整一半超荷被湮灭！）**。只剩 $2$ 对有效产生算符，维数骤减到 **$2^2 = 4$**（一般 $\frac{1}{2}$-BPS 态为 $2^{\mathcal{N}}$）！

**非微扰量子护盾**：当你把相互作用耦合常数 $g_s$ 从弱耦合 $0.001$ 慢慢调大到强耦合 $1000$ 时，一个孤立的 BPS 短多重态**绝不可能**凭空变重而离开 $M = \lvert Z\rvert$ 边界——因为一旦 $M$ 稍微大于 $\lvert Z\rvert$，它的维数就必须从 $4$ **不连续地跳变**到 $16$（除非两套短多重态正好配对合体）！

这正是[第 8 章](./08-d-branes-dualities-m-theory.md) **D-膜**与[第 9 章](./09-calabi-yau-compactification-ads-cft.md) **Strominger–Vafa 黑洞微观熵计数**敢把弱耦合算出的态数直接等同于强耦合宏观黑洞面积熵的全部底气！

---

## 小结

- **高维旋量与 Bott 周期**：$D=2k$ 维 Dirac 旋量维数 $2^k$，拆成 Weyl；仅当 $D \equiv 2\pmod 8$（即 **$D = 2, 10$**）时存在 Majorana–Weyl 旋量。$D=10$ 中壳上 $8$ 个费米自由度精确匹配矢量 $10-2=8$！
- **超代数两大定理**：$H = \frac{1}{4}\sum\{Q_\alpha, Q_\alpha^\dagger\} \ge 0$；任意 $E\gt 0$ 能级上 $n_B(E) = n_F(E)$（$\operatorname{Tr}(-1)^F = 0$）。
- **超空间**：手性超场 $\Phi = \phi + \sqrt{2}\theta\psi + \theta^2 F$ 通过 $\int\mathrm{d}^4\theta\,K + \int\mathrm{d}^2\theta\,W$ 组装出 Wess–Zumino 模型，超势 $W$ 具全纯非重整化保护。
- **BPS 界**：扩张超对称的中心荷给出 $M \ge \lvert Z\rvert$；饱和态 $M = \lvert Z\rvert$ 湮灭一半超荷形成短多重态，受拓扑保护免受强耦合量子修正。

---

## 自检问题

1. **验证 4 维 Minkowski 时空中无质量 $\mathcal{N}=1$ 手性多重态与矢量多重态各自都有相等的玻色/费米壳上自由度；再检验 11 维超引力里的场个数匹配（引力子 + 三形式 $C_{\mu\nu\rho}$ = 32 分量 gravitino $\psi_\mu$）！**

<details markdown="1">
<summary>点击显示答案</summary>

**(1) 4D $\mathcal{N}=1$**：
- **手性多重态**：$1$ 个复标量 $\phi$（$2$ 个实自由度）+ $1$ 个左手 Weyl 费米子 $\psi$（壳上 $2$ 个螺旋度态）$\Rightarrow$ **$2 = 2$**！
- **矢量多重态**：$1$ 个无质量矢量 $A_\mu$（$4-2=2$ 个横极化态）+ $1$ 个 Majorana/Weyl 规范费米子 $\lambda$（壳上 $2$ 个态）$\Rightarrow$ **$2 = 2$**！

**(2) 11D 超引力（小群 $\mathrm{SO}(D-2) = \mathrm{SO}(9)$！）**：
- **引力子 $g_{\mu\nu}$**：对称无迹 $9\times 9$ 矩阵，维数 $\frac{9\cdot 10}{2} - 1 = 45 - 1 = \mathbf{44}$；
- **3-形式势 $C_{\mu\nu\rho}$**：反对称 3-张量，维数 $\binom{9}{3} = \frac{9\cdot 8\cdot 7}{6} = \mathbf{84}$；
  玻色总自由度：$44 + 84 = \mathbf{128}$！
- **Gravitino $\psi_\mu$（矢量-旋量）**：一个 $\mathrm{SO}(9)$ 矢量（$9$ 维）张量一个 11D 壳上 Majorana 旋量（$32/2 = 16$ 维），减去一次 $\Gamma$-迹条件（$16$ 维）：$9\times 16 - 16 = 8\times 16 = \mathbf{128}$！

**$128 = 128$ 分毫不差！** 这正是 11 维超引力与 M-理论存在性的奇迹标志。

</details>

2. **用 4D $\mathcal{N}=1$ 超代数证明：对于一个无质量粒子（$P_\mu = (-E, 0, 0, E)$），只有一半超荷起到产生/湮灭算符的作用，另一半严格湮灭所有态，因此无质量多重态比有质量多重态“瘦一半”！**

<details markdown="1">
<summary>点击显示答案</summary>

将无质量四动量 $P_\mu = (-E, 0, 0, E)$ 代入超代数 $\{Q_\alpha, \bar Q_{\dot\alpha}\} = 2\sigma^\mu_{\alpha\dot\alpha} P_\mu$（注意 $\sigma^0 = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$、$\sigma^3 = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$）：

$$\{Q_\alpha, \bar Q_{\dot\alpha}\} = 2\begin{pmatrix} E - E & 0 \\ 0 & E + E \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ 0 & 4E \end{pmatrix}!$$

- 看 $(1,1)$ 元：$\{Q_1, Q_1^\dagger\} = 0$！在正定希尔伯特空间中，任何态 $\lvert\psi\rangle$ 都满足 $\lVert Q_1\lvert\psi\rangle\rVert^2 + \lVert Q_1^\dagger\lvert\psi\rangle\rVert^2 = 0$，因此 **$Q_1 \equiv 0$ 且 $Q_1^\dagger \equiv 0$！**
- 看 $(2,2)$ 元：$\{Q_2, Q_2^\dagger\} = 4E \gt 0$，归一化为单个费米升降对 $a = \frac{1}{2\sqrt{E}} Q_2,\; a^\dagger = \frac{1}{2\sqrt{E}} Q_2^\dagger$（满足 $\{a, a^\dagger\} = 1$）！

故只剩 $1$ 对产生/湮灭算符，将螺旋度改变 $\pm 1/2$：例如从 $\lvert \lambda\rangle$ 产生 $\lvert \lambda + 1/2\rangle$（$2$ 个态，如手性多重态 $\lambda = 0, 1/2$；矢量多重态 $\lambda = 1/2, 1$），加上 CPT 共轭正好匹配自检题 1 的 $2+2$！

</details>

3. **展开 Wess–Zumino 模型中超势 $W(\Phi) = \frac{1}{2}m\Phi^2 + \frac{1}{3}g\Phi^3$ 的 $\int\mathrm{d}^2\theta\, W(\Phi)$ 项，并消去辅助场 $F$ 验证其标量势非负 $V(\phi) = \lvert m\phi + g\phi^2\rvert^2$！**

<details markdown="1">
<summary>点击显示答案</summary>

将 $\Phi = \phi + \sqrt{2}\theta\psi + \theta^2 F$ 代入 $W(\Phi)$，利用 Grassmann 性质 $\theta^3 = 0$ 及 $(\theta\psi)^2 = -\frac{1}{2}\theta^2 (\psi\psi)$ 做泰勒展开：

$$W(\Phi) = W(\phi) + W'(\phi)\big(\sqrt{2}\theta\psi + \theta^2 F\big) + \frac{1}{2}W''(\phi)\big(2(\theta\psi)^2\big).$$

Berezin 积分 $\int\mathrm{d}^2\theta$ 只捞出 $\theta^2$ 的系数：

$$\int\mathrm{d}^2\theta\, W(\Phi) = W'(\phi)\, F - \frac{1}{2}W''(\phi)\,\psi\psi.$$

结合动能项中的 $+\lvert F\rvert^2$ 与厄米共轭项，与 $F$ 有关的全部拉氏量为：

$$\mathcal{L}_F = F^* F + W'(\phi) F + W'(\phi)^* F^*.$$

对 $F^*$ 求代数 Euler–Lagrange 方程得 **$F = -W'(\phi)^*$**！代回拉氏量得 $\mathcal{L}_F = -\lvert W'(\phi)\rvert^2 = -V(\phi)$，故标量势精确为：

$$V(\phi) = \left\lvert W'(\phi) \right\rvert^2 = \lvert m\phi + g\phi^2 \rvert^2 \ge 0!$$

且费米子部分给出质量项 $-\frac{1}{2}m\psi\psi$ 与 Yukawa 项 $-g\phi\psi\psi$——**费米子质量 $m$ 与标量质量 $m$ 自动严格相等！**

</details>

4. **检查 4D $\mathcal{N}=2$ 超对称中，$A_\alpha^- = \frac{1}{\sqrt{2}}\big(Q_\alpha^1 - \varepsilon_{\alpha\beta}(Q_\beta^2)^\dagger\big)$ 的正定反对易子 $\{A_\alpha^-, (A_\beta^-)^\dagger\} = 2\delta_{\alpha\beta}(M - Z)$（设静止系 $P_\mu=(-M,\mathbf{0})$ 且 $Z^{12}=Z\ge 0$）！**

<details markdown="1">
<summary>点击显示答案</summary>

展开 $(A_\beta^-)^\dagger = \frac{1}{\sqrt{2}}\big((Q_\beta^1)^\dagger - \varepsilon_{\beta\gamma} Q_\gamma^2\big)$（注意实反对称矩阵 $\varepsilon = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ 满足 $\varepsilon_{\alpha\gamma}\varepsilon_{\beta\gamma} = \delta_{\alpha\beta}$ 且 $\varepsilon_{\beta\gamma}\varepsilon_{\alpha\gamma} = \delta_{\alpha\beta}$）：

$$\{A_\alpha^-, (A_\beta^-)^\dagger\} = \frac{1}{2}\Big[\{Q_\alpha^1, (Q_\beta^1)^\dagger\} + \varepsilon_{\alpha\gamma}\varepsilon_{\beta\rho}\{(Q_\gamma^2)^\dagger, Q_\rho^2\} - \varepsilon_{\beta\rho}\{Q_\alpha^1, Q_\rho^2\} - \varepsilon_{\alpha\gamma}\{(Q_\gamma^2)^\dagger, (Q_\beta^1)^\dagger\}\Big].$$

逐项代入静止系代数 $\{Q_\alpha^I, (Q_\beta^J)^\dagger\} = 2M\delta^{IJ}\delta_{\alpha\beta}$ 与 $\{Q_\alpha^1, Q_\rho^2\} = \varepsilon_{\alpha\rho} Z$：
- 第 1 项：$2M\delta_{\alpha\beta}$；
- 第 2 项：$2M\varepsilon_{\alpha\gamma}\varepsilon_{\beta\gamma} = 2M\delta_{\alpha\beta}$；
- 第 3 项：$-\varepsilon_{\beta\rho}\varepsilon_{\alpha\rho} Z = -Z\delta_{\alpha\beta}$；
- 第 4 项：$-\varepsilon_{\alpha\gamma}\varepsilon_{\beta\gamma} Z^* = -Z\delta_{\alpha\beta}$（由 $\{Q^1,Q^2\}^\dagger = \{(Q^2)^\dagger,(Q^1)^\dagger\} = \varepsilon_{\beta\gamma} Z^*$）。

四项合并再乘 $\frac{1}{2}$：

$$\{A_\alpha^-, (A_\beta^-)^\dagger\} = \frac{1}{2}\big(4M - 2Z\big)\delta_{\alpha\beta} = 2(M - Z)\delta_{\alpha\beta}!$$

半正定性立刻强制 $M \ge Z$（一般复 $Z$ 只需相位转动 $Q^1 \to e^{i\theta}Q^1$ 得 $M \ge \lvert Z\rvert$）！

</details>

5. **结合 10 维 Majorana–Weyl 旋量（$16$ 实分量）解释：为什么 10 维 Type II 超弦共有 $32$ 个实超荷（对应 4D $\mathcal{N}=8$！），而紧化到三维 Calabi–Yau 流形 $X_6$（和乐群 $\mathrm{SU}(3)$）后正好只剩下 $4$ 个实超荷（即 4D $\mathcal{N}=1$）？**

<details markdown="1">
<summary>点击显示答案</summary>

1. **10D Type II 超弦**：左行与右行世界面 R 扇区各贡献一个 10D Majorana–Weyl 旋量（各 $16$ 个实分量），共 $16 + 16 = \mathbf{32}$ 个实超荷！如果直接紧化在**平坦环面 $T^6$**（和乐群平凡）上，所有 $32$ 个超荷全被保留；在 4D 里每个 $\mathcal{N}$ 含 $4$ 个实超荷，故 $32 / 4 = \mathbf{8}$，即 **4D $\mathcal{N}=8$ 超引力**！
2. **杂化弦 / Type I（16 个超荷）紧化在 CY 3-流形 $X_6$ 上**：$\mathrm{SO}(6) \cong \mathrm{SU}(4)$ 下，6D 手性旋量按 $\mathbf{4}$ 变换；分解至 $\mathrm{SU}(3)$ 和乐群下：

$$\mathbf{4} \longrightarrow \mathbf{3} \oplus \mathbf{1}!$$

只有那 **$1$ 个单态 $\mathbf{1}$** 才是协变常旋量（$\nabla\eta = 0$），即只保留 **$\frac{1}{4}$** 的超荷！
- 杂化弦 / Type I（$16$ 个超荷）$\times \frac{1}{4} = \mathbf{4}$ 个实超荷 = **4D $\mathcal{N}=1$**（恰好允许手性标准模型物质！）；
- Type II（$32$ 个超荷）$\times \frac{1}{4} = \mathbf{8}$ 个实超荷 = **4D $\mathcal{N}=2$**！

（这精准解释了为什么早期唯象学家最钟情 $E_8\times E_8$ 杂化弦在 CY 3-流形上的紧化！）

</details>

---

## 参考

- J. Wess & J. Bagger, *Supersymmetry and Supergravity*, 2nd ed., Princeton University Press (1992), Ch. I–VI（4D $\mathcal{N}=1$ 超空间与手性超场经典）。
- J. Terning, *Modern Supersymmetry: Dynamics and Duality*, Oxford University Press (2006), Ch. 1–2, 5（超代数、BPS 态与全纯性极佳教材）。
- J. Polchinski, *String Theory*, Vol. 2, Cambridge University Press (1998), Appendix B（任意时空维数 Clifford 代数与 Majorana–Weyl 旋量最权威速查表）。
