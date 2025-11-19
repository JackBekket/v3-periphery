# Uniswap V3 Periphery Interfaces  
The `contracts/interfaces` directory contains a collection of Solidity interfaces that together define the public API for the **Uniswap V3 periphery** logic – from ERC‑20 metadata to NFT position management, payments, quoter helpers and the core swap router.  The package is intended to be implemented by one or more concrete contracts (e.g., `Periphery.sol`, `Router.sol`) that will expose all of these functions as entry points for external callers.

---

## Short Summary  
* All files are pure interface definitions; they declare function signatures, events and structs but no state variables.  
* The interfaces extend OpenZeppelin ERC‑20/721 contracts and each other interface in the folder, creating a tightly‑coupled API that can be used by a single periphery contract or split across several logic contracts.  
* The package is ready to be compiled with Solidity ≥ 0.7.5 (ABI coder v2) and can be called directly from an off‑chain script or via a multicall wrapper.

---

## Environment Variables, Flags & Cmd‑Line Arguments  

| Variable / Flag | Description |
|-----------------|-------------|
| `--optimize`  | Enables ABI coder v2 for all interfaces. |
| `--evm-version 0.7.5+` | Required compiler version (used in `IPoolInitializer.sol`). |
| `--output contracts/interfaces/…` | Path to each interface file; the build script will copy them into the final artifact. |

---

## Project Package Structure  

```
contracts/
└─ interfaces/
   ├─ IERC20Metadata.sol
   ├─ IERC721Permit.sol
   ├─ IMulticall.sol
   ├─ INonfungiblePositionManager.sol
   ├─ INonfungibleTokenPositionDescriptor.sol
   ├─ IPeripheryImmutableState.sol
   ├─ IPeripheryPayments.sol
   ├─ IPeripheryPaymentsWithFee.sol
   ├─ IPoolInitializer.sol
   ├─ IQuoter.sol
   ├─ IQuoterV2.sol
   ├─ ISelfPermit.sol
   ├─ ISwapRouter.sol
   ├─ ITickLens.sol
   └─ IV3Migrator.sol
```

---

## Relations Between Code Entities  

| Interface | Extends / Imports | Key Functions | Internal Call Chain (expected) |
|-----------|-------------------|---------------|--------------------------------|
| `IERC20Metadata` | `@openzeppelin/contracts/token/ERC20/IERC20.sol` | `name()`, `symbol()`, `decimals()` | Implemented by the ERC‑20 token used in positions. |
| `IERC721Permit` | `@openzeppelin/contracts/token/ERC721/IERC721.sol` | `PERMIT_TYPEHASH()`, `DOMAIN_SEPARATOR()`, `permit(...)` | Used by `INonfungiblePositionManager.mint()` to grant approvals. |
| `IMulticall` | – | `multicall(bytes[] calldata)` | Provides a generic wrapper that concrete contracts can use for batch calls (e.g., router → migrator). |
| `INonfungiblePositionManager` | `IERC721Permit`, `IPoolInitializer`, `ISelfPermit`, `IPeripheryPayments`, `IPeripheryImmutableState` | `positions()`, `mint()`, `increaseLiquidity()`, `decreaseLiquidity()`, `collect()`, `burn()` | Calls `selfPermit(...)`, then `createAndInitializePoolIfNecessary(...)`, updates internal mapping, emits events. |
| `INonfungibleTokenPositionDescriptor` | `./INonfungiblePositionManager.sol` | `tokenURI(...)` | Reads position data from the manager and returns a URI string. |
| `IPeripheryImmutableState` | – | `factory()`, `WETH9()` | Provides immutable addresses used by all other interfaces. |
| `IPeripheryPayments` | – | `unwrapWETH9(...)`, `refundETH()`, `sweepToken(...)` | Used by the router to move ETH and ERC‑20 balances between positions. |
| `IPeripheryPaymentsWithFee` | `IPeripheryPayments.sol` | `unwrapWETH9WithFee(...)`, `sweepTokenWithFee(...)` | Adds fee handling to payments. |
| `IPoolInitializer` | – | `createAndInitializePoolIfNecessary(...)` | Called by the router or migrator to create a V3 pool. |
| `IQuoter` | – | `quoteExactInput()`, `quoteExactInputSingle()`, `quoteExactOutput()`, `quoteExactOutputSingle()` | Provides price estimates for swaps; used by the router before executing a swap. |
| `IQuoterV2` | – | `quoteExactInput(...)`, `quoteExactInputSingle(…)`, `quoteExactOutput(...)`, `quoteExactOutputSingle(…)` | Extended quoter that returns gas estimates and intermediate data. |
| `ISelfPermit` | – | `selfPermit()`, `selfPermitIfNecessary()`, `selfPermitAllowed()`, `selfPermitAllowedIfNecessary()` | Grants the router permission to spend tokens on behalf of a user. |
| `ISwapRouter` | `IUniswapV3SwapCallback.sol` | `exactInputSingle(...)`, `exactInput(...)`, `exactOutputSingle(...)`, `exactOutput(...)` | Core swap functions that call quoter, payments and position manager. |
| `ITickLens` | – | `getPopulatedTicksInWord()` | Reads tick data from a pool’s bitmap; used by the router for path calculations. |
| `IV3Migrator` | `IMulticall.sol`, `ISelfPermit.sol`, `IPoolInitializer.sol` | `migrate(MigrateParams calldata)` | Migrates liquidity from V2 to V3, calling all of the above interfaces in sequence. |

