# oh-my-pele

AI-scanned, multi-level architecture diagrams for your codebase, rendered locally with pele. Compatible with `.omm` (oh-my-mermaid). Not an official Obsidian project.

> **Project status:** early scaffold. This repository currently contains documentation only; no implementation, package, CLI, or public API has been published yet.

## Overview

oh-my-pele is intended to combine AI-assisted codebase architecture scanning with local diagram rendering. The stated scope has three parts:

- scan a codebase with AI assistance and describe its architecture at multiple levels;
- stay compatible with the `.omm` architecture-documentation format used by oh-my-mermaid;
- render diagrams locally with pele instead of relying on a remote rendering service.

Because the implementation is not present yet, this README distinguishes the stated direction from functionality that already exists. It will be updated as concrete behavior lands in the repository.

## Planned feature highlights

These are design goals inferred from the project description, not currently implemented features:

- **AI-assisted architecture scanning** — analyze a codebase and produce architecture documentation.
- **Multi-level diagrams** — represent both high-level structure and more detailed nested components.
- **Local rendering** — use pele to render Mermaid-compatible diagrams locally.
- **`.omm` compatibility** — interoperate with architecture documentation produced in the oh-my-mermaid ecosystem.

## Installation

There is no installable release yet. The repository does not currently include a package manifest, executable, or installation instructions that can be verified.

To inspect the project scaffold locally:

```sh
git clone https://github.com/tboydar/oh-my-pele.git
cd oh-my-pele
```

## Usage

There is no supported usage workflow yet. In particular, no CLI commands, library entry points, configuration options, or AI-tool skills are implemented in this repository at this time.

When an implementation is added, this section should document the verified commands and include a minimal end-to-end example.

## Project structure

The tracked repository currently contains only:

```text
.
└── README.md
```

There are no source, test, example, or configuration directories yet.

## Related projects

- [pele](https://github.com/obsidianmd/pele) — a Mermaid-to-SVG renderer. oh-my-pele names pele as its intended local rendering engine.
- [oh-my-mermaid](https://github.com/oh-my-mermaid/oh-my-mermaid) — the project behind the `.omm` architecture-documentation format and related AI-assisted diagram workflow.

oh-my-pele is an independent project and is not an official Obsidian project.

## FAQ

### Is oh-my-pele ready to use?

No. The repository is an initial scaffold without implementation code or a published release.

### Is oh-my-pele affiliated with Obsidian?

No. The project description explicitly states that it is not an official Obsidian project. It intends to use pele, which is maintained in the `obsidianmd` GitHub organization.

### Does oh-my-pele replace oh-my-mermaid?

No. The stated goal is compatibility with `.omm`, not replacement of oh-my-mermaid.

### Where are the configuration examples?

No configuration format exists yet. Configuration examples should be added after the implementation defines real, testable options.

## License

No license file has been added to this repository yet.
