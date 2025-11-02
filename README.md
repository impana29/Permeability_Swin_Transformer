Estimating the Permeability of Porous Media with Swin Transformer

A deep learning framework for predicting the permeability of porous media using the Swin Transformer architecture.
This project explores how transformer-based models can outperform conventional CNNs (DenseNet, ResNet) in permeability prediction from 2D and 3D porous media images.

📘 Overview

Traditional numerical simulations for permeability prediction (e.g., CFD and LBM) are accurate but computationally expensive.
This repository provides a deep learning surrogate model that replaces expensive simulations with a trained Swin Transformer model capable of efficient, high-accuracy permeability prediction.

Key features:

Swin Transformer adapted for regression tasks.
Evaluation on 2D synthetic, noisy, and rock thin-section datasets.
Comparison with CNN-based architectures (DenseNet, ResNet).
Experimental exploration of 3D porous structures using CFD and LBM.

🧠 Methodology
1. Dataset Preparation

Synthetic porous structures generated using Voronoi-based topology.
Permeability computed via COMSOL Multiphysics (FEM) and validated using Lattice Boltzmann Method (Palabos).
Datasets normalized and split into:
60% Training
20% Validation
20% Testing

2. Model Architecture

Custom Swin Transformer with regression head:
ReLU activation
Dropout regularization
Fully connected layer for permeability prediction
Optimized using Adam optimizer with cosine learning rate scheduler.

3. Performance
Dataset	Model	R² Score
Synthetic	Swin Transformer	0.9814
Noisy	Swin Transformer	0.9235
Rock thin sections	Swin Transformer	0.9382
DenseNet / ResNet	Lower performance

🧩 Requirements
Dependencies

Python 3.10+
PyTorch ≥ 2.0
NumPy
OpenCV
Matplotlib
tqdm
scikit-learn
