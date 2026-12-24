# 推迟势与 Liénard–Wiechert 势：运动电荷的场与辐射之源

> **路线图位置**：电动力学 · 第 4 部分（辐射与场的反作用）· 第 14 章  
> **前置知识**：[第 6 章 电磁感应与位移电流](06-induction-displacement-current.md)、[第 7 章 场的守恒律](07-conservation-laws-fields.md)、[第 11 章 狭义相对论运动学](11-special-relativity-kinematics.md)、[第 12 章 电动力学的协变形式](12-covariant-electrodynamics.md)  
> **学习目标**：在高斯制下求解非齐次波动方程 $\Box A^\mu = \frac{4\pi}{c}J^\mu$ 的推迟 Green 函数，理解因果性如何从时间反演对称的方程中选出推迟解；建立一般含时源的推迟势与 Jefimenko 方程；分别用协变四维 $\delta$ 函数法与直观运动体元法推导运动点电荷的 Liénard–Wiechert 势，弄清几何雅可比因子 $\kappa = 1 - \boldsymbol{\beta}\cdot\mathbf{n}$ 的来源；通过隐函数链式法则严格求出运动点电荷的完整电磁场，将其清晰拆分为 $1/R^2$ 的**速度场**（束缚场）与 $1/R$ 的**加速度场**（辐射场），从 Poynting 能流标度律理解辐射的数学本质。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。本章沿用第 11–12 章的 Minkowski 度规号差 $\eta_{\mu\nu}=\mathrm{diag}(+1,-1,-1,-1)$，四维坐标 $x^\mu=(ct,\mathbf{r})$，四维导数 $\partial_\mu=(\frac{1}{c}\partial_t,\nabla)$，d'Alembert 算符 $\Box \equiv \partial_\mu\partial^\mu = \frac{1}{c^2}\partial_t^2 - \nabla^2$，显式保留光速 $c$。

## 1. 一句话总结

**电磁扰动以有限光速 $c$ 沿过去光锥传播，使含时源的势成为推迟时刻源分布的叠加；对运动点电荷而言，光锥截断引入几何雅可比因子 $(1-\boldsymbol{\beta}\cdot\mathbf{n})^{-1}$，由此求导得到的电磁场天然分裂为两半——随电荷绑定的 $1/R^2$ 速度场（不向无穷远输运能量）与脱离电荷远去的 $1/R$ 加速度场（Poynting 能流按 $1/R^2$ 衰减，乘以球面积后在无穷远处保持有限），这正是电磁辐射产生的充要条件与数学本质。**

## 2. 非齐次波动方程的 Green 函数与因果性选择

### 2.1 从 Lorenz 规范波动方程到 Green 函数

在[第 12 章](12-covariant-electrodynamics.md)中，我们利用规范自由度选定洛伦兹不变的 Lorenz 规范条件 $\partial_\mu A^\mu = \frac{1}{c}\partial_t\phi + \nabla\cdot\mathbf{A} = 0$，将含源 Maxwell 方程化简为四个完全退耦的非齐次波动方程：

$$\boxed{\Box A^\mu(x) = \frac{4\pi}{c} J^\mu(x), \qquad \text{即}\quad \left(\frac{1}{c^2}\frac{\partial^2}{\partial t^2} - \nabla^2\right)\phi = 4\pi\rho, \quad \left(\frac{1}{c^2}\frac{\partial^2}{\partial t^2} - \nabla^2\right)\mathbf{A} = \frac{4\pi}{c}\mathbf{J}.}$$

静电学中 Poisson 方程 $-\nabla^2\phi = 4\pi\rho$ 的特解靠点源核 $1/\lvert\mathbf{r}-\mathbf{r}'\rvert$ 卷积给出。现在算符变为含时的 d'Alembert 算符 $\Box$，自然引入时空 **Green 函数** $G(\mathbf{r},t;\mathbf{r}',t')$，它表示在 $\mathbf{r}'$ 处、$t'$ 时刻发生一次瞬时点脉冲所激发的场，满足

$$\left(\frac{1}{c^2}\frac{\partial^2}{\partial t^2} - \nabla^2\right) G(\mathbf{r},t;\mathbf{r}',t') = 4\pi\,\delta^{(3)}(\mathbf{r}-\mathbf{r}')\,\delta(t-t').$$

由时空平移不变性，$G$ 仅依赖于相对位移 $\mathbf{R}\equiv\mathbf{r}-\mathbf{r}'$（令 $R=\lvert\mathbf{R}\rvert$）与时间差 $\tau\equiv t-t'$。一旦求得 $G(\mathbf{R},\tau)$，线性叠加原理便给出非齐次方程的特解：

$$\phi(\mathbf{r},t) = \int \mathrm{d}^3 r'\int_{-\infty}^{\infty}\mathrm{d}t'\, G(\mathbf{r},t;\mathbf{r}',t')\,\rho(\mathbf{r}',t'), \qquad \mathbf{A}(\mathbf{r},t) = \frac{1}{c}\int \mathrm{d}^3 r'\int_{-\infty}^{\infty}\mathrm{d}t'\, G(\mathbf{r},t;\mathbf{r}',t')\,\mathbf{J}(\mathbf{r}',t').$$

### 2.2 频域求解与推迟/超前 Green 函数

对时间差 $\tau$ 作傅里叶变换，记 $G(\mathbf{R},\tau) = \int_{-\infty}^{\infty}\frac{\mathrm{d}\omega}{2\pi}\,e^{-i\omega\tau}\tilde{G}(\mathbf{R},\omega)$，则 $\partial_t\to -i\omega$，波动方程化为含参量 $k=\omega/c$ 的非齐次 Helmholtz 方程：

$$\left(\nabla^2 + \frac{\omega^2}{c^2}\right)\tilde{G}(\mathbf{R},\omega) = -4\pi\,\delta^{(3)}(\mathbf{R}).$$

在 $R\gt 0$ 处利用球坐标径向拉普拉斯算符 $\nabla^2 f(R) = \frac{1}{R}\frac{\mathrm{d}^2}{\mathrm{d}R^2}(Rf)$，方程变为 $(R\tilde{G})'' + (\omega/c)^2(R\tilde{G}) = 0$，有两个线性独立解 $\frac{e^{+i\omega R/c}}{R}$ 与 $\frac{e^{-i\omega R/c}}{R}$。当 $R\to 0$ 时两者均趋近于 $1/R$，满足 $-\nabla^2(1/R)=4\pi\delta^{(3)}(\mathbf{R})$，从而恰好匹配右端 $\delta$ 源的强度。作逆傅里叶变换，立得两个基本解：

$$\boxed{G_{\mathrm{ret}}(\mathbf{r},t;\mathbf{r}',t') = \frac{\delta\!\left(t' - (t - R/c)\right)}{R}, \qquad G_{\mathrm{adv}}(\mathbf{r},t;\mathbf{r}',t') = \frac{\delta\!\left(t' - (t + R/c)\right)}{R}.}$$

也可以在四维动量空间看清两者的复平面极点结构：将 $G(\mathbf{R},\tau)=\int\frac{\mathrm{d}\omega\,\mathrm{d}^3 k}{(2\pi)^4}e^{-i\omega\tau+i\mathbf{k}\cdot\mathbf{R}}\hat{G}(\omega,\mathbf{k})$ 代入波动方程，得 $\hat{G}(\omega,\mathbf{k}) = -\frac{4\pi c^2}{\omega^2 - c^2 k^2}$，在实轴上有两个极点 $\omega = \pm ck$。若要求**因果性**（即 $t\lt t'$ 时响应严格为零，$G_{\mathrm{ret}}(\mathbf{R},\tau)=0$ for $\tau\lt 0$），由于 $\tau\lt 0$ 时积分围道须在上半 $\omega$ 平面闭合，必须把两个极点整体下移至下半平面，即令 $\omega\to\omega + i0^+$；反之，令 $\omega\to\omega - i0^+$ 则给出 $t\gt t'$ 为零的**超前 Green 函数** $G_{\mathrm{adv}}$（这一 $i0^+$ 围道绕行法在 [QFT 书](../../qft-sm/README.md)中会直接推广为 Feynman 传播子）。

**因果性与时间箭头的物理地位**：Maxwell 方程本身是时间反演不变的，$G_{\mathrm{ret}}$、$G_{\mathrm{adv}}$ 以及任意加权组合 $\alpha G_{\mathrm{ret}}+(1-\alpha)G_{\mathrm{adv}}$ 都是严格的数学解。完整通解可等价地写成两种形式：

$$A^\mu(x) = A^\mu_{\mathrm{in}}(x) + A^\mu_{\mathrm{ret}}(x) = A^\mu_{\mathrm{out}}(x) + A^\mu_{\mathrm{adv}}(x),$$

其中 $A^\mu_{\mathrm{in}}$、$A^\mu_{\mathrm{out}}$ 分别是满足齐次方程 $\Box A^\mu=0$ 的入射自由波与出射自由波。选择推迟解对应施加**物理边界条件** $A^\mu_{\mathrm{in}}=0$：在遥远的过去（$t\to-\infty$）不存在凭空从无穷远向源汇聚的相干自由辐射，所有电磁扰动皆由源在更早的**推迟时刻** $t_r = t - R/c$ 激发并向外传播。

