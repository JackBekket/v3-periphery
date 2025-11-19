# contracts/examples/PairFlash.sol  
# PairFlash Contract Summary  
  
## Package / Component  
**File:** `PairFlash.sol` – a periphery contract that implements the Uniswap V3 flash function and performs arbitrage swaps between two pools.  
  
---  
  
## Imports  
| Import | Purpose |  
|--------|---------|  
| `@uniswap/v3-core/contracts/interfaces/callback/IUniswapV3FlashCallback.sol` | Interface for the flash callback. |  
| `@uniswap/v3-core/contracts/libraries/LowGasSafeMath.sol` | Checked math helpers for `uint256` and `int256`. |  
| `../base/PeripheryPayments.sol` | Base contract providing `pay()` helper and event emission. |  
| `../base/PeripheryImmutableState.sol` | Stores immutable state (`factory`, `WETH9`). |  
| `../libraries/PoolAddress.sol` | Computes pool addresses from a `PoolKey`. |  
| `../libraries/CallbackValidation.sol` | Validates that the callback is called by the correct pool. |  
| `../libraries/TransferHelper.sol` | Safe ERC20 approvals for swaps. |  
| `../interfaces/ISwapRouter.sol` | Interface to the Uniswap V3 router used for exact‑input single swaps. |  
  
---  
  
## External Data / Input Sources  
* **FlashParams** – passed by a user when calling `initFlash`.    
  * `token0`, `token1`: addresses of the two tokens in the pair.    
  * `fee1`: fee of the pool from which we borrow.    
  * `amount0`, `amount1`: amounts to borrow for token0 and token1.    
  * `fee2`, `fee3`: fees of the two arbitrage pools (token1→token0 and token0→token1).    
  
* **FlashCallbackData** – encoded in the flash call, decoded inside `uniswapV3FlashCallback`.    
  * Contains the same amounts, a payer address (`msg.sender`), the computed `PoolKey`, and the two arbitrage fees.  
  
---  
  
## TODO Comments  
| Line | Comment |  
|------|---------|  
| 12 | “fee2 and fee3 are the two other fees associated with the two other pools of token0 and token1” – clarifies struct purpose. |  
| 20 | “// fee1 is the fee of the pool from the initial borrow …” – explains `FlashParams`. |  
  
---  
  
## State Variables  
```solidity  
ISwapRouter public immutable swapRouter;  
```  
* Inherited state from `PeripheryImmutableState` (factory, WETH9) precedes this variable.    
* Order: `swapRouter` is declared after the base contracts to keep a logical grouping of periphery‑specific data.  
  
---  
  
## Functions & Modifiers  
| Function | Visibility | Modifiers | Notes |  
|----------|------------|-----------|-------|  
| `constructor(...)` | public (implicit) | none | Initializes immutable `swapRouter`. |  
| `uniswapV3FlashCallback(...)` | external override | none | Implements the callback for a flash. |  
| `initFlash(FlashParams memory params)` | external | none | Starts the flash and passes data to the callback. |  
  
---  
  
## Major Code Parts (Markdown Sub‑Headers)  
  
### 1. Constructor  
```solidity  
constructor(  
    ISwapRouter _swapRouter,  
    address _factory,  
    address _WETH9  
) PeripheryImmutableState(_factory, _WETH9) {  
    swapRouter = _swapRouter;  
}  
```  
* Sets the immutable router and passes factory/WETH9 to the base constructor.  
  
