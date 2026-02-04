# Ethereum Evolution & Upgrades

This document outlines the technical progression of the Ethereum protocol. It covers the major hard forks and upgrades that have shifted the network from its original Proof-of-Work model to the current Proof-of-Stake architecture, as well as the roadmap for future scalability.

## 1. The London Upgrade (EIP-1559)
**Date:** August 2021

Before this update, Ethereum fees worked like a blind auction. Users had to guess how much to pay to get a transaction through, often leading to overpaying or stuck transactions.

**What changed:**
The London upgrade implemented **EIP-1559**. This changed the fee structure into two parts:
* **Base Fee:** A mandatory fee calculated by the network based on how full the previous block was. This fee is **burned** (removed from circulation).
* **Priority Fee:** A tip sent to the validator to speed up processing.

**Result:** Fees became predictable, and the burning mechanism introduced a way to reduce the total supply of ETH during high activity.

## 2. The Merge (Consensus Layer)
**Date:** September 2022

The Merge was the transition from **Proof-of-Work (PoW)** to **Proof-of-Stake (PoS)**.

**Key Shifts:**
* **Miners vs Validators:** The network stopped relying on miners (GPUs) to solve puzzles. It switched to validators who stake 32 ETH to secure the chain.
* **Energy:** Power consumption dropped by ~99.9%.
* **Issuance:** The amount of new ETH created per block dropped significantly, as the network no longer needed to pay for massive electricity costs.

## 3. Dencun Upgrade & Scalability
**Date:** March 2024

Ethereum's mainnet has limited capacity, which makes it expensive. The community decided on a "Rollup-Centric" roadmap, meaning most transactions should happen on Layer 2 networks (like Arbitrum, Optimism, Base), not the main chain.

**What changed:**
This upgrade introduced **EIP-4844 (Proto-Danksharding)**. It added a new feature called "blobs."

* **Blobs:** These are temporary data packets attached to blocks. Unlike regular transaction data, blobs are deleted after about 18 days.
* **Impact:** Because the data isn't stored forever, it is much cheaper. Layer 2 networks use blobs to post their data to Ethereum, reducing fees for end users by over 90%.

## 4. Future Roadmap: Verkle Trees & Statelessness
**Target:** 2026+

The current issue is "state bloat." The database of all Ethereum accounts and balances is getting too big for normal computers to store.

**The Solution:**
Developers are working on implementing **Verkle Trees**. This is a data structure upgrade that will allow for "stateless clients."
* **Goal:** Allow a node to verify a block without needing to download the entire state of the blockchain.
* **Why:** This lowers the hardware barrier, so users can run nodes on consumer laptops, keeping the network decentralized.

---

## Appendix: The Burning Mechanism Explained

The burning mechanism (from EIP-1559) directly links network usage to the ETH supply.

**The Logic:**
Every block has a `Base Fee`. If you want to move crypto, you have to pay it. The protocol takes that fee and destroys it.

1.  **Low Usage:** Base fee is low -> Low amount of ETH burned.
2.  **High Usage:** Base fee spikes -> High amount of ETH burned.

If the burn rate is higher than the issuance rate (the new ETH paid to stakers), the total supply of Ethereum decreases. This makes the asset deflationary during periods of high demand.