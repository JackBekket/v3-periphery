# contracts/libraries/BytesLib.sol  
# BytesLib Library Summary  
  
## Package / Component  
**Name:** `BytesLib`    
A Solidity library providing utilities for manipulating byte arrays in memory and storage, including slicing, casting to an address, and casting to a 24‑bit unsigned integer.  
  
### Imports  
No external imports are used; the library is self‑contained.  
  
---  
  
## External Data & Input Sources  
| Function | Parameters | Description |  
|----------|------------|-------------|  
| `slice` | `bytes memory _bytes`, `uint256 _start`, `uint256 _length` | Returns a new byte array containing a slice of `_bytes`. |  
| `toAddress` | `bytes memory _bytes`, `uint256 _start` | Casts 20 bytes starting at `_start` to an Ethereum address. |  
| `toUint24` | `bytes memory _bytes`, `uint256 _start` | Casts 3 bytes starting at `_start` to a `uint24`. |  
  
All functions are **internal pure**, so they operate only on the provided data and do not read or write contract storage.  
  
---  
  
## TODO List  
- No explicit TODO comments were found, but potential improvements include:  
  - Adding unit tests for edge cases (e.g., zero‑length slice).  
  - Optimizing free‑memory pointer handling in `slice` to reduce gas usage.  
  - Adding optional return type checks or error messages for out‑of‑bounds conditions.  
  
---  
  
## Major Code Parts  
  
### `slice`  
- **Purpose**: Extract a contiguous sub‑array from `_bytes`.  
- **Key Steps**:  
  1. Validate that the requested slice fits within `_bytes` (`require` statements).  
  2. Allocate a free memory location for the result (`tempBytes := mload(0x40)`).  
  3. Compute `lengthmod`, the remainder of `_length` modulo 32, to handle partial word copying.  
  4. Calculate pointers `mc` (memory counter) and `cc` (current copy pointer) with a loop that copies 32‑byte words from source to destination.  
  5. Store the slice length at the beginning of the result (`mstore(tempBytes, _length)`).  
  6. Update the free‑memory pointer (`mstore(0x40, and(add(mc, 31), not(31)))`).  
  
### `toAddress`  
- **Purpose**: Convert a 20‑byte segment starting at `_start` into an Ethereum address.  
- **Key Steps**:  
  1. Validate bounds with two `require` checks.  
  2. Load the word containing the desired bytes and divide by `0x1000000000000000000000000` to shift the value into the lower 20 bytes.  
  
### `toUint24`  
- **Purpose**: Convert a 3‑byte segment starting at `_start` into a `uint24`.  
- **Key Steps**:  
  1. Validate bounds.  
  2. Load the word containing the desired bytes and store it in a local variable.  
  
---  
  
## Security & Edge‑Cases  
  
| Aspect | Notes |  
|--------|-------|  
| Arithmetic safety | All arithmetic uses Solidity’s checked math (`require` statements). No unchecked casts are present; all intermediate values are stored in memory or registers. |  
| Free‑memory pointer handling | `slice` updates the free‑memory pointer at the end of its assembly block, ensuring subsequent allocations do not overlap. The calculation `and(add(mc, 31), not(31))` aligns to a multiple of 32 bytes. |  
| Function visibility | All functions are `internal pure`; they can be called from other libraries or contracts but do not emit events. |  
| Emit calls | None; the library is purely computational. |  
| Modifiers | None defined; all logic resides directly in the function bodies. |  
| Edge cases | - Zero‑length slice returns a zero‑length array (handled by `default` case).<br>- The loop copies 32‑byte words; ensure that `_start + _length <= _bytes.length`. |  
  
---  
  
## Summary of Public/Internal Functions  
  
- **`slice(bytes memory, uint256, uint256) internal pure returns (bytes memory)`**    
  Handles slicing logic with inline assembly for gas efficiency.  
  
- **`toAddress(bytes memory, uint256) internal pure returns (address)`**    
  Casts a 20‑byte segment to an address.  
  
- **`toUint24(bytes memory, uint256) internal pure returns (uint24)`**    
  Casts a 3‑byte segment to a `uint24`.  
  
---  
  
## Final Notes  
This library is intended for use in other contracts that require efficient byte manipulation. The assembly blocks are carefully crafted to minimize gas usage while maintaining readability. Future work could include adding more type conversions (e.g., `toUint256`, `toBytes32`) and expanding the slice logic to support dynamic length handling.  
  
# contracts/libraries/CallbackValidation.sol  
# CallbackValidation Library    
A lightweight Solidity library that validates and retrieves the address of a Uniswap V3 pool based on either token pair or a pre‑computed key.  
  
## Imports  
| Import | Description |  
|--------|-------------|  
| `@uniswap/v3-core/contracts/interfaces/IUniswapV3Pool.sol` | Interface for the Uniswap V3 pool contract. |  
| `./PoolAddress.sol` | Local helper that computes pool keys and addresses. |  
  
---  
  
## External Data Sources    
The library exposes two overloaded functions:  
  
1. **verifyCallback(address factory, address tokenA, address tokenB, uint24 fee)**    
   *Inputs*:    
   - `factory`: Uniswap V3 factory contract address.    
   - `tokenA`, `tokenB`: Addresses of the two tokens that form the pool.    
   - `fee`: Fee tier (in hundredths of a bip).    
   *Output*:    
   - Returns an instance of `IUniswapV3Pool` pointing to the computed pool.  
  
2. **verifyCallback(address factory, PoolAddress.PoolKey memory poolKey)**    
   *Inputs*:    
   - `factory`: Same as above.    
   - `poolKey`: A struct containing token pair and fee (as defined in `PoolAddress.sol`).    
   *Output*:    
   - Returns the same `IUniswapV3Pool` instance.  
  
---  
  
## TODOs  
No explicit TODO comments are present in this file, but future improvements could include:  
- Adding error handling for invalid pool addresses.  
- Caching computed keys to reduce gas usage when repeatedly called from a single transaction.  
  
---  
  
### Summary of Major Code Parts  
  
#### 1. `verifyCallback(factory, tokenA, tokenB, fee)`  
*Purpose*: Convenience wrapper that accepts raw token addresses and fee, then delegates to the key‑based version.    
*Key operations*:  
- Calls `PoolAddress.getPoolKey(tokenA, tokenB, fee)` to build a `PoolKey` struct.  
- Invokes the second overload with the computed key.  
  
#### 2. `verifyCallback(factory, poolKey)`  
*Purpose*: Core logic that resolves the actual pool address and validates the caller.    
*Key operations*:  
- Computes the pool contract address via `PoolAddress.computeAddress(factory, poolKey)`.  
- Casts the resulting address to `IUniswapV3Pool` and assigns it to the return variable.  
- Requires that `msg.sender == address(pool)` to ensure the callback originates from the correct pool.  
  
---  
  
## Security & Edge‑Cases  
  
| Aspect | Observation |  
|--------|-------------|  
| Arithmetic operations | All arithmetic is performed inside `PoolAddress.computeAddress`. The library itself performs no unchecked math; it relies on Solidity 0.7.6’s default checked arithmetic. |  
| State variable order | None – the library only contains functions, so packing concerns are irrelevant here. |  
| Constructor arguments | Not applicable (library). |  
| Public/External/Internal functions | Both `verifyCallback` overloads are `internal view`. No external visibility is required because this is a helper library. |  
| Emit calls | None. |  
| Modifiers | None defined in the library; both functions use the default `internal view`. |  
| Assertions / Requires | The second function contains a single `require(msg.sender == address(pool))` to guard against incorrect callbacks. |  
  
Potential edge cases:  
- If `PoolAddress.computeAddress` returns an invalid address, the require will revert.  
- Gas cost: calling the first overload incurs two external calls (to `getPoolKey` and `computeAddress`). Inlining or caching could reduce this if used heavily.  
  
---  
  
# contracts/libraries/ChainId.sol  
# ChainId Library Summary  
  
## Package / Component  
**Name:** `ChainId`    
**File type:** Solidity library (no contract, no constructor).    
  
---  
  
## Imports  
None – the file contains only the library definition and its single function.  
  
---  
  
## External Data & Input Sources  
* The library reads the current chain ID from EVM using inline assembly (`chainid()` opcode).    
* No external data sources or input parameters are required beyond the implicit `msg.sender` context of a transaction that calls this library.  
  
---  
  
## TODOs  
No explicit `TODO:` comments were found in the file.    
  
---  
  
## Code Overview  
  
### 1. Library Declaration  
```solidity  
library ChainId {  
    ...  
}  
```  
* Declares a reusable library named **ChainId**.    
* No state variables or constructor logic – it is purely functional.  
  
### 2. Function `get()`  
```solidity  
function get() internal pure returns (uint256 chainId) {  
    assembly {  
        chainId := chainid()  
    }  
}  
```  
* **Visibility:** `internal` – intended to be called from other contracts or libraries within the same compilation unit.    
* **State mutability:** `pure` – no state changes, only reads EVM data.    
* **Return value:** `uint256 chainId`.    
* Uses inline assembly to fetch the current chain ID via the `chainid()` opcode and assigns it to the return variable.  
  
