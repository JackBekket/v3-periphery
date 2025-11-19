# contracts/NonfungiblePositionManager.sol  
# NonfungiblePositionManager Contract    
**Package / component name:** `NonfungiblePositionManager` – a wrapper that turns Uniswap V3 liquidity positions into ERC‑721 non‑fungible tokens.    
  
---  
  
## Imports  
```solidity  
import '@uniswap/v3-core/contracts/interfaces/IUniswapV3Pool.sol';  
import '@uniswap/v3-core/contracts/libraries/FixedPoint128.sol';  
import '@uniswap/v3-core/contracts/libraries/FullMath.sol';  
  
import './interfaces/INonfungiblePositionManager.sol';  
import './interfaces/INonfungibleTokenPositionDescriptor.sol';  
import './libraries/PositionKey.sol';  
import './libraries/PoolAddress.sol';  
import './base/LiquidityManagement.sol';  
import './base/PeripheryImmutableState.sol';  
import './base/Multicall.sol';  
import './base/ERC721Permit.sol';  
import './base/PeripheryValidation.sol';  
import './base/SelfPermit.sol';  
import './base/PoolInitializer.sol';  
```  
  
---  
  
## External data / input sources  
| Source | Purpose |  
|--------|---------|  
| `IUniswapV3Pool` | Core pool interface for liquidity operations. |  
| `FixedPoint128`, `FullMath` | Math helpers for fee‑growth calculations. |  
| `INonfungiblePositionManager` | Interface that defines the public API of this contract. |  
| `INonfungibleTokenPositionDescriptor` | Generates token URIs for positions. |  
| `PositionKey`, `PoolAddress` | Helper libraries to compute pool keys and addresses. |  
| Base contracts (`LiquidityManagement`, `PeripheryImmutableState`, etc.) | Provide ERC‑721 permit logic, immutable state, multicall support, and other utilities. |  
  
---  
  
## State variables & struct  
```solidity  
struct Position {  
    uint96 nonce;  
    address operator;  
    uint80 poolId;  
    int24 tickLower;  
    int24 tickUpper;  
    uint128 liquidity;  
    uint256 feeGrowthInside0LastX128;  
    uint256 feeGrowthInside1LastX128;  
    uint128 tokensOwed0;  
    uint128 tokensOwed1;  
}  
  
mapping(address => uint80) private _poolIds;                     // pool → id  
mapping(uint80 => PoolAddress.PoolKey) private _poolIdToPoolKey;  // id → key  
mapping(uint256 => Position) private _positions;                 // tokenId → position data  
  
uint176 private _nextId = 1;          // next token to mint (skips 0)  
uint80 private _nextPoolId = 1;       // next pool id (skips 0)  
  
address private immutable _tokenDescriptor;  
```  
  
---  
  
## Constructor  
```solidity  
constructor(  
    address _factory,  
    address _WETH9,  
    address _tokenDescriptor_  
) ERC721Permit('Uniswap V3 Positions NFT-V1', 'UNI-V3-POS', '1')  
   PeripheryImmutableState(_factory, _WETH9)  
{  
    _tokenDescriptor = _tokenDescriptor_;  
}  
```  
*Initialises the immutable state and stores the descriptor address.*  
  
---  
  
## Modifiers  
| Modifier | Purpose |  
|----------|---------|  
| `isAuthorizedForToken(uint256 tokenId)` | Checks that caller is approved or owner before mutating a position. |  
  
---  
  
## Public / external functions (grouped by purpose)  
  
### View helpers    
- **`positions(uint256)`** – returns all data for a given token ID.    
- **`tokenURI(uint256)`** – builds the ERC‑721 metadata URI via the descriptor contract.    
- **`baseURI()`** – pure helper that can be overridden (currently empty).    
  
