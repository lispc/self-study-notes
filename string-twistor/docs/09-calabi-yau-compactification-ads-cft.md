# Calabi–Yau 紧化、AdS/CFT 对偶与黑洞微观熵

> **路线图位置**：弦论、共形场论与扭量几何 · 第三部分（弦论、D-膜与全息对偶）· 第 9 章
> **前置知识**：[第 1 章 2D CFT（Cardy 公式）](./01-two-dimensional-cft.md)、[第 2 章 超对称与 BPS 态](./02-supersymmetry-high-dim-spinors.md)、[第 6–8 章（玻色弦、超弦与 D-膜）](./08-d-branes-dualities-m-theory.md)、[代数几何第 10–11 章（Hodge 菱形、Calabi–Yau 与镜像对称）](../../algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)、[QFT 第 7 阶段（$\mathcal{N}=4$ SYM）](../../qft-sm/docs/stage-07-amplitudes/02-n4-sym-hydrogen-atom.md)、[广义相对论第 13 章（黑洞热力学）](../../general-relativity/docs/13-black-hole-thermodynamics.md)。
> **学习目标**：掌握 10D $\to$ 4D 的 **Calabi–Yau 紧化字典**（$h^{1,1}, h^{2,1}$ 模场、粒子代数 $\frac{1}{2}\lvert\chi\rvert$、镜像对称的物理本质与通量景观）；从 $N$ 层 D3-膜的开/闭弦双重视角导出 **Maldacena $\mathrm{AdS}_5/\mathrm{CFT}_4$ 全息对偶**（GKPW 字典、$\Delta(\Delta-4)=m^2 L^2$、Ryu–Takayanagi 纠缠熵）；亲手走完 **Strominger–Vafa（1996）极值黑洞微观熵计数**——用 2D CFT Cardy 公式算出 $S_{\mathrm{micro}} = 2\pi\sqrt{Q_1 Q_5 n}$，与 Bekenstein–Hawking 面积熵 $A/4G_5$ 系数分毫不差！

---

## 1. 一句话总结

**这是全书三大线索（复代数几何、2D 共形场论、D-膜与超引力）的总汇流：三维 Calabi–Yau 流形用纯拓扑数 $h^{1,1}, h^{2,1}, \chi$ 编织四维粒子物理；重合 D3-膜的开/闭弦双重视角诞生了无需微扰的量子引力定义——$\mathrm{AdS}_5/\mathrm{CFT}_4$ 全息对偶；而 D1–D5 系统的 Cardy 熵计数则人类史上首次精确从微观量子态数出了宏观黑洞面积熵 $S = A/4G_N$！**

---

## 2. Calabi–Yau 紧化（10D $\to$ 4D）：拓扑即物理

超弦要求 $D = 10$ 维时空，而我们只看见 $4$ 维！Candelas–Horowitz–Strominger–Witten（1985）的标准紧化方案是将时空分解为乘积：

$$M_{10} = \mathbb{R}^{1,3} \times X_6,$$

其中 $X_6$ 是一个尺度极小的紧致 $6$ 维流形。

### 2.1 为何必须是三维 Calabi–Yau 流形？

由[第 2 章](./02-supersymmetry-high-dim-spinors.md)与[代数几何第 11 章](../../algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)的三位一体定理：
- 若要求四维保留最小手性超对称 **$\mathcal{N} = 1$**（在杂化 $E_8\times E_8$ 弦中），$X_6$ 上必须存在恰好 $1$ 个全局协变常旋量 $\nabla_m \eta = 0$；
- 这迫使 6 维内空间的黎曼和乐群 $\operatorname{Hol}(g) \subseteq \mathrm{SO}(6)$ 收缩至 **$\mathrm{SU}(3)$**；
- 由丘成桐证明的 Calabi 猜想，这精确等价于 **$X_6$ 是带有 $c_1(X_6) = 0$ 的三维 Calabi–Yau 流形**（同时自动解出真空爱因斯坦方程 $R_{mn} = 0$！）！

### 2.2 四维低能物理词典：Hodge 数直接数出粒子！

