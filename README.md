# D6.4a: RÉA — AI-assisted Maintenance of Large Software Systems

## Software Maintenance

In our software practice, we have observed that the literature — both academic and popular — places disproportionate emphasis on four code-level concepts: **refactoring**, **design patterns**, **code smells**, and **code metrics**. However, in practice, these four concepts represent only a small fragment of the artefacts involved and a disproportionately minor share of the actual maintenance effort.

To compound the problem, both literature and industry practice have come to use these terms loosely: over time, ["refactoring"](./references/concepts-and-malapropisms/refactoring.md) became a synonym for any code change; ["patterns"](./references/concepts-and-malapropisms/patterns.md) became a flat catalog of recipes mostly for a few paradigms, often confused with best practices or simple programming idioms; ["smells"](./references/concepts-and-malapropisms/codesmells.md) drifted from their meaning as pure indicators to represent bugs and language misconceptions; and ["metrics"](./references/concepts-and-malapropisms/metrics.md) were promoted from diagnostic proxies to absolute quality scores.

*A brief caveat: the RÉA documentation and code are not immune to this drift. In places, these terms are used in ways that do not fully meet the stricter definitions advocated here. We acknowledge this imperfection and intend to refine the terminology progressively as the project matures.*

Hence, we propose the following four-domain structure — **Structure/Organisation**, **Changes**, **Problems**, and **Evaluation** — throughout the text. We also use the term **software** instead of **code**, to emphasise the reach of our interest beyond the pure "source code" scope.

- Software **STRUCTURE/ORGANISATION** (how the system is organised)
    - Architectural Patterns (layered, microkernel, microservices, event-sourcing, PoSA Vols. 2–4 — concurrent/networked, distributed, enterprise computing patterns, …)
    - Module / Package Organisation (Technical Packaging, Domain-Driven Packaging, …)
    - Data Modelling & Schema Design
    - Build and Deployment Structure
    - Documentation Structure (Code Comments, Code Documentation)
    - **"Code Patterns"** (GoF 23, PoSA Vol. 1 — recurring design solutions at method/class level)

- Software **CHANGES** (how the system evolves)
    - Business-Driven Changes (new features, requirement shifts, deprecations)
    - Corrective Changes (REAL business bugs found by operation or tests — incorrect data, calculations, process flows, etc. — plus regression repair and hotfixes; NOT static-analysis / code-quality findings, those are "Fixing CQT findings")
    - Language Evolution (ECMAScript, Python, Rust editions)
    - **Library/API Updates** (library upgrades, breaking API changes, license compliance)
    - Platform / Framework Migrations (Java EE → Jakarta, .NET Framework → .NET Core, Oracle → PostgreSQL)
    - Paradigm Shifts (OO → functional, callbacks → async/await, monolith → microservices)
    - Documenting Code & Updating Comments
    - **Refactorings to Patterns** (introducing patterns via refactoring)
    - **Code Refactorings** (behaviour-preserving structural improvements)
    - **Fixing CQT findings** - fixing simple findings discovered by code quality tools (CQT).

