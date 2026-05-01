---
title: Uniswap V3 閃電兌換套利
version: 0.8.26
description: Uniswap V3 閃電兌換套利（Flash Swap Arbitrage）範例
keywords: [defi, uniswap, v3, swap, arbitrage, amm, DeFi, 閃電兌換, 套利]
cyfrinLink: https://www.cyfrin.io/glossary/uniswap-v3-flash-swap-arbitrage-solidity-code-example
---

### Uniswap V3 閃電兌換套利範例

此合約利用兩個不同手續費等級的 Uniswap V3 池之間的價差進行套利。流程如下：

1. 在 pool0（手續費 0.3%）發起閃電兌換，借入 WETH
2. 在 pool1（手續費 0.05%）將 WETH 兌換回 DAI
3. 歸還 DAI 給 pool0，剩餘部分即為利潤

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// Uniswap V3 的 SwapRouter02 地址（以太坊主網）
address constant SWAP_ROUTER_02 = 0x68b3465833fb72A70ecDF485E0e4C7bD8665Fc45;

// Uniswap V3 閃電兌換套利合約
contract UniswapV3FlashSwap {
    // Uniswap V3 SwapRouter02 介面實例
    ISwapRouter02 constant router = ISwapRouter02(SWAP_ROUTER_02);

    // Uniswap V3 的 sqrtPriceLimitX96 極限值
    // 用於確保兌換不會超過價格邊界
    uint160 private constant MIN_SQRT_RATIO = 4295128739;
    uint160 private constant MAX_SQRT_RATIO =
        1461446703485210103287273052203988822378723970342;

    // DAI / WETH 0.3% 兌換手續費池
    // DAI / WETH 0.05% 兌換手續費池
    // 套利策略：
    //  1. 在 pool0 發起閃電兌換（借入 WETH）
    //  2. 在 pool1 將 WETH 兌換為 DAI
    //  3. 歸還 DAI 給 pool0
    //  利潤 = 從 pool1 獲得的 DAI - 歸還給 pool0 的 DAI

    // 發起閃電兌換套利
    // @param pool0 閃電兌換的池子地址（借入代幣的池子）
    // @param fee1 第二個兌換的池子手續費等級
    // @param tokenIn 輸入代幣（從 pool0 借入後需歸還）
    // @param tokenOut 輸出代幣（從 pool0 借出）
    // @param amountIn 從 pool0 借入的 tokenOut 數量
    function flashSwap(
        address pool0,
        uint24 fee1,
        address tokenIn,
        address tokenOut,
        uint256 amountIn
    ) external {
        // 判斷兌換方向（zeroForOne）以設定價格限制
        bool zeroForOne = tokenIn < tokenOut;
        // 0 → 1 代表 sqrt 價格下降
        // 1 → 0 代表 sqrt 價格上升
        uint160 sqrtPriceLimitX96 =
            zeroForOne ? MIN_SQRT_RATIO + 1 : MAX_SQRT_RATIO - 1;

        // 將所有參數編碼傳遞給回呼函式
        bytes memory data = abi.encode(
            msg.sender, pool0, fee1, tokenIn, tokenOut, amountIn, zeroForOne
        );

        // 在 pool0 發起 swap，這將觸發 uniswapV3SwapCallback 回呼
        IUniswapV3Pool(pool0).swap({
            recipient: address(this),
            zeroForOne: zeroForOne,
            amountSpecified: int256(amountIn),
            sqrtPriceLimitX96: sqrtPriceLimitX96,
            data: data
        });
    }

    // 內部函式：在第二個池子執行精確輸入兌換
    function _swap(
        address tokenIn,
        address tokenOut,
        uint24 fee,
        uint256 amountIn,
        uint256 amountOutMin
    ) private returns (uint256 amountOut) {
        IERC20(tokenIn).approve(address(router), amountIn);

        // 建立 ExactInputSingle 參數結構
        ISwapRouter02.ExactInputSingleParams memory params = ISwapRouter02
            .ExactInputSingleParams({
            tokenIn: tokenIn,
            tokenOut: tokenOut,
            fee: fee,
            recipient: address(this),
            amountIn: amountIn,
            amountOutMinimum: amountOutMin,
            sqrtPriceLimitX96: 0
        });

        amountOut = router.exactInputSingle(params);
    }

    // Uniswap V3 的回呼函式：在 pool0.swap 後由池子合約呼叫
    // @param amount0 token0 的數量變化（正數為欠池子，負數為池子欠合約）
    // @param amount1 token1 的數量變化
    // @param data 從 flashSwap 傳入的編碼資料
    function uniswapV3SwapCallback(
        int256 amount0,
        int256 amount1,
        bytes calldata data
    ) external {
        // 解碼資料取得所有參數
        (
            address caller,
            address pool0,
            uint24 fee1,
            address tokenIn,
            address tokenOut,
            uint256 amountIn,
            bool zeroForOne
        ) = abi.decode(
            data, (address, address, uint24, address, address, uint256, bool)
        );

        // 計算從 pool0 借出的代幣數量（負數取絕對值）
        uint256 amountOut = zeroForOne ? uint256(-amount1) : uint256(-amount0);

        // pool0 借出 tokenOut，在 pool1 將 tokenOut 兌換回 tokenIn
        uint256 buyBackAmount = _swap({
            tokenIn: tokenOut,
            tokenOut: tokenIn,
            fee: fee1,
            amountIn: amountOut,
            amountOutMin: amountIn
        });

        // 歸還 pool0 並計算利潤
        uint256 profit = buyBackAmount - amountIn;
        require(profit > 0, "profit = 0");

        // 歸還本金給 pool0
        IERC20(tokenIn).transfer(pool0, amountIn);
        // 利潤發送給呼叫者
        IERC20(tokenIn).transfer(caller, profit);
    }
}

