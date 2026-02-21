# Installing Claude Code on WSL2: A Troubleshooting Guide

## Overview

This document details the full process of installing Claude Code on WSL2 (Ubuntu 24.04 on Windows), including every problem encountered and how it was ultimately resolved. The root cause is a well-known WSL2 networking bug that corrupts large SSL/TLS transfers when using curl with OpenSSL.

---

## Environment

- **Host OS**: Windows 10 (MINGW64_NT-10.0-26200)
- **WSL Version**: WSL2
- **WSL Distro**: Ubuntu 24.04.2 LTS
- **Architecture**: x86_64 (GNU/Linux 6.6.87.2-microsoft-standard-WSL2)
- **OpenSSL**: 3.0.13
- **curl**: Using OpenSSL as its SSL backend
- **wget**: Using GnuTLS as its SSL backend

---

## The Problem

Running the official Claude Code install command in WSL2:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Fails with:

```
curl: (56) OpenSSL SSL_read: OpenSSL/3.0.13: error:0A000119:SSL
routines::decryption failed or bad record mac, errno 0
Download failed
```

This error means OpenSSL detected data corruption during an SSL transfer. The "MAC" (Message Authentication Code) is a checksum on each encrypted chunk — when the received data doesn't match the expected checksum, OpenSSL aborts the connection.

---

## Root Cause

WSL2 runs inside a lightweight Hyper-V virtual machine. Network traffic passes through a virtual network adapter (`vEthernet`). This virtualization layer can **corrupt packets** during large SSL/TLS transfers due to:

1. **MTU (Maximum Transmission Unit) mismatch** between the virtual adapter and the host network
2. **TCP segmentation offload bugs** in the virtual network stack
3. **Packet fragmentation** that damages SSL record boundaries

This is not specific to Claude Code. It affects **anything** using curl/OpenSSL in WSL2 for large transfers, including `apt update`, `pip install`, `docker pull`, etc.

### Why wget works but curl doesn't

On Ubuntu 24.04:
- **curl** uses **OpenSSL** as its SSL library — strict about corrupted records, immediately aborts
- **wget** uses **GnuTLS** as its SSL library — handles the same corruption more gracefully with retries

Same data, same network, different SSL libraries, different behavior.

### Known GitHub Issues

