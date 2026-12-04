---
# Generated/modified by AI Kilo Code 7.8.27-gratex-028, used model gti-litellm/agent_qwen3.6-27b (earlier revisions: AI Kilo Code 7.8.27-gratex-028, used model gti-litellm/mimo-2.6-flash; AI RooCode 3.53.0, used model qwen3.6-27b)
---

Generated/modified by AI Kilo Code 7.8.27-gratex-028, used model gti-litellm/mimo-2.6-flash

# Code Smells Malapropism: The Proliferation and Confusion of Problem Classification

## Overview

The term **"code smell"** has undergone a dramatic proliferation and conceptual drift since Kent Beck coined it and Martin Fowler popularized it in 1999. What began as a focused catalog of ~22 surface indications of potential design problems has expanded to hundreds of named "smells" across multiple overlapping categories, with blurry boundaries between code smells, design smells, architectural smells, anti-patterns, bugs, vulnerabilities, and CWEs. The result is a confusing landscape where "smell" has become a catch-all label for anything that might be wrong with code, losing the precision and utility of the original concept.

This document examines the original definition, the proliferation problem, the confusion with related concepts, and the need for better taxonomies.

## The Original Definition: Beck and Fowler (1999)

### Origin

The term "code smell" was coined by **Kent Beck** while helping Martin Fowler with the ["Refactoring: Improving the Design of Existing Code"][refactoring-book] book (1999). Chapter 3, "Bad Smells in Code," was co-authored by Beck and Fowler.

### Fowler's Definition (2006)

> "A code smell is a **surface indication** that usually corresponds to a **deeper problem** in the system."

This definition contains two critical subtleties that are often lost:

1. **Smells are indicators, not problems themselves**: "Smells aren't inherently bad on their own — they are often an indicator of a problem rather than the problem themselves."

2. **Smells don't always indicate a problem**: "Some long methods are just fine. You have to look deeper to see if there is an underlying problem there."

As Ward Cunningham (another original contributor) put it: "A smell is a **suggestion** that something may be wrong, not **evidence** that there is already a problem."

### The Original Catalog: 22 Smells

Chapter 3 of Fowler's "Refactoring" (1999) listed exactly **22 bad smells**:

**Within-Class Smells:**
1. Duplicated Code
2. Long Method
3. Large Class
4. Long Parameter List
5. Data Clumps
6. Primitive Obsession
7. Switch Statements
8. Lazy Class
9. Speculative Generality
10. Temporary Field
11. Comments (as deodorant)

**Between-Class Smells:**
12. Divergent Change
13. Shotgun Surgery
14. Feature Envy
15. Message Chains
16. Middle Man
17. Inappropriate Intimacy
18. Alternative Classes with Different Interfaces
19. Incomplete Library Class
20. Data Class
21. Refused Bequest
22. Parallel Inheritance Hierarchies

These 22 smells were:
- **Focused on object-oriented design**: They addressed structural issues in class and method organization
- **Mapped to specific refactorings**: Each smell had corresponding refactorings that could address it
- **Heuristic, not prescriptive**: They were "sniffs" — quick-to-spot indicators worth investigating
- **Distinct from bugs**: "Code smells are usually not bugs; they are not technically incorrect and do not prevent the program from functioning"

## The Proliferation Problem

### From 22 to 56+ to Hundreds

Since 1999, the number of named "code smells" has proliferated dramatically:

| Source | Year | Number of Smells |
|---|---|---|
| Fowler (Refactoring, 1st ed.) | 1999 | 22 |
| Fowler (Refactoring, 2nd ed.) | 2018 | 22 (updated names) |
| Mäntylä et al. | 2006 | ~30 |
| Wake (Refactoring Workbook) | 2004 | 22 categories |
| Jerzyk & Madeyski (comprehensive catalog) | 2023 | **56** (15 new proposals) |
| Various sources combined | — | **22 distinct "smell hierarchies"** |

Jerzyk and Madeyski (2023) identified not just 56 individual smells, but **22 different types of "Bad Smell" hierarchies**, including:
1. Code Smells
2. Design Smells
3. Architectural Smells
4. UML Smells
5. Code Review Smells
6. Community Smells
7. Configuration Smells
8. Environment Smells
9. Test Smells
10. API Smells
...and more.

