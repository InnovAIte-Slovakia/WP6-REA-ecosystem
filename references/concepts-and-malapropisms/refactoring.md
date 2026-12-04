# Refactoring Malapropism: The Gap Between Strict Definition and Common Usage

## Overview

The term **"refactoring"** suffers from what can be described as a *malapropism*: a specific technical term that has been adopted so widely in practice that its original precise meaning is lost. This document collects evidence from both academic research and industry commentary supporting the claim that "refactoring" is commonly misused to describe a broad spectrum of code changes, only a subset of which qualify as refactoring in the strict sense.

## The Strict Definition

According to Martin Fowler ([Fowler et al., 1999][fowler-refactoring-book]):

> **Refactoring (noun):** a change made to the internal structure of software to make it **easier to understand and cheaper to modify** **without changing its observable behavior**.

> **Refactoring (verb):** a controlled technique for changing the internal structure of software, applying **small behavior-preserving transformations**, each too small to be worth doing, but whose **cumulative effect** is significant. The process is always supported by tests to ensure behavior is not altered.

Key characteristics:
- **Behavior-preserving**: the external/observable behavior must not change
- **Small, incremental steps**: each individual transformation is "too small to be worth doing" alone, but they compose into significant improvements
- **Specific catalog of techniques**: well-defined transformations (Extract Method, Rename Variable, etc.)
- **Always deployable**: at any point during refactoring, the code should be in a working state

Fowler himself distinguishes this from the broader concept of **restructuring**:

> **Restructuring:** any rearrangement of parts of a whole. A very general term that doesn't imply any particular way of doing the restructuring. ([Fowler, 2004][fowler-refactoring-malapropism])

## The Common (Incorrect) Usage

In practice, "refactoring" is used as a catch-all term for:

| Strict (Fowler) Definition | Common Industry Usage |
|---|---|
| Behavior-preserving transformation | Any code improvement/cleanup |
| Small, incremental steps | Can include large rewrites |
| Observable behavior unchanged | Often combined with bug fixes, features |
| Specific catalog of techniques | Catch-all term for "making code better" |
| Noun: a specific change | Verb: "let me refactor this" (anything) |

## Evidence from the Originator

### Martin Fowler — "Refactoring Malapropism" (2004)

Fowler dedicated an entire page to this problem on his bliki:

> "However the term 'refactoring' is often used when it's not appropriate. If somebody talks about a system being broken for a couple of days while they are refactoring, you can be pretty sure they are not refactoring. If someone talks about refactoring a document, then that's not refactoring. Both of these are restructuring."

> "I realize I may be fighting a losing game here, but I do want to preserve the precision of the DefinitionOfRefactoring. There may be other good techniques for restructuring, but they are different. I'd like us to be clear about what we mean when we use this word."

**Source:** [Refactoring Malapropism][fowler-refactoring-malapropism]

## Evidence from Academic Research

### 1. Kim, Zimmermann, Nagappan (2012) — "A field study of refactoring challenges and benefits"

**Venue:** FSE 2012 (ACM SIGSOFT 20th International Symposium on the Foundations of Software Engineering)

**Method:** Survey, semi-structured interviews, and quantitative analysis of version history data at Microsoft

**Key Finding:**
> "Our survey finds that the refactoring definition in practice is **not confined to a rigorous definition of semantics-preserving code transformations** and that developers perceive that refactoring involves substantial cost and risks."

This study provides direct empirical evidence that practitioners' understanding of "refactoring" diverges from the academic/formal definition.

### 2. Oliveira et al. (2019) — "Revisiting the refactoring mechanics"

**Venue:** Information and Software Technology, Volume 110, June 2019

**Method:** Survey with 107 developers of popular Java projects on GitHub, asking about the output of seven refactoring types applied to small programs

