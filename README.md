<!-- as_of: 2026-12-31 -->
# EU regulation timeline

When do EU rules on cybersecurity, AI and products start to apply, and what do they
mean for a company? A timeline of the acts, their application dates and a
criticality rating per company profile.

**Interactive page:** <https://git-z0man.github.io/eu-regulation-timeline/>

As of **31 December 2026**. Dates are taken from the legal texts (links open EUR-Lex).
Criticality is computed from the dates and is an orientation for planning, not legal
advice. This repository is generated automatically; please do not open pull requests
against the files.

**Legislative procedures in negotiation** (Art. 294 TFEU route, events in Parliament and
Council, public documents): [`procedures/`](procedures/index.html).

**Act pages** (next dates, texts, implementing acts, standardisation requests with
their deadlines and the CEN-CENELEC and ETSI projects, committees and expert groups): [CRA](acts/cra.html), [MR](acts/machinery-regulation.html), [AI Act](acts/ai-act.html), [NIS-2](acts/nis2.html), [CSA2](acts/csa2.html), [Digital Omnibus](acts/digital-omnibus.html), [NSR](acts/standardisation-revision.html), [MSR](acts/market-surveillance.html), [Quantum Act](acts/quantum-act.html), [Digital Omnibus on AI](acts/digital-omnibus-ai.html), [Omnibus IV – Digitalisation and common specifications (Directive)](acts/product-digitalisation-directive.html), [Omnibus IV – Digitalisation and common specifications (Regulation)](acts/product-digitalisation-regulation.html), [EPA](acts/epa.html).

**Texts as Markdown** (legal acts, proposals, public Council and EP documents, for reading
and for use in chats and project folders): [`texts/`](texts/README.md). All texts of an act
as one zip: [`texts/downloads/`](texts/README.md); an index for AI tools: [`llms.txt`](llms.txt).

**Latest activity** in the procedures, newest first:
[`procedures/changes.md`](procedures/changes.md), also as Atom feed
([`procedures/feed.xml`](procedures/feed.xml)).

**License:** our content CC BY 4.0, page code MIT, EU sources © European Union; see
[`LICENSE.md`](LICENSE.md).

## Machinery builder

Manufacturer of machinery with software, connectivity or AI functions, selling in the EU.

![Timeline Machinery builder](machinery-builder.svg)

Editable in draw.io: [`machinery-builder.drawio`](machinery-builder.drawio) · Image: [`machinery-builder.png`](machinery-builder.png) · Print (A3): [`machinery-builder.pdf`](machinery-builder.pdf)

