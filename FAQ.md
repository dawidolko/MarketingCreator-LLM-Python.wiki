# FAQ

**Does it send anything to a paid API?**
No. Both models run in Ollama on your machine or in the Compose stack.

**A card is red but the copy reads fine. Why?**
The checks are strict rules, not a judgement. Hover the red dot to see the reason, for example "length: 34 words, allowed 35-90".

**How do I add a phrase the shop must never use?**
Add it to `forbidden_words` in `config.yaml`; the prompt and the check use the same list.

**Can I use another model?**
Yes. Set `TEXT_MODEL` or `VISION_MODEL` in `.env` and pull it with `ollama pull`. The published numbers are for `qwen2.5:7b` and `gemma3:4b` only.

**Is the copy ready to publish?**
No, it is a draft. A 7B model still makes mistakes in Polish inflection, so a person should read every piece.

**Why are the sample photos drawings?**
A script draws them, so the repository needs no real product photos.
