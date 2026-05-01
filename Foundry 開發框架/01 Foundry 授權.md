---
title: Foundry 授權
version: 0.8.26
description: Foundry 授權（Authorization）範例
keywords: [foundry, auth, authorization, prank, 測試, 授權]
cyfrinLink: https://www.cyfrin.io/glossary/foundry-authorization-solidity-code-example
---

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import {Test, console2, stdError} from "forge-std/Test.sol";

// 簡單的授權合約：只有 owner 可以更改 owner
contract Auth {
    address public owner;

    constructor() {
        owner = msg.sender;
    }

    function setOwner(address _owner) external {
        require(msg.sender == owner, "not authorized");
        owner = _owner;
    }
}

// Foundry 測試：使用 vm.prank 和 vm.startPrank 模擬不同呼叫者
contract AuthTest is Test {
    Auth private auth;

    function setUp() public {
        // owner = 此測試合約
        auth = new Auth();
    }

    function testSetOwner() public {
        auth.setOwner(address(1));
        assertEq(auth.owner(), address(1));
    }

    function testFailNotOwner() public {
        // 接下來的呼叫將由 address(1) 發起
        vm.prank(address(1));
        auth.setOwner(address(1));

        // vm.startPrank：從此處開始所有呼叫都由 address(1) 發起
        vm.startPrank(address(1));
        auth.setOwner(address(1));
        auth.setOwner(address(1));
        auth.setOwner(address(1));
        vm.stopPrank(); // 停止模擬
    }
}
```
