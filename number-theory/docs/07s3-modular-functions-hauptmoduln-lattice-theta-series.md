# 模函数、Hauptmodul 与格的 Theta 级数：魔群月光的模形式一侧

> **路线图位置**：数论与自守形式 · 第五篇 · 第 7s3 章（第 7 章的第三篇补充）
> **前置知识**：[第 7 章 模形式与模性](./07-modular-forms-and-modularity.md)（$E_4,E_6,\Delta$、价公式、$\Gamma_0(N)$ 与 $X_0(N)$、Hecke 算子、Fricke 对合）、[第 19 章 二次型与局部-全局原理](./19-quadratic-forms-hasse-minkowski.md)（整二次型、属与 Siegel–Weil）、[第 2 章 解析延拓与函数方程](./02-analytic-continuation-functional-equation.md)（Poisson 求和）、[代数几何第 2s 章](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md) §5（$j$ 的 $q$ 展开与 CM 值，本章不重复）、[弦论第 1 章](../../string-twistor/docs/01-two-dimensional-cft.md) §6（$\eta$ 函数的 $S$、$T$ 变换律）
> **学习目标**：证明 $j\colon X(1)\to\mathbb{P}^1$ 是同构并理解 Hauptmodul 的规范化；用亏格公式与 $\eta$ 商写出 $\Gamma_0(p)$ 与 $\Gamma_0(p)^+$ 的 Hauptmodul；用 Riemann–Hurwitz 与类数亲手重算 Ogg 的"十五个素数"；理解 Hecke 算子作用于 $J$ 给出 Faber 多项式与复制公式；用鞍点法推出 $j$ 系数的 $e^{4\pi\sqrt n}$ 增长；用 Poisson 求和证明偶幺模格的 Theta 级数是模形式，并由 $\dim M_{12}=2$ 推出 Leech 格的 Theta 级数与 $\Theta_\Lambda/\Delta=j-720$。

---

## 1. 一句话总结

**魔群月光在模形式一侧的全部内容可以压缩成一句话：$j$ 函数是亏格零曲线 $X(1)$ 的"坐标函数"（Hauptmodul），而魔群每个元素 $g$ 都对应一个亏格零群的 Hauptmodul $T_g$；Leech 格的 Theta 级数除以 $\Delta$ 恰好是 $j-720$，把格、模函数与魔群连成一条链。**

1978 年 McKay 注意到 $j$ 函数第一个非平凡系数

$$196884=1+196883,$$

右边的 $196883$ 是魔群 $\mathbb{M}$ 的最小非平凡不可约表示维数。Thompson 随后检查了更高的系数，发现它们同样是魔群小表示维数的简单非负整数组合：

$$21493760=1+196883+21296876,\qquad 864299970=2\cdot 1+2\cdot 196883+21296876+842609326.$$

这暗示存在一个无限维分次表示 $V^\natural=\bigoplus_{n\ge 0}V_n$，使 $\sum_n\dim V_n\,q^{n-1}=j-744$。群论一侧（魔群、Griess 代数、特征标）见[抽象代数第 8 章](../../abstract-algebra/docs/08-finite-simple-groups-sporadic-monster.md)，$V^\natural$ 的顶点算子代数构造与 Borcherds 的证明见[弦论第 1s 章](../../string-twistor/docs/01s-vertex-operator-algebras-monstrous-moonshine.md)。本章只回答一个问题：**等式左边的那些 $q$ 级数为什么是"特别的"模函数？**

---

## 2. 权 0 模函数与 $j$ 作为 Hauptmodul

### 2.1 模函数与 $j$ 的 $q$ 展开

设 $\Gamma\subseteq\mathrm{SL}_2(\mathbb{Z})$ 是有限指数子群。$\mathbb{H}$ 上的亚纯函数 $f$ 若满足 $f(\gamma\tau)=f(\tau)$（$\gamma\in\Gamma$）且在每个尖点处的 $q$ 展开只有有限个负幂项，就称为 $\Gamma$ 的**模函数**（权 $0$ 的亚纯模形式）。等价地说，模函数就是紧 Riemann 面 $X_\Gamma=\Gamma\backslash\mathbb{H}^*$ 上的亚纯函数，全体构成函数域 $\mathbb{C}(X_\Gamma)$。

最基本的例子是两个权 $12$ 模形式之比

$$j(\tau)=\frac{E_4(\tau)^3}{\Delta(\tau)}=\frac{1728\,E_4^3}{E_4^3-E_6^2}.$$

用 $E_4=1+240q+2160q^2+\cdots$ 与 $\Delta=q-24q^2+252q^3-\cdots$ 逐项相除（笔者用 Python 有理数运算核对到 $q^{38}$）：

$$j(\tau)=q^{-1}+744+196884\,q+21493760\,q^2+864299970\,q^3+20245856256\,q^4+333202640600\,q^5+\cdots$$

前三项可以手算：$E_4^3=1+720q+179280q^2+\cdots$，$\Delta^{-1}=q^{-1}(1-24q+252q^2)^{-1}=q^{-1}(1+24q+324q^2+\cdots)$，于是 $q^0$ 系数是 $720+24=744$，$q^1$ 系数是 $179280+720\cdot 24+324=196884$。

### 2.2 $j\colon X(1)\to\mathbb{P}^1$ 是同构

**命题 2.1**：$j$ 诱导紧 Riemann 面的同构 $X(1)=\mathrm{SL}_2(\mathbb{Z})\backslash\mathbb{H}^*\xrightarrow{\ \sim\ }\mathbb{P}^1(\mathbb{C})$，从而 $X(1)$ 亏格为 $0$，且 $\mathrm{SL}_2(\mathbb{Z})$ 的模函数域 $=\mathbb{C}(j)$。

*证明*：$\Delta=q\prod(1-q^n)^{24}$ 在 $\mathbb{H}$ 上无零点、在 $\infty$ 处有单零点，故 $j$ 在 $\mathbb{H}$ 上全纯、在 $X(1)$ 上只有 $\infty$ 处一个单极点。对任意 $c\in\mathbb{C}$，$j-c=(E_4^3-c\Delta)/\Delta$，分子 $f_c=E_4^3-c\Delta\in M_{12}$ 常数项为 $1$，$v_\infty(f_c)=0$。第 7 章的价公式

$$v_\infty(f)+\frac12 v_i(f)+\frac13 v_\rho(f)+\sum_{p\in\mathrm{SL}_2(\mathbb{Z})\backslash\mathbb{H},\ p\ne i,\rho}v_p(f)=\frac{k}{12}$$

在 $k=12$ 时右边为 $1$，非负整数解只有三种：某个一般点处单零点；或 $v_i=2$；或 $v_\rho=3$。在 $X(1)$ 上，$i$ 与 $\rho=e^{2\pi i/3}$ 处的局部坐标分别是 $(\tau-i)^2$ 与 $(\tau-\rho)^3$，所以三种情形都意味着 $j-c$ 在 $X(1)$ 上**恰有一个单零点**。于是 $j\colon X(1)\to\mathbb{P}^1$ 是次数为 $1$ 的全纯映射，即同构。

若 $f$ 是任意模函数，则 $f\circ j^{-1}$ 是 $\mathbb{P}^1$ 上的亚纯函数，必为有理函数，故 $f\in\mathbb{C}(j)$。若 $f$ 还在 $\mathbb{H}$ 上全纯（极点只在 $\infty$），则 $f$ 是 $j$ 的多项式。$\square$

