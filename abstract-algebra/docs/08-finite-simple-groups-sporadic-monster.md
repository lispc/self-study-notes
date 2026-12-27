# 有限单群分类与散在群：从 Golay 码、Leech 格到魔群

> 路线图位置：抽象代数 · 第四部分（有限单群与月光专题）· 第 8 章
>
> 前置知识：[群、商群与群作用](./01-groups-quotients-actions.md)（正规子群、商群、轨道-稳定化子定理）、[有限域](./04-finite-fields.md)（$\mathbb{F}_2$、$\mathbb{F}_q$ 上的线性代数）、[伽罗瓦理论](./05-galois-theory.md)（$A_5$ 是非阿贝尔单群）、[群表示论基础](./06-group-representations.md)（特征标、正交关系、维数平方和）。
>
> 学习目标：理解单群作为有限群"原子"的含义与 Jordan–Hölder 定理；会用 Sylow 定理排除小阶单群；记住有限单群分类定理的四类清单；亲手构造扩展 Golay 码与 Leech 格，并用计数核对 $M_{24}$、$\mathrm{Co}_0$ 的阶与 196560 个最小向量；了解魔群的阶、最小表示 196883 以及 McKay–Thompson 级数的定义。本章是魔群月光三章专题的群论一侧，模函数一侧见[数论 07s3](../../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)，顶点算子代数与证明一侧见[弦论 01s](../../string-twistor/docs/01s-vertex-operator-algebras-monstrous-moonshine.md)。

---

## 1. 一句话总结

**每个有限群都能"分解"成一串单群，而有限单群已被完全分类：素数阶循环群、交错群、16 族 Lie 型群，外加 26 个不属于任何族的散在群；散在群中最大的魔群 $\mathbb{M}$ 的最小非平凡表示是 196883 维，而 $196884 = 1 + 196883$ 恰好是模函数 $j$ 的第一个非平凡系数。**

整数有素因数分解，有限群也有类似的"分解"：若 $N \trianglelefteq G$ 是非平凡真正规子群，就可以把 $G$ 拆成"更小的两块" $N$ 与 $G/N$；不断拆下去，直到每块都不再有非平凡真正规子群为止。这些拆不动的块就是**单群**。

本章的路线是：先说明单群为什么是原子（第 2 节），再给出它们的完整清单（第 3 节），然后沿着"Golay 码 → Leech 格 → 魔群"这条链亲手构造三代散在群（第 4–6 节）。全章的终点是 1978 年 McKay 注意到的一个等式：

$$196884 = 1 + 196883.$$

左边是 $j(\tau) = q^{-1} + 744 + 196884\,q + \cdots$ 的系数（数论），右边是魔群两个最小不可约表示的维数之和（群论）。第 7 节解释这个巧合如何被提升为整套 McKay–Thompson 级数。

---

## 2. 单群：有限群的"原子"

### 2.1 合成列与 Jordan–Hölder 定理

**定义**：群 $G \neq \{e\}$ 称为**单群**，若它的正规子群只有 $\{e\}$ 与 $G$ 本身。阿贝尔群的每个子群都正规，所以阿贝尔单群恰好是素数阶循环群 $\mathbb{Z}/p\mathbb{Z}$。

有限群 $G$ 的一条**合成列**是子群链

$$\{e\} = G_0 \trianglelefteq G_1 \trianglelefteq \cdots \trianglelefteq G_r = G,$$

其中每个 $G_{i-1}$ 在 $G_i$ 中正规（不必在 $G$ 中正规），且每个商 $G_i/G_{i-1}$ 都是单群，称为**合成因子**。有限群必有合成列：若 $G$ 不单，取一个极大的真正规子群 $N$，则 $G/N$ 单（由对应定理，$G/N$ 的正规子群对应夹在 $N$ 与 $G$ 之间的正规子群），再对 $N$ 归纳。

**定理（Jordan–Hölder）**：有限群的任意两条合成列长度相同，且合成因子在重排意义下一一同构。

例子：

- $\mathbb{Z}/12\mathbb{Z}$ 有链 $0 \subset 6\mathbb{Z}/12 \subset 2\mathbb{Z}/12 \subset \mathbb{Z}/12$，因子依次为 $\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2$；另一条链 $0 \subset 4\mathbb{Z}/12 \subset 2\mathbb{Z}/12 \subset \mathbb{Z}/12$ 的因子为 $\mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$。重排后相同，这正是 $12 = 2^2 \cdot 3$ 的唯一分解。
- $S_4 \trianglerighteq A_4 \trianglerighteq V_4 \trianglerighteq \mathbb{Z}/2 \trianglerighteq \{e\}$，因子为 $\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$，全是阿贝尔的，所以 $S_4$ 可解。
- $S_n$（$n \ge 5$）的合成列是 $\{e\} \trianglelefteq A_n \trianglelefteq S_n$，因子为 $A_n$ 与 $\mathbb{Z}/2$。[第 5 章](./05-galois-theory.md)中"五次方程不可根式解"说的正是：合成因子里出现了非阿贝尔单群 $A_5$。

和整数分解不同的是，合成因子并不决定群本身（$\mathbb{Z}/4$ 与 $V_4$ 的因子都是两个 $\mathbb{Z}/2$），如何把因子"粘起来"是另一个困难的问题（群扩张问题）。但至少原子清单是确定的，这就是分类定理的价值。

### 2.2 Sylow 定理快速排查：60 阶以下没有非阿贝尔单群

**定理（Sylow）**：设 $\lvert G \rvert = p^a m$，$p \nmid m$。则 (i) $G$ 有 $p^a$ 阶子群（Sylow $p$-子群）；(ii) 所有 Sylow $p$-子群彼此共轭；(iii) 其个数 $n_p$ 满足 $n_p \equiv 1 \pmod p$ 且 $n_p \mid m$。

由 (ii)，$n_p = 1$ 当且仅当唯一的 Sylow $p$-子群在 $G$ 中正规。于是只要算术上逼出某个 $n_p = 1$，就证明了 $G$ 不单。三个典型招式：

**招式一：$\lvert G \rvert = pq$（$p \lt q$ 素数）。** $n_q \mid p$ 且 $n_q \equiv 1 \pmod q$，而 $p \lt q$，只能 $n_q = 1$。所以 6、10、14、15、21、22、… 阶群都不单。同理 $\lvert G \rvert = 42 = 2 \cdot 3 \cdot 7$ 时 $n_7 \mid 6$ 且 $n_7 \equiv 1 \pmod 7$，只能 $n_7 = 1$。

**招式二：数元素（$\lvert G \rvert = 12$）。** $n_3 \in \{1, 4\}$。若 $n_3 = 4$，四个 3 阶子群两两只交于 $e$，贡献 $4 \times 2 = 8$ 个 3 阶元；剩下 $12 - 8 = 4$ 个元素恰好够组成一个 4 阶子群，于是 Sylow 2-子群唯一，$n_2 = 1$。无论哪种情形都有正规的 Sylow 子群。

**招式三：数元素（$\lvert G \rvert = 30$）。** 见自检问题 1：$n_3, n_5$ 不能同时大于 1。

