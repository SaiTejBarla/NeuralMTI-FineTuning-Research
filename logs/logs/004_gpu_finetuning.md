# Experimental Log 004 — GPU Fine-Tuning

**Date:** 19 December 2026  
**Experiment IDs:** FT-002 and FT-003  
**Status:** Completed

## Objective

Investigate the effect of increasing synthetic training dataset size on NeuralMTI performance while maintaining comparable training configurations and identical validation and test sets.

## Model Configuration

| Parameter | Value |
|---|---|
| Base model | NVIDIA NeuralMTI v0.1.0 |
| Architecture | U-Net with Swin attention bottleneck |
| Trainable parameters | 1,351,841 |
| Original checkpoint download | Approximately 5.18 MiB |
| GPU | NVIDIA RTX 4060 |
| VRAM | 8 GB |
| Framework | PyTorch CUDA |

Both experiments initialized independently from the original NVIDIA pretrained checkpoint.

## Training Configuration

| Hyperparameter | Value |
|---|---|
| Epochs | 3 |
| Batch size | 8 |
| Learning rate | 0.0001 |
| Precision | BF16 autocast |
| DataLoader workers | 0 |
| Input channels | 7 |
| Span | 5 |
| Temporal span | 8 |
| Temporal fallback | real |
| Rollout | 2 |
| Consistency weight | 0.10 |
| Floor penalty weight | 0.10 |
| Trajectory weight | 0.30 |
| Trajectory threshold | 5 dB |
| Keep threshold | 12 dB |
| CVaR fraction | 0.05 |
| Attenuation-only head | Enabled |
| Seed | 2026 |

The original checkpoint DSP configuration was retained.

## Dataset Comparison

| Metric | FT-002 | FT-003 |
|---|---:|---:|
| Training simulations | 14 | 28 |
| Training anchors | 8,960 | 17,920 |
| Validation anchors | 3,840 | 3,840 |
| Test anchors | 3,840 | 3,840 |
| Rollouts | 8,904 | 17,808 |
| Real temporal coverage | 95% | 95% |
| Training duration | 6.3 min | 12.6 min |

## Identity Baseline

| Metric | Value |
|---|---:|
| Objective | 48.105 |
| Keep loss | 5.656 |
| Flat loss | 11.466 |
| Validation error | 8.587 dB |
| Keep stratum | 3.13% |
| Keep bias | +2.189 dB |

## Experiment FT-002

### Epoch Results

| Metric | Epoch 0 | Epoch 2 |
|---|---:|---:|
| Training objective | 19.412 | 14.289 |
| Validation objective | 14.061 | 13.374 |
| Keep loss | 8.796 | 8.137 |
| Flat loss | 4.856 | 4.960 |
| Keep bias | -8.454 dB | -7.835 dB |
| Peak loss | 6.82 | 5.96 |
| Consistency loss | 0.963 | 0.888 |

Best objective: 13.374.

Reduction relative to identity: approximately 72.20%.

Saved checkpoint: `neural_mti_gpu_ft002.pt`.

## Experiment FT-003

### Epoch Results

| Metric | Epoch 0 | Epoch 2 |
|---|---:|---:|
| Training objective | 18.067 | 13.811 |
| Validation objective | 13.585 | 12.895 |
| Keep loss | 8.506 | 7.594 |
| Flat loss | 5.206 | 4.952 |
| Keep bias | -8.264 dB | -7.350 dB |
| Peak loss | 6.45 | 5.47 |
| Consistency loss | 0.888 | 0.841 |

Best objective: 12.895.

Reduction relative to identity: approximately 73.19%.

Saved checkpoint: `neural_mti_gpu_ft003.pt`.

## Comparative Training Results

| Metric | FT-002 | FT-003 | Improvement |
|---|---:|---:|---:|
| Validation objective | 13.374 | 12.895 | 3.58% |
| Keep loss | 8.137 | 7.594 | 6.67% |
| Flat loss | 4.960 | 4.952 | 0.16% |
| Peak loss | 5.96 | 5.47 | 8.22% |
| Consistency loss | 0.888 | 0.841 | 5.29% |

Negative keep bias improved by 0.485 dB in FT-003.

## Computational Scalability

Doubling the training anchors from 8,960 to 17,920 increased reported training duration from 6.3 to 12.6 minutes.

Total GPU fine-tuning duration across both experiments: 18.9 minutes.

The RTX 4060 successfully completed both experiments using BF16 mixed precision and batch size 8.

Peak GPU memory consumption and energy usage were not recorded.

## Key Observations

- FT-003 achieved better final validation metrics than FT-002.
- Training time scaled approximately proportionally with dataset size.
- The original model architecture and parameter count were unchanged.
- Both adapted checkpoints significantly reduced the composite validation objective relative to identity.
- Both retained worse keep loss than identity.
- Negative keep bias suggests excessive target attenuation remains a limitation.

## Experimental Limitations

The experiments used the same number of epochs, so doubling the training dataset also increased the number of optimization updates.

Consequently, the results represent a practical comparison of training workload sizes, rather than a controlled comparison with identical gradient-update counts.

Training loss alone does not establish detection accuracy or generalization. Both models require matched held-out evaluation.

## Conclusion

Fine-tuning NeuralMTI on a consumer-grade RTX 4060 GPU was successfully demonstrated. Increasing the training dataset size improved the measured validation results, motivating a final independent test comparison against the original NVIDIA checkpoint and classical signal-processing baselines.
