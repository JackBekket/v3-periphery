# contracts/lens/Quoter.sol  
# Quoter Contract Summary    
  
## Package / Component    
**Quoter** – a helper contract that provides quote‑only swap calculations for Uniswap V3 pools. It implements the `IQuoter` interface and the callback required by `IUniswapV3SwapCallback`. The contract is intended to be used off‑chain (e.g., in a front‑end or a script) to compute expected amounts before executing a real swap.  
  
## Imports    
| Path | Purpose |  
|------|---------|  
| `@uniswap/v3-core/contracts/libraries/SafeCast.sol` | Provides `toInt256()` and other casting helpers. |  
| `@uniswap/v3-core/contracts/libraries/TickMath.sol` | Constants for price limits (`MIN_SQRT_RATIO`, `MAX_SQRT_RATIO`). |  
| `@uniswap/v3-core/contracts/interfaces/IUniswapV3Pool.sol` | Interface to call `.swap()` on a V3 pool. |  
| `@uniswap/v3-core/contracts/interfaces/callback/IUniswapV3SwapCallback.sol` | Callback interface that the pool will invoke after a swap. |  
| `../interfaces/IQuoter.sol` | Public interface for quote functions. |  
| `../base/PeripheryImmutableState.sol` | Base contract holding immutable state (`factory`, `_WETH9`). |  
| `../libraries/Path.sol` | Library to decode and manipulate the byte‑encoded path. |  
| `../libraries/PoolAddress.sol` | Computes pool addresses from token pair + fee. |  
| `../libraries/CallbackValidation.sol` | Validates that a callback originates from an expected pool. |  
  
## External Data / Input Sources    
* **Factory address** – stored in `PeripheryImmutableState`.    
* **WETH9 address** – also stored in the base contract.    
* **Path bytes** – passed to quote functions; decoded into token pairs and fee.    
* **Amount values** – either `amountIn` (exact‑input) or `amountOut` (exact‑output).    
  
## TODO List    
No explicit `TODO:` comments are present, but the following items could be considered for future work:    
1. Add gas‑optimizations to the callback revert logic.    
2. Cache intermediate amounts in `quoteExactInput/Output` loops to avoid repeated decoding.    
  
---  
  
# Major Code Parts (Markdown Subheaders)  
  
## Constructor    
```solidity  
constructor(address _factory, address _WETH9) PeripheryImmutableState(_factory, _WETH9) {}  
```  
Initialises the immutable state inherited from `PeripheryImmutableState`. No additional logic is required.  
  
## `getPool` – Private View Helper    
Retrieves a pool contract instance for a given token pair and fee.    
```solidity  
function getPool(address tokenA, address tokenB, uint24 fee) private view returns (IUniswapV3Pool)  
```  
* Uses `PoolAddress.getPoolKey()` to build the key.    
* Calls `PoolAddress.computeAddress(factory, …)` to obtain the pool address.    
  
## Callback – `uniswapV3SwapCallback`    
External callback invoked by a V3 pool after a swap.    
```solidity  
function uniswapV3SwapCallback(int256 amount0Delta, int256 amount1Delta, bytes memory path) external view override  
```  
* Decodes the first pool from `path`.    
* Validates the callback origin via `CallbackValidation.verifyCallback()`.    
* Determines whether the swap was exact‑input or exact‑output (`isExactInput`).    
* Uses inline assembly to revert with either the amount received (exact‑input) or the amount to pay (exact‑output).    
  
## Revert Reason Parser – `parseRevertReason`    
Private pure helper that extracts a numeric quote from a revert reason.    
```solidity  
function parseRevertReason(bytes memory reason) private pure returns (uint256)  
```  
* Handles two cases: 32‑byte or longer revert data.    
* Uses `abi.decode()` to return the amount.  
  
## Exact‑Input Single Swap – `quoteExactInputSingle`    
Public function that performs a single swap and returns the output amount.    
```solidity  
function quoteExactInputSingle(address tokenIn, address tokenOut, uint24 fee, uint256 amountIn, uint160 sqrtPriceLimitX96) public override returns (uint256 amountOut)  
```  
* Determines `zeroForOne` flag.    
* Calls `getPool(...).swap()` with the appropriate parameters.    
* Uses a `try/catch` block to recover from revert and parse the quote.  
  
## Exact‑Input Multi‑Swap – `quoteExactInput`    
External function that iterates over an entire path of pools.    
```solidity  
function quoteExactInput(bytes memory path, uint256 amountIn) external override returns (uint256 amountOut)  
```  
* While loop decodes each pool, calls `quoteExactInputSingle`, and updates the input for the next iteration.    
  
