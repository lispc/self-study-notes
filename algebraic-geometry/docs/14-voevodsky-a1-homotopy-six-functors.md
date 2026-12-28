# Voevodsky 混合动机、$\mathbb{A}^1$-同伦论与六函子形式体系

> **路线图位置**：代数几何 · 第五部分（纯动机梦想、标准猜想与现代同伦动机 · *Post-Millennium Problem 3*）· 第 14 章  
> **前置知识**：[Grothendieck 动机（Motives）入门](./07-grothendieck-motives.md)、[代数闭链、动机上同调与 Beilinson 猜想](./08-motivic-cohomology-beilinson-conjectures.md)、[Hodge 猜想、Tate 猜想与 Grothendieck 标准猜想](./12-hodge-tate-standard-conjectures.md)、[Tannaka 范畴与动机伽罗瓦群](./13-tannakian-categories-motivic-galois-group.md)、[曲面、亏格与基本群](../../topology/docs/02-surfaces-genus-fundamental-group.md)、[同调与上同调入门](../../topology/docs/03-homology-and-cohomology.md)、[模、张量积与范畴](../../abstract-algebra/docs/07-modules-tensors-categories.md)、[Galois 上同调、Selmer 群与 Euler 系统入门](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)、[Bloch–Kato 猜想与 Tamagawa 数猜想](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)、[二次型与局部-全局原理](../../number-theory/docs/19-quadratic-forms-hasse-minkowski.md)  
> **学习目标**：理解为何非光滑/非射影簇迫使我们走向混合动机，以及 Beilinson（2010）为何指出“先构造阿贝尔混合动机范畴 $\mathcal{MM}(k)$”在特征 $0$ 下绕不开标准猜想；掌握 Voevodsky 绕道直接构造三角范畴 $\mathrm{DM}(k)$ 的四步路线（有限对应、Nisnevich 带转移层、$\mathbb{A}^1$-局部化、倒置 $\mathbb{Z}(1)$）；掌握 Morel–Voevodsky $\mathbb{A}^1$-同伦论的核心替换 $[0,1] \rightsquigarrow \mathbb{A}^1$、Nisnevich 拓扑的精确角色、双指标球面 $\mathbb{P}^1 \simeq S^{2,1}$ 与 $\mathbb{A}^n \setminus \{0\} \simeq S^{2n-1,n}$ 的显式推导以及稳定范畴 $\mathrm{SH}(k)$；理解 Milnor $K$-理论、伽罗瓦符号与 Voevodsky–Rost 的 Milnor 猜想 / 范数剩余同构定理（并彻底厘清两座同名的“Bloch–Kato 猜想”）；最后看懂现代数学如何用稳定 $(\infty,1)$-范畴与 Grothendieck 六函子形式体系把整套动机上同调机器推向任意基概形（并用离散集合上的向量空间层亲手验算全部六个函子）。

---

## 1. 一句话总结

**Grothendieck 的纯动机与阿贝尔混合动机梦想被标准猜想挡住了去路，而 Voevodsky 与 Morel 通过一次彻底的范式反转——跳过阿贝尔范畴 $\mathcal{MM}(k)$、用仿射直线 $\mathbb{A}^1$ 代替单位区间 $[0,1]$ 直接构造导出/同伦动机范畴 $\mathrm{DM}(k)$ 与 $\mathrm{SH}(k)$——不仅正面攻克了 Milnor 猜想与范数剩余同构定理，更在 21 世纪演进为以稳定 $(\infty,1)$-范畴和 Grothendieck 六函子形式体系为骨架的现代算术几何通用引擎。**

---

## 2. 混合动机为何撞墙，Voevodsky 如何绕道？

在[第 12 章](./12-hodge-tate-standard-conjectures.md)与[第 13 章](./13-tannakian-categories-motivic-galois-group.md)中，我们看到 Grothendieck 为**光滑射影簇**构想的纯动机范畴 $\mathrm{Mot}(k)$ 是一座半单的 Tannaka 范畴：它的每个对象都能干脆地拆成单一权重的不可约积木。然而一旦走出“光滑射影”的温室，几何世界立刻呈现出更丰富、也更棘手的结构。

### 2.1 从纯动机到混合动机：穿孔直线与 Kummer 动机

现实中的代数簇既可能**不光滑**（带有奇点，例如节点三次曲线 $y^2 = x^3 + x^2$），也可能**不射影**（挖掉了某些闭子簇，例如仿射空间 $\mathbb{A}^n$ 或穿孔直线 $\mathbb{G}_m = \mathbb{A}^1 \setminus \{0\}$）。Deligne 在 1970 年代发现，这类一般代数簇的上同调不再是单一权重的“纯”结构，而是携带着一条**权重滤过（weight filtration）** $W_\bullet$，其相伴分次块 $\operatorname{Gr}^W_m H^k(X)$ 才是纯权重 $m$ 的——这就是**混合动机（mixed motives）**的物理/几何原型。

看两个最接地气的算例：

**1.** **穿孔射影直线 $\mathbb{G}_m = \mathbb{P}^1 \setminus \{0, \infty\}$**：
在复数域下，$\mathbb{G}_m(\mathbb{C}) = \mathbb{C}^\times$ 同伦等价于圆周 $S^1$，所以 $H^0(\mathbb{G}_m(\mathbb{C}), \mathbb{Z}) \cong \mathbb{Z}$ 且 $H^1(\mathbb{G}_m(\mathbb{C}), \mathbb{Z}) \cong \mathbb{Z}$。但是 $H^1(\mathbb{G}_m)$ 的权重**不是 $1$，而是 $2$**！原因在 de Rham 侧一目了然：它的生成元是对数微分形式 $\omega = \frac{\mathrm{d}z}{z}$，绕单位圆一周的积分周期是 $\oint \frac{\mathrm{d}z}{z} = 2\pi i$，这恰好是 Tate 扭转 $\mathbb{Z}(-1)$（Hodge 型 $(1,1)$，权重 $2$）的标志。用[第 7 章](./07-grothendieck-motives.md)的动机语言（并在下文采用 Voevodsky 标准的**协变**同调记号 $M(X)$，使 $M(\mathbb{P}^1) \cong \mathbb{Z}(0) \oplus \mathbb{Z}(1)[2]$），我们有

$$M(\mathbb{G}_m) \;\cong\; \mathbb{Z}(0) \oplus \mathbb{Z}(1)[1].$$

**2.** **Kummer 动机 $[\mathbb{G}_m, a]$——真正“拆不开”的非平凡扩张**：
$\mathbb{G}_m$ 本身还是直和，似乎不够“混合”。现在任取 $a \in k^\times \setminus \{1\}$，考虑相对偶 $(\mathbb{G}_m, \{1, a\})$ 的相对上同调 $H^1(\mathbb{G}_m, \{1, a\})$。由相对上同调长正合列

$$0 \longrightarrow H^0(\mathbb{G}_m) \longrightarrow H^0(\{1, a\}) \longrightarrow H^1(\mathbb{G}_m, \{1, a\}) \longrightarrow H^1(\mathbb{G}_m) \longrightarrow 0,$$

其中 $\operatorname{coker}\bigl(H^0(\mathbb{G}_m) \to H^0(\{1, a\})\bigr) \cong \mathbb{Z}(0)$（权重 $0$），而 $H^1(\mathbb{G}_m) \cong \mathbb{Z}(-1)$（权重 $2$），于是得到一条**短正合列**：

$$0 \longrightarrow \mathbb{Z}(0) \longrightarrow H^1(\mathbb{G}_m, \{1, a\}) \longrightarrow \mathbb{Z}(-1) \longrightarrow 0.$$

（对偶成同调/协变形式的 Kummer 动机 $K_a$，则是用 $\mathbb{Z}(1)$ 去扩张 $\mathbb{Z}(0)$：$0 \to \mathbb{Z}(1) \to K_a \to \mathbb{Z}(0) \to 0$。）这条短正合列**一般不分裂**！只要计算它的复周期矩阵就能亲眼看见原因：取相对同调 $H_1(\mathbb{G}_m(\mathbb{C}), \{1,a\}; \mathbb{Z})$ 的基为从 $1$ 到 $a$ 的路径 $\gamma_0$ 与绕原点的单位圆 $\gamma_1$，取相对 de Rham 上同调的基为 $\omega_0 = \mathrm{d}f$（其中 $f(1) = 0, f(a) = 1$）与 $\omega_1 = \frac{\mathrm{d}z}{z}$，逐项积分立刻得到

$$\begin{pmatrix} \int_{\gamma_0} \omega_0 & \int_{\gamma_1} \omega_0 \\ \int_{\gamma_0} \omega_1 & \int_{\gamma_1} \omega_1 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ \log a & 2\pi i \end{pmatrix}.$$

左下角那个赫然出现的 **$\log a$**，正是把两个纯权重块 $\mathbb{Z}(0)$ 与 $\mathbb{Z}(1)$ 焊死在一起的胶水！在理想的阿贝尔混合动机范畴 $\mathcal{MM}(k)$ 中，所有这类扩张类构成群

$$\operatorname{Ext}^1_{\mathcal{MM}(k)}\bigl(\mathbb{Q}(0), \mathbb{Q}(1)\bigr) \;\cong\; k^\times \otimes_{\mathbb{Z}} \mathbb{Q},$$

其中 $a \in k^\times$ 恰好对应 Kummer 动机 $K_a$。回顾[第 8 章](./08-motivic-cohomology-beilinson-conjectures.md)的动机上同调 $H^1_{\mathcal{M}}(\operatorname{Spec} k, \mathbb{Q}(1)) \cong k^\times \otimes \mathbb{Q}$——这绝非巧合！Beilinson 预言：**一切动机上同调群本质上都是混合动机范畴里的 $\operatorname{Ext}$ 群**：

$$H^p_{\mathcal{M}}(X, \mathbb{Q}(q)) \;\cong\; \operatorname{Ext}^p_{\mathcal{MM}(k)}\bigl(\mathbb{Q}(0),\, h(X)(q)\bigr) \;\cong\; \operatorname{Hom}_{D^b(\mathcal{MM}(k))}\bigl(M(X),\, \mathbb{Q}(q)[p]\bigr).$$

### 2.2 Beilinson 的关键观察（2010）：为何至今造不出 $\mathcal{MM}(k)$？

既然混合动机如此美妙，数学家自然想先构造出阿贝尔范畴 $\mathcal{MM}(k)$（让它成为包含纯动机的非半单 Tannaka 范畴），再去取它的导出范畴 $D^b(\mathcal{MM}(k))$。然而几十年过去了，哪怕对 $k = \mathbb{Q}$，人类依然没能构造出 $\mathcal{MM}(k)$！

为什么？Alexander Beilinson 在 2010 年的一篇短文（*Remarks on Grothendieck's standard conjectures*）里点破了这堵铁墙的真相：

> **Beilinson 观察（2010）**：设 $\operatorname{char} k = 0$。假设我们已经有了有理系数混合动机的三角范畴 $\mathrm{DM}_{\mathrm{gm}}(k, \mathbb{Q})$，并且它配备了一个**动机 $t$-结构**（motivic $t$-structure），其核心（heart）正是期望中的阿贝尔混合动机范畴 $\mathcal{MM}(k)$，使得 Betti（或 $\ell$-进）实现函子 $R\colon \mathrm{DM}_{\mathrm{gm}}(k, \mathbb{Q}) \to D^b(\mathrm{Vec}_{\mathbb{Q}})$ 是 $t$-正合且保守的（即 $R(E) \simeq 0 \implies E \simeq 0$）。**那么，Grothendieck 的全部标准猜想（见[第 12 章](./12-hodge-tate-standard-conjectures.md)）都将作为推论自动成立！**

这条论证极其精悍，只用三步就能看穿：

**1.** **推导出 Künneth 标准猜想 $C(X)$**：对任意 $d$ 维光滑射影簇 $X/k$，超平面截面给出的 Lefschetz 算子 $L\colon M(X) \to M(X)(1)[2]$ 在实现函子 $R$ 下满足经典的**硬 Lefschetz 定理**——即 $R(L^{d-i})\colon H^i(X) \xrightarrow{\sim} H^{2d-i}(X)(d-i)$ 是同构。因为 $R$ 是 $t$-正合且保守的，这立刻推出 $L^{d-i}$ 在阿贝尔核心 $\mathcal{MM}(k)$ 的上同调对象之间也是同构：$\mathcal{H}^i(M(X)) \xrightarrow{\sim} \mathcal{H}^{2d-i}(M(X))(d-i)$。此时应用 **Deligne 分裂定理（1968）**，对象 $M(X)$ 在 $\mathrm{DM}_{\mathrm{gm}}(k, \mathbb{Q})$ 内自动分裂为直和