---

## Security & Edge‑Cases  

### 1. Vulnerabilities & Testing Points  
| Item | Notes |
|------|-------|
| **Unchecked math** | All arithmetic is performed by concrete contracts; ensure `checked` keyword or use of SafeMath where needed (e.g., in `migrate`). |
| **Delegatecall slots** | If the periphery contract uses a proxy pattern, all external functions should be at storage slot 0 to minimize gas. |
| **Reentrancy** | The router’s swap functions are payable; guard against re‑entry with a non‑reentrant modifier (e.g., `nonReentrant`). |
| **Gas estimation** | QuoterV2 returns gas estimates; test that the returned values match actual execution cost. |
| **Event emission** | Each external function should emit an event (`IncreaseLiquidity`, `Collect`, etc.) to aid off‑chain monitoring. |

### 2. External Function → Internal Call Chain → Expected State Changes  

| External | Internal Calls (in order) | State Changes |
|----------|---------------------------|---------------|
| `ISwapRouter.exactInputSingle` | `IQuoter.quoteExactInputSingle()` → `IPeripheryPayments.unwrapWETH9WithFee()` → `INonfungiblePositionManager.mint()` | Updates position mapping, pool liquidity, and balances of msg.sender. |
| `IV3Migrator.migrate` | `ISelfPermit.selfPermitAllowedIfNecessary()` → `IPoolInitializer.createAndInitializePoolIfNecessary()` → `ISwapRouter.exactInputSingle()` | Moves V2 liquidity to new V3 pool; updates positions and fee growth. |

### 3. Public / External / Internal Functions  

