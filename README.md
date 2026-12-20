<img src="docs/assets/icon.png" width="84" align="right" alt="SGStudy icon">

# SGStudy · STEINS;GATE Language Study

A free Japanese, English and Russian study and translation mod for the **original STEINS;GATE visual novel** on Windows Steam (App 412830). Read two or three languages side by side, use Japanese reading aids and switch modes while the game is running.

[**Download the latest Windows installer**](https://github.com/r314tive/steins-gate-language-study/releases/latest) · [Project website](https://r314tive.github.io/steins-gate-language-study/) · [English guide](GUIDE.en.md) · [Руководство Steam (RU)](https://steamcommunity.com/sharedfiles/filedetails/?id=3859051453)

![Three-language dialogue in native fullscreen STEINS;GATE](docs/assets/trilingual.webp)

## Features

- **Seven live modes** · JP, RU, EN, JP+RU, JP+EN, EN+RU and JP+RU+EN.
- Direct Japanese→Russian, matched official English, direct Japanese→English for unmatched lines, and independent English→Russian translations.
- Native in-game dialogue rendering, full-frame fullscreen and adjustable text layout, font size, opacity, columns and expansion.
- Hiragana, Hepburn romanization, vocabulary and morphological analysis, dialogue history and saved phrases.
- Pretranslated offline corpus. No language model download is needed for normal story reading.

## Install

1. Install the original Windows Steam game (STEINS;GATE, App 412830).
2. Download the [latest installer](https://github.com/r314tive/steins-gate-language-study/releases/latest). Choose a separate folder for a new installation or select your existing mod folder to update.
3. Select English in Setup, keep **Pretranslated corpus · recommended**, and click **Prepare**.
4. Click **Play** and choose **ゲームスタート** in the Japanese launcher.

Preparation uses your licensed Japanese and English game files. Optional models are intended for rare OCR lines. The ordinary reading experience works offline after preparation. The Windows application requires no separate Python setup.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Alt+1 / Alt+2 / Alt+3 | Toggle Japanese, Russian, English |
| Alt+0 | Restore the original Japanese view |
| Alt+F8 | Cycle language combinations |
| Alt+F1 | Layout settings |
| Alt+↑/↓ / Alt+←/→ | Select a setting / change its value |
| Alt+F5 / Alt+F6 | Dialogue history / analysis |
| Alt+F9 | Hide or restore the mod |
| Alt+F10 / Alt+F11 | Manual OCR / hiragana |
| Alt+PgUp / Alt+PgDn | Scroll |
| Alt+F12 | Save phrase |

## Translation and testing

The base corpus contains **81,811 unique entries** across JP→RU, JP→EN and EN→RU. Hy-MT3 30B translated with scene context. Coverage, formatting, character names, terminology and semantic similarity for longer passages were checked.

### 1.1.3 · Phone controls, dialogue and layout

- The keypad instructions fit below the dial pad, clear of the handset, date and TIPS. Phone display codes no longer open empty mail.
- This update revises 1,542 Russian entries for dialogue context, character voice, grammar and terminology.
- Character names and particle pronunciations now use the same readings in the dialogue box and study view. Scrolling keeps whole lines visible.
- We replayed **34,080 unique script rows** through all seven language modes, covering 190 script files. All 238,560 controller checks passed.
- We tested 19 cases in the game at 1920×1080 fullscreen, including long dialogue, history, word analysis, scrolling and restoring the original Japanese view. The rendering tests also cover six resolutions from 800×450 to 3840×2160.
- The installer supports upgrading from 1.1.2 in the same mod folder. Study preferences, saved phrases and cached translations are preserved.

On 1.1.2 a separate skip test covered 107 scenes, reached one ending and returned to the title screen. Steam Deck and other STEINS;GATE editions remain untested.

## На русском

**SGStudy** позволяет читать оригинальную STEINS;GATE в японском, русском и английском языковых режимах, переключать их во время диалога, изучать хирагану и ромадзи, сохранять фразы и раскрывать разбор японского текста. Все основные переводы уже входят в установщик.

- [Скачать мод](https://github.com/r314tive/steins-gate-language-study/releases/latest)
- [Русскоязычный сайт](https://r314tive.github.io/steins-gate-language-study/ru/)
- [Руководство Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3859051453)

## Feedback and credits

Report issues in [GitHub Issues](https://github.com/r314tive/steins-gate-language-study/issues). A screenshot, scene, language mode, resolution and the release version are helpful.

SGStudy is an independent fan project by **r314tive**. A legally acquired copy of the original STEINS;GATE is required. The installer README contains credits and third-party component notices. Game artwork, characters and game assets belong to their respective rights holders.
