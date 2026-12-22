# healthsites.io in context

healthsites.io helps the people who know health facilities best keep an open record of them in OpenStreetMap. This page shows how that works today, and where we are inviting alignment with [Project Weave](https://projectweave.tech).

![Diagram: how healthsites.io works today and where it invites alignment with Project Weave](images/context-diagram.png)

<details>
<summary>Text version of the diagram</summary>

```mermaid
flowchart TB
  subgraph TODAY["In place today"]
    KNOW["<b>People who know facilities</b><br/>data stewards, mappers,<br/>health workers, ministries"]
    OSM[("<b>OpenStreetMap</b><br/>the commons:<br/>open facility data, ODbL")]
    HS["<b>healthsites.io</b><br/>a Digital Public Good,<br/>operated by Open<br/>Healthsite Consulting"]
    USE["<b>People who use the data</b><br/>health, humanitarian<br/>and research teams"]
    KNOW -->|"map and validate"| OSM
    OSM -->|"facility data"| HS
    HS -->|"API and downloads"| USE
  end

  subgraph INVITE["Proposed: the alignment we invite"]
    CHARTER["<b>Governance charter</b><br/>draft, open for comment:<br/>who can vouch for what"]
    REC["<b>Signed validation records</b><br/>who confirmed what,<br/>and when"]
  end

  subgraph WEAVE["Open trust protocols"]
    PW["<b>Project Weave</b><br/>connects communities,<br/>builders and funders"]
    DTG["<b>Decentralized Trust Graph</b><br/>protocols written by an<br/>open working group"]
    PW -->|"puts to work"| DTG
  end

  KNOW -.->|"agree the rules"| CHARTER
  CHARTER -.->|"sets who can sign"| REC
  DTG -.->|"a way to sign"| REC
  REC -.->|"show who vouched"| HS

  classDef core fill:#ffd84a,stroke:#101418,stroke-width:2px,color:#101418
  classDef plan fill:#ffffff,stroke:#101418,stroke-width:2px,stroke-dasharray:6 4,color:#101418
  classDef base fill:#eef2f5,stroke:#3b4651,color:#101418
  classDef group fill:none,stroke:#8a96a3
  class TODAY,INVITE,WEAVE group
  class HS core
  class CHARTER,REC plan
  class KNOW,OSM,USE,PW,DTG base
```

</details>

**Solid lines** are in place today. **Dashed lines** are proposed and not yet built.

## What healthsites.io does today

Data stewards, health workers, ministries and mappers record health facilities in OpenStreetMap, where the data is open to everyone under the ODbL. healthsites.io makes that data easy to find and use, and runs field campaigns to improve it. In Saint-Louis, Senegal, a local team validated 398 facilities in 2022. Who takes part differs from country to country.

## What is missing

The map can say that a facility is open. It cannot easily show who confirmed that, with what authority, or whether it is still true. Our [draft charter](CHARTER.md) proposes who can vouch for each fact: ministries for official status, communities for what they see on the ground, mappers for location.

## Where we invite alignment

Project Weave brings communities to open protocols for trust. We see three places to work together:

1. **Governance.** Does the charter's model of many authorities, each vouching for what it knows, fit a trust graph?
2. **Signed records.** Could the Decentralized Trust Graph protocols let a data steward or ministry sign what they confirm, and withdraw it later?
3. **A first community.** Could a health facility campaign in Senegal be a place to try this?

This is an invitation. Project Weave has not reviewed or endorsed this page, and no partnership is in place.

## Join in

Comment in [Discussions](https://github.com/healthsites/governance/discussions), or email sharehealthdata@healthsites.io.
