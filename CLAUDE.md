# CLAUDE.md - AI Assistant Guide

## Project Overview

This repository contains Jupyter notebooks for the Korean translation of **"Deep Learning with Python"** by François Chollet (the creator of Keras), published by Gilbut (2018). The original Korean title is "케라스 창시자에게 배우는 딥러닝".

**Purpose**: Educational materials for learning deep learning with Keras through practical code examples.

**Language**: Documentation in Korean; code and variable names in English.

## Technology Stack

- **Python Version**: 3.6
- **Deep Learning Framework**: Keras 2.2 (with TensorFlow backend)
- **Environment**: Jupyter Notebooks
- **Package Manager**: Conda

### Key Dependencies

| Category | Libraries |
|----------|-----------|
| Deep Learning | keras, tensorflow (or tensorflow-gpu) |
| Numerical | numpy, scipy |
| Machine Learning | scikit-learn |
| Image Processing | opencv, pillow |
| Visualization | matplotlib, graphviz |
| Notebook | jupyter, ipython |

## Repository Structure

```
/
├── *.ipynb                    # 19 Jupyter notebooks (main content)
├── datasets/                  # Training datasets
│   ├── aclImdb/              # IMDB movie review dataset
│   ├── cats_and_dogs/        # Image classification dataset
│   ├── jena_climate/         # Time series climate data
│   └── *.jpg, *.png          # Sample images for examples
├── environment-cpu.yml        # Conda environment (CPU)
├── environment-gpu.yml        # Conda environment (GPU)
├── README.md                  # Korean documentation
├── LICENSE                    # MIT License
└── .gitignore                 # Git ignore patterns
```

## Notebooks by Chapter

### Chapter 2 - Neural Network Fundamentals
- `2.1-a-first-look-at-a-neural-network.ipynb` - MNIST digit classification

### Chapter 3 - Machine Learning Basics
- `3.4-classifying-movie-reviews.ipynb` - Binary classification (IMDB sentiment)
- `3.5-classifying-newswires.ipynb` - Multiclass classification (Reuters)
- `3.6-predicting-house-prices.ipynb` - Regression (Boston Housing)

### Chapter 4 - Regularization
- `4.4-overfitting-and-underfitting.ipynb` - Overfitting prevention techniques

### Chapter 5 - Convolutional Neural Networks
- `5.1-introduction-to-convnets.ipynb` - CNN basics
- `5.2-using-convnets-with-small-datasets.ipynb` - Data augmentation
- `5.3-using-a-pretrained-convnet.ipynb` - Transfer learning (VGG16)
- `5.4-visualizing-what-convnets-learn.ipynb` - CNN visualization techniques

### Chapter 6 - Recurrent Neural Networks
- `6.1-one-hot-encoding-of-words-or-characters.ipynb` - Text preprocessing
- `6.1-using-word-embeddings.ipynb` - Word embeddings
- `6.2-understanding-recurrent-neural-networks.ipynb` - RNN/LSTM basics
- `6.3-advanced-usage-of-recurrent-neural-networks.ipynb` - Advanced RNN
- `6.4-sequence-processing-with-convnets.ipynb` - 1D convolutions

### Chapter 8 - Generative Deep Learning
- `8.1-text-generation-with-lstm.ipynb` - Text generation
- `8.2-deep-dream.ipynb` - DeepDream visualization
- `8.3-neural-style-transfer.ipynb` - Neural style transfer
- `8.4-generating-images-with-vaes.ipynb` - Variational autoencoders
- `8.5-introduction-to-gans.ipynb` - GANs

**Note**: Chapter 7 source code is not provided (per original author's policy).

## Development Setup

### Environment Installation

```bash
# CPU-only environment
conda env create -f environment-cpu.yml

# GPU-accelerated environment
conda env create -f environment-gpu.yml

# Activate the environment
conda activate deep-learning-with-python

# Launch Jupyter
jupyter notebook
```

### Running Notebooks

1. Activate the conda environment
2. Launch Jupyter Notebook or JupyterLab
3. Open notebooks and execute cells sequentially
4. Notebooks should be run top-to-bottom; cells may have dependencies on previous cells

## Code Conventions

### Import Patterns

```python
# Version check
import keras
keras.__version__

# Dataset imports
from keras.datasets import mnist, imdb, reuters, boston_housing

# Model building
from keras.models import Sequential, Model
from keras.layers import Dense, Conv2D, MaxPooling2D, Flatten, LSTM, Embedding

# Preprocessing
from keras.preprocessing.image import ImageDataGenerator
from keras.preprocessing.text import Tokenizer
from keras.preprocessing.sequence import pad_sequences
from keras.utils import to_categorical

# Backend operations
from keras import backend as K

# Standard scientific stack
import numpy as np
import matplotlib.pyplot as plt
```

### Model Architecture Patterns

- **Sequential API**: For simple linear layer stacks
- **Functional API**: For complex architectures (multi-input, multi-output)
- **Pre-trained models**: VGG16, Inception for transfer learning

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Variables | snake_case | `train_data`, `model_output` |
| Notebooks | chapter.section-description | `5.2-using-convnets-with-small-datasets.ipynb` |
| Directories | lowercase with underscores | `cats_and_dogs` |

## Files to Ignore (from .gitignore)

- `*.h5` - Saved model weights
- `*.ckpt` - Model checkpoints
- `my_*` - User-generated model files
- `.ipynb_checkpoints/` - Jupyter checkpoints
- `logs/`, `tf_logs/` - TensorFlow logs
- `datasets/glove*` - GloVe embedding files (large)
- `datasets/cats_and_dogs_small` - Processed image dataset

## AI Assistant Guidelines

### When Working with This Codebase

1. **Documentation Language**: The README and notebook markdown are in Korean. Code comments and variable names are in English.

2. **Python Version**: Code is designed for Python 3.6. Some syntax may need updates for newer Python versions.

3. **Keras Version**: Written for Keras 2.2 (standalone). Modern projects should use `tensorflow.keras` instead of standalone Keras.

4. **No Formal Tests**: This is educational material without a test suite. Validation is done by running notebook cells.

5. **Large Datasets**: The `datasets/` directory contains large files (~369MB for aclImdb alone). Be aware of memory constraints.

6. **Cell Dependencies**: Notebooks must be executed sequentially. Later cells depend on variables and models defined earlier.

### Common Tasks

- **Adding new examples**: Create a new notebook following the naming convention `chapter.section-topic.ipynb`
- **Updating for modern Keras**: Replace `from keras...` with `from tensorflow.keras...`
- **Dataset paths**: Use relative paths from the repository root (e.g., `datasets/aclImdb/`)

### External Resources

- **Translator's GitHub**: https://github.com/rickiepark/deep-learning-with-python-notebooks
- **Translator's Blog**: https://tensorflow.blog/
- **Original Book**: "Deep Learning with Python" by François Chollet

## License

MIT License (François Chollet, 2017)
