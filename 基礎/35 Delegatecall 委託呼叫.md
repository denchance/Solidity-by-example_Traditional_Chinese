---
title: Delegatecall 委託呼叫
version: 0.8.26
description: Solidity 中 delegatecall 低階函數的範例
keywords: [delegatecall, 委託, 低階, 代理, 可升級]
cyfrinLink: https://www.cyfrin.io/glossary/delegatecall-solidity-code-example
---

`delegatecall` 是一個類似於 `call` 的低階函數，但有一個關鍵差異：

當合約 A 對合約 B 執行 `delegatecall` 時，執行的雖然是 **B 的程式碼**，但使用的是 **A 的儲存空間（storage）、`msg.sender` 和 `msg.value`**。

這意味著被呼叫的程式碼會如同在呼叫合約的上下文中執行一樣。`delegatecall` 是代理模式（proxy pattern）和可升級合約（upgradeable contract）的基礎機制。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 注意：請先部署合約 B
// 目標合約 B：包含要被 delegatecall 呼叫的邏輯
contract B {
    // 注意：storage 佈局必須與合約 A 相同
    uint256 public num;
    address public sender;
    uint256 public value;

    function setVars(uint256 _num) public payable {
        num = _num;
        sender = msg.sender;
        value = msg.value;
    }
}

// 呼叫合約 A：透過 delegatecall 或 call 呼叫合約 B
contract A {
    // storage 變數宣告順序必須與合約 B 一致
    uint256 public num;
    address public sender;
    uint256 public value;

    event DelegateResponse(bool success, bytes data);
    event CallResponse(bool success, bytes data);

    // 使用 delegatecall 呼叫合約 B 的 setVars 函數
    function setVarsDelegateCall(address _contract, uint256 _num)
        public
        payable
    {
        // 合約 B 的程式碼在合約 A 的上下文中執行
        // → 修改的是 A 的 storage，B 的 storage 不受影響
        (bool success, bytes memory data) = _contract.delegatecall(
            abi.encodeWithSignature("setVars(uint256)", _num)
        );

        emit DelegateResponse(success, data);
    }

    // 使用 call 呼叫合約 B 的 setVars 函數（作為對比）
    function setVarsCall(address _contract, uint256 _num) public payable {
        // 合約 B 的程式碼在合約 B 自己的上下文中執行
        // → 修改的是 B 的 storage，A 的 storage 不受影響
        (bool success, bytes memory data) = _contract.call{value: msg.value}(
            abi.encodeWithSignature("setVars(uint256)", _num)
        );

        emit CallResponse(success, data);
    }
}
```
