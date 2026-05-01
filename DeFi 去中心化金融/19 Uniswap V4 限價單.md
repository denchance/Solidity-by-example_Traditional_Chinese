---
title: Uniswap V4 限價單
version: 0.8.26
description: Uniswap V4 限價單掛鉤（Limit Order Hook）範例
keywords: [defi, uniswap, v4, limit, order, hook, amm, DeFi, 限價單]
---

Uniswap V4 掛鉤（Hooks）允許在兌換生命週期中執行自訂邏輯。此範例展示使用 `afterSwap` 掛鉤實作的限價單。

限價單與掛鉤的運作方式：

1. 使用者呼叫 `placeLimitOrder()` 指定 tick（價格）和方向
2. 代幣由掛鉤合約保管
3. 當兌換使價格越過目標 tick 時，觸發 `afterSwap`
4. 掛鉤偵測到已成交的訂單並執行它們
5. 使用者收到兌換後的代幣

掛鉤關鍵概念：

- **權限（Permissions）**——`getHookPermissions()` 宣告你實作了哪些掛鉤
- **掛鉤地址**——必須根據權限設定特定位元（使用 CREATE2）
- **回呼（Callbacks）**——PoolManager 在每個生命週期節點呼叫你的掛鉤

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

/// @notice 簡化版 Uniswap V4 限價單掛鉤
/// @dev 掛鉤允許在兌換生命週期中執行自訂邏輯
/// 此範例使用 afterSwap 展示基本的限價單機制
contract LimitOrderHook is IHooks {
    IPoolManager public immutable poolManager;

    // 映射：poolId => tick => zeroForOne => 總流動性
    mapping(bytes32 => mapping(int24 => mapping(bool => uint256))) public tickLiquidity;

    // 映射：poolId => tick => zeroForOne => 使用者 => 流動性
    mapping(bytes32 => mapping(int24 => mapping(bool => mapping(address => uint256))))
        public userPositions;

    error NotPoolManager();
    error InvalidTick();

    constructor(IPoolManager _poolManager) {
        poolManager = _poolManager;
    }

    /// @notice 在指定 tick 下達限價單
    /// @param key 要下單的池子
    /// @param tick 限價單的 tick（價格點位）
    /// @param zeroForOne true = 賣出 token0 換取 token1，false = 賣出 token1 換取 token0
    /// @param amount 要賣出的代幣數量
    function placeLimitOrder(
        PoolKey calldata key,
        int24 tick,
        bool zeroForOne,
        uint256 amount
    ) external {
        // 驗證 tick 在當前價格的正確一側
        (, int24 currentTick,,) = poolManager.getSlot0(toId(key));

        // 賣出 token0：tick 必須高於當前價格（價格上升方向）
        // 賣出 token1：tick 必須低於當前價格（價格下降方向）
        if (zeroForOne && tick <= currentTick) revert InvalidTick();
        if (!zeroForOne && tick >= currentTick) revert InvalidTick();

        bytes32 poolId = toId(key);

        // 從使用者轉入代幣
        Currency currency = zeroForOne ? key.currency0 : key.currency1;
        IERC20(Currency.unwrap(currency)).transferFrom(
            msg.sender,
            address(this),
            amount
        );

        // 記錄倉位
        tickLiquidity[poolId][tick][zeroForOne] += amount;
        userPositions[poolId][tick][zeroForOne][msg.sender] += amount;
    }

    /// @notice 每次兌換後由 PoolManager 呼叫
    /// @dev 檢查價格是否越過任何限價單 tick，並執行成交訂單
    function afterSwap(
        address,
        PoolKey calldata key,
        IPoolManager.SwapParams calldata params,
        BalanceDelta,
        bytes calldata
    ) external override returns (bytes4, int128) {
        // 安全性檢查：僅 PoolManager 可呼叫
        if (msg.sender != address(poolManager)) revert NotPoolManager();

        (, int24 currentTick,,) = poolManager.getSlot0(toId(key));
        bytes32 poolId = toId(key);

        // 檢查當前 tick 是否有待成交的限價單
        // zeroForOne 兌換使價格下降，檢查賣出 token1 的訂單
        // !zeroForOne 兌換使價格上升，檢查賣出 token0 的訂單
        bool checkZeroForOne = !params.zeroForOne;

        uint256 liquidity = tickLiquidity[poolId][currentTick][checkZeroForOne];

        if (liquidity > 0) {
            // 執行當前 tick 上的限價單
            _executeLimitOrders(key, currentTick, checkZeroForOne, liquidity);
        }

        return (IHooks.afterSwap.selector, 0);
    }

    /// @notice 執行指定 tick 上的限價單
    function _executeLimitOrders(
        PoolKey calldata key,
        int24 tick,
        bool zeroForOne,
        uint256 amount
    ) internal {
        // 在完整實作中，此函式會：
        // 1. 使用 poolManager.swap() 兌換代幣
        // 2. 將輸出代幣分發給限價單下單者
        // 3. 清除已成交的倉位

        bytes32 poolId = toId(key);

        // 清除 tick 流動性（訂單已成交）
        tickLiquidity[poolId][tick][zeroForOne] = 0;

        // 發送事件供鏈下追蹤
        emit LimitOrderFilled(poolId, tick, zeroForOne, amount);
    }

    /// @notice 使用者可以取消未成交的限價單
    function cancelLimitOrder(
        PoolKey calldata key,
        int24 tick,
        bool zeroForOne
    ) external {
        bytes32 poolId = toId(key);
        uint256 amount = userPositions[poolId][tick][zeroForOne][msg.sender];

        require(amount > 0, "No position");

        // 清除倉位
        userPositions[poolId][tick][zeroForOne][msg.sender] = 0;
        tickLiquidity[poolId][tick][zeroForOne] -= amount;

        // 退還代幣
        Currency currency = zeroForOne ? key.currency0 : key.currency1;
        IERC20(Currency.unwrap(currency)).transfer(msg.sender, amount);
    }

    /// @notice 回傳掛鉤權限——此範例只需要 afterSwap
    function getHookPermissions() public pure returns (Hooks.Permissions memory) {
        return Hooks.Permissions({
            beforeInitialize: false,
            afterInitialize: false,
            beforeAddLiquidity: false,
            afterAddLiquidity: false,
            beforeRemoveLiquidity: false,
            afterRemoveLiquidity: false,
            beforeSwap: false,
            afterSwap: true,  // 需要此權限！
            beforeDonate: false,
            afterDonate: false,
            beforeSwapReturnDelta: false,
            afterSwapReturnDelta: false,
            afterAddLiquidityReturnDelta: false,
            afterRemoveLiquidityReturnDelta: false
        });
    }

    // 輔助函式：計算池子 ID
    function toId(PoolKey memory key) internal pure returns (bytes32) {
        return keccak256(abi.encode(key));
    }

    // ============ 必要的掛鉤介面函式（未使用的掛鉤為無操作）============
    function beforeInitialize(address, PoolKey calldata, uint160)
        external pure override returns (bytes4) {
        return IHooks.beforeInitialize.selector;
    }
    function afterInitialize(address, PoolKey calldata, uint160, int24)
        external pure override returns (bytes4) {
        return IHooks.afterInitialize.selector;
    }
    function beforeAddLiquidity(address, PoolKey calldata, IPoolManager.ModifyLiquidityParams calldata, bytes calldata)
        external pure override returns (bytes4) {
        return IHooks.beforeAddLiquidity.selector;
    }
    function afterAddLiquidity(address, PoolKey calldata, IPoolManager.ModifyLiquidityParams calldata, BalanceDelta, BalanceDelta, bytes calldata)
        external pure override returns (bytes4, BalanceDelta) {
        return (IHooks.afterAddLiquidity.selector, BalanceDelta.wrap(0));
    }
    function beforeRemoveLiquidity(address, PoolKey calldata, IPoolManager.ModifyLiquidityParams calldata, bytes calldata)
        external pure override returns (bytes4) {
        return IHooks.beforeRemoveLiquidity.selector;
    }
    function afterRemoveLiquidity(address, PoolKey calldata, IPoolManager.ModifyLiquidityParams calldata, BalanceDelta, BalanceDelta, bytes calldata)
        external pure override returns (bytes4, BalanceDelta) {
        return (IHooks.afterRemoveLiquidity.selector, BalanceDelta.wrap(0));
    }
    function beforeSwap(address, PoolKey calldata, IPoolManager.SwapParams calldata, bytes calldata)
        external pure override returns (bytes4, BeforeSwapDelta, uint24) {
        return (IHooks.beforeSwap.selector, BeforeSwapDelta.wrap(0), 0);
    }
    function beforeDonate(address, PoolKey calldata, uint256, uint256, bytes calldata)
        external pure override returns (bytes4) {
        return IHooks.beforeDonate.selector;
    }
    function afterDonate(address, PoolKey calldata, uint256, uint256, bytes calldata)
        external pure override returns (bytes4) {
        return IHooks.afterDonate.selector;
    }

    // 事件：限價單成交
    event LimitOrderFilled(
        bytes32 indexed poolId,
        int24 tick,
        bool zeroForOne,
        uint256 amount
    );
}

