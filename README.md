<!-- umbrella-apple-hero -->
<div align="center">
  <img src="./.github/assets/hero.svg" alt="umbrella-island" width="100%" />
</div>

<br />
<!-- /umbrella-apple-hero -->

# ☂ Umbrella Island

Нативный десктопный компаньон в формате **Dynamic Island** для Windows 10/11 в экосистеме продуктов **Studio Umbrella** (`Tauri v2` + `Rust` + `React` + `Framer Motion`).

| | |
|---|---|
| **Зона** | Лаборатория |
| **Статус** | 🟢 Релиз `v0.2.1` · [CHANGELOG.md](./CHANGELOG.md) |
| **Релизы** | [github.com/studio-umbrella/umbrella-island-releases](https://github.com/studio-umbrella/umbrella-island-releases/releases/latest) |
| **Стек** | Tauri v2 · Rust (Win32 / GSMTC / CoreAudio / WASAPI) · React 19 + TypeScript · Framer Motion |
| **Обновления** | встроенный 1-click апдейтер через публичное зеркало `umbrella-island-releases` (`release`) |

## Возможности

- **Медиа и звук (GSMTC + CoreAudio):** мгновенное управление музыкой (`Яндекс Музыка`, `Spotify`, браузеры, `Telegram`), обложки в высоком разрешении, живой стерео-эквалайзер по цветам обложки и синхронизированные тексты песен (Live Lyrics).
- **ИИ-Хаб (Multi-Chat AI):** вкладки с несколькими чатами, прокрутка ленты диалогов, выделение и копирование кода/ответов в один клик, поддержка `Claude`, `DeepSeek`, `Gemini`, `ChatGPT`, `Ollama` и локальных агентов.
- **Вкладка «Контроль» (Дзен и фокус):** круглосуточное нативное спокойное радио 24/7 через прямой системный декодер `WASAPI` (`Lo-Fi`, `Jazz`, `Synth`, `Дзен`) + микшер аутентичных звуков природы (`Дождь`, `Гроза`, `Костёр`, `Ручей`, `Лес`, `Ночь`, `Океан`) с перцептивной логарифмической громкостью.
- **Вкладка «Девайсы» (Bluetooth · 2.4 GHz · Wi-Fi / LAN / VPN):** мгновенное нативное обнаружение подключённой периферии, ресиверов `2.4 GHz`, наушников, клавиатур, мышей и микрофонов с отображением заряда аккумулятора, уровня сигнала `Wi-Fi` / скорости `LAN`, статуса `VPN` и уведомлением о низком заряде.
- **Полка файлов (Drop Shelf) и Буфер обмена:** временная полка drag-and-drop в верхней части экрана, быстрые скриншоты (`Alt+Shift+P`) и умный журнал буфера обмена с пинами и точечным удалением.
- **Системный центр, мультимонитор и игры:** свободное перетаскивание островка мышью в любую точку экрана и между дисплеями (`Alt+Shift+M`) с магнитной центровкой, автоскрытие в полноэкранных играх, ручное скрытие (`Alt+H`), живая 60 FPS экранная пипетка HEX-цветов (`Alt+Shift+C`), режим «Не спать» (`Caffeine`) и встроенное автообновление в 1 клик по ветке `release` публичного зеркала `studio-umbrella/umbrella-island-releases`.

## Скачать

Актуальная портативная сборка (единый `.exe` без установки):
- [**Releases — Umbrella-Island-Portable.exe**](https://github.com/studio-umbrella/umbrella-island-releases/releases/latest)

## Автообновление

Исходный код репозитория `studio-umbrella/umbrella-island` закрыт (`private`), а в приложение жёстко вшит официальный публичный канал релизов `studio-umbrella/umbrella-island-releases` (ветка `release`). При выходе новой версии в ветке `release` GitHub Actions автоматически собирает `Umbrella-Island-Portable.exe`, публикует его в публичное зеркало `umbrella-island-releases`, а запущенные копии предлагают обновиться в один клик во вкладке **«ПК»**.

---

<div align="center">
  <sub><b>☂ STUDIO UMBRELLA</b> &nbsp;·&nbsp; DESIGNED FOR CLARITY. ENGINEERED TO ENDURE.</sub>
</div>
