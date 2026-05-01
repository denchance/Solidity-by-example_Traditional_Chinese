---
title: Uniswap V2 兌換
version: 0.8.26
description: Uniswap V2 代幣兌換範例
keywords: [defi, uniswap, v2, swap, amm, DeFi, 兌換]
cyfrinLink: https://www.cyfrin.io/glossary/uniswap-v2-swap-solidity-code-example
---

`swapExactTokensForTokens` 將所有輸入代幣賣出以換取另一種代幣。

`swapTokensForExactTokens` 買入呼叫者指定的精確數量代幣。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// Uniswap V2 兌換範例合約：展示單跳與多跳兌換，以及精確輸入與精確輸出模式
contract UniswapV2SwapExamples {
    // Uniswap V2 路由器地址（以太坊主網）
    address private constant UNISWAP_V2_ROUTER =
        0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D;

    // 主網代幣地址
    address private constant WETH = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2;
    address private constant DAI = 0x6B175474E89094C44Da98b954EedeAC495271d0F;
    address constant USDC = 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48;

    // 路由器與代幣介面實例
    IUniswapV2Router private router = IUniswapV2Router(UNISWAP_V2_ROUTER);
    IERC20 private weth = IERC20(WETH);
    IERC20 private dai = IERC20(DAI);

    // 單跳精確輸入兌換（Single Hop Exact Input）：WETH → DAI
    // @param amountIn 輸入的 WETH 數量
    // @param amountOutMin 最少可接受的 DAI 輸出（滑點保護）
    // @return amountOut 實際獲得的 DAI 數量
    function swapSingleHopExactAmountIn(uint256 amountIn, uint256 amountOutMin)
        external
        returns (uint256 amountOut)
    {
        // 從呼叫者轉入 WETH 並授權給路由器
        weth.transferFrom(msg.sender, address(this), amountIn);
        weth.approve(address(router), amountIn);

        // 建立兌換路徑：WETH → DAI
        address[] memory path;
        path = new address[](2);
        path[0] = WETH;
        path[1] = DAI;

        // 執行 swapExactTokensForTokens
        uint256[] memory amounts = router.swapExactTokensForTokens(
            amountIn, amountOutMin, path, msg.sender, block.timestamp
        );

        // amounts[0] 為 WETH 數量，amounts[1] 為 DAI 數量
        return amounts[1];
    }

    // 多跳精確輸入兌換（Multi Hop Exact Input）：DAI → WETH → USDC
    // @param amountIn 輸入的 DAI 數量
    // @param amountOutMin 最少可接受的 USDC 輸出
    // @return amountOut 實際獲得的 USDC 數量
    function swapMultiHopExactAmountIn(uint256 amountIn, uint256 amountOutMin)
        external
        returns (uint256 amountOut)
    {
        dai.transferFrom(msg.sender, address(this), amountIn);
        dai.approve(address(router), amountIn);

        // 建立多跳路徑：DAI → WETH → USDC
        address[] memory path;
        path = new address[](3);
        path[0] = DAI;
        path[1] = WETH;
        path[2] = USDC;

        uint256[] memory amounts = router.swapExactTokensForTokens(
            amountIn, amountOutMin, path, msg.sender, block.timestamp
        );

        // amounts[0] = DAI 數量
        // amounts[1] = WETH 數量（中間兌換結果）
        // amounts[2] = USDC 數量（最終輸出）
        return amounts[2];
    }

    // 單跳精確輸出兌換（Single Hop Exact Output）：用 WETH 買入精確數量的 DAI
    // @param amountOutDesired 期望獲得的 DAI 數量
    // @param amountInMax 最多願意付出的 WETH 數量
    // @return amountOut 實際獲得的 DAI 數量
    function swapSingleHopExactAmountOut(
        uint256 amountOutDesired,
        uint256 amountInMax
    ) external returns (uint256 amountOut) {
        // 先轉入最大輸入量，多餘的將退還
        weth.transferFrom(msg.sender, address(this), amountInMax);
        weth.approve(address(router), amountInMax);

        address[] memory path;
        path = new address[](2);
        path[0] = WETH;
        path[1] = DAI;

        uint256[] memory amounts = router.swapTokensForExactTokens(
            amountOutDesired, amountInMax, path, msg.sender, block.timestamp
        );

        // 退還未使用的 WETH 給呼叫者
        if (amounts[0] < amountInMax) {
            weth.transfer(msg.sender, amountInMax - amounts[0]);
        }

        return amounts[1];
    }

    // 多跳精確輸出兌換（Multi Hop Exact Output）：DAI → WETH → USDC
    // @param amountOutDesired 期望獲得的 USDC 數量
    // @param amountInMax 最多願意付出的 DAI 數量
    // @return amountOut 實際獲得的 USDC 數量
    function swapMultiHopExactAmountOut(
        uint256 amountOutDesired,
        uint256 amountInMax
    ) external returns (uint256 amountOut) {
        dai.transferFrom(msg.sender, address(this), amountInMax);
        dai.approve(address(router), amountInMax);

        address[] memory path;
        path = new address[](3);
        path[0] = DAI;
        path[1] = WETH;
        path[2] = USDC;

        uint256[] memory amounts = router.swapTokensForExactTokens(
            amountOutDesired, amountInMax, path, msg.sender, block.timestamp
        );

        // 退還未使用的 DAI 給呼叫者
        if (amounts[0] < amountInMax) {
            dai.transfer(msg.sender, amountInMax - amounts[0]);
        }

        return amounts[2];
    }
}

