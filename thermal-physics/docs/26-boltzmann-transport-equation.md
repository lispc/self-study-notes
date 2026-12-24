# Boltzmann 输运方程：分子混沌、H 定理与近平衡输运

> **路线图位置**：第 5 部分（非平衡浅尝）· 第 26 章
> **前置知识**：[第 9 章：经典理想气体](09-classical-ideal-gas.md)、[第 19 章：不可逆性与时间之箭](19-irreversibility-arrow-of-time.md)、[理论力学第 10 章：正则变换与辛几何（Liouville 定理）](../../classical-mechanics/docs/10-canonical-transformations-symplectic.md)
> **学习目标**：从 $N$ 粒子 Liouville 方程与 BBGKY 层次理解单粒子相空间分布函数 $f(\mathbf{r}, \mathbf{p}, t)$ 的演化与 Boltzmann 方程的结构；精确剖析分子混沌假设（Stosszahlansatz）如何封闭动力学并把时间之箭注入方程；完整证明 Boltzmann $H$-定理并说明 Maxwell–Boltzmann 分布作为唯一局域平衡解的必然性；通过速度矩推导宏观流体力学守恒律（连续性方程、Euler 方程与能量方程）；掌握弛豫时间近似（RTA），从微观出发定量计算稀薄气体的剪切黏滞系数 $\eta$（理解 Maxwell 预言：$\eta$ 与压强无关）、热导率 $\kappa$ 与自扩散系数 $D$，并建立通向金属电子输运与线性响应理论的接口。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**Boltzmann 输运方程是连接微观可逆力学与宏观不可逆耗散的第一座定量桥梁：它借助碰撞前的分子混沌假设截断 BBGKY 层次，既将时间之箭注入单粒子分布函数的演化、通过 $H$-定理证明稀薄气体必向 Maxwell–Boltzmann 分布弛豫，又让黏滞、热导与扩散等宏观输运系数首次可以从微观碰撞截面与平均自由程直接算出来。**

## 2. 从平衡迈向近平衡输运：单粒子分布函数与无碰撞流

前面各章的平衡态统计力学回答了“系统弛豫完毕后长什么样”，却对“系统如何趋向平衡”以及“存在温度、速度或浓度梯度时流与力的定量关系”保持沉默。要研究非平衡输运，必须从平衡态的全局系综转向随空间和时间演化的局域相空间分布。

考虑由 $N$ 个全同经典粒子（质量为 $m$）组成的稀薄气体。引入 6 维单粒子相空间（$\mu$-空间）上的**单粒子分布函数** $f(\mathbf{r}, \mathbf{p}, t)$，使得在时刻 $t$ 处于位置元 $\mathrm{d}^3r$ 与动量元 $\mathrm{d}^3p$ 内的平均粒子数为

$$\mathrm{d}N = f(\mathbf{r}, \mathbf{p}, t)\,\mathrm{d}^3r\,\mathrm{d}^3p, \qquad \int f(\mathbf{r}, \mathbf{p}, t)\,\mathrm{d}^3r\,\mathrm{d}^3p = N$$

由此立即给出宏观粒子数密度 $n(\mathbf{r}, t)$ 与宏观局域流速 $\mathbf{u}(\mathbf{r}, t)$（记粒子速度 $\mathbf{v} \equiv \mathbf{p}/m$）：

$$n(\mathbf{r}, t) = \int f(\mathbf{r}, \mathbf{p}, t)\,\mathrm{d}^3p, \qquad \mathbf{u}(\mathbf{r}, t) = \frac{1}{n(\mathbf{r}, t)}\int \mathbf{v}\,f(\mathbf{r}, \mathbf{p}, t)\,\mathrm{d}^3p$$

现在追踪相空间中一小团粒子在无穷小时间 $\mathrm{d}t$ 内的演化。在外力 $\mathbf{F}(\mathbf{r}, \mathbf{p}, t)$（保守力或满足 $\nabla_{\mathbf{p}}\cdot\mathbf{F} = 0$ 的 Lorentz 力）驱动下，每个粒子的坐标与动量按哈密顿方程漂移至

$$\mathbf{r}' = \mathbf{r} + \mathbf{v}\,\mathrm{d}t, \qquad \mathbf{p}' = \mathbf{p} + \mathbf{F}\,\mathrm{d}t$$

由 [理论力学第 10 章](../../classical-mechanics/docs/10-canonical-transformations-symplectic.md) 的 **Liouville 定理**，哈密顿流保相空间体积，雅可比行列式严格为 $1$：$\mathrm{d}^3r'\,\mathrm{d}^3p' = \mathrm{d}^3r\,\mathrm{d}^3p$。若粒子间不存在短程碰撞，同一团粒子在 $t + \mathrm{d}t$ 时刻占据相同体积，故 $f(\mathbf{r} + \mathbf{v}\,\mathrm{d}t, \mathbf{p} + \mathbf{F}\,\mathrm{d}t, t + \mathrm{d}t) = f(\mathbf{r}, \mathbf{p}, t)$。

若存在短程碰撞，粒子会在瞬时动量跳变中被“撞出”或“撞入”相空间体积元 $\mathrm{d}^3r\,\mathrm{d}^3p$，将此净变化率记为碰撞项 $(\partial f/\partial t)_{\mathrm{coll}}$，对左侧做一阶泰勒展开即得 **Boltzmann 输运方程**：

$$\boxed{\frac{\partial f}{\partial t} + \mathbf{v}\cdot\nabla_{\mathbf{r}} f + \mathbf{F}\cdot\nabla_{\mathbf{p}} f = \left(\frac{\partial f}{\partial t}\right)_{\mathrm{coll}}}$$

左侧称为**漂移项（streaming / Liouville 项）**：$\mathbf{v}\cdot\nabla_{\mathbf{r}} f$ 描述自由飞行引起的空间输运，$\mathbf{F}\cdot\nabla_{\mathbf{p}} f$ 描述外力加速引起的动量空间漂移。当稀薄等离子体或星系中短程二体碰撞可忽略、而 $\mathbf{F}$ 包含全体粒子产生的自洽平均场时，右侧置零即退化为无碰撞的 **Vlasov 方程**。

## 3. BBGKY 层次、双体碰撞积分与分子混沌假设

### 3.1 从 $N$ 粒子 Liouville 方程到 BBGKY 层次

严格的微观起点是 $6N$ 维相空间（$\Gamma$-空间）上的 $N$ 粒子分布函数 $\rho_N(X_1, \dots, X_N, t)$（记 $X_i \equiv (\mathbf{r}_i, \mathbf{p}_i)$），它满足精确可逆的 $N$ 粒子 Liouville 方程：

$$\frac{\partial \rho_N}{\partial t} + \sum_{i=1}^{N}\left(\mathbf{v}_i\cdot\nabla_{\mathbf{r}_i}\rho_N + \mathbf{F}_{\mathrm{ext}}(\mathbf{r}_i)\cdot\nabla_{\mathbf{p}_i}\rho_N\right) - \sum_{i \ne j}\nabla_{\mathbf{r}_i} U(\lvert\mathbf{r}_i - \mathbf{r}_j\rvert)\cdot\nabla_{\mathbf{p}_i}\rho_N = 0$$

其中 $U(\lvert\mathbf{r}_i - \mathbf{r}_j\rvert)$ 为两体相互作用势。定义约化 $s$-粒子分布函数 $f_s(X_1, \dots, X_s, t) \equiv \frac{N!}{(N-s)!}\int \rho_N\,\mathrm{d}X_{s+1}\cdots\mathrm{d}X_N$。将 Liouville 方程对粒子 $2, \dots, N$ 积分，利用边界项消失与全同粒子对称性，即得 **BBGKY（Bogoliubov–Born–Green–Kirkwood–Yvon）层次**的第一条方程：

$$\left(\frac{\partial}{\partial t} + \mathbf{v}_1\cdot\nabla_{\mathbf{r}_1} + \mathbf{F}_{\mathrm{ext}}(\mathbf{r}_1)\cdot\nabla_{\mathbf{p}_1}\right) f_1(X_1, t) = \int \nabla_{\mathbf{r}_1} U(\lvert\mathbf{r}_1 - \mathbf{r}_2\rvert)\cdot\nabla_{\mathbf{p}_1} f_2(X_1, X_2, t)\,\mathrm{d}^3r_2\,\mathrm{d}^3p_2$$

