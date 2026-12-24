# 经典场引子：从离散弹簧链到连续场论

> 路线图位置：第 3 部分（深入与现代）· 第 15 章（全书收官）
> 前置知识：第 5 章（[最小作用量原理](05-least-action-principle.md)）、第 6 章（[对称性与守恒律](06-noether-theorem.md)）、第 7 章（小振动与耦合振子链）、第 9 章（[哈密顿方程与 Poisson 括号](09-hamilton-equations-poisson-brackets.md)）；第 12 章（[约束系统与 Dirac 理论](12-constraints-dirac-theory.md)）仅在薛定谔场注记中呼应。
> 学习目标：会从一维弹簧质点链取 $a\to 0$ 的连续极限，导出弹性弦的拉氏量密度；掌握泛函导数的定义与分部积分法则，由 $\delta S=0$ 导出经典场的 Euler–Lagrange 方程；建立场的哈密顿形式与等时 Poisson 括号；掌握非相对论形式的场论 Noether 定理，从时空平移与内禀 $U(1)$ 对称性导出能量流、动量流（应力）与粒子数流的局域连续性方程；看清理论力学如何经由连续场通向电动力学、凝聚态与相对论场论。

---

**单位约定**：本章保留通常国际单位制（质量、长度、时间、张力各带真实量纲；薛定谔场中显式保留 $\hbar$），不取自然单位 $\hbar=c=1$，也不引入四维相对论协变记号。相对论四维场论见 [QFT 书经典场论](../../qft-sm/docs/stage-03-relativistic-qm/02-lagrangian-field-theory.md)。

## 1. 一句话总结

**经典场论不是一套新力学，而是把离散质点系的指标 $i$ 换成连续空间标签 $x$、把广义坐标 $q_i(t)$ 换成每个空间点上的场值 $\phi(x,t)$ 后的无穷自由度分析力学：最小作用量原理升格为泛函变分，Legendre 变换与 Poisson 括号升格为密度与 $\delta(x-y)$ 代数，而 Noether 定理从全局守恒量 $\mathrm{d}Q/\mathrm{d}t=0$ 精炼为局域连续性方程 $\partial_t\rho + \partial_x j = 0$——这是经典力学向电动力学、凝聚态低能有效理论与量子场论递出的最后一根接力棒。**

## 2. 从离散到连续：弹簧质点链的连续极限

### 2.1 一维弹簧质点链回顾

在第 7 章的小振动中，我们研究过由 $N$ 个质量均为 $m$、平衡间距为 $a$ 的质点组成的一维均匀链。相邻质点由劲度系数为 $k_s$ 的弹簧相连，第 $i$ 个质点偏离其平衡位置 $x_i = i a$ 的位移记为 $q_i(t)$（无论是纵向拉伸还是张紧弦上的小幅横向振动，在二次型小振动近似下都具有相同的结构）。系统的拉氏量是标准的动能减势能：

$$L = \sum_{i=1}^{N}\left[\frac{1}{2}m\dot{q}_i^{\,2} - \frac{1}{2}k_s(q_{i+1}-q_i)^2\right].$$

由离散系统的 Euler–Lagrange 方程 $\frac{\mathrm{d}}{\mathrm{d}t}\frac{\partial L}{\partial\dot{q}_i} - \frac{\partial L}{\partial q_i} = 0$，立即得到 $N$ 个耦合的常微分方程：

$$m\ddot{q}_i = k_s\left(q_{i+1} - 2q_i + q_{i-1}\right).$$

### 2.2 尺度标度与 $a\to 0$ 连续极限

现在让质点排布越来越密、间距 $a\to 0$，同时质点数 $N\to\infty$，使总长度 $\ell = Na$ 保持有限。为了得到有意义的宏观连续介质，微观参数 $(m, k_s)$ 不能固定不变，而必须按长度标度缩放，以保持宏观的**线质量密度** $\mu$ 与**张力（或一维弹性模量）** $\tau$ 为有限常数：

$$\mu \equiv \frac{m}{a} = \text{const}, \qquad \tau \equiv k_s a = \text{const}.$$

直观上看，$N$ 段相同的弹簧串联时总等效劲度为 $k_s/N = (k_s a)/\ell = \tau/\ell$，因此切得越细，每小段弹簧必须越硬（$k_s = \tau/a$），而每颗质点必须越轻（$m = \mu a$），整根弦的总质量 $\mu\ell$ 与整体弹性才保持不变。

在这一极限下，离散指标 $i$ 变成连续空间坐标 $x = ia$，离散广义坐标集合 $\{q_i(t)\}$ 变成二元函数：

$$q_i(t) \;\longrightarrow\; \phi(x,t).$$

当场 $\phi(x,t)$ 随空间平滑变化（变化特征尺度远大于 $a$）时，相邻位移差按 Taylor 展开为

$$q_{i+1}(t) - q_i(t) = \phi(x+a, t) - \phi(x,t) = a\,\partial_x\phi(x,t) + O(a^2).$$

把 $m=\mu a$、$k_s=\tau/a$ 代入离散拉氏量，把因子 $a$ 单独提取出来：

$$L = \sum_{i=1}^{N} a\left[\frac{1}{2}\mu\dot{q}_i^{\,2} - \frac{1}{2}\tau\left(\frac{q_{i+1}-q_i}{a}\right)^2\right].$$

取 $a\to 0$，黎曼和 $\sum_i a(\cdots)$ 变为空间积分 $\int\mathrm{d}x(\cdots)$，自然长出**弹性弦的拉氏量密度** $\mathcal{L}$：

$$\boxed{\;L = \int \mathrm{d}x\,\mathcal{L}(\phi, \partial_t\phi, \partial_x\phi), \qquad \mathcal{L} = \frac{1}{2}\mu(\partial_t\phi)^2 - \frac{1}{2}\tau(\partial_x\phi)^2.\;}$$

对离散运动方程两边同除以 $a$ 再取极限：

$$\mu\,\partial_t^2\phi = \lim_{a\to 0}\tau\,\frac{\phi(x+a,t) - 2\phi(x,t) + \phi(x-a,t)}{a^2} = \tau\,\partial_x^2\phi,$$

这就得到一维波动方程 $\partial_t^2\phi - c_s^2\partial_x^2\phi = 0$，波速 $c_s = \sqrt{\tau/\mu}$。

### 2.3 观念跃迁：离散力学与连续场论词典

这一步蕴含着整个物理学最关键的一次视角转换：**在质点力学里，空间位置 $x(t)$ 是待求的动力学变量，时间 $t$ 是唯一自变量；在场论里，空间坐标 $x$ 降格为与 $t$ 并列的参数标签（取代了离散编号 $i$），真正扮演广义坐标的是空间每一点 $x$ 上的场值 $\phi(x,t)$。**

| 离散质点系（有限自由度） | 连续经典场（无穷自由度） | 过渡关系（$a\to 0$） |
| :--- | :--- | :--- |
| 离散标签 $i \in \{1,\dots,N\}$ | 连续空间坐标 $x$（或 $\mathbf{r}$） | $x = ia$ |
| 广义坐标 $q_i(t)$ | 场变量 $\phi(x,t)$ | $q_i(t) \to \phi(x,t)$ |
| 广义速度 $\dot{q}_i(t)$ | 场的时间导数 $\partial_t\phi(x,t)$ | $\dot{q}_i(t) \to \dot{\phi}(x,t)$ |
| 相邻差分 $(q_{i+1}-q_i)/a$ | 场的空间梯度 $\partial_x\phi(x,t)$ | Taylor 展开首项 |
| 求和 $\sum_i a$ | 空间积分 $\int\mathrm{d}x$ | 黎曼和极限 |
| 拉氏量 $L(q,\dot{q},t)$ | 拉氏量密度 $\mathcal{L}(\phi,\partial_t\phi,\partial_x\phi)$ | $L = \int\mathrm{d}x\,\mathcal{L}$ |
| Kronecker 符号 $\delta_{ij}/a$ | Dirac 广义函数 $\delta(x-y)$ | $\sum_j a(\delta_{ij}/a)f_j = f_i \to \int\mathrm{d}y\,\delta(x-y)f(y)=f(x)$ |
| 偏导数 $\frac{1}{a}\frac{\partial}{\partial q_i}$ | 泛函导数 $\frac{\delta}{\delta\phi(x)}$ | 见第 3 节 |

