# PiyAPI on BEAM

**Long-term memory at one and ten million tokens, under `mem0`’s published protocol**  
*PiyAPI Research — November 2026*

---

## Abstract

We evaluate **PiyAPI**, a long-term memory layer for AI assistants, on the two largest splits of **BEAM** (Tavakoli et al., ICLR 2026): **700 questions** over 35 conversations of about one million tokens each (**BEAM-1M**), and **200 questions** over 10 conversations of about ten million tokens each (**BEAM-10M**). We run `mem0`’s published BEAM protocol, its answer prompt, its rubric judge prompt, and its 0.5 pass rule, so every question can be set beside `mem0`’s own published result (commit `4b61c5d`).

- **Headline pass rates:** With `Claude Sonnet 5.5` reading PiyAPI’s context, **84.1%** of BEAM-1M questions pass (95% CI 81.3–86.7) and **80.5%** of BEAM-10M (74.5–85.4); `mem0` reports **70.1%** and **50.5%** with `gpt-5` as reader and judge. The smaller `Claude Haiku 5.5` reader passes **78.9%** and **74.0%**.
- **Output-budget estimate:** Counting as failed the re-asked answers that used more than the 4,096 tokens `mem0`’s reader had (an estimate rather than a run), Sonnet passes **81.1%** and **76.5%** (Haiku: **74.9%** and **68.0%**).
- **Question by question:** PiyAPI with Sonnet passes **137** BEAM-1M questions that `mem0` fails and fails **39** that `mem0` passes (exact McNemar *p* < 10⁻¹³), winning 29 of 35 BEAM-1M conversations and all 10 BEAM-10M ones.
- **Deterministic judge:** Scoring the **230** questions whose rubric names a value with one model-free deterministic judge (`value_judge.ts`) yields the same lead: **+14.5 points** on BEAM-1M and **+31.0** on BEAM-10M.
- **Scale & Retrieval:** From 1M to 10M tokens, PiyAPI’s pass rate falls **3.6 points** and `mem0`’s **19.6**. When every evidence turn reaches the reader, Sonnet passes **92.3%** of those BEAM-1M questions. Median prompt size is **5.4k tokens** on BEAM-1M and **7.5k** on BEAM-10M. Every context, answer, and verdict is released with checksums.

---

## Key Results Summary

| Dimension | Result |
|---|---|
| **Ahead of `mem0` at 1M tokens** | **84.1%** of 700 BEAM-1M questions pass with `Claude Sonnet 5.5` (95% CI 81.3–86.7), and an estimated **81.1%** within `mem0`’s 4,096 output tokens, against `mem0`’s published **70.1%** |
| **Further ahead at 10M tokens** | **80.5%** of 200 BEAM-10M questions pass, against `mem0`’s **50.5%** |
| **Smaller reader is enough** | `Claude Haiku 5.5` passes **78.9%** and **74.0%**, also above `mem0` with `gpt-5` |
| **Estimated at `mem0`’s output budget** | Counting re-asked answers >4,096 tokens as failed: Sonnet **81.1%** and **76.5%**, Haiku **74.9%** and **68.0%** |
| **Question by question** | BEAM-1M: **137** only PiyAPI passes vs. **39** only `mem0` (*p* < 10⁻¹³); BEAM-10M: **67 vs. 7**. Ahead in 29/35 BEAM-1M and 10/10 BEAM-10M conversations |
| **Not a judge effect** | One deterministic judge for both systems, 230 value questions: **+14.5 points** on BEAM-1M, **+31.0** on BEAM-10M |
| **Holds at scale** | From 1M to 10M tokens: **−3.6 points** for PiyAPI, **−19.6** for `mem0` |
| **Retrieval carries the answer** | When every evidence turn reaches the reader, **92.3%** of those BEAM-1M questions pass |
| **Lean context** | Median **5.4k tokens** per question on BEAM-1M and **7.5k** on BEAM-10M; `mem0` sends 200 memories |
| **No dataset annotations** | No reader sees the ability label, rubric, or answer fields. Two routing rules written on the dev split recognise ordering, summary, and “have I ever” questions by wording |
| **Generalises** | **84.7%** on the 33 BEAM-1M conversations outside the development split (`mem0`: **70.2%**) |
| **Fully auditable** | Every context, answer, and verdict released with checksums and `verify.py` |