### State‑changing helpers    
- **`mint(MintParams calldata)`** – creates a new position, adds liquidity to the core pool, mints an NFT and emits `IncreaseLiquidity`.    
- **`increaseLiquidity(IncreaseLiquidityParams calldata)`** – adds more liquidity to an existing position.    
- **`decreaseLiquidity(DecreaseLiquidityParams calldata)`** – removes liquidity from a position (burns from the core pool).    
- **`collect(CollectParams calldata)`** – collects accrued fees for a position and emits `Collect`.    
- **`burn(uint256)`** – deletes a position, burns its NFT.    
  
### Internal helpers    
- **`cachePoolKey(address, PoolAddress.PoolKey memory)`** – stores a pool key if it hasn't been cached yet.    
- **`_getAndIncrementNonce(uint256)`** – helper for the ERC‑721 permit logic.    
- **`_approve(address,uint256)`** – overrides ERC‑721 `_approve` to store the operator in the position struct.  
  
---  
  
## Emits  
| Event | Trigger |  
|-------|----------|  
| `IncreaseLiquidity(tokenId, liquidity, amount0, amount1)` | `mint`, `increaseLiquidity` |  
| `DecreaseLiquidity(tokenId, liquidity, amount0, amount1)` | `decreaseLiquidity` |  
| `Collect(tokenId, recipient, amount0Collect, amount1Collect)` | `collect` |  
  
---  
  
## Security & edge‑case analysis  
  
### Arithmetic  
- All arithmetic uses checked math (`FullMath.mulDiv`, `FixedPoint128.Q128`).    
- The only unchecked cast is the conversion of `_nextId++` (uint176 → uint256) in `mint`; this is safe because the compiler will zero‑extend.    
  
### State packing & ordering  
- Variables are grouped logically: pool mapping, key mapping, positions mapping, counters, and immutable descriptor.    
- Packing could be improved by moving `_nextPoolId` next to `_poolIds` (both uint80) to reduce storage slots.    
  
### Constructor arguments  
- The constructor takes three addresses; all are stored in the base contracts (`ERC721Permit`, `PeripheryImmutableState`).    
  
### Public / external functions list  
| Function | Visibility | Modifiers |  
|----------|------------|-----------|  
| `positions` | external view override | none |  
| `mint` | external payable override checkDeadline | none |  
| `increaseLiquidity` | external payable override checkDeadline | none |  
| `decreaseLiquidity` | external payable override isAuthorizedForToken checkDeadline | none |  
| `collect` | external payable override isAuthorizedForToken | none |  
| `burn` | external payable override isAuthorizedForToken | none |  
| `tokenURI` | public view override | none |  
| `baseURI` | public pure override | none |  
  
### Emits  
- All emits are paired with the corresponding state‑changing function.    
  
### Modifiers & TODOs  
- The only modifier defined is `isAuthorizedForToken`.    
- No explicit TODO comments exist; potential future work: add a `pause()`/`resume()` mechanism or optimize fee‑growth calculations.  
  
---  
  
## Summary of major code parts  
  
#### 1. Position struct & storage layout  
Defines the data stored for each NFT position, including liquidity and fee growth snapshots.  
  
#### 2. Constructor & immutable state  
Initialises the ERC‑721 permit logic and stores the descriptor address.  
  
#### 3. `positions` view function  
Returns all fields of a token’s position; used by external callers to read state.  
  
#### 4. `cachePoolKey`  
Caches a pool key if it hasn't been seen before, saving an SSTORE on subsequent operations.  
  
#### 5. `mint`  
* Adds liquidity via `addLiquidity`.  
* Mints the NFT (`_mint` from ERC721Permit).  
* Stores the position data and emits `IncreaseLiquidity`.  
  
#### 6. `increaseLiquidity`  
Adds more liquidity to an existing position, updates fee‑growth snapshots, and emits `IncreaseLiquidity`.  
  
#### 7. `decreaseLiquidity`  
Removes liquidity from a position, burns it from the core pool, updates state, and emits `DecreaseLiquidity`.  
  
