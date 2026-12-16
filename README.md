# What the Chain Sees — an honest privacy map for AnomaPay

A non-code, LLM-assisted education entry for the **AnomaPay track** of the
BNB Chain Privacy Hackathon ("Use AnomaPay to make onchain privacy easier
to use or understand. Technical builds, LLM-assisted projects and non-code
entries are welcome.").

## What it is

A single-page static website (`site/index.html`, self-contained, no
external dependencies) that shows, step by step, who can see what when you
use AnomaPay:

- **Deposit (shielding)** — deposit address and Permit2 forwarder
  interactions are visible on-chain.
- **Shielded transfer** — sender, recipient, and amount are hidden from
  public observers; the counterparty sees the payment they receive; the
  Proving/Transaction Service sees witness metadata during processing but
  cannot steal funds.
- **Withdraw (unshielding)** — withdrawal address is visible on-chain.

Plus: how the intent → Transaction Service → Proving Service → Protocol
Adapter flow works, how behavior at the public edges can re-link a
shielded payment (identical amounts, timing, address reuse), a practical
user checklist, and a chapter on private payments for AI agents with
guardrails (confirm before signing, simulation, spend caps, fail-closed,
selective audit trail).

## Why

Privacy education is an official idea for this track. Most explainers
only praise the product; this one leads with the limits AnomaPay's own
documentation states, because users who understand the edges use the tool
correctly. Every factual claim about AnomaPay traces to the official
docs, linked inline on the page:

- https://docs.anoma.net/anoma-pay-introduction
- https://docs.anoma.net/anoma-pay-privacy-guarantees
- https://docs.anoma.net/anoma-pay-architecture

(AnomaPay docs last updated 2 April 2026; accessed December 2026.)

## Disclosure

Built with LLM assistance, as explicitly welcomed by the track brief.
Human-directed: concept, structure, claim verification against the
official documentation, and final review. No earnings claims, no
financial advice, not an audit of AnomaPay.

## Run it

Open `site/index.html` in any browser, or serve the folder with any
static host. No build step, no dependencies.
