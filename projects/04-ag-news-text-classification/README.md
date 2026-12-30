# AG News Text Classification with GRUs

The [notebook](ag-news-classification.ipynb) classifies headlines and descriptions into World, Sports, Business, and Sci/Tech. The coursework used balanced course CSVs with 30,000 training-pool and 2,000 test rows. A stratified split sets aside 6,000 training-pool rows for validation. The vocabulary is fitted on the remaining training rows. [AG News benchmark paper](https://arxiv.org/abs/1509.01626)

The model uses 100-dimensional embeddings and a two-layer GRU. The sweep varies hidden width and sequence length. Training uses Adam, gradient clipping, and checkpoint selection by validation loss. The sweep ranks configurations by peak validation accuracy. The selected 256-unit GRU with a length cap of 100 reached **87.70% test accuracy** and **0.8767 macro F1**. The BiGRU reached **87.10%** and **0.8710**. The recurrent layers process padded steps, which can affect the sequence-length comparison.

![GRU confusion matrix on the course test set](results/test-confusion-matrix.png)

Place the course files at `dataset/train.csv` and `dataset/test.csv`. Each CSV has a header and three columns in order: one-based class ID, title, and description. If the course subset is unavailable, the public benchmark can support a separate run after conversion to those columns. Its splits and text schema differ from the course CSVs. Install the [shared requirements](../../README.md#getting-started) and launch JupyterLab here. Checkpoints go in `outputs/`. [Public AG News benchmark](https://huggingface.co/datasets/fancyzhx/ag_news)
