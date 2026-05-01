---
title: Uniswap V2 最佳單邊供應
version: 0.8.26
description: Uniswap V2 最佳單邊供應（Optimal One Sided Supply）
keywords: [defi, uniswap, v2, optimal, one, sided, supply, amm, DeFi, 單邊供應]
cyfrinLink: https://www.cyfrin.io/glossary/uniswap-v2-optimal-one-sided-supply-solidity-code-example
---

### 最佳單邊供應

當使用者只持有一種代幣但希望向 Uniswap V2 池新增流動性時，不能直接把單一代幣全部存入——必須先將一部分兌換（swap）成另一種代幣，再以兩種代幣同時新增流動性。此合約計算最優的兌換數量，使新增的流動性最大化。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 測試 Uniswap 最佳單邊供應的合約
// 使用數學公式計算最優兌換數量，以最大化單邊供應的流動性
contract TestUniswapOptimalOneSidedSupply {
    // Uniswap V2 工廠與路由器地址（以太坊主網）
    address private constant FACTORY =
        0x5C69bEe701ef814a2B6a3EDD4B1652CB9cc5aA6f;
    address private constant ROUTER = 0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D;
    address private constant WETH = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2;

    // 平方根函式：使用 Babylonian method（巴比倫法）計算
    // 只處理整數運算，不使用浮點數
    function sqrt(uint256 y) private pure returns (uint256 z) {
        if (y > 3) {
            z = y;
            uint256 x = y / 2 + 1;
            while (x < z) {
                z = x;
                x = (y / x + x) / 2;
            }
        } else if (y != 0) {
            z = 1;
        }
    }

    /*
    計算最優兌換數量的公式
    s = 最優兌換金額（最佳 swap amount）
    r = 代幣 a 的儲備量（reserve）
    a = 使用者目前持有的代幣 a 數量（尚未加入儲備）
    f = 兌換手續費百分比（swap fee percent）

    s = (sqrt(((2 - f)r)^2 + 4(1 - f)ar) - (2 - f)r) / (2(1 - f))

    此公式已將手續費（約 0.3%）納入計算，得出最佳的兌換數量
    */
    function getSwapAmount(uint256 r, uint256 a)
        public
        pure
        returns (uint256)
    {
        // 預先計算好的常數表達式：
        // (2 - f) = 1997/1000，平方後約為 3988009
        // 4(1 - f) = 3988，除以 2 後為 1994
        return (sqrt(r * (r * 3988009 + a * 3988000)) - r * 1997) / 1994;
    }

    // 最優單邊供應流程：
    // 1. 將最優數量從代幣 A 兌換為代幣 B
    // 2. 以兩種代幣新增流動性
    function zap(address _tokenA, address _tokenB, uint256 _amountA) external {
        // 必須包含 WETH（此範例假設其中一個代幣為 WETH）
        require(_tokenA == WETH || _tokenB == WETH, "!weth");

        // 從呼叫者轉入代幣 A
        IERC20(_tokenA).transferFrom(msg.sender, address(this), _amountA);

        // 取得交易對地址與儲備量
        address pair = IUniswapV2Factory(FACTORY).getPair(_tokenA, _tokenB);
        (uint256 reserve0, uint256 reserve1,) =
            IUniswapV2Pair(pair).getReserves();

        // 根據 token0/token1 的順序決定兌換方向
        uint256 swapAmount;
        if (IUniswapV2Pair(pair).token0() == _tokenA) {
            // 從 token0 兌換到 token1
            swapAmount = getSwapAmount(reserve0, _amountA);
        } else {
            // 從 token1 兌換到 token0
            swapAmount = getSwapAmount(reserve1, _amountA);
        }

        // 執行兌換後再新增流動性
        _swap(_tokenA, _tokenB, swapAmount);
        _addLiquidity(_tokenA, _tokenB);
    }

    // 內部函式：執行代幣兌換
    function _swap(address _from, address _to, uint256 _amount) internal {
        IERC20(_from).approve(ROUTER, _amount);

        // 建立兌換路徑：[_from, _to]
        address[] memory path = new address[](2);
        path = new address[](2);
        path[0] = _from;
        path[1] = _to;

        // 呼叫 Uniswap V2 Router 執行 swapExactTokensForTokens
        IUniswapV2Router(ROUTER).swapExactTokensForTokens(
            _amount, 1, path, address(this), block.timestamp
        );
    }

    // 內部函式：以合約持有的兩種代幣新增流動性
    function _addLiquidity(address _tokenA, address _tokenB) internal {
        uint256 balA = IERC20(_tokenA).balanceOf(address(this));
        uint256 balB = IERC20(_tokenB).balanceOf(address(this));
        IERC20(_tokenA).approve(ROUTER, balA);
        IERC20(_tokenB).approve(ROUTER, balB);

        // 呼叫 Uniswap V2 Router 新增流動性
        IUniswapV2Router(ROUTER).addLiquidity(
            _tokenA, _tokenB, balA, balB, 0, 0, address(this), block.timestamp
        );
    }
}

// Uniswap V2 路由器介面
interface IUniswapV2Router {
    function addLiquidity(
        address tokenA,
        address tokenB,
        uint256 amountADesired,
        uint256 amountBDesired,
        uint256 amountAMin,
        uint256 amountBMin,
        address to,
        uint256 deadline
    ) external returns (uint256 amountA, uint256 amountB, uint256 liquidity);

    function swapExactTokensForTokens(
        uint256 amountIn,
        uint256 amountOutMin,
        address[] calldata path,
        address to,
        uint256 deadline
    ) external returns (uint256[] memory amounts);
}

// Uniswap V2 工廠介面
interface IUniswapV2Factory {
    function getPair(address token0, address token1)
        external
        view
        returns (address);
}

// Uniswap V2 交易對介面
interface IUniswapV2Pair {
    function token0() external view returns (address);
    function token1() external view returns (address);
    function getReserves()
        external
        view
        returns (uint112 reserve0, uint112 reserve1, uint32 blockTimestampLast);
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
```
