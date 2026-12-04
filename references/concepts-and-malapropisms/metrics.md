# Software Metrics and the Problems They Measure (and Don't)

## Overview

In the previous three documents, we examined how three foundational software engineering concepts have drifted from their original, precise meanings:
1. **Refactoring** ([`refactoring.md`][refactoring-link]): From Fowler's strict "behavior-preserving transformation" to a catch-all term for any code change.
2. **Design Patterns** ([`patterns.md`][patterns-link]): From Alexander's multi-scale, morally-infused language to a flat catalog of class-level recipes and language workarounds.
3. **Code Smells** ([`codesmells.md`][codesmells-link]): From Beck and Fowler's 22 heuristic indicators to 56+ conflated hierarchies mixed with bugs, vulnerabilities, and style issues.

This fourth document examines the **measurement layer** that sits on top of these concepts: **software metrics**. Metrics were introduced to bring objectivity, quantifiability, and automation to software quality. But metrics suffer from their own set of profound limitations: they measure proxies, not realities; they cannot capture the full spectrum of software problems; and when treated as targets, they actively distort the very qualities they were meant to improve.

This is not a story about malapropism (the misuse of a word), but about **misalignment** (the gap between what we measure and what actually matters).

## The Promise of Software Metrics

Software metrics emerged from a desire to bring engineering rigor to software development. If we cannot directly measure "quality," "maintainability," or "good design," we can measure things that correlate with them:
- **Size**: Lines of Code (LOC), number of methods, number of parameters
- **Complexity**: Cyclomatic Complexity, Halstead Complexity, Cognitive Complexity
- **Coupling**: Afferent/Efferent Coupling (Ca/Ce), Fan-in/Fan-out
- **Cohesion**: Lack of Cohesion of Methods (LCOM)
- **Inheritance**: Depth of Inheritance Tree (DIT), Number of Children (NOC)
- **Others**: ... and many more: maintainability indices, code churn, duplication rates, test coverage, security scores, and numerous tool-specific or domain-specific metrics. The landscape continues to grow.

The motivation was clear: if we can measure these properties, we can track them over time, set thresholds, automate detection, and drive measurable quality improvements. Tools like SonarQube, Checkstyle, PMD, and CodeClimate built entire ecosystems around this premise.

## The Misalignment Problem

### 1. Not All Metrics Measure Smells

Many software metrics were designed to measure structural properties, not code smells. Yet they are routinely used as smell indicator or even direct *smell detectors*:

| Metric | What It Actually Measures | How It's Misused |
|---|---|---|
| **Cyclomatic Complexity** | Number of linearly independent paths through code | Treated as "Spaghetti Code" smell |
| **LOC / Method Length** | Physical size of a method | Treated as "Long Method" smell |
| **LCOM** | Statistical correlation between method field usage | Treated as "God Class" or "Lazy Class" smell |
| **Ca/Ce (Coupling)** | Number of incoming/outgoing class dependencies | Treated as "Feature Envy" or "Message Chain" smell |

The problem: **A metric can be high without the corresponding smell being present.** A method can be 100 lines long because it's a straightforward data transformation (not a smell). A class can have high coupling because it's a legitimate orchestrator or facade (not a smell). Treating metric thresholds as smell detectors produces false positives and misses the heuristic, context-dependent nature of smells.

### 2. Not All Smells Are Measurable

Fowler's original definition emphasized that smells are **surface indications** — heuristic "sniffs" that suggest deeper problems. Many smells resist quantification:

| Smell | Why It's Hard to Measure |
|---|---|
| **Speculative Generality** | Requires understanding intent vs. actual usage (abstract class created "just in case" but never subclassed) |
| **Divergent Change** | Requires historical knowledge (one class changed for many unrelated reasons over time) |
| **Shotgun Surgery** | Requires historical knowledge (one change requires modifications across many classes) |
| **Alternative Classes with Different Interfaces** | Requires semantic understanding (two classes do the same thing but with different methods) |
| **Data Class** | Requires understanding role (class with only getters/setters vs. legitimate DTO/POCO) |
| **Comments (as deodorant)** | Requires understanding purpose (explaining "why" vs. explaining "what") |