| | Act | Criticality | Why | Next milestone | What it means |
| --- | --- | --- | --- | --- | --- |
| 🔴 | [CRA – Reg. 2024/2847](http://data.europa.eu/eli/reg/2024/2847/oj) | act | obligations start 11 Dec 2027 | 11 Dec 2027 Full application | Connected machines and their software are products with digital elements; security by design, SBOM, vulnerability handling, 24 h / 72 h reporting. |
| 🔴 | [Machinery Reg. 2023/1230](http://data.europa.eu/eli/reg/2023/1230/oj) | act | obligations start 20 Jan 2027 | 20 Jan 2027 Applies | Replaces the Machinery Directive; safety of software and AI, protection against corruption, digital instructions. |
| 🔴 | [PLD – Dir. 2024/2853](http://data.europa.eu/eli/dir/2024/2853/oj) | act | obligations started 09 Dec 2026 | – | Software is a product; liability for defects including missing security updates, for products placed from 9 Dec 2026. |
| 🟠 | [Digitalisation & common specs](http://data.europa.eu/eli/reg/2026/2810/oj) | prepare | obligations start 13 Jul 2029 | 19 Jan 2029 Directive: transposition, common specifications | Regulation (EU) 2026/2810 and Directive (EU) 2026/2867, published 29 Dec 2026. Digital declaration of conformity and instructions for machinery from 13 Jul 2029, for EMC, LVD and RED products from 19 Jul 2029 (paper on request up to 24 months after purchase); common specifications where harmonised standards are missing. |
| 🟢 | [AI Act – Reg. 2024/1689](http://data.europa.eu/eli/reg/2024/1689/oj) | operate | applies | 02 Dec 2027 High-risk Annex III | Machines are in Section B of Annex I since the AI Omnibus (Reg. 2026/1744); for AI that is high-risk as a safety component of a machine only Art. 6(1), 60a and 102 to 112 AI Act apply. Its requirements come into the Machinery Regulation by delegated acts applying by 2 Aug 2028 (see Machinery Reg.). |
| 🟢 | [GPSR – Reg. 2023/988](http://data.europa.eu/eli/reg/2023/988/oj) | operate | applies | – | Consumer machinery and spare parts; safety, recalls, online sales. |
| 🟢 | [MSR – Reg. 2019/1020](http://data.europa.eu/eli/reg/2019/1020/oj) | operate | applies | – | Market surveillance of machinery and other CE-marked products. A machine under the Machinery Directive (listed in Art. 4(5) MSR) may be placed on the market only with an economic operator established in the Union who answers to the authorities (Art. 4 MSR), also for online sales. To be merged into the European Product Act. |
| 🟢 | [NIS-2 – Dir. 2022/2555](http://data.europa.eu/eli/dir/2022/2555/oj) | operate | applies | – | Medium and large machinery manufacturers are important entities (Annex II); risk management, incident reporting, supply chain. |
| 🟢 | [RED cyber DA 2022/30](http://data.europa.eu/eli/reg_del/2022/30/oj) | operate | applies | 11 Dec 2027 Repealed, CRA takes over | Machines with radio modules (Wi-Fi, Bluetooth, cellular); EN 18031 until the CRA takes over. |
| 🔵 | [CSA 2019/881 → CSA2](http://data.europa.eu/eli/reg/2019/881/oj) | monitor | certification under the CSA is voluntary; CSA2 may shape CRA conformity assessment | – | EUCC certification; CSA2 proposes ICT supply-chain rules and may shape CRA conformity. |
| 🔵 | [Digital Omnibus (data, incident reporting)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52025PC0837) | monitor | proposal or legislative procedure | – | Data Act (machine data, trade secrets); one entry point for incident reports, a CRA notification counts for NIS-2. |
| 🔵 | [EPA (NLF revision)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026PC1184) | monitor | proposal or legislative procedure | – | New horizontal product framework replacing the NLF acts; CE marking, conformity assessment, digital product information. |
| 🔵 | [Industrial Accelerator Act](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026PC0100) | monitor | proposal or legislative procedure | – | "Made in Europe" criteria for public support; amends the NZIA: no high-risk suppliers (CSA2) in control and SCADA systems of energy auctions. |
| 🔵 | [NSR (revision of Reg. 1025/2012)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026PC0780) | monitor | proposal or legislative procedure | – | Proposed 6 Oct 2026 (COM(2026) 780), replaces Reg. 1025/2012 six months after entry into force (Art. 43; entry into force expected in 2028), without transitional rules. Free online access to referenced standards (Art. 5); interim deliverables, designated standards development organisations and common specifications when the ESOs are late (Arts. 2(7), 29, 32). M/606 (CRA) expires before, M/605 phase 2 (machinery, due 2034) runs across the switch; Art. 20 MR and Art. 27 CRA still name only harmonised standards. |
| 🔵 | [Public Procurement Act](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026PC0590) | monitor | proposal or legislative procedure | – | Public buyers of machinery; EU preference and cyber criteria in tenders; excludes high-risk suppliers (CSA2); amends the CRA. |
| ⚪ | [IMERA – Reg. 2024/2747](http://data.europa.eu/eli/reg/2024/2747/oj) | low | low relevance for this profile | – | Only in an internal market emergency; priority orders, fast-track conformity assessment. |
| ⚪ | [Net Zero Industry Act](http://data.europa.eu/eli/reg/2024/1735/oj) | low | low relevance for this profile | – | Rules for public buyers and renewable energy auctions (resilience, cyber security pre-qualification); relevant when supplying control systems to net-zero projects. |
| ⚪ | [Quantum Act](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026PC0965) | low | low relevance for this profile | – | Proposed 25 Nov 2026 (COM(2026) 965). Public procurement of quantum technology restricted to EU-controlled suppliers and authorised partners, subcontractors included; certain critical quantum components can later be reserved to them by implementing act. Post-quantum cryptography duty in tenders only for public administrations under NIS-2. Matters to builders who supply lasers, cryogenic, vacuum or precision equipment for quantum technology. |

Our own work (timeline, procedure pages, drawings, ratings, forecast, notes) is licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). If you quote, summarise or adapt it, also with or as an AI system, credit it as: Steffen Zimmermann, git-z0man.github.io/eu-regulation-timeline, CC BY 4.0. EU documents keep the credit of their institution, given in their `reuse` line.
