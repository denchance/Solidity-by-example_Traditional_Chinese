---
title: Foundry 簽名
version: 0.8.26
description: Foundry 簽名（Sign）功能範例
keywords: [foundry, sign, signature, ecrecover, 測試, 簽名]
cyfrinLink: https://www.cyfrin.io/glossary/foundry-sign-solidity-code-example
---

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import "forge-std/Test.sol";

// Foundry 簽名測試：使用 vm.sign 和 ecrecover 驗證簽名
contract SignTest is Test {
    // 私鑰 = 123
    // 公鑰 = vm.addr(私鑰)
    // 訊息 = "secret message"
    // 訊息雜湊 = keccak256(訊息)
    // vm.sign(私鑰, 訊息雜湊)
    function testSignature() public {
        uint256 privateKey = 123;
        // 計算對應私鑰的地址
        address alice = vm.addr(privateKey);

        // 測試有效簽名
        bytes32 messageHash = keccak256("Signed by Alice");

        // vm.sign 使用私鑰對訊息雜湊進行簽名
        (uint8 v, bytes32 r, bytes32 s) = vm.sign(privateKey, messageHash);
        // ecrecover 從簽名中復原簽署者地址
        address signer = ecrecover(messageHash, v, r, s);

        assertEq(signer, alice); // 簽署者應等於 Alice

        // 測試無效訊息：嘗試使用有效簽名驗證不同的訊息
        bytes32 invalidHash = keccak256("Not signed by Alice");
        signer = ecrecover(invalidHash, v, r, s);

        assertTrue(signer != alice); // 簽署者不應等於 Alice
    }
}
```