McSee's catalogue lists 321 items labelled as code smells ([Code Smells catalogue][mcsee-code-smells]). The collection goes well beyond the classic Fowler smells and includes many modern, language-specific observations worth considering. Alongside recognisable design indicators such as Feature Envy or God Objects, the list also incorporates style preferences, bug-like issues, and process concerns—a mixture that raises questions about the categorisation of some entries as "smells."

### The Loss of Discriminating Power

When everything is a "smell," the term loses its utility:

| Original (Fowler, 1999) | Current Usage |
|---|---|
| ~22 specific OO design indicators | 56+ smells across 22 hierarchies |
| Surface indication of deeper problem | Any code issue, regardless of severity |
| Heuristic, worth investigating | Automated tool flag, often dismissed |
| Distinct from bugs and vulnerabilities | Conflated with bugs, security issues, code style |
| Mapped to specific refactorings | Generic "fix this" advice |
| Quick to spot ("sniffable") | Requires complex static analysis |

## The Confusion Matrix: Smells vs. Anti-Patterns vs. Bugs vs. Vulnerabilities

### Code Smells vs. Anti-Patterns

These two concepts are frequently used interchangeably, but they have distinct definitions. The most fundamental difference is the **context**: anti-patterns belong to the formal 'Pattern universe' of describing recurring solutions with negative consequences, while code smells are simply informal hints of a potential problem.

| Aspect | Code Smell | Anti-Pattern |
|---|---|---|
| **Nature** | Surface indication (symptom) | Commonly occurring but bad solution (pattern) |
| **Certainty** | May or may not be a problem | Known to produce negative consequences |
| **Formality** | Informal, heuristic | Semi-formal, structured description |
| **Scope** | Code-level (primarily) | Broader: code, design, process, organization |
| **Origin** | Beck/Fowler, 1990s | Brown et al. (AntiPatterns book, 1998) |
| **Example** | "Long Method" — might be fine | "God Class/Blob" — known to be harmful |

As one researcher put it: "A code smell is a **hint**. It may or may not be a problem. Anti-patterns tell you if you follow XYZ, it is **certain** that you are approaching disaster."

Yet in practice, the terms are used interchangeably. SonarQube calls everything "Code Smells." Research papers use "Code Smell" and "Anti-Pattern" as synonyms. Blog posts mix them freely.

### Code Smells vs. Bugs

| Aspect | Code Smell | Bug |
|---|---|---|
| **Functionality** | Code works correctly | Code produces incorrect results |
| **Severity** | Maintainability concern | Functional defect |
| **Urgency** | Address when convenient | Fix immediately |
| **Detection** | Static analysis, code review | Testing, user reports |

**Fowler was clear:** "Code smells are usually not bugs; they are not technically incorrect and do not prevent the program from functioning."

Yet tools like SonarQube present bugs, vulnerabilities, and code smells in the same dashboard, often with similar severity ratings, blurring the distinction.

### Code Smells vs. Vulnerabilities vs. CWEs

| Aspect | Code Smell | Vulnerability | CWE |
|---|---|---|---|
| **Domain** | Design/maintainability | Security | Security (standardized) |
| **Impact** | Harder to maintain | Exploitable attack surface | Cataloged weakness |
| **Example** | Long method | SQL injection | CWE-89 (SQL Injection) |
| **Standard** | None | CVSS scoring | MITRE CWE dictionary |

The CWE (Common Weakness Enumeration) dictionary from MITRE contains **990+ categorized weaknesses**. Some overlap with code smells (e.g., complex code is harder to audit for security), but they are fundamentally different concerns. Conflating them leads to:
- Security issues being treated as style preferences
- Style preferences being treated as security risks
- Loss of appropriate prioritization

### Code Smells vs. Design Smells vs. Architectural Smells

The "smell" suffix has been applied at multiple levels of abstraction:

| Level | Scope | Example |
|---|---|---|
| **Code Smell** | Within/between classes | Long Method, Feature Envy |
| **Design Smell** | Design patterns, OO principles | God Class, Dead Inheritance |
| **Architectural Smell** | System architecture | Cyclomatic Complexity at module level, scattered dependencies |
| **Process Smell** | Development process | Merge hell, deployment fear |
| **Requirement Smell** | Requirements | Ambiguous acceptance criteria |

