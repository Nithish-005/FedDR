<div align="center">

# 🩺 FedDR

### Privacy-Preserving, Cross-Site Diabetic Retinopathy Detection
**Federated Learning · FedBN · Differential Privacy · Explainable AI**

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EfficientNet--B3-EE4C2C)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-research%20prototype-orange)](#)

*A federated learning framework that lets multiple hospitals collaboratively train an accurate diabetic retinopathy classifier — without ever sharing patient images, and without giving up explainability.*

</div>

---

## Why This Exists

Diabetic Retinopathy (DR) is a leading cause of preventable blindness, and deep learning models can now detect it with accuracy approaching a human ophthalmologist. But training those models the usual way means pooling patient retina images from many hospitals onto one server — which raises serious **privacy, security, and regulatory** problems.

**FedDR trains one shared model across hospitals without moving a single image.** Each hospital trains locally; only privacy-protected model updates are ever exchanged. The result is a system that's accurate, private by design, and — thanks to built-in Grad-CAM visual explanations — actually trustworthy for a clinician to look at.

## How It Works

```
Hospital A ──┐
             │  (model updates only,
Hospital B ──┼──  never raw images)  ──►  Central Aggregator  ──►  Global Model
             │                                                          │
Hospital N ──┘                                                          ▼
                                                                   Grad-CAM heatmap
                                                                   + DR severity grade
```

| Component | What it contributes |
|---|---|
| **EfficientNet-B3** | Backbone model for retinal image classification |
| **Federated Learning** | Trains across hospitals without centralizing patient data |
| **FedBN** | Keeps batch-norm layers local so the model handles hospital-to-hospital data differences (non-IID data) gracefully |
| **Differential Privacy** | Adds calibrated noise to model updates so individual patients can't be inferred from what's shared |
| **Grad-CAM** | Highlights the retinal regions driving each prediction, for clinician review |

## Features

- 🔒 **Privacy by design** — raw images never leave the local client; updates are differentially private
- 🏥 **Handles real-world hospital heterogeneity** — FedBN keeps performance strong on non-IID data
- 🧠 **Explainable, not a black box** — every prediction ships with a Grad-CAM heatmap
- 📊 **Benchmarked honestly** — every result is reported against Centralized / FedAvg / FedBN / FedBN+DP baselines side by side
- ⚙️ **Config-driven experiments** — swap strategies, privacy budgets, and client counts via YAML, no code edits

## Project Status

This is a **research prototype**, built on the IDRiD benchmark dataset with simulated hospital clients. It is not clinically validated and is not intended for real diagnostic use. See [`PROPOSAL.md`](./PROPOSAL.md) for full scope and non-goals.

## Getting Started

```bash
# Clone the repo
git clone https://github.com/<your-username>/feddr.git
cd feddr

# Set up environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Download the IDRiD dataset into data/raw/ (see data/README.md)

# Run the centralized baseline
python experiments/run.py --config experiments/centralized.yaml

# Run the full federated + privacy pipeline
python experiments/run.py --config experiments/fedbn_dp.yaml
```

> Setup, dataset instructions, and detailed run commands will be filled in as the pipeline is implemented — track progress in [`TASKS.md`](./TASKS.md).

## Repository Structure

```
data/            # dataset loading, preprocessing, augmentation, client partitioning
model/           # EfficientNet-B3 wrapper + classification head
federated/       # client training loop, FedAvg/FedBN aggregation
privacy/         # gradient clipping, DP noise injection, privacy accounting
explainability/  # Grad-CAM implementation
evaluation/      # metrics, confusion matrix, ROC, comparison reporting
server/          # central aggregation / orchestration logic
experiments/     # YAML configs and run scripts
notebooks/       # exploratory analysis, result plots
results/         # generated metrics, plots, checkpoints
```

## Results

_Coming soon — populated after Phase 6 evaluation. See [`IMPLEMENTATION_PLAN.md`](./IMPLEMENTATION_PLAN.md)._

| Configuration | Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|---|
| Centralized (baseline) | – | – | – | – | – |
| FedAvg | – | – | – | – | – |
| FedBN | – | – | – | – | – |
| FedBN + Differential Privacy | – | – | – | – | – |

## Project Documentation

This repo is planned and documented before/alongside implementation:

| Doc | Purpose |
|---|---|
| [`PROPOSAL.md`](./PROPOSAL.md) | Problem statement, objectives, scope, and non-goals |
| [`DESIGN.md`](./DESIGN.md) | System architecture, data flow, module boundaries |
| [`IMPLEMENTATION_PLAN.md`](./IMPLEMENTATION_PLAN.md) | Phased build plan with exit criteria |
| [`TASKS.md`](./TASKS.md) | Live task checklist |
| [`SKILL.md`](./SKILL.md) | Domain reference — correctness constraints for FL/FedBN/DP/Grad-CAM |
| [`AGENTS.md`](./AGENTS.md) | Ground rules for AI coding agents contributing to this repo |

## Dataset

Trained and evaluated on **[IDRiD](https://idrid.grand-challenge.org/)** (Indian Diabetic Retinopathy Image Dataset), graded across 5 DR severity levels (0–4).

## Citation

If you use this work, please cite the accompanying paper:

```bibtex
@inproceedings{feddr2026,
  title     = {Privacy-Preserving Diagnostics: Cross-Site Diabetic Retinopathy Detection with Differential Privacy},
  author    = {Your Name and Co-authors},
  year      = {2026},
  note      = {Preprint / IEEE-format manuscript}
}
```

## Contributing

Contributions are welcome. Please read [`AGENTS.md`](./AGENTS.md) and [`DESIGN.md`](./DESIGN.md) before opening a PR — in particular, changes to the federated aggregation or privacy logic must preserve the guarantees described in [`SKILL.md`](./SKILL.md).

## License

[MIT](./LICENSE) — see the LICENSE file for details.

---

<div align="center">
<sub>Built as a step toward secure, explainable AI for collaborative medical diagnosis.</sub>
</div>
