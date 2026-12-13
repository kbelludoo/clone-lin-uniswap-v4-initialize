# clone-lin-uniswap-v4-initialize

Experimental **LIN** clone of Uniswap v4-core `Pool.initialize` leftover
(uint64-scale pool birth function that writes Slot0 from wrap(0)).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/libraries/Pool.sol` sha256 `59c493035ad25d56f24a457e8b40d9d1e3784504b8ff13d171db1eb25c6f128e` blob `65a77a20344b700c200ea4d81e1dca050cc5a647` (BUSL-1.1)
  - `src/types/Slot0.sol` sha256 `378b45486644dc7e49726358e83d0e2fffdaee088d18cac1a3df00d02c3635b4` blob `bd440d586a20ff483c0fcf93a04fb4794e54d10e` (MIT)
  - `src/libraries/TickMath.sol` sha256 `272d4f6d3ff9ae33596ebcdb84a71a3c2d4542ae8fb5c88ddf1aca8043f5d06b` blob `e5dc4adca2983dae7cd159dcd321477973656104` (MIT)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_initialize.lin`](src/lin_uniswap_v4_initialize.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_initialize_c11.c`](test/oracles/uniswap_v4_initialize_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_initialize_kernel.c`](test/oracles/uniswap_v4_initialize_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_initialize/` and `make uniswap-v4-initialize-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint160/uint24/int24/bytes32/Yul Slot0 wrap. Not a production Uniswap v4 Pool.

Named goldens (uint64-scale leftover of `initialize`):

| id | inputs | result |
|---|---|---|
| already(0) | leftover of uninitialized | **0** |
| already(256) | leftover of PoolAlreadyInitialized | **1** |
| not_init(0) | leftover of PoolNotInitialized | **1** |
| tick_at(256) | leftover of 1.0 = 256 leftover of 2^96 | **0** |
| tick_at(257) | leftover of first positive tick | **1** |
| tick_at(255) | leftover of first negative tick | **-1** |
| tick_at(240) | leftover of min leftover | **-16** |
| tick_at(272) | leftover of max leftover | **16** |
| init_slot(0, 256, 3000) | leftover of wrap(0)+setSqrt+setTick+setLpFee protocol=0 | **844424930131968256** unpacks 256\|0\|0\|3000 |
| set_protocol(256, slot, 1000) | leftover of Slot0 pack(256,0,1000,3000) | **844429225099264256** |
| second init / WAD / lp>32767 | leftover of uint160 / 15-bit lp | **ok=0** |

Price, lpFee and before-sqrt are function arguments (Solidity uses storage Slot0 + Yul wrap).
Distinct from Slot0 leftover, TickMath leftover, updateTick leftover, donate leftover, and tickliq leftover.

## Reproduce proofs (in lin-open)

```
make uniswap-v4-initialize-proof
```

## Not claimed

uint160 / uint24 / int24 / bytes32 / Yul Slot0.wrap / TickMath Q64.96.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
Slot0 leftover (cloned separately). TickMath leftover (cloned separately).
updateTick leftover (cloned separately). donate leftover (cloned separately).
tickliq leftover (cloned separately).
