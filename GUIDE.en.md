<p align="center">
  <a href="README.md">[ SGStudy ]</a>
  <a href="https://r314tive.github.io/steins-gate-language-study/#preview">[ Preview ]</a>
  <a href="https://github.com/r314tive/steins-gate-language-study/releases/latest"><strong>[ Download Slim 1.5.0 ]</strong></a>
  &nbsp; · &nbsp; Steam guides
  <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3859409753">[ EN ]</a>
  <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3859051453">[ RU ]</a>
  <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3860665101">[ 日本語 ]</a>
</p>

# STEINS;GATE Language Study · Player guide

**SGStudy** adds Japanese, English and Russian dual subtitles to the original STEINS;GATE visual novel. This guide takes you from the installer to reading your first line, checking its pronunciation and saving it for later.

[Install](#download-and-install) · [First scene](#try-the-opening-scene) · [Seven combinations](#language-combinations) · [Controls](#keyboard-controls-and-study-tools) · [Troubleshooting](#fullscreen-and-shortcuts)

[English website](https://r314tive.github.io/steins-gate-language-study/) · [Установка на русском](https://r314tive.github.io/steins-gate-language-study/ru/#install) · [日本語での導入と使い方](https://r314tive.github.io/steins-gate-language-study/#ja)

## Download and install

You'll need the original [STEINS;GATE on Steam](https://store.steampowered.com/app/412830/) (2016, App 412830) and Windows 10 or 11 x64. STEINS;GATE ELITE is unsupported.

1. Install the game, then close it. Keep Steam running and signed in.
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

## How to turn on Japanese and English dual subtitles

In Standard mode, press **Alt+0** during dialogue. You should see the original Japanese. Press **Alt+3** to add English. Press it again to hide English when you want to test yourself.

For Japanese with Russian, start with **Alt+0**, then press **Alt+2**. Add English with **Alt+3** to see all three languages. [Try switching languages on the site](https://r314tive.github.io/steins-gate-language-study/#preview) or [watch the 27-second demo](https://r314tive.github.io/steins-gate-language-study/#demo).

![A longer line in fullscreen with Japanese, hiragana, Russian and English in the original dialogue box](docs/assets/trilingual.webp)

## Try the opening scene

When you see **右耳**, press **Alt+F6**. Scroll with the mouse wheel. The panel groups repeated words and gives a reading for the full line at the bottom.

| In the line | Reading | What to listen for |
| --- | --- | --- |
| 右耳 | みぎみみ · migi mimi | 右 means “right” and 耳 means “ear.” |
| 通話口から | つうわぐちから · tsuuwaguchi kara | “From the phone receiver.” Here 口 sounds like *guchi*. から tells you where the sound comes from. |

**New to kana?** Close the panel with **Alt+F6**. With Japanese and a translation visible, **Alt+F11** toggles hiragana. Open **Alt+F1 → Pronunciation** and choose romaji, Cyrillic or both. For example, 学校 → がっこう → *gakkou* → гаккоː. The small っ adds a beat before *k*. The ː marks a long vowel. As particles, は, へ and を sound like *wa*, *e* and *o*. Listen to the voice acting for pitch and timing.

**Try it from memory.** Hide English with **Alt+3**, set Pronunciation to **Hide** and turn off hiragana if needed. Read the next line, then check it with **Alt+F6**. Save a phrase with **Alt+F12**. You'll find it in `saved_phrases_v2.tsv` in your SGStudy folder.

<details>
<summary><strong>Why do the same kanji sound different later?</strong></summary>

- In the line about a drop of sweat, the script reads **一滴** as **ひとしずく** (*hitoshizuku*). Later, **一滴も** with a negative verb means “not a single drop.” In that line 一滴 is **いってき** (*itteki*).
- **額** is **ひたい** (*hitai*, forehead) when someone wipes away sweat and **がく** (*gaku*, amount) when the conversation turns to money.
- **何分** is **なんぷん** (*nanpun*) in a question about minutes. Adding **ぐらい** makes the question approximate.
- **予定通り** means “as planned.” Listen for the change from と to ど in **よていどおり** (*yoteidoori*).

SGStudy uses the readings provided by the script and estimates the rest. The estimates and automatic dictionary matches can be wrong.

</details>

## Learn English or Russian with Japanese explanations

If you choose **日本語** in Setup and have no saved settings, SGStudy starts with English above Japanese. You can switch study modes from any setup language.

1. Open **Alt+F1**. On the first row, starting from Standard, use **Alt+→** for **英語を学ぶ** (English) or **Alt+←** for **ロシア語を学ぶ** (Russian). Close settings with **Alt+F1**.
2. Press **Alt+1** to hide Japanese. With the panels closed and OCR off, **Alt+F11** reveals the original for this line. Press it again or advance to hide the original.
3. **Alt+F6** shows both texts and any Japanese notes. For example, **ни звука** means **物音ひとつない**. Some Russian headwords show stress. Some lines have no notes.
4. Choose **通常** on the first row to return to Standard. Each mode remembers its own layout.

## Language combinations

Start in Standard mode. Press **Alt+0** once, then follow any row from left to right. **Alt+F8** cycles through all seven combinations.

| Display | After Alt+0 | What you read |
| --- | --- | --- |
| JP | No further keys | Original Japanese |
| RU | Alt+2 → Alt+1 | Russian translated from Japanese |
| EN | Alt+3 → Alt+1 | English |
| JP + RU | Alt+2 | Original Japanese with Russian |
| JP + EN | Alt+3 | Original Japanese with English |
| EN + RU | Alt+2 → Alt+3 → Alt+1 | English with Russian translated from the displayed English |
| JP + RU + EN | Alt+2 → Alt+3 | Original Japanese, its Russian translation and English |

English uses matching official dialogue from your Steam copy where available. Unmatched lines have direct Japanese-to-English translations. When you switch from three languages to **EN + RU**, the Russian wording may change because its source changes.

## Fullscreen and shortcuts

In **SG Language Study Slim 1.5**, choose **Play**. In the launcher, select **画面設定** (Screen Settings) → **フルスクリーン** (Fullscreen) → **決定** (Confirm) → **ゲームスタート**. With the game active, press **Alt+F1** to check that settings open. Press it again to close them. Shortcuts work in windowed mode too.

- **Three languages feel crowded.** In Standard mode choose **Alt+F1 → Layout → Smart**. The first language usually stays on top. The other two share the lower row, with column widths and text size adjusted for the line. You can hide language labels or hiragana, change the language order, choose rows or columns and adjust the font, background opacity and dialogue expansion.
- **Part of a long line is below the box.** Large fonts or limited expansion can require scrolling. Use **Alt+PgDn** and **Alt+PgUp**.
- **Only Japanese appears.** Check during dialogue. Press **Alt+0**, then **Alt+3**. If the translation still doesn't appear, try windowed mode under **画面設定**. Use **Alt+F2** to switch to a compatibility panel below the scene. The panel also helps when the aspect ratio prevents reliable placement inside the dialogue box.
- **Dialogue disappears in menus.** During saving, loading and configuration, return to the story to see the translation again. In 1.5.0 the translated line remains visible behind the side menu. **F2** opens the game's own backlog and **Alt+F5** opens SGStudy's separate session history.

![SGStudy settings for text order, size and layout](docs/assets/layout-en.webp)

## Keyboard controls and study tools

| Shortcut | Action |
| --- | --- |
| Alt+1 / Alt+2 / Alt+3 | Toggle Japanese, Russian or English |
| Alt+0 | Restore Japanese dialogue |
| Alt+F8 | Cycle language combinations |
| Alt+F1 | Open or close study and layout settings |
| Alt+↑/↓ or Alt+←/→ | Select a setting or change its value |
| Alt+F2 | Switch between the native and compatibility layouts |
| Alt+F5 | Open the current session’s dialogue history |
| Alt+F6 | Open study notes for the current line |
| Alt+F11 | Toggle hiragana in Standard mode or reveal Japanese for one line in the other study modes |
| Mouse wheel | Scroll history or study notes |
| Alt+PgUp / Alt+PgDn | Scroll long dialogue or the study log |
| Alt+F9 | Hide or restore the overlay |
| Alt+F10 | Toggle continuous OCR for text in images |
| Alt+F7 | Retry a translation with an installed optional model |
| Alt+F12 | Save the current phrase to a TSV file |

You can also turn on translated labels alongside supported interface controls. SGStudy saves your language and layout preferences.

## Translation quality, compatibility and feedback

SGStudy includes 81,811 unique entries across Japanese → Russian, Japanese → English and English → Russian. The unofficial Russian translation uses Hy-MT3 30B with scene context and subsequent edits. In [1.1.5](https://github.com/r314tive/steins-gate-language-study/releases/tag/v1.1.5), an AI-assisted review against the original Japanese revised 20,968 entries across the story branches.

During [1.2.2 testing](https://r314tive.github.io/steins-gate-language-study/#qa), all six endings registered in the game's Clear List at 1920×1080 fullscreen. The two affected ending transitions were replayed after the fix. In both, the final translation stays until you advance and clears before the credits. The Chapter 4 call prompt now leaves the date and contacts visible. [Earlier tests and revisions](README.md#translation-and-testing)

[Report a bug or translation issue](https://github.com/r314tive/steins-gate-language-study/issues). Please include your version, scene, language combination, resolution and screen mode. A spoiler-free screenshot helps.

SGStudy is an independent fan project by [r314tive](https://github.com/r314tive). You need your own copy of the original game on Steam. Third-party notices are included in the installer.
