# Phase 3.2: reproduction with the authors' code

Code: LeapLabTHU/limit-of-RLVR (math evaluation, vLLM 0.6.3, Python 3.10 environment on Kaggle T4).
Models: Qwen2.5-1.5B (base) and hkust-nlp/Qwen-2.5-1.5B-SimpleRL-Zoo (RL-trained).
Benchmark: GSM8K test, first 100 problems, 32 samples each, prompt qwen-boxed, temperature 0.6, top_p 0.95, max 1024 tokens, seed 1.

## pass@k (%)

| k | Base 1.5B | SimpleRL-Zoo 1.5B |
|---|---|---|
| 1 | 11.6 | 45.9 |
| 2 | 20.7 | 63.7 |
| 4 | 34.9 | 79.5 |
| 8 | 53.8 | 89.4 |
| 16 | 74.7 | 93.2 |
| 32 | 91.0 | 95.0 |

Empty samples (no boxed answer): 65 (base), 27 (RL). Run time: 29:44 and 20:50.

## Changes needed to run on a T4

- dtype="half" added to the LLM call in math_eval.py (a T4 has no bfloat16)
- one GPU only (CUDA_VISIBLE_DEVICES=0)
- 1024 max tokens (the authors use 16000), 100 problems, 32 samples, one seed

## Files

- the zipped (or extracted) evaluation outputs for the two models
