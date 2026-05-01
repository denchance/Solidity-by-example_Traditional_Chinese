---
title: View 與 Pure 函數
version: 0.8.26
description: Solidity 中 view 與 pure 函數的範例
keywords: [view, pure, 函數]
cyfrinLink: https://www.cyfrin.io/glossary/view-and-pure-functions-solidity-code-example
---

讀取器（getter）函數可以宣告為 `view` 或 `pure`。

`view` 函數宣告不會修改任何狀態。

`pure` 函數宣告不會修改也不會讀取任何狀態變數。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 定義一個合約，展示 view 與 pure 函數的差異
contract ViewAndPure {
    uint256 public x = 1;

    // view 函數：承諾不修改狀態，但可以讀取狀態變數
    function addToX(uint256 y) public view returns (uint256) {
        return x + y; // 讀取 x 但不修改它
    }

    // pure 函數：承諾不修改也不讀取任何狀態變數
    // 僅依賴傳入的參數進行計算
    function add(uint256 i, uint256 j) public pure returns (uint256) {
        return i + j;
    }
}
```
