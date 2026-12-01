# Alaska: law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Alaska law in this repository: what it holds, changes by the year they took effect, completeness against the official sources, and the correctness of what is held" src="data/effort-light.svg" width="880">
</picture>


Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Alaska, United States.

The constitution and statute law of Alaska as a git repository: one file per section, committed with the official publisher named as author. It follows the shared design of [lexifina/global-law](https://github.com/lexifina/global-law).

**What is in it now**

| Folder | Act | Versions | History |
| --- | --- | ---: | --- |
| `constitution/` | Constitution of the State of Alaska | 1 | Current text (oldest version available), 2024 printing |
| `code/title-01-general-provisions/` ... `code/title-47-welfare-social-services-and-institutions/` | Alaska Statutes, one folder per title (46 titles) | 1 each | Current text (oldest version available), "Alaska Statutes 2025" |

Every section the Legislature publishes online is included (20,829 section files), repealed and renumbered sections as it prints them (heading and note). A note the Legislature prints under a chapter or title heading (a whole chapter repealed or renumbered, or a reference table) is kept in a file of its own, `<title>-<chapter>-000.md` (203 files). Title 7 (Boroughs) prints nothing but its heading and has no folder; Title 20 (Infants and Incompetents) holds only its 1982 table of transferred sections.

## Where the text comes from

- [Alaska Statutes](https://www.akleg.gov/basis/statutes.asp), Alaska State Legislature (Legislative Affairs Agency): the online edition "Alaska Statutes 2025", read title by title from its print view. The Legislature notes that the online infobase is unofficial and that the printed Alaska Statutes are the official version.
- [The Constitution of the State of Alaska](https://akleg.gov/docs/pdf/Alaska_Constitution.pdf), the Legislature's 2024 printing (amended 1966 to 2004).

The annotated edition published by LexisNexis is not used, and neither are the history notes and annotations.

## Dates

- The statutes are dated 31 December 2025: the Legislature names its edition "Alaska Statutes 2025" (the statutes as amended by the laws of the 2025 sessions) and gives no other date.
- The Constitution is dated 8 November 2024, the date of the Legislature's 2024 printing.

## What it does not show

- The Legislature publishes only the current edition, so there is no history yet: each act has one version.
- Laws of the 2026 session are not in the 2025 edition.
- Title, chapter and article headings are not kept as files; each section's file starts with its own heading.
- The Constitution is read from a PDF: subsections are split onto their own lines where the print allows it, and the Ordinances of the Constitutional Convention appended to it are not included.

## How it is checked

- Every unit is read back from git on its day and compared with the corpus (`tools/check_repo.py`; results in `REPRODUCE.md`).
- Each source file is identified by its sha256, in `data/versions.json`.

## What "author" means

Each commit is authored by the publisher (Alaska State Legislature) because this first build holds one version of each act, the oldest version available. The committer is always Lexifina.
