# ai2ia - AI to instruct AI

<div align="center">

**Outil d'optimisation de prompts et de comparaison parallèle de réponses IA**

[![Version](https://img.shields.io/badge/Version-2.0.2-blue)](https://github.com/BonoJovi/ai2ia/releases)
[![Rust](https://img.shields.io/badge/Rust-1.70+-orange.svg)](https://www.rust-lang.org/)
[![Tauri](https://img.shields.io/badge/Tauri-v2-blue.svg)](https://tauri.app/)
[![License](https://img.shields.io/badge/License-MIT-green)](../../LICENSE)

**Écrivez votre idée, laissez l'IA l'optimiser en un prompt parfait, puis envoyez-le à plusieurs modèles d'IA en même temps —**

**comparez leurs réponses côte à côte et choisissez la meilleure !**

</div>

---

## Message du développeur

<div style="border: 3px solid #4a90e2; padding: 20px; margin: 20px 0; background-color: #f8f9fa; font-size: 1.1em;">

### Aux utilisateurs d'ai2ia

Merci de votre intérêt pour ai2ia.
Je suis BonoJovi (Yoshihiro NAKAHARA), l'initiateur du projet.

**🎉 Nous avons publié la v2.0.0 ! Toutes les fonctionnalités sont désormais gratuites.**

**Fonctionnalités principales** :
- **Comparaison multi-IA** - Envoyez des prompts à OpenAI, Anthropic, Google AI et xAI simultanément et comparez les réponses dans des panneaux parallèles
- **Optimisation de prompts** - Optimisez automatiquement vos prompts pour chaque modèle d'IA avant l'envoi
- **Génération de prompts par IA** - Décrivez votre idée approximativement et laissez l'IA générer un prompt élaboré
- **Panneaux glisser-déposer** - Réorganisez les panneaux de réponse IA par glisser-déposer
- **Mise en page flexible** - Basculez entre 2, 3 ou 4 colonnes
- **7 langues** - Anglais, japonais, français, italien, allemand, russe, arabe (support RTL inclus)
- **Thème sombre/clair** - Basculez entre le mode sombre et clair
- **Stockage sécurisé des clés API** - Les clés API sont stockées localement sur votre système

**[Announcement] Vos retours sont les bienvenus !**
- Partagez vos idées sur [Issues](https://github.com/BonoJovi/ai2ia/issues) ou [Discussions](https://github.com/BonoJovi/ai2ia/discussions) !

**2026-03-28 (JST) Written by Yoshihiro NAKAHARA**

</div>

## Fournisseurs d'IA supportés

| Fournisseur | Modèles |
|-------------|---------|
| OpenAI | GPT-6.2 Sol, GPT-6.2 Astra, GPT-6 Luna |
| Anthropic | Claude Sonnet 5.5, Claude Opus 5.5, Claude Fable 5.2, Claude Haiku 5.5 |
| Google AI | Gemini 3.8 Flash, Gemini 4 Argon, Gemini 3.5 Flash-Lite |
| xAI | Grok 4.7, Grok 4.3 |

## Prérequis

- [Rust](https://rustup.rs/) (dernière version stable)
- [Node.js](https://nodejs.org/) (v18+)
- [pnpm](https://pnpm.io/)
- Dépendances système pour Tauri : voir [Prérequis Tauri](https://v2.tauri.app/start/prerequisites/)

## Compilation

```bash
# Installer les dépendances Node
pnpm install

# Développement
pnpm tauri dev

# Build de production
pnpm tauri build
```

## Structure du projet

```
ai2ia/
  src/              # Backend Rust
    main.rs         # Point d'entrée
    lib.rs          # Configuration de l'app Tauri
    commands.rs     # Gestionnaires de commandes Tauri
    modules/
      ai_client.rs  # Clients API des fournisseurs d'IA
      api_keys.rs   # Gestion des clés API
  res/              # Frontend
    index.html      # Interface principale
    index-ar.html   # Interface arabe (RTL)
    css/            # Feuilles de style
    js/             # Modules JavaScript
  scripts/          # Scripts de release
```

## Configuration

Au premier lancement, allez dans **Paramètres** et entrez vos clés API pour les fournisseurs que vous souhaitez utiliser. Les clés sont stockées de manière sécurisée dans votre répertoire de données local.

## Licence

[MIT](../../LICENSE) - Copyright (c) 2026 Yoshihiro NAKAHARA
