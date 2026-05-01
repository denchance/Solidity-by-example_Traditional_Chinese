---
title: Echidna 模糊測試
version: 0.8.26
description: 使用 Echidna 測試合約的範例
keywords: [test, echidna, 測試, 模糊測試]
cyfrinLink: https://www.cyfrin.io/glossary/echidna-fuzz-testing-solidity-code-example
---

使用 [Echidna](https://github.com/crytic/echidna) 進行模糊測試（fuzzing）的範例。

1. 將 Solidity 合約儲存為 `TestEchidna.sol`
2. 在合約所在的資料夾中執行以下指令：

```shell
docker run -it --rm -v $PWD:/code trailofbits/eth-security-toolbox
```

在 Docker 內部，你的程式碼將儲存在 `/code`，即根目錄。

3. 參考以下的註解並執行 `echidna` 指令。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

/*
echidna TestEchidna.sol --contract TestCounter
*/
contract Counter {
    uint256 public count;

    function inc() external {
        count += 1;
    }

    function dec() external {
        count -= 1;
    }
}

// 測試合約：繼承 Counter 並加入 Echidna 屬性測試
contract TestCounter is Counter {
    // Echidna 會嘗試找到讓此函數回傳 false 的輸入
    function echidna_test_true() public view returns (bool) {
        return true;
    }

    // 此測試將失敗——Echidna 會找到讓它回傳 false 的情況
    function echidna_test_false() public view returns (bool) {
        return false;
    }

    // 測試 Counter.count 應該永遠 <= 5。
    // 此測試將失敗。Echidna 足夠聰明，會呼叫 Counter.inc() 超過 5 次。
    function echidna_test_count() public view returns (bool) {
        return count <= 5;
    }
}

/*
echidna TestEchidna.sol --contract TestAssert --test-mode assertion
*/
contract TestAssert {
    // Echidna 會嘗試找到導致 assert 失敗的 _i 值
    function test_assert(uint256 _i) external {
        assert(_i < 10);
    }

    // 更複雜的範例：測試絕對值函數的屬性
    function abs(uint256 x, uint256 y) private pure returns (uint256) {
        if (x >= y) {
            return x - y;
        }
        return y - x;
    }

    function test_abs(uint256 x, uint256 y) external {
        uint256 z = abs(x, y);
        // 驗證絕對值的基本屬性
        if (x >= y) {
            assert(z <= x); // 如果 x >= y，則 abs(x,y) = x - y <= x
        } else {
            assert(z <= y); // 如果 x < y，則 abs(x,y) = y - x <= y
        }
    }
}
```

### 測試時間和呼叫者

Echidna 可以對時間戳進行模糊測試。時間戳的範圍在設定檔中設定。預設為 7 天。

合約呼叫者也可以在設定檔中設定。預設帳戶為：

- `0x10000`
- `0x20000`
- `0x30000`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

/*
docker run -it --rm -v $PWD:/code trailofbits/eth-security-toolbox
echidna EchidnaTestTimeAndCaller.sol --contract EchidnaTestTimeAndCaller
*/
contract EchidnaTestTimeAndCaller {
    bool private pass = true;
    uint256 private createdAt = block.timestamp;

    /*
    如果 Echidna 能呼叫 setFail()，測試將失敗
    否則測試將通過
    */
    function echidna_test_pass() public view returns (bool) {
        return pass;
    }

    function setFail() external {
        /*
        如果 delay <= 最大區塊延遲，Echidna 可以呼叫此函數
        否則 Echidna 將無法呼叫此函數。
        最大區塊延遲可以透過設定檔來延長。
        */
        uint256 delay = 7 days;
        require(block.timestamp >= createdAt + delay);
        pass = false;
    }

    // 預設的呼叫者地址
    // 更改這些地址來觀察測試失敗
    address[3] private senders =
        [address(0x10000), address(0x20000), address(0x30000)];

    address private sender = msg.sender;

    // 傳入 _sender 並要求 msg.sender == _sender
    // 來觀察每個反例的 _sender
    function setSender(address _sender) external {
        require(_sender == msg.sender);
        sender = msg.sender;
    }

    // 檢查預設呼叫者：sender 應該是 3 個預設帳戶之一
    function echidna_test_sender() public view returns (bool) {
        for (uint256 i; i < 3; i++) {
            if (sender == senders[i]) {
                return true;
            }
        }
        return false;
    }
}
```