#### 8. `collect`  
Collects accrued fees for a position, updates owed amounts, and emits `Collect`.  
  
#### 9. `burn`  
Deletes a position and burns its NFT.  
  
#### 10. ERC‑721 helpers (`tokenURI`, `_approve`)  
Provide metadata URI generation and operator handling.  
  
---  
  
## Potential vulnerabilities & edge cases  
- **Unchecked cast**: `_nextId++` is safe but could overflow if many tokens are minted; consider using `uint256` for the counter to avoid future issues.  
- **Reentrancy**: All external payable functions use `checkDeadline`; ensure that deadline checks cover all state changes.    
- **Gas cost**: The `mint` function performs two SSTOREs (`_positions`, `_poolIdToPoolKey`) and a call to `addLiquidity`. Optimising the order of these writes could reduce gas.    
  
---  
  
# contracts/NonfungibleTokenPositionDescriptor.sol  
# NonfungibleTokenPositionDescriptor    
Contract that builds a JSON‑metadata URI for an NFT position in Uniswap V3 pools. It implements `INonfungibleTokenPositionDescriptor` and relies on several helper libraries to compute pool addresses, token symbols, and the final URI string.  
  
## Imports  
```solidity  
import '@uniswap/v3-core/contracts/interfaces/IUniswapV3Pool.sol';  
import '@uniswap/lib/contracts/libraries/SafeERC20Namer.sol';  
  
import './libraries/ChainId.sol';  
import './interfaces/INonfungiblePositionManager.sol';  
import './interfaces/INonfungibleTokenPositionDescriptor.sol';  
import './interfaces/IERC20Metadata.sol';  
import './libraries/PoolAddress.sol';  
import './libraries/NFTDescriptor.sol';  
import './libraries/TokenRatioSortOrder.sol';  
```  
  
## External data / input sources  
| Source | Data used |  
|--------|------------|  
| `INonfungiblePositionManager.positions(tokenId)` | token0, token1, fee, tickLower, tickUpper |  
| `PoolAddress.computeAddress` | factory address + pool key (token0/token1/fee) |  
| `IUniswapV3Pool.slot0()` | current tick and tick spacing |  
| `IERC20Metadata.decimals()` | decimals for quote/base tokens |  
| `SafeERC20Namer.tokenSymbol(address)` | token symbol strings |  
| `ChainId.get()` | chain id used in ratio priority |  
  
## TODO list  
No explicit `TODO` comments are present, but the following items could be considered future work:  
- Cache the result of `tokenURI` for a given `tokenId` to reduce gas on repeated reads.  
- Add an event that emits the constructed URI for off‑chain indexing.  
  
---  
  
# Summary of major code parts  
  
## State variables  
| Variable | Visibility | Type | Purpose |  
|----------|------------|------|---------|  
| `WETH9` | `address public immutable` | WETH token address (used as native currency) |  
| `nativeCurrencyLabelBytes` | `bytes32 public immutable` | Null‑terminated label for the native currency |  
  
The order of declaration (`WETH9`, then `nativeCurrencyLabelBytes`) keeps the storage layout compact and predictable.  
  
## Constructor  
```solidity  
constructor(address _WETH9, bytes32 _nativeCurrencyLabelBytes) {  
    WETH9 = _WETH9;  
    nativeCurrencyLabelBytes = _nativeCurrencyLabelBytes;  
}  
```  
Initialises the two immutable state variables. No external calls are made here.  
  
## `nativeCurrencyLabel()`  
```solidity  
function nativeCurrencyLabel() public view returns (string memory) { … }  
```  
* Reads the null‑terminated bytes32 into a dynamic string.  
* Uses a loop to find the length, then copies each byte into a new `bytes` array before converting it to `string`.  
  
