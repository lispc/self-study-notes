# 有限深度量子电路（FDQC）、量子元胞自动机（QCA）与 GNVW 指标

> 本书位置：凝聚态物理入门导论 第 14 章（将[第 12 章补充材料：拓扑序](12s-topological-order.md)中关于局域幺正等价与短程/长程纠缠的直观语言，严格化为格点多体算符代数上的有限深度量子电路与量子元胞自动机理论）。
> 前置知识：[拓扑序](12s-topological-order.md)（短程/长程纠缠与局域幺正等价的直观定义）；[量子力学书第 14s 篇 量子信息基础](../../quantum-mechanics/docs/14s-quantum-information.md)（张量积希尔伯特空间、偏迹、纠缠与量子信道）；[量子力学书第 14s2 篇 量子计算初步](../../quantum-mechanics/docs/14s2-quantum-computing.md)（量子门、电路与表面码）；[计算多体书第 07 章 DMRG 与张量网络](../../computational-many-body/docs/07-dmrg-tensor-networks.md)（局域希尔伯特空间与纠缠面积律）；[抽象代数书第 01 章 群、商群与群作用](../../abstract-algebra/docs/01-groups-quotients-actions.md)（群、正规子群、商群与群同态）。
> 下游衔接：[第 15 章 对称性保护拓扑相、群上同调与格点反常](15-spt-group-cohomology-lattice-anomalies.md)（对称 FDQC 与格点反常）；[第 16 章 广义对称性、统计与任意维分类](16-generalized-symmetries-statistics-classification.md)（高阶形式对称性与任意维对称性分类）；[论文导读第 05 篇 规范-时间对偶与有限对称性分类](../../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)（Hanyu Xue, arXiv:2607.06279 伴读）。
> 学习目标：掌握格点张量积希尔伯特空间、局域算符代数与有限深度量子电路（FDQC）的严格定义；理解 Lieb–Robinson 光锥与有限时间局域哈密顿量演化的近似等价；掌握量子元胞自动机（QCA）的代数定义，会严格证明 $\mathrm{FDQC} \trianglelefteq \mathrm{QCA}$ 且叠层逆元 $\alpha \otimes \alpha^{-1} \in \mathrm{FDQC}$；会从支持代数与重叠维度 $\eta(\mathcal{A}, \mathcal{B})$ 出发完整推导一维 GNVW 指标定理与 Margolus 分块分解，建立稳定分类群同构 $Q_1 \cong \mathbb{Q}_{\gt 0}^\times \cong \bigoplus_p \mathbb{Z}\ln p$；理解引入辅助自由度（ancillas）后的稳定等价与各维 QCA 分类群 $Q_m$（$-1 \le m \le 3$）全景，看清 QCA 如何作为胞腔复形上的无散度守恒信息流为高维对称性反常提供系数群。
>
> 记号约定：本章取自然单位 $\hbar = 1$（涉及相对论因果类比时记 $c = 1$，但格点上由有限传播半径 $R$ 或 Lieb–Robinson 速度 $v_{\mathrm{LR}}$ 控制光锥）；对数默认取自然对数 $\ln$；格点系统为玻色型张量积希尔伯特空间（不含格点费米子分级，费米子 QCA 留待后续扩展）。

---

## 1. 一句话总结

**有限深度量子电路（FDQC）是用常数层互不相交的局域幺正门拼出的局域演化，它精确刻画了凝聚态中“能被局域拆解的短程纠缠”；量子元胞自动机（QCA）则是更广的“严格保持算符局域性（有限光锥）”的算符代数 $^*$-自同构。并非每个 QCA 都能由 FDQC 实现——最简单的反例是一维格点平移 $T_d$，它跨过任意切口净输运 $\ln d$ 纳特的量子信息，而任何局域门跨切口进出的信息流必然抵消。Gross–Nesme–Vogts–Werner（GNVW, 2012）指标用子代数重叠维度 $\eta(\mathcal{A}, \mathcal{B})$ 精确量化这一净信息流，证明它构成从一维 QCA 到有理数乘法群 $\mathbb{Q}_{\gt 0}^\times \cong \bigoplus_{p\text{ 素数}} \mathbb{Z}\ln p$ 的完备同态，其核恰是 FDQC。推广到允许添加辅助自由度（ancillas）的稳定等价后，各维 QCA 分类群 $Q_m$（$Q_{-1}=U(1),\, Q_0=0,\, Q_1\cong \mathbb{Q}_{\gt 0}^\times,\, Q_2=0,\, Q_3\neq 0$）描述了在格点胞腔复形上守恒的高维局域信息流，这正是现代多体物理中对称性截断、格点反常与超越群上同调分类的共同数学根基。**

---

## 2. 格点多体算符代数与有限深度量子电路（FDQC）

在[第 12 章补充材料](12s-topological-order.md)中，我们以直观方式引入了“短程纠缠态（SRE）就是可以通过局域幺正变换化为直积态的多体态”。要把这句话变成可以证明定理的数学理论，首先需要固定格点希尔伯特空间、局域算符代数与电路深度的精确定义。

### 2.1 格点张量积空间与局域算符代数

设 $\Lambda$ 是一个配备图距离 $\operatorname{dist}(\cdot,\cdot)$ 的离散格点集（典型例子是 $d$ 维整数格 $\mathbb{Z}^d$ 或边长为 $L$ 的有限周期晶格 $\mathbb{Z}_L^d$，其中距离取 $L^\infty$ 距离或图最短路径距离）。在每个格点 $x \in \Lambda$ 上赋予一个有限维局域希尔伯特空间 $\mathcal{H}_x \cong \mathbb{C}^{d_x}$，其中局域维数满足一致有界条件 $1 \le d_x \le d_{\max} \lt \infty$。

对任意有限子集 $D \subset \Lambda$，区域 $D$ 上的希尔伯特空间与**局域算符代数**分别定义为

$$\mathcal{H}[D] := \bigotimes_{x \in D} \mathcal{H}_x, \qquad \mathcal{A}[D] := \operatorname{End}(\mathcal{H}[D]) \cong \bigotimes_{x \in D} \operatorname{End}(\mathcal{H}_x).$$

若 $D_1 \subseteq D_2$，可通过与补集上的恒等算符作张量积将 $\mathcal{A}[D_1]$ 自然嵌入 $\mathcal{A}[D_2]$：

$$O \longmapsto O \otimes \mathbf{1}_{D_2 \setminus D_1}.$$

对于有限格点系统 $\Lambda$，全局希尔伯特空间就是 $\mathcal{H} = \mathcal{H}[\Lambda]$，全局算符代数是 $\mathcal{A}[\Lambda]$。对于无限格点系统（如 $\Lambda = \mathbb{Z}^d$），全体有限支撑算符的并集 $\mathcal{A}_{\mathrm{loc}} := \bigcup_{D \subset \Lambda\text{ 有限}} \mathcal{A}[D]$ 构成一个带厄米共轭（$*$-运算）的结合代数，它在算符范数下的闭包 $\mathcal{A} := \overline{\mathcal{A}_{\mathrm{loc}}}^{\|\cdot\|}$ 称为**准局域 $C^*$-代数**（quasi-local $C^*$-algebra）。单点代数记作 $\mathcal{A}_x := \mathcal{A}[\{x\}]$。

局域算符代数有两个最基本、贯穿全章的代数性质：

**1. 空间分离即对易（微因果性）**：若 $D_1 \cap D_2 = \varnothing$，则任意 $O_1 \in \mathcal{A}[D_1]$ 与 $O_2 \in \mathcal{A}[D_2]$ 满足 $[O_1, O_2] = 0$。

**2. 换位子定理**：对任意有限区域 $D \subset \Lambda$，补集代数 $\mathcal{A}[\Lambda \setminus D]$（无限系统时指所有支撑在 $\Lambda \setminus D$ 内的局域算符）在 $\mathcal{A}_{\mathrm{loc}}$ 中的换位子恰好就是 $\mathcal{A}[D]$：

$$\bigl(\mathcal{A}[\Lambda \setminus D]\bigr)' := \{ O \in \mathcal{A}_{\mathrm{loc}} : [O, B] = 0,\; \forall B \in \mathcal{A}[\Lambda \setminus D] \} = \mathcal{A}[D].$$

换言之，一个算符 $O$ 支撑在区域 $D$ 内，当且仅当它与所有支撑在 $D$ 外部的局域算符对易。这一点在下一节推导 QCA 逆映射的光锥时至关重要。

### 2.2 有限深度量子电路（FDQC）的严格定义

在[量子计算初步](../../quantum-mechanics/docs/14s2-quantum-computing.md)中，量子电路由若干层并行的局域量子门复合而成。在多体物理中，我们关心的是热力学极限（$L \to \infty$）下的普适相分类，因此必须对电路深度与门的空间尺度施加**与系统尺寸 $L$ 无关的一致上界**。

**定义（有限深度量子电路，FDQC）**：格点 $\Lambda$ 上的一个幺正算符 $W$ 称为深度不超过 $D$、门直径不超过 $r$ 的**有限深度量子电路**（Finite-Depth Quantum Circuit），如果它可以分解为 $D$ 层之积：

$$W = U_D U_{D-1} \cdots U_1,$$

其中每一层 $U_\ell$（$\ell = 1, \dots, D$）都是互不相交的局域幺正门的张量积：

$$U_\ell = \bigotimes_{b \in \mathcal{P}_\ell} u_b, \qquad u_b \in \mathcal{U}(\mathcal{H}[b]).$$

这里 $\mathcal{P}_\ell$ 是格点集 $\Lambda$ 的一个划分（即 $b \cap b' = \varnothing$ 对所有 $b \neq b'$，且 $\bigcup_{b \in \mathcal{P}_\ell} b = \Lambda$），每个门支撑区域 $b$ 的直径满足 $\operatorname{diam}(b) := \max_{x,y \in b} \operatorname{dist}(x,y) \le r$，并且层数 $D$ 与门直径 $r$ 均为 $O(1)$ 常数（在有限系统族上要求 $D, r$ 不随系统线度 $L$ 增长，且 $D r \ll L$）。

注意这里有一个关键细节：**同一层内的门必须互不相交**，因此它们自然相互对易，乘积顺序无关紧要；不同层之间的门可以重叠，从而在层与层之间传递纠缠。

记区域 $D$ 的 $R$-邻域（向外扩张半径 $R$ 的厚化区域）为

$$D^{+R} := \{ y \in \Lambda : \operatorname{dist}(y, D) \le R \}, \qquad B_R(x) := \{x\}^{+R}.$$

对于单层电路 $U_\ell = \bigotimes_{b \in \mathcal{P}_\ell} u_b$ 和任意 $O \in \mathcal{A}[D]$，所有满足 $b \cap D = \varnothing$ 的门 $u_b$ 都与 $O$ 对易并与其伴随 $u_b^\dagger$ 精确消去，只剩下与 $D$ 相交的门 $u_b$ 留下来。因为每个这种门满足 $\operatorname{diam}(b) \le r$，其覆盖的点都在 $D^{+r}$ 内，因此

$$U_\ell \mathcal{A}[D] U_\ell^\dagger \subseteq \mathcal{A}[D^{+r}].$$

对 $\ell = 1, \dots, D$ 逐层迭代，便得到 FDQC 的**严格光锥性质**：

$$W \mathcal{A}[D] W^\dagger \subseteq \mathcal{A}[D^{+R}], \qquad R \le D r.$$

也就是说，一个深度为 $D$、门直径为 $r$ 的 FDQC 最多把任意局域算符的支撑向外扩展距离 $R = D r$。这个光锥边界是**严格截断**的（没有任何指数拖尾）。

### 2.3 短程纠缠态（SRE）与 Lieb–Robinson 界

有了 FDQC 的严格定义，[第 12 章补充材料](12s-topological-order.md)中的短程纠缠态便可以写为精确的数学定义：

**定义（短程纠缠态，SRE）**：格点多体纯态 $\lvert \psi \rangle \in \mathcal{H}$ 称为**短程纠缠态**（Short-Range Entangled），如果存在某个直积态 $\lvert \phi_{\mathrm{prod}} \rangle = \bigotimes_{x \in \Lambda} \lvert \phi_x \rangle$ 以及一个 FDQC $W$，使得

$$\lvert \psi \rangle = W \lvert \phi_{\mathrm{prod}} \rangle.$$

（在允许改变局域维数的稳定等价意义下，还允许先在每个格点上张量乘以平凡辅助态 $\bigotimes_x \lvert 0_x \rangle_{\mathrm{anc}}$。）两个多体态 $\lvert \psi_1 \rangle, \lvert \psi_2 \rangle$ 若相差一个 FDQC（即 $\lvert \psi_2 \rangle = W \lvert \psi_1 \rangle$），则称它们**局域幺正等价**（属于同一无对称性物相）。

从 FDQC 的严格光锥可以立刻读出 SRE 态的纠缠面积律（衔接[DMRG 与张量网络](../../computational-many-body/docs/07-dmrg-tensor-networks.md)）：对任意子区域 $A \subset \Lambda$，将 $W$ 中完全落在 $A$ 内部和完全落在 $A^c$ 内部的局域门剥离掉，它们只做局部基变换、不改变约化密度矩阵 $\rho_A$ 的纠缠谱；唯有那些与边界 $\partial A$ 距离不超过 $Dr$ 的门才能跨边界产生纠缠。因此，SRE 态的纠缠熵严格受边界厚度 $Dr$ 内的自由度数控制：

$$S(A) \le \lvert (\partial A)^{+Dr} \rvert \ln d_{\max} = O(\lvert \partial A \rvert),$$

且没有任何拓扑纠缠熵修正（$\gamma = 0$）。与之对照，toric code 等内禀拓扑序基态虽然也满足面积律，却带有 $\gamma = \ln 2 \gt 0$，因此**不可能**由任何深度 $D \ll L$ 的 FDQC 从直积态制备（制备 toric code 所需电路深度至少为 $\Omega(L)$）。

**与连续时间局域哈密顿量演化的联系（Lieb–Robinson 界）**：物理上，两个有能隙基态若处于同一物相，定义是它们可以通过一条不关闭能隙的局域哈密顿量路径 $H(s)$（$s \in [0, 1]$）绝热连通。Hastings–Wen 的**准绝热延续**（quasi-adiabatic continuation）表明，沿能隙路径的基态演化等价于一个有限时间 $t = O(1)$ 的含时局域哈密顿量演化

$$U(t) = \mathcal{T}\exp\!\left(-i \int_0^t H_{\mathrm{eff}}(s)\,\mathrm{d}s\right),$$

其中 $H_{\mathrm{eff}}(s) = \sum_X h_X(s)$ 具有指数衰减的局域相互作用。虽然 $U(t)$ 并不具有严格截断的光锥，但 **Lieb–Robinson 定理**（1972）保证：对任意两个支撑在 $X$ 和 $Y$ 上的算符 $O_X, O_Y$，海森堡演化算符 $O_X(t) = U(t)^\dagger O_X U(t)$ 满足

$$\bigl\| [O_X(t),\, O_Y] \bigr\| \le C\, \|O_X\|\,\|O_Y\|\, \min(\lvert X \rvert, \lvert Y \rvert)\, \exp\!\left(-\frac{\operatorname{dist}(X, Y) - v_{\mathrm{LR}} \lvert t \rvert}{\xi}\right),$$

其中 $v_{\mathrm{LR}}$ 是只依赖相互作用强度和格点配位数的 **Lieb–Robinson 速度**，$\xi$ 是关联长度。因此，在有效光锥 $\operatorname{dist}(X, Y) \gt v_{\mathrm{LR}}\lvert t \rvert$ 之外，算符传播被指数压低。借助 Trotter–Suzuki 分解或局部截断（Haah–Hastings–Kothari–Low 算法），有限时间局域哈密顿量演化可以在任意小误差 $\varepsilon$ 下用深度 $D = O(t \operatorname{polylog}(L/\varepsilon))$ 的 FDQC 精确逼近。FDQC 正是把连续时间演化中繁琐的指数尾巴“削平”后的**严格代数骨架**——它保留了全部拓扑与代数不变量，却让我们得以用纯代数的手段做严格分类。

---

## 3. 量子元胞自动机（QCA）：严格局域性保持映射

