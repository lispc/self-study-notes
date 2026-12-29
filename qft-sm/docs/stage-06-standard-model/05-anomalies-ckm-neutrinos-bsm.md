# 反常相消、味物理、中微子与超出标准模型：精细结构与未解地图

> 路线图位置：第 6 阶段（标准模型本身）· 第 5 篇（选学深化）
> 前置知识：第 4 阶段（[QED](../stage-04-qft-core/05-qed.md)、[一圈重整化](../stage-04-qft-core/06-one-loop-renormalization.md)、[路径积分](../stage-04-qft-core/07-path-integral.md)）、第 5 阶段（[整体对称与规范对称](../stage-05-symmetry-group-theory/02-global-vs-gauge-symmetry.md)、[自发破缺与 Higgs 机制](../stage-05-symmetry-group-theory/03-ssb-goldstone-higgs.md)）、本阶段前四篇（尤其是 [电弱统一](02-electroweak-unification.md) 与 [标准模型拉氏量](04-standard-model-lagrangian.md)）。
> 学习目标：理解量子反常的微扰与路径积分本质，亲手验算标准模型全部 6 组规范/引力反常的奇迹相消与电荷量子化；掌握三代味混合中 CKM 矩阵、CP 破坏与 GIM 机制的构造；推导中微子真空振荡与 Type-I 跷跷板机制；厘清强 CP 问题、轴子方案及通往超出标准模型（BSM）物理的五大核心难题。

---

**单位约定**：全文采用自然单位 $\hbar = c = 1$、闵可夫斯基度规 $\eta = \mathrm{diag}(+1,-1,-1,-1)$，超荷采用 Gell-Mann–西岛关系 $Q = T_3 + Y$（与本阶段前文一致）；四维全反对称张量采用 Schwartz 惯例 $\epsilon_{0123} = +1$（即 $\epsilon^{0123} = -1$），对偶场强定义为 $\tilde F^{\mu\nu} = \tfrac{1}{2}\epsilon^{\mu\nu\rho\sigma}F_{\rho\sigma}$。

## 1. 一句话总结

**标准模型并非把任意手征费米子随手拼在一起就能自洽的拉氏量：量子反常相消把夸克与轻子的量子数死死锁在一起（甚至锁定了氢原子的电中性），三代 Yukawa 矩阵的对角化错位自然催生了 CKM 混合与 CP 破坏，而中微子振荡、强 CP 精细调节、暗物质、重子不对称、等级问题与量子引力则共同画出了标准模型作为低能有效理论的精确边界。**

## 2. 量子反常：经典对称性的量子破缺

经典场论中，作用量的连续对称性由诺特定理保证对应流守恒。但在量子场论中，**即使经典作用量严格对称，正规化后的圈图或路径积分测度仍可能破坏这一对称性**——这种纯粹由量子效应引发的对称性破缺称为**量子反常**（anomaly）。

### 2.1 ABJ 轴矢流反常与三角图

考虑单个无质量 Dirac 费米子与外电磁场 $A_\mu$ 的耦合 $\mathcal{L} = \bar\psi i\gamma^\mu(\partial_\mu - ie A_\mu)\psi$。它在两类整体 $\mathrm{U}(1)$ 变换下经典不变：

$$\mathrm{U}(1)_V:\;\psi \to e^{i\alpha}\psi \implies J^\mu = \bar\psi\gamma^\mu\psi, \qquad \mathrm{U}(1)_A:\;\psi \to e^{i\alpha\gamma^5}\psi \implies J_5^\mu = \bar\psi\gamma^\mu\gamma^5\psi.$$

经典运动方程给出 $\partial_\mu J^\mu = 0$ 与 $\partial_\mu J_5^\mu = 0$（若有质量则 $\partial_\mu J_5^\mu = 2im\bar\psi\gamma^5\psi$）。在量子层面，检验轴矢流 $J_5^\mu$ 在两个背景光子下的矩阵元 $\langle \gamma(k_1,\varepsilon_1)\,\gamma(k_2,\varepsilon_2) \rvert J_5^\mu(0) \lvert 0\rangle$ 需要计算一对交叉的费米子一圈**三角图**（AVV 图，一个轴矢顶点 $\gamma^\mu\gamma^5$ 与两个矢量顶点 $\gamma^\nu, \gamma^\rho$）。

关键的数学危机来自该圈积分的**线性发散**（幂次计数：3 条费米子传播子贡献 $p^{-3}$，积分测度 $d^4p$ 给出线性发散）。对线性发散积分平移圈动量 $p \to p + a$ 并不等价，会多出一个**有限的表面项**（平移反常）。于是矢量 Ward 恒等式 $k_1^\nu\mathcal{M}_{\mu\nu\rho} = k_2^\rho\mathcal{M}_{\mu\nu\rho} = 0$ 与轴矢 Ward 恒等式 $(k_1+k_2)^\mu\mathcal{M}_{\mu\nu\rho} = 0$ 无法同时满足！由于电磁 $\mathrm{U}(1)_V$ 是规范对称性，必须通过选择动量路由或规范不变正规化（如 Pauli–Villars）严格保全矢量流守恒，其代价是轴矢流获得精确的非零散度——这就是 **Adler–Bell–Jackiw（ABJ）反常**：

$$\boxed{\;\partial_\mu J_5^\mu = \frac{e^2}{16\pi^2}\,\epsilon^{\mu\nu\rho\sigma}F_{\mu\nu}F_{\rho\sigma} = \frac{e^2}{8\pi^2}\,F_{\mu\nu}\tilde F^{\mu\nu} = \frac{e^2}{2\pi^2}\,\mathbf{E}\cdot\mathbf{B}\;}$$

（若费米子带电荷 $Q$，右边乘以 $Q^2$；若有质量 $m$，再加经典项 $2im\bar\psi\gamma^5\psi$）。**Adler–Bardeen 定理**进一步证明，ABJ 反常系数在微扰论中是一圈精确的，所有高圈修正严格为零。

### 2.2 Fujikawa 路径积分视角：测度雅可比

Fujikawa（1979）揭示了反常最深刻的几何根源：**反常不在作用量里，而在路径积分测度 $\mathcal{D}\psi\,\mathcal{D}\bar\psi$ 里**。做局域手征变换 $\psi(x)\to e^{i\alpha(x)\gamma^5}\psi(x)$、$\bar\psi(x)\to \bar\psi(x)e^{i\alpha(x)\gamma^5}$，经典作用量一阶变分为 $\delta S = -\int d^4x\,\alpha(x)\,\partial_\mu J_5^\mu$。转向欧氏时空，把旋量按厄米 Dirac 算符 $i\slashed D_E$ 的完备本征函数展开：

$$i\slashed D_E\,\phi_n(x) = \lambda_n\,\phi_n(x), \qquad \psi(x) = \sum_n a_n\phi_n(x), \qquad \bar\psi(x) = \sum_n \bar b_n\phi_n^\dagger(x).$$

因为 Grassmann 积分变量的变换雅可比是矩阵行列式的**倒数**，且 $\psi$ 与 $\bar\psi$ 的手征变换相位同号，测度变化为

$$\mathcal{D}\psi'\,\mathcal{D}\bar\psi' = (\det C)^{-2}\,\mathcal{D}\psi\,\mathcal{D}\bar\psi = \mathcal{D}\psi\,\mathcal{D}\bar\psi\,\exp\!\left(-2i\int d^4x\,\alpha(x)\,\mathcal{A}(x)\right),$$

其中反常密度 $\mathcal{A}(x) = \sum_n \phi_n^\dagger(x)\gamma^5\phi_n(x)$ 是形如 $\infty\times 0$ 的未定义级数，必须以**规范不变的热核截断** $\exp(-\lambda_n^2/M^2)$ 正规化后再取 $M\to\infty$：

$$\mathcal{A}(x) = \lim_{M\to\infty}\sum_n \phi_n^\dagger(x)\,\gamma^5\,e^{-(i\slashed D_E)^2/M^2}\,\phi_n(x) = \lim_{M\to\infty}\int\frac{d^4k_E}{(2\pi)^4}\,\mathrm{Tr}\!\left[\gamma^5\,e^{-k_E^2/M^2}\,e^{\frac{e}{2M^2}\sigma_E^{\mu\nu}F^E_{\mu\nu}}\right].$$

此处用了算符恒等式 $(i\slashed D_E)^2 = -D_E^2 - \tfrac{e}{2}\sigma_E^{\mu\nu}F^E_{\mu\nu}$（$\sigma^{\mu\nu}=\tfrac{i}{2}[\gamma^\mu,\gamma^\nu]$）。因为 $\mathrm{Tr}(\gamma^5) = \mathrm{Tr}(\gamma^5\sigma^{\mu\nu}) = 0$，指数展开到 $F^2$ 阶才首次非零；动量积分给出 $M^4/(16\pi^2)$，恰好与 $(1/M^2)^2$ 抵消，留下与截断 $M$ 无关的有限常数，转回闵氏时空即得 $\partial_\mu J_5^\mu = 2\mathcal{A}(x) = \tfrac{e^2}{16\pi^2}\epsilon^{\mu\nu\rho\sigma}F_{\mu\nu}F_{\rho\sigma}$。

