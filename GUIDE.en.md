# STEINS;GATE Language Study — Japanese, English & Russian Translation Mod

**SGStudy** adds dual subtitles to the original STEINS;GATE visual novel on Steam. Read Japanese and English together, add a Russian translation or show a single language. Look up Japanese readings and vocabulary without leaving the scene.

## Download and install

- [Latest Windows installer and release notes](https://github.com/r314tive/steins-gate-language-study/releases/latest)
- [English project website](https://r314tive.github.io/steins-gate-language-study/)
- [English Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3859409753)
- [Russian installation guide](https://r314tive.github.io/steins-gate-language-study/ru/)
- [Russian Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3859051453)

1. Install the original STEINS;GATE on Steam (App 412830) and keep Steam signed in.
2. Under **Assets** on the latest release, choose the Windows executable whose name starts with `SGStudy-Setup`. Run it, select English and choose a separate folder for the mod. When updating, select the existing mod folder.
3. Keep the **Pretranslated corpus · recommended** option and select **Prepare**.
4. Choose **Play**, then select **ゲームスタート** in the Japanese launcher. The option **画面設定** opens display settings.

The story corpus is included in Setup. Preparation builds a Japanese game copy and an English dialogue index using your own Steam files. Normal reading works offline after preparation. Optional local models are available for additional OCR translation.

![Native fullscreen dialogue](docs/assets/trilingual.webp)

## Fullscreen and shortcuts in 1.1.6

Start **SG Language Study → Play**. In the Japanese launcher open **画面設定** (Screen Settings), select **フルスクリーン** (Fullscreen), confirm with **決定** and choose **ゲームスタート**. With the game active, press **Alt+F1** to open layout settings and press it again to close them. Shortcuts also work in windowed mode.

If the game cannot fit the translated text at your aspect ratio, SGStudy keeps the original dialogue and makes room for a translation strip below the scene. Use **Alt+F2** to switch layouts and **Alt+Page Down** or **Alt+Page Up** to scroll long lines.

## How to turn on Japanese and English dual subtitles

At any line, press **Alt+0** for the original Japanese view. Press **Alt+3** to add English alongside it. **Alt+F11** toggles hiragana when Japanese and a translation are both visible. **Alt+F6** opens the word breakdown. Try reading a line before revealing the translation, then press **Alt+F12** to save a useful phrase.

For Japanese and Russian, press **Alt+0** followed by **Alt+2**. From there, press **Alt+1** to keep only Russian. You can also use **Alt+F8** to cycle through all seven modes.

## Language combinations

| Mode | Content |
|---|---|
| JP | Original Japanese view |
| RU | Direct Japanese-to-Russian dialogue |
| EN | English dialogue |
| JP + RU | Original Japanese and direct Russian |
| JP + EN | Original Japanese and English |
| EN + RU | English and independent English-to-Russian translation |
| JP + RU + EN | All three languages together |

English uses matching official dialogue from your Steam copy when available, with direct Japanese-to-English translations for unmatched lines. SGStudy uses the game's native dialogue window, including real fullscreen. Smart layout adapts to longer lines. You can also choose rows, columns, language order, font size, background opacity and reading aids.

![English layout controls](docs/assets/layout-en.webp)

## Keyboard controls and study tools

| Shortcut | Action |
|---|---|
| Alt+1, Alt+2, Alt+3 | Toggle Japanese, Russian, English |
| Alt+0 | Restore the original Japanese view |
| Alt+F8 | Cycle language modes |
| Alt+F1 | Open or close layout settings |
| Alt+↑/↓, Alt+←/→ | Select a setting and change its value |
| Alt+F5 | Open the session dialogue history |
| Alt+F6 | Japanese reading, Hepburn and vocabulary/grammar study |
| Alt+F11 | Toggle hiragana |
| Alt+PgUp/PgDn | Scroll long dialogue or the study log |
| Alt+F9 | Hide or restore the mod |
| Alt+F10 | Manual OCR for graphical text |
| Alt+F2 | Native layout / compatibility panel |
| Alt+F7 | Retry translation with an installed optional model |
| Alt+F12 | Save the current phrase to a TSV file |

Layout and language preferences are saved. The study log provides hiragana and Hepburn readings, Japanese morphological information and dictionary glosses, including Russian glosses where available. Known interface labels are translated alongside the original controls.

## Translation quality, compatibility and feedback

SGStudy includes 81,811 unique pretranslated entries across JP→RU, JP→EN and EN→RU. Hy-MT3 30B translated with scene context. Coverage, formatting, character names, terminology and semantic similarity for longer passages were checked.

Version 1.1.5 revises 20,968 entries after a line-by-line check of the Russian story against the original Japanese. Read this revision in RU, JP + RU or JP + RU + EN. We replayed 34,080 unique script rows in seven modes and tested both a clean install and an upgrade from 1.1.4. To update, close the game and SGStudy, run the installer in your existing mod folder and choose **Prepare** again.

On 1.1.3 we tested 19 fullscreen cases, both phone keypad sequences, the title and configuration menus. A separate skip run on 1.1.2 reached an ending and returned to the title screen after 107 scenes.

For bugs or translation feedback, use [GitHub Issues](https://github.com/r314tive/steins-gate-language-study/issues). Please include the mod version, scene, language mode, display resolution and a screenshot if possible.

SGStudy is an independent fan project by r314tive. A legally acquired copy of the original STEINS;GATE is required. Third-party component notices are included in the installer.