- [microsoft/WSL#4698](https://github.com/microsoft/WSL/issues/4698) — HTTPS connections failing in WSL2
- [microsoft/WSL#6264](https://github.com/microsoft/WSL/issues/6264) — MTU changes breaking WSL2 networking
- [microsoft/WSL#6771](https://github.com/microsoft/WSL/issues/6771) — vEthernet losing internet access
- [openssl/openssl#11727](https://github.com/openssl/openssl/issues/11727) — The underlying OpenSSL bug

---

## Failed Solutions (in order attempted)

### 1. Lowering MTU to 1350

```bash
sudo ip link set eth0 mtu 1350
```

**Result**: Small curl requests started working (e.g., `curl ... | head -3`), but large transfers still failed. The install script downloads a ~50MB binary, which is large enough to trigger the corruption.

### 2. Lowering MTU further to 1200

```bash
sudo ip link set eth0 mtu 1200
```

**Result**: Still failed. The corruption is not purely an MTU issue — it's related to how the Hyper-V virtual network stack handles TCP segmentation.

### 3. Updating OpenSSL and curl via apt

```bash
sudo apt update && sudo apt upgrade -y curl openssl ca-certificates
```

**Result**: `apt update` itself failed with "Hash Sum mismatch" errors — the same underlying network corruption was breaking apt's package index downloads. This confirmed the problem is system-wide, not curl-specific.

```
E: Failed to fetch http://archive.ubuntu.com/.../by-hash/SHA256/...
  Hash Sum mismatch
```

### 4. Disabling TCP offloading

```bash
sudo ethtool -K eth0 tx off rx off sg off tso off gso off gro off
```

**Result**: Still failed. In WSL2 the network adapter is fully virtual, so these offloading settings have minimal real effect.

---

## The Working Solution

### Step 1: Download the install script using wget

```bash
wget -qO /tmp/install.sh https://claude.ai/install.sh
```

wget uses GnuTLS (not OpenSSL) and handles the network corruption gracefully.

### Step 2: Force the script to use wget instead of curl

The install script supports both curl and wget, but prefers curl when available. Force it to skip curl:

```bash
sed -i 's/if command -v curl/if false/' /tmp/install.sh
```

### Step 3: Add --force flag to bypass the network check during setup

The install script downloads the Claude binary, then runs `claude install` which tries to phone home. That network call also uses a fetch library that fails on WSL2. The `--force` flag bypasses this check:

```bash
sed -i 's/"$binary_path" install/"$binary_path" install --force/' /tmp/install.sh
```

### Step 4: Run the patched script

```bash
bash /tmp/install.sh
```

**Result**:

```
Setting up Claude Code...

✔ Claude Code successfully installed!

  Version: 2.1.50
  Location: ~/.local/bin/claude

  Next: Run claude --help to get started

✅ Installation complete!
```

### All-in-one command

For anyone hitting the same issue, here's the complete fix as a copy-paste block:

```bash
wget -qO /tmp/install.sh https://claude.ai/install.sh
sed -i 's/if command -v curl/if false/' /tmp/install.sh
sed -i 's/"$binary_path" install/"$binary_path" install --force/' /tmp/install.sh
bash /tmp/install.sh
```

---

## Fixing the curl/OpenSSL Issue Permanently

While the wget workaround gets Claude installed, you may want to fix curl system-wide since many tools depend on it.

### Option A: Switch WSL2 to mirrored networking (Recommended)

Available on Windows 11 23H2+. This bypasses the virtual network adapter entirely and uses the host's network stack.

Create or edit `%USERPROFILE%\.wslconfig` on the **Windows side**:

```ini
[wsl2]
networkingMode=mirrored
```

Then restart WSL from PowerShell:

```powershell
wsl --shutdown
```

Reopen your WSL terminal — curl should now work because it's using the host's real network adapter.

### Option B: Rebuild curl with GnuTLS

Replace OpenSSL with GnuTLS as curl's SSL backend (same library wget uses):

```bash
sudo apt install -y libcurl4-gnutls-dev
sudo apt install -y curl/$(lsb_release -cs)
```

Note: This may not be straightforward on all Ubuntu versions and could cause dependency conflicts.

### Option C: Use a .wslconfig MTU override

In `%USERPROFILE%\.wslconfig`:

```ini
[wsl2]
networkingMode=nat
[network]
mtu=1200
```

This didn't work in our testing but has been reported to work for some users depending on their host network configuration (VPN, Wi-Fi driver, etc.).

---

## Background: Why Two Separate Installations?

Claude Code on Windows and Claude Code in WSL are **completely independent installations**:

| Environment | Install location | Method |
|---|---|---|
| Windows (Git Bash / PowerShell) | `C:\Users\<user>\.local\share\claude` | Native Windows installer |
| WSL (Ubuntu) | `~/.local/bin/claude` | Native Linux installer |

They don't share binaries, configs, or PATH entries. If you previously had Claude installed via `npm install -g @anthropic-ai/claude-code` on the Windows side, WSL may have been accessing it through Windows PATH inheritance. Removing the npm installation would break WSL access, requiring a separate WSL-native installation (which is what this guide covers).

---

## Summary

| Step | What | Why |
|---|---|---|
| Understand the error | OpenSSL detects packet corruption in WSL2's virtual network | Hyper-V vEthernet bug |
| MTU changes | Didn't help for large transfers | Problem is deeper than MTU |
| apt upgrade | apt itself was broken by the same bug | Confirmed system-wide issue |
| TCP offload disable | No effect in WSL2 | Virtual adapter ignores these |
| **wget workaround** | **Works** | GnuTLS handles corruption gracefully |
| **--force flag** | **Bypasses network check** | `claude install` fetch also fails |
| Permanent fix | Switch to mirrored networking | Avoids virtual adapter entirely |
