# 电磁波：从真空光速到介质、导体与波导

> **路线图位置**：第 2 部分（Maxwell 方程组）· 第 8 章
> **前置知识**：[第 6 章：电磁感应与位移电流](06-induction-displacement-current.md)、[第 7 章：场的守恒律](07-conservation-laws-fields.md)（以及[第 3 章](03-multipole-expansion-dielectrics.md)、[第 4 章](04-magnetostatics.md)的介质边界条件）
> **学习目标**：从真空 Maxwell 方程组直接导出电磁波动方程与光速 $c$；掌握平面单色波的横波结构、能流、辐射压、偏振与螺旋度；由边界条件严格推出线性介质界面的 Fresnel 公式、Brewster 角与全反射倏逝波；理解欧姆导体的趋肤深度与 Lorentz 色散模型的群速度；掌握理想导电矩形波导的 TE/TM 模分解、截止频率及空心波导无 TEM 模的拓扑原因。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。

## 1. 一句话总结

**位移电流把 Faraday 与 Ampère 两条定律闭合成一个自洽的动力学系统，直接预言电磁场以恒定速度 $c$ 作为横波独立传播，从而完成电、磁、光的历史性大统一；电磁波在不同边界与介质中的行为——反射折射、偏振选择、趋肤衰减、色散与波导截止——全部由 Maxwell 方程组叠加材料本构关系与边界条件唯一决定。**

## 2. 真空波动方程：电、磁与光的大统一

在无自由电荷与电流（$\rho = 0$、$\mathbf{J} = 0$）的真空中，高斯制 Maxwell 方程组写为

$$\nabla \cdot \mathbf{E} = 0, \qquad \nabla \cdot \mathbf{B} = 0$$

$$\nabla \times \mathbf{E} = -\frac{1}{c}\frac{\partial \mathbf{B}}{\partial t}, \qquad \nabla \times \mathbf{B} = \frac{1}{c}\frac{\partial \mathbf{E}}{\partial t}$$

对 Faraday 定律再取一次旋度，利用矢量恒等式 $\nabla \times (\nabla \times \mathbf{E}) = \nabla(\nabla \cdot \mathbf{E}) - \nabla^2\mathbf{E}$ 与无散条件 $\nabla \cdot \mathbf{E} = 0$，并代入 Ampère–Maxwell 定律：

$$-\nabla^2 \mathbf{E} = \nabla \times (\nabla \times \mathbf{E}) = -\frac{1}{c}\frac{\partial}{\partial t}(\nabla \times \mathbf{B}) = -\frac{1}{c^2}\frac{\partial^2 \mathbf{E}}{\partial t^2}$$

对 $\mathbf{B}$ 做完全对称的操作，即得齐次三维波动方程：

$$\boxed{\left(\nabla^2 - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right)\mathbf{E} = 0, \qquad \left(\nabla^2 - \frac{1}{c^2}\frac{\partial^2}{\partial t^2}\right)\mathbf{B} = 0}$$

这一步的物理意义远超一次微分运算：

1. **波速即光速**：常数 $c$ 原本只是静电单位制与静磁单位制之间电荷单位的换算比（Weber 与 Kohlrausch 于 1856 年通过莱顿瓶放电测得约 $3.1 \times 10^{10}\,\mathrm{cm/s}$），它竟然与 Fizeau 测得的真空光速吻合。Maxwell 由此断定：**光就是电磁波**。电、磁、光三门原本独立的学科在此合流。
2. **场的独立实在性**：波动方程的解无需任何带电物质在场即可自我维持——变化的 $\mathbf{B}$ 感生 $\mathbf{E}$，变化的 $\mathbf{E}$ 又通过位移电流感生 $\mathbf{B}$，两者交替推进。
3. **相对论的伏笔**：波动方程里出现的波速 $c$ 不依赖任何参考系或介质速度。若按经典力学的 Galileo 变换，波速理应随观察者速度改变——这一深刻矛盾正是[第 10 章](10-maxwell-vs-galileo.md)狭义相对论的直接导火索。

## 3. 平面单色波：横波性、能流、辐射压与偏振

### 3.1 复数表示与横波条件

波动方程是线性的，任意解都可按平面单色波做 Fourier 叠加。我们引入复振幅（常复矢量）$\mathbf{E}_0, \mathbf{B}_0$，将物理实场记为

$$\mathbf{E}(\mathbf{r}, t) = \operatorname{Re}\!\left[\mathbf{E}_0 e^{i(\mathbf{k}\cdot\mathbf{r} - \omega t)}\right], \qquad \mathbf{B}(\mathbf{r}, t) = \operatorname{Re}\!\left[\mathbf{B}_0 e^{i(\mathbf{k}\cdot\mathbf{r} - \omega t)}\right]$$

其中 $\mathbf{k}$ 为波矢（大小 $k = \lvert\mathbf{k}\rvert = 2\pi/\lambda$），$\omega \gt 0$ 为角频率。由于 Maxwell 方程为实系数线性方程，可直接对复场做代数替换 $\nabla \to i\mathbf{k}$、$\partial_t \to -i\omega$：

$$\mathbf{k} \cdot \mathbf{E}_0 = 0, \qquad \mathbf{k} \cdot \mathbf{B}_0 = 0$$

$$\mathbf{k} \times \mathbf{E}_0 = \frac{\omega}{c}\mathbf{B}_0, \qquad \mathbf{k} \times \mathbf{B}_0 = -\frac{\omega}{c}\mathbf{E}_0$$

由此立得三条基本性质：

1. **真空色散关系**：将第三式代入第四式，得 $\mathbf{k}\times(\mathbf{k}\times\mathbf{E}_0) = -k^2\mathbf{E}_0 = -(\omega^2/c^2)\mathbf{E}_0$，即 $\omega = ck$。
2. **横波条件**：$\mathbf{k}\cdot\mathbf{E}_0 = \mathbf{k}\cdot\mathbf{B}_0 = 0$，电场与磁场均垂直于传播方向 $\hat{\mathbf{k}} = \mathbf{k}/k$。尽管三维矢量有 3 个分量，电磁波只有 **2 个独立偏振自由度**（在量子化后对应无质量自旋-1 光子的两个横向极化态）。
3. **电磁场耦合关系**：

$$\boxed{\mathbf{B}_0 = \hat{\mathbf{k}} \times \mathbf{E}_0}$$

在高斯制下，$\lvert\mathbf{B}_0\rvert = \lvert\mathbf{E}_0\rvert$ 数值严格相等，且 $(\mathbf{E}, \mathbf{B}, \hat{\mathbf{k}})$ 在每一时刻构成右手正交三元组，同相振荡。

### 3.2 能量、动量与辐射压

由[第 7 章](07-conservation-laws-fields.md)的能量密度 $u = \frac{1}{8\pi}(\mathbf{E}^2 + \mathbf{B}^2)$ 与 Poynting 矢量 $\mathbf{S} = \frac{c}{4\pi}(\mathbf{E}\times\mathbf{B})$，对高频单色波更关心一个周期 $T = 2\pi/\omega$ 的时间平均。利用复振幅乘积的时间平均恒等式

$$\left\langle \operatorname{Re}\!\left(\mathbf{A}e^{-i\omega t}\right) \cdot \operatorname{Re}\!\left(\mathbf{B}e^{-i\omega t}\right) \right\rangle = \frac{1}{2}\operatorname{Re}\!\left(\mathbf{A}\cdot\mathbf{B}^*\right)$$

（叉乘同理），代入 $\mathbf{B}_0 = \hat{\mathbf{k}}\times\mathbf{E}_0$ 与 $\mathbf{k}\cdot\mathbf{E}_0 = 0$，得时间平均能量密度与能流（光强 $I = \lvert\langle\mathbf{S}\rangle\rvert$）：

$$\langle u \rangle = \frac{1}{16\pi}\left(\lvert\mathbf{E}_0\rvert^2 + \lvert\mathbf{B}_0\rvert^2\right) = \frac{1}{8\pi}\lvert\mathbf{E}_0\rvert^2$$

$$\boxed{\langle \mathbf{S} \rangle = \frac{c}{8\pi}\operatorname{Re}\!\left(\mathbf{E}_0 \times \mathbf{B}_0^*\right) = \frac{c}{8\pi}\operatorname{Re}\!\left[\mathbf{E}_0 \times (\hat{\mathbf{k}} \times \mathbf{E}_0^*)\right] = \frac{c}{8\pi}\lvert\mathbf{E}_0\rvert^2 \hat{\mathbf{k}} = c\langle u \rangle\hat{\mathbf{k}}}$$