## Exact‑Output Single Swap – `quoteExactOutputSingle`    
Public function that performs a single swap in exact‑output mode.    
```solidity  
function quoteExactOutputSingle(address tokenIn, address tokenOut, uint24 fee, uint256 amountOut, uint160 sqrtPriceLimitX96) public override returns (uint256 amountIn)  
```  
* Caches the output amount if no price limit is supplied (`amountOutCached`).    
* Calls `getPool(...).swap()` with negative delta to indicate exact‑output.    
  
## Exact‑Output Multi‑Swap – `quoteExactOutput`    
External function that iterates over a path of pools for an exact‑output quote.    
```solidity  
function quoteExactOutput(bytes memory path, uint256 amountOut) external override returns (uint256 amountIn)  
```  
* Similar loop logic to `quoteExactInput`, but the order of decoded tokens is reversed.  
  
---  
  
# Security & Edge‑Cases    
  
| Item | Notes |  
|------|-------|  
| **Arithmetic safety** | All arithmetic uses checked math (`SafeCast` for int256 conversions). No unchecked casts are present. |  
| **State variable packing** | Only one state variable (`amountOutCached`) exists; it could be packed with other immutable data if needed. |  
| **Callback entry/exit points** | `uniswapV3SwapCallback` is the sole external entry point for a pool’s callback. It reverts with the amount to pay or received, which will be read by the calling pool. |  
| **Public / External / Internal functions** | - `getPool`: private view<br>- `uniswapV3SwapCallback`: external view override<br>- `parseRevertReason`: private pure<br>- `quoteExactInputSingle`, `quoteExactOutputSingle`: public override<br>- `quoteExactInput`, `quoteExactOutput`: external override |  
| **Emit calls** | None in this contract; all communication is via revert data. |  
| **Modifiers** | Uses libraries: `Path for bytes` and `SafeCast for uint256`. No custom modifiers are defined. |  
| **Assert / Require** | Only one explicit `require()` in the callback to ensure a non‑zero delta. |  
| **Potential corner cases** | • If `sqrtPriceLimitX96 == 0`, the contract uses default limits (`MIN_SQRT_RATIO + 1` or `MAX_SQRT_RATIO - 1`).<br>• The callback assumes that the pool will revert with a 32‑byte reason; if not, parsing may fail. |  
  
All arithmetic operations are checked via SafeCast and int256 conversions. The contract is gas‑inefficient due to multiple external calls in loops but is intended for off‑chain usage.  
  
---  
  
# contracts/lens/QuoterV2.sol  
# QuoterV2 – Quote‑generation helper  
  
**Package / component name**    
`QuoterV2` – a contract that provides quotes for swaps on Uniswap V3 pools, without actually executing the swap. It is intended to be called off‑chain (e.g., by a front‑end) and then used in a subsequent on‑chain transaction.  
  
## Imports  
  
| Import | Purpose |  
|--------|---------|  
| `@uniswap/v3-core/contracts/libraries/SafeCast.sol` | Provides checked conversions between `uint256` and other types. |  
| `@uniswap/v3-core/contracts/libraries/TickMath.sol` | Tick‑related math constants (e.g., `MIN_SQRT_RATIO`, `MAX_SQRT_RATIO`). |  
| `@uniswap/v3-core/contracts/libraries/TickBitmap.sol` | Bitmap utilities for tick handling. |  
| `@uniswap/v3-core/contracts/interfaces/IUniswapV3Pool.sol` | Interface to a V3 pool (used for `swap()` and reading slot0). |  
| `@uniswap/v3-core/contracts/interfaces/callback/IUniswapV3SwapCallback.sol` | Callback interface that the pool will call back into this contract. |  
| `../interfaces/IQuoterV2.sol` | External interface defining the public quote functions. |  
| `../base/PeripheryImmutableState.sol` | Base contract providing immutable state (`factory`, `WETH9`). |  
| `../libraries/Path.sol` | Bytes‑path utilities (decode, skip, etc.). |  
| `../libraries/PoolAddress.sol` | Compute pool address from token pair and fee. |  
| `../libraries/CallbackValidation.sol` | Validation helper for swap callbacks. |  
| `../libraries/PoolTicksCounter.sol` | Counter of initialized ticks in a pool. |  
  
## External data & input sources  
  
