
# Case Study: Migrating a Large Legacy Oracle Estate to PostgreSQL Through Automation

## How a script-driven conversion and deployment pipeline transformed a high-volume Oracle migration into a repeatable engineering workflow

## 1. Introduction

This case study describes the design and evolution of an automated Oracle-to-PostgreSQL migration pipeline built for a large legacy database estate. What began as a series of seemingly straightforward syntax-conversion tasks quickly became a broader engineering effort involving extraction, transformation, type reconstruction, dependency handling, deployment ordering, logging, and repeated rule refinement.

The scale of the source system made automation essential. The migration scope covered tables, views, standalone types, indexes, triggers, package specifications, package bodies, subtype domains, array helpers, cursor-derived rowtypes, and PostgreSQL-side compatibility helpers. At the package layer alone, the source estate included **9,996 package bodies**, **39,607 procedures**, and **16,061 functions** across **58 modules**. At the structural layer, the workflow generated PostgreSQL output for **13,561 tables**, **10,619 views**, **725 standalone types**, **8,424 non-primary-key indexes**, and **4,406 triggers**.

At this scale, manual rewriting was not a realistic delivery model. The migration therefore had to become an automated system rather than a loose collection of converters. Over time, the project evolved into a repeatable workflow that could extract Oracle metadata, generate PostgreSQL SQL, collect outputs into deployment-ready structures, deploy them with dependency-aware ordering, and use the results of each run to steer the next round of improvements.

A central lesson from the project was that successful Oracle-to-PostgreSQL migration depends on much more than syntax translation. It also requires clear treatment of unsupported Oracle features, reliable operational visibility, a clean distinction between hard errors and temporary dependency states, and the ability to rerun the workflow safely as conversion rules mature.

## 2. Initial Situation and Migration Challenge

The source system consisted of a large Oracle estate organized into many business and technical modules. The migration scope included at least the following module families: **ABS, ABS2, ACM, ACM2, BEM, CDM, CDM2, CLM, CLM2, COM, COM2, CPR, CPR2, DMS, DMS2, DTR, FXU2, GDM, GDM2, GEN, GEN2, ILI, ILI2, INT, IUH, LDM, LDM2, LGM, LGM2, MCM, MDM, MDM2, MMM, MMM2, ORG, ORG2, PAD, PMM, PMM2, PTR, PTR2, QUE2, QUO2, REI, REI2, REM, REM2, REP, REP2, RPM, RPM2, SBA, SBA2, UBI, UBI2, UEM, UEM2, and WMM**. Some workflow stages explicitly excluded selected modules or object categories, but they still appeared in source counts and had to be understood as part of the wider migration landscape.

The challenge was not only the number of objects, but also the diversity of Oracle-specific constructs. Tables could include partitioning strategies with no direct equivalent in the current PostgreSQL scope. Views embedded Oracle-specific SQL semantics such as `NVL`, `NVL2`, `DECODE`, `(+)` outer joins, `DUAL`, and `MINUS`. Types introduced package-local naming, `%TYPE`, `%ROWTYPE`, and `TABLE OF` patterns. Indexes carried Oracle physical clauses and special forms such as `CLUSTER`. Triggers included Oracle-only system and compound behaviors. Packages added procedural logic, constants, globals, overload patterns, exception handling, logging calls, package-variable behavior, and deep cross-object dependencies.

As a result, this migration could not be solved by a single converter or by isolated manual fixes. It required a staged, script-driven workflow capable of handling both structural and procedural objects, producing measurable outputs, and learning from every upload failure, unresolved dependency, and unsupported construct discovered during iterative runs.

## 3. Objectives

The project pursued a practical set of migration objectives:

- convert Oracle database objects into PostgreSQL-compatible SQL at large scale
- preserve behavior as closely as possible where direct conversion was feasible
- reduce manual rewriting effort across a large multi-module schema landscape
- support repeatable module-by-module and full-estate execution
- separate hard conversion errors from unresolved dependency conditions
- make progress measurable through logs, counts, and rerunnable workflows
- prefer deployable PostgreSQL output with documented limitations over silent omission

