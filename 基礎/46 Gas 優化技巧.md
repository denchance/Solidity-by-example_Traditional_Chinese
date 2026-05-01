---
title: Gas 優化技巧
version: 0.8.26
description: Solidity 中節省 Gas 的程式碼撰寫技巧
keywords: [gas, 優化, 節省, calldata, memory, short circuit, caching]
cyfrinLink: https://www.cyfrin.io/glossary/gas-saving-techniques-solidity-code-example
---

以下是一些常見的 Gas 節省（gas golf）技巧：

- 用 `calldata` 取代 `memory`（僅限讀取、不可修改的參數）
- 將狀態變數載入本地記憶體變數後再操作
- 將 `for` 迴圈的 `i++` 改為 `++i`
- 快取陣列元素到本地變數
- 短路求值（short circuit）— 提前終止不必要的邏輯判斷

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// Gas Golf：示範逐步優化 Gas 消耗
contract GasGolf {
    // Gas 消耗逐步優化記錄：
    // 原始版本 - 50908 gas
    // 改用 calldata - 49163 gas
    // 將狀態變數載入 memory - 48952 gas
    // 加入短路求值 - 48634 gas
    // 優化迴圈遞增方式 - 48244 gas
    // 快取陣列長度 - 48209 gas
    // 將陣列元素載入記憶體 - 48047 gas
    // 關閉 i 的溢位/下溢檢查（unchecked）- 47309 gas

    uint256 public total;

    // 原始版本 — 未進行 Gas 優化
    // function sumIfEvenAndLessThan99(uint[] memory nums) external {
    //     for (uint i = 0; i < nums.length; i += 1) {
    //         bool isEven = nums[i] % 2 == 0;
    //         bool isLessThan99 = nums[i] < 99;
    //         if (isEven && isLessThan99) {
    //             total += nums[i];
    //         }
    //     }
    // }

    // Gas 優化版本（整合所有技巧）
    // [1, 2, 3, 4, 5, 100]
    function sumIfEvenAndLessThan99(uint256[] calldata nums) external {
        // 技巧：將狀態變數 total 載入本地記憶體，避免多次讀取儲存
        uint256 _total = total;
        // 技巧：快取陣列長度，避免每次迴圈都讀取
        uint256 len = nums.length;

        for (uint256 i = 0; i < len;) {
            // 技巧：將陣列元素載入本地變數，避免重複讀取
            uint256 num = nums[i];
            // 技巧：短路求值 — 若 num % 2 != 0，後面的 num < 99 不會被執行
            if (num % 2 == 0 && num < 99) {
                _total += num;
            }
            // 技巧：使用 unchecked 關閉溢位檢查，搭配 ++i（比 i++ 更省 Gas）
            unchecked {
                ++i;
            }
        }

        // 最後一次性寫回狀態變數
        total = _total;
    }
}
```
