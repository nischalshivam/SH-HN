# HU-03 — TTS / AI-NARRATION RULES, HUNGARIAN (Knowledge File)

The Hungarian script is read by an **AI voice** — and Hungarian TTS is a
smaller, more fragile pool than French/German/Spanish (see README voice
test). That makes clean, unambiguous script writing MORE important here, not
less. Every part obeys these rules — the Hungarian fork of the master
system's file 14. They **override typographic habit wherever they conflict**.

---

## 1. PUNCTUATION = PACING
- **Vessző (comma)** = short breath; Hungarian commas are grammatical
  (before subordinate clauses) — keep them correct, they give natural
  micro-pauses.
- **Pont (full stop)** = full stop. Prefer **short sentences** — long
  agglutinated clauses are hard on both the narrator and the ear.
- **Gondolatjel (—)** = the dialogue dash and the mid-sentence break.
- **Három pont (…)** = trailing hesitation. Sparing.
- **Paragraph break** = longer beat. Break often — audio needs air.
- **Semicolons: BANNED.** Use a full stop.

## 2. NUMBERS, DATES, TIMES, MONEY — always spelled out in Hungarian words
| Written form | ✓ In narration |
|---|---|
| 1884 | **ezernyolcszáznyolcvannégy** |
| 9:30 | **fél tíz** ⚠️ (half TO ten — same logic as German) |
| 9:15 | **negyed tíz** ⚠️ (a quarter OF the way to ten!) |
| 9:45 | **háromnegyed tíz** ⚠️ (three-quarters toward ten!) |
| March 23rd | **március huszonharmadikán** |
| £3 10s | **három font tíz shilling** |
| a half-crown | **egy fél korona** |
| 5 guineas | **öt guinea** |
| 7% | **hét százalék** |
| 221B Baker Street | **a Baker Street kétszázhuszonegy B alatt** |

⚠️ **The Hungarian clock trap (worse than German):** Hungarian counts
toward the coming hour. *negyed tíz* = 9:15, *fél tíz* = 9:30,
*háromnegyed tíz* = 9:45. English "quarter past nine" is **negyed tíz**,
NOT "negyed kilenc." Run this conversion on every clock time — it is the
most common English→Hungarian time error.
- Imperial units keep the Victorian illusion: **mérföld, láb, hüvelyk,
  yard** — never kilométer/méter.

## 3. ABBREVIATIONS — none in spoken text
Write in full: **úr, doktor, kisasszony, asszony, Szent** (never dr., k.a.,
stb.). "Cox & Co." → rephrase (**a Cox bank a Charing Crossnál**). The
symbols **& % §** never appear in narration.

## 4. ROMAN NUMERALS — never
Rephrase: not „VII. Edward", but **„Edward király"** (or spell the
ordinal). Chapter headings spelled out (§8).

## 5. ACCENTS & DIGRAPHS — meaning-critical, never sloppy
- **Long vs short vowels change meaning:** *kbefore* — *örül* (rejoices) vs
  *őrül* (goes mad); *szar* vs *szár*; *tör* vs *tőr* (dagger!); *bor* vs
  *bőr* (wine vs skin/leather). A dropped long accent can hand the TTS the
  wrong word entirely. Keep every á é í ó ő ú ű exact.
- **Digraphs (sz, zs, cs, gy, ny, ty, ly, dzs)** are single sounds — fine
  for TTS, but avoid stacking tongue-twisting clusters and unintended
  internal rhymes. Read-aloud test: if a human stumbles, the AI will too.

## 6. QUOTE & DIALOGUE TYPOGRAPHY
- Speech in **„low-99 … high-99"** quotes; **em-dash before the tag**:
  *„Álljon meg!" — mondta Holmes.* NO English "...".
- New paragraph per speaker; action beats on their own paragraph.
- Re-anchor the speaker by name every few lines — the ear cannot glance
  back up the page.
- Tags simple; for emphasis **rephrase** — TTS ignores italics.

## 7. FOREIGN NAMES & SUFFIXES
- English names are pronounced with a Hungarian accent by the voice — **that
  is correct**; never respell phonetically.
- Suffixes attach per HU-01 §5 (**Holmesszal, Watsonnal, Lestrade-del,
  Baker Streeten**). Write them correctly so the TTS reads the whole word
  naturally; never leave a raw English name where a suffixed form is needed.

## 8. CHAPTER HEADINGS — voiced, minimal, spelled out
Classic Hungarian style: **„Első fejezet", „Második fejezet", „Harmadik
fejezet" …** — optionally with a period title (*Harmadik fejezet: A
rézcsengő*). Own line, blank line after. The English "Cold Open" becomes
**„Prológus"**.

## 9. AUDIO ARCHITECTURE CHECK (with HU-01 §4)
- **No monster words** a narrator would choke on — split a suffix-stack into
  two words / a possessive phrase.
- Max one heavy subordinate clause per sentence in tense moments.
- One idea per sentence in tense moments.

---

## QUICK CHECK (run silently before delivering every part)
- [ ] No raw numerals, years, symbols, or abbreviations in spoken lines
- [ ] **Clock trap verified** (negyed/fél/háromnegyed → correct hour)
- [ ] No semicolons; no sentence too long for one breath
- [ ] Headings „Első fejezet …" spelled out; „Prológus" for the cold open
- [ ] „…" quotes + em-dash tags; action beats on own lines; NO English "..."
- [ ] Every long-vowel accent (á é í ó ő ú ű) exact — meaning-critical
- [ ] Foreign-name suffixes written correctly (Holmesszal, Baker Streeten)
- [ ] No phonetic respelling of English names
- [ ] Reads aloud smoothly, with the dignity of a classic translation
