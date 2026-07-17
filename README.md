# Thru Alphanet Walkthrough

> Everything you need to get started on the Thru blockchain testnet. We'll set up the CLI, create accounts, build smart contracts in C, launch custom tokens, register domain names, and publish ABIs. 

---

## Contents

- [1. What You Need](#1-what-you-need)
- [2. Install the Thru CLI](#2-install-the-thru-cli)
- [3. Create Your Accounts](#3-create-your-accounts)
- [4. Get Free Tokens](#4-get-free-tokens)
- [5. Send THRU Around](#5-send-thru-around)
- [6. Install the RISC-V Toolchain & C SDK](#6-install-the-risc-v-toolchain--c-sdk)
- [7. Build and Deploy a Smart Contract](#7-build-and-deploy-a-smart-contract)
- [8. Building a Counter Program (with State)](#8-building-a-counter-program-with-state)
- [9. Create Your Own Token](#9-create-your-own-token)
- [10. Send Tokens Between Accounts](#10-send-tokens-between-accounts)
- [11. Burn Tokens](#11-burn-tokens)
- [12. Register Domain Names](#12-register-domain-names)
- [13. Manage Domain Records](#13-manage-domain-records)
- [14. Publish a Program ABI](#14-publish-a-program-abi)
- [15. Generate Client Code from ABI](#15-generate-client-code-from-abi)
- [16. Use the Explorer API](#16-use-the-explorer-api)
- [17. Inspect Transactions](#17-inspect-transactions)
- [18. Complete State Reference](#18-complete-state-reference)
- [Quick Reference](#quick-reference)

---

## 1. What You Need

This runs on a Linux VM (Ubuntu 24.04 LTS). macOS works the same way. Windows users should use WSL2.

| Tool | Minimum |
|------|---------|
| Node.js | 18+ |
| npm | 9+ |
| jq | 1.6 |
| OpenSSL | 1.1+ |
| make | 4+ |
| Disk space | ~3 GB |

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y jq curl tar openssl make build-essential
```

Check your versions:

```bash
node -v   # v24.15.0
npm -v    # 11.12.1
jq --version  # jq-1.7
openssl version  # OpenSSL 3.0.2
```

---

## 2. Install the Thru CLI

```bash
npm install -g thru
```

Check:

```bash
thru --version
# thru 0.2.38+8eb269bd (or newer)
```

The CLI writes its config to `~/.thru/cli/config.yaml` on first run. That file holds your private keys in plaintext, so treat it like a seed phrase.

**Ping the network:**

```bash
thru --json getversion
```

If you see a response, you're connected to `https://rpc.alphanet.thru.org`.

---

## 3. Create Your Accounts

### Generate a Keypair

```bash
thru keys generate default
```

You'll see something like:

```
Generated key 'default': <64-char-hex>
```

That hex is your private key. Never share it.

### Get Your Public Key

```bash
thru --json keys get default
```

The `key` field is your public address (starts with `ta...`).

### Create an On-Chain Account

```bash
thru --json account create default
```

### Set Up a Second Account

Useful for testing transfers.

```bash
AKUN2_PK=$(openssl rand -hex 32)
thru --json keys add akun2 "$AKUN2_PK"
thru --json account create akun2
```

Now you have two accounts: `default` and `akun2`.

### See All Your Keys

```bash
thru --json keys list
```

---

## 4. Get Free Tokens

The alphanet faucet gives out test tokens for free.

```bash
thru --json faucet withdraw default 10000
```

Check your balance:

```bash
thru --json getbalance "YOUR_PUBLIC_KEY"
# "balance": 10000
```

You can also send tokens back:

```bash
thru --json faucet deposit default 500
```

A few things to know:

- Max 10,000 per request. Just call it again if you need more.
- These are test tokens with zero real value.
- Works on alphanet only.

---

## 5. Send THRU Around

```bash
PUBKEY2="<YOUR_SECOND_PUBKEY>"

# default -> akun2
thru --json transfer default "$PUBKEY2" 5000

# akun2 -> default
thru --json transfer akun2 default 2500
```

Check both balances:

```bash
thru --json getbalance "YOUR_PUB_KEY"
thru --json getbalance "$PUBKEY2"
```

---

## 6. Install the RISC-V Toolchain & C SDK

Thru programs compile to RISC-V and run on the ThruVM.

```bash
sudo apt install -y libtinfo6
thru dev toolchain install   # ~1.1 GB
thru dev sdk install c
```

The toolchain goes to `~/.thru/sdk/toolchain/` and the SDK to `~/.thru/sdk/c/`.

---

## 7. Build and Deploy a Smart Contract

### Create the Project

```bash
mkdir -p ~/thru-projects && cd ~/thru-projects
thru dev init c hello-thru --path ~/thru-projects
cd hello-thru
```

### Compile

```bash
make -j
```

If everything works, you'll get `build/thruvm/bin/hello_thru_c.bin` (138 bytes).

### Deploy

```bash
thru --json program create hello-test build/thruvm/bin/hello_thru_c.bin
```

You get back two addresses:

- **Meta account** -- metadata about your program
- **Program account** -- the live executable on-chain

---

## 8. Building a Counter Program (with State)

This is a step up. The counter program creates accounts, stores a value, and lets you increment it.

```
counter/
-- GNUmakefile
-- examples/
   |-- Local.mk
   |-- tn_counter_program.h
   |-- tn_counter_program.c
```

### How It Works

The entry point reads the instruction data and routes based on instruction type:

- **CREATE (0):** Creates a new account with a state proof, sets it to writable, resizes it to hold a `u64`, and initializes the counter to 0.
- **INCREMENT (1):** Reads the current counter value, increments it by 1, and emits an event.

### Compile & Deploy

```bash
cd ~/thru-projects/counter
make -j
thru --json program create counter-prog build/thruvm/bin/tn_counter_program_c.bin
```

---

## 9. Create Your Own Token

Let's make a **GAZZ** token (6 decimals). You can use any name you want.

### Step 1: Generate a Seed

```bash
GAZZ_SEED=$(openssl rand -hex 32)
echo "GAZZ_SEED=$GAZZ_SEED"
```

### Step 2: Initialize the Mint

```bash
PUBKEY1="<YOUR_PUBKEY>"

thru --json token initialize-mint \
  "$PUBKEY1" \
  GAZZ \
  "$GAZZ_SEED" \
  --decimals 6
```

Grab the `mint_account` from the output.

### Step 3: Create a Token Account

```bash
GAZZ_ACCT_SEED=$(openssl rand -hex 32)

thru --json token initialize-account \
  "<YOUR_MINT_ADDRESS>" \
  "$PUBKEY1" \
  "$GAZZ_ACCT_SEED"
```

### Step 4: Mint Tokens

Mint 1,000 GAZZ (1,000 x 10^6 = 1,000,000,000 micro-units):

```bash
thru --json token mint-to \
  "<YOUR_MINT_ADDRESS>" \
  "<YOUR_TOKEN_ACCOUNT>" \
  "$PUBKEY1" \
  1000000000
```

### Step 5: Check Your Balance

```bash
thru --json token balance "<YOUR_TOKEN_ACCOUNT>"
```

### Make More Tokens

| Ticker | Decimals | Mint Command |
|--------|----------|-------------|
| LAMBO | 9 | Same flow, just change the ticker and amount |
| DOGE | 18 | Same flow, 18 decimals |

```bash
LAMBO_SEED=$(openssl rand -hex 32)
thru --json token initialize-mint "$PUBKEY1" LAMBO "$LAMBO_SEED" --decimals 9
```

---

## 10. Send Tokens Between Accounts

### Step 1: Create a Token Account for Your Recipient

```bash
RECIPIENT_SEED=$(openssl rand -hex 32)

thru --json token initialize-account \
  "<YOUR_MINT_ADDRESS>" \
  "$PUBKEY2" \
  "$RECIPIENT_SEED"
```

### Step 2: Transfer

```bash
thru --json token transfer \
  "<YOUR_TOKEN_ACCOUNT>" \
  "<DEST_TOKEN_ACCOUNT>" \
  500000000
```

That sends 500 GAZZ from account 1 to account 2.

### Step 3: Verify

```bash
thru --json token balance "<DEST_TOKEN_ACCOUNT>"
```

---

## 11. Burn Tokens

Burning removes tokens permanently.

```bash
# Burn 100 GAZZ
thru --json token burn \
  "<YOUR_TOKEN_ACCOUNT>" \
  "<YOUR_MINT_ADDRESS>" \
  "<YOUR_PUBKEY>" \
  100000000
```

**Other token commands:**

- `thru token freeze-account <ACCOUNT> <MINT> <AUTHORITY>` -- freeze (requires freeze authority on the mint)
- `thru token close-account <ACCOUNT> <DESTINATION> <AUTHORITY>` -- close and recover rent

---

## 12. Register Domain Names

Thru's name service is similar to ENS.

### Step 1: Create a Root

Use a unique name to avoid collisions:

```bash
ROOT_NAME="gazzland$(date +%s | tail -c 5)"
echo "ROOT_NAME=$ROOT_NAME"

thru --json nameservice init-root "$ROOT_NAME"
```

Save the `registrar_account` value.

### Step 2: Register Subdomains

```bash
REGISTRAR="<YOUR_REGISTRAR>"

# First subdomain
thru nameservice register-subdomain "max" "$REGISTRAR"

# Second subdomain
thru nameservice register-subdomain "ace" "$REGISTRAR"
```

Now you own `max.gazzland9881` and `ace.gazzland9881`.

> Heads up: if `--json` gives you a validation error, run the command without `--json` and it works fine.

---

## 13. Manage Domain Records

Records are key-value pairs attached to a domain.

### Add Records

```bash
DOMAIN_MAX="<YOUR_DOMAIN_ACCT>"

thru nameservice append-record "$DOMAIN_MAX" url "https://max.gazzland"
thru nameservice append-record "$DOMAIN_MAX" thru.pubkey "$PUBKEY1"
thru nameservice append-record "$DOMAIN_MAX" com.twitter "@max"
thru nameservice append-record "$DOMAIN_MAX" com.github "max-web3"
thru nameservice append-record "$DOMAIN_MAX" email "max@gazzland.xyz"
```

### List All Records

```bash
thru nameservice list-records "$DOMAIN_MAX"
```

### Resolve a Specific Key

```bash
thru nameservice resolve "$DOMAIN_MAX" --key url
thru nameservice resolve "$DOMAIN_MAX" --key com.twitter
```

### Delete a Record

```bash
thru --json nameservice delete-record "$DOMAIN_MAX" email
```

### Record Key Ideas

| Key | Example |
|-----|---------|
| `url` | `https://max.gazzland` |
| `thru.pubkey` | `taxw...` |
| `com.twitter` | `@max` |
| `com.github` | `max-web3` |
| `email` | `max@gazzland.xyz` |
| `ipfs` | `Qm...` |
| `avatar` | `https://...` |

---

## 14. Publish a Program ABI

ABI files describe your program's types on-chain. Anyone can read them from the explorer.

### Write an ABI YAML

```yaml
# counter.abi.yaml
id: counter-pack
info:
  title: Counter
  version: "1.0.0"
  license: MIT
types:
  CounterCreateArgs:
    fields:
      - name: instruction_type
        type: u32
      - name: account_index
        type: u16
      - name: counter_program_seed
        type: bytes32
      - name: proof_size
        type: u32
  CounterIncrementArgs:
    fields:
      - name: instruction_type
        type: u32
      - name: account_index
        type: u16
  CounterAccount:
    fields:
      - name: counter_value
        type: u64
```

### Analyze Before Publishing

```bash
thru abi analyze --files /path/to/counter.abi.yaml
```

### Publish On-Chain

```bash
thru abi account create counter-prog /path/to/counter.abi.yaml
```

### Inspect the Published ABI

```bash
thru abi account get <ABI_ACCOUNT_ADDRESS> --include-data
```

### Export to a File

```bash
thru abi account get <ABI_ACCOUNT_ADDRESS> --include-data --out ./downloaded.abi.yaml
```

### Make It Immutable

```bash
thru abi account finalize counter-prog
```

Once finalized, the ABI can't be changed.

### Upgrade Before Finalization

```bash
thru abi account upgrade counter-prog ./counter_v2.abi.yaml
```

**More ABI tools:**

| Command | What it does |
|---------|-------------|
| `thru abi reflect` | Decode binary data using ABI types |
| `thru abi flatten` | Merge multi-file ABI into one YAML |
| `thru abi bundle` | Create a JSON dependency manifest |
| `thru abi prep-for-publish` | Validate and inline for chain publishing |

---

## 15. Generate Client Code from ABI

```bash
# C code
thru abi codegen \
  --files /path/to/counter.abi.yaml \
  --language c \
  --output ./generated/c

# TypeScript code
thru abi codegen \
  --files /path/to/counter.abi.yaml \
  --language typescript \
  --output ./generated/ts
```

---

## 16. Use the Explorer API

The explorer at `https://scan.thru.org` has a REST API you can call directly.

### Account Info

```bash
curl -s "https://scan.thru.org/api/address/<YOUR_PUBKEY>?format=toon"
```

### Transaction History

```bash
curl -s "https://scan.thru.org/api/address/<YOUR_PUBKEY>/transactions?pageSize=10&format=json"
```

### Recent Blocks

```bash
curl -s "https://scan.thru.org/api/blocks/recent?limit=3&format=toon"
```

### Transaction Details

```bash
curl -s "https://scan.thru.org/api/tx/<YOUR_TX_SIG>?format=toon"
```

### Search

```bash
curl -s "https://scan.thru.org/api/search?q=<YOUR_PUBKEY>&format=json"
```

The explorer also has an MCP endpoint at `https://scan.thru.org/api/mcp` for AI coding agents.

---

## 17. Inspect Transactions

```bash
thru --json txn get "SIGNATURE"
thru txn debug "SIGNATURE"
```

**Common errors at a glance:**

| Code | Meaning |
|------|---------|
| -4 | VM_REVERT -- the program rejected the transaction |
| -15 | ACCOUNT_ALREADY_EXISTS -- can't create what's already there |
| -765 | VM error with a user-defined code (check the user code) |
| 1 / 7 | Insufficient token balance |
| 3 | Name service error (registrar not configured yet) |

---


## Quick Reference

```bash
# Setup
npm i -g thru
thru keys generate default
thru account create default

# Funding
thru faucet withdraw default 10000

# Transfer THRU
thru transfer default <PUBKEY> 5000

# Token creation
SEED=$(openssl rand -hex 32)
thru token initialize-mint <PUBKEY> MYTOKEN $SEED --decimals 6
thru token initialize-account <MINT> <PUBKEY> $(openssl rand -hex 32)
thru token mint-to <MINT> <TOKEN_ACCT> <PUBKEY> 1000000000

# Smart contract
thru dev toolchain install
thru dev sdk install c
make -j
thru program create seed ./build/bin/program.bin

# Domain
ROOT="mydomain$(date +%s | tail -c 5)"
thru nameservice init-root $ROOT
thru nameservice register-subdomain "alice" "<REGISTRAR>"
thru nameservice append-record "<DOMAIN>" url "https://alice.xyz"

# ABI
thru abi account create program-seed ./abi.yaml
thru abi account finalize program-seed
thru abi account get <ABI_ADDR> --include-data

# Explorer
curl -s "https://scan.thru.org/api/address/<ADDR>?format=toon"
```

---

> Thru Alphanet -- CLI v0.2.38+8eb269bd  
> RPC: https://rpc.alphanet.thru.org  
> Explorer: https://scan.thru.org 
