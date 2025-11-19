# Periphery Base Package

The `contracts/base` directory contains a set of **abstract contracts** that provide the core building blocks for a periphery module.  
They expose timestamp handling, ERC‑721 permits, liquidity management for Uniswap V3 pools, multicall support, immutable state, payment orchestration (with and without fee), validation helpers, pool initialization, and EIP‑2612 self‑permits.

---

## Project Package Structure

```
contracts/base/
├─ BlockTimestamp.sol
├─ ERC721Permit.sol
├─ LiquidityManagement.sol
├─ Multicall.sol
├─ PeripheryImmutableState.sol
├─ PeripheryPayments.sol
├─ PeripheryPaymentsWithFee.sol
├─ PeripheryValidation.sol
├─ PoolInitializer.sol
└─ SelfPermit.sol
```

---

## Short Summary of the Package

* **`BlockTimestamp`** – provides a virtual `_blockTimestamp()` that returns `block.timestamp`.  
* **`ERC721Permit`** – extends ERC‑721 with EIP‑712 permits; stores immutable name/​version hashes, calculates a domain separator, and implements `permit()`.  
* **`LiquidityManagement`** – offers an internal `addLiquidity()` routine and the callback handler `uniswapV3MintCallback()` for Uniswap V3 minting.  
* **`Multicall`** – executes a batch of delegatecalls from calldata and returns the results array.  
* **`PeripheryImmutableState`** – holds immutable factory & WETH9 addresses used by all derived periphery contracts.  
* **`PeripheryPayments`** – implements payment logic for WETH9 and generic ERC‑20 tokens, including `unwrapWETH9`, `sweepToken`, `refundETH`, and an internal helper `pay()`.  
* **`PeripheryPaymentsWithFee`** – extends payments with fee splits for WETH9 and ERC‑20 tokens.  
* **`PeripheryValidation`** – supplies a modifier `checkDeadline()` that validates deadlines against the current block timestamp.  
* **`PoolInitializer`** – creates or re‑initializes Uniswap V3 pools when needed, using the immutable factory address.  
* **`SelfPermit`** – implements EIP‑2612 permit calls for arbitrary tokens.

All contracts are abstract; a concrete periphery contract would inherit from them and provide the public entry points (e.g., `createAndInitializePoolIfNecessary`, `addLiquidity`, etc.).

---

## Environment Variables, Flags & Cmdline Arguments

| Variable / Flag | Description | Typical Value |
|------------------|-------------|---------------|
| `factory` | Address of Uniswap V3 factory contract. | Provided to `PeripheryImmutableState` constructor. |
| `WETH9` | Address of the wrapped‑ether token. | Provided to `PeripheryImmutableState`. |
| `name_`, `symbol_`, `version_` | Token name, symbol and version string for ERC‑721 permit. | Passed to `ERC721Permit` constructor. |
| `ChainId.get()` | Current chain ID used in domain separator. | Called from `ERC721Permit`. |
| `v`, `r`, `s` | Signature components for permits. | Provided by callers of `permit()`, `selfPermit()`, etc. |

**Flags / modifiers**

* All contracts use the default visibility (`internal`, `public`, `external`) and the `override` keyword where required.
* No explicit compiler flags are needed beyond the standard `pragma solidity ^0.7.6;`.

---

## How the Application Can Be Launched

1. **Deploy a concrete periphery contract** that inherits from all abstract base contracts (e.g., `PeripheryPaymentsWithFee`, `LiquidityManagement`, `PoolInitializer`).  
2. **Constructor arguments** – The derived constructor must forward `_factory` and `_WETH9` to `PeripheryImmutableState`, and optionally the ERC‑721 name/symbol/version to `ERC721Permit`.  
3. **Initial function calls** – After deployment, a user can call:  
   * `createAndInitializePoolIfNecessary(token0, token1, fee, sqrtPriceX96)` to create or re‑initialize a pool.  
   * `addLiquidity(params)` (internal) will be invoked by the derived contract when minting liquidity.  
   * `uniswapV3MintCallback()` is automatically triggered as part of the Uniswap V3 callback flow.  
4. **Payments** – The periphery can wrap/unwrap WETH9 and sweep ERC‑20 tokens via `unwrapWETH9WithFee`, `sweepTokenWithFee`.  
5. **Multicall** – A batch of calls (e.g., a permit followed by a liquidity addition) can be executed through `multicall()`.

---

## Relations Between Code Entities

| Entity | Depends on | Notes |
|--------|------------|-------|
| `_blockTimestamp()` | None – used by `ERC721Permit` and `PeripheryValidation`. |
| `DOMAIN_SEPARATOR()` | Uses `nameHash`, `versionHash`, `ChainId.get()`, `address(this)`. |
| `permit()` | Calls `_blockTimestamp()`, `DOMAIN_SEPARATOR()`, `IERC1271.isValidSignature()` or `ecrecover()`. |
| `addLiquidity()` | Reads pool slot0, calculates sqrt ratios via `TickMath`, and calls `IUniswapV3Pool.mint()`. |
| `uniswapV3MintCallback()` | Decodes calldata into `MintCallbackData` and pays owed amounts. |
| `pay()` (in `PeripheryPayments`) | Uses `IWETH9.balanceOf()`, `TransferHelper.safeTransferETH/transfer`. |
| `unwrapWETH9WithFee()` / `sweepTokenWithFee()` | Call `pay()` internally; rely on `selfPermitAllowedIfNecessary()` for fee splits. |
| `createAndInitializePoolIfNecessary()` | Calls `IUniswapV3Factory.getPool()`, `createPool()`, and `slot0()`. |

---

## Edge‑Cases & Potential Vulnerabilities

* **Missing parentheses** – In `PeripheryPayments.sol` the calls to `balanceOf(address(this)` lack a closing parenthesis; this must be fixed before deployment.  
* **Fee calculation precision** – The fee split uses integer division by 10 000; ensure that rounding errors are acceptable for small balances.  
* **Reentrancy** – Functions like `unwrapWETH9WithFee()` and `sweepTokenWithFee()` are payable; a reentrancy guard could be added if needed.  
* **Callback data decoding** – `uniswapV3MintCallback()` assumes the calldata layout matches `MintCallbackData`; any mismatch will revert.  
* **Pool initialization logic** – If a pool already exists but its sqrt‑price is non‑zero, `createAndInitializePoolIfNecessary()` currently does nothing; consider adding an update path if required.

---

## External Function → Internal Call Chain

| External function | Internal calls | Expected state changes |
|-------------------|---------------|------------------------|
| `permit()` (ERC721Permit) | `_blockTimestamp()`, `DOMAIN_SEPARATOR()`, `IERC1271.isValidSignature()` / `ecrecover()`, `_approve()` | Owner approval for tokenId. |
| `addLiquidity()` (LiquidityManagement) | `PoolAddress.computeAddress()`, `IUniswapV3Pool.slot0()`, `TickMath.getSqrtRatioAtTick()`, `LiquidityAmounts.getLiquidityForAmounts()`, `mint()` | Liquidity minted, pool state updated. |
| `createAndInitializePoolIfNecessary()` (PoolInitializer) | `IUniswapV3Factory.getPool()`, `createPool()`, `slot0()` | New or re‑initialized pool address stored in factory. |

---

## Summary

The package supplies a reusable foundation for periphery contracts that need timestamp handling, ERC‑721 permits, liquidity management, multicall support, immutable state, payment orchestration (with fee), validation, and pool initialization.  A concrete contract can inherit from all these modules to expose the full functionality required by an Uniswap V3 periphery.

**<end_of_output>**