这是一条**完全精确但尚未封闭**的方程：$f_1$ 的演化耦合于两体分布 $f_2$，$f_2$ 的演化又耦合于三体分布 $f_3$，形成无穷链条。更重要的是，整个 BBGKY 层次只是可逆 Liouville 方程的投影，它依然严格满足时间反演对称性，绝不会自动产生熵增。

### 3.2 双体碰撞积分与分子混沌假设（Stosszahlansatz）

为了截断 BBGKY 层次并显式写出碰撞项，Boltzmann 聚焦于**稀薄气体极限**：设相互作用力程为 $r_0$，数密度为 $n$，要求气体参数 $n r_0^3 \ll 1$（或等价地，力程远小于平均自由程 $r_0 \ll \ell$，碰撞持续时间远小于平均自由时间 $\tau_{\mathrm{coll}} \ll \tau$）。此时：

1. **只考虑弹性二体碰撞**：三体及多体同时碰撞的概率被 $n r_0^3$ 压低；
2. **碰撞在宏观尺度上局域且瞬时**：碰撞前后两粒子处于同一粗粒位置 $\mathbf{r}$，动量由 $(\mathbf{p}_1, \mathbf{p}_2)$ 跃迁为满足动量与能量守恒的 $(\mathbf{p}_1', \mathbf{p}_2')$。

考察单位时间、单位相体积内粒子 $1$（动量 $\mathbf{p}_1$）因二体碰撞的净增减：
- **撞出项（loss）**：动量为 $\mathbf{p}_1$ 的粒子与动量为 $\mathbf{p}_2$ 的粒子以相对速率 $\lvert\mathbf{v}_1 - \mathbf{v}_2\rvert$ 相遇，经微分散射截面 $\frac{\mathrm{d}\sigma}{\mathrm{d}\Omega}$ 散射到末态 $(\mathbf{p}_1', \mathbf{p}_2')$，速率正比于碰撞前的两体分布 $f_2^{\mathrm{in}}(\mathbf{r}, \mathbf{p}_1; \mathbf{r}, \mathbf{p}_2; t)$；
- **撞入项（gain）**：逆碰撞 $(\mathbf{p}_1', \mathbf{p}_2') \to (\mathbf{p}_1, \mathbf{p}_2)$ 把粒子送回 $\mathbf{p}_1$，速率正比于逆碰撞前的两体分布 $f_2^{\mathrm{in}}(\mathbf{r}, \mathbf{p}_1'; \mathbf{r}, \mathbf{p}_2'; t)$。

由弹性碰撞动力学，相对速率守恒 $\lvert\mathbf{v}_1' - \mathbf{v}_2'\rvert = \lvert\mathbf{v}_1 - \mathbf{v}_2\rvert$，相空间测度守恒 $\mathrm{d}^3p_1'\,\mathrm{d}^3p_2' = \mathrm{d}^3p_1\,\mathrm{d}^3p_2$，且中心力势满足空间反演与时间反演对称性，正逆散射微分散射截面相等：$\frac{\mathrm{d}\sigma}{\mathrm{d}\Omega}(\mathbf{p}_1, \mathbf{p}_2 \to \mathbf{p}_1', \mathbf{p}_2') = \frac{\mathrm{d}\sigma}{\mathrm{d}\Omega}(\mathbf{p}_1', \mathbf{p}_2' \to \mathbf{p}_1, \mathbf{p}_2)$。

现在引入最关键的一步——**分子混沌假设（Stosszahlansatz）**：假定两个**即将发生碰撞**的粒子此前彼此陌生、在动量上统计独立，因此碰撞前的两体分布可分解为单粒子分布的乘积：

$$f_2^{\mathrm{in}}(\mathbf{r}, \mathbf{p}_1; \mathbf{r}, \mathbf{p}_2; t) \approx f(\mathbf{r}, \mathbf{p}_1, t)\,f(\mathbf{r}, \mathbf{p}_2, t)$$

对正碰撞与逆碰撞的入射态均应用该分解，便封闭了方程，得到著名的 **Boltzmann 碰撞积分**：

$$\boxed{\left(\frac{\partial f}{\partial t}\right)_{\mathrm{coll}} = \int \mathrm{d}^3p_2 \int \mathrm{d}\Omega\,\lvert\mathbf{v}_1 - \mathbf{v}_2\rvert \frac{\mathrm{d}\sigma}{\mathrm{d}\Omega}\,\big[f(\mathbf{r}, \mathbf{p}_1', t)\,f(\mathbf{r}, \mathbf{p}_2', t) - f(\mathbf{r}, \mathbf{p}_1, t)\,f(\mathbf{r}, \mathbf{p}_2, t)\big]}$$

为了在证明 $H$-定理时更清晰地展示置换对称性，将动量与能量守恒的 $\delta$ 函数吸收进非负的**碰撞跃迁核** $W(\mathbf{p}_1, \mathbf{p}_2 \leftrightarrow \mathbf{p}_1', \mathbf{p}_2') \ge 0$ 中，上式可等价地改写为完全对称的形式（简记 $f_1 \equiv f(\mathbf{r}, \mathbf{p}_1, t)$ 等）：

$$\left(\frac{\partial f_1}{\partial t}\right)_{\mathrm{coll}} = \int \mathrm{d}^3p_2\,\mathrm{d}^3p_1'\,\mathrm{d}^3p_2'\,W(\mathbf{p}_1, \mathbf{p}_2 \leftrightarrow \mathbf{p}_1', \mathbf{p}_2')\,\big(f_1' f_2' - f_1 f_2\big)$$

其中 $W$ 显含 $\delta^{(3)}(\mathbf{p}_1 + \mathbf{p}_2 - \mathbf{p}_1' - \mathbf{p}_2')\,\delta(E_1 + E_2 - E_1' - E_2')$，且在全同粒子交换 $(1 \leftrightarrow 2)$ 及正逆碰撞交换 $(1, 2 \leftrightarrow 1', 2')$ 下严格不变。

### 3.3 时间之箭的注入点：回扣 Loschmidt 佯谬

现在用时间反演检验 Boltzmann 方程的对称性。做变换 $t \mapsto -t$、$\mathbf{p} \mapsto -\mathbf{p}$（$\mathbf{v} \mapsto -\mathbf{v}$，$\mathbf{F}$ 不变）：
- 方程**左侧**的漂移算符 $\partial_t + \mathbf{v}\cdot\nabla_{\mathbf{r}} + \mathbf{F}\cdot\nabla_{\mathbf{p}}$ 整体**反号**；
- 方程**右侧**的碰撞积分只依赖动量分布的乘积与对称散射截面，在 $\mathbf{p} \mapsto -\mathbf{p}$ 下**不变号**！

也就是说，**Boltzmann 方程显式破坏了时间反演对称性**。时间之箭究竟是在哪一行推导里溜进来的？答案正是**分子混沌假设的单向性**：我们只对**碰撞前**的粒子对假定了统计独立 $f_2^{\mathrm{in}} \approx f_1 f_2$，却**绝没有**对碰撞后的粒子对做同样假定！事实上，刚碰撞完的两个粒子因共同经历过散射，其出射动量之间必然携带着强烈的动力学关联（$f_2^{\mathrm{out}} \ne f_1' f_2'$）。

这与 [第 19 章](19-irreversibility-arrow-of-time.md) 剖析的 **Loschmidt 可逆性佯谬** 严丝合缝地扣在一起：如果在演化片刻后将全部粒子的速度瞬间反向，原本的“碰撞后关联”就会摇身一变成为精密编排好的“碰撞前关联”，从而彻底违背 Stosszahlansatz；此时真实系统会沿着反演轨线退回低熵态，而 Boltzmann 方程对该特制初态失效。因此，Boltzmann 方程不是纯哈密顿力学的恒等推论，而是对满足“碰撞前混沌”的**典型宏观演化**成立的统计动力学方程（数学上，Lanford 定理在 Boltzmann–Grad 极限下严格证明了它在短时间窗口内对典型初态以概率 $1$ 成立）。

## 4. Boltzmann $H$-定理与平衡分布的唯一性

### 4.1 $H$-函数的定义与时间导数

Boltzmann 在 1872 年定义了表征非平衡分布有序程度的泛函 **$H$-函数**：

$$H(t) \equiv \int f(\mathbf{r}, \mathbf{p}, t)\ln f(\mathbf{r}, \mathbf{p}, t)\,\mathrm{d}^3r\,\mathrm{d}^3p$$

（量纲上可在对数内补入常数相格体积 $h^3$ 写作 $\ln(h^3 f)$，由于总粒子数守恒，这仅给 $H$ 加上常数 $N\ln h^3$，不影响其时间导数。）对孤立气体（处于无外功输入的刚性弹性反射容器内，或空间均匀无界系统），计算 $\mathrm{d}H/\mathrm{d}t$：

