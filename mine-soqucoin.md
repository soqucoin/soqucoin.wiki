# ⛏️ Mine Soqucoin

> **Soqucoin uses Scrypt + AuxPoW** — the same algorithm as Litecoin and Dogecoin. Any Scrypt ASIC miner can mine SOQ, and Litecoin/Dogecoin pools can merge-mine SOQ at zero additional cost.

---

## Quick Facts

| | |
|-|-|
| **Algorithm** | Scrypt (Proof of Work) |
| **Merge Mining** | AuxPoW — mine alongside LTC/DOGE |
| **Block Time** | 60 seconds |
| **Initial Block Reward** | 500,000 SOQ |
| **Halving Interval** | Every 100,000 blocks |
| **Tail Emission** | 10,000 SOQ/block (perpetual after block 600,000) |
| **Premine** | None — 0% premine, no ICO |
| **Signatures** | Dilithium ML-DSA-44 (NIST FIPS 204) |
| **Stagenet Port** | 44556 |
| **RPC Port** | 44555 |

---

## 1. Hardware Requirements

### Scrypt ASIC Miners (Recommended)
Any Scrypt ASIC works. Common models:

| Miner | Hashrate | Power | Notes |
|-------|----------|-------|-------|
| **Antminer L3+** | ~504 MH/s | 800W | Widely available, affordable |
| **Antminer L7** | ~9.5 GH/s | 3425W | Current generation workhorse |
| **Antminer L9** | ~17 GH/s | 3360W | High efficiency |
| **Elphapex DG1** | ~11.5 GH/s | 3420W | Alternative manufacturer |
| **FluMiner** | Varies | Varies | Budget-friendly option |

### GPU/CPU Mining
CPU and GPU mining is technically possible but **not recommended** — Scrypt ASICs are orders of magnitude more efficient.

---

## 2. Solo Mining (SOQ Solo Miner)

The **SOQ Solo Miner** is a lightweight stratum proxy included in every release. It sits between your ASIC and your node — all block rewards go directly to your wallet. Zero pool fees.

### Step 1: Install the Node

```bash
# One-line install (Linux & macOS)
curl -sSL https://soqu.org/install.sh | bash

# Or use Docker
docker run -d -p 44556:44556 soqucoin/soqucoin
```

