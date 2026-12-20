# Reproducing NeuralMTI Experiments

## Prerequisites

- Python 3.12
- PyTorch with the appropriate compute backend
- NVIDIA Aerial ISAC SDK
- Sionna RT
- Original NeuralMTI v0.1.0 checkpoint
- Sufficient local storage

Install the official SDK following its documentation:

https://github.com/NVIDIA/aerial-isac-sdk

## Dataset Planning

Run from the SDK root:

\`\`\`cmd
aerial-isac neural-mti plan --out datasets/full_v1/plan --scene parking-lot --types human,veh,uavS,uavL --runs-per-type 40 --seed 2026
\`\`\`

## Dataset Generation

\`\`\`cmd
aerial-isac neural-mti export --dataset datasets/full_v1 --device cuda --impair rx_drift --shard 0/8

aerial-isac neural-mti export --dataset datasets/full_v1 --device cuda --impair rx_drift --shard 1/8
\`\`\`

## Dataset Indexing

\`\`\`cmd
aerial-isac neural-mti index --dataset datasets/full_v1
\`\`\`

## DSP Configuration

Extract the processing configuration from the original checkpoint, or use the recorded original_dsp_config.json after verifying compatibility.

## Cache Generation

Build a cache for each exported communication link. Replace EXPORT_PATH with the corresponding link directory.

\`\`\`cmd
aerial-isac neural-mti cache --export EXPORT_PATH --config original_dsp_config.json --build --span 5 --channels 7 --temporal-span 8 --temporal-fallback real --precompute-temporal --device cuda
\`\`\`

## Fine-Tuning

Activate the appropriate group-level dataset manifest before training.

\`\`\`cmd
aerial-isac neural-mti train ^
 --dataset datasets/full_v1 ^
 --config original_dsp_config.json ^
 --init-checkpoint models/neural_mti.pt ^
 --device cuda ^
 --channels 7 ^
 --span 5 ^
 --temporal-span 8 ^
 --temporal-fallback real ^
 --epochs 3 ^
 --batch 8 ^
 --workers 0 ^
 --lr 0.0001 ^
 --keep-db 12 ^
 --cvar-frac 0.05 ^
 --rollout 2 ^
 --consistency 0.10 ^
 --lambda-floor 0.10 ^
 --traj-weight 0.30 ^
 --traj-threshold-db 5 ^
 --attenuate-only ^
 --amp bf16 ^
 --seed 2026 ^
 --out checkpoints/neural_mti_gpu_ft002.pt
\`\`\`

For FT-003, use the larger dataset manifest and a different output checkpoint filename.

## Evaluation

Create the results directory before running evaluation.

\`\`\`cmd
mkdir results
\`\`\`

\`\`\`cmd
aerial-isac neural-mti eval ^
 --dataset datasets/full_v1 ^
 --config original_dsp_config.json ^
 --checkpoint checkpoints/neural_mti_gpu_ft003.pt ^
 --split test ^
 --span 5 ^
 --baselines identity ^
 --device cuda ^
 --out results/gpu_ft003.json
\`\`\`

Use the same held-out test manifest for every checkpoint.

For the original evaluation, select the original pretrained checkpoint and the identity, svd1, mti and shear_avg baselines.

## Reproducibility Limitations

Identical numerical outcomes are not guaranteed across different SDK revisions, software environments, GPU hardware and numerical execution backends.

Preserve the original experiment manifests, software versions and checkpoint hashes for exact reproduction.