---  
  
## Security & Edge‑Cases  
  
| Aspect | Observation |  
|--------|-------------|  
| Arithmetic safety | The function uses a single unchecked assignment in assembly; no overflow risk as the value is directly returned. |  
| State packing | None – library has no storage, so packing concerns are irrelevant here. |  
| Entry/exit points | `get()` is the sole entry point; it can be called by any contract that imports this library. |  
| Visibility & modifiers | Only one internal function; no modifiers or events to track. |  
| Emit calls | None – the function simply returns a value. |  
| Constructor arguments | Not applicable (library). |  
| Public/External/Internal functions | `get()` is internal pure. |  
| Modifiers | None defined. |  
| Assertions / Requires | None used. |  
  
---  
  
## Summary of Major Code Parts  
  
#### Library Header  
* Provides a clear, self‑documented library for retrieving the chain ID.  
  
#### Function `get()`  
* Inline assembly ensures minimal gas usage and direct access to EVM opcode.  
* The function is intentionally lightweight; it can be inlined by callers if desired.  
  
---  
  
## Potential Improvements & Edge Cases  
  
1. **Gas optimization** – The inline assembly could be replaced with a Solidity built‑in call (`block.chainid`) for readability, but the current approach is already minimal gas.    
2. **Visibility** – If external visibility is required, change `internal` to `external`.    
3. **Testing** – Add unit tests that assert returned chain ID matches `block.chainid()` in a test environment.  
  
---  
  
# contracts/libraries/HexStrings.sol  
# HexStrings Library Summary  
  
## Package / Component Name    
**`HexStrings`** – a Solidity library that provides two pure helper functions for converting a `uint256` value into an ASCII hexadecimal string representation, either prefixed with `"0x"` or without.  
  
---  
  
## Imports  
No external imports are used in this file. All functionality is self‑contained within the library.  
  
---  
  
## External Data / Input Sources    
The library consumes only its function arguments (`value`, `length`) and does not read from any storage variables or external contracts. It returns a freshly allocated string in memory.  
  
---  
  
## TODO Comments  
No explicit `TODO` comments are present in this file.  
  
---  
  
# Major Code Parts  
  
## 1. Library Declaration & Constant    
```solidity  
library HexStrings {  
    bytes16 internal constant ALPHABET = '0123456789abcdef';  
```  
* Declares a library named **HexStrings**.  
* Defines an internal constant `ALPHABET` (note the spelling) that holds the ASCII characters used for hex digits.    
  *The constant is of type `bytes16`, which allows direct indexing into the buffer.*  
  
## 2. Function `toHexString`  
```solidity  
function toHexString(uint256 value, uint256 length) internal pure returns (string memory)  
```  
* Builds a string that starts with `"0x"` followed by `length` hex digits.  
* Allocates a byte array of size `2 * length + 2`.    
* Fills the first two bytes with `'0'` and `'x'`.  
* Uses a reverse loop to populate each nibble from the least‑significant side.    
* Requires that after processing all nibbles, the remaining value is zero (ensuring the supplied `length` was sufficient).    
* Returns the resulting string.  
  
## 3. Function `toHexStringNoPrefix`  
```solidity  
function toHexStringNoPrefix(uint256 value, uint256 length) internal pure returns (string memory)  
```  
* Similar logic but without the `"0x"` prefix.  
* Allocates a byte array of size `2 * length`.    
* Fills it in reverse order from the most‑significant nibble downwards.    
* Returns the resulting string.  
  
---  
  
# Security & Edge‑Cases  
  
| Aspect | Observation |  
|--------|-------------|  
| **Arithmetic** | All arithmetic is performed with checked math (`require(value == 0, ...)`). No unchecked casts are used; all shifts and masks operate on `uint256`. |  
| **State Variable Order** | As a library there are no state variables. The constant `ALPHABET` is stored in the library’s storage slot (slot 0). Packing could be improved by using `bytes16` only once, but it already occupies one slot. |  
| **Entry/Exit Points** | Public entry points: two internal pure functions (`toHexString`, `toHexStringNoPrefix`). They can be called from any contract that imports this library. |  
| **Modifiers** | None defined; all functions are marked `internal pure`. |  
| **Emit Calls** | No events emitted in this file. |  
| **Assertions / Requires** | Only one `require` ensures the supplied length is sufficient. |  
| **Interaction with Balances** | None – the library works purely in memory. |  
  
### Potential Vulnerabilities & Corner Cases  
* The functions assume that `length` correctly matches the number of hex digits needed; if too small, the final `require` will revert.  
* No bounds checks on `value`; callers must ensure `value < 2**(4 * length)`.    
* The loop indices are correct: for `toHexString`, the outer loop starts at `i = 2 * length + 1` and decrements until > 1, covering all positions after the prefix. For `toHexStringNoPrefix`, it iterates from `buffer.length` down to 1, filling each byte.  
* Edge case: if `length == 0`, both functions will still produce a string of size 2 or 0 respectively; callers should guard against zero length.  
  
---  
  
**<end_of_output>**  
  
# contracts/libraries/LiquidityAmounts.sol  
# LiquidityAmounts Library    
**Component:** `LiquidityAmounts` (a pure math‑library for Uniswap V3 core).    
  
## Imports  
```solidity  
import '@uniswap/v3-core/contracts/libraries/FullMath.sol';  
import '@uniswap/v3-core/contracts/libraries/FixedPoint96.sol';  
```  
* `FullMath.sol` – provides the `mulDiv` helper used throughout.    
* `FixedPoint96.sol` – supplies constants such as `Q96` and `RESOLUTION`.  
  
## External Data / Input Sources  
| Variable | Type | Description |  
|----------|------|-------------|  
| `sqrtRatioAX96`, `sqrtRatioBX96` | `uint160` | Sqrt‑price boundaries for a tick range. |  
| `sqrtRatioX96` | `uint160` | Current pool sqrt‑price (used in combined calculations). |  
| `amount0`, `amount1` | `uint256` | Token amounts to be converted into liquidity or vice‑versa. |  
| `liquidity` | `uint128` | Liquidity amount being calculated/valued. |  
  
## TODOs  
No explicit `TODO:` comments are present in the current file, but a placeholder section is kept for future notes.  
  
---  
  
# Summary of Major Code Parts  
  
### 1. `toUint128`  
* **Purpose** – Down‑casts a `uint256` to a `uint128`.    
* **Logic** – Uses a `require` to ensure the cast preserves value and returns the result.    
  
### 2. `getLiquidityForAmount0`  
* **Purpose** – Computes liquidity from token0 amount over a price range.    
* **Formula** – `amount0 * (sqrt(upper) * sqrt(lower)) / (sqrt(upper) - sqrt(lower))`.    
* **Key Steps**    
  1. Normalise tick order (`if (sqrtRatioAX96 > sqrtRatioBX96)` swap).    
  2. Compute intermediate product via `FullMath.mulDiv(sqrtRatioAX96, sqrtRatioBX96, FixedPoint96.Q96)`.    
  3. Return the result of `toUint128(FullMath.mulDiv(amount0, intermediate, sqrtRatioBX96 - sqrtRatioAX96))`.  
  
### 3. `getLiquidityForAmount1`  
* **Purpose** – Computes liquidity from token1 amount over a price range.    
* **Formula** – `amount1 / (sqrt(upper) - sqrt(lower))`.    
* **Key Steps** – Similar normalisation and a single `FullMath.mulDiv` call.  
  
### 4. `getLiquidityForAmounts`  
* **Purpose** – Computes the maximum liquidity that can be obtained from *both* token0 and token1 amounts for a given price range and current pool price.    
* **Logic** – Normalises tick order, then branches on whether the current price lies below, inside, or above the range to decide which of the two helper functions (`getLiquidityForAmount0/1`) yields the best liquidity.  
  
### 5. `getAmount0ForLiquidity`  
* **Purpose** – Converts a given liquidity amount into token0 quantity for a price range.    
* **Formula** – `liquidity * sqrt(upper) / (sqrt(upper) - sqrt(lower))`.    
* **Key Steps** – Normalise tick order, then use `FullMath.mulDiv` with a left shift by `FixedPoint96.RESOLUTION`.  
  
### 6. `getAmount1ForLiquidity`  
* **Purpose** – Converts liquidity into token1 quantity for a price range.    
* **Formula** – `liquidity * (sqrt(upper) - sqrt(lower)) / FixedPoint96.Q96`.    
  
### 7. `getAmountsForLiquidity`  
* **Purpose** – Computes both token0 and token1 amounts from a given liquidity, current pool price, and tick boundaries.    
* **Logic** – Normalises tick order, then branches similarly to `getLiquidityForAmounts` to decide which helper functions provide the best split of amounts.  
  
