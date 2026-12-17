# ELIP-022: Final Rewards Root and Sidecar Deprecation

| Author(s) | Created | Status | References | Discussions |
| :---- | :---- | :---- | :---- | :---- |
| [Matt Curtis](mailto:matt.curtis@eigenlabs.org) | 2026-12-03 | `draft` | [ELIP-001](./ELIP-001.md), [ELIP-021](./ELIP-021_Zero-EIGEN-Emissions.md), [`RewardsCoordinator.sol`](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/src/contracts/core/RewardsCoordinator.sol), [Sidecar](https://github.com/Layr-Labs/sidecar), [eigenlayer-rewards-proofs](https://github.com/Layr-Labs/eigenlayer-rewards-proofs), [Implementation PR — TBD] | [Forum Discussion](https://forum.eigenlayer.xyz/t/draft-elip-022-final-rewards-root-and-sidecar-deprecation/20586) |

---

# Executive Summary

This proposal winds down the off-chain rewards pipeline behind the `RewardsCoordinator`. Eigen Labs will post one **final distribution root**, pause every rewards-submission path and root posting, and then retire the rewards sidecar. The sidecar calculates rewards, posts roots, and serves claim proofs. It also backs the hosted EigenLayer app, which remains live, so it keeps running until replacement backend services for the app are in place.

**Claiming is not paused.** The final root stays claimable on-chain indefinitely. Before root posting stops, every earner's claim proof against the final root is precomputed and published. Earners can then claim without a CLI or API, and possibly years later, through:

1. A standalone, open-source claim page hosted on GitHub Pages, or
2. Etherscan "Write as Proxy" or the Safe Transaction Builder, using a ready-to-paste `processClaim` argument included in each earner's proof file.

The change needs no contract upgrade. It uses only existing pause flags and owner/updater functions on the `RewardsCoordinator`.

This ELIP signals the intent to wind down the rewards pipeline. It is not yet implemented: the process below is the planned approach, and its details may change in response to feedback provided on the Forum.

This ELIP is one of a set of proposals that reduce Eigen Labs' ongoing support for EigenLayer to a self-service, permissionless protocol, as scoped in [ELIP-020](./ELIP-020_Self-Service-EigenLayer.md). [ELIP-021](./ELIP-021_Zero-EIGEN-Emissions.md) ends programmatic EIGEN emissions, and [ELIP-018](./ELIP-018_RETIRE.md) and [ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md) end support for restaking new native ETH.

# Motivation

## Retiring a Hosted Service

EigenLayer's core capabilities (staking, delegation, allocation, slashing and redistribution) are permissionless and run entirely on-chain. Rewards are the exception: every `RewardsCoordinator` payment currently depends on off-chain infrastructure that Eigen Labs operates. As Eigen Labs reduces its ongoing contributions to the security and maintenance of the core contracts, it intends to retire hosted services that no longer justify continued investment, and the off-chain rewards pipeline is one of them.

[ELIP-021](./ELIP-021_Zero-EIGEN-Emissions.md) ends one of the pipeline's recurring inputs: the programmatic EIGEN rewards that the `EmissionsController` submits to the `RewardsCoordinator` every week. AVS-funded rewards are the remaining use. AVSs that want to keep rewarding operators and stakers can do so directly, without depending on infrastructure run by Eigen Labs.

## What Has to Be Handled

Today, `RewardsCoordinator` rewards depend on trusted off-chain infrastructure that Eigen Labs runs:

* The **sidecar** indexes on-chain state, calculates each earner's cumulative earnings, builds the merkle tree, and posts a new `DistributionRoot` through the `rewardsUpdater`.
* The **sidecar API** (`POST /rewards/v1/claim-proof`) and the EigenLayer CLI generate the merkle proofs earners need to call `processClaim`.

If that infrastructure stops without a plan, two things go wrong:

1. **Rewards submitted after the last root are never paid.** Tokens sent to the `RewardsCoordinator` through any `create*RewardsSubmission` function are only paid out when a later root includes them. With no sidecar, no later root comes, and the contract has no function to return those tokens.
2. **Earners can no longer get proofs.** Without proofs, unclaimed rewards that are already committed to on-chain roots can't be claimed in practice, even though the contract would accept the claim.

This proposal fixes both: it closes every submission path at a single, announced cutoff, and it makes claiming against the final root permanent and independent of Eigen Labs infrastructure.

# Features & Specification

## Background: why one final root is enough

Three properties of the `RewardsCoordinator` drive the design.

**1. Leaves are lifetime-cumulative, and roots never expire.** Each token leaf in a distribution root holds an earner's *lifetime* `cumulativeEarnings` for that token, up to the root's `rewardsCalculationEndTimestamp`. `_processClaim` pays the difference against what the earner has already claimed:

```solidity
uint256 currCumulativeClaimed = cumulativeClaimed[earner][tokenLeaf.token];
require(tokenLeaf.cumulativeEarnings > currCumulativeClaimed, EarningsNotGreaterThanClaimed());

uint256 claimAmount = tokenLeaf.cumulativeEarnings - currCumulativeClaimed;
cumulativeClaimed[earner][tokenLeaf.token] = tokenLeaf.cumulativeEarnings;
```

So a single proof against the final root claims everything an earner has ever earned and not yet claimed, however old it is. No proofs against earlier roots are needed.

*Example:* Alice's leaf for a token is 10 at root #100, 15 at root #200, and 15 at the final root #300.

| Alice's history | Claim against final root #300 |
| :---- | :---- |
| Never claimed | Pays 15 |
| Claimed against #100 | Pays 5 |
| Claimed against #200 | Pays 0. That token leaf reverts with `EarningsNotGreaterThanClaimed`, so the claim must leave it out. |

**2. Proof verification is on-chain, so the proof host doesn't need to be trusted.** `_checkClaim` checks every earner and token proof against the on-chain root, and `_processClaim` requires `msg.sender` to be the earner or the earner's `claimerFor` address. A tampered or wrong proof file produces a reverted transaction, not lost funds. Proof hosting can therefore be chosen for durability and cost alone. The *interface that builds the transaction* does need to be trusted, mainly for the `recipient` argument (see Security Considerations).

**3. Claims do not depend on root posting.** `processClaim` is gated only by `PAUSED_PROCESS_CLAIM` (bit 2). Root posting and disabling are gated by `PAUSED_SUBMIT_DISABLE_ROOTS` (bit 3). Each submission type has its own flag. So root posting and submissions can be paused permanently while claims stay open.

## Pause flags

The `RewardsCoordinator` pause bits and their status after this proposal:

| Bit | Constant | Gates | After this ELIP |
| :---- | :---- | :---- | :---- |
| 0 | `PAUSED_AVS_REWARDS_SUBMISSION` | `createAVSRewardsSubmission`, `createEigenDARewardsSubmission` | **Paused** |
| 1 | `PAUSED_REWARDS_FOR_ALL_SUBMISSION` | `createRewardsForAllSubmission` | **Paused** |
| 2 | `PAUSED_PROCESS_CLAIM` | `processClaim`, `processClaims` | **Unpaused (must stay unpaused)** |
| 3 | `PAUSED_SUBMIT_DISABLE_ROOTS` | `submitRoot`, `disableRoot` | **Paused** (after the final root activates) |
| 4 | `PAUSED_REWARD_ALL_STAKERS_AND_OPERATORS` | `createRewardsForAllEarners` | **Paused** |
| 5 | `PAUSED_OPERATOR_DIRECTED_AVS_REWARDS_SUBMISSION` | `createOperatorDirectedAVSRewardsSubmission` | **Paused** |
| 6 | `PAUSED_OPERATOR_AVS_SPLIT` | `setOperatorAVSSplit` | **Paused** (no effect without new roots) |
| 7 | `PAUSED_OPERATOR_PI_SPLIT` | `setOperatorPISplit` | **Paused** (no effect without new roots) |
| 8 | `PAUSED_OPERATOR_SET_SPLIT` | `setOperatorSetSplit` | **Paused** (no effect without new roots) |
| 9 | `PAUSED_OPERATOR_DIRECTED_OPERATOR_SET_REWARDS_SUBMISSION` | `createOperatorDirectedOperatorSetRewardsSubmission` | **Paused** |
| 10 | `PAUSED_UNIQUE_STAKE_REWARDS_SUBMISSION` | `createUniqueStakeRewardsSubmission` | **Paused** |
| 11 | `PAUSED_TOTAL_STAKE_REWARDS_SUBMISSION` | `createTotalStakeRewardsSubmission` | **Paused** |

`setClaimerFor` and `setOptInForProtocolFee` have no pause flag and stay callable. `setClaimerFor` remains useful: an earner can still name a claimer for the final root.

## Process

The wind-down runs in four stages per chain (mainnet; testnets follow the same steps first).

### Stage 1: Announce and freeze submissions (T₀)

1. Announce a **submission cutoff** T₀ and a **final calculation end** T_end, with enough notice for AVSs and the Incentives Committee to stop submitting.
2. At T₀, the pauser pauses bits 0, 1, 4, 5, 9, 10, and 11. No new rewards can be submitted from this point.
3. Pause bits 6, 7, and 8 at the same time. Split changes after T_end can't be reflected in any root, so allowing them would only signal a change that never takes effect.

**Dependency on [ELIP-021](./ELIP-021_Zero-EIGEN-Emissions.md).** This ELIP and ELIP-021 are expected to be executed together. Inflationary incentives through the `EmissionsController` must be ended no later than T₀: `EmissionsController` submissions (`createRewardsForAllEarners`, `createEigenDARewardsSubmission`, and the unique and total stake paths) fail once their bits are paused, and while `_tryCallRewardsCoordinator` catches the failure so `pressButton()` doesn't revert, any EIGEN minted for those distributions would stay in the controller. Any EIGEN left there is swept and burned under ELIP-021.

### Stage 2: Choose T_end and compute the final root

The final root's `rewardsCalculationEndTimestamp` (T_end) decides which submitted rewards get paid. Submissions can be **forward-dating** (start up to `MAX_FUTURE_LENGTH` ahead) and **long-running** (up to `MAX_REWARDS_DURATION`). Any portion of a submission that falls after T_end is never distributed. Those tokens stay in the `RewardsCoordinator`, which has no withdrawal function.

* **T_end** is set to the latest end time (`startTimestamp + duration`) of any rewards submission accepted before T₀, rounded up to a multiple of `CALCULATION_INTERVAL_SECONDS`, so every accepted submission is paid in full. Once T₀ freezes submissions, this value is known and fixed. Rewards submissions are not in active use, so waiting for the latest end time is not expected to delay the final root significantly. If new submissions arrive before T₀, returning them to their senders may be evaluated; the contract has no function to do so today.
* The sidecar keeps posting regular roots until T_end. It then posts the final root with `submitRoot(root, T_end)`.
* Operator-directed submissions are retroactive. Any accepted before T₀ fall within periods already before T_end and are included.

### Stage 3: Verify the final root and freeze root posting

1. Wait for `activationDelay` to elapse so the final root becomes claimable. During this window, the root can still be checked against the published distribution (Stage 4) and, if it's wrong, disabled with `disableRoot` and replaced.
2. Once the root has activated and passed verification, the pauser pauses bit 3 (`PAUSED_SUBMIT_DISABLE_ROOTS`). No further roots can be posted, and the final root can no longer be disabled.
3. As defense in depth, the owner then calls `setRewardsUpdater(address(0))`, clearing the root poster address. An accidental unpause of bit 3 then still can't lead to a new root.

The final root's index is recorded as `rootIndex` and is what every published proof targets.

### Stage 4: Publish proofs and claim tooling, then retire the sidecar

After the final root is posted, the sidecar generates and publishes these artifacts for each chain to the existing public `eigenlayer-sidecar` S3 bucket (which already serves sidecar snapshots and Helm charts) at `s3://eigenlayer-sidecar/claims/<chain>/`:

| Artifact | Contents |
| :---- | :---- |
| `root.json` | `chain`, `RewardsCoordinator` address, `rootIndex`, `root`, `rewardsCalculationEnd`, `activatedAt`, earner count, and the sha256 of `claim-amounts.json`. |
| `claim-amounts.json` | NDJSON, one `{earner, token, cumulative_amount}` per line. This is the existing format read by `eigenlayer-rewards-proofs` (`httpProofDataFetcher.ProcessClaimAmountsFromRawBody`), so anyone can rebuild the tree and every proof with existing tooling. |
| `claims/<earner-lowercase>.json` | One file per earner: the output of `claimgen.FormatProofForSolidity` for the final root (each file is a few KB), plus an `etherscan` field holding the exact `RewardsMerkleClaim` tuple string to paste into `processClaim`. |

A proof file exists per earner, not per earner per root. Users never download the whole distribution or rebuild the tree in the browser.

**Redundant copies.** A GitHub release mirrors `root.json` and `claim-amounts.json`, so the proofs can be rebuilt if the bucket is ever lost. The per-earner files are not put in git, because their number is a poor fit for git and for GitHub Pages size limits.

**Claim page.** A static claim page is deployed through the existing docs GitHub Pages workflow (`.github/workflows/deploy-pages.yml`). For a connected wallet it:

1. Loads `root.json` and checks that `getDistributionRootAtIndex(rootIndex).root` matches on-chain.
2. Fetches the earner's proof file.
3. Reads `cumulativeClaimed(earner, token)` for each token leaf and **drops any token whose `cumulativeEarnings` is not greater than the amount already claimed** (otherwise the whole transaction reverts).
4. Shows the claimable amount per token, defaults `recipient` to the connected address, and sends `processClaim`.

It also supports claiming as the earner's `claimerFor` address.

**Etherscan and Safe paths.** Earners who prefer not to use the page, including multisig earners, can call `processClaim(claim, recipient)` on the `RewardsCoordinator` proxy directly using the `etherscan` tuple. Instructions must tell them to remove any token leaf they have already fully claimed, along with its matching `tokenIndices` and `tokenTreeProofs` entries, before submitting.

Once the artifacts are published and checked (Security Considerations), the root-posting infrastructure is shut down. The sidecar and its claim-proof API keep running, because the hosted EigenLayer app depends on them. They are shut down once replacement backend services for the app are in place.

## Behavior after this proposal

| Function | Behavior |
| :---- | :---- |
| `create*RewardsSubmission`, `createRewardsForAllEarners` | Revert (paused). |
| `submitRoot`, `disableRoot` | Revert (paused; `rewardsUpdater` set to `address(0)`). |
| `processClaim`, `processClaims` | Work against the final root (or any earlier active root) as today. |
| `setClaimerFor` | Works as today. |
| `setOperator*Split` | Revert (paused). |
| `getCurrentClaimableDistributionRoot` | Returns the final root permanently. |

No changes to contract source, interfaces, storage, or events are proposed.

# Rationale

**Why pause rather than upgrade?** All the needed controls already exist. Pausing submissions and root posting stops new obligations without changing code, needs no audit of new logic, and can be reversed through the unpauser if a future rewards system reuses the `RewardsCoordinator`. Unpausing requires the unpauser role, held by the Executor Multisig, so it needs Protocol Council approval.

**Why keep claims open forever?** Claims are pull-based and many earners claim rarely. A deadline would take earned funds from passive earners. Leaving bit 2 unpaused costs nothing operationally once proofs are published.

**Why publish only final-root proofs?** Because leaves are cumulative, one proof against the final root covers every reward an earner ever received. Proofs for older roots would add storage and confusion and claim nothing more.

**Why S3 for proofs and GitHub for the page?** The proof host doesn't need to be trusted, so it's chosen for durability, cost, and its ability to serve a very large number of small files. The claim page *does* need to be trusted, so it lives in a public, reviewable repository with a reproducible deploy. The GitHub release copy of the raw distribution ensures anyone can rebuild every proof if the bucket ever goes away.

**Why set T_end after every accepted submission ends?** It guarantees that every token sent to the `RewardsCoordinator` before T₀ is distributed. Since the contract has no recovery function, any earlier T_end would leave tokens stuck unless a later upgrade recovers them.

# Security Considerations

**Correctness of the final root.** The final root is the last word on every earner's balance. It can't be changed after it activates and bit 3 is paused. Before pausing bit 3:
* Recompute the root independently from `claim-amounts.json` with `eigenlayer-rewards-proofs` and confirm it matches on-chain.
* Check that cumulative amounts only increase for every `(earner, token)` pair compared with the previous root.
* Check that, for each token, the final cumulative total minus total `cumulativeClaimed` does not exceed the `RewardsCoordinator`'s balance of that token.

**Undistributed balances.** Some tokens will stay in the `RewardsCoordinator` and never be claimable: portions of submissions after T_end (if T_end is set earlier than the latest submission end), rounding dust, and rewards for earners filtered out of the tree. The contract can't return them; a later ELIP may propose an upgrade to recover them.

**Claim page trust and phishing.** A malicious or compromised page can't forge a valid proof, but it can set `recipient` to an attacker's address in a transaction the earner signs. Mitigations: the page source is public and the deploy is reproducible; the page always shows the recipient before signing; the docs list the single canonical URL; and the Etherscan/Safe path stays available as an alternative. Users should be warned that the final distribution makes an attractive phishing target.

**Tampered proof files.** A modified file produces a reverted transaction, because `_checkClaim` verifies against the on-chain root and `_processClaim` checks `msg.sender`. `root.json` includes the sha256 of `claim-amounts.json` so mirrors can be checked against each other.

**Static Etherscan tuples.** The `etherscan` tuple reflects the earner's full leaf set. If the earner has fully claimed any token since the final root, the tuple as published reverts with `EarningsNotGreaterThanClaimed`. This is a usability issue, not a safety issue, and the instructions must explain how to remove those entries.

**Earners that can't call `processClaim`.** Contract earners with no way to make arbitrary calls must already have a `claimerFor` set, or be able to set one. Operators and AVSs can set one through `setClaimerFor(earner, claimer)` using the `PermissionController`. This is unchanged from today, but it becomes permanent: no future root can move their rewards elsewhere. Before T₀, contract earners with unclaimed balances and no claimer set should be identified and contacted.

**Ordering of pauses.** Bit 3 must be paused only *after* the final root has activated and been verified. Pausing it earlier removes the ability to `disableRoot` a faulty final root. Bit 2 must never be set. `Pausable.pause(newPausedStatus)` takes the *full* bitmask, so each call must OR the new bits with the current `paused()` value:

* Stage 1 sets bits 0, 1, 4–11, which is mask `0xFF3`.
* Stage 3 adds bit 3, which makes the mask `0xFFB`.

**`pauseAll()` must not be used on the `RewardsCoordinator` at any point after the final root.** It would freeze claims, and only the unpauser could reverse it. The execution checklist must confirm `paused(2) == false` after each pause transaction.

**Reversibility.** All pauses can be reversed by the unpauser. A future ELIP could restart rewards by unpausing and restoring a `rewardsUpdater`. Because claims are cumulative, any future root would need to build on the final root's balances.

**Data durability.** If both the S3 bucket and the GitHub release are lost, proofs can still be rebuilt from on-chain events by re-running the open-source sidecar up to T_end. That's costly but possible.

# Impact Summary

## Stakers & Operators

No new rewards accrue after T_end. Everything earned up to T_end, including rewards never claimed from any earlier root, can be claimed in a single transaction at any time, with no deadline, through the claim page or Etherscan/Safe. The sidecar API and CLI proof generation stop working once the sidecar is shut down. Operator split changes are disabled.

## AVSs

AVSs can no longer submit rewards through the `RewardsCoordinator` after T₀. Submissions accepted before T₀ are paid in full. Any AVS rewarding operators or stakers after T₀ must do so outside EigenLayer core contracts. Slashing, allocation, and registration are unaffected.

## Incentives Committee and the `EmissionsController`

With inflationary incentives ended under [ELIP-021](./ELIP-021_Zero-EIGEN-Emissions.md) no later than T₀, the `EmissionsController` has nothing to submit. Any `EmissionsController` submission attempted after T₀ fails gracefully, and any EIGEN left in the controller is swept and burned under ELIP-021.

## Integrators (LRTs, custodians, dashboards)

Integrations that call the sidecar API for proofs or root data must switch, before the sidecar is shut down, to the published `claims/<earner>.json` files or rebuild proofs from `claim-amounts.json`. Monitoring that expects regular `DistributionRootSubmitted` events will see none after the final root.

# Action Plan

1. **Idea → Draft:** Publish this ELIP and a forum post. Gather feedback from AVSs, operators, LRTs, custodians, and the Incentives Committee.
2. **Implementation:**
   * Add a final-root export to the sidecar that writes `root.json`, `claim-amounts.json`, and per-earner proof files (including the `etherscan` tuple).
   * Build the claim page and deploy it through the docs Pages workflow.
   * Write the execution scripts for each pause, the `setRewardsUpdater(address(0))` call, and post-execution checks.
3. **Testnet (Sepolia, Hoodi):** Run the full sequence, including at least one end-to-end claim through each of the three paths (claim page, Etherscan, Safe), plus a partial-claim case.
4. **Review:** No contract source changes. Review covers the pause scripts, the export and proof generation, and the claim page (especially the recipient handling).
5. **Final → Protocol Council:** Move the forum post to `[FINAL]`. The Protocol Council evaluates within 10 days and publishes its decision.
6. **Mainnet execution:**
   * Announce T₀ and T_end.
   * Pause submissions and splits at T₀.
   * Post the final root at T_end, verify it, and wait for activation.
   * Pause bit 3 and clear `rewardsUpdater`, then confirm `paused(2) == false`.
   * Publish artifacts to S3 and the GitHub release, and launch the claim page.
   * Publish a Transparency Report with the final `rootIndex`, root, the artifact hashes, and the expected undistributed balances.
7. **Shutdown:** Shut down root posting once the artifacts are published and checked. Keep the sidecar and its API running until replacement backend services for the hosted app are in place, then shut them down. The period in which the sidecar API and the new artifacts both work serves as the overlap for integrations.
8. **Communications:** Update the rewards docs, the CLI release notes, and the integrator guides to point at the claim page and the S3 artifacts.

# References & Relevant Discussions

* [ELIP-001: Rewards v2](./ELIP-001.md)
* [ELIP-018: RETIRE — Retirement Enabling Terminal, Irreversible Restaking Exit](./ELIP-018_RETIRE.md)
* [ELIP-023: Native Restaking After Glamsterdam](./ELIP-023_Native-Restaking-After-Glamsterdam.md)
* [ELIP-021: Zero EIGEN Emissions](./ELIP-021_Zero-EIGEN-Emissions.md)
* [`RewardsCoordinator.sol`](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/src/contracts/core/RewardsCoordinator.sol), [`RewardsCoordinatorStorage.sol`](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/src/contracts/core/storage/RewardsCoordinatorStorage.sol), [RewardsCoordinator docs](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/docs/core/RewardsCoordinator.md)
* [EigenLayer Sidecar](https://github.com/Layr-Labs/sidecar)
* [eigenlayer-rewards-proofs](https://github.com/Layr-Labs/eigenlayer-rewards-proofs)
* [Protocol Council Charter](../protocol-council-charter.md)
* [Forum discussion: [DRAFT] ELIP-022: Final Rewards Root and Sidecar Deprecation](https://forum.eigenlayer.xyz/t/draft-elip-022-final-rewards-root-and-sidecar-deprecation/20586)
