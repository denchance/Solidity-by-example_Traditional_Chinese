---
title: Chainlink 價格預言機
version: 0.8.26
description: Chainlink 價格預言機（Price Oracle）
keywords: [defi, chainlink, price, oracle, oracles, DeFi, 預言機]
cyfrinLink: https://www.cyfrin.io/glossary/chainlink-price-oracle-solidity-code-example
---

### ETH / USD 價格預言機

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// Chainlink 價格預言機：從 Chainlink 資料饋送讀取 ETH/USD 價格
contract ChainlinkPriceOracle {
    AggregatorV3Interface internal priceFeed;

    constructor() {
        // ETH / USD 資料饋送合約（主網地址）
        priceFeed =
            AggregatorV3Interface(0x5f4eC3Df9cbd43714FE2740f5E3616155c5b8419);
    }

    // 獲取最新的 ETH/USD 價格
    function getLatestPrice() public view returns (int256) {
        (
            uint80 roundID,
            int256 price,        // 價格，小數點後 8 位
            uint256 startedAt,
            uint256 timeStamp,   // 最後更新時間
            uint80 answeredInRound
        ) = priceFeed.latestRoundData();
        // ETH / USD 價格被放大 10 ** 8 倍
        return price / 1e8;
    }
}

// Chainlink AggregatorV3 介面
interface AggregatorV3Interface {
    function latestRoundData()
        external
        view
        returns (
            uint80 roundId,          // 輪次 ID
            int256 answer,           // 答案（價格）
            uint256 startedAt,       // 開始時間
            uint256 updatedAt,       // 更新時間
            uint80 answeredInRound   // 回答所在的輪次
        );
}
```
