# 伽罗瓦表示与 Artin $L$-函数

> **路线图位置**：数论与自守形式 第 5 章（第一部分：经典解析数论与 $L$-函数家族）
> **前置知识**：[第 3 章](./03-dirichlet-characters-and-l-functions.md)、[第 4 章](./04-number-fields-and-dedekind-zeta.md)、伽罗瓦理论（[抽象代数第 5 章](../../abstract-algebra/docs/05-galois-theory.md)）、有限群复表示（[抽象代数第 6 章](../../abstract-algebra/docs/06-group-representations.md)）
> **学习目标**：掌握伽罗瓦扩张中的分解群、惰性群与 **Frobenius 共轭类 $\mathrm{Frob}_p$**；定义有限维复伽罗瓦表示的 **Artin $L$-函数**并验证其局部因子良定；掌握四大形式性质与正则表示分解 $\zeta_K(s) = \prod_{\rho\in\mathrm{Irr}} L(s,\rho)^{\dim\rho}$（以 $S_3$ 数域完整拆解）；理解 **Artin 猜想**及其与朗兰兹互反律的联系；建立通往连续 $\ell$-进伽罗瓦表示与代数几何平展上同调的桥梁。

---

## 1. 一句话总结

**对于数域的对称群作用在一个向量空间上的每一种方式（伽罗瓦表示 $\rho$），Artin 把 Frobenius 对称元素的特征多项式装进欧拉乘积，造出一个 $L(s,\rho)$；它把非阿贝尔数域的 Dedekind $\zeta_K(s)$ 彻底拆解为不可约原子，并直指朗兰兹纲领。**

---

## 2. 分解群、惰性群与 Frobenius 共轭类

设 $K/\mathbb{Q}$ 是一个有限**伽罗瓦扩张**，记其伽罗瓦群为 $G = \operatorname{Gal}(K/\mathbb{Q})$（见[抽象代数第 5 章](../../abstract-algebra/docs/05-galois-theory.md)）。任取一个有理素数 $p$，它在 $\mathcal{O}_K$ 中分解为

$$p\mathcal{O}_K = \mathfrak{p}_1^{e_1} \mathfrak{p}_2^{e_2} \cdots \mathfrak{p}_g^{e_g}.$$

由于 $G$ 作用在 $\mathcal{O}_K$ 上并保持 $p\mathcal{O}_K$ 不变，它作用在素理想集合 $\{\mathfrak{p}_1, \dots, \mathfrak{p}_g\}$ 上，且可以证明该作用是**传递的**（由中国剩余定理反证）。因此所有素理想彼此共轭，从而所有分歧指数相等（$e_i = e$），所有惯性次数相等（$f_i = f$），基本等式简化为

$$efg = \lvert G \rvert = [K\colon \mathbb{Q}].$$

### 2.1 分解群与惰性群

固定一个素理想 $\mathfrak{p} \mid p$，记剩余域 $k_{\mathfrak{p}} = \mathcal{O}_K/\mathfrak{p} \cong \mathbb{F}_{p^f}$。定义：
- **分解群（decomposition group）**：稳定 $\mathfrak{p}$ 的子群 $D_{\mathfrak{p}} = \{\sigma \in G \colon \sigma(\mathfrak{p}) = \mathfrak{p}\}$。由轨道-稳定子定理，$|D_{\mathfrak{p}}| = |G|/g = ef$。
- **剩余域自同构同态**：每个 $\sigma \in D_{\mathfrak{p}}$ 自然诱导出剩余域的 $\mathbb{F}_p$-自同构 $\bar\sigma \in \operatorname{Gal}(k_{\mathfrak{p}}/\mathbb{F}_p)$。可以证明该同态 $\pi_{\mathfrak{p}}\colon D_{\mathfrak{p}} \to \operatorname{Gal}(k_{\mathfrak{p}}/\mathbb{F}_p)$ 是**满射**。
- **惰性群（inertia group）**：上述同态的核

$$I_{\mathfrak{p}} = \ker(\pi_{\mathfrak{p}}) = \{\sigma \in D_{\mathfrak{p}} \colon \sigma(x) \equiv x \pmod{\mathfrak{p}} \text{ 对所有 } x \in \mathcal{O}_K\}.$$

于是我们有一条短正合列：

$$1 \longrightarrow I_{\mathfrak{p}} \longrightarrow D_{\mathfrak{p}} \xrightarrow{\;\pi_{\mathfrak{p}}\;} \operatorname{Gal}(k_{\mathfrak{p}}/\mathbb{F}_p) \longrightarrow 1.$$

由于 $|\operatorname{Gal}(k_{\mathfrak{p}}/\mathbb{F}_p)| = f$，惰性群的阶恰好就是分歧指数：$|I_{\mathfrak{p}}| = e$。

### 2.2 Frobenius 元素与共轭类

有限域扩张 $k_{\mathfrak{p}}/\mathbb{F}_p$ 的伽罗瓦群是 $f$ 阶循环群，拥有一个**典范生成元**——**Frobenius 自同构** $\phi_p\colon \bar x \mapsto \bar x^p$。

因此，任何满足 $\pi_{\mathfrak{p}}(\sigma) = \phi_p$ 的元素 $\sigma \in D_{\mathfrak{p}}$（它在陪集 $\mathrm{Frob}_{\mathfrak{p}} I_{\mathfrak{p}}$ 内）都满足

