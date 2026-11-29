# Horologium

**An evolving toolkit for agentic systems engineering, grounded in a traceable QMS standard.**

Horologium is being developed to support mechanical, electronics, firmware, and software work from concept to verified release. The repository currently contains configuration scaffolding and a project documentation and traceability standard; reusable agents, skills, hooks, and prompts are planned building blocks, not yet a complete installable toolkit.

The [QMS standard](src/qms/Project_Documentation_and_Traceability_Standard.md) defines the document lifecycle, requirements hierarchy, traceability, naming, versioning, templates, and tailoring guidance. Safety and security are treated as cross-cutting design inputs and traced through implementation and verification.

> **Status:** Early development. Interfaces and layout may change before `v1.0.0`.

---

## Table of Contents

- [Horologium](#horologium)
  - [Table of Contents](#table-of-contents)
  - [Why Horologium](#why-horologium)
  - [What's Inside](#whats-inside)
  - [Lifecycle Coverage](#lifecycle-coverage)
    - [Disciplines](#disciplines)
  - [Safety and Security by Design](#safety-and-security-by-design)
    - [Safety](#safety)
    - [Security](#security)
    - [Where they meet](#where-they-meet)
    - [Safe operation of the agents themselves](#safe-operation-of-the-agents-themselves)
    - [Standards](#standards)
  - [Repository Layout](#repository-layout)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
    - [Initialize a Project](#initialize-a-project)
  - [Usage](#usage)
  - [Conventions](#conventions)
  - [Versioning](#versioning)
  - [Contributing](#contributing)
  - [Roadmap](#roadmap)
  - [License](#license)

---

## Why Horologium

Hardware-software products fail at the seams: a requirement that never reached the firmware, a trade study nobody can reproduce, a test that verifies the wrong thing. Agentic workflows can help, but only if they are structured, repeatable, and traceable.

Horologium is intended to provide that structure:

- **Reusable.** The goal is a toolkit that can be shared across projects.
- **Cross-discipline.** Mechanical, electronics, firmware, and software share one process and one vocabulary.
- **Traceable.** Requirements link to their sources, implementations, and verification evidence; other artifacts are linked where relevant.
- **Safe and secure by design.** Hazards and threats are identified early, turned into requirements, and verified like any other requirement.
- **Deterministic where it matters.** Planned automation can enforce checks mechanically; current QMS guidance defines the review and approval controls.
- **Baselined.** The QMS standard governs document versions and project baselines, enabling deliberate changes.

The name comes from the Latin *horologium*, "timepiece": a system whose parts only work because each was specified, built, and verified against the others.

---

## What's Inside

| Component | Purpose |
|-----------|---------|
| **Agent scaffolding** | `.github/agents/` is reserved for reusable agent definitions. |
| **Skills and prompts** | `.github/skills/` and `.github/prompts/` provide the planned locations for reusable procedures and prompts. |
| **Hooks and workflows** | `.github/hooks/` and `.github/workflows/` are reserved for future automation. |
| **Repository instructions** | `.github/copilot-instructions.md` and `.github/instructions/` contain current agent and repository guidance, including Git-flow. |
| **QMS standard and templates** | [`src/qms/Project_Documentation_and_Traceability_Standard.md`](src/qms/Project_Documentation_and_Traceability_Standard.md) defines document types, traceability, conventions, and example templates. |

> The agent, skill, prompt, hook, and workflow locations are scaffolding; not all planned components are implemented yet.

---

## Lifecycle Coverage

The QMS standard organizes engineering work around a V-model: requirements are decomposed into implementation levels, then verified and validated with bidirectional traceability.

| Phase | What it produces | Artifacts defined in the standard |
|-------|------------------|-------------------------|
| **1. Product definition** | Product vision, features, roadmap, and KPIs; the PRD informs downstream documents but is not itself in the formal requirements traceability chain | Product Requirements Document (PRD) |
| **2. Planning and governance** | Project, development, configuration, quality, and verification plans | PMP, SDP, SCMP, SQAP, SVVP |
| **3. Requirements** | Stakeholder and user needs decomposed into system, software, electronic hardware, and mechanical requirements; safety and security requirements apply across disciplines | StRS, URS, SysRS, SwRS, HwRS, MechRS, SafetyRS, SecRS |
| **4. Architecture and design** | System and discipline architectures, detailed designs, interface definitions, and recorded decisions; these support requirements without replacing them | SAD, SArchD, SDD, ElecDD, MechDD, ICD, ADR |
| **5. Verification & validation** | Test plans and reports linked to requirements, plus the authoritative requirements traceability matrix | StRTP/URTP/SysRTP/SwTP/HwTP/MechTP, corresponding reports, RTM |
| **6. Release and sustainment** | Baselines, release information, operational and service documentation, and software bill of materials | SCMP, RELNOTES, INST, OPS, SRV, SBOM |

### Disciplines

- **Mechanical:** structure, thermal, tolerancing, manufacturability
- **Electronics:** schematics, power, signal integrity, EMC, bring-up
- **Firmware:** drivers, real-time behavior, bootloaders, hardware abstraction
- **Software:** services, tooling, integration, CI

---

## Safety and Security by Design

Safety and security are engineered in from the first requirement and carried through to release. They are not a separate review bolted on at the end.

### Safety

Preventing the system from harming people, property, or the environment.

- Hazard identification and risk assessment at concept stage (for example HARA or STPA)
- Safety requirements derived from hazards, with full traceability
- Fault analysis during design (FMEA, fault tree analysis)
- Defined safe states, fault handling, and watchdog strategies carried into firmware and hardware design
- Verification evidence linked to every safety requirement

### Security

Protecting the system from misuse and attack.

- Threat modeling and risk assessment (for example STRIDE or attack trees)
- Security requirements for authentication, secure boot, signed updates, key management, and interface hardening
- Least privilege, defense in depth, and minimal attack surface as default design rules
- Supply-chain hygiene: SBOM, component provenance, and dependency review
- A defined vulnerability-handling and update path before release

### Where they meet

A security flaw can create a hazard, and a safety mechanism can open an attack path. The QMS standard treats safety and security as cross-cutting concerns, with dedicated requirements, risk artifacts, and verification links so that conflicts can be addressed during design.

### Safe operation of the agents themselves

Agentic workflows need guardrails too. Horologium follows these defaults:

- Least-privilege tool permissions per agent
- Human approval for destructive, irreversible, or externally visible actions
- No secrets in prompts, logs, or generated artifacts
- Hooks, where implemented, that block unsafe operations mechanically
- An audit trail of agent actions and decisions

### Standards

The toolkit is standard-agnostic. Templates and skills can be tailored to the framework your domain requires, such as IEC 61508, ISO 26262, ISO 14971 and IEC 62304, DO-178C and DO-254, ISO/SAE 21434, or IEC 62443.

> Horologium supports the engineering process and produces evidence. It does not replace qualified safety or security assessment, or formal certification.

---

## Repository Layout

```text
horologium/
├── .github/
│   ├── agents/                # Scaffold for agent definitions
│   ├── copilot-instructions.md
│   ├── hooks/                 # Scaffold for hooks
│   ├── instructions/          # Repository and Git-flow instructions
│   ├── prompts/               # Scaffold for prompts
│   ├── skills/                # Scaffold for skills
│   └── workflows/             # Scaffold for workflows
├── src/
│   ├── docs/         # Documentation
│   ├── qms/          # Documentation and traceability standard
│   ├── references/   # Reference material
│   └── site/         # Site content scaffold
├── LICENSE
└── README.md
```

The standard describes a fuller project-level document structure; this repository is currently a smaller authoring scaffold.

---

## Getting Started

### Prerequisites

- Git
- A Markdown editor or viewer

### Installation

```bash
git clone https://github.com/doevelopper/Horologium.git
cd Horologium
```

There is no installer or supported agent-runtime integration yet.

### Initialize a Project

Horologium does not yet provide a project-initialization command. To apply its documentation method:

1. Read the [QMS standard](src/qms/Project_Documentation_and_Traceability_Standard.md), especially its hierarchy, naming, traceability, and versioning sections.
2. Select and tailor the document set for the project; record omissions and tailoring decisions in the SCMP as described in §16.
3. Start with the PRD and project governance documents, then create the applicable requirements and supporting design and verification documents using the standard's templates.
4. Baseline approved documents and maintain traceability as changes are made.

---

## Usage

A typical project documentation flow is:

1. **Define the product.** Record the vision, features, and release priorities in the PRD. Treat it as an input to, not a row in, the formal requirements traceability chain.
2. **Plan and govern.** Establish the project, development, configuration, quality, and V&V plans.
3. **Derive requirements.** Trace stakeholder needs through user and system requirements to the applicable software, electronic hardware, and mechanical requirements. Add safety and security requirements where applicable.
4. **Design and decide.** Develop architecture and design artifacts alongside requirements; record significant decisions and define interfaces.
5. **Verify and validate.** Link test plans and reports to requirements and maintain the RTM as the authoritative traceability source.
6. **Release and sustain.** Capture the approved baseline and provide release, operational, service, and supply-chain documentation.

---

## Conventions

- **One role per agent, one job per skill.** Keep components small and composable.
- **Requirements are atomic and testable.** Give each a unique ID, rationale, MoSCoW priority, applicability where needed, and verification coverage.
- **Decisions are recorded.** Trade studies and architecture choices are stored with their rationale and rejected alternatives.
- **Traceability is bidirectional.** Link requirements to their parents and verification evidence; the RTM is authoritative.
- **Use MoSCoW consistently.** The QMS crosswalk maps M → Must, R → Should, O → Could, and E → Won't this time. C is applicability, not a priority; new requirement IDs do not use C.
- **Keep priorities release-specific.** Record a priority for each requirement and target release; its explicit MoSCoW Priority field is authoritative.
- **Version documents and items separately.** When a requirement changes, increment its item version and the containing document version; follow the QMS change-control process.
- **Hazards and threats are first-class.** Each has an ID, a risk rating, a mitigation, and a linked requirement and verification.
- **Secure and safe defaults.** Least privilege, fail-safe behavior, and no hard-coded secrets unless a documented decision says otherwise.
- **Use automated gates where implemented;** until then, follow the applicable review and approval controls.

---

## Versioning

For project documentation, follow the QMS standard's [versioning rules](src/qms/Project_Documentation_and_Traceability_Standard.md#6-versioning), which distinguish document-level versions from item-level requirement, test-case, and decision versions. The SCMP governs baselines and configuration control.

---

## Contributing

Contributions are welcome. To propose a new agent, skill, or hook:

1. Open an issue describing the problem and the intended scope.
2. Follow the structure of an existing component in the same category, where one exists.
3. Include an example of the component in use.
4. Update related documentation and tests where applicable.

Follow the repository's [Git-flow instructions](.github/instructions/git-flow/Readme.md) and update related documentation when changing controlled conventions.

---

## Roadmap

- [ ] Core requirements agent and requirement-quality skill
- [ ] Architecture and interface-definition skills
- [ ] Trade-study skill and decision-record template
- [ ] V&V agent with traceability matrix generation
- [ ] Hazard-analysis and threat-modeling skills with coordinated risk and threat artifacts
- [ ] Safety and security gate hooks (open hazards, unresolved threats, SBOM check)
- [ ] Release-gate hooks
- [ ] Discipline packs: mechanical, electronics, firmware, software
- [ ] Worked example project

---

## License

Horologium is distributed under the [MIT License](LICENSE).