上述推导对任意复矢量 $\mathbf{E}_0$（包括椭圆与圆偏振）都成立，因为 $\mathbf{E}_0 \times (\hat{\mathbf{k}}\times\mathbf{E}_0^*) = (\mathbf{E}_0\cdot\mathbf{E}_0^*)\hat{\mathbf{k}} - (\mathbf{E}_0\cdot\hat{\mathbf{k}})\mathbf{E}_0^* = \lvert\mathbf{E}_0\rvert^2\hat{\mathbf{k}}$。

由场的动量密度 $\mathbf{g} = \mathbf{S}/c^2$，平面波携带的动量密度满足 $\langle\mathbf{g}\rangle = \frac{\langle u\rangle}{c}\hat{\mathbf{k}}$，对应单位时间穿过单位垂直截面的动量流（即 Maxwell 应力张量沿传播方向的分量 $-\langle T_{kk}\rangle$）为 $\langle u \rangle = \langle S \rangle / c$。因此，一束光强为 $I = \langle S \rangle$ 的平面波**正入射**到界面上产生的**辐射压**为：

- **完全吸收面**：动量全部交给物体，$P_{\text{abs}} = \langle u \rangle = \frac{I}{c}$；
- **完全反射面**：动量反向，传递两倍动量，$P_{\text{ref}} = 2\langle u \rangle = \frac{2I}{c}$。

### 3.3 偏振态与螺旋度

取传播方向 $\hat{\mathbf{k}} = \hat{\mathbf{z}}$，复振幅 $\mathbf{E}_0$ 落在 $xy$ 平面内，一般可写为

$$\mathbf{E}_0 = E_1 \hat{\mathbf{x}} + E_2 e^{i\delta}\hat{\mathbf{y}}, \qquad E_1, E_2 \ge 0,\quad \delta \in (-\pi, \pi]$$

取实部得 $\mathbf{E}(z,t) = E_1\cos(kz-\omega t)\hat{\mathbf{x}} + E_2\cos(kz-\omega t+\delta)\hat{\mathbf{y}}$。固定 $z$ 观察电场矢量端点的轨迹，按相位差 $\delta$ 与振幅比分为三类：

| 偏振态 | 复振幅条件 | 物理图像与典型例子 |
| :--- | :--- | :--- |
| 线偏振 | $\delta = 0$ 或 $\pi$（含 $E_1 = 0$ 或 $E_2 = 0$） | $\mathbf{E}$ 沿固定直线往复振荡，方向角 $\tan\alpha = \pm E_2/E_1$ |
| 圆偏振 | $E_1 = E_2 \gt 0$ 且 $\delta = \pm\pi/2$ | $\lvert\mathbf{E}\rvert$ 恒定，矢量以角速度 $\omega$ 匀速旋转 |
| 椭圆偏振 | 一般 $(E_1, E_2, \delta)$ | $\mathbf{E}$ 端点在 $xy$ 平面描出一般椭圆，长短轴与坐标轴夹角由 $E_1, E_2, \delta$ 决定 |

对圆偏振，引入**螺旋度基矢**（helicity basis）最为清晰：

$$\hat{\mathbf{e}}_\pm = \frac{1}{\sqrt{2}}(\hat{\mathbf{x}} \pm i\hat{\mathbf{y}}), \qquad \hat{\mathbf{e}}_a^* \cdot \hat{\mathbf{e}}_b = \delta_{ab}$$

取 $\mathbf{E}_0 = E_0 \hat{\mathbf{e}}_+$（$E_0 \gt 0$），在 $z = 0$ 处实电场为 $\mathbf{E}(0,t) = \frac{E_0}{\sqrt{2}}[\cos(\omega t)\hat{\mathbf{x}} + \sin(\omega t)\hat{\mathbf{y}}]$：随时间增加，$\mathbf{E}$ 从 $+\hat{\mathbf{x}}$ 转往 $+\hat{\mathbf{y}}$，由右手定则大拇指指向 $+\hat{\mathbf{z}} = +\hat{\mathbf{k}}$。因此：

- $\hat{\mathbf{e}}_+$ 对应**正螺旋度**（$\lambda = +1$，物理/粒子物理惯例中的右旋圆偏振；注意传统光学惯例是迎着来波观察，把同一束波称为左旋圆偏振）；
- $\hat{\mathbf{e}}_-$ 对应**负螺旋度**（$\lambda = -1$）。

有限截面的圆偏振光束不仅携带能量与动量，还携带沿传播方向的自旋角动量，其角动量流密度与能流密度之比为 $\pm 1/\omega$（经典场论结果，可由第 7 章角动量密度 $\mathbf{r}\times\mathbf{g}$ 对有限波束横截面求积得到，注意无限平面波因边界项缺失会漏掉此贡献）。在量子图像里，每个光子能量为 $\hbar\omega$，于是自旋沿传播方向的投影恰为 $\pm\hbar$——经典螺旋度与光子自旋在此无缝对接。

## 4. 线性无耗介质与界面反射折射

### 4.1 折射率与运动学定律

在均匀、各向同性、线性无耗介质中，本构关系为 $\mathbf{D} = \varepsilon\mathbf{E}$、$\mathbf{B} = \mu\mathbf{H}$（高斯制下 $\varepsilon, \mu$ 无量纲，真空 $\varepsilon = \mu = 1$）。无自由源时，Maxwell 方程组导出介质波动方程

$$\left(\nabla^2 - \frac{\varepsilon\mu}{c^2}\frac{\partial^2}{\partial t^2}\right)\mathbf{E} = 0$$

波的相速度降为 $v = c/n$，其中**折射率** $n = \sqrt{\varepsilon\mu}$，色散关系为 $k = n\omega/c$。平面波的场间关系修正为

$$\mathbf{B}_0 = n\,\hat{\mathbf{k}}\times\mathbf{E}_0, \qquad \mathbf{H}_0 = \frac{n}{\mu}\,\hat{\mathbf{k}}\times\mathbf{E}_0 = \sqrt{\frac{\varepsilon}{\mu}}\,\hat{\mathbf{k}}\times\mathbf{E}_0$$

时间平均能流为 $\langle\mathbf{S}\rangle = \frac{c}{8\pi}\operatorname{Re}(\mathbf{E}_0\times\mathbf{H}_0^*) = \frac{c}{8\pi}\sqrt{\frac{\varepsilon}{\mu}}\lvert\mathbf{E}_0\rvert^2\hat{\mathbf{k}}$。

现考虑 $z = 0$ 平面分隔介质 1（$z \lt 0$，$\varepsilon_1, \mu_1, n_1$）与介质 2（$z \gt 0$，$\varepsilon_2, \mu_2, n_2$）。一列平面波从介质 1 以入射角 $\theta_I$ 射向界面（取入射面为 $xz$ 平面），激起反射波（$R$）与透射波（$T$）：

$$\mathbf{E}_I(\mathbf{r},t) = \mathbf{E}_{0I}e^{i(\mathbf{k}_I\cdot\mathbf{r}-\omega_I t)}, \quad \mathbf{E}_R(\mathbf{r},t) = \mathbf{E}_{0R}e^{i(\mathbf{k}_R\cdot\mathbf{r}-\omega_R t)}, \quad \mathbf{E}_T(\mathbf{r},t) = \mathbf{E}_{0T}e^{i(\mathbf{k}_T\cdot\mathbf{r}-\omega_T t)}$$

无自由面电荷与面电流时，界面 $z = 0$ 处任意 $(x, y, t)$ 必须满足电磁边界条件：$\mathbf{E}_\parallel, \mathbf{H}_\parallel, D_z, B_z$ 连续。要使三个指数因子在所有 $(x,y,t)$ 上恒满足线性关系，它们的相位在 $z = 0$ 处必须处处相等，由此无需任何动力学细节即得**运动学三定律**：

1. **频率守恒**：$\omega_I = \omega_R = \omega_T \equiv \omega$。
2. **共面性**：$k_{Iy} = k_{Ry} = k_{Ty} = 0$，入射、反射、透射波矢同在入射面 $xz$ 内。
3. **切向波矢守恒**（$k_{Ix} = k_{Rx} = k_{Tx}$）：利用 $k_I = k_R = n_1\omega/c$ 与 $k_T = n_2\omega/c$，立即给出**反射定律**与 **Snell 折射定律**：

$$\boxed{\theta_R = \theta_I, \qquad n_1\sin\theta_I = n_2\sin\theta_T}$$

### 4.2 Fresnel 公式（$s$-偏振与 $p$-偏振）

由于 $xz$ 平面是体系的镜像对称面，任意入射偏振都可分解为两个互不耦合的本征偏振：

- **$s$-偏振（TE 模）**：电场垂直于入射面（沿 $\hat{\mathbf{y}}$，德语 *senkrecht* 意为“垂直”）；
- **$p$-偏振（TM 模）**：电场平行于入射面（磁场沿 $\hat{\mathbf{y}}$，德语 *parallel*）。

