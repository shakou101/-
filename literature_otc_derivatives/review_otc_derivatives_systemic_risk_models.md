# 场外衍生品与系统性风险理论模型文献综述

## 一、检索结论

围绕“无抵押、无保证金的场外衍生品如何造成系统性风险”这个问题，已有文献中最可用的模型不是传统 Eisenberg-Noe 清算模型，而是三类模型：

1. **衍生品或 CDS 合约网络模型**：把衍生品损益视为随状态变化的双边应收/应付，研究对手方信用风险如何沿网络传染。
2. **风险转移与 intermediation chain 模型**：强调 OTC 市场中的中介链条、核心-边缘结构和风险集中，适合解释“对冲可能降低直接外溢，但增加间接脆弱性”。
3. **CoVaR / common asset / tail-dependence 模型**：不一定专门研究衍生品，但可用于把系统性风险度量和理论机制接起来。

对你们文章最有用的模型是 **Cont and Minca (2014)**、**Heise and Kuehn (2012)**、**Farboodi (2021)** 和 **Das and Fasen-Hartmann (2025)**。它们分别提供了：状态依赖应收款网络、CDS 作为额外传染渠道、内生核心-边缘对手方网络，以及 CoVaR 与网络传染的理论接口。

## 二、最可用的理论模型

### 1. Cont and Minca (2014)：OTC 衍生品的 contingent cash flow 网络

这篇是最接近你们问题的文献。作者明确研究 OTC CDS 的系统性风险，并将 CDS 和其他 OTC 衍生品产生的 **contingent cash flows** 建模为一个多层网络。模型能够同时容纳 gross exposure、net exposure、核心-边缘结构和交易商异质性。

它的关键贡献不是简单说“网络中某个节点破产导致其他节点破产”，而是提出 **critical receivables**：如果一家机构依赖某笔应收款来履行自己的付款义务，那么这条边就是关键应收。压力情景下，衍生品市值变化会使这些应收/应付关系变得关键，进而形成传染链条。

对你们的启发：

- 可以把无抵押 OTC 衍生品理解为“未覆盖的状态依赖应收款”。
- 衍生品风险的核心不是保证金，而是市场冲击后合约价值变化带来的应收/应付暴露。
- 系统性风险来自应收款链条上的履约能力下降，而不必假设每一步都是正式破产。
- 模型中的 intermediation chains 很适合描述证券公司作为中介或交易商时的风险传递。

局限：

- 原文仍然强调流动性冲击和 clearing，对你们来说需要弱化保证金/抵押品部分。
- 它更像网络压力测试模型，不直接对应 SRISK。

### 2. Heise and Kuehn (2012)：CDS 作为额外信用传染渠道

这篇研究 CDS 如何改变信用传染结构。核心发现是：CDS 会创造额外传染渠道，使系统在经济压力时期更不稳定。尤其当银行因为购买 CDS 保护而扩大贷款组合时，即使“完全对冲”，系统层面的大损失和高违约率概率仍会提高。

对你们的启发：

- 这篇能支持“对冲不等于消除系统性风险”的论点。
- 衍生品可能在个体层面降低原始资产风险，但在系统层面增加合约网络的传染路径。
- 它可以帮助区分“对冲型使用”和“投机/扩张型使用”：对冲如果伴随更大的风险承担或资产扩张，仍可能放大系统风险。

局限：

- 主要针对 CDS 和信用风险网络，不是一般 OTC 衍生品。
- 传染结果偏向违约率和大损失概率，仍需转化为你们的指标语言。

### 3. Farboodi (2021)：内生对手方网络与过度互联

Farboodi 的模型研究金融中介如何在债务融资下自愿暴露于对手方风险，并内生形成核心-边缘网络。核心结论是：金融机构为了获取中介收益，会过度连接，从而产生过度系统性风险。

对你们的启发：

