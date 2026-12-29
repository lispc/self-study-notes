# 代数几何

> 面向已读[抽象代数](../abstract-algebra/README.md)与[拓扑学](../topology/README.md)核心章节（或具备等效直觉）的自学者。本书是理解 John Baez *Post-Millennium Problem 1*（以及后续 *Problem 2* BSD 猜想、*Problem 3* Hodge 猜想与动机）的几何主战场。主线观点：**用多项式方程定义的"形状"既可以用复拓扑和上同调去看它的维数骨架 $H^k(X)$，也可以放进 $\mathbb{Z}$ 上有限型概形去数它在每个有限域 $\mathbb{F}_{p^n}$ 里的点数，最终由 $\ell$-进平展上同调和 Grothendieck 动机把这两张面孔统一起来**。
>
> 参考主线教材：Shafarevich《Basic Algebraic Geometry》；Silverman《The Arithmetic of Elliptic Curves》（第 2 章）；Eisenbud & Harris《The Geometry of Schemes》（第 3 章）；Milne《Lectures on Étale Cohomology》与《Motives — Grothendieck's Dream》（第 5–7、12–13 章）；Voisin《Hodge Theory and Complex Algebraic Geometry》（第 10、12 章）；Mazza–Voevodsky–Weibel《Lecture Notes on Motivic Cohomology》、Gallauer 与 Scholze 六函子讲义（第 14 章）。

---

## 目录

编号留有空位，便于日后随 *Post-Millennium Problems* 系列持续增补。

### 第一部分：经典代数簇

1. [仿射簇与射影簇](docs/01-affine-and-projective-varieties.md)：多项式方程组与仿射代数集、Zariski 拓扑与坐标环、Hilbert 零点定理、射影空间 $\mathbb{P}^n$ 与无穷远点、Jacobian 光滑性判据——拆解"smooth projective variety over $\mathbb{Q}$"
2. [代数曲线、椭圆曲线与阿贝尔簇](docs/02-curves-elliptic-curves-abelian-varieties.md)：次数-亏格公式、椭圆曲线的弦切群律与复环面 $E(\mathbb{C})\cong \mathbb{C}/\Lambda$、阿贝尔簇与高维复环面、Jacobian 簇 $\operatorname{Jac}(C)$——读懂"高亏格曲线与阿贝尔簇"
   - 2s. [复乘（CM）椭圆曲线、形式群与 Chowla–Selberg 周期](docs/02s-cm-elliptic-curves-formal-groups.md)：自同态环与复乘（$\mathbb{Z}[i]$、$\mathbb{Z}[\omega]$）、惰性素数超奇异约化 $a_p=0$、形式群与 $p$-进对数分母估值、$j(\tau)$ 整性与 $q\frac{\mathrm{d}}{\mathrm{d}q}$ 导数、Epstein $\zeta$ / Kronecker 极限与 Chowla–Selberg 周期

### 第二部分：概形与算术 Zeta 函数

3. [概形与点函子入门](docs/03-schemes-and-functor-of-points.md)：仿射概形 $\operatorname{Spec} R$、$\operatorname{Spec}\mathbb{Z}$ 作为"点"与整数作为其上的函数、圆 $x^2+y^2=1$ 的素数、$\mathbb{Z}$ 上有限型概形与点函子 $R \mapsto X(R)$
4. [有限域点计数与 Hasse–Weil Zeta 函数](docs/04-point-counting-hasse-weil-zeta.md)：局部 Zeta 函数与闭点欧拉乘积的等价性、Serre/Hasse–Weil $\zeta_X(s)$ 公式、亲手算通四个实例（点 $\operatorname{Spec}\mathbb{Z}$、$\mathbb{A}^1$ 与 $\mathbb{P}^1$、圆 $x^2+y^2=1$、椭圆曲线 $E$）

### 第三部分：Weil 猜想、上同调与动机

5. [Weil 猜想：从有限域到全局临界线](docs/05-weil-conjectures.md)：有理性、函数方程、有限域上的黎曼猜想与 Betti 数比较；关键桥梁——为何局部 $\lvert\alpha\rvert = p^{k/2}$ 推出全局 $L(H^k(X),s)$ 的临界线是 $\mathrm{Re}(s)=(k+1)/2$，以及 $\zeta_X(s)$ 零点/极点分布
6. [Weil 上同调与 $\ell$-进平展上同调导览](docs/06-weil-cohomology-and-etale-cohomology.md)：为何有限域上需要新的上同调、Weil 上同调公理与 Lefschetz 迹公式、平展态射与 $H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}},\mathbb{Q}_\ell)$、椭圆曲线 Tate 模 $T_\ell(E)$ 实例、绝对伽罗瓦群作用与 $L(H^k(X),s)$
7. [Grothendieck 动机（Motives）入门](docs/07-grothendieck-motives.md)：多重上同调之谜、代数闭链与投影算子、把 $\mathbb{P}^1$ 拆成 $1 \oplus \mathbb{L}$、纯动机的权重与 $H^k(X)=\bigoplus M_i$、$L$-函数乘法性、度数平移为何把 $L$-函数换成倒数
8. [代数闭链、动机上同调与 Beilinson 猜想](docs/08-motivic-cohomology-beilinson-conjectures.md)：Chow 群与代数 $K$-群、动机上同调 $H^i_{\mathcal{M}}(X,\mathbb{Q}(n))$、Betti–de Rham 比较与 Deligne 周期、Beilinson 调节子、Tate 扭转归约至 $s=0$ 与 Beilinson 猜想——衔接 BSD 与 *Post-Millennium Problem 2*（Bloch–Kato 猜想）

