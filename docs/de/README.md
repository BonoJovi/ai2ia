# ai2ia - AI to instruct AI

<div align="center">

**Werkzeug zur Prompt-Optimierung und parallelen Vergleich von KI-Antworten**

[![Version](https://img.shields.io/badge/Version-2.0.2-blue)](https://github.com/BonoJovi/ai2ia/releases)
[![Rust](https://img.shields.io/badge/Rust-1.70+-orange.svg)](https://www.rust-lang.org/)
[![Tauri](https://img.shields.io/badge/Tauri-v2-blue.svg)](https://tauri.app/)
[![License](https://img.shields.io/badge/License-MIT-green)](../../LICENSE)

**Schreiben Sie Ihre Idee, lassen Sie die KI daraus den perfekten Prompt erstellen und senden Sie ihn gleichzeitig an mehrere KI-Modelle —**

**vergleichen Sie die Antworten nebeneinander und wählen Sie die beste!**

</div>

---

## Nachricht vom Entwickler

<div style="border: 3px solid #4a90e2; padding: 20px; margin: 20px 0; background-color: #f8f9fa; font-size: 1.1em;">

### An die ai2ia-Nutzer

Vielen Dank für Ihr Interesse an ai2ia.
Ich bin BonoJovi (Yoshihiro NAKAHARA), der Projektinitiator.

**🎉 Wir haben v2.0.0 veröffentlicht! Alle Funktionen sind jetzt kostenlos.**

**Hauptfunktionen**:
- **Multi-KI-Vergleich** - Senden Sie Prompts gleichzeitig an OpenAI, Anthropic, Google AI und xAI und vergleichen Sie die Antworten in parallelen Panels
- **Prompt-Optimierung** - Optimieren Sie Ihre Prompts automatisch für jedes KI-Modell vor dem Senden
- **KI-Prompt-Generierung** - Beschreiben Sie Ihre Idee grob und lassen Sie die KI einen ausgearbeiteten Prompt generieren
- **Drag & Drop Panels** - Ordnen Sie die KI-Antwort-Panels per Drag & Drop neu an
- **Flexibles Layout** - Wechseln Sie zwischen 2, 3 oder 4 Spalten
- **7 Sprachen** - Englisch, Japanisch, Französisch, Italienisch, Deutsch, Russisch, Arabisch (einschließlich RTL-Unterstützung)
- **Dunkles/Helles Theme** - Wechseln Sie zwischen dunklem und hellem Modus
- **Sichere API-Schlüssel-Speicherung** - API-Schlüssel werden lokal auf Ihrem System gespeichert

**[Announcement] Ihr Feedback ist willkommen!**
- Teilen Sie Ihre Ideen auf [Issues](https://github.com/BonoJovi/ai2ia/issues) oder [Discussions](https://github.com/BonoJovi/ai2ia/discussions)!

**2026-03-28 (JST) Written by Yoshihiro NAKAHARA**

</div>

## Unterstützte KI-Anbieter

| Anbieter | Modelle |
|----------|---------|
| OpenAI | GPT-6.2 Sol, GPT-6.2 Astra, GPT-6 Luna |
| Anthropic | Claude Sonnet 5.5, Claude Opus 5.5, Claude Fable 5.2, Claude Haiku 5.5 |
| Google AI | Gemini 3.8 Flash, Gemini 4 Argon, Gemini 3.5 Flash-Lite |
| xAI | Grok 4.7, Grok 4.3 |

## Voraussetzungen

- [Rust](https://rustup.rs/) (neueste stabile Version)
- [Node.js](https://nodejs.org/) (v18+)
- [pnpm](https://pnpm.io/)
- Systemabhängigkeiten für Tauri: siehe [Tauri-Voraussetzungen](https://v2.tauri.app/start/prerequisites/)

## Kompilierung

```bash
# Node-Abhängigkeiten installieren
pnpm install

# Entwicklung
pnpm tauri dev

# Produktions-Build
pnpm tauri build
```

## Projektstruktur

```
ai2ia/
  src/              # Rust-Backend
    main.rs         # Einstiegspunkt
    lib.rs          # Tauri-App-Konfiguration
    commands.rs     # Tauri-Befehlshandler
    modules/
      ai_client.rs  # KI-Anbieter-API-Clients
      api_keys.rs   # API-Schlüssel-Verwaltung
  res/              # Frontend
    index.html      # Hauptoberfläche
    index-ar.html   # Arabische (RTL) Oberfläche
    css/            # Stylesheets
    js/             # JavaScript-Module
  scripts/          # Release-Skripte
```

## Konfiguration

Beim ersten Start gehen Sie zu **Einstellungen** und geben Sie Ihre API-Schlüssel für die gewünschten Anbieter ein. Die Schlüssel werden sicher in Ihrem lokalen Datenverzeichnis gespeichert.

## Lizenz

[MIT](../../LICENSE) - Copyright (c) 2026 Yoshihiro NAKAHARA
