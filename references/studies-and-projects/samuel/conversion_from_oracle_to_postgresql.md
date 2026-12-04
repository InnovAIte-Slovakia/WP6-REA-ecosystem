# Conversion from Oracle to PostgreSQL

## Introduction to a Scientific Project on Large-Scale Automated Database Migration

### From isolated conversion scripts to a reproducible research and engineering workflow

## 1. Introduction

Our joint project focused on a difficult and highly practical scientific and engineering question: **how to convert a very large Oracle database estate into PostgreSQL in a way that is automated, repeatable, measurable, and progressively improvable**.

What initially looked like a series of local syntax-conversion tasks quickly evolved into a broader research problem. We were not dealing with a few isolated procedures, but with a large Oracle application world consisting of structural database objects, package-based business logic, custom datatypes, Oracle-specific SQL semantics, procedural helper layers, and deployment dependencies. In that setting, manual rewriting was not a realistic delivery model. The only viable path was to build a conversion system that could be repeatedly improved, measured, and rerun.

This document introduces that effort as a scientific project rather than only a case study. The project combined:

- large-scale Oracle metadata extraction,
- rule-based SQL and PL/SQL transformation,
- reconstruction of missing PostgreSQL-side helper objects,
- dependency-aware deployment,
- repeated measurement of results,
- and interactive refinement of the conversion rules based on observed failures.

A central idea of the project was that Oracle-to-PostgreSQL migration is not only a syntax problem. It is also a problem of **semantics, orchestration, dependency management, type reconstruction, logging, and controlled approximation**.

## 2. Research Motivation

The scientific motivation behind the project came from a very practical observation: organizations often hold extremely large Oracle estates whose logic has accumulated over many years. These systems contain not only tables and views, but also package-based application logic, custom datatypes, arrays, rowtypes, triggers, Oracle-specific SQL semantics, and procedural conventions that do not have a direct one-to-one equivalent in PostgreSQL.

The project therefore asked several research-oriented questions:

1. **How much of a large Oracle estate can be converted automatically into deployable PostgreSQL SQL?**
2. **What categories of Oracle features are most resistant to automation?**
3. **How should a conversion workflow be structured so that later procedural phases can build on earlier structural phases?**
4. **How can conversion quality be improved through iterative error analysis rather than one-off script writing?**
5. **How should unsupported Oracle constructs be handled so that the output remains useful, auditable, and deployable?**

The work was therefore not only implementation-driven. It also had a methodological character: every run of the conversion and upload workflow generated evidence about what kinds of rules worked, what kinds of failures remained, and what kinds of constructs required either deeper handling or controlled fallback.

## 3. Project Scale and Source Estate

The project addressed a source estate of very significant size.

At the **structural layer**, the workflow processed Oracle objects on the order of:

- **13,561 tables**
- **10,619 views**
- **725 standalone types**
- **8,424 non-primary-key indexes** generated from **8,487** source index files
- **4,406 triggers** generated from **4,414** source trigger files

At the **procedural/package layer**, the estate included:

- **9,996 package bodies**
- **39,607 procedures**
- **16,061 functions**

The migration landscape was distributed across **58 modules**, including:

**ABS, ABS2, ACM, ACM2, BEM, CDM, CDM2, CLM, CLM2, COM, COM2, CPR, CPR2, DMS, DMS2, DTR, FXU2, GDM, GDM2, GEN, GEN2, ILI, ILI2, INT, IUH, LDM, LDM2, LGM, LGM2, MCM, MDM, MDM2, MMM, MMM2, ORG, ORG2, PAD, PMM, PMM2, PTR, PTR2, QUE2, QUO2, REI, REI2, REM, REM2, REP, REP2, RPM, RPM2, SBA, SBA2, UBI, UBI2, UEM, UEM2, and WMM**.

To illustrate the scale in concrete module terms:

- **PMM** alone contained **1,903 tables**, **2,782 views**, **1,719 non-PK indexes**, **715 triggers**, **1,943 package bodies**, **7,117 procedures**, and **4,589 functions**.
- **CLM** contained **1,067 tables**, **1,449 views**, **788 indexes**, **372 triggers**, **1,177 package bodies**, **3,519 procedures**, and **2,817 functions**.
- **REP** contained **2,346 package bodies** and **5,982 procedures**.
- **SBA** contained **1,511 tables**, **572 indexes**, and **4,550 procedures**.

