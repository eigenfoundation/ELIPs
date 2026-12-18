# ELIP-018: RETIRE - Retirement Enabling Terminal, Irreversible Restaking Exit

| Author(s) | Created | Status | References | Discussions |
| :---- | :---- | :---- | :---- | :---- |
| [Matt Curtis](mailto:matt.curtis@eigenlabs.org) | 2026-07-10 | `draft` | [PR #1758](https://github.com/Layr-Labs/eigenlayer-contracts/pull/1758) (v1.14.1) | [Forum Discussion](https://forum.eigenlayer.xyz/t/draft-elip-018-retire-retirement-enabling-terminal-irreversible-restaking-exit/14844) |

---

> Readers who followed the previous draft of this ELIP (v1.14.0) can find a summary of what changed in [Changes From the Previous Draft](#changes-from-the-previous-draft).

# Executive Summary

`RETIRE` is an `EigenPod` upgrade that lets a Pod Owner **permanently and irreversibly disable restaking** on their pod via a new `disablePod` method on the `EigenPodManager`. Once disabled, the pod is retired from EigenLayer's share accounting: no new shares can be minted, all ETH the pod holds is treated as non-restaked and is fully sweepable, and [validator consolidation](#consolidation) to **any** target, including validators in other pods or outside EigenLayer entirely, becomes available to the owner.

This unlocks two capabilities that EigenPods have historically lacked: a way to **rotate the keys** controlling a pod's validators (by consolidating their balance into freshly-keyed validators) without exiting and re-entering the (presently multi-week) beacon-chain entry queue, and a **low-friction exit** from EigenLayer that does not require completing a final checkpoint.

`RETIRE` is part of ending support for restaking new native ETH via EigenPods on EigenLayer. It gives every Pod Owner a [permanent exit path](#a-permanent-execution-layer-exit-path) that runs entirely on the execution layer, does not depend on beacon chain proofs, and recovers all of the ETH a pod holds, so it keeps working after EigenLayer stops upgrading proof verification for new Ethereum forks.

Retirement is made safe at the protocol level. The upgrade indefinitely **pauses allocations and slashing for the beacon chain ETH strategy**, using a new per-strategy pause in the `AllocationManager`, set in the same governance transaction as the upgrade. Beacon chain ETH has never been allocated to or slashed by an operator set, so with the pause in place no pod's ETH can be owed to an AVS. That keeps retirement simple: a Pod Owner needs **zero deposit shares**, and each queued beacon-chain-ETH withdrawal must be beacon-only and **past the withdrawal delay**. No checkpoint is required, and a checkpoint left open at retirement is abandoned.

Retirement is **opt-in** and **irreversible**. This upgrade does not change the behavior of pods that never call `disablePod`, including in-pod consolidation; their behavior after the Glamsterdam fork is described in [Future Ethereum Upgrades (Glamsterdam)](#future-ethereum-upgrades-glamsterdam). No existing method signature changes. The upgrade adds:

* one new `EigenPodManager` method (`disablePod`) and pause flag (`PAUSED_DISABLE_POD`);
* two new `EigenPod` methods (`disableRestaking`, `withdrawDisabledPodETH`);
* one new `DelegationManager` method (`clearQueuedWithdrawalsForDisabledPod`);
* three new `AllocationManager` methods (`pause(IStrategy, uint8)`, `unpause(IStrategy, uint8)`, `paused(IStrategy, PauseAction)`).

The same release also makes one minor, unrelated improvement to the `EmissionsController`: a new `Burn` distribution type that burns its share of each epoch's emissions instead of distributing it. See [Additional Change: Emissions `Burn` Distribution Type](#additional-change-emissions-burn-distribution-type).

# Motivation

## Ending Support for Native Restaking

Native ETH restaking through EigenPods has seen low utilization relative to the cost of supporting it. Every Ethereum fork that changes the beacon chain's data structures requires an `EigenPod` upgrade to keep beacon chain proofs working, and the pod's proof-based accounting carries ongoing maintenance and security cost for a feature with low utilization. Eigen Labs therefore intends to end support for restaking new native ETH via EigenPods on EigenLayer:

* **Allocations and slashing for beacon chain ETH are paused indefinitely.** This ELIP pauses both in the upgrade transaction, so native ETH no longer provides slashable security to AVSs.
* **Beacon chain proof verification will not be upgraded for the Glamsterdam fork.** Proof-based pod functions are expected to stop working for beacon states after the fork.
* **The code that lets restakers exit remains maintained.** Existing Pod Owners keep a supported path to recover their ETH.

`RETIRE` is that exit path. It lets a Pod Owner leave EigenLayer permanently, recovering all of the ETH their pod holds without completing further checkpoints or relying on beacon chain proofs. It also answers long-standing requests from large native stakers for key rotation and a simpler way to withdraw stake that is no longer productive in EigenLayer.

[ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md) sets out how the standard `DelegationManager` withdrawal flow for beacon chain ETH behaves after the Glamsterdam fork. `RETIRE` does not depend on that proposal.

## Key Rotation and Exit

EigenPods are keyed to the staker address that creates them, deterministically via `CREATE2`. Unless a staker had the foresight to place a rekeyable contract in front of EigenLayer staking, **there is currently no mechanism to rotate the keys** controlling a pod's validators. For large staking providers this is a material operational gap: a provider with thousands of validators pointed at EOA-created pods — representing hundreds of millions of dollars of staked ETH — has no way to rekey short of exiting every validator and re-entering the beacon-chain entry queue. With the entry queue historically exceeding 50 days, that exit-and-re-enter path can cost millions of dollars in lost staking yield, purely to change a key.

More broadly, native ETH in EigenPods is the most illiquid and lowest-value-to-protocol capital locked in EigenLayer, and it is also the hardest to remove. Redistribution of native ETH without creating perverse incentives to abandon it to slashing on the beacon chain is difficult due to the unbounded nature of the withdrawal queue, and the same illiquidity is the chief barrier to native ETH leaving the protocol when restakers wish to exit. Fully exiting a pod today is onerous — requiring the restaker to exit the beacon chain entirely and choose between forgoing validation rewards for the escrow period by fully exiting the validators before queuing EigenLayer withdrawals, or completing additional checkpoints and withdrawals to handle rewards accrued during escrow.

[ELIP-009 (MOOCOW)](./ELIP-009.md) introduced execution-layer-triggerable validator consolidation, by which the balance of one validator (`source`) is transferred in its entirety to another (`target`). This is a promising mechanism to transfer the ownership of a validator; however, the accounting mechanisms of the pod require the `target` to have verified withdrawal credentials pointed at the **same** pod — the sole barrier preventing consolidation to validators in other pods or outside EigenLayer. That check exists to keep **restaked** assets in the pod's custody.

The root cause of all of these pain points is the pod's share accounting. So long as any assets entering the EigenPod must be considered for possible beacon-chain or EigenLayer slashing, stringent accounting checks must remain in place to ensure that penalties can be properly applied. However, assets that have completed the escrow period and are ready to withdraw are no longer considered restaked, and no longer subject to modification by slashing on the beacon chain or EigenLayer. As a result, it is already possible for an EigenPod to enter a state in which it is not actively participating in EigenLayer, yet the stringent accounting checks remain in place.

`RETIRE` resolves these pain points by introducing a **terminal state**. A Pod Owner who has fully withdrawn may set a permanent `restakingDisabled` flag that turns off share minting forever; once set, the pod no longer needs to track the provenance of ETH entering it and merely acts as a passthrough giving the owner custodial access to their funds. With share minting permanently off, consolidation to arbitrary targets becomes safe, enabling both key rotation (consolidate into freshly-keyed validators) and a clean exit (sweep the pod directly).

# Features & Specification

## Overview

The feature has two parts:

1. **Per-strategy pausing** in the `AllocationManager`, used at upgrade to pause allocations and slashing for the beacon chain ETH strategy. This is what makes beacon chain ETH safe to release from EigenLayer custody.
2. **A single irreversible flag**, `restakingDisabled`, on the `EigenPod`. A Pod Owner triggers the transition by calling `disablePod` on the `EigenPodManager`, which checks the staker-level preconditions and then, atomically:
   1. Sets the pod's `restakingDisabled` flag via `EigenPod.disableRestaking`. This freezes all share-minting entry points (`verifyWithdrawalCredentials`, `startCheckpoint`, `verifyStaleBalance`, `verifyCheckpointProofs`, `stake`) and the standard beacon-chain-ETH withdrawal path (`withdrawRestakedBeaconChainETH`).
   2. Checks and clears the Pod Owner's now-uncompletable queued beacon-chain-ETH withdrawals from the `DelegationManager` via `clearQueuedWithdrawalsForDisabledPod`.

From then on, the pod's ETH is recovered through `withdrawDisabledPodETH`, a direct sweep of the pod's entire ETH balance that bypasses the `DelegationManager` withdrawal queue. The owner can also consolidate the pod's validators to any target.

## Per-Strategy Pausing (`AllocationManager`)

In addition to the contract-wide flags it inherits from `Pausable`, the `AllocationManager` can pause allocations and slashing **for a single strategy**:

```solidity
enum PauseAction {
    ALLOCATION, // bit 0
    SLASHING    // bit 1
}

/// @notice Pauses actions for a single strategy. Callable only by a pauser.
/// @dev Mirrors `Pausable.pause`: `flag` must keep every bit already set, and may not exceed 3.
function pause(IStrategy strategy, uint8 flag) external;

/// @notice Unpauses actions for a single strategy. Callable only by the unpauser.
/// @dev Mirrors `Pausable.unpause`: `flag` may only clear bits that are currently set.
function unpause(IStrategy strategy, uint8 flag) external;

/// @notice Returns true if `action` is paused for `strategy`. Implemented in `AllocationManagerView`.
function paused(IStrategy strategy, PauseAction action) external view returns (bool);
```

| Flag | Effect for the strategy |
| :---- | :---- |
| `1` | New allocation increases revert with `StrategyAllocationsPaused`. Deallocations still work. An increase queued **before** the pause still takes effect after the operator's allocation delay. |
| `2` | `slashOperator` skips the strategy: nothing is slashed, burned or redistributed for it, and its entries in the returned `wadSlashed` and `shares` arrays are `0`. Other strategies in the same call are still slashed. `StrategySlashingSkipped` is emitted when the operator had a current allocation in the strategy; with nothing allocated the strategy is skipped silently, as before. A later unpause does **not** re-apply a skipped slash. |
| `3` | Both. |

As with the contract-wide flags, any pauser in the `PauserRegistry` may add bits, and only the unpauser may clear them. The contract-wide flags still apply on top: if `PAUSED_MODIFY_ALLOCATIONS` or `PAUSED_OPERATOR_SLASHING` is set, the corresponding functions revert for every strategy.

**Slashable-stake views are not affected.** `getAllocatedStake` and `getMinimumSlashableStake` keep reporting a slashing-paused strategy's allocations as slashable. Consumers that weight operators by slashable stake should check `paused(strategy, PauseAction.SLASHING)` themselves.

**Pausing allocations does not freeze allocated stake.** The allocation flag blocks only new allocation increases through `modifyAllocations`. A strategy's allocated stake can still grow through increases queued before the pause, operators registering for operator sets they already hold allocations to, AVSs adding the strategy to an operator set, and new deposits or delegations to operators with existing allocations. With slashing also paused, none of that stake is slashable.

### Beacon Chain ETH Strategy Pause at Upgrade

The v1.14.1 upgrade batch, executed by the Executor multisig through the timelock, calls `AllocationManager.pause(beaconChainETHStrategy, 3)` **immediately after the `AllocationManager` upgrade and before the `EigenPodManager` and `EigenPod` upgrades**. `disablePod` therefore never goes live while beacon chain ETH can still be allocated or slashed. The upgrade scripts check that both bits are set for `0xbeaC0eeEeeeeEEeEeEEEEeeEEeEeeeEeeEEBEaC0` and that no other strategy (for example, the EIGEN strategy) is paused.

## EigenPod Disable Preconditions

`disablePod` itself checks only staker-level state. The per-withdrawal checks are enforced by the `DelegationManager` as it clears each withdrawal, so the queue is read only once:

1. The caller MUST have a deployed pod (`EigenPodDoesNotExist`).
2. The Pod Owner MUST have exactly zero deposit shares in the `EigenPodManager` (`DepositSharesNotZero`). Negative share balances are rejected too. The owner gets to zero by queuing withdrawals of all previously checkpointed shares.
3. The pod MUST NOT already be disabled (`RestakingDisabled`, enforced by `EigenPod.disableRestaking`), and `PAUSED_DISABLE_POD` MUST NOT be set.
4. Every queued withdrawal that includes the beacon-chain-ETH strategy MUST be pure beacon-chain ETH (`MixedWithdrawalNotClearable`) and MUST be past the withdrawal delay, `block.number > startBlock + MIN_WITHDRAWAL_DELAY_BLOCKS` (`WithdrawalDelayNotElapsed`). Both are enforced by `DelegationManager.clearQueuedWithdrawalsForDisabledPod`.

### Open Checkpoints Are Abandoned

A pod may be disabled with a checkpoint in progress. Once disabled, `verifyCheckpointProofs` reverts (`RestakingDisabled`), so that checkpoint can never be completed. Its balance changes are never applied to shares or to the beacon chain slashing factor. Nothing is lost: the pod mints no shares after retirement, and all ETH the pod holds or later receives is recovered through `withdrawDisabledPodETH`.

### Limitation: Legacy Queued Withdrawals

`clearQueuedWithdrawalsForDisabledPod` operates on the withdrawals enumerated in `_stakerQueuedWithdrawalRoots`. Beacon-chain-ETH withdrawals queued before the v1.0 slashing release are tracked only in the legacy `pendingWithdrawals` mapping, so they are neither checked nor cleared at retirement, and an outstanding legacy withdrawal does not block `disablePod`. After retirement such an entry can never be completed — both completion paths revert with `RestakingDisabled` — but the underlying ETH is still recoverable through the pod sweep. Any other tokens queued in the same legacy withdrawal cannot be recovered, because the whole withdrawal can no longer be completed. Stakers should complete any legacy withdrawal before retiring. This is required to recover other tokens queued in it, and otherwise the legacy entry remains in `pendingWithdrawals` as a permanently uncompletable record.

## Core Functionality

### Permanent Disablement (`disablePod`)

```solidity
/// @notice Permanently disables restaking for the caller's pod. The caller MUST have no deposit shares.
/// @dev The DelegationManager clears the caller's queued beacon chain ETH withdrawals and reverts with
/// `MixedWithdrawalNotClearable` or `WithdrawalDelayNotElapsed` if one also holds another strategy or is
/// still slashable.
/// @dev The pod's balance and any open checkpoint are not checked. Safety relies on slashing being
/// paused for the beacon chain ETH strategy in the AllocationManager.
function disablePod() external; // EigenPodManager
```

Checks that the caller has a pod and zero deposit shares, then calls `EigenPod.disableRestaking` and `DelegationManager.clearQueuedWithdrawalsForDisabledPod`, and emits `PodRestakingDisabled(podOwner, pod)`. The flag can never be cleared. `disablePod` is guarded by the `PAUSED_DISABLE_POD` pause flag and is `nonReentrant`.

```solidity
/// @notice Permanently disables restaking for this pod. Callable only by the EigenPodManager.
function disableRestaking() external; // EigenPod
```

Sets `restakingDisabled = true` and emits `RestakingPermanentlyDisabled()`. Reverts if the pod is already disabled (`RestakingDisabled`). A checkpoint open at this point can never be completed. This method is `onlyEigenPodManager`; the Pod Owner reaches it only through `disablePod`.

### Queue Cleanup (`clearQueuedWithdrawalsForDisabledPod`)

```solidity
/// @notice Clears queued beacon-chain withdrawals for a staker whose pod has been disabled.
/// @dev Callable only by the EigenPodManager.
function clearQueuedWithdrawalsForDisabledPod(address staker) external; // DelegationManager
```

Invoked by `disablePod` directly on the `DelegationManager` (`onlyEigenPodManager`, `nonReentrant`). For each of the staker's queued withdrawals:

* **No beacon-chain ETH:** left untouched and still completable through the `StrategyManager`.
* **Beacon-chain ETH together with another strategy:** reverts with `MixedWithdrawalNotClearable`, so non-beacon value is never stranded.
* **Pure beacon-chain ETH:** reverts with `WithdrawalDelayNotElapsed` if `block.number <= startBlock + MIN_WITHDRAWAL_DELAY_BLOCKS`. Otherwise the entry is removed from `_stakerQueuedWithdrawalRoots`, `_queuedWithdrawals` and `pendingWithdrawals`, and `QueuedWithdrawalClearedForDisabledPod(withdrawalRoot)` is emitted.

Deposit shares and operator delegation were already decremented at queue time, so **no shares are re-credited and no delegation is changed**. Only the now-uncompletable entries are removed.

### Disabled-Pod Sweep (`withdrawDisabledPodETH`)

```solidity
/// @notice Withdraws all ETH held by a disabled pod to `recipient`.
/// @dev Callable only by the Pod Owner once `restakingDisabled` is true.
function withdrawDisabledPodETH(address recipient) external; // EigenPod
```

Transfers the pod's **entire** ETH balance (`address(this).balance`) to `recipient` and emits `DisabledPodETHWithdrawn(recipient, amountWei)`. Requires `restakingDisabled` (`RestakingNotDisabled`) and a non-zero recipient (`InputAddressZero`). It is guarded by the `PAUSED_NON_PROOF_WITHDRAWALS` pause flag and is `nonReentrant`. This is the exit path for ETH arriving at a disabled pod (validator exits, partial withdrawals, consolidation targets pointed back at the pod, dust, direct sends), since checkpoints are locked and shares cannot be minted. Each call sends whatever the pod holds at that moment, so the owner can sweep as ETH arrives or wait and sweep everything at once. The standard `withdrawRestakedBeaconChainETH` path reverts (`RestakingDisabled`) once disabled, so `restakedExecutionLayerGwei` becomes inert and the full balance is recoverable only through this sweep.

### Consolidation

`requestConsolidation` remains callable by the Pod Owner or the Proof Submitter, with behavior depending on the pod's state:

| Pod state | Target `ACTIVE` in this pod | Target not `ACTIVE` in this pod |
| :---- | :---- | :---- |
| Restaking (not disabled) | Owner or Proof Submitter — unchanged from ELIP-009 | Reverts (`ValidatorNotActiveInPod`) — unchanged from ELIP-009 |
| Retired (disabled) | Owner or Proof Submitter | **Pod Owner only** (`OnlyEigenPodOwner` for the Proof Submitter) |

On a retired pod the owner may consolidate to any target validator — including one in another pod or outside EigenLayer entirely — because a disabled pod mints no shares, so there is no accounting invariant for a target check to protect. Both forms of EIP-7251 request are covered: standard consolidations (`srcPubkey != targetPubkey`) and switch-to-compounding requests (`srcPubkey == targetPubkey`). EIP-7251 itself still restricts the *source* to validators whose withdrawal credentials are this pod.

### Withdrawal Requests

`requestWithdrawal` is unchanged in access (Pod Owner or Proof Submitter). On a disabled pod it skips the "validator MUST be `ACTIVE`" check, so the owner can exit validators that were never verified to the pod.

## Process Flow: Key Rotation

The motivating workflow — rotating the keys controlling a pod's validators without exiting the beacon chain — proceeds as follows:

1. Create new beacon-chain target validators with the desired withdrawal credentials.
2. Queue EigenLayer withdrawals of all of the Pod Owner's beacon-chain-ETH deposit shares, bringing deposit shares to zero. No fresh checkpoint is required.
3. Wait for the EigenLayer escrow period (`minWithdrawalDelayBlocks`) to elapse.
4. Call `disablePod` on the `EigenPodManager`.
5. Submit consolidation requests (via `requestConsolidation`, as the Pod Owner) to transfer balance from the pod's validators into the newly-keyed validators.
6. Sweep any ETH that arrives in the pod to the owner via `withdrawDisabledPodETH`.

This lets a restaker fully exit the current pod **without completing any further checkpoints**, avoiding both the lost yield of the exit-and-re-enter path and the "restaked dust" of the conventional exit ordering.

## Process Flow: Exit Without a Final Checkpoint

The second motivating workflow — fully exiting a pod and recovering its ETH without completing a final checkpoint — proceeds as follows:

1. Queue EigenLayer withdrawals of all of the Pod Owner's beacon-chain-ETH deposit shares, bringing deposit shares to zero.
2. Wait for the EigenLayer escrow period (`minWithdrawalDelayBlocks`) to elapse.
3. Call `disablePod` on the `EigenPodManager`.
4. Broadcast full-exit requests for the pod's validators (via `requestWithdrawal`), so their balances flow back to the pod as they exit the beacon chain.
5. Sweep the pod's balance to the owner via `withdrawDisabledPodETH`. The owner can sweep as exited balances (and any partial-withdrawal or consolidation ETH) arrive, or wait until every validator has exited and sweep once.

### Why This Is Better Than the Conventional Exit

Under the conventional exit ordering, a restaker exiting a pod must reconcile beacon-chain withdrawals with EigenLayer's checkpoint-based share accounting, and faces an awkward choice:

* **Exit validators first, then queue EigenLayer withdrawals.** The restaker forgoes validation rewards for the full escrow period, since the validators are already off the beacon chain before the EigenLayer withdrawal can even be queued.
* **Queue EigenLayer withdrawals against the last checkpoint, then exit validators.** Rewards accrued between the last checkpoint and the validator exit land in the pod as **"restaked dust"** — ETH that is credited as new shares on the next checkpoint. Recovering it requires completing *additional* checkpoints and queuing *further* withdrawals, each carrying its own escrow period and additional gas costs.

`RETIRE` collapses this into a single terminal transition. Once the pod is disabled, checkpoints are frozen and no further shares can ever be minted, so any ETH arriving after disablement — late validator exits, skimmed rewards, consolidation targets pointed back at the pod — is **not** restaked dust; it is plain, immediately-sweepable balance. The restaker:

* completes **no further checkpoints** after the single queued withdrawal clears escrow;
* incurs the escrow period **once**, rather than repeatedly chasing residual rewards;
* keeps validators earning on the beacon chain right up until they choose to exit them, rather than idling them to avoid dust; and
* recovers *all* pod ETH — including amounts that would otherwise have been trapped as restaked dust — through the direct `withdrawDisabledPodETH` sweep.

## Additional Change: Emissions `Burn` Distribution Type

The v1.14.1 release also includes a small `EmissionsController` change that is unrelated to pod retirement. It is described here so that it is covered by an ELIP before the release is queued.

`DistributionType` gains a new value, `Burn`, appended after the existing values so that their encoding is unchanged:

```solidity
enum DistributionType {
    Disabled,
    RewardsForAllEarners,
    OperatorSetTotalStake,
    OperatorSetUniqueStake,
    EigenDA,
    Manual,
    Burn
}
```

A `Burn` distribution's share of each epoch's emissions is permanently removed from supply instead of being distributed. When `pressButton()` processes it, the `EmissionsController` unwraps that share of EIGEN back into bEIGEN and burns it:

```solidity
if (distribution.distributionType == DistributionType.Burn) {
    // Unwrap the EIGEN allotment back into bEIGEN, then burn it.
    EIGEN.unwrap(totalAmount);
    BACKING_EIGEN.burn(totalAmount);
    success = true;
}
```

* **Configuration.** As for every other distribution type, only the Incentives Committee can add or update a `Burn` distribution, through `addDistribution` and `updateDistribution`. Like `Manual` distributions, a `Burn` distribution needs no rewards submissions (`strategiesAndMultipliers` may be empty).
* **Limits.** A `Burn` distribution's weight counts toward `MAX_TOTAL_WEIGHT` like any other, so the Committee can burn at most the epoch's full emissions, never more. Nothing already distributed, held by the `EmissionsController` or held elsewhere is affected.
* **Effect on supply.** The share of emissions routed to a `Burn` distribution is minted and burned in the same call, so it adds nothing to EIGEN or bEIGEN supply. The weekly mint (`EMISSIONS_INFLATION_RATE`) is unchanged; a `Burn` distribution lowers *net* emissions only.
* **No other changes.** Existing distribution types, the mint, `sweep()` and the pause flags behave as before.

This gives the Incentives Committee an on-chain, verifiable way to lower net emissions under its existing mandate in [ELIP-012](./ELIP-012.md), rather than withholding distributions off-chain. Any change to the weekly mint itself still requires a separate ELIP.

# Rationale

## Irreversibility

Disablement is permanent by design. A reversible flag would allow a Pod Owner to toggle around the frozen-accounting guarantees — for example, disabling to consolidate validator balance out of the pod, then re-enabling to mint shares against balance redirected back in. Making the flag write-once (enforced by the `RestakingDisabled` guard in `disableRestaking`) removes that entire class of state-toggling attack and lets every downstream guarantee assume the pod never re-enters an active state.

## A Permanent Execution-Layer Exit Path

Retirement is designed so that a Pod Owner's ability to leave EigenLayer and recover their ETH does not depend on anything that needs ongoing maintenance. Every step runs on the execution layer:

* Queuing withdrawals and calling `disablePod` read only EigenLayer contract state.
* Validators are exited with EIP-7002 withdrawal requests (`requestWithdrawal`), or moved with EIP-7251 consolidation requests (`requestConsolidation`). Both are submitted by the pod itself as the validators' withdrawal address, so neither needs the validator's signing key. This works even if keys are lost or a node operator is uncooperative.
* Beacon chain withdrawals arrive in the pod automatically, and `withdrawDisabledPodETH` sends the pod's balance to the owner.

None of these steps verifies a beacon chain proof, reads beacon block roots through EIP-4788, or depends on the `proofTimestampSetter`. Retirement therefore needs no upgrade when a fork changes the beacon chain's data structures, and it is unaffected by the decision not to upgrade proof verification for the Glamsterdam fork. It also reaches ETH that the share-based withdrawal flow cannot: rewards earned since the last checkpoint, validators that were never verified, and ETH sent directly to the pod.

This is what allows EigenLayer to end support for native restaking without stranding anyone. Proof-based accounting can be left to age out with future forks, while every Pod Owner keeps a working path to recover all of their ETH.

The remaining dependencies are narrow:

* **The EIP-7002 and EIP-7251 predeploys.** `requestWithdrawal` and `requestConsolidation` would need an update only if a future fork changed their interfaces. Even then, a validator can always be exited with a voluntary exit signed by its key, after which its balance is withdrawn to the pod and can be swept.
* **Emergency pause flags.** Governance can pause `disablePod` (`PAUSED_DISABLE_POD`), withdrawal and consolidation requests (`PAUSED_WITHDRAWAL_REQUESTS`, `PAUSED_CONSOLIDATIONS`), and the sweep (`PAUSED_NON_PROOF_WITHDRAWALS`). These flags exist for incident response, not as part of normal operation.

## Why Pausing Beacon Chain ETH Slashing Makes Retirement Safe

When a pod is retired, the owner gains direct custody of every wei the pod holds or later receives. That is safe only if none of that ETH is owed to anyone else. Beacon-chain slashing needs no special handling: it settles on the beacon chain itself, so a slashed validator simply delivers less ETH to the pod, and the owner sweeps only what actually arrives. EigenLayer (AVS) slashing is different. When beacon-chain-ETH shares are AVS-slashed, the slashed amount is recorded in `EigenPodManager.burnableETHShares` but is never removed from the pod, so an AVS-slashed pod holds more ETH than its owner is owed.

The normal accounting and withdrawal flow already handles this. Checkpoints prove the pod's beacon chain balance and credit it as shares. An AVS slash lowers the operator's slashing factor, so a queued withdrawal completes for only the slashing-adjusted amount, and the owner can withdraw only ETH that checkpoints have credited. The slashed remainder never leaves the pod. Retirement bypasses that flow: the owner sweeps the pod's entire balance, whatever its checkpoint state. Keeping the same protection at retirement would mean re-running that flow's checks at the moment of disablement — completing a fresh checkpoint, and confirming the pod's balance does not exceed the slashing-adjusted value of its queued withdrawals. That would block pods with an open checkpoint or any slashing history, and would constrain consolidation on active pods so it could not disturb the balance being checked.

`RETIRE` instead removes the risk at its source: beacon chain ETH cannot be slashed by an AVS, and no new allocations to it can be made. With no AVS slash possible, a pod's ETH is never owed to anyone but its owner, and no pod-level balance check is needed. This is sound only because **beacon chain ETH has never been allocated to or slashed by any operator set**, so there is no historical un-burned slash for retirement to release. That fact should be re-confirmed on each network immediately before the upgrade executes (see [Security Considerations](#security-considerations)).

Pausing **allocations** as well as slashing is deliberate. With slashing paused, any beacon-chain-ETH allocation would show as slashable stake in `getAllocatedStake` and `getMinimumSlashableStake` while providing no actual security. Pausing allocation increases stops that misleading stake from being created. Deallocations remain open, so any operator can wind down an allocation it already holds.

## Withdrawal Delay as the Remaining Per-Withdrawal Check

Each queued beacon-chain-ETH withdrawal must still be past the withdrawal delay before it is cleared. This keeps retirement aligned with the normal withdrawal flow, which never releases funds while they are still in escrow.

## Inert REL and Full-Balance Sweep

In the standard `DelegationManager` withdrawal path, beacon-chain-ETH withdrawals are completed against the pod's `restakedExecutionLayerGwei` (REL) via `withdrawRestakedBeaconChainETH`. Once the pod is disabled, that method reverts, so REL can neither be increased (checkpoints are frozen) nor drawn down through the standard path — it becomes inert. Recovery is routed entirely through `withdrawDisabledPodETH`, which sweeps the pod's **entire** ETH balance in one call.

Each `EigenPod` is deployed by, and holds only the ETH of, its own owner, and it can only ever transfer its own balance. A sweep therefore cannot draw on another staker's funds or on any shared pool, and the owner can never receive more than their pod holds, regardless of how the pod's queued withdrawals are handled. The only part of that balance that could be owed to someone else is ETH an AVS has slashed, which the beacon chain ETH slashing pause rules out.

## Queue Cleanup vs. Inert Withdrawals

Once `addShares` is blocked and the standard token path reverts for a disabled pod, any queued beacon-chain-ETH withdrawal becomes completable by neither path (tokens nor shares). Clearing is therefore **mandatory** and performed atomically within `disablePod`, because a "pending but permanently uncompletable" entry is a standing invariant violation that pollutes queue views and off-chain indexers. Clearing re-credits nothing (shares and delegation were decremented at queue time); the value is recovered via the sweep or validator consolidations. Because the cleared entries are deleted and never paid, a queued amount that overstates the pod's true value (for example, because of beacon-chain slashing not yet reflected in a checkpoint) can never be paid out.

`clearQueuedWithdrawalsForDisabledPod` iterates over the staker's full list of queued withdrawals, which is in principle unbounded. In practice this does not prevent disablement: the list only grows through explicit `queueWithdrawals` calls by the staker, each of which costs gas, so reaching a length that would exhaust the block gas limit is neither cheap nor accidental. A staker who has spread their withdrawals across an impractically large number of entries can complete some of them before disabling: as tokens where the pod holds enough ETH, or otherwise as shares, re-queued as a single withdrawal.

## Rejecting Mixed-Strategy Withdrawals

A withdrawal bundling the beacon-chain-ETH strategy with another strategy in a single `Withdrawal` cannot be safely handled at disable: completing it would revert on the frozen beacon-chain-ETH leg, trapping the other leg, whose value cannot be recovered from the pod. Such withdrawals are only producible by calling `queueWithdrawals` directly with multiple strategies in one parameter — `undelegate`/`redelegate` always queue one withdrawal per strategy — and none currently exist on mainnet. Clearing therefore reverts on them (`MixedWithdrawalNotClearable`), requiring the owner to complete them first.

## Consolidation on Active Pods Is Unchanged

`RETIRE` widens consolidation only for retired pods. On an actively restaking pod, the target must still be `ACTIVE` in the same pod, exactly as in ELIP-009, so restaked balance stays in the pod and is accounted for by later checkpoints. Because beacon chain ETH is not slashable and retirement does not read the pod's checkpoint balance, an in-flight consolidation on an active pod has no bearing on retirement's safety. Integrations that rely on in-pod consolidation keep working unchanged.

## Owner-Only External Consolidation

On a retired pod, consolidation to a target **outside** the pod's verified validators is restricted to the Pod Owner. The Proof Submitter — a secondary hot-wallet address able to submit proofs and withdrawal requests on the owner's behalf — cannot direct balance to an arbitrary external validator. Extending the power to move value out of the pod entirely to a delegated key would meaningfully expand the trust placed in it.

The Proof Submitter can still consolidate into validators marked `ACTIVE` in the pod. Because a retired pod never checkpoints again, that status is frozen and may be out of date: a validator marked `ACTIVE` may since have exited, or been consolidated away. A validator's withdrawal credentials can only change from `0x01` to `0x02` at the same address, so every `ACTIVE` target still withdraws to this pod. Under EIP-7251, the beacon chain ignores a consolidation request whose target has exited or initiated an exit (only the request fee is spent). If the target exits after the request is accepted, the consolidated balance is credited to the target and then withdrawn to its credentials — the pod — where the owner can sweep it.

**This does not stop a Proof Submitter from moving value out of a retired pod.** On a retired pod, an `ACTIVE` validator is not guaranteed to keep its balance in the pod, because the Pod Owner can consolidate it to an external target. A Proof Submitter that sees the owner request an external consolidation of validator `B` can front-run it with a request consolidating another of the pod's validators into `B`. If the beacon chain processes that request first, the owner's external consolidation of `B` carries both balances out of the pod.

The Proof Submitter is a key the Pod Owner chose to trust, and the owner can remove it at any time with `setProofSubmitter(address(0))`. **Pod Owners who do not fully trust their Proof Submitter should remove it before retiring a pod, and in any case before requesting a consolidation to an external target.**

## Updates to Existing Functionality

### Enhanced Event System

* `PodRestakingDisabled(podOwner, pod)` — emitted by the `EigenPodManager` when a pod is disabled.
* `RestakingPermanentlyDisabled()` — emitted by the `EigenPod` when its flag is set.
* `DisabledPodETHWithdrawn(recipient, amountWei)` — emitted on a disabled-pod sweep.
* `QueuedWithdrawalClearedForDisabledPod(withdrawalRoot)` — emitted by the `DelegationManager` per cleared queue entry.
* `StrategyPauseStatusSet(account, strategy, flag)` — emitted by the `AllocationManager` whenever a strategy's pause flag is set (including when the new flag equals the current one).
* `StrategySlashingSkipped(operator, operatorSet, strategy)` — emitted by the `AllocationManager` when `slashOperator` skips a strategy whose slashing is paused and the operator had a current allocation in it.

### Errors

* New: `EigenPodDoesNotExist`, `DepositSharesNotZero`, `RestakingDisabled` (`EigenPodManager`); `RestakingDisabled`, `RestakingNotDisabled` (`EigenPod`); `MixedWithdrawalNotClearable` (`DelegationManager`); `StrategyAllocationsPaused` (`AllocationManager`). `WithdrawalDelayNotElapsed` is reused by `clearQueuedWithdrawalsForDisabledPod`.

### Storage & Method Changes

* New `AllocationManager` storage `mapping(IStrategy => uint8) _strategyPaused`, taking one slot from the gap (`AllocationManagerStorage.__gap` 33 → 32).
* New `EigenPod` storage flag `restakingDisabled` (write-once). It packs into the existing `proofSubmitter` slot and consumes no new storage slot; `EigenPodStorage.__gap` is unchanged at 35.
* New `EigenPodManager` pause flag `PAUSED_DISABLE_POD` (index 11).
* `AllocationManager.modifyAllocations` reverts (`StrategyAllocationsPaused`) on an increase to a strategy whose allocations are paused. `slashOperator` skips strategies whose slashing is paused.
* `requestConsolidation` is unchanged on active pods. On a disabled pod the `ACTIVE`-target check is waived for the Pod Owner only.
* `requestWithdrawal` skips the `ACTIVE`-validator check on a disabled pod; access is unchanged.
* `verifyWithdrawalCredentials`, `startCheckpoint`, `verifyStaleBalance`, `verifyCheckpointProofs`, `stake`, and `withdrawRestakedBeaconChainETH` revert (`RestakingDisabled`) for a disabled pod.
* `EigenPodManager.addShares` reverts (`RestakingDisabled`) for a disabled pod.
* `EmissionsController`: new `DistributionType.Burn` value, appended to the enum. No storage layout changes.

## Compatibility & Integration

### Backwards Compatibility

Retirement is opt-in via an explicit owner call, no existing method signature changes, and the new errors and events are additive. **This upgrade does not change the behavior of pods that never retire**, including in-pod consolidation. After the Glamsterdam fork, proof-based pod functions are expected to stop working; see [Future Ethereum Upgrades (Glamsterdam)](#future-ethereum-upgrades-glamsterdam).

The beacon chain ETH strategy pause is a behavioral change for operators and AVSs:

* `modifyAllocations` reverts on any increase in beacon-chain-ETH magnitude. Deallocations still work.
* `slashOperator` silently slashes nothing for beacon chain ETH (emitting `StrategySlashingSkipped` where the operator had an allocation), while still slashing the other strategies in the same call.
* Slashable-stake views still report beacon-chain-ETH allocations as slashable. AVSs that weight operators by slashable stake should exclude strategies for which `paused(strategy, PauseAction.SLASHING)` is true.

### Forwards Compatibility

The retirement path **does not itself check** that beacon-chain-ETH slashing is paused — it relies on the pause being in place. If beacon chain ETH became slashable again, an AVS slash would be recorded in `burnableETHShares` without reducing the pod's balance. A slashed owner could then retire — clearing the slashed queued withdrawal — and sweep or consolidate out the full, unslashed balance, recovering ETH that was owed to the AVS. Any future proposal to make beacon chain ETH slashable again must therefore first add a mechanism to remove slashed shares from an `EigenPod`'s balance, add a pod-level balance check to `disablePod`, or pause `PAUSED_DISABLE_POD`.

The per-strategy pause is general-purpose and can be applied to other strategies through the same pauser/unpauser roles.

The new `Burn` value is appended to `DistributionType`, so existing values keep their encoding. Off-chain tooling that decodes distributions should accept the new value (`6`).

### Future Ethereum Upgrades (Glamsterdam)

The Glamsterdam hard fork, headlined by enshrined proposer-builder separation (EIP-7732), is expected to change beacon chain data structures. Past forks that changed the beacon state layout (most recently Pectra) broke EigenPod proof verification and required an `EigenPod` upgrade and a new fork timestamp from the `proofTimestampSetter`.

As part of ending support for native restaking, **EigenLayer will not upgrade beacon chain proof verification for Glamsterdam**. After the fork, proof-based functions (`verifyWithdrawalCredentials`, checkpoint proofs, `verifyStaleBalance`) are expected to stop working against post-fork beacon states. Validators that are not verified before the fork can never be credited as shares, and ETH in a pod that has not been credited as shares can be recovered only by retiring the pod. [ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md) sets out how the standard `DelegationManager` withdrawal flow for beacon chain ETH behaves after the fork.

The retirement flow does not depend on beacon chain proofs, so it remains available after the fork and still recovers all of a pod's ETH; see [A Permanent Execution-Layer Exit Path](#a-permanent-execution-layer-exit-path).

# Security Considerations

## Protocol Security

* **Risk:** A retired pod could be used to evade AVS slashing — e.g. retire, sweep or consolidate the pod's ETH out, and abandon a slashed queued claim.

  * **Mitigation:** Slashing (and allocation increases) for the beacon chain ETH strategy is paused in the same governance transaction that ships `disablePod`, ordered before the `EigenPodManager` and `EigenPod` upgrades, so `disablePod` is never live while beacon chain ETH can be slashed. Beacon chain ETH has never been allocated or slashed, so no un-burned historical slash exists to release. **Before execution**, governance should re-confirm on each network that `burnableETHShares` is zero and that no operator holds a beacon-chain-ETH allocation.


* **Risk:** The beacon-chain-ETH slashing pause is later lifted while `disablePod` remains live.

  * **Mitigation:** Unpausing requires the unpauser role, which is held by governance. As set out in [Forwards Compatibility](#forwards-compatibility), unpausing must be paired with a pod-level control or a pause of `PAUSED_DISABLE_POD`. A skipped slash is never re-applied after an unpause, so the pause window cannot be "caught up" retroactively.


* **Risk:** Any pauser can now pause slashing for any individual strategy, which is a new emergency lever over the protocol's slashing guarantees.

  * **Mitigation:** This matches the existing contract-wide `PAUSED_OPERATOR_SLASHING` flag, which already lets a pauser stop all slashing; the per-strategy flag is strictly narrower. Pauses can only add bits, and only the unpauser can clear them. Every change emits `StrategyPauseStatusSet` for monitoring.


* **Risk:** Slashable-stake views (`getAllocatedStake`, `getMinimumSlashableStake`) overstate security for a slashing-paused strategy.

  * **Mitigation:** Slashing is paused alongside allocations, so beacon chain ETH stake that views report as slashable cannot actually be slashed. Pausing allocations blocks new allocation increases, but allocated stake can still grow by other routes (see [Per-Strategy Pausing](#per-strategy-pausing-allocationmanager)). AVSs should check `paused(strategy, PauseAction.SLASHING)`; the behavior is documented in the `AllocationManager` specification.


* **Risk:** Retiring with an unreconciled beacon-chain balance (a stale checkpoint, an open checkpoint, or beacon-chain slashing not yet checkpointed) could let the owner recover more than they are owed.

  * **Mitigation:** The owner recovers only ETH the pod actually holds or receives, which already reflects beacon-chain slashing. The owner's queued withdrawals are deleted rather than paid, so an overstated queued amount never pays out. With AVS slashing paused, none of the pod's ETH is owed to anyone else.


* **Risk:** Consolidation on actively restaking pods, which is unchanged from ELIP-009, can leave a pod's checkpointed balance below its actual balance.

  * **Mitigation:** Acknowledged. This bears on AVS slashing of beacon chain ETH only until the upgrade pauses that slashing, after which checkpoint accuracy does not affect any other party. In some cases it can lower a pod's beacon chain slashing factor without a matching beacon chain loss; affected Pod Owners can still recover all of their pod's ETH through `disablePod` and `withdrawDisabledPodETH`.


* **Risk:** A `Burn` distribution reverts in `pressButton()`, leaving the epoch unprocessed.

  * **Mitigation:** Burning bEIGEN is a transfer from the `EmissionsController`, so while bEIGEN transfer restrictions are enabled the controller must be allowed to send bEIGEN (`setAllowedFrom`). Otherwise `pressButton()` reverts, and `addDistribution`, `updateDistribution` and `sweep` stay blocked until the epoch is processed. bEIGEN transfer restrictions are disabled on mainnet. Before a `Burn` distribution is added on any network where restrictions are enabled, the controller's `allowedFrom` permission should be confirmed.


* **Risk:** Clearing a queued withdrawal could re-credit shares or destroy recoverable value.

  * **Mitigation:** `clearQueuedWithdrawalsForDisabledPod` only deletes queue entries; it never calls `addShares`, never touches `operatorShares` or deposit shares, and never changes delegation (all decremented at queue time). It is access-controlled (`onlyEigenPodManager`, reached only via `disablePod`), so a staker can clear only their own withdrawals. Pure non-beacon withdrawals are skipped, mixed withdrawals revert (`MixedWithdrawalNotClearable`), and withdrawals still within the delay revert (`WithdrawalDelayNotElapsed`).


* **Risk:** Reentrancy across the `EigenPodManager` → `EigenPod` → `DelegationManager` call chain during disable.

  * **Mitigation:** No step in the disable flow hands control to attacker-controlled code — every call is to a trusted protocol contract. `disablePod` and `clearQueuedWithdrawalsForDisabledPod` are `nonReentrant`. `disableRestaking` is `onlyEigenPodManager` and reachable only through `disablePod`; the flag is set before the queue-clearing call, so the pod is already frozen for the remainder of the flow.


* **Risk:** The disabled-pod sweep could withdraw value reserved for the share-withdrawal flow.

  * **Mitigation:** The sweep is gated on `restakingDisabled`, the owner's queued beacon-chain-ETH withdrawals were cleared atomically at retirement, and the standard token path (`withdrawRestakedBeaconChainETH`) reverts once disabled. In any case a pod can only transfer its own balance, so the owner can never receive more than the pod holds.


* **Risk:** On a retired pod, the Proof Submitter consolidates into a validator whose frozen `ACTIVE` status is out of date.

  * **Mitigation:** Every `ACTIVE` target withdraws to this pod. The beacon chain ignores a request to an exited or exiting target, and a target that exits after the request is accepted has its balance withdrawn to the pod. See [Owner-Only External Consolidation](#owner-only-external-consolidation).


* **Risk:** On a retired pod, the Proof Submitter front-runs the owner's external consolidation of a validator by consolidating other pod validators into it, so that their balance also leaves the pod.

  * **Mitigation:** Acknowledged and documented. The Proof Submitter is a key the Pod Owner chose to trust, and the owner can remove it with `setProofSubmitter(address(0))`. Pod Owners who do not fully trust their Proof Submitter should remove it before retiring, and in any case before requesting an external consolidation. See [Owner-Only External Consolidation](#owner-only-external-consolidation).


* **Risk:** A third party delays `disablePod` for a pod with a validator that has been slashed on the beacon chain but is still `ACTIVE`. Anyone can send ETH to a pod, start a checkpoint with `verifyStaleBalance` while such a validator is in the pod, and complete it. A small amount of ETH sent this way is credited as deposit shares, so `disablePod` reverts with `DepositSharesNotZero` until the owner queues those shares too and the withdrawal delay passes again.

  * **Mitigation:** Acknowledged and documented. The delay is bounded: it is possible only while a beacon-slashed validator remains `ACTIVE` in the pod, which ends once the validator is withdrawn and a checkpoint marks it `WITHDRAWN` (roughly 36 to 45 days after the slashing, plus the withdrawal delay). The attacker pays the gas and the ETH sent each time, and no ETH is lost to the owner: the owner can queue the new shares and retire later. Pods without a beacon-slashed `ACTIVE` validator are not affected. Once [ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md) makes checkpoints proofless, checkpoints no longer credit shares, and the delay is no longer possible.


* **Risk:** Consolidation requests are transfers of validator balance, and ETH arriving at a disabled pod is instantly withdrawable by the owner. If the keys controlling a pod are compromised, the attacker can consolidate the pod's validators to targets they control.

  * **Mitigation:** This is inherent to the key-rotation use case rather than introduced by it — a compromised owner key already controls the pod. External consolidation from a retired pod is restricted to the Pod Owner. A compromised Proof Submitter can only consolidate within the pod's own verified validators, although it can redirect balance through an external consolidation the owner requests (see the Proof Submitter front-running risk above); owners should remove a Proof Submitter they no longer trust. Operationally, a Pod Owner rotating compromised keys is in a race to consolidate to their new validators before the attacker does; this should be understood before relying on the feature for incident response.

# Impact Summary

* **Native ETH Restakers / Pod Owners:** Gain the ability to **rotate the keys** controlling a pod's validators without exiting the beacon-chain entry queue, and a clean, low-friction **exit** from EigenLayer that requires no further checkpoints. Retirement requires only zero deposit shares and queued beacon-chain-ETH withdrawals past the delay; no checkpoint is needed. The action is irreversible and must be used deliberately. Consolidation on active pods is unchanged. Because proof verification will not be upgraded for Glamsterdam, retirement is the supported long-term exit, and the only way to recover pod ETH that has not been credited as shares.
* **Large Staking Providers and Integrations:** Providers operating many validators against EOA-created pods gain a viable rekeying path. This upgrade leaves existing integrations, including those using in-pod consolidation, working unchanged. Integrations that rely on proof-based pod functions should plan for the Glamsterdam fork; see [Future Ethereum Upgrades (Glamsterdam)](#future-ethereum-upgrades-glamsterdam).
* **Proof Submitters:** Unchanged on active pods. On retired pods, the Proof Submitter may consolidate only into validators marked `ACTIVE` in the pod. It can still redirect balance out of the pod by front-running an external consolidation the owner requests, so owners should remove a Proof Submitter they do not fully trust before retiring. Only the Pod Owner can consolidate to external targets, call `disablePod`, or sweep the pod.
* **Operators:** Allocation increases to the beacon chain ETH strategy revert; existing allocations can still be deallocated.
* **AVSs:** Beacon chain ETH can no longer be slashed or redistributed. Slashes that include it still apply to the other strategies in the call. Slashable-stake views still count beacon-chain-ETH allocations, so AVSs should check the per-strategy pause when weighting stake.
* **Incentives Committee and EIGEN Holders:** The Incentives Committee can route part or all of each epoch's emissions to a `Burn` distribution, lowering net EIGEN emissions on-chain. The weekly mint is unchanged.
* **Integrators / Indexers:** Queue views remain clean (no permanently-uncompletable entries, apart from legacy withdrawals left by owners who did not complete them). New events (`PodRestakingDisabled`, `RestakingPermanentlyDisabled`, `QueuedWithdrawalClearedForDisabledPod`, `DisabledPodETHWithdrawn`, `StrategyPauseStatusSet`, `StrategySlashingSkipped`) should be indexed, and the `PAUSED_DISABLE_POD` flag and per-strategy pause state tracked.

# Action Plan

## Implementation Timeline

### Phase 1 — Implementation & Testing

* **Status:** Complete; in review.
* **Scope:** `EigenPod`, `EigenPodManager`, `DelegationManager` and `AllocationManager` (plus `AllocationManagerView`) changes, and the `EmissionsController` `Burn` distribution type; unit, integration and fork tests; documentation.
* **Deliverables:** `disablePod`, `disableRestaking`, `withdrawDisabledPodETH`, `clearQueuedWithdrawalsForDisabledPod`, per-strategy `pause`/`unpause`/`paused`, `PAUSED_DISABLE_POD` pause flag, test coverage including `Disable_EigenPod.t.sol` (deposit → queue → disable → consolidate → exit → sweep) and `PerStrategyPause.t.sol` integration flows, and updated `AllocationManager.md`, `DelegationManager.md`, `EigenPod.md` and `EigenPodManager.md`.

### Phase 2 — Audit & Review

* **Status:** Complete; governance review pending.
* **Dependencies:** Phase 1
* **Reviews:**
  * Certora (17–21 August 2026): security assessment of the previous draft (v1.14.0) ([report](https://github.com/Layr-Labs/eigenlayer-contracts/blob/5b6ac23c98a2427cf2c2df4023ba1b892d77cfbb/audits/EigenPod%20Retirement%20%28v1.14.0%29%20-%20Certora%20-%20Aug%202026.pdf)).
  * hash, now part of Aware Research (24–28 August 2026): independent review of the previous draft ([report](https://github.com/Layr-Labs/eigenlayer-contracts/blob/5b6ac23c98a2427cf2c2df4023ba1b892d77cfbb/audits/Disable%20Pod%20%28v1.14.0%29%20-%20hash%20-%20Aug%202026.pdf)).
  * Aware Research (5–8 December 2026): review of the current design ([report](https://github.com/Layr-Labs/eigenlayer-contracts/blob/5b6ac23c98a2427cf2c2df4023ba1b892d77cfbb/audits/Disable%20Pod%20v2%20%28v1.14.1%29%20-%20Aware%20Research%20-%20Dec%202026.pdf)).
* **Scope:** The retirement, queue-clearing and per-strategy pause changes, and the `EmissionsController` [`Burn` distribution type](#additional-change-emissions-burn-distribution-type), which was in scope for all three reviews.
* **Outcome:** All findings have been fixed, acknowledged or documented. Behavior relevant to Pod Owners, operators, AVSs and integrators is described in [Security Considerations](#security-considerations) and [Limitation: Legacy Queued Withdrawals](#limitation-legacy-queued-withdrawals).

### Phase 3 — Deployment

* **Status:** Queued in the timelock ([transaction](https://etherscan.io/tx/0x500c377f10ba5efec6b1ab82ebaf5e61473fe3ae364a9405a16f4b5cad8d40cb)).
* **Dependencies:** Phase 2, Protocol Council approval
* **Scope:** Upgrade of `AllocationManager` (and `AllocationManagerView`), `DelegationManager`, `EigenPodManager`, `EigenPod` and `EmissionsController`, shipping as the v1.14.1 core upgrade from v1.13.1. The same timelock transaction pauses allocations and slashing for the beacon chain ETH strategy, immediately after the `AllocationManager` upgrade. The release also carries the `EmissionsController` [`Burn` distribution type](#additional-change-emissions-burn-distribution-type) described above, and a `DelegationManager` queued-slash accounting fix, which is covered separately.

***Note:*** The `DelegationManager` gains a new external method (`clearQueuedWithdrawalsForDisabledPod`) and the `AllocationManager` gains the per-strategy pause; deployment planning should confirm both contracts remain within the EIP-170 code size limit.

# Changes From the Previous Draft

The previous draft of this ELIP targeted an internal v1.14.0 release that was reviewed and audited but never deployed. [PR #1758](https://github.com/Layr-Labs/eigenlayer-contracts/pull/1758) now carries the v1.14.1 implementation on top of it. This section summarizes what changed, for readers who followed that draft. The rest of this document describes only the current design.

## Why the Design Changed

The previous draft made retirement safe with pod-level accounting checks: at the moment of disablement, the pod had to prove that it held no restaked value beyond what had already been priced through the slashing-aware withdrawal queue. In practice those checks blocked or broke several large native restaking integrations:

* The **fresh-checkpoint requirement** forced any pod whose last checkpoint predated the v1.6.0 `EigenPod` upgrade, or that had never checkpointed, to complete a full checkpoint before retiring.
* The **value-conservation check** compared figures that account for slashing differently. It permanently blocked AVS-slashed pods and pods with outstanding legacy withdrawals, and it was sensitive to the exact ordering of checkpoints, queued withdrawals and validator exits.
* The **no-open-checkpoint requirement** forced owners to finish a checkpoint they had no further use for.
* **Removing consolidation from active pods** broke integrations built on ELIP-009's in-pod consolidation.

All of these checks existed for one reason: to stop a pod owner from walking away with ETH that an AVS has slashed. Because beacon chain ETH has never been allocated or slashed, the current design pauses allocations and slashing for the beacon chain ETH strategy instead, and drops the pod-level checks.

## Summary of Changes

* **Added:** per-strategy pausing in the `AllocationManager` (`pause(IStrategy, uint8)`, `unpause(IStrategy, uint8)`, `paused(IStrategy, PauseAction)`, `StrategyAllocationsPaused`, `StrategyPauseStatusSet`, `StrategySlashingSkipped`), with allocations and slashing paused for the beacon chain ETH strategy in the upgrade transaction.
* **Removed preconditions:** the checkpoint-freshness gate, the open-checkpoint check, and the value-conservation check. A pod can now be retired with an open checkpoint, which is abandoned.
* **Removed errors:** `StaleCheckpointSnapshot`, `PodValueExceedsQueuedWithdrawals`, `MixedWithdrawalPending`, `WithdrawalStillSlashable`. `disableRestaking` no longer raises `CheckpointAlreadyActive`.
* **Removed immutable:** the `EigenPodManager`'s `TRUSTED_CHECKPOINT_TIMESTAMP`.
* **Moved:** the beacon-only and withdrawal-delay checks from `EigenPodManager.disablePod` into `DelegationManager.clearQueuedWithdrawalsForDisabledPod`, reported as `MixedWithdrawalNotClearable` and `WithdrawalDelayNotElapsed`. The queue is now iterated once rather than twice.
* **Restored:** consolidation on actively restaking pods, unchanged from ELIP-009. The previous draft had restricted `requestConsolidation` to retired pods and to the Pod Owner. On retired pods, the Proof Submitter may now consolidate into the pod's `ACTIVE` validators; external targets remain owner-only.
* **Lifted limitations:** AVS-slashed pods can now retire, and an outstanding legacy withdrawal no longer blocks `disablePod`.
* **Now covered:** the `EmissionsController` `Burn` distribution type. It was added during the v1.14.0 work, but the previous draft did not describe it.
* **Corrected:** the `EigenPodStorage` gap is unchanged at 35. The previous draft stated it was reduced from 36 to 35.

# References & Relevant Discussions

* [ELIP-009: MOOCOW — Massively Optimized Operations for Consolidation and Withdrawals](./ELIP-009.md)
* [EIP-7251: Increase the MAX\_EFFECTIVE\_BALANCE](https://eips.ethereum.org/EIPS/eip-7251)
* [EIP-7002: Execution layer triggerable withdrawals](https://eips.ethereum.org/EIPS/eip-7002)
* [EIP-7732: Enshrined Proposer-Builder Separation](https://eips.ethereum.org/EIPS/eip-7732)
* [EIP-170: Contract code size limit](https://eips.ethereum.org/EIPS/eip-170)
* [EigenLayer Contracts PR #1758: EigenPod disable, per-strategy pause and emissions burn (v1.14.1)](https://github.com/Layr-Labs/eigenlayer-contracts/pull/1758)
* [ELIP-023: Native Restaking After Glamsterdam](./ELIP-023_Native-Restaking-After-Glamsterdam.md)
* [Forum discussion: [DRAFT] ELIP-018: RETIRE](https://forum.eigenlayer.xyz/t/draft-elip-018-retire-retirement-enabling-terminal-irreversible-restaking-exit/14844)
