# OwnerControl.sol
Deploy a contract on Base OwnerControl.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract OwnerControl {
    address public owner;

    constructor() {
        owner = msg.sender;
    }

    function onlyOwnerAction() public view returns (string memory) {
        require(msg.sender == owner, "Not owner");
        return "Success";
    }
}
