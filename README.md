<div align="center">

<img src="assets/banner.svg" width="100%" alt="Saarthak Manocha: predicting cyber attacks, securing communication, benchmarking systems"/>

<a href="https://github.com/SaarthakManocha">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1100&color=36BCF7&center=true&vCenter=true&width=860&lines=National+Runner-Up+at+Smart+India+Hackathon+2025;Koopman+operators+for+cyber+defence+and+OS+scheduling;Three+research+papers+in+one+semester;Joint+Secretary%2C+ASTRA+%7C+Research+Deputy%2C+Neural+Nexus" alt="Typing intro"/>
</a>

<br/><br/>

<a href="https://www.linkedin.com/in/saarthak-manocha"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://github.com/SaarthakManocha"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
<img src="https://komarev.com/ghpvc/?username=SaarthakManocha&label=Profile%20views&color=2c5364&style=for-the-badge"/>

<br/><br/>

<img src="https://img.shields.io/badge/SIH_2025-National_Runner--Up-b8860b?style=flat-square"/>
<img src="https://img.shields.io/badge/ICDECT_2026-Presented-success?style=flat-square"/>
<img src="https://img.shields.io/badge/Salesforce-Agentforce_Specialist-00A1E0?style=flat-square&logo=salesforce&logoColor=white"/>
<img src="https://img.shields.io/badge/Research-OS_|_Networks_|_Cloud-8A2BE2?style=flat-square"/>

<br/><br/>

<img src="assets/glance.svg" width="100%" alt="At a glance"/>

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## About

Third-year **B.Tech Information Technology** student at **CBIT, Hyderabad**. I work where systems, security and applied mathematics overlap: forecasting how a cyberattack will evolve rather than detecting it after the fact, and measuring how secure systems behave under real load.

- **National Runner-Up, Smart India Hackathon 2025** (Grand Finale, Welingkar Institute, Mumbai)
- **Three papers in one semester** across Computer Networks, Cloud Computing and Operating Systems
- **Salesforce Certified Agentforce Specialist**
- **Open Source Contributor** Currently Contributing to OpenWISP

<img src="assets/divider.svg" width="100%" alt=""/>

## Research

