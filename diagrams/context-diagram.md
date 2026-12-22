# Context diagram: editable version

This diagram shows how healthsites.io works today and where it invites alignment with [Project Weave](https://projectweave.tech). It is written in [Mermaid](https://mermaid.js.org), a text format that GitHub draws as a diagram. The explanation is in [CONTEXT.md](../CONTEXT.md).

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

**Solid lines** are in place today. **Dashed lines** are proposed.

## Propose an update

1. [Open this file in the GitHub editor](https://github.com/healthsites/governance/edit/main/diagrams/context-diagram.md). You need a free GitHub account.
2. Change the text between the two lines of backticks. Use the Preview tab to see the result.
3. Choose **Commit changes**, then **Propose changes**, and say what you changed and why.

Not sure about the wording, or no GitHub account? Start a thread in [Discussions](https://github.com/healthsites/governance/discussions), or email sharehealthdata@healthsites.io.

Please keep proposed work on dashed lines, and name a partner only with their agreement.

## Use it in your own work

Copy the Mermaid text into any tool that supports it. The diagram is licensed [CC BY 4.0](../LICENSE): credit healthsites.io, say what you changed, and do not suggest that healthsites.io or Project Weave endorses your version.

## For maintainers

This file is the reference version. The image at [images/context-diagram.png](../images/context-diagram.png) is a designed copy. When a change is accepted here, update the image to match.
