# DMRG 与张量网络：一维强关联的精确解

> 路线图位置：计算多体物理与量子化学 · 第三部分（强静态相关、激发态、张量网络与采样）· 第 7 章
> 前置知识：[第 14 章](01-exact-methods-fci-ed.md)（ED 与指数墙、Hubbard 模型的对角化）；第 13 章[强关联浅尝](../../condensed-matter/docs/13-strong-correlations.md)（Hubbard/Heisenberg、无小参数的世界）；第 7 章[磁性](../../condensed-matter/docs/07-magnetism.md)（Heisenberg 链——本章的主力算例）；[第 18 章](05-multireference-casscf.md)（活性空间——量子化学 DMRG 的语言接口）；量子力学的基本熵概念。
> 学习目标：理解张量网络的物理执照——**纠缠面积律**（有能隙局域哈密顿量的基态纠缠不随体系尺寸增长）；会写矩阵乘积态（MPS）与 Schmidt 分解的对应（键维数 $\chi$ 上界纠缠熵）；理解 DMRG 双格点扫掠变分的算法结构、弃权作为误差估计、以及成本 $O(d^3\chi^3)$；会用纠缠标度判断 DMRG 的适用边界（一维有能隙 ~ 常数、一维临界 ~ 对数、二维 ~ 面积律 → 指数 $\chi$）；知道 DMRG 对 Heisenberg/Hubbard 链达到 $10^{-10}$ 精度、对化学活性空间把 CAS 从 $\binom{40}{20}$ 压到可算——它是一维强关联的"新 FCI"，也是第 13 章"没有小参数怎么办"的方法论答案之一。
>
> 记号约定：沿第四部分采用原子单位；格点局域维数记 $d$（自旋 1/2 链 $d = 2$、Hubbard/化学轨道 $d = 4$），键维数记 $\chi$，链长 $L$。

---

## 1. 一句话总结

**DMRG 的全部魔法来自一条物理定理的工程化：局域哈密顿量的基态纠缠服从面积律——一维有能隙体系的纠缠熵是常数，于是基态虽然住在指数大的希尔伯特空间里，却几乎完全落在"低纠缠流形"上，而 MPS（矩阵乘积态）恰好是参数化这个流形的坐标：键维数 $\chi$ 卡住纠缠（$S \le \ln\chi$）、参数只有 $L\,d\,\chi^2$ 个。DMRG 在这个流形上做变分（双格点扫掠 + Schmidt 截断），对一维自旋/电子链给出 $10^{-10}$ 量级的"准严格"基态，对量子化学活性空间把 CAS 的墙从 $\binom{36}{18}$ 推到 $\binom{100+}{50+}$ 之外；它的适用边界同样由纠缠决定——临界一维（熵 $\propto\ln L$，$\chi$ 幂次增长，仍可算）与二维（熵 $\propto$ 宽度，$\chi$ 指数增长，只能算窄条）——并且它顺带解释了第 3 章的老朋友"费米面"为何是纠缠的敌人（金属的熵带对数）。张量网络（PEPS/MERA 等）是这套几何在高维与临界区的推广。**

## 2. 物理执照：纠缠面积律

**Schmidt 分解**：对链在中间切开，任何态可写

$$\lvert\Psi\rangle = \sum_{\alpha=1}^{\chi_\text{Sch}} \lambda_\alpha\,\lvert\alpha\rangle_L\lvert\alpha\rangle_R,\qquad \sum_\alpha\lambda_\alpha^2 = 1,$$

纠缠熵（von Neumann 熵）$S = -\sum_\alpha\lambda_\alpha^2\ln\lambda_\alpha^2$。

**面积律**（Hastings 2007 对一维有能隙体系的严格证明，直觉版见自检问题 1）：

$$S = O(\xi\,\ln\xi)\qquad(\text{与 } L \text{ 无关，}\xi\ \text{为关联长度；常数与模型有关})，$$

