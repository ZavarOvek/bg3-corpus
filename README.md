**English** | [Українська](README.uk.md)

[![CI](https://github.com/ZavarOvek/bg3-corpus/actions/workflows/ci.yml/badge.svg)](https://github.com/ZavarOvek/bg3-corpus/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

# bg3-corpus — EN-UK Parallel Corpus from Baldur's Gate 3 Texts

A pipeline for building an English-Ukrainian parallel corpus from the
localization texts of Baldur's Gate 3, with automatic translation via the
Google Gemini API and computation of MT quality metrics.

The practical part of the bachelor's thesis **"Creating a Multifunctional
Parallel English-Ukrainian Text Corpus Based on Video Game Content"** — Taras Shevchenko National
University of Kyiv, 2026.

---

## Materials

| Resource | Link |
| --- | --- |
| **Pipeline code (this repository)** | <https://github.com/ZavarOvek/bg3-corpus> |
| **Metrics and statistics (Google Drive)** | <https://drive.google.com/drive/folders/1JhIyjDpKATmoUIS8dRISauYYoHG6Kq2d> |

> The corpus itself is not published, because the texts belong to Larian Studios.
> The pipeline rebuilds it from the files of your own copy of the game.

---

## Results (May 2026)

| Metric | Value |
| --- | --- |
| Total pairs in the corpus | **186,311** |
| Stratified sample for Gemini | 4,992 |
| Translated by Gemini | 4,992 (100%) |
| BLEU (aggregate) | 23.16 |
| METEOR | 49.57 |
| TER | 73.16 |
| ChrF++ | 46.75 |
| **BERTScore F1** | **91.93** |

### Metrics by text type

| Type | n | BLEU | METEOR | TER | ChrF++ | BERTScore F1 |
| --- | --- | --- | --- | --- | --- | --- |
| `dialogue` | 2,500 | 23.26 | 50.42 | 73.25 | 45.89 | 92.15 |
| `ui_short` | 700 | 22.76 | 36.96 | 60.79 | 47.29 | 90.70 |
| `narrative` | 800 | 23.81 | 56.05 | 73.59 | 46.28 | 92.75 |
| `mechanic_description` | 600 | 19.50 | 46.58 | 77.89 | 44.23 | 90.92 |
| `book_or_document` | 200 | 21.61 | 46.64 | 72.66 | 48.53 | 91.41 |
| `telepathic` | 98 | 39.72 | 73.76 | 67.11 | 49.45 | 93.46 |
| `ui_keybind` | 92 | 49.81 | 66.36 | 48.96 | 64.53 | 94.11 |

![Scatter plot of BLEU against BERTScore F1 for the seven text types. BLEU spreads from 19.5 to 49.8, while BERTScore F1 stays inside a narrow 90.7 to 94.1 band, so the surface metric varies far more across text types than the semantic one.](docs/metrics_bleu_vs_bertscore.png)

*Across text types BLEU ranges from 19.5 to 49.8 and BERTScore F1 from 90.7 to
94.1. A low BLEU may come from different wording.
Exact figures are in the table above. Regenerate the plot with
`python scripts/plot_metrics.py`.*

The reference is the official Ukrainian localization. The translations are by `gemini-3.1-flash-lite`;
BERTScore uses `xlm-roberta-base` without baseline rescaling, so its absolute values are high. Metrics are
computed on 4,990 pairs: two were excluded because of broken markup in the reference.

METEOR is NLTK's implementation, whose stemmer and synonym lookup are English-only, so on Ukrainian it counts
exact word-form matches. It is comparable across the text types above, not with METEOR reported elsewhere;
see TECHNICAL.md §7.6.

---

## Pipeline architecture

```
Localization/
  english.loca.xml   ──┐
  ukrainian.loca.xml ──┘
          │
          ▼  src/extract.py        XML → JSONL (232,876 + 218,232 records)
          ▼  src/align.py          alignment by contentuid → 218,232 pairs
          ▼  src/classify.py       7 semantic types
          ▼  src/filter.py         deduplication (-31,919) + metadata → 186,311
          ▼  src/make_sample.py    stratified sample of 4,992 (seed=42)
          ▼  src/gemini.py         Gemini API translation → gemini_results.jsonl
          ▼  src/build.py          assembly → corpus.jsonl
          ├──▶ src/stats.py        → stats.md
          └──▶ src/validate.py     → validation_results.md + validation_raw.jsonl
```

Full technical documentation: [TECHNICAL.md](TECHNICAL.md)

---

## The 7 text types

| Type | Heuristic | Example |
| --- | --- | --- |
| `dialogue` | fallback | "I'll help you find it." |
| `narrative` | `*...*` | `*The door swings open.*` |
| `telepathic` | `((*...*))` | `((*flesh-walker, tongue-talker*))` |
| `mechanic_description` | contains `<LSTag` | `Deals <LSTag ...>Poison</LSTag> damage` |
| `book_or_document` | `[Descriptive prefix...]` | "[A tattered journal entry.]" |
| `ui_short` | length <30, no final punctuation | "Attack", "Cancel" |
| `ui_keybind` | starts with `[GLO_`, `[GEN_`, `[IE_` | "[GLO_Action_...]" |

---

## Installation

```bash
# Python 3.11+
pip install -r requirements.txt
python -m nltk.downloader punkt punkt_tab wordnet averaged_perceptron_tagger

# Gemini API key
echo "GEMINI_API_KEY=your_key_here" > .env

# Development tools only: ruff, pytest, plus matplotlib for scripts/plot_metrics.py
pip install -r requirements-dev.txt
pytest -q   # needs tenacity and python-dotenv from requirements.txt
```

Requires the localization XML files from a legally purchased copy of BG3:

```
Localization/
  english.loca.xml
  ukrainian.loca.xml
```

---

## Running

```bash
# Steps 1-5: build the corpus (~2-3 minutes)
python src/extract.py
python src/align.py
python src/classify.py
python src/filter.py
python src/make_sample.py   # stratified sample of 4,992 records

# Step 6: Gemini translation (run daily, resumes automatically)
python src/gemini.py              # full run
python src/gemini.py --limit 10   # test: 10 records

# Steps 7-9: assembly and metrics
python src/build.py
python src/stats.py
python src/validate.py
```

> **Note on the Gemini API:** the free tier allows 500 requests/day. A full
> translation of 4,992 records takes ~10 sessions (~10 days). `gemini.py`
> automatically resumes from where it stopped.

---

## Repository contents

```
bg3-corpus/
├── src/
│   ├── scout_tags.py          # XML structure reconnaissance (one-off)
│   ├── extract.py             # XML → JSONL
│   ├── align.py               # EN-UK alignment
│   ├── classify.py            # classification into 7 types
│   ├── filter.py              # deduplication + metadata
│   ├── make_sample.py         # stratified sampling
│   ├── gemini.py              # Gemini API translation
│   ├── build.py               # corpus.jsonl assembly
│   ├── stats.py               # descriptive statistics
│   └── validate.py            # MT metrics
├── prompts/
│   └── gemini_v1.txt          # prompt, final version
├── examples/                  # illustrative samples (10-20 records per file)
├── tests/                     # pytest: Gemini error handling, pure stage functions
├── TECHNICAL.md               # full technical documentation
├── requirements.txt
├── requirements-dev.txt       # ruff, pytest, matplotlib
├── LICENSE                    # MIT for the code; data licensed separately
└── README.md
```

**Metrics and statistics** (`validation_results.md`, `stats.md`) are on
[Google Drive](https://drive.google.com/drive/folders/1JhIyjDpKATmoUIS8dRISauYYoHG6Kq2d).

---

## Citation

```bibtex
@thesis{bg3corpus2026,
  author = {Karpenko, Yurii},
  title  = {Створення поліфункціонального паралельного англо-українського
            корпусу текстів на основі контенту відеоігор},
  school = {Taras Shevchenko National University of Kyiv},
  year   = {2026},
  type   = {Bachelor's thesis},
  url    = {https://github.com/ZavarOvek/bg3-corpus}
}
```

---

## License

Pipeline code: **MIT**. See [LICENSE](LICENSE) for details.

The corpus texts are the intellectual property of Larian Studios and are used
strictly for academic purposes (fair use). The full corpus is not
redistributed.