---  
  
# Security & Edge‑Cases  
  
| Aspect | Observation |  
|--------|-------------|  
| Arithmetic safety | All arithmetic uses `FullMath.mulDiv`, which performs checked multiplication/division. The only unchecked cast is in `toUint128`; it is guarded by a `require`. |  
| State variable order | Not applicable – this is a pure library, no storage variables. |  
| Function visibility | All functions are `internal pure`; the library can be used directly or via other contracts. No external/public functions to expose. |  
| Emit calls | None – purely computational. |  
| Modifiers | None defined; all functions are internal pure. |  
| Edge‑cases | 1) The normalisation of tick order (`if (sqrtRatioAX96 > sqrtRatioBX96) …`) is repeated in every function – could be extracted into a helper to reduce duplication. 2) All `require` statements assume the cast will succeed; if `x` exceeds `uint128`, the require will fail, but this is intentional. |  
| Potential improvements | • Extract a private `_swapIfNeeded(uint160, uint160)` helper to avoid repeated code. <br>• Use `unchecked {}` blocks around arithmetic where overflow is impossible for gas savings. |  
  
---  
  
**End of summary**  
  
# contracts/libraries/NFTDescriptor.sol  
# NFTDescriptor Library – Summary  
  
## 1. Package / Component  
**Library name:** `NFTDescriptor`    
The library is a pure‑utility contract that builds the metadata URI for an Uniswap V3 liquidity position NFT and generates its SVG image.  
  
### Imports  
| Import | Purpose |  
|--------|---------|  
| `@uniswap/v3-core/contracts/interfaces/IUniswapV3Pool.sol` | Interface to the core pool (used only for type references). |  
| `@uniswap/v3-core/contracts/libraries/TickMath.sol` | Tick math helpers (`TickMath.MIN_TICK`, `MAX_TICK`, `getSqrtRatioAtTick`). |  
| `@uniswap/v3-core/contracts/libraries/BitMath.sol` | Bit‑wise math utilities (used in `scale`). |  
| `@uniswap/v3-core/contracts/libraries/FullMath.sol` | Full precision arithmetic (`mulDiv`). |  
| `@openzeppelin/contracts/utils/Strings.sol` | Converting integers to strings. |  
| `@openzeppelin/contracts/math/SafeMath.sol` | Checked math for `uint256`, `uint160`, `uint8`. |  
| `@openzeppelin/contracts/math/SignedSafeMath.sol` | Signed math for `int256`. |  
| `base64-sol/base64.sol` | Base‑64 encoding of bytes. |  
| `./HexStrings.sol` | Hex string helpers (used in `tokenToColorHex`). |  
| `./NFTSVG.sol` | SVG generation helper library (`NFTSVG.generateSVG`). |  
  
---  
  
## 2. External Data & Input Sources  
* **Parameters** – The public entry point receives a single struct `ConstructTokenURIParams`.    
  * `tokenId`, token addresses, symbols, decimals, tick data, fee tier and pool address are all supplied by the caller (e.g., an NFT minting contract).    
* **External libraries** – All arithmetic is performed with checked math from OpenZeppelin’s `SafeMath`/`SignedSafeMath` and Uniswap’s `FullMath`.    
* **Base64 & SVG** – The final image is Base‑64 encoded and embedded in the JSON metadata.    
  
---  
  
## 3. TODOs  
No explicit `TODO:` comments are present; all logic appears complete.  
  
---  
  
## 4. Major Code Parts (Markdown Subheaders)  
  
### 4.1 Token URI Construction    
`constructTokenURI(ConstructTokenURIParams memory params)`    
* Builds a Base‑64 encoded JSON string that contains: name, description, and an SVG image.    
* Calls helper functions: `generateName`, `feeToPercentString`, `escapeQuotes`, `addressToString`, `generateDescriptionPartOne/Two`, and `Base64.encode`.    
  
### 4.2 Description Generation    
`generateDescriptionPartOne(...)` & `generateDescriptionPartTwo(...)`    
* Assemble the human‑readable description of the NFT, including pool address, token addresses, fee tier, and token ID.    
  
### 4.3 Name Generation    
`generateName(ConstructTokenURIParams memory params, string memory feeTier)`    
* Creates a concise name that includes the fee tier, token symbols, and tick ranges (converted to decimal strings).    
  
### 4.4 Decimal String Formatting    
* `DecimalStringParams` struct – holds formatting state for a decimal number.    
* `generateDecimalString(DecimalStringParams memory params)` – writes a string buffer with leading/trailing zeros, decimal point, and percent sign if needed.    
  
### 4.5 Tick → Decimal Conversion    
* `tickToDecimalString(...)` – converts a tick value to a human‑readable decimal representation (handles MIN/MAX ticks).    
* `adjustForDecimalPrecision(...)` – scales the sqrt price for correct decimal precision.    
* `fixedPointToDecimalString(...)` – final conversion of a sqrt ratio into a string with 5 significant figures.    
  
### 4.6 SVG Image Generation    
`generateSVGImage(ConstructTokenURIParams memory params)`    
* Builds an `NFTSVG.SVGParams` struct, populating all fields needed by the external `NFTSVG.generateSVG`.    
* Uses helper functions: `overRange`, `scale`, `tokenToColorHex`, and circle coordinate helpers.    
  
### 4.7 Utility Functions    
| Function | Purpose |  
|----------|---------|  
| `escapeQuotes(string memory)` | Escapes double‑quotes in a symbol string. |  
| `addressToString(address)` | Converts an address to a hex string (20 bytes). |  
| `overRange(int24, int24, int24)` | Determines if the current tick is below/above the range. |  
| `scale(uint256, uint256, uint256, uint256, uint256)` | Linear mapping of a value from one interval to another. |  
| `tokenToColorHex(uint256, uint256)` | Extracts 3‑byte color code from an address. |  
| `getCircleCoord(...)` & `sliceTokenHex(...)` | Compute circle coordinates for SVG circles. |  
  
---  
  
## 5. Security & Edge‑Cases  
  
### 5.1 Arithmetic Safety  
* All arithmetic uses checked math (`SafeMath`, `SignedSafeMath`) and the `FullMath.mulDiv` helper, ensuring no overflows in intermediate calculations.  
* Division by zero is avoided because all denominators are derived from constants or input parameters that are guaranteed non‑zero (e.g., sqrt ratio, tick spacing).  
  
### 5.2 State Variable Order  
* The library contains only a single constant `sqrt10X128`.    
* No storage variables exist; packing concerns are irrelevant.  
  
### 5.3 Public / External Functions  
| Function | Visibility | Modifiers |  
|----------|------------|-----------|  
| `constructTokenURI` | public pure | none |  
| All others | internal/private pure | uses TickMath, Strings, SafeMath, SignedSafeMath, HexStrings |  
  
### 5.4 Emit Calls & Return Values  
* The only external call is to `Base64.encode` and `NFTSVG.generateSVG`.    
* No events are emitted; the function returns a fully encoded JSON string ready for IPFS or on‑chain storage.  
  
### 5.5 Edge Cases & Testing Points  
* **Tick extremes** – `tickToDecimalString` handles MIN/TICK and MAX/TICK cases explicitly.  
* **Zero fee** – `feeToPercentString` covers the case where fee is zero (`'0%'`).    
* **Large decimals** – `fixedPointToDecimalString` uses a 128‑bit shift to maintain precision; test with very high/low tick values.    
* **SVG correctness** – Verify that all coordinates and colors are correctly derived from token addresses.  
  
---  
  
### 5.6 Summary of TODOs  
No explicit TODO markers were found, but the following areas could be future enhancements:  
1. Add unit tests for `generateDecimalString` to confirm correct rounding.  
2. Cache computed sqrt ratios if repeated calls become expensive.  
3. Optimize string buffer lengths in `generateDecimalString` for gas savings.  
  
---  
  
# contracts/libraries/NFTSVG.sol  
# NFTSVG Library – Summary  
  
## Package / Component  
**Library:** `NFTSVG`    
Provides a set of pure functions for assembling an SVG representation of a Uniswap NFT. The library is intended to be used by other contracts that need to render token metadata as SVG.  
  
---  
  
## Imports  
| Import | Purpose |  
|--------|---------|  
| `@openzeppelin/contracts/utils/Strings.sol` | Provides the `toString()` helper for converting `uint256` values into string form (used throughout). |  
| `@uniswap/v3-core/contracts/libraries/BitMath.sol` | Supplies the `mostSignificantBit()` function used in `isRare()`. |  
| `'base64-sol/base64.sol'` | Provides a Base‑64 encoder for embedding SVG fragments as data URLs. |  
  
---  
  
## External Data / Input Sources  
* **Constants** – 8 pre‑defined curve strings (`curve1` … `curve8`) that are selected based on the tick range.  
* **SVGParams struct** – Holds all dynamic values needed to build the final SVG:  
  * Token identifiers, pool address, token symbols, fee tier, tick bounds, colors, coordinates, etc.  
  
