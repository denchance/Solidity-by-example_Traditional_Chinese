---
title: Fallback 回退函數
version: 0.8.26
description: Solidity 中 fallback 函數的範例
keywords: [fallback, 函數, receive, ether, 回退]
cyfrinLink: https://www.cyfrin.io/glossary/fallback-solidity-code-example
---

`fallback` 是一個特殊的函數，會在以下情況被觸發：

1. 有人呼叫了一個合約上不存在的函數
2. Ether 被直接發送到合約

`fallback` 必須宣告為 `external`。

透過 `transfer` 或 `send` 發送 Ether 時，`fallback` 最多只能獲得 2300 gas；而透過 `call` 發送時則可以轉發所有 gas。

`receive` 是 `fallback` 的變體，當 `msg.data` 為空時會優先被觸發。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 定義一個合約，展示 fallback 和 receive 的觸發行為
contract Fallback {
    event Log(string func, uint256 gas);

    // fallback 函數必須宣告為 external
    // 當呼叫不存在的函數時，或 msg.data 不為空時觸發
    fallback() external payable {
        // send / transfer 僅轉發 2300 gas 給此 fallback 函數
        // call 則會轉發所有 gas
        emit Log("fallback", gasleft());
    }

    // receive 是 fallback 的變體，當 msg.data 為空時觸發
    receive() external payable {
        emit Log("receive", gasleft());
    }

    // 輔助函數：檢查合約的 Ether 餘額
    function getBalance() public view returns (uint256) {
        return address(this).balance;
    }
}

// 定義一個合約，展示如何觸發目標合約的 fallback 函數
contract SendToFallback {
    // 使用 transfer 發送 Ether（僅轉發 2300 gas）
    function transferToFallback(address payable _to) public payable {
        _to.transfer(msg.value);
    }

    // 使用 call 發送 Ether（轉發所有 gas）
    function callFallback(address payable _to) public payable {
        (bool sent,) = _to.call{value: msg.value}("");
        require(sent, "Failed to send Ether");
    }
}
```
