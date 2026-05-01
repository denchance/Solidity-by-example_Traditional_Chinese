---
title: ABI 編碼
version: 0.8.26
description: Solidity 中 ABI 編碼（encode）的範例
keywords: [abi, encode, 編碼, bytes, encodeWithSelector, encodeWithSignature, encodeCall]
cyfrinLink: https://www.cyfrin.io/glossary/abi-encode-solidity-code-example
---

Solidity 提供了三種 ABI 編碼方式，各有不同的安全特性：

- `abi.encodeWithSignature` — 使用函數簽名字串編碼，**不檢查型別或拼字錯誤**
- `abi.encodeWithSelector` — 使用函數選擇器（selector）編碼，**不檢查型別**
- `abi.encodeCall` — 使用介面函數指標編碼，**會檢查型別和函數名稱**（最安全，推薦使用）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// ERC20 代幣標準介面
interface IERC20 {
    function transfer(address, uint256) external;
}

// 模擬的 Token 合約
contract Token {
    function transfer(address, uint256) external {}
}

// 展示三種 ABI 編碼方式
contract AbiEncode {
    // 使用編碼後的 calldata 對任意合約進行低階呼叫
    function test(address _contract, bytes calldata data) external {
        (bool ok,) = _contract.call(data);
        require(ok, "call failed");
    }

    // 方式一：encodeWithSignature — 使用函數簽名字串
    // 注意：簽名中的拼字錯誤（如少了「uint」）不會被檢查
    function encodeWithSignature(address to, uint256 amount)
        external
        pure
        returns (bytes memory)
    {
        // 簽名中的拼字錯誤不會被檢查 — "transfer(address, uint)" 是錯誤的
        return abi.encodeWithSignature("transfer(address,uint256)", to, amount);
    }

    // 方式二：encodeWithSelector — 使用函數選擇器
    // 注意：型別不會被檢查
    function encodeWithSelector(address to, uint256 amount)
        external
        pure
        returns (bytes memory)
    {
        // 型別不會被檢查 — 即使傳入錯誤型別也能編譯通過
        return abi.encodeWithSelector(IERC20.transfer.selector, to, amount);
    }

    // 方式三：encodeCall — 使用介面函數指標（推薦）
    // 型別和函數名稱都會在編譯時被檢查
    function encodeCall(address to, uint256 amount)
        external
        pure
        returns (bytes memory)
    {
        // 拼字錯誤和型別錯誤都會導致編譯失敗，最安全
        return abi.encodeCall(IERC20.transfer, (to, amount));
    }
}
```
