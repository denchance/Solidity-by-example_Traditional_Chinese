---
title: Foundry 時間操縱
version: 0.8.26
description: Foundry 時間操縱（warp/skip/roll/rewind）功能範例
keywords: [foundry, time, warp, skip, roll, unwind, 測試, 時間]
cyfrinLink: https://www.cyfrin.io/glossary/foundry-time-solidity-code-example
---

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import "forge-std/Test.sol";

// Foundry 時間操縱測試
// vm.warp - 設定 block.timestamp 到未來時間戳
// vm.roll - 設定 block.number
// skip - 增加目前時間戳
// rewind - 減少目前時間戳
contract TimeTest is Test {
    function test() public {
        console.log("timestamp", block.timestamp);
        console.log("block number", block.number);

        console.log("warp");
        vm.warp(block.timestamp + 10);
        console.log("timestamp", block.timestamp);

        console.log("skip");
        skip(10); // 時間戳前進 10 秒
        console.log("timestamp", block.timestamp);

        console.log("roll");
        vm.roll(10); // 區塊號碼設為 10
        console.log("block number", block.number);

        console.log("rewind");
        rewind(10); // 時間戳倒退 10 秒
        console.log("timestamp", block.timestamp);
    }
}
```
