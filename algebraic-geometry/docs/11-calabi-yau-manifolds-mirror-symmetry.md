# Calabi–Yau 流形与镜像对称入门

> **路线图位置**：代数几何 · 第四部分（复几何与弦论/扭量几何基础）· 第 11 章
> **前置知识**：[第 9 章 复流形、全纯向量丛与层上同调](./09-complex-manifolds-sheaves-cohomology.md)、[第 10 章 Kähler 几何、Hodge 分解与 Hodge 菱形](./10-kahler-geometry-hodge-theory.md)、[拓扑学第 6 章 示性类与 Chern–Weil 理论](../../topology/docs/06-characteristic-classes-chern-weil.md)。
> **学习目标**：掌握 Calabi–Yau 流形的四重等价刻画（$c_1=0$、$K_X\cong\mathcal{O}_X$、Yau Ricci 平坦度规、和乐群 $\subseteq\mathrm{SU}(n)$）；熟记 1–2 维分类（$T^2$、$T^4$、K3 曲面）并**完整手算五次 Calabi–Yau 三维流形 $\mathbb{CP}^4[5]$ 的 $c_1=0, c_2=10H^2, c_3=-40H^3, \chi=-200, h^{1,1}=1, h^{2,1}=101$**；理解**镜像对称（Mirror Symmetry）**如何旋转 Hodge 菱形并震撼地破解有理曲线枚举难题（$2875, 609250, 317206375, \dots$），以及 SYZ $T$-对偶与同调镜像对称的几何直觉。

---

## 1. 一句话总结

**Calabi–Yau 流形是带有 Ricci 平坦度规的紧 Kähler 流形——丘成桐证明了一个纯拓扑条件 $c_1(X) = 0$ 就足以担保这个爱因斯坦真空解的存在；而在三维时，它不仅成为[超弦紧化](../../string-twistor/docs/09-calabi-yau-compactification-ads-cft.md)隐藏 6 个额外维度的完美舞台，更催生了震动数学界的镜像对称奇迹：成对出现的流形交换 $h^{1,1} \leftrightarrow h^{2,1}$，把极端艰难的枚举几何化成了轻松的周期积分微分方程！**

---

## 2. Calabi–Yau 流形的四重等价刻画

设 $X$ 是一个紧 Kähler $n$-流形（配 Kähler 形式 $\omega$）。在复几何中，**Ricci 形式** $\rho := -i\,\partial\bar\partial\ln\det(h_{i\bar j})$ 是 Ricci 曲率张量伴随的实 $(1,1)$-形式，而且由 Chern–Weil 理论（[拓扑学第 6 章](../../topology/docs/06-characteristic-classes-chern-weil.md)）恰好代表**第一 Chern 类**（差 $2\pi$ 因子）：

$$\left[\frac{\rho}{2\pi}\right] = c_1(TX) \in H^2(X, \mathbb{R})!$$

**Calabi 猜想（1954 提出，丘成桐 1978 年完整证明，获 1982 年菲尔兹奖）**：在紧 Kähler 流形 $X$ 上，给定**任何**代表 $c_1(TX)$ 的实闭 $(1,1)$-形式 $\rho'$，在每一个 Kähler 类 $[\omega]$ 中都存在**唯一**的 Kähler 度规 $\omega' = \omega + i\partial\bar\partial\varphi$，使其 Ricci 形式恰好等于 $\rho'$！（证明核心是求解高度非线性的[**复 Monge–Ampère 方程**](../../analysis-pde/docs/11-complex-monge-ampere-yau-calabi-conjecture.md) $\det(h_{i\bar j} + \partial_i\partial_{\bar j}\varphi) = e^F \det(h_{i\bar j})$ 的先验估计！）

特别地，取 $\rho' = 0$，我们得到 **Calabi–Yau（CY）流形的四重等价刻画**（一般再要求单连通或 $h^{p,0}=0$ 对 $0\lt p\lt n$，排除复环面等可约情况）：