刚才我们看到，任何 FDQC $W$ 在海森堡绘景下诱导的共轭映射 $\alpha_W(O) := W O W^\dagger$ 都是一个把局域算符映为局域算符的 $^*$-自同构。一个自然而深刻的问题随之浮现：**反过来，是不是每一个“严格保持局域性”的算符代数 $^*$-自同构，都一定来自一个有限深度量子电路？**

答案是否定的。这一更广泛的类正是**量子元胞自动机（QCA）**。

### 3.1 QCA 的代数定义与逆映射的光锥

**定义（量子元胞自动机，QCA）**：格点 $\Lambda$ 上的准局域代数 $\mathcal{A}$ 的一个 $^*$-自同构 $\alpha : \mathcal{A} \to \mathcal{A}$（即线性双射，满足 $\alpha(AB) = \alpha(A)\alpha(B)$、$\alpha(A^\dagger) = \alpha(A)^\dagger$ 与 $\alpha(\mathbf{1}) = \mathbf{1}$）称为传播半径不超过 $R$ 的**量子元胞自动机**（Quantum Cellular Automaton），如果存在常数 $R \lt \infty$，使得对所有格点 $x \in \Lambda$ 都有

$$\alpha(\mathcal{A}_x) \subseteq \mathcal{A}[B_R(x)].$$

在有限格点系统 $\Lambda$ 上，$\mathcal{A} = \operatorname{End}(\mathcal{H})$ 是有限维全矩阵代数，由 Skolem–Noether 定理可知任意 $^*$-自同构必为内自同构，即存在全局幺正算符 $U \in \mathcal{U}(\mathcal{H})$（在相差全局相位 $U(1)$ 意义下唯一）使得

$$\alpha(O) = U O U^\dagger, \qquad \forall O \in \mathcal{A}[\Lambda].$$

因此，在有限格点系统上，QCA 就是满足光锥条件 $U \mathcal{A}_x U^\dagger \subseteq \mathcal{A}[B_R(x)]$（$R \ll L$）的全局幺正算符（模掉全局相位）。但在无限格点系统（如 $\Lambda = \mathbb{Z}^d$）上，全局希尔伯特空间不可数维，此时直接用海森堡绘景的代数自同构 $\alpha$ 反而更加干净、无发散烦恼。

关于 QCA 的逆映射，有一个极其简短却关键的定理：

**引理（QCA 的逆具有相同传播半径）**：若 $\alpha$ 是传播半径不超过 $R$ 的 QCA，则其逆映射 $\alpha^{-1}$ 也是传播半径不超过 $R$ 的 QCA。

**证明**：任取两点 $x, y \in \Lambda$ 满足 $\operatorname{dist}(x, y) \gt R$。由于 $\alpha$ 的传播半径不超过 $R$，有 $\alpha(\mathcal{A}_y) \subseteq \mathcal{A}[B_R(y)]$。因为 $x \notin B_R(y)$，按微因果性有

$$\bigl[\alpha(\mathcal{A}_y),\, \mathcal{A}_x\bigr] = 0.$$

对上式两边作用 $^*$-自同构 $\alpha^{-1}$，得

$$\bigl[\mathcal{A}_y,\, \alpha^{-1}(\mathcal{A}_x)\bigr] = 0, \qquad \forall y \notin B_R(x).$$

这意味着 $\alpha^{-1}(\mathcal{A}_x)$ 与补集 $\Lambda \setminus B_R(x)$ 上的全部单点代数对易，从而与 $\mathcal{A}[\Lambda \setminus B_R(x)]$ 对易。由 2.1 节的换位子定理立得 $\alpha^{-1}(\mathcal{A}_x) \subseteq \mathcal{A}[B_R(x)]$。证毕。

此外，若 $\alpha, \beta$ 的传播半径分别为 $R_\alpha, R_\beta$，则复合映射 $\alpha \circ \beta$ 满足 $(\alpha \circ \beta)(\mathcal{A}_x) \subseteq \mathcal{A}[B_{R_\alpha + R_\beta}(x)]$，故仍是 QCA。因此，全体 QCA 在映射复合下构成一个群，记作 $\mathrm{QCA}(\Lambda)$（简称 $\mathrm{QCA}$），而全体由 FDQC 诱导的自同构构成其子群 $\mathrm{FDQC} \subseteq \mathrm{QCA}$。

### 3.2 $\mathrm{FDQC}$ 是 $\mathrm{QCA}$ 的正规子群，以及叠层交换（Swindle）引理

接下来我们要证明两个核心结构定理：第一，$\mathrm{FDQC}$ 在 $\mathrm{QCA}$ 中是**正规子群**，从而商集 $\mathrm{QCA}/\mathrm{FDQC}$ 天然是一个群；第二，任意 QCA 与其逆的张量积（叠层）$\alpha \otimes \alpha^{-1}$ 永远是 FDQC，进而（稳定意义下的）商群 $\mathrm{QCA}/\mathrm{FDQC}$ 是**阿贝尔群**。

**定理 1（正规性：$\mathrm{FDQC} \trianglelefteq \mathrm{QCA}$）**：对任意 $\alpha \in \mathrm{QCA}$（半径 $R$）与任意 $\mathcal{W} \in \mathrm{FDQC}$，共轭映射 $\alpha \circ \mathcal{W} \circ \alpha^{-1}$ 仍是 FDQC。

**证明**：只需对单层 FDQC $\mathcal{U} = \bigotimes_{b \in \mathcal{P}} \operatorname{Ad}_{u_b}$（门直径 $\le r$）证明即可，因为对深度为 $D$ 的电路 $\mathcal{W} = \mathcal{U}_D \cdots \mathcal{U}_1$，有 $\alpha \circ \mathcal{W} \circ \alpha^{-1} = \prod_{\ell=1}^D (\alpha \circ \mathcal{U}_\ell \circ \alpha^{-1})$。

设 $u_b \in \mathcal{A}[b]$，则对任意局域算符 $O$，

$$(\alpha \circ \operatorname{Ad}_{u_b} \circ \alpha^{-1})(O) = \alpha\bigl(u_b\, \alpha^{-1}(O)\, u_b^\dagger\bigr) = \alpha(u_b)\, O\, \alpha(u_b)^\dagger = \operatorname{Ad}_{w_b}(O),$$

其中 $w_b := \alpha(u_b)$ 是一个幺正算符，其支撑包含在区域 $b^{+R}$ 内（直径不超过 $r + 2R$）。

因为同一层内不同的门支撑 $b \neq b'$ 互不相交，所以 $[u_b, u_{b'}] = 0$。由于 $\alpha$ 是代数自同构，我们立刻得到**全体新门 $w_b$ 依然两两严格对易**：

$$[w_b, w_{b'}] = \alpha([u_b, u_{b'}]) = 0, \qquad \forall b \neq b' \in \mathcal{P}.$$

唯一的问题是，扩张后的支撑 $b^{+R}$ 与 $(b')^{+R}$ 可能重叠，因此不能直接把 $\prod_b \operatorname{Ad}_{w_b}$ 写成单层电路。然而，由于 $w_b$ 两两对易，我们可以利用**图染色**自由重排它们的乘积顺序！在支撑集 $\{b^{+R} : b \in \mathcal{P}\}$ 上构造交图（若 $b^{+R} \cap (b')^{+R} \neq \varnothing$ 则连边）。由于每个 $b^{+R}$ 的直径有上界 $r + 2R$，且 $d$ 维晶格中每个有限半径球内仅含常数个格点，该交图的最大顶点度数 $\Delta$ 是一致有界常数（例如在一维情形 $\Delta \le 2(r + 2R)$）。按贪心染色，该图至多可用 $C \le \Delta + 1$ 种颜色染色，将 $\mathcal{P}$ 划分为 $C$ 个子族 $\mathcal{P} = \mathcal{P}^{(1)} \sqcup \cdots \sqcup \mathcal{P}^{(C)}$，使得同一颜色类 $\mathcal{P}^{(c)}$ 内的所有支撑 $b^{+R}$ 两两严格不相交。于是

$$\alpha \circ \mathcal{U} \circ \alpha^{-1} = \prod_{b \in \mathcal{P}} \operatorname{Ad}_{w_b} = \left(\bigotimes_{b \in \mathcal{P}^{(C)}} \operatorname{Ad}_{w_b}\right) \circ \cdots \circ \left(\bigotimes_{b \in \mathcal{P}^{(1)}} \operatorname{Ad}_{w_b}\right).$$

括号内的每一项都是一层互不相交、直径不超过 $r + 2R$ 的局域幺正门，总层数至多为 $C = O(1)$。故 $\alpha \circ \mathcal{U} \circ \alpha^{-1} \in \mathrm{FDQC}$。证毕。

这个“对易局部幺正 + 图染色”的技巧威力惊人，立刻送给我们下一个核心结果：

**定理 2（叠层交换 / Swindle 引理）**：设 $\alpha$ 是格点 $\Lambda$（希尔伯特空间 $\mathcal{H}$）上的任意 QCA，在双层叠放的系统 $\mathcal{H} \otimes \mathcal{H}$（每个格点上具有两个全同拷贝 $\mathcal{H}_x^{(1)} \otimes \mathcal{H}_x^{(2)}$）上，张量积 QCA $\alpha \otimes \alpha^{-1}$ 恒为有限深度量子电路：

$$\alpha \otimes \alpha^{-1} \in \mathrm{FDQC}(\mathcal{H} \otimes \mathcal{H}).$$

**证明**：定义全局同格点交换映射 $\mathcal{S} := \bigotimes_{x \in \Lambda} \operatorname{Ad}_{\mathrm{SWAP}_x}$，其中 $\mathrm{SWAP}_x$ 交换格点 $x$ 上第一层与第二层的态（$\mathrm{SWAP}_x (\lvert i \rangle_x^{(1)} \otimes \lvert j \rangle_x^{(2)}) = \lvert j \rangle_x^{(1)} \otimes \lvert i \rangle_x^{(2)}$）。显然 $\mathcal{S}$ 是深度为 $1$、门直径为 $0$（纯在位门）的 FDQC，且满足 $\mathcal{S} \circ (\alpha^{-1} \otimes \mathrm{id}) \circ \mathcal{S} = \mathrm{id} \otimes \alpha^{-1}$。因此可以恒等改写为

$$\alpha \otimes \alpha^{-1} = (\alpha \otimes \mathrm{id}) \circ (\mathrm{id} \otimes \alpha^{-1}) = \Bigl[(\alpha \otimes \mathrm{id}) \circ \mathcal{S} \circ (\alpha^{-1} \otimes \mathrm{id})\Bigr] \circ \mathcal{S}.$$

右侧第二个因子 $\mathcal{S}$ 是深度 $1$ 的 FDQC；第一个因子是深度 $1$ 的 FDQC $\mathcal{S}$ 被 QCA $(\alpha \otimes \mathrm{id})$ 共轭的结果，由定理 1 立即得知它也是 FDQC（深度至多为 $C = O(1)$，门直径至多为 $2R$）。两个 FDQC 的复合仍是 FDQC，故 $\alpha \otimes \alpha^{-1} \in \mathrm{FDQC}$。证毕。

**推论（商群的阿贝尔性）**：对同一格点系统 $\mathcal{H}$ 上的任意两个 QCA $\alpha, \beta$，其换位子 $[\alpha, \beta] := \alpha \circ \beta \circ \alpha^{-1} \circ \beta^{-1}$ 在添入一份副本辅助系统 $\mathcal{H}$ 后必为 FDQC：

$$\bigl(\alpha \circ \beta \circ \alpha^{-1} \circ \beta^{-1}\bigr) \otimes \mathrm{id} = (\alpha \otimes \alpha^{-1}) \circ \Bigl[(\beta \otimes \mathrm{id}) \circ (\alpha^{-1} \otimes \alpha) \circ (\beta^{-1} \otimes \mathrm{id})\Bigr] \in \mathrm{FDQC}.$$

这是因为等号右边的第一个因子 $\alpha \otimes \alpha^{-1}$ 是 FDQC（定理 2），第二个因子是 FDQC $(\alpha^{-1} \otimes \alpha)$ 被 QCA $(\beta \otimes \mathrm{id})$ 的共轭，由定理 1 同样是 FDQC。这表明：在允许添加辅助自由度（第 5 节的稳定等价）的意义下，商群 $\mathrm{QCA}/\mathrm{FDQC}$ 永远是**阿贝尔群**，且群的复合运算与空间叠层运算完全重合：

$$\bigl[(\alpha \circ \beta) \otimes \mathrm{id}\bigr] = \bigl[(\alpha \otimes \beta) \circ (\beta \otimes \beta^{-1})\bigr] = [\alpha \otimes \beta].$$

（注意一个精细区别：上述论证对任意空间维数 $d$ 都证明了稳定等价意义下 $[\alpha, \beta] \otimes \mathrm{id} \in \mathrm{FDQC}$；在一维情形，借助下一节的 GNVW 完备性定理，我们还会看到连辅助自由度都不需要，严格地有 $[\alpha, \beta] \in \mathrm{FDQC}$。）

### 3.3 反例：一维格点平移 $T_d$ 不是 FDQC

现在给出第一个、也是最基本的非平凡 QCA。考虑一维无限链 $\Lambda = \mathbb{Z}$，每个格点上放一个 $d$ 维量子位（qudit，$\mathcal{H}_x = \mathbb{C}^d$，$d \ge 2$）。定义**向右平移一格**的 $^*$-自同构 $T_d$：

$$T_d(O_x) := O_{x+1}, \qquad \forall O_x \in \mathcal{A}_x.$$

显然 $T_d(\mathcal{A}_x) = \mathcal{A}_{x+1} \subseteq \mathcal{A}[B_1(x)]$，所以 $T_d$ 是传播半径 $R = 1$ 的 QCA。

**物理直觉：为什么 $T_d$ 不可能是 FDQC？** 在一维链上任选一条竖直切口（比如位于格点 $0$ 与 $1$ 之间），把链分为左半链 $L = (-\infty, 0]$ 和右半链 $R = [1, +\infty)$。

- 若演化是**单层 FDQC** $U = \bigotimes_{b \in \mathcal{P}} u_b$，至多有一个有限直径门 $u_{b_*}$ 跨过切口。这个门把 $b_* \cap L$ 与 $b_* \cap R$ 上的量子态做一个幺正变换——它可以把左边的比特换到右边，但因为 $u_{b_*}$ 是有限维希尔伯特空间 $\mathcal{H}[b_*]$ 上的双射幺正算符，**它每往右边送出一比特量子信息，就必须同时把右边的一比特量子信息送回左边**，跨切口的净信息流严格为零！有限层叠加后，净信息流依然为零。
- 相反，右平移 $T_d$ 把整个左半链的信息整体右移一格，跨过切口单向地把格点 $0$ 上的 $\ln d$ 纳特信息送入右半链，却没有任何信息从右半链回到左半链——它在切口处产生了**净向右流动的 $\ln d$ 信息通量**！

类似的直觉对长度为 $L$ 的有限圆环 $\mathbb{Z}_L$ 也成立：圆环上的循环平移 $T_d$ 当然可以写成全局幺正门（例如依次执行 $L-1$ 次相邻 SWAP 门），但这种电路的深度是 $O(L)$，而不是与 $L$ 无关的 $O(1)$！任何深度 $D \ll L$ 的电路在局部看来与无限链完全无法区分，因而无法产生非零的净信息流。

下面一节我们将把“跨切口的净信息流”打造为完全严格的代数不变量——GNVW 指标，并用它一举完成一维 QCA 的彻底分类。

---

## 4. 一维 QCA 的完整分类：GNVW 指标定理（Gross–Nesme–Vogts–Werner, 2012）

在信息论的直觉中，我们需要量化“经过 $\alpha$ 演化后，左半链的算符代数有多少维度真正流进了右半链”。Gross、Nesme、Vogts 与 Werner（2012）用有限维矩阵代数的**重叠维度** $\eta(\mathcal{A}, \mathcal{B})$ 与**支持代数**（support algebra）完美解决了这一问题。

### 4.1 重叠维度 $\eta(\mathcal{A}, \mathcal{B})$ 与支持代数

设 $\mathcal{M} = \operatorname{End}(\mathcal{H}) \cong M_D(\mathbb{C})$ 是有限维全矩阵代数（$D = \dim \mathcal{H}$），配备**正规化迹**

