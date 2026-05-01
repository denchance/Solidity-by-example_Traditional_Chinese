---
title: 免 Gas 代幣轉帳
version: 0.8.26
description: 使用 Meta 交易（meta transaction）實作免 Gas 的 ERC20 代幣轉帳
keywords: [app, 應用, gasless, 免 gas, 代幣, 轉帳, permit, meta transaction]
cyfrinLink: https://www.cyfrin.io/glossary/gasless-token-transfer-solidity-code-example
---

免 Gas 代幣轉帳（gasless token transfer）透過 Meta 交易（meta transaction）模式實作：使用者對授權訊息進行鏈下簽名，中繼者（relayer）將簽名和交易提交至鏈上，由中繼者支付 Gas。此模式依賴 ERC20-Permit（EIP-2612）標準。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// 支援 Permit 的 ERC20 介面（EIP-2612）
interface IERC20Permit {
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
    // permit 函數：使用鏈下簽名授權，無需花費 Gas 呼叫 approve
    function permit(
        address owner,
        address spender,
        uint256 value,
        uint256 deadline,
        uint8 v,
        bytes32 r,
        bytes32 s
    ) external;
}

// 免 Gas 代幣轉帳合約：中繼者幫使用者提交交易
contract GaslessTokenTransfer {
    function send(
        address token,     // ERC20 代幣合約位址
        address sender,    // 代幣發送者（簽名者）
        address receiver,  // 代幣接收者
        uint256 amount,    // 轉帳金額
        uint256 fee,       // 中繼者費用
        uint256 deadline,  // 簽名有效期限
        // Permit 簽名參數（由 sender 在鏈下產生）
        uint8 v,
        bytes32 r,
        bytes32 s
    ) external {
        // 步驟一：使用 permit 授權此合約動用 (amount + fee) 數量的代幣
        // 此步驟不需要發送者支付 Gas（簽名在鏈下完成）
        IERC20Permit(token).permit(
            sender, address(this), amount + fee, deadline, v, r, s
        );
        // 步驟二：將 amount 轉給接收者
        IERC20Permit(token).transferFrom(sender, receiver, amount);
        // 步驟三：將 fee 作為手續費轉給中繼者（msg.sender）
        IERC20Permit(token).transferFrom(sender, msg.sender, fee);
    }
}
```

以下是來自 Solmate 的 ERC20-Permit 實作範例：

```solidity
// SPDX-License-Identifier: AGPL-3.0-only
pragma solidity >=0.8.0;

/// @notice 現代化且 Gas 高效的 ERC20 + EIP-2612（Permit）實作
/// @author Solmate (https://github.com/transmissions11/solmate/blob/main/src/tokens/ERC20.sol)
/// @author Modified from Uniswap (https://github.com/Uniswap/uniswap-v2-core/blob/master/contracts/UniswapV2ERC20.sol)
abstract contract ERC20 {
    event Transfer(address indexed from, address indexed to, uint256 amount);
    event Approval(
        address indexed owner, address indexed spender, uint256 amount
    );

    string public name;
    string public symbol;
    uint8 public immutable decimals;
    uint256 public totalSupply;
    mapping(address => uint256) public balanceOf;
    mapping(address => mapping(address => uint256)) public allowance;
    uint256 internal immutable INITIAL_CHAIN_ID;
    bytes32 internal immutable INITIAL_DOMAIN_SEPARATOR;
    mapping(address => uint256) public nonces;

    constructor(string memory _name, string memory _symbol, uint8 _decimals) {
        name = _name;
        symbol = _symbol;
        decimals = _decimals;
        INITIAL_CHAIN_ID = block.chainid;
        INITIAL_DOMAIN_SEPARATOR = computeDomainSeparator();
    }

    function approve(address spender, uint256 amount)
        public
        virtual
        returns (bool)
    {
        allowance[msg.sender][spender] = amount;
        emit Approval(msg.sender, spender, amount);
        return true;
    }

    function transfer(address to, uint256 amount)
        public
        virtual
        returns (bool)
    {
        balanceOf[msg.sender] -= amount;
        unchecked {
            balanceOf[to] += amount;
        }
        emit Transfer(msg.sender, to, amount);
        return true;
    }

    function transferFrom(address from, address to, uint256 amount)
        public
        virtual
        returns (bool)
    {
        uint256 allowed = allowance[from][msg.sender];
        if (allowed != type(uint256).max) {
            allowance[from][msg.sender] = allowed - amount;
        }
        balanceOf[from] -= amount;
        unchecked {
            balanceOf[to] += amount;
        }
        emit Transfer(from, to, amount);
        return true;
    }

    // EIP-2612 permit：使用鏈下簽名授權，節省 approve 交易的 Gas
    function permit(
        address owner,
        address spender,
        uint256 value,
        uint256 deadline,
        uint8 v,
        bytes32 r,
        bytes32 s
    ) public virtual {
        require(deadline >= block.timestamp, "PERMIT_DEADLINE_EXPIRED");

        unchecked {
            // 從簽名中恢復簽名者位址
            address recoveredAddress = ecrecover(
                keccak256(
                    abi.encodePacked(
                        "\x19\x01",
                        DOMAIN_SEPARATOR(),
                        keccak256(
                            abi.encode(
                                keccak256(
                                    "Permit(address owner,address spender,uint256 value,uint256 nonce,uint256 deadline)"
                                ),
                                owner,
                                spender,
                                value,
                                nonces[owner]++,
                                deadline
                            )
                        )
                    )
                ),
                v,
                r,
                s
            );

            require(
                recoveredAddress != address(0) && recoveredAddress == owner,
                "INVALID_SIGNER"
            );

            allowance[recoveredAddress][spender] = value;
        }

        emit Approval(owner, spender, value);
    }

    // EIP-712 網域分隔符（Domain Separator）：防止跨鏈簽名重放攻擊
    function DOMAIN_SEPARATOR() public view virtual returns (bytes32) {
        return block.chainid == INITIAL_CHAIN_ID
            ? INITIAL_DOMAIN_SEPARATOR
            : computeDomainSeparator();
    }

    function computeDomainSeparator() internal view virtual returns (bytes32) {
        return keccak256(
            abi.encode(
                keccak256(
                    "EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"
                ),
                keccak256(bytes(name)),
                keccak256("1"),
                block.chainid,
                address(this)
            )
        );
    }

    function _mint(address to, uint256 amount) internal virtual {
        totalSupply += amount;
        unchecked {
            balanceOf[to] += amount;
        }
        emit Transfer(address(0), to, amount);
    }

    function _burn(address from, uint256 amount) internal virtual {
        balanceOf[from] -= amount;
        unchecked {
            totalSupply -= amount;
        }
        emit Transfer(from, address(0), amount);
    }
}

// 使用 Permit 功能的 ERC20 代幣範例
contract ERC20Permit is ERC20 {
    constructor(string memory _name, string memory _symbol, uint8 _decimals)
        ERC20(_name, _symbol, _decimals)
    {}

    function mint(address to, uint256 amount) public {
        _mint(to, amount);
    }
}
```
