# 中国公司还能租海外算力吗？四条出路

Edward Jing · 2026-12-14 · [Original](https://www.edwardjing.com/can-chinese-companies-rent-compute-overseas/)

Chinese Enterprises and Global Capital in the AI Era

Edward Jing（景律师）｜2026-12-14｜栏目：AI 时代的中国企业全球资本化

**能租，但不能照旧租。** 美国 2026 年 11 月 19 日生效的新规，把芯片管制延伸到了美国境外数据中心的远程算力；超过门槛，供应方要先拿到许可，逐案审批，能否拿到没有把握。先看三件事：机房在哪里；你的总部和最终母公司在哪里（中国内地、香港、澳门都在范围内）；这个机房给这类公司的算力总量有多大。

**门槛是多少？** 总算力（TPP）超过 1200 万，大约相当于 760 块 H100。注意：按一个或一组互联机房向所有受限公司提供的总量算，不是只算你一家。这个门槛以下也不意味着就可以通过英伟达的尽职调查。

## 四条出路

### 1. 只做“通电的壳”（powered shell）

**适合谁**：手里有地、电、机房，不想碰芯片的。

**怎么办**：只提供场地和电力，不拥有、不分配芯片。按目前律所解读，这类运营方本身不需要申请该许可，但要配合上游做客户尽调。

**第一步**：查租户的总部和最终母公司，把随时配合核查写进合同。

### 2. 手里有芯片的，转向欧美客户

**适合谁**：已经买了 GPU、原来主要租给中国客户的。

**怎么办**：把算力转给不受限的客户。

**第一步**：盘一遍现有客户和收入，算清换客户后的价格和空置期。

### 3. 重新安排融资协议

**适合谁**：靠贷款或融资租赁买芯片、靠租金还款的。

**怎么办**：趁还没违约，和资金方重谈还款来源和期限。

**第一步**：查贷款协议里的合规承诺、违法情形、重大不利变化和收入质押条款。

### 4. 换一种方式用算力

**适合谁**：要用算力，不一定要自己租卡的。

**怎么办**：评估直接购买模型调用（token）。新规以芯片为抓手，目前解读没有写明模型接口是否在内，以后也可能扩大。（需要持续的动态观察）

**第一步**：确认服务商是否向你所在地区提供服务，以及数据出境要求。

**英伟达改租赁，是不是就能租了？** 不是一回事。黄仁勋 12 月 10 日宣布，给海外区域云商的系统由英伟达保留所有权，目的是防走私。它改变的是云商怎么拿到芯片，没有取消对客户的限制。

## 时间表

| 日期 | 事项 |
| --- | --- |
| 2026-11-19 | 新规生效 |
| 2026-12-10 | 英伟达宣布对海外区域云商改租赁 |
| 2027-01-19 | 公众意见截止 |
| 2027-02-17 | 已在服务受限公司的数据中心取得许可的期限（自生效日起 90 天） |

## 常见问题

**中国公司在新加坡或香港的机房租算力，受不受限？**

受。限制针对美国境外的数据中心。公司总部或最终母公司在中国内地、香港、澳门的，超过门槛就需要许可。

**用量很小，是不是就没事？**

不一定。门槛按机房向受限公司提供的总量计算。签约前要问供应方：这个机房的总量是否超过门槛，有没有许可。

**已经签了的算力合同怎么办？**

先问供应方 2027 年 2 月 17 日前能否取得许可。再看合同有没有写清：因管制无法履行时谁可以解除、预付款退不退、客户核查怎么配合。

## 来源

[美国联邦公报：Addressing Remote Access to Advanced Semiconductors（91 FR 74970）](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm)

[Kirkland & Ellis 解读](https://www.kirkland.com/publications/kirkland-alert/2026/11/bis-closes-the-remote-access-gap)

[Sidley Austin 解读](https://www.sidley.com/en/insights/newsupdates/2026/11/new-export-controls-on-advanced-chips-close-remote-compute-access-loopholes-five-key-takeaways)

[路透社分析：英伟达由售转租](https://wncy.com/2026/12/11/analysis-nvidia-trades-chip-sales-for-rentals-taking-on-risks-of-aging-hardware/)

本文是一般信息，不构成法律意见。All rights reserved; quotation with attribution welcome.

## Can Chinese Companies Still Rent Compute Overseas? Four Ways Forward

Edward Jing | 14 December 2026

**Yes, but not on the old terms.** A US rule effective 19 November 2026 extends chip controls to remote compute at data centres outside the United States. Above a threshold, a licence is needed, decided case by case, with no certainty of approval. Check three things: where the data centre is; where your company and its ultimate parent are headquartered (mainland China, Hong Kong and Macau are all covered); and how much compute that site provides to such companies.

**The threshold:** more than 12 million TPP in aggregate, roughly 760 H100 chips. It counts everything a site, or a linked group of sites, provides to all covered companies, not just to you. Being below this threshold does not mean you will pass Nvidia's due diligence.

### 1. Be a powered shell only

**For:** owners of land, power and buildings who do not want to handle chips.

**What to do:** provide space and power without owning or allocating chips. On current law-firm readings such operators do not need this licence themselves, but must support their suppliers' customer due diligence.

**First step:** check each tenant's headquarters and ultimate parent, and write into the contract a duty to cooperate with checks at any time.

### 2. If you own the chips, turn to US and European customers

**For:** GPU owners who mainly rented to Chinese customers.

**What to do:** move capacity to customers who are not restricted.

**First step:** review current customers and revenue, and price in the vacancy period.

### 3. Rework the financing

**For:** chips bought with loans or finance leases and repaid from rent.

**What to do:** renegotiate repayment sources and timing before a default occurs.

**First step:** review compliance undertakings, illegality, material adverse change and revenue pledge clauses.

### 4. Use compute differently

**For:** users who need compute but not their own cards.

**What to do:** consider buying model access (tokens). The rule is anchored on chips; the commentary reviewed does not say clearly whether model APIs are covered, and coverage could widen. (This needs ongoing monitoring.)

**First step:** confirm the provider serves your location, and check data-export requirements.

**Does Nvidia's move to renting change this?** No. On 10 December Jensen Huang said Nvidia will keep ownership of systems supplied to overseas regional cloud providers, to counter smuggling. It changes how those providers get chips, not which customers are restricted.

### Key dates

| Date | Event |
| --- | --- |
| 19 Nov 2026 | Rule in force |
| 10 Dec 2026 | Nvidia announces rental model |
| 19 Jan 2027 | Public comments close |
| 17 Feb 2027 | Deadline for data centres already serving covered companies to obtain a licence (90 days) |

### FAQ

**Is a data centre in Singapore or Hong Kong affected?**

Yes. The restriction targets data centres outside the United States. Above the threshold, serving companies headquartered or ultimately owned in mainland China, Hong Kong or Macau needs a licence.

**My usage is small. Am I safe?**

Not necessarily. The threshold counts the site's total for all covered companies. Before signing, ask whether the site is above it and whether it holds a licence.

**What about contracts already signed?**

Ask the provider whether it can obtain a licence by 17 February 2027. Then check who may terminate if controls block performance, whether prepayments are refunded, and how customer checks work.

*General information only, not legal advice. Sources as listed above. All rights reserved; quotation with attribution welcome.*
