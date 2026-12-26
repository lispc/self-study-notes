# 积分核算子与 Hilbert–Schmidt 算子

> 路线图位置：分析与偏微分方程 · 第 3 章
> 前置知识：[第 1 章](./01-measure-lebesgue-lp.md)（Fubini–Tonelli 换序与 $L^2$ 空间）、[第 2 章](./02-hilbert-spaces-spectral-theory.md)（正交规范基、Parseval 等式、伴随算子与紧自伴算子谱定理）。
> 学习目标：理解平方可积积分核 $K(x,y)$ 如何诱导有界紧算子，证明伴随算子的核为 $K^*(x,y)=\overline{K(y,x)}$，完整证明 Hilbert–Schmidt 核心恒等式 $\lVert T\rVert_{\mathrm{HS}}^2 = \operatorname{tr}(T^*T) = \iint \lvert K\rvert^2 = \sum \lvert\lambda_n\rvert^2$（含基无关性），并看清有限矩阵核配对恒等式 $\langle Kf, g\rangle = \langle f, K^*g\rangle$ 如何成为 Kudla 跷跷板的有限维原型。

---

## 1. 一句话总结

**Hilbert–Schmidt 算子是"矩阵的 Frobenius 范数 $\sqrt{\sum \lvert A_{ij}\rvert^2}$ 有限"在无穷维 $L^2$ 上的精准化身：只要积分核 $K(x,y)$ 平方可积，算子就自动有界、紧，它的平方范数既等于核的 $L^2$ 能量又等于奇异值/特征值的平方和，而它的伴随配对仅凭一次 Fubini 换序即可成立——这正是 Kudla 跷跷板的骨架。**

---

## 2. 从矩阵乘法到积分核算子

有限维里最熟悉的线性算子是 $m\times n$ 矩阵 $A = (A_{ij})$，它把向量 $v\in\mathbb{C}^n$ 映成 $(Av)_i = \sum_{j=1}^n A_{ij} v_j$。把离散下标 $i, j$ 换成测度空间 $(X, \nu)$ 与 $(Y, \mu)$ 上的连续点 $x, y$，把求和换成积分，就得到**积分核算子**：

$$(Tf)(x) = \int_Y K(x, y)\,f(y)\,\mathrm{d}\mu(y).$$

| 有限维矩阵（$\mathbb{C}^n \to \mathbb{C}^m$） | 积分核算子（$L^2(Y,\mu) \to L^2(X,\nu)$） |
| --- | --- |
| 矩阵元素 $A_{ij}$ | 积分核 $K(x, y)$ |
| $(Av)_i = \sum_j A_{ij} v_j$ | $(Tf)(x) = \int_Y K(x,y)f(y)\,\mathrm{d}\mu(y)$ |
| 共轭转置 $(A^*)_{ji} = \overline{A_{ij}}$ | 伴随核 $K^*(y,x) = \overline{K(x,y)}$ |
| 矩阵乘法 $(AB)_{ik} = \sum_j A_{ij} B_{jk}$ | 核复合 $K_{ST}(x,z) = \int K_S(x,y)K_T(y,z)\,\mathrm{d}y$ |
| Frobenius 范数平方 $\sum_{i,j}\lvert A_{ij}\rvert^2$ | 核能量 $\iint_{X\times Y}\lvert K(x,y)\rvert^2\,\mathrm{d}\nu(x)\mathrm{d}\mu(y)$ |
| $\operatorname{tr}(A^*A) = \sum_n \sigma_n^2$ | $\operatorname{tr}(T^*T) = \sum_n \lvert\lambda_n\rvert^2$（自伴/正规时） |

（这里默认 $(X,\nu)$ 和 $(Y,\mu)$ 是 $\sigma$-有限测度空间。）

### 2.1 有界性定理（完整证明）

> **定理**：若积分核 $K \in L^2(X\times Y, \nu\times\mu)$，则对每个 $f \in L^2(Y,\mu)$，积分 $(Tf)(x) = \int_Y K(x,y)f(y)\,\mathrm{d}\mu(y)$ 对 $\nu$-几乎所有 $x\in X$ 绝对收敛，且 $T\colon L^2(Y,\mu)\to L^2(X,\nu)$ 是有界线性算子，满足

$$\lVert T\rVert_{\mathrm{op}} \le \lVert K\rVert_{L^2(X\times Y)}.$$

**证明**：设 $f \in L^2(Y,\mu)$。对每个 $x \in X$，在 $Y$ 上应用 **Cauchy–Schwarz 不等式**：

$$\left(\int_Y \lvert K(x,y)\rvert\,\lvert f(y)\rvert\,\mathrm{d}\mu(y)\right)^2 \le \left(\int_Y \lvert K(x,y)\rvert^2\,\mathrm{d}\mu(y)\right) \left(\int_Y \lvert f(y)\rvert^2\,\mathrm{d}\mu(y)\right).$$

对 $x \in X$ 积分，并对非负函数 $\lvert K(x,y)\rvert^2$ 应用 **Tonelli 定理**（[第 1 章](./01-measure-lebesgue-lp.md)）：