| 视角 | 条件表述 | 为何重要 |
| --- | --- | --- |
| **1. 拓扑** | 第一 Chern 类为零 **$c_1(TX) = 0$** | 极其容易用代数几何/示性类检验（如 $\mathbb{CP}^n[n+1]$！） |
| **2. 复几何** | 典范线丛平凡 **$K_X := \Omega^n_X \cong \mathcal{O}_X$** | 存在全局**处处非零全纯 $n$-形式 $\Omega$**（$h^{n,0} = 1$！） |
| **3. 微分几何（Yau 定理）** | 每个 Kähler 类中存在唯一 **Ricci 平坦 Kähler 度规**（$R_{i\bar j} = 0$） | 直接解出弦论紧化所需的**真空 Einstein 方程**！ |
| **4. 群论 / 物理** | 黎曼和乐群 $\operatorname{Hol}(g) \subseteq \mathrm{SU}(n)$ | 存在**协变常旋量 $\nabla\eta = 0$**，精确保留四维 $\mathcal{N}=1$ 超对称！ |

（注意：虽然 Yau 定理严格证明了 Ricci 平坦度规在如 $\mathbb{CP}^4[5]$ 上**存在唯一**，但人类至今**写不出任何紧致非平凡 CY 三维流形的显式解析度规表达式**！这反而让拓扑/代数工具显得更加神奇。）

---

## 3. 低维分类与明星算例：五次 Calabi–Yau 三维流形 $\mathbb{CP}^4[5]$

### 3.1 一维与二维 Calabi–Yau 流形

- **$n = 1$（CY 1-流形）**：由 Gauss–Bonnet $c_1 = \chi = 2 - 2g = 0 \implies g = 1$，**唯一**就是复环面 $T^2 = \mathbb{C}/\Lambda$（即**椭圆曲线**，如平面三次曲线 $\mathbb{CP}^2[3]$）！
- **$n = 2$（CY 2-流形）**：恰好只有两类——复环面 $T^4$（和乐群平凡）与 **K3 曲面**（单连通，和乐群精确为 $\mathrm{SU}(2)$，代表作 $\mathbb{CP}^3[4]$）！所有 K3 曲面在微分同胚意义下完全同胚，且共享同一 Hodge 菱形（[第 10 章](./10-kahler-geometry-hodge-theory.md)自检题 3 算出：$h^{1,1}=20, h^{2,0}=h^{0,2}=1, \chi = 24$）。

### 3.2 三维 CY 明星：五次超曲面 $X = \mathbb{CP}^4[5]$ 完整计算！

考虑 $\mathbb{CP}^4$ 中由任意光滑 $5$ 次齐次多项式定义的超曲面，最经典的是 **Fermat 五次超曲面**：

$$X := \big\{[Z_0\colon Z_1\colon Z_2\colon Z_3\colon Z_4] \in \mathbb{CP}^4 \colon Z_0^5 + Z_1^5 + Z_2^5 + Z_3^5 + Z_4^5 = 0\big\}.$$

它是一个紧复 $3$-流形（实 $6$ 维——恰好补足 $10 - 4 = 6$ 个额外维度！）。用[拓扑学第 6 章](../../topology/docs/06-characteristic-classes-chern-weil.md)的伴随公式**逐项展开 $c(TX)$ 到 $H^3$ 阶**（记 $H = c_1(\mathcal{O}(1))\rvert_X$，因 $\dim_{\mathbb{C}} X = 3$ 故 $H^4 = 0$）：

$$c(TX) = \frac{(1 + H)^5}{1 + 5H} = \big(1 + 5H + 10H^2 + 10H^3 + \cdots\big)\big(1 - 5H + 25H^2 - 125H^3 + \cdots\big).$$

逐阶乘开核对每一项系数：
- **$H^0$ 项**：$1$；
- **$H^1$ 项**：$5 - 5 = 0 \implies$ **$c_1(TX) = 0$！**（确认 $X$ 是 Calabi–Yau 3-流形！）
- **$H^2$ 项**：$10 - 5\cdot 5 + 25 = 10 - 25 + 25 = 10 \implies$ **$c_2(TX) = 10H^2$**；
- **$H^3$ 项**：$10 - 5\cdot 10 + 25\cdot 5 - 125 = 10 - 50 + 125 - 125 = -40 \implies$ **$c_3(TX) = -40H^3$**！

