# Simple-DEX-Swap-Simulator
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleSwap {
    uint256 public rate = 100; // 1 ETH = 100 token

    function swapETHforToken() public payable {
        uint256 tokenAmount = msg.value * rate;
        // ở đây chỉ simulate, thực tế cần mint token
        payable(msg.sender).transfer(0); // demo
    }

    function getRate() public view returns (uint256) {
        return rate;
    }
}
