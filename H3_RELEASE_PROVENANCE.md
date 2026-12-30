# H3 v0.36 compatibility candidate

This repository is an independent, audited source snapshot, not the full upstream Git history. It preserves the upstream license and records exact source provenance.

- Public upstream source commit: `d1b0a62c886d3fdf2ae5524cef62cf4eab5baa1a` (original upstream tree `095303236b02dd61189dd3dfa41412f16a0e18da`).
- Reviewed candidate source tree: `53c6616ea74a191de7b8629fa818979dc9ecbc46`.
- Source archive SHA-256: `dfec71679f64bcbb96816fd3fffd1dada44b93b38b929e3c7c5d0f13ac17d10f`.
- Applied compatibility/experimental patch SHA-256: `c8a7b6bfb0333d1a262d6cdfc7626f5e9104cecfc4ec00eb69459389faddddea`.
- Public A5 base: `quay.io/atlas-ci/vllm-ascend:v0.36.0rc0-a5`; upstream vLLM Core 0.36.0 pin `770a0d5eab903ce8c34f7fd24334cb190dabae94`.

Only three version guards were extended to vLLM 0.36.0. The original public CATLASS gitlink is preserved as metadata at commit 41bf90da655bba3c66d0acd7e00abe33960ecfd6; its contents are not included or downloaded. Use a separately verified compatible runtime or authorized public submodule checkout for a full build.

H3-only runtime acceptance, on compatible x86_64 A5: four- and eight-card HCCL numeric checks, model load and loopback health checks passed in the combined candidate environment. This does not establish generation accuracy, customer requests, throughput, latency, all optimization flags, other architectures, optional non-H3 dependencies, or reproducibility from these source snapshots alone. No model weights, customer inputs, internal logs, credentials or full upstream history are included.
