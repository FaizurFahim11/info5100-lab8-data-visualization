# Lab 8 – Data Visualization using Python (Matplotlib & Seaborn)

INFO 5100 – Lab 8

Exploratory visualization of the **Iris** dataset provided with the lab (`IrisDataset.zip`, originally from the
[UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/53/iris)):
150 flowers from 3 species (*setosa*, *versicolor*, *virginica*) with sepal and petal measurements in cm.

## Repository contents

| Path | Description |
|------|-------------|
| `Lab8_Iris_Visualization.ipynb` | Jupyter notebook: loading, checking and plotting the data |
| `data/Iris.csv` | Iris dataset provided with the lab (150 rows: Id, 4 measurements, Species) |
| `charts/` | All charts exported as PNG images |
| `requirements.txt` | Python packages used |

## Setup

```bash
conda create --name info5100 python=3.11
conda activate info5100
pip install -r requirements.txt
jupyter notebook Lab8_Iris_Visualization.ipynb
```

## Visualizations

### 1. Petal length vs petal width – scatter plot (Matplotlib)
![Petal scatter](charts/01_petal_scatter.png)
Petal size separates the species clearly; *setosa* forms its own cluster.

### 2. Pairwise relationships – pair plot (Seaborn)
![Pair plot](charts/02_pairplot.png)
Petal features separate the species better than sepal features.

### 3. Measurements by species – box plot (Seaborn)
![Box plot](charts/03_boxplot_by_species.png)
*Setosa* has the widest sepals but the smallest petals.

### 4. Sepal length distribution – histogram + KDE (Seaborn)
![Sepal length histogram](charts/04_sepal_length_hist.png)
Average sepal length: setosa 5.0 cm, versicolor 5.9 cm, virginica 6.6 cm.

### 5. Correlation heatmap (Seaborn)
![Correlation heatmap](charts/05_correlation_heatmap.png)
Petal length and petal width are strongly correlated (0.96).

### 6. Average measurements by species – grouped bar chart (Matplotlib)
![Mean measurements](charts/06_mean_measurements_bar.png)

## Key findings
- Petal length and width are the best features for telling the species apart.
- *Setosa* is easy to separate; *versicolor* and *virginica* overlap on sepal size.
- *Virginica* has the largest flowers on average.
