# Architecture

```text
product facts ----------------------------+
product photo -> gemma3:4b -> JSON -------+-> prompt -> qwen2.5:7b -> JSON -> 5 checks -> card, CSV, report
```

1. **Input.** A form, the command line or a row of a CSV gives the name, features, audience, keyword and language. A photo is first turned into the same fields.
2. **Prompt.** One system prompt allows only the given facts and names the forbidden phrases. The message adds the rule of the format, the voice and the keyword.
3. **Schema.** The model answers in JSON that follows a schema. An unreadable answer is retried once with the next seed and then reported; it never stops a batch.
4. **Checks.** Length, keyword (by word stems), forbidden phrases, language, number of hashtags.
5. **Output.** A card in the web app, a panel in the terminal, or files.

| Module in [`src/marketer/`](https://github.com/dawidolko/MarketingCreator-LLM-Python/tree/main/src/marketer) | Role |
| --- | --- |
| `config.py`, `llm.py` | Settings and the Ollama client |
| `products.py`, `vision.py` | Products from a CSV or a photo |
| `prompts.py`, `schema.py`, `generate.py` | Prompt, answer schema, writing |
| `quality.py`, `metrics.py` | The checks; measures of style |
| `batch.py`, `campaign.py`, `report.py` | Catalogue runs, variants, report and chart |
| `service.py` | One entry point for both interfaces |
| `cli/`, `web/` | Commands; Gradio app with one module per view |

Models, sampling options, length limits and forbidden phrases live in [`config.yaml`](https://github.com/dawidolko/MarketingCreator-LLM-Python/blob/main/config.yaml).

![Parameters view: two temperatures compared side by side with style measures, above the table of every Ollama parameter](https://raw.githubusercontent.com/dawidolko/MarketingCreator-LLM-Python/main/docs/screenshots/05_parameters.png)
