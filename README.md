# SayFable models

The models and dictionaries the **SayFable** app downloads when a feature first needs them.

- **Everything runs on your phone.** No text, audio or page photo is sent anywhere.
- **Every download is checked** against a checksum built into the app before it is installed.
- **Our own models are sealed.** SayFable Voices, our build of Silero V5 CIS Base, the My Voice kits, our own text recognition models and the English ↔ Russian translator are published as sealed files that only the SayFable app opens. Third-party models used as published, Kokoro, the Kabardian translator, the language packs and the pronunciation data are ordinary archives.
- **Apple's own engines stay available.** System voices, recognition and translation remain a fallback. They are part of iOS and are not distributed here.

## Reading aloud

| Model | What it does | Our work | Licence |
|---|---|---|---|
| **SayFable Voices** — ours | 86 voices reading Russian, English, Latvian, Lithuanian, Estonian and Finnish; every voice reads all six | fine-tuned from Silero V5 CIS Base on 67 hours of speech, 77 % of it live recordings | proprietary; a Derivative of Supertonic 3 (OpenRAIL-M use restrictions apply) |
| [Silero V5 CIS Base](https://github.com/snakers4/silero-models) — Silero Team | 31 voices, 20 CIS languages; the base of SayFable Voices | rebuilt for iOS; added speaker rows let every voice read every language | MIT |
| [silero-stress 1.5](https://github.com/snakers4/silero-stress) — Silero Team | Russian stress and ё | rebuilt for iOS | MIT |
| **My Voice** — ours | your own voice, learned on the phone from under a minute of your live recording; from a Russian recording it reads 25 languages | the step of learning on SayFable Voices and on Silero V5 CIS Base | proprietary |
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) — hexgrad | English: 81 voices — 28 of the authors and 53 of ours | rebuilt for iOS; own English voices | Apache-2.0 |
| Kokoro Baltic family — ours | 24 voices of Latvian, Lithuanian, Estonian and Finnish readers, six a language, in their own language and in English; 13 Russian, Ukrainian and Belarusian readers who read English — 118 Kokoro voices in all | fine-tuned from Kokoro-82M on Baltic, Finnish and English speech | proprietary |
| [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) — Supertone Inc. | 13 voices, each reading all 25 languages the app has language packs for — ten of the authors and three community voice styles by sam749 (openrail); the default voice where iOS alone had one | **SayFable's own version**: our Core ML conversion from the authors' ONNX with a 256-character text window (twice FluidInference's), int8 on the Neural Engine; recipe and vocoder by [FluidInference](https://huggingface.co/FluidInference/supertonic-3-coreml); sealed for the app | BigScience OpenRAIL-M (use restrictions apply); our conversion — for the app only |

**SayFable Voices.** One model for six languages, built on Silero V5 CIS Base. Its 86 voices: the 29 Russian voices of Silero (unchanged), three Russian readers of LibriVox, English readers of LibriTTS-R, Hi-Fi TTS and LJ Speech, 24 Latvian, Lithuanian, Estonian and Finnish readers, nine English voices of Kokoro and ten synthetic voices of Supertonic 3 that read all six languages. Every voice reads every language: the Supertonic voices, which speak all six, teach the shift from one language to another. In Latvian, Lithuanian and Estonian a voice that is not the language's own takes the rhythm of its live readers. Tempo is set by the readers' real recordings; voice by voice, sources and licences are in the release's `ATTRIBUTION.md`.

**How Silero runs on iPhone.** The TorchScript model is rebuilt as five ONNX blocks, each checked against the original; SayFable Voices replaces four of them and shares the vocoder. The final audio step (iSTFT), the text normaliser and the tokenizer are written in Swift. The Ukrainian and Belarusian stress models and silero-stress are ported to Swift, with silero-stress's BERT in ONNX. In the original model a speaker reads only the languages they were recorded in. We added rows to the speaker tables: the speaker's Russian row plus the language's shift from Russian, so each of the 31 speakers reads any of the 20 languages. The original rows and voices are unchanged.

**My Voice.** The voice is learned on the phone: about a minute of known phrases, read live into the microphone and checked against the text shown, gives 7168 numbers of the person's own on top of SayFable Voices — Russian, English and the four Baltic languages. With the CIS languages turned on and a recording in Russian, the same recording is learned a second time on Silero V5 CIS Base, and the voice reads 19 more languages by the model's language shift: 25 in all. In languages other than the one recorded, the voice sounds less like the person. The recording is deleted as soon as the voice is built, and the voice never leaves the phone. Cloning a voice requires the consent of the person whose voice it is.

**How Kokoro runs on iPhone.** The model is split into seven Core ML stages following [kokoro-coreml-ane](https://github.com/Jon-Schneider/kokoro-coreml-ane), a fork of [laishere/kokoro-coreml](https://github.com/laishere/kokoro-coreml) (Apache-2.0). The chain between the stages is written in Swift. Kokoro's phonemizer [misaki](https://github.com/hexgrad/misaki) (US and British English) is rewritten in Swift, with Apple NaturalLanguage in place of spaCy and our own English rules in place of espeak. Our English voices are 53 real readers: 43 from [LibriTTS-R](https://www.openslr.org/141/) and 10 from [Hi-Fi TTS](https://www.openslr.org/109/); each is a weighted mix of trained Kokoro voices, fitted to its reader's recordings.

**Phonemization is our own.** The app contains no espeak. Text becomes sounds in our own Swift code: the misaki port with CMUdict and g2p_en for English, our own phonemizers for Latvian, Lithuanian, Estonian and Finnish, and our own text preparation (numbers, stress, ё) for Silero's languages.

**The voices are machine-generated speech.** SayFable Voices learned in part from speech generated by Supertonic 3 and is a Derivative of it: the use-based restrictions of the BigScience OpenRAIL-M licence (paragraph 5 and Attachment A) apply to it and bind everyone who uses it — among them, to say that published speech is machine-generated and not to impersonate anyone without their consent. The app's Voice Terms carry them.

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
- **SayFable Voices and every voice made from it** carry the use-based restrictions of the BigScience OpenRAIL-M licence (Supertonic 3).
- **Libraries in the app:** [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT), [FluidAudio](https://github.com/FluidInference/FluidAudio) (Apache-2.0), [SwiftSoup](https://github.com/scinfu/SwiftSoup) (MIT), [ZIPFoundation](https://github.com/weichsel/ZIPFoundation) (MIT), [FeedKit](https://github.com/nmdias/FeedKit) (MIT).

## For developers

Release tags the current app downloads:

| Feature | Tags |
|---|---|
| SayFable Voices and Silero | `silero-cis-base-v1`, `sayfable-voices-v3`, `pronunciation-v1`, `v5.3` (Russian stress) |
| My Voice | `my-voice-v3`; `my-voice-cis-v1` (the CIS languages, only when turned on) |
| Kokoro | `kokoro-model-v3`, `kokoro-family-baltic-v1`, `kokoro-voices-v6`, `kokoro-lang-en-v2`, `kokoro-lang-baltic-v1` |
| Supertonic 3 | `supertonic-v3` (sealed) |
| Recognition | `parakeet-v1` |
| Translation | `ru-en-translate-v3`, `kbd-translate-v2`, `translate-v1` |
| Speaker attribution | `qa-v2` |
| Text recognition | `ocr-v6` (Latin, Cyrillic, Greek; Kabardian, Georgian, Armenian sealed) |
| Language packs | `lang-v20` (all 44 packs) |

<details>
<summary>Earlier releases, kept for older app builds</summary>

- Silero: `v1.1`, `v2.1`, `v5.0`, `v5.1`, `v5.2`, `v5.4`, `v5.5` (the same voices as `silero-cis-base-v1`; the app adopts them when they are on the device), `sayfable-voices-v1`, `sayfable-voices-v2`
- My Voice: `my-voice-v1`, `my-voice-v2` (the earlier voice on Kokoro)
- Kokoro: `kokoro-model-v1`, `kokoro-model-v2`, `kokoro-family-slavic-v1`, `kokoro-voices-en-v1`, `kokoro-voices-en-v2`, `kokoro-voices-v3`, `kokoro-voices-v4`, `kokoro-voices-v5`, `kokoro-lang-en-v1`
- Piper and Piper-based voices: `v3.0`, `v4.0`, `piper-en-v1`, `piper-et-v1`, `piper-lt-v1`, `sayfable-tts-v1`, `sayfable-tts-v2`, `sayfable-tts-v3`, `baltic-sayfable-v1`, `voice-bank-v5`
- Voice conversion: `openvoice-v1`, `openvoice-v2`, `openvoice-v3`
- Translation: `ru-en-translate-v1`, `ru-en-translate-v2` (the same models as `ru-en-translate-v3`, not sealed), `kbd-translate-v1`, `translate-madlad-v1`
- Dialogue: `qa-v1`
- Supertonic 3: `supertonic-v1` (FluidInference's conversion, 128-character text window)
- Text recognition: `ocr-v1` (Latin and Cyrillic), `ocr-v2` (Latin, Cyrillic, Greek), `ocr-v3` (the first Armenian model), `ocr-v4` (without Kabardian), `ocr-v5` (the same models as `ocr-v6`, not sealed)
- Language packs replaced by a later tag: `lang-v1` … `lang-v19`

Each release keeps the licence and attribution it was published with.

</details>