更妙的是，对 $\mathcal{A}(x)$ 在全时空积分，非零本征态 $(\phi_n, \gamma^5\phi_n)$ 成对正交抵消，只剩零模贡献 $\int d^4x\,\mathcal{A}(x) = n_+ - n_-$（右手零模数减左手零模数）——这正是数学中的 **Atiyah–Singer 指标定理**。反常的拓扑本质也直白解释了为何它不受高圈微扰修正。

### 2.3 整体反常 vs 规范反常

量子反常的物理后果取决于被破坏的是**整体对称性**还是**规范对称性**：

- **整体反常（物理可观测）**：对称性不被规范化，反常不会破坏理论自洽性，反而能预言本该被经典对称性禁止的衰变。最著名的例子是中性 $\pi$ 介子衰变 $\pi^0 \to \gamma\gamma$：在手征极限下，同位旋轴矢流 $J_5^{3\mu} = \tfrac{1}{2}(\bar u\gamma^\mu\gamma^5 u - \bar d\gamma^\mu\gamma^5 d)$ 若守恒将严重压低 $\pi^0\to\gamma\gamma$（Sutherland–Veltman 定理），而电磁三角反常给出非零系数 $S = N_c(\tfrac{1}{2}Q_u^2 - \tfrac{1}{2}Q_d^2) = N_c/6$，由此算出衰变宽度
  $$\Gamma(\pi^0\to\gamma\gamma) = \frac{\alpha^2 m_\pi^3}{64\pi^3 f_\pi^2}\left(\frac{N_c}{3}\right)^2 \approx 7.7\ \mathrm{eV}\quad(N_c = 3),$$
  与实验值 $7.8\ \mathrm{eV}$ 精准吻合（若 $N_c=1$ 则小 9 倍），成为夸克具有三种色的铁证。
- **规范反常（致命毒药，必须为零）**：规范对称性本质上是剔除非物理自由度（规范玻色子纵向/类时负模极化）的冗余约束。一旦规范流出现反常，Ward–Takahashi / Slavnov–Taylor 恒等式失效，非物理极化态无法从 $S$ 矩阵解耦，理论的**幺正性与可重整性彻底崩溃**。

对一般手征规范理论，把所有右手 Weyl 费米子取电荷共轭写成左手 Weyl 场 $\psi_L^c = C\bar\psi_R^T$（处于共轭表示 $\bar R$ 且超荷反号），由三角图反常系数可得**规范反常相消的充要条件**：

$$\boxed{\;\mathcal{A}^{abc} \equiv \sum_{\text{所有左手 Weyl 场}}\mathrm{Tr}\big(\{T^a, T^b\}\,T^c\big) = 0\;}$$

对所有规范群生成元三元组 $(T^a, T^b, T^c)$ 都必须成立。

## 3. 标准模型的反常相消奇迹与电荷量子化

把标准模型**一代**全部 15 个手征费米子统一改写为**左手 Weyl 场**，列出它们在 $\mathrm{SU}(3)_C\times\mathrm{SU}(2)_L\times\mathrm{U}(1)_Y$ 下的表示（注意 $u_R \to u_R^c$ 变为反色三重态 $\bar{\mathbf{3}}$ 且 $Y$ 反号）：

| 左手 Weyl 场 | $\mathrm{SU}(3)_C$ | $\mathrm{SU}(2)_L$ | $Y_L$ | 自由度计数 |
|---|---|---|---|---|
| $Q_L = (u_L, d_L)^T$ | $\mathbf{3}$ | $\mathbf{2}$ | $+1/6$ | $3\times 2 = 6$ |
| $u_R^c$ | $\bar{\mathbf{3}}$ | $\mathbf{1}$ | $-2/3$ | $3\times 1 = 3$ |
| $d_R^c$ | $\bar{\mathbf{3}}$ | $\mathbf{1}$ | $+1/3$ | $3\times 1 = 3$ |
| $L_L = (\nu_L, e_L)^T$ | $\mathbf{1}$ | $\mathbf{2}$ | $-1/2$ | $1\times 2 = 2$ |
| $e_R^c$ | $\mathbf{1}$ | $\mathbf{1}$ | $+1$ | $1\times 1 = 1$ |

### 3.1 全部六组反常的逐项验算

因 $\mathrm{SU}(N)$ 生成元无迹 $\mathrm{Tr}(T^a)=0$，形如 $[\mathrm{SU}(3)]^2\mathrm{SU}(2)$、$[\mathrm{U}(1)_Y]^2\mathrm{SU}(3)$、$[\mathrm{U}(1)_Y]^2\mathrm{SU}(2)$ 等单非阿贝尔插脚的三角图自动为零；对 $\mathrm{SU}(2)$，泡利矩阵满足 $\{\sigma^i,\sigma^j\}=2\delta^{ij}$，故 $[\mathrm{SU}(2)_L]^3 \propto \delta^{ij}\mathrm{Tr}(\sigma^k)=0$ 在微扰论中也自动为零。真正非平凡的约束共有 **6 组**：

1. **$[\mathrm{SU}(3)_C]^3$**：共轭表示 $\bar{\mathbf{3}}$ 的生成元为 $-(T^a)^*$，反常系数 $A(\bar{\mathbf{3}}) = -A(\mathbf{3})$。对 $Q_L$（2 个弱分量）与 $u_R^c, d_R^c$ 求和：
   $$\mathcal{A}_{[\mathrm{SU}(3)]^3} \propto 2\,A(\mathbf{3}) + A(\bar{\mathbf{3}}) + A(\bar{\mathbf{3}}) = (2 - 1 - 1)\,A(\mathbf{3}) = 0.$$
   物理上，QCD 是左右对称的矢量型理论，天然无色反常。

2. **$[\mathrm{SU}(3)_C]^2\mathrm{U}(1)_Y$**：二次 Dynkin 指标满足 $\mathrm{Tr}_{\mathbf{3}}(T^aT^b)=\mathrm{Tr}_{\bar{\mathbf{3}}}(T^aT^b)=\tfrac{1}{2}\delta^{ab}$（同号），故要求所有色三重态超荷之和为零：
   $$\sum_{\text{色三重态}} Y_L = 2\left(+\frac{1}{6}\right) + \left(-\frac{2}{3}\right) + \left(+\frac{1}{3}\right) = \frac{1}{3} - \frac{2}{3} + \frac{1}{3} = 0.$$

3. **$[\mathrm{SU}(2)_L]^2\mathrm{U}(1)_Y$**：对所有弱二重态求超荷和（$Q_L$ 有 $N_c=3$ 种色，$L_L$ 有 1 份）：
   $$\sum_{\text{弱二重态}} Y_L = N_c\left(+\frac{1}{6}\right) + \left(-\frac{1}{2}\right) = \frac{3}{6} - \frac{1}{2} = 0.$$
   **惊人之处**：夸克部分（$+1/2$）与轻子部分（$-1/2$）**各自并不为零**，唯独夸克与轻子成代配对且 $N_c=3$ 时才精确抵消！

4. **$[\mathrm{U}(1)_Y]^3$**：对全部 15 个左手场求 $Y_L^3$ 之和：
   $$\sum_L Y_L^3 = 6\left(\frac{1}{6}\right)^3 + 3\left(-\frac{2}{3}\right)^3 + 3\left(\frac{1}{3}\right)^3 + 2\left(-\frac{1}{2}\right)^3 + 1(+1)^3 = \frac{1 - 32 + 4 - 9 + 36}{36} = 0.$$
   拆开看，夸克总贡献为 $-3/4$，轻子总贡献为 $+3/4$，再次跨部门精准抵消！

5. **混合引力反常 $[\text{grav}]^2\mathrm{U}(1)_Y$**：两个引力子与一个 $B_\mu$ 规范玻色子的三角图，要求引力背景下的规范不变性，系数正比于全部超荷的线性之和：
   $$\sum_L Y_L = 6\left(\frac{1}{6}\right) + 3\left(-\frac{2}{3}\right) + 3\left(\frac{1}{3}\right) + 2\left(-\frac{1}{2}\right) + 1(+1) = (1 - 2 + 1) + (-1 + 1) = 0.$$

6. **Witten $\mathrm{SU}(2)_L$ 整体反常（非微扰）**：虽然 $[\mathrm{SU}(2)_L]^3$ 在微扰三角图中为零，但四维同伦群 $\pi_4(\mathrm{SU}(2)) = \mathbb{Z}_2$ 非平凡。Witten（1982）证明，在拓扑非平凡的大规范变换下，单个左手 $\mathrm{SU}(2)$ 二重态的费米子行列式会反号 $\det(i\slashed D)\to -\det(i\slashed D)$，导致配分函数恒为零而理论无定义。因此理论自洽要求左手 $\mathrm{SU}(2)_L$ 二重态总数必为**偶数**。标准模型一代恰好有 $N_c + 1 = 3 + 1 = 4$ 个二重态（偶数）——夸克（3 个）与轻子（1 个）缺一不可！