### 2. `uniswapV3FlashCallback` – Flash Callback Logic  
```solidity  
function uniswapV3FlashCallback(  
    uint256 fee0,  
    uint256 fee1,  
    bytes calldata data  
) external override {  
    // Decode callback data  
    FlashCallbackData memory decoded = abi.decode(data, (FlashCallbackData));  
    CallbackValidation.verifyCallback(factory, decoded.poolKey);  
  
    address token0 = decoded.poolKey.token0;  
    address token1 = decoded.poolKey.token1;  
  
    // Compute minimum amounts to repay the flash  
    uint256 amount0Min = LowGasSafeMath.add(decoded.amount0, fee0);  
    uint256 amount1Min = LowGasSafeMath.add(decoded.amount1, fee1);  
  
    // Swap token1 → token0 in pool with fee2  
    TransferHelper.safeApprove(token1, address(swapRouter), decoded.amount1);  
    uint256 amountOut0 = swapRouter.exactInputSingle(  
        ISwapRouter.ExactInputSingleParams({  
            tokenIn: token1,  
            tokenOut: token0,  
            fee: decoded.poolFee2,  
            recipient: address(this),  
            deadline: block.timestamp,  
            amountIn: decoded.amount1,  
            amountOutMinimum: amount0Min,  
            sqrtPriceLimitX96: 0  
        })  
    );  
  
    // Swap token0 → token1 in pool with fee3  
    TransferHelper.safeApprove(token0, address(swapRouter), decoded.amount0);  
    uint256 amountOut1 = swapRouter.exactInputSingle(  
        ISwapRouter.ExactInputSingleParams({  
            tokenIn: token0,  
            tokenOut: token1,  
            fee: decoded.poolFee3,  
            recipient: address(this),  
            deadline: block.timestamp,  
            amountIn: decoded.amount0,  
            amountOutMinimum: amount1Min,  
            sqrtPriceLimitX96: 0  
        })  
    );  
  
    // Repay the borrowed amounts to the pair  
    if (amount0Min > 0) pay(token0, address(this), msg.sender, amount0Min);  
    if (amount1Min > 0) pay(token1, address(this), msg.sender, amount1Min);  
  
    // Pay profits back to the payer  
    if (amountOut0 > amount0Min) {  
        uint256 profit0 = amountOut0 - amount0Min;  
        pay(token0, address(this), decoded.payer, profit0);  
    }  
    if (amountOut1 > amount1Min) {  
        uint256 profit1 = amountOut1 - amount1Min;  
        pay(token1, address(this), decoded.payer, profit1);  
    }  
}  
```  
* Decodes callback data and validates the caller.    
* Performs two exact‑input single swaps to arbitrage between the two pools.    
* Uses `TransferHelper.safeApprove` for approvals and `pay()` (from `PeripheryPayments`) to send tokens back to the pair and to the original payer.    
  
### 3. `initFlash` – Flash Initiation  
```solidity  
function initFlash(FlashParams memory params) external {  
    PoolAddress.PoolKey memory poolKey =  
        PoolAddress.PoolKey({token0: params.token0, token1: params.token1, fee: params.fee1});  
    IUniswapV3Pool pool = IUniswapV3Pool(PoolAddress.computeAddress(factory, poolKey));  
  
    pool.flash(  
        address(this),  
        params.amount0,  
        params.amount1,  
        abi.encode(  
            FlashCallbackData({  
                amount0: params.amount0,  
                amount1: params.amount1,  
                payer: msg.sender,  
                poolKey: poolKey,  
                poolFee2: params.fee2,  
                poolFee3: params.fee3  
            })  
        )  
    );  
}  
```  
* Builds a `PoolKey` for the initial borrow pool.    
* Calls `flash()` on that pool, passing this contract as recipient and encoding callback data.  
  
---  
  
## Security & Edge‑Cases  
  
| Aspect | Observation |  
|--------|-------------|  
| **Checked math** | All arithmetic uses `LowGasSafeMath.add`, ensuring overflow safety. No unchecked casts are present. |  
| **State variable packing** | `swapRouter` is declared after inherited state, keeping a logical grouping; could be packed with other periphery variables if needed. |  
| **Delegatecall slots** | Not applicable – this contract does not use delegatecalls. |  
| **Constructor arguments** | Only one argument (`_swapRouter`) is stored; factory and WETH9 are passed to the base constructor. |  
| **Public / external functions** | `constructor`, `uniswapV3FlashCallback`, `initFlash`. All are public/external, no modifiers beyond `override`. |  
| **Emit calls** | The `pay()` helper (from `PeripheryPayments`) emits events for each repayment and profit payment; these should be verified in the base contract. |  
| **Require / assert** | `CallbackValidation.verifyCallback` ensures the callback originates from the correct pool. No explicit `require` statements are present, but the validation covers safety. |  
| **Interaction with balances** | The contract receives borrowed amounts via `flash()`, swaps them back to itself, and pays back to the pair (`msg.sender`). All transfers use `TransferHelper.safeApprove` for ERC20 approvals. |  
  
---  
  
### Potential Edge Cases  
* If either swap fails (e.g., due to slippage), the callback will revert; ensure that `amountOutMinimum` values are set correctly.  
* The contract assumes `sqrtPriceLimitX96: 0` is acceptable for both swaps; consider adding a parameter if dynamic limits are needed.  
* Gas usage could be optimized by reusing approvals or batching events, but current logic is clear and maintainable.  
  
---  
  
