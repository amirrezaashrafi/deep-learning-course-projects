# Convolutional and Variational Autoencoders

The [notebook](convolutional-autoencoders.ipynb) trains an AE with a 128-dimensional bottleneck and a VAE with a 256-dimensional Gaussian latent space on 64 × 64 RGB CelebA images. The coursework used 50,000 images split 80/10/10 by image. The AE reached **0.00594 validation MSE** after five epochs. The VAE uses binary cross-entropy and an increasing KL weight, so its total loss follows a changing objective during warm-up. The notebook includes latent-space t-SNE plots. The image-wise split can place images of the same person in different splits. [CelebA and its usage agreement](https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html)

![CelebA VAE training and validation loss components](results/celeba-vae-loss-curves.png)

The optional MIDI section fits 1-D convolutional AEs and VAEs on 295 MIDI files represented as binary piano rolls at 20 frames per second. The notebook records training curves and note-activity counts. The AE uses mean weighted reconstruction loss and the VAE uses a summed reconstruction term per example plus KL divergence, so their losses are on different scales. The file-level split can place works by the same composer in different splits.

Install the [shared requirements](../../README.md#getting-started). Save authorized CelebA images under `dataset/50k/` and the original `list_attr_celeba.txt` in `dataset/` for the attribute plots. Use the course subset to match the original experiment. For the MIDI section, put MIDI files you are authorized to use and adapt under `dataset/midi/`. The original MIDI collection and the saved performance files are omitted because redistribution rights could not be verified. Start JupyterLab here. Checkpoints and local MIDI exports go in `outputs/`.

The dataset loader supplies tensors to the training loops and includes filenames when the attribute join needs them. This fixes a loader mismatch in the coursework notebook.
