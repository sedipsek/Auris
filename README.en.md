# Auris

[한국어](README.md) | **English**

An open-source music transcription project that builds MIDI, MusicXML, and MuseScore full scores using **multimodal AI listening + classical 44.1 kHz DSP** — with **zero auto-transcription AI**.  
*(Currently structured as an MCP/CLI + Agent Skills workflow; planning to polish the setup once the core stabilizes.)*

> Actively built between exams (`~Dec 16`). Full source code and detailed technical docs will be published here once ready.

## Architecture
- **No neural audio-to-MIDI models:** AI is used only for stem separation (BS-RoFormer, MVSep Mega 53, etc.) and direct listening/reasoning.
- **Two planned workflow modes:**
  - **Standard Mode (`GPT 6.3 Astra` Author → `Gemini 4 Neon xhigh` Independent Review):** Astra writes the full draft, then Neon inspects reference vs rendered audio, spectrograms, and the score digest in a separate read-only session to catch missed/extra notes and rhythm errors.
  - **Collaborative Mode (`auris collab`, in progress):** Connects `codex app-server` and `agy acp` so each model directly writes what it does best (grid & rhythm by `Astra`, melodic/polyphonic ear parts by `Neon xhigh`) and cross-checks the other *(offered alongside Standard Mode since setup is more involved)*.
- **Listening & DSP Toolkit:** Pitch-preserving time-stretch (`Rubber Band R3`), octave transposition, score-overlay CQT spectrograms, two-way residual analysis, and more.
- **Outputs:** MusicXML, MuseScore (`.mscz`), MIDI, PDF, and audio renders.

## Early Benchmarks

| Model | Role | Result | Notes |
|---|---|---|---|
| **GPT 6.3 Astra** (`high`) | Author (solo) | Note **98.46** · Composite **98.85** (`19m 29s`, 432 / 440 notes) | Bass 100% · Piano 99.7% · Drums 99.6% · 12/12 exact meter & key |
| **GPT 6.3 Astra** (`medium`) | Author (solo) | Note **89.38** · Composite **91.04** (`6m 47s`) | Fast draft assembly / same-family self-audit `ΔF1 = 0.00` |
| **Gemini 4 Neon xhigh** | Independent Review | 6-case suite **6/6** (`F1 1.000`, `0% FP`) | Caught masked `0.17s` triplet via `0.35x` slow-mo on initial suite *(live review still being tuned)* |
| **Dettato 2.0** (Neural AMT) | Baseline (Unused) | Note **85.06 / 100** (`13-part` boss track `62.33`) | Drops to `83.28` on separated stems due to bleed artifacts |

*(For apples-to-apples comparison use `note_only_score_100`; `composite_score` also weights meter, key, expressions, and notation hygiene.)*  
*(Synthetic VST benchmarks had Muse Sounds attack-lag quirks, so we are actively migrating benchmarking to the real human-played **URMP** dataset.)*

## Note
I'm still learning software development and building this with heavy assistance from Gemini 4 Neon in Antigravity. English isn't my first language, so some phrasing in this file may feel rough.

## License
MIT