$$\sigma(x) \equiv x^p \pmod{\mathfrak{p}} \qquad (\forall\, x \in \mathcal{O}_K).$$

特别是当 **$p$ 在 $K$ 中未分歧**（$e = 1$，等价于 $p \nmid D_K$）时，惰性群 $I_{\mathfrak{p}} = \{1\}$ 平凡，此时 $\pi_{\mathfrak{p}}$ 是同构，上述元素**唯一确定**，记作 $\mathrm{Frob}_{\mathfrak{p}} \in D_{\mathfrak{p}}$（其阶恰好是惯性次数 $f$）。

如果换一个素理想 $\mathfrak{p}' = \tau(\mathfrak{p}) \mid p$（$\tau \in G$），结果怎么变？直接核对：
- $D_{\tau(\mathfrak{p})} = \tau D_{\mathfrak{p}} \tau^{-1}$ 且 $I_{\tau(\mathfrak{p})} = \tau I_{\mathfrak{p}} \tau^{-1}$。
- 对任意 $y \in \mathcal{O}_K$，写 $y = \tau(x)$（$x \in \mathcal{O}_K$），利用 $\tau$ 是环同态：

$$(\tau \mathrm{Frob}_{\mathfrak{p}} \tau^{-1})(y) = \tau\big(\mathrm{Frob}_{\mathfrak{p}}(x)\big) \equiv \tau(x^p) = \tau(x)^p = y^p \pmod{\tau(\mathfrak{p})}.$$

因此

$$\boxed{\;\mathrm{Frob}_{\tau(\mathfrak{p})} = \tau\, \mathrm{Frob}_{\mathfrak{p}}\, \tau^{-1}.\;} $$

结论极其漂亮：尽管单个素理想 $\mathfrak{p}$ 的选取带有任意性，但**每个未分歧有理素数 $p$ 在伽罗瓦群 $G = \operatorname{Gal}(K/\mathbb{Q})$ 中确定了一个完全唯一的共轭类**，记作 $\mathrm{Frob}_p$（称为 Frobenius 共轭类）！

以 $K = \mathbb{Q}(i)$ 为例：$G = \{1, c\}$（$c(i)=-i$），未分歧素数为全体奇素数。由于 $i^p = (-1)^{(p-1)/2} i$：
- 当 $p \equiv 1 \pmod 4$ 时，$i^p = i \implies \mathrm{Frob}_p = 1$（阶 $f=1$，分裂）；
- 当 $p \equiv 3 \pmod 4$ 时，$i^p = -i = c(i) \implies \mathrm{Frob}_p = c$（阶 $f=2$，惰性）。

---

## 3. 有限维复伽罗瓦表示与 Artin 局部因子

一个有限维复**伽罗瓦表示**是指群同态

$$\rho\colon \operatorname{Gal}(K/\mathbb{Q}) \longrightarrow \mathrm{GL}(V),$$

其中 $V$ 是有限维复向量空间（见[抽象代数第 6 章](../../abstract-algebra/docs/06-group-representations.md)）。用 John Baez 在 *Post-Millennium Problem 1* 中的生动画法来说，它就是“数域的对称群能够作用在向量空间上的每一种方式”（each way the symmetries of a number field can act on a vector space）。

（由于每个有限伽罗瓦扩张都可以视作绝对伽罗瓦群 $G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ 的商群，Artin 表示也可以等价地看成通过某个有限商群分解的、像有限的同态 $\rho\colon G_{\mathbb{Q}} \to \mathrm{GL}(V)$。）

### 3.1 Artin $L$-函数的定义与良定性

为了给每个素数 $p$ 指定一个不依赖任何选择的局部欧拉因子，我们取一个 $\mathfrak{p}\mid p$，考虑**惰性不变子空间**：

$$V^{I_{\mathfrak{p}}} = \{v \in V \colon \rho(\sigma)v = v \text{ 对所有 } \sigma \in I_{\mathfrak{p}}\}.$$

Emil Artin（1923）定义 **Artin $L$-函数**为

$$\boxed{\;L(s, \rho) = \prod_{p\in\mathcal{P}} L_p(s, \rho), \qquad L_p(s, \rho) = \det\!\Big(I - \rho(\mathrm{Frob}_{\mathfrak{p}})\big\rvert_{V^{I_{\mathfrak{p}}}}\, p^{-s}\Big)^{-1}.\;} $$

当 $p$ 未分歧（即几乎所有素数，$p \nmid D_K$）时，$I_{\mathfrak{p}}=\{1\}$ 且 $V^{I_{\mathfrak{p}}} = V$，局部因子就简化成极其优美的形式：

$$L_p(s, \rho) = \det\!\big(I - \rho(\mathrm{Frob}_p)\, p^{-s}\big)^{-1}.$$