把 10 维无质量场在 $X_6$ 上做 Kaluza–Klein 展开，四维无质量粒子（零模）精确对应 $X_6$ 上的**调和 $(p,q)$-形式**——即 **Hodge 数 $h^{1,1}$ 与 $h^{2,1}$**！

| $X_6$ 的几何/拓扑数据 | 四维低能有效场论中的物理对应 |
| --- | --- |
| Kähler 模空间（$h^{1,1}$ 维） | $h^{1,1}$ 个无质量标量模场（控制 $X_6$ 内 $2$-周期与整体体积大小） |
| 复结构模空间（$h^{2,1}$ 维） | $h^{2,1}$ 个无质量标量模场（控制 $X_6$ 的几何形状与 $3$-周期大小） |
| 杂化 $E_8\times E_8$ 标准嵌入（$E_8\to E_6\times \mathrm{SU}(3)$） | $h^{2,1}$ 个 $\mathbf{27}$ 手性代 + $h^{1,1}$ 个 $\overline{\mathbf{27}}$ 反手性代 |
| **欧拉示性数 $\chi(X_6) = 2(h^{1,1}-h^{2,1})$** | **净手性物质代数 $= \frac{1}{2}\lvert \chi(X_6)\rvert = \lvert h^{1,1} - h^{2,1}\rvert$！** |
| Type IIA 在 $X_6$ $\leftrightarrow$ Type IIB 在 $X_6^\vee$ | **镜像对称的物理本质**：给出完全相同的四维 $\mathcal{N}=2$ 物理！ |

（五次超曲面 $\mathbb{CP}^4[5]$ 算出 $\chi = -200 \implies \frac{1}{2}\lvert\chi\rvert = 100$ 代物质！这启发了弦论学家寻找 $\lvert\chi\rvert = 6$ 的三维 CY 流形——如著名的 **Tian–Yau 三维流形**——恰好给出宇宙中观察到的 **3 代夸克与轻子**！）

> **通量紧化（Flux Compactification）与弦论景观**：纯几何 CY 紧化留下上百个无质量的标量“模场”（未观测到任何对应的长程第五力！）。通过在 $X_6$ 的 3-周期上打开量子化的 RR 与 NS-NS 3-形式**通量** $\int_{\Sigma_3} F_3 = N_F \in \mathbb{Z}$（Giddings–Kachru–Polchinski，2001），就能生成标量势 $V$ 钉死（stabilize）全部复结构模与伸缩子，再配 KKLT 非微扰效应给出正宇宙学常数 $\Lambda \gt 0$ 的亚稳态真空——同时因通量整数组合极其庞大，诞生了著名的 **$10^{500}$ 弦论景观（landscape）**与持续至今的沼泽地（swampland）争论。

---

## 3. Maldacena $\mathrm{AdS}_5/\mathrm{CFT}_4$ 对偶（1997）

如果说 Calabi–Yau 紧化连接了弦论与粒子物理，那么 **Juan Maldacena（1997）** 发现的 **AdS/CFT 对偶**则直接实现了 ’t Hooft 与 Susskind 的**全息原理（Holographic Principle）**——第一次给出了量子引力的**完整非微扰定义**！

### 3.1 $N$ 张 D3-膜的开/闭弦双重视角

在 10 维 Type IIB 超弦中，把 **$N$ 张平行 D3-膜**叠放在 $\mathbb{R}^{1,3} \subset \mathbb{R}^{1,9}$ 上。取低能解耦极限 $\alpha' \to 0$（同时保持 $g_s$ 与 $N$ 固定），用**两种截然不同的物理视角**观察这同一堆膜：

**视角一：弱耦合开弦（$g_s N \ll 1$）——规范场论！**
由[第 8 章](./08-d-branes-dualities-m-theory.md)，膜上的无质量开弦正是 **4 维 $\mathcal{N} = 4$ $\mathrm{SU}(N)$ 超对称 Yang–Mills 理论**（[QFT 7.2](../../qft-sm/docs/stage-07-amplitudes/02-n4-sym-hydrogen-atom.md)！，精确共形不变，耦合常数满足 $g_{\mathrm{YM}}^2 = 4\pi g_s$），与远处自由传播的 10D 闭弦引力子在低能下彻底解耦。