作为对照，第 3 节的亏格公式对 $\mathrm{SL}_2(\mathbb{Z})$ 给出 $g=1+\frac1{12}-\frac14-\frac13-\frac12=0$，与命题一致。

### 2.3 Hauptmodul 与常数项 744

**定义**：若 $\Gamma$ 的商曲线 $X_\Gamma$ 亏格为 $0$，则其函数域是单变量有理函数域 $\mathbb{C}(t)$；生成元 $t$ 对应一个同构 $X_\Gamma\cong\mathbb{P}^1$，称为 $\Gamma$ 的 **Hauptmodul**（主模函数）。当 $\infty$ 是宽度为 $1$ 的尖点时，可把极点放在 $\infty$ 并规范化为

$$t(\tau)=q^{-1}+0+a_1q+a_2q^2+\cdots,$$

这样的 $t$ 唯一，称为**规范 Hauptmodul**。

生成元 $t$ 可以作 Möbius 变换 $t\mapsto(at+b)/(ct+d)$；要求极点在 $\infty$ 且首项为 $q^{-1}$ 后只剩平移 $t\mapsto t+b$ 的自由。所以 $j$ 的常数项 $744$ 在"生成函数域"这件事上毫无意义，它只是 $1728E_4^3/(E_4^3-E_6^2)$ 这个历史写法的副产品（使 $j(i)=1728$、$j(\rho)=0$）。规范 Hauptmodul 是

$$J(\tau)=j(\tau)-744=q^{-1}+196884\,q+21493760\,q^2+\cdots.$$

月光一侧对此有一个漂亮的解读：$J$ 的常数项 $0$ 对应 $\dim V_1=0$，即 $V^\natural$ 没有权 $1$ 态（第 7.4 节会看到 Leech 格给出的常数项是 $24$）。

---

## 3. 同余子群上的 Hauptmodul 与 $\eta$ 乘积

### 3.1 $\Gamma_0(N)$ 的亏格公式

对 $\Gamma\subseteq\mathrm{SL}_2(\mathbb{Z})$，把 $X_\Gamma\to X(1)$ 看成 $\mu=[\mathrm{PSL}_2(\mathbb{Z})\colon\bar\Gamma]$ 次分歧覆盖，只在 $i,\rho,\infty$ 上方分歧。Riemann–Hurwitz 公式给出

$$g(X_\Gamma)=1+\frac{\mu}{12}-\frac{\nu_2}{4}-\frac{\nu_3}{3}-\frac{\nu_\infty}{2},$$

其中 $\nu_2,\nu_3$ 是 $2$ 阶、$3$ 阶椭圆点个数，$\nu_\infty$ 是尖点个数。对 $\Gamma_0(N)$（Diamond–Shurman §3.9）：

$$\mu=N\prod_{p\mid N}\Bigl(1+\frac1p\Bigr),\qquad \nu_2=\prod_{p\mid N}\Bigl(1+\Bigl(\frac{-1}{p}\Bigr)\Bigr)\ (4\nmid N),\qquad \nu_3=\prod_{p\mid N}\Bigl(1+\Bigl(\frac{-3}{p}\Bigr)\Bigr)\ (9\nmid N),$$

$4\mid N$ 时 $\nu_2=0$，$9\mid N$ 时 $\nu_3=0$；尖点数 $\nu_\infty=\sum_{d\mid N}\varphi(\gcd(d,N/d))$。素数水平 $p$ 时 $\mu=p+1$、$\nu_\infty=2$（尖点 $\infty$ 与 $0$）。

几个例子：

- $N=2$：$\mu=3$，$\nu_2=1$，$\nu_3=1+(\frac{-3}{2})=0$，$g=1+\frac14-\frac14-0-1=0$。
- $N=11$：$\mu=12$，$11\equiv 3\pmod 4$ 且 $11\equiv 2\pmod 3$，$\nu_2=\nu_3=0$，$g=1+1-1=1$（即第 7s2 章的 `11a1`）。
- $N=37$：$\mu=38$，$37\equiv 1\pmod{12}$，$\nu_2=\nu_3=2$，$g=1+\frac{38}{12}-\frac12-\frac23-1=2$。

用 Python 扫描 $N\lt 60$，$g(X_0(N))=0$ 恰好对 $N\in\{1,\dots,10,12,13,16,18,25\}$ 成立。其中素数水平只有 $p=2,3,5,7,13$，正是 $p-1\mid 24$ 的那些素数，这不是巧合，下面的 $\eta$ 商会解释。

### 3.2 $\eta$ 商作为 Hauptmodul

回忆 $\eta(\tau)=q^{1/24}\prod_{n\ge1}(1-q^n)$，$\eta^{24}=\Delta$，以及弦论第 1 章推过的变换律 $\eta(\tau+1)=e^{\pi i/12}\eta(\tau)$、$\eta(-1/\tau)=\sqrt{-i\tau}\,\eta(\tau)$。对 $p-1\mid 24$，令 $r=24/(p-1)$，

$$t_p(\tau)=\Bigl(\frac{\eta(\tau)}{\eta(p\tau)}\Bigr)^{r}=q^{-1}\prod_{n\ge 1}\frac{(1-q^n)^r}{(1-q^{pn})^r}.$$

指数 $q^{(r-pr)/24}=q^{-1}$ 正是选 $r=24/(p-1)$ 的原因。由 Newman–Ligozat 判别法（$\sum r_\delta=0$，$\sum\delta r_\delta=-24\equiv 0$，$\sum\frac{p}{\delta}r_\delta=24\equiv 0\pmod{24}$，$\prod\delta^{r_\delta}=p^{-r}$ 为平方），$t_p$ 是 $\Gamma_0(p)$ 的模函数。$p=2$ 时更直接：$t_2=\Delta(\tau)/\Delta(2\tau)$ 是 $\Gamma_0(2)$ 上两个权 $12$ 形式之比。

$t_p$ 在 $\mathbb{H}$ 上无零点无极点（$\eta$ 不为零），在尖点 $\infty$ 处是单极点；在尖点 $0$ 处，用第 4.1 节的 Fricke 变换可知它是单零点。所以 $t_p$ 作为 $X_0(p)$ 上的亚纯函数只有一个单极点，次数为 $1$，这同时**重新证明了** $g(X_0(p))=0$ 并给出 Hauptmodul。加上适当常数消去 $q^0$ 项（Python 核对）：

$$t_2+24=q^{-1}+276q-2048q^2+11202q^3-49152q^4+184024q^5-\cdots,$$

$$t_3+12=q^{-1}+54q-76q^2-243q^3+1188q^4-\cdots,$$

$$t_5+6=q^{-1}+9q+10q^2-30q^3+6q^4-\cdots,$$

$$t_7+4=q^{-1}+2q+8q^2-5q^3-4q^4-\cdots,\qquad t_{13}+2=q^{-1}-q+2q^2+q^3+2q^4-\cdots.$$

以 $p=2$ 手算两项：$t_2=q^{-1}\prod(1+q^n)^{-24}$，$(1+q)^{-24}=1-24q+300q^2-\cdots$，再乘 $(1+q^2)^{-24}=1-24q^2+\cdots$，得 $q^{-1}(1-24q+276q^2+\cdots)$，故 $t_2+24=q^{-1}+276q+\cdots$。

### 3.3 第一个非平凡的 McKay–Thompson 级数

魔群有两类对合，记为 $2A$ 与 $2B$。Conway–Norton 把 $V^\natural$ 上的迹生成函数

