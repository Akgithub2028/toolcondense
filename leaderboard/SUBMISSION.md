# Submit a TOFB leaderboard result

[Leaderboard](LEADERBOARD.md) · [Benchmark guide](../benchmarks/README.md) · [Dataset card](../hf_dataset/README.md)

The Tool-Output Faithfulness Benchmark (TOFB) compares methods for compressing agent tool outputs. Submit a result with its case count, budget, scoring method, and source so other contributors can reproduce the comparison.

## Choose a track

| Track | What it measures | Scorer |
| :-- | :-- | :-- |
| `faithfulness` | Whether the answer retains the needed fact. | Offline retrieval or model-backed answers, scored against the benchmark’s gold facts. |
| `downstream_extractability` | Whether code can parse the compressed output and recover the gold fact. | Deterministic JSON or CSV checks. |
| `agent_tasks` | Whether an agent can parse the output and compute the right result. | Deterministic parsing and arithmetic. |

Use the standard 128-, 256-, or 800-token budgets for comparable entries. Keep the case set and scoring method consistent across the methods you compare.

## Add and validate a result

1. Run a [benchmark script](../benchmarks/README.md#pick-a-benchmark) or provide an equivalent reproducible command in your entry’s `source` field.
2. Add an object to `entries` in [`results.json`](results.json) for each method, track, model, and budget. Include `method`, `track`, `metric`, `value` (a rate from 0 to 1), `n`, and `source`. If `vs_rag_topk.significant` is true, include its paired `mcnemar_p` value below 0.05.
3. Validate your entries and regenerate the standings from the repository root.

   ```bash
   python leaderboard/validate.py --render > leaderboard/LEADERBOARD.md
   ```

4. Open a pull request with the JSON entry and regenerated Markdown. CI checks the entries and verifies that the standings match.

## Cite the project

Akgithub2028. *ToolCondense*. [Project repository](https://github.com/Akgithub2028/toolcondense).
