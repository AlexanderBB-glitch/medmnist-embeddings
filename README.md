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


| Row | What you have | What's missing |
| --- | --- | --- |
| Always guess pneumonia | Test accuracy (62.5%) | Nothing: its AUC is 0.5, with no real setting |
| Logistic regression | Best C, val AUC, test AUC, test accuracy | Nothing |
| kNN | Val accuracy for k = 1, 5, 15 | The best k, and its test accuracy (your kNN code never touches the test set) |



## Normal vs. Pneumonia X-ray Images

<img width="640" height="480" alt="grid" src="https://github.com/user-attachments/assets/31e80e9b-9248-4da7-bef3-6ba8de69c565" />


The model that used the Logistic Regression did much better with an accuracy of 0.8478% and an AUC of 0.9239. The model that guess pneumonia every single time had a surprisingly high accuracy of 62.5% but looking at the AUC which was 0.5, we can see that it was only because the dataset had a large number of pneumonia positive images. 

Next step: tests embeddings from pre-trained models.

## Repo layout
medmnist-embeddings/
├── learning/                  # Raw and processed datasets
│   ├── day01_python_basics.ipynb
│   └── day01_python_basics.ipynb
├── notebooks/             # Jupyter notebooks for exploration & experiments
│   └── 01_model_tuning.ipynb
├── results/               # Generated figures, plots, and evaluation tables
│   └── accuracy_plot.png
├── src/                   # Core source code
│   ├── __init__.py
│   ├── data_loader.py     # Data preprocessing scripts
│   └── model.py           # Model definitions and training logic
├── .gitignore             # Files and folders to exclude from Git
├── README.md              # Project overview and documentation
└── requirements.txt       # Python dependencies
