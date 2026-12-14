# Auris

[한국어](README.md) | **English**

An open-source music transcription project that builds MIDI, MusicXML, and MuseScore full scores using **multimodal AI listening + classical 44.1 kHz DSP** — with **zero auto-transcription AI**.

> Actively built between exams (`~Dec 16`). Full source code and detailed technical docs will be published here once ready.

## Architecture
- **No neural audio-to-MIDI models:** AI is used only for stem separation (BS-RoFormer, MVSep Mega 53, etc.) and direct listening/reasoning.
- **Single-Writer + Independent Review (`GPT 6.3 Astra` → `Gemini 4 Neon xhigh`):**
  - `Astra` authors the full score to keep meter, key, and voice continuity consistent across the piece.
  - `Neon xhigh` inspects reference vs rendered audio, spectrograms, and the score in a separate read-only session to catch missed notes, wrong pitches, and timing errors *(we also tested live two-way co-authoring, and single-writer + blind review consistently scored higher in real benchmarks, so we standardized on it)*.
- **Listening & DSP Toolkit:** Pitch-preserving time-stretch (`Rubber Band R3`), octave transposition, score-overlay CQT spectrograms, residual analysis, and micro-rubato onset alignment.
- **Rendering & Outputs:** Deterministic FluidSynth (`MS Basic` / `GeneralUser GS` auto-selection + reference-pitch tuning) for the verification loop; MusicXML, MuseScore (`.mscz`), MIDI, PDF, and audio renders for final output.

## Benchmarks

### 1. Real Human Performance — URMP `40_Miserere` (Woodwind Quintet, Blind)

| System | Pitch + Onset (±100ms) | Pitch + Onset (±50ms) | Pitch + Onset + Duration (±50ms) | Exact Instrument + Onset (±50ms) | Notes |
|---|---:|---:|---:|---:|---|
| **Auris** (`Astra high` + `Neon xhigh` + DSP alignment) | **92.9%** | **78.7%** | **69.7%** | **75.5%** | Bassoon `100%` (±100ms) · Review `+5.8%p`, DSP align `+2.6%p` |
| **Dettato 2.0** (Neural AMT, unused) | — | 53.2% *(instrument-pooled)* | — | — | `-25.5%p` behind Auris |

*(Scored with standard `mir_eval` F1. `±100ms / ±50ms` measure notes matching both pitch and start time within that tolerance; `Duration` also requires matching note end time; `Exact Instrument` requires matching the specific woodwind part 1-to-1.)*

### 2. Earlier Synthetic Ground-Truth Benchmarks

| Model | Role | Result | Notes |
|---|---|---|---|
| **GPT 6.3 Astra** (`high`) | Author (solo) | Note **98.46** · Composite **98.85** (`19m 29s`, 432 / 440 notes) | Bass 100% · Piano 99.7% · Drums 99.6% · 12/12 exact meter & key |
| **GPT 6.3 Astra** (`medium`) | Author (solo) | Note **89.38** · Composite **91.04** (`6m 47s`) | Fast draft assembly / same-family self-audit `ΔF1 = 0.00` |
| **Gemini 4 Neon xhigh** | Independent Review | 6-case suite **6/6** (`F1 1.000`, `0% FP`) | Caught masked `0.17s` triplet via `0.35x` slow-mo |
| **Dettato 2.0** (Neural AMT) | Baseline (Unused) | Note **85.06 / 100** (`13-part` boss track `62.33`) | Drops to `83.28` on separated stems due to bleed artifacts |

*(Currently simplifying the codebase/tool surface and expanding multi-piece URMP benchmarks before the full source release.)*

## Note
I'm still learning software development and building this with heavy assistance from Gemini 4 Neon in Antigravity. English isn't my first language, so some phrasing in this file may feel rough.

## License
MIT
