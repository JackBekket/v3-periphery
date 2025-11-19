# Uniswap Lens Package Summary  

The **lens** directory contains four Solidity contracts that together provide a lightweight interface for quoting and executing swaps on Uniswap V3 pools, as well as a small multicall helper.  
All contracts share the same base state (`PeripheryImmutableState`) and use the same set of libraries (SafeCast, TickMath, Path, PoolAddress, CallbackValidation).  

## File structure

```
contracts/
└─ lens/
   ├─ Quoter.sol
   ├─ QuoterV2.sol
   ├─ TickLens.sol
   └─ UniswapInterfaceMulticall.sol
```

---

## 1. `Quoter.sol` – Quote‑only swap helper  

* **Purpose** – Provides a single‑swap quote (`quoteExactInputSingle`) and a multi‑pool quote (`quoteExactInput`).  
* **Key functions**  
  * `constructor(address _factory, address _WETH9)` – initializes the immutable state.  
  * `getPool(address tokenA, address tokenB, uint24 fee) private view` – resolves a pool address from two tokens and a fee.  
  * `uniswapV3SwapCallback(int256 amount0Delta, int256 amount1Delta, bytes memory path)` – external callback invoked by the V3 pool; it parses the revert reason to return the quoted amount.  
  * `parseRevertReason(bytes memory reason) private pure` – helper that decodes the revert data into a single uint256 value.  
  * `quoteExactInputSingle(...) public override returns (uint256)` – performs one swap and reverts with the output amount.  
  * `quoteExactInput(bytes memory path, uint256 amountIn) external override returns (uint256)` – iterates over an entire byte‑encoded path.

* **Environment variables** – none beyond constructor args.  
* **Flags / cmdline arguments** – the contract is deployed with two immutable parameters: `_factory` and `_WETH9`.  

---

## 2. `QuoterV2.sol` – Extended quote helper  

* **Purpose** – Adds exact‑output quoting, gas estimation, and a small counter for initialized ticks.  
* **Key functions**  
  * Same constructor as `Quoter.sol`.  
  * `getPool(...) private view` – identical to the one in `Quoter.sol`.  
  * `uniswapV3SwapCallback(...) external view override` – callback that reverts with a 96‑byte payload (amount, sqrtPriceX96After, tickAfter).  
  * `parseRevertReason(bytes memory reason) private pure` – decodes the revert data.  
  * `handleRevert(...) private view` – helper that reads slot0 again and counts initialized ticks crossed via `PoolTicksCounter`.  
  * `quoteExactInputSingle(...) public override returns (uint256)` – exact‑input single swap.  
  * `quoteExactInput(bytes memory path, uint256 amountIn) external override returns (uint256)` – multi‑swap quote.  
  * `quoteExactOutputSingle(...) public override returns (uint256)` – exact‑output single swap.  
  * `quoteExactOutput(bytes memory path, uint256 amountOut) external override returns (uint256)` – multi‑swap quote.

* **Environment variables** – a transient state variable `amountOutCached` that stores the cached output of an exact‑output leg.  

---

## 3. `TickLens.sol` – Tick data reader  

* **Purpose** – Reads all initialized ticks in a given bitmap word of a pool and returns them as an array of `PopulatedTick`.  
* **Key function** – `getPopulatedTicksInWord(address pool, int16 tickBitmapIndex) public view override returns (PopulatedTick[] memory populatedTicks)`.

---

## 4. `UniswapInterfaceMulticall.sol` – Small multicall helper  

* **Purpose** – Executes an array of arbitrary external calls in a single transaction and returns the block number plus an array of results.  
* **Key functions**  
  * `getCurrentBlockTimestamp() public view returns (uint256)` – helper that reads the current timestamp.  
  * `getEthBalance(address addr) public view returns (uint256)` – helper that reads an address’s ether balance.  
  * `multicall(Call[] memory calls) public returns (uint256 blockNumber, Result[] memory returnData)` – core function that loops over the input array and performs each call with a gas limit.

