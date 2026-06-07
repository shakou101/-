# 衍生品相关系统性风险模型整理：传染、放大与现实对应

说明：本文根据已下载原文整理。公式采用原文符号，并在少数 PDF 转文字乱码处按上下文还原。本文重点不是一般文献综述，而是提取可用于理论建模的结构：模型对象、核心公式、风险传染/放大机制、现实对应、原文例子，以及对“场外衍生品使用影响系统性风险”这一问题的可借鉴之处。

## 1. Cont and Minca (2014)：OTC 衍生品的状态依赖应收款网络

**原文**：*Credit Default Swaps and Systemic Risk*。已下载：`literature_otc_derivatives/Cont_Minca_2014_Credit_Default_Swaps_and_Systemic_Risk.pdf`。

### 1.1 模型对象

Cont and Minca 研究 OTC CDS 以及其他 OTC 衍生品形成的 contingent cash flows。模型的出发点是：OTC 市场中一组金融机构通过双边合约相互连接，合约现金流在压力状态下才显现。因此，衍生品网络不是固定债务网络，而是一个由市场状态决定的应收/应付网络。

原文设定有 `n` 家银行，记为 `[n]={1,...,n}`。模型有三个时点：

- `t=0`：银行签订 OTC 合约；
- `t=1`：合约应收/应付金额被揭示；
- `t=1` 到 `t=2`：现金流实际发生。

小写变量表示 `t=0` 已知的网络和合约信息，大写变量表示 `t=1` 实现后的现金流。

### 1.2 核心公式

核心对象是应收款矩阵 `X`。原文定义 `X:[n]×[n]→R`，且 `X` 是反对称矩阵：

```text
X_ij 表示 i 对 j 的应收款；
-X_ij 表示 i 对 j 的应付款；
X_ij = -X_ji。
```

因为进行了双边净额结算，任意一对机构之间只有一个方向的净付款需要履行。

对 CDS，原文用名义本金乘以参考实体利差变化近似 MtM 变化。设：

- `e`：非 CDS 衍生品的敞口网络；
- `m^(k)`：以参考实体 `k` 为标的的 CDS 名义本金网络；
- `ΔS_k`：参考实体 `k` 的 CDS 利差变化；
- `ΔMtM`：非 CDS 衍生品的市值变化。

则压力状态下的应收款矩阵为：

```math
X=\left(e\Delta MtM+\sum_k m^{(k)}\Delta S_k\right)
-\left(e\Delta MtM+\sum_k m^{(k)}\Delta S_k\right)^\top .
```

原文实际写成取正部后的双边净额形式，含义是：先计算每对机构之间的合约价值变化，再做双边净额，得到净应收/应付。

银行 `i` 的流动性缓冲为 `L_i`。若所有其他银行都能全额付款，则 `i` 能否履约取决于：

```math
L_i+\sum_j X_{ij}\ge 0.
```

若不满足该条件，银行 `i` 是 fundamentally illiquid。

随后定义 illiquidity cascade。初始不流动机构集合为：

```math
D_0=\left\{i\in[n]\mid L_i+\sum_j X_{ij}<0\right\}.
```

第 `r` 轮后新增不流动机构满足：

```math
D_r=
\left\{i\in[n]\mid
L_i+\sum_j X_{ij}-\sum_{j\in D_{r-1}}X^+_{ij}<0
\right\}.
```

含义是：如果上一轮中某些债务人已经无法付款，`i` 原本依赖这些机构的应收款就不能到位，于是 `i` 自己也可能无法支付。

最有用的是 critical receivables。若银行 `i` 在压力状态 `ω` 下本来不 fundamentally illiquid，即：

```math
L_i(ω)+\sum_j X_{ij}(ω)>0,
```

但如果来自 `k` 的应收款不到位，`i` 就无法履约，则 `k→i` 是一条 critical receivable。原文条件为：

```math
X^+_{ik}>L_i+\sum_j X_{ij}.
```

原文进一步定义 `w(i,ω)` 为 `i` 的 critical receivables 数量，`C_i^-` 为 `i` 的付款出度，`C_i^+` 为收款入度，并给出压力状态下的韧性指标：

```math
\hat{\nu}(ω)
=1-\frac{\sum_i C_i^- w(i,ω)}{\sum_j C_j^-}.
```

若 `\hat{\nu}(ω)<0`，原文称系统中存在由 critical receivables 连接的大型强连通子网络。此时任一节点违约或不付款，都可能触发整个子网络的不流动。

### 1.3 传染和放大机制

这个模型的传染不是传统 EN 模型里的固定债务清算，而是：

```text
市场状态变化 → 衍生品 MtM 变化 → 双边净应收/应付 X 变化
→ 某些机构依赖应收款履约 → 一方不能付款导致另一方不能付款
→ critical receivables 子网络中发生连锁不流动。
```

放大的关键在于两个状态依赖：

1. 衍生品敞口随 `ΔS_k`、`ΔMtM` 变化，压力越大，应收/应付越大；
2. 某笔应收款是否 critical 取决于银行缓冲 `L_i` 和整个应收/应付矩阵 `X`。

这使得小冲击可能在临界点附近引发相变。原文将 `\hat{\nu}(ω)<0` 解释为 tipping point。

### 1.4 现实对应和原文例子

原文举了 CDS 中介链条的例子：机构 A 向 B 买入对参考实体 `k` 的保护，B 为了对冲再向 C 买保护，C 再向 D 买保护。中间机构账面上是“对冲”的，净风险似乎很小，因此持有较少流动性缓冲。但当参考实体利差跳升、最末端净保护卖方无法付款时，链条上的中介机构会因为关键应收款不到位而无法支付自己的应付款。

原文还强调 OTC 市场具有核心-边缘结构。少数大型 dealer 是中介链条的核心。集中度越高，critical receivables 越可能在核心机构之间形成大型连通结构。

