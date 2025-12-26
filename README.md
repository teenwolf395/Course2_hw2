# Autoencoder dimensionality reduction + classification

Files added:

- `autoencoder_classification.py` — end-to-end script: loads `heart.csv`, preprocesses, trains an autoencoder, extracts compressed features, trains a classifier, saves models and compressed features.
- `requirements.txt` — Python dependencies.

Quick start:

1. Create a virtual environment and install requirements:

```bash
python -m venv .venv
.
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Run the script from the repository folder (where `heart.csv` sits):

```bash
python autoencoder_classification.py
```

Outputs will be saved in `models/` (encoder, autoencoder, classifier and `compressed_features.csv`).

Notes:
- Adjust hyperparameters (latent dimension, epochs) inside the script as needed.
- If TensorFlow installation is heavy, you can replace the classifier with a simple scikit-learn pipeline using the compressed features exported to `models/compressed_features.csv`.