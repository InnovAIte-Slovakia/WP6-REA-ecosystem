# Cindy — A Toolkit for Automated Architecture Recovery in Large Software Repositories

## Overview

Cindy is a comprehensive toolkit designed for automated architecture recovery and deep repository comprehension in large software systems. It addresses a critical gap in modern AI-assisted development workflows: the inability of Large Language Models (LLMs) and AI coding agents to effectively understand complex, legacy, or multi-project codebases. While AI agents excel in greenfield projects, their performance degrades significantly when applied to existing human-written systems — precisely where maintenance effort is concentrated.

Cindy bridges this gap by analyzing not just source code, but the entire ecosystem of artifacts within a repository: configuration files, build scripts, containerization definitions, documentation, dependency manifests, and project structure. The result is a rich, contextual understanding that equips both human developers and AI agents with the knowledge needed to navigate and modify intricate codebases efficiently.

## Motivation

To perform any task on a software system — bug fixing, feature implementation, migration, or modernization — a developer must first understand the repository. For simple changes, this understanding might be confined to a single function or class. For complex changes, it requires a holistic view extending beyond code to encompass project workflows, build systems, deployment infrastructure, and development culture. This domain is known as **architecture recovery**, and it is becoming increasingly vital in the age of AI-driven development.

Most contemporary coding agents perform some form of initial repository comprehension, but current state-of-the-art approaches focus maily on source code, or acknowledge non-source files only briefly. Cindy argues that a deeper, more holistic approach is necessary — especially for unknown or legacy systems where context is scarce and the cost of misunderstanding is high.

## Architecture

Cindy is built around a blackboard architectural pattern where independent, specialized detector scripts contribute incrementally to a shared knowledge model. The detection process is cascading: it starts with general analysis (file types, folder patterns, repository layout) and progresses to more specific information (programming language detection, configuration analysis, abstract syntax tree parsing).

Each detector contributes flags, properties, and relationships to the common model. This incremental approach allows the system to build a ground truth for further analysis — collecting as much information as possible before synthesis. The detectors are implemented as bash and  node.js scripts, leveraging a wide range of battle-proven third-party tools and libraries.

This architecture enables two key integration patterns:
1. **Standalone report generation** — Cindy can be applied to a single repository or a set of associated repositories to produce human-readable and AI readable documentation
2. **AI agent integration** — Cindy's independent CLI tools can be exposed as agentic tools to coding agents, allowing the agent to orchestrate the tools, query the repository model, and incorporate the gathered information into its workflow

## Report Types

Cindy generates a series of layered, human-readable reports (and data) that represent the first level of repository understanding. Each report builds upon previously gathered data, with a "backwards direction" where new information discovered in later reports can update earlier ones. The reports are synthesized with the assistance of an LLM, producing structured natural language descriptions, explanations, and visualizations.

Cindy generates seven report types that build upon each other sequentially:

| Report | Purpose |
|--------|---------|
| **Repository Layout** | Monorepo/polyrepo detection, Git submodules, version control configuration |
| **Project Structure** | Independent build units, multi-language projects, dependency mapping |
| **Containerization** | Docker/devcontainer patterns, registry dependencies, deployment targets |
| **Technology Stack** | Multi-stage technology identification with ontology mapping and LLM verification |
| **Lifecycle** | Build, test, run, and deployment processes with command analysis |
| **Core Architecture** | System components, external dependencies, communication protocols |
| **Critical Patterns** | Non-obvious patterns identified through multi-LLM expert panel evaluation |

Each report combines structured natural language descriptions with visualizations, synthesized from detector data with LLM assistance. For detailed methodology and examples, see the official publication.

## Publication

The Cindy toolkit is documented in a peer-reviewed publication submitted to the International Conference on Electrical, Computer and Energy Technologies (ICECET 2026):

> Marko, M., Radosky, L., Uhercik, T., Antakli, A., & Polasek, I. (2026). **Cindy: A Toolkit for Automated Architecture Recovery in Large Software Repositories**. *VI. International Conference on Electrical, Computer and Energy Technologies (ICECET 2026)*, Rome, Italy.

The full paper is available at [https://doi.org/10.1109/ICECET65726.2026.11631806](https://doi.org/10.1109/ICECET65726.2026.11631806) (IEEE Xplore).

## Future Work

Ongoing development focuses on several key areas:
- Formalizing Level 1 (L1) reports with stricter, standardized models aligned with architectural documentation frameworks (TOGAF ADM, Zachman Framework)
- Refactoring the report generation process into reusable standalone tools and specialized agents
- Developing more detailed Level 2 (L2) and Level 3 (L3) reports for in-depth analysis
- Creating an L1 report for generating an AI Bill of Materials (AI BOM) to identify and document AI models and components within codebases


