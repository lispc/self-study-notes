# 辐射与场的反作用：从电偶极到经典电动力学的边界

> **路线图位置**：电动力学 · 第 4 部分（辐射与场的反作用）· 第 15 章  
> **前置知识**：[第 3 章 多极展开与电介质](03-multipole-expansion-dielectrics.md)、[第 7 章 场的守恒律](07-conservation-laws-fields.md)、[第 12 章 电动力学的协变形式](12-covariant-electrodynamics.md)、[第 14 章 推迟势与 Liénard–Wiechert 势](14-retarded-potentials-lienard-wiechert.md)  
> **学习目标**：掌握局域振荡源在远场区（$d \ll \lambda \ll r$）的电偶极辐射场、角分布与总功率，理解磁偶极与电四极辐射的 $(v/c)^2$ 抑制律；从 Liénard–Wiechert 场与洛伦兹协变性推导 Larmor 公式与相对论 Liénard 公式，厘清直线加速与圆周同步辐射在相同外力下的功率悬殊，建立前向聚束与轫致辐射的物理图像；由能量守恒导出 Abraham–Lorentz 力与相对论 Abraham–Lorentz–Dirac 四维力；剖析点电荷自能发散、逃逸解与预加速等经典困难，并以经典氢原子的辐射坍缩将接力棒交给量子力学与 QED。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。本章相对论部分沿用第 11–12 章与 [QFT 书](../../qft-sm/README.md)的 Minkowski 度规号差 $\eta_{\mu\nu}=\mathrm{diag}(+1,-1,-1,-1)$，显式保留光速 $c$。

## 1. 一句话总结

**只要电荷在加速，它产生的 $1/r$ 推迟场就会把能量不可逆地送往无穷远（电磁辐射）；为了守恒，辐射场必须反作用于电荷本身，但一旦把点电荷与自身辐射场的耦合认真算到底，经典电动力学便在经典电子半径 $r_e$、特征时间 $\tau_0$ 与原子尺度上接连撞上发散、因果律破缺与原子坍缩——这三道裂缝恰好标出了经典场论的边界，直接催生了量子力学与量子电动力学（QED）。**

## 2. 局域振荡源的远场辐射：电偶极、磁偶极与电四极

### 2.1 辐射区的尺度层次：$d \ll \lambda \ll r$

根据[第 7 章](07-conservation-laws-fields.md)，通过半径为 $r$ 的大球面逃逸到无穷远的电磁功率由 Poynting 矢量 $\mathbf{S}=\frac{c}{4\pi}\mathbf{E}\times\mathbf{B}$ 决定：

$$P = \lim_{r\to\infty}\oint_{S_r} \mathbf{S}\cdot\hat{\mathbf{n}}\,r^2\,\mathrm{d}\Omega.$$

只有随距离按 $1/r$ 衰减的**辐射场**才能让 $r^2 S$ 在 $r\to\infty$ 时保持有限；按 $1/r^2$ 或更快衰减的近场（诱导场）只负责在源附近来回储存能量，不带走净辐射能。

考虑尺寸为 $d$、特征振荡角频率为 $\omega$（对应波长 $\lambda = 2\pi c/\omega$，电荷特征速率 $v \sim \omega d$）的局域源 $(\rho,\mathbf{J})$。Lorenz 规范下的推迟矢势（[第 14 章](14-retarded-potentials-lienard-wiechert.md)）为