连续极限的适用边界也很清楚：当扰动波长 $\lambda$ 远大于晶格常数 $a$ 时，连续场描述极其精确；一旦 $\lambda \sim a$，离散晶格的色散效应显现（见自检 1），系统回到凝聚态晶格振动的布里渊区物理。上述构造可毫不费力地推广到三维空间与多分量场 $\phi_a(\mathbf{r},t)$（$a=1,\dots,M$）：只需将 $\mathrm{d}x$ 换为 $\mathrm{d}^3r$，$\partial_x\phi$ 换为 $\nabla\phi_a$。

## 3. 泛函导数与经典场的 Euler–Lagrange 方程

### 3.1 泛函与泛函导数

对有限维系统，函数 $F(q_1,\dots,q_N)$ 的一阶变分为 $\delta F = \sum_i \frac{\partial F}{\partial q_i}\delta q_i$。若改写为 $\sum_i a\left(\frac{1}{a}\frac{\partial F}{\partial q_i}\right)\delta q_i$ 并令 $a\to 0$，函数 $F$ 变成**泛函** $F[\phi]$（吃进一整个函数 $\phi(x)$，吐出一个实数），其一阶变分定义为

$$\delta F[\phi] \equiv F[\phi + \delta\phi] - F[\phi] + O(\delta\phi^2) = \int \mathrm{d}x\,\frac{\delta F}{\delta\phi(x)}\,\delta\phi(x).$$

系数 $\frac{\delta F}{\delta\phi(x)}$ 称为 $F[\phi]$ 在点 $x$ 处对 $\phi$ 的**泛函导数**（functional derivative）。等价地，取局部尖峰扰动 $\delta\phi(y) = \varepsilon\,\delta(y-x)$，即得操作定义：

$$\frac{\delta F}{\delta\phi(x)} = \lim_{\varepsilon\to 0}\frac{F[\phi(y) + \varepsilon\,\delta(y-x)] - F[\phi(y)]}{\varepsilon}.$$

三条最常用的运算法则：

1. **基本恒等式**：视 $\phi(y) = \int\mathrm{d}z\,\delta(y-z)\phi(z)$ 为泛函，立得
   $$\frac{\delta\phi(y)}{\delta\phi(x)} = \delta(y-x).$$
2. **链式与乘积法则**：泛函导数满足普通导数的线性性、乘积法则与链式法则。
3. **局域积分泛函的分部积分法则**：对仅含场及其一阶空间导数的局域泛函 $F[\phi] = \int_{x_1}^{x_2}\mathrm{d}y\,f\big(\phi(y), \partial_y\phi(y)\big)$，当 $\delta\phi$ 在边界 $x_1, x_2$ 为零时，
   $$\delta F = \int_{x_1}^{x_2}\mathrm{d}y\left[\frac{\partial f}{\partial\phi}\delta\phi + \frac{\partial f}{\partial(\partial_y\phi)}\partial_y(\delta\phi)\right] = \int_{x_1}^{x_2}\mathrm{d}y\left[\frac{\partial f}{\partial\phi} - \partial_y\!\left(\frac{\partial f}{\partial(\partial_y\phi)}\right)\right]\delta\phi(y),$$
   由此直接读出

$$\boxed{\;\frac{\delta F}{\delta\phi(x)} = \frac{\partial f}{\partial\phi(x)} - \frac{\partial}{\partial x}\!\left(\frac{\partial f}{\partial(\partial_x\phi(x))}\right).\;}$$

### 3.2 最小作用量原理导出场的运动方程

将第 5 章的 Hamilton 作用量写成时空二重积分（这里先写一维空间，三维完全类比）：

$$S[\phi] = \int_{t_1}^{t_2}\mathrm{d}t\,L = \int_{t_1}^{t_2}\mathrm{d}t\int_{x_1}^{x_2}\mathrm{d}x\,\mathcal{L}\big(\phi, \partial_t\phi, \partial_x\phi\big).$$

给场施加任意微小变分 $\phi(x,t) \to \phi(x,t) + \delta\phi(x,t)$，要求 $\delta\phi$ 在时间端点 $t_1,t_2$ 和空间边界 $x_1,x_2$ 上为零。计算 $\delta S$ 并分别对 $t$ 与 $x$ 做分部积分：

$$\begin{aligned}
\delta S &= \int_{t_1}^{t_2}\mathrm{d}t\int_{x_1}^{x_2}\mathrm{d}x\left[\frac{\partial\mathcal{L}}{\partial\phi}\,\delta\phi + \frac{\partial\mathcal{L}}{\partial(\partial_t\phi)}\,\partial_t(\delta\phi) + \frac{\partial\mathcal{L}}{\partial(\partial_x\phi)}\,\partial_x(\delta\phi)\right] \\
&= \int_{t_1}^{t_2}\mathrm{d}t\int_{x_1}^{x_2}\mathrm{d}x\left[\frac{\partial\mathcal{L}}{\partial\phi} - \partial_t\!\left(\frac{\partial\mathcal{L}}{\partial(\partial_t\phi)}\right) - \partial_x\!\left(\frac{\partial\mathcal{L}}{\partial(\partial_x\phi)}\right)\right]\delta\phi + \text{边界项}.
\end{aligned}$$

边界项形如 $\int\mathrm{d}x\left[\frac{\partial\mathcal{L}}{\partial(\partial_t\phi)}\delta\phi\right]_{t_1}^{t_2} + \int\mathrm{d}t\left[\frac{\partial\mathcal{L}}{\partial(\partial_x\phi)}\delta\phi\right]_{x_1}^{x_2}$。在固定边界条件 $\delta\phi=0$ 下边界项消失（顺带注意：若弦端可以自由滑动、不固定 $\delta\phi$，则要求边界项自身为零，给出**自然边界条件** $\frac{\partial\mathcal{L}}{\partial(\partial_x\phi)}\big\rvert_{x_1,x_2} = 0$，对弹性弦即端面斜率为零 $\partial_x\phi=0$）。

由于区域内部 $\delta\phi(x,t)$ 任意，最小作用量原理 $\delta S / \delta\phi(x,t) = 0$ 给出**经典场的 Euler–Lagrange 方程**（在三维空间中对每个独立场分量 $\phi_a$）：

$$\boxed{\;\frac{\partial}{\partial t}\!\left(\frac{\partial\mathcal{L}}{\partial(\partial_t\phi_a)}\right) + \nabla\cdot\!\left(\frac{\partial\mathcal{L}}{\partial(\nabla\phi_a)}\right) - \frac{\partial\mathcal{L}}{\partial\phi_a} = 0.\;}$$

与质点力学的 $\frac{\mathrm{d}}{\mathrm{d}t}\frac{\partial L}{\partial\dot{q}_i} - \frac{\partial L}{\partial q_i} = 0$ 相比，唯一新增的是空间散度项 $\nabla\cdot\frac{\partial\mathcal{L}}{\partial(\nabla\phi_a)}$——这正是相邻点耦合的微分体现。此外，与力学中 $L \to L + \mathrm{d}f/\mathrm{d}t$ 不改变运动方程完全平行，**给 $\mathcal{L}$ 加上任意时空全散度 $\partial_t\Lambda^t + \nabla\cdot\mathbf{\Lambda}$ 只贡献边界项，不改变场的运动方程**。

### 3.3 两个典型例子：有基底弹性弦与薛定谔场

**例 1（弹性弦与弹性基底）**：在弹性弦的每一小段再挂上劲度密度为 $\kappa$ 的竖直回复弹簧，拉氏量密度为

$$\mathcal{L} = \frac{1}{2}\mu(\partial_t\phi)^2 - \frac{1}{2}\tau(\partial_x\phi)^2 - \frac{1}{2}\kappa\phi^2.$$

计算三项偏导：$\frac{\partial\mathcal{L}}{\partial(\partial_t\phi)} = \mu\partial_t\phi$，$\frac{\partial\mathcal{L}}{\partial(\partial_x\phi)} = -\tau\partial_x\phi$，$\frac{\partial\mathcal{L}}{\partial\phi} = -\kappa\phi$。代入 Euler–Lagrange 方程得