$$T_g(\tau)=\sum_{n\ge 0}\operatorname{tr}(g\mid V_n)\,q^{n-1}$$

称为 $g$ 的 **McKay–Thompson 级数**，$T_1=J$。$V_2$ 作为魔群表示是 $\mathbf 1\oplus\mathbf{196883}$，已知特征标值 $\chi_{196883}(2B)=275$，所以

$$T_{2B}=q^{-1}+(1+275)q+\cdots=q^{-1}+276q+\cdots,$$

与 $t_2+24$ 的首个系数吻合。Conway–Norton 猜想（第 8 节）断言二者处处相等：$T_{2B}=\eta(\tau)^{24}/\eta(2\tau)^{24}+24$ 是 $\Gamma_0(2)$ 的规范 Hauptmodul。

---

## 4. Fricke 对合、$\Gamma_0(p)^+$ 与 Ogg 的观察

### 4.1 Fricke 对合作用于 $\eta$ 商

Fricke 对合 $w_p\colon\tau\mapsto-1/(p\tau)$ 由矩阵 $W_p=\begin{pmatrix}0&-1\\p&0\end{pmatrix}$ 给出，它正规化 $\Gamma_0(p)$，交换两个尖点 $\infty\leftrightarrow 0$，在 $X_0(p)$ 上诱导对合。记 $\Gamma_0(p)^+=\langle\Gamma_0(p),W_p\rangle$（作为 Möbius 变换群），$X_0(p)^+=X_0(p)/\langle w_p\rangle$。

对 $t_p$ 直接用 $\eta$ 的 $S$ 变换律：$\eta(-1/(p\tau))=\sqrt{-ip\tau}\,\eta(p\tau)$，$\eta(p\cdot(-1/(p\tau)))=\eta(-1/\tau)=\sqrt{-i\tau}\,\eta(\tau)$，故

$$t_p\Bigl(-\frac{1}{p\tau}\Bigr)=\Bigl(\frac{\sqrt{p}\,\eta(p\tau)}{\eta(\tau)}\Bigr)^{r}=\frac{p^{12/(p-1)}}{t_p(\tau)}.$$

$p=2,3,5,7,13$ 时 $p^{12/(p-1)}=4096,729,125,49,13$。于是 $t_p+p^{12/(p-1)}/t_p$ 在 $\Gamma_0(p)^+$ 下不变，作为 $X_0(p)^+$ 上的函数只有一个单极点，是 $\Gamma_0(p)^+$ 的 Hauptmodul。消去常数项后（Python 核对）：

$$t_2+\frac{4096}{t_2}+24=q^{-1}+4372q+96256q^2+1240002q^3+\cdots,$$

$$t_3+\frac{729}{t_3}+12=q^{-1}+783q+8672q^2+\cdots,\qquad t_5+\frac{125}{t_5}+6=q^{-1}+134q+760q^2+\cdots.$$

在 Conway–Norton 的对照表中，$\Gamma_0(2)^+$ 的这个 Hauptmodul正是 $T_{2A}$。一般地，$\Gamma_0(p)$ 对应"减号型"类 $pB$（如 $2B$），$\Gamma_0(p)^+$ 对应"加号型"类 $pA$。

### 4.2 $w_p$ 的不动点与 Riemann–Hurwitz

$X_0(p)\to X_0(p)^+$ 是 $2$ 次覆盖，分歧点恰是 $w_p$ 的不动点，设有 $\nu$ 个。Riemann–Hurwitz：

$$2g(X_0(p))-2=2\bigl(2g^+-2\bigr)+\nu\quad\Longrightarrow\quad g^+=\frac{2g(X_0(p))+2-\nu}{4}.$$

不动点数怎么算？$w_p$ 在 $X_0(p)$ 上固定 $\tau$，意味着陪集 $\Gamma_0(p)W_p$ 中有某个矩阵 $M$ 固定 $\tau$。陪集中的矩阵形如 $M=\begin{pmatrix}pa&b\\pc&pd\end{pmatrix}$，$\det M=p$（即 $pad-bc=1$）。$M$ 在 $\mathbb{H}$ 中有不动点需要 $\lvert\operatorname{tr}M\rvert\lt 2\sqrt p$，而 $\operatorname{tr}M=p(a+d)$；$p\ge 5$ 时 $2\sqrt p\lt p$，迫使 $\operatorname{tr}M=0$，$M^2=-pI$。于是 $M$ 给出 $\mathbb{Z}[\sqrt{-p}]$ 在 $\mathbb{Z}^2$ 上的作用，不动点 $\tau$ 是一个 CM 点，满足判别式为 $-4p$ 的二次方程 $pc\tau^2-2pa\tau-b=0$。按这个二次型是否本原分类，并按 $\Gamma_0(p)$ 计数，得到（Ogg 1974；也见 Fricke 的经典计算）：

$$\nu=\begin{cases}h(-4p),&p\equiv 1\pmod 4,\\ h(-4p)+h(-p),&p\equiv 3\pmod 4,\end{cases}\qquad(p\ge 5)$$

其中 $h(D)$ 是判别式 $D$ 的本原正定二元二次型类数（第 19 章与第 17 章的 $h$）。$p\equiv 3\pmod 4$ 时多出的 $h(-p)$ 来自更大的序 $\mathbb{Z}[\frac{1+\sqrt{-p}}{2}]$。还有关系 $h(-4p)=h(-p)$（$p\equiv 7\pmod 8$）与 $h(-4p)=3h(-p)$（$p\equiv 3\pmod 8$，$p\gt 3$），这是序的类数公式中 $2$ 在 $\mathbb{Q}(\sqrt{-p})$ 里分裂或惰性的差别；Python 对表中每个 $p$ 都验证了这两条。

$p=2,3$ 时上面"$\operatorname{tr}M=0$"的论证失效（还有迹为 $\pm p$ 的椭圆元），但 $g(X_0(2))=g(X_0(3))=0$，商曲线亏格自然为 $0$，无需公式。

### 4.3 Ogg 的表

用 Python（约化二次型计数求 $h$，亏格公式求 $g$）算出 $5\le p\le 71$ 的全部数据：

| $p$ | $p \bmod 8$ | $g(X_0(p))$ | $h(-4p)$ | $h(-p)$ | $\nu$ | $g^+$ | 整除 $\lvert\mathbb{M}\rvert$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | 5 | 0 | 2 | — | 2 | 0 | 是 |
| 7 | 7 | 0 | 1 | 1 | 2 | 0 | 是 |
| 11 | 3 | 1 | 3 | 1 | 4 | 0 | 是 |
| 13 | 5 | 0 | 2 | — | 2 | 0 | 是 |
| 17 | 1 | 1 | 4 | — | 4 | 0 | 是 |
| 19 | 3 | 1 | 3 | 1 | 4 | 0 | 是 |
| 23 | 7 | 2 | 3 | 3 | 6 | 0 | 是 |
| 29 | 5 | 2 | 6 | — | 6 | 0 | 是 |
| 31 | 7 | 2 | 3 | 3 | 6 | 0 | 是 |
| 37 | 5 | 2 | 2 | — | 2 | 1 | 否 |
| 41 | 1 | 3 | 8 | — | 8 | 0 | 是 |
| 43 | 3 | 3 | 3 | 1 | 4 | 1 | 否 |
| 47 | 7 | 4 | 5 | 5 | 10 | 0 | 是 |
| 53 | 5 | 4 | 6 | — | 6 | 1 | 否 |
| 59 | 3 | 5 | 9 | 3 | 12 | 0 | 是 |
| 61 | 5 | 4 | 6 | — | 6 | 1 | 否 |
| 67 | 3 | 5 | 3 | 1 | 4 | 2 | 否 |
| 71 | 7 | 6 | 7 | 7 | 14 | 0 | 是 |

