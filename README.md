# ALYCON

Independent research in mechanistic interpretability, causal computation, and information dynamics.

## Research mission

ALYCON investigates how trained neural networks construct, exchange, select, and transform information to produce behavior. The long-term objective is to recover inspectable computational explanations that predict the consequences of interventions and generalize across model architectures and learned capabilities.

The program is experimental research, not a released interpretability product.

## Research update — December 9, 2026

The current program spans controlled custom-trained networks, pretrained dense transformers, and exploratory mixture-of-experts investigations. Model families studied include SmolLM2, GPT-2, Pythia, and Qwen, at different experimental stages.

Research has progressed from isolated intervention prediction toward connected reconstruction of learned computations and the study of multi-token behavior.

### Selected internal experimental results

The following aggregate results summarize two distinct held-out evaluation panels on SmolLM2-135M-Instruct. The original model weights were not updated. Forecasts were recorded before their corresponding native reference interventions were evaluated.

| Evaluation | Scope | Selected result |
| --- | --- | --- |
| Internal causal-response prediction | 24 constructed contexts; 48 lexical interventions | 99.47% reduction in pooled squared prediction error relative to a no-change baseline |
| Connected isolated output-effect prediction | 24 additional constructed contexts; 56 lexical interventions | 99.81% reduction in pooled squared prediction error relative to a no-change baseline |
| Dominant-source identification | Second evaluation; 24 contexts | Agreement with the model's strongest tested source in 24/24 contexts |

For the second evaluation, a stronger comparison method achieved 94.66% error reduction against the same no-change baseline. The connected candidate reduced that comparator's remaining pooled squared error by 96.48%, with improvement across all eight evaluated lexical families.

These are **conditional internal research results**, not general model accuracy or a percentage of an entire network that has been explained. The source-identification metric predicts the model's behavior, including errors; the model's base grammatical competence on the second panel was 18/24. The evaluated implementations retain substantial use of the original model's learned weights and computations. They do not establish a computational speed advantage.

Additional investigations cover larger pretrained models, nonlinear interactions, multi-token generation, and expert routing. Those results remain under technical and disclosure review.

## Scientific standards

ALYCON's evaluation approach emphasizes:

- Prospective forecasts, with recorded prediction and reference stages.
- Held-out evaluation panels, causal interventions, matched controls, and stronger comparators where appropriate.
- Explicit distinctions between numerical reconstruction, causal evidence, behavioral prediction, and learned-algorithm recovery.
- Preservation of failed hypotheses, negative results, and model-specific limitations.
- Versioned research artifacts and numerical verification.

Current results are internally evaluated and have not undergone independent external replication or peer review. Comprehensive comparisons against leading published methods and a formal novelty assessment remain outstanding. Internal prediction seals are not equivalent to independent preregistration.

The research recognizes substantial overlap with established work in mechanistic interpretability and mathematical analysis of neural networks. No claim of complete model interpretability, universal generalization, or independently established methodological novelty is made.

## Earlier research: information dynamics

ALYCON originated as a deterministic information-theoretic framework for investigating structural changes in complex systems. The original elliptic curve validation materials remain available in this repository.

- [Historical January 2026 README](https://github.com/MCastens/ALYCON/blob/86c6bf1899a8b923547d6ffe5e391716369007c4/README.md)
- [Historical validation summary](ALYCON_VALIDATION_SUMMARY.md)
- [Dataset integrity documentation](DATASET_INTEGRITY.md)
- [Historical curve list](CURVE_LIST_975.txt)

These earlier studies are distinct from the current mechanistic interpretability research and are not validation of neural network capabilities.

## Publication and access

This repository is the public-facing research record. New documentation is released selectively after technical and disclosure review. The current research engine, unpublished computational methods, detailed protocols, raw evaluation artifacts, and development materials are not distributed as part of this research update.

The existing [license](LICENSE) applies to materials within its stated scope. No additional license to the private framework is granted by this overview.

Research collaboration and independent evaluation inquiries are welcome. Any confidential technical evaluation would be subject to separately agreed access and confidentiality arrangements. This overview does not establish patent status or legal protection for any particular technique.

## Contact

Maintained by Michael Castens.

For non-confidential research discussion, collaboration, or evaluation inquiries, open an issue in this repository. Please do not post confidential technical material or private information in public issues.

*Research overview updated December 9, 2026.*