波矢方向为 $\hat{\mathbf{k}}_I = (\sin\theta_I, 0, \cos\theta_I)$、$\hat{\mathbf{k}}_R = (\sin\theta_I, 0, -\cos\theta_I)$、$\hat{\mathbf{k}}_T = (\sin\theta_T, 0, \cos\theta_T)$。

**一、$s$-偏振推导**：设 $\mathbf{E}_{0I} = E_{0I}\hat{\mathbf{y}}$、$\mathbf{E}_{0R} = E_{0R}\hat{\mathbf{y}}$、$\mathbf{E}_{0T} = E_{0T}\hat{\mathbf{y}}$。由 $\mathbf{H}_0 = \frac{n}{\mu}\hat{\mathbf{k}}\times\mathbf{E}_0$，三波磁场的 $x$ 分量分别为 $-\frac{n_1}{\mu_1}\cos\theta_I E_{0I}$、$+\frac{n_1}{\mu_1}\cos\theta_I E_{0R}$、$-\frac{n_2}{\mu_2}\cos\theta_T E_{0T}$。切向场 $E_y$ 与 $H_x$ 在 $z=0$ 连续给出

$$E_{0I} + E_{0R} = E_{0T}, \qquad \frac{n_1}{\mu_1}\cos\theta_I(E_{0I} - E_{0R}) = \frac{n_2}{\mu_2}\cos\theta_T E_{0T}$$

联立解得 $s$-偏振振幅反射系数与透射系数（一般磁介质）：

$$r_s \equiv \frac{E_{0R}}{E_{0I}} = \frac{\frac{n_1}{\mu_1}\cos\theta_I - \frac{n_2}{\mu_2}\cos\theta_T}{\frac{n_1}{\mu_1}\cos\theta_I + \frac{n_2}{\mu_2}\cos\theta_T}, \qquad t_s \equiv \frac{E_{0T}}{E_{0I}} = \frac{2\frac{n_1}{\mu_1}\cos\theta_I}{\frac{n_1}{\mu_1}\cos\theta_I + \frac{n_2}{\mu_2}\cos\theta_T}$$

**二、$p$-偏振推导**：选取入射面内单位偏振矢量 $\hat{\mathbf{e}}_I = (\cos\theta_I, 0, -\sin\theta_I)$、$\hat{\mathbf{e}}_R = (-\cos\theta_I, 0, -\sin\theta_I)$、$\hat{\mathbf{e}}_T = (\cos\theta_T, 0, -\sin\theta_T)$，使三波均满足 $\hat{\mathbf{k}}\times\hat{\mathbf{e}} = +\hat{\mathbf{y}}$（从而 $\mathbf{H}_0 = \frac{n}{\mu}E_0\hat{\mathbf{y}}$ 统一朝向 $+\hat{\mathbf{y}}$）。切向场 $E_x$ 与 $H_y$ 连续给出

$$\cos\theta_I(E_{0I} - E_{0R}) = \cos\theta_T E_{0T}, \qquad \frac{n_1}{\mu_1}(E_{0I} + E_{0R}) = \frac{n_2}{\mu_2} E_{0T}$$

联立解得 $p$-偏振振幅系数：

$$r_p \equiv \frac{E_{0R}}{E_{0I}} = \frac{\frac{n_2}{\mu_2}\cos\theta_I - \frac{n_1}{\mu_1}\cos\theta_T}{\frac{n_2}{\mu_2}\cos\theta_I + \frac{n_1}{\mu_1}\cos\theta_T}, \qquad t_p \equiv \frac{E_{0T}}{E_{0I}} = \frac{2\frac{n_1}{\mu_1}\cos\theta_I}{\frac{n_2}{\mu_2}\cos\theta_I + \frac{n_1}{\mu_1}\cos\theta_T}$$

对常见光学介质（非磁性，$\mu_1 = \mu_2 = 1$），**Fresnel 公式**化为标准形式：

$$\boxed{r_s = \frac{n_1\cos\theta_I - n_2\cos\theta_T}{n_1\cos\theta_I + n_2\cos\theta_T}, \quad t_s = \frac{2n_1\cos\theta_I}{n_1\cos\theta_I + n_2\cos\theta_T}}$$

$$\boxed{r_p = \frac{n_2\cos\theta_I - n_1\cos\theta_T}{n_2\cos\theta_I + n_1\cos\theta_T}, \quad t_p = \frac{2n_1\cos\theta_I}{n_2\cos\theta_I + n_1\cos\theta_T}}$$

检查正入射极限 $\theta_I = \theta_T = 0$：$r_s = \frac{n_1 - n_2}{n_1 + n_2}$，$r_p = \frac{n_2 - n_1}{n_2 + n_1}$，由于 $\hat{\mathbf{e}}_R = -\hat{\mathbf{x}}$ 与 $\hat{\mathbf{e}}_I = +\hat{\mathbf{x}}$ 反向，实际矢量场 $\mathbf{E}_{0R} = \frac{n_1 - n_2}{n_1 + n_2}\mathbf{E}_{0I}$ 对两种偏振完全一致；当光从光疏介质射入光密介质（$n_1 \lt n_2$）时，反射电场产生 $\pi$ 的**半波损失**。

按垂直于界面的时间平均能流 $\langle\mathbf{S}\rangle\cdot\hat{\mathbf{z}}$ 定义**反射率** $R$ 与**透射率** $T$：

$$R = \frac{\lvert\langle S_{Rz}\rangle\rvert}{\langle S_{Iz}\rangle} = \lvert r\rvert^2, \qquad T = \frac{\langle S_{Tz}\rangle}{\langle S_{Iz}\rangle} = \frac{(n_2/\mu_2)\cos\theta_T}{(n_1/\mu_1)\cos\theta_I}\lvert t\rvert^2$$

当 $\theta_T$ 为实角时，直接代入 $r_s, t_s$ 或 $r_p, t_p$ 均可验算能量守恒 $R + T = 1$（透射率里的几何因子 $\cos\theta_T/\cos\theta_I$ 反映光束折射后横截面积的变化）。

### 4.3 Brewster 角与全反射倏逝波

**Brewster 角（起偏角）**：对非磁性介质，$\mu_1 = \mu_2 = 1$。观察 $r_p = 0$ 的条件：

$$n_2\cos\theta_I = n_1\cos\theta_T$$

与 Snell 定律 $n_1\sin\theta_I = n_2\sin\theta_T$ 相乘，得 $\sin(2\theta_I) = \sin(2\theta_T)$。因 $n_1 \neq n_2$ 排除 $\theta_I = \theta_T$，故必有 $\theta_I + \theta_T = \pi/2$。此时 $\sin\theta_T = \cos\theta_I$，代入 Snell 定律得

$$\boxed{\tan\theta_B = \frac{n_2}{n_1}}$$

其微观物理图像极其直观：折射波在介质 2 内驱动分子电偶极子沿 $\mathbf{E}_T$ 方向（垂直于 $\mathbf{k}_T$）振动；当 $\theta_I + \theta_T = \pi/2$ 时，反射光线方向 $\mathbf{k}_R$ 恰好垂直于 $\mathbf{k}_T$，也就是**沿着电偶极子的振动轴**。偶极子在其振动轴方向辐射为零，故 $p$-偏振反射波完全消失！相比之下，非磁性介质中 $r_s = 0$ 要求 $n_1\cos\theta_I = n_2\cos\theta_T$，与 Snell 定律联立平方相加会推出 $n_1^2 = n_2^2$，故 $s$-偏振不存在 Brewster 角。

**全内反射与倏逝波**：当光从光密介质射向光疏介质（$n_1 \gt n_2$），且入射角超过**临界角** $\theta_c = \arcsin(n_2/n_1)$ 时，$\sin\theta_T = (n_1/n_2)\sin\theta_I \gt 1$，折射角不再为实数，而 $\cos\theta_T$ 转为纯虚数：

$$\cos\theta_T = i\sqrt{\left(\frac{n_1}{n_2}\right)^2\sin^2\theta_I - 1}$$

（虚部取正号以保证场在 $z \to +\infty$ 处不发散）。于是透射波的 $z$ 向波数 $k_{Tz} = \frac{n_2\omega}{c}\cos\theta_T = i\kappa$，其中衰减系数

$$\kappa = \frac{\omega}{c}\sqrt{n_1^2\sin^2\theta_I - n_2^2} \gt 0$$

介质 2 中的场写为

$$\mathbf{E}_T(\mathbf{r}, t) = \mathbf{E}_{0T}\,e^{-\kappa z}e^{i(k_{Ix}x - \omega t)}$$

