# Baton  Baton

*Pass the Subscription: The Decentralized Subscription Relay Protocol*

---

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://github.com)
[![Solidity](https://img.shields.io/badge/Solidity-^0.8.20-blueviolet)](https://soliditylang.org/)
[![React](https://img.shields.io/badge/React-18-blue)](https://reactjs.org/)

## Abstract

Baton is a Web3 protocol that transforms digital subscriptions into ownable, tradable, and liquid assets. By representing subscription access as Non-Fungible Tokens (NFTs), Baton allows users to seamlessly and securely buy, sell, or "pass" their subscription access on any open NFT marketplace. We provide a framework for Web3-native services—from streaming platforms to SaaS tools and premium content creators—to offer subscriptions that are controlled by the user, not the platform.

---

## The Problem

In the Web2 world, your subscriptions are not your assets. They are sunk costs tied to a centralized account.

-   **Illiquid Assets:** A user who buys a yearly subscription but only needs it for seven months loses the value of the remaining five.
-   **Locked-in Value:** There is no way to recoup the cost or transfer the value of an unused subscription.
-   **Centralized Control:** Platforms have absolute control over user access and can revoke it at any time. The concept of true ownership is non-existent.

---

## The Solution: Baton Protocol

Baton solves this by rebuilding the subscription model from the ground up on decentralized principles. We introduce the concept of **Liquid Subscriptions**.

-   **True Ownership:** Subscriptions are minted as NFTs to the user's wallet. They own their access pass as a verifiable digital asset.
-   **Seamless Trading:** By leveraging the existing NFT marketplace infrastructure (e.g., OpenSea, Rarible), users can sell their remaining subscription period to anyone, creating a secondary market for access.
-   **Secure & Automated Transfers:** Using the **ERC-4907** token standard, Baton ensures that access rights can be temporarily "rented" or permanently transferred without compromising the owner's security. The smart contract automatically enforces access duration and ownership rules.

---

## How It Works

The Baton protocol consists of a smart contract factory and a front-end dApp for token-gated content viewing.

1.  **Service Provider (e.g., "Web3 Netflix"):** A content creator or service provider uses the Baton protocol to create a new subscription series.
2.  **Minting:** When a user subscribes, a unique **Baton Access Pass (an ERC-4907 NFT)** is minted to their wallet. This NFT contains metadata defining the access duration (e.g., 30 days).
3.  **Token-Gated Access:** The user visits the service's platform. They connect their wallet, and the platform verifies that they hold a valid (non-expired) Baton Access Pass. If verified, access to the premium content is granted.
4.  **"Passing the Baton":** If the user wants to sell their remaining 20 days of access, they simply list their Baton Access Pass NFT on any NFT marketplace.
5.  **Seamless Transfer:** Another user buys the NFT. The moment the token is transferred, the seller automatically loses access, and the buyer can instantly connect their wallet to the service and gain access for the remaining duration. The baton has been passed.

---

## Features (Hackathon MVP)

-   **Subscription NFT Contract:** A robust ERC-4907 smart contract that handles minting, user roles, and expiry.
-   **Token-Gated Streaming dApp:** A simple "Netflix-like" interface where users can connect their wallet to view content exclusive to Baton Access Pass holders.
-   **Wallet Integration:** Clean and simple integration with MetaMask for user authentication and asset verification.
-   **On-Chain Access Control:** Access rights are determined entirely by NFT ownership, with no centralized server managing user accounts.
-   **Marketplace Compatibility:** Baton NFTs are fully compatible with all major NFT marketplaces for immediate trading.

---

## Tech Stack

-   **Blockchain:** Polygon (for low gas fees and fast transactions)
-   **Smart Contracts:** Solidity, Hardhat, OpenZeppelin Contracts (ERC721, ERC4907)
-   **Decentralized Storage:** IPFS / Filecoin for storing video content and NFT metadata.
-   **Frontend:** React (Next.js), ethers.js, wagmi, RainbowKit for wallet connections.
-   **Styling:** Tailwind CSS

---

## Getting Started (Local Setup)

Follow these instructions to set up and run the project locally for development and testing.

#### Prerequisites

-   Node.js (v18 or higher)
-   Yarn or npm
-   MetaMask browser extension

#### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/baton.git](https://github.com/your-username/baton.git)
    cd baton
    ```

2.  **Install dependencies for both the smart contract and the frontend:**
    ```bash
    # Install contract dependencies
    cd hardhat
    npm install

    # Install frontend dependencies
    cd ../frontend
    npm install
    ```

3.  **Configure environment variables:**
    Create a `.env` file in the `hardhat` directory. Use the `.env.example` file as a template to add your Polygon node URL and a private key from a development wallet.
    ```
    POLYGON_RPC_URL="YOUR_RPC_URL"
    PRIVATE_KEY="YOUR_WALLET_PRIVATE_KEY"
    ```

4.  **Deploy the Smart Contract:**
    ```bash
    cd hardhat
    npx hardhat compile
    npx hardhat run scripts/deploy.js --network mumbai
    ```
    *Note: Save the deployed contract address.*

5.  **Run the Frontend:**
    Update the contract address in the frontend configuration files.
    ```bash
    cd ../frontend
    npm run dev
    ```
    Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Live Demo & Presentation

-   **Live dApp:** [Link to your deployed Vercel/Netlify site]
-   **Presentation Slides:** [Link to your Pitch Deck on Google Slides/Canva]

---

## Future Roadmap

-   **Creator Dashboard:** A self-service portal for creators to launch their own Baton subscription series and track analytics.
-   **Multi-Tier Subscriptions:** Implement support for different subscription levels (e.g., Basic, Premium) within a single contract.
-   **Revenue Sharing:** Build automated royalty splits for creators when their subscription NFTs are resold on secondary markets.
-   **Cross-Chain Support:** Expand the Baton protocol to other EVM-compatible chains like Avalanche, BNB Chain, and Arbitrum.
-   **Baton Governance Token ($BTON):** Introduce a token to allow the community to govern the protocol's development and treasury.

---

## Team

-   **Pikachu** - Blockchain & Full-Stack Developer
-   **Charmainder** - Frontend & UI/UX Specialist
-   **Squirtle** - Smart Contract & Protocol Architect
