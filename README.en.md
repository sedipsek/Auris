# Auris

[한국어](README.md) | **English**

An open-source music transcription project that builds MIDI, MusicXML, and MuseScore full scores using **multimodal AI listening + classical 44.1 kHz DSP** — with **zero auto-transcription AI**.  
*(Currently structured as an MCP/CLI + Agent Skills workflow; planning to make it easier to set up after the initial release.)*

> Actively built between exams (`~Dec 16`). Full source code and detailed technical docs will be published here once ready.

## Architecture
- **No neural audio-to-MIDI models:** AI is used only for stem separation (BS-RoFormer, MVSep Mega 53, etc.) and direct listening/reasoning.
- **Separated author & blind auditor:** Same-family self-review tended to miss its own errors, so roles are split across families:
  - **Author (`GPT 6.3 Astra`):** Macro structure, meter/tempo locking, key modulations, and multi-part authoring.
  - **Blind Auditor (`Gemini 4 Neon xhigh` / `Carbon medium`):** Isolated audio + spectrogram verification to catch missed notes and rhythm errors.
- **Outputs:** MusicXML, MuseScore (`.mscz`), MIDI, PDF.

## Early Benchmarks

| Model | Role | Result | Notes |
|---|---|---|---|
| **GPT 6.3 Astra** (`high`) | Author | **98.85 / 100** (432 / 440 notes) | Bass 100% · Piano 99.7% · Drums 99.6% · 12/12 exact meter & key |
| **GPT 6.3 Astra** (`medium`) | Author | **91.04 / 100** (`2m 55s`) | Fast structure & rhythm / same-family self-audit `ΔF1 = 0.00` |
| **Gemini 4 Neon xhigh** | Precision Audit | Blind **6/6** (`F1 1.000`, `0% FP`) | Sole hit on masked `0.17s` triplet via `0.35x` slow-mo |
| **Gemini 4 Carbon medium** | Fast 1st Scan | Blind **6/6** (`F1 1.000`, `0% FP`) | `-43%` output tokens vs `Neon xhigh` |
| **Dettato 2.0** (Neural AMT) | Baseline (Unused) | **85.06 / 100** (12-part `62.33`) | Drops to `83.28` on separated stems due to bleed artifacts |

## Note
I'm still learning software development and building this with heavy assistance from Gemini 4 Neon in Antigravity. English isn't my first language, so some phrasing in this file may feel rough.

## License
MIT
