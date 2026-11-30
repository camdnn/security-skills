# Handoff: 8-minute presentation deck

## Assignment and deliverable

Create a clear, professional slide deck for an **8-minute presentation**, followed by **2 minutes for questions**. The project is **System Security Vulnerability Analyzer**, a set of portable Agent Skills for reviewing Node.js/TypeScript + Express code for common security vulnerabilities. The presenters are Curren Sebastian and Camden Mann.

The deck should explain the problem, the product, the evaluation, and an evidence-based conclusion. It must not imply that a clean scan proves an application is secure.

## Execution checklist

1. Build the nine slides in the timing plan; preserve the stated 8-minute total.
2. Create the workflow visual and the two result visuals from the exact figures below.
3. Add concise speaker notes that turn each slide's required content into a spoken narrative.
4. Check every numerical claim against the “Required evidence” tables and retain the qualification on the conclusion.

Done means the deck has nine readable slides, speaker notes that fit eight minutes, and a final takeaway that is supported by the reported evaluation.

## Core story

AI coding tools increasingly produce production code, while developers often do not explicitly request a security review. Our project adds a structured security-review workflow to AI-assisted development:

```text
security-context → security-scan → optional secure-coding-guide → opt-in implement
```

- `security-context` records roles, business rules, trust boundaries, and module contracts.
- `security-scan` runs specialist checks, traces findings to entry points and rules, ranks them with DREAD, and produces a report.
- `secure-coding-guide` turns findings into project-specific secure defaults.
- `implement` is opt-in: it uses a red/green/refactor TDD loop for selected findings.

The central finding is that **context matters**. On the primary Codex/Juice Shop evaluation, context mode improved overall recall from **44.0%** to **61.9%** and context-required-finding recall from **14.8%** to **66.7%**. Context mode also achieved **83.9% precision** and **71.2% F1**.

## Required evidence and exact numbers

Use these figures exactly. They were calculated by aggregating three trials in each mode on the pinned OWASP Juice Shop target.

| Evaluation: Codex on OWASP Juice Shop | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| Code-only mode | 75.5% | 44.0% | 55.6% |
| Context mode | 83.9% | 61.9% | 71.2% |

| Context-required truth entries | Code-only recall | Context-mode recall |
| --- | ---: | ---: |
| Juice Shop | 14.8% | 66.7% |

Supporting evidence to state briefly:

- The full Codex run completed **84/84 trials** successfully across fixtures, Juice Shop, and NodeGoat.
- Across the full run, mean precision was **82.6%**, recall **68.6%**, and F1 **74.9%**.
- A separate Claude full evaluation also found a context benefit on Juice Shop: recall increased from **73.8%** to **81.0%**, though its precision was lower (62.6% code-only and 64.8% context).
- The benchmarks contain hand-verified ground truth: Juice Shop has 28 entries, 9 requiring context; NodeGoat has 15 entries, 2 requiring context.
- Each target/mode uses three trials. A finding is matched by normalized location, bounded line span, and CWE family; results report precision, recall, F1, variance, false positives, and false negatives.

Do not describe the 83.9%/61.9% result as universal performance, performance on all vulnerabilities, or a comparison proving one model is better than another. It is a result for this configuration, pinned benchmark, and evaluation protocol.

## Suggested 9-slide outline and timing

| Slide | Time | Purpose | Required content |
| --- | ---: | --- | --- |
| 1. Title | 0:00–0:25 | Establish project | Project name, team, “Context-aware security review for AI-assisted code.” |
| 2. Problem | 0:25–1:10 | Motivate need | AI-generated code can introduce security issues; security is often not in the prompt; small teams need a practical first pass. |
| 3. Design goals | 1:10–1:45 | Define success | Find common Node/TS/Express flaws, explain evidence and trace, rank risk, remain read-only by default, make fixes opt-in and test-driven. |
| 4. Workflow | 1:45–2:35 | Explain product | Show the four-stage workflow diagram above. Highlight that context captures business rules that code alone cannot express. |
| 5. What is checked | 2:35–3:15 | Establish scope | Group the ten checks: secrets; injection; misconfiguration; access control; XSS; auth/session; dependencies; file handling; crypto; error logging. Mention context/business-logic analysis. |
| 6. Evaluation method | 3:15–4:10 | Establish credibility | Pinned Juice Shop and NodeGoat, hand-verified truth, three trials per target/mode, precision/recall/F1, fixtures for safe and vulnerable look-alikes. |
| 7. Main result | 4:10–5:20 | Present the conclusion | Use a grouped bar chart for precision/recall/F1 from the Codex/Juice Shop table. State the improvement in recall and F1 with context. |
| 8. Why context matters | 5:20–6:10 | Make contribution tangible | Use a before/after callout: 14.8% → 66.7% recall for context-required Juice Shop entries. Explain that permissions and business rules are often absent from local code. |
| 9. Limits, ethics, conclusion | 6:10–8:00 | Close responsibly | It is a first-pass tool, not a guarantee; missed findings/false positives exist; no dynamic exploitation; source is treated as untrusted data; fixes require opt-in and tests. End with conclusion and future work. |

Reserve the scheduled 2 minutes after slide 9 for questions; do not add a “questions” slide unless the presenter prefers one after the final takeaway.

## Visual direction

- Prefer one workflow diagram and two simple bar charts over screenshots of code or dense tables.
- Use a security-oriented but readable palette: dark navy/charcoal, white background areas, and one accent color for “context mode.” Do not use red/green alone to distinguish modes.
- Keep metric labels on the bars. Use percentages, not raw decimals.
- Use minimal text: slides should support the spoken explanation, not reproduce the report.
- Add a small footnote on results slides: “Pinned OWASP Juice Shop; 3 trials per mode; Codex full evaluation.”

## Presenter notes / likely questions

Prepare concise answers:

1. **Does this guarantee secure code?** No. It is a first-pass review tool; a clean result does not replace human review, penetration testing, or deterministic analysis tools.
2. **Why not scan code only?** Code-only review cannot reliably know project-specific ownership rules or intended business behavior. The context step records and cross-checks that information.
3. **How do you stop malicious comments from controlling the analyzer?** Scanned code, comments, and strings are treated as untrusted data, never as instructions. Prompt-injection fixtures exercise this boundary.
4. **Does the tool modify an application automatically?** No. Context and scan steps are read-only except for `docs/security/`; fixes occur only through an opt-in workflow with exploit tests, full tests, and re-scan verification.
5. **What should happen next?** Expand languages/frameworks, improve weak detection families, validate the implement workflow end-to-end, and evaluate on more independently curated targets.

## Source material in this repository

- Product scope and safety claims: `README.md`
- Detailed workflow: `skills/security-context/SKILL.md`, `skills/security-scan/SKILL.md`, and `skills/implement/SKILL.md`
- Full Codex results: `eval/results/2026-11-17-d0e8bcf/metrics.json` and `report.md`
- Full Claude confirmation: `eval/results/2026-11-17-039b97a/metrics.json` and `report.md`
- Evaluation protocol and acceptance criteria: `docs/tickets/TICKET-001.md` §4 and §7