这便是**倏逝波**（evanescent wave）：它沿界面（$x$ 方向）传播，而在垂直界面方向（$z \gt 0$）按特征深度 $1/\kappa \sim \lambda$ 指数衰减。将纯虚的 $\cos\theta_T$ 代入 Fresnel 公式可见，$r_s$ 与 $r_p$ 均具有 $(a - ib)/(a + ib)$ 的形式，故 $\lvert r_s\rvert = \lvert r_p\rvert = 1$，反射率严格为 $100\%$，但反射波获得与偏振相关的相移（据此可制作把线偏振转为圆偏振的 Fresnel 棱体）。虽然介质 2 中存在非零场，但时间平均法向能流 $\langle S_{Tz}\rangle = 0$（见自检题 3），能量只在界面附近浅层做平行输运；若在距离 $\sim 1/\kappa$ 处放上第三块高折射率介质，倏逝波即可“隧穿”恢复传播波——即**受抑全内反射**，与量子力学势垒隧穿在数学上同构。

## 5. 导体与色散介质

### 5.1 欧姆导体、复波矢与趋肤深度

在满足欧姆定律 $\mathbf{J}_f = \sigma\mathbf{E}$ 的均匀线性导体（介电常数 $\varepsilon$、磁导率 $\mu$、电导率 $\sigma$）中，电荷守恒给出 $\partial_t \rho_f = -\nabla\cdot(\sigma\mathbf{E}) = -\frac{4\pi\sigma}{\varepsilon}\rho_f$，因此任何自由体电荷密度都会在极短的弛豫时间 $\tau_c = \frac{\varepsilon}{4\pi\sigma}$ 内指数衰减为零（良金属中 $\tau_c \sim 10^{-18}\,\mathrm{s}$）。对稳态单色波（$e^{-i\omega t}$），可取 $\rho_f = 0$，Ampère–Maxwell 定律变为

$$\nabla \times \mathbf{H} = \frac{4\pi}{c}\sigma\mathbf{E} - i\frac{\omega}{c}\varepsilon\mathbf{E} = -i\frac{\omega}{c}\underbrace{\left(\varepsilon + i\frac{4\pi\sigma}{\omega}\right)}_{\tilde{\varepsilon}(\omega)}\mathbf{E}$$

可见传导电流等价于给介电常数加上一个虚部。结合 $\nabla \times \mathbf{E} = i\frac{\omega}{c}\mu\mathbf{H}$，平面波 $e^{i(\tilde{k}z - \omega t)}$ 满足**复色散关系**：

$$\tilde{k}^2 = \frac{\omega^2}{c^2}\mu\left(\varepsilon + i\frac{4\pi\sigma}{\omega}\right)$$

令 $\tilde{k} = k_R + ik_I$（$k_R, k_I \gt 0$），解实虚部方程得

$$k_R = \frac{\omega}{c}\sqrt{\frac{\varepsilon\mu}{2}}\left[\sqrt{1 + \left(\frac{4\pi\sigma}{\varepsilon\omega}\right)^2} + 1\right]^{1/2}, \qquad k_I = \frac{\omega}{c}\sqrt{\frac{\varepsilon\mu}{2}}\left[\sqrt{1 + \left(\frac{4\pi\sigma}{\varepsilon\omega}\right)^2} - 1\right]^{1/2}$$

波幅按 $e^{-k_I z}$ 衰减，特征穿透距离为 $1/k_I$。在**良导体极限**下，传导电流远大于位移电流，即无量纲参数 $\frac{4\pi\sigma}{\varepsilon\omega} \gg 1$，此时

$$\tilde{k}^2 \approx i\frac{4\pi\mu\sigma\omega}{c^2} \implies \tilde{k} \approx (1 + i)\frac{\sqrt{2\pi\mu\sigma\omega}}{c} \equiv \frac{1 + i}{\delta}$$

由此得到高斯制下的**趋肤深度**（skin depth）：

$$\boxed{\delta = \frac{1}{k_I} = \frac{c}{\sqrt{2\pi\mu\sigma\omega}}}$$

趋肤深度 $\delta \propto 1/\sqrt{\omega\sigma}$：频率越高、导电性越好，电磁波越被排斥在导体表层（例如铜在 $60\,\mathrm{Hz}$ 下 $\delta \approx 8.5\,\mathrm{mm}$，在 $1\,\mathrm{GHz}$ 微波下 $\delta \approx 2\,\mu\mathrm{m}$）。此外，由于 $\mathbf{B}_0 = \frac{c}{\omega}\tilde{k}(\hat{\mathbf{z}}\times\mathbf{E}_0)$ 中 $\tilde{k} \propto e^{i\pi/4}$，良导体内磁场滞后电场 $45^\circ$，且能量几乎全以磁能形式存在（见自检题 4）。

### 5.2 Lorentz 振子色散模型与群速度

前面假设 $\varepsilon$ 为实常数，但在微观上极化来自带电粒子对电磁波的受迫响应，必然依赖频率 $\omega$——这就是**色散**（dispersion）。Lorentz 模型把原子中每个束缚电子看作质量为 $m$、电荷为 $-e$、固有频率 $\omega_0$、阻尼系数 $\gamma$ 的经典谐振子。在单色电场 $\mathbf{E}_0 e^{-i\omega t}$ 驱动下（忽略相对弱 $v/c$ 量级的磁场 Lorentz 力）：

$$m\left(\ddot{\mathbf{x}} + \gamma\dot{\mathbf{x}} + \omega_0^2\mathbf{x}\right) = -e\mathbf{E}_0 e^{-i\omega t} \implies \mathbf{x}(t) = \frac{-e/m}{\omega_0^2 - \omega^2 - i\gamma\omega}\mathbf{E}(t)$$

若单位体积有 $N$ 个分子，每个分子中频率为 $\omega_j$、阻尼为 $\gamma_j$ 的振子权重（振子强度）为 $f_j$，则极化强度 $\mathbf{P} = -N e \sum_j f_j \mathbf{x}_j$，由高斯制 $\varepsilon(\omega) = 1 + 4\pi P/E$ 得 **Lorentz 色散公式**：

$$\boxed{\varepsilon(\omega) = 1 + \omega_p^2 \sum_j \frac{f_j}{\omega_j^2 - \omega^2 - i\gamma_j\omega}, \qquad \omega_p \equiv \sqrt{\frac{4\pi N e^2}{m}}}$$

其中 $\omega_p$ 为**等离子体频率**。这一简洁模型统一解释了三类重要光学现象：

1. **正常色散与反常色散**：远离共振频率 $\omega_j$ 时，$\gamma_j$ 可忽略，$\operatorname{Re}\varepsilon(\omega)$ 随 $\omega$ 单调上升（$\mathrm{d}n/\mathrm{d}\omega \gt 0$，如可见光在玻璃中的正常色散，紫光折射率大于红光）；而在共振吸收带 $\lvert\omega - \omega_j\rvert \lesssim \gamma_j$ 内，$\operatorname{Im}\varepsilon(\omega)$ 出现吸收峰，同时 $\operatorname{Re}\varepsilon(\omega)$ 随 $\omega$ 急剧下降（$\mathrm{d}n/\mathrm{d}\omega \lt 0$，**反常色散**）。
2. **自由电子等离子体极限**：令 $\omega_0 = 0$、$\gamma \to 0$，得 $\varepsilon(\omega) = 1 - \omega_p^2/\omega^2$，色散关系为 $\omega^2 = \omega_p^2 + c^2 k^2$。当 $\omega \lt \omega_p$ 时 $k$ 为纯虚数，电磁波不能穿透而被全反射——这解释了地球电离层反射短波无线电波，以及金属在可见光下发亮、在紫外高频（$\omega \gt \omega_p$）却变得透明的原因。
3. **波包与群速度**：单色波在时空无限延伸，不能传递信息。真实光脉冲是由频率集中在 $\omega_0$ 附近的波列叠加成的波包：

$$E(z,t) = \int A(k)\,e^{i[kz - \omega(k)t]}\,\mathrm{d}k$$

在中心波数 $k_0$ 附近做一阶展开 $\omega(k) \approx \omega_0 + \left(\frac{\mathrm{d}\omega}{\mathrm{d}k}\right)_{k_0}(k - k_0)$，代入积分得

$$E(z,t) \approx e^{i(k_0 z - \omega_0 t)} \int A(k)\,e^{i(k - k_0)(z - v_g t)}\,\mathrm{d}k \equiv \mathcal{E}(z - v_g t)\,e^{i(k_0 z - \omega_0 t)}$$

快速振荡的载波以**相速度** $v_p = \omega/k = c/n(\omega)$ 前进，而承载能量与包络形状的调制函数 $\mathcal{E}$ 以**群速度**移动：

$$\boxed{v_g = \frac{\mathrm{d}\omega}{\mathrm{d}k} = \frac{c}{n(\omega) + \omega\frac{\mathrm{d}n}{\mathrm{d}\omega}}}$$

