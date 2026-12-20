# Dataset Metadata

The complete synthetic dataset is intentionally excluded from GitHub because of its storage requirements.

## Dataset Summary

| Parameter | Value |
|---|---|
| Scene | Parking lot |
| Seed | 2026 |
| Target categories | Human, vehicle, small UAV, large UAV |
| Completed simulation runs | 40 |
| Communication links | 160 |
| Raw windows | 25,600 |
| Cached variants | 480 |
| Impairments | rx_drift |
| Exported shards | 0/8 and 1/8 |
| Estimated storage including cache | 94.68 GiB |

The storage figure is an extrapolation, not a measurement of the final dataset directory.

## Dataset Manifests

The original experiment generated the following metadata files:

- dataset_original.json
- dataset_small.json
- dataset_large.json

These manifests describe the completed simulations and their group-level training, validation and test assignments.

## Availability

The binary dataset, simulation exports and temporal caches are retained on local storage.

Reproduction commands and processing configurations are documented in the repository.

The exact original manifests should be uploaded from the experiment machine rather than reconstructed from incomplete terminal output.
