# Hyperspectral Clustering

Unsupervised learning project for hyperspectral and satellite imagery analysis.

This repository focuses on clustering, dimensionality reduction, and feature extraction for two remote sensing datasets:

- **Salinas hyperspectral image** for spectral analysis, clustering, and PCA experiments
- **EuroSAT** for CNN feature extraction and image clustering with MobileNetV3

## Project Highlights

- Hyperspectral image exploration and annotation visualization
- Spectral signature analysis across classes
- Correlation analysis of spectral bands
- K-Means and Fuzzy C-Means clustering
- PCA-based dimensionality reduction and evaluation
- CNN feature extraction with MobileNetV3 on EuroSAT
- Prediction export to CSV and NumPy formats

## Repository Contents

- `HyperspectralClustering.ipynb` - main notebook with the full analysis workflow
- `salinas_image.npy` - hyperspectral image data
- `salinas_labels.npy` - Salinas ground-truth labels
- `2750/` - EuroSAT image folders
- `requirements.txt` - Python dependencies

## Requirements

Use Python 3 with the packages listed in `requirements.txt`.

Install them with:

```bash
python -m pip install -r requirements.txt
```

## Usage

1. Clone the repository.
2. Install the dependencies.
3. Open `HyperspectralClustering.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
4. Run the notebook cells in order.

## Expected Outputs

The notebook produces:

- clustering metrics such as ARI and silhouette score
- PCA variance summaries
- visual comparisons between cluster assignments and ground truth labels
- EuroSAT prediction exports, including:
  - `eurosat_cnn_cluster_predictions.csv`
  - `eurosat_cnn_cluster_labels.npy`
  - `eurosat_raw_pixel_cluster_labels.npy`

## Notes

- The notebook is designed to run with `shuffle=False` for aligned clustering comparisons.
- Outputs should be cleared before publishing or committing to version control.


