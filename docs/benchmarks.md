# Benchmarks

ToolCondense tracks token savings, answer accuracy, recovery of structured data, and multi-step task success. The repository ships reproducible benchmark runners and the artifacts from recorded runs.

## Run the local checks

From the repository root, run the synthetic token demo and the offline evaluation harnesses.

```bash
python benchmark.py
python run_faithfulness.py --model offline
python run_baselines.py --model offline --budgets 128,256,800
```

The checked-in synthetic demo produces roughly **97% token savings** across five query-targeted inputs at a 400-token target per output, using estimated token counts. Use `python -m pip install '.[tokens]'` if you want the optional `cl100k_base` tokenizer. Exact and heuristic counts can lead to different selections and totals.

| What you want to measure | Results |
| :-- | :-- |
| Answer accuracy on full and compressed outputs | [Local model comparison](https://github.com/Akgithub2028/toolcondense/blob/main/benchmarks/COMPARISON.md) |
| Comparisons with truncation, RAG, and other baselines | [Baseline results](https://github.com/Akgithub2028/toolcondense/blob/main/benchmarks/BASELINES.md) |
| Structured output and recovery across larger models | [Frontier-model matrix](https://github.com/Akgithub2028/toolcondense/blob/main/benchmarks/FRONTIER.md) |
| Task success across multiple tool calls | [Multi-step agent benchmark](https://github.com/Akgithub2028/toolcondense/blob/main/benchmarks/AGENTBENCH.md) |

!!! note "Compare like for like"
    The exported dataset has 62 cases, and the current offline and frontier runners evaluate 66. Compare results from the same case set, model or judge, and token budget. Use `python run_frontier.py --dry-run` to verify a hosted run’s model and credential requirements.

For more runners and benchmark provenance, see the [repository benchmark guide](https://github.com/Akgithub2028/toolcondense/tree/main/benchmarks).