即**纠缠是边界性质**：一块区域只与它的边界"纠缠"，不与体积成正比。反例同样重要：临界一维（无能隙）$S(\ell) = \tfrac{c}{3}\ln\ell + \text{const}$（$c$ 为中心荷，共形场论精确结果；此式为周期链/双切口情形，开边界链的单切口——DMRG 的实际情形——系数减半为 $\tfrac{c}{6}\ln L$）；含费米面的金属在 $d$ 维 $S \propto L^{d-1}\ln L$——**费米面是纠缠的仓库**（第 3 章的费米海在这里交第二份房租，自检问题 3）。

**推论**：基态的"有效自由度"在一维有能隙时是 $O(1)$ 纠缠——它住在指数维空间的一个极薄角落。指数墙（第 14 章）拦的是"通用基态表示"，但没拦"变分类选得好"——MPS 就是按低纠缠剪裁的变分类。

## 3. MPS：低纠缠流形的坐标

**矩阵乘积态**：

$$\lvert\Psi\rangle = \sum_{s_1\cdots s_L}\ \mathrm{Tr}\big[A_1^{s_1}A_2^{s_2}\cdots A_L^{s_L}\big]\ \lvert s_1 s_2\cdots s_L\rangle,\qquad A_i^{s_i}\in\mathbb C^{\chi\times\chi},$$

每个物理自由度 $s_i$（$d$ 值）配一组 $\chi\times\chi$ 矩阵。**参数量 $L\cdot d\cdot\chi^2$——线性于长度**；而精确表示一般态需 $\chi \sim d^{L/2}$（参数回到指数）——MPS 不是万能钥匙，是"低纠缠态的专用钥匙"。

**两条对应关系**（自检问题 1 的证明）：

- 任意 MPS 的纠缠熵 $S \le \ln\chi$（Schmidt 值个数被键维数卡死）；
- 反向：Schmidt 谱指数衰减的态（有能隙基态的普遍行为）用 $\chi$ 多大就能精确到多好——弃权 $\varepsilon_\chi = \sum_{\alpha>\chi}\lambda_\alpha^2$ 随 $\chi$ 指数下降。

MPS 的其他红利：期望值、关联函数的收缩都是 $O(L d\chi^3)$；正交形式（left/right canonical）让变分良态。

## 4. DMRG 算法：在流形上扫掠变分

White（1992）的**密度矩阵重整化群**（名字是历史误会——它不是重整化群，是 MPS 流形上的变分优化），现代双格点版本：

1. **猜**一个 MPS（$\chi$ 较小）；
2. **局域升级**：在某对相邻格点 $(i, i{+}1)$ 上解**有效本征值问题**——环境收缩成两个张量（左右"环境块"），只对两格点的波函数张量 $\Theta_{\alpha s_i s_{i+1}\beta}$（维数 $\chi d^2\chi$，$\alpha,\beta$ 为键指标）对角化（推导与成本见自检问题 4）；
3. **截断**：把新两格点波函数按 Schmidt 分解开刀，只留最大 $\lambda_\alpha^2$ 的 $\chi$ 份——**弃权 $\varepsilon$ 直接是误差上界的估计**（白送的误差条，ED 都没有的待遇）；
4. **扫掠**：右移一对、再右移……到头折返，重复至能量收敛；逐步加大 $\chi$ 直到 $\varepsilon$ 达标。

**成绩单**（一维）：自旋 1/2 Heisenberg 链（第 7 章的模型）基态能量每格点精度 $10^{-10}$、链长上千；自旋 1 链的 Haldane 隙（第 12 章的拓扑亲戚）算到六位有效数字；Hubbard 链全参数域的基态与隙——**第 13 章那些"没有小参数"的模型在一维被 DMRG 实质性解决**。成本 $O(d^3\chi^3)$（收缩主导项）：$\chi = 10^3$–$10^4$ 是现代工作站的日常，GPU 上 $\chi\sim10^4$+。

