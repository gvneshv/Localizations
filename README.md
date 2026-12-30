# Localizations

A collection of Ukrainian game localizations and movie subtitle translations.

---

## 🌐 Language

- 🇺🇦 [Українська](#-українська)
- 🇬🇧 [English](#-english)

---

# 🇺🇦 Українська

## Про репозиторій

Цей репозиторій містить переклади субтитрів до фільмів і локалізації ігор.

Усі переклади виконуються мною у вільний час як некомерційні проєкти. Переклади публікуються лише після завершення на 100%.

---

## Структура репозиторію

```
Localizations/
├── README.md
├── LICENSE
├── games/
│     └── <назва-гри>/
│           ├── README.md              # інформація та встановлення
│           ├── resources.assets       # файл перекладу для цієї гри
│           └── screenshots/
└── movies/
      └── <назва-фільму>/
            ├── README.md              # інформація про фільм, доступні мови
            └── <код-мови>/            # напр. uk
                  ├── README.md        # статистика перекладу, інструкція із завантаження
                  ├── subtitles.srt
                  └── screenshots/
```

Ігри зберігаються в `games/`, кожна у власній папці з одним README українською. Проєкти перекладу фільмів зберігаються в `movies/`. Усередині — окрема підпапка для кожної мови перекладу (наприклад, `uk/`), що дозволяє додавати переклади іншими мовами в майбутньому, у тому числі від інших контриб'юторів.

### Правило іменування

Назви папок і файлів пишуться англійською, малими літерами, слова розділені дефісом (kebab-case). Приклад: `dear-zachary-a-letter-to-a-son-about-his-father/`.

Причина: такі назви однаково коректно працюють у Windows/Linux/macOS, не містять пробілів, добре виглядають в URL і легко шукаються.

---

## Доступні переклади

| Назва | Тип | Мова перекладу | Статус | Посилання |
|---|---|---|---|---|
| Дорогий Закарі: Лист синові про його батька | Фільм (документальний) | 🇺🇦 Українська | ✅ Завершено | [Перейти](movies/dear-zachary-a-letter-to-a-son-about-his-father/) |
| Південний централ | Фільм (художній) | 🇺🇦 Українська | ✅ Завершено | [Перейти](movies/south-central/) |
| Агата Крісті - Убивства за абеткою | Гра | 🇺🇦 Українська | ✅ Завершено | [Перейти](games/agatha-christie-the-abc-murders/) |

Наразі триває робота над наступними перекладами. Вони з'являться в цій таблиці після завершення — часткові версії не публікуються.

---

## Ліцензія

Переклади субтитрів, розміщені в цьому репозиторії, поширюються за ліцензією **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 (CC BY-NC-ND 4.0)**.

Коротко це означає:

- ✅ можна вільно завантажувати й використовувати переклад для особистих некомерційних цілей;
- ✅ обов'язково вказувати автора перекладу з посиланням на цей репозиторій;
- ❌ не можна використовувати в комерційних цілях;
- ❌ не можна публікувати змінену або похідну версію перекладу під іншим авторством.

Повний текст ліцензії — у файлі [LICENSE](LICENSE).

Це стосується лише текстів перекладу. Права на самі фільми, ігри та інші оригінальні матеріали належать їхнім правовласникам.

> Ліцензія для субтитрів не поширюється на ресурси ігор. Права на них належать відповідним правовласникам, а умови використання зазначаються в README кожної гри.

---

## Контакти

Якщо ви знайшли помилку, маєте пропозицію або хочете зв'язатися зі мною:

- GitHub Issues
- Email: <gvneshv.localizes@gmail.com>

---

# 🇬🇧 English

## About

This repository contains movie subtitle translations and game localizations.

All translations are created in my free time as non-commercial projects. Translations are only published once they are 100% complete.

---

## Repository Structure

```
Localizations/
├── README.md
├── LICENSE
├── games/
│     └── <game-name>/
│           ├── README.md              # information and installation
│           ├── resources.assets       # translation file for this game
│           └── screenshots/
└── movies/
      └── <movie-name>/
            ├── README.md              # movie info, available languages
            └── <lang-code>/           # e.g. uk
                  ├── README.md        # translation stats, download instructions
                  ├── subtitles.srt
                  └── screenshots/
```

Games live in `games/`, each in its own folder with a single Ukrainian README. Movie translation projects live in `movies/`. Inside, there's a separate subfolder per translated language (e.g. `uk/`), which leaves room for other languages to be added later, including by other contributors.

### Naming Convention

Folder and file names are written in English, in lowercase, with words separated by hyphens (kebab-case). Example: `dear-zachary-a-letter-to-a-son-about-his-father/`.

Reason: this format works identically across Windows/Linux/macOS, contains no spaces, reads cleanly in a URL, and is easy to search for.

---

## Available Translations

| Title | Type | Target Language | Status | Link |
|---|---|---|---|---|
| Dear Zachary: A Letter to a Son About His Father | Movie (documentary) | 🇺🇦 Ukrainian | ✅ Complete | [Open](movies/dear-zachary-a-letter-to-a-son-about-his-father/) |
| South Central | Movie (fiction) | 🇺🇦 Ukrainian | ✅ Complete | [Open](movies/south-central/) |
| Agatha Christie: The ABC Murders | Game | 🇺🇦 Ukrainian | ✅ Complete | [Open](games/agatha-christie-the-abc-murders/) |

Other translations are currently in progress. They will be added to this table once finished — partial versions aren't published.

---

## License

Subtitle translations in this repository are released under the **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 (CC BY-NC-ND 4.0)** license.

In short:

- ✅ free to download and use for personal, non-commercial purposes;
- ✅ attribution to the translator with a link back to this repository is required;
- ❌ no commercial use;
- ❌ no publishing a modified or derivative version of the translation under different authorship.

Full license text: [LICENSE](LICENSE).

This applies only to the translation text itself. Rights to the original movies, games, and other source material belong to their respective owners.

> The subtitle license does not cover game assets. Their rights belong to the respective owners, and usage information is provided in each game's README.

---

## Contact

If you found an issue, have a suggestion, or would like to get in touch:

- GitHub Issues
- Email: <gvneshv.localizes@gmail.com>