# 🇭🇺 Sherlock Holmes — HUNGARIAN Adaptation Project — Setup Guide

The deployable **Claude Project** for converting finished, polished English
Sherlock scripts into **native-quality Hungarian (magyar) TTS-ready
scripts** — plus Hungarian titles, description, tags, and a quiz.

Register anchor: classic Hungarian literary translations of Conan Doyle and
the prose dignity of authors like Márai — supra-modern, elegant, never
"magyartalan" (un-Hungarian). Carries every audit lesson from the French,
German, and Spanish projects (structural calques, pair-specific idiom maps,
calibrated period forms).

> ⚠️ **READ THIS BEFORE YOU BUILD THE PROJECT — the voice test.**
> This whole product is voice. Hungarian is a Tier-3 market for TWO reasons
> you must confirm first:
> 1. **TTS quality.** Hungarian synthetic voices are a smaller, weaker pool
>    than French/German/Spanish. BEFORE committing production time,
>    generate a **5-minute Hungarian sample** on your TTS engine and listen.
>    If it sounds robotic or flat, no script can save the channel.
> 2. **CPM/audience size.** ~13M speakers; long-form audio-drama audience is
>    small in absolute terms. Expect a low RPM. Run this channel at **slow
>    cadence** — French/German/Spanish are your full-throttle channels;
>    Hungarian is a low-frequency experiment where you own an empty niche.
> The files below are ready either way — but decide with your ears and the
> numbers, not on momentum.

---

## 📁 What's in this package

```
sherlock-hungarian/
├── README-HU-SETUP.md                  ← this file
├── HU-CLAUDE-PROJECT-INSTRUCTIONS.md   ← paste into "Custom Instructions"
└── knowledge/                          ← upload ALL 4 to Project Knowledge
    ├── HU-01-LINGUISTIC-RULES.md       ← önözés, no passive, focus, calques…
    ├── HU-02-STYLE-SAMPLE.md           ← the Hungarian VOICE anchor
    ├── HU-03-TTS-RULES.md              ← Hungarian AI-voiceover writing rules
    └── HU-04-LOCKED-GLOSSARY.md        ← names/places locked + series voices
```

## 🛠️ Setup (5 minutes, AFTER the voice test passes)

1. claude.ai → Projects → **+ Create Project**
2. Name it: **"Sherlock — Magyar Adaptáció"**
3. **Set Custom Instructions** → paste ALL of
   `HU-CLAUDE-PROJECT-INSTRUCTIONS.md`. Save.
4. **Project Knowledge → Add Content** → upload the 4 HU files.
5. Done.

## ▶️ Per-episode usage (identical to FR/DE/ES workflow)

1. **FRESH chat** → paste the **final polished English script**.
2. Claude replies: one-line part plan + **PART 1** (pure Hungarian between
   copy-markers).
3. **"next"** → next part. Final part comes with **3–4 CÍM + LEÍRÁS +
   10–12 TAGS + 1 KVÍZ**, each with a one-line English gloss.

## ⚠️ One-time calibration (Episode 1 — do not skip)

Send ~1,500 words of the Hungarian output to a **native Hungarian reviewer**
(Fiverr, $20–50): *"Does this read as originally written in Hungarian, in
the register of a classic literary translation — or is it magyartalan? Flag
English word order, any passive constructions, and unnatural phrasing."*
Feed corrections back → codify as new rules in the HU files. This matters
MORE here than in any other language: the gap between "correct grammar" and
"native Hungarian" is the widest of your six languages.

## 📏 Part math

Hungarian word count runs ≈ **0.85–0.95×** English (agglutination packs
several English words into one), but speaking time is comparable or longer.
Parts stay at **3,000–4,000 Hungarian words**, cut only at chapter
boundaries.

## 🔒 Three Hungarian-specific guarantees

1. **No English word order.** Sentences are rebuilt on Hungarian
   topic–focus mechanics, not mirrored from English SVO — the #1 test a
   native applies.
2. **Zero passive voice** — Hungarian rejects it; active or 3rd-person
   plural only. Hard-enforced.
3. **Önözés (Ön) everywhere; „…" quotes + em-dash tags** — the correct
   Hungarian dialogue typography, and the letters follow the Hungarian
   name: The Bell → **„A Harang"**, filed under **H**.
