---
title: Payable 可支付
version: 0.8.26
description: Solidity 中使用 payable 關鍵字的範例
keywords: [payable, 函數, ether, 位址, 收款]
cyfrinLink: https://www.cyfrin.io/glossary/payable-solidity-code-example
---

宣告為 `payable` 的函數和位址（address）可以接收 `ether` 到合約中。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 定義一個合約，展示 payable 關鍵字的各種用法
contract Payable {
    // payable 位址可以透過 transfer 或 send 發送 Ether
    address payable public owner;

    // payable 建構子（constructor）可以在部署時接收 Ether
    constructor() payable {
        owner = payable(msg.sender); // 將部署者設為合約擁有者
    }

    // 向此合約存入 Ether 的函數
    // 呼叫此函數時需附帶 Ether
    // 合約餘額會自動更新
    function deposit() public payable {}

    // 呼叫此函數時附帶 Ether 會拋出錯誤
    // 因為此函數沒有宣告為 payable
    function notPayable() public {}

    // 從合約中提取所有 Ether 的函數
    function withdraw() public {
        // 取得此合約中儲存的 Ether 數量
        uint256 amount = address(this).balance;

        // 將所有 Ether 發送給擁有者
        (bool success,) = owner.call{value: amount}("");
        require(success, "Failed to send Ether");
    }

    // 從合約轉移指定數量的 Ether 到指定位址
    function transfer(address payable _to, uint256 _amount) public {
        // 注意 "_to" 被宣告為 payable
        (bool success,) = _to.call{value: _amount}("");
        require(success, "Failed to send Ether");
    }
}
```