再加上两条一般结论：$p$-群的中心非平凡（类方程，见[第 1 章](./01-groups-quotients-actions.md)），所以 $p^a$ 阶单群只有 $\mathbb{Z}/p$；**Burnside 的 $p^a q^b$ 定理**（证明要用[第 6 章](./06-group-representations.md)的特征标理论）说 $p^a q^b$ 阶群都可解。小于 60 且含三个不同素因子的阶只有 $30 = 2\cdot 3\cdot 5$ 与 $42 = 2\cdot 3\cdot 7$，上面已排除。结论：

$$\text{非阿贝尔单群的最小阶是 } 60, \text{ 且 } 60 \text{ 阶单群只有 } A_5.$$

（"60 阶单群同构于 $A_5$"需要再多一点 Sylow 计数，这里引用。）

---

## 3. 有限单群分类定理（CFSG）

### 3.1 四类清单

**定理（有限单群分类，Classification of Finite Simple Groups）**：每个有限单群同构于下列之一：

1. 素数阶循环群 $\mathbb{Z}/p\mathbb{Z}$；
2. 交错群 $A_n$，$n \ge 5$；
3. **Lie 型群**，共 16 个无穷族：9 个 Chevalley 族（$A_n, B_n, C_n, D_n, E_6, E_7, E_8, F_4, G_2$ 型，代表是 $\mathrm{PSL}_{n+1}(\mathbb{F}_q)$），4 个 Steinberg 扭族（${}^2A_n, {}^2D_n, {}^2E_6, {}^3D_4$），3 个 Suzuki–Ree 族（${}^2B_2, {}^2G_2, {}^2F_4$）；
4. **26 个散在群**（sporadic groups），不属于任何无穷族。

（Tits 群 ${}^2F_4(2)'$ 有时被单独算作第 27 个散在群，因为它是 ${}^2F_4(2)$ 的指数 2 子群而本身不在族内。）

Lie 型群可以理解为"Lie 群在有限域上的版本"：把 $\mathrm{SL}_n(\mathbb{C})$、$\mathrm{SO}_n(\mathbb{C})$、$E_8(\mathbb{C})$ 等的定义方程搬到 $\mathbb{F}_q$ 上，再模去中心。前三类都是"成族"的，第四类则是零星的例外，就像 Lie 代数分类里的 $E_6, E_7, E_8$ 一样，但数量更多、更难以捉摸。

### 3.2 Lie 型群的代表：$\mathrm{PSL}_2(\mathbb{F}_q)$ 的阶

$\mathrm{GL}_2(\mathbb{F}_q)$ 的阶等于"第一列非零、第二列不在第一列张成的直线上"的选法数：

$$\lvert \mathrm{GL}_2(\mathbb{F}_q) \rvert = (q^2 - 1)(q^2 - q).$$

行列式 $\det\colon \mathrm{GL}_2 \to \mathbb{F}_q^\times$ 是满同态，核 $\mathrm{SL}_2(\mathbb{F}_q)$ 的阶为 $(q^2-1)(q^2-q)/(q-1) = q(q^2-1)$。$\mathrm{SL}_2$ 的中心是纯量矩阵 $\lambda I$ 且 $\lambda^2 = 1$，即 $\{\pm I\}$；$q$ 为偶数时 $-1 = 1$，中心平凡。于是

$$\lvert \mathrm{PSL}_2(\mathbb{F}_q) \rvert = \frac{q(q^2-1)}{\gcd(2, q-1)}.$$

$q \ge 4$ 时 $\mathrm{PSL}_2(\mathbb{F}_q)$ 是单群。代入几个值：

| $q$ | $\gcd(2,q-1)$ | 阶 | 备注 |
| :---: | :---: | :---: | :---: |
| 4 | 1 | 60 | $\cong A_5$ |
| 5 | 2 | 60 | $\cong A_5$ |
| 7 | 2 | 168 | 第二小的非阿贝尔单群，$\cong \mathrm{PSL}_3(\mathbb{F}_2)$ |
| 8 | 1 | 504 | |
| 9 | 2 | 360 | $\cong A_6$ |
| 11 | 2 | 660 | |
| 23 | 2 | 6072 | 将在 4.2 节作用在 Golay 码上 |

阶小于 1000 的非阿贝尔单群恰好是 60、168、360、504、660 五个阶。一般地，

$$\lvert \mathrm{PSL}_n(\mathbb{F}_q) \rvert = \frac{q^{n(n-1)/2} \prod_{i=2}^{n} (q^i - 1)}{\gcd(n, q-1)}.$$

例如 $\lvert \mathrm{PSL}_3(\mathbb{F}_4) \rvert = 4^3 \cdot 15 \cdot 63 / 3 = 20160$，它会在 $M_{22}$ 中作为点稳定子再次出现。

### 3.3 一个世纪工程

- **Feit–Thompson 奇阶定理（1963）**：奇数阶群都可解，等价地，非阿贝尔单群的阶都是偶数。这篇论文本身约 255 页，它保证了每个非阿贝尔单群都含有 2 阶元（对合），此后的分类策略大多围绕"对合的中心化子"展开。
- 1980 年代初 Gorenstein 等人宣布分类完成，整个证明散布在数百篇论文中，累计约一万页。
- 后来发现"拟薄群"（quasithin）情形有缺口，由 **Aschbacher–Smith（2004）** 用两卷约 1200 页的专著补完。
- **第二代证明**：Gorenstein–Lyons–Solomon 的系列专著试图把证明整理成统一、可读的形式，仍在陆续出版中。

26 个散在群是分类里最出人意料的部分。下面三节按"代"来认识其中最重要的一串。

---

## 4. Mathieu 群与扩展 Golay 码

### 4.1 多重传递作用

群 $G$ 作用在 $n$ 元集合 $X$ 上，称为 **$k$-重传递**，若对任意两组互不相同的有序 $k$ 元组 $(x_1, \dots, x_k)$ 与 $(y_1, \dots, y_k)$，存在 $g$ 使 $g x_i = y_i$。由轨道-稳定化子定理，$k$-重传递群的阶为

$$\lvert G \rvert = n(n-1)\cdots(n-k+1) \cdot \lvert G_{x_1, \dots, x_k} \rvert,$$

其中 $G_{x_1,\dots,x_k}$ 是逐点固定 $k$ 个点的子群。$S_n$ 是 $n$-重传递的，$A_n$ 是 $(n-2)$-重传递的；Jordan 在 19 世纪证明，除 $S_n$、$A_n$ 外，4-重以上传递的群极少。1861–1873 年 Mathieu 发现的五个群正是这些例外：

| 群 | 作用点数 | 传递重数 | 阶 | 阶的分解式 | 质因数分解 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $M_{11}$ | 11 | 4（锐） | 7920 | $11\cdot 10\cdot 9\cdot 8$ | $2^4\cdot 3^2\cdot 5\cdot 11$ |
| $M_{12}$ | 12 | 5（锐） | 95040 | $12\cdot 11\cdot 10\cdot 9\cdot 8$ | $2^6\cdot 3^3\cdot 5\cdot 11$ |
| $M_{22}$ | 22 | 3 | 443520 | $22\cdot 21\cdot 20\cdot 48$ | $2^7\cdot 3^2\cdot 5\cdot 7\cdot 11$ |
| $M_{23}$ | 23 | 4 | 10200960 | $23\cdot 22\cdot 21\cdot 20\cdot 48$ | $2^7\cdot 3^2\cdot 5\cdot 7\cdot 11\cdot 23$ |
| $M_{24}$ | 24 | 5 | 244823040 | $24\cdot 23\cdot 22\cdot 21\cdot 20\cdot 48$ | $2^{10}\cdot 3^3\cdot 5\cdot 7\cdot 11\cdot 23$ |

