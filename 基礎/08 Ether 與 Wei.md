---
title: Ether 與 Wei
version: 0.8.26
description: Solidity 中的 Ether 與 Wei 範例
keywords: [資料, 變數, ether, wei, 單位]
cyfrinLink: https://www.cyfrin.io/glossary/ether-and-wei-solidity-code-example
---

交易（transaction）使用 `ether` 支付。

就像 1 美元等於 100 美分，1 `ether` 等於 10^18 `wei`。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 定義一個合約，展示 Ether 與 Wei 的單位換算關係
contract EtherUnits {
    uint256 public oneWei = 1 wei;
    // 1 wei 等於 1
    bool public isOneWei = (oneWei == 1);

    uint256 public oneGwei = 1 gwei;
    // 1 gwei 等於 10^9 wei
    bool public isOneGwei = (oneGwei == 1e9);

    uint256 public oneEther = 1 ether;
    // 1 ether 等於 10^18 wei
    bool public isOneEther = (oneEther == 1e18);
}
```
