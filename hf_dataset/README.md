---
license: mit
task_categories:
- question-answering
- text-retrieval
language:
- en
tags:
- llm-agents
- tool-use
- context-compression
- faithfulness
- long-context
- evaluation
pretty_name: Tool-Output Faithfulness Benchmark (TOFB)
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: test
    path: data/tofb.jsonl
dataset_info:
  features:
  - name: id
    dtype: string
  - name: content_type
    dtype: string
  - name: category
    dtype: string
  - name: question
    dtype: string
  - name: gold
    dtype: string
  - name: all_of
    sequence: string
  - name: must_not
    sequence: string
  - name: tool_output
    dtype: string
  - name: tool_output_tokens
    dtype: int64
  splits:
  - name: test
    num_examples: 62
---

# Tool-Output Faithfulness Benchmark (TOFB)

TOFB is a **62-case synthetic dataset** for evaluating compression of LLM tool outputs. Each case contains a tool response, a question, and the facts a successful answer must recover. Run the same questions on full and compressed outputs to measure whether a shorter response still gives the model what it needs.

[ToolCondense repository](https://github.com/Akgithub2028/toolcondense) · [Benchmark guide](https://github.com/Akgithub2028/toolcondense/tree/main/benchmarks) · [Dataset on Hugging Face](https://huggingface.co/datasets/latencyslayer/tool-output-faithfulness)

## Load the dataset

With the Hugging Face `datasets` package installed, load the `test` split.

```python
from datasets import load_dataset

cases = load_dataset("latencyslayer/tool-output-faithfulness", split="test")
case = cases[0]
print(case["question"])
print(case["gold"])
```

From a ToolCondense checkout, the same exported records are available as `hf_dataset/data/tofb.jsonl`. Use `load_dataset("json", data_files={"test": "hf_dataset/data/tofb.jsonl"}, split="test")` to work from the local file.

## Dataset composition

| Category | Cases | What an answer must do |
| :-- | --: | :-- |
| `single` | 50 | Recover the target fact. |
| `multi` | 6 | Recover the target and all additional required facts. |
| `distractor` | 6 | Recover the target without returning a competing value. |

The split includes 18 plain-text, 14 JSON, 10 HTML, 10 log, and 10 tabular cases. The shipped records contain about 411,000 input tokens in total.

## Score a run

Give the model the same question with each version of the tool output. The [reference scorer](https://github.com/Akgithub2028/toolcondense/blob/main/eval/judge.py) normalizes case and punctuation, then checks for the gold phrase or sufficient overlap with its content words. It requires each `all_of` fact and rejects answers that match a `must_not` value.

The [evaluation harness](https://github.com/Akgithub2028/toolcondense/tree/main/eval) includes an offline retrieval model and adapters for model-backed runs. This export is the 62-case dataset. Some runs in the repository use a larger suite, so check the case count before comparing results.

## Schema

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable case id, e.g. `text-01`, `multi-03`, `distractor-05`. |
| `content_type` | string | `text` / `html` / `json` / `logs` / `tabular`. |
| `category` | string | `single` / `multi` / `distractor`. |
| `question` | string | The agent's goal; also the relevance query for compression. |
| `gold` | string | The fact that must be recovered. |
| `all_of` | list[string] | Additional facts that must *also* appear (multi). |
| `must_not` | list[string] | Distractor values that must *not* appear. |
| `tool_output` | string | The full, bloated tool output shown to the model. |
| `tool_output_tokens` | int | Token count of `tool_output` (cl100k). |

## Regenerate the export

From the ToolCondense repository root, run `python hf_dataset/export.py`. The generator produces synthetic tool responses from a fixed seed. Install the `tokens` extra to use `cl100k_base` counts when regenerating the token-count field.

## Dataset citation

```bibtex
@misc{akgithub20282026tofb,
  title  = {Tool-Output Faithfulness Benchmark (TOFB)},
  author = {Akgithub2028},
  year   = {2026},
  howpublished = {\url{https://huggingface.co/datasets/latencyslayer/tool-output-faithfulness}},
  note   = {Companion dataset to toolcondense}
}
```

## License

MIT. The tool responses are generated synthetic examples.
