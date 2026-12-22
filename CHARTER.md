# Open governance charter for the healthsites.io facility data commons

**Version:** Draft 0.1, 18 December 2026
**Status:** For review by country partners, a ministry of health and the OpenStreetMap community
**Steward:** healthsites.io (Open Healthsite Consulting)
**Licence:** CC BY 4.0. Agreement templates: CC0 1.0. Facility data: ODbL, through OpenStreetMap.

---

## The charter in brief

1. **Health facility data is held in common.** It lives in OpenStreetMap under the ODbL licence. No one owns it alone, including healthsites.io.
2. **Each authority vouches for what it knows.** The Ministry of Health is the validator of record for official status. Communities report what they see on the ground. OpenStreetMap contributors maintain locations.
3. **Communities that contribute data benefit from it.** They get access, credit, paid work and a say in decisions.
4. **We never publish personal data, and we can choose not to publish facility data** when doing so could put people at risk.
5. **We charge for the service, not the data.** Money never buys exclusive data or control over what is published.

---

## 1. Purpose

This charter sets out who can say what about a health facility, who benefits from the data, and how decisions about it are made. A data commons is a form of governance, not a technology. Tools and standards follow from the agreements in this charter.

It puts into practice the CARE principles (Collective benefit, Authority to control, Responsibility, Ethics) alongside FAIR, and aligns with the Health Data Governance Principles and Africa CDC's work towards an African Common Position on health data governance.

## 2. Scope

**Covered:**
- Facility records published through healthsites.io: location, name, type, operator, official codes, operating status, services, capacity and published contact details.
- The healthsites.io website, API and bulk downloads.
- Field campaigns run with healthsites.io methods and partners.

**Not covered:**
- OpenStreetMap itself. OpenStreetMap is governed by its own community and the OpenStreetMap Foundation. healthsites.io follows OpenStreetMap's rules, including its tagging, import and licence policies, and does not override them.
- Personal or patient data. healthsites.io does not collect, hold or publish it in facility records.

**Indigenous and local protocols come first.** CARE was written for Indigenous data governance. Where Indigenous Peoples or local communities have their own data protocols, those take precedence over this charter in that place.

## 3. Roles

| Role | Who | Responsibilities |
|------|-----|------------------|
| **Ministry of Health** | National ministry and district health offices | Validator of record for official facility status, codes and licences. Receives validated data back from campaigns. |
| **National Statistics Office** | National statistics agency | Provides administrative boundaries and codes used to link facilities to places. |
| **Country data collaborative** | Local partners, data stewards, community health workers, local OpenStreetMap community, ministry and statistics office | Sets campaign priorities, collects and validates data, decides what is collected locally, and can ask for data to be withheld. |
| **Field validators** | Trained local data stewards and community health workers | Confirm facility locations, status and services in the field. Paid for validation work. |
| **OpenStreetMap community** | Contributors and local OpenStreetMap groups | Maintain locations and the shared tagging schema through OpenStreetMap's own processes. |
| **healthsites.io stewardship team** | healthsites.io (Open Healthsite Consulting) | Runs the platform, API and campaign method. Reconciles data, publishes outputs, enforces licence and attribution, and reports publicly. Accountable to the partner council. Steward, not owner. |
| **Partner council** | Country collaboratives, OpenStreetMap community, funded partners, healthsites.io | Decides on charter changes, the principles behind pricing, and how revenue is reinvested. |
| **Data users** | Anyone using the data, including API subscribers | Use the data under ODbL, give attribution, and report errors. |
| **Funded partners** | Organisations that co-fund campaigns or the commons | Take part in the partner council. Gain no exclusive rights over the data. |

In the terms used by the Health Data Governance Principles: the data has no single owner and is held in common; healthsites.io acts as **data steward** and **custodian** of its own platform; country collaboratives and the Ministry of Health act as **stewards** for their country; communities and the public are **beneficiaries**.

## 4. Who can say what: the authority matrix

| Facility attribute | Who can assert it | Source of record | Who confirms |
|--------------------|-------------------|------------------|--------------|
| Location and footprint | OpenStreetMap contributors, field validators | OpenStreetMap | Field validation |
| Name and facility type | Field validators, Ministry of Health | Ministry facility list where one exists, otherwise OpenStreetMap | Ministry of Health |
| Official facility code | Ministry of Health | Ministry master facility list | Ministry of Health |
| Administrative area codes | National Statistics Office | Statistics office boundaries | National Statistics Office |
| Registration and licence status | Ministry of Health or licensing body | Ministry of Health | Ministry of Health |
| Emergency designations (for example emergency maternity referral) | Ministry of Health, district health office | Ministry of Health | Ministry of Health |
| Operating status (open, closed, temporarily closed) | Field validators, community health workers, district health offices | Most recent validation | District health office |
| Services offered | Facility staff, field validators | Most recent validation | District health office |
| Capacity (beds, power, water) | Facility staff, field validators | Most recent validation | District health office |
| Contact details | The facility itself, as published by the facility | The facility | Field validators |

