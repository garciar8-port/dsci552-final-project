# Seven-scene image classification

The executed notebook compares ResNet50, ResNet101, EfficientNetB0 and VGG16 on the same seven scene classes. Open [the notebook](Garcia_Rodrigo_Final_Project.ipynb) to read the analysis and see all six saved figures.

## Recompute the results

1. Clone or download the repository. Keep the `experiments/` directory next to the notebook.
2. From the directory containing the notebook, use a Python 3.12 environment and run the commands below.
3. Open the notebook, leave `MODE = "review"` selected, then restart the kernel and run all cells.

```bash
python -m pip install -r requirements.txt
python -m notebook
```

Review mode uses the four saved Keras classifiers to predict on the original features for 12,828 training, 3,206 validation and 3,400 test images. It recomputes the metrics and confusion matrices and plots the logged training histories. It requires no fitting, weight downloads, GPU or Git LFS.

## Files per model

- `*_head.keras` contains the trained seven-class classifier.
- `*_history.json` contains the per-epoch training and validation measurements.
- `train_01.npz` through `train_04.npz`, `val_01.npz` and `test_01.npz` contain paired feature vectors and one-hot labels. The notebook reads them directly in order. Compression preserves the original values and precision.

## Optional image demonstrations and training

The course photographs are excluded. Figures 2–4 are visible in the saved notebook and are skipped on a fresh run without images. To regenerate them, place the course dataset in `data/seg_train/` and `data/seg_test/`, each with one subfolder per scene.

Only `MODE = "train"` fits new classifiers. It requires the dataset and either cached ImageNet weights or internet access. The notebook generates the augmented training views during that run and writes new results under `cache/`. The original experiments remain separate.