---

## External → Internal Call Chain  

| External function | Internal helper(s) called | Expected state changes |
|-------------------|--------------------------|------------------------|
| `QuoterV2.quoteExactInputSingle` | `getPool`, pool.swap, callback (`uniswapV3SwapCallback`) → `parseRevertReason` → `handleRevert` | Updates `amountOutCached`; emits revert data that the pool reads. |
| `QuoterV2.quoteExactOutputSingle` | Same chain as above but with negative delta and cached output. |
| `TickLens.getPopulatedTicksInWord` | Reads bitmap, counts bits, allocates array, populates ticks via `IUniswapV3Pool.ticks`. | Returns an array of populated ticks; no persistent state changes. |
| `UniswapInterfaceMulticall.multicall` | Calls each target with gas limit and stores result in memory. | Emits a `Result[]` array to the caller. |

---

## Security & Edge‑Cases  

* **Arithmetic safety** – All arithmetic uses checked math (`SafeCast`, default Solidity 0.8+). No unchecked casts are present.  
* **Callback entry/exit points** – The only external callback is `uniswapV3SwapCallback`; it reverts with a 96‑byte payload that the pool reads as its output amount.  
* **Gas estimation** – `QuoterV2` records gas before and after each swap to compute an estimate; this value can be used by callers to decide optimal amounts.  
* **Potential corner cases**  
  * If a path contains zero pools, `quoteExactInput` will revert with no output; guard against empty paths.  
  * In `TickLens`, if the bitmap word has no set bits, the returned array is empty – callers should handle this case.  
  * The multicall helper assumes that each call’s gas limit is sufficient; a failure in one call will not affect subsequent calls because they are executed sequentially.

---

## How to launch the package  

1. **Deploy** `QuoterV2` (or `Quoter`) with the factory and WETH9 addresses:  
   ```bash
   forge create --constructor-args <factory> <WETH9>
   ```
2. **Quote a single swap** – call `quoteExactInputSingle(tokenIn, tokenOut, fee, amountIn, sqrtPriceLimit)` from an off‑chain script or another contract.  
3. **Quote a multi‑pool path** – call `quoteExactInput(pathBytes, amountIn)`. The returned value is the total output after all legs.  
4. **Read ticks** – call `getPopulatedTicksInWord(poolAddress, wordIndex)` to get all initialized ticks in a bitmap slot.  

---

## Summary of public/external/internal functions  

| Contract | Function | Visibility | Modifiers / notes |
|----------|----------|------------|--------------------|
| QuoterV2 | constructor | external (inherited) | none |
| QuoterV2 | getPool | private view | helper for pool address |
| QuoterV2 | uniswapV3SwapCallback | external view override | callback entry point |
| QuoterV2 | parseRevertReason | private pure | decodes revert data |
| QuoterV2 | handleRevert | private view | aggregates gas estimate |
| QuoterV2 | quoteExactInputSingle | public override | single‑swap quote |
| QuoterV2 | quoteExactInput | external override | multi‑pool quote |
| QuoterV2 | quoteExactOutputSingle | public override | exact‑output single swap |
| QuoterV2 | quoteExactOutput | external override | exact‑output multi swap |
| TickLens | getPopulatedTicksInWord | public view override | reads ticks from bitmap |
| UniswapInterfaceMulticall | getCurrentBlockTimestamp | public view | helper |
| UniswapInterfaceMulticall | getEthBalance | public view | helper |
| UniswapInterfaceMulticall | multicall | public | executes array of calls |

---

## Potential vulnerabilities & testing points  

* **Callback revert data** – ensure that the pool’s `swap()` reverts with exactly 96 bytes; otherwise parsing will fail.  
* **Gas estimation accuracy** – test that `handleRevert` correctly captures gas used for each leg.  
* **Bitmap handling** – verify that `TickLens.getPopulatedTicksInWord` correctly counts and populates ticks when the bitmap has many set bits.  

---