$$\int_X \left(\int_Y \lvert K(x,y) f(y)\rvert\,\mathrm{d}\mu(y)\right)^2 \mathrm{d}\nu(x) \le \left(\iint_{X\times Y} \lvert K(x,y)\rvert^2\,\mathrm{d}\nu(x)\mathrm{d}\mu(y)\right) \lVert f\rVert_{L^2(Y)}^2 = \lVert K\rVert_{L^2(X\times Y)}^2\,\lVert f\rVert_{L^2(Y)}^2 \lt \infty.$$

特别地，左端的内层积分对 $\nu$-几乎所有 $x$ 都是有限的，因此 $(Tf)(x)$ a.e. 绝对收敛且可测。再由 $\lvert (Tf)(x)\rvert \le \int_Y \lvert K(x,y)f(y)\rvert\,\mathrm{d}\mu(y)$ 得

$$\lVert Tf\rVert_{L^2(X)}^2 \le \lVert K\rVert_{L^2(X\times Y)}^2\,\lVert f\rVert_{L^2(Y)}^2.$$

开方即得 $\lVert T\rVert_{\mathrm{op}} \le \lVert K\rVert_{L^2(X\times Y)}$。证毕。

### 2.2 为什么平方可积核自动给出紧算子？

先看最简单的**可分离核**（有限和）：$K_N(x, y) = \sum_{j=1}^N u_j(x)\overline{v_j(y)}$，其中 $u_j \in L^2(X)$，$v_j \in L^2(Y)$。对应的算子

$$(T_N f)(x) = \sum_{j=1}^N \langle f, v_j\rangle_{L^2(Y)}\, u_j(x)$$

的像落在 $\operatorname{span}\{u_1,\dots,u_N\}$ 内，是一个**有限秩算子**（从而自动是紧算子）。

对于一般的 $K \in L^2(X\times Y)$（当 $L^2(X), L^2(Y)$ 可分时），取正交规范基 $\{f_m\}\subset L^2(X)$ 与 $\{e_n\}\subset L^2(Y)$，则乘积函数族 $\Phi_{mn}(x,y) = f_m(x)\overline{e_n(y)}$ 构成 $L^2(X\times Y)$ 的正交规范基。于是部分和

$$K_N(x,y) = \sum_{m,n=1}^N c_{mn} f_m(x)\overline{e_n(y)} \qquad \left(c_{mn} = \iint K(x,y)\overline{f_m(x)}e_n(y)\,\mathrm{d}\nu(x)\mathrm{d}\mu(y)\right)$$

满足 $\lVert K - K_N\rVert_{L^2(X\times Y)} \to 0$。由上一小节的有界性估计，

$$\lVert T - T_N\rVert_{\mathrm{op}} \le \lVert K - K_N\rVert_{L^2(X\times Y)} \xrightarrow{N\to\infty} 0.$$

由于有限秩算子在算子范数下的极限必是紧算子（经典对角线论证），因此 $T$ 是**紧算子**！（由此，当 $X=Y$ 且 $K$ 满足 Hermitian 对称性时，[第 2 章](./02-hilbert-spaces-spectral-theory.md)的**紧自伴算子谱定理**立刻适用！）

---

## 3. 伴随算子与伴随核

> **定理**：设 $K \in L^2(X\times Y, \nu\times\mu)$ 诱导 $T\colon L^2(Y,\mu)\to L^2(X,\nu)$。则其伴随算子 $T^*\colon L^2(X,\nu)\to L^2(Y,\mu)$ 也是积分核算子，其核为

$$\boxed{\;K^*(y, x) = \overline{K(x, y)}.\;}$$

（即 $(T^* g)(y) = \int_X \overline{K(x,y)}\,g(x)\,\mathrm{d}\nu(x)$；若 $X=Y$ 并统一自变量记号，也可写成 $K^*(x,y) = \overline{K(y,x)}$。）

**证明**：任取 $f \in L^2(Y,\mu)$ 与 $g \in L^2(X,\nu)$。为了合法交换积分次序，遵循"先 Tonelli，后 Fubini"的铁律，先检验绝对可积性：对 $X\times Y$ 上非负函数 $\lvert K(x,y)f(y)\overline{g(x)}\rvert$ 应用 **Cauchy–Schwarz 不等式**（把 $K$ 与 $f(y)\overline{g(x)}$ 配对）和 **Tonelli 定理**：

$$\iint_{X\times Y} \lvert K(x,y) f(y) \overline{g(x)}\rvert\,\mathrm{d}\nu(x)\mathrm{d}\mu(y) \le \left(\iint_{X\times Y}\lvert K(x,y)\rvert^2\,\mathrm{d}\nu\mathrm{d}\mu\right)^{1/2}\left(\iint_{X\times Y}\lvert f(y)\rvert^2\lvert g(x)\rvert^2\,\mathrm{d}\nu\mathrm{d}\mu\right)^{1/2} = \lVert K\rVert_2\,\lVert f\rVert_2\,\lVert g\rVert_2 \lt \infty.$$

因此 $K(x,y)f(y)\overline{g(x)} \in L^1(X\times Y)$！放心调用 **Fubini 定理**换序：

$$\langle Tf, g\rangle_{L^2(X)} = \int_X \left(\int_Y K(x,y)f(y)\,\mathrm{d}\mu(y)\right)\overline{g(x)}\,\mathrm{d}\nu(x) = \int_Y f(y)\,\overline{\left(\int_X \overline{K(x,y)}\,g(x)\,\mathrm{d}\nu(x)\right)}\,\mathrm{d}\mu(y) = \langle f, S g\rangle_{L^2(Y)},$$