### 1.5 对我们问题的可用之处

这篇最适合改造成你们的基础模型。即使你们不讨论保证金，也可以保留它的关键思想：

```text
无抵押 OTC 衍生品 = 状态依赖的双边应收/应付矩阵。
```

对证券公司而言，衍生品使用不只是改变自身收益，还会改变它在 `X` 矩阵中的位置。如果证券公司是中介，很多收付款链条经过它，则它可能在平时看似净敞口低，但在压力状态下成为 critical receivables 网络中的关键节点。

这个模型还能和 SRISK、ΔCoVaR 接轨：

- 系统冲击下，`X` 的变化使证券公司资本或流动性缺口扩大，可对应 SRISK 上升；
- 若衍生品将风险从某证券公司转移出去，个体 distress 对系统的直接冲击可能下降，可对应 ΔCoVaR 下降；
- 但如果证券公司处在 critical receivables 链条中，则间接外溢仍可能上升。

## 2. Leduc, Poledna and Thurner (2017)：covered CDS 是 rewiring，naked CDS 是新增传染边

**原文**：*Systemic Risk Management in Financial Networks with Credit Default Swaps*。已下载：`literature_otc_derivatives/Leduc_Poledna_Thurner_2017_Systemic_Risk_CDS.pdf`。

### 2.1 模型对象

这篇研究银行间贷款网络中 CDS 如何改变系统性风险。它的价值在于清楚区分：

- **covered CDS**：买方持有被保护的基础贷款，CDS 是对冲；
- **naked CDS**：买方并不持有基础贷款，CDS 是投机。

这正好对应你们关心的现实问题：证券公司使用衍生品是为了对冲，还是为了投机。

### 2.2 核心公式

设 `L_ij` 是银行 `j` 对银行 `i` 的贷款敞口，即 `i` 违约时 `j` 可能损失 `L_ij`。

CDS 合约记为：

```math
\bar{C}^{l_k}_{ijmn}>0,
```

表示银行 `j` 向银行 `i` 出售 CDS；若参考实体 `m` 在参考贷款 `l^k_{mn}` 上违约，`j` 需要向 `i` 支付该金额。

对参考实体 `m`，所有 CDS 合约净额化后得到：

```math
\tilde{C}^{m}_{ij}
=\sum_{k,n}\bar{C}^{l_k}_{ijmn},
```

并设 `\tilde{C}^{m}_{ij}=-\tilde{C}^{m}_{ji}`。净 CDS 敞口矩阵为：

```math
C^m=\max(0,\tilde{C}^m).
```

若 `C^m_{ij}>0`，表示 `m` 违约时，银行 `j` 要向银行 `i` 支付 `C^m_{ij}`。

在 covered CDS 且 CDS 履约由充分资本化机构保证的情况下，原文把贷款层和 CDS 层合并为一个有效敞口网络：

```math
L^{eff}_{ij}
=\max\left(
0,\;
L_{ij}
-\sum_z C^i_{jz}
+\sum_z C^j_{zi}
\right).
```

这条公式的含义是：若 `j` 原本暴露于 `i` 的违约风险，但 `j` 买了对 `i` 的 CDS 保护，则 `j` 对 `i` 的有效敞口下降；同时保护卖方承担相应风险。因此 covered CDS 改变的是风险承载者。

系统性风险用 DebtRank 表示。设 `R_h(L^{eff},E)` 是银行 `h` 在有效敞口网络和资本向量 `E` 下的 DebtRank，`P_h^{def}` 是银行 `h` 的外生违约概率，`V` 是系统总经济价值，则预期系统损失为：

```math
EL^{syst}(L^{eff},E)
=\sum_{h=1}^B P_h^{def}\,V\,R_h(L^{eff},E).
```

对单个 CDS 合约，原文定义其对系统性损失的边际影响：

```math
\Delta_{[+C]}EL^{syst}
=EL^{syst}(L^{eff}_{[+C]},E_{[+C]})
-EL^{syst}(L^{eff},E).
```

该值可以为正，也可以为负。若 CDS 将风险从高 DebtRank 机构转移给低 DebtRank 机构，系统性风险下降；反之上升。

监管者可以对增加系统性风险的 CDS 加征 surcharge：

```math
\tau_{ij}(l^k_{mi})
=\zeta\cdot
\max\left\{
0,\int_0^T v(t)\Delta_{[+C]}EL^{syst}(t)\,dt
\right\},
```

最终 CDS 价差为：

```math
s_{ij}(l^k_{mi})=s_m+\tau_{ij}(l^k_{mi}).
```

### 2.3 传染和放大机制

这篇最关键的结论是：

```text
covered CDS 通过转移原有贷款敞口来 rewiring；
naked CDS 不转移已有风险，而是创造新的传染边。
```

covered CDS 的方向不固定。它可能降低系统风险，也可能提高系统风险，取决于风险从谁转移给谁。如果保护卖方资本更厚、系统重要性更低，风险下降；如果保护卖方更脆弱或更核心，风险上升。

naked CDS 更复杂，因为买方并不持有基础贷款。原文图 5 的例子是：银行 1 买入银行 2 出售的、参考银行 3 的 naked CDS。银行 3 违约时，银行 2 需要向银行 1 支付。于是银行 2 获得了一条对银行 3 的新风险敞口。原文明确说这不是 rewiring，而是创建新边。

### 2.4 现实对应

covered CDS 对应现实中的对冲：证券公司或银行持有某个风险资产，然后买入信用保护。naked CDS 对应投机或做空信用风险：买方不持有基础资产，但押注参考实体违约或信用恶化。

这个区别可以推广到一般衍生品：

- 对冲型衍生品：降低原有资产风险，但把风险转移给交易对手；
- 投机型衍生品：不对应基础风险敞口，直接创造额外状态依赖敞口。

### 2.5 对我们问题的可用之处

