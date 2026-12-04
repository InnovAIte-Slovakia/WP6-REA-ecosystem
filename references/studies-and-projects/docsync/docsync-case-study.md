# DocSync – Case Study: Enterprise Application Development Driven by AI Prompting

**Author:** Government IT Development Team  
**Date:** May 2026  
**Language:** English

> **Note on naming:** Real project and system names have been anonymised. The integration service described here is referred to as **DocSync**. The national document registry it reads from is called **NatReg**. The international Interpol database it writes to is called **InterpDB**. A pre-existing internal reference application with reusable batch-processing patterns is called **RefApp**.

---

## Abstract

This case study documents the end-to-end construction of **DocSync** — a production-grade enterprise integration service that synchronises national identity document records (NatReg) with an international stolen and lost travel document database (InterpDB) operated by Interpol — using an AI coding assistant as the primary implementation driver. The entire backend and frontend were produced through a sequence of natural-language prompts, with the human engineer acting as architect, reviewer, and domain expert rather than as a line-by-line coder. The study analyses the types of code changes that occurred, the prompting patterns that worked, and generalises procedures for future projects.

---

## 1. Context and Motivation

A government ministry operates NatReg, a system that tracks all travel documents issued in the country. An international obligation arising from Interpol membership requires that stolen and lost documents be reported to the InterpDB database. This synchronisation had to be automated, monitorable, and resilient to outages.

The project started in an environment where another internal system (RefApp) existed with similar batch-processing patterns, and where a SoapUI mockup definition of the InterpDB web services was available. The developer decided to use an AI assistant not as a code-completion tool, but as the primary implementer, while personally providing domain knowledge, architectural decisions, and quality control.

The entire project was created over a few days (early to late April 2026) with an estimated 5–8× speed-up compared to traditional development.

---

## 2. Technology Stack

The project is built on Spring Boot 3.5.x with IBM DB2 as the database, Liquibase for schema management, Apache HttpClient 5 for SOAP communication, and Angular 17 with standalone components for the frontend. On the observability side, OpenTelemetry, Micrometer, and Logbook are used. The build system is Gradle 8.x. The entire stack matches the standards used in the ministry's environment and was inherited from existing projects without modification — the AI assistant adapted to existing conventions, not the other way around.

---

## 3. Reconstruction of the Project's Creation

### 3.1 Foundation from an Existing Project

The project did not start from scratch. The repository contained older commits from February and March 2026 related to a different module (a notification client, Keycloak authentication, Helm charts). These parts were later explicitly removed by the prompt "remove nases functionality" — an interesting example of how AI can not only add but also clean up code that has lost relevance.

The DocSync module itself began in early April 2026 with a commit that brought a basic Spring Boot application skeleton with security configuration, a heartbeat service, a semaphore mechanism for high availability, and logging infrastructure. This is not code generated from scratch — it is a copy of a template project that the AI assistant received as context.

### 3.2 Domain Analysis and Data Modelling

The first real development prompt asked the AI to analyse a SoapUI mockup file and document the data model. This is a key pattern: start with documentation, not code. The AI read the XML definition and identified all SOAP operations — CreateOrUpdateSLTDRecord, DeleteSLTDRecord, RetrieveSLTDRecord, SearchDocument, Actions, StartInit, FinalizeInit, GetStatistics, ChangeRetentionDate, Clear — before a single line of Java was written.

The AI then generated a complete set of DTO classes for the request and response structures of each SOAP operation, correctly identifying that all operations share a common AnswerDto response. The use of Lombok annotations (@Getter, @Setter) was explicitly specified in the prompt as a project convention.

### 3.3 SOAP Client and Command Handler

The prompt for implementing the SOAP client included the question "Does it make sense?" — the developer invited the AI to confirm or challenge the proposed architecture. The AI proposed a two-layer structure: a low-level SltdSoapClient managing HTTP connections and XML serialisation, and a SltdCommandHandler as a typed facade for business logic. This separation of concerns is a textbook enterprise integration pattern and the AI implemented it without further explanation.