**When authorities disagree,** we show both claims with their source and date rather than silently overwriting one. Official status follows the source of record. A field observation that contradicts official status is sent to the Ministry of Health for review.

## 5. Responsibilities across the data lifecycle

Proposed RACI (Responsible, Accountable, Consulted, Informed), for review.

| Stage | Ministry of Health | Statistics office | Country collaborative | OpenStreetMap community | healthsites.io | Users and funders |
|-------|----|----|----|----|----|----|
| **Planning** (campaign scope and priorities) | A | C | R | C | C | I |
| **Collection** (field validation) | I | | R, A | C | C | |
| **Processing** (reconciling names, codes and quality checks) | C | C | C | I | R, A | |
| **Sharing** (OpenStreetMap, API, feedback to ministry) | C | I | R | C | A | I |
| **Analysis** (completeness and quality reporting) | C | C | C | | R, A | I |
| **Use** (decisions and services built on the data) | R | I | I | I | A (terms and attribution) | R |

## 6. CARE in practice

| Principle | Our commitments |
|-----------|-----------------|
| **Collective benefit** | Campaign communities get free full access to the data for their region. They are credited in attribution. Field validators are paid at agreed local rates. Regional health offices are trained to manage their own data. Usage reports go back to each community. A share of subscription revenue is reinvested in campaigns. |
| **Authority to control** | Local partners and the Ministry of Health approve each campaign's scope and the attributes collected. Communities can decline to collect or publish specific attributes. Local tagging conventions are respected. A country collaborative can ask for data to be withheld from healthsites.io outputs. |
| **Responsibility** | Each campaign agreement names the communities and authorities we are accountable to. Anyone can see who validated a record and when. Errors can be reported publicly and are answered within set times. We publish an annual report on use, funding and decisions. CARE applies to existing data too: records in a country are reviewed when a campaign starts there. |
| **Ethics** | No personal data in facility records. Before publishing in conflict areas, or for services whose exposure could endanger patients or staff (for example services for marginalised groups), we review the risk with local partners. When publishing could put people at risk, we stop, as we did for Ukraine in 2022 after consulting colleagues at OCHA and the Humanitarian Data Exchange (HDX). No exclusive data deals. |

## 7. Levels of access

| Level | Who | What they get | Conditions |
|-------|-----|---------------|------------|
| **Open data** | Everyone | All facility data in OpenStreetMap | ODbL licence and attribution |
| **Free API** | Everyone | Up to 50 API calls a day | ODbL attribution, terms of use |
| **Paid service** | Organisations | Higher volumes, bulk downloads, validated and versioned feeds, support and service levels | Subscription agreement |
| **Campaign community access** | Country collaboratives | Free full access for their region | Campaign partner agreement |
| **Withheld** | No one, through healthsites.io | Data not republished for safety reasons | Withholding decision, publicly logged |

**What money cannot buy.** Every validated fact is published openly. Paying buys reliability and convenience, not facts that others cannot get.

**What withholding means.** We can stop republishing data through healthsites.io and decline to add it through campaigns. We cannot remove data that others have added to OpenStreetMap. That follows OpenStreetMap's own processes.

## 8. How decisions are made

| Decision | Who decides | Who is consulted | How |
|----------|-------------|------------------|-----|
| Campaign scope in a country | Country collaborative with the Ministry of Health | healthsites.io, local OpenStreetMap community | Campaign partner agreement |
| Changes to the tagging schema | OpenStreetMap community | healthsites.io, country collaboratives | OpenStreetMap proposal process |
| Withholding data from healthsites.io outputs | healthsites.io, on a request from local partners or on its own risk assessment; can act immediately | Country collaborative; in humanitarian crises, OCHA and the Humanitarian Data Exchange (HDX); partner council informed | Public log, without revealing sensitive detail |
| API tiers and prices | healthsites.io | Partner council | Within the rule "charge for the service, not the data" |
| Share of revenue reinvested in campaigns | Partner council | Country collaboratives | Set yearly |
| Admitting funded partners | Partner council | | Conflict-of-interest check |
| Changes to this charter | Partner council | Public comment for 30 days | Versioned on GitHub |