// Uniswap V2 路由器介面
interface IUniswapV2Router {
    // swapExactTokensForTokens：輸入精確數量的代幣，換取至少 min 的輸出
    function swapExactTokensForTokens(
        uint256 amountIn,
        uint256 amountOutMin,
        address[] calldata path,
        address to,
        uint256 deadline
    ) external returns (uint256[] memory amounts);

    // swapTokensForExactTokens：買入精確數量的代幣，最多付出 max 的輸入
    function swapTokensForExactTokens(
        uint256 amountOut,
        uint256 amountInMax,
        address[] calldata path,
        address to,
        uint256 deadline
    ) external returns (uint256[] memory amounts);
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

// WETH（包裝 Ether）介面
interface IWETH is IERC20 {
    function deposit() external payable;
    function withdraw(uint256 amount) external;
}
```

### Foundry 測試

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import {Test, console2} from "forge-std/Test.sol";
import {
    UniswapV2SwapExamples,
    IERC20,
    IWETH
} from "../../../src/defi/uniswap-v2/UniswapV2SwapExamples.sol";

// 主網代幣地址常數
address constant WETH = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2;
address constant DAI = 0x6B175474E89094C44Da98b954EedeAC495271d0F;
address constant USDC = 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48;

// Uniswap V2 兌換測試合約
contract UniswapV2SwapExamplesTest is Test {
    IWETH private weth = IWETH(WETH);
    IERC20 private dai = IERC20(DAI);
    IERC20 private usdc = IERC20(USDC);

    UniswapV2SwapExamples private uni = new UniswapV2SwapExamples();

    function setUp() public {}

    // 測試單跳精確輸入兌換：WETH → DAI
    function testSwapSingleHopExactAmountIn() public {
        uint256 wethAmount = 1e18;
        weth.deposit{value: wethAmount}();
        weth.approve(address(uni), wethAmount);

        uint256 daiAmountMin = 1;
        uint256 daiAmountOut =
            uni.swapSingleHopExactAmountIn(wethAmount, daiAmountMin);

        console2.log("DAI", daiAmountOut);
        assertGe(daiAmountOut, daiAmountMin, "amount out < min");
    }

    // 測試多跳精確輸入兌換：DAI → WETH → USDC
    function testSwapMultiHopExactAmountIn() public {
        // 先執行 WETH → DAI 以獲得 DAI
        uint256 wethAmount = 1e18;
        weth.deposit{value: wethAmount}();
        weth.approve(address(uni), wethAmount);

        uint256 daiAmountMin = 1;
        uni.swapSingleHopExactAmountIn(wethAmount, daiAmountMin);

        // 再執行 DAI → WETH → USDC 多跳兌換
        uint256 daiAmountIn = 1e18;
        dai.approve(address(uni), daiAmountIn);

        uint256 usdcAmountOutMin = 1;
        uint256 usdcAmountOut =
            uni.swapMultiHopExactAmountIn(daiAmountIn, usdcAmountOutMin);

        console2.log("USDC", usdcAmountOut);
        assertGe(usdcAmountOut, usdcAmountOutMin, "amount out < min");
    }

    // 測試單跳精確輸出兌換：用 WETH 買入指定數量的 DAI
    function testSwapSingleHopExactAmountOut() public {
        uint256 wethAmount = 1e18;
        weth.deposit{value: wethAmount}();
        weth.approve(address(uni), wethAmount);

        uint256 daiAmountDesired = 1e18;
        uint256 daiAmountOut =
            uni.swapSingleHopExactAmountOut(daiAmountDesired, wethAmount);

        console2.log("DAI", daiAmountOut);
        assertEq(
            daiAmountOut, daiAmountDesired, "amount out != amount out desired"
        );
    }

    // 測試多跳精確輸出兌換：DAI → WETH → USDC
    function testSwapMultiHopExactAmountOut() public {
        // 先執行 WETH → DAI 獲得 100 DAI
        uint256 wethAmount = 1e18;
        weth.deposit{value: wethAmount}();
        weth.approve(address(uni), wethAmount);

        uint256 daiAmountOut = 100 * 1e18;
        uni.swapSingleHopExactAmountOut(daiAmountOut, wethAmount);

        // 再以 DAI → WETH → USDC 執行多跳精確輸出兌換
        dai.approve(address(uni), daiAmountOut);

        uint256 amountOutDesired = 1e6;
        uint256 amountOut =
            uni.swapMultiHopExactAmountOut(amountOutDesired, daiAmountOut);

        console2.log("USDC", amountOut);
        assertEq(
            amountOut, amountOutDesired, "amount out != amount out desired"
        );
    }
}
```

### 相關連結

<a href="https://docs.uniswap.org/protocol/V2/reference/smart-contracts/router-02" target="__blank">Uniswap V2 Router 02</a>

<a href="https://github.com/foundry-rs/foundry" target="__blank">Foundry</a>
