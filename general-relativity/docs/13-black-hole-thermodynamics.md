# 黑洞热力学初步：表面引力、四定律与熵的几何起源

> 路线图位置：第 4 部分（黑洞热力学）· 第 13 章
> 前置知识：[第 6 章（Schwarzschild 解）](06-schwarzschild.md)、[第 8 章（零超曲面几何）](08-null-hypersurface-geometry.md)、[第 12 章（协变相空间与守恒荷）](12-covariant-phase-space.md)；[热统书](../../thermal-physics/README.md)第 3、7 章（热力学第二定律、Boltzmann 熵）。
> 学习目标：掌握 Killing 视界与表面引力 $\kappa$ 的严格定义、等价公式及红移加速度诠释；能陈述并复现黑洞力学四定律的经典证明脉络（与 Raychaudhuri 方程和协变相空间对接）；理解从"形式类比"到"真实热力学"的逻辑跨越（Bekenstein 广义第二定律与 Hawking 辐射破壁）；会用欧几里得周期时间（无锥奇点条件）直接读出 $T_H$；明确经典黑洞热力学留给弯曲时空量子场论与代数量子引力的接口。

---

**单位约定**：沿用本册度规号差 $\eta = \mathrm{diag}(-,+,+,+)$，默认 $c = 1$ 并显式保留 $G_N$；涉及 Hawking 温度、Bekenstein–Hawking 熵与欧几里得路径积分时显式恢复 $\hbar$ 和 $k_B$，关键结果另给出恢复 $c$ 后的完整量纲形式。曲率约定沿用第 8 章：$2\nabla_{[c}\nabla_{d]}v^a = R^a{}_{bcd}v^b$，$R_{bd} = R^a{}_{bad}$。

## 1. 一句话总结

**经典广义相对论里，稳态黑洞的 Killing 视界满足四条纯几何定律，与热力学四定律一一对应——其中表面引力 $\kappa$ 对应温度、视界面积 $A$ 对应熵——但经典黑洞只吸不吐、物理温度严格为零，这组对应原本只是"形式类比"；直到 Bekenstein 指出不赋予黑洞以熵就会摧毁第二定律，而 Hawking 用弯曲时空量子场论证明黑洞以温度 $T_H = \frac{\hbar\kappa}{2\pi k_B}$ 发射热辐射，才用 $\hbar$ 击穿经典壁垒，把 $\frac{A}{4G_N}$ 钉死为真实的物理熵 $S_{\mathrm{BH}} = \frac{k_B A}{4\ell_P^2}$，同时把引力、相对论、量子力学与统计力学压缩进同一个公式。**

## 2. Killing 视界与表面引力 $\kappa$

### 2.1 Killing 视界

若一张零超曲面 $\mathcal{H}$ 上存在全局 Killing 矢量场 $\xi^\mu$（满足 $\nabla_\mu\xi_\nu + \nabla_\nu\xi_\mu = 0$），且在 $\mathcal{H}$ 上 $\xi^\mu\xi_\mu = 0$，则称 $\mathcal{H}$ 为该 Killing 矢量的**Killing 视界**。

由第 8 章的零超曲面退化性：$\xi^\mu$ 既垂直于 $\mathcal{H}$ 又切于 $\mathcal{H}$，因此它是 $\mathcal{H}$ 的零生成元。稳态黑洞的两个标准例子：

- **Schwarzschild 黑洞**（静态球对称）：$\xi = \partial_t$，在 $r = 2G_NM$ 处 $\xi^\mu\xi_\mu = -(1 - 2G_NM/r) = 0$。
- **Kerr 黑洞**（稳态轴对称，预告）：外部有两个 Killing 矢量 $\partial_t$ 与 $\partial_\phi$，事件视界上变为零矢的线性组合是

$$\xi = \partial_t + \Omega_H \partial_\phi,$$

其中常数 $\Omega_H$ 是**视界角速度**（可理解为视界刚性共转的角频率）。

### 2.2 表面引力的严格定义与等价公式

作为零超曲面的生成元，$\xi^\mu$ 必满足测地线方程，但 Killing 参数通常**不是**仿射参数（第 8 章 §3）。在 Killing 视界 $\mathcal{H}$ 上，定义**表面引力** $\kappa$ 为 $\xi^\mu$ 的非仿射度：

$$\boxed{\;\xi^\nu\nabla_\nu\xi^\mu = \kappa\,\xi^\mu \quad (\text{在 }\mathcal{H}\text{ 上}).\;}$$

$\kappa$ 衡量 Killing 时间 $t$ 与视界仿射参数 $\lambda$ 的指数偏离：沿生成元 $\xi^\mu = (\partial_t)^\mu$，重参数化为仿射生成元 $\ell^\mu = (\partial_\lambda)^\mu$ 满足 $\mathrm{d}\lambda / \mathrm{d}t \propto e^{\kappa t}$（自检题 1 将看到这正是 Kruskal 坐标中 $V = e^{\kappa v}$ 的由来）。

利用 Killing 方程 $\nabla_\mu\xi_\nu = -\nabla_\nu\xi_\mu$，把 $\xi^\nu\xi_\nu$ 求梯度立刻得第一条实用公式：

$$\nabla_\mu\left(-\xi^\nu\xi_\nu\right) = -2\xi^\nu\nabla_\mu\xi_\nu = 2\xi^\nu\nabla_\nu\xi_\mu = 2\kappa\,\xi_\mu \quad (\text{在 }\mathcal{H}\text{ 上}).$$

又由于 $\mathcal{H}$ 是超曲面正交的零面（Frobenius 定理给出 $\xi_{[\mu}\nabla_\nu\xi_{\rho]}\rvert_{\mathcal{H}} = 0$），在视界上必有 $\nabla_\mu\xi_\nu = \kappa(n_\mu\ell_\nu - \ell_\mu n_\nu)$（第 12 章 §5.1，这里 $\ell^\mu = \xi^\mu$ 且 $\ell\cdot n = -1$）。将其与自身缩并，$(\nabla_\mu\xi_\nu)(\nabla^\mu\xi^\nu) = -2\kappa^2(\ell\cdot n)^2 = -2\kappa^2$，从而得到无需先算测地线的显式标量公式：

$$\boxed{\;\kappa^2 = -\frac{1}{2}\left(\nabla_\mu\xi_\nu\right)\left(\nabla^\mu\xi^\nu\right)\Big\rvert_{\mathcal{H}}.\;}$$

**归一化注意**：定义 $\kappa$ 依赖 $\xi^\mu$ 的整体常数标度（若 $\xi \to c\xi$，则 $\kappa \to c\kappa$）。在渐近平直时空中，统一要求空间无穷远处 $\xi^\mu\xi_\mu \to -1$（即 $\partial_t$ 按无穷远静止时钟归一化），$\kappa$ 就完全唯一确定。

### 2.3 物理意义：无穷远测得的红移后加速度

在静态时空外区，定义**红移因子** $V \equiv \sqrt{-\xi^\nu\xi_\nu} \gt 0$。沿 $\xi^\mu$ 保持静止的观测者四速度为 $u^\mu = \xi^\mu / V$，其四加速度为

$$a^\mu = u^\nu\nabla_\nu u^\mu = \frac{1}{V^2}\xi^\nu\nabla_\nu\xi^\mu - \frac{\xi^\nu\nabla_\nu V}{V^3}\xi^\mu = \frac{1}{V^2}\left(-\xi^\nu\nabla^\mu\xi_\nu\right) = \frac{\nabla^\mu V}{V} = \nabla^\mu\ln V$$

（倒数第二步用了 Killing 方程以及 $\xi^\nu\nabla_\nu V = 0$）。因此局域固有加速度大小为 $a \equiv \sqrt{a_\mu a^\mu} = V^{-1}\sqrt{(\nabla_\mu V)(\nabla^\mu V)}$。当粒子逼近视界时，$V \to 0$，局域拉住它所需的固有加速度 $a \to \infty$。但若从无穷远处用一根无质量理想细绳悬吊单位质量粒子，由于引力红移（功按因子 $V$ 红移），无穷远拉绳人感受到的张力（单位质量）是**红移后加速度** $a_\infty = V\,a$：

$$\boxed{\;a_\infty \equiv V\,a = \sqrt{\left(\nabla_\mu V\right)\left(\nabla^\mu V\right)} \xrightarrow{\;\mathcal{H}\;} \kappa.\;}$$