此外，反常是**逐代独立相消**的（$c,s,\mu,\nu_\mu$ 与 $t,b,\tau,\nu_\tau$ 各自成套）；正是 1977 年底夸克 $b$ 发现后，反常相消直接预言了顶夸克 $t$ 必须存在。若加入右手中微子 $\nu_R$，因它是规范完全单态 $(\mathbf{1},\mathbf{1},0)$，对全部 6 组反常贡献皆为零，丝毫不破坏相消。

### 3.2 反常相消锁定电荷量子化

更深一层，上述超荷并不是"凑巧抵消"的——把 $Y_Q, Y_u, Y_d, Y_L, Y_e$（分别指 $Q_L, u_R, d_R, L_L, e_R$ 的超荷）当成 5 个未知数，只需联立上述条件即可几乎唯一解出所有电荷：

- 由 $[\mathrm{SU}(3)]^2\mathrm{U}(1)_Y$ 得 $Y_u + Y_d = 2Y_Q$；
- 由 $[\mathrm{SU}(2)]^2\mathrm{U}(1)_Y$ 得 $Y_L = -3Y_Q$；
- 由 $[\text{grav}]^2\mathrm{U}(1)_Y$ 得 $6Y_Q - 3(Y_u+Y_d) + 2Y_L - Y_e = 0 \implies Y_e = 2Y_L = -6Y_Q$；
- 代入 $[\mathrm{U}(1)_Y]^3$ 化简（完整代数推导见自检题 1）得到 $(Y_u - Y_Q)^2 = 9Y_Q^2$，即 $(Y_u, Y_d) = (4Y_Q, -2Y_Q)$（另一支仅是 $u\leftrightarrow d$ 互换标签）。

一旦用希格斯超荷 $Y_H = Y_L - Y_e = 3Y_Q = +1/2$ 设定 $\mathrm{U}(1)_Y$ 单位刻度，便立即锁定 $Y_Q = \tfrac{1}{6}$、$Q_u = +\tfrac{2}{3}$、$Q_d = -\tfrac{1}{3}$、$Q_e = -1$、$Q_\nu = 0$。于是质子电荷 $Q_p = 2Q_u + Q_d = +1$ 与电子电荷严格满足

$$\boxed{\;Q_p + Q_e = 0\;}$$

宏观物质保持电中性（实验精度优于 $10^{-21}$），本质上是手征规范理论量子自洽性的直接推论！

## 4. 味混合、CKM 矩阵、CP 破坏与 GIM 机制

反常相消允许存在任意多套相同的费米子代，但自然界选择了三代（$N_g = 3$）。多代结构使 Yukawa 耦合升级为 $3\times 3$ 复矩阵，从而打开了味物理与 CP 破坏的大门。

### 4.1 Yukawa 矩阵的奇异值分解与 CKM 矩阵的诞生

在弱相互作用本征态（带撇号）下，三代夸克的 Yukawa 拉氏量为

$$\mathcal{L}_{\mathrm{Yukawa}}^{q} = -\sum_{i,j=1}^{3}\!\left(Y^d_{ij}\,\bar Q'_{L,i} H d'_{R,j} + Y^u_{ij}\,\bar Q'_{L,i}\tilde H u'_{R,j}\right) + \mathrm{h.c.}$$

电弱破缺 $\langle H\rangle = (0, v/\sqrt{2})^T$ 后生成两个一般的 $3\times 3$ 复质量矩阵 $M^u = \tfrac{v}{\sqrt{2}}Y^u$、$M^d = \tfrac{v}{\sqrt{2}}Y^d$。由线性代数的**奇异值分解**（双幺正变换），任意复矩阵皆可用一对幺正矩阵对角化为非负实对角阵：

$$U_{uL}^\dagger M^u U_{uR} = \mathrm{diag}(m_u, m_c, m_t), \qquad U_{dL}^\dagger M^d U_{dR} = \mathrm{diag}(m_d, m_s, m_b).$$

定义物理质量本征态 $u'_{L,R} = U_{uL,R}\,u_{L,R}$、$d'_{L,R} = U_{dL,R}\,d_{L,R}$。代回标准模型拉氏量的所有动能项与中性流相互作用项（胶子、光子、$Z$ 玻色子）：

$$\bar u'_L \gamma^\mu u'_L = \bar u_L (U_{uL}^\dagger U_{uL})\gamma^\mu u_L = \bar u_L \gamma^\mu u_L, \qquad \bar d'_L \gamma^\mu d'_L = \bar d_L (U_{dL}^\dagger U_{dL})\gamma^\mu d_L = \bar d_L \gamma^\mu d_L.$$

由于幺正矩阵满足 $U^\dagger U = \mathbb{1}$，**树图阶不存在任何改变夸克味的中性流（FCNC）**。但弱带电流把上型左手夸克与下型左手夸克耦合在一起，两组对角化基的**错位**无法抵消：

$$\mathcal{L}_{\mathrm{CC}} = \frac{g}{\sqrt{2}}\,W^+_\mu\,\bar u'_L \gamma^\mu d'_L + \mathrm{h.c.} = \frac{g}{\sqrt{2}}\,W^+_\mu\,\bar u_L \gamma^\mu\,V_{\mathrm{CKM}}\,d_L + \mathrm{h.c.}, \qquad \boxed{\;V_{\mathrm{CKM}} \equiv U_{uL}^\dagger U_{dL}\;}$$

这就是 **Cabibbo–Kobayashi–Maskawa（CKM）混合矩阵**，它是一个 $3\times 3$ 幺正矩阵，描述弱带电流跨代跃迁的振幅权重。

### 4.2 参数计数：为何三代是 CP 破坏的门槛

一般 $N_g\times N_g$ 幺正矩阵有 $N_g^2$ 个实参数，可拆为 $\tfrac{1}{2}N_g(N_g-1)$ 个正交转动角（与 $\mathrm{SO}(N_g)$ 同维）与 $\tfrac{1}{2}N_g(N_g+1)$ 个相位。我们还可以对质量本征态作独立相位重定义 $u_i\to e^{i\alpha_i}u_i$、$d_j\to e^{i\beta_j}d_j$（同时旋转对应的右手场以保持实质量不变），这使矩阵元变换为 $V_{ij}\to e^{i(\beta_j - \alpha_i)}V_{ij}$。因全体夸克同转一个公共相位 $\alpha_i = \beta_j = \theta$（即重子数 $\mathrm{U}(1)_B$）不改变 $V_{ij}$，故只能消去 **$2N_g - 1$** 个独立相位。余下的不可消除物理相位个数为

$$\boxed{\;N_{\text{angle}} = \frac{N_g(N_g-1)}{2}, \qquad N_{\text{phase}} = \frac{N_g(N_g+1)}{2} - (2N_g - 1) = \frac{(N_g-1)(N_g-2)}{2}\;}$$

结果惊人：

- **$N_g = 2$**：仅 1 个 Cabibbo 角（$\theta_C \approx 13^\circ$），**0 个相位**——两代夸克模型里 CKM 矩阵可化为纯实正交阵，完全没有 CP 破坏！
- **$N_g = 3$**：恰好 **3 个混合角**（$\theta_{12}, \theta_{23}, \theta_{13}$）与 **1 个不可消除的 CP 破坏相位 $\delta_{\mathrm{KM}}$**！

为什么不可消除的复相位等于 CP 破坏？在 CP 变换下，算符 $W^+_\mu \bar u_i \gamma^\mu P_L d_j$ 与 $W^-_\mu \bar d_j \gamma^\mu P_L u_i$ 互换，但耦合系数 $V_{ij}$ 本身不取复共轭；与拉氏量中的厄米共轭项 $V_{ij}^* W^-_\mu \bar d_j\gamma^\mu P_L u_i$ 比对，CP 守恒要求存在某种夸克相位约定使全部 $V_{ij} = V_{ij}^*$。因此当 $N_{\text{phase}}\ge 1$ 且 $\sin\delta_{\mathrm{KM}}\neq 0$ 时，弱相互作用必然破坏 CP 对称性。1973 年小林诚与益川敏英正是为了解释 1964 年中性 K 介子衰变中发现的 CP 破坏，大胆预言了当时尚未发现的第三代夸克（$t, b$）。

### 4.3 幺正三角、Jarlskog 不变量与 GIM 机制

CKM 矩阵的幺正性 $V^\dagger V = \mathbb{1}$ 给出 6 个非对角正交关系，其中 $d$、$b$ 两列正交方程在复平面上构成最著名的**幺正三角**（三条边量级相当，便于 B 介子工厂精确检验）：

$$V_{ud}V_{ub}^* + V_{cd}V_{cb}^* + V_{td}V_{tb}^* = 0.$$

为了衡量与夸克相位约定无关的 CP 破坏强度，Jarlskog（1985）定义了相位重定义不变量 $J$：

$$\mathrm{Im}\!\left(V_{ij}V_{kl}V_{il}^*V_{kj}^*\right) = J\sum_{m,n}\epsilon_{ikm}\epsilon_{jln}.$$

在标准 PDG 参数化下（简记 $c_{ij}=\cos\theta_{ij}, s_{ij}=\sin\theta_{ij}$），