"锐"（sharply）指固定 $k$ 个点的稳定子平凡。$M_{24}$ 中点稳定子是 $M_{23}$，两点稳定子是 $M_{22}$，而 $M_{22}$ 的点稳定子是 $\mathrm{PSL}_3(\mathbb{F}_4)$（$443520/22 = 20160$，与 3.2 节吻合）。这些群最自然的定义方式是：**$M_{24}$ 是扩展 Golay 码的自同构群**。

### 4.2 二次剩余码与扩展 Golay 码 $\mathcal{G}_{24}$

在 $\mathbb{F}_2$ 上，长度 $n$ 的**二元线性码**就是 $\mathbb{F}_2^n$ 的子空间；向量 $c$ 的**重量** $\operatorname{wt}(c)$ 是其非零坐标个数；码的**最小距离** $d$ 是非零码字的最小重量。参数记为 $[n, k, d]$（$k$ 是维数）。$d$ 越大，纠错能力越强：最小距离 $d$ 的码可以纠正 $\lfloor (d-1)/2 \rfloor$ 个错误。

**二次剩余码**：模 23 的二次剩余集是

$$Q = \{1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18\} \quad (\lvert Q \rvert = 11).$$

把坐标编号为 $\mathbb{Z}/23$，令 $u \in \mathbb{F}_2^{23}$ 是 $Q$ 的示性向量（重量 11），取 $u$ 的全部 23 个循环移位张成的子空间 $\mathcal{G}_{23}$。用 Python 做 $\mathbb{F}_2$ 上的 Gauss 消元，得到 $\dim \mathcal{G}_{23} = 12$，遍历全部 $2^{12} = 4096$ 个码字，重量分布为

$$1 + 253x^7 + 506x^8 + 1288x^{11} + 1288x^{12} + 506x^{15} + 253x^{16} + x^{23},$$

即 $\mathcal{G}_{23}$ 是 $[23, 12, 7]$ 码，称为**二元 Golay 码**。它是完美码：半径 3 的 Hamming 球体积为 $\binom{23}{0}+\binom{23}{1}+\binom{23}{2}+\binom{23}{3} = 2048 = 2^{11}$，而 $2^{12} \cdot 2^{11} = 2^{23}$，即 4096 个半径 3 的球恰好铺满整个 $\mathbb{F}_2^{23}$。

**扩展**：在每个码字末尾添一个奇偶校验位 $\infty$，使总重量为偶数，得到 $\mathcal{G}_{24} \subset \mathbb{F}_2^{24}$，坐标集为射影直线 $\mathbb{P}^1(\mathbb{F}_{23}) = \{0, 1, \dots, 22, \infty\}$。Python 实际构造并遍历后得到：

$$W_{\mathcal{G}_{24}}(x) = 1 + 759x^8 + 2576x^{12} + 759x^{16} + x^{24}.$$

所以 $\mathcal{G}_{24}$ 是 $[24, 12, 8]$ 码。这个分布也可以几乎不用计算就推出来：

- **自正交**：Python 验证任意两码字的公共支撑大小为偶数，即 $\mathcal{G}_{24} \subseteq \mathcal{G}_{24}^\perp$；维数 $12 = 24/2$，故 $\mathcal{G}_{24} = \mathcal{G}_{24}^\perp$（自对偶）。
- **双偶**：生成元 $u$ 扩展后重量为 12；由 $\operatorname{wt}(a+b) = \operatorname{wt}(a) + \operatorname{wt}(b) - 2\operatorname{wt}(a \wedge b)$ 且 $\operatorname{wt}(a \wedge b)$ 为偶数，重量被 4 整除的性质在加法下保持，因此所有码字重量 $\equiv 0 \pmod 4$。
- **无重量 4**：最小距离 8。于是重量只能是 0、8、12、16、24。全 1 向量在码中（$u$ 的 23 个循环移位之和在每个坐标上加了 11 次 1，得到 23 维全 1 向量，扩展后为 24 维全 1），取补把重量 8 与 16 一一对应，所以重量 12 的码字有 $4096 - 2 - 2 \cdot 759 = 2576$ 个。

剩下唯一的数字 759 来自下面的 Steiner 系统计数。

**一点应用**：1979–1981 年旅行者号探测器传回木星、土星彩色图像时使用了扩展 Golay 码——12 位信息配 12 位校验，能纠正任意 3 位错误。

**对称性初探**：$\mathrm{PSL}_2(\mathbb{F}_{23})$ 通过分式线性变换作用在 $\mathbb{P}^1(\mathbb{F}_{23})$ 上，由 $x \mapsto x+1$、$x \mapsto 2x$、$x \mapsto -1/x$ 生成。Python 逐一验证这三个置换把每个码字映为码字，故 $\mathcal{G}_{24}$ 的自同构群至少包含 6072 阶的 $\mathrm{PSL}_2(\mathbb{F}_{23})$。真实的自同构群是它的 $40320 = 8!$ 倍。

### 4.3 octad 与 Steiner 系统 $S(5, 8, 24)$

重量 8 的码字称为 **octad**（八元组），把它看成 24 点集的 8 元子集。

**断言**：任意 5 个点恰好落在唯一一个 octad 里。唯一性：若两个不同 octad $A, B$ 共享 5 个点，则 $A + B$ 是码字，重量 $= 8 + 8 - 2\lvert A \cap B \rvert \le 16 - 10 = 6$，与最小距离 8 矛盾。存在性：Python 枚举 759 个 octad 的全部 5 元子集，恰好覆盖 $\binom{24}{5} = 42504$ 个 5 元集，每个各一次。

满足"每 $t$ 个点恰在 $\lambda=1$ 个块里"的 $k$ 元块族称为 **Steiner 系统** $S(t, k, n)$，所以 octad 构成 $S(5, 8, 24)$。双重计数"(5 元集, 含它的 octad)"这样的配对：

$$\binom{24}{5} \cdot 1 = N \cdot \binom{8}{5} \implies N = \frac{42504}{56} = 759.$$

更一般地，含给定 $i$ 个点的 octad 个数为 $\lambda_i = \binom{24-i}{5-i}/\binom{8-i}{5-i}$，依次是 $\lambda_0, \dots, \lambda_5 = 759, 253, 77, 21, 5, 1$。

### 4.4 $M_{24} = \operatorname{Aut}(\mathcal{G}_{24})$ 与阶的两种核对

**定义**：$M_{24}$ 是保持 $\mathcal{G}_{24}$ 的坐标置换全体，$M_{24} \le S_{24}$。等价地，它是 Steiner 系统 $S(5,8,24)$ 的自同构群（octad 张成整个码）。$M_{23}$、$M_{22}$ 分别是它的一点、两点稳定子；$M_{12}$ 是一个 dodecad（重量 12 码字）的稳定子，在这 12 个点上锐 5-重传递。