## `tokenURI(...)`  
```solidity  
function tokenURI(INonfungiblePositionManager positionManager, uint256 tokenId)  
    external view override returns (string memory) { … }  
```  
* Pulls the pool data from the manager.  
* Computes the pool address via `PoolAddress.computeAddress`.  
* Determines whether to flip the ratio (`_flipRatio`) based on priority.  
* Builds a struct of parameters and forwards it to `NFTDescriptor.constructTokenURI`, which returns the final URI string.  
  
## `flipRatio(...)`  
```solidity  
function flipRatio(address token0, address token1, uint256 chainId) public view returns (bool) { … }  
```  
* Simple comparison of priority values for two tokens on a given chain id.  
  
## `tokenRatioPriority(...)`  
```solidity  
function tokenRatioPriority(address token, uint256 chainId) public view returns (int256) { … }  
```  
* Returns a constant from `TokenRatioSortOrder` that determines the relative importance of a token.    
  The logic covers WETH9 as a special case and several other tokens for chain id 1.  
  
---  
  
# Security & edge‑cases  
  
| Aspect | Observation |  
|--------|-------------|  
| Arithmetic safety | All arithmetic is performed in view functions; no unchecked casts are used. Gas cost is minimal because the contract only reads from storage and external contracts. |  
| State variable packing | `WETH9` (address) + `nativeCurrencyLabelBytes` (bytes32) occupy two 32‑byte slots, which is optimal for Solidity 0.7.6. |  
| Entry/exit points | Public: `nativeCurrencyLabel`, `flipRatio`, `tokenRatioPriority`. External: `tokenURI`. All are view functions; only the constructor writes to storage. |  
| Emit calls | The contract returns a string from `NFTDescriptor.constructTokenURI`; no events are emitted, but the returned value can be indexed off‑chain. |  
| Modifiers | `public`, `external`, `view`, `override` (for `tokenURI`). No custom modifiers are used. |  
| Interaction with balances | None; the contract only reads from other contracts and does not modify any balances. |  
  
Potential corner cases:  
- If `ChainId.get()` returns a value other than 1, all tokens will receive priority 0 – consider adding support for additional chain ids.  
- The function assumes that `tokenURI` is called with a valid `tokenId`; no bounds checks are performed on the manager’s positions array.  
  
---  
  
# contracts/SwapRouter.sol  
# SwapRouter – Uniswap V3 Router    
**Package / component name:** `SwapRouter` (file located in the root of the periphery module).    
  
## Imports  
```solidity  
import '@uniswap/v3-core/contracts/libraries/SafeCast.sol';  
import '@uniswap/v3-core/contracts/libraries/TickMath.sol';  
import '@uniswap/v3-core/contracts/interfaces/IUniswapV3Pool.sol';  
  
import './interfaces/ISwapRouter.sol';  
import './base/PeripheryImmutableState.sol';  
import './base/PeripheryValidation.sol';  
import './base/PeripheryPaymentsWithFee.sol';  
import './base/Multicall.sol';  
import './base/SelfPermit.sol';  
import './libraries/Path.sol';  
import './libraries/PoolAddress.sol';  
import './libraries/CallbackValidation.sol';  
import './interfaces/external/IWETH9.sol';  
```  
These bring in the core pool interface, math helpers, and a set of base contracts that provide immutable state, validation logic, fee‑payment handling, multicall support, and permit functionality.  
  
## External Data Sources  
| Source | Purpose |  
|--------|---------|  
| `IUniswapV3Pool` | Pool contract for swaps. |  
| `Path` library | Encodes/decodes swap paths (`decodeFirstPool`, `hasMultiplePools`, `skipToken`, etc.). |  
| `PoolAddress` library | Computes pool addresses from token pair and fee. |  
| `CallbackValidation` | Validates that the callback originates from a correct pool. |  
  
## TODOs  
No explicit `TODO:` comments are present in this file, but potential future work could include:  
- Adding unit tests for edge‑case handling of zero price limits.  
- Optimizing packing of state variables.  
  
---  
  