连同 $p=2,3$，$g^+=0$ 恰好对

$$p\in\{2,3,5,7,11,13,17,19,23,29,31,41,47,59,71\}$$

成立，而魔群的阶是

$$\lvert\mathbb{M}\rvert=2^{46}\cdot 3^{20}\cdot 5^{9}\cdot 7^{6}\cdot 11^{2}\cdot 13^{3}\cdot 17\cdot 19\cdot 23\cdot 29\cdot 31\cdot 41\cdot 47\cdot 59\cdot 71\approx 8.08\times 10^{53},$$

素因子集合与上面完全相同（Python 逐一验证）。对 $p\gt 71$：$g(X_0(p))\approx p/12$ 线性增长，而 $\nu\ll\sqrt p\log p$，所以 $g^+\approx p/24-\nu/4$ 很快变正；笔者对 $p\lt 2500$ 全部计算，没有新的 $g^+=0$。

Ogg 在 1974/75 年的讨论班报告中证明了：$X_0(p)^+$ 亏格为 $0$ 当且仅当特征 $p$ 中所有超奇异 $j$ 不变量都落在 $\mathbb{F}_p$ 里（这类素数称为**超奇异素数**），并算出这恰是上面 15 个素数。他听说魔群的阶之后注意到这个巧合，悬赏一瓶 Jack Daniel's 威士忌求解释。

### 4.4 两个手算例

**$p=37$。** 由 3.1 节 $g(X_0(37))=2$。$37\equiv 1\pmod 4$，$\nu=h(-148)$。判别式 $-148$ 的约化型 $(a,b,c)$ 满足 $\lvert b\rvert\le a\le c$、$b^2-4ac=-148$，$a\le\sqrt{148/3}\approx 7.02$。$b$ 必为偶数，$ac=(b^2+148)/4$：$b=0$ 时 $ac=37$，得 $(1,0,37)$；$\lvert b\rvert=2$ 时 $ac=38$，$a=2$，得 $(2,2,19)$（$b=-a$ 的型与 $b=a$ 等价，不重复计数）；$\lvert b\rvert=4$ 时 $ac=41$ 是素数，$\lvert b\rvert=6$ 时 $ac=46=2\cdot 23$，都找不到 $a\ge\lvert b\rvert$ 且 $a\le c$ 的分解。故 $h(-148)=2$，

$$g^+=\frac{2\cdot 2+2-2}{4}=1.$$

$X_0(37)^+$ 是导子 $37$ 的椭圆曲线，即 `37a1`：$y^2+y=x^3-x$。它的 $L$-函数符号 $w_E=-1$，对应新形式满足 $f\mid W_{37}=+f$，于是 $f(\tau)\,d\tau$ 在 $w_{37}$ 下不变，下降到商曲线上，这与"商曲线的全纯微分 = $w_{37}$ 不变的权 2 尖点形式"一致。`37a1` 是秩为 $1$ 的最小导子椭圆曲线，是[第 10 章](./10-elliptic-curves-bsd-conjecture.md) BSD 秩部分的标准例子。$37\nmid\lvert\mathbb{M}\rvert$，与 $g^+\ne 0$ 吻合。

**$p=71$。** $\mu=72$，$71\equiv 3\pmod 4$、$71\equiv 2\pmod 3$，$\nu_2=\nu_3=0$，$g=1+6-1=6$。$71\equiv 7\pmod 8$，$h(-4\cdot 71)=h(-71)=7$（$-71$ 的约化型为 $(1,1,18),(2,\pm1,9),(3,\pm1,6),(4,\pm3,5)$，共 $7$ 个），所以 $\nu=14$，

$$g^+=\frac{12+2-14}{4}=0.$$

$71$ 是魔群阶的最大素因子，也是最大的超奇异素数。

---

## 5. Hecke 算子作用于 $J$：Faber 多项式与复制公式

### 5.1 $2T_2J=J^2-2\cdot 196884$

第 7 章的 Hecke 算子取 $k=0$：$(T_nf)(\tau)=\frac1n\sum_{ad=n}\sum_{b=0}^{d-1}f\bigl(\frac{a\tau+b}{d}\bigr)$。对模函数更自然的是 $nT_n$（系数保持整数）。它把 $\mathrm{SL}_2(\mathbb{Z})$ 的模函数映到模函数，且保持"在 $\mathbb{H}$ 上全纯"，所以 $nT_nJ$ 是 $J$ 的多项式。具体以 $n=2$ 为例，记 $J=q^{-1}+\sum_{m\ge 1}c(m)q^m$：

$$2T_2J=J(2\tau)+J\Bigl(\frac\tau2\Bigr)+J\Bigl(\frac{\tau+1}2\Bigr).$$

后两项中 $q^{m/2}$ 与 $(-1)^mq^{m/2}$ 相加，奇数 $m$（包括 $q^{-1/2}$）全部抵消，偶数 $m$ 加倍：

$$2T_2J=q^{-2}+\sum_{m\ge 1}c(m)q^{2m}+2\sum_{m\ge 1}c(2m)q^m.$$

它在 $\infty$ 处的主部是 $q^{-2}$，常数项为 $0$。另一方面 $J^2=q^{-2}+2c(1)+2c(2)q+\cdots$。差 $2T_2J-J^2$ 在 $\mathbb{H}\cup\{\infty\}$ 上全纯，由命题 2.1 是常数，比较常数项：

$$\boxed{\;2T_2J=J^2-2\cdot 196884=J^2-393768.\;}$$

Python 逐项核对到 $q^6$ 完全一致（例如 $q^1$ 系数两边都是 $2c(2)=42987520$）。同理 $3T_3J=J^3-3c(1)J-3c(2)$，两边 $q^1$ 系数都是 $3c(3)=2592899910$（核对到 $q^5$）。一般地 $nT_nJ=P_n(J)$，$P_n$ 是由"$P_n(J)=q^{-n}+O(q)$"唯一决定的 **Faber 多项式**；按 Hecke 系数公式，$nT_nJ$ 的 $q^m$ 系数是 $\sum_{a\mid(m,n)}\frac na\,c\bigl(\frac{mn}{a^2}\bigr)$，特别地 $P_n(J)$ 的 $q^1$ 系数是 $n\,c(n)$。

这里能看出为什么要用 $J$ 而不是 $j$：若用 $j=J+744$，$2T_2j=2T_2J+3\cdot 744$，关系式里会混进一堆 $744$ 的线性项，失去整洁性。

### 5.2 复制公式

把 $2T_2J=J^2-2c(1)$ 两边的 $q^m$ 系数（$m\ge 1$）对齐：

$$2c(2m)+[\,2\mid m\,]\,c\Bigl(\frac m2\Bigr)=2c(m+1)+\sum_{i=1}^{m-1}c(i)c(m-i).$$

$m=2$ 与 $m=3$ 给出

$$c(4)=c(3)+\frac{c(1)^2-c(1)}{2},\qquad c(6)=c(4)+c(1)c(2).$$

代入数值：$864299970+\frac{196884\cdot 196883}{2}=20245856256=c(4)$，$20245856256+196884\cdot 21493760=4252023300096=c(6)$，都与直接展开吻合。结合 $T_3$ 等更多关系，可以把 $J$ 的全部系数递推到少数几个初值上（这类递推可追溯到 Mahler 的工作）。