$$M(X) \;\cong\; \bigoplus_{i=0}^{2d} \mathcal{H}^i(M(X))[-i].$$

于是投射到第 $i$ 项的投影算子 $\pi_i \in \operatorname{End}_{\mathrm{DM}}(M(X)) \cong \mathrm{CH}^d(X \times X)_{\mathbb{Q}}$ 必然是代数闭链——这正是 **Künneth 标准猜想 $C(X)$**！

**2.** **推导出 Lefschetz 标准猜想 $B(X)$**：既然 $M(X)$ 已在 $\mathrm{DM}_{\mathrm{gm}}(k, \mathbb{Q})$ 中分裂为各 $\mathcal{H}^i(M(X))[-i]$ 的直和，那么同构 $L^{d-i}$ 在 $\mathcal{MM}(k)$ 中的逆态射 $\Lambda$ 同样落在 $\mathrm{DM}_{\mathrm{gm}}(k, \mathbb{Q})$ 的态射空间里，也就是一个代数对应——这正是 **Lefschetz 标准猜想 $B(X)$**！

**3.** **推导出同调等价 = 数值等价 $D(X)$**：在特征 $0$ 下，如[第 12 章](./12-hodge-tate-standard-conjectures.md)所证明的，Lefschetz 标准猜想 $B(X)$ 结合复代数簇上的经典 Hodge 指标定理，立刻推出 $D(X)$（从而纯同调动机范畴半单，并使[第 13 章](./13-tannakian-categories-motivic-galois-group.md)的 Tannaka 动机伽罗瓦群彻底落袋）。

**结论振聋发聩**：在特征 $0$ 下，试图“先造出阿贝尔范畴 $\mathcal{MM}(k)$”根本不是通往标准猜想的垫脚石——它**至少和标准猜想本身一样难**！

### 2.3 Voevodsky 的天才绕道：直接构造三角范畴 $\mathrm{DM}(k)$

面对 Beilinson 揭示的这堵高墙，传统同调代数的顺序是“先造阿贝尔范畴 $\mathcal{A}$，再取导出范畴 $D^b(\mathcal{A})$”。Vladimir Voevodsky（与 Andrei Suslin、Eric Friedlander 合作，2000）提出了一个逆天的想法：

> **既然阿贝尔核心 $\mathcal{MM}(k)$ 被标准猜想锁死了，那我们干脆不要先造 $\mathcal{MM}(k)$——直接从光滑代数簇 $\mathrm{Sm}_k$ 出发，一步到位构造出它“理应拥有”的三角导出范畴 $\mathrm{DM}(k)$！**

这套构造包含四个环环相扣的步骤（设基域 $k$ 完美，如 $\operatorname{char} k = 0$ 或有限域）：

**1.** **用有限对应取代普通态射（范畴 $\mathrm{Cor}_k$）**：
普通光滑簇范畴 $\mathrm{Sm}_k$ 不是加法范畴，也缺少有限域扩张上的**迹 / 转移映射（transfers）**。因此保留对象为全体光滑分离 $k$-概形 $\mathrm{Sm}_k$，但把态射群扩大为**有限对应群** $\mathrm{Cor}_k(X, Y)$：它是由 $X \times_k Y$ 中所有“在 $X$ 的某个连通分支上**有限且满射**”的整闭子概形 $Z$ 生成的自由阿贝尔群。
- 每个普通态射 $f\colon X \to Y$ 的图 $\Gamma_f \subset X \times Y$ 都是有限对应；
- 反过来，若 $p\colon Y \to X$ 是有限平坦（例如有限可分域扩张 $\operatorname{Spec} L \to \operatorname{Spec} k$），其转置图 $\Gamma_p^{\top} \subset X \times Y$ 也是有限对应！这就把域扩张的范数/迹映射原生编进了态射里。

**2.** **取带转移的 Nisnevich 层并形成链复形**：
考虑从 $\mathrm{Cor}_k^{\mathrm{op}}$ 到阿贝尔群 $\mathrm{Ab}$ 的加法反变函子，称为**带转移的预层**（presheaves with transfers）；要求它在下一节将详述的 **Nisnevich 拓扑**下满足层公理，便得到一个货真价实的阿贝尔范畴 $\mathrm{Shv}_{\mathrm{Nis}}^{\mathrm{tr}}(k)$！每个光滑簇 $X$ 对应一个可表带转移层 $\mathbb{Z}_{\mathrm{tr}}(X) := \mathrm{Cor}_k(-, X)$。接着取该阿贝尔范畴的无界链复形导出范畴 $D\bigl(\mathrm{Shv}_{\mathrm{Nis}}^{\mathrm{tr}}(k)\bigr)$。

**3.** **强制实施 $\mathbb{A}^1$-同伦不变性**：
在 $D\bigl(\mathrm{Shv}_{\mathrm{Nis}}^{\mathrm{tr}}(k)\bigr)$ 中，把所有形如投影 $\mathbb{Z}_{\mathrm{tr}}(X \times \mathbb{A}^1) \to \mathbb{Z}_{\mathrm{tr}}(X)$ 的态射强行“局部化”为同构（Verdier 局部化，等价于筛出所有 $\mathbb{A}^1$-局部复形）。由此得到的三角范畴称为**有效动机范畴 $\mathrm{DM}^{\mathrm{eff}}(k)$**，每个光滑簇 $X$ 在其中的像记为动机 $M(X)$。
在 $\mathrm{DM}^{\mathrm{eff}}(k)$ 里，射影直线干净地分裂为

$$M(\mathbb{P}^1) \;\cong\; \mathbb{Z}(0) \oplus \mathbb{Z}(1)[2],$$

从而直接定义出 **Tate 动机** $\mathbb{Z}(1)$（且 $\mathbb{Z}(q) := \mathbb{Z}(1)^{\otimes q}$）！同时，对偶于经典 Chow 动机时务必留意**协变与反变约定**：[第 7 章](./07-grothendieck-motives.md)里的纯 Chow 动机 $h(X)$ 是反变的（故 $\operatorname{Hom}(h(X), h(Y)) = \mathrm{CH}^{\dim X}(X \times Y)_{\mathbb{Q}}$），而 Voevodsky 的 $M(X)$ 是**协变**的，因此对光滑射影簇 $X, Y$ 有

$$\operatorname{Hom}_{\mathrm{DM}(k)}\bigl(M(X),\, M(Y)\bigr) \;\cong\; \mathrm{CH}^{\dim Y}(X \times Y).$$

**4.** **倒置 Tate 扭转 $\mathbb{Z}(1)$**：
为了容纳负权重的 Tate 扭转 $\mathbb{Z}(-1)$ 并让 Poincaré 对偶 $M(X)^\vee \cong M(X)(-d)[-2d]$ 成立，我们把张量函子 $-\otimes \mathbb{Z}(1)$ 形式求逆（即过渡到 $\mathbb{Z}(1)$-谱），就得到了完整的 **Voevodsky 混合动机三角范畴 $\mathrm{DM}(k)$**（以及由光滑簇生成的紧/几何子范畴 $\mathrm{DM}_{\mathrm{gm}}(k)$）。Voevodsky 在极具技术含量的**消去定理（Cancellation Theorem）**中证明：函子 $-\otimes \mathbb{Z}(1)$ 在 $\mathrm{DM}^{\mathrm{eff}}(k)$ 上**本来就是满忠实的**——倒置它不会丢失任何信息！

**立竿见影的巨大回报**：在[第 8 章](./08-motivic-cohomology-beilinson-conjectures.md)里必须借助高阶 Chow 群或 $K$-群的 Adams 特征空间才能费力定义的**动机上同调**，如今在 $\mathrm{DM}(k)$ 中化作了一个干净得令人窒息的 **$\operatorname{Hom}$-群**：

$$\boxed{\;H^{p, q}_{\mathcal{M}}(X, \mathbb{Z}) \;\cong\; \operatorname{Hom}_{\mathrm{DM}(k)}\!\bigl(M(X),\, \mathbb{Z}(q)[p]\bigr)\;}$$

（在有理系数下即[第 8 章](./08-motivic-cohomology-beilinson-conjectures.md)的 $H^p_{\mathcal{M}}(X, \mathbb{Q}(q))$；当 $p = 2q$ 时，它直接还原整系数 Chow 群 $\mathrm{CH}^q(X)$！）。更棒的是，无需证明任何一条标准猜想，整套 $\mathrm{DM}(k)$ 已经完全严格地建立起来，随时可以投入战斗。

---

## 3. Morel–Voevodsky $\mathbb{A}^1$-同伦论：用仿射直线做代数拓扑

$\mathrm{DM}(k)$ 是“线性化/同调化”的动机世界（类似于经典代数拓扑里的导出链复形范畴 $D(\mathrm{Ab})$）。然而要想攻克 Milnor 猜想这类深水区问题，只靠线性的链复形远远不够——就像经典拓扑学里必须有**空间、同伦群、球面、Steenrod 运算与谱（spectra）**一样，代数几何需要一套真正的**非线性同伦论**。1999 年，Fabien Morel 与 Vladimir Voevodsky 联手创立了 **$\mathbb{A}^1$-同伦论**。

### 3.1 核心替换：$[0,1] \rightsquigarrow \mathbb{A}^1$

回顾[拓扑学第 2 章](../../topology/docs/02-surfaces-genus-fundamental-group.md)与[第 3 章](../../topology/docs/03-homology-and-cohomology.md)：两个连续映射 $f, g\colon X \to Y$ 同伦，意味着存在连续映射 $H\colon X \times [0,1] \to Y$ 满足 $H|_{t=0} = f$ 与 $H|_{t=1} = g$。整座代数拓扑大厦——收缩、悬垂、映射锥、纤维列、同调公理——全建立在实单位区间 $[0,1]$ 可缩这一块基石上。

但在代数几何里（特别是定义在 $\mathbb{Q}$ 或有限域 $\mathbb{F}_p$ 上的概形里），根本不存在实区间 $[0,1]$！多项式函数既没有分段黏合，也没有边界点 $0 \le t \le 1$ 的不等式约束。Morel 与 Voevodsky 做出了最自然也最惊世骇俗的替换：

$$\text{实单位区间 } [0, 1] \quad\rightsquigarrow\quad \text{仿射直线 } \mathbb{A}^1 = \operatorname{Spec} k[t] \quad (\text{带两个有理点 } 0, 1 \in \mathbb{A}^1(k)).$$

于是：
- 两个代数态射 $f, g\colon X \to Y$ 称为**初等 $\mathbb{A}^1$-同伦**的，如果存在代数态射 $H\colon X \times \mathbb{A}^1 \to Y$ 使得 $H(-, 0) = f$ 且 $H(-, 1) = g$；
- 所有仿射空间 $\mathbb{A}^n$ 都是 $\mathbb{A}^1$-可缩的（取 $H(x, t) = tx$ 把恒等映射多项式地缩到原点 $0$！）；
- 为了能自由做商空间（如 $\mathbb{A}^n / (\mathbb{A}^n \setminus \{0\})$）、推出和悬垂，我们先将 $\mathrm{Sm}_k$ 嵌入到**单纯 Nisnevich 层**（simplicial Nisnevich sheaves，既允许几何黏合又允许组合拓扑黏合的“动机空间”），再把所有投影 $X \times \mathbb{A}^1 \to X$ 强行变成弱等价，便得到**不稳定 $\mathbb{A}^1$-同伦范畴 $\mathcal{H}(k)$**（带基点版本记作 $\mathcal{H}_\bullet(k)$）。

### 3.2 Nisnevich 拓扑：恰好夹在 Zariski 与 étale 之间

构造动机空间时，选哪一种 Grothendieck 拓扑做“局部黏合”是成败关键。我们早已熟悉两种拓扑（[第 1 章](./01-affine-and-projective-varieties.md)的 Zariski 拓扑与[第 6 章](./06-weil-cohomology-and-etale-cohomology.md)的 étale 拓扑），但它们对动机同伦论而言恰好“一个太粗、一个太细”：

**1.** **Zariski 拓扑太粗**：
光滑 $n$ 维微分流形局部一定微分同胚于 $\mathbb{R}^n$，但光滑 $n$ 维代数簇在 **Zariski 拓扑下局部并不同构于 $\mathbb{A}^n$**（例如非有理光滑曲线的任何非空 Zariski 开集都不可能同构于 $\mathbb{A}^1$ 的开集）。因此，只用 Zariski 拓扑无法把一般光滑簇局部化到仿射空间 $\mathbb{A}^n$ 上，也得不到管状邻域与纯性定理（homotopy purity）。

