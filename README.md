# Hendrix-No-Hendrix-ENH

> A grounding artifact and two prompt-enhancement system prompts for steering Gemini music generation models toward the sound, stance, and sensibility of a particular late-1960s electric guitar tradition — **without ever naming the artist it is shaped around.**

---

## What this is

This repository contains three small but tightly-coupled documents that together let an LLM act as a *prompt enhancer* for a music generation model, producing audio that reads as belonging to a specific late-1960s psychedelic-blues-rock tradition through internal musical evidence alone — tone architecture, playing technique, rhythm-section construction, period production gestures — rather than through artist names, song titles, or signature-lick imitation.

The pipeline is designed to be **copyright-safe by construction**: the LLM enhancers are instructed to silently translate any forbidden reference (artist names, song titles, album titles, even oblique nicknames) into purely descriptive musical vocabulary, and to refuse direct imitation of any specific recorded performance.

## Repository contents

| File | Purpose |
|---|---|
| `hendrix-without-saying-hendrix-grounding.md` | The core grounding artifact. A long-form description of the aesthetic in oblique musical terms — genre coordinates, tone architecture, playing technique, rhythm-section construction, production conventions, song-form conventions, affective targets, and an explicit avoid-list. This is the source of truth that the two enhancer prompts are built from. |
| `NoHendrix-ENH.md` | System prompt for **full-song instrumental** generation. Takes a brief user idea and produces one dense 180–320-word prose prompt suitable for Gemini's full-song music generation models. |
| `NoHendrix-Live-ENH.md` | System prompt for the **Gemini 3 live music generation model**. Takes a brief user idea or a mid-playback steering instruction and produces 3–5 weighted stubs in the form `Stub Name : 0.XX`, where weights live in the 0.10–1.00 range that the live model prefers. |

## What problem this solves

Music generation models are powerful but blunt instruments for stylistic targeting. Users typically reach for an artist's name to express what they want, and that creates two failure modes at once:

1. **Refusals or guarded outputs**, because the model is — rightly — wary of reproducing a specific person's protected expression.
2. **Pastiche**, when the model *does* respond, because artist names compress a vast and contradictory body of work into a single label, and the model averages across it.

This project replaces the artist name with a *vocabulary* — a rich enough specification of tone, technique, rhythm-section behaviour, and production gesture that the generator can produce work that *evokes a tradition* without reproducing any specific recording. The grounding artifact does the description work once; the two enhancers do the runtime translation work every time a user makes a request.

## How the pieces fit together

```
                        user request
                              │
                              ▼
              ┌──────────────────────────────────┐
              │  LLM running NoHendrix-ENH       │
              │  or NoHendrix-Live-ENH as its    │
              │  system prompt                   │
              └──────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────┴─────────────────────┐
        │                                           │
   full-song prompt                          3–5 weighted stubs
   (180–320 words, prose)                    (Stub Name : 0.XX)
        │                                           │
        ▼                                           ▼
   Gemini full-song                          Gemini 3 live
   music model                               music model
```

Both enhancers draw from the same grounding artifact, so a user can switch between full-song and live workflows without retraining their ear or rewriting their prompt vocabulary.

## Using the full-song enhancer

Load `NoHendrix-ENH.md` as the system prompt for an LLM call. Pass the user's brief idea as the user message. The model returns exactly one prompt block — no preamble, no labels, no quotation marks — ready to be passed to the audio model.

**Example user input:**
```
A slow stormy guitar instrumental, kind of cosmic.
```

**Example enhanced output (truncated):**
```
A late-1960s psychedelic blues-rock instrumental for electric guitar trio, six
minutes in length, at 68 BPM in common time with a laid-back, behind-the-beat
feel. Open with ninety seconds of free-time unaccompanied guitar — single-coil
pickups through a high-headroom tube amplifier pushed into wooly asymmetric
breakup, amp spring reverb only, occasional germanium-fuzz stabs that clean up
when the volume knob rolls back. […]
```

## Using the live enhancer

Load `NoHendrix-Live-ENH.md` as the system prompt. The LLM returns 3–5 lines of `Stub Name : 0.XX` and nothing else — directly consumable by the live model's stub parser.

**Example user input:**
```
Push it harder now.
```

**Example output:**
```
joyful aggression : 0.80
octave-up fuzz scream : 0.95
extended improvisational solo section : 0.85
wooly asymmetric tube breakup : 0.70
```

The live enhancer is designed to be called repeatedly during a single performance — each call produces a fresh stub set that nudges the live model toward whatever the user has just asked for, without forcing a full prompt rewrite.

## Design principles

- **Vocabulary over names.** The aesthetic is encoded as a palette of tone, technique, and production stubs, not as a list of artists.
- **Silent translation.** Forbidden references are never echoed back to the user. They are translated into the stub palette without comment.
- **Era-locked.** Nothing in the output may suggest production gestures post-1972 — no modern high-gain tones, no shimmer reverb, no sidechain pumping, no quantized drums, no auto-tune.
- **Refusal of direct imitation.** Both enhancers refuse to reproduce any specific recorded performance and offer to generate an original piece informed by the grounding instead.
- **Instrumental only.** No vocals, no lyrics. The tradition's vocal style is described in the grounding for completeness, but neither enhancer is permitted to generate vocal content.

## Extending or adapting this project

The three-file pattern — *grounding artifact + full-song enhancer + live enhancer* — generalises cleanly to other stylistic territories where you want to evoke a tradition without naming the artists who define it. To adapt this project:

1. Replace the grounding artifact with a description of the new aesthetic in equivalent technical depth (tone, technique, rhythm, production, affect, avoid-list).
2. Rewrite the translation tables in each enhancer to map the new tradition's forbidden references into its own stub vocabulary.
3. Keep the structural skeleton of each enhancer intact — the hard constraints, the output-format rules, the steering behaviours.

## License

Choose a license that suits your intended use and add a `LICENSE` file to the repository.

## 📚 Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{hendrix_no_hendrix_enh,
  title = {Hendrix-No-Hendrix-ENH: A grounding artifact and prompt-enhancement system prompts for steering Gemini music generation models toward a late-1960s psychedelic-blues-rock tradition without naming the artist},
  author = {[Drift Johnson]},
  year = {2026},
  url = {https://github.com/MushroomFleet/Hendrix-No-Hendrix-ENH},
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
