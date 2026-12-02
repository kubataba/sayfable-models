# sayfable-models

Models and data for the **SayFable** iOS app, downloaded on demand at runtime. Everything runs **on the device** —
ONNX Runtime, Core ML (CPU and Neural Engine) or plain table lookups. No text, audio or page image leaves the phone.
The app checks the SHA-256 of every download against its built-in catalog before installing it.

Each model is offered alongside an Apple system path (system voices, Speech, Translation, Vision, NaturalLanguage),
which stays available as a fallback. Apple's frameworks are part of iOS and are not distributed here.

## Releases used by the current app

### Speech synthesis

| Release | Asset | What it is | Licence |
|---|---|---|---|
| **`kokoro-model-v3`** | `kokoro-model-v3.zip` (77 MB) | **Kokoro-82M v1.0** in Core ML as one shared decoder (the authors' own) plus the authors' unchanged English text half | Apache-2.0 (hexgrad); conversion laishere/kokoro-coreml, Apache-2.0 |
| **`kokoro-family-baltic-v1`** | `kokoro-family-baltic-v1.zip` (27 MB) | Kokoro text half fine-tuned by SayFable for **Latvian, Lithuanian, Estonian and Finnish**; runs with the shared decoder of `kokoro-model-v3` | ours (proprietary) over Apache-2.0 base; training data in its `ATTRIBUTION.md` |
| **`kokoro-voices-v6`** | `kokoro-voices-v6.zip` (14 MB) | 118 Kokoro voices: 81 English (authors' voices, mixtures of them, LibriTTS-R and Hi-Fi TTS timbres) and 37 own speakers | authors' voices Apache-2.0; own voices proprietary; sources CC BY 4.0 / CC0 1.0 / public domain — see its `ATTRIBUTION.md` |
| **`kokoro-lang-en-v2`** | `kokoro-lang-en-v2.zip` (10 MB) | English pronunciation: misaki US and GB lexicons, CMUdict, g2p_en weights, name pronunciations | misaki Apache-2.0 (hexgrad); CMUdict BSD-2-Clause (Carnegie Mellon University); g2p_en Apache-2.0 (Kyubyong Park, Jongseok Kim); `en-names.dict` ours |
| **`kokoro-lang-baltic-v1`** | `kokoro-lang-baltic-v1.zip` (4 MB) | Lithuanian and Estonian pronunciation dictionaries | LIEPA annotations CC BY 4.0, g2p-lt-lexicon CC BY 4.0, OpenSubtitles frequencies CC BY-SA 4.0, Kaikki CC BY-SA 3.0 |
| **`my-voice-v2`** | `my-voice-v2.zip` (51 MB) | **My Voice**: our voice encoder turns under a minute of the user's own recording into a Kokoro voice (English, Latvian, Lithuanian, Estonian, Finnish); the recording is deleted once the voice is built | encoder ours (proprietary); recording phrases public domain (Harvard sentences) and CC0 1.0 (Common Voice). Cloning a voice requires the consent of its owner |
| **`v5.4`** | `silero_v5_full.zip` (88 MB) | **Silero V5 CIS Base**: five ONNX blocks and the Ukrainian and Belarusian stress models; 31 speakers, each reading any of the model's 20 CIS languages through a language shift of its own speaker rows | MIT (Silero Team) |
| **`v5.5`** | `silero_baltic.zip` (82 MB) | **Silero Baltic family**: 24 own speakers reading Latvian, Lithuanian, Estonian and Finnish, and one vocoder for all Silero voices (the authors', unchanged) | family weights ours (proprietary) over MIT base; training data in its `ATTRIBUTION.md` |
| **`v5.3`** | `silero_ru_stress.zip` (30 MB) | Russian stress and ё: port of **silero-stress 1.5** (accentor, exceptions, BERT homograph solver, phrase rules); required by the Russian Silero voices | MIT (Silero Team) |

Training data of our fine-tuned voices (none of it is distributed with the models): Mozilla Common Voice (CC0 1.0),
LibriVox (public domain), LIEPA speech-synthesis recordings by Vilnius University in the meldynamics/liepa-tts edition
(CC BY 4.0), Speech Corpus of Estonian News Sentences, University of Tartu (CC BY), LibriTTS-R and Hi-Fi Multi-Speaker
English TTS (CC BY 4.0). Voice names in the app are our own and do not identify the speakers; the licensors do not
endorse these models.

### Speech recognition

| Release | Asset | What it is | Licence |
|---|---|---|---|
| **`parakeet-v1`** | `parakeet-v3.zip` (444 MB) | **Parakeet TDT 0.6b v3** by NVIDIA, Core ML conversion by FluidInference, unmodified; 25 languages with punctuation and word timings | model CC BY 4.0 (NVIDIA); conversion Apache-2.0 (FluidInference) |
| **`te-v3`** | `silero_te_punct.zip` (64 MB) | **Silero TE v2** punctuation and capitalisation (en, de, es, ru), ONNX — used only on the Apple recognition path, mainly for Russian | MIT (Silero Team) |

This product includes the model Parakeet TDT 0.6b v3 by NVIDIA, licensed under CC BY 4.0.

### Translation

| Release | Asset | What it is | Licence |
|---|---|---|---|
| **`ru-en-translate-v2`** | `ru-en-translate-v2.zip` (155 MB) | English ↔ Russian: two MarianMT models fine-tuned by SIA Copper Line on literary prose; en→ru int8 ONNX, ru→en Core ML for the Neural Engine | ours (proprietary). Bases: Helsinki-NLP opus-mt-en-ru (Apache-2.0), opus-mt-ru-en (CC BY 4.0); sources in its `ATTRIBUTION.md` |
| **`kbd-translate-v2`** | `kbd-translate-v2.zip` (79 MB) | Russian ↔ Kabardian: one bidirectional MarianMT model, int8 ONNX | ours (proprietary), with the model author's permission (`PERMISSION.md`); source model kubataba/ru-kbd-bidirectional v2, CC BY-NC 4.0 |
| **`translate-v1`** | `translate_small100.zip` (289 MB) | **SMaLL-100**: one model for 32 languages, any pair; vocabulary trimmed, int8 ONNX, weights not retrained | MIT (Alireza Mohammadshahi et al.; teacher facebook/m2m100_418M, MIT) |

### Text analysis

| Release | Asset | What it is | Licence |
|---|---|---|---|
| **`qa-v2`** | `quote_attribution.zip` (390 MB) | **Quotation attribution** — which character speaks each line: ModernBookNLP (ModernBERT-large encoder in Core ML + pair scorer), weights not retrained | MIT (Gaspard Michel, Hugo Attali, Elena V. Epure); ModernBERT-large Apache-2.0 (Answer.AI) |
| **`lang-v1`, `lang-v2`, `lang-v4`, `lang-v6`, `lang-v7`, `lang-v8`, `lang-v13`** | 44 × `lang-<id>.zip` | **Language packs**: morphology (word form → lemma + part of speech), proper-name gazetteer, glosses for the immersive reader, sentiment valence. One pack per language; each pack sits at the tag of its latest version (below) | per source — see [ATTRIBUTION.md](ATTRIBUTION.md) |

Where each language pack is:

| Tag | Packs |
|---|---|
| `lang-v13` | en, de, es, fr, it, pt, ru, tr |
| `lang-v8` | sl |
| `lang-v7` | lt |
| `lang-v6` | be |
| `lang-v4` | et |
| `lang-v2` | az, ba, bg, ca, chv, cs, da, el, fi, hr, hu, hy, ka, kk, ky, lv, mdf, myv, nl, no, pl, ro, sk, sv, tt, uk, uz |
| `lang-v1` | kbd, kjh, sah, tg, udm |

### Page recognition (book from page photos)

| Release | Asset | What it is | Licence |
|---|---|---|---|
| **`ocr-v1`** | `ocr_latin.zip` (27 MB) | **PP-OCRv6 medium** text-line recognizer, trimmed to non-CJK characters, float16 storage — Latin-script languages Apple Vision lacks (Latvian, Lithuanian, Estonian…) | Apache-2.0 (PaddlePaddle Authors) |
| **`ocr-v1`** | `ocr_cyrillic.zip` (7 MB) | **cyrillic PP-OCRv5 mobile** text-line recognizer, unmodified — Cyrillic-script languages Vision lacks (Belarusian, Kazakh, Tatar, Kabardian, Bulgarian, Serbian…) | Apache-2.0 (PaddlePaddle Authors) |

Apple Vision finds the text lines on the page; these models only read the lines.

## Earlier releases

All other tags are assets of earlier app builds. The current app does not download them; they stay online for builds
that still use them and for reference:

- Kokoro: `kokoro-model-v1`, `kokoro-model-v2`, `kokoro-family-slavic-v1` (Russian, Ukrainian and Belarusian are read by
  Silero since build 16), `kokoro-voices-en-v1`, `kokoro-voices-en-v2`, `kokoro-voices-v3`, `kokoro-voices-v4`,
  `kokoro-voices-v5`, `kokoro-lang-en-v1`
- Silero: `v1.1`, `v5.0`, `v5.1`, `v5.2`; stress `v2.1`; punctuation `v2.0` (superseded by `te-v3`)
- Piper and own Piper-based voices: `v3.0`, `v4.0`, `piper-en-v1`, `piper-et-v1`, `piper-lt-v1`, `sayfable-tts-v1`,
  `sayfable-tts-v2`, `sayfable-tts-v3`, `baltic-sayfable-v1`, `voice-bank-v5`
- Voice conversion: `openvoice-v1`, `openvoice-v2`, `openvoice-v3`, `my-voice-v1`
- Translation: `ru-en-translate-v1`, `kbd-translate-v1`, `translate-madlad-v1`
- Quotation attribution: `qa-v1`
- Language packs superseded by a later tag of the same pack: `lang-v3`, `lang-v5`, `lang-v9`, `lang-v10`, `lang-v11`

Each release keeps the licence and attribution it was published with.

## Software libraries in the app

ONNX Runtime (MIT, Microsoft), FluidAudio (Apache-2.0, FluidInference), SwiftSoup (MIT), ZIPFoundation (MIT),
FeedKit (MIT).

## Licence summary

- **Third-party models used unchanged or only converted** — Kokoro-82M (Apache-2.0), Silero V5 CIS Base, silero-stress
  and Silero TE (MIT), Parakeet TDT 0.6b v3 (CC BY 4.0), SMaLL-100 (MIT), ModernBookNLP (MIT) with ModernBERT
  (Apache-2.0), PP-OCRv6 / PP-OCRv5 (Apache-2.0). Each archive carries the original licence text and an
  `ATTRIBUTION.md` describing what was changed.
- **Our own models** — Kokoro Baltic family, own Kokoro and Silero voices, Silero Baltic family, My Voice encoder,
  ru↔en and ru↔kbd translators: proprietary, © SIA Copper Line; terms in each archive's `LICENCE.txt`, data sources in
  its `ATTRIBUTION.md`.
- **Language-pack tables** — derived from Kaikki/Wiktextract (CC BY-SA), Russian Wiktionary (CC BY-SA), GiellaLT
  (LGPL-3.0), Apertium (GPL-3.0), GrammarDB (CC BY-SA 4.0), Sloleks 3.0 and sloWNet 3.1 (CC BY-SA 4.0), Warriner et al.
  (2013) valence norms, and printed dictionaries (1890, 1942, 2006); per-source details in
  [ATTRIBUTION.md](ATTRIBUTION.md). The tables are distributed as separate data files, not linked code.
