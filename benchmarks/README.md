# ToolCondense benchmarks

[Project overview](../README.md) · [Dataset card](../hf_dataset/README.md) · [TOFB leaderboard](../leaderboard/LEADERBOARD.md)

Use these benchmarks to measure how many tokens compression saves, which answers and fields survive, and whether an agent can still complete a task that depends on those fields.

## Try it locally

Run these from the repository root. Both evaluation commands use an offline retrieval model unless you select another model.

```bash
python benchmark.py
python run_faithfulness.py --model offline
python run_baselines.py --model offline --budgets 128,256,800
```

For `cl100k_base` token counts, install the optional tokenizer with `python -m pip install '.[tokens]'`. The script reports whether exact counting is active.

## Synthetic compression demo

[`benchmark.py`](../benchmark.py) generates five tool outputs, with a 400-token budget per output and a query keyed to the planted fact. These totals were measured with the default character-based token estimator.

| Tool output | Before | After | Tokens saved |
| :-- | --: | --: | --: |
| Web page (HTML) | 3,263 | 60 | 98.2% |
| REST response (JSON) | 12,138 | 44 | 99.6% |
| Server logs | 4,706 | 360 | 92.4% |
| CSV export | 6,045 | 359 | 94.1% |
| Long document | 11,084 | 161 | 98.5% |
| **Total** | **37,236** | **984** | **97.4%** |

> [!NOTE]
> This demo isolates token reduction on synthetic, query-targeted inputs. Use the answer-scoring and agent-task runs to check whether a token budget preserves the information your workflow needs.

## Pick a benchmark

| What you want to measure | Runner | Results |
| :-- | :-- | :-- |
| Answer accuracy on full vs. compressed outputs | [`run_faithfulness.py`](../run_faithfulness.py) | [Model comparison](COMPARISON.md) and [saved runs](runs/) |
| Comparison with truncation, RAG top-k, and other baselines | [`run_baselines.py`](../run_baselines.py) | [Baseline comparisons](BASELINES.md) |
| Accuracy and structured-output recovery across models | [`run_frontier.py`](../run_frontier.py) | [Frontier results](FRONTIER.md) |
| Parse and compute with compressed outputs | [`run_agent_tasks.py`](../run_agent_tasks.py) | [Agent-task results](AGENT_TASKS.md) |
| Success over multiple tool calls | [`run_agentbench.py`](../run_agentbench.py) | [Multi-step task results](AGENTBENCH.md) |
| Which compression components affect results | [`run_ablation.py`](../run_ablation.py) | [Component ablation](ABLATION.md) |
| Task success in an external agent environment | [`run_taubench.py`](../run_taubench.py) | Runner output, including per-task results and reproducibility metadata |
| Compression in front of a hosted model | [`run_proxy.py`](../run_proxy.py) | [Hosted proxy experiment](ONLINE_GROQ.md) |

The saved local-model faithfulness runs cover 62 cases. At a 128-token budget, answer accuracy changed from 13% to 84% for Mistral 7B and from 23% to 73% for Llama 3.1 8B. These results are specific to the cases and model configurations in those runs. The comparison includes confidence intervals and links to the underlying reports.

The current offline runners and the frontier runs use a 66-case suite. Compare methods within the same case set, judge, and budget. Use `python run_frontier.py --dry-run` to check model and credential requirements before a hosted run.