$$\frac{\mathrm{d}H}{\mathrm{d}t} = \int (\ln f + 1)\frac{\partial f}{\partial t}\,\mathrm{d}^3r\,\mathrm{d}^3p$$

代入 Boltzmann 方程，左侧漂移项的贡献可写成全散度：

$$-\int \Big[\nabla_{\mathbf{r}}\cdot\big(\mathbf{v}\,f\ln f\big) + \nabla_{\mathbf{p}}\cdot\big(\mathbf{F}\,f\ln f\big)\Big]\,\mathrm{d}^3r\,\mathrm{d}^3p = 0$$

其中动量空间边界项因 $\lvert\mathbf{p}\rvert \to \infty$ 时 $f \to 0$ 而消失，坐标空间边界项在镜面反射器壁（$f$ 对法向速度偶对称，法向通量为零）或周期性边界条件下同样严格为零。因此，$H(t)$ 的变化完全由碰撞项决定：

$$\frac{\mathrm{d}H}{\mathrm{d}t} = \int \mathrm{d}^3r\,\mathrm{d}^3p_1\,(\ln f_1 + 1)\left(\frac{\partial f_1}{\partial t}\right)_{\mathrm{coll}}$$

### 4.2 碰撞对称性与 $H$-定理的严格证明

将对称形式的碰撞积分代入上式：

$$\frac{\mathrm{d}H}{\mathrm{d}t} = \int \mathrm{d}^3r\,\mathrm{d}^3p_1\,\mathrm{d}^3p_2\,\mathrm{d}^3p_1'\,\mathrm{d}^3p_2'\,W(1, 2 \leftrightarrow 1', 2')\,(\ln f_1 + 1)(f_1' f_2' - f_1 f_2)$$

