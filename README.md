# SayFable models

The models and dictionaries the **SayFable** app downloads when a feature first needs them.

- **Everything runs on your phone.** No text, audio or page photo is sent anywhere.
- **Every download is checked** against a checksum built into the app before it is installed.
- **Our own models are sealed.** Our builds of Silero V5 CIS Base and Supertonic 3, the My Voice kits, our own text recognition models and the English ↔ Russian translator are published as sealed files that only the SayFable app opens. Third-party models used as published, the Kokoro model and its English pronunciation data, the Kabardian translator and the language packs are ordinary archives.
- **Apple's own engines stay available.** System voices, recognition and translation remain a fallback. They are part of iOS and are not distributed here.

## Reading aloud

| Model | What it does | Our work | Licence |
|---|---|---|---|
| [Silero V5 CIS Base](https://github.com/snakers4/silero-models) — Silero Team | 31 voices, 20 CIS languages | rebuilt for iOS; added speaker rows let every voice read every language | MIT |
| [silero-stress 1.5](https://github.com/snakers4/silero-stress) — Silero Team | Russian stress and ё | rebuilt for iOS | MIT |
| **My Voice** — ours | your own voice, learned on the phone from under a minute of your live recording in Russian; it reads Russian and 19 other CIS languages | the step of learning on Silero V5 CIS Base | proprietary |
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) — hexgrad | British English: 14 voices, seven of the authors and seven of ours; an optional download | rebuilt for iOS; own English voices | Apache-2.0; our voices proprietary |
| [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) — Supertone Inc. | 38 voices, each reading all 25 languages the app has language packs for — ten of the authors, three community voice styles by sam749 (openrail) and 25 of ours; the default voice where iOS alone had one | **SayFable's own version**: our Core ML conversion from the authors' ONNX with a 256-character text window (twice FluidInference's), int8 on the Neural Engine; recipe and vocoder by [FluidInference](https://huggingface.co/FluidInference/supertonic-3-coreml); sealed for the app | BigScience OpenRAIL-M (use restrictions apply); our conversion — for the app only |

**How Silero runs on iPhone.** The TorchScript model is rebuilt as five ONNX blocks, each checked against the original. The final audio step (iSTFT), the text normaliser and the tokenizer are written in Swift. The Ukrainian and Belarusian stress models and silero-stress are ported to Swift, with silero-stress's BERT in ONNX. In the original model a speaker reads only the languages they were recorded in. We added rows to the speaker tables: the speaker's Russian row plus the language's shift from Russian, so each of the 31 speakers reads any of the 20 languages. The original rows and voices are unchanged.

**My Voice.** The voice is learned on the phone: about a minute of known phrases, read live into the microphone and checked against the text shown, gives 7168 numbers of the person's own on top of Silero V5 CIS Base. The phrases are Russian; the voice reads Russian, and 19 more languages by the model's language shift. In those it sounds less like the person. The recording is deleted as soon as the voice is built, and the voice never leaves the phone. Cloning a voice requires the consent of the person whose voice it is.

**How Kokoro runs on iPhone.** The model is split into seven Core ML stages following [kokoro-coreml-ane](https://github.com/Jon-Schneider/kokoro-coreml-ane), a fork of [laishere/kokoro-coreml](https://github.com/laishere/kokoro-coreml) (Apache-2.0). The chain between the stages is written in Swift. Kokoro's phonemizer [misaki](https://github.com/hexgrad/misaki) (US and British English) is rewritten in Swift, with Apple NaturalLanguage in place of spaCy and our own English rules in place of espeak. The app offers it for one thing: English read with British pronunciation. The fourteen voices were chosen by ear among those that read the British phonemes without an error. Seven of them are real readers — three from [LibriTTS-R](https://www.openslr.org/141/), three from [Hi-Fi TTS](https://www.openslr.org/109/) and the reader of [LJ Speech](https://keithito.com/LJ-Speech-Dataset/); each is a weighted mix of trained Kokoro voices, fitted to its reader's recordings.

**Phonemization is our own.** The app contains no espeak. Text becomes sounds in our own Swift code: the misaki port with CMUdict and g2p_en for English, and our own text preparation (numbers, stress, ё) for Silero's languages.

**The voices are machine-generated speech.** The use-based restrictions of the BigScience OpenRAIL-M licence (paragraph 5 and Attachment A) apply to the Supertonic voices, and to the SayFable Voices under My Voice, which learned in part from them, and bind everyone who uses them — among them, to say that published speech is machine-generated and not to impersonate anyone without their consent. The app's Voice Terms carry them.

**Pronunciation data:** [misaki](https://github.com/hexgrad/misaki) lexicons (Apache-2.0), [CMU Pronouncing Dictionary](https://github.com/cmusphinx/cmudict) (BSD-2-Clause), [g2p_en](https://github.com/Kyubyong/g2p) (Apache-2.0), LIEPA stress annotations and g2p-lt-lexicon (CC BY 4.0), OpenSubtitles frequencies and Wiktionary forms (CC BY-SA).

## Listening

| Model | What it does | Our work | Licence |
|---|---|---|---|
| [Parakeet TDT 0.6b v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) — NVIDIA | speech recognition, 25 languages | used as published | CC BY 4.0 |

This product includes the model Parakeet TDT 0.6b v3 by NVIDIA, licensed under CC BY 4.0, in the [Core ML conversion by FluidInference](https://huggingface.co/FluidInference/parakeet-tdt-0.6b-v3-coreml) (Apache-2.0).

## Translation

| Model | What it does | Our work | Licence |
|---|---|---|---|
| English ↔ Russian — ours | literary translation | fine-tuned from [opus-mt-en-ru](https://huggingface.co/Helsinki-NLP/opus-mt-en-ru) (Apache-2.0) and [opus-mt-ru-en](https://huggingface.co/Helsinki-NLP/opus-mt-ru-en) (CC BY 4.0) | proprietary |
| Russian ↔ Kabardian — ours | translation | from [ru-kbd-bidirectional](https://huggingface.co/kubataba/ru-kbd-bidirectional), used with its author's permission | proprietary |
| [SMaLL-100](https://huggingface.co/alirezamsh/small100) — A. Mohammadshahi et al. | 32 languages, any pair | converted to ONNX | MIT |

## Speaker attribution and markup

| Model | What it does | Our work | Licence |
|---|---|---|---|
| [ModernBookNLP](https://huggingface.co/gasmichel/ModernBookNLP) — G. Michel, H. Attali, E. V. Epure, built on [ModernBERT-large](https://huggingface.co/answerdotai/ModernBERT-large) (Answer.AI) | who speaks each line of dialogue | rebuilt for iOS (Neural Engine) | MIT; ModernBERT Apache-2.0 |
| Language packs, 44 languages | word forms, names, glosses, mood of words | built from open dictionaries; `lang-v14` extended by checking against print dictionaries and cross-checking with machine translation; `lang-v15` analyses Lithuanian and Latvian word forms by Hunspell rules; `lang-v17` extends Yakut, Moksha, Udmurt, Erzya and Chuvash glosses the same way and releases all packs under one tag; `lang-v18` settles homographs by how often each reading occurs in the [Universal Dependencies](https://universaldependencies.org) treebanks and puts the word's own meaning first in Udmurt and Erzya glosses; `lang-v19` adds a list of 452 thousand Kabardian word forms that corrects recognized pages; `lang-v20` puts the pronoun first in the pronoun rows of 18 gloss tables | open sources keep their licence, the v14 extension is proprietary — see [ATTRIBUTION.md](ATTRIBUTION.md) |

## Text recognition from images

| Model | What it does | Our work | Licence |
|---|---|---|---|
| [PP-OCRv6 medium](https://huggingface.co/PaddlePaddle/PP-OCRv6_medium_rec_onnx) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads Latin-script lines Apple Vision cannot | trimmed to Latin characters | Apache-2.0 |
| [PP-OCRv5 Cyrillic](https://huggingface.co/PaddlePaddle/cyrillic_PP-OCRv5_mobile_rec_onnx) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads Cyrillic lines Apple Vision cannot | used as published | Apache-2.0 |
| [PP-OCRv5 Greek](https://huggingface.co/PaddlePaddle/el_PP-OCRv5_mobile_rec_onnx) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads modern Greek lines, which Apple Vision cannot | used as published | Apache-2.0 |
| SayFable Georgian, from [PP-OCRv6 small](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads Georgian lines (Mkhedruli and Mtavruli), which Apple Vision cannot | fine-tuned on synthetic lines from CC0 and public-domain text, a Georgian dictionary of 165 characters; sealed | Apache-2.0 |
| SayFable Armenian, from [PP-OCRv6 small](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads Armenian lines in the reformed and the classical spelling, which Apple Vision cannot | fine-tuned the same way, an Armenian dictionary of 179 characters, with a second round on real lines from scans of Soviet-era public-domain editions on [Armenian Wikisource](https://hy.wikisource.org) — see [ATTRIBUTION.md](ATTRIBUTION.md); sealed | Apache-2.0 |
| SayFable Kabardian, from [PP-OCRv5 Cyrillic](https://huggingface.co/PaddlePaddle/cyrillic_PP-OCRv5_mobile_rec_onnx) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads Kabardian lines, which Apple Vision cannot | fine-tuned on lines of printed Kabardian books and on synthetic Kabardian and Russian lines, with the same 850 characters; the books themselves are not distributed; sealed | Apache-2.0 |

## Voices and the data behind them

Our voices were trained on [LibriVox](https://librivox.org) (public domain), [LJ Speech](https://keithito.com/LJ-Speech-Dataset/) (public domain), [Mozilla Common Voice](https://commonvoice.mozilla.org) (CC0 1.0), the [LIEPA recordings](https://huggingface.co/datasets/meldynamics/liepa-tts) of Vilnius University (CC BY 4.0), the [Estonian news speech corpus](https://doi.org/10.15155/9-00-0000-0000-0000-001ABL) of the University of Tartu (CC BY), [LibriTTS-R](https://www.openslr.org/141/) and [Hi-Fi TTS](https://www.openslr.org/109/) (CC BY 4.0), and on synthetic speech of [Silero V5 CIS Base](https://github.com/snakers4/silero-models) (MIT), [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache-2.0) and Supertonic 3 by Supertone Inc. (BigScience OpenRAIL-M). No recording is distributed. Voice names are our own and do not identify the speakers. The licensors do not endorse these models.

## Licences in short

- **Third-party models** keep their original licence. Each download carries it and an `ATTRIBUTION.md` saying what was changed.
- **Our own models** are © SIA Copper Line. Their terms are in `LICENCE.txt` and their data sources in `ATTRIBUTION.md` inside each download.
- **The Supertonic voices**, the SayFable Voices under My Voice and every voice made from them carry the use-based restrictions of the BigScience OpenRAIL-M licence (Supertonic 3).
- **Libraries in the app:** [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT), [FluidAudio](https://github.com/FluidInference/FluidAudio) (Apache-2.0), [SwiftSoup](https://github.com/scinfu/SwiftSoup) (MIT), [ZIPFoundation](https://github.com/weichsel/ZIPFoundation) (MIT), [FeedKit](https://github.com/nmdias/FeedKit) (MIT).

## For developers

Release tags the current app downloads:

| Feature | Tags |
|---|---|
| Silero | `silero-cis-base-v1`, `v5.3` (Russian stress) |
| My Voice | `my-voice-v3`, `my-voice-cis-v1`, `my-voice-supertonic-v1` |
| Kokoro | `kokoro-model-v3`, `kokoro-lang-en-v2`, `kokoro-voices-v9` (sealed) |
| Supertonic 3 | `supertonic-v4` (sealed) |
| Recognition | `parakeet-v1` |
| Translation | `ru-en-translate-v3`, `kbd-translate-v2`, `translate-v1` |
| Speaker attribution | `qa-v3` (sealed) |
| Text recognition | `ocr-v6` (Latin, Cyrillic, Greek; Kabardian, Georgian, Armenian sealed) |
| Language packs | `lang-v20` (all 44 packs) |

### Kept for the desktop translator

[kabardian-translator](https://pypi.org/project/kabardian-translator/), our Russian ↔ Kabardian translator for macOS, Windows and Linux, downloads its models from this repository. The app does not use these releases:

| Release | What it is | Licence |
|---|---|---|
| `translate-madlad-v1` | [MADLAD-400 3B MT](https://huggingface.co/google/madlad400-3b-mt) for 36 languages, converted to Core ML | Apache-2.0 |
| `baltic-sayfable-v1` | speech in Latvian, Lithuanian and Estonian: 18 voices, our own Piper (VITS) model | proprietary |
| `v5.1` | the same 31 voices as `silero-cis-base-v1` with the Ukrainian and Belarusian stress models | MIT |
| `lang-v2`, `lang-v4`, `lang-v7`, `lang-v13` | the Latvian, Estonian, Lithuanian and Russian packs in the versions it was built with | see [ATTRIBUTION.md](ATTRIBUTION.md) |
| `kbd-translate-v1` | the first Russian ↔ Kabardian model, for versions 3.0.0–3.0.2 | proprietary |

It shares `kbd-translate-v2`, `translate-v1` and `v5.3` with the app.

Releases that nothing downloads any more were withdrawn on 30 and 31 December 2026. Each release keeps the licence and attribution it was published with.