### 3.4 Database Model and Migrations

The prompt for the JPA entity SltdDocumentRequest contained a key instruction: "The class represents a Table and I need flat list of columns... Maybe use @Embedded, @Embeddable or something if you want." The AI chose @Embedded/@Embeddable for nested structures (theft info, add info), which is the correct choice for value objects without independent identity. It also automatically generated a Liquibase changeset for schema initialisation.

An interesting moment arose with the NatReg repository — the developer did not want to create a JPA entity for the read-only schema, only native SQL queries with projection interfaces. The AI correctly used the Spring Data projection pattern with native queries, which is a less common but elegant approach.

### 3.5 Complex UNION Query and Pagination

One of the technically most demanding prompts requested implementation of a query across multiple NatReg tables using UNION ALL, filtered by a dynamic sub-select on document categories. The AI correctly identified that Spring Data cannot automatically derive a count query from a UNION ALL native query, and implemented a separate count query wrapped in a PageImpl.

### 3.6 Business Logic and Refactoring

The central InterpolSyncCommandHandler class was built up gradually through a series of prompts. First the basic logic was implemented (find-or-create in the map, determining the CREATE/UPDATE/DELETE operation), then came a refactoring prompt: "In this method you are creating entries into 2 tables. Split the functionality into 2 methods." The AI correctly recognised the code smell and split the monolithic method into four focused private methods, each with a single responsibility.

### 3.7 Batch Processing — A Paradigm Shift

One of the most important moments in the project was the prompt: "The way it is implemented it locks the schema. And UI is not responsive while this method is running. That's why I want to implement it as BatchProcessor implements ComplexBatchProcessor." This is not a refactoring in the classical sense — it is a paradigm shift from simple synchronous processing to a batch framework with state persistence, pagination, asynchronous execution, and auditing.

The AI took patterns from RefApp and adapted them for DocSync. Each batch run is now stored in the database (BatchProcess entity), every entity change is audited (EntityChange), and the batch processes records page by page with its own transaction for each record (REQUIRES_NEW propagation).

### 3.8 Debugging and Bug Fixing

Not everything worked on the first attempt. A debugging prompt documented a situation where the batch was triggered, SQL statements were visible in logs, but no data appeared in the UI. The developer identified the problem (missing CRON in the scheduler, incorrect configuration in application.yaml) and asked the AI to precisely copy the pattern from RefApp. This is an example where the AI needed an explicit reference point — saying "fix it" was not enough; it was necessary to show what the correct implementation should look like.

Similarly, asynchronous batch execution from a REST controller did not work on the first attempt and required another prompt with a reference to a specific implementation in the reference project.

### 3.9 Functional Extension — Retry Mechanism

The retry functionality prompt was formulated at the business level: "If the patrdocSltdMap lastResult is PENDING then user should be able by clicking on button in this line to execute Retry. Also multi item retry should be possible." The AI implemented the entire stack — backend service, REST controller, and Angular components for individual and bulk retry.

A key nuance was the distinction between manual and automatic retry: "add argument to it if you reuse it retryByBatch true/false because only batch retry will increment retryCount. Manual retries via UI will not." This is an example of a business rule that the AI cannot derive on its own — it must be explicitly specified.

### 3.10 Automatic Retry Batch and Email Notifications

The prompt for the AutomaticPendingRetryBatch combined multiple requirements at once: find records with PENDING status and retry count < 5, run every minute, send email when the maximum is reached. The AI added the Spring Mail dependency, implemented an HTML email template, and integrated the entire flow. The email server configuration was provided directly in the prompt as a YAML snippet.

### 3.11 Angular Frontend — Modern Patterns

The UI prompt was deliberately vague: "best technology: Angular." The AI chose Angular 17 with standalone components (no NgModule), Angular Signals for reactive state, Angular Material for UI components, and Reactive Forms for search criteria. These are modern Angular 17 patterns, not older approaches — the AI correctly chose current best practices.

