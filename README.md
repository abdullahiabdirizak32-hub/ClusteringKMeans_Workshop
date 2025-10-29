# ClusteringKMeans_Workshop

A small workshop project demonstrating K-Means clustering on soil properties (Nitrogen and pH) to identify patterns related to soil acidification and fertilizer impact.

## Repository layout

- `kmeans1.ipynb` - main Jupyter notebook that defines the `SoilClusteringNP` class and runs the clustering workflow end-to-end.
- `Data/Crop_recommendationV2.csv` - dataset used by the notebook (should contain `N` and `ph` columns among others).
- `Utils/requirements.txt` - Python dependencies used for the notebook.

## Goal

Use K-Means clustering on the soil dataset to explore relationships between soil Nitrogen (N) and soil pH (ph). The notebook loads the CSV, preprocesses the `N` and `ph` features, scales them, finds an optimal cluster count using the elbow method, applies K-Means, and visualizes the resulting clusters.

## Quick start

1. (Optional) Create and activate a virtual environment (PowerShell example):

	```powershell
	python -m venv .venv; .\.venv\Scripts\Activate.ps1
	```

2. Install dependencies:

	```powershell
	pip install -r Utils\requirements.txt
	```

3. Open the notebook in Jupyter or VS Code and run the cells in order. From PowerShell you can start Jupyter Notebook:

	```powershell
	jupyter notebook kmeans1.ipynb
	```

4. Or run the notebook interactively in VS Code (Python extension) and execute the `if __name__ == "__main__"` block to run the full pipeline.

## What `kmeans1.ipynb` does

- Loads `Data/Crop_recommendationV2.csv` and selects the `N` and `ph` columns.
- Drops rows with missing values in those columns.
- Displays basic statistics and histograms for both features.
- Scales features using `StandardScaler`.
- Uses the elbow method (inertia vs. k) with a simple heuristic to pick an `optimal_k` (fallback to 3 if heuristic fails).
- Applies `KMeans` with `optimal_k` and attaches a `Cluster` column to the dataframe.
- Visualizes the clusters (scatter plot of `ph` vs `N`) and prints cluster means.

## Key class: SoilClusteringNP

Public methods and behavior (short contract):

- __init__(filepath): sets path to CSV and initializes internal state.
- load_data(): reads CSV into `self.df` and prints head of `N` and `ph` columns.
- preprocess(): selects `N` and `ph`, drops NA.
- describe_data(): returns `.describe()` for the two features.
- visualize_distributions(): shows histograms for `N` and `ph`.
- scale_features(): scales and stores features in `self.X_scaled`.
- find_optimal_clusters(max_k=10): computes inertia for k=1..max_k, estimates an optimal k using a simple reduction heuristic, plots the elbow and returns `optimal_k`.
- apply_kmeans(): runs K-Means with `optimal_k`, writes cluster labels to `self.df['Cluster']`, and returns the dataframe.
- visualize_clusters(): scatter plot of clusters (x=`ph`, y=`N`).
- summarize_clusters(): computes and prints cluster means for `N` and `ph`.

Error modes / assumptions:

- The CSV must exist at `Data/Crop_recommendationV2.csv` relative to repo root.
- The CSV must contain numeric `N` and `ph` columns; otherwise preprocessing will fail or produce empty data.

## Expected outputs

- Matplotlib figures: histograms for `N` and `ph`, the elbow plot with chosen k highlighted, and a scatter plot of clusters.
- A printed cluster summary table showing mean `N` and `ph` per cluster.

## Next steps / improvements

- Add unit tests for the preprocessing and clustering pipeline.
- Make the cluster-selection heuristic configurable (e.g., allow silhouette score or Gap statistic).
- Add CLI or small script to run the pipeline headless and save cluster assignments to CSV.
- Make column selection configurable instead of hard-coding `N` and `ph`.

## Credits

Created for a K-Means clustering workshop/demo.

---
If anything in this README is incorrect (missing dataset path, different environment), let me know and I can adapt it.