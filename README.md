# How Portable Are Training Recipes? Matched-Compute, Reliability-First Evaluation, Across Vision and Text, with SAGE Concordance-Aware Optimisation

**Samuel Inman-Altass** · Working paper, 2026 (targeting TMLR) · [Read the paper (PDF)](https://drive.google.com/file/d/1h8CEOgbI8ZwK2buIx_khWIHh_4nwU7eg/view)

## In brief

A "training recipe" is the bundle of choices used to train a network: optimiser, learning-rate schedule, regularisation and data augmentation. Recipes are routinely copied from one model to another. This paper tests whether they still work when moved, giving every recipe exactly the same computing time on the same hardware, and judging each one on reliability as well as accuracy. It also introduces SAGE, a new optimiser.

## Approach

- **Recipes:** SGD with Nesterov momentum (R1), AdamW (R2) and sharpness-aware minimisation, SAM (R3).
- **Models and data:** ResNet-18, ConvNeXt-Tiny and Swin-Tiny on CIFAR-10, CIFAR-10-C and CIFAR-100; BiGRU and DistilBERT (fully fine-tuned and with BitFit) on IMDb, tested out of domain on Yelp Polarity.
- **Fair comparison:** the same wall-clock budget on the same NVIDIA A100 GPU (one hour for vision, ten minutes for text), five random seeds each.
- **Reliability:** calibration, corruption robustness, adversarial robustness and domain shift, besides accuracy.
- **SAGE:** splits each mini-batch in two and checks whether the two halves' gradients agree; when they disagree, it takes a smaller step. It needs about the same computation as standard SGD, though in the paper's sequential implementation each step took about seven times as long.

## Results

- The most accurate recipe is not the most reliable: SGD gave the lowest validation loss on all three vision models, yet on ConvNeXt-Tiny AdamW gave 36% lower corruption error and 2.7 times the adversarial robustness.
- Under a fixed time budget SAM breaks down: it ran 8 to 9 times slower per step than SGD, so it took 8.7 times fewer steps.
- SAGE gave the best all-round reliability on ConvNeXt-Tiny (92.5% accuracy, calibration error 0.012, corruption error 0.198, adversarial accuracy 0.503), beating every baseline on calibration and adversarial robustness.
- On Swin-Tiny trained from scratch, SAGE lifted accuracy from about 40% to 61.3%.

## Files

| File | What it is |
|---|---|
| `Architecture.ipynb` | The whole study in TensorFlow: every recipe, model, evaluation and SAGE variant, with their outputs |

## Running it

Open `Architecture.ipynb` in Google Colab with an A100 GPU and run it from the top. It loads the datasets through TensorFlow Datasets and saves every configuration, log and checkpoint to Google Drive as it goes.

With thanks to Aaron Kim, Mathias Berg and Zaf Nasioutzik for their edits.

## Licence and citation

© 2026 Samuel Inman-Altass. All rights reserved: you may read and cite this work, but not copy, reuse or republish it without permission (see [`LICENSE`](LICENSE)). To cite it, use **Cite this repository** on this page.
