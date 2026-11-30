# Forum Analysis and Enhancement

**Topic modelling, clustering and sentiment analysis of 25,000+ forum posts, with a sentiment-based emoji recommender and an interactive dashboard.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Topic%20Modelling%20%7C%20Sentiment-informational)

Final project for a Machine Learning course. Developed in collaboration with Marina Gómez, María Magro and Ángela Durán.

---

## Overview

Online forums generate large amounts of unstructured text that is hard to navigate. This project analyses user-generated content from a public forum to understand **what people talk about** (topics), **how they feel** (sentiment and emotion) and **how posts group together** (clusters), and uses those findings to propose a user-experience enhancement: **recommending emojis that match the emotional tone of each post**.

## Pipeline

```mermaid
flowchart LR
    A[Web scraping<br/>25,000+ posts] --> B[Preprocessing]
    B --> C[Vectorization<br/>TF-IDF · GloVe · LDA]
    C --> D[Dimensionality reduction<br/>SVD · PCA]
    D --> E[Clustering]
    B --> F[Sentiment analysis<br/>NRC · VADER]
    E --> G[Emoji recommendation<br/>Top 3 per post]
    F --> G
    G --> H[Interactive dashboard]
```

## Data

| Dataset | Source | Use |
|---|---|---|
| Forum posts (25,000+) | Scraped from [Something Awful Forums](https://forums.somethingawful.com) with `BeautifulSoup` | Main corpus |
| Emoji dataset | [Kaggle](https://www.kaggle.com/datasets/subinium/emojiimage-dataset) | Emoji descriptions for matching |
| NRC Emotion Lexicon, VADER | Public lexicons | Emotion and polarity scoring |
| GloVe pre-trained embeddings | Public embeddings | Word vectorization |

## Methods

**Preprocessing.** HTML tag removal, contraction expansion, tokenization, lemmatization and stopword removal.

**Vectorization and dimensionality reduction.**

| Representation | Reduction |
|---|---|
| TF-IDF | SVD |
| GloVe embeddings | PCA |
| LDA topic model (Mallet) | none |

**Clustering.** The number of clusters was chosen per representation using the elbow method and silhouette-based scores.

**Sentiment analysis.** The NRC lexicon classifies posts and emojis into emotions (e.g. joy, anger), and VADER provides positive, negative or neutral polarity.

**Emoji recommendation.** Posts and emojis are compared with cosine similarity, and the three closest emojis are suggested for each post. A second approach maps topics (represented with GloVe embeddings) to emojis to give richer and more diverse suggestions.

## Results

| Representation | Clusters | Rationale |
|---|---|---|
| TF-IDF + SVD | **15** | Matched the elbow criterion and gave a level of detail suitable for further analysis |
| GloVe + PCA | **65** | Silhouette score of 0.9658. A 95-cluster solution scored highest overall but was too complex to interpret, so the second-best option was chosen |

The final pipeline combines the cluster assignment, the sentiment profile of each post and the emoji similarity ranking into a single recommendation step that also works on new, unseen posts.

## Dashboard

An interactive dashboard (`Dashboard_Forum_Enhacement.ipynb`) lets users explore the results:

- **Cluster visualization:** interactive scatter plots, with post title, cluster and recommended emojis shown on selection
- **Post selector:** filter posts by sentiment, topic and emotion
- **Emoji cloud:** highlights the emojis most relevant to the selected content
- **Recommendation pipeline:** runs sentiment analysis and clustering on a new post and returns suggested emojis

## Repository structure

```
├── Data/                              Datasets used in the project
├── scrap_all.py                       Forum scraping script
├── Notebook_final_project_ML.ipynb    Full analysis: preprocessing, clustering, sentiment, recommendation
├── Dashboard_Forum_Enhacement.ipynb   Interactive dashboard
└── report final.pdf                   Full project report
```

## Authors

Sara Piñas García · Marina Gómez · María Magro · Ángela Durán
