# PiyAPI Evaluation Harness

Reproducible benchmark methodology, scripts, and verified reports for **PiyAPI** across five long-term memory benchmarks.  
For full platform documentation, see [docs.negentro.tech](https://docs.negentro.tech).

---

## Published Reports in This Repository

| Benchmark | Questions | Headline Result | Report |
|---|---:|---|---|
| **BEAM-1M** | 700 | **84.1%** passed (`Claude Sonnet 5.5`), +14.0 pts over `mem0` | [reports/BEAM.md](../reports/BEAM.md) |
| **BEAM-10M** | 200 | **80.5%** passed (`Claude Sonnet 5.5`), +30.0 pts over `mem0` | [reports/BEAM.md](../reports/BEAM.md) |
| **LongMemEval-S** | 500 | **91.4%** single-read (`3.8k` tok) · **93.6%** routed (`4.1k` tok/read) | [reports/longmem.md](../reports/longmem.md) |
| **Summary & Other Benchmarks** | — | LoCoMo (`96.0%`), ConvoMem (`95.6%`), xAFS (`59k` tok/correct) | [benchmark.md](../benchmark.md) |

Full per-question contexts, answers, and judge verdicts are published in [Negentro-ai/piyapi-benchmarks](https://github.com/Negentro-ai/piyapi-benchmarks).

---

## Reproducing LongMemEval-S

```bash
# Recompute metrics & regenerate charts
python3 reports/2026-11-26_lme_blueprint_v2/compute_metrics.py
python3 reports/2026-11-26_lme_blueprint_v2/make_charts.py

# Verify checksummed product-path release (26 Oct 2026)
python3 benchmarks/release/2026-10-26_longmemeval_s_full500/verify.py

# Replay PiyAPI-Route-2 from recorded answers
python3 -I benchmarks/longmemeval/live_cost_eval/route_two_read_replay.py

# Retrieval & latency probes (no LLM calls)
export PIYAPI_BASE=http://localhost:8017
H=benchmarks/harness
R=benchmarks/results/endpoint_recall_2026-11-28
LEGS=benchmarks/results/search_core_legs_ns500_2026-11-14.jsonl
python3 -I $H/endpoint_recall_probe.py --out $R
python3 -I $H/endpoint_recall_probe.py --out $R \
  --endpoints ask:1000,ask:1500,ask:2000,ask:2500,ask:3000,ask:4000,ask:6000
python3 -I $H/endpoint_recall_score.py $R --legs $LEGS --legs-map $R/legs_map_1114.json
python3 -I $H/endpoint_latency_fair.py 150 $R/latency_fair.json
```

---

## Reproducing BEAM (1M & 10M)

```bash
# Verify checksums & recompute every result (18 Nov 2026 release)
python3 benchmarks/release/2026-11-18_vendor_parity/verify.py

# Deterministic value judge (no model calls), metrics & charts
D=reports/2026-11-29_beam_mem0_protocol
npx tsx $D/common_judge.ts
python3 -I $D/compute_metrics.py
python3 -I $D/make_charts.py

# Output-budget sensitivity (4,096-token mem0 cap estimate)
python3 -I benchmarks/vendor_parity/budget_sensitivity.py \
  --per-question $D/reask_output_tokens.json
```