$$J = c_{12}c_{23}c_{13}^2\,s_{12}s_{23}s_{13}\,\sin\delta_{\mathrm{KM}} \approx 3.0\times 10^{-5}.$$

可以证明（自检题 3），6 个幺正三角尽管形状各异，但**面积完全相同，皆等于 $\lvert J\rvert/2$**。只要任一混合角为零、$\sin\delta_{\mathrm{KM}}=0$，或任意两个同电荷夸克质量简并（此时可在简并子空间再作旋转消去相位），CP 破坏就全部消失。

虽然树图阶无 FCNC，一圈图（如 $K^0\text{–}\bar K^0$ 混合或 $K_L\to\mu^+\mu^-$ 的箱形图）仍可通过交换一对 $W^\pm$ 和内部上型夸克 $u, c, t$ 诱发 $\Delta S = 2$ 或 $\Delta S = 1$ 的 FCNC。一圈振幅正比于 $\sum_{q=u,c,t} V_{qd}^*V_{qs}\,f(m_q^2/M_W^2)$。利用幺正性 $\sum_q V_{qd}^*V_{qs} = 0$，函数展开中与夸克质量无关的常数项 $f(0)$ 精确抵消！在两代近似下（$V_{ud}^*V_{us} = -V_{cd}^*V_{cs} = \cos\theta_C\sin\theta_C$），振幅被强烈压低为

$$\mathcal{M}_{\mathrm{FCNC}} \propto \cos\theta_C\sin\theta_C\!\left[f\!\left(\frac{m_c^2}{M_W^2}\right) - f\!\left(\frac{m_u^2}{M_W^2}\right)\right] \sim \frac{m_c^2 - m_u^2}{M_W^2}.$$

这就是 **GIM 机制**（Glashow–Iliopoulos–Maiani, 1970）：它不仅解释了 $K_L\to\mu^+\mu^-$ 衰变分支比为何极小，更促使物理学家在 1974 年 $J/\psi$ 发现前就成功预言了粲夸克的质量 $m_c \sim 1.5\ \mathrm{GeV}$。

## 5. 中微子振荡、Majorana 质量与跷跷板机制

### 5.1 中微子真空振荡与 PMNS 矩阵

原版标准模型不含右手中微子 $\nu_R$，因此写不出 Dirac 质量项；同时 $L_L$ 带超荷 $Y=-1/2$ 且是弱二重态，也写不出可重整（量纲 $\le 4$）的 Majorana 质量项。然而大气中微子（Super-Kamiokande, 1998）与太阳中微子（SNO, 2001）实验确凿观测到了**中微子味振荡**——中微子必有非零质量且存在味混合！

与夸克类似，弱本征态 $\lvert \nu_\alpha\rangle$（$\alpha = e,\mu,\tau$）是质量本征态 $\lvert \nu_i\rangle$（$i=1,2,3$）的幺正叠加，混合矩阵称为 **PMNS 矩阵** $U$（由 $\nu_{\alpha L} = \sum_i U_{\alpha i}\nu_{iL}$，产生算符 $\bar\nu_i$ 携带共轭因子 $U_{\alpha i}^*$）：

$$\lvert \nu_\alpha(0)\rangle = \sum_{i=1}^{3} U_{\alpha i}^*\,\lvert \nu_i\rangle.$$

对超相对论中微子（动量 $p \approx E \gg m_i$），各质量本征态能量为 $E_i = \sqrt{p^2+m_i^2} \approx E + \tfrac{m_i^2}{2E}$，经距离 $L \approx t$ 传播后演化为 $\lvert \nu_\alpha(L)\rangle = \sum_i U_{\alpha i}^* e^{-iE_i L}\lvert \nu_i\rangle$。投影到味态 $\langle\nu_\beta\rvert$ 并取模方，定义 $\Delta m_{ij}^2 \equiv m_i^2 - m_j^2$，便得到一般的**三味真空振荡公式**：

$$P(\nu_\alpha\to\nu_\beta) = \delta_{\alpha\beta} - 4\sum_{i\gt j}\mathrm{Re}(U_{\alpha i}^*U_{\beta i}U_{\alpha j}U_{\beta j}^*)\sin^2\!\left(\frac{\Delta m_{ij}^2 L}{4E}\right) + 2\sum_{i\gt j}\mathrm{Im}(U_{\alpha i}^*U_{\beta i}U_{\alpha j}U_{\beta j}^*)\sin\!\left(\frac{\Delta m_{ij}^2 L}{2E}\right).$$

最后一项在反中微子振荡（$U\to U^*$）中反号，正是轻子扇区 CP 破坏的直接探针。在两味近似下（$\alpha\neq\beta$，混合角 $\theta$），上式退化为简洁的经典公式：

$$\boxed{\;P(\nu_\alpha\to\nu_\beta) = \sin^2(2\theta)\,\sin^2\!\left(\frac{\Delta m^2 L}{4E}\right) = \sin^2(2\theta)\,\sin^2\!\left(1.27\,\frac{\Delta m^2[\mathrm{eV}^2]\,L[\mathrm{km}]}{E[\mathrm{GeV}]}\right)\;}$$

振荡实验测得两个独立的质量平方差 $\Delta m_{21}^2 \approx 7.5\times 10^{-5}\ \mathrm{eV}^2$、$\lvert\Delta m_{32}^2\rvert \approx 2.5\times 10^{-3}\ \mathrm{eV}^2$（提示最重中微子质量至少 $\sim 0.05\ \mathrm{eV}$），且 PMNS 混合角远大于近乎对角的 CKM 矩阵（$\theta_{12}\approx 33^\circ, \theta_{23}\approx 45^\circ, \theta_{13}\approx 8.6^\circ$）。

### 5.2 Dirac 质量、Majorana 质量与 Weinberg 五维算符

给中微子赋予质量有两条截然不同的路线：

- **纯 Dirac 质量**：引入标准模型规范单态 $\nu_R$ 并强制轻子数 $L$ 守恒，写下 Yukawa 项 $-y_\nu\bar L_L\tilde H\nu_R + \mathrm{h.c.}$，得 $m_\nu = y_\nu v/\sqrt{2}$。此法虽合法，却需要人为设定 $y_\nu \lesssim 10^{-12}$，比电子 Yukawa 还小 6 个数量级，毫无解释力。
- **Majorana 质量与 Weinberg 五维算符**：中微子不带任何守恒规范荷（电中性、色单态），它**可以是自己的反粒子**（Majorana 费米子，满足 $\nu^c = C\bar\nu^T = \nu$）。仅用标准模型原有场（$L_L$ 与 $H$），无需添加任何新低能粒子，允许写下的**唯一**规范不变五维有效算符（Weinberg, 1979）为
  $$\boxed{\;\mathcal{L}_5 = -\frac{c_{ij}}{\Lambda}\,\big(\overline{L_{L,i}^c}\,\tilde H^*\big)\big(\tilde H^\dagger L_{L,j}\big) + \mathrm{h.c.}\;}$$
  （常简记为 $\frac{1}{\Lambda}(LH)(LH)$，其中 $L$ 与 $H$ 用 $\epsilon_{ab}$ 缩并成 $\mathrm{SU}(2)_L$ 单态且总超荷 $-\tfrac{1}{2}+\tfrac{1}{2}=0$）。该算符破坏轻子数 $\Delta L = 2$，电弱破缺后直接生成微小 Majorana 质量 $m_\nu \sim c v^2/\Lambda$。顺带一提，若中微子是 Majorana 粒子，其质量项破坏相位旋转自由度，三代 PMNS 矩阵比 CKM 多出 **2 个 Majorana 相位**（不进真空振荡，但影响无中微子双 $\beta$ 衰变 $0\nu\beta\beta$）。

### 5.3 Type-I 跷跷板机制（Seesaw）

Weinberg 五维算符最自然的紫外起源，就是把规范单态右手中微子 $\nu_R$ 加进来，**不强加轻子数守恒**。由于 $\nu_R$ 毫无规范荷，它在电弱破缺之前就允许带一个巨大的裸 Majorana 质量 $M_R \gg v$：

$$\mathcal{L}_\nu = -y_\nu\,\bar L_L\tilde H\,\nu_R - \frac{1}{2}M_R\,\overline{\nu_R^c}\,\nu_R + \mathrm{h.c.}$$

破缺后记 $m_D = y_\nu v/\sqrt{2}$，利用恒等式 $\overline{\nu_R^c}\nu_L^c = \bar\nu_L\nu_R$，单代质量项可写成 $2\times 2$ 对称矩阵形式：

$$\mathcal{L}_{\mathrm{mass}}^\nu = -\frac{1}{2}\begin{pmatrix}\bar\nu_L & \overline{\nu_R^c}\end{pmatrix}\begin{pmatrix}0 & m_D \\ m_D & M_R\end{pmatrix}\begin{pmatrix}\nu_L^c \\ \nu_R\end{pmatrix} + \mathrm{h.c.}$$

