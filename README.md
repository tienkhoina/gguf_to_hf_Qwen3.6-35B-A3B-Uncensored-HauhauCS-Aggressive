# Qwen3.6-35B-A3B Q8_K_P → Hugging Face Safetensors Reconstruction

## Overview

This project contains a manually reconstructed Hugging Face Safetensors checkpoint recovered from the released Q8_K_P GGUF model of:

Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive

Source GGUF release:

https://huggingface.co/HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive/blob/main/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-Q8_K_P.gguf

The objective was to recover a Hugging Face-compatible checkpoint directly from the published GGUF model without access to the original training checkpoint.

---

## Background

The released model was only available as a quantized GGUF checkpoint.

No public documentation, conversion guide, or official tooling existed for reconstructing the original Hugging Face checkpoint from this specific release.

As a result, the entire reconstruction pipeline was developed through manual reverse engineering and tensor-level analysis.

---

## What Was Done

The reconstruction process involved:

- Parsing GGUF tensor metadata
- Reverse engineering GGUF tensor layouts
- Recovering tensor permutations
- Recovering tensor packing schemes
- Mapping GGUF tensor names back to Hugging Face naming conventions
- Reconstructing original tensor shapes
- Restoring Hugging Face shard organization
- Dequantizing Q8_K_P tensor blocks
- Rebuilding a Hugging Face-compatible Safetensors checkpoint

The goal was not simply to extract weights from GGUF, but to reproduce the original Hugging Face model structure as accurately as possible.

---

## Challenges

Several parts of the reconstruction required extensive investigation:

- Non-trivial tensor permutations
- Architecture-specific tensor mappings
- Different tensor storage layouts between GGUF and Hugging Face
- Quantized tensor block formats
- Checkpoint sharding reconstruction

Many tensor mappings could not be derived from public documentation and had to be recovered experimentally through validation and comparison.

---

## Current Status

### Language Model

- Successfully reconstructed
- Successfully dequantized from Q8_K_P
- Restored to Hugging Face Safetensors format
- Sharded checkpoint structure recovered

### Validation

Multiple tensor-level checks were performed during reconstruction, including:

- Shape verification
- Tensor mapping verification
- Quantization recovery validation
- Checkpoint consistency checks

---

## Technical Notes

This project focuses on reconstructing the language model weights contained within the GGUF checkpoint.

The reconstruction pipeline was implemented from scratch and was developed specifically for understanding and recovering the internal tensor structure of the released model.

The resulting checkpoint is intended for:

- Research
- Model interoperability
- Reverse engineering studies
- GGUF format analysis
- Checkpoint recovery experiments

---

## Disclaimer

This project is an independent reverse-engineering effort.

It is not affiliated with Qwen, Alibaba, Hugging Face, llama.cpp, or HauhauCS.

All credit for the original model and fine-tuning work belongs to their respective authors.

---

## Credits

Original model:

- Qwen3.6-35B-A3B

Uncensored release:

- HauhauCS

GGUF source:

- Q8_K_P release published in Discussion #21

Special thanks to:

- llama.cpp and the GGUF ecosystem for making the format accessible for research and analysis.
