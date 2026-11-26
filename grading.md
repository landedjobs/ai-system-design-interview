# How the AI system design round is graded

[Back to README](README.md) · [Answer framework](framework.md) · [Numbers to know](numbers.md) · [All designs](README.md#the-15-designs)

Last checked: 17 Nov 2026

Nobody outside a company sees its internal scorecard. What you can see is what employers publish about their own rounds, what prep sites claim, and what candidates report after the fact. This page keeps those three apart, because they are not equally reliable.

| Evidence type | What it means here | How much weight to give it |
|---|---|---|
| **Official** | The employer's own interview guide, careers page or engineering blog | Highest. It is what the company tells candidates. It is still a summary, not the internal rubric |
| **First-person** | One candidate describing their own round, usually on a prep site | One data point. Self-reported and unverified |
| **Second-hand** | A prep site's rubric or scoring weights, written by people outside the company | Useful for practice. Not evidence of any company's scorecard |

## Contents

- [What employers say they assess (official)](#what-employers-say-they-assess-official)
- [What prep sites claim (second-hand)](#what-prep-sites-claim-second-hand)
- [Official vs second-hand: the difference](#official-vs-second-hand-the-difference)
- [Hire vs no-hire signals](#hire-vs-no-hire-signals)
- [Case study: a correct-looking diagram that is not yet a design](#case-study-a-correct-looking-diagram-that-is-not-yet-a-design)
- [Failure modes, as reported](#failure-modes-as-reported)
- [How to use this page](#how-to-use-this-page)

## What employers say they assess (official)

Few employers publish anything about their AI or ML design round specifically. The official sources below cover system design or engineering interviews in general. Where a source is not about AI roles, the table says so.

| Employer | Source and date | Round it covers | What it says it assesses |
|---|---|---|---|
| Hinge Health | [Technical interview guidance](https://rnd.hingehealth.com/interviewing/technical) (official, page says last updated October 2026) | 60-minute system design for software engineers. Not AI-specific | Four areas. **System architecture:** service boundaries and data flows, and how components separate, "not just which components you choose". **Handling complexity:** reliability, performance and scaling under load, finding the core tensions yourself. **Design trade-offs:** say what you optimize and what you give up, then resolve it. **Communication:** clarifying questions first, treat the interviewer as a collaborator, narrate assumptions. The interviewer adds a new requirement mid-session to see whether you adapt rather than restart. Operations (detecting problems, degrading gracefully, recovering) count as much as the core architecture. The page says there is no single correct answer, and that extra concerns you raise can help but are not hidden pass/fail requirements |
| OpenAI | [Interview guide](https://openai.com/interview-guide/) (official, undated, read 17 Nov 2026) | All engineering interviews. No separate system design rubric is published | For engineering interviews it looks for "well-designed solutions to the challenge, high-quality code, optimal performance, and good test coverage", plus communication and collaboration. Rules on AI tools vary by interview: some formats allow them, some test independent problem solving without them, and the prep materials say which |
| Sierra | [The AI-native interview](https://sierra.ai/blog/the-ai-native-interview) (official engineering blog, 22 Apr 2026) | Whole engineering loop | Sierra replaced its coding phone screen with a system design interview, because getting a feature into production at scale is the harder problem. The onsite review covers technical judgment (data model, abstractions, extensibility) and the path to production. It says it hires for strengths and judges agency and scoping judgment. It does not publish the system design criteria themselves |
| Anthropic | [Guidance on candidates' AI usage](https://www.anthropic.com/candidate-ai-guidance) (official, last updated 10 Jul 2025) | All interviews | Not a grading rubric. Live interviews are done without AI help unless the interviewer says otherwise, because they want to see how you think in real time. Worth knowing before an AI design round there |

What none of these publish: a numeric scorecard, weights per area, or an AI-specific design rubric. If someone tells you "OpenAI weights evals at 20%", that is not from OpenAI.

Two official product docs are not interview rubrics, but they describe the engineering bar that AI design follow-ups often probe. We use them below as the "correction" side of the failure modes, not as evidence of how anyone grades:

- OpenAI, [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) (official docs, undated): combine metrics with human judgment, calibrate automated scoring against human evals, write scoped tests at every stage, and run evals on every change.
- Microsoft, [Design a secure multitenant RAG inferencing solution](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/secure-multitenant-rag) (official Azure Architecture Center, dated 19 Aug 2026): every retrieval request carries the tenant and user authorization filters, applied before grounding data reaches the model.

## What prep sites claim (second-hand)

These are rubrics written by prep sites. They are reasonable, and they agree with each other on most points. None of them shows a company's internal scorecard.

| Prep site | Source | Dimensions and weights it claims | Status |
|---|---|---|---|
| EngineersOfAI | [Evaluation Rubric](https://engineersofai.com/docs/break-into-ai/ml-system-design/design-rubric) (undated, read 17 Nov 2026) | Requirements and problem formulation 15%, data and features 20%, model architecture 20%, serving and infrastructure 15%, evaluation and monitoring 15%, communication and structure 15%. Each has strong hire, lean hire and no hire behaviors | Second-hand. Written for ML system design, aimed at MLE, AI engineer and MLOps roles. The weights are the site's, not any employer's |
| Interview Handbook | [ML System Design Interview Rubric](https://www.interviewhandbook.io/machine-learning/ml-interview-rubric) (undated, read 17 Nov 2026) | Problem understanding 15%, ML formulation 20%, data and features 20%, model selection 20%, system design and scalability 15%, evaluation and iteration 10%. Five levels from strong no hire to strong hire | Second-hand. Classic ML design, not LLM-specific |

The two sites name the same six areas and give them different weights. That alone tells you the weights are editorial.

## Official vs second-hand: the difference

| | Official (employers) | Second-hand (prep sites) |
|---|---|---|
| Who wrote it | The company running the interview | People outside the company |
| Numbers and weights | None published | Percentages per dimension, which differ between sites |
| AI-specific content | Almost none. Hinge Health, OpenAI and Sierra describe general engineering or system design rounds | ML-specific (labels, leakage, offline vs online metrics), still mostly pre-LLM |
| What it stresses | Judgment, trade-offs you defend, adapting to new requirements, operations, communication | Coverage of every stage of an ML pipeline |
| Says there is one right answer? | No. Hinge Health says so outright | Implies a checklist |
| How to use it | As the real target | As a practice checklist and for self-scoring |

The overlap is real: both reward clarifying before drawing, justified trade-offs, thinking about failure, and clear communication. The gap is that official sources grade judgment on a problem with no single right answer, while prep rubrics read like coverage lists. If you cover every box and never defend a choice, the official criteria say you have not done the job.

## Hire vs no-hire signals

Each row names its source. Rows marked **Editorial** are our synthesis: they combine an official engineering doc with a reported interview, and no employer has published them as a grading rule.

| Area | Hire signal | No-hire signal | Source |
|---|---|---|---|
| Scoping | Asks questions that change the design, pins down constraints before touching the board | Starts drawing boxes immediately | Official: [Hinge Health](https://rnd.hingehealth.com/interviewing/technical). Second-hand: [EngineersOfAI](https://engineersofai.com/docs/break-into-ai/ml-system-design/design-rubric) |
| Architecture | Clear service boundaries and data flows; explains why components are separated | A list of components or tool names with no flow | Official: [Hinge Health](https://rnd.hingehealth.com/interviewing/technical) |
| Trade-offs | Says what it optimizes and what it gives up, then picks and defends | Names a tension and moves on, or presents one option with no alternatives | Official: [Hinge Health](https://rnd.hingehealth.com/interviewing/technical). Second-hand: [Interview Handbook](https://www.interviewhandbook.io/machine-learning/ml-interview-rubric) |
| Adapting | Folds a new requirement into the existing design | Starts over when the requirement changes | Official: [Hinge Health](https://rnd.hingehealth.com/interviewing/technical) |
| Operations and failure | Covers detection, graceful degradation and recovery, not just the happy path | Assumes the system never fails | Official: [Hinge Health](https://rnd.hingehealth.com/interviewing/technical). Second-hand: [Interview Handbook](https://www.interviewhandbook.io/machine-learning/ml-interview-rubric) |
| Engineering quality | Well-designed solution with attention to performance | Works only in the abstract | Official: [OpenAI interview guide](https://openai.com/interview-guide/) (all engineering interviews) |
| Data discipline | Addresses labels, leakage, freshness, and features that exist at serving time | Assumes perfect data; features not computable in production | Second-hand: [EngineersOfAI](https://engineersofai.com/docs/break-into-ai/ml-system-design/design-rubric), [Interview Handbook](https://www.interviewhandbook.io/machine-learning/ml-interview-rubric) |
| Model choice | Starts with a baseline and justifies added complexity | Picks the most complex model with no reason | Second-hand: [EngineersOfAI](https://engineersofai.com/docs/break-into-ai/ml-system-design/design-rubric), [Interview Handbook](https://www.interviewhandbook.io/machine-learning/ml-interview-rubric) |
| Evals | Offline and online evals, automated scoring calibrated against human labels, a gate on every change | "It seems to work", or automated metrics treated as truth | **Editorial.** Built on [OpenAI eval best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) (official docs, not a rubric) and the [American Express account](#case-study-a-correct-looking-diagram-that-is-not-yet-a-design) (first-person) |
| Access control in RAG | Tenant and user filters applied at retrieval, before text reaches the model | Retrieval diagram with no answer to "who can see this?" | **Editorial.** Built on [Microsoft's multitenant RAG guide](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/secure-multitenant-rag) (official docs) and the American Express account (first-person) |
| Product judgment | Finds a problem specific to the user and defends why it is worth building | Generic use cases the interviewer has heard many times | Official: [Sierra blog](https://sierra.ai/blog/the-ai-native-interview) (judgment, scoping). First-person: [Sierra APX account](https://experiences.toptechtransition.com/e/sierra-ai-interview-67fe22) |
| Communication | Thinks out loud, checks in, treats the interviewer as a collaborator | Monologue; ignores interviewer signals | Official: [Hinge Health](https://rnd.hingehealth.com/interviewing/technical), [OpenAI interview guide](https://openai.com/interview-guide/). Second-hand: [EngineersOfAI](https://engineersofai.com/docs/break-into-ai/ml-system-design/design-rubric) |

Our own weak / solid / strong rubric for practice is in [framework.md](framework.md#how-the-round-is-scored). It is also representative, not any company's internal rubric.

## Case study: a correct-looking diagram that is not yet a design

**Source:** [Designing a RAG System Pipeline, American Express AI Engineer System Design](https://www.screna.ai/experience/518bde68-3f34-4b1b-a689-73790359a832) on Screna AI. First-person, self-reported, dated May 2026 on the page, senior AI engineer, onsite system design round. The candidate's full notes need a free account; we used only the public part. The page's "AI hints" are generated by the site and are not part of the candidate's account, so we ignore them.

**What was reported.** A 30-minute round on one prompt: design a RAG system over a corporate document corpus, from ingestion to generation, including evaluation and operations. The follow-ups covered multi-tenant access control, chunking, evaluating faithfulness and answer quality, and keeping the index fresh as documents change or are deleted. The candidate says they spent too long on chunking and not enough on access control. On access control they wrote: "Fumbled this a bit." On evaluation: "I went straight to automated metrics and the interviewer asked about human eval too."

**Why it matters.** A plausible retrieval pipeline does not show that the right user sees the right documents, or that the final answer deserves trust. Those were the two follow-ups that went badly. Both have concrete answers in official docs:

- **Access control.** Microsoft's guide says every retrieval request carries a tenant discriminator and user-level authorization filters, applied before grounding data goes to the model ([source](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/secure-multitenant-rag)). Worked answer: [design 02](designs/02-enterprise-search-with-permissions.md).
- **Evaluation.** OpenAI's eval guide says to combine metrics with human judgment and to calibrate automated scores against human evals ([source](https://developers.openai.com/api/docs/guides/evaluation-best-practices)). Worked answer: [design 08](designs/08-eval-pipeline-and-regression-gating.md).

**What it does not show.** This is one candidate's account. The page does not report a result, and it is not evidence that American Express rejects anyone for this.

## Failure modes, as reported

Each failure links to a source we opened. Candidate accounts are first-person and unverified; we note the role and round, because several are not AI engineer roles or not system design rounds. The general list of failure modes is in the [README](README.md#common-failure-modes).

| Failure | What was reported | Source and evidence type | Correction |
|---|---|---|---|
| Diagram without authorization or human eval | Plausible RAG pipeline; fumbled multi-tenant access control; went to automated metrics before human evaluation | [American Express, Screna AI](https://www.screna.ai/experience/518bde68-3f34-4b1b-a689-73790359a832). First-person, May 2026, senior AI engineer, system design | After drawing the data path, ask who may see each artifact and who decides whether an answer is good. Filter at retrieval ([Microsoft](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/secure-multitenant-rag)); calibrate automated scoring against humans ([OpenAI](https://developers.openai.com/api/docs/guides/evaluation-best-practices)). See [design 02](designs/02-enterprise-search-with-permissions.md) and [design 08](designs/08-eval-pipeline-and-regression-gating.md) |
| Questions that read as needing hand-holding | Candidate says questions that made them seem to need a lot of guidance caused them to fail one round | [Palantir FDE, Top Tech Transition](https://experiences.toptechtransition.com/e/palantir-forward-deployed-engineer-interview-6b1d4a). First-person, interviewed Mar 2025, mid-level forward deployed engineer, rejected. The failed round was a learning round, not system design | Hinge Health officially values clarifying questions ([source](https://rnd.hingehealth.com/interviewing/technical)), so the fix is not "ask less". Ask questions that change a decision, state a reasonable assumption when the answer is not available, and keep moving |
| Wrong frame for decomposition | Candidate treated the decomposition round as a consulting case; the round was about turning a messy problem into data and logic while bringing the interviewer along | [Palantir Deployment Strategist, Aced](https://www.aced.io/experiences/palantir-forward-deployed-engineer-interview-414e04). First-person, submitted about three months before 17 Nov 2026, deployment strategist (not an engineering role), got an offer | Break the problem into data, logic and steps you can check. Narrate so the interviewer follows each step |
| Generic product answer | Candidate proposed support and recommendations for a streaming-service AI agent; the interviewer pushed past those as ideas already seen | [Sierra APX, Top Tech Transition](https://experiences.toptechtransition.com/e/sierra-ai-interview-67fe22). First-person, interviewed Nov 2025, entry-level APX (rotational PM and engineering), product design round, result pending | Find the user's distinctive problem and defend why it should exist. Sierra's own blog says it judges agency and scoping ([source](https://sierra.ai/blog/the-ai-native-interview)) |
| Preparing for the wrong round | Loop was coding, system design, debugging a large repo and a hiring-manager round, at the same bar as software engineering | [Scale AI FDE, Aced](https://www.aced.io/experiences/scale-ai-forward-deployed-engineer-interview-f232b4). First-person, submitted about three months before 17 Nov 2026, forward deployed engineer, got an offer | Ask the recruiter what each round covers. Prepare distributed systems and debugging as well as LLM patterns |
| Tool-name architecture | Not a reported candidate failure. Hinge Health says it grades how you separate components, not just which ones you choose | [Hinge Health](https://rnd.hingehealth.com/interviewing/technical). Official | Trace one request, and one update or deletion, end to end. See [design 01](designs/01-rag-over-100m-documents.md) |
| Modeling without data discipline | Not a reported candidate failure. Prep rubrics list missing labels, leakage and features not available at serving time as no-hire signals | [EngineersOfAI](https://engineersofai.com/docs/break-into-ai/ml-system-design/design-rubric), [Interview Handbook](https://www.interviewhandbook.io/machine-learning/ml-interview-rubric). Second-hand | Say where each label comes from and what data exists at prediction time. See [design 14](designs/14-recommendations-with-llm-reranking.md) |
| "RAG fixes hallucination" | Not a reported candidate failure. Retrieval misses and unsupported answers are different faults | [OpenAI eval best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) (official docs: write scoped tests at every stage) | Test retrieval separately from generation and citations. See [design 01](designs/01-rag-over-100m-documents.md) |
| One LLM judge treated as truth | Not a candidate failure; a production example. Ada's judge preferred a baseline that gave up over a candidate that asked a needed clarifying question | [Ada, Delta evaluation](https://www.ada.cx/labs/research/delta-evaluation-production-replay-pipeline/). Official engineering write-up, Nov 2025 to Apr 2026 | Calibrate the judge against expert labels and read the disagreements. See [design 08](designs/08-eval-pipeline-and-regression-gating.md) |
| Unbounded retries and agent loops | Not a candidate failure. OpenAI lists incorrect tool arguments and circular handoffs among agent edge cases. LiteLLM does not retry a stream after content has reached the caller unless you turn on a specific continuation setting | [OpenAI eval best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) (official docs), [LiteLLM: retries, fallbacks and cooldowns](https://docs.litellm.ai/docs/router/learn/reliability) (official docs) | Bound steps, retries, deadlines and spend; define when to escalate. See [design 03](designs/03-customer-support-agent.md) and [design 07](designs/07-llm-gateway.md) |
| Best-case latency presented as a promise | Not a candidate failure. ElevenLabs says time to first audio sums the whole pipeline (capture, transcription, LLM, synthesis, playback), so it is always above any one model's latency | [ElevenLabs, voice agent latency optimization](https://elevenlabs.io/blog/voice-agent-latency-optimization). Official vendor blog, published 23 Jun 2026, updated 16 Nov 2026 | Budget the user-visible path, including network, queues and the tail. See [design 13](designs/13-voice-agent.md) |

A good mock interviewer keeps asking three things: what assumption makes this work, what happens when it is wrong, and how would you know. Every failure above is a missing answer to one of them.

## How to use this page

1. **Aim at the official criteria.** Judgment, defended trade-offs, adapting to a new requirement, operations, communication.
2. **Use the prep rubrics to self-score.** Score each area 1 to 5 after a [cold design](README.md#how-to-study-with-this-repo). Your weakest area is your next study topic.
3. **Rehearse the two follow-ups the Amex candidate missed.** For every design, answer "who is allowed to see this?" and "who decides the answer is good?" before the interviewer asks.
4. **Check the round format with your recruiter.** Company pages in [awesome-ai-engineer-interview](https://github.com/landedjobs/awesome-ai-engineer-interview) cover individual loops, for example [OpenAI](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/openai.md), [Sierra](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/sierra.md) and [Scale AI](https://github.com/landedjobs/awesome-ai-engineer-interview/blob/main/company/scale.md).

[Back to top](#how-the-ai-system-design-round-is-graded)

---

<!-- landed-apply-cta -->
<table><tr><td>
<b>⚡ <a href="https://app.landed.jobs/signup?from=github&amp;cta=github-guide-apply&amp;item=ai-system-design-interview&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=github-ai-system-design-interview&amp;utm_content=guide-apply-file">Auto-apply to AI engineer jobs that match you →</a></b><br>
Upload your resume once. <a href="https://www.landed.jobs">landed</a> finds the roles that fit you and applies within hours of them going live, so you actually hear back.
</td></tr></table>
