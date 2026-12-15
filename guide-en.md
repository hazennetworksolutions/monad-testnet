<div align="center">

# 🟣 Monad Testnet Full Node & Validator Setup Guide

**A complete guide to running a Monad testnet full node and registering as a validator**  
*RAID management, TrieDB preparation, snapshot import, service startup, and validator registration — step by step.*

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
> **Official Docs:** [docs.monad.xyz/node-ops](https://docs.monad.xyz/node-ops)

---

## Table of Contents

- [What Changed (v0.14.3 → v0.17.0)](#what-changed-v0143--v0170)
- [Hardware Requirements](#hardware-requirements)
- [Step 1 — System Verification](#step-1--system-verification)
- [Step 2 — System Update and Dependencies](#step-2--system-update-and-dependencies)
- [Step 3 — Verify Kernel Version](#step-3--verify-kernel-version)
- [Step 4 — Disable SMT (HyperThreading)](#step-4--disable-smt-hyperthreading)
- [Step 5 — CPU Performance Mode and File Descriptor Limits](#step-5--cpu-performance-mode-and-file-descriptor-limits)
- [Step 6 — Prepare the TrieDB Disk](#step-6--prepare-the-triedb-disk)
- [Step 7 — Install the Monad Packages](#step-7--install-the-monad-packages)
- [Step 8 — Create User and Directory Structure](#step-8--create-user-and-directory-structure)
- [Step 9 — Download Configuration Files](#step-9--download-configuration-files)
- [Step 10 — Generate Keystore Password](#step-10--generate-keystore-password)
- [Step 11 — Generate BLS and SECP Keystores](#step-11--generate-bls-and-secp-keystores)
- [Step 12 — Configure node.toml](#step-12--configure-nodetoml)
- [Step 13 — Remote Configuration URLs](#step-13--remote-configuration-urls)
- [Step 14 — Firewall Configuration](#step-14--firewall-configuration)
- [Step 15 — Set File Permissions](#step-15--set-file-permissions)
- [Step 16 — Format TrieDB](#step-16--format-triedb)
- [Step 17 — Import Snapshot](#step-17--import-snapshot-hard-reset)
- [Step 18 — Start the Node](#step-18--start-the-node)
- [Step 19 — Validator Registration](#step-19--validator-registration)
- [Step 20 — Update node.toml for Validator](#step-20--update-nodetoml-for-validator)
- [Step 21 — validator-info PR](#step-21--validator-info-pr)
- [Step 22 — Metrics for Monad Foundation](#step-22--metrics-for-monad-foundation)
- [Monitoring the Node](#monitoring-the-node)
- [Staying Updated](#staying-updated)

---

## What Changed (v0.14.3 → v0.17.0)

| Topic | Before (v0.14.3 guide) | Now (v0.17.0) |
|---|---|---|
| Packages | `monad` only | `monad` **+** `monad-services` (RPC moved to `monad-services`, binary `/usr/bin/monad-rpc`) |
| APT signing key | `pkg.category.xyz/keys/public-key.asc` | `bucket.monadinfra.com/config/category-labs-apt-key.asc` (rotated in v0.16.6) |
| Version pinning | `apt install -y monad` | `apt install -y monad=0.17.0 monad-services=0.1.0` + `apt-mark hold` |
| Name record | `--address IP:8000` | `--ip`, `--tcp-port 8000`, `--authenticated-udp-port 8001` (5 fields in `[peer_discovery]`) |
| UDP transport | UDP 8000 + 8001 | **Authenticated UDP only** — UDP 8001 must be open, UDP 8000 is no longer bound |
| TrieDB format | `systemctl start monad-mpt` | `monad-mpt --storage /dev/triedb --truncate --state-machine monad --yes` |
| Storage layout | Slot-encoded | Page-encoded (MIP-8 / `MONAD_TEN`, active on testnet since 12 Aug 2026) |
| Metrics | OTEL collector push | Native Prometheus endpoint on `9143/TCP` (enabled by default since v0.16.0); OTEL collector is deprecated |
| `node.toml` | — | `deterministic_raptorcast_rollout` key must **not** exist (node will not start) |

> Running an older node? See the [Operation Guide](operation-guide-EN.md#section-2--version-upgrade) before upgrading.

---

## Hardware Requirements

Requirements are the same for validators and full nodes, except bandwidth ([official page](https://docs.monad.xyz/node-ops/hardware-requirements)).

| Component | Minimum |
|---|---|
| Operating System | Ubuntu 24.04+ (bare-metal, NOT a VM / cloud instance) |
| CPU | 16 cores @ 4.5 GHz+ base clock (e.g. AMD Ryzen 9950X / 7950X, AMD EPYC 4584PX) |
| RAM | 32 GB+ |
| Disk 1 | 2 TB dedicated NVMe for TrieDB (no filesystem, no RAID) |
| Disk 2 | 500 GB NVMe for MonadBFT / OS |
| Disk type | PCIe Gen4x4 NVMe SSD or better (both disks) |
| Bandwidth | 300 Mbit/s (validators) / 100 Mbit/s (full nodes) |

> ⚠️ SMT/HyperThreading must be disabled.  
> ⚠️ The TrieDB disk must be a separate drive with no mounted filesystem and no RAID configured.  
> ℹ️ Official internal testing ranks Samsung 980/990 Pro and Samsung PM9A1 at the top; Nextorage SSDs are listed as known unreliable.

---

## Step 1 — System Verification

After SSH-ing into your server, verify the system meets requirements:

```bash
lsb_release -a          # Should be Ubuntu 24.04 or newer
uname -r                # Running kernel
lscpu | grep -E "Model name|CPU\(s\)|Thread|Socket|Core"
free -h                 # Minimum 32GB RAM
nvme list
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,MODEL
```

---

## Step 2 — System Update and Dependencies

```bash
apt update && apt upgrade -y
apt install -y curl nvme-cli aria2 jq rsync parted cpufrequtils mdadm
```

> `curl nvme-cli aria2 jq` are the official dependencies (`aria2` is required by the snapshot script). `rsync parted cpufrequtils mdadm` are used by the extra steps in this guide.

If the upgrade prints `Pending kernel upgrade!`, reboot:

```bash
reboot
```

---

## Step 3 — Verify Kernel Version

```bash
uname -r
```

Make sure you are running the latest kernel installed by `apt upgrade` (the official docs no longer list a specific minimum kernel version; earlier versions of this guide used `6.8.0-60` or higher).

---

## Step 4 — Disable SMT (HyperThreading)

Monad requires SMT to be disabled. The official recommendation is to disable it in the **BIOS**. If you have no BIOS access (e.g. some dedicated server providers), you can use the `nosmt` kernel parameter:

```bash
sed -i 's/GRUB_CMDLINE_LINUX_DEFAULT="\(.*\)"/GRUB_CMDLINE_LINUX_DEFAULT="\1 nosmt"/' /etc/default/grub
update-grub
reboot
```

Verify after reboot:

```bash
cat /sys/devices/system/cpu/smt/active   # Should output 0
nproc                                    # Should output 16 (for Ryzen 7950X/9950X)
```

---

## Step 5 — CPU Performance Mode and File Descriptor Limits

```bash
echo 'GOVERNOR="performance"' > /etc/default/cpufrequtils
systemctl restart cpufrequtils

echo "* soft nofile 65536" >> /etc/security/limits.conf
echo "* hard nofile 65536" >> /etc/security/limits.conf
```

---

## Step 6 — Prepare the TrieDB Disk

> ⚠️ Formatting the wrong drive will destroy your operating system! Proceed carefully.

### List available disks:

```bash
nvme list
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,MODEL
```

Look for a drive with **no mountpoints** (your OS drive shows `/`, `/boot` or swap). Set it as `TRIEDB_DRIVE`:

```bash
TRIEDB_DRIVE=/dev/nvme1n1   # CHANGE THIS TO YOUR NVME DRIVE
```

### If the disk is part of a RAID1 array, remove it first:

```bash
# Check RAID status
cat /proc/mdstat

# Remove disk from all arrays (example with nvme1n1)
mdadm /dev/md2 --fail /dev/nvme1n1p4 && mdadm /dev/md2 --remove /dev/nvme1n1p4
mdadm /dev/md0 --fail /dev/nvme1n1p2 && mdadm /dev/md0 --remove /dev/nvme1n1p2
mdadm /dev/md1 --fail /dev/nvme1n1p3 && mdadm /dev/md1 --remove /dev/nvme1n1p3

# Reboot if root partition is busy
reboot

# Wipe RAID metadata
mdadm --zero-superblock /dev/nvme1n1p2
mdadm --zero-superblock /dev/nvme1n1p3
mdadm --zero-superblock /dev/nvme1n1p4

# Wipe the entire disk
wipefs -a /dev/nvme1n1
```

> After a reboot, set `TRIEDB_DRIVE` again before continuing.

### Create partition:

```bash
parted $TRIEDB_DRIVE mklabel gpt
parted $TRIEDB_DRIVE mkpart triedb 0% 100%
```

### Create udev rule (Monad uses /dev/triedb symlink):

```bash
PARTUUID=$(lsblk -o PARTUUID $TRIEDB_DRIVE | tail -n 1)
echo "Disk PartUUID: ${PARTUUID}"

echo "ENV{ID_PART_ENTRY_UUID}==\"$PARTUUID\", MODE=\"0666\", SYMLINK+=\"triedb\"" \
  | tee /etc/udev/rules.d/99-triedb.rules

udevadm trigger
udevadm control --reload
udevadm settle

ls -l /dev/triedb   # Should point to nvme1n1p1
```

### Verify LBA format (must be 512 bytes):

```bash
nvme id-ns -H $TRIEDB_DRIVE | grep 'LBA Format' | grep 'in use'
```

Expected output: `Data Size: 512 bytes ... (in use)`  
If not, fix it and verify again:

```bash
nvme format --lbaf=0 $TRIEDB_DRIVE
nvme id-ns -H $TRIEDB_DRIVE | grep 'LBA Format' | grep 'in use'
```

---

## Step 7 — Install the Monad Packages

Configure the APT repository (the signing key was **rotated in v0.16.6** and is now served from `bucket.monadinfra.com`):

```bash
mkdir -p /etc/apt/keyrings

cat <<EOF > /etc/apt/sources.list.d/category-labs.sources
Types: deb
URIs: https://pkg.category.xyz/
Suites: noble
Components: main
Signed-By: /etc/apt/keyrings/category-labs.gpg
EOF

curl -fsSL https://bucket.monadinfra.com/config/category-labs-apt-key.asc \
  | gpg --dearmor --yes -o /etc/apt/keyrings/category-labs.gpg
```

Verify the key:

```bash
gpg --show-keys --with-fingerprint /etc/apt/keyrings/category-labs.gpg
```

Expected: `Category Labs APT Archive Signing Key (2026)` with fingerprint `7C42 CFAB 84AB B23B 5040  082C DE2D ABCA 749E 2B10`.

Install the `monad` and `monad-services` packages (from v0.17.0 the RPC server ships in `monad-services`) and hold them:

```bash
apt update
apt install -y monad=0.17.0 monad-services=0.1.0
apt-mark hold monad monad-services
```

> `apt-mark hold` prevents unattended `apt upgrade` runs from installing a version that has not been announced for the network.

Verify installation:

```bash
dpkg-query -W monad monad-services   # Expect: monad 0.17.0, monad-services 0.1.0
readlink -f /usr/local/bin/monad-rpc # Expect: /usr/bin/monad-rpc
```

> ℹ️ Installing `monad-services` enables and starts `monad-rpc`. On a node that will **not** serve RPC (most validators), run `systemctl disable --now monad-rpc`.

---

## Step 8 — Create User and Directory Structure

```bash
useradd -m -s /bin/bash monad

mkdir -p /home/monad/monad-bft/config \
         /home/monad/monad-bft/ledger \
         /home/monad/monad-bft/config/forkpoint \
         /home/monad/monad-bft/config/validators
```

---

## Step 9 — Download Configuration Files

**Full node:**

```bash
MF_BUCKET=https://bucket.monadinfra.com
curl -o /home/monad/.env $MF_BUCKET/config/testnet/latest/.env.example
curl -o /home/monad/monad-bft/config/node.toml $MF_BUCKET/config/testnet/latest/full-node-node.toml
```

**Validator** (use the validator template instead):

```bash
MF_BUCKET=https://bucket.monadinfra.com
curl -o /home/monad/.env $MF_BUCKET/config/testnet/latest/.env.example
curl -o /home/monad/monad-bft/config/node.toml $MF_BUCKET/config/testnet/latest/node.toml
```

---

## Step 10 — Generate Keystore Password

```bash
sed -i "s|^KEYSTORE_PASSWORD=$|KEYSTORE_PASSWORD='$(openssl rand -base64 32)'|" /home/monad/.env
source /home/monad/.env

mkdir -p /opt/monad/backup/
echo "Keystore password: ${KEYSTORE_PASSWORD}" > /opt/monad/backup/keystore-password-backup
```

---

## Step 11 — Generate BLS and SECP Keystores

```bash
bash <<'EOF'
set -e

source /home/monad/.env

if [[ -z "$KEYSTORE_PASSWORD" || \
      -f /home/monad/monad-bft/config/id-secp || \
      -f /home/monad/monad-bft/config/id-bls ]]; then
  echo "Skipping: missing KEYSTORE_PASSWORD or keys already exist."
  exit 1
fi

monad-keystore create \
  --key-type secp \
  --keystore-path /home/monad/monad-bft/config/id-secp \
  --password "${KEYSTORE_PASSWORD}" > /opt/monad/backup/secp-backup

monad-keystore create \
  --key-type bls \
  --keystore-path /home/monad/monad-bft/config/id-bls \
  --password "${KEYSTORE_PASSWORD}" > /opt/monad/backup/bls-backup

grep "public key" /opt/monad/backup/secp-backup /opt/monad/backup/bls-backup \
  | tee /home/monad/pubkey-secp-bls

echo "Success: New keystores generated"
EOF
```

> 🔐 **CRITICAL:** These files contain your node's private keys — anyone with access to them can take over your node identity. Back them up to an external location (password manager, secrets vault, encrypted offline drive). Without them you cannot recover your node identity or migrate your validator.
>
> | File | Location | Description |
> |---|---|---|
> | `id-secp` | `/home/monad/monad-bft/config/id-secp` | Node identity (SECP keystore) |
> | `id-bls` | `/home/monad/monad-bft/config/id-bls` | Validator signing (BLS keystore) |
> | `node.toml` | `/home/monad/monad-bft/config/node.toml` | Node configuration |
> | `keystore-password-backup` | `/opt/monad/backup/keystore-password-backup` | Keystore password |
> | `secp-backup` | `/opt/monad/backup/secp-backup` | SECP key backup (incl. IKM) |
> | `bls-backup` | `/opt/monad/backup/bls-backup` | BLS key backup (incl. IKM) |
>
> Download to your local machine:
> ```bash
> scp root@SERVER_IP:/home/monad/monad-bft/config/id-secp ./
> scp root@SERVER_IP:/home/monad/monad-bft/config/id-bls ./
> scp root@SERVER_IP:/home/monad/monad-bft/config/node.toml ./
> scp root@SERVER_IP:/opt/monad/backup/keystore-password-backup ./
> scp root@SERVER_IP:/opt/monad/backup/secp-backup ./
> scp root@SERVER_IP:/opt/monad/backup/bls-backup ./
> ```
>
> ⚠️ Never run the same keys on two machines at the same time.

---

## Step 12 — Configure node.toml

```bash
nano /home/monad/monad-bft/config/node.toml
```

Edit the following fields:

| Field | Value |
|---|---|
| `beneficiary` | `"0x0000000000000000000000000000000000000000"` (burn address for full nodes) |
| `node_name` | `"full_<PROVIDER>-<OPTIONAL_SUFFIX>"` (must be unique if you run multiple nodes) |

Also verify:
- `enable_client = true` under `[fullnode_raptorcast]`
- `expand_to_group = true` under `[statesync]`
- `[blocksync_override]` peers stay **empty** for public full nodes
- `deterministic_raptorcast_rollout` does **not** exist (v0.17.0 rejects it and the node will not start):

```bash
grep -n deterministic_raptorcast_rollout /home/monad/monad-bft/config/node.toml   # must print nothing
```

### Sign the Name Record

The name record is a signed record with your node's network address, used for peer discovery. Generate the signature (the `--address IP:PORT` flag was replaced in v0.15.2):

```bash
source /home/monad/.env
monad-sign-name-record \
  --ip $(curl -s4 ifconfig.me) \
  --tcp-port 8000 \
  --authenticated-udp-port 8001 \
  --keystore-path /home/monad/monad-bft/config/id-secp \
  --password "${KEYSTORE_PASSWORD}" \
  --self-record-seq-num 1
```

The command prints five lines. Copy them into the `[peer_discovery]` section of `node.toml`:

```toml
[peer_discovery]
self_address = "<SERVER_IP>"
self_tcp_port = 8000
self_record_seq_num = 1
self_auth_port = 8001
self_name_record_sig = "<SIGNATURE_OUTPUT>"
```

> Increase `--self-record-seq-num` by 1 every time the node moves to a new IP/server.

---

## Step 13 — Remote Configuration URLs

Since v0.12.1 the node fetches `forkpoint.toml` and `validators.toml` automatically on startup. The current `.env.example` already contains these lines — check, and add them only if missing:

```bash
grep -q REMOTE_VALIDATORS_URL /home/monad/.env || cat >> /home/monad/.env << 'EOF'
REMOTE_VALIDATORS_URL='https://bucket.monadinfra.com/validators/testnet/validators.toml'
REMOTE_FORKPOINT_URL='https://bucket.monadinfra.com/forkpoint/testnet/forkpoint.toml'
EOF
grep REMOTE_ /home/monad/.env
```

---

## Step 14 — Firewall Configuration

| Port | Protocol | Purpose |
|---|---|---|
| 8000 | TCP | Inter-node TCP traffic |
| 8001 | UDP | Authenticated UDP (raptorcast) — **mandatory since v0.17.0** |
| 8080 | TCP | `monad-rpc` (keep private unless you serve RPC) |
| 9143 | TCP | `monad-bft` Prometheus metrics (do not expose publicly) |

```bash
ufw allow ssh
ufw allow 8000
ufw allow 8001
ufw enable
ufw status
```

> ℹ️ From v0.17.0 the node no longer binds UDP 8000 (raptorcast uses only authenticated UDP 8001), so the old anti-spam rule `iptables -I INPUT -p udp --dport 8000 -m length --length 0:1400 -j DROP` has no effect on testnet anymore. It is only relevant for nodes still running a pre-v0.17.0 release.

---

## Step 15 — Set File Permissions

```bash
chown -R monad:monad /home/monad/
```

---

## Step 16 — Format TrieDB

```bash
monad-mpt --storage /dev/triedb --truncate --state-machine monad --yes
```

Expected output (abridged):

```
MPT database on storages:
          Capacity           Used      %  Path
           1.75 Tb      256.03 Mb  0.01%  "/dev/nvme1n1p1"
...
Active timelines:
     Primary:
        State machine kind: monad
        History: empty (no roots written yet)
```

> `State machine kind: monad` = page-encoded (post-MIP-8) database, which is what testnet uses.

---

## Step 17 — Import Snapshot (Hard Reset)

Enable the services first so they start automatically after a reboot:

```bash
systemctl enable monad-bft monad-execution monad-rpc
```

Stop services and clear runtime data:

```bash
bash /opt/monad/scripts/reset-workspace.sh
```

Download and import the latest snapshot (Monad Foundation provider):

```bash
MF_BUCKET=https://bucket.monadinfra.com
curl -sSL $MF_BUCKET/scripts/testnet/restore-from-snapshot.sh | bash
```

Alternative provider (Category Labs):

```bash
CL_BUCKET=https://pub-b0d0d7272c994851b4c8af22a766f571.r2.dev
curl -sSL $CL_BUCKET/scripts/testnet/restore_from_snapshot.sh | bash
```

On testnet this takes under ~5 minutes (it grows with the chain). Wait for:
```
Snapshot imported at block ID: XXXXXXXX
```

> ⚠️ Do not start services before the snapshot import finishes.

---

## Step 18 — Start the Node

```bash
systemctl start monad-bft monad-execution monad-rpc
```

> If this node will not serve RPC: `systemctl disable --now monad-rpc` and start only `monad-bft monad-execution`.

Verify all services are running:

```bash
systemctl status monad-bft monad-execution monad-rpc --no-pager -l
```

All started services should show `active (running)`. Check that authenticated UDP is bound:

```bash
ss -uln | grep -E ':800[01] '   # Expect only 8001
```

---

## Monitoring the Node

### Watch live block commits:

```bash
journalctl -u monad-bft -f --no-pager | grep "committed block"
```

### Block height via RPC (RPC starts listening on 8080 after statesync completes):

```bash
curl -s http://localhost:8080/ -X POST -H "Content-Type: application/json" \
  --data '{"method":"eth_blockNumber","params":[],"id":1,"jsonrpc":"2.0"}' \
  | jq -r '.result' | xargs printf "%d\n"
```

### Node status with `monad-status`:

```bash
curl -sSL https://bucket.monadinfra.com/scripts/monad-status.sh -o /usr/local/bin/monad-status
chmod +x /usr/local/bin/monad-status
monad-status
```

### Full logs:

```bash
journalctl -u monad-bft -f --no-pager
journalctl -u monad-execution -f --no-pager
journalctl -u monad-rpc -f --no-pager
```

### Service management:

```bash
# Restart services
systemctl restart monad-bft monad-execution monad-rpc

# Stop services
systemctl stop monad-bft monad-execution monad-rpc

# Check status
systemctl status monad-bft monad-execution monad-rpc
```

---

## Staying Updated

- Telegram: [Monad Node Announcements](https://t.me/MonadNodeAnnouncements)
- Discord: [Monad Developer Discord](https://discord.gg/monaddev) — `#mainnet-fullnode-announcements` (full nodes), `#mainnet-validator-announcements` (validators)
- Email: sent to the address associated with your validator registration
- Monad Foundation announcements are **GPG-signed** — verify them with the keys in [monad-crypto/mf-nodeops-comms](https://github.com/monad-crypto/mf-nodeops-comms)
- Upgrade instructions: [docs.monad.xyz/node-ops/upgrade-instructions](https://docs.monad.xyz/node-ops/upgrade-instructions)
- Current network versions (JSON): [docs.monad.xyz/networks.json](https://docs.monad.xyz/networks.json)

> ⚠️ Do not upgrade to a new release until it is officially announced for your network.

---

## Step 19 — Validator Registration

> Registering a validator is permissionless. Foundation delegation is handled separately through the [Validator Delegation Program (VDP)](https://monad.xyz/validators/program), which requires a track record on Monad Testnet (check the program page for the current testnet operation requirement).

### Requirements
- Full node running and **synced to the network tip**
- At least **100,000 MON** (`MIN_VALIDATE_STAKE`) as self-stake in the funded address, plus gas
- To become **active**, the validator also needs a total stake of at least **10,000,000 MON** (`ACTIVE_VALIDATOR_STAKE`) and must rank in the top **200** by stake (`ACTIVE_VALSET_SIZE`). It becomes active in the next epoch once all conditions are met.

### Install staking-sdk-cli

```bash
apt install -y python3-venv git
git clone https://github.com/monad-developers/staking-sdk-cli.git
cd staking-sdk-cli
python3 -m venv cli-venv
source cli-venv/bin/activate
pip install .
cp staking-cli/config.toml.example config.toml
```

### Edit config.toml

The example config already targets testnet (`chain_id = 10143`, `rpc_url = "https://rpc-testnet.monadinfra.com"`).

```bash
nano config.toml
```

Choose one signing method:
- **Recommended:** a Ledger hardware wallet (`type = "ledger"`, blind signing enabled in the Ethereum app)
- Or export the key as an environment variable instead of writing it to disk: `export FUNDED_ADDRESS_PRIVATE_KEY=...`
- Or set `funded_address_private_key` in `config.toml` — **without** the `0x` prefix (per the official example)

> ⚠️ Keep `config.toml` private, never commit it, and delete the key from disk after registration.

### Extract Node Private Keys

> ⚠️ Do NOT use keys from backup files — keystore formats changed across upgrades. Recover them from the keystore and verify the derived public keys:

```bash
source /home/monad/.env
monad-keystore recover --password "$KEYSTORE_PASSWORD" \
  --keystore-path /home/monad/monad-bft/config/id-secp --key-type secp

monad-keystore recover --password "$KEYSTORE_PASSWORD" \
  --keystore-path /home/monad/monad-bft/config/id-bls --key-type bls
```

### Run add-validator

**TUI mode:**

```bash
python staking-cli/main.py tui
```

1. Select `1` (Add Validator)
2. Fill in SECP private key, BLS private key, amount (`100000`) and the authorized address
3. Verify that the **derived public keys** match your actual keys (`/home/monad/pubkey-secp-bls`)
4. Confirm with `y`

**CLI mode:**

```bash
python staking-cli/main.py add-validator \
  --secp-privkey "${SECP_PRIVATE_KEY}" \
  --bls-privkey "${BLS_PRIVATE_KEY}" \
  --auth-address "${AUTH_ADDRESS}" \
  --amount 100_000
```

> The **authorized address** controls validator operations on-chain and can differ from the funded address. VDP requires the authorized address to be a cold-storage device (or a 2/3+ multisig); hot wallets are not eligible.

Successful output:
```
Tx status: 1
Validator Created! ID: <VALIDATOR_ID>
```

`Tx status: 0` means the transaction failed — see the [onboarding troubleshooting](https://github.com/monad-developers/staking-sdk-cli/blob/main/docs/validator-onboarding.md#troubleshooting).

### Verify

```bash
python staking-cli/main.py query validator-set --type execution --config-path config.toml | grep <SECP_PUBLIC_KEY>
python staking-cli/main.py query validator --validator-id <VALIDATOR_ID> --config-path config.toml
```

---

## Step 20 — Update node.toml for Validator

Make sure the node uses the **validator** `node.toml` template (Step 9). Then:

```bash
nano /home/monad/monad-bft/config/node.toml
```

```toml
beneficiary = "0x<VALIDATOR_REWARDS_ADDRESS>"
node_name = "<PROVIDER>-<OPTIONAL_SUFFIX>"   # optional: drop the full_ prefix, keep it unique
```

Save and restart services:

```bash
systemctl restart monad-bft monad-execution
```

> Validators usually do not serve public RPC: `systemctl disable --now monad-rpc`. VDP rules also forbid serving external RPCs (bridges etc.) from a validator — use a separate full node for that.

---

## Step 21 — validator-info PR

Publish your validator details in [monad-developers/validator-info](https://github.com/monad-developers/validator-info):

1. **Fork** the repository and rebase on `main`
2. Create `testnet/<SECP_PUBLIC_KEY>.json` (the file name must match the `secp` field):

```json
{
  "id": <YOUR_VALIDATOR_ID>,
  "name": "<YOUR_NODE_NAME>",
  "secp": "<YOUR_SECP_PUBLIC_KEY>",
  "bls": "<YOUR_BLS_PUBLIC_KEY>",
  "website": "https://your-website.com",
  "description": "Your description here",
  "logo": "https://raw.githubusercontent.com/your-repo/logo/main/logo.png",
  "x": "https://x.com/your_x_handle",
  "registration_date": "YYYY-MM-DD",
  "decommissioned": false,
  "vdp": false
}
```

> Required fields: `id`, `name`, `secp`, `bls`, `website`, `description`, `x`, `registration_date`, `decommissioned`, `vdp`. Optional: `logo`, `metrics_address`, `metrics_port` (only if your metrics endpoint is not on the discovered IP / port 9143).

3. Commit, open a pull request and make sure the GitHub checks pass
4. Share the PR link in the designated Discord channel

> ⚠️ PRs that are not shared via Discord will not be reviewed.

---

## Step 22 — Metrics for Monad Foundation

The Monad Foundation monitors every validator on mainnet and testnet and publishes the results: [testnet.json](https://bucket.monadinfra.com/validator-data/testnet.json).

- Since v0.16.0 `monad-bft` exposes a **native Prometheus endpoint** on `9143/TCP` (`[metrics]` section in `node.toml`, enabled by default):

```bash
curl -s http://127.0.0.1:9143/metrics | head
```

- Collecting metrics through the **OTEL collector is deprecated**. Do not expose `9143` publicly; allow only the Monad Foundation monitoring source IP as described in the official [Prometheus Metrics Migration](https://docs.monad.xyz/node-ops/upgrade-instructions/prometheus-metrics-migration) page — apply it when the Foundation announces it:

```bash
ufw insert 1 allow proto tcp from <MF_MONITORING_IP> to any port 9143 comment 'Monad Foundation monitoring'
ufw deny 9143 comment 'Block public access to metrics port'
ufw status numbered
```

> If your node was set up with the older OTEL push script (`otel-validator-setup.sh`), plan to move to the native endpoint; the official docs mark the OTEL collector path as deprecated.

---

## About the Author

This guide was prepared by **Hazen Network Solutions**.  
🌐 [hazennetworksolutions.com](https://hazennetworksolutions.com)
