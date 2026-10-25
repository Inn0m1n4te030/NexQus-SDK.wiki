# QML Walkthrough

**Goal:** follow a numerical input through a trainable circuit and compare predictions with classical models. Use a source checkout; the core learning APIs are in 1.3.0. This lesson runs locally and does not submit QPU jobs. See [Installation](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Installation).

## Run the comparison

From the repository root in your environment:

```bash
python -m pip install -e ".[tutorial]"
python examples/compare_sine.py --output-dir results/sine
```

Open the files saved under results/sine and read the printed model results. This example compares a one-qubit model with a classical sinusoid and a small tanh neural network. The evaluation inputs are distinct from the training inputs.

## Follow the computation

1. A numerical input x enters a rotation angle weight*x + bias.
2. RY prepares the qubit from zero using that angle.
3. The Z expectation produces the prediction. For this circuit it is cos(weight*x + bias).
4. The mean squared error compares predictions with sin(x) targets.
5. Gradients and Adam update weight and bias; the circuit is evaluated again.

The classical sinusoid can express this same function. This makes it an important baseline: a good sine fit alone does not establish computational benefit from quantum execution. The neural network has a different parameter budget, which the comparison should disclose rather than treat as identical.

## Inspect the circuit internally

```bash
python examples/explain_circuits.py
```

Open the printed QNN report. It is a separate trained cos(x) demonstration, not the same model or training run as compare_sine.py. Select encoding, trainable and entangling blocks; inspect probabilities, phases and the readout. Parameter highlighting shows occurrence, not importance. A larger gradient describes local sensitivity of the selected objective; it is not automatically word/feature attribution.

## What to record

Compare held-out MSE, predictions, model sizes and the stated timing scope. Inspect repeated seeds and training stability before generalizing. Separate classical preprocessing and circuit simulation time if reporting either individually. See [Classical vs Quantum Comparisons](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Classical-vs-Quantum-Comparisons).

## Try an experiment

Keep the dataset, split, epochs and learning rate fixed. Change one circuit setting or initialization at a time and retain the classical results. For generated compare_sine.py changes, edit scripts/build_notebooks.py and regenerate so the script and lesson 04 stay synchronized. Do not edit only the generated script and silently leave the notebook different.

Next, try python examples/train_classifier.py and inspect the tiny toy classification setup before using your own dataset. Feature preprocessing and labels remain project responsibilities. See [QML templates](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/QML_TEMPLATES.md).
