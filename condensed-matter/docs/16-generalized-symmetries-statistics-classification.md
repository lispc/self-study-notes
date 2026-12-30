# 广义对称性、拓扑激发统计公理与格点对称性分类

> 本书位置：凝聚态物理入门导论 第 16 章（收束 [第 12 章补充：拓扑序](12s-topological-order.md)、[第 14 章：FDQC、QCA 与 GNVW 指标](14-fdqc-qca-gnvw-index.md)、[第 15 章：SPT、群上同调与格点反常](15-spt-group-cohomology-lattice-anomalies.md) 与 [QFT 书纯 Yang–Mills 禁闭](../../qft-sm/docs/stage-06-standard-model/03s-chiral-symmetry-breaking-confinement-hadrons.md)，并直接通往 [论文阅读第 5 篇：规范-时间对偶与任意维格点有限对称性分类](../../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)）。
> 前置知识：[拓扑序](12s-topological-order.md)（Toric code、任意子互半子统计与 $\mathbb{Z}_2$ 规范理论）；[FDQC、QCA 与 GNVW 指标](14-fdqc-qca-gnvw-index.md)（FDQC、局域保持幺正算符 QCA 与高维商群 $Q_m$）；[SPT、群上同调与格点反常](15-spt-group-cohomology-lattice-anomalies.md)（SPT、Else–Nayak 指标与二维圆盘边界 GNVW 障碍）；[同调代数、群上同调与谱序列](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)（群上同调、万有系数定理与滤过）；[高阶同伦群、分类空间与 Eilenberg–MacLane 空间](../../topology/docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)（$K(G,q)$、$[X, K(G,q)] \cong H^q(X, G)$ 与 $H^4(K(G,2), U(1))$ 二次型）；[QCD 手征对称性破缺、动态夸克禁闭与低能强子谱](../../qft-sm/docs/stage-06-standard-model/03s-chiral-symmetry-breaking-confinement-hadrons.md)（纯 Yang–Mills 的 $\mathbb{Z}_N$ 中心对称性与面积律禁闭）。
> 学习目标：掌握 Gaiotto–Kapustin–Seiberg–Willett 的高阶形式对称性框架（对称性 = 拓扑算符），能用维数对照表把 $0$-form 到 $(q-1)$-form 对称性统一处理，并证明 $q \ge 2$ 时对称群必阿贝尔；能把二维 toric code 与四维纯 Yang–Mills 精确翻译为 $1$-form 对称性的自发破缺与混合反常；熟练使用三角剖分上的格点余链语言构造 $(q-1)$-form 对称性、耦合背景 $q$-form 规范场与执行格点规范化（一维 Kramers–Wannier 对偶与二维 Ising $\leftrightarrow$ Toric code）；掌握拓扑激发统计的公理化输运代数理论，会用三叉路口（T-junction）六步过程验证费米子/任意子统计不变量；理解规范-时间对偶为何把对称性反常与激发统计统一进 $H^{d+2}(K(G,q), \mathbb{R}/\mathbb{Z})$，并读懂任意维有限阿贝尔格点对称性的滤过分类定理。
>
> 记号约定：自然单位 $\hbar = c = 1$（首次出现说明；连续场论例中时空度规取 $\eta = \mathrm{diag}(+1,-1,-1,-1)$，格点模型取无量纲格距 $a = 1$）。全章记空间维数为 $d$、时空维数为 $D = d + 1$，并采用与论文 arXiv:2607.06279 一致的整数指标 $q \ge 1$ 标记 **$(q-1)$-form 对称性**（令 $p = q - 1$，故 $q = 1$ 为普通 $0$-form 对称性，$q = 2$ 为 $1$-form 对称性）。有限阿贝尔群 $G$ 在余链记号中一律写成加法群，相位群写作 $\mathbb{R}/\mathbb{Z} \cong U(1)$（通过 $\theta \mapsto e^{2\pi i\theta}$ 认同）。

---

## 1. 一句话总结

**把"对称性"重新定义为时空中的拓扑缺陷算符后，Landau 对称性破缺与内禀拓扑序不再分庭抗礼：二维 toric code 正是 $\mathbb{Z}_2^{(1)} \times \mathbb{Z}_2^{(1)}$ $1$-form 对称性的自发破缺相，而纯 $\mathrm{SU}(N)$ Yang–Mills 的解禁闭/禁闭相变正是 $\mathbb{Z}_N^{(1)}$ 中心 $1$-form 对称性的破缺与恢复；进一步在格点三角剖分上引入余链、背景 $q$-form 规范场与输运代数，不仅能用有限维线性代数把任意维阿贝尔拓扑激发的全套统计完备分类为 $H^{d+2}(K(G,q), \mathbb{R}/\mathbb{Z})$，更借由规范-时间对偶揭示了"对称性反常 = 缺陷统计"，最终把 Else–Nayak 指标、传统上同调反常与高维 QCA/GNVW 边界信息流全部纳入同一条滤过分类定理。**

---

## 2. 广义对称性：从 $0$-form 到 $(q-1)$-form 对称性

### 2.1 核心范式：对称性 = 拓扑算符

在[第 12 章补充](12s-topological-order.md)中我们曾宣布：分数量子霍尔态与 toric code 跳出了 Landau 对称性破缺范式，因为它们没有局域序参量，也没有普通意义下的对称性破缺。然而 Gaiotto、Kapustin、Seiberg 与 Willett（2015）提出了一个更具统摄性的视角：不是 Landau 范式失效了，而是我们对"对称性"的定义过于狭隘。

回顾普通连续或离散整体对称性（$0$-form 对称性，即 $q = 1$）。在 $D = d + 1$ 维时空中，若体系有一个守恒流 $\partial_\mu J^\mu = 0$（或离散对称群 $G$），那么对任意闭的 $(D - 1)$ 维（余维 $1$）时空超曲面 $M_{D-1}$，我们可以定义对称性算符

$$U_g(M_{D-1}) = \exp\!\left(i\alpha \int_{M_{D-1}} \star J\right) \qquad (\text{连续情形}).$$

流守恒 $\mathrm{d}(\star J) = 0$（在离散情形即与哈密顿量对易）等价于一条纯几何性质：**$U_g(M_{D-1})$ 是拓扑算符**——只要把超曲面 $M_{D-1}$ 连续形变而不跨过任何带电算符的插入点，关联函数 $\langle U_g(M_{D-1}) \cdots \rangle$ 严格不变！当 $M_{D-1}$ 选为等时切片 $t = t_0$ 时，$U_g$ 就是希尔伯特空间上的幺正对称性算符；若把一个小 $(D-1)$ 维球面 $S^{D-1}$ 包围住一个点状（$0$ 维）带电局域算符 $\mathcal{O}(x)$ 并收缩之，便读出它的群表示：

$$U_g(S^{D-1})\,\mathcal{O}(x) = R(g)\cdot \mathcal{O}(x).$$

Gaiotto–Kapustin–Seiberg–Willett 的飞跃极其简洁：**既然普通对称性的本质是余维 $1$ 的拓扑缺陷算符，那么何不把余维推广到任意整数 $q \ge 1$？**

**定义（$(q-1)$-form 对称性）**：在 $D = d + 1$ 维时空中，一个以群 $G$ 为标签的 **$(q-1)$-form 对称性**（记 $p = q - 1$，记作 $G^{(q-1)}$ 或 $G^{(p)}$）由一族与余维 $q$（即维数 $D - q = d + 1 - q$）的闭定向时空子流形 $M_{D-q}$ 相联系的拓扑缺陷算符 $U_g(M_{D-q})$（$g \in G$）定义，满足群融合律

$$U_g(M_{D-q})\,U_h(M_{D-q}) = U_{gh}(M_{D-q}), \qquad U_1(M_{D-q}) = \mathrm{id}.$$

带电对象不再是点算符，而是 **$p = (q-1)$ 维延展算符** $W(C_{q-1})$（例如 $q = 2$ 时是 $1$ 维线算符 Wilson 圈，$q = 3$ 时是 $2$ 维面算符）。在 $D$ 维时空中，一个 $(q-1)$ 维子流形 $C_{q-1}$ 与一个 $(D-q)$ 维子流形 $M_{D-q}$ 的维数之和恰好满足

$$(q - 1) + (D - q) = D - 1,$$

这正是两者在 $D$ 维时空中具有良好定义的拓扑**环绕数（linking number）** $\operatorname{Link}(C_{q-1}, M_{D-q}) \in \mathbb{Z}$ 的精确维数条件！将 $M_{D-q}$ 绕着 $C_{q-1}$ 收缩成环绕球面 $S^{D-q}$ 时，带电算符获得相位（对阿贝尔群 $G$，电荷由特征标 $\chi \in \hat{G} = \operatorname{Hom}(G, U(1))$ 标记）：

$$U_g(M_{D-q})\,W_\chi(C_{q-1}) = \chi(g)^{\operatorname{Link}(C_{q-1},\, M_{D-q})}\, W_\chi(C_{q-1}).$$

转到哈密顿量视角（取等时空间切片 $X$，维数 $d = D - 1$）：若对称性算符完全躺在空间切片 $X$ 内，它的支撑维数仍为 $D - q = d + 1 - q$，即空间中的**余维 $q - 1$** 闭子流形 $M_{d-q+1} \subset X$。按 $d$ 维空间上的 Poincaré 对偶，一个余维 $q - 1$ 的闭子流形恰好对偶于一个 $(q-1)$-上循环 $z \in Z^{q-1}(X, G)$！若带电算符 $W_\chi(C_{q-1})$ 也躺在等时空间切片 $X$ 中，两者维数之和为 $(q-1) + (d-q+1) = d$，因而在空间中横向相交于孤立点，给出等时对易关系

$$U_g(M_{d-q+1})\,W_\chi(C_{q-1})\,U_g(M_{d-q+1})^{-1} = \chi(g)^{M_{d-q+1}\cdot C_{q-1}}\,W_\chi(C_{q-1}),$$

其中 $M_{d-q+1} \cdot C_{q-1}$ 是两者在空间切片 $X$ 中的有向相交数。将不同 $q$ 的几何对象列表对照如下：

| 指标 $q$ | 对称性名称（$p = q - 1$） | 带电算符维数 | 时空拓扑算符维数 $D - q$ | 空间切片支撑维数 $d - q + 1$ | 空间对偶上链 | 背景规范场 | 分类空间 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $q = 1$ | $0$-form（普通对称性） | $0$（局域点算符） | $d$（余维 $1$） | $d$（全空间，余维 $0$） | $z \in Z^0(X, G)$ | $A \in Z^1(M_D, G)$ | $K(G, 1) = BG$ |
| $q = 2$ | $1$-form 对称性 | $1$（Wilson/弦算符） | $d - 1$（余维 $2$） | $d - 1$（闭超曲面，余维 $1$） | $z \in Z^1(X, G)$ | $A \in Z^2(M_D, G)$ | $K(G, 2)$ |
| $q = 3$ | $2$-form 对称性 | $2$（膜/世界面算符） | $d - 2$（余维 $3$） | $d - 2$（余维 $2$ 闭子流形） | $z \in Z^2(X, G)$ | $A \in Z^3(M_D, G)$ | $K(G, 3)$ |
| 一般 $q$ | $(q-1)$-form 对称性 | $q - 1$ | $d + 1 - q$（余维 $q$） | $d + 1 - q$（余维 $q - 1$） | $z \in Z^{q-1}(X, G)$ | $A \in Z^q(M_D, G)$ | $K(G, q)$ |

表末两列已经直接接上了[高阶同伦群与 Eilenberg–MacLane 空间](../../topology/docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)的定理：平直背景 $q$-form 规范场的规范等价类恰好是 $H^q(M, G) \cong [M, K(G, q)]$。

### 2.2 为何 $p \ge 1$（$q \ge 2$）的高阶形式对称群必为阿贝尔群

普通 $0$-form 对称群 $G$ 完全可以是非阿贝尔的（例如 $\mathrm{SU}(2)$ 自旋旋转或 $S_3$ 置换群），但高阶形式对称性（$q \ge 2$）有一个铁律：**$G$ 必须是阿贝尔群**。其物理证明完全是几何的：

**1. $q = 1$（余维 $1$）为何允许非阿贝尔**：两个平行放置的 $(D-1)$ 维对称性算符 $U_g(M_{D-1}^{(1)})$ 与 $U_h(M_{D-1}^{(2)})$ 沿唯一的横截方向（时间方向）排成一维序列 $t_1 \lt t_2$。由于它们各自把时空切成"过去"与"未来"两半，如果不发生碰撞穿越，就无法把 $t_1$ 处的壁连续绕到 $t_2$ 的另一侧。因此路径积分的时间排序严格区分 $U_g U_h$ 与 $U_h U_g$，两者不必相等。