$$\tau(O) := \frac{1}{D}\operatorname{Tr}_{\mathcal{H}}(O), \qquad \tau(\mathbf{1}) = 1.$$

正规化迹在 $\mathcal{M}$ 上诱导出 Hilbert–Schmidt 内积 $\langle X, Y \rangle_\tau := \tau(X^\dagger Y)$。

设 $\mathcal{A}, \mathcal{B} \subseteq \mathcal{M}$ 是两个全矩阵子代数（Type I 因子），分别同构于 $M_{d_{\mathcal{A}}}(\mathbb{C})$ 与 $M_{d_{\mathcal{B}}}(\mathbb{C})$。这里 $d_{\mathcal{A}} = \sqrt{\dim_{\mathbb{C}} \mathcal{A}}$ 与 $d_{\mathcal{B}} = \sqrt{\dim_{\mathbb{C}} \mathcal{B}}$ 是它们对应有效希尔伯特空间的维数（注意区分空间维数 $d_{\mathcal{A}}$ 与代数维数 $\dim \mathcal{A} = d_{\mathcal{A}}^2$）。因为 $\mathcal{M} \cong \mathcal{A} \otimes \mathcal{A}'$，正规化迹限制在 $\mathcal{A}$ 上满足 $\tau(a) = \frac{1}{d_{\mathcal{A}}}\operatorname{tr}_{\mathcal{A}}(a)$，其中 $\operatorname{tr}_{\mathcal{A}}$ 是 $M_{d_{\mathcal{A}}}(\mathbb{C})$ 上的标准矩阵迹。

在 $\mathcal{A}$ 与 $\mathcal{B}$ 中分别选取基，有两种常用的归一化约定：

