---
title: EVM 記憶體佈局
version: 0.8.26
description: Solidity 中的 EVM 記憶體（Memory）佈局範例
keywords: [data, evm, memory, yul, assembly, 記憶體, 組合語言]
cyfrinLink: https://www.cyfrin.io/glossary/evm-memory-layout-solidity-code-example
---

範例涵蓋：

- 使用 `assembly` 讀寫記憶體
- Solidity 中不同資料型別的記憶體佈局
- 外部呼叫的記憶體管理

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

// 記憶體（Memory）佈局
// 長度為 2**256（32 位元組）的陣列，每個元素儲存 1 位元組（0x00 到 0xff）
// 索引     0    1    2   ...   0xfff...fff = 2**256 - 1
// 記憶體 | 00 | 00 | 00 | ... | 00 |

// 保留槽位
// 0x00 - 0x3f（64 位元組）：雜湊方法的臨時空間
// 0x40 - 0x5f（32 位元組）：自由記憶體指標——指向記憶體中下一個可用的儲存位置
// 0x60 - 0x7f（32 位元組）：零槽位——用作動態記憶體陣列的初始值，永遠不應寫入

// 自由記憶體指標（0x40）
// 0x80 = 自由記憶體指標最初指向這裡
contract MemBasic {
    // mstore(p, v) = 將 32 位元組儲存到記憶體位置 p 開始的位置
    // mload(p) = 從記憶體位置 p 開始載入 32 位元組
    function test_1() public pure returns (bytes32 b32) {
        assembly {
            // 自由記憶體指標
            // p = 0x80
            let p := mload(0x40)
            mstore(p, 0xababab)
            b32 := mload(p)
        }
    }

    function test_2() public pure {
        assembly {
            mstore(0, 0x11)
            // 索引：從索引位置開始儲存在記憶體中的 32 位元組資料
            //  0x00: 0x0000000000000000000000000000000000000000000000000000000000000011
            mstore(1, 0x22)
            //           0 1
            //  0x00: 0x0000000000000000000000000000000000000000000000000000000000000000
            //  0x20: 0x2200000000000000000000000000000000000000000000000000000000000000
            mstore(2, 0x33)
            //           0 1 2
            //  0x00: 0x0000000000000000000000000000000000000000000000000000000000000000
            //  0x20: 0x0033000000000000000000000000000000000000000000000000000000000000
            mstore(3, 0x44)
            //           0 1 2 3
            //  0x00: 0x0000000000000000000000000000000000000000000000000000000000000000
            //  0x20: 0x0000440000000000000000000000000000000000000000000000000000000000
        }
    }
}

// 結構（struct）的記憶體佈局——不對齊打包，每個欄位佔 32 位元組
contract MemStruct {
    // 記憶體中的資料不會被打包——所有資料以 32 位元組為單位儲存
    struct Point {
        uint256 x;
        uint32 y;
        uint32 z;
    }

    function test_read()
        public
        pure
        returns (uint256 x, uint256 y, uint256 z)
    {
        // Point 被載入到記憶體，從 0x80 開始
        // 0x80 = 初始自由記憶體
        Point memory p = Point(1, 2, 3);

        assembly {
            // 從 0x80 載入 32 位元組
            x := mload(0x80)
            // 從 0xa0 載入 32 位元組（0x80 + 32 = 0xa0）
            y := mload(0xa0)
            // 從 0xc0 載入 32 位元組（0xa0 + 32 = 0xc0）
            z := mload(0xc0)
        }
    }

    function test_write()
        public
        pure
        returns (bytes32 free_mem_ptr, uint256 x, uint256 y, uint256 z)
    {
        // 為 Point 分配記憶體 0x80 到 0xdf
        // 自由記憶體指標 = 0xdf + 1 = 0xe0
        Point memory p;

        // 寫入
        assembly {
            // 儲存到 0x80
            mstore(p, 11)
            // 儲存到 0xa0
            mstore(add(p, 0x20), 22)
            // 儲存到 0xc0
            mstore(add(p, 0x40), 33)
            // 0xe0
            free_mem_ptr := mload(0x40)
        }

        x = p.x;
        y = p.y;
        z = p.z;
    }
}

// 固定大小陣列的記憶體
contract MemFixedArray {
    function test_read()
        public
        pure
        returns (uint256 a0, uint256 a1, uint256 a2)
    {
        // arr 被載入到記憶體，從 0x80 開始
        // 每個陣列元素儲存為 32 位元組
        uint32[3] memory arr = [uint32(1), uint32(2), uint32(3)];

        assembly {
            a0 := mload(0x80)
            a1 := mload(0xa0)
            a2 := mload(0xc0)
        }
    }

    function test_write()
        public
        pure
        returns (uint256 a0, uint256 a1, uint256 a2)
    {
        uint32[3] memory arr;

        assembly {
            // 0x80
            mstore(arr, 11)
            // 0xa0
            mstore(add(arr, 0x20), 22)
            // 0xc0
            mstore(add(arr, 0x40), 33)
        }

        a0 = arr[0];
        a1 = arr[1];
        a2 = arr[2];
    }
}

