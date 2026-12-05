# Language pack attribution

Releases `lang-v1` … `lang-v18`. Since `lang-v17` all 44 packs share one version and are released together:
the app downloads every pack from `lang-v18`.

Each `lang-<id>.zip` asset carries the analysis tables (morphology/lemma, proper-name
gazetteer, gloss, sentiment valence) SayFable downloads on demand for one language.
The tables are derived works of the sources below; per-language rows list every source
that contributed to that pack.

## Sources and licenses

| Source | License | Used for |
|---|---|---|
| [Kaikki / Wiktextract](https://kaikki.org) (English Wiktionary extraction) | CC BY-SA | morph/names/gloss/sent of most languages (az, ba, be, bg, ca, cs, da, de, el, en, es, et, fi, fr, hr, hu, hy, it, ka, kk, ky, lt, lv, nl, no, pl, pt, ro, ru, sk, sl (glosses), sv, tg, tr, tt, udm, uk, uz) |
| [Русский Викисловарь](https://ru.wiktionary.org) (ru.wiktionary dumps) | CC BY-SA | tt / ba / ky morph+gloss rebuilds (2026-07); be glosses through the Russian pivot (`lang-v6`) |
| [GiellaLT](https://github.com/giellalt) (`lang-myv`, `lang-mdf`, `lang-udm` lexicons) | **LGPL-3.0** | myv / mdf / udm morph, gloss, sentiment pivots |
| [Apertium](https://github.com/apertium) (`apertium-sah`, `apertium-chv`, `apertium-tat`, `apertium-tgk` `.lexc` lexicons; `apertium-bel-rus` bilingual dictionary) | **GPL-3.0** | sah / chv morph+names; tt and tg enrichment; be glosses (`lang-v6`) |
| [GrammarDB](https://github.com/Belarus/GrammarDB) (bnkorpus.info) | CC BY-SA 4.0 | be morphology (forms/paradigms) |
| [Sloleks 3.0](http://hdl.handle.net/11356/1745) (CLARIN.SI) | CC BY-SA 4.0 | sl morphology (365k entries, full paradigms) |
| [sloWNet 3.1](http://hdl.handle.net/11356/1026) (CLARIN.SI) | CC BY-SA 4.0 | sl glosses through Princeton WordNet synsets (`lang-v8`) |
| [GiellaLT `dict-mdf-rus`](https://github.com/giellalt/dict-mdf-rus) | CC BY 4.0 | mdf Russian glosses (`lang-v14`) |
| [Apertium](https://github.com/apertium) (`apertium-kaz-rus`, `apertium-kaz-kir`, `apertium-tat-bak`, `apertium-tur-uzb` dictionaries) | **GPL-3.0** | kk Russian glosses; ky, ba, uz bridges (`lang-v14`) |
| «Хакасско-русский словарь» / под ред. О. В. Субраковой. — Новосибирск, 2006 | book edition (2006) | kjh morph/gloss |
| «Русско-кабардинский словарь» / издание Управления Кавказского учебного округа; сост. Л. Лопатинский. — Тифлис, 1890 | book edition (1890, public domain); machine-readable text layer and inversion created by the SayFable project from the printed edition | kbd lemma/gloss/sentiment |
| «Русско-удмуртский словарь» / Удмуртский НИИ истории, языка, литературы и фольклора; под ред. А. С. Бутолина. — Ижевск: Удгиз, 1942 | book edition (1942); machine-readable text layer and ru→udm inversion created by the SayFable project from the printed edition | udm gloss/sentiment enrichment |
| Warriner, A.B., Kuperman, V. & Brysbaert, M. (2013) affective norms | research norms (free for research use) | valence scoring behind every `*-sent.txt` |
| [FrequencyWords](https://github.com/hermitdave/FrequencyWords) (H. Dave; OpenSubtitles 2018, Russian top 50 000) | CC BY-SA 4.0 | `ru-rank.txt`: how common each Russian dictionary word is (`lang-v14`) |
| [ispell-lt](https://github.com/ispell-lt/ispell-lt) Hunspell dictionary `lt_LT` (Albertas Agejevas and contributors), via LibreOffice dictionaries | BSD-3-Clause | `lt-affix.txt`, `lt-stems.txt`: read-time analysis of Lithuanian word forms (`lang-v15`) |
| Latvian Hunspell dictionary `lv_LV` (Jānis Eisaks, dict.dv.lv), via LibreOffice dictionaries | **LGPL-2.1** | `lv-affix.txt`, `lv-stems.txt`: read-time analysis of Latvian word forms (`lang-v15`) |
| [Universal Dependencies](https://universaldependencies.org) treebanks, release branch (only treebanks without NC/ND terms): be HSE; ca AnCora; cs CAC, CLTT, PUD; da DDT; de GSD, PUD; el GUD; en EWT, PUD; es AnCora, GSD, PUD; fi FTB, OOD, PUD, TDT; fr GSD, PUD, Sequoia; hr SET; hy ArmTDP, BSUT; it PUD; ka GEOWIKI, GLC, GNC; ky KTMU, TueCL; lt ALKSNIS, HSE; lv LVTB; mdf JR; myv JR; nl Alpino, LassySmall; no Bokmaal; pl LFG, PUD; pt Bosque, GSD, PetroGold, Porttinari, PUD; ro RRT, SiMoNERo; ru GSD, PUD, Taiga; sk SNK; sl SSJ; sv PUD, Talbanken; tr BOUN, Kenet, Penn, PUD; uk ParlaMint | CC BY-SA 3.0/4.0, CC BY 4.0; pl LFG **GPL-3.0**; fr Sequoia **LGPL-LR** | which lemma a form shared by two words takes in the form tables (`<lang>-morph.txt`): the reading the annotated text gives it most often (`lang-v18`) |

## Version 14

`lang-v14` extends the gloss tables by checking entries against print dictionaries and by cross-checking with
machine translation. The Russian pack keeps Wiktionary's register marks (vulgar, colloquial, archaic…) and adds
word frequencies, so that a Russian translation is a neutral, common word. The open-source material above keeps
its licence; the v14 extension (the
dictionary-checked entries and their translations) is SayFable's own work, released under a proprietary
licence like the project's models.

## Version 15

`lang-v15` adds read-time analysis to Lithuanian and Latvian. A word missing from the form table is analysed by
the affix rules of the Hunspell dictionary (`<lang>-affix.txt`) over its roots (`<lang>-stems.txt`, each root with
its lemma, part of speech and flags). The forms are not expanded into a table. Lithuanian present and past roots
are linked to their infinitives through the current form table and the principal parts of Kaikki / Wiktextract
(CC BY-SA).

## Version 16

`lang-v16` rebuilds Lithuanian, Latvian and Croatian from the same sources. Wiktionary stress marks are removed
from the Lithuanian and Croatian form tables (forms and lemmas), the Lithuanian roots are relinked over the
cleaned table, and nine Latvian pronoun forms are assigned to the pronoun rather than to a rare homograph.

## Version 17

`lang-v17` releases the whole set under one tag; from now on every release carries all 44 packs. The Yakut,
Moksha, Udmurt, Erzya and Chuvash gloss tables are extended by checking against print dictionaries, as in
`lang-v14`; this extension is SayFable's own work under the same proprietary licence. The other packs carry the
same tables as before (Lithuanian, Latvian and Croatian as in `lang-v16`, English as in `lang-v13`, the rest as in
`lang-v14`). No new open source is added.

## Version 18

`lang-v18` settles homographs of the form tables by frequency: a word form that belongs to two words (Lithuanian
«gali» — «can» or a form of «gallium»; English «are» — the verb or the unit of area) takes the lemma it carries most
often in the Universal Dependencies treebanks of its language, where every word of real text is annotated with its
lemma. Only the lemma and part of speech of such rows change (11,647 rows in 30 packs); rows are neither added nor
removed, and forms the treebanks do not contain stay as they were. The Udmurt and Erzya gloss rows whose senses came
in alphabetical order (a dictionary read backwards) now start with the meaning of the word's own dictionary article
(Udmurt 909 rows, Erzya 116); the earlier senses follow. The other packs carry the same tables as in `lang-v17`.

## Notes

- Packs containing GiellaLT (LGPL-3.0) material: `lang-myv.zip`, `lang-mdf.zip`, `lang-udm.zip`.
  They are distributed as separate downloadable data files (not linked code); the LGPL source
  lexicons are available from the GiellaLT repositories above.
- Packs containing Apertium (GPL-3.0) material: `lang-sah.zip`, `lang-chv.zip`, and the
  enrichment portions of `lang-tt.zip` / `lang-tg.zip` / `lang-kk.zip` / `lang-ky.zip` / `lang-ba.zip` /
  `lang-uz.zip`, and the glosses of `lang-be.zip`. Same distribution model: standalone
  data assets, source lexicons available upstream.
- `lang-lv.zip` contains Hunspell `lv_LV` (LGPL-2.1) material: `lv-affix.txt`, `lv-stems.txt`. Same
  distribution model: standalone data assets; the source dictionary is available from LibreOffice dictionaries
  and dict.dv.lv.
- `lang-pl.zip` contains material derived from UD Polish-LFG (GPL-3.0) and `lang-fr.zip` from UD French-Sequoia
  (LGPL-LR): the lemma choice of some form-table rows. Same distribution model: standalone data assets; the
  treebanks are available from the Universal Dependencies repositories.
- All CC BY-SA derived tables inherit CC BY-SA for the data files themselves.
- Book-edition sources are cited by their printed editions: the machine-readable text layers
  were created by the SayFable project directly from those editions (OCR + structural
  inversion), so citations refer to the books themselves, not to any particular scan or
  file host.
- The build pipeline (extraction and packing scripts) lives in the SayFableUltra repository
  (`scripts/`), including `build_language_packs.py`, which produced these assets and their
  SHA-256 catalog.

## Text recognition models (`ocr-v*`)

Each OCR archive carries its own `ATTRIBUTION.md` (origin, training data, checksums) and `LICENSE` (Apache-2.0). The
Georgian and Armenian models are fine-tuned by SayFable from PP-OCRv6 small (PaddleOCR, Apache-2.0). Training data,
none of it distributed:

| Source | License | Used for |
|---|---|---|
| [Mozilla Common Voice](https://commonvoice.mozilla.org) sentence collections | CC0 1.0 | text of the synthetic training lines (ka, hy) |
| Public-domain works on [Georgian](https://ka.wikisource.org) and [Armenian Wikisource](https://hy.wikisource.org) (authors who died before 1956) | public domain; Wikisource transcriptions CC BY-SA 4.0 | text of the synthetic training lines (ka, hy) |
| Page scans of Soviet-era collected works on [Armenian Wikisource](https://hy.wikisource.org) (Wikimedia Commons) with their proofread text — Hovhannes Tumanyan, Nar-Dos, Aksel Bakunts, Raffi, Ghazaros Aghayan, Shirvanzade | public domain; proofread transcriptions by Wikisource contributors, CC BY-SA 4.0 | real text lines of the Armenian model, `ocr-v4` |
| Fonts: Noto Serif/Sans Georgian and Armenian, Google Sans, FiraGO (SIL OFL 1.1), DejaVu Sans (Bitstream Vera), BPG Georgian faces (GPL-2), Arian AMU Grqi (free licence of the Arian AMU fonts) | as listed | drawing the synthetic lines only — no font is distributed |
