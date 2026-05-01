---
title: Foundry 標籤
version: 0.8.26
description: Foundry 標籤（Label）功能範例
keywords: [foundry, label, 測試, 標籤]
cyfrinLink: https://www.cyfrin.io/glossary/foundry-label-solidity-code-example
---

使用 `vm.label` 為合約加上標籤，便於在堆疊追蹤中識別。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import "forge-std/Test.sol";

// 主網 WETH 合約地址
address constant WETH = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2;

interface IERC20 {
    function balanceOf(address) external view returns (uint256);
}

// Foundry 標籤測試：使用 vm.label 為地址設定可讀名稱
contract LabelTest is Test {
    IERC20 weth;

    function setUp() public {
        weth = IERC20(WETH);
        // 為地址加上 "WETH" 標籤，這將顯示在堆疊追蹤中
        vm.label(WETH, "WETH");
    }

    function test() public {
        // 使用 %e 格式化輸出科學記號數字
        console.log("%e", weth.balanceOf(address(this)));
    }
}
```
