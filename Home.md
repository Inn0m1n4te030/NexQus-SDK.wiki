# Welcome to NexQus

NexQus is a Python SDK for building, simulating and inspecting quantum circuits. It uses its own circuit representation and simulation kernels, with NumPy on CPU and optional PyTorch CPU/NVIDIA CUDA execution. The core installation requires only NumPy.

Our focus is explainability: follow amplitudes, phases, interference and entanglement through a circuit, then connect measurements to model outputs.

## Start here

1. [Installation](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Installation): choose a released package or the development checkout.
2. [Your First Circuit](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Your-First-Circuit): prepare a Bell state, measure it and open an explanation.
3. [Troubleshooting](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Troubleshooting): fix environment, notebook, GPU and example-command problems.

## Learn, experiment and contribute

- [Understanding Quantum Circuits](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Understanding-Quantum-Circuits)
- [Learning and Applications](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Learning-and-Applications)
- [Classical vs Quantum Comparisons](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Classical-vs-Quantum-Comparisons)
- [Contributing](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Contributing)

## Practical walkthroughs

- [QML Walkthrough](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/QML-Walkthrough)
- [QGAN Walkthrough](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/QGAN-Walkthrough)
- [Chemistry Walkthrough](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Chemistry-Walkthrough)
- [NLP Walkthrough](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/NLP-Walkthrough)
- [Quantum Walk Walkthrough](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Quantum-Walk-Walkthrough)

## Choose the right version

As of 25 October 2026, the published stable package is **1.3.0**. The main branch also contains newer circuit-intervention comparisons and NLP helpers. Those additions require a development checkout and are not included in the published 1.3.0 wheel. Installing from main still reports 1.3.0 until a subsequent version bump; check the required API and imported package path as well as the version.

## Explore applications

| Topic | Guide | What you can explore |
|---|---|---|
| Circuit and QNN inspection | [Explainability](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/EXPLAINABILITY.md) | State traces, named blocks, before/after views and development intervention presets |
| Quantum machine learning | [QML templates](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QML_TEMPLATES.md) | Feature encoding, entanglers and reuploading |
| Generative models | [QGAN and chemistry](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QGAN_CHEMISTRY.md), [Image GANs](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/IMAGE_GANS.md) | Distribution learning and optional image experiments |
| Molecules | [Molecular viewer](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/MOLECULES.md) | Molecular structures and bounded H₂ energy calculations |
| Mazes and walks | [Quantum mazes](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QUANTUM_MAZE.md) | Grover, monitored walks, classical baselines and glued trees |
| NLP (development) | [NLP building blocks](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/NLP.md) | Supplied-feature encoders, sentence-pair overlap and dependency adapters |

These links follow main. For reproducible experiments record your commit, SDK and dependency versions, device, precision, seeds and dataset split. Examples demonstrate specified calculations; model quality and quantum advantage require their own measured comparisons. Statevector simulation memory grows exponentially with qubit count.

## Continue learning

Follow the [notebook learning path](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/notebooks/README.md), consult the [API reference](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/API.md), or report a reproducible problem in [Issues](https://github.com/Inn0m1n4te030/NexQus-SDK/issues). The detailed guides remain in the repository so they can be reviewed alongside code changes.