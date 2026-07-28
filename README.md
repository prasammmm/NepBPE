# NepBPE

A custom byte-pair encoding tokenizer for Nepali text, benchmarked against GPT-4o and Llama3 tokenizers.

## Structure

- `tokenizer/` — trained SentencePiece BPE tokenizer models (16k / 32k vocab)
- `training/` — scripts for training the tokenizer and a small language model on top of it
- `backend/` — FastAPI service that serves tokenizer/model comparisons
- `frontend/` — React + Vite web UI
- `benchmark/` — tokenizer benchmark results
- `data/` — raw and processed corpus data

## Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn app:app --reload
```

## Frontend

```bash
cd frontend
npm install
npm run dev
```

## Docker

```bash
docker build -t nepbpe .
docker run -p 7860:7860 nepbpe
```