These objectives shaped both the individual converters and the orchestration workflow surrounding them.

## 4. Overall Architecture of the Migration Workflow

The migration workflow gradually evolved into a staged engineering pipeline rather than a simple set of format converters:

**Oracle source files → extraction scripts → PostgreSQL SQL generation → helper object generation → ordered upload, later evolved into unified dependency-aware upload collection → dependency/error reporting → rule refinement → rerun**

In practice, this involved several dedicated scripts and phases, including:

- table conversion
- view conversion
- standalone type conversion
- index conversion
- trigger conversion
- extraction of package types, constants, globals, and cursor definitions
- subtype/domain generation
- array/domain generation
- package function and procedure conversion
- ordered upload to PostgreSQL
- workflow-level logging and summaries

A key architectural lesson was that structural objects had to be processed before packages. Type definitions, helper domains, table rowtypes, and deployment support SQL all influenced whether later package outputs could even be created or uploaded successfully. Global jobs also needed to run once per full workflow rather than once per module. This reduced repeated work, shortened runtime, and stabilized dependency behavior.

A later architectural refinement was the introduction of a unified upload collection stage. Instead of uploading each converted object family directly from its original module output directory, the workflow added a collector step that copied generated SQL files from all modules into a single shared upload directory with ordered filename prefixes. This made it possible to run one dependency-aware upload loop across mixed object families such as package-support SQL, standalone types, tables, views, package-local array domains, indexes, and triggers. The approach reduced orchestration complexity, improved cross-family dependency resolution, and avoided having to redesign every converter just to support a new upload order.

## 5. Tables

The table conversion phase became one of the earliest stable foundations of the migration. Its role was to transform Oracle table definitions into PostgreSQL-compatible SQL while preserving structure, naming intent, and deployment usability across a large number of modules. The converter handled datatype mapping, identifier normalization, foreign-key extraction, partition-related handling, and standardized output generation. Because the table layer was broad and comparatively stable, it became one of the key foundations for everything that followed.

Across **58 modules**, the table conversion workflow processed **13,561 Oracle table source files** and produced **13,561 PostgreSQL SQL files**, giving **100% file-level conversion coverage** for the counted table set. Several modules were especially large, including **PMM (1,903 tables)**, **GEN2 (1,735)**, **SBA (1,511)**, **PTR (1,086)**, and **CLM (1,067)**. These numbers show that the migration was already operating at a scale where manual table rewriting would have been unrealistic.

At the same time, full file-level coverage did not always imply feature-for-feature equivalence. In a small number of reviewed cases, Oracle-specific partitioning features had no direct PostgreSQL counterpart in the current converter scope. For example, the tables **`UNIUS.COM2_ADJ_ACC`**, **`UNIUS.COM2_ADJ_MAIN_EXT`**, and **`UNIUS.COM2_ADJ_TAX`** used **Oracle REFERENCE partitioning**, which was unsupported in the target workflow. These tables were still generated, but created as **regular non-partitioned tables**. This illustrates an important migration principle from the project: generating deployable PostgreSQL objects with documented limitations was preferred over silently dropping unsupported Oracle features.

## 6. Views

The view conversion phase was one of the most technically demanding parts of the structural migration. Unlike tables, Oracle views frequently embed Oracle-specific semantics directly in query logic. As a result, the converter had to perform not only syntax adaptation but also semantic rewriting for Oracle-specific SQL behavior.

Based on module-level counts, the view conversion process handled **10,619 Oracle view source files** and produced **10,619 PostgreSQL SQL files** across **58 modules**, representing **100% file-level generation coverage** for the measured view scope. The largest modules included **PMM (2,782 views)**, **CLM (1,449)**, **COM (933)**, **REI (739)**, **RPM (685)**, and **PTR (576)**.

Beyond generation counts, the project also tracked operational conversion status using `Total`, `OK`, `Errors`, and `Dependency` metrics. These snapshots showed that many remaining problems were no longer caused by basic converter failures, but by unresolved dependencies between objects. Examples included:

