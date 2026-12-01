# PUSL3123 – AI and Machine Learning Coursework (Group 55)

Coursework for PUSL3123 AI & Machine Learning: CIFAR-10 image classification experiments with MLP and CNN models, covering regularisation and model size, built with PyTorch.

> ⚠️ University coursework. Do not copy, share or reuse this code. All rights reserved.

## Group members
| Name | Main responsibility |
|------|---------------------|
| jayandisemini | Exercise 1 – MLP classifier |
| pramod926 | Exercise 2 – CNN vs MLP |
| BinuuuSam | Exercise 3 – Regularisation |
| hkdskavikeshawa | Exercise 4 – Width and depth |

## Assessment 1 – Prerequisites & Libraries

### System requirements
- Python 3.9 or newer
- Windows 10/11, macOS or Linux, or Google Colab (the notebooks were developed on Colab)
- At least 8 GB RAM recommended
- A GPU is optional but makes training much faster (the code uses CUDA automatically if it is available)
- Internet connection on the first run, to download CIFAR-10 (about 170 MB)

### Python libraries
Install the required packages with:

```
pip install -r assessment1/requirements.txt
```

`requirements.txt` contains:

```
numpy
pandas
matplotlib
scikit-learn
torch
torchvision
ipython
jupyter
```

These libraries provide:
- **PyTorch** – model definition and training
- **torchvision** – CIFAR-10 dataset, transforms and data augmentation
- **scikit-learn** – confusion matrix (Exercise 1)
- **pandas / numpy** – results tables and data handling
- **matplotlib** – learning curves and result charts
- **Jupyter** – running the notebooks

It is good practice to activate a virtual environment before installing.

## Repository File Structure

```
.
├─ README.md                          # This file
├─ .gitignore                         # Files Git should not upload
└─ assessment1/                       # Assessment 1 code & results
    ├─ requirements.txt               # Python dependencies
    ├─ Notebooks/
    │   ├─ Exercise1_MLP.ipynb        # Exercise 1 – three-layer MLP on CIFAR-10
    │   ├─ Exercise_2.ipynb           # Exercise 2 – CNN vs MLP
    │   ├─ Exercise_3.ipynb           # Exercise 3 – dropout and data augmentation
    │   └─ Exercise_4.ipynb           # Exercise 4 – effect of CNN width and depth
    └─ Results/
        ├─ Exercise 1/                # Learning curves, confusion matrix, per-class accuracy
        ├─ Exercise 2/                # Learning curves, first-layer CNN filters
        ├─ Exercise 3/                # Accuracy and generalisation-gap charts
        └─ Exercise 4/                # Accuracy vs width/depth, accuracy vs model size
```

The structure keeps code and results separate for each exercise, so every figure in the report can be traced back to the notebook that produced it.

## Experiments

| Exercise | What it tests | Models | Epochs |
|----------|---------------|--------|--------|
| 1 | Baseline image classifier | Three-layer MLP | 20 |
| 2 | Do convolutional layers classify images better? | MLP vs three-layer CNN | 20 |
| 3 | Reducing overfitting | CNN baseline, + dropout, + augmentation, + both | 30 |
| 4 | Effect of model size | Width: 16-32, 32-64, 64-128 filters · Depth: 2, 3, 4 conv layers | 20 |

Shared settings in every notebook, so results are comparable:
- **Dataset:** CIFAR-10, split into 45,000 training, 5,000 validation and 10,000 test images
- **Optimiser:** Adam, learning rate 0.001, batch size 128
- **Random seed:** 42 (same data split and starting weights in every run)
- The test set is used only for the final evaluation, never for training or tuning. Exercise 4 does not load it at all.

## How to run
1. Clone or download this repository.
2. Install the libraries (see above).
3. Open a notebook from `assessment1/Notebooks` in Jupyter or Google Colab.
4. Run all cells from top to bottom.
   - CIFAR-10 is downloaded automatically into `./data` on the first run.
   - Figures (`.png`) and metrics (`.json`) are saved into `./results`.