// 動態陣列的記憶體佈局：指標指向長度 | 元素...
contract MemDynamicArray {
    function test_read()
        public
        pure
        returns (bytes32 p, uint256 len, uint256 a0, uint256 a1, uint256 a2)
    {
        uint256[] memory arr = new uint256[](5);
        arr[0] = uint256(11);
        arr[1] = uint256(22);
        arr[2] = uint256(33);
        arr[3] = uint256(44);
        arr[4] = uint256(55);

        assembly {
            p := arr
            // 0x80
            len := mload(arr)
            // 0xa0
            a0 := mload(add(arr, 0x20))
            // 0xc0
            a1 := mload(add(arr, 0x40))
            // 0xe0
            a2 := mload(add(arr, 0x60))
        }
    }

    function test_write() public pure returns (bytes32 p, uint256[] memory) {
        uint256[] memory arr = new uint256[](0);

        assembly {
            p := arr
            // 儲存 arr 的長度
            mstore(arr, 3)
            // 儲存 1, 2, 3
            mstore(add(arr, 0x20), 11)
            mstore(add(arr, 0x40), 22)
            mstore(add(arr, 0x60), 33)
            // 更新自由記憶體指標
            mstore(0x40, add(arr, 0x80))
        }

        // arr 回傳給呼叫者時，資料會被 ABI 編碼
        return (p, arr);
    }
}

// 內部函數回傳值（記憶體）
contract MemInternalFuncReturn {
    function internal_func_return_val() private pure returns (uint256) {
        return uint256(0xababab);
    }

    function test_val() public pure {
        // 0xababab 將被儲存在堆疊頂部
        internal_func_return_val();
    }

    function internal_func_return_mem()
        private
        pure
        returns (bytes32[] memory)
    {
        bytes32[] memory arr = new bytes32[](3);
        arr[0] = bytes32(uint256(0xaaa));
        arr[1] = bytes32(uint256(0xbbb));
        arr[2] = bytes32(uint256(0xccc));
        return arr;
    }

    function test_mem()
        public
        pure
        returns (uint256 len, bytes32 a0, bytes32 a1, bytes32 a2)
    {
        // 將 0x80 儲存到堆疊頂部
        // 0x80 = 指向 arr 開頭的記憶體指標
        internal_func_return_mem();
        // 使用組合語言從 arr 讀取資料
        assembly {
            len := mload(0x80)
            a0 := mload(0xa0)
            a1 := mload(0xc0)
            a2 := mload(0xe0)
        }
    }
}

// ABI 編碼的記憶體佈局
contract ABIEncode {
    // 用於將字串分割成長度為 64 的區塊的 JS 程式碼
    // str.match(/.{1,64}/g)

    // 值型別 < 32 位元組 -> 左側零填充
    // 0x000000000000000000000000abababababababababababababababababababab
    function encode_addr() public pure returns (bytes memory) {
        address addr = 0xABaBaBaBABabABabAbAbABAbABabababaBaBABaB;
        return abi.encode(addr);
    }

    // 固定大小位元組 -> 右側零填充
    // 0xaabbccdd00000000000000000000000000000000000000000000000000000000
    function encode_bytes4() public pure returns (bytes memory) {
        bytes4 b4 = 0xaabbccdd;
        return abi.encode(b4);
    }

    // 動態大小型別
    // offset | length | data
    // offset = 資料開始位置的 32 位元組索引
    // length = 32 位元組資料長度

    // 0x0000000000000000000000000000000000000000000000000000000000000020
    //   0000000000000000000000000000000000000000000000000000000000000003
    //   ababab0000000000000000000000000000000000000000000000000000000000
    function encode_bytes() public pure returns (bytes memory) {
        bytes memory b = new bytes(3);
        b[0] = 0xab;
        b[1] = 0xab;
        b[2] = 0xab;
        return abi.encode(b);
    }

    // 動態陣列 ABI 編碼
    function encode_uint8_arr() public pure returns (bytes memory) {
        uint8[] memory a = new uint8[](3);
        a[0] = 1;
        a[1] = 2;
        a[2] = 3;
        return abi.encode(a);
    }

    // 固定大小陣列：直接儲存元素，無 offset 和 length
    function encode_uint256_fixed_size_arr()
        public
        pure
        returns (bytes memory)
    {
        uint8[3] memory a;
        a[0] = 1;
        a[1] = 2;
        a[2] = 3;
        return abi.encode(a);
    }

    // 結構
    struct Point {
        uint256 x;
        uint128 y;
        uint128 z;
    }

    function encode_struct() public pure returns (bytes memory) {
        Point memory p = Point(1, 2, 3);
        return abi.encode(p);
    }

    // 動態大小的結構陣列：offset | length | struct data
    function encode_struct_array() public pure returns (bytes memory) {
        Point[] memory arr = new Point[](3);
        arr[0] = Point(1, 2, 3);
        arr[1] = Point(4, 5, 6);
        arr[2] = Point(7, 8, 9);
        return abi.encode(arr);
    }
}

