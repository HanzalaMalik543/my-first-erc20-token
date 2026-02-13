# Hardhat ERC20 Token – First Project

This is my first blockchain project using Solidity and Hardhat.

## Features
- Custom ERC20-style token
- Initial supply: 1000 tokens
- Deployed on Sepolia testnet
- Token transfers tested between wallets
- Interaction tested via Etherscan Read/Write contract

## Tech Stack
- Solidity
- Hardhat
- Sepolia Testnet
- MetaMask

## How to Run

Install dependencies:
npm install

Compile contract:
npx hardhat compile

Deploy:
npx hardhat run scripts/deploy.js --network sepolia

## Deployed Contract

This contract is deployed on the Sepolia Testnet.

**Contract Address:** `0x52BdD410AADC5539985BCa96276632404cE9ac82`

You can interact with it via [Etherscan](https://sepolia.etherscan.io/address/0x52BdD410AADC5539985BCa96276632404cE9ac82#writeContract)

## Notes
.env file is excluded for security (private keys & API keys not uploaded).
