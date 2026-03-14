# Skill Cookbook

The Skill Cookbook contains annotated examples of common skill implementations showing how to define structural prompts inside `SKILL.md`.

## 1. Research & Analysis
Good for agents scraping broad sets of information and synthesizing.

```markdown
---
name: multi-source-research
description: "Multi-step web research with source verification."
tags: ["research", "web"]
---

## Instructions
When conducting research on [SUBJECT], follow these steps:
1. **Extraction**: Use web search tools on the primary URL, and then branch out to 3 secondary resources.
2. **Analysis**: Extract out distinct facts ignoring opinionated text. Track each distinct data-point alongside the URL origin it came from.
3. **Synthesis**: Check your intermediate notes. Are there contradictory facts from your 4 sources? If yes, explicitly document the discrepancies in your output summary.
```


## 2. Issue Triage
Good for sorting incoming requests, emails, or bug reports based on clear rule heuristics.

```markdown
---
name: issue-triage-sorter
description: "Evaluates incoming issues and correctly labels them for escalation."
---

## Instructions
When supplied an unstructured incoming ticket, bucket it based on the following classification matrix:
- `P1`: Prevents core login functions or causes data deletions.
- `P2`: Impacts primary workflows but a viable workaround exists.
- `P3`: Cosmetic or non-urgent bugs.

Before assigning a tag, check your `working_notes` explicitly to make sure you have mapped the symptoms completely. If an issue is ambiguously between P2 and P1, always err on the side of P1.
```

## 3. Review & Feedback (Code Review)
Good for applying static boundaries to free-text or syntax reviews.

```markdown
---
name: strict-python-review
description: "Provides python code reviews focusing on typing and performance."
---

## Instructions
1. First, check that every function signature includes full static Type Hinting. 
2. Second, verify there is an accompanying docstring mapping parameters and return values.
3. Third, if there are any deeply nested iterative loops (O(n^2)), flag them explicitly as performance concerns.

Output your review as a markdown checklist mapping directly to the file strings.
```


## 4. Sales & Outreach
Good for generating programmatic drafts.

```markdown
---
name: cold-outreach-drafting
description: "Drafts hyper-personalized emails under 100 words"
---

## Instructions
Review the generated context around the user and draft an introductory sales email meeting the following rules:
- **Length Constraint**: The email MUST be strictly under 100 words. Count your words.
- **Subject**: Generate a short uncapitalized subject line.
- **CTA**: Finish the email with a single soft Call To Action asking for a thought, never for direct time on a calendar.
```
