# MSCS 634 - Lab 5: Clustering Techniques Using DBSCAN and Hierarchical Clustering

## Purpose

This repository contains my work for **Lab 5** of the course *MSCS 634 - Advanced Artificial Intelligence*. The goal of this lab is to explore and compare two unsupervised clustering algorithms – **Agglomerative Hierarchical Clustering** and **DBSCAN** – using the well‑known **Wine dataset** from Scikit‑Learn. The lab emphasises practical application, parameter tuning, performance evaluation, and visual interpretation of clustering results.

## Dataset and Preprocessing

- **Dataset:** The Wine dataset consists of 178 samples, each with 13 chemical attributes (e.g., alcohol, malic acid, flavonoids, proline). The samples belong to three different cultivars (ground truth).
- **Preprocessing:**
  - All features were standardised using `StandardScaler` to give each attribute equal weight.
  - Principal Component Analysis (PCA) was applied to reduce the data to two principal components for visualisation purposes.

## Methodology

### 1. Hierarchical Clustering (Agglomerative)

- Applied **Ward’s linkage** to minimise within‑cluster variance.
- Tested cluster counts `k = 2, 3, 4, 5, 6`.
- Visualised clusters on the PCA‑reduced space.
- Generated a dendrogram to inspect the hierarchical merging structure.
- Evaluated using:
  - **Silhouette Score**
  - **Homogeneity Score**
  - **Completeness Score**

### 2. DBSCAN

- Experimented with six combinations of parameters:
  - `eps` (neighbourhood radius): 0.8, 1.0, 1.2, 1.5
  - `min_samples` (minimum points to form a dense region): 5, 8
- Visualised cluster assignments (including noise points) on the PCA projection.
- Computed the same evaluation metrics as for hierarchical clustering.

## Results and Key Insights

### Hierarchical Clustering

The hierarchical method performed consistently well:

| Clusters | Silhouette | Homogeneity | Completeness |
|---------|------------|-------------|--------------|
| 2       | 0.267      | 0.444       | 0.774        |
| **3**   | **0.277**  | **0.790**   | **0.783**    |
| 4       | 0.226      | 0.790       | 0.649        |
| 5       | 0.187      | 0.811       | 0.576        |
| 6       | 0.180      | 0.835       | 0.553        |

- The **best performance** is achieved with **3 clusters**, matching the natural number of wine cultivars.
- The dendrogram clearly shows three major branches with long vertical gaps, confirming that `k=3` is a natural choice.
- Hierarchical clustering is **stable**, **interpretable**, and does not require extensive parameter tuning.

### DBSCAN

Under all tested parameter combinations, **DBSCAN failed to form any clusters** – every data point was labelled as noise (0 clusters, Silhouette score undefined). The final plot for `eps=1.0, min_samples=5` shows all 178 points as noise.

| eps | min_samples | Clusters | Silhouette | Homogeneity | Completeness |
|-----|-------------|----------|------------|-------------|--------------|
| 0.8 | 5           | 0        | NaN        | 0.0         | 1.0          |
| 0.8 | 8           | 0        | NaN        | 0.0         | 1.0          |
| 1.0 | 5           | 0        | NaN        | 0.0         | 1.0          |
| 1.0 | 8           | 0        | NaN        | 0.0         | 1.0          |
| 1.2 | 5           | 0        | NaN        | 0.0         | 1.0          |
| 1.5 | 5           | 0        | NaN        | 0.0         | 1.0          |

- This negative result highlights DBSCAN’s **extreme sensitivity to parameter selection**. The chosen `eps` values were too small for the density distribution of the Wine data (as projected onto PCA).
- To obtain meaningful clusters, one would need to perform a more systematic search (e.g., plot the k‑distance graph) or use a much larger `eps` (e.g., 2.0 or 3.0).
- Despite the failure, this outcome reinforces an important lesson: DBSCAN is not a “plug‑and‑play” method; it requires careful calibration and is best suited for datasets with well‑defined dense regions and clear outliers.

## Challenges and Decisions

- **DBSCAN Parameter Tuning:** The initial choice of `eps` values was based on common heuristics, but they proved insufficient for this dataset. A more data‑driven approach (e.g., analysing the nearest‑neighbour distances) could have yielded better parameters. I decided to keep the failed runs in the notebook to demonstrate the real‑world challenge of tuning density‑based algorithms.
- **Hierarchical vs. DBSCAN:** The comparison shows that hierarchical clustering is more robust for this particular dataset because the true classes are compact and well separated. The decision to use Ward’s linkage was appropriate given the relatively spherical nature of the clusters.
- **Evaluation Metrics:** I chose Silhouette, Homogeneity, and Completeness because they provide complementary views: internal cohesion (Silhouette) and agreement with ground truth (Homogeneity/Completeness). This allowed a balanced assessment.

## Instructions for Running the Notebook

1. Clone the repository:
   ```bash
   git clone https://github.com/Raghavadv2034/MSCS_634_Lab_5.git
   cd MSCS_634_Lab_5
   ```
2. Install the required dependencies (preferably in a virtual environment):
   ```bash
   pip install numpy pandas matplotlib scikit-learn scipy
   ```
3. Launch Jupyter Notebook or JupyterLab:
   ```bash
   jupyter notebook
   ```
4. Open the notebook `lab-5-clustering-techniques-mscs634.ipynb` and run all cells sequentially.

The notebook is self‑contained and includes all visualisations and evaluation outputs.

## Conclusion

This lab provides a practical comparison of two popular clustering algorithms. **Hierarchical Clustering** delivers stable, interpretable results and identifies the three wine cultivars effectively. **DBSCAN**, while conceptually powerful for outlier detection and arbitrary shapes, requires meticulous tuning and may fail when parameters are not optimally set. The experience reinforces that algorithm selection and parameterisation must be guided by the data’s characteristics and the specific analytical goals.