The development proxy configuration (proxy.conf.json) was generated automatically, resolving the CORS problem without developer intervention.

### 3.12 Visual Identity and Localisation

A CSS styles prompt referenced existing files and requested colour scheme adaptation. The AI identified the ministry logo and integrated it into the header. Later came a prompt for multi-language support (SK, EN, DE, ES, FR) with a language switcher and flag icons — the AI implemented the i18n infrastructure without changing backend code.

### 3.13 Advanced Features and Optimisations

In later project phases, features were added such as export to XML and XLSX (Apache POI), column sorting in grids, personal column visibility preferences saved to localStorage, statistical counters with automatic refresh, indexes for slow queries, and a new RenewInInterpol batch for renewing the retention date in InterpDB.

The indexes prompt was formulated as an observation: "There are slow queries." The AI analysed existing queries and proposed missing indexes — an example of diagnostic capability, not just implementation.

### 3.14 Removal of Functionality

The final prompt "remove nases functionality" is an interesting case: the AI had to identify and remove an entire branch of code (a notification client) that was part of the repository but not relevant to DocSync. This demonstrates that AI can not only add but also clean up code.

---

## 4. Types of Code Changes

### 4.1 Changes That Are Not Refactorings

The majority of changes in this project are not refactorings in the classical sense — they are new features implemented based on business requirements. Adding the lastSyncDate field to the map entity and propagating it through the entire stack (entity, Liquibase changeset, DTO, UI) is a typical example of incremental data model extension. Similarly, adding a new automatic retry batch or a retention renewal batch are pure new features without any refactoring aspect.

An interesting case is the retry mechanism implementation — the code was written from scratch, but with an explicit instruction to maximise reuse of existing code. The AI therefore did not create duplication, but extended existing logic with a new entry point.

### 4.2 Refactorings

A classical refactoring occurred when the monolithic processPatrdocEntry method was split into four focused methods. The developer identified the code smell (one method doing too much) and the AI performed the refactoring without changing behaviour. Similarly, changing logging statements from INFO to DEBUG is a pure refactoring without functional change.

### 4.3 Business Requirements

Business requirements were formulated at various levels of abstraction. Some were very concrete: "Set nationalReference to SVK", "Set always STL when creating SltdDocumentRequest fields." Others were at a higher level: "If retry count reaches 5 (configured maximum) send email to email address." The AI was able to work with both types, implementing concrete requirements directly and decomposing abstract ones into implementation steps.

### 4.4 Paradigm Changes

The most significant paradigm change was the transition from synchronous processing to a batch framework. The original doTheJob() implementation processed all records in a single transaction, blocking the UI. The new implementation uses the BatchProcessor/ComplexBatchProcessor pattern with its own transaction per record, batch state persistence, and asynchronous execution. This is not a refactoring — it is a fundamental change in architectural approach.

The second paradigm change was the introduction of database-stored configuration (ConfigProperty entity) instead of static configuration in application.yaml. This allowed operators to change parameters (email address, maximum retry count, retention period) via the UI without restarting the application.

### 4.5 Platform and Framework Changes

The project uses Spring Boot 3.5.x, the latest version at the time of development. Angular 17 with standalone components is also the latest approach. These choices were not explicitly specified in the prompts — the AI chose current versions automatically. An interesting case is SoapUI 5.4.0, where the AI diagnosed incompatibility with Java 9+ (the removed sun.misc.BASE64Decoder class) and proposed a solution — an example where the AI recognised a platform problem outside the code itself.

### 4.6 Standard and Third-Party Library Changes

During development, several dependencies were added: Spring Mail for email notifications, Apache POI for XLSX export, i18n libraries. Each dependency was added in response to a specific business requirement, not preventively. The AI correctly identified which libraries were needed and added them to the build configuration.

