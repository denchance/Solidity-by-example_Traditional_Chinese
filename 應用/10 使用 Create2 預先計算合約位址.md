---
title: 使用 Create2 預先計算合約位址
version: 0.8.26
description: 使用 Create2 在合約部署前預先計算其部署位址
keywords: [app, 應用, create2, 預先計算, 合約位址, salt, factory, assembly]
cyfrinLink: https://www.cyfrin.io/glossary/precompute-contract-address-with-create2-solidity-code-example
---

使用 `create2`，可以在合約實際部署之前預先計算並確定其部署位址。這對需要事先知道合約位址的應用（如反事實合約部署、狀態通道等）非常實用。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 工廠合約：使用新版 Solidity 語法進行 create2 部署
contract Factory {
    // 部署新合約並回傳其位址
    // Solidity 0.8.0+ 支援的新語法：直接使用 salt 關鍵字
    function deploy(address _owner, uint256 _foo, bytes32 _salt)
        public
        payable
        returns (address)
    {
        // 這是較新的 create2 語法，不需要手寫 assembly
        // https://docs.soliditylang.org/en/latest/control-structures.html#salted-contract-creations-create2
        return address(new TestContract{salt: _salt}(_owner, _foo));
    }
}

// 使用組合語言的舊版寫法
contract FactoryAssembly {
    event Deployed(address addr, uint256 salt);

    // 步驟一：取得欲部署合約的位元組碼
    // 注意：_owner 和 _foo 是 TestContract 建構子的參數
    function getBytecode(address _owner, uint256 _foo)
        public
        pure
        returns (bytes memory)
    {
        bytes memory bytecode = type(TestContract).creationCode;

        // 將建構子參數編碼並附加在位元組碼後
        return abi.encodePacked(bytecode, abi.encode(_owner, _foo));
    }

    // 步驟二：預先計算合約將被部署到的位址
    // 注意：_salt 用於產生不同的位址
    function getAddress(bytes memory bytecode, uint256 _salt)
        public
        view
        returns (address)
    {
        bytes32 hash = keccak256(
            abi.encodePacked(
                bytes1(0xff),         // 固定前綴
                address(this),        // 部署者合約位址
                _salt,                // salt 值
                keccak256(bytecode)   // 合約位元組碼的雜湊
            )
        );

        // 取雜湊的後 20 bytes 轉換為位址
        return address(uint160(uint256(hash)));
    }

    // 步驟三：使用 create2 部署合約
    // 檢查 Deployed 事件日誌中記錄的位址，應與 getAddress 計算出的位址相同
    function deploy(bytes memory bytecode, uint256 _salt) public payable {
        address addr;

        /*
        create2(v, p, n, s) 的運作方式：
        create new contract with code at memory p to p + n
        and send v wei
        and return the new address
        where new address = first 20 bytes of
            keccak256(0xff + address(this) + s + keccak256(mem[p…(p+n)))
              s = big-endian 256-bit value
        */
        assembly {
            addr :=
                create2(
                    callvalue(),           // 隨目前呼叫發送的 wei
                    add(bytecode, 0x20),   // 跳過前 32 bytes（length 前綴）
                    mload(bytecode),        // 載入位元組碼長度（前 32 bytes）
                    _salt                   // 從函數參數傳入的 salt
                )

            // 若部署失敗（addr 為 0），revert
            if iszero(extcodesize(addr)) { revert(0, 0) }
        }

        emit Deployed(addr, _salt);
    }
}

// 被部署的測試合約
contract TestContract {
    address public owner;
    uint256 public foo;

    constructor(address _owner, uint256 _foo) payable {
        owner = _owner;
        foo = _foo;
    }

    function getBalance() public view returns (uint256) {
        return address(this).balance;
    }
}
```
