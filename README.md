# STEINS;GATE Language Study

A language-learning mod for the original STEINS;GATE (Steam, App ID 412830) by r314tive. Japanese, Russian and English can be displayed together or individually in the native MAGES dialogue window.

**[Скачать установщик / Download installer](https://github.com/r314tive/steins-gate-language-study/releases/latest)**

## Установка

1. Установите оригинальную STEINS;GATE в Steam.
2. Запустите SGStudy-Setup-1.1.0.exe. Выберите отдельную папку, оставьте «Готовые переводы» и нажмите «Подготовить».
3. Нажмите «Играть». В японском лаунчере выберите ゲームスタート.

Все игровые переводы входят в установщик. Первичная подготовка использует японский и английский языковые пакеты вашей игры, а затем чтение работает локально. Дополнительная модель служит для редких OCR-строк.

## Возможности

- JP, RU, EN, JP+RU, JP+EN, EN+RU, JP+RU+EN.
- Прямой JP→RU, официальный английский при точном соответствии, прямой JP→EN для остальных реплик и независимый EN→RU.
- Чтение при полном размере игрового кадра, включая fullscreen. Умное размещение текста, регулируемый шрифт, порядок языков и расширение родной диалоговой текстуры.
- Хирагана, Hepburn, морфология, словарь, история и сохранение фраз.
- Подписи интерфейса и дополнительный OCR для графического текста.

## Управление

| Клавиши | Действие |
|---|---|
| Alt+1 / Alt+2 / Alt+3 | JP / RU / EN |
| Alt+0 | Штатный японский режим |
| Alt+F8 | Следующая языковая комбинация |
| Alt+F1 | Настройки оформления |
| Alt+↑/↓ / Alt+←/→ | Выбор параметра / изменение |
| Alt+F5 / Alt+F6 | Журнал / разбор |
| Alt+F9 | Скрыть / вернуть перевод |
| Alt+F10 / Alt+F11 | OCR / хирагана |
| Alt+PgUp/PgDn | Прокрутка |
| Alt+F12 | Сохранить фразу |

## English

Requires the original Windows Steam game. Install the release in a separate folder, choose the pretranslated corpus, then prepare and launch. The installer uses your licensed language files to build its local official English index. Russian dialogue is available without downloading a language model. Alt+1/2/3 toggle Japanese/Russian/English, Alt+0 restores the standard Japanese view, Alt+F1 opens text layout settings and Alt+F6 opens the study log.

The corpus was generated with Hy-MT3 30B using scene context, checked for coverage, name and terminology consistency, and screened for semantic outliers. Full manual literary review of the entire novel remains a separate task.

This independent fan project requires a legally acquired copy of STEINS;GATE. Components and credits are documented in the installer README.