这篇给出一个非常清楚的建模启发：

```text
同样是衍生品，若用于对冲，它改变风险位置；若用于投机，它增加风险边。
```

如果你们要解释 SRISK 上升、ΔCoVaR 下降，可以考虑：

- 对冲型使用使证券公司对基础资产下跌的直接外溢下降，因此 ΔCoVaR 下降；
- 但衍生品也可能让证券公司获得新的合成敞口、成为保护卖方或交易中介，从而在系统压力下资本脆弱性上升，SRISK 上升。

## 3. Heise and Kuehn (2012)：CDS 作为三方相互作用和额外传染渠道

**原文**：*Derivatives and Credit Contagion in Interconnected Networks*。已下载：`literature_otc_derivatives/Heise_Kuehn_2012_Derivatives_and_Credit_Contagion.pdf`。

### 3.1 模型对象

Heise and Kuehn 构建一个包含企业、银行和保险公司的随机经济网络。每个节点可能因外生财富冲击或网络损失而违约。与普通网络模型不同，CDS 引入了三方关系：

```text
保护买方 i，参考实体 j，保护卖方 k。
```

这使 CDS 不是普通边，而是 hyper-edge 或 three-particle interaction。

### 3.2 核心公式

节点 `i` 的违约状态由指标变量表示：

```math
n_{i,t}=1 \quad \text{表示 } i \text{ 在 } t \text{ 时已违约}.
```

违约规则为：

```math
n_{i,t+\Delta t}
=n_{i,t}
(1-n_{i,t})\Theta(L_{i,t}-\theta_i-\eta_{i,t}).
```

其中：

- `L_{i,t}` 是截至 `t` 的累计网络损失；
- `θ_i` 是初始财富或缓冲；
- `η_{i,t}` 是财富扰动；
- `Θ(·)` 是阶跃函数。

若损失超过财富缓冲和随机财富项，节点违约；违约状态是吸收态。

财富扰动由共同宏观因子和个体因子组成：

```math
\eta_{i,t}
=\sigma_i\left(\sqrt{\rho_i}\xi_{0,t}
\sqrt{1-\rho_i}\xi_{i,t}\right).
```

直接经济关系导致的损失为：

```math
L^{(d)}_{i,t}=\sum_j J^{(d)}_{ij}n_{j,t}.
```

未对冲贷款导致的损失为：

```math
L^{(u)}_{i,t}
=\sum_j J^{(u)}_{ij}
\sum_{\tau=1}^t
\left[(n_{j,\tau}-n_{j,\tau-\Delta t})-\epsilon_{ij,\tau}\right].
```

这个式子表示：债务人违约导致贷款损失，但存活期间会支付利息。

对冲贷款的保护买方损失为：

```math
L^{(hb)}_{i,t}
=\sum_{j,k}J_{ijk}
\sum_{\tau=1}^{t}
\left[
(n_{j,\tau}-n_{j,\tau-\Delta t})n_{k,\tau}
f^k_{ij,\tau}
-\epsilon_{ij,\tau}
\right].
```

含义是：参考实体 `j` 违约时，若保护卖方 `k` 也已违约，保护买方 `i` 才真正承受损失；同时买方还支付 CDS 费用。

保护卖方损失为：

```math
L^{(hs)}_{i,t}
=\sum_{j,k}J_{ijk}
\sum_{\tau=1}^{t}
\left[
(n_{j,\tau}-n_{j,\tau-\Delta t})(1-n_{i,\tau})
-f^k_{ij,\tau}
\right].
```

投机型 CDS 买方损失为：

```math
L^{(sb)}_{i,t}
=-\sum_{j,k}K^k_{ij}
\sum_{\tau=1}^{t}
\left[
(n_{j,\tau}-n_{j,\tau-\Delta t})(1-n_{k,\tau})
-f^k_{ij,\tau}
\right].
```

投机型 CDS 卖方损失为：

```math
L^{(ss)}_{i,t}
=\sum_{j,k}K^k_{ij}
\sum_{\tau=1}^{t}
\left[
(n_{j,\tau}-n_{j,\tau-\Delta t})(1-n_{i,\tau})
-f^k_{ij,\tau}
\right].
```

原文随后用大网络极限和中心极限定理，把各类损失近似为高斯变量：

```math
L^{(\alpha)}_{i,t}
=\bar{L}^{(\alpha)}_{i,t}
\sqrt{V^{(\alpha)}_{i,t}}\zeta^{(\alpha)}_{i,t}.
```

最后得到部门层面的违约比例动态。若 `m_{s,t}` 是部门 `s` 中已违约节点比例，则系统动态由各部门的 `m_{s,t}` 递推。

### 3.3 传染和放大机制

这篇的核心机制是：CDS 会引入普通债权网络没有的三方依赖。

普通贷款是：

```text
j 违约 → 持有 j 债权的 i 受损。
```

CDS 是：

```text
j 违约 → 保护卖方 k 需要向保护买方 i 支付；
若 k 无法支付，i 的对冲失败；
如果 CDS 是投机型，j 的违约还会让原本没有 j 敞口的机构产生损益。
```

原文结论指出，CDS 会创造额外传染渠道，在经济压力时期提高网络不稳定性。尤其当银行因为买入 CDS 保护而扩大贷款组合时，即使“完全对冲”，也可能显著提高大损失和高违约率的概率。

### 3.4 现实对应和例子

原文提到 AIG 例子：AIG 大量出售 CDS，Lehman 相关信用事件后需要支付巨额赔付。若 AIG 违约，交易对手将承受它们原以为已经对冲掉的风险，并可能引发进一步违约。

原文还明确区分 hedging CDS 和 speculative CDS：后者不要求保护买方持有参考实体风险，因此会把参考实体违约事件传播给原本不直接相关的机构。

### 3.5 对我们问题的可用之处

这篇适合说明：

