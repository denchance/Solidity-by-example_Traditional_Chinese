---
title: Ether 錢包
version: 0.8.26
description: Solidity 中基本錢包（wallet）的簡易範例
keywords: [app, 應用, ether, eth, 錢包, wallet]
cyfrinLink: https://www.cyfrin.io/glossary/ether-wallet-solidity-code-example
---

一個基本的 Ether 錢包範例，具有以下功能：

- 任何人都可以發送 ETH 到此錢包
- 只有錢包擁有者（owner）可以提領 ETH

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 基本 Ether 錢包合約
contract EtherWallet {
    // 錢包擁有者位址（設為 payable 以便接收提款）
    address payable public owner;

    constructor() {
        owner = payable(msg.sender);
    }

    // receive 函數：允許合約接收純 ETH 轉帳
    receive() external payable {}

    // 提款函數：僅擁有者可提領指定數量的 ETH
    function withdraw(uint256 _amount) external {
        require(msg.sender == owner, "caller is not owner");
        payable(msg.sender).transfer(_amount);
    }

    // 查詢合約目前的 ETH 餘額
    function getBalance() external view returns (uint256) {
        return address(this).balance;
    }
}
```
