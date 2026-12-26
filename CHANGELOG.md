# Changelog

All notable changes to FlowSpeak releases are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.0] - 2026-12-26

**Voice commands (Mac and Linux), off until you turn them on.** In Settings, Dictation, switch on "Control this computer by voice". Then hold Ctrl and say "Open Calculator", "Close Firefox", "New tab", "Set volume to 50%" or "Search Google for train times". On a Mac, a phrase that fits the sentence you're writing is typed as usual.

**Names come out right on a Mac.** FlowSpeak looks at the names in the windows you can see and spells them the same way. When you correct a name, it remembers. Learned names are listed in Dictionary, where you can delete them or turn learning off. Everything stays on your computer.

**Also new**
- Email addresses, web addresses, IP addresses, colons and file names are written out properly when you say them.
- Control-Option-Command-V types your last dictation again, and Control-Option-Command-P pauses FlowSpeak (Mac).
- A new Overview page, and an option to save your recordings on your own computer.
- Cohere Transcribe 2 Nano, a second speech model that is quick on Intel Macs (503 MB, 14 languages).
- Another computer of yours can do the transcribing over Tailscale, with its own page in the app.

**Fixed**
- Holding Control and scrolling to zoom no longer starts or cancels a dictation.
- Dictating into the middle of a sentence keeps its capitals and punctuation right.
- Repeated numbers such as "10 0 0 12" keep all their digits.
- A locked keychain no longer makes dictation hang.

**What you need:** macOS 12 or later on Apple Silicon or Intel, or Linux x86-64 (Ubuntu 24.04, Debian 13, Fedora 39 or newer). The Linux download was last updated in 1.2.2, so it catches up on everything since.

## [1.0.0] - 2026-11-24

### Added
- **Liquid Glass Interface (Default):** Translucent Liquid Glass dashboard and floating recording HUD (`NSGlassEffectView` on macOS 26+ with `NSVisualEffectView` vibrancy back to macOS 12), automatic `Reduce Transparency` / high-contrast solid fallback, and an explicit **Interface Style** toggle (`Liquid Glass (Default)` / `Classic Solid`) in `Settings → Appearance`.
- **Local & Hybrid Speech Engines:** In-process static `whisper.cpp v1.9.5` with Apple Silicon Metal + Accelerate, Intel `x86_64` AVX2, Linux `x86_64`, plus optional Groq / OpenAI / OpenAI-compatible LAN API fallback.
- **Resumable Model Manager:** HTTP `Range` resumable Whisper GGML downloads with SHA-256 verification and automatic first-run `ggml-base.en.bin` onboarding.
- **Push-to-Talk Engine:** Hold `Ctrl` (Either / Left / Right), `Fn`/Globe, or Right `Option` with smart chord cancellation (`Ctrl+C`, `Ctrl+Click`), double-tap hands-free mode, and `Esc` abort.
- **Deterministic Cleanup, Spoken Formatting, Dictionary & Snippets:** Zero-latency filler removal, stutter cleanup, Apple-style spoken `new line` / `new paragraph` directives and context-aware URL/file-path slashes (`http://`, `Documents/Library/Caches/homebrew`) with prose guards, AX cursor-context **Smart Mid-Sentence Casing** (keeps opening words and post-comma words lowercase when continuing an unfinished sentence while protecting `I`, acronyms, Personal Dictionary terms, and detected proper nouns), Personal Dictionary & Voice Snippets, enhanced Ollama / API AI Polish prompt (`MaxTokens` scaling), and clipboard-preserving auto-paste.
- **Trial & Offline Pro Licensing:** 25 full free dictations followed by offline Ed25519 license activation (`FS-XXXX-XXXX-XXXX-XXXX`, up to 3 personal computers) hosted on `smolkapps.com/api/flowspeak/*`.