- Software **PROBLEMS** (what can go wrong)
    - Functional Defects (bugs, logic errors, race conditions, deadlocks)
    - Security Vulnerabilities (CVEs, CWEs, injection, auth flaws, supply-chain attacks)
    - Performance & Reliability Issues (memory leaks, bottlenecks, timeouts, scalability)
    - "Anti-Patterns" (commonly used but harmful solutions: God Class, Blob, Analysis Paralysis)
    - Technical Debt (accumulated shortcuts, legacy code, undocumented behaviour)
    - **"Code Smells"** (Fowler's 22 heuristic surface indicators of potential design problems)
    - Mysterious Names & Inconsistent Terminology (Fowler's "Uncommunicative Name")
    - Stale, Redundant, or Obfuscating Comments (Fowler's "Comments" smell)
    

- Software **EVALUATION** (how we assess the system)
    - Human Assessment (code reviews, architecture reviews, pair programming, inspections)
    - Automated Analysis (static analysis / SAST, dynamic analysis, fuzzing, mutation testing)
    - Process & Outcome Measures (DORA metrics, cycle time, bug escape rate, developer satisfaction)
    - Quality Standards & Models (ISO/IEC 25010, maintainability ratings, compliance audits)
    - **"Code Metrics"** (LOC, cyclomatic complexity, LCOM, Ca/Ce — structural proxies, not quality scores)
    - Documentation Coverage & Semantic Consistency
    - Naming Quality & Consistency Metrics (structural, semantic, and consistency-based)

![RÉA four domain structure](./media/rea-concepts.png)

## RÉA — Ecosystem for Restructuring and Evolution with Augmented AI

To address the research and work deliverables of this part of the InnovAIte project, we created **RÉA** — an **E**cosystem for **R**estructuring and **E**volution with **A**ugmented **A**I. "Ecosystem" signals that maintenance cannot be reduced to a single tool or framework. "Restructuring and Evolution" covers the full range of software changes — from business-driven feature work to technical debt remediation — far beyond the narrow scope of behavior-preserving refactoring. "Augmented AI" reflects our focus on human-driven maintenance assisted by AI, not autonomous AI-SDLC.

RÉA structures maintenance around four domains — **Structure/Organisation**, **Changes**, **Problems**, and **Evaluation** — recognizing that the traditional concepts of refactoring, patterns, smells, and metrics are deeply entangled. Problems can be indicated by audits, some can be indicated by metric, resolved by a refactoring or codemod, often introducing a pattern or coding or structural idom. None can be addressed in isolation. RÉA combines them into a single, coherent workflow.

*Etymologically, RÉA is a feminine name inspired by Irish words for clearing a path through overgrowth, continuing our tradition of feminine product-line names like Cinderella and Ashlin. In software terms: pruning tangled dependencies, untangling config sprawl, and opening a clear path for the next change.*


## RÉA — SKILLs for AI-Assisted Software Maintenance
more at:[https://github.com/InnovAIte-Slovakia/WP6-REA-skills](https://github.com/InnovAIte-Slovakia/WP6-REA-skills)

The official scope of Deliverable D6.4 was framed around AI-assisted refactoring of source code in non-typed languages and deployed system monitoring. In practice, we found that maintenance cannot be confined to refactoring alone, nor to typed versus untyped distinctions. The work evolved into a broader set of **SKILLs** — reusable, human-guided AI capabilities that address the full spectrum of changes, related to software maintenance across the four domains: Software STRUCTURE/ORGANISATION, Software CHANGES, Software PROBLEMS, and Software EVALUATION (defined above). 

As implemented, RÉA delivers a collection of language-agnostic SKILLs targeting **Bash**, **JavaScript/TypeScript**, **Python**, schema files (**XSD**, **JSON Schema**), and **Markdown** and **Groovy**. Each SKILL encapsulates a maintenance capability: structural improvements, adaptive changes, problem detection and remediation, or quality evaluation. The SKILLs are designed for use within AI coding agents operated by human engineers, not as autonomous systems. The human defines the goal and provides context; the AI executes the transformation, guided by curated instructions, reusable tooling, project knowledge, and accumulated experience.

The SKILL architecture rests on four layers:
- **Instructions** — procedural guidance on when and how to apply a given capability
- **Tools** — reusable scripts and utilities that perform concrete operations
- **Knowledge** — curated reference materials for in-context learning, plus project-specific artifacts
- **Experience** — an agentic memory layer that captures lessons learned during prior executions on a given codebase

Rather than aiming for exhaustive coverage across every language and every maintenance scenario, the implementation demonstrates representative capabilities across selected languages and domains. Where one language illustrates a particular concept well, another may demonstrate a different one. The result is a proof-of-concept ecosystem accompanied by case studies, design documentation, and technical reports. All SKILLs and supporting tools are published under open licenses (MIT), referencing third-party dependencies where applicable, so the full chain remains open and reusable.

**Deliverable**: Skills are published as separate repository [rea-skills](https://github.com/InnovAIte-Slovakia/WP6-REA-skills)

### Rationale for languages choice

**JavaScript**: ECMAScript — and JavaScript as its most popular implementation — is often reduced to "the language of the web UI." In practice, its reach extends well beyond the browser. In our company, JavaScript runs at every layer: traditional front-end development (Dojo, Angular, React, custom frameworks), server-side web and web service applications, CLI tools, integration tests, database intervention scripts (MongoDB), or as an embedded language in JVM implementations and as a powerful JSON manipulation language in shell scripts. With the rise of AI-assisted workflows, we also use ad-hoc Node.js scripts for tasks where JavaScript outperforms Python, the default first choice of many LLMs. We have previously invested in significant code-maintenance tooling for JavaScript: custom CQTs, refactoring recipes, and modernisation patterns.
In RÉA, we integrate this accumulated expertise with updated practices for the AI-coding-agent era.

**TypeScript**: TypeScript receives only peripheral attention in RÉA. The project focuses on maintaining legacy JavaScript estates rather than evolving new TypeScript codebases. We encounter TypeScript tangentially in Codemon experiments, but the richness of its existing tooling ecosystem means RÉA has little unique to add.

**Python**: Although rarely the primary language for large-scale enterprise systems, Python holds a position that makes it strategically important for the RÉA mission. It is the default choice for data science, automation, and AI prototyping, and increasingly the default output language of LLMs themselves — a self-reinforcing cycle that is causing Python code to proliferate across organisational codebases, often authored by developers whose primary expertise lies elsewhere. Modern Python sits at the intersection of dynamic scripting and gradual typing (PEP 484 type hints, `mypy`), and tolerates mixing of object-oriented, procedural and functional patterns — a flexibility that encourages shallow abstractions, inconsistent naming, and ad hoc design decisions. For RÉA, Python is both a primary target for the readability-metrics work in RÉA-Eval and the lingua franca through which AI tooling influences the broader codebase, making its maintenance quality a multiplier effect that demands proactive attention.


**Groovy**: Apache Groovy is a multi-paradigm language for the Java Virtual Machine that compiles directly to Java bytecode while offering dynamic typing, closures, and powerful metaprogramming — features that make it ideal for Domain-Specific Languages and scripting. In our practice, we use Groovy as a DSL on several projects, mostly in relation to metadata processing and generative concepts. Its position is unique: Groovy serves as a natural bridge between the statically typed world of Java and the dynamically typed worlds of JavaScript and Bash. This bridging role is most visible in Gradle, where Groovy forms the original and still-dominant build-script DSL. Gradle build scripts are not mere configuration files — they are full Groovy programs that leverage closures, builders, and delegate mechanisms to produce declarative-looking configuration. In RÉA, we attempted to extend our maintenance SKILLs to Groovy artifacts, treating build scripts and DSL configurations as first-class maintenance targets. The experiment revealed that the DSL syntax obscures the underlying object model, making structural analysis more difficult than for conventionally structured code. We encountered issues with closure delegation patterns that confused static analysis, and the implicit `Project` object made dependency tracing non-trivial. These findings suggest that Groovy maintenance requires tooling adaptations rather than direct application of patterns developed for Java or JavaScript.

**Bash**: Shell languages — Bash in particular — remain pervasive in tooling: build scripts, CI pipelines, deployment hooks, and glue logic across the industry. Their relevance has grown further with the rise of AI-assisted workflows: nearly every coding agent exposes some form of `execute_command`, and the commands it invokes are typically interpreted by Bash or written in it. For us the case is direct — we maintain a substantial codebase of development tooling written in Bash, and Cindy, one of the project's supporting tools, is itself predominantly a Bash application. Maintaining Bash well is therefore a practical necessity, not an academic exercise.

**JSON and JSON Schemas**: JSON has become the dominant data-interchange format, replacing XML even in contexts where the replacement is questionable. The ecosystem has grown into numerous variants — JSONLines for streaming, JSONC with comment support, and YAML as a simpler syntax — each addressing specific needs while adding compatibility concerns. Within software repositories, JSON is used for interfaces, configuration files, and data artifacts. The rise of AI-assisted development has further increased its use: JSON now describes both input expectations and output contracts for LLM-based tooling. Validation is handled by the JSON Schema "standard" — itself available in multiple versions — while modularization relies on JSON Reference, implemented through a variety of ad hoc approaches. In RÉA, we focused on the practical need for transformation tooling, developing capabilities for analysis, documentation, and refactoring. We experimented with SKILLs for schema modularization and syntax simplification, finding that these improvements help with maintainability especially on large projects. The results were encouraging but incomplete: while basic transformations worked reliably, the lack of standardization in referencing patterns across projects remains an open challenge.

**XML** and **XML Schemas**: Like JSON schemas, XML schemas define contracts — particularly in SOA architectures and ORM frameworks — and warrant attention despite not being conventional source code. Basic modularisation, structural refactoring, and documentation practices drawn from the four-domain structure apply equally well to schema artefacts.

**Markdown**: Markdown (originally intended as simplified HTML) has become the *lingua franca* of developer documentation, AI prompts, SKILL definitions, and data interchange — the format into which PDFs and Office documents are extracted, and from which RAG pipelines draw their source material. Yet most tooling treats Markdown as flat text, applying string-level operations where structural ones would serve better. We contend that Markdown deserves the same rigour as code: it can be parsed into an AST, refactored with the same operations — renaming, extracting, moving — and subject to the same quality concerns, from duplication and stale references to broken cross-document links. Treating it as prose rather than structure is precisely the kind of malapropism this project argues against.

## RÉA - Tooling Architecture

Traditional software-maintenance tooling — CQTs, metrics engines, refactoring tools — was built on structural infrastructure: parsers, grammars, abstract syntax trees, compiler-type systems, symbol tables, and, at the informal end, index files such as ctags. This machinery was the backbone of the pre-AI SDLC world. The rise of LLMs shifted the balance toward treating code as natural language: as our research chapters show, many recent approaches rely on LLM-driven language analysis as the sole engine for maintenance tasks. We argue that the **sound approach lies in combining both capabilities — structural and linguistic** — which is clearly observable in IDE-integrated agents, where the IDE (with installed language packs) can provide syntax and style feedback loops. In headless agents (CLI coding agents, standalone refactoring agents) this feedback is absent; structural validation is typically deferred to commit hooks or CI/CD pipelines, where it arrives as a delayed signal rather than immediate guidance. Neither interaction model is inherently superior: we have experimented with both and treat the choice as a trade-off between immediacy of feedback and integration flexibility. Many implementations fall back on textual changes to code — a technique already considered dangerous decades before AI — and on text-level file manipulations suggested by the LLM and executed by the agent.

The approaches are of course not uniform across the tooling chains. Many agents already operate on structurally indexed code: built-in AST indexing or third-party tools provide code search and dependency understanding, often fed into RAG pipelines or used as in-context learning material. Knowledge graphs and AST-based search are, in this sense, increasingly common. The critical gap lies at the *write* side: even agents that read structurally almost always rewrite textually — applying diffs to raw source files rather than manipulating the AST and regenerating code. This is where the most fragile and error-prone operations occur, and where structural awareness would yield the greatest benefit. **AST-level manipulation also promises faster execution of repetitive changes**, since pre-built transformation scripts can operate directly on the syntax tree without round-tripping through text.

In RÉA, **we propose a combined architecture** that addresses this gap. Rather than prescribing a single universal strategy, we select and combine textual, AST-search, and AST-manipulation approaches based on the task at hand, compare and document the outcomes.

## RÉA - Eval 
more at: [https://github.com/InnovAIte-Slovakia/WP6-REA-eval-metrics](https://github.com/InnovAIte-Slovakia/WP6-REA-eval-metrics).

This part of our research and work is focused on evaluation in SDLC, specifically related to metrics applicable for code readability. The evaluation domain is the fourth pillar of the RÉA ecosystem — alongside Structure/Organisation, Changes, and Problems — and addresses the question: *how do we know whether a maintenance intervention actually improved the system?*

### From Structural Proxies to Textual Readability Metrics

Traditional code metrics — lines of code, cyclomatic complexity, LCOM, fan-in/fan-out — are structural proxies. They measure properties of the code's shape (nesting depth, branch count, coupling) but say nothing about whether a developer can actually read the code. A method with low cyclomatic complexity can still be impenetrable if its identifiers are abbreviations (`calcMthRev` vs. `calculateMonthlyRevenue`), its comments are stale, or its control-flow blocks discuss unrelated topics.

The RÉA-Eval work addresses this gap by implementing and extending the **Scalabrino et al. textual readability metrics**. The implementation, published at [`rea-eval-metrics`](https://github.com/InnovAIte-Slovakia/WP6-REA-eval-metrics), provides a multi-language, tree-sitter-backed implementation of nine metrics — eight derived from Scalabrino et al. 2018 and one original contribution — with full preprocessing transparency. *Traditional metrics* live as audit skills and tools in [WP6-REA-skills](https://github.com/InnovAIte-Slovakia/WP6-REA-skills).

### Currently Implemented Metrics

The implementation computes **nine metrics**:

| # | Metric | Origin | What it Measures |
|---|--------|--------|------------------|
| 1 | **CIC** — Comment–Identifier Consistency | Scalabrino §2.1 | Jaccard overlap between comment and identifier vocabulary |
| 2 | **CIC_Syn** — CIC with synonym expansion | Scalabrino §2.2 | Same as CIC, extended with WordNet synonym matching |
| 3 | **NM** — Number of Meanings (sense count) | Scalabrino §2.5 | Mean WordNet sense count of identifier sub-words (polysemy) |
| 4 | **NMI** — Narrow Meaning Identifiers | Scalabrino §2.4 | Mean WordNet hypernym depth of identifier sub-words (specificity) |
| 5 | **ABS** — Abstractness | Derived from Scalabrino | Inverse of hypernym depth; abstract names score high |
| 6 | **TC** — Textual Coherence | Scalabrino §2.7 | Jaccard overlap between control-flow block vocabularies |
| 7 | **CR** — Comment Readability (Flesch) | Scalabrino §2.6 | Flesch Reading Ease applied to comment text |
| 8 | **FLC** — File-Level Cohesion | Original contribution | Mean cosine similarity between function identifier vocabularies |
| 9 | **NOCnorm** — Normalised Number of Concepts | Scalabrino §2.8 | DBSCAN clusters of identifier vocabulary; fragmentation measure |

These cover the primary dimensions of textual readability: **documentation alignment** (CIC, CIC_Syn, CR), **naming quality** (NM, NMI, ABS), **structural focus** (TC, FLC), and **conceptual fragmentation** (NOCnorm).

### Implementation Architecture

The analyzer operates at the **CodeUnit** level — the smallest semantically self-contained block in a source file (module, import block, global variable, class, method, or function). Each metric is computed independently per unit; file-level values are arithmetic means of per-unit values, not recomputed on the whole file as a blob. This design ensures that a single poor method does not mask the quality of twenty good ones.

Key architectural decisions:
- **Tree-sitter** as the primary extraction engine (not Python's `ast` module), because tree-sitter preserves comment nodes as first-class CST citizens — a correctness requirement for CIC computation. Python's `ast` module discards comments entirely during lexing.
- **Multi-step preprocessing trace** that captures intermediate state at every pipeline step (keyword removal, camelCase splitting, stopword removal, Porter stemming). Every metric value is fully traceable from final score back to CST node.
- **Zero-dependency Porter Stemmer** implemented from scratch in pure Python, eliminating NLTK requirements for offline/industrial deployment.
- **NLTK WordNet** integration for semantic analysis (sense count, hypernym depth, synonym expansion), with syllable-count heuristic fallback for unknown terms.
- **Multi-language generalisation**: The tree-sitter API is grammar-agnostic, so the same extraction layer and metric functions can be extended to Python, JavaScript, Groovy, and Bash by substituting grammar objects.

### Key Inferences from the Research

The work produces five critical inferences that reshape how these metrics should be used in practice:

1. **Causal dependency chain**: The metrics are not independent. Naming quality (NMI) is a necessary precondition for documentation alignment (CIC). If identifiers are abbreviations or invented tokens, they will never appear in natural-language comments — mechanically suppressing CIC regardless of comment quality. The implied refactoring order is: rename first, extract if incoherent second, verify documentation third.

2. **TC shows a weak, non-significant trend**: TC was selected in 5 of 6 understandability proxy models in the original Scalabrino study. However, on the project's evaluation set it shows a weak negative trend that is not statistically significant (Spearman ρ = −0.22, p = 0.26). TC should be used as a structural diagnostic, not a comprehensibility certificate.

3. **Readability is sticky**: Across 346,337 commit transitions in 25 Java projects, the probability that an unreadable file spontaneously recovers readability is below 5% in most projects. Metric-gated quality control must fire at creation time, not during legacy code review.

4. **Feature-based model outperforms LLMs**: In direct comparison (Vitale et al., ICPC RENE 2025), the Scalabrino feature-based model achieves F1 = 0.40 on the "unreadable" label versus GPT-4o's F1 = 0.20 — a factor of two advantage on the most important classification. The interpretability advantage (explainable per-metric diagnosis) combined with accuracy makes the Scalabrino model the correct choice for industrial integration.

5. **Readability and understandability are orthogonal**: No metric achieves medium or strong correlation with any understandability proxy across 121 evaluated metrics. The metrics measure readability as an objective textual property; understandability additionally requires domain knowledge and API familiarity. A failing metric score is an objective, defensible, code-side finding that does not depend on who the reviewer is.

### Empirical Baseline (example)

Applied to a commercial Python codebase (invoice system: 573 lines, 43 units, 34 methods), the tool produced the following validated baseline:

| Metric | Value | Interpretation |
|--------|-------|---------------|
| CIC_avg | 0.299 | 27 units below 0.40; 9 completely undocumented |
| NMI_avg | 14.65 | Domain-specific vocabulary dominates |
| TC_avg | 0.473 | One method at 0.1204 is a prime Extract Method candidate |

*Note: Thresholds used in this baseline were valid at the time of the experiment. Current project thresholds may differ.*

The diagnostic reading: naming quality (NMI) is strong; documentation (CIC) is the primary liability. The high NMI means the prerequisites for high CIC are satisfied — identifiers use domain-specific vocabulary. The low CIC is therefore genuinely caused by missing or misaligned documentation, not by poor naming. The fix is targeted: add and align docstrings for the 27 low-CIC methods. Renaming is not required.

This is the kind of targeted, metric-grounded diagnosis that distinguishes the approach from generic code quality tools like pylint or SonarQube, which would flag style issues but cannot identify that the naming layer is strong and the documentation layer is the specific problem.

### Position Within RÉA

The RÉA-Eval component closes the maintenance loop: a metric reveals a potential problem (Evaluation), a pattern suggests a solution (Structure), a refactoring implements it (Changes), and re-evaluation confirms the result (Evaluation). The implementation provides a unit-aware, tree-sitter-backed, preprocessing-transparent tool that can diagnose naming pathologies, documentation failures, and structural incoherence — with full interpretability from CST node to final metric score.

**Reference**: The full implementation, technical guide, metrics breakdown, and literature synthesis are available at [`rea-eval-metrics`](https://github.com/InnovAIte-Slovakia/WP6-REA-eval-metrics).

## RÉA — Research: Context, Knowledge, and Experience

Each category of software change demands distinct context, knowledge, and experience. Business-driven changes require understanding of requirements and domain logic. Corrective changes demand diagnostic reasoning and regression awareness. Language and platform migrations call for structural mapping and compatibility analysis. Paradigm shifts involve architectural judgment. And structural improvements — whether narrowly termed "refactoring" or broadly understood as restructuring — rely on pattern recognition and quality evaluation.

RÉA does not treat these as isolated tasks. The research and implementation demonstrate that effective maintenance requires combining them: a metric reveals a problem, a pattern suggests a solution, a change implements it, and evaluation confirms the result. The SKILLs embody this integration, providing a practical pathway from the original deliverable's focus on AI-assisted refactoring to a broader, more realistic vision of AI-augmented software maintenance.

## RÉA — Software Changes: Platform and Framework Migration

Large-scale platform and framework migrations represent among the most demanding categories of software change. They require not only understanding of the target architecture, but also systematic handling of legacy constructs, dependency ordering, compatibility gaps, and iterative validation. In this section, we present case studies that document our research and practical experience in applying AI-assisted methods to such migrations. Each case study is provided as a self-contained document available for separate review.

### Project Samuel — Case Study - Migrating a Large Legacy Oracle Estate to PostgreSQL Through Automation

Project Samuel is a practical case study of migrating a large legacy Oracle database to PostgreSQL through an automated pipeline whose development was significantly accelerated by AI assistance. The migration scope extended well beyond schema conversion: the original system embedded substantial business logic at the database layer in the form of stored procedures, functions, triggers, and complex type definitions. The AI assistant contributed to multiple aspects of the workflow — analyzing Oracle-specific patterns, suggesting PostgreSQL equivalents, formulating regular expressions for syntactic transformation, and helping distinguish hard conversion errors from temporary dependency states. The project evolved through repeated convert-upload-analyze-refine cycles, with the AI playing a central role in error pattern identification, rule generalization, and decisions about where architectural improvements should be placed. The outcome was not only a set of converted files achieving high structural coverage, but also a demonstration of how AI can serve as a methodological partner in building migration systems rather than merely performing isolated text transformations.

The case study is documented in three complementary publications:

- [**A Scientific Approach to Large-Scale Oracle to PostgreSQL Database Migration: An Automated, Iterative Workflow**](./references/studies-and-projects/samuel/Samuel.md) — A publication-ready academic paper with abstract, formal structure, and system architecture diagrams. It emphasizes the scientific methodology, explicitly documenting AI's contribution at each stage of the conversion workflow, from initial analysis through iterative refinement.
- [**Case Study: Migrating a Large Legacy Oracle Estate to PostgreSQL Through Automation**](./references/studies-and-projects/samuel/case-study.md) — A practitioner-oriented overview covering the migration challenge, pipeline architecture, object-level conversion results, difficult problems solved, and lessons learned.
- [**Conversion from Oracle to PostgreSQL: Introduction to a Scientific Project on Large-Scale Automated Database Migration**](./references/studies-and-projects/samuel/conversion_from_oracle_to_postgresql.md) — A methodological treatment framing the migration as a research project, with emphasis on the interactive human-AI collaboration process, iterative rule refinement, and the scientific questions the project addresses.

### DocSync — AI-Assisted Enterprise Application Development

The DocSync case study documents the end-to-end construction of a production-grade enterprise integration application using an AI coding assistant as the primary implementation driver, with the human engineer acting as architect, reviewer, and domain expert. The study catalogues the **full spectrum of code changes** that occurred during development — not only **refactorings**, but also **business-driven feature additions**, **paradigm shifts** (e.g., synchronous processing to batch framework with state persistence and asynchronous execution), **platform and framework adaptations**, **language evolution**, and resolution of static analysis findings. A key contribution is the **systematic analysis of prompting patterns** that proved effective across different change types: context anchoring through reference projects, incremental extension over monolithic prompts, explicit specification of domain-specific business constants, debugging via symptom description, and treating paradigm changes as architectural decisions that require explicit context rather than expecting the AI to identify them autonomously. The study generalises these observations into **reusable procedures for future AI-assisted projects** and identifies limitations where human oversight remains essential, such as security verification, testing strategy, and architectural judgment.

The full case study is available as [**DocSync — Case Study: Enterprise Application Development Driven by AI Prompting**](./references/studies-and-projects/docsync/docsync-case-study.md).

## RÉA - Code Documentation


### Case Study: AI-Assisted Source Code Documentation for Escrow Delivery

#### Introduction

This case study documents the application of AI-assisted documentation to a large enterprise software escrow repository. The mission involved adding inline source code documentation to a complex, multi-technology system delivered to a client as an escrow arrangement — a backup of source codes ensuring business continuity and regulatory compliance.

The primary objective was to produce API documentation from inline comments, enabling the client to maintain and extend the system independently. Unlike typical software maintenance tasks that focus on code changes, this mission addressed the complementary need for comprehensive documentation — a critical aspect of software maintainability that is often deferred or neglected.

#### Context and Mission Scope

The escrow repository aggregates source code from multiple upstream repositories into a unified delivery structure. The system itself is a large enterprise application comprising two primary deliveries:

| Delivery | Description | Technology Stack | Documentation Tooling |
|----------|-------------|------------------|-----------------------|
| **Backend System** | Business logic layer | Java, Spring | Javadoc (JDK 8) |
| **Backend System** | User interface | JavaScript, Dojo | JSDoc |
| **Portal System** | Web application layer | .NET (C#) | DocFX + custom tools |
| **Backend DB** | Database layer | Oracle PL/SQL | custom tools |
| **Portal DB** | Database layer | SQL Server T-SQL | custom tools |

#### Documentation Requirements

The mission operated under strict constraints:

1. **No Code Modifications**: Only documentation comments could be added; the source code itself remained unchanged.
2. **Language Specification**: Source code comments were required to be in Slovak per the client's request, while task tracking was conducted in English.
3. **Multi-Source Documentation**: The approach required consolidating information from multiple sources, including:
   - The code itself, with the AI analyzing component roles, relationships, and usage.
   - API documentation generated from source code comments.
   - External documentation of the original system.
   - External documentation of previous system versions built on a different technology stack.
   - Database content, which was used to verify or correct documentation based on enum values or table data.

#### Documentation Formats and Tools Challenges

The mission faced significant challenges in selecting and implementing documentation tooling for each technology layer.

**Legacy .NET Tooling**

The .NET projects relied on older framework versions lacking modern documentation tools. Our solution involved:
- Employing a legacy version of DocFX as the core generator.
- Developing custom build scripts to wrap DocFX commands.
- Enforcing C#-specific rules for XML comments, such as using `<see cref>` for cross-references.

**JavaScript and Dojo AMD to JSDoc Conversion**

The JavaScript codebase used Dojo's AMD-style inline comments instead of the standard JSDoc format. We addressed this by:
- Implementing a custom parser with the Dojo AMD loader to extract module documentation.
- Converting the content from the Dojo format to a JSDoc-compatible output.
- Performing separate parsing for each UI module.
- Generating a `tree.json` file for the module hierarchy and a `details.json` file for the full API.

**Custom Oracle PL/SQL Tooling**

In the absence of a widely-used standard for Oracle database documentation, we:
- Designed a custom API comment format for PL/SQL.
- Established a process to generate two output variants: an internal version for review and a final version for client delivery.

**SQL Server T-SQL Tooling**

Building on the Oracle tooling, we adapted the approach for SQL Server by:
- Modifying the Python toolchain to support T-SQL.
- Ensuring a consistent documentation style across both database platforms.
- Applying the same dual-output strategy for internal review and client delivery.

#### AI-Created Documentation Tooling

All documentation tooling was created through an augmented AI approach where the user specified requirements, and the AI prepared implementation plans, implemented the tools, tested them, and integrated them as reusable skills. This represented a significant portion of the mission's effort:

- **Total Commits**: Over 190 commits were made to tooling (skills, build scripts, Python generators).
- **Total Time Spent**: Approximately 120 hours were dedicated to tooling creation and adjustments.

The tooling was developed iteratively, with multiple change requests implemented during the documentation process.

Initially, skills were created through human-AI collaboration. Later in the process, a third-party skill (skill-creator) was employed for more formal testing of skill effectiveness and performance. However, a full evaluation was not completed because it started late in the process when many artifacts were already documented. The skill testing was also problematic due to the varying complexity and types of objects documented within a single language layer. Cross-layer comparison was difficult given the time constraints of the escrow mission.

#### Language and Paradigm Diversity

The AI models understood most code constructs well out of the box across all languages, consistently detecting parameters, error handling, return values, and business logic. The primary variance was in processing time and performance, which was mainly influenced by source file sizes. The Oracle database layer proved particularly challenging due to the sheer volume of objects and large code file sizes.

#### Dictionary and Terminology Sources

A project-specific dictionary was created to ensure correct Slovak terminology in the documentation. The dictionary addresses common errors that AI models, trained primarily on English, tend to produce when generating Slovak text. The principle was simple: the AI consulted the dictionary before writing documentation, replacing incorrect terms (marked by a human reviewer during documentation generation) with correct ones.

The dictionary was iteratively refined throughout the project:
- **Initial Creation**: Based on common AI-generated errors observed during the early documentation phases.
- **Ongoing Updates**: New terms were added as errors were identified during the generation process and subsequent human review.
- **Cross-Layer Consistency**: Skills for each layer instructed the AI to use documentation from other layers (e.g., Java documentation skills referenced external system documentation, and database skills referenced application layer APIs in Java).

This cross-referencing approach ensured consistent terminology across all technology layers. A dedicated skill (doc-term-review) was created specifically to audit and ensure terminology consistency between the source code documentation and external system documentation.

#### Human Review and Quality Assurance

Despite the dictionary and detailed skills, human review remained essential. Even with AI-assisted documentation, the human review effort represented a significant percentage of the total work:

| Activity | Time Spent | Commits | Percentage |
|----------|------------|---------|------------|
| AI Documentation (source code) | ~169h | ~1,480 | 82% |
| Human Review | ~36h | ~200 | 18% |

Human review followed a phased approach:

1. **Initial Tuning Phase**: In an augmented AI model (user + AI), a human reviewed texts generated for small documentation jobs and updated the terminology, skills, rules, and tooling accordingly.
2. **Autonomous Execution**: Once tuned, larger autonomous jobs were executed without human intervention.
3. **Batch Review**: A large-batch human review (human + AI assisted) was performed.
4. **AI Fixes**: The AI addressed the findings from the batch reviews.

Human reviewers focused on:
- Terminology accuracy and consistency.
- Business logic interpretation.
- Completeness of documentation.
- Detection of AI-generated errors or hallucinations.

The review process was tracked via separate GitLab issues for each component, demonstrating that AI-assisted documentation still requires substantial human oversight for quality assurance. Approximately 200 commits were made during human review activities.

#### Performance Monitoring and Effort Tracking

The entire documentation process was designed to be strictly measurable. This included:

- **Coverage Tracking**: General CLOC coverage and detection of undocumented artifacts per documentation site.
- **Performance Monitoring**: Metrics such as LOC/hour and objects/hour.
- **Job Timing**: Run times reported as time spent in GitLab issues.
- **Historical Analysis**: Performance inferred from commit history and time tracking.
- **Effort Tracking**: Human review and tooling time were tracked separately.

To collect these metrics, the AI assistant's skills and rules contained detailed instructions for:
- Commit separation and naming conventions.
- AI markers and labels.
- GitLab communication rules.
- Issue tracking and progress reporting.

Some documentation sites were tracked with separate reports as part of the build process. The database sites incorporated tracking of the documentation process into the final documentation site, though this tracking was removed for the client-facing version.

##### Methodology

###### AI-Assisted Documentation Workflow

The AI agent followed a systematic workflow:

1. **Source Analysis**: Read and understand code in multiple languages.
2. **Context Analysis**: Analyze the type of documented component, its role in the system, dependencies, and dependents.
3. **Comment Generation**: Add inline documentation following language-specific conventions.
4. **Format Validation**: Ensure compliance with documentation standards.
5. **Documentation Generation**: Execute build scripts to produce HTML API documentation.
6. **Progress Tracking**: Update GitLab issues with completion status.

###### Multi-Technology Documentation and Specialized Skills

The repository's diverse language and framework stack required distinct documentation approaches. The mission involved developing specialized skills for each technology:

| Skill | Purpose |
|-------|---------|
| doc-java | Java Javadoc generation |
| doc-dotnet | .NET documentation generation with DocFX |
| doc-js | JavaScript/JSDoc parsing |
| doc-sql-ora | Oracle PL/SQL documentation |
| doc-sql-mssql | SQL Server T-SQL documentation |
| doc-term-review | Terminology consistency audit |
| cindy-skills | Architecture recovery and dependency tracking (external) |

Each skill contains detailed instructions for documenting specific component types.

The **Java documentation** skill includes special rules for REST controllers, package-info files, and service classes. These supplementary instruction files provide component-specific guidance that goes beyond the general documentation philosophy. The skill uses the Cindy toolkit to understand code relationships by analyzing Java abstract syntax trees to detect misplaced Javadoc comments (e.g., comments placed between annotations and class declarations, which breaks Javadoc association) and generating PlantUML diagrams showing class relationships. This is essential for the "TO WHOM" documentation aspect, allowing the AI to identify actual class users by tracing code references rather than guessing.

The **.NET documentation** skill includes C#-specific rules for XML comment placement, cross-references, property patterns, and finding undocumented classes. The skill contains detailed guidance on documenting properties, methods, and cross-class references in the context of class dependencies and dependents.

The **JavaScript documentation** skill handles the Dojo AMD module format, which uses non-standard inline comments instead of standard JSDoc blocks. Special rules exist for documenting modules, constructors, prototype methods, and properties, including what to skip (e.g., trivial getters/setters, framework wrappers, empty modules).

The **Database documentation** skill (for both Oracle and SQL Server) focuses on identifying who calls each database object and how it is used within the application's context. The Oracle skill handles different object types—views, packages, tables, triggers—each with its own documentation rules (e.g., package specifications and bodies must be documented together with matching content, and views are documented differently from packages). The key principle is to document not just what the object does, but which application components call it and for what purpose.

The **Terminology review** skill references the project dictionary to audit documentation for consistent Slovak terminology, addressing the challenge of AI models producing incorrect translations.

###### Agent Configuration

The mission employed RooCode as the primary AI coding assistant, configured with:

- **Primary Model**: `minimax-m2.5` (81.3% of tasks)
- **Secondary Model**: `google/claude-sonnet-4-6` (14.7% of tasks)
- **Operating Modes**: `code` (52%) and `code-minimax` (48%)

##### Reporting

We collected several metrics during the process, including Agent Task Execution Metrics (Root Tasks, Subtasks, Input Tokens, Output Tokens, Total Cost) from client machines. This data was collected manually but is planned for future integration into PANOPTUS client telemetry. We also gathered detailed Tool Usage Patterns (read_file, apply_diff, execute_command) with Error Analysis (error ratios and causes), Productivity Metrics per subsystem and language (LOC Added, Time Spent, LOC/hour, Objects/hour), and Human Review metrics (Time Spent, Errors Identified, Time spent fixing AI errors).

##### Summary, Position Within RÉA, Key Findings, Success Factors, Challenges Addressed, Lessons Learned

As a foundational case study for RÉA, this experiment applies the core pillars by addressing the Problem of undocumented code, analyzing its Structure, applying controlled Changes through AI tooling, and Evaluating the impact on maintainability. The collected metrics have been analyzed, and a detailed analysis with publication of the results is planned for the upcoming project period. From the initial data and lessons learned, we can conclude that the escrow documentation experiment was a necessary prerequisite for designing final  RÉA-doc tooling. The project also highlighted the usefulness of the cindy toolkit for the java-doc skill, in contrast to the other documentation skills where it was not used. The high cost of human review requires analysis, and we will design and test mitigation strategies on the GDF3 framework and the future GKO3 documentation mission. Furthermore, we plan to evaluate the quality of AI-generated documentation (before and after human review) using the RÉA-Eval readability metrics. This will allow us to measure the impact of human review effort on documentation quality, moving beyond traditional structural proxies to assess if the interventions genuinely improved readability.



## RÉA — Supporting Tools

Building practical SKILLs required investing in specialized tooling. The supporting layer combines purpose-built utilities with selected third-party best-of-breed tools and libraries, integrated into a coherent workflow. Key components include health-check and quality-assessment utilities adapted for selected languages, pattern-matching and text-analysis engines, and external tool integrations that extend the SKILLs' reach beyond pure source code into configuration, infrastructure, and documentation artifacts.

### Cindy — Automated Architecture Recovery Toolkit

Cindy is a comprehensive toolkit for automated architecture recovery and deep repository comprehension in large software systems. It addresses a critical gap in AI-assisted development: LLMs and coding agents perform poorly on complex legacy codebases because they lack holistic context. Cindy analyzes the entire repository ecosystem — not just source code, but configuration files, build scripts, containerization definitions, dependency manifests, project structure, and documentation — to produce a rich, contextual understanding.

Built around a blackboard architecture, Cindy uses cascading detector scripts that incrementally contribute to a shared repository model. The detectors start with general analysis (file types, folder patterns) and progress to specific information (language detection, configuration analysis, AST parsing). The results are synthesized into layered, human-readable reports covering: Repository Layout, Project Structure, Containerization, Technology Stack, Build/Test/Deploy Lifecycle, Core Architecture, and Critical Patterns.

Cindy operates at the **Structure/Organisation** domain within RÉA, providing the foundational understanding required before any maintenance intervention. It answers *"What am I looking at?"* before RÉA SKILLs address *"What should I change?"* and *"How do I change it?"*

**Reference**: See [Cindy introduction](./references/studies-and-projects/cinderella/introduction.md) for a more detailed description. Usage of toolkit is also documented in a peer-reviewed publication submitted to ICECET 2026 (Marko et al., *Cindy: A Toolkit for Automated Architecture Recovery in Large Software Repositories*).

### Ngangkari — Agent for Inspecting Coding Agents

The success of any prompt, rule, or SKILL depends on the agent that executes it. Agents such as RooCode, KiloCode, and Claude construct their system prompts differently — from roles, rules, tool instructions, and environmental context (workspace files, open files). Despite standardisation efforts (https://agentskills.io/specification), the ecosystem remains heterogeneous, and a SKILL that works under one agent may fail under another.

Three specific challenges complicate SKILL development:

1. **Conflicting instructions** — A SKILL.md executes within a system context that may contain rules contradicting the agent's own instructions (from global rules or repository-level AGENTS.md files).
2. **Hidden agent dependencies** — SKILLS are often written for a specific agent (e.g., Claude) and rely on its default sub-agents (e.g., `subagent_type=Explore`), reducing portability.
3. **Environmental noise** — Agents inject open files, file listings, and other context into messages. While helpful in general, this can confuse specialised tasks and waste context window capacity. Per-task environment configuration is crucial but poorly supported.

Understanding execution context, prompt construction, and environment assembly is therefore critical for building transferable AI workflows.

**Ngangkari** automates analysis of Coding Agents. Implemented as a Mode in RooCode, it inspects the documentation and source code of coding agents and generates comparative research reports. Ngangkari was also employed to investigate privacy and security-related topics and agent implementations during the preparation of Deliverable D6.3 *Report on submitting sensitive source code and data to AI models*. Several of these reports appear in our publications; see the Research chapter.