**边界同样清楚**：二维体系（宽度 $w$ 的圆柱）纠缠 $S\propto w$ → 所需 $\chi\sim e^w$——宽度 6–8 是舒适区，宽度 12+ 濒死；临界一维 $S\sim\ln L$ → $\chi\sim L^{c/6}$ 幂次增长（自检问题 2）——慢刀子磨人但可算；金属（大费米面）纠缠偏高——局域轨道基下退化为"对数级"伤害（自检问题 3）。**DMRG 的疆界图 = 纠缠标度的地图**，这是它比 ED 的指数墙"讲道理"的地方：墙的坡度处处标着物理原因。

## 5. 量子化学 DMRG：活性空间的张量网络求解器

第 18 章留下的问题——CAS 的 $\binom{2l}{n}$ 墙——在这里获得现代答案：**把活性轨道当"格点"**（$d = 4$：空、$\uparrow$、$\downarrow$、双占），电子数作好量子数，MPS 变分直接攻击 CAS 波函数。活性轨道间的"准一维"结构（沿分子链排布的轨道纠缠最低）使它意外地适合 DMRG：

- **CAS(20,20)**：严格维数 $\binom{40}{20}\approx1.4\times10^{11}$ 不可行；DMRG 用 $\chi\sim4000$（参数量 $20\times4\times1.6\times10^7\approx10^9$）达到 μHa 级精度——**百倍压缩而无精度损失**（数字对照见自检问题 5）；
- 实际战果：多铁簇、反应中心的 CAS(50e, 50o) 级别计算成为可能；与 NEVPT2 联姻（DMRG-NEVPT2）给出大活性空间的多参考生产方案。

**代价与艺术**：轨道排序决定纠缠（纠缠越"短程"越好）——轨道重排（按纠缠熵贪心排序）是化学 DMRG 的独门手艺，正如活性空间选择是 CASSCF 的临床经验。标度账：活性轨道数 $k$ 时每次扫掠成本 $O(k^3\chi^3 + k^4\chi^2)$（两体相互作用全连接，MPO 键维 $\sim k^2$）。方法论上这是重要的一课：**同一物理，换一套坐标（轨道序）可以把指数墙变成斜坡**。

## 6. 更远的张量网络家族（一览）

- **PEPS**（投影纠缠对态）：MPS 的二维推广，参数 $L^2 d\chi^4$、严格收缩 #P-hard——用近似收缩换可算性；二维阻挫自旋、t–J 圆柱的主力。
- **MERA**（多尺度纠缠重整化拟设）：为临界态量身（树状结构天然携带 $\ln$ 纠缠），带着尺度分解的重整化群直觉（第 9 章的视觉化亲戚）。
- **TDVP/时间演化**：MPS 流形上的含时变分——非平衡强关联（淬火）的一维标准工具。

一句定位：**张量网络不是又一个近似方案，而是"用纠缠几何组织变分类"的框架**——MPS/PEPS/MERA 分别对应面积律/二维面积律/对数律的几何。

最后补一句一维的"物理侧说明书"：本章把这些链**算准**，但一维低能态的**内容**与三维截然不同——那里没有费米液体与准粒子，接替者是 Luttinger 液体（自旋–电荷分离、分数化激发、幂律谱函数，$c = 1$ 的临界链正是它的纠缠身份）。展开见补充材料[一维的无费米面世界：Luttinger 液体与玻色化](../../condensed-matter/docs/13s-luttinger-liquid.md)。

## 小结

- 面积律：一维有能隙基态纠缠 $O(1)$；临界 $\propto\ln L$；二维 $\propto$ 宽度；费米面额外带 $\ln$——**纠缠标度 = 方法的可行性地图**。
- MPS：$Ld\chi^2$ 参数、$S\le\ln\chi$；DMRG 在其上双格点扫掠 + Schmidt 截断，弃权即误差条；成本 $O(d^3\chi^3)$。
- 一维战果：Heisenberg/Hubbard 链 $10^{-10}$ 精度——第 13 章"没有小参数"问题的一维答案。
- 化学 DMRG：轨道作格点（$d=4$），CAS(50,50) 级活性空间成为可能——第 18 章之墙的搬运工。
- 二维与临界的出路：PEPS/MERA——几何决定网络。

