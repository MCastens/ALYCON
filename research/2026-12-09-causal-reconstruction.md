# Predictive causal reconstruction in pretrained transformers

December 9, 2026 · ALYCON Research · Internal research update

## Overview

This study investigates whether internal causal responses and isolated output effects in a pretrained transformer can be predicted before the reference interventions are executed. It reports two separate held-out panels using SmolLM2-135M-Instruct with unchanged model weights.

## Results

| Evaluation | Held-out scope | Result |
| --- | --- | --- |
| Internal causal response | 24 constructed contexts; 48 lexical interventions | 99.47% reduction in pooled squared prediction error versus a no-change baseline |
| Connected isolated output effect | 24 additional constructed contexts; 56 lexical interventions | 96.48% reduction in remaining pooled squared prediction error versus the finite perturbation comparator with the original context held fixed |
| Dominant tested source | Second panel; 24 contexts | Agreement in 24/24 contexts |

On the second panel, the finite perturbation comparator reduced pooled squared error by 94.66% versus predicting no change. The ALYCON candidate reduced it by 99.81% versus no change and improved on the finite comparator in all eight lexical families. Both approaches predicted the direction of the isolated effect on 54 of 56 interventions; the improvement was in predicting its magnitude.

These are distinct measurements, not a pooled measure of model understanding. Forecasts were recorded before the corresponding native reference interventions were evaluated.

## Interpretation and limitations

The results support further investigation of connected causal reconstruction in this restricted setting. The dominant-source result concerns the strongest tested source in the model's own computation, not linguistic ground truth. Native base grammatical competence on the second panel was 18/24.

The evaluated implementations retain substantial use of the original model's learned weights and computations. Error reduction is not an accuracy score, a fraction of a model explained, or evidence of a speed advantage. These internal evaluations have not been independently replicated or peer reviewed. Comparisons with leading published methods and formal novelty assessment remain outstanding.

Work on larger pretrained models, multi-token behavior and mixture-of-experts routing continues. Detailed methods and additional results are not part of this release.

## Related research

This work sits within the established field of mechanistic interpretability. Relevant public research includes [Anthropic's work on tracing model computations](https://www.anthropic.com/research/tracing-thoughts-language-model) and [OpenAI's work on extracting concepts from GPT-4](https://openai.com/index/extracting-concepts-from-gpt-4/). These are background references, not direct benchmark comparisons or endorsements.

[Return to research overview](../README.md)
