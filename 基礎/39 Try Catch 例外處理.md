---
title: Try Catch 例外處理
version: 0.8.26
description: Solidity 中 try / catch 的範例
keywords: [try, catch, 例外, 錯誤, 外部呼叫]
cyfrinLink: https://www.cyfrin.io/glossary/try-catch-solidity-code-example
---

Solidity 的 `try / catch` 只能捕捉來自**外部函數呼叫**和**合約建立**中的錯誤。它無法捕捉內部函數呼叫的錯誤。

`try / catch` 可以捕捉以下類型的錯誤：
- `catch Error(string memory reason)` — 捕捉 `require` 和 `revert` 的錯誤訊息
- `catch (bytes memory reason)` — 捕捉 `assert` 失敗（Panic 錯誤）及其他低階錯誤
- `catch` — 捕捉所有錯誤（泛型捕捉）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 外部合約 Foo：用於 try / catch 範例
contract Foo {
    address public owner;

    constructor(address _owner) {
        require(_owner != address(0), "invalid address");
        assert(_owner != 0x0000000000000000000000000000000000000001);
        owner = _owner;
    }

    function myFunc(uint256 x) public pure returns (string memory) {
        require(x != 0, "require failed");
        return "my func was called";
    }
}

// 合約 Bar：展示 try / catch 的兩種使用情境
contract Bar {
    event Log(string message);
    event LogBytes(bytes data);

    Foo public foo;

    constructor() {
        // 建立 Foo 合約實例，用於外部呼叫的 try / catch 範例
        foo = new Foo(msg.sender);
    }

    // ==========================================
    // 範例一：try / catch 用於外部函數呼叫
    // ==========================================
    // tryCatchExternalCall(0) → Log("external call failed")
    // tryCatchExternalCall(1) → Log("my func was called")
    function tryCatchExternalCall(uint256 _i) public {
        // 嘗試呼叫外部合約 foo 的 myFunc 函數
        try foo.myFunc(_i) returns (string memory result) {
            // 呼叫成功時執行
            emit Log(result);
        } catch {
            // 呼叫失敗時執行（泛型捕捉）
            emit Log("external call failed");
        }
    }

    // ==========================================
    // 範例二：try / catch 用於合約建立
    // ==========================================
    // tryCatchNewContract(0x00...00) → Log("invalid address")
    // tryCatchNewContract(0x00...01) → LogBytes("")
    // tryCatchNewContract(0x00...02) → Log("Foo created")
    function tryCatchNewContract(address _owner) public {
        // 嘗試建立新的 Foo 合約
        try new Foo(_owner) returns (Foo foo) {
            // 你可以在這裡使用變數 foo
            emit Log("Foo created");
        } catch Error(string memory reason) {
            // 捕捉 require() 和 revert() 的失敗（附帶錯誤訊息字串）
            emit Log(reason);
        } catch (bytes memory reason) {
            // 捕捉 assert() 失敗及其他低階錯誤
            emit LogBytes(reason);
        }
    }
}
```
