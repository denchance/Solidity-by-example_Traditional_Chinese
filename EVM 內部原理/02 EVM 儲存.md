---
title: EVM 儲存
version: 0.8.26
description: Solidity 中的 EVM 儲存（Storage）範例
keywords: [data, evm, storage, state, variable, yul, assembly, 儲存, 狀態變數]
cyfrinLink: https://www.cyfrin.io/glossary/evm-storage-solidity-code-example
---

範例涵蓋：

- 使用 `assembly` 讀寫儲存
- 不同資料型別的儲存佈局

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// Yul - Solidity 內聯組合語言使用的語言
contract YulIntro {
    // Yul 賦值
    function test_yul_var() public pure returns (uint256) {
        uint256 s = 0;

        assembly {
            // 宣告變數
            let x := 1
            // 重新賦值
            x := 2
            // 賦值給 Solidity 變數
            s := 2
        }

        return s;
    }

    // Yul 型別（所有東西都是 bytes32）
    function test_yul_types()
        public
        pure
        returns (bool x, uint256 y, bytes32 z)
    {
        assembly {
            x := 1
            y := 0xaaa
            z := "Hello Yul"
        }

        return (x, y, z);
    }
}

// EVM 儲存——單一槽位
contract EVMStorageSingleSlot {
    // EVM 儲存（Storage）
    // 2**256 個槽位（slot），每個槽位最多可儲存 32 位元組
    // 槽位按照狀態變數宣告的順序分配
    // 小於 32 位元組的資料被打包到一個槽位中（從右到左）
    // sstore(k, v) = 將 v 儲存到槽位 k
    // sload(k) = 從槽位 k 載入 32 位元組

    // 單一變數儲存在一個槽位中
    // slot 0
    uint256 public s_x;
    // slot 1
    uint256 public s_y;
    // slot 2
    bytes32 public s_z;

    function test_sstore() public {
        assembly {
            sstore(0, 111)
            sstore(1, 222)
            sstore(2, 0xababab)
        }
    }

    function test_sstore_again() public {
        // 使用 .slot 存取槽位
        assembly {
            sstore(s_x.slot, 123)
            sstore(s_y.slot, 456)
            sstore(s_z.slot, 0xcdcdcd)
        }
    }

    function test_sload()
        public
        view
        returns (uint256 x, uint256 y, bytes32 z)
    {
        assembly {
            x := sload(0)
            y := sload(1)
            z := sload(2)
        }

        return (x, y, z);
    }

    function test_sload_again()
        public
        view
        returns (uint256 x, uint256 y, bytes32 z)
    {
        assembly {
            x := sload(s_x.slot)
            y := sload(s_y.slot)
            z := sload(s_z.slot)
        }

        return (x, y, z);
    }
}

// 打包槽位——位元組型別
contract EVMStoragePackedSlotBytes {
    // slot 0（從右到左打包）
    bytes4 public b4 = 0xabababab;
    bytes2 public b2 = 0xcdcd;

    function get() public view returns (bytes32 b32) {
        assembly {
            b32 := sload(0)
        }
    }
}

// 位元遮罩（Bit Masking）技術
contract BitMasking {
    function test_mask() public pure returns (bytes32 mask) {
        assembly {
            // |       256 bits        |
            // 000 ... 000 | 111 ... 111
            //             | 16 bits
            // 0x000000000000000000000000000000000000000000000000000000000000ffff
            mask := sub(shl(16, 1), 1)
        }
    }

    function test_shift_mask() public pure returns (bytes32 mask) {
        assembly {
            // |               256 bits                |
            // 000 ... 000 | 111 ... 111 | 000 ... 000 |
            //             | 16 bits     | 32 bits
            // 0x0000000000000000000000000000000000000000000000000000ffff00000000
            mask := shl(32, sub(shl(16, 1), 1))
        }
    }

    function test_not_mask() public pure returns (bytes32 mask) {
        assembly {
            // |               256 bits                |
            // 111 ... 111 | 000 ... 000 | 111 ... 111 |
            //             | 16 bits     | 32 bits
            // 0xffffffffffffffffffffffffffffffffffffffffffffffffffff0000ffffffff
            mask := not(shl(32, sub(shl(16, 1), 1)))
        }
    }
}

