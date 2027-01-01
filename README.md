# medmnist-embeddings

How well do pretrained models' embeddings work for medical image classification, and how much labeled data do they need?

__ (one sentence: which 3 models you compared, on which 3 kinds of images)

## Key findings

- **X-rays:** __ (+0.030 AUC [0.018, 0.043])
- **Skin:** __
- **Few labels:** __ (47 X-rays, 4 of 5 subsets)
- **Blood:** __ (+0.0014 AUC [0.0006, 0.0021])

![Main results](figures/main_results.png)

*__ (caption)*

![Label efficiency](figures/label_efficiency.png)

*__ (caption)*

## Motivation

__ (2–3 sentences: your question, and how it builds on [1] and [2])

## Setup

### Data

| Dataset | Imaging type | Classes | Train / val / test | License |
| :--- | :--- | :---: | :---: | :--- |
| PneumoniaMNIST | Chest X-ray | 2 | 4,708 / 524 / 624 | CC BY 4.0 |
| DermaMNIST | Skin (dermatoscope) | 7 | 7,007 / 1,003 / 2,005 | CC BY-NC 4.0 |
| BloodMNIST | Blood cell microscopy | 8 | 11,959 / 1,712 / 3,421 | CC BY 4.0 |

**Credit:** MedMNIST: Yang et al., "MedMNIST v2," Scientific Data, 2023.

![X-ray grid](figures/grid.png)

*28×28 chest X-rays from PneumoniaMNIST. The top row is normal and the bottom row is pneumonia.*

### Models

| Model | Pretrained on | Embedding size | Input size |
| :--- | :--- | :---: | :---: |
| ResNet-50 | ImageNet photos | 2,048 | 224 |
| CLIP (ViT-B/32) | Image–text pairs from the web | 512 | 224 |
| Rad-DINO | 882,775 chest X-rays | 768 | 518 |

### Method

__ (one paragraph: frozen embeddings, scaling, logistic regression, how C is chosen, test scored once, macro AUC, bootstrap, label-efficiency setup)

## Results

| Dataset | ResNet-50 | CLIP | Rad-DINO |
| :--- | :---: | :---: | :---: |
| Pneumonia (X-ray) | 0.9690 [0.9577, 0.9799] | 0.9692 [0.9557, 0.9813] | **0.9989 [0.9978, 0.9997]** |
| Derma (skin) | 0.9189 [0.9048, 0.9316] | **0.9591 [0.9527, 0.9648]** | 0.9283 [0.9181, 0.9383] |
| Blood (microscopy) | 0.9974 [0.9966, 0.9981] | **0.9988 [0.9983, 0.9992]** | 0.9977 [0.9969, 0.9985] |

*Test AUC with 95% bootstrap intervals. Derma and Blood use macro one-vs-rest AUC.*

Full numbers: [main_table.csv](results/main_table.csv), [label_efficiency_full.csv](results/label_efficiency_full.csv)

### Baseline: always guessing the most common class

| Dataset | Accuracy |
| :--- | :---: |
| Pneumonia | 0.6250 |
| Derma | 0.6688 |
| Blood | 0.1947 |

__ (one sentence: why this makes accuracy misleading. You wrote this in week 1.)

### Is it the features or the resolution?

| Features | Image size | Test AUC | Test accuracy |
| :--- | :---: | :---: | :---: |
| Raw pixels | 28 | 0.9270 | 0.8494 |
| ResNet-50 | 28, enlarged to 224 | 0.9524 | 0.8285 |
| ResNet-50 | 224 | 0.9690 | 0.8574 |

__ (your 2 sentences from Dec 28)

Notebook: [day10_resolution_control](notebooks/dev/day10_resolution_control.ipynb)

## Limitations

- __ (Rad-DINO's images enlarged from 224 to 518)
- __ (one train/val/test split)
- __ (C tuned on the full validation set)
- __ (what the bootstrap does and doesn't cover)
- __ (the models differ in more than training data)
- __ (not a clinical evaluation)

## How to reproduce

Run these in Colab, in order. Exact versions are in `requirements.txt`. Embeddings are saved to your Google Drive.

| Notebook | What it does | Runtime |
| :--- | :--- | :--- |
| [01_extract_embeddings](notebooks/01_extract_embeddings.ipynb) | Turns images into embeddings | __ (GPU) |
| [02_main_results](notebooks/02_main_results.ipynb) | Main table, intervals and figure | __ (CPU) |
| [03_label_efficiency](notebooks/03_label_efficiency.ipynb) | Label-efficiency experiment | under 1 hour (CPU) |

## Repo layout

```
medmnist-embeddings/
├── notebooks/         # Final pipeline: 01, 02, 03
│   └── dev/           # Daily notebooks, kept as a working record
├── learning/          # Python, NumPy and pandas practice
├── figures/           # Figures used in this README
├── results/           # Result tables (CSV)
├── requirements.txt   # Exact library versions
├── LICENSE
└── README.md
```

## References

1. Khoiwal & McMillan, "Embeddings are all you need! Achieving High Performance Medical Image Classification through Training-Free Embedding Analysis," arXiv:2412.09445, 2024.
2. Li et al., "From Embeddings to Accuracy: Comparing Foundation Models for Radiographic Classification," arXiv:2505.10823, 2025.
3. Pérez-García et al., "Exploring scalable medical image encoders beyond text supervision," Nature Machine Intelligence, 2025. (Rad-DINO)
4. Yang et al., "MedMNIST v2," Scientific Data, 2023.
5. Radford et al., "Learning Transferable Visual Models From Natural Language Supervision," ICML, 2021. (CLIP)
6. He et al., "Deep Residual Learning for Image Recognition," CVPR, 2016. (ResNet)

## License

Code: MIT. Data: CC BY 4.0, except DermaMNIST, which is CC BY-NC 4.0 (non-commercial use only).