$$\mathbf{A}(\mathbf{r},t) = \frac{1}{c}\int \frac{\mathbf{J}(\mathbf{r}',\,t - \lvert\mathbf{r}-\mathbf{r}'\rvert/c)}{\lvert\mathbf{r}-\mathbf{r}'\rvert}\,\mathrm{d}^3 r'.$$

在**远场辐射区（长波远区）**中，三个长度尺度满足严格层次

$$d \ll \lambda \ll r.$$

这三个不等号各司其职：
1. $d \ll r$（几何远场）：分母中 $\lvert\mathbf{r}-\mathbf{r}'\rvert^{-1} \approx r^{-1}$，推迟时间中 $\lvert\mathbf{r}-\mathbf{r}'\rvert \approx r - \hat{\mathbf{n}}\cdot\mathbf{r}'$（$\hat{\mathbf{n}}\equiv\mathbf{r}/r$）。
2. $d \ll \lambda$（慢速/长波条件，$v/c \sim d/\lambda \ll 1$）：跨过源区的时间延迟 $\hat{\mathbf{n}}\cdot\mathbf{r}'/c \ll \omega^{-1}$，因此可将推迟电流围绕中心推迟时刻 $t_r \equiv t - r/c$ 作 Taylor 展开：
   $$\mathbf{J}\!\left(\mathbf{r}',\,t_r + \frac{\hat{\mathbf{n}}\cdot\mathbf{r}'}{c}\right) = \mathbf{J}(\mathbf{r}',t_r) + \frac{\hat{\mathbf{n}}\cdot\mathbf{r}'}{c}\dot{\mathbf{J}}(\mathbf{r}',t_r) + \cdots.$$
3. $\lambda \ll r$（辐射区）：对势求空间导数 $\nabla$ 时，作用在 $1/r$ 上产生 $O(1/r^2)$，而作用在推迟宗量 $t_r = t - r/c$ 上产生 $O(\omega/(cr)) \sim O(1/(\lambda r))$，前者相对后者小一个因子 $\lambda/r \ll 1$。因此辐射区内所有空间导数只需作用在 $t_r$ 上：
   $$\nabla \longrightarrow -\frac{\hat{\mathbf{n}}}{c}\frac{\partial}{\partial t_r}.$$

### 2.2 电偶极辐射场、角分布与总功率

取展开的领头项（零阶），得到电偶极矢势：

$$\mathbf{A}_{\mathrm{E1}}(\mathbf{r},t) = \frac{1}{cr}\int \mathbf{J}(\mathbf{r}',t_r)\,\mathrm{d}^3 r'.$$

利用局域源的连续性方程 $\nabla'\cdot\mathbf{J} + \partial_t\rho = 0$ 与分部积分（边界面积分在源外为零）：

$$\int J_i(\mathbf{r}',t)\,\mathrm{d}^3 r' = \int \left[\nabla'\cdot(x'_i\mathbf{J}) - x'_i(\nabla'\cdot\mathbf{J})\right]\mathrm{d}^3 r' = \frac{\mathrm{d}}{\mathrm{d}t}\int x'_i\rho(\mathbf{r}',t)\,\mathrm{d}^3 r' = \dot{p}_i(t),$$

其中 $\mathbf{p}(t) = \int \mathbf{r}'\rho(\mathbf{r}',t)\,\mathrm{d}^3 r'$ 是体系的电偶极矩（[第 3 章](03-multipole-expansion-dielectrics.md)）。于是

$$\mathbf{A}_{\mathrm{E1}}(\mathbf{r},t) = \frac{\dot{\mathbf{p}}(t_r)}{cr}.$$

应用辐射区规则 $\nabla \to -\frac{\hat{\mathbf{n}}}{c}\partial_{t_r}$，立得磁场 $\mathbf{B} = \nabla\times\mathbf{A}$；再由真空 Ampère–Maxwell 方程 $\frac{1}{c}\partial_t\mathbf{E} = \nabla\times\mathbf{B} = -\frac{\hat{\mathbf{n}}}{c}\times\partial_t\mathbf{B}$，积去时间导数即得局域平面波关系 $\mathbf{E} = \mathbf{B}\times\hat{\mathbf{n}}$：

$$\boxed{\mathbf{B}_{\mathrm{E1}}(\mathbf{r},t) = \frac{\ddot{\mathbf{p}}(t_r)\times\hat{\mathbf{n}}}{c^2 r}, \qquad \mathbf{E}_{\mathrm{E1}}(\mathbf{r},t) = \mathbf{B}_{\mathrm{E1}}\times\hat{\mathbf{n}} = \frac{\hat{\mathbf{n}}\times\left[\hat{\mathbf{n}}\times\ddot{\mathbf{p}}(t_r)\right]}{c^2 r}.}$$

可见辐射场满足三个典型横波特征：$\mathbf{E}\perp\mathbf{B}\perp\hat{\mathbf{n}}$、$\lvert\mathbf{E}\rvert=\lvert\mathbf{B}\rvert$，且二者均按 $1/r$ 衰减。若取极轴沿瞬时 $\ddot{\mathbf{p}}(t_r)$ 方向、极角为 $\theta$，则 $\mathbf{E} = \frac{\ddot{p}\sin\theta}{c^2 r}\hat{\boldsymbol{\theta}}$、$\mathbf{B} = \frac{\ddot{p}\sin\theta}{c^2 r}\hat{\boldsymbol{\phi}}$。代入 Poynting 矢量 $\mathbf{S} = \frac{c}{4\pi}\mathbf{E}\times\mathbf{B} = \frac{c}{4\pi}B^2\hat{\mathbf{n}}$，得到电偶极辐射的**角分布**与**总功率**：

$$\boxed{\frac{\mathrm{d}P}{\mathrm{d}\Omega} = r^2(\mathbf{S}\cdot\hat{\mathbf{n}}) = \frac{\ddot{p}^2(t_r)}{4\pi c^3}\sin^2\theta, \qquad P = \oint \frac{\mathrm{d}P}{\mathrm{d}\Omega}\,\mathrm{d}\Omega = \frac{2\ddot{p}^2(t_r)}{3c^3}.}$$

角分布呈“甜甜圈”形：沿偶极轴线（$\theta = 0,\pi$）辐射严格为零（因为横波无法在加速方向上投影出垂直分量），在赤道面（$\theta = \pi/2$）达到极大。对简谐振荡偶极子 $\mathbf{p}(t) = \mathbf{p}_0\cos(\omega t)$，周期平均功率为 $\langle P\rangle = \frac{\omega^4 p_0^2}{3c^3} \propto \omega^4$——高频振荡的辐射效率急剧攀升，这正是大气分子对蓝光的 Rayleigh 散射强于红光、天空呈蓝色的根源。

### 2.3 磁偶极与电四极辐射：$(v/c)^2$ 抑制律

若对称性令 $\ddot{\mathbf{p}}=\mathbf{0}$，就必须保留推迟电流展开的下一阶项：

$$\mathbf{A}^{(1)}(\mathbf{r},t) = \frac{1}{c^2 r}\int (\hat{\mathbf{n}}\cdot\mathbf{r}')\dot{\mathbf{J}}(\mathbf{r}',t_r)\,\mathrm{d}^3 r'.$$

将张量 $x'_i J_j$ 拆为反对称部分与对称部分：$x'_i J_j = \frac{1}{2}(x'_i J_j - x'_j J_i) + \frac{1}{2}(x'_i J_j + x'_j J_i)$。

- **反对称部分 $\to$ 磁偶极辐射（M1）**：利用矢量恒等式 $[(\mathbf{r}'\times\mathbf{J})\times\hat{\mathbf{n}}]_j = (\hat{\mathbf{n}}\cdot\mathbf{r}')J_j - (\hat{\mathbf{n}}\cdot\mathbf{J})x'_j$ 以及高斯制磁偶极矩 $\mathbf{m} = \frac{1}{2c}\int \mathbf{r}'\times\mathbf{J}\,\mathrm{d}^3 r'$，得 $\mathbf{A}_{\mathrm{M1}} = \frac{\dot{\mathbf{m}}(t_r)\times\hat{\mathbf{n}}}{cr}$。由电磁对偶性（$\mathbf{p}\to\mathbf{m}$，$\mathbf{E}\to\mathbf{B}$，$\mathbf{B}\to -\mathbf{E}$），直接写出总功率：
  $$P_{\mathrm{M1}} = \frac{2\ddot{m}^2}{3c^3}.$$
- **对称部分 $\to$ 电四极辐射（E2）**：利用连续性方程的分部积分 $\int (x'_i J_j + x'_j J_i)\,\mathrm{d}^3 r' = \frac{\mathrm{d}}{\mathrm{d}t}\int \rho x'_i x'_j\,\mathrm{d}^3 r'$，并去掉在 $\mathbf{B}=-\frac{\hat{\mathbf{n}}}{c}\times\dot{\mathbf{A}}$ 中自动消去的沿 $\hat{\mathbf{n}}$ 纵分量，即可用[第 3 章](03-multipole-expansion-dielectrics.md)的无迹电四极张量 $Q_{ij} = \int \rho(3x'_i x'_j - r'^2\delta_{ij})\,\mathrm{d}^3 r'$ 表示 $\mathbf{A}_{\mathrm{E2},i} = \frac{1}{6c^2 r}\ddot{Q}_{ij}n_j$，积分角分布后总功率为
  $$P_{\mathrm{E2}} = \frac{1}{180 c^5}\sum_{i,j}\left(\dddot{Q}_{ij}\right)^2.$$

估算三种多极辐射的量级：$\lvert\mathbf{p}\rvert \sim qd$、$\lvert\mathbf{m}\rvert \sim qdv/c$、$\lvert Q_{ij}\rvert \sim qd^2$，且每次时间求导带来因子 $\omega \sim v/d$，因此

$$\frac{P_{\mathrm{M1}}}{P_{\mathrm{E1}}} \sim \left(\frac{v}{c}\right)^2, \qquad \frac{P_{\mathrm{E2}}}{P_{\mathrm{E1}}} \sim \left(\frac{\omega d}{c}\right)^2 \sim \left(\frac{d}{\lambda}\right)^2 \sim \left(\frac{v}{c}\right)^2.$$

在非相对论源中，M1 与 E2 辐射处于同一阶，相对电偶极辐射被 $(v/c)^2 \ll 1$ 强烈抑制；只有当 E1 因对称性或选择定则禁戒时，它们才登上主舞台。

## 3. 加速点电荷的辐射：Larmor 公式与 Liénard 公式

### 3.1 非相对论极限：Larmor 公式

对单个点电荷 $q$（位矢 $\mathbf{w}(t)$、速度 $\mathbf{v}=\dot{\mathbf{w}}$、加速度 $\mathbf{a}=\ddot{\mathbf{w}}$），[第 14 章](14-retarded-potentials-lienard-wiechert.md)已由 Liénard–Wiechert 势严格推出其电磁场为速度场（$\propto 1/R^2$）与加速度场（$\propto 1/R$）之和，其中决定辐射的加速度场为

$$\mathbf{E}_{\mathrm{rad}}(\mathbf{r},t) = \frac{q}{c}\frac{\hat{\mathbf{n}}\times\left[(\hat{\mathbf{n}}-\boldsymbol{\beta})\times\dot{\boldsymbol{\beta}}\right]}{(1-\hat{\mathbf{n}}\cdot\boldsymbol{\beta})^3 R}\Bigg|_{t_r}, \qquad \mathbf{B}_{\mathrm{rad}} = \hat{\mathbf{n}}\times\mathbf{E}_{\mathrm{rad}},$$

这里 $\mathbf{R} = \mathbf{r}-\mathbf{w}(t_r)$、$\hat{\mathbf{n}}=\mathbf{R}/R$、$\boldsymbol{\beta}=\mathbf{v}/c$、$\dot{\boldsymbol{\beta}}=\mathbf{a}/c$，均在推迟时刻 $t_r = t - R/c$ 求值。

在非相对论极限 $\beta \ll 1$ 下，分母 $1-\hat{\mathbf{n}}\cdot\boldsymbol{\beta}\to 1$，分子化简为 $\hat{\mathbf{n}}\times(\hat{\mathbf{n}}\times\mathbf{a})/c$，这与把 $\ddot{\mathbf{p}}=q\mathbf{a}$ 代入第 2 节电偶极公式完全吻合：

$$\frac{\mathrm{d}P}{\mathrm{d}\Omega} = \frac{q^2 a^2}{4\pi c^3}\sin^2\theta, \qquad \boxed{P = \frac{2q^2 a^2}{3c^3}.}$$

这就是**Larmor 公式**：任何加速点电荷都以正比于 $q^2 a^2$ 的功率向外辐射电磁能。

### 3.2 相对论推广：推迟时间因子与 Liénard 公式

当电荷作相对论运动（$\beta \sim 1$）时，角分布的计算有一个极易踩坑的细节：**观测者接收能量的时间间隔 $\mathrm{d}t$ 不等于电荷发射能量的推迟时间间隔 $\mathrm{d}t_r$**。对 $t = t_r + R(t_r)/c$ 求导（$\mathrm{d}R/\mathrm{d}t_r = -\hat{\mathbf{n}}\cdot\mathbf{v}$），得

$$\frac{\mathrm{d}t}{\mathrm{d}t_r} = 1 - \hat{\mathbf{n}}\cdot\boldsymbol{\beta}.$$

电荷向迎面飞行的波前“追赶”压缩了脉冲到达时间。因此，单位**推迟时间**内电荷向立体角 $\mathrm{d}\Omega$ 发射的辐射功率为

$$\frac{\mathrm{d}P(t_r)}{\mathrm{d}\Omega} = \frac{\mathrm{d}W}{\mathrm{d}t\,\mathrm{d}\Omega}\frac{\mathrm{d}t}{\mathrm{d}t_r} = R^2(\mathbf{S}\cdot\hat{\mathbf{n}})(1-\hat{\mathbf{n}}\cdot\boldsymbol{\beta}) = \frac{q^2}{4\pi c}\frac{\lvert\hat{\mathbf{n}}\times\left[(\hat{\mathbf{n}}-\boldsymbol{\beta})\times\dot{\boldsymbol{\beta}}\right]\rvert^2}{(1-\hat{\mathbf{n}}\cdot\boldsymbol{\beta})^5}.$$

直接对全立体角积分虽可行（见自检题 3），但借助洛伦兹协变性可以一步到位导出总功率。在电荷的**瞬时静止系** $S'$ 中，辐射角分布 $\propto \sin^2\theta'$ 具有空间反演对称性（$\hat{\mathbf{n}}'\to -\hat{\mathbf{n}}'$ 不变），因此静止系中辐射带走的总三维动量为零：$\mathrm{d}\mathbf{P}'_{\mathrm{rad}}=\mathbf{0}$，辐射四维动量 $\mathrm{d}P'^\mu_{\mathrm{rad}} = (\mathrm{d}W'/c,\,\mathbf{0})$。变换到实验室系 $S$，能量与时间同步膨胀：$\mathrm{d}W = \gamma\,\mathrm{d}W'$、$\mathrm{d}t_r = \gamma\,\mathrm{d}\tau = \gamma\,\mathrm{d}t'$，于是总辐射功率 $P = \mathrm{d}W/\mathrm{d}t_r = \mathrm{d}W'/\mathrm{d}t' = P'$ 是一个**洛伦兹标量**！

引入四维速度 $u^\mu = \gamma(c,\mathbf{v})$ 与四维加速度 $a^\mu = \mathrm{d}u^\mu/\mathrm{d}\tau$（[第 11 章](11-special-relativity-kinematics.md)）。在瞬时静止系中 $a'^\mu = (0,\mathbf{a}')$，按 $(+,-,-,-)$ 号差有 $a_\mu a^\mu = -a'^2$。因此 Larmor 公式的唯一洛伦兹协变形式为

$$P = -\frac{2q^2}{3c^3}\,a_\mu a^\mu.$$

现在在实验室系展开 $a^\mu = \gamma\frac{\mathrm{d}}{\mathrm{d}t}(\gamma c,\gamma c\boldsymbol{\beta})$。利用 $\dot{\gamma} = \gamma^3(\boldsymbol{\beta}\cdot\dot{\boldsymbol{\beta}})$：

$$a^0 = c\gamma^4(\boldsymbol{\beta}\cdot\dot{\boldsymbol{\beta}}), \qquad \mathbf{a}_4 = c\gamma^2\dot{\boldsymbol{\beta}} + c\gamma^4(\boldsymbol{\beta}\cdot\dot{\boldsymbol{\beta}})\boldsymbol{\beta}.$$

计算 $-a_\mu a^\mu = \mathbf{a}_4^2 - (a^0)^2$，并用 $\beta^2 - 1 = -\gamma^{-2}$ 合并同类项：

$$-a_\mu a^\mu = c^2\gamma^4\dot{\boldsymbol{\beta}}^2 + 2c^2\gamma^6(\boldsymbol{\beta}\cdot\dot{\boldsymbol{\beta}})^2 + c^2\gamma^8(\boldsymbol{\beta}\cdot\dot{\boldsymbol{\beta}})^2(\beta^2-1) = c^2\gamma^6\left[\dot{\boldsymbol{\beta}}^2(1-\beta^2) + (\boldsymbol{\beta}\cdot\dot{\boldsymbol{\beta}})^2\right].$$

应用 Lagrange 恒等式 $\beta^2\dot{\boldsymbol{\beta}}^2 - (\boldsymbol{\beta}\cdot\dot{\boldsymbol{\beta}})^2 = \lvert\boldsymbol{\beta}\times\dot{\boldsymbol{\beta}}\rvert^2$，即得著名的 **Liénard 公式**：

$$\boxed{P = \frac{2q^2\gamma^6}{3c}\left(\dot{\boldsymbol{\beta}}^2 - \lvert\boldsymbol{\beta}\times\dot{\boldsymbol{\beta}}\rvert^2\right) = \frac{2q^2}{3c^3}\gamma^4\left(\mathbf{a}_\perp^2 + \gamma^2\mathbf{a}_\parallel^2\right),}$$

其中 $\mathbf{a}_\parallel$、$\mathbf{a}_\perp$ 分别为加速度平行与垂直于速度的分量。

### 3.3 直线加速 vs. 圆周同步辐射：相同外力下的悬殊差距

Liénard 公式的第二种写法极容易造成直觉误判：表面看，在**相同坐标加速度**下，直线加速给出 $P_\parallel \propto \gamma^6 a_\parallel^2$，似乎比圆周加速的 $P_\perp \propto \gamma^4 a_\perp^2$ 高出一个 $\gamma^2$ 因子。但在真实加速器中，工程师施加的是**外力** $\mathbf{F} = \mathrm{d}\mathbf{p}/\mathrm{d}t = \mathrm{d}(\gamma m\mathbf{v})/\mathrm{d}t$，而非直接规定加速度！

分别用纵质量 $\gamma^3 m$ 与横质量 $\gamma m$ 把加速度换回外力（[第 11 章](11-special-relativity-kinematics.md)）：
- **直线加速**（$\mathbf{F}_\parallel \parallel \mathbf{v}$）：$F_\parallel = \gamma^3 m a_\parallel \implies a_\parallel = F_\parallel/(\gamma^3 m)$，代入得
  $$P_\parallel = \frac{2q^2}{3m^2 c^3}\,F_\parallel^2 = \frac{2q^2}{3m^2 c^3}\left(\frac{\mathrm{d}E}{\mathrm{d}x}\right)^2 \propto \gamma^0.$$
  $\gamma^6$ 与 $(\gamma^{-3})^2$ 精确抵消！对于现代直线加速器（加速梯度 $\mathrm{d}E/\mathrm{d}x \sim 50\,\mathrm{MeV/m}$），辐射损失功率与能量无关，相对输入功率完全可以忽略。
- **圆周同步辐射**（$\mathbf{F}_\perp \perp \mathbf{v}$，由偏转磁场提供向心力）：$F_\perp = \gamma m a_\perp \implies a_\perp = F_\perp/(\gamma m)$，代入得
  $$P_\perp = \frac{2q^2}{3m^2 c^3}\,\gamma^2 F_\perp^2 \propto \gamma^2.$$

在**相同外力大小**下，圆周偏转的辐射功率是直线加速的 $\gamma^2$ 倍！对于能量 $100\,\mathrm{GeV}$ 的电子，$\gamma \approx 2\times 10^5$，$\gamma^2 \approx 4\times 10^{10}$——悬殊整整十个数量级！

| 运动构型 | 坐标加速度标度（固定 $a$） | 动力学关系（外力 $F$） | 固定外力下的辐射功率 | 固定圆环半径 $\rho$ 下的表现 |
| :--- | :--- | :--- | :--- | :--- |
| 直线加速（$\mathbf{a}\parallel\mathbf{v}$） | $P_\parallel = \frac{2q^2}{3c^3}\gamma^6 a^2$ | $F_\parallel = \gamma^3 m a$ | $P_\parallel = \frac{2q^2}{3m^2 c^3}F^2 \propto \gamma^0$ | 不适用 |
| 圆周运动（$\mathbf{a}\perp\mathbf{v}$） | $P_\perp = \frac{2q^2}{3c^3}\gamma^4 a^2$ | $F_\perp = \gamma m a$ | $P_\perp = \frac{2q^2}{3m^2 c^3}\gamma^2 F^2 \propto \gamma^2$ | $P = \frac{2q^2 c}{3\rho^2}\beta^4\gamma^4 \propto \frac{E^4}{m^4\rho^2}$ |

固定环半径 $\rho$ 时，向心加速度 $a_\perp = v^2/\rho \approx c^2/\rho$，电子每绕环一圈损失的能量为 $\Delta E = \frac{2\pi\rho}{c}P_\perp = \frac{4\pi q^2}{3\rho}\beta^3\gamma^4 \propto E^4/(m^4\rho)$。由于电子质量远小于质子（$m_p/m_e \approx 1836$），同能量电子的同步辐射能损是质子的 $(1836)^4 \sim 10^{13}$ 倍。这就是为什么环形电子对撞机（如 LEP）在百 GeV 量级即撞上“同步辐射墙”，而高能质子环（如 LHC）可以冲向 TeV，更轻的电子若想迈向 TeV 往往只能改走直线对撞机或转向专门利用同步辐射光的同步辐射光源。

### 3.4 前向聚束与轫致辐射

相对论辐射角分布的分母因子 $(1-\hat{\mathbf{n}}\cdot\boldsymbol{\beta})^5$ 带来强烈的**前向聚束（relativistic beaming）**：当 $\gamma \gg 1$ 时，$\beta \approx 1 - \frac{1}{2\gamma^2}$，对小角度 $\theta \ll 1$ 有

$$1 - \beta\cos\theta \approx \frac{1}{2}\left(\gamma^{-2} + \theta^2\right).$$

于是几乎全部辐射能量被挤压进沿速度方向、半张角为

$$\Delta\theta \sim \frac{1}{\gamma}$$

的极窄圆锥内（类似高速列车前灯）。具体地：
- 对直线加速（$\mathbf{a}\parallel\mathbf{v}$），$\frac{\mathrm{d}P}{\mathrm{d}\Omega} \propto \frac{\sin^2\theta}{(1-\beta\cos\theta)^5}$，正前方 $\theta=0$ 仍为零，峰值被压到极小角度 $\theta_{\max} \approx \frac{1}{2\gamma}$（自检题 3），形成空心前向光锥。
- 对圆周运动（$\mathbf{a}\perp\mathbf{v}$），正前方 $\theta=0$ 本身就是极大值，光锥随电荷旋转如灯塔扫过观测者；因脉冲宽度被几何与多普勒压缩为 $\Delta t \sim \frac{\rho}{c\gamma^3}$，同步辐射频谱可从回旋基频 $\omega_0 = c/\rho$ 一直延展到极高的特征截止频率 $\omega_c \sim \gamma^3 \omega_0$。

当高速带电粒子掠过重原子核的库仑场而被骤然偏转减速时，所发出的辐射称为**轫致辐射（bremsstrahlung，“刹车辐射”）**。设碰撞持续时间 $\tau_{\mathrm{coll}}$，辐射频谱在 $\omega \lesssim \tau_{\mathrm{coll}}^{-1}$ 内近似平坦（傅里叶变换下的脉冲白谱）。因为 $P \propto a^2 \propto (Ze^2/m)^2$，轫致辐射强烈偏向轻粒子（电子）与高原子序数靶核（$\propto Z^2$），是 X 射线管连续谱与高能电子在物质中损失能量的主要机制；当然，其高频截断在经典电动力学中仅由碰撞时长决定，真实实验却呈现严格依赖入射动能的量子上限 $\hbar\omega_{\max} = E_{\mathrm{kin}}$（光子不可能比入射电子携带更多能量）。

## 4. 辐射反作用：Abraham–Lorentz 力与协变推广

### 4.1 能量守恒导出 Abraham–Lorentz 力与 Schott 能量

既然加速电荷以功率 $P = \frac{2q^2 a^2}{3c^3}$ 向外倾泻能量，牛顿方程 $m\mathbf{a} = \mathbf{F}_{\mathrm{ext}}$ 必然不再完备：如果不加入电磁场对电荷自身的反作用力 $\mathbf{F}_{\mathrm{rad}}$，系统总能量将凭空增加。考虑电荷在时间区间 $[t_1, t_2]$ 内的周期运动，或首尾加速度为零的局域加速过程，要求辐射反作用力所做的总功恰好抵消总辐射能：

$$\int_{t_1}^{t_2} \mathbf{F}_{\mathrm{rad}}\cdot\mathbf{v}\,\mathrm{d}t = -\int_{t_1}^{t_2} \frac{2q^2}{3c^3}\,\dot{\mathbf{v}}\cdot\dot{\mathbf{v}}\,\mathrm{d}t.$$

对右端做一次分部积分：

$$-\frac{2q^2}{3c^3}\int_{t_1}^{t_2} \dot{\mathbf{v}}\cdot\dot{\mathbf{v}}\,\mathrm{d}t = -\frac{2q^2}{3c^3}\Big[\mathbf{v}\cdot\dot{\mathbf{v}}\Big]_{t_1}^{t_2} + \frac{2q^2}{3c^3}\int_{t_1}^{t_2} \ddot{\mathbf{v}}\cdot\mathbf{v}\,\mathrm{d}t.$$

对周期运动或起止自由状态（$\dot{\mathbf{v}}(t_1)=\dot{\mathbf{v}}(t_2)=\mathbf{0}$），边界项严格为零。对比两侧被积函数，得到**Abraham–Lorentz 辐射反作用力**：

$$\boxed{\mathbf{F}_{\mathrm{rad}} = \frac{2q^2}{3c^3}\dddot{\mathbf{x}} = m\tau_0\,\dddot{\mathbf{x}}, \qquad \tau_0 \equiv \frac{2q^2}{3mc^3}.}$$

这里藏着一个经典物理的著名精微之处：把 $\mathbf{F}_{\mathrm{rad}}$ 点乘 $\mathbf{v}$ 写成瞬时功率平衡式，可得

$$\mathbf{F}_{\mathrm{rad}}\cdot\mathbf{v} = \frac{\mathrm{d}}{\mathrm{d}t}\!\left(\frac{2q^2}{3c^3}\mathbf{v}\cdot\mathbf{a}\right) - \frac{2q^2}{3c^3}a^2 = -\frac{\mathrm{d}E_{\mathrm{Schott}}}{\mathrm{d}t} - P_{\mathrm{Larmor}},$$

其中 $E_{\mathrm{Schott}} \equiv -\frac{2q^2}{3c^3}(\mathbf{v}\cdot\mathbf{a})$ 称为 **Schott 能量**，物理上是储存在电荷近场（诱导区）中的可逆“加速场能”。正因如此，对匀加速电荷（$\mathbf{a}=\text{const}$），尽管 Larmor 功率 $P \gt 0$，辐射反作用力 $\mathbf{F}_{\mathrm{rad}} \propto \dddot{\mathbf{x}} = \mathbf{0}$ 却恰好为零——此时辐射出去的能量完全由持续减少的近场 Schott 能量埋单，直到加速度撤去为止。

### 4.2 相对论推广：Abraham–Lorentz–Dirac 四维力

把辐射反作用写成狭义相对论协变形式 $m a^\mu = F_{\mathrm{ext}}^\mu + g^\mu_{\mathrm{ALD}}$，必须遵守四维速度与四维力的正交约束 $u_\mu g^\mu_{\mathrm{ALD}} = 0$（由 $u_\mu u^\mu = c^2$ 对固有时 $\tau$ 求导即得 $u_\mu a^\mu = 0$，保证静止质量 $m$ 守恒）。

若只把 $\dddot{\mathbf{x}}$ 朴素替换为 $\dot{a}^\mu \equiv \mathrm{d}a^\mu/\mathrm{d}\tau$，它会破坏正交性，因为对 $u_\mu a^\mu = 0$ 再求一次固有时导数给出 $u_\mu \dot{a}^\mu = -a_\mu a^\mu \neq 0$。用垂直于 $u^\mu$ 的投影算符 $\left(\delta^\mu{}_\nu - \frac{u^\mu u_\nu}{c^2}\right)$ 修正 $\dot{a}^\mu$，立得 **Abraham–Lorentz–Dirac（ALD）四维力**：

$$\boxed{g^\mu_{\mathrm{ALD}} = \frac{2q^2}{3c^3}\left(\dot{a}^\mu + \frac{a_\nu a^\nu}{c^2}u^\mu\right).}$$

验证两项物理含义清晰无比：
1. 正交性：$u_\mu g^\mu_{\mathrm{ALD}} = \frac{2q^2}{3c^3}\left(u_\mu\dot{a}^\mu + \frac{a_\nu a^\nu}{c^2}c^2\right) = \frac{2q^2}{3c^3}(-a_\nu a^\nu + a_\nu a^\nu) = 0$。
2. 能量动量分解：第一项 $\frac{2q^2}{3c^3}\dot{a}^\mu$ 正是相对论 Schott 项（近场四维动量的全导数）；第二项利用 Liénard 公式 $P = -\frac{2q^2}{3c^3}a_\nu a^\nu$ 恰好化为 $-\frac{P}{c^2}u^\mu = -\frac{\mathrm{d}P^\mu_{\mathrm{rad}}}{\mathrm{d}\tau}$，即电磁辐射带走四维动量的相反数！在非相对论极限下 $g^i_{\mathrm{ALD}} \to \frac{2q^2}{3c^3}\dddot{x}^i$，完美退回 Abraham–Lorentz 力。

## 5. 经典电动力学的边界：自能发散、逃逸解与预加速

上一节我们靠宏观能量守恒“猜”出了 $\mathbf{F}_{\mathrm{rad}}$。如果更诚实地问：辐射反作用力到底是谁施加的？答案只能是**电荷自身的电磁场**。可一旦从微观自力出发把电子当成半径 $a\to 0$ 的点电荷，经典电动力学就会暴露出两个根本性裂痕。

### 5.1 点电荷自能发散、电磁质量与经典电子半径

设想把电荷 $e$ 均匀分布在半径为 $a$ 的小球壳上。它的静电能（电磁自能）为

$$U_{\mathrm{em}} = \frac{1}{8\pi}\int_{r\gt a} \left(\frac{e}{r^2}\right)^2 4\pi r^2\,\mathrm{d}r = \frac{e^2}{2a}.$$

当该球壳加速运动时，球壳上不同面元之间的推迟相互作用会产生净自力。按球壳尺寸 $a$ 展开（Lorentz–Abraham 刚性球模型），得到

$$\mathbf{F}_{\mathrm{self}} = -\frac{4}{3}\frac{U_{\mathrm{em}}}{c^2}\mathbf{a} + \frac{2e^2}{3c^3}\dddot{\mathbf{x}} + O(a).$$

第一项与加速度成反比，表现为附加的**电磁质量** $m_{\mathrm{em}} \sim U_{\mathrm{em}}/c^2$（因子 $4/3$ 源于未计入维持球壳不炸裂的非电磁 Poincaré 胁强；补上协变胁强后即恢复为精确的 $m_{\mathrm{em}}=U_{\mathrm{em}}/c^2$）；第二项与模型细节 $a$ 无关，正是 Abraham–Lorentz 力；高阶项在点电荷极限 $a\to 0$ 下消失。

危机立刻浮现：把自力并入运动方程，实验测得的物理质量是**裸质量与电磁质量之和**

$$m = m_0 + m_{\mathrm{em}}(a), \qquad m_{\mathrm{em}}(a) \sim \frac{e^2}{a c^2}.$$

如果坚持电子是严格的点粒子（$a\to 0$），则 $m_{\mathrm{em}} \to +\infty$！为了保持观测质量 $m$ 有限，裸质量 $m_0$ 必须取 $-\infty$ 来精确抵消发散——这就是后来 QED **质量重整化**的经典前身。如果反过来设想电子全部质量都来自静电能（$U_{\mathrm{em}} \sim m_e c^2$），便定义出**经典电子半径** $r_e$ 及特征辐射时间 $\tau_0$：

$$\boxed{r_e \equiv \frac{e^2}{m_e c^2} \approx 2.82\times 10^{-13}\,\mathrm{cm}, \qquad \tau_0 = \frac{2e^2}{3m_e c^3} = \frac{2r_e}{3c} \approx 6.26\times 10^{-24}\,\mathrm{s}.}$$

将 $r_e$ 与电子的约化 Compton 波长 $\bar{\lambda}_C = \frac{\hbar}{m_e c} \approx 3.86\times 10^{-11}\,\mathrm{cm}$ 相比：

$$\frac{r_e}{\bar{\lambda}_C} = \frac{e^2}{\hbar c} = \alpha \approx \frac{1}{137} \ll 1.$$

这是一个极其深刻的尺度警报：早在逼近 $r_e$ 之前整整两个数量级（$\bar{\lambda}_C$ 处），量子涨落与正负电子对产生就已彻底接管物理。点电荷的经典发散，本质上是在经典电动力学的适用范围之外强行外推的结果。

### 5.2 三阶方程的病态：逃逸解、预加速与 Landau–Lifshitz 降阶

即便吞下质量重整化，Abraham–Lorentz 运动方程仍是一个关于位置的三阶微分方程：

$$m\left(\mathbf{a} - \tau_0\dot{\mathbf{a}}\right) = \mathbf{F}_{\mathrm{ext}}(t).$$

三阶方程需要三个初值（位置、速度、**初始加速度**），并引发两大物理病态：

1. **逃逸解（runaway solution）**：令 $\mathbf{F}_{\mathrm{ext}}=\mathbf{0}$，方程化为 $\mathbf{a} = \tau_0\dot{\mathbf{a}}$，通解为
   $$\mathbf{a}(t) = \mathbf{a}_0\,e^{t/\tau_0}.$$
   只要初始加速度有哪怕无穷小的扰动，一个完全自由的电子就会在 $\tau_0 \sim 10^{-23}\,\mathrm{s}$ 的时间内指数自加速至无穷大能量！（根源正在于 $a\lt r_e$ 时所需的负裸质量 $m_0\lt 0$ 提供了无底的能量库。）
2. **预加速（pre-acceleration）与因果律破缺**：为了消灭发散的逃逸解，只能强加“未来边界条件”$\lim_{t\to+\infty}\mathbf{a}(t)=\mathbf{0}$。用积分因子 $e^{-t/\tau_0}$ 解方程，得
   $$\mathbf{a}(t) = \frac{1}{m\tau_0}\int_t^{+\infty} e^{-(t'-t)/\tau_0}\mathbf{F}_{\mathrm{ext}}(t')\,\mathrm{d}t' = \frac{1}{m}\int_0^{+\infty} e^{-s}\mathbf{F}_{\mathrm{ext}}(t + s\tau_0)\,\mathrm{d}s.$$
   此时逃逸解消失了，但代价是 $t$ 时刻的加速度取决于**未来** $[t,+\infty)$ 的外力！如果一束脉冲在 $t=0$ 才到达电荷，电荷在 $t\lt 0$（提前约 $\tau_0 \sim 10^{-23}\,\mathrm{s}$）就开始加速，赤裸裸违背了因果律。

在经典电动力学的合法适用域（外场变化时间尺度 $T_{\mathrm{ext}} \gg \tau_0$，即辐射阻尼远小于外力）内，**Landau–Lifshitz 降阶法**给出了自洽的实用解法：将领头阶 $\mathbf{a} \approx \mathbf{F}_{\mathrm{ext}}/m$ 代回微扰项 $\tau_0\dot{\mathbf{a}}$，把三阶方程降回标准的二阶方程：

$$\boxed{m\mathbf{a} = \mathbf{F}_{\mathrm{ext}} + \tau_0\frac{\mathrm{d}\mathbf{F}_{\mathrm{ext}}}{\mathrm{d}t} + O(\tau_0^2).}$$

它既保留了物理上正确的辐射阻尼，又彻底剔除了逃逸解与预加速——这也再次印证：Abraham–Lorentz 方程只在 $\tau_0$ 远小于外场周期的微扰意义下有效；试图把经典方程推进到 $\Delta t \sim \tau_0$（对应能量 $\hbar/\tau_0 \sim m_e c^2/\alpha \sim 70\,\mathrm{MeV}$）时，早已深入 QED 的领地。

## 6. 收官接力：经典氢原子的辐射坍缩

上述辐射反作用病态藏在 $10^{-23}\,\mathrm{s}$ 的极微观尺度，但 Larmor 公式在日常生活中更近得多的原子尺度上，就已宣判了经典电动力学的死刑。

考察 Rutherford 核式模型中的经典氢原子：电子绕质子作半径为 $r$ 的圆周运动。由库仑向心力 $m_e v^2/r = e^2/r^2$，得轨道速度 $v = \sqrt{e^2/(m_e r)}$、向心加速度 $a = e^2/(m_e r^2)$ 与总机械能 $E = \frac{1}{2}m_e v^2 - \frac{e^2}{r} = -\frac{e^2}{2r}$。在 Bohr 半径 $a_0 = \frac{\hbar^2}{m_e e^2} \approx 5.29\times 10^{-9}\,\mathrm{cm}$ 处，$v/c = \alpha \approx 1/137 \ll 1$，完全属于非相对论区。

按 Larmor 公式，绕核加速的电子必须持续向外辐射电磁波：

$$P = \frac{2e^2 a^2}{3c^3} = \frac{2e^6}{3m_e^2 c^3 r^4}.$$

电子每绕一圈损失的相对能量极小（$\frac{\Delta E}{\lvert E\rvert} = \frac{2\pi P}{\omega \lvert E\rvert} = \frac{8\pi}{3}(v/c)^3 \sim 3\times 10^{-6} \ll 1$），因此轨道可精确视为准圆周螺旋内缩。由能量守恒 $\frac{\mathrm{d}E}{\mathrm{d}t} = -P$：

$$\frac{e^2}{2r^2}\frac{\mathrm{d}r}{\mathrm{d}t} = -\frac{2e^6}{3m_e^2 c^3 r^4} \implies r^2\frac{\mathrm{d}r}{\mathrm{d}t} = -\frac{4e^4}{3m_e^2 c^3} = -\frac{4}{3}c r_e^2.$$

从 $r(0)=a_0$ 积分至坠入原子核 $r(\tau_{\mathrm{collapse}})=0$，并利用 $r_e/a_0 = \alpha^2$：

$$\boxed{\tau_{\mathrm{collapse}} = \frac{a_0^3}{4 c r_e^2} = \frac{a_0}{4c\alpha^4} \approx 1.56\times 10^{-11}\,\mathrm{s}.}$$

结论触目惊心：按照完全严格的经典电动力学，宇宙中每一个氢原子都应该在不到百分之一纳秒内螺旋坠毁，并在坠落过程中扫出连续的电磁光谱——这与物质稳定存在以及原子分立线状光谱的事实尖锐冲突。

至此，经典电动力学的宏伟大厦完成了它的历史使命，并亲手把接力棒交给了两座更深层的理论殿堂：
1. **原子尺度（$a_0 \sim 10^{-8}\,\mathrm{cm}$）的稳定与分立光谱** $\longrightarrow$ 开启[量子力学：旧量子论](../../quantum-mechanics/docs/01-old-quantum-theory.md)，定态量子化与不确定性原理托住了下坠的电子，辐射变为能级间的光子跃迁。
2. **短距与高能尺度（$\bar{\lambda}_C \gg r_e$）的自能发散与场反作用** $\longrightarrow$ 迈向 [QFT 书：QED](../../qft-sm/docs/stage-04-qft-core/05-qed.md)，在那里电磁场与电子场一起量子化，正电子虚粒子云将经典的 $1/a$ 线性自能发散软化为对数发散 $\delta m \propto \alpha m \ln(\Lambda/m)$ 并纳入系统的重整化框架，辐射反作用与真空极化也由此获得了完全自洽、精确到小数点后十余位的微观预言。

## 小结

- **局域源辐射**：在 $d \ll \lambda \ll r$ 远区，主导辐射是电偶极辐射（$\frac{\mathrm{d}P}{\mathrm{d}\Omega} = \frac{\ddot{p}^2}{4\pi c^3}\sin^2\theta$，$P = \frac{2\ddot{p}^2}{3c^3}$）；磁偶极与电四极功率均被 $(v/c)^2$ 抑制。
- **点电荷辐射**：非相对论有 Larmor 公式 $P = \frac{2q^2 a^2}{3c^3}$，相对论协变推广为 Liénard 公式 $P = -\frac{2q^2}{3c^3}a_\mu a^\mu = \frac{2q^2\gamma^6}{3c}(\dot{\boldsymbol{\beta}}^2 - \lvert\boldsymbol{\beta}\times\dot{\boldsymbol{\beta}}\rvert^2)$。固定外力下圆周同步辐射比直线加速剧烈 $\gamma^2$ 倍，且相对论辐射集中在前向 $\Delta\theta \sim 1/\gamma$ 的窄锥内。
- **辐射反作用与经典边界**：能量守恒给出 Abraham–Lorentz 力 $\mathbf{F}_{\mathrm{rad}} = \frac{2q^2}{3c^3}\dddot{\mathbf{x}}$ 及其相对论版本 ALD 四维力；但点电荷自能发散（$r_e = e^2/(mc^2)$）、逃逸解、预加速（$\tau_0 \sim 10^{-23}\,\mathrm{s}$）以及氢原子 $\sim 10^{-11}\,\mathrm{s}$ 坍缩共同宣告：经典电动力学只是低能宏观有效理论，向下一步必须跨入[量子力学](../../quantum-mechanics/docs/01-old-quantum-theory.md)与 [QED](../../qft-sm/docs/stage-04-qft-core/05-qed.md)。

## 自检问题

**1.** 两个完全相同的带电粒子（质量均为 $m$、电荷均为 $q$）仅在彼此的中心保守力作用下运动，且质心静止在原点。证明该双粒子系统的电偶极辐射与磁偶极辐射均严格为零，主导辐射只能来自电四极矩，并说明为何该机制与广义相对论中引力波不存在偶极辐射有相似之处。

<details markdown="1">
<summary>点击显示答案</summary>

设两粒子位矢为 $\mathbf{r}_1,\mathbf{r}_2$，速度为 $\mathbf{v}_1,\mathbf{v}_2$。

1. **电偶极矩**：
   $$\mathbf{p} = q\mathbf{r}_1 + q\mathbf{r}_2 = \frac{q}{m}(m\mathbf{r}_1 + m\mathbf{r}_2) = \frac{2q}{m}\mathbf{R}_{\mathrm{CM}}.$$
   由于体系不受外力、质心静止，总动量 $\mathbf{P} = 2m\dot{\mathbf{R}}_{\mathrm{CM}} = \mathbf{0}$，故 $\dot{\mathbf{p}}=\mathbf{0}$、$\ddot{\mathbf{p}}=\mathbf{0}$，电偶极辐射严格为零。

2. **磁偶极矩**：
   $$\mathbf{m} = \frac{1}{2c}\left(q\mathbf{r}_1\times\mathbf{v}_1 + q\mathbf{r}_2\times\mathbf{v}_2\right) = \frac{q}{2mc}\left(\mathbf{r}_1\times m\mathbf{v}_1 + \mathbf{r}_2\times m\mathbf{v}_2\right) = \frac{q}{2mc}\mathbf{L},$$
   其中 $\mathbf{L}$ 为体系总轨道角动量。因为相互作用是中心力，总角动量守恒 $\dot{\mathbf{L}}=\mathbf{0}$，故 $\dot{\mathbf{m}}=\ddot{\mathbf{m}}=\mathbf{0}$，磁偶极辐射同样严格为零。

3. **电四极辐射**：若两粒子沿 $z$ 轴作相对振动（$\mathbf{r}_1 = -\mathbf{r}_2 = z(t)\hat{\mathbf{z}}$），则无迹电四极张量的非零分量为 $Q_{zz} = 4qz^2$、$Q_{xx}=Q_{yy}=-2qz^2$，一般而言 $\dddot{Q}_{ij}\neq 0$，因此主导辐射为电四极辐射，功率相对单粒子电偶极辐射被 $(v/c)^2$ 抑制。

4. **与引力波的类比**：在引力理论中，等效原理保证所有物质的“引力荷质比”普遍恒等于 $1$（类似此处两粒子 $q/m$ 相同），故任意孤立系统的质量偶极矩二阶导数因动量守恒恒为零、角动量一阶导数因角动量守恒恒为零，引力辐射天然只能从四极矩开始。

</details>

**2.** 一束能量为 $E = 100\,\mathrm{GeV}$ 的电子在偏转半径 $\rho = 3.1\,\mathrm{km}$ 的圆环对撞机（近似 CERN 的 LEP）中作圆周运动。从 Liénard 公式出发，推导每绕一圈的辐射能损公式 $\Delta E = \frac{4\pi e^2}{3\rho}\beta^3\gamma^4$，估算电子每圈损失多少 GeV；若换成同能量的质子（$m_p/m_e \approx 1836$），每圈能损变为多少？

<details markdown="1">
<summary>点击显示答案</summary>

对匀速圆周运动，$\boldsymbol{\beta}\perp\dot{\boldsymbol{\beta}}$，向心加速度 $a_\perp = v^2/\rho = \beta^2 c^2/\rho$。代入 Liénard 公式：

$$P_\perp = \frac{2e^2}{3c^3}\gamma^4 a_\perp^2 = \frac{2e^2 c}{3\rho^2}\beta^4\gamma^4.$$

电子绕环一周的时间为 $T = \frac{2\pi\rho}{v} = \frac{2\pi\rho}{\beta c}$，因此每圈辐射损失的能量为

$$\Delta E = P_\perp T = \frac{4\pi e^2}{3\rho}\beta^3\gamma^4 = \frac{4\pi}{3}\frac{r_e}{\rho}\beta^3\gamma^4(m_e c^2),$$

其中利用了 $e^2 = r_e m_e c^2$。

代入数值：$m_e c^2 \approx 0.511\,\mathrm{MeV} = 5.11\times 10^{-4}\,\mathrm{GeV}$，故

$$\gamma = \frac{E}{m_e c^2} \approx \frac{100}{5.11\times 10^{-4}} \approx 1.96\times 10^5, \qquad \beta \approx 1.$$

又 $r_e \approx 2.82\times 10^{-15}\,\mathrm{m}$、$\rho = 3.1\times 10^3\,\mathrm{m}$，有 $\frac{r_e}{\rho} \approx 9.09\times 10^{-19}$、$\gamma^4 \approx 1.47\times 10^{21}$，于是电子每圈能损为

$$\Delta E_e \approx 4.19 \times (9.09\times 10^{-19}) \times (1.47\times 10^{21}) \times (5.11\times 10^{-4}\,\mathrm{GeV}) \approx 2.85\,\mathrm{GeV}.$$

电子每转一圈就要靠高频谐振腔补回近 $3\,\mathrm{GeV}$ 的能量！

若换为同能量 $E$、同半径 $\rho$ 的质子，由于 $\Delta E \propto \gamma^4 = (E/mc^2)^4 \propto m^{-4}$，能损按 $(m_e/m_p)^4 \approx (1836)^{-4} \approx 8.8\times 10^{-14}$ 缩小：

$$\Delta E_p \approx 2.85\times 8.8\times 10^{-14}\,\mathrm{GeV} \approx 2.5\times 10^{-13}\,\mathrm{GeV} = 0.25\,\mathrm{meV},$$

几乎可以完全忽略。

</details>

**3.** 对作直线加速运动的相对论点电荷（$\boldsymbol{\beta}\parallel\dot{\boldsymbol{\beta}}$），推迟辐射功率的角分布为 $\frac{\mathrm{d}P(t_r)}{\mathrm{d}\Omega} = \frac{q^2 a^2}{4\pi c^3}\frac{\sin^2\theta}{(1-\beta\cos\theta)^5}$。(a) 对全立体角严格积分，验证总功率确为 $P = \frac{2q^2 a^2}{3c^3}\gamma^6$；(b) 在超相对论极限 $\gamma\gg 1$ 下求出辐射强度的峰值极角 $\theta_{\max}$。

<details markdown="1">
<summary>点击显示答案</summary>

**(a) 总功率严格积分**：

先积去方位角（因子 $2\pi$），令 $u = \cos\theta \in [-1,1]$：

$$P = \frac{q^2 a^2}{2c^3}I, \qquad I = \int_{-1}^{1}\frac{1-u^2}{(1-\beta u)^5}\,\mathrm{d}u.$$

作代换 $w = 1-\beta u$，则 $u = (1-w)/\beta$、$\mathrm{d}u = -\mathrm{d}w/\beta$，且 $1 - u^2 = \frac{(\beta^2 - 1) + 2w - w^2}{\beta^2} = \frac{-\gamma^{-2} + 2w - w^2}{\beta^2}$。积分限由 $w = 1-\beta$ 到 $1+\beta$：

$$I = \frac{1}{\beta^3}\int_{1-\beta}^{1+\beta}\left(-\gamma^{-2}w^{-5} + 2w^{-4} - w^{-3}\right)\mathrm{d}w = \frac{1}{\beta^3}\left[\frac{\gamma^{-2}}{4w^4} - \frac{2}{3w^3} + \frac{1}{2w^2}\right]_{1-\beta}^{1+\beta}.$$

利用 $(1-\beta)(1+\beta) = \gamma^{-2}$，分别计算三项端值差：

$$\frac{1}{(1-\beta)^2}-\frac{1}{(1+\beta)^2} = 4\beta\gamma^4 = 4\beta(1-\beta^2)\gamma^6,$$

$$\frac{1}{(1-\beta)^3}-\frac{1}{(1+\beta)^3} = 2\beta(3+\beta^2)\gamma^6, \qquad \frac{1}{(1-\beta)^4}-\frac{1}{(1+\beta)^4} = 8\beta(1+\beta^2)\gamma^8.$$

代入 $I$（注意上下限相减反号）：

$$I = \frac{\beta\gamma^6}{\beta^3}\left[-2(1+\beta^2) + \frac{4}{3}(3+\beta^2) - 2(1-\beta^2)\right] = \frac{\gamma^6}{\beta^2}\left(\frac{4}{3}\beta^2\right) = \frac{4}{3}\gamma^6.$$

由此立即得到 $P = \frac{q^2 a^2}{2c^3}\cdot\frac{4}{3}\gamma^6 = \frac{2q^2 a^2}{3c^3}\gamma^6$，与 Liénard 公式完全一致。

**(b) 超相对论峰值角 $\theta_{\max}$**：

当 $\gamma\gg 1$ 时，$\beta \approx 1 - \frac{1}{2\gamma^2}$。对小角 $\theta\ll 1$，有 $\sin\theta \approx \theta$、$1-\beta\cos\theta \approx \frac{1}{2}(\gamma^{-2}+\theta^2)$，故角分布正比于 $f(\theta) = \frac{\theta^2}{(\gamma^{-2}+\theta^2)^5}$。令导数为零：

$$f'(\theta) = \frac{2\theta(\gamma^{-2}+\theta^2) - 10\theta^3}{(\gamma^{-2}+\theta^2)^6} = 0 \implies \gamma^{-2} - 4\theta^2 = 0 \implies \theta_{\max} \approx \frac{1}{2\gamma}.$$

这表明辐射高度集中在前向半张角 $\sim 1/\gamma$ 的空心圆锥面上。

</details>

**4.** 静止于原点的点电荷 $q$（质量 $m$）在 $t=0$ 时刻受到一个瞬时冲量外力 $F_{\mathrm{ext}}(t) = J_0\,\delta(t)$。在排除逃逸解的边界条件 $a(+\infty)=0$ 下，求解一维 Abraham–Lorentz 方程 $m(a - \tau_0\dot{a}) = J_0\,\delta(t)$：(a) 求出加速度 $a(t)$ 与速度 $v(t)$ 在 $t\lt 0$ 与 $t\gt 0$ 时的显式表达式，指出预加速特征；(b) 分别计算外力做的总功 $W_{\mathrm{ext}}$、电子最终动能 $K(+\infty)$ 与全过程总辐射能 $W_{\mathrm{rad}}$，验证能量严格守恒。

<details markdown="1">
<summary>点击显示答案</summary>

**(a) 求解 $a(t)$ 与 $v(t)$**：

排除逃逸解后的积分解为

$$a(t) = \frac{1}{m\tau_0}\int_t^{+\infty} e^{-(t'-t)/\tau_0}\,J_0\delta(t')\,\mathrm{d}t'.$$

- 当 $t \gt 0$ 时，积分区间 $[t,+\infty)$ 不包含 $t'=0$，故 $a(t) = 0$。
- 当 $t \lt 0$ 时，积分区间包含 $t'=0$，直接挑出 $t'=0$ 处的被积值：
  $$a(t) = \frac{J_0}{m\tau_0}e^{t/\tau_0} \qquad (t \lt 0).$$

由初始条件 $v(-\infty)=0$ 积分得速度：
- 当 $t \lt 0$ 时，$v(t) = \int_{-\infty}^t \frac{J_0}{m\tau_0}e^{t'/\tau_0}\,\mathrm{d}t' = \frac{J_0}{m}e^{t/\tau_0}$。
- 当 $t \ge 0$ 时，因 $a(t)=0$ 且速度在 $t=0$ 连续，故 $v(t) = \frac{J_0}{m}$。

可见尽管脉冲在 $t=0$ 才击中电子，电子却在 $t \lt 0$ 提前约 $\tau_0$ 的时间窗口内就开始指数加速，并在 $t=0$ 时刻已经达到最终速度 $J_0/m$——这就是典型的**预加速**。

**(b) 能量守恒检验**：

1. **外力总功**：由于 $v(t)$ 在 $t=0$ 连续（且恰等于 $J_0/m$），
   $$W_{\mathrm{ext}} = \int_{-\infty}^{+\infty} J_0\delta(t)\,v(t)\,\mathrm{d}t = J_0\,v(0) = \frac{J_0^2}{m}.$$
   （注意：在无辐射反作用的牛顿力学中，$v(t)$ 在 $t=0$ 处从 $0$ 跳到 $J_0/m$，平均速度为 $J_0/(2m)$，外力做功仅为 $J_0^2/(2m)$；此处正是预加速让电荷在受击瞬间已具速度 $J_0/m$，使外力多做了一倍功！）
2. **最终机械动能**：
   $$K(+\infty) = \frac{1}{2}m v(+\infty)^2 = \frac{J_0^2}{2m}.$$
3. **总辐射能**（仅在 $t \lt 0$ 加速段辐射）：
   $$W_{\mathrm{rad}} = \int_{-\infty}^{0} m\tau_0\,a(t)^2\,\mathrm{d}t = m\tau_0\left(\frac{J_0}{m\tau_0}\right)^2\int_{-\infty}^{0} e^{2t/\tau_0}\,\mathrm{d}t = \frac{J_0^2}{m\tau_0}\cdot\frac{\tau_0}{2} = \frac{J_0^2}{2m}.$$

求和立得 $K(+\infty) + W_{\mathrm{rad}} = \frac{J_0^2}{2m} + \frac{J_0^2}{2m} = \frac{J_0^2}{m} = W_{\mathrm{ext}}$，能量精确守恒（起止加速度均为零，故 Schott 边界项为零）。

</details>

**5.** 束缚在简谐势中的经典电子（固有角频率 $\omega_0$）受辐射反作用阻尼，满足 $\ddot{x} + \omega_0^2 x = \tau_0\dddot{x}$。在弱阻尼条件 $\omega_0\tau_0 \ll 1$ 下：(a) 用 Landau–Lifshitz 降阶将其化为标准二阶阻尼振子 $\ddot{x} + \gamma_{\mathrm{rad}}\dot{x} + \omega_0^2 x = 0$，求辐射阻尼率 $\gamma_{\mathrm{rad}}$ 与品质因数 $Q = \omega_0/\gamma_{\mathrm{rad}}$；(b) 证明经典辐射谱线的自然波长宽度 $\Delta\lambda = \frac{2\pi c}{\omega_0^2}\gamma_{\mathrm{rad}}$ 是一个与共振频率 $\omega_0$ 完全无关的普适常数，并估算其数值。

<details markdown="1">
<summary>点击显示答案</summary>

**(a) 降阶求阻尼率与品质因数**：

当 $\omega_0\tau_0 \ll 1$ 时，领头阶运动满足 $\ddot{x} \approx -\omega_0^2 x$。两边对时间求导得 $\dddot{x} \approx -\omega_0^2\dot{x}$，代回原方程右侧：

$$\ddot{x} + \omega_0^2 x = -\omega_0^2\tau_0\dot{x} \implies \ddot{x} + \gamma_{\mathrm{rad}}\dot{x} + \omega_0^2 x = 0,$$

其中辐射阻尼率与品质因数分别为

$$\gamma_{\mathrm{rad}} = \omega_0^2\tau_0 = \frac{2e^2\omega_0^2}{3m_e c^3}, \qquad Q = \frac{\omega_0}{\gamma_{\mathrm{rad}}} = \frac{1}{\omega_0\tau_0} = \frac{3\lambda_0}{4\pi r_e}.$$

检验能量一致性：阻尼振子振幅按 $e^{-\gamma_{\mathrm{rad}}t/2}$ 衰减，机械能按 $E(t) = E_0 e^{-\gamma_{\mathrm{rad}}t}$ 衰减，瞬时平均能损率为 $\gamma_{\mathrm{rad}}E$；而由 Larmor 公式算出的周期平均辐射功率为 $\langle P\rangle = \frac{2e^2}{3c^3}\cdot\frac{1}{2}\omega_0^4 x_0^2 = \left(\frac{2e^2\omega_0^2}{3m_e c^3}\right)\left(\frac{1}{2}m_e\omega_0^2 x_0^2\right) = \gamma_{\mathrm{rad}}E$，二者完全吻合。对可见光（$\lambda_0 \sim 5000\,\text{Å}$），$Q \sim 4\times 10^7 \gg 1$，弱阻尼微扰极其精确。

**(b) 普适自然波长宽度**：

阻尼振子辐射场的傅里叶功率谱为 Lorentz 线型，半高全宽（FWHM）为 $\Delta\omega = \gamma_{\mathrm{rad}} = \omega_0^2\tau_0$。由 $\lambda = 2\pi c/\omega$，波长宽度满足

$$\Delta\lambda = \left\lvert\frac{\mathrm{d}\lambda}{\mathrm{d}\omega}\right\rvert\Delta\omega = \frac{2\pi c}{\omega_0^2}(\omega_0^2\tau_0) = 2\pi c\tau_0.$$

$\omega_0^2$ 完美消去！代入 $\tau_0 = \frac{2r_e}{3c}$，得到与共振频率完全无关的经典自然线宽：

$$\Delta\lambda = \frac{4\pi}{3}r_e \approx 4.19 \times 2.82\times 10^{-13}\,\mathrm{cm} \approx 1.18\times 10^{-12}\,\mathrm{cm} = 1.18\times 10^{-4}\,\text{Å}.$$

</details>

## 参考

- **Griffiths**, *Introduction to Electrodynamics*（4th ed.）, Ch. 11（电偶极与磁偶极辐射、Larmor 与 Liénard 公式、Abraham–Lorentz 辐射反作用与隐藏在点电荷自力里的困难）
- **Jackson**, *Classical Electrodynamics*（3rd ed.）, Ch. 9（多极辐射展开）、Ch. 14（加速点电荷辐射、直线与圆周加速功率对比、前向聚束与同步辐射）、Ch. 15（轫致辐射）、Ch. 16（辐射阻尼、电磁质量、ALD 方程与经典电子模型）
- **Landau & Lifshitz**, *The Classical Theory of Fields*（卷 2《场论》）, §§66–76（偶极与四极辐射、Liénard 公式、同步辐射、辐射阻尼与 Landau–Lifshitz 降阶方程）
- **本仓库上游**：[第 3 章 多极展开与电介质](03-multipole-expansion-dielectrics.md)、[第 7 章 场的守恒律](07-conservation-laws-fields.md)、[第 12 章 电动力学的协变形式](12-covariant-electrodynamics.md)、[第 14 章 推迟势与 Liénard–Wiechert 势](14-retarded-potentials-lienard-wiechert.md)
- **本仓库下游与附录**：[第 16 章 单位制对照](16-units-conversion-appendix.md)、[量子力学：旧量子论](../../quantum-mechanics/docs/01-old-quantum-theory.md)、[QFT 书：QED](../../qft-sm/docs/stage-04-qft-core/05-qed.md)