**Funders and subscribers** never get exclusive data, a veto over openness, or control over what is published. Funded partners hold a minority of seats on the partner council. healthsites.io publishes a yearly list of its funders and subscribers by category.

## 9. Corrections, disputes and grievances

- **Report an error** through the healthsites.io contact form, an OpenStreetMap note, or a campaign's local channel.
- **Response times:** we acknowledge reports within 5 working days and resolve or explain within 30 days.
- **Disputes between authorities** are handled with the authority matrix (section 4). Both claims stay visible until resolved.
- **Grievances** about how this charter is applied can be raised with the partner council, which responds in writing.

## 10. Privacy

- Facility records contain no personal data. Contact details are limited to those a facility publishes itself.
- Validators' identities are held privately. Published validation records name a role and organisation, not a person, unless the validator agrees.
- healthsites.io is registered in the Netherlands and follows the GDPR. Our privacy policy is published on the healthsites.io GitHub wiki.

## 11. Agreements that put the charter into effect

| Agreement | Between | Covers |
|-----------|---------|--------|
| Memorandum of understanding | healthsites.io and institutional partners | Shared aims, roles, reference to this charter |
| Campaign partner agreement | healthsites.io, country collaborative, Ministry of Health | Campaign scope, attributes collected, payment of validators, community access, withholding |
| Data sharing agreement | healthsites.io and data providers | Data supplied, licence compatibility with ODbL, attribution, quality |
| Subscription agreement | healthsites.io and subscribers | Service level, attribution, acceptable use, no exclusivity |

Each agreement checks against the data sharing checklist: agreed purpose, legal basis, interoperability, technical safeguards, risks from combining datasets, third-party intermediaries and regular review.

The templates are published in the `agreements` folder of the governance repository under CC0, so partners can use them in their own contracts without attribution. They are a starting point and must be adapted to local law.

## 12. Review

The charter is reviewed every year by the partner council, and whenever a new country collaborative joins. Draft 0.1 becomes version 1.0 once at least two country partners and one ministry of health have reviewed it. It is published at github.com/healthsites/governance, where anyone can comment in the repository's discussion forum.

**Licensing.** This charter is licensed CC BY 4.0. Anyone may adapt it, provided they credit healthsites.io, say what they changed, and do not suggest that healthsites.io endorses their version. The healthsites.io name and logo are not covered by the licence.

---

## Open questions for reviewers

1. **Partner council:** how many seats, who holds them, and the cap on seats for funded partners.
2. **Revenue reinvestment:** what share of subscription revenue goes back into campaigns.
3. **Response times:** are 5 and 30 working days realistic with current capacity?
4. **Campaign community access:** which organisations count, and for how long access lasts.
5. **Derived products:** should products built on the data, such as a Location Validation Index, be open or part of the paid service?
6. **Stewardship:** Open Healthsite Consulting is the legal entity that manages the healthsites.io Digital Public Good, and it drives data validation and supports local data stewards through [campaigns](https://campaigns.healthsites.io/). How should country partners share in guiding that work?
7. **Validator identity:** how much of a validator's identity should signed validation records show?

---

## Appendix: alignment with reference frameworks

| Charter section | CARE | Health Data Governance Principles | Data Governance Toolkit |
|-----------------|------|-----------------------------------|-------------------------|
| 3. Roles | Responsibility | Establish data rights and ownership: define clear governance roles | Roles and responsibilities taxonomy |
| 4. Authority matrix | Authority to control | Build trust in data systems | Decision provenance |
| 5. Lifecycle RACI | Responsibility | Define clear governance roles and responsibilities | RACI across the data lifecycle |
| 6. CARE in practice | All four | Promote equitable benefits from health data | Alignment with FAIR and CARE |
| 7. Levels of access | Collective benefit | Define multiple levels of data access | Sharing checklist |
| 8. Decisions | Authority to control | Support multi-sector partnerships; health data trusts and cooperatives | Coordination and oversight roles |
| 9. Corrections and grievances | Responsibility | Implement inclusive data feedback mechanisms | Accountability and redress |
| 10. Privacy | Ethics | Ensure data security; consider marginalised groups | Protection of privacy |

**References:** healthsites.io CARE principles (github.com/healthsites/care-principles); Transform Health, *Health Data Governance Principles* (2022); *Data Governance Toolkit: Navigating Data in the Digital Age*; Africa CDC *Digital Transformation Strategy* (2023) and Health Data Governance flagship initiative.