### 第四部分：复几何与弦论/扭量几何基础

9. [复流形、全纯向量丛与层上同调](docs/09-complex-manifolds-sheaves-cohomology.md)：复结构与 Newlander–Nirenberg、$(p,q)$-形式与 Dolbeault 上同调、层与 Čech 上同调（指数层正合列得 $\operatorname{Pic}(M)$ 与 $c_1$）、Dolbeault 同构、完整手算 $\mathbb{CP}^1$ 上全部 $H^0/H^1(\mathcal{O}(n))$（验算 Serre 对偶与 Riemann–Roch）
10. [Kähler 几何、Hodge 分解与 Hodge 菱形](docs/10-kahler-geometry-hodge-theory.md)：Kähler 条件 $\mathrm{d}\omega=0$ 与 Fubini–Study 度规、Kähler 恒等式推出 $\Delta_{\mathrm{d}}=2\Delta_{\partial}=2\Delta_{\bar\partial}$、Hodge 分解与菱形对称（排除 Hopf 曲面 $S^1\times S^3$）、手算 $\Sigma_g / \mathbb{CP}^n / T^n$ 菱形与 Hodge 猜想
11. [Calabi–Yau 流形与镜像对称入门](docs/11-calabi-yau-manifolds-mirror-symmetry.md)：Calabi–Yau 四重等价（丘成桐定理）、$T^2$ / K3 与五次超曲面 $\mathbb{CP}^4[5]$ 完整计算（$c_1=0, c_2=10H^2, c_3=-40H^3, \chi=-200, h^{1,1}=1, h^{2,1}=101$）、镜像对称旋转菱形与有理曲线枚举（$2875, 609250, 317206375$）、SYZ $T$-对偶与同调镜像对称

### 第五部分：纯动机梦想、标准猜想与现代同伦动机（*Post-Millennium Problem 3*）

12. [Hodge 猜想深化、Tate 猜想与 Grothendieck 标准猜想](docs/12-hodge-tate-standard-conjectures.md)：复几何原型（Hard Lefschetz、$\mathfrak{sl}_2$-结构与 Hodge–Riemann 双线性正定性、Hodge 指数定理与 $\mathbb{P}^1\times\mathbb{P}^1$ 验算）；Hodge 猜想再审视（为何需 $\mathbb{Q}$-系数）与 Tate 猜想（数域/有限域双版本、$\zeta_X(s)$ 极点阶与 Artin–Tate 公式）；Grothendieck 五大标准猜想（$A, B, C, D, \mathrm{Hdg}$）蕴含图（$B + \mathrm{Hdg} \implies$ 全部）；核心高潮——由标准猜想与 Rosati/Weil 正性定理推出 Weil 猜想（有限域黎曼猜想）的概念证明
13. [代数闭链等价关系、Tannakian 范畴与动机伽罗瓦群](docs/13-tannakian-categories-motivic-galois-group.md)：四种闭链等价关系（$\sim_{\mathrm{rat}} \Rightarrow \sim_{\mathrm{alg}} \Rightarrow \sim_{\mathrm{hom}} \Rightarrow \sim_{\mathrm{num}}$）与 Jannsen 半单性定理（1992）；亲手拆解椭圆曲线动机 $h(E) = \mathbf{1}\oplus h^1(E)\oplus\mathbb{L}$ 并手算 $E/\mathbb{F}_2$ 在 $\mathbb{F}_{2^n}$ 上 1 维振荡项正负交替；Tannakian 范畴与 Tannaka–Krein 重构定理、Koszul 符号陷阱（为何需 $C(X)$ 把维数 $-2$ 翻回 $+2$）；动机伽罗瓦群 $G_{\mathrm{mot}}$（Artin 动机 $\to G_k$、纯 Tate 动机 $\to \mathbb{G}_m$）大一统 Hodge（Mumford–Tate 群）、Tate（$\ell$-进单值群）与 Grothendieck 周期猜想
14. [Voevodsky 混合动机、$\mathbb{A}^1$-同伦论与六函子形式体系](docs/14-voevodsky-a1-homotopy-six-functors.md)：混合动机与 Beilinson 观察（特征零阿贝尔范畴反推标准猜想）、Voevodsky 绕道直接构造三角范畴 $\mathrm{DM}(k)$ 与带转移有限对应；Morel–Voevodsky $\mathbb{A}^1$-同伦论、Nisnevich 拓扑、双指标球面（$\mathbb{P}^1\simeq S^{2,1}$）与稳定范畴 $\mathrm{SH}(k)$；Milnor $K$-理论、Voevodsky–Rost 攻克 Milnor 猜想与范数剩余同构定理（清晰辨析 Problem 2 与 Problem 3 两座“Bloch–Kato 猜想”）；稳定 $(\infty,1)$-范畴与 Grothendieck 六函子形式体系（$(f^*, f_*, f_!, f^!, \otimes, \underline{\mathrm{Hom}})$、基变换与投射公式的离散集玩具模型，对接 Gallauer 与 Scholze 讲义）
15. [平展基本群、远阿贝尔截面猜想与 Grothendieck–Katz $p$-曲率猜想](docs/15-etale-fundamental-group-anabelian-p-curvature.md)：SGA1 伽罗瓦范畴定理与平展基本群 $\pi_1^{\text{ét}}(X)$（统一 $G_K$ 与 $\widehat{\pi}_1^{\mathrm{top}}$）、基本同伦短正合列、Belyi 定理与儿童画（$G_{\mathbb{Q}}$ 忠实作用）；远阿贝尔重构定理与 Grothendieck 截面猜想（含 Mordell–Weil/Kummer 完整单射证明与高亏格曲线有理点归约）；特征 $p$ 联络的 $p$-曲率 $\psi_p(\nabla) = \nabla(\partial)^p - \nabla(\partial^p)$、Cartier 定理、手算 $y' = \frac{\alpha}{x}y$ 与 $y' = y$、Grothendieck–Katz $p$-曲率猜想（Gauss–Manin 已证）及 Katz 微分伽罗瓦李代数猜想

