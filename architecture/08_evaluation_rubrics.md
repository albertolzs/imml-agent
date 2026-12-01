# 08 — Evaluation Engine (Proposal Evaluator, Implementation Reviewer, Benchmark Evaluation)

> Task 6 deliverable (`evaluation_engine_specification.md`). Implemented in `src/imml_agent/evaluation/` as **pure functions** (no I/O, no LLM) over validated inputs. The two evaluators are independent systems: separate rubrics, modules, versions and inputs; neither imports the other.

## 0. Roles of LLM and engine; what "deterministic" means (assumption A-06)

The agents supply **criterion scores (1–5) with rationale and evidence**. Everything that can be computed is computed by the engine and **overrides** the agent: weighted score, band, ranking, tie-breaks, mandatory-rule hits that are machine-checkable, quality gates, recommendation eligibility. If the agent-reported value differs from the recomputed one by more than 0.01 the output is rejected (counts as a retry). Given identical criterion scores and inputs, the engine output is bit-identical (integer arithmetic, fixed rubric version, no randomness). Reproducibility of the *judgments* themselves is promoted by anchored rubrics (§1.2, §2.2), mandatory evidence, temperature 0, and golden regression fixtures — but is not claimed to be perfect.

Rubric files are versioned configuration (`configs/rubrics/proposal_v1.yaml`, `review_v1.yaml`, `benchmark_v1.yaml`); their SHA-256 is stored in `execution_metadata.rubric_versions` and in every score record.

## 1. Proposal evaluator

### 1.1 Criteria, weights, formula

| Criterion (key) | Weight (%) |
|---|---:|
| User value (`user_value`) | 20 |
| Scientific value (`scientific_value`) | 15 |
| Technical feasibility (`technical_feasibility`) | 15 |
| Architectural fit (`architectural_fit`) | 15 |
| Reproducibility (`reproducibility`) | 10 |
| Maintenance value (`maintenance_value`) | 10 |
| Performance potential (`performance_potential`) | 5 |
| Risk control (`risk_control`) | 10 |
| **Total** | **100** |

Each score `s_i` is an integer 1–5. Linear normalization (assumption A-05): `score = Σ w_i · (s_i − 1) / 4`, with integer percent weights, so `raw = Σ w_i·(s_i−1)` ∈ [0, 400] and `score = raw / 4` ∈ [0, 100], exact to two decimals (no floating-point). All 1s → 0; all 3s → 50; all 5s → 100. Worked example: scores (4,3,4,4,3,3,2,4) → raw = 20·3+15·2+15·3+15·3+10·2+10·2+5·1+10·3 = 60+30+45+45+20+20+5+30 = 255 → **63.75** (Needs improvement).