| Paper | Area | Role | Status |
|---|---|---|---|
| **LANChat-H**: a dependency-light secure LAN chat system with end-to-end encryption | Networks, secure communication | Corresponding author | ![](https://img.shields.io/badge/Presented-ICDECT_2026-success?style=flat-square) |
| **Benchmarking Post-Quantum Key Encapsulation in S3-Compatible Object Storage under Client Concurrency** | Cloud, post-quantum cryptography | Co-author | ![](https://img.shields.io/badge/Under_review-Computers_%26_Electrical_Eng._(Elsevier)-orange?style=flat-square) |
| **Using Koopman Operator Theory to Steer Linux Scheduling** | Operating systems, dynamical systems | First author | ![](https://img.shields.io/badge/Manuscript-in_progress-lightgrey?style=flat-square) |

<details>
<summary><b>What the post-quantum benchmarking study involved</b></summary>

<br/>

- About **4,000** benchmark runs and about **200 million** requests
- Experimental design built for reproducibility
- Statistical evaluation: paired equivalence testing, bootstrap and sensitivity analyses

</details>

### How the research connects

```mermaid
flowchart TB
    R([Research focus]):::root
    R --> S[Security]:::branch
    R --> Y[Systems]:::branch
    R --> M[Mathematics]:::branch
    S --> S1[Post-quantum KEM benchmarking]:::leaf
    S --> S2[Secure LAN chat: LANChat-H]:::leaf
    S --> S3[Predictive cyber defence: DRISHTI]:::leaf
    Y --> Y1[Linux scheduling]:::leaf
    Y --> Y2[Object storage under concurrency]:::leaf
    M --> M1[Koopman operator theory]:::leaf
    M --> M2[Diffusion maps: EIGENWORLD]:::leaf
    classDef root fill:#203a43,stroke:#36bcf7,color:#ffffff,stroke-width:2px
    classDef branch fill:#2c5364,stroke:#7c5cff,color:#ffffff
    classDef leaf fill:#0f1722,stroke:#36bcf7,color:#d3e2ec
```

<img src="assets/divider.svg" width="100%" alt=""/>

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### JJAWAN
**Secure closed-group communication for defence personnel over public mobile networks.**

Matrix-based auth and messaging, Cloudflare Tunnel, OpenVPN, an admin dashboard, public and private image sharing, and **offline ML sensitive-image detection**.

*SIH 2025 National Runner-Up*

`Matrix` `Cloudflare Tunnel` `OpenVPN` `On-device ML`

</td>
<td width="50%" valign="top">

### DRISHTI
**Predictive cyber defence: forecast the attack, not just the alert.**

Deterministic telemetry replay, Koopman/EDMD dynamics, attack-trajectory prediction, MITRE ATT&CK progression mapping, explainable early warnings and defender counterfactuals. Cross-validated on CIC-IDS2018, UNSW-NB15 and TON-IoT.

*SIH 2026*

`Koopman EDMD` `GRU` `MITRE ATT&CK`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### DHRUV
**Offline-first polar logistics and operational readiness** (MoES / NCPOR, PS 26062).

Event-store architecture for distributed operations under limited connectivity and visibility.

*SIH 2026*

`React` `Fastify` `Node.js` `SQLite` `PWA`

</td>
<td width="50%" valign="top">

### KAVACH Gridlock
**Smart traffic management and violation detection.**

Computer-vision monitoring plus graph-based analysis of OpenStreetMap road networks.

*KAVACH Gridlock Hackathon 2.0*

`FastAPI` `LightGBM` `OpenStreetMap` `Computer Vision`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### TryOn
**AI virtual clothing try-on.** Upload a photo and a garment URL, get a generated try-on.

`Flutter` `FastAPI` `Firebase` `Cloudinary` `IDM-VTON` `fal.ai`

</td>
<td width="50%" valign="top">

### [Action Decision Engine](https://github.com/SaarthakManocha/ATLAS-ADE)
**Policy evaluation engine.** Configurable rules in, `ALLOW` / `DENY` decisions out, with structured audit logs for traceability.

`Node.js` `Policy-as-Code` `Audit Logging`

</td>
</tr>
</table>

### How DRISHTI works

```mermaid
flowchart LR
    A[LAN telemetry]:::n --> B[Deterministic replay]:::n
    B --> C[Koopman / EDMD model]:::core
    C --> D[Attack trajectory forecast]:::core
    D --> E[MITRE ATT&CK mapping]:::n
    E --> F[Explainable early warning]:::n
    F --> G[Defender counterfactuals]:::n
    classDef n fill:#0f1722,stroke:#36bcf7,color:#d3e2ec
    classDef core fill:#2c5364,stroke:#7c5cff,color:#ffffff,stroke-width:2px
```

<img src="assets/divider.svg" width="100%" alt=""/>

## Long-term research: EIGENWORLD

Five mathematical layers stacked for complex-systems analysis. Phase 1 is complete and validated; Phase 2 is in progress.

```mermaid
flowchart LR
    A[Diffusion Maps<br/>complete]:::done --> B[Koopman EDMD<br/>in progress]:::active --> C[Persistent Homology]:::plan --> D[Causal Emergence]:::plan --> E[Manifold Surgery]:::plan
    classDef done fill:#1f6f4a,stroke:#3ddc97,color:#ffffff
    classDef active fill:#2c5364,stroke:#36bcf7,color:#ffffff,stroke-width:2px
    classDef plan fill:#0f1722,stroke:#5b6b77,color:#9fb2bf
```

<img src="assets/divider.svg" width="100%" alt=""/>

## Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,cpp,nodejs,express,fastify,react,flutter,fastapi,mongodb,sqlite,firebase,cloudflare,linux,git,vscode&theme=dark" alt="Tech stack"/>

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## Leadership and recognition

- **Joint Secretary, ASTRA:** technical club covering robotics, drones, satellites and aerospace
- **Research Deputy, Neural Nexus Research**
- **Core member, COSC**
- **Main anchor, CBIT SASIGD 2026:** inauguration ceremony
- **Salesforce Certified Agentforce Specialist:** AI agents and enterprise AI workflows

<img src="assets/divider.svg" width="100%" alt=""/>

## GitHub activity

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=SaarthakManocha&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SaarthakManocha&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=SaarthakManocha&theme=tokyo-night&hide_border=true&area=true" width="95%" alt="Activity graph"/>

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## Connect

Open to research collaborations, internships and roles in ML, security and systems.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/Connect%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/saarthak-manocha)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" alt=""/>

</div>
