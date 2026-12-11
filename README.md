# VAE paper validation (DATA 275P)
Reimplementation of Auto-Encoding Variational Bayes (Kingma & Welling, 2014) vs. wake-sleep on MNIST.

- `vae_project_full.ipynb`: main experiments (AEVB and wake-sleep sweep over latent sizes, plots, diagnostics). Run top to bottom; set SMOKE = False for the full runs.
- `vae_prelim_experiment.ipynb`: preliminary experiment (PCA baseline and short VAE run).
Requires PyTorch, torchvision, scikit-learn, matplotlib. MNIST downloads automatically.
