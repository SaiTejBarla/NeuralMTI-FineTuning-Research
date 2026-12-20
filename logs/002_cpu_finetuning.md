# Experimental Log 002 — CPU Simulation and Fine-Tuning

**Date:** 18 December 2026  
**Experiment ID:** FT-001  
**Status:** Completed

## Objective

Investigate whether the original NVIDIA NeuralMTI checkpoint can be fine-tuned using synthetic sensing data on CPU-only hardware.

## Dataset Generation

| Parameter | Configuration |
|---|---|
| Simulation environment | Parking lot |
| Target category | Human |
| Simulation runs | 1 |
| Communication links | 4 |
| Windows per link | 160 |
| Total exported windows | 640 |
| Seed | 42 |
| Impairment | rx_drift |
| Processing device | CPU |

### Simulation Runtime

| Link | Ray tracing | Data export |
|---|---:|---:|
| UE 0 | 128.4 s | 20.2 s |
| UE 1 | 90.2 s | 19.5 s |
| UE 2 | 91.5 s | 19.3 s |
| UE 3 | 88.3 s | 19.3 s |
| Total | 398.4 s | 78.3 s |

**Total reported runtime:** 477 seconds (7 minutes 57 seconds).

## Processing Compatibility Issue

The initial fine-tuning attempt failed because the simulation processing configuration differed from the pretrained checkpoint.

| Parameter | Checkpoint | Default configuration |
|---|---|---|
| Carrier frequency | 3.624990 GHz | 3.625000 GHz |
| Clutter processing | Gram | SVD |

The original DSP configuration was extracted from the pretrained checkpoint and supplied during fine-tuning and evaluation.

## Fine-Tuning Configuration

| Parameter | Value |
|---|---|
| Initialization | NVIDIA NeuralMTI v0.1.0 |
| Device | CPU |
| Parameters | 1,351,841 |
| Training anchors | 97 |
| Epochs | 3 |
| Batch size | 1 |
| Learning rate | 0.0001 |
| Channels | 7 |
| Temporal span | 8 |
| Rollout | 2 |
| Precision | FP32 |
| Consistency weight | 0.10 |
| Floor penalty weight | 0.10 |
| Trajectory weight | 0.30 |
| Fine-tuning duration | 4.8 minutes |

## Training Results

| Metric | Epoch 0 | Epoch 2 |
|---|---:|---:|
| Training objective | 20.265 | 12.578 |
| Validation objective | 16.101 | 14.531 |
| Keep loss | 10.104 | 8.079 |
| Flat loss | 4.792 | 4.797 |
| Keep bias | -9.596 dB | -7.504 dB |
| Peak loss | 5.42 | 3.03 |

Identity baseline objective: 44.380.

Best fine-tuned objective: 14.531.

The objective decreased relative to identity by approximately 67.26%.

## Evaluation Results

Both checkpoints were evaluated on the same six held-out single-target windows from the pilot trajectory.

| Metric | Original | FT-001 |
|---|---:|---:|
| Detection probability | 0% | 100% |
| False alarm rate | 0.6691% | 0.06501% |
| Target-to-clutter ratio | -20.50 dB | 18.75 dB |
| Target peak change | -44.53 dB | 0.5163 dB |
| Attenuated fraction | 100% | 33.33% |
| Clutter residue | 29.56 dB | 35.36 dB |
| Range jitter | 3.282 cells | 2.862 cells |

## Observed Improvements

- Target-to-clutter ratio improved by 39.25 dB.
- Reported false alarm rate decreased by approximately 90.28%.
- Detection improved from zero of six to six of six test windows.
- Target attenuation decreased substantially.
- The model architecture remained unchanged.

## Limitations

- Only six test windows were evaluated.
- Training and testing windows came from the same simulation trajectory.
- No empty or crowded test windows were evaluated.
- Clutter residue increased by 5.80 dB.
- Shear averaging achieved the same detection probability with a lower false alarm rate.
- These results do not establish generalization or real-world sensing accuracy.

## Conclusion

CPU-based NeuralMTI fine-tuning was successfully demonstrated. The preliminary results motivated a larger experiment using group-separated simulation data and NVIDIA RTX 4060 GPU acceleration.

## Saved Checkpoint

`neural_mti_cpu_pilot_001.pt`
