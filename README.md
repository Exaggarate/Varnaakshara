<div align="center">

<img src="favicon-256.png" alt="Varnaakshara" width="80">

# Varnaakshara

**Type in 12 Indian scripts using English transliteration.**<br>
Free, open-source, system-wide IME for Windows.

[![Release](https://img.shields.io/github/v/release/Exaggarate/Varnaakshara?color=ea580c&style=flat-square)](https://github.com/Exaggarate/Varnaakshara/releases)
[![Downloads](https://img.shields.io/github/downloads/Exaggarate/Varnaakshara/total?color=22c55e&style=flat-square)](https://github.com/Exaggarate/Varnaakshara/releases)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)
[![Website](https://img.shields.io/badge/website-varnaakshara.com-ea580c?style=flat-square)](https://varnaakshara.com)

[**Download**](https://github.com/Exaggarate/Varnaakshara/releases/download/v1.4.0/Varnaakshara_Setup_v1.4.0.exe) · [**Website**](https://varnaakshara.com) · [**How to Type**](https://varnaakshara.com/how-to-type.html) · [**Changelog**](https://varnaakshara.com/changelog.html)

<br>

<img src="demo.svg" alt="Varnaakshara Demo — type English, get Indian script" width="700">

</div>

---

## What is Varnaakshara?

Varnaakshara (वर्णाक्षर — "the essence of script") is a Windows IME that converts English transliteration into native Indian scripts in real time. Type `namaste` → get `नमस्ते`. It works **system-wide** — in every app where you can type.

```
namaste    →  नमस्ते      (Hindi)
vanakkam   →  வணக்கம்     (Tamil)
namaskAra  →  ನಮಸ್ಕಾರ     (Kannada)
namaskAram →  నమస్కారం    (Telugu)
namaskar   →  নমস্কার     (Bengali)
```

## Features

- ⌨️ **System-wide** — works in every Windows app (Word, Chrome, WhatsApp, VS Code, everything)
- ✈️ **Works offline** — typing needs no internet and sends nothing anywhere; the only network call is an optional update check you can turn off in Settings
- ⚡ **Real-time** — instant keystroke-to-script conversion as you type
- 🪶 **Lightweight** — tiny footprint, no background services
- 🔒 **Private** — zero telemetry, zero analytics, your keystrokes never leave your machine
- 💡 **Smart suggestions** — learns from your typing over time (opt-in)
- 🎨 **Custom mappings** — define your own transliteration overrides
- 🕉️ **Vedic support** — svarita, anudatta, avagraha, Om symbol

## Supported Scripts

| Script | Languages | Example |
|--------|-----------|---------|
| Devanagari | Hindi, Marathi, Sanskrit, Nepali | नमस्ते |
| Kannada | Kannada | ನಮಸ್ಕಾರ |
| Tamil | Tamil | வணக்கம் |
| Telugu | Telugu | నమస్కారం |
| Malayalam | Malayalam | നമസ്കാരം |
| Bengali | Bengali | নমস্কার |
| Gujarati | Gujarati | નમસ્તે |
| Odia | Odia | ନମସ୍କାର |
| Gurmukhi | Punjabi | ਸਤ ਸ੍ਰੀ ਅਕਾਲ |
| Assamese | Assamese | নমস্কাৰ |

## Installation

1. Download [**Varnaakshara_Setup_v1.4.0.exe**](https://github.com/Exaggarate/Varnaakshara/releases/download/v1.4.0/Varnaakshara_Setup_v1.4.0.exe)
2. Run the installer (no admin required — installs to your user profile)
3. Press **F11** to activate, start typing

> **Note:** Windows SmartScreen may warn on first run — click "More info" → "Run anyway".

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `F11` or `F12` | Turn typing on or off (the key can be changed in Settings) |
| `Ctrl+1` to `Ctrl+0`, `Ctrl+-`, `Ctrl+=` | Switch to a specific language |
| `` Ctrl+` `` | Back to English typing |

## How It Works

Varnaakshara uses a greedy longest-match phonetic transliteration engine:

- **Lowercase** = standard consonants: `k` → क, `g` → ग, `t` → त
- **Uppercase** = retroflex/aspirated: `T` → ट, `D` → ड, `N` → ण
- **Double vowels** = long form: `aa` → आ, `ee` → ई, `oo` → ऊ
- **Consonant clusters** = conjuncts: `kka` → क्क, `shri` → श्री

Full reference: [varnaakshara.com/how-to-type.html](https://varnaakshara.com/how-to-type.html)

## Part of Bharatiya Vidya Digital Mission

Varnaakshara is part of the **Bharatiya Vidya Digital Mission** — making India's linguistic heritage accessible and usable in the digital age. Every script matters. Every language deserves first-class digital support.

## Contributing

Found a bug or want a feature? [Open an issue](https://github.com/Exaggarate/Varnaakshara/issues).

## Contact

📧 bharatiyavidyadigitalmission@gmail.com

## License

[Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) — free forever.
