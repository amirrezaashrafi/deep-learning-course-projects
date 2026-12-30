# Deep Learning Course Projects

Five notebook-based assignments from the Neural Networks and Deep Learning course taught by Dr. Foad Ghaderi. The notebooks contain the coursework implementations and saved experimental results.

| Project | Experiments |
| --- | --- |
| [01 · Polynomial Regression](projects/01-polynomial-regression-bias-variance/) | Bias and variance over repeated samples, batch gradient descent, and polynomial features in NumPy |
| [02 · Multilayer Perceptrons](projects/02-multilayer-perceptrons/) | Architecture and optimization sweeps on synthetic data, followed by seven-class Covertype classification |
| [03 · CIFAR-10 Image Classification](projects/03-cifar10-image-classification/) | Custom CNNs, augmentation, and ImageNet transfer learning with ResNet-18 |
| [04 · AG News Text Classification](projects/04-ag-news-text-classification/) | Word embeddings, GRU tuning, and a bidirectional GRU comparison |
| [05 · Convolutional Autoencoders](projects/05-convolutional-autoencoders/) | AE and VAE experiments on CelebA images and MIDI piano rolls |

## Getting started

Create a Python 3.11 environment from the repository root.

~~~sh
python -m venv .venv
~~~

Activate it with `source .venv/bin/activate` in a POSIX shell or `.\.venv\Scripts\Activate.ps1` in PowerShell, then install the requirements.

~~~sh
python -m pip install -r requirements.txt
~~~

For GPU training, install matching PyTorch and torchvision builds for your platform. The CNN, GRU, and autoencoder notebooks select CUDA when it is available and fall back to CPU. The polynomial and MLP notebooks run on CPU. [PyTorch installation guide](https://pytorch.org/get-started/previous-versions/)

Follow the dataset instructions in the project README, then start `jupyter lab` from that project directory. Relative data paths are resolved there. Projects 02–05 can take substantial time to train. Saved plots and metrics are visible in the notebooks, with selected figures and CIFAR-10 tables under `results/`.

## Author

Amirreza Ashrafi · [GitHub](https://github.com/amirrezaashrafi) · [Machine Learning coursework](https://github.com/amirrezaashrafi/machine-learning-course-projects)