因为 $X$ 是 $\mathbb{CP}^4$ 中的 $5$ 次超曲面，Bézout 定理给出 $\int_X H^3 = \int_{\mathbb{CP}^4} H^3 \cdot (5H) = 5$！于是五次超曲面的**欧拉示性数**精确为：

$$\boxed{\;\chi(\mathbb{CP}^4[5]) = \int_X c_3(TX) = 5 \times (-40) = -200!\;}$$

**现在填满整个三维 Calabi–Yau 的 Hodge 菱形！**
对于任何严格 $\mathrm{SU}(3)$ 和乐的 CY 3-流形，必有 $h^{0,0}=h^{3,3}=1$、$h^{3,0}=h^{0,3}=1$，且其余边界项全为 $0$（$h^{1,0}=h^{2,0}=0$）！因此**整个 16 格菱形里，真正自由的独立数字只有两个：$h^{1,1}$ 与 $h^{2,1}$！**

```text
            1
         0     0
      0    h11    0
   1    h21    h21    1
      0    h11    0
         0     0
            1
```

立刻算出欧拉示性数通用公式：

$$\boxed{\;\chi(X) = 1 - 0 + h^{1,1} - (2 + 2h^{2,1}) + h^{1,1} - 0 + 1 = 2\big(h^{1,1} - h^{2,1}\big)!}$$

对五次超曲面 $X = \mathbb{CP}^4[5]$：
- 由 **Lefschetz 超平面定理**，限制映射 $H^2(\mathbb{CP}^4, \mathbb{Z}) \xrightarrow{\sim} H^2(X, \mathbb{Z})$ 是同构，故 $b_2(X) = 1 \implies$ **$h^{1,1}(X) = 1$**！（唯一 Kähler 模就是整体体积大小！）
- 代入 $\chi = 2(h^{1,1} - h^{2,1}) = -200$：$1 - h^{2,1} = -100 \implies$ **$h^{2,1}(X) = 101$**！

**震撼的独立交叉验算！** $h^{2,1}(X)$ 的几何意义是 $X$ 的**复结构形变参数个数**！直接数五次齐次多项式 $\sum a_{i_0i_1i_2i_3i_4} Z_0^{i_0}\cdots Z_4^{i_4} = 0$ 的独立参数个数：
- $5$ 个变量 $5$ 次单项式总数：$\binom{5+5-1}{5} = \binom{9}{5} = 126$；
- 减去 $\mathrm{GL}(5,\mathbb{C})$ 线性坐标变换（含整体缩放）：$5^2 = 25$；
- 剩余精确等于 **$126 - 25 = 101 = h^{2,1}(X)$！** 一分不差！

（而在弦论物理里，参见[弦论第 9 章](../../string-twistor/docs/09-calabi-yau-compactification-ads-cft.md)，$h^{1,1}$ 控制 Kähler 模场个数，$h^{2,1}$ 控制复结构模场个数，且标准嵌入的杂化弦中净粒子代数恰为 $\frac{1}{2}\lvert\chi\rvert = \lvert h^{1,1} - h^{2,1}\rvert$！）

---

## 4. 镜像对称（Mirror Symmetry）的惊天奇迹

### 4.1 菱形旋转 $90^\circ$：$h^{1,1} \leftrightarrow h^{2,1}$

1980 年代末，物理学家从二维 $\mathcal{N}=(2,2)$ 超共形场论中发现一个惊人的冗余：把世界面左行/右行 $\mathrm{U}(1)$ 荷的符号翻一下（完全不改变任何物理观测量！），在几何上却对应着把**完全不同的两个三维 Calabi–Yau 流形 $(X, X^\vee)$** 配成对！

