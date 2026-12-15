# Auris

[한국어](README.md) | **English**

An open-source music transcription project that produces publication-ready sheet music (MusicXML, MuseScore `.mscz`, PDF, and MIDI) by letting **multimodal AI listen directly and verify with 44.1 kHz classical DSP** — with **zero auto-transcription AI** (no neural audio-to-MIDI models).

> Actively built between exams (`~Dec 16`). The full source code will be published here once cleaned up after exams.

## How It Works

- **No neural audio-to-MIDI models:** AI is used only for stem separation (BS-RoFormer, MVSep Mega 53, etc.) and direct listening/musical reasoning.
- **Single-Writer + Isolated Independent Review (`GPT 6.3 Astra` → `Gemini 4 Neon xhigh`):**
  - `Astra` writes the full score alone to keep meter, key, and voice leading consistent across the entire piece.
  - `Neon xhigh` runs inside a separate read-only Linux `bwrap` sandbox, comparing lossless reference audio, exact-notation rendered audio, spectrograms, and per-bar notes to flag missing notes, wrong pitches, rhythm/articulation defects, and propose dry-run-validated patches. *(We also tested live two-way co-authoring; single-writer + independent review consistently scored higher in real benchmarks, so we standardized on it.)*
- **Undistorted Lossless Listening:** Audio sent to the model is raw 44.1 kHz lossless stereo WAV (no hidden gain normalization, auto-alignment, fades, or MP3 compression). The model actively chooses listening lenses only when needed: Left/Right/Mid/Side channels, high-pass/low-pass EQ, pitch-preserving slow-down (`Rubber Band R3`), octave transposition, and click tracks.
- **Two-Stage Rendering (Draft vs. Final):**
  - **Verification draft:** Rendered with dry FluidSynth (tuned to measured concert pitch A4) using exact written note starts and durations so performance-timing tweaks cannot hide notation mistakes.
  - **Publication final:** After passing orchestration checks (no simultaneous pitches on single-player wind/brass tracks, playable ranges, transposing key signatures) and a MusicXML round-trip check, MuseScore 4 exports MusicXML, `.mscz`, PDF, MIDI, and proof page images so every page is visually inspected.
- **Meter-Error Guard & Phase-Safe DSP:** Left/right stereo energies are combined incoherently so out-of-phase audio never cancels out. Per-bar synchronization pins (anchors) that track natural human rubato include an **anchor tempo anomaly detector** so hidden meter mistakes (like squeezing a 3/4 bar into 4/4) cannot hide behind local speedup.
- **Strictly Typed Editing (`ScorePatch`):** A Pydantic v2 schema rejects typos, voice collisions, and non-contiguous merges before writing. Audit sessions have no artificial tool-call or wall-clock caps on active work — only true 0-byte stall detection, zombie/PID-verified worker cleanup, and repeated-rejection loop guards.

## Benchmarks

### 1. Real Human Performances — URMP (Blind, No Score or Instrument Hints)

| Piece (Ensemble) | Setup | Pitch + Onset (±100ms) | Pitch + Onset (±50ms) | Pitch + Onset + Duration (±50ms) | Exact Instrument + Onset (±50ms) | Notes |
|---|---|---:|---:|---:|---:|---|
| `40_Miserere` (Woodwind Quintet) | `Astra high` + `Neon xhigh` + DSP align | **92.9%** | **78.7%** | **69.7%** | **75.5%** | Bassoon `100%` (±100ms) · Review `+5.8%p`, align `+2.6%p` |
| `40_Miserere` (Woodwind Quintet) | **Dettato 2.0** (Neural AMT, unused) | — | 53.2% *(instrument-pooled)* | — | — | `-25.5%p` behind Auris |
| `43_Chorale` (Brass Quintet, 501 notes) | v3 `Astra medium` solo *(13.4 min)* | **90.3%** | **80.4%** | **58.5%** | **80.4%** | `100%` instrument accuracy on matched notes · Trumpet `98.5%`, Tuba `95.4%` *(±100ms)* |
| `24_Pirates` (String Quartet, 533 notes) | v3 `Astra medium` solo *(8.5 min)* | **78.4%** | **68.3%** | **40.4%** | **48.4%** | Cello standalone score onset F1 `99.7%` (177 / 178 notes) |

*(Scored with standard `mir_eval` F1. `±100ms / ±50ms` measure notes matching both pitch and start time within that tolerance; `Duration` also requires matching note end time; `Exact Instrument` requires matching the exact part 1-to-1.)*

- During the `43_Chorale` and `24_Pirates` runs, an external account verification interruption prevented the independent auditor from running, so both rows are **pure `medium` solo scores**. In a follow-up standalone `Neon xhigh` audit across all 11 sections, every section (`11/11`) returned a valid patch; even with blind auto-apply (no `Astra` review), `24_Pirates` improved across every metric (`78.4% → 79.0%`) and `43_Chorale` trombone rose from `70.7% → 74.0%`.
- `24_Pirates` shows a lower exact-instrument score because the original arrangement places Violin 1's melody in the viola register, causing the three upper string labels to rotate by one slot. `43_Chorale` exported clean transposing key signatures (Bb trumpet, F horn, trombone, tuba) and a single printed tempo mark.

### 2. Earlier Synthetic Ground-Truth Benchmarks

| Model | Role | Result | Notes |
|---|---|---|---|
| **GPT 6.3 Astra** (`high`) | Author (solo) | Note **98.46** · Composite **98.85** (`19m 29s`, 432 / 440 notes) | Bass 100% · Piano 99.7% · Drums 99.6% · 12/12 exact meter & key |
| **GPT 6.3 Astra** (`medium`) | Author (solo) | Note **89.38** · Composite **91.04** (`6m 47s`) | Fast draft assembly / same-family self-audit `ΔF1 = 0.00` |
| **Gemini 4 Neon xhigh** | Independent Review | 6-case suite **6/6** (`F1 1.000`, `0% FP`) | Caught masked `0.17s` triplet via `0.35x` slow-mo |
| **Dettato 2.0** (Neural AMT) | Baseline (Unused) | Note **85.06 / 100** (`13-part` boss track `62.33`) | Drops to `83.28` on separated stems due to bleed artifacts |

## Note

I'm still learning software development and building this with heavy assistance from Gemini 4 Neon in Antigravity. English isn't my first language, so some phrasing in this file may feel rough.

## License

MIT
