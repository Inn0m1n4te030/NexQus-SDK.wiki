# Understanding Quantum Circuits

Start with [Your First Circuit](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Your-First-Circuit). This page explains what the explorer's numbers mean. The examples use NexQus 1.3.0 or the development checkout, run locally on CPU, and need only the core NumPy dependency.

## Amplitudes are not probabilities

A one-qubit pure state has complex amplitudes a and b for outcomes 0 and 1. Its measurement probabilities are |a|² and |b|², which sum to one. With n qubits there are 2ⁿ basis amplitudes. NexQus uses q0-first order: 10 means q0=1, q1=0.

The phase of a nonzero amplitude matters relative to other amplitudes. Multiplying every amplitude by the same phase does not change physical predictions. A zero amplitude has no defined phase.

## Watch interference happen

Save and run this Python example:

```python
from nexqus import Circuit, Simulator

plain = Circuit(1).h(0).h(0)
phase = Circuit(1).h(0).z(0).h(0)
print(Simulator().run(plain, shots=0).probabilities)
print(Simulator().run(phase, shots=0).probabilities)
phase.explain(title='A phase change becomes a probability change').to_html(
    filename='interference.html')
```

Expected final probabilities: approximately [1, 0] for plain and [0, 1] for phase. Numerical roundoff can leave tiny residuals. After the first H, both outcomes have probability one half. Z changes a relative sign without changing these probabilities. The final H mixes the amplitudes, turning their phase relationship into constructive/destructive interference. Open interference.html and inspect the intermediate phase and probability panels.

## Rotations and controls

RX, RY and RZ rotate around different Bloch axes, with angles in radians. The effect depends on the input state. CX flips its target when its control is one. A controlled gate can entangle qubits, but does not necessarily do so for every input. A circuit diagram records the operation sequence; it does not show measurement outcomes by itself.

## Joint states and individual qubits

For a pure global Bell state, either individual qubit has a mixed reduced state. Its Bloch vector is at the centre, purity is one half, and qubit-versus-rest entropy is one bit. The joint state still has a definite pure-state description.

A Bloch vector describes one reduced qubit, not the entire circuit state. In the pure-state explorer, reduced entropy measures that qubit's entanglement with the rest. This interpretation does not automatically extend to a noisy mixed global state. Z covariance shows correlation in a chosen basis; it is not an entanglement certificate.

## Read the calculated evidence

| Explorer field | Interpretation |
|---|---|
| Basis probabilities | Exact simulated measurement distribution at this stage |
| Amplitudes / relative phase | Magnitude and phase relationships behind that distribution |
| Probability total variation | Half the sum of absolute probability differences from the preceding stage |
| State fidelity to previous step | Squared state overlap; a global phase alone gives fidelity one |
| Observable expectation | Mean of the selected Pauli observable, not a single-shot outcome |
| Purity and entropy | Reduced single-qubit mixedness and, for a pure global state, qubit-versus-rest entanglement |

Snapshots expose the simulator's internal state; they are not hidden states directly observed on a QPU. Playback follows recorded operations, not hardware execution time.

## Development: compare a circuit edit

The main checkout adds before/after tables and independently computed angle/gate-removal alternatives. See [Installation](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Installation) before using this example:

```python
from nexqus import Circuit
Circuit(2).rx(0.5, 0).cx(0, 1).explain(
    interventions=[dict(operation=0, angle=0.0),
                   dict(operation=0, angle=1.5707963267948966),
                   dict(operation=1, skip=True)]
).to_html(filename='circuit_edits.html')
```

Operation indices are zero-based. Each option is one edit of the original circuit; options do not accumulate. Alternatives are recomputed in Python before export, so arbitrary new browser-side angles require regeneration. Gate removal retains an identity stage to preserve navigation indices. A change on this input does not establish general parameter importance or feature attribution.

## Limits and next experiments

The explanation engine currently supports bounded static pure-state circuits; noise and dynamic operations use separate APIs. Its default limits are ten qubits, 256 operations and a 32 MB report budget. Many alternatives can exceed the aggregate budget. State storage grows exponentially with qubit count.

Try replacing Z with RZ at several angles, or removing the Bell circuit's CX. Predict the result before running it. For full options, consult the [explainability guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/EXPLAINABILITY.md). Next: [Learning and Applications](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Learning-and-Applications).