These numbers are important because they define the project not as a small migration exercise but as a large-scale conversion research problem.

From the perspective of scientific and engineering evaluation, these counts matter for two reasons. First, they show that the project was large enough for rare edge cases to become routine rather than exceptional. Second, they justify the focus on automation, logging, and iterative refinement: when the source estate contains tens of thousands of procedural objects, even a seemingly small systematic error family can affect dozens or hundreds of generated outputs.

## 4. How We Reached the Results

The results were not achieved by writing one converter and running it once. They emerged through a repeated interactive cycle of:

**conversion → upload → error observation → rule refinement → rerun**

The project was driven jointly through targeted questions, debugging sessions, design choices, direct code corrections, and iterative assignments. A large part of the progress came not from abstract discussion, but from very concrete requests of the following type:

- *“This piece of code should have this form; please fix the function.”*
- *“We have another problem here.”*
- *“Please surgically update it.”*
- *“Please provide me with a function to rewrite `TABLE(CAST(<expr> AS <type>)) <alias>`.”*
- *“Please add call of `normalize_lifted_nested_object(...)`.”*
- *“Please provide me with function `process_nested_objects(...)` and replace the calls in 006 and 007.”*
- *“This should become `x_a_role[...].a_role_detail_[...]`; please update the function.”*
- *“We need the same thing in the DECLARE section too.”*
- *“This rewrite is too broad.”*
- *“This is wrong; it must be lowercased and double-quoted.”*
- *“Please update `quote_special_identifiers()`.”*
- *“How do we solve `DBMS_SQL.number_table`, etc.?”*
- *“Please provide me with a manual template solver.”*
- *“Please look at the internet and find every Oracle built-in exception.”*

These prompts capture an important methodological point: the conversion system was improved through a mixture of debugging, local correction, rule generalization, and architectural brainstorming. Very often the work moved through a sequence like this:

1. identify one broken generated object,
2. isolate the exact rewrite or missing transformation responsible for the output,
3. decide whether the problem should be solved by a narrow rule, a shared helper, or a structural refactor,
4. update the converter,
5. rerun conversion and upload,
6. measure the effect in the next batch of results.

The discussion was therefore highly concrete. Instead of only saying that a converter “needed improvement,” we repeatedly worked from examples such as:

```sql
Oracle source:
    p_output('P_PROCESS_MS_CHANGES_IMPL (RQNF_LOOP) N_MS_ID=' || f_conv(x_a_ms_rqnf_data(i).n_ms_id));

Broken conversion:
    PERFORM unius.cpr_pkg_bem_utils_p_output('PERFORM unius.cpr_pkg_bem_utils_p_process_ms_changes_impl(...)

Expected direction:
    keep the string literal unchanged,
    rewrite only the actual procedure call outside the quotes.
```

or:

```sql
Oracle source:
    x_a_role(TO_CHAR(rec.n_role_id)).a_role_detail_(TO_CHAR(rec.n_roles_detail_id)) := NULL;

Expected normalized form:
    x_a_role[TO_CHAR(rec.n_role_id)].a_role_detail_[TO_CHAR(rec.n_roles_detail_id)] := NULL;
```

or:

```sql
Oracle source:
    m_a_untouchable_part_id.DELETE(TO_CHAR(i_n_part_id));

Intermediate broken form:
    m_a_untouchable_part_id.delete[TO_CHAR(i_n_part_id)];

Accepted pragmatic rewrite:
    m_a_untouchable_part_id[TO_CHAR(i_n_part_id)] := NULL;
```

or:

```sql
Oracle source:
    FOR UPDATE OF p.n_part_id WAIT 10

PostgreSQL approximation:
    SET LOCAL lock_timeout = '10s';
    ... FOR UPDATE OF p
```

or:

```sql
Oracle source:
    SELECT *
      BULK COLLECT INTO x_a_preselected_partner
      FROM unius.cpr_v_ids_store;

Expected PostgreSQL direction:
    x_a_preselected_partner := ARRAY(
        SELECT t
        FROM unius.cpr_v_ids_store t
    );
```

These examples illustrate the real character of the project: we were not merely building batch converters, but repeatedly comparing Oracle source, broken generated PostgreSQL output, and the intended target form. The work therefore combined automated transformation with continuous human-guided correction and design decisions.