```text
衍生品的系统性风险不只是双边信用风险，而是把两方关系变成三方或多方关系。
```

对于证券公司：

- 如果买入衍生品对冲，它的基础风险可能下降，但其对手方履约风险和对冲失败风险上升；
- 如果出售保护或承担结构性产品尾部支付义务，它在系统性事件中可能成为损失集中点；
- 如果进行投机性交易，它会把自身暴露到原本没有持有的风险因子上。

## 4. Farboodi (2021)：中介收益导致内生过度互联

**原文**：*Intermediation and Voluntary Exposure to Counterparty Risk*。已下载：`literature_otc_derivatives/Farboodi_2021_Intermediation_and_Counterparty_Risk.pdf`。

### 4.1 模型对象

Farboodi 不是专门研究衍生品，但原文明确指出模型中的间接借贷和中介链条是 OTC 衍生品市场的重要特征。它解释的是：为什么金融机构会主动形成复杂中介网络，并自愿暴露于对手方风险。

模型有三期 `t=0,1,2`：

- `t=0`：银行从家庭融资，并选择银行间协议；
- `t=1`：投资机会实现，资金沿银行间网络流向有投资机会的银行；
- `t=2`：项目收益实现，银行偿还债务；若无法偿还则违约。

银行分为两类：

- `I` 型银行：可能获得风险投资机会；
- `NI` 型银行：没有风险投资机会，主要提供资金。

### 4.2 核心公式

风险投资的单位收益为：

```math
\tilde{R}_i=
\begin{cases}
R, & \text{概率 }p,\\
0, & \text{概率 }1-p.
\end{cases}
```

若银行违约，会损失自身其他业务价值 `V_i`。这使违约具有社会成本。

模型中的关键是 intermediation chain。设一条长度为 `n` 的中介链为：

```text
i_1 → i_2 → ... → i_n,
```

其中 `i_1` 是初始资金提供者，`i_n` 是最终投资银行。项目单位期望剩余为：

```math
pR-1.
```

原文使用 `α-rule` 分配中介链中的剩余。对链上第 `j` 个银行：

```math
L_\alpha(i_j;n,i_n\in I_R)
=\alpha^{n-j}(1-\alpha)(pR-1),\quad j\ne1,
```

初始资金提供者得到：

```math
L_\alpha(i_1;n,i_n\in I_R)
=\alpha^{n-1}(pR-1).
```

在三节点链条中，若银行 `i` 借给中介 `k`，中介再借给最终投资银行 `j`，债务面值满足：

```math
D_1=\frac{\alpha^2(pR-1)+1}{p},
\quad
D_2=D=\frac{\alpha(pR-1)+1}{p}.
```

其中 `D_2-D_1` 是中介收益。中介收益吸引银行加入中介链条，但项目失败时，中介也会违约。

原文定义银行的事后利润为：

```math
\Pi(i;G,I_R,\{R_k\})
=\max\{0,A(i;G,I_R,\{R_k\})-L(i;G,I_R,\{R_k\})\}.
```

银行 `i` 在网络 `G` 下的违约概率为：

```math
PD(i;G)
=E\left[
\mathbf{1}\{i \text{ defaults};G,I_R,\{R_k\}_{k\in I_R}\}
\right].
```

### 4.3 传染和放大机制

Farboodi 的风险传染来自中介链：

```text
最终投资失败 → 最终借款人无法偿还 → 中介无法偿还上游资金方
→ 违约沿中介链传播。
```

放大来自私人与社会激励不一致。银行为了获得中介收益，会选择过度连接。原文摘要和正文均指出，均衡网络相对于约束有效网络具有 excessive systemic risk。核心银行有高 gross exposures 和低 net exposures，形成核心-边缘结构。

这个逻辑对 OTC 衍生品很重要。现实中的证券公司或 dealer 可能不是为了最终持有风险，而是为了做中介赚取价差。它们的净敞口看似很低，但 gross exposure 和网络位置很重要。

### 4.4 现实对应

原文提到，模型中的间接融资是联邦基金市场和 OTC 衍生品市场的显著特征。对应到证券公司，现实场景是：

- 证券公司作为 dealer，为客户提供衍生品；
- 为管理自身风险，又与其他金融机构做反向交易；
- 多个中介形成交易链；
- 每个中介都想赚取 bid-ask spread 或中介收益；
- 系统层面形成核心-边缘结构和过度互联。

### 4.5 对我们问题的可用之处

Farboodi 可用于解释“为什么会使用衍生品”这一微观动机：

```text
衍生品使用不只是风险管理，也可能是中介利润驱动。
```

这对你们的理论很重要。若证券公司使用衍生品是为了服务客户和赚取中介收益，它可能通过对冲降低自身净方向敞口，但同时增加 gross exposure 和系统互联度。这就为“ΔCoVaR 下降但 SRISK 上升”提供了行为基础：

- 净风险转移降低个体冲击的直接外溢；
- 中介链和 gross exposure 提高系统压力下的资本脆弱性。

## 5. Caccioli, Farmer, Foti and Rockmore (2012)：重叠资产、杠杆与火售放大

**原文**：*Stability Analysis of Financial Contagion Due to Overlapping Portfolios*。已下载：`literature_derivatives_broad/Caccioli_Farmer_Foti_Rockmore_2012_Overlapping_Portfolios_Leverage.pdf`。

### 5.1 模型对象

这篇不是衍生品模型，但它是理解“风险放大”的关键模型。它研究共同资产持有和杠杆如何导致火售传染。衍生品可以通过合成敞口接入这个模型：一个机构未必在资产负债表上直接持有大量资产，但通过 TRS、期权、互换等工具获得同样的经济敞口。

模型由 `N` 家银行和 `M` 个资产构成，是银行-资产二分网络。

### 5.2 核心公式

银行平均持有资产数量为 `μ_b`，资产平均被多少银行持有为 `μ_a`。由于每条边连接一个银行和一个资产：

