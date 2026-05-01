---
title: Keccak256 雜湊
version: 0.8.26
description: Solidity 中使用 Keccak256 進行雜湊（hashing）的範例
keywords: [hash, 雜湊, keccak256, 加密, encode, encodePacked]
cyfrinLink: https://www.cyfrin.io/glossary/hashing-with-keccak256-solidity-code-example
---

`keccak256` 用於計算輸入資料的 Keccak-256 雜湊值（hash）。

常見使用情境：

- 從輸入值建立確定性（deterministic）的唯一 ID
- 提交-揭示（Commit-Reveal）方案
- 緊湊的加密簽名（對雜湊值簽名而非對較大的原始資料簽名）

Solidity 提供兩種資料編碼方式，可與 `keccak256` 搭配使用：

- **`abi.encode`**：
  - 將資料編碼為 `bytes`，會進行填充（padding）
  - 保留所有資料資訊
  - 處理動態型別時更安全
  - 因填充而產生較長的輸出
- **`abi.encodePacked`**：
  - 執行緊湊編碼（packed encoding）
  - 輸出比 `abi.encode` 更短
  - 更節省 Gas
  - 當輸入包含多個動態型別時，存在雜湊碰撞（hash collision）的風險

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 展示 keccak256 雜湊的基本用法
contract HashFunction {
    // 對多個參數進行緊湊編碼後取 keccak256 雜湊
    function hash(string memory _text, uint256 _num, address _addr)
        public
        pure
        returns (bytes32)
    {
        return keccak256(abi.encodePacked(_text, _num, _addr));
    }

    // 雜湊碰撞（hash collision）的範例
    // 當你傳入多個動態型別給 abi.encodePacked 時，可能發生碰撞
    // 在這種情況下應改用 abi.encode
    function collision(string memory _text, string memory _anotherText)
        public
        pure
        returns (bytes32)
    {
        // encodePacked(AAA, BBB) -> AAABBB
        // encodePacked(AA, ABBB) -> AAABBB
        // 兩者的編碼結果相同，會產生相同的雜湊！
        return keccak256(abi.encodePacked(_text, _anotherText));
    }
}

// 猜謎遊戲：使用 keccak256 隱藏答案
contract GuessTheMagicWord {
    // 預先儲存謎底的雜湊值（答案為 "Solidity"）
    bytes32 public answer =
        0x60298f78cc0b47170ba79c10aa3851d7648bd96f2f8e46a19dbc777c36fb0c00;

    // 玩家傳入猜測的字詞，比對雜湊值是否相符
    // 正確單字為 "Solidity"
    function guess(string memory _word) public view returns (bool) {
        return keccak256(abi.encodePacked(_word)) == answer;
    }
}
```
