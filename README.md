# Análisis de Redes y Grafos con Python · Graph Network Analysis with Python

---

## Español

### Descripción

Colección de análisis de redes complejas implementados en Python sobre un notebook Jupyter. Abarca desde la construcción y visualización de grafos básicos hasta el análisis de datasets reales y la predicción de enlaces, aplicando métricas estructurales y algoritmos de teoría de grafos.

### Temas cubiertos

- Construcción de grafos dirigidos y no dirigidos con atributos en nodos y aristas
- Cálculo de métricas: densidad, grado, coeficiente de agrupamiento, diámetro
- Medidas de centralidad: grado, cercanía, intermediación, PageRank, eigenvector
- Subgrafos, filtrado por atributos y análisis de componentes conexas
- Modelos de grafos aleatorios: Barabási-Albert (redes sin escala)
- Análisis de grafos geográficos reales con coordenadas espaciales
- Análisis de redes empresariales con múltiples tipos de relación
- Predicción de enlaces: CommonNeighbours, AdamicAdar, Jaccard, ResourceAllocation

### Tecnologías

| Librería | Uso |
|---|---|
| `networkx` | Construcción, análisis y métricas de grafos |
| `matplotlib` | Visualización de redes y gráficos estadísticos |
| `pandas` | Manipulación tabular de atributos y métricas |
| `linkpred` | Modelos de predicción de enlaces |
| `numpy` | Operaciones numéricas auxiliares |

### Estructura

```
Grafos/
├── PEC1_GRAFOS_JHON_CAMPOVERDE.ipynb   # Notebook principal
└── README.md
```

### Ejecución

```bash
pip install networkx matplotlib pandas linkpred numpy
jupyter notebook PEC1_GRAFOS_JHON_CAMPOVERDE.ipynb
```

---

## English

### Description

Collection of complex network analyses implemented in Python in a Jupyter notebook. It covers graph construction and visualization, real-world dataset analysis, and link prediction, applying structural metrics and graph theory algorithms.

### Topics covered

- Building directed and undirected graphs with node and edge attributes
- Metrics: density, degree, clustering coefficient, diameter
- Centrality measures: degree, closeness, betweenness, PageRank, eigenvector
- Subgraphs, attribute-based filtering and connected component analysis
- Random graph models: Barabási-Albert (scale-free networks)
- Real geographic graph analysis using spatial coordinates
- Business network analysis with multiple relationship types
- Link prediction: CommonNeighbours, AdamicAdar, Jaccard, ResourceAllocation

### Tech stack

| Library | Purpose |
|---|---|
| `networkx` | Graph construction, analysis and metrics |
| `matplotlib` | Network visualization and statistical charts |
| `pandas` | Tabular manipulation of attributes and metrics |
| `linkpred` | Link prediction models |
| `numpy` | Auxiliary numerical operations |

### Structure

```
Grafos/
├── PEC1_GRAFOS_JHON_CAMPOVERDE.ipynb   # Main notebook
└── README.md
```

### Usage

```bash
pip install networkx matplotlib pandas linkpred numpy
jupyter notebook PEC1_GRAFOS_JHON_CAMPOVERDE.ipynb
```