- 这篇适合解释“为什么证券公司会使用 OTC 衍生品并形成系统性风险”，而不是只解释冲击发生后的传染。
- 可以为现实场景提供微观基础：证券公司使用衍生品并非单纯为了对冲，也可能为了中介利润、扩张业务、承担交易对手风险。
- 内生核心-边缘结构可以解释为什么同样的衍生品头寸，对核心机构和外围机构的系统性含义不同。

局限：

- 原模型不是专门为 SRISK 或 ΔCoVaR 设计。
- 需要把“债务融资银行的对手方风险”转译成“证券公司 OTC 衍生品合约中的未抵押信用敞口”。

### 4. Das and Fasen-Hartmann (2025)：用 CoVaR 度量网络中的风险传染

这篇直接研究金融网络中的 CoVaR。作者用金融机构和资产的二分图模型，结合重尾分布和 copula 依赖结构，推导 CoVaR 的渐近行为，并提出 Extreme CoVaR Index。

对你们的启发：

- 它提供了 CoVaR 和“风险传染”之间的理论连接。
- 如果你们想解释 ΔCoVaR 为什么可能下降，可以借用它的方向：CoVaR 衡量的是某个风险实体处于尾部状态时，系统条件风险如何变化。
- 它更适合接指标，不适合单独解释 OTC 衍生品的风险来源。

局限：

- 不专门研究无抵押 OTC 衍生品。
- 主要是尾部依赖和资产网络，不是对手方信用敞口网络。

## 三、重要但需要谨慎使用的文献

### 5. Nanumyan, Garas and Schweitzer (2015)

这篇重构美国 OTC 衍生品市场的对手方风险网络，发现风险集中在少数核心银行。它对你们的现实描述很有用：OTC 衍生品并不是均匀分散风险，而是可能形成核心机构承担大量对手方风险的结构。

局限是它偏实证网络重构，不提供一个可以直接推导命题的简洁理论模型。

### 6. Leduc, Poledna and Thurner (2017)

这篇用 agent-based model 和 DebtRank 研究 CDS 如何改变系统性风险。它的优点是明确承认 CDS 合约既可能增加也可能减少系统性风险，并提出按系统性贡献征收附加费。

对你们很有启发的一点是：**不是所有衍生品合约都同方向影响系统性风险**。有的合约降低风险，有的合约提高风险，这和你们要讨论的“两面性”一致。

局限是模型较复杂，且依赖 DebtRank 和 agent-based 模拟，不适合作为论文里简洁理论模型的直接基础。

### 7. Caccioli, Shrestha, Moore and Farmer (2014)

这篇不是衍生品模型，而是 common asset holdings 传染模型。它的价值在于说明系统性风险还可以通过共同资产和价格反馈传播，而不是只靠债务违约网络。

如果你们不打算讨论资产抛售或价格反馈，这篇只能作为“EN 模型之外还有其他传染渠道”的背景文献。

### 8. Duffie, Li and Lubke (2010)

这篇是 OTC 衍生品市场基础设施的政策性综述。它清楚说明 OTC 合约同时暴露于基础资产表现和对手方违约风险，并指出当大规模衍生品组合的失败给交易对手带来损失时，对手方信用风险会上升为系统性风险。

它适合作为机制背景引用，但不是理论模型。

### 9. Bank of England (2016)

这篇用 CDS 数据做导向性研究，适合补充现实背景：监管者和央行确实把衍生品市场中的网络结构、集中度和风险传染作为系统性风险问题处理。

### 10. Puliga, Caldarelli and Battiston (2014)

这篇用 CDS spread time series 构造网络并用 Group DebtRank 做压力测试。它对“用网络方法度量 CDS 系统性风险”有帮助，但与你们的问题隔了一层：它从价格序列相关性构造网络，而不是从真实 OTC 合约应收/应付出发。

## 四、对你们文章的模型选择建议

我建议不要直接套 EN 模型，也不要直接套 DebtRank。更合适的是构造一个简洁模型，综合 Cont-Minca 和 Farboodi 的思路：