**核对一：5-重传递 × 5 点稳定子**。任给 5 点，它们决定唯一 octad $O$。$O$ 的稳定子是 $2^4 \rtimes A_8$（阶 $16 \cdot 20160 = 322560$）：其中 $A_8 \cong \mathrm{GL}_4(\mathbb{F}_2)$ 在 $O$ 的 8 个点上作交错置换，并在补集 16 点（看作 $\mathbb{F}_2^4$）上线性作用；正规子群 $2^4$ 逐点固定 $O$，在 16 点上作平移。逐点固定 $O$ 中 5 个点，$A_8$ 部分只剩剩余 3 点上的 $A_3$（阶 3），再乘上 $2^4$：

$$\lvert (M_{24})_{x_1,\dots,x_5} \rvert = 16 \cdot 3 = 48, \qquad \lvert M_{24} \rvert = 24 \cdot 23 \cdot 22 \cdot 21 \cdot 20 \cdot 48 = 244823040.$$

**核对二：octad 轨道**。$M_{24}$ 在 759 个 octad 上传递，稳定子为 $2^4 \rtimes A_8$：

$$\lvert M_{24} \rvert = 759 \cdot 322560 = 244823040.$$

两种计数一致。

---

## 5. Leech 格与 Conway 群

### 5.1 由 Golay 码构造 Leech 格

$\mathbb{R}^n$ 中的**格**是 $\mathbb{Z}$-线性无关向量的整系数组合全体。称格 $L$ **整**，若内积都是整数；**偶**，若每个 $v \in L$ 的范数 $v\cdot v$ 是偶数；**幺模**，若基矩阵的行列式为 $\pm 1$（等价于 $L = L^*$）。偶幺模格只在维数 $\equiv 0 \pmod 8$ 时存在，8 维唯一的是 $E_8$ 根格。

**Leech 格**（按 Conway–Sloane SPLAG 第 4 章 §11 的写法）：坐标用 $\mathcal{G}_{24}$ 的 24 个位置编号。$\Lambda_{24}$ 由向量 $\frac{1}{\sqrt 8}(x_1, \dots, x_{24})$ 组成，其中 $x_i \in \mathbb{Z}$ 满足：

**(i)** 存在 $m \in \{0, 1\}$ 使所有 $x_i \equiv m \pmod 2$；

**(ii)** 对每个 $\nu$，集合 $\{i \colon x_i \equiv \nu \pmod 4\}$ 是 $\mathcal{G}_{24}$ 的码字（的支撑）；

**(iii)** $\sum_i x_i \equiv 4m \pmod 8$。

当 $m = 0$ 时，条件 (ii) 说 $\{i \colon x_i \equiv 2 \pmod 4\}$ 是码字（它的补集 $\{x_i \equiv 0\}$ 自动也是，因为全 1 在码中）；当 $m = 1$ 时，说 $\{i \colon x_i \equiv 1 \pmod 4\}$ 是码字。$\frac{1}{\sqrt 8}x$ 的范数是 $x \cdot x / 8$。

可以验证 $\Lambda_{24}$ 是 24 维**偶幺模**格（SPLAG 第 4 章 §11）。幺模性可以直接数体积：$m = 0$ 的部分是 $L_0 = \{2c + 4y \colon c \in \mathcal{G}_{24},\ y \in \mathbb{Z}^{24},\ \sum_i y_i \text{ 为偶数}\}$（条件 (iii) 化为 $\sum y_i$ 为偶数，因为 $2\operatorname{wt}(c) \equiv 0 \pmod 8$）。$\{4y \colon \sum y_i \text{ 偶}\}$ 在 $\mathbb{Z}^{24}$ 中的指数是 $4^{24} \cdot 2 = 2^{49}$，添上 $2^{12}$ 个陪集 $2c$ 后指数变为 $2^{37}$；$m=1$ 的部分是 $L_0$ 的一个陪集（例如 $L_0 + (-3, 1^{23})$），指数再减半为 $2^{36}$。乘上缩放 $1/\sqrt 8$ 后，基本区域体积为 $2^{36} / (\sqrt 8)^{24} = 2^{36}/2^{36} = 1$。

### 5.2 无根与 196560 个最小向量

**没有范数 2 的向量**（无根）：范数 2 对应 $x \cdot x = 16$。若 $m = 1$，24 个奇数的平方和至少 24，不可能。若 $m = 0$，坐标属于 $\{0, \pm 2, \pm 4\}$，设有 $a$ 个 $\pm 2$、$b$ 个 $\pm 4$，则 $4a + 16b = 16$：

- $(a, b) = (4, 0)$：$\{x_i \equiv 2 \bmod 4\}$ 是 4 元集，但码中没有重量 4 的字；
- $(a, b) = (0, 1)$：$\sum x_i = \pm 4 \not\equiv 0 \pmod 8$。

所以最小范数是 4（$x \cdot x = 32$）。这是 Leech 格与 24 维其余 23 个偶幺模格（Niemeier 格）的本质区别：后者都有范数 2 的"根"。

**最小向量计数**：$x \cdot x = 32$。$m=0$ 时 $4a + 16b = 32$，$(a,b) \in \{(8,0), (4,1), (0,2)\}$；$m = 1$ 时 24 个奇数平方和为 32，只能是一个 $\pm 3$ 加 23 个 $\pm 1$（$9 + 23 = 32$）。

| 形状（乘 $1/\sqrt 8$） | 条件 | 个数 |
| :---: | :---: | :---: |
| $(\pm 2^8, 0^{16})$ | 8 个非零位是 octad；负号个数为偶数（使和 $\equiv 0 \bmod 8$） | $759 \cdot 2^7 = 97152$ |
| $(\pm 4^2, 0^{22})$ | 任意两位置、任意符号 | $\binom{24}{2} \cdot 4 = 1104$ |
| $(\mp 3, \pm 1^{23})$ | 上符号的位置集合是码字；$\pm 3$ 可在任意位置 | $24 \cdot 2^{12} = 98304$ |
| $(\pm 4, \pm 2^4, 0^{19})$ | 需 4 元集为码字 | 0 |

第一行：8 个 $\pm 2$ 的和为 $2(8 - 2k)$，$k$ 是负号个数，$16 - 4k \equiv 0 \pmod 8$ 当且仅当 $k$ 为偶数，故每个 octad 给出 $2^8/2 = 2^7$ 种符号。第三行：给定码字 $S$ 与位置 $j$，条件 (ii) 迫使 $S$ 上取 $\equiv 1 \pmod 4$ 的值（$1$ 或 $-3$）、$S$ 外取 $\equiv 3 \pmod 4$ 的值（$-1$ 或 $3$），于是向量被 $(S, j)$ 唯一确定；坐标和为 $2\lvert S \rvert - 28$（$j \in S$）或 $2\lvert S \rvert - 20$（$j \notin S$），由 $\lvert S \rvert \equiv 0 \pmod 4$ 知它总 $\equiv 4 \pmod 8$，条件 (iii) 自动满足。三类合计：

$$97152 + 1104 + 98304 = 196560.$$

Python 直接按 (i)–(iii) 逐个判定候选向量，得到完全相同的三个数，并确认范数 2 的向量个数为 0。