**Key Findings:**
- **71.02%** of developers base their understanding of refactoring mechanics on personal experience
- Only **7.48%** follow the refactoring mechanics presented in papers, books, and sites
- **75.70%** use IDEs to apply refactorings, but the IDE output differs from expectations >50% of the time
- No consensus in 5 out of 7 survey questions about what specific refactorings should produce

> "Developers and IDE developers use different mechanics for most refactoring types considered in our survey, and this may impact developers' communication."

> "Since most developers expect the refactoring output based on their experience, there is no consensus in five out of seven questions in our survey. This scenario may be even worse when considering coarse-grained refactorings applied to larger Java programs."

### 3. AlOmar et al. (2021) — "How we refactor and how we document it?"

**Venue:** Expert Systems with Applications, Volume 167, April 2021

**Method:** Mining and automatically classifying 111,884 commits containing refactoring activities, extracted from 800 open source Java projects

**Key Findings:**
> "Refactoring is solicited for a wide variety of reasons, going beyond its traditional definition."

> "Fixing code smells is **not the main driver** for developers to refactoring their code bases. Refactoring is solicited for a wide variety of reasons, going beyond its traditional definition."

> "This classification **challenges the original definition** of refactoring, being exclusive to improving software design and fixing code smells."

The study classified refactoring commits into categories that include Bug Fix and Functional changes — categories that, by the strict definition, would **not** be refactoring at all.

### 4. Murphy-Hill, Parnin, Black (2012) — "How We Refactor, and How We Know It"

**Venue:** IEEE Transactions on Software Engineering, Vol. 38, No. 1

**Key Finding:** Developers often cannot articulate how they know their refactoring was correct, and many apply changes that go beyond behavior-preserving transformations while still calling them "refactoring."

### 5. Vakilian et al. (2012) — "Use, disuse, and misuse of automated refactorings"

**Venue:** ICSE 2012 (34th International Conference on Software Engineering)

**Key Finding:** The title itself uses the word "misuse" — documenting how developers interact with refactoring tools in ways that diverge from the intended mechanics.

## Evidence from Industry Commentary

### Raimund Krämer (2025) — "Refactoring (Mis)understood"

> "Is a certain use of the term correct or not? Who is the definitive authority on refactoring? ... Martin Fowler, author of the 1999 book Refactoring: Improving the Design of Existing Code, may be as close as it gets to a definitive source."

> "Rewriting, reworking, and re-architecting code is collectively known as **restructuring**. But [refactoring] is a subset of that activity that has become [commonly confused with the whole]."

**Source:** [Refactoring (Mis)understood][kraemer-refactoring-misunderstood]

### Erik Dietrich (2015) — "Refactoring is a Development Technique, Not a Project"

> "One of the more puzzling misconceptions that I hear pertains to the topic of refactoring. I consult on a lot of legacy rescue efforts that will need to involve refactoring, and people in and around those efforts tend to think of 'refactor' as 'massive cleanup effort.' I suspect this is one of those conflations that happens subconsciously."

> "If you actually asked some of these folks whether 'refactor' and 'massive cleanup effort' were synonyms, they would say no, but they never conceive of the terms in any other way during their day to day activities."

**Source:** [Refactoring is a Development Technique, Not a Project][dietrich-refactoring-technique]

### Nicolas Carlo — "The key points of Refactoring"

> "'Refactoring' is an abused word. Many developers would say 'refactor' when they mean 'rewritten' a piece of code. It's quite vague."

> "Therefore, if you change the behavior of the code, you are not refactoring. Refactoring preserves bugs too. If you fix a bug, you are not refactoring."

**Source:** [The key points of Refactoring][carlo-key-points-refactoring]

## The Linguistic Phenomenon: Semantic Broadening

What is happening with "refactoring" is a classic case of **semantic broadening** (also called *generalization*): a word that originally had a narrow, specific meaning gradually acquires a wider, less precise meaning through common usage.