```math
\mu_b N=\mu_a M.
```

银行 `i` 在 `t` 时的资产组合价值为：

```math
A_i^t=\sum_{j=1}^M Q_{ij}p_j^t,
```

其中 `Q_ij` 是银行 `i` 持有资产 `j` 的数量，`p_j^t` 是资产价格。

银行有现金 `C_i` 和负债 `L_i`。初始权益为：

```math
E_i^0=A_i^0+C_i-L_i.
```

杠杆定义为：

```math
\lambda_i=\frac{A_i^0}{E_i^0}.
```

银行 `i` 在 `t` 时偿付条件为：

```math
\sum_{j=1}^M Q_{ij}p_j^t+C_i\ge L_i.
```

等价于：

```math
A_i^0-\sum_{j=1}^M Q_{ij}p_j^t\le E_i^0.
```

即投资组合损失不能超过初始资本。

当银行破产时，它会全部清算资产。若资产 `j` 被清算的比例为 `x_j`，价格更新为：

```math
p_j\to p_j f_j(x_j).
```

原文将传染过程写成算法：

1. 引入初始冲击；
2. 清算破产银行的组合；
3. 重新计算资产价格；
4. 如果新银行破产，回到第 2 步，否则停止。

稳定性用 generalized Galton-Watson branching process 表达。设 `N_{hk}` 是一个 `k` 类型失败银行平均触发多少个 `h` 类型银行失败。若矩阵 `N` 的最大特征值 `λ_1<1`，级联会消失；若 `λ_1>1`，存在全局级联的正概率。

### 5.3 传染和放大机制

机制是：

```text
初始资产冲击或银行失败
→ 银行火售资产
→ 资产价格下降
→ 持有相同资产的其他银行资产价值下降
→ 杠杆使资本更快被击穿
→ 新一轮火售。
```

放大的核心变量是：

- 杠杆 `λ_i`；
- 共同资产持有；
- 市场冲击函数 `f_j(x_j)`；
- 银行-资产二分网络结构。

原文特别指出，分散化对个体可能有利，但过度分散化会增加系统共同暴露，导致系统性风险上升。

### 5.4 现实对应和例子

原文说模型适用于银行、对冲基金等杠杆金融机构。现实中的衍生品可以用两种方式接入：

- 通过合成杠杆扩大对某类资产的经济敞口；
- 衍生品亏损或对冲需求导致基础资产火售。

Archegos 的 total return swaps 就是现实对应：表面上不是直接持股，但经济敞口集中在若干股票上，价格下跌后交易对手强制平仓，导致价格进一步下跌。

### 5.5 对我们问题的可用之处

这篇适合解释 SRISK 上升。证券公司使用衍生品后，即使不直接增加现货资产，也可能增加合成敞口和杠杆。在系统性下跌中，损失通过杠杆迅速转化为资本缺口。

如果你们不想讨论保证金，也仍可保留“合成敞口 + 价格反馈 + 杠杆放大”：

```text
衍生品改变的是经济敞口，不一定改变表内资产；
系统冲击打到经济敞口上，再通过资本约束和价格反馈放大。
```

## 6. Anderegg, Sornette and Ulmann (2019)：期权 delta hedging 的价格反馈

**原文**：*Quantification of Feedback Effects in FX Options Markets*。已下载：`literature_derivatives_broad/SNB_2019_FX_Options_Hedging_Feedback.pdf`。

### 6.1 模型对象

这篇研究 OTC FX options 中动态对冲如何影响现货市场波动率。模型有两类交易者：

- OMM：option market maker，代表提供流动性的银行；
- OMT：option market taker，代表客户、基金、企业等。

关键假设是 OMM 和 OMT 的对冲比例不同，因此总 delta hedge demand 不为零。对冲交易进入现货市场，并通过永久价格冲击改变现货价格。

### 6.2 核心公式

设 `s_t=log S_t`。无对冲价格冲击时，现货价格变化可表示为基础过程 `df_t`。若净 delta hedge 交易量为 `dV_t`，永久价格冲击为线性：

```math
ds_t=df_t+\beta dV_t.
```

由于净对冲交易量由 OMM 的 delta 变化决定，原文写为：

```math
ds_t=df_t-\beta hN\,d\Delta_t^{OMM}.
```

其中：

- `β` 是单位交易量的永久市场冲击；
- `h` 是 OMM 相对 OMT 的对冲比例差；
- `N` 是名义本金；
- `Δ_t^{OMM}` 是 OMM 期权组合的 delta。

用 Ito 引理展开 OMM 的 delta：

```math
d\Delta_t^{OMM}
=\cdots dt+\sigma_t S_t\Gamma_t^{OMM}dW_t,
```

其中 `Γ_t^{OMM}` 是 OMM 的 gamma。

代入后，得到含反馈的现货价格扩散项。比较标准价格过程，原文得到核心波动率公式：

```math
\sigma_t=
\frac{\nu}{1+\beta h N S_t\Gamma_t^{OMM}}.
```

其中 `ν` 是没有 delta hedging 反馈时的基础波动率。

### 6.3 传染和放大机制

如果 OMM 比客户更积极地对冲，即 `h>0`，则：

- OMM 为 short gamma：`Γ_t^{OMM}<0`；
- 分母 `1+βhNS_tΓ_t^{OMM}` 下降；
- 观察到的波动率 `σ_t` 上升。

经济含义是：short gamma 的做市商在价格上涨时买入、价格下跌时卖出。这是正反馈交易，会放大价格波动。

### 6.4 现实对应和原文例子

原文用 DTCC 交易库重构 FX option 市场中 OMM 的 gamma exposure。结果显示 OMM 通常为 short gamma，因为客户一般是期权净买方，做市商作为流动性提供者持有相反头寸。

