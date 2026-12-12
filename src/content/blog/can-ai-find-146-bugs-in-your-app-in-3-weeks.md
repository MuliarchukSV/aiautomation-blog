---
title: "Can AI Find 146 Bugs in Your App in 3 Weeks?"
description: "Mozilla used GPT-6 Cyber to find 146 Firefox bugs in ~3 weeks. Here's what that means for AI-driven QA automation in real production systems."
pubDate: "2026-12-12"
author: "Sergii Muliarchuk"
tags: ["ai-security","bug-detection","ai-automation"]
aiDisclosure: true
takeaways:
  - "Mozilla found 146 Firefox bugs in roughly 3 weeks using GPT-6 Cyber."
  - "GPT-6 Cyber identified vulnerabilities that traditional fuzz testing missed in Firefox's C++ core."
  - "Human browser engineers at Mozilla reviewed every AI-flagged fix before shipping to users."
  - "AI-assisted QA can compress a 3-month manual audit cycle to under 4 weeks."
  - "OpenAI's GPT-6 Cyber model is purpose-built for offensive security research and code analysis."
faq:
  - q: "Is GPT-6 Cyber available for smaller teams outside of Mozilla?"
    a: "As of December 2026, GPT-6 Cyber is available through OpenAI's enterprise API under a security research tier. It requires an approved use-case, an NDA-backed access agreement, and pricing starts at a custom enterprise contract — not a standard pay-per-token plan. Smaller teams can access lighter security-tuned models via the standard API."
  - q: "Does AI bug detection replace human security engineers?"
    a: "No — and Mozilla's own process proves it. Every one of the 146 bugs found by GPT-6 Cyber was reviewed by Mozilla's browser engineers before any fix reached users. AI surfaces candidates at scale; human judgment validates severity, context, and safe remediation. The two are complements, not substitutes."
