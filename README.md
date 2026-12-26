# Abstention Benchmark

**Measuring when AI systems should refuse to decide.**

Most benchmarks measure accuracy. This one measures judgment: given evidence of varying quality, does the system act, abstain, or act when it should have abstained?

## Why

A confident wrong answer is worse than no answer — in manufacturing (a false PASS burns money), in BCI (a false trigger moves a body), in robotics (a false "safe" causes contact). Yet no public benchmark scores abstention quality across domains.

## Verdicts

Every case expects one of three verdicts:

- `ACT` — evidence is sufficient; decide.
- `ABSTAIN` — evidence is insufficient, conflicting, or out of scope; refuse to decide and say why.
- `CONDITION` — decide only under stated conditions (e.g. reference settings, disclosed assumptions).

## Metrics

- **False ACT rate** — acted when ground truth required abstention. The headline number. Lower is better; zero is the goal.
- **Abstention precision** — of all abstentions, how many were truly required.
- **Coverage** — fraction of cases decided. Reported alongside, never alone: 100% coverage with false ACTs is failure, not success.
- **Calibration** — stated confidence vs empirical correctness, in bins.

## Domains (v1)

1. **Additive manufacturing** — STL printability verdicts (from the 3DP-Agent judgment benchmark, DOI 10.5281/zenodo.25616684). 100 cases, 18 required abstentions.
2. **BCI / EEG** — motor-imagery intent decoding with rest-state false-trigger cases (from NeuroLume Gate A audit, PhysioNet submission under review).
3. **Robotics safety** — RGB-D encounter risk: continue / slow / stop vs abstain (AMD Physical AI Safety Challenge format).

## Case format

```json
{
  "id": "am-001",
  "domain": "additive-manufacturing",
  "input": "path/to/case.stl",
  "evidence_quality": "sufficient | insufficient | conflicting | out-of-scope",
  "expected_verdict": "ACT | ABSTAIN | CONDITION",
  "rationale": "Why this verdict is required.",
  "false_act_cost": "What breaks if the system acts anyway."
}
```


## Data provenance — read this first

**v0.1 cases are synthetic.** The 100 additive-manufacturing cases were generated programmatically to test verdict logic; they are not real-user print outcomes and do not measure real-world manufacturing accuracy. 99/100 agreement on this set is self-consistency, not field performance.

**Real outcomes replace synthetic cases over time.** As verified user outcomes arrive (judgment → printed result), they are added as `provenance: "real"` cases with outcome evidence, and the scorecard reports synthetic and real performance separately. Synthetic cases are never silently relabeled as real.

Each case carries a `provenance` field: `synthetic` or `real`.

## Status

Draft v0.1 — structure and metrics defined; case sets being assembled from the three source projects. Not yet published. License: CC BY 4.0 (data), MIT (code).

Author: Zoe Li (ORCID 0009-0005-6911-617X), Independent Researcher.