// ============ 型別與介面 ============

// Currency 是一個地址包裝型別（address(0) 表示原生 ETH）
type Currency is address;

library CurrencyLibrary {
    function unwrap(Currency currency) internal pure returns (address) {
        return Currency.unwrap(currency);
    }
}

using CurrencyLibrary for Currency;

// 池子金鑰結構
struct PoolKey {
    Currency currency0;
    Currency currency1;
    uint24 fee;
    int24 tickSpacing;
    address hooks;
}

// BalanceDelta 與 BeforeSwapDelta 型別
type BalanceDelta is int256;
type BeforeSwapDelta is int256;

library Hooks {
    struct Permissions {
        bool beforeInitialize;
        bool afterInitialize;
        bool beforeAddLiquidity;
        bool afterAddLiquidity;
        bool beforeRemoveLiquidity;
        bool afterRemoveLiquidity;
        bool beforeSwap;
        bool afterSwap;
        bool beforeDonate;
        bool afterDonate;
        bool beforeSwapReturnDelta;
        bool afterSwapReturnDelta;
        bool afterAddLiquidityReturnDelta;
        bool afterRemoveLiquidityReturnDelta;
    }
}

// Uniswap V4 PoolManager 介面
interface IPoolManager {
    struct SwapParams {
        bool zeroForOne;
        int256 amountSpecified;
        uint160 sqrtPriceLimitX96;
    }

