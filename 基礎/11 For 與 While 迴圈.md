---
title: For 與 While 迴圈
version: 0.8.26
description: Solidity 中 for 與 while 迴圈的範例
keywords: [for, 迴圈, while, do, 迭代]
cyfrinLink: https://www.cyfrin.io/glossary/for-and-while-loop-solidity-code-example
---

Solidity 支援 `for`、`while` 和 `do while` 迴圈（loop）。

不要撰寫無邊界的迴圈，因為這可能會觸及 Gas 限制（gas limit），導致交易失敗。

基於上述原因，`while` 和 `do while` 迴圈很少被使用。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 定義一個合約，展示 for 與 while 迴圈的用法
contract Loop {
    function loop() public pure {
        // for 迴圈：初始設定; 條件; 每次迭代後的更新
        for (uint256 i = 0; i < 10; i++) {
            if (i == 3) {
                // 使用 continue 跳過當前迭代，繼續下一次迭代
                continue;
            }
            if (i == 5) {
                // 使用 break 完全退出迴圈
                break;
            }
        }

        // while 迴圈：只要條件為 true 就繼續執行
        uint256 j;
        while (j < 10) {
            j++;
        }
    }
}
```
