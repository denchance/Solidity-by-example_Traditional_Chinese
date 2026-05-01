---
title: Gas 與 Gas 價格
version: 0.8.26
description: Solidity 中的 Gas 與 Gas 限制範例
keywords: [gas, 交易費用, gas 限制]
cyfrinLink: https://www.cyfrin.io/glossary/gas-and-gas-price-solidity-code-example
---

### 一筆交易需要支付多少 `ether`？

你需要支付 `gas spent * gas price` 數量的 `ether`，其中：

- `gas` 是一種計算單位
- `gas spent` 是一筆交易中使用的 `gas` 總量
- `gas price` 是你願意為每個 `gas` 支付多少 `ether`

出價較高 gas price 的交易會優先被納入區塊（block）中。

未使用完的 gas 將會退還。

### Gas 限制（Gas Limit）

你可以花費的 gas 數量有兩個上限：

- `gas limit`（你為交易願意使用的最大 gas 量，由你設定）
- `block gas limit`（一個區塊中允許的最大 gas 量，由網路設定）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 定義一個合約，展示 Gas 耗盡時的行為
contract Gas {
    uint256 public i = 0;

    // 耗盡你發送的所有 gas 會導致交易失敗
    // 狀態變更會被還原（revert）
    // 已消耗的 gas 不會退還
    function forever() public {
        // 這裡我們執行一個無限迴圈（loop），直到所有 gas 耗盡
        // 交易最終會失敗
        while (true) {
            i += 1;
        }
    }
}
```
