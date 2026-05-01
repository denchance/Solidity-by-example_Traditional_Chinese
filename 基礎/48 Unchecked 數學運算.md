---
title: Unchecked 數學運算
version: 0.8.26
description: Solidity 中使用 unchecked 跳過溢位檢查來節省 Gas 的範例
keywords: [gas, unchecked, 數學, 溢位, 下溢, overflow, underflow]
cyfrinLink: https://www.cyfrin.io/glossary/unchecked-math-solidity-code-example
---

自 Solidity 0.8.0 起，數學運算的溢位（overflow）和下溢（underflow）預設會拋出錯誤。你可以使用 `unchecked` 區塊來關閉此檢查，以節省 Gas。

關閉溢位／下溢檢查可以節省 Gas，但需要開發者自行確保運算結果不會超出範圍。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

contract UncheckedMath {
    // 加法：預設版本 vs unchecked 版本
    function add(uint256 x, uint256 y) external pure returns (uint256) {
        // 預設版本：22291 gas（會檢查溢位）
        // return x + y;

        // unchecked 版本：22103 gas（跳過溢位檢查）
        unchecked {
            return x + y;
        }
    }

    // 減法：預設版本 vs unchecked 版本
    function sub(uint256 x, uint256 y) external pure returns (uint256) {
        // 預設版本：22329 gas
        // return x - y;

        // unchecked 版本：22147 gas
        unchecked {
            return x - y;
        }
    }

    // 將複雜的數學運算邏輯全部包裹在 unchecked 中
    function sumOfCubes(uint256 x, uint256 y) external pure returns (uint256) {
        // 將複雜的數學邏輯包裹在 unchecked 區塊中
        unchecked {
            uint256 x3 = x * x * x; // x 的三次方
            uint256 y3 = y * y * y; // y 的三次方

            return x3 + y3;
        }
    }
}
```
