# AGENTS.md

## Project Overview

Deep learning learning-by-hand project using Jupyter notebooks. Plant image classification dataset (30 classes, ~21k images) and MNIST.

## Structure

```
LearningDeepByHand/
├── data/
│   ├── archive/          # Plant dataset
│   │   ├── train.csv / val.csv / test.csv
│   │   ├── train/        # 30 plant classes (aloevera, banana, ..., watermelon)
│   │   ├── val/
│   │   └── test/
│   └── MNIST/raw/        # MNIST digit dataset
├── models/               # Saved model checkpoints (empty)
├── *.ipynb               # Jupyter notebooks (experiments)
├── requirements.txt      # Empty
└── README.md             # Empty
```

## Data Format

- `data/archive/train.csv` — CSV with columns: `image:FILE` (path), `category` (int 0-29)
- Image paths in CSV are relative to `data/archive/` (e.g., `train/aloevera/aloevera0.jpg`)
- 30 plant classes listed in `data/archive/train/classname.txt`

## Key Notebook: My_work3.ipynb

VGG16-style ConvNet for plant classification. Uses PyTorch.

**Common pitfalls:**
- Transform: `Resize(224,224)` + `ToTensor()`. Normalize is commented out.
- Model outputs 30 classes (not configurable from CSV)
- Dataset class `MyDataset` reads CSV at init — ensure CSV paths match actual file layout
- Training on CUDA if available (`torch.device("cuda:0")`)
- Batch size: 16

## Commands

```bash
# Run a notebook
jupyter notebook <name>.ipynb

# Python environment
pip install -r requirements.txt  # Currently empty — install manually:
pip install torch torchvision pandas pillow opencv-python matplotlib
```

## Environment

- Python 3 (conda or venv recommended)
- PyTorch + torchvision
- Jupyter notebooks
- Windows (primary dev platform based on paths)
