---
title: Uniswap V4 兌換
version: 0.8.26
description: Uniswap V4 代幣兌換（Swap）範例
keywords: [defi, uniswap, v4, swap, amm, poolmanager, DeFi, 兌換]
---

Uniswap V4 引入了單例 `PoolManager`（PoolManager），將所有池子集中在單一合約中管理。

與 V3 的主要差異：

- **單例架構（Singleton architecture）**——所有池子存在於同一個合約中
- **閃電會計（Flash accounting）**——代幣轉帳僅在最後發生，降低 Gas
- **unlock/unlockCallback 模式**——透過回呼模式進行互動

兌換步驟：

1. 呼叫 `poolManager.unlock()` 並傳入編碼的參數
2. PoolManager 呼叫你的 `unlockCallback()`
3. 在回呼內：執行兌換、結算輸入、提取輸出
4. 差額必須在 unlock 完成前歸零

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// Uniswap V4 PoolManager 合約地址（以太坊主網）
address constant POOL_MANAGER = 0x000000000004444c5dc75cB358380D2e3dE08A90;
address constant WETH = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2;
address constant USDC = 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48;

/// @notice 使用 PoolManager 直接在 Uniswap V4 進行兌換的範例
/// @dev V4 使用單例 PoolManager 與 unlock/unlockCallback 模式
contract UniswapV4Swap is IUnlockCallback {
    IPoolManager public immutable poolManager;

    error NotPoolManager();
    error SwapFailed();

    constructor() {
        poolManager = IPoolManager(POOL_MANAGER);
    }

    /// @notice 精確輸入兌換：用指定數量的輸入代幣換取輸出代幣
    /// @param key 識別池子的 PoolKey
    /// @param amountIn 輸入代幣數量
    /// @param minAmountOut 最少可接受的輸出數量
    function swapExactInput(
        PoolKey calldata key,
        uint128 amountIn,
        uint128 minAmountOut
    ) external returns (uint256 amountOut) {
        // 編碼兌換參數透過 unlock 回呼傳遞
        bytes memory data = abi.encode(
            SwapParams({
                key: key,
                amountIn: amountIn,
                minAmountOut: minAmountOut,
                zeroForOne: true,   // token0 → token1
                sender: msg.sender
            })
        );

        // 發起兌換——PoolManager 將會呼叫 unlockCallback
        bytes memory result = poolManager.unlock(data);
        amountOut = abi.decode(result, (uint256));
    }

    /// @notice PoolManager 在 unlock 後的回呼
    /// @dev 在此執行實際的兌換邏輯
    function unlockCallback(bytes calldata data)
        external
        override
        returns (bytes memory)
    {
        // 安全性檢查：僅 PoolManager 可呼叫
        if (msg.sender != address(poolManager)) revert NotPoolManager();

        SwapParams memory params = abi.decode(data, (SwapParams));

        // ----- 執行兌換 -----
        // zeroForOne: true = token0 → token1, false = token1 → token0
        // amountSpecified: 負數 = 精確輸入, 正數 = 精確輸出
        BalanceDelta delta = poolManager.swap(
            params.key,
            IPoolManager.SwapParams({
                zeroForOne: params.zeroForOne,
                amountSpecified: -int256(uint256(params.amountIn)),
                sqrtPriceLimitX96: params.zeroForOne
                    ? MIN_SQRT_PRICE + 1
                    : MAX_SQRT_PRICE - 1
            }),
            bytes("")
        );

        // 從 delta 計算輸出數量
        // delta.amount0() 為負數（合約欠池子）
        // delta.amount1() 為正數（池子欠合約）
        uint256 amountOut = params.zeroForOne
            ? uint256(int256(delta.amount1()))
            : uint256(int256(delta.amount0()));

        if (amountOut < params.minAmountOut) revert SwapFailed();

        // ----- 結算輸入代幣（支付所欠的）-----
        Currency inputCurrency = params.zeroForOne
            ? params.key.currency0
            : params.key.currency1;

        // 從使用者轉入代幣給 PoolManager，然後結算
        IERC20(Currency.unwrap(inputCurrency)).transferFrom(
            params.sender,
            address(poolManager),
            params.amountIn
        );
        poolManager.settle(inputCurrency);

        // ----- 提取輸出代幣（收取池子欠合約的）-----
        Currency outputCurrency = params.zeroForOne
            ? params.key.currency1
            : params.key.currency0;

        poolManager.take(outputCurrency, params.sender, amountOut);

        return abi.encode(amountOut);
    }

    // 兌換參數結構
    struct SwapParams {
        PoolKey key;
        uint128 amountIn;
        uint128 minAmountOut;
        bool zeroForOne;
        address sender;
    }
}

// ============ 型別與常數 ============

// 兌換的 sqrt 價格限制
uint160 constant MIN_SQRT_PRICE = 4295128739;
uint160 constant MAX_SQRT_PRICE =
    1461446703485210103287273052203988822378723970342;

// Currency 是一個地址包裝型別（address(0) 表示原生 ETH）
type Currency is address;

library CurrencyLibrary {
    function unwrap(Currency currency) internal pure returns (address) {
        return Currency.unwrap(currency);
    }
}

using CurrencyLibrary for Currency;

// 池子金鑰結構：唯一識別一個 V4 池子
struct PoolKey {
    Currency currency0;
    Currency currency1;
    uint24 fee;
    int24 tickSpacing;
    address hooks;
}

/// @notice 兌換操作回傳的餘額差額（BalanceDelta）
/// @dev 負數 = 你欠池子，正數 = 池子欠你
type BalanceDelta is int256;

library BalanceDeltaLibrary {
    // 從 BalanceDelta 中提取 amount0（高位 128 位元）
    function amount0(BalanceDelta delta) internal pure returns (int128) {
        return int128(int256(BalanceDelta.unwrap(delta) >> 128));
    }

    // 從 BalanceDelta 中提取 amount1（低位 128 位元）
    function amount1(BalanceDelta delta) internal pure returns (int128) {
        return int128(int256(BalanceDelta.unwrap(delta)));
    }
}

using BalanceDeltaLibrary for BalanceDelta;

// ============ 介面 ============

// Uniswap V4 PoolManager 介面
interface IPoolManager {
    struct SwapParams {
        bool zeroForOne;            // 兌換方向
        int256 amountSpecified;     // 負數 = 精確輸入，正數 = 精確輸出
        uint160 sqrtPriceLimitX96;  // 價格限制
    }

    function unlock(bytes calldata data) external returns (bytes memory);
    function swap(PoolKey memory key, SwapParams memory params, bytes calldata hookData)
        external
        returns (BalanceDelta);
    function settle(Currency currency) external payable returns (uint256);
    function take(Currency currency, address to, uint256 amount) external;
}

// unlock 回呼介面
interface IUnlockCallback {
    function unlockCallback(bytes calldata data) external returns (bytes memory);
}

// ERC20 最小介面
interface IERC20 {
    function transferFrom(address sender, address recipient, uint256 amount)
        external
        returns (bool);
    function approve(address spender, uint256 amount) external returns (bool);
}
```