- **ABS2:** Total 27, OK 26, Errors 0, Dependency 1
- **ACM:** Total 133, OK 93, Errors 0, Dependency 40
- **ACM2:** Total 4, OK 3, Errors 0, Dependency 1
- **CDM:** Total 490, OK 394, Errors 0, Dependency 96
- **CDM2:** Total 26, OK 22, Errors 0, Dependency 4
- **CLM:** Total 1,439, OK 1,105, Errors 4, Dependency 330

These results show that the view conversion stage matured beyond raw SQL rewriting and became strongly influenced by deployment ordering and object availability. As the converter improved, dependency management became increasingly important.

## 7. Types, Domains, Arrays, and Rowtypes

Type conversion became a distinct migration problem in its own right. Oracle types carried package-local meaning, naming collisions, object semantics, and dependencies on `%TYPE`, `%ROWTYPE`, `TABLE OF`, and cursor-derived structures. This made type handling a critical bridge between structural migration and package conversion rather than a minor formatting step.

At the direct object-type level, the workflow processed **725 Oracle type source files** and generated **725 PostgreSQL SQL files** across **58 modules**, representing **100% file-level generation coverage** for the counted type scope. The heaviest modules included **PMM2 (205 types)**, **CLM2 (92)**, **PTR (59)**, **CPR (44)**, **COM2 (39)**, and **RPM2 (39)**.

However, the real complexity of this layer extended beyond standalone object types. The migration also had to deal with package-qualified naming, subtype-to-domain conversion, array/domain generation, Oracle `TABLE OF` declarations, `%TYPE`, `%ROWTYPE`, and cursor-derived record structures. These requirements led to dedicated extraction and post-processing stages, including separate handling for subtype domains, helper array generation, and cursor rowtype reconstruction.

This layer was especially important because incorrect or missing type handling could block later procedural conversion even when functions or procedures themselves were otherwise syntactically convertible. The migration therefore treated type extraction, normalization, and package-qualified naming as foundational design decisions rather than secondary formatting details.

## 8. Indexes

Index conversion introduced a different kind of migration problem than tables, views, or types. Here, the main task was not only syntax adaptation, but also deciding which Oracle index definitions should remain standalone in PostgreSQL and which were already implicitly handled elsewhere in the workflow. In particular, `unius.pk_*.idx` files were intentionally excluded from index conversion counts because primary key definitions were handled as part of table conversion.

Within that scoped non-primary-key set, the index workflow processed **8,487 Oracle index source files** and generated **8,424 PostgreSQL SQL files**, representing approximately **99.3% file-level generation coverage** across **58 modules**. The largest modules included **PMM (1,719 indexes)**, **CLM (788)**, **CDM (651)**, **COM (597)**, **SBA (572)**, and **ABS2 (507)**.

This layer required Oracle-specific cleanup such as removing physical storage clauses, normalizing naming, and handling function-based definitions where possible. It also exposed a more semantic side of DDL migration, because PostgreSQL may treat some index-backed constraints differently from Oracle-style standalone index definitions.

Some skipped cases were intentional rather than accidental. For example, two indexes in **PMM2** on `PMM2_RS_MEDFEE` using Oracle `DECODE(TO_CHAR(...), NULL, NULL, TO_CHAR(...))` patterns were excluded as useless indexes, confirmed by the original author. Likewise, Oracle **CLUSTER indexes** identified in **PTR** and **RPM** were skipped because the converter had no direct PostgreSQL equivalent for that construct.

The fact that only **63 counted non-PK index files** did not lead to generated outputs suggests that the converter was already highly effective for this object family, while still applying selective logic rather than forcing one-to-one output in cases where PostgreSQL handling differed or Oracle definitions had no practical migration value.

## 9. Triggers

Trigger conversion added another important layer to the migration because it touched database-side behavior rather than only structural definitions. In many legacy Oracle systems, triggers encode operational logic that is closely tied to table lifecycle events, audit patterns, or application-side assumptions. As a result, trigger migration had to be treated as more than a simple DDL rewrite.

