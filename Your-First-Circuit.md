# Your First Circuit

**Goal:** create an entangled Bell state, compare exact probabilities with sampled counts, draw the circuit and inspect its state changes. Requires NexQus 1.3.0 or the development checkout. CPU and core NumPy are sufficient.

## Build and simulate

Save as first_circuit.py, then run python first_circuit.py:

```python
import numpy as np
from nexqus import Circuit, Simulator

bell = Circuit(2).h(0).cx(0, 1)
result = Simulator().run(bell, shots=1000, seed=42)
print('Probabilities:', result.probabilities)
print('Counts:', result.counts)
np.testing.assert_allclose(result.probabilities, [0.5, 0, 0, 0.5], atol=1e-12)
assert set(result.counts) <= {'00', '11'}
assert sum(result.counts.values()) == 1000
print(bell.draw())
print('Depth:', bell.depth())
print('Gate counts:', bell.count_ops(gates_only=True))
```

Expected probabilities are [0.5, 0, 0, 0.5]. The counts contain only 00 and 11 and sum to 1000; individual counts fluctuate with sampling. The logical depth is 2, with one H and one CX.

NexQus uses **q0-first bit order**: q0 is the leftmost bit in a bitstring. Rotation angles are in radians.

## What happened?

1. Both qubits start in 00.
2. H on q0 creates equal amplitudes for 00 and 10.
3. CX flips q1 when q0 is one, producing equal amplitudes for 00 and 11.
4. Measurement samples one of those two outcomes. The pure joint state is entangled; each qubit's reduced state is mixed.

## Open a calculated explanation

Append this to the script:

```python
bell.explain(
    title='My first Bell state',
    blocks=[dict(name='Superposition', start=0, stop=1, role='encoding'),
            dict(name='Entangle', start=1, stop=2, role='entangling')],
).to_html(filename='bell_explanation.html')
```

Open bell_explanation.html in your browser. Step through H and CX and inspect probabilities, phases, reduced Bloch vectors, entropy and the selected observable. These are calculated local simulation states, not hidden states measured on a QPU. This explorer currently supports static pure-state circuits; noise and mid-circuit measurement require other simulation APIs.

The development checkout adds before/after tables and exported angle/gate-removal alternatives. Run python examples/explain_circuits.py and open .release-artifacts/explanations/laboratory.html. These newer controls are not in the published 1.3.0 wheel.

## Draw an ordinary circuit

```python
custom = Circuit(8).rx(0.5, 0).cx(0, 7)
print(custom.draw())
custom.draw(output='svg', filename='custom.svg')
```

Drawing does not run the simulator. PNG/PDF export requires the visualization extra; see the repository [inspection guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QML_TEMPLATES.md).

## Try these experiments

- Remove CX: q0 remains in superposition, but q1 stays zero and the state is separable.
- Replace H with RY(0.5): the probabilities become unequal.
- Increase shots: observe how counts approach the exact probabilities.
- Inspect a phase gate between mixing gates to see how phase affects later measurement outcomes.

Continue with the [notebook learning path](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/notebooks/README.md) or [Troubleshooting](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Troubleshooting).