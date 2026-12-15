# Dataset and leaderboard

The **Tool-Output Faithfulness Benchmark (TOFB)** is a synthetic dataset for checking whether compression preserves the facts an agent needs. It includes HTML, logs, JSON, tables, and plain text.

| Test cases | What the answer must recover |
| :-- | :-- |
| 50 single-fact cases | One target fact. |
| 6 multi-fact cases | The target fact and every required additional fact. |
| 6 distractor cases | The target fact without a conflicting value. |

## Load the dataset

```python
from datasets import load_dataset

cases = load_dataset("latencyslayer/tool-output-faithfulness", split="test")
case = cases[0]
print(case["question"], case["gold"])
```

The dataset also ships as `hf_dataset/data/tofb.jsonl` in the repository. The [dataset card](https://github.com/Akgithub2028/toolcondense/blob/main/hf_dataset/README.md) documents the schema, scoring, and regeneration.

## Submit a result

The leaderboard accepts results for answer faithfulness, structured-output recovery, and code-scored agent tasks. Include the budget, case count, scoring method, and a reproducible source. Follow the [submission guide](https://github.com/Akgithub2028/toolcondense/blob/main/leaderboard/SUBMISSION.md) to validate the JSON and regenerate the standings.
