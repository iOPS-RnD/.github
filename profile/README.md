# iOPS — Intelligent Operated Power System

**iOPS-RnD** is the GitHub home for the **iOPS — Intelligent Operated Power System** research and development initiative.

iOPS brings together R&D activities, open-source software, synthetic power-system models, data, specifications and shared knowledge supporting the development of intelligent and reliable power-system operation.

The initiative focuses on how power-system engineering, information modelling, semantic technologies, advanced analytics and artificial intelligence can be combined to support the **control room of tomorrow**.

## Focus areas

iOPS activities include:

- power-system analysis and simulation;
- operational decision support;
- Common Information Model (CIM) and standards-based interoperability;
- semantic technologies and knowledge graphs;
- AI and natural-language interaction with power-system information;
- Wide Area Monitoring, Protection and Control (WAMPAC);
- PMU and high-resolution measurement data;
- data quality, validation and conformity assessment;
- DataOps, ModelOps and SchemaOps;
- synthetic and open power-system models;
- digital twins and integration of engineering, asset and operational information.

iOPS is an **umbrella R&D initiative**, not a single project. Individual projects, software components and research assets have their own repositories and lifecycles.

## R&D projects

### [Talk2PowerSystem](https://github.com/statnett/Talk2PowerSystem)

Talk2PowerSystem investigates how knowledge graphs and Large Language Models can allow engineers and applications to interact with CIM-based power-system information using natural language while maintaining traceability, explainability and alignment with industry standards.

The project provides an important technical foundation for several subsequent iOPS activities.

*Status: closed. Hosted by Statnett.*

Related repositories include:

- [`Talk2PowerSystem`](https://github.com/statnett/Talk2PowerSystem) — project documentation, datasets, demonstrations and integration;
- [`Talk2PowerSystem_LLM`](https://github.com/statnett/Talk2PowerSystem_LLM) — Large Language Model and AI components;
- [`Talk2PowerSystem_UI`](https://github.com/statnett/Talk2PowerSystem_UI) — user-interface components.

### Talk2PowerSystem Phase 2

Phase 2 continues the Talk2PowerSystem work. It is planned to be hosted within iOPS-RnD, either by moving the existing repositories or by starting new ones.

*Status: active. Continues [Talk2PowerSystem](https://github.com/statnett/Talk2PowerSystem).*

### [p-SWAMP](https://lfenergy.org/projects/p-swamp/)

**Power Stability Wide Area Monitoring Protection (p-SWAMP)** provides an open and extensible R&D environment for future Wide Area Monitoring, Protection and Control innovation.

The project combines PMU-based monitoring, power-system analysis, advanced decision support and technologies developed through related iOPS activities.

p-SWAMP is maintained through its own project organisation while forming part of the wider iOPS R&D ecosystem. A fork within iOPS-RnD is under consideration.

*Status: active. Hosted by LF Energy. Draws on results from [Talk2PowerSystem](https://github.com/statnett/Talk2PowerSystem).*

Related repositories include:

- `p-SWAMP` (planned) — fork of p-SWAMP within iOPS-RnD, under consideration;
- [`CIM4Supervision`](https://github.com/iOPS-RnD/CIM4Supervision) — CIM extension for power system supervision with enhanced PMU support;
- [`CIM4Disturbance`](https://github.com/iOPS-RnD/CIM4Disturbance) — CIM extension for disturbance modelling with PMU-based detection.

### [INNO4GRID](https://inno4grid.eu/)

INNO4GRID investigates new approaches for power-system supervision and operation, including the use of PMU information, grid-state information and intelligent decision support.

INNO4GRID builds on technology and concepts developed through Talk2PowerSystem and related iOPS activities.

*Status: active. Hosted by the INNO4GRID consortium. Draws on results from [Talk2PowerSystem](https://github.com/statnett/Talk2PowerSystem).*

## Shared research assets

### [Nordic44](https://github.com/statnett/Nordic44)

Nordic44 is a synthetic model of the Nordic high-voltage transmission system represented using the IEC Common Information Model (CIM).

It supports research, interoperability testing, simulation, model validation and demonstrations without exposing operationally sensitive grid information.

The synthetic-model work is evolving towards the next generation of shared Nordic research models within iOPS.

### Nordic-SO

Shared synthetic power-system model, replacing Nordic44.

### [resources](https://github.com/iOPS-RnD/resources)

The `resources` repository contains information and material intended to be reused across iOPS projects, including:

- common architecture and concepts;
- standards and interoperability guidance;
- reusable diagrams;
- documentation templates;
- examples and demonstrations;
- common data and metadata conventions;
- research and training material;
- iOPS branding and presentation material.

Project-specific information remains in the individual project repositories.

### [CIM4Supervision](https://github.com/iOPS-RnD/CIM4Supervision)

CIM extension for power system supervision with enhanced PMU support.

### [CIM4Disturbance](https://github.com/iOPS-RnD/CIM4Disturbance)

CIM extension for disturbance modelling with PMU-based detection.

## Shared software and tooling

Several reusable open-source components support more than one iOPS activity.

### [KGraphPy](https://github.com/statnett/KGraphPy)

Python tooling for standards-based knowledge graphs, with particular support for CIM/CGMES data handling, RDF, dataset packaging, metadata and DataOps/ModelOps workflows.

### [KGVerifyPy](https://github.com/statnett/KGVerifyPy)

Python tooling for validation of standards-based knowledge graphs, including SHACL-based validation and validation workflows for CIM/CGMES and related semantic models.

Additional reusable libraries and tools may be moved into or developed directly within the `iOPS-RnD` organisation as the initiative evolves.

## Repository organisation

The intended structure is:

``` text
iOPS-RnD/
│
├── .github
│     Organisation profile and common GitHub community files
│
├── CIM4Disturbance
│     CIM extension for disturbance modelling with PMU-based detection
│
├── CIM4Supervision
│     CIM extension for power system supervision with enhanced PMU support
│
├── resources
│     Shared public information and reusable resources
│
├── management                    [PRIVATE]
│     iOPS programme coordination and protected information
│
├── Talk2PowerSystem Phase 2 (name to be decided) [PLANNED]
│
├── p-SWAMP                       [PLANNED]
│     fork of p-SWAMP within iOPS-RnD, under consideration
│
└── future R&D projects and shared components
```

Not every project associated with iOPS needs to be hosted directly within this organisation. Projects may have their own GitHub organisations, consortium repositories or other governance arrangements while still collaborating within the iOPS ecosystem.

## Open by design

A key objective of iOPS is to make research results, synthetic data, specifications and reusable software openly available whenever possible.

Open resources make it possible to:

- reproduce research results;
- collaborate across organisations and projects;
- test interoperability;
- provide realistic examples without exposing protected grid information;
- reuse results in subsequent R&D projects;
- engage vendors, universities, research institutes and other system operators.

Information that is operationally sensitive, commercially protected, partner-confidential or otherwise unsuitable for publication is kept outside the public repositories.

## Standards and interoperability

iOPS favours established and open standards wherever practical.

Important technologies and standards include:

- IEC Common Information Model — IEC 61970, IEC 61968 and IEC 62325;
- CGMES and Network Code CIM profiles;
- RDF, RDFS and related semantic-web technologies;
- SHACL;
- JSON-LD;
- SPARQL;
- DCAT;
- PROV-O;
- GeoSPARQL;
- IEC 61850;
- relevant BIM and IFC standards.

The goal is not to create an iOPS-specific information ecosystem, but to demonstrate how existing and emerging standards can be combined in practical power-system R&D.

## Collaboration

iOPS is intended as a collaborative environment.

Individual repositories define their own contribution requirements, governance and licences. Shared organisation-level contribution and security guidance is maintained through the `.github` repository.

Researchers, system operators, universities, technology providers and open-source communities are encouraged to reuse the public results and participate through the relevant project repositories.

## Task naming

Task titles classify the work by project, task and type. The GitHub issue number is the identifier, and the title carries the classification.

- Project work: `<PREFIX>-<TASK>-<TYPE> Title`. The task is required.
- Shared work across projects: `IOPS-<TYPE> Title`, with no task and the type MG or IN.

| Project                              | Prefix |
|--------------------------------------|--------|
| Talk2PowerSystem (including Phase 2) | `T2PS` |
| p-SWAMP                              | `PSP`  |
| INNO4GRID                            | `I4G`  |

| Type | Name              | Description                                                                                                                |
|------|-------------------|----------------------------------------------------------------------------------------------------------------------------|
| `UC` | Use Case          | Operational scenario, actor, expected outcome and acceptance criteria; written so that it can be the basis for validation. |
| `DD` | Detailed Design   | Design required to satisfy one or more Use Cases.                                                                          |
| `IM` | Implementation    | Implementation of the design.                                                                                              |
| `TV` | Test & Validation | Shows that the scenario of the originating Use Case works as intended; not a traditional test report.                      |
| `RV` | Review            | Peer review of design, implementation, ontology, architecture or validation.                                               |
| `DP` | Deployment        | Used where there is an actual deployment milestone.                                                                        |
| `MG` | Management        | Actions, decisions, coordination and reporting.                                                                            |
| `IN` | Infrastructure    | Environments, repositories, tooling and hosting.                                                                           |

Project work uses MG and IN only when the project has a task for that work.

Project work starts from a Use Case. DD, IM, TV, RV and DP issues are sub-issues of a UC issue, and a TV issue validates against its originating Use Case. The Use Case may belong to another project: it is the shared definition, and each project's implementation and validation hang under it.

A task has exactly one assignee, the responsible person. Contributions from other organisations are described in the issue text.

Tasks are planned and followed up in the organisation's private management repository; issues in the public repositories are each handled by a task there.

Examples: `T2PS-T1.2-UC Operator asks for the loading of a transmission line` (project work) and `IOPS-MG Agree the quarterly reporting schedule` (shared work). Each project lists its tasks in its own README.

## Issue types and labels

Issue types say what kind of issue it is; labels say what it concerns. Task titles follow the task naming.

| Issue type | Description                                                                                                                                                                  |
|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Task       | Planned work in a project or shared across projects. The title follows the task naming.                                                                                      |
| Bug        | An error in something published: a page, model, data set or software.                                                                                                        |
| Feature    | A suggestion or need for something new or improved (a function, term, model, data set or page), also from outside contributors. When accepted, it becomes one or more tasks. |
| Question   | A request for information or clarification.                                                                                                                                  |

| Label              | Description                                            |
|--------------------|--------------------------------------------------------|
| `Documentation`    | Guides, specifications, READMEs and wiki pages.        |
| `Testing`          | Test material: test cases, test data and test tooling. |
| `Demo`             | Demonstrations and demo material.                      |
| `Code`             | Source code and scripts.                               |
| `MetaData`         | Ontologies, vocabularies, profiles and schemas.        |
| `InstanceData`     | Models and data sets.                                  |
| `good first issue` | Good for newcomers.                                    |
| `help wanted`      | Extra attention is needed.                             |

GitHub's default labels (accessibility, bug, duplicate, enhancement, invalid, question, wontfix) are also available.

## About the name

**iOPS** stands for **Intelligent Operated Power System**.

`iOPS-RnD` is the GitHub organisation used for the research and development activities associated with the iOPS initiative.