### 4.7 Language Evolution

The code uses modern Java features: records (projection interfaces), var for local variables, switch expressions, Optional for null-safe operations. On the TypeScript side, Angular Signals (a new reactive primitive in Angular 17), standalone components, and modern RxJS patterns are used. The AI consistently chose modern language constructs without explicit instruction.

### 4.8 Fixing CQT Findings

The prompt "diagnostic logs – logger.info change them to debug" is a direct response to a CQT (Code Quality Tool) finding — excessive logging at INFO level in production code. The AI identified all relevant logging statements and changed their level. Similarly, the DMS client refactoring in older commits (improve thread safety and error handling based on the sonarqube recommendations) documents systematic resolution of SonarQube findings.

---

## 5. Prompting Patterns

### 5.1 Context Anchoring

The most effective prompts began with a reference to existing code: "Get inspired how the model is being modelled in this Java application." This gave the AI context about project conventions without needing to enumerate them explicitly. Similarly, a reference to the reference project (RefApp) allowed the AI to adopt proven patterns instead of inventing new ones.

### 5.2 Pasting Data Directly into the Prompt

When implementing mappings (document types, country codes), the developer pasted data directly into the prompt as an HTML table or YAML snippet. The AI correctly processed these data and transformed them into code. This is more effective than referencing external files that the AI may not have access to.

### 5.3 Validation Question

The prompt "Does it make sense?" invited the AI to confirm or challenge the proposed architecture. This is an important pattern — the developer does not need to be certain of every architectural decision and the AI can provide an independent perspective. In this case, the AI confirmed the proposed two-layer SOAP client structure.

### 5.4 Code Smell Identification

The prompt "In this method you are creating entries into 2 tables. Split the functionality into 2 methods" is an example of identifying a code smell without explicitly naming the pattern. The developer described the problem (one method doing too much) and the AI performed the correct refactoring. It is not necessary to know the term "Single Responsibility Principle" — describing the problem is sufficient.

### 5.5 Incremental Extension

Most features were added incrementally: "Add field lastSyncDate... Also update the schema changelog." Each prompt extended existing functionality by one aspect. This is more effective than trying to implement everything at once — the AI has better context and is less likely to make mistakes.

### 5.6 Explicit Business Constants

Some business rules cannot be derived by the AI on its own: "Set nationalReference to SVK", "Set always STL when creating SltdDocumentRequest fields." These constants must be explicitly specified in the prompt. The developer must know which values are domain-specific and cannot be derived from context.

### 5.7 Reference to a Reference Project

A recurring pattern was a reference to another project: "Copy patterns how scheduled batches are executed exactly how it is from RefApp." This is an effective way to transfer proven patterns without needing to describe them in detail. The AI can analyse existing code and adapt it for a new context.

### 5.8 Debugging via Symptom Description

The prompt "some issue with @Transactions? in logs I can see insert into entity_change but nothing is executed, no data visible via UI" describes a symptom, not a cause. The AI was able to identify the probable cause from this description (missing scheduler configuration) and propose a solution. This is an example of the AI's diagnostic capability.

### 5.9 Multi-Level Requirements in a Single Prompt

Some prompts combined multiple requirements: "find all map entries that lastResult is PENDING and max retry < 5 or not set (5 is configured retry max count), execute every 1 minute (configuration in application.yaml), for every entry execute retry use case, add argument retryByBatch true/false, if retry count reaches 5 send email." The AI was able to process such a complex prompt and implement all aspects consistently.

---

## 6. Generalised Procedures for Future Projects

### 6.1 Start with Analysis, Not Code

The first prompt should always request analysis and documentation of existing artefacts (API definitions, database schemas, business rules). This gives the AI context for all subsequent implementation prompts and reveals the full scope of the problem before implementation begins.

### 6.2 Provide a Reference Project

If another project exists with similar patterns (batch processing, SOAP integration, security configuration), reference it explicitly. The AI can analyse existing code and adapt proven patterns, which is faster and more reliable than generating from scratch.

