# Design: x/evm

> Last updated: 2026-03-15 | Status: current

## What This Is
The x/evm module embeds go-ethereum's EVM into the Cosmos SDK module system. It processes Ethereum transactions (`MsgEthereumTx`), manages EVM state via a custom `StateDB` implementation that bridges go-ethereum's state interface with the Cosmos KV store, and hosts the precompile framework for native Cosmos functionality accessible from Solidity.

## Key Design Decisions
- **StateDB bridge:** Rather than running go-ethereum's full state trie, x/evm implements `vm.StateDB` using the Cosmos KV store. This means EVM state and Cosmos state share the same underlying storage and are committed atomically in `FinalizeBlock`.
- **MsgEthereumTx wrapping:** Ethereum transactions are wrapped in a Cosmos SDK `Msg` type so they participate in the normal ante/post handler chain. This allows Cosmos-level fee deduction and authentication before EVM execution.
- **Precompile framework:** Native Cosmos operations (staking, bank, IBC) are exposed to Solidity via fixed-address precompiles. The precompile ABI is the interface contract — never change existing method signatures.
- **krakatoa flag:** `operate_exclusively` config gates next-gen store integration. Off by default.

## What Was Considered and Rejected
- **Full go-ethereum state trie:** Using Ethereum's MPT (Merkle Patricia Trie) natively would break Cosmos SDK's store interface and make IBC proofs impossible. The StateDB bridge avoids this.
- **IBC Transfer wrapper (removed in v0.6.0):** The old IBC Transfer middleware was removed because the `precompiles/ics20` precompile covers the same functionality with better composability.

## Invariants
- StateDB root after `Commit()` must match the Cosmos KV store state
- `MsgEthereumTx.From` must match the recovered signer of the transaction hash
- EVM gas consumed is always reflected in the Cosmos `GasInfo` response
- Precompile addresses are immutable across upgrades

## Known Limitations
- StateDB is not thread-safe within a single block — transactions are executed sequentially (BlockSTM parallel execution lives in cosmos-sdk, not here)
- EVM and Cosmos error types are different worlds — conversion at the boundary is manual and error-prone
