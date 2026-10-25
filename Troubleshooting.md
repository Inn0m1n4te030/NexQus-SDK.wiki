# Troubleshooting

Start by collecting the actual interpreter and imported package path:

```bash
python -c "import sys,nexqus; print(sys.executable); print(nexqus.__version__); print(nexqus.__file__)"
python -m pip show nexqus-sdk
```

## Missing imports after installing or updating

An ImportError can mean you are importing an older wheel, using a different Python environment, or requesting an API not yet released to PyPI. Passing tests in a checkout does not update an existing installation elsewhere.

For current merged NLP helpers or circuit-intervention reports, use the development checkout:

```bash
git pull --ff-only origin main
python -m pip install -e .
python -c "from nexqus import nlp; print(nlp.__file__)"
```

Run these from the repository root and your intended environment. If local changes prevent pulling, preserve those changes first. The checkout may still report 1.3.0 before the next version bump, so inspect the path/API as well. Restart Python/Jupyter after upgrading. Do not name your own script nexqus.py or create a local nexqus folder that shadows the package.

## A notebook imports the wrong package

In a notebook cell:

```python
import sys, nexqus
print(sys.executable)
print(nexqus.__file__)
```

Install into that interpreter/environment, register its kernel using the [Installation](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Installation) instructions, select Python (NexQus), and restart the kernel. A terminal's Python and a notebook kernel can be different environments.

## CUDA is unavailable

```bash
python -c "import torch; print(torch.__version__); print(torch.version.cuda); print(torch.cuda.is_available())"
```

A CPU-only Torch wheel does not enable CUDA. Use the official PyTorch installation selector linked from [Installation](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Installation), then check your NVIDIA driver and compatible hardware. For explicit GPU execution use Simulator.for_device('cuda:0'). If no compatible GPU is available, use CPU. Skipped GPU tests are not evidence of successful GPU execution.

## PySCF fails to build on native Windows

New chemistry integral generation uses optional PySCF; use Linux, macOS or WSL with the chemistry extra. The fixed H₂ lesson and molecular structure viewer work without PySCF. Avoid installing the chemistry extra merely to use QGANs or NLP. See the [chemistry guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QGAN_CHEMISTRY.md).

## Maze options are unrecognized

The editable Grover project and the quantum-walk comparison use different scripts. Custom text mazes, --steps and --open belong to quantum_maze_walk.py:

```powershell
python .\examples\quantum_maze_walk.py --maze .\examples\my_maze.txt --steps 128 --open
```

Each equal-width row uses . for open cells, # for walls, exactly one S and one G. Move G to change the exit and replace its old cell with a dot. Current walk limits are 2–8 rows/columns and 1–128 steps. A report may reach its step limit without detecting the exit; this is not necessarily a software error.

## HTML reports or examples cannot be found

Run example commands from the repository root. Read the printed absolute output path; generated reports normally go under .release-artifacts. Open the generated HTML file, not the Python script, in a browser. Check the relevant guide for required extras. Exported explainability reports need JavaScript enabled, but no network assets.

## Image GAN training does not produce recognizable pets

A training script completing and a loss decreasing do not establish image quality. Inspect saved samples and dataset loading, train/validation separation, image resolution, model capacity, diversity and nearest-reference diagnostics. Follow the [image guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/IMAGE_GANS.md). The SDK does not include a pretrained pet-image generator.

## Report a reproducible issue

Use [Issues](https://github.com/Inn0m1n4te030/NexQus-SDK/issues) and include the command, complete traceback, minimal code or maze, OS, Python/SDK/dependency versions, source commit if applicable, and device. Remove credentials and private data. Explain expected and actual behavior. A small reproducible example is more useful than only a screenshot.