$$\mu\,\partial_t^2\phi - \tau\,\partial_x^2\phi + \kappa\phi = 0.$$

当 $\kappa=0$ 时回到一维波动方程；当 $\kappa\gt 0$ 时，平面波解 $\phi \propto \mathrm{e}^{\mathrm{i}(kx-\omega t)}$ 满足带隙色散关系 $\omega^2 = c_s^2 k^2 + \omega_0^2$（$\omega_0 = \sqrt{\kappa/\mu}$）。这正是相对论 Klein–Gordon 方程的非相对论力学原型——质量项 $m^2$ 扮演的正是每点向平衡位置拉回的内禀弹簧。

**例 2（非相对论薛定谔场）**：将三维波函数 $\psi(\mathbf{r},t)$ 暂时当成一个**经典复标量场**，把 $\psi$ 与 $\psi^*$ 视为两个独立场变量，考虑拉氏量密度

$$\mathcal{L}_{\text{Sch}} = \mathrm{i}\hbar\psi^*\partial_t\psi - \frac{\hbar^2}{2m}\lvert\nabla\psi\rvert^2 - V(\mathbf{r})\lvert\psi\rvert^2.$$

对 $\psi^*$ 写 Euler–Lagrange 方程：$\frac{\partial\mathcal{L}_{\text{Sch}}}{\partial(\partial_t\psi^*)} = 0$，$\frac{\partial\mathcal{L}_{\text{Sch}}}{\partial(\nabla\psi^*)} = -\frac{\hbar^2}{2m}\nabla\psi$，$\frac{\partial\mathcal{L}_{\text{Sch}}}{\partial\psi^*} = \mathrm{i}\hbar\partial_t\psi - V\psi$，立得

$$\mathrm{i}\hbar\partial_t\psi = -\frac{\hbar^2}{2m}\nabla^2\psi + V(\mathbf{r})\psi.$$

对 $\psi$ 变分则自动给出其复共轭方程（见自检 5）。含时薛定谔方程本身就是某个非相对论经典场论的 Euler–Lagrange 方程！这也是多体物理与量子场论中“二次量子化”（把 $\psi$ 场再量子化为算符场）的逻辑起点。

## 4. 场的哈密顿形式与场论版 Poisson 括号

### 4.1 共轭动量密度与哈密顿密度

在离散链中，第 $i$ 个质点的正则动量为 $p_i = \partial L / \partial\dot{q}_i$。取连续极限时，单个质点的动量按 $a$ 趋于零，有限的物理量是**正则共轭动量密度** $\pi(x,t) \equiv \lim_{a\to 0} p_i/a$：

$$\boxed{\;\pi(x,t) \equiv \frac{\delta L}{\delta\dot{\phi}(x,t)} = \frac{\partial\mathcal{L}}{\partial\dot{\phi}(x,t)}.\;}$$

这里沿用 $\dot{\phi}\equiv\partial_t\phi$。对多分量场 $\phi_a$，每个场各配一个共轭动量密度 $\pi_a = \partial\mathcal{L}/\partial\dot{\phi}_a$。通过 Legendre 变换，离散哈密顿量 $H = \sum_i p_i\dot{q}_i - L = \sum_i a\left(\frac{p_i}{a}\dot{q}_i\right) - \int\mathrm{d}x\,\mathcal{L}$ 过渡为空间积分：

$$\boxed{\;H[\phi,\pi] = \int\mathrm{d}x\,\mathcal{H}\big(\phi,\partial_x\phi,\pi\big), \qquad \mathcal{H} \equiv \pi\dot{\phi} - \mathcal{L}.\;}$$

反解 $\dot{\phi}$ 为 $\pi$ 的函数要求 $\frac{\partial^2\mathcal{L}}{\partial\dot{\phi}^2}$ 非零（多场时 Hessian 可逆）。对弹性弦 $\mathcal{L} = \frac{1}{2}\mu\dot{\phi}^2 - \frac{1}{2}\tau(\partial_x\phi)^2$：

$$\pi = \mu\dot{\phi} \;\Longrightarrow\; \dot{\phi} = \frac{\pi}{\mu}, \qquad \mathcal{H} = \frac{\pi^2}{2\mu} + \frac{1}{2}\tau(\partial_x\phi)^2.$$

可见 $\mathcal{H}$ 正是单位长度的机械能（动能密度加弹性势能密度）。顺带一提：若 $\mathcal{L}$ 对时间导数只是一次的（如薛定谔场 $\mathcal{L}_{\text{Sch}}$），则 $\pi_\psi = \mathrm{i}\hbar\psi^*$、$\pi_{\psi^*}=0$ 中都不含速度，Hessian 退化，相空间出现第 12 章所讲的**第二类约束**（见自检 5）。

### 4.2 场的哈密顿方程

在固定时刻 $t$，对 $H[\phi,\pi]$ 取一般变分。一方面按泛函导数定义有

$$\delta H = \int\mathrm{d}x\left(\frac{\delta H}{\delta\phi(x)}\delta\phi(x) + \frac{\delta H}{\delta\pi(x)}\delta\pi(x)\right).$$

另一方面从 $H = \int\mathrm{d}x\,(\pi\dot{\phi} - \mathcal{L})$ 直接变分，利用 $\pi = \partial\mathcal{L}/\partial\dot{\phi}$ 消去 $\delta\dot{\phi}$ 项，并对 $\partial_x(\delta\phi)$ 分部积分（假定边界项为零）：

$$\delta H = \int\mathrm{d}x\left[\dot{\phi}\,\delta\pi - \frac{\partial\mathcal{L}}{\partial\phi}\,\delta\phi - \frac{\partial\mathcal{L}}{\partial(\partial_x\phi)}\,\partial_x(\delta\phi)\right] = \int\mathrm{d}x\left[\dot{\phi}\,\delta\pi - \left(\frac{\partial\mathcal{L}}{\partial\phi} - \partial_x\frac{\partial\mathcal{L}}{\partial(\partial_x\phi)}\right)\delta\phi\right].$$

由场的 Euler–Lagrange 方程，括号内恰好等于 $\partial_t\!\left(\frac{\partial\mathcal{L}}{\partial\dot{\phi}}\right) = \dot{\pi}$。比较两次变分中 $\delta\pi$ 与 $\delta\phi$ 的系数，即得**场的正则哈密顿方程**：

$$\boxed{\;\dot{\phi}(x,t) = \frac{\delta H}{\delta\pi(x,t)}, \qquad \dot{\pi}(x,t) = -\frac{\delta H}{\delta\phi(x,t)}.\;}$$

其中 $\frac{\delta H}{\delta\phi} = \frac{\partial\mathcal{H}}{\partial\phi} - \partial_x\frac{\partial\mathcal{H}}{\partial(\partial_x\phi)}$（三维换为 $-\nabla\cdot\frac{\partial\mathcal{H}}{\partial(\nabla\phi)}$）。立即用弹性弦检验：

$$\dot{\phi} = \frac{\partial\mathcal{H}}{\partial\pi} = \frac{\pi}{\mu}, \qquad \dot{\pi} = -\left(0 - \partial_x(\tau\partial_x\phi)\right) = \tau\partial_x^2\phi \;\Longrightarrow\; \mu\ddot{\phi} = \tau\partial_x^2\phi.$$

二阶波动方程拆成了相空间 $(\phi,\pi)$ 上的一阶演化方程组。

### 4.3 场论版 Poisson 括号与量子化入口

回顾第 9 章的离散 Poisson 括号 $\{F,G\} = \sum_i\left(\frac{\partial F}{\partial q_i}\frac{\partial G}{\partial p_i} - \frac{\partial F}{\partial p_i}\frac{\partial G}{\partial q_i}\right)$。注意连续极限下两个偏导数的标度不同：因为 $\delta F = \sum_i\frac{\partial F}{\partial q_i}\delta q_i \to \int\mathrm{d}z\,\frac{\delta F}{\delta\phi(z)}\delta\phi(z)$，有 $\frac{\partial F}{\partial q_i} \to a\frac{\delta F}{\delta\phi(x_i)}$；而 $p_i = a\pi(x_i)$ 导致 $\delta p_i = a\,\delta\pi(x_i)$，故 $\sum_i\frac{\partial F}{\partial p_i}\delta p_i = \sum_i a\frac{\partial F}{\partial p_i}\delta\pi(x_i) \to \int\mathrm{d}z\,\frac{\delta F}{\delta\pi(z)}\delta\pi(z)$，即 $\frac{\partial F}{\partial p_i} \to \frac{\delta F}{\delta\pi(x_i)}$（不带额外因子 $a$！）。两项相乘恰好凑出一个 $\sum_i a \to \int\mathrm{d}z$：