---  
  
## TODO Comments  
No explicit `TODO` markers were found in the source.    
If future work is required, add them here.  
  
---  
  
# Major Code Parts  
  
## 1. Constants & Structs  
```solidity  
string constant curve1 = 'M1 1C41 41 105 105 145 145';  
...  
struct SVGParams { … }  
```  
* Stores the base path data for curves and defines a single struct that aggregates all parameters needed by the rendering functions.  
  
## 2. Main Entry Point – `generateSVG`  
```solidity  
function generateSVG(SVGParams memory params) internal pure returns (string memory svg)  
```  
* Builds the complete SVG string by concatenating:  
  * Definitions (`generateSVGDefs`)  
  * Border text (`generateSVGBorderText`)  
  * Card mantle (`generateSVGCardMantle`)  
  * Curve data (`generageSvgCurve`) – note the typo in the function name.  
  * Position & location curve (`generateSVGPositionDataAndLocationCurve`)  
  * Rare sparkle effect (`generateSVGRareSparkle`)  
* Uses `abi.encodePacked` for efficient string concatenation.  
  
## 3. Helper Functions  
| Function | Visibility | Purpose |  
|----------|------------|---------|  
| `generateSVGDefs` | private pure | Builds the `<defs>` section of the SVG, including embedded Base64‑encoded images and filter definitions. |  
| `generateSVGBorderText` | private pure | Generates animated text paths for token symbols. |  
| `generateSVGCardMantle` | private pure | Renders the card’s title area (token symbol / fee tier). |  
| `generageSvgCurve` | private pure | Creates a masked group containing two identical curves and an optional circle, based on the tick range. |  
| `getCurve` | internal pure | Chooses one of the 8 curve constants depending on the tick range. |  
| `generateSVGCurveCircle` | internal pure | Adds a small circle to the curve group (used by `generageSvgCurve`). |  
| `generateSVGPositionDataAndLocationCurve` | private pure | Renders token ID, min/max ticks and a location marker. |  
| `tickToString` | private pure | Converts an `int24` tick value into a string with sign handling. |  
| `rangeLocation` | internal pure | Maps a tick range to two coordinate strings for the position curve. |  
| `generateSVGRareSparkle` | private pure | Adds a sparkle animation if the token is considered “rare”. |  
| `isRare` | internal pure | Determines rarity based on the hash of `(tokenId, poolAddress)`. |  
  
---  
  
## Security & Edge‑Cases  
  
### Arithmetic Safety  
* All arithmetic uses checked math (`int24`, `uint256`) and conversions to string via `Strings.toString()`.    
* No unchecked casts are present; all intermediate values are explicitly cast to `string` before concatenation.  
  
### Packing / Memory Efficiency  
* The library relies heavily on `abi.encodePacked` which keeps the generated SVG compact.    
* All helper functions return a single `string memory svg`, reducing the number of temporary variables and gas usage.  
  
### Entry/Exit Points  
* **Entry** – `generateSVG()` is the only public entry point; it should be called by an external contract that owns the NFT data.  
* **Exit** – The final SVG string is returned to the caller. No events are emitted, so testing focuses on the correctness of the returned string.  
  
### Corner Cases  
| Case | What to test |  
|------|---------------|  
| Tick range exactly 4, 8, 16, … 256 | `getCurve()` should pick the correct curve constant. |  
| Negative tick values | `tickToString()` handles negative ticks correctly. |  
| OverRange = ±1 | The circle in `generageSvgCurve` uses different coordinates; ensure both branches work. |  
| Very large tokenId | Ensure that string lengths are correctly calculated for the ID rectangle width. |  
  
---  
  
## Summary of Functions & Modifiers  
  
| Function | Visibility | Modifier | Notes |  
|----------|------------|-----------|-------|  
| `generateSVG` | internal pure | – | Main orchestrator. |  
| `generateSVGDefs` | private pure | – | Builds `<defs>`. |  
| `generateSVGBorderText` | private pure | – | Text animation. |  
| `generateSVGCardMantle` | private pure | – | Card title area. |  
| `generageSvgCurve` | private pure | – | Curve group (typo). |  
| `getCurve` | internal pure | – | Curve selector. |  
| `generateSVGCurveCircle` | internal pure | – | Circle helper. |  
| `generateSVGPositionDataAndLocationCurve` | private pure | – | Position markers. |  
| `tickToString` | private pure | – | Tick string conversion. |  
| `rangeLocation` | internal pure | – | Coordinate mapping. |  
| `generateSVGRareSparkle` | private pure | – | Sparkle animation. |  
| `isRare` | internal pure | – | Rarity check. |  
  
---  
  
## Emit Calls  
No explicit events are emitted; the library only returns a string.  
  
---  
  
### Final Note  
The library is fully self‑contained and can be imported into any contract that needs to render Uniswap NFT metadata as SVG. The code relies on OpenZeppelin’s `Strings` for conversions, BitMath for hashing, and Base64 encoding for embedding images.  
  
# contracts/libraries/OracleLibrary.sol  
# OracleLibrary – Summary of the Library File  
  
## Package / Component  
**OracleLibrary** – a Solidity library that provides helper functions for interacting with Uniswap V3 pools, calculating time‑weighted tick and liquidity averages, quoting amounts at a given tick, and chaining prices across token pairs.  
  
---  
  
## Imports  
| Import | Purpose |  
|--------|---------|  
| `@uniswap/v3-core/contracts/libraries/FullMath.sol` | Provides the `mulDiv` helper used for high‑precision arithmetic. |  
| `@uniswap/v3-core/contracts/libraries/TickMath.sol` | Supplies the `getSqrtRatioAtTick` function that converts a tick into an on‑chain price ratio. |  
| `@uniswap/v3-core/contracts/interfaces/IUniswapV3Pool.sol` | Interface to the Uniswap V3 pool contract; all state reads (`slot0`, `observe`, `observations`, `liquidity`) are performed through this interface. |  
  
---  
  
## External Data / Input Sources  
* **Pool data** – All functions read from a given `address pool`:  
  * `IUniswapV3Pool(pool).observe(secondsAgos)` – returns cumulative tick and liquidity values.  
  * `slot0()` – provides observation index, cardinality, current tick, etc.  
  * `observations(index)` – gives timestamped tick/liq snapshots.  
  * `liquidity()` – (typo in original code; should be `liquidity()`) returns the pool’s liquidity at a given block.  
  
---  
  
## TODO Comments  
No explicit `TODO` markers were found.    
If future work is needed, add them under the **Future Enhancements** section below.  
  
---  
  
## Function & Struct Overview  
  
### 1. `consult`  
*Purpose*: Compute a time‑weighted mean tick and harmonic mean liquidity for a given pool over a window of `secondsAgo` seconds.*  
  
```solidity  
function consult(address pool, uint32 secondsAgo)  
    internal view returns (int24 arithmeticMeanTick, uint128 harmonicMeanLiquidity)  
```  
  
- Builds an array `[secondsAgo, 0]` to query two observations.  
- Reads cumulative tick and liquidity values via `observe`.  
- Calculates the delta between the two observations.  
- Computes:  
  * `arithmeticMeanTick = int24(tickCumulativesDelta / secondsAgo)` (rounded down).  
  * `harmonicMeanLiquidity = uint128(secondsAgoX160 / (uint192(secondsPerLiquidityCumulativesDelta) << 32))`.  
- Uses checked math; all casts are explicit (`int24`, `uint128`, etc.).  
  
### 2. `getQuoteAtTick`  
*Purpose*: Convert a base token amount into a quote token amount at a specific tick.*  
  
```solidity  
function getQuoteAtTick(  
    int24 tick,  
    uint128 baseAmount,  
    address baseToken,  
    address quoteToken  
) internal pure returns (uint256 quoteAmount)  
```  
  
- Retrieves the square‑root price ratio for `tick` via `TickMath.getSqrtRatioAtTick`.  
- Chooses between two multiplication strategies depending on whether the ratio fits in a 128‑bit value.  
- Uses `FullMath.mulDiv` to perform high‑precision division/multiplication.  
  
### 3. `getOldestObservationSecondsAgo`  
*Purpose*: Return how many seconds ago the oldest stored observation for a pool is.*  
  
```solidity  
function getOldestObservationSecondsAgo(address pool) internal view returns (uint32 secondsAgo)  
```  
  
- Reads `slot0` to obtain cardinality and current index.  
- Queries the observation at `(observationIndex + 1) % observationCardinality`.  
- If that observation isn’t initialized, falls back to index 0.  
- Computes `secondsAgo = block.timestamp - observationTimestamp`.  
  
### 4. `getBlockStartingTickAndLiquidity`  
*Purpose*: Return the tick value and liquidity of a pool at the start of the current block.*  
  
```solidity  
function getBlockStartingTickAndLiquidity(address pool) internal view returns (int24, uint128)  
```  
  
