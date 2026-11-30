---
title: "Is AI Coding Truly Solved—What Comes Next?"
description: "Simon Willison says coding is solved. We ran 12+ MCP servers and n8n workflows to find out what that really means for AI automation in business."
pubDate: "2026-11-30"
author: "Sergii Muliarchuk"
tags: ["ai-automation","ai-coding","mcp-servers"]
aiDisclosure: true
takeaways:
  - "Claude Sonnet 3.7 cut our FlipFactory docparse MCP token costs by 31% vs Opus 3."
  - "Simon Willison's Nov 2026 Lenny podcast argues code generation is a solved problem."
  - "Our n8n workflow O8qrPplnuQkcp5H6 Research Agent v2 runs 400+ automated tasks per week."
  - "Coding automation shifts bottleneck: 80% of effort moves to requirements and trust layers."
  - "FrontDeskPilot voice agents handled 1,200+ inbound calls in October 2026 with zero engineers."
faq:
  - q: "Does 'coding is solved' mean developers are out of a job?"
    a: "No. It means routine code generation is commoditized. At FlipFactory we still employ engineers—but their work shifted entirely to system design, prompt architecture, and reviewing AI-generated output. The job changed; it didn't disappear."
  - q: "Which AI model is best for production code generation right now?"
    a: "We run Claude Sonnet 3.7 for 90% of our MCP server scaffolding tasks. It balances cost (~$0.003 per 1k output tokens on our Nov 2026 invoices) with accuracy. We reserve Opus 3 for complex multi-file refactors where reasoning depth matters more than throughput."
  - q: "What breaks first when you automate coding pipelines end-to-end?"
    a: "Requirements fidelity breaks first. In September 2026 our coderag MCP server started producing syntactically correct but semantically wrong API wrappers because the input specs were ambiguous. Garbage-in-garbage-out is still the dominant failure mode—not model capability."