Across **58 modules**, the trigger workflow processed **4,414 Oracle trigger source files** and generated **4,406 PostgreSQL SQL files**, representing approximately **99.8% file-level generation coverage**. The largest trigger-heavy modules included **PMM (715 triggers)**, **CLM (372)**, **PMM2 (330)**, **COM (324)**, and **PTR (304)**.

The small gap between Oracle trigger source count and generated PostgreSQL outputs did not primarily reflect ordinary conversion failure. In the reviewed cases, the omitted triggers belonged to Oracle-specific categories that were intentionally skipped or not yet supported by the converter. These included several **system/database triggers** in the ACM and ACM2 modules, with events such as `GRANT`, `REVOKE`, `LOGON`, `LOGOFF`, `CREATE`, `DROP`, and `SERVERERROR`, as well as one **Oracle compound trigger** in the SBA module. Since these constructs do not map directly to standard PostgreSQL trigger conversion in the same way as table-level DML triggers, they were excluded from generated output rather than incorrectly rewritten.

More precisely, review of the eight non-generated trigger cases showed that **seven were Oracle system/database triggers** and **one was an Oracle compound trigger**. This demonstrates that the trigger layer achieved high coverage while still keeping unsupported constructs visible and traceable.

## 10. Packages and Procedural Code

Packages and procedural code represented the most difficult phase of the migration. This layer included extraction of package-level types, constants, globals, and cursor definitions, followed by function and procedure conversion, internal package-call rewriting, exception-handling transformation, logging adaptation, and package-variable strategy for PostgreSQL.

The scale of this layer was substantial even before conversion quality was measured. Based on module-level counts, the source estate included **9,996 package bodies**, **39,607 procedures**, and **16,061 functions** across **58 modules**. The largest package-heavy modules included **REP (2,346 package bodies)**, **PMM (1,943)**, **CLM (1,177)**, **PMM2 (532)**, **SBA (433)**, and **COM (420)**. At the procedure/function level, some modules were especially dense: **PMM** alone contained **7,117 procedures** and **4,589 functions**, **REP** contained **5,982 procedures**, **SBA** contained **4,550 procedures**, and **CLM** contained **3,519 procedures** and **2,817 functions**. These figures show that package migration was not a secondary concern; it was one of the central engineering problems of the whole project.

Unlike structural objects, package migration depended heavily on prior success in types, helper domains, arrays, and upload ordering. A package converter could appear syntactically strong while still failing operationally due to missing type definitions or unresolved dependencies.

As a **module-level illustration rather than an estate-wide package total**, one measured **CDM** package conversion run processed **1,064 files**, of which **971 were OK** and **93 still had errors**. Used in that narrower way, the figures are valuable because they show what iterative progress looked like inside a single module without overstating package-wide coverage. They also illustrate an important point from the journey: once large-scale package conversion became possible, the main engineering question shifted from whether procedural conversion could work at all to how quickly new rules could eliminate the remaining edge cases.

This layer also pushed the migration toward a more framework-like design. Package-qualified naming, public-variable substitution, cursor extraction, array generation, and local call rewriting all became necessary supporting mechanisms rather than optional enhancements.

## 11. Deployment Workflow and Dependency Handling

A major insight from the project was that successful conversion did not guarantee successful deployment. Upload ordering mattered, object dependencies mattered, and accurate reporting mattered. For this reason, the workflow had to distinguish clearly between deployable objects, hard conversion or upload failures, and unresolved dependency cases that could succeed later in the same run.

This distinction became especially important in the view and package layers, where the converter could generate SQL correctly, yet the target object still could not be created because a referenced type, view, helper object, or procedural dependency was not available yet.

The project therefore evolved toward dependency-aware execution with logging and reruns as a normal part of the process. Structural layers were run before packages. Global jobs were designed to execute once rather than redundantly per module. Per-module metrics such as `Total`, `OK`, `Errors`, and `Dependency` made progress measurable and made it easier to target the next round of rule improvements.

During later workflow evolution, deployment ordering was further improved by collecting outputs into a shared upload directory and assigning numeric filename prefixes to reflect a preferred first-pass order. In the refined version, package support SQL was collected first, followed by standalone types, tables, views, package-local array/type/domain helpers, indexes, and triggers. This ordering was not intended to encode perfect dependency truth; instead, it served as a high-value initial pass that allowed the dependency retry loop to finish the smaller set of remaining cases.

