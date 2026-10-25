# Learning and Applications

Use this page to choose a small experiment and understand what its output establishes. Detailed options remain in the linked repository guides. Commands below run from the **current main checkout** after [Installation](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Installation); use a separate environment for optional dependencies. The NLP and circuit-intervention additions are not in the published 1.3.0 wheel.

## 1. Begin with the notebooks

Install the tutorial extra, register the kernel and follow the [thirteen-lesson learning path](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/notebooks/README.md). Start with gates and measurements, then noise, gradients, protocols, inspection, QGANs, chemistry, molecular views and CPU/CUDA workflows. English explanations include Burmese summaries/comments. Restart the kernel after upgrades.

## 2. Quantum machine learning

**Build:** a small model whose circuit parameters are learned from numerical inputs.

```bash
python -m pip install -e ".[tutorial]"
python examples/compare_sine.py
python examples/train_classifier.py
```

Inspect the printed results and output paths. The sine example compares quantum and classical predictions; inspect held-out errors as well as training loss. Read the encoding, entangling and readout blocks to understand how an input produces a prediction. Small synthetic examples establish that a specified pipeline runs and learns on that data; they do not by themselves establish general quantum advantage.

**Try:** change circuit depth, encoding or a seed while preserving the data split and baseline protocol. See [QML templates](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QML_TEMPLATES.md) and [Classical vs Quantum Comparisons](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Classical-vs-Quantum-Comparisons).

## 3. Generative distributions and image GANs

**Build:** a quantum generator trained against a classical discriminator, then inspect its output distribution.

```bash
python examples/qgan_distribution.py
```

Inspect generated probabilities, target agreement and parameter sensitivity. For optional image experiments:

```bash
python -m pip install -e ".[tutorial,image-gan]"
python examples/image_gan.py --mode all --steps 20
```

This is a short software smoke run, not enough evidence of image quality. Read the saved report and generated samples. Training on your own data requires the folder layout and settings in the [image guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/IMAGE_GANS.md). Recognizable pet generation remains unvalidated; there is no bundled pretrained cat/dog generator. Generator loss alone does not measure visual quality.

## 4. Molecules and bounded chemistry

**See:** rotatable molecular structures and H₂ geometry with energy information.

```bash
python -m pip install -e ".[tutorial]"
python examples/molecular_viewer.py
```

Open the printed gallery/report path. Geometry examples include H₂, methane, water, ethene and benzene. Displaying a molecule does not mean its electronic structure has been simulated.

For a regenerated H₂ energy curve using PySCF, use Linux/macOS/WSL:

```bash
python -m pip install -e ".[tutorial,chemistry]"
python examples/h2_vqe.py
```

Compare VQE with Hartree–Fock and FCI at the same geometry, basis and electron sector. A close VQE/FCI match is accuracy within that bounded model, not a complete drug-discovery result. See [chemistry](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QGAN_CHEMISTRY.md) and [molecular visualization](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/MOLECULES.md).

## 5. Mazes and quantum walks

**Explore:** interference, exit detection and classical baselines with an animated local report.

```bash
python examples/quantum_maze.py
python examples/quantum_maze_walk.py --preset "Open 6 by 6" --steps 128 --open
python examples/glued_trees.py --open
```

These are three different experiments: a bounded Grover plan search, a monitored coined walk, and continuous-time transport on glued trees using symmetry reduction. BFS produces a route; the walkers detect arrival. Compare like-for-like outcomes before comparing steps. The glued-tree theoretical oracle setting differs from a classical simulation with an explicitly known graph. See the [maze guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QUANTUM_MAZE.md) and [Troubleshooting](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Troubleshooting) for custom layouts and exit placement.

## 6. NLP building blocks — development checkout

**Build:** circuits from supplied sentence features or a dependency tree.

```bash
python examples/nlp_building_blocks.py
```

Open the printed sentence-pair and dependency HTML reports. Follow each word's assigned wire and the computed circuit state. The example uses supplied demonstration numbers, not a trained embedding model. Pair fidelity is state overlap; semantic similarity must be established through a trained representation and evaluation data.

Token pooling, angle scaling, reuploading encoders and a parsed spaCy Doc/Span adapter are available in nexqus.nlp. The adapter does not load a language model. Sentiment, phishing, retrieval datasets and task metrics remain project-level work. See [NLP](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/NLP.md).

## 7. Inspect a trained circuit

```bash
python examples/explain_circuits.py
```

Open the printed reports to inspect Bell entanglement, phase interference, a trained QNN and development circuit interventions. Block roles are author annotations, not automatic causal explanations.

## Record your experiment

Save the source commit, SDK and dependency versions, device/precision, random seed, complete settings, data split, output artifacts and comparison scope. CPU/CUDA support varies by stage; parsing, export and some chemistry stages remain on CPU. Consult [GPU workflows](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/GPU.md). These local examples do not submit paid QPU jobs.