---

## 1. Experimental Setup

### 1.1 Benchmark

| Property | Value |
|---|---|
| Splits | BEAM-1M and BEAM-10M (the two largest) |
| Conversations | 35 of ~1M tokens, and 10 of ~10M tokens |
| Questions | 700 and 200: 20 per conversation, 2 for each of 10 abilities |
| Rubric | 2,415 points on BEAM-1M and 621 on BEAM-10M (3.1 to 3.5 per question) |
| Scoring | Each point 0, 0.5, or 1; question score = mean; pass at ≥ 0.5 |
| Headline metrics | Pass rate (`mem0`’s headline) and mean rubric score (BEAM paper and most vendors) |

### 1.2 Systems Compared & Controls

| System | Retrieval | Answer Prompt | Reader | Judge |
|---|---|---|---|---|
| **PiyAPI + Sonnet 5.5** | PiyAPI’s context builder | `mem0`’s BEAM answer prompt | `Claude Sonnet 5.5` | `Claude Haiku 5.5`, `mem0`’s prompt |
| **PiyAPI + Haiku 5.5** | PiyAPI’s context builder | `mem0`’s BEAM answer prompt | `Claude Haiku 5.5` | `Claude Haiku 5.5`, `mem0`’s prompt |
| **PiyAPI + Haiku 5.5, PiyAPI prompt** | PiyAPI’s context builder | PiyAPI’s own `/ask` prompt | `Claude Haiku 5.5` | `Claude Haiku 5.5`, `mem0`’s prompt |
| **`mem0` (published)** | `mem0` platform, top 200 memories | `mem0`’s BEAM answer prompt | `gpt-5` | `gpt-5`, `mem0`’s prompt |

- **Held equal:** All 900 questions matched 1:1 by text; identical rubrics; `mem0`’s answer prompt (all headline arms), judge prompt, point scoring, and 0.5 pass rule; zero dataset annotations in any prompt.
- **Different:** Reader (`Claude Sonnet/Haiku 5.5` vs. `gpt-5`); judge (`Claude Haiku 5.5` vs. `gpt-5`, removed in Section 3.3); retrieval; output budget (PiyAPI: 2,500 tokens, re-asked with 12,000 on cap; `mem0`: 4,096 tokens); run dates (PiyAPI 18 Nov 2026; `mem0` 26 and 31 Mar 2026).
- **PiyAPI’s context:** Stored as one memory per turn dated by conversation time anchors, with no LLM call at write time. Context is built in memory by `benchmarks/harness/beam_lean_recall.ts` using PiyAPI’s product context builder, per-turn vector search (`bge-small` local embeddings), and in-memory BM25.

---

## 2. Abilities

| Ability | What It Tests |
|---|---|
| Abstention | Recognising that the conversation does not contain the answer |
| Contradiction resolution | Noticing that the user said two incompatible things, and asking which holds |
| Event ordering | Putting events or topics in the order they came up |
| Information extraction | Recalling specific names, numbers, versions, and dates |
| Instruction following | Honouring a standing instruction the user gave earlier |
| Knowledge update | Answering with the newest value after the user changed it |
| Multi-session reasoning | Combining facts spread across separate parts of the conversation |
| Preference following | Tailoring an answer to the preferences the user stated |
| Summarization | Summarising what the conversation covered on a topic |
| Temporal reasoning | Computing dates and durations from what was said |

---

## 3. Results

### 3.1 Answer Accuracy
*(Pass rates carry 95% Wilson intervals; mean scores carry 95% bootstrap intervals, 10,000 resamples.)*

