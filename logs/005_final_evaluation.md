# Experimental Log 005 — Final Evaluation and Research Findings

**Date:** 19 December 2026  
**Status:** Completed

## Objective

Evaluate the original NVIDIA NeuralMTI checkpoint and both independently fine-tuned checkpoints on identical held-out simulation data.

## Evaluation Configuration

| Parameter | Value |
|---|---|
| Test simulations | 6 |
| Communication links | 24 |
| Total test windows | 3,840 |
| Single-target windows | 640 |
| Crowded windows | 3,200 |
| Empty windows | 0 |
| Device | NVIDIA RTX 4060 |
| Evaluation span | 5 |
| Nominal detection setting | 0.0001 |

## Complete Evaluation Results

| Method | Clutter Residue (dB) | TCR (dB) | Peak Delta (dB) | Detection (%) | False Alarm (%) | Range Jitter |
|---|---:|---:|---:|---:|---:|---:|
| Identity | 40.43 | 6.722 | 0 | 65.89 | 0.7492 | 2.288 |
| SVD1 | 40.41 | 6.722 | -0.01093 | 65.88 | 0.7491 | 2.288 |
| MTI | 29.36 | -7.740 | -25.57 | 30.20 | 1.237 | 1.089 |
| Shear Average | 39.92 | 6.434 | -0.8385 | 64.82 | 0.1631 | 1.789 |
| Original NeuralMTI | 24.55 | 1.879 | -20.88 | 47.29 | 1.131 | 4.370 |
| FT-002 | 24.64 | 15.65 | -7.572 | 78.69 | 0.3551 | 4.241 |
| FT-003 | 25.08 | 16.37 | -6.377 | 81.78 | 0.3583 | 4.223 |

## Target Attenuation

| Model | Attenuated Fraction |
|---|---:|
| Original NeuralMTI | 71.39% |
| FT-002 | 51.02% |
| FT-003 | 48.31% |

## Hallucination Probes

| Probe | Original | FT-002 | FT-003 |
|---|---:|---:|---:|
| Noise only | -3.49 dB | -2.46 dB | -2.54 dB |
| Out of range | -2.43 dB | -2.82 dB | -2.58 dB |

All evaluated probes exhibited negative contrast amplification. This does not establish the absence of hallucinations under untested conditions.

## Improvements of FT-003 over Original NeuralMTI

- Absolute detection improvement: 34.49 percentage points.
- Relative detection improvement: 72.93%.
- Relative false alarm reduction: 68.32%.
- Target-to-clutter ratio improvement: 14.491 dB.
- Target peak improvement: 14.503 dB.
- Target attenuation reduction: 23.08 percentage points.
- Clutter residue increase: 0.53 dB.

## Computational Results

| Experiment | Training Anchors | Training Duration |
|---|---:|---:|
| FT-001 | 97 | 4.8 minutes |
| FT-002 | 8,960 | 6.3 minutes |
| FT-003 | 17,920 | 12.6 minutes |

Total reported fine-tuning time: 23.7 minutes across all three experiments, excluding dataset generation, caching and evaluation.

## Final Research Findings

1. Fine-tuning improved detection probability on the held-out synthetic dataset.
2. Increasing the training dataset improved the measured validation results and detection probability.
3. FT-003 achieved the highest detection probability.
4. FT-002 achieved a slightly lower false alarm rate than FT-003.
5. Classical shear averaging retained advantages in false alarm rate and range jitter.
6. All adapted models retained the original architecture and parameter count.

## Limitations

- Evaluation was restricted to a simulated parking-lot environment.
- Test windows and links are correlated within six simulation trajectories.
- No empty windows were evaluated.
- No over-the-air validation was performed.
- No multi-seed replication or statistical significance testing was conducted.
- The original evaluation JSON was not saved because its destination directory was missing.
- Target attenuation and range jitter remain areas for improvement.

## Conclusion

The experiments demonstrate the potential of resource-efficient NeuralMTI adaptation using consumer-grade computing hardware.

The final FT-003 checkpoint achieved 81.78% detection probability on the held-out synthetic dataset compared with 47.29% for the original NVIDIA checkpoint.

Further training was intentionally stopped after the 40-simulation dataset and three fine-tuning experiments.

These findings constitute an independent preliminary experimental study, not a claim of universal superiority or deployment readiness.