These levels are related but distinct. A code smell (long method) may contribute to a design smell (god class), which may contribute to an architectural smell (monolithic module). But treating them all as "smells" obscures the different scales and different remedies required.

## The Taxonomy Problem

### Competing Taxonomies

No single taxonomy for code smells has achieved consensus. The most common is **Mäntylä's taxonomy** (2006), which categorizes smells into seven groups:

1. **Bloaters** — Code that has grown too large (Long Method, Large Class, Long Parameter List, Data Clumps, Feature Envy, Message Chains, Lazy Class)
2. **Object-Orientation Abusers** — Misuse of OO principles (Alternative Classes with Different Interfaces, Refused Bequest, Switch Statements, Temporary Field, Inappropriate Intimacy)
3. **Change Preventers** — Changes ripple across code (Divergent Change, Shotgun Surgery, Parallel Inheritance Hierarchies, Duplicated Code, Dead Code, Comments)
4. **Dispensables** — Unnecessary code (Data Class, Lazy Class, Speculative Generality)
5. **Couplers** — Excessive dependencies (Feature Envy, Inappropriate Intimacy, Message Chains)
6. **Generalizers** — Overly general abstractions (Speculative Generality, Incomplete Library Class)
7. **Others** — Doesn't fit elsewhere

**Problems with this taxonomy:**
- Smells appear in multiple categories (Feature Envy is both Bloater and Coupler)
- Categories overlap significantly
- New smells don't fit cleanly
- No agreement on boundaries

Jerzyk and Madeyski (2023) concluded: "Taxonomies are inconsistent, and this lack of standardization may lead to the omission of some data, cause misclassification, and result in non-reproducible results."

### The False Positive Problem

Fontana, Dietrich, Walter, Yamashita, and Zanoni (SANER 2016) studied "Antipattern and Code Smell False Positives" and found that automated detection tools produce significant numbers of false positives — cases where a "smell" is detected but no actual problem exists.

