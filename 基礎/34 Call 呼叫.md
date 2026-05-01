---
title: Call 呼叫
version: 0.8.26
description: Solidity 中 call 低階函數的範例
keywords: [call, 低階, 互動, 合約, ether, abi]
cyfrinLink: https://www.cyfrin.io/glossary/call-solidity-code-example
---

`call` 是一個用於與其他合約互動的低階函數。當你只是透過呼叫 `fallback` 函數來發送 Ether 時，這是推薦的方法。

然而，不建議將 `call` 用於一般函數呼叫，原因如下：

1. **還原（revert）不會傳播** — 被呼叫合約中的異常不會冒泡（bubble up）到呼叫者
2. **型別安全被繞過** — 沒有對參數型別的編譯期檢查
3. **函數存在性不被驗證** — 編譯器不會確認目標函數是否確實存在於被呼叫的合約上

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 接收端合約：包含一個公開函數和 fallback
contract Receiver {
    event Received(address caller, uint256 amount, string message);

    // 當有人呼叫不存在的函數時，會觸發 fallback
    fallback() external payable {
        emit Received(msg.sender, msg.value, "Fallback was called");
    }

    // 一個普通的公開 payable 函數
    function foo(string memory _message, uint256 _x)
        public
        payable
        returns (uint256)
    {
        emit Received(msg.sender, msg.value, _message);

        return _x + 1;
    }
}

// 呼叫端合約：展示如何使用 call 進行低階呼叫
contract Caller {
    event Response(bool success, bytes data);

    // 假設 Caller 沒有 Receiver 合約的原始碼
    // 但我們知道 Receiver 合約的位址和要呼叫的函數簽名
    function testCallFoo(address payable _addr) public payable {
        // 你可以發送 Ether 並指定自訂的 gas 數量
        // 使用 abi.encodeWithSignature 編碼函數呼叫資料
        (bool success, bytes memory data) = _addr.call{
            value: msg.value,
            gas: 5000
        }(abi.encodeWithSignature("foo(string,uint256)", "call foo", 123));

        emit Response(success, data);
    }

    // 呼叫一個不存在的函數會觸發目標合約的 fallback 函數
    function testCallDoesNotExist(address payable _addr) public payable {
        (bool success, bytes memory data) = _addr.call{value: msg.value}(
            abi.encodeWithSignature("doesNotExist()")
        );

        emit Response(success, data);
    }
}
```