验证极其简洁：对静态度规 $\mathrm{d}s^2 = -f(r)\mathrm{d}t^2 + f(r)^{-1}\mathrm{d}r^2 + r^2\mathrm{d}\Omega^2$，有 $V = \sqrt{f}$，故

$$V\,a = \sqrt{g^{rr}\left(V'\right)^2} = \sqrt{f \cdot \frac{(f')^2}{4f}} = \frac{1}{2}\lvert f'(r)\rvert \xrightarrow{\;r\to r_H\;} \frac{1}{2}f'(r_H) = \kappa.$$

### 2.4 Schwarzschild 算例与 Kerr 预告

对 Schwarzschild 解，$f(r) = 1 - \frac{2G_NM}{r}$，视界在 $r_s = 2G_NM$，立得

$$\boxed{\;\kappa_{\mathrm{Schw}} = \frac{1}{2}f'(r_s) = \frac{G_NM}{r_s^2} = \frac{1}{4G_NM}.\;}$$

注意它的反直觉标度：质量 $M$ 越**大**，视界半径 $r_s = 2G_NM$ 越远，视界处的表面引力 $\kappa$ 反而越**小**（星系中心超大质量黑洞视界处的潮汐力与表面引力远小于恒星级黑洞）。

对一般稳态轴对称 Kerr 黑洞（质量 $M$、角动量 $J = Ma$，内外视界 $r_\pm = G_NM \pm \sqrt{G_N^2M^2 - a^2}$），后续完整计算将给出

$$\kappa_{\mathrm{Kerr}} = \frac{r_+ - r_-}{2(r_+^2 + a^2)} = \frac{\sqrt{G_N^2M^2 - a^2}}{2G_NM\left(G_NM + \sqrt{G_N^2M^2 - a^2}\right)}, \qquad \Omega_H = \frac{a}{2G_NMr_+}.$$

当 $a \to G_NM$（**极端 Kerr 黑洞**）时，内外视界重合 $r_+ = r_-$，表面引力 $\kappa \to 0$。

## 3. 黑洞力学四定律（Bardeen–Carter–Hawking 1973）

1973 年 Bardeen、Carter 与 Hawking 证明，仅凭经典 Einstein 方程与合理能量条件，黑洞的宏观几何参数满足四条严格定理。

### 3.1 第零定律：稳态视界上 $\kappa$ 处处为常数

**陈述**：在满足**主能量条件**（dominant energy condition，DEC：对任意未来指向类时/零矢 $v^\mu$，$-T^\mu{}_\nu v^\nu$ 是未来指向非类空矢量）的稳态黑洞时空里，表面引力 $\kappa$ 在整个事件视界 $\mathcal{H}$ 上为常数。

**证明脉络**：

1. **沿生成元不变**：$\xi^\mu$ 是 Killing 矢量，$\pounds_\xi g_{\mu\nu} = 0$，由 $\kappa$ 的几何定义直接推出 $\xi^\mu\nabla_\mu\kappa = 0$。
2. **沿横向切矢不变**：利用 Killing 矢量的二阶导数恒等式 $\nabla_\mu\nabla_\nu\xi_\rho = R^\sigma{}_{\mu\nu\rho}\xi_\sigma$（由 $[\nabla,\nabla]\xi$ 与第一 Bianchi 恒等式推出）以及视界上的 Frobenius 条件 $\xi_{[\alpha}\nabla_\beta\xi_{\gamma]} = 0$，可证明在 $\mathcal{H}$ 上

$$\xi_{[\alpha}\nabla_{\beta]}\kappa = -\xi_{[\alpha}R_{\beta]\gamma}\xi^\gamma.$$

3. **动用 Raychaudhuri 与 DEC**：稳态视界不随时间形变，故零生成元的膨胀 $\Theta = 0$、剪切 $\sigma_{ab} = 0$、扭转 $\omega_{ab} = 0$。代入第 8 章 Raychaudhuri 方程立得 $R_{\mu\nu}\xi^\mu\xi^\nu = 0$，由 Einstein 方程（含或不含 $\Lambda$，因 $g_{\mu\nu}\xi^\mu\xi^\nu = 0$）得 $T_{\mu\nu}\xi^\mu\xi^\nu = 0$。
4. 在主能量条件下，非类空矢量 $-T^\mu{}_\nu\xi^\nu$ 与零矢 $\xi^\mu$ 正交，唯一可能是二者共线：$T_{\beta\gamma}\xi^\gamma \propto \xi_\beta$。由此 $R_{\beta\gamma}\xi^\gamma \propto \xi_\beta$，上式右边反对称缩并恒为零，从而 $\xi_{[\alpha}\nabla_{\beta]}\kappa = 0$。这意味着对任意切于 $\mathcal{H}$ 的矢量 $t^\beta$（$t^\beta\xi_\beta = 0$），都有 $t^\beta\nabla_\beta\kappa = 0$。因此 $\kappa$ 在整个视界上为常数。

**补充**：若 Killing 视界包含一个**分叉二维面** $\mathcal{B}$（$\xi^\mu\rvert_{\mathcal{B}} = 0$，如 Kruskal 延拓的中心球面），Rácz 与 Wald 证明无需假定 Einstein 方程或 DEC，$\kappa$ 在视界上自动为常数——这说明第零定律甚至不局限于 Einstein 引力。

### 3.2 第一定律与 Smarr 公式

**陈述**：比较两个相邻的稳态渐近平直黑洞解（质量 $M$、角动量 $J$、电荷 $Q$、视界面积 $A$），其微变满足

$$\boxed{\;\delta M = \frac{\kappa}{8\pi G_N}\,\delta A + \Omega_H\,\delta J + \Phi_H\,\delta Q,\;}$$

其中 $\Phi_H = -\xi^\mu A_\mu\rvert_{\mathcal{H}}$ 是视界上的共转静电势（以无穷远为零势点）。

**证明脉络（直连第 12 章协变相空间）**：考虑纯真空稳态轴对称黑洞（$Q=0$），取视界 Killing 矢量 $\xi = \partial_t + \Omega_H\partial_\phi$，以及一张从分叉面 $\mathcal{B}$ 延伸至空间无穷远 $S_\infty$ 的类空超曲面 $\Sigma$。

- 因 $\xi$ 是背景解的对称性，$\delta_\xi g = \pounds_\xi g = 0$，故相空间辛形式 $\Omega[\delta, \delta_\xi] = \int_\Sigma \boldsymbol{\omega}[\delta, \pounds_\xi g] = 0$。
- 按第 12 章 §4.1，辛流在解空间上是全微分，积分化为两个边界上的荷变分之差：

$$\int_{S_\infty}\left(\delta\boldsymbol{Q}_\xi - i_\xi\boldsymbol{\theta}[\delta]\right) = \int_{\mathcal{B}}\left(\delta\boldsymbol{Q}_\xi - i_\xi\boldsymbol{\theta}[\delta]\right).$$

- **无穷远边界**：由 ADM 质量与角动量的哈密顿定义，左边恰好等于 $\delta M - \Omega_H\delta J$（符号来自 $\partial_\phi$ 与 $\partial_t$ 的定向约定）。
- **分叉面边界**：在 $\mathcal{B}$ 上 $\xi\rvert_{\mathcal{B}} = 0$，故 $i_\xi\boldsymbol{\theta}[\delta] = 0$；结合第 12 章 §5.2 对 Einstein 引力算出的 Noether 荷 $\int_{\mathcal{B}} \boldsymbol{Q}_\xi = \frac{\kappa A}{8\pi G_N}$，在分叉面上取变分（$\delta\kappa$ 项与标架变分抵消）直接给出 $\frac{\kappa}{8\pi G_N}\delta A$。

移项即得 $\delta M = \frac{\kappa}{8\pi G_N}\delta A + \Omega_H\delta J$。耦合 Maxwell 场时，电磁预辛势与 Noether 荷在视界与无穷远多贡献一项 $+\Phi_H\delta Q$。

**有限关系（Smarr 公式）**：除微分形式的第一定律外，稳态黑洞还满足代数关系——**Smarr 公式**：

$$\boxed{\;M = \frac{\kappa A}{4\pi G_N} + 2\Omega_H J + \Phi_H Q.\;}$$

它的几何证明来自把 Komar 积分 $\oint_{S_\infty}\star\,\mathrm{d}\xi - \oint_{\mathcal{B}}\star\,\mathrm{d}\xi$ 用 Stokes 定理化为体块积分（真空中消失，电磁场给 $\Phi_H Q$）；而最快捷的理解来自**量纲齐次性与 Euler 定理**：在 $G_N = c = 1$ 的几何单位里，长度量纲满足 $[M] = L$、$[Q] = L$、$[A] = L^2$、$[J] = L^2$。因此 $M(A^{1/2}, J^{1/2}, Q)$ 是一次齐次函数，Euler 定理给出

$$M = 2A\frac{\partial M}{\partial A} + 2J\frac{\partial M}{\partial J} + Q\frac{\partial M}{\partial Q} = \frac{\kappa A}{4\pi G_N} + 2\Omega_H J + \Phi_H Q.$$

这完美解释了为何 Smarr 公式中 $A$ 项与 $J$ 项的系数恰是第一定律的 2 倍，而 $Q$ 项系数为 1 倍。

### 3.3 第二定律：Hawking 面积定理

**陈述**：在强渐近平直可预测时空（即假设宇宙监督：视界外无裸奇点）中，若物质满足**零能量条件**（NEC：$T_{\mu\nu}\ell^\mu\ell^\nu \ge 0$ 对一切零矢 $\ell^\mu$ 成立），则未来事件视界 $\mathcal{H}^+$ 的截面积沿未来方向永不减小：

$$\boxed{\;\delta A \ge 0.\;}$$

**证明脉络（直连第 8 章 Raychaudhuri 方程）**：

1. 事件视界 $\mathcal{H}^+$ 是零超曲面，由仿射参数 $\lambda$ 参数化的未来指向零测地线（生成元）铺成，其扭转恒为零（$\omega_{ab} = 0$）。第 8 章 Raychaudhuri 方程给出

$$\frac{\mathrm{d}\Theta}{\mathrm{d}\lambda} = -\frac{1}{2}\Theta^2 - \sigma_{ab}\sigma^{ab} - R_{\mu\nu}\ell^\mu\ell^\nu.$$

2. 由 Einstein 方程 $R_{\mu\nu}\ell^\mu\ell^\nu = 8\pi G_N T_{\mu\nu}\ell^\mu\ell^\nu$ 与 NEC，第三项非正；剪切平方 $\sigma^2 \ge 0$，故

$$\frac{\mathrm{d}\Theta}{\mathrm{d}\lambda} \le -\frac{1}{2}\Theta^2 \le 0.$$

3. **反证聚焦**：假定视界某生成元上在 $\lambda_0$ 处出现 $\Theta(\lambda_0) \lt 0$。积分微分不等式得

$$\frac{1}{\Theta(\lambda)} \ge \frac{1}{\Theta(\lambda_0)} + \frac{\lambda - \lambda_0}{2} \;\Longrightarrow\; \Theta(\lambda) \to -\infty \quad \text{于有限参数 }\lambda \le \lambda_0 + \frac{2}{\lvert\Theta(\lambda_0)\rvert}.$$

这意味着相邻零测地线必在有限仿射距离内相交形成**焦散**（caustic）。因果结构定理（第 7 章）表明，过焦散后的零测地线不再位于边界 $\partial J^-(\mathcal{I}^+)$ 上，而是进入黑洞内部——生成元在未来终止了。
4. 然而，事件视界 $\mathcal{H}^+ = \partial J^-(\mathcal{I}^+)$ 的基本因果性质要求：**零生成元可以有过去端点（新光线汇入视界），但绝不能在有限仿射参数处有未来端点**（只要外部无裸奇点）。矛盾！因此事件视界上处处 $\Theta \ge 0$。
5. 由 $\Theta = \frac{1}{\sqrt{q}}\frac{\mathrm{d}\sqrt{q}}{\mathrm{d}\lambda}$，每个已有生成元携带的面积元不减；新汇入视界的生成元只可能提供额外非负面积。对整个视界截面累加，即得 $\delta A \ge 0$。

这一条定理不仅适用于稳态微扰，还适用于任意剧烈的非稳态动力学过程（如双黑洞并合，见自检题 3）。

### 3.4 第三定律：极端黑洞不可达

**陈述**（Israel 1986 严格化）：在满足弱能量条件（WEC）且视界附近保持正则的前提下，**任何有限次（或有限时间内）的物理过程都无法把非极端黑洞的表面引力降为零（$\kappa \to 0$）**。

物理图像很直观：要让 Kerr 黑洞加速旋转逼近 $a = G_NM$（或让 Reissner–Nordström 黑洞充电逼近 $\lvert Q\rvert = \sqrt{G_N}M$），投掷的粒子必须携带极高比角动量或比荷；但离心势垒或静电排斥势垒随 $a \to G_NM$ 同步升高，恰好把能使黑洞"过极端"的参数窗口全部拒之门外。

注意与热力学第三定律的微妙区分：黑洞第三定律对应的是 **Nernst 不可达表述**（绝对零度 $T \to 0$ 无法在有限步内达到），而经典热力学更强的 **Planck 表述**（$T \to 0$ 时 $S \to 0$）在经典黑洞中**不成立**——极端 Kerr 黑洞虽然 $\kappa = 0$，却有宏观非零面积 $A = 8\pi G_N^2 M^2 \gt 0$。

### 3.5 黑洞力学与经典热力学的对照

| 定律 | 经典热力学（热统书第 1–3 章） | 经典黑洞力学（Bardeen–Carter–Hawking） |
|---|---|---|
| 第零定律 | 热平衡系统温度 $T$ 处处相等 | 稳态黑洞事件视界上表面引力 $\kappa$ 处处为常数 |
| 第一定律 | $\mathrm{d}E = T\,\mathrm{d}S - P\,\mathrm{d}V + \mu\,\mathrm{d}N$ | $\delta M = \frac{\kappa}{8\pi G_N}\delta A + \Omega_H\delta J + \Phi_H\delta Q$ |
| 第二定律 | 孤立系统 $\Delta S \ge 0$ | 零能量条件下事件视界面积 $\delta A \ge 0$ |
| 第三定律 | 有限步无法达到 $T = 0$ | 有限物理过程无法使 $\kappa = 0$ |

## 4. 从"形式类比"到"真实热力学"：Bekenstein 与 Hawking 破壁

### 4.1 经典危机：为什么它最初只是"类比"？

尽管上表严丝合缝，1973 年的 Bardeen–Carter–Hawking 论文仍明确警告：不要把 $\kappa$ 当作真实温度。理由极其尖锐：

- **一方面**，任何真实温度 $T \gt 0$ 的黑体都必须向外热辐射；但经典广义相对论中，视界是单向因果膜，黑洞只吸收不发射，与热浴接触时的有效物理温度严格为 $T = 0$。
- **另一方面**，第一定律里 $\delta M$ 是真实的能量变化，这意味着若 $\kappa$ 不是真温度，那么 $A$ 也不能只是"另一个毫无关系的量"——这恰恰引出了 Bekenstein 的反攻。

### 4.2 Bekenstein 论证与广义第二定律（GSL）

1972–1973 年，Bekenstein 指出一个比"黑洞不辐射"更致命的悖论：**如果黑洞不携带熵，热力学第二定律就会被轻而易举地摧毁**。只需把一箱携带熵 $S_{\mathrm{matter}} \gt 0$ 的热气体扔进黑洞，由无毛定理（稳态黑洞只由 $M, J, Q$ 刻画），外部世界关于这箱气体微观态的一切信息连同它的熵一起消失在视界背后，总熵凭空减少 $\Delta S_{\mathrm{matter}} \lt 0$！

为了挽救第二定律，Bekenstein 提出黑洞必须拥有与视界面积成正比的真实熵 $S_{\mathrm{BH}}$，并把第二定律升级为**广义第二定律**（Generalized Second Law，GSL）：

$$\boxed{\;S_{\mathrm{gen}} \equiv S_{\mathrm{matter}} + S_{\mathrm{BH}}, \qquad \delta S_{\mathrm{gen}} = \delta S_{\mathrm{matter}} + \delta S_{\mathrm{BH}} \ge 0.\;}$$

**量纲与量级估算**：熵的量纲是 $k_B$，面积 $A$ 的量纲是 $L^2$，故 $S_{\mathrm{BH}} / (k_B A)$ 必须是某个基本面积的倒数。仅靠经典常数 $G_N, c$ 拼不出长度；一旦引入量子常数 $\hbar$，唯一的基础面积就是 **Planck 面积** $\ell_P^2 \equiv \frac{G_N\hbar}{c^3}$。

检验一下最小信息投入：往 Schwarzschild 黑洞里投入一个波长 $\lambda \sim R_s = 2G_NM$ 的单光子（若波长再大则主要被散射而非吸收），其能量 $E \sim \hbar / R_s$，损失的信息量级为 1 bit，即 $\Delta S_{\mathrm{matter}} \sim -k_B\ln 2$。黑洞质量增加 $\Delta M = E$，视界面积增加

$$\Delta A = \delta(16\pi G_N^2 M^2) = 32\pi G_N^2 M E \sim 16\pi G_N\hbar = 16\pi\ell_P^2.$$

可见 $\Delta A / \ell_P^2 \sim O(1)$，恰好补偿 $\Delta S_{\mathrm{matter}} / k_B \sim -O(1)$！这说明 $S_{\mathrm{BH}} = \eta \frac{k_B A}{\ell_P^2}$ 中的无量纲常数 $\eta$ 必为 $O(1)$，但纯启发论证定不出精确值。

### 4.3 量子破壁：Hawking 辐射定出精确比例常数

1974–1975 年，Hawking 原本试图反驳 Bekenstein，却在计算恒星坍缩成黑洞背景上的自由量子场演化时（用 Bogoliubov 变换，完整推导见 [QFT 书第 9 阶段第 1 篇](../../qft-sm/docs/stage-09-algebraic-quantum-gravity/01-qft-curved-spacetime-semiclassical.md)）震惊地发现：**量子真空涨落使黑洞向外发射精确的热谱辐射**（被视界外有效势修正以灰体因子），其温度严格由表面引力决定：

$$\boxed{\;T_H = \frac{\hbar\kappa}{2\pi k_B} \quad \left(\text{恢复 }c\text{：}T_H = \frac{\hbar\kappa}{2\pi c k_B}\right).\;}$$

对 Schwarzschild 黑洞代入 $\kappa = \frac{1}{4G_NM}$：

$$\boxed{\;T_H = \frac{\hbar}{8\pi G_N M k_B} \quad \left(\text{恢复 }c\text{：}T_H = \frac{\hbar c^3}{8\pi G_N M k_B}\right).\;}$$

这彻底打通了黑洞力学第一定律与真实热力学第一定律。对比 $\delta M = \frac{\kappa}{8\pi G_N}\delta A = T_H \delta S_{\mathrm{BH}}$，唯一钉死比例系数 $\eta = \frac{1}{4}$，得到 **Bekenstein–Hawking 熵公式**：

$$\boxed{\;S_{\mathrm{BH}} = \frac{k_B A}{4 G_N \hbar} = \frac{k_B A}{4\ell_P^2} \quad \left(\text{恢复 }c\text{：}S_{\mathrm{BH}} = \frac{k_B c^3 A}{4 G_N \hbar}\right).\;}$$

**为什么四个基本常数 $G_N, \hbar, c, k_B$ 必须同时出场？**

- $G_N$（引力）：决定质量弯曲时空形成视界的尺度；
- $c$（相对论）：确立光锥与单向因果视界；
- $\hbar$（量子力学）：经典极限 $\hbar \to 0$ 下，$T_H \to 0$（黑洞停止辐射，退回"死寂"的经典黑洞）且 $S_{\mathrm{BH}} \to \infty$（经典连续引力场可储存无穷多信息，面积不再有有限计数单位）；
- $k_B$（统计力学）：把微观状态数的对数 $\ln\Gamma$ 换算为宏观熵与温度单位。

**一个反常热力学推论**：Schwarzschild 黑洞满足 $T_H \propto 1/M$，因此其热容为**负值**：

$$C = \frac{\mathrm{d}M}{\mathrm{d}T_H} = -\frac{8\pi G_N M^2 k_B}{\hbar} \lt 0.$$

辐射带走能量后，黑洞非但不降温，反而变得更小、更热，辐射得更快——在渐近平直空间中，孤立黑洞处于热力学不稳定状态，最终演化向蒸发（若要建立稳定热平衡，必须限制在足够小的绝热盒中，见自检题 4）。同时，由于 Hawking 辐射携带负能流落入视界、局域违反经典 NEC，视界面积会随蒸发缓慢**减小**（$\delta A \lt 0$），此时经典面积定理失效，但广义第二定律 $\delta(S_{\mathrm{rad}} + S_{\mathrm{BH}}) \ge 0$ 依然成立！

## 5. 欧几里得周期时间：无锥奇点与 $T_H$ 的几何速算

无需先做完整的弯曲时空量子场论 Bogoliubov 计算，单凭几何正则性与统计力学的一条基本联系，就能直接读出 Hawking 温度。

### 5.1 虚时周期性（KMS 关系）

在量子统计力学中（参见[热统书](../../thermal-physics/README.md)与 [QFT 路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)），正则配分函数

$$Z(\beta_{\mathrm{th}}) = \operatorname{Tr}\left(e^{-\beta_{\mathrm{th}}\hat{H}}\right), \qquad \beta_{\mathrm{th}} = \frac{1}{k_B T}$$

等价于把实时演化算符 $e^{-i\hat{H}t/\hbar}$ 做 Wick 转动 $t = -i\tau$，并要求欧几里得时间 $\tau$ 具有周期 $\beta = \hbar\beta_{\mathrm{th}} = \frac{\hbar}{k_B T}$（玻色场满足周期边界条件）。反之，若某个欧几里得时空背景上的虚时坐标 $\tau$ 必须以几何周期 $\beta$ 粘合，则该背景上正则的量子态自动是温度为 $T = \frac{\hbar}{k_B\beta}$ 的热态。

### 5.2 近视界"雪茄"几何与无锥奇点条件

对 Schwarzschild 度规作 Wick 转动 $t = -i\tau$，得到正定的欧几里得度规（只覆盖原视界外区 $r \ge r_s = 2G_NM$）：

$$\mathrm{d}s_E^2 = f(r)\,\mathrm{d}\tau^2 + \frac{\mathrm{d}r^2}{f(r)} + r^2\mathrm{d}\Omega^2, \qquad f(r) = 1 - \frac{2G_NM}{r}.$$

在 $r = r_s$ 附近做一阶展开：$f(r) \approx f'(r_s)(r - r_s) = 2\kappa(r - r_s)$（这里 $\kappa = \frac{1}{2}f'(r_s) = \frac{1}{4G_NM}$）。引入从视界量起的固有径向距离 $\rho$：

$$\mathrm{d}\rho = \frac{\mathrm{d}r}{\sqrt{f(r)}} \approx \frac{\mathrm{d}r}{\sqrt{2\kappa(r - r_s)}} \;\Longrightarrow\; \rho \approx \sqrt{\frac{2(r - r_s)}{\kappa}}, \qquad f(r) \approx \kappa^2\rho^2.$$

代回 $(\tau, r)$ 扇区的欧几里得度规，得

$$\boxed{\;\mathrm{d}s_E^2\Big\rvert_{(\tau,r)} \approx \mathrm{d}\rho^2 + \rho^2\,\mathrm{d}(\kappa\tau)^2.\;}$$

这正是二维平直极坐标 $(\rho, \theta_E)$，其中极角 $\theta_E = \kappa\tau$！在原点 $\rho = 0$（即原视界 $r = r_s$）处，欧几里得流形是一个光滑的"雪茄"顶点（拓扑为 $\mathbb{R}^2 \times S^2$，不存在奇点或黑洞内部）的**充要条件**是极角无亏角（**无锥奇点**）：

$$\theta_E \sim \theta_E + 2\pi \;\Longleftrightarrow\; \tau \sim \tau + \beta, \qquad \beta = \frac{2\pi}{\kappa}.$$

立即读出 Hawking 温度：

$$T_H = \frac{\hbar}{k_B\beta} = \frac{\hbar\kappa}{2\pi k_B} = \frac{\hbar}{8\pi G_N M k_B}.$$

### 5.3 Gibbons–Hawking 欧几里得作用量与第 12 章的呼应

更进一步，Gibbons 与 Hawking（1977）把引力路径积分写成鞍点近似 $Z(\beta) \approx \exp(-I_E/\hbar)$。对真空 Schwarzschild，体块 Einstein–Hilbert 项因 $R = 0$ 恒为零，全部贡献来自大球面边界上的 **GHY 边界项**（第 10 章，减去平直参考背景），结果为 $I_E(\beta) = \frac{\beta^2}{16\pi G_N}$（完整计算见自检题 5）。由标准热力学关系 $\langle E\rangle = \partial_\beta I_E = M$ 与 $S = \frac{k_B}{\hbar}(\beta\partial_\beta I_E - I_E)$，直接恢复 $S_{\mathrm{BH}} = \frac{k_B A}{4G_N\hbar}$！

这与第 12 章的 Wald 熵遥相呼应：在洛伦兹签名下，视界 Killing 矢量 $\xi$ 生成局部 boost，角点上的单位 boost Noether 荷是 $K = \frac{A}{8\pi G_N}$；Wick 转动把洛伦兹 boost 变成欧几里得旋转，绕原点一整圈 $2\pi$ 的权重 $e^{-2\pi K / \hbar} = e^{-A/(4G_N\hbar)}$，正是 Bekenstein–Hawking 熵的同一个几何源头。

## 6. 留给量子引力的两大接口

经典广义相对论加半经典几何在这里抵达了它的边界，同时把两道最深刻的问题交给下游的量子场论与量子引力：

1. **微观态计数与全息性**：统计力学（热统书第 7 章）告诉我们 $S = k_B\ln\Gamma$。那么对一个太阳质量的黑洞（$S_{\mathrm{BH}}/k_B \sim 10^{77}$），这 $\exp(A/4\ell_P^2)$ 个微观量子态究竟是什么自由度？为什么黑洞熵按边界**面积** $A$ 而非内部**体积** $V$ 标度？经典 Wald 荷与欧几里得路径积分虽然算出了精准的宏观熵值，却无法枚举微观希尔伯特空间里的态。
   - **下游接口**：[QFT 书第 9 阶段第 4 篇（零锥正则量子引力与黑洞熵）](../../qft-sm/docs/stage-09-algebraic-quantum-gravity/04-null-canonical-gravity-black-hole-entropy.md)直接承接本书第 8 章（Raychaudhuri 面积上界）与第 12 章（边缘模与角点 boost 荷），展示在有限 $G_N$ 下如何通过面积算符谱与角点自由度给出微观态计数与对数修正。
2. **弯曲时空量子辐射与黑洞信息佯谬**：纯态物质坍缩为黑洞，若 Hawking 辐射始终是严格热态（混态）直到黑洞完全蒸发，初态到终态的演化将破坏量子力学的幺正性；要恢复幺正性，辐射的冯诺依曼熵必须遵循 **Page 曲线**，在 Page 时间后转而下降，这意味着必须理解视界内外纠缠与引力半经典反作用的精细结构。
   - **下游接口**：[QFT 书第 9 阶段第 1 篇（弯曲时空量子场论与半经典引力）](../../qft-sm/docs/stage-09-algebraic-quantum-gravity/01-qft-curved-spacetime-semiclassical.md)用 Bogoliubov 变换正面推导 Unruh/Hawking 效应与半经典反作用；随后的[算子代数篇](../../qft-sm/docs/stage-09-algebraic-quantum-gravity/02-operator-algebras-in-qft.md)与[JT 引力与引力时钟篇](../../qft-sm/docs/stage-09-algebraic-quantum-gravity/03-jt-gravity-gravitational-clock.md)则进一步用代数方法重构广义熵 $S_{\mathrm{gen}}$。

## 小结

| 核心对象 | 关键公式（$c=1$） | 物理与几何来源 |
|---|---|---|
| 表面引力 $\kappa$ | $\xi^\nu\nabla_\nu\xi^\mu = \kappa\xi^\mu$，$\kappa^2 = -\frac{1}{2}(\nabla_\mu\xi_\nu)(\nabla^\mu\xi^\nu)\rvert_{\mathcal{H}}$ | 零生成元非仿射度 / 无穷远红移加速度；Schwarzschild 给 $\frac{1}{4G_NM}$ |
| 第一定律 | $\delta M = \frac{\kappa}{8\pi G_N}\delta A + \Omega_H\delta J + \Phi_H\delta Q$ | 协变相空间边界荷等式（第 12 章） |
| Smarr 公式 | $M = \frac{\kappa A}{4\pi G_N} + 2\Omega_H J + \Phi_H Q$ | Komar 积分 Stokes 定理 / Euler 齐次函数定理 |
| 面积定理 | $\delta A \ge 0$（NEC + 无裸奇点） | Raychaudhuri 方程聚焦反证（第 8 章） |
| Hawking 温度 | $T_H = \frac{\hbar\kappa}{2\pi k_B} = \frac{\hbar}{8\pi G_N M k_B}$ | 弯曲时空 QFT 辐射 / 欧几里得无锥奇点 $\beta = 2\pi/\kappa$ |
| Bekenstein–Hawking 熵 | $S_{\mathrm{BH}} = \frac{k_B A}{4G_N\hbar} = \frac{k_B A}{4\ell_P^2}$ | 第一定律 + $T_H$ / Gibbons–Hawking 作用量 / Wald 荷 |

本章完成了广义相对论书经典部分与量子世界之间的桥接：几何给出了定律骨架（第零至第三定律），统计与量子给出了血肉（$T_H$ 与 $S_{\mathrm{BH}}$），而微观态起源与信息守恒的深入推导正式转交 [QFT 书第 9 阶段](../../qft-sm/docs/stage-09-algebraic-quantum-gravity/01-qft-curved-spacetime-semiclassical.md)。

## 自检问题

**1.** 对 Schwarzschild 黑洞 $\mathrm{d}s^2 = -f(r)\mathrm{d}t^2 + f(r)^{-1}\mathrm{d}r^2 + r^2\mathrm{d}\Omega^2$（$f(r) = 1 - 2G_NM/r$）及静态 Killing 矢量 $\xi = \partial_t$：（a）用标量公式 $\kappa^2 = -\frac{1}{2}(\nabla_\mu\xi_\nu)(\nabla^\mu\xi^\nu)\rvert_{\mathcal{H}}$ 直接算出 $\kappa = \frac{1}{4G_NM}$；（b）说明 Kruskal 坐标 $U = -e^{-\kappa u}, V = e^{\kappa v}$ 中的指数为何恰好是表面引力 $\kappa$。

<details markdown="1"><summary>点击显示答案</summary>

**（a）用标量公式计算 $\kappa$。**

Killing 矢量 $\xi^\mu = (1, 0, 0, 0)$，降指标得余矢 $\xi_\mu = (-f(r), 0, 0, 0)$。利用 Killing 方程的反对称性，协变导数化为外微分分量：

$$\nabla_\mu\xi_\nu = \frac{1}{2}\left(\partial_\mu\xi_\nu - \partial_\nu\xi_\mu\right).$$

非零分量仅有 $(r, t)$ 与 $(t, r)$：

$$\nabla_r\xi_t = -\nabla_t\xi_r = \frac{1}{2}\partial_r(-f) = -\frac{1}{2}f'(r).$$

升指标（对角度规 $g^{tt} = -f^{-1}, g^{rr} = f$）：

$$\nabla^r\xi^t = g^{rr}g^{tt}\nabla_r\xi_t = f\left(-f^{-1}\right)\left(-\frac{1}{2}f'\right) = +\frac{1}{2}f'(r), \qquad \nabla^t\xi^r = -\frac{1}{2}f'(r).$$

缩并求平方：

$$\left(\nabla_\mu\xi_\nu\right)\left(\nabla^\mu\xi^\nu\right) = \nabla_r\xi_t\nabla^r\xi^t + \nabla_t\xi_r\nabla^t\xi^r = 2\left(-\frac{1}{2}f'\right)\left(+\frac{1}{2}f'\right) = -\frac{1}{2}\left(f'(r)\right)^2.$$

代入表面引力公式并在 $r = r_s = 2G_NM$ 处求值（注意 $f'(r) = 2G_NM/r^2 \gt 0$）：

$$\kappa^2 = -\frac{1}{2}\left(-\frac{1}{2}(f')^2\right)\Big\rvert_{r=r_s} = \frac{1}{4}\left(f'(r_s)\right)^2 \;\Longrightarrow\; \kappa = \frac{1}{2}f'(r_s) = \frac{G_NM}{(2G_NM)^2} = \frac{1}{4G_NM}.$$

**（b）为什么 Kruskal 指数恰好是 $\kappa$。**

用乌龟坐标 $r_* = r + 2G_NM\ln\left\lvert\frac{r}{2G_NM} - 1\right\rvert$ 与零坐标 $u = t - r_*, v = t + r_*$，度规为 $\mathrm{d}s^2 = -f(r)\,\mathrm{d}u\,\mathrm{d}v + r^2\mathrm{d}\Omega^2$。在未来视界 $\mathcal{H}^+$（$u \to +\infty$，$v$ 有限）上，$\xi = \partial_t = \partial_u + \partial_v$ 退化为沿生成元的 $\partial_v$。

由定义，沿 $\mathcal{H}^+$ 有 $\xi^\nu\nabla_\nu\xi^\mu = \kappa\xi^\mu$。换用新的沿视界参数 $V(v)$ 使 $\ell = \partial_V = (\mathrm{d}v/\mathrm{d}V)\xi$ 成为**仿射**生成元（$\ell^\nu\nabla_\nu\ell^\mu = 0$）：

$$0 = \ell^\nu\nabla_\nu\ell^\mu = \frac{\mathrm{d}v}{\mathrm{d}V}\xi^\nu\nabla_\nu\left(\frac{\mathrm{d}v}{\mathrm{d}V}\xi^\mu\right) = \frac{\mathrm{d}v}{\mathrm{d}V}\left[\frac{\mathrm{d}}{\mathrm{d}v}\left(\frac{\mathrm{d}v}{\mathrm{d}V}\right) + \kappa\frac{\mathrm{d}v}{\mathrm{d}V}\right]\xi^\mu.$$

括弧内化为

$$\frac{\mathrm{d}}{\mathrm{d}v}\ln\left(\frac{\mathrm{d}V}{\mathrm{d}v}\right) = \kappa \;\Longrightarrow\; \frac{\mathrm{d}V}{\mathrm{d}v} \propto e^{\kappa v} \;\Longrightarrow\; V \propto e^{\kappa v}.$$

同理，过去视界 $\mathcal{H}^-$ 上的仿射参数是 $U \propto -e^{-\kappa u}$。从几何上看，正因为 $f(r) \propto e^{2\kappa r_*} = e^{\kappa(v - u)}$ 在视界附近按 $e^{\kappa(v-u)}$ 衰减，必须取 $U = -e^{-\kappa u}, V = e^{\kappa v}$ 使 $\mathrm{d}U\,\mathrm{d}V = \kappa^2 e^{\kappa(v-u)}\mathrm{d}u\,\mathrm{d}v$ 精确抵消 $f(r)$ 的零点，让 Kruskal 度规在视界上保持正则非退化。$\square$

</details>

**2.** 对带电球对称 Reissner–Nordström 黑洞（高斯制，$c = 1$）：$f(r) = 1 - \frac{2G_NM}{r} + \frac{G_NQ^2}{r^2}$（满足 $G_NM^2 \ge Q^2$），视界静电势 $\Phi_H = \frac{Q}{r_+}$。计算外视界半径 $r_+$、表面引力 $\kappa$ 与视界面积 $A = 4\pi r_+^2$，直接验证黑洞力学第一定律 $\delta M = \frac{\kappa}{8\pi G_N}\delta A + \Phi_H\delta Q$ 与 Smarr 公式 $M = \frac{\kappa A}{4\pi G_N} + \Phi_H Q$，并讨论极端极限 $\lvert Q\rvert \to \sqrt{G_N}M$ 的行为。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：视界半径与表面引力。**

令 $f(r) = 0$，即 $r^2 - 2G_NMr + G_NQ^2 = 0$，解得外、内视界半径：

$$r_\pm = G_NM \pm \sqrt{G_N^2M^2 - G_NQ^2}, \qquad r_+ + r_- = 2G_NM, \qquad r_+ r_- = G_NQ^2.$$

可将 $f(r)$ 改写为 $f(r) = \frac{(r - r_+)(r - r_-)}{r^2}$。求导并在 $r = r_+$ 处取值：

$$f'(r_+) = \frac{r_+ - r_-}{r_+^2} \;\Longrightarrow\; \kappa = \frac{1}{2}f'(r_+) = \frac{r_+ - r_-}{2r_+^2} = \frac{\sqrt{G_N^2M^2 - G_NQ^2}}{r_+^2}.$$

外视界面积为 $A = 4\pi r_+^2$。

**第二步：验证 Smarr 公式。**

逐项代入右边：

$$\frac{\kappa A}{4\pi G_N} + \Phi_H Q = \frac{1}{4\pi G_N}\cdot\frac{r_+ - r_-}{2r_+^2}\cdot 4\pi r_+^2 + \frac{Q^2}{r_+} = \frac{r_+ - r_-}{2G_N} + \frac{r_+ r_- / G_N}{r_+} = \frac{r_+ - r_- + 2r_-}{2G_N} = \frac{r_+ + r_-}{2G_N} = M.$$

Smarr 公式精确成立。

**第三步：验证第一定律。**

由 $r_+^2 - 2G_NMr_+ + G_NQ^2 = 0$ 反解 $M(r_+, Q)$：

$$M = \frac{r_+}{2G_N} + \frac{Q^2}{2r_+}.$$

取全微分：

$$\delta M = \left(\frac{1}{2G_N} - \frac{Q^2}{2r_+^2}\right)\delta r_+ + \frac{Q}{r_+}\delta Q.$$

利用 $G_NQ^2 = r_+ r_-$ 化简第一项系数，并用 $\delta A = 8\pi r_+ \delta r_+$ 换掉 $\delta r_+$：

$$\left(\frac{1}{2G_N} - \frac{r_+ r_-}{2G_N r_+^2}\right)\delta r_+ = \frac{r_+ - r_-}{2G_N r_+}\cdot\frac{\delta A}{8\pi r_+} = \frac{r_+ - r_-}{2r_+^2}\cdot\frac{\delta A}{8\pi G_N} = \frac{\kappa}{8\pi G_N}\,\delta A.$$

第二项正是 $\Phi_H\delta Q$，故

$$\delta M = \frac{\kappa}{8\pi G_N}\,\delta A + \Phi_H\,\delta Q.$$

**第四步：极端极限 $\lvert Q\rvert \to \sqrt{G_N}M$。**

此时 $r_+ = r_- = G_NM$，表面引力 $\kappa = \frac{r_+ - r_-}{2r_+^2} \to 0$（Hawking 温度 $T_H \to 0$），但视界面积仍为非零宏观值 $A = 4\pi G_N^2 M^2 \gt 0$，对应的 Bekenstein–Hawking 熵 $S_{\mathrm{BH}} = \frac{\pi G_N M^2 k_B}{\hbar} \gt 0$。若进一步尝试令 $\lvert Q\rvert \gt \sqrt{G_N}M$，视界消失而暴露出 $r = 0$ 处的裸奇点；第三定律保证有限物理过程无法让非极端黑洞抵达 $\kappa = 0$。$\square$

</details>

**3.** 设两个质量均为 $M$、彼此相距甚远且初始静止的 Schwarzschild 黑洞发生正面并合，最终稳定为一个质量为 $M_f$ 的静止 Schwarzschild 黑洞，期间以引力波形式辐射出总能量 $E_{\mathrm{GW}} = 2M - M_f$。利用 Hawking 面积定理推导引力波辐射效率 $\varepsilon \equiv \frac{E_{\mathrm{GW}}}{2M}$ 的严格上界，并简述为何若黑洞带有角动量，该上界可进一步提高。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：计算初态与终态事件视界面积。**

对质量为 $M$ 的 Schwarzschild 黑洞，视界半径 $r_s = 2G_NM$，视界面积 $A(M) = 4\pi r_s^2 = 16\pi G_N^2 M^2$。

初始时两黑洞相距甚远，总视界面积为两者之和：

$$A_i = 2 \times 16\pi G_N^2 M^2 = 32\pi G_N^2 M^2.$$

并合稳定后形成单个质量为 $M_f$ 的 Schwarzschild 黑洞，终态视界面积为

$$A_f = 16\pi G_N^2 M_f^2.$$

**第二步：应用 Hawking 面积定理。**

真空时空满足零能量条件（$T_{\mu\nu} = 0$），由 Hawking 面积定理 $A_f \ge A_i$：

$$16\pi G_N^2 M_f^2 \ge 32\pi G_N^2 M^2 \;\Longrightarrow\; M_f \ge \sqrt{2}\,M.$$

**第三步：导出辐射效率上界。**

辐射出的引力波能量满足 $E_{\mathrm{GW}} = 2M - M_f \le (2 - \sqrt{2})M$，因此能量转化效率有严格几何上界：

$$\varepsilon = \frac{E_{\mathrm{GW}}}{2M} = 1 - \frac{M_f}{2M} \le 1 - \frac{1}{\sqrt{2}} \approx 0.293 \quad (29.3\%).$$

（与核聚变不到 $1\%$ 的质能转化效率相比，引力波并合的理论上限惊人地高；LIGO 观测到的真实旋进并合因轨道角动量与动力学耗散，实际辐射效率约 $4\%$–$5\%$。）

**第四步：含角动量时的拓展。**

Kerr 黑洞的视界面积为 $A_{\mathrm{Kerr}} = 8\pi G_NM\left(G_NM + \sqrt{G_N^2M^2 - a^2}\right)$，对固定质量 $M$，角动量越大面积越**小**（极端 Kerr 面积只有同质量 Schwarzschild 的一半：$8\pi G_N^2M^2$）。因此，若两个反向自旋的极端 Kerr 黑洞并合为一个无自旋 Schwarzschild 黑洞，初态总面积仅为 $16\pi G_N^2M^2$，面积定理只要求 $16\pi G_N^2 M_f^2 \ge 16\pi G_N^2 M^2$，即 $M_f \ge M$，理论效率上界可提高到 $\varepsilon \le 50\%$——因为多出来的一部分来自提取了黑洞的旋转能（即 Penrose 过程 / 超辐射的推广）。$\square$

</details>

**4.** 考虑质量为 $M$ 的 Schwarzschild 黑洞：（a）计算其热容 $C = \mathrm{d}M/\mathrm{d}T_H$，并利用 Stefan–Boltzmann 定律估算它在真空中的蒸发寿命量级 $\tau_{\mathrm{evap}}$（标出对 $M, G_N, \hbar$ 的依赖）；（b）把黑洞和热辐射一起放入体积为 $V$ 的绝热反射盒中（总能量 $E_{\mathrm{tot}} = M + E_{\mathrm{rad}}$ 守恒），从总熵 $S_{\mathrm{tot}} = S_{\mathrm{BH}}(M) + S_{\mathrm{rad}}(E_{\mathrm{rad}})$ 的极大值条件证明热平衡稳定的充要条件是 $E_{\mathrm{rad}} \lt \frac{1}{4}M$。

<details markdown="1"><summary>点击显示答案</summary>

**（a）负热容与蒸发寿命估算。**

由 $T_H = \frac{\hbar}{8\pi G_N M k_B}$，求导取倒数得热容：

$$C_{\mathrm{BH}} = \frac{\mathrm{d}M}{\mathrm{d}T_H} = \left(-\frac{\hbar}{8\pi G_N M^2 k_B}\right)^{-1} = -\frac{8\pi G_N M^2 k_B}{\hbar} = -\frac{M}{T_H} \lt 0.$$

在 $c = 1$ 单位下，黑体辐射功率按 Stefan–Boltzmann 定律估算为 $P = -\frac{\mathrm{d}M}{\mathrm{d}t} \sim \sigma_{\mathrm{SB}} A T_H^4$，其中 $\sigma_{\mathrm{SB}} \sim \frac{k_B^4}{\hbar^3}$，$A = 16\pi G_N^2 M^2$，$T_H^4 \sim \frac{\hbar^4}{G_N^4 M^4 k_B^4}$。代入消去 $k_B$：

$$-\frac{\mathrm{d}M}{\mathrm{d}t} \sim \frac{k_B^4}{\hbar^3}\cdot G_N^2 M^2 \cdot \frac{\hbar^4}{G_N^4 M^4 k_B^4} = \frac{\hbar}{G_N^2 M^2}.$$

分离变量积分 $\int_0^M M'^2\,\mathrm{d}M' \sim \frac{\hbar}{G_N^2}\tau_{\mathrm{evap}}$，得蒸发寿命标度：

$$\tau_{\mathrm{evap}} \sim \frac{G_N^2 M^3}{\hbar} \quad \left(\text{恢复 }c\text{：}\tau_{\mathrm{evap}} \sim \frac{G_N^2 M^3}{\hbar c^4}\right).$$

（精确计入单种无质量光子灰体因子后系数约为 $5120\pi$，太阳质量黑洞寿命约 $10^{67}$ 年，远超宇宙年龄；但质量 $\sim 10^{12}\,\mathrm{kg}$ 的原初黑洞会在当今蒸发殆尽。）

**（b）反射盒中的微正则稳定性条件（Hawking 1976）。**

设盒内为无质量玻色辐射，由 $E_{\mathrm{rad}} = \alpha V (k_B T_{\mathrm{rad}})^4$（对光子气体 $\alpha = \frac{\pi^2}{15\hbar^3}$），其熵为

$$S_{\mathrm{rad}}(E_{\mathrm{rad}}) = \frac{4}{3}k_B (\alpha V)^{1/4} E_{\mathrm{rad}}^{3/4}.$$

直接求关于能量的一、二阶导数：

$$\frac{\partial S_{\mathrm{rad}}}{\partial E_{\mathrm{rad}}} = k_B(\alpha V)^{1/4} E_{\mathrm{rad}}^{-1/4} = \frac{1}{T_{\mathrm{rad}}}, \qquad \frac{\partial^2 S_{\mathrm{rad}}}{\partial E_{\mathrm{rad}}^2} = -\frac{1}{4 E_{\mathrm{rad}} T_{\mathrm{rad}}}.$$

对黑洞，$S_{\mathrm{BH}}(M) = \frac{4\pi G_N k_B}{\hbar} M^2$，其一、二阶导数为

$$\frac{\partial S_{\mathrm{BH}}}{\partial M} = \frac{8\pi G_N k_B}{\hbar}M = \frac{1}{T_H}, \qquad \frac{\partial^2 S_{\mathrm{BH}}}{\partial M^2} = \frac{8\pi G_N k_B}{\hbar} = +\frac{1}{M T_H}.$$

在总能量 $E_{\mathrm{tot}} = M + E_{\mathrm{rad}}$ 固定的微正则系综里，把 $S_{\mathrm{tot}}(M) = S_{\mathrm{BH}}(M) + S_{\mathrm{rad}}(E_{\mathrm{tot}} - M)$ 视为 $M$ 的函数：

1. **平衡条件（一阶导数为零）**：

$$\frac{\mathrm{d}S_{\mathrm{tot}}}{\mathrm{d}M} = \frac{1}{T_H} - \frac{1}{T_{\mathrm{rad}}} = 0 \;\Longrightarrow\; T_H = T_{\mathrm{rad}} \equiv T.$$

2. **稳定性条件（熵取局域极大，二阶导数为负）**：

$$\frac{\mathrm{d}^2 S_{\mathrm{tot}}}{\mathrm{d}M^2} = \frac{\partial^2 S_{\mathrm{BH}}}{\partial M^2} + \frac{\partial^2 S_{\mathrm{rad}}}{\partial E_{\mathrm{rad}}^2} = \frac{1}{MT} - \frac{1}{4 E_{\mathrm{rad}} T} \lt 0 \;\Longleftrightarrow\; \frac{1}{M} \lt \frac{1}{4 E_{\mathrm{rad}}} \;\Longleftrightarrow\; E_{\mathrm{rad}} \lt \frac{1}{4}M.$$

物理诠释极其清晰：辐射热容为 $C_{\mathrm{rad}} = 4E_{\mathrm{rad}}/T \gt 0$，上述条件等价于 $C_{\mathrm{rad}} \lt \lvert C_{\mathrm{BH}}\rvert$。若黑洞涨落并吐出微小热量 $\delta Q$，由于辐射热容更小，辐射升温幅度超过黑洞升温幅度（$\Delta T_{\mathrm{rad}} \gt \Delta T_H$），热量立即倒流回黑洞，系统回归稳定！反之若盒子太大导致 $E_{\mathrm{rad}} \gt \frac{1}{4}M$，黑洞将不可逆地完全蒸发成纯辐射（或不断吞噬辐射长大）。$\square$

</details>

**5.** （a）对一般静态球对称黑洞 $\mathrm{d}s^2 = -f(r)\mathrm{d}t^2 + f(r)^{-1}\mathrm{d}r^2 + r^2\mathrm{d}\Omega^2$（$f(r_H) = 0, f'(r_H) \gt 0$），通过 Wick 转动与无锥奇点条件证明 $T_H = \frac{\hbar f'(r_H)}{4\pi k_B}$；（b）对欧几里得 Schwarzschild 解，计算减去平直背景后的 GHY 边界作用量 $I_E(\beta) = \frac{\beta^2}{16\pi G_N}$，并从 $Z \approx e^{-I_E/\hbar}$ 推导出平均能量 $\langle E\rangle = M$ 与熵 $S = \frac{k_B A}{4G_N\hbar}$。

<details markdown="1"><summary>点击显示答案</summary>

**（a）一般静态黑洞的无锥奇点温度。**

作 Wick 转动 $t = -i\tau$，得 $\mathrm{d}s_E^2 = f(r)\mathrm{d}\tau^2 + f(r)^{-1}\mathrm{d}r^2 + r^2\mathrm{d}\Omega^2$。在视界 $r_H$ 附近展开 $f(r) = f'(r_H)(r - r_H) + O((r-r_H)^2)$。令固有径向坐标满足

$$\mathrm{d}\rho = \frac{\mathrm{d}r}{\sqrt{f'(r_H)(r - r_H)}} \;\Longrightarrow\; \rho = \frac{2\sqrt{r - r_H}}{\sqrt{f'(r_H)}}, \qquad r - r_H = \frac{1}{4}f'(r_H)\rho^2.$$

代入 $f(r)\mathrm{d}\tau^2 + f(r)^{-1}\mathrm{d}r^2$：

$$\mathrm{d}s_E^2\Big\rvert_{(\tau,r)} \approx \mathrm{d}\rho^2 + \frac{1}{4}\left(f'(r_H)\right)^2 \rho^2\,\mathrm{d}\tau^2 = \mathrm{d}\rho^2 + \rho^2\,\mathrm{d}\!\left(\frac{f'(r_H)}{2}\tau\right)^2.$$

原点 $\rho = 0$ 无锥奇点要求角坐标 $\frac{f'(r_H)}{2}\tau$ 以 $2\pi$ 为周期，即 $\beta = \frac{4\pi}{f'(r_H)}$。由 $T_H = \frac{\hbar}{k_B\beta}$ 得

$$T_H = \frac{\hbar f'(r_H)}{4\pi k_B}.$$

**（b）Schwarzschild 欧几里得作用量（Gibbons–Hawking 计算）。**

在欧几里得签名下，带背景减除的 Einstein–Hilbert + GHY 作用量（第 10 章）为

$$I_E = -\frac{1}{16\pi G_N}\int_{\mathcal{M}}\sqrt{g_E}\,R\,\mathrm{d}^4x - \frac{1}{8\pi G_N}\int_{\partial\mathcal{M}}\sqrt{h}\,(K - K_0)\,\mathrm{d}^3x.$$

真空解满足 $R = 0$，体块积分消失。取半径为 $r = R \gg r_s$ 的大球面边界 $\partial\mathcal{M} = S^1_\beta \times S^2_R$：

- 诱导度规 $\mathrm{d}s_{\partial\mathcal{M}}^2 = f(R)\mathrm{d}\tau^2 + R^2\mathrm{d}\Omega^2$，体积元 $\sqrt{h} = \sqrt{f(R)}\,R^2\sin\theta$。
- 向外单位法矢 $n^\mu = (0, \sqrt{f(R)}, 0, 0)$，外曲率迹为

$$K = \nabla_\mu n^\mu = \frac{1}{\sqrt{g_E}}\partial_r\left(\sqrt{g_E}\,n^r\right) = \frac{1}{r^2}\partial_r\left(r^2\sqrt{f(r)}\right)\Big\rvert_{r=R} = \frac{2\sqrt{f(R)}}{R} + \frac{f'(R)}{2\sqrt{f(R)}}.$$

- 嵌入平直欧几里得空间（$f = 1$）且具有相同边界诱导度规时的外曲率为 $K_0 = \frac{2}{R}$。

用 $f(R) = 1 - \frac{2G_NM}{R}$ 做大 $R$ 展开（$\sqrt{f} = 1 - \frac{G_NM}{R} + O(R^{-2})$，$f' = \frac{2G_NM}{R^2}$）：

$$\sqrt{h}\left(K - K_0\right) = R^2\sin\theta\left(\frac{2f - 2\sqrt{f}}{R} + \frac{f'}{2}\right) = R^2\sin\theta\left(-\frac{2G_NM}{R^2} + \frac{G_NM}{R^2} + O(R^{-3})\right) = -G_NM\sin\theta + O(R^{-1}).$$

在 $\tau \in [0, \beta]$ 与球面 $S^2$ 上积分并取 $R \to \infty$：

$$I_E = -\frac{1}{8\pi G_N}\left(-4\pi G_N M \beta\right) = \frac{1}{2}\beta M.$$

利用无锥奇点条件 $\beta = 8\pi G_N M$（即 $M = \frac{\beta}{8\pi G_N}$），把 $I_E$ 写成热力学控制变量 $\beta$ 的函数：

$$I_E(\beta) = \frac{\beta^2}{16\pi G_N}.$$

令 $\tilde{\beta} \equiv \frac{1}{k_B T} = \frac{\beta}{\hbar}$，配分函数鞍点近似给出 $-\ln Z \approx \frac{I_E}{\hbar} = \frac{\hbar\tilde{\beta}^2}{16\pi G_N}$。由此计算平均能量与熵：

$$\langle E\rangle = -\frac{\partial\ln Z}{\partial\tilde{\beta}} = \frac{\partial I_E}{\partial\beta} = \frac{\beta}{8\pi G_N} = M,$$

$$S = k_B\left(\tilde{\beta}\langle E\rangle + \ln Z\right) = \frac{k_B}{\hbar}\left(\beta\frac{\partial I_E}{\partial\beta} - I_E\right) = \frac{k_B}{\hbar}\left(\beta M - \frac{1}{2}\beta M\right) = \frac{k_B}{2\hbar}\left(8\pi G_N M^2\right) = \frac{4\pi G_N M^2 k_B}{\hbar} = \frac{k_B A}{4G_N\hbar}. \quad \square$$

</details>

## 参考

- **Carroll**, *Spacetime and Geometry*：§6.3（Killing 视界与表面引力）、§6.7（黑洞力学四定律与热力学类比）、§9.5–9.6（Hawking 效应与黑洞熵概要）。
- **Wald**, *General Relativity*：§12.5（表面引力、第零/第一/第二定律的严格几何证明）、§14.3–14.4（Hawking 效应、广义第二定律与黑洞热力学）。
- **Wald**, *Quantum Field Theory in Curved Spacetime and Black Hole Thermodynamics*：第 5–7 章（黑洞热力学与 Wald 熵的权威专著）。
- **Poisson**, *A Relativist's Toolkit*：§5.5（黑洞力学定律与 Killing 视界计算细节）。
- **原始文献**：J. M. Bardeen, B. Carter, S. W. Hawking, *The Four Laws of Black Hole Mechanics*, Commun. Math. Phys. 31, 161 (1973)；J. D. Bekenstein, Phys. Rev. D 7, 2333 (1973)；S. W. Hawking, Commun. Math. Phys. 43, 199 (1975)；G. W. Gibbons & S. W. Hawking, Phys. Rev. D 15, 2752 (1977)。
- **本仓库上下游**：上游见[第 6 章（Schwarzschild 解）](06-schwarzschild.md)、[第 8 章（零超曲面几何）](08-null-hypersurface-geometry.md)、[第 10 章（带边界作用量）](10-boundary-terms-action.md)、[第 12 章（协变相空间与守恒荷）](12-covariant-phase-space.md)与[热统书](../../thermal-physics/README.md)；下游见 [QFT 书第 9 阶段第 1 篇（弯曲时空量子场论与半经典引力）](../../qft-sm/docs/stage-09-algebraic-quantum-gravity/01-qft-curved-spacetime-semiclassical.md)与[第 4 篇（零锥正则量子引力与黑洞熵）](../../qft-sm/docs/stage-09-algebraic-quantum-gravity/04-null-canonical-gravity-black-hole-entropy.md)。