特征方程 $\lambda(\lambda - M_R) - m_D^2 = 0$ 的两个精确本征值为 $\lambda_\pm = \tfrac{1}{2}(M_R \pm \sqrt{M_R^2 + 4m_D^2})$。在 $M_R \gg m_D$ 极限下展开：

$$\boxed{\;m_{\text{heavy}} \approx M_R, \qquad m_\nu = \lvert\lambda_-\rvert \approx \frac{m_D^2}{M_R} = \frac{y_\nu^2\,v^2}{2M_R}\;}$$

（负号可由 Majorana 场的相移 $\nu_1\to i\nu_1$ 吸收，详细对角化及积掉 $\nu_R$ 匹配 Weinberg 算符见自检题 4）。就像跷跷板一样：**一端 $M_R$ 翘得越高，另一端轻中微子质量 $m_\nu$ 就被压得越低！** 取自然量级 $y_\nu \sim 1$（$m_D\sim 174\ \mathrm{GeV}$）与 $m_\nu \sim 0.05\ \mathrm{eV}$，反推得 $M_R \sim 10^{14}\text{–}10^{15}\ \mathrm{GeV}$，恰好落在大统一标度（GUT scale）附近，成为指向超高能新物理最诱人的定量线索。

## 6. 强 CP 问题、轴子与超出标准模型（BSM）地图

### 6.1 QCD $\theta$-项、强 CP 问题与轴子

回顾 [标准模型拉氏量](04-standard-model-lagrangian.md) 第 8 节的参数表，第 19 个参数就是 QCD 拓扑项：

$$\mathcal{L}_\theta = \theta\,\frac{g_s^2}{32\pi^2}\,G^a_{\mu\nu}\tilde G^{a\mu\nu}.$$

虽然 $G^a_{\mu\nu}\tilde G^{a\mu\nu}$ 可以写成四维全散度，但非阿贝尔规范场的**瞬子**（instanton）解具有非零整数拓扑荷 $\nu = \tfrac{g_s^2}{32\pi^2}\int d^4x\,G^a\tilde G^a \in \mathbb{Z}$，因而 $\theta$ 作为相位因子 $e^{i\theta\nu}$ 进入路径积分，具有真实物理效应。

由第 2.2 节的 Fujikawa 反常，对夸克作手征旋转 $q\to e^{i\alpha\gamma^5}q$ 会同时改变夸克质量矩阵的相位 $\arg\det(M_u M_d)$ 并通过 QCD 轴矢反常平移 $\theta$，因此真正物理可观测的是两者的基无关组合：

$$\bar\theta = \theta + \arg\det(M_u M_d).$$

因为 $G\tilde G \propto \mathbf{E}^a\cdot\mathbf{B}^a$ 在 $P$ 与 $T$ 变换下皆反号，非零 $\bar\theta$ 会直接诱发中子电偶极矩（nEDM），手征微扰论估算给出 $\lvert d_n\rvert \sim 10^{-16}\,\lvert\bar\theta\rvert\ e\cdot\mathrm{cm}$。然而实验尚未测到中子电偶极矩，当前上限 $\lvert d_n\rvert \lt 1.8\times 10^{-26}\ e\cdot\mathrm{cm}$ 强行压出

$$\boxed{\;\lvert\bar\theta\rvert \lt 10^{-10}\;}$$

这就是**强 CP 问题**：纯 QCD 真空拓扑角 $\theta$ 与来自电弱 Yukawa 扇区的复相位 $\arg\det(M_u M_d)$（CKM 相位可是 $\mathcal{O}(1)$ 量级！）理应毫无瓜葛，两者相加却抵消到小数点后 10 位！

目前最优雅的解法是 **Peccei–Quinn（PQ）机制**（1977）与 **Weinberg–Wilczek 轴子（axion）**：引入一个在高能标度 $f_a \gg v$ 自发破缺的新整体手征对称性 $\mathrm{U}(1)_{\mathrm{PQ}}$，其赝 Goldstone 玻色子即轴子 $a(x)$。由于 $\mathrm{U}(1)_{\mathrm{PQ}}$ 带 QCD 反常，拉氏量中出现耦合 $\tfrac{a(x)}{f_a}\tfrac{g_s^2}{32\pi^2}G^a\tilde G^a$，相当于把静态常数 $\bar\theta$ 升级为动力学场 $\bar\theta + a(x)/f_a$。非微扰 QCD 效应为轴子生成周期有效势（Vafa–Witten 定理保证势谷严格落在 CP 守恒点）：

$$V_{\mathrm{eff}}(a) \approx -m_\pi^2 f_\pi^2\cos\!\left(\bar\theta + \frac{a}{f_a}\right) \implies \langle a\rangle = -f_a\bar\theta \implies \bar\theta_{\mathrm{eff}} = \bar\theta + \frac{\langle a\rangle}{f_a} = 0.$$

$\bar\theta$ 被动力学机制自动滚落到零！同时轴子获得微小质量 $m_a \sim m_\pi f_\pi / f_a$，若 $f_a \sim 10^{12}\ \mathrm{GeV}$，轴子极轻且耦合极弱，恰好一箭双雕地成为极佳的冷**暗物质**候选粒子。

### 6.2 超出标准模型（BSM）的五大未解地图

至此，第 6 阶段完成了对标准模型精密结构的全部拆解；同时，实验与理论共同指明了标准模型无法覆盖的五大核心前沿：

| 难题 | 核心矛盾与观测事实 | 代表性 BSM 方向 |
|---|---|---|
| **1. 暗物质（与暗能量）** | 星系旋转曲线、引力透镜与 CMB 表明非重子冷暗物质占宇宙能量密度约 27%；SM 中微子太轻太热，无法充当冷暗物质 | WIMP、QCD 轴子、惰性中微子、原初黑洞 |
| **2. 重子不对称（BAU）** | 观测到 $(n_B-n_{\bar B})/n_\gamma \approx 6\times 10^{-10}$；需满足 **Sakharov 三条件**（$B$ 破坏、$C/CP$ 破坏、偏离热平衡）。SM 虽有电弱 sphaleron 与 CKM，但 CP 破坏弱 10 个量级且 $m_h=125\ \mathrm{GeV}$ 不足以产生强一阶电弱相变 | 轻子生成（leptogenesis，天然对接 Type-I 跷跷板）、扩展希格斯电弱重子生成 |
| **3. 等级问题（Hierarchy）** | 标量质量不受对称性保护，希格斯质量平方的一圈顶夸克修正 $\delta m_H^2 \sim -\tfrac{3y_t^2}{8\pi^2}\Lambda_{\mathrm{UV}}^2$ 呈二次紫外发散；若 $\Lambda_{\mathrm{UV}}\sim M_{\mathrm{Pl}}$，需 $10^{-34}$ 级精细调节 | 超对称（SUSY，费米子/玻色子圈抵消）、复合希格斯、大额外维度 |
| **4. 强 CP、中微子与味结构** | $\lvert\bar\theta\rvert \lt 10^{-10}$ 的精细调节；中微子微小质量与大混合角；三代费米子质量跨越 12 个数量级（$0.05\ \mathrm{eV}$ 到 $173\ \mathrm{GeV}$） | PQ 轴子、跷跷板机制、大统一理论（$\mathrm{SU}(5)/\mathrm{SO}(10)$）、味对称性 |
| **5. 量子引力** | 引力耦合 $G_N = M_{\mathrm{Pl}}^{-2}$ 带负量纲，微扰不可重整；且度规本身是动力学场，缺乏固定背景舞台 | 有效场论、弦论、圈量子引力、代数量子引力——衔接 [为什么引力难量子化](../../../quantum-gravity/docs/01-why-quantum-gravity-is-hard.md) |

## 小结

- **量子反常**：经典对称性被圈图正规化或路径积分测度雅可比（Fujikawa）破坏；ABJ 反常 $\partial_\mu J_5^\mu = \tfrac{e^2}{16\pi^2}\epsilon^{\mu\nu\rho\sigma}F_{\mu\nu}F_{\rho\sigma}$ 具有一圈精确性与拓扑指标含义。整体反常给出物理预言（$\pi^0\to\gamma\gamma$ 证实 $N_c=3$），规范反常必须为零以保幺正性。
- **SM 反常相消**：一代 15 个左手 Weyl 场精确通过 $[\mathrm{SU}(3)]^3$、$[\mathrm{SU}(3)]^2\mathrm{U}(1)_Y$、$[\mathrm{SU}(2)]^2\mathrm{U}(1)_Y$、$[\mathrm{U}(1)_Y]^3$、$[\text{grav}]^2\mathrm{U}(1)_Y$ 与 Witten $\mathrm{SU}(2)$ 整体反常（$3+1=4$ 个二重态）；夸克与轻子相互依赖，共同锁定电荷量子化 $Q_p + Q_e = 0$。
- **味物理与 CP 破坏**：双幺正对角化 $M^u, M^d$ 保证树图无 FCNC，却在弱带电流留下 $V_{\mathrm{CKM}} = U_{uL}^\dagger U_{dL}$；三代恰有 3 转角 + 1 个 KM 相位（Jarlskog 不变量 $J\approx 3\times 10^{-5}$），GIM 机制借幺正性把圈图 FCNC 压低 $(m_c^2-m_u^2)/M_W^2$。
- **中微子质量**：真空振荡要求非零 $\Delta m_{ij}^2$ 与 PMNS 混合；唯一量纲 5 有效算符 $\tfrac{1}{\Lambda}(LH)(LH)$ 给出 Majorana 质量，可由高能右手中微子 $\nu_R$ 的 Type-I 跷跷板机制 $m_\nu \approx m_D^2/M_R$ 自然实现。
- **强 CP 与 BSM 出口**：$\lvert\bar\theta\rvert \lt 10^{-10}$ 可由 PQ 对称性与轴子动力学清零；暗物质、重子不对称（Sakharov 三条件）、等级问题、味结构与量子引力构成超越标准模型的五大路标。下一站可按兴趣进入 [第 7 阶段现代振幅方法](../stage-07-amplitudes/01-spinor-helicity-parke-taylor.md) 或 [第 8 阶段量子引力导览](../../../quantum-gravity/docs/01-why-quantum-gravity-is-hard.md)。

