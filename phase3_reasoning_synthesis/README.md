# Phase 3: Track A (RLVR coverage and exploration)

Question: does LoRA fine-tuning on a model's own verified answers change what it can solve (pass@k), or only how consistently and how briefly it answers?

Setup: Qwen2.5-1.5B-Instruct (4-bit), 100 GSM8K test problems, 32 samples per problem, temperature 0.8, top_p 0.95.

## Files

- Phase3_passk_v2.ipynb: sampling code (base and adapted model)
- phase3-analysiss.ipynb: pass@k, bootstrap intervals, three scoring rules
- samples_adapted.jsonl: adapted model, 400-token limit
- samples_base.jsonl: base model, 400-token limit
- samples_base_800.jsonl: base model, 800-token limit
- phase3_three_way.png, phase3_three_way.json: results

## Main findings

- Base at 400 tokens trailed the adapted model by 4-5 points, but 18% of its answers were cut off.
- With 800 tokens (0.3% cut off) no reliable accuracy difference remains at any k.
- The adapter changed format (98.7% vs 0%) and length (169 vs 303 tokens).

## Limits

100 problems, one run, no fixed seed, adapted model run only at 400 tokens, three answer-scoring rules defined after seeing the first results.