| 方法 | 变分类/框架 | 一维有能隙 | 一维临界 | 二维 | 化学活性空间 |
|---|---|---|---|---|---|
| ED | 无（全空间） | $L\lesssim40$ | 同左 | $4\times4$ Hubbard | CAS(18,18) |
| QMC | 抽样 | 符号问题许可时极准 | 临界慢化 | 好（无阻挫） | 不适用（费米子） |
| DMRG | MPS（低纠缠） | $10^{-10}$、$L\sim10^3$ | 幂次 $\chi$，可算 | 窄圆柱 | CAS(50,50)+ |
| PEPS | 二维张量 | — | — | 主力（近似收缩） | — |

## 自检问题

**1.** 证明：(a) 键维数 $\chi$ 的 MPS 的任何二分纠缠熵 $S \le \ln\chi$；(b) 若 Schmidt 谱指数衰减 $\lambda_\alpha^2 \lesssim e^{-\alpha/\alpha_0}$，则弃权 $\varepsilon_\chi \lesssim e^{-\chi/\alpha_0}$——把"有能隙 ⇒ Schmidt 谱指数衰减"与 Hastings 面积律串成"DMRG 可行性"的完整逻辑链。

<details markdown="1"><summary>点击显示答案</summary>

**(a)**：MPS 在切断点 $i\lvert i{+}1$ 处收缩左半与右半：

$$\lvert\Psi\rangle = \sum_{\alpha=1}^{\min(\chi,d^i,d^{L-i})}\ \big(\text{左矢量}\big)_\alpha\otimes\big(\text{右矢量}\big)_\alpha,$$

左/右矢量各由矩阵链 $A_1\cdots A_i$ / $A_{i+1}\cdots A_L$ 的收缩生成，指标 $\alpha$ 只跑键指标的 $\chi$ 个值——**Schmidt 秩 $\le\chi$**。熵在至多 $\chi$ 个非零 $\lambda^2$ 上取最大当且仅当均分 $\lambda_\alpha^2 = 1/\chi$：$S \le \ln\chi$。

**(b)**：弃权 $\varepsilon_\chi = \sum_{\alpha > \chi}\lambda_\alpha^2$。谱指数衰减 $\lambda_\alpha^2 \le Ce^{-\alpha/\alpha_0}$ 时，尾部求和 $\le C\,e^{-\chi/\alpha_0}/(1 - e^{-1/\alpha_0})$——指数小。

**逻辑链**：有能隙 $\Rightarrow$ 关联函数指数衰减（谱表示 + 能隙下界）$\Rightarrow$（Hastings 论证：把纠缠态投影到准局域流动的轨道上）Schmidt 谱指数衰减 $\Rightarrow$ (a)(b) 合并：**用 $\chi$ 多取一点，MPS 误差指数下降**——面积律的强度版。而 $\chi$ 的成本只以 $\chi^3$ 进入——**指数收益换三次方代价，稳赚**。对照：临界态谱幂律衰减 $\lambda_\alpha^2\sim\alpha^{-\beta}$，弃权幂律下降——需要 $\chi$ 随精度幂次增长，仍可负担但"不赚汇率"；金属费米面（自检问题 3）则把熵抬高对数级。

</details>

**2.** 临界一维：利用 CFT 结果 $S(\ell) = \tfrac{c}{3}\ln\ell + \text{const}$（周期链、块长 $\ell$）与 $S\le\ln\chi$，论证 $L$ 长临界链在固定精度下 $\chi$ 需随 $L$ 幂次增长；对 Heisenberg 链（$c = 1$）估算 $L = 10^3$ 所需的 $\chi$ 量级。

<details markdown="1"><summary>点击显示答案</summary>

**论证**：把链对半切，$\ell = L/2$：$S = \tfrac{c}{3}\ln(L/2) + k$。固定弃权 $\varepsilon$ 需要 Schmidt 谱的"有效秩"覆盖熵 $S$——粗略地 $\ln\chi \gtrsim S$（严格地要再除个 O(1) 因子，记入常数）：

$$\chi(L)\ \gtrsim\ (L/2)^{c/3}\times e^{k}\ \propto\ L^{c/3}.$$