**2.** **étale 拓扑太细**：
étale 拓扑虽然能让每个光滑簇局部同构于 $\mathbb{A}^n$，但它把所有有限可分域扩张 $\operatorname{Spec} L \to \operatorname{Spec} k$ 都当成了“覆盖”。这导致基点 $\operatorname{Spec} k$ 不再像一个点——它在 étale 拓扑下的上同调维数可以是**无穷大**（例如 $\operatorname{cd}_{\text{ét}}(\operatorname{Spec}\mathbb{R}) = \infty$，因为 $H^n_{\text{ét}}(\operatorname{Spec}\mathbb{R}, \mathbb{Z}/2) \cong \mathbb{Z}/2$ 对所有 $n \ge 0$ 非零！）。更糟的是，它会破坏代数 $K$-理论与 Chow 群的精确对应：例如由于 $\mathbb{Z}(1) \simeq \mathbb{G}_m[-1]$，在 étale 拓扑下 $H^3_{\text{ét}}(\operatorname{Spec} k, \mathbb{Z}(1)) = H^2_{\text{ét}}(\operatorname{Spec} k, \mathbb{G}_m) = \operatorname{Br}(k)$ 可以非零（对 $k = \mathbb{R}$ 等于 $\mathbb{Z}/2$），彻底毁掉域上动机上同调的消没区 $H^{p,q}_{\mathcal{M}}(\operatorname{Spec} k, \mathbb{Z}) = 0$（$p \gt q$）以及对角线上与 Milnor $K$-理论的认同！

**3.** **恰到好处的黄金中庸——Nisnevich 拓扑**：
称一族 étale 态射 $\{u_i\colon U_i \to X\}$ 是一个 **Nisnevich 覆盖**，如果对 $X$ 的**每一个点** $x \in X$（不限于闭点），都存在某个 $i$ 与点 $u \in U_i$ 满足 $u_i(u) = x$，且诱导的剩余域扩张是**同构**：

$$\kappa(x) \xrightarrow{\;\sim\;} \kappa(u).$$

（直觉上：Nisnevich 覆盖就是“**在每个点上至少有一个不扩域的局部截面的 étale 覆盖**”！）

这一条短短的“剩余域同构”条件，同时锁死了两端的好处：
- 对一个域 $X = \operatorname{Spec} k$，任何 Nisnevich 覆盖都自带一个 $k$-有理点截面，因此 $\operatorname{Spec} k$ 保持为真正的“点”，$\operatorname{cd}_{\mathrm{Nis}}(\operatorname{Spec} k) = 0$（一般地，$\operatorname{cd}_{\mathrm{Nis}}(X) \le \dim X$），从而完美保留代数 $K$-理论与 Milnor $K$-理论的算术信息；
- 对任何光滑簇 $X$，Nisnevich 覆盖依然足够细，可以提供 **Hensel 局部环**（而不仅仅是 Zariski 局部环）上的局部坐标与**初等 Nisnevich 切除方框（elementary Nisnevich square）**：

给定一个光滑簇的笛卡尔方框，其中 $j\colon U \hookrightarrow X$ 是开嵌入，$p\colon V \to X$ 是 étale 态射，且 $p$ 在闭补集 $Z := X \setminus U$（赋予约化结构）上限制为**同构** $p^{-1}(Z)_{\mathrm{red}} \xrightarrow{\sim} Z$，则 $\{U \to X,\, V \to X\}$ 构成 Nisnevich 覆盖，且该方框在 $\mathcal{H}(k)$ 中是**同伦推出方框**！由此立即得到 Mayer–Vietoris 长正合列与 Morel–Voevodsky 的**同伦纯性定理**（若 $Z \hookrightarrow X$ 是光滑闭子簇，则商空间 $X / (X \setminus Z)$ 同伦等价于法丛 $N_{Z/X}$ 的 Thom 空间 $\mathrm{Th}(N_{Z/X})$）。

| 拓扑 | 局部环（茎） | 光滑簇局部是否如 $\mathbb{A}^n$ | $\operatorname{cd}(\operatorname{Spec} k)$ | 代数 $K$-理论 / 动机上同调下降 |
| :--- | :--- | :--- | :--- | :--- |
| Zariski | 普通局部环 | 否（太粗） | $0$ | 满足下降，但缺切除与纯性 |
| **Nisnevich** | **Hensel 局部环** | **是（允许切除与纯性）** | **$0$（一般 $\le \dim X$）** | **完美匹配 $\mathrm{CH}^*$、$K_*$ 与 $H^{p,q}_{\mathcal{M}}$** |
| étale | 严格 Hensel 局部环 | 是 | 可为 $\infty$（如 $\mathbb{R}$） | 破坏非挠算术与 $p \gt q$ 消没区 |

### 3.3 双指标球面（Motivic Spheres）的奇迹

在经典拓扑学中，只有**一种**圆周 $S^1$，更高维球面全部由它做 Smash 积生成：$S^n = (S^1)^{\wedge n}$。因此同伦群和上同调群只有一个次数指标。

但在 $\mathbb{A}^1$-同伦论中，因为同时存在“组合单纯形方向”与“代数几何方向”，宇宙里天然诞生了**两个彼此独立的圆周**：

**1.** **单纯圆（simplicial circle）** $S^{1,0} := S^1_s = \Delta^1 / \partial\Delta^1$：由把一维单形两端粘合得到的纯拓扑圆，携带**拓扑次数 $1$、代数权重 $0$**。

**2.** **Tate 圆 / 几何圆（Tate circle）** $S^{1,1} := (\mathbb{G}_m, 1)$：以 $1$ 为基点的穿孔直线 $\mathbb{A}^1 \setminus \{0\}$，携带**拓扑次数 $1$、代数权重 $1$**。

用这两个基本圆做 Smash 积，就得到一整张**双指标动机球面（motivic spheres）**谱系（对整数 $p \ge q \ge 0$）：

$$S^{p, q} \;:=\; (S^{1,0})^{\wedge (p-q)} \wedge (S^{1,1})^{\wedge q}.$$

现在用一行极美的几何计算，把**射影直线 $\mathbb{P}^1$** 认成双指标球面！用两条标准仿射开直线覆盖 $\mathbb{P}^1$：

$$U_0 := \mathbb{P}^1 \setminus \{\infty\} \cong \mathbb{A}^1, \qquad U_\infty := \mathbb{P}^1 \setminus \{0\} \cong \mathbb{A}^1, \qquad U_0 \cap U_\infty = \mathbb{G}_m.$$

这是一个 Zariski（从而必然是 Nisnevich）切除方框，因此在 $\mathcal{H}_\bullet(k)$ 中，$\mathbb{P}^1$ 是推出图 $U_0 \leftarrow \mathbb{G}_m \rightarrow U_\infty$ 的**同伦推出**。但 $U_0 \cong \mathbb{A}^1 \simeq *$ 与 $U_\infty \cong \mathbb{A}^1 \simeq *$ 在 $\mathbb{A}^1$-同伦论里全都是**可缩点**！而把任意空间 $Y$ 的两端分别向两个可缩锥顶收缩（即取 $* \leftarrow Y \rightarrow *$ 的同伦推出），按定义正是 $Y$ 的**单纯悬垂（simplicial suspension）** $\Sigma_s Y := S^{1,0} \wedge Y$！由此立刻算出：

$$\boxed{\;\mathbb{P}^1 \;\simeq\; \Sigma_s \mathbb{G}_m \;=\; S^{1,0} \wedge S^{1,1} \;=\; S^{2, 1}\;}$$

用完全相同的归纳法，还可以把任意维的穿孔仿射空间 $\mathbb{A}^n \setminus \{0\}$ 算成动机球面！当 $n = 1$ 时，$\mathbb{A}^1 \setminus \{0\} = \mathbb{G}_m = S^{1,1}$。对一般 $n \ge 2$，把 $\mathbb{A}^n \setminus \{0\}$ 写成两个 Zariski 开集的并：

$$\mathbb{A}^n \setminus \{0\} \;=\; \bigl((\mathbb{A}^{n-1} \setminus \{0\}) \times \mathbb{A}^1\bigr) \;\cup\; \bigl(\mathbb{A}^{n-1} \times \mathbb{G}_m\bigr),$$

两者的交集是 $(\mathbb{A}^{n-1} \setminus \{0\}) \times \mathbb{G}_m$。因为 $\mathbb{A}^1 \simeq *$ 且 $\mathbb{A}^{n-1} \simeq *$，两块开集分别 $\mathbb{A}^1$-同伦等价于 $\mathbb{A}^{n-1} \setminus \{0\}$ 与 $\mathbb{G}_m$。在一般同伦论中，两个空间 $A, B$ 沿乘积 $A \times B$ 粘合出的推出正是它们的**同伦联结（join）** $A * B \simeq \Sigma_s (A \wedge B)$！于是

$$\mathbb{A}^n \setminus \{0\} \;\simeq\; \Sigma_s\bigl((\mathbb{A}^{n-1} \setminus \{0\}) \wedge \mathbb{G}_m\bigr) \;\simeq\; S^{2,1} \wedge (\mathbb{A}^{n-1} \setminus \{0\}).$$

一路归纳到底，便得惊艳的公式：

$$\boxed{\;\mathbb{A}^n \setminus \{0\} \;\simeq\; (S^{2,1})^{\wedge (n-1)} \wedge S^{1,1} \;=\; S^{2n-1,\, n}, \qquad \frac{\mathbb{A}^n}{\mathbb{A}^n \setminus \{0\}} \;\simeq\; (\mathbb{P}^1)^{\wedge n} \;=\; S^{2n,\, n}\;}$$

**用两种“现实世界实现”交叉验算双指标 $(p, q)$**：
- **复 Betti 实现（取 $\mathbb{C}$-点）**：$S^{1,0} \mapsto S^1$，$\mathbb{G}_m(\mathbb{C}) = \mathbb{C}^\times \simeq S^1$，所以 $S^{p,q} \mapsto S^p$！检查：$\mathbb{P}^1(\mathbb{C}) = \mathbb{CP}^1 \simeq S^2$，且 $\mathbb{C}^n \setminus \{0\} \simeq S^{2n-1}$，完全吻合！
- **实实现（取 $\mathbb{R}$-点）**：$S^{1,0} \mapsto S^1$，但 $\mathbb{G}_m(\mathbb{R}) = \mathbb{R}^\times = \mathbb{R}_{\gt 0} \sqcup \mathbb{R}_{\lt 0} \simeq S^0$（两个点，0 维球面！），所以 $S^{p,q} \mapsto S^{p-q}$！检查：$\mathbb{P}^1(\mathbb{R}) = \mathbb{RP}^1 \simeq S^{2-1} = S^1$，且 $\mathbb{R}^n \setminus \{0\} \simeq S^{(2n-1)-n} = S^{n-1}$，同样分毫不差！

### 3.4 稳定 $\mathbb{A}^1$-同伦范畴 $\mathrm{SH}(k)$

在经典代数拓扑里，把悬垂函子 $S^1 \wedge (-)$ 强行求逆，便得到由“谱（spectra）”组成的**稳定同伦范畴** $\mathrm{SH}$，一切广义上同调理论（奇异上同调、拓扑 $K$-理论、复配边 $\mathrm{MU}$）都被其中的谱所表出。

在 $\mathbb{A}^1$-同伦论里，因为有两个圆 $S^{1,0}$ 与 $S^{1,1}$，要让一切双指标球面 $S^{p,q}$（$p, q \in \mathbb{Z}$）全部可逆，等价于一次性把它们的乘积

$$\mathbb{P}^1 \;\simeq\; S^{2,1} \;=\; S^{1,0} \wedge S^{1,1}$$

的 Smash 积函子 $\mathbb{P}^1 \wedge (-)$ 形式求逆！由此诞生的就是**稳定 $\mathbb{A}^1$-同伦范畴 $\mathrm{SH}(k)$**。它是代数几何里真正的“万有广义上同调宇宙”，所有顶级不变量都在其中找到了自己的**动机谱（motivic spectrum）**：

**1.** **动机球谱 $\mathbf{1}_k = \mathbb{S}_k \in \mathrm{SH}(k)$**：张量单位元；Morel 证明它的零阶稳定同伦群恰好是二次型的 **Grothendieck–Witt 环** $\pi_{0,0}(\mathbb{S}_k) \cong \mathrm{GW}(k)$——把代数拓扑最核心的球谱同伦群直接连上了二次型算术！