其中 $(Sg)(y) = \int_X \overline{K(x,y)}\,g(x)\,\mathrm{d}\nu(x)$。因 $\lVert K^*\rVert_2 = \lVert K\rVert_2 \lt \infty$，$S$ 有界；由伴随算子的唯一性，必有 $T^* = S$。证毕。

**直接推论**：

- 当 $X=Y, \mu=\nu$ 时，$T$ 是**自伴算子** $\iff K(x,y) = \overline{K(y,x)}$ 在 $X\times X$ 上几乎处处成立（称为 **Hermitian 核**；实核情形就是对称核 $K(x,y) = K(y,x)$）。
- 若 $S, T$ 分别有平方可积核 $K_S, K_T$，则复合算子 $ST$ 的核为 $K_{ST}(x,z) = \int_Y K_S(x,y)K_T(y,z)\,\mathrm{d}\mu(y)$（同样由 Cauchy–Schwarz + Fubini 验证）。特别地，$T^*T$ 的核是

$$K_{T^*T}(y, y') = \int_X \overline{K(x,y)}\,K(x,y')\,\mathrm{d}\nu(x),$$

它在对角线 $y' = y$ 上取值为 $\int_X \lvert K(x,y)\rvert^2\,\mathrm{d}\nu(x)$——再对 $y$ 积分，形式上正好给出 $\operatorname{tr}(T^*T) = \iint \lvert K(x,y)\rvert^2\,\mathrm{d}\nu(x)\mathrm{d}\mu(y)$！下一节把它彻底严格化。

---

## 4. Hilbert–Schmidt 范数与核心恒等式

### 4.1 抽象定义与基无关性（完整证明）

设 $\mathcal{H}_1, \mathcal{H}_2$ 是可分 Hilbert 空间，$T \in \mathcal{B}(\mathcal{H}_1, \mathcal{H}_2)$。任选 $\mathcal{H}_1$ 的一组正交规范基 $\{e_n\}$，定义 $T$ 的 **Hilbert–Schmidt 范数**为

$$\lVert T\rVert_{\mathrm{HS}} = \left(\sum_n \lVert Te_n\rVert_{\mathcal{H}_2}^2\right)^{1/2} \in [0, \infty].$$

若 $\lVert T\rVert_{\mathrm{HS}} \lt \infty$，称 $T$ 为 **Hilbert–Schmidt 算子**（简称 HS 算子）。

**核心疑虑**：这个定义依赖于正交规范基 $\{e_n\}$ 的选取吗？下面一行计算彻底打消疑虑：

> **引理（基无关性与伴随对称性）**：$\lVert T\rVert_{\mathrm{HS}}$ 不依赖正交规范基的选取，且 $\lVert T\rVert_{\mathrm{HS}} = \lVert T^*\rVert_{\mathrm{HS}}$。

**证明**：再任选 $\mathcal{H}_2$ 的一组正交规范基 $\{f_m\}$。先对每个 $Te_n$ 应用 **Parseval 等式**（[第 2 章](./02-hilbert-spaces-spectral-theory.md)），再用非负二重级数换序（**Tonelli 定理**），再由伴随定义 $\langle Te_n, f_m\rangle = \langle e_n, T^*f_m\rangle$，最后对每个 $T^*f_m$ 再用一次 **Parseval 等式**：

$$\sum_n \lVert Te_n\rVert^2 = \sum_n \sum_m \lvert\langle Te_n, f_m\rangle\rvert^2 = \sum_m \sum_n \lvert\langle e_n, T^*f_m\rangle\rvert^2 = \sum_m \lVert T^*f_m\rVert^2.$$

注意最左端不依赖 $\{f_m\}$，最右端不依赖 $\{e_n\}$！先固定 $\{f_m\}$ 让 $\{e_n\}$ 任意变动，得知 $\sum_n \lVert Te_n\rVert^2$ 与 $\{e_n\}$ 无关；同理与 $\{f_m\}$ 无关；而且同时证得 $\lVert T\rVert_{\mathrm{HS}}^2 = \lVert T^*\rVert_{\mathrm{HS}}^2$！证毕。

同时，对于任何正半定算子 $P$，定义其**迹**为 $\operatorname{tr}(P) = \sum_n \langle Pe_n, e_n\rangle \in [0,\infty]$。取 $P = T^*T$，立即得到

$$\operatorname{tr}(T^*T) = \sum_n \langle T^*Te_n, e_n\rangle = \sum_n \langle Te_n, Te_n\rangle = \sum_n \lVert Te_n\rVert^2 = \lVert T\rVert_{\mathrm{HS}}^2.$$

### 4.2 核心四重恒等式（完整证明）

> **定理（Hilbert–Schmidt 恒等式）**：设 $(X,\nu)$ 与 $(Y,\mu)$ 为 $\sigma$-有限测度空间（使得 $L^2(X), L^2(Y)$ 可分），$T\colon L^2(Y,\mu)\to L^2(X,\nu)$ 是核为 $K\in L^2(X\times Y)$ 的积分算子。则 $T$ 是 Hilbert–Schmidt 算子，且

$$\boxed{\;\lVert T\rVert_{\mathrm{HS}}^2 = \operatorname{tr}(T^*T) = \iint_{X\times Y} \lvert K(x,y)\rvert^2\,\mathrm{d}\nu(x)\mathrm{d}\mu(y).\;}$$

