# Rajkumar | Data Scientist

I build data products that make model and business decisions easier to trust. My work spans applied machine learning, causal inference, agent evaluation, and production-minded data systems.

## Focus

- **Reliable AI systems:** repeatable evaluation, trace-based regression checks, and clear limits.
- **Decision science:** causal designs, experiment diagnostics, and uncertainty-aware forecasts.
- **Data engineering:** governed metrics, validated data contracts, and reproducible local workflows.

## Selected work

These six projects show the work I want to be known for: sound decisions, measurable AI systems, and useful data products.

| Project | Evidence of depth |
| --- | --- |
| [DS Decision Agents](https://github.com/Rajkumar-Ravichandran/ds-decision-agents) | Causal estimators, experiment diagnostics, and a power-aware portfolio planner checked against an exhaustive oracle. |
| [ChartScope](https://github.com/Rajkumar-Ravichandran/gemma-chart-reliability-benchmark) | Local multimodal tests for chart questions, image degradation, temporal updates, and abstention, with measured limits. |
| [TraceBench](https://github.com/Rajkumar-Ravichandran/TraceBench) | Offline, deterministic evaluation for agent traces and workflow regressions, including OTel and ATIF inputs. |
| [Knowledge Graph Data Agent](https://github.com/Rajkumar-Ravichandran/knowledge-graph-data-agent) | Metric and schema grounding, guarded SQL, data contracts, and local evaluation for analytics agents. |
| [Stochastic Ops OR](https://github.com/Rajkumar-Ravichandran/stochastic-ops-or) | Monte Carlo staffing analysis and quantile-aware shift optimization, with separate planning and validation draws. |
| [DataPipelineReviewBench](https://github.com/Rajkumar-Ravichandran/DataPipelineReviewBench) | Offline data-science code-review benchmark with executable defects, clean controls, calibration, source spans, and lifecycle-stage scores. |

## Trend radar

I track fast-growing work in agent evaluation, tool use, and local inference. I use it to select methods that can be tested against a real portfolio need.

| Trend area | Portfolio application | Evidence |
| --- | --- | --- |
| Agent trace evaluation | Compare trace behavior with deterministic, local regression checks. | [TraceBench integrations](https://github.com/Rajkumar-Ravichandran/TraceBench/tree/main/integrations) · [Hindsight session report](https://github.com/Rajkumar-Ravichandran/TraceBench/blob/main/examples/hindsight-session-demo-report.html) |
| Agent skill evaluation | Check skill discovery and execution with repeatable fixtures and explicit limits. | [Knowledge Graph Data Agent evaluation](https://github.com/Rajkumar-Ravichandran/knowledge-graph-data-agent/tree/main/eval) |
| Abstention and decision quality | Measure when systems should return no answer, and connect those results to downstream decisions. | [ChartScope benchmark](https://github.com/Rajkumar-Ravichandran/gemma-chart-reliability-benchmark) · [DS Decision Agents](https://github.com/Rajkumar-Ravichandran/ds-decision-agents) · TraceBench [`abstain-discover-import`](https://github.com/Rajkumar-Ravichandran/TraceBench/blob/main/integrations/ABSTAIN_DISCOVER.md) |
| Harness and tool-user evals | Import portable task-failure summaries (Harbor, τ-bench, RSI Eval, DAB, BrowseComp-Plus, Skillgrade, SkillEvaluator, Verdict QA, claw-eval Pass^3, FrontierHarness, SanityHarness) into offline discover audits; no live sandboxes in CI. | [Terminal-Bench hub](https://github.com/Rajkumar-Ravichandran/TraceBench/blob/main/integrations/TERMINAL_BENCH_COMPOSE.md) · [τ-bench](https://github.com/Rajkumar-Ravichandran/TraceBench/blob/main/integrations/TAU2_BENCH.md) · [Harbor](https://github.com/Rajkumar-Ravichandran/TraceBench/blob/main/integrations/HARBOR_RUN_DISCOVER.md) · [DAB](https://github.com/Rajkumar-Ravichandran/TraceBench/blob/main/integrations/DAB_DISCOVER.md) · [SkillEvaluator](https://github.com/Rajkumar-Ravichandran/TraceBench/blob/main/integrations/SKILLEVALUATOR_DISCOVER.md) · [Verdict](https://github.com/Rajkumar-Ravichandran/TraceBench/blob/main/integrations/VERDICT.md) · [RSI Eval](https://github.com/Rajkumar-Ravichandran/TraceBench/blob/main/integrations/RSI_EVAL.md) · [RELAI stack](https://github.com/Rajkumar-Ravichandran/TraceBench/blob/main/integrations/PORTFOLIO_RELAI_STACK.md) |

Recent integrations: BrowseComp-Plus `browsecomp-discover-import` ([#133](https://github.com/Rajkumar-Ravichandran/TraceBench/pull/133)) + KGA row builder ([#174](https://github.com/Rajkumar-Ravichandran/knowledge-graph-data-agent/pull/174)); Abstain ([#130](https://github.com/Rajkumar-Ravichandran/TraceBench/pull/130)); Verdict ([#126](https://github.com/Rajkumar-Ravichandran/TraceBench/pull/126)). Offline smoke: [portable-discover sketches](https://github.com/Rajkumar-Ravichandran/TraceBench/blob/main/examples/portable-discover/README.md) (**19 importers**; includes [ACG](https://github.com/Rajkumar-Ravichandran/agent-context-graph) `acg-discover-import` [#150](https://github.com/Rajkumar-Ravichandran/TraceBench/pull/150)). Compose: [KGA](https://github.com/Rajkumar-Ravichandran/knowledge-graph-data-agent/blob/main/docs/integrations/TRACE_BENCH_DISCOVER.md), [ds-decision](https://github.com/Rajkumar-Ravichandran/ds-decision-agents/blob/main/docs/integrations/TRACE_DISCOVER_COMPOSE.md).

These examples show the method I use: define a measurable question, build a reproducible local evaluation, and document what the result does not prove.

## How I work

- Keep experiments reproducible and inspectable.
- Compare methods against explicit baselines.
- Report uncertainty, failure cases, and limits with results.
- Prefer local evaluation that does not need paid APIs or hosted services.

## Tools

Python · SQL · pandas · DuckDB · SQLite · scikit-learn · statsmodels · OpenTelemetry · pytest

Browse the [repositories](https://github.com/Rajkumar-Ravichandran?tab=repositories) for code, examples, and project documentation.