**镜像配对的拓扑签名**：把 Hodge 菱形**旋转 $90^\circ$**，精确交换两个核心 Hodge 数：

$$\boxed{\;h^{1,1}(X) = h^{2,1}(X^\vee), \qquad h^{2,1}(X) = h^{1,1}(X^\vee), \qquad \chi(X^\vee) = -\chi(X)!\;}$$

**五次超曲面的镜像 $X^\vee$（Greene–Plesser 构造，1990）**：在 Fermat 五次超曲面的**单参数家族**（称为 **Dwork 家族**）：

$$P_\psi(Z) := Z_0^5 + Z_1^5 + Z_2^5 + Z_3^5 + Z_4^5 - 5\psi\, Z_0 Z_1 Z_2 Z_3 Z_4 = 0$$

上，模去保持全纯 $3$-形式 $\Omega$ 不变的有限对称群 $G = (\mathbb{Z}_5)^3$（$Z_j \mapsto \zeta_5^{a_j} Z_j$ 满足 $\sum a_j \equiv 0 \pmod 5$ 并除掉整体缩放），再对其商奇点作 crepant 解消，得到的镜像流形 $X^\vee$ 恰满足：

$$h^{1,1}(X^\vee) = 101, \qquad h^{2,1}(X^\vee) = 1, \qquad \chi(X^\vee) = +200!$$

### 4.2 枚举几何大爆炸：数出五次超曲面上的全部有理曲线！

镜像对称真正引爆整个数学界，是 **Candelas–de la Ossa–Green–Parkes（1991）** 的惊天计算！
数学家问：在一个光滑五次三维流形 $X \subset \mathbb{CP}^4$ 上，有多少条次数为 $d$ 的**有理曲线（$\mathbb{CP}^1 \to X$）**？
- $d = 1$（直线）：经典代数几何（Schubert 演算）算出 **$n_1 = 2875$**；
- $d = 2$（二次曲线）：Katz（1986）经过艰难计算得出 **$n_2 = 609250$**；
- $d = 3$（三次曲线）：Ellingsrud–Strømme（1991）曾用电脑算出 $2682549425$……

但 **Candelas 等四位物理学家**直接抛弃了在 $X$ 上数曲线（**A 模型 / 辛几何 / Gromov–Witten 不变量**），跑到镜像流形 $X^\vee$（**B 模型 / 复几何**）上，只解了一个极其初等的四阶 **Picard–Fuchs 常微分方程**（控制单参数 $\psi$ 下全纯 3-形式周期 $\varpi_j(\psi) = \int_{\gamma_j}\Omega_\psi$ 的变化！），就一口气吐出了一张包含**所有次数 $d = 1, 2, 3, 4, \dots$** 的预言清单！
- $d = 1$：**$2875$**（吻合！）
- $d = 2$：**$609250$**（吻合！）
- $d = 3$：**$317206375$**（与 Ellingsrud–Strømme 不符——物理学家坚信自己没错，结果数月后 Ellingsrud–Strømme 检查出了自己程序里的 bug，修正后精确等于 **$317206375$！**）
- $d = 4$：**$242467530000$**……

（这一传奇直接催生了现代 Gromov–Witten 理论、Givental 与 Lian–Liu–Yau 的严格数学证明！）

### 4.3 镜像对称为什么成立？SYZ 猜想与同调镜像对称

1. **SYZ 猜想（Strominger–Yau–Zaslow，1996）**：最直观的几何画面！在大复结构/大体积极限下，任何三维 Calabi–Yau 流形 $X$ 都（带奇异纤维地）纤维化为一个以 $S^3$ 为底空间、以**特殊拉格朗日三维环面 $T^3$** 为纤维的空间！而**镜像流形 $X^\vee$ 就是把每一根 $T^3$ 纤维换成它的对偶环面 $(T^3)^\vee$（即半径 $R \leftrightarrow \alpha'/R$——这正是[弦论第 8 章](../../string-twistor/docs/08-d-branes-dualities-m-theory.md)的 $T$-对偶！）**。