## 与其他书的接口

- 上游是[抽象代数](../abstract-algebra/README.md)（第 2、4、5、7 章）、[拓扑学](../topology/README.md)（第 1–4 章）与[分析与偏微分方程](../analysis-pde/README.md)。
- 与[数论与自守形式](../number-theory/README.md)紧密咬合：本书第 2s 章的复乘椭圆曲线与 Chowla–Selberg 周期对接数论第 04s、05s、07s 章及[论文阅读第 2 篇](../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md)；第 4 章的圆 Zeta 函数 $\zeta_C(s)=\zeta(s-1)/L(s,\chi_4)$ 对接数论第 3 章 Dirichlet $L$-函数；第 4 章的 $L(E,s)$ 对接数论第 7 章模形式与模性定理；第 6–7 章的 $L(H^k(X),s)$ 与 $L(M,s)$ 直接在数论第 9 章与尖点自守表示的 $L(s-k/2,\pi)$ 合龙；第 8 章的动机上同调、Deligne 周期与 Beilinson 猜想直接对接数论第 10–11 章（BSD 与 Bloch–Kato 猜想）。
- 下游物理交叉：第四部分（第 9–11 章：层上同调、Kähler/Hodge 菱形、Calabi–Yau 与镜像对称）直接支撑物理线新书[弦论、共形场论与扭量几何](../string-twistor/README.md)的 Penrose 变换、Ward 对应、扭量弦论（$\mathbb{CP}^{3|4}$）与 Calabi–Yau 紧化。
- *Post-Millennium Problem 3* 与 Grothendieck 远景收官：第五部分（第 12–15 章）把第 5–8 章、第 10 章连成闭环——第 12 章用标准猜想推出有限域 Weil 猜想，直接回扣[数论第 9 章](../number-theory/docs/09-langlands-reciprocity-and-grh.md)（Problem 1）与[数论第 10 章](../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)（Artin–Tate 与 BSD）；第 13 章的动机伽罗瓦群与周期猜想呼应[数论第 20 章](../number-theory/docs/20-diophantine-approximation-transcendence.md)及[论文阅读第 4 篇](../paper-reading/docs/04-openai-arithmetic-tensor-geometry.md)；第 14 章的 Milnor $K$-理论与范数剩余同构定理衔接[数论第 19 章](../number-theory/docs/19-quadratic-forms-hasse-minkowski.md)（Hilbert 符号）并与[数论第 11 章](../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)厘清两座同名 Bloch–Kato 猜想；第 15 章的平展基本群、远阿贝尔截面猜想与 $p$-曲率猜想衔接[拓扑第 7 章](../topology/docs/07-covering-spaces-monodromy-riemann-surfaces.md)及[数论第 18、24 章](../number-theory/docs/24-diophantine-geometry-brauer-manin-chabauty.md)。