$$\boxed{\;\{F, G\} \equiv \int\mathrm{d}z\left(\frac{\delta F}{\delta\phi(z,t)}\frac{\delta G}{\delta\pi(z,t)} - \frac{\delta F}{\delta\pi(z,t)}\frac{\delta G}{\delta\phi(z,t)}\right).\;}$$

这是一个**等时（equal-time）**括号：两个泛函在同一时刻 $t$ 取值。将 $F = \phi(x,t)$ 与 $G = \pi(y,t)$ 代入，利用 $\frac{\delta\phi(x)}{\delta\phi(z)}=\delta(x-z)$、$\frac{\delta\pi(y)}{\delta\pi(z)}=\delta(y-z)$ 及交叉导数为零，立即得到**基本正则等时 Poisson 括号**：

$$\boxed{\;\{\phi(x,t), \pi(y,t)\} = \delta(x-y), \qquad \{\phi(x,t), \phi(y,t)\} = \{\pi(x,t), \pi(y,t)\} = 0.\;}$$

任意不显含时间的场泛函 $F[\phi,\pi]$ 的时间演化仍由哈密顿量生成：

$$\frac{\mathrm{d}F}{\mathrm{d}t} = \int\mathrm{d}z\left(\frac{\delta F}{\delta\phi(z)}\dot{\phi}(z) + \frac{\delta F}{\delta\pi(z)}\dot{\pi}(z)\right) = \{F, H\}.$$

由此直接看到第 9 章“Poisson 括号 → 对易子”规则在场论里的延伸：把场和动量密度提升为算符，并按 $\{\,\cdot\,,\,\cdot\,\} \mapsto \frac{1}{\mathrm{i}\hbar}[\,\cdot\,,\,\cdot\,]$ 替换，即得自由标量场正则量子化的起点

$$[\hat{\phi}(x,t), \hat{\pi}(y,t)] = \mathrm{i}\hbar\,\delta(x-y).$$

## 5. 场论版 Noether 定理（非相对论写法）：局域连续性方程

### 5.1 从全局守恒到局域连续性方程

在有限自由度力学中，Noether 定理给出一个全局守恒量 $\mathrm{d}Q/\mathrm{d}t = 0$。在连续场论中，由于相互作用是**局域的**（$\mathcal{L}$ 只依赖同一点上的场及其导数），守恒律以更强的形式出现——**局域连续性方程**：

$$\partial_t\rho + \partial_x j = 0 \qquad (\text{三维：}\partial_t\rho + \nabla\cdot\mathbf{j} = 0).$$

对任意空间区间 $[a,b]$ 积分得 $\frac{\mathrm{d}}{\mathrm{d}t}\int_a^b \rho\,\mathrm{d}x = j(a,t) - j(b,t)$：区间内“荷”的增加率严格等于从边界净流入的通量。物理含义极其深刻——**守恒荷不能在一处凭空消失、同时在远处凭空出现，只能连续地流过中间空间**。当系统在无穷远处满足场衰减条件（$j(\pm\infty,t)=0$）时，总荷 $Q(t) = \int_{-\infty}^{+\infty}\rho(x,t)\,\mathrm{d}x$ 才随之全局守恒：$\mathrm{d}Q/\mathrm{d}t = 0$。

### 5.2 非相对论推导

考虑单参数无穷小连续变换 $\phi_a(x,t) \to \phi_a(x,t) + \varepsilon\,\delta\phi_a(x,t)$。若它是一个**对称性**，则拉氏量密度在变换下最多相差一个时空全散度（这样作用量只变边界项，运动方程不变）：

$$\delta\mathcal{L} = \varepsilon\left(\partial_t K^t + \partial_x K^x\right).$$

另一方面，按链式法则直接计算 $\delta\mathcal{L}$（先不假设运动方程）：

$$\delta\mathcal{L} = \varepsilon\sum_a\left[\frac{\partial\mathcal{L}}{\partial\phi_a}\delta\phi_a + \frac{\partial\mathcal{L}}{\partial(\partial_t\phi_a)}\partial_t(\delta\phi_a) + \frac{\partial\mathcal{L}}{\partial(\partial_x\phi_a)}\partial_x(\delta\phi_a)\right].$$

在真实场构型（在壳）上，用 Euler–Lagrange 方程把第一项的 $\frac{\partial\mathcal{L}}{\partial\phi_a}$ 替换为 $\partial_t\frac{\partial\mathcal{L}}{\partial(\partial_t\phi_a)} + \partial_x\frac{\partial\mathcal{L}}{\partial(\partial_x\phi_a)}$，按乘积法则合并即得

$$\delta\mathcal{L} = \varepsilon\,\partial_t\!\left(\sum_a\frac{\partial\mathcal{L}}{\partial(\partial_t\phi_a)}\delta\phi_a\right) + \varepsilon\,\partial_x\!\left(\sum_a\frac{\partial\mathcal{L}}{\partial(\partial_x\phi_a)}\delta\phi_a\right).$$

与对称性条件 $\delta\mathcal{L} = \varepsilon(\partial_t K^t + \partial_x K^x)$ 联立并消去 $\varepsilon$，即得**非相对论场论 Noether 定理**：

$$\boxed{\;\partial_t\rho + \partial_x j = 0, \qquad \rho \equiv \sum_a\frac{\partial\mathcal{L}}{\partial(\partial_t\phi_a)}\delta\phi_a - K^t, \qquad j \equiv \sum_a\frac{\partial\mathcal{L}}{\partial(\partial_x\phi_a)}\delta\phi_a - K^x.\;}$$

三维空间只需将 $\partial_x \to \nabla$、$j \to \mathbf{j}$、$K^x \to \mathbf{K}$。下面用三个核心实例展示这台机器如何一口气吐出物理中最重要的守恒流。

### 5.3 时间平移对称性：能量密度与能流密度

对时间平移 $\phi(x,t) \to \phi(x,t+\varepsilon) \approx \phi + \varepsilon\,\partial_t\phi$，有 $\delta\phi = \partial_t\phi$。若 $\mathcal{L}$ 不显含时间 $t$，则 $\mathcal{L}(x,t+\varepsilon) - \mathcal{L}(x,t) = \varepsilon\,\partial_t\mathcal{L}$，即 $K^t = \mathcal{L}$、$K^x = 0$。代入 Noether 公式：

$$u \equiv \rho = \frac{\partial\mathcal{L}}{\partial(\partial_t\phi)}\partial_t\phi - \mathcal{L} = \mathcal{H}, \qquad S_E \equiv j = \frac{\partial\mathcal{L}}{\partial(\partial_x\phi)}\partial_t\phi, \qquad \partial_t u + \partial_x S_E = 0.$$

对一维弹性弦 $\mathcal{L} = \frac{1}{2}\mu(\partial_t\phi)^2 - \frac{1}{2}\tau(\partial_x\phi)^2$，立即算出

$$u = \frac{1}{2}\mu(\partial_t\phi)^2 + \frac{1}{2}\tau(\partial_x\phi)^2, \qquad S_E = -\tau(\partial_x\phi)(\partial_t\phi).$$

$S_E$ 的力学图像一清二楚：在截面 $x$ 处，左侧弦对右侧弦施加的横向力恰好是 $F_y = -\tau\partial_x\phi$，右侧弦质元的横向速度是 $\partial_t\phi$，因此 $S_E = F_y\dot{\phi}$ 正是左段对右段做功的瞬时功率——单位时间向右流过截面 $x$ 的能量。对纯右行波 $\phi(x,t) = f(x - c_s t)$，有 $\partial_t\phi = -c_s\partial_x\phi$，立得 $S_E = c_s u \gt 0$，能量以波速 $c_s$ 向右输运。

### 5.4 空间平移对称性：场动量密度与动量流（应力）

