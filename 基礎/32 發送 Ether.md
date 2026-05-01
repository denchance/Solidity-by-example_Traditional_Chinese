---
title: 發送 Ether（transfer、send、call）
version: 0.8.26
description: Solidity 中發送 Ether 的範例
keywords: [發送, ether, eth, transfer, send, call, fallback, receive, payable, 函數]
cyfrinLink: https://www.cyfrin.io/glossary/sending-ether-transfer-send-call-solidity-code-example
---

### 如何發送 Ether？

你可以透過以下三種方式向其他合約發送 Ether：

- `transfer`（2300 gas，失敗時拋出錯誤）
- `send`（2300 gas，回傳 bool 表示成功或失敗）
- `call`（轉發所有 gas 或自訂 gas 數量，回傳 bool）

### 如何接收 Ether？

一個合約要能接收 Ether，必須至少具備以下其中一個函數：

- `receive() external payable`
- `fallback() external payable`

當 `msg.data` 為空時會呼叫 `receive()`，否則呼叫 `fallback()`。

### 應該使用哪種方法？

自 2019 年 12 月以後，推薦使用 `call` 搭配重入防護（re-entrancy guard）。

防止重入攻擊的方法：
- 在呼叫其他合約之前完成所有狀態變更
- 使用重入防護修飾器（modifier）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 接收 Ether 的合約：展示 receive 和 fallback 的觸發規則
contract ReceiveEther {
    /*
    哪個函數會被呼叫？fallback() 還是 receive()？

           send Ether（發送 Ether）
               |
         msg.data 是否為空？
              / \
            是   否
            /     \
    receive() 存在？  fallback()（回退函數）
         /   \
        是    否
        /      \
    receive()   fallback()
    */

    // receive 函數：當 msg.data 為空時被呼叫
    receive() external payable {}

    // fallback 函數：當 msg.data 不為空時被呼叫
    fallback() external payable {}

    function getBalance() public view returns (uint256) {
        return address(this).balance;
    }
}

// 發送 Ether 的合約：展示三種發送方式
contract SendEther {
    // 方式一：transfer（不再推薦）
    function sendViaTransfer(address payable _to) public payable {
        // transfer 固定轉發 2300 gas，失敗時拋出錯誤
        _to.transfer(msg.value);
    }

    // 方式二：send（不再推薦）
    function sendViaSend(address payable _to) public payable {
        // send 回傳 bool 表示成功或失敗
        bool sent = _to.send(msg.value);
        require(sent, "Failed to send Ether");
    }

    // 方式三：call（目前推薦的方法）
    function sendViaCall(address payable _to) public payable {
        // call 回傳 bool 表示成功或失敗
        // 這是目前推薦使用的發送 Ether 方法
        (bool sent, bytes memory data) = _to.call{value: msg.value}("");
        require(sent, "Failed to send Ether");
    }
}
```