利用积分哑变量的重新标记以及跃迁核 $W(1, 2 \leftrightarrow 1', 2')$ 的置换对称性，我们对该积分依次做四种等价改写：
1. 原式：因子为 $(\ln f_1 + 1)(f_1' f_2' - f_1 f_2)$；
2. 交换 $1 \leftrightarrow 2$：$W$ 与 $(f_1' f_2' - f_1 f_2)$ 不变，因子变为 $(\ln f_2 + 1)(f_1' f_2' - f_1 f_2)$；
3. 交换初末态 $(1, 2) \leftrightarrow (1', 2')$：$W$ 不变，括号变号，因子变为 $-(\ln f_1' + 1)(f_1' f_2' - f_1 f_2)$；
4. 同时做上述两种交换：因子变为 $-(\ln f_2' + 1)(f_1' f_2' - f_1 f_2)$。

将这四个数值完全相同的积分相加再除以 $4$，常数 $+1$ 彼此精确抵消，余下极为对称的表达式：

$$\frac{\mathrm{d}H}{\mathrm{d}t} = \frac{1}{4}\int \mathrm{d}^3r\,\mathrm{d}^3p_1\,\mathrm{d}^3p_2\,\mathrm{d}^3p_1'\,\mathrm{d}^3p_2'\,W(1, 2 \leftrightarrow 1', 2')\,(f_1' f_2' - f_1 f_2)\ln\frac{f_1 f_2}{f_1' f_2'}$$

现在调用基本代数不等式：对任意正实数 $x, y \gt 0$，由于对数函数严格单调递增，$(x - y)$ 与 $\ln(x/y)$ 同号，故

$$(x - y)\ln\frac{x}{y} \ge 0 \quad \Longleftrightarrow \quad (x - y)\ln\frac{y}{x} \le 0$$

且等号成立**当且仅当** $x = y$。取 $x = f_1' f_2'$、$y = f_1 f_2$，并结合 $W \ge 0$，被积函数处处非正，从而严格证得 **Boltzmann $H$-定理**：

$$\boxed{\frac{\mathrm{d}H}{\mathrm{d}t} \le 0}$$

将非平衡态的 **Boltzmann 熵** 定义为

$$S_B(t) \equiv -k_B \int f(\mathbf{r}, \mathbf{p}, t)\ln\!\left(\frac{h^3 f(\mathbf{r}, \mathbf{p}, t)}{\mathrm{e}}\right)\mathrm{d}^3r\,\mathrm{d}^3p = -k_B H(t) + N k_B (1 - \ln h^3)$$

则 $H$-定理直接给出微观动力学版本的熵增定律：$\mathrm{d}S_B/\mathrm{d}t = -k_B\,\mathrm{d}H/\mathrm{d}t \ge 0$。当 $f$ 趋于平衡分布时，可直接验算上式精确还原 [第 9 章](09-classical-ideal-gas.md) 的 Sackur–Tetrode 熵公式 $S = N k_B\big[\ln(V / (N\lambda_T^3)) + \frac{5}{2}\big]$（其中 $\lambda_T = h/\sqrt{2\pi m k_B T}$）。

### 4.3 等号成立条件与 Maxwell–Boltzmann 分布的唯一性

由于被积函数处处 $\le 0$，全局积分 $\mathrm{d}H/\mathrm{d}t = 0$ 成立的充要条件是对所有满足动量与能量守恒的二体碰撞，被积函数恒为零，即**细致平衡条件（detailed balance）**：

$$f_1' f_2' = f_1 f_2 \quad \Longleftrightarrow \quad \ln f(\mathbf{r}, \mathbf{p}_1') + \ln f(\mathbf{r}, \mathbf{p}_2') = \ln f(\mathbf{r}, \mathbf{p}_1) + \ln f(\mathbf{r}, \mathbf{p}_2)$$

这意味着 $\ln f(\mathbf{r}, \mathbf{p})$ 必须是二体弹性碰撞中的**加法碰撞不变量（summational collisional invariant）**。对于三维空间中无内部自由度的弹性点粒子，线性独立的碰撞不变量只有五个：粒子数 $1$、动量三分量 $\mathbf{p}$ 以及动能 $p^2/(2m)$。因此 $\ln f$ 必然是它们的线性组合：

$$\ln f_0(\mathbf{r}, \mathbf{p}, t) = a(\mathbf{r}, t) + \mathbf{b}(\mathbf{r}, t)\cdot\mathbf{p} - c(\mathbf{r}, t)\frac{p^2}{2m}$$

分布函数的可积性要求 $c \gt 0$。对动量配方，并用局域数密度 $n$、局域流速 $\mathbf{u}$ 和局域温度 $T$（令 $c = 1/(k_B T)$、$\mathbf{b} = \mathbf{u}/(k_B T)$）确定五个参数，便唯一锁定了**局域 Maxwell–Boltzmann 分布**：

$$\boxed{f_0(\mathbf{r}, \mathbf{p}, t) = \frac{n(\mathbf{r}, t)}{\big(2\pi m k_B T(\mathbf{r}, t)\big)^{3/2}}\exp\!\left[-\frac{\lvert\mathbf{p} - m\mathbf{u}(\mathbf{r}, t)\rvert^2}{2 m k_B T(\mathbf{r}, t)}\right]}$$

这里有一个极易混淆的关键层次：令碰撞项 $(\partial f/\partial t)_{\mathrm{coll}} = 0$ 得到的只是**局域平衡态**（$n, \mathbf{u}, T$ 仍可随 $\mathbf{r}, t$ 缓变）；只有当漂移项也同时为零时，系统才进入真正的**全局热平衡态**（此时温度 $T$ 空间均匀，容器静止时 $\mathbf{u} = \mathbf{0}$，见自检问题 1）。正因碰撞使动量分布在极短时间 $\tau$ 内就迅速弛豫到局域 Maxwell 分布附近，而宏观场 $(n, \mathbf{u}, T)$ 在更长的流体力学时间尺度上缓慢演化，连续介质流体力学才得以从微观动力学中涌现。

## 5. 从动力学到连续介质：宏观流体力学守恒律

对任意加法碰撞不变量 $\chi(\mathbf{p}) \in \big\{1,\, \mathbf{p},\, \frac{p^2}{2m}\big\}$，完全仿照第 4.2 节的四重对称改写技巧，立即可证其在碰撞积分下的矩恒为零：

$$\int \chi(\mathbf{p})\left(\frac{\partial f}{\partial t}\right)_{\mathrm{coll}}\mathrm{d}^3p = \frac{1}{4}\int \mathrm{d}^3p_1\,\mathrm{d}^3p_2\,\mathrm{d}^3p_1'\,\mathrm{d}^3p_2'\,W\,(\chi_1 + \chi_2 - \chi_1' - \chi_2')(f_1' f_2' - f_1 f_2) = 0$$

这背后是朴素的物理事实：弹性碰撞在每一点上都局域守恒质量、动量与能量。将 Boltzmann 方程两边乘以 $\chi(\mathbf{p})$ 并对 $\mathrm{d}^3p$ 积分（设外力 $\mathbf{F}(\mathbf{r}, t)$ 不依赖动量，对 $\mathbf{F}\cdot\nabla_{\mathbf{p}} f$ 做分部积分），即得**通用输运方程（Maxwell 输运方程）**：

$$\frac{\partial}{\partial t}\big(n\langle \chi \rangle\big) + \nabla_{\mathbf{r}}\cdot\big(n\langle \chi\mathbf{v} \rangle\big) - n\mathbf{F}\cdot\langle \nabla_{\mathbf{p}}\chi \rangle = 0$$

其中局域动量平均定义为 $\langle A \rangle \equiv \frac{1}{n}\int A(\mathbf{p})\,f(\mathbf{r}, \mathbf{p}, t)\,\mathrm{d}^3p$。将粒子速度拆分为宏观流速与**热脉动速度（peculiar velocity）** $\mathbf{c} \equiv \mathbf{v} - \mathbf{u}$（满足 $\langle \mathbf{c} \rangle = \mathbf{0}$），并记质量密度 $\rho \equiv m n$，依次代入三个碰撞不变量，便得到流体力学的三条精确守恒律：

1. **质量守恒（连续性方程）**：取 $\chi = m$，得

$$\frac{\partial \rho}{\partial t} + \nabla\cdot(\rho\mathbf{u}) = 0$$

2. **动量守恒（Cauchy 动量方程）**：取 $\chi = m v_i$。利用 $\langle v_i v_j \rangle = u_i u_j + \langle c_i c_j \rangle$ 并定义**压强张量（动量通量张量）** $P_{ij} \equiv m\int c_i c_j f\,\mathrm{d}^3p = \rho\langle c_i c_j \rangle$，整理并消去连续性方程后得

$$\rho\left(\frac{\partial}{\partial t} + \mathbf{u}\cdot\nabla\right)u_i = -\frac{\partial P_{ij}}{\partial x_j} + n F_i$$

3. **能量守恒方程**：取 $\chi = \frac{1}{2}m v^2$。定义局域热内能密度（由此定义非平衡局域动能温度 $T$）与**热流矢量**：

$$\varepsilon \equiv \frac{1}{2}m\int c^2 f\,\mathrm{d}^3p \equiv \frac{3}{2}n k_B T, \qquad \mathbf{q} \equiv \frac{1}{2}m\int c^2\mathbf{c}\,f\,\mathrm{d}^3p$$

将 $\langle \frac{1}{2}m v^2 \mathbf{v} \rangle$ 按 $\mathbf{v} = \mathbf{u} + \mathbf{c}$ 展开，得到总能守恒式 $\partial_t(\frac{1}{2}\rho u^2 + \varepsilon) + \partial_j(\frac{1}{2}\rho u^2 u_j + \varepsilon u_j + P_{ij}u_i + q_j) = n\mathbf{F}\cdot\mathbf{u}$。减去 $u_i$ 乘以动量方程（即剥离宏观机械动能的变化），即得局域热能平衡方程：

$$\frac{\partial \varepsilon}{\partial t} + \nabla\cdot(\varepsilon\mathbf{u}) + P_{ij}\frac{\partial u_i}{\partial x_j} + \nabla\cdot\mathbf{q} = 0$$

上述五条方程虽然是 Boltzmann 方程的精确推论，却包含未知的二阶矩 $P_{ij}$ 与三阶矩 $\mathbf{q}$——这就是流体力学中的**矩闭合问题（closure problem）**。按 **Knudsen 数** $\mathrm{Kn} \equiv \ell/L \ll 1$（平均自由程与宏观梯度特征尺度之比）做逐阶展开（Chapman–Enskog 展开 $f = f_0 + f_1 + \cdots$），便逐层恢复不同精度的流体方程：

- **零阶近似（$f = f_0$，理想流体）**：由局域 Maxwell 分布的各向同性，$\mathbf{q} = \mathbf{0}$ 且 $P_{ij} = P\delta_{ij}$（其中 $P = \frac{1}{3}m\int c^2 f_0\,\mathrm{d}^3p = n k_B T$）。方程闭合为无黏滞、无热导、沿流线等熵的 **Euler 方程**；
- **一阶近似（$f = f_0 + \delta f$，黏性导热流体）**：一阶偏离 $\delta f$ 贡献非对角黏性应力 $\Pi_{ij} = P_{ij} - P\delta_{ij}$ 与热流 $\mathbf{q} = -\kappa\nabla T$，方程闭合为带有耗散项的 **Navier–Stokes 方程**。

## 6. 弛豫时间近似（RTA）与稀薄气体输运系数实战

### 6.1 弛豫时间近似（BGK 模型）

直接求解非线性的 Boltzmann 碰撞积分（Chapman–Enskog 变分法）在数学上颇为繁重。为了抓住近平衡输运的核心物理并快速算准量级与标度律，常采用 **弛豫时间近似（relaxation time approximation, RTA / BGK 模型）**：

$$\left(\frac{\partial f}{\partial t}\right)_{\mathrm{coll}} \approx -\frac{f - f_0}{\tau}$$

这里 $f_0(\mathbf{r}, \mathbf{p}, t)$ 是与真实分布共享相同局域参数 $(n, \mathbf{u}, T)$ 的局域 Maxwell 分布，$\tau$ 是特征弛豫时间（量级上等于平均自由时间 $\ell/\bar{v}$）。在无外力（$\mathbf{F} = \mathbf{0}$）、定态（$\partial_t f = 0$）且宏观梯度很缓（$\mathrm{Kn} \ll 1$）的情形下，将 $f = f_0 + \delta f$ 代入 Boltzmann 方程并保留至梯度一阶，立得线性响应解：

$$\boxed{\delta f \approx -\tau\,\mathbf{v}\cdot\nabla_{\mathbf{r}} f_0}$$

下面用常数 $\tau$ 模型实战计算稀薄单原子气体的三个基本输运系数。计算中反复用到局域 Maxwell 分布下各速度分量的独立高斯矩（记 $\sigma_v^2 \equiv k_B T / m$）：

$$\langle v_x^2 \rangle_0 = \sigma_v^2, \qquad \langle v_x^4 \rangle_0 = 3\sigma_v^4, \qquad \langle v_x^2 v_y^2 \rangle_0 = \sigma_v^4, \qquad \langle v_x^2 v^2 \rangle_0 = 5\sigma_v^4, \qquad \langle v_x^2 v^4 \rangle_0 = 35\sigma_v^6$$

### 6.2 剪切黏滞系数 $\eta$ 与 Maxwell 的惊人预言

考虑稳态剪切层流：数密度 $n$ 与温度 $T$ 处处均匀，宏观流速沿 $x$ 方向且仅随 $y$ 缓慢变化，即 $\mathbf{u} = (u_x(y), 0, 0)$。考察局域静止系（在该点处 $u_x = 0$，但 $\partial u_x / \partial y \ne 0$），对 $f_0 \propto \exp\!\big[-\frac{m(v_x - u_x(y))^2 + m v_y^2 + m v_z^2}{2 k_B T}\big]$ 求导：

$$\frac{\partial f_0}{\partial y} = \frac{m v_x}{k_B T}\frac{\partial u_x}{\partial y}\,f_0 \implies \delta f = -\tau v_y\frac{\partial f_0}{\partial y} = -\tau\frac{m v_x v_y}{k_B T}\frac{\partial u_x}{\partial y}\,f_0$$

（由奇偶性易检验 $\delta f$ 对 $n, \mathbf{u}, T$ 的修正均为零，常数 $\tau$ 近似在此严格保守恒律。）计算沿 $y$ 方向输运的 $x$-动量通量（剪切应力 $P_{xy}$）：

$$P_{xy} = \int m v_x v_y (f_0 + \delta f)\,\mathrm{d}^3p = -\frac{\tau m^2}{k_B T}\frac{\partial u_x}{\partial y}\cdot n\langle v_x^2 v_y^2 \rangle_0 = -\frac{\tau m^2}{k_B T}\cdot n\left(\frac{k_B T}{m}\right)^2\frac{\partial u_x}{\partial y} = -n k_B T\tau\frac{\partial u_x}{\partial y}$$

对照牛顿黏性定律 $P_{xy} = -\eta\,\frac{\partial u_x}{\partial y}$，读出**剪切黏滞系数**：

$$\boxed{\eta = n k_B T\tau = P\tau}$$

现在代入稀薄硬球气体的动力学估计：平均自由程 $\ell = \frac{1}{\sqrt{2}\,n\sigma_{\mathrm{tot}}}$（$\sigma_{\mathrm{tot}} = \pi d^2$ 为硬球总散射截面，$d$ 为分子直径），平均速率 $\bar{v} = \sqrt{\frac{8 k_B T}{\pi m}}$（[第 9 章](09-classical-ideal-gas.md)），取 $\tau \approx \ell/\bar{v}$，则

$$\eta \approx n k_B T \cdot \frac{1}{\sqrt{2}\,n\sigma_{\mathrm{tot}}\bar{v}} = \frac{k_B T}{\sqrt{2}\,\sigma_{\mathrm{tot}}\sqrt{8 k_B T/(\pi m)}} = \frac{\sqrt{\pi m k_B T}}{4\sigma_{\mathrm{tot}}}$$

（注：严格的 Chapman–Enskog 一阶变分解仅将常数因子 $1/4 = 0.25$ 修正为 $5/16 = 0.3125$。）

看这个结果中最震撼的取消——**数密度 $n$ 彻底消掉了！** 这就是 **Maxwell 在 1860 年做出的惊人预言**：**稀薄气体的黏滞系数 $\eta$ 与气体密度 $n$ 及压强 $P$ 无关，且随温度升高而增大（$\eta \propto \sqrt{T}$）**。物理图像极为透彻：将气体密度减半，搬运动量的分子数目减半，但平均自由程 $\ell$ 翻倍，每个分子得以把动量搬运到两倍远的地方，二者恰好抵消；而升温加快了分子热运动，动量交换更剧烈，故气体越热越“黏”（恰与液体相反！）。Maxwell 本人于 1866 年用扭摆实验在宽压强范围内证实了这一反直觉预言，成为分子动理论最辉煌的胜利之一。当然，当气体稀薄到 $\ell \gtrsim L$（分子直接撞墙而非互撞的 Knudsen 弹道区）或稠密到 $n d^3 \sim 1$（分子间势能主导动量传递）时，上述结论才会失效。

### 6.3 热导率 $\kappa$ 与力学平衡条件

考虑无宏观流动（$\mathbf{u} = \mathbf{0}$）、沿 $x$ 方向存在缓变温度梯度 $\mathrm{d}T/\mathrm{d}x$ 的稳态气体。此处有一个极其关键的物理约束：**稳态下若没有净质量流，动量方程要求压强处处均匀**，即 $P = n k_B T = \text{const}$！因此数密度必然随温度反向变化：

$$\frac{1}{n}\frac{\mathrm{d}n}{\mathrm{d}x} = -\frac{1}{T}\frac{\mathrm{d}T}{\mathrm{d}x}$$

将其代入 $f_0(\mathbf{r}, \mathbf{p}) = n(x)\big(2\pi m k_B T(x)\big)^{-3/2}\exp\!\big(-\frac{m v^2}{2 k_B T(x)}\big)$ 的空间导数，得

$$\frac{\partial f_0}{\partial x} = \left[\frac{1}{n}\frac{\mathrm{d}n}{\mathrm{d}x} + \left(\frac{m v^2}{2 k_B T} - \frac{3}{2}\right)\frac{1}{T}\frac{\mathrm{d}T}{\mathrm{d}x}\right] f_0 = \left(\frac{m v^2}{2 k_B T} - \frac{5}{2}\right)\frac{1}{T}\frac{\mathrm{d}T}{\mathrm{d}x}\,f_0$$

于是 $\delta f = -\tau v_x\left(\frac{m v^2}{2 k_B T} - \frac{5}{2}\right)\frac{1}{T}\frac{\mathrm{d}T}{\mathrm{d}x}\,f_0$。立刻检验净粒子通量 $J_x = \int v_x\delta f\,\mathrm{d}^3p$：因 $\langle v_x^2 v^2 \rangle_0 = 5\sigma_v^4$ 且 $\langle v_x^2 \rangle_0 = \sigma_v^2$，有

$$\left\langle v_x^2\left(\frac{m v^2}{2 k_B T} - \frac{5}{2}\right)\right\rangle_0 = \frac{m}{2 k_B T}\cdot 5\left(\frac{k_B T}{m}\right)^2 - \frac{5}{2}\cdot\frac{k_B T}{m} = 0$$

净粒子流严格为零！正是 $\nabla P = 0$ 把 $-\frac{3}{2}$ 修正为 $-\frac{5}{2}$，才使体系保持无漂移的纯热传导。进而计算沿 $x$ 方向的热流 $q_x = \int \frac{1}{2}m v^2 v_x\,\delta f\,\mathrm{d}^3p$：

$$q_x = -\frac{\tau n}{T}\frac{\mathrm{d}T}{\mathrm{d}x}\left[\frac{m^2}{4 k_B T}\langle v_x^2 v^4 \rangle_0 - \frac{5 m}{4}\langle v_x^2 v^2 \rangle_0\right] = -\frac{\tau n}{T}\frac{\mathrm{d}T}{\mathrm{d}x}\left[\frac{35}{4} - \frac{25}{4}\right]\frac{(k_B T)^2}{m} = -\frac{5}{2}\frac{n k_B^2 T\tau}{m}\frac{\mathrm{d}T}{\mathrm{d}x}$$

对照 Fourier 热传导定律 $\mathbf{q} = -\kappa\nabla T$，得**热导率**：

$$\boxed{\kappa = \frac{5}{2}\frac{n k_B^2 T\tau}{m}}$$

将单原子气体的单位质量定容比热 $c_v = \frac{3 k_B}{2 m}$ 与定压比热 $c_p = \frac{5 k_B}{2 m}$ 代入比较，可见常数 $\tau$ 近似给出 $\kappa = \frac{5}{3}\eta c_v$，即 Prandtl 数 $\mathrm{Pr} \equiv \frac{c_p \eta}{\kappa} = 1$（而精确的 Chapman–Enskog 理论计及动量流与热流在真实碰撞算符下的弛豫率之比 $\tau_\kappa/\tau_\eta = 3/2$，给出 $\kappa = \frac{5}{2}\eta c_v$、$\mathrm{Pr} = \frac{2}{3}$，与稀有气体实验值极为吻合）。和黏滞系数一样，稀薄气体的 $\kappa$ 同样**与压强无关**且正比于 $\sqrt{T}$。

### 6.4 自扩散系数 $D$

保持总密度 $n$ 与温度 $T$ 处处均匀（$\mathbf{u} = \mathbf{0}$），仅给一小部分同种（或同质量、同散射截面的同位素）分子贴上“标记”，设标记分子数密度 $n^*(\mathbf{r})$ 存在缓变梯度。其局域平衡分布为 $f_0^*(\mathbf{r}, \mathbf{p}) = \frac{n^*(\mathbf{r})}{n} f_0(\mathbf{p})$，故 $\delta f^* = -\tau(\mathbf{v}\cdot\nabla n^*)\frac{f_0}{n}$。标记粒子流为

$$J_x^* = \int v_x\,\delta f^*\,\mathrm{d}^3p = -\tau\frac{\partial n^*}{\partial x}\langle v_x^2 \rangle_0 = -\frac{k_B T\tau}{m}\frac{\partial n^*}{\partial x}$$

对照 Fick 第一定律 $\mathbf{J}^* = -D\nabla n^*$，读出**自扩散系数**：

$$\boxed{D = \frac{k_B T\tau}{m} = \frac{\eta}{\rho}}$$

值得注意的是，与 $\eta$、$\kappa$ 不同，自扩散系数 $D \propto \tau \propto 1/n \propto T^{3/2}/P$ **反比于气体密度与压强**：因为 Fick 定律直接以粒子数密度梯度 $\nabla n^*$ 为驱动力，气体越稠密、平均自由程越短，单个标记分子的随机游走步长就越小，扩散越慢。下表汇总了常数 $\tau$ 弛豫时间近似下的三个输运系数：

| 输运过程 | 唯象定律 | RTA 结果（含 $k_B$） | 密度与温度标度（$\tau \propto \ell/\bar{v}$） | 精确 Chapman–Enskog 对比 |
| :--- | :--- | :--- | :--- | :--- |
| 动量输运（黏滞） | $P_{xy} = -\eta\,\partial_y u_x$ | $\eta = n k_B T \tau$ | $\propto n^0 T^{1/2}$ | $\eta = \frac{5}{16\sigma_{\mathrm{tot}}}\sqrt{\pi m k_B T}$ |
| 能量输运（热导） | $\mathbf{q} = -\kappa\nabla T$ | $\kappa = \frac{5}{2}\frac{n k_B^2 T \tau}{m}$ | $\propto n^0 T^{1/2}$ | $\mathrm{Pr} = \frac{c_p\eta}{\kappa} = \frac{2}{3}$（RTA 为 $1$） |
| 粒子输运（自扩散） | $\mathbf{J}^* = -D\nabla n^*$ | $D = \frac{k_B T \tau}{m}$ | $\propto n^{-1} T^{1/2}$ | $\mathrm{Sc} = \frac{\eta}{\rho D} \approx 0.83$（RTA 为 $1$） |

### 6.5 通向金属电子输运的接口

上述 Boltzmann–RTA 框架并不局限于经典稀薄中性气体。在固体金属中，将自由经典粒子换成晶体布洛赫电子（波矢 $\mathbf{k}$、色散 $\varepsilon_{\mathbf{k}}$、群速度 $\mathbf{v}_{\mathbf{k}} = \frac{1}{\hbar}\nabla_{\mathbf{k}}\varepsilon_{\mathbf{k}}$），将外力取为电磁力 $\mathbf{F} = -e(\mathbf{E} + \mathbf{v}_{\mathbf{k}}\times\mathbf{B})$，并将局域平衡分布 $f_0$ 替换为 **Fermi–Dirac 分布** $f_{\mathrm{FD}}(\varepsilon_{\mathbf{k}})$，在线性化 RTA 下即得半经典电子分布偏移：

$$\delta f(\mathbf{k}) \approx -\tau(\varepsilon_{\mathbf{k}})\,\mathbf{v}_{\mathbf{k}}\cdot\left[-e\mathbf{E} - \nabla\mu - \frac{\varepsilon_{\mathbf{k}} - \mu}{T}\nabla T\right]\left(-\frac{\partial f_{\mathrm{FD}}}{\partial \varepsilon_{\mathbf{k}}}\right)$$

由于低温金属满足 $k_B T \ll \varepsilon_F$，因子 $-\partial f_{\mathrm{FD}}/\partial \varepsilon_{\mathbf{k}}$ 仅在费米面附近宽约 $k_B T$ 的薄壳内非零，所有输运现象（Drude–Sommerfeld 电导率 $\sigma = n e^2 \tau(\varepsilon_F)/m$、热导率与 Wiedemann–Franz 定律 $\kappa/(\sigma T) = \frac{\pi^2}{3}(k_B/e)^2$）均由费米面附近的准粒子主导。这一方向的系统展开与适用边界见 [凝聚态书第 3 章：自由电子气](../../condensed-matter/docs/03-free-electron-gas.md)。

## 小结

本章沿着一条完整的微观到宏观逻辑链，首次走出平衡态统计力学：

$$\text{可逆 } N \text{ 体 Liouville 方程} \xrightarrow{\text{约化}} \text{BBGKY 层次} \xrightarrow{\text{分子混沌假设}} \text{Boltzmann 方程}$$

从 Boltzmann 方程出发，我们收获了三条核心支柱：
1. **不可逆性的微观根源**：时间之箭并非来自底层力学，而是源于碰撞前统计独立（$f_2^{\mathrm{in}} \approx f_1 f_2$）的不对称假定；由此证得 $H$-定理（$\mathrm{d}H/\mathrm{d}t \le 0$），并唯一锁定局域 Maxwell–Boltzmann 分布。
2. **流体力学的微观推导**：对碰撞不变量取速度矩得到连续性、动量与能量守恒方程；零阶闭合给出 Euler 方程，一阶闭合给出 Navier–Stokes 方程。
3. **输运系数的微观计算**：在弛豫时间近似下算出 $\eta = n k_B T \tau$、$\kappa = \frac{5}{2}\frac{n k_B^2 T \tau}{m}$、$D = \frac{k_B T \tau}{m}$，揭示了 Maxwell 关于稀薄气体黏滞与热导同压强无关的著名预言。

**通向下游的接口**：Boltzmann 方程依赖“稀薄气体 + 二体瞬时碰撞 + 分子混沌”的强假定；若要对稠密液体、强关联系统或量子多体体系建立普适的近平衡输运理论，必须转向 **第 27 章（线性响应与涨落–耗散定理）** 与 [量子力学书第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md) 的 Green–Kubo 公式；在凝聚态方向，本章直接衔接 [凝聚态书第 3 章（金属自由电子气）](../../condensed-matter/docs/03-free-electron-gas.md) 与 [第 10 章（介观量子输运）](../../condensed-matter/docs/10-quantum-transport.md)。

## 自检问题

**1.** 设稀薄经典气体处于静止容器与静态保守外势 $U(\mathbf{r})$ 中（外力 $\mathbf{F} = -\nabla U(\mathbf{r})$）。结合 Boltzmann 方程与 $H$-定理证明：全局定态平衡态下，温度 $T$ 必处处均匀，且数密度必服从气压公式 $n(\mathbf{r}) = n_0\exp[-U(\mathbf{r})/(k_B T)]$。

<details markdown="1"><summary>点击显示答案</summary>

在全局定态平衡中，$\partial_t f = 0$ 且 $\mathrm{d}H/\mathrm{d}t = 0$。由第 4.3 节的 $H$-定理等号成立条件，碰撞项为零要求 $f$ 必为局域 Maxwell–Boltzmann 分布：

$$f(\mathbf{r}, \mathbf{p}) = \frac{n(\mathbf{r})}{\big(2\pi m k_B T(\mathbf{r})\big)^{3/2}}\exp\!\left[-\frac{m\lvert\mathbf{v} - \mathbf{u}(\mathbf{r})\rvert^2}{2 k_B T(\mathbf{r})}\right]$$

因容器静止（器壁无滑移或镜面反射边界条件排除整体平动与刚体转动），取 $\mathbf{u}(\mathbf{r}) = \mathbf{0}$。此时碰撞项 $(\partial f/\partial t)_{\mathrm{coll}} = 0$，稳态 Boltzmann 方程化为漂移项为零：

$$\mathbf{v}\cdot\nabla_{\mathbf{r}} f - \nabla U(\mathbf{r})\cdot\nabla_{\mathbf{p}} f = 0 \quad \Longleftrightarrow \quad \mathbf{v}\cdot\nabla_{\mathbf{r}}(\ln f) - \nabla U(\mathbf{r})\cdot\nabla_{\mathbf{p}}(\ln f) = 0$$

将 $\ln f = \ln n(\mathbf{r}) - \frac{3}{2}\ln\!\big(2\pi m k_B T(\mathbf{r})\big) - \frac{m v^2}{2 k_B T(\mathbf{r})}$ 代入，并利用 $\nabla_{\mathbf{p}}(\ln f) = -\frac{\mathbf{v}}{k_B T(\mathbf{r})}$，整理得

$$\mathbf{v}\cdot\left[\frac{\nabla n}{n} - \frac{3}{2}\frac{\nabla T}{T} + \frac{\nabla U}{k_B T}\right] + \frac{m v^2}{2 k_B T^2}\,(\mathbf{v}\cdot\nabla T) = 0$$

上式必须对任意速度矢量 $\mathbf{v} \in \mathbb{R}^3$ 恒成立。由于 $v^2\mathbf{v}$ 与 $\mathbf{v}$ 是不同次数的多项式基函数，其系数必须各自为零：
1. 由三次项系数为零：$\nabla T(\mathbf{r}) = \mathbf{0}$，故温度 $T$ 在整个空间必为常数；
2. 代回一次项系数为零：$\frac{\nabla n}{n} = -\frac{\nabla U}{k_B T}$，积分即得气压公式：

$$n(\mathbf{r}) = n_0 \exp\!\left[-\frac{U(\mathbf{r})}{k_B T}\right]$$

</details>

**2.** 在一台绝对精确的分子动力学模拟中，让孤立稀薄气体从非平衡初态演化至时刻 $t_1 \gt 0$，然后在 $t_1$ 瞬间令所有粒子的动量严格反向（$\mathbf{p}_i \mapsto -\mathbf{p}_i$，位置不变）。问：(a) 在反演瞬间 $t_1^+$，$H$-函数是否发生跳变？(b) 在 $t_1 \lt t \le 2 t_1$ 期间，系统的真实 $H(t)$ 如何演化？为何这并不构成对 Boltzmann $H$-定理数学证明的推翻？

<details markdown="1"><summary>点击显示答案</summary>

(a) **$H(t)$ 在反演瞬间连续，不发生跳变**。在动量反演操作后，新分布满足 $f(\mathbf{r}, \mathbf{p}, t_1^+) = f(\mathbf{r}, -\mathbf{p}, t_1^-)$。计算 $H(t_1^+)$ 并做变量代换 $\tilde{\mathbf{p}} = -\mathbf{p}$（雅可比行列式绝对值为 $1$）：

$$H(t_1^+) = \int f(\mathbf{r}, -\mathbf{p}, t_1^-)\ln f(\mathbf{r}, -\mathbf{p}, t_1^-)\,\mathrm{d}^3r\,\mathrm{d}^3p = \int f(\mathbf{r}, \tilde{\mathbf{p}}, t_1^-)\ln f(\mathbf{r}, \tilde{\mathbf{p}}, t_1^-)\,\mathrm{d}^3r\,\mathrm{d}^3\tilde{p} = H(t_1^-)$$

(b) **在 $t_1 \lt t \le 2 t_1$ 期间，真实 $H(t)$ 严格递增**。由哈密顿力学的时间反演对称性（见 [第 19 章](19-irreversibility-arrow-of-time.md)），对任意 $\Delta t \in (0, t_1]$，全部粒子沿原轨线精确倒退，故单粒子分布满足 $f(\mathbf{r}, \mathbf{p}, t_1 + \Delta t) = f(\mathbf{r}, -\mathbf{p}, t_1 - \Delta t)$。同上做 $\mathbf{p} \mapsto -\mathbf{p}$ 代换，立得

$$H(t_1 + \Delta t) = H(t_1 - \Delta t)$$

因为在 $[0, t_1]$ 期间 $H$ 单调下降，所以在 $[t_1, 2t_1]$ 期间真实系统的 $H(t)$ 必然镜像式单调上升，直至在 $t = 2 t_1$ 回到初值 $H(0)$。

这并不推翻 $H$-定理的数学证明，因为 $H$-定理的前提是 **Boltzmann 方程成立**，而 Boltzmann 方程依赖碰撞前的**分子混沌假设** $f_2^{\mathrm{in}} \approx f_1 f_2$。在 $[0, t_1]$ 的正向演化中，每次碰撞都在出射粒子对之间留下了动力学关联（$f_2^{\mathrm{out}} \ne f_1' f_2'$）；$t_1$ 时刻的速度反演恰好把这些“碰撞后关联”全部翻转成了精密瞄准的“碰撞前关联”，使得 $t \in (t_1, 2t_1)$ 内分子混沌假设彻底失效。换言之，失效的是将 Boltzmann 方程应用于反演初态这一前提，而非定理本身的推理。

</details>

**3.** 真实硬球气体的碰撞频率近似正比于分子速率 $v$。假设在弛豫时间近似中取速度依赖的弛豫时间 $\tau(v) = \ell/v$（平均自由程 $\ell$ 为常数），考察无宏观流动（$\mathbf{u} = \mathbf{0}$）且仅沿 $x$ 方向存在缓变温度梯度 $\mathrm{d}T/\mathrm{d}x$ 的定态气体。(a) 为保证净粒子流 $J_x = 0$，密度梯度与温度梯度需满足什么关系？此时压强是否仍处处均匀？说明背后的物理缺陷；(b) 在该条件下算出此模型给出的热导率 $\kappa$。

<details markdown="1"><summary>点击显示答案</summary>

(a) 设 $\frac{1}{n}\frac{\mathrm{d}n}{\mathrm{d}x} = \frac{\alpha}{T}\frac{\mathrm{d}T}{\mathrm{d}x}$（$\alpha$ 为待定常数），则

$$\frac{\partial f_0}{\partial x} = \left(\alpha - \frac{3}{2} + \frac{m v^2}{2 k_B T}\right)\frac{1}{T}\frac{\mathrm{d}T}{\mathrm{d}x}\,f_0, \qquad \delta f = -\frac{\ell v_x}{v}\left(\alpha - \frac{3}{2} + \frac{m v^2}{2 k_B T}\right)\frac{1}{T}\frac{\mathrm{d}T}{\mathrm{d}x}\,f_0$$

利用三维 Maxwell 分布的奇数次速率矩公式（记 $\bar{v} = \sqrt{\frac{8 k_B T}{\pi m}}$）：

$$\langle v^s \rangle_0 = \frac{2}{\sqrt{\pi}}\left(\frac{2 k_B T}{m}\right)^{s/2}\Gamma\!\left(\frac{s+3}{2}\right) \implies \langle v \rangle_0 = \bar{v},\quad \langle v^3 \rangle_0 = \frac{4 k_B T}{m}\bar{v},\quad \langle v^5 \rangle_0 = 24\left(\frac{k_B T}{m}\right)^2\bar{v}$$

由各向同性，$\langle v_x^2 / v \rangle_0 = \frac{1}{3}\langle v \rangle_0 = \frac{1}{3}\bar{v}$，$\langle v_x^2 v \rangle_0 = \frac{1}{3}\langle v^3 \rangle_0 = \frac{4 k_B T}{3 m}\bar{v}$。令净粒子流为零：

$$J_x = \int v_x\,\delta f\,\mathrm{d}^3p = -\frac{\ell n}{T}\frac{\mathrm{d}T}{\mathrm{d}x}\left[\left(\alpha - \frac{3}{2}\right)\frac{\bar{v}}{3} + \frac{m}{2 k_B T}\cdot\frac{4 k_B T}{3 m}\bar{v}\right] = -\frac{\ell n\bar{v}}{3 T}\frac{\mathrm{d}T}{\mathrm{d}x}\left(\alpha + \frac{1}{2}\right) = 0$$

解得 $\alpha = -\frac{1}{2}$，即 $\frac{1}{n}\frac{\mathrm{d}n}{\mathrm{d}x} = -\frac{1}{2 T}\frac{\mathrm{d}T}{\mathrm{d}x}$（$n \propto T^{-1/2}$）。此时压强 $P = n k_B T \propto T^{1/2}$，**不再处处均匀**！其根源在于：当弛豫时间 $\tau(v)$ 显含速率时，朴素的 BGK 碰撞项 $-(f - f_0)/\tau(v)$ **不再满足局域动量守恒**（$\int \mathbf{p}\,\frac{\delta f}{\tau(v)}\,\mathrm{d}^3p \ne \mathbf{0}$），等效于引入了虚假的体阻尼力，从而必须靠非零压强梯度来抵消。

(b) 将 $\alpha = -\frac{1}{2}$ 代回 $\delta f$，并利用 $\langle v_x^2 v^3 \rangle_0 = \frac{1}{3}\langle v^5 \rangle_0 = 8\left(\frac{k_B T}{m}\right)^2\bar{v}$，计算热流：

$$q_x = \int \frac{1}{2}m v^2 v_x\,\delta f\,\mathrm{d}^3p = -\frac{\ell n}{T}\frac{\mathrm{d}T}{\mathrm{d}x}\cdot\frac{m}{2}\left[\frac{m}{2 k_B T}\langle v_x^2 v^3 \rangle_0 - 2\langle v_x^2 v \rangle_0\right]$$

代入矩值：

$$q_x = -\frac{\ell n}{T}\frac{\mathrm{d}T}{\mathrm{d}x}\left(2 k_B T\bar{v} - \frac{4}{3}k_B T\bar{v}\right) = -\frac{2}{3}n k_B\ell\bar{v}\,\frac{\mathrm{d}T}{\mathrm{d}x}$$

故该模型给出的热导率为 $\kappa = \frac{2}{3}n k_B\ell\bar{v} = \frac{4}{9}n c_V\ell\bar{v}$（其中单粒子定容热容 $c_V = \frac{3}{2}k_B$）。

</details>

**4.** 考虑质量为 $m$、电荷为 $q$ 的稀薄经典带电粒子气（数密度 $n$ 与温度 $T$ 均匀），置于微弱匀强静电场 $\mathbf{E}$ 中，粒子与背景中性介质发生弹性散射，弛豫时间为常数 $\tau$。用 Boltzmann 方程的弛豫时间近似求解定态分布函数偏移 $\delta f$，导出欧姆定律 $\mathbf{J} = \sigma\mathbf{E}$ 与电导率 $\sigma$，并结合第 6.4 节的扩散系数 $D$ 验证经典的 **Einstein 关系** $D/\mu_q = k_B T/q$（其中迁移率 $\mu_q \equiv \sigma/(n q)$）。

<details markdown="1"><summary>点击显示答案</summary>

空间均匀、定态且外力为 $\mathbf{F} = q\mathbf{E}$ 时，线性化 Boltzmann–RTA 方程为

$$q\mathbf{E}\cdot\nabla_{\mathbf{p}} f_0 = -\frac{\delta f}{\tau}$$

由于平衡分布 $f_0(\mathbf{p}) = n(2\pi m k_B T)^{-3/2}\exp\!\big(-\frac{p^2}{2 m k_B T}\big)$，其动量梯度为

$$\nabla_{\mathbf{p}} f_0 = -\frac{\mathbf{p}}{m k_B T}f_0 = -\frac{\mathbf{v}}{k_B T}f_0$$

代回即得分布函数的一阶偏移：

$$\delta f(\mathbf{p}) = \frac{q\tau}{k_B T}(\mathbf{E}\cdot\mathbf{v})\,f_0(\mathbf{p})$$

由此计算电流密度 $\mathbf{J} = q\int \mathbf{v}\,\delta f\,\mathrm{d}^3p$ 的第 $i$ 分量：

$$J_i = \frac{q^2\tau}{k_B T} E_j \int v_i v_j f_0\,\mathrm{d}^3p = \frac{q^2\tau}{k_B T} E_j \cdot n\frac{k_B T}{m}\delta_{ij} = \frac{n q^2\tau}{m} E_i$$

即 $\mathbf{J} = \sigma\mathbf{E}$，电导率与迁移率分别为

$$\sigma = \frac{n q^2\tau}{m}, \qquad \mu_q \equiv \frac{\sigma}{n q} = \frac{q\tau}{m}$$

与第 6.4 节求得的扩散系数 $D = \frac{k_B T\tau}{m}$ 相除，弛豫时间 $\tau$ 与质量 $m$ 同时消去，精确给出 Einstein 关系：

$$\frac{D}{\mu_q} = \frac{k_B T\tau / m}{q\tau / m} = \frac{k_B T}{q}$$

这一“扩散（热涨落）与迁移率（外场耗散响应）之比仅取决于 $k_B T$”的普适关系，正是第 27 章涨落–耗散定理的最早原型。

</details>

**5.** 在量子稀薄气体中，记 $f(\mathbf{r}, \mathbf{p}, t)$ 为单个相格 $h^3$ 内的平均占据数。计及费米子的 Pauli 阻塞（上号 $-$）或玻色子的受激散射增强（下号 $+$），Boltzmann 碰撞项推广为 **Uehling–Uhlenbeck 碰撞积分**：

$$\left(\frac{\partial f_1}{\partial t}\right)_{\mathrm{coll}} = \int \mathrm{d}^3p_2\,\mathrm{d}^3p_1'\,\mathrm{d}^3p_2'\,W(1, 2 \leftrightarrow 1', 2')\Big[f_1' f_2'(1 \mp f_1)(1 \mp f_2) - f_1 f_2(1 \mp f_1')(1 \mp f_2')\Big]$$

定义量子 $H$-泛函（上号对应费米子，下号对应玻色子）：

$$H_q(t) \equiv \int \Big[f\ln f \pm (1 \mp f)\ln(1 \mp f)\Big]\frac{\mathrm{d}^3r\,\mathrm{d}^3p}{h^3}$$

证明 $\mathrm{d}H_q/\mathrm{d}t \le 0$，并由等号成立条件直接导出 Fermi–Dirac 与 Bose–Einstein 平衡分布。

<details markdown="1"><summary>点击显示答案</summary>

首先对被积函数关于 $f$ 求导：
- 费米子（上号）：$\frac{\mathrm{d}}{\mathrm{d}f}\big[f\ln f + (1 - f)\ln(1 - f)\big] = (\ln f + 1) - (\ln(1 - f) + 1) = \ln\frac{f}{1 - f}$；
- 玻色子（下号）：$\frac{\mathrm{d}}{\mathrm{d}f}\big[f\ln f - (1 + f)\ln(1 + f)\big] = (\ln f + 1) - (\ln(1 + f) + 1) = \ln\frac{f}{1 + f}$。

两种情形统一写为 $\ln\frac{f}{1 \mp f}$。对孤立体系（漂移项化为全散度并积分为零），有

$$\frac{\mathrm{d}H_q}{\mathrm{d}t} = \int \frac{\mathrm{d}^3r\,\mathrm{d}^3p_1}{h^3}\,\ln\!\left(\frac{f_1}{1 \mp f_1}\right)\left(\frac{\partial f_1}{\partial t}\right)_{\mathrm{coll}}$$

记 $A \equiv f_1' f_2'(1 \mp f_1)(1 \mp f_2) \gt 0$，$B \equiv f_1 f_2(1 \mp f_1')(1 \mp f_2') \gt 0$。代入 Uehling–Uhlenbeck 碰撞积分，重复第 4.2 节的四重变量置换 $(1 \leftrightarrow 2)$ 与 $(1, 2 \leftrightarrow 1', 2')$ 并取平均，利用对数运算法则：

$$\ln\frac{f_1}{1 \mp f_1} + \ln\frac{f_2}{1 \mp f_2} - \ln\frac{f_1'}{1 \mp f_1'} - \ln\frac{f_2'}{1 \mp f_2'} = \ln\frac{f_1 f_2(1 \mp f_1')(1 \mp f_2')}{f_1' f_2'(1 \mp f_1)(1 \mp f_2)} = \ln\frac{B}{A}$$

立即得到

$$\frac{\mathrm{d}H_q}{\mathrm{d}t} = \frac{1}{4}\int \frac{\mathrm{d}^3r\,\mathrm{d}^3p_1\,\mathrm{d}^3p_2\,\mathrm{d}^3p_1'\,\mathrm{d}^3p_2'}{h^3}\,W(1, 2 \leftrightarrow 1', 2')\,(A - B)\ln\frac{B}{A} \le 0$$

因 $(A - B)\ln(B/A) \le 0$ 恒成立，量子 $H$-定理得证（且 $-k_B H_q$ 精确等于 [第 12 章](12-quantum-statistics.md) 的量子理想气体熵）。

等号成立当且仅当 $A = B$，即

$$\ln\frac{f_1}{1 \mp f_1} + \ln\frac{f_2}{1 \mp f_2} = \ln\frac{f_1'}{1 \mp f_1'} + \ln\frac{f_2'}{1 \mp f_2'}$$

故 $\ln\frac{f}{1 \mp f}$ 必为碰撞不变量的线性组合。在静止参考系（$\mathbf{u} = \mathbf{0}$）下，写成 $\ln\frac{f}{1 \mp f} = -\beta(\varepsilon - \mu)$（其中 $\varepsilon = p^2/(2m)$），解出 $f$：

$$\frac{f}{1 \mp f} = \mathrm{e}^{-\beta(\varepsilon - \mu)} \implies f(\varepsilon) = \frac{1}{\mathrm{e}^{\beta(\varepsilon - \mu)} \pm 1}$$

上号 $+$ 为 Fermi–Dirac 分布，下号 $-$ 为 Bose–Einstein 分布。

</details>

## 参考

- K. Huang, *Statistical Mechanics*, 2nd ed., Chapters 3–5（Boltzmann 方程、$H$-定理、流体力学守恒律与 Chapman–Enskog 展开的经典标准推导）
- R. K. Pathria & P. D. Beale, *Statistical Mechanics*, 4th ed., Chapter 14（BBGKY 层次与弛豫时间近似输运系数计算）
- M. Kardar, *Statistical Physics of Particles*, Chapter 3（从 Liouville 方程经 BBGKY 到 Boltzmann 方程、流体力学矩方程的精炼现代讲法）
- D. V. Schroeder, *An Introduction to Thermal Physics*, Section 1.7（稀薄气体黏滞、热导与扩散的初等平均自由程图像对照）
- J. L. Lebowitz, *Statistical mechanics: A selective review of two central issues*, Rev. Mod. Phys. **71**, S346 (1999)（分子混沌假设、Boltzmann 熵与时间之箭的深入评述）
- 本仓库相关笔记：[第 9 章：经典理想气体](09-classical-ideal-gas.md)、[第 12 章：量子统计](12-quantum-statistics.md)、[第 19 章：不可逆性与时间之箭](19-irreversibility-arrow-of-time.md)、[理论力学第 10 章：正则变换与辛几何](../../classical-mechanics/docs/10-canonical-transformations-symplectic.md)、[凝聚态书第 3 章：自由电子气](../../condensed-matter/docs/03-free-electron-gas.md)
