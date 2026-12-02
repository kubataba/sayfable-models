# Language pack attribution

Releases `lang-v1` … `lang-v13`. The app downloads each pack from the tag of its latest version: `lang-v13` (en, de,
es, fr, it, pt, ru, tr), `lang-v8` (sl), `lang-v7` (lt), `lang-v6` (be), `lang-v4` (et), `lang-v2` (27 packs) and
`lang-v1` (kbd, kjh, sah, tg, udm). 44 packs in all.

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
| «Хакасско-русский словарь» / под ред. О. В. Субраковой. — Новосибирск, 2006 | book edition (2006) | kjh morph/gloss |
| «Русско-кабардинский словарь» / издание Управления Кавказского учебного округа; сост. Л. Лопатинский. — Тифлис, 1890 | book edition (1890, public domain); machine-readable text layer and inversion created by the SayFable project from the printed edition | kbd lemma/gloss/sentiment |
| «Русско-удмуртский словарь» / Удмуртский НИИ истории, языка, литературы и фольклора; под ред. А. С. Бутолина. — Ижевск: Удгиз, 1942 | book edition (1942); machine-readable text layer and ru→udm inversion created by the SayFable project from the printed edition | udm gloss/sentiment enrichment |
| Warriner, A.B., Kuperman, V. & Brysbaert, M. (2013) affective norms | research norms (free for research use) | valence scoring behind every `*-sent.txt` |

## Notes

- Packs containing GiellaLT (LGPL-3.0) material: `lang-myv.zip`, `lang-mdf.zip`, `lang-udm.zip`.
  They are distributed as separate downloadable data files (not linked code); the LGPL source
  lexicons are available from the GiellaLT repositories above.
- Packs containing Apertium (GPL-3.0) material: `lang-sah.zip`, `lang-chv.zip`, and the
  enrichment portions of `lang-tt.zip` / `lang-tg.zip`, and the glosses of `lang-be.zip`. Same distribution model: standalone
  data assets, source lexicons available upstream.
- All CC BY-SA derived tables inherit CC BY-SA for the data files themselves.
- Book-edition sources are cited by their printed editions: the machine-readable text layers
  were created by the SayFable project directly from those editions (OCR + structural
  inversion), so citations refer to the books themselves, not to any particular scan or
  file host.
- The build pipeline (extraction and packing scripts) lives in the SayFableUltra repository
  (`scripts/`), including `build_language_packs.py`, which produced these assets and their
  SHA-256 catalog.