196560 就是 24 维球堆积的**亲吻数**：以格点为球心、半径为最小距离一半的球，每个球恰好与 196560 个邻球相切。Cohn–Kumar–Miller–Radchenko–Viazovska（2017）证明 Leech 格给出 24 维最密球堆积。Leech 格的 Theta 级数 $\Theta_{\Lambda}(\tau) = \sum_{v} q^{v\cdot v/2} = 1 + 196560\,q^2 + 16773120\,q^3 + 398034000\,q^4 + \cdots$ 是权 12 模形式，等于 $E_4^3 - 720\Delta$；模性的证明见[数论 07s3](../../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)，本章只用其中的系数作计数。

### 5.3 Conway 群

**定义**：$\mathrm{Co}_0 = \operatorname{Aut}(\Lambda_{24})$，即保持 $\Lambda_{24}$ 的正交变换全体。Conway（1968）算出

$$\lvert \mathrm{Co}_0 \rvert = 8315553613086720000 = 2^{22}\cdot 3^{9}\cdot 5^{4}\cdot 7^{2}\cdot 11\cdot 13\cdot 23.$$

**怎么数出来**：$\mathrm{Co}_0$ 显然包含两类变换。

- **坐标置换** $\sigma \in M_{24}$：保持条件 (i)–(iii)，因为 $M_{24}$ 保持码。
- **码字符号翻转** $\varepsilon_C$：把码字 $C$ 上的坐标变号。对 $m=0$ 的向量，$\equiv 2 \pmod 4$ 的位置不变，坐标和改变 $-2\sum_{i\in C} x_i$，其中 $\sum_{i \in C} x_i \equiv 2\lvert C \cap S \rvert \equiv 0 \pmod 4$（自正交给出 $\lvert C \cap S \rvert$ 为偶数），故和的同余不变；$m=1$ 时 $S$ 变为对称差 $S \triangle C$，仍是码字，类似可验证和不变。

两者生成 $N = 2^{12} \rtimes M_{24}$，阶 $4096 \cdot 244823040 = 1002795171840$。$N$ 恰是"标准坐标标架"$\{\pm \frac{1}{\sqrt 8}(8, 0^{23})\text{ 及其置换}\}$（48 个范数 8 向量，即 24 对两两正交的 $\pm v$）的稳定子。Leech 格中范数 8 的向量有 398034000 个，分成 $398034000/48 = 8292375$ 个这样的标架，而 $\mathrm{Co}_0$ 在标架上传递，于是

$$\lvert \mathrm{Co}_0 \rvert = 8292375 \cdot 2^{12} \cdot \lvert M_{24} \rvert = 8292375 \cdot 1002795171840 = 8315553613086720000.$$

Python 核对了这一乘积以及质因数分解（$8292375 = 3^6 \cdot 5^3 \cdot 7 \cdot 13$）。

**由 $\mathrm{Co}_0$ 得到的散在群**：

- $-1 \in \mathrm{Co}_0$ 是中心，$\mathrm{Co}_1 = \mathrm{Co}_0/\{\pm 1\}$ 是单群，阶 4157776806543360000。
- $\mathrm{Co}_0$ 在 196560 个最小向量上传递，稳定子 $\mathrm{Co}_2$ 单，阶 $\lvert \mathrm{Co}_0 \rvert / 196560 = 42305421312000 = 2^{18}\cdot 3^6\cdot 5^3\cdot 7\cdot 11\cdot 23$。
- 在 16773120 个范数 6 向量上传递，稳定子 $\mathrm{Co}_3$ 单，阶 $\lvert \mathrm{Co}_0 \rvert / 16773120 = 495766656000 = 2^{10}\cdot 3^7\cdot 5^3\cdot 7\cdot 11\cdot 23$。

两个除法都整除，与"传递 ⇒ 轨道长 = 指数"一致。此外 Higman–Sims 群 $\mathrm{HS}$、McLaughlin 群 $\mathrm{McL}$、Suzuki 群 $\mathrm{Suz}$、Hall–Janko 群 $\mathrm{J}_2$ 也都是 $\mathrm{Co}_0$ 的子商（$\mathrm{HS}$、$\mathrm{McL}$ 是某些格向量三角形的稳定子，$\mathrm{Suz}$、$\mathrm{J}_2$ 与 Leech 格的复结构有关），$M_{24}$ 本身同样藏在里面。这一整串称为"第二代"散在群。

---

## 6. 魔群

### 6.1 预言与构造

1973 年，B. Fischer 与 R. Griess 各自预言存在一个新的单群，其中某个对合的中心化子形如 $2 \cdot \mathbb{B}$（$\mathbb{B}$ 是同期预言的"小魔群"Baby Monster），另一个对合的中心化子形如 $2^{1+24} \cdot \mathrm{Co}_1$——Leech 格的对称群就这样被嵌了进来。在假设其存在的前提下，人们先推算出了它的阶，随后又算出了整张特征标表（见 6.2 节）。

**阶**：

$$\lvert \mathbb{M} \rvert = 2^{46}\cdot 3^{20}\cdot 5^{9}\cdot 7^{6}\cdot 11^{2}\cdot 13^{3}\cdot 17\cdot 19\cdot 23\cdot 29\cdot 31\cdot 41\cdot 47\cdot 59\cdot 71$$

$$= 808017424794512875886459904961710757005754368000000000 \approx 8.08 \times 10^{53}.$$

（Python 精确计算，54 位整数。）

**构造**：Griess 于 1980 年宣布、1982 年发表（"The friendly giant"）了构造：在一个 196884 维实向量空间上定义一个交换但非结合的乘法（**Griess 代数**），$\mathbb{M}$ 就是它的自同构群。Conway 随后给出简化。构造的骨架正是 Leech 格：作为中心化子 $2^{1+24}\cdot \mathrm{Co}_1$ 的表示，

$$196884 = 300 + 98280 + 98304,$$

其中 $300 = \dim \operatorname{Sym}^2(\mathbb{R}^{24})$，$98280 = 196560/2$ 对应最小向量对 $\{\pm v\}$，$98304 = 24 \cdot 2^{12}$。魔群的额外对称性就是把这三块搅在一起的那些变换。

### 6.2 特征标表的几个数字

魔群有 **194 个共轭类**，因而（[第 6 章](./06-group-representations.md)）有 194 个不可约复表示。最小的几个维数是

$$1,\quad 196883,\quad 21296876,\quad 842609326,\quad \dots$$

Python 给出的分解：

$$196883 = 47 \cdot 59 \cdot 71, \qquad 21296876 = 2^2 \cdot 31 \cdot 41 \cdot 59 \cdot 71, \qquad 842609326 = 2 \cdot 13^2 \cdot 29 \cdot 31 \cdot 47 \cdot 59.$$

注意 47、59、71 恰是 $\lvert \mathbb{M} \rvert$ 中最大的三个素因子。这不是偶然：**Frobenius 定理**说不可约表示的维数整除群阶（证明用特征标值是代数整数），Python 验证三个维数都整除 $\lvert \mathbb{M} \rvert$。这类整除约束，连同正交关系、维数平方和 $\sum_i d_i^2 = \lvert \mathbb{M} \rvert$ 以及已知的对合中心化子结构，是魔群被构造出来之前就能推算其特征标表的基本工具：在假设魔群存在、且有一个 196883 维不可约表示的前提下，Fischer、Livingstone、Thorne 于 1978 年算出了全部 194 行。

