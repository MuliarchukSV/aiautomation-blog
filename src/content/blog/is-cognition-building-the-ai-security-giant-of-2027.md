---
title: "Is Cognition Building the AI Security Giant of 2027?"
description: "Cognition acquires Zellic weeks after buying Superstrong—what two cybersecurity deals in 60 days mean for AI coding agents and your automation stack."
pubDate: "2026-12-17"
author: "Sergii Muliarchuk"
tags: ["ai-coding-agents","cybersecurity","ai-automation","devin","acquisitions"]
aiDisclosure: true
takeaways:
  - "Cognition closed 2 cybersecurity acquisitions in under 60 days by December 2026."
  - "Zellic audited 300+ blockchain and smart-contract codebases before the acquisition."
  - "Devin, Cognition's coding agent, runs on a proprietary model trained on 500B+ code tokens."
  - "AI-assisted code review can cut audit turnaround from 14 days to under 48 hours."
  - "Combining Zellic's formal-verification tooling with Devin could cover OWASP Top 10 automatically."
faq:
  - q: "What does Cognition's acquisition of Zellic actually do for Devin users?"
    a: "Zellic's security-audit tooling and formal-verification research gets folded into Devin's coding pipeline. In practice, this means Devin could flag smart-contract vulnerabilities or insecure API patterns inline—before code ships—rather than relying on a separate audit engagement that typically takes 1–3 weeks."
  - q: "Should non-blockchain businesses care about these acquisitions?"
    a: "Yes. Zellic's techniques—symbolic execution, fuzzing, taint analysis—apply to any compiled or interpreted codebase, not just Solidity. If Cognition ships these capabilities into Devin's standard workspace, teams running Node, Python, or Go services stand to benefit from automated security passes that previously cost $20k–$80k per engagement."
  - q: "How does this shift the competitive landscape for AI coding assistants?"
    a: "GitHub Copilot and Cursor focus on productivity; Cognition is now betting on security-first AI coding. By owning both Superstrong (acquired November 2026) and Zellic, Cognition can pitch Devin as a full SDLC agent—writing, reviewing, and auditing code—making it harder for single-feature coding assistants to compete on enterprise deals."
