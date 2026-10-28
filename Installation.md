# 📥 Installation

**[🇬🇧 English](Installation.md)** &nbsp;·&nbsp; **[🇪🇸 Español](Installation.es.md)**

## Prerequisites — Inco AI Splash Engine

Splash Monitor is a graphical monitor for [Inco AI's Splash](https://github.com/incoai/splash) local inference engine. Before installing Splash Monitor, you need Splash installed on your Mac:

```bash
# Add the official Inco AI tap and install Splash
brew install incoai/tap/splash
```

> 📋 **Splash engine requirements** (from [incoai/splash](https://github.com/incoai/splash)):
> - Mac with Apple Silicon **M3 or newer**
> - **macOS 26.4** (Tahoe) or later
> - **36 GB** of unified memory (48 GB or more recommended)
>
> Models are downloaded automatically on first use. See available models at [huggingface.co/incoai](https://huggingface.co/incoai).

## Option A — Homebrew Cask (Recommended)

The native macOS package manager method. When installed through Homebrew, macOS does not flag it with browser quarantine:

```bash
brew install --cask hometrix/tap/splash-monitor
```

> ⚠️ **Check which version the cask installs.** The tap cask is a separate file in `hometrix/homebrew-tap` and can lag behind this repository's releases. Verify with `brew info --cask splash-monitor`. If the cask is behind, use Option B or C, which always point at the latest release.

## Option B — 1-Line Quick Install (Terminal / Script)

The quickest method without tapping:

```bash
curl -fsSL https://raw.githubusercontent.com/Lancelotbronner/splash-app/main/scripts/install.sh | bash
```

> ⚡️ This script resolves the latest release, downloads the official DMG, **verifies its SHA-256 checksum** against the published `SHA256SUMS` file (aborting on mismatch), mounts it, installs to `/Applications`, and opens the app automatically. Pin a specific version with `SPLASH_MONITOR_TAG=<version>`.

## Option C — Manual DMG Download

1. **Download** the latest installer and its `SHA256SUMS` file from the [GitHub Releases page](https://github.com/hometrix/SplashMonitor/releases).

   ```bash
   shasum -a 256 -c SHA256SUMS   # must print "OK"
   ```

2. Double-click the downloaded `.dmg` and drag **Splash Monitor** to **Applications**.

> 🛡️ **If macOS shows: "Apple cannot verify that this app is free of malware..."**
> This is a standard Gatekeeper notice for independent open-source apps. To allow it:
> 1. Open **System Settings** on your Mac.
> 2. Go to **Privacy & Security** and scroll down to the **Security** section.
> 3. Click **"Open Anyway"**.
>
> *Or via Terminal (1 second):*
> ```bash
> xattr -d com.apple.quarantine ~/Downloads/SplashMonitor*.dmg
> ```
