# Getting Started

All three systems are covered step by step in [`docs/setup.md`](https://github.com/dawidolko/MarketingCreator-LLM-Python/blob/main/docs/setup.md).

## Run with Docker

```bash
git clone https://github.com/dawidolko/MarketingCreator-LLM-Python.git
cd MarketingCreator-LLM-Python
docker compose -f .tools/docker/docker-compose.yml up --build
```

This starts Ollama, pulls the two models on the first run (about 8 GB) and serves the app at http://localhost:7870. `start.bat` on Windows does the same and waits until the app answers.

On a Mac, Docker cannot use the Apple GPU. Install [Ollama](https://ollama.com/download) natively and run `./start.sh`; only the app then runs in a container:

```bash
OLLAMA_HOST=http://host.docker.internal:11434 \
  docker compose -f .tools/docker/docker-compose.yml up --build --no-deps app
```

Open the app, pick a product in step 1 and press **Write copy**.

## Run on the host

Python 3.11 or newer and Ollama:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e .
ollama pull qwen2.5:7b && ollama pull gemma3:4b
marketer check
```

## Commands

| Command | What it does |
| --- | --- |
| `marketer check` | Is Ollama up and are both models pulled? |
| `marketer write --id 4` | All four formats for product 4 of `data/products.csv` |
| `marketer write --name "..." --features "a;b" --keyword "..."` | A product typed by hand |
| `marketer image data/images/sneaker.png --format post` | Describes a photo, then writes from it |
| `marketer batch data/products.csv -o out/batch --limit 5` | A catalogue run |
| `marketer campaign --id 6 --format slogan` | Six variants |
| `marketer compare temperature --low 0.1 --high 1.5` | Two values of one parameter |
| `marketer web` | The web app |

## Tests

```bash
pytest            # a fake model, no Ollama needed
```
