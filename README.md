# Machine Learning Foundations

A collection of machine learning exercises with a Formula 1 theme. It moves from object-oriented Python to data analysis, model building and an automatic differentiation engine.

**Stack:** Python · NumPy · Pandas · scikit-learn · LightGBM · Gensim · Matplotlib

## Contents

| Folder | Project | Topics |
|---|---|---|
| `Task1` | Gear display, text codec and F1 racing game | Object-oriented design, encoding |
| `Task2/Task2.1` | F1 results analysis | Merging, cleaning and exploring 26,759 race results |
| `Task2/Task2.2` | Principal Component Analysis | PCA in NumPy and in pure Python, similarity measures |
| `Task2/Task2.3` | Driver and team matching | GloVe word embeddings, cosine similarity |
| `Task3.1` | Spam detection | Logistic regression written from scratch, imbalanced data |
| `Task3.2` | Calorie prediction | Linear regression, LightGBM, random search |
| `Task4` | Automatic differentiation engine | Backpropagation, computation graphs |

## Highlights

**Automatic differentiation engine.** A `Value` class records each operation in a computation graph and works out gradients automatically. The notebook builds up from numerical derivatives to backpropagation through a neuron.

**Spam detection.** The classes are imbalanced, so the model is judged on F1 instead of accuracy. Settings are tuned on a separate validation set.

**Calorie prediction.** Compares a linear model with a tree-based LightGBM model tuned by random search.

**F1 racing game.** Drivers and moves are built with abstraction, inheritance and polymorphism.

## Getting started

```bash
pip install numpy pandas scikit-learn lightgbm gensim matplotlib seaborn ydata-profiling
```

Each notebook runs on its own. The datasets are not included, so update the file paths before running.
