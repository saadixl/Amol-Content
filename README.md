# Amol content

The texts shown in [Amol](https://doamol.com), a free Islamic app, as JSON files. This repository holds
content only and is generated from the app's sources; the app loads the files through
[jsDelivr](https://www.jsdelivr.com):

    https://cdn.jsdelivr.net/gh/saadixl/Amol-Content@v1/quran/en/1.json

| Folder | Contents |
|---|---|
| `quran/<text>/<sura>.json` | One file per sura. `ar-uthmani`, `ar-indopak`: Arabic; `bn`, `en`, `zh`, `es`, `fr`: translations |
| `seerah/<en\|zh>/` | Prism of the Seerah: chapters by section, and the search index |
| `dua/` | Hisnul Muslim (Fortress of the Muslim): duas with English, and one file per other language |
| `quiz/` | Seerah quiz questions; the first option of each is the right answer |

Tags are never moved. When a text changes it is published under the next tag.

## Sources

- **Quran, Arabic:** Uthmani and Indo-Pak scripts from the [Quran.com](https://quran.com) API (Quran Foundation).
- **Quran translations:** from [risan/quran-json](https://github.com/risan/quran-json), understood to come from [Tanzil](https://tanzil.net).
- **Seerah:** [Prism of the Seerah](https://github.com/saadixl/Prism-of-the-Seerah).
- **Dua:** Arabic, transliteration and English of Hisnul Muslim from [hisnmuslim.com](https://www.hisnmuslim.com); references from the Hisnul Muslim app database.

The Quran text, translations and other third-party texts remain the property of their respective owners.

Found a mistake? Please open an issue. Content accuracy is the top priority.
