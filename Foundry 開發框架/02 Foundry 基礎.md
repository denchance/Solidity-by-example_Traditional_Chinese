---
title: Foundry 基礎
version: 0.8.26
description: Foundry 基礎範例
keywords: [foundry, basic, counter, 測試, 基礎]
cyfrinLink: https://www.cyfrin.io/glossary/foundry-basic-solidity-code-example
---

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import {Test, console2, stdError} from "forge-std/Test.sol";

// 簡單的計數器合約
contract Counter {
    uint256 public count;

    function inc() external {
        count += 1;
    }

    function dec() external {
        count -= 1;
    }
}

// Foundry 基礎測試範例
contract CounterTest is Test {
    Counter public counter;

    // 每個測試之前執行
    function setUp() public {
        counter = new Counter();
    }

    function testInc() public {
        counter.inc();
        assertEq(counter.count(), 1);
    }

    // 以 testFail 開頭的測試——預期會失敗
    function testFailDec() public {
        // 這會因為下溢（underflow）而失敗
        counter.dec();
    }

    // 與 testFailDec 相同，但使用 vm.expectRevert 明確檢查
    function testDecUnderflow() public {
        vm.expectRevert(stdError.arithmeticError); // 預期算術錯誤
        counter.dec();
    }

    function testDec() public {
        counter.inc();
        counter.inc();
        counter.dec();
        assertEq(counter.count(), 1);
    }
}
```