## 自检问题

**1.** 推广标准模型到一般色数 $N_c$（规范群 $\mathrm{SU}(N_c)_C\times\mathrm{SU}(2)_L\times\mathrm{U}(1)_Y$），设一代费米子的五个超荷 $Y_Q, Y_u, Y_d, Y_L, Y_e$ 未知。利用 $[\mathrm{SU}(N_c)]^2\mathrm{U}(1)_Y$、$[\mathrm{SU}(2)]^2\mathrm{U}(1)_Y$、$[\text{grav}]^2\mathrm{U}(1)_Y$、$[\mathrm{U}(1)_Y]^3$ 与 Witten 反常，严格解出全部电荷（取 $Y_e = -1$ 归一化），并证明对任意满足 Witten 条件的 $N_c$，质子电荷总满足 $Q_p + Q_e = 0$。

<details markdown="1"><summary>点击显示答案</summary>

写出全部左手 Weyl 场的超荷：$Q_L$（$2N_c$ 态，超荷 $Y_Q$）、$u_R^c$（$N_c$ 态，$-Y_u$）、$d_R^c$（$N_c$ 态，$-Y_d$）、$L_L$（2 态，$Y_L$）、$e_R^c$（1 态，$-Y_e$）。

1. **Witten $\mathrm{SU}(2)_L$ 整体反常**：左手二重态总数为 $N_c + 1$，须为偶数，因此 **$N_c$ 必为奇数**。
2. **$[\mathrm{SU}(N_c)]^2\mathrm{U}(1)_Y$**：$2Y_Q - Y_u - Y_d = 0 \implies Y_d = 2Y_Q - Y_u$。
3. **$[\mathrm{SU}(2)]^2\mathrm{U}(1)_Y$**：$N_c Y_Q + Y_L = 0 \implies Y_L = -N_c Y_Q$。
4. **$[\text{grav}]^2\mathrm{U}(1)_Y$**：$N_c(2Y_Q - Y_u - Y_d) + 2Y_L - Y_e = 0$。前三项已由第 2 步消零，故 $Y_e = 2Y_L = -2N_c Y_Q$。
5. **$[\mathrm{U}(1)_Y]^3$**：
   $$N_c\big(2Y_Q^3 - Y_u^3 - Y_d^3\big) + 2Y_L^3 - Y_e^3 = 0.$$
   把 $Y_d = 2Y_Q - Y_u$ 代入夸克项：
   $$2Y_Q^3 - Y_u^3 - (2Y_Q - Y_u)^3 = 2Y_Q^3 - Y_u^3 - (8Y_Q^3 - 12Y_Q^2 Y_u + 6Y_Q Y_u^2 - Y_u^3) = -6Y_Q(Y_u - Y_Q)^2.$$
   把 $Y_L = -N_c Y_Q$、$Y_e = -2N_c Y_Q$ 代入轻子项：
   $$2(-N_c Y_Q)^3 - (-2N_c Y_Q)^3 = (-2 + 8)N_c^3 Y_Q^3 = 6N_c^3 Y_Q^3.$$
   两者相加得 $-6N_c Y_Q(Y_u - Y_Q)^2 + 6N_c^3 Y_Q^3 = 0$。因 $Y_Q \neq 0$（否则全部超荷为零），约去 $6N_c Y_Q$ 得
   $$(Y_u - Y_Q)^2 = N_c^2 Y_Q^2 \implies Y_u = (1 \pm N_c)Y_Q, \qquad Y_d = (1 \mp N_c)Y_Q.$$
   两支仅差 $u\leftrightarrow d$ 对调，取上号并以 $Y_e = -1$ 归一化（即 $Y_Q = \frac{1}{2N_c}$）：
   $$Y_Q = \frac{1}{2N_c}, \quad Y_u = \frac{1}{2} + \frac{1}{2N_c}, \quad Y_d = -\frac{1}{2} + \frac{1}{2N_c}, \quad Y_L = -\frac{1}{2}, \quad Y_e = -1.$$

由 $Q = T_3 + Y$，各粒子电荷为 $Q_u = \frac{1}{2} + \frac{1}{2N_c}$、$Q_d = -\frac{1}{2} + \frac{1}{2N_c}$、$Q_e = -1$、$Q_\nu = 0$（当 $N_c=3$ 时恰为 $+2/3, -1/3, -1, 0$）。

最后计算色单态重子（由 $N_c$ 个夸克全反对称构成）中"质子"（含 $\frac{N_c+1}{2}$ 个 $u$ 夸克与 $\frac{N_c-1}{2}$ 个 $d$ 夸克，因 $N_c$ 为奇数故两者皆为整数）的电荷：

$$Q_p = \frac{N_c+1}{2}\left(\frac{1}{2}+\frac{1}{2N_c}\right) + \frac{N_c-1}{2}\left(-\frac{1}{2}+\frac{1}{2N_c}\right) = \frac{1}{2} + \frac{1}{2} = +1 = -Q_e.$$

于是对任意满足 Witten 条件的奇数 $N_c$，反常相消都严格迫使 $Q_p + Q_e = 0$。

</details>

**2.** 从同位旋轴矢流反常 $\partial_\mu J_5^{3\mu} = \tfrac{N_c \alpha}{12\pi}\,F_{\mu\nu}\tilde F^{\mu\nu}$ 出发，利用有效耦合 $\mathcal{L}_{\pi^0\gamma\gamma} = \tfrac{g}{4}\pi^0 F_{\mu\nu}\tilde F^{\mu\nu}$（匹配 $\langle 0\rvert J_5^{3\mu}\lvert\pi^0(p)\rangle = i f_\pi p^\mu$），完整推导中性 $\pi$ 介子衰变宽度 $\Gamma(\pi^0\to\gamma\gamma) = \tfrac{\alpha^2 m_\pi^3}{64\pi^3 f_\pi^2}\left(\tfrac{N_c}{3}\right)^2$。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：定出有效耦合 $g$**。对单个电荷 $Q$ 的费米子，$\partial_\mu(\bar\psi\gamma^\mu\gamma^5\psi) = Q^2\frac{e^2}{8\pi^2}F_{\mu\nu}\tilde F^{\mu\nu}$。对 $J_5^{3\mu} = \frac{1}{2}(\bar u\gamma^\mu\gamma^5 u - \bar d\gamma^\mu\gamma^5 d)$ 求和 $N_c$ 种色：

$$\partial_\mu J_5^{3\mu} = N_c\,\frac{1}{2}\!\left[\left(\frac{2}{3}\right)^2 - \left(-\frac{1}{3}\right)^2\right]\frac{e^2}{8\pi^2}\,F_{\mu\nu}\tilde F^{\mu\nu} = \frac{N_c e^2}{48\pi^2}\,F_{\mu\nu}\tilde F^{\mu\nu} = \frac{N_c\alpha}{12\pi}\,F_{\mu\nu}\tilde F^{\mu\nu}.$$

在低能手征有效理论中，由 $\mathcal{L}_{\mathrm{eff}} = \frac{1}{2}(\partial\pi^0)^2 - \frac{1}{2}m_\pi^2(\pi^0)^2 + \frac{g}{4}\pi^0 F_{\mu\nu}\tilde F^{\mu\nu}$ 得运动方程 $(\Box + m_\pi^2)\pi^0 = \frac{g}{4}F_{\mu\nu}\tilde F^{\mu\nu}$。而 PCAC 关系给出 $J_5^{3\mu} = -f_\pi\partial^\mu\pi^0$，故 $\partial_\mu J_5^{3\mu} = -f_\pi\Box\pi^0 = f_\pi m_\pi^2\pi^0 - \frac{g f_\pi}{4}F_{\mu\nu}\tilde F^{\mu\nu}$。比对反常项（忽略符号约定）得

$$\lvert g\rvert = \frac{N_c\alpha}{3\pi f_\pi}.$$

