# MSCS_634_Lab_5

## Purpose of the Lab Work
The purpose of this lab is to apply and compare two unsupervised clustering techniques—Agglomerative Hierarchical Clustering and DBSCAN—on the Wine dataset. The lab focuses on preparing and standardizing data, tuning clustering parameters, visualizing cluster structure, and evaluating outcomes using metrics such as Silhouette Score, Homogeneity Score, and Completeness Score. Through this process, the goal is to understand how algorithm design and parameter choices influence clustering quality, noise detection, and interpretability.

## Key Insights from Clustering Results and Visualizations
- Agglomerative Hierarchical Clustering provided the strongest overall structure for this dataset, with better evaluation scores (Silhouette: 0.2774, Homogeneity: 0.7904, Completeness: 0.7825) than DBSCAN.
- The hierarchical scatter plot and dendrogram both supported a 3-cluster solution, showing clear group separation and meaningful merge distances.
- DBSCAN was highly sensitive to parameter choices: many tested combinations produced only noise points, confirming strong dependence on `eps` and `min_samples`.
- The best DBSCAN setting in this lab (`eps=2.0`, `min_samples=3`) detected multiple clusters but still labeled many observations as noise (64 points), indicating weaker global consistency.
- DBSCAN added value by explicitly identifying outliers/noise, while Agglomerative clustering was more effective for clean partitioning of the Wine data.
- Overall, algorithm selection should match the analysis goal: use Agglomerative for stable class-like grouping, and DBSCAN when noise/outlier detection is a primary objective.

## Challenges Faced and Decisions Made
- **Feature scaling was essential:** Initial clustering behavior was unreliable without standardized features, so all algorithms were run on `X_scaled`.
- **Choosing the number of hierarchical clusters:** Multiple `n_clusters` values were tested, and `n_clusters=3` was selected because it produced the highest silhouette score and matched dendrogram structure.
- **DBSCAN sensitivity to hyperparameters:** Many combinations of `eps` and `min_samples` produced all-noise outcomes, so a grid-style parameter sweep was used instead of relying on a single trial.
- **Final DBSCAN parameter decision:** `eps=2.0` and `min_samples=3` were chosen as the most practical tested setting because they formed non-trivial clusters with lower noise relative to other valid options.
- **Evaluation strategy decision:** The analysis used both internal structure (silhouette, visual separation) and external class alignment metrics (homogeneity, completeness) to avoid relying on one metric alone.