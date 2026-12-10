---
type: project
status: historical-experiment
tags: [llm, training, ramayana, nlp]
---

# Ramayan AI

## Goal
Train a small language model on Ramayana-related text and explore how well it can answer questions about the source material.

## Corpus
The English corpus was reported as a combination of:
- `JDhruv14/Ramayana`: approximately 18,585 records.
- Project Gutenberg: approximately 2,486 records.
- Combined corpus: approximately 21,072 records.
- Approximately 4.9 million characters.
- Training documents reported: approximately 18,964.
- Tokenizer: BPE, 8,000 tokens.

A path previously mentioned:
`/content/gdrive/MyDrive/ramayan-ai-english/data/processed/ramayana_english_corpus_v2.jsonl`

## Model and training notes
- Approximately 5,273,088 parameters.
- Tesla T4 GPU.
- FP32 model weights approximately 20.1 MiB.
- A smoke test used input shape `(2, 64)`.
- Training loss moved from around 8.439 at the first logged step to around 3.845 at step 200.
- A validation loss around 2.986 was reported after a training run.
- QA seed dataset: `ramayana_qa_seed.jsonl`, 20 examples.
- QA fine-tuning best validation loss reported: 4.3294.

## Key lesson
The generated answers were still awkward despite improving loss. This led to questions about:
- Next-token prediction versus instruction following.
- Data quality and coverage.
- QA dataset size.
- Prompt formatting.
- Evaluation beyond loss.
- Whether retrieval would improve factual grounding.

## Next useful experiments
- Build a held-out QA benchmark.
- Compare base model and fine-tuned model.
- Add retrieval over source passages.
- Evaluate factual accuracy and citation to source text.
- Keep training, validation, and test data separated.
