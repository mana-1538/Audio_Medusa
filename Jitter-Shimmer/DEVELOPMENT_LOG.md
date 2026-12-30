# Jitter–Shimmer: Development Log

| Stage | Approach | Outcome | Lesson |
|---|---|---|---|
| 1. Cycle-level editing | F0 from librosa `pyin`; cut, resample and re-stitch individual cycles | Clicks, discontinuities, damaged harmonics | Use smooth continuous warps, not cut-and-paste |
| 2. JSWarp v1 | CNN predicts smoothed jitter and shimmer fields, applied with `grid_sample` and amplitude modulation | Audio close to original, XTTS clones barely affected | Quality losses dominated training |
| 3. Stronger perturbation | Larger jitter/shimmer limits, rebalanced losses, more data | Either audible artifacts or weak protection | Magnitude alone is not enough |
| 4. Speaker-encoder losses | Mel proxy replaced with Wav2Vec2 / Resemblyzer embeddings | Mel proxy did not match evaluated similarity | Train and evaluate with the same encoder and metric definitions |
| 5. WaveUNet (JS) | See [results](results/experiments.csv) | Much higher PESQ and SNR than the version 3 baseline; background hiss noted | Cloned-voice similarity remains the open problem |

Notebook: [waveunet(js).ipynb](https://colab.research.google.com/drive/1_1j6s27F1XzzwLEj7p_50U84DwLj2nQz?usp=sharing)
