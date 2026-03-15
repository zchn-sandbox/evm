# AGENTS.md — cosmos/evm

## What This Repo Is
cosmos/evm is a Go library that adds EVM (Ethereum Virtual Machine) execution to the Cosmos SDK stack. It bridges Ethereum's execution model with Cosmos SDK's module system, enabling chains to run Solidity smart contracts while retaining full Cosmos SDK interoperability. It is NOT a standalone chain — it is consumed as a library by chains like Evmos.

## Architecture Overview

| Package / Directory | Description | Key Types |
|--------------------|-------------|-----------|
| `x/evm/` | Core EVM execution module | `Keeper`, `MsgEthereumTx`, `EVMConfig` |
| `x/evm/statedb/` | Bridges EVM StateDB interface with Cosmos KV store | `StateDB`, `Account`, `Stateconf` |
| `x/erc20/` | ERC20 ↔ Cosmos SDK bank token bridge | `Keeper`, `MsgConvertCoin`, `TokenPair` |
| `x/feemarket/` | EIP-1559 dynamic fee module | `Keeper`, `BaseFee`, `Params` |
| `precompiles/` | Native Go implementations of EVM precompiled contracts | `ABI`, `PrecompileAddress` |
| `precompiles/staking/` | Cosmos staking via Solidity interface | `StakingPrecompile` |
| `precompiles/bank/` | Cosmos bank via Solidity interface | `BankPrecompile` |
| `precompiles/ics20/` | IBC token transfer via Solidity interface | `ICS20Precompile` |
| `evmd/` | Example chain implementation using cosmos/evm | — |
| `eips/` | Custom EIP extensions system | `EIP`, `ExtendedEIPs` |
| `mempool/` | Custom EVM-aware mempool | `EthPriorityNonceMempool` |

## Scope Boundaries
- This repo is a **library** — it does NOT contain a runnable chain binary (see `evmd/` for an example chain)
- IBC packet relay logic lives in `cosmos/ibc-go`, not here
- Cosmos SDK base modules (x/auth, x/bank, x/staking) live in `cosmos/cosmos-sdk`
- This repo wraps cosmos-sdk modules but does not fork them

## Critical: v0.6.0 Breaking Change
**The IBC Transfer wrapper has been removed in v0.6.0.** Any code that used the old IBC transfer middleware must now use the `precompiles/ics20` precompile directly. Do NOT reintroduce the old IBC Transfer wrapper.

## Krakatoa Feature Flag
The `operate_exclusively` config flag enables "krakatoa" features (experimental next-gen store/execution integration with cosmos-sdk main branch). This is NOT enabled by default. Do not assume it is active unless explicitly configured.

## Development Workflow

### Build & Test
```bash
make build             # Build the example chain (evmd/)
make test-unit         # Run unit tests
make test-unit-cover   # With coverage
make lint              # golangci-lint
make fuzz              # Fuzz tests
make test-solidity     # Run Solidity test suite (requires node/hardhat)
make benchmark         # Benchmarks
```

### Pre-Push Checklist
1. `make lint` passes
2. `make test-unit` passes
3. If adding a precompile: update `precompiles/` registry and add Solidity interface
4. Add CHANGELOG entry
5. Update `.cosmos-module.yaml` if module structure changes

## Coding Conventions
- Precompiles must implement the `vm.PrecompiledContract` interface
- StateDB methods must be thread-safe — the EVM may call them concurrently
- All precompile addresses are fixed constants — do NOT change them between versions
- Use `sdk.Context` not `context.Context` for Cosmos operations
- EVM and Cosmos error types are separate — always convert at boundaries

## Commit Conventions
```
feat(evm): add new opcode support
fix(statedb): fix race condition in journal replay
feat(precompiles/staking): add redelegate method
fix(erc20): handle zero-value conversions
chore(deps): bump cosmos-sdk to v0.53.6
```

## Key Invariants
| Invariant | Description |
|-----------|-------------|
| StateDB consistency | StateDB root after tx commit must match Cosmos KV store root |
| Precompile addresses fixed | Precompile contract addresses NEVER change between upgrades |
| ERC20-bank parity | ICS20 token pairs must have matching supply in both ERC20 and bank module |
| Gas accounting | EVM gas consumed must be reflected in the Cosmos tx fee |

## Known Footguns
- **StateDB is stateful within a tx** — do not reuse StateDB across transactions
- **Precompile ABI changes are breaking** — Solidity contracts compiled against old ABI will break if you change method signatures
- **EIP activation is chain-specific** — check `EVMConfig.ChainConfig` before assuming an EIP is active
- **The `eips/` system is custom** — CometBFT/Cosmos-specific EIPs not in the upstream Ethereum spec live here
