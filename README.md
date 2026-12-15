# Concentrate AI API Exercise

A small script that sends the same prompts to two language models through the Concentrate AI API and records response time and answer length for each, so the models can be compared side by side.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

## What it does

`script.py` loops over models, prompts and temperatures. For each call it records the model, prompt, temperature, response time, answer length and the answer text, then saves everything to `results.csv`.

Configured in the script:
- Models: `llama-3.2-1b-instruct` and `gpt-oss-120b`
- Prompts: explain supervised vs unsupervised learning; write a Python function to reverse a string; summarize World War 1 in 5 sentences
- Temperature: 0.7

## Results (`results.csv`, 6 calls)

| Model | Calls | Avg response time | Avg answer length (characters) | Errors |
|---|---|---|---|---|
| llama-3.2-1b-instruct | 3 | 2.89 s | 1,799 | 0 |
| gpt-oss-120b | 3 | 1.79 s | 230 | 1 |

This is a tiny sample, so treat it as a demonstration of the method and not a benchmark. The error count includes calls that returned an HTTP error such as 402 (insufficient credits), which also shortens the average answer length for that model.

## Run it

```bash
pip install requests pandas python-dotenv
cp .env.example .env      # then fill in your key
python script.py
```

`.env` needs `API_KEY` and `API_URL`. Never commit your real key.

## Security note

Earlier commits tracked a `.env` file and VS Code `.history/` copies. They are no longer tracked by this branch and `.env` is now ignored. They remain in git history, so **rotate the key** instead of relying on the cleanup.
