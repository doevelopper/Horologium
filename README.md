# Horologium

**Reusable agents, skills, hooks, and prompts for agentic systems engineering.**
Install once, run any project from requirements to verified release.

Horologium is a versioned toolkit that carries mechanical, electronics, firmware, and software work from concept to verified product. 
Requirements, architecture, trade studies, and verification & validation (V&V) are packaged as reusable building blocks that are shared across projects instead of being rewritten for each one.

> **Status:** Early development. Interfaces and layout may change before `v1.0.0`.

---

## Table of Contents

- [Horologium](#horologium)
  - [Table of Contents](#table-of-contents)
  - [Why Horologium](#why-horologium)
  - [What's Inside](#whats-inside)
  - [Lifecycle Coverage](#lifecycle-coverage)
    - [Disciplines](#disciplines)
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

Horologium provides that structure:

- **Reusable.** One toolkit, installed once, used across every project.
- **Cross-discipline.** Mechanical, electronics, firmware, and software share one process and one vocabulary.
- **Traceable.** Every artifact links back to a requirement and forward to its verification.
- **Deterministic where it matters.** Hooks enforce gates and checks mechanically, so quality does not depend on a model remembering to do it.
- **Versioned.** Pin a release per project and upgrade deliberately.

The name comes from the Latin *horologium*, "timepiece": a system whose parts only work because each was specified, built, and verified against the others.

---

## What's Inside

| Component | Purpose |
|-----------|---------|
| **Agents** | Specialized roles with defined scope, tools, and handoffs (for example a requirements engineer, a systems architect, a verification lead). |
| **Skills** | Self-contained procedures an agent loads on demand: writing a requirement, running a trade study, drafting a test plan. |
| **Hooks** | Automated checks and gates that run at defined points, such as validating requirement format or blocking a release without verification evidence. |
| **Prompts** | Curated, parameterized prompts for recurring tasks and review passes. |
| **Templates** | Document and data skeletons for specifications, interface control documents, trade matrices, and V&V reports. |

---

## Lifecycle Coverage

Horologium follows a V-model flow, from stakeholder needs down to implementation and back up through verification.

| Phase | What it produces | Typical building blocks |
|-------|------------------|-------------------------|
| **1. Requirements** | Stakeholder needs, system and subsystem requirements, acceptance criteria | Requirements agent, requirement-quality skill, format hook |
| **2. Architecture** | Functional and physical decomposition, interfaces, allocation | Architecture agent, interface-definition skill |
| **3. Trade studies** | Weighted options analysis with recorded rationale | Trade-study skill, decision-record template |
| **4. Design & implementation** | Mechanical, electronics, firmware, and software artifacts | Discipline-specific agents and skills |
| **5. Verification & validation** | Test plans, procedures, results, traceability matrix | V&V agent, test-plan skill, coverage hook |
| **6. Release** | Verified baseline with evidence and release notes | Release-gate hook, release-notes prompt |

### Disciplines

- **Mechanical:** structure, thermal, tolerancing, manufacturability
- **Electronics:** schematics, power, signal integrity, EMC, bring-up
- **Firmware:** drivers, real-time behavior, bootloaders, hardware abstraction
- **Software:** services, tooling, integration, CI

---

## Repository Layout

```text
horologium/
├── agents/        # Agent definitions (one file per role)
├── skills/        # Skills (one folder per skill, with its own instructions)
├── hooks/         # Gate and validation hooks
├── prompts/       # Reusable prompt library
├── templates/     # Document and data templates
├── docs/          # Guides, concepts, and architecture notes
├── examples/      # Worked examples and sample projects
└── README.md
```

---

## Getting Started

### Prerequisites

- An agent runtime that supports agents, skills, and hooks _(specify supported runtime and minimum version)_
- Git
- _(Add any language runtimes or CLI tools required by hooks)_

### Installation

```bash
# Clone the toolkit
git clone https://github.com/<org>/horologium.git ~/.horologium

# Pin a released version
cd ~/.horologium
git checkout v0.1.0
```

Then link or register the toolkit with your runtime:

```bash
# Example: replace with the actual install command for your runtime
<runtime> install ~/.horologium
```

### Initialize a Project

```bash
cd path/to/your-project
horologium init
```

This creates a minimal project scaffold (requirements folder, decision log, traceability file) and enables the default hooks.

---

## Usage

A typical project run looks like this:

1. **Capture needs.** Ask the requirements agent to turn stakeholder input into structured, testable requirements.
2. **Decompose.** Have the architecture agent allocate requirements to subsystems and define interfaces.
3. **Decide.** Run a trade study for each significant design choice; the rationale is stored as a decision record.
4. **Build.** Use the discipline agents for mechanical, electronics, firmware, and software work.
5. **Verify.** The V&V agent derives test plans from requirements and updates the traceability matrix.
6. **Release.** Release-gate hooks confirm that every requirement has verification evidence before a baseline is cut.

> Replace this section with concrete commands and example sessions as the toolkit stabilizes.

---

## Conventions

- **One role per agent, one job per skill.** Keep components small and composable.
- **Requirements are atomic and testable.** Each has a unique ID, a verification method, and an owner.
- **Decisions are recorded.** Trade studies and architecture choices are stored with their rationale and rejected alternatives.
- **Traceability is mandatory.** Need → requirement → design element → verification → result.
- **Gates are enforced by hooks,** not by convention.

---

## Versioning

Horologium uses [Semantic Versioning](https://semver.org/).

- **Major:** breaking changes to agent interfaces, skill contracts, or template schemas
- **Minor:** new agents, skills, hooks, or templates
- **Patch:** fixes and wording improvements

Projects should pin a specific version and record it in their configuration. See [`CHANGELOG.md`](CHANGELOG.md) for release history.

---

## Contributing

Contributions are welcome. To propose a new agent, skill, or hook:

1. Open an issue describing the problem and the intended scope.
2. Follow the structure of an existing component in the same category.
3. Include an example of the component in use.
4. Update documentation and the changelog.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for details.

---

## Roadmap

- [ ] Core requirements agent and requirement-quality skill
- [ ] Architecture and interface-definition skills
- [ ] Trade-study skill and decision-record template
- [ ] V&V agent with traceability matrix generation
- [ ] Release-gate hooks
- [ ] Discipline packs: mechanical, electronics, firmware, software
- [ ] Worked example project

---

## License

_(Choose a license and add a `LICENSE` file, for example MIT or Apache-2.0.)_