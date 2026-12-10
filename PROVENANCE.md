# Public release provenance

Research update: December 9, 2026. The original public research note is anchored to [commit ec8eaf8](https://github.com/MCastens/ALYCON/commit/ec8eaf80595c23a3bfd1dbc3e074b43e4af47977).

The [December 10 cross-model update](research/2026-12-10-cross-model-evidence.md) adds a separate aggregate evaluation. The original cross-model release is anchored to [commit 146e1c6](https://github.com/MCastens/ALYCON/commit/146e1c6efb7db73ea2c134b8478f0d930d6abc62). The retrospective baseline comparisons use the same saved forecasts and native targets; they were not part of the original preregistered comparisons. The public documentation snapshot preceding that release is [commit 8ca8d55](https://github.com/MCastens/ALYCON/commit/8ca8d552734a1ab84530558fcbd357579b8ecb78).

## Integrity verification

The SHA256SUMS file contains SHA-256 digests of the public research documents and metadata listed in it. From the root of an exact checkout, run:

```sh
sha256sum -c SHA256SUMS
```

Use the Git commit ID to identify the precise revision. The manifest does not hash itself and applies only to the files listed in this snapshot, not to material in earlier commits. Hashes verify byte integrity relative to this manifest; they are not digital signatures, trusted timestamps, evidence of originality, or scientific validation.

The machine-readable results are aggregate summaries of the linked research notes, not raw data. Internal forecast seals, source code, checkpoint-specific protocols and numerical arrays are not included. The public results cannot be independently reproduced from this release alone. No external replication or peer review is claimed.

See [research standards](RESEARCH_STANDARDS.md) for reporting policy.