* **State** – one transient variable:    
  ```solidity  
  uint256 private amountOutCached;  
  ```  
* **Inputs** –    
  * `path` (bytes) used by the quote functions to describe a series of pools.    
  * `params` structs (`QuoteExactInputSingleParams`, `QuoteExactOutputSingleParams`) defined in `IQuoterV2`.    
  * `amountIn / amountOut` values passed into the quote functions.  
  
## TODO list  
  
No explicit `TODO:` comments were found; all logic is already implemented.    
  
---  
  
# Major code parts (summarised)  
  
### Constructor  
```solidity  
constructor(address _factory, address _WETH9) PeripheryImmutableState(_factory, _WETH9) {}  
```  
Initialises the base contract with factory and WETH9 addresses.  
  
### `getPool` – private view helper    
Computes a pool address from two tokens and fee using `PoolAddress.computeAddress`. Returns an `IUniswapV3Pool`.  
  
### `uniswapV3SwapCallback` – external callback    
Called by a V3 pool during a swap.    
* Validates the callback with `CallbackValidation.verifyCallback`.    
* Determines whether the swap was exact‑input or exact‑output based on `amount0Delta`.    
* Loads slot0 data (`sqrtPriceX96After`, `tickAfter`).    
* Uses inline assembly to revert with 96 bytes of data (amount, sqrt price, tick).    
  
### `parseRevertReason` – private pure helper    
Decodes the revert reason returned by a pool swap into `(amount, sqrtPriceX96After, tickAfter)`.  
  
### `handleRevert` – private view helper    
* Reads slot0 again to get `tickBefore`.    
* Calls `parseRevertReason`.    
* Counts initialized ticks crossed via `PoolTicksCounter.countInitializedTicksCrossed`.    
* Returns a tuple of `(amount, sqrtPriceX96After, initializedTicksCrossed, gasEstimate)`.  
  
### `quoteExactInputSingle` – public override    
Quotes a single swap (exact‑input).    
* Determines direction (`zeroForOne`).    
* Calls the pool’s `swap()` with the encoded path.    
* Catches revert to compute gas estimate and returns via `handleRevert`.  
  
### `quoteExactInput` – public override    
Quotes a multi‑pool exact‑input path.    
* Iteratively calls `quoteExactInputSingle`, updates `amountIn` for next leg, stores results in arrays.  
  
### `quoteExactOutputSingle` – public override    
Quotes a single swap (exact‑output).    
* Similar to `quoteExactInputSingle` but uses negative amount and caches output amount if no price limit is supplied.  
  
### `quoteExactOutput` – public override    
Quotes a multi‑pool exact‑output path.    
* Iteratively calls `quoteExactOutputSingle`, updates `amountOut` for next leg, stores results in arrays.  
  
---  
  
# Security & edge‑case notes  
  
| Item | Detail |  
|------|--------|  
| **Arithmetic safety** | All conversions use `SafeCast` (`toInt256()`) and inline assembly to revert with 96 bytes. No unchecked casts are present. |  
| **State variable packing** | Only one transient state variable (`amountOutCached`). Could be packed with other cached values if needed, but currently fine. |  
| **Constructor arguments** | Base contract receives `_factory` and `_WETH9`. Ensure these are correct before deployment. |  
| **Public / external functions** | `getPool` (private), `uniswapV3SwapCallback` (external view override), `parseRevertReason` (private pure), `handleRevert` (private view), `quoteExactInputSingle`, `quoteExactInput`, `quoteExactOutputSingle`, `quoteExactOutput`. |  
| **Emit / revert calls** | The callback uses `revert(ptr, 96)` to return data; this is the only external emit. |  
| **Modifier coverage** | Uses `Path for bytes`, `SafeCast for uint256`, and `PoolTicksCounter for IUniswapV3Pool`. No custom modifiers defined. |  
| **Gas estimation** | Each quote function records gas before/after a swap to compute an estimate; the callback reverts with this data. |  
| **Edge cases** | * Exact‑input vs exact‑output handling is symmetrical.    
* The code assumes `path.hasMultiplePools()` correctly indicates remaining pools.    
* Revert reason length check ensures 96 bytes; if not, it reverts with an error string. |  
  
---  
  
# contracts/lens/TickLens.sol  
# TickLens Contract Summary  
  
## Package / Component  
**Name:** `TickLens`    
**Imports**  
- `@uniswap/v3-core/contracts/interfaces/IUniswapV3Pool.sol`  
- `../interfaces/ITickLens.sol`  
  
