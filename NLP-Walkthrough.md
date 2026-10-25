# NLP Walkthrough

**Goal:** build sentence-feature and syntax-guided circuits, inspect them and understand what a sentence-pair score measures. Requires the **development checkout** with merged NLP helpers; the published 1.3.0 wheel does not include nexqus.nlp. See [Installation](https://github.com/Inn0m1n4te030/NexQus-SDK/wiki/Installation).

## Run the offline lesson

```bash
python -m pip install -e .
python examples/nlp_building_blocks.py
```

Open the generated sentence_pair.html and dependency.html in the printed output directory. The example uses supplied demonstration numbers, not embeddings inferred from words. No dataset, pretrained text model or parser model is downloaded.

## Encode fixed-width features

Save the following Python as nlp_demo.py:

```python
from nexqus import nlp

scaler = nlp.FeatureAngleScaler().fit([[0., 0.], [1., 1.]])
angles = scaler.transform([[0.2, 0.7], [0.3, 0.6]])
left = nlp.sentence_encoder(angles[0])
right = nlp.sentence_encoder(angles[1])
print('Self overlap:', nlp.pair_fidelity(left, left))
print('Pair overlap:', nlp.pair_fidelity(left, right))
```

Run python nlp_demo.py. Self overlap should be approximately one. Pair overlap is in [0,1]. Here the numbers are demonstration features; they have no demonstrated linguistic meaning.

In a real project, tokenization and embeddings/TF-IDF come from your classical NLP pipeline. Pooling is optional and loses token order. Fit dimensionality reduction and scaling on training data only. NexQus then converts the supplied angles to gates; it does not automatically turn arbitrary text into meaningful quantum states.

## What the pair circuit does

The helper prepares the left encoder and then applies the inverse of the right encoder. Its all-zero probability is squared state overlap. The helper uses no SWAP-test ancilla. Both encoders must have equal width and static unitary operations.

Distinct sentence inputs need distinct symbolic parameter names or separate bindings. A shared trailing unitary cancels from this overlap. Multiple feature-reuploading layers allow experiments with nontrivial trainable encoders, but do not guarantee semantic quality or useful gradients. For multi-qubit pairs, all-zero probability is not simply the expectation of Z on the first qubit.

## Convert supplied dependency heads

```python
parse = nlp.DependencyParse(['Alice', 'likes', 'Bob'], [1, 1, 1])
circuit = parse.circuit([0.2, 0.6, 0.4])
print(parse.annotations())
circuit.explain(title='Alice likes Bob').to_html(filename='sentence.html')
```

The root likes heads itself. The circuit assigns one wire per token and applies directed head-to-child CX edges after feature encoding. Open sentence.html to inspect computed states; the annotations identify which word belongs to each wire. These are syntax-guided design choices, not grammatical meanings automatically assigned to quantum gates.

## Use an existing parser

Optionally install python -m pip install -e ".[nlp-parser]". Your project installs its own language model and produces a parsed single-sentence Doc or Span. Pass that object to nlp.DependencyParse.from_spacy(sentence), then supply one angle per retained token. The adapter remaps document indices to local wire indices; it rejects missing annotations, cycles, multiple roots and heads outside the supplied sentence. Filtering punctuation requires consistent dependency remapping.

## Try an experiment

Compare encodings of feature vectors while changing one feature. Inspect how angle scaling and periodicity affect overlap. Separately change a dependency edge while preserving a valid rooted tree and inspect the circuit. Neither experiment measures NLP accuracy. Sentiment, phishing detection and retrieval still need datasets, classical baselines, a training objective and held-out task metrics. See [NLP API guide](https://github.com/Inn0m1n4te030/NexQus-SDK/blob/main/docs/NLP.md).
