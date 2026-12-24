# Quantization: INT8, INT4, and GGUF

**Prerequisites:** [Prefill, decode, and memory bandwidth](03-prefill-decode-and-memory-bandwidth.md), [Mixed precision: BF16 and FP8](../03-pretraining/05-mixed-precision-bf16-and-fp8.md)

A 70-billion-parameter model in BF16 takes **140 GB** of memory — requiring two $30,000 H100 GPUs just to load the weights! Yet neural network weights at inference time are remarkably noisy and redundant: you do **not** need 16 bits of precision per weight to produce nearly identical text. **Quantization** maps 16-bit floating-point weights down to **8-bit, 4-bit, or even lower-bit integers**, simultaneously cutting VRAM by **4×** and making single-user decoding up to **3–4× faster** (because decode is memory-bandwidth-bound!).

```mermaid
flowchart LR
    W["BF16 Weight Block<br/>(e.g., 32–128 floats)"] --> S["Compute scale s = max(|W|) / 7"]
    S --> Q["Quantize to INT4:<br/>q = round(W / s) ∈ [-8, 7]"]
    Q --> ST["Store 4-bit ints + 1 FP16 scale<br/>(~4.5 bits/weight total!)"]
    ST --> DQ["At Inference: Dequantize on-the-fly<br/>inside SRAM → Fast Matmul"]
```

## How affine / group-wise quantization works

To compress a block of FP16 weights into 4-bit signed integers (which only have 16 discrete levels, `-8..+7`), divide the block by a **scale factor** `s = max(|W|) / 7` and round to the nearest integer.

If you use one single scale factor for an entire giant weight matrix, a single huge outlier value stretches the grid so thinly that 99% of normal weights collapse to zero! The fix is **group-wise quantization**: slice weights into tiny groups of 32, 64, or 128 consecutive numbers, each getting its own FP16 scale factor. That costs only ~0.25–0.5 extra bits per weight while preserving high fidelity!

## Handling outliers: GPTQ, AWQ, and GGUF

Researchers discovered a striking empirical fact about large Transformers (Dettmers et al., *LLM.int8()*): at scale (>6B parameters), a tiny fraction (~0.1%) of activation channels consistently carry **100× larger magnitudes** than normal channels, and zeroing or clipping them destroys perplexity! Modern **Post-Training Quantization (PTQ)** algorithms protect those crucial weights using a small calibration dataset:

- **GPTQ:** quantizes weights column by column using second-order Hessian curvature to adjust remaining unquantized weights and compensate for rounding error.
- **AWQ (Activation-Aware Weight Quantization):** identifies the ~1% most salient weight channels (those multiplied by large activations) and scales them up before quantization so they suffer minimal rounding error — fast, hardware-friendly, and standard on GPU servers.
- **GGUF (`llama.cpp`):** Georgi Gerganov's single-file container format supporting mixed-precision "K-quants" (like `Q4_K_M`, keeping sensitive attention/embedding layers at 6-bit while quantizing bulk MLP weights to 4-bit), allowing a 70B model (~40 GB) to run locally on a Mac Studio or consumer GPU!

Empirically, well-done **INT8** quantization is nearly lossless, and **4-bit (AWQ / Q4_K_M)** retains ~98–99% of BF16 benchmark performance while shrinking a 140 GB model down to ~38 GB — making a 4-bit 70B model far smarter than a 16-bit 13B model of the same memory footprint!

## Key ideas

- Quantization compresses 16-bit weights to 8-bit or 4-bit integers using group-wise scaling factors, cutting VRAM by 2×–4× and directly speeding up memory-bound decoding.
- Preserving a tiny subset of high-magnitude outlier channels (via AWQ, GPTQ, or GGUF mixed K-quants) keeps 4-bit models nearly as accurate as BF16.
- For a fixed memory budget, a larger 4-bit quantized model almost always outperforms a smaller 16-bit model.

## Where this leads

- Next: [Speculative decoding](06-speculative-decoding.md)
- Related: [Mixed precision: BF16 and FP8](../03-pretraining/05-mixed-precision-bf16-and-fp8.md)
