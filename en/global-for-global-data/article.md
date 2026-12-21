# Where is your company’s data, who can see it and who decides?

Edward Jing · Global for Global · Part 3 · 21 December 2026

https://www.edwardjing.com/en/global-for-global-data/

[中文版](https://www.edwardjing.com/global-for-global-data/)

In the age of AI, data is both essential infrastructure for a business and one of its most valuable assets.

A company that operates across borders usually holds data in several countries. I look at the rules that govern it through six lenses — national security, sector regulation, personal information, commercial and industrial data, systems and infrastructure, and artificial intelligence. Personal information is only one of the six. Several sets of rules can apply to the same record.

Two questions run through these regimes. Where must the data stay, and on what terms may it cross a border? Who can get to it, and who controls its use? The first remains critical. The second is becoming just as important.

Ask Mr Wang, who runs a smart warehousing business, where his company keeps its data. He has to think for a moment.

There is a good reason for his hesitation. His machines have been sending operating data to servers in Suzhou for years. His Singapore headquarters signs contracts, collects payments and manages customer relationships. Last year the research team moved to Kuala Lumpur, taking its test servers with it. A US trading company serves American warehouse operators. This year he won a warehouse project in the Middle East. The business grew one location at a time. Nobody drew a map at the outset.

Many Chinese companies expand in much the same way. The business comes first. The structure follows. I start with a map, compare the rules in the main markets and then return to the robots to see what each layer means in practice. Management has to comply with the rules in each place and explain how the pieces fit together.

## Six layers of data regulation

People often think first of privacy when they hear the words “data compliance”. The job is much broader. I use six layers to organise a client’s business questions. The legal categories vary by jurisdiction, and the same regulator may have a say at more than one layer.

| Layer | Data or activity | What regulators ask | What the company must decide |
| --- | --- | --- | --- |
| 1 National security | Core data, important data, government data | If leaked or misused, could it harm national security or the public interest? | What must stay local, and what faces cross-border limits |
| 2 Industry | Automotive, finance, energy, industrial and other sector data | Does the sector regulator impose separate requirements? | What needs sector approval, filing or special handling |
| 3 Personal information | Employees, customers, identity, images, location | Is this about an individual, and can it be processed abroad? | What can cross borders, and on what basis |
| 4 Commercial and industrial data | Orders, inventory, production and equipment data; contractual confidentiality | Who owns this data, and who may use it? | Who may use, share and commercialise it |
| 5 Systems and infrastructure | Cloud services, servers, backups, keys, logs and remote access | What security requirements apply to the systems that hold the data? | Who holds administrator rights and controls the system |
| 6 Artificial intelligence | Training, inference, model improvement, generated content | What further requirements apply when data is used in AI? | Which data may be used for AI and later development |

Take a twenty-second video. One of Mr Wang’s robots keeps stopping at the same corner in a warehouse in the Middle East. Engineers in Suzhou want to see what happens just before and after it stops. The team in Kuala Lumpur wants to keep a copy to train the next generation of robots.

The customer’s engineer asks, “We agreed that you could repair the machine. Did we also agree that you could train your robots on our footage?” Each of the six layers raises a question about that clip.

| Layer | Questions about the clip |
| --- | --- |
| National security | Does the footage reveal the layout of a sensitive facility? Is the customer a government body? |
| Industry | Would sector rules on suppliers, maintenance and backups differ between a retailer’s warehouse and an energy facility? |
| Personal information | With faces masked, can a worker still be identified from a badge number, a timestamp and a shift roster? |
| Commercial and industrial data | Stock levels, shelving and dispatch patterns are visible. Who may view, copy, keep and reuse the footage under the contract? |
| Systems and infrastructure | Who can open an account for a colleague abroad, download or restore a backup, or delete an access log? |
| Artificial intelligence | May footage pulled for troubleshooting be used for training? Could the resulting model be sold to this customer’s competitors? |

The map needs at least two entries for the same clip. One records what Suzhou may see for repairs. The other records what Kuala Lumpur may keep for research. Both should identify the safeguards in place.

## What do the main markets regulate at each layer?

I compare China, the United States, Saudi Arabia, the UAE, Singapore and Malaysia below. A separate section considers the EU Data Act. The companion regulatory map covers selected rules in China, the US and the EU. The legal notes at the end explain the limits of the rules discussed here.

### Layer one, national security

China classifies data in three tiers, core data, important data and general data, under national standard GB/T 43697-2024. On 16 November 2026 China’s national technical committee on data standardisation published for comment a series of six national standards on identifying important data: a general part and catalogues for civil aviation, telecoms, industry, aerospace and geographic information. These are consultation drafts and do not replace existing requirements: in industry and information technology, the Ministry of Industry and Information Technology’s 2022 data security measures already require data processors to file their catalogues of important and core data with the local sector regulator.

The US Department of Justice’s Data Security Program covers US government-related data as well as bulk US sensitive personal data, and government-related data has no volume threshold.

Saudi Arabia’s national data management standards use four classification levels, Public, Restricted, Secret and Top Secret. Under version 4 of the Cloud Computing Services Provisioning Regulations, in force since 10 October 2023, registered providers and subscribers may not transfer Saudi government agencies’ data outside the Kingdom unless local law or regulation expressly permits it. Malaysia’s Data Sharing Act 2025 governs sharing between federal public bodies within its scope.

### Layer two, sector regulation

In China, the Ministry of Industry and Information Technology oversees industrial and telecoms data. Eight authorities issued the 2026 automotive data export guidelines on 30 January. The trial measures for the energy sector took effect on 1 July 2026. The financial information services guidelines dated 8 June 2026 use numerical thresholds to identify important data. One example is a dataset of basic information on at least 10 million individual users held by a financial information service provider. That figure serves a different purpose from the transfer thresholds below.

The UAE central bank requires payment service providers covered by its retail payment rules to store payment data in the UAE. Saudi Arabia has specific localisation requirements in areas such as finance and cloud computing. The US, Singapore and Malaysia also have sector rules beyond the scope of this article.

### Layer three, personal information

China devotes a chapter of its Personal Information Protection Law to overseas transfers. Under the 2024 cross-border data rules, the usual thresholds below apply to organisations that do not operate critical information infrastructure, where no important data is involved and no exemption or special regime applies. Count individuals cumulatively from 1 January each year.

For non-sensitive personal information alone, transfers covering fewer than 100,000 people are exempt from the three transfer procedures. From 100,000 to fewer than one million, the usual route is a standard contract or certification. At one million or more, a security assessment is required.

Sensitive personal information has no exemption based on volume alone. Below 10,000 people, a standard contract or certification is generally required. At 10,000 or more, a security assessment is required. Where both categories are present, check first whether either assessment threshold is met. Other privacy obligations continue to apply even if all three procedures are waived.

The US Department of Justice’s Data Security Program took effect on 8 April 2025. It regulates certain transactions by US persons that give countries of concern, including China (Hong Kong and Macao included), or covered persons access to US government-related data or bulk US sensitive personal data. The transactions include data brokerage and certain vendor, employment and investment agreements.

Ownership, place of incorporation or principal place of business can bring an entity within the definition. It can also cover certain foreign employees and contractors, foreign individuals primarily resident in a country of concern and designated persons. The corporate group exemption is limited to qualifying administrative or ancillary operations, such as payroll, tax and risk management. Common ownership alone will not do.

Saudi Arabia’s Personal Data Protection Law took effect in September 2023. Its August 2024 transfer rules call for a permitted purpose and applicable safeguards. The UAE’s Federal Decree-Law No. 45 of 2021 took effect in January 2022. Check the scope and implementing rules for the project. Section 26 of Singapore’s Personal Data Protection Act generally requires comparable protection abroad. Malaysia removed the statutory mechanism for ministerial designation of destinations on 1 April 2025. Its guidelines of 29 April 2025 require records of transfers.

### Layer four, commercial and industrial data

China exempts data generated in international trade, cross-border manufacturing and similar activities from the three transfer procedures if the data contains neither personal information nor important data. Saudi Arabia’s national data management office also issues instruments on non-personal data managed by public bodies, including classification and sharing. The EU Data Act raises a further question. When must a business share data? The most common constraint at this layer is contractual: confidentiality terms in customer contracts and agreed data locations.

### Layer five, systems and infrastructure

China’s amended Cybersecurity Law has applied since 1 January 2026.

Key provisions of Singapore’s Cybersecurity (Amendment) Act took effect on 31 October 2025, and the provisions on entities of special cybersecurity interest took effect on 30 October 2026, requiring designated entities to report prescribed incidents. Singapore’s Digital Infrastructure Act, covering cloud services and data centres, was passed by Parliament on 7 October 2026, with the commencement date to be set by ministerial notice.

Malaysia’s Cyber Security Act took effect on 26 August 2024 and requires national critical information infrastructure entities to carry out a risk assessment every year and an audit every two years.

Under Saudi cloud rules, Saudi government agency data generally stays in the Kingdom, subject to express exceptions. Where transfer, storage or processing overseas is permitted, a registered provider must clearly inform the subscriber in advance and obtain consent. The National Cybersecurity Authority has its own essential and cloud controls. For UAE cloud projects, check the location requirements for the specific customer and sector.

The US Data Security Program requires restricted transactions to meet security requirements set by the cybersecurity agency CISA.

### Layer six, artificial intelligence

China’s rules on labelling AI-generated and synthetic content took effect on 1 September 2025. The duties to use visible and embedded labels depend on the service and content. Interim measures on AI services that simulate human interaction took effect on 15 July 2026. The State Council’s 2026 legislative plan calls for comprehensive AI legislation. The National People’s Congress Standing Committee has also included legislative research on AI in its programme.

Singapore’s Cyber Security Agency issued guidelines on securing AI systems in 2024. Malaysia released voluntary guidelines on AI governance and ethics in September 2024 and launched its National AI Office that December. Saudi Arabia’s guidance on generative AI for government agencies emphasises transparency.

## Where must data stay, and who can access it?

Localisation requirements remain strong. Some jurisdictions require government data, important data or payment records to stay in the country or impose strict conditions on transfers. At the same time, regulators increasingly ask who can open, retrieve, download or export a file.

China’s cyberspace regulator gives a useful example. A file can stay on a server in Suzhou and still come within the outbound transfer guidance if colleagues in Singapore or Kuala Lumpur can retrieve it from abroad. Whether the transfer needs a security assessment is a separate question.

The US Data Security Program also looks at access. Can an employee, supplier or investor reach a covered dataset? Saudi cloud rules ask whether a transfer is permitted and whether the subscriber has consented. Singapore and Malaysia also look at the protection available after transfer, each with its own conditions and exceptions.

Each jurisdiction has reasons to protect its people and its security. In due diligence, four questions often tell me more about an overseas company’s independence than the address of its server room. Who has administrator rights? Who can export the data? Who holds the logs? Who handles an incident? That is what independence, the subject of the opening article in this series, means for data.

## How do the six layers apply to Mr Wang’s business?

A review confined to personal information would miss much of what his company needs to manage.

| Data | Main layers | What to look at |
| --- | --- | --- |
| Robot operating data: positions, loads, fault logs | 4 and 5 | Usually no personal information. Whether it counts as important data in industry depends on the Ministry’s measures, the industrial identification guidance and sector catalogues; important data already identified has to be filed, and the new national catalogues are still out for comment. |
| Customers’ inventory and orders | 4, partly 3 | Bound by the customer contract. Where they carry recipients’ names and addresses, they also fall into layer 3. |
| Camera footage and employee records | 3 | Whether it is sensitive personal information has to be checked against each jurisdiction’s definition. |
| Servers and the cloud | 5 | Where they sit, who operates them and whether they can be accessed remotely depend on local cloud and cybersecurity rules. |
| Scheduling algorithms and AI features | 6 | Also connected to the technology export controls in the second article of this series. |
| The Middle East project | 1 and 5 | For a government or public-sector customer, check which localisation rules and exceptions apply first. |

The emphasis changes by industry. A chipmaker’s design files and process data may raise both national security and technology export questions. In China, check the technology export rules. In the US, releasing technology or source code subject to the Export Administration Regulations to a foreign person in the US may constitute a deemed export.

A customer’s design files also carry confidentiality obligations under layer four. For Chinese chip manufacturing data, check the industrial identification guidance and applicable catalogues to see whether the data qualifies as important. Automotive, financial and energy companies have their own rules under layer two. These are examples, and the list varies by sector.

## Mr Wang’s global data map

Here is one way Mr Wang could divide responsibilities. The customer, the contract and the law all matter. Two projects in the same country can call for different arrangements.

| Location | Possible role | Example of a data arrangement | What to check separately |
| --- | --- | --- | --- |
| Suzhou, China | Equipment manufacture and technical support | Equipment operation, fault diagnosis and authorised remote maintenance. After-sales starts with the fault codes and necessary readings it is cleared to receive. | Where footage is really needed, clear the conditions and allow time-limited viewing of the specific clip under a work order. |
| Singapore head office | Global operating headquarters | Customer management, contracts, finance and consolidated operating data: downtime, repair cost and performance. | Beyond summary reports, who has reason to pull a single order or raw footage. |
| Kuala Lumpur, Malaysia | Overseas research | Test data, synthetic data and training data cleared for use. Start by reproducing faults in a simulated warehouse with synthetic samples. | Before switching to real customer data, check its source, cross-border conditions and training use. |
| United States | Local sales and customer service | US customer records and service tickets managed locally. | Whether people abroad can access it depends on the category of data, who they are and the nature of the transaction. |
| Saudi Arabia and the UAE | Local project operations | Raw data and cloud services managed according to the customer’s identity, sector and local requirements. The local team views raw footage and keeps backups and access records. | Project by project, whether viewing, copying and cloud backup from abroad can be opened up. |
| European Union, if entered | Product delivery and service | An interface for users of connected products to obtain operating data. | What data can be provided, third-party repair access and trade secret protection. |

## In Europe, when must the company share its data?

Much of the discussion so far has concerned limits on sharing data. The EU Data Act gives eligible users of connected products, including robots and industrial machines, rights to obtain certain product and related service data and to have a data holder share them with a third party of their choice.

A customer buying Mr Wang’s robots in Europe might ask, “We want to switch maintenance providers. Can you send our new contractor the last six months of fault records?”

The right has limits. It can cover raw and pre-processed data. Where the user needs the holder to supply the data, the question is what is readily available. Inferences, derived data and analytical results produced through additional investment are generally outside the scope. Trade secrets do not automatically take a record out of scope. The parties must agree on appropriate safeguards before disclosure. Processing personal data requires a lawful basis. Neither the user nor the recipient may use the data to develop a competing connected product.

Most of the Act has applied since 12 September 2025. The design duty in Article 3(1) applies to connected products and their related services placed on the market after 12 September 2026. Article 32 separately requires providers of data processing services to take measures against third-country government access to non-personal data held in the EU where that access would conflict with EU or member state law.

If exclusive control of fault records helped Mr Wang retain the maintenance business, he may want to revisit his pricing before he submits the next quotation.

## Who should make each decision?

Companies can combine six practical arrangements to fit the way they operate, subject to the law in each market.

**1. Map the data.** On one page, show which layers apply to each category of data, where it sits, who can access it and which rules govern it. Global lead counsel can coordinate the work across the group, with local lawyers confirming the requirements in their own jurisdictions.

**2. Keep an access register.** A team in China may need to service equipment abroad. Check first whether the law and the customer contract permit the access. A work order can then specify who needs to see what, why and for how long. Log each visit and withdraw temporary access when the job closes. The register helps identify transfers that need additional steps and access that must be restricted.

**3. Assign responsibility.** Name someone at headquarters and in each key market to approve access within their remit. The fifth article in this series will ask who makes decisions. Data is a useful first test.

**4. Agree on terms within the group.** A master agreement can set common rules, with schedules for individual markets. Check the recipient’s obligations and available transfer routes separately for Singapore, Malaysia, Saudi Arabia and the UAE. For China, start with the organisation, the data and any exemptions before counting people. A common set of terms makes the arrangements easier to explain to customers and investors. Local counsel should confirm the details.

**5. Choose where to host the systems.** The company decides where to locate servers and which cloud provider to use. Test each option against the first five layers.

**6. Approve AI training separately.** Before reusing troubleshooting data for training, review the customer contract, the lawful basis for processing personal information and the rules on cross-border transfers.

In due diligence, pick a closed work order. Who approved it? What did the engineer see? Can the account still open the files today? If the customer declined to allow training, does the research system enforce that decision?

An agreement, a map and a set of logs help management run the business and establish the facts in a dispute. They cannot guarantee compliance in every country or replace local statutory procedures.

## What Mr Wang decided

Mr Wang asked his global lead counsel to coordinate business lawyers in China, the United States, the Middle East, Singapore and Malaysia. Their task was to produce a single map of the group’s own data. For each category, they identified the relevant layers, the storage locations, the local requirements and the gaps in current practice. Lawyers in each jurisdiction confirmed the rules that applied there.

Three things stood out. The machines generated the most data, yet those records were the simplest to manage in this business. Camera footage and employee files contained personal information that needed review in each jurisdiction. Nobody had kept a written register of the support team’s remote access from China.

He started with that register. Every remote maintenance session now needs a work order specifying its purpose, scope and duration. The team records each session. Singapore headquarters and the main operating regions each have someone responsible for approving access. Researchers must apply separately to train a model on customer footage.

The arrangement serves two purposes. International investors and Chinese investors often ask different questions in due diligence. One map and a common set of records help answer both and show what evidence is still missing. If a dispute arises, the records can also help establish who accessed which data, when and for what purpose.

Mr Wang could now give his customer a straight answer. “The machine is running again. You still have the footage. If we want to use it to improve the next generation of robots, we’ll come back and ask.”

Equity determines who owns a company. Technology shapes what it can do. Data goes a long way towards determining whether the company can operate independently and what kind of business it can become.

## Key questions

**Layers.** Which of the six layers apply to each category of data?

**Location.** Where is each category stored? Who has access? Is there a written register and an access log?

**Transfers.** What legal basis supports each cross-border flow? For transfers out of China, does an exemption apply or is a standard contract, certification or security assessment required?

**Industry.** Which sector rules or important data catalogues apply? Have the required filings been made?

**Authority.** Who approves access at headquarters and in each main operating region?

**Purpose.** Is there a separate approval process for using data to train AI models?

**Due diligence.** Can the map answer questions from customers and investors in China and abroad?

**Evidence.** If a dispute arises, are the access, approval and processing records complete?

## Legal sources and scope

As at 21 December 2026. The six layers are a practical way of organising the issues. Legal categories vary by jurisdiction. The notes below identify the main sources and conditions. Consult qualified local counsel on the law of each jurisdiction.

[1] China, personal information exports. Personal Information Protection Law. Cyberspace Administration of China Order No. 16, Provisions on Promoting and Regulating Cross-Border Data Flows (22 March 2024). CAC policy Q&A on data export (31 October 2025). The volume tiers apply only in the usual case: operators other than critical information infrastructure operators, no important data, no other special arrangement, counted cumulatively over the year. Volume alone cannot exempt sensitive personal information.

[PIPL](https://www.cac.gov.cn/2021-08/20/c_1631050028355286.htm) · [CAC Order 16](https://www.cac.gov.cn/2024-03/22/c_1712776611775634.htm) · [CAC Q&A](https://www.cac.gov.cn/2025-10/31/c_1763633376984070.htm)

[2] China, important data and sector rules. Data Security Law. GB/T 43697-2024. Ministry of Industry and Information Technology, Measures for Data Security Management in Industry and Information Technology (trial), MIIT Cyber Security [2022] No. 166 (8 December 2022), Article 12 on filing catalogues of important and core data. Consultation drafts of the Important Data Identification Catalogue national standards (16 November 2026), which do not replace existing requirements. Automotive Data Export Security Guidelines (2026 edition). National Energy Administration, Energy Sector Data Security Measures (trial). Financial Information Services Data Classification Guidelines. For technology exports, also the Regulations on the Administration of Technology Import and Export and the applicable catalogues.

[Data Security Law](https://www.cac.gov.cn/2021-06/11/c_1624994566919140.htm) · [Network Data Security Regulations](https://cqca.miit.gov.cn/zwgk/zcwj/flfg/art/2026/art_9d4083d322864ee4a9640ab21b20edb8.html) · [GB/T 43697](https://www.sjz.gov.cn/aqzl/attachments/1/202407/09/%E6%95%B0%E6%8D%AE%E5%AE%89%E5%85%A820240709154849489.pdf?sid=#page=5) · [MIIT measures](https://www.miit.gov.cn/zwgk/zcwj/wjfb/tz/art/2022/art_e0f06662e37140808d43d7735e9d9fd3.html/) · [Consultation](https://legalinfo.moj.gov.cn/pub/sfbzhfx/zhfxfzzx/fzzxyw/202611/t20261118_541967.html) · [Automotive](https://www.cac.gov.cn/2026-02/03/c_1771851453192164.htm) · [Energy](https://www.nea.gov.cn/20251212/f8ee9d3f829641cb9cc4f1e9405e794a/c.html) · [Financial information services](https://www.cac.gov.cn/rootimages/uploadimg/1783104513081660/1783104513081660.pdf#page=1) · [Technology exports](https://xzfg.moj.gov.cn/law/download?LawID=897&t=1777051808350&type=pdf#page=7) · [Cybersecurity Law](https://www.cac.gov.cn/2025-10/29/c_1763461514768457.htm)

[3] United States. US Department of Justice National Security Division, Data Security Program, 28 CFR Part 202. Covered persons are defined in section 202.211. The corporate group exemption is conditional. Deemed exports are governed separately by the Export Administration Regulations. Government-related data has no volume threshold. Sensitive personal data is judged by category and volume.

[DOJ](https://www.justice.gov/nsd/data-security) · [§202.211](https://www.law.cornell.edu/cfr/text/28/202.211) · [Thresholds](https://www.law.cornell.edu/cfr/text/28/202.205) · [§202.506](https://www.law.cornell.edu/cfr/text/28/202.506) · [CISA](https://www.cisa.gov/sites/default/files/2025-01/Security_Requirements_for_Restricted_Transaction-EO_14117_Implementation508.pdf#page=5) · [EAR](https://www.bis.gov/regulations/ear/734)

[4] Saudi Arabia. Personal Data Protection Law, Article 29, and the August 2024 transfer regulation. Cloud Computing Services Provisioning Regulations, version 4, clauses 3-3-6 and 3-3-8. See also the National Data Management Office’s classification policy. Confirm any exception and the applicable consent requirements with local counsel.

[Classification](https://sdaia.gov.sa/ar/SDAIA/about/Documents/Data%20Classification%20Policy.pdf#page=3) · [Cloud rules (reproduction)](https://www.dataguidance.com/sites/default/files/ccrf_en.pdf#page=14) · [PDPL](https://sdaia.gov.sa/en/SDAIA/about/Documents/Personal%20Data%20English%20V2-23April2023-%20Reviewed-.pdf#page=11) · [Transfer rules](https://dgp.sdaia.gov.sa/wps/wcm/connect/e5bbede0-1119-4f70-b4ef-f043ce58d780/Regulation%2Bon%2BPersonal%2BData%2BTransfer%2BOutside%2Bthe%2BKingdom..pdf?CACHEID=ROOTWORKSPACE-e5bbede0-1119-4f70-b4ef-f043ce58d780-p6OMj1M&CONVERT_TO=url&MOD=AJPERES#page=9) · [Cloud security](https://cdn.nca.gov.sa/api/files/public/upload/6d5408a3-d8e6-4e96-963b-2c7198e5b7c2_CCC-2-2024-EN-.pdf#page=11) · [AI guidance](https://sdaia.gov.sa/en/MediaCenter/KnowledgeCenter/ResearchLibrary/AIGuidelinesForGovernment.pdf#page=15)

[5] UAE. Federal Decree-Law No. 45 of 2021 (personal data protection). Central bank retail payment rules. The scope of the cloud policy documents should be checked separately.

[Federal data protection law](https://www.uaelegislation.gov.ae/en/legislations/1972/download#page=25) · [Central bank Article 14](https://rulebook.centralbank.ae/en/rulebook/article-14-obligations-towards-retail-payment-service-users)

[6] Singapore. Personal Data Protection Act, section 26. Cybersecurity (Amendment) Act 2024 (partly in force 31 October 2025. Provisions on entities of special cybersecurity interest in force 30 October 2026). Digital Infrastructure Act (passed 7 October 2026. Commencement by notice).

[PDPA](https://sso.agc.gov.sg/Act/PDPA2012?ProvIds=pr26-&ViewType=Advance) · [Transfer regulations](https://sso.agc.gov.sg/SL/PDPA2012-S63-2021?ProvIds=pr10-) · [ESCI](https://www.csa.gov.sg/news-events/events/entities-of-special-cybersecurity-interest/) · [Digital Infrastructure Act](https://assets.egazette.gov.sg/2026/Legislative%20Supplements/Acts%20Supplement/26acts27.pdf#page=5) · [AI security](https://www.csa.gov.sg/news-events/press-releases/launch-of-guidelines-and-companion-guide-on-securing-artificial-intelligence-systems/)

[7] Malaysia. Personal Data Protection (Amendment) Act 2024 and Guidelines on Cross Border Personal Data Transfer (29 April 2025). Cyber Security Act 2024 (Act 854). Data Sharing Act 2025.

[Act A1727](https://www.pdp.gov.my/ppdpv1/wp-content/uploads/2024/11/Act-A1727.pdf#page=9) · [Commencement](https://www.pdp.gov.my/ppdpv1/wp-content/uploads/2024/12/PENETAPAN-TARIKH-PERMULAAN-KUAT-KUASA.pdf#page=3) · [Transfer guidelines](https://www.pdp.gov.my/ppdpv1/wp-content/uploads/2025/08/GP_CBPDT_EN-1.pdf#page=1) · [Audit frequency](https://jaip.pahang.gov.my/storage/muat-turun/pekeliling-ict/NACSA_PUA219_Period_Risk_Assessment_Audit.pdf#page=3) · [Data Sharing Act](https://lom.agc.gov.my/ilims/upload/portal/akta/outputaktap/2687068_BI/Act%20864%20-%20DATA%20SHARING%20ACT%202025.pdf#page=5) · [AI governance](https://www.malaysia.gov.my/en/my-initiative/whole-government-digital-services/tadbir-urus/garis-panduan-tadbir-urus-dan-etika-kecerdasan-buatan-aige)

[8] European Union. Regulation (EU) 2023/2854 (Data Act) and the European Commission’s explainer. Qualifying raw and pre-processed data are in scope and inferred or derived data generally are not. Trade secrets are subject to protective mechanisms. Personal data needs a lawful basis under data protection law.

[Regulation (EU) 2023/2854](https://eur-lex.europa.eu/eli/reg/2023/2854/oj/eng/pdf#page=38) · [Commission guidance](https://digital-strategy.ec.europa.eu/en/factpages/data-act-explained)

[9] China, AI rules. Measures for Labelling AI-Generated and Synthetic Content (effective 1 September 2025). Interim Measures on Anthropomorphic AI Interaction Services (effective 15 July 2026).

[Labelling rules](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) · [Anthropomorphic AI](https://www.cac.gov.cn/2026-04/10/c_1777558395078289.htm) · [Generative AI](https://www.miit.gov.cn/zcfg/qtl/art/2023/art_f4e8f71ae1dc43b0980b962907b7738f.html) · [State Council](https://www.mee.gov.cn/zcwj/gwywj/202605/t20260514_1152263.shtml) · [NPC Standing Committee](https://sww.sh.gov.cn/swfz-flfg/20260520/ce59c01bfa0c452fbc229db2eae0c34b.html)

## Related articles

Overview  [Building an overseas business independent of China: which five cuts do you need to make?](https://www.edwardjing.com/en/global-for-global-five-cuts/)

Part 1  [Should the Chinese company control the new overseas venture or should overseas investors take the lead?](https://www.edwardjing.com/en/global-for-global-shareholders/)

Part 2  [Can technology built by a Chinese team be moved to an overseas company?](https://www.edwardjing.com/en/global-for-global-technology-ip/)

Regulatory reference  [Going global · A regulatory map for China, the US and the EU](https://www.edwardjing.com/en/global-for-global-regulatory-map/)

Based in Singapore, I work as global lead counsel to leading Chinese companies and international investors. I bring business, law and capital together to help clients build lasting international businesses through cross-border partnerships in technology, intellectual property and investment, even as markets and regulations diverge.

The people and events in this example are fictional. This article is for general discussion and does not constitute legal advice. Consult qualified counsel in the relevant jurisdiction about your circumstances.

[Edward Jing](https://www.edwardjing.com/about/) · [edward@edwardjing.com](mailto:edward@edwardjing.com)
