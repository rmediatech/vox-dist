# 🎙️ Vox (`vox-dist`) — Official Distribution & Verification Hub

> **Sovereign Push-to-Talk Tactical Bridge, Real-Time Radar & Ephemeral Comms Suite**  
> *Zero cloud dependencies • Pure safe Rust • Musl static standalone binary • 100% Adversarial TDD Tested*

[![Release](https://img.shields.io/badge/Release-v0.4.0-brightgreen.svg)](https://github.com/rmediatech/vox-dist/releases/tag/v0.4.0)
[![Sovereign Lineage: 4E428019A109578B](https://img.shields.io/badge/lineage-4E428019A109578B-00e5ff.svg)](https://rmediatech.com)
[![Standard: SOVEREIGN-SIBLING-01](https://img.shields.io/badge/standard-SOVEREIGN--SIBLING--01-green.svg)](https://rmediatech.com)
[![Downloads](https://img.shields.io/badge/Downloads-rmediatech.com%2Fdownloads-blue.svg)](https://rmediatech.com/downloads)
[![Reality Crucible](https://img.shields.io/badge/Reality%20Crucible-31%2F31%20Passed%20(100%25)-brightgreen.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-blue.svg)](#)
[![Mobile APK](https://img.shields.io/badge/Android-Direct%20APK-brightgreen.svg)](https://rmediatech.com/downloads)
[![Provenance](https://img.shields.io/badge/Provenance-GPG%20Signed%20(SOVEREIGN--SIGN--01)-blueviolet.svg)](SOVEREIGN_RELEASE_KEY.asc)
[![Security Standard](https://img.shields.io/badge/security-AGY--RULE--SOVEREIGN-green.svg)](https://rmediatech.com)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)

<p align="center">
  <img src="assets/vox_emblem.svg" alt="Vox Sovereign Mathematical Emblem" width="180" />
</p>

---

## 🏛️ Overview

**Vox** is an enterprise-grade, zero-cloud tactical push-to-talk communications suite and real-time audio hub written in 100% safe Rust. Designed for lone operators, tactical responders, and privacy-conscious teams, Vox delivers instant sub-millisecond voice dispatch, ephemeral throwaway burner rooms, and zero digital footprints.

### Core Capabilities
* **Tactical Push-to-Talk (PTT)**: Hardware hotkey triggering with a smooth 150ms audio release tail and authentic Nextel-style audio cues.
* **Authoritative Ephemeral Burner Rooms**: 1-click throwaway rooms that exist strictly in volatile memory and automatically purge upon vacancy with zero database traces.
* **Flight-Recorder Telemetry HUD**: Real-time pilot-grade packet health telemetry with cryptographic SHA-256 session receipts compatible with `sovereign-ledger`.
* **Laser-Pointer Telestrator**: Interactive real-time cursor trails streamed over WebRTC DataChannels, allowing peers to collaboratively highlight and draw without screen-share lag.
* **Single Standalone Static Binary & Android APK**: Pure Musl static executable for servers/workstations, paired with a companion zero-cloud Android app.

---

## 📦 Binary Verification & Download

Verified standalone binaries and Android APKs are distributed directly through the **[RMediaTech Sovereign Binary Vault](https://rmediatech.com/downloads)**:

| Platform | Target | Type | Checksum (SHA-256) | Vault Download |
| :--- | :--- | :--- | :--- | :--- |
| **Linux (Standalone)** | `x86_64` | Standalone Binary | `1b83da685068ec47d4a424a8e36874f56e4c09d39a4f211831599c7c2294b6e6` | [Download (7.9 MB)](https://rmediatech.com/bin/vox) |
| **Windows (Standalone PE)** | `x86_64` | Standalone Binary | `4e979d1f79beafc47653a68820a0231245181407accec9d8c6710952ec79be8c` | [Download (11 MB)](https://rmediatech.com/bin/vox.exe) |
| **Android (APK)** | Universal | Mobile App | `47388a5e2e1be375f62984eadb6996b5ad82013bfe403964d406c7eba5adec1b` | [Download APK (11.7 MB)](https://rmediatech.com/downloads) |

> **Platform Scope:** Pre-compiled desktop binaries are provided for **Linux (`x86_64`)** and **Windows (`x86_64`)** only. **No pre-compiled macOS / OS X binaries exist.**

### Direct Download & Installation (Linux & Windows)
```bash
# Linux (x86_64)
curl -sSL https://github.com/rmediatech/vox-dist/releases/download/v0.4.0/vox-v0.4.0-linux-x86_64 -o vox
chmod +x vox
```

```powershell
# Windows (x86_64 Standalone PE — PowerShell)
Invoke-WebRequest -Uri "https://github.com/rmediatech/vox-dist/releases/download/v0.4.0/vox-v0.4.0-windows-x86_64.exe" -OutFile "vox.exe"
Get-FileHash .\vox.exe -Algorithm SHA256
```

### Cryptographic Provenance Verification (`SOVEREIGN-SIGN-01`)
All releases are cryptographically sealed by `Rick Walker (Sovereign Release Signing Key) <rick@rmediatech.com>` (Key ID: `4E428019A109578B`):

```bash
# Import Public Key & Verify Master Checksum Manifest
curl -sSL https://github.com/rmediatech/vox-dist/releases/download/v0.4.0/SOVEREIGN_RELEASE_KEY.asc | gpg --import
curl -sSL https://github.com/rmediatech/vox-dist/releases/download/v0.4.0/SHA256SUMS -o SHA256SUMS
curl -sSL https://github.com/rmediatech/vox-dist/releases/download/v0.4.0/SHA256SUMS.asc -o SHA256SUMS.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

---

## 🚀 Quickstart

### Linux
```bash
# Start standalone Vox communications hub
./vox serve --port 8080

# Join ephemeral tactical channel
./vox join --channel tactical-alpha

# Run self-check audit
./vox check
```

### Windows (PowerShell)
```powershell
# Start standalone Vox communications hub
.\vox.exe serve --port 8080

# Join ephemeral tactical channel
.\vox.exe join --channel tactical-alpha

# Run self-check audit
.\vox.exe check
```

---

## 🏛️ Mythological Lineage: Vox & The Sovereign Spoken Word

* **The Classical Resonance**: In Latin antiquity, **Vox** signified not merely sound, but the living, authoritative human voice—the irrevocable declaration of intent, command, and truth spoken directly from citizen to citizen without intermediaries or censors.
* **Sovereign Architectural Role**: In our software fleet, **`vox`** provides the real-time tactical communications backbone. It bypasses corporate VoIP surveillance, proprietary PBX platforms, and per-minute carrier extortion, delivering hardware hotkey PTT, spatial radar coordinates, and ephemeral burner channels directly over private encrypted WebRTC / WebSocket channels.

---

## 🤝 Universal Sovereign Sibling Bloodline (`SOVEREIGN-SIBLING-01`)

Every compiled `vox` release binary and Android APK embeds the immutable Sovereign Lineage Watermark (`4E428019A109578B`) and canary token preimage. When Vox nodes and mobile operators connect to Citadel relays (`phylax`, `propylea`, `vigil`, `optic`):

* **Privileged Tactical Comms**: Sibling clients execute a constant-time HMAC-SHA256 handshake ($\le 60$s anti-replay window) to unlock zero-jitter audio pipes and unthrottled SFU data channels.
* **Autonomous Fleet Governance**: Governed locally and across nodes via [`sovereign-sibling`](../sovereign-sibling) and the `sibling` CLI for instant node authorization, quarantine, or revocation.

---

## 🧪 The Tri-Dimensional Reality Crucible (`SOVEREIGN-REALITY-3D-01`)

> *"A crucible is where raw metal enters the white-hot furnace to burn away every single impurity until only pure, unbreakable gold remains."*

We permanently reject superficial mocks. `vox` is tempered across a **Tri-Dimensional Reality Crucible**:

1. **Dimension 1: The Golden Path & Sub-Millisecond Voice Conformance**:
   - Sub-150ms audio release tail and low-latency PCM 48kHz audio buffers with zero perceived speech clipping.
   - Smooth multi-participant WebRTC SFU fanout without packet jitter or echo feedback.
2. **Dimension 2: The Adversarial Red Crucible (Eavesdropping & Replay Defense)**:
   - Evaluated against adversarial packet injection batteries, stale audio replay attacks, and memory inspection.
   - Ephemeral throwaway rooms strictly reside in volatile memory and vaporize with zero residual disk forensic traces upon room exit.
3. **Dimension 3: Ambient Environmental Chaos & Radio Physics**:
   - Resilient against abrupt cellular to Wi-Fi roaming drops, high UDP packet loss, burst network jitter, and dynamic audio device disconnection.

```bash
# Verify cryptographic provenance canary via Aletheia
$ aletheia scan /path/to/vox

# Verify detached OpenPGP signature
$ gpg --verify vox.asc vox
```

---

## 🛡️ License & Provenance

Dual-licensed under MIT OR Apache-2.0. Cryptographically sealed by Rick Walker (`4E428019A109578B`).
