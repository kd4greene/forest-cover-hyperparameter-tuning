# Forest Cover Type Classification: Tuning Batch Size, Learning Rate & Cosine Decay

Predicting which of **7 tree species** dominates a 30 × 30 m plot of Colorado forest from cartographic data alone (elevation, slope, soil type, distance to water), using a class-balanced sample of the 581K-plot Covertype dataset.

## Experiments
A 64 → 32 ReLU network, with one training choice changed at a time (20 epochs each):

| Experiment | Best setting | Training accuracy |
|---|---|---|
| Baseline | batch 32, default Adam | 72.7% |
| Batch size (4, 8, 16, 128) | 4 | 77.3% |
| Adam learning rate | 0.001 | 81.5% |
| **Cosine-decay schedule** | initial LR 0.005 | **88.7%** |

**Final model on the held-out test set: 83.3% accuracy** (87.5% on train).

**Takeaway:** the learning-rate *schedule* mattered more than any other setting, adding **16 points** of training accuracy over the baseline. The 4-point gap to the test score shows why tuning comparisons should ideally use a validation split rather than training accuracy, which is the first thing I'd change.

**Skills:** multi-class neural networks · hyperparameter search · learning-rate scheduling · experiment design

<sub>Built for Advanced Machine Learning & AI (DX703), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026.</sub>
