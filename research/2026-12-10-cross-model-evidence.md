# What transferred to GPT-2 Large and Pythia-1B

December 10, 2026 (UTC) · ALYCON Research · Internal results

## Question

Can a revised method predict how two input edits together change a pretrained model's output, on new text and across different architectures? An exploratory mixture-of-experts test separately asks whether changing what an earlier expert passes forward can change a later routing decision.

## Evaluation at a glance

```text
Held-out input pairs
  |-- Freeze forecasts from the prior and updated methods
  |-- Measure the original model's response separately
  '-- Score both forecasts against that same reference
```

The dense-model evaluation used 16 shared source-derived passages, two aligned lexical edits per passage, and two fixed continuation positions. Both methods used the same downstream reader. Forecasts were fixed before scoring against the edited model, and did not use its edited internal states. Here, *combined effect* is the output change from applying both edits. *Interaction* is the part of the combined effect not accounted for by adding the two single-edit effects. The metric is reduction in pooled squared prediction error over centered output scores, compared with the prior ALYCON method. The two values in each cell are the two evaluated continuation positions.

## Dense-model results

| Checkpoint | Combined-effect error reduction | Interaction error reduction | Observed next-token switches recovered |
| --- | ---: | ---: | ---: |
| GPT-2 Large | 44.94% / 58.34% | 28.80% / 46.82% | 5/6 prior; 6/6 updated |
| Pythia-1B | 43.51% / 38.05% | 27.47% / 38.63% | 2/3 prior; 3/3 updated |

The updated method improved error on 15 or 16 of 16 passages in each model/metric/readout comparison. Each pooled improvement remained positive when any one passage was removed.

**Failed comparison:** A restricted variant fell short on one Pythia-1B interaction readout. Its pooled improvement there was 4.34%, below the prespecified 10% threshold, and was not robust to removing one passage. In a separate direction-matched control for the restricted variant, the correctly directed change beat the equal-magnitude incorrect direction. This control did not test all parts of the broader update together.

The nine observed switches are a small secondary result at fixed continuation positions, not an open-ended generation benchmark. A separate two-case follow-up used already studied cases; it is not fresh validation. Read the percentages as changes in prediction error, not as model accuracy or the share of a model explained.

## December 10 clarification: baseline comparisons on the same cases

We tested additional comparators after the original results were known. They use the same 16 passages, two readouts, output targets and native reference. For the **same-reader** comparisons, we added the internal changes from the two single edits and passed that combined state through the **same nonlinear downstream reader** as ALYCON. One comparator uses predicted single-edit states. The other is given the model's measured single-edit states, which gives it more information than the joint ALYCON forecast. Neither comparator is given the jointly edited state.

Values are the updated ALYCON method's reduction in pooled squared error against each comparator. Each cell gives the two readouts.

| Comparator | GPT-2 Large: combined | GPT-2 Large: interaction | Pythia-1B: combined | Pythia-1B: interaction |
| --- | ---: | ---: | ---: | ---: |
| Add two predicted internal changes, same live reader | 70.46% / 78.76% | 91.36% / 96.84% | 63.45% / 68.88% | 88.42% / 94.17% |
| Add two measured single-edit internal changes, same live reader (extra information) | 53.44% / 74.07% | 91.15% / 96.83% | 44.50% / 55.22% | 88.49% / 94.11% |
| Add two predicted output effects | 74.66% / 80.61% | 93.07% / 97.15% | 70.08% / 70.34% | 91.29% / 94.66% |
| Add two measured single-edit output effects (extra information) | 63.56% / 76.69% | 93.07% / 97.15% | 57.97% / 59.42% | 91.29% / 94.66% |
| Predict no change or interaction | 98.11% / 98.71% | 93.07% / 97.15% | 97.51% / 97.44% | 91.29% / 94.66% |
| First-order embedding derivative | 97.59% / 98.48% | 93.07% / 97.15% | 97.50% / 97.37% | 91.29% / 94.66% |
| Local second-order embedding approximation | 97.76% / 98.59% | 93.19% / 97.03% | 98.74% / 98.68% | 98.31% / 98.63% |

The same-reader additive baselines can produce interactions on their own. ALYCON nonetheless improved interaction error on all 16 passages in each model and readout against both. For the **combined effect**, it won on 12–15 of 16 passages against the predicted-state control, but only 4–6 of 16 against the measured-state control despite improving pooled error. The measured-state baseline was closer on most individual passages for this endpoint. The pooled improvement survived dropping any one passage.

The embedding comparisons use local derivatives at or near the original input and are not replications of published second-order attribution-patching methods. They do not establish superiority at matched runtime. Absolute errors and per-readout passage-win counts are in the linked JSON. These retrospective comparisons are not independent replication or a new held-out panel.

## Exploratory Ergo result

In one two-token Ergo context, changing the content of earlier expert outputs while holding their selection and weights fixed changed one membership decision at the next router. The change persisted when attention weights at the receiver were held fixed. In the follow-up on that same context, the specific switch occurred in 75 of 128 substitutions that changed one particular earlier expert output and in 0 of 128 that left it unchanged. Changing only that expert output was sufficient to produce the switch. This is conditional causal evidence in one context. It is not a full-model run, a fresh replication, or evidence that this expert has a general role.

## What remains open

The prediction substitutes selected internal states; all layers of the original downstream reader still execute. The writer also uses original model computations. No complete model layer was removed from the evaluated pipeline, and no compute or latency advantage was measured.

These internal experiments have not been independently replicated. They do not establish a complete learned algorithm, a general result for free-running generation, a speed advantage, or superiority to other interpretability methods. A next independent test should use fresh cases, check the frozen forecasts against native outputs, and retain failures alongside successes. Related public work includes [Anthropic's circuit-tracing methods](https://transformer-circuits.pub/2025/attribution-graphs/methods.html) and [OpenAI's interpretability report](https://openai.com/index/extracting-concepts-from-gpt-4/); neither is a head-to-head comparison or endorsement.

This release contains aggregate findings only. The implementation, exact test materials, internal evidence and runnable tools remain private.

[Selected results in JSON](2026-12-10-cross-model-results.json) · [Release provenance](../PROVENANCE.md) · [Research overview](../README.md)
