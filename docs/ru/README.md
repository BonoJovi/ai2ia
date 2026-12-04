# ai2ia - AI to instruct AI

<div align="center">

**Инструмент для оптимизации промптов и параллельного сравнения ответов ИИ**

[![Version](https://img.shields.io/badge/Version-2.0.2-blue)](https://github.com/BonoJovi/ai2ia/releases)
[![Rust](https://img.shields.io/badge/Rust-1.70+-orange.svg)](https://www.rust-lang.org/)
[![Tauri](https://img.shields.io/badge/Tauri-v2-blue.svg)](https://tauri.app/)
[![License](https://img.shields.io/badge/License-MIT-green)](../../LICENSE)

**Напишите свою идею, позвольте ИИ превратить её в идеальный промпт, затем отправьте его сразу нескольким моделям ИИ —**

**сравните ответы бок о бок и выберите лучший!**

</div>

---

## Сообщение от разработчика

<div style="border: 3px solid #4a90e2; padding: 20px; margin: 20px 0; background-color: #f8f9fa; font-size: 1.1em;">

### Пользователям ai2ia

Спасибо за ваш интерес к ai2ia.
Я BonoJovi (Yoshihiro NAKAHARA), инициатор проекта.

**🎉 Мы выпустили v2.0.0! Все функции теперь бесплатны.**

**Основные возможности**:
- **Сравнение нескольких ИИ** — отправляйте промпты в OpenAI, Anthropic, Google AI и xAI одновременно и сравнивайте ответы в параллельных панелях
- **Оптимизация промптов** — автоматическая оптимизация промптов для каждой модели ИИ перед отправкой
- **Генерация промптов с помощью ИИ** — опишите свою идею приблизительно, и ИИ сгенерирует проработанный промпт
- **Перетаскивание панелей** — переупорядочивайте панели ответов ИИ перетаскиванием
- **Гибкая компоновка** — переключайтесь между 2, 3 или 4 столбцами
- **7 языков** — английский, японский, французский, итальянский, немецкий, русский, арабский (включая поддержку RTL)
- **Тёмная/светлая тема** — переключение между тёмным и светлым режимом
- **Безопасное хранение API-ключей** — API-ключи хранятся локально на вашей системе

**[Announcement] Мы ждём ваших отзывов!**
- Делитесь идеями в [Issues](https://github.com/BonoJovi/ai2ia/issues) или [Discussions](https://github.com/BonoJovi/ai2ia/discussions)!

**2026-03-28 (JST) Written by Yoshihiro NAKAHARA**

</div>

## Поддерживаемые провайдеры ИИ

| Провайдер | Модели |
|-----------|--------|
| OpenAI | GPT-6.2 Sol, GPT-6.2 Astra, GPT-6 Luna |
| Anthropic | Claude Sonnet 5.5, Claude Opus 5.5, Claude Fable 5.2, Claude Haiku 5.5 |
| Google AI | Gemini 3.8 Flash, Gemini 4 Argon, Gemini 3.5 Flash-Lite |
| xAI | Grok 4.7, Grok 4.3 |

## Требования

- [Rust](https://rustup.rs/) (последняя стабильная версия)
- [Node.js](https://nodejs.org/) (v18+)
- [pnpm](https://pnpm.io/)
- Системные зависимости для Tauri: см. [Требования Tauri](https://v2.tauri.app/start/prerequisites/)

## Сборка

```bash
# Установка зависимостей Node
pnpm install

# Разработка
pnpm tauri dev

# Продакшн-сборка
pnpm tauri build
```

## Структура проекта

```
ai2ia/
  src/              # Бэкенд на Rust
    main.rs         # Точка входа
    lib.rs          # Настройка приложения Tauri
    commands.rs     # Обработчики команд Tauri
    modules/
      ai_client.rs  # API-клиенты провайдеров ИИ
      api_keys.rs   # Управление API-ключами
  res/              # Фронтенд
    index.html      # Основной интерфейс
    index-ar.html   # Арабский (RTL) интерфейс
    css/            # Таблицы стилей
    js/             # JavaScript-модули
  scripts/          # Скрипты релиза
```

## Настройка

При первом запуске перейдите в **Настройки** и введите API-ключи для провайдеров, которых хотите использовать. Ключи безопасно хранятся в локальной директории данных.

## Лицензия

[MIT](../../LICENSE) - Copyright (c) 2026 Yoshihiro NAKAHARA