// 從記憶體回傳資料
contract MemReturn {
    function test_return_vals() public pure returns (uint256, uint256) {
        // return(start, len) - 停止執行並回傳從 start 到 start + len 的記憶體資料
        assembly {
            mstore(0x80, 11)
            mstore(0xa0, 22)
            return(0x80, 0x40)
        }
    }

    function test_return_dyn_arr() public pure returns (uint256[] memory) {
        // ABI 編碼一個包含 3 個元素 11、22 和 33 的 uint256[] 陣列
        assembly {
            // offset
            mstore(0x80, 0x20)
            // length
            mstore(add(0x80, 0x20), 3)
            // 陣列元素
            mstore(add(0x80, 0x40), 11)
            mstore(add(0x80, 0x60), 22)
            mstore(add(0x80, 0x80), 33)
            // 不需要更新自由記憶體指標——函數執行在此結束
            return(0x80, mul(5, 0x20))
        }
    }

    function test_return() public pure returns (uint256, uint256) {
        // 回傳 (11, 22)
        test_return_vals();
        // 此程式碼永遠不會被執行
        return (333, 444);
    }
}

// 使用記憶體進行 Revert
contract MemRevert {
    function test_revert() public pure {
        // revert(start, len) - 撤銷執行並回傳從 start 到 start + len 的記憶體資料
        assembly {
            mstore(0x80, "ERROR HERE")
            revert(0x80, 0x20)
        }
    }

    function test_revert_with_error_msg() public pure {
        assembly {
            let p := mload(0x40)
            // Error(string) 的函數選擇器
            // 0x08c379a000000000000000000000000000000000000000000000000000000000
            // 0x08c379a0 是 32 位元，左移 224 位使其成為 256 位元
            // 255 - 31 = 224
            mstore(p, shl(224, 0x08c379a0))
            // String offset
            mstore(add(p, 0x04), 0x20)
            // String length
            mstore(add(p, 0x24), 5)
            // Message（必須少於 32 位元組）
            mstore(add(p, 0x44), "ERROR")
            // 函數選擇器 + offset + string length + string message
            // = 0x04 + 0x20 + 0x20 + 0x20
            // = 0x64
            revert(p, 0x64)
        }
    }
}

// Keccak256 雜湊
contract MemKeccak {
    function test_keccak() public pure returns (bytes32) {
        // keccak256(start, len) - 對從 start 到 start + len 的記憶體資料進行 keccak256
        assembly {
            mstore(0x80, 1)
            mstore(0xa0, 2)

            let h := keccak256(0x80, 0x40)
            mstore(0xc0, h)

            return(0xc0, 0x20)
        }
    }

    function keccak() public pure returns (bytes32) {
        return keccak256(abi.encodePacked(uint256(1), uint256(2)));
    }
}

// 目標合約：用於 staticcall 測試
contract Target {
    function return_uint256(uint256 x) public pure returns (uint256) {
        return x;
    }

    function return_bytes(uint256 n) public pure returns (bytes memory) {
        bytes memory out = new bytes(n);
        for (uint256 i; i < n; i++) {
            out[i] = 0xab;
        }
        return out;
    }

    function return_uint256_arr(uint256 n)
        public
        pure
        returns (uint256[] memory)
    {
        uint256[] memory out = new uint256[](n);
        for (uint256 i = 0; i < n; i++) {
            out[i] = i + 1;
        }
        return out;
    }
}