**第二步：计算衰变振幅与极化求和**。把 $\mathcal{L}_{\pi^0\gamma\gamma} = \frac{g}{8}\pi^0\epsilon^{\mu\nu\rho\sigma}F_{\mu\nu}F_{\rho\sigma}$ 变换到动量空间（出射两光子动量 $k_1, k_2$，极化矢量 $\varepsilon_1^*, \varepsilon_2^*$）。两全同光子交换贡献因子 $2$，每个 $F_{\mu\nu}$ 的反对称两项各贡献因子 $2$（共 $2\times 4 = 8$），恰好消去分母的 $8$，得

$$\mathcal{M} = -g\,\epsilon^{\mu\nu\rho\sigma}k_{1\mu}\varepsilon^*_{1\nu}k_{2\rho}\varepsilon^*_{2\sigma}.$$

在 $\pi^0$ 静止系中，取 $k_1 = (\tfrac{m_\pi}{2}, 0, 0, \tfrac{m_\pi}{2})$、$k_2 = (\tfrac{m_\pi}{2}, 0, 0, -\tfrac{m_\pi}{2})$，横向极化基底为 $\hat x, \hat y$。仅当两光子极化正交（$\varepsilon_1=\hat x, \varepsilon_2=\hat y$ 或反过来）时非零；以 $\varepsilon_1=\hat x, \varepsilon_2=\hat y$ 为例，利用协变分量 $k_{1,0}=k_{2,0}=\tfrac{m_\pi}{2}, k_{1,3}=-\tfrac{m_\pi}{2}, k_{2,3}=+\tfrac{m_\pi}{2}$ 与 $\epsilon^{0132}=+1, \epsilon^{3102}=-1$：

$$\lvert\mathcal{M}_{xy}\rvert = \lvert g\rvert\left(\frac{m_\pi}{2}\cdot\frac{m_\pi}{2} + \frac{m_\pi}{2}\cdot\frac{m_\pi}{2}\right) = \frac{\lvert g\rvert m_\pi^2}{2}.$$

两个正交极化组合贡献相同，故极化求和给出

$$\sum_{\text{pol}}\lvert\mathcal{M}\rvert^2 = 2\left(\frac{g m_\pi^2}{2}\right)^2 = \frac{g^2 m_\pi^4}{2}.$$

**第三步：两体相空间积分**。两光子为全同玻色子，需乘统计因子 $\frac{1}{2}$；静止系出射动量 $\lvert\mathbf{k}\rvert = m_\pi/2$：

$$\Gamma(\pi^0\to\gamma\gamma) = \frac{1}{2}\cdot\frac{\lvert\mathbf{k}\rvert}{8\pi m_\pi^2}\sum_{\text{pol}}\lvert\mathcal{M}\rvert^2 = \frac{1}{2}\cdot\frac{m_\pi/2}{8\pi m_\pi^2}\cdot\frac{g^2 m_\pi^4}{2} = \frac{g^2 m_\pi^3}{64\pi}.$$

代回 $\lvert g\rvert = \frac{N_c\alpha}{3\pi f_\pi}$，即得

$$\Gamma(\pi^0\to\gamma\gamma) = \frac{\alpha^2 m_\pi^3}{64\pi^3 f_\pi^2}\left(\frac{N_c}{3}\right)^2.$$

代入 $\alpha\approx 1/137.04$、$m_\pi\approx 135.0\ \mathrm{MeV}$、$f_\pi\approx 92.4\ \mathrm{MeV}$，当 $N_c=3$ 时得 $7.73\ \mathrm{eV}$，与实验值 $7.8\ \mathrm{eV}$ 高度一致。

</details>

**3.** （a）若自然界存在第四代夸克（$N_g = 4$），CKM 矩阵将包含多少个混合角与多少个独立 CP 破坏相位？（b）证明三代 CKM 矩阵的任意一个幺正三角在复平面上的面积都严格等于 $\lvert J\rvert/2$。

<details markdown="1"><summary>点击显示答案</summary>

**（a）$N_g = 4$ 的参数计数**：
一般 $N_g\times N_g$ 幺正矩阵有 $N_g^2$ 个实参数，分为：
- 转动角个数：$N_{\text{angle}} = \frac{N_g(N_g-1)}{2}$；对 $N_g=4$，有 $\frac{4\times 3}{2} = 6$ 个混合角。
- 总相位个数：$\frac{N_g(N_g+1)}{2} = 10$ 个。
- $2N_g$ 个夸克场（4 个上型 + 4 个下型）的相位重定义中，全体同相旋转（重子数 $\mathrm{U}(1)_B$）不改变 $V_{ij}$，因此可消去 $2N_g - 1 = 7$ 个相位。
- 剩余物理 CP 相位个数：$N_{\text{phase}} = \frac{(N_g-1)(N_g-2)}{2} = \frac{3\times 2}{2} = 3$ 个。

因此四代模型将拥有 **6 个混合角和 3 个独立 CP 破坏相位**（实验上 $Z$ 玻色子不可见宽度与希格斯产率已强力排除标准第四代费米子）。

**（b）幺正三角面积等于 $\lvert J\rvert/2$**：
任取 $V^\dagger V = \mathbb{1}$ 的一对不同列 $j \neq l$（行正交同理），正交方程为

$$\sum_{i=1}^{3} V_{ij}V_{il}^* = 0.$$

记三个复数（即复平面上的三条首尾相接边矢量）为 $z_1 = V_{1j}V_{1l}^*$、$z_2 = V_{2j}V_{2l}^*$、$z_3 = V_{3j}V_{3l}^*$，满足 $z_1 + z_2 + z_3 = 0$。

复平面上以两矢量 $z_1 = x_1 + iy_1$ 与 $z_2 = x_2 + iy_2$ 为邻边的三角形面积为外积模的一半：

$$\mathrm{Area} = \frac{1}{2}\lvert x_1 y_2 - y_1 x_2\rvert = \frac{1}{2}\lvert \mathrm{Im}(z_1^* z_2)\rvert.$$

代回 $z_1, z_2$ 的定义：

$$\mathrm{Area} = \frac{1}{2}\big\lvert \mathrm{Im}\!\left(V_{1j}^* V_{1l}\, V_{2j} V_{2l}^*\right)\big\rvert = \frac{1}{2}\big\lvert \mathrm{Im}\!\left(V_{2j}V_{1l}V_{2l}^*V_{1j}^*\right)\big\rvert.$$

由 Jarlskog 不变量定义 $\mathrm{Im}(V_{ij}V_{kl}V_{il}^*V_{kj}^*) = J\sum_{m,n}\epsilon_{ikm}\epsilon_{jln}$，此处 $(i,k)=(2,1)$ 且 $j\neq l$，故 $\lvert\sum_{m,n}\epsilon_{21m}\epsilon_{jln}\rvert = 1$，立得

$$\mathrm{Area} = \frac{\lvert J\rvert}{2}.$$

由于上述推导对任意一对不同列（或行）都成立，全部 6 个幺正三角拥有完全相同的面积 $\lvert J\rvert/2$。

</details>

**4.** 对 Type-I 跷跷板模型 $\mathcal{L}_\nu = -y_\nu\bar L_L\tilde H\nu_R - \tfrac{1}{2}M_R\overline{\nu_R^c}\nu_R + \mathrm{h.c.}$（取 $y_\nu, M_R$ 实且正，$M_R\gg m_D = y_\nu v/\sqrt{2}$）：（a）显式对角化 $2\times 2$ 质量矩阵，求出轻重态的精确混合角与近似质量本征值；（b）在低能 $p \ll M_R$ 下用 $\nu_R$ 的经典运动方程把它积掉，显式导出 Weinberg 五维算符，并核对破缺后给出的轻中微子质量符号与（a）一致。

<details markdown="1"><summary>点击显示答案</summary>

**（a）$2\times 2$ 矩阵对角化**：
质量矩阵 $\mathcal{M} = \begin{pmatrix}0 & m_D \\ m_D & M_R\end{pmatrix}$ 为实对称矩阵，可用二维正交转动 $O(\theta) = \begin{pmatrix}\cos\theta & \sin\theta \\ -\sin\theta & \cos\theta\end{pmatrix}$ 对角化，要求 $O^T\mathcal{M}O$ 的非对角元为零：

$$(O^T\mathcal{M}O)_{12} = m_D(\cos^2\theta - \sin^2\theta) - M_R\sin\theta\cos\theta = m_D\cos(2\theta) - \frac{M_R}{2}\sin(2\theta) = 0,$$

故精确混合角满足

$$\tan(2\theta) = \frac{2m_D}{M_R} \;\xrightarrow{\;M_R\gg m_D\;}\; \theta \approx \frac{m_D}{M_R} \ll 1.$$

本征值由特征方程 $\lambda^2 - M_R\lambda - m_D^2 = 0$ 给出：

$$\lambda_\pm = \frac{M_R \pm \sqrt{M_R^2 + 4m_D^2}}{2} = \frac{M_R}{2}\!\left(1 \pm \sqrt{1 + \frac{4m_D^2}{M_R^2}}\right).$$

按 $m_D/M_R \ll 1$ 泰勒展开 $\sqrt{1+x} = 1 + \frac{x}{2} + \mathcal{O}(x^2)$：