**Griess 代数的分解**：魔群在 196884 维 Griess 代数上的作用分解为平凡表示与最小表示：

$$196884 = 1 + 196883.$$

平凡分量由代数的单位元张成。这就是 McKay 等式右边的群论含义。

### 6.3 幸福家族与六个贱民

一个群 $H$ 称为 $G$ 的**子商**（截段），若存在子群 $K \le G$ 与 $N \trianglelefteq K$ 使 $H \cong K/N$。26 个散在群中有 20 个是魔群的子商，Griess 称之为**幸福家族**（Happy Family），按构造线索分三代：

| 代 | 成员 | 个数 | 线索 |
| :---: | :---: | :---: | :---: |
| 第一代 | $M_{11}, M_{12}, M_{22}, M_{23}, M_{24}$ | 5 | Golay 码 |
| 第二代 | $\mathrm{Co}_1, \mathrm{Co}_2, \mathrm{Co}_3, \mathrm{HS}, \mathrm{McL}, \mathrm{Suz}, \mathrm{J}_2$ | 7 | Leech 格 |
| 第三代 | $\mathbb{M}, \mathbb{B}, \mathrm{Fi}_{22}, \mathrm{Fi}_{23}, \mathrm{Fi}_{24}', \mathrm{Th}, \mathrm{HN}, \mathrm{He}$ | 8 | 魔群中元素的中心化子 |
| 贱民 | $\mathrm{J}_1, \mathrm{J}_3, \mathrm{J}_4$, O'N, $\mathrm{Ru}, \mathrm{Ly}$ | 6 | 不是魔群的子商 |

$5 + 7 + 8 = 20$，$20 + 6 = 26$。贱民（pariahs）与魔群没有这种关系，它们的存在至今没有统一的解释。

---

## 7. 分次表示与 McKay–Thompson 级数

### 7.1 从一个维数到一整个级数

McKay 的观察很快被 Thompson 推广到更高系数：

$$21493760 = 1 + 196883 + 21296876,$$

$$864299970 = 2 + 2 \cdot 196883 + 21296876 + 842609326.$$

左边依次是 $j(\tau) - 744 = q^{-1} + 196884\,q + 21493760\,q^2 + 864299970\,q^3 + \cdots$ 的系数（Python 由 $j = E_4^3/\Delta$ 展开核对），右边是魔群不可约维数的非负整数组合。Thompson 据此提出：应当存在一个**无穷维分次表示**

$$V = \bigoplus_{n \ge 0} V_n, \qquad \dim V_0 = 1,\; \dim V_1 = 0,\; \dim V_2 = 196884,\; \dim V_3 = 21493760,\; \dots$$

每个 $V_n$ 是有限维 $\mathbb{M}$-表示，且

$$\sum_{n \ge 0} \dim V_n \, q^{n-1} = J(\tau) := j(\tau) - 744.$$

这个 $V$ 后来由 Frenkel–Lepowsky–Meurman（1988）构造出来，记作 $V^\natural$（月光模），它是一个顶点算子代数；构造过程与 Leech 格的格 VOA、轨形技巧有关，详见[弦论 01s](../../string-twistor/docs/01s-vertex-operator-algebras-monstrous-moonshine.md)。

### 7.2 McKay–Thompson 级数

有了分次表示，就不必只看维数（即单位元的迹）。对每个 $g \in \mathbb{M}$ 定义

$$T_g(\tau) = \sum_{n \ge 0} \operatorname{tr}\bigl(g \mid V_n\bigr)\, q^{n-1}.$$

由于迹是类函数（第 6 章），$T_g$ 只依赖 $g$ 的共轭类。$T_e = J$。若知道 $V_n$ 分解成哪些不可约表示，就能用特征标值逐项算出 $T_g$。

**对合的两个共轭类**：魔群有两类对合，记作 2A（中心化子 $2\cdot\mathbb{B}$）与 2B（中心化子 $2^{1+24}\cdot\mathrm{Co}_1$）。ATLAS 给出 196883 维特征标在其上的值

$$\chi_{196883}(2\mathrm{A}) = 4371, \qquad \chi_{196883}(2\mathrm{B}) = 275.$$

因为 $V_0$ 是平凡表示，$V_1 = 0$，$V_2 = \mathbf{1} \oplus \mathbf{196883}$：

$$T_{2\mathrm{A}}(\tau) = q^{-1} + (1 + 4371)\,q + \cdots = q^{-1} + 4372\,q + \cdots,$$

$$T_{2\mathrm{B}}(\tau) = q^{-1} + (1 + 275)\,q + \cdots = q^{-1} + 276\,q + \cdots.$$

另一方面，Dedekind $\eta$ 函数 $\eta(\tau) = q^{1/24}\prod_{n \ge 1}(1 - q^n)$ 给出

$$\frac{\eta(\tau)^{24}}{\eta(2\tau)^{24}} = q^{-1}\prod_{n \ge 1}\frac{(1-q^n)^{24}}{(1-q^{2n})^{24}} = q^{-1}\prod_{n \ge 1}(1+q^n)^{-24} = q^{-1} - 24 + 276\,q - 2048\,q^2 + \cdots$$

（Python 展开核对），所以

$$\frac{\eta(\tau)^{24}}{\eta(2\tau)^{24}} + 24 = q^{-1} + 276\,q - 2048\,q^2 + \cdots.$$

前两项与 $T_{2\mathrm{B}}$ 吻合。这个 $\eta$ 商是同余子群 $\Gamma_0(2)$ 的 **Hauptmodul**（把 $\Gamma_0(2)\backslash\mathbb{H}^*$ 这个亏格零曲面同构到 Riemann 球面的坐标函数，归一化为 $q^{-1} + 0 + O(q)$），详见[数论 07s3](../../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)。月光定理断言 $T_{2\mathrm{B}}$ 与它逐项相等；而 $T_{2\mathrm{A}}$ 则是 $\Gamma_0(2)$ 添加 Fricke 对合后的群 $\Gamma_0(2)+$ 的 Hauptmodul。

### 7.3 Conway–Norton 猜想与 Ogg 的观察

**月光猜想（Conway–Norton, 1979）**：对每个 $g \in \mathbb{M}$，$T_g$ 是某个亏格零的离散群 $\Gamma_g \subset \mathrm{SL}_2(\mathbb{R})$ 的 Hauptmodul，$\Gamma_g$ 包含某个 $\Gamma_0(N)$。194 个共轭类给出 171 个不同的函数。Borcherds（1992）利用 $V^\natural$ 与"魔群 Lie 代数"证明了这一猜想，1998 年获 Fields 奖；证明见[弦论 01s](../../string-twistor/docs/01s-vertex-operator-algebras-monstrous-moonshine.md)。

**Ogg 的观察（1970 年代中期）**：Ogg 发现，使 $\Gamma_0(p)+$ 的商曲面亏格为零的素数恰好是

$$p \in \{2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 41, 47, 59, 71\},$$

而这 15 个素数正是 $\lvert \mathbb{M} \rvert$ 的素因子（他当时悬赏一瓶威士忌求解释）。群论一侧的翻译很简单：由 Cauchy 定理（Sylow 定理的推论），

