# OpenCompliance Foundation

OpenCompliance is building an open proof layer for compliance.

The goal is not to pretend every standard can be reduced to a theorem. The goal
is to make the boundary explicit between:

- what can be proved from system state,
- what depends on signed attestation,
- and what still requires human judgment.

Canonical public site:

- https://opencompliancefoundation.com/

Start here:

- `site`: public docs and project overview
- `specs`: artifact contracts, mapping method, control boundaries, review pilots
- `examples`: synthetic ExampleCo bundles and OSCAL-shaped public corridors
- `conformance`: validators and test vectors for public artifacts
- `evidence-schema`: typed evidence claim schemas
- `lean4-controls`: the current public Lean 4 proof corridor
- `governance`: charter, governance, conflicts, and sponsor rules

Core repositories:

- [`site`](https://github.com/opencompliance-foundation/site)
- [`specs`](https://github.com/opencompliance-foundation/specs)
- [`examples`](https://github.com/opencompliance-foundation/examples)
- [`conformance`](https://github.com/opencompliance-foundation/conformance)
- [`evidence-schema`](https://github.com/opencompliance-foundation/evidence-schema)
- [`lean4-controls`](https://github.com/opencompliance-foundation/lean4-controls)
- [`governance`](https://github.com/opencompliance-foundation/governance)

Read order:

1. Start with the public site and the repositories page.
2. Read `specs` for the normative public definitions.
3. Read `examples` and `conformance` together.
4. Read `evidence-schema` and `lean4-controls` for the current typed proof surface.

Design commitments:

- public artifacts should be replayable
- proof boundaries should stay explicit
- mappings should distinguish reviewed anchors from candidates and blockers
- sponsors do not buy semantics

Repository directory:

- https://opencompliancefoundation.com/repositories.html