**Heisenberg 链**（$c = 1$，见第 7 章/第 9 章的同伴模型）：$\chi \gtrsim (L/2)^{1/3}$，$L = 10^3$：$\chi \sim 500^{1/3} \approx 8$？——量级偏小的原因：固定**弃权**（而非只匹配熵）时系数更大，实际经验 $\chi\sim10^2$–$10^3$ 达到 $10^{-8}$ 精度。**定性结论稳**：临界一维的 $\chi$ 是长度的**幂函数**（指数律的假死对比 ED 的指数墙），DMRG 在临界一维"慢刀可磨"；**二维没有这种仁慈**：$S\propto w$（宽度）是线性增长，$\chi\gtrsim e^{w}$——每加一格宽度，$\chi$ 乘一个常数因子，成本 $\chi^3$ 三重爆炸。

</details>

**3.** 费米面与纠缠：对一维自由费米子海（第 3 章的费米球在一维的化身），证明中央切断的纠缠熵 $S \sim \tfrac13\ln L$；由此说明 (a) 为什么金属的 DMRG 比能隙体系贵、(b) 为什么局域化轨道（Wannier/局域轨道基）能省账。

<details markdown="1"><summary>点击显示答案</summary>

**推导**（标准结果的一维版，Gioev–Klich 的baby case）：切断两侧的占据由费米点 $\pm k_F$ 携带——约化密度矩阵的本征值问题映射为实空间切断的 sine-kernel 问题，其非零本征值个数为 $O(\ln L)$、熵的渐近形式（周期边界、块长 $\ell$）：

$$S(\ell) = \frac{1}{3}\ln\ell + k' + o(1)$$

（系数 $\tfrac13 = \tfrac{c}{3}$ 且 $c = 1$——自由费米海的一维临界态身份，与第 9 章的中心荷叙述接轨）。**快捷通道**：一维金属恰是无能隙 CFT（低能有效是 $c=1$ 的玻色子化声学模），面积律失效、对数律登场。

**(a)**：$\chi \gtrsim L^{1/3}$ 起步（再叠上交互作用带来的临界涨落）——金属比能隙体系贵一个幂次；**费米面越大（维度越高）越贵**：$d$ 维 $S\propto L^{d-1}\ln L$，二维金属的 DMRG 近乎不可行。

**(b)**：纠缠的载体是"跨越切断的扩展态"。平面波/布洛赫基下一切态都跨界（纠缠最大）；局域轨道基（Wannier）下，跨界纠缠只来自轨道尾巴与费米海的非局域关联——相当于把"切断穿费米面"的几何伤害换成"切断切轨道尾巴"。量子化学 DMRG 的轨道排序优化（第 5 节）正是这个思想的工程化：**挑一组让纠缠尽量短程的坐标，指数墙就变成斜坡**。

</details>

**4.** 双格点 DMRG 的有效本征值问题：推导环境收缩后两格点波函数满足的方程，证明主导计算成本 $O(d^3\chi^3)$；对比 ED 说明"墙"变成了什么。

<details markdown="1"><summary>点击显示答案</summary>

**结构**：MPS 取正交形式（左半正则化至格点 $i$、右半正则化至 $i{+}1$），目标两格点波函数张量 $\Theta_{\alpha s_is_{i+1}\beta}$（维数 $\chi d^2\chi$，$\alpha,\beta$ 为键指标）——其余全部自由度收缩进两个环境张量 $E_L, E_R$（各带物理指标与一个开放的键指标）。有效本征值问题：

$$\sum_{\alpha's_i's_{i+1}'\beta'}\big(H^{\text{eff}}\big)_{\alpha s_is_{i+1}\beta,\,\alpha's_i's_{i+1}'\beta'}\,\Theta_{\alpha's_i's_{i+1}'\beta'} = E\,\Theta_{\alpha s_is_{i+1}\beta},\qquad H^{\text{eff}} = E_L\otimes h_{i,i+1}\otimes E_R + (\text{单格点项分别作用}),$$