**2.** **动机 Eilenberg–MacLane 谱 $H\mathbb{Z} \in \mathrm{SH}(k)$**：表出动机上同调 $H^{p,q}_{\mathcal{M}}(X, \mathbb{Z}) \cong \operatorname{Hom}_{\mathrm{SH}(k)}(\Sigma^\infty_+ X,\, \Sigma^{p,q} H\mathbb{Z})$。而上一节的 Voevodsky 范畴 $\mathrm{DM}(k)$，在现代观点下本质上就是 $\mathrm{SH}(k)$ 里 **$H\mathbb{Z}$-模的范畴** $\mathrm{Mod}_{H\mathbb{Z}}(\mathrm{SH}(k))$！

**3.** **代数 $K$-理论谱 $\mathrm{KGL} \in \mathrm{SH}(k)$**：表出 Quillen 代数 $K$-理论，满足代数几何版的 Bott 周期性 $\Sigma^{2,1}\mathrm{KGL} \simeq \mathrm{KGL}$。

**4.** **代数配边谱 $\mathrm{MGL} \in \mathrm{SH}(k)$**：复配边谱 $\mathrm{MU}$ 的动机化身，扮演着动机世界里泛形式群律与谱序列计算的源头。

---

## 4. 巅峰战果：Milnor 猜想与范数剩余同构定理（厘清两座“Bloch–Kato 猜想”！）

$\mathrm{DM}(k)$ 与 $\mathrm{SH}(k)$ 绝不是空中楼阁的抽象游戏——它们一经问世，立刻轰塌了两座困扰代数、数论与二次型理论数十年的世纪堡垒。

### 4.1 Milnor $K$-理论 $K_n^M(k)$

1970 年，John Milnor 为了给域 $k$ 上的二次型构造高阶不变量，用极其初等的生成元与关系定义了**Milnor $K$-理论**：对任意域 $k$，定义分次环 $K_*^M(k)$ 为乘法群 $k^\times$（作为 $\mathbb{Z}$-模）的张量代数模去 **Steinberg 关系**生成的双边理想：

$$\boxed{\;K_*^M(k) \;:=\; \frac{T_{\mathbb{Z}}^*(k^\times)}{\bigl\langle\, a \otimes (1 - a) \;\colon\; a \in k \setminus \{0, 1\}\,\bigr\rangle}\;}$$

其第 $n$ 次分次块 $K_n^M(k)$ 里的生成元写成 **Steinberg 符号** $\{a_1, \dots, a_n\}$（$a_i \in k^\times$）。注意符号记法里的“加乘转换”：$K_n^M(k)$ 本身是加法群，但在每个槽位上关于 $k^\times$ 的乘法是线性的，即

$$\{a_1 a_1', a_2, \dots, a_n\} = \{a_1, a_2, \dots, a_n\} + \{a_1', a_2, \dots, a_n\}, \qquad \{a, 1 - a\} = 0 \quad (a \neq 0, 1).$$

**亲手算出低阶 Milnor $K$-群与一条必会恒等式**：
- $K_0^M(k) = \mathbb{Z}$；
- $K_1^M(k) = k^\times$（将乘法 $ab$ 写成加法 $\{a\} + \{b\}$）；
- $K_2^M(k) \cong K_2(k)$（Matsumoto 定理，正是[第 8 章](./08-motivic-cohomology-beilinson-conjectures.md)的 Quillen $K_2$！）；
- **导出恒等式 $\{a, -a\} = 0$ 与反交换律 $\{a, b\} = -\{b, a\}$**：当 $a = 1$ 时显然；当 $a \neq 0, 1$ 时，利用恒等式 $-a = \frac{1-a}{1 - a^{-1}}$ 得

$$\{a, -a\} = \{a, 1 - a\} - \{a, 1 - a^{-1}\} = 0 + \{a^{-1}, 1 - a^{-1}\} = 0.$$

  再将 $a$ 换成 $ab$ 展开 $0 = \{ab, -ab\} = \{a, -a\} + \{b, -b\} + \{a, b\} + \{b, a\}$，立刻推出 $\{b, a\} = -\{a, b\}$！

**与四元数代数和 Hilbert 符号的血脉联系**：设 $\operatorname{char} k \neq 2$。对 $a, b \in k^\times$，构造 $k$ 上的**四元数代数** $(a, b)_k$（由 $i, j$ 生成，满足 $i^2 = a,\, j^2 = b,\, ij = -ji$）。它定义了一个 $2$-挠 Brauer 类 $[(a, b)_k] \in \operatorname{Br}(k)[2] \cong H^2_{\mathrm{Gal}}(k, \mu_2)$，且 $(a, b)_k$ 分裂（同构于矩阵环 $M_2(k)$）当且仅当范数方程 $z^2 = a x^2 + b y^2$ 在 $k$ 上有非零解。当 $k = \mathbb{Q}_v$ 时，这恰好就是[数论第 19 章](../../number-theory/docs/19-quadratic-forms-hasse-minkowski.md)的 **Hilbert 符号** $(a, b)_v = +1$！由于 $(x, y, z) = (1, 1, 1)$ 满足 $a \cdot 1^2 + (1-a) \cdot 1^2 = 1^2$，四元数代数 $(a, 1-a)_k$ 永远分裂，于是映射 $\{a, b\} \mapsto [(a, b)_k]$ 诱导了群同态 $K_2^M(k)/2 \to \operatorname{Br}(k)[2] \cong H^2_{\mathrm{Gal}}(k, \mu_2)$（Merkurjev 在 1981 年证明它是同构）。

### 4.2 伽罗瓦符号映射（范数剩余同态）

把上述 $n = 2, \ell = 2$ 的构造推广到任意次数 $n \ge 1$ 和任意与 $\operatorname{char} k$ 互素的整数 $\ell$（归约到素数 $\ell \neq \operatorname{char} k$）：

**1.** **Kummer 理论给出 $n = 1$**：回顾[数论第 5s 章](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)，绝对伽罗瓦群 $G_k = \operatorname{Gal}(k^{\mathrm{sep}}/k)$ 作用在 Kummer 短正合列

$$1 \longrightarrow \mu_\ell \longrightarrow (k^{\mathrm{sep}})^\times \xrightarrow{\;(\cdot)^\ell\;} (k^{\mathrm{sep}})^\times \longrightarrow 1$$

上。由 Hilbert 90 定理 $H^1_{\mathrm{Gal}}(k, (k^{\mathrm{sep}})^\times) = 0$，连接同态给出同构

$$\partial\colon k^\times / (k^\times)^\ell \xrightarrow{\;\sim\;} H^1_{\mathrm{Gal}}(k, \mu_\ell).$$

**2.** **杯积延拓至所有 $n$**：用 Galois 上同调里的杯积（cup product）把 $n$ 个一阶类乘起来，得到映射

$$T^n(k^\times) \longrightarrow H^n_{\mathrm{Gal}}(k, \mu_\ell^{\otimes n}), \qquad a_1 \otimes \dots \otimes a_n \longmapsto \partial(a_1) \cup \dots \cup \partial(a_n).$$

**3.** **为何 Steinberg 关系 $\partial(a) \cup \partial(1 - a) = 0$ 必然成立？（Tate 巧证）**：
设 $\ell$ 为素数，$a \in k \setminus \{0, 1\}$。若 $a \in (k^\times)^\ell$，则 $\partial(a) = 0$，结论平凡；若 $a \notin (k^\times)^\ell$，则多项式 $X^\ell - a$ 在 $k$ 上不可约，令 $L = k(\alpha)$（$\alpha^\ell = a$）为 $\ell$ 次扩张。观察多项式分解 $X^\ell - a = \prod_{j=0}^{\ell-1}(X - \zeta_\ell^j \alpha)$，代 $X = 1$ 立得范数恒等式

$$1 - a \;=\; \prod_{j=0}^{\ell-1}(1 - \zeta_\ell^j \alpha) \;=\; N_{L/k}(1 - \alpha).$$

在 Galois 上同调里，域扩张范数 $N_{L/k}$ 对应的正是**余限制（转移）映射** $\operatorname{Cor}_{L/k}$，即 $\partial(1-a) = \operatorname{Cor}_{L/k}\bigl(\partial_L(1-\alpha)\bigr)$。由杯积的投影公式：

$$\partial(a) \cup \partial(1 - a) \;=\; \partial(a) \cup \operatorname{Cor}_{L/k}\!\bigl(\partial_L(1 - \alpha)\bigr) \;=\; \operatorname{Cor}_{L/k}\!\bigl(\operatorname{Res}_{L/k}(\partial(a)) \cup \partial_L(1 - \alpha)\bigr) \;=\; 0,$$

因为把 $a = \alpha^\ell$ 限制到 $L$ 后已成了 $\ell$ 次幂，所以 $\operatorname{Res}_{L/k}(\partial(a)) = \partial_L(\alpha^\ell) = 0$！

因此杯积完美下降为**伽罗瓦符号 / 范数剩余同态（norm residue homomorphism）**：

$$h_{n, \ell}\colon K_n^M(k)/\ell \longrightarrow H^n_{\mathrm{Gal}}(k, \mu_\ell^{\otimes n}), \qquad \{a_1, \dots, a_n\} \longmapsto \partial(a_1) \cup \dots \cup \partial(a_n).$$

### 4.3 Voevodsky–Rost 两大定理与 $\mathbb{A}^1$-同伦武器的致胜逻辑

有了极其初等的左侧 $K_n^M(k)/\ell$（纯符号代数）与极其深奥的右侧 $H^n_{\mathrm{Gal}}(k, \mu_\ell^{\otimes n})$（携带着绝对伽罗瓦群 $G_k$ 的全部高阶上同调奥秘），人类提出了两座层层递进的猜想——并由 Voevodsky 与 Rost 彻底攻克：

**1.** **Milnor 猜想（$\ell = 2$；Milnor 1970 提出，Voevodsky 2003 证明，2002 年菲尔兹奖）**：
对任意特征 $\neq 2$ 的域 $k$ 与任意 $n \ge 0$，范数剩余同态是同构（注：$\mu_2 = \{\pm 1\} \cong \mathbb{Z}/2$ 作为 $G_k$-模平凡）：

$$\boxed{\;K_n^M(k)/2 \;\xrightarrow{\;\sim\;}\; H^n_{\mathrm{Gal}}(k, \mathbb{Z}/2)\;}$$

同时，连同 Orlov–Vishik–Voevodsky（2007）补完的二次型一半，把符号 $\{a_1, \dots, a_n\}$ 映到 $n$ 重 **Pfister 二次型** $\langle\!\langle a_1, \dots, a_n \rangle\!\rangle := \bigotimes_{i=1}^n \langle 1, -a_i \rangle \in I^n(k)$（其中 $I(k) \subset W(k)$ 是 Witt 环中偶维二次型理想），给出三重全线贯通：

$$K_n^M(k)/2 \;\xrightarrow{\;\sim\;}\; I^n(k)/I^{n+1}(k) \;\xrightarrow{\;\sim\;}\; H^n_{\mathrm{Gal}}(k, \mathbb{Z}/2).$$

这等于彻底分类了任意域上二次型的全体高阶上同调不变量！

**2.** **范数剩余同构定理 / Bloch–Kato 猜想（一般 $\ell \neq \operatorname{char} k$；Bloch–Kato 1986 提出，Voevodsky–Rost 2011 完成证明）**：
对任意域 $k$、任意在 $k$ 中可逆的整数 $\ell$ 与任意 $n \ge 0$：

$$\boxed{\;h_{n, \ell}\colon K_n^M(k)/\ell \;\xrightarrow{\;\sim\;}\; H^n_{\mathrm{Gal}}(k, \mu_\ell^{\otimes n})\;}$$

（并且由 Suslin–Voevodsky 定理，它等价于 **Beilinson–Lichtenbaum 猜想**：对一切光滑簇 $X$，只要 $p \le q$，就有 $H^{p,q}_{\mathcal{M}}(X, \mathbb{Z}/\ell) \xrightarrow{\sim} H^p_{\text{ét}}(X, \mu_\ell^{\otimes q})$，从而一举打通了代数 $K$-理论的 Quillen–Lichtenbaum 猜想！）

**为什么偏偏是 $\mathbb{A}^1$-同伦论拿下了这场世纪决战？** 传统代数方法（如 Merkurjev–Suslin 证明 $n = 2$ 时用的 Severi–Brauer 簇）到 $n = 3$ 以后就因为缺少高阶拓扑工具而寸步难行。Voevodsky 的制胜路线本质上是一场“把代数拓扑核武器空降进代数几何”的闪电战：

