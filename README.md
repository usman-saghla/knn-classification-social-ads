# K-Nearest Neighbors (K-NN)

A small project that demonstrates K-Nearest Neighbors (K-NN) classification using the `Social_Network_Ads.csv` dataset. The analysis and model implementation are provided in the Jupyter notebook `k_nearest_neighbors.ipynb`.

## Project structure

- `k_nearest_neighbors.ipynb` — Jupyter notebook with the full data preprocessing, model training, evaluation and visualization for K-NN.
- `Social_Network_Ads.csv` — Dataset used in the notebook (features and target).

## Overview

This repository walks through a typical supervised classification workflow using the K-NN algorithm:

- Load and inspect the data
- Preprocess features (scaling, splitting)
- Train a K-NN classifier
- Evaluate performance (confusion matrix, accuracy)
- Visualize decision boundaries and results

The notebook is educational and intended for learning and experimentation.

## Requirements

Recommended Python packages:

- Python 3.8+ (3.9/3.10/3.11 are fine)
- numpy
- pandas
- scikit-learn
- matplotlib
- seaborn
- jupyter or jupyterlab

You can create a virtual environment and install the packages using PowerShell (run from the project folder):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install numpy pandas scikit-learn matplotlib seaborn jupyter
```

Alternatively install from a `requirements.txt` (not included by default). To create one locally, you can run:

```powershell
pip freeze > requirements.txt
```

## How to run

Open the project folder in VS Code or any editor that supports Jupyter notebooks. Then:

1. Activate your virtual environment (see commands above).
2. Launch Jupyter Notebook or JupyterLab:

```powershell
jupyter notebook
# or
jupyter lab
```

3. Open `k_nearest_neighbors.ipynb` and run the cells sequentially. The notebook contains explanatory text and plots to help you follow the steps.

## Expected outputs

Running the notebook will produce:

- Printed dataset summaries and shapes
- Visualizations of the dataset and decision boundaries
- A trained K-NN classifier and evaluation metrics such as accuracy and a confusion matrix

## Notes

- The notebook expects `Social_Network_Ads.csv` to be in the same folder as the notebook (as it currently is).
- If you see warnings from scikit-learn about default value changes, updating scikit-learn to a modern version (>=1.0) is recommended.

## Next steps / ideas

- Add a `requirements.txt` to pin exact package versions used for reproducibility.
- Convert the notebook into a Python script or package if you want to run the workflow programmatically.
- Experiment with different values of k, distance metrics, and scaling strategies.

## License

If you want to add a license, a common choice for educational projects is the MIT license. Let me know if you want me to add one.

## Contact

If you want changes to the README (more details, badges, or a requirements file), tell me what to include and I'll update it.