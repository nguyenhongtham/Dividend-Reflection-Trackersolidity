# Dividend-Reflection-Trackersolidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract DividendTracker {
    mapping(address => uint256) public shares;
    uint256 public totalShares;
    uint256 public totalDividends;
    uint256 public lastDividend;

    function claim() public {
        uint256 owed = (shares[msg.sender] * (totalDividends - lastDividend)) / totalShares;
        lastDividend = totalDividends;
        payable(msg.sender).transfer(owed);
    }

    function deposit() public payable {
        totalDividends += msg.value;
    }

    function addShare(address user, uint256 amount) public {
        shares[user] += amount;
        totalShares += amount;
    }
}