**1.** **等价归约（权 $n$ 的 Hilbert 90）**：首先把对 $n$ 的归纳核心归约为证明某个关键的动机上同调群消没：$H^{n+1, n}_{\mathcal{M}}(k, \mathbb{Z}_{(\ell)}) = 0$（当 $n = 1$ 时，这正是经典的 Hilbert 90 定理 $H^1_{\mathrm{Nis}}(\operatorname{Spec} k, \mathbb{G}_m) = 0$！）。

**2.** **Rost 范数簇（分裂簇）**：对任意非零符号 $\underline{a} = \{a_1, \dots, a_n\} \in K_n^M(k)/\ell$，构造一个光滑射影簇 $X_{\underline{a}}$（当 $\ell = 2$ 时正是 $2^{n-1}-1$ 维的 **Pfister 二次超曲面**；一般奇素数 $\ell$ 时由 Markus Rost 构造并验证次数公式），使得符号 $\underline{a}$ 拉回到函数域 $k(X_{\underline{a}})$ 后恰好分裂为 $0$。

**3.** **只存在于 $\mathbb{A}^1$-同伦世界里的 Čech 单纯概形**：从 $X_{\underline{a}}$ 构造无穷维 Čech 单纯概形 $\mathfrak{X} := \check{C}(X_{\underline{a}})$（其第 $m$ 层是 $m+1$ 重乘积 $X_{\underline{a}}^{m+1}$）以及它的同伦上纤维 $\widetilde{\mathfrak{X}} := \operatorname{cofib}(\mathfrak{X} \to \operatorname{Spec} k)$。这个对象**根本不是一个代数簇**，它只活在 $\mathbb{A}^1$-同伦范畴 $\mathcal{H}(k)$ 与 $\mathrm{DM}(k)$ 里！

**4.** **动机 Steenrod 运算 $Q_i$ 狙杀反例**：受经典拓扑中 Milnor Bockstein 运算 $Q_i$ 的启发，Voevodsky 利用对称幂与 $\mathbb{A}^1$-同伦论，在模 $\ell$ 动机上同调上亲手造出了**动机 Steenrod 代数**，特别是次数为 $(2\ell^i - 1,\, \ell^i - 1)$ 的高阶微分算子 $Q_i$！把它作用在 $\widetilde{\mathfrak{X}}$（以及 Rost 动机 $M_{\underline{a}}$）上，任何可能违背 $H^{n+1, n} = 0$ 的潜在反例类都会被 $Q_i$ 推进早已证明为零的区域，从而被彻底歼灭！

### 4.4 重要排雷：两座同名的“Bloch–Kato 猜想”对照表

自学者在通读 *Post-Millennium Problems* 系列时，极容易在这里踩进一个著名命名陷阱：Spencer Bloch 与 Kazuya Kato 两位大师在 1986 年和 1990 年各写了一篇里程碑论文，结果数学界把**两座内容截然不同、现状截然不同的世纪猜想**都叫做“Bloch–Kato 猜想”！务必用下表把它们彻底分清：

| 对比维度 | **Bloch–Kato Tamagawa 数猜想**（*Post-Millennium Problem 2*） | **Bloch–Kato 范数剩余同构定理**（*Post-Millennium Problem 3* 脉络） |
| :--- | :--- | :--- |
| 提出年份与论文 | Bloch–Kato（1990），*$L$-functions and Tamagawa numbers of motives* | Bloch–Kato（1986），*$p$-adic étale cohomology* |
| 核心方程 | $\operatorname{Tam}(M) = 1$（锁定 $L^*(M, 0)$ 的精确有理因子） | $h_{n,\ell}\colon K_n^M(k)/\ell \xrightarrow{\sim} H^n_{\mathrm{Gal}}(k, \mu_\ell^{\otimes n})$ |
| 涉及数学对象 | 纯动机 $L$-函数、$p$-进 Hodge 理论 $H^1_f$、Selmer 群、$\text{Ш}(M)$ | 任意域 $k$ 的 Milnor $K$-理论、Galois 上同调、Steinberg 符号 |
| 直接推广的前辈 | Dirichlet 解析类数公式、BSD 猜想、Beilinson 猜想 | Hilbert 90（$n=1$）、Merkurjev–Suslin（$n=2$）、Milnor 猜想（$\ell=2$） |
| **当前状态** | **完全开放（未解决）**，仅在极少数特殊动机（如 Tate 动机、部分椭圆曲线/CM 情形）证实 | **已完全证明！**（$\ell = 2$：Voevodsky 2003；一般 $\ell$：Voevodsky–Rost 2011） |
| 本仓库对应章节 | [数论第 11 章](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md) | 本章第 4 节 |

> **注记**：虽然两座猜想对象不同，但它们共享同一座地基——动机上同调。范数剩余同构定理（1986）把模 $\ell$ 动机上同调与平展上同调完全锁死，反过来为研究 Tamagawa 数猜想（1990）里涉及的整系数动机上同调与挠子群结构提供了最强有力的现代工具。

---

## 5. 现代语言升级：稳定 $(\infty,1)$-范畴与 Grothendieck 六函子形式体系

如果故事只停在 2000 年，读者看到的 $\mathrm{DM}(k)$ 与 $\mathrm{SH}(k)$ 还是建立在 **Verdier 三角范畴**与 **Quillen 模型范畴**上的语言。但在过去二十年间（从 Lurie、Ayoub、Cisinski–Déglise 到 Martin Gallauer 与 Peter Scholze），整个动机与上同调世界经历了一次脱胎换骨的语言升级：**稳定 $(\infty,1)$-范畴 + Grothendieck 六函子形式体系**。

### 5.1 为什么必须告别三角范畴与模型范畴，升级到稳定 $(\infty,1)$-范畴？

很多初学者都会问：三角范畴（triangulated categories）不是用得好好的吗，为何当代文献几乎全换成了稳定 $(\infty,1)$-范畴？原因不是追求时髦，而是三角范畴有三个无法修补的结构硬伤：

**1.** **映射锥不具函子性（Cone is non-functorial）**：
在经典拓扑或链复形里，给定映射 $f\colon X \to Y$，映射锥 $\operatorname{Cone}(f)$ 是唯一且函子性地确定的。但一旦你像三角范畴那样**过早取同伦类 $\pi_0$**（把两个同伦的映射强行等同，却**扔掉了见证它们同伦的那条具体路径**），你就会发现 $\operatorname{Cone}(f)$ 只在“非典范同构”意义下唯一！给定一个交换方框，诱导出的映射锥之间的态射甚至不是唯一确定的。

**2.** **同伦（余）极限不存在、无法做全局黏合**：
想要把一个基概形 $S$ 拆成开覆盖 $\{U_i\}$，再把每个 $U_i$ 上的动机范畴 $\mathrm{DM}(U_i)$ 黏合回 $\mathrm{DM}(S)$（即下降 / 层条件），你必须记录两两交集上的同构、三重交集上的同伦相干性、四重交集上的高阶同伦……三角范畴把高于 $1$ 阶的同伦全丢光了，导致连 $\operatorname{Fun}(I, \mathcal{T})$ 都**不再是三角范畴**，全局黏合彻底卡死。

**3.** **Quillen 模型范畴像“选坐标系”**：
Morel 与 Voevodsky 1999 年曾用 Quillen 模型范畴来保住高阶同伦信息。但模型范畴相当于在流形上强行挑了一套具体的局部坐标（纤维化、上纤维化、弱等价），同一种同伦理论往往有七八套互不相同的模型呈现，每做一次函子复合都要做繁琐的（上）纤维替换，处理对称幺半结构与基变换相干性时更是苦不堪言。

**稳定 $(\infty,1)$-范畴（Joyal, Lurie）一举根治所有痛点**：
- 一个 **$(\infty,1)$-范畴** $\mathcal{C}$ 不仅有对象和 $1$-态射，还完整保留了 $1$-态射之间的 $2$-态射（同伦）、$2$-态射之间的 $3$-态射（同伦的同伦）……并且所有 $k \ge 2$ 阶态射都可逆。换言之，两个对象之间的态射不再是集合 $\operatorname{Hom}(X, Y)$，而是一个**同伦空间（$\infty$-群胚）** $\operatorname{Map}_{\mathcal{C}}(X, Y)$！
- 称一个带零对象 $0$ 的 $(\infty,1)$-范畴 $\mathcal{C}$ 是**稳定的（stable）**，如果：
  1. 它拥有所有有限极限与有限余极限；
  2. $\mathcal{C}$ 中的一个交换方框是**推出方框（同伦余笛卡尔）当且仅当它是拉回方框（同伦笛卡尔）**！

这一条极致简洁的公理，立刻变出三大奇迹：
- 映射锥/上纤维 $\operatorname{cofib}(f) := 0 \sqcup_X Y$ 是真正的余极限，从而**典范函子性**！
- 悬垂函子 $\Sigma X := 0 \sqcup_X 0$ 与环路函子 $\Omega X := 0 \times_X 0$ 互为逆等价：$\Sigma\colon \mathcal{C} \xrightarrow{\sim} \mathcal{C}$！
- 取态射空间的连通分支 $\pi_0$ 得到的同伦范畴 $h\mathcal{C}$，**自动成为一座三角范畴**（平移 $[1] = \Sigma$，正合三角就是纤维/上纤维序列），而且任何图表的函子范畴 $\operatorname{Fun}(I, \mathcal{C})$ 依然是稳定 $(\infty,1)$-范畴！

从此以后，$\mathrm{DM}(S)$ 与 $\mathrm{SH}(S)$ 都被直接理解为**对称幺半稳定 $(\infty,1)$-范畴**——既保留了高阶同伦的完整精度，又摆脱了模型范畴的坐标束缚。

### 5.2 Grothendieck 六函子形式体系（Six-Functor Formalisms）

站在稳定 $(\infty,1)$-范畴的肩膀上，我们终于可以回答一个更宏大的问题：**如果不再固定在单一基域 $k$ 上，而是让基空间 $S$ 任意变动（动机“族”、算术概形 $\operatorname{Spec}\mathbb{Z}$、复流形、刚性解析空间），所有上同调理论共享的终极操作系统是什么？**

答案就是 Grothendieck 在 SGA 4 中为 $\ell$-进平展层发明、经 Ayoub（2007）、Cisinski–Déglise（2019）推广到 $\mathrm{SH}(S)$ 与 $\mathrm{DM}(S)$、并由 Martin Gallauer 与 Peter Scholze 用 $(\infty,1)$-范畴彻底公理化的**六函子形式体系（Six-Functor Formalism）**！

它给每个基空间 $X$ 赋予一个对称幺半稳定 $(\infty,1)$-范畴 $\mathcal{D}(X)$（直觉上：“$X$ 上的广义层 / 相对动机”），并对每个合理态射 $f\colon X \to Y$ 配备**六个函子** $(f^*, f_*, f_!, f^!, \otimes, \underline{\mathrm{Hom}})$，恰好组成**三对伴随函子**：

$$f^*\colon \mathcal{D}(Y) \rightleftarrows \mathcal{D}(X) \colon f_*, \qquad f_!\colon \mathcal{D}(X) \rightleftarrows \mathcal{D}(Y) \colon f^!, \qquad (-\otimes A) \dashv \underline{\mathrm{Hom}}(A, -).$$

它们被两条“总控兼容律”死死锁在一起——对任意笛卡尔（拉回）方框

