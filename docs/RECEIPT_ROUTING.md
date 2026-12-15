# Receipt Routing

The Receipt Router is intended to turn a content-bound security verdict into a
durable workflow branch. The routing behavior below is a design, not an
implementation in this repository.

| Verdict | Execution | Route |
| --- | --- | --- |
| Green | Allowed for the scanned digest | Admit |
| Yellow | Blocked | Quarantine and remediate |
| Orange | Blocked | Human-led escalation |
| Red | Blocked | Isolate and open an incident |
| Missing or unknown | Blocked | Fail closed |

## Yellow

Yellow stops installation and execution, preserves the artifact without running
it, opens remediation work linked to each finding, expands the relevant
specialist quorum, and requires a green receipt for a replacement commit.

## Orange

Orange stops installation and execution, preserves the exact artifact and
receipt, expands review to a human-led specialist quorum, and opens a Proof Drop
for the contested evidence. It is used when risk is too high for routine
remediation but the evidence does not yet require full incident containment.

## Red

Red aborts the assignment, isolates derived output, revokes temporary access,
preserves logs and hashes, creates an incident Proof Drop, alerts the designated
operator, and requires human approval before re-entry.

## Idempotency

The routing key is:

```text
receipt digest + policy version
```

Replaying a receipt returns its existing route decision. It must not create
duplicate issues, alerts, revocations, Proof Drops, or external effects.

## Re-entry

An artifact re-enters only when:

- remediation produced a new commit or digest,
- the new artifact received a green receipt,
- required reviews and approvals completed,
- access is reissued with fresh scope,
- the original yellow, orange, or red receipt remains preserved as lineage
  evidence.

## Hydrology / GitRiver adversarial review — December 15

Scope: Docker, Cloudflare, Google, and GitHub are described as ponds feeding
GitRiver, with receipts as water-quality evidence and Kinetic routing the river.
This checkout contains public contracts, not those integrations or their source
branches. The findings below are risks to resolve, not claims that a pond or
router is deployed or compromised.

| Priority | Finding and available evidence | Proposed unlock and verification |
| --- | --- | --- |
| Blocker | **Provenance across ponds.** `createReceipt` hashes its fields, but `validateReceipt` only checks the digest's format; neither authenticates the issuer or verifies the digest. Evidence URIs and their optional hashes do not establish origin or availability. A copied or fabricated receipt could appear to come from another pond. | Define a versioned, signed envelope binding canonical receipt bytes, issuer/key, pond and tenant, immutable source event and artifact digest, assignment, policy, and any prior receipt digests. Verify signatures, key scope/revocation, source-to-tenant mapping, hashes, and lineage at each ingress; quarantine missing or unverifiable links. Exercise forged, altered, cross-tenant, and missing-parent receipts for each pond. A hash alone is not authentication. |
| Blocker | **Replay and effects.** The idempotency rule above is a requirement, not a ledger. A newly issued receipt for the same event can have a different digest; concurrent retries or a crash after an external effect can also duplicate work. | Keep the receipt-digest + policy key for route-decision replay, and separately define a stable, scoped effect key from the authenticated source event, intended action/target, and authorized operation. Persist decisions and effect intent atomically; use an outbox and receiver-side idempotency or reconciliation for external effects. Specify retention, policy-change and intentional re-execution semantics. Test concurrent delivery, reissued receipts, crash/restart, and policy changes; do not promise exactly-once effects where the receiver cannot deduplicate. |
| Blocker | **Authority laundering.** A receipt's `execution.summary` and `claims` are assertions, not approvals; `validateClaim` only checks that a verified claim names a supporting receipt. A summary or Kinetic route could otherwise be mistaken for verification or promotion authority. | Preserve source receipts and counterevidence behind summaries; label summaries as derived and non-authoritative. Require independent, scoped verifier identity, evidence and explicit promotion/approval records under the applicable policy. Test that summaries, routing decisions, and self-verification cannot grant permissions or promote claims. |
| High | **Ephemeral storage loss.** The architecture calls for durable evidence and rebuildable projections, but this checkout does not establish that pond events, artifacts, deduplication state, or route decisions survive container/worker teardown. Losing the replay ledger can repeat effects even if a receipt survives. | Before acknowledging intake or performing effects, durably store the receipt, lineage, decision and effect state, and retain digest-addressed artifacts in approved storage with access controls, retention and backups. Test teardown, restore and replay from a clean environment, including missing artifacts and unavailable storage; fail closed until recovery or reconciliation. |
| High | **Merge and conflict ambiguity.** No hydrology/GitRiver source branches, common base, or conflict set are identified in the issue or this checkout; textual conflict status and semantic compatibility are unverified. | Identify immutable branch heads and common base, inventory overlapping contracts, schema versions, migrations and ownership, then review conflicts and run provenance, replay, authority and recovery tests on a proposed result. A clean textual merge is not proof of safe behavior. Obtain owner approval separately; this review performs no merge. |

For adapter design, identify Docker images by digest rather than tag; bind
Cloudflare events to the account and deployed service/version; bind Google
events to the project, resource and immutable event or object generation; and
bind GitHub events to the installation, repository, delivery and commit or
artifact digest. These are candidate bindings, not evidence that the adapters
exist. Authenticate each source independently and define how retries preserve
the source event identity across pond boundaries.

These unlocks are proposed acceptance gates, not guarantees supplied by Public
Core. Keep routing, verification, and promotion as separate responsibilities;
until the relevant evidence and controls exist, do not treat a receipt or
summary as permission for a consequential action.
