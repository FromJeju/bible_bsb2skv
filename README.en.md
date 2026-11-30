<div align="center">

# 📖 Saegim Korean Version (SKV)

**새김역 성경** *(Aliases: Standard Korean Version · Steady Korean Version)* · An open Korean Bible translation based on the [Berean Standard Bible (BSB)](https://berean.bible/)

<kbd>✅ 66 Books · 1,189 Chapters · 31,086 Verses Complete</kbd> · <kbd>📘 Source: BSB (Public Domain)</kbd> · <kbd>📦 Format: JSON & XML</kbd> · <kbd>⚖️ Text: CC BY-NC-ND 4.0</kbd> · <kbd>💻 Code: MIT</kbd>

[🇰🇷 한국어 README](./README.md) · [⌨️ Bible Typing (saegim.fromjeju.com)](https://saegim.fromjeju.com) · [✨ Principles](#-core-principles) · [📊 Coverage](#-translation-coverage) · [📦 Outputs & Build](#-outputs--validation) · [📚 Docs](#-documentation) · [🗂️ Structure](#️-repository-structure) · [⚖️ License](#️-license)

</div>

> [!NOTE]
> **Saegim Korean Version (SKV)** is an independent ("clean-room") Korean translation built solely from the public-domain **Berean Standard Bible (BSB)** and original-language lexical data (Strong's / Interlinear) without consulting or comparing existing Korean Bible translations, distributed in **JSON** and **XML** formats.

> [!TIP]
> **⌨️ Want to practice typing Scripture in Korean?**
> Try typing the Saegim Korean Version verse by verse at **[Saegim Bible Typing (saegim.fromjeju.com)](https://saegim.fromjeju.com)**!

---

## ✨ Core Principles

- **🔍 Clean-room Translation**: Translated independently from the BSB English text and original-language lexical data without referencing existing Korean Bible translations.
- **🤖 AI-Assisted Workflow & Verification**: Drafted and validated against a standardized glossary (`glossary.csv`) and style guide (`TRANSLATION_GUIDE.md`), with dedicated structural pre-analysis for high-risk passages (`high_risk_verses.csv`).
- **🗣️ Clear, Modern Korean**: Avoids archaic endings (`~지어다`, `~도다`, `~더라`, `~소서`, etc.) in favor of natural, contemporary Korean readable at a middle-school level.
- **📜 Source Attribution & Naming Compliance**: In accordance with the [BSB License](https://berean.bible/licensing.htm) and [Terms of Use](https://berean.bible/terms.htm), this derivative translation does not use the official `Berean` name in its title.

---

## 📊 Translation Coverage

| Section | Books | Chapters | Verses | Status |
| :--- | :---: | :---: | :---: | :---: |
| 📜 **Old Testament** (`GEN`–`MAL`) | 39 | 929 | 23,145 | ✅ **Complete** |
| ✝️ **New Testament** (`MAT`–`REV`) | 27 | 260 | 7,941 | ✅ **Complete** |
| **📖 Total** | **66** | **1,189** | **31,086** | 🎯 **100% Complete** |

---

## 📦 Outputs & Validation

Full 66-book combined files and per-book files are built under `output/` in **JSON** and **XML** formats.

| Output | Path | Description |
| :--- | :--- | :--- |
| 🟨 **Combined JSON** | [`output/json/skv_bible.json`](./output/json/skv_bible.json) | Complete 66-book JSON corpus |
| 🟦 **Combined XML** | [`output/xml/skv_bible.xml`](./output/xml/skv_bible.xml) | Complete 66-book XML corpus |
| 📂 **Per-Book Files** | [`output/json/`](./output/json/) · [`output/xml/`](./output/xml/) · [`output/usx/`](./output/usx/) | Individual book files (`01_GEN` – `66_REV` in JSON, XML, USX 3.0) |

### 🛠️ Build & Validation

```bash
# Validate and build a single book (e.g., Genesis)
python3 scripts/build_and_validate.py --book GEN

# Validate all 66 books and build combined JSON/XML
python3 scripts/build_and_validate.py --all --combined
```

---

## 📚 Documentation

| Document | Description |
| :--- | :--- |
| 📘 [`TRANSLATION_GUIDE.md`](./TRANSLATION_GUIDE.md) | Translation principles, style rules, JSON/XML schema, and QA checklist (Korean) |
| 🤝 [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Contributor agreement, high-risk verse analysis, and review workflow (Korean) |
| 🏷️ [`glossary.csv`](./glossary.csv) | Standardized glossary for key theological terms and names |
| ⚠️ [`high_risk_verses.csv`](./high_risk_verses.csv) | High-risk verse tracking list (`HR001`–`HR016`) |
| 🧾 [`TRANSLATION_LOG.md`](./TRANSLATION_LOG.md) | Per-book translation, validation, and build history |

---

## 🗂️ Repository Structure

```text
bible_bsb2skv/
├── 📄 LICENSE                # Dual license: Text (CC BY-NC-ND 4.0) & Code (MIT)
├── 📖 README.md              # Project overview (Korean)
├── 🌐 README.en.md           # Project overview (English)
├── 📘 TRANSLATION_GUIDE.md   # Translation & schema guide
├── 🤝 CONTRIBUTING.md        # Contribution & review guide
├── 🧾 TRANSLATION_LOG.md     # Translation & validation log
├── 🏷️ glossary.csv           # Core terminology glossary
├── ⚠️ high_risk_verses.csv   # High-risk verse list & status
├── 🔬 analysis/              # Structural analyses for high-risk verses (HR001–HR016)
├── 🛠️ scripts/               # BSB extraction, validation, JSON/XML build scripts
├── 📚 source/
│   └── bsb/                  # BSB source data
├── ✏️ work/
│   ├── bsb/                  # Per-book BSB working JSON & stats
│   └── skv/                  # Per-book SKV translation working JSON (66 books)
└── 📦 output/
    ├── json/                 # Per-book JSON + combined skv_bible.json
    ├── xml/                  # Per-book XML + combined skv_bible.xml
    └── usx/                  # Per-book USX 3.0 (*.usx, 66 books)

---

## ⚖️ License

This repository uses a **dual license** depending on content type. See [LICENSE](./LICENSE) for full details.

| Scope | License | Summary |
| :--- | :--- | :--- |
| 📖 **Bible Translation Text & Data**<br>(`output/`, `analysis/`, `glossary.csv`, etc.) | [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode.en) | Attribution · NonCommercial · NoDerivatives |
| 💻 **Source Code, Scripts & Web Pages**<br>(`scripts/`, `index.html`, `about.html`, etc.) | [MIT License](https://opensource.org/license/mit) | Free to use, modify, and distribute with copyright notice |

> [!IMPORTANT]
> The underlying source text, the **Berean Standard Bible (BSB)**, is in the Public Domain. Per the original publisher's terms, the official `Berean` name is not used in the title of this derivative translation.
