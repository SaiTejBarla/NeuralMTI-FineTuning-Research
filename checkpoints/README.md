# NeuralMTI Model Checkpoints

## Original Model

- Developer: NVIDIA
- Model: NeuralMTI
- Version: v0.1.0
- Parameters: 1,351,841
- Source: https://huggingface.co/nvidia/aerial-isac-neural-mti

## Independently Fine-Tuned Checkpoints

| Checkpoint | Experiment | Status |
|---|---|---|
| neural_mti_cpu_pilot_001.pt | FT-001 | Trained |
| neural_mti_gpu_ft002.pt | FT-002 | Trained |
| neural_mti_gpu_ft003.pt | FT-003 | Trained |

## Performance Summary

| Checkpoint | Detection Probability | False Alarm Rate |
|---|---:|---:|
| Original | 47.29% | 1.131% |
| FT-002 | 78.69% | 0.3551% |
| FT-003 | 81.78% | 0.3583% |

## Availability

The fine-tuned binary checkpoint files are retained locally.

They may be published separately following verification of the original model's applicable licensing and redistribution conditions.

The architecture and parameter count were not modified.

These checkpoints have been evaluated only on synthetic simulation data and are not validated for production or safety-critical applications.