These smells require **context, history, and semantic understanding** — things that static metrics cannot capture. Tools that try to measure them using proxies (e.g., "abstract class with zero subclasses = speculative generality") produce high false positive rates, because the proxy doesn't capture the intent or the deeper problem.

As Fowler and Beck wrote in *Refactoring* (1999), when introducing the smell concept: "One thing we won't try to give you is precise criteria for when a refactoring is overdue. In our experience, no set of metrics rivals informed human intuition."

This raises an open question: if metrics are directly unreliable as direct smell detectors but can flag suspicious regions, could AI-assisted judgment — trained on expert-reviewed cases and using metrics as indicators rather than rules — approximate the "informed human intuition" that Fowler and Beck relied on? Exploring this intersection of metrics, AI judgment, and smell detection is an area worth investigating.

### 3. Metrics Reveal Problems That Aren't Smells

Many metrics were designed to detect structural issues, but they often reveal entirely different categories of problems:

| Metric | What It Might Reveal (That Isn't a Smell) |
|---|---|
| **High Cyclomatic Complexity** | Potential untested edge cases → **Bug risk** |
| **High Coupling (Ca)** | Tight integration points → **Deployment/dependency risk** |
| **Deep Inheritance (DIT)** | Fragile base class changes → **Maintenance risk** |
| **High Code Churn** | Frequently changing module → **Process/requirement instability** |
| **Low Test Coverage** | Unverified behavior → **Functional defect risk** |
| **Duplicate Code** | Inconsistent fixes → **Bug propagation risk** |

When a metric flags "high complexity," it might not be a "smell" at all — it might be a module that is inherently complex because it implements a complex algorithm, or it might be a security-critical module that needs extra scrutiny. Treating all metric violations as "smells to be refactored" misses the richer diagnostic information the metric actually provides.

## Goodhart's Law in Software Metrics

> "Any observed statistical regularity will tend to collapse once pressure is placed upon it for control purposes." — Charles Goodhart (1975)[goodharts-law-original]

> "When a measure becomes a target, it ceases to be a good measure." — Popular phrasing attributed to Goodhart; actually coined by Marilyn Strathern (1997)[strathern-goodharts-law]

This is perhaps the most fundamental problem with software metrics. Once metrics are tied to quality gates, performance reviews, or CI/CD pipelines, developers optimize for the metric, not the underlying quality — and the metric itself becomes a proxy that no longer correlates with what it was supposed to measure.

### Examples of Metric Gaming

| Metric | How It Gets Gamed | Result |
|---|---|---|
| **Test Coverage** | Write trivial tests that assert `x == x` | High coverage, low confidence |
| **Cyclomatic Complexity** | Split complex method into many small methods, each still complex | Lower per-method complexity, same total complexity |
| **LOC** | Add blank lines, verbose variable names, unnecessary comments | Larger codebase, same functionality |
| **Code Smell Count** | Delete the smelly class entirely (even if it's needed) | Fewer smells, worse architecture |
| **Duplicate Code** | Extract duplicate into a shared method that takes 10 parameters | Less duplication, more coupling |

### The Illusion of Improvement

When teams hit their "zero code smells" quality gate, the dashboard looks green. But the underlying problems may be worse:
- Code is fragmented into tiny methods that are harder to understand holistically
- Abstract hierarchies are created prematurely to avoid "speculative generality" flags
- Legitimate complex algorithms are obscured by forced simplifications
- Developers spend more time fixing metric violations than fixing actual bugs

As one developer put it on Reddit (2026)[reddit-metrics-discussion]: *"All metrics have biases, and at some point they can become counter-productive, because attracting too much focus on them, being gamed, consciously or not. Not everything can be measured, or at least not in a simple way. Listen to engineers more than metrics."*

This reinforces our conclusion that many recipes in popular literature—even in scientific studies—that promote blanket directives like "fix all issues" or "reduce complexity" are wrong and accelerate this problem: they encourage the incorrect gamification and misuse of metrics, while AI should be used to analyze and judge, not to blindly follow simple "run until everything is fixed" rules.

## The Subjectivity of "Objective" Metrics

Metrics feel objective because they produce numbers. But the interpretation of those numbers is deeply subjective:

| Aspect | Why It's Subjective |
|---|---|
| **Thresholds** | Is cyclomatic complexity > 10 bad? > 15? > 20? Different tools use different thresholds |
| **Weighting** | Does a "Major" smell matter more than a "Critical" bug? Tools decide arbitrarily |
| **Context** | A 50-line method in a parser is normal; a 50-line method in a controller is suspicious |
| **Language** | Metrics calibrated for Java don't translate to Python, JavaScript, or Rust |
| **Domain** | Financial code tolerates less complexity than game code; metrics don't know the difference |

Yamashita and Moonen (2013)[yamashita-moonen-smells-prediction] found that code smell detection tools produce significant false positives because they lack context. Palomba et al. (2014)[palomba-developers-perception-smells] found that developers' perception of smells varies significantly — what one developer considers a smell, another considers acceptable. Metrics cannot resolve this subjectivity; they can only mask it behind a veneer of numerical objectivity.

## The Tool-Driven Metricization

Modern quality tools have created an ecosystem where metrics drive behavior:

### The Dashboard Illusion

Tools like SonarQube present three categories:
1. **Bugs** (functional defects)
2. **Vulnerabilities** (security issues)
3. **Code Smells** (maintainability issues)

Each has a severity (Blocker, Critical, Major, Minor, Info) and a remediation effort estimate. This creates the illusion that all three categories are comparable and can be managed the same way. But they are fundamentally different:
- A bug must be fixed (the code is wrong)
- A vulnerability must be fixed (the code is dangerous)
- A smell should be investigated (the code might be suboptimal)

Treating them equivalently leads to inappropriate prioritization and the "metricization" of heuristics.

### The Quality Gate Trap

Quality gates ("no new Critical smells," "coverage > 80%," "duplication < 3%") turn metrics into pass/fail criteria. This creates several problems:
1. **Binary thinking**: Code is either "passing" or "failing," ignoring the continuum of quality
2. **Local optimization**: Developers fix the metric violation in the smallest possible way, not the underlying problem
3. **Dashboard anxiety**: Teams focus on keeping the dashboard green rather than improving the code
4. **Loss of judgment**: Junior developers trust the tool's flags over their own understanding

### The Technical Debt Metaphor

Tools estimate "technical debt" as the time to fix all metric violations. This metaphor is seductive but misleading:
- Not all metric violations are debt (some are false positives)
- Not all debt is measurable (architectural debt, process debt, knowledge debt)
- Paying down metric "debt" doesn't necessarily improve quality (Goodhart's law)
- The metaphor encourages "zero debt" thinking, which is neither possible nor desirable

## Toward a Better Relationship with Metrics

Metrics are not useless — they are **diagnostic tools**, not **quality scores**. A better approach treats them the way clinicians interpret vital signs: as indicators that warrant investigation, not diagnoses in themselves.

### 1. Metrics as Symptoms, Not Diagnoses

| Vital Sign | What It Indicates | What the Doctor Does |
|---|---|---|
| High blood pressure | Possible cardiovascular risk | Investigates diet, stress, genetics, lifestyle |
| Elevated white blood cells | Possible infection or inflammation | Investigates symptoms, history, other tests |
| High LOC | Possible complexity or bloat | Investigates intent, history, alternatives |
| High complexity | Possible maintainability risk | Investigates algorithm, domain, test coverage |

Metrics should trigger investigation, not automatic remediation.

### 2. Multi-Dimensional Assessment

No single metric captures quality. A better approach uses multiple dimensions:

| Dimension | Metrics | Purpose |
|---|---|---|
| **Structural** | LOC, CC, LCOM, Ca/Ce | Detect potential complexity |
| **Historical** | Churn, age, change frequency | Detect instability |
| **Functional** | Test coverage, mutation score | Detect unverified behavior |
| **Security** | CWE matches, vulnerability scans | Detect exploitable weaknesses |
| **Process** | PR size, review time, cycle time | Detect workflow bottlenecks |
| **Perceptual** | Developer surveys, code review feedback | Detect human-experienced problems |

### 3. Context-Aware Thresholds

Thresholds should vary by:
- **Language**: Python tolerates different complexity than Java
- **Domain**: Financial code vs. game code vs. scripting
- **Role**: Controller vs. utility vs. domain model
- **History**: Stable module vs. frequently changing module

### 4. Human Judgment in the Loop

Metrics should augment, not replace, human judgment:
- **Code reviews** catch problems metrics miss (intent, clarity, appropriateness)
- **Developer feedback** calibrates thresholds and detects false positives
- **Pair programming** builds shared understanding of what "good" looks like
- **Post-mortems** connect metric trends to real-world outcomes

### 5. Outcome Metrics, Not Output Metrics

Instead of measuring what we produce (LOC, complexity, smell count), measure what matters:
- **Lead time**: How long to deliver a change?
- **Change failure rate**: How often do changes break production?
- **Mean time to recovery**: How fast do we fix problems?
- **Developer satisfaction**: How do developers feel about the code?
- **Bug escape rate**: How many problems reach production?

These outcome metrics (similar to DORA metrics) connect code quality to business value, avoiding the trap of optimizing for proxies.

## Connecting the Dots: Metrics in Context of the Previous Three Documents

| Concept | Original Meaning | Current Usage | Metric Problem |
|---|---|---|---|
| **Refactoring** | Behavior-preserving transformation | Any code change | Metrics can't verify behavior preservation; they measure structural change |
| **Patterns** | Multi-scale, context-dependent solutions | Flat catalog of recipes | Metrics can detect pattern structure, but not pattern appropriateness |
| **Smells** | 22 heuristic indicators | 56+ conflated hierarchies | Metrics treat smells as violations to eliminate, not indicators to investigate |
| **Metrics** | Diagnostic proxies for quality | Quality scores and gates | Metrics become targets, triggering Goodhart's law and loss of judgment |

The common thread: **We have replaced nuanced, context-dependent judgment with simplified, metric-driven automation.** The original concepts (refactoring, patterns, smells) were designed to be used by experienced practitioners who understood context, trade-offs, and intent. Metrics were introduced to scale these concepts to large teams and automated tools. But in doing so, we lost the very qualities that made the concepts useful.

## Conclusion

Software metrics are not wrong — they are **incomplete**. They measure proxies, not realities. They capture structure, not intent. They produce numbers, not understanding. And when treated as targets, they actively distort the qualities they were meant to improve.

A better approach would:
1. Treat metrics as **symptoms to investigate**, not violations to eliminate
2. Use **multiple dimensions** of assessment, not single scores
3. Apply **context-aware thresholds**, not universal rules
4. Keep **human judgment in the loop**, not replace it with automation
5. Measure **outcomes that matter**, not outputs that are easy to count

As the previous three documents showed, the concepts of refactoring, patterns, and smells have already suffered from proliferation, conflation, and loss of precision. Metrics risk compounding these problems by treating the simplified, metric-friendly versions of these concepts as the whole truth.

The goal is not to abandon metrics, but to use them wisely: as diagnostic tools that trigger investigation, not as quality scores that replace judgment. Because in the end, software quality is not a number — it's a judgment call made by experienced practitioners who understand context, trade-offs, and intent. And no metric can capture that.

## References

1. Fowler, M., & Beck, K. (1999). *Refactoring: Improving the Design of Existing Code*. Addison-Wesley. [fowler-beck-refactoring-book]

2. Yamashita, A., & Moonen, L. (2013). "To what extent can maintenance problems be predicted by code smell detection? An empirical study." *Information and Software Technology*, 55(12), 2223-2242. [yamashita-moonen-smells-prediction]

3. Palomba, F., Bavota, G., Di Penta, M., Oliveto, R., & De Lucia, A. (2014). "Do they really smell bad? A study on developers' perception of bad code smells." *ICSME 2014*. [palomba-developers-perception-smells]

4. Fontana, F.A., Dietrich, J., Walter, B., Yamashita, A., & Zanoni, M. (2016). "Antipattern and Code Smell False Positives: Preliminary Conceptualization and Classification." *SANER 2016*, 609-613. [fontana-smell-false-positives]

5. Mäntylä, M.V., Smolcak, T., & Toivonen, T. (2006). "Subjective evaluation of software evolvability using code smells: an empirical study." *Empirical Software Engineering*, 11(4), 423-444. [mantyla-subjective-evolvability]

6. Sjøberg, D.I., Yamashita, A., Anda, B.C., Mockus, A., & Dyba, T. (2013). "Quantifying the Effect of Code Smells on Maintenance Effort." *IEEE Transactions on Software Engineering*, 39(8), 1144-1156. [sjoberg-smells-maintenance-effort]

7. Pecorelli, F., Palomba, F., Khomh, F., & De Lucia, A. (2020). "Developer-Driven Code Smell Prioritization." *MSR 2020*. [pecorelli-smell-prioritization]

8. Goodhart, C.A.E. (1975/1984). "Problems of monetary management: The UK experience." In: *Monetary Theory and Practice: The U.K. Experience*, pp. 91-121. Macmillan. [goodharts-law-original]

9. Strathern, M. (1997). "'Improving ratings': audit in the British university system." *European Review*, 5(3), 305-321. [strathern-goodharts-law]

10. Beyer, N., Jones, C., Patterson, D., & Stepanov, N. (2017). *Site Reliability Engineering*. O'Reilly. (DORA metrics) [site-reliability-engineering]

11. Rosenzweig, P. (2007). *The Halo Effect: And the Eight Other Business Delusions That Deceive Managers*. Free Press. (Applied to metrics: measuring what's easy vs. what matters) [halo-effect]

12. SonarSource. (2025). "Understanding Code Smells." [sonarsource-understanding-smells]

13. Reddit r/codereview. (2026). "What metrics actually matter for code quality?" [reddit-metrics-discussion]

14. Verwijs, C. (2021). "On Technical Debt and Code Smells." [verwijs-technical-debt-smells]

15. Munro, M.J. (2005). "Product Metrics for Automatic Identification of 'Bad Smell' Design Problems in Java Source-Code." *METRICS'05*. [munro-product-metrics]

16. Padilha, F.F., et al. (2014). "On the Effectiveness of Concern Metrics to Detect Code Smells." *CAiSE 2014*. [padilha-concern-metrics]

17. Pecorelli, F., Lujan, S., Lenarduzzi, V., Palomba, F., & De Lucia, A. (2022). "On the adequacy of static analysis warnings with respect to code smell prediction." *Empirical Software Engineering*. [di-nucci-static-analysis-warnings]

<!-- Link definitions -->

[refactoring-link]: refactoring.md
[patterns-link]: patterns.md
[codesmells-link]: codesmells.md
[goodharts-law-original]: https://www.semanticscholar.org/paper/Problems-of-Monetary-Management%3A-The-UK-Experience-Goodhart/0ae623749b30de53a39cf05813f5f3842e422c01
[strathern-goodharts-law]: https://www.cambridge.org/core/journals/european-review/article/abs/improving-ratings-audit-in-the-british-university-system/FC2EE640C0C44E3DB87C29FB666E9AAB
[sonarsource-understanding-smells]: https://www.sonarsource.com/resources/library/code-smells/
[reddit-metrics-discussion]: https://www.reddit.com/r/codereview/comments/1ret3iz/
[verwijs-technical-debt-smells]: https://medium.com/the-liberators
[fowler-beck-refactoring-book]: https://martinfowler.com/books/refactoring.html
[yamashita-moonen-smells-prediction]: https://doi.org/10.1016/j.infsof.2013.08.002
[palomba-developers-perception-smells]: https://doi.org/10.1109/icsme.2014.32
[fontana-smell-false-positives]: https://doi.org/10.1109/saner.2016.84
[mantyla-subjective-evolvability]: https://doi.org/10.1007/s10664-006-9002-8
[sjoberg-smells-maintenance-effort]: https://doi.org/10.1109/tse.2012.89
[pecorelli-smell-prioritization]: https://doi.org/10.1145/3379597.3387457
[site-reliability-engineering]: https://sre.google/sre-book/table-of-contents/
[halo-effect]: https://archive.org/details/haloeffecteighto00rose_0
[munro-product-metrics]: https://doi.org/10.1109/metrics.2005.38
[padilha-concern-metrics]: https://doi.org/10.1007/978-3-319-07881-6_44
[di-nucci-static-analysis-warnings]: https://doi.org/10.1007/s10664-022-10126-5

