<div align="center">

# 🟣 Monad Testnet — Full Node & Validator Setup Guide

**A complete guide to running a Monad testnet full node and registering as a validator**  
_RAID management, TrieDB preparation, snapshot import, service startup, validator registration, and monitoring — step by step._

[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04+-E95420?style=flat-square&logo=ubuntu&logoColor=white)](https://ubuntu.com)
[![Monad](https://img.shields.io/badge/Monad-Testnet-836EF9?style=flat-square)](https://monad.xyz)
[![Version](https://img.shields.io/badge/Node%20Version-v0.17.0-brightgreen?style=flat-square)](https://github.com/category-labs/monad-bft/releases/tag/v0.17.0)
[![monad-services](https://img.shields.io/badge/monad--services-v0.1.0-brightgreen?style=flat-square)](https://github.com/category-labs/monad-services/releases/tag/v0.1.0)
[![Chain ID](https://img.shields.io/badge/Chain%20ID-10143-blue?style=flat-square)](https://docs.monad.xyz/developer-essentials/testnet)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

[hazennetworksolutions.com](https://hazennetworksolutions.com)

</div>

---

> **Author:** Hazen Network Solutions  
> **Network:** Monad Testnet (Chain ID: 10143)  
> **Version:** `monad` v0.17.0 + `monad-services` v0.1.0  
> **Last Updated:** 15 December 2026

---

## 📚 Guides

| Type | Language | Link |
|------|----------|------|
| Full Node & Validator Setup | 🇬🇧 English | [guide-en.md](guide-en.md) |
| Full Node & Validator Setup | 🇹🇷 Türkçe | [guide-tr.md](guide-tr.md) |
| Operation & Recovery Guide | 🇬🇧 English | [operation-guide-EN.md](operation-guide-EN.md) |
| Operation & Recovery Guide | 🇹🇷 Türkçe | [operation-guide-TR.md](operation-guide-TR.md) |

---

## 📋 Overview

Monad is a high-performance EVM-compatible Layer 1 blockchain. This repository contains step-by-step guides for setting up a Monad testnet full node, registering it as a validator, and operating it (recovery, upgrades, monitoring).

### 🆕 What's new in v0.17.0 (testnet)

- RPC now ships in the separate **`monad-services`** package (`monad=0.17.0` + `monad-services=0.1.0`)
- **Authenticated UDP only** — UDP port **8001** must be open; UDP 8000 is no longer bound
- `deterministic_raptorcast_rollout` must be removed from `node.toml`
- APT signing key moved to `bucket.monadinfra.com` (rotated in v0.16.6)
- Testnet storage is page-encoded since the MIP-8 hard fork (12 Aug 2026)

| Network | Chain ID | Current version |
|---|---|---|
| Monad Testnet | 10143 | v0.17.0 (+ monad-services v0.1.0) |
| Monad Mainnet | 143 | v0.16.7 |

Source: [docs.monad.xyz/networks.json](https://docs.monad.xyz/networks.json)

### 🤝 Validator Delegation Program (VDP)

The **Validator Delegation Program (VDP)** is the Monad Foundation's framework for delegating stake to mainnet validators based on performance, decentralization and ecosystem contribution. Applicants go through application, interview, hands-on exercise, testnet operations, KYC/KYB and mainnet onboarding. Indicative delegation targets range from **35M to 140M MON** (25M MON base + regional, infrastructure and ecosystem components). Key requirements include a weekly block success rate above 98%, a maximum commission of 15%, a cold-storage authorized address, and a track record on Monad Testnet.

- Program & application: [monad.xyz/validators/program](https://monad.xyz/validators/program)
- VDP docs: [docs.monad.xyz/node-ops/validator-delegation-program](https://docs.monad.xyz/node-ops/validator-delegation-program)

### 🔗 Official Links

- Node operations docs: [docs.monad.xyz/node-ops](https://docs.monad.xyz/node-ops)
- Upgrade instructions: [docs.monad.xyz/node-ops/upgrade-instructions](https://docs.monad.xyz/node-ops/upgrade-instructions)
- Releases: [category-labs/monad-bft](https://github.com/category-labs/monad-bft/releases) · [category-labs/monad-services](https://github.com/category-labs/monad-services/releases)
- Telegram Announcements: [t.me/MonadNodeAnnouncements](https://t.me/MonadNodeAnnouncements)
- Discord: [discord.gg/monaddev](https://discord.gg/monaddev)
- Signed announcements: [monad-crypto/mf-nodeops-comms](https://github.com/monad-crypto/mf-nodeops-comms)

---

## About the Author

This guide was prepared by **Hazen Network Solutions**.  
🌐 [hazennetworksolutions.com](https://hazennetworksolutions.com)
