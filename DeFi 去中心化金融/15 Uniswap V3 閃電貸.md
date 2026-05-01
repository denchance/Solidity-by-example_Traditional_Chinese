---
title: Uniswap V3 閃電貸
version: 0.8.26
description: Uniswap V3 閃電貸（Flash Loan）範例
keywords: [defi, uniswap, v3, flash, loan, amm, DeFi, 閃電貸]
cyfrinLink: https://www.cyfrin.io/glossary/uniswap-v3-flash-loan-solidity-code-example
---

### Uniswap V3 閃電貸範例

Uniswap V3 池子提供原生的閃電貸功能——可在單一交易中借出任意數量的代幣，只要在交易結束前歸還本金加上手續費即可。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// Uniswap V3 閃電貸合約：從 Uniswap V3 池子借入代幣，在回呼中執行自訂邏輯後歸還
contract UniswapV3Flash {
    // 閃電貸回呼資料結構：封裝借款金額和呼叫者地址
    struct FlashCallbackData {
        uint256 amount0;  // token0 借款數量
        uint256 amount1;  // token1 借款數量
        address caller;    // 原始呼叫者（手續費由此地址支付）
    }

    // 不可變變數：池子與代幣合約實例
    IUniswapV3Pool private immutable pool;
    IERC20 private immutable token0;
    IERC20 private immutable token1;

    // @param _pool Uniswap V3 池子地址
    constructor(address _pool) {
        pool = IUniswapV3Pool(_pool);
        token0 = IERC20(pool.token0());
        token1 = IERC20(pool.token1());
    }

    // 發起閃電貸
    // @param amount0 要借入的 token0 數量
    // @param amount1 要借入的 token1 數量
    function flash(uint256 amount0, uint256 amount1) external {
        // 封裝回呼資料，包含 caller 資訊以便支付手續費
        bytes memory data = abi.encode(
            FlashCallbackData({
                amount0: amount0,
                amount1: amount1,
                caller: msg.sender
            })
        );
        // 呼叫池子的 flash 函式，池子會將代幣轉入本合約並回呼 uniswapV3FlashCallback
        IUniswapV3Pool(pool).flash(address(this), amount0, amount1, data);
    }

    // Uniswap V3 的回呼函式：池子轉入代幣後呼叫
    // @param fee0 token0 的借款手續費（池子手續費 × 借款金額）
    // @param fee1 token1 的借款手續費
    // @param data 從 flash 傳入的編碼資料
    function uniswapV3FlashCallback(
        uint256 fee0,
        uint256 fee1,
        bytes calldata data
    ) external {
        // 安全性檢查：僅允許已知的池子合約呼叫
        require(msg.sender == address(pool), "not authorized");

        FlashCallbackData memory decoded = abi.decode(data, (FlashCallbackData));

        // ----- 在此處撰寫自訂邏輯 -----
        // 例如：套利、清算、抵押品互換等

        // 從呼叫者處收取手續費
        if (fee0 > 0) {
            token0.transferFrom(decoded.caller, address(this), fee0);
        }
        if (fee1 > 0) {
            token1.transferFrom(decoded.caller, address(this), fee1);
        }

        // 歸還借款：本金 + 手續費
        if (fee0 > 0) {
            token0.transfer(address(pool), decoded.amount0 + fee0);
        }
        if (fee1 > 0) {
            token1.transfer(address(pool), decoded.amount1 + fee1);
        }
    }
}

// Uniswap V3 池子介面
interface IUniswapV3Pool {
    function token0() external view returns (address);
    function token1() external view returns (address);
    function flash(
        address recipient,
        uint256 amount0,
        uint256 amount1,
        bytes calldata data
    ) external;
}

// ERC20 代幣標準介面
interface IERC20 {
    function totalSupply() external view returns (uint256);
    function balanceOf(address account) external view returns (uint256);
    function transfer(address recipient, uint256 amount)
        external
        returns (bool);
    function transferFrom(address sender, address recipient, uint256 amount)
        external
        returns (bool);
    function allowance(address owner, address spender)
        external
        view
        returns (uint256);
    function approve(address spender, uint256 amount) external returns (bool);
}
```

### Foundry 測試

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import {Test, console2} from "forge-std/Test.sol";
import "../../../src/defi/uniswap-v3-flash/UniswapV3Flash.sol";

// Uniswap V3 閃電貸測試合約
contract UniswapV3FlashTest is Test {
    // 主網代幣與池子地址
    address constant DAI = 0x6B175474E89094C44Da98b954EedeAC495271d0F;
    address constant WETH = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2;
    // DAI / WETH 池子（0.3% 手續費）
    address constant POOL = 0xC2e9F25Be6257c210d7Adf0D4Cd6E3E881ba25f8;
    uint24 constant POOL_FEE = 3000;

    IERC20 private constant weth = IERC20(WETH);
    IERC20 private constant dai = IERC20(DAI);
    UniswapV3Flash private uni;
    address constant user = address(11);

    function setUp() public {
        uni = new UniswapV3Flash(POOL);

        // 分配 DAI 給使用者並授權 uni 合約扣除手續費
        deal(DAI, user, 1e6 * 1e18);
        vm.prank(user);
        dai.approve(address(uni), type(uint256).max);
    }

    // 測試閃電貸：借入 DAI，支付手續費後歸還
    function test_flash() public {
        uint256 dai_before = dai.balanceOf(user);
        // 以使用者身份發起閃電貸
        vm.prank(user);
        uni.flash(1e6 * 1e18, 0);
        uint256 dai_after = dai.balanceOf(user);

        // 計算手續費：借款前後的餘額差即為手續費
        uint256 fee = dai_before - dai_after;
        console2.log("DAI fee", fee);
    }
}
```

### 相關連結

<a href="https://docs.uniswap.org/protocol/guides/flash-integrations/inheritance-constructors" target="__blank">Uniswap V3 閃電貸</a>

<a href="https://github.com/foundry-rs/foundry" target="__blank">Foundry</a>

<a href="https://github.com/t4sk/defi-notes" target="__blank">Uniswap V3 Foundry 範例</a>
