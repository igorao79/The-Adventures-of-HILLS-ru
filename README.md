# The Adventures of HILLS — Русский перевод / Russian Translation

---

## 🇷🇺 Русский

> ⚠️ **Перевод не завершён и не является точным.**
> Он создан с помощью ИИ (Claude Haiku) и содержит неточности, особенно в диалогах и именах. Работа над переводом продолжается — обновления будут выходить по мере готовности.

### Статус перевода

| Раздел | Готовность |
|---|---|
| Интерфейс (меню, статы, системные строки) | ✅ 100% |
| Имена персонажей | ✅ 100% |
| Диалоги и сюжет | ✅ ~99% |
| Описания предметов и умений | ✅ ~99% |

### Установка

1. **Найди папку с игрой в Steam:**
   - Steam → библиотека → ПКМ на игре → *Управление* → *Просмотреть локальные файлы*
   - Обычный путь: `C:\Program Files (x86)\Steam\steamapps\common\The Adventures of HILLS\`

2. **Сделай резервную копию:**
   ```
   www\locales\main.csv  →  скопируй рядом как  main.csv.bak
   ```

3. **Скачай файл перевода:**
   - Нажми **Code → Download ZIP** на этой странице
   - Или скачай напрямую файл [`main.csv`](./main.csv)

4. **Замени файл:**
   ```
   Скопируй скачанный main.csv  в  www\locales\main.csv  (с заменой)
   ```

5. **Запусти патчер:**
   - `The Adventures of HILLS - RU Patcher.exe`
   - `main.csv` оставлен рядом на случай ручной установки

6. **Выбери русский язык в игре:**
   - Запусти игру → Options → Language → **RU**

### Откат к оригиналу
Переименуй `main.csv.bak` обратно в `main.csv`.

---

## 🇬🇧 English

> ⚠️ **This translation is incomplete and not fully accurate.**
> It was created using AI (Claude Haiku by Anthropic) and may contain errors, especially in dialogue and character names. Work is ongoing — updates will be released as progress is made.

### Translation Status

| Section | Progress |
|---|---|
| UI (menus, stats, system strings) | ✅ 100% |
| Character names | ✅ 100% |
| Dialogues & story | ✅ ~99% |
| Item & skill descriptions | ✅ ~99% |

### Installation

1. **Find the game folder in Steam:**
   - Steam → Library → Right-click the game → *Manage* → *Browse local files*
   - Typical path: `C:\Program Files (x86)\Steam\steamapps\common\The Adventures of HILLS\`

2. **Back up the original file:**
   ```
   www\locales\main.csv  →  copy it as  main.csv.bak  in the same folder
   ```

3. **Download the translation file:**
   - Click the green **Code → Download ZIP** button on this page
   - Or download [`main.csv`](./main.csv) directly

4. **Replace the file:**
   ```
   Copy the downloaded main.csv  into  www\locales\main.csv  (overwrite)
   ```

5. **Launch the patcher:**
   - `The Adventures of HILLS - RU Patcher.exe`
   - `main.csv` is kept next to it as a manual fallback

6. **Select Russian in-game:**
   - Launch the game → Options → Language → **RU**

### Reverting to original
Rename `main.csv.bak` back to `main.csv`.

---

## Technical notes

Translation generated via **Claude Haiku (Anthropic)**:
- Character names manually transliterated (Hills → Хиллс, Dune → Дюн, etc.)
- Game stat abbreviations (ATK, DEF, SPD…) translated via a static dictionary
- RPG Maker escape codes (`\C[N]`, `\V[N]`, etc.) preserved as-is
- 18+ content translated without censorship

## Contributing

Found an error? Open an [Issue](../../issues) or Pull Request — corrections are welcome.

---

*The game belongs to its authors. This repository contains only the localization file.*