$$\begin{matrix} X' & \xrightarrow{\;g'\;} & X \\ \downarrow\scriptstyle{f'} & & \downarrow\scriptstyle{f} \\ Y' & \xrightarrow{\;g\;} & Y \end{matrix} \qquad (X' = X \times_Y Y'),$$

恒有典范等价：

**1.** **真基变换（Proper Base Change）**：

$$g^* f_! \;\simeq\; f'_! g'^*.$$

（几何含义：$f_!$ 代表“带紧支撑的推前 / 沿纤维积分”；基变换公式说，在基点 $y \in Y$ 处取 $f_!\mathcal{F}$ 的纤维，只需把 $\mathcal{F}$ 限制到纤维 $X_y = f^{-1}(y)$ 再做紧支撑上同调即可！）

**2.** **投影公式（Projection Formula）**：

$$f_!\bigl(A \otimes f^* B\bigr) \;\simeq\; f_!(A) \otimes B.$$

（几何含义：沿纤维积分时，只依赖底空间 $Y$ 的因子 $f^* B$ 可以直接提到积分号外面！）

**$f_!$ 与 $f^!$ 的几何奥义（Poincaré–Verdier 对偶）**：
- 存在典范自然变换 $f_! \to f_*$；当 $f$ 是**真态射（proper，拓扑中即纤维紧致）**时，$f_! \xrightarrow{\sim} f_*$ 是等价！
- 当 $f\colon X \to Y$ 是**相对维数 $d$ 的光滑态射**时，特殊拉回 $f^!$ 与普通拉回 $f^*$ 只差一个由相对切丛 Thom 空间给出的扭转与平移（在 $\mathrm{DM}$ 或 $\ell$-进层中即 $f^!(-) \simeq f^*(-)(d)[2d]$）：

$$f^! \mathbf{1}_Y \;\simeq\; \mathbf{1}_X(d)[2d].$$

现在看伴随对 $(f_! \dashv f^!)$ 在结构态射 $p\colon X \to \operatorname{Spec} k$（$X$ 光滑 $d$ 维）上瞬间变出的魔术：

$$\operatorname{Hom}_{\mathcal{D}(k)}\bigl(p_! \mathbf{1}_X,\, \mathbf{1}_k[i]\bigr) \;\simeq\; \operatorname{Hom}_{\mathcal{D}(X)}\bigl(\mathbf{1}_X,\, p^! \mathbf{1}_k[i]\bigr) \;\simeq\; \operatorname{Hom}_{\mathcal{D}(X)}\bigl(\mathbf{1}_X,\, \mathbf{1}_X(d)[2d+i]\bigr)!$$

左侧正是紧支撑上同调的对偶，右侧是普通上同调——**经典的 Poincaré 对偶（与一般奇异空间上的 Verdier 对偶）竟然只是伴随对 $f_! \dashv f^!$ 的一句话推论！**

### 5.3 亲手算通的玩具模型：离散集合上的向量空间层

为了彻底给“六函子”祛魅，我们不谈任何深奥概形，只在最朴素的**（可为无穷的）离散集合**上把全部六个函子亲手写出来并逐条验算！

固定一个域 $K$。对每个离散集合 $X$，定义 $\mathcal{D}(X) := \operatorname{Fun}(X, \mathrm{Vec}_K)$：它的对象就是一族以 $X$ 为指标的 $K$-向量空间 $\mathcal{F} = (V_x)_{x \in X}$（可想象成 $X$ 上每个点顶着一根向量空间纤维），态射就是逐点线性映射族 $(\phi_x\colon V_x \to V'_x)_{x \in X}$。

对任意映射 $f\colon X \to Y$、$\mathcal{F} = (V_x)_{x \in X} \in \mathcal{D}(X)$ 与 $\mathcal{G} = (W_y)_{y \in Y} \in \mathcal{D}(Y)$，六个函子长这样：

**1.** **张量积与内 $\operatorname{Hom}$**（逐点运算）：

$$(\mathcal{F} \otimes \mathcal{F}')_x := V_x \otimes_K V'_x, \qquad \underline{\mathrm{Hom}}(\mathcal{F}, \mathcal{F}')_x := \operatorname{Hom}_K(V_x, V'_x).$$

**2.** **拉回 $f^*$ 与特殊拉回 $f^!$**（离散点集是 $0$ 维光滑空间，故两者相等！）：

$$(f^*\mathcal{G})_x := W_{f(x)}, \qquad (f^!\mathcal{G})_x := W_{f(x)}.$$

**3.** **普通推前 $f_*$（直积）与紧支撑推前 $f_!$（直和）**：

$$(f_*\mathcal{F})_y := \prod_{x \in f^{-1}(y)} V_x, \qquad (f_!\mathcal{F})_y := \bigoplus_{x \in f^{-1}(y)} V_x.$$

立刻停下来欣赏这个离散模型的惊人洞察力：
- **$f_! \to f_*$ 何时是同构？** 直和 $\bigoplus$（有限支撑元素）与直积 $\prod$（任意元素）的典范嵌入在每个纤维 $f^{-1}(y)$ 上都是同构 $\iff$ **每个纤维 $f^{-1}(y)$ 都是有限集**——在离散拓扑下，有限集恰好就是**紧集**，所以这正是“$f$ 为真态射 $\implies f_! \cong f_*$”的精确写照！
- **为何 $f^*$ 左伴随于 $f_*$、而 $f_!$ 左伴随于 $f^!$？**
  由直积与直和的泛性质，一步验算：

$$\operatorname{Hom}_{\mathcal{D}(X)}(f^*\mathcal{G}, \mathcal{F}) = \prod_{x \in X} \operatorname{Hom}_K(W_{f(x)}, V_x) = \prod_{y \in Y} \operatorname{Hom}_K\!\left(W_y,\, \prod_{x \in f^{-1}(y)} V_x\right) = \operatorname{Hom}_{\mathcal{D}(Y)}(\mathcal{G}, f_*\mathcal{F}),$$

$$\operatorname{Hom}_{\mathcal{D}(Y)}(f_!\mathcal{F}, \mathcal{G}) = \prod_{y \in Y} \operatorname{Hom}_K\!\left(\bigoplus_{x \in f^{-1}(y)} V_x,\, W_y\right) = \prod_{x \in X} \operatorname{Hom}_K(V_x, W_{f(x)}) = \operatorname{Hom}_{\mathcal{D}(X)}(\mathcal{F}, f^!\mathcal{G})!$$

- **为何投影公式属于 $f_!$ 而非 $f_*$？** 验算每个 $y \in Y$ 上的纤维：张量积与**直和**永远交换，故

$$\bigl(f_!(\mathcal{F} \otimes f^*\mathcal{G})\bigr)_y = \bigoplus_{x \in f^{-1}(y)} (V_x \otimes_K W_y) \;\cong\; \left(\bigoplus_{x \in f^{-1}(y)} V_x\right) \otimes_K W_y = \bigl(f_!\mathcal{F} \otimes \mathcal{G}\bigr)_y,$$

  但当纤维 $f^{-1}(y)$ 和 $W_y$ 同时无穷维时，张量积**不与直积 $\prod$ 交换**！这用最朴素的线性代数一语道破了为何六函子形式体系必须同时保留 $f_!$ 与 $f_*$。
- **真基变换一眼即明**：在拉回集合 $X' = X \times_Y Y'$ 中，点 $y' \in Y'$ 上方的纤维 $f'^{-1}(y')$ 典范双射于 $f^{-1}(g(y'))$，所以两边在 $y'$ 处的纤维同为 $\bigoplus_{x \in f^{-1}(g(y'))} V_x$！

### 5.4 Gallauer、Scholze 与 21 世纪的统一版图

如何把上述三对伴随、基变换、投影公式以及无穷多阶的同伦相干性全部干净地打包成**一条**公理？遵循 Gaitsgory–Rozenblyum、Liu–Zheng，以及 Martin Gallauer（*An introduction to six-functor formalisms*）和 Peter Scholze（*Six-Functor Formalisms*）的现代阐释，构造**对应 $(\infty,1)$-范畴** $\mathrm{Corr}(\mathcal{C})$：它的对象是几何空间 $X \in \mathcal{C}$，态射是跨度（span）$X \xleftarrow{g} Z \xrightarrow{f} Y$，跨度的复合由拉回方框定义。那么，一整套六函子形式体系不过就是一个**松散对称幺半 $(\infty,1)$-函子**：

$$\mathcal{D}\colon \mathrm{Corr}(\mathcal{C}) \longrightarrow \mathrm{Cat}_\infty!$$

- 沿反向腿 $X \xleftarrow{g} Z$ 送出的是 $g^*$；
- 沿正向腿 $Z \xrightarrow{f} Y$ 送出的是 $f_!$；
- 跨度按拉回方框复合的函子性，**自动把真基变换 $g^* f_! \simeq f'_! g'^*$ 及其一切高阶相干性一次性编码完毕**；
- 函子的对称幺半性**自动编码了投影公式**；
- 其余三个函子 $f_*$、$f^!$ 与 $\underline{\mathrm{Hom}}$ 只需作为 $f^*$、$f_!$ 与 $\otimes$ 的右伴随自动长出来！

如今，这套单一的 $(\infty,1)$-范畴架构已经把现代几何与数论中几乎所有主流上同调宇宙全部收编旗下：
- 局部紧 Hausdorff 空间上的 Betti 层 $\mathcal{D}(X, \mathbb{Z})$；
- 代数概形上的 $\ell$-进平展层 $\mathcal{D}_{\text{ét}}(S, \mathbb{Q}_\ell)$；
- 代数 $\mathcal{D}$-模与晶体上同调；
- **Voevodsky 相对动机 $\mathrm{DM}(S)$ 与 Morel–Voevodsky 动机谱 $\mathrm{SH}(S)$**；
- Clausen–Scholze 的**凝聚/固态模（condensed / solid modules）**与 $p$-进几何上同调！

---

## 6. 小结

回望本书第五部分（[第 12 章](./12-hodge-tate-standard-conjectures.md) → [第 13 章](./13-tannakian-categories-motivic-galois-group.md) → 本章）走完的 *Post-Millennium Problem 3* 全景长征：

1. **梦想与高墙**：Grothendieck 希望借标准猜想造出纯动机与阿贝尔混合动机 Tannaka 范畴 $\mathcal{MM}(k)$ 及动机伽罗瓦群 $\mathcal{G}_{\mathrm{mot}}(k)$；但 Hodge 猜想、Tate 猜想与标准猜想至今未破，Beilinson（2010）更证明构造 $\mathcal{MM}(k)$ 的动机 $t$-结构本身就蕴含全部标准猜想。
2. **绕道与登顶**：Voevodsky 与 Morel 果断跳过 $\mathcal{MM}(k)$，用有限对应 + Nisnevich 拓扑 + $\mathbb{A}^1$-同伦不变性直接建起了 $\mathrm{DM}(k)$ 与 $\mathrm{SH}(k)$。双指标球面（$\mathbb{P}^1 \simeq S^{2,1}$）与动机 Steenrod 运算 $Q_i$ 成为决定性武器，彻底攻克了 Milnor 猜想（$\ell=2$）与 Bloch–Kato 范数剩余同构定理（一般 $\ell$）。
3. **当代大一统**：在稳定 $(\infty,1)$-范畴与 Grothendieck 六函子形式体系（$\mathrm{Corr}(\mathcal{C}) \to \mathrm{Cat}_\infty$）的语言下，相对动机 $\mathrm{DM}(S)$、$\mathrm{SH}(S)$ 与 Betti、$\ell$-进、凝聚数学合流为同一套普适上同调机器——即便标准猜想与 Hodge 猜想仍是悬于地平线上的终极圣杯，动机理论早已成为当代数学最有生命力的现实引擎。

| 对应维度 | 经典代数拓扑 | Morel–Voevodsky $\mathbb{A}^1$-同伦论 | Voevodsky 混合动机 |
| :--- | :--- | :--- | :--- |
| 区间（可缩对象） | 实区间 $[0, 1]$ | 仿射直线 $\mathbb{A}^1$ | 仿射直线 $\mathbb{A}^1$ |
| 局部黏合拓扑 | 开覆盖（欧氏拓扑） | Nisnevich 拓扑 | Nisnevich 拓扑 + 有限对应 |
| 基本球面 | 单指标 $S^n = (S^1)^{\wedge n}$ | 双指标 $S^{p,q} = (S^{1,0})^{\wedge(p-q)} \wedge \mathbb{G}_m^{\wedge q}$ | Tate 扭转与平移 $\mathbb{Z}(q)[p]$ |
| 稳定范畴 | 经典谱范畴 $\mathrm{SH}$ | 动机谱范畴 $\mathrm{SH}(k)$ | 动机范畴 $\mathrm{DM}(k) \simeq \mathrm{Mod}_{H\mathbb{Z}}$ |
| 零阶单位自同态 | $\pi_0(\mathbb{S}) \cong \mathbb{Z}$ | $\pi_{0,0}(\mathbb{S}_k) \cong \mathrm{GW}(k)$ | $\operatorname{End}(\mathbb{Z}(0)) = \mathbb{Z}$ |

---

## 7. 自检问题

1. **射影直线为什么是双指标球面 $S^{2,1}$？**  
   利用标准 Zariski 开覆盖 $\mathbb{P}^1 = U_0 \cup U_\infty$（其中 $U_0 \cong U_\infty \cong \mathbb{A}^1$，交集 $U_0 \cap U_\infty = \mathbb{G}_m$），在 $\mathbb{A}^1$-同伦论中显式推导 $\mathbb{P}^1 \simeq S^{1,0} \wedge \mathbb{G}_m = S^{2,1}$，并分别检验它在复 Betti 实现（取 $\mathbb{C}$-点）与实实现（取 $\mathbb{R}$-点）下的拓扑球面。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：Zariski 切除给出同伦推出。**  
记 $U_0 = \mathbb{P}^1 \setminus \{\infty\} \cong \mathbb{A}^1$，$U_\infty = \mathbb{P}^1 \setminus \{0\} \cong \mathbb{A}^1$，则 $U_0 \cap U_\infty = \mathbb{A}^1 \setminus \{0\} = \mathbb{G}_m$。由于 $\{U_0, U_\infty\}$ 是 $\mathbb{P}^1$ 的 Zariski 开覆盖（从而自动是初等 Nisnevich 覆盖），在 $\mathbb{A}^1$-同伦范畴 $\mathcal{H}_\bullet(k)$ 中方框

$$\begin{matrix} \mathbb{G}_m & \hookrightarrow & U_0 \\ \downarrow & & \downarrow \\ U_\infty & \hookrightarrow & \mathbb{P}^1 \end{matrix}$$

是一个**同伦推出方框**（取 $1 \in \mathbb{G}_m(k)$ 为共同基点）。

**第二步：利用 $\mathbb{A}^1$-可缩性化作单纯悬垂。**  
在 $\mathbb{A}^1$-同伦论中，投影 $\mathbb{A}^1 \to \operatorname{Spec} k = *$ 是弱等价（具体地，$H(x,t) = 1 + t(x - 1)$ 把 $\mathrm{id}_{\mathbb{A}^1}$ 保持基点 $1$ 地 $\mathbb{A}^1$-同伦到常值映射 $1$）。将推出图的两个角 $U_0, U_\infty$ 替换为可缩点 $*$，得到

$$\mathbb{P}^1 \;\simeq\; * \sqcup_{\mathbb{G}_m}^{h} *.$$

在任何（带基点）同伦论中，把空间 $Y$ 的两端分别向两个锥顶缩成一个点所做的同伦推出 $* \sqcup_Y^h *$，按定义恰好就是 $Y$ 的**单纯悬垂** $\Sigma_s Y := S^{1,0} \wedge Y$（因为 $S^{1,0} = \Delta^1 / \partial\Delta^1$ 是由两端缩点粘出的圆）。又按定义 $S^{1,1} := (\mathbb{G}_m, 1)$，因此

$$\mathbb{P}^1 \;\simeq\; S^{1,0} \wedge \mathbb{G}_m \;=\; S^{1,0} \wedge S^{1,1} \;=\; S^{2,1}.$$

**第三步：检验复实现与实实现。**  
- **复 Betti 实现（取 $\mathbb{C}$-点）**：单纯圆 $S^{1,0} \mapsto S^1$；穿孔复直线 $\mathbb{G}_m(\mathbb{C}) = \mathbb{C}^\times$ 可沿径向形变收缩到单位圆 $S^1$。因此 $S^{2,1} = S^{1,0} \wedge S^{1,1}$ 映为 $S^1 \wedge S^1 \simeq S^2$，与 Riemann 球面 $\mathbb{P}^1(\mathbb{C}) = \mathbb{CP}^1 \cong S^2$ 完全一致！
- **实实现（取 $\mathbb{R}$-点）**：单纯圆 $S^{1,0} \mapsto S^1$；而 $\mathbb{G}_m(\mathbb{R}) = \mathbb{R}^\times = (-\infty, 0) \sqcup (0, +\infty)$ 可收缩成两点集 $\{-1, +1\} = S^0$（以 $+1$ 为基点）。$S^0$ 是 Smash 积的单位元，故 $S^{2,1}(\mathbb{R}) \simeq S^1 \wedge S^0 = S^1$，与实射影直线 $\mathbb{P}^1(\mathbb{R}) = \mathbb{RP}^1 \cong S^1$ 完全一致！

</details>

2. **亲手验证四元数代数的 Steinberg 关系。**  
   设 $\operatorname{char} k \neq 2$ 且 $a \in k \setminus \{0, 1\}$。找出范数圆锥曲线 $x^2 - a y^2 - (1 - a) z^2 = 0$ 的一个显式非零有理点，并在四元数代数 $(a, 1 - a)_k$ 中直接构造一对非零的零因子，由此说明 $(a, 1 - a)_k \cong M_2(k)$（分裂），并解释为何这给出了 Galois 上同调中的 Steinberg 关系 $\partial(a) \cup \partial(1 - a) = 0 \in H^2_{\mathrm{Gal}}(k, \mu_2)$。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：范数方程的显式非零解。**  
考察三元二次型 $x^2 - a y^2 - (1 - a) z^2 = 0$。直接代入 $(x, y, z) = (1, 1, 1) \neq (0, 0, 0)$，立刻验证

$$1^2 - a \cdot 1^2 - (1 - a) \cdot 1^2 \;=\; 1 - a - 1 + a \;=\; 0.$$

（等价地，在四元数代数 $(a, 1-a)_k$ 的约化范数 $N(t + u i + v j + w ij) = t^2 - a u^2 - (1-a) v^2 + a(1-a) w^2$ 中，元素 $\alpha = 1 + i + j$ 满足 $N(\alpha) = 0$！）

**第二步：在 $(a, 1-a)_k$ 中显式构造零因子。**  
在四元数代数 $(a, 1 - a)_k$ 中，标准基 $\{1, i, j, ij\}$ 满足 $i^2 = a$、$j^2 = 1 - a$ 与 $ij = -ji$。直接计算 $(i + j)^2$：

$$(i + j)^2 \;=\; i^2 + ij + ji + j^2 \;=\; a + 0 + (1 - a) \;=\; 1.$$

于是立即得到因式分解

$$(1 + i + j)(1 - i - j) \;=\; 1 - (i + j)^2 \;=\; 1 - 1 \;=\; 0.$$

因为 $\{1, i, j, ij\}$ 在 $k$ 上线性无关，元素 $1 + i + j$ 与 $1 - i - j$ 均非零，故 $(a, 1 - a)_k$ 含有非零的零因子，**不可能是除环**！由 Wedderburn 定理，任何 $k$ 上的 $4$ 维中心单代数要么是除环，要么同构于 $2 \times 2$ 矩阵代数 $M_2(k)$，所以 $(a, 1 - a)_k \cong M_2(k)$ 必然分裂！

**第三步：导出 Steinberg 关系。**  
在 $\operatorname{char} k \neq 2$ 时，Kummer 映射给出 $k^\times/(k^\times)^2 \xrightarrow{\sim} H^1_{\mathrm{Gal}}(k, \mu_2)$，而杯积 $\partial(a) \cup \partial(b) \in H^2_{\mathrm{Gal}}(k, \mu_2^{\otimes 2}) \cong H^2_{\mathrm{Gal}}(k, \mu_2) \cong \operatorname{Br}(k)[2]$ 对应的恰恰就是四元数代数 $(a, b)_k$ 在 Brauer 群中的类 $[(a, b)_k]$（类为 $0$ 当且仅当该四元数代数分裂为 $M_2(k)$）。既然上面已证明 $(a, 1 - a)_k \cong M_2(k)$，立刻得出

$$\partial(a) \cup \partial(1 - a) \;=\; [(a, 1 - a)_k] \;=\; 0 \in H^2_{\mathrm{Gal}}(k, \mu_2),$$

从而杯积映射确实在 $K_2^M(k)/2$ 上良定义。

</details>

3. **实数域上的 Milnor 猜想完整手算。**  
   对任意整数 $n \ge 1$，证明 $K_n^M(\mathbb{R})/2 \cong \mathbb{Z}/2$（并指出其唯一非零生成元），同时计算 $H^n_{\mathrm{Gal}}(\mathbb{R}, \mathbb{Z}/2) = H^n(\mathbb{Z}/2, \mathbb{Z}/2)$，亲手验算 Milnor 猜想在 $k = \mathbb{R}$ 上对一切 $n \ge 1$ 成立。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：证明 $K_n^M(\mathbb{R})/2$ 至多是 $2$ 阶群（由 $\{-1, \dots, -1\}$ 生成）。**  
对任意实数 $x \in \mathbb{R}^\times$：
- 若 $x \gt 0$，则 $x = (\sqrt{x})^2 \in (\mathbb{R}^\times)^2$，故在 $K_1^M(\mathbb{R})/2$ 中 $\{x\} = 2\{\sqrt{x}\} \equiv 0 \pmod 2$；
- 若 $x \lt 0$，则 $x = -(\sqrt{-x})^2$，故在 $K_1^M(\mathbb{R})/2$ 中 $\{x\} = \{-1\} + 2\{\sqrt{-x}\} \equiv \{-1\} \pmod 2$。

因为 $K_n^M(\mathbb{R})/2$ 由所有符号 $\{x_1, \dots, x_n\}$ 生成且对每个槽位多重线性，只要其中任意一个 $x_i \gt 0$ 该符号就模 $2$ 为 $0$；若全部 $x_i \lt 0$，则该符号模 $2$ 等于 $\{-1, -1, \dots, -1\}$。因此 $K_n^M(\mathbb{R})/2$ 是由单个元素 $\{-1, \dots, -1\}$ 生成的 $\mathbb{Z}/2$-向量空间，维数 $\le 1$（即至多 $2$ 阶）。

**第二步：计算 $H^n_{\mathrm{Gal}}(\mathbb{R}, \mathbb{Z}/2)$ 及其杯积环结构。**  
实数域的绝对伽罗瓦群是 $2$ 阶循环群 $G_{\mathbb{R}} = \operatorname{Gal}(\mathbb{C}/\mathbb{R}) = \langle c \rangle \cong \mathbb{Z}/2$（$c$ 为复共轭），在 $\mathbb{Z}/2$ 上平凡作用。取 $\mathbb{Z}[\mathbb{Z}/2]$-模 $\mathbb{Z}$ 的标准周期自由分解：

$$\cdots \xrightarrow{\;1-c\;} \mathbb{Z}[G_{\mathbb{R}}] \xrightarrow{\;1+c\;} \mathbb{Z}[G_{\mathbb{R}}] \xrightarrow{\;1-c\;} \mathbb{Z}[G_{\mathbb{R}}] \longrightarrow \mathbb{Z} \longrightarrow 0.$$

施加 $\operatorname{Hom}_{\mathbb{Z}[G_{\mathbb{R}}]}(-, \mathbb{Z}/2)$ 后，由于 $1 - c$ 与 $1 + c$ 在平凡 $\mathbb{Z}/2$-模上全变为乘以 $1 \pm 1 \equiv 0 \pmod 2$，所有边缘算子全为零！因此对每个 $n \ge 0$：

$$H^n_{\mathrm{Gal}}(\mathbb{R}, \mathbb{Z}/2) \;=\; H^n(\mathbb{Z}/2, \mathbb{Z}/2) \;\cong\; \mathbb{Z}/2.$$

更进一步，其杯积环同构于多项式环 $H^*(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{F}_2[t]$（即实射影空间 $\mathbb{RP}^\infty = B(\mathbb{Z}/2)$ 的模 $2$ 上同调环！），其中一次生成元 $t \in H^1(\mathbb{Z}/2, \mathbb{Z}/2)$ 是非平凡 $1$-上闭链 $c \mapsto 1 \in \mathbb{Z}/2$，而它恰恰是 Kummer 像 $\partial(-1)$（因为 $c(\sqrt{-1})/\sqrt{-1} = -\sqrt{-1}/\sqrt{-1} = -1$！）。

**第三步：锁定同构并完成验算。**  
考察范数剩余同态 $h_{n,2}\colon K_n^M(\mathbb{R})/2 \to H^n_{\mathrm{Gal}}(\mathbb{R}, \mathbb{Z}/2)$ 在生成元上的像：

$$h_{n, 2}\bigl(\{-1, -1, \dots, -1\}\bigr) \;=\; \partial(-1) \cup \dots \cup \partial(-1) \;=\; t^n \neq 0 \in \mathbb{F}_2[t].$$

由于像非零，源元素 $\{-1, \dots, -1\}$ 在 $K_n^M(\mathbb{R})/2$ 中必然非零！（也可直接用 $n$ 重 Pfister 二次型 $\langle\!\langle -1, \dots, -1 \rangle\!\rangle = \langle 1, 1 \rangle^{\otimes n}$ 在 $\mathbb{R}$ 上的符号差为 $2^n \notin 2^{n+1}\mathbb{Z} = I^{n+1}(\mathbb{R})$ 独立验证其非零性！）于是两边都是 $2$ 阶群且 $h_{n,2}$ 把生成元映为生成元，因此对一切 $n \ge 1$ 均有同构

$$K_n^M(\mathbb{R})/2 \;\cong\; \mathbb{Z}/2 \;\xrightarrow[\;\sim\;]{\;h_{n,2}\;}\; H^n_{\mathrm{Gal}}(\mathbb{R}, \mathbb{Z}/2).$$

</details>

4. **离散集合上的六函子形式体系完整验算。**  
   设 $f\colon X \to Y$ 是任意（可能无穷的）离散集合之间的映射，对每个离散集合 $S$ 记 $\mathcal{D}(S) = \operatorname{Fun}(S, \mathrm{Vec}_K)$ 为 $S$ 上的 $K$-向量空间族范畴。写出全部六个函子 $f^*, f_*, f_!, f^!, \otimes, \underline{\mathrm{Hom}}$ 的显式定义（区分有限支撑直和 $f_!$ 与任意直积 $f_*$），严格验证两对伴随关系 $(f^* \dashv f_*)$ 与 $(f_! \dashv f^!)$ 以及投影公式 $f_!(\mathcal{F} \otimes f^*\mathcal{G}) \cong f_!(\mathcal{F}) \otimes \mathcal{G}$，并举一个具体例子说明为何把 $f_!$ 换成 $f_*$ 时投影公式会失败。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：六个函子的显式定义。**  
记 $\mathcal{F} = (V_x)_{x \in X}, \mathcal{F}' = (V'_x)_{x \in X} \in \mathcal{D}(X)$ 与 $\mathcal{G} = (W_y)_{y \in Y} \in \mathcal{D}(Y)$：
- $(\mathcal{F} \otimes \mathcal{F}')_x := V_x \otimes_K V'_x$，$\underline{\mathrm{Hom}}(\mathcal{F}, \mathcal{F}')_x := \operatorname{Hom}_K(V_x, V'_x)$；
- $(f^*\mathcal{G})_x := W_{f(x)}$，$(f^!\mathcal{G})_x := W_{f(x)}$；
- $(f_*\mathcal{F})_y := \prod_{x \in f^{-1}(y)} V_x$（纤维上的直积）；
- $(f_!\mathcal{F})_y := \bigoplus_{x \in f^{-1}(y)} V_x$（纤维上的直和，即有限支撑截面）。

**第二步：验证两对伴随 $(f^* \dashv f_*)$ 与 $(f_! \dashv f^!)$。**  
将 $X$ 按纤维不相交分解为 $X = \bigsqcup_{y \in Y} f^{-1}(y)$：

$$
\begin{aligned}
\operatorname{Hom}_{\mathcal{D}(X)}(f^*\mathcal{G}, \mathcal{F}) &= \prod_{x \in X} \operatorname{Hom}_K(W_{f(x)}, V_x) = \prod_{y \in Y} \prod_{x \in f^{-1}(y)} \operatorname{Hom}_K(W_y, V_x) \\
&\cong \prod_{y \in Y} \operatorname{Hom}_K\!\left(W_y,\, \prod_{x \in f^{-1}(y)} V_x\right) = \operatorname{Hom}_{\mathcal{D}(Y)}(\mathcal{G}, f_*\mathcal{F}),
\end{aligned}
$$

这正是 $f^* \dashv f_*$（用到了直积的泛性质）。同样地，利用直和的泛性质：

$$
\begin{aligned}
\operatorname{Hom}_{\mathcal{D}(Y)}(f_!\mathcal{F}, \mathcal{G}) &= \prod_{y \in Y} \operatorname{Hom}_K\!\left(\bigoplus_{x \in f^{-1}(y)} V_x,\, W_y\right) \\
&\cong \prod_{y \in Y} \prod_{x \in f^{-1}(y)} \operatorname{Hom}_K(V_x, W_y) = \prod_{x \in X} \operatorname{Hom}_K(V_x, W_{f(x)}) = \operatorname{Hom}_{\mathcal{D}(X)}(\mathcal{F}, f^!\mathcal{G}),
\end{aligned}
$$

这正是 $f_! \dashv f^!$。两处同构关于 $\mathcal{F}, \mathcal{G}$ 显然自然。

**第三步：验证投影公式与 $f_*$ 的反例。**  
因为张量积作为左伴随函子保持任意余极限（特别是任意直和），对每个 $y \in Y$ 均有自然同构

$$\bigl(f_!(\mathcal{F} \otimes f^*\mathcal{G})\bigr)_y = \bigoplus_{x \in f^{-1}(y)} (V_x \otimes_K W_y) \;\cong\; \left(\bigoplus_{x \in f^{-1}(y)} V_x\right) \otimes_K W_y = \bigl(f_!\mathcal{F} \otimes \mathcal{G}\bigr)_y,$$

因此 $f_!(\mathcal{F} \otimes f^*\mathcal{G}) \cong f_!(\mathcal{F}) \otimes \mathcal{G}$ 恒成立。

**反例（$f_*$ 不满足投影公式）**：取 $X = \mathbb{N}$，$Y = \{\mathrm{pt}\}$，$f\colon \mathbb{N} \to \{\mathrm{pt}\}$ 为常值映射；令 $V_n = K$（每个 $n \in \mathbb{N}$），并令 $W = \bigoplus_{k \in \mathbb{N}} K \cdot e_k$（可数无穷维向量空间）。则：
- $f_*(\mathcal{F} \otimes f^*\mathcal{G}) = \prod_{n \in \mathbb{N}} (K \otimes_K W) \cong \prod_{n \in \mathbb{N}} W$，其中包含元素 $(e_1, e_2, e_3, \dots)$（坐标张成的子空间是无穷维的）；
- $(f_*\mathcal{F}) \otimes \mathcal{G} = \bigl(\prod_{n \in \mathbb{N}} K\bigr) \otimes_K \bigl(\bigoplus_{k \in \mathbb{N}} K e_k\bigr) \cong \bigoplus_{k \in \mathbb{N}} \bigl(\prod_{n \in \mathbb{N}} K\bigr) e_k$，其中任意元素都是**有限多个**基向量 $e_k$ 的线性组合，永远无法命中 $(e_1, e_2, e_3, \dots)$！

因此自然映射 $(f_*\mathcal{F}) \otimes \mathcal{G} \to f_*(\mathcal{F} \otimes f^*\mathcal{G})$ 不是满射，投影公式对 $f_*$ 失败。

</details>

5. **Beilinson（2010）障碍与两座“Bloch–Kato 猜想”辨析。**  
   （a）具体说明为何 Beilinson 的 2010 年观察表明：在特征 $0$ 下，只要在 $\mathrm{DM}_{\mathrm{gm}}(k, \mathbb{Q})$ 上构造出带保守 $t$-正合实现函子的动机 $t$-结构（从而得到阿贝尔混合动机范畴 $\mathcal{MM}(k)$），就会立即推出 Grothendieck 的标准猜想；  
   （b）准确区分 *Post-Millennium Problem 2* 与 *Post-Millennium Problem 3* 语境下同名的两座“Bloch–Kato 猜想”（从核心数学陈述、所连对象到目前证明状态）。

<details markdown="1"><summary>点击显示答案</summary>

**（a）Beilinson（2010）障碍的逻辑链：**  
设 $\operatorname{char} k = 0$，假设 $\mathrm{DM}_{\mathrm{gm}}(k, \mathbb{Q})$ 上存在动机 $t$-结构，核心为阿贝尔范畴 $\mathcal{MM}(k)$，且 Betti 实现函子 $R\colon \mathrm{DM}_{\mathrm{gm}}(k, \mathbb{Q}) \to D^b(\mathrm{Vec}_{\mathbb{Q}})$ 是 $t$-正合且保守的。任取 $d$ 维光滑射影簇 $X/k$ 与超平面截面 Lefschetz 算子 $L\colon M(X) \to M(X)(1)[2]$：
- **第一步（硬 Lefschetz 提升进 $\mathcal{MM}(k)$）**：在 $R$ 作用下，$R(L^{d-i})\colon H^i_B(X(\mathbb{C}), \mathbb{Q}) \to H^{2d-i}_B(X(\mathbb{C}), \mathbb{Q})(d-i)$ 是经典硬 Lefschetz 同构。由于 $R$ 是 $t$-正合且保守的，它立刻反推出核心 $\mathcal{MM}(k)$ 中的态射 $L^{d-i}\colon \mathcal{H}^i(M(X)) \to \mathcal{H}^{2d-i}(M(X))(d-i)$ 本身就是同构！
- **第二步（Deligne 分裂 $\implies$ Künneth $C(X)$ 与 Lefschetz $B(X)$）**：根据 Deligne 分裂定理（1968），任何三角范畴中具备 $t$-结构与硬 Lefschetz 同构的对象都会典范分裂为 $M(X) \cong \bigoplus_{i=0}^{2d} \mathcal{H}^i(M(X))[-i]$。于是第 $i$ 个 Künneth 投影算子 $\pi_i$ 以及 $L^{d-i}$ 的逆态射 $\Lambda$ 都是 $\mathrm{DM}_{\mathrm{gm}}(k, \mathbb{Q})$ 里的态射，即落在 $\mathrm{CH}^*(X \times X)_{\mathbb{Q}}$ 里的代数闭链——这正是 **Künneth 标准猜想 $C(X)$** 与 **Lefschetz 标准猜想 $B(X)$**！
- **第三步（推出 $D(X)$）**：在特征 $0$ 下，Lefschetz 标准猜想 $B(X)$ 结合复光滑射影簇上的经典 Hodge 指标定理，立即推出同调等价等于数值等价（标准猜想 $D(X)$）。

因此，试图绕过标准猜想“直接造出 $\mathcal{MM}(k)$”是不可能的；Voevodsky 放弃先造阿贝尔核心、直接构造 $\mathrm{DM}(k)$ 才成为唯一能立刻产生成果的突破口。

**（b）两座“Bloch–Kato 猜想”的精确区分：**  
- **Bloch–Kato Tamagawa 数猜想（1990，*Post-Millennium Problem 2*，见[数论第 11 章](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)）**：研究纯动机 $M$ 的 **$L$-函数特殊值** $L^*(M, 0)$。它用 $p$-进 Hodge 理论定义局部条件 $H^1_f(\mathbb{Q}_p, V)$ 与全局 Selmer 群、广义 $\text{Ш}(M)$ 及阿代尔 Tamagawa 测度，猜想 $\operatorname{Tam}(M) = 1$，从而精确钉死 Beilinson 猜想留下的有理数因子（统一解析类数公式与 BSD 猜想）。**状态：完全开放。**
- **Bloch–Kato 范数剩余同构定理（1986 猜想，*Post-Millennium Problem 3* 脉络，本章第 4 节）**：研究任意域 $k$（与可逆整数 $\ell$）上 **Milnor $K$-理论与 Galois 上同调之间的关系**，断言范数剩余同态 $h_{n,\ell}\colon K_n^M(k)/\ell \xrightarrow{\sim} H^n_{\mathrm{Gal}}(k, \mu_\ell^{\otimes n})$ 对所有 $n \ge 0$ 都是同构（推广 $\ell=2$ 的 Milnor 猜想，并等价于 Beilinson–Lichtenbaum 猜想）。**状态：已由 Voevodsky（2003，$\ell=2$）与 Voevodsky–Rost（2011，一般 $\ell$）完全证明。**

</details>

---

## 8. 参考

- V. Voevodsky, A. Suslin, E. M. Friedlander, *Cycles, Transfers, and Motivic Homology Theories*, Annals of Mathematics Studies 143, Princeton University Press (2000).
- F. Morel, V. Voevodsky, *$\mathbb{A}^1$-homotopy theory of schemes*, Publications Mathématiques de l'IHÉS **90** (1999), 45–143.
- C. Mazza, V. Voevodsky, C. Weibel, *Lecture Notes on Motivic Cohomology*, Clay Mathematics Monographs **2**, AMS (2006).
- V. Voevodsky, *Motivic cohomology with $\mathbb{Z}/2$-coefficients*, Publ. Math. IHÉS **98** (2003), 59–104; *On motivic cohomology with $\mathbb{Z}/l$-coefficients*, Annals of Mathematics **174** (2011), 401–438.
- A. Beilinson, *Remarks on Grothendieck's standard conjectures*, arXiv:1006.1116 (2010); published in *Regulators*, Contemp. Math. **571** (2012), 25–32.
- M. Gallauer, *Stable $\mathbb{A}^1$-homotopy theory* (lecture notes) & *An introduction to six-functor formalisms*, arXiv:2112.10456 (2021).
- P. Scholze, *Six-Functor Formalisms*, lecture notes (2022–2025), arXiv:2510.26269.
- J. C. Baez, *Post-Millennium Problem 3* (Azimuth / *The $n$-Category Café*).