2. **同调镜像对称（Kontsevich，1994）**：最宏伟的范畴学表述！镜像对称是两个三角范畴之间的等价：

$$D^b\big(\operatorname{Fuk}(X)\big) \;\simeq\; D^b\big(\operatorname{Coh}(X^\vee)\big)!$$

左边是 $X$ 上由拉格朗日膜组成的 **Fukaya 范畴**（辛几何 / A 模型 / D-膜包裹），右边是 $X^\vee$ 上由全纯向量丛/凝聚层组成的**导出范畴**（代数几何 / B 模型 / 偶维 D-膜）！

---

## 小结

- **Calabi–Yau 四重等价**：$c_1(X)=0 \iff K_X\cong\mathcal{O}_X \iff$ 存在唯一 Ricci 平坦 Kähler 度规（Yau 证明）$\iff \operatorname{Hol}(g)\subseteq\mathrm{SU}(n)$。
- **低维与五次超曲面**：$n=1$ 为椭圆曲线，$n=2$ 为 $T^4$ 与 K3（$\chi=24$）；$n=3$ 明星 $\mathbb{CP}^4[5]$ 精确算出 $c_1=0, c_2=10H^2, c_3=-40H^3, \chi=-200, h^{1,1}=1, h^{2,1}=101$（与多项式参数计数 $126-25=101$ 精准吻合）。
- **镜像对称**：Hodge 菱形旋转 $90^\circ$ 交换 $h^{1,1}\leftrightarrow h^{2,1}$，将 A 模型的曲线枚举（Gromov–Witten）化为 B 模型的周期积分微分方程（Picard–Fuchs）；SYZ 猜想将其归结为对 $T^3$ 纤维做 $T$-对偶。

---

## 自检问题

1. **利用伴随公式 $c(TX) = \frac{(1+H)^{n+1}}{1+dH}$ 检验：完全交 Calabi–Yau 三维流形 $\mathbb{CP}^5[3,3]$（两个光滑三次超曲面之交）与 $\mathbb{CP}^5[2,4]$（一个二次与一个四次超曲面之交）是否都满足 $c_1 = 0$，并算出 $\mathbb{CP}^5[3,3]$ 的欧拉示性数 $\chi$ 与 $h^{2,1}$（已知 Lefschetz 定理给出 $h^{1,1} = 1$）！**

<details markdown="1">
<summary>点击显示答案</summary>

对于 $\mathbb{CP}^n$ 中的光滑完全交 $X = \mathbb{CP}^n[d_1, \dots, d_k]$，法丛是 $\bigoplus_{j=1}^k \mathcal{O}(d_j)\rvert_X$，故

$$c(TX) = \frac{(1+H)^{n+1}}{\prod_{j=1}^k (1 + d_j H)} \implies c_1(TX) = \left(n + 1 - \sum_{j=1}^k d_j\right) H.$$

- **$\mathbb{CP}^5[3,3]$**：$n+1 = 6$，$d_1+d_2 = 3+3 = 6 \implies c_1 = 0$！（CY 3-流形！）
- **$\mathbb{CP}^5[2,4]$**：$n+1 = 6$，$d_1+d_2 = 2+4 = 6 \implies c_1 = 0$！（CY 3-流形！）

展开 $\mathbb{CP}^5[3,3]$ 到 $H^3$ 阶：$(1+H)^6 = 1 + 6H + 15H^2 + 20H^3 + \cdots$；$(1+3H)^{-2} = (1 - 3H + 9H^2 - 27H^3)^2 = 1 - 6H + 27H^2 - 108H^3 + \cdots$！

逐项相乘：
- $H^1$：$6 - 6 = 0$；
- $H^2$：$15 - 36 + 27 = 6 \implies c_2 = 6H^2$；
- $H^3$：$20 - 90 + 162 - 108 = -16 \implies c_3 = -16H^3$！

由 Bézout 定理，$\int_X H^3 = 3 \cdot 3 = 9$！故：

$$\chi(\mathbb{CP}^5[3,3]) = 9 \times (-16) = -144!$$