// Uniswap V3 SwapRouter02 介面
interface ISwapRouter02 {
    struct ExactInputSingleParams {
        address tokenIn;
        address tokenOut;
        uint24 fee;
        address recipient;
        uint256 amountIn;
        uint256 amountOutMinimum;
        uint160 sqrtPriceLimitX96;
    }

    function exactInputSingle(ExactInputSingleParams calldata params)
        external
        payable
        returns (uint256 amountOut);
}

// Uniswap V3 池子介面
interface IUniswapV3Pool {
    function swap(
        address recipient,
        bool zeroForOne,
        int256 amountSpecified,
        uint160 sqrtPriceLimitX96,
        bytes calldata data
    ) external returns (int256 amount0, int256 amount1);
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

// WETH 介面
interface IWETH is IERC20 {
    function deposit() external payable;
    function withdraw(uint256 amount) external;
}
```

### Foundry 測試

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

import {Test, console2} from "forge-std/Test.sol";
import {
    UniswapV3FlashSwap,
    IUniswapV3Pool,
    ISwapRouter02,
    IERC20,
    IWETH
} from "../../../src/defi/uniswap-v3-flash-swap/UniswapV3FlashSwap.sol";

// 主網代幣與池子地址
address constant WETH = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2;
address constant DAI = 0x6B175474E89094C44Da98b954EedeAC495271d0F;
address constant SWAP_ROUTER_02 = 0x68b3465833fb72A70ecDF485E0e4C7bD8665Fc45;
// DAI/WETH 池子（0.3% 手續費）
address constant DAI_WETH_POOL_3000 = 0xC2e9F25Be6257c210d7Adf0D4Cd6E3E881ba25f8;
// DAI/WETH 池子（0.05% 手續費）
address constant DAI_WETH_POOL_500 = 0x60594a405d53811d3BC4766596EFD80fd545A270;
uint24 constant FEE_0 = 3000;
uint24 constant FEE_1 = 500;

// Uniswap V3 閃電兌換套利測試合約
contract UniswapV3FlashTest is Test {
    IERC20 private constant dai = IERC20(DAI);
    IWETH private constant weth = IWETH(WETH);
    ISwapRouter02 private constant router = ISwapRouter02(SWAP_ROUTER_02);
    IUniswapV3Pool private constant pool0 = IUniswapV3Pool(DAI_WETH_POOL_3000);
    IUniswapV3Pool private constant pool1 = IUniswapV3Pool(DAI_WETH_POOL_500);
    UniswapV3FlashSwap private flashSwap;

    uint256 private constant DAI_AMOUNT_IN = 10 * 1e18;

    function setUp() public {
        flashSwap = new UniswapV3FlashSwap();

        // 創造套利機會——在 pool0 將 WETH 大量賣出，使 WETH 變得更便宜
        // 這樣 pool0 和 pool1 之間就會出現價差
        weth.deposit{value: 500 * 1e18}();
        weth.approve(address(router), 500 * 1e18);
        router.exactInputSingle(
            ISwapRouter02.ExactInputSingleParams({
                tokenIn: WETH,
                tokenOut: DAI,
                fee: FEE_0,
                recipient: address(0),
                amountIn: 500 * 1e18,
                amountOutMinimum: 0,
                sqrtPriceLimitX96: 0
            })
        );
    }

    // 測試閃電兌換套利：從 pool0 借 DAI → pool1 換 WETH → 歸還 pool0
    function test_flashSwap() public {
        uint256 bal0 = dai.balanceOf(address(this));
        flashSwap.flashSwap({
            pool0: address(pool0),
            fee1: FEE_1,
            tokenIn: DAI,
            tokenOut: WETH,
            amountIn: DAI_AMOUNT_IN
        });
        uint256 bal1 = dai.balanceOf(address(this));
        uint256 profit = bal1 - bal0;
        assertGt(profit, 0, "profit = 0");
        console2.log("Profit %e", profit);
    }
}
```

### 相關連結

<a href="https://github.com/foundry-rs/foundry" target="__blank">Foundry</a>

<a href="https://github.com/t4sk/defi-notes" target="__blank">Uniswap V3 Foundry 範例</a>