// EVM 儲存打包槽位——使用遮罩讀寫
contract EVMStoragePackedSlot {
    // 小於 32 位元組的資料被打包到一個槽位中
    // 使用位元遮罩和 offset

    // slot 0（打包：s_d | s_c | s_b | s_a = 32 | 32 | 64 | 128 bits）
    uint128 public s_a;
    uint64 public s_b;
    uint32 public s_c;
    uint32 public s_d;
    // slot 1（打包：s_y | s_x | s_addr = 32 | 64 | 160 bits）
    address public s_addr; // 20 bytes = 160 bits
    uint64 public s_x;     // 64 bits
    uint32 public s_y;     // 32 bits

    function test_sstore() public {
        assembly {
            // 從 slot0 載入 32 位元組
            let v := sload(0)

            // s_d | s_c | s_b | s_a
            // 32  | 32  | 64  | 128 bits

            // 設定 s_a = 11
            // mask = 從右側數 128 位元開始往左全部為 1
            //        111 ... 111 | 000 ... 000
            //                    |    128 bits
            let mask_a := not(sub(shl(128, 1), 1))
            // 將最左邊的 128 位元設為 0
            v := and(v, mask_a)
            // 設定 s_a = 11
            v := or(v, 11)

            // 設定 s_b = 22
            // mask = 111...111 | 000 ... 000 | 111 ... 111
            //                  |     64 bits |    128 bits
            let mask_b := not(shl(128, sub(shl(64, 1), 1)))
            // 清除 s_b 的先前值（將 128 到 191 位元設為 0）
            v := and(v, mask_b)
            v := or(v, shl(128, 22))

            // 設定 s_c = 33
            // mask = 111...111 | 000...000 | 111 ... 111 | 111 ... 111
            //                  |   32 bits |     64 bits |    128 bits
            let mask_c := not(shl(192, sub(shl(32, 1), 1)))
            // 清除 s_c 的先前值（將 192 到 223 位元設為 0）
            v := and(v, mask_c)
            v := or(v, shl(192, 33))

            // 設定 s_d = 44
            // mask = 000...000 | 111...111 | 111 ... 111 | 111 ... 111
            //                  |   32 bits |     64 bits |    128 bits
            let mask_d := not(shl(224, sub(shl(32, 1), 1)))
            // 清除 s_d 的先前值（將 224 到 255 位元設為 0）
            v := and(v, mask_d)
            v := or(v, shl(224, 44))

            // 將新值儲存到 slot0
            sstore(0, v)
        }
    }

    // offset 屬性：顯示每個變數在槽位中的位元組偏移
    function test_slot_0_offset()
        public
        pure
        returns (
            uint256 a_offset,
            uint256 b_offset,
            uint256 c_offset,
            uint256 d_offset
        )
    {
        // a_offset =  0 =  0 * 8 =   0 bits
        // b_offset = 16 = 16 * 8 = 128 bits
        // c_offset = 24 = 24 * 8 = 192 bits
        // d_offset = 28 = 28 * 8 = 224 bits
        assembly {
            a_offset := s_a.offset
            b_offset := s_b.offset
            c_offset := s_c.offset
            d_offset := s_d.offset
        }
    }

    function test_slot_1_offset()
        public
        pure
        returns (uint256 addr_offset, uint256 x_offset, uint256 y_offset)
    {
        // addr_offset = 0
        // x_offset = 20
        // y_offset = 28
        assembly {
            addr_offset := s_addr.offset
            x_offset := s_x.offset
            y_offset := s_y.offset
        }
    }

    // 使用 .slot 和 .offset 來寫入打包槽位
    function test_sstore_using_offset() public {
        assembly {
            // 從 slot0 載入 32 位元組
            let v := sload(s_a.slot)

            // 設定 s_a = 111
            let mask_a := not(sub(shl(128, 1), 1))
            v := and(v, mask_a)
            v := or(v, 111)

            // 設定 s_b = 222（使用 offset 計算位移量）
            let mask_b := not(shl(mul(s_b.offset, 8), sub(shl(64, 1), 1)))
            v := and(v, mask_b)
            v := or(v, shl(mul(s_b.offset, 8), 222))

            // 設定 s_c = 333
            let mask_c := not(shl(mul(s_c.offset, 8), sub(shl(32, 1), 1)))
            v := and(v, mask_c)
            v := or(v, shl(mul(s_c.offset, 8), 333))

            // 設定 s_d = 444
            let mask_d := not(shl(mul(s_d.offset, 8), sub(shl(32, 1), 1)))
            v := and(v, mask_d)
            v := or(v, shl(mul(s_d.offset, 8), 444))

            // 將新值儲存到 slot0
            sstore(s_a.slot, v)
        }
    }
}