# State Variables & Packing  
```solidity  
uint256 private constant DEFAULT_AMOUNT_IN_CACHED = type(uint256).max;  
uint256 private amountInCached = DEFAULT_AMOUNT_IN_CACHED;  
```  
* `DEFAULT_AMOUNT_IN_CACHED` is a sentinel value used for exact‑output swaps.    
* `amountInCached` temporarily stores the computed input amount during an exact‑output swap chain.  
  
The order of state variables is simple: constant first, then mutable variable. Packing could be improved by grouping related constants together or using a struct if more variables are added later.  
  
---  
  
# Functions Overview  
  
## Constructor  
```solidity  
constructor(address _factory, address _WETH9) PeripheryImmutableState(_factory, _WETH9) {}  
```  
Initialises the inherited `PeripheryImmutableState` with the factory and WETH9 addresses. No additional logic is performed here.  
  
## `getPool`  
```solidity  
function getPool(  
    address tokenA,  
    address tokenB,  
    uint24 fee  
) private view returns (IUniswapV3Pool)  
```  
* Computes the pool address via `PoolAddress.computeAddress` and casts it to an `IUniswapV3Pool`.    
* Used by both swap callbacks and internal swap logic.  
  
## `uniswapV3SwapCallback`  
```solidity  
function uniswapV3SwapCallback(  
    int256 amount0Delta,  
    int256 amount1Delta,  
    bytes calldata _data  
) external override  
```  
* Decodes the callback data (`path`, `payer`).    
* Determines whether the swap was an exact‑input or exact‑output based on which delta is positive.    
* Calls either `exactOutputInternal` (for exact‑output swaps) or initiates a subsequent hop via `data.path.skipToken()`.  
  
## `exactInputInternal`  
```solidity  
function exactInputInternal(  
    uint256 amountIn,  
    address recipient,  
    uint160 sqrtPriceLimitX96,  
    SwapCallbackData memory data  
) private returns (uint256 amountOut)  
```  
* Performs a single swap on the first pool in `data.path`.    
* Handles both zero‑price‑limit and explicit limit cases.    
* Returns the output amount as a signed value (`-amount1` or `-amount0`) converted to `uint256`.  
  
## `exactInputSingle`  
```solidity  
function exactInputSingle(ExactInputSingleParams calldata params)  
    external payable override checkDeadline(params.deadline) returns (uint256 amountOut)  
```  
* Public entry point for a single‑hop exact‑input swap.    
* Builds the callback data from the supplied parameters and forwards to `exactInputInternal`.    
* Requires that the received output meets the caller’s minimum.  
  
## `exactInput`  
```solidity  
function exactInput(ExactInputParams memory params)  
    external payable override checkDeadline(params.deadline) returns (uint256 amountOut)  
```  
* Handles multi‑hop exact‑input swaps.    
* Loops over all pools in `params.path`, calling `exactInputInternal` for each hop and updating the payer/recipient accordingly.    
* Stops when no more hops remain, returning the final output.  
  
## `exactOutputInternal`  
```solidity  
function exactOutputInternal(  
    uint256 amountOut,  
    address recipient,  
    uint160 sqrtPriceLimitX96,  
    SwapCallbackData memory data  
) private returns (uint256 amountIn)  
```  
* Mirrors `exactInputInternal` but for an exact‑output swap.    
* Swaps in the opposite direction (`tokenOut`, `tokenIn`) and stores the computed input amount in `amountInCached`.    
  
## `exactOutputSingle`  
```solidity  
function exactOutputSingle(ExactOutputSingleParams calldata params)  
    external payable override checkDeadline(params.deadline) returns (uint256 amountIn)  
```  
* Public entry point for a single‑hop exact‑output swap.    
* Calls `exactOutputInternal` and resets the cached input value.  
  
## `exactOutput`  
```solidity  
function exactOutput(ExactOutputParams calldata params)  
    external payable override checkDeadline(params.deadline) returns (uint256 amountIn)  
```  
* Handles multi‑hop exact‑output swaps, similar to `exactInput`.    
* Uses the callback data directly from `params.path` and finally reads the cached input value.  
  
