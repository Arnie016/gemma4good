# Architecture (Draft v0)

## Design Goal

Deliver a source-aware, trust-layered assistant workflow suitable for emergency and public-interest decision support.

## Core Layers

1. Input + context intake
2. Retrieval and grounding
3. Planning and recommendation generation
4. Trust presentation (official vs retrieved vs generated)
5. Export artifacts (runbook, action card, voice brief, flow)

## Trust Boundary Rule

Outputs must distinguish:

- **Official facts**: authoritative instructions or policy-like directives.
- **Retrieved guidance**: external/source-backed context with timing and origin.
- **Generated recommendations**: model-proposed actions with explicit uncertainty.

## Demo Principle

Every artifact shown in the demo should have a traceable path back to source context.
