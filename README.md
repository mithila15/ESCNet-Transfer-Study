# ESCNet Transfer Study — Experimental Results

This repository contains the experimental results of an ESCNet transfer study.

## Experiment status

- Status: Complete
- Random seed: 3407
- Training epochs: 20
- Training pairs: 4,040
- Test pairs: 6,473
- Input resolution: 416 × 416
- Batch size: 4
- Optimizer: AdamW
- Learning rate: 1e-5
- Checkpoint selection: Fixed final epoch

## Experimental configurations

Three experimental arms were evaluated:

- **Native:** Original native-grid configuration.
- **Same-grid:** Additional mask-only adapter operating on the same grid.
- **Pseudo-scale:** Mask-only adapter with pseudo-scale processing.

The official model was also evaluated as a reference.

## Evaluation metrics

The reported metrics are:

- S-measure (S): Higher is better.
- Weighted F-measure (wF): Higher is better.
- Mean Absolute Error (MAE): Lower is better.

The evaluation uses per-image metrics and an equal-weight macro average across four datasets.

| Readout | S | wF | MAE |
|---|---:|---:|---:|
| Official | 0.88598 | 0.84719 | 0.02824 |
| Native | 0.88607 | 0.84800 | 0.02814 |
| Same-grid | 0.88598 | 0.84802 | 0.02813 |
| Pseudo-scale | 0.88596 | 0.84798 | 0.02814 |

## Results interpretation

The three experimental configurations produced very similar results.

Native achieved the highest S-measure, while Same-grid achieved the highest weighted F-measure and lowest MAE. The pseudo-scale configuration did not demonstrate a clear performance advantage in this experiment.

These results should therefore be interpreted as a controlled experimental comparison rather than evidence of a consistent pseudo-scale improvement.

## Repository contents

- `github-results/summary.json` — Aggregate evaluation results.
- `github-results/per_image_metrics.csv` — Per-image evaluation metrics.
- `github-results/config.json` — Experiment configuration and implementation hashes.
- `github-results/progress.json` — Training and evaluation progress information.

No training checkpoint or dataset images are included.

## Reproducibility note

The configuration file records the experiment settings, source implementation hashes, checkpoint hash, and reference revision. The source code and model checkpoint are not distributed in this results-only repository.