---  
  
## External Data & Input Sources  
| Variable | Type | Source |  
|----------|------|--------|  
| `pool` | `address` | Caller‑supplied Uniswap V3 pool address |  
| `tickBitmapIndex` | `int16` | Index of the bitmap word to read from the pool |  
  
The contract reads:  
- The bitmap for the given word via `IUniswapV3Pool(pool).tickBitmap(tickBitmapIndex)`  
- Tick spacing via `IUniswapV3Pool(pool).tickSpacing()`  
- Individual tick data via `IUniswapV3Pool(pool).ticks(populatedTick)`  
  
---  
  
## TODOs  
No explicit `TODO` comments are present in the current file.    
(If future work is needed, add a section here.)  
  
---  
  
## Major Code Parts (Markdown Sub‑Headers)  
  
### 1. Function `getPopulatedTicksInWord`  
- **Signature**:    
  ```solidity  
  function getPopulatedTicksInWord(address pool, int16 tickBitmapIndex)  
      public view override returns (PopulatedTick[] memory populatedTicks)  
  ```  
  *Public* and *view*, overriding the interface method from `ITickLens`.  
  
#### 1.1 Fetch Bitmap  
```solidity  
uint256 bitmap = IUniswapV3Pool(pool).tickBitmap(tickBitmapIndex);  
```  
- Reads a 256‑bit word that encodes which ticks are active in this bitmap slot.  
  
#### 1.2 Count Populated Ticks  
```solidity  
uint256 numberOfPopulatedTicks;  
for (uint256 i = 0; i < 256; i++) {  
    if (bitmap & (1 << i) > 0) numberOfPopulatedTicks++;  
}  
```  
- Iterates over all 256 bits, counting how many are set.    
- Uses checked math (default in Solidity ≥ 0.8). No explicit `unchecked` block is required.  
  
#### 1.3 Allocate Result Array  
```solidity  
int24 tickSpacing = IUniswapV3Pool(pool).tickSpacing();  
populatedTicks = new PopulatedTick[](numberOfPopulatedTicks);  
```  
- Retrieves the pool’s tick spacing and creates a dynamic array sized to the number of active ticks.  
  
#### 1.4 Populate Array with Tick Data  
```solidity  
for (uint256 i = 0; i < 256; i++) {  
    if (bitmap & (1 << i) > 0) {  
        int24 populatedTick = ((int24(tickBitmapIndex) << 8) + int24(i)) * tickSpacing;  
        (uint128 liquidityGross, int128 liquidityNet, , , , , , ) =  
            IUniswapV3Pool(pool).ticks(populatedTick);  
        populatedTicks[--numberOfPopulatedTicks] = PopulatedTick({  
            tick: populatedTick,  
            liquidityNet: liquidityNet,  
            liquidityGross: liquidityGross  
        });  
    }  
}  
```  
- Re‑iterates over the bitmap to read each active tick’s data.  
- Computes the absolute tick index from the word index and bit position, multiplies by spacing, then fetches `liquidityGross` and `liquidityNet`.  
- Stores the result in reverse order (decrementing `numberOfPopulatedTicks`) so that the array is filled from last to first.  
  
---  
  
## Security & Edge‑Cases  
  
| Aspect | Observation |  
|--------|-------------|  
| **Checked Math** | All arithmetic uses Solidity’s default checked math. No explicit `unchecked` blocks are needed, but all casts (`int24`, `uint128`, etc.) should be verified for overflow safety. |  
| **State Variable Order** | The contract has no persistent state variables; local variables are ordered logically: bitmap → count → spacing → array allocation → population loop. |  
| **Packing & Gas Efficiency** | The function performs two full 256‑bit loops over the bitmap. In future iterations, consider merging the counting and populating loops to reduce gas cost. |  
| **Public / External Functions** | `getPopulatedTicksInWord` is the sole externally visible function; it is marked `public view override`. No modifiers or emits are present. |  
| **Emit Calls** | None in this file. |  
| **Modifiers** | None defined locally. |  
| **Assert/Require** | None used; consider adding a `require(numberOfPopulatedTicks > 0, "No ticks found")` for safety. |  
  
---  
  
### Potential Edge Cases  
- If the bitmap contains no set bits, the function will return an empty array (size zero).    
- The calculation of `populatedTick` assumes that each word covers 256 ticks; ensure that `tickSpacing` is correctly aligned with this assumption.    
- Gas cost could be high for words with many active ticks; profiling may reveal whether a single loop would be cheaper.  
  