// 結構（Struct）的儲存佈局
contract EVMStorageStruct {
    // 單槽位結構：所有欄位打包在一個槽位中
    struct SingleSlot {
        uint128 x;
        uint64 y;
        uint64 z;
    }

    // 多槽位結構：每個 uint256 佔一個槽位
    struct MultipleSlots {
        uint256 a;
        uint256 b;
        uint256 c;
    }

    // slot 0
    SingleSlot public single = SingleSlot({x: 1, y: 2, z: 3});
    // slot 1, 2, 3
    MultipleSlots public multi = MultipleSlots({a: 11, b: 22, c: 33});

    function test_get_single_slot_struct()
        public
        view
        returns (uint128 x, uint64 y, uint64 z)
    {
        assembly {
            let s := sload(0)
            //  z |  y | x
            // 64 | 64 | 128 bits
            // 轉型會截斷左側的位元
            x := s
            y := shr(128, s)
            z := shr(192, s)
        }
    }

    function test_get_multiple_slots_struct()
        public
        view
        returns (uint256 a, uint256 b, uint256 c)
    {
        assembly {
            a := sload(1)
            b := sload(2)
            c := sload(3)
        }
    }
}

// 常數（constant）和不可變變數（immutable）不使用儲存
contract EVMStorageConstants {
    // slot 0
    uint256 public s0 = 1;
    // 常數和不可變變數不使用儲存
    uint256 public constant X = 123;
    address public immutable owner;
    // slot 1（不是 slot 2！immutable 不佔用 slot）
    uint256 public s1 = 2;

    constructor() {
        owner = msg.sender;
    }

    function test_get_slots() public view returns (uint256 v0, uint256 v1) {
        assembly {
            v0 := sload(0)
            v1 := sload(1)
        }
    }
}

// 固定大小陣列的儲存佈局
contract EVMStorageFixedArray {
    // 固定陣列（元素 = 32 位元組）：元素的槽位 = 陣列宣告的槽位 + 陣列元素索引
    // slots 0, 1, 2
    uint256[3] private arr_0 = [1, 2, 3];
    // slots 3, 4, 5
    uint256[3] private arr_1 = [4, 5, 6];
    // 打包資料的 slot + index
    // slots 6, 6, 7, 7, 8（每兩個 uint128 打包到一個 slot）
    uint128[5] private arr_2 = [7, 8, 9, 10, 11];

    function test_arr_0(uint256 i) public view returns (uint256 v) {
        assembly {
            // arr_0 從 slot 0 開始
            v := sload(add(0, i))
        }
    }

    function test_arr_1(uint256 i) public view returns (uint256 v) {
        assembly {
            // arr_1 從 slot 3 開始
            v := sload(add(3, i))
        }
    }

    function test_arr_2(uint256 i) public view returns (uint128 v) {
        assembly {
            // arr_2 從 slot 6 開始
            let b32 := sload(add(6, div(i, 2)))
            // slot 6 = 第 1 個元素 | 第 0 個元素
            // slot 7 = 第 3 個元素 | 第 2 個元素
            // slot 8 = 000 ... 000 | 第 4 個元素

            // i 為偶數 => 取右側 128 位元 => 將 bytes32 轉型為 uint128（截斷左側 128 位元）
            // i 為奇數 => 取左側 128 位元 => 右移 128 位元

            switch mod(i, 2)
            case 1 { v := shr(128, b32) }
            default { v := b32 }
        }
    }
}

// 動態陣列的儲存佈局：slot 存長度，元素從 keccak256(slot) 開始
contract EVMStorageDynamicArray {
    // 元素槽位 = keccak256(陣列宣告的槽位) + 元素大小 * 元素索引
    // keccak256(0) + 1 * index
    uint256[] private arr = [11, 22, 33];
    // keccak256(1) + 1/2 * index
    uint128[] private arr_2 = [1, 2, 3];

    function test_arr(uint256 slot, uint256 i)
        public
        view
        returns (uint256 v, bytes32 b32, uint256 len)
    {
        bytes32 start = keccak256(abi.encode(slot));

        assembly {
            len := sload(slot)      // 陣列長度儲存在 slot 位置
            v := sload(add(start, i)) // 元素儲存在 keccak256(slot) + i 位置
            b32 := v
        }
    }
}