An important benefit of this approach was that dependencies could now be resolved across object-family boundaries rather than only within one converter bucket at a time. For example, package-local array domains derived from Oracle `TABLE OF table%ROWTYPE` patterns could wait for table creation within the same global upload run instead of failing permanently in an earlier isolated package-array upload stage. In practice, this turned many previously noisy unresolved dependency reports into expected temporary states that the global retry loop could resolve later in the same run.

## 12. Results

The migration produced a repeatable, large-scale Oracle-to-PostgreSQL conversion workflow with measurable results across multiple object families. More importantly, it established an engineering method for turning an otherwise manual migration effort into a script-driven, observable, rerunnable system.

At the structural layer, the workflow generated PostgreSQL outputs for:

- **13,561 tables** from **13,561** Oracle table files
- **10,619 views** from **10,619** Oracle view files
- **725 standalone types** from **725** Oracle type files
- **8,424 non-primary-key indexes** from **8,487** Oracle non-PK index files
- **4,406 triggers** from **4,414** Oracle trigger files

For tables, views, and types, the measured file-level generation coverage was complete within the counted scope. For non-PK indexes and triggers, the workflow achieved approximately **99.3%** and **99.8%** file-level generation coverage respectively.

The structural results are especially important because they established the foundation required for later procedural conversion. They also show that the migration effort had already reached industrial scale before package handling was fully stabilized.

In packages and procedural code, the project demonstrated that large-batch conversion was feasible and measurable within a very large procedural landscape. Across the counted modules, the Oracle source estate included **9,996 package bodies**, **39,607 procedures**, and **16,061 functions**. A measured **CDM-only** package conversion run processed **1,064 files**, with **971 OK** and **93 errors**, and is best interpreted as a module-level progress example rather than an estate-wide package metric. At the same time, operational snapshots from view modules showed that many remaining problems were increasingly due to dependencies rather than basic conversion failures.

Overall, the migration matured from a collection of converters into a controlled conversion-and-deployment workflow capable of supporting large-scale iterative migration.

## 13. Most Difficult Problems Solved During the Journey

A case study of this migration would be incomplete without describing the problems that repeatedly forced redesign, new rules, or deeper tooling. These were not isolated bugs; they were recurring engineering themes that gradually shaped the final workflow.

### 13.1 Dependency ordering became a bigger problem than syntax

One of the strongest patterns in the project was that generating PostgreSQL SQL was often easier than deploying it successfully. This was especially visible in views and packages. Over time, many failures shifted away from pure converter errors and toward unresolved dependencies: missing types, missing helper domains, missing arrays, missing rowtypes, missing views, or objects being created in the wrong order.

This forced the migration to evolve from a collection of converters into an ordered workflow. Structural objects had to be created before packages. Global jobs had to run once rather than per module. Upload reporting had to separate `Errors` from `Dependency`. In practice, this distinction became one of the most important operational improvements in the whole project.

### 13.2 Package conversion depended on extraction, arrays, and rowtype reconstruction

Packages were not only large in volume, but also deeply coupled to Oracle type machinery. Repeated work was needed around extraction of package-local types and constants from PSK/PBK, subtype domain generation, package-qualified naming, `TABLE OF` handling, `%TYPE` resolution, `%ROWTYPE` resolution, generation of helper array domains, and reconstruction of cursor rowtypes from `ora_cursors.sql`.

This eventually led to dedicated stages such as type/constant extraction and `015_gen_arrays.py`. A particularly important design decision was to keep generated type and domain names fully package-qualified, because different packages could reuse the same Oracle type names with different structures. Without that rule, later package conversion would have produced collisions and incorrect dependencies.

### 13.3 Cursor-derived rowtypes and table-rowtype collections required separate handling