原文给出数量例子：当 OMM 的 gamma exposure 约为 `-1000` billion USD 时，EURUSD 波动率增加约 `0.7%`，USDJPY 波动率增加约 `0.9%`。USDJPY 增幅更高，是因为其现货市场流动性低于 EURUSD，市场冲击参数更大。

原文图 2 还用 short call 例子说明：short call 的 delta 随现货价格上升而更负，对冲头寸随价格上涨而增加买入需求，因此局部放大波动。

### 6.5 对我们问题的可用之处

这篇适合补充“衍生品风险不必通过违约或信用风险传染”。证券公司作为期权做市商或结构性产品提供方时，可能为了管理 delta/gamma 而交易基础资产。若很多机构处于相似 gamma 方向，个体风险管理会形成系统性价格反馈。

它可以解释：

```text
衍生品使用 → 动态对冲需求 → 同向交易 → 基础资产价格波动放大 → 系统性风险上升。
```

但它对 CoVaR 的解释不如对 SRISK 直接，因为它更强调系统冲击如何放大个体资产负债表波动。

## 7. Das and Fasen-Hartmann (2025)：CoVaR 与金融网络风险传染

**原文**：*Measuring Risk Contagion in Financial Networks with CoVaR*。已下载：`literature_otc_derivatives/Das_FasenHartmann_2025_CoVaR_Financial_Networks.pdf`。

### 7.1 模型对象

这篇不是衍生品模型，但非常适合把理论机制和 ΔCoVaR 接起来。它用银行-资产二分网络描述风险传染：

- `A={1,...,q}`：银行或金融机构；
- `O={1,...,d}`：资产或风险对象；
- `Z_j`：资产 `j` 的风险；
- `A`：机构-资产邻接矩阵；
- `X=AZ`：金融机构风险向量。

### 7.2 核心公式

机构 `k` 与资产 `j` 连接的概率为：

```math
P(k\sim j)=p_{kj}.
```

资产 `j` 对机构 `k` 的损失影响为：

```math
f_k(Z_j)=1(k\sim j)W_{kj}Z_j.
```

矩阵形式为：

```math
X=AZ.
```

其中 `X` 是机构层面的损失向量。资产风险 `Z` 被设定为重尾分布，并通过 copula 描述尾部依赖。

CoVaR 的基本思想是：给定 `Y_2` 处在尾部状态，`Y_1` 的条件尾部风险是多少。原文研究：

```math
CoVaR_{\upsilon g(\gamma)\mid \gamma}(Y_1\mid Y_2).
```

在独立和完全依赖的例子中，若 `Y_1,Y_2` 服从 Pareto 分布：

完全依赖时：

```math
CoVaR_{\upsilon|\gamma}(Y_1|Y_2)
=VaR_{\upsilon\gamma}(Y_1)
=\upsilon^{-1/\alpha_1}VaR_\gamma(Y_1).
```

独立时：

```math
CoVaR_{\upsilon\gamma|\gamma}(Y_1|Y_2)
=VaR_{\upsilon\gamma}(Y_1)
=\upsilon^{-1/\alpha_1}VaR_\gamma(Y_1).
```

原文进一步定义 Extreme CoVaR Index。如果存在函数 `g(γ)`，使得：

```math
CoVaR_{\upsilon g(\gamma)\mid \gamma}(Y_1|Y_2)
=O(VaR_\gamma(Y_1)),\quad \gamma\downarrow0,
```

且 `g(t^{-1})∈RV_{-β}`，则：

```math
ECI(Y_1|Y_2)=\beta^{-1}.
```

在 regular variation 条件下：

```math
ECI(Y_1|Y_2)=\frac{\alpha_1}{\alpha_2-\alpha_1}.
```

### 7.3 传染和放大机制

这篇将风险传染理解为尾部条件依赖：当一个机构或风险实体进入尾部状态，另一个机构的尾部损失是否同步变大。

网络结构通过 `X=AZ` 进入 CoVaR：

```text
共同资产持有或共同风险因子 → 机构损失向量 X 相关
→ 某机构 distress 条件下，系统或其他机构的尾部风险上升。
```

### 7.4 现实对应

原文图示引用了墨西哥金融系统和中国银行共同资产网络。对应到你们的衍生品问题，可以把 `Z` 理解为基础资产风险、利率风险、信用风险或衍生品参考风险因子；`A` 则是证券公司通过现货和衍生品获得的风险暴露矩阵。

### 7.5 对我们问题的可用之处

这篇适合把模型和 ΔCoVaR 接起来。若衍生品对冲降低证券公司与系统共同风险因子的相关尾部暴露，则 ΔCoVaR 可能下降。若衍生品增加共同因子暴露或 tail dependence，则 ΔCoVaR 上升。

它提醒我们：

```text
CoVaR 度量的是条件尾部联动，不等于机构自身危机脆弱性。
```

这对解释 SRISK 和 ΔCoVaR 方向不同非常重要。

## 8. Danielsson and Shin (2002), Danielsson-Shin-Zigrand (2013)：内生风险和风险管理反馈

**原文**：

- *Endogenous Risk*。已下载：`literature_derivatives_broad/Danielsson_Shin_2002_Endogenous_Risk.pdf`。
- *Endogenous and Systemic Risk*。已下载：`literature_derivatives_broad/Danielsson_Shin_Zigrand_2013_Endogenous_and_Systemic_Risk.pdf`。

### 8.1 模型对象

这两篇的核心思想是：金融风险不是单纯外生冲击，而是市场参与者对冲击的反应内生放大的结果。原文用“Millennium Bridge”类比说明：个体为保持平衡而同步调整，反而使桥晃动更剧烈。

在金融市场中，对应机制是：

```text
价格下跌 → 风险约束更紧 → 机构卖出资产或降低敞口
→ 价格进一步下跌 → 风险约束进一步收紧。
```

