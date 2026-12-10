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

## Exploratory Ergo result

In one two-token Ergo context, changing the content of earlier expert outputs while holding their selection and weights fixed changed one membership decision at the next router. The change persisted when attention weights at the receiver were held fixed. In the follow-up on that same context, 75 of 256 tested substitutions caused the specific switch; all 75 included a change to the same earlier expert output. This is conditional causal evidence in one context. It is not a full-model run, a fresh replication, or evidence that this expert has a general role.

## What remains open

These internal experiments have not been independently replicated. They do not establish a complete learned algorithm, a general result for free-running generation, a speed advantage, or superiority to other interpretability methods. A next independent test should use fresh cases, check the frozen forecasts against native outputs, and retain failures alongside successes. Related public work includes [Anthropic's circuit-tracing methods](https://transformer-circuits.pub/2025/attribution-graphs/methods.html) and [OpenAI's interpretability report](https://openai.com/index/extracting-concepts-from-gpt-4/); neither is a head-to-head comparison or endorsement.

This release contains aggregate findings only. The implementation, exact test materials, internal evidence and runnable tools remain private.

[Selected results in JSON](2026-12-10-cross-model-results.json) · [Release provenance](../PROVENANCE.md) · [Research overview](../README.md)