进一步，若 $X=Y$、$\mu=\nu$ 且 $T$ 为**自伴**（或更一般地，**正规** $T^*T = TT^*$）算子，设 $\{\lambda_n\}$ 为其全部特征值（按重数计），则

$$\boxed{\;\lVert T\rVert_{\mathrm{HS}}^2 = \operatorname{tr}(T^*T) = \iint_{X\times X} \lvert K(x,y)\rvert^2\,\mathrm{d}\mu(x)\mathrm{d}\mu(y) = \sum_n \lvert\lambda_n\rvert^2.\;}$$

**证明**（给出极清爽的直接证法，再用二重基给出互印证）：

**第 1 步（迹等于 HS 范数平方）**：上一小节已证 $\lVert T\rVert_{\mathrm{HS}}^2 = \operatorname{tr}(T^*T)$。

**第 2 步（HS 范数平方等于核的 $L^2$ 范数平方）**：取 $L^2(Y,\mu)$ 的任意正交规范基 $\{e_n\}$。因为 $\iint \lvert K(x,y)\rvert^2\,\mathrm{d}\nu\mathrm{d}\mu \lt \infty$，由 Tonelli 定理，对 $\nu$-几乎所有 $x\in X$，切片函数 $y \mapsto \overline{K(x,y)}$ 都属于 $L^2(Y,\mu)$！注意

$$(Te_n)(x) = \int_Y K(x,y)e_n(y)\,\mathrm{d}\mu(y) = \langle e_n,\, \overline{K(x,\cdot)}\rangle_{L^2(Y)}.$$

对这个切片函数应用 **Parseval 等式**，得到对 $\nu$-a.e. $x \in X$ 成立的逐点恒等式：

$$\sum_n \lvert (Te_n)(x)\rvert^2 = \lVert \overline{K(x,\cdot)}\rVert_{L^2(Y)}^2 = \int_Y \lvert K(x,y)\rvert^2\,\mathrm{d}\mu(y).$$

两边对 $x\in X$ 积分，并对非负级数应用 **Tonelli / 单调收敛定理**：

$$\lVert T\rVert_{\mathrm{HS}}^2 = \sum_n \int_X \lvert (Te_n)(x)\rvert^2\,\mathrm{d}\nu(x) = \int_X \left(\sum_n \lvert (Te_n)(x)\rvert^2\right)\mathrm{d}\nu(x) = \iint_{X\times Y} \lvert K(x,y)\rvert^2\,\mathrm{d}\nu(x)\mathrm{d}\mu(y).$$

（**另一视角**：在 $L^2(X\times Y)$ 的乘积正交规范基 $\Phi_{mn}(x,y) = f_m(x)\overline{e_n(y)}$ 下，核 $K$ 的 Fourier 系数恰好就是矩阵元 $\langle K, \Phi_{mn}\rangle_{L^2(X\times Y)} = \langle Te_n, f_m\rangle_{L^2(X)}$，所以 $\sum_{m,n}\lvert\langle Te_n, f_m\rangle\rvert^2 = \lVert K\rVert_{L^2(X\times Y)}^2$ 就是一次 Parseval 等式！）

**第 3 步（特征值平方和）**：若 $T$ 是自伴（且自动紧！）算子，由[第 2 章](./02-hilbert-spaces-spectral-theory.md)的**紧自伴算子谱定理**，存在由特征向量组成的正交规范基 $\{u_n\}$，满足 $Tu_n = \lambda_n u_n$（$\lambda_n \in \mathbb{R}$）。由于 $\lVert T\rVert_{\mathrm{HS}}$ 与基无关，直接在这组特征基下计算：

$$\lVert T\rVert_{\mathrm{HS}}^2 = \sum_n \lVert Tu_n\rVert^2 = \sum_n \lVert \lambda_n u_n\rVert^2 = \sum_n \lvert\lambda_n\rvert^2.$$

证毕！（对于**非自伴**的一般 HS 算子，只需对紧自伴正半定算子 $T^*T$ 应用谱定理，其非零特征值记为 $s_n^2$（$s_n \gt 0$ 称为 $T$ 的**奇异值**），同样有 $\lVert T\rVert_{\mathrm{HS}}^2 = \operatorname{tr}(T^*T) = \sum_n s_n^2$！）

### 4.3 经典算例：Volterra 积分算子

考虑 $L^2([0,1])$ 上的 **Volterra 积分算子** $(Vf)(x) = \int_0^x f(y)\,\mathrm{d}y$，其核为 $K(x,y) = \mathbf{1}_{0\le y \le x \le 1}$。

1. **直接算核能量**：

$$\lVert V\rVert_{\mathrm{HS}}^2 = \int_0^1 \int_0^1 \mathbf{1}_{y\le x}\,\mathrm{d}y\,\mathrm{d}x = \int_0^1 x\,\mathrm{d}x = \frac{1}{2}.$$

2. **独立求 $V^*V$ 的特征值验证**：伴随算子为 $(V^*g)(y) = \int_y^1 g(x)\,\mathrm{d}x$。解特征方程 $(V^*Vf)(y) = \lambda f(y)$（显然 $\lambda \gt 0$），即

$$\int_y^1 \left(\int_0^x f(t)\,\mathrm{d}t\right)\mathrm{d}x = \lambda f(y).$$

