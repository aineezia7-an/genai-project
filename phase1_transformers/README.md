Phase 1: Transformer Architectures from Scratch

Small Transformers written in PyTorch without nn.Transformer
(d_model 128, 4 heads, 2-3 layers).

Files

- blocks.py: building blocks (positional encoding, scaled dot-product attention, multi-head attention, feed-forward, encoder layer, decoder layer)
- phase1-encoder-only.ipynb: BERT-style classifier (Math / Code / Logic), test accuracy 1.0
- phase1-decoder-only.ipynb: GPT-style causal language model on reasoning traces, held-out answer accuracy 0.17 (learns the format, not the arithmetic)
- phase1-encoder-decoder.ipynb: T5-style model that compresses a long reasoning text into a short answer, exact-match accuracy 0.9875
- phase1_encoder_loss.png, phase1_decoder_loss.png, phase1_encdec_loss.png: loss curves

Masks

- Padding mask: stops attention from using padding tokens
- Causal mask: stops each position from seeing later positions
