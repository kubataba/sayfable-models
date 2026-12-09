# SayFable models

The models and dictionaries the **SayFable** app downloads when a feature first needs them.

- **Everything runs on your phone.** No text, audio or page photo is sent anywhere.
- **Every download is checked** against a checksum built into the app before it is installed.
- **Apple's own engines stay available.** System voices, recognition and translation remain a fallback. They are part of iOS and are not distributed here.

## Reading aloud

| Model | What it does | Our work | Licence |
|---|---|---|---|
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) — hexgrad | English: 28 authors' voices and 53 of ours | rebuilt for iOS; own English voices | Apache-2.0 |
| Kokoro Baltic family — ours | Latvian, Lithuanian, Estonian, Finnish; English for its own speakers | fine-tuned from Kokoro-82M on Baltic, Finnish and English speech | proprietary |
| [Silero V5 CIS Base](https://github.com/snakers4/silero-models) — Silero Team | 31 voices, 20 CIS languages | rebuilt for iOS; added speaker rows let every voice read every language | MIT |
| Silero Baltic family — ours | 24 Latvian, Lithuanian, Estonian and Finnish voices | fine-tuned from Silero V5 CIS Base | proprietary |
| [silero-stress 1.5](https://github.com/snakers4/silero-stress) — Silero Team | Russian stress and ё | rebuilt for iOS | MIT |
| My Voice encoder — ours | a voice built from your own short recording | trained on English and Baltic speech in Kokoro's voice space | proprietary |

**How Kokoro runs on iPhone.** The model is split into seven Core ML stages following [kokoro-coreml-ane](https://github.com/Jon-Schneider/kokoro-coreml-ane), a fork of [laishere/kokoro-coreml](https://github.com/laishere/kokoro-coreml) (Apache-2.0), and runs on the processor and the Neural Engine. The chain between the stages is written in Swift. Kokoro's phonemizer [misaki](https://github.com/hexgrad/misaki) (US and British English) is rewritten in Swift, with Apple NaturalLanguage in place of spaCy and our own English rules in place of espeak.

**Phonemization is our own.** The app contains no espeak. Text becomes sounds in our own Swift code: the misaki port with CMUdict and g2p_en for English, our own phonemizers for Latvian, Lithuanian, Estonian and Finnish, and our own text preparation (numbers, stress, ё) for Silero's languages.

**Our English voices.** Kokoro's authors ship a set of voices; we added 53 English voices of real readers: 43 from [LibriTTS-R](https://www.openslr.org/141/) and 10 from [Hi-Fi TTS](https://www.openslr.org/109/). Each voice is a weighted mix of trained Kokoro voices, with the weights fitted to its reader's real recordings, then checked for intelligibility and tempo. The Baltic family and the My Voice encoder were trained on the same English corpora, so our own speakers and your own voice can read English too.

**How Silero runs on iPhone.** The TorchScript model is rebuilt as five ONNX blocks, each checked against the original. The final audio step (iSTFT), the text normaliser and the tokenizer are written in Swift. The Ukrainian and Belarusian stress models and silero-stress are ported to Swift, with silero-stress's BERT in ONNX. In the original model a speaker reads only the languages they were recorded in. We added rows to the speaker tables: the speaker's Russian row plus the language's average shift from Russian, so each of the 31 speakers reads any of the 20 languages without the accent of their own language. The original rows and voices are unchanged.

**Pronunciation data:** [misaki](https://github.com/hexgrad/misaki) lexicons (Apache-2.0), [CMU Pronouncing Dictionary](https://github.com/cmusphinx/cmudict) (BSD-2-Clause), [g2p_en](https://github.com/Kyubyong/g2p) (Apache-2.0), LIEPA stress annotations and g2p-lt-lexicon (CC BY 4.0), OpenSubtitles frequencies and Wiktionary forms (CC BY-SA).
**My Voice:** the recording is deleted as soon as the voice is built. Cloning a voice requires the consent of the person whose voice it is.

## Listening

| Model | What it does | Our work | Licence |
|---|---|---|---|
| [Parakeet TDT 0.6b v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) — NVIDIA | speech recognition, 25 languages | used as published | CC BY 4.0 |
| [Silero TE v2](https://github.com/snakers4/silero-models) — Silero Team | punctuation for Apple's dictation | converted to ONNX | MIT |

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
| Language packs, 44 languages | word forms, names, glosses, mood of words | built from open dictionaries; `lang-v14` extended by checking against print dictionaries and cross-checking with machine translation; `lang-v15` analyses Lithuanian and Latvian word forms by Hunspell rules; `lang-v17` extends Yakut, Moksha, Udmurt, Erzya and Chuvash glosses the same way and releases all packs under one tag; `lang-v18` settles homographs by how often each reading occurs in the [Universal Dependencies](https://universaldependencies.org) treebanks and puts the word's own meaning first in Udmurt and Erzya glosses; `lang-v19` adds a list of Kabardian word forms | open sources keep their licence, the v14 extension is proprietary — see [ATTRIBUTION.md](ATTRIBUTION.md) |

## Text recognition from images

| Model | What it does | Our work | Licence |
|---|---|---|---|
| [PP-OCRv6 medium](https://huggingface.co/PaddlePaddle/PP-OCRv6_medium_rec_onnx) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads Latin-script lines Apple Vision cannot | trimmed to Latin characters | Apache-2.0 |
| [PP-OCRv5 Cyrillic](https://huggingface.co/PaddlePaddle/cyrillic_PP-OCRv5_mobile_rec_onnx) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads Cyrillic lines Apple Vision cannot | used as published | Apache-2.0 |
| [PP-OCRv5 Greek](https://huggingface.co/PaddlePaddle/el_PP-OCRv5_mobile_rec_onnx) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads modern Greek lines, which Apple Vision cannot | used as published | Apache-2.0 |
| SayFable Georgian, from [PP-OCRv6 small](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads Georgian lines (Mkhedruli and Mtavruli), which Apple Vision cannot | fine-tuned on synthetic lines from CC0 and public-domain text, a Georgian dictionary of 165 characters | Apache-2.0 |
| SayFable Armenian, from [PP-OCRv6 small](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads Armenian lines in the reformed and the classical spelling, which Apple Vision cannot | fine-tuned the same way, an Armenian dictionary of 179 characters; `ocr-v4` adds a second round on real lines from scans of Soviet-era public-domain editions on [Armenian Wikisource](https://hy.wikisource.org), labelled with their proofread text — see [ATTRIBUTION.md](ATTRIBUTION.md) | Apache-2.0 |
| SayFable Kabardian, from [PP-OCRv5 Cyrillic](https://huggingface.co/PaddlePaddle/cyrillic_PP-OCRv5_mobile_rec_onnx) — [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | reads Kabardian lines, which Apple Vision cannot | fine-tuned on lines of printed Kabardian books and on synthetic Kabardian and Russian lines, with the same 850 characters (`ocr-v5`); the books themselves are not distributed | Apache-2.0 |

## Voices and the data behind them

Our voices were trained on [Mozilla Common Voice](https://commonvoice.mozilla.org) (CC0 1.0), [LibriVox](https://librivox.org) (public domain), the [LIEPA recordings](https://huggingface.co/datasets/meldynamics/liepa-tts) of Vilnius University (CC BY 4.0), the [Estonian news speech corpus](https://doi.org/10.15155/9-00-0000-0000-0000-001ABL) of the University of Tartu (CC BY), [LibriTTS-R](https://www.openslr.org/141/) and [Hi-Fi TTS](https://www.openslr.org/109/) (CC BY 4.0). No recording is distributed. Voice names are our own and do not identify the speakers. The licensors do not endorse these models.

## Licences in short

- **Third-party models** keep their original licence. Each download carries it and an `ATTRIBUTION.md` saying what was changed.
- **Our own models** are © SIA Copper Line. Their terms are in `LICENCE.txt` and their data sources in `ATTRIBUTION.md` inside each download.
- **Libraries in the app:** [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT), [FluidAudio](https://github.com/FluidInference/FluidAudio) (Apache-2.0), [SwiftSoup](https://github.com/scinfu/SwiftSoup) (MIT), [ZIPFoundation](https://github.com/weichsel/ZIPFoundation) (MIT), [FeedKit](https://github.com/nmdias/FeedKit) (MIT).

## For developers

Release tags the current app downloads:

| Feature | Tags |
|---|---|
| Kokoro | `kokoro-model-v3`, `kokoro-family-baltic-v1`, `kokoro-voices-v6`, `kokoro-lang-en-v2`, `kokoro-lang-baltic-v1` |
| My Voice | `my-voice-v2` |
| Silero | `v5.4`, `v5.5`, `v5.3` |
| Recognition | `parakeet-v1`, `te-v3` |
| Translation | `ru-en-translate-v2`, `kbd-translate-v2`, `translate-v1` |
| Speaker attribution | `qa-v2` |
| Text recognition | `ocr-v5` (Latin, Cyrillic, Kabardian, Greek, Georgian, Armenian) |
| Language packs | `lang-v19` (all 44 packs) |

<details>
<summary>Earlier releases, kept for older app builds</summary>

- Kokoro: `kokoro-model-v1`, `kokoro-model-v2`, `kokoro-family-slavic-v1`, `kokoro-voices-en-v1`, `kokoro-voices-en-v2`, `kokoro-voices-v3`, `kokoro-voices-v4`, `kokoro-voices-v5`, `kokoro-lang-en-v1`
- Silero: `v1.1`, `v2.0`, `v2.1`, `v5.0`, `v5.1`, `v5.2`
- Piper and Piper-based voices: `v3.0`, `v4.0`, `piper-en-v1`, `piper-et-v1`, `piper-lt-v1`, `sayfable-tts-v1`, `sayfable-tts-v2`, `sayfable-tts-v3`, `baltic-sayfable-v1`, `voice-bank-v5`
- Voice conversion: `openvoice-v1`, `openvoice-v2`, `openvoice-v3`, `my-voice-v1`
- Translation: `ru-en-translate-v1`, `kbd-translate-v1`, `translate-madlad-v1`
- Dialogue: `qa-v1`
- Text recognition: `ocr-v1` (Latin and Cyrillic), `ocr-v2` (Latin, Cyrillic, Greek), `ocr-v3` (the first Armenian model), `ocr-v4` (without Kabardian) — the other archives are the same in `ocr-v5`
- Language packs replaced by a later tag: `lang-v1`, `lang-v2`, `lang-v3`, `lang-v4`, `lang-v5`, `lang-v6`, `lang-v7`, `lang-v8`, `lang-v9`, `lang-v10`, `lang-v11`, `lang-v12`, `lang-v13`, `lang-v14`, `lang-v15`, `lang-v16`, `lang-v17`, `lang-v18`

Each release keeps the licence and attribution it was published with.

</details>