以等离子体为例（$\omega^2 = \omega_p^2 + c^2 k^2$），相速度 $v_p = \omega/k = c/\sqrt{1 - \omega_p^2/\omega^2} \gt c$，而群速度 $v_g = c^2 k/\omega = c\sqrt{1 - \omega_p^2/\omega^2} \lt c$，两者满足 $v_p v_g = c^2$，并不违背相对论因果律。在强吸收的反常色散区，$\mathrm{d}n/\mathrm{d}\omega \lt 0$ 甚至可使形式上的 $v_g \gt c$，此时波包严重畸变、一阶展开失效；严格由 Kramers–Kronig 因果色散关系（源于 $\mathbf{x}(t)$ 只依赖过去时刻的电场）可证，信号波前的传播速度恒严格等于真空光速 $c$。

## 6. 波导浅尝：理想导电矩形波导

### 6.1 横向场分解与为何空心单导体波导无 TEM 模

高频微波若用开放空间发射会迅速发散，工程上常将其约束在空心金属管（**波导**，waveguide）内传输。理想化为管壁是完美导体（$\sigma \to \infty$、$\delta \to 0$），内部为真空、沿 $\hat{\mathbf{z}}$ 方向截面 $\Omega$ 均匀的柱形管。完美导体内部 $\mathbf{E} = \mathbf{B} = 0$，故内壁 $\partial\Omega$ 上的边界条件为

$$\mathbf{E}_\parallel\rvert_{\partial\Omega} = 0, \qquad B_\perp\rvert_{\partial\Omega} = 0$$

寻找沿 $z$ 方向传播的单色导行波：$\mathbf{E}(\mathbf{r},t) = \mathbf{E}(x,y)e^{i(k_z z - \omega t)}$、$\mathbf{B}(\mathbf{r},t) = \mathbf{B}(x,y)e^{i(k_z z - \omega t)}$。将梯度与场分解为横向与纵向分量：$\nabla = \nabla_\perp + ik_z\hat{\mathbf{z}}$，$\mathbf{E} = \mathbf{E}_\perp + E_z\hat{\mathbf{z}}$，$\mathbf{B} = \mathbf{B}_\perp + B_z\hat{\mathbf{z}}$。写出两个旋度方程的 $x, y$ 分量：

$$\partial_y E_z - ik_z E_y = i\frac{\omega}{c}B_x, \qquad ik_z E_x - \partial_x E_z = i\frac{\omega}{c}B_y$$

$$\partial_y B_z - ik_z B_y = -i\frac{\omega}{c}E_x, \qquad ik_z B_x - \partial_x B_z = -i\frac{\omega}{c}E_y$$

消元即可把全部横向分量用两个标量纵向场 $E_z, B_z$ 显式表出！记 $k_\perp^2 \equiv \frac{\omega^2}{c^2} - k_z^2$，当 $k_\perp^2 \neq 0$ 时：

$$\boxed{\mathbf{E}_\perp = \frac{i}{k_\perp^2}\left(k_z \nabla_\perp E_z - \frac{\omega}{c}\hat{\mathbf{z}}\times\nabla_\perp B_z\right), \qquad \mathbf{B}_\perp = \frac{i}{k_\perp^2}\left(k_z \nabla_\perp B_z + \frac{\omega}{c}\hat{\mathbf{z}}\times\nabla_\perp E_z\right)}$$

而纵向场由真空波动方程退化为二维 Helmholtz 方程：

$$\left(\nabla_\perp^2 + k_\perp^2\right)E_z = 0, \qquad \left(\nabla_\perp^2 + k_\perp^2\right)B_z = 0$$

至于边界条件：$\mathbf{E}_\parallel = 0$ 直接给出 Dirichlet 条件 $E_z\rvert_{\partial\Omega} = 0$；而在边界上沿法向 $\hat{\mathbf{n}}$ 投影 $\mathbf{B}_\perp\cdot\hat{\mathbf{n}} = 0$（注意 $E_z\rvert_{\partial\Omega} = 0 \implies \nabla_\perp E_z \parallel \hat{\mathbf{n}} \implies (\hat{\mathbf{z}}\times\nabla_\perp E_z)\cdot\hat{\mathbf{n}} = 0$），给出 Neumann 条件 $\frac{\partial B_z}{\partial n}\rvert_{\partial\Omega} = 0$。由此，任意导行模天然分解为三类：

- **TE 模**（横电模）：$E_z \equiv 0$，由 $B_z$ 及 Neumann 边值问题确定；
- **TM 模**（横磁模）：$B_z \equiv 0$，由 $E_z$ 及 Dirichlet 边值问题确定；
- **TEM 模**（横电磁模）：$E_z \equiv 0$ 且 $B_z \equiv 0$。

**为什么空心单导体波导不存在 TEM 模？** 若 $E_z = B_z = 0$，要得到非零横向场必须有 $k_\perp^2 = 0$（即 $k_z = \omega/c$）。此时 Maxwell 方程的 $z$ 分量与无散条件退化为纯二维静电方程：

$$\nabla_\perp \times \mathbf{E}_\perp = 0, \qquad \nabla_\perp \cdot \mathbf{E}_\perp = 0$$

因此可引入二维静电势 $\mathbf{E}_\perp(x,y) = -\nabla_\perp\Phi(x,y)$，它在截面 $\Omega$ 内满足 Laplace 方程 $\nabla_\perp^2 \Phi = 0$。由于管壁是连通的理想导体，$\mathbf{E}_\parallel = 0$ 强制 $\Phi$ 在整个边界 $\partial\Omega$ 上取同一个常数 $\Phi_0$。对**单连通**空心波导，由[第 2 章](02-electrostatic-boundary-value.md)调和函数的唯一性定理（极值原理），$\Omega$ 内必处处有 $\Phi(x,y) \equiv \Phi_0$，于是 $\mathbf{E}_\perp \equiv 0$、$\mathbf{B}_\perp \equiv 0$，无非平凡解！

这一结论本质上是**拓扑的**：只有截面为**多连通**（至少包含两根彼此绝缘的导体，如**同轴电缆**或双线传输线），内外导体才能维持不同电势 $\Phi_1 \neq \Phi_2$，从而支持无截止频率的 TEM 模。

### 6.2 矩形波导的 TE/TM 模与截止频率

取矩形截面 $0 \le x \le a$、$0 \le y \le b$（设 $a \ge b$），用分离变量法求解二维 Helmholtz 方程：

- **$\mathrm{TM}_{mn}$ 模**（$B_z = 0$，$E_z = 0$ 于 $x = 0, a$ 及 $y = 0, b$）：

$$E_z(x,y) = E_0 \sin\!\left(\frac{m\pi x}{a}\right)\sin\!\left(\frac{n\pi y}{b}\right), \qquad m, n = 1, 2, 3, \dots$$

（$m = 0$ 或 $n = 0$ 会使 $E_z \equiv 0$，不存在 $\mathrm{TM}_{m0}$ 或 $\mathrm{TM}_{0n}$ 模）。

- **$\mathrm{TE}_{mn}$ 模**（$E_z = 0$，$\partial_x B_z = 0$ 于 $x = 0, a$，$\partial_y B_z = 0$ 于 $y = 0, b$）：

$$B_z(x,y) = B_0 \cos\!\left(\frac{m\pi x}{a}\right)\cos\!\left(\frac{n\pi y}{b}\right), \qquad m, n = 0, 1, 2, \dots,\ (m,n) \neq (0,0)$$

（$(0,0)$ 给出常场 $B_z = B_0$，其横向梯度为零，导致 $\mathbf{E}_\perp = \mathbf{B}_\perp = 0$ 且无电磁波传播）。

两类模式共享相同的横向本征值 $k_\perp^2 = \left(\frac{m\pi}{a}\right)^2 + \left(\frac{n\pi}{b}\right)^2$，从而给出**截止频率**（cutoff frequency）与导行色散关系：

$$\boxed{\omega_{mn} = c\pi\sqrt{\left(\frac{m}{a}\right)^2 + \left(\frac{n}{b}\right)^2}, \qquad k_z = \frac{1}{c}\sqrt{\omega^2 - \omega_{mn}^2}}$$

波导本质上是一个高通滤波器：