Conway–Norton 把这种性质抽象化：$f=q^{-1}+\sum a_mq^m$ 称为**可复制的（replicable）**，若存在一族"复制函数" $f^{(a)}$，使得对每个 $n$，

$$\sum_{ad=n}\sum_{b=0}^{d-1}f^{(a)}\Bigl(\frac{a\tau+b}{d}\Bigr)=P_n(f)$$

（$P_n$ 是 $f$ 的 Faber 多项式）。$J$ 的所有复制函数都是 $J$ 自身，即上面算的情形。对 McKay–Thompson 级数，猜想的复制函数是 $T_g^{(a)}=T_{g^a}$；Borcherds 的证明中，这组复制公式正是从魔李代数的**扭曲分母恒等式**里读出来的（见[弦论第 1s 章](../../string-twistor/docs/01s-vertex-operator-algebras-monstrous-moonshine.md)），而且"可复制 + 首几项系数"足以把 $T_g$ 钉死成已知的 Hauptmodul。

---

## 6. Rademacher 精确公式与系数增长

### 6.1 鞍点启发式

$c(n)$ 增长有多快？由 Cauchy 公式，对任意 $y\gt 0$，

$$c(n)=\int_0^1 J(x+iy)\,e^{-2\pi in(x+iy)}\,dx.$$

当 $\tau\to 0$ 时，$J(\tau)=J(-1/\tau)=e^{2\pi i/\tau}+O(e^{-2\pi i/\tau})$，在 $\tau=iy$、$y\to 0^+$ 处像 $e^{2\pi/y}$ 一样爆炸。所以积分主要来自 $x\approx 0$ 附近（这正是[第 15 章](./15-exponential-sums-circle-method.md)圆法中"分母 $k=1$ 的主弧"）。令 $\phi(\tau)=2\pi i/\tau-2\pi in\tau$，鞍点满足

$$\phi'(\tau)=-\frac{2\pi i}{\tau^2}-2\pi in=0\quad\Longrightarrow\quad\tau_0=\frac{i}{\sqrt n},\qquad\phi(\tau_0)=2\pi\sqrt n+2\pi\sqrt n=4\pi\sqrt n.$$

二阶导数 $\phi''(\tau_0)=4\pi i/\tau_0^3=-4\pi n^{3/2}$，沿 $x$ 方向作 Gauss 积分：

$$c(n)\approx e^{4\pi\sqrt n}\int_{-\infty}^{\infty}e^{-2\pi n^{3/2}x^2}\,dx=\frac{e^{4\pi\sqrt n}}{\sqrt2\,n^{3/4}}.$$

### 6.2 精确公式与数值

Petersson 与 Rademacher（1938）把圆法做到底，得到收敛级数

$$c(n)=\frac{2\pi}{\sqrt n}\sum_{k=1}^{\infty}\frac{K(n,-1;k)}{k}\,I_1\Bigl(\frac{4\pi\sqrt n}{k}\Bigr),\qquad K(n,-1;k)=\sum_{\substack{d\bmod k\\ \gcd(d,k)=1}}e^{2\pi i(nd-\bar d)/k},$$

其中 $K$ 正是第 15 章的 Kloosterman 和，$I_1$ 是修正 Bessel 函数。$k=1$ 项配合 $I_1(x)\sim e^x/\sqrt{2\pi x}$ 恰好还原 6.1 节的渐近式。Python 数值（$I_1$ 用幂级数求和）：

| $n$ | $c(n)$ | $c(n)$ 与渐近式之比 | $c(n)$ 与 $k=1$ 项之比 |
| --- | --- | --- | --- |
| 1 | 196884 | 0.97100 | 1.0016959 |
| 2 | 21493760 | 0.97841 | 0.9999019 |
| 3 | 864299970 | 0.98253 | 1.0000126 |
| 4 | 20245856256 | 0.98488 | 0.9999976 |
| 5 | 333202640600 | 0.98650 | 1.0000005 |

与渐近式之比缓慢趋于 $1$，偏差主要来自 $I_1$ 的下一阶修正 $1-\frac{3}{8x}$，在 $x=4\pi\sqrt n$ 处约为 $1-\frac{3}{32\pi\sqrt n}$（$n=1$ 时 $\approx 0.970$）；而仅保留 $k=1$ 的 Bessel 项，误差已在 $10^{-3}$ 到 $10^{-7}$ 之间。把 $k$ 求和到 $199$，$c(1),\dots,c(6)$ 的误差都小于 $0.06$。

这个增长率解释了 McKay 观察在"大小"上的合理性：$V_n$ 的维数是 $e^{4\pi\sqrt n}$ 量级，而魔群不可约表示的维数也从 $196883$ 起迅速增长，前几个 $V_n$ 恰好可以用很少几个不可约表示拼出来。

---

## 7. 格的 Theta 级数是模形式

### 7.1 定义与模性

设 $L\subset\mathbb{R}^n$ 是正定格，内积 $(\cdot,\cdot)$。称 $L$ **偶**，若 $(v,v)\in 2\mathbb{Z}$ 对一切 $v\in L$；称 $L$ **幺模**，若 $L^*=\{w\colon(w,L)\subseteq\mathbb{Z}\}=L$（等价于余体积为 $1$）。偶格的内积自动取整数值（$2(v,w)=(v+w,v+w)-(v,v)-(w,w)$），所以偶幺模格是第 19 章意义下行列式为 $1$ 的正定偶整二次型。定义

$$\Theta_L(\tau)=\sum_{v\in L}q^{(v,v)/2}=\sum_{m\ge 0}N_{2m}(L)\,q^m,\qquad N_{2m}(L)=\#\{v\in L\colon (v,v)=2m\}.$$

**定理 7.1**：若 $L$ 是秩 $n$ 的偶幺模正定格，则 $n\equiv 0\pmod 8$，且 $\Theta_L\in M_{n/2}(\mathrm{SL}_2(\mathbb{Z}))$。

*证明*：$T$ 变换：$L$ 偶，指数 $(v,v)/2$ 都是整数，所以 $\Theta_L(\tau+1)=\Theta_L(\tau)$。

$S$ 变换：对 $f(x)=e^{-\pi t(x,x)}$（$t\gt 0$），Fourier 变换 $\hat f(\xi)=\int f(x)e^{-2\pi i(x,\xi)}dx=t^{-n/2}e^{-\pi(\xi,\xi)/t}$（第 2 章 3.1 节一维结果的 $n$ 次张量积）。$n$ 维 Poisson 求和公式

$$\sum_{v\in L}f(v)=\frac{1}{\operatorname{covol}(L)}\sum_{w\in L^*}\hat f(w)$$

在 $\operatorname{covol}=1$、$L^*=L$ 时给出 $\Theta_L(it)=t^{-n/2}\Theta_L(i/t)$。令 $\tau=it$，即 $\Theta_L(-1/\tau)=(\tau/i)^{n/2}\Theta_L(\tau)$，两边对 $\tau$ 全纯，由唯一性定理对全体 $\tau\in\mathbb{H}$ 成立。