This is inherent to the nature of smells: they are **heuristics**, not rules. A long method might be perfectly fine (Fowler's own example). A switch statement might be the clearest solution. Treating smells as violations to be eliminated, rather than indicators to be investigated, produces false positives and developer frustration.

## The Tool-Driven Conflation

Modern quality tools (SonarQube, CodeClimate, Codacy, etc.) have further blurred the distinctions:

### SonarQube's Three Categories

SonarQube classifies issues into three types:
1. **Bugs** — "Something wrong in the code. If this has not broken yet, it will."
2. **Vulnerabilities** — Security issues
3. **Code Smells** — "Maintainability-related issue"

**Problems:**
- The boundary between "Bug" and "Code Smell" is arbitrary (is a complex boolean expression a bug or a smell?)
- Severity ratings mix fundamentally different concerns (a "Major" code smell gets the same visual treatment as a "Major" bug)
- "Code Smell" becomes a catch-all for anything that isn't a bug or vulnerability
- Quality Gates treat smells, bugs, and vulnerabilities as comparable metrics

### The Metricization of Smells

When smells become metrics (e.g., "zero code smells" as a quality gate), the heuristic nature of smells is lost:
- Smells become violations to eliminate, not indicators to investigate
- Developers fix symptoms without addressing root causes
- The "sniff and investigate" process is replaced by "flag and fix"
- Context is lost: a long method in a simple algorithm is not the same as a long method in complex business logic

## Toward a Better Taxonomy: "Problems" as the Umbrella Term

The term **"problems"** serves as a clearer umbrella. A better taxonomy would distinguish:

### Proposed Hierarchy

```
Software Problems
├── Functional Defects (Bugs)
│   ├── Logic Errors
│   ├── Edge Case Failures
│   └── Incorrect Output
│
├── Security Issues (Vulnerabilities)
│   ├── CWE-Catalogued Weaknesses
│   ├── Injection Points
│   └── Authentication/Authorization Flaws
│
├── Design Concerns (Smells)
│   ├── Code-Level Smells (Fowler's 22)
│   │   ├── Within-Class Smells
│   │   └── Between-Class Smells
│   ├── Design-Level Smells
│   │   ├── Pattern Misuse
│   │   └── Structural Issues
│   └── Architectural Smells
│       ├── Module-Level Issues
│       └── Dependency Problems
│
├── Anti-Patterns
│   ├── Code Anti-Patterns (God Class, etc.)
│   ├── Design Anti-Patterns (Golden Hammer, etc.)
│   └── Process Anti-Patterns (Analysis Paralysis, etc.)
│
├── Style & Convention Issues
│   ├── Naming Conventions
│   ├── Formatting
│   └── Language Idioms
│
└── Process & Organizational Issues
    ├── Technical Debt
    ├── Knowledge Silos
    └── Deployment Friction
```

### Key Principles

1. **Smells are indicators, not problems**: A smell suggests investigation; it is not itself a defect.

2. **Not every problem is a smell**: Bugs, vulnerabilities, and style violations are not smells.

3. **Not every smell is a problem**: Some long methods are fine. Some switch statements are the clearest solution.

4. **Different categories require different remedies**: A bug needs fixing. A smell needs investigation. An anti-pattern needs replacement. A style issue needs convention enforcement.

5. **Tools should distinguish categories**: Mixing bugs, vulnerabilities, and smells in the same dashboard with the same severity ratings is misleading.

6. **Taxonomies should be hierarchical and non-overlapping**: The current proliferation of overlapping, inconsistent taxonomies hampers research and practice.

## Evidence from Research

### Jerzyk & Madeyski (2023) — "Code Smells: A Comprehensive Online Catalog and Taxonomy"

**Finding:** 56 code smells identified across literature, 22 different "smell hierarchies," no consensus on taxonomy.

> "There is no delimitation of what a Bad Smell is. Quite vague distinction between the Bad Smell concepts and Antipatterns."

> "Taxonomies are inconsistent, and this lack of standardization may lead to the omission of some data, cause misclassification, and result in non-reproducible results."

### Fontana et al. (2016) — "Antipattern and Code Smell False Positives"

**Venue:** SANER 2016

**Finding:** Significant false positive rates in automated smell detection, because smells are heuristics, not rules. Context matters.

### Palomba et al. (2014) — "Do they really smell bad? A study on developers' perception of bad code smells"

**Venue:** ICSME 2014

**Finding:** Developers' perception of smells varies significantly. What one developer considers a smell, another considers acceptable. Smells are subjective, not objective.

### Mäntylä, Smolkaj, & Toivonen (2006) — "Subjective evaluation of software evolvability using code smells"

**Finding:** Code smells correlate with developer-perceived evolvability problems, but the correlation is imperfect. Not all smells are equally predictive of real problems.

## The Linguistic Phenomenon: Suffix Proliferation

The "-smell" suffix has become a productive morpheme in software engineering jargon, applied to almost any domain:

- Code smells
- Design smells
- Architectural smells
- Test smells
- API smells
- Requirement smells
- Process smells
- Configuration smells
- Environment smells
- UML smells
- Community smells
- Documentation smells
- Database smells
- Microservice smells

This is analogous to how "-pattern" became a productive suffix (see [`patterns.md`][patterns-link]), but with an additional problem: "smell" implies something negative, so the suffix carries a judgment that may not be warranted.

## Implications

1. **Communication problems**: When a developer says "this code has smells," different people may mean bugs, design issues, style violations, or security problems.

2. **Tool design problems**: Quality tools that mix categories produce misleading dashboards and inappropriate quality gates.

3. **Research problems**: Inconsistent taxonomies make it impossible to compare studies or reproduce results.

4. **Educational problems**: Teaching "smells" as a flat list of violations misses the heuristic, investigative nature of the original concept.

5. **Prioritization problems**: When everything is a "smell," nothing is urgent. Real bugs and vulnerabilities get lost in the noise.

6. **False confidence**: Eliminating all "smells" from a dashboard does not mean the code is bug-free, secure, or well-designed.

## Conclusion

The term "code smell" has suffered a triple malapropism:

1. **Proliferation**: From 22 specific OO design indicators to 56+ smells across 22 hierarchies, the term has expanded to cover almost any code issue.

2. **Conflation**: Smells are routinely confused with bugs, vulnerabilities, anti-patterns, style issues, and process problems — categories that have different natures, severities, and remedies.

3. **Metricization**: The heuristic, investigative nature of smells has been replaced by automated flagging and elimination, losing the context-dependent judgment that makes smells useful.

Fowler's original insight was valuable: "A code smell is a surface indication that usually corresponds to a deeper problem." The key words are "surface indication" and "usually" — smells are hints worth investigating, not violations to be eliminated.

A better approach would use **"problems"** as the umbrella term, with clear subcategories (bugs, vulnerabilities, smells, anti-patterns, style issues) that are distinguished by their nature, severity, and appropriate remedy. Smells would occupy their proper niche: heuristic indicators of potential design problems, distinct from functional defects and security vulnerabilities, requiring human judgment rather than automated elimination.

## References

1. Fowler, M., & Beck, K. (1999). Chapter 3: Bad Smells in Code. In *Refactoring: Improving the Design of Existing Code*. Addison-Wesley.

2. Fowler, M. (2006). "CodeSmell." [https://martinfowler.com/bliki/CodeSmell.html][fowler-codesmell-bliki]

3. Cunningham, W. (1990s). Original definition of "smell" on WardsWiki.

4. Jerzyk, P., & Madeyski, Ł. (2023). "Code Smells: A Comprehensive Online Catalog and Taxonomy." *E-informatyka*, 18(2).

5. Fontana, F.A., Dietrich, J., Walter, B., Yamashita, A., & Zanoni, M. (2016). "Antipattern and Code Smell False Positives: Preliminary Conceptualization and Classification." *SANER 2016*, 609-613.

6. Palomba, F., Bavota, G., Di Penta, M., Oliveto, R., & De Lucia, A. (2014). "Do they really smell bad? A study on developers' perception of bad code smells." *ICSME 2014*.

7. Mäntylä, M.V., Smolcak, T., & Toivonen, T. (2006). "Subjective evaluation of software evolvability using code smells: an empirical study." *Empirical Software Engineering*, 11(4), 423-444.

8. Brown, W., Wilson, R., & Mullaney, J. (1998). *AntiPatterns: Refactoring Software, Architectures, and Projects in Crisis*. Wiley.

9. Wake, W. (2004). *Refactoring Workbook: Practical Java Solutions*. Addison-Wesley.

10. SonarSource. (2025). "Understanding Code Smells." [https://www.sonarsource.com/resources/library/code-smells/][sonarsource-code-smells]

11. MITRE. (2024). "Common Weakness Enumeration (CWE)." [https://cwe.mitre.org/][mitre-cwe]

12. Refactoring.Guru. "Code Smells." [https://refactoring.guru/refactoring/smells][refactoring-guru-smells]

13. Koeing, D. (2006). "Code Smells." [https://blog.codinghorror.com/code-smells/][codinghorror-code-smells]

14. Ratnaparkhi, A. (2021). "Differences between Code Smells and Anti-patterns." [https://alokratnaparkhi8.medium.com][alokratnaparkhi-code-smells]

15. Wikipedia. "Code smell." [https://en.wikipedia.org/wiki/Code_smell][wikipedia-code-smell]

16. Luzkan. "Code Smells Catalog." [https://luzkan.github.io/smells/][luzkan-smells-catalog]

17. Contieri, M. (mcsee). "Code Smells." *Software Design Articles*. [https://github.com/mcsee/Software-Design-Articles/tree/main/Articles/Code%20Smells][mcsee-code-smells]

<!-- Link definitions -->

[refactoring-book]: https://martinfowler.com/books/refactoring.html
[patterns-link]: patterns.md
[fowler-codesmell-bliki]: https://martinfowler.com/bliki/CodeSmell.html
[sonarsource-code-smells]: https://www.sonarsource.com/resources/library/code-smells/
[mitre-cwe]: https://cwe.mitre.org/
[refactoring-guru-smells]: https://refactoring.guru/refactoring/smells
[codinghorror-code-smells]: https://blog.codinghorror.com/code-smells/
[alokratnaparkhi-code-smells]: https://alokratnaparkhi8.medium.com
[wikipedia-code-smell]: https://en.wikipedia.org/wiki/Code_smell
[luzkan-smells-catalog]: https://luzkan.github.io/smells/
[mcsee-code-smells]: https://github.com/mcsee/Software-Design-Articles/tree/main/Articles/Code%20Smells
