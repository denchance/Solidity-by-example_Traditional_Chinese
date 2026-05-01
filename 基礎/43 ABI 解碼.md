---
title: ABI 解碼
version: 0.8.26
description: Solidity 中 ABI 解碼（decode）bytes 資料的範例
keywords: [abi, decode, 解碼, bytes, encode]
cyfrinLink: https://www.cyfrin.io/glossary/abi-decode-solidity-code-example
---

`abi.encode` 將資料編碼為 `bytes`（位元組陣列）。

`abi.decode` 將 `bytes` 解碼回原始資料型別。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

contract AbiDecode {
    // 自訂結構：包含字串和固定大小陣列
    struct MyStruct {
        string name;
        uint256[2] nums;
    }

    // 將多種型別的資料編碼為 bytes
    function encode(
        uint256 x,
        address addr,
        uint256[] calldata arr,
        MyStruct calldata myStruct
    ) external pure returns (bytes memory) {
        return abi.encode(x, addr, arr, myStruct);
    }

    // 將 bytes 解碼回原始資料型別
    function decode(bytes calldata data)
        external
        pure
        returns (
            uint256 x,
            address addr,
            uint256[] memory arr,
            MyStruct memory myStruct
        )
    {
        // 解碼時需要提供目標型別的 tuple，順序必須與編碼時一致
        // (uint256 x, address addr, uint256[] memory arr, MyStruct myStruct) = ...
        (x, addr, arr, myStruct) =
            abi.decode(data, (uint256, address, uint256[], MyStruct));
    }
}
```
