---
layout: page
title: CRA Voluntary Reporting - Quick Guide
---

*Informational guidance; not legal advice.*

## Who may report, and what?

Under [CRA Article 15(1)–(2)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_15), manufacturers and other individuals or organisations may voluntarily report:

- vulnerabilities in products with digital elements, or cyber threats that could affect their risk profile;
- incidents affecting the security of those products, or near misses that could have caused such an incident.

## When, where and how?

Article 15 applies from **11 December 2027** ([Art. 71(2)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_71)). It does not impose a reporting deadline. The recipient is a coordinating CSIRT **or** ENISA; [Art. 16](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_16) provides for the Single Reporting Platform (SRP).

The [ENISA SRP FAQ](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/frequently-asked-questions) states that voluntary reporting is not yet supported and is planned for a future phase (Q4, Q6, Q27; FAQ updated 17 November 2026, checked 31 December 2026). No activation date is given; the statutory application date is distinct.

While the voluntary channel is unavailable, ENISA advises non-manufacturers to contact the relevant national CSIRT directly about vulnerabilities or other security issues (FAQ Q30). For vulnerabilities, [NIS2 Art. 12(1)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32022L2555#art_12) provides a separate coordinated vulnerability disclosure (CVD) route through the designated national CSIRT coordinator, with anonymity on request. Such contact is not a CRA voluntary SRP submission.

**Recommended practice:** follow the recipient's current submission instructions and identify the product, issue and known facts. Do not use a mandatory-reporting workflow merely to submit a voluntary report; ENISA notes non-manufacturer submissions may be marked invalid (FAQ Q30).

![CRA voluntary reporting decision flow: check independent duties, then Article 15 applicability and channel availability](../images/figure-voluntary-reporting-flow.png)

## Does voluntary reporting replace any obligation?

No. Check applicable duties independently:

- **Manufacturers:** follow the [manufacturer checklist](/CRA/checklists/Manufacturers_September_Checklist.html) for Art. 14, which applies from 11 September 2026, including in-scope products placed on the market before 11 December 2027 ([Art. 69(3)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_69)). Where applicable, [Art. 13(6)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_13) separately requires reporting identified integrated-component vulnerabilities upstream to the component manufacturer or maintainer, even without active exploitation (see [Commission guidance, paragraph 218](https://publications.europa.eu/resource/cellar/dcbc848b-e227-11f1-aefc-01aa75ed71a1.0006.01/DOC_1#page=55)), plus remediation under Annex I, Part II, and sharing of relevant code or documentation if a modification has been developed to address the vulnerability. The [Commission guidance, paragraphs 223–225](https://publications.europa.eu/resource/cellar/dcbc848b-e227-11f1-aefc-01aa75ed71a1.0006.01/DOC_1#page=56) limits upstream reporting to the integrated version and vulnerabilities in the component itself. It says no upstream report is required if the manufacturer can confirm the component manufacturer or maintainer already knows of the vulnerability, the component no longer has a maintainer, or the manufacturer no longer relies on the original maintainer for new versions or security fixes.
- **Stewards:** [Art. 24(1)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_24) requires a policy fostering developers' voluntary vulnerability reporting, not a duty for each developer to report. Art. 24(3) separately applies Art. 14(1) to the extent stewards are involved in product development; Art. 14(3) and (8) apply insofar as severe product-security incidents affect the development network and information systems they provide. See the [steward checklist](/CRA/checklists/Stewards_December_Checklist.html). Arts. 13(6) and 24 apply from 11 December 2027; check transitional provisions ([Art. 69](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_69)) for existing products.

## What happens after a voluntary report?

Under Art. 15(3)–(5), mandatory reports may receive priority. Where a third party reports an actively exploited vulnerability or severe incident affecting product security, the coordinating CSIRT informs the manufacturer without undue delay. Coordinating CSIRTs and ENISA must keep the information confidential and appropriately protected. Reporting voluntarily does not impose duties that would not otherwise apply, without prejudice to criminal-offence prevention, investigation, detection and prosecution.

## Scope and related work

Check ENISA for voluntary SRP activation and procedural updates before relying on this page. Unresolved practical questions on Art. 13(6), including missing or unresponsive maintainers, are tracked separately ([#112](https://github.com/ossf/wg-globalcyberpolicy/issues/112), [#139](https://github.com/ossf/wg-globalcyberpolicy/issues/139)). This guide also excludes pooled disclosure ([#121](https://github.com/ossf/wg-globalcyberpolicy/issues/121)) and global obligations ([#140](https://github.com/ossf/wg-globalcyberpolicy/issues/140)). See [#110](https://github.com/ossf/wg-globalcyberpolicy/issues/110) for the steward checklist wording.
