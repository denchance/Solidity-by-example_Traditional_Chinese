---
title: Merkle 樹
version: 0.8.26
description: Solidity 中 Merkle 樹（Merkle tree）的驗證範例
keywords: [app, 應用, merkle, 樹, 加密, 證明]
cyfrinLink: https://www.cyfrin.io/glossary/merkle-tree-solidity-code-example
---

Merkle 樹（Merkle tree）允許你在不揭露整個集合的情況下，以加密證明（cryptographic proof）的方式驗證某個元素確實存在於集合中。這在空投（airdrop）、白名單驗證等場景中非常實用。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// Merkle 證明驗證合約
contract MerkleProof {
    // 驗證某個葉子節點（leaf）是否屬於指定的 Merkle 樹
    function verify(
        bytes32[] memory proof,  // Merkle 證明路徑
        bytes32 root,            // Merkle 樹根雜湊
        bytes32 leaf,            // 要驗證的葉子節點
        uint256 index            // 葉子節點的索引位置
    ) public pure returns (bool) {
        bytes32 hash = leaf;

        // 逐步沿著證明路徑向上計算雜湊
        for (uint256 i = 0; i < proof.length; i++) {
            bytes32 proofElement = proof[i];

            // 根據索引的奇偶決定雜湊的拼接順序
            if (index % 2 == 0) {
                // 偶數索引：當前雜湊在左邊
                hash = keccak256(abi.encodePacked(hash, proofElement));
            } else {
                // 奇數索引：當前雜湊在右邊
                hash = keccak256(abi.encodePacked(proofElement, hash));
            }

            // 向上一層，索引除以 2
            index = index / 2;
        }

        // 最終計算出的雜湊應等於根雜湊
        return hash == root;
    }
}

// 測試合約：建立 Merkle 樹並展示驗證流程
contract TestMerkleProof is MerkleProof {
    bytes32[] public hashes;

    constructor() {
        // 四筆交易資料作為葉子節點
        string[4] memory transactions =
            ["alice -> bob", "bob -> dave", "carol -> alice", "dave -> bob"];

        // 計算每個葉子節點的雜湊值
        for (uint256 i = 0; i < transactions.length; i++) {
            hashes.push(keccak256(abi.encodePacked(transactions[i])));
        }

        // 建立 Merkle 樹：從底層向上逐層計算父節點雜湊
        uint256 n = transactions.length;
        uint256 offset = 0;

        while (n > 0) {
            for (uint256 i = 0; i < n - 1; i += 2) {
                hashes.push(
                    keccak256(
                        abi.encodePacked(
                            hashes[offset + i], hashes[offset + i + 1]
                        )
                    )
                );
            }
            offset += n;
            n = n / 2;
        }
    }

    // 取得 Merkle 樹的根雜湊值（最後一個元素）
    function getRoot() public view returns (bytes32) {
        return hashes[hashes.length - 1];
    }

    /* 驗證範例：
    第 3 個葉子節點（index = 2）
    葉子雜湊
    0xdca3326ad7e8121bf9cf9c12333e6b2271abe823ec9edfe42f813b1e768fa57b

    根雜湊
    0xcc086fcc038189b4641db2cc4f1de3bb132aefbd65d510d817591550937818c7

    葉子索引
    2

    證明路徑（proof）
    0x8da9e1c820f9dbd1589fd6585872bc1063588625729e7ab0797cfc63a00bd950
    0x995788ffc103b987ad50f5e5707fd094419eb12d9552cc423bd0cd86a3861433
    */
}
```