考虑将场构型主动向右平移 $\varepsilon$：$\phi(x,t) \to \phi(x-\varepsilon,t) \approx \phi - \varepsilon\,\partial_x\phi$，即 $\delta\phi = -\partial_x\phi$。若介质均匀（$\mathcal{L}$ 不显含 $x$），则 $\delta\mathcal{L} = -\varepsilon\,\partial_x\mathcal{L}$，即 $K^t = 0$、$K^x = -\mathcal{L}$。代入 Noether 公式得**场动量密度** $g$ 与**动量流密度（一维应力）** $\sigma$：

$$g \equiv -\frac{\partial\mathcal{L}}{\partial(\partial_t\phi)}\partial_x\phi = -\pi\,\partial_x\phi, \qquad \sigma \equiv -\frac{\partial\mathcal{L}}{\partial(\partial_x\phi)}\partial_x\phi + \mathcal{L}, \qquad \partial_t g + \partial_x \sigma = 0.$$

对一维弹性弦：

$$g = -\mu(\partial_t\phi)(\partial_x\phi), \qquad \sigma = \frac{1}{2}\mu(\partial_t\phi)^2 + \frac{1}{2}\tau(\partial_x\phi)^2 = u.$$

两点值得细品：

- 对纯右行波 $\phi = f(x-c_s t)$，算出 $g = \mu c_s(f')^2 = u/c_s \gt 0$，即总场动量与总能量满足 $P = E/c_s$（与声波辐射压、光压的关系同构）；
- **赝动量（波浪动量）与真实质心机械动量的区别**：在纯横向振动的理想弦里，每个质元只沿 $y$ 方向上下动，沿 $x$ 方向的真实物质动量为零！$P = -\int\pi\partial_x\phi\,\mathrm{d}x$ 是**将波包相对于介质整体平移**的生成元（见自检 3），物理上对应波包在介质中携带的**赝动量（pseudomomentum）**；量子化到晶体声子时，它正是晶格动量（准动量）$\hbar\mathbf{k}$。

### 5.5 内禀 $U(1)$ 相位对称性：粒子数流与圆偏振流

对称变换不必动时空坐标，也可以只作用在多分量场的**内部空间**上。

**例 A（薛定谔场的概率/粒子数守恒）**：对第 3.3 节的三维薛定谔场 $\mathcal{L}_{\text{Sch}} = \mathrm{i}\hbar\psi^*\partial_t\psi - \frac{\hbar^2}{2m}\lvert\nabla\psi\rvert^2 - V(\mathbf{r})\lvert\psi\rvert^2$，作整体 $U(1)$ 相位旋转

$$\psi \to \mathrm{e}^{-\mathrm{i}\varepsilon}\psi \approx \psi - \mathrm{i}\varepsilon\psi, \qquad \psi^* \to \mathrm{e}^{+\mathrm{i}\varepsilon}\psi^* \approx \psi^* + \mathrm{i}\varepsilon\psi^*,$$

即 $\delta\psi = -\mathrm{i}\psi$、$\delta\psi^* = +\mathrm{i}\psi^*$。由于 $\mathcal{L}_{\text{Sch}}$ 严格不变，$K^t = 0$、$\mathbf{K} = \mathbf{0}$。直接代入三维 Noether 公式：

$$\begin{aligned}
\rho_{\text{N}} &= \frac{\partial\mathcal{L}_{\text{Sch}}}{\partial(\partial_t\psi)}(-\mathrm{i}\psi) + 0 = (\mathrm{i}\hbar\psi^*)(-\mathrm{i}\psi) = \hbar\lvert\psi\rvert^2, \\
\mathbf{j}_{\text{N}} &= \left(-\frac{\hbar^2}{2m}\nabla\psi^*\right)(-\mathrm{i}\psi) + \left(-\frac{\hbar^2}{2m}\nabla\psi\right)(\mathrm{i}\psi^*) = \frac{\hbar^2}{2\mathrm{i}m}\left(\psi^*\nabla\psi - \psi\nabla\psi^*\right).
\end{aligned}$$

两边同除以 $\hbar$，量子力学里著名的概率（或宏观凝聚类多体系统的粒子数）连续性方程不证自明地落了出来：

$$\boxed{\;\rho = \lvert\psi\rvert^2, \qquad \mathbf{j} = \frac{\hbar}{2\mathrm{i}m}\left(\psi^*\nabla\psi - \psi\nabla\psi^*\right), \qquad \partial_t\rho + \nabla\cdot\mathbf{j} = 0.\;}$$

**例 B（复标量弹性弦的偏振角动量）**：若弹性弦可在 $(y,z)$ 两个垂直横向平面内振动，把两个实位移拼成复标量场 $\phi = \phi_y + \mathrm{i}\phi_z$，拉氏量密度为 $\mathcal{L} = \frac{1}{2}\mu\lvert\partial_t\phi\rvert^2 - \frac{1}{2}\tau\lvert\partial_x\phi\rvert^2$。此时 $U(1)$ 相位变换 $\phi \to \mathrm{e}^{-\mathrm{i}\varepsilon}\phi$ 恰好就是绕弦轴旋转偏振平面 $\varepsilon$ 角的 $SO(2)$ 转动！由 Noether 公式立即得到

$$\rho = \frac{\mathrm{i}\mu}{2}\left(\phi^*\partial_t\phi - \phi\partial_t\phi^*\right) = \mu\left(\phi_y\dot{\phi}_z - \phi_z\dot{\phi}_y\right), \qquad j = -\frac{\mathrm{i}\tau}{2}\left(\phi^*\partial_x\phi - \phi\partial_x\phi^*\right).$$

右边括号里的 $\mu(\phi_y\dot{\phi}_z - \phi_z\dot{\phi}_y)$ 正是单位长度弦绕 $x$ 轴的角动量密度（圆偏振波携带的自旋角动量）。到了相对论复 Klein–Gordon 场，这套完全相同的数学公式将摇身变为电荷密度与电流密度（并在量子化后对应粒子数减反粒子数）。

## 6. 全书收官地图：从非相对论经典场通向下游物理

走完这一章，理论力学书的全部四套核心引擎——最小作用量原理、Noether 对称性、哈密顿–Poisson 括号与约束系统——都已从有限质点搬进了连续场。接下来，同一套语言将分岔为仓库下游的三条主干道：

| 下游方向 | 仓库入口 | 本章对象的升级方式 |
| :--- | :--- | :--- |
| 电动力学 | [电动力学书](../../electrodynamics/README.md) | 标量位移 $\phi$ 升级为电磁势 $(\varphi,\mathbf{A})$；$(u,S_E)$ 升级为电磁能密度与 Poynting 矢量 $\mathbf{S}=\frac{c}{4\pi}\mathbf{E}\times\mathbf{B}$；$(g,\sigma)$ 升级为电磁动量密度与 Maxwell 应力张量；$\dot{\varphi}$ 缺席接通第 12 章规范约束 |
| 凝聚态物理 | [凝聚态书第 2 章：声子](../../condensed-matter/docs/02-lattice-vibrations-phonons.md) | 保留晶格常数 $a$ 做简正模量子化得声子；取长波连续极限得弹性力学、流体力学与序参量（Ginzburg–Landau）有效场论；本章的赝动量升级为晶格准动量 |
| 相对论经典场论与 QFT | [QFT 书经典场论](../../qft-sm/docs/stage-03-relativistic-qm/02-lagrangian-field-theory.md) | 取消时间与空间的分家，将 $(\partial_t,\nabla)$ 合并为四梯度 $\partial_\mu$，要求 $\mathcal{L}$ 为 Lorentz 标量；$(\rho,\mathbf{j})\to j^\mu$，$(u,\mathbf{S}_E)$ 与 $(\mathbf{g},\sigma_{ij})$ 合并为能动张量 $T^{\mu\nu}$；$\{\phi,\pi\}=\delta$ 升级为等时正则对易关系 |

至此，从牛顿第一定律出发的经典力学旅程完成闭环：**质点只是场的局域激发的经典影子，而对称性与作用量原理是贯穿整个理论物理的统一语法。**

## 小结

| 核心模块 | 关键公式（一维形式；三维换 $\partial_x\to\nabla$） | 物理本质与接口 |
| :--- | :--- | :--- |
| 连续极限与弹性弦 | $\mathcal{L} = \frac{1}{2}\mu(\partial_t\phi)^2 - \frac{1}{2}\tau(\partial_x\phi)^2$，$\mu=m/a$，$\tau=k_s a$ | 指标 $i\to x$，$q_i(t)\to\phi(x,t)$；长波 $ka\ll 1$ 有效 |
| 场的 Euler–Lagrange 方程 | $\partial_t\frac{\partial\mathcal{L}}{\partial(\partial_t\phi)} + \partial_x\frac{\partial\mathcal{L}}{\partial(\partial_x\phi)} - \frac{\partial\mathcal{L}}{\partial\phi} = 0$ | 泛函变分 $\delta S/\delta\phi(x,t)=0$；加全散度不改方程 |
| 场的哈密顿形式 | $\pi = \frac{\partial\mathcal{L}}{\partial\dot{\phi}}$，$\mathcal{H}=\pi\dot{\phi}-\mathcal{L}$，$\dot{\phi}=\frac{\delta H}{\delta\pi}$，$\dot{\pi}=-\frac{\delta H}{\delta\phi}$ | 场相空间的一阶演化；一阶时间导数场（薛定谔场）产生约束 |
| 场论 Poisson 括号 | $\{\phi(x,t),\pi(y,t)\} = \delta(x-y)$，$\dot{F}=\{F,H\}$ | 正则量子化 $[\hat{\phi},\hat{\pi}]=\mathrm{i}\hbar\delta(x-y)$ 的经典原型 |
| 场论 Noether 定理 | $\partial_t\rho + \partial_x j = 0$，$\rho=\frac{\partial\mathcal{L}}{\partial\dot{\phi}}\delta\phi - K^t$，$j=\frac{\partial\mathcal{L}}{\partial\phi'}\delta\phi - K^x$ | 局域守恒流：时间平移→能量流，空间平移→动量/应力，内禀 $U(1)$→粒子数/偏振流 |

## 自检问题

**1.** 从一维弹簧质点链的离散方程 $m\ddot{q}_j = k_s(q_{j+1}-2q_j+q_{j-1})$ 出发，代入平面波试探解 $q_j(t) = A\mathrm{e}^{\mathrm{i}(k j a - \omega t)}$，求出精确色散关系 $\omega(k)$。在长波极限 $ka \ll 1$ 下展开到 $O(k^4 a^2)$，验证首项回到连续弦波速 $c_s = \sqrt{\tau/\mu}$，并说明若想把下一阶色散修正纳入连续场论，拉氏量密度 $\mathcal{L}$ 中应当补充哪一项高阶导数项？

<details markdown="1"><summary>点击显示答案</summary>

将 $q_j(t) = A\mathrm{e}^{\mathrm{i}(kja - \omega t)}$ 代入离散运动方程，两边消去公共因子 $A\mathrm{e}^{\mathrm{i}(kja-\omega t)}$：

$$-m\omega^2 = k_s\left(\mathrm{e}^{\mathrm{i}ka} - 2 + \mathrm{e}^{-\mathrm{i}ka}\right) = 2k_s(\cos(ka) - 1) = -4k_s\sin^2\!\left(\frac{ka}{2}\right).$$

因此精确色散关系为

$$\omega(k) = 2\sqrt{\frac{k_s}{m}}\left\lvert\sin\!\left(\frac{ka}{2}\right)\right\rvert.$$

将 $k_s = \tau/a$、$m = \mu a$ 代入，有 $\sqrt{k_s/m} = c_s/a$（其中 $c_s = \sqrt{\tau/\mu}$）。对 $\omega^2(k)$ 在 $ka \ll 1$ 下用 $\sin^2 u = u^2 - \frac{1}{3}u^4 + O(u^6)$ 展开（取 $u = ka/2$）：

$$\omega^2(k) = \frac{4c_s^2}{a^2}\left[\frac{k^2 a^2}{4} - \frac{1}{3}\frac{k^4 a^4}{16} + O(k^6 a^6)\right] = c_s^2 k^2 - \frac{1}{12}c_s^2 a^2 k^4 + O(k^6 a^4).$$

首项给出 $\omega = c_s\lvert k\rvert$，正是连续弹性弦的无色散线性色散关系。

为了在连续场方程中再现下一阶修正 $\mu\omega^2 = \tau k^2 - \frac{1}{12}\tau a^2 k^4$，注意平面波中 $\partial_t^2 \to -\omega^2$、$\partial_x^2 \to -k^2$、$\partial_x^4 \to +k^4$，修正后的波动方程为

$$\mu\,\partial_t^2\phi = \tau\,\partial_x^2\phi + \frac{1}{12}\tau a^2\,\partial_x^4\phi.$$

这也可以直接从差分展开 $\frac{1}{a^2}(\phi(x+a)-2\phi(x)+\phi(x-a)) = \partial_x^2\phi + \frac{a^2}{12}\partial_x^4\phi + \cdots$ 看出。在拉氏量密度中，由分部积分知 $+\frac{1}{24}\tau a^2(\partial_x^2\phi)^2$ 对 $\delta S$ 贡献的泛函导数为 $+\frac{1}{12}\tau a^2\partial_x^4\phi$（注意负号：若写 $\mathcal{L}_{\text{eff}} = \frac{1}{2}\mu(\partial_t\phi)^2 - \frac{1}{2}\tau(\partial_x\phi)^2 + \frac{1}{24}\tau a^2(\partial_x^2\phi)^2$，变分给出 $-\mu\partial_t^2\phi + \tau\partial_x^2\phi + \frac{1}{12}\tau a^2\partial_x^4\phi = 0$，恰好匹配！）。这就是低能有效场论中按导数阶数（$ka$ 幂次）逐阶加入高维算符的经典原型。$\square$

</details>

**2.** 细长弹性梁做横向弯曲振动时（Euler–Bernoulli 梁模型），势能由曲率决定，拉氏量密度含二阶空间导数：$\mathcal{L} = \frac{1}{2}\mu(\partial_t\phi)^2 - \frac{1}{2}EI(\partial_x^2\phi)^2$（其中 $EI \gt 0$ 为弯曲刚度）。通过作用量变分 $\delta S = 0$（做两次空间分部积分，假定边界处 $\delta\phi = \partial_x\delta\phi = 0$）导出运动方程与色散关系 $\omega(k)$，并计算相速度与群速度，说明为何短波比长波传播得更快。

<details markdown="1"><summary>点击显示答案</summary>

写出作用量 $S[\phi] = \int\mathrm{d}t\int\mathrm{d}x\left[\frac{1}{2}\mu(\partial_t\phi)^2 - \frac{1}{2}EI(\partial_x^2\phi)^2\right]$，对其取一阶变分：

$$\delta S = \int\mathrm{d}t\int\mathrm{d}x\left[\mu(\partial_t\phi)\partial_t(\delta\phi) - EI(\partial_x^2\phi)\partial_x^2(\delta\phi)\right].$$

第一项对 $t$ 做一次分部积分；第二项对 $x$ 连续做两次分部积分：

$$\int\mathrm{d}x\,(\partial_x^2\phi)\partial_x^2(\delta\phi) = \Big[(\partial_x^2\phi)\partial_x(\delta\phi) - (\partial_x^3\phi)\delta\phi\Big]_{\text{边界}} + \int\mathrm{d}x\,(\partial_x^4\phi)\,\delta\phi.$$

边界处 $\delta\phi = \partial_x(\delta\phi) = 0$，边界项消失，于是

$$\delta S = \int\mathrm{d}t\int\mathrm{d}x\left[-\mu\,\partial_t^2\phi - EI\,\partial_x^4\phi\right]\delta\phi = 0.$$

由 $\delta\phi$ 的任意性得 Euler–Bernoulli 梁方程：

$$\mu\,\partial_t^2\phi + EI\,\partial_x^4\phi = 0.$$

（顺便得到含二阶空间导数的一般 Euler–Lagrange 方程：$\partial_t\frac{\partial\mathcal{L}}{\partial(\partial_t\phi)} + \partial_x\frac{\partial\mathcal{L}}{\partial(\partial_x\phi)} - \partial_x^2\frac{\partial\mathcal{L}}{\partial(\partial_x^2\phi)} - \frac{\partial\mathcal{L}}{\partial\phi} = 0$。）

代入平面波 $\phi \propto \mathrm{e}^{\mathrm{i}(kx-\omega t)}$，得 $-\mu\omega^2 + EIk^4 = 0$，故色散关系为

$$\omega(k) = \sqrt{\frac{EI}{\mu}}\,k^2.$$

相速度与群速度分别为（取 $k \gt 0$）：

$$v_p = \frac{\omega}{k} = \sqrt{\frac{EI}{\mu}}\,k, \qquad v_g = \frac{\mathrm{d}\omega}{\mathrm{d}k} = 2\sqrt{\frac{EI}{\mu}}\,k = 2v_p.$$

两者都与波数 $k = 2\pi/\lambda$ 成正比，因此波长越短（$k$ 越大），弯曲曲率 $\partial_x^2\phi \sim k^2\phi$ 越剧烈，单位位移对应的弯曲回复力按 $k^4$（而非弹性弦的 $k^2$）急剧增大，使得短波相速度与群速度都远高于长波。$\square$

</details>

**3.** 对一维弹性弦，总场动量定义为 $P[\phi,\pi] = -\int_{-\infty}^{+\infty}\pi(x,t)\,\partial_x\phi(x,t)\,\mathrm{d}x$（假定场在 $x\to\pm\infty$ 处趋于零）。用场论版等时 Poisson 括号计算：(a) $\{\phi(y,t), P\}$ 与 $\{\pi(y,t), P\}$，验证 $P$ 是空间平移的正则生成元；(b) $\{P, H\}$，证明总场动量守恒。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 先求 $P$ 对 $\pi(z)$ 和 $\phi(z)$ 的泛函导数。对 $P$ 取变分并做一次分部积分（无穷远边界项为零）：

$$\delta P = -\int\mathrm{d}z\left[\delta\pi(z)\,\partial_z\phi(z) + \pi(z)\,\partial_z(\delta\phi(z))\right] = \int\mathrm{d}z\left[(-\partial_z\phi(z))\,\delta\pi(z) + (\partial_z\pi(z))\,\delta\phi(z)\right].$$

由此读出

$$\frac{\delta P}{\delta\pi(z)} = -\partial_z\phi(z), \qquad \frac{\delta P}{\delta\phi(z)} = +\partial_z\pi(z).$$

代入场论 Poisson 括号公式：

$$\begin{aligned}
\{\phi(y,t), P\} &= \int\mathrm{d}z\left(\frac{\delta\phi(y)}{\delta\phi(z)}\frac{\delta P}{\delta\pi(z)} - 0\right) = \int\mathrm{d}z\,\delta(y-z)\big(-\partial_z\phi(z)\big) = -\partial_y\phi(y,t), \\
\{\pi(y,t), P\} &= \int\mathrm{d}z\left(0 - \frac{\delta\pi(y)}{\delta\pi(z)}\frac{\delta P}{\delta\phi(z)}\right) = -\int\mathrm{d}z\,\delta(y-z)\big(\partial_z\pi(z)\big) = -\partial_y\pi(y,t).
\end{aligned}$$

于是无穷小正则变换 $\phi \to \phi + \varepsilon\{\phi, P\} = \phi(y) - \varepsilon\partial_y\phi(y) \approx \phi(y-\varepsilon)$、$\pi \to \pi(y-\varepsilon)$，精确把整个相空间场构型向右平移了 $\varepsilon$，证明 $P$ 是空间平移的正则生成元。

**(b)** 弹性弦哈密顿量为 $H = \int\mathrm{d}z\left[\frac{\pi^2}{2\mu} + \frac{1}{2}\tau(\partial_z\phi)^2\right]$，其泛函导数为

$$\frac{\delta H}{\delta\pi(z)} = \frac{\pi(z)}{\mu}, \qquad \frac{\delta H}{\delta\phi(z)} = -\tau\,\partial_z^2\phi(z).$$

代入 Poisson 括号：

$$\begin{aligned}
\{P, H\} &= \int_{-\infty}^{+\infty}\mathrm{d}z\left(\frac{\delta P}{\delta\phi(z)}\frac{\delta H}{\delta\pi(z)} - \frac{\delta P}{\delta\pi(z)}\frac{\delta H}{\delta\phi(z)}\right) = \int_{-\infty}^{+\infty}\mathrm{d}z\left[(\partial_z\pi)\frac{\pi}{\mu} - (-\partial_z\phi)(-\tau\partial_z^2\phi)\right] \\
&= \int_{-\infty}^{+\infty}\mathrm{d}z\,\frac{\partial}{\partial z}\left[\frac{\pi^2}{2\mu} - \frac{1}{2}\tau(\partial_z\phi)^2\right] = \left[\frac{\pi^2}{2\mu} - \frac{1}{2}\tau(\partial_z\phi)^2\right]_{-\infty}^{+\infty} = 0.
\end{aligned}$$

因此 $\mathrm{d}P/\mathrm{d}t = \{P, H\} = 0$，总场动量严格守恒（注意若 $\mu$ 或 $\tau$ 依赖 $x$，被积函数无法凑成全导数，空间平移对称性破缺导致 $P$ 不再守恒）。$\square$

</details>

**4.** 不借助 Noether 定理，直接从一维波动方程 $\mu\partial_t^2\phi = \tau\partial_x^2\phi$ 出发，验证弹性弦的能量连续性方程 $\partial_t u + \partial_x S_E = 0$ 与动量连续性方程 $\partial_t g + \partial_x\sigma = 0$（其中 $u = \sigma = \frac{1}{2}\mu\dot{\phi}^2 + \frac{1}{2}\tau(\phi')^2$，$S_E = -\tau\phi'\dot{\phi}$，$g = -\mu\dot{\phi}\phi'$）。再对纯右行波 $\phi(x,t) = f(x - c_s t)$ 计算比值 $S_E/u$、$g/u$ 与 $\sigma/u$，并说明各自的物理意义。

<details markdown="1"><summary>点击显示答案</summary>

用记号 $\dot{\phi} \equiv \partial_t\phi$、$\phi' \equiv \partial_x\phi$，波动方程写作 $\mu\ddot{\phi} - \tau\phi'' = 0$。

**能量连续性方程**：对 $u$ 求时间偏导、对 $S_E$ 求空间偏导并相加：

$$\partial_t u + \partial_x S_E = \left(\mu\dot{\phi}\ddot{\phi} + \tau\phi'\dot{\phi}'\right) + \left(-\tau\phi''\dot{\phi} - \tau\phi'\dot{\phi}'\right) = \dot{\phi}\left(\mu\ddot{\phi} - \tau\phi''\right) = 0.$$

（反向看，这就是把波动方程乘以 $\dot{\phi}$ 后整理成全导数的经典技巧。）

**动量连续性方程**：对 $g$ 求时间偏导、对 $\sigma$ 求空间偏导并相加：

$$\partial_t g + \partial_x\sigma = \left(-\mu\ddot{\phi}\phi' - \mu\dot{\phi}\dot{\phi}'\right) + \left(\mu\dot{\phi}\dot{\phi}' + \tau\phi'\phi''\right) = -\phi'\left(\mu\ddot{\phi} - \tau\phi''\right) = 0.$$

（这相当于把波动方程乘以 $-\phi'$ 后整理成全导数。）

**纯右行波 $\phi(x,t) = f(\xi)$（$\xi \equiv x - c_s t$，$c_s = \sqrt{\tau/\mu}$）**：有 $\phi' = f'(\xi)$、$\dot{\phi} = -c_s f'(\xi)$，代入各密度得

$$\begin{aligned}
u &= \frac{1}{2}\mu c_s^2(f')^2 + \frac{1}{2}\tau(f')^2 = \tau(f')^2, & S_E &= -\tau f'(-c_s f') = c_s\tau(f')^2 = c_s u, \\
g &= -\mu(-c_s f')f' = \mu c_s(f')^2 = \frac{u}{c_s}, & \sigma &= u.
\end{aligned}$$

因此三个比值为：

- $S_E / u = c_s$：能量传输速度恰好等于波速 $c_s$；
- $g / u = 1/c_s$：右行波携带的赝动量密度等于能量密度除以波速（$P = E/c_s$），并且 $S_E = c_s^2 g$；
- $\sigma / u = 1$：动量流密度等于能量密度，即波包被完全吸收或反射时对端点施加的辐射压强/张力冲量率等于入射波能量密度（与一维无质量声子气或光子气的状态方程一致）。$\square$

</details>

**5.** 考虑三维薛定谔场拉氏量密度 $\mathcal{L}_{\text{Sch}} = \mathrm{i}\hbar\psi^*\partial_t\psi - \frac{\hbar^2}{2m}\lvert\nabla\psi\rvert^2 - V(\mathbf{r})\lvert\psi\rvert^2$。(a) 将 $\psi$ 与 $\psi^*$ 作为独立场变量，写出两条 Euler–Lagrange 方程；(b) 计算正则共轭动量密度 $\pi_\psi$、$\pi_{\psi^*}$ 与哈密顿密度 $\mathcal{H}$，说明为什么这是一个奇异拉氏量（第 12 章意义下的约束系统），并用等时 Poisson 括号判断两个主约束属于第一类还是第二类。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 运动方程**：展开 $\lvert\nabla\psi\rvert^2 = \nabla\psi^*\cdot\nabla\psi$，$\lvert\psi\rvert^2 = \psi^*\psi$。

对 $\psi^*$：$\frac{\partial\mathcal{L}_{\text{Sch}}}{\partial\dot{\psi}^*} = 0$，$\frac{\partial\mathcal{L}_{\text{Sch}}}{\partial(\nabla\psi^*)} = -\frac{\hbar^2}{2m}\nabla\psi$，$\frac{\partial\mathcal{L}_{\text{Sch}}}{\partial\psi^*} = \mathrm{i}\hbar\dot{\psi} - V\psi$。代入 $\partial_t\frac{\partial\mathcal{L}}{\partial\dot{\psi}^*} + \nabla\cdot\frac{\partial\mathcal{L}}{\partial(\nabla\psi^*)} - \frac{\partial\mathcal{L}}{\partial\psi^*} = 0$ 得

$$-\frac{\hbar^2}{2m}\nabla^2\psi - \mathrm{i}\hbar\partial_t\psi + V\psi = 0 \;\Longleftrightarrow\; \mathrm{i}\hbar\partial_t\psi = \left(-\frac{\hbar^2}{2m}\nabla^2 + V(\mathbf{r})\right)\psi.$$

对 $\psi$：$\frac{\partial\mathcal{L}_{\text{Sch}}}{\partial\dot{\psi}} = \mathrm{i}\hbar\psi^*$，$\frac{\partial\mathcal{L}_{\text{Sch}}}{\partial(\nabla\psi)} = -\frac{\hbar^2}{2m}\nabla\psi^*$，$\frac{\partial\mathcal{L}_{\text{Sch}}}{\partial\psi} = -V\psi^*$。代入 Euler–Lagrange 方程得

$$\mathrm{i}\hbar\partial_t\psi^* - \frac{\hbar^2}{2m}\nabla^2\psi^* + V\psi^* = 0 \;\Longleftrightarrow\; -\mathrm{i}\hbar\partial_t\psi^* = \left(-\frac{\hbar^2}{2m}\nabla^2 + V(\mathbf{r})\right)\psi^*,$$

恰好是含时薛定谔方程的复共轭。

**(b) 哈密顿密度与约束分类**：计算两个正则共轭动量密度：

$$\pi_\psi \equiv \frac{\partial\mathcal{L}_{\text{Sch}}}{\partial\dot{\psi}} = \mathrm{i}\hbar\psi^*, \qquad \pi_{\psi^*} \equiv \frac{\partial\mathcal{L}_{\text{Sch}}}{\partial\dot{\psi}^*} = 0.$$

速度 $\dot{\psi},\dot{\psi}^*$ 均不出现在动量表达式中（对速度的 Hessian 矩阵恒为零），因此这是一个奇异拉氏量，在相空间 $(\psi,\psi^*,\pi_\psi,\pi_{\psi^*})$ 中给出两个**主约束**：

$$\chi_1(\mathbf{x}) \equiv \pi_\psi(\mathbf{x}) - \mathrm{i}\hbar\psi^*(\mathbf{x}) \approx 0, \qquad \chi_2(\mathbf{x}) \equiv \pi_{\psi^*}(\mathbf{x}) \approx 0.$$

正则哈密顿密度为

$$\mathcal{H} = \pi_\psi\dot{\psi} + \pi_{\psi^*}\dot{\psi}^* - \mathcal{L}_{\text{Sch}} = \mathrm{i}\hbar\psi^*\dot{\psi} - \left(\mathrm{i}\hbar\psi^*\dot{\psi} - \frac{\hbar^2}{2m}\lvert\nabla\psi\rvert^2 - V\lvert\psi\rvert^2\right) = \frac{\hbar^2}{2m}\lvert\nabla\psi\rvert^2 + V(\mathbf{r})\lvert\psi\rvert^2,$$

积分后 $H = \int\mathrm{d}^3r\,\psi^*\left(-\frac{\hbar^2}{2m}\nabla^2 + V\right)\psi$（假定边界为零），正是量子力学的能量期望值泛函。

计算两个主约束的等时 Poisson 括号（利用基本括号 $\{\psi(\mathbf{x}),\pi_\psi(\mathbf{y})\}=\{\psi^*(\mathbf{x}),\pi_{\psi^*}(\mathbf{y})\}=\delta^{(3)}(\mathbf{x}-\mathbf{y})$）：

$$\{\chi_1(\mathbf{x}), \chi_2(\mathbf{y})\} = \{\pi_\psi(\mathbf{x}) - \mathrm{i}\hbar\psi^*(\mathbf{x}),\, \pi_{\psi^*}(\mathbf{y})\} = -\mathrm{i}\hbar\,\delta^{(3)}(\mathbf{x}-\mathbf{y}) \neq 0.$$

由于括号矩阵在约束面上非退化（可逆），$\chi_1$ 与 $\chi_2$ 构成一对**第二类约束**，不对应规范冗余，而是把表面上的两个复场自由度 $(\psi,\psi^*)$ 砍成一对共轭变量（$\psi^*$ 本身就是 $\psi$ 的共轭动量，差一个因子 $\mathrm{i}\hbar$）。引入第 12 章的 Dirac 括号消去约束后得 $\{\psi(\mathbf{x}),\psi^*(\mathbf{y})\}_D = \frac{1}{\mathrm{i}\hbar}\delta^{(3)}(\mathbf{x}-\mathbf{y})$，正则量子化即给出二次量子化的基本玻色子对易关系 $[\hat{\psi}(\mathbf{x}),\hat{\psi}^\dagger(\mathbf{y})] = \delta^{(3)}(\mathbf{x}-\mathbf{y})$。$\square$

</details>

## 参考

- Goldstein, Poole & Safko, *Classical Mechanics*（第 3 版），第 13 章（Introduction to the Lagrangian and Hamiltonian Formulations for Continuous Systems and Fields）：从离散链取连续极限、场的哈密顿形式与 Noether 定理的标准教材处理。
- Fetter & Walecka, *Theoretical Mechanics of Particles and Continua*，第 4 章（Strings）与第 13 章（Introduction to Field Theory）：弹性弦能量流、动量流与弹性梁等连续介质例题的详尽推导。
- Landau & Lifshitz，卷 1《力学》与卷 7《弹性理论》相关章节；卷 2《场论》§32（作用量与守恒流的一般思路）。
- 仓库上游章节：[第 5 章：最小作用量原理](05-least-action-principle.md)、[第 6 章：对称性与守恒律](06-noether-theorem.md)、[第 9 章：哈密顿方程与 Poisson 括号](09-hamilton-equations-poisson-brackets.md)、[第 12 章：约束系统与 Dirac 理论](12-constraints-dirac-theory.md)。
- 仓库下游接口：[电动力学书](../../electrodynamics/README.md)、[凝聚态书第 2 章：晶格振动与声子](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)、[QFT 书第 3 阶段第 2 篇：场的拉格朗日形式](../../qft-sm/docs/stage-03-relativistic-qm/02-lagrangian-field-theory.md)。