Another important aspect was brainstorming about *where* a fix belonged. A recurring theme in the discussions was deciding whether a problem should be solved:

- directly in one converter,
- in a shared `dll` helper,
- in a preprocessing normalization step,
- in a late cleanup pass,
- or by a manual-template bypass for particularly difficult procedures.

That design choice was often as important as the actual regex or transformation rule. In several cases, the solution was not “add one more patch,” but rather *extract the logic into a reusable helper function*, because the same issue appeared in procedures, functions, nested lifted objects, or workflow scripts.

### 4.1 Typical Workflow of Improvement

A recurring pattern looked like this:

1. Run the converters and upload scripts on one module or on the full estate.
2. Collect the results as counts: `Total`, `OK`, `Errors`, `Dependency`.
3. Inspect the remaining error family.
4. Identify whether the problem was:
   - a syntax rewrite bug,
   - a type/domain/array generation gap,
   - a dependency-order issue,
   - an unsupported Oracle feature,
   - or a false assumption in a previous rewrite.
5. Add or refine one narrow rule.
6. Rerun the full convert-and-upload cycle.

The progress metrics illustrate this iterative convergence very clearly. For package conversion/upload runs, the project moved through milestones such as:

- **Total files: 1385, OK: 1259, Errors: 126, Dependency=0**
- **Total files: 1385, OK: 1284, Errors: 101, Dependency=0**
- **Total files: 1385, OK: 1289, Errors: 96, Dependency=0**
- **Total files: 1385, OK: 1295, Errors: 90, Dependency=0**
- **Total files: 1385, OK: 1301, Errors: 84, Dependency=0**
- **Total files: 1385, OK: 1305, Errors: 80, Dependency=0**
- **Total files: 1385, OK: 1311, Errors: 74, Dependency=0**

These milestones were not cosmetic statistics. They were used as empirical feedback after each improvement cycle. When a new shared helper was introduced, when a rewrite became more precise, or when a problematic Oracle family was normalized into an intermediate PostgreSQL-oriented form, the effect could be observed in the next conversion-and-upload run. This gave the project a measurable trajectory instead of a purely anecdotal notion of progress.

This progression is scientifically relevant because it shows that the project did not rely on unverifiable claims of “better conversion.” Instead, the effect of each family of fixes could be observed in subsequent runs.

## 5. Conversion Workflow as a Research Object

The final workflow evolved into a staged migration pipeline:

**Oracle source files → extraction scripts → PostgreSQL SQL generation → helper object generation → unified upload collection → dependency-aware upload → error/dependency reporting → rule refinement → rerun**

The main stages included:

- table conversion,
- view conversion,
- standalone type conversion,
- index conversion,
- trigger conversion,
- package type/constant/global extraction,
- subtype/domain generation,
- array/domain generation,
- function conversion,
- procedure conversion,
- unified upload preparation,
- dependency-aware upload with logging.

One important architectural conclusion was that **structural objects must be processed before packages**. Tables, views, standalone types, domains, and arrays had to be available before package procedures and functions could be meaningfully generated and uploaded. Another conclusion was that **global jobs should run once per full workflow**, not redundantly per module. A later improvement introduced a **unified upload collector** which gathered generated SQL files into a single shared directory with execution-order prefixes. This made it possible to reason about dependencies across object-family boundaries rather than only within local converter buckets.

## 6. Examples of the Most Time-Consuming Problem Families

The project repeatedly encountered several difficult technical families. These became some of the most scientifically interesting parts of the work because they exposed the limits of naive syntax translation.

### 6.1 Package Types, Arrays, and `%ROWTYPE`

One of the largest problem families involved Oracle package-local types, subtype domains, arrays, `%TYPE`, `%ROWTYPE`, and cursor-derived rowtypes.

Representative issues included:

- package-local `TYPE ... IS TABLE OF ...` definitions,
- array domains that required full package qualification to avoid collisions,
- `%ROWTYPE` and `cursor%ROWTYPE` reconstruction,
- generation of `pg_pbk_types.sql` and one-file-per-domain artifacts,
- nested collections inside records inside arrays.

A concrete example involved nested collection paths such as:

```sql
x_a_role(TO_CHAR(rec.n_role_id)).a_role_detail_(TO_CHAR(rec.n_roles_detail_id)) := NULL;
```

This had to be normalized first into a consistent intermediate form:

```sql
x_a_role[TO_CHAR(rec.n_role_id)].a_role_detail_[TO_CHAR(rec.n_roles_detail_id)] := NULL;
```

Reaching that point required new detection of:

- top-level array variables,
- nested collection fields,
- `.EXISTS`, `.NEXT`, `.COUNT`, `.FIRST` usage,
- and safe bracket conversion rules.

### 6.2 `DBMS_SQL` and Procedural Dynamic SQL

Another major family came from Oracle dynamic SQL through `DBMS_SQL`. The project had to deal with:

- `DBMS_SQL.varchar2s`
- `DBMS_SQL.number_table`
- `DBMS_SQL.date_table`
- `DBMS_SQL.timestamp_table`
- `DBMS_SQL.bind_variable`
- `DBMS_SQL.bind_array`
- `DBMS_SQL.parse`
- `DBMS_SQL.variable_value`

Part of the work consisted of mapping Oracle built-in collection types to PostgreSQL arrays in both DECLARE and PARAM sections. Another part required identifying when helper procedures should be replaced by templates or manual PostgreSQL-native logic rather than literal conversion.

The project concluded that this family should often be treated as a **subsystem**, not as a single isolated bug.

This conclusion was important methodologically. It meant that repeated failures related to `DBMS_SQL` were not handled as unrelated one-off syntax errors, but grouped into a coherent conversion problem involving parameter typing, helper procedures, dynamic statement construction, and Oracle-specific runtime expectations. In several cases the correct engineering choice was not “add another rewrite,” but to classify a procedure as a manual-template candidate or to build a PostgreSQL-native replacement strategy for that family.

### 6.3 `BULK COLLECT` and Collection Semantics

Oracle `BULK COLLECT` repeatedly caused problems, especially in the presence of:

- `WITH` clauses,
- `SELECT *`,
- object constructors,
- nested collections,
- and `TABLE(CAST(...))` patterns.

Typical debugging tasks included:

- creating a function to rewrite `TABLE(CAST(<expr> AS <type>)) <alias>`;
- fixing `WITH ... SELECT ... BULK COLLECT` so that the CTE stayed inside the generated `ARRAY(...)` assignment;
- handling `SELECT *` by injecting aliases and converting the source to a row-typed select;
- normalizing collection method calls such as `.EXISTS(...)` and `.NEXT(...)` into a stable intermediate bracket form.

A particularly important design decision was to normalize Oracle collection access into a stable intermediate syntax first, for example `arr(i)` -> `arr[i]` and `arr.NEXT(i)` -> `arr.NEXT[i]`, before attempting a later PostgreSQL-semantic rewrite. This reduced chaos in the converter pipeline and made it easier to reason about nested arrays, associative-array-style access, and collection methods across different converters.

### 6.4 Special Identifiers and Quoting

A deceptively small but operationally important family involved identifiers containing `#`, for example:

- `S_ACTION#`
- `N_UPDATE_BIT_1#`
- `%TYPE` references such as `UNIUS.CPR_PARTNER_ROLES_W.S_ACTION#%TYPE`

This required improvements to `quote_special_identifiers()` so that it would:

- quote identifiers with `#`, `/`, `-`, etc.,
- lowercase them consistently inside quotes,
- preserve `%TYPE` suffixes,
- and avoid rewriting inside string literals.

### 6.5 Oracle Built-In Exceptions

Oracle exception handlers such as:

- `dup_val_on_index`
- `no_data_found`
- `too_many_rows`
- `zero_divide`

had to be mapped to PostgreSQL SQLSTATE handlers. This required consultation of Oracle’s predefined exception list and construction of a `builtin_sqlstate_map` containing the closest PostgreSQL equivalents.

This was an example of the project going beyond syntax and into **cross-platform semantic approximation**.

### 6.6 Oracle-Specific SQL Semantics in Views and Procedures

The conversion had to repeatedly solve Oracle SQL semantics such as:

- `NVL`, `NVL2`, `DECODE`
- `SYSTIMESTAMP`, `SYSDATE`
- Oracle `(+)` joins
- `DUAL`
- `MINUS`
- `FOR UPDATE ... WAIT n`
- `DBMS_PIPE`
- `LISTAGG`
- Oracle-style `CONNECT BY`