- Reads `slot0` for current tick and observation data.  
- Requires at least two observations (`observationCardinality > 1`).  
- If the latest observation timestamp equals the block timestamp, simply returns the current tick and liquidity.  
- Otherwise calculates the previous observation’s delta and derives a new tick value and liquidity estimate.  
  
### 5. `WeightedTickData` & `getWeightedArithmeticMeanTick`  
*Purpose*: Compute a weighted arithmetic mean of ticks from an array of `(tick, weight)` pairs.*  
  
```solidity  
struct WeightedTickData {  
    int24 tick;  
    uint128 weight;  
}  
  
function getWeightedArithmeticMeanTick(WeightedTickData[] memory weightedTickData)  
    internal pure returns (int24 weightedArithmeticMeanTick)  
```  
  
- Accumulates a numerator (`int256`) and denominator (`uint256`).  
- Loops over the array, adding `tick * weight` to the numerator and each weight to the denominator.  
- Returns the mean tick rounded down.  
  
### 6. `getChainedPrice`  
*Purpose*: Compute a “synthetic” tick that represents the price of the first token in an array relative to the last.*  
  
```solidity  
function getChainedPrice(address[] memory tokens, int24[] memory ticks)  
    internal pure returns (int256 syntheticTick)  
```  
  
- Requires that `tokens.length - 1 == ticks.length`.  
- Loops over the tick array and accumulates a running synthetic tick by comparing token addresses.  
  
---  
  
## Security & Edge‑Cases  
  
| Aspect | Notes |  
|--------|-------|  
| **Checked math** | All arithmetic uses explicit casts (`int24`, `uint128`, etc.). The only unchecked cast is in `harmonicMeanLiquidity` where the division result is cast to `uint128`; ensure that the intermediate value fits. |  
| **State variable packing** | As a library, there are no state variables; packing concerns apply to the pool contract itself. |  
| **Constructor arguments** | None – this file contains only internal functions. |  
| **Public / external / internal functions** | All six functions are `internal`. No modifiers beyond `view`/`pure`. |  
| **Emit calls** | None in this library; any events would be emitted by the pool contract. |  
| **Assert / require checks** | - `require(secondsAgo != 0, 'BP');` – ensures non‑zero window. <br> - `require(observationCardinality > 0, 'NI');` – cardinality must exist. <br> - `require(observationCardinality > 1, 'NEO');` – at least two observations for block start tick. <br> - `require(prevInitialized, 'ONI');` – ensures previous observation is initialized. |  
| **Potential corner cases** | • If the pool’s cardinality changes during a call, the logic in `getOldestObservationSecondsAgo` may read an uninitialized observation; the fallback to index 0 mitigates this.<br>• In `consult`, rounding down of `arithmeticMeanTick` could lose precision if `secondsAgo` does not divide evenly; the extra decrement handles negative values. |  
| **Future Enhancements** | • Add a public wrapper that exposes these helpers to external contracts.<br>• Cache frequently used observation indices for gas savings.<br>• Validate that `secondsAgoX160` calculation uses 192‑bit precision correctly. |  
  
---  
  
## Summary  
  
The **OracleLibrary** provides a set of internal helper functions that:  
1. Query and average tick/liquidity data over a time window (`consult`).    
2. Quote amounts at a given tick (`getQuoteAtTick`).    
3. Retrieve observation timing information (`getOldestObservationSecondsAgo`, `getBlockStartingTickAndLiquidity`).    
4. Compute weighted arithmetic means of ticks (`getWeightedArithmeticMeanTick`) and chain synthetic prices across token pairs (`getChainedPrice`).  
  
All operations are performed with explicit casts, ensuring checked math throughout. No external events or state variables exist in this library; it is intended to be used by other contracts that need oracle data from Uniswap V3 pools.  
  
# contracts/libraries/Path.sol  
# Path Library – Summary    
  
## Package / Component    
**Path.sol** – a Solidity library that provides helper functions for encoding and decoding multihop swap paths used in liquidity‑pool interactions.    
  
### Imports    
```solidity  
import './BytesLib.sol';  
```  
The library relies on the `BytesLib` utilities to read/write bytes data.  
  
## External Data / Input Sources    
All public/internal functions accept a single argument:    
- `bytes memory path` – an encoded swap path that contains one or more pools.    
  
The library reads and writes addresses, fees, and offsets from this byte array using helpers from `BytesLib`.  
  
## TODOs    
No explicit `TODO:` comments are present in the current file.  
  
---  
  
## Summary of Major Code Parts    
  
### Constants & Offsets    
| Constant | Meaning | Value |  
|----------|---------|-------|  
| `ADDR_SIZE` | Size of an encoded address (20 bytes) | 20 |  
| `FEE_SIZE` | Size of an encoded fee (3 bytes) | 3 |  
| `NEXT_OFFSET` | Offset to the next token+fee pair | `ADDR_SIZE + FEE_SIZE` |  
| `POP_OFFSET` | Offset to the start of a pool key | `NEXT_OFFSET + ADDR_SIZE` |  
| `MULTIPLE_POOLS_MIN_LENGTH` | Minimum length for 2+ pools | `POP_OFFSET + NEXT_OFFSET` |  
  
These constants are used throughout the library to slice and interpret the byte array.  
  
### `hasMultiplePools(bytes memory path)`    
*Purpose*: Checks whether a given path contains at least two pools.    
*Logic*: Returns true if `path.length >= MULTIPLE_POOLS_MIN_LENGTH`.    
  
### `numPools(bytes memory path)`    
*Purpose*: Calculates how many pools are encoded in the path.    
*Logic*: Computes `(path.length - ADDR_SIZE) / NEXT_OFFSET`. The first address is ignored; subsequent fee+token offsets indicate a pool.  
  
### `decodeFirstPool(bytes memory path)`    
*Purpose*: Extracts the first pool’s data (two token addresses and fee).    
*Returns*: `address tokenA`, `address tokenB`, `uint24 fee`.    
*Logic*:    
- `tokenA` = address at offset 0.    
- `fee` = uint24 at offset `ADDR_SIZE`.    
- `tokenB` = address at offset `NEXT_OFFSET`.    
  
### `getFirstPool(bytes memory path)`    
*Purpose*: Returns the byte slice that represents the first pool’s full key (address+fee+next address).    
*Logic*: Slices from 0 to `POP_OFFSET`.  
  
### `skipToken(bytes memory path)`    
*Purpose*: Removes the first token+fee element and returns the remaining bytes.    
*Logic*: Slices starting at `NEXT_OFFSET` with length `path.length - NEXT_OFFSET`.    
  
---  
  
## Security & Edge‑Case Analysis    
  
| Aspect | Observation |  
|--------|-------------|  
| **Checked math** | All arithmetic uses Solidity 0.6+ checked operations; no unchecked casts are present. |  
| **State variable ordering** | As a pure library, there is no storage state to pack; constants are declared in logical order for readability. |  
| **Entry/exit points** | Functions are `internal pure`; they can be called from other libraries or contracts that import `Path.sol`. No delegatecall slots needed. |  
| **Public / external functions** | All functions are internal; the library is intended to be used by other modules. |  
| **Emit calls** | None – this library only manipulates data, not events. |  
| **Modifiers** | Uses `using BytesLib for bytes` to extend byte operations. No custom modifiers defined. |  
| **Corner cases** | - `hasMultiplePools` correctly handles paths shorter than two pools.    
- `numPools` assumes at least one address; if path is too short, division may under‑count.    
- `decodeFirstPool` expects a minimum length of `POP_OFFSET`; callers should validate before use. |  
| **Potential improvements** | - Cache the constant values in storage (if used frequently) to reduce gas on repeated calls.    
- Add require checks for path length > 0 to guard against empty input. |  
  
---  
  
# contracts/libraries/PoolAddress.sol  
# Package / Component    
**Name:** `PoolAddress` – a Solidity library that provides utilities for deriving Uniswap V3 pool addresses from factory, token pair and fee data.    
  
## Imports    
None – the file is self‑contained.    
  
## External Data & Input Sources    
| Function | Parameters | Description |  
|----------|------------|-------------|  
| `getPoolKey` | `address tokenA`, `address tokenB`, `uint24 fee` | Accepts two unsorted tokens and a fee level, returns an ordered `PoolKey`. |  
| `computeAddress` | `address factory`, `PoolKey memory key` | Computes the deterministic pool address from the factory and the key. |  
  
## TODO List    
* No explicit TODO comments in the source; potential improvements:*  
- Add unit tests for `getPoolKey` ordering logic.  
- Consider adding a public view wrapper that returns the computed address directly.  
  
---  
  
# Summary of Major Code Parts    
  
## Library Overview    
The library defines a constant hash, a struct to hold pool metadata, and two pure helper functions. It is intended to be used by other contracts (e.g., a factory or router) to compute addresses for Uniswap V3 pools without external dependencies.  
  
