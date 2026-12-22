# ELIP-023: Native Restaking After Glamsterdam

| Author(s) | Created | Status | References | Discussions |
| :---- | :---- | :---- | :---- | :---- |
| [Matt Curtis](mailto:matt.curtis@eigenlabs.org) | 2026-12-11 | `draft` | [ELIP-018](./ELIP-018_RETIRE.md), [ELIP-009](./ELIP-009.md), [PR #1767](https://github.com/Layr-Labs/eigenlayer-contracts/pull/1767) (v1.15.0) | [Forum Discussion](https://forum.eigenlayer.xyz/t/draft-elip-023-native-restaking-after-glamsterdam/20587) |

---

# Executive Summary

EigenLayer will not upgrade `EigenPod` beacon chain proof verification for the Glamsterdam hard fork ([ELIP-018](./ELIP-018_RETIRE.md)). After the fork, checkpoints can no longer prove validator balances, so beacon chain ETH shares can no longer track the ETH a pod's validators hold. This ELIP specifies how `EigenPods` behave from that point on, and what Pod Owners and integrators need to do.

The proposal **caps each Pod Owner's beacon chain ETH shares at their last proven value**. From the fork on, those shares can only go down, as the owner withdraws them; they can never increase. Withdrawals keep working through the existing `DelegationManager` queue, paid from the ETH actually in the pod:

* `startCheckpoint` completes immediately without proofs. It credits no shares and leaves the beacon chain slashing factor unchanged, but records the pod's current ETH balance, so the standard queue → exit → checkpoint → complete flow keeps working without beacon chain proofs.
* `withdrawRestakedBeaconChainETH` is limited by the pod's ETH balance instead of by the amount previously credited through checkpoints.
* Any checkpoint left open from before the upgrade is abandoned rather than completed.

ETH in a pod beyond the owner's capped shares — beacon chain rewards earned after the last proven checkpoint, validators that were never verified, and ETH sent directly to the pod — can be recovered only by retiring the pod with `disablePod` ([ELIP-018](./ELIP-018_RETIRE.md)).

The upgrade is intended to execute at, or shortly after, the Glamsterdam fork. It changes no method signatures and adds one event (`CheckpointAbandoned`).

**This ELIP is also the formal notice to integrators** that, from the Glamsterdam fork, beacon chain ETH shares will no longer track the ETH held by a pod's validators. Liquid restaking protocols and other integrations that read pod shares or checkpoint state should read [Integrator Guidance](#integrator-guidance).

# Motivation

[ELIP-018](./ELIP-018_RETIRE.md) ends support for restaking new native ETH: it indefinitely pauses allocations and slashing for the beacon chain ETH strategy, provides a permanent exit path through `disablePod`, and records the decision not to upgrade proof verification for Glamsterdam.

That leaves the question of what the **standard** withdrawal flow does after the fork. Today, a beacon chain ETH withdrawal completed as tokens is paid through `withdrawRestakedBeaconChainETH`, which can only pay out ETH that a proven checkpoint has credited to `restakedExecutionLayerGwei`. Once checkpoints can no longer be proven, ETH from exiting validators arrives in the pod but can never be credited. Without a change, every Pod Owner with validators would be unable to complete withdrawals as tokens beyond the ETH credited before the fork, and every integration built on the queue → exit → checkpoint → complete flow would stop working at the fork until it adopted `disablePod`.

Shares have never tracked all of the ETH associated with a pod. A validator counts only once its withdrawal credentials are verified, rewards and ETH sent directly to a pod count only once a checkpoint records them. After the fork, none of these can be recorded any more: the gap between shares and ETH, which proofs used to close, stays open.

Two broad approaches were considered:

1. **Break explicitly.** Leave the contracts as they are. Withdrawals beyond pre-fork credited ETH fail at the fork, forcing every integration to upgrade before its users can withdraw again.
2. **Keep withdrawals working against capped shares.** Cap shares at their last proven value and pay withdrawals from the pod's balance, so existing integrations keep functioning. Recovering ETH beyond those shares still requires adopting `disablePod`.

This ELIP proposes the second approach. An integration that does nothing keeps a working withdrawal path for its users' existing shares, and can adopt `disablePod` on its own audit and governance schedule, rather than having withdrawals halted at the fork. The cost is that shares stop reflecting beacon chain rewards, penalties, and ETH sent directly to the pod after the last proven checkpoint, which integrations must account for (see [Rationale](#rationale)).

# Features & Specification

## Overview

The upgrade changes three `EigenPod` methods. All other contracts, method signatures and pause flags are unchanged. There are no storage layout changes, and no changes to the `EigenPodManager` or `DelegationManager`.

| Method | Before | After |
| :---- | :---- | :---- |
| `startCheckpoint` | Starts a checkpoint that must be completed with one balance proof per `ACTIVE` validator; credits balance changes as shares on completion | Completes immediately without proofs; credits no shares; records the pod's ETH balance; abandons any open checkpoint |
| `verifyCheckpointProofs` | Applies validator balance proofs to the open checkpoint | Ignores the proofs; abandons the open checkpoint without applying it |
| `withdrawRestakedBeaconChainETH` | Pays up to `restakedExecutionLayerGwei` (ETH credited by checkpoints) | Pays the withdrawal only if the pod's ETH balance covers it; reverts otherwise |

## Proofless Checkpoints (`startCheckpoint`)

```solidity
/// @dev Records a checkpoint without beacon chain proofs. The checkpoint finalizes immediately: it credits no
/// shares and leaves the beacon chain slashing factor unchanged, and it records the pod's ETH balance in
/// `withdrawableRestakedExecutionLayerGwei`.
/// @dev Abandons any checkpoint left open from before checkpoints became proofless (emits `CheckpointAbandoned`).
/// @dev Reverts if restaking is disabled, or if a checkpoint was already recorded in this block.
/// @param revertIfNoBalance Forces a revert if none of the pod's ETH balance is new since the last checkpoint
function startCheckpoint(bool revertIfNoBalance) external;
```

`startCheckpoint` keeps its signature, access control (Pod Owner or Proof Submitter) and pause flag. It now:

1. Abandons any open checkpoint (see [Abandoned Checkpoints](#abandoned-checkpoints)).
2. Sets `restakedExecutionLayerGwei` to the pod's current ETH balance, in gwei.
3. Sets `lastCheckpointTimestamp` to the current block timestamp, and emits `CheckpointCreated(timestamp, bytes32(0), 0)` followed by `CheckpointFinalized(timestamp, 0)`.

It credits **no** shares and does not call `EigenPodManager.recordBeaconChainETHBalanceUpdate`, so neither the Pod Owner's deposit shares nor their beacon chain slashing factor changes. This holds for every pod, including pods with no `ACTIVE` validators: ETH sent to a pod after the upgrade never becomes shares.

Recording the pod balance in `restakedExecutionLayerGwei` preserves the meaning of the values integrations already read: `withdrawableRestakedExecutionLayerGwei` keeps reporting ETH in the pod as of the last checkpoint, and the pod's balance in gwei minus `withdrawableRestakedExecutionLayerGwei` (`address(pod).balance / 1 gwei - withdrawableRestakedExecutionLayerGwei()`) keeps reporting ETH that has arrived since.

`verifyStaleBalance` still requires a beacon chain proof that a validator was slashed, which is expected to fail against post-fork beacon states. If it succeeds, the checkpoint it starts also completes immediately, without effect on shares.

## Abandoned Checkpoints

```solidity
/// @notice Emitted when a checkpoint left open from before checkpoints became proofless is abandoned
event CheckpointAbandoned(uint64 indexed checkpointTimestamp);
```

A checkpoint that is open when the upgrade executes can no longer be completed. It is abandoned — deleted without being applied — the next time `startCheckpoint`, `verifyStaleBalance` or `verifyCheckpointProofs` is called on the pod, emitting `CheckpointAbandoned`.

`verifyCheckpointProofs` keeps its signature and remains callable by anyone, but ignores the proofs passed to it. If a checkpoint is open, it abandons it; otherwise it reverts with `NoActiveCheckpoint`. On a disabled pod it reverts with `RestakingDisabled`, as in [ELIP-018](./ELIP-018_RETIRE.md).

An open checkpoint is abandoned rather than completed because completing it after the upgrade would be wrong: withdrawals paid from the pod balance since the checkpoint started would make the pod's balance appear to have fallen, and that drop would be recorded as a beacon chain loss.

## Balance-Based Withdrawals (`withdrawRestakedBeaconChainETH`)

`withdrawRestakedBeaconChainETH` is called only by the `EigenPodManager` when a queued beacon chain ETH withdrawal is completed as tokens. After the upgrade:

* The amount paid MUST NOT exceed the pod's ETH balance (`InsufficientWithdrawableBalance` otherwise). It is no longer limited by `restakedExecutionLayerGwei`.
* `restakedExecutionLayerGwei` is reduced by the amount paid, and floored at zero.
* As before, the amount is rounded down to a whole gwei, and the method reverts on a disabled pod (`RestakingDisabled`).

A queued withdrawal larger than the pod's current balance cannot be completed as tokens until enough ETH has arrived in the pod, for example from exiting validators via `requestWithdrawal`. If the pod's validators were slashed or penalized after the last proven checkpoint, enough ETH may never arrive (see [Handling a Shortfall](#handling-a-shortfall)). Completing a withdrawal as shares, and re-queuing, work as today.

### Example

A pod has two validators and 64 ETH of beacon chain ETH shares from its last proven checkpoint. Its owner queues a 64 ETH withdrawal and exits both validators. What happens depends on the validators' balances since that checkpoint:

| Since the last proven checkpoint | ETH arriving in the pod | Completing the 64 ETH withdrawal as tokens | Left in the pod |
| :---- | :---- | :---- | :---- |
| 1.5 ETH of rewards | 65.5 ETH | Pays 64 ETH | 1.5 ETH, recoverable only through `disablePod` |
| No change | 64 ETH | Pays 64 ETH | 0 ETH |
| 1 ETH penalty | 63 ETH | Reverts (`InsufficientWithdrawableBalance`) | 63 ETH |

### Handling a Shortfall

If a pod will never hold enough ETH to cover a queued withdrawal, as in the last row above, its owner can:

* complete the withdrawal as shares, then queue one or more withdrawals no larger than the ETH in the pod;
* send the missing ETH to the pod, then complete the withdrawal as tokens; or
* call `disablePod`, which clears the queued withdrawal, and sweep the pod's entire balance with `withdrawDisabledPodETH` ([ELIP-018](./ELIP-018_RETIRE.md)).

## Behavior After the Upgrade

For a Pod Owner who does not retire their pod:

* **Shares are capped.** A Pod Owner's beacon chain ETH shares, deposit and queued combined, equal their value at the last checkpoint proven before the upgrade. Withdrawals reduce them; nothing increases them. Completing a queued withdrawal as shares only moves shares from queued back to deposit.
* **Withdrawals keep working**, up to those shares and the ETH actually in the pod, through the existing queue and the withdrawal delay.
* **Beacon chain rewards and penalties are no longer reflected.** Rewards earned after the last proven checkpoint stay in the pod (or on the beacon chain) above the owner's shares. A beacon chain slash after that checkpoint does not reduce shares or the beacon chain slashing factor, so shares can exceed the ETH the pod will ever hold.
* **New validators cannot earn shares.** Validators not verified before the fork can never be credited, and ETH sent to the pod is never credited. This also means a third party can no longer delay `disablePod` by getting a pod credited with a small amount of new shares ([ELIP-018](./ELIP-018_RETIRE.md)).
* **Validator state stops changing.** Checkpoints no longer mark validators `WITHDRAWN`, so `validatorStatus`, `activeValidatorCount` and `checkpointBalanceExitedGwei` keep their last proven values, and `ValidatorCheckpointed`, `ValidatorWithdrawn` and checkpoint-driven `ValidatorBalanceUpdated` events are no longer emitted. Exited validators therefore still read as `ACTIVE`.
* **Consolidations and withdrawal requests are unchanged.** `requestConsolidation` and `requestWithdrawal` keep their current behavior ([ELIP-009](./ELIP-009.md), [ELIP-018](./ELIP-018_RETIRE.md)).
* **`disablePod` remains the only way to recover ETH above shares.** Retiring the pod clears its queued beacon chain ETH withdrawals and lets the owner sweep its entire balance ([ELIP-018](./ELIP-018_RETIRE.md)).

| ETH in or owed to a pod | Standard withdrawal | `disablePod` + sweep |
| :---- | :---- | :---- |
| Covered by shares and in the pod | Yes | Yes |
| Covered by shares, still on the beacon chain | After the validator exits to the pod | After the validator exits to the pod |
| Above shares: rewards since the last proven checkpoint, unverified validators, direct sends | Never | Yes — the only way |
| Shares with no ETH behind them: beacon chain slashing or penalties since the last proven checkpoint | Never; queue no more than the pod holds (see [Handling a Shortfall](#handling-a-shortfall)) | Cleared with the queued withdrawal |

Operators' delegated beacon chain ETH shares are capped in the same way. Because beacon chain ETH slashing is paused ([ELIP-018](./ELIP-018_RETIRE.md)), these shares provide no slashable security, and AVSs should not rely on them.

## Timing

The upgrade is intended to execute **at or shortly after the Glamsterdam fork**. Until it executes, pods keep their current behavior, including checkpoint proofs against pre-fork beacon states.

A checkpoint stores its beacon block root when it starts, and its proofs are verified against that stored root. A checkpoint started before the fork can therefore still be completed after the fork, with proofs against its pre-fork beacon state, until the upgrade executes. Between the fork and the upgrade, a pod with `ACTIVE` validators cannot complete a checkpoint *started* after the fork, so withdrawals as tokens are limited to ETH credited by checkpoints started before the fork. The precise execution time is an [open question](#open-questions).

Without this upgrade, [ELIP-018](./ELIP-018_RETIRE.md) alone leaves pods with `ACTIVE` validators stuck after the fork. The first checkpoint such a pod starts after the fork can never be completed, and every later `startCheckpoint` call reverts because a checkpoint is already open. The standard withdrawal flow fails for these pods, and the only way out is `disablePod`, which requires first queuing all beacon chain ETH shares and waiting out the withdrawal delay.

| | [ELIP-018](./ELIP-018_RETIRE.md) only, before the fork | This upgrade (before or after the fork) | Fork before this upgrade |
| :---- | :---- | :---- | :---- |
| Checkpoint finalizes | When every `ACTIVE` validator is proven | Immediately | If started before the fork, when every `ACTIVE` validator is proven; if started after, only in pods with no `ACTIVE` validators |
| Beacon chain rewards credited as shares | Yes | No | No |
| Beacon chain penalties lower the slashing factor | Yes | No | No |
| Withdrawal limit | ETH credited by checkpoints | Pod balance | ETH credited by checkpoints |
| Open checkpoints | Must be completed | Abandoned without being applied | Completable if started before the fork; otherwise stuck until this upgrade abandons them |
| Standard withdrawal flow | Works | Works | Fails for pods with `ACTIVE` validators |

# Integrator Guidance

This section is written for liquid restaking protocols and other integrations that hold beacon chain ETH in `EigenPods` or read pod shares or checkpoint state.

## What Changes for You

From the Glamsterdam fork, **beacon chain ETH shares no longer track the ETH your validators hold.** Your shares are capped at their last proven value and only decrease as you withdraw. Any accounting that derives an exchange rate, TVL or rewards from pod shares or checkpoints will stop seeing beacon chain rewards and penalties after your last pre-fork checkpoint.

## Recommended Sequence

**Before the Glamsterdam fork:**

1. **Stop sending new ETH to the beacon chain through EigenPods.** Validators that are not verified before the fork never earn shares. Accepting deposits is fine; deploying them to new pod validators is not.
2. **Verify any outstanding validators** with `verifyWithdrawalCredentials`, so their balance is reflected in your shares.
3. **Complete a final proven checkpoint as close to the fork as practical.** Shares are capped at your last proven checkpoint, so this minimizes the rewards left above your shares.
4. **Keep or retire checkpoint automation as suits you.** If starting and completing checkpoints is part of your withdrawal flow, it keeps working after the upgrade. A checkpoint left open across the fork is abandoned automatically at the next checkpoint call after the upgrade. If your flow does not need checkpoints, turning the automation off after your final proven checkpoint only saves gas.

**After the fork:**

5. **Continue processing withdrawals as normal.** Queue withdrawals, exit validators with `requestWithdrawal` as needed, and complete withdrawals as tokens once the ETH is in the pod.
6. **Plan for ETH above your shares.** Rewards earned after your last proven checkpoint, and any other uncredited ETH, can be recovered only by calling `disablePod`. If your contracts cannot call `disablePod` today, plan an upgrade on your own schedule. Until then, decide how to treat users who withdraw before that ETH is recovered, since they will not receive their share of it unless you account for it separately.
7. **Plan for beacon chain penalties you can no longer see.** If one of your validators is slashed or penalized on the beacon chain after your last proven checkpoint, your shares will not fall, and the pod may never hold enough ETH to cover them. Monitor your validators directly and be prepared to pause withdrawals and reconcile.

**To exit fully:** queue all of your beacon chain ETH shares in as few withdrawals as practical, wait out the withdrawal delay, call `disablePod`, exit or consolidate your validators, and sweep the pod with `withdrawDisabledPodETH` ([ELIP-018](./ELIP-018_RETIRE.md)). `disablePod` clears every queued beacon chain ETH withdrawal in a single transaction, so its gas cost grows with the number of withdrawals queued. If you plan to consolidate to validators outside the pod and do not fully trust your Proof Submitter, remove it with `setProofSubmitter(address(0))` first ([ELIP-018](./ELIP-018_RETIRE.md#owner-only-external-consolidation)).

# Rationale

## Cap Shares Rather Than Break Withdrawals

After the fork, EigenLayer can no longer verify what a pod's validators hold, so shares cannot stay accurate under either approach considered in [Motivation](#motivation). The question is which failure is less disruptive for integrations and their users.

Breaking withdrawals explicitly would make every integration's users unable to withdraw from the fork until that integration ships, audits and executes an upgrade — a process that, for many protocols, includes their own timelocks. For an LRT, halting withdrawals undermines the convertibility its token's peg depends on.

Capping shares keeps withdrawals working for every share that was proven while proofs worked. What integrations lose is the ongoing accrual of beacon chain rewards — comparable to a staking position that simply stops earning — plus visibility into beacon chain penalties, which is a far less likely event. Integrations may still need to adopt `disablePod` to recover everything, but they can do so when ready instead of under a deadline imposed by the fork.

## Why Shares Can Only Decrease

An alternative was to let checkpoints keep crediting shares from ETH that arrives in the pod — for example, crediting the pod's balance above its current shares on each checkpoint, or continuing to credit shares for pods with no validators. This ELIP does not do so:

* **It would double count.** ETH that arrives in a pod from an exiting validator was already counted in the shares proven for that validator. Without proofs, a checkpoint cannot tell exited principal from new rewards, so crediting the pod's balance would mint shares for ETH the owner already holds shares for. Integrations that track un-checkpointed ETH themselves would face the same double count in their own accounting.
* **It would keep the accounting moving.** A rule under which shares sometimes increase is harder for integrations to reason about than one under which they never do. A fixed cap that only decreases is the simplest invariant to build on.
* **It is unnecessary.** `disablePod` already recovers all ETH above shares, without relying on any accounting at all.

A Pod Owner's total shares, deposit and queued combined, therefore never increase after the upgrade, for any pod.

## Withdrawals Paid from the Pod Balance

`restakedExecutionLayerGwei` exists to stop a withdrawal from paying out ETH that no checkpoint has proven the pod is owed. After the fork, ETH from exiting validators can never be proven, so keeping that limit would block withdrawals of shares that were legitimately proven before the fork.

Paying from the pod balance is safe because:

* **The shares being withdrawn were proven** when they were credited, before the fork.
* **No ETH in a pod is owed to an AVS.** Beacon chain ETH has never been slashed through EigenLayer, and [ELIP-018](./ELIP-018_RETIRE.md) pauses that slashing indefinitely.
* **A pod only holds its own owner's ETH.** A withdrawal can draw only on the balance of the owner's own pod, so a pod whose shares exceed its ETH (for example, after an unrecorded beacon chain slash) can never draw on another staker's funds. The shortfall stays with that pod's owner.

Flooring `restakedExecutionLayerGwei` at zero, rather than reverting, lets withdrawals continue once a pod has paid out more than it had credited.

## Proofless Checkpoints Instead of Reverting

Making checkpoint methods revert after the fork would break every integration whose withdrawal flow calls `startCheckpoint`, even though the checkpoint has nothing left to prove. Instead, `startCheckpoint` succeeds and does the only thing a checkpoint can still meaningfully do: record the pod's balance so that existing views keep their meaning. No method signature or mutability changes, so integrations need no ABI changes. This is also why `verifyCheckpointProofs` keeps accepting, and ignoring, proofs: a method that only reverted would have to be marked `view` or `pure`, changing the ABI and the bindings generated from it.

## Recording the Pod Balance at Each Checkpoint

Each proofless checkpoint sets `restakedExecutionLayerGwei` to the pod's balance, rather than leaving it at its last proven value. Leaving it frozen would break the meaning of the views built on it: ETH that withdrawals can now pay out would appear unwithdrawable, and ETH from exiting validators would appear as new ETH on top of shares that already account for it, double counting it. Recording the balance can undercount rewards, since rewards that arrive in the pod are indistinguishable from exited principal, but it never overstates what a pod can withdraw.

## Alternatives Considered

| Alternative | Why not |
| :---- | :---- |
| [ELIP-018](./ELIP-018_RETIRE.md) alone, with no further upgrade | Pods with `ACTIVE` validators are left with a checkpoint that can never complete, and the standard withdrawal flow fails at the fork (see [Timing](#timing)) |
| Make checkpoint methods revert | Breaks every integration whose withdrawal flow calls `startCheckpoint` (see [above](#proofless-checkpoints-instead-of-reverting)) |
| Balance-based withdrawals only, keeping proven checkpoints | A checkpoint proven after withdrawals were paid from the pod balance records the withdrawn ETH as a beacon chain loss (see [Security Considerations](#security-considerations)) |
| Credit ETH above shares at each checkpoint | Double counts exited principal and keeps the accounting moving (see [Why Shares Can Only Decrease](#why-shares-can-only-decrease)) |
| Freeze `lastCheckpointTimestamp` at the last proven checkpoint | Still open ([open question 3](#open-questions)) |

## Timing at the Fork

Shares should keep tracking beacon chain ETH for as long as proofs work, so that every reward and penalty up to the fork is reflected accurately. Executing the upgrade any earlier would stop that accounting early for no benefit. Executing it at or shortly after the fork lets every pod keep exact accounting until proofs stop.

# Open Questions

The following are open for integrator and community feedback:

1. **Exact execution time.** Because a checkpoint's proofs are verified against the beacon block root stored when it started, a checkpoint started before the fork can be completed at any time until the upgrade executes. Executing the upgrade at the fork abandons any such checkpoint still open; executing later gives Pod Owners time to complete them, but lengthens the window in which pods with `ACTIVE` validators cannot complete checkpoints started after the fork. An alternative is to execute earlier, with a guard that keeps proof-based checkpoints active until the fork.
2. **Withdrawal credential verification after the fork.** The upgrade leaves `verifyWithdrawalCredentials` unchanged, on the expectation that the fork's beacon state changes break its proofs. If they do not, newly verified validators could still earn shares, contrary to the cap above. Should the upgrade pause credential verification explicitly (`PAUSED_EIGENPODS_VERIFY_CREDENTIALS`)?
3. **Meaning of `lastCheckpointTimestamp`.** Proofless checkpoints advance it, so it no longer marks the last *proven* checkpoint. Leaving it frozen at the last proven checkpoint would preserve that meaning for integrations that read it.
   * *For advancing it (current design):* automation that waits for the timestamp to move keeps working, the views and events stay consistent, and no extra code is needed.
   * *Against:* if the upgrade executes before the fork, advancing the timestamp expires credential proofs, because `verifyWithdrawalCredentials` requires a proof newer than `lastCheckpointTimestamp`. Anyone holding a proof that one of a pod's validators was slashed can advance it through `verifyStaleBalance`.
   * Either way, the last proven checkpoint can still be identified: it is the last `CheckpointFinalized` event emitted before the upgrade executed. Every checkpoint after the upgrade finalizes with a zero share change and a `CheckpointCreated` event with a zero block root.
4. **Integrator readiness.** What do integrations need, beyond this ELIP and the external guide, to prepare before the fork?

# Security Considerations

* **Risk:** Paying withdrawals from the pod balance lets a Pod Owner withdraw ETH that is owed to someone else.

  * **Mitigation:** The only party that could be owed a pod's ETH is an AVS that slashed it. Beacon chain ETH has never been slashed through EigenLayer, and that slashing is paused indefinitely ([ELIP-018](./ELIP-018_RETIRE.md)). Withdrawals remain bounded by the owner's own proven shares and by their own pod's balance.


* **Risk:** Shares overstate a pod's ETH after an unrecorded beacon chain slash or penalty.

  * **Mitigation:** The shortfall is confined to that pod's owner: a pod cannot pay out more than it holds, and cannot draw on any other pod. Integrations are advised to monitor their validators directly ([Integrator Guidance](#integrator-guidance)). Delegated shares overstate operator stake in the same way, but provide no slashable security while beacon chain ETH slashing is paused.


* **Risk:** Completing a pre-upgrade checkpoint after withdrawals have been paid from the pod balance records a false beacon chain loss.

  * **Mitigation:** Open checkpoints are abandoned, never completed, after the upgrade.


* **Risk:** Balance-based withdrawals are deployed without proofless checkpoints, or the reverse.

  * **Mitigation:** The changes ship together in a single `EigenPod` implementation. Paying withdrawals from the pod balance while checkpoints are still proven lets a later checkpoint see the pod's balance fall by the amount withdrawn and record it as a beacon chain loss; in testing, this halved the Pod Owner's beacon chain slashing factor. Changing only the withdrawal limit is therefore not a safe option.


* **Risk:** Burnable beacon chain ETH shares are stranded.

  * **Mitigation:** Burnable shares accrue only when beacon chain ETH is slashed through EigenLayer, which has never happened. At the time of writing, `burnableETHShares` is zero.


* **Risk:** Shares are minted for ETH the owner already holds shares for.

  * **Mitigation:** Proofless checkpoints credit no shares, for any pod. Shares can only decrease. Whether credential verification must also be paused explicitly is [open question 2](#open-questions).


* **Risk:** Integrations misread pod state after the fork.

  * **Mitigation:** Existing views keep their meaning: `withdrawableRestakedExecutionLayerGwei` reports ETH in the pod at the last checkpoint, and the pod balance above it reports ETH since. This ELIP serves as formal notice that shares no longer track validator balances from the fork.

# Impact Summary

* **Pod Owners:** Shares are capped at their last proven value and can only decrease. Withdrawals keep working from the ETH in the pod. ETH above shares can be recovered only through `disablePod`.
* **Liquid Restaking Protocols and Integrators:** Existing withdrawal flows keep working without changes. Exchange rates derived from pod shares stop reflecting beacon chain rewards and penalties after the last pre-fork checkpoint. Recovering all ETH requires adopting `disablePod`. See [Integrator Guidance](#integrator-guidance).
* **Operators and AVSs:** Delegated beacon chain ETH shares are capped and no longer reflect validator balances. They provide no slashable security while beacon chain ETH slashing is paused.
* **Indexers:** Listen for the new `CheckpointAbandoned` event. Checkpoints emit `CheckpointCreated` with a zero block root and zero proofs, immediately followed by `CheckpointFinalized` with a zero share delta.

# Action Plan

## Phase 1 — Implementation & Testing

* **Status:** In review ([PR #1767](https://github.com/Layr-Labs/eigenlayer-contracts/pull/1767), v1.15.0).
* **Scope:** `EigenPod` changes to `startCheckpoint`, `verifyCheckpointProofs` and `withdrawRestakedBeaconChainETH`; integration tests for the proofless flow; removal or update of existing tests that complete checkpoints with proofs.

## Phase 2 — Integrator Feedback

* **Status:** Pending publication of this ELIP.
* **Scope:** Gather feedback from liquid restaking protocols and other integrators on the [open questions](#open-questions), alongside an external guide for integrators.

## Phase 3 — Audit & Review

* **Status:** Pending.
* **Dependencies:** Phases 1 and 2.

## Phase 4 — Deployment

* **Status:** Pending.
* **Dependencies:** Phase 3, Protocol Council approval, deployment of [ELIP-018](./ELIP-018_RETIRE.md), and the Glamsterdam mainnet fork date.
* **Scope:** Upgrade of the `EigenPod` beacon implementation, timed at or shortly after the Glamsterdam fork.

# References & Relevant Discussions

* [ELIP-018: RETIRE — Retirement Enabling Terminal, Irreversible Restaking Exit](./ELIP-018_RETIRE.md)
* [ELIP-009: MOOCOW — Massively Optimized Operations for Consolidation and Withdrawals](./ELIP-009.md)
* [EIP-7732: Enshrined Proposer-Builder Separation](https://eips.ethereum.org/EIPS/eip-7732)
* [EIP-7495: SSZ ProgressiveContainer](https://eips.ethereum.org/EIPS/eip-7495)
* [EIP-7916: SSZ ProgressiveList](https://eips.ethereum.org/EIPS/eip-7916)
* [EigenLayer Contracts PR #1767: proofless EigenPod checkpoints and balance-based withdrawals (v1.15.0)](https://github.com/Layr-Labs/eigenlayer-contracts/pull/1767)
* [Forum discussion: [DRAFT] ELIP-023: Native Restaking After Glamsterdam](https://forum.eigenlayer.xyz/t/draft-elip-023-native-restaking-after-glamsterdam/20587)