1. **截止区（$\omega \lt \omega_{mn}$）**：$k_z$ 变为纯虚数，电磁场沿管轴指数衰减，无法远距离传能（这就是微波炉门金属网孔径远小于波长却能挡住微波的原因）。
2. **传播区（$\omega \gt \omega_{mn}$）**：色散曲线 $\omega^2 = \omega_{mn}^2 + c^2 k_z^2$ 与自由等离子体甚至相对论有质量粒子（$E^2 = m^2 c^4 + p^2 c^2$）同形！相速度 $v_p = \omega/k_z = c/\sqrt{1 - \omega_{mn}^2/\omega^2} \gt c$，群速度 $v_g = \mathrm{d}\omega/\mathrm{d}k_z = c\sqrt{1 - \omega_{mn}^2/\omega^2} \lt c$，依然满足 $v_p v_g = c^2$。物理上可以把导行波想象成真空平面波在管壁间以锯齿折线不断全反射前进：波前沿管轴的交点滑行快于 $c$（相速度），而能量沿锯齿路径前进的轴向分量慢于 $c$（群速度）。
3. **主模（dominant mode）**：当 $a \gt b$ 时，截止频率最低的模式是 $\mathrm{TE}_{10}$，$\omega_{10} = \pi c/a$（对应截止波长 $\lambda_c = 2a$）。实际微波波导常把工作频率选在 $\omega_{10}$ 与次低模截止频率之间，实现无模间色散的单模传输。

## 小结

本章的核心脉络是从一条波动方程展开四层递进：

1. **真空自由场**：$(\nabla^2 - \frac{1}{c^2}\partial_t^2)\mathbf{E} = 0$ 确立光速 $c$ 与电磁波的横波本质（$\mathbf{B}_0 = \hat{\mathbf{k}}\times\mathbf{E}_0$、$\langle\mathbf{S}\rangle = \frac{c}{8\pi}\lvert\mathbf{E}_0\rvert^2\hat{\mathbf{k}}$、两支偏振/螺旋度与辐射压）。
2. **介质界面**：相位匹配给出反射定律与 Snell 定律，切向场连续给出 $s/p$-偏振 Fresnel 公式，进而导出 Brewster 起偏角（$\tan\theta_B = n_2/n_1$）与全反射倏逝波。
3. **损耗与色散**：欧姆电导把介电常数复化，导出良导体趋肤深度 $\delta = c/\sqrt{2\pi\mu\sigma\omega}$；Lorentz 振子模型把 $\varepsilon(\omega)$ 与微观共振联系起来，引出等离子体截止与波包群速度 $v_g = \mathrm{d}\omega/\mathrm{d}k$。
4. **受限空间**：理想导电波导把连续平面波量子化为离散的 TE/TM 导行模，单连通拓扑禁止 TEM 模，横向驻波给出截止频率 $\omega_{mn} = c\pi\sqrt{(m/a)^2+(n/b)^2}$。

**通向下游的接口**：真空光速 $c$ 不依赖参考系的“异常”直接引出[第 10 章](10-maxwell-vs-galileo.md)对 Galileo 相对性的终结；电磁波如何由加速电荷产生，留待第 14–15 章的推迟势与偶极辐射；而波导内腔的离散驻波模式与黑体辐射的紫外灾难，则是[量子力学书第 1 章](../../quantum-mechanics/docs/01-old-quantum-theory.md)与量子光学的起点。

## 自检问题

**1.** 一束光强为 $I = \langle S\rangle$ 的平面单色波从真空以入射角 $\theta$ 射向一块理想平面反射镜。求该光束施加在镜面上的平均辐射压 $P$（假设镜面完全反射，无需区分偏振）。

<details markdown="1">
<summary>点击显示答案</summary>

可从动量通量守恒直接给出严格推导。取镜面在 $z = 0$，法向指向镜内为 $+\hat{\mathbf{z}}$，入射波沿 $\hat{\mathbf{k}}_I = (\sin\theta, 0, \cos\theta)$，反射波沿 $\hat{\mathbf{k}}_R = (\sin\theta, 0, -\cos\theta)$，且两束波光强均为 $I$，平均动量密度分别为

$$\langle\mathbf{g}_I\rangle = \frac{I}{c^2}\hat{\mathbf{k}}_I, \qquad \langle\mathbf{g}_R\rangle = \frac{I}{c^2}\hat{\mathbf{k}}_R$$

考虑镜面上面积为 $\mathrm{d}A$ 的微元，在时间 $\mathrm{d}t$ 内入射到 $\mathrm{d}A$ 上的光柱体积为 $\mathrm{d}V = (c\,\mathrm{d}t)(\mathrm{d}A\cos\theta)$（因为波前与镜面夹角为 $\theta$，投影截面积缩小为 $\mathrm{d}A\cos\theta$）。该微元接收到的入射动量与放出的反射动量分别为

$$\mathrm{d}\mathbf{p}_I = \langle\mathbf{g}_I\rangle\,\mathrm{d}V = \frac{I}{c}\cos\theta\,\mathrm{d}A\,\mathrm{d}t\,\hat{\mathbf{k}}_I, \qquad \mathrm{d}\mathbf{p}_R = \langle\mathbf{g}_R\rangle\,\mathrm{d}V = \frac{I}{c}\cos\theta\,\mathrm{d}A\,\mathrm{d}t\,\hat{\mathbf{k}}_R$$

由动量守恒，传递给镜面的总动量为

$$\mathrm{d}\mathbf{p}_{\text{mirror}} = \mathrm{d}\mathbf{p}_I - \mathrm{d}\mathbf{p}_R = \frac{I}{c}\cos\theta\,\mathrm{d}A\,\mathrm{d}t\,(\hat{\mathbf{k}}_I - \hat{\mathbf{k}}_R) = \frac{2I}{c}\cos^2\theta\,\mathrm{d}A\,\mathrm{d}t\,\hat{\mathbf{z}}$$

注意切向分量严格相消（镜面不受切向剪力），法向单位面积单位时间传递的动量即辐射压：

$$P = \frac{\mathrm{d}p_{\text{mirror}, z}}{\mathrm{d}A\,\mathrm{d}t} = \frac{2I}{c}\cos^2\theta$$

一个 $\cos\theta$ 来自光束在镜面的投影截面积因子，另一个 $\cos\theta$ 来自法向动量分量本身。作为校验：正入射 $\theta = 0$ 时退化为 $P = 2I/c$；掠入射 $\theta \to \pi/2$ 时 $P \to 0$。若改用镜面 $z = 0^-$ 处的 Maxwell 应力张量分量 $-\langle T_{zz}\rangle = \frac{1}{8\pi}\langle B_\parallel^2 - E_\perp^2\rangle$（理想导体表面 $E_\parallel = B_z = 0$），代入 $s$-或 $p$-偏振的驻波总场同样可逐项验算得 $P = \frac{2I}{c}\cos^2\theta$。

</details>

**2.** 自然光（非偏振光，可视为等强度、非相干的 $s$-与 $p$-偏振叠加）从空气（$n_1 = 1$）以 Brewster 角 $\theta_B$ 射入非磁性玻璃（$n_2 = n$）。证明 $\theta_B + \theta_T = \pi/2$，用 $n$ 给出反射光的反射率 $R_s$ 与总反射率 $R_{\text{unpol}}$，并说明透射光的偏振状态。

<details markdown="1">
<summary>点击显示答案</summary>

由非磁性 $p$-偏振 Fresnel 反射系数 $r_p = \frac{n\cos\theta_I - \cos\theta_T}{n\cos\theta_I + \cos\theta_T} = 0$，得

$$n\cos\theta_B = \cos\theta_T$$

与 Snell 定律 $\sin\theta_B = n\sin\theta_T$ 两式相乘：

$$n\sin\theta_B\cos\theta_B = n\sin\theta_T\cos\theta_T \implies \sin(2\theta_B) = \sin(2\theta_T)$$

因为 $n \neq 1$ 故 $\theta_B \neq \theta_T$，又 $0 \lt \theta_B, \theta_T \lt \pi/2$，唯一解为 $2\theta_B + 2\theta_T = \pi$，即 $\theta_B + \theta_T = \pi/2$。

由此 $\sin\theta_T = \cos\theta_B$，代入 Snell 定律立得 $\tan\theta_B = n$，于是

$$\sin\theta_B = \frac{n}{\sqrt{1 + n^2}}, \qquad \cos\theta_B = \frac{1}{\sqrt{1 + n^2}}, \qquad \cos\theta_T = \sin\theta_B = \frac{n}{\sqrt{1 + n^2}}$$

代入 $s$-偏振反射系数：

$$r_s = \frac{\cos\theta_B - n\cos\theta_T}{\cos\theta_B + n\cos\theta_T} = \frac{\frac{1}{\sqrt{1+n^2}} - \frac{n^2}{\sqrt{1+n^2}}}{\frac{1}{\sqrt{1+n^2}} + \frac{n^2}{\sqrt{1+n^2}}} = \frac{1 - n^2}{1 + n^2}$$

因此 $s$-分量的反射率为

$$R_s = r_s^2 = \left(\frac{n^2 - 1}{n^2 + 1}\right)^2$$

对于入射总光强为 $I_0$ 的非偏振光，$s$-与 $p$-分量各占 $I_0/2$。反射光中 $p$-分量为零（$R_p = 0$），故反射光为 **$100\%$ 线偏振光**（纯 $s$-偏振），总反射率为

