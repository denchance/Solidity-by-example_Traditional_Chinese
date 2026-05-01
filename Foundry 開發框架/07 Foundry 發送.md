---
title: Foundry 發送
version: 0.8.26
description: Foundry 發送（deal/hoax）功能範例
keywords: [foundry, send, deal, hoax, 測試, 發送]
cyfrinLink: https://www.cyfrin.io/glossary/foundry-send-solidity-code-example
---

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import "forge-std/Test.sol";

// deal 和 hoax 的範例
// deal(address, uint) - 設定地址的 ETH 餘額
// deal(address, address, uint256) - 設定 ERC20 代幣餘額（適用於大多數代幣）
// hoax(address, uint) - deal + prank（設定餘額並模擬該地址為呼叫者）

contract ERC20 {
    uint256 public totalSupply;
    mapping(address => uint256) public balanceOf;
}

contract SendTest is Test {
    ERC20 token = new ERC20();

    function testSendEth() public {
        // 設定 ETH 餘額
        deal(address(1), 100);
        assertEq(address(1).balance, 100);

        // 設定 ERC20 代幣餘額
        deal(address(token), address(1), 10);
        assertEq(token.balanceOf(address(1)), 10);
    }
}
```
