# Multilayer Perceptron Experiments

The [notebook](multilayer-perceptrons.ipynb) begins with 3,500 synthetic binary examples and two input features. It compares MLP depth and width, estimates squared bias and variance from 30 bootstrap fits per architecture, and varies activation, regularization, batch size, learning rate, and optimizer. The synthetic experiments repeatedly inspect the same 700-example split.

On UCI Covertype, three MLPs train for 40 epochs on standardized features. The stratified train, validation, and test splits contain 418,328, 46,481, and 116,203 examples. The four-layer, 192-unit model reached **94.63% test accuracy** and **0.9216 macro F1**. The five-layer, 256-unit model with 30% dropout scored 90.29% and 0.8456. Width, depth, and dropout vary together in that comparison. [UCI Covertype](https://archive.ics.uci.edu/dataset/31/covertype)

![Training and validation loss curves for the three Covertype MLPs](results/covertype-loss-curves.png)

Install the [shared requirements](../../README.md#getting-started) and start JupyterLab here. Place the coursework CSV, with the class as its final column, at `dataset/covtype.csv` or let scikit-learn download and cache the UCI dataset. The synthetic section runs independently of Covertype. [scikit-learn Covertype loader](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_covtype.html)