// 映射（Mapping）的儲存佈局：值槽位 = keccak256(key, 映射宣告的槽位)
contract EVMStorageMapping {
    // 值的槽位 = keccak256(key, 映射宣告的槽位)
    mapping(address => uint256) public map;

    address public constant ADDR_1 = address(1);
    address public constant ADDR_2 = address(2);
    address public constant ADDR_3 = address(3);

    constructor() {
        map[ADDR_1] = 11;
        map[ADDR_2] = 22;
        map[ADDR_3] = 33;
    }

    function test_mapping(address key) public view returns (uint256 v) {
        uint256 slot = 0;
        bytes32 slot_v = keccak256(abi.encode(key, slot));

        assembly {
            v := sload(slot_v)
        }
    }
}

// 巢狀映射（Nested Mapping）的儲存佈局
contract EVMStorageNestedMapping {
    // key0 => key1 => val
    // 值的槽位 = keccak256(key1, keccak256(key0, 巢狀映射宣告的槽位))
    mapping(address => mapping(address => uint256)) public map;

    address public constant ADDR_1 = address(1);
    address public constant ADDR_2 = address(2);
    address public constant ADDR_3 = address(3);

    constructor() {
        map[ADDR_1][ADDR_2] = 11;
        map[ADDR_2][ADDR_3] = 22;
        map[ADDR_3][ADDR_1] = 33;
    }

    function test_nested_mapping(address key_0, address key_1)
        public
        view
        returns (uint256 v)
    {
        uint256 slot = 0;
        bytes32 s0 = keccak256(abi.encode(key_0, slot));
        bytes32 s1 = keccak256(abi.encode(key_1, s0));

        assembly {
            v := sload(s1)
        }
    }
}

// 映射 + 陣列的儲存佈局
contract EVMStorageMappingArray {
    // 映射中值的槽位 = keccak256(key, slot)
    // 陣列元素的槽位 = keccak256(slot) + index
    // mapping -> array -> keccak256(keccak256(key, 映射宣告的槽位)) + index
    mapping(address => uint256[]) public map;

    address public constant ADDR_1 = address(1);
    address public constant ADDR_2 = address(2);

    constructor() {
        map[ADDR_1].push(11);
        map[ADDR_1].push(22);
        map[ADDR_1].push(33);
        map[ADDR_2].push(44);
        map[ADDR_2].push(55);
        map[ADDR_2].push(66);
    }

    function test_map_arr(address addr, uint256 i)
        public
        view
        returns (uint256 v, uint256 len)
    {
        uint256 map_slot = 0;
        bytes32 map_hash = keccak256(abi.encode(addr, map_slot));
        bytes32 arr_hash = keccak256(abi.encode(map_hash));

        assembly {
            len := sload(map_hash)          // 陣列長度在 keccak256(key, slot)
            v := sload(add(arr_hash, i))    // 元素在 keccak256(keccak256(key, slot)) + i
        }
    }
}

// 動態結構陣列的儲存佈局
contract EVMStorageDynamicArrayStruct {
    struct Point {
        uint256 x;
        uint128 y;
        uint128 z;
    }

    // 元素槽位 = keccak256(陣列宣告的槽位) + 元素索引 * 結構大小（以 slot 為單位）
    // keccak256(0) + index * size of struct
    Point[] private arr;

    constructor() {
        arr.push(Point(11, 22, 33));
        arr.push(Point(44, 55, 66));
        arr.push(Point(77, 88, 99));
    }

    function test_struct_arr(uint256 i)
        public
        view
        returns (uint256 x, uint128 y, uint128 z, uint256 len)
    {
        uint256 slot = 0;
        bytes32 start = keccak256(abi.encode(slot));

        assembly {
            len := sload(slot)
            // s0 = keccak256(0)
            // index | slot        | 值
            //     0 | slot s0 + 0 | arr[0].x
            //     0 | slot s0 + 1 | arr[0].z | arr[0].y
            //     1 | slot s0 + 2 | arr[1].x
            //     1 | slot s0 + 3 | arr[1].z | arr[1].y
            //     2 | slot s0 + 4 | arr[2].x
            //     2 | slot s0 + 5 | arr[2].z | arr[2].y
            x := sload(add(start, mul(i, 2)))
            let zy := sload(add(start, add(mul(i, 2), 1)))
            // uint128 截斷 32 位元組中的左側 128 位元
            y := zy
            z := shr(128, zy)
        }
    }
}
```