$$R_{\text{unpol}} = \frac{1}{2}(R_s + R_p) = \frac{1}{2}\left(\frac{n^2 - 1}{n^2 + 1}\right)^2$$

（对 $n = 1.5$ 的玻璃，$R_s = (5/13)^2 \approx 14.8\%$，$R_{\text{unpol}} \approx 7.4\%$）。透射光中 $p$-分量全部透射（$T_p = 1$，强度 $I_0/2$），$s$-分量大部分也透射（$T_s = 1 - R_s = \frac{4n^2}{(n^2+1)^2}$，强度 $\frac{2n^2}{(n^2+1)^2}I_0$），故透射光是富含 $p$-分量的**部分偏振光**，并非完全线偏振光（若想获得高偏振度透射光，需要叠放多块按 Brewster 角放置的玻璃片，即玻璃片堆起偏器）。

</details>

**3.** 考虑 $s$-偏振平面波在非磁性界面 $z = 0$ 处发生全内反射（$n_1 \gt n_2$，$\sin\theta_I \gt n_2/n_1$）。写出介质 2（$z \gt 0$）中倏逝波的复电场 $\mathbf{E}_T$ 与复磁场 $\mathbf{H}_T$，并直接计算时间平均 Poynting 矢量的两个分量 $\langle S_{Tz}\rangle$ 与 $\langle S_{Tx}\rangle$。

<details markdown="1">
<summary>点击显示答案</summary>

在介质 2（$\mu_2 = 1$）中，波矢为 $\mathbf{k}_T = (k_{Ix}, 0, i\kappa)$，其中 $k_{Ix} = \frac{n_1\omega}{c}\sin\theta_I$，$\kappa = \frac{\omega}{c}\sqrt{n_1^2\sin^2\theta_I - n_2^2} \gt 0$。对 $s$-偏振，复电场为

$$\mathbf{E}_T(\mathbf{r},t) = E_{0T}\,e^{-\kappa z}e^{i(k_{Ix}x - \omega t)}\hat{\mathbf{y}}$$

由 Faraday 定律 $\nabla \times \mathbf{E}_T = i\frac{\omega}{c}\mathbf{H}_T$（对 $\mathbf{E}_T$ 作用 $\nabla \to i\mathbf{k}_T = (ik_{Ix}, 0, -\kappa)$）：

$$\mathbf{H}_T = \frac{c}{\omega}\mathbf{k}_T \times \mathbf{E}_T = \frac{c}{\omega}\left(-i\kappa\hat{\mathbf{x}} + k_{Ix}\hat{\mathbf{z}}\right)E_{0T}\,e^{-\kappa z}e^{i(k_{Ix}x - \omega t)}$$

注意 $H_{Tx}$ 与 $E_{Ty}$ 之间存在因子 $-i$（相位差 $\pi/2$），而 $H_{Tz}$ 与 $E_{Ty}$ 同相。计算复 Poynting 矢量 $\mathbf{E}_T \times \mathbf{H}_T^*$：

$$\mathbf{E}_T \times \mathbf{H}_T^* = \frac{c}{\omega}\lvert E_{0T}\rvert^2 e^{-2\kappa z}\left[\hat{\mathbf{y}} \times \left(+i\kappa\hat{\mathbf{x}} + k_{Ix}\hat{\mathbf{z}}\right)\right] = \frac{c}{\omega}\lvert E_{0T}\rvert^2 e^{-2\kappa z}\left(k_{Ix}\hat{\mathbf{x}} - i\kappa\hat{\mathbf{z}}\right)$$

取实部并乘以 $\frac{c}{8\pi}$，即得时间平均能流的两个分量：

$$\langle S_{Tz} \rangle = \frac{c}{8\pi}\operatorname{Re}\!\left(-i\frac{c\kappa}{\omega}\lvert E_{0T}\rvert^2 e^{-2\kappa z}\right) = 0$$

$$\langle S_{Tx} \rangle = \frac{c^2 k_{Ix}}{8\pi\omega}\lvert E_{0T}\rvert^2 e^{-2\kappa z} = \frac{c n_1\sin\theta_I}{8\pi}\lvert E_{0T}\rvert^2 e^{-2\kappa z} \gt 0$$

物理意义十分清晰：由于 $E_{Ty}$ 与 $H_{Tx}$ 严格正交异相（相差 $90^\circ$），穿越界面的瞬时能流以 $2\omega$ 频率来回吞吐，时间平均净能流 $\langle S_{Tz}\rangle$ 严格为零；与此同时，存在沿界面表面流动的非零切向能流 $\langle S_{Tx}\rangle$（衰减深度为 $1/(2\kappa)$），这在有限宽度光束全反射时表现为反射光束相对几何光学反射点有一个微小侧移（Goos–Hänchen 位移）。

</details>

**4.** 平面单色波沿 $+\hat{\mathbf{z}}$ 进入非磁性良导体（$\mu = 1$，$4\pi\sigma \gg \varepsilon\omega$）。利用 $\tilde{k} \approx (1+i)/\delta$（其中 $\delta = c/\sqrt{2\pi\sigma\omega}$），证明：
(a) 导体内磁场 $\mathbf{B}$ 在相位上滞后电场 $\mathbf{E}$ 角度 $\pi/4$；
(b) 导体内时间平均磁能密度与电能密度之比为 $\langle u_B\rangle / \langle u_E\rangle = \frac{4\pi\sigma}{\varepsilon\omega} \gg 1$；
(c) 电磁波从真空正入射到该导体表面时，反射率满足 Hagen–Rubens 近似公式 $R \approx 1 - \frac{2\omega\delta}{c} = 1 - \sqrt{\frac{2\omega}{\pi\sigma}}$。

<details markdown="1">
<summary>点击显示答案</summary>

**(a)** 设导体内复电场 $\mathbf{E}(z,t) = E_0 e^{i(\tilde{k}z - \omega t)}\hat{\mathbf{x}}$。由 Faraday 定律 $\nabla\times\mathbf{E} = i\frac{\omega}{c}\mathbf{B}$ 得

$$\mathbf{B}(z,t) = \frac{c}{\omega}\tilde{k}(\hat{\mathbf{z}}\times\mathbf{E}) = \frac{c}{\omega}\frac{1 + i}{\delta}E_0 e^{i(\tilde{k}z - \omega t)}\hat{\mathbf{y}} = \frac{\sqrt{2}c}{\omega\delta}e^{i\pi/4}E_0 e^{-z/\delta}e^{i(z/\delta - \omega t)}\hat{\mathbf{y}}$$

取实部对比（设 $E_0 \gt 0$）：

$$E_x(z,t) = E_0 e^{-z/\delta}\cos\!\left(\frac{z}{\delta} - \omega t\right), \qquad B_y(z,t) = \frac{\sqrt{2}c}{\omega\delta}E_0 e^{-z/\delta}\cos\!\left(\frac{z}{\delta} - \omega t + \frac{\pi}{4}\right)$$

注意时间项符号为 $-\omega t$：在给定位置 $z$ 处，$E_x$ 在 $\omega t = z/\delta$ 达到峰值，而 $B_y$ 要等到更晚的时刻 $\omega t = z/\delta + \pi/4$ 才达到峰值，故 $\mathbf{B}$ 在时间相位上滞后 $\mathbf{E}$ 角度 $\pi/4$。

**(b)** 由上式知复振幅模平方之比为

$$\frac{\lvert B_0\rvert^2}{\lvert E_0\rvert^2} = \frac{c^2}{\omega^2}\lvert\tilde{k}\rvert^2 = \frac{2c^2}{\omega^2\delta^2} = \frac{2c^2}{\omega^2}\cdot\frac{2\pi\sigma\omega}{c^2} = \frac{4\pi\sigma}{\omega}$$

导体内时间平均电能密度为 $\langle u_E\rangle = \frac{\varepsilon}{16\pi}\lvert E_0\rvert^2 e^{-2z/\delta}$，磁能密度为 $\langle u_B\rangle = \frac{1}{16\pi}\lvert B_0\rvert^2 e^{-2z/\delta}$，故两者之比为

$$\frac{\langle u_B\rangle}{\langle u_E\rangle} = \frac{\lvert B_0\rvert^2}{\varepsilon\lvert E_0\rvert^2} = \frac{4\pi\sigma}{\varepsilon\omega} \gg 1$$

良导体内部电场被自由电子迅速屏蔽而大幅削弱，场能几乎全部储存为磁能。

**(c)** 正入射时将介质 2 的折射率替换为复折射率 $\tilde{n} = \frac{c}{\omega}\tilde{k} = \alpha(1 + i)$，其中 $\alpha \equiv \frac{c}{\omega\delta} = \sqrt{\frac{2\pi\sigma}{\omega}} \gg 1$。代入正入射 Fresnel 公式 $r = \frac{1 - \tilde{n}}{1 + \tilde{n}}$：