// calldatacopy(p, start, size) - 將從 start 到 start + size 的 calldata 複製到指標 p 開始的記憶體
// returndatasize - 獲取從 call、staticcall 或 delegatecall 回傳的資料大小
// returndatacopy(p, start, size) - 將從 start 到 start + size 的回傳資料複製到指標 p 開始的記憶體
// call(g, a, v, in, in_size, out, out_size)
// - 呼叫地址 a 的合約，使用最多 g gas，發送 v wei
// - 輸入：記憶體中 in 到 in + in_size 的資料
// - 輸出：使用記憶體中 out 到 out + out_size
// staticcall(g, a, in, in_size, out, out_size) - 唯讀版本的 call
contract YulStaticCall {
    function test_staticcall(address a, bytes calldata data) public view {
        assembly {
            let p := mload(0x40)
            // 將 calldata 複製到記憶體
            calldatacopy(p, data.offset, data.length)

            let ok := staticcall(gas(), a, p, data.length, 0, 0)

            if iszero(ok) { revert(0, 0) }

            let return_data_size := returndatasize()
            // 將回傳資料複製到記憶體
            // 覆寫用於輸入的記憶體是否安全？
            returndatacopy(p, 0, return_data_size)
            return(p, return_data_size)
        }
    }

    function test_abi_decode_uint256(address a, bytes calldata data)
        public
        view
        returns (uint256)
    {
        test_staticcall(a, data);
    }

    function test_abi_decode_bytes(address a, bytes calldata data)
        public
        view
        returns (bytes memory)
    {
        test_staticcall(a, data);
    }

    function test_abi_decode_uint256_arr(address a, bytes calldata data)
        public
        view
        returns (uint256[] memory)
    {
        test_staticcall(a, data);
    }

    function test_staticcall_return_abi_encoded_bytes(
        address addr,
        bytes calldata data
    ) public view returns (bytes memory out, uint256 return_data_size) {
        assembly {
            let p := mload(0x40)
            // 將 calldata 複製到記憶體
            calldatacopy(p, data.offset, data.length)
            // 更新自由記憶體指標
            mstore(0x40, add(p, data.length))

            let ok := staticcall(gas(), addr, p, data.length, 0, 0)

            if iszero(ok) { revert(0, 0) }

            // return_data_size = 32  呼叫 Target.return_uint256 -> uint256
            //                  = 96  呼叫 Target.return_bytes -> bytes[]（32 offset, 32 length, 3 bytes 填充至 32）
            //                  = 160 呼叫 Target.return_uint256_arr -> uint256[]（32 offset, 32 length, 32 x 3 elements）
            return_data_size := returndatasize()
            // 將回傳資料長度儲存到 out
            // out 指標 = 0x60（零槽位）
            mstore(out, return_data_size)
            // 將回傳資料複製到 out
            returndatacopy(add(out, 0x20), 0, return_data_size)
            // 更新自由記憶體指標
            mstore(0x40, add(out, add(0x20, return_data_size)))
        }
    }
}

// Yul Call 範例
contract Counter {
    uint256 public count;

    function inc() public returns (uint256) {
        count += 1;
        return count;
    }
}

contract YulCall {
    function test_call(address a, bytes memory data)
        public
        payable
        returns (bytes memory out)
    {
        assembly {
            // 0x80
            let data_ptr := data
            // 0x60
            let out_ptr := out

            let data_size := mload(data)
            let data_start := add(data, 0x20)
            let ok := call(gas(), a, callvalue(), data_start, data_size, 0, 0)

            if iszero(ok) { revert(0, 0) }

            let return_data_size := returndatasize()
            // 將回傳資料長度儲存到 out
            mstore(out, return_data_size)
            // 將回傳資料複製到 out
            returndatacopy(add(out, 0x20), 0, return_data_size)
            // 更新自由記憶體指標
            mstore(0x40, add(out, add(0x20, return_data_size)))
        }
    }

    function test_inc(address counter) public returns (uint256 count) {
        bytes memory res = test_call(counter, abi.encodeCall(Counter.inc, ()));
        count = abi.decode(res, (uint256));
    }
}

// 記憶體擴展的 Gas 成本
// Gas 成本與記憶體分配成二次方關係
contract MemExp {
    function alloc_mem(uint256 n) external view returns (uint256) {
        uint256 gas_start = gasleft();
        uint256[] memory arr = new uint256[](n);
        uint256 gas_end = gasleft();
        return gas_start - gas_end;
    }
}

// arr size | gas
//        0 |    120
//        1 |    178
//       10 |    232
//       20 |    293
//       30 |    354
//       40 |    415
//       50 |    477
//       60 |    540
//       70 |    602
//       80 |    666
//       90 |    729
//      100 |    793
//      110 |    857
//      120 |    922
//      130 |    987
//      140 |   1053
//      150 |   1118
//      160 |   1185
//      170 |   1251
//      180 |   1318
//      190 |   1386
//      200 |   1454

//     1000 |   8144
//     2000 |  20023
//     3000 |  35808
//     4000 |  55500
//     5000 |  79097
//     6000 | 106601
//     7000 | 138011
//     8000 | 173328
//     9000 | 212550
//    10000 | 255679
```

### 參考資料

[Solidity 文件](https://docs.soliditylang.org/en/latest/internals/layout_in_memory.html)

[EVM Codes](https://www.evm.codes/)
