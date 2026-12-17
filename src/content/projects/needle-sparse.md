---
title: Needle-Sparse
tagline: Sparse tensors for a deep learning framework, from CUDA kernels and autograd up to a planner that picks each layer's storage format.
summary: "Sparse tensors for a deep learning framework: CUDA kernels, autograd, a planner that picks each layer's storage format, and sparse attention that trains in 3.2× less GPU memory than dense."
date: '2026'
group: featured
order: 4
role: CMU 10-714 Deep Learning Systems final project · Team of 3 · I built the format planner, the editor extension, sparse autograd, the 2:4, COO and ELL formats, pruning, most of the CUDA kernels and most of the experiments
tech: []
media: ../../assets/media/needle-sparse-flock.png
mediaAlt: A graph network trained with Needle-Sparse learns the boids flocking rules, then runs on its own from the same start. Each bird sees about 12 neighbors, so every step is a sparse matrix product.
video: /media/needle-sparse-flock.mp4
results:
  - value: 3.2×
    metric: less GPU memory training a transformer
    baseline: sparse vs. dense attention, 1.9 vs. 6.0 GiB
  - value: 39×
    metric: faster simulator step at 2,000 birds
    baseline: 98 ms sparse vs. 3.8 s dense
  - value: 8.3×
    metric: faster bag-of-words model on a T4
    baseline: as planned vs. as written
---

## How it's built

Sparse tensors run through the whole framework, from the kernels up, so a sparse value can sit anywhere in a model and still train with `backward()`.

![Needle-Sparse in five layers. Tools: ndl.plan, the static checker, the VS Code extension and the step profiler. Layers: SparseMultiHeadAttention, SparseLinear, SparseConv, EmbeddingBag. Autograd: spmm, sddmm, sparse_softmax, topk, to_sparse. Storage: CSR, BSR, DIA, COO, ELL and 2:4. Kernels: NumPy, C++ CPU and CUDA](../../assets/media/needle-sparse-stack.svg)

## Example

The planner measures a model, then converts to sparse storage only where it pays off. The weights and outputs don't change.

```
model = nn.Sequential(nn.Linear(784, 4096), nn.ReLU(),
                      nn.TopK(16), nn.Linear(4096, 784))

p = ndl.plan(model, input_shape=(256, 784), device=ndl.cuda())
print(p.explain())     # where it converts, and why
fast = p.apply()       # same weights, conversions inserted
```

## Sparse attention

A transformer learns to decrypt a substitution cipher, 1,024 tokens at a time. With sparse attention each token attends to the 16 before it and the 8 that hold the key. The dense baseline runs full causal attention through the same kernels. Same model, data and seed, on a Tesla T4.

![The sparse attention mask, drawn at 32 tokens: each query attends to the key tokens at the start and a band of recent tokens. Every other score that dense causal attention would compute is skipped. CSR stores only the attended column indices of each row. At 1,024 tokens that is 25,300 scores per head instead of 524,800](../../assets/media/needle-sparse-attention.svg)

| | sparse attention | dense attention |
|---|---|---|
| held-out accuracy after 800 steps | 100% | 86.2% |
| training step, median | 362 ms | 405 ms |
| peak GPU memory, training | 1.9 GiB | 6.0 GiB |
| attention scores per head | 25,300 | 524,800 |

![Held-out accuracy over 800 training steps: sparse attention reaches 98% by step 250, dense attention reaches 86% at step 800](../../assets/media/needle-sparse.png)

Dense attention gets there too, reaching 98.5% after about 1,050 steps in a longer run. Each step is only 1.1× faster, since at this size most of a step is spent outside attention. The large gains are memory and learning speed.

## Graphs

The simulator in the video is a graph network. Every step rebuilds the radius graph as CSR incidence matrices, so message passing is gathers and a scatter, all sparse matrix products. The dense version computes all N² pairs with a mask, with the same weights and the same outputs.

![Time per simulator step on a T4 against the number of birds: sparse grows from 42 ms at 500 birds to 337 ms at 8,000; dense grows from 314 ms to 3.8 s at 2,000 and runs out of GPU memory at 4,000](../../assets/media/needle-sparse-scaling.png)

Trained only on 500 birds, the model tracks the true rules with the same error at 2,000.

## The planner

For the autoencoder in the example, `ndl.plan` times every layer in every format it may take, then finds the cheapest path through the layer boundaries. A value may only become sparse where its zeros would get zero gradient anyway, so training is unchanged.

![The planner's choices for a TopK autoencoder. At each layer boundary the value may be dense, CSR, BSR, COO or ELL where that is allowed. The chosen path converts the input to 4×4 BSR, stays dense through ReLU and TopK, converts to CSR before the last Linear, and ends dense: 136 ms per step estimated against 594 ms all dense, measured 4.4× faster on CPU](../../assets/media/needle-sparse-planner.svg)

Speedup of the planned model over the same model stored densely. Outputs match to within 1e-7.

| model | CPU | T4 |
|---|---|---|
| TopK autoencoder, training | 4.4× | 1.6× |
| bag-of-words classifier, inference | 58× | 8.3× |

On the autoencoder, sweeping the sparsity level, the planner picked the fastest placement found by brute force at all 10 levels on the T4, and came within 6% of it on CPU.

## Kernels

A teammate's warp-level CSR kernel against NVIDIA's cuBLAS, multiplying a sparse 2048 × 2048 matrix by a dense 2048 × 64 one on a T4.

| nonzeros | speedup over cuBLAS |
|---|---|
| 0.1% | 7.6× |
| 1% | 5.4× |
| 5% | 2.3× |
| 10% | 1.6× |
| 20% | 0.85× |

## What's in it

```
formats      CSR, BSR, DIA, COO, ELL and 2:4, on NumPy, C++ and CUDA backends
kernels      SpMM, SDDMM, TopK and format conversion on the GPU, batched over heads
autograd     gradients that stay on the sparse pattern, fused Adam and SGD
layers       sparse attention, linear, conv and embedding layers, magnitude pruning
planner      measured cost model + dynamic programming over storage formats
editor       VS Code extension: inline sparsity types, errors, one-click optimize
```

More than 700 tests, run on CPU and on a T4. The source is private because it builds on the course's homework code.