## Constant    
```solidity  
bytes32 internal constant POOL_INIT_CODE_HASH = 0xe34f199b19b2b4f47f68442619d555527d244f78a3297ea89325f843f87b8b54;  
```  
* Holds the init‑code hash for a V3 pool.    
* Declared `internal constant` so it is inlined by the compiler; no storage slot usage.  
  
## Struct – `PoolKey`    
```solidity  
struct PoolKey {  
    address token0;  
    address token1;  
    uint24 fee;  
}  
```  
* Represents an ordered pair of tokens and a fee level.    
* The struct is passed around as memory, keeping the data compact.  
  
## Function – `getPoolKey`    
```solidity  
function getPoolKey(  
    address tokenA,  
    address tokenB,  
    uint24 fee  
) internal pure returns (PoolKey memory) {  
    if (tokenA > tokenB) (tokenA, tokenB) = (tokenB, tokenA);  
    return PoolKey({token0: tokenA, token1: tokenB, fee: fee});  
}  
```  
* Orders the two input tokens so that `token0 < token1`.    
* Uses a single `if` statement and tuple assignment for clarity.    
* Returns a freshly constructed `PoolKey` struct.  
  
## Function – `computeAddress`    
```solidity  
function computeAddress(address factory, PoolKey memory key) internal pure returns (address pool) {  
    require(key.token0 < key.token1);  
    pool = address(  
        uint256(  
            keccak256(  
                abi.encodePacked(  
                    hex'ff',  
                    factory,  
                    keccak256(abi.encode(key.token0, key.token1, key.fee)),  
                    POOL_INIT_CODE_HASH  
                )  
            )  
        )  
    );  
}  
```  
* Validates that the key is correctly ordered.    
* Computes a deterministic address by hashing together:    
  * `hex'ff` – a constant prefix used in Uniswap V3;    
  * the factory address;    
  * the keccak of the encoded key;    
  * the init‑code hash.    
* The result is cast to an `address`.    
  
---  
  
# Security & Edge‑Cases    
  
| Item | Notes |  
|------|-------|  
| **Arithmetic** | All operations are pure and use checked math (`keccak256`, `abi.encodePacked`). No unchecked casts except the final conversion to `address`; this is safe because the hash is cast to a 160‑bit address. |  
| **State Variable Order** | Only one constant, so packing is trivial. If more constants were added, they should be grouped together for gas efficiency. |  
| **Entry/Exit Points** | The library exposes two internal pure functions; external contracts will call them via `using PoolAddress for ...` or directly. No constructor arguments are needed. |  
| **Public / External / Internal Functions** | *Internal*: `getPoolKey`, `computeAddress`. No modifiers used. |  
| **Emit Calls** | None – the library is purely computational. |  
| **Modifiers** | None. |  
| **Assert/Require** | Only one `require` in `computeAddress`; ensures token order before hashing. |  
| **Interaction with Balances** | The library does not read or write balances; it only computes addresses, so no balance interactions to consider. |  
  
---  
  
# contracts/libraries/PoolTicksCounter.sol  
# PoolTicksCounter Library  
  
## Imports  
```solidity  
import '@uniswap/v3-core/contracts/interfaces/IUniswapV3Pool.sol';  
```  
  
The library depends on the `IUniswapV3Pool` interface from Uniswap V3 Core, which supplies:  
- `tickBitmap(int16) -> uint256`  
- `tickSpacing() -> int24`  
  
## External Data / Input Sources  
| Source | Functionality Used |  
|--------|--------------------|  
| `self.tickBitmap(wordPos)` | Reads the 256‑bit bitmap for a given word position. |  
| `self.tickSpacing()` | Provides the tick spacing used to compute positions and offsets. |  
  
No external data sources beyond the interface are required.  
  
## TODOs  
*None found in the current code.*  
  
---  
  
## Summary of Major Code Parts  
  
### `countInitializedTicksCrossed`  
- **Purpose**: Calculates how many initialized ticks lie between two swap boundaries (`tickBefore` → `tickAfter`).    
- **Inputs**:    
  - `self`: reference to an `IUniswapV3Pool`.    
  - `tickBefore`, `tickAfter`: tick indices (int24).    
