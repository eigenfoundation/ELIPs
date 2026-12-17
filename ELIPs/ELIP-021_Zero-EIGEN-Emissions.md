# ELIP-021: Zero EIGEN Emissions

| Author(s) | Created | Status | References | Discussions |
| :---- | :---- | :---- | :---- | :---- |
| [Matt Curtis](mailto:matt.curtis@eigenlabs.org) | 2026-12-03 | `draft` | [ELIP-011](./ELIP-011.md), [ELIP-012](./ELIP-012.md), [`EmissionsController.sol`](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/src/contracts/core/EmissionsController.sol), [Implementation PR — TBD] | [Forum Discussion](https://forum.eigenlayer.xyz/t/draft-elip-021-zero-eigen-emissions/20585) |

---

# Executive Summary

This proposal formally requests that the Protocol Council reduce the programmatic emission of EIGEN to **zero**. Under [ELIP-012](./ELIP-012.md), the weekly amount of EIGEN minted by the `EmissionsController` is a top-level monetary commitment. Only the Protocol Council can change it, and only through an ELIP. This is that ELIP.

The zero-rate change needs no new contract logic. The weekly mint, `EMISSIONS_INFLATION_RATE`, is an immutable set in the `EmissionsController` constructor. This proposal deploys a new `EmissionsController` implementation with `inflationRate = 0`, leaves every other constructor argument the same, and upgrades the existing proxy to it through the timelock. After the upgrade, each weekly `pressButton()` mints and distributes 0 EIGEN. No new EIGEN enters circulation through the `EmissionsController` until a later ELIP restores a non-zero rate.

The proposal also:

* **Burns remaining incentives.** EIGEN the Incentives Committee still holds from past emissions is burned manually, as in the past, and any emissions minted before the zero-rate upgrade can be burned automatically with the `Burn` distribution type (see [Remaining Incentives](#remaining-incentives)).
* **Requires an ELIP to restore incentives.** If inflationary incentives are ever deemed necessary again, the Protocol Council must approve an ELIP to re-enable them (see [Future Incentive Programs](#future-incentive-programs)).

This ELIP is one of a set of proposals that reduce Eigen Labs' ongoing support for EigenLayer to a self-service, permissionless protocol, as scoped in [ELIP-020](./ELIP-020_Self-Service-EigenLayer.md). [ELIP-018](./ELIP-018_RETIRE.md) and [ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md) end support for restaking new native ETH, and [ELIP-022](./ELIP-022_Final-Rewards-Root-and-Sidecar-Deprecation.md) winds down the off-chain rewards pipeline.

# Motivation

## Retiring Protocol Subsidies

EigenLayer's core capabilities (staking, delegation, allocation, slashing and redistribution) are complete and permissionless. Eigen Labs intends to limit its ongoing contributions to the security and maintenance of those contracts, and to retire the subsidies and hosted services that no longer justify continued investment. Inflation-funded staking rewards are one of those subsidies, and every EIGEN holder pays for them through dilution, whether or not the stake they reward secures productive AVS activity.

## Origins of Programmatic Emissions

Programmatic Incentives ([PIv1](./ELIP-001.md), [PIv2](./ELIP-011.md)) and the discretionary framework that followed under the Incentives Committee ([ELIP-012](./ELIP-012.md)) were designed to bootstrap stake, operators, and early AVSs. ELIP-012 explicitly anticipated this step: *"The Incentives Committee will make recommendations to the Protocol Council if it sees that emissions can be further reduced without impact to ecosystem growth."*

The current emission is about 7% of supply per year, minted weekly. Continuing it carries a steady dilution cost for every EIGEN holder. Reducing it to zero:

* Ends ongoing inflationary dilution of EIGEN supply from programmatic emissions.
* Makes participants rely on organic, AVS-funded rewards rather than protocol-subsidized yield as the main economic signal on EigenLayer.
* Puts the change on-chain in a form that anyone can verify (`EMISSIONS_INFLATION_RATE() == 0`), rather than relying on off-chain commitments or Incentives Committee discretion. Under ELIP-012 the Committee can lower *effective* emissions through burns or by withholding distributions, but it cannot change the mint.

# Features & Specification

## Background: how the weekly mint is set

The `EmissionsController` stores the weekly mint as an immutable in `EmissionsControllerStorage`:

```solidity
/// @inheritdoc IEmissionsController
uint256 public immutable EMISSIONS_INFLATION_RATE;
```

Each epoch, the first call to `pressButton()` mints `EMISSIONS_INFLATION_RATE` bEIGEN, wraps it into EIGEN, and then splits it across active distributions in proportion to their weights:

```solidity
uint256 totalAmount = EMISSIONS_INFLATION_RATE * distribution.weight / MAX_TOTAL_WEIGHT;
// Skip if the total amount is 0.
if (totalAmount == 0) return;
```

Because the rate is an immutable, the only way to change it is a proxy upgrade to a new implementation. That upgrade is reserved to the Protocol Council under timelock.

## Change

The change has three parts: the zero-rate upgrade (steps 1–3 below), burning remaining incentives, and the requirement for any future incentive program.

1. **Deploy a new `EmissionsController` implementation** with these constructor arguments:

   | Argument | Value |
   | :---- | :---- |
   | `eigen` | unchanged (EIGEN proxy) |
   | `backingEigen` | unchanged (bEIGEN proxy) |
   | `allocationManager` | unchanged |
   | `rewardsCoordinator` | unchanged |
   | `pauserRegistry` | unchanged |
   | **`inflationRate`** | **`0`** |
   | `startTime` | **unchanged** — must equal the live `EMISSIONS_START_TIME()` |
   | `cooldownSeconds` (epoch length) | **unchanged** — must equal the live `EMISSIONS_EPOCH_LENGTH()` |
   | `calculationIntervalSeconds` | unchanged (`RewardsCoordinator.CALCULATION_INTERVAL_SECONDS`) |

   The implementation is built from the same source as the release live on mainnet when it is deployed. That is expected to be v1.14.1 or later, which includes the `Burn` distribution type (see [The `Burn` Distribution Type](#the-burn-distribution-type)). **The only difference from the live implementation's bytecode is the `inflationRate` immutable.**

2. **Upgrade the `EmissionsController` proxy** to the new implementation through the `ProxyAdmin`. The upgrade is queued in the timelock and executed by the Protocol Council (the standard three-phase release: EOA deploy → multisig queue → multisig execute after the timelock delay). No re-initialization is needed. Storage layout, owner, Incentives Committee address, distributions, epoch history, and pause state all carry over unchanged.

3. **Update release configuration**: set the `EMISSIONS_CONTROLLER_EMISSIONS_INFLATION_RATE` environment value to `0` for mainnet (and for testnets, so they match), so that `TestUtils.validateEmissionsControllerImmutables` and later releases keep the zero rate.

No changes to interfaces, storage, events, or other contracts are proposed.

## The `Burn` Distribution Type

The v1.14.1 release adds a `Burn` value to `DistributionType`, specified in [ELIP-018](./ELIP-018_RETIRE.md#additional-change-emissions-burn-distribution-type). When `pressButton()` processes a `Burn` distribution, it unwraps that distribution's EIGEN allotment back into bEIGEN and burns it, so that share of the epoch's emissions never enters circulation.

Between the v1.14.1 upgrade and the zero-rate upgrade, the Incentives Committee can set its distribution weights to a `Burn` distribution, so that net emissions are zero before the mint itself is removed. Once the rate is zero, a `Burn` distribution has nothing to burn. The type stays available, so that if a future ELIP restores emissions, part of each epoch can be burned without a further upgrade.

## Remaining Incentives

EIGEN already distributed to the Incentives Committee — through `Manual` distributions or swept from the `EmissionsController` with `sweep()` — is not affected by the zero rate. Any such EIGEN left over is burned manually by the Incentives Committee, as it has done in the past. This includes any residual swept from the `EmissionsController` after the upgrade, such as the case described under [Security Considerations](#security-considerations).

Until the zero-rate upgrade executes, newly minted emissions can be burned automatically by routing distribution weight to a `Burn` distribution (see [The `Burn` Distribution Type](#the-burn-distribution-type)).

## Future Incentive Programs

With the rate at zero, the Incentives Committee has no new EIGEN to allocate. If inflationary incentives are ever deemed necessary again, the Protocol Council must approve an ELIP to re-enable them. Until then, the Incentives Committee remains dormant; its mandate under [ELIP-012](./ELIP-012.md) can be amended if it is reactivated.

## Behavior after the upgrade

| Function | Behavior with `EMISSIONS_INFLATION_RATE == 0` |
| :---- | :---- |
| `pressButton(length)` | Still callable and does not revert. Mints 0 bEIGEN, wraps 0 EIGEN, marks the epoch `minted`, and advances `totalProcessed`. Every distribution returns early because `totalAmount == 0`, so no `RewardsCoordinator` submissions are made and **no `DistributionProcessed` events are emitted**. |
| `addDistribution` / `updateDistribution` | Still work for the Incentives Committee once the epoch has been processed. Distributions have no economic effect while the rate is zero. |
| `sweep()` | Unchanged. It sends any EIGEN still held by the controller (e.g., from failed submissions in earlier epochs) to the Incentives Committee. |
| bEIGEN minter role | The `EmissionsController` stays an approved bEIGEN minter (see Rationale). With a zero rate it calls `mint(…, 0)`, which mints nothing. |
| Pausing | Unchanged. `PAUSED_TOKEN_FLOWS` can still be set by the pauser. |

A unit test that deploys the `EmissionsController` with `inflationRate = 0` confirmed that `pressButton` succeeds across consecutive epochs, bEIGEN supply does not change, the controller holds no EIGEN, and the Incentives Committee can still call `updateDistribution` and `sweep`. The implementation PR will include this test, a mainnet-fork test of the actual upgrade, and a test covering the mid-epoch execution case described under Security Considerations.

# Rationale

**Why an implementation upgrade rather than pausing?** Pausing `PAUSED_TOKEN_FLOWS` would stop minting, but a pause is an emergency control. The pauser can apply it and the unpauser can remove it outside the ELIP process. A rate of zero hard-coded in the implementation is a formal, governance-ratified monetary commitment. Only another Protocol Council-approved upgrade can reverse it, which is the bar ELIP-012 set for changes to emissions.

**Why not revoke the `EmissionsController`'s bEIGEN minter role?** `pressButton()` calls `BACKING_EIGEN.mint` without a guard, even when the amount is zero. If the minter role were revoked, every `pressButton()` would revert. The epoch would then stay "pressable" indefinitely, which blocks `addDistribution`, `updateDistribution`, and `sweep` (all three require the current epoch to be fully processed). With a zero rate, keeping the role has no economic effect, and it keeps the controller working.

**Why keep the `EmissionsController` deployed at all?** Keeping the contract, the Incentives Committee's permissions, and the distribution configuration in place means a future ELIP can restore emissions, at any rate, with a single implementation upgrade. No redeployment, re-initialization, or reconfiguration of distributions or AVS permissions would be needed.

**Why not route all emissions to a `Burn` distribution instead?** The Incentives Committee could set 100% weight on a `Burn` distribution (v1.14.1) and bring net emissions to zero, and may do so as an interim step. But that still mints and burns the full amount every week, depends on the Committee's continued discretion, and does not change the protocol's formal commitment. A zero rate removes the mint entirely and puts the decision with the Protocol Council, where ELIP-012 placed it.

# Security Considerations

**Immutables must match exactly.** `EMISSIONS_START_TIME` and `EMISSIONS_EPOCH_LENGTH` set epoch numbering, and they index `_epochs` storage. If either differs from the live values, `getCurrentEpoch()` would map onto different epoch slots and could corrupt processed/minted bookkeeping if emissions are ever restored. The deploy script must read these values from the live implementation and assert equality, and the release's `validateEmissionsControllerImmutables` check must pass against mainnet state.

**Mid-epoch execution.** If the upgrade executes *after* an epoch's mint but *before* all of that epoch's distributions are processed (e.g., a `pressButton(length)` call with a small `length`), the remaining distributions compute `totalAmount = 0` and are skipped. The EIGEN already minted for them stays in the controller and can later be swept to the Incentives Committee. To avoid this, execute the upgrade only when `isButtonPressable() == false` for the current epoch, i.e., after that epoch is fully processed. The execution checklist must check this. Any residual that is swept is burned manually ([Remaining Incentives](#remaining-incentives)) and disclosed in the Incentives Committee's transparency report.

**Timing of effect.** The zero rate applies from the first epoch whose `pressButton()` is called after execution. The epoch in progress at execution time, if already minted and processed, is unaffected. Under the guidance above, the last non-zero epoch is the one active when the upgrade executes.

**Event-based monitoring and indexers.** Because zero-amount distributions return before `DistributionProcessed` is emitted, indexers and dashboards that infer liveness from that event will see no events from the button. Monitoring should instead use `getCurrentEpoch()` and `isButtonPressable()`, or the zero change in bEIGEN supply.

**Scope of minting authority.** This proposal only governs emissions from the `EmissionsController`. It does not change the bEIGEN minter role for any other address, the bEIGEN or EIGEN token contracts, or ownership of either token. Reviewers should confirm the set of current bEIGEN minters on-chain as part of evaluation.

**Reversibility.** A future ELIP can restore emissions by upgrading to an implementation with a non-zero rate. Because the immutables are preserved, epoch accounting continues without interruption.

# Impact Summary

## Stakers & Operators

EIGEN rewards from protocol emissions stop from the first epoch after execution. Rewards already submitted to the `RewardsCoordinator` for earlier epochs keep their full duration and stay claimable as usual. AVS-funded rewards are unaffected.

## AVSs

AVSs that currently receive gauge-weighted or manual EIGEN distributions will no longer have protocol-funded incentives sent to their operator sets. AVS-funded rewards submissions, slashing, and all other core functionality are unchanged. Permissions previously granted to the `EmissionsController` or Incentives Committee via the `PermissionController` can stay in place; they have no effect while the rate is zero.

## Incentives Committee

The Incentives Committee keeps its role and its contract permissions (`addDistribution`, `updateDistribution`, `sweep`), but has no newly minted EIGEN to allocate, and burns any EIGEN it still holds from past emissions. It remains dormant; its mandate under [ELIP-012](./ELIP-012.md) can be amended if it is reactivated. Re-enabling inflationary incentives requires a new ELIP ([Future Incentive Programs](#future-incentive-programs)).

## EIGEN Holders

New EIGEN supply from programmatic emissions drops to zero, and EIGEN still held by the Incentives Committee from past emissions is burned. Re-enabling inflationary incentives would require a new ELIP approved by the Protocol Council.

# Action Plan

1. **Idea → Draft:** Publish this ELIP and a corresponding forum post for community feedback. Gather input from the Incentives Committee, AVSs that currently receive distributions, and the operator/staker community.
2. **Implementation:** Open a release PR in `eigenlayer-contracts` that adds the zero-rate release scripts (deploy implementation, queue upgrade, complete upgrade), sets the inflation-rate environment value to `0`, and adds the unit and fork tests described above. No changes to contract source are expected.
3. **Testnet:** Run the upgrade on testnet, then confirm the post-upgrade behavior across at least one full epoch.
4. **Review:** Because no source changes, review focuses on the deploy and upgrade scripts and the immutable checks.
5. **Final → Protocol Council:** Move the forum post to `[FINAL]`. The Protocol Council evaluates within 10 days and publishes its decision.
6. **Execution:** On approval, queue the upgrade in the timelock and publish a Transparency Report with the implementation address, constructor arguments, and Foundry scripts. Execute after the timelock delay, once the current epoch is fully processed. Confirm on-chain that `EMISSIONS_INFLATION_RATE() == 0` and that bEIGEN supply does not change at the next `pressButton()`.
7. **Communications:** Coordinate announcements across Eigen Foundation, Eigen Labs, and the Incentives Committee, including the last epoch with non-zero emissions.

# References & Relevant Discussions

* [ELIP-001: Rewards v2 / Programmatic Incentives](./ELIP-001.md)
* [ELIP-011: Programmatic Incentives v2.0](./ELIP-011.md)
* [ELIP-012: The Incentives Committee](./ELIP-012.md)
* [ELIP-018: RETIRE — Retirement Enabling Terminal, Irreversible Restaking Exit](./ELIP-018_RETIRE.md)
* [ELIP-023: Native Restaking After Glamsterdam](./ELIP-023_Native-Restaking-After-Glamsterdam.md)
* [ELIP-022: Final Rewards Root and Sidecar Deprecation](./ELIP-022_Final-Rewards-Root-and-Sidecar-Deprecation.md)
* [`EmissionsController.sol`](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/src/contracts/core/EmissionsController.sol), [`EmissionsControllerStorage.sol`](https://github.com/Layr-Labs/eigenlayer-contracts/blob/main/src/contracts/core/storage/EmissionsControllerStorage.sol)
* [Protocol Council Charter](../protocol-council-charter.md)
* [Forum discussion: [DRAFT] ELIP-021: Zero EIGEN Emissions](https://forum.eigenlayer.xyz/t/draft-elip-021-zero-eigen-emissions/20585)
