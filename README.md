# AI School ML Notebooks

AI School ML Notebooks is a cleaned portfolio collection of machine-learning notebooks covering neural networks, convolutional neural networks, emergency vehicle image classification, and general ML learning notes.

## What This Project Does

The repository collects learning and applied ML notebooks from the `AI School` folder into a publishable structure. It is designed to show foundational model-building work without uploading raw datasets, videos, PowerPoint files, or large archives.

## Included Work

- ANN modelling notebook.
- CNN modelling notebook.
- Emergency vehicle detection notebook.
- Emergency vehicle CNN training notebook.
- General ML learning notes.
- Dataset placeholder documentation explaining what data is required.

## Project Structure

```text
notebooks/
  ann_modeling.ipynb
  cnn_modeling.ipynb
  emergency_vehicle_detection.ipynb
  emergency_vehicle_cnn_training.ipynb
  ml_learning_notes.ipynb
data/
  README.md
requirements.txt
.gitignore
README.md
```

## Dataset Policy

Raw datasets, CSV files, videos, archives, and generated outputs are not included. See `data/README.md`.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```