    struct ModifyLiquidityParams {
        int24 tickLower;
        int24 tickUpper;
        int256 liquidityDelta;
        bytes32 salt;
    }

    function getSlot0(bytes32 poolId)
        external
        view
        returns (uint160 sqrtPriceX96, int24 tick, uint24 protocolFee, uint24 lpFee);

    function swap(PoolKey memory key, SwapParams memory params, bytes calldata hookData)
        external
        returns (BalanceDelta);
}

// 掛鉤介面：所有 14 個生命週期回呼
interface IHooks {
    function beforeInitialize(address sender, PoolKey calldata key, uint160 sqrtPriceX96)
        external returns (bytes4);
    function afterInitialize(address sender, PoolKey calldata key, uint160 sqrtPriceX96, int24 tick)
        external returns (bytes4);
    function beforeAddLiquidity(address sender, PoolKey calldata key, IPoolManager.ModifyLiquidityParams calldata params, bytes calldata hookData)
        external returns (bytes4);
    function afterAddLiquidity(address sender, PoolKey calldata key, IPoolManager.ModifyLiquidityParams calldata params, BalanceDelta delta, BalanceDelta feesAccrued, bytes calldata hookData)
        external returns (bytes4, BalanceDelta);
    function beforeRemoveLiquidity(address sender, PoolKey calldata key, IPoolManager.ModifyLiquidityParams calldata params, bytes calldata hookData)
        external returns (bytes4);
    function afterRemoveLiquidity(address sender, PoolKey calldata key, IPoolManager.ModifyLiquidityParams calldata params, BalanceDelta delta, BalanceDelta feesAccrued, bytes calldata hookData)
        external returns (bytes4, BalanceDelta);
    function beforeSwap(address sender, PoolKey calldata key, IPoolManager.SwapParams calldata params, bytes calldata hookData)
        external returns (bytes4, BeforeSwapDelta, uint24);
    function afterSwap(address sender, PoolKey calldata key, IPoolManager.SwapParams calldata params, BalanceDelta delta, bytes calldata hookData)
        external returns (bytes4, int128);
    function beforeDonate(address sender, PoolKey calldata key, uint256 amount0, uint256 amount1, bytes calldata hookData)
        external returns (bytes4);
    function afterDonate(address sender, PoolKey calldata key, uint256 amount0, uint256 amount1, bytes calldata hookData)
        external returns (bytes4);
}

// ERC20 最小介面
interface IERC20 {
    function transferFrom(address sender, address recipient, uint256 amount)
        external returns (bool);
    function transfer(address recipient, uint256 amount)
        external returns (bool);
}
```
