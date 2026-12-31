# Architecture proposal

Recorder → typed workflow IR → deterministic Playwright runner → verification → bounded repair proposal → approval → replay. Store redacted traces and versioned workflow revisions. Use TypeScript, a browser extension and a local-first web workspace as provisional stack.

## Design constraints

Deterministic execution first; model output is untrusted input. Validate schemas, enforce authorization outside the model, bound retries and persist audit events. Separate adapters from domain logic. Never log credentials or sensitive customer data. Start with local fixtures and a modular monolith; add distributed infrastructure only when justified.

## Delivery

Define versioned contracts, implement a vertical slice, test negative paths, then integrate real sandbox services. Record architecture decisions and dependency licenses before adoption.