这与衍生品相关，因为衍生品通常伴随 VaR、保证金、对冲、止损和风险限额管理。

### 8.2 核心表达

2002 年文章没有提供一个单一简洁方程模型，但给出非常清楚的反馈链条：

```text
Margin Calls ⇒ Unwind Leveraged Trades
       ↑                  ↓
   Distress  ⇐    Adverse Price Move
```

2013 年文章将内生风险表述为 perceived risk 到 actual risk 的 fixed point：当市场参与者认为风险上升时，他们采取的行动会使真实波动上升。

原文还强调，在资本充足时，金融机构是风险吸收者；资本不足时，风险约束绑定更紧，金融机构必须减持风险资产，从而放大市场压力。

### 8.3 传染和放大机制

内生风险模型的放大链条是：

```text
外生冲击只是种子；
真正的大波动来自系统内部的反馈规则。
```

这些规则包括：

- 风险管理模型；
- VaR 约束；
- 盯市损失；
- 杠杆约束；
- 保证金规则；
- 动态对冲。

原文特别指出，同质化行为和相似模型会使机构同步行动。风险看似被个体管理，实际上被系统放大。

### 8.4 现实例子

Danielsson and Shin (2002) 讨论了：

- 1987 年股灾中的 portfolio insurance；
- 1998 年 LTCM 危机；
- 1998 年美元兑日元剧烈波动。

在 LTCM 例子中，原文强调高杠杆和 widespread trades 导致不利价格变动触发平仓，平仓进一步强化不利价格变动。

### 8.5 对我们问题的可用之处

这类文献适合作为总框架：

```text
衍生品不是风险的唯一来源，但衍生品使机构拥有更高杠杆、更复杂风险管理规则和更强动态调整需求。
```

在你们的理论里，可以把它作为高层机制：

- 对冲降低局部风险，因此可能降低 ΔCoVaR；
- 但对冲、杠杆和风险限额共同形成反馈规则，系统压力下放大资本缺口，因此 SRISK 上升。

## 9. BIS (2023)：保证金、债务容量与系统性风险

**原文**：Aramonte, Schrimpf and Shin, *Margins, Debt Capacity, and Systemic Risk*。已下载：`literature_derivatives_broad/BIS_2023_Margins_Debt_Capacity_Systemic_Risk.pdf`。

### 9.1 模型对象

这篇研究保证金和债务容量。虽然你们当前设定不打算把保证金作为主机制，但这篇对宽口径理解衍生品放大很有用。原文明确说，系统性风险不必以破产为前提；杠杆、保证金和风险承担能力变化也能传播压力。

### 9.2 核心机制

原文提出两个特征：

1. **杠杆的递归性**：一个投资者的债务是另一个投资者的资产和抵押品，因此更高杠杆会生成更多可抵押资产，进一步支持更高杠杆。
2. **deleveraging 和 dash for cash 是一体两面**：保证金普遍上升时，投资者从高保证金、高风险资产转向低保证金、现金类资产。

原文说明保证金 `margin` 可以理解为：

```text
抵押融资中的 haircut；
或为维持未完全出资的衍生品敞口而向交易对手提交的资本。
```

可获得杠杆约等于保证金比例的倒数：

```math
Leverage \approx \frac{1}{margin}.
```

### 9.3 公式例子

在长短仓组合例子中，原文给出最优持仓的一般形式，并在等相关结构下得到资产 `i` 的持仓：

```math
y_i
=
\frac{\kappa}
{\alpha(z^2+Ncz)\sqrt{\mu^\top\Sigma^{-1}\mu}}
\left(
z\mu_i+c\sum_{k\ne i}(\mu_i-\mu_k)
\right).
```

当 `z→0` 时，相关系数 `ρ=c/(c+z)→1`，长短仓规模会变得很大。原文用这个例子说明：相关性很高时，微小价差交易会诱发高度杠杆化头寸。

### 9.4 现实例子

原文讨论了 2020 年 3 月美国国债市场压力。对冲基金进行 Treasury basis trade：买入较便宜的现券，做空较贵的期货。交易本身价差很小，因此需要高杠杆。疫情冲击后波动率上升、期货保证金上升，投资者被迫平仓，进一步加剧市场流动性失衡。

原文还提到，2020 年 2 月初至 3 月中旬，CCP 要求的初始保证金增加幅度很大，成为系统压力的一部分。

### 9.5 对我们问题的可用之处

如果严格不讨论保证金，这篇不应作为主模型。但它有两个可借鉴点：

- 合成杠杆会让小价差或低波动交易累积成巨大系统敞口；
- 系统性风险可以通过 risk-taking capacity 传播，而不必通过违约链条。

这些思想可以改造成无保证金 OTC 场景：保证金约束换成资本约束、风险限额或无抵押应收款回收风险。

## 10. Stulz (2010) 与 ESMA/FSB 案例：衍生品风险的现实图景

### 10.1 Stulz (2010)：CDS 与金融危机

**原文**：*Credit Default Swaps and the Credit Crisis*。已下载：`literature_derivatives_broad/Stulz_2010_Credit_Default_Swaps_and_the_Credit_Crisis.pdf`。

Stulz 不是形式化模型，但适合作为现实背景。文章强调 CDS 既能转移信用风险，也可能在风险集中、对手方失败和监管资本套利中放大系统性风险。它对你们有用的地方是平衡表述：不能简单说 CDS 必然有害，也不能说 CDS 只是保险。

### 10.2 ESMA (2022)：Archegos 的 total return swaps

**原文**：*Leverage and Derivatives: The Case of Archegos*。已下载：`literature_derivatives_broad/ESMA_2022_Leverage_Derivatives_Archegos.pdf`。

Archegos 通过 total return swaps 获得股票合成敞口。TRS 使其不必直接持有股票，就能获得股票价格收益和损失。多个 prime brokers 分别看到的是局部敞口，系统层面的集中度和合成杠杆更高。