For example, `FOR UPDATE ... WAIT 10` required a PostgreSQL approximation using `SET LOCAL lock_timeout = '10s';` rather than direct syntactic equivalence.

## 7. Methodological Importance of User Tasks and Prompts

A notable aspect of the project was that the engineering method itself emerged through concrete question-and-answer refinement. The conversion system matured not by one large specification, but through a sequence of focused interventions, such as:

- identifying that `module_name` was wrong in workflow scripts,
- separating dependency conditions from hard failures,
- introducing manual-template bypasses for complex procedures,
- improving logging headers and summaries,
- normalizing procedural rewrites through helper functions,
- expanding array detection from top-level variables to nested fields,
- and building compatibility layers for package globals and Oracle built-in behavior.

In this sense, the project also demonstrates a methodological model for scientific software work: **interactive hypothesis, patch, measurement, and rerun**.

## 8. Results Achieved So Far

The project achieved a high degree of structural conversion coverage and progressively improved procedural conversion quality across many reruns.

At the structural layer, the system generated PostgreSQL outputs for:

- **13,561 / 13,561 tables**
- **10,619 / 10,619 views**
- **725 / 725 standalone types**
- **8,424 / 8,487 non-PK indexes**
- **4,406 / 4,414 triggers**

At the procedural layer, iterative conversion and upload runs showed measurable progress from **126 errors down to 74 errors** in a **1,385-file measured package workflow**, while keeping `Dependency=0` in the reported runs. In other words, the project removed **52 procedural upload errors** from that measured workflow while maintaining a stable dependency profile. This is a meaningful result because the remaining failures are no longer dominated by random noise, but are increasingly concentrated in smaller and more intelligible technical families such as `DBMS_SQL`, `BULK COLLECT`, collection semantics, and a handful of unsupported Oracle subsystems.

## 9. Scientific Contribution of the Project

The project contributes in several ways:

1. **It demonstrates that large-scale Oracle-to-PostgreSQL conversion can be treated as a repeatable engineering workflow rather than a purely manual migration exercise.**
2. **It shows that measurement, logging, and rerun discipline are essential research tools in migration work.**
3. **It provides evidence that the hardest migration problems arise not only from syntax differences, but from type systems, procedural semantics, Oracle runtime behavior, helper-layer reconstruction, and deployment dependencies.**
4. **It offers a methodology for iterative rule refinement based on observed error families rather than ad hoc script growth.**
5. **It shows the value of controlled fallbacks, manual-template bypasses, and documented approximations where exact equivalence is not feasible.**
6. **It illustrates how interactive debugging and converter design can coexist productively: human-guided analysis identified the right problem families, while the automated workflow supplied measurable evidence after each change.**

## 10. Future Work

Natural next steps for the project include:

- completing the remaining `DBMS_SQL` subsystem,
- finishing `BULK COLLECT` and collection-method post-normalization,
- refining final PostgreSQL-semantic rewrites for `.NEXT[...]`, `.EXISTS[...]`, `.COUNT`, `.FIRST`, `.LAST`,
- extending support for unsupported Oracle package families where justified,
- and improving semantic validation between source Oracle logic and target PostgreSQL execution.

A particularly important future phase will be the second-stage normalization pass in which intermediate collection syntax such as:

```sql
arr.NEXT[idx]
arr.EXISTS[idx]
```

is transformed into real PostgreSQL-native behavior. The project deliberately chose to first normalize Oracle collection access into a stable intermediate form and only then perform the deeper semantic PostgreSQL translation.

## 11. Conclusion

The project has shown that converting a large Oracle world into a PostgreSQL world is not only a migration task but also a scientific and engineering problem of system design, semantics, orchestration, and measurement.

The scale of the source estate, the diversity of Oracle-specific constructs, and the repeated need for iterative refinement all demonstrate that successful migration requires far more than token replacement. It requires a conversion framework capable of learning from each run.

What emerged from the work was not merely a set of scripts, but a reproducible migration methodology:

- convert,
- upload,
- measure,
- analyze,
- refine,
- rerun.

That methodology, together with the achieved structural coverage and measurable procedural progress, forms the foundation of this scientific project.
