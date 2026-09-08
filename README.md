# DIKWP COVARIA OS

Created by Yucong Duan (段玉聪).

协变语义角色、跨世界转运与理论证伪运行时  
Covariant Semantic Roles, Cross-World Transport and Theory Falsification Runtime

COVARIA develops DIKWP from a five-box classification into a falsifiable, frame-indexed semantic dynamics. It treats D/I/K/W/P as overlapping roles that an episode performs under an observer, context, purpose, time, modality, evidence policy and power position. It then asks whether role changes can be transported across worlds, whether the 25 ordered transformations are operationally distinguishable, whether Purpose survives ablation, and whether local role assignments admit a global section.

## Core change

```text
Fixed label: object x IS Knowledge

COVARIA: role(x | observer, context, purpose, time, modality, power)
          = [p(D), p(I), p(K), p(W), p(P)]
```

The role vector is not a truth score, causal score or ethical score. COVARIA keeps role, provenance, truth status, causal support, normative legitimacy, uncertainty and exteriority separate.

## Reference capabilities

- soft DIKWP role profiles on a five-role simplex;
- 5x5 row-stochastic transport kernels between semantic frames;
- held-out covariance certificates and transformation certificates;
- contextuality obstruction certificates when no global hard role exists;
- Purpose ablation against a neutral criterion model;
- path-order and loop-holonomy diagnostics;
- power-position sensitivity audits without causal overclaim;
- 25-transformation falsification programme;
- Mesh 5.8 provisional import that inherits no truth, role or action authority;
- local bilingual Studio and deterministic reference artifacts.

## Quick start

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -e .

covaria demo --output artifacts/demo
covaria verify --artifacts artifacts/demo
covaria conformance --artifacts artifacts/demo
covaria serve --artifacts artifacts/demo --port 8765
```

Open `http://127.0.0.1:8765`.

## Evidence boundary

The frozen reference run is an E2 author-computational synthetic mechanism test. It does not establish universal DIKWP ontology, real-world superiority, independent replication, artificial consciousness, or production authorization.

## Repository layout

```text
src/dikwp_covaria/   runtime
schemas/             protocol schemas
examples/            matching protocol examples
tests/               deterministic tests
studio/              local web interface
artifacts/demo/      frozen reference run
docs/                theory, experiments, claims and governance
```

Apache-2.0. See `LICENSE`, `NOTICE`, `docs/CLAIMS.md`, and `docs/SECURITY.md`.
