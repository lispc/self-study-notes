# 扭量弦论、现代振幅与天球全息导览

> **路线图位置**：弦论、共形场论与扭量几何 · 第二部分（扭量理论）· 第 5 章
> **前置知识**：[第 1 章 2D CFT](./01-two-dimensional-cft.md)、[第 3 章 扭量空间与 Penrose 变换](./03-twistor-space-penrose-transform.md)、[第 4 章 Ward 对应与非线性引力子](./04-ward-correspondence-nonlinear-graviton.md)、[QFT 第 7 阶段（旋量螺旋度与 $\mathcal{N}=4$ SYM）](../../qft-sm/docs/stage-07-amplitudes/02-n4-sym-hydrogen-atom.md)、[代数几何第 11 章（Calabi–Yau 条件）](../../algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)。
> **学习目标**：掌握**半傅里叶变换**如何把动量空间的旋量螺旋度 $(\lambda_A, \tilde\lambda_{A'})$ 直接翻译成扭量变量 $Z = (\lambda_A, \mu^{A'})$；亲眼见证 **Witten（2003）的惊天发现**——Parke–Taylor MHV 振幅在超扭量空间 $\mathbb{CP}^{3|4}$ 中严格支集于一条次数 $d=1$ 的直线（而 $\mathrm{N}^k\mathrm{MHV}$ 支集于次数 $d=k+1$ 的全纯曲线！）；理解超 Calabi–Yau 条件 $c_1(\mathbb{CP}^{3|4}) = 4 - 4 = 0$、**RSV 扭量弦公式**、动量扭量与振幅多面体，以及最新前沿——**天球全息（Celestial Holography）与 $w_{1+\infty}$ 对称性**！

---

## 1. 一句话总结

**2003 年 Edward Witten 把沉寂近三十年的扭量理论与微扰规范场论炸出了一道惊雷：只需对旋量螺旋度做一次“半傅里叶变换”，看似由几千张费曼图拼成的 $\mathcal{N}=4$ 超对称 Yang–Mills 树图散射振幅，竟然整整齐齐地躺在超 Calabi–Yau 扭量空间 $\mathbb{CP}^{3|4}$ 的全纯代数曲线上——而它的当代回响天球全息，更把软引力子定理的无穷塔直接锁回了上一章 Penrose 非线性引力子的 $w_{1+\infty}$ 几何！**

---

## 2. 半傅里叶变换：从动量空间直通扭量空间

在[QFT 第 7 阶段 7.1](../../qft-sm/docs/stage-07-amplitudes/01-spinor-helicity-parke-taylor.md)里，一个无质量粒子的四动量被拆成一对二分量旋量：$p_{AA'} = \lambda_A \tilde\lambda_{A'}$。

在实分裂号差 $(+,+,-,-)$（称为 **Klein 号差**）下，$\lambda_A$ 与 $\tilde\lambda_{A'}$ 是**互相独立的实二分量旋量**！因此我们可以**只对 $\tilde\lambda_{A'}$ 做二维傅里叶变换**，把 $\lambda_A$ 原封不动留下来——这就是 Witten 的**半傅里叶变换（half-Fourier transform）**：

