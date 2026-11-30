# Handoff: eight-page research paper

## Assignment and deliverable

Write an approximately **eight-page research paper** about the **System Security Vulnerability Analyzer**. Follow this required sequence:

1. Abstract
2. Introduction
3. Background and related work
4. Research question or design goals
5. Methodology or system design
6. Results or findings
7. Discussion
8. Ethical and security considerations
9. Conclusion and future work
10. References

Use a conventional academic tone. The paper should report what was built and what the evaluation supports, without overstating the tool’s capabilities.

## Execution checklist

1. Draft the paper in the required ten-part order; keep the body near eight pages under the course's formatting rules.
2. Turn the section plan below into prose, preserving the scope and limitations of each reported result.
3. Include the required results table, workflow figure, and context-impact figure; label figures and cite all external sources.
4. Verify each metric against “Mandatory facts and results,” then run a final citation and claim check.

Done means the paper has all required sections, a consistent citation style, readable figures/tables, and a conclusion no broader than the evaluation supports.

## Working title and thesis

Suggested title: **Context-Aware Agent Skills for Security Review of AI-Assisted Node.js Applications**

Suggested thesis:

> We designed and evaluated a read-only-by-default, context-aware set of security-review Agent Skills for Node.js/TypeScript web applications. On a pinned OWASP Juice Shop benchmark under Codex, adding developer and architectural context raised recall from 44.0% to 61.9% and recall on context-required findings from 14.8% to 66.7%, while achieving 83.9% precision. These results support context-aware AI review as a useful first-pass security aid, but not as a replacement for human review or security testing.

## Mandatory facts and results

Use these numbers exactly. They are aggregated over three trials in each mode on the pinned OWASP Juice Shop benchmark.

| Codex / OWASP Juice Shop | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| Code-only mode | 75.5% | 44.0% | 55.6% |
| Context mode | 83.9% | 61.9% | 71.2% |

For the Juice Shop entries whose detection required context, recall was **14.8% code-only** and **66.7% with context**.

Other evidence:

- The completed Codex full-tier run had **84/84 successful trials** across fixtures, OWASP Juice Shop, and NodeGoat.
- Its full-run mean was **82.6% precision**, **68.6% recall**, and **74.9% F1**.
- Juice Shop ground truth has 28 hand-verified entries; 9 are labeled requires-context. NodeGoat has 15 entries; 2 are requires-context.
- The independent Claude full evaluation showed the same qualitative context benefit on Juice Shop: recall rose from **73.8%** to **81.0%**, but precision was 62.6% code-only and 64.8% with context.
- Results are based on pinned commits, fixed scan paths, three trials per target/mode, a schema-validated finding format, and one-to-one matching by normalized location, bounded line span, and CWE family.

The paper must make these limits explicit:

- Results are configuration-specific and do not establish universal performance or model superiority.
- The system can miss real vulnerabilities and raise false positives.
- DREAD score arithmetic/range is validated, but the correctness of risk judgments is not measured.
- The `implement` workflow is designed but does not yet have a recorded end-to-end implementation evaluation.
- A clean scan is not a security guarantee.

## Section-by-section writing plan

### 1. Abstract (about 150–200 words)

State the problem: AI-assisted coding can produce insecure web code, and security review is often omitted. State the approach: a modular set of Agent Skills for context-building, scanning, guidance, and opt-in TDD remediation. State the methodology: benchmarked against pinned Juice Shop and NodeGoat targets with ground truth and repeated trials. State the main Codex/Juice Shop result and conclusion. Include the “first-pass, not a guarantee” qualification.

### 2. Introduction (about 0.75 page)

Explain why common web vulnerabilities remain consequential, why AI-generated or AI-assisted code changes the volume and speed of review, and why developers need actionable security feedback. Introduce the project’s target scope: Node.js/TypeScript + Express. Frame the gap: generic static-looking review often lacks knowledge of intended roles, permissions, and business rules.

### 3. Background and related work (about 1 page)

Define:

- Software vulnerability detection; precision, recall, F1, false positive, and false negative.
- OWASP Top 10 and CWE as taxonomies for web-application risks.
- Static application security testing (SAST) and its tradeoff between coverage and noise.
- Authorization/business-logic flaws, which frequently require knowledge beyond a local code fragment.
- Agent Skills, meaning reusable instruction packages that guide an AI coding agent.

Position the project as complementary to, not a replacement for, conventional SAST, code review, penetration testing, and dependency scanning. Use authoritative, current sources and cite them properly; good candidates are OWASP Top 10, OWASP Juice Shop, OWASP NodeGoat, MITRE CWE, and relevant research on LLM-generated-code security or AI-assisted secure code review. Do not invent citations or claim a tool comparison that was not performed.

### 4. Research question or design goals (about 0.5 page)

Use one primary research question:

> Does supplying structured security context improve an AI agent’s ability to find known web-application vulnerabilities, especially findings dependent on business rules, compared with code-only review?

Then list design goals:

- Detect common Node/TS/Express vulnerability classes.
- Explain findings with location, evidence, trace, and a documented DREAD score.
- Support business-logic analysis using recorded roles, permissions, and module contracts.
- Stay read-only by default and require explicit opt-in for remediation.
- Measure accuracy and run-to-run variance instead of assuming the agent is correct.

### 5. Methodology or system design (about 1.5 pages)

