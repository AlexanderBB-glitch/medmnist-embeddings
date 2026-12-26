# medmnist-embeddings

How well do pretrained models' embeddings work for medical image classification, and how much labeled data do they need?      

**Work in progress.**

## Data

Dataset: PneumoniaMNIST (28×28 grayscale chest X-rays)

Sizes
- The train dataset size is 4708
- The val dataset size is 524
- The test dataset size is 624

Labels
- A label with 0 is classified as a normal image.
- A label with 1 is classified as a pneumonia image.

**License:** CC BY 4.0                                                                                                               
**Credit:** MedMNIST: Yang et al., "MedMNIST v2," Scientific Data, 2023.


| Model | Setting chosen | Val AUC | Test AUC | Test accuracy |
| --- | --- | --- | --- | --- |
| Always guess pneumonia | - | 0.5 | 0.5 | 0.625 |
| Logistic regression | C = 1 | 0.9913 | 0.9239 | 0.8478 |
| kNN | k = 5 | - | - | 0.8253 |



## Normal vs. Pneumonia X-ray Images

![X-ray grid](figures/grid.png)

- These are 28 X 28 pixel chest x-ray images. The top row contains normal chest x-rays while the bottom row contains pneumonia positive chest x-rays

The model that used the Logistic Regression did much better with an accuracy of 84.78% and an AUC of 0.9239. The model that guessed pneumonia every single time had a surprisingly high accuracy of 62.5% but looking at the AUC which was 0.5, we can see that it was only because the dataset had a large number of pneumonia positive images. The kNN model came in a close second with a test accuracy of 82.53% which makes sense because it treats every feature equally when measuring local distance, whereas logistic regression learns global weights that ignore noisy features and generalize better in high dimensions.

Next step: Week 2 tests embeddings from pretrained models.

## Repo layout
```
medmnist-embeddings/
├── learning/                  # Learning Notebooks
│   ├── day01_python_basics.ipynb
│   └── day02_python.ipynb
│   └── day03_numpy.ipynb
│   └── day04_pandas.ipynb
├── notebooks/             # Colab notebooks for exploration & experiments
│   └── day05_medmnist.ipynb
│   └── day06_baselines.ipynb
├── figures/               # Generated figures, plots, and evaluation tables
│   └── grid.png
├── README.md              # Project overview and documentation
```
