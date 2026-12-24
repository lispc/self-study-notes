# 多极展开与电介质：从远场近似到束缚电荷

> **路线图位置**：第 1 部分（静电与静磁）· 第 3 章
> **前置知识**：第 1–2 章（[库仑定律与电场](01-coulomb-law-electric-field.md)、[静电边值问题](02-electrostatic-boundary-value.md)）
> **学习目标**：掌握局域电荷分布的笛卡尔多极展开与原点平移性质；理解理想电偶极子场中奇异 $\delta$ 项的物理与数学根源；建立宏观极化强度 $\mathbf{P}$、束缚电荷、电位移矢量 $\mathbf{D}$ 与介质边值条件的完整框架；掌握线性电介质静电能及 Clausius–Mossotti 微观-宏观桥梁。

---

**单位约定**：本书采用**高斯制**（无 $4\pi\varepsilon_0$ 形式），SI 对照见附录[第 16 章](16-units-conversion-appendix.md)。

## 1. 一句话总结

**多极展开把任意复杂电荷分布的远场按 $1/r^{l+1}$ 逐级压缩为单极、偶极、四极等不变量，而电介质理论则是这一思想的宏观逆用——把海量微观诱导偶极子粗粒化为极化场 $\mathbf{P}$，用束缚电荷和电位移矢量 $\mathbf{D}$ 把原子尺度的复杂性封存进介电常数 $\varepsilon$ 中。**

## 2. 局域电荷分布的多极展开

