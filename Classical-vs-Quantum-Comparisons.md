# Classical vs Quantum Comparisons

A comparison should answer a precise question: are the numerical results correct, how expensive is a specified simulation, or does a trained model perform better on held-out data? These require different evidence. This page explains the repository's benchmark protocol; it does not publish a new benchmark run.

## Three types of report

| Report | Question | Read it as |
|---|---|---|
| Correctness / smoke | Do outputs agree with an independent reference within tolerance? | Numerical error and validation status; these suites intentionally contain no execution timing fields |
| Standard CPU performance | How long and how much memory does a specified simulator workload require on the measured host? | Repeated warmed execution times, separately sampled memory, hardware and configuration metadata |
| Optimization comparison | Did a specific implementation change affect matched workloads? | Before/after measurements under the same corrected protocol; it is not a general hardware or algorithm advantage claim |

The maintained [benchmark README](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/benchmarks/README.md) links the dated raw results and reports. Check their recorded source hashes and environment; historical 1.2-era reports are not measurements of every later 1.3 development addition.

## Reproduce the simulator comparison

From a checkout, with Python 3.11+ for the optional comparison tools (CI uses 3.12):

```bash
python -m pip install -e ".[benchmark-compare]"
python benchmarks/run.py --suite smoke
python benchmarks/run.py --suite correctness
python benchmarks/run.py --suite standard --threads 1 --warmup 3 --repeats 9 --output .release-artifacts/benchmarks-local
```

Comparison SDKs are optional development dependencies. The NexQus core does not execute through Qiskit or PennyLane. Requested missing dependencies or numerical mismatches fail the benchmark rather than silently disappearing from the report.

## What numerical agreement means

The suites cover defined gate specifications, bit ordering, precision and noise placements. Small cases use an independent full-matrix reference; larger cases name a simulator reference. Statevector comparisons align global phase. Density matrices, probabilities, normalization and applicable physical invariants are checked. Probability total variation is half the sum of absolute differences between corresponding probabilities.

Passing demonstrates agreement on tested cases and tolerances. It does not establish that all possible circuits are correct. A shared implementation agreeing with itself is weaker evidence than an independent construction.

## What “median ms” means

The median is the middle duration among repeated measurements, converted to milliseconds. Lower is faster only for the same workload, precision, output requirements and timing boundary. Read spread and raw repetitions too; a small difference may be ordinary timing variation.

The standard suite separates imports/construction/preparation from timed execution. Every engine receives equal warmups before repetitions. Warmups matter because lazy imports, allocation and first-use initialization can distort a one-shot timing. Numerical validation runs outside timing. Execution includes materializing the full state and probabilities on CPU as defined by the protocol. Memory is sampled separately so its observer does not distort runtime timing. Read the protocol for exact RSS definitions and scope.

Keep slower NexQus workloads visible. Do not compare one SDK's first execution with another SDK's already prepared execution, or mix hardware, threads or precision without explicitly changing the question.

## CPU and GPU comparisons

Record the CPU, GPU, driver, Torch/CUDA versions, dtype, threads, batch size and transfer policy. GPU work is asynchronous; end-to-end timing needs synchronization. A GPU can be slower for small workloads or frequent host transfers. Compare warmed runs and also disclose startup cost where it matters to the application. CPU-only tests and skipped CUDA tests do not validate real GPU execution.

## Model quality comparisons

For QML or NLP, use the same train/validation/test split, training-only preprocessing and a documented tuning budget. Report held-out metrics, multiple seeds, model size and total training/inference cost. A matched-update comparison may still have different parameter budgets; disclose that difference. Keep baselines strong enough for the task.

For images, inspect quality and diversity rather than reading generator loss as an image-quality score. For H₂, compare energies at the same geometry/basis/electron sector. For NLP, high state overlap is not automatically semantic relevance. A state-inspection plot explains simulated quantities but is not an attribution method by itself.

## Quantum advantage: state the claim and setting

A better held-out score on one dataset is a measured advantage on that experiment if the comparison supports it; it is not automatically an asymptotic speedup or superiority across tasks. A classical simulator running a quantum circuit is still classical computation. For algorithmic comparisons, specify the input representation, oracle access, state preparation, output requirements, success probability and resource accounting.

In the maze projects, distinguish BFS route finding from walk exit detection, and include classical oracle compilation when applicable. In glued trees, distinguish the theoretical hidden-oracle problem from the explicit graph and symmetry-reduced simulation used by the lesson.

Use the narrower claim supported by the measurements. Link raw results and settings so someone else can reproduce it. Next: [Contributing](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Contributing).
