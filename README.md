<img src="assets/profile-banner.svg" alt="Thomas Sturgeon — Economics, applied AI and experimental software" width="100%">

# Selected technical work

I investigate practical questions at the intersection of economics and technology. My work combines collaborative engineering, controlled experiments, quantitative economic modelling and AI-native workflows.

[LinkedIn](https://www.linkedin.com/in/thomas-sturgeon07) · [Public repositories](https://github.com/TWS07-gif?tab=repositories)

---

## Projects at a glance

| Project | Proof of work |
| --- | --- |
| **[Myelinated Memory](https://github.com/MYLIN8/myelinated-memory-v1)** | Three merged reliability and performance contributions. |
| **[Fly Test](https://github.com/TWS07-gif/fly-brain--rev-eng-training)** | 120 closed-loop model fits; matched baselines and a documented negative result. |
| **[Teesside Hydrogen](https://github.com/TWS07-gif/green-hydrogen-monte-carlo)** | IEO Shenzhen 24-hour final, subsequent model corrections, 23 passing V3 tests. |
| **[Chief of Staff](https://github.com/TWS07-gif/chief-of-staff)** | Reusable agent workflow, validator and ten passing tests. |

---

## Project details

### 01 / Myelinated Memory — reliability and retrieval performance

Contributed to a collaborative, source-available memory engine for AI agents. Three merged pull requests under my GitHub account document work on data integrity, failure recovery and retrieval at scale.

- [Preserve distinct facts, prevent stale writes and handle malformed MCP input](https://github.com/MYLIN8/myelinated-memory-v1/pull/2) — documented regression checks for previously reproduced failures.
- [Roll back failed writes and validate saved memory snapshots](https://github.com/MYLIN8/myelinated-memory-v1/pull/3).
- [Index BM25 retrieval and extend scale benchmarks to 100,000 memories](https://github.com/MYLIN8/myelinated-memory-v1/pull/4).

[Collaborative project](https://github.com/MYLIN8/myelinated-memory-v1) · [Merged contributions](https://github.com/MYLIN8/myelinated-memory-v1/pulls?q=is%3Apr+is%3Amerged+author%3ATWS07-gif)

### 02 / Fly Test — learning from a fruit-fly connectome

**Question:** Can biological neural wiring give a learning system an advantage when recovering a simulated gripper from slip?

I compared fly-derived weights against conventional recurrent models and a matched random-weight control. The closed-loop study contains **120 model fits** across four data sizes and ten seeds.

![Recorded mean fast recovery rates for three controllers](https://raw.githubusercontent.com/TWS07-gif/fly-brain--rev-eng-training/main/experiments/tactile/closed-loop/results/fast-recovery.svg)

**Finding:** no demonstrated low-data advantage. The controls and negative result are more informative than an unsupported success claim.

[Project](https://github.com/TWS07-gif/fly-brain--rev-eng-training) · [Experimental protocol](https://github.com/TWS07-gif/fly-brain--rev-eng-training/blob/main/experiments/tactile/closed-loop/protocol.txt) · [Results](https://github.com/TWS07-gif/fly-brain--rev-eng-training/tree/main/experiments/tactile/closed-loop/results)

### 03 / Teesside — modelling infrastructure under uncertainty

[![V3 contract tests](https://github.com/TWS07-gif/green-hydrogen-monte-carlo/actions/workflows/v3-tests.yml/badge.svg?branch=main)](https://github.com/TWS07-gif/green-hydrogen-monte-carlo/actions/workflows/v3-tests.yml)

I built the original Monte Carlo model in the **24-hour timed case-study final at the International Economics Olympiad in Shenzhen (2026)**, then revisited its assumptions after the competition and presented the proposal to the Conservative Party's shadow energy lead.

The revised version uses four Bayesian sampling chains with **100,000 retained draws**, with a documented comparison against the earlier model. It separates simulation convergence from economic validity. A separately versioned **V3** now implements the HAR1 core Difference Amount using hydrogen HHV, with 23 tests passing locally and in GitHub Actions and a transparent sensitivity comparison; the result is illustrative, not a fiscal forecast.

[Model](https://github.com/TWS07-gif/green-hydrogen-monte-carlo) · [Notebook](https://github.com/TWS07-gif/green-hydrogen-monte-carlo/blob/main/hydrogen_monte_carlo.ipynb) · [Assumptions](https://github.com/TWS07-gif/green-hydrogen-monte-carlo/blob/main/MODEL_NOTES.md) · [V3 contract model and results](https://github.com/TWS07-gif/green-hydrogen-monte-carlo/tree/main/v3)


### 04 / Chief of Staff — AI-native working practices

[![Handoff tests](https://github.com/TWS07-gif/chief-of-staff/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/TWS07-gif/chief-of-staff/actions/workflows/validate.yml)

A reusable coordinator skill for deciding when to delegate, preserving context in structured handoffs, and requiring evidence before accepting results. Includes a dependency-free Python handoff validator, a synthetic example and ten unit tests passing locally and in GitHub Actions.

This is a concrete workflow and validation example, not a claim of benchmarked multi-agent performance. Its focus is reliable collaboration rather than agent complexity.

[Project](https://github.com/TWS07-gif/chief-of-staff) · [Handoff example](https://github.com/TWS07-gif/chief-of-staff/blob/main/examples/handoff.json) · [Test suite](https://github.com/TWS07-gif/chief-of-staff/blob/main/test_validate_handoff.py)

---

## Approach

| Identify | Test | Explain |
| --- | --- | --- |
| Define a meaningful question and the strongest alternative. | Build a reproducible comparison with explicit assumptions and controls. | Report the result, uncertainty and what would change my mind. |

**Tools explored:** Python · NumPy · PyTorch · Jupyter · Matplotlib · Git

I am particularly interested in economic decision-making, experimental AI, and building useful technology with defensible evidence.