For manual installation and binaries, see the [Download Page](https://soqu.org/download.html) or the [Run a Node](https://github.com/soqucoin/soqucoin/wiki/node-soqucoin) wiki page.

### Step 2: Configure for Mining

Edit your configuration file:

```bash
nano ~/.soqucoin/soqucoin.conf
```

Add these settings:

```ini
# Network
server=1
listen=1

# RPC (required for solo miner)
rpcuser=soqucoin
rpcpassword=YOUR_STRONG_PASSWORD_HERE
rpcallowip=127.0.0.1
rpcport=44555

# Performance tuning
rpcworkqueue=128
rpcthreads=8

# ZMQ (required for solo miner block notifications)
zmqpubhashblock=tcp://127.0.0.1:28332
```

### Step 3: Start the Node & Solo Miner

```bash
# Start the node
soqucoind -daemon

# Wait for sync
soqucoin-cli getblockchaininfo

# Download the solo miner from the latest release
# https://github.com/soqucoin/soqucoin/releases/latest

# Configure the solo miner
cp config.example.json config.json
nano config.json  # Set rpc_password and reward_to address

# Run the solo miner
./soq-solo-miner config.json
```

### Step 4: Connect Your Miner

Point your Scrypt ASIC to the solo miner's stratum port:

| Setting | Value |
|---------|-------|
| **URL** | `stratum+tcp://YOUR_IP:3333` |
| **Worker** | `YOUR_SOQ_ADDRESS.rigname` |
| **Password** | `x` (anything) |

> 📖 **[Full Solo Mining Guide](https://soqu.org/docs/mining/solo-mining/)** — includes difficulty tuning, systemd service setup, and troubleshooting.

---

## 3. Pool Mining

Pool mining distributes work across many miners, giving more consistent (but smaller) payouts. As Soqucoin grows, pools will integrate SOQ via AuxPoW merge mining.

### For Pool Operators

Soqucoin provides standard AuxPoW RPC methods compatible with existing Litecoin/Dogecoin stratum infrastructure:

| RPC Method | Description |
|------------|-------------|
| `getauxblock` | Retrieve auxiliary block template for stratum work |
| `submitauxblock` | Submit a solution containing parent chain proof |

#### Pool Node Configuration

```ini
server=1
rpcworkqueue=128
rpcthreads=8
rpcallowip=127.0.0.1
rpcuser=poolnode
rpcpassword=SECURE_PASSWORD
```

> **Integration Note:** Soqucoin is derived from Dogecoin Core 1.14.x. If your pool already supports Dogecoin or Litecoin AuxPoW, adding SOQ requires minimal configuration — the same stratum bridge patterns apply. See our [Pool Integration Guide](mailto:labs@soqu.org) for technical assistance.

### Testnet Pool (Community Testing)

Connect your miner to the public testnet to validate your setup before mainnet:

- **Testnet Dashboard:** [soqu.org/testnet](https://soqu.org/testnet)
- **Testnet Port:** `44556`

> ⚠️ Testnet coins have no monetary value. This is for testing and validation only.

---

## 4. Merge Mining (AuxPoW)

Soqucoin supports **Auxiliary Proof of Work**, which means Litecoin and Dogecoin miners can mine SOQ simultaneously at **zero additional hardware or electricity cost**.

### How It Works

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  Your Miner  │────▶│   LTC/DOGE Pool  │────▶│  Soqucoin Node   │
│  (Scrypt)    │     │  (Parent Chain)  │     │  (Child Chain)   │
└──────────────┘     └──────────────────┘     └──────────────────┘
                              │
                    Creates AuxPoW proof
                    submitted to both chains
```

1. Your miner solves Scrypt work for Litecoin or Dogecoin (the "parent chain").
2. The pool includes Soqucoin's block template in the parent chain's coinbase transaction.
3. When a block is found, the proof is valid for **both** chains simultaneously.
4. You earn LTC/DOGE **and** SOQ from the same work.

### For Miners
Ask your Litecoin or Dogecoin pool operator to add SOQ merge mining. There is zero cost to you — you simply earn additional SOQ rewards.

### For Pool Operators
Contact us at **labs@soqu.org** for the complete integration package:
- Pre-built Docker images
- Stratum bridge configuration
- AuxPoW RPC documentation
- Technical support during integration

---

## 5. Emission Schedule

Soqucoin follows an aggressive-then-stable emission curve:

| Epoch | Block Range | Reward/Block | Epoch Total | Cumulative Supply |
|-------|-------------|--------------|-------------|-------------------|
| 0 | 1 – 100,000 | 500,000 SOQ | 50B SOQ | 50B SOQ |
| 1 | 100,001 – 200,000 | 250,000 SOQ | 25B SOQ | 75B SOQ |
| 2 | 200,001 – 300,000 | 125,000 SOQ | 12.5B SOQ | 87.5B SOQ |
| 3 | 300,001 – 400,000 | 62,500 SOQ | 6.25B SOQ | 93.75B SOQ |
| 4 | 400,001 – 500,000 | 31,250 SOQ | 3.125B SOQ | 96.875B SOQ |
| 5 | 500,001 – 600,000 | 15,625 SOQ | 1.5625B SOQ | 98.4375B SOQ |
| ∞ | 600,001+ | **10,000 SOQ** | ~5.26B/year | **Perpetual** |

> **Why perpetual inflation?** Like Dogecoin, Soqucoin uses a perpetual tail emission to ensure miners always have an incentive to secure the network, preventing the "security budget" problem faced by capped-supply chains.

---

## 6. Useful Commands

```bash
# Check node sync status
soqucoin-cli getblockchaininfo

# View connected peers
soqucoin-cli getpeerinfo

# Check current block reward
soqucoin-cli getblocktemplate '{"rules":["segwit"]}'

# Get network hashrate
soqucoin-cli getnetworkhashps

# Get mining info
soqucoin-cli getmininginfo

# Generate blocks in regtest (testing)
soqucoin-cli -regtest generatetoaddress 1 <your_address>
```

---

## 7. Community & Support

| Channel | Link |
|---------|------|
| **Website** | [soqu.org](https://soqu.org) |
| **Discord** | [discord.gg/kc6GMmbZvX](https://discord.gg/kc6GMmbZvX) |
| **Telegram** | [t.me/soqucoin](https://t.me/+ltkEkrX9HbUwODkx) |
| **X (Twitter)** | [@soqucoin](https://x.com/soqucoin) |
| **GitHub** | [github.com/soqucoin](https://github.com/soqucoin) |
| **Pool Integration** | [labs@soqu.org](mailto:labs@soqu.org) |

---

## 🏆 Community Recognition

Testnet and early mainnet mining contributions are tracked. Active participants may receive:
- **Genesis Miner Badge** — Recognition on official sites
- **Launch Paper Credit** — Top contributors acknowledged
- **Priority Access** — Early notification for future programs

---

*© 2026 Soqucoin™ Project. Released under the MIT License.*
