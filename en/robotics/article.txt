# How can Chinese robot manufacturers build a global business?

Hardware from China, AI models from the US. How do the rules fit together across markets?

Edward Jing · Global for Global · 2026-12-27

https://www.edwardjing.com/en/robotics/

[中文版](https://www.edwardjing.com/robotics/)

China has a comprehensive supply chain for robot hardware. In the US, foundation model developers are making rapid progress in helping robots apply what they have learned to unfamiliar tasks. Europe and Southeast Asia have customers eager to put robots to work and industrial partners who know the local markets. Can a Chinese robot manufacturer bring these partners and their resources together to build a global business?

Consider Mr Wang, who runs a robotics company in Shenzhen. His company makes humanoid robots and robots that combine wheels and legs. It mass-produces the bodies, joint modules and dexterous hands in China. His engineers want to use a US foundation model to interpret instructions from workers and plan the sequence of tasks. The control system would then direct the arm to pick up an object. Customers in Europe and the US are interested, and overseas investors are willing to put up capital.

Mr Wang plans to set up a Singapore company to handle overseas sales, some assembly and after-sales support. His overseas industrial partners have a proposal. They would invest in the Singapore company and run it. The company would buy robots from Mr Wang, license the model from its US developer, hire its own product team and integrate the systems for customers around the world.

I would start with three questions. What can the Chinese company supply? Who can obtain a licence from the US developer? Can the overseas company combine the two into a product that meets local requirements and that it can stand behind?

## Who should run the overseas business?

Where the rules permit, the Chinese company can invest in, control and run the business itself. Another option is for a third party with the legal capacity, capital and operating capabilities to run it independently. The Chinese company could take a stake where permitted or earn revenue from supplies, licences and services without owning shares.

In earlier articles I called this division of responsibilities C2C and G2G. China to China means running the Chinese business in China. Global to Global means running the international business overseas.

For G2G to work, the overseas company needs genuine independence. It decides which products to sell in each market, whom to work with and what responsibilities to assume. When local rules change, it must be able to adapt its business model.

| Area | Seven questions before combining the businesses |
| --- | --- |
| Hardware | Which models, joints and spare parts can the Chinese company export? |
| Software and technology | Which systems, files and debugging permissions can it share with the overseas team? |
| Model | Who can license it? Does the licence cover integration into the product and use by the end customer? |
| Computing resources | Who trains and runs the model, where and on what infrastructure? |
| Data | Who controls data from overseas sites, and what can they use it for? |
| Market | Where can each model be sold? By whom, to whom and for which uses? |
| Capital | Who can invest, who actually runs the business and who shares the risks and returns? |

## Which robots can leave China, and which need a licence?

### Humanoids and wheeled-legged robots face different tests

Joint Announcement No. 63 of 2026 from China’s Ministry of Commerce and General Administration of Customs takes effect on 29 December 2026. Start with the robot’s configuration. The announcement sets out separate tests for legged and wheeled-legged robots, covering weight, operating temperature, communications, speed, range, jumping and climbing capabilities. If the robot meets any listed criterion in its category, check the accompanying scope notes. [1]

Humanoid manufacturers should read the configuration notes closely. Single-legged and two-legged robots that cannot be joined together to form an item controlled under 2B905.a fall outside that entry. Legged robots that can be joined or separated to form a controlled item fall within it.

A wheeled-legged robot with a top speed below 25 km/h may still qualify if its maximum range reaches 25 km. For an integrated joint specially designed for a controlled robot, check both thresholds. Does maximum torque exceed 200 N·m and does maximum torque density exceed 100 N·m/kg?

### Software and technology need their own review

Suppose Mr Wang’s biped falls outside the entry for complete robots. Can engineers in Singapore log in to the Chinese company’s simulation platform, download the technical files for the hand and tune it locally?

Announcement No. 63 separately lists four categories of software and ten categories of technology specially designed for legged robots. The software covers operating systems, virtual simulation, cloud–edge–device coordination, and data collection and model training systems. The technologies include dexterous hands, motion and task control, and task planning and decision-making. The basic research exception in this list applies only to motion and task control technology. [1]

Before granting access, establish who opens each account, what the user can view, download or change, and what the files, training and remote support convey. Obtain any required export licence first, including for transfers within a group. If an uncontrolled item comes close to the specified parameters, indicators or performance levels, the exporter must state that it is not controlled in the remarks field of the customs declaration and provide the actual parameters and indicators. [1]

### Can the company keep supplying spare parts?

Ask the motor supplier for the grade of the magnetic material and the form in which it will be exported. Announcement No. 18 of 2025 lists samarium-cobalt permanent magnet materials, among other items. The suspension of certain later measures did not suspend No. 18. The classification of a magnet alone does not settle that of the motor. [10]

## Can US investors participate? Can the business use US models and computing resources?

An American investor has a question for Mr Wang and his partners. Once the Singapore company licenses an existing model, what will its own engineers develop?

### Which company will receive the investment, and what does it develop?

The current US outbound investment rules expressly address the control of robotic systems. An investment may be notifiable if a covered foreign person or joint venture develops an AI system intended for that use and the transaction meets the other conditions. Check separately for prohibitions and exceptions. [2]

I would put the ownership chart next to the R&D work plan. What equity and voting rights does the Chinese party hold? Who develops the control system? Who substantially modifies the third-party model? A Singapore incorporation certificate and a reference to robotics in the business description tell the investor very little.

In its October 2026 proposal, the US Treasury cited industrial, humanoid and quadruped robots that use a superintelligence system as examples in discussing the definition. Investors should track the proposal and assess the transaction under the rules in force. [2]

### What rights will the model provider grant, and to whom?

Ask the engineers how the robot uses the model. Does it send instructions to the cloud and receive a task plan, or does the customer run the model offline on the robot? For cloud access, check who receives the service, where they connect from and who ultimately uses it. For local deployment, check access to the weights and the rights to copy, deploy, distribute and update the model.

Consider two providers’ published terms. Anthropic’s regional policy addresses companies majority-owned or controlled, directly or indirectly, by individuals or entities in unsupported regions. Section 16.12 of the OpenAI Services Agreement restricts where customers and end users may access or offer access to the services. Each provider has its own test. Opening an account tells you little about the rights to commercialise a robot incorporating the service. [5]

If the Singapore company signs the contract but engineers in China tune the model, may they connect from China? Can the European customer use the service directly on taking delivery? Ask both questions before choosing a model.

### Will the team also need to rent computing capacity?

If the Singapore team rents advanced computing capacity in Southeast Asia to train a model, review the chips, data centre, users and ultimate parent entities, the amount of compute and its intended use. The US Bureau of Industry and Security (BIS) remote access rules have specific triggers. Examine what the arrangement actually provides, distinguishing a model service from access to the underlying computing capacity. [4]

Screen the parties and shareholders against restricted party lists. While parts of the expanded affiliate rules remain suspended, direct listings, end-user restrictions and end-use controls still require separate review. [9]

## Can a robot made in China be sold in the US?

A US warehouse operator is interested in two of Mr Wang’s products. One is an industrial arm bolted to a sorting station. The other is the same arm on a mobile base that can travel to different racks on instructions from the dispatch system. The answer may differ even for the same customer.

On 28 July 2026, the US Federal Communications Commission (FCC) added foreign-produced advanced robotic devices to its Covered List, with an exception for devices granted specific conditional approval. A new model on the list cannot obtain a new FCC equipment authorisation. This generally prevents its import and sale in the ordinary course, even to private buyers. [13]

### Check the complete product against all four criteria

| Criterion | What engineers should verify for the model offered for sale |
| --- | --- |
| Mobility | A mobile mechanical device capable of locomotion, obstacle avoidance, navigation or other movement on the ground. |
| Operation | The device operates at a distance from a human operator or supervisor in response to commands, sensor data or both. Remote control can qualify. |
| Combined weight | More than 4.4 lb (approximately 2 kg), including any ground station or docking station. |
| Sensing, networking and software | All three are required. An environmental sensor, wired or wireless connectivity of at least 200 kbps in either direction, and local or remote software controlling autonomous navigation or movement, perception, data collection or remote command and control. |

A stationary industrial arm fixed to a sorting station generally falls outside this definition. Once it sits on a mobile base, assess the complete unit again. Neither a radio transmitter nor an automatic return-to-charge function decides the issue on its own. [13]

### Does an independent Singapore company change the answer?

The Singapore company can choose its suppliers. Buying a complete robot from Mr Wang, installing a US model and selling it through Singapore leaves the robot’s place of manufacture unchanged. Even if some assembly moves to Singapore, the US domestic end product test generally requires a review of where manufacturing takes place and the applicable share of US component costs. [13]

How specific is a conditional approval? In its notice of 18 September 2026, the FCC named three ANSCER Robotics platforms, the AR250, AR650 and AR1250. The exemption depends on continued compliance with the company’s US onshoring plan and further product vetting. It does not automatically extend to other models. [13]

### What happens to robots already in service?

Unchanged models authorised before the listing can generally still be imported and sold while their authorisation remains valid. The FCC also allows certain software and firmware updates, including security patches and updates needed to keep a device working. A model replacement or new feature requires a fresh look at what the authorisation covers. [13]

## What else matters in the US? What will European customers ask?

Suppose Mr Wang confirms that he can continue selling a model in the US under its existing authorisation. The US customer asks where engineers can log in from. The European customer sends a factory floor plan and asks whether robots and people can share a production line.

### The buyer and the intended use matter in the US

A private factory buying a robot to move goods may have very different procurement terms from a government agency. Critical infrastructure operators often want to know who can log in remotely, stop the machine and sign software updates.

The proposed GUARD Act addresses communications equipment and services for certain humanoid and quadruped robots. Procurement provisions discussed in connection with the FY2027 defence authorisation bill also bear watching. These legislative developments are separate from the FCC restrictions already in force. [3] [13]

A US presidential proclamation of 28 October 2026 under Section 232 calls for trade negotiations on robotics, industrial machinery and their parts. Price the goods using the tariff classification, origin and rates applicable at import. The effect of assembly in Singapore depends on the actual operations performed there. An investment in or acquisition of a US business also warrants a separate CFIUS review. [3]

### In Europe, start with the workstation

A robot moving standard parts inside a fenced cell operates at different speeds and over a different area from one handing irregular parts to a worker. A perception error has different consequences too. The delivery plan should identify who integrates the robot, fixtures and on-site controls and who assesses risk across the line.

The main provisions of the EU Machinery Regulation apply from 20 January 2027. Establish the product category and when it will be placed on the market. Then determine the risk assessment, technical documentation, conformity assessment and CE marking requirements. A manufacturer outside the EU should also identify the EU-based operator responsible for the relevant statutory tasks. Importers and authorised representatives have distinct roles. The law does not invariably require both. [7]

Following the 2026 amendments to the EU AI Act, the Machinery Regulation now appears in Section B of Annex I. Assess AI embedded in machinery under the relevant sectoral regime. If the same vision system also rates workers and assigns tasks based on their performance, review the uses listed in Annex III and the exceptions separately. I would describe and price the two functions separately in the quotation and technical documentation. [11]

Customers will ask who can report and fix a serious vulnerability promptly. Check the scope and phased obligations of the EU Cyber Resilience Act for connected products. For a defective product, consider the relevant dates, whether the manufacturer controlled subsequent updates, the damage and causation, and the law of the country of sale. [7]

## Who is responsible when a European customer changes how it uses the robot?

Suppose a European integrator installs the robot, the Singapore company supplies the application software and the Chinese company supplies the machine. The customer wants to accept a system that runs safely in its factory. Even if every part has passed its own tests, who tests the assembled system?

### Separate the machine, integration and subsequent modifications

Put the operating area, speed, payload, rules for human access and stopping behaviour during a network outage into the technical schedule. Identify who supplies the robot, connects it to the line, assesses the system, issues the documents and arranges acceptance testing.

After commissioning, the customer asks if the robot that moved boxes inside a fenced cell can come out and pick orders alongside workers. The engineer says a change to the control software will do it. The factory safety manager has a different question. Does the original risk assessment still hold?

A software change can amount to a substantial modification under the EU Machinery Regulation. Was the change foreseen or planned by the manufacturer? Does it create a new hazard or increase an existing risk? Does it require protective measures specified in the regulation, such as fitting a guard that requires changes to the existing safety control system? Where the conditions are met, the party making the change may assume the relevant manufacturer obligations. [7]

Record who changed what and who could approve deployment. The contract can allocate testing costs, downtime losses and rights of recourse. Statutory responsibilities depend on what each party actually did.

### Permission to repair the robot is one thing. Can you train the next generation on the data?

When a robot misses a pick, the video may show workers, the map may reveal the factory layout and the logs may contain process parameters. Permission to retrieve that record to diagnose the fault may fall well short of permission to train robots for other customers.

Separate remote diagnostics, warranty work, improvements for this customer and general model training. For each use, review customer contracts, trade secrets, personal data, access from abroad and cross-border transfers. The EU Data Act also gives users rights to access and share certain connected product data. Hosting the data in Singapore leaves open whether engineers in China can access it or a US provider can retain it. [7] [8]

## Who runs the global business? How do the parties work together in Singapore?

Return to the two proposals. If Mr Wang’s team designs the product, negotiates with customers from China, funds the venture and bears the risks, assess whether a Chinese-led business can operate on those terms in each target market.

For a third-party-led G2G business, I would ask the overseas partners how much they intend to invest, who leads the product team and who chooses the markets. If the system fails acceptance testing, who can assign engineers and release the funds to fix it?

### A practical disagreement over who chooses the model

Mr Wang’s engineers know the hardware and controls. They want a single version worldwide to simplify manufacturing and maintenance. A European customer needs certain operations to continue offline, so the overseas team wants a model it can deploy on the device.

If the third party runs the business, its Singapore team must be able to compare alternatives, choose a version within licensing and safety constraints, fund development and take responsibility for acceptance. The Chinese company must specify the interfaces and safety requirements, the changes it can support and those beyond its rights or technical capabilities.

Each side has decisions it can make and commitments it cannot give. That is where I would start the negotiations.

### Turning an internal instruction into agreements the parties can perform

| Parties | Terms to agree |
| --- | --- |
| Chinese manufacturer and Singapore company | Models supplied, interfaces available, technology licensed, pricing and who pays for adaptation and spares. |
| Model provider and Singapore company | Eligible users, on-device deployment, permitted territories and customers, and what happens if the service changes. |
| Singapore company and local integrator | Workstation design, validation, site modifications, fault response, costs and liability. |
| Singapore company and customer | Version delivered, acceptance criteria, permitted uses of site data, warranty and service limits. |

The Singapore company needs its own management, budget and decision-making authority. It must be able to enter into contracts, deliver on them and bear its own profits and losses. Disclose actual ownership, control and staff access rights accurately. Check market access, investment restrictions, export controls and model licences in each market. If a necessary licence is unavailable, put the affected delivery on hold.

Singapore and Malaysia each regulate strategic goods and technology transfers. Even if technology entered Singapore lawfully, check local requirements before giving engineers in another country access. Routing advanced chips through Malaysia also calls for a review of chip specifications, declarations and permits. [6] [12]

## Which company owns the value of the global business?

International investors are interested in the Singapore company. Mr Wang wants its valuation to reflect the prospects of the global business. I would put the contracts side by side and ask what products and services the customer is paying for.

The Chinese company supplies the robots, joints and control technology it has developed over many years. It can earn sales revenue, licence fees and service fees, plus a return on any shareholding it is permitted to take. A local integrator that knows the customer’s processes and connects the robot to the line earns integration and service fees.

If the Singapore company holds only distribution rights for particular models, investors will look at the remaining term, customer relationships and durability of the margin. With its own product team, long-term commercialisation rights and service capabilities, it may build a customer base and value of its own even if the underlying patents remain in China.

Where the revenue is booked tells only part of the story. Who pays for model calls, engineering, on-site validation, warranties and insurance? Who earns a recurring return after those costs? Who takes the loss when something goes wrong? Those figures belong in the valuation.

### Who can upgrade the robot, and who must keep it running?

The customer wants five years of software upgrades and technical support from the Singapore company. The US model provider will commit to one year. If the service ends in year two, who has the right to replace the model? Who validates the replacement and who pays?

I would agree separate terms for maintaining existing functions, security updates and new features. Where the upstream licence falls short, work out the alternatives, validation and rollback arrangements before making a promise to the customer.

### When the rules change, who can respond?

If US market access requirements change, the Singapore team needs three answers. Can customers keep using robots already in the warehouse? Can next month’s shipment go ahead? Does the next software release need a new authorisation?

I would require advance notice to the overseas company when the factory changes a key component or the model provider changes the scope of its licence. Agree in advance who can switch suppliers or change production plans, who pays for retesting and who renegotiates delivery dates with the customer.

In a few years, US models may be several generations ahead while European factories still run the same robots made in China. Who will have the right to install the new models on those machines? Who will be able to keep them running safely? Those are questions I ask today when valuing the global business of a robotics company.

A note from Edward Jing.

Mr Wang, the proposed arrangements and the five-year service term are hypothetical. This article concerns civilian robots and provides general information only. It is not legal advice. Seek advice from qualified counsel in the relevant jurisdictions on specific projects.

Contact  edward@edwardjing.com     ·     www.edwardjing.com

## Appendix 1. What to check in China and the US

There are two directions of travel. US suppliers providing models and compute abroad face licensing and export control questions. Foreign-built robots entering the US face equipment authorisation and other market access requirements.

| Area | Exports and delivery from China | US resources or investment | US market access |
| --- | --- | --- | --- |
| Robots and joints | Classify by configuration, specifications and ability to combine units. Check whether joints were designed specifically for a controlled robot. [1] | Identify US items, software and technology and assess restrictions on onward transfers. [4] [9] | Check the FCC list, authorisation and exceptions by model, then tariffs, origin and procurement terms. [3] [13] |
| Software and technology | Check operating systems, simulation platforms, training systems, technical files and overseas access. [1] | Distinguish services, technology disclosures, software deliveries and model weight licences. [4] [5] | Check remote control rights. Distinguish maintenance patches from new features. [13] |
| Models and compute | Identify training platforms and controlled technology actually supplied. [1] | Check regional limits, users, ultimate parents and thresholds for controlled compute. [4] [5] | What does the customer require for local operation, connectivity, retention and changes of provider? |
| Investment and equity | Review capital, licences and returns, plus outbound investment and foreign exchange procedures. | Check the investor, covered foreign persons, actual development and transaction type. [2] | Consider CFIUS for control of a US business or certain non-controlling investments. [3] |
| Customers and service | Verify end users, use, destination, spares and onward transfers. [1] | Check lists, end uses and the current status of affiliate rules. [9] | Review civilian, government, defence and critical infrastructure purchases separately. [3] |

### Dates to watch

| Date | What it means for the business |
| --- | --- |
| 29 December 2026 | China’s Announcement No. 63 takes effect. Check robots, joints, software and technology separately before export. [1] |
| 10 January 2027 | Scheduled end of separate suspensions affecting US affiliate rules and six Chinese announcements. Check for further notices. [9] [10] |
| 20 January 2027 | Main provisions of the EU Machinery Regulation apply. Check transitional rules against the date of placement on the market. [7] |
| 17 February 2027 | BIS transition date for specified existing remote access arrangements. It does not extend to new controlled activities. [4] |
| Mid-March 2027 | US COINS Act rulemaking deadline. Proposed provisions do not automatically take effect on this date. [2] |
| 26 April 2027 | Section 232 negotiation progress report due 180 days after the proclamation. No tariff increase is scheduled by that deadline alone. [3] |
| 1 January 2029 | The FCC waiver for certain software and firmware updates to previously authorised equipment runs at least to this date. Check later notices. [13] |

## Appendix 2. The EU, Singapore and Malaysia

Assume manufacturing in China, sales and support managed from Singapore, and possible operations in Malaysia. Allocate the work below according to the actual activity, product and role of each party.

| Area | European Union | Singapore | Malaysia |
| --- | --- | --- | --- |
| Product safety | Determine machinery or related product category, integrator role, conformity assessment and CE marking route. [7] | Check workplace risk, supplier duties, emergency stops and maintenance. [8] | Review duties for design, manufacture, import, supply and safe use of workplace equipment. [8] |
| Technology delivery | Keep records of safety functions, software versions and modifications current. [7] | Review electronic transfers of controlled technology, access from abroad and permits. [6] | Check strategic technology, intangible transfers, delivery method and destination. [6] |
| Models and compute | Distinguish machinery safety from separate uses such as worker evaluation. [11] | Separate AI governance guidance, statutory data obligations and customer procurement terms. [8] | Check advanced chips against Annex I, then review assessment and permit requirements for export, transit and transshipment. [12] |
| Data use | Assess GDPR and Data Act duties separately for diagnostics, training and user access. [7] | Check purpose, protection, overseas transfers and recipient safeguards. [8] | Check destination safeguards or other statutory grounds under section 129 of the Personal Data Protection Act. [8] |
| Cybersecurity | Assess connected products, vulnerability handling, reporting and support periods. [7] | Identify critical information infrastructure or other regulated entities. [8] | Check designation as a national critical information infrastructure entity and associated duties. [8] |
| Updates and liability | Check substantial modification, defects, subsequent updates and national implementation. [7] | Who can approve or reverse updates? What losses do warranties and insurance cover? | Distinguish industrial purchases from consumer products. Check liability and contractual remedies. [8] |
| Finance and ownership | What decisions can investors make? Check screening rules in the relevant member state. | Do customer contracts, staff, technology licences and profit allocation support local operations? | Who funds local assembly and compute? Allocate assets, personnel and operational duties. |
| Customers and markets | Allocate documentation and acceptance duties by workstation, sector, data use and country of sale. | Review contracting and end-use locations, re-export conditions and support commitments. | Check end users, transit, transshipment and sector-specific requirements. |

Article 14 of the EU Cyber Resilience Act has applied since 11 September 2026. The main provisions apply from 11 December 2027. The AI Act sets different timelines for high-risk systems under Annexes III and I, with sector-specific rules. [7] [11]

## Sources and scope

Groups 1–12 reflect the review as of 25 December 2026. Group 13 was reviewed on 27 December. Legislative proposals and provider policies are identified separately.

### [1] China · Exports of legged robots

Announcement No. 63 covers complete robots under 2B905.a and joints under 2B905.b. Check specially designed software and technology under 2D905 and 2E905, as well as the general rules.

[Announcement No. 63](https://www.mofcom.gov.cn/zwgk/zcfb/art/2026/art_15dd5d4a7e144c8ebbe2ce80f446d05f.html) · [Dual-Use Items Export Control Regulations](https://xzfg.moj.gov.cn/front/law/detail?LawID=1735&Query=)

### [2] US · Outbound investment

Distinguish current 31 CFR Part 850 from proposed Part 851. Identify the parties, activity and transaction before checking prohibitions, notification and exceptions. Section 850.217(d)(2)(iv) expressly refers to the control of robotic systems.

[Treasury FAQs](https://home.treasury.gov/policy-issues/international/outbound-investment-program/frequently-asked-questions) · [§850.209](https://www.law.cornell.edu/cfr/text/31/850.209) · [§850.221](https://www.law.cornell.edu/cfr/text/31/850.221) · [§850.217](https://www.law.cornell.edu/cfr/text/31/850.217) · [§850.224](https://www.law.cornell.edu/cfr/text/31/850.224) · [2024 final rule](https://public-inspection.federalregister.gov/2024-25422.pdf) · [2026 proposal summary](https://home.treasury.gov/news/press-releases/sb0667) · [Proposed text](https://public-inspection.federalregister.gov/2026-21786.pdf) · [50 USC §4582](https://uscode.house.gov/us/usc/119-118/t50/s4582/)

### [3] US · Market access, trade and investment

GUARD is cited as a proposal. The FY2027 defence bill discussion draws on a senator’s 20 December statement. Assess Section 232 negotiations, equipment authorisation, origin and investment screening separately.

[H.R. 9129](https://www.govinfo.gov/app/details/BILLS-119hr9129ih) · [Defence bill status](https://www.kaine.senate.gov/press-releases/kaine-statement-on-status-of-fy27-defense-bill) · [Presidential proclamation](https://www.whitehouse.gov/presidential-actions/2026/10/adjusting-imports-of-robotics-industrial-machinery-and-their-parts-and-components-into-the-united-states/) · [FCC equipment authorisation](https://docs.fcc.gov/public/attachments/FCC-22-84A1_Rcd.pdf) · [CBP origin ruling](https://rulings.cbp.gov/api/getdoc/hq/2026/H361100.pdf) · [CFIUS](https://home.treasury.gov/faq-item/international-affairs/do-the-firrma-regulations-change-cfiuss-jurisdiction-over-transactions-that-could-result-in-control-of-a-us-business-by-a-foreign-person)

### [4] US · Remote access to advanced computing

The 19 November 2026 interim final rule and BIS FAQs of 1 December distinguish the triggers in §§744.23 and 744.24. The 90-day transition covers only the existing arrangements identified in the FAQs.

[Federal Register 2026-23529](https://www.federalregister.gov/documents/full_text/html/2026/11/19/2026-23529.html) · [BIS transition FAQs](https://www.bis.gov/media/documents/faq-12.1.2026.pdf)

### [5] Providers · Location and service eligibility

Anthropic and OpenAI illustrate contractual policies. Check the product, counterparty, actual access location, deployment, end customer and order documents separately from statutory restrictions.

[Anthropic regional policy](https://www.anthropic.com/legal/supported-regions) · [OpenAI Services Agreement §16.12](https://openai.com/policies/services-agreement/) · [API supported countries](https://developers.openai.com/api/docs/supported-countries)

### [6] Singapore and Malaysia · Strategic goods

Singapore’s 2026 control order took effect on 1 December. Classification and the means of access matter for intangible transfers, including within a group.

[Singapore Customs control orders](https://www.customs.gov.sg/permits-and-licences/trade-controls-and-prohibitions/strategic-goods-control/strategic-goods-control-overview/) · [Singapore intangible transfers](https://www.customs.gov.sg/permits-and-licences/trade-controls-and-prohibitions/strategic-goods-control/permit-and-registration-requirements/intangible-transfer-of-technology/) · [Malaysia MITI guidance](https://www.miti.gov.my/miti/resources/STA%20Folder/PDF%20file/Webpage_ITT_Guidelines_2019.pdf)

### [7] EU · Machinery, data, cybersecurity and product liability

See Machinery Regulation Articles 3, 12, 18 and 54. The new Product Liability Directive covers products placed on the market or put into service after 9 December 2026. Check national implementing laws. Cyber Resilience Act Article 14 applies ahead of the main provisions.

[Consolidated Machinery Regulation](https://eur-lex.europa.eu/eli/reg/2023/1230/2026-07-27/eng/pdf) · [Market Surveillance Regulation Art. 4](https://eur-lex.europa.eu/eli/reg/2019/1020/2024-05-23/eng/pdf) · [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/2016-05-04/eng/pdf) · [Data Act guide](https://digital-strategy.ec.europa.eu/en/factpages/data-act-explained) · [Cyber Resilience Act](https://eur-lex.europa.eu/eli/reg/2024/2847/oj/eng) · [Reporting obligations](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting) · [Product Liability Directive](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX%3A32024L2853)

### [8] Singapore and Malaysia · Operations

Distinguish binding law from guidance in Singapore. In Malaysia, examine cross-border transfers, cybersecurity for designated entities, equipment supplier duties and defective product liability separately.

[Singapore personal data protection](https://www.pdpc.gov.sg/-/media/files/pdpc/pdf-files/advisory-guidelines/ag-on-key-concepts/%20advisory-guidelines-on-key-concepts-in-the-pdpa-17-may-2022.pdf) · [AI guidance](https://www.pdpc.gov.sg/-/media/files/pdpc/pdf-files/advisory-guidelines/advisory-guidelines-on-the-use-of-personal-data-in-ai-recommendation-and-decision-systems.pdf) · [Generative AI framework](https://www.imda.gov.sg/-/media/imda/files/news-and-events/media-room/media-releases/2024/05/annex-a-nine-dimensions-of-the-model-ai-governance-framework-for-generative-ai.pdf) · [Cybersecurity](https://www.csa.gov.sg/legislation/cybersecurity-act/) · [Workplace equipment](https://www.mom.gov.sg/workplace-safety-and-health/workplace-safety-and-health-act/machinery-and-equipment) · [Malaysia data transfers](https://pdp.gov.my/wp-content/uploads/2025/08/BUKU-GARIS-PANDUAN-PEMINDAHAN-DATA-PERIBADI-RENTAS-SEMPADAN-CBPDT-BI.pdf) · [Cyber Security Act](https://nacsa.gov.my/act854.php) · [Occupational safety](https://dosh.gov.my/wp-content/uploads/2025/03/Act-514-Reprint-Version-1.6.2024_English.pdf) · [Consumer protection](https://www.kpdn.gov.my/images/2024/awam/akta/ttpm/Act%20599.pdf)

### [9] US · Affiliates of listed entities

The 2025 expansion and the 2026 extension of its suspension concern specific amendments. Direct listings, other controls and transaction risks still require review.

[90 FR 47201](https://public-inspection.federalregister.gov/2025-19001.pdf) · [Suspension extension 2026-22793](https://public-inspection.federalregister.gov/2026-22793.pdf)

### [10] China · Rare earths and suspended measures

Announcement No. 58 of 2026 suspends the measures in 2025 Announcements Nos. 55, 56, 57, 58, 61 and 62. No. 18 of 2025 is outside that list.

[2025 Announcement No. 18](https://www.mofcom.gov.cn/zcfb/blgg/gg/2025/art/2025/art_5e663d0bfec7452dabd950d0f0e42153.html) · [2026 Announcement No. 58](https://www.mofcom.gov.cn/zfxxgk/fdzdgknr/ztfl/dwmygl/art/2026/art_312a647b76cb4eb1b98128c6d0e81ae5.html)

### [11] EU · AI and machinery

Regulation 2026/1744 moves the Machinery Regulation to Annex I, Section B. The relevant dates for high-risk obligations are 2 December 2027 for Article 6(2) and Annex III, and 2 August 2028 for Article 6(1) and Annex I. Check the sector-specific rules for machinery.

[Consolidated AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng/pdf) · [Amending Regulation 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng/pdf) · [Commission guidance](https://digital-strategy.ec.europa.eu/en/faqs/navigating-ai-act)

### [12] Malaysia · Advanced AI chips

Start with Annex I to the guidance accompanying Directive No. 1/2025. Assess in advance if the specifications match or classification is uncertain. Also check MITI’s separate statement on US high-performance chips.

[MITI guidance and AICA form](https://www.miti.gov.my/miti/resources/STA%20Folder/PDF%20file/%5BFINAL%5D_updated_8_Dec_INDUSTRY_GUIDELINE_IN_COMPLIANCE_TO_DIRECTIVE_OF_STRATEGIC_TRADE_CONTROLLER_NO_1_2025__ADVANCED_ARTIFICIAL_INTELLIGENCE_CHIPS.pdf) · [13 November 2026 statement](https://www.miti.gov.my/miti/resources/Speech/MEDIA_STATEMENT_13112026.pdf)

### [13] US · FCC listing and authorisation of advanced robotic devices

DA 26-996 confirms the 28 July listing and conditional approvals for specific devices. DA 26-789 covers only specified Class I and II software and firmware changes that mitigate harm to US consumers. The technical criteria and exclusions were cross-checked against the practitioner analyses below.

[FCC Covered List](https://www.fcc.gov/supplychain/coveredlist) · [DA 26-786](https://docs.fcc.gov/public/attachments/DA-26-786A1.pdf) · [DA 26-996](https://docs.fcc.gov/public/attachments/DA-26-996A1.pdf) · [DA 26-789 (reprint)](https://www.dwt.com/-/media/files/2026/09/da26789a1_pn6.pdf?hash=70B755268253F0E7A3373D1FBD0E2229&rev=8428b79840fb4c839179b9cd0cd87a45) · [47 CFR §2.903](https://www.law.cornell.edu/cfr/text/47/2.903) · [48 CFR §25.101](https://www.acquisition.gov/far/25.101) · [K&L Gates on technical criteria](https://www.klgates.com/thought-leadership/FCC-Adds-Foreign-Produced-Advanced-Robotic-Devices-to-the-Covered-List-Five-Things-to-Know-8-3-2026) · [Crowell on mobile devices](https://www.crowell.com/en/insights/client-alerts/fcc-clarifies-covered-list-for-power-inverters-and-advanced-robotic-devices) · [Kirkland on prior authorisations](https://www.kirkland.com/publications/kirkland-alert/2026/08/foreign-produced-advanced-robotic-devices-and-certain-foreign-produced-power-inverters-added)