A recurring package-level problem involved Oracle declarations such as `TABLE OF cursor%ROWTYPE` and `TABLE OF schema.table%ROWTYPE`. These patterns were easy to extract syntactically, but much harder to deploy correctly in PostgreSQL because they depended on generated row structures rather than only on simple scalar types. The workflow therefore had to reconstruct cursor-derived rowtypes from extracted cursor definitions, append them to generated package type outputs, and later expose them as standalone upload artifacts so that domains and helper arrays depending on them could be created in dependency-aware order.

This problem also exposed a more subtle deployment lesson: generating aggregate type files was not enough once upload orchestration evolved toward one-file-per-object execution. Some cursor rowtypes were present inside aggregate outputs such as `pg_pbk_types.sql` but were still missing from the unified upload set as separate files. That gap caused unresolved dependencies until the workflow was extended to generate one file per inferred cursor rowtype in the same shared upload directory as other package-local helper objects.

### 13.4 Oracle collection semantics required repeated procedural fixes

A recurring source of bugs was the mismatch between Oracle collection behavior and PostgreSQL arrays or rewritten procedural code. One concrete example was the rewrite of Oracle collection count logic such as `x_a_remember.COUNT() > 0`. This needed to become PostgreSQL-safe array-length logic rather than a naive textual replacement. Similar issues appeared around bulk processing, collection handling, and procedural rewrites inside generated package functions and procedures.

These problems mattered because a small rewrite mistake could be repeated across hundreds of generated files. The journey therefore required repeated surgical fixes, not just broad converter passes.

### 13.5 View rewriting required semantic SQL conversion, not only token replacement

Views repeatedly exposed how much Oracle-specific logic had been embedded directly into SQL definitions. The project had to solve or refine conversion rules for constructs such as `NVL`, `NVL2`, and `DECODE`, Oracle outer joins using `(+)`, `DUAL`, `MINUS`, date/time expressions, cast and spacing issues, inline subquery edge cases, and function calls whose PostgreSQL equivalents required semantic change rather than simple textual change.

The view layer was one of the clearest examples of the migration moving from syntax rewriting toward behavior-preserving SQL transformation.

### 13.6 Some Oracle features required controlled fallbacks instead of one-to-one conversion

Several heavily discussed problems came from Oracle constructs with no clean direct PostgreSQL equivalent in the converter scope. Instead of pretending full equivalence, the workflow introduced controlled fallbacks or explicit skips.

Examples included Oracle **REFERENCE partitioning**, where reviewed tables such as `UNIUS.COM2_ADJ_ACC`, `UNIUS.COM2_ADJ_MAIN_EXT`, and `UNIUS.COM2_ADJ_TAX` were created as regular non-partitioned tables; Oracle **system/database triggers** such as `grant`, `revoke`, `logon`, `logoff`, `create`, `drop`, and `servererror`; Oracle **compound triggers**; Oracle **CLUSTER indexes**; and Oracle function-based indexes that were confirmed to be useless and intentionally omitted rather than force-translated.

These cases became important to the case study because they show that mature migration tooling does not blindly convert everything. It must also know when to fall back, skip, or document a limitation.

### 13.7 Logging, counts, and per-module summaries became steering tools

The project repeatedly returned to logging quality: work logs, error logs, skipped logs, upload summaries, and per-module status reporting. This was not just administrative detail. It became a technical steering mechanism.

Counts such as `Total`, `OK`, `Errors`, and `Dependency` made it possible to see whether the next engineering effort should focus on syntax conversion, deployment ordering, or unsupported constructs. In other words, measurement was part of the migration method itself.

### 13.8 Workflow orchestration had to mature alongside the converters

Another recurring theme was that even a good converter was not enough without the right runner and uploader behavior. Repeated work was needed around running structures before packages, avoiding repeated global jobs per module, adding better workflow logging, separating dependency failures from hard errors, deciding where post-processing scripts belonged in the global workflow, and making autoload/upload steps consistent across modules.

This is an important case-study point because it shows that the migration challenge was as much about orchestration as about conversion logic.

### 13.9 Oracle compatibility and helper emulation became part of the solution

