# The Adventures of HILLS - Русский перевод / Russian Translation

---

## 🇷🇺 Русский

> ⚠️ **Перевод не завершён и не является точным.**  
> Он создан с помощью ИИ и может содержать неточности, особенно в диалогах и именах. Работа над переводом продолжается.

### Что лежит в репозитории

- `The Adventures of HILLS - RU Patcher.exe` — автономный патчер для установки перевода без консоли
- `main.csv` — файл перевода для ручной установки

### Статус перевода

| Раздел | Готовность |
|---|---|
| Интерфейс (меню, статы, системные строки) | 100% |
| Имена персонажей | 100% |
| Диалоги и сюжет | ~99% |
| Описания предметов и умений | ~99% |

### Установка через патчер

1. Скачай репозиторий через **Code → Download ZIP** и распакуй архив.
2. Запусти `The Adventures of HILLS - RU Patcher.exe`.
3. Патчер сам попробует найти папку игры в Steam.
4. Если игра не найдена автоматически, укажи папку вручную.
5. Нажми **INSTALL RUSSIAN TRANSLATION**.
6. После установки запусти игру и выбери язык **RU** в `Options → Language`.

Обычно игра находится здесь:

```text
C:\Program Files (x86)\Steam\steamapps\common\The Adventures of HILLS\
```

Что делает патчер:

- создает резервную копию оригинального `www\locales\main.csv`
- заменяет `www\locales\main.csv` на перевод
- обновляет `www\js\plugins.js`
- сбрасывает сохранённый язык, чтобы русский появился сразу

### Ручная установка

Если не хочешь использовать патчер:

1. Открой папку игры.
2. Сделай резервную копию `www\locales\main.csv`.
3. Скопируй `main.csv` из этого репозитория в `www\locales\main.csv` с заменой.
4. При необходимости вручную верни оригинальный `plugins.js` или используй патчер, потому что для полного включения русского он тоже обновляет `www\js\plugins.js`.

### Откат

Чтобы вернуть оригинал:

1. Восстанови резервную копию `www\locales\main.csv`.
2. Если использовался патчер, возьми резервные файлы из папки `_backup_before_ru_patch` внутри папки игры.

---

## 🇬🇧 English

> ⚠️ **This translation is incomplete and not fully accurate.**  
> It was created with AI assistance and may contain mistakes, especially in dialogue and character names. Work is still in progress.

### Repository contents

- `The Adventures of HILLS - RU Patcher.exe` — standalone patcher with no console window
- `main.csv` — translation file for manual installation

### Translation status

| Section | Progress |
|---|---|
| UI (menus, stats, system strings) | 100% |
| Character names | 100% |
| Dialogues and story | ~99% |
| Item and skill descriptions | ~99% |

### Installation with patcher

1. Download the repository with **Code → Download ZIP** and extract it.
2. Run `The Adventures of HILLS - RU Patcher.exe`.
3. The patcher will try to detect the Steam game folder automatically.
4. If it cannot find the game, select the folder manually.
5. Click **INSTALL RUSSIAN TRANSLATION**.
6. Launch the game and select **RU** in `Options → Language`.

Typical game path:

```text
C:\Program Files (x86)\Steam\steamapps\common\The Adventures of HILLS\
```

What the patcher does:

- creates a backup of the original `www\locales\main.csv`
- replaces `www\locales\main.csv` with the translation
- updates `www\js\plugins.js`
- resets the saved language so Russian appears immediately

### Manual installation

If you do not want to use the patcher:

1. Open the game folder.
2. Back up `www\locales\main.csv`.
3. Copy `main.csv` from this repository to `www\locales\main.csv` and overwrite it.
4. For full Russian support, note that the patcher also updates `www\js\plugins.js`.

### Reverting

To revert to the original files:

1. Restore your backup of `www\locales\main.csv`.
2. If you used the patcher, restore files from `_backup_before_ru_patch` inside the game folder.

---

## Technical notes

- The translation file is distributed as `main.csv`
- The standalone patcher is distributed as `The Adventures of HILLS - RU Patcher.exe`
- The game belongs to its original authors

## Contributing

If you find errors in the translation, feel free to open an Issue or Pull Request.