$$p \mid \lvert \mathbb{M} \rvert \iff \mathbb{M} \text{ 含有 } p \text{ 阶元},$$

而对 $p$ 阶元 $g$，月光定理给出 $T_g$ 是一个以 $\Gamma_0(p)$ 或 $\Gamma_0(p)+$ 为对称群的亏格零 Hauptmodul。模曲线一侧的亏格计算见[数论 07s3](../../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)。

---

## 8. 小结

- 单群是有限群的原子：Jordan–Hölder 定理保证合成因子（重排意义下）唯一。Sylow 计数加 Burnside $p^a q^b$ 定理表明 60 阶以下没有非阿贝尔单群，$A_5$ 最小，$\mathrm{PSL}_2(\mathbb{F}_7)$（168 阶）次之。
- 有限单群分类：$\mathbb{Z}/p$、$A_n$（$n\ge 5$）、16 族 Lie 型群（$\lvert \mathrm{PSL}_2(\mathbb{F}_q)\rvert = q(q^2-1)/\gcd(2,q-1)$）、26 个散在群；证明跨越 Feit–Thompson（1963）到 Aschbacher–Smith（2004）。
- 模 23 二次剩余码扩展为 $[24,12,8]$ 自对偶双偶码 $\mathcal{G}_{24}$，重量枚举 $1 + 759x^8 + 2576x^{12} + 759x^{16} + x^{24}$，octad 构成 $S(5,8,24)$；$M_{24} = \operatorname{Aut}(\mathcal{G}_{24})$，阶 $244823040 = 24\cdot 23\cdot 22\cdot 21\cdot 20\cdot 48 = 759 \cdot 322560$。
- Leech 格由 Golay 码构造，偶幺模无根，最小向量 $196560 = 97152 + 1104 + 98304$；$\lvert \mathrm{Co}_0 \rvert = 8292375 \cdot 2^{12} \cdot \lvert M_{24} \rvert$，$\mathrm{Co}_1, \mathrm{Co}_2, \mathrm{Co}_3$ 是商或向量稳定子。
- 魔群阶约 $8.08 \times 10^{53}$，194 个共轭类，最小非平凡表示 $196883 = 47\cdot 59\cdot 71$；20 个散在群是它的子商，6 个是贱民。
- McKay–Thompson 级数 $T_g = \sum \operatorname{tr}(g\mid V_n) q^{n-1}$ 把特征标表与模函数联系起来：$T_{2\mathrm{B}} = q^{-1} + 276q + \cdots$ 正是 $\Gamma_0(2)$ 的 Hauptmodul $\eta(\tau)^{24}/\eta(2\tau)^{24} + 24$。

---

## 自检问题

**1.** 用 Sylow 定理证明 30 阶群不是单群，并进一步证明它含有一个 15 阶的正规循环子群。

<details markdown="1"><summary>点击显示答案</summary>

$30 = 2 \cdot 3 \cdot 5$。由 Sylow 定理，$n_3 \mid 10$ 且 $n_3 \equiv 1 \pmod 3$，故 $n_3 \in \{1, 10\}$；$n_5 \mid 6$ 且 $n_5 \equiv 1 \pmod 5$，故 $n_5 \in \{1, 6\}$。

假设 $n_3 = 10$ 且 $n_5 = 6$。不同的 3 阶子群两两只交于 $e$（素数阶群的非平凡子群只有自身），所以它们贡献 $10 \times 2 = 20$ 个 3 阶元；同理 6 个 5 阶子群贡献 $6 \times 4 = 24$ 个 5 阶元。总计 $20 + 24 = 44 \gt 30$，矛盾。所以 $n_3 = 1$ 或 $n_5 = 1$，相应的 Sylow 子群 $P_3$ 或 $P_5$ 正规，$G$ 不单。

进一步：无论哪个正规，$H = P_3 P_5$ 都是子群（一个正规子群与任意子群之积是子群），且 $\lvert H \rvert = 3 \cdot 5 / \lvert P_3 \cap P_5 \rvert = 15$。$H$ 在 $G$ 中指数为 2，指数 2 的子群必正规（左右陪集都是 $H$ 与 $G \setminus H$）。15 阶群由招式一（$p=3, q=5$）有正规的 $P_5$，且 $n_3 \mid 5$、$n_3 \equiv 1 \pmod 3$ 迫使 $n_3 = 1$，两个 Sylow 子群都正规、交平凡，故 $H \cong \mathbb{Z}/3 \times \mathbb{Z}/5 \cong \mathbb{Z}/15$。

</details>

**2.** 已知扩展 Golay 码 $\mathcal{G}_{24}$ 的最小距离为 8，且 octad 构成 Steiner 系统 $S(5,8,24)$。求 octad 总数、经过给定一点的 octad 数、经过给定两点的 octad 数，并推出重量 12 的码字个数。

<details markdown="1"><summary>点击显示答案</summary>

对 $0 \le i \le 5$，固定 $i$ 个点，双重计数"(包含这 $i$ 点的 5 元集, 包含该 5 元集的 octad)"配对：每个这样的 5 元集恰在一个 octad 里，而每个包含这 $i$ 点的 octad 含有 $\binom{8-i}{5-i}$ 个这样的 5 元集，故

$$\lambda_i = \frac{\binom{24-i}{5-i}}{\binom{8-i}{5-i}}.$$

- $i = 0$：$\lambda_0 = 42504/56 = 759$；
- $i = 1$：$\lambda_1 = \binom{23}{4}/\binom{7}{4} = 8855/35 = 253$；
- $i = 2$：$\lambda_2 = \binom{22}{3}/\binom{6}{3} = 1540/20 = 77$。

检验：$\lambda_1 = \lambda_0 \cdot 8/24 = 253$（每个 octad 含 8 点，平均到 24 点上），$\lambda_2 = \lambda_1 \cdot 7/23 = 77$，一致。

码是自对偶双偶的，重量只能是 0、8、12、16、24；全 1 向量在码中，取补使重量 8 与 16 的字一样多（各 759 个）。总共 $2^{12} = 4096$ 个码字，故重量 12 的有

$$4096 - 1 - 1 - 759 - 759 = 2576.$$

</details>

**3.** 按 5.1 节的条件 (i)–(iii)，分别数出 Leech 格中形状为 $(\pm 2^8, 0^{16})$、$(\pm 4^2, 0^{22})$、$(\mp 3, \pm 1^{23})$ 的向量个数（坐标均乘 $1/\sqrt 8$），并说明形状 $(\pm 4, \pm 2^4, 0^{19})$ 为什么不出现。

<details markdown="1"><summary>点击显示答案</summary>

三种形状的平方和都是 32，范数 $32/8 = 4$。

**形状 $(\pm 2^8, 0^{16})$**：$m = 0$，$\{x_i \equiv 2 \bmod 4\}$ 是 8 个非零位，必须是 octad，有 759 种。坐标和为 $2(8 - 2k)$（$k$ 是负号个数），要求 $16 - 4k \equiv 0 \pmod 8$，即 $k$ 为偶数。$2^8$ 种符号中一半满足，故共 $759 \cdot 2^7 = 97152$。

