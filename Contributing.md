# Contributing

Thank you for helping improve NexQus. The repository's [CONTRIBUTING.md](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/CONTRIBUTING.md), [API policy](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/API_STABILITY.md) and [security policy](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/SECURITY.md) are the authoritative references. The project uses the MIT license; contributions follow the policy in CONTRIBUTING.md.

## Choose a contribution

Useful contributions include reproducible bug reports, numerical regression tests, clearer circuit explanations, bilingual teaching improvements, documentation fixes, and measured performance improvements. Keep a change focused enough to review. Discuss substantial API or dependency changes in an issue first.

## Set up a working branch

Fork the repository if you do not have write access. Clone your fork, or the main repository if you are a maintainer:

```bash
git clone https://github.com/Inn0m1n4te030/NexQus-SDK.git
cd NexQus-SDK
git switch -c fix/describe-your-change
python -m venv .venv
```

Activate the environment using [Installation](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Installation), then:

```bash
python -m pip install -e .
python scripts/check_release.py --public
```

Install only the optional extras needed by your work. CPU-only installations may skip optional Torch/CUDA tests; retain those skips in the report. If Torch CPU is installed, run python scripts/check_release.py --public --require-torch. For real GPU validation follow the [GPU guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/GPU.md); do not describe a skipped test as a passing device check.

## Test the actual behavior

Use a known analytic result or an independently constructed reference for evolution, tensor ordering, stochastic sampling, precision, memory guards or gradients. Record seeds, method, precision and batch size where relevant. Tests should catch a plausible bug, not merely repeat the implementation's own calculations.

For example, verify a controlled gate on an asymmetric input, a gradient against finite differences, or a parse adapter on invalid trees as well as a valid sentence. Performance work needs fair repeated measurements; noisy timing thresholds should not become CI correctness gates.

## Update documentation with the code

Update the API guide and changelog for observable behavior changes. Preserve clear English docstrings and Burmese teaching explanations. Keep detailed technical documentation in docs/ and link from this wiki. Mark source-only additions until they are included in a published release; the source version string alone can be insufficient before a release bump.

Generate notebooks from scripts/build_notebooks.py. Execute changed notebooks using a real Jupyter kernel before release and keep generated source notebooks free of saved execution outputs. See the [learning path](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/notebooks/README.md).

For NLP adapter work, install the optional nlp-parser extra and run:

```bash
python -m unittest discover -s tests -p test_nlp.py -v
python -m unittest discover -s tests/nlp -v
python examples/nlp_building_blocks.py
```

The parser integration tests use constructed spaCy Docs; no downloaded language model is required.

## Open a pull request

Describe the concrete problem, resulting behavior and validation. Include a minimal before/after example when useful. State which hardware was actually tested and disclose skipped optional coverage. Remove generated private reports, credentials and datasets from the proposed changes. Do not change release versions or publish a package merely to submit a feature.

Let the repository CI checks complete and address failures. A successful checkout test is not sufficient evidence of a working wheel: maintainers also validate installed distributions before release. See [RELEASING.md](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/RELEASING.md) for wheel/sdist builds, strict metadata checks and isolated installation tests.

## Report a bug or security concern

For ordinary bugs use [Issues](https://github.com/Inn0m1n4te030/NexQus-SDK/issues), following the reproducibility checklist in [Troubleshooting](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Troubleshooting). For a suspected security vulnerability, follow SECURITY.md rather than posting exploitable private details publicly.

## Help with the wiki

Keep examples small, copyable and version-labelled. Explain expected output, what a visualization measures and where its interpretation stops. Check links and rendered code blocks. Prefer linking to maintained repository guides over duplicating long option lists. When reporting results, include the protocol and evidence—including workloads where NexQus is slower.