代入 $\chi = 2(h^{1,1} - h^{2,1})$ 与 $h^{1,1} = 1$：$-144 = 2(1 - h^{2,1}) \implies$ **$h^{2,1} = 73$**！

</details>

2. **用 Dwork 五次超曲面家族 $P_\psi(Z) = Z_0^5 + Z_1^5 + Z_2^5 + Z_3^5 + Z_4^5 - 5\psi Z_0 Z_1 Z_2 Z_3 Z_4 = 0$ 直接检验：哪些群作用 $(\mathbb{Z}_5)^3$ 会保持 $P_\psi$ 不变，并且证明为什么“整体缩放”要除掉、而“$\sum a_j \equiv 0 \pmod 5$”正好保证全纯 3-形式 $\Omega$ 不变！**

<details markdown="1">
<summary>点击显示答案</summary>

考虑对角相乘作用 $Z_j \mapsto \zeta^{a_j} Z_j$（其中 $\zeta = e^{2\pi i/5}$，$a_j \in \mathbb{Z}/5\mathbb{Z}$）：
1. 前五项 $Z_j^5$ 变为 $\zeta^{5a_j} Z_j^5 = Z_j^5$，自动全不变！
2. 交叉项 $Z_0 Z_1 Z_2 Z_3 Z_4$ 变为 $\zeta^{a_0+a_1+a_2+a_3+a_4} Z_0 Z_1 Z_2 Z_3 Z_4$！故要保持 $P_\psi$ 不变，**当且仅当 $\sum_{j=0}^4 a_j \equiv 0 \pmod 5$**！（这给了 $(\mathbb{Z}_5)^4$。）
3. 在射影空间 $\mathbb{CP}^4$ 中，对角向量 $(a,a,a,a,a)$ 把所有坐标乘同一常数 $\zeta^a$，代表**恒等映射**（且满足 $5a \equiv 0\pmod 5$），因此必须商掉这个对角 $\mathbb{Z}_5$，剩下 **$G = (\mathbb{Z}_5)^4 / \mathbb{Z}_5 \cong (\mathbb{Z}_5)^3$**！
4. **检验全纯 3-形式 $\Omega$ 不变**：由 Poincaré 留数公式，$\Omega_\psi = \operatorname{Res}_{P_\psi = 0} \left(\frac{\sum (-1)^j Z_j \mathrm{d}Z_0\wedge\cdots\widehat{\mathrm{d}Z_j}\cdots\wedge\mathrm{d}Z_4}{P_\psi(Z)}\right)$。分子对 $Z_0Z_1Z_2Z_3Z_4$ 的变换因子正是 $\zeta^{\sum a_j} = \zeta^0 = 1$！因此 $\Omega_\psi$ 严格在 $G$ 下不变，从而商流形 $X_\psi / G$ 的奇点解消仍是 Calabi–Yau 3-流形（正是镜像 $X^\vee$）！

</details>

3. **为什么对复环面 $T^2$（1 维 CY）而言，它的镜像也是 $T^2$；而对 $n = 2$ 的 K3 曲面而言，它的 Hodge 菱形旋转 $90^\circ$ 后保持不变（自镜像）？**

<details markdown="1">
<summary>点击显示答案</summary>

- **$n = 1$（$T^2$）**：Hodge 菱形为 `1` / `1, 1` / `1`，旋转 $90^\circ$ 后完全不变（实际上交换的是复环面的**复结构模 $\tau$** 与**复化 Kähler 模 $\rho = \int B + i\omega$**，即 $T$-对偶！）。
- **$n = 2$（K3 曲面）**：Hodge 菱形为 `1` / `0, 0` / `1, 20, 1` / `0, 0` / `1`！检查旋转 $90^\circ$：中心 $h^{1,1}=20$ 纹丝不动，四个角 $(h^{0,0}, h^{2,0}, h^{2,2}, h^{0,2}) = (1, 1, 1, 1)$ 全部都是 $1$！故 K3 的 Hodge 菱形完全不变（更深层的是 K3 镜像对称在 20 维代数/极化格上交换正交补！）。直到 **$n = 3$** 时，$h^{1,1}$ 与 $h^{2,1}$ 首次可以不相等（如五次超曲面的 $1$ vs $101$），镜像对称才爆发出颠覆直觉的拓扑变化！

