
# RamuBTC NFT Collection

A beginner-friendly **SIP-009 NFT** project built on the **Stacks** blockchain using the **Clarity** smart contract language.

**RamuBTC** is a simple, fixed-supply collection of **1,000 NFTs**.  
It is perfect for learning how NFTs work on Stacks — the blockchain that settles on **Bitcoin**.

## Why This Project Is Great for Learning

- Uses the official **SIP-009** NFT standard (the Stacks equivalent of ERC-721)
- Clean & minimal Clarity code — easy to read and understand
- Shows core NFT features: minting, transferring, ownership lookup, metadata
- Includes comments explaining **every important line**
- Comes with clear steps to run, test, and deploy locally and on testnet

## What You Will Learn

- How to write smart contracts in **Clarity**
- What makes Clarity different from Solidity (predictable, secure, decidable)
- How NFTs are implemented on **Stacks** (SIP-009 trait)
- Local development with **Clarinet**
- Deploying to **Stacks Testnet**
- Connecting wallets (Leather / Xverse)
- Basic metadata setup for NFTs

## Project Structure

```
.
├── contracts/
│   └── ramubtc.clar          ← Your main NFT smart contract (name it as you prefer)
├── tests/
│   └── ramubtc_test.ts       ← (add your tests here later)
├── Clarinet.toml             ← Project configuration
└── README.md                 ← This file
```

## Features

- **Total supply**: 1,000 NFTs (hard limit)
- Minting is currently **owner-only** (the deployer)
- Full **SIP-009** interface:
  - `transfer`
  - `get-owner`
  - `get-token-uri`
  - `get-last-token-id`
- Metadata ready (just update the `base-uri`)

## Built With

- **Stacks** — the open blockchain that runs on top of Bitcoin
- **Clarity** — secure, predictable smart contract language
- **SIP-009** — official Stacks NFT standard
- **Clarinet** — development environment & testing tool by Hiro

## Quick Start (Local Development)

### 1. Prerequisites

Install these tools:

- [Node.js](https://nodejs.org/) (v16+)
- [Clarinet](https://docs.hiro.so/clarinet/install) — Stacks dev CLI
- A Stacks wallet: [Leather](https://leather.io/) or [Xverse](https://www.xverse.app/)

### 2. Clone & Install

```bash
git clone https://github.com/YOUR-USERNAME/ramubtc.git
cd ramubtc
clarinet requirements
```

### 3. Start Local Devnet

```bash
clarinet devnet start
```

This starts a local Stacks blockchain + Bitcoin simulator.

### 4. Deploy the Contract Locally

```bash
clarinet deploy
```

### 5. Try Minting (in Clarinet console)

Open another terminal:

```bash
clarinet console
```

Then run (adjust contract name if you named it differently):

```clarity
(contract-call? .ramubtc mint 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM.wallet)
```

## Important Concepts Explained

### What is Stacks?

Stacks is a layer that brings **smart contracts** and **apps** to Bitcoin.  
Transactions settle on Bitcoin ≈ every 10 minutes → very high finality.

### What is Clarity?

- Designed for **safety** and **predictability**
- No reentrancy bugs (like in Solidity)
- No overflow/underflow surprises
- You can **know exactly** what the contract will do before running it

### What is SIP-009?

The standard way to create NFTs on Stacks.  
Wallets & marketplaces (Gamma, OKX NFT, etc.) understand it automatically.

## Customizing the Project

1. **Change metadata location**  
   Edit this line in the contract:

   ```clarity
   (define-data-var base-uri (string-ascii 80) "https://your-domain.com/metadata/{id}.json")
   ```

   Use IPFS, Arweave, or your own server.

2. **Make minting public**  
   Remove or comment out this check:

   ```clarity
   (asserts! (is-eq tx-sender CONTRACT_OWNER) ERR_OWNER_ONLY)
   ```

   (Be careful — only do this if you really want everyone to mint!)

3. **Add royalties**  
   Look at marketplace contracts or transfer hooks (future extension).

## Deploying to Testnet / Mainnet

1. Get some **Testnet STX** from the faucet: https://explorer.hiro.so/sandbox/faucet
2. Use Clarinet or Hiro Deploy to publish:

   ```bash
   clarinet deploy --testnet
   ```

3. Find your contract on the explorer:  
   https://explorer.hiro.so/

## Common Next Steps for Learners

- Add unit tests in `tests/ramubtc_test.ts`
- Build a simple website to mint & display NFTs (use `@stacks/connect`)
- Create a public minting phase or allowlist
- Add on-chain royalties
- List on Stacks NFT marketplaces

## Resources for Learning More

- [Clarity Book](https://book.clarity-lang.org/) – best place to start
- [Stacks Documentation](https://docs.stacks.co/)
- [Clarinet Docs](https://docs.hiro.so/clarinet)
- [SIP-009 Standard](https://github.com/stacksgov/sips/blob/main/sips/sip-009/sip-009-nft-standard.md)
- [Stacks YouTube](https://www.youtube.com/c/Stacks)
- [Hiro Developer Platform](https://www.hiro.so/)

## License

MIT

---

Made with ❤️ on **Stacks** — the programmable Bitcoin layer.

Happy learning and building!
