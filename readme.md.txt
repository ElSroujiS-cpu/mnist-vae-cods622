# Convolutional VAE for MNIST (CODS 622)

This repository contains the full submission for my CODS 622 project on a convolutional Variational Autoencoder (VAE) for MNIST digit generation.

## Contents

- `CODS622_MNIST_VAE_Report.pdf` – final project report.
- `overleaf_project.zip` – Overleaf export with all LaTeX source (open this to access the `.tex` file and compile the paper).
- `mnist_vae_experiments.ipynb` – Google Colab notebook used for training, latent-size sweeps, and the small $\beta$-VAE variant.
- Figure files (`*.png`, `*.pdf` or `figures.zip`) – generated outputs used in the report (reconstructions, random samples, etc.).

## Reproducing the experiments

1. Download `mnist_vae_experiments.ipynb` and open it in Google Colab.
2. Run the cells from top to bottom (installing the required Python packages in the first cell).
3. The notebook will retrain the models and regenerate the figures included in the report.

## Citation

If you reuse this work, please cite:

> Saly El Srouji, *"Convolutional Variational Autoencoder for MNIST Digit Generation"*, CODS 622, 2025.
