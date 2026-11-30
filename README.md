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
- **Stage 3 — in progress.** The Ethereum → QL1 light client,
  SP1-based. Local preparation is complete: the SP1 verifier has been
  recompiled for QL1's pre-Shanghai EVM and its deployment proven on
  both chains, real finalized-checkpoint fixtures have been fetched
  and cross-checked against the chain, the QL1-side light-client
  contract passes a smoke test against the real finalized state root,
  and the proving inputs are prepared. The first proving session is
  now running on rented hardware (64 GB plus swap); what remains is
  for that run to produce a real proof and for the proof to be
  verified on-chain.
- **Stage 4 — not started.** An end-to-end round-trip replay test using
  real data from both chains.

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
