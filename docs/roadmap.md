# XERQAL OS™ — Development Roadmap

**Document status:** Proposed plan · Version 1.0

## Guiding strategy

Build a small, testable software prototype before pursuing broad world-model capabilities or physical actuation. Each stage should have an explicit deliverable, evaluation criteria, and a decision gate.

## Phase 0 — Research definition

- [ ] Define the intended first problem and target user.
- [ ] Establish a glossary for SIA, Spatial State Field, Metric-Symbolic Binding, and uncertainty.
- [ ] Separate assumptions, hypotheses, requirements, and implementation facts.
- [ ] Review related research and existing methods.
- [ ] Record open questions and risks.

**Exit gate:** A bounded problem statement, initial requirements, and baseline evaluation plan exist.

## Phase 1 — Formal representation

- [ ] Specify entity, attribute, event, relationship, and context schemas.
- [ ] Define time, units, and coordinate-frame conventions where relevant.
- [ ] Define provenance and observation-versus-inference labels.
- [ ] Specify the initial Spatial State Field update rules.
- [ ] Create example datasets and schema tests.

**Exit gate:** State records can be validated, updated, and inspected reproducibly.

## Phase 2 — Core experimental modules

- [ ] Implement a basic representation and relationship layer.
- [ ] Implement a Metric-Symbolic Binding proof of concept.
- [ ] Implement uncertainty annotations for selected observations and predictions.
- [ ] Implement a simple optimization baseline.
- [ ] Document limitations and test cases.

**Exit gate:** Each module has tests and a documented input/output contract.

## Phase 3 — Simulation and world-model prototype

- [ ] Select a small grid-world or warehouse simulation.
- [ ] Define objectives, hard constraints, and permitted actions.
- [ ] Implement a simple state-transition model.
- [ ] Generate and compare candidate future trajectories.
- [ ] Add uncertainty-aware decision routing and abstention.
- [ ] Record predicted and observed outcomes.

**Exit gate:** The prototype can be evaluated against simple baselines on a fixed benchmark.

## Phase 4 — Evaluation and robustness

- [ ] Measure state-estimation and prediction error.
- [ ] Evaluate uncertainty calibration.
- [ ] Measure task completion, cost, and constraint violations.
- [ ] Test missing data and changed conditions.
- [ ] Run ablations to identify which components contribute value.
- [ ] Publish reproducible experimental results and limitations.

**Exit gate:** Results support a specific, narrow technical claim with transparent evidence.

## Phase 5 — Controlled integration research

- [ ] Conduct a safety and threat analysis.
- [ ] Define permissions, action limits, emergency stop, and human oversight.
- [ ] Begin with read-only or shadow-mode sensor integration.
- [ ] Test in a controlled environment before any consequential action.
- [ ] Require domain-specific review before real-world deployment.

**Exit gate:** Independent safety review and staged validation support the proposed integration.

## Ongoing governance

- [ ] Maintain architecture decision records.
- [ ] Track dependencies, licenses, and third-party assets.
- [ ] Review data privacy and security.
- [ ] Keep a record of authorship, inventorship, contributions, and disclosures.
- [ ] Obtain qualified IP advice before patent-sensitive public disclosures.

## Current status

All checkboxes are intentionally unchecked. This roadmap records proposed work; it does not imply that a milestone has been completed.
