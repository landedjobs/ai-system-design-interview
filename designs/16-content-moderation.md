# Design content moderation with calibrated cascades and human appeals

[All designs](../README.md#the-15-designs) · [Answer framework](../framework.md) · [Numbers to know](../numbers.md)

**Asked at:** OpenAI (ML engineer, senior, onsite design round, Jul 2026, first-person, [source](https://www.screna.ai/experience/0d0e2067-1431-4c4e-9392-0a5b898ea6a9)) · [all reports](../where-asked.md)

**Difficulty:** Hard · **Key trade-off:** harmful content missed vs wrongful removals vs human review load · **Round length:** 45 min

Last checked: 17 Nov 2026

> All numbers here are back-of-envelope estimates with the assumptions written out. Swap in the interviewer's numbers and redo the math out loud. That is the skill being tested.

## Problem statement

"Design the moderation system for a social app where people post text, images and short videos. It should catch policy violations at upload time and later, use automated and human review, and let users appeal." (Representative prompt.)

**Reported interview evidence.** An anonymous candidate on Screna AI reports an OpenAI onsite design round for a senior ML engineer role in July 2026. In their account the task was to build detection and moderation for harmful videos at platform scale: several violation types, scanning both at upload and after the fact, automated plus human review, few errors in either direction, appeals, and an audit trail ([source](https://www.screna.ai/experience/0d0e2067-1431-4c4e-9392-0a5b898ea6a9)). This is one first-person report for an ML engineer role, not an AI engineer role, and OpenAI has not published it. Treat it as "this happened once".

**Reference design assumptions.** Everything below (traffic, thresholds, budgets) is our assumption, not something the report says.

The interviewer is not asking for a better classifier. They want to see you turn policy into actions under unequal error costs: a missed child-safety violation and a wrongly removed cooking video are not the same mistake. Strong answers name a cascade (cheap checks on everything, expensive checks on a few), explain how scores become calibrated probabilities, set thresholds per category from costs and reviewer capacity, and close the loop with appeals that feed labels back.

## Clarifying questions

| Question | Why it matters | Assumption for this answer |
|---|---|---|
| Which policy categories, and how severe is each? | Thresholds and actions differ by category | ~12 categories in 3 severity tiers: severe (child safety, violent extremism), high (hate, graphic violence, self-harm), standard (spam, nudity in the wrong place, harassment) |
| Which modalities and languages? | Model choice, cost | Text, images, video up to 3 min with audio. 20 languages, 70% of volume in 5 |
| What actions exist besides remove? | Lets you avoid all-or-nothing calls | Remove, restrict reach, age-gate, label, hold for review, allow, account strike |
| Must content wait for a decision before it is public? | Latency budget and user experience | Text and images: decided inline. Video: public to the uploader at once, limited reach until stage 2 finishes |
| Is there a legal duty to explain and allow appeals? | Audit and appeal design | Yes. Assume EU users, so each decision needs a statement of reasons |
| How many human reviewers, and in which languages? | Caps how much traffic can go to people | ~2,500 reviewer-hours/day, covering the top 10 languages in-house plus a vendor for the rest |
| Do we rescan old content when policy changes? | Retroactive scanning cost | Yes, for the last 12 months, by category |

## Requirements

**Functional**
- Screen every new post, comment, image and video against the current policy version.
- Match known violating media by hash before any model runs.
- Route uncertain or high-severity items to an LLM judge and then to human reviewers.
- Apply a graded action and record the policy clause, policy version, model versions and scores behind it.
- Rescan stored content when policy changes or new known-bad hashes arrive.
- Send the user a notice with reasons and an appeal path. A different reviewer handles the appeal.
- Feed reviewer and appeal outcomes back into labels, calibration and thresholds.

**Non-functional (targets, not measured)**
- Text and image inline check p95 under 150 ms. Video first decision within 30 s of upload finishing.
- Severe-tier human review within 1 hour. Other tiers within 24 hours. Appeals within 72 hours.
- Precision of automatic removals at or above 98% per category, measured by blind audit.
- Prevalence of violating views (share of views that land on violating content) tracked weekly per category.
- Every decision reproducible from the audit log: input hash, versions, scores, thresholds, reviewer.

## Back-of-envelope estimates

All estimates.

**Load**
1. 200M text items/day (posts and comments) ≈ **2,300/s** average, ~7,000/s at a 3x peak.
2. 20M images/day ≈ **230/s**.
3. 2M videos/day, average 60 s ≈ **23/s**, ~70/s at peak.

**Stage 1: cheap screening on everything (self-hosted GPUs)**
1. Text: one multi-label encoder (~100M to 400M params) with a 128-token window. 200M × 128 ≈ 25.6B tokens/day. At ~50k tokens/s per GPU that is 512,000 GPU-seconds ≈ **142 GPU-hours/day**.
2. Images: ~2 ms per image on a GPU classifier. 20M × 2 ms = 40,000 GPU-seconds ≈ **11 GPU-hours/day**.
3. Video frames: sample 1 frame/s. 2M × 60 = 120M frames × 2 ms ≈ **67 GPU-hours/day**.
4. Video audio: 2M minutes ≈ 33,000 audio-hours/day. Speech-to-text at ~100x real time per GPU ≈ **333 GPU-hours/day**.
5. Total ≈ 553 GPU-hours/day ≈ 23 GPUs on average. Plan 60 to 70 for peak and headroom.
6. Lambda's on-demand list price was $1.29/hour for an A10 and $4.69/hour per GPU for an 8x H100 SXM instance when we checked on 17 Nov 2026 ([Lambda pricing](https://lambda.ai/pricing)). So stage 1 costs roughly **$700 to $2,600/day**.

Speech-to-text is the largest stage 1 line, not the classifiers. Say that out loud. It is why you might only transcribe audio for videos the frame model or the router flags.

**Stage 2: LLM judge on the uncertain band (text)**
1. Assume 2% of text lands between thresholds: 4M items/day.
2. Each call: ~1,500 tokens of policy text plus ~500 tokens of content and context in, ~150 tokens out.
3. Input 4M × 2,000 = 8B tokens. Output 4M × 150 = 0.6B tokens.
4. On 17 Nov 2026 OpenAI listed a small model (gpt-6-luna) at $0.10 input and $0.50 output per 1M tokens, and a mid model (gpt-6.1-terra) at $1 and $5 ([OpenAI pricing](https://developers.openai.com/api/docs/pricing)).
5. Small model: 8,000 × $0.10 + 600 × $0.50 = **~$1,100/day**. Mid model: **~$11,000/day**.
6. The 1,500-token policy prefix is the same on every call, so prompt caching cuts most of it. Batch pricing halves it again for items that can wait.
7. The same small-model judge on all 200M text items: 400B input and 30B output tokens ≈ **$55,000/day**, about 50x the cascade. That number is the case for the cascade.

**Stage 2 for video (multimodal model)**
1. TikTok's published cascade reports that its lightweight router cut 97.5% of traffic before the multimodal model ([Wang et al., ACL 2025](https://aclanthology.org/2025.acl-industry.62/)). Assume a similar 2.5% pass-through here: 50k videos/day.
2. ~8 frames plus a transcript ≈ 9K tokens per video: 450M tokens/day. Even at mid-model prices that is ~$450/day.

**Per 1,000 automated text checks**
1. Text GPU share: 142 GPU-hours × $1.29 to $4.69 ≈ $180 to $670/day. Plus the ~$1,100 judge.
2. ~$1,300 to $1,800/day ÷ 200,000 (thousands of items) ≈ **under 1 cent per 1,000 checks**.

**Human review: the real cost**
1. Text to humans: 0.05% of 200M = 100k items × 30 s ≈ 830 reviewer-hours.
2. Images: 0.2% of 20M = 40k × 20 s ≈ 220 hours.
3. Video: 20k (40% of the 50k the multimodal model sees) × 3 min ≈ 1,000 hours.
4. Appeals: assume 1M automated actions/day, 2% appealed = 20k × 60 s ≈ 330 hours.
5. Total ≈ **2,400 reviewer-hours/day**, close to the capacity assumed above.
6. Every extra 1% of text sent to humans adds 2M × 30 s ≈ 16,700 reviewer-hours/day. The threshold is a staffing decision.

**Storage**
1. Decision log: ~222M items/day × ~1 KB ≈ 220 GB/day, ~80 TB/year.
2. Video scene embeddings for rescans: 2M videos × 10 scenes × 768 dims × 2 bytes ≈ 30 GB/day, ~11 TB/year.
3. Perceptual hashes: 256 bits (32 bytes) per image, so 20M images ≈ 640 MB/day.

## Architecture

```mermaid
flowchart LR
    UP["Upload or post"] --> PRE["Preprocess: transcode, frames, OCR, speech-to-text"]
    UP --> HASH["Hash match: known-bad lists"]
    HASH -->|"match"| DEC["Policy decision service"]
    PRE --> S1["Stage 1: category classifiers + router"]
    S1 --> CAL["Calibrators per category and language"]
    CAL --> DEC
    DEC -->|"uncertain or severe"| S2["Stage 2: LLM or multimodal judge"]
    S2 --> DEC
    DEC -->|"review band"| HQ["Human review queues by severity"]
    HQ --> DEC
    DEC --> ACT["Enforcement: remove, restrict, label, allow"]
    ACT --> NTC["Notice with reasons"]
    NTC --> APP["Appeals queue: different reviewer"]
    APP --> ACT
    POL[("Versioned policy + thresholds")] --> DEC
    POL --> S2
    ACT -.-> LOG[("Audit log: versions, scores, reviewer")]
    HQ -.-> LBL[("Labels and adjudications")]
    APP -.-> LBL
    LBL -.-> EV["Eval, recalibration, retraining"]
    EV -.-> POL
    STORE[("Stored embeddings + hashes")] --> RESCAN["Retroactive rescan jobs"]
    RESCAN --> DEC
```

## Component walkthrough

**Data flow.** One item, end to end:
1. Upload. The item gets an ID and a content hash. Exact duplicates reuse the earlier decision.
2. Hash match. Perceptual hashes (PDQ for images, TMK+PDQF or vPDQ for video) are checked against known-bad lists. Meta open-sourced these hashers and a hash-match-action service in [ThreatExchange](https://github.com/facebook/ThreatExchange). A match on a severe list is actioned at once and still logged for audit.
3. Preprocess. Video is transcoded, frames are sampled, on-screen text goes through OCR, audio goes through speech-to-text. Text inside images is the most common way around a text-only filter.
4. Stage 1. Category classifiers score the item. Scores go through per-category calibrators.
5. Decision service. Plain code reads the calibrated scores, the item's reach, the account's history and the current threshold table. It returns allow, act, judge or review.
6. Stage 2. The judge reads the policy clause for the flagged category and the item, and returns a label and a probability.
7. Human review for the review band and for severe-tier items the judge cannot clear.
8. Enforcement and notice. The action is applied, the user gets reasons, and the log gets every version and score.
9. Appeal. A second reviewer, who did not see the first decision, decides. The outcome goes to the label store.

**Model choices: cheap first, smart in the middle, people last.**

| Stage | Model | Sees | Why |
|---|---|---|---|
| 0 | Hash lists | All media | Near-zero cost, exact for known content. Useless for anything new |
| 1 | Small encoders per modality, multi-label over categories | All items | Fast and cheap. Retrain per category. OpenAI's moderation paper describes this kind of system, including taxonomy design, labeling instructions and active learning for rare events ([Markov et al.](https://arxiv.org/abs/2208.03274)) |
| 1 (video) | Embedding router against a bank of known-bad "seed" examples | All videos | The TikTok cascade uses this. It needs no labeled data and adapts when you add seeds ([Wang et al.](https://aclanthology.org/2025.acl-industry.62/)) |
| 2 | LLM or multimodal LLM that reads the written policy | ~2% of text, ~2.5% of video | Handles context, sarcasm, counter-speech and new policy wording. Open-weight policy-following classifiers exist: Llama Guard ([paper](https://arxiv.org/abs/2312.06674)), ShieldGemma ([paper](https://arxiv.org/abs/2407.21772)) and OpenAI's gpt-oss-safeguard, which takes your written policy as input and is Apache 2.0 licensed ([model card](https://huggingface.co/openai/gpt-oss-safeguard-20b)) |
| 3 | Trained human reviewers | ~0.05% to 1% by modality | Final call on the hard and the severe. Their labels train everything above |

A managed option for a first version: OpenAI's moderation endpoint takes text and images, does not classify audio, and is free to use per its docs as of 17 Nov 2026 ([OpenAI moderation guide](https://developers.openai.com/api/docs/guides/moderation)). Its categories will not match your policy exactly, so treat it as one input signal, not your policy.

The TikTok paper reports that its fine-tuned multimodal model beat its traditional classifier by 66.5% on F1 using 2% of the fine-tuning data, and that the cascade ran at 1.5% of the compute of sending everything to the multimodal model ([Wang et al.](https://aclanthology.org/2025.acl-industry.62/)). Those are one company's numbers on its own data. Quote them as evidence that the pattern works, not as what you will get.

**Policy is data, not prompt text.** The policy lives in a versioned store: categories, clause text, examples, severity, allowed actions. The judge prompt is built from it. The decision service reads thresholds from it. Every log line carries the policy version. When legal changes a clause, you ship a new version, shadow it, and rescan. Retrieved precedent examples can help the judge, but the clause text is the authority, not the nearest example.

**Calibration and thresholds.** This is the part most candidates skip.

1. *Calibrate first.* Raw scores from modern neural networks are often poorly calibrated. Guo et al. found temperature scaling, a one-parameter fix, works well on most datasets ([paper](https://arxiv.org/abs/1706.04599)). Fit one calibrator per category, and per language where you have the data, on a held-out labeled set. Isotonic regression is the other common choice when you have more labels. For the judge, use the probability of the label token (the TikTok paper uses token probabilities as its confidence score), then calibrate it the same way. Do not trust a model's stated confidence in prose.
2. *Recalibrate on every model change.* OpenAI's moderation docs say custom policies built on its category scores may need recalibration as the underlying model is upgraded ([source](https://developers.openai.com/api/docs/guides/moderation)). The same is true of your own models.
3. *Set the review threshold from costs.* Act or review when p × C_miss > (1 − p) × C_wrong, so the cut-off is p > C_wrong / (C_wrong + C_miss). If a severe-tier miss costs 50x a wrongful removal, review anything above 1/51 ≈ 2%. For spam, where the two costs are about equal, the cut-off is 50%.
4. *Set the auto-action threshold from a precision target.* On the calibration set, pick the lowest score where precision of removals stays at or above 98% for that category. Between the two thresholds is the review band.
5. *Check capacity.* Multiply the share of traffic in each band by volume and reviewer seconds per item. If the review band needs more hours than you have, you cannot just lower the threshold. Either add a stage 2 judge to shrink the band, use softer actions (restrict reach, age-gate) inside it, or accept more misses in lower-severity categories and say so.
6. *Weight by reach.* An item with 10 views and one with 10M views and the same score are not the same risk. Sort the review queue by severity × predicted reach × time in queue.

Thresholds live in config, change through review, and roll out like code: shadow first, then a share of traffic.

**Human review.** Queues per severity tier, language and modality. Insert known-answer items (about 5%) to measure reviewer accuracy. Double-review a sample to measure agreement. Reviewers see the policy clause and the model's evidence (the frames, the transcript span), not just the score. Limit exposure time for severe-tier queues and blur by default.

**Appeals.** The notice tells the user which rule, which action, and whether the decision was automated. The EU's Digital Services Act requires platforms to send these statements of reasons to a public database, which tracks fully automated decisions separately ([DSA Transparency Database](https://transparency.dsa.ec.europa.eu/)). The Santa Clara Principles ask platforms to report appeal counts and reversals, including for content first flagged by automated detection ([source](https://santaclaraprinciples.org/)). So log the stage that made each decision, and report the reversal rate per stage. An appeal goes to a reviewer who did not make the first call. Appeal outcomes are biased labels (only people who disagree appeal), so use them to find errors, and use blind random audits to measure them.

**Retroactive scanning.** Three triggers: a new known-bad hash, a policy change, a new model. Hashes are cheap: match new hashes against stored hashes. For policy or model changes, do not re-run the full stage 1 on a year of video. Score the stored scene embeddings with a new linear head or with new router seeds, then send only the hits through stage 2. Run rescans on separate capacity so they never slow down uploads.

**Latency and cost budgets.**

| Path | Budget (target) | Where it goes |
|---|---|---|
| Text inline, p95 | 150 ms | Hash and blocklist ~5 ms, encoder ~30 ms with batching wait, calibrator and decision ~5 ms, network ~20 ms. ~60 ms of headroom |
| Text in the judge band | 1 to 3 s, async | Item visible only to its author until the judge returns |
| Image inline, p95 | 200 ms | Hash ~5 ms, OCR and classifier ~100 ms |
| Video first decision | 30 s after upload | Runs during transcoding. Limited reach until done |
| Severe human review | 1 hour | Priority queue, 24/7 staffing for the top languages |
| Cost per 1,000 text checks (automated) | Under 1 cent | From the estimates above |
| Human review | ~2,400 reviewer-hours/day | Budget it in hours. It is the biggest line |

## Data and eval plan

Evaluate each stage and the whole system. Build the eval set the way the [eval-harness build guide](https://github.com/landedjobs/ai-engineer-portfolio-projects/blob/main/guides/06-eval-harness.md) describes: versioned cases, code checks where an exact answer exists, model graders checked against human labels. Gate every model, prompt, policy and threshold change through it, see [design 08](08-eval-pipeline-and-regression-gating.md).

| Layer | Metric | How you get labels |
|---|---|---|
| Stage 1 classifiers | PR-AUC, precision at the auto-action threshold, recall at the review threshold, per category, language and modality | Expert-labeled set stratified by category, plus active-learning samples near the thresholds |
| Calibration | Expected calibration error and a reliability curve per category | Same held-out set, never the training data |
| Router (video) | Recall of violating videos at the chosen pass-through rate | Random sample of videos the router dropped, reviewed blind |
| Judge | Agreement with expert reviewers, reported as true positive and true negative rate separately, per category | 200 to 500 adjudicated items per category, refreshed monthly |
| Humans | Accuracy on known-answer items, agreement between reviewers | Gold items inserted in queues |
| End to end | Prevalence of violating views, wrongful removal rate, time to action | Weekly random sample of viewed content, labeled blind. This is the only way to measure misses |
| Appeals | Appeal rate and reversal rate per category and per deciding stage | Appeals queue outcomes |
| Adversarial | Catch rate on obfuscated content: text in images, misspellings, audio-only violations, edited re-uploads | Red-team set, grown from real evasions |
| Fairness | Wrongful removal rate by language and dialect | Stratified audit sample |

A single accuracy number hides everything that matters. Report precision and recall per category at the operating point, next to the reviewer-hours that operating point costs.

## Trade-offs

| Decision | Option A | Option B | When to pick which |
|---|---|---|---|
| Screening | LLM judge on everything | Cascade: cheap classifiers, judge on the uncertain band | Cascade at any real volume. Judge-on-everything only at small scale or for a new category with no training data yet |
| Stage 1 model | One multi-label model | One model per category | Multi-label for cost. Split out a category when it needs its own release cadence or data |
| Severe-tier misses | Lower thresholds, more review | Keep thresholds, accept misses | Lower thresholds for severe tiers and pay in reviewer-hours. Never trade severe recall for cost |
| Actions | Remove or allow | Graded (restrict reach, label, age-gate) | Graded. Softer actions in the uncertain band cut harm without the cost of a wrongful removal |
| Video publishing | Hold until decided | Publish with limited reach | Limited reach for most uploads. Hold for accounts with recent strikes or for live streams that match a known-bad seed |
| Judge | Hosted API | Self-hosted open-weight model | API to start. Self-host when volume is steady, data cannot leave, or you need to fine-tune on your policy |
| Policy change | Retrain classifiers | Update the judge's policy text | Update the judge at once, retrain stage 1 in the background, rescan with the judge until stage 1 catches up |
| Appeal labels | Train on appeal outcomes | Use only for finding errors | Use them to find errors. Measure with blind random audits, because appeals are self-selected |

## Failure modes and mitigations

| Failure | Symptom | Mitigation |
|---|---|---|
| Adversarial evasion | Text in images, leetspeak, slightly edited re-uploads | OCR and speech-to-text in preprocessing, perceptual hashes, red-team set from real evasions |
| Missing context | A clip looks fine frame by frame but is a violation in sequence or with audio | Scene-level models, transcript in the judge prompt, account history as a feature |
| Policy and model drift apart | New clause in force, models still enforce the old one | Policy version in every log line, judge reads the live policy, rescan on change |
| Silent miscalibration after an upgrade | Removals jump or drop overnight | Recalibrate before rollout, shadow mode, alerts on action-rate change per category |
| Review backlog | Severe items wait hours | Severity × reach priority, softer automatic actions while waiting, overflow vendor, capacity check before any threshold change |
| Language gaps | Wrongful removals cluster in one dialect | Per-language calibration and audits, reviewers who speak the language |
| Feedback loop on own mistakes | Model retrained on its own removals learns its bias | Train on blind audit labels and adjudicated reviews, keep a random audit stream |
| Router misses | Violating videos never reach stage 2 | Random sample of router drops reviewed blind, seed bank refreshed from reviewer finds. The TikTok paper names this risk as a limitation |
| Classifier outage | Checks skipped | Fail closed for high-risk accounts and severe-tier hash lists, fail to "limited reach" for the rest |

## Scaling to 10x

2B text items/day, 20M videos/day.
- **Speech-to-text** becomes ~3,300 GPU-hours/day. Transcribe only videos the frame model or router flags, or use a smaller speech model for screening.
- **Judge cost** rises to ~$11,000/day on the small model. Distill the judge's decisions into stage 1 to shrink the uncertain band, and move steady traffic to a self-hosted open-weight judge.
- **Human review** cannot scale 10x. Spend the growth on stage 2 and softer actions, so humans only see what models cannot settle. Track reviewer-hours per 1M items as a top metric.
- **Rescans** over 10x the history need an approximate nearest-neighbor index over stored embeddings, partitioned by time.
- **Model calls** go through a gateway for quotas, fallbacks and cost tracking per stage, see [design 07](07-llm-gateway.md).
- **Generated content.** If the platform adds AI generation, the same cascade screens prompts and outputs. The prompt-injection side is in [design 09](09-guardrails-and-prompt-injection-defense.md).

## What interviewers probe

Representative follow-ups.
- "How do you pick the threshold?" (Calibrate first. Then the cost formula for the review cut-off, a precision target for auto-action, and a reviewer-capacity check. Different per category.)
- "How do you know what you are missing?" (Random audit of viewed content gives prevalence. Appeals and user reports do not measure misses.)
- "Why not just run a big multimodal model on every video?" (Show the arithmetic. A router plus the judge on a few percent costs a small fraction.)
- "The policy team adds a new rule tomorrow. What happens?" (Judge reads the new clause at once, shadow, then rescan recent content, retrain stage 1 later.)
- "Your removal rate doubled overnight. Debug it." (Check model, calibrator, threshold and policy versions in the log. Then check for a real attack wave.)
- "How do appeals feed back without poisoning training data?" (Use reversals to find errors. Measure and train on blind audits and adjudicated labels.)
- "What would you never automate?" (Account bans for severe categories without a human, and anything with legal reporting duties, unless it is an exact hash match on a vetted list.)

## Companies that ask this

Representative list. These companies run large user-generated or AI-generated content surfaces, or the human review work behind them, so moderation is on-distribution for their loops. Only OpenAI has a public report of this prompt (see the top of this page). Each guide covers that company's actual rounds.
- [OpenAI](https://www.landed.jobs/resources/guides/openai-ai-interview-guide?utm_source=github&utm_medium=referral&utm_campaign=github-ai-system-design-interview&utm_content=design-16)
- [Meta](https://www.landed.jobs/resources/guides/meta-ai-interview-guide?utm_source=github&utm_medium=referral&utm_campaign=github-ai-system-design-interview&utm_content=design-16)
- [Scale AI](https://www.landed.jobs/resources/guides/scale-ai-ai-interview-guide?utm_source=github&utm_medium=referral&utm_campaign=github-ai-system-design-interview&utm_content=design-16)
- [Midjourney](https://www.landed.jobs/resources/guides/midjourney-ai-interview-guide?utm_source=github&utm_medium=referral&utm_campaign=github-ai-system-design-interview&utm_content=design-16)
- [Runway](https://www.landed.jobs/resources/guides/runway-ai-interview-guide?utm_source=github&utm_medium=referral&utm_campaign=github-ai-system-design-interview&utm_content=design-16)

## Further reading

- [Filter-And-Refine: A MLLM Based Cascade System for Industrial-Scale Video Content Moderation](https://aclanthology.org/2025.acl-industry.62/) (Wang et al., ACL 2025 Industry Track, TikTok). A router plus multimodal ranker cascade, with offline and online results.
- [A Holistic Approach to Undesired Content Detection in the Real World](https://arxiv.org/abs/2208.03274) (Markov et al., OpenAI). Taxonomy, labeling instructions, data quality and active learning for a production moderation classifier.
- [On Calibration of Modern Neural Networks](https://arxiv.org/abs/1706.04599) (Guo et al.). Why modern network scores are poorly calibrated, and temperature scaling as a simple fix.
- [Llama Guard: LLM-based Input-Output Safeguard for Human-AI Conversations](https://arxiv.org/abs/2312.06674) (Inan et al., Meta). An open model that classifies against a written taxonomy.
- [The Santa Clara Principles](https://santaclaraprinciples.org/). Notice, appeal and transparency practices for moderation, including automated decisions.

[Back to top](#design-content-moderation-with-calibrated-cascades-and-human-appeals)

---

<!-- landed-apply-cta -->
<table><tr><td>
<b>⚡ <a href="https://app.landed.jobs/signup?from=github&amp;cta=github-guide-apply&amp;item=ai-system-design-interview&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=github-ai-system-design-interview&amp;utm_content=guide-apply-file">Auto-apply to AI engineer jobs that match you →</a></b><br>
Upload your resume once. <a href="https://www.landed.jobs">landed</a> finds the roles that fit you and applies within hours of them going live, so you actually hear back.
</td></tr></table>
