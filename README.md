# ETH ⇄ QL1 Bridge (under development)

**Status: under development. Nothing is deployed, the bridge is not live,
and no transfers are possible.**

A two-way bridge between Ethereum and QL1 for the 9 token pairs the old
bridge had open — USDT, USDC, DAI, WETH, CAW, OSAK, DOGS, SLACK, xFUND —
using the same tokens on both sides. The design is lock-and-release:
tokens locked on one chain release the same token on the other. There is
no wrapped or successor token and no minting.

## Final design

The design was fixed on 2026-11-28 as a fully decentralized form:

- The frontend is distributed via IPFS, addressed by content hash. The
  GitHub Pages copy of this repository is one mirror of the same files.
- Custody vaults on both chains hold the reserves. The vaults have no
  operator withdrawal path.
- Cross-chain verification is done by zero-knowledge light clients and
  cryptographic proofs only. There is no operator confirmation step and
  no signer or bridge-validator attestation in the final form.
- Proof delivery is permissionless: anyone can deliver a proof and
  trigger a payout.
- Payouts execute automatically once a deposit is proven. If reserves
  are temporarily short, the unpaid amount stays recorded and claimable
  by anyone after the reserve refills.

## Design target

Within the frame above, this project aims at the strongest form of
this design:

- **QL1 → Ethereum: recursive proof aggregation.** Signature
  verification is split into fixed-size chunks, proven in parallel
  and aggregated recursively into a single constant-size proof.
  Aggregation stops once more than two-thirds of the voting power
  has been proven, so the proving cost is proportional to the
  actual validator set — not to a compiled-in maximum. There is
  no circuit-level cap on the validator-set size: the bridge can
  never become the bottleneck for the chain's own
  decentralization, and the on-chain verification cost stays the
  same regardless of set size.
- **Ethereum → QL1: a dedicated circuit** for sync-committee
  verification, replacing the general-purpose zkVM program used
  in Stage 3, so this direction is also proven as fast and
  lightly as the design allows. (SP1 remains the working
  Stage 3 engine and the fallback until the dedicated circuit
  is ready.)
- **Operation by permissionless provers.** Proof submission is
  already open to anyone; the operating form is multiple
  independent provers, so no single prover stopping can halt
  the bridge.
- **Finishing:** an independent professional audit, a public bug
  bounty, and public monitoring of light-client freshness.

The Stage 2 and Stage 3 implementations built so far are the
fixed-size and zkVM versions described below. Of the target
items, the aggregation engine is in development; for the
Direction B dedicated circuit, the design has been adopted and
its first build milestones have been measured (see below); the
remaining target items, including the professional audit and
the bug bounty, are not yet built or not yet done. The trust
model does not change in any version: verification rests only
on the source chain's consensus and the proof mathematics.

## Build progress (as of 2026-11-30)

- **Stage 1 — done.** A vault that records every deposit in contract
  storage (so it can be proven), plus an EIP-1186 storage-proof
  verifier. Tested locally end to end: deposit → proof → payout, with
  tampered amounts, replays, and unfinalized roots all rejected.
- **Stage 2 — done.** The QL1 → Ethereum light client. QL1 consensus
  verification was reproduced off-chain against real chain data;
  zero-knowledge proofs of real QL1 header transitions were
  generated, wrapped to BN254 PLONK proofs, and verified on-chain by
  the generated verifier contracts connected to the light-client
  contract: the client's finalized state root advanced to the real
  QL1 app hash, both for a single step (height 13,698,809 →
  13,698,810) and for a 1,000-block skip (→ 13,699,809). Local test
  suite passes 15/15 with no mocks — tampered outputs and proof
  replays are rejected — and one light-client update costs about
  412,000 gas, well inside QL1's block limit.
- **Stage 3 — done.** The Ethereum → QL1 light client, SP1-based.
  The SP1 verifier was recompiled for QL1's pre-Shanghai EVM and its
  deployment proven on both chains. A real Groth16 proof of a sync
  committee update was produced on rented hardware (about 26 minutes
  of proving), and the QL1-side light-client contract accepted it
  locally: its finalized state root advanced to the real Ethereum
  state root at block 26,524,568. Local test suite passes 11/11 with
  no mocks — tampered public values and proof replays are rejected —
  and one update costs 343,520 gas, well inside QL1's block limit.
  Both directions of the bridge now have a locally verified
  light client.
- **Stage 4 — done.** An end-to-end round-trip replay test: both
  light clients were wired into the vaults as their state oracles,
  advanced with the real proofs from Stages 2 and 3, and deposits
  were paid out on the other side against real EIP-1186 storage
  proofs. Local test suite passes 21/21 with no mocks — tampered
  amounts, unfinalized heights and replays are rejected, and a
  payout shortfall is recorded as pending and becomes claimable
  after the reserve refills. The full design is now built and
  locally verified in both directions.
- **Self-audit — done, fixes complete.** A full self-audit of the
  contracts, circuits, programs and this frontend was completed on
  2026-11-30 (0 Critical / 6 High / 12 Medium / 13 Low / 9 Info).
  All High, Medium and Low findings have been fixed, and the full
  local test suites were re-run after the fixes: test_v2 8/8,
  test_lc 15/15, test_ethlc 11/11, test_stage4 21/21, plus a new
  regression suite covering the fixes, test_fixes 18/18. A
  self-audit is not a substitute for an independent professional
  audit. A limited trial run using only the developers' own funds
  is in preparation; the bridge is still not deployed, not live,
  and no transfers are possible.
- **Design-target progress (2026-11-30).** Direction A recursive
  aggregation: in development — the local first milestone is
  implemented, and the first proof over real chain data is
  pending a rented proving session. Direction B dedicated
  circuit: the gnark design (with two-tier committee
  registration) has been adopted. In the M0 spike, the BLS
  verification core measured about 1.98M R1CS on real data,
  against a design gate of about 8M (25%). The full update
  circuit (M1) is built, and every component was verified
  satisfiable on real fixture data, with its public values
  byte-identical to the SP1 Stage 3 output. Correction: the M1
  circuit measured about 21.8M R1CS in total, about 2.56× the
  ~8.5M projection, because in-circuit SHA-256 is the dominant
  cost (465 compressions). At that original size, proving would
  have been in the 64–128 GB / about 8–16 minute class
  (estimates). The lookup-optimized SHA-256 recovery is now
  complete: the gadget measured about 13,602 constraints per
  compression, about 2.51× cheaper than the standard library's
  ~34.1k, although the ≤10k-per-compression target was missed.
  With it, the update circuit total is now about 12.75M R1CS
  (degree class 2^23), back in the design's proving class
  (estimated at 32–64 GB and a few minutes per proof). M2, the
  committee registration circuit, is now in progress and is
  estimated at about 29.3M R1CS. The update circuit's first
  full end-to-end proof still awaits a rented proving session.

The contracts and circuits are developed alongside this frontend and are
not yet published in this repository.

## Frontend

- GitHub Pages: https://ql1-infinite42-guppy-histoire.github.io/eth-ql1-bridge/
- IPFS: `bafybeietmj7eummgtrhjpt2o56sr76jmiapoik4jpke7gdzduskj5pc4bu`
  (the CID is the address of the current build; any IPFS node or gateway
  that has it can serve it)
- 20 languages, English by default.

Developed by the community. Not an official product of any chain team.
Deployment is a separate decision and has not been made.