为了后文协变推导的方便，再引入四维归一化推迟核 $D_{\mathrm{ret}}(x-x') \equiv \frac{1}{c}G_{\mathrm{ret}}(\mathbf{r},t;\mathbf{r}',t')$，它满足 $\Box D_{\mathrm{ret}}(x-x') = 4\pi\,\delta^{(4)}(x-x')$。利用恒等式

$$\delta\!\left((x-x')^2\right) = \delta\!\left(c^2(t-t')^2 - R^2\right) = \frac{1}{2cR}\Big[\delta(t-t'-R/c) + \delta(t-t'+R/c)\Big],$$

乘以 Heaviside 阶跃函数 $\theta(x^0-x'^0)$ 滤去 $t\lt t'$ 的超前分支，便得到明显洛伦兹不变的表达式：

$$\boxed{D_{\mathrm{ret}}(x-x') = 2\,\theta(x^0-x'^0)\,\delta\!\left((x-x')^2\right), \qquad A^\mu(x) = \frac{1}{c}\int \mathrm{d}^4 x'\, D_{\mathrm{ret}}(x-x')\, J^\mu(x').}$$

因 $(x-x')^2$ 是洛伦兹标量，且对类光矢量而言时间先后 $\mathrm{sgn}(x^0-x'^0)$ 在固有正时洛伦兹变换下不变，推迟因果结构本身是严格相对论协变的。

### 2.3 一般源的推迟势与 Jefimenko 方程

将 $G_{\mathrm{ret}}$ 代入特解积分，即得一般局域含时电荷电流分布的**推迟势**：

$$\boxed{\phi(\mathbf{r},t) = \int \frac{\rho(\mathbf{r}',\,t - R/c)}{R}\,\mathrm{d}^3 r' \equiv \int \frac{[\rho]_{\mathrm{ret}}}{R}\,\mathrm{d}^3 r', \qquad \mathbf{A}(\mathbf{r},t) = \frac{1}{c}\int \frac{[\mathbf{J}]_{\mathrm{ret}}}{R}\,\mathrm{d}^3 r',}$$

其中方括号 $[\cdots]_{\mathrm{ret}}$ 表示被积函数在推迟时刻 $t_r = t - R/c$ 求值。

必须核验一个自洽性问题：我们在推导波动方程时假定了 Lorenz 规范 $\partial_\mu A^\mu=0$，推迟势是否真的满足该条件？借助四维积分形式立即可证：

$$\partial_\mu A^\mu(x) = \frac{1}{c}\int \mathrm{d}^4 x'\,\big[\partial_\mu D_{\mathrm{ret}}(x-x')\big] J^\mu(x') = -\frac{1}{c}\int \mathrm{d}^4 x'\,\big[\partial'_\mu D_{\mathrm{ret}}(x-x')\big] J^\mu(x') = \frac{1}{c}\int \mathrm{d}^4 x'\, D_{\mathrm{ret}}(x-x')\,\big[\partial'_\mu J^\mu(x')\big] = 0.$$

最后一步作了分部积分（局域源在无穷远处消失）并利用了电荷守恒 $\partial'_\mu J^\mu = 0$。这再次说明：**推迟势自动满足 Lorenz 规范的根基正是电荷守恒**。

进一步把推迟势直接代入 $\mathbf{E} = -\nabla\phi - \frac{1}{c}\partial_t\mathbf{A}$ 与 $\mathbf{B} = \nabla\times\mathbf{A}$，便可消去势而直接用源表达一般含时电磁场。注意对固定的源点 $\mathbf{r}'$，推迟时间 $t_r = t - \lvert\mathbf{r}-\mathbf{r}'\rvert/c$ 依赖于场点 $\mathbf{r}$：令 $\mathbf{n} \equiv \mathbf{R}/R$，有 $\nabla R = \mathbf{n}$、$\nabla(1/R)=-\mathbf{n}/R^2$、$\nabla t_r = -\mathbf{n}/c$。于是对任意函数 $f(\mathbf{r}',t_r)$，

$$\nabla[f]_{\mathrm{ret}} = [\dot{f}]_{\mathrm{ret}}\,\nabla t_r = -\frac{\mathbf{n}}{c}[\dot{f}]_{\mathrm{ret}}, \qquad \frac{\partial}{\partial t}[f]_{\mathrm{ret}} = [\dot{f}]_{\mathrm{ret}},$$

其中圆点表示对推迟时间的偏导 $\partial/\partial t_r$。由此算得

$$\nabla\phi = -\int \left(\frac{[\rho]_{\mathrm{ret}}}{R^2} + \frac{[\dot{\rho}]_{\mathrm{ret}}}{cR}\right)\mathbf{n}\,\mathrm{d}^3 r', \qquad \nabla\times\left(\frac{[\mathbf{J}]_{\mathrm{ret}}}{R}\right) = -\frac{\mathbf{n}}{R^2}\times[\mathbf{J}]_{\mathrm{ret}} - \frac{\mathbf{n}}{cR}\times[\dot{\mathbf{J}}]_{\mathrm{ret}},$$

整理即得高斯制下的 **Jefimenko 方程**：

$$\boxed{\mathbf{E}(\mathbf{r},t) = \int \left(\frac{[\rho]_{\mathrm{ret}}}{R^2}\mathbf{n} + \frac{[\dot{\rho}]_{\mathrm{ret}}}{cR}\mathbf{n} - \frac{[\dot{\mathbf{J}}]_{\mathrm{ret}}}{c^2 R}\right)\mathrm{d}^3 r', \qquad \mathbf{B}(\mathbf{r},t) = \frac{1}{c}\int \left(\frac{[\mathbf{J}]_{\mathrm{ret}}}{R^2} + \frac{[\dot{\mathbf{J}}]_{\mathrm{ret}}}{cR}\right)\times\mathbf{n}\,\mathrm{d}^3 r'.}$$

Jefimenko 方程揭示了两条关键物理事实：
1. **静场公式不能天真地“套个推迟时间”推广**：虽然推迟势的确是静电势与静磁矢势的直接推迟版，但对空间求导时 $t_r(\mathbf{r})$ 自身的梯度额外吐出了与 $1/R$ 成正比的 $[\dot{\rho}]_{\mathrm{ret}}$、$[\dot{\mathbf{J}}]_{\mathrm{ret}}$ 项；静态极限（$\dot{\rho}=0,\,\dot{\mathbf{J}}=\mathbf{0}$）下它们消失，精准退化为库仑定律与 Biot–Savart 定律。
2. **远场辐射的先声**：当观测点远离局域源（$R\to\infty$）时，含 $1/R^2$ 的准静态项迅速衰减，主导场完全由 $1/R$ 项（即源的时间变化率 $\dot{\rho},\dot{\mathbf{J}}$）掌控。

## 3. 运动点电荷的推迟时间与 Liénard–Wiechert 势

现在将一般推迟势特化到最基本也最富启发性的源——单个沿任意轨迹 $\mathbf{w}(t')$ 运动的点电荷 $q$，记其速度 $\mathbf{v}(t') = \dot{\mathbf{w}}(t')$、无量纲速度 $\boldsymbol{\beta}(t') = \mathbf{v}(t')/c$、加速度 $\mathbf{a}(t') = \dot{\mathbf{v}}(t')$ 与 $\dot{\boldsymbol{\beta}} = \mathbf{a}/c$。

### 3.1 光锥方程与推迟时间的唯一性

在时空点 $(\mathbf{r},t)$ 观测电荷产生的场时，能到达该事件的电磁信号必从电荷世界线与观测点**过去光锥**的交点发出。该发射时刻即点电荷的**推迟时间** $t_r(\mathbf{r},t)$，由如下隐式**光锥方程**决定：

$$\boxed{c(t - t_r) = \lvert\mathbf{r} - \mathbf{w}(t_r)\rvert \equiv R(t_r), \qquad t_r \lt t.}$$

只要点电荷的运动严格亚光速（$\lvert\mathbf{v}(t')\rvert \lt c$），对任意不在电荷当前位置的时空点 $(\mathbf{r},t)$，推迟时间 $t_r$ **存在且唯一**。证明十分直接：定义函数 $h(t') \equiv c(t-t') - \lvert\mathbf{r}-\mathbf{w}(t')\rvert$，则在 $t'=t$ 处 $h(t) = -\lvert\mathbf{r}-\mathbf{w}(t)\rvert \lt 0$；对 $t'$ 求导得

$$\frac{\mathrm{d}h}{\mathrm{d}t'} = -c + \frac{\mathbf{r}-\mathbf{w}(t')}{\lvert\mathbf{r}-\mathbf{w}(t')\rvert}\cdot\mathbf{v}(t') = -c\big(1 - \boldsymbol{\beta}(t')\cdot\mathbf{n}(t')\big) \lt 0,$$

其中 $\mathbf{n}(t') \equiv \frac{\mathbf{r}-\mathbf{w}(t')}{\lvert\mathbf{r}-\mathbf{w}(t')\rvert}$ 是从源点指向场点的单位矢量。由于 $h'(t')$ 严格为负且当 $t'\to-\infty$ 时 $h(t')\to+\infty$，单调函数 $h(t')$ 必有且仅有一个实根 $t_r \lt t$。

需要警惕一个常见误区：**切不可直接把点电荷的推迟势猜成 $\phi = q/R(t_r)$**！因为点电荷是作为有限体积电荷云在体积趋于零时的极限定义的，而推迟势积分中不同源元对应的推迟时间并不相同。下面给出两种互补的严格推导，揭开关键修正因子 $\kappa \equiv 1 - \boldsymbol{\beta}\cdot\mathbf{n}$ 的由来。

### 3.2 推导一：协变四维 $\delta$ 函数法

设点电荷的世界线以固有时 $\tau$ 参数化为 $z^\mu(\tau) = \big(ct_p(\tau),\,\mathbf{w}(t_p(\tau))\big)$，四维速度为 $u^\mu(\tau) = \frac{\mathrm{d}z^\mu}{\mathrm{d}\tau} = \gamma(c,\mathbf{v})$（其中 $\gamma = (1-\beta^2)^{-1/2}$）。其四维电流密度可写成洛伦兹协变的奇异分布：

$$J^\mu(x') = qc\int_{-\infty}^{\infty}\mathrm{d}\tau\, u^\mu(\tau)\,\delta^{(4)}\!\big(x' - z(\tau)\big).$$

核验其分量：因 $\mathrm{d}t_p = \gamma\,\mathrm{d}\tau$ 且 $\delta\big(c(t'-t_p)\big)=\frac{1}{c}\delta(t'-t_p)$，对 $\tau$ 积分立得 $J^\mu(ct',\mathbf{r}') = q(c,\mathbf{v}(t'))\delta^{(3)}(\mathbf{r}'-\mathbf{w}(t')) = (c\rho,\mathbf{J})$，完全正确。

将其代入第 2.2 节的协变推迟势公式 $A^\mu(x) = \frac{1}{c}\int \mathrm{d}^4 x'\, D_{\mathrm{ret}}(x-x') J^\mu(x')$，先完成对 $x'$ 的四维积分：

$$A^\mu(x) = 2q\int_{-\infty}^{\infty}\mathrm{d}\tau\, u^\mu(\tau)\,\theta\!\big(x^0 - z^0(\tau)\big)\,\delta\!\Big(\big(x - z(\tau)\big)^2\Big).$$

令 $f(\tau) \equiv (x - z(\tau))^2$。由阶跃函数 $\theta(x^0-z^0(\tau))$ 选出的唯一根正是推迟固有时 $\tau_r$（对应 $z^0(\tau_r)=ct_r$）。记推迟时刻从源指向场点的类光四维位移矢量为

$$R^\nu \equiv x^\nu - z^\nu(\tau_r) = \big(c(t-t_r),\,\mathbf{r}-\mathbf{w}(t_r)\big) = (R,\,\mathbf{R}) = R(1,\,\mathbf{n}), \qquad R_\nu R^\nu = 0.$$

计算复合 $\delta$ 函数所需的导数 $f'(\tau) = -2(x_\nu - z_\nu(\tau))u^\nu(\tau)$，在 $\tau=\tau_r$ 处有

$$\lvert f'(\tau_r)\rvert = 2 R_\nu u^\nu(\tau_r) = 2\big(R\cdot\gamma c - \mathbf{R}\cdot\gamma\mathbf{v}\big) = 2\gamma c R(1 - \boldsymbol{\beta}\cdot\mathbf{n}) \gt 0.$$

利用 $\int g(\tau)\delta(f(\tau))\,\mathrm{d}\tau = g(\tau_r)/\lvert f'(\tau_r)\rvert$，一步得到 manifestly 协变的四维 **Liénard–Wiechert 势**：

$$\boxed{A^\mu(x) = \left.\frac{q\,u^\mu}{R_\nu u^\nu}\right|_{\tau = \tau_r}.}$$

将 $u^\mu = \gamma c(1,\boldsymbol{\beta})$ 与 $R_\nu u^\nu = \gamma c R(1-\boldsymbol{\beta}\cdot\mathbf{n})$ 代入，$\gamma c$ 恰好在分子分母间完全约去，写回三维标势与矢势：

$$\boxed{\phi(\mathbf{r},t) = \left.\frac{q}{R(1 - \boldsymbol{\beta}\cdot\mathbf{n})}\right|_{t_r}, \qquad \mathbf{A}(\mathbf{r},t) = \left.\frac{q\boldsymbol{\beta}}{R(1 - \boldsymbol{\beta}\cdot\mathbf{n})}\right|_{t_r} = \boldsymbol{\beta}(t_r)\,\phi(\mathbf{r},t).}$$

这一推导也可用三维 $\delta$ 函数等价呈现：在 $\phi = q\int \mathrm{d}t'\,\frac{\delta(t'-t+\lvert\mathbf{r}-\mathbf{w}(t')\rvert/c)}{\lvert\mathbf{r}-\mathbf{w}(t')\rvert}$ 中，对复合宗量 $g(t') = t'-t+R(t')/c$ 求导恰好给出雅可比因子 $g'(t_r) = 1 - \boldsymbol{\beta}\cdot\mathbf{n} \equiv \kappa$。

### 3.3 推导二：运动体元与“坍缩信息壳”图像

为什么点电荷静止时是 $q/R$，动起来后却多出因子 $\kappa^{-1} = (1-\boldsymbol{\beta}\cdot\mathbf{n})^{-1}$？用 Griffiths 和 Feynman 推崇的**坍缩信息壳**图像可以一眼看穿本质。

把点电荷视为一块体密度均匀为 $\rho$、体积极小的微元电荷块，沿视线方向 $\mathbf{n}$ 的长度为 $L$、垂直截面积为 $S$（总电荷 $q = \rho L S$），整体以速度 $\mathbf{v}$ 运动。为了计算观测点 $(\mathbf{r},t)$ 的推迟势，想象一个以 $\mathbf{r}$ 为球心、半径按 $R(t') = c(t-t')$ 收缩的球面“信息收集壳”：凡是在壳扫过瞬间被收录的信号，都会恰好在时刻 $t$ 同时抵达 $\mathbf{r}$。由于半径随 $t'$ 以速率 $c$ 减小，该信息壳在源点附近是一个沿 $+\mathbf{n}$ 方向（指向观测者）以光速 $c$ 推进的平面波前。

- 电荷块离观测者较远的后端先在 $t_1$ 时刻触及信息壳；
- 信息壳追赶电荷块前端时，前端正沿 $\mathbf{n}$ 方向以速度分量 $v_n = \mathbf{v}\cdot\mathbf{n}$ 向前“逃跑”（若 $\mathbf{v}\cdot\mathbf{n}\lt 0$ 则是迎面相撞），故壳相对于电荷块的扫过速度为 $c - v_n = c(1-\boldsymbol{\beta}\cdot\mathbf{n})$；
- 因此信息壳穿完整块电荷耗时 $\Delta t' = \frac{L}{c(1-\boldsymbol{\beta}\cdot\mathbf{n})}$，期间壳在空间中扫过的有效厚度（即推迟积分“看到”的电荷长度）为

$$L_{\mathrm{eff}} = c\,\Delta t' = \frac{L}{1 - \boldsymbol{\beta}\cdot\mathbf{n}}.$$

横向截面积 $S$ 不受影响，故推迟积分采样的有效体积变为 $V_{\mathrm{eff}} = S L_{\mathrm{eff}} = \frac{V}{1-\boldsymbol{\beta}\cdot\mathbf{n}}$。因为电荷块足够小，其上各点到观测者的距离 $R$ 几乎相同，积分直接给出

$$\phi(\mathbf{r},t) \approx \frac{1}{R}\int [\rho]_{\mathrm{ret}}\,\mathrm{d}^3 r' = \frac{\rho V_{\mathrm{eff}}}{R} = \frac{q}{R(1-\boldsymbol{\beta}\cdot\mathbf{n})}, \qquad \mathbf{A}(\mathbf{r},t) \approx \frac{\rho\mathbf{v} V_{\mathrm{eff}}}{cR} = \frac{q\boldsymbol{\beta}}{R(1-\boldsymbol{\beta}\cdot\mathbf{n})}.$$

物理直觉极度清晰：**当电荷朝向观测者运动（$\boldsymbol{\beta}\cdot\mathbf{n}\gt 0$）时，电荷在坍缩信息壳里“逗留”得更久，表观电荷被拉长放大 $(1-\boldsymbol{\beta}\cdot\mathbf{n})^{-1}$ 倍；当电荷背离观测者运动（$\boldsymbol{\beta}\cdot\mathbf{n}\lt 0$）时，表观电荷被压缩减弱**。这与高速列车的卷帘快门摄影变形以及多普勒频移的几何成因一脉相承，即便令电荷块尺寸 $L\to 0$，比值 $V_{\mathrm{eff}}/V = \kappa^{-1}$ 仍丝毫不减。

## 4. 运动点电荷的电磁场：对 Liénard–Wiechert 势的严格求导

由 Liénard–Wiechert 势求 $\mathbf{E} = -\nabla\phi - \frac{1}{c}\frac{\partial\mathbf{A}}{\partial t}$ 和 $\mathbf{B} = \nabla\times\mathbf{A}$ 的难点在于：势中所有量（$\mathbf{R}$、$\boldsymbol{\beta}$、$\mathbf{n}$）都通过隐函数 $t_r(\mathbf{r},t)$ 依赖于时空坐标 $(\mathbf{r},t)$。若组织得当，整个链式求导过程其实高度对称且步步清晰。

### 4.1 隐函数链式法则：$\partial t_r/\partial t$ 与 $\nabla t_r$

从光锥方程 $c(t - t_r) = R = \lvert\mathbf{r} - \mathbf{w}(t_r)\rvert$ 出发，先固定 $\mathbf{r}$ 对 $t$ 求偏导：

$$c\left(1 - \frac{\partial t_r}{\partial t}\right) = \frac{\mathbf{R}}{R}\cdot\left(-\mathbf{v}\frac{\partial t_r}{\partial t}\right) = -(\mathbf{n}\cdot\mathbf{v})\frac{\partial t_r}{\partial t} \implies (1 - \boldsymbol{\beta}\cdot\mathbf{n})\frac{\partial t_r}{\partial t} = 1.$$

再固定 $t$ 对 $\mathbf{r}$ 取梯度（用指标记号更不易出错：$\partial_i R = n_j \partial_i(r_j - w_j(t_r)) = n_j(\delta_{ij} - v_j\partial_i t_r) = n_i - (\mathbf{n}\cdot\mathbf{v})\partial_i t_r$），与左端 $\partial_i[c(t-t_r)] = -c\partial_i t_r$ 联立：

$$-c\nabla t_r = \mathbf{n} - (\mathbf{n}\cdot\mathbf{v})\nabla t_r \implies -c(1 - \boldsymbol{\beta}\cdot\mathbf{n})\nabla t_r = \mathbf{n}.$$

记 $\kappa \equiv 1 - \boldsymbol{\beta}\cdot\mathbf{n}$，于是得到两条核心链式法则：

$$\boxed{\frac{\partial t_r}{\partial t} = \frac{1}{\kappa}, \qquad \nabla t_r = -\frac{\mathbf{n}}{c\kappa}.}$$

顺手检查其四维协变结构：$\partial_\mu t_r = \big(\frac{1}{c}\partial_t t_r,\,\nabla t_r\big) = \frac{1}{c\kappa}(1,-\mathbf{n}) = \frac{R_\mu}{cR\kappa}$。因 $R_\mu$ 为类光矢量，立刻有 $\partial_\mu t_r\,\partial^\mu t_r = 0$——等推迟时间面正是从世界线发出的前向光锥，其法矢量必类光。

### 4.2 分母 $s = R\kappa$ 的导数与完整电场拆分

为了使代数最简，记 Liénard–Wiechert 势的公共分母为

$$s \equiv R\kappa = R - \mathbf{R}\cdot\boldsymbol{\beta}, \qquad \text{从而}\quad \phi = \frac{q}{s}, \qquad \mathbf{A} = \frac{q\boldsymbol{\beta}}{s}.$$

直接展开电场公式：

$$\mathbf{E} = -\nabla\phi - \frac{1}{c}\frac{\partial\mathbf{A}}{\partial t} = \frac{q}{s^2}\left(\nabla s + \boldsymbol{\beta}\cdot\frac{1}{c}\frac{\partial s}{\partial t}\right) - \frac{q}{cs}\frac{\partial\boldsymbol{\beta}}{\partial t}.$$

只需逐一算出 $\frac{\partial\boldsymbol{\beta}}{\partial t}$、$\frac{1}{c}\frac{\partial s}{\partial t}$ 与 $\nabla s$：

1. **速度的时间导数**：$\frac{\partial\boldsymbol{\beta}}{\partial t} = \dot{\boldsymbol{\beta}}\frac{\partial t_r}{\partial t} = \frac{\dot{\boldsymbol{\beta}}}{\kappa}$。
2. **分母的时间导数**：利用 $\frac{\partial\mathbf{R}}{\partial t} = -\mathbf{v}\frac{\partial t_r}{\partial t} = -\frac{c\boldsymbol{\beta}}{\kappa}$ 以及 $\frac{\partial R}{\partial t} = c(1-\frac{\partial t_r}{\partial t}) = -\frac{c(\boldsymbol{\beta}\cdot\mathbf{n})}{\kappa}$，有

$$\frac{1}{c}\frac{\partial s}{\partial t} = \frac{1}{c}\left(\frac{\partial R}{\partial t} - \frac{\partial\mathbf{R}}{\partial t}\cdot\boldsymbol{\beta} - \mathbf{R}\cdot\frac{\partial\boldsymbol{\beta}}{\partial t}\right) = \frac{1}{\kappa}\left[\beta^2 - \boldsymbol{\beta}\cdot\mathbf{n} - \frac{R}{c}(\mathbf{n}\cdot\dot{\boldsymbol{\beta}})\right].$$

注意到 $\beta^2 - \boldsymbol{\beta}\cdot\mathbf{n} = (1-\boldsymbol{\beta}\cdot\mathbf{n}) - (1-\beta^2) = \kappa - \frac{1}{\gamma^2}$，引入记号 $\alpha \equiv \frac{1}{\gamma^2} + \frac{R}{c}(\mathbf{n}\cdot\dot{\boldsymbol{\beta}})$，上式极简地化为

$$\frac{1}{c}\frac{\partial s}{\partial t} = 1 - \frac{\alpha}{\kappa}.$$

3. **分母的空间梯度**：由 $R=c(t-t_r)$ 立得 $\nabla R = -c\nabla t_r = \frac{\mathbf{n}}{\kappa}$；再用指标记号展开 $\partial_i(R_j\beta_j)$，其中 $\partial_i R_j = \delta_{ij} - v_j\partial_i t_r = \delta_{ij} + \beta_j\frac{n_i}{\kappa}$、$\partial_i\beta_j = \dot{\beta}_j\partial_i t_r = -\dot{\beta}_j\frac{n_i}{c\kappa}$：

$$\nabla(\mathbf{R}\cdot\boldsymbol{\beta}) = \boldsymbol{\beta} + \frac{\beta^2}{\kappa}\mathbf{n} - \frac{R(\mathbf{n}\cdot\dot{\boldsymbol{\beta}})}{c\kappa}\mathbf{n}.$$

两式相减即得与 $\frac{1}{c}\frac{\partial s}{\partial t}$ 高度镜像对称的结果：

$$\nabla s = \nabla R - \nabla(\mathbf{R}\cdot\boldsymbol{\beta}) = -\boldsymbol{\beta} + \frac{\mathbf{n}}{\kappa}\left[1 - \beta^2 + \frac{R}{c}(\mathbf{n}\cdot\dot{\boldsymbol{\beta}})\right] = -\boldsymbol{\beta} + \frac{\alpha}{\kappa}\mathbf{n}.$$

现在把 $\nabla s$ 与 $\frac{1}{c}\frac{\partial s}{\partial t}$ 代回 $\mathbf{E}$ 的表达式，可见 $-\boldsymbol{\beta}$ 与 $+\boldsymbol{\beta}$ 奇迹般地精确抵消：

$$\nabla s + \boldsymbol{\beta}\left(\frac{1}{c}\frac{\partial s}{\partial t}\right) = \left(-\boldsymbol{\beta} + \frac{\alpha}{\kappa}\mathbf{n}\right) + \boldsymbol{\beta}\left(1 - \frac{\alpha}{\kappa}\right) = \frac{\alpha}{\kappa}(\mathbf{n} - \boldsymbol{\beta}).$$

因此整个电场化为

$$\mathbf{E} = \frac{q}{R^2\kappa^3}\left[\frac{1}{\gamma^2} + \frac{R}{c}(\mathbf{n}\cdot\dot{\boldsymbol{\beta}})\right](\mathbf{n} - \boldsymbol{\beta}) - \frac{q}{cR\kappa^2}\dot{\boldsymbol{\beta}}.$$

按 $R$ 的幂次（恰好也是不含 $\dot{\boldsymbol{\beta}}$ 与含 $\dot{\boldsymbol{\beta}}$ 两部分）自然拆分，并在含 $\dot{\boldsymbol{\beta}}$ 项中利用三重矢积恒等式

$$\mathbf{n}\times\big[(\mathbf{n}-\boldsymbol{\beta})\times\dot{\boldsymbol{\beta}}\big] = (\mathbf{n}\cdot\dot{\boldsymbol{\beta}})(\mathbf{n}-\boldsymbol{\beta}) - \big(\mathbf{n}\cdot(\mathbf{n}-\boldsymbol{\beta})\big)\dot{\boldsymbol{\beta}} = (\mathbf{n}\cdot\dot{\boldsymbol{\beta}})(\mathbf{n}-\boldsymbol{\beta}) - \kappa\dot{\boldsymbol{\beta}},$$

终于得到任意运动点电荷的完整电场公式：

$$\boxed{\mathbf{E}(\mathbf{r},t) = \underbrace{q\left[\frac{(\mathbf{n}-\boldsymbol{\beta})(1-\beta^2)}{R^2(1-\boldsymbol{\beta}\cdot\mathbf{n})^3}\right]_{t_r}}_{\displaystyle \mathbf{E}_{\mathrm{vel}}\text{（速度场）}} + \underbrace{\frac{q}{c}\left[\frac{\mathbf{n}\times\big[(\mathbf{n}-\boldsymbol{\beta})\times\dot{\boldsymbol{\beta}}\big]}{R(1-\boldsymbol{\beta}\cdot\mathbf{n})^3}\right]_{t_r}}_{\displaystyle \mathbf{E}_{\mathrm{acc}}\text{（加速度场）}}.}$$

### 4.3 磁场与普遍关系 $\mathbf{B} = \mathbf{n}\times\mathbf{E}$

用同样的中间结果计算磁场 $\mathbf{B} = \nabla\times\mathbf{A} = \nabla\times(q\boldsymbol{\beta}/s)$：

$$\mathbf{B} = \frac{q}{s}(\nabla\times\boldsymbol{\beta}) - \frac{q}{s^2}(\nabla s)\times\boldsymbol{\beta}.$$

由于 $(\nabla\times\boldsymbol{\beta})_i = \epsilon_{ijk}(\partial_j t_r)\dot{\beta}_k = -\frac{1}{c\kappa}(\mathbf{n}\times\dot{\boldsymbol{\beta}})_i$ 且 $(\nabla s)\times\boldsymbol{\beta} = \left(-\boldsymbol{\beta}+\frac{\alpha}{\kappa}\mathbf{n}\right)\times\boldsymbol{\beta} = \frac{\alpha}{\kappa}(\mathbf{n}\times\boldsymbol{\beta})$，立即得出

$$\mathbf{B} = -\frac{q}{cs\kappa}(\mathbf{n}\times\dot{\boldsymbol{\beta}}) - \frac{q\alpha}{s^2\kappa}(\mathbf{n}\times\boldsymbol{\beta}) = \mathbf{n}\times\left[\frac{q\alpha}{s^2\kappa}(\mathbf{n}-\boldsymbol{\beta}) - \frac{q}{cs\kappa}\dot{\boldsymbol{\beta}}\right].$$

括号内恰好就是完整的 $\mathbf{E}(\mathbf{r},t)$！从而对**单个点电荷的任意运动**（无论是速度场还是加速度场，无论近场还是远场），磁感应强度始终满足极其简洁的严格关系：

$$\boxed{\mathbf{B}(\mathbf{r},t) = \big[\mathbf{n}\big]_{t_r}\times\mathbf{E}(\mathbf{r},t).}$$

特别地，对速度场还有 $\mathbf{n}\times(\mathbf{n}-\boldsymbol{\beta}) = \boldsymbol{\beta}\times\mathbf{n} = \boldsymbol{\beta}\times(\mathbf{n}-\boldsymbol{\beta})$，故 $\mathbf{B}_{\mathrm{vel}} = \mathbf{n}\times\mathbf{E}_{\mathrm{vel}} = \boldsymbol{\beta}\times\mathbf{E}_{\mathrm{vel}}$；而在非相对论极限 $\beta\ll 1$ 下，$\mathbf{E}_{\mathrm{vel}}\approx \frac{q\mathbf{n}}{R^2}$、$\mathbf{B}_{\mathrm{vel}}\approx \frac{q\mathbf{v}\times\mathbf{n}}{cR^2}$，回归静态库仑定律与运动点电荷的 Biot–Savart 公式。

## 5. 速度场与加速度场：束缚场与辐射的本质分界

上面拆出的两项绝非纯粹的代数分组，它们代表着两类物理性质截然不同的电磁场。

### 5.1 速度场：广义库仑场与 Heaviside 椭球

速度场 $\mathbf{E}_{\mathrm{vel}} \propto 1/R^2$ 仅依赖于推迟时刻的速度 $\boldsymbol{\beta}$，不含加速度。当电荷做**匀速直线运动**（$\dot{\boldsymbol{\beta}}=\mathbf{0}$）时，加速度场严格为零，空间中只剩速度场。此时用观测时刻 $t$ 电荷的**当前位置** $\mathbf{w}(t) = \mathbf{w}(t_r) + \mathbf{v}(t-t_r) = \mathbf{w}(t_r) + R\boldsymbol{\beta}$ 来改写速度场，会浮现一个著名的相对论奇迹。

记当前位置到场点的位移为 $\mathbf{R}_0 \equiv \mathbf{r} - \mathbf{w}(t)$，则

$$\mathbf{R}_0 = \big(\mathbf{r} - \mathbf{w}(t_r)\big) - R\boldsymbol{\beta} = R(\mathbf{n} - \boldsymbol{\beta}).$$

分子中的矢量 $(\mathbf{n}-\boldsymbol{\beta})$ 恰好沿着**当前位移** $\mathbf{R}_0$！也就是说，**匀速运动点电荷的电场严格指向其当前瞬时位置，而非推迟位置**。这并不违背因果律：如果电荷一直在匀速运动，场根据历史速度所做的线性外推恰好命中当前位置；一旦电荷在某刻突然改变速度，外推失灵的消息以光速向外传播，外区场线仍会短暂指向“幽灵”外推位置直到光锥抵达。

进一步用 $\mathbf{R}_0$ 与 $\mathbf{v}$ 的夹角 $\theta$ 消去推迟量 $R\kappa$。将 $R_0^2 = (\mathbf{R}-R\boldsymbol{\beta})^2$ 与 $(R\kappa)^2 = (R-\mathbf{R}\cdot\boldsymbol{\beta})^2$ 相减：

$$R_0^2 - (R\kappa)^2 = R^2\beta^2 - (\mathbf{R}\cdot\boldsymbol{\beta})^2 = \lvert\mathbf{R}\times\boldsymbol{\beta}\rvert^2 = \lvert\mathbf{R}_0\times\boldsymbol{\beta}\rvert^2 = R_0^2\beta^2\sin^2\theta,$$

从而 $R\kappa = R_0\sqrt{1-\beta^2\sin^2\theta}$。代回 $\mathbf{E}_{\mathrm{vel}} = \frac{q(1-\beta^2)}{(R\kappa)^3}\mathbf{R}_0$，即得 **Heaviside 椭球场**（与[第 12 章](12-covariant-electrodynamics.md)中直接对静库仑场作洛伦兹变换所得完全一致）：

$$\boxed{\mathbf{E}(\mathbf{r},t) = \frac{q(1-\beta^2)}{R_0^2(1-\beta^2\sin^2\theta)^{3/2}}\,\hat{\mathbf{R}}_0, \qquad \mathbf{B}(\mathbf{r},t) = \boldsymbol{\beta}\times\mathbf{E}(\mathbf{r},t).}$$

其几何特征鲜明：沿运动方向（$\theta=0,\pi$）电场被削弱为 $E_\parallel = \frac{q}{\gamma^2 R_0^2}$；垂直于运动方向（$\theta=\pi/2$）电场被增强为 $E_\perp = \frac{\gamma q}{R_0^2}$。当 $\beta\to 1$ 时，电力线高度压扁成一个与速度垂直、张角 $\Delta\theta\sim 1/\gamma$ 的“煎饼”（Heaviside 椭球），且 $\mathbf{E}\perp\mathbf{B}$、$\lvert\mathbf{B}\rvert\approx\lvert\mathbf{E}\rvert$，在横向观察者看来几乎等同于一束短暂扫过的平面电磁波脉冲（这正是高能物理中 Weizsäcker–Williams 等效光子近似的物理起点）。尽管场强在横向上很强，这套场仍以 $1/R_0^2$ 衰减，像外衣一样被电荷拖着同步平移，**不会向无穷远带走任何净能量**。

### 5.2 加速度场与辐射的数学判据

与速度场形成鲜明对比，加速度场 $\mathbf{E}_{\mathrm{acc}}$ 具备自由电磁波的全部局部特征：
- **严格横波性**：由外积结构立得 $\mathbf{n}\cdot\mathbf{E}_{\mathrm{acc}} = 0$，再结合 $\mathbf{B}_{\mathrm{acc}} = \mathbf{n}\times\mathbf{E}_{\mathrm{acc}}$，知 $\mathbf{E}_{\mathrm{acc}}$、$\mathbf{B}_{\mathrm{acc}}$ 与传播方向 $\mathbf{n}$ 构成右手正交三元组，且 $\lvert\mathbf{B}_{\mathrm{acc}}\rvert = \lvert\mathbf{E}_{\mathrm{acc}}\rvert$；
- **长程 $1/R$ 衰减**：它按 $1/R$ 而非 $1/R^2$ 缓慢下降，因此在足够远处必然压倒速度场。

决定一团场能否称为**辐射（radiation）**的严格物理判据，在于它能否将不可逆的能量输送到空间无穷远。由[第 7 章](07-conservation-laws-fields.md)的 Poynting 矢量 $\mathbf{S} = \frac{c}{4\pi}(\mathbf{E}\times\mathbf{B})$ 及 $\mathbf{B}=\mathbf{n}\times\mathbf{E}$，径向能流密度为

$$\mathbf{S}\cdot\mathbf{n} = \frac{c}{4\pi}\big(\mathbf{E}\times(\mathbf{n}\times\mathbf{E})\big)\cdot\mathbf{n} = \frac{c}{4\pi}\lvert\mathbf{n}\times\mathbf{E}\rvert^2.$$

将总电场 $\mathbf{E} = \mathbf{E}_{\mathrm{vel}} + \mathbf{E}_{\mathrm{acc}}$ 代入并按 $R$ 的幂次归类：
- **速度–速度项** $\propto \lvert\mathbf{E}_{\mathrm{vel}}\rvert^2 \propto 1/R^4$；
- **速度–加速度交叉项** $\propto \lvert\mathbf{E}_{\mathrm{vel}}\rvert\lvert\mathbf{E}_{\mathrm{acc}}\rvert \propto 1/R^3$；
- **加速度–加速度项** $\mathbf{S}_{\mathrm{rad}} = \frac{c}{4\pi}\lvert\mathbf{E}_{\mathrm{acc}}\rvert^2\,\mathbf{n} \propto 1/R^2$。

现在以推迟位置 $\mathbf{w}(t_r)$ 为球心作半径为 $R$ 的大球面（面元 $\mathrm{d}a = R^2\,\mathrm{d}\Omega$），计算穿过球面的总功率并令 $R\to\infty$：

$$P_{\mathrm{rad}} = \lim_{R\to\infty}\oint_{S_R} (\mathbf{S}\cdot\mathbf{n})\,R^2\,\mathrm{d}\Omega = \lim_{R\to\infty}\oint_{S_R}\left[\mathcal{O}\!\left(\frac{1}{R^2}\right) + \mathcal{O}\!\left(\frac{1}{R}\right) + R^2(\mathbf{S}_{\mathrm{rad}}\cdot\mathbf{n})\right]\mathrm{d}\Omega.$$

前两项在 $R\to\infty$ 时严格消失——速度场属于**束缚场（bound field）**，只在电荷周围随行；交叉项仅在近区参与场能量的局部往返交换。**唯有加速度场给出的 $1/R^2$ 能流与球面积 $R^2$ 精确抵消，留下有限且与 $R$ 无关的逃逸能量通量**：

$$\frac{\mathrm{d}W}{\mathrm{d}t\,\mathrm{d}\Omega} = R^2(\mathbf{S}_{\mathrm{rad}}\cdot\mathbf{n}) = \frac{q^2}{4\pi c}\frac{\big\lvert\mathbf{n}\times\big[(\mathbf{n}-\boldsymbol{\beta})\times\dot{\boldsymbol{\beta}}\big]\big\rvert^2}{(1-\boldsymbol{\beta}\cdot\mathbf{n})^6}.$$

这里还要区分观测者时钟 $\mathrm{d}t$ 与电荷发射时钟 $\mathrm{d}t_r$：由于 $\frac{\mathrm{d}t}{\mathrm{d}t_r} = \kappa = 1-\boldsymbol{\beta}\cdot\mathbf{n}$，电荷在单位**推迟时间**内向单位立体角发射的辐射功率为

$$\boxed{\frac{\mathrm{d}P}{\mathrm{d}\Omega} \equiv \frac{\mathrm{d}W}{\mathrm{d}t_r\,\mathrm{d}\Omega} = \kappa\,\frac{\mathrm{d}W}{\mathrm{d}t\,\mathrm{d}\Omega} = \frac{q^2}{4\pi c}\frac{\big\lvert\mathbf{n}\times\big[(\mathbf{n}-\boldsymbol{\beta})\times\dot{\boldsymbol{\beta}}\big]\big\rvert^2}{(1-\boldsymbol{\beta}\cdot\mathbf{n})^5}.}$$

这也为下一章计算 Larmor 公式、同步辐射与轫致辐射准备好了全部出发点。下表对照总结两类场的本质差异：

| 物理特征 | 速度场（广义库仑场）$\mathbf{E}_{\mathrm{vel}}$ | 加速度场（辐射场）$\mathbf{E}_{\mathrm{acc}}$ |
| --- | --- | --- |
| 源的依赖 | 仅依赖推迟速度 $\boldsymbol{\beta}$ | 正比于推迟加速度 $\dot{\boldsymbol{\beta}}$ |
| 距离标度律 | $\propto 1/R^2$ | $\propto 1/R$ |
| 相对 $\mathbf{n}$ 的方向 | 沿 $\mathbf{n}-\boldsymbol{\beta}$（含纵分量） | 严格横向，$\mathbf{n}\cdot\mathbf{E}_{\mathrm{acc}}=0$ |
| 与磁场关系 | $\mathbf{B}_{\mathrm{vel}} = \mathbf{n}\times\mathbf{E}_{\mathrm{vel}} = \boldsymbol{\beta}\times\mathbf{E}_{\mathrm{vel}}$，$\lvert\mathbf{B}_{\mathrm{vel}}\rvert \lt \lvert\mathbf{E}_{\mathrm{vel}}\rvert$ | $\mathbf{B}_{\mathrm{acc}} = \mathbf{n}\times\mathbf{E}_{\mathrm{acc}}$，$\lvert\mathbf{B}_{\mathrm{acc}}\rvert = \lvert\mathbf{E}_{\mathrm{acc}}\rvert$ |
| 无穷远能量通量 | 零（$\mathbf{S}\cdot\mathbf{n}\propto 1/R^4$，乘 $R^2$ 后趋于零） | 有限非零（$\mathbf{S}_{\mathrm{rad}}\cdot\mathbf{n}\propto 1/R^2$，乘 $R^2$ 后为常数） |
| 物理本质 | 绑定于电荷随行的束缚场（匀速时为 Heaviside 椭球） | 脱离电荷独立远去的自由辐射场 |

## 小结

本章完整打通了从含时源到辐射场的动力学桥梁：

1. **Green 函数与推迟势**：由因果性从 $\Box A^\mu = \frac{4\pi}{c}J^\mu$ 选出推迟 Green 函数 $G_{\mathrm{ret}} = \frac{\delta(t'-(t-R/c))}{R}$（协变形式 $D_{\mathrm{ret}}=2\theta(x^0-x'^0)\delta((x-x')^2)$），给出一般推迟势与 Jefimenko 方程；电荷守恒 $\partial_\mu J^\mu=0$ 自动保证了推迟势满足 Lorenz 规范。
2. **Liénard–Wiechert 势**：光锥方程 $c(t-t_r)=\lvert\mathbf{r}-\mathbf{w}(t_r)\rvert$ 唯一确定推迟时间 $t_r$，坍缩信息壳的扫过效应（或协变 $\delta$ 函数雅可比）给出关键因子 $\kappa=1-\boldsymbol{\beta}\cdot\mathbf{n}$，使 $A^\mu = \left.\frac{q u^\mu}{R_\nu u^\nu}\right|_{\tau_r}$，即 $\phi=\left.\frac{q}{R\kappa}\right|_{t_r}$、$\mathbf{A}=\left.\frac{q\boldsymbol{\beta}}{R\kappa}\right|_{t_r}$。
3. **两类场的自然分离**：通过隐函数导数 $\partial_t t_r = 1/\kappa$、$\nabla t_r = -\mathbf{n}/(c\kappa)$ 严格求导，完整电磁场分解为 $1/R^2$ 的速度场（匀速时指向当前位置并压扁为 Heaviside 椭球，无无穷远能流）与 $1/R$ 的加速度场（横波、$\mathbf{B}_{\mathrm{rad}}=\mathbf{n}\times\mathbf{E}_{\mathrm{rad}}$、Poynting 能流 $\propto 1/R^2$ 带来有限辐射功率）。

**通向下游的接口**：下一章（第 15 章 辐射与辐射反作用）将直接从本章的推迟势远场多极展开与加速度场角分布公式 $\frac{\mathrm{d}P}{\mathrm{d}\Omega}$ 出发，推导偶极辐射、Larmor/Liénard 辐射功率公式与轫致辐射，并直面“加速电荷受自身辐射场反作用”这一经典电动力学的根本困难——那也是通往 [QFT 书](../../qft-sm/README.md)量子电动力学（QED）的入口。

## 自检问题

**1.** 直接验证推迟 Green 函数 $G_{\mathrm{ret}}(\mathbf{r},t;\mathbf{r}',t') = \frac{\delta(t-t'-R/c)}{R}$ 满足非齐次波动方程 $\left(\frac{1}{c^2}\frac{\partial^2}{\partial t^2}-\nabla^2\right)G_{\mathrm{ret}} = 4\pi\,\delta^{(3)}(\mathbf{r}-\mathbf{r}')\,\delta(t-t')$（需同时处理 $R\gt 0$ 区域与包含 $R=0$ 的奇点邻域）；并说明为什么数学上同样成立的超前解 $G_{\mathrm{adv}}$ 与半推迟半超前解 $\frac{1}{2}(G_{\mathrm{ret}}+G_{\mathrm{adv}})$ 在宏观经典辐射问题中被舍弃。

<details markdown="1"><summary>点击显示答案</summary>

不失一般性设 $\mathbf{r}'=\mathbf{0},\,t'=0$，令 $r=\lvert\mathbf{r}\rvert$，并先用任意光滑测试函数 $f(t)$（最终取 $f\to\delta$）检验广义函数 $u(\mathbf{r},t) = \frac{f(t-r/c)}{r}$。

1. **$r\gt 0$ 区域**：球坐标径向拉普拉斯算符作用于 $u$ 得

$$\nabla^2 u = \frac{1}{r}\frac{\partial^2}{\partial r^2}\big(r u\big) = \frac{1}{r}\frac{\partial^2}{\partial r^2} f\!\left(t-\frac{r}{c}\right) = \frac{1}{c^2 r} f''\!\left(t-\frac{r}{c}\right) = \frac{1}{c^2}\frac{\partial^2 u}{\partial t^2}.$$

故在一切 $r\gt 0$ 处，$\left(\frac{1}{c^2}\partial_t^2 - \nabla^2\right)u = 0$ 严格成立。

2. **$r=0$ 奇点邻域**：取半径为 $\epsilon\to 0^+$ 的小球 $B_\epsilon$ 对 $(\frac{1}{c^2}\partial_t^2 - \nabla^2)u$ 作体积分。时间导数项为

$$\int_{B_\epsilon}\frac{1}{c^2}\frac{\partial^2 u}{\partial t^2}\,\mathrm{d}^3 r = \frac{1}{c^2}\int_0^\epsilon \frac{f''(t-r/c)}{r}\cdot 4\pi r^2\,\mathrm{d}r = \mathcal{O}(\epsilon^2) \xrightarrow{\epsilon\to 0} 0.$$

拉普拉斯项用 Gauss 散度定理化为球面通量：

$$-\int_{B_\epsilon}\nabla^2 u\,\mathrm{d}^3 r = -\oint_{\partial B_\epsilon} \frac{\partial u}{\partial r}\,r^2\,\mathrm{d}\Omega = -4\pi \epsilon^2\left[-\frac{f(t-\epsilon/c)}{\epsilon^2} - \frac{f'(t-\epsilon/c)}{c\epsilon}\right] \xrightarrow{\epsilon\to 0} 4\pi f(t).$$

令 $f(t)\to\delta(t)$，即证 $\left(\frac{1}{c^2}\partial_t^2 - \nabla^2\right)\frac{\delta(t-r/c)}{r} = 4\pi\,\delta^{(3)}(\mathbf{r})\,\delta(t)$。

3. **舍弃超前解与对称解的物理原因**：$G_{\mathrm{adv}}$ 对应电磁波在源开始振荡**之前**就从空间无穷远精确汇聚到源点，要求无穷远处预先存在与未来源运动高度相干的入射波，违背因果律与宏观热力学/辐射边界条件（$A^\mu_{\mathrm{in}}=0$）；而对称解 $\frac{1}{2}(G_{\mathrm{ret}}+G_{\mathrm{adv}})$ 虽在 Feynman–Wheeler 吸收体理论中有特殊讨论，但对孤立源会导致半数能量在发射前先到达，且自由源无净能量损失，与实验观测到的偶极天线和加速电荷的纯向外辐射相矛盾。

</details>

**2.** 已知运动点电荷的速度场为 $\mathbf{E}_{\mathrm{vel}} = \left.\frac{q(1-\beta^2)(\mathbf{n}-\boldsymbol{\beta})}{R^2(1-\boldsymbol{\beta}\cdot\mathbf{n})^3}\right|_{t_r}$。当电荷做匀速直线运动（$\mathbf{v}=\text{const}$）时，严格证明电场精确指向当前位置 $\mathbf{w}(t)$ 并化为 Heaviside 椭球公式 $\mathbf{E} = \frac{q(1-\beta^2)}{R_0^2(1-\beta^2\sin^2\theta)^{3/2}}\hat{\mathbf{R}}_0$；再对以 $\mathbf{w}(t)$ 为球心的球面直接积分 $\oint \mathbf{E}\cdot\mathrm{d}\mathbf{a}$，验证其总电通量仍严格等于 $4\pi q$。

<details markdown="1"><summary>点击显示答案</summary>

1. **指向当前位置与 Heaviside 公式**：因 $\mathbf{v}$ 恒定，电荷在 $t_r$ 到 $t$ 之间的位移为 $\mathbf{v}(t-t_r) = \boldsymbol{\beta}R$，故从当前位置指向场点的矢量为

$$\mathbf{R}_0 = \mathbf{r} - \mathbf{w}(t) = \mathbf{r} - \mathbf{w}(t_r) - R\boldsymbol{\beta} = R(\mathbf{n}-\boldsymbol{\beta}).$$

于是速度场立即改写为 $\mathbf{E} = \frac{q(1-\beta^2)}{(R\kappa)^3}\mathbf{R}_0$，严格沿 $\hat{\mathbf{R}}_0$ 方向。为了把 $R\kappa = R-\mathbf{R}\cdot\boldsymbol{\beta}$ 用 $R_0$ 与夹角 $\theta$（$\mathbf{R}_0$ 与 $\boldsymbol{\beta}$ 之夹角）表示，将两式平方作差：

$$R_0^2 - (R\kappa)^2 = \big(R^2 - 2R\mathbf{R}\cdot\boldsymbol{\beta} + R^2\beta^2\big) - \big(R^2 - 2R\mathbf{R}\cdot\boldsymbol{\beta} + (\mathbf{R}\cdot\boldsymbol{\beta})^2\big) = R^2\beta^2 - (\mathbf{R}\cdot\boldsymbol{\beta})^2 = \lvert\mathbf{R}\times\boldsymbol{\beta}\rvert^2.$$

又因 $\mathbf{R} = \mathbf{R}_0 + R\boldsymbol{\beta}$，有 $\mathbf{R}\times\boldsymbol{\beta} = \mathbf{R}_0\times\boldsymbol{\beta}$，其模方为 $R_0^2\beta^2\sin^2\theta$。因 $R\kappa\gt 0$，得 $R\kappa = R_0\sqrt{1-\beta^2\sin^2\theta}$。代回即得

$$\mathbf{E}(\mathbf{r},t) = \frac{q(1-\beta^2)}{R_0^2(1-\beta^2\sin^2\theta)^{3/2}}\,\hat{\mathbf{R}}_0.$$

2. **Gauss 定律验证**：取以当前位置 $\mathbf{w}(t)$ 为球心、半径为 $R_0$ 的球面，极轴沿 $\mathbf{v}$，面元 $\mathrm{d}\mathbf{a} = R_0^2\sin\theta\,\mathrm{d}\theta\,\mathrm{d}\varphi\,\hat{\mathbf{R}}_0$：

$$\oint \mathbf{E}\cdot\mathrm{d}\mathbf{a} = 2\pi q(1-\beta^2)\int_0^\pi \frac{\sin\theta\,\mathrm{d}\theta}{(1-\beta^2\sin^2\theta)^{3/2}}.$$

作代换 $u = \cos\theta$（$\sin^2\theta = 1-u^2$，$\sin\theta\,\mathrm{d}\theta = -\mathrm{d}u$），分母变为 $(1-\beta^2 + \beta^2 u^2)^{3/2}$。利用标准原函数 $\frac{\mathrm{d}}{\mathrm{d}u}\left[\frac{u}{\sqrt{a+b u^2}}\right] = \frac{a}{(a+b u^2)^{3/2}}$（其中 $a=1-\beta^2,\,b=\beta^2$），直接积出：

$$\oint \mathbf{E}\cdot\mathrm{d}\mathbf{a} = 2\pi q \left[\frac{u}{\sqrt{1-\beta^2 + \beta^2 u^2}}\right]_{-1}^{1} = 2\pi q \left(\frac{1}{1} - \frac{-1}{1}\right) = 4\pi q.$$

虽然电场线在横向上剧烈集中、纵向上极度稀疏，总电通量与速度 $\beta$ 完全无关，再次体现了电荷 $q$ 的洛伦兹标量不变性。

</details>

**3.** 不依赖一般积分的分布分部证明，直接用第 4 节求出的隐函数导数公式（$\frac{\partial t_r}{\partial t}=\frac{1}{\kappa}$、$\nabla t_r=-\frac{\mathbf{n}}{c\kappa}$、$\frac{1}{c}\frac{\partial s}{\partial t}=1-\frac{\alpha}{\kappa}$、$\nabla s = -\boldsymbol{\beta}+\frac{\alpha}{\kappa}\mathbf{n}$）计算运动点电荷 Liénard–Wiechert 势的 $\frac{1}{c}\frac{\partial\phi}{\partial t} + \nabla\cdot\mathbf{A}$，证明它对任意加速轨迹恒为零。

<details markdown="1"><summary>点击显示答案</summary>

将 $\phi = q/s$ 与 $\mathbf{A} = q\boldsymbol{\beta}/s$（其中 $s = R\kappa$，$\alpha = 1-\beta^2 + \frac{R}{c}(\mathbf{n}\cdot\dot{\boldsymbol{\beta}})$）分别求导：

1. **标势的时间导数**：

$$\frac{1}{c}\frac{\partial\phi}{\partial t} = -\frac{q}{s^2}\left(\frac{1}{c}\frac{\partial s}{\partial t}\right) = -\frac{q}{s^2}\left(1 - \frac{\alpha}{\kappa}\right).$$

2. **矢势的空间散度**：

$$\nabla\cdot\mathbf{A} = \frac{q}{s}(\nabla\cdot\boldsymbol{\beta}) - \frac{q}{s^2}(\boldsymbol{\beta}\cdot\nabla s).$$

逐项计算其中的两部分：

$$\nabla\cdot\boldsymbol{\beta} = \partial_i\beta_i = \dot{\beta}_i\,\partial_i t_r = -\frac{\mathbf{n}\cdot\dot{\boldsymbol{\beta}}}{c\kappa},$$

$$\boldsymbol{\beta}\cdot\nabla s = \boldsymbol{\beta}\cdot\left(-\boldsymbol{\beta} + \frac{\alpha}{\kappa}\mathbf{n}\right) = -\beta^2 + \frac{\alpha}{\kappa}(\boldsymbol{\beta}\cdot\mathbf{n}).$$

3. **两项相加**：利用 $s = R\kappa$ 将第一项的 $\frac{1}{s}$ 化为 $\frac{s}{s^2} = \frac{R\kappa}{s^2}$：

$$\frac{1}{c}\frac{\partial\phi}{\partial t} + \nabla\cdot\mathbf{A} = \frac{q}{s^2}\left[-1 + \frac{\alpha}{\kappa} - R\kappa\cdot\frac{\mathbf{n}\cdot\dot{\boldsymbol{\beta}}}{c\kappa} + \beta^2 - \frac{\alpha}{\kappa}(\boldsymbol{\beta}\cdot\mathbf{n})\right].$$

合并含 $\frac{\alpha}{\kappa}$ 的两项：$\frac{\alpha}{\kappa}(1 - \boldsymbol{\beta}\cdot\mathbf{n}) = \frac{\alpha}{\kappa}\cdot\kappa = \alpha$。于是方括号内化为

$$-1 + \beta^2 + \alpha - \frac{R}{c}(\mathbf{n}\cdot\dot{\boldsymbol{\beta}}) = -(1-\beta^2) + \left[(1-\beta^2) + \frac{R}{c}(\mathbf{n}\cdot\dot{\boldsymbol{\beta}})\right] - \frac{R}{c}(\mathbf{n}\cdot\dot{\boldsymbol{\beta}}) \equiv 0.$$

速度项与加速度项各自精确抵消，直接验证了 Liénard–Wiechert 势对任意运动轨迹严格满足 Lorenz 规范条件 $\partial_\mu A^\mu = 0$。

</details>

**4.**（Purcell–Thomson 场线“扭结”图像）设点电荷 $q$ 在 $t'\lt 0$ 长期以恒定非相对论速度 $v\ll c$ 沿 $+z$ 轴运动，在极短时间 $0\le t'\le \Delta t$ 内匀减速（加速度大小 $a = v/\Delta t$）停在原点附近。考虑观察时刻 $t\gg\Delta t$：描述内区（$r\lt c(t-\Delta t)$）、薄壳区（$c(t-\Delta t)\lt r\lt ct$）与外区（$r\gt ct$）的电力线几何图像，并用无源区电通量守恒估算薄壳内的横向电场 $E_\perp$，验证它与第 4 节加速度场公式的非相对论极限完全一致。

<details markdown="1"><summary>点击显示答案</summary>

1. **三区电力线图像**：
   - **内区** $r \lt c(t-\Delta t)$：电荷已静止的消息早已到达，场是静止在原点（停驻位置 $z\approx \frac{1}{2}v\Delta t\ll vt$）的点电荷的各向同性径向库仑场，$E_r = q/r^2$。
   - **外区** $r \gt ct$：电荷开始减速的消息尚未抵达，外区电场仍保持匀速运动时的径向分布，所有电力线精准指向电荷若未减速本应到达的“幽灵位置” $z_{\mathrm{ghost}} = vt$。
   - **薄壳区** $c(t-\Delta t) \lt r \lt ct$：壳厚 $\Delta r = c\Delta t$，半径 $r \approx ct$。因薄壳内无电荷，满足 $\nabla\cdot\mathbf{E}=0$，电力线不能中断，必须从内区以原点为中心的极角 $\theta$ 射线，在厚度 $\Delta r$ 内猛烈弯折（产生“扭结”），对接到外区以 $z_{\mathrm{ghost}}=vt$ 为中心、同一极角 $\theta$ 的射线上（因 $v\ll c$，内外两区等通量圆锥张角相同）。

2. **横向场估算**：在球坐标基 $(\mathbf{n},\hat{\boldsymbol{\theta}})$ 中，$\hat{\mathbf{z}} = \cos\theta\,\mathbf{n} - \sin\theta\,\hat{\boldsymbol{\theta}}$（$\hat{\boldsymbol{\theta}}$ 指向极角 $\theta$ 增大的方向）。在半径 $r\approx ct$ 处，外区以幽灵位置 $z_{\mathrm{ghost}}=+vt$ 为起点的等通量射线相比内区射线整体沿 $+\hat{\mathbf{z}}$ 平移了 $vt\,\hat{\mathbf{z}}$，其垂直于 $\mathbf{n}$ 的横向偏移为

$$\Delta\mathbf{l}_\perp = (vt\,\hat{\mathbf{z}})_\perp = -(vt\sin\theta)\,\hat{\boldsymbol{\theta}} \approx -\frac{vr\sin\theta}{c}\,\hat{\boldsymbol{\theta}}.$$

沿电力线由内向外穿过薄壳（$\Delta r = c\Delta t$）时，切线斜率即横向场与径向场之比：

$$\frac{E_\theta}{E_r} = \frac{\Delta l_\theta}{\Delta r} = -\frac{(vr/c)\sin\theta}{c\Delta t} = -\frac{v r\sin\theta}{c^2\Delta t}.$$

代入 $E_r \approx q/r^2$ 与减速度大小 $a = v/\Delta t$，立得壳内横向辐射电场：

$$\mathbf{E}_\perp = -\frac{q}{r^2}\cdot\frac{a r\sin\theta}{c^2}\,\hat{\boldsymbol{\theta}} = -\frac{q a\sin\theta}{c^2 r}\,\hat{\boldsymbol{\theta}}.$$

3. **与严格加速度场公式对照**：取第 4.2 节 $\mathbf{E}_{\mathrm{acc}}$ 的非相对论极限（$\beta\ll 1,\,\kappa\to 1$），因 $\dot{\boldsymbol{\beta}}=\mathbf{a}/c$：

$$\mathbf{E}_{\mathrm{acc}} \approx \frac{q}{c^2 r}\,\mathbf{n}\times(\mathbf{n}\times\mathbf{a}) = \frac{q}{c^2 r}\big[(\mathbf{n}\cdot\mathbf{a})\mathbf{n} - \mathbf{a}\big] = -\frac{q}{c^2 r}\,\mathbf{a}_\perp.$$

减速对应 $\mathbf{a} = -a\hat{\mathbf{z}} = -a\cos\theta\,\mathbf{n} + a\sin\theta\,\hat{\boldsymbol{\theta}}$，其横向分量为 $\mathbf{a}_\perp = a\sin\theta\,\hat{\boldsymbol{\theta}}$，故 $\mathbf{E}_{\mathrm{acc}} = -\frac{qa\sin\theta}{c^2 r}\,\hat{\boldsymbol{\theta}}$，大小与方向皆与场线扭结法完全吻合。这一图像直观说明：**辐射本质上就是电荷加速时在电力线上抖出的、以光速向外传播的横向扭结**。

</details>

**5.** 从第 5.2 节的加速度场辐射角分布公式 $\frac{\mathrm{d}P}{\mathrm{d}\Omega} = \frac{q^2}{4\pi c}\frac{\lvert\mathbf{n}\times[(\mathbf{n}-\boldsymbol{\beta})\times\dot{\boldsymbol{\beta}}]\rvert^2}{(1-\boldsymbol{\beta}\cdot\mathbf{n})^5}$ 出发：(a) 在非相对论极限 $\beta\ll 1$ 下求角分布与全立体角积分，导出 Larmor 辐射功率公式；(b) 对直线加速的相对论电荷（$\boldsymbol{\beta}\parallel\dot{\boldsymbol{\beta}}$），解释观测者接收功率与电荷发射功率中 $\kappa$ 的幂次为何相差 1，并求出极端相对论极限（$\gamma\gg 1$）下辐射角分布的峰值角 $\theta_{\max}$。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 非相对论极限与 Larmor 公式**：当 $\beta\ll 1$ 时，$\kappa\to 1$ 且 $(\mathbf{n}-\boldsymbol{\beta})\times\dot{\boldsymbol{\beta}}\approx \mathbf{n}\times\dot{\boldsymbol{\beta}}$。设 $\theta$ 为观测方向 $\mathbf{n}$ 与加速度 $\mathbf{a}=c\dot{\boldsymbol{\beta}}$ 的夹角，则 $\lvert\mathbf{n}\times(\mathbf{n}\times\dot{\boldsymbol{\beta}})\rvert = \dot{\beta}\sin\theta = \frac{a}{c}\sin\theta$，故角分布为经典的“甜甜圈”形偶极图样：

$$\frac{\mathrm{d}P}{\mathrm{d}\Omega} = \frac{q^2 a^2}{4\pi c^3}\sin^2\theta.$$

对全立体角 $\mathrm{d}\Omega = \sin\theta\,\mathrm{d}\theta\,\mathrm{d}\varphi$ 积分（$\int_0^\pi \sin^3\theta\,\mathrm{d}\theta = \int_{-1}^1(1-u^2)\,\mathrm{d}u = \frac{4}{3}$）：

$$P = \frac{q^2 a^2}{4\pi c^3}\cdot 2\pi\cdot\frac{4}{3} = \frac{2 q^2 a^2}{3 c^3},$$

这正是高斯制下的 **Larmor 公式**。

**(b) 相对论直线加速的幂次差与前向聚束角 $\theta_{\max}$**：
- **为何差一次幂**：观测者处单位立体角在时间间隔 $\mathrm{d}t$ 内收到的能量为 $\mathrm{d}W = R^2(\mathbf{S}_{\mathrm{rad}}\cdot\mathbf{n})\,\mathrm{d}t\,\mathrm{d}\Omega \propto \kappa^{-6}\,\mathrm{d}t\,\mathrm{d}\Omega$。但这批能量是在电荷的推迟时间间隔 $\mathrm{d}t_r$ 内发射的，由于电荷在发射期间随波前同向或反向移动，光锥关系给出 $\mathrm{d}t = (1-\boldsymbol{\beta}\cdot\mathbf{n})\,\mathrm{d}t_r = \kappa\,\mathrm{d}t_r$（与多普勒时间压缩相同）。因此用电荷自身发射速率衡量的功率 $\frac{\mathrm{d}W}{\mathrm{d}t_r\,\mathrm{d}\Omega} = \kappa\frac{\mathrm{d}W}{\mathrm{d}t\,\mathrm{d}\Omega}$ 恰好少一个 $\kappa$ 因子，呈现 $\kappa^{-5}$。
- **峰值角 $\theta_{\max}$**：因 $\boldsymbol{\beta}\parallel\dot{\boldsymbol{\beta}}$，有 $\boldsymbol{\beta}\times\dot{\boldsymbol{\beta}}=\mathbf{0}$，故分子中 $\lvert\mathbf{n}\times[(\mathbf{n}-\boldsymbol{\beta})\times\dot{\boldsymbol{\beta}}]\rvert^2 = \frac{a^2}{c^2}\sin^2\theta$，角分布化为

$$\frac{\mathrm{d}P}{\mathrm{d}\Omega} = \frac{q^2 a^2}{4\pi c^3}\frac{\sin^2\theta}{(1-\beta\cos\theta)^5}.$$

令 $f(\theta) = \frac{\sin^2\theta}{(1-\beta\cos\theta)^5}$ 并求极值 $\frac{\mathrm{d}}{\mathrm{d}\theta}\ln f = 0$：

$$\frac{2\cos\theta}{\sin\theta} - \frac{5\beta\sin\theta}{1-\beta\cos\theta} = 0 \implies 3\beta\cos^2\theta + 2\cos\theta - 5\beta = 0.$$

解得精确峰值角满足 $\cos\theta_{\max} = \frac{\sqrt{1+15\beta^2}-1}{3\beta}$。在极端相对论极限 $\gamma\gg 1$ 下，$\theta$ 很小，令 $\beta \approx 1 - \frac{1}{2\gamma^2}$、$\cos\theta \approx 1 - \frac{\theta^2}{2}$，则 $1-\beta\cos\theta \approx \frac{1}{2}(\gamma^{-2}+\theta^2)$，于是

$$f(\theta) \approx \frac{32\,\theta^2}{(\gamma^{-2}+\theta^2)^5}.$$

对 $u=\theta^2$ 求导得 $(\gamma^{-2}+u) - 5u = 0 \implies u = \frac{1}{4\gamma^2}$，即

$$\theta_{\max} \approx \frac{1}{2\gamma}.$$

这表明极端相对论加速电荷的辐射不再对称分布在垂直平面，而是强烈地向前折叠成一个张角 $\sim 1/\gamma$ 的窄锥——即**相对论聚束效应（relativistic beaming / headlight effect）**。

</details>

## 参考

- **Griffiths**, *Introduction to Electrodynamics*（第 4 版），第 10 章（10.2 节推迟势与 Jefimenko 方程、10.3 节 Liénard–Wiechert 势与运动点电荷的场，注意原书用 SI 制）。
- **Jackson**, *Classical Electrodynamics*（第 3 版），第 6.4 节（Green 函数与推迟解）、第 12.11 节（协变 Liénard–Wiechert 势）、第 14.1 节（运动电荷电磁场的推导与速度/加速度场分解，原书 14 章用高斯制）。
- **Landau & Lifshitz**, *The Classical Theory of Fields*（《场论》卷 2），第 62–63 节（推迟势与 Liénard–Wiechert 势的协变推导与场强公式，高斯制主线）。
- **本仓库上下游笔记**：上游 [第 7 章 场的守恒律](07-conservation-laws-fields.md)、[第 12 章 电动力学的协变形式](12-covariant-electrodynamics.md)；单位制对照见附录 [第 16 章](16-units-conversion-appendix.md)；下游第 15 章（辐射与辐射反作用）及 [QFT 书](../../qft-sm/README.md)。