$$R = \lvert r\rvert^2 = \left\lvert\frac{(1 - \alpha) - i\alpha}{(1 + \alpha) + i\alpha}\right\rvert^2 = \frac{(1 - \alpha)^2 + \alpha^2}{(1 + \alpha)^2 + \alpha^2} = \frac{2\alpha^2 - 2\alpha + 1}{2\alpha^2 + 2\alpha + 1}$$

分子分母同除 $2\alpha^2$ 并对小量 $1/\alpha \ll 1$ 展开至一阶：

$$R = \frac{1 - \frac{1}{\alpha} + \frac{1}{2\alpha^2}}{1 + \frac{1}{\alpha} + \frac{1}{2\alpha^2}} = 1 - \frac{2}{\alpha} + \mathcal{O}(\alpha^{-2}) \approx 1 - \frac{2\omega\delta}{c} = 1 - \sqrt{\frac{2\omega}{\pi\sigma}}$$

这就是红外波段著名的 Hagen–Rubens 反射率公式：电导率越大、频率越低，金属表面越接近完美反射镜，吸收率 $1 - R \approx \sqrt{2\omega/(\pi\sigma)}$ 越小。

</details>

**5.** 考虑截面宽 $a$、高 $b$ 且满足 $a = 2b$ 的理想导电空心矩形波导。
(a) 确定仅允许主模 $\mathrm{TE}_{10}$ 传播的单模工作频率区间；
(b) 由横向场公式写出 $\mathrm{TE}_{10}$ 模全部非零场分量 $(B_z, B_x, E_y)$ 的显式表达式；
(c) 计算该模式的时间平均传输功率 $\langle P\rangle = \iint \langle S_z\rangle\,\mathrm{d}x\,\mathrm{d}y$ 与单位长度时间平均总能量 $\langle U_{\text{line}}\rangle$，直接验证能流传输速度 $\langle P\rangle / \langle U_{\text{line}}\rangle$ 严格等于群速度 $v_g = \mathrm{d}\omega/\mathrm{d}k_z$。

<details markdown="1">
<summary>点击显示答案</summary>

**(a)** 当 $a = 2b$ 时，截止频率公式化为

$$\omega_{mn} = \frac{\pi c}{a}\sqrt{m^2 + 4n^2}$$

从小到大排列低阶模式：
- $\mathrm{TE}_{10}$：$\omega_{10} = \frac{\pi c}{a}$（主模）；
- $\mathrm{TE}_{20}$ 与 $\mathrm{TE}_{01}$：$\omega_{20} = \omega_{01} = \frac{2\pi c}{a}$（简并的次低模）；
- $\mathrm{TE}_{11}$ 与 $\mathrm{TM}_{11}$：$\omega_{11} = \frac{\sqrt{5}\pi c}{a}$。

因此单模工作区间为 $\frac{\pi c}{a} \lt \omega \lt \frac{2\pi c}{a}$（整整一个倍频程，这正是标准矩形波导多采用宽高比 $a \approx 2b$ 的工程原因）。

**(b)** 对 $\mathrm{TE}_{10}$ 模（$m = 1, n = 0$），$E_z = 0$，$k_\perp = \frac{\pi}{a}$，且省略公共传播因子 $e^{i(k_z z - \omega t)}$ 时：

$$B_z(x,y) = B_0 \cos\!\left(\frac{\pi x}{a}\right)$$

其横向梯度为 $\nabla_\perp B_z = -\frac{\pi}{a}B_0\sin\!\left(\frac{\pi x}{a}\right)\hat{\mathbf{x}}$，从而 $\hat{\mathbf{z}}\times\nabla_\perp B_z = -\frac{\pi}{a}B_0\sin\!\left(\frac{\pi x}{a}\right)\hat{\mathbf{y}}$。代入第 6.1 节的横向场公式（$k_\perp^2 = \pi^2/a^2$）：

$$E_y(x,y) = \frac{i}{k_\perp^2}\left(-\frac{\omega}{c}\right)\left(-\frac{\pi}{a}B_0\sin\frac{\pi x}{a}\right) = i\frac{\omega a}{\pi c}B_0\sin\!\left(\frac{\pi x}{a}\right)$$

$$B_x(x,y) = \frac{i}{k_\perp^2}k_z\left(-\frac{\pi}{a}B_0\sin\frac{\pi x}{a}\right) = -i\frac{k_z a}{\pi}B_0\sin\!\left(\frac{\pi x}{a}\right)$$

其余分量 $E_x = E_z = B_y = 0$。可直接检验：$E_y$ 在 $x = 0, a$ 为零（满足 $\mathbf{E}_\parallel = 0$），$B_x$ 在 $x = 0, a$ 为零（满足 $B_\perp = 0$）。

**(c)** 时间平均轴向能流密度为

$$\langle S_z\rangle = \frac{c}{8\pi}\operatorname{Re}\!\left(E_x B_y^* - E_y B_x^*\right) = \frac{c}{8\pi}\operatorname{Re}\!\left[-i\frac{\omega a}{\pi c}B_0\cdot\left(+i\frac{k_z a}{\pi}B_0^*\right)\right]\sin^2\!\left(\frac{\pi x}{a}\right) = \frac{\omega k_z a^2}{8\pi^3}\lvert B_0\rvert^2\sin^2\!\left(\frac{\pi x}{a}\right)$$

在截面上积分（利用 $\int_0^a \sin^2(\pi x/a)\,\mathrm{d}x = \int_0^a \cos^2(\pi x/a)\,\mathrm{d}x = a/2$）：

$$\langle P\rangle = \int_0^a\mathrm{d}x\int_0^b\mathrm{d}y\,\langle S_z\rangle = \frac{\omega k_z a^3 b}{16\pi^3}\lvert B_0\rvert^2$$

再求单位长度时间平均总能量 $\langle U_{\text{line}}\rangle = \iint \frac{1}{16\pi}\left(\lvert E_y\rvert^2 + \lvert B_x\rvert^2 + \lvert B_z\rvert^2\right)\mathrm{d}x\,\mathrm{d}y$：

$$\langle U_{\text{line}}\rangle = \frac{1}{16\pi}\cdot\frac{ab}{2}\lvert B_0\rvert^2\left(\frac{\omega^2 a^2}{\pi^2 c^2} + \frac{k_z^2 a^2}{\pi^2} + 1\right)$$

由色散关系 $k_z^2 + \frac{\pi^2}{a^2} = \frac{\omega^2}{c^2}$，括号内磁能项 $\frac{k_z^2 a^2}{\pi^2} + 1 = \frac{\omega^2 a^2}{\pi^2 c^2}$，恰好与电能项相等（时间平均电磁能均分），因此

$$\langle U_{\text{line}}\rangle = \frac{\omega^2 a^3 b}{16\pi^3 c^2}\lvert B_0\rvert^2$$

两式相除即得能量传输速度：

$$\frac{\langle P\rangle}{\langle U_{\text{line}}\rangle} = \frac{c^2 k_z}{\omega}$$

另一方面，对 $\omega^2 = \omega_{10}^2 + c^2 k_z^2$ 两边对 $k_z$ 求导得 $2\omega\frac{\mathrm{d}\omega}{\mathrm{d}k_z} = 2c^2 k_z$，即 $v_g = \frac{c^2 k_z}{\omega} = \frac{\langle P\rangle}{\langle U_{\text{line}}\rangle}$。证毕。

</details>

## 参考

- D. J. Griffiths, *Introduction to Electrodynamics* (4th ed.), Chapter 9（电磁波、界面反射折射、导体吸收、色散与波导的清晰入门，SI 制）。
- J. D. Jackson, *Classical Electrodynamics* (3rd ed.), Chapter 7（平面电磁波、Fresnel 公式、色散、Kramers–Kronig 关系）与 Chapter 8（波导与谐振腔的严格处理，高斯制与 SI 制并行）。
- L. D. Landau & E. M. Lifshitz, *The Classical Theory of Fields* (Vol. 2), §§46–48（真空平面波与偏振）；*Electrodynamics of Continuous Media* (Vol. 8), §§58–59, 82–87（趋肤效应、色散与金属光学，高斯制）。
- 本仓库衔接：[第 6 章：电磁感应与位移电流](06-induction-displacement-current.md) · [第 7 章：场的守恒律](07-conservation-laws-fields.md) · [第 10 章：Maxwell 理论与 Galileo 相对性的冲突](10-maxwell-vs-galileo.md) · [第 16 章：单位制对照](16-units-conversion-appendix.md) · [量子力学第 1 章：旧量子论](../../quantum-mechanics/docs/01-old-quantum-theory.md)。
