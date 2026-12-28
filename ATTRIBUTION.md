# Attribution — language packs, text recognition, voices

## Language packs (`lang-v*`)

Releases `lang-v1` … `lang-v20`. Since `lang-v17` all 44 packs share one version and are released together:
the app downloads every pack from `lang-v20`.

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
| [adiga-ai/circassian-parallel-corpus](https://huggingface.co/datasets/adiga-ai/circassian-parallel-corpus) (Kabardian side, cleaned by the curator) and [anzorq/kbd-ru](https://huggingface.co/datasets/anzorq/kbd-ru) | CC BY 4.0; MIT | `kbd-forms.txt`: Kabardian word forms with their counts (`lang-v19`) |
| Printed Kabardian books — only the list of word forms and how often they occur, no text: Alim Keshokov, collected works in 6 volumes («Эльбрус», Nalchik, 2006); Elberd Malbakhov, «Ӏуащхьэмахуэ кӏуэ гъуэгур шынагъуэт»; books of the International Centre for Circassian Studies library (iccs.synthasite.com: «История кабардино-черкесской литературы» 1–2, «Ӏутӏыж», «Хьэфӏыцӏэ», «Тӏымыж», «Ӏуащхьэмахуэ» 2008, «Нартхэр», proverbs, toasts, Zhemykhue's humour, a short dictionary and grammar); Ch. Perrault's tales in Kabardian; the booklets «ЛӀахэм къахэтэджыкӀыжам дауэ уеплърэ» and «Сыт дэ дыщӀэпсэур» | word-form list (facts of the language); the books are not distributed | `kbd-forms.txt`: forms checked against the books' own text layers (`lang-v19`) |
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

## Version 19

`lang-v19` adds to the Kabardian pack a table of 452 thousand word forms with their counts (`kbd-forms.txt`). After a page is
recognized, a word the table does not know is checked against it: a word torn by a space, a hyphen left inside a word, or one letter
the recognizer confuses (ь/ы, й/и, ц/щ, a lost palochka) is corrected when exactly one known form fits. The forms come from the
parallel corpora above and from printed Kabardian books — of the books only the list of forms and their counts is used, no text.
The other 43 packs carry the same tables as in `lang-v18`.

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

Since `ocr-v6` SayFable's own models (Kabardian, Georgian, Armenian) are sealed. Each OCR archive carries its own `ATTRIBUTION.md` (origin, training data, checksums) and `LICENSE` (Apache-2.0). The
Georgian and Armenian models are fine-tuned by SayFable from PP-OCRv6 small (PaddleOCR, Apache-2.0). Training data,
none of it distributed:

| Source | License | Used for |
|---|---|---|
| [Mozilla Common Voice](https://commonvoice.mozilla.org) sentence collections | CC0 1.0 | text of the synthetic training lines (ka, hy) |
| Public-domain works on [Georgian](https://ka.wikisource.org) and [Armenian Wikisource](https://hy.wikisource.org) (authors who died before 1956) | public domain; Wikisource transcriptions CC BY-SA 4.0 | text of the synthetic training lines (ka, hy) |
| Page scans of Soviet-era collected works on [Armenian Wikisource](https://hy.wikisource.org) (Wikimedia Commons) with their proofread text — Hovhannes Tumanyan, Nar-Dos, Aksel Bakunts, Raffi, Ghazaros Aghayan, Shirvanzade | public domain; proofread transcriptions by Wikisource contributors, CC BY-SA 4.0 | real text lines of the Armenian model, `ocr-v4` |
| Lines of printed Kabardian books — Alim Keshokov, collected works in 6 volumes («Эльбрус», Nalchik, 2006), labelled with the books' own text layers — and synthetic Kabardian and Russian lines | the books are not distributed; their line images are used for training only | real text lines of the Kabardian model, `ocr-v5` (sealed in `ocr-v6`) |
| Fonts: Noto Serif/Sans Georgian and Armenian, Google Sans, FiraGO (SIL OFL 1.1), DejaVu Sans (Bitstream Vera), BPG Georgian faces (GPL-2), Arian AMU Grqi (free licence of the Arian AMU fonts) | as listed | drawing the synthetic lines only — no font is distributed |

## Voices (`silero-cis-base-v1`, `sayfable-voices-v*`, `my-voice-*`, `kokoro-*`, `supertonic-*`)

Each voice release carries its own `ATTRIBUTION.md` — for SayFable Voices voice by voice, with every recording source — and the licence
texts. In short:

| Release | What it is | Built from | Licence |
|---|---|---|---|
| `silero-cis-base-v1` | Silero Models V5 CIS Base, 31 voices, 20 languages, as five ONNX blocks; 558 speaker rows added, each a voice's Russian row plus a language's shift | [snakers4/silero-models](https://github.com/snakers4/silero-models), Silero Team | MIT |
| `sayfable-voices-v3` | for earlier app builds — SayFable Voices: 86 voices × Russian, English, Latvian, Lithuanian, Estonian, Finnish | fine-tuned from Silero V5 CIS Base on 67.1 hours: live recordings 51.6 h (77 %) — [LibriVox](https://librivox.org) (public domain), [LJ Speech](https://keithito.com/LJ-Speech-Dataset/) (public domain), [LibriTTS-R](https://www.openslr.org/141/) and [Hi-Fi TTS](https://www.openslr.org/109/) (CC BY 4.0), the [LIEPA recordings](https://huggingface.co/datasets/meldynamics/liepa-tts) (CC BY 4.0), the [Estonian news speech corpus](https://doi.org/10.15155/9-00-0000-0000-0000-001ABL) (CC BY), [Mozilla Common Voice](https://commonvoice.mozilla.org) (CC0 1.0); synthetic speech — Supertonic 3 by Supertone Inc. 8.5 h (BigScience OpenRAIL-M), Silero V5 CIS Base 4.9 h (MIT), [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) 2.2 h (Apache-2.0) | proprietary; a **Derivative of Supertonic 3**: the use-based restrictions of OpenRAIL-M (paragraph 5 and Attachment A) apply to the model and to every voice made from it |
| `pronunciation-v1` | for earlier app builds — pronunciation data for English, Lithuanian and Estonian | misaki US lexicon (Apache-2.0), CMU Pronouncing Dictionary (BSD-2-Clause), g2p_en (Apache-2.0), LIEPA stress (CC BY 4.0); SayFable's dictionary of names | as listed; the names dictionary proprietary |
| `my-voice-v3` | the step of learning a person's own voice on SayFable Voices, the aligners, the print model, the phrases | SayFable Voices; the tone colour extractor of [OpenVoice V2](https://github.com/myshell-ai/OpenVoice) (MIT); Harvard sentences (public domain), Common Voice sentences (CC0 1.0) | proprietary; OpenRAIL-M restrictions as SayFable Voices |
| `my-voice-cis-v1` | the step of learning a person's own voice on Silero V5 CIS Base, read in Russian and 19 other CIS languages; prints of the base's Russian voices | Silero V5 CIS Base (MIT); OpenVoice V2 (MIT) | proprietary |
| `my-voice-supertonic-v1` | the backward passes of Supertonic 3 and a speaker model, as Core ML: the app learns a person's own Supertonic voice on the device | Supertonic 3 (Supertone Inc., BigScience Open RAIL-M); ECAPA-TDNN trained on VoxCeleb ([SpeechBrain](https://github.com/speechbrain/speechbrain), Apache-2.0) | BigScience Open RAIL-M |
| `kokoro-*` | Kokoro-82M in Core ML; `kokoro-voices-v8` — fourteen voices read with British pronunciation: `bm_daniel`, `bm_george`, `bm_fable`, `bf_emma`, `bf_isabella`, `bf_lily`, `bf_alice` of the authors and seven of ours; earlier releases also hold the Kokoro Baltic family | [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache-2.0); LibriTTS-R and Hi-Fi TTS (CC BY 4.0), LJ Speech (public domain); for the Baltic family Baltic and Finnish speech as for SayFable Voices | Apache-2.0; our voices and the Baltic family proprietary |
| `supertonic-*` | Supertonic 3 (v1.7.3) in Core ML for the Neural Engine; `supertonic-v3` and `supertonic-v4` (sealed) — text encoder, duration predictor and vector estimator converted by SayFable from the authors' ONNX with a 256-character window (vector estimator int8), FluidInference's vocoder; `supertonic-v4` — 38 voices: the authors' ten, 25 of ours learnt against LibriTTS-R, Hi-Fi TTS (CC BY 4.0), LJ Speech, LibriVox (public domain), Common Voice (CC0) and one reader's own recording used with his consent, and three community voice styles F6–F8 by saurabhv749 (sam749), made with [supertonic3-voice-clone](https://github.com/saurabhv749/supertonic3-voice-clone) (MIT) and published in the Space [sam749/supertonic3-custom-styles](https://huggingface.co/spaces/sam749/supertonic3-custom-styles) (openrail), offered as unnamed narrator voices; `supertonic-v1` — FluidInference's conversion | [Supertone/supertonic-3](https://huggingface.co/Supertone/supertonic-3), Supertone Inc.; conversion recipe and vocoder — [FluidInference](https://huggingface.co/FluidInference/supertonic-3-coreml) | BigScience OpenRAIL-M: the use-based restrictions (paragraph 5 and Attachment A) apply to everyone who uses these voices; our conversion is sealed for the app (`LICENCE.txt`); the release's `ATTRIBUTION.md` lists our changes |

No recording is distributed. A voice made with My Voice is built only from the person's own live recording. All voices are
machine-generated speech. The licensors do not endorse these models.

## Speaker attribution (`qa-v3`)

| Release | What it is | Built from | Licence |
|---|---|---|---|
| `quote_attribution.sealed` | who speaks each line of an English novel, in Core ML | ModernBERT-large quotation attribution of [ModernBookNLP](https://github.com/gasmichel/ModernBookNLP_QA): G. Michel, H. Attali, E. V. Epure, "Fast and Accurate Quotation Attribution in Literary Texts", 2026 | see the release |
| `quote_attribution_cast.sealed` | the people of an English novel, by name and by role: the small entity tagger in Core ML, its first layer only, 8 bits | [BookNLP](https://github.com/booknlp/booknlp), D. Bamman (MIT); trained on [LitBank](https://github.com/dbamman/litbank) (CC BY 4.0) and the authors' annotated books; vocabulary of Google BERT (Apache-2.0) | MIT |