| System | BEAM-1M Passed | BEAM-1M Mean Score | BEAM-10M Passed | BEAM-10M Mean Score |
|---|---|---|---|---|
| **PiyAPI + Sonnet 5.5** | **589 / 700 (84.1%, 81.3–86.7)** | **0.749 (0.725–0.771)** | **161 / 200 (80.5%, 74.5–85.4)** | **0.689 (0.639–0.738)** |
| PiyAPI + Haiku 5.5 | 552 (78.9%, 75.7–81.7) | 0.696 (0.671–0.720) | 148 (74.0%, 67.5–79.6) | 0.653 (0.603–0.702) |
| PiyAPI + Haiku 5.5, PiyAPI prompt | 553 (79.0%, 75.8–81.9) | 0.695 (0.671–0.719) | 159 (79.5%, 73.4–84.5) | 0.648 (0.601–0.695) |
| `mem0` (published) | 491 (70.1%, 66.7–73.4) | 0.641 (0.612–0.668) | 101 (50.5%, 43.6–57.4) | 0.486 (0.427–0.546) |

- **4,096 output-token budget estimate:** Counting as failed every re-asked answer that used >4,096 output tokens gives **568 (81.1%, 78.1–83.9)** and **153 (76.5%, 70.2–81.8)** with Sonnet; **524 (74.9%, 71.5–77.9)** and **136 (68.0%, 61.2–74.1)** with Haiku; **536 (76.6%)** and **149 (74.5%)** with PiyAPI’s prompt.

### 3.2 By Ability
*(Questions passed, of 70 per ability on BEAM-1M and 20 on BEAM-10M.)*

| Ability | 1M: Sonnet | 1M: Haiku | 1M: `mem0` | 10M: Sonnet | 10M: Haiku | 10M: `mem0` |
|---|---:|---:|---:|---:|---:|---:|
| Preference following | 67 | 63 | **68** | 18 | 17 | **19** |
| Instruction following | **68** | 64 | 62 | **20** | 19 | 18 |
| Knowledge update | **63** | 59 | 46 | **20** | 17 | 16 |
| Information extraction | **59** | 52 | 53 | **15** | 14 | 11 |
| Contradiction resolution | 64 | **65** | 34 | **18** | **18** | 5 |
| Abstention | 54 | **59** | 39 | 15 | **17** | 8 |
| Temporal reasoning | **51** | 45 | 47 | **12** | 10 | 4 |
| Multi-session reasoning | **53** | 48 | 52 | **7** | **7** | 6 |
| Event ordering | **61** | 52 | 42 | **18** | 14 | 3 |
| Summarization | **49** | 45 | 48 | **18** | 15 | 11 |
| **All abilities** | **589 / 700** | 552 | 491 | **161 / 200** | 148 | 101 |

- **Development-split rules:** Two routing rules behind the widest leads were written while working on the development split (BEAM-10M and BEAM-1M conversations 1–2): `TIMELINE_QUERY` (adds the dated outline; matches all 48 ordering/summary questions of that split and none of its other 192) and the denial hop + `EVER_DONE_QUESTION` conflict rule (part of PiyAPI’s own system prompt only).

### 3.3 Question by Question & Deterministic Judge

| Comparison | Both Pass | Only PiyAPI | Only `mem0` | Neither | PiyAPI − `mem0` (95% CI) | McNemar *p* |
|---|---:|---:|---:|---:|---|---|
| BEAM-1M, Sonnet | 452 | **137** | 39 | 72 | **+14.0 (10.4 to 17.6)** | 6 × 10⁻¹⁴ |
| BEAM-1M, Haiku | 426 | **126** | 65 | 83 | +8.7 (4.9 to 12.6) | 1 × 10⁻⁵ |
| BEAM-1M, Haiku, PiyAPI prompt | 431 | **122** | 60 | 87 | +8.9 (5.1 to 12.7) | 5 × 10⁻⁶ |
| BEAM-10M, Sonnet | 94 | **67** | 7 | 32 | **+30.0 (22.5 to 37.5)** | 2 × 10⁻¹³ |
| BEAM-10M, Haiku | 92 | **56** | 9 | 43 | +23.5 (16.0 to 31.0) | 2 × 10⁻⁹ |
| BEAM-10M, Haiku, PiyAPI prompt | 93 | **66** | 8 | 33 | +29.0 (21.5 to 36.5) | 2 × 10⁻¹² |

#### Deterministic Value Judge (`benchmarks/harness/value_judge.ts`, 230 Decidable Value Questions)