**2. $q \ge 2$（余维 $\ge 2$）强制阿贝尔**：把两个平行的 $(D-q)$ 维拓扑算符 $U_g(M)$ 与 $U_h(M')$ 沿它们共享的 $q$ 维横截空间 $\mathbb{R}^q$ 观察，它们只是 $\mathbb{R}^q$ 中的两个孤立点 $x_1, x_2 \in \mathbb{R}^q$。当 $q \ge 2$ 时，挖去一点的欧氏空间 $\mathbb{R}^q \setminus \{x_1\}$ 是连通的（平面 $\mathbb{R}^2$ 上可以绕半圈，高维空间更游刃有余），因此存在一条光滑路径把 $x_1$ 与 $x_2$ 在 $\mathbb{R}^q$ 中连续绕过彼此、互换位置而**全程永不相交**。由于 $U_g, U_h$ 是拓扑算符，任何不发生碰撞的连续形变都不改变关联函数，故融合 $M$ 与 $M'$ 之前先绕行半圈立刻给出

$$U_{gh}(M) = U_g(M)\,U_h(M') = U_h(M')\,U_g(M) = U_{hg}(M) \quad\Longrightarrow\quad gh = hg.$$

这正是代数拓扑中 **Eckmann–Hilton 论证**（以及高阶同伦群 $\pi_q(Y)$ 对 $q \ge 2$ 必阿贝尔、Eilenberg–MacLane 空间 $K(G, q)$ 对 $q \ge 2$ 仅在 $G$ 阿贝尔时存在）在量子场论中的直接物理化身！

### 2.3 黄金实例一：二维 Toric Code = 破缺的 $\mathbb{Z}_2^{(1)} \times \mathbb{Z}_2^{(1)}$ 对称性与混合反常

回到[第 12 章补充](12s-topological-order.md)的二维正方格子 toric code（$d = 2, D = 3$）：每个边 $\ell$ 上放一个自旋 $1/2$，哈密顿量为

$$H_{\mathrm{TC}} = -J_e \sum_s A_s - J_m \sum_p B_p, \qquad A_s = \prod_{\ell \in \mathrm{star}(s)} X_\ell, \qquad B_p = \prod_{\ell \in \partial p} Z_\ell.$$

用广义对称性的眼睛重新审视它的两族闭弦算符：

$$W_e(\gamma) = \prod_{\ell \in \gamma} Z_\ell \quad (\gamma \text{ 为原格子闭路}), \qquad W_m(\gamma') = \prod_{\ell \perp \gamma'} X_\ell \quad (\gamma' \text{ 为对偶格子闭路}).$$

**1. 它们就是精确的 $1$-form 对称性生成元**：任一闭路 $\gamma$ 经过每个顶点 $s$ 偶数次，故 $[W_e(\gamma), A_s] = 0$，且明显 $[W_e(\gamma), B_p] = 0$；对偶闭路 $\gamma'$ 穿过每个面 $p$ 偶数次，故 $[W_m(\gamma'), B_p] = 0$ 且 $[W_m(\gamma'), A_s] = 0$。更关键的是，在基态（低能有能隙子空间 $A_s = B_p = +1$）中，把 $\gamma$ 跨过一个面 $p$ 形变只是乘上 $B_p = +1$，把 $\gamma'$ 跨过一个顶点 $s$ 形变只是乘上 $A_s = +1$——因此 $W_e(\gamma)$ 与 $W_m(\gamma')$ 都是**拓扑 $1$-维算符**（在 $D = 3$ 维时空中余维为 $2$，$q = 2$），满足 $W_e(\gamma)^2 = W_m(\gamma')^2 = \mathrm{id}$，分别生成电 $1$-form 对称性 $\mathbb{Z}_{2,e}^{(1)}$ 与磁 $1$-form 对称性 $\mathbb{Z}_{2,m}^{(1)}$！（补充说明：若在微观加入微弱局域微扰 $-h_x\sum_\ell X_\ell - h_z\sum_\ell Z_\ell$，裸弦算符在紫外不再与 $H$ 严格对易，但在整个拓扑相内部仍存在指数局域的"穿衣"弦算符，使 $\mathbb{Z}_{2,e}^{(1)} \times \mathbb{Z}_{2,m}^{(1)}$ 成为红外严格涌现的精确 $1$-form 对称性。）

**2. 互半子反对易 = 混合 't Hooft 反常**：当原格子闭路 $\gamma$ 与对偶闭路 $\gamma'$ 相交 $\gamma \cdot \gamma'$ 次时，每个交点恰好共享一条边，贡献一个 $Z_\ell X_\ell = -X_\ell Z_\ell$，于是

$$W_e(\gamma)\,W_m(\gamma') = (-1)^{\gamma \cdot \gamma'}\,W_m(\gamma')\,W_e(\gamma).$$

这句话在广义对称性语言里同时说出两件惊天动地的事：第一，$W_e(\gamma)$ 既是 $\mathbb{Z}_{2,e}^{(1)}$ 的对称性算符，又在 $\mathbb{Z}_{2,m}^{(1)}$ 下带电 $-1$（反之亦然）；第二，这两组 $1$-form 对称性的生成元彼此**不对易**，而是构成了一个射影表示——这正是 $\mathbb{Z}_{2,e}^{(1)}$ 与 $\mathbb{Z}_{2,m}^{(1)}$ 之间的**混合 't Hooft 反常**！

按反常流入（anomaly inflow）原理，一个 $(2+1)$ 维理论的 $1$-form 对称性反常由 $(3+1)$ 维体拓扑作用量刻画。分别引入两个平直背景 $2$-form $\mathbb{Z}_2$ 规范场 $A_e, A_m \in Z^2(M_4, \mathbb{Z}_2)$（对偶于插入在时空中的 $W_e, W_m$ 缺陷线），反常流入作用量就是杯积（cup product）：

$$S_{\mathrm{inflow}}[A_e, A_m] = \pi \int_{M_4} A_e \cup A_m \pmod{2\pi}.$$

这一项把 $(A_e, A_m) \in H^2(M_4, \mathbb{Z}_2 \times \mathbb{Z}_2)$ 映到 $\mathbb{R}/\mathbb{Z}$ 中的 $\frac{1}{2}\int A_e \cup A_m$，恰好对应[高阶同伦群与 Eilenberg–MacLane 空间](../../topology/docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)中算出的上同调群

$$H^4\bigl(K(\mathbb{Z}_2 \times \mathbb{Z}_2, 2),\, \mathbb{R}/\mathbb{Z}\bigr) \cong \operatorname{Quad}(\mathbb{Z}_2 \times \mathbb{Z}_2,\, \mathbb{R}/\mathbb{Z})$$

里的非对角交叉二次型 $q(n_e, n_m) = \frac{1}{2} n_e n_m \pmod 1$！

**3. 环面四重简并 = 离散 $1$-form 对称性的自发破缺**：在基态中，任何可收缩闭弦 $W_e(\partial \Sigma) = \prod_{p \in \Sigma} B_p = +1$ 具有期望值 $1$（远离不动点时服从周长律 $\langle W_e(\gamma)\rangle \sim e^{-\alpha \lvert\gamma\rvert}$，经局域重整化后趋于非零常数），这正是 $1$-form 对称性的**长程有序（自发破缺）**！在环面 $T^2$ 上，两组非收缩环路生成满足两套泡利代数的算符 $W_e(\gamma_x) W_m(\gamma'_y) = -W_m(\gamma'_y) W_e(\gamma_x)$ 与 $W_e(\gamma_y) W_m(\gamma'_x) = -W_m(\gamma'_x) W_e(\gamma_y)$，其最小不可约表示维数为 $2 \times 2 = 4$。换句话说，**toric code 的拓扑简并就是离散 $1$-form 对称性自发破缺的"拓扑 Goldstone 简并"**（因对称群离散，不存在无质量 Goldstone 模，系统保持有能隙！旁注：在 $3+1$ 维麦克斯韦电磁学中，电/磁 $U(1)^{(1)}$ 是**连续** $1$-form 对称性，它的自发破缺给出的 Goldstone 玻色子正是无质量光子！）。

于是 Landau 范式以更宏大的形式复活了：**内禀拓扑序（至少阿贝尔规范理论型拓扑序）就是高阶形式对称性的自发破缺相，而反常流入则阻止系统在不破坏对称性的前提下进入平庸唯一有能隙基态。**

### 2.4 黄金实例二：纯 $\mathrm{SU}(N)$ Yang–Mills 的 $\mathbb{Z}_N^{(1)}$ 中心对称性与禁闭

再来看[QFT 书第 6 阶段 03s 篇](../../qft-sm/docs/stage-06-standard-model/03s-chiral-symmetry-breaking-confinement-hadrons.md)讨论的四维（$d = 3, D = 4$）纯 $\mathrm{SU}(N)$ Yang–Mills 理论（无基础表示动态夸克）。在格点正则化中，动力学变量是定义在边 $\ell$ 上的群元 $U_\ell \in \mathrm{SU}(N)$，Wilson 作用量仅依赖于每个面 $p$ 上的圈乘 $U_p = \prod_{\ell \in \partial p} U_\ell$。

任取四维欧氏格子的一个 $1$-上循环 $z \in Z^1(X_4, \mathbb{Z}_N)$（对偶于一个闭的 $3$ 维超曲面，或限制到等时 $3$ 维空间后对偶于一个闭 $2$ 维曲面 $\Sigma_2^*$），把每条边上的链变量乘上中心元 $\omega^{z(\ell)} \in Z(\mathrm{SU}(N)) = \mathbb{Z}_N$（$\omega = e^{2\pi i/N}$）：

$$U_\ell \longmapsto \omega^{z(\ell)}\, U_\ell.$$

由于 $\mathrm{d}z = 0$，绕任意面 $p$ 一周的相位之和 $\sum_{\ell \in \partial p} z(\ell) = (\mathrm{d}z)(p) = 0 \pmod N$，每个面元 $U_p$ 严格不变，从而整个作用量严格不变！这就是纯 Yang–Mills 理论精确的 **$\mathbb{Z}_N^{(1)}$ 中心 $1$-form 对称性**。

受它作用的带电算符是 $1$ 维 Wilson 圈 $W_R(C) = \operatorname{Tr}_R \prod_{\ell \in C} U_\ell$：在表示 $R$ 中，中心元 $\omega$ 表现为标量 $\omega^{n(R)}$（$n(R) \in \mathbb{Z}_N$ 为 $N$-ality，基础表示 $n = 1$，伴随表示胶子 $n = 0$），因此

$$W_R(C) \longmapsto \omega^{n(R) \sum_{\ell \in C} z(\ell)}\,W_R(C) = \omega^{n(R)\,\operatorname{Link}(C,\, M_2)}\,W_R(C).$$

由此，禁闭判据获得了精确的对称性定义（对大 Wilson 圈 $C$，取基础表示）：

**1. 禁闭相（面积律）**：$\langle W_{\mathrm{fund}}(C)\rangle \sim \exp(-\sigma\,\operatorname{Area}(C))$ 随面积指数衰减，无法用周长上的局域反项重整化为非零常数 $\implies$ **$\mathbb{Z}_N^{(1)}$ 中心 $1$-form 对称性未破缺**。

**2. 解禁闭相（周长律）**：$\langle W_{\mathrm{fund}}(C)\rangle \sim \exp(-\mu\,\operatorname{Perim}(C))$ 经周长反项扣除后趋于非零常数 $\implies$ **$\mathbb{Z}_N^{(1)}$ 中心 $1$-form 对称性自发破缺**。

这也就从根源上解释了[QFT 书 03s 篇](../../qft-sm/docs/stage-06-standard-model/03s-chiral-symmetry-breaking-confinement-hadrons.md)的核心事实：一旦引入基础表示的动态夸克，拉氏量中的协变导数项 $\bar\psi_u U_{uv} \psi_v$ 在 $U_\ell \mapsto \omega^{z(\ell)} U_\ell$ 下不再不变（因为 $z$ 不是纯规范 $\mathrm{d}s$），**$\mathbb{Z}_N^{(1)}$ 中心对称性被显式破坏**！对称性消失后，色通量管会通过正反夸克对产生而断裂，Wilson 圈面积律必定退化为周长律，禁闭相与 Higgs 相之间不再存在由 $1$-form 对称性保护的严格序参量壁垒。

---

## 3. 格点余链语言、背景 $q$-form 规范场与规范化

为了把上述几何直觉转化为可以在格点多体希尔伯特空间中严格推演的代数机器，我们需要在空间的三角剖分上引入**格点余链（lattice cochain）**语言。这一语言同时支撑着本节的格点规范化、第 4 节的激发输运代数与第 5 节的规范-时间对偶。

### 3.1 定向三角剖分上的余链与逐点 $(q-1)$-form 对称性

设 $X$ 是 $d$ 维空间流形的一个定向三角剖分（单纯复形），记 $X_k$ 为所有 $k$-单纯形的集合（$0$-单纯形是顶点，$1$-单纯形是边，$2$-单纯形是三角形面，……，$d$-单纯形是顶维单形）。固定一个有限阿贝尔群 $G$（写成加法群），定义 $k$-余链群为从 $X_k$ 到 $G$ 的映射集合：

$$C^k(X, G) = \{ \alpha : X_k \to G \}.$$

单纯上边缘算子 $\mathrm{d}: C^k(X, G) \to C^{k+1}(X, G)$ 在任意定向 $(k+1)$-单纯形 $[v_0, v_1, \dots, v_{k+1}]$ 上定义为

$$(\mathrm{d}\alpha)([v_0, v_1, \dots, v_{k+1}]) = \sum_{j=0}^{k+1} (-1)^j\,\alpha([v_0, \dots, \hat{v}_j, \dots, v_{k+1}]),$$

其中 $\hat{v}_j$ 表示省去第 $j$ 个顶点。容易直接验证 $\mathrm{d}^2 = 0$。于是得到标准三元组：

$$Z^k(X, G) = \ker\bigl(\mathrm{d}: C^k \to C^{k+1}\bigr), \qquad B^k(X, G) = \operatorname{im}\bigl(\mathrm{d}: C^{k-1} \to C^k\bigr), \qquad H^k(X, G) = Z^k / B^k,$$

分别称为 $k$-上循环、$k$-上边缘与 $k$ 阶上同调群。

现在在格点上构造最典型的**平移型逐点（on-site）$(q-1)$-form 对称性**：

**1. 物质希尔伯特空间**：在每个 $(q-1)$-单纯形 $\sigma \in X_{q-1}$ 上放置一个维数为 $\lvert G\rvert$ 的局域希尔伯特空间 $\mathcal{H}_\sigma = \mathbb{C}[G]$，其计算基为 $\{\lvert \phi_\sigma\rangle : \phi_\sigma \in G\}$。全空间的一组正交归一基由全体 $(q-1)$-余链 $\phi \in C^{q-1}(X, G)$ 标记：

$$\lvert \phi \rangle = \bigotimes_{\sigma \in X_{q-1}} \lvert \phi_\sigma \rangle, \qquad \mathcal{H} = \operatorname{span}_{\mathbb{C}}\bigl\{ \lvert \phi \rangle : \phi \in C^{q-1}(X, G) \bigr\}.$$

**2. 广义泡利平移算符与 $(q-1)$-form 对称性**：对任意 $\alpha \in C^{q-1}(X, G)$，定义局域乘积型的平移算符 $X(\alpha)$：

$$X(\alpha)\lvert \phi \rangle = \lvert \phi + \alpha \rangle, \qquad X(\alpha) = \bigotimes_{\sigma \in X_{q-1}} X_\sigma(\alpha(\sigma)).$$

将 $\alpha$ 限制为闭的 $(q-1)$-上循环 $z \in Z^{q-1}(X, G)$（满足 $\mathrm{d}z = 0$），算符族 $\{X(z) : z \in Z^{q-1}(X, G)\}$ 就构成一个精确的逐点 $(q-1)$-form 对称性！立即检验两个最重要特例：

- **$q = 1$（$0$-form 对称性）**：物质自由度 $\phi \in C^0(X, G)$ 住在**顶点**上。方程 $\mathrm{d}z = 0$ 意味着对每条边 $[v_0, v_1]$ 都有 $z(v_1) - z(v_0) = 0$，即在每个连通分支上 $z$ 是常值群元 $g \in G$。于是 $X(z) = \bigotimes_{v \in X_0} X_v(g)$，正是普通的全局整体对称性！
- **$q = 2$（$1$-form 对称性）**：物质自由度 $\phi \in C^1(X, G)$ 住在**边**上。方程 $\mathrm{d}z = 0$ 意味着绕每个三角形面 $[v_0, v_1, v_2]$ 都有 $z([v_1, v_2]) - z([v_0, v_2]) + z([v_0, v_1]) = 0$。按 Poincaré 对偶，支撑在原格子边上的 $1$-上循环 $z$ 恰好对应穿过对偶格子上一个闭 $(d-1)$ 维超曲面的边集（$d = 2$ 时是闭对偶弦，$d = 3$ 时是闭对偶膜），于是 $X(z)$ 正是 $1$-form 对称性算符！

### 3.2 畴壁/通量组合与耦合背景 $q$-form 规范场

如何写出尊重 $\{X(z) : z \in Z^{q-1}(X, G)\}$ 对称性的交互哈密顿量？注意，虽然构形 $\phi$ 本身在平移 $\phi \mapsto \phi + z$ 下会改变，但它的上边缘

$$a = \mathrm{d}\phi \in B^q(X, G)$$

满足 $\mathrm{d}(\phi + z) = \mathrm{d}\phi + \mathrm{d}z = \mathrm{d}\phi$，因而是**严格对称不变的局域量**！它在物理上的含义随 $q$ 逐级跃升：

- 当 $q = 1, G = \mathbb{Z}_2$ 时，$\phi \in C^0(X, \mathbb{Z}_2)$ 是顶点自旋，$(\mathrm{d}\phi)([u,v]) = \phi(v) - \phi(u) \pmod 2$ 在反向自旋边上取 $1$，即**畴壁（domain wall）构形**！Ising 相互作用项 $-\sum_{[u,v]} (-1)^{(\mathrm{d}\phi)([u,v])} = -\sum_{[u,v]} Z_u Z_v$ 正是 $a = \mathrm{d}\phi$ 的局域函数。
- 当 $q = 2, G = \mathbb{Z}_2$ 时，$\phi \in C^1(X, \mathbb{Z}_2)$ 是边上的 $\mathbb{Z}_2$ 变量，$(\mathrm{d}\phi)(p)$ 是面 $p$ 上的**磁通量**，面元项 $-\sum_p (-1)^{(\mathrm{d}\phi)(p)} = -\sum_p B_p$ 同样是 $\mathrm{d}\phi$ 的局域函数。

现在把整体对称性 $z \in Z^{q-1}(X, G)$ 推广为**局域规范变换** $s \in C^{q-1}(X, G)$（不再要求 $\mathrm{d}s = 0$）。在 $\phi \mapsto \phi + s$ 下，$\mathrm{d}\phi$ 多出一项 $\mathrm{d}s$。为了恢复局域不变性，我们在每个 $q$-单纯形上引入一个经典**平直背景 $q$-form 规范场** $A \in Z^q(X, G)$（平直性即 $\mathrm{d}A = 0$），通过**最小耦合**将 $\mathrm{d}\phi$ 替换为协变上边缘：

$$\mathrm{d}\phi \;\longmapsto\; \mathrm{d}\phi + A.$$

这与连续场论中最小耦合 $\partial_\mu \phi \mapsto D_\mu \phi = \partial_\mu \phi + A_\mu$ 在结构上完全同构！在任意局域规范变换 $s \in C^{q-1}(X, G)$ 下，物质场与背景规范场同步变换为

$$\phi \longmapsto \phi + s, \qquad A \longmapsto A - \mathrm{d}s.$$

立即检验两条核心性质：（1）协变组合严格不变：$\mathrm{d}(\phi + s) + (A - \mathrm{d}s) = \mathrm{d}\phi + A$；（2）平直性保持：$\mathrm{d}(A - \mathrm{d}s) = \mathrm{d}A - \mathrm{d}^2 s = 0$。于是，两个平直背景场 $A, A' \in Z^q(X, G)$ 局域规范等价当且仅当 $A' - A \in B^q(X, G)$，其等价类集合正是上同调群 $H^q(X, G) \cong [X, K(G, q)]$！在空间中给定一个非平凡的 $[A] \in H^q(X, G)$，物理上等价于沿对偶于 $A$ 的 $(d-q)$ 维子流形插入了一条不可移除的**对称性扭曲缺陷（symmetry defect / twisted boundary condition）**。

### 3.3 格点规范化（Gauging）与对偶高阶形式对称性

所谓**格点规范化（gauging）**，就是把上述经典的背景 $q$-form 规范场 $A$ 提升为真正的**量子动力学自由度**，并施加局域规范不变性（Gauss 律）约束。具体包含三步标准操作：

**1. 扩充希尔伯特空间**：在每个 $q$-单纯形 $\tau \in X_q$ 上新增一个局域自由度 $\mathbb{C}[G]$，用算符 $\tilde{Z}_\tau$（测量 $A(\tau) \in G$）与 $\tilde{X}_\tau$（平移 $A(\tau)$）描述。

**2. 最小耦合与平直项**：把物质哈密顿量中的每个 $\mathrm{d}\phi$ 替换为 $\mathrm{d}\phi + A$，并加入规范场的平直性惩罚项 $-K\sum_{\rho \in X_{q+1}} \delta_{(\mathrm{d}A)(\rho),\,0}$（在低能或严格平直极限 $K \to \infty$ 下强加 $\mathrm{d}A = 0$）。

**3. 施加 Gauss 律约束**：要求物理态在所有局域规范变换 $\phi \mapsto \phi + s,\; A \mapsto A - \mathrm{d}s$ 下严格不变。以单点生成元 $s = \delta_\sigma$（仅在单个 $(q-1)$-单纯形 $\sigma$ 上取 $g \in G$）写出 Gauss 算符 $G_\sigma(g)$，并投影到物理子空间 $G_\sigma(g) = +1$。

下面用凝聚态物理中最著名的两个例子把这一过程算透，亲眼见证**旧的整体对称性如何化为 Gauss 律，同时在对偶空间中催生出全新的高阶形式对称性**。

#### 例一：一维横场 Ising 链的规范化与 Kramers–Wannier 对偶（$d = 1, q = 1, G = \mathbb{Z}_2$）

考虑 $L$ 个格点的周期一维横场 Ising 链（顶点 $i \in \mathbb{Z}_L$，边 $e_i = (i, i+1)$）：

$$H_{\mathrm{TFIM}} = -\sum_{i=1}^{L} Z_i Z_{i+1} - h \sum_{i=1}^{L} X_i.$$

体系拥有精确的 $0$-form $\mathbb{Z}_2$ 全局对称性 $S = \prod_{i=1}^L X_i$。按三步执行规范化：

**步骤 1–2**：在每条边 $e_i = (i, i+1)$ 上引入规范量子比特 $(\tilde{X}_{i,i+1}, \tilde{Z}_{i,i+1})$，以 $\tilde{Z}_{i,i+1} = (-1)^{A_{i,i+1}}$ 编码 $\mathbb{Z}_2$ $1$-余链 $A$。最小耦合将 $Z_i Z_{i+1}$ 变为 $Z_i \tilde{Z}_{i,i+1} Z_{i+1}$（因一维空间没有 $2$-单纯形，所有 $1$-余链自动平直 $\mathrm{d}A = 0$）：

$$H_{\mathrm{coupled}} = -\sum_{i=1}^{L} Z_i \tilde{Z}_{i,i+1} Z_{i+1} - h \sum_{i=1}^{L} X_i.$$

**步骤 3（Gauss 律）**：对顶点 $i$ 做局域规范变换 $\phi_i \mapsto \phi_i + 1$，同时令相邻两条边的规范场翻转 $A_{i-1,i} \mapsto A_{i-1,i} + 1,\; A_{i,i+1} \mapsto A_{i,i+1} + 1$，对应的 Gauss 算符为

$$G_i = \tilde{X}_{i-1,i}\, X_i\, \tilde{X}_{i,i+1} = +1 \qquad (\forall\, i = 1, \dots, L).$$

容易验证 $[G_i, H_{\mathrm{coupled}}] = 0$（例如 $G_i$ 与 $Z_i \tilde{Z}_{i,i+1} Z_{i+1}$ 恰好有两个反对易因子 $X_i Z_i$ 与 $\tilde{X}_{i,i+1}\tilde{Z}_{i,i+1}$，总号为 $+1$）。将所有顶点的 Gauss 算符相乘，每条边上的 $\tilde{X}_{i,i+1}$ 恰好出现两次而抵消，立刻得到

$$\prod_{i=1}^{L} G_i = \prod_{i=1}^{L} X_i = S = +1.$$

可见旧的全局对称性 $S$ 不再是物理态上的非平凡操作，而被 Gauss 律自动锁定在 $S = +1$ 扇区！

现在利用局域规范自由度取**幺正规范（unitary gauge）**来完全消去物质自旋（精确地说，用一排受控非门将物质比特解纠缠到 $Z_i = +1$）：在物理子空间中，$Z_i \tilde{Z}_{i,i+1} Z_{i+1}$ 等价于 $\tilde{Z}_{i,i+1}$，而由 $G_i = 1$ 可直接解出 $X_i = \tilde{X}_{i-1,i}\tilde{X}_{i,i+1}$！代入哈密顿量，规范化后的理论完全写在原格子的边（即对偶一维链的顶点）上：

$$H_{\mathrm{gauged}} = -\sum_{i=1}^{L} \tilde{Z}_{i,i+1} - h \sum_{i=1}^{L} \tilde{X}_{i-1,i}\tilde{X}_{i,i+1}.$$

把 $\tilde{X}$ 与 $\tilde{Z}$ 互换名字，这正是耦合常数变为 $1/h$ 的横场 Ising 模型——**精确的 Kramers–Wannier 对偶就是规范化 $\mathbb{Z}_2$ $0$-form 对称性！** 更妙的是，规范化后的模型涌现出一个**全新的 $0$-form 对偶（磁）对称性**——绕环一周的 Wilson 圈：

$$\tilde{W} = \prod_{i=1}^{L} \tilde{Z}_{i,i+1}, \qquad [\tilde{W}, H_{\mathrm{gauged}}] = 0.$$

在规范化之前，$\tilde{W} = (-1)^{\sum_i A_{i,i+1}} = \pm 1$ 正是背景规范场的全局和乐（周期 vs 反周期边界条件）；规范化之后，原本的全局扭曲边界条件摇身一变，成了新理论的守恒对称荷！

#### 例二：二维 Ising 模型规范化 $\longleftrightarrow$ 二维 Toric Code（$d = 2, q = 1, G = \mathbb{Z}_2$）

将完全相同的步骤搬到二维正方格子（$d = 2$）上的横场 Ising 模型 $H = -J\sum_{\langle u,v\rangle} Z_u Z_v - h\sum_v X_v$：

**1.** 在每条边 $\ell = \langle u, v\rangle$ 上放入规范比特 $(\tilde{X}_\ell, \tilde{Z}_\ell)$，最小耦合把 $Z_u Z_v$ 换为 $Z_u \tilde{Z}_{uv} Z_v$，并加入二维特有的面平直惩罚项 $-K\sum_p \prod_{\ell \in \partial p} \tilde{Z}_\ell$（对应 $\mathrm{d}A = 0$）。

**2.** 在每个顶点 $v$ 施加 Gauss 律：

$$G_v = X_v \prod_{\ell \in \mathrm{star}(v)} \tilde{X}_\ell = +1.$$

**3.** 取幺正规范消去物质自旋（$Z_v \to +1$，$X_v \to \prod_{\ell \in \mathrm{star}(v)} \tilde{X}_\ell \equiv A_v$），记 $B_p \equiv \prod_{\ell \in \partial p} \tilde{Z}_\ell$，规范化后的哈密顿量立即化为

$$H_{\mathrm{gauged}} = -h\sum_v A_v - K\sum_p B_p - J\sum_\ell \tilde{Z}_\ell.$$

观察 $J = 0, h \gt 0, K \gt 0$ 这一极限——它原本只是二维 Ising 模型最平庸的直积态顺磁相（$H = -h\sum_v X_v$），经 $\mathbb{Z}_2$ $0$-form 规范化后，竟然**一字不差地变成了具有长程纠缠的二维 Toric Code！** 同时，原本 $0$-form 对称性被 Gauss 律吃掉，而在对偶侧涌现出由所有闭 Wilson 圈 $W_e(\gamma) = \prod_{\ell \in \gamma} \tilde{Z}_\ell$ 生成的 **$1$-form 磁对称性**（当 $J = 0$ 时甚至在紫外精确守恒）。

#### 一般维数法则：规范化与对偶对称性的阶数

上述两个例子是一条普适定理的特例：在 $d$ 维空间（$D = d + 1$ 维时空）中，规范化一个有限阿贝尔 $(q-1)$-form 对称性 $G^{(q-1)}$，会引入一个动力学 $q$-form 规范场 $a$；其平直和乐（Wilson 算符）$W_\chi(M_q) = \chi\!\left(\int_{M_q} a\right)$ 是 $D$ 维时空中的 $q$ 维拓扑算符（余维为 $D - q = d + 1 - q$），按第 2.1 节的维数表，它生成的是以 Pontryagin 对偶群 $\hat{G} = \operatorname{Hom}(G, U(1)) \cong G$ 为标签的 **$(d - q)$-form 对偶对称性** $\hat{G}^{(d-q)}$！逐一核对：

- $d = 1, q = 1$：对偶对称性为 $(1 - 1) = 0$-form（一维 Kramers–Wannier 对偶）；
- $d = 2, q = 1$：对偶对称性为 $(2 - 1) = 1$-form（二维 Ising $\leftrightarrow$ Toric code）；
- $d = 3, q = 1$：对偶对称性为 $(3 - 1) = 2$-form（三维 Ising $\leftrightarrow$ 三维 Toric code，Wilson 圈是四维时空中的 $1$ 维算符、余维 $3$，对磁通环的 $2$ 维世界面带电）；
- $d = 3, q = 2$：对偶对称性为 $(3 - 2) = 1$-form（四维电磁对偶，把电 $1$-form 对称性规范化成磁 $1$-form 对称性）；
- 再规范化一次：$(d - (d - q + 1)) = q - 1$，严格回到原 $(q-1)$-form 对称性！

---

## 4. 拓扑激发统计的公理化理论与输运代数（Xue, 2024）

前两节已经看到，高阶形式对称性把 toric code 的任意子编织与混合反常放进了同一张网。现在我们正面攻克一个凝聚态物理长期悬而未决的基础问题：**如何从第一性原理出发，在任意空间维数 $d$ 下系统、完备地分类拓扑激发（点粒子、环状通量、高维膜激发）的全部统计性质？**

### 4.1 为什么要公理化：跳出 FDQC 与"画图猜不变量"的困境

传统拓扑序理论用有限深度量子电路（FDQC，见[第 14 章](14-fdqc-qca-gnvw-index.md)）定义物相的等价关系，但在实际计算激发统计时，几乎没人直接去构造两个态之间的 FDQC——大家都是靠直觉画编织图或三叉路口（T-junction）图来凑出一个局域相位抵消的组合。这种经验做法有两大硬伤：第一，在三维及更高维空间（例如三维环状通量激发的三环编织、四维膜激发的统计），人眼极易遗漏新的拓扑过程，**无法证明找到的不变量是完备的**；第二，不同维度和不同激发维数需要各自重新发明一套临时记号，缺乏统一的代数纲领。

Hanyu Xue（2024, arXiv:2412.07653）提出了一套极其干净的公理化方案：直接把"局域移动阿贝尔拓扑激发的跃迁算符"所满足的乘法规则抽象成**输运代数（transport algebra）**，于是整个统计分类问题瞬间化归为一个**有限维阿贝尔群上的线性代数商空间问题**，并可精确算到上同调群 $H^{d+2}(K(G, q), \mathbb{R}/\mathbb{Z})$！

### 4.2 构形公理、Poincaré 对偶与局域跃迁算符

考虑 $d$ 维空间（以 $d$ 维球面 $S^d$ 的定向三角剖分 $X$ 为舞台）中由有限阿贝尔融合群 $G$ 标记的 **$(d-q)$ 维**（余维 $q$）阿贝尔拓扑激发：

- $d = 2, q = 2$：$(2-2) = 0$ 维**点状任意子**（例如 toric code 的 $e, m, \varepsilon$）；
- $d = 3, q = 3$：$(3-3) = 0$ 维**三维点粒子**（玻色子 vs 费米子）；
- $d = 3, q = 2$：$(3-2) = 1$ 维**闭环状激发**（例如三维 $\mathbb{Z}_2$ 规范理论的磁通环）；
- $d = 1, q = 1$：$(1-1) = 0$ 维**一维畴壁缺陷**。

在几何直觉最直接的**对偶胞腔复形 $X^*$** 上，一个能从真空局域创生出来的 $(d-q)$ 维激发构形是一个 $(d-q)$-边缘 $\tilde{a} = \partial \tilde{s} \in B_{d-q}(X^*, G)$，其中 $\tilde{s} \in C_{d-q+1}(X^*, G)$ 是创生或搬运它的 $(d-q+1)$ 维"扫过区域"（对 $d=2, q=2$ 的点粒子，$\tilde{s}$ 就是一条 $1$-链弦，其边界 $\partial\tilde{s}$ 是两端的一对正反粒子）。

利用 $X$ 与 $X^*$ 之间的 **Poincaré 对偶**，我们可以把单纯链语言与原三角剖分 $X$ 上的余链语言建立严格的一一对应：

| 物理对象 | 对偶复形 $X^*$ 上的单纯链语言 | 原三角剖分 $X$ 上的余链语言 | $d=2, q=2$（二维点任意子）实例 |
| --- | --- | --- | --- |
| 可创生的激发构形 | $\tilde{a} \in B_{d-q}(X^*, G)$ | $a \in B^q(X, G)$ | 顶点（对偶面）上的粒子分布 |
| 跃迁/搬运路径 | $\tilde{s} \in C_{d-q+1}(X^*, G)$ | $s \in C^{q-1}(X, G)$ | 搬运粒子的弦算符路径 |
| 构形变化法则 | $\tilde{a} \mapsto \tilde{a} + \partial\tilde{s}$ | $a \mapsto a + \mathrm{d}s$ | 端点粒子的创生、湮灭与移动 |

下文统一采用原三角剖分 $X$ 上的**余链记号**（因为它将在第 5 节与背景 $q$-form 规范场无缝合拢）。

**公理 1（构形空间与跃迁算符）**：阿贝尔激发的低能态由构形 $a \in B^q(X, G)$ 张成正交归一基 $\{\lvert a\rangle : a \in B^q(X, G)\}$（若在 $S^d$ 上则 $B^q = Z^q$）。记构形算符为 $\hat{a}$（满足 $\hat{a}\lvert a\rangle = a\lvert a\rangle$）。对每个余链 $s \in C^{q-1}(X, G)$，存在一个幺正**跃迁算符（hopping operator）** $U(s)$ 将构形平移 $\mathrm{d}s$，并至多附带一个依赖构形的相位：

$$U(s)\lvert a \rangle = e^{2\pi i \theta(s, a)}\,\lvert a + \mathrm{d}s \rangle, \qquad U(0) = \mathrm{id}.$$

### 4.3 输运代数、上循环条件与局域基变换

将 $U(s)$ 与对角函数算符 $f(\hat{a})$（$f: B^q(X, G) \to \mathbb{C}$）放在一起，立刻从上述定义读出两条算符代数关系：

**1. 构形移位关系**：对任意基态 $\lvert a\rangle$，

$$f(\hat{a})\,U(s)\lvert a\rangle = f(a + \mathrm{d}s)\,e^{2\pi i\theta(s,a)}\lvert a + \mathrm{d}s\rangle = U(s)\,f(\hat{a} + \mathrm{d}s)\lvert a\rangle,$$

故算符层面恒有

$$f(\hat{a})\,U(s) = U(s)\,f(\hat{a} + \mathrm{d}s).$$

**2. 乘法射影关系**：连续作用两次跃迁 $U(t) U(s)$ 得到的最终构形是 $a + \mathrm{d}s + \mathrm{d}t = a + \mathrm{d}(s + t)$，与单个算符 $U(s + t)$ 仅相差一个对角相位：

$$U(t)\,U(s) = U(s + t)\,e^{2\pi i\, c(t, s; \hat{a})},$$

其中乘子 $c(t, s; a) \in \mathbb{R}/\mathbb{Z}$ 满足 $c(t, s; a) = \theta(t, a + \mathrm{d}s) + \theta(s, a) - \theta(s + t, a) \pmod 1$。这两条关系共同定义了所谓的**输运代数（transport algebra）**。

**关键的结合律方程**：要求算符乘法满足结合律 $\bigl(U(r)U(t)\bigr)U(s) = U(r)\bigl(U(t)U(s)\bigr)$。利用构形移位关系把相位因子一律移到最右侧：

$$\bigl(U(r)U(t)\bigr)U(s) = U(t + r)\,e^{2\pi i c(r, t; \hat{a})}\,U(s) = U(t + r)\,U(s)\,e^{2\pi i c(r, t; \hat{a} + \mathrm{d}s)} = U(s + t + r)\,e^{2\pi i [c(t+r, s; \hat{a}) + c(r, t; \hat{a} + \mathrm{d}s)]},$$

$$U(r)\bigl(U(t)U(s)\bigr) = U(r)\,U(s + t)\,e^{2\pi i c(t, s; \hat{a})} = U(s + t + r)\,e^{2\pi i [c(r, s+t; \hat{a}) + c(t, s; \hat{a})]}.$$

比较两边指数即得 $c$ 必须满足的 **$2$-上循环型恒等式**（模 $1$）：

$$c(t, s; a) + c(r, s + t; a) = c(r, t; a + \mathrm{d}s) + c(t + r, s; a).$$

**公理 2（局域性）**：物理上的跃迁算符是局域量子电路/局域弦算符，两个支撑远离的跃迁应当对易，且 $U(t)U(s)$ 与 $U(s+t)$ 的相位差只能来自两者支撑重叠的局域邻域！将这一要求精确化，规定 $c$ 必须是一个**正规化局域函数（normalized local function）**——它可以分解为所有顶维 $d$-单纯形 $\Delta \in X_d$ 上的局域贡献之和：

$$c(t, s; a) = \sum_{\Delta \in X_d} c_\Delta\bigl(t\rvert_\Delta,\, s\rvert_\Delta;\, a\rvert_\Delta\bigr),$$

其中每个 $c_\Delta$ 仅依赖 $t, s, a$ 限制在单形 $\Delta$ 上的分量，且满足正规化条件 $c_\Delta(0, s\rvert_\Delta; a\rvert_\Delta) = c_\Delta(t\rvert_\Delta, 0; a\rvert_\Delta) = 0$。

**局域基变换（等价关系）**：在物理上，我们可以对每个局域跃迁算符自由乘上一个仅依赖局域构形的相位重定义（对应局域绝热演化或重新选定局域弦算符的相位约定）：

$$U(s) \;\longmapsto\; \tilde{U}(s) = U(s)\,e^{2\pi i\,\lambda(s; \hat{a})}, \qquad \lambda(s; a) = \sum_{\Delta \in X_d} \lambda_\Delta\bigl(s\rvert_\Delta;\, a\rvert_\Delta\bigr), \qquad \lambda_\Delta(0; a\rvert_\Delta) = 0.$$

代入乘法法则计算 $\tilde{U}(t)\tilde{U}(s) = U(t)U(s)e^{2\pi i[\lambda(t;\hat{a}+\mathrm{d}s)+\lambda(s;\hat{a})]} = \tilde{U}(s+t)e^{2\pi i\tilde{c}(t,s;\hat{a})}$，得乘子 $c$ 的变换规律：

$$\tilde{c}(t, s; a) = c(t, s; a) + \lambda(t; a + \mathrm{d}s) + \lambda(s; a) - \lambda(s + t; a).$$

**最深刻的洞见就在这里**：如果不限制局域性，前面我们已经写出 $c(t, s; a) = \theta(t, a+\mathrm{d}s) + \theta(s, a) - \theta(s+t, a)$，似乎任何 $c$ 都是一个上边缘！但那里的 $\theta(s, a)$ 是一个依赖全局构形的**非局域**函数；一旦要求 $\lambda$ 必须是**局域函数** $\sum_\Delta \lambda_\Delta$，一个非平凡的局域上循环 $c$ 便**无法被任何局域 $\lambda$ 消去**！拓扑激发的非平凡统计（如费米子负号、任意子分数统计），其数学本质正是"全局可平凡化、但局域不可平凡化的输运代数上同调类"！

### 4.4 统计过程（Statistical Process）与 T-junction 检验

如何直接从输运代数中读出与局域相位约定 $\lambda$ 无关的物理不变量？考虑一串闭合跃迁序列

$$W = U(s_n)^{\epsilon_n} \cdots U(s_2)^{\epsilon_2}\, U(s_1)^{\epsilon_1}, \qquad \epsilon_j \in \{+1, -1\}, \qquad \sum_{j=1}^n \epsilon_j s_j = 0.$$

由于总跃迁为零，每个激发最终都回到原位，$W$ 必然是对角算符：$W\lvert a\rangle = e^{2\pi i \Theta(a)}\lvert a\rangle$。如果进一步满足**在任意局域重定义 $\lambda$ 下 $W$ 严格不变**，且其相位与初态构形 $a$ 无关，使得 $W = e^{2\pi i \Theta}\mathrm{id}$，那么 $W$ 就称为一个**统计过程（statistical process）**，纯相位 $e^{2\pi i \Theta}$ 是绝对刚性的拓扑不变量！

最经典的例子是二维空间（$d = 2, q = 2$）的 **T-junction（三叉路口）六步交换过程**（Levin–Wen 2003；Kitaev 2006）。取一个中心顶点 $0$ 连向三个按逆时针排列的外顶点 $1, 2, 3$，记 $U_{0k}$ 为把电荷 $g \in G$ 从 $0$ 搬到 $k$ 的局域跃迁算符（$k = 1, 2, 3$），$U_{0k}^\dagger$ 为从 $k$ 搬回 $0$。构造六步闭路

$$W_{\mathrm{T}} = U_{03}^\dagger\, U_{02}\, U_{01}^\dagger\, U_{03}\, U_{02}^\dagger\, U_{01}.$$

以初态在 $(0, 2)$ 各放一个全同粒子 $g$ 为例，追踪六步搬运（从右往左作用）：

- 第 1 步 $U_{01}$：粒子 $A$ 从 $0 \to 1$，占据变为 $(1, 2)$；
- 第 2 步 $U_{02}^\dagger$：粒子 $B$ 从 $2 \to 0$，占据变为 $(0, 1)$；
- 第 3 步 $U_{03}$：粒子 $B$ 从 $0 \to 3$，占据变为 $(1, 3)$；
- 第 4 步 $U_{01}^\dagger$：粒子 $A$ 从 $1 \to 0$，占据变为 $(0, 3)$；
- 第 5 步 $U_{02}$：粒子 $A$ 从 $0 \to 2$，占据变为 $(2, 3)$；
- 第 6 步 $U_{03}^\dagger$：粒子 $B$ 从 $3 \to 0$，占据变为 $(0, 2)$。

粒子 $A$ 走完 $0 \to 1 \to 0 \to 2$，粒子 $B$ 走完 $2 \to 0 \to 3 \to 0$，两粒子干净利落地互换位置、全程从未占据同一格点！在自检第 4 题中我们将逐项核验：对任意初态 $a = (n_0, n_1, n_2, n_3)$，每条边上局域相位重定义 $\lambda_k(n_0, n_k)$ 都在 $W_{\mathrm{T}}$ 中**成对精确抵消**；且代入 toric code 的复合费米子 $\varepsilon = e \times m$ 后立即算出 $W_{\mathrm{T}}^{(\varepsilon)} = -\mathrm{id}$，而对 $e$ 与 $m$ 各自得到 $+\mathrm{id}$！更一般地，对任意二维阿贝尔任意子，$W_{\mathrm{T}} = e^{\pm 2\pi i \theta_g}\mathrm{id}$ 直接测出它的拓扑自旋相位 $e^{2\pi i \theta_g}$。

### 4.5 完备分类定理

Xue（2024）对上述公理化输运代数证明了核心分类定理：

**定理（阿贝尔拓扑激发统计的完备分类）**：设 $X$ 是 $d$ 维球面 $S^d$ 的任意（足够精细的）定向三角剖分，$G$ 为有限阿贝尔群。定义在 $X$ 上的局域输运代数（满足结合律与正规化局域性）在局域基变换下的等价类所构成的有限阿贝尔群，与三角剖分的具体选取无关，并且存在典范同构

$$\mathcal{T}^d(G, q) \;\cong\; H^{d+2}\bigl(K(G, q),\, \mathbb{R}/\mathbb{Z}\bigr).$$

此外，全部统计不变量（由所有统计过程给出的纯相位）完整地检测出这一上同调群——也就是说，**不存在被统计过程漏掉的隐匿统计类型**！

将几组最重要的低维特例代入该定理，全部经典物理结果一次性自动落位：

**1. $d = 2, q = 2$（二维点任意子）**：

$$H^4\bigl(K(G, 2),\, \mathbb{R}/\mathbb{Z}\bigr) \cong \operatorname{Quad}(G,\, \mathbb{R}/\mathbb{Z}).$$

按[高阶同伦群与 Eilenberg–MacLane 空间](../../topology/docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)的计算，每个元素唯一对应 $G$ 上的一个二次型 $\theta: G \to \mathbb{R}/\mathbb{Z}$，满足 $\theta(-g) = \theta(g)$ 且其极化 $B(g, h) = \theta(g + h) - \theta(g) - \theta(h)$ 双线性——这恰好就是二维阿贝尔任意子的**拓扑自旋 $\theta(g)$ 与互编织相位 $B(g, h)$ 的全套数据**！（例如对 $G = \mathbb{Z}_2$，$H^4(K(\mathbb{Z}_2, 2), \mathbb{R}/\mathbb{Z}) \cong \mathbb{Z}_4$，生成元对应半子 $\theta = 1/4$、费米子 $\theta = 1/2$、反半子 $\theta = 3/4$ 与玻色子 $\theta = 0$！）

**2. $d = 3, q = 3$（三维点粒子）**：

$$H^5\bigl(K(G, 3),\, \mathbb{R}/\mathbb{Z}\bigr) \cong \operatorname{Hom}(G, \mathbb{Z}_2).$$

在三维空间中不再有分数任意子，每个粒子种类 $g \in G$ 只能选择玻色子（$0$）或费米子（$1/2$），且遵循同态融合律 $\theta(g + h) = \theta(g) + \theta(h) \pmod 1$——高维上同调定理自动重现了三维空间的**玻色-费米二象性**！

**3. $d = 3, q = 2$（三维闭环状激发）**：

$$H^5\bigl(K(G, 2),\, \mathbb{R}/\mathbb{Z}\bigr)$$

精确分类了三维中纯环状激发的统计（对 $G = \mathbb{Z}_2$ 为 $\mathbb{Z}_2$，对应著名的"费米环"统计；对 $G = \mathbb{Z}_n^k$ 包含三环编织项）。

**4. $d = 1, q = 1$（一维畴壁）**：

$$H^3\bigl(K(G, 1),\, \mathbb{R}/\mathbb{Z}\bigr) = H^3\bigl(BG,\, \mathbb{R}/\mathbb{Z}\bigr),$$

恰好与[第 15 章](15-spt-group-cohomology-lattice-anomalies.md)的二维 SPT 群上同调分类及一维 Else–Nayak 反常指标完全一致！

---

## 5. 从统计到对称性分类：规范-时间对偶与高维滤过定理

看着上一节末尾冒出的那个 $H^3(BG, \mathbb{R}/\mathbb{Z})$ 和 $H^4(K(G,2), \mathbb{R}/\mathbb{Z})$，一个再也无法回避的深层之谜扑面而来：

**为什么 $d$ 维空间中 $(q-1)$-form 对称性的 't Hooft 反常，和 $(d-q)$ 维拓扑激发的统计，竟然落进了完全相同的上同调群 $H^{d+2}\bigl(K(G, q),\, \mathbb{R}/\mathbb{Z}\bigr)$？**

更进一步，在[第 15 章](15-spt-group-cohomology-lattice-anomalies.md)里我们还见过一个令人不安的现象：在二维格点（$d = 2, q = 1$）上，即使普通群上同调反常 $H^4(BG, U(1))$ 消失，把 $0$-form 对称性算符截断到二维圆盘上仍然可能在一维边界上留下**非零 GNVW 指标**的手征信息流（落在 $H^2(BG, Q_1)$ 中）！把这两条线索拧成一股绳，正是 Hanyu Xue（2026, arXiv:2607.06279）建立的**规范-时间对偶**与**任意维格点对称性滤过分类定理**。本节给出核心物理图像与定理陈述，完整的技术论证链详见[论文阅读第 5 篇](../../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)。

### 5.1 规范-时间对偶（Gauge-Time Duality）

回想第 3.2 节与第 4.2 节的两组公式，把它们并排摆在桌上：

- **激发在时间方向的演化（输运代数 $\mathcal{A}_U$）**：跃迁算符 $U(s)$（$s \in C^{q-1}(X, G)$）沿时间方向搬运物质激发构形

$$U(s):\; a \longmapsto a + \mathrm{d}s, \qquad a \in B^q(X, G).$$

- **对称性缺陷在规范方向的移动（规范代数 $\mathcal{A}_T$）**：给一个具有 $(q-1)$-form 对称性的格点系统耦合平直背景 $q$-form 规范场 $A \in Z^q(X, G)$（在球面 $S^d$ 上 $Z^q = B^q$）。局域规范变换算符 $T(s)$（同样由 $s \in C^{q-1}(X, G)$ 参数化！）沿"规范方向"移动对称性缺陷（背景规范场）：

$$T(s):\; A \longmapsto A - \mathrm{d}s, \qquad A \in B^q(X, G).$$

如果对称性存在 't Hooft 反常，局域规范变换 $T(s)$ 的复合无法选成纯粹逐点对易的线性表示，而必然携带一个无法被局域基变换消去的局域相位乘子 $\tilde{c}(t, s; A)$——也就是说，**局域规范变换算符 $\{T(s)\}$ 与背景场算符 $\hat{A}$ 生成的代数 $\mathcal{A}_T$，本身就是一套完全满足第 4 节公理的输运代数！**

更深刻的是两者之间的**对偶关系（规范-时间对偶）**：在对称性模型（或其最小极小模型）上，把规范变换算符族 $\mathcal{A}_T$ 与规范不变的激发输运算符族 $\mathcal{A}_U$ 放在同一希尔伯特空间里考察，二者互为**对易子（commutant）**并且通过反线性映射（时间反演 / 复共轭）同构：

$$\mathcal{A}_U' = \mathcal{A}_T, \qquad \mathcal{A}_T' = \mathcal{A}_U, \qquad \mathcal{A}_T \;\cong_{\text{anti-lin}}\; \mathcal{A}_U.$$

这意味着：如果把时间演化方向（搬运激发）与规范方向（移动对称性缺陷）角色互换，激发统计的上同调类 $[c] \in H^{d+2}(K(G,q), \mathbb{R}/\mathbb{Z})$ 就精确变成对称性反常的上同调类 $[-c] \in H^{d+2}(K(G,q), \mathbb{R}/\mathbb{Z})$！用一句话说破天机：

> **$(q-1)$-form 对称性的 't Hooft 反常，在代数上就是其对称性缺陷（亦即规范化后涌现激发）的拓扑统计。**

对照第 2.3 节的二维 toric code：$\mathbb{Z}_{2,e}^{(1)} \times \mathbb{Z}_{2,m}^{(1)}$ 的混合反常 $\pi\int A_e \cup A_m \in H^4(K(\mathbb{Z}_2\times\mathbb{Z}_2, 2), \mathbb{R}/\mathbb{Z})$，与 $e, m$ 任意子的互半子统计（同一群里的同一非对角二次型），从此不再是巧合，而是同一枚硬币的正反两面！

### 5.2 任意维格点有限阿贝尔对称性的滤过分类定理

在真正的格点量子多体系统中，一个由局域保持幺正算符（QCA）实现的 $(q-1)$-form $G$-对称性，其阻碍它变成"平凡逐点对称性"的障碍**不止有相位反常**。如[第 14 章](14-fdqc-qca-gnvw-index.md)与[第 15 章](15-spt-group-cohomology-lattice-anomalies.md)所示：当我们把一个 $d$ 维对称性算符截断到更低维的空间子区域、考察多块拼接处或边界上的局域幺正缺陷时，冒出来的未必只是一个全局相位（$(-1)$ 维 QCA），而可能是一个非平凡的 **$m$ 维 QCA**（其稳定等价类群记为 $Q_m$）！

先复习[第 14 章](14-fdqc-qca-gnvw-index.md)给出的低维 QCA 商群 $Q_m = \mathrm{QCA}_m / \mathrm{FDQC}_m$（允许附加辅助自由度的稳定等价）：

| 维数 $m$ | 群 $Q_m$ | 物理含义 |
| --- | --- | --- |
| $m = -1$ | $Q_{-1} = \mathbb{R}/\mathbb{Z} \cong U(1)$ | 全局复相位（$0$ 维标量相位，产生传统 't Hooft 反常） |
| $m = 0$ | $Q_0 = 0$ | 任意有限维局域幺正本身就是深度 $1$ 电路，稳定平凡 |
| $m = 1$ | $Q_1 \cong \mathbb{Q}_{\gt 0}^\times \cong \bigoplus_{p\text{ 素数}}\mathbb{Z}$ | 一维 QCA 的 GNVW 指标群（净手征量子信息流） |
| $m = 2$ | $Q_2 = 0$ | Freedman–Hastings 定理：任意二维 QCA 均稳定等价于 FDQC |
| $m = 3$ | $Q_3 \neq 0$ | 非平凡三维超越电路 QCA（含三费米子 Witt 群生成元等） |

现在考虑 $d$ 维量子自旋格点上所有有限阿贝尔 $(q-1)$-form $G$-对称性在**稳定 FDQC 共轭等价（sFDQC）**下的分类群（群乘法为体系叠放 $\otimes$），记作 $\bigl[\operatorname{Sym}^d(G, q)\bigr]_{\mathrm{sFDQC}}$。将规范-时间对偶逐层推进到任意余维的 QCA 截断上，Xue（2026）证明了以下总揽全章的分类定理：

**定理（任意维格点有限阿贝尔对称性的滤过分类）**：阿贝尔群 $\bigl[\operatorname{Sym}^d(G, q)\bigr]_{\mathrm{sFDQC}}$ 存在一条有限典范滤过（filtration）

$$0 = F_{-2} \subseteq F_{-1} \subseteq F_0 \subseteq F_1 \subseteq \cdots \subseteq F_{d-q+1} = \bigl[\operatorname{Sym}^d(G, q)\bigr]_{\mathrm{sFDQC}},$$

其每一层分次商群（associated graded quotient）均同构于以 $Q_m$ 为系数的 Eilenberg–MacLane 上同调群的一个子商：

$$F_m / F_{m-1} \;\cong\; I_m / N_m, \qquad N_m \subseteq I_m \subseteq H^{d+1-m}\bigl(K(G, q),\, Q_m\bigr), \qquad m = -1, 0, 1, \dots, d - q + 1.$$

这里每一层指标 $m$ 与子商 $I_m / N_m$ 都有清晰的代数与物理意义（与[同调代数与谱序列](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)中的谱序列收敛图景完全平行）：

**1. 物理层阶 $m$**：处于 $F_m$ 内的对称性，是指在适当 sFDQC 共轭下，其所有高于 $m$ 维的边界/结节 QCA 障碍全部消失、首个非平凡障碍出现在 $m$ 维 QCA 群 $Q_m$ 中的对称性。

**2. 最底层 $m = -1$（传统上同调反常层）**：取 $m = -1$，$Q_{-1} = \mathbb{R}/\mathbb{Z}$，上同调阶数为 $d + 1 - (-1) = d + 2$，得

$$F_{-1} \;\cong\; I_{-1} / N_{-1}, \qquad N_{-1} \subseteq I_{-1} \subseteq H^{d+2}\bigl(K(G, q),\, \mathbb{R}/\mathbb{Z}\bigr).$$

这正是传统 't Hooft 反常的家园！一维 $0$-form 对称性的 Else–Nayak 指标 $H^3(BG, U(1))$、二维 $1$-form 对称性的任意子反常 $H^4(K(G,2), U(1))$、二维 $0$-form 对称性的 $H^4(BG, U(1))$ 全部住在这里。

**3. 边界 GNVW 信息流层 $m = 1$**：取 $m = 1$，$Q_1 \cong \mathbb{Q}_{\gt 0}^\times$，上同调阶数为 $d + 1 - 1 = d$，对应上同调群 $H^d\bigl(K(G, q),\, Q_1\bigr)$。
- 对一维 $0$-form（$d = 1, q = 1$）：$H^1(BG, Q_1) = \operatorname{Hom}(G, Q_1) = 0$（有限群到无挠群 $Q_1$ 无非平凡同态），因此一维有限对称性**不可能**带非零 GNVW 指标，滤过退化为纯粹的 Else–Nayak 群 $H^3(BG, U(1))$！
- 对二维 $0$-form（$d = 2, q = 1$）：由万有系数定理，$H^2(BG, Q_1) \cong \bigoplus_{p\text{ 素数}} \operatorname{Ext}^1_{\mathbb{Z}}(G, \mathbb{Z}) \cong \bigoplus_{p\text{ 素数}} \hat{G} \neq 0$！这精确复述了[第 15 章](15-spt-group-cohomology-lattice-anomalies.md)的惊人发现：二维格点有限对称性在圆盘边界上可以产生非平凡的 GNVW 信息流，构成超越传统群上同调的格点反常！

**4. 子商 $I_m / N_m$ 的来源**：就像谱序列里的微分一样，$I_m$ 表示 $H^{d+1-m}(K(G,q), Q_m)$ 中能真正提升为无更高阶冲突的有限对称性（落在出射微分的核中）的类，而 $N_m$ 表示可能被更高层 $m' \gt m$ 的 QCA 等价关系平庸化掉（落在入射微分的像中）的类。

由此，本书第 12s、14、15、16 四章拼成了一张完整的现代量子多体物理地图：从 toric code 的具体对易投影子出发，经由 FDQC/QCA 指标与 SPT 群上同调，最终在广义对称性、输运代数与规范-时间对偶中全部汇合。想要追踪滤过定理中 $I_m / N_m$、规范-时间对偶的具体构造与证明骨架，请直接进入下游伴读[论文阅读第 5 篇](../../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)。

---

## 小结

- **广义对称性范式**：在 $D = d + 1$ 维时空中，$(q-1)$-form 对称性由余维 $q$（维数 $D - q$）的拓扑缺陷算符 $U_g(M_{D-q})$ 生成，作用于 $(q-1)$ 维带电算符；$q \ge 2$ 时横截空间维数 $\ge 2$ 允许拓扑算符互绕而不相交，强制对称群 $G$ 必为阿贝尔群。
- **两大核心物理实现**：二维 toric code 是 $\mathbb{Z}_{2,e}^{(1)} \times \mathbb{Z}_{2,m}^{(1)}$ $1$-form 对称性的自发破缺相，$W_e$ 与 $W_m$ 的反对易就是混合 't Hooft 反常 $\pi\int A_e \cup A_m \in H^4(K(\mathbb{Z}_2\times\mathbb{Z}_2, 2), \mathbb{R}/\mathbb{Z})$，环面四重简并是离散 $1$-form 对称性破缺的拓扑简并；四维纯 $\mathrm{SU}(N)$ Yang–Mills 的禁闭/解禁闭分别对应 $\mathbb{Z}_N^{(1)}$ 中心对称性的未破缺（面积律）与自发破缺（周长律）。
- **格点余链与规范化**：在三角剖分 $X$ 上，物质场 $\phi \in C^{q-1}(X, G)$ 的 $(q-1)$-form 对称性由 $z \in Z^{q-1}(X, G)$ 参数化，最小耦合引入平直背景场 $A \in Z^q(X, G)$ 形成协变组合 $\mathrm{d}\phi + A$；将 $A$ 动力学化并施加 Gauss 律即完成规范化，把原 $(q-1)$-form 对称性转化为对偶的 $(d-q)$-form 对称性（一维 Ising 自对偶，二维 Ising 规范化为 Toric code）。
- **激发统计的输运代数公理**：用余链构形 $a \in B^q(X, G)$ 与跃迁算符 $U(s)$ 构造输运代数 $f(\hat{a})U(s) = U(s)f(\hat{a}+\mathrm{d}s)$、$U(t)U(s) = U(s+t)e^{2\pi i c(t,s;\hat{a})}$，结合律导出局域上循环方程，T-junction 等统计过程给出基无关相位不变量；其在局域基变换下的等价类完备分类为 $H^{d+2}(K(G, q), \mathbb{R}/\mathbb{Z})$。
- **规范-时间对偶与滤过定理**：时间演化搬运激发（$a \mapsto a + \mathrm{d}s$）与局域规范变换移动背景缺陷（$A \mapsto A - \mathrm{d}s$）互为对易子且反线性同构，统一了激发统计与对称性反常；全维格点有限阿贝尔对称性在 sFDQC 等价下由滤过 $F_m / F_{m-1} \cong I_m / N_m$（$H^{d+1-m}(K(G,q), Q_m)$ 之子商）分类，将传统反常（$m = -1$）与 GNVW 边界流（$m = 1$）及高维 QCA 障碍统于一炉。

---

## 自检问题

### 题目 1：高阶形式对称群的阿贝尔性及 Toric Code 的混合反常

（1）从时空拓扑算符的余维几何出发，严格论证为什么 $1$-form 及更高形式（$q \ge 2$）对称性的群 $G$ 必须是阿贝尔群，并指出这与代数拓扑中的哪条经典结论对应。（2）在二维 toric code（$d = 2, D = 3$）中，写出电闭弦 $W_e(\gamma)$ 与磁闭弦 $W_m(\gamma')$ 的反对易关系，说明为何它标志着 $\mathbb{Z}_{2,e}^{(1)} \times \mathbb{Z}_{2,m}^{(1)}$ 之间的混合 't Hooft 反常，并验证反常流入作用量 $S_{\mathrm{inflow}} = \pi \int_{M_4} A_e \cup A_m$ 在四维体流形上的阶数与规范不变性。

<details markdown="1">
<summary>点击显示答案</summary>

**(1) $q \ge 2$ 时 $G$ 必阿贝尔的几何论证**：

在 $D = d + 1$ 维时空中，$(q-1)$-form 对称性的拓扑算符 $U_g(M_{D-q})$ 支撑在维数为 $D - q$（余维为 $q$）的闭子流形上。考察局域平直时空区域 $\mathbb{R}^{D-q} \times \mathbb{R}^q$ 中两个平行放置的拓扑算符 $U_g(M_{D-q} \times \{x_1\})$ 与 $U_h(M_{D-q} \times \{x_2\})$，其中 $x_1, x_2 \in \mathbb{R}^q$ 是横截空间中两个不同点。

当 $q = 1$ 时，横截空间 $\mathbb{R}^1$ 被任意一点 $x_1$ 分隔成两个不连通分支 $(-\infty, x_1)$ 与 $(x_1, +\infty)$，因此 $x_1$ 与 $x_2$ 无法在不重合（碰撞）的前提下连续交换顺序，故融合产物 $U_g U_h$ 与 $U_h U_g$ 可以不等，$G$ 可非阿贝尔。

当 $q \ge 2$ 时，挖去一点后的横截空间 $\mathbb{R}^q \setminus \{x_1\}$ 依然路径连通（例如在 $q = 2$ 的平面上，令 $x_1(s) = r(\cos(\pi s), \sin(\pi s))$、$x_2(s) = -x_1(s)$，随着参数 $s$ 从 $0$ 变到 $1$，两点始终保持距离 $2r \gt 0$ 永不相撞却互换了位置）。由于 $U_g, U_h$ 是拓扑算符，任意无碰撞的连续形变不改变算符插入的关联函数。将该绕行形变与融合极限 $r \to 0$ 结合，立得

$$U_{gh}(M) = \lim_{r \to 0} U_g(M \times \{x_1(0)\})\,U_h(M \times \{x_2(0)\}) = \lim_{r \to 0} U_g(M \times \{x_1(1)\})\,U_h(M \times \{x_2(1)\}) = U_{hg}(M).$$

由对称性忠实性即得 $gh = hg$，故 $G$ 必阿贝尔。这正是代数拓扑中 **Eckmann–Hilton 论证**（高阶同伦群 $\pi_q(Y)$ 对 $q \ge 2$ 必阿贝尔，从而 Eilenberg–MacLane 空间 $K(G, q)$ 仅对阿贝尔群存在）的直接物理实现。

**(2) Toric code 的反对易关系与混合反常流入**：

在二维正方格子 toric code 中，电闭弦 $W_e(\gamma) = \prod_{\ell \in \gamma} Z_\ell$（沿原格子闭路 $\gamma$）与磁闭弦 $W_m(\gamma') = \prod_{\ell \perp \gamma'} X_\ell$（沿对偶格子闭路 $\gamma'$）在低能空间 $A_s = B_p = +1$ 中可自由跨面/跨顶点拓扑形变，且各自满足 $W_e^2 = W_m^2 = \mathrm{id}$，分别生成 $\mathbb{Z}_{2,e}^{(1)}$ 与 $\mathbb{Z}_{2,m}^{(1)}$。每当 $\gamma$ 与 $\gamma'$ 横向相交一次，两条弦恰共享唯一一条原格子边 $\ell$，贡献一次 $Z_\ell X_\ell = -X_\ell Z_\ell$，因此

$$W_e(\gamma)\,W_m(\gamma') = (-1)^{\gamma \cdot \gamma'}\,W_m(\gamma')\,W_e(\gamma).$$

在环面 $T^2$ 上取沿 $x$ 方向的非收缩原闭路 $\gamma_x$ 与沿 $y$ 方向的非收缩对偶闭路 $\gamma'_y$，其相交数 $\gamma_x \cdot \gamma'_y = 1$，故 $W_e(\gamma_x)W_m(\gamma'_y) = -W_m(\gamma'_y)W_e(\gamma_x)$。如果这两种 $1$-form 对称性没有混合反常，它们应当允许实现一个无简并的唯一对称有能隙基态 $\lvert\Omega\rangle$（即 $W_e\lvert\Omega\rangle = \pm\lvert\Omega\rangle$ 与 $W_m\lvert\Omega\rangle = \pm\lvert\Omega\rangle$ 同时成立），但这与反对易关系 $W_e W_m\lvert\Omega\rangle = -W_m W_e\lvert\Omega\rangle$ 直接矛盾！故此反对易关系正是 $\mathbb{Z}_{2,e}^{(1)} \times \mathbb{Z}_{2,m}^{(1)}$ 之间的混合 't Hooft 反常（至少逼迫基态在环面上 $2 \times 2 = 4$ 重简并）。

检查四维体流入作用量 $S_{\mathrm{inflow}}[A_e, A_m] = \pi \int_{M_4} A_e \cup A_m \pmod{2\pi}$：背景场 $A_e, A_m \in Z^2(M_4, \mathbb{Z}_2)$ 都是 $2$-上循环，其杯积 $A_e \cup A_m$ 是 $4$-上循环，恰可在四维定向体流形 $M_4$（其边界 $\partial M_4 = M_3$ 为 $(2+1)$ 维时空）上积分配对。在背景规范变换 $A_e \mapsto A_e + \mathrm{d}\lambda_e$、$A_m \mapsto A_m + \mathrm{d}\lambda_m$（$\lambda_e, \lambda_m \in C^1(M_4, \mathbb{Z}_2)$）下，利用杯积的 Leibniz 法则 $\mathrm{d}(\alpha \cup \beta) = \mathrm{d}\alpha \cup \beta + (-1)^{\deg\alpha} \alpha \cup \mathrm{d}\beta$ 以及 $\mathrm{d}A_e = \mathrm{d}A_m = 0$（模 $2$ 不区分正负号）：

$$(A_e + \mathrm{d}\lambda_e) \cup (A_m + \mathrm{d}\lambda_m) - A_e \cup A_m = \mathrm{d}\bigl(\lambda_e \cup A_m + A_e \cup \lambda_m + \lambda_e \cup \mathrm{d}\lambda_m\bigr) \pmod 2.$$

因此：若 $M_4$ 无边界（闭流形），由 Stokes 定理 $\int_{M_4} \mathrm{d}(\cdots) = 0 \pmod 2$，配分函数 $e^{i S_{\mathrm{inflow}}}$ 严格规范不变，定义了 $H^4(K(\mathbb{Z}_2\times\mathbb{Z}_2, 2), \mathbb{R}/\mathbb{Z})$ 中的一个 $4$-上同调类；若 $\partial M_4 = M_3 \neq \emptyset$，体作用量变化恰好产生一个纯边界项 $\pi\int_{M_3}(\lambda_e\cup A_m + A_e\cup\lambda_m + \lambda_e\cup\mathrm{d}\lambda_m)$，精确抵消 $(2+1)$ 维边界 toric code 理论在背景规范变换下的反常相位！

</details>

### 题目 2：一维横场 Ising 链的格点规范化与 Kramers–Wannier 对偶

考虑 $L$ 格点周期边界一维横场 Ising 链 $H = -\sum_{i=1}^L Z_i Z_{i+1} - h\sum_{i=1}^L X_i$（$Z_{L+1} \equiv Z_1$）。请完整写出：（1）耦合背景 $1$-form $\mathbb{Z}_2$ 规范场 $A_{i,i+1} \in \mathbb{Z}_2$ 后的哈密顿量与局域规范变换；（2）将 $A$ 提升为动力学边比特 $(\tilde{X}_{i,i+1}, \tilde{Z}_{i,i+1})$ 后的 Gauss 律算符 $G_i$，验证 $[G_i, H_{\mathrm{coupled}}] = 0$ 且 $\prod_i G_i = \prod_i X_i$；（3）通过显式构造一个深度为 $2$ 的幺正算符（或正则算符映射）在物理子空间 $G_i = +1$ 上消去物质自旋，导出对偶哈密顿量与涌现的 $\mathbb{Z}_2$ 磁对称性，并说明周期/反周期扇区与对称荷的精确对应。

<details markdown="1">
<summary>点击显示答案</summary>

**(1) 最小耦合背景 $1$-form $\mathbb{Z}_2$ 规范场**：

在原链的每条边 $(i, i+1)$ 上指定背景规范场 $A_{i,i+1} \in \{0, 1\}$，将 Ising 相互作用中的 $\mathrm{d}\phi$ 替换为协变组合 $\mathrm{d}\phi + A$，即乘上符号 $(-1)^{A_{i,i+1}}$：

$$H[A] = -\sum_{i=1}^{L} (-1)^{A_{i,i+1}}\, Z_i Z_{i+1} - h\sum_{i=1}^{L} X_i.$$

对任意局域规范参数 $s \in C^0(X, \mathbb{Z}_2)$（每个顶点 $i$ 选 $s_i \in \{0, 1\}$），定义局域幺正变换 $V(s) = \prod_{i=1}^L X_i^{s_i}$。在共轭作用 $V(s) Z_i V(s)^\dagger = (-1)^{s_i} Z_i$ 下，$Z_i Z_{i+1}$ 乘上 $(-1)^{s_i + s_{i+1}} = (-1)^{(\mathrm{d}s)_{i,i+1}}$，同时将背景场平移 $A_{i,i+1} \mapsto A_{i,i+1} - (\mathrm{d}s)_{i,i+1} \pmod 2$，于是

$$V(s)\, H[A]\, V(s)^\dagger = H[A - \mathrm{d}s].$$

全局不变量是和乐 $w(A) = \sum_{i=1}^L A_{i,i+1} \pmod 2 \in H^1(S^1, \mathbb{Z}_2) \cong \mathbb{Z}_2$：$w = 0$ 等价于周期边界条件，$w = 1$ 等价于反周期（扭曲）边界条件。

**(2) 动力学化与 Gauss 律**：

在每条边 $(i, i+1)$ 放置规范量子比特，令 $\tilde{Z}_{i,i+1}$ 的本征值 $(-1)^{A_{i,i+1}}$ 编码规范场，耦合哈密顿量为

$$H_{\mathrm{coupled}} = -\sum_{i=1}^{L} Z_i \tilde{Z}_{i,i+1} Z_{i+1} - h\sum_{i=1}^{L} X_i.$$

单点规范变换 $s_j = \delta_{ij}$ 同时翻转顶点 $i$ 的物质自旋（$X_i$）及相邻两条边的规范场（$\tilde{X}_{i-1,i}$ 与 $\tilde{X}_{i,i+1}$），故 Gauss 算符为

$$G_i = \tilde{X}_{i-1,i}\, X_i\, \tilde{X}_{i,i+1} \qquad (i = 1, \dots, L,\; \tilde{X}_{0,1} \equiv \tilde{X}_{L,1}).$$

验证对易性：第一，$G_i$ 仅含 $X, \tilde{X}$，显然与 $-h\sum_j X_j$ 对易，且 $[G_i, G_j] = 0$。第二，对每条键项 $K_j = Z_j \tilde{Z}_{j,j+1} Z_{j+1}$：
- 若 $j = i$，$G_i$ 与 $K_i$ 共享 $(X_i, Z_i)$ 与 $(\tilde{X}_{i,i+1}, \tilde{Z}_{i,i+1})$ 两对反对易泡利阵，总号 $(-1)^2 = +1$；
- 若 $j = i - 1$，$G_i$ 与 $K_{i-1}$ 共享 $(\tilde{X}_{i-1,i}, \tilde{Z}_{i-1,i})$ 与 $(X_i, Z_i)$ 两对反对易泡利阵，总号 $(-1)^2 = +1$；
- 其他 $j$ 无共享比特，直接对易。

故 $[G_i, H_{\mathrm{coupled}}] = 0$ 对所有 $i$ 严格成立。把全部 $L$ 个 Gauss 算符连乘，每条边上的 $\tilde{X}_{i,i+1}$ 恰出现两次（分别来自 $G_i$ 和 $G_{i+1}$），因 $\tilde{X}^2 = 1$ 全部消去：

$$\prod_{i=1}^{L} G_i = \prod_{i=1}^{L} \bigl(\tilde{X}_{i-1,i}\, X_i\, \tilde{X}_{i,i+1}\bigr) = \prod_{i=1}^{L} X_i = S.$$

因此在物理子空间 $G_i = +1$（$\forall i$）中，原系统的全局 $\mathbb{Z}_2$ 荷被自动投影到偶数扇区 $S = +1$。

**(3) 消去物质自旋与对偶对称性**：

构造如下深度为 $2$ 的局域幺正电路 $U_{\mathrm{UG}}$（第一层将每个顶点 $i$ 与右侧边 $(i, i+1)$ 配对，第二层将每个顶点 $i$ 与左侧边 $(i-1, i)$ 配对，两层内部各门均互不重叠）：

定义作用于物质比特 $i$（控制）与规范比特 $e$（目标）的 $\mathrm{CX}_{i \to e}$ 门在 $Z$ 基下为 $\lvert z_i, \tilde{z}_e\rangle \mapsto \lvert z_i, \tilde{z}_e \oplus z_i\rangle$（等价地，在海森堡绘景中 $\mathrm{CX}_{i\to e}^\dagger Z_i \mathrm{CX}_{i\to e} = Z_i$、$\mathrm{CX}_{i\to e}^\dagger \tilde{Z}_e \mathrm{CX}_{i\to e} = Z_i \tilde{Z}_e$、$\mathrm{CX}_{i\to e}^\dagger X_i \mathrm{CX}_{i\to e} = X_i \tilde{X}_e$、$\mathrm{CX}_{i\to e}^\dagger \tilde{X}_e \mathrm{CX}_{i\to e} = \tilde{X}_e$）。令

$$U_{\mathrm{UG}} = \prod_{i=1}^{L} \mathrm{CX}_{i \to (i,i+1)}\, \mathrm{CX}_{i \to (i-1,i)}.$$

由于所有门均以物质比特 $Z_i$ 控制规范比特 $\tilde{X}_e$，任意两个门彼此对易！用 $U_{\mathrm{UG}}$ 共轭各个算符，逐项验证：
- 对每个 Gauss 算符：$U_{\mathrm{UG}}^\dagger X_i U_{\mathrm{UG}} = \tilde{X}_{i-1,i} X_i \tilde{X}_{i,i+1} = G_i$，而 $\tilde{X}_e$ 不变，故 $U_{\mathrm{UG}} G_i U_{\mathrm{UG}}^\dagger = X_i$！
- 对每条键项：$U_{\mathrm{UG}}^\dagger \tilde{Z}_{i,i+1} U_{\mathrm{UG}} = Z_i \tilde{Z}_{i,i+1} Z_{i+1}$，故 $U_{\mathrm{UG}} (Z_i \tilde{Z}_{i,i+1} Z_{i+1}) U_{\mathrm{UG}}^\dagger = \tilde{Z}_{i,i+1}$！
- 对横场项：由 $X_i = \tilde{X}_{i-1,i} G_i \tilde{X}_{i,i+1}$，得 $U_{\mathrm{UG}} X_i U_{\mathrm{UG}}^\dagger = \tilde{X}_{i-1,i} X_i \tilde{X}_{i,i+1}$。

现在限制在物理子空间 $G_i = +1$，经 $U_{\mathrm{UG}}$ 变换后约束变为简单的**单比特直积约束** $X_i = +1$（所有物质比特被解纠缠到 $\lvert +\rangle_i$ 态！）。将 $X_i = +1$ 代入变换后的哈密顿量，立即精确得到规范化后的对偶哈密顿量：

$$H_{\mathrm{gauged}} = -\sum_{i=1}^{L} \tilde{Z}_{i,i+1} - h\sum_{i=1}^{L} \tilde{X}_{i-1,i}\tilde{X}_{i,i+1}.$$

显然算符 $\tilde{W} = \prod_{i=1}^L \tilde{Z}_{i,i+1}$ 与 $H_{\mathrm{gauged}}$ 严格对易（每个 $\tilde{X}_{i-1,i}\tilde{X}_{i,i+1}$ 与 $\tilde{W}$ 反对易两次，总号 $+1$），且 $\tilde{W}^2 = 1$，这就是涌现的 $0$-form 对偶（磁）$\mathbb{Z}_2$ 对称性。又因为 $U_{\mathrm{UG}}^\dagger \tilde{W} U_{\mathrm{UG}} = \prod_{i=1}^L (Z_i \tilde{Z}_{i,i+1} Z_{i+1}) = \prod_{i=1}^L \tilde{Z}_{i,i+1} = (-1)^{\sum_i A_{i,i+1}}$（每个 $Z_i$ 出现两次抵消），故对偶理论的 $\tilde{W} = +1$ 扇区精确对应原 Ising 链在 $S = +1$ 下的周期边界扇区，而 $\tilde{W} = -1$ 扇区精确对应原 Ising 链在 $S = +1$ 下的反周期边界扇区！

</details>

### 题目 3：输运代数的结合律上循环方程与局域基变换

设输运代数由构形移位关系 $f(\hat{a}) U(s) = U(s) f(\hat{a} + \mathrm{d}s)$ 与乘法关系 $U(t) U(s) = U(s + t) e^{2\pi i c(t, s; \hat{a})}$ 定义（$r, s, t \in C^{q-1}(X, G)$，$a \in B^q(X, G)$）。（1）从算符乘法结合律 $(U(r)U(t))U(s) = U(r)(U(t)U(s))$ 完整推导出乘子 $c$ 满足的上循环方程；（2）在局域基变换 $\tilde{U}(s) = U(s) e^{2\pi i \lambda(s; \hat{a})}$ 下推导新乘子 $\tilde{c}(t, s; a)$ 的表达式，并直接验证上边缘修正项 $(\delta\lambda)(t, s; a) = \tilde{c}(t, s; a) - c(t, s; a)$ 自动满足（1）中的上循环方程。

<details markdown="1">
<summary>点击显示答案</summary>

**(1) 推导上循环方程**：

分别按两种结合顺序计算三重乘积 $U(r)U(t)U(s)$。

先算左结合 $\bigl(U(r)U(t)\bigr)U(s)$：由乘法关系 $U(r)U(t) = U(t + r) e^{2\pi i c(r, t; \hat{a})}$，得

$$\bigl(U(r)U(t)\bigr)U(s) = U(t + r)\,e^{2\pi i c(r, t; \hat{a})}\,U(s).$$

将对角函数 $f(\hat{a}) = e^{2\pi i c(r, t; \hat{a})}$ 利用移位关系 $f(\hat{a}) U(s) = U(s) f(\hat{a} + \mathrm{d}s)$ 移至 $U(s)$ 右侧：

$$\bigl(U(r)U(t)\bigr)U(s) = U(t + r)\,U(s)\,e^{2\pi i c(r, t; \hat{a} + \mathrm{d}s)}.$$

再对 $U(t + r) U(s)$ 应用一次乘法关系 $U(t + r)U(s) = U(s + t + r) e^{2\pi i c(t+r, s; \hat{a})}$，得

$$\bigl(U(r)U(t)\bigr)U(s) = U(s + t + r)\,e^{2\pi i [c(t+r, s; \hat{a}) + c(r, t; \hat{a} + \mathrm{d}s)]}.$$

再算右结合 $U(r)\bigl(U(t)U(s)\bigr)$：直接先合并 $U(t)U(s) = U(s + t) e^{2\pi i c(t, s; \hat{a})}$，再合并 $U(r)U(s + t) = U(s + t + r) e^{2\pi i c(r, s+t; \hat{a})}$：

$$U(r)\bigl(U(t)U(s)\bigr) = U(r)\,U(s + t)\,e^{2\pi i c(t, s; \hat{a})} = U(s + t + r)\,e^{2\pi i [c(r, s+t; \hat{a}) + c(t, s; \hat{a})]}.$$

因为 $U(s + t + r)$ 是幺正可逆算符，左右两式相等当且仅当右端对角相位算符相等，即对所有 $r, s, t \in C^{q-1}(X, G)$ 与所有构形 $a \in B^q(X, G)$ 在 $\mathbb{R}/\mathbb{Z}$ 中满足上循环方程：

$$c(t, s; a) + c(r, s + t; a) = c(r, t; a + \mathrm{d}s) + c(t + r, s; a) \pmod 1.$$

**(2) 局域基变换与上边缘验证**：

代入 $\tilde{U}(s) = U(s) e^{2\pi i \lambda(s; \hat{a})}$ 计算 $\tilde{U}(t)\tilde{U}(s)$，先用移位关系将 $e^{2\pi i \lambda(t; \hat{a})}$ 移过 $U(s)$：

$$\tilde{U}(t)\tilde{U}(s) = U(t)\,e^{2\pi i \lambda(t; \hat{a})}\,U(s)\,e^{2\pi i \lambda(s; \hat{a})} = U(t)\,U(s)\,e^{2\pi i [\lambda(t; \hat{a} + \mathrm{d}s) + \lambda(s; \hat{a})]}.$$

再用原乘法关系 $U(t)U(s) = U(s + t) e^{2\pi i c(t, s; \hat{a})}$ 及 $U(s + t) = \tilde{U}(s + t) e^{-2\pi i \lambda(s + t; \hat{a})}$：

$$\tilde{U}(t)\tilde{U}(s) = \tilde{U}(s + t)\,e^{2\pi i [c(t, s; \hat{a}) + \lambda(t; \hat{a} + \mathrm{d}s) + \lambda(s; \hat{a}) - \lambda(s + t; \hat{a})]}.$$

由此读出新乘子

$$\tilde{c}(t, s; a) = c(t, s; a) + (\delta\lambda)(t, s; a) \pmod 1, \qquad (\delta\lambda)(t, s; a) \equiv \lambda(t; a + \mathrm{d}s) + \lambda(s; a) - \lambda(s + t; a).$$

直接检验 $\delta\lambda$ 满足上循环方程：计算左端 $(\delta\lambda)(t, s; a) + (\delta\lambda)(r, s + t; a)$：

$$\bigl[\lambda(t; a + \mathrm{d}s) + \lambda(s; a) - \lambda(s + t; a)\bigr] + \bigl[\lambda(r; a + \mathrm{d}s + \mathrm{d}t) + \lambda(s + t; a) - \lambda(s + t + r; a)\bigr]$$

$$= \lambda(t; a + \mathrm{d}s) + \lambda(s; a) + \lambda(r; a + \mathrm{d}s + \mathrm{d}t) - \lambda(s + t + r; a).$$

再计算右端 $(\delta\lambda)(r, t; a + \mathrm{d}s) + (\delta\lambda)(t + r, s; a)$：

$$\bigl[\lambda(r; a + \mathrm{d}s + \mathrm{d}t) + \lambda(t; a + \mathrm{d}s) - \lambda(t + r; a + \mathrm{d}s)\bigr] + \bigl[\lambda(t + r; a + \mathrm{d}s) + \lambda(s; a) - \lambda(s + t + r; a)\bigr]$$

$$= \lambda(r; a + \mathrm{d}s + \mathrm{d}t) + \lambda(t; a + \mathrm{d}s) + \lambda(s; a) - \lambda(s + t + r; a).$$

左右两式逐项精确相等！若 $\lambda$ 是正规化局域函数（$\lambda(0; a) = 0$），则 $(\delta\lambda)(0, s; a) = \lambda(0; a + \mathrm{d}s) + \lambda(s; a) - \lambda(s; a) = 0$ 且 $(\delta\lambda)(t, 0; a) = \lambda(t; a) + \lambda(0; a) - \lambda(t; a) = 0$，自动保持正规化局域性。

</details>

### 题目 4：二维 T-junction 六步统计过程的相位抵消与 Toric Code 费米子计算

在二维格点三叉路口（中心顶点 $0$ 经三条边 $e_1, e_2, e_3$ 连向按逆时针排列的外顶点 $1, 2, 3$）上，设 $U_{0k}$ 将阿贝尔电荷 $g \in G$ 从 $0$ 搬至 $k$（即 $n_0 \mapsto n_0 - g,\; n_k \mapsto n_k + g$）。考虑六步闭路过程 $W = U_{03}^\dagger U_{02} U_{01}^\dagger U_{03} U_{02}^\dagger U_{01}$。（1）对任意初态构形 $a = (n_0, n_1, n_2, n_3) \in G^4$，逐步追踪构形演化验证该过程闭合，并严格证明在任意局域相位重定义 $\tilde{U}_{0k} = U_{0k} e^{2\pi i \lambda_k(\hat{n}_0, \hat{n}_k)}$（仅依赖边 $e_k$ 两端占据数）下，六个局域相位逐对精确抵消；（2）在二维正方格子 toric code 中，为复合费米子 $\varepsilon = e \times m$ 显式写出中心顶点 $0 = (0,0)$ 指向东、北、西三个邻点 $1, 2, 3$ 的微观跃迁算符 $U_{01}, U_{02}, U_{03}$，并在全希尔伯特空间上算出 $W^{(\varepsilon)} = -\mathrm{id}$（与 $W^{(e)} = W^{(m)} = +\mathrm{id}$ 对照）。

<details markdown="1">
<summary>点击显示答案</summary>

**(1) 任意初态的构形闭合与局域相位抵消**：

首先写出共轭算符在局域重定义下的形式：由 $\tilde{U}_{0k} = U_{0k} e^{2\pi i \lambda_k(\hat{n}_0, \hat{n}_k)}$ 取厄米共轭，立得

$$\tilde{U}_{0k}^\dagger = e^{-2\pi i \lambda_k(\hat{n}_0, \hat{n}_k)}\, U_{0k}^\dagger.$$

注意：$\tilde{U}_{0k}$ 的相位 $+\lambda_k$ 在**作用前**的构形上求值，而 $\tilde{U}_{0k}^\dagger$ 的相位 $-\lambda_k$ 在**作用后**的构形上求值！现在从任意初态 $a_0 = (n_0, n_1, n_2, n_3)$ 出发，逐一作用 $\tilde{W} = \tilde{U}_{03}^\dagger \tilde{U}_{02} \tilde{U}_{01}^\dagger \tilde{U}_{03} \tilde{U}_{02}^\dagger \tilde{U}_{01}$ 的每一步：

**第 1 步（作用 $\tilde{U}_{01} = U_{01} e^{2\pi i \lambda_1(\hat{n}_0, \hat{n}_1)}$）**：作用前构形为 $a_0 = (n_0, n_1, n_2, n_3)$，拾取局域相位 $+\lambda_1(n_0, n_1)$；作用后构形变为

$$a_1 = (n_0 - g,\, n_1 + g,\, n_2,\, n_3).$$

**第 2 步（作用 $\tilde{U}_{02}^\dagger = e^{-2\pi i \lambda_2(\hat{n}_0, \hat{n}_2)} U_{02}^\dagger$）**：$U_{02}^\dagger$ 将 $g$ 从 $2$ 搬回 $0$，作用后构形变为

$$a_2 = (n_0,\, n_1 + g,\, n_2 - g,\, n_3),$$

在 $a_2$ 上求值，拾取局域相位 $-\lambda_2(n_0, n_2 - g)$。

**第 3 步（作用 $\tilde{U}_{03} = U_{03} e^{2\pi i \lambda_3(\hat{n}_0, \hat{n}_3)}$）**：在作用前构形 $a_2$ 上求值，拾取局域相位 $+\lambda_3(n_0, n_3)$；作用后构形变为

$$a_3 = (n_0 - g,\, n_1 + g,\, n_2 - g,\, n_3 + g).$$

**第 4 步（作用 $\tilde{U}_{01}^\dagger = e^{-2\pi i \lambda_1(\hat{n}_0, \hat{n}_1)} U_{01}^\dagger$）**：$U_{01}^\dagger$ 将 $g$ 从 $1$ 搬回 $0$，作用后构形变为

$$a_4 = (n_0,\, n_1,\, n_2 - g,\, n_3 + g),$$

在 $a_4$ 上求值，拾取局域相位 $-\lambda_1(n_0, n_1)$。

**第 5 步（作用 $\tilde{U}_{02} = U_{02} e^{2\pi i \lambda_2(\hat{n}_0, \hat{n}_2)}$）**：在作用前构形 $a_4$ 上求值，拾取局域相位 $+\lambda_2(n_0, n_2 - g)$；作用后构形变为

$$a_5 = (n_0 - g,\, n_1,\, n_2,\, n_3 + g).$$

**第 6 步（作用 $\tilde{U}_{03}^\dagger = e^{-2\pi i \lambda_3(\hat{n}_0, \hat{n}_3)} U_{03}^\dagger$）**：$U_{03}^\dagger$ 将 $g$ 从 $3$ 搬回 $0$，作用后构形变为

$$a_6 = (n_0,\, n_1,\, n_2,\, n_3) = a_0,$$

在 $a_6$ 上求值，拾取局域相位 $-\lambda_3(n_0, n_3)$。

检查结果：第一，$a_6 = a_0$，过程对任意初态严格闭合。第二，把六步拾取的局域重定义相位全部相加：

$$\Delta\Phi_\lambda = \bigl[+\lambda_1(n_0, n_1) - \lambda_1(n_0, n_1)\bigr] + \bigl[-\lambda_2(n_0, n_2 - g) + \lambda_2(n_0, n_2 - g)\bigr] + \bigl[+\lambda_3(n_0, n_3) - \lambda_3(n_0, n_3)\bigr] = 0!$$

每一条边上的局域相位函数不仅成对抵消，而且是在**完全相同的自变量取值点**上精确相消，对一切初态构形 $a_0$ 恒成立，因此 $\tilde{W} = W$ 是严格的基无关不变量。

**(2) Toric code 费米子 $\varepsilon = e \times m$ 的显式计算**：

在二维正方格子上，记顶点坐标为 $(x, y) \in \mathbb{Z}^2$，边记为 $\ell_{(x_1,y_1),(x_2,y_2)}$。约定将每个顶点 $v = (x, y)$ 上的 $e$ 粒子与其**东北方**相邻面 $p(v) = (x + \tfrac{1}{2}, y + \tfrac{1}{2})$ 上的 $m$ 粒子绑定成一个复合 $\varepsilon$ 粒子。

取中心顶点 $0 = (0, 0)$（绑面 $p_0 = (\tfrac{1}{2}, \tfrac{1}{2})$），以及逆时针排列的三个邻点：
- 东点 $1 = (1, 0)$（绑面 $p_1 = (\tfrac{3}{2}, \tfrac{1}{2})$）；
- 北点 $2 = (0, 1)$（绑面 $p_2 = (\tfrac{1}{2}, \tfrac{3}{2})$）；
- 西点 $3 = (-1, 0)$（绑面 $p_3 = (-\tfrac{1}{2}, \tfrac{1}{2})$）。

搬运 $e$ 粒子需在连接两顶点的原格子边上施加 $Z$；搬运 $m$ 粒子需在分隔两面的共享原格子边上施加 $X$。由此写出三个微观跃迁算符（命名涉及的五条边：$h_1 = \ell_{(0,0),(1,0)}$、$v_1 = \ell_{(1,0),(1,1)}$、$v_0 = \ell_{(0,0),(0,1)}$、$h_2 = \ell_{(0,1),(1,1)}$、$h_3 = \ell_{(-1,0),(0,0)}$）：

$$U_{01}^{(\varepsilon)} = Z_{h_1}\, X_{v_1}, \qquad U_{02}^{(\varepsilon)} = Z_{v_0}\, X_{h_2}, \qquad U_{03}^{(\varepsilon)} = Z_{h_3}\, X_{v_0}.$$

每个算符中的两条边互异，因此三者均厄米且平方为单位阵：$U_{0k}^\dagger = U_{0k}$、$(U_{0k})^2 = \mathrm{id}$。检查两两对易关系：
- $U_{01}$ 与 $U_{02}$ 支撑在 $\{h_1, v_1\}$ 与 $\{v_0, h_2\}$，无共享边 $\implies U_{01}U_{02} = +U_{02}U_{01}$；
- $U_{01}$ 与 $U_{03}$ 支撑在 $\{h_1, v_1\}$ 与 $\{h_3, v_0\}$，无共享边 $\implies U_{01}U_{03} = +U_{03}U_{01}$；
- $U_{02}$ 与 $U_{03}$ 恰好共享唯一公共边 $v_0 = \ell_{(0,0),(0,1)}$，且前者放 $Z_{v_0}$、后者放 $X_{v_0}$ $\implies U_{02}U_{03} = -U_{03}U_{02}$！

将这三条关系代入 $W^{(\varepsilon)} = U_{03} U_{02} U_{01} U_{03} U_{02} U_{01}$：先把最右端的 $U_{01}$ 向左穿过 $U_{02}$ 和 $U_{03}$（均对易）并与中间的 $U_{01}$ 消去，再利用 $U_{02} U_{03} = -U_{03} U_{02}$：

$$W^{(\varepsilon)} = U_{03}\,U_{02}\,(U_{01}^2)\,U_{03}\,U_{02} = U_{03}\,U_{02}\,U_{03}\,U_{02} = -U_{03}^2\,U_{02}^2 = -\mathrm{id}.$$

该结果在**整个多体希尔伯特空间**上恒等于 $-\mathrm{id}$（与初态完全无关），直接证明 $\varepsilon$ 是费米子！对比单独的 $e$ 粒子（$U_{01}^{(e)} = Z_{h_1}, U_{02}^{(e)} = Z_{v_0}, U_{03}^{(e)} = Z_{h_3}$ 两两对易）与 $m$ 粒子（$U_{01}^{(m)} = X_{v_1}, U_{02}^{(m)} = X_{h_2}, U_{03}^{(m)} = X_{v_0}$ 两两对易），立刻有 $W^{(e)} = W^{(m)} = +\mathrm{id}$（玻色子）。

</details>

### 题目 5：滤过分类定理的逐层解剖——对比二维 $0$-form 与二维 $1$-form 对称性

应用第 5.2 节的滤过分类定理 $F_m / F_{m-1} \cong I_m / N_m$（其中 $N_m \subseteq I_m \subseteq H^{d+1-m}(K(G, q), Q_m)$，$m = -1, 0, \dots, d - q + 1$），设 $G$ 为有限阿贝尔群，已知 $Q_{-1} = \mathbb{R}/\mathbb{Z}$、$Q_0 = 0$、$Q_1 \cong \mathbb{Q}_{\gt 0}^\times \cong \bigoplus_{p\text{ 素数}}\mathbb{Z}$、$Q_2 = 0$。请分别对（1）二维 $0$-form 对称性（$d = 2, q = 1$）与（2）二维 $1$-form 对称性（$d = 2, q = 2$）列出全部 $m$ 层的上同调群 $H^{d+1-m}(K(G, q), Q_m)$，利用万有系数定理与 $K(G, 1), K(G, 2)$ 的低阶同调群计算各层是否非零，并指出哪些层对应传统反常、哪些层对应 GNVW 边界信息流。

<details markdown="1">
<summary>点击显示答案</summary>

先回忆整系数万有系数定理（UCT，见[同调代数篇](../../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)）：对任意拓扑空间 $Y$ 与阿贝尔群系数 $A$，存在分裂短正合列

$$0 \longrightarrow \operatorname{Ext}^1_{\mathbb{Z}}\bigl(H_{n-1}(Y, \mathbb{Z}),\, A\bigr) \longrightarrow H^n(Y, A) \longrightarrow \operatorname{Hom}_{\mathbb{Z}}\bigl(H_n(Y, \mathbb{Z}),\, A\bigr) \longrightarrow 0.$$

当 $A = Q_1 \cong \bigoplus_{p\text{ 素数}}\mathbb{Z}$ 时，$Q_1$ 是无挠自由阿贝尔群，因此对任意**有限**阿贝尔群 $H$ 有

$$\operatorname{Hom}_{\mathbb{Z}}(H, Q_1) = 0, \qquad \operatorname{Ext}^1_{\mathbb{Z}}(H, Q_1) \cong \bigoplus_{p\text{ 素数}} \operatorname{Ext}^1_{\mathbb{Z}}(H, \mathbb{Z}) \cong \bigoplus_{p\text{ 素数}} \hat{H},$$

其中 $\hat{H} = \operatorname{Hom}(H, \mathbb{R}/\mathbb{Z}) \cong H$（由短正合列 $0 \to \mathbb{Z} \to \mathbb{R} \to \mathbb{R}/\mathbb{Z} \to 0$ 的长正合列立得 $\operatorname{Ext}^1_{\mathbb{Z}}(H, \mathbb{Z}) \cong \operatorname{Hom}(H, \mathbb{R}/\mathbb{Z})$）。

**(1) 二维 $0$-form 对称性（$d = 2, q = 1$）**：

滤过指标 $m$ 取遍 $-1, 0, 1, 2$（上限 $d - q + 1 = 2$），分类空间为 $K(G, 1) = BG$，其低阶整系数同调为 $H_1(BG, \mathbb{Z}) \cong G$（有限）且 $H_2(BG, \mathbb{Z}) = \Lambda^2 G$（有限）。逐层列表如下：

- **$m = -1$ 阶**：上同调群 $H^4(BG, Q_{-1}) = H^4(BG, \mathbb{R}/\mathbb{Z})$。这一层对应**二维 $0$-form 对称性的传统 't Hooft 反常**（即三维玻色子群上同调 SPT 的二维边界反常）。
- **$m = 0$ 阶**：上同调群 $H^3(BG, Q_0) = H^3(BG, 0) = 0$。故 $F_0 = F_{-1}$。
- **$m = 1$ 阶**：上同调群 $H^2(BG, Q_1)$。代入 UCT：

$$H^2(BG, Q_1) \cong \operatorname{Hom}\bigl(H_2(BG, \mathbb{Z}), Q_1\bigr) \oplus \operatorname{Ext}^1_{\mathbb{Z}}\bigl(H_1(BG, \mathbb{Z}), Q_1\bigr) = 0 \oplus \bigoplus_{p\text{ 素数}} \hat{G} \neq 0!$$

这一层正是[第 15 章](15-spt-group-cohomology-lattice-anomalies.md)的**二维圆盘边界 GNVW 信息流障碍**——将 $0$-form 对称性截断到二维圆盘上后，两群元乘积在圆盘一维边界上留下非平凡手征移位，定义了一个 $Q_1$ 值 $2$-上循环！
- **$m = 2$ 阶**：上同调群 $H^1(BG, Q_2) = H^1(BG, 0) = 0$（由 Freedman–Hastings 定理 $Q_2 = 0$）。故 $F_2 = F_1$。

综上，二维 $0$-form 格点有限阿贝尔对称性存在**两个非平凡层**：底层的传统反常层 $H^4(BG, \mathbb{R}/\mathbb{Z})$ 与上层的边界 GNVW 信息流层 $H^2(BG, Q_1)$，通过短正合列（扩张）拼接成完整分类群。

**(2) 二维 $1$-form 对称性（$d = 2, q = 2$）**：

滤过指标 $m$ 取遍 $-1, 0, 1$（上限 $d - q + 1 = 1$），分类空间为 $K(G, 2)$。由 Eilenberg–MacLane 空间定义，$\pi_1(K(G, 2)) = 0$、$\pi_2(K(G, 2)) = G$；由 Hurewicz 定理立刻得到其低阶整系数同调群：

$$H_1\bigl(K(G, 2), \mathbb{Z}\bigr) = 0, \qquad H_2\bigl(K(G, 2), \mathbb{Z}\bigr) \cong G\ (\text{有限}).$$

逐层计算：

- **$m = -1$ 阶**：上同调群 $H^4(K(G, 2), Q_{-1}) = H^4(K(G, 2), \mathbb{R}/\mathbb{Z}) \cong \operatorname{Quad}(G, \mathbb{R}/\mathbb{Z})$。这一层对应**二维 $1$-form 对称性的传统 't Hooft 反常**（借由规范-时间对偶，恰好等价于二维阿贝尔任意子的自旋与互编织全套统计，如 toric code 的混合反常）。
- **$m = 0$ 阶**：上同调群 $H^3(K(G, 2), Q_0) = 0$。
- **$m = 1$ 阶**：上同调群 $H^2(K(G, 2), Q_1)$。代入 UCT：

$$H^2\bigl(K(G, 2), Q_1\bigr) \cong \operatorname{Hom}\bigl(H_2(K(G, 2), \mathbb{Z}), Q_1\bigr) \oplus \operatorname{Ext}^1_{\mathbb{Z}}\bigl(H_1(K(G, 2), \mathbb{Z}), Q_1\bigr) = \operatorname{Hom}(G, Q_1) \oplus \operatorname{Ext}^1_{\mathbb{Z}}(0, Q_1) = 0!$$

（因为 $G$ 有限而 $Q_1$ 无挠，且 $H_1 = 0$！）物理上也很直白：二维 $1$-form 对称性算符 $U_g(\gamma)$ 本身是一维闭弦上的 QCA，但有限阶关系 $U_g(\gamma)^n = \mathrm{id}$ 迫使其 GNVW 指标满足 $\operatorname{ind}(U_g(\gamma))^n = 1 \implies \operatorname{ind}(U_g(\gamma)) = 1$，不存在任何非平凡边界 GNVW 信息流！

因此，与二维 $0$-form 对称性不同，二维有限阿贝尔 $1$-form 对称性的所有 $m \ge 0$ 高层全部严格归零，整个滤过坍缩到唯一的 $m = -1$ 传统反常层 $H^4(K(G, 2), \mathbb{R}/\mathbb{Z})$！

</details>

---

## 参考

- D. Gaiotto, A. Kapustin, N. Seiberg, and B. Willett, *Generalized Global Symmetries*, JHEP 02 (2015) 172, [arXiv:1412.5148](https://arxiv.org/abs/1412.5148)（高阶形式对称性、拓扑算符与禁闭/拓扑序统一框架的奠基论文）.
- J. McGreevy, *Generalized Symmetries in Condensed Matter*, Annu. Rev. Condens. Matter Phys. **14**, 57–82 (2023), [arXiv:2204.03045](https://arxiv.org/abs/2204.03045)（面向凝聚态读者的广义对称性综述，详述 toric code、格点规范化与涌现高阶对称性）.
- M. Levin and X.-G. Wen, *Fermions, strings, and gauge fields in lattice spin models*, Phys. Rev. B **67**, 245316 (2003); A. Kitaev, *Anyons in an exactly solved model and beyond*, Ann. Phys. **321**, 2–111 (2006)（三叉路口 T-junction 统计过程与任意子跃迁代数的经典源头）.
- H. Xue, *Axiomatic Theory of Statistics of Topological Excitations* (2024), [arXiv:2412.07653](https://arxiv.org/abs/2412.07653)（构形与局域性公理、输运代数及 $H^{d+2}(K(G,q), \mathbb{R}/\mathbb{Z})$ 完备统计分类定理）.
- H. Xue, *Gauge-Time Duality and Classification of Finite Symmetries on Lattices* (2026), [arXiv:2607.06279](https://arxiv.org/abs/2607.06279)（规范-时间对偶与任意维格点有限阿贝尔对称性滤过分类定理，配套导读见[论文阅读第 5 篇](../../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)）.
