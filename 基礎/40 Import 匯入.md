---
title: Import 匯入
version: 0.8.26
description: Solidity 中 import 匯入的範例
keywords: [匯入, import, 外部, 本地, 模組]
cyfrinLink: https://www.cyfrin.io/glossary/import-solidity-code-example
---

Solidity 支援匯入本地檔案和外部檔案。

### 本地匯入（Local Imports）

假設你的專案結構如下：

```
├── Import.sol
└── Foo.sol
```

`Import.sol` 可以直接透過檔名參照 `Foo.sol`。

### 外部匯入（External Imports）

你可以直接從 GitHub 匯入外部檔案，只需複製該檔案的 URL。例如，匯入 OpenZeppelin 的 ECDSA 簽名工具：

```solidity
import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/release-v4.5/contracts/utils/cryptography/ECDSA.sol";
```

以下是本地匯入的完整範例：

**Foo.sol** — 被匯入的檔案：

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 可以在合約之外宣告結構（struct）
struct Point {
    uint256 x;
    uint256 y;
}

// 可以在合約之外宣告自訂錯誤（error）
error Unauthorized(address caller);

// 可以在合約之外定義函數
function add(uint256 x, uint256 y) pure returns (uint256) {
    return x + y;
}

// 一般的合約也可以被匯入
contract Foo {
    string public name = "Foo";
}
```

**Import.sol** — 匯入 Foo.sol 的檔案：

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 方式一：匯入整個檔案
import "./Foo.sol";

// 方式二：具名匯入（named import）— 只匯入需要的特定符號
// 可以使用 as 重新命名，避免名稱衝突
import {Unauthorized, add as func, Point} from "./Foo.sol";

contract Import {
    // 使用從 Foo.sol 匯入的 Foo 合約
    Foo public foo = new Foo();

    // 呼叫匯入合約的函數
    function getFooName() public view returns (string memory) {
        return foo.name();
    }
}
```
