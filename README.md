# Garbage Classification (Course Project)

Image classification study on a public garbage/waste dataset using Google Colab and TensorFlow/Keras.

> Status: Course project / prototype (baseline model).

## Open in Colab
https://colab.research.google.com/github/anilberkayalici/garbage-classification/blob/main/Garbage_Classification.ipynb

## Dataset
- Total images: **15,515**
- Classes (12): `battery`, `biological`, `brown-glass`, `cardboard`, `clothes`, `green-glass`,
  `metal`, `paper`, `plastic`, `shoes`, `trash`, `white-glass`
- Source: Kaggle — Garbage Classification dataset
- Link: https://www.kaggle.com/datasets/mostafaabla/garbage-classification
- Note: The dataset is not included in this repository.
  Please download it from Kaggle and place the ZIP in Google Drive (or a local path) before running the notebook.

## What I did
- Mounted Google Drive and extracted the dataset ZIP in Colab
- **Data cleaning:** scanned images and removed corrupted/unsupported files
- Built a **baseline CNN** in Keras
- Trained with image size **128×128**, batch size **32**, **20 epochs**
- Evaluated using:
  - Confusion matrix
  - Classification report (precision/recall/F1)
- Created a **true hold-out test set** by splitting validation pool into **80/10/10**

## Results (Baseline)
- Validation accuracy (during training): **~0.78–0.81** peak range
- **Final test accuracy (hold-out %10): ~0.78**
- Class-level performance varies due to **class imbalance** (e.g., `clothes` has much higher support)

## Tech Stack
- Python
- TensorFlow / Keras
- NumPy, Matplotlib
- scikit-learn (classification report, confusion matrix)
- Google Colab

## How to run
This project was run in **Google Colab**.

1. Upload the dataset ZIP to Google Drive
2. Update the ZIP path in the notebook (e.g. `zip_path = ...`)
3. Run all cells

## Known limitations
- Dataset is **imbalanced**, which affects some classes (e.g., metal/paper/plastic)
- Baseline CNN only (no transfer learning / augmentation tuning reported)
- Notebook includes some placeholder sections (`...`) that should be cleaned up for full reproducibility

## Next improvements (optional)
- Use transfer learning (MobileNetV2/EfficientNet) + augmentation
- Class weighting / balanced sampling
- Save best model checkpoints and report final metrics consistently

