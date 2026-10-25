# Chemistry Walkthrough

**Goal:** see a molecule, then connect a bounded H₂ calculation to its geometry and energy. A molecular structure view and an electronic-structure calculation are different outputs. These examples run locally; they do not submit QPU jobs.

## Start with the Windows-compatible viewer

From the source checkout:

```bash
python -m pip install -e .
python examples/molecular_viewer.py
```

Open .release-artifacts/molecules/gallery.html and h2_vqe.html, or the absolute paths printed by the program. This example needs no PySCF installation and uses a fixed, PySCF-derived H₂ Hamiltonian for the energy lesson. The gallery also includes methane, water, ethene and benzene structures.

## Inspect geometry

Rotate the molecule and select atoms to inspect available distances and angles. Export the geometry where useful. Geometry depicts atom positions and bonds; it does not mean the gallery has calculated the electronic ground state of every displayed molecule. In particular, displaying benzene does not constitute a benzene VQE calculation.

## Read the H₂ energy results

The fixed lesson uses a 0.735 Å H–H distance, STO-3G basis, two electrons and four spin-orbital qubits. Total energies include nuclear repulsion.

- Hartree–Fock is the classical mean-field reference.
- The exact/FCI reference is the exact answer within the specified finite basis and electron sector.
- VQE changes circuit parameters to minimize the Hamiltonian expectation.

The energy is assembled from weighted Pauli expectations. A close VQE/FCI match shows that this ansatz and optimization reproduce the selected finite model to the measured tolerance. It is not an exact solution of unrestricted real-world chemistry.

## Regenerate a bond-length curve

For Linux/macOS/WSL, install the optional integral driver and plotting dependencies:

```bash
python -m pip install -e ".[chemistry,tutorial]"
python examples/h2_vqe.py
```

Follow the printed output paths. Compare HF, FCI and NexQus VQE at each bond length with the same basis, electron sector and energy convention. Read the saved term contributions and circuit explanation. Integrals, mapping and some classical-reference stages remain on CPU even when a quantum simulation stage uses CUDA.

## Try an experiment

Use the viewer to inspect how H₂ geometry relates to its bond-length energy curve. If changing calculation settings in source, regenerate integrals and references consistently. Do not compare energies from different geometries or bases as though they were the same problem. Prefix circuit states need not stay in the intended electron sector, so intermediate gate snapshots are not automatically physical VQE optimization iterates.

Drug-discovery workflows require additional chemistry models, validation and task-specific evidence beyond this lesson. See [Chemistry APIs](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QGAN_CHEMISTRY.md), [Molecular visualization](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/MOLECULES.md), and [Troubleshooting](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Troubleshooting).