**视角二：强耦合闭弦 / 超引力（$g_s N \gg 1$）——弯曲时空 $\mathrm{AdS}_5\times S^5$！**
$N$ 张重 D3-膜携带巨大质量与 RR 荷，弯曲周围的 10 维时空，给出 **D3-膜黑膜超引力精确解**：

$$\mathrm{d}s^2 = H(r)^{-1/2}\big(-\mathrm{d}t^2 + \mathrm{d}\mathbf{x}_3^2\big) + H(r)^{1/2}\big(\mathrm{d}r^2 + r^2\mathrm{d}\Omega_5^2\big), \qquad H(r) := 1 + \frac{L^4}{r^4},$$

其中特征曲率半径满足：

$$\boxed{\;L^4 = 4\pi g_s N\,\alpha'^2 = \lambda\,\alpha'^2, \qquad \lambda := g_{\mathrm{YM}}^2 N \text{（'t Hooft 耦合）}!}$$

站在远离膜的观测者看来，掉进深处**近视界喉道（$r \ll L$）**的任何高能闭弦激发都会遭受无限引力红移而变成低能态！丢掉 $H(r)$ 里的常数 $1$（$H(r) \approx L^4/r^4$），度规瞬间裂成直积：

$$\boxed{\;\mathrm{d}s^2 = \underbrace{\frac{r^2}{L^2}\big(-\mathrm{d}t^2 + \mathrm{d}\mathbf{x}_3^2\big) + \frac{L^2}{r^2}\,\mathrm{d}r^2}_{\mathrm{AdS}_5\text{（半径 }L\text{ 的 5 维反 de Sitter 空间）}} \;+\; \underbrace{L^2\,\mathrm{d}\Omega_5^2}_{S^5\text{（半径 }L\text{ 的 5 维球面）}}!}$$

把两条视角同时剥离出共同的自由 10D 闭弦后，**Maldacena 提出震撼世纪的猜想**：

$$\boxed{\;\text{4D }\mathcal{N}=4\text{ }\mathrm{SU}(N)\text{ SYM（无引力！）} \;\equiv\; \text{Type IIB 超弦在 }\mathrm{AdS}_5\times S^5\text{ 上（含完整量子引力！）}}$$

### 3.2 全息字典与强弱对偶奇迹

1. **为什么之前没发现？因为它是强弱对偶！**
   检验控制微扰展开的参数：
   - **规范场论微扰好算**：要求 ’t Hooft 耦合 **$\lambda = g_{\mathrm{YM}}^2 N \ll 1$**；
   - **经典爱因斯坦引力好算**：要求曲率半径远大于弦长 **$L/\ell_s = \lambda^{1/4} \gg 1 \iff \lambda \gg 1$**（且抑制量子引力圈图需 $g_s \sim \lambda/N \ll 1 \iff N \to \infty$）！
   两者恰好**互补**——它把物理学史上最难算的“强耦合非微扰规范场论”，变成了教科书级的“经典弱弯曲爱因斯坦超引力”！

2. **对称性严丝合缝匹配**：
   - $\mathrm{AdS}_5$ 的等距群 $\mathrm{SO}(4,2)$ = 4 维 Minkowski 时空的**共形群 $\mathrm{SO}(4,2)$**！
   - $S^5$ 的旋转群 $\mathrm{SO}(6) \cong \mathrm{SU}(4)$ = 4D $\mathcal{N}=4$ SYM 的 **$R$-对称群 $\mathrm{SU}(4)_R$**！
   - 両边甚至都拥有精确的 $\mathrm{SL}(2,\mathbb{Z})$ $S$-对偶（IIB 的 $\tau = C_0 + i/g_s$ = SYM 的复规范耦合 $\tau = \frac{\theta}{2\pi} + \frac{4\pi i}{g_{\mathrm{YM}}^2}$！）！

3. **GKPW 全息生成泛函字典（Gubser–Klebanov–Polyakov & Witten，1998）**：

$$\boxed{\;Z_{\mathrm{CFT}}\big[\phi_0\big] := \left\langle \exp\!\left(\int \mathrm{d}^4 x\,\phi_0(x)\,\mathcal{O}(x)\right)\right\rangle_{\mathrm{CFT}} = Z_{\mathrm{gravity}}\big[\phi\rvert_{\partial\mathrm{AdS}} = \phi_0\big]!}$$

边界上每个共形维数为 $\Delta$ 的单迹规范不变算符 $\mathcal{O}(x)$ 一一对应 $\mathrm{AdS}_5$ 体内的一个质量为 $m$ 的动力学场 $\phi(x, z)$（令 $z := L^2/r$ 为 Poincaré 半径，$z \to 0$ 是边界！），其质量-维数关系（解 Klein–Gordon 方程在 $z\to 0$ 的渐近行为 $\phi \sim z^{4-\Delta}\phi_0 + z^\Delta\langle\mathcal{O}\rangle$！）精确为：

$$\boxed{\;\Delta(\Delta - d) = m^2 L^2 \qquad (d = 4 \text{ 时 } \Delta = 2 + \sqrt{4 + m^2 L^2})!}$$

4. **全息纠缠熵（Ryu–Takayanagi，2006）**：在边界 CFT 中取一个空间子区域 $A$，它的量子纠缠熵 $S_A = -\operatorname{Tr}(\rho_A\ln\rho_A)$ 精确等于 $\mathrm{AdS}$ 体空间里**锚定在 $\partial A$ 上的极小面积余维-2 曲面 $\gamma_A$ 的面积除以 $4G_N$**：

$$S_A = \frac{\mathrm{Area}(\gamma_A)}{4 G_N}!$$

（这把 Bekenstein–Hawking 黑洞面积律推广到了一般量子纠缠，直接催生了“**时空从量子纠缠中涌现（It from Qubit）**”的当代前沿！）

---

## 4. Strominger–Vafa 黑洞微观熵（1996）：第一次数出 $S = \frac{A}{4G_N}$！

在[广义相对论第 13 章](../../general-relativity/docs/13-black-hole-thermodynamics.md)里，Bekenstein 与 Hawking 发现黑洞拥有宏观热力学熵 $S_{\mathrm{BH}} = \frac{A_H}{4G_N}$，但它究竟在数哪些**微观量子态**？

1996 年 **Andrew Strominger 与 Cumrun Vafa** 利用刚刚诞生的 D-膜与 BPS 护盾（[第 2、8 章](./08-d-branes-dualities-m-theory.md)），**人类历史上第一次精确算出了黑洞的微观态个数，连前面的系数 $\frac{1}{4}$ 都分毫不差！**

### 4.1 构造 5 维极值 BPS 黑洞（D1–D5–P 系统）

将 Type IIB 超弦紧化在 $K3 \times S^1$ 上（得到 **5 维**宏观时空！这里 $K3$ 体积很小，$S^1$ 半径为 $R$）：
- 放置 **$Q_1$ 张 D1-膜**包裹圆 $S^1$；
- 放置 **$Q_5$ 张 D5-膜**包裹整个 $K3 \times S^1$；
- 沿圆 $S^1$ 注入 **$n$ 单位**左行 Kaluza–Klein 动量（$P = n/R$）！

### 4.2 强耦合宏观引力侧：Bekenstein–Hawking 面积熵

当 $g_s Q_1, g_s Q_5, g_s^2 n \gg 1$ 时，这堆膜塌缩成一颗 5 维宏观极值 **Reissner–Nordström 类黑洞**，其视界面积 $A_H$（由 $S^3$ 半径导出）与 5 维牛顿常数 $G_5$ 精确给出：

$$\boxed{\;S_{\mathrm{BH}} = \frac{A_H}{4 G_5} = 2\pi\sqrt{Q_1 Q_5 n}!}$$

（令人惊叹：所有的连续模参数——$g_s$、$R$、$K3$ 体积 $V_4$——在比值 $A_H / (4G_5)$ 中**全部神奇抵消**，只剩下三个纯粹的整数量子荷 $Q_1, Q_5, n$！）

### 4.3 弱耦合微观 D-膜侧：2D CFT Cardy 公式一击命中！

现在把弦耦合调到极小 $g_s \to 0$！黑洞蒸发成一堆生活在 $S^1$ 上弱耦合的 D1–D5 束缚态。因为这是一个 $\frac{1}{8}$-BPS 饱和态（[第 2 章](./02-supersymmetry-high-dim-spinors.md)），**它的简并度（微观态数）受到超对称量子护盾保护，绝不随 $g_s$ 变化！**

1. **计算有效二维 CFT 的中心荷 $c$**：D1–D5 系统的低能激发等价于一个定义在圆 $S^1$ 上、目标空间为 **$Q_1 Q_5$ 个点的对称积轨道空间 $\mathrm{Sym}^{Q_1 Q_5}(K3)$**（即 $K3$ 的 $Q_1 Q_5$ 阶 Hilbert 概形，复维数 $2 Q_1 Q_5$！）的 $\mathcal{N}=(4,4)$ 二维 SCFT！
   - 每一份自由超多重态含 $4$ 个玻色子（$c = 4$）+ $4$ 个费米子（$c = 4\times\frac{1}{2} = 2$），共 $c = 4 + 2 = \mathbf{6}$！
   - 共有 $Q_1 Q_5$ 份（大荷极限下），总中心荷精确为：

$$\boxed{\;c = 6\, Q_1 Q_5!}$$

2. **动量量子数即左行 Virasoro 能级 $L_0 = n$**！
3. **直接代入[第 1 章](./01-two-dimensional-cft.md)自检题 5 亲手推出的 Cardy 公式** $S_{\mathrm{Cardy}} = 2\pi\sqrt{\frac{c}{6} L_0}$：

$$\boxed{\;S_{\mathrm{micro}} = 2\pi\sqrt{\frac{6\, Q_1 Q_5}{6} \cdot n} = 2\pi\sqrt{Q_1 Q_5 n} \equiv S_{\mathrm{BH}}!}$$

**$\mathbf{2\pi\sqrt{Q_1 Q_5 n} = 2\pi\sqrt{Q_1 Q_5 n}}$！** 从拓扑学、复几何（K3）、2D CFT 模不变性（Cardy 公式）、超对称（BPS 保护）、D-膜到广义相对论黑洞视界面积——整座仓库的物理与数学在这一行公式里完美合龙！

---

## 小结

- **Calabi–Yau 紧化**：10D $\to$ 4D 保留 $\mathcal{N}=1$ 超对称精确锁定三维 CY 流形 $X_6$；$h^{1,1}, h^{2,1}$ 决定模场个数，净物质代数 $= \frac{1}{2}\lvert\chi\rvert$，镜像对称给出等价物理，通量紧化稳定模场并生出景观。
- **$\mathrm{AdS}_5/\mathrm{CFT}_4$ 对偶**：$N$ 张 D3-膜的低能极限同时表现为 4D $\mathcal{N}=4$ $\mathrm{SU}(N)$ SYM 与 $\mathrm{AdS}_5\times S^5$ 上的 Type IIB 超弦；强弱互补（$\lambda = L^4/\alpha'^2$），GKPW 公式给出 $\Delta(\Delta-4)=m^2 L^2$，Ryu–Takayanagi 将纠缠熵化为极小面积。
- **Strominger–Vafa 黑洞熵**：D1–D5–P 系统的 2D CFT 中心荷 $c = 6Q_1Q_5$、$L_0 = n$，套用 Cardy 公式得 $S_{\mathrm{micro}} = 2\pi\sqrt{Q_1Q_5 n}$，精确命中 5 维极值黑洞的 Bekenstein–Hawking 面积熵 $A_H/4G_5$！

---

## 自检问题

1. **在 $\mathrm{AdS}_{d+1}$ Poincaré 坐标 $\mathrm{d}s^2 = \frac{L^2}{z^2}\big(\mathrm{d}z^2 + \eta_{\mu\nu}\mathrm{d}x^\mu\mathrm{d}x^\nu\big)$ 中，解标量场的无质量/有质量 Klein–Gordon 方程 $(\Box - m^2)\phi = 0$ 在靠近边界 $z \to 0$ 处的渐近幂律解 $\phi \sim z^\Delta$，亲手推出质量-共形维数公式 $\Delta(\Delta - d) = m^2 L^2$（及 Breitenlohner–Freedman 稳定性下界 $m^2 L^2 \ge -d^2/4$）！**

<details markdown="1">
<summary>点击显示答案</summary>

计算度规行列式与逆度规：$\sqrt{-g} = (L/z)^{d+1}$，$g^{zz} = z^2/L^2$。因此径向部分拉普拉斯算子为：

$$\frac{1}{\sqrt{-g}}\partial_z\!\big(\sqrt{-g}\, g^{zz}\partial_z\phi\big) = \left(\frac{z}{L}\right)^{d+1}\partial_z\!\left(\left(\frac{L}{z}\right)^{d-1}\partial_z\phi\right) = \frac{z^{d+1}}{L^2}\partial_z\!\big(z^{1-d}\partial_z\phi\big).$$

代入幂律试探解 $\phi(z, x) = z^\Delta \phi_0(x)$（靠近 $z \to 0$ 时边界导数项 $z^2\partial_\mu^2\phi \sim z^{\Delta+2}$ 相比径向项 $z^\Delta$ 高两阶可忽略！）：

$$\frac{z^{d+1}}{L^2}\,\partial_z\big(\Delta z^{\Delta - d}\big) = \frac{\Delta(\Delta - d)}{L^2}\, z^\Delta = m^2 z^\Delta!$$

消去 $z^\Delta$ 立得：

$$\Delta(\Delta - d) = m^2 L^2 \implies \Delta_\pm = \frac{d}{2} \pm \sqrt{\frac{d^2}{4} + m^2 L^2}!$$

要求共形维数 $\Delta$ 为实数（否则理论出现快子不稳定性），根号内必须非负，立刻得出著名的 **Breitenlohner–Freedman（BF）界**：

$$m^2 L^2 \ge -\frac{d^2}{4}$$

（在反 de Sitter 弯曲时空里，轻微的**负**质量平方只要高于 $-d^2/(4L^2)$ 竟然依然完全稳定！）。

</details>

2. **核验为什么 $X_6 = \mathbb{CP}^4[5]$（$h^{1,1}=1,\; h^{2,1}=101$）在标准嵌入杂化 $E_8\times E_8$ 紧化里给出 $100$ 代净手性物质，而它著名的“商流形”（除以一个无不动点 $\mathbb{Z}_5\times\mathbb{Z}_5$ 群）能把欧拉示性数大幅砍小到 $\chi = -8$（4 代物质）！**

<details markdown="1">
<summary>点击显示答案</summary>

1. 对于五次超曲面 $X = \mathbb{CP}^4[5]$，我们在[代数几何第 11 章](../../algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)已精确算出 $\chi(X) = 2(1 - 101) = -200$！故净手性物质代数为 $\frac{1}{2}\lvert\chi(X)\rvert = \mathbf{100}$ 代（$101$ 个 $\mathbf{27}$ 减 $1$ 个 $\overline{\mathbf{27}}$）。
2. 若一个阶为 $\lvert G\rvert$ 的有限群 $G$ 在 $X$ 上**自由作用（无任何不动点！）**，则商流形 $Y = X/G$ 仍是光滑 Calabi–Yau 3-流形，且由拓扑覆盖空间性质，欧拉示性数精确除以群阶：

$$\chi(X / G) = \frac{\chi(X)}{\lvert G\rvert}!$$

对 Fermat 五次超曲面（含特殊参数变形），存在自由作用的 $\mathbb{Z}_5 \times \mathbb{Z}_5$ 群（阶为 $25$！例如 $g_1\colon Z_j \mapsto \zeta_5^j Z_j$ 与 $g_2\colon Z_j \mapsto Z_{j+1 \bmod 5}$）。因此商流形 $Y$ 的欧拉示性数为：

$$\chi(Y) = \frac{-200}{25} = \mathbf{-8} \implies \text{净代数} = \frac{8}{2} = \mathbf{4\text{ 代}}!$$

（同时它是非单连通的 $\pi_1(Y) = \mathbb{Z}_5\times\mathbb{Z}_5$，允许通过 Wilson 线把 $E_6$ 进一步破缺成标准模型规范群！）

</details>

3. **在 Strominger–Vafa 黑洞熵公式中，检验 5 维极值黑洞视界面积确实能把连续参数 $(g_s, R, V_4)$ 全消干净得到 $S_{\mathrm{BH}} = 2\pi\sqrt{Q_1 Q_5 n}$！（提示：三个谐函数给出 $A_H \propto \sqrt{r_1^2 r_5^2 r_n^2}$，其中 $r_1^2 \propto \frac{g_s \ell_s^6 Q_1}{V_4}$, $r_5^2 \propto g_s \ell_s^2 Q_5$, $r_n^2 \propto \frac{g_s^2 \ell_s^8 n}{R^2 V_4}$，而 5D 牛顿常数 $G_5 = \frac{G_{10}}{2\pi R V_4} \propto \frac{g_s^2 \ell_s^8}{R V_4}$！）**

<details markdown="1">
<summary>点击显示答案</summary>

把三个特征半径平方相乘：

$$r_1^2 r_5^2 r_n^2 \;\propto\; \left(\frac{g_s \ell_s^6 Q_1}{V_4}\right)\!\big(g_s \ell_s^2 Q_5\big)\!\left(\frac{g_s^2 \ell_s^8 n}{R^2 V_4}\right) = \frac{g_s^4 \ell_s^{16}}{R^2 V_4^2}\, Q_1 Q_5 n!$$

开平方得到 5 维黑洞 $S^3$ 视界面积 $A_H^{(5)} = 2\pi^2 \sqrt{r_1^2 r_5^2 r_n^2}$（$S^1$ 长度 $2\pi R$ 与 $K3$ 体积 $V_4$ 已在 5D 约化中吸收进 $G_5$）：

$$A_H^{(5)} \;\propto\; \frac{g_s^2 \ell_s^8}{R V_4}\,\sqrt{Q_1 Q_5 n}.$$

现在除以 $4 G_5 \propto \frac{g_s^2 \ell_s^8}{R V_4}$：

$$S_{\mathrm{BH}} = \frac{A_H}{4 G_5} \;\propto\; \frac{g_s^2 \ell_s^8 / (R V_4)}{g_s^2 \ell_s^8 / (R V_4)}\,\sqrt{Q_1 Q_5 n} = \sqrt{Q_1 Q_5 n}!$$

**连续参数 $g_s, \ell_s, R, V_4$ 的幂次全部逐一精准抵消**，只剩下纯粹的整数荷乘积 $\sqrt{Q_1 Q_5 n}$！（计入所有 $2\pi$ 归一化常数，精确等于 $2\pi\sqrt{Q_1 Q_5 n}$！）

</details>

4. **对照第 3 节的 $\mathrm{AdS}_5/\mathrm{CFT}_4$，检验为什么当 $N$ 固定、把 ’t Hooft 耦合 $\lambda$ 从 $1000$ 降到 $0.01$ 时，引力侧的微扰弦论（$\alpha'$ 展开）会彻底失效，而规范场论侧的费曼图微扰展开反而变得无比精确？**

<details markdown="1">
<summary>点击显示答案</summary>

AdS$_5\times S^5$ 的曲率半径 $L$ 与弦长 $\ell_s = \sqrt{\alpha'}$ 之比由核心字典给出：

$$\frac{L}{\ell_s} = \lambda^{1/4} \implies \frac{\alpha'}{L^2} = \frac{1}{\sqrt{\lambda}}!$$

引力侧低能超引力近似要求曲率足够小（高阶曲率修正 $\alpha' R \sim \alpha'/L^2 \ll 1$），即 $\lambda \gg 1$！
- 当 $\lambda = 1000$ 时，$\alpha'/L^2 \approx 0.032 \ll 1$，经典爱因斯坦引力极度精确；但 SYM 规范场论圈展开因子 $\lambda/(4\pi^2) \approx 25 \gg 1$，费曼图彻底发散崩溃！
- 当 $\lambda = 0.01$ 时，$\alpha'/L^2 = 10 \gg 1$，**AdS 空间比一根弦本身还细，曲率大到爆表**，超引力近似完全失效（必须算完整的量子弦论！）；但 SYM 圈展开因子 $\lambda/(4\pi^2) \approx 2.5\times 10^{-4} \ll 1$，微扰费曼图精确到惊人！

这完美诠释了 AdS/CFT 是一座真正的**强弱对偶桥**。

</details>

5. **结合[第 1 章](./01-two-dimensional-cft.md)的 2D CFT Cardy 公式与 Ryu–Takayanagi 公式，验证 $\mathrm{AdS}_3/\mathrm{CFT}_2$ 中单区间纠缠熵的著名公式 $S_A = \frac{c}{3}\ln\!\left(\frac{\ell}{\epsilon}\right)$（其中 $\ell$ 是边界区间长度，$\epsilon$ 是紫外截断，$c = \frac{3L}{2G_3}$ 是 Brown–Henneaux 中心荷）！**

<details markdown="1">
<summary>点击显示答案</summary>

在 $\mathrm{AdS}_3$ 固定时间切片（双曲平面 $\mathbb{H}^2$，度规 $\mathrm{d}s^2 = \frac{L^2}{z^2}(\mathrm{d}z^2 + \mathrm{d}x^2)$）上，锚定在边界两点 $x = -\ell/2$ 与 $x = +\ell/2$ 上的**极小面积余维-2 曲面**就是一条**双曲测地线**——即圆心在原点、半径为 $R = \ell/2$ 的半圆 $x = R\cos\theta,\; z = R\sin\theta$（$\theta \in [\theta_0, \pi-\theta_0]$，紫外截断 $z = \epsilon$ 对应 $\sin\theta_0 = \epsilon/R \ll 1 \implies \theta_0 \approx \frac{2\epsilon}{\ell}$）！

直接积分双曲弧长（注意 $\mathrm{d}x^2 + \mathrm{d}z^2 = R^2\mathrm{d}\theta^2$）：

$$\mathrm{Area}(\gamma_A) = \int_{\theta_0}^{\pi - \theta_0} \frac{L}{R\sin\theta}\, R\,\mathrm{d}\theta = L \int_{\theta_0}^{\pi-\theta_0} \frac{\mathrm{d}\theta}{\sin\theta} = 2L \left[-\ln\tan\frac{\theta}{2}\right]_{\theta_0}^{\pi/2} = -2L\ln\tan\frac{\theta_0}{2}!$$

因 $\theta_0 \approx \frac{2\epsilon}{\ell} \ll 1$，故 $\tan(\theta_0/2) \approx \frac{\theta_0}{2} \approx \frac{\epsilon}{\ell}$！代入得：

$$\mathrm{Area}(\gamma_A) \approx 2L \ln\!\left(\frac{\ell}{\epsilon}\right).$$

套用 Ryu–Takayanagi 公式并代入 Brown–Henneaux 中心荷 $c = \frac{3L}{2G_3} \implies \frac{L}{2G_3} = \frac{c}{3}$：

$$S_A = \frac{\mathrm{Area}(\gamma_A)}{4G_3} = \frac{L}{2G_3}\ln\!\left(\frac{\ell}{\epsilon}\right) = \frac{c}{3}\ln\!\left(\frac{\ell}{\epsilon}\right)!$$

（精确命中 Calabrese–Cardy 在 2D CFT 中用复制技巧算出的普适纠缠熵公式！）

</details>

---

## 参考

- K. Becker, M. Becker & J. H. Schwarz, *String Theory and M-Theory*, Cambridge University Press (2007), Ch. 9–11（CY 紧化、通量景观、黑洞熵与 AdS/CFT）。
- M. Ammon & J. Erdmenger, *Gauge/Gravity Duality*, Cambridge University Press (2015), Ch. 4–5（AdS/CFT 与全息字典最现代全面的教材）。
- A. Strominger & C. Vafa, *Microscopic Origin of the Bekenstein–Hawking Entropy*, Phys. Lett. B 379 (1996), 99–104 [hep-th/9601029]（里程碑原著，极短极震撼）。
- J. Maldacena, *The Large N Limit of Superconformal Field Theories and Supergravity*, Int. J. Theor. Phys. 38 (1999), 1113 [hep-th/9711200]（引用最高的理论物理论文之一）。