对 $y$ 求两次导得 $-f(y) = \lambda f''(y)$，即 $f'' + \omega^2 f = 0$（$\omega = \lambda^{-1/2}$），同时读出两个边界条件：由原式在 $y=1$ 得 $f(1) = 0$；由一阶导式 $-\int_0^y f(t)\,\mathrm{d}t = \lambda f'(y)$ 在 $y=0$ 得 $f'(0) = 0$。于是特征函数为 $f_n(y) = \cos(\omega_n y)$，由 $\cos\omega_n = 0$ 得 $\omega_n = \left(n - \frac{1}{2}\right)\pi$（$n = 1, 2, \dots$），特征值为

$$\lambda_n = \frac{1}{\left(n - \frac{1}{2}\right)^2 \pi^2} = \frac{4}{(2n-1)^2 \pi^2}.$$

3. **求和核验**（利用[第 2 章](./02-hilbert-spaces-spectral-theory.md)算出的 $\sum_{k=1}^\infty \frac{1}{k^2} = \frac{\pi^2}{6}$ 减去偶数项 $\frac{1}{4}\cdot\frac{\pi^2}{6}$ 得奇数平方倒数和 $\frac{\pi^2}{8}$）：

$$\operatorname{tr}(V^*V) = \sum_{n=1}^\infty \lambda_n = \frac{4}{\pi^2}\sum_{n=1}^\infty \frac{1}{(2n-1)^2} = \frac{4}{\pi^2} \cdot \frac{\pi^2}{8} = \frac{1}{2} = \iint_{[0,1]^2} \lvert K(x,y)\rvert^2\,\mathrm{d}x\,\mathrm{d}y!$$

注意 $V$ 本身**没有一个特征值**（且非自伴），但 $V^*V$ 的特征值（即 $V$ 的奇异值平方）平方和精确命中了核能量 $\frac{1}{2}$！

---

## 5. 有限矩阵核配对恒等式：Kudla 跷跷板的有限维原型

在[数论 07s 酉群对偶对与 Theta 提升跷跷板](../../number-theory/docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)里，会反复看到一个既优雅又看似神秘的等式：两个不同群上的内积居然可以"跷跷板"般翻转到对方身上。把所有群、自守形式和 theta 函数都剥掉，它的骨架其实就是下面这条**只靠二重求和换序**的恒等式！

### 5.1 有限维配对恒等式

设 $X = \{1,\dots,m\}$，$Y = \{1,\dots,n\}$ 配备计数测度（若有正权重 $w_x, v_y \gt 0$，只需在内积里带上权重）。给定任意 $m\times n$ 复矩阵（离散核）$K = (K_{xy})$，以及任意向量 $f \in \mathbb{C}^n$、$g \in \mathbb{C}^m$，定义

$$(Kf)_x = \sum_{y=1}^n K_{xy} f_y, \qquad (K^* g)_y = \sum_{x=1}^m \overline{K_{xy}}\, g_x.$$

则只需**交换一次二重有限求和的顺序**，立即得到配对恒等式：

$$\boxed{\;\langle Kf, g\rangle_{\mathbb{C}^m} = \sum_{x=1}^m \left(\sum_{y=1}^n K_{xy} f_y\right)\overline{g_x} = \sum_{y=1}^n f_y\,\overline{\sum_{x=1}^m \overline{K_{xy}}\,g_x} = \langle f, K^* g\rangle_{\mathbb{C}^n}.\;}$$

### 5.2 具体 $2\times 3$ 数值核验算例

取复矩阵与测试向量

$$K = \begin{pmatrix} 1 & i & 2 \\ 0 & 3 & -i \end{pmatrix}, \qquad f = \begin{pmatrix} 2 \\ 1 \\ i \end{pmatrix} \in \mathbb{C}^3, \qquad g = \begin{pmatrix} 1 \\ -1 \end{pmatrix} \in \mathbb{C}^2.$$

**左手边 $\langle Kf, g\rangle_{\mathbb{C}^2}$**：

$$Kf = \begin{pmatrix} 1\cdot 2 + i\cdot 1 + 2\cdot i \\ 0\cdot 2 + 3\cdot 1 + (-i)\cdot i \end{pmatrix} = \begin{pmatrix} 2 + 3i \\ 4 \end{pmatrix},$$

$$\langle Kf, g\rangle_{\mathbb{C}^2} = (2 + 3i)\cdot\overline{1} + 4\cdot\overline{(-1)} = -2 + 3i.$$

**右手边 $\langle f, K^* g\rangle_{\mathbb{C}^3}$**：先写伴随核 $K^* = \overline{K}^T = \begin{pmatrix} 1 & 0 \\ -i & 3 \\ 2 & i \end{pmatrix}$，计算

$$K^* g = \begin{pmatrix} 1\cdot 1 + 0\cdot(-1) \\ (-i)\cdot 1 + 3\cdot(-1) \\ 2\cdot 1 + i\cdot(-1) \end{pmatrix} = \begin{pmatrix} 1 \\ -3 - i \\ 2 - i \end{pmatrix},$$

$$\langle f, K^* g\rangle_{\mathbb{C}^3} = 2\cdot\overline{1} + 1\cdot\overline{(-3 - i)} + i\cdot\overline{(2 - i)} = 2 + (-3 + i) + i(2 + i) = 2 - 3 + i + 2i - 1 = -2 + 3i.$$

