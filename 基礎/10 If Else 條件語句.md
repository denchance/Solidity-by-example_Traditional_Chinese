---
title: If Else 條件語句
version: 0.8.26
description: Solidity 中的 If Else 條件語句
keywords: [if, else, 條件, 語句, 三元, 控制流程]
cyfrinLink: https://www.cyfrin.io/glossary/if-else-solidity-code-example
---

Solidity 支援條件語句（conditional statements）`if`、`else if` 和 `else`。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 定義一個合約，展示 if / else 條件語句的用法
contract IfElse {
    // 使用 if、else if、else 進行多條件判斷
    function foo(uint256 x) public pure returns (uint256) {
        if (x < 10) {
            return 0;
        } else if (x < 20) {
            return 1;
        } else {
            return 2;
        }
    }

    // 使用三元運算子（ternary operator）簡化條件判斷
    function ternary(uint256 _x) public pure returns (uint256) {
        // 以下為等價的 if / else 寫法：
        // if (_x < 10) {
        //     return 1;
        // }
        // return 2;

        // 簡寫的 if / else 語句
        // "?" 運算子稱為三元運算子（ternary operator）
        return _x < 10 ? 1 : 2;
    }
}
```
