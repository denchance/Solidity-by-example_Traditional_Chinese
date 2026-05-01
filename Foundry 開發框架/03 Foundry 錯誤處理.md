---
title: Foundry 錯誤處理
version: 0.8.26
description: Foundry 錯誤處理範例
keywords: [foundry, error, 測試, 錯誤]
cyfrinLink: https://www.cyfrin.io/glossary/foundry-error-solidity-code-example
---

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import "forge-std/Test.sol";

// 包含不同錯誤類型的合約
contract Error {
    error NotAuthorized(); // 自訂錯誤

    function throwError() external {
        require(false, "not authorized");
    }

    function throwCustomError() external {
        revert NotAuthorized(); // 觸發自訂錯誤
    }
}

// Foundry 錯誤測試：驗證 revert 和自訂錯誤
contract ErrorTest is Test {
    Error public err;

    function setUp() public {
        err = new Error();
    }

    // 以 testFail 開頭的測試名稱——預期會失敗（revert）
    function testFail() public {
        err.throwError();
    }

    // 使用 vm.expectRevert 檢查任何 revert
    function testRevert() public {
        vm.expectRevert();
        err.throwError();
    }

    // 檢查特定的 revert 訊息
    function testRequireMessage() public {
        vm.expectRevert(bytes("not authorized"));
        err.throwError();
    }

    // 檢查自訂錯誤（透過選擇器）
    function testCustomError() public {
        vm.expectRevert(Error.NotAuthorized.selector);
        err.throwCustomError();
    }

    // 為斷言加上標籤以便於除錯
    function testErrorLabel() public {
        assertEq(uint256(1), uint256(1), "test 1");
        assertEq(uint256(1), uint256(1), "test 2");
        assertEq(uint256(1), uint256(1), "test 3");
    }
}
```