1. 证券公司持有基础资产，并选择 OTC 衍生品头寸。
2. 衍生品头寸可以是对冲型，也可以是投机/扩张型。
3. OTC 衍生品无抵押、无保证金，因此市值变化形成状态依赖的对手方信用敞口。
4. 当市场状态恶化时，衍生品敞口内生扩大；亏损方资本下降，履约能力下降；盈利方的应收款回收价值下降。
5. 风险通过合约应收/应付链条传染，并因网络集中、杠杆或中介链条而放大。

这样可以自然得到两个方向：

- **系统冲击个体**：市场下跌使衍生品损失或对手方应收减值扩大，证券公司资本缺口上升。这一侧更接近 SRISK。
- **个体冲击系统**：如果衍生品用于对冲，个体 distress 对系统资产组合的直接冲击可能下降；但如果个体处于核心中介位置或承担投机头寸，则对手方信用链条可能放大外溢。这一侧更接近 ΔCoVaR。

因此，理论主线可以不是“衍生品必然增加或降低系统性风险”，而是：

**无抵押 OTC 衍生品通过风险转移降低部分直接市场风险，但通过状态依赖的对手方信用敞口和中介链条创造新的传染渠道。其系统性影响取决于衍生品使用动机、机构网络位置和冲击方向。**

## 五、已下载原文

已下载到 `literature_otc_derivatives/`：

- `Cont_Minca_2014_Credit_Default_Swaps_and_Systemic_Risk.pdf`
- `Heise_Kuehn_2012_Derivatives_and_Credit_Contagion.pdf`
- `Farboodi_2021_Intermediation_and_Counterparty_Risk.pdf`
- `Das_FasenHartmann_2025_CoVaR_Financial_Networks.pdf`
- `Nanumyan_Garas_Schweitzer_2015_Network_of_Counterparty_Risk.pdf`
- `Leduc_Poledna_Thurner_2017_Systemic_Risk_CDS.pdf`
- `Caccioli_Shrestha_Moore_Farmer_2014_Asset_Based_Contagion.pdf`
- `Duffie_Li_Lubke_2010_OTC_Derivatives_Market_Infrastructure.pdf`
- `Bank_of_England_2016_Systemic_Risk_in_Derivatives_Markets.pdf`
- `Puliga_Caldarelli_Battiston_2014_CDS_Networks_and_Systemic_Risk.pdf`

找到但未自动下载成功：

- Markose (2012), *Systemic Risk from Global Financial Derivatives*, IMF Working Paper. IMF 直连 PDF 返回 Access Denied，但 IMF 页面可访问。
- Markose, Giansante and Shaghaghi (2012), *Too Interconnected to Fail Financial Network of US CDS Market*. CiteSeerX 直连 PDF 连接中断。

## 六、参考入口

- Cont and Minca (2014), SSRN: https://ssrn.com/abstract=2487947
- Cont and Minca (2014), Newton Institute PDF: https://api.newton.ac.uk/website/v0/events/preprints/NI14069
- Heise and Kuehn (2012), arXiv: https://arxiv.org/abs/1202.3025
- Leduc, Poledna and Thurner (2017), arXiv: https://arxiv.org/abs/1601.02156
- Nanumyan, Garas and Schweitzer (2015), arXiv: https://arxiv.org/abs/1506.04663
- Das and Fasen-Hartmann (2025), arXiv: https://arxiv.org/abs/2309.15511
- Duffie, Li and Lubke (2010), NY Fed Staff Report: https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr424.pdf
- Farboodi (2021), NBER: https://www.nber.org/papers/w29467
- Bank of England (2016): https://www.bankofengland.co.uk/-/media/boe/files/financial-stability-paper/2016/systemic-risk-in-derivatives-markets-a-pilot-study-using-cds-data.pdf
- Puliga, Caldarelli and Battiston (2014), Scientific Reports: https://www.nature.com/articles/srep06822
- Markose (2012), IMF: https://www.imf.org/en/publications/wp/issues/2016/12/31/systemic-risk-from-global-financial-derivatives-a-network-analysis-of-contagion-and-its-40130