This is analogous to:
- "Nice" originally meant "foolish" (Middle English), now means "pleasant"
- "Awful" originally meant "full of awe", now means "very bad"
- "Decimate" originally meant "kill one in ten", now means "destroy a large portion"

In software engineering, "refactoring" has broadened from:
- **Original:** a specific, behavior-preserving, small-grained code transformation
- **Current common usage:** any kind of code improvement, cleanup, or restructuring

## Implications

1. **Communication problems:** When developers say "refactoring," different people may mean different things, leading to misaligned expectations.

2. **Tool design challenges:** IDE refactoring tools implement specific mechanics, but developers expect different outputs based on personal experience (Oliveira et al., 2019).

3. **Research measurement issues:** Empirical studies that rely on detecting "refactoring" in version control may capture changes that are not refactoring in the strict sense.

4. **Educational gap:** New developers learn the term through osmosis rather than formal definition, inheriting the broadened usage.

## Conclusion

The claim that "refactoring" is misused in common practice to describe a wide range of code changes — far beyond what Fowler and the academic literature define as refactoring — is strongly supported by:

1. **The originator himself** (Fowler's "Refactoring Malapropism" page)
2. **Multiple empirical studies** showing divergence between formal definition and practice
3. **Industry commentators** who observe the same phenomenon
4. **Linguistic analysis** consistent with semantic broadening

The precise, technical meaning of "refactoring" as a behavior-preserving, small-grained transformation is well-defined in the literature. However, in common usage, the term has broadened to encompass virtually any code improvement activity, making it important to clarify what is meant when the word is used.

## References

1. Fowler, M. (2004). "Refactoring Malapropism." [fowler-refactoring-malapropism]

2. Fowler, M., Beck, K., Brant, J., Opdyke, W., & Roberts, D. (1999). *Refactoring: Improving the Design of Existing Code*. Addison-Wesley. [fowler-refactoring-book]

3. Kim, M., Zimmermann, T., & Nagappan, N. (2012). "A field study of refactoring challenges and benefits." *Proceedings of the ACM SIGSOFT 20th International Symposium on the Foundations of Software Engineering (FSE 2012)*.

4. Oliveira, J., Gheyi, R., Mongiovì, M., Soares, G., Ribeiro, M., & Garcia, A. (2019). "Revisiting the refactoring mechanics." *Information and Software Technology*, 110, 136-138.

5. AlOmar, E.A., Peruma, A., Mkaouer, M.W., Newman, C., Ouni, A., & Kessentini, M. (2021). "How we refactor and how we document it? On the use of supervised machine learning algorithms to classify refactoring documentation." *Expert Systems with Applications*, 167, 114176.

6. Murphy-Hill, E., Parnin, C., & Black, A.P. (2012). "How We Refactor, and How We Know It." *IEEE Transactions on Software Engineering*, 38(1), 5-18.

7. Vakilian, M., Chen, N., Negara, S., Rajkumar, B.A., Bailey, B.P., & Johnson, R.E. (2012). "Use, disuse, and misuse of automated refactorings." *Proceedings of the 34th International Conference on Software Engineering (ICSE 2012)*, 233-243.

8. Krämer, R. (2025). "Refactoring (Mis)understood." [kraemer-refactoring-misunderstood]

9. Dietrich, E. (2015). "Refactoring is a Development Technique, Not a Project." [dietrich-refactoring-technique]

10. Carlo, N. "The key points of Refactoring." [carlo-key-points-refactoring]

<!-- Link definitions -->

[fowler-refactoring-book]: https://martinfowler.com/books/refactoring.html
[fowler-refactoring-malapropism]: https://martinfowler.com/bliki/RefactoringMalapropism.html
[kraemer-refactoring-misunderstood]: https://raimund-kraemer.dev/refactoring-misunderstood/
[dietrich-refactoring-technique]: https://daedtech.com/refactoring-development-technique-not-project/
[carlo-key-points-refactoring]: https://understandlegacycode.com/blog/key-points-of-refactoring/