### 6.3 Specify Project Conventions Once, Reference Repeatedly

Specify conventions (annotation libraries, package structure, naming patterns) in the first prompt and reference them in subsequent prompts: "Get inspired how the model is being modelled in this Java application." The AI remembers context and applies conventions consistently.

### 6.4 Specify Business Constants and Domain Rules Explicitly

Values such as national code, theft type, maximum retry count cannot be derived by the AI from context. These values must be explicitly specified in the prompt. The developer must have domain knowledge and know which values are domain-specific.

### 6.5 Incremental Approach Is Better Than Large Prompts

Break complex features into smaller steps. Instead of one large prompt "implement the entire retry mechanism," it is better to: (1) add the batchRetryCount field, (2) implement the retry service, (3) add the REST endpoint, (4) add the UI button. Each step is verifiable and errors are easier to identify.

### 6.6 Debug via Symptom Description

When something does not work, describe the symptom (what you see in logs, what is displayed in the UI) and ask the AI for a diagnosis. The AI can identify the probable cause from the symptom description. If that does not work, add a reference to a reference implementation that does work.

### 6.7 Identify Refactoring by Describing the Problem

You do not need to know the name of the pattern (Single Responsibility Principle, Extract Method). It is sufficient to describe the problem: "this method does too much," "these two classes do the same thing." The AI identifies the correct refactoring and performs it.

### 6.8 Paradigm Changes Require Explicit Context

When you want to change the architectural approach (e.g., from synchronous to batch processing), provide explicit context: why the change is needed, what the target state is, and ideally a reference to a reference implementation. The AI cannot identify the need for a paradigm change on its own — that is the architect's role.

### 6.9 Store Prompts in the Repository

Prompts are part of the project documentation. Store them in a `.ai/prompts/` directory in the repository. This enables reconstruction of development history, onboarding of new team members, and preparation of case studies.

### 6.10 AI as Partner, Not Tool

The most effective approach is to treat the AI as an experienced developer to whom you explain business context and architectural decisions. You ask questions ("Does it make sense?"), discuss alternatives, and the AI implements. The developer remains responsible for domain knowledge, architectural decisions, and quality control.

---

## 7. Limitations and Risks

Despite high productivity, AI-driven development has its limitations. The AI cannot identify the need for a paradigm change on its own — that requires the developer's architectural knowledge. Some bugs (incorrect scheduler configuration, missing CRON) required multiple iterations and explicit reference points. The AI can generate code that is syntactically correct but semantically wrong — for example, incorrect country code mappings or incorrect CREATE/UPDATE operation determination logic.

Security aspects (OAuth2 configuration, password management, SQL injection prevention) must be explicitly verified by the developer. The AI generates secure code in common cases, but in specific domain contexts, knowledge of particular security requirements may be lacking.

Testing remains the developer's responsibility. The project contains k6 load tests, but unit and integration tests were not generated by the AI — this is an area where AI-driven development lags behind the traditional approach.

---

## 8. Conclusion

The DocSync project demonstrates that AI-driven development is a viable and highly productive approach for production enterprise integration systems. The key to success is not replacing the developer with AI, but effective collaboration: the developer provides domain knowledge, architectural decisions, and quality control; the AI implements. Prompts stored in `.ai/prompts/` are as valuable an artefact as the code itself — they document decisions, context, and the evolution of the system.

The estimated 5–8× productivity increase is realistic for implementation tasks. The developer's time shifts from writing code to defining requirements, verifying results, and solving problems that the AI cannot solve on its own. This is a fundamental change in the developer's role — from craftsman to architect and reviewer.

For future projects, we recommend: start with analysis, provide a reference project, store prompts, and treat the AI as a partner, not a tool.

---

*This case study was created based on analysis of the DocSync repository, prompts in `.ai/prompts/`, and git commit history from April–May 2026.*
