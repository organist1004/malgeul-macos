# Malgeul for macOS (말글)

[한국어 README](README.ko.md)

Dictate anywhere on your Mac and get text back — transcribed by **your own server**, not a cloud service.

Malgeul for macOS is a menu-bar dictation client. Press a global shortcut (or click the menu-bar microphone), speak, and the transcribed text is pasted at your cursor. Transcription happens on the Malgeul server running on your own computer, reached over your private [Tailscale](https://tailscale.com) network. There is no developer server, no account, and no analytics.

## The Malgeul family

| Part | Repository |
| --- | --- |
| Server | [malgeul-server](https://github.com/organist1004/malgeul-server) |
| Android app | [malgeul](https://github.com/organist1004/malgeul) |
| iOS · iPadOS app | [malgeul-ios](https://github.com/organist1004/malgeul-ios) |
| **macOS app (this repository)** | [malgeul-macos](https://github.com/organist1004/malgeul-macos) |

## Download

**[Malgeul v1.0.0 (Build 19) — Releases](https://github.com/organist1004/malgeul-macos/releases/tag/v1.0.0-macos)**

- Signed with Developer ID and notarized by Apple.
- Asset: `Malgeul_v1.0.0_macOS.zip` · SHA-256 `f202b8040d9bf76ab23b2d984cfdfc46db9beabccc54b85a2f13e9b25181d04b`
- Unzip and move `Malgeul.app` to your Applications folder.

## Requirements

- Apple Silicon Mac, macOS 14 or later
- A [Malgeul server](https://github.com/organist1004/malgeul-server) running on a computer that stays on while you dictate (it can be this same Mac) — the app does not transcribe by itself
- Tailscale installed and signed in with the same account on this Mac and the server computer

## How it works

1. Press the global shortcut — **Control+Shift+Space** by default — anywhere, or click the microphone in the menu bar. A small floating panel shows recording has started.
2. Speak, then press the shortcut again (or click the panel) to stop and send.
3. The recording travels over your Tailscale network to your server, which transcribes it locally.
4. The text is pasted at the cursor (with Accessibility permission granted; otherwise it is copied to the clipboard so you can paste it yourself).

## Features

- One-flow dictation: record → transcribe → paste, without leaving the app you are typing in
- Custom words shared with the server, so hints registered on any device apply everywhere
- Transcription history kept in the app
- Diagnostic logs stay in the background — send them only when you choose, by share sheet, Telegram log bot, or email
- In-app release notices
- English and Korean UI, following your system language

## Source layout

- `Sources/` — the app source (Swift, AppKit)
- `Resources/` — icon set, entitlements, English/Korean strings
- `build_app.command` — assembles `Malgeul.app` from the source
- `README_설치안내.txt` — installation notes (Korean)

To distribute your own build, sign it with your own Developer ID certificate and notarize it.

## Privacy

- Audio is sent only to the server address you enter, over your own Tailscale network.
- No account, no analytics, no third-party transcription service.
- Transcription history stays on your Mac.

## License

MIT · Donationware. Malgeul is free to use; donations are voluntary.
