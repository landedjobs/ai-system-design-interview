# Where these prompts are asked

[Back to README](README.md) · [Answer framework](framework.md) · [Numbers to know](numbers.md) · [All designs](README.md#the-15-designs)

The 15 designs in this repo are representative prompts. This page lists the AI and ML system design prompts that public sources report at named companies, and which design in this repo is the closest match. Every row links to a source we opened and read.

Last checked: 17 Nov 2026

## Contents

- [How to read this](#how-to-read-this)
- [Reported prompts](#reported-prompts)
- [Designs with no verified report yet](#designs-with-no-verified-report-yet)
- [Add a report](#add-a-report)

## How to read this

**One report is one candidate.** A report shows that someone says they got this prompt. It does not show that every team at that company asks it, or that the company still does. No public source gives a reliable ranking of how often each prompt comes up.

**Evidence types.** Each row carries one of three labels.

| Label | What it means | How much weight to give it |
|---|---|---|
| Official | The company published it | Strongest, but companies rarely publish actual prompts |
| First-person | An anonymous candidate describes their own interview on a prep site | Good for "this happened once"; we cannot check who wrote it |
| Second-hand | A prep site or guide summarizes what candidates told it, without a named account | Weakest; treat it as a topic hint |

**Role matters.** A forward-deployed engineer (FDE) take-home, a software engineer onsite and an ML engineer modeling round test different things. Each row keeps the role the source gives. We do not relabel a software engineer or FDE report as an AI engineer prompt.

**Format matters.** Some rows are not a 45-minute whiteboard round. They are week-long take-homes, product design rounds or conversations about trade-offs. The prompt column says so.

**Dates.** Where a source gives an interview month, we use it. Where it only says "10 months ago", we convert it from 17 Nov 2026 and mark it with "~". Where it is a guide, we give the date the guide was updated, which is not the interview date.

**Match column.** "Match" means the reported prompt asks for the same system as the design. "Closest" means the design covers part of it. "No design yet" means nothing here covers it well.

## Reported prompts

| Company | Role | Prompt (paraphrased unless quoted) | Date | Evidence | Source | Design in this repo | Company page |
|---|---|---|---|---|---|---|---|
| American Express | AI Engineer (senior) | 30-minute onsite design case: a RAG system over a corporate document corpus, from ingestion to generation, with retrieval, evaluation and operations. Follow-ups on multi-tenant access control, chunking, faithfulness evaluation (the interviewer asked about human eval) and keeping the index fresh. | May 2026 | First-person | [Screna](https://www.screna.ai/experience/518bde68-3f34-4b1b-a689-73790359a832) | Match: [01](designs/01-rag-over-100m-documents.md). The access-control follow-up: [02](designs/02-enterprise-search-with-permissions.md) | none |
| Scale AI | FDE (the guide says FDE and SWE share technical rounds) | A RAG system for an enterprise customer under privacy constraints and low latency. | Guide updated Oct 2026 | Second-hand | [Aced FDE guide](https://www.aced.io/guides/scale-ai-forward-deployed-engineer-interview) | Match: [01](designs/01-rag-over-100m-documents.md) | [Scale](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/scale.md) |
| Scale AI | FDE | A system that evaluates a model for safety and helpfulness before it reaches production. | Guide updated Oct 2026 | Second-hand | [Aced FDE guide](https://www.aced.io/guides/scale-ai-forward-deployed-engineer-interview) | Match: [08](designs/08-eval-pipeline-and-regression-gating.md) | [Scale](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/scale.md) |
| Scale AI | FDE | A backend that ingests claims from emails and PDFs, extracts fields through retrieval, keeps token cost down and returns an approve or deny decision. | Guide updated Oct 2026 | Second-hand | [Aced FDE guide](https://www.aced.io/guides/scale-ai-forward-deployed-engineer-interview) | Match: [12](designs/12-document-extraction-pipeline.md) | [Scale](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/scale.md) |
| Databricks | FDE | Applied AI and operations conversation, not a whiteboard design: how to measure whether a compound AI system works, with partial credit for multi-turn agent interactions. | Aug 2026 | Second-hand (Rung's summary of one candidate report) | [Rung](https://rungcode.io/loops/databricks) | Match: [08](designs/08-eval-pipeline-and-regression-gating.md) | [Databricks](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/databricks.md) |
| Databricks | FDE | Same round: serving trade-offs, covering autoscaling, cold-start latency, and serverless vs provisioned throughput on cost. | Aug 2026 | Second-hand (Rung's summary of one candidate report) | [Rung](https://rungcode.io/loops/databricks) | Closest: [06](designs/06-llm-inference-serving.md) (a discussion topic, not a full design) | [Databricks](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/databricks.md) |
| Anthropic | Software engineer (mid to senior) | Design an API that serves LLMs efficiently: request batching, queuing, and GPU utilization under variable load. | 2026 (page says it draws on 2026 conversations with Anthropic engineers) | Second-hand | [interviewing.io](https://interviewing.io/anthropic-interview-questions) | Match: [06](designs/06-llm-inference-serving.md) | [Anthropic](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/anthropic.md) |
| Anthropic | Software engineer (mid to senior) | "Design a Claude chat service" | 2026 | Second-hand | [interviewing.io](https://interviewing.io/anthropic-interview-questions) | No design yet (closest: [06](designs/06-llm-inference-serving.md) for the serving half) | [Anthropic](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/anthropic.md) |
| Anthropic | Software engineer (mid to senior) | "Design a system that enables a GPT to handle multiple questions in a single thread" | 2026 | Second-hand | [interviewing.io](https://interviewing.io/anthropic-interview-questions) | No design yet | [Anthropic](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/anthropic.md) |
| xAI | Engineering loop (role not split out) | System design round with code: an inference batching system for a single GPU that maximizes utilization while users wait synchronously. | Guide updated Oct 2026 | Second-hand | [Aced xAI guide](https://www.aced.io/blog/xai-interview-process) | Match: [06](designs/06-llm-inference-serving.md) | [xAI](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/xai.md) |
| xAI | Engineering loop (role not split out) | A file upload feature for an AI chat application. | Guide updated Oct 2026 | Second-hand | [Aced xAI guide](https://www.aced.io/blog/xai-interview-process) | No design yet | [xAI](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/xai.md) |
| xAI | Software engineer | An LLM developer API that supports streaming, function calling and rate limiting. | Guide updated Oct 2026 | Second-hand | [TechPrep](https://www.techprep.app/blog/xai-interview-process) | Closest: [07](designs/07-llm-gateway.md) (rate limits and streaming, but a public API rather than an internal gateway) | [xAI](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/xai.md) |
| xAI | Software engineer | What breaks when a GPU cluster grows from 10,000 to over 100,000 units: checkpointing, network bottlenecks, fault tolerance. | Guide updated Oct 2026 | Second-hand | [TechPrep](https://www.techprep.app/blog/xai-interview-process) | No design yet (training infrastructure) | [xAI](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/xai.md) |
| Meta | ML engineer (senior) | ML design round on a TikTok-style recommendation system. The account does not mention LLMs. | ~Jan 2026 | First-person | [Aced](https://www.aced.io/experiences/meta-facebook-senior-machine-learning-engineer-interview-8719a7) | Match: [14](designs/14-recommendations-with-llm-reranking.md) (our design adds LLM reranking on top of a classic recommender) | [Meta](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/meta.md) |
| Sierra | Agent Engineer | Take-home, not a whiteboard round: build a small customer support agent and think about prioritization, metrics and observability. | ~2024 | First-person | [Aced](https://www.aced.io/experiences/sierra-ai-machine-learning-engineer-interview-8549fc) | Match: [03](designs/03-customer-support-agent.md) | [Sierra](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/sierra.md) |
| Sierra | APX (early-career rotational role) | Product design round with the head of product: "How would you make an AI agent for a streaming service?" The candidate started with support and recommendations; the interviewer pushed past those ideas. | Nov 2025 | First-person | [Top Tech Transition](https://experiences.toptechtransition.com/e/sierra-ai-interview-67fe22) | No design yet (a product round; [03](designs/03-customer-support-agent.md) covers only the support idea the interviewer pushed past) | [Sierra](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/sierra.md) |
| OpenAI | ML engineer (senior) | Onsite design round: detect and moderate harmful videos on a large platform, with several violation categories, upload-time and retroactive scanning, automated and human review, appeals and audit trails. | Jul 2026 | First-person | [Screna](https://www.screna.ai/experience/0d0e2067-1431-4c4e-9392-0a5b898ea6a9) | Match: [16 Content moderation](designs/16-content-moderation.md) | [OpenAI](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/openai.md) |
| OpenAI | FDE | One-week take-home plus a walkthrough with the team: build semantic search over Amazon products so ChatGPT can use it. Not a live design round. | May 2026 | First-person | [Top Tech Transition](https://experiences.toptechtransition.com/e/openai-forward-deployed-engineer-interview-0b9c09) | No design yet (product semantic search) | [OpenAI](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/openai.md) |
| Waymo | ML engineer (staff) | Discussion-heavy ML design round: fetch videos similar to a given scene, such as a rainy driving accident, from a very large dataset, to build a training set. | Dec 2025 | First-person | [Top Tech Transition](https://experiences.toptechtransition.com/e/waymo-machine-learning-engineer-interview-a6f409) | No design yet (multimodal retrieval) | none |
| Uber | ML engineer (senior) | Not a new design: walk through an ML system you designed or owned, from business goal and data through deployment, monitoring and impact. | Jul 2026 | First-person | [Screna](https://www.screna.ai/experience/f39c9673-a23f-4708-979a-9e9e1da1e794) | No design yet (project deep dive; use the [framework](framework.md) steps to structure it) | none |
| Scale AI | Role not stated | ML system design: expose a two-model pipeline (embeddings, then classification) through a public API, covering sync vs background jobs, avoiding repeated work, partial failures and model version changes. | Oct 2026 | Second-hand (single report) | [CrackMLInterview](https://crackmlinterview.com/company/scale-ai) | No design yet | [Scale](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/scale.md) |

The pattern across rows: RAG with permissions and evals, eval systems, and LLM serving have the most concrete named-company reports. Moderation, multimodal retrieval and owned-project deep dives come up too, and this repo has no design for them yet.

## Designs with no verified report yet

We looked for named-company reports for these designs and did not find one we could open and confirm. They stay in the repo as representative prompts.

| Design | Status |
|---|---|
| [04 Coding agent platform](designs/04-coding-agent-platform.md) | Not publicly confirmed at a named company |
| [05 Multi-tenant agent platform with MCP](designs/05-multi-tenant-agent-platform-mcp.md) | Not publicly confirmed at a named company |
| [07 LLM gateway](designs/07-llm-gateway.md) | Not publicly confirmed; the closest report is the xAI LLM API row above |
| [09 Guardrails and prompt-injection defense](designs/09-guardrails-and-prompt-injection-defense.md) | Not publicly confirmed at a named company |
| [10 AI search engine](designs/10-ai-search-engine.md) | Not publicly confirmed at a named company |
| [11 Semantic caching](designs/11-semantic-caching.md) | Not publicly confirmed at a named company |
| [13 Voice agent](designs/13-voice-agent.md) | Not publicly confirmed; one report we found is on a site that blocks automated checks, so we left it out |
| [15 Fine-tuning platform and LoRA serving](designs/15-fine-tuning-platform-and-lora-serving.md) | Not publicly confirmed at a named company |

## Add a report

If you were asked one of these prompts, or a new one, open a PR that adds a row. Link a public source that anyone can read without logging in, give the role, date and format, and pick the evidence label honestly. See [CONTRIBUTING.md](CONTRIBUTING.md).

[Back to top](#where-these-prompts-are-asked)

---

<!-- landed-apply-cta -->
<table><tr><td>
<b>⚡ <a href="https://app.landed.jobs/signup?from=github&amp;cta=github-guide-apply&amp;item=ai-system-design-interview&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=github-ai-system-design-interview&amp;utm_content=guide-apply-file">Auto-apply to AI engineer jobs that match you →</a></b><br>
Upload your resume once. <a href="https://www.landed.jobs">landed</a> finds the roles that fit you and applies within hours of them going live, so you actually hear back.
</td></tr></table>
