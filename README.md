# oh-my-pele

English | [繁體中文](README.zh-TW.md)

A proposal for multi-level codebase diagrams with local [Pele](https://pele.run/) rendering and planned [`.omm` support](https://github.com/oh-my-mermaid/oh-my-mermaid). Independent of Obsidian.

> **Project status:** early scaffold. This repository currently contains documentation only; no implementation, package, CLI, or public API has been published yet.

**Data handling under the proposed design** — Rendering a diagram locally only covers the final step. Before sending code to an AI service, review what the scanner can read and where the model runs. Omit credentials, customer data and private hostnames from shared diagrams.

## Overview

oh-my-pele is intended to combine AI-assisted codebase architecture scanning with local diagram rendering. The stated scope has three parts:

- scan a codebase with AI assistance and describe its architecture at multiple levels;
- stay compatible with the `.omm` architecture-documentation format used by oh-my-mermaid;
- render diagrams locally with Pele instead of relying on a remote rendering service.

Because the implementation is not present yet, this README distinguishes the stated direction from functionality that already exists. It will be updated as concrete behavior lands in the repository.

## Planned feature highlights

These are design goals inferred from the project description, not currently implemented features:

- **AI-assisted architecture scanning** — analyze a codebase and produce architecture documentation.
- **Multi-level diagrams** — represent both high-level structure and more detailed nested components.
- **Local rendering** — use Pele to render Mermaid-compatible diagrams locally.
- **`.omm` compatibility** — interoperate with architecture documentation produced in the oh-my-mermaid ecosystem.

## Why local rendering with Pele

Pele fits a codebase-documentation workflow because it renders Mermaid to SVG synchronously and has no runtime dependencies. Its `render()` function runs in Node.js 20 or later without a browser, and reports syntax errors with a line and column. That makes it possible to validate and render diagrams during a CLI run or build step, rather than sending source to a remote rendering service.

These are properties of Pele, not features that oh-my-pele has implemented yet. See the [Pele API reference](https://pele.run/api) for `render()`, `parse()`, `PeleError`, and the browser-only `mount()`.

## Design exercise: trace one order across two views

Consider a small bookshop. The [C4 diagram guide](https://c4model.com/diagrams) separates a system’s surroundings from the containers inside it. Use the two questions below as a paper test for the proposed viewer.

| Question | What a useful view would show |
| --- | --- |
| Who receives an order? | A reader submits an order to the bookshop. The shop asks an external payment service to authorize payment. |
| Which part records the order? | Inside the shop, the web application calls the orders API. The API records the order in the database and contacts the same payment service. |

A reviewer should be able to move between views and point to the same reader, bookshop boundary and payment service. A payment service that moves inside the shop on zoom would change the architecture being described. This is a proposed acceptance test for the viewer, independent of the eventual `.omm` syntax.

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
├── README.md
└── README.zh-TW.md
```

There are no source, test, example, or configuration directories yet.

## Ecosystem and prior art

These projects are relevant when evaluating or implementing oh-my-pele. They are independent projects; listing them does not imply affiliation or endorsement.

| Project | Relationship |
| --- | --- |
| [pele](https://github.com/obsidianmd/pele) | The intended local Mermaid-to-SVG rendering engine. |
| [awesome-pele](https://github.com/tboydar/awesome-pele) | Curated list of Pele tools, coding-agent skills, CLIs, and integrations. |
| [oh-my-mermaid](https://github.com/oh-my-mermaid/oh-my-mermaid) | The project behind the `.omm` architecture-documentation format and related AI-assisted diagram workflow. |
| [pele-skill](https://github.com/jpmanson/pele-skill) | Agent skill that renders Mermaid to SVG with Pele in Node.js; useful prior art for a coding-tool integration. |
| [Pele Board](https://github.com/ossianravn/pele-agent-plugin) | Live diagram board for Claude Code and Codex; adjacent workflow for showing agent-produced architecture diagrams. |
| [diagramist](https://github.com/beshoysabri/diagramist) | CLI and VS Code checker that validates diagrams with Mermaid.js and Pele; relevant to a future validation step. |

## FAQ

### Is oh-my-pele ready to use?

No. The repository is an initial scaffold without implementation code or a published release.

### Is oh-my-pele affiliated with Obsidian?

No. The project description explicitly states that it is not an official Obsidian project. It intends to use Pele, which is maintained in the `obsidianmd` GitHub organization.

### Does oh-my-pele replace oh-my-mermaid?

No. The stated goal is compatibility with `.omm`, not replacement of oh-my-mermaid.

### Where are the configuration examples?

No configuration format exists yet. Configuration examples should be added after the implementation defines real, testable options.

### Can oh-my-pele render diagrams without a browser?

That is the stated direction: use Pele's synchronous `render()` in a local Node.js process. No such integration exists in this repository yet.

## License

No license file has been added to this repository yet.
