---
id: document-builder
title: "Document Builder: Developing a documentation publishing tool"
summary: Designing an extensible publishing tool that coordinates a modular documentation workflow, supports reusable snippets, and generates and publishes release files.
type: case-study
status: professional
tocDepth: 3
audience:
  - Technical writing team members
tools:
  - Visual Studio Code
  - Codex
  - Python
  - Flask
  - JavaScript
  - HTML
  - CSS
  - Git
---

AI-assisted software development · Docs-as-code 

---

## Overview

- **Audience:** Technical writing team members
- **Timeline:** Sept 17-24, 2026 (1 week)
- **My role:**
  - **Architecture:** Defined the architecture, interface boundaries, shared input contract, build sequence and validation requirements.
  - **AI-assisted development:** Used AI to implement portions of the application, then reviewed the resulting behavior and debugged failures.
  - **Quality assurance:** Required automated tests for critical workflows.
  - **Project review and enhancements:** Reviewed the project after its initial implementation and added build-time snippet expansion.

## The challenge

As part of our transition from [MadCap Flare to Markdown](topic:madcap-flare-to-markdown-migration), we needed a way to validate source content and generate publication-ready document outputs. Although individual scripts handled parts of the process, their execution order, inputs, and release settings still had to be coordinated. 

I designed and developed Document Builder, a publishing application that brings these steps together in a repeatable, configurable workflow adaptable to different project requirements. Its key capabilities, implementation details, and outcomes include:
- Coordination of more than 20 processing and validation scripts
- Implementation using **Python**, **JavaScript**, **HTML/CSS**, **Markdown**, and **Git**
- **Markdown** and **PDF** release **generation** through a single workflow
- Pre- and post-build validation
- Automated application and architecture testing
- **Non-destructive source processing**
- **HTML and PDF previews**, Markdown release ZIP generation, and **API publishing**
- **Team-wide use** to produce content published on the documentation site


## My approach

I mapped the required inputs, outputs and user flow, then defined the build sequence and the information each script needed to exchange.

I adapted **clean architecture principles** to separate content rules and build workflows from the UI, file handling and tools, so individual processing steps could be changed independently. **Mapping dependencies and user flows** helped identify requirements and change impacts.

![Handwritten Document Builder planning notes showing project setup, pre-build checks, output generation, and post-build checks, branching to preview and proposed publishing on success or file-specific errors on failure. A layered architecture diagram maps document rules, build workflows, adapters, and external tools, with arrows distinguishing dependencies from execution.](assets/planning-notes.png)

### Key design decisions

- **Validation before and after generation.** 
Valid source files do not guarantee valid outputs: generation can introduce broken links, unresolved variables or incorrect PDF bookmarks. Source checks catch problems early; output checks verify the generated package. Reporting affected file paths helps writers troubleshoot without inspecting the code.
- **Reliable, non-destructive script coordination.**
A shared input contract keeps paths and release values consistent across scripts, including leading zeros in build numbers. **Generated artifacts go to a separate output location**, leaving source files unchanged.
- **Editable workflow components.**
Writers can modify individual processing, validation and generation scripts to meet their project’s needs. The team can also improve existing scripts or add new checks while the shared input contract and execution order keep the overall workflow consistent.

This separation proved useful after I shared the application with colleagues. A coworker contributed an updated PDF-generation script, which I substituted for the existing script without changing the UI or disrupting the build workflow.

### File organization

```jsx
outputbuilder/
├── src/
│   └── document_builder/     Application code
│       ├── domain/           Document model and content rules
│       ├── application/      Build workflows and interfaces they require
│       ├── infrastructure/   File handling, rendering and script execution
│       ├── interfaces/       Browser request handlers, CLI and worker
│       ├── templates/        Browser UI HTML
│       └── static/           UI styles and JavaScript
│
├── functions/                Editable script bank
│   ├── pre-build_checks/     Validate source documents
│   ├── build/                Generate publication files and previews
│   └── post-build_checks/    Validate generated outputs
│
├── tests/                    Automated application and architecture tests
├── examples/                 Sample Markdown projects
├── dist/                     Generated builds and test outputs
├── artifacts/                Architecture diagrams and verification files
├── .venv/                    Local Python environment and dependencies
└── .git/                     Version history and repository settings
```

### Testing

Testing was designed at two levels: **publication checks** that run during every build, and **software tests** that verify the tool itself. 

| Area | Tests included |
| --- | --- |
| Source checks | Valid frontmatter, resolvable variables, unique IDs and valid doc-links for TOC-linked topics, and signs of content corruption |
| Script coordination | Consistent inputs and paths, correct execution order, preservation of leading zeros, and stopping when a step fails |
| Output checks | No unresolved variables, valid local links and assets, ZIP contents matching prepared files, correct document order and PDF bookmark destinations |
| Application behavior | Source files remain unchanged, previous builds are preserved, failed builds cannot enable previews, and errors identify affected paths |
| Architecture | Core layers remain independent of UI and infrastructure, and workflow behavior can be tested without running external tools |

### Development and technical ownership

Codex generated portions of the application from my requirements. Testing against real documentation projects then surfaced inconsistent parameters and PDF formatting defects, including lost line breaks in headings and callouts. I debugged the failures and discarded changes that did not meet the requirements.

I also refined validation severity and scope. Initial corruption checks flagged legitimate repeated terminology and Markdown table separators, so I made repeated-text findings advisory and excluded formatting-only fragments while retaining blocking checks for stronger corruption indicators.

## Results

- **Replaced a fragmented process with one workflow.** The builder reduces manual execution and directory switching, while built-in sequencing and validation reduce reliance on writers remembering each publishing step.
- **Produced documentation that is now live.** My teammates and I successfully used the builder to generate publishable outputs that are now available on the documentation site.
- **Adopted, adapted and extended by other writers.** Colleagues provided positive initial feedback and began tailoring the scripts to their own project requirements. The modular structure enabled one coworker to cleanly extend the application with API publishing support.
- **Made repeated content maintainable from one source file.** I recognized that writers needed to reuse text across topics without copying it. I integrated a build step that replaces references such as `{{_snippets/file_name.md}}` with the referenced file’s content during HTML publishing. Writers can update shared text once and propagate the change to every reuse on the next build.

![Completed build showing successful validation, available HTML/PDF previews, and the generated Markdown publication ZIP.](assets/document-builder-completed-build.png)

GitHub is already used for version control. Enhanced GitHub integration, including batch commits across multiple versions, remains planned.