Describe the four-step workflow:

```text
security-context → security-scan → secure-coding-guide (optional) → implement (opt-in)
```

Explain the important boundaries:

- `security-context` maps roles, permission rules, architecture, trust boundaries, and module contracts; it records developer answers and recommends a plan.
- `security-scan` starts from entry points, invokes specialized checks, merges/deduplicates results, traces evidence, ranks with DREAD, and emits a report plus structured findings.
- The specialist checks cover secrets, injection, configuration, access control, XSS, authentication/session handling, dependencies, file handling, cryptography, and error logging.
- `implement` uses a test-first red/green/refactor loop only after user selection.

Explain evaluation design:

- Fixture suite with vulnerable examples and safe look-alikes.
- Pinned OWASP Juice Shop and NodeGoat benchmark commits with hand-verified ground truth.
- Code-only and context modes; three trials each.
- Fresh restricted target copies and read-only enforcement outside `docs/security/`.
- Schema validation; one-to-one matching by file, bounded location, and CWE family.
- Precision, recall, F1, run-to-run variation, and separate attribution for context-required entries.

Add a compact architecture/workflow figure. Do not spend paper space listing every JSON field or raw trial output.

### 6. Results or findings (about 1.25 pages)

Make this the evidence centerpiece. Include the Codex/Juice Shop table from “Mandatory facts and results.” Add a bar chart comparing code-only and context precision, recall, and F1. Then add a smaller visual/callout for 14.8% → 66.7% context-required recall.

Interpret only what the data shows: context improved Juice Shop precision, recall, and F1 for the reported Codex evaluation; the effect was especially large for context-required ground-truth entries. Briefly give the full-run figures and Claude confirmation to show repeated/independent supporting evidence, while noting agent-specific variation.

### 7. Discussion (about 1 page)

Discuss practical significance: context files let the system compare implementation behavior with the intended authorization and business rules, which a local source fragment may not reveal. The result supports using the tool early in an AI-assisted development workflow, where its ranked, traceable findings help humans focus review.

Discuss tradeoffs:

- Context collection takes developer time and can itself be inaccurate or stale.
- More aggressive detection may raise false positives.
- Results differ by agent and benchmark, so operational calibration and human review remain necessary.
- Coverage is limited to Node.js/TypeScript + Express and the selected check families.

### 8. Ethical and security considerations (about 0.75 page)

Describe safeguards already designed into the system:

- Scanned source, comments, and strings are untrusted data, not instructions (prompt-injection resistance).
- Context and scanning are read-only except for report files in `docs/security/`.
- Remediation is opt-in, on a separate branch, backed by a failing exploit test, full test suite, and re-scan.
- Context and report files are sensitive maps of a system’s weaknesses and must not expose secret values or be committed publicly without review.
- Users must have authorization to scan code and consider provider data-retention implications.

Mention misuse risk: a vulnerability analyzer can help defenders, but detailed output can also aid an attacker if mishandled. Therefore access control, redaction, and careful report sharing matter.

### 9. Conclusion and future work (about 0.5 page)

Restate the answer: structured context materially improved recall in the measured Juice Shop evaluation and especially helped with context-dependent findings. State the bounded conclusion: this supports the tool as a first-pass assistant, not a security guarantee. Future work: more targets and languages, independently curated truth sets, evaluation of the implementation/remediation workflow, calibration of risk scoring, and analysis of false positives/false negatives by vulnerability family.

### 10. References

Use the course-required citation style; if none is specified, choose IEEE or APA and apply it consistently. At minimum, cite:

- OWASP Top 10.
- OWASP Juice Shop.
- OWASP NodeGoat.
- MITRE CWE.
- Sources on SAST and/or secure software development.
- Peer-reviewed or authoritative work on security risks in AI-generated code or LLM-assisted programming, if used.

The repository itself can be cited as the artifact/system implementation if the instructor permits it. The evaluation reports are internal evidence and should be referenced in-text as project evaluation data, with a reproducibility note rather than pretending they are external peer-reviewed sources.

## Figures and tables to include

1. **Figure 1: System workflow.** Four-stage flow from context to scan to optional guide to opt-in TDD implementation.
2. **Table 1: Evaluation results.** The Codex/Juice Shop precision, recall, and F1 table above.
3. **Figure 2: Context impact.** Bar chart of code-only vs. context metrics, or a focused chart showing 14.8% → 66.7% for context-required recall.
4. **Optional Table 2: Scope and safeguards.** Concise mapping of system feature to purpose: read-only scan, untrusted-data rule, restricted writes, opt-in fixes, test/re-scan validation.

## Repository evidence locations

- Product overview, scope, and threat model: `README.md`
- Evaluation specification and production-readiness criteria: `docs/tickets/TICKET-001.md` §4 and §7
- Codex full evaluation: `eval/results/2026-11-17-d0e8bcf/metrics.json`, `report.md`, and `trials/`
- Claude full evaluation: `eval/results/2026-11-17-039b97a/metrics.json` and `report.md`
- Juice Shop truth and audit: `eval/benchmarks/juice-shop/expected.json` and `GROUND_TRUTH_AUDIT.md`
- NodeGoat truth and audit: `eval/benchmarks/nodegoat/expected.json` and `GROUND_TRUTH_AUDIT.md`
- Workflow implementation: `skills/`

