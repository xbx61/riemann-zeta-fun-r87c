# 黎曼 ζ 函数零点分布研究新进展

**无条件超单位带谱计数框架与临界线单重零点比例新下界**  
*附：riemannzeta.fun 双项形式化验证榜首纪录*

**作者**：刘夷（Yi Liu）  
**ORCID**：[0009-0009-7249-8489](https://orcid.org/0009-0009-7249-8489) ｜ **GitHub**：[@xbx61](https://github.com/xbx61) ｜ **邮箱**：[shanghaiafei61@gmail.com](mailto:shanghaiafei61@gmail.com)  
**日期**：2026 年 12 月 18 日

---

## 核心成果速览

| 研究主线 | 性质与假设边界 | 核心结果 | 验证与公开状态 |
| :--- | :--- | :--- | :--- |
| **核心工作：无条件超单位带谱计数框架（Release 82.1）** | 原创解析数论构造；不假设或调用 RH、GUE 或素数对猜想 | **Theorem A：>67.302037%**（$\theta=0.499$）；**Theorem B：>67.388236%**（$\theta=0.570$） | 17 页预印本与精确有理数校验器已公开；解析证明尚待外部同行审读 |
| **公开基准：riemannzeta.fun 双赛道第一（R87C）** | 算法与形式化数学工程；采用平台提供并重放验证的 RH 证明底座 | **不同临界线零点：85.7561750847%（#1）；单重零点：71.5123501694%（#1）** | Lean 4.35.0 与 nanoda 0.4.32 双内核验证通过，已进入官方纪录；尚未记录独立专家审读 |

本告知书报告两条在数学假设与验证层级上严格区分的研究工作。**无条件解析数论构造是本研究的学术核心**，旨在从频率支撑和算子估计机制层面推进临界线单重零点比例的无条件研究。

截至本告知书日期，riemannzeta.fun 已设立不使用平台 RH 证明库的不同临界线零点挑战，但尚待首项纪录；平台尚无专门针对无条件临界线单重零点比例的成熟公开排行榜。因此，无条件解析预印本及其精确有理数复算套件通过独立的论文与代码归档发布。与此同时，R87C 的双榜第一及双内核验证纪录构成公开可核验的算法与形式化工程成果。机器内核重放与解析证明的同行评议属于不同验证层级，互不替代。本告知书不主张作者独立证明了黎曼猜想（RH）。

---

## 一、核心数学成果：无条件临界线单重零点比例新下界

记 $N(T)$ 为虚部满足 $0<\gamma\le T$ 的黎曼 $\zeta$ 函数非平凡零点总数（按重数计），$N_s(T)$ 为临界线 $\Re(s)=1/2$ 上虚部满足同一条件的单重零点个数。研究对象为

$$
\kappa_s=\liminf_{T\to\infty}\frac{N_s(T)}{N(T)}.
$$

Montgomery 于 1973 年建立经典对关联框架；Montgomery 与 Taylor 的单位带优化窗口及约 67.25% 的条件下界见 1974 年国际数学家大会报告（1975 年出版）[6–7]。2026 年，Alpöge–Furman 的工作及 Lamzouri 的独立简化证明将该经典下界落实到无条件设定 [2–3]。随后 Knausgård 在其 2026 年预印本 Theorem 1.3 中给出同口径无条件下界 $1669159/2478195=0.67353820018\ldots$ [4]。

在本人公开预印本 *Simple zeros on the critical line beyond the unit band*（Release 82.1）[1] 中，我提出一种超单位带谱计数构造，在不假设或调用 RH、GUE 或素数对猜想的前提下，分别建立以下两条无条件定理：

- **Theorem A（短柔化器，$\theta=0.499$）**：不调用长柔化器色散定理；完整频率差范围延展至 $[-1.0053,1.0053]$（$\ell=0.0053$），给出 $\kappa_s>67.302037\%$。
- **Theorem B（长柔化器，$\theta=0.570$）**：结合 Pratt–Robles 的扭曲二阶矩估计 [5，Theorem 1.2 最后一种情形及 Remark 1.3]；完整频率差范围延展至 $[-1.0098,1.0098]$（$\ell=0.0098$），给出 $\kappa_s>67.388236\%$。

以原始精确有理数证书比较，Theorem B 的下界较 Knausgård 2026 年 Theorem 1.3 的同口径下界提高超过 **0.0344167 个百分点**。

### 同口径无条件临界线单重零点比例对照

| 研究成果 | 无条件比例下界 | 说明 |
| :--- | :---: | :--- |
| Alpöge–Furman / Lamzouri（2026）[2–3] | 约 67.25% | Montgomery–Taylor 经典单位带窗口的无条件落实 |
| **Yi Liu · Theorem A（2026）[1]** | **>67.302037%** | 短柔化器，$\theta=0.499$ |
| Knausgård · Theorem 1.3（2026）[4] | 约 67.353820% | 同口径公开下界，精确值为 $1669159/2478195$ |
| **Yi Liu · Theorem B（2026）[1]** | **>67.388236%** | 长柔化器，$\theta=0.570$ |

上述比较限于同一分子、分母和无条件假设口径；本文报告的 Theorem A/B 为公开解析预印本中的结果，完整解析证明尚待独立同行审读。

### Theorem A 与 Theorem B：精确有理数证书账本

令 $J=(T,2T]$，$N=N(2T)-N(T)$，$s_J=N_s(2T)-N_s(T)$，并采用二进区间的渐近归一化

$$
N_*=\frac{T\log T}{2\pi},\qquad N\sim N_*.
$$

设 $I=[-a,a]$，$a=(1+\ell)/2$，$m=(1-\ell)/2$。将 $I$ 划分为左右端区间 $I_L,I_R$（各长 $\ell$）及中区间 $I_M=[-m,m]$；令 $g$ 为原论文 §2 中非负、偶对称、归一化为质量一的权函数。去除两个完整对角角方块后，保留区域为

$$
S_0=I^2\setminus\big((I_R\times I_L)\cup(I_L\times I_R)\big),
$$

其对应的极限主块能量为

$$
D_{\mathrm{out}}=\int_I g(u)^2\,du+
\iint_{S_0}|u-v|g(u)g(v)\,du\,dv.
$$

以下采用原论文 §6 及公开 [exact.log](https://github.com/xbx61/simple-zeros-beyond-unit-band/blob/main/release/exact.log) 的单侧上下界口径。

| 证书项目 | Theorem A | Theorem B |
| :--- | :---: | :---: |
| 柔化器指数 $\theta$ | 0.499 | 0.570 |
| 频率延展参数 $\ell$ | 0.0053 | 0.0098 |
| 完整频率差范围 | $[-1.0053,1.0053]$ | $[-1.0098,1.0098]$ |
| $D_{\mathrm{out}}$ 上界 | 1.325031082354 | 1.322571183177 |
| 归一化角块代价上界 | 0.001948544794 | 0.003546449066 |
| 有理证书下界（向下截断显示） | 0.673020372852 | 0.673882367758 |
| **严格安全百分比下界** | **>67.302037285%** | **>67.388236775%** |

原始精确有理数证书端点分别为

$$
r_A=\frac{336510186426398389403664213710102591}{5\times10^{35}},
$$

$$
r_B=\frac{84235295969786888843313015946892319}{125\times10^{33}}.
$$

在预印本解析证明的前提下，$\kappa_s\ge r_A$ 或 $\kappa_s\ge r_B$ 分别对应两条定理。表中的有限小数遵循原始单侧舍入方向；最后两行由未舍入的有理数计算得出，而不是由显示值直接相减得到。

---

## 二、原创数学构造：有界惯性截断与超单位带角块控制

本工作并非只在既有 $[-1,1]$ 限制内优化测试函数，而是改变超单位带算术信息进入谱计数的方式。构造包含以下四项结构。

### 1. 有界惯性谱计数

在全部非平凡复零点上构造自伴算子 $A$，使用关于临界线的镜像零点对及其惯性结构建立谱计数不等式，不需要 RH 所提供的正定性。核心截断谱函数为

$$
k(t)=\max\{0,\min(4t,2t+1,4)\}.
$$

### 2. 超单位带角块截断

令 $X=A_{RL}$，将 $A$ 中的 $X$ 与 $X^*$ 两个完整角块置零，所得算子记作 $H_0$。完整算子频率差可延展至 $[-1-\ell,1+\ell]$；保留区域 $S_0$ 的最大频率差仍为 1。对角块 $X$ 的奇异值 $\sigma_j(X)$，定义截断代价

$$
\mathcal C(X)=\sum_j\min\{4,\,2\sigma_j(X)^2-2(\sigma_j(X)-1)_+^2\}
=\sum_j c(\sigma_j(X)),
$$

其中 $x_+=\max(x,0)$，且

$$
c(\sigma)=
\begin{cases}
2\sigma^2,&0\le\sigma\le1,\\
4\sigma-2,&1<\sigma<3/2,\\
4,&\sigma\ge3/2.
\end{cases}
$$

每个奇异值的贡献在 $\sigma\ge3/2$ 时封顶为 4，从而消除单个大奇异值的无界平方代价；总角块代价仍需进一步通过算术估计控制。

![图 1：超单位带算子分块隔离示意图](assets/figure1_operator_ZH.svg)

*图 1. 完整区域 $I^2$ 中的两个完整对角角方块进入 $\mathcal C(X)$，保留区域对应 $H_0$。示意图非按实际比例绘制。*

![图 2：平方代价与截断奇异值代价](assets/figure2_clipping_ZH.svg)

*图 2. $2\sigma^2$ 与 $c(\sigma)$ 的对照：$\sigma=1$ 后由平方转为线性，$\sigma\ge3/2$ 后封顶。*

### 3. 加权共同收缩

通过加权因子分解与共享收缩算子同步处理多个算术乘积，使其使用同一组结构信息，减少逐项独立放缩造成的损失。

### 4. 四变量除数测度

在剔除实际对角项后，对短除数因子进行等比值归并，通过欧拉乘积反演、两个共同除数结构及内连接处的原子质量，构造显式四变量除数积分，进而控制带外角块的归一化代价。

上述构造导向预印本 §2 的核心二进区间不等式（式 (5)）：

$$
\liminf_{T\to\infty}\frac{s_J}{N}
\ge 2-D_{\mathrm{out}}-\limsup_{T\to\infty}\frac{\mathcal C(X)}{N_*}.
$$

在 §6 完成有限角块代价上界后，该估计通过逐级二进区间求和传递到累计零点比例：

$$
\boxed{\kappa_s\ge 2-D_{\mathrm{out}}-\limsup_{T\to\infty}\frac{\mathcal C(X)}{N_*}.}
$$

**独立数学增量。** 预印本附录另行给出两项超单位带算术结构的有号配对（Signed Pairing）结果。它们不参与 Theorem A 或 Theorem B 的证明，作为后续拓展研究的独立数学工具保留。

### 约一秒的精确有理数证书独立复算

公开仓库提供 17 页解析预印本、LaTeX 源码、仅依赖 Python 标准库的校验器、38 项表格数值与两个精确端点的复算，以及 9 份归档文件的 SHA-256 完整性检查。独立数值积分交叉检查为可选诊断，不参与证明链。

在 Python 3.9 及以上版本、断言启用（不使用 `python -O`）的环境下，可按公开仓库说明运行：

```bash
git clone https://github.com/xbx61/simple-zeros-beyond-unit-band.git
cd simple-zeros-beyond-unit-band
git checkout v1.0.0
cd release
python3 verify.py
```

仓库报告有限证书复算约需一秒，不含下载时间，实际耗时随硬件而异。

**验证作用域。** 校验器验证预印本 §6 的有限整数、有理数不等式和表格数据，不替代 §2–5 的解析论证审读。完整解析证明尚未完成 Lean 形式化，也尚待外部同行评议。

- [公开论文与复现仓库（Release v1.0.0）](https://github.com/xbx61/simple-zeros-beyond-unit-band)
- [17 页解析预印本](https://github.com/xbx61/simple-zeros-beyond-unit-band/blob/main/release/simple_zeros_beyond_unit_band.pdf)
- 仓库登记的论文 DOI：[10.5281/zenodo.25219262](https://doi.org/10.5281/zenodo.25219262)

---

## 三、公开形式化验证纪录：riemannzeta.fun 双榜第一

在上述无条件解析工作的同时，我将相关算法构造与形式化工程落地于 riemannzeta.fun。R87C 的两项提交均采用平台提供的 RH 证明底座（提交 `72fead102f663d5c7a407964a13dc0cf9d977207`）。

依据[平台验证规范](https://www.riemannzeta.fun/methodology)，重放前，验证器将 RH 接口连接到平台紧凑 RH 证明，并校验最终定理及依赖满足标准公理白名单：`propext`、`Classical.choice`、`Quot.sound`。密封证明由 Lean 4.35.0 与独立 Rust 内核 nanoda 0.4.32 重放验证。

两项成绩共享底层证书构造。令 $N_d(T)$ 为临界线上不同零点的个数（每个位置计一次），则重数计数给出

$$
N_s(T)\ge 2N_d(T)-N(T).
$$

两项提交分别通过二进区间 $(T,2T]$ 及累计区间 $(0,T]$ 的证明检查，并严格超越各自的前序纪录。

| 官方核验项目 | 不同临界线零点（critical-line） | 单重零点（simple-zeros） |
| :--- | :--- | :--- |
| **官网展示下界及排名** | **85.7561750847%（#1）** | **71.5123501694%（#1）** |
| 官方核验时间（UTC） | 2026-12-16 07:32:22 | 2026-12-16 05:11:12 |
| 官方结果 | Kernel-verified | Kernel-verified |
| 双内核 | Lean 4.35.0 / nanoda 0.4.32 | Lean 4.35.0 / nanoda 0.4.32 |
| 契约检查 | 严格改进、两类区间下界、标准公理限制通过 | 严格改进、两类区间下界、标准公理限制通过 |
| 官方提交页 | [不同零点纪录](https://www.riemannzeta.fun/submissions/yi-liu-r87c-k24-s33-f200-distinct) | [单重零点纪录](https://www.riemannzeta.fun/submissions/yi-liu-r87c-k24-s33-f200-simple) |
| 官方验证回执 | [attestation.json](https://github.com/josusanmartin/riemann/blob/90b11f08839c5f4a8c2e53b8f789f7310050ad87/submissions/yi-liu-r87c-k24-s33-f200-distinct/verification/attestation.json) | [attestation.json](https://github.com/josusanmartin/riemann/blob/ee13965ff7128de42f345431bfc3cdc59a624141/submissions/yi-liu-r87c-k24-s33-f200-simple/verification/attestation.json) |

![图 3：2026 年 12 月 18 日双榜公开页面截图](assets/leaderboard_20261218.jpg)

*图 3. 2026 年 12 月 18 日取得的双榜公开页面截图。榜首是截至本告知书日期的平台状态，精确有理数以各官方提交页及回执为准。*

[不同临界线零点详细纪录截图](assets/distinct_record_20261218.jpg) ｜ [单重零点详细纪录截图](assets/simple_record_20261218.jpg) ｜ [双榜官网](https://www.riemannzeta.fun/challenges)

**时间线与审读状态。** 两项提交于 12 月 16 日（UTC）通过机器验证。12 月 17 日，平台完成边界问题修复和重新部署；12 月 18 日取得刷新后的双榜截图。两份提交页尚未记录独立专家审读。

**对开源平台的贡献。** 在提交 200 位有理数证书时，我定位到测试代码生成 201 位字段而阻断部署的边界问题，提出保持分母不变、分子加一的修复方法。维护者将该方法应用于三处测试代码，并增加边界回归测试；199 项测试全部通过，部署成功，官方 API 返回完整精确分数，无须重新提交。详见 [GitHub Issue #51](https://github.com/josusanmartin/riemann/issues/51)。

---

## 四、致谢、参考文献与研究者声明

### 致谢

衷心感谢 **riemannzeta.fun** 平台及维护者 **Josu San Martin**，建立并维护公开透明、采用双独立内核重放的形式化检验平台，并采纳上述边界修复方案。

衷心感谢前序纪录保持者 **Kristian Muri Knausgård**，以 Apache-2.0 协议开放 `marked9m` 证书与混合矩基础设施，为 R87C 形式化工程提供了坚实起点。无条件研究的相关比较与数学背景亦已按参考文献列明。

诚挚感谢 **Rafał Wiktorowicz（NovaraX）**、此前每一位参与榜单推进的贡献者，以及 **Zeta23**、**grh-lean**、**Lean 4 / Mathlib** 与 **nanoda** 开源社区的长期工作。

### 参考文献

1. Yi Liu (2026). *Simple zeros on the critical line beyond the unit band: A bounded inertia count, a common contraction and a four-variable divisor calculation*. Preprint, Release 82.1 (GitHub v1.0.0). Zenodo, [DOI: 10.5281/zenodo.25219262](https://doi.org/10.5281/zenodo.25219262). [Manuscript and reproducibility archive](https://github.com/xbx61/simple-zeros-beyond-unit-band).

2. Levent Alpöge and Ralph Furman (2026). *More than two thirds of the zeta zeros are simple and on the critical line*. [arXiv:2608.13637v2](https://arxiv.org/abs/2608.13637v2), 19 August 2026. [DOI: 10.48550/arXiv.2608.13637](https://doi.org/10.48550/arXiv.2608.13637).

3. Youness Lamzouri (2026). *A new proof that more than 2/3 of the zeros of the Riemann zeta function are simple and on the critical line*. [arXiv:2609.02882v2](https://arxiv.org/abs/2609.02882v2), 8 September 2026. [DOI: 10.48550/arXiv.2609.02882](https://doi.org/10.48550/arXiv.2609.02882).

4. Kristian Muri Knausgård (2026). *More than 83.9% of the zeros of the Riemann zeta function are distinct and more than 67.35% are simple and on the critical line*. [arXiv:2610.08965v1](https://arxiv.org/abs/2610.08965v1), 6 October 2026, Theorem 1.3. [DOI: 10.48550/arXiv.2610.08965](https://doi.org/10.48550/arXiv.2610.08965).

5. Kyle Pratt and Nicolas Robles (2018). *Perturbed moments and a longer mollifier for critical zeros of $\zeta$*. Research in Number Theory **4**, Article 9. [DOI: 10.1007/s40993-018-0103-4](https://doi.org/10.1007/s40993-018-0103-4); [arXiv:1706.04593v3](https://arxiv.org/abs/1706.04593v3), 1 June 2018, equation (1.6), Theorem 1.2 (last case), and Remark 1.3.

6. Hugh L. Montgomery (1973). *The pair correlation of zeros of the zeta function*. Analytic Number Theory (St. Louis, 1972), Proceedings of Symposia in Pure Mathematics **24**, American Mathematical Society, pp. 181–193. [DOI: 10.1090/pspum/024/9944](https://doi.org/10.1090/pspum/024/9944).

7. Hugh L. Montgomery (1975). *Distribution of the zeros of the Riemann zeta function*. Proceedings of the International Congress of Mathematicians (Vancouver, 1974), Vol. I, Canadian Mathematical Congress, Montreal, pp. 379–381. The Montgomery–Taylor computation is discussed on p. 381. [Author's bibliography](https://public.websites.umich.edu/hlm/zeta.html).

### 研究者主体与工具披露

本文报告的无条件解析预印本 R82.1 与形式化工程 R87C 均由独立个人研究者 **刘夷（Yi Liu）** 署名。本人提出研究方向、主导数学构造及结构选择，进行最终审核并承担学术责任。研究及工程实现过程中使用 Google Gemini、OpenAI ChatGPT、DeepSeek、Doubao 等 AI 模型和 Antigravity 工具链，辅助数学探索、计算、形式化编码及验证编排，特此如实披露。

欢迎解析数论、算子理论及形式化数学同行对预印本和公开证明开展独立复核、讨论及批评指正。联系邮箱：[shanghaiafei61@gmail.com](mailto:shanghaiafei61@gmail.com)。

---

## 技术附录：Wave 2（R87C）形式化工程与公开验证索引

### 官方归档及运行信息

| 项目 | 不同临界线零点 | 单重零点 |
| :--- | :--- | :--- |
| 回执十进制分数换算为百分比（近似展示） | 85.7561750847182195131540955433% | 71.5123501694364390263081910867% |
| 官方内存重试 | 28 GiB | 28 GiB |
| 从原始归档接收到核验时间戳的时间差（约） | 2 小时 20 分钟 | 2 小时 02 分钟 |
| nanoda 日志 | 229,414 条声明，无错误 | 229,414 条声明，无错误 |
| 官方归档 `Solution.lean`（GitHub 显示） | 1.82 MB | 1.82 MB |
| 证据归档提交 | [90b11f08](https://github.com/josusanmartin/riemann/commit/90b11f08) | [ee13965f](https://github.com/josusanmartin/riemann/commit/ee13965f) |
| 纪录发布提交 | [ae4f2729](https://github.com/josusanmartin/riemann/commit/ae4f2729) | [3e906da0](https://github.com/josusanmartin/riemann/commit/3e906da0) |
| 固定版本的 Lean 证明 | [Solution.lean](https://github.com/josusanmartin/riemann/blob/90b11f08839c5f4a8c2e53b8f789f7310050ad87/submissions/yi-liu-r87c-k24-s33-f200-distinct/proof/Solution.lean) | [Solution.lean](https://github.com/josusanmartin/riemann/blob/ee13965ff7128de42f345431bfc3cdc59a624141/submissions/yi-liu-r87c-k24-s33-f200-simple/proof/Solution.lean) |
| 固定版本的核验日志 | [verifier.log](https://github.com/josusanmartin/riemann/blob/90b11f08839c5f4a8c2e53b8f789f7310050ad87/submissions/yi-liu-r87c-k24-s33-f200-distinct/verification/verifier.log) | [verifier.log](https://github.com/josusanmartin/riemann/blob/ee13965ff7128de42f345431bfc3cdc59a624141/submissions/yi-liu-r87c-k24-s33-f200-simple/verification/verifier.log) |

时间差由公开日志的原始归档接收时间及官方回执中的核验时间戳计算，不代表纯编译或单个内核运行耗时。上述百分比为回执十进制表示的换算值；官方认证对象始终为完整精确分数。

### 算法与形式化技术增量

在 Apache-2.0 上游 `marked9m` 分析与形式化基础之上，R87C 的主要工程构造包括：

1. **探测器基底扩容与精确 Gram 矩阵证书**：将探测器基底扩展至 $K=24$，以精确有理数矩阵约束支撑联合证书。
2. **双线性收缩折叠与定分母整数化**：折叠混合矩中的重复有理收缩，将部分验证转化为整数运算，减少重复化简开销。
3. **矩形因子去零与列宽压缩**：使用 77 列有效 `Y1M` 表示，缩减零填充带来的冗余运算。
4. **全 13 块 $2^{-33}$ 网格精修、BP/EI 分离及 200 位 Farey 有理认证**：联合优化整数因子，并在平台规定的有理数字段限制内生成精确下界证书。

完整代码、验证回执及精确分数以官方归档为准。上述工程增量不构成 R82.1 无条件解析证明的一部分。

### 公开归档

- [riemannzeta.fun 挑战及榜单](https://www.riemannzeta.fun/challenges)
- [官方证明与验证规范](https://www.riemannzeta.fun/methodology)
- [josusanmartin/riemann 官方源码及证明归档](https://github.com/josusanmartin/riemann)
- [R87C 不同临界线零点纪录](https://www.riemannzeta.fun/submissions/yi-liu-r87c-k24-s33-f200-distinct) ｜ [R87C 单重零点纪录](https://www.riemannzeta.fun/submissions/yi-liu-r87c-k24-s33-f200-simple)
- [R82.1 无条件解析预印本与复算套件](https://github.com/xbx61/simple-zeros-beyond-unit-band) ｜ [论文 DOI](https://doi.org/10.5281/zenodo.25219262)
