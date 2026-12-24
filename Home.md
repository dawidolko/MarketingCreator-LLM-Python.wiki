# Marketing Creator

Give it a product or a photo of one, and it writes ad headlines, slogans, descriptions and social posts in Polish or English with a model on your own machine. Every piece is checked for length, keyword, forbidden phrases, language and hashtags before a person reads it.

It is a team project of the *Introduction to Large Language Models* course at the University of Rzeszów. Everything runs locally in Ollama with no paid API. There is no hosted demo; the web app runs on your machine on port 7870. Screenshots are in [`docs/screenshots/`](https://github.com/dawidolko/MarketingCreator-LLM-Python/tree/main/docs/screenshots).

## Features

- Four formats and three voices (formal, casual, playful) in two languages
- Copy from a photo: `gemma3:4b` describes the product, `qwen2.5:7b` writes
- A catalogue run: a CSV of products in, a CSV, a Markdown catalogue, a report and a chart out
- Campaign variants across voices and temperatures
- A side-by-side comparison of one model parameter
- Five checks on every piece, each failure with its reason
- A command line and a web app with five views, Polish and English, light and dark

## Results

One run over 20 products and four formats gave 80 pieces; 66 passed every check (82.5%), at 2.91 s per piece on an Apple GPU. The files are in [`examples/batch/`](https://github.com/dawidolko/MarketingCreator-LLM-Python/tree/main/examples/batch).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture|Architecture]]
- [[Deployment|Deployment]]
- [[FAQ|FAQ]]
- [[Support|Support]]

Licence: [MIT](https://github.com/dawidolko/MarketingCreator-LLM-Python/blob/main/LICENSE)