$n\equiv 0\pmod 8$：用 $L\oplus L$ 或 $L^{\oplus 4}$ 代替 $L$，可设 $n\equiv 4\pmod 8$，此时 $(\tau/i)^{n/2}=-\tau^{n/2}$，即 $\Theta_L\mid_{n/2}S=-\Theta_L$，而 $\Theta_L\mid_{n/2}T=\Theta_L$。由 $(ST)^3=-I$ 作用平凡（$n/2$ 偶），得 $(-1)^3=1$，矛盾（Serre《A Course in Arithmetic》Ch. VII §6）。于是 $n\equiv 0\pmod 8$，$(\tau/i)^{n/2}=\tau^{n/2}$，$\Theta_L\mid_{n/2}S=\Theta_L$。

尖点处全纯：$q$ 展开只有非负幂，常数项 $N_0=1$。$\square$

### 7.2 8 维与 16 维

$\dim M_4(\mathrm{SL}_2(\mathbb{Z}))=1$，常数项为 $1$ 的元素只有 $E_4$。所以 $E_8$ 根格（唯一的 8 维偶幺模格）满足

$$\Theta_{E_8}=E_4=1+240q+2160q^2+6720q^3+\cdots,$$

一行推出 $E_8$ 有 $240$ 个根（范数 $2$ 向量），范数 $4$ 向量 $240\sigma_3(2)=2160$ 个。

16 维有两个偶幺模格：$E_8\oplus E_8$ 与 $D_{16}^+$（$D_{16}$ 根格添上一个旋量陪集）。$\dim M_8=1$ 迫使二者的 Theta 级数都等于

$$E_4^2=E_8=1+480q+61920q^2+1050240q^3+\cdots,$$

（两个根系都有 $480$ 个根：$2\cdot 240$ 与 $2\cdot 16\cdot 15$。）但二者不同构：$E_8\oplus E_8$ 的根张成的子格就是它自身，而 $D_{16}^+$ 的根只张成指数 $2$ 的子格 $D_{16}$。平环面 $\mathbb{R}^{16}/L$ 的 Laplace 谱是 $\{4\pi^2(w,w)\colon w\in L^*\}$，由 Theta 级数决定，所以这两个 16 维平环面**等谱但不等距**：这就是 Milnor（1964）对"能否听出鼓的形状"的第一个反例。

### 7.3 24 维：Niemeier 格与 Leech 格

$M_{12}=\mathbb{C}E_4^3\oplus\mathbb{C}\Delta$，Theta 级数常数项为 $1$，$q^1$ 系数为根数 $N_2(L)$。由 $E_4^3=1+720q+\cdots$、$\Delta=q+\cdots$ 得

$$\Theta_L=E_4^3+\bigl(N_2(L)-720\bigr)\Delta.$$

一个 24 维偶幺模格的整个 Theta 级数被**一个数** $N_2$ 决定。Niemeier（1973）证明这样的格恰有 $24$ 个：$23$ 个的根系秩为 $24$ 且各分量 Coxeter 数 $h$ 相同（此时 $N_2=24h$，例如 $E_8^3$ 的 $h=30$、$N_2=720$，于是 $\Theta_{E_8^3}=E_4^3$；$D_{24}$ 的 $N_2=1104$；$A_1^{24}$ 的 $N_2=48$），第 $24$ 个是没有根的 **Leech 格** $\Lambda$（构造见[抽象代数第 8 章](../../abstract-algebra/docs/08-finite-simple-groups-sporadic-monster.md)）。$N_2(\Lambda)=0$ 代入：

$$\boxed{\;\Theta_\Lambda=E_4^3-720\Delta=1+196560q^2+16773120q^3+398034000q^4+4629381120q^5+\cdots\;}$$

（Python 核对到 $q^{11}$。）$q^1$ 系数 $720-720=0$ 是构造使然；$q^2$ 系数 $179280+720\cdot 24=196560$ 是 Leech 格最短向量（范数 $4$）个数，也是 24 维球堆积的接吻数。注意这里**没有用到 Leech 格的任何具体构造**：只要知道"偶幺模、秩 24、无根"，模形式空间的维数就把所有 $N_{2m}(\Lambda)$ 算出来了。

### 7.4 $\Theta_\Lambda/\Delta=j-720$

把 7.3 节的结果除以 $\Delta=\eta^{24}$：

$$\frac{\Theta_\Lambda}{\eta^{24}}=\frac{E_4^3}{\Delta}-720=j-720=q^{-1}+24+196884q+21493760q^2+\cdots.$$

左边是 Leech 格顶点算子代数 $V_\Lambda$ 的特征标（$24$ 个自由玻色子的振荡子贡献 $\eta^{-24}$，格动量贡献 $\Theta_\Lambda$）。它与 $J$ **只差常数 $24$**：$V_\Lambda$ 有 $24$ 个权 $1$ 态（$24$ 个玻色子的流 $\alpha_{-1}^i\lvert 0\rangle$），而 $V^\natural$ 没有。Frenkel–Lepowsky–Meurman 用 $\Lambda$ 的 $-1$ 自同构作轨形，恰好去掉这 $24$ 个态、补上扭曲扇区，得到特征标为 $J$ 的 $V^\natural$，其自同构群就是魔群（细节见[弦论第 1s 章](../../string-twistor/docs/01s-vertex-operator-algebras-monstrous-moonshine.md)）。对 $E_8^3$ 那样 $N_2=720$ 的 Niemeier 格，$\Theta/\Delta=j$，常数项 $744=720+24$：$720$ 个根加 $24$ 个玻色子，这是 $744$ 的又一个解读。

---

## 8. 月光猜想的模形式陈述

**猜想（Conway–Norton 1979；Borcherds 1992 证明）**：存在一个分次魔群表示 $V^\natural=\bigoplus_{n\ge 0}V_n$，$\dim V_0=1$、$V_1=0$，使对每个 $g\in\mathbb{M}$，

$$T_g(\tau)=\sum_{n\ge 0}\operatorname{tr}(g\mid V_n)\,q^{n-1}$$

是某个亏格零群 $\Gamma_g\subset\mathrm{SL}_2(\mathbb{R})$ 的规范 Hauptmodul；$\Gamma_g$ 包含某个 $\Gamma_0(N)$（$N$ 由 $g$ 的阶决定），并位于 $\Gamma_0(N)$ 在 $\mathrm{SL}_2(\mathbb{R})$ 中的正规化子之内。

已经出现过的例子：

- $g=1$：$\Gamma_1=\mathrm{SL}_2(\mathbb{Z})$，$T_1=J$（第 2 节）；
- $g\in 2B$：$\Gamma_g=\Gamma_0(2)$，$T_{2B}=\eta(\tau)^{24}/\eta(2\tau)^{24}+24$（第 3 节）；
- $g\in 2A$：$\Gamma_g=\Gamma_0(2)^+$，$T_{2A}=q^{-1}+4372q+\cdots$（第 4.1 节）。

魔群有 $194$ 个共轭类，给出 $171$ 个不同的 $T_g$；Conway–Norton 当年就是靠"可复制性 + 前几项系数"把每个 $T_g$ 猜成具体的 Hauptmodul。

**Ogg 观察的解释（一个方向）**：若 $p\mid\lvert\mathbb{M}\rvert$，由 Cauchy 定理存在 $p$ 阶元；月光定理表明 $pA$ 类元素的 $T_g$ 是 $\Gamma_0(p)^+$ 的 Hauptmodul，特别地 $X_0(p)^+$ 亏格为 $0$。反方向（$g^+=0$ 推出 $p$ 整除 $\lvert\mathbb{M}\rvert$）在逻辑上不由月光定理直接给出，至今只有部分解释（如 Duncan–Ono 2016 年题为 The Jack Daniels Problem 的文章）。