`risk_control` direction: 5 = risks well understood and mitigated, 1 = severe unmitigated risk. (The prompt's schema field `risk` is renamed — see `architecture/README.md` §Prompt amendments.)

### 1.2 Anchored scale (every criterion uses 1–5; condensed anchors in `proposal_v1.yaml`)

| Criterion | 1 | 3 | 5 |
|---|---|---|---|
| User value | No linked issue/need; speculative | Addresses a verified need for a subset of users | Resolves multiple verified issues or a documented major gap |
| Scientific value | No literature support / incremental rename | Published method with solid evidence, partial relevance | Peer-reviewed method with strong comparable evidence and clear gain on incomplete multi-modal data |
| Technical feasibility | Needs unavailable data/compute or unsolved research | Feasible with moderate new code and known risks | Clear algorithm spec, reusable abstractions, within effort budget |
| Architectural fit | Requires rewrite / breaks public API | Fits a module with modest API additions | Fits existing abstractions, no breaking change |
| Reproducibility | R5 / no data path | R3–R4 with some missing detail | R1 with official code, datasets available, acceptance criteria measurable |
| Maintenance value | High upkeep, duplicates functionality | Neutral | Reduces debt/upkeep, well tested and documented plan |
| Performance potential | Likely slower/heavier | Neutral/unknown | Evidence of substantial runtime/memory/accuracy gain |
| Risk control | Unmitigated licensing/security/API risks | Identified, partially mitigated | All risks identified with mitigations and rollback |

**Evidence rule (engine-checked):** every criterion assessment must contain ≥ 1 `evidence_ref` that resolves (artifact ref, paper key present in the report, issue number present in the snapshot, or `file:line` that exists at the base SHA); scores ≥ 4 or ≤ 2 need ≥ 2 refs; rationale ≥ 20 chars; claims about papers must cite a paper with `analysis_basis` recorded (ABSTRACT_ONLY caps `scientific_value` and `reproducibility` at 3 unless corroborated by a second source).

### 1.3 Recommendation thresholds

| Score | Band | Engine recommendation (assumption A-07) |
|---|---|---|
| 85–100 | Strong candidate | `APPROVE_FOR_HITL` |
| 70–84 | Good candidate | `APPROVE_FOR_HITL` |
| 55–69 | Needs improvement | `REVISE` |
| 40–54 | Weak candidate | `REVISE` (flagged "weak"; only while revision budget remains, else `REJECT`) |
| < 40 | Reject | `REJECT` |

Gate 1 eligibility requires score ≥ 70 **and** no mandatory rejection. The agent's `recommendation` must equal the engine's or the output is rejected. If no proposal is eligible, the evaluator recommends no implementation (T07/T09).

### 1.4 Mandatory rejection conditions (any ⇒ `REJECT`, regardless of score)

| Code | Condition | Check |
|---|---|---|
| MR-P01 | Unresolved **incompatible** license in required code, model weights, dataset or dependency (`INCOMPATIBLE`, or `REVIEW_REQUIRED`/`UNKNOWN` for a *required* component without a resolution plan) | From literature `license_status` + dependency manifest |
| MR-P02 | No measurable acceptance criteria | Schema + non-empty `verification_method` |
| MR-P03 | Duplicates existing functionality with no demonstrated advantage | Match vs `existing_methods_catalog`; evaluator evidence required |
| MR-P04 | Cited paper cannot be verified (identifier fails `academic.get_paper`) or is retracted | Engine re-verification |
| MR-P05 | Core method has reproducibility level R5 | From dossier |
| MR-P06 | Breaking public-API change not flagged in `affected_public_apis` / without migration path | Engine diff of proposal vs catalog |
| MR-P07 | New dependency with an unresolved critical/high known vulnerability or unmaintained/typosquat-suspect name | Dependency audit data |
| MR-P08 | Claimed problem not evidenced (no issue, no gap evidence) | Evidence resolution |
| MR-P09 | `technical_feasibility` = 1 or `risk_control` = 1 | Score floor |
| MR-P10 | Violates `project_constraints` (supported Python/versions, license policy, forbidden deps/frameworks) | Rule evaluation against constraints file |
| MR-P11 | Requires network access, credentials or data the sandbox cannot provide for tests/benchmarks and offers no offline alternative | Plan analysis |
| MR-P12 | Evaluator output missing evidence/assessment for any criterion | Schema + engine |

### 1.5 Ranking and tie-breaking

Rank eligible proposals by score descending; ties broken by (1) higher `risk_control`, (2) higher `technical_feasibility`, (3) lower `estimated_effort_days`, (4) lexicographic `proposal_id`. The engine writes `proposal_score_record` (rubric hash, inputs hashes, raw, score, band, flags, rank).

## 2. Implementation reviewer

### 2.1 Criteria, weights, formula

| Criterion | Weight (%) |
|---|---:|
| Correctness (`correctness`) | 25 |
| Test quality (`test_quality`) | 15 |
| Benchmark quality (`benchmark_quality`) | 15 |
| Maintainability (`maintainability`) | 10 |
| Reproducibility (`reproducibility`) | 15 |
| Documentation (`documentation`) | 5 |
| Security (`security`) | 15 |
| **Total** | **100** |

Same normalization as §1.1. When benchmarks are `NOT_APPLICABLE` (e.g., pure documentation proposals), `benchmark_quality` is excluded and the remaining weights are renormalized proportionally (rule recorded in the score record); the approved plan decides applicability, not the reviewer.

### 2.2 Anchored scale and evidence

| Criterion | 1 | 3 | 5 |
|---|---|---|---|
| Correctness | Wrong results/unmet criteria | Criteria met, minor numerical/edge issues | Verified equations→code mapping, edge cases, numerical stability, independent re-run agrees |
| Test quality | Few/trivial tests | Adequate coverage, some gaps | Behavioral tests for every criterion, edge/missingness/degenerate cases, regression tests, deterministic |
| Benchmark quality | None / incomparable | Valid baseline, few datasets/reps | Comparable conditions, ≥ required repetitions/datasets, full statistics, missingness grid |
| Maintainability | Hard to follow, coupling, API breaks | Consistent with repo | Idiomatic, typed, minimal, no unrelated refactors |
| Reproducibility | Not reproducible | Seeds fixed, partial manifest | Replay by reviewer matches within tolerance; manifest complete |
| Documentation | None | Docstrings present | Docstrings, references to papers, deviations documented, examples |
| Security | Secrets/unsafe patterns/vulnerable deps | No findings but limited checks | Clean scans, license compatible, minimal file/network access |

Every score requires `score_assessments` with rationale and evidence refs (file:line at the reviewed SHA, execution id/log offset, artifact ref). Findings require non-empty `evidence`. The engine verifies that references resolve.

### 2.3 Decision thresholds

| Score | Band | Reviewer decision (assumption A-08) |
|---|---|---|
| 90–100 | Excellent | `APPROVE_FOR_HITL` if all gates pass |
| 80–89 | Good | `APPROVE_FOR_HITL` if all gates pass |
| 70–79 | Needs improvement | `REQUEST_CHANGES` |
| 50–69 | Poor | `REQUEST_CHANGES` (REJECT if Developer retries are exhausted or fundamental) |
| < 50 | Unacceptable | `REJECT` (routed as T24) |

Gate 2 may be requested only with score ≥ 80 (`configs/rubrics/review_v1.yaml: gate2_min_score`) **and** every quality gate PASS **and** no BLOCKER/CRITICAL finding.

### 2.4 Severity definitions

| Severity | Meaning | Effect |
|---|---|---|
| BLOCKER | Cannot ship: wrong results on core path, secret leak, license violation, data leakage, security hole, destroyed tests | Blocks Gate 2 absolutely |
| CRITICAL | Serious defect: acceptance criterion unmet, regression beyond threshold, unverifiable benchmark claim, unapproved dependency/API break | Blocks Gate 2 absolutely |
| MAJOR | Significant but fixable | Score impact; ≥ 3 unresolved MAJOR in one criterion forces that criterion ≤ 2 |
| MINOR / INFORMATIONAL | Improvements/notes | Shown at Gate 2 |

**A critical defect prevents final approval regardless of overall score**: the engine sets `gate2_eligible=false` and rejects `human.request_approval`.

### 2.5 Mandatory quality gates (engine-evaluated → `quality_gate_result`)

| Gate | Condition |
|---|---|
| QG-1 | `scope_compliance` PASS (no unauthorized changes, no missing requirements); material deviation ⇒ T25 |
| QG-2 | Every mandatory acceptance criterion of the approved proposal verified with evidence |
| QG-3 | Full test suite PASS at the reviewed SHA (QA run **and** reviewer re-run); no new skips/xfails without justification |
| QG-4 | Changed-code coverage ≥ 80 % and overall coverage drop ≤ 1 percentage point (configurable) |
| QG-5 | No unresolved BLOCKER or CRITICAL finding |
| QG-6 | Benchmark validity: comparability fingerprints identical for baseline and candidate; statistics complete (§3); or N/A per plan |
| QG-7 | Reproducibility: seeds recorded, reviewer replay within tolerance (§3.8) |
| QG-8 | Security: secret scan clean; dependency audit has no unresolved high/critical |
| QG-9 | Licenses of new dependencies/code/data compatible with BSD-3-Clause distribution |
| QG-10 | Algorithmic review PASS (or N/A); every deviation from the reference documented in code docs and the report |
| QG-11 | No test deleted/weakened without approved justification (`test_weakening_flags` all explained); no assertion/tolerance loosening |
| QG-12 | No dependency added that is not listed in the approved plan |
| QG-13 | Commit binding: `qa_report.head_sha == git_diff_patch.head_sha == review.reviewed_head_sha == PR head` |
| QG-14 | Criterion floors: correctness, test_quality, reproducibility, security each ≥ 3 |

## 3. Benchmark evaluation

Applies whenever the approved plan lists `benchmarks_required` (new/changed algorithms, performance proposals). `benchmark_v1.yaml` holds defaults; the approved plan may *tighten* but never relax them.

### 3.1 Baseline selection
1. **Mandatory baseline:** the previous implementation — the code at `base_commit_sha` — executed in the same harness.
2. For new algorithms, additionally ≥ 1 established in-repo method for the same task (from `existing_methods_catalog`), and optionally a trivial reference (e.g., mean-imputation + k-means) for sanity.
3. Baselines run in the same container image/lockfile, hardware class and thread settings as the candidate (§3.7). Baselines are produced by QA, not copied from papers; published numbers are context only and never compared as if measured under identical conditions.

### 3.2 Dataset selection
Datasets come from the `dataset_catalog` (registered with name, version, source URL/DOI, license, SHA-256 of files, modality structure, size, citation). Requirements: ≥ 3 datasets for any new-algorithm claim, covering different modality counts and sizes (small, medium, large relative to the 8–32 GiB limits), at least one synthetic with known ground truth and one real; datasets must be available offline (artifact `/inputs`); license permits use. Dataset selection is fixed in the `benchmark_manifest` **before** results are produced (no post-hoc selection).

### 3.3 Data integrity and leakage control
Fit/transform on training folds only; imputation, scaling, feature selection and hyperparameter search never see held-out data; labels never used by unsupervised methods except for scoring; missingness masks are generated independently of labels (except where the mechanism is label-dependent by design and declared); seeds for mask generation separate from model seeds; automated leakage checks (permuting held-out labels must not change predictions; fit uses only train indices).

### 3.4 Missingness scenarios
Where the method touches incomplete data (relevant here: all multi-modal learning with incomplete data):

| Mechanism | Definition for benchmark generation |
|---|---|
| MCAR | Entries/modality blocks removed with probability independent of data; Bernoulli with target rate |
| MAR | Missing probability depends only on **observed** quantities (e.g., logistic function of an always-observed modality/feature); intercept calibrated to reach the target rate |
| MNAR | Missing probability depends on the **unobserved value itself** (e.g., high values of the modality summary more likely missing); intercept calibrated |

* Granularities: *modality-level* (whole modality missing for a sample) and, where supported, *feature-level*.
* Proportions: at least {0 %, 10 %, 20 %, 30 %, 40 %, 50 %} for multi-modal tests (add 60–70 % when the method claims robustness); the achieved proportion must be within ±1 percentage point of target and is recorded.
* Constraint: each sample keeps ≥ 1 observed modality unless the study explicitly addresses fully missing samples (declared in manifest).
* **Masks are generated once, hashed (`missingness_masks` artifact) and reused identically for baseline and candidate.** Generation uses the repository's own amputation module where available; otherwise a documented generator.

### 3.5 Seeds and repetitions
A master seed in the manifest derives per-(dataset, mechanism, proportion, repetition) seeds via a documented deterministic derivation (`numpy.random.SeedSequence.spawn`-style, key order fixed); derived seeds are logged. Baseline and candidate use **paired** seeds. Python/NumPy/PyTorch seeds, `PYTHONHASHSEED`, deterministic algorithms flags and threading are fixed. Stochastic methods: ≥ 10 repetitions (default; 5 absolute minimum with a stated reason); deterministic methods: 1 metric run, ≥ 5 timing runs. Fewer repetitions ⇒ no significance claims (reported as exploratory).

### 3.6 Metrics and statistical reporting
* Metrics are those named in the manifest; clustering default: Adjusted Mutual Information, Adjusted Rand Index, Matthews Correlation Coefficient (after optimal label matching) when applicable, clustering stability, robustness vs. missingness; supervised: task metrics declared up front. **A metric is never substituted without a recorded explanation.**
* Report per (dataset, mechanism, proportion, metric): n, mean, std, median, IQR, 95 % bootstrap CI (percentile, 10 000 resamples, fixed seed) of the paired difference, effect size (paired Cohen's d or Cliff's delta), Wilcoxon signed-rank p-value over paired repetitions, Holm correction across the reported family, and relative change %.
* An **improvement** is claimed only if the CI of the difference excludes 0 in the favourable direction, adjusted p < 0.05 and |relative change| ≥ the practical threshold (default 1 % of the metric scale/baseline); a **regression** is flagged when the CI excludes 0 unfavourably and relative degradation ≥ 5 % (quality), ≥ 20 % (runtime), ≥ 20 % (peak memory). Measured vs. theoretical expectations are labeled separately. A single favorable run is never accepted.

### 3.7 Runtime and memory measurement
* Wall-clock with `time.perf_counter` inside the harness around fit/predict separately; CPU time from cgroup accounting; one discarded warm-up run; median of repetitions reported with IQR; benchmark runs host-exclusive with pinned cores and fixed thread counts; no concurrent workloads.
* Peak memory from cgroup `memory.peak` of the container (whole process tree) plus per-phase high-water marks when the harness provides them; GPU memory via the framework's max-allocated counter when GPU is used. Scalability: at least 3 dataset sizes (or sample-count sub-samples) to estimate empirical complexity.

### 3.8 Comparability enforcement and replay
Each result carries a `comparability_fingerprint = sha256(JCS{ dataset hashes, split definitions, mask hashes, derived seeds, metric definitions, preprocessing steps, hyperparameter search space and budget, image digest, lockfile hash except the code under test, hardware class, thread settings, python/library versions })`. The engine **rejects** any baseline/candidate pair whose fingerprints differ (`BENCH_INCOMPARABLE`, QG-6 fails) — different datasets, seeds, splits, tuning budgets or hardware are never compared. The Reviewer replays a sample of QA runs (≥ the smallest dataset and one missingness level, plus all runs backing headline claims) with `sandbox.execute(profile=python_benchmark, replay_of=<manifest>)`; results must match within the manifest tolerance (default: deterministic metrics exactly, stochastic metrics within 1 std of the QA distribution, runtime within 20 %). The replay result is saved as `review_replay_result`.

### 3.9 Output
`benchmark_results` rows extend the QA prompt's `benchmark_results[]` (metric, baseline, new_value, relative_change_percent, higher_is_better, mean, std, repetitions, dataset, conditions) with `missingness`, `comparability_fingerprint`, `ci95`, `p_value_adjusted` (see `agent_output.schema.json`).

## 4. Engine module interfaces (summary; details in `10_project_structure.md`)

| Interface | Input | Output |
|---|---|---|
| `ProposalScorer.score(evaluation_output, context)` | Validated evaluator payload, proposals, literature report, catalog, constraints | `ProposalScoreRecord` (per proposal: raw, score, band, rule hits, rank, eligible) + discrepancies |
| `ReviewScorer.score(review_output, evidence)` | Validated reviewer payload + QA/benchmark artifacts | `ReviewScoreRecord` (score, band, renormalization note) |
| `QualityGates.evaluate(...)` | Review, QA, benchmark, diff, PR status, dependency audit | `QualityGateResult` (QG-1..14, pass/fail, evidence) |
| `BenchmarkValidator.validate(manifest, baselines, results)` | Benchmark artifacts | Validity report, fingerprints check, statistics recomputation (recomputes means/CI from raw rows; rejects tampered aggregates) |

## 5. Test strategy for the engine
Golden fixtures (known scores → exact outputs), property tests (monotonicity: increasing any criterion never lowers the score; weights sum to 100; band boundaries inclusive at 85/70/55/40 and 90/80/70/50), tie-break tests, mandatory-rule tests, renormalization tests, tamper tests (agent score ≠ recomputed), fingerprint mismatch tests, statistics tests against reference implementations (SciPy).
