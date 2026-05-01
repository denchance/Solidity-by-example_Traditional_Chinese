---
title: Uniswap V4 閃電貸
version: 0.8.26
description: Uniswap V4 閃電貸（Flash Loan）範例
keywords: [defi, uniswap, v4, flash, loan, amm, poolmanager, DeFi, 閃電貸]
---

Uniswap V4 閃電貸是**完全免費**的——不需要支付任何手續費！這得益於 V4 的閃電會計（flash accounting）機制。

運作流程：

1. 呼叫 `poolManager.unlock()` 開始
2. 在回呼中，呼叫 `poolManager.take()` 借入代幣（建立一筆債務）
3. 使用代幣進行套利、清算、抵押品互換等操作
4. 透過轉回代幣並呼叫 `poolManager.settle()` 來歸還
5. 只要淨差額歸零，交易就會成功

與 V3 需要對閃電貸收取手續費不同，V4 的單例架構（singleton architecture）和閃電會計使得借款基本免費——你只需要支付 Gas。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// Uniswap V4 PoolManager 合約地址（以太坊主網）
address constant POOL_MANAGER = 0x000000000004444c5dc75cB358380D2e3dE08A90;

/// @notice Uniswap V4 閃電貸範例
/// @dev V4 的閃電貸由於閃電會計機制而完全免費——無需手續費！
/// 在 unlock 回呼期間借入代幣，在回呼結束前歸還
contract UniswapV4Flash is IUnlockCallback {
    IPoolManager public immutable poolManager;

    error NotPoolManager();
    error FlashLoanFailed();

    constructor() {
        poolManager = IPoolManager(POOL_MANAGER);
    }

    /// @notice 執行閃電貸
    /// @param currency 要借入的代幣（使用 address(0) 表示原生 ETH）
    /// @param amount 借入數量
    /// @param data 傳遞給閃電貸邏輯的任意資料
    function flash(Currency currency, uint256 amount, bytes calldata data)
        external
    {
        // 編碼參數傳遞給 unlock 回呼
        bytes memory callbackData = abi.encode(
            FlashParams({
                currency: currency,
                amount: amount,
                sender: msg.sender,
                data: data
            })
        );

        // 呼叫 PoolManager.unlock 開始閃電貸流程
        poolManager.unlock(callbackData);
    }

    /// @notice PoolManager 的回呼函式——在此執行閃電貸邏輯
    function unlockCallback(bytes calldata callbackData)
        external
        override
        returns (bytes memory)
    {
        // 安全性檢查：僅允許 PoolManager 呼叫
        if (msg.sender != address(poolManager)) revert NotPoolManager();

        FlashParams memory params = abi.decode(callbackData, (FlashParams));

        // ----- 1. 從池子借入代幣（建立債務）-----
        poolManager.take(params.currency, address(this), params.amount);

        // ============================================
        // 在此處撰寫你的閃電貸邏輯！
        // 你現在擁有借入的代幣可以使用
        // ============================================

        // 範例：呼叫自訂邏輯
        _executeFlashLoanLogic(params.currency, params.amount, params.data);

        // ============================================
        // ----- 2. 歸還閃電貸 -----
        // ============================================

        // ERC20 代幣：轉帳給 PoolManager，然後 settle
        if (!isNative(params.currency)) {
            IERC20(Currency.unwrap(params.currency)).transfer(
                address(poolManager),
                params.amount
            );
            poolManager.settle(params.currency);
        } else {
            // 原生 ETH：使用 settle{value} 歸還
            poolManager.settle{value: params.amount}(params.currency);
        }

        // 無需手續費！差額歸零，unlock 將會成功
        return bytes("");
    }

    /// @notice 覆寫此函式以實作你的閃電貸邏輯
    function _executeFlashLoanLogic(
        Currency currency,
        uint256 amount,
        bytes memory data
    ) internal virtual {
        // 範例用途：套利、清算、抵押品互換等
        // 借入的代幣目前在本合約中
    }

    // 判斷是否為原生 ETH
    function isNative(Currency currency) internal pure returns (bool) {
        return Currency.unwrap(currency) == address(0);
    }

    // 允許接收 ETH
    receive() external payable {}

    // 閃電貸參數結構
    struct FlashParams {
        Currency currency;   // 借入的代幣
        uint256 amount;       // 借入數量
        address sender;       // 原始呼叫者
        bytes data;           // 自訂資料
    }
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

// Uniswap V4 PoolManager 介面
interface IPoolManager {
    function unlock(bytes calldata data) external returns (bytes memory);
    function settle(Currency currency) external payable returns (uint256);
    function take(Currency currency, address to, uint256 amount) external;
}

// unlock 回呼介面
interface IUnlockCallback {
    function unlockCallback(bytes calldata data) external returns (bytes memory);
}

// ERC20 最小介面
interface IERC20 {
    function transfer(address recipient, uint256 amount)
        external
        returns (bool);
    function balanceOf(address account) external view returns (uint256);
}
```