**之后的故事**：2010 年 Eguchi–Ooguri–Tachikawa 在 K3 曲面的椭圆亏格中看到 Mathieu 群 $M_{24}$ 的表示维数（Mathieu 月光），随后 Cheng–Duncan–Harvey 推广为本影月光（umbral moonshine）。那里的生成函数不再是模函数，而是 Zwegers 意义下的**模拟模形式**（mock modular form）。导览见[弦论第 1s 章](../../string-twistor/docs/01s-vertex-operator-algebras-monstrous-moonshine.md)。

---

## 小结

- **Hauptmodul**：价公式说明 $j-c$ 在 $X(1)$ 上恰有一个单零点，故 $j\colon X(1)\cong\mathbb{P}^1$，模函数域为 $\mathbb{C}(j)$；常数项可任意平移，规范 Hauptmodul 是 $J=j-744=q^{-1}+196884q+\cdots$。
- **$\eta$ 商与亏格**：$p-1\mid 24$ 时 $(\eta(\tau)/\eta(p\tau))^{24/(p-1)}$ 是 $\Gamma_0(p)$ 的 Hauptmodul，$p=2$ 给出 $T_{2B}=q^{-1}+276q-2048q^2+\cdots$；Fricke 对合把它变成 $p^{12/(p-1)}/t_p$，相加得到 $\Gamma_0(p)^+$ 的 Hauptmodul（如 $T_{2A}=q^{-1}+4372q+\cdots$）。
- **Ogg 的十五个素数**：$g^+=(2g+2-\nu)/4$，$\nu=h(-4p)\,(+h(-p))$；$g^+=0$ 恰对 $p\mid\lvert\mathbb{M}\rvert$ 成立（$p=37$ 给出 `37a1`，$p=71$ 给出 $g=6,\nu=14,g^+=0$）。
- **Hecke 与复制**：$nT_nJ$ 是 Faber 多项式 $P_n(J)$，如 $2T_2J=J^2-393768$，由此得 $c(4)=c(3)+\frac{c(1)^2-c(1)}{2}$；Conway–Norton 的可复制性来自 Borcherds 的扭曲分母恒等式。
- **增长**：鞍点在 $\tau=i/\sqrt n$，$c(n)\sim e^{4\pi\sqrt n}/(\sqrt2\,n^{3/4})$；Rademacher 级数是带 Kloosterman 和的 Bessel 级数。
- **Theta 级数**：Poisson 求和 + 幺模 + 偶 $\Rightarrow$ $\Theta_L\in M_{n/2}$；$\Theta_{E_8}=E_4$，$E_8^2$ 与 $D_{16}^+$ 等谱不等距，$\Theta_\Lambda=E_4^3-720\Delta$，$\Theta_\Lambda/\Delta=J+24$。

---

## 自检问题

**1.** 仅用 $E_4=1+240q+2160q^2+6720q^3+\cdots$ 与 $\Delta=q-24q^2+252q^3-\cdots$，算出 $j=E_4^3/\Delta$ 的 $q^{-1},q^0,q^1$ 系数，并说明为什么 $E_4^3-744\Delta$ 除以 $\Delta$ 得到的是规范 Hauptmodul。

<details markdown="1"><summary>点击显示答案</summary>

$E_4^3$：$q^1$ 系数 $3\cdot 240=720$；$q^2$ 系数 $3\cdot 2160+3\cdot 240^2=6480+172800=179280$。

$\Delta^{-1}=q^{-1}(1-24q+252q^2-\cdots)^{-1}$。设 $(1-24q+252q^2)^{-1}=1+aq+bq^2+\cdots$，则 $a-24=0$，$b-24a+252=0$，得 $a=24$，$b=576-252=324$。

相乘：

$$j=q^{-1}(1+720q+179280q^2)(1+24q+324q^2)+\cdots=q^{-1}+(720+24)+(179280+720\cdot 24+324)q+\cdots=q^{-1}+744+196884q+\cdots.$$

$(E_4^3-744\Delta)/\Delta=j-744$：它与 $j$ 只差常数，仍在 $X(1)$ 上只有一个单极点，因而仍是 Hauptmodul（命题 2.1 的证明对任意 $j+b$ 都成立）；首项为 $q^{-1}$、常数项为 $0$，满足规范化条件，而满足这两个条件的生成元唯一（只剩平移自由，平移被常数项为 $0$ 固定）。顺带，$E_4^3-744\Delta=1-24q+197136q^2+\cdots$ 本身不是什么特殊的形式，特殊的是商。

</details>

**2.** 用 Riemann–Hurwitz 算 $X_0(37)^+$ 的亏格：先由亏格公式求 $g(X_0(37))$，再求 $w_{37}$ 的不动点数。

<details markdown="1"><summary>点击显示答案</summary>

$\mu=38$；$37\equiv 1\pmod 4$ 故 $(\frac{-1}{37})=1$，$\nu_2=2$；$37\equiv 1\pmod 3$ 故 $(\frac{-3}{37})=1$，$\nu_3=2$；$\nu_\infty=2$。

$$g(X_0(37))=1+\frac{38}{12}-\frac24-\frac23-1=\frac{12+38-6-8-12}{12}=2.$$

$37\ge 5$ 且 $37\equiv 1\pmod 4$，不动点数 $\nu=h(-148)$。约化型 $(a,b,c)$，$b^2-4ac=-148$，$\lvert b\rvert\le a\le c$，$a\le\sqrt{148/3}\lt 8$，$b$ 偶。$b=0$：$ac=37$，只有 $(1,0,37)$。$\lvert b\rvert=2$：$ac=38$，$a\ge 2$ 只能 $a=2,c=19$，取 $(2,2,19)$（$(2,-2,19)$ 与之等价）。$\lvert b\rvert=4$：$ac=41$ 为素数，$a\ge 4$ 无解。$\lvert b\rvert=6$：$ac=46$，$a\ge 6$ 且 $a\le c$ 无解。故 $h(-148)=2$，$\nu=2$。

$$2\cdot 2-2=2(2g^+-2)+2\quad\Longrightarrow\quad 2=4g^+-2\quad\Longrightarrow\quad g^+=1.$$

所以 $X_0(37)^+$ 是椭圆曲线（`37a1`），$37$ 不在 Ogg 的名单中，也不整除 $\lvert\mathbb{M}\rvert$。

</details>

**3.** 用 Poisson 求和证明：偶幺模正定格 $L$（秩 $n$，$8\mid n$）的 $\Theta_L$ 满足 $\Theta_L(-1/\tau)=\tau^{n/2}\Theta_L(\tau)$。指出"偶"和"幺模"各自用在哪里。

<details markdown="1"><summary>点击显示答案</summary>

取 $\tau=it$，$t\gt 0$，则 $q^{(v,v)/2}=e^{-\pi t(v,v)}$，$\Theta_L(it)=\sum_{v\in L}f(v)$，$f(x)=e^{-\pi t(x,x)}$。选 $L$ 的一组基把 $\mathbb{R}^n$ 等距于标准欧氏空间，一维 Gauss 积分 $\int e^{-\pi tx^2-2\pi ix\xi}dx=t^{-1/2}e^{-\pi\xi^2/t}$ 的 $n$ 次乘积给出 $\hat f(\xi)=t^{-n/2}e^{-\pi(\xi,\xi)/t}$。Poisson 求和：