**形状 $(\pm 4^2, 0^{22})$**：$m = 0$，所有坐标 $\equiv 0 \pmod 4$，$\{x_i \equiv 2\}$ 为空集（零码字），条件 (ii) 满足；坐标和 $\in \{8, 0, -8\}$ 都 $\equiv 0 \pmod 8$。故任选两位置、任选符号：$\binom{24}{2} \cdot 4 = 276 \cdot 4 = 1104$。

**形状 $(\mp 3, \pm 1^{23})$**：$m = 1$。设 $S = \{i \colon x_i \equiv 1 \pmod 4\}$，要求 $S \in \mathcal{G}_{24}$。模 4 下 $1 \equiv 1$、$-3 \equiv 1$、$-1 \equiv 3$、$3 \equiv 3$，所以给定 $S$ 和 $\pm 3$ 所在位置 $j$ 后：若 $j \in S$ 则 $x_j = -3$，否则 $x_j = 3$；其余位置在 $S$ 内取 $1$、在 $S$ 外取 $-1$。向量由 $(S, j)$ 唯一确定。坐标和：$j \in S$ 时为 $(\lvert S \rvert - 1) - 3 - (24 - \lvert S \rvert) = 2\lvert S \rvert - 28$；$j \notin S$ 时为 $\lvert S \rvert + 3 - (23 - \lvert S \rvert) = 2\lvert S \rvert - 20$。码字重量 $\lvert S \rvert \equiv 0 \pmod 4$，两者都 $\equiv 4 \pmod 8$，满足 (iii)。故共 $2^{12} \cdot 24 = 98304$。

合计 $97152 + 1104 + 98304 = 196560$。

**形状 $(\pm 4, \pm 2^4, 0^{19})$**：平方和 $16 + 16 = 32$ 也对，但 $\{x_i \equiv 2 \bmod 4\}$ 是 4 元集，而 $\mathcal{G}_{24}$ 没有重量 4 的码字（最小距离 8），所以这类向量不在格中。

</details>

**4.** 由公式 $\lvert \mathrm{PSL}_2(\mathbb{F}_q) \rvert = q(q^2-1)/\gcd(2,q-1)$ 计算 $\mathrm{PSL}_2(\mathbb{F}_7)$ 与 $\mathrm{PSL}_2(\mathbb{F}_{11})$ 的阶，并解释为什么 $q = 4$ 与 $q = 5$ 给出同一个阶。

<details markdown="1"><summary>点击显示答案</summary>

$q = 7$：$\gcd(2, 6) = 2$，阶 $= 7 \cdot 48 / 2 = 168 = 2^3 \cdot 3 \cdot 7$。

$q = 11$：$\gcd(2, 10) = 2$，阶 $= 11 \cdot 120 / 2 = 660 = 2^2 \cdot 3 \cdot 5 \cdot 11$。

$q = 4$：特征 2，$-I = I$，中心平凡，$\gcd(2, 3) = 1$，阶 $= 4 \cdot 15 = 60$。$q = 5$：$\gcd(2,4) = 2$，阶 $= 5 \cdot 24 / 2 = 60$。两者都同构于 $A_5$。$q=5$ 的情形可直接引用"60 阶单群只有 $A_5$"；$q = 4$ 的情形也可以直接看出来：$\mathrm{PSL}_2(\mathbb{F}_5)$ 作用在射影直线 $\mathbb{P}^1(\mathbb{F}_5)$ 的 6 个点上，$\mathrm{PSL}_2(\mathbb{F}_4)$ 作用在 $\mathbb{P}^1(\mathbb{F}_4)$ 的 5 个点上，后者给出单同态到 $S_5$ 且像在 $A_5$ 中（单群没有到 $\mathbb{Z}/2$ 的非平凡同态，复合符号映射后平凡），阶数相等即得同构。

因为 60 阶以下没有非阿贝尔单群、60 阶只有 $A_5$，而 61 到 167 之间也没有其他非阿贝尔单群，168 阶的 $\mathrm{PSL}_2(\mathbb{F}_7)$ 是第二小的非阿贝尔单群。

</details>

**5.** 设 $V^\natural = \bigoplus V_n$ 满足 $V_0 = \mathbf{1}$、$V_1 = 0$、$V_2 = \mathbf{1} \oplus \mathbf{196883}$。已知 $\chi_{196883}(2\mathrm{B}) = 275$，写出 $T_{2\mathrm{B}}$ 的前两项，并手算 $\eta(\tau)^{24}/\eta(2\tau)^{24} + 24$ 展开到 $q^1$ 项加以比较。

<details markdown="1"><summary>点击显示答案</summary>

由定义 $T_g = \sum_n \operatorname{tr}(g \mid V_n) q^{n-1}$：

- $n = 0$：$V_0$ 平凡，迹为 1，贡献 $q^{-1}$；
- $n = 1$：$V_1 = 0$，常数项为 0；
- $n = 2$：迹为 $\chi_{\mathbf{1}}(2\mathrm{B}) + \chi_{196883}(2\mathrm{B}) = 1 + 275 = 276$，贡献 $276\,q$。

故 $T_{2\mathrm{B}} = q^{-1} + 276\,q + O(q^2)$。

另一方面，$\eta(\tau)^{24}/\eta(2\tau)^{24}$ 中 $q$ 的幂次为 $24/24 - 48/24 = -1$，乘积部分为

$$\prod_{n\ge1}\frac{(1-q^n)^{24}}{(1-q^{2n})^{24}} = \prod_{n \ge 1}(1 + q^n)^{-24}.$$

只需展开到 $q^2$（因为前面还要乘 $q^{-1}$）：

$$(1+q)^{-24} = 1 - 24q + \binom{25}{2}q^2 + \cdots = 1 - 24q + 300q^2 + \cdots, \qquad (1+q^2)^{-24} = 1 - 24q^2 + \cdots,$$

相乘得 $1 - 24q + (300 - 24)q^2 + \cdots = 1 - 24q + 276q^2 + \cdots$。乘以 $q^{-1}$ 再加 24：

$$\frac{\eta(\tau)^{24}}{\eta(2\tau)^{24}} + 24 = q^{-1} + 276\,q + \cdots.$$

与 $T_{2\mathrm{B}}$ 的前两项完全一致：特征标值 275 加上平凡表示的 1，恰好等于 $\eta$ 商展开里的 $300 - 24$。月光定理断言两者在所有系数上相等。

</details>

---

## 参考

- Dummit & Foote, *Abstract Algebra*, 第 4 章（群作用、Sylow 定理与小阶群的单性）、第 6 章（$p$-群、合成列与 Jordan–Hölder 定理、单群）。
- Conway & Sloane, *Sphere Packings, Lattices and Groups*（SPLAG），第 4 章（Golay 码与 Leech 格的构造，§11）、第 10 章（Golay 码、Mathieu 群与 Steiner 系统）、第 11 章（Leech 格自同构群的阶）、第 29 章（魔群与 Griess 代数）。
- Conway, Curtis, Norton, Parker, Wilson, *ATLAS of Finite Groups*, Oxford, 1985（散在群的阶、共轭类与特征标表）。
- R. L. Griess, "The friendly giant", *Inventiones Mathematicae* 69 (1982)。
- M. Aschbacher, "The Status of the Classification of the Finite Simple Groups", *Notices of the AMS*, 2004。
- M. Ronan, *Symmetry and the Monster*（科普读物，分类定理与魔群月光的历史）。