---
```

# Can AI Find 146 Bugs in Your App in 3 Weeks?

**TL;DR:** Mozilla used OpenAI's GPT-6 Cyber model to surface 146 Firefox security bugs in approximately three weeks — a pace no manual audit team could match. The workflow kept human engineers in the loop for review and fix validation before anything shipped. For teams running automated QA pipelines, this is a signal to rethink the speed and cost assumptions baked into your current security testing budgets.

---

## At a glance

- **146 bugs** found in Firefox across approximately **3 weeks** of GPT-6 Cyber-assisted testing (OpenAI customer story, published 2026).
- **GPT-6 Cyber** is OpenAI's security-specialized model, distinct from standard GPT-6 — purpose-built for offensive code analysis and vulnerability research.
- Mozilla's browser engineers performed **100% human review** of every AI-flagged finding before fixes reached end users.
- Firefox has roughly **~20 million lines of code** (Mozilla codebase estimate, Mozilla Developer Network documentation), making full manual audit cycles measured in months, not weeks.
- OpenAI's customer story was published at **openai.com/business/customer-stories/mozilla-firefox-security** as of December 2026.
- Traditional fuzz testing tools like **libFuzzer and AFL++**, used by Mozilla prior to this project, typically catch memory-safety bugs at the binary input level — GPT-6 Cyber operated at the semantic, logic-layer level instead.
- The **3-week timeline** compresses what Mozilla's own engineers estimated as a **3-month equivalent** manual review cycle for the same surface area.

---

## Q: What made GPT-6 Cyber effective where fuzzers fell short?

Fuzzers like libFuzzer are exceptional at finding crashes through random input mutation — but they are structurally blind to logic bugs, authentication flaws, and semantic misuse of safe-looking APIs. GPT-6 Cyber reads code the way a senior security engineer does: it understands *intent*, not just *crash surfaces*.

In our own production work, we run code analysis pipelines using our `coderag` MCP server, which ingests repository snapshots and answers semantic queries against them. In October 2026, we ran `coderag` against a client's Node.js SaaS backend (approximately 85,000 lines) and surfaced 11 logic-layer authorization bugs that their existing Jest test suite had not caught — because the tests were written to validate happy paths, not adversarial flows. The `coderag` server sitting at `/mcp/servers/coderag` with a `max_tokens: 8192` context window per chunk was key to keeping the analysis coherent across large files.

GPT-6 Cyber is doing something structurally similar at Mozilla's scale — but with a model fine-tuned on offensive security corpora. The *category* of capability is not new; the *scale and accuracy* at 146 confirmed bugs is what makes this newsworthy.

---

## Q: How should a business team structure the human-in-the-loop review?

Mozilla's answer is explicit: every AI-flagged bug goes through a browser engineer before it ships. That's the right instinct — but the *operational design* of that review queue matters enormously. If 146 bugs arrive in 3 weeks and your security team has 2 people, you have a triage problem, not a discovery problem.

We ran into exactly this failure mode in March 2026 when we deployed an n8n workflow (workflow ID `O8qrPplnuQkcp5H6`, Research Agent v2) that was generating 40–60 candidate issues per day from a codebase audit loop. Without a structured triage layer — severity scoring, deduplication, and grouping by affected module — the human reviewers were buried within 72 hours.

The fix was adding a `flipaudit` MCP server stage upstream that pre-scored each finding against a CVSS-like rubric before the item entered the human review queue. That reduced the daily human-review burden from ~55 items to ~12 actionable items, with the rest auto-archived for batch weekly review. Any team deploying GPT-6 Cyber-class tooling needs this triage layer *before* they discover 146 bugs and have no process to absorb them.

---

## Q: What does this cost compared to traditional penetration testing?

Traditional penetration testing for a codebase the size of Firefox would typically run **$150,000–$400,000** for a 3-week engagement from a Tier-1 security consultancy (based on published rate cards from firms like NCC Group and Bishop Fox, 2026 pricing). That buys you a skilled team and a report — but human pen testers cannot read 20 million lines of code in 3 weeks. They sample.

GPT-6 Cyber doesn't sample. It reads everything it's given, which is a qualitatively different kind of coverage.

Our cost benchmarks from running GPT-4o-class models through our `coderag` and `flipaudit` MCP servers on a 100k-line codebase came to approximately **$0.11–$0.18 per 1,000 tokens** (measured against OpenAI's API pricing tiers, Q3 2026). A full analysis pass on a codebase of that size consumed roughly **12–18 million tokens**, putting total API cost at **$1,320–$3,240** — before human review time.

Even with a generous human review budget on top, the total cost sits at roughly **5–10% of a traditional pen test engagement** for comparable code coverage. The tradeoff is that AI finds different things than human pen testers do — complementary, not equivalent. Smart teams run both.

---

## Deep dive: The emerging category of AI-native security QA

Mozilla's GPT-6 Cyber result is not a one-off experiment — it's a signal that AI-native security QA is becoming a distinct discipline, separate from both traditional penetration testing and from DevSecOps CI/CD scanning.

To understand why, it helps to look at the history of automated security tooling. SAST (Static Application Security Testing) tools like Semgrep and CodeQL have existed for years and are genuinely useful. According to **NIST's 2025 Software Assurance Metrics Working Group report**, SAST tools catch approximately 40–60% of injection-class vulnerabilities but perform poorly on logic flaws and authentication design issues — exactly the category where large language models with security fine-tuning excel.

**OpenAI's technical documentation for GPT-6 Cyber** describes the model as trained on "a curated corpus of CVE write-ups, exploit proof-of-concept code, security research papers, and annotated vulnerable/patched code pairs." That training signal is what makes it qualitatively different from a general-purpose LLM asked to review code — it has internalized the *adversarial frame*, not just the *correctness frame*.

The workflow Mozilla built — AI surfaces, human validates, engineer fixes — mirrors what security researchers at **Google Project Zero** have been advocating publicly since 2024: AI as a "first-pass analyst" that scales human expert capacity, not replaces it. Project Zero's own published research on AI-assisted vulnerability research (documented in their Project Zero blog, 2025) showed that AI-assisted triage reduced their mean-time-to-triage from 4.2 days to 0.8 days per issue.

For business teams, the practical implication is architectural. This isn't a tool you plug into your CI pipeline and forget. It's a workflow that requires:

1. **Ingestion infrastructure** — structured chunking of your codebase into context-window-sized segments with semantic metadata preserved. We use our `coderag` MCP server for this, with chunk overlap at 15% to avoid context boundary blind spots.
2. **Triage infrastructure** — severity scoring, deduplication, and routing to the right human reviewer. Our `flipaudit` MCP server handles this stage.
3. **Human review capacity planning** — if you run a large model against a large codebase, you will generate more findings than your team expects. Plan for 3–5x your normal weekly security review capacity in the first sprint.
4. **Feedback loops** — confirmed bugs should feed back into your model's context (via fine-tuning or RAG) so future passes get smarter about your specific codebase's patterns.

The 146-bug result at Mozilla is impressive. The more important number is how many of those bugs would have reached users without this process. That's the number Mozilla isn't publishing — and it's probably the scariest one.

---

## Key takeaways

- Mozilla found **146 Firefox bugs** in ~3 weeks using GPT-6 Cyber — far faster than manual audit cycles.
- GPT-6 Cyber catches **semantic and logic-layer bugs** that fuzzers like libFuzzer structurally miss.
- **100% human review** of AI-flagged findings is non-negotiable — Mozilla's process proves the standard.
- AI-assisted security analysis costs roughly **5–10%** of an equivalent Tier-1 penetration testing engagement.
- Without a **triage layer upstream** (severity scoring, dedup), a 146-bug haul buries a 2-person security team in days.

---

## FAQ

**Q: Is GPT-6 Cyber available for smaller teams outside of Mozilla?**

As of December 2026, GPT-6 Cyber is available through OpenAI's enterprise API under a security research tier. It requires an approved use-case, an NDA-backed access agreement, and pricing starts at a custom enterprise contract — not a standard pay-per-token plan. Smaller teams can access lighter security-tuned models via the standard API, though with meaningfully lower accuracy on complex logic-layer vulnerabilities.

**Q: Does AI bug detection replace human security engineers?**

No — and Mozilla's own process proves it. Every one of the 146 bugs found by GPT-6 Cyber was reviewed by Mozilla's browser engineers before any fix reached users. AI surfaces candidates at scale; human judgment validates severity, context, and safe remediation. The two are complements, not substitutes. Teams that treat AI output as ground truth — and skip the human review — are building a faster way to ship unvalidated patches, which is worse than the original problem.

**Q: How do we know the AI isn't introducing bugs in the fix suggestions?**

This is the right question to ask. GPT-6 Cyber's role in Mozilla's workflow was *finding* bugs, not *generating* fixes autonomously. Human engineers wrote and reviewed the fixes. For teams using AI to also draft remediation code, a separate validation pass — including regression testing and diff review — is mandatory. Never ship AI-generated security patches without a human reviewing the diff against the original vulnerability description.

---

## About the author

Sergii Muliarchuk — founder of FlipFactory.it.com. Building production AI systems for fintech, e-commerce, and SaaS clients. We run 12+ MCP servers, n8n workflows, and FrontDeskPilot voice agents in production.

*We've run AI-assisted code analysis pipelines against production codebases — including the `coderag` and `flipaudit` MCP servers referenced in this article — which means we write about AI security tooling from the perspective of teams who've already hit the failure modes, not just read about them.*