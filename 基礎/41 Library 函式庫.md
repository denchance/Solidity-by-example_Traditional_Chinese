---
title: Library 函式庫
version: 0.8.26
description: 如何在 Solidity 中撰寫和使用函式庫（library）的範例
keywords: [函式庫, library, 內部函數, 部署, 連結]
cyfrinLink: https://www.cyfrin.io/glossary/library-solidity-code-example
---

函式庫（library）類似於合約，但有一些關鍵差異：函式庫中不能宣告任何狀態變數，也無法發送 Ether。

若函式庫的所有函數皆為 `internal`（內部），則該函式庫會被直接嵌入（embed）到使用它的合約中，無需獨立部署。

若函式庫包含 `public` 或 `external` 函數，則必須先將函式庫獨立部署，再與合約進行連結（link），合約才能使用。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// Math 函式庫：提供數學工具函數
library Math {
    // 使用牛頓迭代法計算平方根
    function sqrt(uint256 y) internal pure returns (uint256 z) {
        if (y > 3) {
            z = y;
            uint256 x = y / 2 + 1;
            while (x < z) {
                z = x;
                x = (y / x + x) / 2;
            }
        } else if (y != 0) {
            z = 1;
        }
        // 否則 z = 0（預設值）
    }
}

// 測試 Math 函式庫的合約
contract TestMath {
    // 直接透過 Math.sqrt() 呼叫函式庫函數
    function testSquareRoot(uint256 x) public pure returns (uint256) {
        return Math.sqrt(x);
    }
}

// Array 函式庫：提供陣列操作工具
// 刪除指定索引的元素並重新整理陣列，確保元素之間沒有空隙
library Array {
    function remove(uint256[] storage arr, uint256 index) public {
        // 將最後一個元素移到欲刪除的位置
        require(arr.length > 0, "Can't remove from empty array");
        arr[index] = arr[arr.length - 1];
        arr.pop();
    }
}

// 測試 Array 函式庫的合約
contract TestArray {
    // 使用 using ... for 語法，將 Array 函式庫附加到 uint256[] 型別
    using Array for uint256[];

    uint256[] public arr;

    function testArrayRemove() public {
        for (uint256 i = 0; i < 3; i++) {
            arr.push(i);
        }

        // 現在可以直接在 arr 上呼叫 remove()，就像它是陣列的方法
        arr.remove(1);

        assert(arr.length == 2);
        assert(arr[0] == 0);
        assert(arr[1] == 2);
    }
}
```
