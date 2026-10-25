# QGAN Walkthrough

**Goal:** understand a quantum generator trained with a classical discriminator, using discrete probabilities before attempting images. Use a source checkout with the tutorial extra. Core distribution QGAN APIs are in 1.3.0; no PySCF or GPU is required.

## Run the distribution comparison

```bash
python -m pip install -e ".[tutorial]"
python examples/qgan_distribution.py
```

Read the printed output and open the report path it produces. The example trains both a quantum generator and a classical categorical generator against a target distribution, over multiple seeds. It uses exact local probabilities rather than noisy samples from a QPU.

## Follow the training loop

1. Parameterized gates define a probability for each basis outcome.
2. A classical discriminator learns to distinguish the target distribution from the generator distribution.
3. The generator updates its circuit parameters to change its probabilities according to the adversarial objective.
4. The discriminator and generator repeat their updates.
5. Distribution diagnostics compare the final probabilities with the target.

A distribution QGAN generates outcomes over basis labels. Those labels are not automatically images, molecules or sentences. Their interpretation comes from the project encoding.

## Read the result

Inspect target and generated distributions, discrepancies and variability across seeds. A low adversarial loss is not by itself proof that the entire distribution is reproduced. Compare the categorical classical baseline, update rules and parameter budgets. This teaching comparison is not a cross-SDK simulator runtime benchmark.

## Try image generation separately

```bash
python -m pip install -e ".[tutorial,image-gan]"
python examples/image_gan.py --mode all --steps 20
```

This short run checks the workflow; it does not establish image quality. Inspect the generated samples and saved report. The image workflow includes quantum pixel patches, quantum features with a classical decoder, and a classical generator. Their architectures and costs differ.

For your own folders, follow the [image guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/IMAGE_GANS.md) before selecting image size, channels, architecture, update budget and checkpoint continuation. Do not assume changing the input folder is enough to obtain recognizable cats/dogs. No pretrained pet generator is bundled.

## A useful experiment

For discrete generation, change the target distribution while preserving the comparison settings and repeat seeds. For images, first verify real-data previews and labels. Then inspect generated diversity, repeated outputs and nearest-reference diagnostics alongside losses. Keep validation data separate. More training is a hypothesis to test, not a guaranteed quality fix.

For equations, APIs and import recovery see [QGAN and chemistry](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QGAN_CHEMISTRY.md). For fair comparisons see [Classical vs Quantum Comparisons](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Classical-vs-Quantum-Comparisons).
