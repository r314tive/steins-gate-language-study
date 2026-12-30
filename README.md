[![SGStudy by r314tive · Akihabara, STEINS;GATE](docs/assets/bbs.png)](https://r314tive.github.io/steins-gate-language-study/)

<p align="center">
  <a href="https://r314tive.github.io/steins-gate-language-study/">[ EN ]</a>
  <a href="https://r314tive.github.io/steins-gate-language-study/ru/">[ RU ]</a>
  <a href="https://r314tive.github.io/steins-gate-language-study/#ja">[ 日本語 ]</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/r314tive/steins-gate-language-study/releases/latest"><strong>[ Download Slim 1.5.0 ]</strong></a>
  <a href="GUIDE.en.md">[ Guide ]</a>
  <a href="https://github.com/r314tive/steins-gate-language-study/issues">[ Issues ]</a>
</p>

# SGStudy · STEINS;GATE Language Study

**Dual subtitles for STEINS;GATE on Steam.** Read Japanese and English together, add Russian or keep one language. Switch mid-line in the original dialogue box, even in fullscreen.

**Русификатор STEINS;GATE с двойными субтитрами.** Читайте «Врата Штейна» на русском, сверяйтесь с японским оригиналом или учите английский по репликам. [Как установить мод](#ru)

**Steam版『STEINS;GATE』で英語・ロシア語を学ぶ。** 気になるセリフだけ日本語の原文と比べたり、表現の解説を読んだりできます。[日本語での導入と使い方](https://r314tive.github.io/steins-gate-language-study/#ja)

**Steam guides** &nbsp; [English](https://steamcommunity.com/sharedfiles/filedetails/?id=3859409753) · [Русский](https://steamcommunity.com/sharedfiles/filedetails/?id=3859051453) · [日本語](https://steamcommunity.com/sharedfiles/filedetails/?id=3860665101)

[![Akihabara in SGStudy 1.2.1, with Japanese and hiragana above Russian and English. Open the interactive preview.](docs/assets/akiba-triple.webp)](https://r314tive.github.io/steins-gate-language-study/#preview)

> **秋葉原** &nbsp; · &nbsp; Notice the tense in this line. Japanese **見回した** and Russian **я огляделся** use the past tense. The official English line uses the present, **I scan the area**.

[Switch languages on the site](https://r314tive.github.io/steins-gate-language-study/#preview) · [Сменить языки в примере](https://r314tive.github.io/steins-gate-language-study/ru/#preview) · [27-second video](https://r314tive.github.io/steins-gate-language-study/#demo) · [Видео на русском](https://r314tive.github.io/steins-gate-language-study/ru/#demo)

## How to install the mod on Steam

1. Install the original [STEINS;GATE (2016)](https://store.steampowered.com/app/412830/) on Windows 10 or 11 x64. Close the game and keep Steam signed in. STEINS;GATE ELITE is unsupported.
2. Open [**SGStudy 1.5.0 Slim**](https://github.com/r314tive/steins-gate-language-study/releases/tag/v1.5.0). Under **Assets**, run `SGStudy-Setup-1.5.0-Slim.exe` (134.8 MB). Choose English and a **new, empty folder** outside the game and any previous SGStudy installation, such as `D:\SGStudySlim`.
3. Keep **Pretranslated corpus · recommended**. Choose whether to share media before you click **Prepare**. First setup needs internet for LunaHook and any missing Steam language packs.
4. Choose **Play** → **ゲームスタート**. For fullscreen, first select **画面設定 → フルスクリーン → 決定** in the launcher. Next time, open **SG Language Study Slim 1.5** with Steam running.

**Russian interface.** Select **Play in Russian (menus, dialogue, phone and backlog)** for Russian-only play. To keep your preferred dialogue languages, enable **Russian menus, phone and backlog without OCR** during preparation. This covers the [phone](docs/assets/phone-ru.png), email replies, the [F2 backlog](docs/assets/backlog-ru.png), the [side menu](docs/assets/sidebar-ru.png), settings, help and 224 glossary entries. The external launcher and some artwork remain Japanese.

Press **1** for the side menu, **F2** for the game's own backlog or **Z** for the phone when the story allows it. Open a new message as soon as the envelope appears. Use the up and down arrows to pick a blue underlined phrase and **Enter** to reply. **Backspace** cancels a draft.

**Staying on Slim 1.3.1 or 1.3.2?** Use the [standalone menu add-on](https://github.com/r314tive/steins-gate-language-study/releases/download/v1.5.0/SGStudy-Menu-RU-1.3.x-retry.zip) in a prepared installation. Close the game, launcher and mod. Extract the entire `SGStudy-Menu-RU` folder next to `Start Study.cmd` and run `Menu-RU.cmd` inside it. Use `Menu-Original.cmd` there before preparing the old version again or removing the add-on.

**Staying on Slim 1.4.0?** The [first-run fix](https://github.com/r314tive/steins-gate-language-study/releases/download/v1.5.0/SGStudy-Menu-1.4.0-retry.zip) helps if enabling Russian menus was interrupted. Check the original `menu_ru.py` against the SHA-256 in the archive's README and back it up before replacing it. Close the game, launcher and mod before making changes. Retry `Menu-RU.cmd` in the mod folder.

Both ZIPs address interrupted menu setup. Install **1.5.0** separately for the new phone, backlog and fonts. It already includes the recovery fix.

On the same NTFS volume as the Japanese Steam depot, Slim can share files through hard links. Avoid editing shared files. To keep a separate copy, clear **Share media with the Japanese Steam depot** before the first preparation. Allow about **9 GB** for an independent setup plus any missing Steam language packs.

Story translations are included. After setup you can read offline without downloading a language model.

You can keep older installations. Settings and saved phrases stay in their original folders.

## Features

<a id="how-to-enable-japanese-and-english-dual-subtitles"></a>

| What you want to do | Try this during dialogue |
| --- | --- |
| Read Japanese with English | In Standard mode press **Alt+0**, then **Alt+3**. Press **Alt+3** again to hide English. |
| Read Japanese with Russian | **Alt+0**, then **Alt+2**. Add English with **Alt+3**. |
| Fit three languages into the scene | **Alt+F1 → Layout → Smart** usually puts the first language on top and adjusts the two columns below. |
| Sound out a line | In Standard mode use **Alt+F11** for hiragana alongside a translation. **Alt+F1 → Pronunciation** adds romaji, Cyrillic or both. |
| Check a word or expression | **Alt+F6** opens readings, vocabulary and grammar in context. Try **通話口** in the [opening scene](GUIDE.en.md#try-the-opening-scene). |
| Learn English or Russian in Japanese | **Alt+F1** → **英語を学ぶ** or **ロシア語を学ぶ**. Hide Japanese with **Alt+1**. **Alt+F11** reveals the original for one line. |

[All seven language combinations](GUIDE.en.md#language-combinations) · [Screen layouts](https://r314tive.github.io/steins-gate-language-study/#features) · [FAQ](https://r314tive.github.io/steins-gate-language-study/#faq)

<a id="keyboard-shortcuts"></a>
<details>
<summary><strong>Keyboard shortcuts and a longer line in fullscreen</strong></summary>

| Shortcut | Action |
| --- | --- |
| Alt+0 | Restore Japanese dialogue |
| Alt+1 / Alt+2 / Alt+3 | Toggle Japanese, Russian or English |
| Alt+F8 | Cycle through seven combinations |
| Alt+F1 | Open or close study and layout settings |
| Alt+↑/↓ or Alt+←/→ | Select a setting or change its value |
| Alt+F2 | Switch between the native dialogue box and the compatibility panel |
| Alt+F5 / Alt+F6 | Open dialogue history or study notes |
| Mouse wheel | Scroll history or study notes |
| Alt+PgUp / Alt+PgDn | Scroll long text |
| Alt+F9 | Hide or restore the overlay |
| Alt+F10 / Alt+F7 | Read text in images with OCR or retry a translation with an optional model |
| Alt+F11 | Toggle hiragana in Standard mode or check one line in Japanese in either study mode |
| Alt+F12 | Save the phrase to `saved_phrases_v2.tsv` in the mod folder |

![A longer line in the original dialogue box with hiragana and two translations](docs/assets/trilingual.webp)

</details>

<a name="ru"></a>

## Как включить русский язык в STEINS;GATE

**[Просто играть на русском](RU.md)**

В 1.5.0 на русском доступны телефон, ответы на письма, форум, игровой журнал и все 12 пунктов бокового меню. Переработаны шрифты. Меню, подсветку, настройки, справку и 224 статьи словаря рисует сама игра. Для этих экранов OCR не требуется. Отдельный лаунчер и часть надписей на картинках остаются на японском.

[![Контакты на русском в телефоне Окабэ](docs/assets/phone-ru.png)](RU.md)

[Главное меню](docs/assets/menu-ru.png) · [Журнал F2](docs/assets/backlog-ru.png) · [Боковое меню](docs/assets/sidebar-ru.png) · [Как ответить на письмо](RU.md#как-ответить-на-письмо)

**Новая установка.** Установите оригинальную STEINS;GATE 2016 года в Steam на Windows 10 или 11 x64. Закройте игру и оставьте Steam запущенным. [Скачайте SGStudy 1.5.0 Slim](https://github.com/r314tive/steins-gate-language-study/releases/download/v1.5.0/SGStudy-Setup-1.5.0-Slim.exe) (134,8 МБ) и выберите новую пустую папку вне игры и старой установки.

На шаге дополнительных задач отметьте **«Просто играть на русском»**. В окне подготовки проверьте галочку **«Русское меню, телефон и журнал без OCR»**, оставьте **«Готовые переводы»** и нажмите **«Подготовить»**. Для многоязычных диалогов включите только галочку интерфейса при подготовке. Для первой подготовки нужен интернет. В дальнейшем используйте ярлык **SG Language Study Slim 1.5**.

**Для старых установок** есть [русское меню для Slim 1.3.1 и 1.3.2](https://github.com/r314tive/steins-gate-language-study/releases/download/v1.5.0/SGStudy-Menu-RU-1.3.x-retry.zip) и [исправление прерванного включения меню для 1.4.0](https://github.com/r314tive/steins-gate-language-study/releases/download/v1.5.0/SGStudy-Menu-1.4.0-retry.zip). В 1.5.0 оба исправления уже включены. [Инструкция для каждой версии и возврат к оригиналу](RU.md#патчи-для-предыдущих-версий).

Нажмите **«Играть» → ゲームスタート**. Для полного экрана сначала выберите **画面設定 → フルスクリーン → 決定**. На любой реплике в обычном режиме нажмите **Alt+0**, чтобы вернуть японские реплики. Дальше нажимайте сочетания по очереди.

| Что читать | Клавиши после Alt+0 |
| --- | --- |
| Только на русском | Alt+2 → Alt+1 |
| Японский и русский | Alt+2 |
| Японский и английский | Alt+3 |
| Английский и русский | Alt+2 → Alt+3 → Alt+1 |
| Все три языка | Alt+2 → Alt+3 |

**Откуда берётся русский текст?** В режимах RU, JP + RU и JP + RU + EN перевод сделан с японского. В паре EN + RU переведена сама английская реплика, поэтому формулировки могут отличаться.

**Alt+F8** переключает все семь сочетаний. **Alt+F6** открывает разбор фразы, **Alt+F5** — историю переводов SGStudy. Сам игровой журнал открывается по **F2**. Оба окна можно листать колёсиком. В обычном режиме **Alt+F11** показывает хирагану рядом с переводом. В меню **Alt+F1 → Произношение** можно выбрать латиницу, кириллицу или обе подсказки.

Для трёх языков попробуйте **Alt+F1 → Расположение → Умное**. Первый язык обычно остаётся сверху, ширина колонок под ним зависит от длины текста. **Alt+F2** переносит перевод в полосу под кадром.

Если хотите учить английский или русский с пояснениями на японском, в первой строке **Alt+F1** выберите **英語を学ぶ** или **ロシア語を学ぶ**. Закройте меню, скройте японский через **Alt+1** и нажмите **Alt+F11**, чтобы подсмотреть оригинал одной реплики. Для возврата в обычный режим выберите **通常**.

[Версию 1.2.2](https://github.com/r314tive/steins-gate-language-study/releases/tag/v1.2.2) можно оставить. Настройки и сохранённые фразы в Slim автоматически не переносятся.

[Установка](https://r314tive.github.io/steins-gate-language-study/ru/#install) · [Клавиши и режимы](https://r314tive.github.io/steins-gate-language-study/ru/#controls) · [Частые вопросы](https://r314tive.github.io/steins-gate-language-study/ru/#faq) · [Проверки](https://r314tive.github.io/steins-gate-language-study/ru/#qa)

## Translation and testing

SGStudy includes **81,811 unique entries** across JP → RU, JP → EN and EN → RU. It uses official English from your Steam copy where a line matches and translates unmatched lines from Japanese. The unofficial Russian text began as a machine translation by Hy-MT3 30B with scene context. An AI-assisted review against the Japanese script revised **20,968 entries** in 1.1.5.

**[1.5.0](https://github.com/r314tive/steins-gate-language-study/releases/tag/v1.5.0) · Russian phone and backlog** — In-game tests covered the phone, two different reply drafts and a sent message, all 12 side-menu selections and backlog scrolling in a 1280×720 window and 1920×1080 fullscreen. Navigation used test input. The supplied input module was present for the start screen and an Alt+F1 panel test using simulated commands and focus. Physical keyboard delivery and a full story replay remain untested in 1.5.0.

**[1.4.0](https://github.com/r314tive/steins-gate-language-study/releases/tag/v1.4.0) · Native Russian menus** — Tested in the game at 1280×720 and in 1920×1080 fullscreen. Menu navigation used a test input module. The bundled input module was checked at the initial Enter prompt. Physical Alt shortcuts in fullscreen remain unverified.

**[1.2.2](https://github.com/r314tive/steins-gate-language-study/releases/tag/v1.2.2) · Menus, phone and endings** — Dialogue translations now hide in menus. The Chapter 4 call prompt leaves the date and contacts visible. In two endings the last translation stays until you advance, then clears for the credits.

During 1.2.2 testing, all six endings appeared in the game's Clear List during fullscreen tests at 1920×1080. Both affected transitions were replayed after the fix. Separate layout tests covered 30,370 story entries at 1080p, 720p and 450p with the default three-language settings. The test upgrade from 1.2.1 preserved settings, layout, saved phrases and the translation cache. [Test notes](https://r314tive.github.io/steins-gate-language-study/#qa)

<details>
<summary><strong>Earlier releases · 1.1.2 through 1.2.1</strong></summary>

### [1.2.1](https://github.com/r314tive/steins-gate-language-study/releases/tag/v1.2.1) · Three-language layout

Smart layout adjusts the type size and column widths to fit a line. The update also fixed clipped letters and long English and Russian speaker names. One fullscreen run went from New Game through the credits and back to the title.

### [1.2.0](https://github.com/r314tive/steins-gate-language-study/releases/tag/v1.2.0) · Study with Japanese explanations

Japanese setup and two study modes were added. Of 30,370 story entries checked, 27,847 had at least one English study card and 28,335 had at least one Russian card. Automatic matches can be wrong.

### 1.1.7–1.1.9 · Readings and expressions

The study panel groups repeated words, shows phrases in context and scrolls with the mouse wheel. Version 1.1.9 uses all 614 reading annotations in the script and 126 line-specific corrections. Other readings are inferred.

### 1.1.6 · Fullscreen and shortcuts

SGStudy tracks the game window during startup and display changes and queues short Alt shortcuts. If the aspect ratio prevents reliable placement, the compatibility layout keeps the original text and places a translation strip below the scene.

### 1.1.5 · Russian story revision

The review covered 32,317 occurrences across 175 story files, including repeated scenes. Of 30,380 distinct entries, 20,968 changed. Edits addressed meaning, forms of address, recurring jokes and scientific terminology. Checks covered character names, formatting and semantic similarity in longer passages. A replay covered 34,080 script rows in seven modes. A clean installation and an upgrade from 1.1.4 passed offline and saved-data checks.

### 1.1.4 · Russian dialogue and special characters

Edits covered 854 Russian entries translated from Japanese and 186 from English, including wordplay, physics and forum bylines. The renderer expands special glyphs after lookup and uses forms such as `10^-24` where a font lacks superscripts. Checks covered 64 rendering cases, 34,080 script rows in seven modes, a clean installation and an upgrade from 1.1.3.

### 1.1.3 · Phone controls, dialogue and layout

Keypad instructions moved below the dial pad. Phone display codes stopped opening empty mail. The update revised 1,542 Russian entries, aligned character names and particle readings across panels and kept whole lines visible when scrolling.

A replay covered 34,080 unique rows across 190 script files in seven modes. All 238,560 controller checks passed. In-game tests covered 19 cases at 1920×1080, including long lines, study tools and restoring Japanese. Rendering tests covered six resolutions from 800×450 to 3840×2160. An upgrade from 1.1.2 preserved preferences, phrases and cached translations.

### 1.1.2 · Skip test

A separate run covered 107 scenes, reached one ending and returned to the title.

[All releases](https://github.com/r314tive/steins-gate-language-study/releases)

</details>

## Feedback and credits

<img src="docs/assets/icon.png" width="56" align="right" alt="SGStudy icon">

[Report a bug or suggest a translation](https://github.com/r314tive/steins-gate-language-study/issues). Please include the version, scene, language combination, resolution and screen mode. A spoiler-free screenshot helps. Steam Deck remains untested.

SGStudy is an independent fan project by [r314tive](https://github.com/r314tive). You need your own copy of the original game on Steam. The installer README includes credits and third-party notices. Game artwork, characters and assets belong to their respective rights holders.