两边精确相等！顺便核验这个矩阵的 **Hilbert–Schmidt 四重恒等式**：

- 核元素模方和：$\sum_{x,y}\lvert K_{xy}\rvert^2 = (1 + 1 + 4) + (0 + 9 + 1) = 16$；
- $\operatorname{tr}(K^*K)$：对角元依次为 $1^2 = 1$、$\lvert i\rvert^2 + 3^2 = 10$、$2^2 + \lvert -i\rvert^2 = 5$，总和 $1 + 10 + 5 = 16$；
- $\operatorname{tr}(KK^*)$：对角元依次为 $1+1+4 = 6$、$0+9+1 = 10$，总和 $6 + 10 = 16$。

三处完全吻合！（注意 $K^*K$ 是 $3\times 3$、$KK^*$ 是 $2\times 2$，矩阵大小都不同，但它们的非零特征值与迹完全相同！）

### 5.3 从有限矩阵到 Kudla 跷跷板

把有限集合 $X, Y$ 换成两个自守商空间 $[G] = G(F)\backslash G(\mathbb{A})$ 与 $[H] = H(F)\backslash H(\mathbb{A})$，把矩阵 $K_{xy}$ 换成 **theta 核** $\theta_\phi(g, h)$，就得到 theta 提升算子

$$(\Theta_\phi f)(g) = \int_{[H]} \theta_\phi(g, h)\,f(h)\,\mathrm{d}h, \qquad (\Theta_\phi^* \psi)(h) = \int_{[G]} \overline{\theta_\phi(g, h)}\,\psi(g)\,\mathrm{d}g.$$

**Kudla 跷跷板恒等式** $\langle \Theta_\phi f, \psi\rangle_{[G]} = \langle f, \Theta_\phi^* \psi\rangle_{[H]}$ 在代数结构上就是上面那条二重求和换序——而在分析上，真正需要发力的地方，正是验证 theta 核乘以尖点形式满足绝对可积性，从而让 **Fubini 换序**合法！更进一步，当我们在 theta 提升上算 Hilbert–Schmidt 范数 $\iint \lvert\theta_\phi\rvert^2$ 时，就与[第 2 章](./02-hilbert-spaces-spectral-theory.md)的二阶矩有效秩不等式 $\operatorname{rank} T \ge (\operatorname{tr} T)^2 / \operatorname{tr}(T^2)$ 完美对接。

---

## 6. 小结

- 平方可积核 $K \in L^2(X\times Y)$ 诱导有界积分算子 $T\colon L^2(Y)\to L^2(X)$（$\lVert T\rVert_{\mathrm{op}} \le \lVert K\rVert_2$），且因可被有限秩可分离核在 $L^2$ 中逼近，自动是**紧算子**。
- 伴随算子 $T^*$ 的核是 $K^*(y,x) = \overline{K(x,y)}$，证明核心是 Cauchy–Schwarz + Tonelli 验证绝对可积后调用 Fubini 换序。
- **Hilbert–Schmidt 核心恒等式**：$\lVert T\rVert_{\mathrm{HS}}^2 = \operatorname{tr}(T^*T) = \iint \lvert K(x,y)\rvert^2 = \sum \lvert\lambda_n\rvert^2$（自伴/正规时），它把抽象的算子范数、特征值平方和与可计算的核能量统一成同一个数。
- 有限矩阵核配对 $\langle Kf, g\rangle = \langle f, K^*g\rangle$ 仅需二重求和换序，是无穷维伴随配对与 Kudla 跷跷板的清晰原型。

---

## 自检问题

**1.** 证明：对任何 Hilbert–Schmidt 算子 $T\colon \mathcal{H}_1\to\mathcal{H}_2$，都有 $\lVert T\rVert_{\mathrm{op}} \le \lVert T\rVert_{\mathrm{HS}}$，且等号成立当且仅当 $\operatorname{rank} T \le 1$。

<details markdown="1"><summary>点击显示答案</summary>

若 $T = 0$ 显然。现设 $T \ne 0$。任取单位向量 $x \in \mathcal{H}_1$（$\lVert x\rVert = 1$）。把 $e_1 = x$ 扩充成 $\mathcal{H}_1$ 的一组正交规范基 $\{e_1, e_2, \dots\}$。由于 $\lVert T\rVert_{\mathrm{HS}}$ 与基的选取无关：

$$\lVert Tx\rVert^2 = \lVert Te_1\rVert^2 \le \sum_n \lVert Te_n\rVert^2 = \lVert T\rVert_{\mathrm{HS}}^2.$$

对所有单位向量 $x$ 取上确界，即得 $\lVert T\rVert_{\mathrm{op}} \le \lVert T\rVert_{\mathrm{HS}}$。

**取等条件**：若 $\operatorname{rank} T = 1$，取 $e_1 \perp \ker T$（单位向量），则对所有 $n \ge 2$ 有 $e_n \in \ker T$ 即 $Te_n = 0$，从而 $\lVert T\rVert_{\mathrm{HS}} = \lVert Te_1\rVert = \lVert T\rVert_{\mathrm{op}}$。反之，若 $\lVert T\rVert_{\mathrm{op}} = \lVert T\rVert_{\mathrm{HS}}$，因为 $T$ 紧（HS 算子都是紧的），$T^*T$ 紧自伴，其最大特征值 $\lambda_1 = \lVert T^*T\rVert = \lVert T\rVert_{\mathrm{op}}^2$ 满足 $\lambda_1 = \sum_n \lambda_n$。所有 $\lambda_n \ge 0$，故对其余所有 $n \ge 2$ 必有 $\lambda_n = 0$，即 $\operatorname{rank} T = \operatorname{rank}(T^*T) = 1$！

