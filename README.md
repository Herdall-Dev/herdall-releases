# Herdall Releases

Official public binary releases, checksums, and issue tracker for **[Herdall](https://herdall.dev)** — see which of your coding agents is waiting on you, on your Mac, a Linux server and your phone.

## Install on macOS

### Option 1: Homebrew Cask (Recommended)

```bash
brew install --cask herdall-dev/tap/herdall
```

This installs **Herdall.app** (macOS menu bar app) and links the `herdall` CLI into your `PATH`.

### Option 2: Direct Download (Notarized DMG)

1. Download the latest `Herdall-<version>.dmg` from [GitHub Releases](https://github.com/Herdall-Dev/herdall-releases/releases/latest).
2. Open the DMG and drag **Herdall.app** into **Applications**.
3. Launch **Herdall** from Applications and follow the setup window to pick your agents and pair your phone.

## Install on Linux

```bash
curl -fsSL https://raw.githubusercontent.com/Herdall-Dev/herdall-releases/main/scripts/install-linux.sh | sh
```

Then follow the [Linux guide](https://herdall.dev/docs/linux-vps).

### Requirements

- **macOS 14 (Sonoma) or later** (Apple Silicon), or **Linux** (x86_64 or arm64)
- Companion apps: iOS 17+ / Android 10+ (API 29+)

### Verify Download Integrity

Every DMG is signed with an Apple Developer ID certificate, notarized by Apple, and published alongside its SHA-256 checksum:

```bash
shasum -a 256 -c Herdall-<version>.dmg.sha256
spctl --assess --type open --context context:primary-signature --verbose Herdall-<version>.dmg
```

## Privacy & Security

- **End-to-end encrypted:** live sessions, approvals and file previews are encrypted (`AES-256-GCM`) between your computer and your phone. iPhone alerts and Live Activities pass the relay and Apple as readable text; `herdall relay privacy on` hides the details.
- **No accounts, no analytics, no telemetry.**
- Read the full policy at [herdall.dev/privacy](https://herdall.dev/privacy).

## Support & Feedback

- Documentation & FAQ: [herdall.dev/support](https://herdall.dev/support)
- Bug reports & feature requests: [Open an Issue](https://github.com/Herdall-Dev/herdall-releases/issues) (include your macOS/mobile version and the output of `herdall doctor`).