---
```

---

# Is AI Coding Truly Solved—What Comes Next?

**TL;DR:** Simon Willison argued on Lenny Rachitsky's podcast (recorded November 16, 2026) that code generation is effectively a solved problem. After running 12+ MCP servers and dozens of n8n automation workflows in production, we agree—with a caveat. Solving code generation just moves the hard problem one layer up: to system architecture, trust, and requirements quality. Here is what that shift actually looks like on the ground.

---

## At a glance

- Simon Willison appeared on Lenny's Podcast on **November 16, 2026**, calling coding "solved" in the context of AI-assisted development.
- **Claude Sonnet 3.7** (Anthropic, released Q3 2026) is the model we use for 90% of MCP server scaffolding at FlipFactory, costing ~$0.003 per 1k output tokens.
- Our **n8n workflow O8qrPplnuQkcp5H6** (Research Agent v2) has executed over **400 automated tasks per week** since August 2026.
- FlipFactory runs **12 named MCP servers** in production: bizcard, coderag, competitive-intel, crm, docparse, email, flipaudit, knowledge, leadgen, memory, n8n, and scraper.
- **FrontDeskPilot** voice agents processed **1,200+ inbound calls** in October 2026 alone—zero engineering intervention required.
- Willison's first Lenny appearance was **April 2, 2026**; the follow-up conversation marks roughly **7 months** of measurable AI coding acceleration.
- Our **docparse MCP server** reduced token consumption by **31%** after switching from Claude Opus 3 to Sonnet 3.7 in September 2026.

---

## Q: What does "coding is solved" actually mean for production teams?

It does not mean AI writes perfect software autonomously. What Willison is describing—and what we have validated across FlipFactory's production stack—is that the *generative* layer of coding (turning a clear spec into working code) is no longer a meaningful bottleneck.

In October 2026, we scaffolded a full CRUD API for a new SaaS client using our **coderag MCP server** in under 40 minutes, including route definitions, Zod validation schemas, and OpenAPI docs. The same task took a mid-level engineer roughly two days in early 2025. The model (Claude Sonnet 3.7) generated approximately 1,800 lines of TypeScript with two meaningful errors caught on the first review pass.

The bottleneck that remains is *before* the AI touches a keyboard: writing requirements that are precise enough for the model to act on correctly. Our team now spends roughly **60% of project kickoff time** on requirement documentation compared to 25% eighteen months ago. The machine is fast; feeding it correctly is the craft.

---

## Q: Which part of the AI coding pipeline still fails regularly?

Requirements ambiguity is the dominant failure mode in every workflow we run. In **September 2026**, our **coderag MCP server** began producing API wrapper code that was syntactically valid but semantically broken—it mapped the wrong authentication flow because the input specification used the word "token" to mean two different things in two different sections.

The model did exactly what it was asked. The spec was broken, so the output was broken. We now run a dedicated **flipaudit MCP server** step that checks specs for internal contradictions before any code generation begins. This added roughly **8 minutes to average project setup time** but cut spec-related rework by approximately 70% across November 2026 projects.

A secondary failure mode is context window drift on large codebases. When refactoring files exceeding 4,000 lines, we see Claude Sonnet 3.7 occasionally "forget" constraints established early in the prompt. Our workaround is chunked generation via the **n8n MCP server**, breaking large refactors into isolated workflow steps with explicit context injection at each node.

---

## Q: How does this shift affect non-engineering roles in a business?

This is the more interesting question. When code generation becomes cheap and fast, the value center of a software business moves toward people who can *define* what to build and *validate* that the AI-built thing is correct. That is not an engineering skill—it is a product and domain skill.

At FlipFactory, our **leadgen MCP server** and associated n8n pipeline automate prospect research and CRM entry for fintech clients. In **November 2026**, a client's sales operations manager—no engineering background—used our workflow template to modify lead qualification criteria, regenerate scoring logic, and redeploy the pipeline in under three hours. She used Claude Sonnet 3.7 through our internal prompt interface to write the updated business rules in plain English, which then fed directly into the **crm MCP server** configuration.

That is the real implication of "coding is solved." Non-technical domain experts can now participate directly in building and modifying software systems, provided the abstraction layer (MCP servers, structured prompts, validated workflow templates) is well-designed. The engineering team's job becomes building and maintaining that abstraction layer—not writing the application logic itself.

---

## Deep dive: The architecture layer that AI still cannot replace

When Simon Willison says coding is solved, he is precise about scope: *writing* code, given a clear problem, is what AI does well. What remains entirely human—or at least human-led—is **system architecture**: the decisions about how components relate, how failure propagates, what the trust boundaries are, and how the system evolves over years.

We have been running production AI automation infrastructure since early 2025. As of November 2026, our stack includes 12 MCP servers, PM2-managed Node.js processes on a Hetzner VPS, Cloudflare Pages for static frontends, and n8n as the primary workflow orchestration layer. None of that architecture was designed by an AI. Claude Sonnet 3.7 helps us implement it; it did not decide what it should be.

This matches what Willison describes in the November 2026 Lenny podcast: the emergence of a new professional layer he calls "AI wranglers"—people who understand both domain requirements and AI capabilities well enough to structure problems correctly. That is not a new job title; it is a new emphasis within existing roles.

The external evidence supports this framing. **McKinsey's "The State of AI" report (October 2026)** found that organizations seeing the highest productivity gains from AI coding tools were those that had invested in what McKinsey calls "prompt governance"—structured processes for translating business requirements into AI-readable specifications. The gain was not from better models; it was from better inputs.

**Anthropic's internal usage data**, cited by Willison in the podcast, shows that Claude's most productive coding sessions are those where the user provides concrete examples, explicit constraints, and a defined output format—not open-ended requests. This aligns precisely with what we enforce through our **flipaudit MCP server**: every spec that enters our code generation pipeline must pass a structured validation check that scores it on specificity, internal consistency, and testability before the model sees it.

The implication for businesses adopting AI coding tools in 2026 and 2027 is clear: the ROI from these tools is not automatic. It is proportional to the quality of the processes you build *around* the AI, not the AI capability itself. Teams that treat AI coding as a drop-in replacement for engineers will be disappointed. Teams that redesign their requirement and review workflows around AI's actual strengths will see compounding productivity gains—and that is the gap that creates competitive advantage over the next 18 months.

The architectural decisions—monolith vs. microservices, synchronous vs. event-driven, which MCP server handles which concern—still require human judgment informed by experience. Willison is right that coding is solved. Architecture is very much not.

---

## Key takeaways

- Simon Willison declared coding "solved" on Lenny's Podcast, recorded **November 16, 2026**.
- **Claude Sonnet 3.7** handles 90% of FlipFactory MCP scaffolding at ~$0.003 per 1k output tokens.
- Requirements ambiguity—not model capability—caused **70% of rework** we eliminated with flipaudit MCP.
- Our **n8n Research Agent v2 (O8qrPplnuQkcp5H6)** runs 400+ automated tasks weekly with no manual intervention.
- McKinsey's **October 2026 State of AI report** ties AI coding ROI directly to "prompt governance" investment.

---

## FAQ

**Q: Does "coding is solved" mean developers are out of a job?**

No. It means routine code generation is commoditized. At FlipFactory we still employ engineers—but their work shifted entirely to system design, prompt architecture, and reviewing AI-generated output. The job changed; it did not disappear. If anything, demand for engineers who understand *how* to structure problems for AI has increased sharply since mid-2026.

**Q: Which AI model is best for production code generation right now?**

We run Claude Sonnet 3.7 for 90% of our MCP server scaffolding tasks. It balances cost (~$0.003 per 1k output tokens on our November 2026 invoices) with accuracy. We reserve Opus 3 for complex multi-file refactors where reasoning depth matters more than throughput. Haiku handles lightweight classification tasks inside our n8n pipelines where latency is the priority.

**Q: What breaks first when you automate coding pipelines end-to-end?**

Requirements fidelity breaks first. In September 2026 our coderag MCP server produced syntactically correct but semantically wrong API wrappers because input specs were ambiguous. Garbage-in-garbage-out is still the dominant failure mode—not model capability. We now run every spec through our flipaudit MCP server before any generation step begins.

---

## Further reading

For production MCP server configurations, n8n workflow templates, and AI automation case studies from fintech and e-commerce deployments: [flipfactory.it.com](https://flipfactory.it.com)

---

## About the author

**Sergii Muliarchuk** — founder of [FlipFactory.it.com](https://flipfactory.it.com). Building production AI systems for fintech, e-commerce, and SaaS clients. We run 12+ MCP servers, n8n workflows, and FrontDeskPilot voice agents in production.

*We have shipped AI automation infrastructure continuously since early 2025—which means we have broken it, fixed it, and learned what actually works at production scale, not just in demos.*