</details>

**2.** 在 $L^2([0, 2\pi])$ 上考虑周期卷积算子 $(Tf)(x) = \frac{1}{2\pi}\int_0^{2\pi} h(x - y)f(y)\,\mathrm{d}y$，其中 $h \in L^2([0, 2\pi])$ 为 $2\pi$-周期函数。证明 $T$ 是 Hilbert–Schmidt 算子，求其特征值与特征向量，并用 $\lVert T\rVert_{\mathrm{HS}}^2 = \sum \lvert\lambda_n\rvert^2$ 验证 Parseval 等式！

<details markdown="1"><summary>点击显示答案</summary>

算子的核是 $K(x,y) = \frac{1}{2\pi} h(x - y)$。由平移不变性与 Tonelli 定理：

$$\lVert T\rVert_{\mathrm{HS}}^2 = \int_0^{2\pi}\int_0^{2\pi} \frac{1}{(2\pi)^2}\lvert h(x-y)\rvert^2\,\mathrm{d}y\,\mathrm{d}x = \frac{1}{2\pi}\int_0^{2\pi}\lvert h(u)\rvert^2\,\mathrm{d}u \lt \infty.$$

因此 $T$ 是 Hilbert–Schmidt 算子。

再看正交规范基 $e_n(x) = \frac{1}{\sqrt{2\pi}} e^{inx}$（$n\in\mathbb{Z}$）在 $T$ 下的作用：作代换 $u = x - y$，

$$(Te_n)(x) = \frac{1}{2\pi}\int_0^{2\pi} h(u)\,e^{in(x-u)}\,\frac{\mathrm{d}u}{\sqrt{2\pi}} = \left(\frac{1}{2\pi}\int_0^{2\pi} h(u)e^{-inu}\,\mathrm{d}u\right) e_n(x) = \widehat{h}(n)\,e_n(x)!$$

因此 $e_n$ 全是特征向量，特征值就是 Fourier 系数 $\lambda_n = \widehat{h}(n)$（由此 $T$ 也是正规算子！）。代入 Hilbert–Schmidt 恒等式 $\lVert T\rVert_{\mathrm{HS}}^2 = \sum_{n\in\mathbb{Z}}\lvert\lambda_n\rvert^2$，立即得

$$\frac{1}{2\pi}\int_0^{2\pi} \lvert h(u)\rvert^2\,\mathrm{d}u = \sum_{n\in\mathbb{Z}} \lvert\widehat{h}(n)\rvert^2,$$

正好就是 Fourier 级数的 Parseval 等式！

</details>

**3.** 验证：对任意 Hilbert–Schmidt 算子 $T\colon \mathcal{H}_1\to\mathcal{H}_2$ 和任意有界算子 $A\in\mathcal{B}(\mathcal{H}_2,\mathcal{H}_3)$、$B\in\mathcal{B}(\mathcal{H}_0,\mathcal{H}_1)$，$AT$ 和 $TB$ 都是 Hilbert–Schmidt 算子，且满足双边理想不等式

$$\lVert AT\rVert_{\mathrm{HS}} \le \lVert A\rVert_{\mathrm{op}}\,\lVert T\rVert_{\mathrm{HS}}, \qquad \lVert TB\rVert_{\mathrm{HS}} \le \lVert T\rVert_{\mathrm{HS}}\,\lVert B\rVert_{\mathrm{op}}.$$

<details markdown="1"><summary>点击显示答案</summary>

取 $\mathcal{H}_1$ 的正交规范基 $\{e_n\}$。由算子范数的定义，对每个 $n$ 有 $\lVert ATe_n\rVert \le \lVert A\rVert_{\mathrm{op}}\lVert Te_n\rVert$。平方求和即得

$$\lVert AT\rVert_{\mathrm{HS}}^2 = \sum_n \lVert ATe_n\rVert^2 \le \lVert A\rVert_{\mathrm{op}}^2 \sum_n \lVert Te_n\rVert^2 = \lVert A\rVert_{\mathrm{op}}^2\,\lVert T\rVert_{\mathrm{HS}}^2.$$

对于右侧复合 $TB$，利用第 4.1 节证明的伴随对称性 $\lVert S\rVert_{\mathrm{HS}} = \lVert S^*\rVert_{\mathrm{HS}}$ 以及 $\lVert B^*\rVert_{\mathrm{op}} = \lVert B\rVert_{\mathrm{op}}$，直接套用第一条：

$$\lVert TB\rVert_{\mathrm{HS}} = \lVert (TB)^*\rVert_{\mathrm{HS}} = \lVert B^* T^*\rVert_{\mathrm{HS}} \le \lVert B^*\rVert_{\mathrm{op}}\,\lVert T^*\rVert_{\mathrm{HS}} = \lVert B\rVert_{\mathrm{op}}\,\lVert T\rVert_{\mathrm{HS}}.$$

