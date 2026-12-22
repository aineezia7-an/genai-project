# Gen AI project: Large Reasoning Models (Track A)

Student project for the Generative AI course (GIKI). Question: does fine-tuning change what a model can solve (pass@k), or only how reliably and briefly it answers?

## Structure

- phase1_transformers/: encoder-only, decoder-only and encoder-decoder Transformers from scratch in PyTorch
- phase2_peft_adaptation/: QLoRA fine-tuning of Qwen2.5-1.5B-Instruct on 546 verified GSM8K reasoning traces
- phase3_reasoning_synthesis/: Track A study (RLVR coverage and exploration): pass@k of the base vs the adapted model, and a reproduction of the authors' code in reproduction/

Note: the handout's folder list swaps the Phase 2 and Phase 3 names, so the folders here are named after their content.

Each folder has its own README.
