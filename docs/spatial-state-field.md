# Spatial State Field

## Purpose

The Spatial State Field (SSF) is a proposed shared state representation connecting information produced and consumed across the Spatial Intelligence Architecture.

## Conceptual notation

`S(t) = {E(t), P(t), R(t), C(t), U(t), O(t)}`

Where:

- `E(t)`: entities
- `P(t)`: properties
- `R(t)`: relationships
- `C(t)`: context and constraints
- `U(t)`: uncertainty
- `O(t)`: objectives

## Design questions

- What constitutes an entity and its identity?
- How are properties typed, measured, and updated?
- How are relationships represented and versioned?
- How are context and constraints scoped?
- How are uncertainty estimates attached and propagated?
- How are objectives represented without confusing goals with observations?

## Proposed requirements

The state model should define schemas, identity rules, provenance, timestamps, units, missing-value semantics, uncertainty representation, and validation rules.

## Status

Conceptual specification. A concrete schema and implementation require separate design and testing.