$$\sum_{v\in L}e^{-\pi t(v,v)}=\frac{1}{\operatorname{covol}(L)}\,t^{-n/2}\sum_{w\in L^*}e^{-\pi(w,w)/t}.$$

**幺模**用在这里：$\operatorname{covol}(L)=1$ 且 $L^*=L$，右边的和又是 $\Theta_L(i/t)$。于是 $\Theta_L(i/t)=t^{n/2}\Theta_L(it)$。$i/t=-1/\tau$，$t=\tau/i$，故 $\Theta_L(-1/\tau)=(\tau/i)^{n/2}\Theta_L(\tau)$，两边全纯，延拓到全体 $\tau\in\mathbb{H}$。$8\mid n$ 时 $n/2\equiv 0\pmod 4$，$i^{-n/2}=1$，即 $\Theta_L(-1/\tau)=\tau^{n/2}\Theta_L(\tau)$。

**偶**用在 $T$ 变换：$(v,v)/2\in\mathbb{Z}$，所以 $\Theta_L$ 是 $q$ 的整数幂级数，$\Theta_L(\tau+1)=\Theta_L(\tau)$。若 $L$ 只是奇幺模格（如 $\mathbb{Z}^n$），只有 $\tau\mapsto\tau+2$ 不变，$\Theta_{\mathbb{Z}^n}=\theta(\tau)^n$ 只是 $\langle S,T^2\rangle$ 上的模形式。$S,T$ 生成 $\mathrm{SL}_2(\mathbb{Z})$，加上 $q$ 展开只有非负幂，$\Theta_L\in M_{n/2}(\mathrm{SL}_2(\mathbb{Z}))$。

</details>

**4.** 已知 $\dim M_{12}(\mathrm{SL}_2(\mathbb{Z}))=2$，推出 Leech 格 Theta 级数的 $q^2,q^3$ 系数，并说明为什么同样的论证说明 $E_8^{\oplus 3}$ 的 Theta 级数恰为 $E_4^3$。

<details markdown="1"><summary>点击显示答案</summary>

$\Theta_\Lambda\in M_{12}=\mathbb{C}E_4^3\oplus\mathbb{C}\Delta$，写 $\Theta_\Lambda=\alpha E_4^3+\beta\Delta$。常数项：$\alpha=1$；$q^1$ 系数：$720+\beta=N_2(\Lambda)=0$，$\beta=-720$。

$E_4^3$ 的系数：$q^2$ 为 $179280$（见第 1 题）；$q^3$ 为 $3\cdot 6720+6\cdot 240\cdot 2160+240^3=20160+3110400+13824000=16954560$。$\Delta$ 的系数：$q^2$ 为 $-24$，$q^3$ 为 $252$。于是

$$N_4(\Lambda)=179280-720\cdot(-24)=196560,\qquad N_6(\Lambda)=16954560-720\cdot 252=16773120.$$

$E_8^{\oplus 3}$ 是秩 $24$ 偶幺模格，其范数 $2$ 向量只能落在某一个分量里（若 $v=(v_1,v_2,v_3)$，$(v,v)=\sum(v_i,v_i)$，每个非零 $v_i$ 贡献至少 $2$），所以 $N_2=3\cdot 240=720$，$\beta=0$，$\Theta_{E_8^3}=E_4^3$。这与直接计算 $\Theta_{E_8^3}=\Theta_{E_8}^3=E_4^3$ 一致。

</details>

**5.** 设 $t(\tau)=\eta(\tau)^{24}/\eta(2\tau)^{24}$。验证：(a) $t(\tau+1)=t(\tau)$；(b) $t(-1/(2\tau))=4096/t(\tau)$；(c) 由此求 $\Gamma_0(2)^+$ 的规范 Hauptmodul的 $q^1,q^2$ 系数。

<details markdown="1"><summary>点击显示答案</summary>

(a) $t=q^{-1}\prod_{n\ge 1}(1-q^n)^{24}(1-q^{2n})^{-24}$ 是 $q$ 的 Laurent 级数（整数幂），$\tau\mapsto\tau+1$ 不改变 $q$，故不变。也可用变换律：$\eta(\tau+1)^{24}=e^{2\pi i}\eta^{24}$，$\eta(2\tau+2)^{24}=e^{4\pi i}\eta(2\tau)^{24}$。

(b) 用 $\eta(-1/z)=\sqrt{-iz}\,\eta(z)$。取 $z=2\tau$：$\eta(-1/(2\tau))^{24}=(-2i\tau)^{12}\eta(2\tau)^{24}=2^{12}\tau^{12}\eta(2\tau)^{24}$（$(-i)^{12}=1$）。取 $z=\tau$：$\eta(2\cdot(-1/(2\tau)))^{24}=\eta(-1/\tau)^{24}=\tau^{12}\eta(\tau)^{24}$。相除：

$$t\Bigl(-\frac{1}{2\tau}\Bigr)=\frac{2^{12}\tau^{12}\eta(2\tau)^{24}}{\tau^{12}\eta(\tau)^{24}}=\frac{4096}{t(\tau)}.$$

(c) $t+4096/t$ 在 $\Gamma_0(2)$ 与 $w_2$ 下都不变。展开：$t=q^{-1}\prod(1+q^n)^{-24}=q^{-1}-24+276q-2048q^2+\cdots$；$1/t=q\prod(1+q^n)^{24}=q(1+24q+\cdots)$，所以 $4096/t=4096q+98304q^2+\cdots$。相加并加 $24$ 消去常数项：

$$t+\frac{4096}{t}+24=q^{-1}+(276+4096)q+(-2048+98304)q^2+\cdots=q^{-1}+4372q+96256q^2+\cdots.$$

它在 $X_0(2)^+$ 上只有 $\infty$ 处一个单极点（$t$ 的极点在 $\infty$，$4096/t$ 的极点在尖点 $0$，二者在商曲线上是同一点），故为规范 Hauptmodul，即 $T_{2A}$。

</details>

---

## 参考

- **J. H. Conway & S. P. Norton**, *Monstrous Moonshine*, Bull. London Math. Soc. 11 (1979)（月光猜想、McKay–Thompson 级数表、可复制函数）。
- **T. Gannon**, *Moonshine beyond the Monster* (Cambridge University Press, 2006), Ch. 0、Ch. 2（模函数与 Hauptmodul）、Ch. 7（月光的证明框架）。
- **J.-P. Serre**, *A Course in Arithmetic* (Springer GTM 7), Ch. VII（价公式、$j$ 与 $\mathbb{C}(j)$、偶幺模格的 Theta 级数与 $8\mid n$）。
- **J. H. Conway & N. J. A. Sloane**, *Sphere Packings, Lattices and Groups* (Springer), Ch. 4（$E_8$、Leech 格与 Theta 级数）、Ch. 16（Niemeier 格的分类）。
- **A. P. Ogg**, *Automorphismes de courbes modulaires*, Séminaire Delange–Pisot–Poitou (1974/75)（$X_0(p)^+$ 的亏格与超奇异素数）。
- **H. Rademacher**, *The Fourier coefficients of the modular invariant $J(\tau)$*, Amer. J. Math. (1938)（$j$ 系数的精确级数）。
- **F. Diamond & J. Shurman**, *A First Course in Modular Forms* (Springer GTM 228), Ch. 3（$\Gamma_0(N)$ 的椭圆点、尖点与亏格公式）。
- **J. Milnor**, *Eigenvalues of the Laplace operator on certain manifolds*, Proc. Nat. Acad. Sci. USA (1964)（16 维等谱平环面）。