$$\lambda_+ = M_R + \frac{m_D^2}{M_R} + \cdots \approx M_R, \qquad \lambda_- = -\frac{m_D^2}{M_R} + \mathcal{O}\!\left(\frac{m_D^4}{M_R^3}\right).$$

轻态（主要成分是 $\nu_L$，混入 $\mathcal{O}(m_D/M_R)$ 的 $\nu_R^c$）的负本征值可通过手征相移 $\nu_1 \to i\nu_1$ 吸收（$\overline{\nu_1^c}\nu_1 \to i^2\overline{\nu_1^c}\nu_1 = -\overline{\nu_1^c}\nu_1$），从而获得正物理质量 $m_\nu = m_D^2/M_R$。

**（b）树图积掉 $\nu_R$ 导出 Weinberg 算符**：
在低能 $p \ll M_R$ 下略去重场动能项 $\bar\nu_R i\slashed\partial\nu_R$，拉氏量中含 $\nu_R$ 与 $\bar\nu_R$ 的全部项为

$$\mathcal{L}_\nu \supset -y_\nu(\bar L_L\tilde H)\nu_R - y_\nu\bar\nu_R(\tilde H^\dagger L_L) - \frac{1}{2}M_R\overline{\nu_R^c}\nu_R - \frac{1}{2}M_R\bar\nu_R\nu_R^c.$$

对 $\bar\nu_R$ 变分（注意 $\nu_R^c = C\bar\nu_R^T$，故 $\frac{\delta}{\delta\bar\nu_R}(\frac{1}{2}\bar\nu_R\nu_R^c) = \nu_R^c$）：

$$-y_\nu(\tilde H^\dagger L_L) - M_R\nu_R^c = 0 \implies \nu_R^c = -\frac{y_\nu}{M_R}(\tilde H^\dagger L_L).$$

对其取电荷共轭得 $\nu_R = -\frac{y_\nu}{M_R}(\tilde H^T L_L^c)$，取 Dirac 共轭得 $\overline{\nu_R^c} = -\frac{y_\nu}{M_R}(\bar L_L\tilde H)$。代回 $\mathcal{L}_\nu$：

$$\mathcal{L}_{\mathrm{eff}} = \left(\frac{y_\nu^2}{M_R} - \frac{1}{2}M_R\,\frac{y_\nu^2}{M_R^2}\right)(\bar L_L\tilde H)(\tilde H^T L_L^c) + \mathrm{h.c.} = +\frac{y_\nu^2}{2M_R}(\bar L_L\tilde H)(\tilde H^T L_L^c) + \mathrm{h.c.}$$

这正是量纲 5 的 Weinberg 有效算符（$\Lambda = M_R$）。代入 $\langle\tilde H\rangle = (v/\sqrt{2}, 0)^T$：

$$\mathcal{L}_{\mathrm{eff}} \supset +\frac{y_\nu^2 v^2}{4M_R}\bar\nu_L\nu_L^c + \mathrm{h.c.} = -\frac{1}{2}\!\left(-\frac{m_D^2}{M_R}\right)\bar\nu_L\nu_L^c + \mathrm{h.c.},$$

不但量值精确等于 $m_D^2/M_R$，连质量本征值 $\lambda_- = -m_D^2/M_R$ 的**负号**也严丝合缝！

</details>

**5.** 利用 QCD 轴矢反常证明组合 $\bar\theta = \theta + \arg\det(M_u M_d)$ 在夸克手征旋转下不变；说明为何"若上夸克质量 $m_u = 0$ 则强 CP 问题自动消失"（以及为何该方案已被排除）；最后从轴子有效势估算当 $f_a = 10^{12}\ \mathrm{GeV}$ 时 QCD 轴子的质量 $m_a$。

<details markdown="1"><summary>点击显示答案</summary>

**第一部分：$\bar\theta$ 的手征旋转不变性**。
对 $N_f$ 种味夸克作独立的手征旋转 $q_f \to e^{i\alpha_f\gamma^5}q_f$（即 $q_{f,L}\to e^{-i\alpha_f}q_{f,L}$、$q_{f,R}\to e^{+i\alpha_f}q_{f,R}$）。一方面，质量项 $-m_f\bar q_{f,L}q_{f,R}$ 变为 $-m_f e^{2i\alpha_f}\bar q_{f,L}q_{f,R}$，因此质量矩阵行列式的辐角平移为

$$\arg\det M_q \;\longrightarrow\; \arg\det M_q + 2\sum_{f=1}^{N_f}\alpha_f.$$

另一方面，由第 2.2 节 Fujikawa 测度雅可比（把电磁场 $e^2 F\tilde F$ 换为强规范场 $g_s^2 \mathrm{Tr}(T^a T^b)G^a\tilde G^b = \tfrac{1}{2}g_s^2 G^a\tilde G^a$，每种味贡献一份色三重态的雅可比因子），路径积分测度产生额外的有效作用量项

$$\delta\mathcal{L}_{\text{measure}} = -\left(2\sum_{f=1}^{N_f}\alpha_f\right)\frac{g_s^2}{32\pi^2}\,G^a_{\mu\nu}\tilde G^{a\mu\nu},$$

等价于把拓扑角平移为

$$\theta \;\longrightarrow\; \theta - 2\sum_{f=1}^{N_f}\alpha_f.$$

两者相加，平移量严格抵消：

$$\bar\theta = \theta + \arg\det(M_u M_d) \;\longrightarrow\; \bar\theta,$$

证明 $\bar\theta$ 是唯一与手征基选择无关的物理参数。

**第二部分：为何 $m_u = 0$ 会消除强 CP 问题**。
如果哪怕只有一种夸克（例如 $u$ 夸克）质量严格为零（$m_u = 0$），则拉氏量对 $u\to e^{i\alpha_u\gamma^5}u$ 完全经典不变，该旋转不会给质量项引入任何相位，却依然通过测度雅可比把 $\theta$ 平移为 $\theta - 2\alpha_u$！只需选定 $\alpha_u = \theta/2$，即可把 $\theta$-项彻底转走而不留任何痕迹（等价地，$\det M_q = 0$ 时 $\arg\det M_q$ 无定义）。然而现代高精度的**格点 QCD** 计算已以超过 $20\sigma$ 的置信度确定 $m_u(2\ \mathrm{GeV}) \approx 2.16\ \mathrm{MeV} \neq 0$，彻底排除了 $m_u = 0$ 解法。

**第三部分：轴子质量估算**。
把轴子周期有效势 $V_{\mathrm{eff}}(a) = -\chi_{\mathrm{top}}\cos(\bar\theta + a/f_a)$ 在极小值 $\langle a\rangle = -f_a\bar\theta$ 附近展开至二阶（手征微扰论给出的 QCD 拓扑磁化率为 $\chi_{\mathrm{top}} = \frac{m_u m_d}{(m_u+m_d)^2}m_\pi^2 f_\pi^2$）：

$$V_{\mathrm{eff}}(a) \approx \text{const} + \frac{1}{2}\,\frac{\chi_{\mathrm{top}}}{f_a^2}\,(a - \langle a\rangle)^2 \implies m_a = \frac{\sqrt{m_u m_d}}{m_u + m_d}\,\frac{m_\pi f_\pi}{f_a}.$$

取 $m_u/m_d \approx 0.48$（故 $\frac{\sqrt{m_u m_d}}{m_u+m_d}\approx 0.47$）、$m_\pi \approx 135\ \mathrm{MeV}$、$f_\pi \approx 92.4\ \mathrm{MeV}$ 与 $f_a = 10^{12}\ \mathrm{GeV} = 10^{21}\ \mathrm{eV}$：

$$m_a \approx 0.47\times\frac{1.35\times 10^8\ \mathrm{eV}\times 9.24\times 10^7\ \mathrm{eV}}{10^{21}\ \mathrm{eV}} \approx 5.9\times 10^{-6}\ \mathrm{eV} \approx 6\ \mu\mathrm{eV}.$$

这正是 ADMX 等微波谐振腔实验搜寻暗物质轴子的核心频段（$\sim\mathrm{GHz}$）。

</details>

## 参考

- Schwartz《Quantum Field Theory and the Standard Model》第 29 章（味物理、CKM、GIM、中微子质量与跷跷板）与第 30 章（量子反常、Fujikawa 方法、标准模型反常相消、强 CP 问题与轴子）。
- Peskin & Schroeder《An Introduction to Quantum Field Theory》第 19 章（手征反常、ABJ 三角图、Fujikawa 推导、$\pi^0\to\gamma\gamma$ 与规范反常相消）。
- Cheng & Li《Gauge Theory of Elementary Particle Physics》第 12、13、16 章（味混合、GIM 机制、CP 破坏与中微子物理）。
- 本仓库上游衔接：[电弱统一](02-electroweak-unification.md)、[QCD 笔记](03-qcd.md)、[标准模型拉氏量](04-standard-model-lagrangian.md)；下游延伸：[现代振幅方法](../stage-07-amplitudes/01-spinor-helicity-parke-taylor.md)、[为什么引力难量子化](../../../quantum-gravity/docs/01-why-quantum-gravity-is-hard.md)。