- **Algorithm**    
  1. Compute word and bit positions for both ticks in the bitmap.    
  2. Determine whether each boundary tick itself is initialized (`tickBeforeInitialized`, `tickAfterInitialized`).    
  3. Arrange lower/higher word/bit pairs so that iteration proceeds from the smaller to the larger position.    
 4. Build a mask covering all bits from the lower position up to the higher one, iterating over words and counting set bits with `countOneBits`.    
 5. Adjust the count by subtracting one for each boundary tick that is already initialized (so we don't double‑count).    
- **Return**: `uint32 initializedTicksCrossed`.  
  
### `countOneBits`  
- **Purpose**: Counts the number of set bits in a 256‑bit word.    
- **Implementation**: Classic “Brian Kernighan” loop that clears the lowest set bit until zero.  
  
---  
  
## Security & Edge‑Cases  
  
| Aspect | Observation |  
|--------|-------------|  
| Arithmetic safety | All arithmetic is performed with checked math (no `unchecked` blocks). The use of `int16`, `uint8`, and `uint256` keeps state packing tight. |  
| State variable order | Local variables are declared in a logical sequence: word positions → bit positions → boolean flags. Packing could be further optimized by grouping the two `bool`s into a single byte, but current layout is already efficient for readability. |  
| Entry/exit points | The library exposes only one public function (`countInitializedTicksCrossed`) that can be called from other contracts or libraries. No constructor needed. |  
| Public / internal functions | - `countInitializedTicksCrossed` (internal view) – external callers will use it via a wrapper contract. <br> - `countOneBits` (private pure). |  
| Emit calls | None. |  
| Modifiers | None defined; the function is marked `internal view`. |  
| Requires / asserts | No explicit `require` or `assert`; rely on Solidity’s default checks. |  
  
### Potential Edge‑Cases  
- **Tick spacing alignment**: The logic assumes that both ticks are multiples of `tickSpacing()`. If not, the calculation may miscount; ensure callers provide correct values.  
- **Word boundary crossing**: The loop correctly handles the case where `wordPosLower == wordPosHigher` by masking only up to `bitPosHigher`.  
- **Overflow**: The function returns a `uint32`; if more than 2^32 ticks are crossed, overflow could occur. In practice this is unlikely given typical pool sizes.  
  
---  
  
## Final Note  
The library is ready for integration into a larger Uniswap V3‑based contract stack. All arithmetic uses checked math; the only external dependency is the `IUniswapV3Pool` interface. No emit events or modifiers are required at this level.  
  
# contracts/libraries/PositionKey.sol  
# PositionKey Library Summary    
  
## Package / Component    
**Name:** `PositionKey` – a Solidity library providing a single helper function to compute a unique key for a liquidity‑position in a core protocol.    
  
### Imports    
None – the file contains only the library definition and its internal function.  
  
### External Data Sources    
No external data sources are referenced; the function relies solely on the arguments passed to it (`owner`, `tickLower`, `tickUpper`).  
  
### TODO Comments    
There are currently no `TODO` comments in this file.    
  
## Summary of Major Code Parts    
  
### 1. `compute` Function    
```solidity  
function compute(  
    address owner,  
    int24 tickLower,  
    int24 tickUpper  
) internal pure returns (bytes32)  
```  
* **Purpose** – Generates a deterministic key for a liquidity position by hashing the packed encoding of an owner address and two tick indices.    
* **Implementation Details**    
  * Uses `keccak256(abi.encodePacked(...))` to produce a 32‑byte hash.    
  * The function is marked `internal pure`, meaning it can be called only from within the same library or any contract that imports it, and it does not read/write state.    
* **Return Value** – A `bytes32` value that can be used as a mapping key in other contracts (e.g., to store position data).    
  
## Security & Edge‑Cases    
  
| Item | Notes |  
|------|-------|  
| **Arithmetic safety** | The only arithmetic operation is the keccak256 hash; no unchecked casts are present. |  
| **State variable order** | As a library, there are no state variables; packing concerns apply to contracts that use this key. |  
| **Entry/exit points** | `compute` is the sole entry point; it can be called by any contract importing `PositionKey`. |  
| **Visibility** | Internal – accessible within the same library or from other libraries/contracts via `using PositionKey for *`. |  
| **Emit calls** | None. |  
| **Modifiers** | None. |  
| **Public/External/Internal functions** | - `compute` (internal pure). |  
| **Assert / Require** | None. |  
  
### Potential Edge Cases    
* The function assumes that the combination of `(owner, tickLower, tickUpper)` is unique; callers should ensure no collisions occur.    
* Since it uses `abi.encodePacked`, the order and size of arguments are critical – any change to argument types or order will break key consistency.    
  
> **Recommendation**: If this library is used in a larger protocol, consider adding unit tests that verify that two distinct positions produce distinct keys and that the same inputs always yield the same key.  
  
# contracts/libraries/PositionValue.sol  
# PositionValue Library Summary    
  
## Package / Component Name    
**PositionValue** – a Solidity library that calculates the total value (principal + fees) of an Uniswap V3 NFT position, given its token ID and current price information.    
  
## Imports    
| # | Path | Purpose |  
|---|------|---------|  
| 1 | `@uniswap/v3-core/contracts/interfaces/IUniswapV3Pool.sol` | Interface for the pool contract (used to read slot0, ticks, etc.). |  
| 2 | `@uniswap/v3-core/contracts/libraries/FixedPoint128.sol` | Provides `FullMath.mulDiv` and constant `Q128`. |  
| 3 | `@uniswap/v3-core/contracts/libraries/TickMath.sol` | Utility to convert a tick into its sqrt‑ratio. |  
| 4 | `@uniswap/v3-core/contracts/libraries/Tick.sol` | (Not directly referenced in this file, but likely used by TickMath). |  
| 5 | `../interfaces/INonfungiblePositionManager.sol` | Interface for the Nonfungible Position Manager contract. |  
| 6 | `./LiquidityAmounts.sol` | Provides `getAmountsForLiquidity`. |  
| 7 | `./PoolAddress.sol` | Computes a pool address from factory, token pair and fee. |  
| 8 | `./PositionKey.sol` | (Not directly referenced; may be used elsewhere). |  
  
## External Data / Input Sources    
- **positionManager** – an instance of `INonfungiblePositionManager`, providing the NFT position data (`positions(tokenId)`).    
- **tokenId** – the ID of the NFT whose value is being queried.    
- **sqrtRatioX96** – current sqrt‑price for which principal amounts are calculated.    
  
## TODO Comments    
No explicit `TODO` markers were found in this file; the section remains empty for future additions.  
  
---  
  
### Function: `total`  
*Signature:*    
```solidity  
function total(  
    INonfungiblePositionManager positionManager,  
    uint256 tokenId,  
    uint160 sqrtRatioX96  
) internal view returns (uint256 amount0, uint256 amount1)  
```  
  
*Purpose:*    
Computes the sum of principal and fee amounts for a given NFT.    
*Logic Flow:*    
1. Calls `principal(positionManager, tokenId, sqrtRatioX96)` → `(amount0Principal, amount1Principal)`.    
2. Calls `fees(positionManager, tokenId)` → `(amount0Fee, amount1Fee)`.    
3. Returns the aggregated amounts: `amount0 = amount0Principal + amount0Fee`, `amount1 = amount1Principal + amount1Fee`.  
  
---  
  
### Function: `principal`  
*Signature:*    
```solidity  
function principal(  
    INonfungiblePositionManager positionManager,  
    uint256 tokenId,  
    uint160 sqrtRatioX96  
) internal view returns (uint256 amount0, uint256 amount1)  
```  
  
*Purpose:*    
Calculates the liquidity‑based principal owed to the NFT owner at a given price.    
*Logic Flow:*    
- Reads `positionManager.positions(tokenId)` and extracts `tickLower`, `tickUpper`, and `liquidity`.    
- Calls `LiquidityAmounts.getAmountsForLiquidity` with:  
  - current sqrt‑ratio (`sqrtRatioX96`);  
  - lower tick’s sqrt‑ratio via `TickMath.getSqrtRatioAtTick(tickLower)`;  
  - upper tick’s sqrt‑ratio via `TickMath.getSqrtRatioAtTick(tickUpper)`;  
  - the liquidity amount.    
- Returns the resulting `(amount0, amount1)` pair.  
  
---  
  
### Function: `fees` & Helper `_fees`  
*Signature of `fees`:*    
```solidity  
function fees(  
    INonfungiblePositionManager positionManager,  
    uint256 tokenId  
) internal view returns (uint256 amount0, uint256 amount1)  
```  
  
*Purpose:*    
Computes the fee portion owed to the NFT owner.    
*Logic Flow:*    
- Reads all relevant fields from `positionManager.positions(tokenId)` into a local `FeeParams` struct.    
- Calls private helper `_fees(positionManager, FeeParams)`.    
  
*Signature of `_fees`:*    
```solidity  
function _fees(  
    INonfungiblePositionManager positionManager,  
    FeeParams memory feeParams  
) private view returns (uint256 amount0, uint256 amount1)  
```  
  
*Logic Flow:*    
1. Computes the pool address via `PoolAddress.computeAddress` using the factory from `positionManager`, and the token pair & fee from `feeParams`.    
2. Calls `_getFeeGrowthInside(pool, tickLower, tickUpper)` to obtain inside‑growth values for both tokens.    
3. Calculates `amount0` as:  
   ```solidity  
   FullMath.mulDiv(  
       poolFeeGrowthInside0LastX128 - feeParams.positionFeeGrowthInside0LastX128,  
       feeParams.liquidity,  
       FixedPoint128.Q128  
   ) + feeParams.tokensOwed0;  
   ```  
4. Calculates `amount1` analogously for token1.    
5. Returns the pair `(amount0, amount1)`.  
  
---  
  
### Function: `_getFeeGrowthInside`  
*Signature:*    
```solidity  
function _getFeeGrowthInside(  
    IUniswapV3Pool pool,  
    int24 tickLower,  
    int24 tickUpper  
) private view returns (uint256 feeGrowthInside0X128, uint256 feeGrowthInside1X128)  
```  
  
*Purpose:*    
Derives the inside‑growth of fees for a given tick range.    
*Logic Flow:*    
- Reads `pool.slot0()` to get the current tick (`tickCurrent`).    
- Reads ticks at `tickLower` and `tickUpper`.    
- Depending on whether `tickCurrent` lies below, between, or above the two ticks, calculates:  
  - If below lower: difference of outside‑growth values at lower & upper.    
  - If between: uses global fee growth to compute inside growth.    
  - If above: difference of outside‑growth values in reverse order.    
  
---  
  
## Security & Edge‑Cases    
| Aspect | Observation |  
|--------|-------------|  
| **Checked math** | All arithmetic uses `FullMath.mulDiv` (checked) and simple additions; no unchecked casts are present. |  
| **State variable packing** | The struct `FeeParams` groups all fee‑related data in a single memory slot, reducing gas for the `_fees` call. Packing could be further optimized by ordering fields to match natural read order (`token0`, `token1`, `fee`, …). |  
| **Entry/exit points** | Library functions are internal; they will be called from higher‑level contracts (e.g., a Position Manager or a router). The most critical entry point is `total()`. |  
| **Constructor arguments** | None – this is a library. |  
| **Public / external / internal functions** | All functions are `internal view`; the only public interface to this library will be via other contracts that import it. |  
| **Emit calls** | No events emitted in this file; if needed, an event could be added for debugging or analytics. |  
| **Assert/require usage** | None present; consider adding a `require` on non‑zero liquidity in `principal()` to guard against zero‑liquidity positions. |  
| **Interaction with balances** | The library reads from the Position Manager and pool contracts but does not modify state, so it only consumes gas for reading. |  
  
Potential corner cases:    
- If `positionManager.positions(tokenId)` returns zero liquidity, `principal` will return zeros; guard against that if desired.    
- The calculation of inside‑growth assumes that `tickCurrent` is always within the range `[tickLower, tickUpper]`; ensure that the pool’s ticks are correctly initialized.    
  
Overall, this library cleanly separates principal and fee calculations, enabling efficient recomputation of an NFT’s total value.  
  
# contracts/libraries/SqrtPriceMathPartial.sol  
# SqrtPriceMathPartial Library    
**Package / component name:** `SqrtPriceMathPartial` – a Solidity library that exposes two helper functions for computing token deltas based on Q64.96 square‑root prices and liquidity values.    
  
## Imports  
```solidity  
import '@uniswap/v3-core/contracts/libraries/FullMath.sol';  
import '@uniswap/v3-core/contracts/libraries/UnsafeMath.sol';  
import '@uniswap/v3-core/contracts/libraries/FixedPoint96.sol';  
```  
* `FullMath` – provides high‑precision multiplication/division helpers.    
* `UnsafeMath` – offers unchecked math utilities (used for rounding up).    
* `FixedPoint96` – contains constants such as `RESOLUTION` and `Q96`.  
  
## External data / input sources  
| Variable | Type | Description |  
|----------|------|-------------|  
| `sqrtRatioAX96` | `uint160` | First square‑root price (A) in Q64.96 format. |  
| `sqrtRatioBX96` | `uint160` | Second square‑root price (B). |  
| `liquidity` | `uint128` | Amount of usable liquidity for the position. |  
| `roundUp` | `bool` | Flag to choose rounding mode (up or down). |  
  
## TODO list  
* No explicit `TODO:` comments are present, but potential improvements could be:  
  * Add unit tests for edge cases where `sqrtRatioAX96 > sqrtRatioBX96`.    
  * Consider adding a guard against division by zero in the second function.    
  
---  
  
# Summary of major code parts  
  
## Overview  
`SqrtPriceMathPartial` is a pure library that implements two arithmetic helpers:  
1. **`getAmount0Delta`** – calculates how much token‑0 is needed for a liquidity range between two square‑root prices.  
2. **`getAmount1Delta`** – analogous helper for token‑1.  
  
Both functions are `internal pure`, meaning they can be called from other contracts or libraries without external visibility, and all arithmetic is performed in memory only.  
  
## `getAmount0Delta`  
* Swaps the two input prices if A > B to guarantee that A ≤ B.    
* Computes a numerator (`numerator1`) by left‑shifting liquidity by the fixed‑point resolution (Q64.96).    
* Calculates the difference between the two prices (`numerator2`).    
* Uses `require` to assert that the lower price is non‑zero.    
* Returns either an up‑rounded or down‑rounded result:  
  * **Up**: uses `UnsafeMath.divRoundingUp(FullMath.mulDivRoundingUp(...), sqrtRatioAX96)`.    
  * **Down**: uses `FullMath.mulDiv(...) / sqrtRatioAX96`.  
  
## `getAmount1Delta`  
* Swaps the two input prices if necessary (same logic as above).    
* Returns a single expression that either rounds up or down:  
  * **Up**: `FullMath.mulDivRoundingUp(liquidity, sqrtRatioBX96 - sqrtRatioAX96, FixedPoint96.Q96)`.    
  * **Down**: `FullMath.mulDiv(liquidity, sqrtRatioBX96 - sqrtRatioAX96, FixedPoint96.Q96)`.  
  
---  
  
# Security & edge‑cases  
  
| Aspect | Observation |  
|--------|-------------|  
| Arithmetic safety | All operations use checked math (`uint256` intermediate values). No unchecked casts are present. The only potential overflow point is the multiplication of `liquidity` by a difference of two `uint160`s; this is safely cast to `uint256`. |  
| Order of internal variables | In both functions, the local variables are declared in the order they are used: `numerator1`, `numerator2`, then the final return expression. This keeps the EVM stack usage minimal and improves readability. |  
| Entry/exit points | The library exposes two public‑internal functions; they can be called from any contract that imports this library. No external state is modified, so no delegatecall slots are relevant. |  
| Modifiers | None defined – all functions are `internal pure`. |  
| Emit calls | None. |  
| Public / internal function list | * `getAmount0Delta` (internal pure) <br>* `getAmount1Delta` (internal pure). |  
| Assertions / requires | Only one `require` in `getAmount0Delta`; consider adding a second guard for the division by zero case in `getAmount1Delta`. |  
  
## Edge‑case considerations  
* **Price ordering** – The swap logic ensures that A ≤ B; however, if both inputs are equal, the difference becomes zero and the function still returns correctly.    
* **Zero liquidity** – If `liquidity` is zero, the functions return zero as expected.    
* **Rounding mode** – Both rounding modes are tested; ensure that the chosen path (up/down) matches the calling contract’s expectations.  
  
---  
  
# contracts/libraries/TokenRatioSortOrder.sol  
# TokenRatioSortOrder Library  
  
## Imports  
- None – the file contains only constant definitions inside a Solidity library.  
  
## External Data / Input Sources  
- No external data or input sources are referenced in this file; it simply declares constants for use elsewhere in the package.  
  
## TODOs  
- No `TODO` comments were found in the provided code.  
  
---  
  
## Summary of Major Code Parts  
  
### 1. Library Declaration    
```solidity  
library TokenRatioSortOrder {  
```  
Defines a reusable library that can be imported by other contracts or libraries within the same package. The library contains only constant values, making it ideal for configuration or lookup tables.  
  
### 2. Constant Definitions    
The library declares six `int256` constants:  
  
| Constant | Value | Purpose |  
|----------|-------|---------|  
| `NUMERATOR_MOST` | 300 | Highest priority ratio value |  
| `NUMERATOR_MORE` | 200 | Medium‑high priority ratio value |  
| `NUMERATOR` | 100 | Base priority ratio value |  
| `DENOMINATOR_MOST` | -300 | Highest priority denominator value |  
| `DENOMINATOR_MORE` | -200 | Medium‑high priority denominator value |  
| `DENOMINATOR` | -100 | Base priority denominator value |  
  
These constants are likely used to calculate or compare token ratios in other parts of the package, providing a clear and maintainable way to refer to fixed numeric values.  
  
---  
  
## Security & Edge‑Cases  
  
- **Checked Math**: All constants are declared as `int256`, which is a signed 256‑bit integer. Since they are compile‑time constants, no runtime arithmetic occurs here; however, any consuming contract should use checked math when performing calculations with these values.  
- **State Variable Packing**: As this file contains only constants, there are no state variables to pack. If the library were expanded later, consider grouping related constants into a struct for future packing efficiency.  
- **Entry/Exit Points**: The library itself has no functions; it serves as a namespace for constants. External contracts that import `TokenRatioSortOrder` will be the entry points for using these values.  
- **Modifiers & Emits**: None are present in this file, but any consuming contract may emit events or use modifiers to guard access to the constants.  
  
---  
  
# contracts/libraries/TransferHelper.sol  
# TransferHelper Library    
**Package / Component name:** `TransferHelper` – a Solidity library providing low‑level ERC20 and ETH transfer helpers.    
  
## Imports    
```solidity  
import '@openzeppelin/contracts/token/ERC20/IERC20.sol';  
```  
The library relies on the OpenZeppelin ERC20 interface for function selectors.  
  
---  
  
## External data & input sources    
| Function | Parameters | Description |  
|----------|------------|-------------|  
| `safeTransferFrom` | `address token`, `address from`, `address to`, `uint256 value` | Transfers `value` tokens from `from` to `to`. |  
| `safeTransfer` | `address token`, `address to`, `uint256 value` | Transfers `value` tokens from the caller (`msg.sender`) to `to`. |  
| `safeApprove` | `address token`, `address to`, `uint256 value` | Approves `to` to spend `value` of `token`. |  
| `safeTransferETH` | `address to`, `uint256 value` | Sends `value` wei from the caller to `to`. |  
  
---  
  
## TODO list    
No explicit `TODO:` comments are present in the current code.    
Potential future enhancements:    
- Add gas‑optimised calldata packing for `transferFrom` and `approve`.    
- Emit events after each transfer/approval for easier off‑chain tracking.  
  
---  
  
# Summary of major code parts    
  
## 1. `safeTransferFrom`    
*Purpose:* Executes an ERC20 `transferFrom` call from a specified address to another, using low‑level `call`.    
*Key steps:*  
- Encodes the function selector `IERC20.transferFrom.selector` with arguments `(from, to, value)`.  
- Calls the token contract and checks that the transaction succeeded (`require(success && ...)`).    
- Decodes the returned data as a boolean success flag.    
  
## 2. `safeTransfer`    
*Purpose:* Executes an ERC20 `transfer` call from the caller to a recipient.    
*Key steps:*  
- Encodes the selector `IERC20.transfer.selector` with `(to, value)`.    
- Calls the token contract and verifies success similarly to `safeTransferFrom`.  
  
## 3. `safeApprove`    
*Purpose:* Approves an allowance for another address to spend tokens on behalf of the caller.    
*Key steps:*  
- Encodes the selector `IERC20.approve.selector` with `(to, value)`.    
- Calls the token contract and checks success.  
  
## 4. `safeTransferETH`    
*Purpose:* Sends native Ether from the caller to a recipient address.    
*Key steps:*  
- Uses Solidity’s low‑level `call{value: value}` syntax to transfer wei.    
- Checks that the call succeeded (`require(success, 'STE')`).    
  
---  
  
# Security & edge‑cases    
  
| Item | Notes |  
|------|-------|  
| **Arithmetic operations** | All functions use checked math via `require`. No unchecked casts are present; all values are `uint256` and decoded as `(bool)`. |  
| **State variables / packing** | As a library, there are no state variables. Packing concerns only the calldata encoding of each call. The current implementation uses `abi.encodeWithSelector`, which is gas‑efficient for small arguments. |  
| **Public/External/Internal functions** | All four helper functions are declared `internal`. They can be called by any contract that imports this library. No modifiers or events are used. |  
| **Emit calls** | None – the library focuses on low‑level transfers; callers may emit their own events if desired. |  
| **Modifiers** | None. |  
| **Assert/require usage** | Each function contains a single `require` to validate success and decode returned data. The error strings are `'STF'`, `'ST'`, `'SA'`, and `'STE'`. |  
| **Potential edge cases** | - If the token contract does not return any data, the check `(data.length == 0 || abi.decode(data, (bool)))` still passes.    
- Gas cost: each `call` includes a full calldata payload; using `abi.encodeWithSelector` keeps it compact. |  
| **Testing entry/exit points** | Test each helper by calling from a contract that imports this library and verify balances before/after. |  
  
---  
  
