---
title: Foundry vm.store
version: 0.8.26
description: 學習如何在 Foundry 測試中使用 vm.store 直接寫入儲存槽位
keywords: [foundry, vm.store, storage, cheatcode, testing, 測試, 儲存]
---

使用 `vm.store` 在測試期間直接寫入合約的儲存槽位（storage slot）。

適用於：

- 在不呼叫合約函數的情況下設定測試場景
- 繞過存取控制來測試特定狀態
- 測試正常情況下難以到達的邊緣情況

對於映射（mapping），計算槽位：`keccak256(abi.encode(key, mappingSlot))`。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import {Test, console2} from "forge-std/Test.sol";

// 保險庫合約：包含 owner、password 和 balances 映射
contract Vault {
    // Slot 0：擁有者地址
    address public owner;
    // Slot 1：密碼
    uint256 public password;
    // Slot 2：使用者餘額映射
    mapping(address => uint256) public balances;

    constructor(uint256 _password) {
        owner = msg.sender;
        password = _password;
    }

    function withdraw() external {
        require(msg.sender == owner, "not owner");
        uint256 bal = balances[msg.sender];
        balances[msg.sender] = 0;
        payable(msg.sender).transfer(bal);
    }
}

// vm.store 測試：直接操作合約的儲存槽位
contract StoreTest is Test {
    Vault vault;

    function setUp() public {
        vault = new Vault(12345);
    }

    // vm.store(address account, bytes32 slot, bytes32 value)
    // - account：合約地址
    // - slot：要寫入的儲存槽位
    // - value：要寫入的值

    function test_store_simple_slot() public {
        // Slot 0 儲存 owner 地址
        // 將 owner 改為 address(1)
        vm.store(address(vault), bytes32(uint256(0)), bytes32(uint256(uint160(address(1)))));
        assertEq(vault.owner(), address(1));

        // Slot 1 儲存密碼
        // 將 password 改為 999
        vm.store(address(vault), bytes32(uint256(1)), bytes32(uint256(999)));
        assertEq(vault.password(), 999);
    }

    function test_store_mapping() public {
        // 對於映射，槽位計算方式為：
        // keccak256(abi.encode(key, mapping_slot))

        address user = address(0xBEEF);
        uint256 mappingSlot = 2; // balances 在 slot 2

        // 計算 balances[user] 的儲存槽位
        bytes32 slot = keccak256(abi.encode(user, mappingSlot));

        // 將使用者的餘額設為 100 ether
        vm.store(address(vault), slot, bytes32(uint256(100 ether)));

        assertEq(vault.balances(user), 100 ether);
    }
}
```
