<img src="docs/assets/icon.png" width="84" align="right" alt="SGStudy icon">

# SGStudy · STEINS;GATE Language Study

**Dual subtitles for STEINS;GATE on Steam.** Read the original visual novel in Japanese and English at the same time, add Russian or keep just one language. Switch during dialogue, see hiragana and look up words in fullscreen.

[**Download the Windows installer**](https://github.com/r314tive/steins-gate-language-study/releases/latest) · [Setup and controls](https://r314tive.github.io/steins-gate-language-study/) · [Steam guide (EN)](https://steamcommunity.com/sharedfiles/filedetails/?id=3859409753) · [GitHub guide](GUIDE.en.md)

**Русификатор STEINS;GATE для Steam с двойными субтитрами.** Читайте «Врата Штейна» на русском или вместе с японским оригиналом. Для изучения английского можно вывести английскую реплику и её перевод на русский.

[**Как установить русификатор**](https://r314tive.github.io/steins-gate-language-study/ru/#install) · [Режимы и клавиши](https://r314tive.github.io/steins-gate-language-study/ru/#controls) · [Руководство Steam (RU)](https://steamcommunity.com/sharedfiles/filedetails/?id=3859051453)

**27-second demo** · [Watch with English instructions](https://r314tive.github.io/steins-gate-language-study/#demo) · [Смотреть с русскими подсказками](https://r314tive.github.io/steins-gate-language-study/ru/#demo)

![Three-language dialogue in native fullscreen STEINS;GATE](docs/assets/trilingual.webp)

## Features

- **Seven live modes** · JP, RU, EN, JP+RU, JP+EN, EN+RU and JP+RU+EN.
- Direct Japanese→Russian, matched official English, direct Japanese→English for unmatched lines, and independent English→Russian translations.
- Native in-game dialogue rendering, full-frame fullscreen and adjustable text layout, font size, opacity, columns and expansion.
- Hiragana, Hepburn romanization, vocabulary and morphological analysis, dialogue history and saved phrases.
- Pretranslated offline corpus. No language model download is needed for normal story reading.

## How to install the mod on Steam

1. Install the original Windows Steam game (STEINS;GATE, App 412830).
2. Download the `.exe` file starting with `SGStudy-Setup` from **Assets** on the [latest release](https://github.com/r314tive/steins-gate-language-study/releases/latest). Run it and choose a separate folder for a new installation or select your existing mod folder to update.
3. Select English in Setup, keep **Pretranslated corpus · recommended**, and click **Prepare**.
4. Click **Play** and choose **ゲームスタート** in the Japanese launcher.

Preparation uses your licensed Japanese and English game files. Optional models are intended for rare OCR lines. The ordinary reading experience works offline after preparation. The Windows application requires no separate Python setup.

## How to enable Japanese and English dual subtitles

During dialogue, press **Alt+0** to start with Japanese alone, then **Alt+3** to add English. Use **Alt+F11** for hiragana while both languages are visible. Press **Alt+3** again to hide English and try reading the next line yourself.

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

### 1.1.6 · Fullscreen and shortcuts

- Start **SG Language Study → Play**. In the Japanese launcher choose **画面設定 → フルスクリーン → 決定 → ゲームスタート**. Press **Alt+F1** in the game to open or close layout settings. These controls also work in windowed mode.
- SGStudy keeps track of the game window during startup and display changes. Short Alt shortcuts are queued between controller updates. If the game cannot place dialogue reliably at the current aspect ratio, it keeps the original text and fits a translation strip below the scene. **Alt+F2** switches layouts manually.
- To update, close the game and SGStudy, install in your existing SGStudy folder and choose **Prepare**. Your preferences, saved phrases and translation cache carry over from 1.1.5.

### 1.1.5 · Russian story revision

- We checked dialogue and narration against the original Japanese across all branches, covering 32,317 appearances in 175 story files, including repeated scenes.
- Updated 20,968 entries. Changes include character voices, forms of address, wordplay, scientific terms and links between scenes. Use RU, JP + RU or JP + RU + EN to read the revised text. EN + RU uses the separate English-based translation.
- Replayed 34,080 unique script rows in seven modes. A clean installation and an upgrade from 1.1.4 passed checks for offline use, preferences and saved phrases.

### 1.1.4 · Russian dialogue and special characters

- Revised 854 Russian entries translated from Japanese and 186 translated from English. Changes include Daru’s wordplay, Kurisu’s explanations of physics, character voices and forum bylines.
- The dialogue renderer expands special Japanese glyphs and powers of ten after looking up a line. If your font lacks superscripts, the exponent appears in a form such as `10^-24`.
- Automated replay covered 34,080 script rows in seven modes. We also checked 64 rendering cases, a clean install and an upgrade from 1.1.3 with saved phrases, preferences and the translation cache.

### 1.1.3 · Phone controls, dialogue and layout

- The keypad instructions fit below the dial pad, clear of the handset, date and TIPS. Phone display codes no longer open empty mail.
- This update revises 1,542 Russian entries for dialogue context, character voice, grammar and terminology.
- Character names and particle pronunciations now use the same readings in the dialogue box and study view. Scrolling keeps whole lines visible.
- We replayed **34,080 unique script rows** through all seven language modes, covering 190 script files. All 238,560 controller checks passed.
- We tested 19 cases in the game at 1920×1080 fullscreen, including long dialogue, history, word analysis, scrolling and restoring the original Japanese view. The rendering tests also cover six resolutions from 800×450 to 3840×2160.
- The installer supports upgrading from 1.1.2 in the same mod folder. Study preferences, saved phrases and cached translations are preserved.

On 1.1.2 a separate skip test covered 107 scenes, reached one ending and returned to the title screen. Steam Deck and other STEINS;GATE editions remain untested.

## Как включить русский язык в STEINS;GATE

В 1.1.6 исправили пропуски горячих клавиш и восстановление связи с окном игры. Для полного экрана откройте **SG Language Study → Играть**, затем **画面設定 → フルスクリーン → 決定 → ゲームスタート**. В игре нажмите **Alt+F1** для проверки управления. **Alt+F2** переносит перевод в полосу под кадром. Это помогает, если пропорции экрана отличаются от 16∶9.

В 1.1.5 сверили реплики и авторский текст всех сюжетных веток с японским оригиналом. Внесли правки в 20 968 записей. Для чтения в новой редакции выбирайте RU, JP + RU или JP + RU + EN. Для обновления закройте игру и SGStudy, укажите установщику папку предыдущей версии мода и снова нажмите «Подготовить».

Для оригинальной новеллы в Steam (App 412830) под Windows x64 скачайте [установщик SGStudy](https://github.com/r314tive/steins-gate-language-study/releases/latest). В разделе **Assets** выберите файл с расширением `.exe`. Запустите его, выберите отдельную папку, оставьте «Готовые переводы» и нажмите «Подготовить». Нажмите «Играть», затем **ゲームスタート**.

На любой реплике начните с **Alt+0**. Эта команда возвращает исходный японский текст. Дальше нажимайте клавиши по очереди.

| Что читать | Клавиши после Alt+0 |
| --- | --- |
| Только на русском | Alt+2 → Alt+1 |
| Японский и русский | Alt+2 |
| Японский и английский | Alt+3 |
| Английский и русский | Alt+2 → Alt+3 → Alt+1 |
| Все три языка | Alt+2 → Alt+3 |

**Alt+F8** переключает все семь режимов. Для пар с японским **Alt+F11** показывает хирагану, **Alt+F6** открывает разбор фразы. В паре с японским русский перевод сделан с оригинала, а в паре с английским — с английской реплики.

[Скриншоты и настройки](https://r314tive.github.io/steins-gate-language-study/ru/) · [Частые вопросы](https://r314tive.github.io/steins-gate-language-study/ru/#faq) · [Руководство Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3859051453)

## Feedback and credits

Report issues in [GitHub Issues](https://github.com/r314tive/steins-gate-language-study/issues). A screenshot, scene, language mode, resolution and the release version are helpful.

SGStudy is an independent fan project by **r314tive**. A legally acquired copy of the original STEINS;GATE is required. The installer README contains credits and third-party component notices. Game artwork, characters and game assets belong to their respective rights holders.