| Questions Decidable for All | Judge | `mem0` | PiyAPI + Sonnet | PiyAPI + Haiku | PiyAPI Prompt |
|---|---|---:|---:|---:|---:|
| **BEAM-1M, 172** | **one value judge for all** | 120 (69.8%) | **145 (84.3%)** | 140 (81.4%) | 144 (83.7%) |
| BEAM-1M, 172 | the runs’ model judges | 116 | 142 | 131 | 137 |
| **BEAM-10M, 58** | **one value judge for all** | 30 (51.7%) | **48 (82.8%)** | 43 (74.1%) | 45 (77.6%) |
| BEAM-10M, 58 | the runs’ model judges | 30 | 45 | 39 | 43 |

Under the single deterministic judge, PiyAPI + Sonnet leads by **+14.5 points** on BEAM-1M (*p* = 0.0002) and **+31.0 points** on BEAM-10M (*p* = 4 × 10⁻⁵).

### 3.4 Retrieval: Does the Evidence Reach the Reader?

| Ability (BEAM-1M) | Questions | Every Evidence Turn Shown | Mean Share Shown |
|---|---:|---:|---:|
| Instruction following | 70 | 70 | 100% |
| Temporal reasoning | 70 | 51 | 87.8% |
| Knowledge update | 70 | 47 | 85.1% |
| Contradiction resolution | 70 | 34 | 75.3% |
| Information extraction | 70 | 39 | 66.7% |
| Multi-session reasoning | 70 | 21 | 62.3% |
| Preference following | 69 | 19 | 54.4% |
| Summarization | 66 | 3 | 34.2% |
| Event ordering | 70 | 1 | 28.9% |
| **All, BEAM-1M** | **625** | **285 (45.6%)** | **66.3%** |
| **All, BEAM-10M** | **176** | **82 (46.6%)** | **66.3%** |

| Run | Failed | Abstention | Evidence Incomplete | Every Turn Shown | Passed (Every Turn Shown) | Passed (Incomplete) |
|---|---:|---:|---:|---:|---:|---:|
| **BEAM-1M, Sonnet** | 111 | 16 | 73 | 22 | **263 / 285 (92.3%)** | 268 / 340 (78.8%) |
| BEAM-1M, Haiku | 148 | 11 | 97 | 40 | 245 / 285 (86.0%) | 244 / 340 (71.8%) |
| BEAM-1M, PiyAPI prompt | 147 | 13 | 101 | 33 | 252 / 285 (88.4%) | 241 / 340 (70.9%) |
| **BEAM-10M, Sonnet** | 39 | 5 | 25 | 9 | **73 / 82 (89.0%)** | 70 / 94 (74.5%) |
| BEAM-10M, Haiku | 52 | 3 | 34 | 15 | 67 / 82 (81.7%) | 62 / 94 (66.0%) |
| BEAM-10M, PiyAPI prompt | 41 | 2 | 30 | 9 | **73 / 82 (89.0%)** | 66 / 94 (70.2%) |

### 3.5 Context Size and Cost (`o200k` Tokens, List Prices)

| Metric | BEAM-1M | BEAM-10M |
|---|---:|---:|
| Reader prompt, median tokens (`mem0` template + PiyAPI context) | **5,418** | **7,517** |
| Reader prompt, mean and 90th percentile (`mem0` template) | 7,876 and 15,493 | 9,812 and 20,481 |
| Reader prompt with PiyAPI’s own prompt, median (90th pct) | 5,582 (15,657) | 7,681 (20,645) |
| Memories shown per question, median (90th pct) | 32 (93) | 33 (93) |
| `mem0` memories per question | 200 (one question 107) | 200 |
| Reader cost per 1,000 questions, `Claude Haiku 5.5` | **$2.45** | **$2.83** |
| Reader cost per 1,000 questions, `Claude Sonnet 5.5` | $50.75 | $59.10 |
| Judge cost per 1,000 questions, `Claude Haiku 5.5` | $1.22 | $1.06 |

### 3.6 Development History and Generalisation