**逐条验证良定性（与任何选择无关）**：
1. **$\rho(\mathrm{Frob}_{\mathfrak{p}})$ 确实保持 $V^{I_{\mathfrak{p}}}$ 不变**：因为 $I_{\mathfrak{p}}$ 是 $D_{\mathfrak{p}}$ 的正规子群，对任意 $\eta \in I_{\mathfrak{p}}$ 与 $v \in V^{I_{\mathfrak{p}}}$，有 $\mathrm{Frob}_{\mathfrak{p}}^{-1}\eta\,\mathrm{Frob}_{\mathfrak{p}} \in I_{\mathfrak{p}}$，于是 $\rho(\eta)\rho(\mathrm{Frob}_{\mathfrak{p}})v = \rho(\mathrm{Frob}_{\mathfrak{p}})\rho(\mathrm{Frob}_{\mathfrak{p}}^{-1}\eta\,\mathrm{Frob}_{\mathfrak{p}})v = \rho(\mathrm{Frob}_{\mathfrak{p}})v$。
2. **与 $\mathrm{Frob}_{\mathfrak{p}}$ 模 $I_{\mathfrak{p}}$ 的提升选择无关**：若另选 $\sigma' = \mathrm{Frob}_{\mathfrak{p}}\eta$（$\eta\in I_{\mathfrak{p}}$），则在 $V^{I_{\mathfrak{p}}}$ 上 $\rho(\sigma')v = \rho(\mathrm{Frob}_{\mathfrak{p}})(\rho(\eta)v) = \rho(\mathrm{Frob}_{\mathfrak{p}})v$，作用完全相同。
3. **与素理想 $\mathfrak{p}\mid p$ 的选择无关**：若换为 $\mathfrak{p}' = \tau(\mathfrak{p})$（$\tau\in G$），则 $V^{I_{\mathfrak{p}'}} = \rho(\tau)V^{I_{\mathfrak{p}}}$，且 $\rho(\mathrm{Frob}_{\mathfrak{p}'}) = \rho(\tau)\rho(\mathrm{Frob}_{\mathfrak{p}})\rho(\tau)^{-1}$。共轭/相似的线性算子有完全相同的特征多项式和行列式！

### 3.2 收敛性与函数方程预览

由于 $G$ 是有限群，每个 $\rho(\mathrm{Frob}_{\mathfrak{p}})\big\rvert_{V^{I_{\mathfrak{p}}}}$ 都满足某个 $\rho(\mathrm{Frob}_{\mathfrak{p}})^m = I$，因此它的所有特征值 $\alpha_{p,1}, \dots, \alpha_{p,d_p}$（$d_p = \dim V^{I_{\mathfrak{p}}} \le \dim V$）都是**单位根**，满足 $|\alpha_{p,j}| = 1$。于是

$$L_p(s,\rho) = \prod_{j=1}^{d_p} (1 - \alpha_{p,j} p^{-s})^{-1},$$

它在 $\mathrm{Re}(s) = \sigma \gt 1$ 上被 $\zeta(\sigma)^{\dim V}$ 一致控制。因此 $L(s,\rho)$ 在 $\mathrm{Re}(s)\gt 1$ 上绝对收敛、全纯且无零点。

与前三章完全平行，Artin $L$-函数也可以乘上 Artin 导子因子 $N(\rho)^{s/2}$ 与阿基米德 $\Gamma$ 因子 $\Gamma_{\mathbb{R}}(s)^{a^+}\Gamma_{\mathbb{R}}(s+1)^{a^-}$（其中 $a^\pm$ 是复共轭 $c\in G$ 在 $V$ 上的 $\pm 1$ 特征空间维数）得到完备化 $\Lambda(s,\rho)$，满足函数方程

$$\Lambda(s, \rho) = W(\rho)\,\Lambda(1 - s, \rho^\vee),$$

其中 $\rho^\vee$ 是对偶表示（$\rho^\vee(\sigma) = \rho(\sigma^{-1})^T$，在 1 维情形退化为共轭特征 $\bar\chi$），根数 $|W(\rho)| = 1$。

---

## 4. 四大形式性质与正则表示分解

Artin $L$-函数满足四条极其强大的代数形式性质（在 $\mathrm{Re}(s)\gt 1$ 上直接由局部欧拉因子验证）：

1. **直和变乘积**：$L(s, \rho_1 \oplus \rho_2) = L(s, \rho_1)\, L(s, \rho_2)$。因为 $(V_1 \oplus V_2)^{I_{\mathfrak{p}}} = V_1^{I_{\mathfrak{p}}} \oplus V_2^{I_{\mathfrak{p}}}$，分块对角矩阵的行列式等于各块行列式之积。（此外还满足**膨胀不变性**：把 $G = \operatorname{Gal}(K/\mathbb{Q})$ 提升到更大的伽罗瓦群 $\operatorname{Gal}(K'/\mathbb{Q})$ 时 $L$-函数不变。）
2. **1 维情形回到 Dirichlet $L$-函数（Artin 互反律 / Kronecker–Weber 定理）**：任何 1 维表示 $\rho\colon \operatorname{Gal}(K/\mathbb{Q}) \to \mathbb{C}^\times$ 的核对应的固定域是一个**阿贝尔扩张**。由 Kronecker–Weber 定理，它包含在某个分圆域 $\mathbb{Q}(\zeta_q)$ 内。在 $\operatorname{Gal}(\mathbb{Q}(\zeta_q)/\mathbb{Q}) \cong (\mathbb{Z}/q\mathbb{Z})^\times$ 下，未分歧素数 $p \nmid q$ 的 Frobenius 作用为 $\zeta_q \mapsto \zeta_q^p$，恰好对应同余类 $p \bmod q$！因此 $\rho$ 化为一个本原 Dirichlet 特征 $\chi$，且

$$L(s, \rho) = L(s, \chi).$$

3. **诱导不变性**：若 $H = \operatorname{Gal}(K/F) \le G = \operatorname{Gal}(K/\mathbb{Q})$ 对应中间域 $F$，且 $\psi$ 是 $H$ 的表示，则

$$L\!\left(s, \operatorname{Ind}_H^G \psi\right) = L(s, \psi),$$

   其中右端是数域 $F$ 上（相对于扩张 $K/F$）定义的 Artin $L$-函数。特别地，取 $\psi = \mathbf{1}_H$（平凡表示）时，$L(s, \mathbf{1}_H) = \zeta_F(s)$，即 $L(s, \operatorname{Ind}_H^G \mathbf{1}_H) = \zeta_F(s)$。
4. **正则表示分解 Dedekind $\zeta_K(s)$**：对任意有限群 $G$，正则表示 $\mathbb{C}[G] = \operatorname{Ind}_{\{1\}}^G \mathbf{1}$ 按不可约表示分解为 $\mathbb{C}[G] \cong \bigoplus_{\rho \in \mathrm{Irr}(G)} V_\rho^{\oplus \dim\rho}$。由性质 1 与 3 立得

$$\boxed{\;\zeta_K(s) = L(s, \mathbb{C}[G]) = \prod_{\rho \in \mathrm{Irr}(G)} L(s, \rho)^{\dim\rho}.\;} $$

（也可以直接在未分歧素数 $p$ 处眼见为实：$\mathrm{Frob}_p$ 阶为 $f$，它在正则表示 $G$ 上的左乘置换恰好拆成 $g = |G|/f$ 个互不相交的 $f$-轮换！每个 $f$-轮换矩阵 $C_f$ 满足 $\det(I - C_f p^{-s}) = 1 - p^{-fs}$，所以 $L_p(s, \mathbb{C}[G]) = (1 - p^{-fs})^{-g} = \prod_{\mathfrak{p}\mid p}(1 - N(\mathfrak{p})^{-s})^{-1}$！这无需任何高深机器，当场验证了分解。）

### 4.1 非阿贝尔核心算例：$K = \mathbb{Q}(\sqrt[3]{2}, \omega)$ 与 $G = S_3$

设 $\omega = e^{2\pi i/3}$。扩张 $K/\mathbb{Q}$ 是多项式 $x^3 - 2$ 的分裂域，伽罗瓦群 $G = \operatorname{Gal}(K/\mathbb{Q}) \cong S_3$（$6$ 阶非阿贝尔群）。$S_3$ 恰好有三个不可约复表示：
- 平凡表示 $\mathbf{1}$（1 维）：给出 $L(s,\mathbf{1}) = \zeta(s)$。
- 符号表示 $\mathrm{sgn}$（1 维）：其核为 $A_3 = \operatorname{Gal}(K/\mathbb{Q}(\omega))$，所以它来自二次子域 $\mathbb{Q}(\sqrt{-3})$，给出 $L(s,\mathrm{sgn}) = L(s, \chi_3)$（其中 $\chi_3(n) = \left(\frac{-3}{n}\right)$）。
- 标准表示 $\rho_2$（2 维，作用在 $\{(x_1,x_2,x_3)\in\mathbb{C}^3\colon x_1+x_2+x_3=0\}$ 上）。

由于 $1^2 + 1^2 + 2^2 = 6$，正则表示分解给出

$$\zeta_K(s) = \zeta(s)\, L(s, \chi_3)\, L(s, \rho_2)^2.$$

同时，考察非伽罗瓦的三次子域 $F = \mathbb{Q}(\sqrt[3]{2})$，对应子群 $H = \operatorname{Gal}(K/F) \cong S_2$（由复共轭生成）。置换表示 $\operatorname{Ind}_{S_2}^{S_3}\mathbf{1}$ 分解为 $\mathbf{1} \oplus \rho_2$，因此由诱导不变性：

$$\zeta_{\mathbb{Q}(\sqrt[3]{2})}(s) = \zeta(s)\, L(s, \rho_2).$$

我们来逐个共轭类核对所有未分歧素数 $p \nmid 6$ 的局部欧拉因子！

| $\mathrm{Frob}_p$ 共轭类 | 算术条件（$p\nmid 6$） | $\rho_2(\mathrm{Frob}_p)$ 特征值 | $L_p(s,\rho_2)$ | $\zeta(s)L(s,\chi_3)L(s,\rho_2)^2$ 局部因子 | $K$ 中分裂 $(g, f)$ |
| --- | --- | --- | --- | --- | --- |
| $1$（阶 1） | $p\equiv 1\bmod 3$ 且 $2$ 为模 $p$ 立方 | $\{1, 1\}$ | $(1-p^{-s})^{-2}$ | $(1-p^{-s})^{-6}$ | $(6, 1)$ |
| $(12)$（阶 2） | $p\equiv 2\bmod 3$（此时 $\omega^p=\omega^2$） | $\{1, -1\}$ | $(1-p^{-2s})^{-1}$ | $(1-p^{-s})^{-1}(1+p^{-s})^{-1}(1-p^{-2s})^{-2} = (1-p^{-2s})^{-3}$ | $(3, 2)$ |
| $(123)$（阶 3） | $p\equiv 1\bmod 3$ 且 $2$ 非模 $p$ 立方 | $\{\omega, \omega^2\}$ | $(1+p^{-s}+p^{-2s})^{-1}$ | $(1-p^{-s})^{-2}(1+p^{-s}+p^{-2s})^{-2} = (1-p^{-3s})^{-2}$ | $(2, 3)$ |

同时核对 $\zeta_F(s) = \zeta(s)L(s,\rho_2)$：
- 类 $1$：$(1-p^{-s})^{-3}$（$x^3-2$ 分裂为 3 个一次因子）；
- 类 $(12)$：$(1-p^{-s})^{-1}(1-p^{-2s})^{-1}$（$x^3-2$ 分解为 1 个一次 + 1 个二次因子）；
- 类 $(123)$：$(1-p^{-s})^{-1}(1+p^{-s}+p^{-2s})^{-1} = (1-p^{-3s})^{-1}$（$x^3-2$ 在 $\mathbb{F}_p$ 上不可约）。

每个素数的局部因子都分毫不差地咬合在一起！这正是 20 世纪最伟大的数论交响乐之一：用 $S_3$ 的表示论直接统合了三次互反律的素数分裂。

---

## 5. Artin 猜想与通往朗兰兹互反律的桥梁

### 5.1 Artin 猜想与 Brauer 定理

看到正则表示分解 $\zeta_K(s) = \zeta(s)\prod_{\rho\neq \mathbf{1}} L(s,\rho)^{\dim\rho}$，以及 $L(s,\chi)$（$\dim\rho=1$ 非平凡）总是整函数，Emil Artin 在 1923 年提出了著名的猜想：

**Artin 猜想**：对每一个有限维、不可约、非平凡的复伽罗瓦表示 $\rho\colon \operatorname{Gal}(K/\mathbb{Q}) \to \mathrm{GL}(V)$，其 Artin $L$-函数 $L(s,\rho)$ 都能解析延拓为整个复平面 $\mathbb{C}$ 上的**整函数**（无任何极点）。

至今的进展可以概括为三层：
1. **亚纯延拓与函数方程已完全解决**：Brauer（1947）证明了有限群的每个特征 $\chi_\rho$ 都可以写成“从子群 1 维表示诱导出来的特征”的**整系数**线性组合（$\chi_\rho = \sum_i n_i \operatorname{Ind}_{H_i}^G \psi_i$，$n_i \in \mathbb{Z}$）。利用形式性质 1–3，就有

$$L(s, \rho) = \prod_i L(s, \psi_i)^{n_i}.$$

   因为右端是 Hecke $L$-函数（1 维）的有限幂乘积，所以 $L(s,\rho)$ 的**全平面亚纯延拓与函数方程彻底成立**！唯一卡住的地方是 $n_i$ 可能是**负数**，导致分母零点可能造出未知极点。
2. **已知整性的特例**：
   - $\dim\rho = 1$：完全成立（化为非主 Dirichlet $L$-函数）。
   - $\dim\rho = 2$：射影像为二面体群 $D_n$、四面体群 $A_4$、八面体群 $S_4$ 的情形，已由 Hecke、Langlands（1980）和 Tunnell（1981）证明；二十面体群 $A_5$ 的**奇**表示情形（即 $\det\rho(c)=-1$）已随 Serre 模性猜想（Khare–Wintenberger, Kisin, 2009）基本解决（见[第 7s2 章](./07s2-mod-p-galois-representations-serre-conjecture.md)）。
   - 如上例的 $L(s,\rho_2) = \zeta_{\mathbb{Q}(\sqrt[3]{2})}(s)/\zeta(s)$，也早已知是整函数（且对应于权 $1$ 模形式，第 7 章会看到）。
3. **一般情形（如完全偶的 $A_5$ 表示及多数 $\dim\rho \ge 3$ 表示）仍广泛开放**。

### 5.2 为什么 Artin 猜想是朗兰兹互反律的直接推论？

在[第 8 章](./08-cuspidal-automorphic-representations.md)和[第 9 章](./09-langlands-reciprocity-and-grh.md)中，你会看到**朗兰兹互反律**（*Post-Millennium Problem 1* 的前半部分）预测：对于每一个不可约的 $n$ 维复伽罗瓦表示 $\rho\colon G_{\mathbb{Q}}\to \mathrm{GL}_n(\mathbb{C})$，都存在唯一的 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上的幺正**尖点自守表示** $\pi_\rho$，使得它们的 $L$-函数完全相等：

$$L(s, \rho) = L(s, \pi_\rho).$$

而根据 Godement–Jacquet 定理，**$\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$（$n \ge 2$，或 $n=1$ 非平凡）的任何尖点自守表示的 $L$-函数 $L(s,\pi)$ 自动是整函数！**因此，只要朗兰兹互反律成立，Artin 猜想（以及所有 Artin $L$-函数非平凡零点在 $\mathrm{Re}(s)=1/2$ 上的广义黎曼猜想）都会作为直接推论瞬间倒下！

---

## 6. 迈向 $\ell$-进伽罗瓦表示

复伽罗瓦表示 $\rho\colon G_{\mathbb{Q}} \to \mathrm{GL}_n(\mathbb{C})$ 已经非常迷人，但它有一个根本局限：绝对伽罗瓦群 $G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ 是一个**投射有限群**（紧致且完全不连通），而复矩阵群 $\mathrm{GL}_n(\mathbb{C})$ 在单位矩阵附近没有非平凡的小子群（no small subgroups）。因此，**任何连续同态 $G_{\mathbb{Q}} \to \mathrm{GL}_n(\mathbb{C})$ 都自动具有有限像**！

这意味着复 Artin 表示的特征值永远只能是单位根，它无法承载来自椭圆曲线（如 $a_p = p+1 - |E(\mathbb{F}_p)|$ 满足 $|a_p| \le 2\sqrt{p}$）或更高维代数簇的 $L$-函数！

解决办法令人拍案叫绝：把拓扑与 $G_{\mathbb{Q}}$ 不兼容的复数域 $\mathbb{C}$，换成同样完全不连通的 **$\ell$-进数域 $\mathbb{Q}_\ell$**（下一章正式构造，其中 $\ell$ 是某个辅助素数）！这样我们就得到**连续 $\ell$-进伽罗瓦表示**：

$$\rho\colon G_{\mathbb{Q}} \longrightarrow \mathrm{GL}_n(\mathbb{Q}_\ell),$$

它只需在有限个坏素数集合 $S$ 外未分歧。对每个好素数 $p \notin S$，局部欧拉因子同样定义为

$$L_p(s, \rho) = \det\!\big(I - \rho(\mathrm{Frob}_p)\, p^{-s}\big)^{-1}$$

（在来自几何的“相容系”中，特征多项式的系数其实落在 $\mathbb{Q}$ 甚至 $\mathbb{Z}$ 里，与辅助素数 $\ell$ 无关！）。

在[代数几何第 6 章：Weil 上同调与平展上同调](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)中，你会看到最核心的几何来源：
- **椭圆曲线 $E/\mathbb{Q}$**：其 $\ell$-进 Tate 模 $V_\ell(E) = T_\ell(E)\otimes_{\mathbb{Z}_\ell}\mathbb{Q}_\ell$ 给出 2 维表示 $\rho_{E,\ell}\colon G_{\mathbb{Q}} \to \mathrm{GL}_2(\mathbb{Q}_\ell)$，对好素数 $p$ 满足 $\mathrm{tr}(\rho_{E,\ell}(\mathrm{Frob}_p)) = a_p = p+1-|E(\mathbb{F}_p)|$、$\det(\rho_{E,\ell}(\mathrm{Frob}_p)) = p$（特征值模长为 $p^{1/2}$，即**权 $k=1$**）。
- **一般光滑射影簇 $X/\mathbb{Q}$**：其平展上同调 $H^k_{\mathrm{\acute{e}t}}(X_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)$ 给出权为 $k$ 的相容 $\ell$-进伽罗瓦表示系统，对应 Hasse–Weil 因子 $L(H^k(X), s)$——其中 Frobenius 特征值模长为 $p^{k/2}$，这正是[第 9 章](./09-langlands-reciprocity-and-grh.md)中 $L(M,s) = L(s - k/2, \pi)$ 那个关键移位 $-k/2$ 的来源！

| 对比维度 | 复伽罗瓦表示（Artin） | 连续 $\ell$-进伽罗瓦表示 |
| --- | --- | --- |
| 目标群 | $\mathrm{GL}_n(\mathbb{C})$ | $\mathrm{GL}_n(\mathbb{Q}_\ell)$（如 $\mathbb{Q}_\ell$ 上平展上同调） |
| 连续同态的像 | 必为有限群（通过某个 $K/\mathbb{Q}$） | 可以是无限群（如开子群 $\mathrm{GL}_2(\mathbb{Z}_\ell)$） |
| 好素数 $\mathrm{Frob}_p$ 特征值 | 单位根（模长 $1$，权 $k=0$） | 代数整数（几何来源时模长 $p^{k/2}$，权 $k$） |
| 典型例子 | $S_3$ 数域 $\mathbb{Q}(\sqrt[3]{2},\omega)$ 的 $\rho_2$ | 椭圆曲线 $V_\ell(E)$、簇的 $H^k_{\mathrm{\acute{e}t}}(X_{\overline{\mathbb{Q}}},\mathbb{Q}_\ell)$ |
| 对应 $L$-函数 | Artin $L(s,\rho)$ | Hasse–Weil $L(H^k(X), s)$、$L(E,s)$ |

---

## 7. 小结

1. 有限伽罗瓦扩张 $K/\mathbb{Q}$ 中，每个素理想 $\mathfrak{p}\mid p$ 有短正合列 $1\to I_{\mathfrak{p}}\to D_{\mathfrak{p}}\to \operatorname{Gal}(k_{\mathfrak{p}}/\mathbb{F}_p)\to 1$；未分歧素数 $p\nmid D_K$ 唯一决定一个 Frobenius 共轭类 $\mathrm{Frob}_p \subset G$（满足 $\mathrm{Frob}_{\mathfrak{p}}(x)\equiv x^p\pmod{\mathfrak{p}}$）。
2. 对有限维复表示 $\rho\colon G\to \mathrm{GL}(V)$，Artin $L$-函数的局部因子 $L_p(s,\rho) = \det(I-\rho(\mathrm{Frob}_{\mathfrak{p}})|_{V^{I_{\mathfrak{p}}}} p^{-s})^{-1}$ 与一切辅助选择无关；未分歧时简化为 $\det(I-\rho(\mathrm{Frob}_p)p^{-s})^{-1}$。
3. 四大形式性质（直和变乘积、1 维回到 Dirichlet $L$-函数、诱导不变性、正则表示分解）给出 $\zeta_K(s)=\prod_{\rho\in\mathrm{Irr}(G)} L(s,\rho)^{\dim\rho}$；在 $S_3$ 数域 $\mathbb{Q}(\sqrt[3]{2},\omega)$ 上化为 $\zeta_K=\zeta\cdot L(\chi_3)\cdot L(\rho_2)^2$。
4. Brauer 诱导定理已证 Artin $L$-函数的亚纯延拓与函数方程；断言非平凡不可约 $L(s,\rho)$ 为整函数的 Artin 猜想，将是朗兰兹互反律的直接推论。
5. 因 $G_{\mathbb{Q}}$ 投射有限，连续复表示必有有限像；引入连续 $\ell$-进伽罗瓦表示 $\rho\colon G_{\mathbb{Q}}\to \mathrm{GL}_n(\mathbb{Q}_\ell)$ 才得以接通椭圆曲线与高维代数簇的平展上同调。

---

## 自检问题

**1.** 设 $K/\mathbb{Q}$ 为有限伽罗瓦扩张，$G = \operatorname{Gal}(K/\mathbb{Q})$，素数 $p$ 在 $K$ 中未分歧。证明：$p$ 在 $K$ 中**完全分裂**当且仅当 Frobenius 共轭类 $\mathrm{Frob}_p = \{1\}$。

<details markdown="1"><summary>点击显示答案</summary>

因 $p$ 未分歧，$e = 1$，且 $I_{\mathfrak{p}} = \{1\}$，故分解群同构于剩余域伽罗瓦群：$D_{\mathfrak{p}} \cong \operatorname{Gal}(k_{\mathfrak{p}}/\mathbb{F}_p)$。这个循环群的阶是惯性次数 $f$，且由 $\mathrm{Frob}_{\mathfrak{p}}$ 生成。因此 $\mathrm{Frob}_{\mathfrak{p}}$ 的阶恰好等于 $f$。

- $p$ 完全分裂 $\iff g = |G|$ $\iff f = |G|/g = 1$（因 $e=1$ 且 $efg=|G|$） $\iff \mathrm{Frob}_{\mathfrak{p}}$ 的阶为 $1$ $\iff \mathrm{Frob}_{\mathfrak{p}} = 1$。
- 因为 $\{1\}$ 在 $G$ 中自成一个共轭类，这等价于 Frobenius 共轭类 $\mathrm{Frob}_p = \{1\}$。

</details>

**2.** 在正文 4.1 节的 $S_3$ 数域 $K = \mathbb{Q}(\sqrt[3]{2}, \omega)$ 中，取具体的素数 $p = 5$ 与 $p = 7$，判断它们各自的 $\mathrm{Frob}_p$ 属于 $S_3$ 的哪个共轭类，并写出 $L_p(s,\rho_2)$。

<details markdown="1"><summary>点击显示答案</summary>

- **$p = 5$**：因 $5 \equiv 2 \pmod 3$，有 $\omega^5 = \omega^2 \neq \omega$，故 $\mathrm{Frob}_5$ 在二次子域 $\mathbb{Q}(\omega)$ 上非平凡，必为奇置换，即属于共轭类 **$(12)$**（阶 2）。（检验 $x^3-2 \bmod 5$：$3^3 = 27 \equiv 2 \pmod 5$，分解为 $(x-3)(x^2+3x+4)$，恰好一个一次因子和一个不可约二次因子！）因此 $L_5(s,\rho_2) = (1 - 5^{-2s})^{-1}$。
- **$p = 7$**：因 $7 \equiv 1 \pmod 3$，有 $\omega^7 = \omega$，故 $\mathrm{Frob}_7 \in A_3 = \{1, (123), (132)\}$。接下来检验 $2$ 是否为模 $7$ 立方：计算非零元的立方得 $1^3=1, 2^3\equiv 1, 3^3\equiv 6\equiv -1, 4^3\equiv 1, 5^3\equiv -1, 6^3\equiv -1 \pmod 7$。所有立方只有 $\{\pm 1\}$，不含 $2$！所以 $x^3-2$ 在 $\mathbb{F}_7$ 上不可约，故 $\mathrm{Frob}_7$ 属于共轭类 **$(123)$**（阶 3），从而 $L_7(s,\rho_2) = (1 + 7^{-s} + 7^{-2s})^{-1}$。

</details>

**3.** 设 $\rho\colon G \to \mathrm{GL}(V)$ 是有限群 $G$ 的复表示，对偶表示定义为 $\rho^\vee(\sigma) = \rho(\sigma^{-1})^T$。验证：对 1 维表示 $\chi\colon G \to \mathbb{C}^\times$，有 $\chi^\vee = \bar\chi$；且对任意未分歧素数 $p$，若 $\rho(\mathrm{Frob}_p)$ 的特征值为 $\{\alpha_1, \dots, \alpha_n\}$，则 $\rho^\vee(\mathrm{Frob}_p)$ 的特征值恰好是 $\{\bar\alpha_1, \dots, \bar\alpha_n\}$。

<details markdown="1"><summary>点击显示答案</summary>

对于 1 维表示 $\chi$，转置无作用，且因 $G$ 是有限群，$|\chi(\sigma)| = 1$，故 $\chi^\vee(\sigma) = \chi(\sigma^{-1}) = \chi(\sigma)^{-1} = \overline{\chi(\sigma)}$。

对于一般 $n$ 维表示，因为转置不改变矩阵的特征值，矩阵 $\rho^\vee(\mathrm{Frob}_p) = \rho(\mathrm{Frob}_p^{-1})^T$ 与 $\rho(\mathrm{Frob}_p)^{-1}$ 有完全相同的特征值，即 $\{\alpha_1^{-1}, \dots, \alpha_n^{-1}\}$。又因为 $G$ 是有限群，每个特征值 $\alpha_j$ 都是单位根（满足 $|\alpha_j| = 1$），所以 $\alpha_j^{-1} = \bar\alpha_j$。故 $\rho^\vee(\mathrm{Frob}_p)$ 的特征值恰好是 $\{\bar\alpha_1, \dots, \bar\alpha_n\}$。

</details>

**4.** 设 $G = \operatorname{Gal}(K/\mathbb{Q})$，正则表示 $\mathbb{C}[G]$ 在未分歧素数 $p$ 处的 Frobenius 作用是左乘 $\mathrm{Frob}_p$。证明 $\det(I - \mathrm{reg}(\mathrm{Frob}_p) p^{-s})^{-1} = \prod_{\mathfrak{p}\mid p}(1 - N(\mathfrak{p})^{-s})^{-1}$。

<details markdown="1"><summary>点击显示答案</summary>

设 $\sigma = \mathrm{Frob}_{\mathfrak{p}} \in G$，其阶为惯性次数 $f$。以 $G$ 的元素作为 $\mathbb{C}[G]$ 的基，左乘 $\sigma$ 将 $G$ 划分为若干个左/右轨道 $\langle \sigma \rangle h$（$h$ 取遍 $\langle \sigma \rangle$ 的右陪集代表元）。每个轨道的大小都等于 $|\langle \sigma \rangle| = f$，且轨道个数为 $g = |G|/f$（因为 $p$ 未分歧，$e=1$，所以 $fg=|G|$）。

因此 $\mathbb{C}[G]$ 分解为 $g$ 个 $\sigma$-不变的 $f$ 维子空间直和，在每个子空间上 $\sigma$ 是标准的 $f$-轮换置换矩阵 $C_f$（满足 $C_f^f = I$）。直接计算特征行列式（或注意 $C_f$ 的特征值为全体 $f$ 次单位根 $e^{2\pi i j/f}$，$j=0,\dots,f-1$）：

$$\det(I - C_f p^{-s}) = \prod_{j=0}^{f-1} \left(1 - e^{2\pi i j/f} p^{-s}\right) = 1 - p^{-fs}.$$

把 $g$ 个块乘起来并取倒数：

$$\det(I - \mathrm{reg}(\sigma) p^{-s})^{-1} = (1 - p^{-fs})^{-g} = \prod_{\mathfrak{p}\mid p} (1 - N(\mathfrak{p})^{-s})^{-1},$$

因为 $p$ 上方恰好有 $g$ 个素理想，且每个范数都是 $N(\mathfrak{p}) = p^f$。

</details>

**5.** 在 1 维情形 $\rho = \chi$（对应模 $q$ 本原非平凡特征）时，验证正文第 3.2 节中给出的 Artin 阿基米德因子 $\Gamma_{\mathbb{R}}(s)^{a^+}\Gamma_{\mathbb{R}}(s+1)^{a^-}$ 与第 3 章的完备化因子 $\left(\frac{q}{\pi}\right)^{(s+\kappa)/2}\Gamma\!\left(\frac{s+\kappa}{2}\right)$ 完全一致。

<details markdown="1"><summary>点击显示答案</summary>

1 维表示 $V = \mathbb{C}$ 中，复共轭 $c \in \operatorname{Gal}(\mathbb{Q}(\zeta_q)/\mathbb{Q}) \cong (\mathbb{Z}/q\mathbb{Z})^\times$ 对应 $-1 \bmod q$，故 $\rho(c) = \chi(-1) = (-1)^\kappa$。

- 若 $\chi$ 为偶特征（$\kappa = 0$），则 $\rho(c) = +1$，特征空间维数为 $a^+ = 1, a^- = 0$。Artin 阿基米德因子为 $\Gamma_{\mathbb{R}}(s) = \pi^{-s/2}\Gamma(s/2)$，乘以导子因子 $N(\chi)^{s/2} = q^{s/2}$ 得 $(q/\pi)^{s/2}\Gamma(s/2)$，与第 3 章一致。
- 若 $\chi$ 为奇特征（$\kappa = 1$），则 $\rho(c) = -1$，特征空间维数为 $a^+ = 0, a^- = 1$。Artin 阿基米德因子为 $\Gamma_{\mathbb{R}}(s+1) = \pi^{-(s+1)/2}\Gamma\!\left(\frac{s+1}{2}\right)$，乘以导子因子 $q^{s/2}$ 得 $\pi^{-1/2} q^{-1/2} \cdot (q/\pi)^{(s+1)/2}\Gamma\!\left(\frac{s+1}{2}\right)$，与第 3 章的完备化因子仅差一个与 $s$ 无关的非零常数 $\sqrt{q/\pi}$（函数方程两侧会直接约去！）。

</details>

---

## 参考

- Neukirch, *Algebraic Number Theory*, 第 I 章第 9 节（分解群、惰性群与 Frobenius）、第 VII 章第 10 节（Artin $L$-函数、Brauer 定理与正则表示分解）。
- Serre, *Linear Representations of Finite Groups*, 第 1–2 部分（表示论与 Brauer 诱导定理）。
- Murty & Murty, *Non-vanishing of $L$-functions and Applications*, 第 2 章（Artin $L$-函数、Artin 猜想与 $\mathrm{GL}_2$ 进展）。
- Gelbart, "An Elementary Introduction to the Langlands Program", *Bull. Amer. Math. Soc.* 10 (1984), 177–219（从 Artin $L$-函数到朗兰兹互反律的经典导览）。
