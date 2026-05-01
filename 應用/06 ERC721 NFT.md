---
title: ERC721 NFT
version: 0.8.26
description: Solidity 中 ERC721 非同質化代幣（NFT）的完整範例
keywords: [app, 應用, erc721, ierc721, nft, 非同質化代幣]
cyfrinLink: https://www.cyfrin.io/glossary/erc-721-solidity-code-example
---

ERC721 是非同質化代幣（NFT，Non-Fungible Token）的標準。與 ERC20 不同，每個 ERC721 代幣都是獨一無二的（由 `tokenId` 識別）。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

// ERC165 介面偵測標準
interface IERC165 {
    function supportsInterface(bytes4 interfaceID)
        external
        view
        returns (bool);
}

// ERC721 標準介面（繼承 ERC165）
interface IERC721 is IERC165 {
    // 查詢擁有者持有的 NFT 數量
    function balanceOf(address owner) external view returns (uint256 balance);
    // 查詢指定 tokenId 的擁有者
    function ownerOf(uint256 tokenId) external view returns (address owner);
    // 安全轉移 NFT（檢查接收者是否能處理 NFT）
    function safeTransferFrom(address from, address to, uint256 tokenId)
        external;
    function safeTransferFrom(
        address from,
        address to,
        uint256 tokenId,
        bytes calldata data
    ) external;
    // 轉移 NFT（不檢查接收者）
    function transferFrom(address from, address to, uint256 tokenId) external;
    // 授權指定位址管理單一 NFT
    function approve(address to, uint256 tokenId) external;
    // 查詢指定 tokenId 的授權管理者
    function getApproved(uint256 tokenId)
        external
        view
        returns (address operator);
    // 設定或取消全權委託操作員
    function setApprovalForAll(address operator, bool _approved) external;
    // 查詢操作員是否被全權委託
    function isApprovedForAll(address owner, address operator)
        external
        view
        returns (bool);
}

// ERC721 接收者介面：安全轉移時接收合約必須實作此介面
interface IERC721Receiver {
    function onERC721Received(
        address operator,
        address from,
        uint256 tokenId,
        bytes calldata data
    ) external returns (bytes4);
}

// ERC721 完整實作合約
contract ERC721 is IERC721 {
    event Transfer(
        address indexed from, address indexed to, uint256 indexed id
    );
    event Approval(
        address indexed owner, address indexed spender, uint256 indexed id
    );
    event ApprovalForAll(
        address indexed owner, address indexed operator, bool approved
    );

    // tokenId → 擁有者位址
    mapping(uint256 => address) internal _ownerOf;
    // 擁有者位址 → 持有數量
    mapping(address => uint256) internal _balanceOf;
    // tokenId → 授權管理者位址
    mapping(uint256 => address) internal _approvals;
    // 擁有者 → 操作員 → 是否全權委託
    mapping(address => mapping(address => bool)) public isApprovedForAll;

    // ERC165：宣告支援的介面
    function supportsInterface(bytes4 interfaceId)
        external
        pure
        returns (bool)
    {
        return interfaceId == type(IERC721).interfaceId
            || interfaceId == type(IERC165).interfaceId;
    }

    // 查詢 tokenId 的擁有者
    function ownerOf(uint256 id) external view returns (address owner) {
        owner = _ownerOf[id];
        require(owner != address(0), "token doesn't exist");
    }

    // 查詢持有者的 NFT 數量
    function balanceOf(address owner) external view returns (uint256) {
        require(owner != address(0), "owner = zero address");
        return _balanceOf[owner];
    }

    // 設定全權委託操作員
    function setApprovalForAll(address operator, bool approved) external {
        isApprovedForAll[msg.sender][operator] = approved;
        emit ApprovalForAll(msg.sender, operator, approved);
    }

    // 授權單一 NFT 給指定管理者
    function approve(address spender, uint256 id) external {
        address owner = _ownerOf[id];
        require(
            msg.sender == owner || isApprovedForAll[owner][msg.sender],
            "not authorized"
        );

        _approvals[id] = spender;
        emit Approval(owner, spender, id);
    }

    // 查詢 tokenId 的授權管理者
    function getApproved(uint256 id) external view returns (address) {
        require(_ownerOf[id] != address(0), "token doesn't exist");
        return _approvals[id];
    }

    // 內部函數：檢查是否為擁有者或被授權者
    function _isApprovedOrOwner(address owner, address spender, uint256 id)
        internal
        view
        returns (bool)
    {
        return (
            spender == owner || isApprovedForAll[owner][spender]
                || spender == _approvals[id]
        );
    }

    // 轉移 NFT（需授權）
    function transferFrom(address from, address to, uint256 id) public {
        require(from == _ownerOf[id], "from != owner");
        require(to != address(0), "transfer to zero address");
        require(_isApprovedOrOwner(from, msg.sender, id), "not authorized");

        _balanceOf[from]--;
        _balanceOf[to]++;
        _ownerOf[id] = to;

        delete _approvals[id]; // 轉移後清除授權

        emit Transfer(from, to, id);
    }

    // 安全轉移（含接收者檢查）
    function safeTransferFrom(address from, address to, uint256 id) external {
        transferFrom(from, to, id);

        require(
            to.code.length == 0
                || IERC721Receiver(to).onERC721Received(msg.sender, from, id, "")
                    == IERC721Receiver.onERC721Received.selector,
            "unsafe recipient"
        );
    }

    // 安全轉移（附帶額外資料）
    function safeTransferFrom(
        address from,
        address to,
        uint256 id,
        bytes calldata data
    ) external {
        transferFrom(from, to, id);

        require(
            to.code.length == 0
                || IERC721Receiver(to).onERC721Received(msg.sender, from, id, data)
                    == IERC721Receiver.onERC721Received.selector,
            "unsafe recipient"
        );
    }

    // 內部鑄造函數：建立新的 NFT
    function _mint(address to, uint256 id) internal {
        require(to != address(0), "mint to zero address");
        require(_ownerOf[id] == address(0), "already minted");

        _balanceOf[to]++;
        _ownerOf[id] = to;

        emit Transfer(address(0), to, id);
    }

    // 內部銷毀函數
    function _burn(uint256 id) internal {
        address owner = _ownerOf[id];
        require(owner != address(0), "not minted");

        _balanceOf[owner] -= 1;

        delete _ownerOf[id];
        delete _approvals[id];

        emit Transfer(owner, address(0), id);
    }
}

// 自訂 NFT 合約：繼承 ERC721 並開放鑄造與銷毀
contract MyNFT is ERC721 {
    function mint(address to, uint256 id) external {
        _mint(to, id);
    }

    function burn(uint256 id) external {
        require(msg.sender == _ownerOf[id], "not owner");
        _burn(id);
    }
}
```