---  
  
# contracts/lens/UniswapInterfaceMulticall.sol  
# UniswapInterfaceMulticall – Summary  
  
## Package / Component  
**Contract name:** `UniswapInterfaceMulticall`    
This contract is a lightweight fork of Multicall2 that exposes a simple interface for executing multiple calls in one transaction, specifically tailored for the Uniswap protocol.  
  
---  
  
## Imports  
No external imports are used; all functionality relies on Solidity’s built‑in primitives and the ABI coder v2.  
  
---  
  
## External Data Sources  
| Source | Description |  
|--------|-------------|  
| `block.timestamp` | Current block timestamp (used in `getCurrentBlockTimestamp`). |  
| `addr.balance` | Ether balance of an address (used in `getEthBalance`). |  
| `block.number` | Current block number (returned by `multicall`). |  
  
---  
  
## TODOs  
- **Gas optimization** – consider using a single memory allocation for the entire `Result[]` array instead of allocating per iteration.  
- **Event emission** – add an event to emit the results of each call for easier off‑chain tracking.  
  
---  
  
## Code Overview (Markdown Subheaders)  
  
### 1. Data Structures  
```solidity  
struct Call {  
    address target;  
    uint256 gasLimit;  
    bytes callData;  
}  
```  
Defines a single external call: destination, gas limit, and calldata payload.  
  
```solidity  
struct Result {  
    bool success;  
    uint256 gasUsed;  
    bytes returnData;  
}  
```  
Captures the outcome of each call: whether it succeeded, how much gas was consumed, and the returned data.  
  
### 2. Helper Functions  
#### `getCurrentBlockTimestamp()`  
Returns the current block timestamp.    
```solidity  
function getCurrentBlockTimestamp() public view returns (uint256 timestamp) {  
    timestamp = block.timestamp;  
}  
```  
  
#### `getEthBalance(address addr)`  
Fetches the ether balance of a given address.    
```solidity  
function getEthBalance(address addr) public view returns (uint256 balance) {  
    balance = addr.balance;  
}  
```  
  
### 3. Core Function – `multicall`  
Executes an array of calls in sequence, returning block number and an array of results.  
```solidity  
function multicall(Call[] memory calls)  
    public  
    returns (uint256 blockNumber, Result[] memory returnData)  
{  
    blockNumber = block.number;  
    returnData = new Result[](calls.length);  
    for (uint256 i = 0; i < calls.length; i++) {  
        (address target, uint256 gasLimit, bytes memory callData) =  
            (calls[i].target, calls[i].gasLimit, calls[i].callData);  
        uint256 gasLeftBefore = gasleft();  
        (bool success, bytes memory ret) = target.call{gas: gasLimit}(callData);  
        uint256 gasUsed = gasLeftBefore - gasleft();  
        returnData[i] = Result(success, gasUsed, ret);  
    }  
}  
```  
*Key points:*    
- Uses `gasleft()` to measure gas before and after each call.    
- Stores results in a memory array that is returned to the caller.  
  
---  
  
## Security & Edge‑Cases  
  
| Aspect | Observation |  
|--------|-------------|  
| **Checked math** | All arithmetic (`block.timestamp`, `addr.balance`, block number, gas calculations) uses Solidity 0.7.6’s default checked math; no unchecked casts are present. |  
| **State variable order** | The contract has no persistent state variables; all data is passed via memory. Packing concerns are minimal. |  
| **Delegatecall slots** | Not a proxy; the contract itself holds the logic. |  
| **Constructor arguments** | None – deployment requires no constructor parameters. |  
| **Visibility** | All functions are `public`. No modifiers or events currently. |  
| **Emit calls** | None; consider adding an event for each call’s result in future iterations. |  
| **Modifiers** | None defined; potential to add a modifier that validates input array length. |  
| **Assert/require** | No explicit asserts; could add `require(calls.length > 0)` to guard against empty arrays. |  
| **Interaction with balances** | The contract reads from an address’s balance and writes back to the caller’s balance via external calls; gas usage is tracked per call. |  
  
---  
  
### Potential Edge Cases  
- **Empty call array** – currently `multicall` will return an empty result array; consider guarding against zero length.  
- **Reentrancy** – each external call may reenter this contract; ensure that the caller’s state remains consistent.  
- **Gas estimation** – the function assumes enough gas is supplied for all calls; a fallback to `gasleft()` ensures accurate measurement.  
  
---  
  