</details>

4. **用多项式计数验证另一个经典 CY 3-流形——$\mathbb{CP}^5[3,3]$ 里的 $h^{2,1} = 73$（提示：数两个 3 次多项式定义 2 维平面 Grassmannian 的独立参数个数）！**

<details markdown="1">
<summary>点击显示答案</summary>

$6$ 个齐次坐标的 $3$ 次单项式总数为 $\binom{6 + 3 - 1}{3} = \binom{8}{3} = 56$。
一个完全交 $\mathbb{CP}^5[3,3]$ 由两个线性无关的 3 次多项式张成的 **$2$ 维子空间**（落在 $\mathbb{C}^{56}$ 中！）确定。该 Grassmannian $\mathrm{Gr}(2, 56)$ 的维数为：

$$\dim \mathrm{Gr}(2, 56) = 2 \times (56 - 2) = 108.$$

再减去环境射影空间 $\mathbb{CP}^5$ 的自同构群 $\mathrm{PGL}(6, \mathbb{C})$ 的维数 $6^2 - 1 = 35$：

$$108 - 35 = 73!$$

与自检题 1 用 Chern 类与 $\chi = -144$ 算出的 **$h^{2,1} = 73$** 分毫不差！

</details>

5. **简述为什么 Calabi–Yau 条件 $c_1(X) = 0$ 与弦论紧化中“4 维 $\mathcal{N}=1$ 超对称”与“真空 Einstein 方程 $R_{\mu\nu}=0$”恰好是同一件事的三副面孔？**

<details markdown="1">
<summary>点击显示答案</summary>

在 $M_4 \times X_6$ 紧化（无通量、常伸缩子）中：
1. **引力运动方程**：由[弦论第 6 章](../../string-twistor/docs/06-bosonic-string-polyakov-critical-dim.md)的世界面 $\beta$-函数零点条件，内空间 $X_6$ 必须满足 **Ricci 平坦方程 $R_{mn} = 0$**；
2. **4D $\mathcal{N}=1$ 超对称**：要求超引力变分 $\delta\psi_m = \nabla_m \eta = 0$ 有**唯一**一套全局协变常旋量 $\eta$。一个 6 维黎曼流形允许非零 $\nabla\eta = 0$，恰要求其黎曼和乐群 $\operatorname{Hol}(g) \subseteq \mathrm{SO}(6)$ 收缩到某个手性旋量的稳定子群——正是 **$\mathrm{SU}(3)$**！而和乐群落在 $\mathrm{SU}(3)$ 内自动蕴含流形是 Kähler（存在平行复结构 $J$）且 Ricci 平坦（$\operatorname{SU}(3)$ 曲率无迹！）；
3. **拓扑判据（Yau 定理）**：给定紧 Kähler 3-流形，存在上述 $\mathrm{SU}(3)$ Ricci 平坦度规的充要条件恰好是 **$c_1(X_6) = 0$**！

三副面孔严丝合缝地扣在同一块齿轮上！

</details>

---

## 参考

- D. Huybrechts, *Complex Geometry: An Introduction*, Springer (2005), Ch. 4（Calabi–Yau 概念与典范丛）。
- D. A. Cox & S. Katz, *Mirror Symmetry and Algebraic Geometry*, AMS (1999), Ch. 1–4（五次超曲面、Dwork 家族、Picard–Fuchs 方程与枚举几何完整教材）。
- T. Hübsch, *Calabi–Yau Manifolds: A Bestiary for Physicists*, World Scientific (1992)（物理学家查 CY Hodge 数与构造的百科手册）。
- S.-T. Yau & S. Nadis, *The Shape of Inner Space*, Basic Books (2010)（极佳的 Calabi 猜想与镜像对称思想史科普）。