| Conversations | Questions | Use During Development | PiyAPI + Sonnet | PiyAPI + Haiku | PiyAPI Prompt | `mem0` |
|---|---:|---|---:|---:|---:|---:|
| BEAM-10M, all 10 | 200 | development split | 80.5% | 74.0% | 79.5% | 50.5% |
| BEAM-1M, 1 and 2 | 40 | looked at in October | 75.0% | 62.5% | 80.0% | 70.0% |
| **BEAM-1M, 3 to 35** | **660** | **measured from 27 Oct; two checks, no graded answers** | **84.7%** | **79.8%** | **78.9%** | **70.2%** |

---

## 4. Positioning (BEAM-10M Mean Rubric Scores)

| System | BEAM-10M | Answer Model | Annotations in Answer Prompt | Source |
|---|---:|---|---|---|
| past.dev | 85.0 | `gpt-5.6-luna` | yes: ability label, answer fields | past.dev |
| Graphon | 73.0 | not published | not known: prompt not published | past.dev leaderboard |
| **PiyAPI + Sonnet 5.5** | **68.9 (80.5% pass)** | `Claude Sonnet 5.5` | **no** | this report |
| Exabase M-1 | 68.0 | `Gemini 3 Flash` | yes, the same prompt | Exabase |
| **PiyAPI + Haiku 5.5** | **65.3 (74.0% pass)** | `Claude Haiku 5.5` | **no** | this report |
| Hindsight | 64.1 | not stated | yes: the same fields (April 2026 harness) | Hindsight |
| `mem0` | 48.6 (50.5% pass) | `gpt-5` | **no** | `mem0` (`4b61c5d`) |
| LIGHT (BEAM paper) | 26.6 | `Llama-4-Maverick` | **no** | Tavakoli et al. |

---

## Appendix A. Reproducibility

```bash
# Verify checksums and recompute every result from per-question files (18 Nov 2026 release)
python3 benchmarks/release/2026-11-18_vendor_parity/verify.py

# Deterministic value judge, metrics, and figures (no model calls)
D=reports/2026-11-29_beam_mem0_protocol
npx tsx $D/common_judge.ts
python3 -I $D/compute_metrics.py
python3 -I $D/make_charts.py

# Output-budget sensitivity
python3 -I benchmarks/vendor_parity/budget_sensitivity.py \
  --per-question $D/reask_output_tokens.json

# Runs themselves
npx tsx benchmarks/harness/beam_lean_recall.ts --split=1M \
  --dump-prompts=benchmarks/vendor_parity/work/beam/1M_prompts.jsonl
python3 benchmarks/vendor_parity/beam_run.py 1M answer mem0prompt
python3 benchmarks/vendor_parity/beam_run.py 1M judge mem0prompt
```

---

## Appendix B. Prompts and Judge
- **`mem0`’s BEAM answer prompt** (`upstream_mem0/benchmarks/beam/prompts.py`, unchanged): question + numbered, dated memories (oldest first) with 9 rules (read every memory, combine related ones, prefer more recent on contradictions, say *"I don’t have enough information to answer this question."* when absent, mind dates, order chronologically, use latest preference, be specific, invent nothing). PiyAPI’s context replaces the numbered memories.
- **PiyAPI’s own prompt:** `/ask` system prompt and user message unchanged.
- **Judge:** `mem0`’s rubric prompt (`get_beam_nugget_judge_prompt`), 1 call per rubric point (0, 0.5, or 1); pass at mean ≥ 0.5.

---

## References
1. M. Tavakoli et al. *Beyond a Million Tokens: Benchmarking and Enhancing Long-Term Memory in LLMs.* ICLR 2026. arXiv:2510.27246.
2. mem0. *memory-benchmarks*, github.com/mem0ai/memory-benchmarks (commit 4b61c5d), 2026.
3. past.dev. *BEAM results*, 2026: https://past.dev/benchmarks/beam; harness with Exabase’s prompts: https://github.com/pastdotdev/benchmarks.
4. Exabase. *Exabase achieves state of the art on BEAM*, exabase.io/research, 2026.
5. Vectorize. *Hindsight on BEAM*, hindsight.vectorize.io/blog/2026/04/02/beam-sota, 2026.
6. BEAM dataset, issue 16: *abstention labels*, github.com/mohammadtavakoli78/BEAM/issues/16.
