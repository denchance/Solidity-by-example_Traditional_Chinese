---
title: Chronicle 價格預言機
version: 0.8.26
description: Chronicle 價格預言機（Price Oracle）
keywords: [defi, chronicle, price, oracle, oracles, DeFi, 預言機]
---

### ETH / USD 價格預言機

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.16;

/**
 * @title OracleReader
 * @notice 一個從 Chronicle 預言機讀取資料的簡單合約
 * @dev 要查看完整倉庫，請訪問 https://github.com/chronicleprotocol/OracleReader-Example。
 * @dev 此合約中的地址為 Sepolia 測試網的硬編碼地址。
 * 對於其他支援的網路，請查看 https://chroniclelabs.org/dashboard/oracles。
 */
contract OracleReader {
    /**
    * @notice 要讀取的 Chronicle 預言機。
    * Chronicle_ETH_USD_3:0xdd6D76262Fd7BdDe428dcfCd94386EbAe0151603
    * 網路：Sepolia
    */
    IChronicle public chronicle = IChronicle(address(0xdd6D76262Fd7BdDe428dcfCd94386EbAe0151603));

    /** 
    * @notice 授予 Chronicle 預言機存取權限的 SelfKisser 合約。
    * SelfKisser_1:0x0Dcc19657007713483A5cA76e6A7bbe5f56EA37d
    * 網路：Sepolia
    * 如需不同測試網的 SelfKisser 地址完整清單，
    * 請參閱 https://docs.chroniclelabs.org/Developers/tutorials/Remix
    */
    ISelfKisser public selfKisser = ISelfKisser(address(0x0Dcc19657007713483A5cA76e6A7bbe5f56EA37d));

    constructor() {
        // 注意：將 address(this) 加入 chronicle 預言機的白名單。
        // 這允許合約從 chronicle 預言機讀取資料。
        selfKisser.selfKiss(address(chronicle));
    }

    /** 
    * @notice 從 Chronicle 預言機讀取最新資料的函數。
    * @return val 預言機回傳的當前值。
    * @return age 預言機最後一次更新的時間戳。
    */
    function read() external view returns (uint256 val, uint256 age) {
        (val, age) = chronicle.readWithAge();
    }
}

// 複製自 [chronicle-std](https://github.com/chronicleprotocol/chronicle-std/blob/main/src/IChronicle.sol)
interface IChronicle {
    /** 
    * @notice 回傳預言機的當前值。
    * @dev 如果沒有設定值則 revert。
    * @return value 預言機的當前值。
    */
    function read() external view returns (uint256 value);

    /** 
    * @notice 回傳預言機的當前值及其年齡。
    * @dev 如果沒有設定值則 revert。
    * @return value 預言機的當前值（使用 18 位小數）。
    * @return age 該值的年齡（Unix 時間戳）。
    */
    function readWithAge() external view returns (uint256 value, uint256 age);
}

// 複製自 [self-kisser](https://github.com/chronicleprotocol/self-kisser/blob/main/src/ISelfKisser.sol)
interface ISelfKisser {
    /// @notice 對指定地址的預言機吻（kiss）呼叫者，授予讀取權限。
    function selfKiss(address oracle) external;
}
```
