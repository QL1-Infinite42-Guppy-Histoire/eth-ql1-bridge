# ETH ⇄ QL1 Bridge (development suspended)

**Status: development suspended (2026-12-02). Development of this bridge
has been suspended, in consideration of the cost burden borne by provers.
（証明者になったときの費用面の負担を鑑みて、ブリッジの構築を中断しました。）
Nothing is deployed, the bridge is not live, and no transfers are
possible.**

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

The frame above is fixed. One deliberate incompleteness is
accepted from the start — "the aesthetics of the unfinished":
the bridge is placed without a prover-economics layer. There
is no prover reward mechanism, and none will be designed;
proving runs on self-proving plus goodwill (see the operation
bullet below). This principle applies to that element only —
it does not extend to placing a capped or unfinished
verification engine as the final form.

- **Ethereum → QL1: SP1 is the adopted form.** The Stage 3
  SP1-based light client, verified end to end with real proofs,
  is the form the trial runs on. A dedicated gnark circuit for
  this direction was designed and built through several
  milestones (see the progress notes below); that work is
  preserved in the project as a future option only. It is not
  in active development, and adopting it would be a separate
  future decision.
- **QL1 → Ethereum: recursive proof aggregation is the main
  line.** A recursive aggregation engine — signature
  verification split into chunks and aggregated recursively
  into a single proof, removing the circuit-level cap on
  validator-set size — is the adopted direction (development
  suspended as of 2026-12-02; see Status above), and the
  trial start waits for it: deployment and renouncement
  happen on the aggregation engine once it is built and
  proven. The fixed-size (cap-16) step/skip circuits verified
  in Stage 2 remain verified, but they are not the
  deployment form.
- **Operation by permissionless provers, with no prover
  rewards.** Proof submission is open to anyone. By design
  there is no reward pool and no prover fee mechanism:
  proving runs on self-proving — people who want their own
  transfers delivered prove them — plus goodwill. If the
  provers stop, the bridge pauses; it cannot be harmed, and
  anyone can resume proving at any later time.
- **Finishing:** an independent professional audit, a public
  bug bounty, and public monitoring of light-client freshness
  remain the finishing steps before any public operation.

The trust model does not change in any version: verification
rests only on the source chain's consensus and the proof
mathematics.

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
  was decided the same day; the bridge is still not deployed,
  not live, and no transfers are possible.
- **Form adopted (2026-11-30).** SP1 is the adopted form for
  Ethereum → QL1. For QL1 → Ethereum, recursive aggregation
  is the main line and the trial waits for it (decided
  2026-11-30); the dedicated-circuit work is preserved, not
  in progress. For the record: the Direction B gnark
  design (with two-tier committee registration) measured its
  BLS verification core at about 1.98M R1CS on real data in
  the M0 spike, against a design gate of about 8M (25%); the
  full update circuit (M1) was built and verified satisfiable
  on real fixture data, with public values byte-identical to
  the SP1 Stage 3 output, but measured about 21.8M R1CS in
  total — about 2.56× the ~8.5M projection, because in-circuit
  SHA-256 is the dominant cost (465 compressions). A
  lookup-optimized SHA-256 gadget (about 13,602 constraints
  per compression, about 2.51× cheaper than the standard
  library's ~34.1k, although the ≤10k-per-compression target
  was missed) brought the update circuit to about 12.75M
  R1CS, and the M2 committee registration circuit was built
  and measured at about 30.18M R1CS. Its first full
  end-to-end proof was not run; the gnark circuit remains a
  future option only. Direction A recursive aggregation
  reached its first local milestone (chunk circuits over
  real chain data); its first chunk proof — the M1 proving
  confirmation on a rented server — is the next step,
  followed by milestones M2–M5.
- **Pre-deployment preparation — complete (2026-11-30).**
  EthLightClient was restored to the exact SP1 form
  (4,792 bytes) that the self-audit and the project documents
  cover; the Direction B deployment artifacts match the
  adopted form, the audited form, and the documentation. The
  Direction A verifier artifacts are the verified cap-16
  pair for now and will be replaced by the aggregation
  verifiers when that engine completes. The full
  local test suites were re-run against this exact set, all
  green with no mocks and real proofs: round-trip replay
  21/21, vault 8/8, Direction A light client 15/15,
  Direction B light client 11/11, audit-fix regression suite
  18/18. Checkpoints for both chains are re-fetched and
  cross-verified at deploy time. The next step is completing
  the Direction A aggregation engine (the M1 proving
  confirmation on a rented server, then M2–M5); deployment
  signing — 41 transactions from the user's own wallet,
  following the prepared runbook — comes after that. It has
  not happened yet — the bridge is still not deployed, not
  live, and no transfers are possible.
- **Development suspended (2026-12-02).** Development of this
  bridge has been suspended, in consideration of the cost
  burden borne by provers. The design decisions and progress
  notes above stand as the record of the work; the next step
  described in the previous entry is on hold. Nothing is
  deployed, the bridge is not live, and no transfers are
  possible.

The contracts and circuits are developed alongside this frontend and are
not yet published in this repository.

## Frontend

- GitHub Pages: https://ql1-infinite42-guppy-histoire.github.io/eth-ql1-bridge/
- IPFS: `bafybeietmj7eummgtrhjpt2o56sr76jmiapoik4jpke7gdzduskj5pc4bu`
  (the CID is the address of the current build; any IPFS node or gateway
  that has it can serve it)
- 20 languages, English by default.

Developed by the community. Not an official product of any chain team.
Deployment is the user's own act, signed from their own wallet,
and has not happened yet.