Some of the hard work was not direct object conversion at all, but building enough compatibility around PostgreSQL so converted objects could function. This included work on Oracle-related emulation or support layers such as package global value handling via `pubvar`, `sys_context`-style behavior, Oracle metadata helpers, FDW setup and related container/library issues, and helper functions for package globals, logging, and exception handling.

This is important because it shows the migration was not just “convert files and upload them,” but also “create enough target-platform scaffolding so the converted code has somewhere to land.”

## 14. Lessons Learned

Several practical lessons emerged from the project:

### 14.1 Syntax conversion is only the beginning

Even strong SQL rewriting does not guarantee successful deployment. Dependencies, upload ordering, helper objects, Oracle compatibility scaffolding, and unsupported constructs all influence the real migration outcome. The project repeatedly showed that syntax conversion is necessary, but never sufficient, for large-scale delivery.

### 14.2 High coverage must be interpreted carefully

A generated PostgreSQL object may still represent a controlled fallback rather than full semantic equivalence. Examples in this migration included Oracle REFERENCE partitioning converted into regular non-partitioned tables, and intentionally skipped Oracle trigger or index categories. Coverage numbers are valuable, but they must always be read alongside documented limitations.

### 14.3 Deliberate exclusion can be the correct engineering choice

Not every Oracle artifact should be reproduced mechanically. In some cases, explicit skipping is more correct than forced translation. This was true for Oracle system/database triggers, compound triggers, CLUSTER indexes, and Oracle function-based indexes that added no practical value in the target environment. A mature migration workflow needs rules for exclusion as well as rules for conversion.

### 14.4 Packages require staged preparation

Procedural conversion depended on earlier handling of types, domains, arrays, rowtypes, constants, globals, and helper objects. Without that staged preparation, package conversion would have remained fragile and difficult to scale. The project showed that package migration is not just procedural rewriting; it is the downstream consumer of many earlier structural and metadata stages.

### 14.5 Logging is essential

Per-module summaries and clear classification of `OK`, `Errors`, and `Dependency` states made improvement measurable. Without that visibility, it would have been much harder to decide whether to focus next on converter rules, deployment ordering, or support-object generation. Logging became a core engineering control, not just an operational convenience.

### 14.6 Reruns are part of the method

In a migration of this size, repeated convert-upload-analyze-fix cycles are not a sign of failure. They are the normal path toward convergence. The workflow improved precisely because every rerun exposed the next meaningful group of issues to solve.

### 14.7 Upload orchestration can be separated from conversion logic

A particularly useful lesson was that major workflow improvements do not always require rewriting every converter. The project gained a great deal of flexibility by adding a separate collector stage that reorganized already-generated SQL files into a unified upload directory with a preferred execution order. This made it possible to improve deployment behavior, add dependency-aware global uploads, and support new operational modes without destabilizing the existing conversion scripts.

## 15. Next Steps

The migration journey also highlighted several natural directions for future improvement:

- improve procedural edge-case handling in package conversion
- broaden support for rare Oracle constructs where practical value justifies the effort
- continue strengthening automatic deployment ordering and dependency-aware upload behavior
- extend semantic validation between Oracle and PostgreSQL outputs
- continue refining helper and emulation objects where PostgreSQL lacks a direct Oracle equivalent
- further reduce remaining dependency-driven failures in package and view deployment
- continue improving unified upload ordering and cross-family dependency resolution for mixed structural and package-generated objects

## 16. Conclusion

This migration journey demonstrated that large-scale Oracle-to-PostgreSQL conversion is not primarily a matter of rewriting syntax. It is an exercise in building a migration system: one that can extract, transform, generate, deploy, measure, and improve.

The project achieved high structural conversion coverage across tens of thousands of objects while also establishing a practical framework for handling a procedural estate that spanned **9,996 package bodies**, **39,607 procedures**, and **16,061 functions**. Just as importantly, the journey identified a set of recurring hard problems — dependency ordering, rowtype reconstruction, Oracle-specific SQL semantics, controlled fallbacks, and workflow orchestration — that gradually turned isolated converters into a real migration pipeline.

The result was not only a set of converted files, but a repeatable and evolving conversion workflow that transformed legacy Oracle complexity into a manageable engineering process.