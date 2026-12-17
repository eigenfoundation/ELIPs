# ELIP-020: Self-Service EigenLayer

| Author(s) | Created | Status | References | Discussions |
| :---- | :---- | :---- | :---- | :---- |
| [Matt Curtis](mailto:matt.curtis@eigenlabs.org) | 2026-12-15 | `draft` | [ELIP-018](./ELIP-018_RETIRE.md), [ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md), [ELIP-021](./ELIP-021_Zero-EIGEN-Emissions.md), [ELIP-022](./ELIP-022_Final-Rewards-Root-and-Sidecar-Deprecation.md) | [Forum Discussion](https://forum.eigenlayer.xyz/t/draft-elip-020-self-service-eigenlayer/20584) |

---

# Executive Summary

This ELIP defines the scope of a **permissionless, self-service EigenLayer**: the set of core capabilities that remain supported, and the role Eigen Labs will play in maintaining them.

The core capabilities are **permissionless staking, delegation, allocation, slashing and redistribution**. Together they constitute a feature-complete, fully functioning protocol. Developers must be able to build AVSs on these capabilities alone, without relying on ancillary middleware built or run by Eigen Labs.

Going forward, Eigen Labs' contributions will be limited to **protocol and smart contract security and maintenance**.

This ELIP proposes no contract upgrades. It sets the scope that a set of companion proposals implement:

* [ELIP-018](./ELIP-018_RETIRE.md) and [ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md) end support for restaking new native ETH, while keeping a permanent exit path for existing EigenPods.
* [ELIP-021](./ELIP-021_Zero-EIGEN-Emissions.md) ends programmatic EIGEN emissions.
* [ELIP-022](./ELIP-022_Final-Rewards-Root-and-Sidecar-Deprecation.md) winds down the off-chain rewards pipeline that Eigen Labs operates.

This ELIP itself formally shuts down the multichain verification system, which has never been used in production.

# Motivation

EigenLayer's core contracts already run entirely on-chain and permissionlessly. Around them, Eigen Labs has built and operated a range of subsidies, hosted services and middleware: inflation-funded incentives, the off-chain rewards pipeline, beacon chain proof support for native restaking, and tooling that some AVSs and operators have come to depend on. Much of this support infrastructure no longer justifies continued investment.

Eigen Labs has worked closely with AVS teams and operators to define which capabilities a self-service EigenLayer must keep. This ELIP records that scope so that:

* **AVSs, operators and stakers** know which capabilities they can continue to rely on, and which services are being retired.
* **The Protocol Council and the community** have a single reference against which the companion proposals, and any future proposals, can be evaluated.
* **Eigen Labs' ongoing commitments** are stated explicitly and are limited to what a self-service protocol needs.

# Specification

## Core Capabilities

The following capabilities remain supported. Each is permissionless and requires no infrastructure operated by Eigen Labs.

| Capability | What it covers | Contracts |
| :---- | :---- | :---- |
| **Staking** | Depositing into and withdrawing from ERC-20 strategies, including permissionless strategy creation | `StrategyManager`, `StrategyFactory`, strategies |
| **Delegation** | Operator registration and metadata, delegating stake to operators, and the slashing-aware withdrawal queue | `DelegationManager` |
| **Allocation** | Operator sets, registration to operator sets, and allocating slashable stake to them | `AllocationManager` |
| **Slashing** | Slashing allocated stake by an operator set's AVS | `AllocationManager`, `DelegationManager`, `StrategyManager` |
| **Redistribution** | Redirecting slashed funds to an operator set's redistribution recipient | `AllocationManager`, `StrategyManager` |
| **Permissions** | Delegating an account's actions to appointees | `PermissionController` |

**Staking means ERC-20 strategy deposits.** Restaking new native ETH through EigenPods is no longer supported ([ELIP-018](./ELIP-018_RETIRE.md)). Beacon chain ETH allocations and slashing through EigenPods are paused indefinitely, and beacon chain proof verification will not be upgraded for new Ethereum forks. Existing Pod Owners keep a supported path to exit: the standard withdrawal flow for shares proven before the Glamsterdam fork ([ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md)), and `disablePod` and `withdrawDisabledPodETH` for everything else.

## Other On-Chain Components

The following contracts remain deployed and usable on-chain. None of them depends on infrastructure operated by Eigen Labs.

| Component | Status |
| :---- | :---- |
| `AVSDirectory` | Remains available as the legacy registration mechanism for AVSs that do not use operator sets. |
| `KeyRegistrar` | Remains usable on-chain for operators to register keys for operator sets. |
| `ReleaseManager` | Remains usable on-chain for AVSs to publish software releases and metadata for their operator sets. |
| `ProtocolRegistry` | Remains on-chain as the registry of protocol deployments and versions. |
| `DurationVaultStrategy` | Remains usable on-chain. Any reward commitments to a vault's depositors must be made and fulfilled outside EigenLayer, because rewards submitted through the `RewardsCoordinator` end with the final root ([ELIP-022](./ELIP-022_Final-Rewards-Root-and-Sidecar-Deprecation.md)). |

## Multichain Shutdown

The multichain verification system has never been used in production and is shut down by this ELIP. It comprises:

* `CrossChainRegistry`, where AVSs register operator sets for transport to other chains;
* `OperatorTableUpdater`, which receives operator tables on each destination chain;
* `BN254CertificateVerifier` and `ECDSACertificateVerifier`, which verify operator certificates against those tables;
* `TaskMailbox`, the task framework built on the certificate verifiers ([ELIP-010](./ELIP-010.md)); and
* the operator-table generation and cross-chain transport service.

Eigen Labs will stop generating and transporting operator tables, and will retire its infrastructure on other chains. So that the contracts do not appear to still work, this ELIP proposes pausing every function that registers, configures or updates the system:

| Contract | Pause flag (bit) | Functions paused |
| :---- | :---- | :---- |
| `CrossChainRegistry` | `PAUSED_GENERATION_RESERVATIONS` (0) | `createGenerationReservation`, `removeGenerationReservation` |
| | `PAUSED_OPERATOR_TABLE_CALCULATOR` (1) | `setOperatorTableCalculator` |
| | `PAUSED_OPERATOR_SET_CONFIG` (2) | `setOperatorSetConfig` |
| | `PAUSED_CHAIN_WHITELIST` (3) | `addChainIDsToWhitelist`, `removeChainIDsFromWhitelist` |
| `OperatorTableUpdater` (each chain where deployed) | `PAUSED_GLOBAL_ROOT_UPDATE` (0) | `confirmGlobalTableRoot` |
| | `PAUSED_OPERATOR_TABLE_UPDATE` (1) | `updateOperatorTable` |

Pausing generation reservations stops new operator sets from being registered for transport. The certificate verifiers' `updateOperatorTable` can only be called by the `OperatorTableUpdater`, so pausing it also freezes the verifiers' tables. The verifiers' view functions remain callable against the last tables posted, and should not be relied on.

The pauses follow the existing `Pausable` convention: each `pause` call sets the full bitmask, ORed with the current `paused()` value. Setting all four `CrossChainRegistry` flags is mask `0xF`; setting both `OperatorTableUpdater` flags is mask `0x3`. Only the owner-only `setTableUpdateCadence` (`CrossChainRegistry`) and the owner-only configuration functions on `OperatorTableUpdater` remain unpaused, and they have no effect without table transport.

**`TaskMailbox` cannot be paused.** It has no pause controls, so `registerExecutorOperatorSet`, `setExecutorOperatorSetTaskConfig` and `createTask` remain callable. Once table transport stops, a task created through it can never receive a verifiable result, because no new operator tables will be posted. `refundFee` remains available to recover a task's fee.

This ELIP does not upgrade `TaskMailbox`; it is documented as shut down and no longer supported. AVSs and operators should not register with it or create tasks through it.

## Retired Subsidies and Services

The following are retired by the companion proposals:

| Retired | Proposal | What remains |
| :---- | :---- | :---- |
| Restaking new native ETH | [ELIP-018](./ELIP-018_RETIRE.md), [ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md) | A permanent exit path for existing EigenPods |
| Programmatic EIGEN emissions | [ELIP-021](./ELIP-021_Zero-EIGEN-Emissions.md) | The `EmissionsController`, at a zero rate. Restoring emissions would require a new ELIP |
| The off-chain rewards pipeline (sidecar, root posting, claim-proof API) | [ELIP-022](./ELIP-022_Final-Rewards-Root-and-Sidecar-Deprecation.md) | Claims against the final distribution root, indefinitely and without Eigen Labs infrastructure. The sidecar keeps running until replacement backend services for the hosted app are in place |
| EigenPod proof generation and checkpoint automation | [ELIP-018](./ELIP-018_RETIRE.md), [ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md) | Proofless checkpoints and the `disablePod` exit path, which need no proofs |
| Multichain verification and cross-chain stake updates | This ELIP ([Multichain Shutdown](#multichain-shutdown)) | None |

AVSs that want to reward operators and stakers after ELIP-022 can do so directly, outside EigenLayer's core contracts.

**The hosted EigenLayer app remains live.** It will be replaced by a smaller interface and backend that support only the core capabilities, withdrawals and reward claims. That replacement is what allows the rewards sidecar to be shut down ([ELIP-022](./ELIP-022_Final-Rewards-Root-and-Sidecar-Deprecation.md)). Middleware and tooling that Eigen Labs builds or runs, beyond the core capabilities and the hosted app, is not part of the supported scope. AVSs should not depend on it for their core operation. This includes the hosted testnet front ends and APIs, whose retirement has already been announced, DevKit and the AVS SDK, which are no longer under active development, and the [eigenlayer-middleware](https://github.com/Layr-Labs/eigenlayer-middleware) contracts. The middleware contracts are example implementations that Eigen Labs will no longer maintain. AVSs that have deployed them own those deployments, which keep working on-chain but will not receive fixes or compatibility updates from Eigen Labs. Open-source code remains available for anyone to run or maintain.

## Eigen Labs' Role

Eigen Labs' ongoing contributions are limited to the security and maintenance of the core capabilities:

* **Monitoring** the core contracts on mainnet for vulnerabilities and other threats to contract security.
* **Critical fixes** to the core contracts, through the existing ELIP and Protocol Council process, including emergency use of the existing pause controls.
* **Compatibility updates** needed to keep the core capabilities working, for example after an Ethereum fork that affects them. This does not include beacon chain proof verification for native restaking, which will not be upgraded ([ELIP-018](./ELIP-018_RETIRE.md)).
* **The hosted EigenLayer app** on mainnet, and its replacement by a smaller interface for the core capabilities.

**Slashing decisions belong to AVSs and their participants.** Eigen Labs' monitoring is for the security of the contracts. It does not review, approve or contest individual slashing or redistribution events. Operators and stakers are responsible for evaluating the AVSs and Operators they allocate to, including how those AVSs slash and where redistributed funds go.

Eigen Labs does not commit to building new protocol features, operating other hosted services for AVSs or operators, or funding incentives. Any of these could still be proposed by anyone through an ELIP.

## Governance

Governance is unchanged. Upgrades to the core contracts continue to go through the ELIP process and require Protocol Council approval, and the existing pauser and unpauser roles remain in place. Any proposal to extend the supported scope, or to reintroduce a retired subsidy or service, is made through a new ELIP.

# Rationale

**Why define the scope explicitly?** The companion proposals each retire one subsidy or service. Taken together, they change what participants can expect from EigenLayer. Stating the remaining scope in one place gives AVSs, operators and stakers a clear basis for their own plans, and gives governance a reference point for evaluating future proposals.

**Why these capabilities?** Staking, delegation, allocation, slashing and redistribution are what an AVS needs to secure itself with restaked assets, and all of them already operate on-chain without Eigen Labs infrastructure. Capabilities that depend on services Eigen Labs runs cannot be self-service unless someone else takes over those services, so they fall outside the core.

**Why limit Eigen Labs' role to security and maintenance?** A self-service protocol still needs its contracts kept safe and working, but it should not depend on a single company to operate services or fund participation. Limiting the commitment to monitoring, critical fixes and compatibility updates keeps the protocol safe while removing that dependency.

# Security Considerations

This ELIP upgrades no contracts. Its only on-chain action is pausing the multichain contracts. Its security relevance is in what Eigen Labs continues to do:

* **The multichain system is shut down, not left unmaintained.** Pausing `CrossChainRegistry` and `OperatorTableUpdater` prevents new registrations, configuration and table updates, so the system cannot appear to be working. Because it has never been used in production, no AVS depends on it. `TaskMailbox` cannot be paused, so it remains callable; tasks created through it can no longer receive verifiable results.

* **Monitoring and critical fixes continue.** The pause controls and the ELIP and Protocol Council process for upgrades are unchanged, so the response to a vulnerability in the core contracts is unaffected.
* **Slashing is not adjudicated.** Monitoring covers contract security, not the merits of individual slashing or redistribution events. Operators and stakers bear the risk of the AVSs they allocate to.
* **Retired components are not maintained.** Integrations that depend on retired services or middleware should migrate before support ends. Components outside the core scope may stop receiving fixes or compatibility updates.
* **Native restaking is exit-only.** Because beacon chain proof verification will not be upgraded, the security of existing EigenPods after the Glamsterdam fork rests on the design in [ELIP-018](./ELIP-018_RETIRE.md) and [ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md), not on future proof updates.

# Impact Summary

* **AVSs:** Can continue to build on staking, delegation, allocation, slashing and redistribution without Eigen Labs-run middleware. The multichain verification system and `TaskMailbox` are shut down. Protocol-funded incentives end ([ELIP-021](./ELIP-021_Zero-EIGEN-Emissions.md)), and after the final root, no one, including Eigen Labs and AVSs, can distribute rewards through the `RewardsCoordinator` ([ELIP-022](./ELIP-022_Final-Rewards-Root-and-Sidecar-Deprecation.md)).
* **Operators:** Registration, delegation, allocation and slashing continue unchanged. Hosted tooling outside the core scope may be retired.
* **Stakers:** ERC-20 strategy staking and delegation continue. Native ETH restakers keep a supported exit path ([ELIP-018](./ELIP-018_RETIRE.md), [ELIP-023](./ELIP-023_Native-Restaking-After-Glamsterdam.md)). Rewards earned up to the final root remain claimable indefinitely.
* **EIGEN Holders:** Programmatic emissions end ([ELIP-021](./ELIP-021_Zero-EIGEN-Emissions.md)).

# Action Plan

1. **Publication:** Publish this ELIP alongside its companion proposals and a forum post for community feedback.
2. **Companion proposals:** Each companion ELIP follows its own implementation, audit and Protocol Council review.
3. **Approval:** The Protocol Council evaluates this ELIP as a statement of scope.
4. **Multichain shutdown:** On approval, pause all functions listed under [Multichain Shutdown](#multichain-shutdown) on `CrossChainRegistry` and on `OperatorTableUpdater` on each chain where it is deployed. Stop operator-table generation and transport, and retire the supporting infrastructure on other chains.
5. **Documentation and tooling:** Update the documentation, hosted app and CLI to remove retired features and reflect the supported scope.

# References & Relevant Discussions

* [ELIP-018: RETIRE — Retirement Enabling Terminal, Irreversible Restaking Exit](./ELIP-018_RETIRE.md)
* [ELIP-023: Native Restaking After Glamsterdam](./ELIP-023_Native-Restaking-After-Glamsterdam.md)
* [ELIP-021: Zero EIGEN Emissions](./ELIP-021_Zero-EIGEN-Emissions.md)
* [ELIP-022: Final Rewards Root and Sidecar Deprecation](./ELIP-022_Final-Rewards-Root-and-Sidecar-Deprecation.md)
* [ELIP-008: EigenLayer Multi-Chain Verification](./ELIP-008.md)
* [ELIP-010: Mailbox for Hourglass, a Task-Based AVS Framework](./ELIP-010.md)
* [Protocol Council Charter](../protocol-council-charter.md)
* [Forum discussion: [DRAFT] ELIP-020: Self-Service EigenLayer](https://forum.eigenlayer.xyz/t/draft-elip-020-self-service-eigenlayer/20584)