**约定 I（标准矩阵迹正交归一基，GNVW 原文约定）**：取 $\{e_i\}_{i=1}^{d_{\mathcal{A}}^2} \subset \mathcal{A}$ 满足 $\operatorname{tr}_{\mathcal{A}}(e_i^\dagger e_{i'}) = \delta_{ii'}$（等价于 $\tau(e_i^\dagger e_{i'}) = \frac{1}{d_{\mathcal{A}}}\delta_{ii'}$，例如矩阵元基 $\lvert m \rangle\langle n \rvert$，或单个量子比特上的 $\frac{1}{\sqrt{2}}\{I, X, Y, Z\}$）；同理取 $\{f_j\}_{j=1}^{d_{\mathcal{B}}^2} \subset \mathcal{B}$ 满足 $\operatorname{tr}_{\mathcal{B}}(f_j^\dagger f_{j'}) = \delta_{jj'}$。

**约定 II（正规化迹 $\tau$-正交归一基）**：令 $\tilde{e}_i := \sqrt{d_{\mathcal{A}}}\, e_i$、$\tilde{f}_j := \sqrt{d_{\mathcal{B}}}\, f_j$，则 $\tau(\tilde{e}_i^\dagger \tilde{e}_{i'}) = \delta_{ii'}$、$\tau(\tilde{f}_j^\dagger \tilde{f}_{j'}) = \delta_{jj'}$（例如单个量子比特上的泡利幺正基 $\{I, X, Y, Z\}$ 直接就是 $\tau$-正交归一基！）。

**定义（子代数重叠维度 $\eta(\mathcal{A}, \mathcal{B})$）**：

$$\eta(\mathcal{A}, \mathcal{B}) := \sqrt{d_{\mathcal{A}} d_{\mathcal{B}}} \sqrt{\sum_{i=1}^{d_{\mathcal{A}}^2} \sum_{j=1}^{d_{\mathcal{B}}^2} \lvert \tau(e_i^\dagger f_j) \rvert^2} = \sqrt{\sum_{i=1}^{d_{\mathcal{A}}^2} \sum_{j=1}^{d_{\mathcal{B}}^2} \lvert \tau(\tilde{e}_i^\dagger \tilde{f}_j) \rvert^2} = \sqrt{\operatorname{Tr}_{\mathrm{HS}}(\mathbb{E}_{\mathcal{A}}\mathbb{E}_{\mathcal{B}})}.$$

其中 $\mathbb{E}_{\mathcal{A}} : \mathcal{M} \to \mathcal{A}$ 是 $L^2(\mathcal{M}, \tau)$ 中向子空间 $\mathcal{A}$ 的正交投影（条件期望）：$\mathbb{E}_{\mathcal{A}}(X) = \sum_i \tau(\tilde{e}_i^\dagger X)\,\tilde{e}_i$。最后一个等号表明 $\eta(\mathcal{A}, \mathcal{B})$ **完全不依赖于基的选取**，也不依赖于外围母代数 $\mathcal{M}$ 的放大（因为张量乘上外围恒等算符不改变正规化迹 $\tau$）。

让我们立刻验证 $\eta(\mathcal{A}, \mathcal{B})$ 的基本性质并手算一个两比特具体例子：

**1. 完全重合（$\mathcal{A} = \mathcal{B}$）**：取 $f_j = e_j$（约定 I），则 $\tau(e_i^\dagger e_j) = \frac{1}{d_{\mathcal{A}}}\delta_{ij}$，从而

$$\eta(\mathcal{A}, \mathcal{A}) = \sqrt{d_{\mathcal{A}}^2}\sqrt{\sum_{i=1}^{d_{\mathcal{A}}^2} \frac{1}{d_{\mathcal{A}}^2}} = d_{\mathcal{A}} \cdot 1 = d_{\mathcal{A}}.$$

（用约定 II 看更直观：$\sum_{i,j} \delta_{ij}^2 = d_{\mathcal{A}}^2$，开方即得 $d_{\mathcal{A}}$。）

**2. 相互对易（$[\mathcal{A}, \mathcal{B}] = 0$）**：此时 $\mathcal{A}$ 与 $\mathcal{B}$ 位于不同的张量因子上，正规化迹可因子化：$\tau(a^\dagger b) = \tau(a^\dagger)\tau(b)$。在约定 II 中取 $\tilde{e}_1 = \mathbf{1}$，其余 $\tilde{e}_2, \dots, \tilde{e}_{d_{\mathcal{A}}^2}$ 无迹（$\tau(\tilde{e}_i) = 0$）；同理 $\tilde{f}_1 = \mathbf{1}$，其余无迹。则唯有 $(i, j) = (1, 1)$ 给出 $\tau(\mathbf{1}) = 1$，其余全为零，因此

$$\eta(\mathcal{A}, \mathcal{B}) = \sqrt{1^2} = 1.$$

（用约定 I 检验：$e_1 = \mathbf{1}/\sqrt{d_{\mathcal{A}}}$，$f_1 = \mathbf{1}/\sqrt{d_{\mathcal{B}}}$，故 $\lvert \tau(e_1^\dagger f_1)\rvert^2 = \frac{1}{d_{\mathcal{A}} d_{\mathcal{B}}}$，乘以 $\sqrt{d_{\mathcal{A}} d_{\mathcal{B}}}$ 同样得 $1$。）

**3. 公共张量因子部分重叠**：若 $\mathcal{H} = \mathcal{H}_1 \otimes \mathcal{H}_2 \otimes \mathcal{H}_3$（维数 $d_1, d_2, d_3$），$\mathcal{A} = \mathcal{M}_1 \otimes \mathcal{M}_2 \otimes \mathbf{1}_3$，$\mathcal{B} = \mathbf{1}_1 \otimes \mathcal{M}_2 \otimes \mathcal{M}_3$，则按张量乘积的可乘性 $\eta(\mathcal{A}_1 \otimes \mathcal{A}_2, \mathcal{B}_1 \otimes \mathcal{B}_2) = \eta(\mathcal{A}_1, \mathcal{B}_1)\eta(\mathcal{A}_2, \mathcal{B}_2)$，立刻得

$$\eta(\mathcal{A}, \mathcal{B}) = \eta(\mathcal{M}_1, \mathbf{1}_1)\,\eta(\mathcal{M}_2, \mathcal{M}_2)\,\eta(\mathbf{1}_3, \mathcal{M}_3) = 1 \cdot d_2 \cdot 1 = d_2.$$

**4. 两比特手算示例（CNOT 旋转后的部分重叠）**：设 $\mathcal{H} = \mathbb{C}^2 \otimes \mathbb{C}^2$（$D = 4$，$\tau = \frac{1}{4}\operatorname{Tr}$），取 $\mathcal{A} = \mathcal{M}_1$（第一比特代数，$\tau$-正交归一基 $\{I, X_1, Y_1, Z_1\}$），以及 $\mathcal{B} = \mathrm{CNOT}_{1\to 2}\, \mathcal{M}_1\, \mathrm{CNOT}_{1\to 2}$。在 CNOT 共轭下，第一比特的泡利算符变为

$$I \mapsto I, \qquad X_1 \mapsto X_1 X_2, \qquad Y_1 \mapsto Y_1 X_2, \qquad Z_1 \mapsto Z_1.$$

由此 $\mathcal{B}$ 的 $\tau$-正交归一基为 $\{I, X_1 X_2, Y_1 X_2, Z_1\}$。计算 $4 \times 4$ 矩阵 $\tau(\tilde{e}_i^\dagger \tilde{f}_j)$：因为 $\tau(X_2) = 0$，所有含 $X_2$ 的项与 $\mathcal{A}$ 中基元的内积均为零，唯有 $(I, I)$ 与 $(Z_1, Z_1)$ 给出 $1$。因此

$$\eta(\mathcal{M}_1,\, \mathrm{CNOT}_{1\to 2}\, \mathcal{M}_1\, \mathrm{CNOT}_{1\to 2}) = \sqrt{1^2 + 1^2} = \sqrt{2},$$

严格介于对易值 $1$ 与完全重合值 $2$ 之间！这个例子同时也提醒我们：对一般位置的子代数，$\eta(\mathcal{A}, \mathcal{B})$ 未必是整数；但它满足一个极其美妙的**对偶比率恒等式**。

**关键引理（换位子对偶恒等式）**：设有限维全矩阵代数 $\mathcal{M} = \operatorname{End}(\mathcal{H})$（$\dim \mathcal{H} = D$）具有两种张量因子分解 $\mathcal{M} = \mathcal{X} \otimes \mathcal{Y} = \mathcal{R} \otimes \mathcal{L}$（即 $\mathcal{X} = \mathcal{Y}'$、$\mathcal{L} = \mathcal{R}'$，且 $d_{\mathcal{X}} d_{\mathcal{Y}} = d_{\mathcal{R}} d_{\mathcal{L}} = D$）。则无论这两套分解之间的幺正旋转有多复杂，恒有

$$\frac{\eta(\mathcal{R}, \mathcal{Y})}{\eta(\mathcal{X}, \mathcal{L})} = \frac{d_{\mathcal{R}}}{d_{\mathcal{X}}} = \frac{d_{\mathcal{Y}}}{d_{\mathcal{L}}}.$$

**证明**：设 $W : \mathcal{H}_{\mathcal{R}} \otimes \mathcal{H}_{\mathcal{L}} \to \mathcal{H}_{\mathcal{X}} \otimes \mathcal{H}_{\mathcal{Y}}$ 是两组张量基之间的幺正变换矩阵，矩阵元记为 $W_{xy, rl} := \langle x, y \rvert W \lvert r, l \rangle$。在约定 I 下取矩阵元基 $e_{rr'} = \lvert r \rangle\langle r' \rvert \otimes \mathbf{1}_{\mathcal{L}}$ 与 $f_{yy'} = \mathbf{1}_{\mathcal{X}} \otimes \lvert y \rangle\langle y' \rvert$，计算迹得

$$\operatorname{Tr}_{\mathcal{H}}\bigl(W e_{rr'}^\dagger W^\dagger f_{yy'}\bigr) = \sum_{x, l} W_{x y', r l} W^*_{x y, r' l}.$$

代入定义 $\eta(\mathcal{R}, \mathcal{Y})^2 = \frac{d_{\mathcal{R}} d_{\mathcal{Y}}}{D^2}\sum_{r, r', y, y'} \lvert \operatorname{Tr}_{\mathcal{H}}(W e_{rr'}^\dagger W^\dagger f_{yy'}) \rvert^2$，展开模平方得

$$\eta(\mathcal{R}, \mathcal{Y})^2 = \frac{d_{\mathcal{R}} d_{\mathcal{Y}}}{D^2} \sum_{r, r', y, y', x, x', l, l'} W_{x y', r l}\, W^*_{x y, r' l}\, W^*_{x' y', r l'}\, W_{x' y, r' l'}.$$

同理计算 $\eta(\mathcal{X}, \mathcal{L})^2$：因为 $\operatorname{Tr}_{\mathcal{H}}\bigl((\lvert x' \rangle\langle x \rvert \otimes \mathbf{1}_{\mathcal{Y}}) W (\mathbf{1}_{\mathcal{R}} \otimes \lvert l \rangle\langle l' \rvert) W^\dagger\bigr) = \sum_{y, r} W_{x' y, r l} W^*_{x y, r l'}$，展开得

$$\eta(\mathcal{X}, \mathcal{L})^2 = \frac{d_{\mathcal{X}} d_{\mathcal{L}}}{D^2} \sum_{x, x', l, l', y, y', r, r'} W_{x' y, r l}\, W^*_{x y, r l'}\, W^*_{x' y', r' l}\, W_{x y', r' l'}.$$

在第二个八重求和中将哑指标作置换 $x \leftrightarrow x'$ 与 $y \leftrightarrow y'$，四个因子恰好逐项变为 $W_{x y', r l} W^*_{x' y', r l'} W^*_{x y, r' l} W_{x' y, r' l'}$，与第一个八重求和**完全相等**！由此消去公共求和，并利用 $d_{\mathcal{R}} d_{\mathcal{L}} = d_{\mathcal{X}} d_{\mathcal{Y}}$ 即得

$$\frac{\eta(\mathcal{R}, \mathcal{Y})^2}{\eta(\mathcal{X}, \mathcal{L})^2} = \frac{d_{\mathcal{R}} d_{\mathcal{Y}}}{d_{\mathcal{X}} d_{\mathcal{L}}} = \left(\frac{d_{\mathcal{R}}}{d_{\mathcal{X}}}\right)^2 = \left(\frac{d_{\mathcal{Y}}}{d_{\mathcal{L}}}\right)^2.$$

取正平方根即证毕。

接下来还需要一个配套概念——**支持代数**（support algebra）：对子代数 $\mathcal{A} \subseteq \mathcal{B}_1 \otimes \mathcal{B}_2$，把任意 $a \in \mathcal{A}$ 按 $\mathcal{B}_1$ 的一组基 $\{u_i\}$ 展开为 $a = \sum_i u_i \otimes b_i$（$b_i \in \mathcal{B}_2$），由所有展开系数 $\{b_i\}$ 生成的 $\mathcal{B}_2$ 的 $^*$-子代数称为 $\mathcal{A}$ 在 $\mathcal{B}_2$ 上的**支持代数**，记为 $S(\mathcal{A}, \mathcal{B}_2) \subseteq \mathcal{B}_2$。它等价于满足 $\mathcal{A} \subseteq \mathcal{B}_1 \otimes \mathcal{C}$ 的最小子代数 $\mathcal{C} \subseteq \mathcal{B}_2$。容易看出：若 $[\mathcal{A}, \tilde{\mathcal{A}}] = 0$ 且 $\mathcal{A}, \tilde{\mathcal{A}} \subseteq \mathcal{B}_1 \otimes \mathcal{B}_2$，其中 $\mathcal{A}$ 只涉及 $\mathcal{B}_1, \mathcal{B}_2$ 而 $\tilde{\mathcal{A}}$ 涉及 $\mathcal{B}_2, \mathcal{B}_3$（即 $\tilde{\mathcal{A}} \subseteq \mathcal{B}_2 \otimes \mathcal{B}_3$），则它们的支持代数在公共块 $\mathcal{B}_2$ 上必相互对易：

$$\bigl[S(\mathcal{A}, \mathcal{B}_2),\, S(\tilde{\mathcal{A}}, \mathcal{B}_2)\bigr] = 0.$$

### 4.2 粗粒化、Margolus 分块结构与 GNVW 指标定义

现在设 $\alpha$ 是一维链 $\Lambda = \mathbb{Z}$ 上传播半径不超过 $R$ 的任意 QCA（不要求格点维数平移不变）。将相邻的至少 $R$ 个原始格点合并为一个**粗粒化单块**（cell）$c_m$（$m \in \mathbb{Z}$），记块 $c_m$ 的希尔伯特空间维数为 $d_m := \dim \mathcal{H}[c_m]$，代数记为 $\mathcal{A}_{c_m}$。经过这次粗粒化，QCA 变成最近邻映射（半径 $1$）：

$$\alpha(\mathcal{A}_{c_m}) \subseteq \mathcal{A}_{c_{m-1}} \otimes \mathcal{A}_{c_m} \otimes \mathcal{A}_{c_{m+1}}, \qquad \alpha^{-1}(\mathcal{A}_{c_m}) \subseteq \mathcal{A}_{c_{m-1}} \otimes \mathcal{A}_{c_m} \otimes \mathcal{A}_{c_{m+1}}.$$

再把相邻单块两两配对，构成两套错位半格的双块划分（**Margolus 划分**）：

- **输入偶双块**：$I_k := c_{2k} \cup c_{2k+1}$，代数记为 $\mathcal{A}_{I_k} = \mathcal{A}_{c_{2k}} \otimes \mathcal{A}_{c_{2k+1}}$（维数 $d_{2k} d_{2k+1}$）；
- **输出奇双块**：$O_k := c_{2k-1} \cup c_{2k}$，代数记为 $\mathcal{A}_{O_k} = \mathcal{A}_{c_{2k-1}} \otimes \mathcal{A}_{c_{2k}}$（维数 $d_{2k-1} d_{2k}$）。

立即检验支撑范围：$\alpha(\mathcal{A}_{c_{2k}}) \subseteq \mathcal{A}_{c_{2k-1}} \otimes \mathcal{A}_{c_{2k}} \otimes \mathcal{A}_{c_{2k+1}} \subseteq \mathcal{A}_{O_k} \otimes \mathcal{A}_{O_{k+1}}$，且 $\alpha(\mathcal{A}_{c_{2k+1}}) \subseteq \mathcal{A}_{c_{2k}} \otimes \mathcal{A}_{c_{2k+1}} \otimes \mathcal{A}_{c_{2k+2}} \subseteq \mathcal{A}_{O_k} \otimes \mathcal{A}_{O_{k+1}}$。因此，对所有 $k \in \mathbb{Z}$ 成立严格的二体包含关系：

$$\alpha(\mathcal{A}_{I_k}) \subseteq \mathcal{A}_{O_k} \otimes \mathcal{A}_{O_{k+1}}, \qquad \alpha^{-1}(\mathcal{A}_{O_k}) \subseteq \mathcal{A}_{I_{k-1}} \otimes \mathcal{A}_{I_k}.$$

对每个 $k$，定义 $\alpha(\mathcal{A}_{I_k})$ 在左右两个输出双块上的支持代数：

$$\mathcal{L}_k := S\bigl(\alpha(\mathcal{A}_{I_k}),\, \mathcal{A}_{O_k}\bigr) \subseteq \mathcal{A}_{O_k}, \qquad \mathcal{R}_k := S\bigl(\alpha(\mathcal{A}_{I_k}),\, \mathcal{A}_{O_{k+1}}\bigr) \subseteq \mathcal{A}_{O_{k+1}}.$$

**核心结构定理（支持代数的精确因子分解）**：对所有 $k \in \mathbb{Z}$，$\mathcal{L}_k$ 与 $\mathcal{R}_k$ 都是全矩阵代数（分别记其空间维数为 $l_k, r_k \in \mathbb{Z}_{\gt 0}$），且同时满足

$$\mathcal{A}_{O_{k+1}} = \mathcal{R}_k \otimes \mathcal{L}_{k+1}, \qquad \alpha(\mathcal{A}_{I_k}) = \mathcal{L}_k \otimes \mathcal{R}_k.$$

**证明**：步骤一，因为 $[\alpha(\mathcal{A}_{I_k}), \alpha(\mathcal{A}_{I_{k+1}})] = 0$，它们在公共输出块 $\mathcal{A}_{O_{k+1}}$ 上的支持代数相互对易：$[\mathcal{R}_k, \mathcal{L}_{k+1}] = 0$。另一方面，由 $\alpha^{-1}(\mathcal{A}_{O_{k+1}}) \subseteq \mathcal{A}_{I_k} \otimes \mathcal{A}_{I_{k+1}}$ 两边作用 $\alpha$，得 $\mathcal{A}_{O_{k+1}} \subseteq \alpha(\mathcal{A}_{I_k}) \otimes \alpha(\mathcal{A}_{I_{k+1}}) \subseteq \mathcal{L}_k \otimes (\mathcal{R}_k \vee \mathcal{L}_{k+1}) \otimes \mathcal{R}_{k+1}$。因为 $\mathcal{A}_{O_{k+1}}$ 与外部块对易，必有 $\mathcal{R}_k \vee \mathcal{L}_{k+1} = \mathcal{A}_{O_{k+1}}$（两者生成的代数覆盖整个 $\mathcal{A}_{O_{k+1}}$）。现在看 $\mathcal{R}_k$ 的中心 $Z(\mathcal{R}_k)$：它既与 $\mathcal{R}_k$ 对易，又与 $\mathcal{L}_{k+1}$ 对易，从而与全矩阵代数 $\mathcal{A}_{O_{k+1}}$ 的全体元素对易，故 $Z(\mathcal{R}_k) = \mathbb{C}\mathbf{1}$。有限维中心平凡的 $^*$-代数必为全矩阵代数（同理 $\mathcal{L}_{k+1}$ 也是），于是 $\mathcal{A}_{O_{k+1}} = \mathcal{R}_k \otimes \mathcal{L}_{k+1}$！

步骤二，由支持代数定义已知 $\alpha(\mathcal{A}_{I_k}) \subseteq \mathcal{L}_k \otimes \mathcal{R}_k$。反过来，任取 $X \in \mathcal{L}_k \otimes \mathcal{R}_k$。对任意 $j \le k-1$，$\alpha(\mathcal{A}_{I_j})$ 支撑在 $\cdots \otimes \mathcal{R}_{k-1}$ 中，而 $\mathcal{R}_{k-1}$ 与 $\mathcal{L}_k$ 在 $\mathcal{A}_{O_k}$ 中相互对易，且与 $\mathcal{R}_k \subseteq \mathcal{A}_{O_{k+1}}$ 空间分离，故 $[X, \alpha(\mathcal{A}_{I_j})] = 0$。同理对任意 $j \ge k+1$ 亦有 $[X, \alpha(\mathcal{A}_{I_j})] = 0$。作用 $\alpha^{-1}$ 得 $[\alpha^{-1}(X), \mathcal{A}_{I_j}] = 0$（对所有 $j \neq k$），由换位子定理得 $\alpha^{-1}(X) \in \mathcal{A}_{I_k}$，即 $X \in \alpha(\mathcal{A}_{I_k})$。故 $\alpha(\mathcal{A}_{I_k}) = \mathcal{L}_k \otimes \mathcal{R}_k$。证毕。

看看这个定理送给我们什么宝藏！比较两式两侧的维数，立刻得到两组整数等式：

$$l_k \cdot r_k = d_{2k} \cdot d_{2k+1}, \qquad r_k \cdot l_{k+1} = d_{2k+1} \cdot d_{2k+2}.$$

并且，利用 $\alpha(\mathcal{A}_{I_k}) = \mathcal{L}_k \otimes \mathcal{R}_k$ 与 $\mathcal{A}_{O_{k+1}} = \mathcal{R}_k \otimes \mathcal{L}_{k+1}$，我们直接读出重叠维度：

$$\eta\bigl(\alpha(\mathcal{A}_{I_k}),\, \mathcal{A}_{O_{k+1}}\bigr) = r_k, \qquad \eta\bigl(\alpha(\mathcal{A}_{I_k}),\, \mathcal{A}_{O_k}\bigr) = l_k.$$

**定义（GNVW 指标）**：一维 QCA $\alpha$ 的 **GNVW 指标**定义为

$$\operatorname{ind}(\alpha) := \ln \frac{r_k}{d_{2k+1}} = \ln \frac{d_{2k}}{l_k} = \ln \frac{\eta\bigl(\alpha(\mathcal{A}_{I_{k-1}}),\, \mathcal{A}_{I_k}\bigr)}{\eta\bigl(\mathcal{A}_{I_{k-1}},\, \alpha(\mathcal{A}_{I_k})\bigr)}.$$

请务必检验上面最后那个只涉及相邻双块 $I_{k-1}, I_k$（各自宽度 $\ge 2R$）的经典表达式！因为 $\alpha(\mathcal{A}_{I_{k-1}}) = \mathcal{L}_{k-1} \otimes \mathcal{R}_{k-1}$，其中 $\mathcal{L}_{k-1}$ 与 $I_k$ 空间分离、$\mathcal{R}_{k-1} \subseteq \mathcal{A}_{O_k}$ 与 $c_{2k+1}$ 空间分离，所以 $\eta(\alpha(\mathcal{A}_{I_{k-1}}), \mathcal{A}_{I_k}) = \eta(\mathcal{R}_{k-1}, \mathcal{A}_{c_{2k}})$。同理 $\eta(\mathcal{A}_{I_{k-1}}, \alpha(\mathcal{A}_{I_k})) = \eta(\mathcal{A}_{c_{2k-1}}, \mathcal{L}_k)$。现在对 $\mathcal{A}_{O_k} = \mathcal{A}_{c_{2k-1}} \otimes \mathcal{A}_{c_{2k}} = \mathcal{R}_{k-1} \otimes \mathcal{L}_k$ 套用 4.1 节的**换位子对偶恒等式**，立刻有

$$\frac{\eta\bigl(\alpha(\mathcal{A}_{I_{k-1}}),\, \mathcal{A}_{I_k}\bigr)}{\eta\bigl(\mathcal{A}_{I_{k-1}},\, \alpha(\mathcal{A}_{I_k})\bigr)} = \frac{\eta(\mathcal{R}_{k-1},\, \mathcal{A}_{c_{2k}})}{\eta(\mathcal{A}_{c_{2k-1}},\, \mathcal{L}_k)} = \frac{r_{k-1}}{d_{2k-1}} = \frac{d_{2k}}{l_k}!$$

此外，当各块维数相等（均匀链 $d_{2k} = d_{2k+1}$）时，把 $\frac{r_k}{d_{2k+1}} = \frac{d_{2k}}{l_k}$ 两式相乘取对数，还得到简洁的对称形式：

$$\operatorname{ind}(\alpha) = \frac{1}{2}\ln\frac{r_k}{l_k} = \frac{1}{2}\ln\frac{\eta\bigl(\alpha(\mathcal{A}_{I_k}),\, \mathcal{A}_{O_{k+1}}\bigr)}{\eta\bigl(\alpha(\mathcal{A}_{I_k}),\, \mathcal{A}_{O_k}\bigr)} \qquad (\text{当 } d_{2k} = d_{2k+1}).$$

（注意这个因子 $1/2$：因为每个双块在均匀链上跨切口向右流动时，右边重合维度放大 $e^{\operatorname{ind}}$ 倍、左边同时缩小 $e^{-\operatorname{ind}}$ 倍，故比值 $r_k/l_k$ 是 $e^{2\operatorname{ind}(\alpha)}$。）

### 4.3 完整证明 GNVW 指标的核心性质

借助上面的精确公式，GNVW 指标的所有基本性质都可以干净利落地一次性证明。

**性质 (a) 切口无关性（信息流守恒）与有理性**：由 $l_k r_k = d_{2k} d_{2k+1}$ 与 $r_k l_{k+1} = d_{2k+1} d_{2k+2}$ 交替相除，得

$$\frac{r_k}{d_{2k+1}} = \frac{d_{2k}}{l_k} \qquad \text{且} \qquad \frac{r_k}{d_{2k+1}} = \frac{d_{2k+2}}{l_{k+1}} = \frac{r_{k+1}}{d_{2k+3}}.$$

于是对所有 $k \in \mathbb{Z}$，指标 $\operatorname{ind}(\alpha)$ **严格不依赖于切口位置 $k$**！这就是一维晶格上的**信息流守恒定律**：向左/向右流过任意切口的净量子信息通量在整条链上是常数。进一步，因为 $\eta(\alpha(\mathcal{A}_{I_{k-1}}), \mathcal{A}_{I_k}) / \eta(\mathcal{A}_{I_{k-1}}, \alpha(\mathcal{A}_{I_k}))$ 在将 $I_{k-1}, I_k$ 宽度继续增大时不变，指标也与粗粒化块的选取无关。而且 $r_k, d_{2k+1} \in \mathbb{Z}_{\gt 0}$ 直接保证了

$$e^{\operatorname{ind}(\alpha)} = \frac{r_k}{d_{2k+1}} \in \mathbb{Q}_{\gt 0}^\times.$$

**性质 (b) 平移与叠层上的显式计算**：

- 恒等映射 $\mathrm{id}$：显然 $\mathcal{L}_k = \mathcal{A}_{c_{2k}}$、$\mathcal{R}_k = \mathcal{A}_{c_{2k+1}}$，故 $r_k = d_{2k+1}$，$\operatorname{ind}(\mathrm{id}) = \ln 1 = 0$。
- 均匀 $d$ 维链上的右平移 $T_d$（$R=1$，取单格为单块 $c_m = \{m\}$，$d_m = d$）：此时 $I_k = \{2k, 2k+1\}$，$O_{k+1} = \{2k+1, 2k+2\}$，故 $T_d(\mathcal{A}_{I_k}) = \mathcal{A}_{\{2k+1, 2k+2\}} = \mathcal{A}_{O_{k+1}}$！因此 $\mathcal{L}_k = \mathbb{C}\mathbf{1}$（$l_k = 1$），$\mathcal{R}_k = \mathcal{A}_{O_{k+1}}$（$r_k = d^2$），立即算出

$$\operatorname{ind}(T_d) = \ln \frac{d^2}{d} = \ln d, \qquad \operatorname{ind}(T_d^{-1}) = \ln \frac{1}{d} = -\ln d.$$

- 张量叠层可加性：若 $\alpha$ 作用在链 $1$ 上、$\beta$ 作用在链 $2$ 上，则支持代数与块维数都逐块相乘（$r_k^{(\alpha\otimes\beta)} = r_k^{(\alpha)} r_k^{(\beta)}$，$d_{2k+1}^{(1\otimes 2)} = d_{2k+1}^{(1)} d_{2k+1}^{(2)}$），故

$$\operatorname{ind}(\alpha \otimes \beta) = \operatorname{ind}(\alpha) + \operatorname{ind}(\beta).$$

特别地，对于 $d_1$ 维右移与 $d_2$ 维左移的叠层 $T_{d_1} \otimes T_{d_2}^{-1}$，有

$$\operatorname{ind}\bigl(T_{d_1} \otimes T_{d_2}^{-1}\bigr) = \ln d_1 - \ln d_2 = \ln \frac{d_1}{d_2}.$$

**性质 (c) 在乘以任意 FDQC 下不变**：只需验证单层电路 $\gamma = \bigotimes_{b \in \mathcal{P}} \operatorname{Ad}_{u_b}$（门直径 $\le r$）左乘或右乘时不改变指标。因为 $\mathcal{P}$ 中相邻门之间总存在间隙，只要把粗粒化单块 $c_m$ 的宽度选得足够大（$\ge \max(R_\alpha, r)$），并使输出双块 $O_k$ 的边界全部落在 $\gamma$ 的门间隙里，就有 $\gamma = \bigotimes_k \operatorname{Ad}_{W_k}$（$W_k \in \mathcal{U}(\mathcal{A}_{O_k})$）。于是 $(\gamma \circ \alpha)(\mathcal{A}_{I_k}) = (W_k \mathcal{L}_k W_k^\dagger) \otimes (W_{k+1} \mathcal{R}_k W_{k+1}^\dagger)$，新支持代数与原支持代数幺正共轭，维数 $r_k, l_k$ 毫发无损，故 $\operatorname{ind}(\gamma \circ \alpha) = \operatorname{ind}(\alpha)$。同理，使输入双块 $I_k$ 的边界落在 $\gamma$ 的门间隙里，则 $\gamma(\mathcal{A}_{I_k}) = \mathcal{A}_{I_k}$，立得 $\operatorname{ind}(\alpha \circ \gamma) = \operatorname{ind}(\alpha)$。对深度 $D$ 归纳即得：对任意 $\mathcal{W} \in \mathrm{FDQC}$，

$$\operatorname{ind}(\mathcal{W} \circ \alpha) = \operatorname{ind}(\alpha \circ \mathcal{W}) = \operatorname{ind}(\alpha), \qquad \operatorname{ind}(\mathcal{W}) = 0.$$

由此立刻严格证明：**因为 $\operatorname{ind}(T_d) = \ln d \neq 0$（$d \ge 2$），一维格点平移 $T_d$ 绝对不能表示为任何 FDQC！**

**性质 (d) 复合可加性**：利用 3.2 节的叠层交换引理 $\beta \otimes \beta^{-1} \in \mathrm{FDQC}$ 以及刚刚证明的叠层可加性与 FDQC 不变性，只需三行即可证明：

$$\operatorname{ind}(\alpha \circ \beta) = \operatorname{ind}\bigl((\alpha \circ \beta) \otimes \mathrm{id}\bigr) = \operatorname{ind}\bigl((\alpha \otimes \beta) \circ (\beta \otimes \beta^{-1})\bigr) = \operatorname{ind}(\alpha \otimes \beta) = \operatorname{ind}(\alpha) + \operatorname{ind}(\beta).$$

其中第一个等号用到了 $\operatorname{ind}(\mathrm{id}) = 0$，第二个等号验证两槽可知 $(\alpha \otimes \beta) \circ (\beta \otimes \beta^{-1}) = (\alpha \circ \beta) \otimes \mathrm{id}$，第三个等号用到了 $\beta \otimes \beta^{-1} \in \mathrm{FDQC}$ 下的右乘不变性！

### 4.4 GNVW 完备性定理与 Margolus 两层分解

性质 (c) 告诉我们 $\mathrm{FDQC} \subseteq \ker(\operatorname{ind})$。GNVW 定理最精彩的部分在于反方向也完全成立：**指标为零就足以保证它是一个有限深度量子电路！**

**定理 3（GNVW 完备性定理）**：一维 QCA $\alpha$ 是有限深度量子电路，当且仅当其 GNVW 指标为零：

$$\operatorname{ind}(\alpha) = 0 \iff \alpha \in \mathrm{FDQC}.$$

**证明（Margolus 两层电路显式构造）**：必要性已证，下证充分性。设 $\operatorname{ind}(\alpha) = 0$，则由指标定义，对所有 $k \in \mathbb{Z}$ 成立维数精确匹配：

$$r_k = d_{2k+1}, \qquad l_k = d_{2k}.$$

回到输出双块 $\mathcal{A}_{O_k}$ 的两种全矩阵代数张量分解：

$$\mathcal{A}_{O_k} = \mathcal{R}_{k-1} \otimes \mathcal{L}_k = \mathcal{A}_{c_{2k-1}} \otimes \mathcal{A}_{c_{2k}}.$$

由于 $\dim \mathcal{R}_{k-1} = r_{k-1}^2 = d_{2k-1}^2 = \dim \mathcal{A}_{c_{2k-1}}$ 且 $\dim \mathcal{L}_k = l_k^2 = d_{2k}^2 = \dim \mathcal{A}_{c_{2k}}$，这两个张量分解的因子维数**完全匹配**！在线性代数中，同一全矩阵代数的任意两个因子维数匹配的张量分解必由一个局域幺正算符相连：对每个 $k \in \mathbb{Z}$，存在 $V_k \in \mathcal{U}(\mathcal{H}[O_k])$ 使得

$$V_k\, \mathcal{R}_{k-1}\, V_k^\dagger = \mathcal{A}_{c_{2k-1}}, \qquad V_k\, \mathcal{L}_k\, V_k^\dagger = \mathcal{A}_{c_{2k}}.$$

令 $\mathcal{V} := \bigotimes_{k \in \mathbb{Z}} \operatorname{Ad}_{V_k}$。由于各个输出双块 $O_k$ 两两不相交且直径有界（为 $2R$），$\mathcal{V}$ 是一个**深度为 $1$** 的局域量子电路！现在检验复合映射 $\mathcal{V} \circ \alpha$ 在每个输入双块 $\mathcal{A}_{I_k}$ 上的像：

$$(\mathcal{V} \circ \alpha)(\mathcal{A}_{I_k}) = \mathcal{V}\bigl(\mathcal{L}_k \otimes \mathcal{R}_k\bigr) = \bigl(V_k \mathcal{L}_k V_k^\dagger\bigr) \otimes \bigl(V_{k+1} \mathcal{R}_k V_{k+1}^\dagger\bigr) = \mathcal{A}_{c_{2k}} \otimes \mathcal{A}_{c_{2k+1}} = \mathcal{A}_{I_k}!$$

奇迹发生了：经过一层局域幺正 $\mathcal{V}$ 的“对齐”之后，$\mathcal{V} \circ \alpha$ 把每一个输入双块 $\mathcal{A}_{I_k}$ **精确映回自身**！因为有限维全矩阵代数 $\mathcal{A}_{I_k}$ 的任意 $^*$-自同构都是内自同构，故对每个 $k$ 存在局域幺正算符 $U_k \in \mathcal{U}(\mathcal{H}[I_k])$，使得 $\mathcal{V} \circ \alpha = \bigotimes_{k \in \mathbb{Z}} \operatorname{Ad}_{U_k} =: \mathcal{U}$，这又是一个**深度为 $1$** 的局域量子电路！两式合并即得显式的**深度 2 Margolus 电路分解**：

$$\alpha = \mathcal{V}^{-1} \circ \mathcal{U} = \left(\bigotimes_{k \in \mathbb{Z}} \operatorname{Ad}_{V_k^\dagger}\right) \circ \left(\bigotimes_{k \in \mathbb{Z}} \operatorname{Ad}_{U_k}\right) \in \mathrm{FDQC}.$$

证毕。

### 4.5 一维 QCA 分类群 $Q_1 \cong \mathbb{Q}_{\gt 0}^\times \cong \bigoplus_p \mathbb{Z}\ln p$

将上述全部结果汇总，立即得到一维 QCA 的完整分类：

- **固定局域维数 $d$ 的均匀链**：由于任意单块维数 $d_m$ 均为 $d$ 的幂次，而 $r_k$ 整除 $d_{2k} d_{2k+1}$，$r_k$ 只能包含 $d$ 的素因子。因此固定维数链上 $\operatorname{ind}$ 的像为 $\bigoplus_{p \mid d} \mathbb{Z}\ln p$。特别地，在量子比特链（$d = 2$）上，$\mathrm{QCA}/\mathrm{FDQC} \cong \mathbb{Z}\ln 2 \cong \mathbb{Z}$，由单格右移 $T_2$ 生成；而在 $d = 6 = 2 \times 3$ 维链上，$\mathrm{QCA}/\mathrm{FDQC} \cong \mathbb{Z}\ln 2 \oplus \mathbb{Z}\ln 3 \cong \mathbb{Z}^2$，由 $T_2 \otimes \mathrm{id}_3$ 与 $\mathrm{id}_2 \otimes T_3$ 独立生成！
- **允许任意有限维辅助自由度（稳定等价）**：当允许在格点上张量乘以任意有限维辅助空间时，对任意正有理数 $p/q \in \mathbb{Q}_{\gt 0}^\times$，平移叠层 $T_p \otimes T_q^{-1}$ 实现指标 $\ln(p/q)$，故指数映射 $e^{\operatorname{ind}}$ 给出群同构：

$$Q_1 \xrightarrow[\;\cong\;]{\;e^{\operatorname{ind}}\;} (\mathbb{Q}_{\gt 0}^\times, \cdot) \xrightarrow[\;\cong\;]{\;\ln\;} \bigoplus_{p\text{ 素数}} \mathbb{Z} \ln p.$$

这里第二个同构正是算术基本定理（每个正有理数唯一分解为 $\prod_p p^{n_p}$，其中仅有有限个整数 $n_p \neq 0$）。

请特别留意这个群的代数结构：**$Q_1$ 是一个无限秩（无限生成）的无挠自由阿贝尔群**，每个素数 $p = 2, 3, 5, 7, \dots$ 对应一个独立的 $\mathbb{Z}$ 生成元！这一点在现代多体对称性分类中有着出人意料的深远后果：例如，在研究二维晶格上 $\mathbb{Z}_2$ 对称性的格点反常（见[论文导读第 05 篇](../../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)对 `arXiv:2607.06279` 的分析）时，上同调群 $H^2(\mathbb{Z}_2, Q_1) \cong Q_1 / 2 Q_1 \cong \bigoplus_{p\text{ 素数}} \mathbb{Z}_2$ 同样是**无限群**——它预示着即使对于最简单的 $\mathbb{Z}_2$ 对称性，二维格点上也存在无穷多种超越传统群上同调 $H^4(\mathbb{Z}_2, U(1))$ 的“素数平移反常”！

---

## 5. 稳定等价（加 Ancillas）与高维 QCA 分类群 $Q_m$

### 5.1 为什么必须引入中性辅助自由度（Ancillas）？

在 4.5 节我们已经尝到了引入辅助自由度的甜头。从数学和物理两方面看，**稳定等价**（stable equivalence）都是定义高维 QCA 分类群 $Q_m$ 不可或缺的基石：

**定义（稳定等价）**：设 $\alpha$ 与 $\beta$ 分别是 $m$ 维格点系统 $\mathcal{H}$ 与 $\mathcal{H}'$ 上的 QCA。称 $\alpha$ 与 $\beta$ **稳定等价**（记作 $\alpha \sim \beta$），如果存在中性辅助格点希尔伯特空间 $\mathcal{E}, \mathcal{E}'$（每个格点上为有限维局部空间，其上作用平凡自同构 $\mathrm{id}$）使得 $\mathcal{H} \otimes \mathcal{E} \cong \mathcal{H}' \otimes \mathcal{E}'$，且存在一个 FDQC $\mathcal{W}$ 满足

$$\alpha \otimes \mathrm{id}_{\mathcal{E}} = \mathcal{W} \circ \bigl(\beta \otimes \mathrm{id}_{\mathcal{E}'}\bigr).$$

引入中性辅助自由度带来三个决定性好处：

**1. 消除微观格点维数的偶发约束**：在凝聚态物相分类中，往每个晶胞添几个处于平庸直积态的惰性内层电子或辅助比特（ancillas），不应改变系统的拓扑相或演化类。没有辅助自由度时，量子比特链（$d=2$）只能看到 $\mathbb{Z}\ln 2$，看不到 $T_3$；加入 ancillas 后，才能统一谈论与微观局域维数无关的普适群 $Q_m$。

**2. 使空间叠层 $\otimes$ 成为真正的阿贝尔群运算**：对于固定希尔伯特空间 $\mathcal{H}$，叠层 $\alpha \otimes \beta$ 会把空间维数从 $d$ 变成 $d^2$，不再封闭在原空间内。但在稳定等价类集合上，叠层 $[\alpha] + [\beta] := [\alpha \otimes \beta]$ 良定义、满足结合律，且由同格点 SWAP（深度 $1$ FDQC）满足交换律 $[\alpha \otimes \beta] = [\beta \otimes \alpha]$，恒等元为 $[\mathrm{id}]$，并且由定理 2（$\alpha \otimes \alpha^{-1} \in \mathrm{FDQC}$）保证**每个元素都有精确的逆元** $[\alpha]^{-1} = [\alpha^{-1}]$！

**3. 统一复合与叠层**：如 3.2 节推论所示，只要允许叠放拷贝，同一空间上两个 QCA 的复合与叠层处于同一稳定等价类：$[\alpha \circ \beta] = [\alpha \otimes \beta]$。

### 5.2 各维 QCA 分类群 $Q_m$ 全景

在定义 $m \ge 2$ 维的**本征** QCA 分类群 $Q_m$ 时，需要注意扣除由低维平移平凡堆叠出来的操作（例如在二维晶格 $\mathbb{Z}^2$ 上把每一行沿 $x$ 方向做一维平移 $T_d$，它本质上是把一维 $Q_1$ 沿垂直方向密集堆叠的刚性平移，在胞腔复形上已经由一维 $Q_1$-流记账）。更严格地说，在现代拓扑分类中，$Q_m$ 定义为 $\mathbb{R}^m$ 上模掉 FDQC 与低维平移（对 $m \ge 2$）的稳定等价群；在同伦论中，它们构成一个 $\Omega$-谱的同伦群，并且自然向下延伸到 $m = 0$ 与 $m = -1$。

下表总结了目前已知的从 $m = -1$ 到 $m = 3$ 维玻色格点 QCA 分类群 $Q_m$ 的全景（无额外对称性要求）：

| 维度 $m$ | 分类群 $Q_m$ | 典型代表元与核心定理 | 物理意义 |
|---|---|---|---|
| $m = -1$ | $U(1) \cong \mathbb{R}/\mathbb{Z}$ | 全局相位因子 $e^{i\theta}$ | 幺正算符作用在波函数上的相位模糊度（0 维态的全局相位） |
| $m = 0$ | $0$（平凡群） | 有限维单点空间上的任意幺正门 | 0 维点上任何幺正算符本身就是深度 $1$ 的局域门，无非平凡 QCA |
| $m = 1$ | $\mathbb{Q}_{\gt 0}^\times \cong \bigoplus_{p\text{ 素数}} \mathbb{Z}\ln p$ | 一维平移叠层 $T_p \otimes T_q^{-1}$；**GNVW 定理（2012）** | 跨切口的净量子信息流，无挠无限生成阿贝尔群 |
| $m = 2$ | $0$（模掉二维平移） | 所有二维 QCA 均可拆为 FDQC 乘平移；**Freedman–Hastings 定理（2020）** | 二维格点上不存在超越一维平移的本征二维非平凡 QCA |
| $m = 3$ | $Q_3 \neq 0$（含无穷多挠元） | **Haah–Fidkowski–Hastings 三费米子 Clifford QCA** $\alpha_{3F}$（阶为 $2$）及素数 $p$ 推广 | 将三维 Walker–Wang 体解缠并在二维边界泵浦出反常二维拓扑序（如三费米子态） |

下面对高维（$m = 2$ 与 $m = 3$）这两个极具启发性的结果做进一步物理剖析：

**1. 为什么 $Q_2 = 0$（Freedman–Hastings, 2020）？** 在二维晶格 $\mathbb{Z}^2$ 上，除了沿 $x$ 或 $y$ 方向的刚性平移外，难道不能构造某种“旋转”或“手征泵浦”的非平凡二维 QCA 吗？Freedman 与 Hastings（2020）利用二维曲面上的拓扑约化与一维 GNVW 指标证明：对任意二维格点 QCA $\alpha$，若沿各个方向的净一维平移流为零（或者将整体平移因子分离后），则它在添加有限维辅助自由度后**必定可以写成二维 FDQC**！换句话说，不存在本征的二维非平凡玻色 QCA。

从体-边对应的角度看，这一结果也有清晰的物理印证：一个非平凡的 $m$ 维 QCA 如果被截断到带边界的区域，会在 $(m-1)$ 维边界上留下某种不能被 $(m-1)$ 维局域对易投影哈密顿量单独实现的“边界反常”。当 $m = 2$ 时，边界是一维的；而一维无对称性玻色格点系统根本没有内禀拓扑序（所有一维有能隙玻色相都是平庸直积态）。至于二维 $E_8$ 手征态那样具有手征中心荷 $c_- = 8$ 的可逆相，其边界一维共形场论虽然手征反常，但 $E_8$ 态不能由任何严格局域的对易投影哈密顿量或严格光锥 QCA 从直积态制备。于是 $Q_2 = 0$ 与“一维无内禀拓扑序”彼此呼应。

**2. 为什么 $Q_3 \neq 0$（Haah–Fidkowski–Hastings, 2018/2023）？** 到了三维（$m = 3$），边界是二维的——而二维恰恰是**任意子与内禀拓扑序**大放异彩的舞台（[第 12 章补充材料](12s-topological-order.md)）！Haah、Fidkowski 与 Hastings（2018）敏锐地抓住了三维 **Walker–Wang 模型**的奇特性质，构造出第一个严格非平凡的三维 Clifford QCA $\alpha_{3F}$：

- 考察二维**三费米子（3-fermion, 3F）拓扑序**，它有四个阿贝尔任意子 $\{1, f_1, f_2, f_3\}$，满足 $\mathbb{Z}_2 \times \mathbb{Z}_2$ 融合律（$f_1 \times f_2 = f_3$，$f_i^2 = 1$），且三个非平凡任意子**全都是费米子**（拓扑自旋 $\theta_{f_i} = -1$），彼此之间互为半子（互编织相位 $-1$）。由 Gauss–Milgram 和公式算出其手征中心荷 $c_- = 4 \pmod 8$，非零的手征中心荷（或更严格地说，在模张量范畴 Witt 群中的非平凡性）决定了 3F 拓扑序**不可能**由任何严格二维的对易投影哈密顿量（特别是泡利稳定子哈密顿量）实现。
- 然而，把 3F 任意子数据喂给三维 **Walker–Wang 构造**，却能写出一个三维立方格子上的**泡利稳定子哈密顿量** $H_{\mathrm{WW}}^{3F}$：它在无边界的三维闭流形（如 $T^3$）上具有**唯一基态、无任何体任意子激发**（体拓扑序完全平庸！），而在有二维边界的三维空间中，它的二维表面精确承载了手征反常的 3F 拓扑序！
- Haah–Fidkowski–Hastings 显式构造了一个三维 Clifford QCA $\alpha_{3F}$（将单格泡利算符映为有限邻域内的泡利串乘积），它把三维平凡直积态的稳定子哈密顿量 $H_0 = -\sum_i Z_i$ 精确映射为三维三费米子 Walker–Wang 哈密顿量：

$$\alpha_{3F}(H_0) = H_{\mathrm{WW}}^{3F} \quad (\text{在无边界三维体内部}).$$

- **反证法说明 $\alpha_{3F} \notin \mathrm{FDQC}$**：假设 $\alpha_{3F}$ 可以写成三维 FDQC $W$。那么在带二维边界的半空间上，我们可以简单地把 $W$ 截断为只保留半空间内的局域门 $W_{\mathrm{trunc}}$，并用它作用在半空间的平凡稳定子哈密顿量上，从而得到一个在边界层附近修正的、全局仍然是泡利稳定子（对易投影）的哈密顿量，其表面仍承载 3F 拓扑序，且体内部可以通过 $W_{\mathrm{trunc}}^\dagger$ 完全解耦成一个严格二维的对易投影哈密顿量——这就与“3F 拓扑序不能由任何严格二维对易投影/稳定子哈密顿量实现”的禁行定理发生矛盾！
- **阶为 $2$ 的挠结构**：把两份 3F 拓扑序叠放（$3F \boxtimes 3F$），其手征中心荷 $c_- = 4 + 4 \equiv 0 \pmod 8$，且在 Witt 群中与双份 toric code 等价（允许有能隙边界与严格二维稳定子实现）。相应地，Haah–Fidkowski–Hastings 证明 $\alpha_{3F} \otimes \alpha_{3F} \in \mathrm{FDQC}$，即 $[\alpha_{3F}]$ 在 $Q_3$ 中生成至少一个 $\mathbb{Z}_2$ 子群！随后 Haah（2021）将此构造推广到了任意奇素数 $p$ 维量子位，对应 $\mathbb{Z}_p$ 类的二维手征阿贝尔拓扑序与三维 Walker–Wang 模型，表明 $Q_3$ 至少包含与二维阿贝尔模张量范畴 Witt 群对应的无穷多挠元（至于 $Q_3$ 是否完全等于 Witt 群，目前仍是凝聚态数学物理的前沿开放问题）。

需要顺带指出，QCA 分类群 $Q_m$ 与**无对称性可逆拓扑相**的分类存在精细差别：在玻色系统中，一维 $Q_1 \cong \mathbb{Q}_{\gt 0}^\times$ 非平凡，但并不存在非平凡的零温一维玻色可逆相；二维 $Q_2 = 0$，但存在连续哈密顿量实现的二维 $E_8$ 手征可逆相。这种差别恰恰源于 QCA 要求**严格截断的光锥（离散步进演化）**，它直接锁定的是**格点代数层面**的局域性结构。

### 5.3 QCA 作为“守恒信息流”与高维对称性分类的桥接

最后，我们来揭示本章为何是理解[第 15 章 SPT 与格点反常](15-spt-group-cohomology-lattice-anomalies.md)、[第 16 章 广义对称性与任意维分类](16-generalized-symmetries-statistics-classification.md)以及 Hanyu Xue 分类定理（[论文导读第 05 篇](../../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)）的直接物理与数学地基。

回顾 4.3 节我们证明的第一条性质：对一维链上的任意 QCA $\alpha$，每个切口（对偶 $0$-胞腔）上定义的 GNVW 指标满足切口无关性：

$$\operatorname{ind}_{k+1}(\alpha) - \operatorname{ind}_k(\alpha) = 0.$$

把这一观点推广到任意 $d$ 维晶格（及其对偶胞腔复形）上：想象在 $d$ 维空间中有一张由一维曲线（$1$-骨架上的边 $e$）组成的网络，每条边 $e$ 上放置了一个一维 QCA $\alpha_e$，带有一个信息通量 $j(e) := \operatorname{ind}(\alpha_e) \in Q_1$。如果这些一维 QCA 共同拼成一个全局良定义的局域自同构，那么在任意网络节点（顶点 $v$）处，**流入该顶点的量子信息总维数必须等于流出的总维数**——否则在顶点 $v$ 的有限维局域空间里信息会凭空创生或湮灭，违背幺正性！写成胞腔复形上的边缘算子方程，就是**无散度守恒流条件**：

$$(\partial j)(v) = \sum_{e \ni v} \epsilon_{v, e}\, j(e) = 0 \in Q_1 \qquad (\text{即 } \partial j = 0).$$

类似的局域守恒定律对任意 $m$ 维子流形（$m$-胞腔）上的 $m$ 维 QCA 同样成立：如果若干 $m$ 维 QCA 沿一个 $(m-1)$ 维交界汇合，并且整体构成一个无反常的局域算符，那么它们在分类群 $Q_m$ 中的指标之和必须为零！

现在看看**对称性截断**如何自动把 $Q_m$ 召唤出来！设一个 $d$ 维空间格点系统具有一个由有限群 $G$ 标记的局域对称性：每个群元 $g \in G$ 对应一个保持局域性的幺正算符（即一个 $d$ 维 QCA）$U_g$，在无边界全局空间上满足群乘法 $U_g U_h = U_{gh}$。为了探测该对称性的拓扑阻碍（'t Hooft 反常或格点反常），我们把对称算符**截断**（restrict / truncate）到一个带边界的 $d$ 维空间区域 $M$ 上，记为 $U_g\rvert_M$：在 $M$ 的体内部深处它与 $U_g$ 完全一致，在 $M$ 外部深处它等于恒等算符，唯有在 $(d-1)$ 维边界 $\partial M$ 的有限宽度邻域内存在截断选择的自由度。

现在在区域 $M$ 上检验截断算符的群乘法！定义偏差算符

$$W_{g, h} := \bigl(U_g\rvert_M\bigr)\,\bigl(U_h\rvert_M\bigr)\,\bigl(U_{gh}\rvert_M\bigr)^{-1}.$$

- 在 $M$ 内部深处，$U_g U_h U_{gh}^{-1} = \mathbf{1}$；在 $M$ 外部深处，它也等于 $\mathbf{1}$。
- 因此，$W_{g, h}$ **严格支撑在 $(d-1)$ 维边界 $\partial M$ 的有限厚度邻域内**，并且作为三个 QCA 的乘积，它自身就是一个 **$(d-1)$ 维 QCA**！

沿着维度逐级截断（把 $M$ 切开成更低维的胞腔交界：区域 $\to$ 边界 $\to$ 棱 $\to$ 顶点），就会触发一条完整的**上同调下降链**（cohomological descent）：

**1. $d = 1$ 维空间（$1+1$ 维时空）**：
- $g \in G$ 本身就可以是一个非平凡的一维 QCA（如平移对称性），给出 $H^1(BG, Q_1) = \operatorname{Hom}(G, Q_1)$。
- 若 $U_g$ 本身是 FDQC，将其截断到一维区间 $M = [a, b]$ 上，边界 $\partial M = \{a, b\}$ 是 $0$ 维点（$m = 0$）。此时 $W_{g, h}$ 是两个端点上的 $0$ 维局域幺正算符，因为 $Q_0 = 0$，它可以在局域门层面被吸收，但吸收后三元结合律 $W_{g,h} W_{gh,k}$ 与 $U_g W_{h,k} U_g^{-1} W_{g,hk}$ 之间会留下一个无法消除的 **$-1$ 维相位** $\omega(g, h, k) \in U(1) = Q_{-1}$！这正是著名的 $1+1$ 维 't Hooft 反常分类群 $H^3(BG, U(1)) = H^{1+1-(-1)}(BG, Q_{-1})$（将在[第 15 章](15-spt-group-cohomology-lattice-anomalies.md)完整推导）。

**2. $d = 2$ 维空间（$2+1$ 维时空）**：
- 截断到二维圆盘 $M$ 上时，边界 $\partial M \cong S^1$ 是**一维圆环**（$m = 1$）！于是乘法偏差 $W_{g, h}$ 是一个**一维 QCA**，它的 GNVW 指标 $\operatorname{ind}(W_{g, h}) \in Q_1$ 满足 $2$-上循环条件，给出超越传统群上同调的新反常类

$$H^2(BG, Q_1) = H^{2+1-1}(BG, Q_1).$$

当 $G = \mathbb{Z}_2$ 时，$H^2(\mathbb{Z}_2, Q_1) \cong Q_1 / 2 Q_1 \cong \bigoplus_{p\text{ 素数}} \mathbb{Z}_2$：其物理含义是一个二维 $\mathbb{Z}_2$ 对称性，虽然体内部满足 $U^2 = \mathbf{1}$，但截断到二维区域的圆环边界上时，$(U\rvert_M)^2$ 在边界上遗留下一个一维平移 $T_p$（无法通过修改边界局域门消去，因为修改边界会改变 $2\operatorname{ind} \in 2 Q_1$）！
- 当 $H^2(BG, Q_1)$ 阻碍消失时，继续截断到边界上的 $0$ 维角点，由 $Q_0 = 0$ 跳过一层，最终落到 $-1$ 维相位 $Q_{-1} = U(1)$，给出传统的 $2+1$ 维 't Hooft 反常群 $H^4(BG, U(1)) = H^{2+1-(-1)}(BG, Q_{-1})$。

**3. 一般 $d$ 维空间与 $q$-形式对称性**：推广到作用于余维数 $(q-1)$ 子流形的有限阿贝尔群高阶形式对称性（分类空间为 Eilenberg–MacLane 空间 $K(G, q)$；普通 $0$-形式对称性对应 $q = 1$、$K(G, 1) = BG$），把对称算符层层截断到 $m$ 维胞腔上时，体内部相消后留在 $m$ 维子流形上的正是 $Q_m$ 值的守恒信息流（满足 $\partial j = 0$），其拓扑阻碍自然由上同调群

$$H^{d+1-m}\bigl(K(G, q),\, Q_m\bigr)$$

刻画（例如在 $d = 3$ 维空间，$m = 3$ 对应 $H^1(BG, Q_3)$，允许 $\mathbb{Z}_2$ 对称性直接由三维三费米子 QCA $\alpha_{3F}$ 实现；$m = 1$ 对应 $H^3(BG, Q_1)$；$m = -1$ 对应 $H^5(BG, U(1))$）。

在 `arXiv:2607.06279`（[论文导读第 05 篇](../../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)）中，Hanyu Xue 通过**规范-时间对偶**（gauge-time duality）把整个 $(d+1)$ 维时空上的有限对称性分类精确归约到了这些以 $Q_m$ 为系数的上同调群（及其谱序列）。至此，我们从最朴素的“格点量子门电路”出发，一路走通了现代格点反常理论最核心的代数引擎。

---

## 小结

1. **FDQC 与短程纠缠**：FDQC 是常数深度 $D$、常数门直径 $r$ 的互不相交局域幺正门乘积，具有严格光锥 $W \mathcal{A}[D] W^\dagger \subseteq \mathcal{A}[D^{+Dr}]$，严格定义了短程纠缠态（SRE）并作为 Lieb–Robinson 准绝热演化的代数骨架。
2. **QCA 的群结构**：QCA 是满足严格光锥条件 $\alpha(\mathcal{A}_x) \subseteq \mathcal{A}[B_R(x)]$ 的准局域代数 $^*$-自同构，其逆具有相同传播半径。利用“对易局域幺正 + 图染色”，证明了 $\mathrm{FDQC} \trianglelefteq \mathrm{QCA}$ 且 $\alpha \otimes \alpha^{-1} \in \mathrm{FDQC}$，从而稳定等价下的商群是阿贝尔群。
3. **一维 GNVW 指标定理**：利用子代数重叠维度 $\eta(\mathcal{A}, \mathcal{B}) = \sqrt{d_{\mathcal{A}} d_{\mathcal{B}}}\sqrt{\sum_{i,j}\lvert \tau(e_i^\dagger f_j)\rvert^2}$ 与 Margolus 双块支持代数分解 $\alpha(\mathcal{A}_{I_k}) = \mathcal{L}_k \otimes \mathcal{R}_k$、$\mathcal{A}_{O_{k+1}} = \mathcal{R}_k \otimes \mathcal{L}_{k+1}$，定义了切口无关、在 FDQC 下不变且对复合/叠层可加的 GNVW 指标 $\operatorname{ind}(\alpha) = \ln(r_k/d_{2k+1})$。完备性定理证明 $\operatorname{ind}(\alpha) = 0 \iff \alpha \in \mathrm{FDQC}$（Margolus 深度 2 构造），给出稳定分类群 $Q_1 \cong \mathbb{Q}_{\gt 0}^\times \cong \bigoplus_{p\text{ 素数}} \mathbb{Z}\ln p$。
4. **稳定等价与高维 $Q_m$**：引入中性辅助自由度使叠层成为阿贝尔群运算；各维分类群满足 $Q_{-1} = U(1)$、$Q_0 = 0$、$Q_1 \cong \mathbb{Q}_{\gt 0}^\times$、$Q_2 = 0$（Freedman–Hastings）、$Q_3 \neq 0$（Haah–Fidkowski–Hastings 三费米子 QCA）。
5. **守恒信息流与对称性反常**：高维格点上的 QCA 在对偶胞腔复形上满足无散度守恒条件 $\partial j = 0$；对称算符的逐级截断将其反常与分类精确映射到以 $Q_m$ 为系数的上同调群 $H^{d+1-m}(K(G, q), Q_m)$。

---

## 自检问题

### 1. 叠层逆元 $\alpha \otimes \alpha^{-1} \in \mathrm{FDQC}$ 的显式电路与商群阿贝尔性

设 $\alpha$ 是 $d$ 维立方晶格 $\mathbb{Z}^d$ 上传播半径为 $R$ 的任意 QCA。
(1) 写出利用同格点交换层 $\mathcal{S} = \bigotimes_{x \in \mathbb{Z}^d} \operatorname{Ad}_{\mathrm{SWAP}_x}$ 将 $\alpha \otimes \alpha^{-1}$ 化为有限深度量子电路的显式分解，并估计该电路的深度上界（用 $R$ 与 $d$ 表示）与门直径上界；
(2) 由此严格证明：在添加一份副本辅助系统后，任意两个 QCA 的换位子满足 $[\alpha, \beta] \otimes \mathrm{id} \in \mathrm{FDQC}$，因而稳定等价下的商群是阿贝尔群。

<details markdown="1"><summary>点击显示答案</summary>

**(1) 显式有限深度分解与深度估计**：

在双层系统 $\mathcal{H} \otimes \mathcal{H}$ 上，记 $\mathcal{S} := \bigotimes_{x \in \mathbb{Z}^d} \operatorname{Ad}_{\mathrm{SWAP}_x}$，其中 $\mathrm{SWAP}_x$ 仅作用在格点 $x$ 的两层局域空间 $\mathcal{H}_x^{(1)} \otimes \mathcal{H}_x^{(2)}$ 上。显然 $\mathcal{S}^2 = \mathrm{id}$，且对任意一层上的算符 $O^{(1)}$ 与二层上的算符 $O^{(2)}$，有 $\mathcal{S}(O^{(1)} \otimes O^{(2)}) = O^{(2)} \otimes O^{(1)}$。由此可得

$$\mathcal{S} \circ (\alpha^{-1} \otimes \mathrm{id}) \circ \mathcal{S} = \mathrm{id} \otimes \alpha^{-1}.$$

两边左乘 $\alpha \otimes \mathrm{id}$，得

$$\alpha \otimes \alpha^{-1} = (\alpha \otimes \mathrm{id}) \circ (\mathrm{id} \otimes \alpha^{-1}) = \Bigl[(\alpha \otimes \mathrm{id}) \circ \mathcal{S} \circ (\alpha^{-1} \otimes \mathrm{id})\Bigr] \circ \mathcal{S}.$$

把方括号内的映射逐格点展开：对每个 $x \in \mathbb{Z}^d$，令 $W_x := (\alpha \otimes \mathrm{id})(\mathrm{SWAP}_x)$，则

$$(\alpha \otimes \mathrm{id}) \circ \mathcal{S} \circ (\alpha^{-1} \otimes \mathrm{id}) = \prod_{x \in \mathbb{Z}^d} \operatorname{Ad}_{W_x}.$$

检验局域性与对易性：
- $\mathrm{SWAP}_x$ 支撑在单点 $\{x\}$，由于 $\alpha$ 的传播半径为 $R$，故 $W_x$ 支撑在半径为 $R$ 的立方球 $B_R(x) = \{y \in \mathbb{Z}^d : \|y - x\|_\infty \le R\}$ 内，其 $L^\infty$ 直径不超过 $2R$。
- 对任意 $x \neq y$，因为 $[\mathrm{SWAP}_x, \mathrm{SWAP}_y] = 0$ 且 $\alpha \otimes \mathrm{id}$ 是代数自同构，故 $[W_x, W_y] = 0$。

现在对 $\mathbb{Z}^d$ 做显式周期染色：将每个格点 $x = (x_1, \dots, x_d) \in \mathbb{Z}^d$ 按余数向量 $c = (x_1 \bmod (2R+1), \dots, x_d \bmod (2R+1))$ 分入 $C = (2R+1)^d$ 个颜色类 $\Lambda_c$。对同一颜色类 $\Lambda_c$ 中任意两个不同格点 $x \neq y$，至少存在一个坐标分量满足 $\lvert x_i - y_i \rvert \ge 2R + 1$，因此 $\|x - y\|_\infty \ge 2R + 1 \gt 2R$，从而它们的支撑球严格不相交：$B_R(x) \cap B_R(y) = \varnothing$。

由于所有 $W_x$ 两两对易，我们可以按颜色类重新排布乘积顺序：

$$\alpha \otimes \alpha^{-1} = \left(\bigotimes_{x \in \Lambda_C} \operatorname{Ad}_{W_x}\right) \circ \cdots \circ \left(\bigotimes_{x \in \Lambda_1} \operatorname{Ad}_{W_x}\right) \circ \left(\bigotimes_{x \in \mathbb{Z}^d} \operatorname{Ad}_{\mathrm{SWAP}_x}\right).$$

这是一个显式的 FDQC：门直径上界为 $2R$，总层数（电路深度）为 $D = (2R+1)^d + 1$（例如在一维半径 $R=1$ 情形，$D \le 4$；对于平移 $T_d$ 等特例甚至只需深度 $2$）。

**(2) 证明换位子 $[\alpha, \beta] \otimes \mathrm{id} \in \mathrm{FDQC}$**：

在 $\mathcal{H} \otimes \mathcal{H}$ 上直接计算如下复合映射在两个张量槽上的作用：

$$(\alpha \otimes \alpha^{-1}) \circ (\beta \otimes \mathrm{id}) \circ (\alpha^{-1} \otimes \alpha) \circ (\beta^{-1} \otimes \mathrm{id})$$

- 第一槽：$\alpha \circ \beta \circ \alpha^{-1} \circ \beta^{-1} = [\alpha, \beta]$；
- 第二槽：$\alpha^{-1} \circ \mathrm{id} \circ \alpha \circ \mathrm{id} = \mathrm{id}$。

因此

$$[\alpha, \beta] \otimes \mathrm{id} = (\alpha \otimes \alpha^{-1}) \circ \Bigl[(\beta \otimes \mathrm{id}) \circ (\alpha^{-1} \otimes \alpha) \circ (\beta^{-1} \otimes \mathrm{id})\Bigr].$$

由第 (1) 问可知 $\alpha \otimes \alpha^{-1} \in \mathrm{FDQC}$ 且 $\alpha^{-1} \otimes \alpha \in \mathrm{FDQC}$。又由正文定理 1（$\mathrm{FDQC} \trianglelefteq \mathrm{QCA}$），将 $\alpha^{-1} \otimes \alpha \in \mathrm{FDQC}$ 用 QCA $(\beta \otimes \mathrm{id})$ 共轭所得的方括号部分依然属于 $\mathrm{FDQC}$。两个 FDQC 的复合必为 FDQC，故 $[\alpha, \beta] \otimes \mathrm{id} \in \mathrm{FDQC}$。这意味着在稳定等价群中 $[\alpha][\beta][\alpha]^{-1}[\beta]^{-1} = [\mathrm{id}]$，商群严格阿贝尔。

</details>

### 2. 两比特上子代数重叠维度 $\eta(\mathcal{A}, \mathcal{B})$ 的精确手算

在两比特系统 $\mathcal{H} = \mathbb{C}^2 \otimes \mathbb{C}^2$（$D = 4$，$\tau(O) = \frac{1}{4}\operatorname{Tr}(O)$）上，取 $\mathcal{A} = \mathcal{M}_1 = \operatorname{End}(\mathbb{C}^2) \otimes \mathbf{1}_2$。考虑参数化幺正门

$$U_\theta := \exp(-i \theta\, \mathrm{SWAP}) = \cos\theta\, I - i\sin\theta\, \mathrm{SWAP}, \qquad \theta \in [0, \pi/2],$$

并定义子代数 $\mathcal{B}_\theta := U_\theta \mathcal{M}_1 U_\theta^\dagger$。
(1) 显式计算 $U_\theta (\sigma_\alpha \otimes I) U_\theta^\dagger$（$\alpha = x, y, z$），并由此求出 $\eta(\mathcal{M}_1, \mathcal{B}_\theta)$ 作为 $\theta$ 的精确解析式；
(2) 代入 $\theta = 0$（相等情形）、$\theta = \pi/2$（对易情形）与 $\theta = \pi/4$（$\sqrt{\mathrm{SWAP}}$ 部分重叠情形），分别求其精确数值；
(3) 验证换位子对偶恒等式 $\eta(\mathcal{B}_\theta, \mathcal{M}_2) / \eta(\mathcal{M}_1, U_\theta \mathcal{M}_2 U_\theta^\dagger) = 1$ 对任意 $\theta$ 严格成立。

<details markdown="1"><summary>点击显示答案</summary>

**(1) 推导 $\eta(\mathcal{M}_1, \mathcal{B}_\theta)$ 的解析式**：

使用 $\mathrm{SWAP}^2 = I$ 及 $\mathrm{SWAP}\, (\sigma_\alpha \otimes I)\, \mathrm{SWAP} = I \otimes \sigma_\alpha$（对 $\alpha \in \{x, y, z\}$），直接展开共轭作用：

$$U_\theta (\sigma_\alpha \otimes I) U_\theta^\dagger = (\cos\theta\, I - i\sin\theta\, \mathrm{SWAP})(\sigma_\alpha \otimes I)(\cos\theta\, I + i\sin\theta\, \mathrm{SWAP})$$

$$= \cos^2\theta\, (\sigma_\alpha \otimes I) + \sin^2\theta\, (I \otimes \sigma_\alpha) + i\sin\theta\cos\theta\, [\sigma_\alpha \otimes I,\, \mathrm{SWAP}].$$

利用 $\mathrm{SWAP} = \frac{1}{2}(I \otimes I + \sum_{\beta=x,y,z} \sigma_\beta \otimes \sigma_\beta)$ 与 $[\sigma_\alpha, \sigma_\beta] = 2i\sum_\gamma \epsilon_{\alpha\beta\gamma}\sigma_\gamma$，计算对易子得

$$[\sigma_\alpha \otimes I,\, \mathrm{SWAP}] = \frac{1}{2}\sum_\beta [\sigma_\alpha, \sigma_\beta] \otimes \sigma_\beta = i\sum_{\beta,\gamma} \epsilon_{\alpha\beta\gamma}\, \sigma_\gamma \otimes \sigma_\beta.$$

代入上式即得（同时顺手核对归一化：$\cos^4\theta + \sin^4\theta + 2\sin^2\theta\cos^2\theta = 1$）：

$$U_\theta (\sigma_\alpha \otimes I) U_\theta^\dagger = \cos^2\theta\, (\sigma_\alpha \otimes I) + \sin^2\theta\, (I \otimes \sigma_\alpha) - \sin\theta\cos\theta \sum_{\beta,\gamma} \epsilon_{\alpha\beta\gamma}\, \sigma_\gamma \otimes \sigma_\beta.$$

取 $\mathcal{M}_1$ 的 $\tau$-正交归一基 $\{\tilde{e}_0, \tilde{e}_x, \tilde{e}_y, \tilde{e}_z\} = \{I, \sigma_x \otimes I, \sigma_y \otimes I, \sigma_z \otimes I\}$，并取 $\mathcal{B}_\theta$ 的 $\tau$-正交归一基 $\tilde{f}_\mu = U_\theta \tilde{e}_\mu U_\theta^\dagger$。由于全部 $16$ 个两比特泡利串在 $\tau$ 下两两正交归一，直接读出内积 $\tau(\tilde{e}_\mu^\dagger \tilde{f}_\nu)$：
- 当 $\mu = \nu = 0$ 时，$\tau(I \cdot I) = 1$；
- 当 $\mu = \nu \in \{x, y, z\}$ 时，只有第一项 $\cos^2\theta\,(\sigma_\mu \otimes I)$ 与 $\sigma_\mu \otimes I$ 的迹非零，得 $\tau(\tilde{e}_\mu^\dagger \tilde{f}_\mu) = \cos^2\theta$；
- 当 $\mu \neq \nu$ 时，所有对应项的迹均为 $0$。

代入定义 $\eta(\mathcal{M}_1, \mathcal{B}_\theta) = \sqrt{\sum_{\mu,\nu} \lvert \tau(\tilde{e}_\mu^\dagger \tilde{f}_\nu)\rvert^2}$ 即得

$$\eta(\mathcal{M}_1, \mathcal{B}_\theta) = \sqrt{1^2 + 3(\cos^2\theta)^2} = \sqrt{1 + 3\cos^4\theta}.$$

**(2) 三种特殊情形的数值**：

- **相等情形（$\theta = 0$）**：$U_0 = I$，$\mathcal{B}_0 = \mathcal{M}_1$，得 $\eta = \sqrt{1 + 3} = 2 = d_{\mathcal{M}_1}$。
- **对易情形（$\theta = \pi/2$）**：$U_{\pi/2} = -i\,\mathrm{SWAP}$，$\mathcal{B}_{\pi/2} = \mathcal{M}_2$（与 $\mathcal{M}_1$ 对易），得 $\eta = \sqrt{1 + 0} = 1$。
- **部分重叠情形（$\theta = \pi/4$）**：$U_{\pi/4} = e^{-i\frac{\pi}{4}\mathrm{SWAP}}$（与 $\sqrt{\mathrm{SWAP}}$ 只差全局相位），此时 $\cos^2(\pi/4) = \frac{1}{2}$，得

$$\eta(\mathcal{M}_1, \mathcal{B}_{\pi/4}) = \sqrt{1 + \frac{3}{4}} = \frac{\sqrt{7}}{2} \approx 1.323,$$

严格介于 $1$ 与 $2$ 之间。

**(3) 验证换位子对偶恒等式**：

在 $U_\theta (\sigma_\alpha \otimes I) U_\theta^\dagger$ 中读出与 $\mathcal{M}_2$ 基元 $I \otimes \sigma_\alpha$ 的内积为 $\sin^2\theta$，故

$$\eta(\mathcal{B}_\theta, \mathcal{M}_2) = \sqrt{1 + 3\sin^4\theta}.$$

对称地，$U_\theta (I \otimes \sigma_\alpha) U_\theta^\dagger = \cos^2\theta\,(I \otimes \sigma_\alpha) + \sin^2\theta\,(\sigma_\alpha \otimes I) + \sin\theta\cos\theta \sum_{\beta,\gamma}\epsilon_{\alpha\beta\gamma}\,\sigma_\gamma \otimes \sigma_\beta$，与 $\mathcal{M}_1$ 基元 $\sigma_\alpha \otimes I$ 的内积同样是 $\sin^2\theta$，故

$$\eta(\mathcal{M}_1, U_\theta \mathcal{M}_2 U_\theta^\dagger) = \sqrt{1 + 3\sin^4\theta}.$$

两者之比对所有 $\theta \in [0, \pi/2]$ 恒等于 $1 = d_{\mathcal{B}_\theta} / d_{\mathcal{M}_1}$，即使分子分母各自都是无理数，比值依然精确锁死在维度比 $1$！

</details>

### 3. $T_2 \otimes T_3^{-1}$ 的 GNVW 指标与 $T_2 \otimes T_2^{-1}$ 的深度 2 SWAP 电路

(1) 在一维链 $\mathbb{Z}$ 上，每个格点放置一个维数为 $6 = 2 \times 3$ 的复合空间 $\mathcal{H}_x = \mathbb{C}^2 \otimes \mathbb{C}^3$，考虑 QCA $\alpha = T_2 \otimes T_3^{-1}$（量子比特子寄存器向右平移一格，三能级 qutrit 子寄存器向左平移一格）。直接从 Margolus 双块支持代数 $\mathcal{L}_k, \mathcal{R}_k$ 的维数 $l_k, r_k$ 出发，严格计算 $\operatorname{ind}(\alpha)$，并说明它为何不能写成任何 FDQC；
(2) 现在改为每个格点放置两个量子比特 $A_x, B_x$（$\mathcal{H}_x = \mathbb{C}^2_{A_x} \otimes \mathbb{C}^2_{B_x}$），考虑 $\beta = T_2 \otimes T_2^{-1}$（$A_x \mapsto A_{x+1}$，$B_x \mapsto B_{x-1}$）。显式构造一个仅由 2-qubit SWAP 门组成的**深度为 2** 的 FDQC 精确实现 $\beta$，并逐层验证其对任意单比特算符 $O_{A_x}$ 与 $O_{B_x}$ 的海森堡作用。

<details markdown="1"><summary>点击显示答案</summary>

**(1) 从支持代数直接计算 $\operatorname{ind}(T_2 \otimes T_3^{-1})$**：

$\alpha = T_2 \otimes T_3^{-1}$ 的传播半径 $R = 1$，因此直接取单格为粗粒化单块 $c_m = \{m\}$，每块维数 $d_m = 6$。输入偶双块与输出奇双块分别为

$$I_k = \{2k,\, 2k+1\}, \qquad O_k = \{2k-1,\, 2k\}, \qquad O_{k+1} = \{2k+1,\, 2k+2\}.$$

把单格代数分解为两层张量积 $\mathcal{A}_x = \mathcal{A}_x^{(2)} \otimes \mathcal{A}_x^{(3)}$（维数分别为 $2$ 与 $3$）。在 $\alpha = T_2 \otimes T_3^{-1}$ 作用下：
- 比特层 $I_k$ 映到 $\{2k+1, 2k+2\} = O_{k+1}$：$\alpha\bigl(\mathcal{A}_{2k}^{(2)} \otimes \mathcal{A}_{2k+1}^{(2)}\bigr) = \mathcal{A}_{2k+1}^{(2)} \otimes \mathcal{A}_{2k+2}^{(2)} \subseteq \mathcal{A}_{O_{k+1}}$（空间维数 $2^2 = 4$）；
- 三能级层 $I_k$ 映到 $\{2k-1, 2k\} = O_k$：$\alpha\bigl(\mathcal{A}_{2k}^{(3)} \otimes \mathcal{A}_{2k+1}^{(3)}\bigr) = \mathcal{A}_{2k-1}^{(3)} \otimes \mathcal{A}_{2k}^{(3)} \subseteq \mathcal{A}_{O_k}$（空间维数 $3^2 = 9$）。

于是支持代数直接读出为

$$\mathcal{L}_k = \mathcal{A}_{2k-1}^{(3)} \otimes \mathcal{A}_{2k}^{(3)} \quad (l_k = 9), \qquad \mathcal{R}_k = \mathcal{A}_{2k+1}^{(2)} \otimes \mathcal{A}_{2k+2}^{(2)} \quad (r_k = 4).$$

验算维数恒等式：$l_k r_k = 9 \times 4 = 36 = d_{2k} d_{2k+1}$，且 $r_k l_{k+1} = 4 \times 9 = 36 = d_{2k+1} d_{2k+2}$，完全吻合！代入 GNVW 指标公式得

$$\operatorname{ind}(T_2 \otimes T_3^{-1}) = \ln \frac{r_k}{d_{2k+1}} = \ln \frac{4}{6} = \ln \frac{2}{3} = \ln 2 - \ln 3.$$

（也可用均匀链对称公式核对：$\frac{1}{2}\ln(r_k/l_k) = \frac{1}{2}\ln(4/9) = \ln(2/3)$，完全一致！）因为 $\ln(2/3) \neq 0$，由 GNVW 指标在 FDQC 下为零的性质可知 $T_2 \otimes T_3^{-1} \notin \mathrm{FDQC}$：跨过任意切口，每步净向左输运了 $\ln(3/2)$ 纳特的量子信息。

**(2) $T_2 \otimes T_2^{-1}$ 的显式深度 2 SWAP 电路**：

当 $\beta = T_2 \otimes T_2^{-1}$ 时，$\operatorname{ind}(\beta) = \ln 2 - \ln 2 = 0$，按照 GNVW 完备性定理必存在深度 2 的局域电路。事实上可以直接用相邻 2-qubit SWAP 门显式写出：
- **第 1 层（在位交换）**：在每个格点 $x \in \mathbb{Z}$ 上交换该格点的 $A_x$ 与 $B_x$ 比特：

$$U_1 := \bigotimes_{x \in \mathbb{Z}} \mathrm{SWAP}(A_x, B_x).$$

- **第 2 层（跨键交错交换）**：对每个 $x \in \mathbb{Z}$，交换格点 $x$ 的 $B_x$ 比特与格点 $x+1$ 的 $A_{x+1}$ 比特：

$$U_2 := \bigotimes_{x \in \mathbb{Z}} \mathrm{SWAP}(B_x, A_{x+1}).$$

先检查每一层的门是否两两不相交：在 $U_1$ 中每个格点内部的对 $(A_x, B_x)$ 互不相交；在 $U_2$ 中每个 $B_x$ 只与唯一的 $A_{x+1}$ 配对、每个 $A_y$ 只与唯一的 $B_{y-1}$ 配对，故所有门严格互不相交，且门直径为 $1$（仅连接相邻格点）。

令 $W := U_2 U_1$（深度为 $2$），在海森堡绘景 $\operatorname{Ad}_W(O) = U_2 U_1 O U_1^\dagger U_2^\dagger$ 下逐层验证：
- 对任意仅支撑在 $A_x$ 上的算符 $O_{A_x}$：

$$O_{A_x} \xrightarrow{\;\operatorname{Ad}_{U_1}\;} O_{B_x} \xrightarrow{\;\operatorname{Ad}_{U_2}\;} O_{A_{x+1}} = T_2(O_{A_x}).$$

- 对任意仅支撑在 $B_x$ 上的算符 $O_{B_x}$：

$$O_{B_x} \xrightarrow{\;\operatorname{Ad}_{U_1}\;} O_{A_x} \xrightarrow{\;\operatorname{Ad}_{U_2}\;} O_{B_{x-1}} = T_2^{-1}(O_{B_x}).$$

因此 $\operatorname{Ad}_{U_2 U_1} = T_2 \otimes T_2^{-1}$ 精确成立！物理上，$A$ 链向右流出的 $1$ 比特信息与 $B$ 链向左流回的 $1$ 比特信息在每个键上通过 $\mathrm{SWAP}(B_x, A_{x+1})$ 完成了“一手交钱一手交货”的局域交换，跨切口净信息流为零。

</details>

### 4. $Q_1$ 与 $Q_1/2Q_1$ 的非有限生成性，以及有限圆环上 $T_d$ 的尺度判据

(1) 证明一维 QCA 稳定分类群 $Q_1 \cong \bigoplus_{p\text{ 素数}} \mathbb{Z}\ln p$ 与商群 $Q_1 / 2 Q_1$ 都不是有限生成阿贝尔群，并写出 $Q_1 / 2 Q_1$ 的具体同构形式；
(2) 在长度为 $L$ 的有限周期圆环 $\mathbb{Z}_L$ 上，循环右平移 $T_d$ 显然可以由有限个量子门实现。那么说“$T_d$ 不是 FDQC”在有限圆环上究竟是什么意思？请从电路深度 $D$ 与环长 $L$ 的关系，以及切口局域性论证给出精确说明。

<details markdown="1"><summary>点击显示答案</summary>

**(1) 非有限生成性的证明**：

记素数集为 $\mathbb{P} = \{2, 3, 5, 7, 11, \dots\}$（欧几里得定理保证 $\mathbb{P}$ 是无穷集）。对任意有限子集 $\{g_1, \dots, g_n\} \subset Q_1 \cong (\mathbb{Q}_{\gt 0}^\times, \cdot)$，每个 $g_k$ 都是某个正有理数 $a_k / b_k$，其分子分母的素因子分解只涉及有限多个素数；因此由 $\{g_1, \dots, g_n\}$ 生成的子群中，任意元素的素因子集合都包含在这有限个素数的并集 $S \subset \mathbb{P}$ 内。取任意不在 $S$ 中的素数 $p_* \in \mathbb{P} \setminus S$，则 $\ln p_*$ 不可能由 $\{g_1, \dots, g_n\}$ 整线性组合生成。故 $Q_1$ 不是有限生成群。

再看商群 $Q_1 / 2 Q_1$：因为直和与取商可交换，有

$$Q_1 / 2 Q_1 \cong \left(\bigoplus_{p \in \mathbb{P}} \mathbb{Z}\right) \Big/ \left(\bigoplus_{p \in \mathbb{P}} 2\mathbb{Z}\right) \cong \bigoplus_{p \in \mathbb{P}} (\mathbb{Z}/2\mathbb{Z}) \cong \bigoplus_{p\text{ 素数}} \mathbb{Z}_2.$$

该群可视为二元域 $\mathbb{F}_2$ 上以全体素数 $\mathbb{P}$ 为基的无穷维向量空间。任何有限个元素至多张成一个有限维子空间（元素个数不超过 $2^n$），而 $\bigoplus_{p \in \mathbb{P}} \mathbb{Z}_2$ 有可数无穷个元素，故 $Q_1 / 2 Q_1$ 也不是有限生成群。（直观地说，$Q_1/2Q_1$ 判断一个正有理数中每个素因子的幂次是奇还是偶；例如 $T_2$、$T_3$、$T_5$、……在模掉平方平移 $T_m^2$ 后两两不等价，彼此线性独立。）

**(2) 有限圆环 $\mathbb{Z}_L$ 上 $T_d$ 不是 FDQC 的精确含义**：

在长度为 $L$ 的有限圆环上，确实可以用一系列顺序执行的相邻 SWAP 门实现循环平移：

$$T_d = \mathrm{SWAP}_{L-1, L}\, \mathrm{SWAP}_{L-2, L-1} \cdots \mathrm{SWAP}_{1, 2}$$

（在海森堡绘景下可把位点 $1 \to 2 \to \cdots \to L \to 1$ 循环移动）。但这个电路的深度是 $D = L - 1 = \Theta(L)$，随着系统尺寸 $L$ 线性发散！

回想 2.2 节对 FDQC 的定义：在有限系统族 $\{\mathbb{Z}_L\}$ 上，FDQC 要求深度 $D$ 与门直径 $r$ 满足与 $L$ 无关的一致上界，从而必然满足光锥宽度远小于环长：$2 D r \lt L$（或严格要求 $4 R \lt L$ 以便在环上切出两个互不干扰的宽块 $I_k, I_{k+1}$）。

当 $4 D r \lt L$ 时，GNVW 指标的局部定义（仅依赖切口两侧各宽度 $2Dr$ 内的算符代数 $\mathcal{A}_{I_{k-1}}, \mathcal{A}_{I_k}$）在有限圆环 $\mathbb{Z}_L$ 上**依然完全良定义**，且圆环上距切口超过 $2Dr$ 的远端结构不会干扰该局域计算！于是：
- 对任意深度满足 $4 D r \lt L$ 的电路 $W$，圆环上的局部 GNVW 指标必满足 $\operatorname{ind}(W) = 0$；
- 对循环平移 $T_d$（$R = 1$），只要 $L \ge 5$，同一局部公式立刻算出 $\operatorname{ind}(T_d) = \ln d \neq 0$。

因此，任何在圆环 $\mathbb{Z}_L$ 上实现循环平移 $T_d$（门直径为 $r$）的量子电路，其深度必满足下界 $D \ge \Omega(L / r)$，绝不可能是有限深度量子电路。

</details>

### 5. 三维 Haah–Fidkowski–Hastings QCA 与 Walker–Wang 表面态，及为何二维无类比

(1) 简述三维 Haah–Fidkowski–Hastings 三费米子 Clifford QCA $\alpha_{3F}$ 与三维三费米子 Walker–Wang 模型之间的关系，并写出用反证法说明 $\alpha_{3F} \notin \mathrm{FDQC}$ 的核心逻辑链；
(2) 为什么这种“体内部解缠、边界泵浦反常拓扑序”的构造在三维给出 $Q_3 \neq 0$，但在二维却无法产生非平凡的本征二维 QCA（与 Freedman–Hastings 定理 $Q_2 = 0$ 相符）？

<details markdown="1"><summary>点击显示答案</summary>

**(1) $\alpha_{3F}$ 与三费米子 Walker–Wang 模型的关系及非平凡性逻辑链**：

三维三费米子（3F）Walker–Wang 模型 $H_{\mathrm{WW}}^{3F}$ 是一个定义在三维立方晶格上的泡利稳定子（对易投影）哈密顿量，其输入数据是二维三费米子模张量范畴 $\{1, f_1, f_2, f_3\}$（$\mathbb{Z}_2 \times \mathbb{Z}_2$ 融合、三个非平凡激发皆为费米子、互为半子、手征中心荷 $c_- = 4 \pmod 8$）。它具有两个貌似矛盾却同时成立的性质：
- **体平庸**：在无边界的三维闭流形上，所有弦激发都被禁闭或可由局域算符吸收，体内部无非平凡任意子、基态唯一，处于平庸体拓扑序；
- **边界反常**：在带二维边界的半空间上，二维表面精确承载手征中心荷 $c_- = 4 \pmod 8$ 的 3F 拓扑序。

Haah–Fidkowski–Hastings 构造的三维 Clifford QCA $\alpha_{3F}$ 把无边界三维晶格上的平凡直积态稳定子哈密顿量 $H_0 = -\sum_i Z_i$ 精确映为 $H_{\mathrm{WW}}^{3F}$：$\alpha_{3F}(H_0) = H_{\mathrm{WW}}^{3F}$。

**反证法说明 $\alpha_{3F} \notin \mathrm{FDQC}$**：
1. 假定 $\alpha_{3F}$ 可以由三维 FDQC $W$ 实现（即使允许添入有限维辅助比特）。
2. 在带二维边界的半空间 $\mathbb{Z}^2 \times \mathbb{Z}_{\ge 0}$ 上，截断 $W$ 仅保留完全位于半空间内部的局域门，得到半空间上的 FDQC $W_{\mathrm{trunc}}$。在远离边界的体深处，$W_{\mathrm{trunc}}$ 与 $\alpha_{3F}$ 完全一致，故 $W_{\mathrm{trunc}}^\dagger H_{\mathrm{WW}}^{3F} W_{\mathrm{trunc}}$ 在体深处化为完全解耦的平凡单点项 $-\sum_i Z_i$。
3. 把体深处解耦掉的平凡单点项剥离后，只剩下边界附近有限厚度 $O(Dr)$ 的准二维薄层——这构成一个**严格二维**的有限程对易投影（甚至是泡利稳定子）哈密顿量，其基态实现 3F 拓扑序。
4. 然而，3F 拓扑序具有非零手征中心荷 $c_- = 4 \pmod 8$（在模张量范畴 Witt 群中非平凡），已有严格定理（如 Kapustin–Fidkowski 与 Haah–Fidkowski–Hastings 对二维局域对易投影/稳定子代数的约束）表明任何严格二维对易投影哈密顿量只能实现 Witt 平庸（$c_- = 0 \pmod 8$，即 Drinfeld 中心）的拓扑序，绝不可能实现 3F 拓扑序。矛盾！因此 $\alpha_{3F} \notin \mathrm{FDQC}$。

（此外，两份 3F 叠放后手征中心荷 $c_- = 8 \equiv 0 \pmod 8$ 且 Witt 平庸，对应 $\alpha_{3F} \otimes \alpha_{3F} \in \mathrm{FDQC}$，故 $[\alpha_{3F}]$ 是 $Q_3$ 中阶为 $2$ 的非平凡元。）

**(2) 为何该构造在二维没有类比（与 $Q_2 = 0$ 一致）**：

若想在二维构造类似的非平凡 QCA $\alpha_{2D}$，按体-边对应，它在有界二维圆盘上截断后应当在**一维边界**上泵浦出某种不能被严格一维对易投影哈密顿量单独实现的“一维边界反常拓扑序”。但是：
- 在一维空间中，无额外对称性的玻色多体系统**不存在任何内禀拓扑序**（没有一维任意子，也没有非平凡的一维 Witt 群，所有一维有能隙玻色物相都属于平庸短程纠缠相）；
- 唯一存在于二维体-一维边对应的无对称性手征反常是二维可逆手征相（如 $E_8$ 态，一维手征边界 $c_- = 8$），但这类手征态具有无能隙手征共形场论边缘模，不能由任何严格二维对易投影哈密顿量实现，也不存在把直积态映为 $E_8$ 态的严格光锥二维 QCA。

因此，三维依靠“二维存在非平凡 Witt 类任意子拓扑序”才得以撑开非零的 $Q_3$，而在二维缺少对应的“一维内禀拓扑序”障碍，这正与 Freedman–Hastings（2020）严格证明的 $Q_2 = 0$（二维 QCA 模平移后全为 FDQC）完美吻合。

</details>

---

## 参考

1. **Gross, D., Nesme, V., Vogts, H., & Werner, R. F.** (2012). *Index theory of one dimensional quantum walks and cellular automata*. Communications in Mathematical Physics, 310(2), 419–454（arXiv:0910.3675）——GNVW 指标、重叠维度 $\eta(\mathcal{A}, \mathcal{B})$、支持代数分解与完备性定理的奠基文献。
2. **Farrelly, T.** (2020). *A review of quantum cellular automata*. Quantum, 4, 368（arXiv:1904.13318）——关于 QCA 基础理论、Margolus 划分与 GNVW 指标的清晰综述。
3. **Freedman, M., & Hastings, M. B.** (2020). *Classification of quantum cellular automata*. Communications in Mathematical Physics, 376, 1171–1222（arXiv:1902.10285）——证明二维格点 QCA 模平移与辅助自由度后平凡（$Q_2 = 0$）以及高维 QCA 群结构。
4. **Haah, J., Fidkowski, L., & Hastings, M. B.** (2023). *Nontrivial quantum cellular automata in higher dimensions*. Communications in Mathematical Physics, 398, 469–540（arXiv:1812.01625）——构造三维三费米子 Clifford QCA $\alpha_{3F}$，首次证明 $Q_3 \neq 0$；另见 **Haah, J.** (2021), *Clifford quantum cellular automata: Trivial group in 2D and Witt group in 3D*（arXiv:1907.02075）。
5. **Chen, X., Gu, Z.-C., & Wen, X.-G.** (2010). *Local unitary transformation, long-range quantum entanglement, wave function renormalization, and topological order*. Physical Review B, 82(15), 155138（arXiv:1004.3835）——用有限深度局域幺正电路严格定义短程/长程纠缠与量子物相等价类的经典文献。