$$\boxed{\;\widetilde{\mathcal{A}}(\lambda_A, \mu^{A'}) := \int \mathrm{d}^2\tilde\lambda_{A'}\;\exp\!\big(i\,\mu^{A'}\tilde\lambda_{A'}\big)\,\mathcal{A}(\lambda_A, \tilde\lambda_{A'}),\;}$$

其中共轭变量 $Z^\alpha := (\lambda_A, \mu^{A'}) \in \mathbb{R}^4$ 正是**（对偶）扭量变量**！（检验：共形缩放 $\lambda \mapsto t\lambda,\; \tilde\lambda \mapsto t^{-1}\tilde\lambda$ 保持动量 $p = \lambda\tilde\lambda$ 不变，此时积分测度把共轭变量同步缩放为 $\mu \mapsto t\mu$！故 $Z = (\lambda_A, \mu^{A'}) \mapsto t Z$，完美落在射影扭量空间 $\mathbb{RP}^3$ / $\mathbb{CP}^3$ 上！）

**立刻验证它与 Penrose 关联关系的兼容性！**
对平面波 $e^{i p\cdot x} = e^{i x^{AA'}\lambda_A\tilde\lambda_{A'}}$ 做半傅里叶变换：

$$\int \mathrm{d}^2\tilde\lambda_{A'}\;\exp\!\Big(i\,\big(\mu^{A'} + x^{AA'}\lambda_A\big)\tilde\lambda_{A'}\Big) = (2\pi)^2\,\delta^{(2)}\!\big(\mu^{A'} + x^{AA'}\lambda_A\big)!$$

这正是**支持在关联方程 $\mu^{A'} = -x^{AA'}\lambda_A$ 上的狄拉克 $\delta$-函数**！（对偶扭量记号下即[第 3 章](./03-twistor-space-penrose-transform.md)的 $\omega^A = ix^{AA'}\pi_{A'}$！）而且算符替换 $\tilde\lambda_{A'} \leftrightarrow -i\frac{\partial}{\partial\mu^{A'}}$ 直接把 $\mathrm{SU}(2,2)$ 共形生成元全部变成 $\mathbb{CP}^3$ 上的**一阶线性矢量场** $Z^\alpha \frac{\partial}{\partial Z^\beta}$！

---

## 3. Parke–Taylor MHV 振幅的扭量几何奇迹

现在对 $n$ 胶子树图 **MHV（最大违背螺旋度）振幅**（[QFT 7.1](../../qft-sm/docs/stage-07-amplitudes/01-spinor-helicity-parke-taylor.md)）施展半傅里叶变换！

在动量空间里，携带全部动量守恒 $\delta^{(4)}\!\left(\sum_{r=1}^n \lambda_r^A\tilde\lambda_r^{A'}\right)$ 的 $n$ 胶子 MHV 振幅（第 $i, j$ 号负螺旋度，其余全正螺旋度）只有一行：

$$\mathcal{A}_n^{\mathrm{MHV}} = \delta^{(4)}\!\left(\sum_{r=1}^n \lambda_r\tilde\lambda_r\right) \frac{\langle i j \rangle^4}{\langle 12\rangle \langle 23\rangle \cdots \langle n1\rangle}.$$

**见证奇迹的 4 行计算！** 先把动量守恒 $\delta^{(4)}$ 写成四维傅里叶积分 $\int \frac{\mathrm{d}^4 x}{(2\pi)^4}\exp\!\left(i x^{AA'}\sum_{r=1}^n \lambda_{r,A}\tilde\lambda_{r,A'}\right)$；注意到后面的 Parke–Taylor 分式**完全只依赖 $\lambda_r$、毫不依赖 $\tilde\lambda_r$**！因此可以直接对每个 $\tilde\lambda_r$ 独立做半傅里叶变换：

$$\widetilde{\mathcal{A}}_n^{\mathrm{MHV}}(Z_1, \dots, Z_n) = \frac{\langle ij\rangle^4}{\langle 12\rangle\cdots\langle n1\rangle} \int \mathrm{d}^4 x \prod_{r=1}^n \int \mathrm{d}^2\tilde\lambda_r\,\exp\!\Big(i\big(\mu_r^{A'} + x^{AA'}\lambda_{r,A}\big)\tilde\lambda_{r,A'}\Big)$$

$$= \frac{\langle ij\rangle^4}{\langle 12\rangle\cdots\langle n1\rangle} \int \mathrm{d}^4 x \prod_{r=1}^n \delta^{(2)}\!\big(\mu_r^{A'} + x^{AA'}\lambda_{r,A}\big)!$$

**盯着最后的乘积看！** 什么时候被积函数不为零？**当且仅当存在某个共同的时空点 $x$，使得所有 $n$ 个粒子的扭量点 $Z_1, Z_2, \dots, Z_n \in \mathbb{CP}^3$ 全部落在关联方程 $\mu_r^{A'} = -x^{AA'}\lambda_{r,A}$ 所定义的那同一条射影直线 $L_x \cong \mathbb{CP}^1 \subset \mathbb{CP}^3$ 上！**

> **MHV 共线性定理（Witten，2003）**：
> - 所有 $n$ 胶子 MHV 树图振幅在扭量空间中**严格为零**，除非 $n$ 个扭量点 $Z_1, \dots, Z_n$ **共线**（落在同一条次数 **$d = 1$** 的直线 $\mathbb{CP}^1 \subset \mathbb{CP}^3$ 上）！
> - **一般 $\mathrm{N}^k\mathrm{MHV}$ 树图振幅**（含 $k+2$ 个负螺旋度胶子）：严格支集在一条次数 **$d = k + 1$** 的全纯代数曲线（亏格 $g=0$ 的有理曲线）上！
> - 更一般地，**$L$ 圈**振幅支集在亏格 $g \le L$、次数 $d = k + 1 + L$ 的代数曲线上！

（**为什么 $\mathcal{N} = 4$ 超对称在这里自己跳出来了？** 若给每个扭量补上 $4$ 个反交换 Grassmann 坐标 $\psi^a$（$a = 1, 2, 3, 4$），把超多重态（$g^+, \psi^a, \phi^{ab}, \tilde\psi_a, g^-$）全部打包进单个**超扭量** $\mathcal{Z} = (\lambda_A, \mu^{A'}; \psi^a) \in \mathbb{CP}^{3|4}$，那么分子上的 $\langle ij\rangle^4$ 连同所有超伴子 MHV 振幅，全被一键吞进了 $8$ 维 Grassmann 守恒 $\delta^{(0|8)}\!\big(\sum_r \lambda_r^A \psi_r^a\big)$！在 $\mathbb{CP}^{3|4}$ 上连负/正螺旋度的区分都彻底蒸发了！）

---

## 4. Witten 扭量弦论、超 Calabi–Yau 与 RSV 公式

看到 $n$ 个外部粒子的振幅支集在 $\mathbb{CP}^{3|4}$ 的次数 $d = k + 1$ 全纯曲线上，Witten 立刻认出：**这就是某种拓扑弦论的 D-瞬子！**

### 4.1 为何 $\mathbb{CP}^{3|4}$ 恰好是超 Calabi–Yau 流形？

回忆[代数几何第 11 章](../../algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)：拓扑 B 模型弦论能够一致无反常地定义在一个目标空间上，**要求目标空间满足 Calabi–Yau 条件 $c_1(TX) = 0$！**

在普通复射影空间 $\mathbb{CP}^3$ 上，由[拓扑学第 6 章](../../topology/docs/06-characteristic-classes-chern-weil.md)知 $c_1(\mathbb{CP}^3) = (3 + 1)H = 4H \ne 0$（不是 CY！）。但是一旦加上 **$4$ 个费米（奇）方向**进入超射影空间 $\mathbb{CP}^{3|4}$，超切丛的 Euler 序列变为 $0 \to \mathcal{O} \to \mathcal{O}(1)^{\oplus 4} \oplus \Pi\mathcal{O}(1)^{\oplus 4} \to T\mathbb{CP}^{3|4} \to 0$，由于费米丛贡献的 Chern 类在超行列式里取**倒数**！

$$\boxed{\;c\big(T\mathbb{CP}^{3|4}\big) = \frac{(1 + H)^4}{(1 + H)^4} = 1 \implies c_1\big(T\mathbb{CP}^{3|4}\big) = (4 - 4)\,H = 0!}$$

**$\mathcal{N} = 4$ 超对称不是拍脑袋选的——恰是让扭量空间变成超 Calabi–Yau 流形的唯一数目 $\mathcal{N} = 4$！**（检验一般 $\mathbb{CP}^{3|\mathcal{N}}$：$c_1 = (4 - \mathcal{N})H$，唯独 **$\mathcal{N} = 4$** 时 $c_1 = 0$！）

### 4.2 RSV 公式（2004）：一口气写出全部树图振幅！

在 $\mathbb{CP}^{3|4}$ 的拓扑 B 模型中，把 $n$ 个外部胶子放在包裹次数 $d$ 全纯有理曲线 $\mathcal{Z}(\sigma) = \sum_{m=0}^d A_m \sigma^m$（$\sigma \in \mathbb{CP}^1$ 为世界面坐标！）的 D1-瞬子上，直接算世界面关联函数，得到震撼人心的 **Roiban–Spradlin–Volovich（RSV）公式**：

$$\mathcal{A}_{n, k}^{\text{tree}} = \int \frac{\mathrm{d}^{4(d+1)|4(d+1)} A}{\mathrm{GL}(2,\mathbb{C})} \prod_{r=1}^n \frac{\mathrm{d}\sigma_r}{\sigma_r - \sigma_{r+1}}\; \bar\delta^{3|4}\!\big(\mathcal{Z}_r,\, \mathcal{Z}(\sigma_r)\big)!$$

（注意被积函数里循环乘积 $\frac{1}{(\sigma_1-\sigma_2)(\sigma_2-\sigma_3)\cdots(\sigma_n-\sigma_1)}$ 正是自由手性费米子在 $\mathbb{CP}^1$ 上的电流关联函数——当 $d=1$ 取 $\sigma_r = \lambda_r$ 时，它**原样退化为 Parke–Taylor 分母 $\frac{1}{\langle 12\rangle\cdots\langle n1\rangle}$！**）

> **局限与后续突破（Ambitwistor 弦论，Mason–Skinner 2013）**：Witten 的原始扭量弦论在**圈图**层面混入了不需要的**共形超引力**态（源于 $\mathbb{CP}^{3|4}$ 拓扑 B 模型的闭弦扇区）。后来 Mason 与 Skinner 改用 **Ambitwistor 空间**（所有复化光线的空间 $\mathbb{A} \subset \mathbb{PT}\times\mathbb{PT}^*$, 满足 $Z\cdot W = 0$），构造出的 **Ambitwistor 弦论**彻底消除了共形超引力污染，并在树图上直接导出 **Cachazo–He–Yuan（CHY）散射方程公式**（对一切维度 $D$ 的 Yang–Mills 和 Einstein 引力同时成立！）。

---

## 5. 动量扭量与天球全息前沿（Celestial Holography）

### 5.1 动量扭量（Hodges，2009）：把对偶共形对称变成明线

在[QFT 7.2](../../qft-sm/docs/stage-07-amplitudes/02-n4-sym-hydrogen-atom.md)中提到过，平面 $\mathcal{N}=4$ SYM 除了通常的共形对称，还拥有一套隐藏的**对偶共形对称**（作用于**对偶区域坐标** $p_r = x_{r+1} - x_r$！）。
Andrew Hodges 的天才想法是：**干脆把普通的关联关系搬到对偶坐标 $x_r$ 上！** 定义**动量扭量（momentum twistor）** $Z_r := (\lambda_{r,A},\; \mu_r^{A'} := x_r^{AA'}\lambda_{r,A})$：
- 动量守恒 $\sum p_r = 0$ 与所有粒子壳上条件 $p_r^2 = 0$ **自动、无约束地恒等成立**！
- 对偶共形对称性 $\mathrm{SL}(4,\mathbb{C})$ 变成简单的线性矩阵乘法！
- 这正是现代 **正 Grassmannian** 与 **振幅多面体（Amplituhedron）**（Arkani-Hamed & Trnka，2013）的直接工作空间！

### 5.2 天球全息与 $w_{1+\infty}$ 对称性（2021 至今）

近几年扭量理论与量子引力碰撞出了最耀眼的新火花——**天球全息（Celestial Holography）**！
核心做法只有一步：四维渐近平坦时空中任何无质量粒子的方向都在无穷远夜空的天球 $S^2 \cong \mathbb{CP}^1$ 上对应一点 $(z, \bar z)$（即旋量 $\lambda_A = \sqrt{\omega}(1, z)$！），把能量 $\omega$ 做一次 **Mellin 变换**：

$$\widetilde{\mathcal{A}}_{\Delta_1, \dots, \Delta_n}(z_i, \bar z_i) := \int_0^\infty \prod_{r=1}^n \frac{\mathrm{d}\omega_r}{\omega_r}\,\omega_r^{\Delta_r}\,\mathcal{A}_n(\omega_r, z_r, \bar z_r)!$$

奇迹发生了：
1. 四维 Lorentz 群 $\mathrm{SL}(2,\mathbb{C})$ 正好是夜空天球 $\mathbb{CP}^1$ 上的**二维 Möbius 共形变换群**！因此 Mellin 变换后的散射振幅精确满足 **2D 天球 CFT 关联函数**的全部共形变换律（共形维数 $\Delta_r = 1 + i\lambda_r$ 连续！）；
2. **引力软定理的无穷塔 = $w_{1+\infty}$ 对称代数！** Guevara–Himwich–Pate–Strominger（2021）在检查正螺旋度软引力子（共形维数 $\Delta = 1, 0, -1, -2, \dots$）的天球 OPE 时，算出它们的模式代数竟然精确闭合成自对偶引力的 **$w_{1+\infty}$ 楔代数**！
3. **重逢 Penrose 非线性引力子！** Strominger 随后指出：这组无穷维 $w_{1+\infty}$ 对称性的几何本体，恰恰就是上一章（[第 4 章](./04-ward-correspondence-nonlinear-graviton.md)）Penrose 非线性引力子扭量空间 $\mathcal{PT}$ 纤维上保 $\mathcal{O}(2)$ 全纯辛形式 $\mu$ 的**全纯保面积微分同胚群**！半个世纪前 Penrose 播下的几何种子，终于在 2020 年代的渐近平坦全息引力里开出了满山繁花。

---

## 小结

- **半傅里叶变换**：只对 $\tilde\lambda_{A'}$ 傅里叶变换就把动量空间旋量螺旋度变成扭量空间变量 $Z = (\lambda_A, \mu^{A'})$，并把平面波变成支集在关联方程上的 $\delta$-函数。
- **MHV 共线性与 RSV 公式**：$n$ 胶子 MHV 振幅支集于 $\mathbb{CP}^{3|4}$ 中次数 $d=1$ 的直线（$\mathrm{N}^k\mathrm{MHV}$ 支集于次数 $d=k+1$ 曲线）；唯独 **$\mathcal{N}=4$** 使 $c_1(\mathbb{CP}^{3|4}) = 4 - 4 = 0$（超 Calabi–Yau），允许拓扑 B 模型给出 RSV 全树图公式。
- **当代前沿**：Ambitwistor 弦论消除了共形超引力污染并产出 CHY 方程；动量扭量催生了正 Grassmannian 与振幅多面体；天球全息通过 Mellin 变换将 4D 散射振幅译成 2D 天球 CFT，其软引力子无穷塔重逢 Penrose 非线性引力子的 $w_{1+\infty}$ 对称性！

---

## 自检问题

1. **用半傅里叶变换 $\widetilde{f}(\lambda, \mu) = \int\mathrm{d}^2\tilde\lambda\, e^{i\mu^{A'}\tilde\lambda_{A'}} f(\lambda, \tilde\lambda)$ 直接验证：平移算符 $P_{AA'} = \lambda_A\tilde\lambda_{A'}$ 与特殊共形生成元 $K^{AA'} = \frac{\partial^2}{\partial\lambda_A\partial\tilde\lambda_{A'}}$ 在扭量空间里都变成一阶线性微分算符！**

<details markdown="1">
<summary>点击显示答案</summary>

在半傅里叶变换下，有两个基础算符词典（由分部积分直接得出）：
- $\tilde\lambda_{A'} \;\longleftrightarrow\; -i\frac{\partial}{\partial\mu^{A'}}$；
- $\frac{\partial}{\partial\tilde\lambda_{A'}} \;\longleftrightarrow\; -i\mu^{A'}$！

1. **平移算符 $P_{AA'} = \lambda_A \tilde\lambda_{A'}$**：在扭量空间立刻化为纯粹的**一阶线性微分算符**：

$$P_{AA'} = -i\,\lambda_A\,\frac{\partial}{\partial\mu^{A'}}!$$

2. **特殊共形生成元 $K^{AA'} = \frac{\partial^2}{\partial\lambda_A\partial\tilde\lambda_{A'}}$**：在动量空间里原本是笨重的二阶微分算符，在扭量空间立刻降阶为**一阶线性微分算符**：

$$K^{AA'} = -i\,\mu^{A'}\,\frac{\partial}{\partial\lambda_A}!$$

合并 $P, K, L, \tilde L, D$ 全体 $15$ 个四维共形生成元，它们统统变成了 $4\times 4$ 无迹矩阵 $Z^\alpha\frac{\partial}{\partial Z^\beta} - \frac{1}{4}\delta^\alpha_\beta Z^\gamma\frac{\partial}{\partial Z^\gamma} \in \mathfrak{sl}(4,\mathbb{C})$！这就是扭量空间将非线性共形对称“线性化”的代数奇迹！

</details>

2. **直接检查：在 4D $\mathcal{N} = 4$ SYM 中，为什么超扭量空间 $\mathbb{CP}^{3|\mathcal{N}}$ 的超 Calabi–Yau 条件 $c_1(T\mathbb{CP}^{3|\mathcal{N}}) = 0$ 独独选中了 $\mathcal{N} = 4$（既不是 $\mathcal{N} = 1, 2$ 也不是 $\mathcal{N} = 8$）？**

<details markdown="1">
<summary>点击显示答案</summary>

由超射影空间的 Euler 序列：

$$0 \longrightarrow \mathcal{O} \longrightarrow \mathcal{O}(1)^{\oplus 4} \oplus \Pi\mathcal{O}(1)^{\oplus \mathcal{N}} \longrightarrow T\mathbb{CP}^{3|\mathcal{N}} \longrightarrow 0,$$

其中 $\Pi$ 表示反转 Grassmann 奇偶性（费米子丛）。由于超行列式（Berezinian）定义 $\operatorname{Ber}(A \oplus \Pi B) = \det(A)/\det(B)$，故第一 Chern 类（等于 Berezinian 线丛的 $c_1$！）为：

$$c_1\big(T\mathbb{CP}^{3|\mathcal{N}}\big) = 4\, c_1(\mathcal{O}(1)) - \mathcal{N}\, c_1(\mathcal{O}(1)) = (4 - \mathcal{N})\, H!$$

要使它为零（即拓扑 B 模型在目标空间上无反常、存在处处非零全局全纯超体积形式 $\Omega = \mathrm{D}^{3|\mathcal{N}}\mathcal{Z}$），**充要条件正是 $\mathcal{N} = 4$！**（检验超体积形式 $\Omega = \varepsilon_{\alpha\beta\gamma\delta} Z^\alpha\mathrm{d}Z^\beta\mathrm{d}Z^\gamma\mathrm{d}Z^\delta\,\mathrm{d}\psi^1\cdots\mathrm{d}\psi^{\mathcal{N}}$ 的缩放权重：玻色子部分缩放 $\lambda^{+4}$；因 Berezin 微分 $\mathrm{d}(\lambda\psi) = \lambda^{-1}\mathrm{d}\psi$，费米子部分缩放 $\lambda^{-\mathcal{N}}$！总权重为 $4 - \mathcal{N}$，恰在 $\mathcal{N} = 4$ 时权重为 $0$、射影良定！）

</details>

3. **解释为什么 $n$ 胶子 MHV 振幅在扭量空间中是“共线”的（所有点落在次数 $d=1$ 直线上），而最简的 3 胶子 $\overline{\mathrm{MHV}}$ 振幅（两个正、一个负，$(+,+,-)$）却对应三点共在 $\tilde\lambda$ 一侧（即 $\lambda_1 \propto \lambda_2 \propto \lambda_3$）！**

<details markdown="1">
<summary>点击显示答案</summary>

对于 3 胶子 $\overline{\mathrm{MHV}}$（$++-$）振幅，动量守恒 $\lambda_1\tilde\lambda_1 + \lambda_2\tilde\lambda_2 + \lambda_3\tilde\lambda_3 = 0$ 在复化或 Klein 号差下允许 $\langle 12\rangle = \langle 23\rangle = \langle 31\rangle = 0$（即三个 $\lambda_r$ **全部互相成比例**！），此时 $[12], [23], [31]$ 仍可非零，振幅为 $\frac{[12]^3}{[23][31]}$！

把 $\lambda_1 \propto \lambda_2 \propto \lambda_3$ 代入扭量坐标 $Z_r = (\lambda_r, \mu_r)$ 看几何位置：三个点在 $\mathbb{CP}^3$ 中具有**相同的 $\lambda$-投影**，因此它们落在**同一条以 $\lambda_0$ 为标签的 $\mathbb{CP}^2_\mu$（实际是一条次数为 $0$ 退化的直线）**里；若换到对偶扭量空间 $\mathbb{PT}^*$（对 $\lambda$ 做傅里叶变换），它恰是 $\overline{\mathrm{MHV}}$ 的 $d = 1$ 直线！因此 MHV（$d=1$）与 $\overline{\mathrm{MHV}}$（$d^*=1$）在扭量世界里互为完美镜像！

</details>

4. **在天球全息的 Mellin 变换中，把无质量粒子四动量写成天球坐标 $p^\mu(\omega, z, \bar z) = \omega\big(1 + z\bar z,\; z + \bar z,\; -i(z - \bar z),\; 1 - z\bar z\big)$。请验证：(a) $p^2 = 0$（严格类光！）；(b) 天球 $\mathbb{CP}^1$ 上的 Möbius 变换 $z \mapsto \frac{az+b}{cz+d}$（$ad-bc=1$）恰好对应四维 Lorentz 变换，并把能量 $\omega$ 按 $\omega \mapsto \lvert cz+d\rvert^2 \omega$ 缩放！**

<details markdown="1">
<summary>点击显示答案</summary>

**(a) 验证类光**：用 $(+,-,-,-)$ 号差计算（$(z+\bar z)^2 + (-i(z-\bar z))^2 = 4z\bar z$）：

$$p^2 = \omega^2\Big[(1 + z\bar z)^2 - 4z\bar z - (1 - z\bar z)^2\Big] = \omega^2\Big[4z\bar z - 4z\bar z\Big] \equiv 0!$$

**(b) 验证 Lorentz 变换与能量缩放**：写回 $2\times 2$ Hermitian 矩阵 $p^{AA'} = \omega\begin{pmatrix} 1 \\ z \end{pmatrix}\begin{pmatrix} 1 & \bar z \end{pmatrix} = \omega\begin{pmatrix} 1 & \bar z \\ z & z\bar z \end{pmatrix}$！左乘 $g = \begin{pmatrix} d & c \\ b & a \end{pmatrix} \in \mathrm{SL}(2,\mathbb{C})$、右乘 $g^\dagger$：

$$g\begin{pmatrix} 1 \\ z \end{pmatrix} = \begin{pmatrix} cz + d \\ az + b \end{pmatrix} = (cz + d)\begin{pmatrix} 1 \\ \frac{az+b}{cz+d} \end{pmatrix}!$$

因此矩阵变换为：

$$g\, p(\omega, z, \bar z)\, g^\dagger = \big(\omega\lvert cz+d\rvert^2\big)\begin{pmatrix} 1 \\ z' \end{pmatrix}\begin{pmatrix} 1 & \bar z' \end{pmatrix} = p\big(\lvert cz+d\rvert^2\omega,\; z',\; \bar z'\big)!$$

由于 $g \in \mathrm{SL}(2,\mathbb{C})$ 正是四维 Lorentz 群的雙覆盖，故能量确实精确按 $\omega' = \lvert cz+d\rvert^2\omega$ 缩放——代入 Mellin 变换积分测度 $\omega^{\Delta-1}\mathrm{d}\omega$ 立即吐出标准的二维共形主算符缩放因子 $\lvert cz+d\rvert^{-2\Delta}$！

</details>

5. **结合本章第 3 节与第 4 节，解释为什么说 Witten 的 RSV 扭量弦论在概念上为 Penrose 留下的“googly 问题”指了一条意想不到的新出路（提示：不再局限于自对偶扇区，而是在 $\mathrm{N}^k\mathrm{MHV}$ 上统一囊括正负两类螺旋度）？**

<details markdown="1">
<summary>点击显示答案</summary>

经典的 Penrose 非线性引力子与 Ward 对应只把**单个自对偶扇区**（全正或全负螺旋度，对应 MHV 之前的简单结构）译成了纯复几何；一旦把两种螺旋度混在一起（完整非线性 Einstein 或完整 Yang–Mills 方程），单个 $\mathbb{CP}^3$ 的复结构形变就束手无策了——这就是 googly 问题。

Witten 扭量弦论与 RSV 公式则跳出了“解经典场方程”的旧框，直接从**微扰 $S$-矩阵（散射振幅）**入手：
- 纯自对偶扇区（MHV，$k=0$）对应次数 $d = 1$ 的直线；
- **混入任意多个反螺旋度粒子（$\mathrm{N}^k\mathrm{MHV}$）不再需要抛弃扭量空间！** 它只需顺着同一张公式把全纯曲线的**次数从 $d=1$ 升到 $d = k + 1$**，所有正负螺旋度散射振幅就在超扭量空间 $\mathbb{CP}^{3|4}$ 上一锅端出来了！（而随后的 Ambitwistor 弦论更进一步把这一思想成功推广到了**完整的爱因斯坦引力**树图散射振幅。）

</details>

---

## 参考

- E. Witten, *Perturbative Gauge Theory as a String Theory in Twistor Space*, Commun. Math. Phys. 252 (2004), 189–258 [hep-th/0312171]（划时代经典原著，极清晰可读）。
- T. Adamo, *Lectures on Twistor Theory*, arXiv:1712.02196（§4–§6 覆盖 RSV、Ambitwistor 弦论与扭量作用量）。
- H. Elvang & Y.-t. Huang, *Scattering Amplitudes in Gauge Theory and Gravity*, Cambridge University Press (2015), Ch. 4–5（现代振幅与动量扭量）。
- S. Pasterski, *Lectures on Celestial Amplitudes*, Eur. Phys. J. C 81 (2021), 1062 [arXiv:2108.04801]（天球全息与 $w_{1+\infty}$ 入门首选）。
