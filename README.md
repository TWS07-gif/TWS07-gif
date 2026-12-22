<img src="assets/profile-banner.svg" alt="TWS07-gif — Economics, applied AI and experimental software" width="100%">

# Research & engineering portfolio

IEO 2026 finalist exploring applied AI, economic modelling and experimental software. I build small, testable systems, measure them against alternatives and document what did not work as well as what did.

[LinkedIn](https://www.linkedin.com/in/thomas-sturgeon07) · [Public repositories](https://github.com/TWS07-gif?tab=repositories)

---

## Selected projects

### 01 · [Myelinated Memory](https://github.com/MYLIN8/myelinated-memory-v1)

**Collaborative AI memory engineering.** Three merged contributions under my account, focused on data integrity, failure recovery and retrieval performance.

- [Prevent stale writes and preserve distinct facts](https://github.com/MYLIN8/myelinated-memory-v1/pull/2)
- [Roll back failed writes and validate snapshots](https://github.com/MYLIN8/myelinated-memory-v1/pull/3)
- [Index BM25 retrieval and benchmark 100,000 memories](https://github.com/MYLIN8/myelinated-memory-v1/pull/4)

### 02 · [Fly Test](https://github.com/TWS07-gif/fly-brain--rev-eng-training)

**Experimental machine learning.** Can a fruit-fly connectome improve a gripper controller's recovery from simulated slip?

**120 model fits**, four training-data sizes and ten seeds, against conventional and matched random-weight baselines. The experiment found no demonstrated low-data advantage. Publishing negative results alongside the controls matters.

[Experimental protocol](https://github.com/TWS07-gif/fly-brain--rev-eng-training/blob/main/experiments/tactile/closed-loop/protocol.txt) · [Results and recovery chart](https://github.com/TWS07-gif/fly-brain--rev-eng-training/tree/main/experiments/tactile/closed-loop/results)

### 03 · [Teesside green hydrogen](https://github.com/TWS07-gif/green-hydrogen-monte-carlo)

[![V3 contract tests](https://github.com/TWS07-gif/green-hydrogen-monte-carlo/actions/workflows/v3-tests.yml/badge.svg?branch=main)](https://github.com/TWS07-gif/green-hydrogen-monte-carlo/actions/workflows/v3-tests.yml)

**Quantitative economic research.** I built the original Monte Carlo model in the 24-hour timed International Economics Olympiad final in Shenzhen (2026), then revisited my assumptions and presented the proposal to the Conservative Party's shadow energy lead.

The subsequent MCMC revision uses 100,000 retained draws; the latest contract-based V3 corrects major energy and subsidy assumptions and passes 23 tests. Its outputs are scenarios, not fiscal forecasts.

[Notebook](https://github.com/TWS07-gif/green-hydrogen-monte-carlo/blob/main/hydrogen_monte_carlo.ipynb) · [Assumptions](https://github.com/TWS07-gif/green-hydrogen-monte-carlo/blob/main/MODEL_NOTES.md) · [V3 comparison](https://github.com/TWS07-gif/green-hydrogen-monte-carlo/tree/main/v3)

### 04 · [Chief of Staff](https://github.com/TWS07-gif/chief-of-staff)

[![Handoff tests](https://github.com/TWS07-gif/chief-of-staff/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/TWS07-gif/chief-of-staff/actions/workflows/validate.yml)

**AI-native collaboration.** A reusable agent-coordination skill, strict offline handoff validator and read-only GitHub REST API integration for capturing exact pull-request evidence. The 23-test suite checks parsing, failure handling and stale commit detection; it is not a benchmark of agent performance.

[Workflow skill](https://github.com/TWS07-gif/chief-of-staff/blob/main/SKILL.md) · [GitHub evidence integration](https://github.com/TWS07-gif/chief-of-staff/blob/main/github_evidence.py) · [Implementation and tests](https://github.com/TWS07-gif/chief-of-staff/pull/2)

---

**Tools explored:** Python · NumPy · PyTorch · Jupyter · Matplotlib · Git

My interests are economic decision-making, experimental AI and building useful technology with defensible evidence.
