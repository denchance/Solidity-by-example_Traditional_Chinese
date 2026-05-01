---
title: Uniswap V2 閃電兌換
version: 0.8.26
description: Uniswap V2 閃電兌換（Flash Swap）範例
keywords: [defi, uniswap, v2, flash, swap, amm, DeFi, 閃電兌換]
cyfrinLink: https://www.cyfrin.io/glossary/uniswap-v2-flash-swap-solidity-code-example
---

### Uniswap V2 閃電兌換範例

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// Uniswap V2 閃電兌換回呼介面 — IUniswapV2Callee
// 任何希望接收閃電兌換的合約都必須實作此介面
interface IUniswapV2Callee {
    function uniswapV2Call(
        address sender,
        uint256 amount0,
        uint256 amount1,
        bytes calldata data
    ) external;
}

// Uniswap V2 閃電兌換合約：先向池子借出代幣，在回呼中執行套利等操作，最後歸還
contract UniswapV2FlashSwap is IUniswapV2Callee {
    // Uniswap V2 工廠合約地址（所有 Uniswap V2 交易對均由此工廠建立）
    address private constant UNISWAP_V2_FACTORY =
        0x5C69bEe701ef814a2B6a3EDD4B1652CB9cc5aA6f;

    // DAI 與 WETH 代幣地址（以太坊主網）
    address private constant DAI = 0x6B175474E89094C44Da98b954EedeAC495271d0F;
    address private constant WETH = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2;

    // Uniswap V2 工廠介面實例
    IUniswapV2Factory private constant factory =
        IUniswapV2Factory(UNISWAP_V2_FACTORY);

    // WETH 代幣介面實例
    IERC20 private constant weth = IERC20(WETH);

    // DAI/WETH 交易對合約（不可變變數，在建構子中初始化）
    IUniswapV2Pair private immutable pair;

    // 需要歸還的代幣數量（此範例用於儲存應還金額）
    uint256 public amountToRepay;

    constructor() {
        // 透過工廠合約取得 DAI/WETH 交易對地址
        pair = IUniswapV2Pair(factory.getPair(DAI, WETH));
    }

    // 發起閃電兌換：借入指定數量的 WETH
    // @param wethAmount 要借入的 WETH 數量
    function flashSwap(uint256 wethAmount) external {
        // 編碼資料傳遞給回呼函式（包含借入的代幣地址和呼叫者地址）
        bytes memory data = abi.encode(WETH, msg.sender);

        // amount0Out 為 DAI 輸出（設為 0），amount1Out 為 WETH 輸出
        // 觸發 pair.swap 向本合約發送 WETH，之後會回呼 uniswapV2Call
        pair.swap(0, wethAmount, address(this), data);
    }

    // 此函式由 DAI/WETH 交易對合約在 swap 過程中回呼
    // @param sender 發起 swap 的地址
    // @param amount0 借出的 token0（DAI）數量
    // @param amount1 借出的 token1（WETH）數量
    // @param data 從 flashSwap 傳入的編碼資料
    function uniswapV2Call(
        address sender,
        uint256 amount0,
        uint256 amount1,
        bytes calldata data
    ) external {
        // 安全性檢查：僅允許已知的交易對合約呼叫此函式
        require(msg.sender == address(pair), "not pair");
        require(sender == address(this), "not sender");

        // 解碼從 flashSwap 傳入的資料
        (address tokenBorrow, address caller) =
            abi.decode(data, (address, address));

        // 在此處可以撰寫自訂邏輯，例如套利操作
        require(tokenBorrow == WETH, "token borrow != WETH");

        // 計算閃電兌換手續費：約 0.3%（fee = amount * 3 / 997 + 1，向上取整）
        uint256 fee = (amount1 * 3) / 997 + 1;
        amountToRepay = amount1 + fee;

        // 從呼叫者處收取手續費（呼叫者需先授權足夠的 WETH 給本合約）
        weth.transferFrom(caller, address(this), fee);

        // 歸還借款本金 + 手續費給交易對合約
        weth.transfer(address(pair), amountToRepay);
    }
}

// Uniswap V2 交易對介面
interface IUniswapV2Pair {
    function swap(
        uint256 amount0Out,
        uint256 amount1Out,
        address to,
        bytes calldata data
    ) external;
}

// Uniswap V2 工廠介面
interface IUniswapV2Factory {
    function getPair(address tokenA, address tokenB)
        external
        view
        returns (address pair);
}

// ERC20 代幣標準介面
interface IERC20 {
    function totalSupply() external view returns (uint256);
    function balanceOf(address account) external view returns (uint256);
    function transfer(address recipient, uint256 amount)
        external
        returns (bool);
    function allowance(address owner, address spender)
        external
        view
        returns (uint256);
    function approve(address spender, uint256 amount) external returns (bool);
    function transferFrom(address sender, address recipient, uint256 amount)
        external
        returns (bool);
}

// WETH（包裝 Ether）介面：繼承 IERC20，額外提供 deposit/withdraw
interface IWETH is IERC20 {
    function deposit() external payable;
    function withdraw(uint256 amount) external;
}
```

### Foundry 測試

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import {Test} from "forge-std/Test.sol";
import "../../../src/defi/uniswap-v2-flash-swap/UniswapV2FlashSwap.sol";

// 主網代幣地址常數
address constant WETH = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2;
address constant DAI = 0x6B175474E89094C44Da98b954EedeAC495271d0F;
address constant USDC = 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48;

// Uniswap V2 閃電兌換測試合約
contract UniswapV2FlashSwapTest is Test {
    IWETH private weth = IWETH(WETH);

    UniswapV2FlashSwap private uni = new UniswapV2FlashSwap();

    function setUp() public {}

    // 測試閃電兌換流程：存入 WETH、授權手續費、發起閃電兌換並驗證歸還金額
    function testFlashSwap() public {
        // 將 ETH 包裝成 WETH
        weth.deposit{value: 1e18}();
        // 授權 uni 合約扣除手續費
        weth.approve(address(uni), 1e18);

        // 借入 10 WETH
        uint256 amountToBorrow = 10 * 1e18;
        uni.flashSwap(amountToBorrow);

        // 驗證歸還金額大於借款金額（包含手續費）
        assertGt(uni.amountToRepay(), amountToBorrow);
    }
}
```

### 相關連結

<a href="https://github.com/foundry-rs/foundry" target="__blank">Foundry</a>

<a href="https://github.com/t4sk/defi-notes" target="__blank">Uniswap V3 Foundry 範例</a>
