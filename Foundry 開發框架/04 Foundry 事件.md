---
title: Foundry 事件
version: 0.8.26
description: Foundry 事件（Event）測試範例
keywords: [foundry, event, 測試, 事件]
cyfrinLink: https://www.cyfrin.io/glossary/foundry-event-solidity-code-example
---

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import "forge-std/Test.sol";

// 發送事件的合約
contract Event {
    event Transfer(address indexed from, address indexed to, uint256 amount);

    function transfer(address from, address to, uint256 amount) external {
        emit Transfer(from, to, amount);
    }

    // 批次轉帳：發送多個事件
    function transferMany(
        address from,
        address[] calldata to,
        uint256[] calldata amounts
    ) external {
        for (uint256 i = 0; i < to.length; i++) {
            emit Transfer(from, to[i], amounts[i]);
        }
    }
}

// Foundry 事件測試：使用 vm.expectEmit 驗證事件
contract EventTest is Test {
    Event public e;

    // 宣告相同的事件以便在測試中觸發
    event Transfer(address indexed from, address indexed to, uint256 amount);

    function setUp() public {
        e = new Event();
    }

    function testEmitTransferEvent() public {
        // vm.expectEmit 參數：
        //   checkTopic1: 是否檢查第一個索引參數
        //   checkTopic2: 是否檢查第二個索引參數
        //   checkTopic3: 是否檢查第三個索引參數
        //   checkData:   是否檢查非索引資料

        // 1. 告訴 Foundry 要檢查哪些資料
        // 檢查索引 1、索引 2 和資料
        vm.expectEmit(true, true, false, true);
        // 2. 觸發預期的事件
        emit Transfer(address(this), address(123), 456);
        // 3. 呼叫應該發送事件的函數
        e.transfer(address(this), address(123), 456);

        // 只檢查索引 1
        vm.expectEmit(true, false, false, false);
        emit Transfer(address(this), address(123), 456);
        // 注意：索引 2 和資料（amount）不匹配，但測試仍然通過
        e.transfer(address(this), address(111), 222);
    }

    function testEmitManyTransferEvent() public {
        address[] memory to = new address[](2);
        to[0] = address(111);
        to[1] = address(222);

        uint256[] memory amounts = new uint256[](2);
        amounts[0] = 1;
        amounts[1] = 2;

        for (uint256 i = 0; i < to.length; i++) {
            // 1. 告訴 Foundry 要檢查哪些資料
            vm.expectEmit(true, true, false, true);
            // 2. 觸發預期的事件
            emit Transfer(address(this), to[i], amounts[i]);
        }

        // 3. 呼叫應該發送多個事件的函數
        e.transferMany(address(this), to, amounts);
    }
}
```
