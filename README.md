# Privacy-Preserving AI Bounty Judge — Commit-Reveal

A bounty system where submissions stay **hidden until judging**, so participants
can no longer copy and improve on others' public answers. Built for **any EVM
chain** (Required Track) with a **Ritual-native** variant for TEE-backed batch
AI judging (Advanced Track).

## The flaw we fixed

The original `AIJudge.sol` stored answers in plaintext via `submitAnswer`. Every
pending submission was world-readable, so a participant could read existing
answers, tweak them, and submit a "better" version before the deadline. We
replace open submission with a **commit-reveal** flow.

## Contracts

| File | Purpose |
|------|---------|
| `contracts/CommitRevealBounty.sol` | Chain-agnostic commit-reveal bounty. AI judging is isolated behind the `_runJudge` hook. |
| `contracts/RitualCommitRevealBounty.sol` | Ritual deployment. Overrides `_runJudge` to call the LLM inference precompile (`0x0802`) for batch judging. |

## Lifecycle

```
 createBounty            submitCommitment        revealAnswer          judgeAll        finalizeWinner
 (owner funds)   ─────▶  (hash only, hidden) ─▶  (answer + salt)  ─▶  (batch AI)  ─▶  (human picks winner, pays)
                  │                          │                    │               │
   Phase:     SUBMISSION  ── deadline ──▶  REVEAL  ── deadline ──▶  JUDGED  ─────▶  FINALIZED
```

1. **createBounty(title, rubric, submissionDeadline, revealDeadline)** `payable`
   Owner funds the reward and sets the two deadlines. The rubric is public.
2. **submitCommitment(bountyId, commitment)**
   Participants post only `commitment = keccak256(abi.encode(answer, salt, msg.sender, bountyId))`.
   Nothing about the answer is observable on-chain. One commitment per address.
   Accepted only **before** the submission deadline.
3. **revealAnswer(bountyId, answer, salt)**
   After the submission deadline and before the reveal deadline, participants
   reveal. The contract recomputes the hash and checks it matches the stored
   commitment. Only matching reveals are recorded as valid.
4. **judgeAll(bountyId, llmInput)** — owner only
   After the reveal deadline, the owner triggers a **single batch** AI judging
   call over all revealed answers. On Ritual this hits the LLM precompile; the
   review is stored on-chain for transparency.
5. **finalizeWinner(bountyId, winnerIndex)** — owner only
   A human selects the winner (informed by the AI review) and the reward is
   released. The winner must have a valid revealed answer.

## Why the commitment binds four fields

`keccak256(abi.encode(answer, salt, msg.sender, bountyId))`

- **answer** — what is being committed to.
- **salt** — high-entropy randomness so the commitment can't be brute-forced
  (answers may be short/guessable, e.g. "yes").
- **msg.sender** — stops anyone from revealing *on behalf of* another participant
  or claiming someone else's commitment.
- **bountyId** — stops a commitment from being replayed across bounties.

Each of these has a dedicated negative test (see test plan).

## Build & test

Foundry (already used by the workshop's `forge-std` dependency).

Local unit + fuzz tests (no wallet, no network):

```bash
forge build
forge test -vvv
```

Fork tests against **live Ritual Chain state** (system contracts, real bytecode):

```bash
# Windows pwsh
$env:RITUAL_RPC_URL="https://rpc.ritualfoundation.org"
forge test --match-contract RitualForkBounty --fork-url $env:RITUAL_RPC_URL -vvv
```

Hardhat users in the forked repo can drop `CommitRevealBounty.sol` into
`hardhat/contracts/` — it compiles under the existing `0.8.24` profile with no
extra dependencies.

> Note: `forge build`/`forge test` may exit non-zero only because of
> `block-timestamp` lint *warnings* (expected for a deadline-based scheme); the
> compilation and tests still succeed. See the suite summary line.

## Real on-chain end-to-end test (Advanced Track proof)

`scripts/e2e.mjs` runs the COMPLETE lifecycle on Ritual Chain with a **real AI
judging call** (LLM precompile `0x0802` in a TEE), not a simulation:

```bash
cd scripts
npm install
# put a faucet-funded TESTNET key in scripts/.env  (see scripts/README.md)
node check.mjs   # prints your public address + balance
npm run e2e
```

A successful run (verified on Ritual Chain) prints:

```
Committing answer (only the hash goes on-chain)...
During submission -> revealed: false | stored answer length: 0   <- answer is HIDDEN
Revealing answer...
Revealed count: 1
Calling judgeAll with real LLM input (async settlement)...
judgeAll status: success
judged = true
aiReview bytes length = 1408            <- real LLM verdict stored on-chain
finalizeWinner status: success
```

The `stored answer length: 0` during submission is the whole point: the
plaintext answer is never on-chain until reveal. See `scripts/README.md` for
details (Ritual `block.timestamp` is in **milliseconds**, RitualWallet deposit
sizing, and RPC nonce handling).

## Deploy on Ritual

Deploy `RitualCommitRevealBounty` (chainId 1979). Before calling `judgeAll`,
fund the bounty owner in `RitualWallet` so the async LLM settlement can pay its
fee (a single batch judging call costs ~0.31 RITUAL in our run), and encode the
30-field batch LLM request off-chain (see `ARCHITECTURE.md`, `scripts/e2e.mjs`,
and the `ritual-dapp-llm` skill).

## Files

- `contracts/` — Solidity sources (chain-agnostic + Ritual variant)
- `test/CommitRevealBounty.t.sol` — Foundry unit + fuzz suite (26 tests)
- `test/RitualForkBounty.t.sol` — fork tests against live Ritual state (4 tests)
- `scripts/e2e.mjs` — real on-chain lifecycle with live AI judging
- `scripts/check.mjs` — prints the public address + balance for your `.env` key
- `ARCHITECTURE.md` — data-flow note + Advanced (hidden-submission) design
- `TEST_PLAN.md` — reveal-case test plan
- `REFLECTION.md` — reflection answer