设电荷密度 $\rho(\mathbf{r}')$ 局域在原点附近半径为 $d$ 的有限区域内（$r' \le d$）。在远离源区的场点 $\mathbf{r}$（$r \gt d$），静电势由库仑积分给出：

$$\phi(\mathbf{r}) = \int \frac{\rho(\mathbf{r}')}{|\mathbf{r} - \mathbf{r}'|}\,\mathrm{d}^3r'.$$

当 $r \gg d$ 时，细节结构被距离“模糊”掉，我们自然希望按小参数 $r'/r$ 展开 $1/|\mathbf{r} - \mathbf{r}'|$。

### 2.1 笛卡尔展开：单极、偶极与四极

将 $f(\mathbf{r} - \mathbf{r}') = 1/|\mathbf{r} - \mathbf{r}'|$ 在 $\mathbf{r}' = \mathbf{0}$ 处作泰勒展开（采用爱因斯坦求和约定，下标 $i,j \in \{1,2,3\}$）：

$$\frac{1}{|\mathbf{r} - \mathbf{r}'|} = \frac{1}{r} - x'_i \partial_i \!\left(\frac{1}{r}\right) + \frac{1}{2} x'_i x'_j \partial_i \partial_j \!\left(\frac{1}{r}\right) + \mathcal{O}\!\left(\frac{r'^3}{r^4}\right).$$

在 $r \gt 0$ 处直接求导：

$$\partial_i \!\left(\frac{1}{r}\right) = -\frac{x_i}{r^3}, \qquad \partial_i \partial_j \!\left(\frac{1}{r}\right) = \frac{3x_i x_j - r^2 \delta_{ij}}{r^5}.$$

注意二阶导张量 $\partial_i\partial_j(1/r)$ 的迹为 $\nabla^2(1/r) = 0$（$r \gt 0$），即它是**无迹**的。利用这一性质，在二阶项里可改写：

$$x'_i x'_j (3x_i x_j - r^2 \delta_{ij}) = 3(\mathbf{r}'\cdot\mathbf{r})^2 - r'^2 r^2 = (3x'_i x'_j - r'^2 \delta_{ij}) x_i x_j.$$

代回库仑积分，即得静电势的笛卡尔多极展开：

$$\boxed{\phi(\mathbf{r}) = \frac{Q}{r} + \frac{\mathbf{p}\cdot\hat{\mathbf{r}}}{r^2} + \frac{1}{2 r^3} \sum_{i,j} Q_{ij}\,\hat{r}_i \hat{r}_j + \mathcal{O}\!\left(\frac{1}{r^4}\right)}$$

其中各级多极矩定义为：

- **电单极矩（总电荷）**：$Q = \int \rho(\mathbf{r}')\,\mathrm{d}^3r'$，按 $1/r$ 衰减；
- **电偶极矩**：$\mathbf{p} = \int \mathbf{r}' \rho(\mathbf{r}')\,\mathrm{d}^3r'$，按 $1/r^2$ 衰减；
- **无迹电四极张量**：$Q_{ij} = \int (3x'_i x'_j - r'^2 \delta_{ij})\rho(\mathbf{r}')\,\mathrm{d}^3r'$，按 $1/r^3$ 衰减。

若用球坐标下的勒让德多项式展开 $\frac{1}{|\mathbf{r}-\mathbf{r}'|} = \sum_{l=0}^{\infty} \frac{r'^l}{r^{l+1}} P_l(\hat{\mathbf{r}}\cdot\hat{\mathbf{r}}')$，上述三项恰好对应 $l=0, 1, 2$ 的贡献。$Q_{ij}$ 是实对称张量（$Q_{ij}=Q_{ji}$）且无迹（$\sum_i Q_{ii} = 0$），因此 $3\times 3$ 矩阵的 9 个分量经对称性（$-3$）和无迹性（$-1$）约束后，恰好剩下 $5 = 2\times 2 + 1$ 个独立分量，与球谐函数 $Y_{2m}$ 的维度完全吻合。

### 2.2 坐标原点平移下的不变性

多极矩定义中显含源点坐标 $\mathbf{r}'$，因此一般依赖于原点选取。将坐标原点平移 $\mathbf{a}$，新坐标为 $\tilde{\mathbf{r}}' = \mathbf{r}' - \mathbf{a}$，直接代入定义可得：

$$\begin{aligned}
\tilde{Q} &= Q, \\
\tilde{\mathbf{p}} &= \mathbf{p} - Q\mathbf{a}, \\
\tilde{Q}_{ij} &= Q_{ij} - 3(a_i p_j + a_j p_i) + 2(\mathbf{a}\cdot\mathbf{p})\delta_{ij} + Q(3a_i a_j - a^2\delta_{ij}).
\end{aligned}$$

由此可见：若 $Q = 0$，则 $\tilde{\mathbf{p}} = \mathbf{p}$ 与原点无关；若 $Q = 0$ 且 $\mathbf{p} = \mathbf{0}$，则 $\tilde{Q}_{ij} = Q_{ij}$ 与原点无关。更一般地，有一条普适定理：**电荷分布的最低阶非零多极矩与坐标原点的选取无关**。

其物理根源极为简洁：原点平移 $\mathbf{a}$ 等价于将场点替换为 $\tilde{\mathbf{r}} = \mathbf{r} - \mathbf{a}$。若势函数的首项是 $l$ 阶多极势 $\phi^{(l)}(\mathbf{r}) \propto r^{-(l+1)}$，则在远场展开中有

$$\frac{1}{|\mathbf{r} - \mathbf{a}|^{l+1}} = \frac{1}{r^{l+1}} + \mathcal{O}\!\left(\frac{a}{r^{l+2}}\right),$$

坐标平移只产生高一阶（$l+1$ 阶及更高阶）的修正，绝不改变最低阶 $1/r^{l+1}$ 项的系数。

## 3. 理想电偶极子的场与受力

将一对等量异号电荷 $\pm q$ 置于 $\pm \mathbf{d}/2$，取极限 $d \to 0, q \to \infty$ 并保持 $\mathbf{p} = q\mathbf{d}$ 有限，就得到**理想点电偶极子**，其电荷密度为分布 $\rho_{\text{dip}}(\mathbf{r}) = -\mathbf{p}\cdot\nabla\delta^3(\mathbf{r})$，电势为 $\phi(\mathbf{r}) = \frac{\mathbf{p}\cdot\hat{\mathbf{r}}}{r^2} = -\mathbf{p}\cdot\nabla(1/r)$。

### 3.1 偶极子电场与原点奇异 $\delta$ 项

在 $r \gt 0$ 处取负梯度 $\mathbf{E} = -\nabla\phi$，得常规偶极场：

$$\mathbf{E}_{\text{reg}}(\mathbf{r}) = \frac{3(\mathbf{p}\cdot\hat{\mathbf{r}})\hat{\mathbf{r}} - \mathbf{p}}{r^3} \qquad (r \gt 0).$$

然而，如果只保留 $\mathbf{E}_{\text{reg}}$，在原点 $\mathbf{r} = \mathbf{0}$ 处会丢失关键的物理信息。考虑任意有限尺度电荷分布，设其完全包含在半径为 $R$ 的球 $B_R$ 内部。计算电场在球内的体积分：

$$\int_{B_R} \mathbf{E}(\mathbf{r})\,\mathrm{d}^3r = -\int_{B_R} \nabla\phi\,\mathrm{d}^3r = -\oint_{r=R} \phi(\mathbf{r})\,\hat{\mathbf{r}}\,R^2\,\mathrm{d}\Omega.$$

在球面 $r = R$ 上所有源均在内部，故 $\phi(\mathbf{r})$ 的多极展开严格收敛。由于被积因子 $\hat{r}_i$ 是纯 $l = 1$ 球谐函数，由球谐函数的正交性，只有 $l = 1$ 的偶极项 $\phi^{(1)} = \mathbf{p}\cdot\hat{\mathbf{r}}/R^2$ 能在立体角积分中存活：

$$\int_{B_R} E_i(\mathbf{r})\,\mathrm{d}^3r = -p_j \oint \hat{r}_i \hat{r}_j\,\mathrm{d}\Omega = -p_j \left(\frac{4\pi}{3}\delta_{ij}\right) = -\frac{4\pi}{3} p_i.$$

这里用到了旋转对称性 $\oint \hat{r}_i \hat{r}_j\,\mathrm{d}\Omega = C\delta_{ij}$，取迹得 $4\pi = 3C \implies C = 4\pi/3$。于是得到与半径 $R$、电荷分布细节均无关的精确恒等式：

$$\int_{B_R} \mathbf{E}(\mathbf{r})\,\mathrm{d}^3r = -\frac{4\pi}{3}\mathbf{p}.$$

反观常规偶极场 $\mathbf{E}_{\text{reg}}$，它在任意球壳 $\epsilon \lt r \lt R$ 上的角度积分为

$$\oint (3\hat{r}_i \hat{r}_j - \delta_{ij})\,\mathrm{d}\Omega = 3\left(\frac{4\pi}{3}\delta_{ij}\right) - 4\pi\delta_{ij} = 0,$$

说明 $\mathbf{E}_{\text{reg}}$ 对球体积分毫无贡献！为了在点偶极极限下保持上述体积分定理以及分布恒等式 $\nabla^2(1/r) = -4\pi\delta^3(\mathbf{r})$ 成立，理想电偶极子的完整电场必须补上原点的接触项：

$$\boxed{\mathbf{E}(\mathbf{r}) = \frac{3(\mathbf{p}\cdot\hat{\mathbf{r}})\hat{\mathbf{r}} - \mathbf{p}}{r^3} - \frac{4\pi}{3}\mathbf{p}\,\delta^3(\mathbf{r})}$$

验证：等价地写为 $E_i = p_j \partial_i \partial_j(1/r)$，取散度即 $\partial_i E_i = p_j \partial_j \nabla^2(1/r) = -4\pi \mathbf{p}\cdot\nabla\delta^3(\mathbf{r}) = 4\pi\rho_{\text{dip}}$，与 Gauss 定理完全自洽。物理上，这一负号 $\delta$ 项正是物理偶极子内部从 $+q$ 指向 $-q$（与 $\mathbf{p}$ 反向）的强电场在缩为一点后凝聚出的“指纹”。

### 3.2 外场中的力、力矩与势能

将局域电中性分布（$Q = 0$，偶极矩 $\mathbf{p}$）置于缓变外电场 $\mathbf{E}_{\text{ext}}(\mathbf{r}) = -\nabla\phi_{\text{ext}}(\mathbf{r})$ 中，在原点附近一阶展开外场：

- **净受力**：

$$\mathbf{F} = \int \rho(\mathbf{r}')\left[\mathbf{E}_{\text{ext}}(\mathbf{0}) + (\mathbf{r}'\cdot\nabla)\mathbf{E}_{\text{ext}}(\mathbf{0})\right]\mathrm{d}^3r' = (\mathbf{p}\cdot\nabla)\mathbf{E}_{\text{ext}}.$$

均匀外场中 $\mathbf{F} = \mathbf{0}$；只有非均匀外场才能对偶极子施加净力。因静电场满足 $\nabla\times\mathbf{E}_{\text{ext}} = \mathbf{0}$，恒有 $(\mathbf{p}\cdot\nabla)\mathbf{E}_{\text{ext}} = \nabla(\mathbf{p}\cdot\mathbf{E}_{\text{ext}})$。

- **力矩**：以偶极子位置为参考点，主项由外场零阶项给出：

$$\boldsymbol{\tau} = \int \mathbf{r}' \times \left[\rho(\mathbf{r}')\mathbf{E}_{\text{ext}}(\mathbf{0})\right]\mathrm{d}^3r' = \mathbf{p} \times \mathbf{E}_{\text{ext}}.$$

- **静电势能**：对固定（刚性）电偶极子，

$$U = \int \rho(\mathbf{r}')\left[\phi_{\text{ext}}(\mathbf{0}) + \mathbf{r}'\cdot\nabla\phi_{\text{ext}}(\mathbf{0})\right]\mathrm{d}^3r' = -\mathbf{p}\cdot\mathbf{E}_{\text{ext}}.$$

检验一致性：$-\nabla U = \nabla(\mathbf{p}\cdot\mathbf{E}_{\text{ext}}) = \mathbf{F}$；在无穷小转动 $\delta\boldsymbol{\theta}$ 下 $\delta\mathbf{p} = \delta\boldsymbol{\theta}\times\mathbf{p}$，故 $\delta U = -\delta\mathbf{p}\cdot\mathbf{E}_{\text{ext}} = -(\mathbf{p}\times\mathbf{E}_{\text{ext}})\cdot\delta\boldsymbol{\theta} = -\boldsymbol{\tau}\cdot\delta\boldsymbol{\theta}$。需注意：若偶极矩不是刚性固定的，而是由外场线性诱导的 $\mathbf{p} = \alpha\mathbf{E}_{\text{ext}}$，则建立偶极矩还需克服分子内部回复力做功 $+\frac{1}{2}\alpha E_{\text{ext}}^2$，总有效势能为 $U_{\text{ind}} = -\frac{1}{2}\mathbf{p}\cdot\mathbf{E}_{\text{ext}}$。

## 4. 电介质的宏观描述：极化与束缚电荷

电介质内部不存在可宏观长程移动的自由载流子，但在外电场作用下，原子核与电子云发生微小相对位移（诱导偶极），或固有极性分子发生取向排列（取向极化）。宏观电动力学不对每个电子逐一求解，而是对满足 $a_{\text{atom}} \ll \Delta L \ll L_{\text{macro}}$ 的介观体元作空间平均，定义**极化强度** $\mathbf{P}(\mathbf{r})$ 为单位体积内的电偶极矩：

$$\mathrm{d}\mathbf{p} = \mathbf{P}(\mathbf{r}')\,\mathrm{d}^3r'.$$

一块占据区域 $V$、边界为 $\partial V$ 的极化电介质，在场点 $\mathbf{r}$ 处产生的宏观静电势是所有体元偶极势的叠加：

$$\phi(\mathbf{r}) = \int_V \frac{\mathbf{P}(\mathbf{r}')\cdot(\mathbf{r} - \mathbf{r}')}{|\mathbf{r} - \mathbf{r}'|^3}\,\mathrm{d}^3r' = \int_V \mathbf{P}(\mathbf{r}')\cdot \nabla'\!\left(\frac{1}{|\mathbf{r} - \mathbf{r}'|}\right)\mathrm{d}^3r',$$

其中 $\nabla'$ 对源坐标 $\mathbf{r}'$ 求导，且 $\nabla'\!\left(\frac{1}{|\mathbf{r}-\mathbf{r}'|}\right) = +\frac{\mathbf{r}-\mathbf{r}'}{|\mathbf{r}-\mathbf{r}'|^3}$。利用恒等式 $\nabla'\cdot\left(\frac{\mathbf{P}}{|\mathbf{r}-\mathbf{r}'|}\right) = \frac{\nabla'\cdot\mathbf{P}}{|\mathbf{r}-\mathbf{r}'|} + \mathbf{P}\cdot\nabla'\!\left(\frac{1}{|\mathbf{r}-\mathbf{r}'|}\right)$ 作分部积分，并施用散度定理：

$$\phi(\mathbf{r}) = \oint_{\partial V} \frac{\mathbf{P}(\mathbf{r}')\cdot\hat{\mathbf{n}}'}{|\mathbf{r} - \mathbf{r}'|}\,\mathrm{d}S' + \int_V \frac{-\nabla'\cdot\mathbf{P}(\mathbf{r}')}{|\mathbf{r} - \mathbf{r}'|}\,\mathrm{d}^3r'.$$

上式在数学形式上与普通电荷分布的库仑势完全一致！因此极化电介质产生的宏观电场，严格等效于如下**束缚体电荷密度** $\rho_b$ 与**束缚面电荷密度** $\sigma_b$ 在真空中产生的电场：

$$\boxed{\rho_b = -\nabla\cdot\mathbf{P}, \qquad \sigma_b = \mathbf{P}\cdot\hat{\mathbf{n}}}$$

其中 $\hat{\mathbf{n}}$ 为介质表面的外法向单位矢量。由散度定理立得总束缚电荷守恒：

$$Q_b = \int_V \rho_b\,\mathrm{d}^3r + \oint_{\partial V} \sigma_b\,\mathrm{d}S = -\int_V \nabla\cdot\mathbf{P}\,\mathrm{d}^3r + \oint_{\partial V} \mathbf{P}\cdot\hat{\mathbf{n}}\,\mathrm{d}S = 0.$$

几何直觉极其清晰：当极化不均匀时，相邻偶极子头尾相接无法完全抵消，导致体净电荷 $-\nabla\cdot\mathbf{P}$ 积累；而在介质边界上，末端偶极子的电荷无处抵消，便露出面电荷 $\mathbf{P}\cdot\hat{\mathbf{n}}$。即使场点 $\mathbf{r}$ 位于介质内部，挖去围绕 $\mathbf{r}$ 的无穷小球体并结合第 3.1 节的球体积分定理，亦可验证由上述 $\rho_b, \sigma_b$ 算出的 $-\nabla\phi$ 精确等于微观电场的宏观空间平均值。

## 5. 电位移矢量、边值条件与介质球

### 5.1 电位移矢量 $\mathbf{D}$ 与介质中的 Gauss 定理

将宏观总电荷分为人为可控的**自由电荷** $\rho_f$ 与介质响应产生的**束缚电荷** $\rho_b$，即 $\rho = \rho_f + \rho_b = \rho_f - \nabla\cdot\mathbf{P}$。代入真空 Gauss 定理 $\nabla\cdot\mathbf{E} = 4\pi\rho$，移项整理得：

$$\nabla\cdot(\mathbf{E} + 4\pi\mathbf{P}) = 4\pi\rho_f.$$

定义**电位移矢量**（高斯制下 $\mathbf{D}$、$\mathbf{E}$、$\mathbf{P}$ 具有完全相同的量纲）：

$$\boxed{\mathbf{D} \equiv \mathbf{E} + 4\pi\mathbf{P}, \qquad \nabla\cdot\mathbf{D} = 4\pi\rho_f, \qquad \nabla\times\mathbf{E} = \mathbf{0}}$$

务必警惕一个经典误区：虽然 $\nabla\cdot\mathbf{D} = 4\pi\rho_f$ 的源只有自由电荷，但 $\mathbf{D}$ **一般不能**只用 $\rho_f$ 套库仑定律求得！根据 Helmholtz 定理，矢量场由散度与旋度共同决定，而 $\nabla\times\mathbf{D} = 4\pi\nabla\times\mathbf{P}$ 通常不为零（例如在两种介质交界面处极化发生跳变）。只有在高度对称（球对称、柱对称、平面对称）从而保证 $\nabla\times\mathbf{P} = \mathbf{0}$ 的情形下，才可直接用 Gauss 积分定律 $\oint \mathbf{D}\cdot\mathrm{d}\mathbf{S} = 4\pi Q_f$ 一步求出 $\mathbf{D}$。

### 5.2 线性各向同性介质与边值条件

对大多数非铁电、场强不太大的各向同性电介质，极化强度与宏观电场成正比（本构关系）：

$$\mathbf{P} = \chi_e \mathbf{E}, \qquad \mathbf{D} = (1 + 4\pi\chi_e)\mathbf{E} = \varepsilon \mathbf{E},$$

其中电极化率 $\chi_e$ 与介电常数 $\varepsilon = 1 + 4\pi\chi_e$ 在高斯制下均为无量纲量（$\varepsilon$ 数值上等于 SI 制中的相对介电常数 $\varepsilon_r$）。在均匀线性电介质内部，有

$$\rho_b = -\nabla\cdot\mathbf{P} = -\chi_e \nabla\cdot\mathbf{E} = -\frac{4\pi\chi_e}{\varepsilon}\rho_f = -\left(1 - \frac{1}{\varepsilon}\right)\rho_f,$$

于是总电荷 $\rho = \rho_f + \rho_b = \rho_f/\varepsilon$——介质的极化将自由电荷屏蔽为原来的 $1/\varepsilon$。特别地，若均匀线性介质内部无自由电荷（$\rho_f = 0$），则必然 $\rho_b = 0$，所有束缚电荷只能分布在介质表面，且内部电势满足 Laplace 方程 $\nabla^2\phi = 0$。

对两种介质 1、2 的交界面（单位法向 $\hat{\mathbf{n}}$ 由 1 指向 2，界面自由面电荷密度为 $\sigma_f$），分别对 $\nabla\cdot\mathbf{D} = 4\pi\rho_f$ 施用扁平高斯盒、对 $\nabla\times\mathbf{E} = \mathbf{0}$ 施用窄长 Stokes 回路，得静电边值条件：

| 物理量 | 界面连接条件（$\hat{\mathbf{n}}$ 从 1 指向 2） | 无自由面电荷（$\sigma_f = 0$）时的线性介质形式 |
| :--- | :--- | :--- |
| 电位移法向分量 | $(\mathbf{D}_2 - \mathbf{D}_1)\cdot\hat{\mathbf{n}} = 4\pi\sigma_f$ | $\varepsilon_2 \dfrac{\partial\phi_2}{\partial n} = \varepsilon_1 \dfrac{\partial\phi_1}{\partial n}$ |
| 电场切向分量 | $\hat{\mathbf{n}} \times (\mathbf{E}_2 - \mathbf{E}_1) = \mathbf{0}$ | $\mathbf{E}_{2\parallel} = \mathbf{E}_{1\parallel}$ |
| 静电势 | $\phi_2 = \phi_1$ | $\phi_2 = \phi_1$ |

### 5.3 经典例题：均匀外场中的介质球

设半径为 $a$、介电常数为 $\varepsilon$ 的均匀线性介质球置于真空中的均匀外场 $\mathbf{E}_0 = E_0 \hat{\mathbf{z}}$ 中，全空间无自由电荷（$\rho_f = 0, \sigma_f = 0$）。球内外电势均满足 Laplace 方程 $\nabla^2\phi = 0$，且具有轴对称性，边界条件为：

1. $r \to \infty$ 时 $\phi_{\text{out}} \to -E_0 r \cos\theta$；
2. $r = 0$ 处 $\phi_{\text{in}}$ 有限；
3. $r = a$ 处 $\phi_{\text{in}} = \phi_{\text{out}}$ 且 $\varepsilon \frac{\partial\phi_{\text{in}}}{\partial r} = \frac{\partial\phi_{\text{out}}}{\partial r}$。

由[第 2 章](02-electrostatic-boundary-value.md)的分离变量法与唯一性定理，试探只含 $P_1(\cos\theta) = \cos\theta$ 的解：

$$\phi_{\text{in}}(r,\theta) = A r \cos\theta, \qquad \phi_{\text{out}}(r,\theta) = -E_0 r \cos\theta + \frac{B}{r^2}\cos\theta.$$

代入 $r = a$ 的两条界面条件：

$$A = -E_0 + \frac{B}{a^3}, \qquad \varepsilon A = -E_0 - \frac{2B}{a^3}.$$

消去 $B$ 得 $(\varepsilon + 2)A = -3E_0$，从而解出：

$$A = -\frac{3}{\varepsilon + 2}E_0, \qquad B = \frac{\varepsilon - 1}{\varepsilon + 2}a^3 E_0.$$

这一解析解揭示了三条深刻物理结论：

1. **球内电场严格均匀且被削弱**：

$$\boxed{\mathbf{E}_{\text{in}} = \frac{3}{\varepsilon + 2}\mathbf{E}_0}$$

2. **极化强度亦均匀，外部诱导场是纯点偶极场**：球内 $\mathbf{P} = \frac{\varepsilon - 1}{4\pi}\mathbf{E}_{\text{in}} = \frac{3}{4\pi}\frac{\varepsilon - 1}{\varepsilon + 2}\mathbf{E}_0$，总偶极矩 $\mathbf{p} = \frac{4\pi}{3}a^3\mathbf{P} = \frac{\varepsilon - 1}{\varepsilon + 2}a^3\mathbf{E}_0 = B\hat{\mathbf{z}}$。球外附加势 $\frac{B\cos\theta}{r^2}$ 恰好等于位于球心的点偶极子 $\mathbf{p}$ 的电势，高阶多极矩全为零。
3. **退极化场图像**：球面束缚电荷 $\sigma_b = P\cos\theta$ 在球内产生均匀的退极化场 $\mathbf{E}_{\text{dep}} = -\frac{4\pi}{3}\mathbf{P}$，叠加外场后自洽满足 $\mathbf{E}_{\text{in}} = \mathbf{E}_0 - \frac{4\pi}{3}\mathbf{P} = \frac{3}{\varepsilon + 2}\mathbf{E}_0$。取极限 $\varepsilon \to \infty$ 时 $\mathbf{E}_{\text{in}} \to \mathbf{0}$、$\mathbf{p} \to a^3\mathbf{E}_0$，精确回到[第 2 章](02-electrostatic-boundary-value.md)的导体球结果。

## 6. 电介质的静电能与 Clausius–Mossotti 关系

### 6.1 线性电介质的静电能

设介质已经存在，我们从无穷远缓慢引入自由电荷增量 $\delta\rho_f(\mathbf{r})$，外力所做的功为：

$$\delta W = \int \phi(\mathbf{r})\,\delta\rho_f(\mathbf{r})\,\mathrm{d}^3r = \frac{1}{4\pi}\int \phi\,\nabla\cdot(\delta\mathbf{D})\,\mathrm{d}^3r.$$

分部积分：对于局域电荷分布，在无穷远处 $\phi \sim 1/r$、$\delta\mathbf{D} \sim 1/r^2$，边界面积分 $\oint \phi\,\delta\mathbf{D}\cdot\mathrm{d}\mathbf{S} \sim 1/r \to 0$，故得适用于一般（含非线性但无滞回）介质的功微分公式：

$$\delta W = -\frac{1}{4\pi}\int (\nabla\phi)\cdot\delta\mathbf{D}\,\mathrm{d}^3r = \frac{1}{4\pi}\int \mathbf{E}\cdot\delta\mathbf{D}\,\mathrm{d}^3r.$$

对**线性电介质**（$\mathbf{D} = \varepsilon(\mathbf{r})\mathbf{E}$，$\varepsilon$ 不依赖场强），$\mathbf{E}\cdot\delta\mathbf{D} = \frac{1}{2}\delta(\mathbf{E}\cdot\mathbf{D})$。从零场积分到终态，即得静电能：

$$\boxed{W = \frac{1}{8\pi}\int \mathbf{E}\cdot\mathbf{D}\,\mathrm{d}^3r = \frac{1}{8\pi}\int \varepsilon(\mathbf{r}) E^2\,\mathrm{d}^3r}$$

将 $\mathbf{D} = \mathbf{E} + 4\pi\mathbf{P}$ 代入，可把总能量拆为两项：

$$W = \frac{1}{8\pi}\int E^2\,\mathrm{d}^3r + \frac{1}{2}\int \mathbf{P}\cdot\mathbf{E}\,\mathrm{d}^3r.$$

第一项是全空间（自由电荷 + 束缚电荷共同产生的）纯静电场的真空场能；第二项 $\frac{1}{2}\int \mathbf{P}\cdot\mathbf{E}\,\mathrm{d}^3r$ 则是将分子束缚电荷拉开极化所储存在介质内部的机械“弹性势能”。外力在建立自由电荷分布时，必须同时为电场和介质极化“买单”。

### 6.2 Lorentz 局域场与 Clausius–Mossotti 关系

宏观介电常数 $\varepsilon$ 如何与微观分子极化率 $\alpha$（定义：$\mathbf{p}_{\text{mol}} = \alpha\mathbf{E}_{\text{loc}}$，高斯制下 $\alpha$ 量纲为体积 $L^3$）定量联系？关键在于：**作用在某一个分子上的实际局域场 $\mathbf{E}_{\text{loc}}$ 并不等于宏观平均场 $\mathbf{E}$**，因为 $\mathbf{E}$ 把该分子自身的场也平均进去了。

采用 **Lorentz 球形空腔法**：以目标分子为中心划出一个宏观上很小（$\mathbf{P}$ 可视为均匀）、微观上却包含大量分子的假想球面（Lorentz 球）。根据叠加原理，宏观场 $\mathbf{E}$ 可拆为球外连续介质的贡献 $\mathbf{E}_{\text{out}}$ 与球内介质的贡献 $\mathbf{E}_{\text{sphere}}$：

$$\mathbf{E} = \mathbf{E}_{\text{out}} + \mathbf{E}_{\text{sphere}}.$$

由第 5.3 节已知，均匀极化球在球内产生的宏观平均场为 $\mathbf{E}_{\text{sphere}} = -\frac{4\pi}{3}\mathbf{P}$，故球外介质（包含空腔壁面束缚电荷）在球心产生的场为 $\mathbf{E}_{\text{out}} = \mathbf{E} + \frac{4\pi}{3}\mathbf{P}$。随后把球内除中心分子之外的其余离散分子放回原位，记它们的场为 $\mathbf{E}_{\text{near}}$。对立方晶格或各向同性流体，由 $x, y, z$ 三轴的对称性，$\sum_k \frac{3x_k^2 - r_k^2}{r_k^5} = 0$，于是 $\mathbf{E}_{\text{near}} = \mathbf{0}$！由此得到 **Lorentz 局域场**：

$$\mathbf{E}_{\text{loc}} = \mathbf{E} + \frac{4\pi}{3}\mathbf{P}.$$

设分子数密度为 $n$，则 $\mathbf{P} = n\mathbf{p}_{\text{mol}} = n\alpha\left(\mathbf{E} + \frac{4\pi}{3}\mathbf{P}\right)$，解出电极化率与介电常数：

$$\chi_e = \frac{n\alpha}{1 - \frac{4\pi}{3}n\alpha}, \qquad \varepsilon = 1 + 4\pi\chi_e = \frac{1 + \frac{8\pi}{3}n\alpha}{1 - \frac{4\pi}{3}n\alpha}.$$

整理即得著名的 **Clausius–Mossotti 关系**：

$$\boxed{\frac{\varepsilon - 1}{\varepsilon + 2} = \frac{4\pi}{3} n\alpha}$$

- **稀薄气体极限**（$n\alpha \ll 1$）：$\varepsilon \approx 1 + 4\pi n\alpha$，分子间相互作用可忽略，局域场退化为宏观场。
- **稠密介质与极化灾难**：随着 $n\alpha$ 增大，分母 $1 - \frac{4\pi}{3}n\alpha$ 趋向于零，$\varepsilon$ 急剧发散（$\frac{4\pi}{3}n\alpha \to 1$），预示着零外场下的自发极化相变（铁电性的平均场雏形）。当然，该关系主要适用于非极性各向同性/立方介质；对强极性液体（如水），还需考虑偶极短程关联（Onsager–Kirkwood 理论）。

## 小结

本章建立了处理复杂电荷与宏观电介质的两大工具箱：

- **多极展开**：$\phi(\mathbf{r}) = \frac{Q}{r} + \frac{\mathbf{p}\cdot\hat{\mathbf{r}}}{r^2} + \frac{1}{2r^3}Q_{ij}\hat{r}_i\hat{r}_j + \cdots$，最低非零多极矩与原点无关；点电偶极子场含奇异项 $-\frac{4\pi}{3}\mathbf{p}\delta^3(\mathbf{r})$，这与均匀极化球的退极化场及 Lorentz 局域场在数学上同源。
- **宏观电介质**：极化场 $\mathbf{P}$ 通过分部积分等价于 $\rho_b = -\nabla\cdot\mathbf{P}$、$\sigma_b = \mathbf{P}\cdot\hat{\mathbf{n}}$；引入 $\mathbf{D} = \mathbf{E} + 4\pi\mathbf{P}$ 后介质 Gauss 定理回归为 $\nabla\cdot\mathbf{D} = 4\pi\rho_f$；线性介质静电能 $W = \frac{1}{8\pi}\int \mathbf{E}\cdot\mathbf{D}\,\mathrm{d}^3r$ 包含真空场能与极化弹性能两部分。

**下游接口**：第 4 章（静磁场与磁介质）将把全套逻辑平行搬运到磁偶极矩、磁化强度 $\mathbf{M}$ 与磁化电流 $\mathbf{J}_b = c\nabla\times\mathbf{M}$（并对比点磁偶极子场中 $+\frac{8\pi}{3}\mathbf{m}\delta^3(\mathbf{r})$ 的正号差异）；第 6 章的极化电流 $\partial\mathbf{P}/\partial t$ 将直接融入 Maxwell 位移电流；第 8 章把 $\varepsilon(\omega)$ 推广为频率色散函数以描述介质中的电磁波与折射率 $n = \sqrt{\varepsilon\mu}$；第 15 章的电偶极辐射则是时变 $\mathbf{p}(t)$ 在远场的自然延伸。

## 自检问题

**1.** 三个点电荷沿 $z$ 轴排布：在 $z = +d$ 和 $z = -d$ 处各放电荷 $+q$，在原点 $z = 0$ 处放电荷 $-2q$。求该分布的 $Q$、$\mathbf{p}$、无迹电四极张量 $Q_{ij}$ 及远场主项电势 $\phi(\mathbf{r})$；并直接利用原点平移公式验证，将原点平移至任意矢量 $\mathbf{a}$ 后 $Q_{ij}$ 保持不变。

<details markdown="1"><summary>点击显示答案</summary>

1. **单极矩与偶极矩**：$Q = q + q - 2q = 0$，$\mathbf{p} = q(d\hat{\mathbf{z}}) + q(-d\hat{\mathbf{z}}) - 2q(\mathbf{0}) = \mathbf{0}$。
2. **电四极张量**：所有电荷均在 $z$ 轴上（$x' = y' = 0$），故非对角元 $Q_{ij} = 0$（$i \neq j$），对角元为

$$Q_{zz} = \sum_\alpha q_\alpha (3z_\alpha^2 - r_\alpha^2) = \sum_\alpha 2q_\alpha z_\alpha^2 = 4qd^2, \qquad Q_{xx} = Q_{yy} = \sum_\alpha q_\alpha(-z_\alpha^2) = -2qd^2.$$

校验无迹性：$Q_{xx} + Q_{yy} + Q_{zz} = 0$，即 $Q_{ij} = \mathrm{diag}(-2qd^2, -2qd^2, 4qd^2)$。
3. **远场主项电势**：

$$\phi(\mathbf{r}) \approx \frac{1}{2r^3}\left(Q_{xx}\hat{r}_x^2 + Q_{yy}\hat{r}_y^2 + Q_{zz}\hat{r}_z^2\right) = \frac{qd^2}{r^3}(2\cos^2\theta - \sin^2\theta) = \frac{qd^2}{r^3}(3\cos^2\theta - 1) = \frac{2qd^2}{r^3}P_2(\cos\theta).$$

4. **原点平移不变性**：由第 2.2 节公式 $\tilde{Q}_{ij} = Q_{ij} - 3(a_i p_j + a_j p_i) + 2(\mathbf{a}\cdot\mathbf{p})\delta_{ij} + Q(3a_i a_j - a^2\delta_{ij})$，因 $Q = 0$ 且 $\mathbf{p} = \mathbf{0}$，后三项恒为零，故 $\tilde{Q}_{ij} = Q_{ij}$ 对任意平移 $\mathbf{a}$ 严格成立。

</details>

**2.** 考虑一个半径为 $R$、具有均匀极化强度 $\mathbf{P} = P\hat{\mathbf{z}}$ 的介质球（无自由电荷）。直接用束缚电荷与分离变量法求球内外的静电势与电场，并说明在极限 $R \to 0$、保持总偶极矩 $\mathbf{p} = \frac{4\pi}{3}R^3\mathbf{P}$ 不变时，该解如何自然导出理想点偶极子电场中的 $-\frac{4\pi}{3}\mathbf{p}\delta^3(\mathbf{r})$ 项。

<details markdown="1"><summary>点击显示答案</summary>

1. **束缚电荷与边值求解**：球内 $\rho_b = -\nabla\cdot\mathbf{P} = 0$，球面 $r = R$ 处 $\sigma_b = \mathbf{P}\cdot\hat{\mathbf{r}} = P\cos\theta$。球内外均满足 $\nabla^2\phi = 0$，按 $P_1(\cos\theta) = \cos\theta$ 试探解：

$$\phi_{\text{in}}(r,\theta) = A r \cos\theta, \qquad \phi_{\text{out}}(r,\theta) = \frac{B}{r^2}\cos\theta.$$

在 $r = R$ 处，电势连续且法向电场跳变 $-\frac{\partial\phi_{\text{out}}}{\partial r} + \frac{\partial\phi_{\text{in}}}{\partial r} = 4\pi\sigma_b$，即 $AR = B/R^2$ 且 $2B/R^3 + A = 4\pi P$。消去 $B$ 得 $3A = 4\pi P$，故 $A = \frac{4\pi}{3}P$、$B = \frac{4\pi}{3}R^3 P = p$。
2. **球内外电场**：球内（$r \lt R$）$\phi_{\text{in}} = \frac{4\pi}{3}\mathbf{P}\cdot\mathbf{r}$，电场为均匀反向场 $\mathbf{E}_{\text{in}} = -\frac{4\pi}{3}\mathbf{P}$；球外（$r \gt R$）$\phi_{\text{out}} = \frac{\mathbf{p}\cdot\hat{\mathbf{r}}}{r^2}$，为纯偶极场 $\mathbf{E}_{\text{out}} = \frac{3(\mathbf{p}\cdot\hat{\mathbf{r}})\hat{\mathbf{r}} - \mathbf{p}}{r^3}$。
3. **点偶极极限**：对球内电场积分得

$$\int_{r \lt R} \mathbf{E}_{\text{in}}\,\mathrm{d}^3r = \left(-\frac{4\pi}{3}\mathbf{P}\right)\left(\frac{4\pi}{3}R^3\right) = -\frac{4\pi}{3}\left(\frac{4\pi}{3}R^3 \mathbf{P}\right) = -\frac{4\pi}{3}\mathbf{p}.$$

当 $R \to 0$ 而保持 $\mathbf{p}$ 有限时，球内支集缩为原点，内部常场 $-\frac{4\pi}{3}\mathbf{P} = -\frac{\mathbf{p}}{R^3}$ 的幅度发散但体积分恒为 $-\frac{4\pi}{3}\mathbf{p}$，作为分布恰好收敛为 $-\frac{4\pi}{3}\mathbf{p}\delta^3(\mathbf{r})$，与延拓到 $r \gt 0$ 的 $\mathbf{E}_{\text{out}}$ 合成完整的点偶极子电场。

</details>

**3.** 设一介电常数为 $\varepsilon$ 的均匀线性电介质球壳，内半径为 $a$、外半径为 $b$，球壳内外均为真空。球心处放置一点自由电荷 $q$。求全空间各区域的 $\mathbf{D}$、$\mathbf{E}$、$\mathbf{P}$，求球壳内的 $\rho_b$ 及内外表面的 $\sigma_b(a), \sigma_b(b)$，验证总束缚电荷为零，并说明为何本题可直接从 $\rho_f$ 求出 $\mathbf{D}$。

<details markdown="1"><summary>点击显示答案</summary>

1. **可直接求 $\mathbf{D}$ 的原因**：系统严格球对称，必有 $\mathbf{P} = P(r)\hat{\mathbf{r}}$，故 $\nabla\times\mathbf{P} = \mathbf{0} \implies \nabla\times\mathbf{D} = \mathbf{0}$，且 $\mathbf{D} = D(r)\hat{\mathbf{r}}$。对半径 $r$ 的同心球面施用 $\oint \mathbf{D}\cdot\mathrm{d}\mathbf{S} = 4\pi q$，得全空间 $\mathbf{D}(\mathbf{r}) = \frac{q}{r^2}\hat{\mathbf{r}}$。
2. **各区 $\mathbf{E}$ 与 $\mathbf{P}$**：真空区（$r \lt a$ 或 $r \gt b$）有 $\mathbf{E} = \frac{q}{r^2}\hat{\mathbf{r}}$、$\mathbf{P} = \mathbf{0}$；介质内（$a \lt r \lt b$）有

$$\mathbf{E} = \frac{q}{\varepsilon r^2}\hat{\mathbf{r}}, \qquad \mathbf{P} = \frac{\varepsilon - 1}{4\pi}\mathbf{E} = \frac{\varepsilon - 1}{4\pi\varepsilon}\frac{q}{r^2}\hat{\mathbf{r}}.$$

3. **束缚电荷与中性检验**：介质内 $\rho_b = -\nabla\cdot\mathbf{P} = -\frac{1}{r^2}\frac{\mathrm{d}}{\mathrm{d}r}(r^2 P_r) = 0$。内表面外法向 $\hat{\mathbf{n}}_a = -\hat{\mathbf{r}}$，外表面外法向 $\hat{\mathbf{n}}_b = +\hat{\mathbf{r}}$，故

$$\sigma_b(a) = -\frac{\varepsilon - 1}{4\pi\varepsilon}\frac{q}{a^2}, \qquad \sigma_b(b) = +\frac{\varepsilon - 1}{4\pi\varepsilon}\frac{q}{b^2}.$$

总束缚电荷 $Q_b = 4\pi a^2 \sigma_b(a) + 4\pi b^2 \sigma_b(b) = -\frac{\varepsilon - 1}{\varepsilon}q + \frac{\varepsilon - 1}{\varepsilon}q = 0$。内外表面等量异号的束缚电荷在 $r \gt b$ 处恰好完全抵消，所以球壳外电场恢复为真空点电荷场。

</details>

**4.** 一对边长为 $L$（面积 $A = L^2$）、间距为 $d$（$d \ll L$，忽略边缘效应）的平行板电容器带有恒定总自由电荷 $\pm Q_f$。现将一块厚度为 $d$、宽度为 $L$、介电常数为 $\varepsilon$ 的均匀线性介质板沿水平方向插入极板间，插入深度为 $x$（$0 \lt x \lt L$）。用 $W = \frac{1}{8\pi}\int \mathbf{E}\cdot\mathbf{D}\,\mathrm{d}^3r$ 求系统静电能 $W(x)$ 及介质板所受静电力 $F_x$，并判断受力方向。

<details markdown="1"><summary>点击显示答案</summary>

1. **场强与自由电荷关系**：两极板等势（电压 $V$），忽略边缘效应时真空区（面积 $L(L-x)$）与介质区（面积 $Lx$）电场均为竖直均匀场 $E = V/d$（切向连续保证），而 $D_{\text{vac}} = E$、$D_{\text{med}} = \varepsilon E$。由上极板 Gauss 定理，两区自由面电荷密度分别为 $E/(4\pi)$ 与 $\varepsilon E/(4\pi)$，故

$$Q_f = \frac{L}{4\pi}\left[L + (\varepsilon - 1)x\right]E \implies E = \frac{4\pi Q_f}{L\left[L + (\varepsilon - 1)x\right]}.$$

2. **静电能 $W(x)$**：

$$W(x) = \frac{1}{8\pi}\left[E^2 d L(L - x) + \varepsilon E^2 d L x\right] = \frac{E^2 d L}{8\pi}\left[L + (\varepsilon - 1)x\right] = \frac{2\pi d Q_f^2}{L\left[L + (\varepsilon - 1)x\right]}.$$

3. **静电力与方向**：极板孤立、$Q_f$ 恒定，无外电源做功，由虚功原理得

$$F_x = -\frac{\partial W(x)}{\partial x} = +\frac{2\pi d(\varepsilon - 1)Q_f^2}{L\left[L + (\varepsilon - 1)x\right]^2} \gt 0.$$

因为 $\varepsilon \gt 1$，故 $F_x \gt 0$，介质板被电容器**吸入**极板内部（微观上是边缘非均匀场吸引诱导偶极子，能量法绕开了边缘场求解）。

</details>

**5.** 在均匀极化强度为 $\mathbf{P}$、宏观电场为 $\mathbf{E}$ 的大块电介质内部，分别挖去三种宏观极小的空腔（假设挖去空腔不改变远处极化强度 $\mathbf{P}$）：（a）细长针状空腔，轴向平行于 $\mathbf{P}$；（b）扁平硬币状空腔，法向平行于 $\mathbf{P}$；（c）球形空腔。分别求出各空腔中心的电场 $\mathbf{E}_{\text{cav}}$，并据此验证第 6.2 节的 Lorentz 局域场公式与 Clausius–Mossotti 关系。

<details markdown="1"><summary>点击显示答案</summary>

挖去一块介质等价于在原介质内叠加一块同形状、极化强度为 $-\mathbf{P}$ 的极化体：

- **（a）细长针状空腔（轴 $\parallel \mathbf{P}$）**：侧面平行于 $\mathbf{E}$，两端面积可忽略；由切向电场连续 $\mathbf{E}_{\text{cav},\parallel} = \mathbf{E}_{\parallel}$，得 $\mathbf{E}_{\text{cav}}^{(\text{needle})} = \mathbf{E}$（直接测量宏观场 $\mathbf{E}$）。
- **（b）扁平硬币状空腔（法向 $\parallel \mathbf{P}$）**：上下底面垂直于 $\mathbf{D}$，无自由面电荷时法向连续 $\mathbf{D}_{\text{cav},\perp} = \mathbf{D}_{\perp}$；空腔为真空故 $\mathbf{E}_{\text{cav}}^{(\text{disk})} = \mathbf{D} = \mathbf{E} + 4\pi\mathbf{P}$（直接测量电位移矢量 $\mathbf{D}$）。
- **（c）球形空腔**：由第 2 题，极化强度为 $-\mathbf{P}$ 的球体在内部产生均匀场 $-\frac{4\pi}{3}(-\mathbf{P}) = +\frac{4\pi}{3}\mathbf{P}$，叠加宏观场得

$$\mathbf{E}_{\text{cav}}^{(\text{sphere})} = \mathbf{E} + \frac{4\pi}{3}\mathbf{P}.$$

**验证 Clausius–Mossotti 关系**：在立方对称或各向同性介质中，Lorentz 球内除中心分子外的离散偶极子在球心净场为零，故局域场 $\mathbf{E}_{\text{loc}} = \mathbf{E}_{\text{cav}}^{(\text{sphere})} = \mathbf{E} + \frac{4\pi}{3}\mathbf{P}$。将 $\mathbf{P} = \frac{\varepsilon - 1}{4\pi}\mathbf{E}$ 代入 $\mathbf{P} = n\alpha\mathbf{E}_{\text{loc}}$：

$$\frac{\varepsilon - 1}{4\pi}\mathbf{E} = n\alpha\left(\mathbf{E} + \frac{\varepsilon - 1}{3}\mathbf{E}\right) = n\alpha\,\frac{\varepsilon + 2}{3}\mathbf{E} \implies \frac{\varepsilon - 1}{\varepsilon + 2} = \frac{4\pi}{3}n\alpha.$$

</details>

## 参考

- David J. Griffiths, *Introduction to Electrodynamics*, 4th ed., §3.4（多极展开与电偶极子场）、Ch. 4（物质中的静电场、极化、束缚电荷、$\mathbf{D}$ 场、线性电介质与能量；注意该书用 SI 制，换算见附录[第 16 章](16-units-conversion-appendix.md)）。
- J. D. Jackson, *Classical Electrodynamics*, 3rd ed., §4.1–4.7（严格多极展开、球谐与笛卡尔四极矩、偶极场 $\delta$ 项、宏观平均推导、Clausius–Mossotti 与电介质能量）。
- L. D. Landau & E. M. Lifshitz, *The Classical Theory of Fields*（卷 2）, §40–41（偶极矩与四极矩的高斯制简洁处理）；及卷 8 *Electrodynamics of Continuous Media*, §6–11（电介质宏观方程与热力学能量）。
- 本仓库相关笔记：上游[第 1 章：库仑定律与电场](01-coulomb-law-electric-field.md)、[第 2 章：静电边值问题](02-electrostatic-boundary-value.md)；单位换算附录[第 16 章](16-units-conversion-appendix.md)。
