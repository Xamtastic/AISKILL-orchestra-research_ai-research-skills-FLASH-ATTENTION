# Flash Attention - Fast Memory-Efficient Attention

Optimizes transformer attention with Flash Attention for 2-4x speedup and 10-20x memory reduction. Upgraded from a skill originally authored by @Orchestra-Research on GitHub.

Covers Flash Attention, the IO-aware attention algorithm that delivers 2-4x speedup and
10-20x memory reduction over naive attention through tiling and recomputation -- both the
zero-dependency path (PyTorch's native scaled_dot_product_attention, automatic on PyTorch
2.2+) and the standalone flash-attn library for finer control, plus the checklist for
retrofitting an existing model to use it and verifying the speedup and accuracy actually
hold. Bundled references cover Hugging Face Transformers integration and published
benchmark numbers.

Reach for this whenever transformer attention is a measured bottleneck (memory or latency)
in training or inference, or when integrating Flash Attention into an existing PyTorch
model that currently computes attention manually.

Converted from Orchestra-Research's AI-Research-SKILLs collection under an MIT license,
verified against the Cup and Ring Registry -- its content is unmodified from the original
author's instructions beyond the mechanical .aiskill packaging conversion.

**Version:** 1.0.0
**Author:** Xamtastic
**License:** MIT
**Package ID:** `com.xamtastic.ai-research-skills.flash-attention`
**Package UUID:** `3bec6683-8826-4c6e-afe6-438568f4f264`
**Homepage:** https://openaiskillpackage.com/

---

## Capabilities

- `filesystem.read`
- `filesystem.write`
- `process.exec`

## Permissions

- **`filesystem.read`** — paths: `**/*.py`
- **`filesystem.write`** — paths: `out*/**`
- **`process.exec`** — commands: `pip install *`, `python *.py *`

---

*Generated deterministically by `build_card.py` from `manifest.yaml` — do not hand-edit.
Re-run `build_card.py` after any `manifest.yaml` change, before packaging.*