现实机制是：

```text
TRS 合成持仓 → 股票价格下跌 → 交易对手要求降低风险/平仓
→ 大量抛售基础股票 → 价格进一步下跌
→ 交易对手银行承受损失。
```

这个案例说明，衍生品可以隐藏和放大集中敞口。

### 10.3 FSB (2025)：NBFI 杠杆

**原文**：*Leverage in Non-bank Financial Intermediation*。已下载：`literature_derivatives_broad/FSB_2025_Leverage_in_NBFI.pdf`。

FSB 把衍生品视为 NBFI 合成杠杆的重要来源。它对你们的意义是现实分类：证券公司、基金、对冲基金和其他非银机构通过衍生品获得经济敞口，风险可能不充分反映在传统资产负债表规模中。

## 11. 综合比较：哪些模型最适合你们？

### 11.1 按机制分类

| 机制 | 代表模型 | 核心公式/对象 | 适合解释 |
|---|---|---|---|
| 状态依赖应收/应付 | Cont and Minca | `X=eΔMtM+Σm^(k)ΔS_k` | OTC 合约现金流传染 |
| 对冲 vs 投机 | Leduc et al.; Heise and Kuehn | covered CDS rewiring; naked CDS new edge | 衍生品使用目的差异 |
| 三方/多方相互作用 | Heise and Kuehn | `J_ijk`, `K^k_ij` | CDS 不同于普通债务边 |
| 中介链条 | Farboodi | `L_α(i_j;n)`、中介收益 | dealer 为何形成核心-边缘结构 |
| 合成杠杆和火售 | Caccioli et al.; ESMA | `λ_i=A_i^0/E_i^0`，`p_j→p_j f_j(x_j)` | 系统冲击下资本缺口放大 |
| 动态对冲反馈 | Anderegg et al. | `σ_t=ν/(1+βhNS_tΓ_t)` | 衍生品头寸管理放大波动 |
| 条件尾部传染 | Das and Fasen-Hartmann | `X=AZ`, CoVaR, ECI | ΔCoVaR 的理论接口 |
| 内生风险 | Danielsson-Shin-Zigrand | 风险约束-价格反馈 | 传染不必依赖破产 |

### 11.2 对你们理论最有用的组合

我建议后续理论不直接套单篇文献，而是组合三层结构：

第一层：**衍生品改变风险暴露**  
用 Leduc et al. 和 Heise-Kuehn 的思想区分对冲与投机：

```text
对冲型衍生品：转移既有风险；
投机型衍生品：创造额外风险边或额外状态依赖敞口。
```

第二层：**OTC 合约把风险转化为状态依赖应收/应付**  
用 Cont-Minca 的 `X` 矩阵：

```math
X=X(\text{基础资产冲击},\text{衍生品头寸},\text{市场状态}).
```

第三层：**系统性风险是传染和放大，不只是违约**  
用 Caccioli、SNB 和 Danielsson-Shin：

```text
合成杠杆 → 资本缺口放大；
动态对冲 → 价格波动放大；
中介链条/critical receivables → 合约现金流传染；
共同尾部暴露 → CoVaR 变化。
```

### 11.3 与 SRISK 和 ΔCoVaR 的关系

现在可以更有理论基础地解释你们的实证发现：

```text
衍生品使用可能降低 ΔCoVaR：
如果证券公司通过衍生品对冲或转移原始风险，
它自身 distress 对系统组合的直接尾部影响下降。
```

但同时：

```text
衍生品使用可能提高 SRISK：
因为衍生品带来合成杠杆、状态依赖损益、对冲失败风险、
中介链条中的关键现金流，以及系统冲击下的价格反馈。
这些机制在系统性下跌时放大证券公司的资本缺口。
```

换句话说，二者不是矛盾，而是捕捉了不同方向：

```text
ΔCoVaR：个体 distress 如何传给系统；
SRISK：系统 distress 如何压到个体资本缺口。
```

衍生品可以同时降低前者、提高后者。

## 12. 后续建模可选路线

### 路线 A：Cont-Minca 简化模型

构建一个证券公司 `i`、系统组合 `S` 和交易对手 `j` 的简化模型。令：

```math
\Pi_i=R_i+\theta_i D(F),
```

其中 `R_i` 是基础资产收益，`D(F)` 是衍生品随系统因子 `F` 变化的损益，`θ_i<0` 表示对冲，`θ_i>0` 表示投机或卖保护。再定义状态依赖应收/应付矩阵 `X(F)`，研究系统冲击 `F` 下降时 `i` 的资本缺口如何变化。

优点：最贴合无抵押 OTC 场景。

### 路线 B：Leduc-Heise 对冲/投机模型

将衍生品使用分为 covered 和 naked 两类。covered 改变有效敞口：

```math
L^{eff}=L-\text{hedged exposure}+\text{transferred exposure}.
```

naked 增加新边：

```math
L^{eff}=L+\text{new synthetic exposure}.
```

优点：现实解释清楚，最适合处理“证券公司是对冲还是投机”。

### 路线 C：合成杠杆 + CoVaR 接口模型

将衍生品看作改变机构对系统因子的暴露：

```math
X_i=a_iZ+\theta_i b_iZ+\epsilon_i.
```

若 `θ_i` 对冲了共同因子，`CovTail(X_i,X_S)` 下降，ΔCoVaR 下降；但若 `θ_i` 增加尾部损失或资本缺口项，SRISK 上升。

优点：最容易接两个实证指标。

### 路线 D：动态对冲反馈模型

若样本中的证券公司有明显做市商属性，可引入：

```math
\sigma_t=\frac{\nu}{1+\beta hNS_t\Gamma_t}.
```

证券公司衍生品头寸的 gamma 暴露影响系统波动率和自身资本缺口。

优点：能解释“衍生品如何放大市场波动”，但需要有足够现实依据。

