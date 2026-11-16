# local-agent-bench

a 200-task Robinhood Chain benchmark: stock Qwen3-8B local vs Claude Opus 5.5

![tasks](https://img.shields.io/badge/tasks-200-555) ![self-run](https://img.shields.io/badge/self--run-own%20scorer-555) ![license](https://img.shields.io/badge/license-MIT-555)

![results: stock Qwen3-8B local vs Claude Opus 5.5 on 200 Robinhood Chain tasks](assets/results.png)

on the 100 factual tasks, an 8B model running locally on a Mac matched Opus 5.5 on numeric fields and citations. across all tasks it scored lower on judgement: 154 vs 181 complete answers, 19 vs 36 explanations passing the rubric. both models got the same frozen retrieval context for every task. self-run, scored by our own scorer, one run per model. what is contested is in [docs/contested.md](docs/contested.md).

| 200 tasks | Qwen3-8B, local, 4-bit | Claude Opus 5.5, cloud |
|---|---:|---:|
| complete structured answers | 154 / 200 | 181 / 200 |
| exact numeric fields | 197 / 200 | 189 / 200 |
| exact citation set | 197 / 200 | 195 / 200 |
| correct status | 160 / 200 | 192 / 200 |
| explanations passing the rubric | 19 / 50 | 36 / 50 |
| median latency per answer | 2.1 s | 6.4 s |
| API cost for 200 tasks | $0 (hardware not costed) | $1.64 |

paired difference in complete answers, Qwen minus Opus: -13.5 points, 95% day-cluster bootstrap -22.8 to -5.9.

one stale-data example. the question asks what is happening now, but the only data is from an older day.

- Qwen3-8B: status `ok`, "observed launches in the window". right number, old day presented as the present.
- Opus 5.5: status `stale`, "this is an observed, uncertified launch count from an older pons day, so it does not describe what is happening now at the cutoff."

full write-up: [docs/local-models-for-agents.md](docs/local-models-for-agents.md) · [pdf](docs/local-models-for-agents.pdf)

## layout

```
scorer/score.py         structured scorer, python 3, no dependencies
scorer/run.py           runs the 200 prompts against any OpenAI-compatible server
data/                   tasks, gold, prompts, saved answers and per-task grading
examples/               three synthetic tasks in the benchmark format
results/summary.json    saved per-group scores for both models and a SQL baseline
results/community/      result files from community runs
docs/methodology.md     data, tasks, models, hardware, scoring
docs/contested.md       scoring decisions a reader could make differently
assets/results.png      the results table as an image
```

## setup

- local: `Qwen/Qwen3-8B-MLX-4bit` (MLX 4-bit, group size 128) at revision `383413e909f3bc5303ce195ebbdf0339c5a1a2a3`, mlx 0.32.4, mlx-lm 0.32.2, non-thinking mode, temperature 0, on a 48 GiB Apple silicon Mac. peak MLX memory 4.8 GiB.
- cloud: `claude-opus-5-5` through the Venice API, temperature 0.4, no web search.
- both: max 800 output tokens, JSON answers with values, status (ok, incomplete, stale, refuse, after_cutoff), citations and one sentence of text.
- tasks: 100 factual, 50 robustness, 50 explanations, from a Robinhood Chain (chain 4663) snapshot of 2 to 15 October 2026.

details in [docs/methodology.md](docs/methodology.md).

## run the scorer

```
git clone https://github.com/qvotvm/local-agent-bench
cd local-agent-bench
python3 scorer/score.py --tasks data/tasks.jsonl --gold data/gold.jsonl --answers data/answers/qwen3-8b-mlx-4bit.jsonl
```

this reproduces the four structured rows and the latency statistics from the saved answers. swap in `claude-opus-5-5.jsonl` or `sql-formatter-baseline.jsonl` for the other rows. explanation grades and API cost come from separate records and are not rescored. the scorer does not rerun inference. file formats are in [data/README.md](data/README.md).

[examples/](examples/) holds three synthetic tasks: two score as complete, the stale-data one fails status on purpose.

## run your model

```
ollama pull qwen3.5:9b
python3 scorer/run.py --base-url http://localhost:11434/v1 --model qwen3.5:9b --out runs/qwen3.5-9b.jsonl
```

any OpenAI-compatible server works: ollama, llama.cpp, LM Studio, vLLM, `mlx_lm.server`. python standard library only. to add your result to the community table, see [CONTRIBUTING.md](CONTRIBUTING.md).

## community results

structured scores only, out of 200, self-reported hardware, rescored by us from the linked answers before a row goes in. the first two rows are the original reference runs, as in [results/summary.json](results/summary.json): max 800 output tokens, Qwen at temperature 0 and Opus at 0.4. the rows after them are our own runs after release, with `scorer/run.py`; their answers files and generation metadata are published with the [v0.2.0 release](https://github.com/qvotvm/local-agent-bench/releases/tag/v0.2.0).

| model | quant | runtime | hardware | by | complete | numeric | citations | status | p50 |
|---|---|---|---|---|---:|---:|---:|---:|---:|
| Claude Opus 5.5, reference | hosted | Venice API, temperature 0.4 | cloud | quotumorg | 181 | 189 | 195 | 192 | 6.4 s |
| Qwen3-8B, thinking off, reference | MLX 4-bit g128 | mlx-lm 0.32.2, direct generate | Apple silicon Mac, 48 GiB | quotumorg | 154 | 197 | 197 | 160 | 2.1 s |
| Qwen3-8B, thinking on | MLX 4-bit g128 | LM Studio 0.4.25, max 4096 tokens | Apple silicon Mac, 48 GiB | quotumorg | 170 | 194 | 193 | 183 | 10.4 s |
| Qwen3.5-9B, thinking off | MLX 4-bit g64 | mlx_lm.server 0.32.2 | Apple silicon Mac, 48 GiB | quotumorg | 83 | 191 | 200 | 89 | 3.6 s |
| Qwen4-Max, thinking off | hosted | Venice API, temperature 0 | cloud | quotumorg | 164 | 191 | 200 | 173 | 3.0 s |

the same non-thinking Qwen weights scored 160 / 200 in a later `scorer/run.py` + `mlx_lm.server` rerun; the reference row keeps the original 154. see [the rerun disclosure](docs/contested.md#4-original-comparison-one-local-model-one-final-run-each). the thinking-on run used max 4096 output tokens, so its 170 is not a matched-settings comparison.

Qwen3.5-9B copied values and citations well but marked 66 historical questions "stale", a status the prompt reserves for questions about now. on the same 66 tasks Qwen3-8B and Opus answered "stale" 0 times.

Qwen4-Max ran on 16 Nov 2026 through Venice as `qwen-4-max:disable_thinking=true`, temperature 0, max 800 output tokens, one run of all 200 prompts. its answers, grading and summary are in [results/community](results/community/qwen-4-max.json). all 27 status misses were "incomplete" on tasks whose data was complete. with thinking on, the 800-token cap cut off 2 of 5 answers in a probe, so that mode was not run.

## limits

- fixed-retrieval question answering. tool choice was not tested.
- few independent days: 158 distinct facts after deduplicating repeated specification rules, 14 snapshot days, 16 task date groups. not enough to claim one model is better in general.
- explanations graded by an AI session against our own rubric, not by an independent human. a masked re-grade gave 35 for Opus; a second AI-session review gave 44. see [the grading limits](docs/contested.md#3-explanations-50-answers-original-grader-not-independent). indicative only.
- the original comparison uses one final run per model. temperature 0 vs 0.4 (client default), not matched; no seed sent for Opus. Opus served through the Venice API, and its latency includes network overhead.
- Qwen ran as the MLX 4-bit build, not full precision.
- the prompt was revised after a pilot with 17 completed attempts on Opus only.
- a SQL formatter that knows each task's intent passes all 200 structured checks, so those rows measure copy fidelity and status choice.
- all 11 of Opus's numeric misses are nulls next to a refusal (7) or an incomplete answer (4), which the gold penalises.
- stock models only, no fine-tuning. the original comparison tested one local model. later community runs are listed separately; an earlier wider comparison did not finish.
- the settlement data comes from quotum, the authors' own project.

## break it

found a scoring bug, a wrong gold answer or a fairer setting? open an issue. corrections go in [docs/contested.md](docs/contested.md) and a new version, with the old numbers kept.

## cite

see [CITATION.cff](CITATION.cff).

## license

code: MIT. text and figures: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