（这意味着全体 HS 算子构成有界算子代数 $\mathcal{B}(\mathcal{H})$ 的一个**双边理想**。）

</details>

**4.** 给出一个非自伴 $2\times 2$ 复矩阵 $A$ 的具体例子，说明一般情形下 $\lVert A\rVert_{\mathrm{HS}}^2 \neq \sum_n \lvert\lambda_n(A)\rvert^2$，并计算它的奇异值验证 $\lVert A\rVert_{\mathrm{HS}}^2 = \sum_n s_n^2$ 依然成立。

<details markdown="1"><summary>点击显示答案</summary>

最简单的反例是严格上三角幂零矩阵 $A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$。

- 特征值：特征多项式为 $\lambda^2 = 0$，两个特征值都是 $\lambda_1 = \lambda_2 = 0$，故 $\sum \lvert\lambda_n(A)\rvert^2 = 0$。
- Hilbert–Schmidt 范数平方：$\lVert A\rVert_{\mathrm{HS}}^2 = 0^2 + 1^2 + 0^2 + 0^2 = 1 \neq 0$。
- 计算 $A^*A = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}$，其特征值为 $1$ 和 $0$（故奇异值为 $s_1 = 1, s_2 = 0$）。于是

$$\sum s_n^2 = 1^2 + 0^2 = 1 = \operatorname{tr}(A^*A) = \lVert A\rVert_{\mathrm{HS}}^2.$$

（这一例子鲜明地提醒我们：只有正规算子 $T^*T = TT^*$ 才能直接用自身特征值算 HS 范数；一般算子必须换成 $T^*T$ 的特征值即奇异值平方。）

</details>

**5.** 已知 $L^2([0,1])$ 上的核 $K(x,y) = \min(x, y)$（布朗运动协方差核！）。计算该自伴积分算子 $T$ 的 $\operatorname{tr}(T)$ 与 $\lVert T\rVert_{\mathrm{HS}}^2 = \operatorname{tr}(T^2)$，并用[第 2 章](./02-hilbert-spaces-spectral-theory.md)的二阶矩有效秩不等式估算它的有效秩 $\frac{(\operatorname{tr} T)^2}{\operatorname{tr}(T^2)}$。

<details markdown="1"><summary>点击显示答案</summary>

注意 $K(x,y) = \min(x,y) = \int_0^1 \mathbf{1}_{t\le x}\,\mathbf{1}_{t\le y}\,\mathrm{d}t = K_{VV^*}(x,y)$！它恰好就是前面 Volterra 算子（或其伴随 $V^*$）的复合 $T = V^*V$（精确验证：$K_{VV^*}(x,y) = \int_0^1 \mathbf{1}_{t\le x}\mathbf{1}_{t\le y}\,\mathrm{d}t = \min(x,y)$，注意 $V^*V$ 的核是 $1-\max(x,y)$，与 $\min(x,y)$ 在变量 $x\mapsto 1-x$ 下酉等价，特征值完全相同！）。因此 $T$ 正半定自伴！

1. **计算 $\operatorname{tr}(T)$**：对对角线积分（也可由 $\operatorname{tr}(VV^*) = \lVert V\rVert_{\mathrm{HS}}^2$ 直接读出！）：

$$\operatorname{tr}(T) = \int_0^1 K(x,x)\,\mathrm{d}x = \int_0^1 x\,\mathrm{d}x = \frac{1}{2}.$$

2. **计算 $\lVert T\rVert_{\mathrm{HS}}^2 = \operatorname{tr}(T^2)$**：利用对称性把积分域 $[0,1]^2$ 切成 $y \le x$ 与 $y \gt x$ 两块相等的三角形：

$$\operatorname{tr}(T^2) = \int_0^1 \int_0^1 \min(x,y)^2\,\mathrm{d}y\,\mathrm{d}x = 2\int_0^1 \left(\int_0^x y^2\,\mathrm{d}y\right)\mathrm{d}x = 2\int_0^1 \frac{x^3}{3}\,\mathrm{d}x = \frac{1}{6}.$$

3. **计算有效秩**：

$$r_{\mathrm{eff}}(T) = \frac{(\operatorname{tr} T)^2}{\operatorname{tr}(T^2)} = \frac{(1/2)^2}{1/6} = \frac{3}{2} = 1.5.$$

（顺便校验：由特征值 $\lambda_n = \frac{4}{(2n-1)^2\pi^2}$，最大特征值是 $\lambda_1 = \frac{4}{\pi^2} \approx 0.405$，已经占了总迹 $0.5$ 的 $81\%$！所以有效秩只有 $1.5$，谱高度集中在主模态上。同时我们也白捡了一个恒等式 $\sum_{n=1}^\infty \frac{1}{(2n-1)^4} = \frac{\pi^4}{16}\cdot\frac{1}{6} = \frac{\pi^4}{96}$！）

</details>

---

## 参考

- E. M. Stein & R. Shakarchi, *Real Analysis*（Princeton Lectures in Analysis III）, Ch. 4（§4–§6 Hilbert–Schmidt 算子与紧算子谱理论）
- M. Reed & B. Simon, *Methods of Modern Mathematical Physics, Vol. I: Functional Analysis*, Ch. VI.6（Hilbert–Schmidt Operators）
- P. D. Lax, *Functional Analysis*, Ch. 30（Trace Class and Hilbert–Schmidt Operators）
