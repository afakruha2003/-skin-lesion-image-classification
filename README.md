# ISIC 2019 - Skin Lesion Classification

A Kaggle GPU notebook project that uses the ISIC 2019 dataset to classify eight skin lesion classes. The notebook compares four pretrained CNN models, uses configurable data splits and training parameters, and produces outputs that preserve training progress.

> This project is intended for education and research. It must not be used for clinical diagnosis.

## Classes

| Code | Class |
|---|---|
| MEL | Melanoma |
| NV | Melanocytic nevus |
| BCC | Basal cell carcinoma |
| AK | Actinic keratosis |
| BKL | Benign keratosis |
| DF | Dermatofibroma |
| VASC | Vascular lesion |
| SCC | Squamous cell carcinoma |

## Models Used

- ResNet18
- MobileNetV2
- EfficientNet-B0
- DenseNet121

The models use ImageNet weights by default. Their classification heads are adapted to eight classes, and balanced class weights are applied during training.

## Notebook Contents

Notebook steps:

1. CUDA validation and constant configuration
2. Locating the ISIC 2019 ground-truth CSV and images in the Kaggle Input directories
3. Validating images, detecting duplicate files, and mapping labels
4. Exploratory data analysis of class distributions and image properties
5. Image-level 70/15/15 stratified train/validation/test split
6. 224 x 224 resizing, training-time augmentation, and normalization
7. Building four CNN architectures and using class-weighted CrossEntropyLoss
8. Early stopping and saving the model with the best validation Macro F1 score
9. Comparative model evaluation on the held-out test set
10. Confusion matrices, per-class metrics, ROC-AUC, and correct/incorrect prediction analysis
11. Exporting settings and training results as a ZIP archive

## Dataset

The official ISIC 2019 dataset is required:

- `ISIC_2019_Training_GroundTruth.csv`
- ISIC 2019 training images (`.jpg` or `.jpeg`)

The `image` column in the CSV is matched to image ISIC identifiers. Add datasets to Kaggle using **Add Input**.

The ISIC 2019 license and data usage requirements must be followed. The dataset is not included in this repository or notebook. Official source:

- [ISIC 2019 Challenge](https://challenge.isic-archive.com/landing/2019/)

## Running on Kaggle

1. Open `notebook556c9d8fa1 (5).ipynb` as a Kaggle Notebook.
2. Add the ground-truth CSV and ISIC 2019 images as Kaggle Input.
3. Enable **GPU** in the notebook settings.
4. Set `QUICK_MODE = False` to run on the full dataset.
5. Run the cells in order.

Default full-training settings:

| Parameter | Value |
|---|---:|
| GPU | CUDA required |
| Image size | 224 x 224 |
| Batch size | 8 |
| Seed | 42 |
| Epoch | 30 |
| Learning rate | `1e-4` |
| Weight decay | `1e-4` |
| Early stopping patience | 7 |

For a quick test, set `QUICK_MODE = True`. This mode samples 250 images per class and reduces the default epoch count to 3.

## Comparison and Model Selection

The following test metrics are reported:

- Accuracy
- Balanced accuracy
- Macro F1
- Weighted F1
- Macro ROC-AUC
- Per-class precision, recall, and F1
- Confusion matrix

The final model is selected based on the highest validation Macro F1 score. The test set must not be used for model tuning.

## Outputs

Full mode writes to `/kaggle/working/isic_outputs/full` by default:

- `{Model}.pth` - best model weights
- `{Model}_latest.pt` - model, optimizer, scaler, scheduler, and history for continuing training
- `{Model}_history.csv` - epoch-level training and validation metrics
- `{Model}_report.csv` - per-class test reports
- `train_split.csv`, `validation_split.csv`, `test_split.csv` - dataset splits
- `training_comparison.csv`, `test_comparison.csv`, `final_model_comparison.csv`
- Confusion matrix, training curve, prediction, and ROC graph PNG files
- `settings.json`
- `/kaggle/working/isic_outputs/full.zip`

To continue from previously saved training results, set `RESTORE_DIR` to the directory containing the saved output in the Kaggle Input filesystem.

## Notes and Limitations

- The split is performed at the image level, so multiple lesions from the same patient may appear in different splits.
- This notebook does not guarantee patient or lesion independence.
- Unknown-class detection is not implemented.
- The system has not undergone the clinical validation required for clinical use.
- Save a Kaggle notebook version or download the output ZIP to preserve training results.

## File Structure

```text
.
├── README.md
└── notebook556c9d8fa1 (5).ipynb
```