---  
  
# Security & Edge Cases  
  
| Aspect | Observation |  
|--------|-------------|  
| **Checked math** | All arithmetic uses `toInt256()`/`toUint256()` conversions; no unchecked casts are present. The only potential source of overflow is in the conversion from `int256` to `uint256`, but the logic ensures non‑negative values before casting. |  
| **State variable order & packing** | Constants precede mutable state, which keeps storage slots compact. If more variables are added later, consider grouping them into a struct for tighter packing. |  
| **Entry/exit points** | External functions: `uniswapV3SwapCallback`, `exactInputSingle`, `exactInput`, `exactOutputSingle`, `exactOutput`. All of these use the `checkDeadline` modifier from `PeripheryValidation`. |  
| **Modifiers** | `checkDeadline(params.deadline)` protects all public entry points. No other modifiers are used in this file. |  
| **Emit calls** | None in this contract; events may be emitted by base contracts or external pools. |  
| **Potential corner cases** | • Zero price limit handling (`sqrtPriceLimitX96 == 0`) is covered for both input and output swaps. <br>• The callback data structure must match the exact layout expected by `IUniswapV3Pool.swap`. <br>• In multi‑hop swaps, the payer address alternates between `msg.sender` and `address(this)`; ensure that this logic correctly tracks intermediate payments. |  
  
Overall, the contract provides a stateless router for Uniswap V3 pools with support for both exact‑input and exact‑output swap chains.  
  
# contracts/V3Migrator.sol  
# Package / Component    
**V3Migrator** – a contract that migrates liquidity from Uniswap V2 to V3 positions while handling token approvals, minting, and dust refunds.  
  
---  
  
## Imports  
| # | Import Path | Purpose |  
|---|--------------|---------|  
| 1 | `@uniswap/v3-core/contracts/libraries/LowGasSafeMath.sol` | Provides checked math helpers (`mul`, `div`) for `uint256`. |  
| 2 | `@uniswap/v2-core/contracts/interfaces/IUniswapV2Pair.sol` | Interface to interact with V2 pairs (transferFrom, burn). |  
| 3 | `./interfaces/INonfungiblePositionManager.sol` | Interface for the non‑fungible position manager used to mint V3 positions. |  
| 4 | `./libraries/TransferHelper.sol` | Helper library for token approvals and ETH transfers. |  
| 5 | `./interfaces/IV3Migrator.sol` | Interface that declares the `MigrateParams` struct and the `migrate()` function. |  
| 6 | `./base/PeripheryImmutableState.sol` | Base contract providing immutable state (factory, WETH9). |  
| 7 | `./base/Multicall.sol` | Enables batch‑call functionality. |  
| 8 | `./base/SelfPermit.sol` | Provides permit logic for token approvals. |  
| 9 | `./interfaces/external/IWETH9.sol` | External interface to withdraw WETH9. |  
|10 | `./base/PoolInitializer.sol` | Base contract that initializes pool parameters. |  
  
---  
  
## External Data / Input Sources  
* **Params** – `MigrateParams calldata params` (defined in `IV3Migrator`).    
  * `pair`, `liquidityToMigrate`, `percentageToMigrate`, `token0`, `token1`, `fee`, `tickLower`, `tickUpper`, `amount0Min`, `amount1Min`, `recipient`, `deadline`, `refundAsETH`.    
* **External contracts** –    
  * `IUniswapV2Pair` (pair address) for `transferFrom` and `burn`.    
  * `INonfungiblePositionManager` (non‑fungible manager) for `mint`.    
  * `IWETH9` (WETH9 token) for withdrawals.    
  
---  
  
## TODO List  
No explicit `TODO` comments are present in this file.  
  
---  
  
# Summary of Major Code Parts  
  
