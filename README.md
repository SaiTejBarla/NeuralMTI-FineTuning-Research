# NeuralMTI-FineTuninig-Research
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25453212.svg)](https://doi.org/10.5281/zenodo.25453212)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0009--1051--0200-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0009-1051-0200)

Independent experimental evaluation of learned clutter suppression for integrated sensing and communication (ISAC).

This repository documents a simulation-based study of NVIDIA NeuralMTI v0.1.0, a compact 1.35-million-parameter neural network for range-Doppler clutter suppression. The aim was to investigate whether targeted fine-tuning can improve moving-target preservation and detection on diverse simulated trajectories using consumer-grade computing hardware.
Research status: Experiments completed in December 2026. The results are preliminary, simulation-specific, and not a demonstration of real-world deployment performance. NeuralMTI is NVIDIA's original architecture; this repository documents independent adaptation and evaluation.

Key findings
Metric	Original NVIDIA	FT-002	FT-003
Detection probability ↑	47.29%	78.69%	81.78%
Observed false alarm rate ↓	1.131%	0.3551%	0.3583%
Target-to-clutter ratio ↑	1.879 dB	15.65 dB	16.37 dB
Target peak change	−20.88 dB	−7.572 dB	−6.377 dB
Attenuated fraction ↓	71.39%	51.02%	48.31%
Clutter residue ↓	24.55 dB	24.64 dB	25.08 dB
Range jitter (cells) ↓	4.370	4.241	4.223
All three checkpoints were evaluated on the same 3,840 held-out simulated windows across six simulation runs (24 sensing links), at the SDK's nominal detection setting of 0.0001.

FT-003 improved detection probability by 34.49 percentage points (72.93% relative) and reduced the reported false alarm rate by 68.32%, compared with the original checkpoint. Its target-to-clutter ratio improved by 14.491 dB, at the cost of a 0.53 dB increase in clutter residue. FT-002 retained a slightly lower false alarm rate. Neither fine-tuned checkpoint dominates every classical baseline.
Research objectives
- Validate the NeuralMTI workflow on accessible Windows hardware.
- Generate diverse synthetic radar-like sensing data using the Aerial ISAC SDK and Sionna RT.
- Investigate whether fine-tuning improves target preservation while retaining clutter rejection.
- Compare two nested training datasets using identical held-out validation and test runs.
- Document measured trade-offs, reproducibility and resource requirements.
Model and computing environment
Component	Configuration
Pretrained model	NVIDIA NeuralMTI v0.1.0
Architecture	U-Net with Swin attention bottleneck
Trainable parameters	1,351,841
Input/output shape in architecture smoke test	1 × 7 × 128 × 128 / 1 × 1 × 128 × 128
Original checkpoint download	Approximately 5.18 MiB as displayed by curl
Operating system	Windows
Python	3.12
Pilot hardware	Intel Core Ultra 5 125H / Intel Arc XPU
GPU fine-tuning	NVIDIA GeForce RTX 4060 (8 GB VRAM)
Simulation framework	Sionna RT via NVIDIA Aerial ISAC SDK
Deep learning framework	PyTorch
The architecture and parameter count were unchanged by fine-tuning. Full GPU activation memory, checkpoint file sizes after training and inference latency were not recorded.
Synthetic dataset
Forty scenarios from the SDK parking-lot plan were exported using CUDA, receiver drift impairment and seed 2026.
Target category	Simulations	Raw windows
Human	10	6,400
Vehicle	10	6,400
Small UAV	10	6,400
Large UAV	10	6,400
Total	40	25,600
- Four UE-to-base-station sensing links per simulation.
- 160 windows per link, 160 links in total.
- 24 single-target and 16 dual-target scenarios.
- Three cached variants per link: base, taper and svd2 (480 variant caches).
- Reported export time: 3,887 seconds (1 h 4 min 47 s).
- Approximate storage after caching: 94.68 GiB, extrapolated from one measured link; final size was not measured.
The full raw dataset and temporal caches are intentionally excluded from this repository. The plan, export commands and split manifests are sufficient to describe how to regenerate the dataset, subject to software and environment compatibility.
Experimental design
Experiment	Training runs	Train anchors	Validation runs	Test runs	Epochs	Training time
FT-001	Single-link pilot	97	Same-run split	Same-run split	3	4.8 min
FT-002	14	8,960	6	6	3	6.3 min
FT-003	28	17,920	6	6	3	12.6 min
FT-002 and FT-003 used the same original checkpoint, DSP configuration, validation runs and test runs. All links belonging to the same simulation were assigned to the same split. Since the larger training dataset received more optimizer updates at the same epoch count, this is a comparison of practical training workloads, not a fixed-update data-size ablation.
GPU fine-tuning configuration
Parameter	Value
Batch size	8
Learning rate	0.0001
Precision	BF16 autocast
Channels	7
Span / temporal span	5 / 8
Temporal fallback	real
Rollout / consistency weight	2 / 0.10
Floor / trajectory weight	0.10 / 0.30
Keep threshold / CVaR fraction	12 dB / 0.05
Trajectory threshold	5 dB
Attenuation-only head	Enabled
Seed	2026
Validation metrics
Metric	Identity	FT-002	FT-003
Best objective ↓	48.105	13.374	12.895
Keep loss ↓	5.656	8.137	7.594
Flat loss ↓	11.466	4.960	4.952
Keep bias (dB)	+2.189	−7.835	−7.350
Validation loss improved with more training data, but the negative keep bias and worse keep loss than identity indicate residual target attenuation.
Classical baselines
Method	Detection probability	Observed false alarm rate	TCR (dB)	Range jitter (cells)
Identity	65.89%	0.7492%	6.722	2.288
SVD1	65.88%	0.7491%	6.722	2.288
MTI	30.20%	1.237%	−7.740	1.089
Shear average	64.82%	0.1631%	6.434	1.789
Original NeuralMTI	47.29%	1.131%	1.879	4.370
FT-002	78.69%	0.3551%	15.65	4.241
FT-003	81.78%	0.3583%	16.37	4.223
Shear averaging yielded fewer false alarms and lower range jitter than both fine-tuned models. The study does not establish universal superiority over classical processing.
Reproduction overview
Install the official Aerial ISAC SDK and its supported dependencies. Obtain the released NeuralMTI checkpoint, then extract its DSP configuration.

From the SDK root, reproduce the simulation plan and export the first two shards:
aerial-isac neural-mti plan --out datasets/full_v1/plan --scene parking-lot --types human,veh,uavS,uavL --runs-per-type 40 --seed 2026
aerial-isac neural-mti export --dataset datasets/full_v1 --device cuda --impair rx_drift --shard 0/8
aerial-isac neural-mti export --dataset datasets/full_v1 --device cuda --impair rx_drift --shard 1/8
aerial-isac neural-mti index --dataset datasets/full_v1
Extract the checkpoint's processing settings to avoid a mismatch between the training and original DSP chains:
python -c "import torch,json; c=torch.load('models/neural_mti.pt',map_location='cpu',weights_only=True); json.dump(c['dsp_config'],open('original_dsp_config.json','w'),indent=4)"
Build one cache per communication link with the matching DSP configuration, seven channels, span 5, temporal span 8 and real temporal fallback. Apply the run-level split manifests before training, and use the same test manifest when evaluating each checkpoint.

The research report contains the complete GPU training and evaluation commands.
Planned repository organization
The README records the intended structure; individual artifacts will be added as they are reviewed.
NeuralMTI-FineTuning-Research/
├── README.md
├── configs/
├── dataset_metadata/
├── docs/
├── figures/
├── logs/
├── results/
├── scripts/
└── checkpoints/
Limitations and appropriate use
- One synthetic parking-lot environment; no independent real-world captures.
- Six held-out test runs; multiple links and windows are correlated observations.
- The test set contains 640 single-target and 3,200 crowded windows, and zero empty windows.
- One seed per experiment; no uncertainty estimates or statistical significance tests.
- The original evaluation printed aggregate results but did not save its per-run JSON because the output directory was absent.
- The adapted models still show target attenuation and range jitter limitations.
- These checkpoints are research artifacts and are not validated for safety-critical sensing, autonomous navigation or deployment.
References and acknowledgements
- NVIDIA NeuralMTI model card
- NVIDIA Aerial ISAC SDK
- NeuralMTI model walkthrough
- Sionna RT technical report
The original NeuralMTI architecture, weights and SDK are developed by NVIDIA and its affiliates. This project is an independent adaptation and experimental analysis, not an NVIDIA-sponsored or endorsed project. Thanks to the collaborator who provided access to the RTX 4060 computing resources.
Licensing and citation
The original pretrained model is distributed under the OpenMDW 1.1 license according to its model card. Review applicable upstream terms before redistributing derived checkpoints, SDK code or data. No separate license is asserted for third-party materials here.

## Research Publication

This independent research study has been publicly archived
on Zenodo.

- Authors: Barla Venkata Satya SaiTej and Abhijeet Pastay
- Publication date: December 20, 2026
- Version: 1.0.0
- DOI: 10.5281/zenodo.25453212

Publication:
https://doi.org/10.5281/zenodo.25453212

The research report is a preliminary technical study, not a peer-reviewed paper. Citation metadata and a persistent research identifier may be added after mentor review and archival publication.
