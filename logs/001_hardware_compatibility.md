# Experimental Log 001 — Hardware Compatibility

**Date:** 18 December 2026  
**Status:** Completed

## Objective

Verify whether NVIDIA NeuralMTI and the Aerial ISAC SDK can operate on a Windows laptop without an NVIDIA CUDA-compatible GPU.

## Hardware and Software

| Component | Configuration |
|---|---|
| Processor | Intel Core Ultra 5 125H |
| GPU | Intel Arc integrated graphics |
| RAM | 16 GB |
| Operating system | Windows 11 |
| Python | 3.12 |
| Framework | PyTorch XPU |
| Simulation backend | LLVM CPU |

## Experiment 1 — GPU Training Test

A synthetic neural network was trained using the Intel XPU backend.

| Metric | Result |
|---|---:|
| Parameters | 1,312,000 |
| Training steps | 10 |
| Initial loss | 1.031039 |
| Final loss | 0.085186 |
| Training duration | 1.480 seconds |

The experiment confirmed successful forward propagation, backward propagation and optimizer execution.

## Experiment 2 — NeuralMTI Architecture Test

| Metric | Result |
|---|---:|
| Model parameters | 1,351,841 |
| Input dimensions | 1 × 7 × 128 × 128 |
| Output dimensions | 1 × 1 × 128 × 128 |
| Training steps | 5 |
| Initial loss | 8.712090 |
| Final loss | 8.707627 |
| Training duration | 12.206 seconds |
| Reported peak allocated GPU memory | 133.75 MB |

## Experiment 3 — Simulation Backend Verification

| Backend | Availability |
|---|---|
| LLVM CPU | Available |
| CUDA | Unavailable |
| PyTorch XPU | Available |

## Observations

- NeuralMTI architecture execution was verified on Intel Arc.
- PyTorch XPU supported the artificial-data training test.
- Sionna RT simulation required CPU execution on this machine.
- The pretrained NeuralMTI checkpoint download was approximately 5.18 MiB.

## Conclusion

The NeuralMTI architecture can execute on the tested Intel Arc XPU configuration. However, the absence of CUDA support for ray-tracing made large-scale dataset generation computationally expensive.

These tests establish hardware compatibility, not target detection accuracy or real-world sensing performance.

## Next Step

Generate a small synthetic dataset using the CPU backend and investigate pretrained model fine-tuning.