（$h_{i,i+1}$ 是两格点上的裸哈密顿——Heisenberg 型：$O(d^4)$ 个元素。）迭代解法（Lanczos/Davidson，第 14 章 4.3 节的机器原样搬来）只需 $H^\text{eff}\psi$ 乘积。

**成本**：收缩 $E_L\cdot A\cdot h\cdot A'\cdot E_R$ 形的链：指标计数给主导项 $\sim d\cdot\chi\cdot(d\chi)\cdot(d^2)\cdot\chi\cdot d\cdot\chi$ 的最优缩并序 $\Rightarrow O(d^3\chi^3)$（物理指标 $d$ 出现三次：两个局域格点 + 哈密顿键）。

**对比 ED**：ED 的墙是 $\dim = d^L$（维数指数）；DMRG 的墙是 $\chi$（纠缠上界）——**从"希尔伯特空间多大"换成"基态多纠缠"**。有能隙一维：$\chi$ 常数 → 成本线性于 $L$；临界：$\chi\sim L^{c/3}$ → 成本 $L^{c}$；二维：$\chi\sim e^w$ → 成本 $e^{3w}$（仍在，但只罚宽度）。一句话：**DMRG 把指数从"体系大小"的指数搬到了"违背面积律的程度"的指数**——物理守规矩，方法就便宜。

</details>

**5.** 数字对照：CAS(20,20) 的严格维数 vs DMRG 参数量。计算 $\binom{40}{20}$ 与 $\chi = 4000$ 的 MPS 参数量（$L = 20$、$d = 4$），并解释"为什么百倍压缩不掉精度"。

<details markdown="1"><summary>点击显示答案</summary>

**严格 CAS**：$\binom{40}{20} = 137{,}846{,}528{,}820 \approx 1.4\times10^{11}$ 个组态振幅（第 14 章算过）——存储即超 TB，ED 不可行。

**MPS 参数**：

$$L\cdot d\cdot\chi^2 = 20\times4\times(4\times10^3)^2 = 20\times4\times1.6\times10^7 = 1.28\times10^9$$

——十亿量级（GB 级存储、现代单机可跑），压缩比 $\sim10^2$。

**为什么不掉精度**：CAS 的指数维数里，绝大多数组态是"高激发的杂草"——真实 CAS 波函数的 Schmidt 谱（跨轨道二分）指数衰减（第 18 章的活性空间本来就是这个物理：**静态相关的纠缠是有限范围的**），$\chi = 4000$ 足以把弃权压到 $10^{-8}$ 以下。三重保险：(i) 好量子数（$N, S, S_z$，对称 MPS）砍掉块结构冗余；(ii) 轨道排序让纠缠短程（第 5 节）；(iii) 能量对波函数误差是**二阶**的（变分原理：$\delta E \sim \lvert\delta\Psi\rvert^2 \times$ 能隙）——弃权 $10^{-8}$ 对应能量 $10^{-16}$ 级安全裕度。**对照第 14 章的教训**：指数墙的本质是"基态信息含量"（自检问题 2 的量子优越性叙述）；而活性空间波函数的实际信息量（熵）远低于其所在空间的维度——MPS 按信息量付钱，不按维度付钱。

</details>

## 参考

- S. R. White, Phys. Rev. Lett. 69, 2863 (1992) / Phys. Rev. B 48, 10345 (1993)：DMRG 的原始文献。
- U. Schollwöck, Ann. Phys. 326, 96 (2011)：《DMRG in the age of matrix product states》——本章至第 5 节的圣经级综述。
- M. B. Hastings, J. Stat. Mech. P08024 (2007)：一维面积律的严格证明。
- G. Vidal / Calabrese–Cardy 的纠缠熵综述：临界标度 $S = (c/3)\ln\ell$ 与费米面标度（Gioev–Klich 2006）。
- G. K.-L. Chan & S. Sharma, Annu. Rev. Phys. Chem. 62, 465 (2011)：量子化学 DMRG（轨道作格点、排序、CAS-DMRG）。
- R. Orús, Nat. Rev. Phys. 1, 538 (2019)：张量网络总览（PEPS/MERA，第 6 节）。
