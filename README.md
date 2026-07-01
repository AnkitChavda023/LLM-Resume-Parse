# Resume Entity Extraction

A Streamlit app that turns resumes (PDF or image) into structured JSON using OCR and a local LLM (Ollama), with a built-in evaluation mode that reports Precision, Recall and F1 per field. Built for Assignment 3 (task T13.1, Resume Parser).

## Demo

▶️ [Watch the demo video](Assets/Demo.mp4)

## Features

- **Parse One Resume**: choose schema fields, upload a PDF or image, run extraction, then review, edit and download the JSON.
- **Evaluate Quality**: compare extraction against labeled samples and get per-field Precision / Recall / F1.

## Project structure

```
app.py                  Streamlit entry point
resume_parser/
  ocr_extractor.py      Text and link extraction from PDFs and images
  llm_parser.py         Prompting, Ollama calls, JSON repair, caching
  schema.py             Pydantic schema and field definitions
  evaluator.py          Metrics against labeled data
data/                   Labels (NER JSON), sample resumes
Assets/                 Demo video
docs/                   Report (LaTeX / PDF / Markdown), screenshots
.streamlit/config.toml  UI theme and upload limit
```

## Setup

1. Install [Ollama](https://ollama.com) and pull the model:
   ```
   ollama pull llama3.2
   ```
2. Create and activate a virtual environment:
   ```
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1      # PowerShell
   ```
3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

Optional environment variables (can go in a `.env` file): `OLLAMA_MODEL` (default `llama3.2:3b`) and `OLLAMA_HOST` (default `http://localhost:11434`).

## Run

```
streamlit run app.py
```

Open the URL printed in the terminal.

## How it works

1. **Input**: the UI accepts a PDF or image and reads it in memory.
2. **OCR and links**: text is extracted and URLs are detected and classified (LinkedIn, GitHub, etc.).
3. **Field selection**: only the schema fields you pick are requested.
4. **Prompting**: a strict JSON template and annotated schema go into the prompt.
5. **Inference**: local Ollama is called with deterministic settings and returns JSON only.
6. **Parse and repair**: the JSON is parsed, lightly repaired if needed, and extra keys are dropped.
7. **Normalize and validate**: strings, lists, dates and phone numbers are cleaned, then checked by the Pydantic schema.
8. **Cache**: results are cached by a hash of text, model, fields and truncation.
9. **Evaluate**: labeled data is mapped to schema fields and Precision / Recall / F1 are computed.

## Branches

- `ollama-basic`: simpler single-prompt pipeline.
- `prompt-based-fine-tuning`: section-wise prompting, caching and a structured schema.

## Data and results

- Labels: `data/Entity Recognition in Resumes.json`
- Resume samples: `data/Resume.csv`
- Evaluation output: `results/` (git-ignored, created on each run)
- Full write-up: `docs/`
