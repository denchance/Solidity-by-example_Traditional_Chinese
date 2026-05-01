---
title: Foundry 模擬呼叫
version: 0.8.26
description: Foundry 模擬呼叫（Mock Call）功能範例
keywords: [foundry, mock, call, 測試, 模擬]
cyfrinLink: https://www.cyfrin.io/glossary/foundry-mock-call-solidity-code-example
---

使用 `mockCall` 為函數呼叫設定回傳值。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import "forge-std/Test.sol";

// 目標合約：f() 內部呼叫 g() 回傳值
contract Target {
    function f(uint256 x, uint256 y) external view returns (uint256) {
        return g();
    }

    function g() internal view returns (uint256) {
        return 1;
    }
}

// Foundry 模擬呼叫測試：使用 vm.mockCall 攔截函數呼叫並回傳自訂值
contract MockCallTest is Test {
    Target target;

    function setUp() public {
        target = new Target();
    }

    function test() public {
        uint256 x = 1;
        uint256 y = 1;
        // vm.mockCall 攔截對 Target.f(x, y) 的呼叫，回傳 99 而非實際執行
        vm.mockCall(
            address(target),
            abi.encodeCall(Target.f, (x, y)),
            abi.encode(uint256(99))
        );

        // 回傳 99（而不是 1）
        uint256 res = target.f(x, y);
        console.log("res", res);
    }
}
```
