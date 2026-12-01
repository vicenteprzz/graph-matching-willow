# Graph Matching on WILLOW-ObjectClass

Finding keypoint correspondences between pairs of images by modelling each image as a **graph** and solving a **graph matching** problem. The experiments run on the [WILLOW-ObjectClass](https://www.di.ens.fr/willow/research/graphlearning/) benchmark (cars, ducks, faces, motorbikes and wine bottles).

**Python · NumPy · SciPy · NetworkX · node2vec · Matplotlib · Jupyter**

## Pipeline

1. **Graph construction**: build a graph over the annotated keypoints of each image (Delaunay triangulation, k-NN and fully connected variants).
2. **Node and edge affinities**: combine spatial and geometric descriptors into an affinity matrix.
3. **Matching**: solve the assignment between the two graphs and score it against the ground truth.
4. **Topological features**: add **node2vec** embeddings to the spatial descriptors and grid-search how to weight the two.
5. **SoftAssign**: implement **Sinkhorn** normalisation and the **SoftAssign** graduated-assignment algorithm from scratch, tune its annealing schedule (β₀, β_f, rate), then turn the soft matching into a binary one.

## Results

Mean matching accuracy over every image pair in each class (Delaunay graphs, spatial affinity):

| Class | Accuracy | Pairs |
|---|---|---|
| Winebottle | **92.3%** | 2145 |
| Motorbike | 88.4% | 780 |
| Face | 86.9% | 5886 |
| Duck | 77.3% | 1225 |
| Car | 72.2% | 780 |

The full results, including the node2vec weighting grid and the SoftAssign tuning, are in [`results/`](results).

## Notebooks

| # | Notebook | Topic |
|---|---|---|
| 1 | [01_intro](notebooks/01_intro.ipynb) | Loading WILLOW, visualising keypoints |
| 2 | [02_graph_construction](notebooks/02_graph_construction.ipynb) | Delaunay / k-NN / complete graphs |
| 3 | [03_graph_matching](notebooks/03_graph_matching.ipynb) | Affinity matrices and the end-to-end matching pipeline |
| 4 | [04_topological_features](notebooks/04_topological_features.ipynb) | node2vec embeddings plus spatial features |
| 5 | [05_softassign](notebooks/05_softassign.ipynb) | Sinkhorn and SoftAssign from scratch |

## Running

Download WILLOW-ObjectClass and extract it to `WILLOW-ObjectClass/` at the repository root, then open the notebooks in order. The notebooks are in Spanish.

---

Built for *Técnicas y Algoritmos de Búsqueda* (BSc in Artificial Intelligence Engineering, University of Alicante).
