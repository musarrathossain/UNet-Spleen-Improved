# UNet-Spleen-Improved

This repository contains an improved MONAI-based 3D spleen segmentation pipeline, including:
- Preprocessing improvements (orientation, spacing, windowing)
- A deeper 3D UNet (num_res_units=3)
- Dice + Focal loss
- Cosine Annealing scheduler
- Full training notebook
- Figures for qualitative and quantitative evaluation

## Repository Structure
```
UNet-Spleen-Improved/
├── notebooks/
│   └── spleen_segmentation_ADVANCED_EXPERIMENT.ipynb
├── src/
│   ├── model.py
│   ├── dataset.py
│   ├── train.py
│   └── infer.py
├── figures/
│   ├── loss_curve.png
│   ├── dice_curve.png
│   ├── qualitative_grid.png
│   ├── example_0.png
│   ├── example_1.png
│   └── example_2.png
├── requirements.txt
├── LICENSE
└── .gitignore
```

## Installation

```
pip install -r requirements.txt
```

## Training

```
python src/train.py
```

## Inference

```
python src/infer.py
```
