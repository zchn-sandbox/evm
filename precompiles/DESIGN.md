# Design: precompiles

> Last updated: 2026-03-15 | Status: current

## What This Is
Precompiles are native Go contracts deployed at fixed EVM addresses that expose Cosmos SDK functionality to Solidity smart contracts. They implement go-ethereum's `vm.PrecompiledContract` interface, meaning the EVM calls them like any other precompile (address 0x0001, 0x0002, etc. are standard Ethereum; cosmos/evm adds custom addresses).

## Key Design Decisions
- **Fixed addresses:** Each precompile has a hardcoded address. Changing it would break every Solidity contract that calls it. Add new precompiles, never modify addresses.
- **ABI as contract:** The Solidity ABI defines the interface. Once deployed on a live chain, ABI method signatures are immutable. New methods can be added; existing ones cannot change signature.
- **Run + RunStateful:** Stateful precompiles (that write Cosmos state) use `RunStateful(ctx, ...)` instead of the standard `Run(input)`. The EVM Keeper injects the `sdk.Context`.

## What Was Considered and Rejected
- **Dynamic precompile registration:** Allowing chains to register precompiles at arbitrary addresses at runtime — rejected because it would break address determinism across chains.

## Invariants
- Precompile addresses never change between versions
- ABI method selectors (first 4 bytes of keccak256 of signature) never change for existing methods
- Stateful precompiles emit Cosmos events in addition to EVM logs

## Known Limitations
- Gas accounting for precompiles is manually defined — incorrect gas values can enable DoS
- Error messages from precompile reverts must be ABI-encoded to be usable in Solidity `try/catch`
