# FlowSpeak downloads and issues

FlowSpeak is a dictation app for Mac and Linux. Hold Ctrl, speak, let go, and the text appears where your cursor is. The speech recognition runs on your own computer.

- [Website, pricing and what it does](https://smolkapps.com/flowspeak/)
- [Setup and help](https://smolkapps.com/flowspeak/support/)
- [Privacy policy](https://smolkapps.com/flowspeak/privacy/)
- [Lost your key, or want to cancel?](https://smolkapps.com/flowspeak/recover/)

The first 25 dictations are free. After that it's $49 once, $9 a month or $69 a year, for up to three of your own computers, with a full refund within 30 days.

## Install

**Mac** (macOS 12 or later, Apple Silicon or Intel):

```bash
brew install --cask smolkapps/tap/flowspeak
```

or download the DMG from [Releases](https://github.com/smolkapps/flowspeak-releases/releases/latest). It is signed and notarized by Apple.

**Linux** (x86-64; Ubuntu 24.04, Debian 13, Fedora 39 or newer): download the `.tar.gz` from [Releases](https://github.com/smolkapps/flowspeak-releases/releases/latest), unpack it and run `./install.sh`. X11 works best. [What Wayland needs](https://smolkapps.com/flowspeak/support/#linux).

FlowSpeak takes about 45 MB on a Mac, plus a 141 MB speech model that it downloads the first time you open it.

## Check a download

`SHA256SUMS.txt` is attached to every release.

```bash
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

## Report a problem

[Open an issue](https://github.com/smolkapps/flowspeak-releases/issues/new/choose) with your operating system, the FlowSpeak version and what you did. Please leave out anything private from your logs. For license or payment questions, write to support@smolkapps.com.

© 2025 Smolk Apps
