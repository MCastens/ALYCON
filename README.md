# ALYCON

**Independent AI research | Mechanistic interpretability and causal computation**

ALYCON investigates the computations that give rise to learned neural network behavior. Our research objective is to develop predictive, causally testable explanations of those computations across architectures and capabilities.

## Research areas

| Area | Research question |
| --- | --- |
| Mechanistic interpretability | How do learned internal computations produce model behavior? |
| Causal prediction | Can an explanation predict the effect of an intervention before it is measured? |
| Compositional computation | How do interacting mechanisms combine to produce a behavioral decision? |
| Generalization | Which findings transfer across architectures, scales and tasks? |

The program studies controlled custom-trained networks, pretrained dense transformers and exploratory mixture-of-experts systems. Current work includes SmolLM2, GPT-2, Pythia and Qwen model families at different experimental stages.

## Research

**[What transferred to GPT-2 Large and Pythia-1B](research/2026-12-10-cross-model-evidence.md)**  
December 10, 2026 (UTC) · Internal research update

A held-out comparison on two pretrained architectures, with a retrospective baseline comparison, a failed gate, and a separately scoped exploratory Ergo result.

**[Predictive causal reconstruction in pretrained transformers](research/2026-12-09-causal-reconstruction.md)**  
December 9, 2026 · Internal research update

Two held-out evaluations of SmolLM2-135M-Instruct examine internal causal responses and isolated output effects. The results, comparison baselines and limitations are documented in the research note.

## Historical scope

Earlier repository snapshots report an elliptic-curve classification exercise that recovered the [known association between complex multiplication and the frequency of zero Frobenius traces](https://arxiv.org/abs/math/0409501). Treat that result as a known-answer check, not evidence of a new mathematical result or of general performance on AI systems. The current language-model experiments are a separate body of evidence. Historical wording is preserved in Git history and should not be read as a current claim about patent status.

## Research standards

Our evaluation approach emphasizes prospective predictions, held-out tests, causal controls, numerical verification, and preservation of negative results. See [Research and evaluation standards](RESEARCH_STANDARDS.md).

## Publication record

- Machine-readable selected results: [SmolLM2](research/2026-12-09-results.json) and [cross-model evaluation](research/2026-12-10-cross-model-results.json)
- [Public release provenance and verification](PROVENANCE.md)
- [SHA-256 checksums](SHA256SUMS)
- [Citation metadata](CITATION.cff)

## Access and collaboration

ALYCON is an independent research program, not a released software product. This repository contains selected public research documentation. The private implementation, unpublished methods and underlying evaluation artifacts are not distributed.

Maintained by Michael Castens. For non-confidential collaboration or independent evaluation inquiries, open a GitHub issue. Please do not post confidential material in public issues.

*Last updated December 10, 2026 (UTC).*
