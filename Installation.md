# Installation

**Choose one route in a fresh Python environment.** The stable route below installs 1.3.0. The development route includes newer merged additions such as NLP and circuit interventions. Use Python 3.10+; Python 3.12 is a practical starting environment for these instructions.

## 1. Create an environment

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

If your machine does not have Python 3.12, install it or choose another supported Python executable. If activation is unavailable, invoke .venv's Python directly rather than changing system security settings.

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

## 2A. Install the stable package

```bash
python -m pip install nexqus-sdk==1.3.0
```

The distribution is named **nexqus-sdk**; Python imports **nexqus**. This route is enough for [Your First Circuit](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Your-First-Circuit). Example scripts and notebooks are obtained from the source repository/archive, not installed as runtime modules by the wheel.

## 2B. Install the development checkout

Choose this route for current examples, circuit intervention controls and NLP. Git is required for these commands; alternatively download and extract the repository ZIP and open a terminal in its root.

```bash
git clone https://github.com/Inn0m1n4te030/NexQus-SDK.git
cd NexQus-SDK
python -m pip install -e .
git rev-parse HEAD
```

For an existing checkout, commit or stash your own work before updating it:

```bash
git pull --ff-only origin main
python -m pip install -e .
```

Main can contain additions not in the latest PyPI wheel, even before the source version number changes. Save the commit hash with your results.

## 3. Verify the interpreter

```bash
python -c "import sys,nexqus; print(sys.executable); print(nexqus.__version__); print(nexqus.__file__)"
```

For an editable install the imported path should point to your checkout's src/nexqus directory. See [Troubleshooting](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Troubleshooting) if it points to an older environment.

## Optional features

Run checkout commands from the repository root:

| Need | Command or guide |
|---|---|
| Tutorials and Jupyter | python -m pip install -e ".[tutorial]" |
| PNG/PDF drawing | python -m pip install -e ".[visualization]"; native platform libraries may also be required |
| Image GAN examples | python -m pip install -e ".[tutorial,image-gan]" |
| PySCF integral generation | python -m pip install -e ".[chemistry]" on Linux/macOS/WSL; fixed H₂ and molecular views do not require PySCF |
| spaCy adapter (development) | python -m pip install -e ".[nlp-parser]"; parser models are installed separately by your project |

For CUDA, install a CUDA-enabled PyTorch build using the [official selector](https://pytorch.org/get-started/locally/) appropriate to your OS, Python and GPU. A CPU-only Torch build cannot execute CUDA. Follow the [GPU guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/GPU.md); GPU use is optional and workload-specific hardware validation must be recorded.

## Jupyter

After installing the tutorial extra in your chosen environment:

```bash
python -m ipykernel install --user --name nexqus --display-name "Python (NexQus)"
jupyter lab notebooks
```

Select **Python (NexQus)** and restart the kernel after upgrades. Run pip commands in the terminal; use sys.executable inside the notebook to confirm its environment.

Next: [Your First Circuit](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Your-First-Circuit).