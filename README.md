# Open Source Funding Claim Evidence Registry

A standalone GenLayer Intelligent Contract that turns sealed official project and funder pages into an immutable, category-bound funding-claim evidence signal.

## Live deployment

- Network: GenLayer Studionet (Chain ID `61999`)
- Contract: [`0xf4141088855d8e8F1662e43A4BC14531036CC898`](https://explorer-studio.genlayer.com/address/0xf4141088855d8e8F1662e43A4BC14531036CC898)
- Deployer: `0xf5c66e5155a62e27047ad4cce729593d6b9c03fc`
- Deploy transaction: [`0x66c702...58715`](https://explorer-studio.genlayer.com/tx/0x66c702a218185524d4bd9a66a1bd3e905e01cef136befd83c628ba5490458715) — `FINALIZED`, execution `SUCCESS`, `MAJORITY_AGREE`
- Release source SHA-256: `79067FFDA9E3E76FD6C02CB36B6DED00A8FC651F44781D62F2EAF7C3F104316D`; deployed source matched this release after newline normalization

| Scenario | Exact input | On-chain result | Consensus / state evidence |
|---|---|---|---|
| Official NLnet grant | [`samples/supported-claim.json`](samples/supported-claim.json) | [`SUPPORTED`](https://explorer-studio.genlayer.com/tx/0xa0eac3088124a9bd8636da0defef462fcccde74d0b7682c0e50c6aa8e96e400e), masks `31/0/0` | `FINALIZED`, `SUCCESS`, `MAJORITY_AGREE`; 3 agree, 2 quorum-idle; lifecycle `ASSESSED` |
| Period/funder counterexample | [`samples/period-mismatch-counterexample.json`](samples/period-mismatch-counterexample.json) | [`UNDETERMINED`](https://explorer-studio.genlayer.com/tx/0xa4234b2041ab5c691e5a944006d2442eb04dfa3e04c570c396025ce8647d605c) after four rounds | `MAJORITY_DISAGREE`; state safely remained `REGISTERED / UNRESOLVED` |
| Unavailable source | `https://example.com/osfcer-definitely-missing-404` | [`NO_PUBLIC_EVIDENCE`](https://explorer-studio.genlayer.com/tx/0x84c39de3a40a713c2889a1169c59817915d2050d386527d20255b01429000b26), masks `0/31/0` | `FINALIZED`, `SUCCESS`, `MAJORITY_AGREE`; deterministic fail-closed path |
| Owner reassessment | NLnet project page plus NLnet home page | [`SUPPORTED`, revision 2](https://explorer-studio.genlayer.com/tx/0xda24260bebee6443d8f0a992ac129bafadbb5e875df8cb8650be9a539fc6f642) | `FINALIZED`, `SUCCESS`, `MAJORITY_AGREE`; revision 1 remains readable |

## Problem and GenLayer fit

Funding announcements are prose. Repository identity, funder identity, purpose, period and relation type often appear across different official pages, so string matching cannot safely decide whether one claim is supported. GenLayer validators independently interpret the same sealed evidence and agree on consequential masks and status before state changes.

Do not use GenLayer when a trusted issuer already publishes a signed structured record or when ordinary deterministic database validation is sufficient. This registry is a provenance signal, not proof of payment, accounting accuracy or project quality.

## How it works

1. A caller registers a normalized claim and one to three official HTTPS URLs.
2. The contract seals the claim identity and URL manifest into a canonical hash.
3. A leader fetches the bounded pages and produces support, missing and contradiction masks.
4. Validators independently evaluate the same claim and evidence, compare all decision fields, and reject mismatched binding or semantics.
5. A successful consensus stores the status and masks in an immutable revision snapshot.

## State and invariants

Lifecycle: `REGISTERED -> ASSESSED -> REASSESSED`.

The five bits are `PROJECT=1`, `FUNDER=2`, `PURPOSE=4`, `PERIOD=8`, and `RELATION_TYPE=16`. Support, missing and contradiction masks must be disjoint and partition all five bits. `SUPPORTED` requires mask `31`; any contradiction requires `CONTRADICTED`; unavailable evidence resolves to `NO_PUBLIC_EVIDENCE`. Identical reassessment evidence is idempotent, while changed evidence appends a revision. Only the owner may reassess.

## Public API

Writes:

- `register_funding_claim(claim_id, project_identity, funder_identity, claim_hash, period_band, evidence_manifest)`
- `assess_funding_claim(claim_id)` — permissionless first assessment
- `reassess_funding_claim(claim_id, prior_revision, evidence_manifest)` — owner only

Views:

- `read_funding_evidence(claim_id)` — compact integrator oracle: status, three masks, revision and manifest hash
- `read_claim_identity(claim_id)` — owner, sealed identity and lifecycle
- `read_assessment(claim_id, revision)` — immutable assessment snapshot

## Consensus and failure behavior

The consensus envelope binds project, funder, claim hash, period, manifest hash, revision and ordered URLs. Validators re-evaluate evidence and compare status plus all three masks. Unknown fields, malformed output, stale bindings and cross-field violations fail closed. Display-only `reason` text is whitespace-normalized and capped at 256 characters; it cannot affect masks, status or transitions.

| Field | Source | Stored? | Downstream effect | Validator check | Binding mode | Differential test |
|---|---|---:|---|---|---|---|
| Project/funder/claim/period | Registration | Yes | Evidence identity | Exact envelope equality | Exact | Binding mismatch parameter cases |
| Manifest hash/revision/URLs | Canonical state | Yes | Evidence set and history | Exact envelope equality | Exact | Seven binding mismatch variants |
| Support/missing/contradiction masks | Independent evaluation | Yes | Oracle decision | Exact leader/validator comparison plus partition invariants | Exact | Category and mask-combination tests |
| Status | Derived semantic decision | Yes | Lifecycle result | Exact comparison plus mask/status invariants | Exact | Full status matrix |
| Reason | Model explanation | Yes | Display only | Type check; deterministic normalization | Non-consequential | Empty, whitespace and oversized cases |

## Security and edge cases

- HTTPS-only public host validation rejects credentials, fragments, IP literals, local/private names and nonstandard ports.
- Non-200 responses and redirect escapes are unavailable evidence; fetched bodies and model output are bounded.
- Evidence is explicitly untrusted and prompt-like instructions inside pages are ignored.
- Duplicate claims, stale revisions, non-owner reassessment, malformed manifests and invalid lifecycle transitions revert without corrupting state.
- Similar names without official repository identity fail closed.

## Verification

```powershell
python -m pip install -r requirements.txt
python -m pip check
genvm-lint check contracts/open_source_funding_claim_evidence_registry.py
python -m pytest tests/test_open_source_funding_claim_evidence_registry.py -q
```

Verified locally: lint passed all 3 checks and validated 6 public methods; Direct Mode passed `78` tests. Studionet E2E covered deployment/source parity, registration, successful semantic consensus, validator dissent, unavailable evidence, owner reassessment/history, replay, authorization, stale revision, malformed/invalid manifests, duplicate registration and invalid lifecycle transitions.

## Consensus engineering lessons

- Bind every claim and evidence identity field in the validator envelope, not only the final label.
- Consensus must compare masks exactly because equal labels can still imply different downstream state.
- Treat source text as hostile data and bound redirects, hosts, response size and model output.
- Explanation prose must never invalidate an otherwise valid structured decision.
- `ACCEPTED` is not finality; downstream consumers wait for `FINALIZED` and successful execution.
- Validator disagreement is a safe non-write outcome, not evidence supporting the claim.

## Reusable integrations

- Dependency dashboards can consume `read_funding_evidence` before displaying funding provenance.
- Grant registries can link their own records to a claim hash and immutable assessment revision.
- Governance systems can require a supported identity mask without trusting an off-chain indexer.

## Limitations

The contract evaluates at most three supplied public pages and does not crawl GitHub, score source reputation, track grant amounts or prove money movement. Live web content and model availability can produce conservative missing evidence or validator disagreement. Reassessment is explicit rather than automatic.

## Repository structure

```text
contracts/open_source_funding_claim_evidence_registry.py
tests/test_open_source_funding_claim_evidence_registry.py
samples/supported-claim.json
samples/period-mismatch-counterexample.json
README.md
requirements.txt
LICENSE
.gitignore
```

## License

MIT
