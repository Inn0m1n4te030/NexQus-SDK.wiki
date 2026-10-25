# Quantum Walk Walkthrough

**Goal:** watch interference and exit detection in a maze, compare the monitored quantum walk with a matched classical walk, and keep BFS as a route-finding reference. Requires the source examples; core NumPy on CPU is sufficient.

## Run a larger preset

```bash
python examples/quantum_maze_walk.py --preset "Open 6 by 6" --steps 128 --open
```

The script prints cumulative exit-detection probabilities, BFS visits/path moves, timing scope and the report path. The browser report includes wave/port distributions and seeded run playback. The quantum wave describes amplitudes over possible positions/directions; it is not a single hidden path drawn through the maze.

## Supply your own maze

Save this as examples/my_maze.txt:

```text
S.......
.######.
.......G
.######.
........
.######.
........
........
```

From the repository root in Windows PowerShell:

```powershell
python .\examples\quantum_maze_walk.py --maze .\examples\my_maze.txt --steps 128 --open
```

For Linux/macOS use forward slashes. Rows must have equal width; . is open, # is a wall, S is the entrance and G is the exit. Keep exactly one S and one G. Move G and replace its previous cell with a dot to relocate the exit. Current limits are 2–8 rows/columns and 1–128 walk steps. The default 4×4 layout is a preset, not a fixed simulator grid size.

These flags belong to quantum_maze_walk.py. The separate quantum_maze.py launches the editable Grover maze project and accepts different options.

## Follow one step

The quantum walk mixes four direction ports with a coin operation, shifts amplitudes across open edges, and checks for arrival at the exit. Interference depends on relative phases. Exit detection removes detected probability from the continuing wave. The matched classical walk dephases the corresponding process so probabilities evolve without quantum interference.

The report's seeded quantum exit event is sampled from the cumulative detection distribution; it does not recover a shortest route. A classical sampled trajectory does have a sequence of visited cells. A step horizon can end without exit detection for either walk.

## Interpret the comparison

BFS returns a shortest route in a known grid. The walks detect arrival. BFS expanded nodes, path moves, walk steps, detection probability and simulation milliseconds are different quantities. Match the required output and success probability before claiming a speedup. For this explicit maze experiment, a BFS speedup has not been established.

## Try a controlled experiment

Keep layout, start and step horizon fixed, move only G, then regenerate the report. Compare exit-detection curves and inspect phase flow. Do not choose a favorable measurement time after seeing only the quantum curve and present it as an unbiased benchmark.

## Glued binary trees

```bash
python examples/glued_trees.py --open
```

This separate lesson explores continuous-time transport using column symmetry reduction, with small full-graph checks. It illustrates a setting related to a theoretical hidden-oracle separation; its known graph and classical reduced simulation are different access conditions. It is not a demonstration of exponential wall-clock advantage on your laptop.

Optional --device cuda:0 selects supported Torch/CUDA circuit execution; compatible hardware and CUDA-enabled Torch are required. Analysis/export stages can remain on CPU. See [maze guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QUANTUM_MAZE.md), [GPU guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/GPU.md) and [comparison guidance](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Classical-vs-Quantum-Comparisons).
