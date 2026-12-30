# CIFAR-10 Image Classification

The [notebook](cifar10-classification.ipynb) keeps the official 10,000-image test set and stratifies the training set into 45,000 training and 5,000 validation images. It compares a two-block baseline CNN with a deeper CNN that uses batch normalization, dropout, and weight decay. The hyperparameter sweep uses a 10,000-image training subset. The regularized CNN then trains on 45,000 images with and without random crops, horizontal flips, and color jitter. [CIFAR-10 dataset and technical report](https://www.cs.toronto.edu/~kriz/cifar.html)

The augmented CNN reached **86.47% test accuracy** and **0.8631 macro F1**. The ImageNet-pretrained ResNet-18 reached **89.04%** and **0.8901** after training a new head and fine-tuning the last two residual stages. The augmentation runs used different epoch budgets. The diagnostic that applies random transforms at validation time measures sensitivity to the evaluation distribution.

![Test set confusion matrix for the augmented CNN](results/cnn-test-confusion-matrix.png)

[Augmentation curves](results/augmentation-curves.png) · [Validation results](results/aug_vs_noaug_metrics.csv) · [Hyperparameter sweep](results/hyperparameter_results.csv) · [Test comparison](results/final_comparison.csv)

Install the [shared requirements](../../README.md#getting-started) and start JupyterLab here. Torchvision downloads CIFAR-10 into `data/` and caches the ImageNet weights on first use. You can also extract the official Python archive into `data/cifar-10-batches-py/` before running. Full training is best run on a CUDA GPU. [Torchvision ResNet-18 weights](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet18.html)