| Interface | Function | Visibility | Modifiers |
|-----------|----------|------------|------------|
| `IERC20Metadata` | `name()`, `symbol()`, `decimals()` | external view | – |
| `IERC721Permit` | `PERMIT_TYPEHASH()`, `DOMAIN_SEPARATOR()`, `permit(...)` | external pure / view / payable | – |
| `IMulticall` | `multicall(bytes[] calldata)` | external payable | – |
| `INonfungiblePositionManager` | `positions()`, `mint()`, `increaseLiquidity()`, `decreaseLiquidity()`, `collect()`, `burn()` | external payable | – |
| `IPeripheryImmutableState` | `factory()`, `WETH9()` | external view | – |
| `IPeripheryPayments` | `unwrapWETH9(...)`, `refundETH()`, `sweepToken(...)` | external payable | – |
| `IPeripheryPaymentsWithFee` | `unwrapWETH9WithFee(...)`, `sweepTokenWithFee(...)` | external payable | – |
| `IPoolInitializer` | `createAndInitializePoolIfNecessary(...)` | external payable | – |
| `IQuoter` | `quoteExactInput()`, `quoteExactInputSingle()`, `quoteExactOutput()`, `quoteExactOutputSingle()` | external | – |
| `IQuoterV2` | `quoteExactInput(...)`, `quoteExactInputSingle(…)`, `quoteExactOutput(...)`, `quoteExactOutputSingle(…)` | external | – |
| `ISelfPermit` | `selfPermit()`, `selfPermitIfNecessary()`, `selfPermitAllowed()`, `selfPermitAllowedIfNecessary()` | external payable | – |
| `ISwapRouter` | `exactInputSingle(...)`, `exactInput(...)`, `exactOutputSingle(...)`, `exactOutput(...)` | external payable | – |
| `ITickLens` | `getPopulatedTicksInWord(address pool, int16 tickBitmapIndex)` | external view | – |
| `IV3Migrator` | `migrate(MigrateParams calldata)` | external | – |

### 4. Emit Calls & Purpose  

* `INonfungiblePositionManager` emits:  
  * `IncreaseLiquidity(uint256 indexed tokenId, uint128 liquidity, uint256 amount0, uint256 amount1)` – after mint or liquidity increase.  
  * `DecreaseLiquidity(...)`, `Collect(...)`, `Burn(...)`.  
* `ISwapRouter` should emit a swap event (e.g., `SwapExecuted`).  
* `IV3Migrator` may emit `Migrated(address pair, address recipient, uint256 amount0, uint256 amount1)`.

### 5. Modifiers  

| Modifier | Protected Functions |
|----------|---------------------|
| `nonReentrant` | All swap and migration functions (in router & migrator). |

### 6. Notes for Each Public/External Entry Point  

* **`ISwapRouter.exactInputSingle(params)`** – expects a calldata struct with token addresses, fee tier, recipient, deadline, amountIn, amountOutMinimum, sqrtPriceLimitX96.  
* **`IV3Migrator.migrate(params)`** – expects a single struct containing all migration data (pair address, liquidity, percentages, tokens, ticks, amounts, recipient, deadline, refund flag).  

### 7. Assert / Require Usage  

Concrete implementations should include:  
* `require(token0 != token1 && fee > 0, "Invalid pool")` in `createAndInitializePoolIfNecessary`.  
* `assert(msg.sender == tx.origin)` in the router to ensure correct caller.  

### 8. Privilege Level‑Up of `msg.sender`  

The periphery contract can grant itself permission to spend tokens on behalf of a user via `ISelfPermit.selfPermitAllowedIfNecessary()`, thereby allowing subsequent calls (e.g., `mint`) to use `address(this)` as the spender.

### 9. Liquidity & Balance Flow  

* Liquidity is moved from V2 pair → new V3 pool in `migrate`.  
* Balances of msg.sender are updated by `ISwapRouter` when executing swaps; ETH and ERC‑20 balances flow through `IPeripheryPayments`.

---

## Edge‑Cases Where the Contract Could Break  

1. **Empty calldata array** – `multicall()` should revert if `data.length == 0`.  
2. **Invalid tick index** – `ITickLens.getPopulatedTicksInWord` must handle out‑of‑bounds indices gracefully.  
3. **Deadline expiry** – All functions that use a deadline (`exactInputSingle`, `migrate`) need to check `block.timestamp <= deadline`.  
4. **Fee overflow** – Ensure that fee calculations in `IPeripheryPaymentsWithFee.unwrapWETH9WithFee()` do not overflow uint256.  

---

## Quick Launch Edge‑Case Summary  

* The periphery contract can be deployed once and then called via a multicall wrapper (`IMulticall.multicall`) to batch multiple operations (e.g., `migrate` + `exactInputSingle`).  
* Off‑chain scripts can call the quoter functions first to obtain gas estimates, then build a calldata struct for the router.  

---

**<end_of_output>**