## Constructor  
```solidity  
constructor(address _factory, address _WETH9, address _nonfungiblePositionManager)  
    PeripheryImmutableState(_factory, _WETH9) {  
    nonfungiblePositionManager = _nonfungiblePositionManager;  
}  
```  
* Initializes the inherited `PeripheryImmutableState` with factory and WETH9 addresses.    
* Stores the address of the non‑fungible position manager in an immutable state variable.  
  
## Receive Function  
```solidity  
receive() external payable {  
    require(msg.sender == WETH9, 'Not WETH9');  
}  
```  
* Allows the contract to receive ETH/WETH9 only from the expected token.    
* No state changes; used as a guard for subsequent operations.  
  
## `migrate()` – Core Migration Logic  
1. **Validation**    
   ```solidity  
   require(params.percentageToMigrate > 0, 'Percentage too small');  
   require(params.percentageToMigrate <= 100, 'Percentage too large');  
   ```  
2. **Transfer & Burn V2 Liquidity**    
   * Calls `transferFrom` on the V2 pair to move liquidity from `msg.sender`.    
   * Burns that liquidity to obtain amounts of token0 and token1 (`amount0V2`, `amount1V2`).    
  
3. **Calculate Migration Amounts**    
   ```solidity  
   uint256 amount0V2ToMigrate = amount0V2.mul(params.percentageToMigrate) / 100;  
   uint256 amount1V2ToMigrate = amount1V2.mul(params.percentageToMigrate) / 100;  
   ```  
4. **Approve & Mint V3 Position**    
   * Approves the non‑fungible manager to spend both tokens using `TransferHelper.safeApprove`.    
   * Calls `mint` on the position manager with a freshly constructed `MintParams` struct, receiving minted amounts (`amount0V3`, `amount1V3`).    
  
5. **Dust Refund Logic** – Token 0    
   ```solidity  
   if (amount0V3 < amount0V2) {  
       if (amount0V3 < amount0V2ToMigrate) {  
           TransferHelper.safeApprove(params.token0, nonfungiblePositionManager, 0);  
       }  
       uint256 refund0 = amount0V2 - amount0V3;  
       if (params.refundAsETH && params.token0 == WETH9) {  
           IWETH9(WETH9).withdraw(refund0);  
           TransferHelper.safeTransferETH(msg.sender, refund0);  
       } else {  
           TransferHelper.safeTransfer(params.token0, msg.sender, refund0);  
       }  
   }  
   ```  
6. **Dust Refund Logic** – Token 1 (analogous to token 0)    
   * Mirrors the same pattern for `token1`, handling allowance reset and ETH/transfer of any remaining dust.  
  
---  
  
# Security & Edge‑Cases  
  
| Aspect | Observation |  
|--------|-------------|  
| **Checked Math** | All arithmetic uses `LowGasSafeMath` (`mul`, `/ 100`) ensuring overflow safety. |  
| **State Variable Order** | Only one immutable variable is defined here; inherited contracts provide the rest, so packing is minimal. |  
| **Public / External Functions** | `constructor`, `receive()`, and `migrate()` are external/public. No internal functions beyond those in base contracts. |  
| **Emit Calls** | None directly emitted; events may be in inherited contracts. |  
| **Modifiers** | Inherits from `PeripheryImmutableState`, `PoolInitializer`, `Multicall`, `SelfPermit`; no custom modifiers defined locally. |  
| **Assert / Require** | Two `require` statements guard migration percentage bounds; additional checks could be added for successful minting or refund amounts. |  
| **Potential Edge Cases** | • If `amount0V3 == amount0V2` the dust logic skips, leaving zero refund – acceptable but may need explicit handling if exact match is desired. <br>• The function assumes `params.liquidityToMigrate` is sufficient; no check for balance sufficiency or allowance of msg.sender on V2 pair. |  
| **Testing Entry/Exit Points** | • Test that `receive()` correctly accepts only WETH9. <br>• Verify that the refund logic correctly handles both ETH and ERC20 cases for each token. |  
  
---  
  