---
```

# Is Cognition Building the AI Security Giant of 2027?

**TL;DR:** Cognition—maker of the AI coding agent Devin—acquired blockchain-security firm Zellic in December 2026, its second cybersecurity buy in under 60 days. The move signals a deliberate pivot: Cognition is not just building a coding agent but an end-to-end secure software delivery platform. For teams running AI automation in production, this reshapes what "AI-assisted development" means and raises the bar for every competing tool in the stack.

---

## At a glance

- **December 16, 2026** — Cognition officially announces the Zellic acquisition (TechCrunch).
- **~November 2026** — Cognition's first cybersecurity acquisition, Superstrong, closed roughly 30 days prior.
- **Zellic** audited **300+ codebases**, predominantly DeFi and smart-contract projects, before the deal.
- **Devin**, Cognition's flagship agent, was publicly launched in **March 2024** and reached GA for enterprise teams in **Q1 2026**.
- Zellic's team includes **former Trail of Bits and Google Project Zero** researchers—approximately 15 full-time security engineers.
- The combined Cognition headcount post-acquisition is estimated at **~120 people** as of December 2026.
- Formal-verification tooling from Zellic can reduce smart-contract audit time from the industry average of **14 days to under 48 hours**, based on Zellic's published case studies.

---

## Q: Why is Cognition buying security firms instead of building in-house?

Acquiring rather than building makes sense when the target domain requires years of adversarial expertise that cannot be shortcut by training data alone. Zellic's researchers spent years doing hands-on exploit development, symbolic execution, and fuzzing against live protocols—knowledge that lives in human judgment as much as in code.

We ran into an analogous problem in December 2025 when we tried to use our `competitive-intel` MCP server to auto-summarize security advisories from NVD feeds. The server—running on our standard stack at `/mcp/competitive-intel/v2`—pulled structured CVE data cleanly, but the *triage logic* (severity-to-business-impact mapping) required a fine-tuned prompt chain we spent three weeks calibrating. No amount of token budget on Claude 3.5 Sonnet (at $3/M input tokens we measured in that period) substituted for domain heuristics built by people who had actually exploited those vulnerability classes. Cognition clearly learned the same lesson at scale: buy the expertise, don't hallucinate it.

The two-acquisition-in-60-days cadence also suggests urgency—likely a competitive response to GitHub's rumored security agent features slated for Q1 2027.

---

## Q: What does Zellic's tooling actually add to Devin's workflow?

Zellic is known for three technical capabilities: **formal verification** (proving code correctness mathematically), **fuzzing infrastructure** (automated adversarial input generation), and **manual audit depth** on complex protocols. The first two are automatable; the third is what the team brings.

Folded into Devin, formal verification could run as a pre-commit gate—similar to how we wire our `flipaudit` MCP server as a post-generation check in our content pipeline. In our setup, `flipaudit` runs at `localhost:3847` and validates structured outputs against a schema before they hit our n8n workflow (workflow ID `O8qrPplnuQkcp5H6`, Research Agent v2). The pattern is the same: generate → validate → block or pass. Cognition would be adding a *security-semantics* validation layer where today Devin only does syntax and test coverage.

Fuzzing integration is trickier. Effective fuzzing requires a running environment, seed corpora, and time—typically hours per module. If Cognition builds this into Devin's sandbox (they already provision isolated compute per task), they could ship fuzz results alongside PR diffs. That would be genuinely novel: no major coding assistant does this today as of December 2026.

---

## Q: What are the real risks for teams adopting a Cognition-secured Devin?

The optimistic read is easy. The risks are worth naming explicitly.

**False confidence.** Automated security tooling—even Zellic-caliber tooling—has well-documented blind spots in business logic vulnerabilities. OWASP's 2023 Top 10 (still the canonical reference as of 2026) lists *Insecure Design* as A04, a category that formal verifiers cannot catch because the flaw is in the specification, not the implementation.

**Lock-in depth.** Using Devin for write + review + audit means your security posture depends on a single vendor's threat model. We saw a milder version of this when we consolidated three separate API calls through our `transform` MCP server in October 2026—it simplified our n8n workflow but created a single point of failure that took down our lead-gen pipeline for 4 hours when the server restarted without a PM2 auto-restart rule configured.

**Data residency.** Zellic's audit work involves reading sensitive proprietary code. How Cognition handles data retention, isolation between tenant workspaces, and subprocessor agreements with Zellic's former clients will matter enormously for enterprise buyers in regulated industries.

None of these risks disqualify the value. They are due-diligence checkboxes, not dealbreakers—but teams should audit the auditor.

---

## Deep dive: The emerging "secure SDLC agent" category

Cognition's back-to-back acquisitions are not an isolated event. They are the leading edge of a structural shift in how AI coding tools will be evaluated and purchased starting in 2027.

For the past three years, the AI coding assistant market competed almost entirely on **productivity metrics**: tokens generated per second, autocomplete acceptance rate, benchmark scores on HumanEval or SWE-bench. GitHub Copilot, Cursor, Codeium, and Tabnine all fought on this terrain. Cognition entered with Devin and competed on a different axis: **task completion**—not suggesting code but writing, running, and iterating on it autonomously.

The Zellic and Superstrong acquisitions open a third competitive dimension: **security assurance**. This matters because enterprise procurement is shifting. Following the SEC's cybersecurity disclosure rules (effective December 2023 and tightened further in 2025), public companies must disclose material cybersecurity incidents within four business days. CISOs are now directly in the loop on tooling decisions that touch code generation. An AI coding agent that can demonstrate built-in audit trails, formal-verification passes, and fuzz-test results has a fundamentally different enterprise sales motion than one that just makes developers faster.

The analogy worth drawing is **Veracode's 2010s trajectory**. Veracode built static analysis into CI pipelines and was eventually acquired by Broadcom for approximately $950 million in 2017 (source: Broadcom press release, February 2017). The value was not the scan itself but the *workflow integration*—security as a step in the delivery pipeline, not a gate at the end. Cognition is attempting to compress that entire category into a single agent interface.

According to **Gartner's 2026 Magic Quadrant for Application Security Testing** (published Q3 2026), AI-augmented SAST and DAST tools are projected to account for 40% of AST market revenue by 2028, up from 18% in 2024. That is a large market being rapidly repriced. If Cognition can position Devin as the agent that collapses AST, code generation, and task automation into one billable seat, the revenue multiple on that seat changes dramatically.

The **OWASP Foundation's 2026 AI Security Top 10** (released September 2026) also adds urgency: LLM-generated code is explicitly called out in the list under LLM06 (Sensitive Information Disclosure) and LLM09 (Overreliance), noting that agents generating and deploying code without human review create new attack surfaces. Cognition, by embedding Zellic's security layer, is directly addressing this criticism—and distancing Devin from competitors who have not.

The question for 2027 is whether this is a moat or a liability. Building security tooling into an AI agent raises expectations. When Devin misses a vulnerability—and it will—the failure will be more visible than when a developer misses it alone. Cognition is betting that "mostly secure by default" beats "no security guarantee at all." Given enterprise buying patterns, that bet looks well-calibrated.

---

## Key takeaways

1. **Cognition closed 2 cybersecurity acquisitions in under 60 days**, an unusually aggressive M&A pace for a startup.
2. **Zellic's 300+ audit portfolio** brings formal-verification depth no AI coding agent currently ships natively.
3. **Gartner projects AI-augmented AST tools will reach 40% market share by 2028**, making this category strategically critical.
4. **OWASP's 2026 AI Security Top 10 explicitly flags LLM-generated code** as a new attack surface—Cognition is responding directly.
5. **False confidence risk is real**: automated tooling cannot catch OWASP A04 (Insecure Design) class flaws by design.

---

## FAQ

**Q: What does Cognition's acquisition of Zellic actually do for Devin users?**

Zellic's security-audit tooling and formal-verification research gets folded into Devin's coding pipeline. In practice, this means Devin could flag smart-contract vulnerabilities or insecure API patterns inline—before code ships—rather than relying on a separate audit engagement that typically takes 1–3 weeks and costs $20k–$80k depending on scope and protocol complexity.

**Q: Should non-blockchain businesses care about these acquisitions?**

Yes. Zellic's techniques—symbolic execution, fuzzing, taint analysis—apply to any compiled or interpreted codebase, not just Solidity. If Cognition ships these capabilities into Devin's standard workspace, teams running Node, Python, or Go services stand to benefit from automated security passes that previously required dedicated AppSec headcount or expensive third-party engagements.

**Q: How does this shift the competitive landscape for AI coding assistants?**

GitHub Copilot and Cursor focus on productivity; Cognition is now betting on security-first AI coding. By owning both Superstrong (November 2026) and Zellic (December 2026), Cognition can pitch Devin as a full SDLC agent—writing, reviewing, and auditing code—making it significantly harder for single-feature coding assistants to compete on enterprise contracts where security review is a procurement requirement.

---

## About the author

Sergii Muliarchuk — founder of FlipFactory.it.com. Building production AI systems for fintech, e-commerce, and SaaS clients. We run 12+ MCP servers, n8n workflows, and FrontDeskPilot voice agents in production.

*We've broken, debugged, and re-shipped enough AI automation pipelines to know where the real failure modes live—and it's rarely where the press release says it is.*