# HU-01 — LINGUISTIC RULES (Knowledge File) — v1.1-native
(Built with the French/German/Spanish audit lessons pre-installed:
structural calques §6, pair-specific idiom maps, calibrated period forms.)

The grammar and register laws that make the Hungarian output read as
**natively written** — irodalmi, elegant, never magyartalan. Hungarian is
Finno-Ugric; its sentence-building logic is unrelated to English, so these
rules are more transformative than in any Indo-European language. Checked
in the internal QC pass before every part.

---

## 1. THE CORE PRINCIPLE — REBUILD, DON'T RENDER
A grammatically correct sentence can still be 100% magyartalan if its
skeleton is English. Hungarian conveys meaning through **word order
(focus), rich case suffixes, and verb prefixes** — not through English
structure. The whole job is to **rebuild each thought the Hungarian way**,
then check the story matches 1:1. This principle governs every rule below.

## 2. ZERO PASSIVE VOICE — the #1 AI-detector ⭐
Hungarian rejects the passive. English passives must become **active** or
**3rd-person plural (impersonal)**:
- "The book was stolen" → **Ellopták a könyvet.** (They stole the book.)
- "He was found dead" → **Holtan találták.** (They found him dead.)
- "It was decided" → **Úgy döntöttek.** / **Elhatározták.**
- NEVER *"el lett lopva" / "meg lett találva"* — the "lett + -va/-ve"
  construction is the single loudest cheap-translation marker in Hungarian.
The rare true-stative *-va/-ve van* ("az ajtó be van zárva" = the door is
[in a state of] closed) is acceptable ONLY for a resulting state, never for
an action. When in doubt, go active.

## 3. WORD ORDER — FOCUS MECHANICS (topic–comment) ⭐
English is fixed SVO; Hungarian order encodes **emphasis**. The single most
important element goes **immediately before the verb** (the focus
position); the topic comes first; everything else follows. Mirroring
English word order kills the emotion and reads as machine output.
- Neutral: *Holmes az ajtóra nézett.* (Holmes looked at the door.)
- Focus on WHERE: *Az ajtóra nézett Holmes.* (It was the door he looked
  at.)
- Focus on WHO: *Holmes nézett az ajtóra.* (It was Holmes who looked.)
Choose the focus that carries the English sentence's INTENT — build
suspense by placing the revealing word in focus, and by holding it back
where the English does. Negation and question words also pull to the
pre-verb slot. This is a rewrite, not a reordering of English.

## 4. AGGLUTINATION & AUDIO PACING (the Lego words)
Hungarian builds long words with stacked suffixes (*a barátjának a
kalapjával* — with his friend's hat). Literary vocabulary is welcome, but:
- **Cap monster words:** if a single word stacks so many suffixes that a
  narrator would choke, split the idea across two words / a possessive
  construction. Keep it **rhythmic and breathable** for audio.
- Established long words that are genuinely common (*rendőrkapitányság*)
  are fine — invented pile-ups are not.
- Prefer a clean possessive (*az ügy iratai* — the case's documents) over
  an ugly compound where both exist.

## 5. CONJUGATION & HARMONY — the instant native-check layer
- **Definite vs indefinite conjugation** must match the object:
  *Látja a nyomot* (definite — he sees THE clue) vs *Lát egy nyomot*
  (indefinite — he sees A clue). A mismatch is an immediate non-native
  flag. Watch the special **-lak/-lek** form (*Értem, amit mond* /
  *"megkérdezlek"* register).
- **Vowel harmony in every suffix:** back vs front (-ban/-ben, -hoz/-hez/
  -höz, -nak/-nek, -ra/-re, -ból/-ből). Foreign names harmonize by their
  sound: **Holmesszal** (with Holmes, -val assimilated), **Watsonnal**,
  **Lestrade-del**, **Baker Streeten** (on Baker Street).
- **Hyphen before suffixes on foreign names** ending in a silent vowel or
  odd letter: *Lestrade-del, Lestrade-nek*. Names ending in a pronounced
  consonant take the suffix directly: *Holmesnak, Watsonnak*.

## 6. CALQUES STRUKTURÁLIS — English skeletons under Hungarian words ⭐
Hungarian's traps are entirely its own — **do NOT import fixes from the
French, German, or Spanish files.** Sweep for:
| English skeleton | ❌ Calque | ✓ Native rebuild |
|---|---|---|
| "it makes sense" | értelmet ad | **van értelme** |
| "he has a hat" (possession) | ő birtokol egy kalapot | **van neki egy kalapja / van egy kalapja** |
| verb-prefix left stuck to verb under focus | *Holmes megnézte az ajtót* (when focus needs split) | under focus the prefix separates: *Az ajtót nézte meg Holmes* |
| "on the picture" (calqued preposition) | a képen **fent** | **a képen** (the case suffix IS "on") |
| "think about it" | gondol **arról** | **gondolkodik rajta / gondol rá** |
| existential "there is nothing in that" | *nincs semmi abban* | **ebben nincs semmi különös** |
| "I am interested in" | érdekelt vagyok -ban | **érdekel** (impersonal: *engem érdekel*) |

Rules behind the table:
- **Verb prefixes (igekötő) move.** Neutral: *megnézte*; under focus or
  negation they detach and follow the verb: *nem nézte meg*, *az ajtót
  nézte meg*. Getting this wrong is a classic AI tell.
- **Possession is "van neki",** not an English "have" verb.
- **Postpositions and case suffixes replace English prepositions** — never
  add a redundant adverb to mimic the English preposition.
- **Many English "I feel / I am interested / I like" clauses become
  impersonal** in Hungarian (*tetszik nekem, érdekel, fáj a fejem*).
- **THE STRUCTURE TEST (every paragraph in QC):** *"Would a Hungarian
  novelist have BUILT this thought this way, or only worded it this way?"*
  If the skeleton is English, rebuild — don't re-dress.

## 7. FORMALITY — ÖNÖZÉS
All adults of the era use **Ön** (+ 3rd-person verb): *„Mit gondol,
Watson?"* Holmes and Watson included, always. Clients, police, suspects:
Ön. **Te (informal) is forbidden** except addressing a child (street
urchins). **Avoid *maga*** for the gentlemen — it is period-off and can
read as distant or curt; Ön is the safe aristocratic register. (Maga may
suit a rough character speaking down to someone, used consciously.)

## 8. DIALOGUE MECHANICS
- Hungarian **„low-99 / high-99" quotation marks** around speech; em-dash
  before the tag: *„Álljon meg!" — mondta Holmes.* No English "...".
- Tag verbs vary (avoid repeating *mondta*): **felelte, kérdezte,
  suttogta, dörmögte, jegyezte meg, vetette közbe, folytatta, szólt,
  csattant fel.** Keep tags lean — the voice carries emotion.
- Action beats on their own paragraph. New paragraph per speaker; re-anchor
  the speaker by name every few lines in long exchanges.
- Ping-pong rhythm; no monologue over ~4 sentences except the final reveal.

## 9. MODERN WORDS — BANNED (period ~1880–1905)
*oké · szuper · menő · stresszel · csekkol · fair · sokk* (as filler) ·
*random · gáz* (as "bad"). Convey period through vocabulary, not archaism
overload — keep it accessible.

## 10. HUNGARIAN AI-CLICHÉ BANS
*hideg futott végig a hátán* (a chill ran down his back) · *az árnyak
táncoltak* · *tapintható feszültség* (palpable) · *nem is sejtette, hogy* ·
*fülsiketítő csend* · *a hazugságok szövevénye* as a tapestry-tic ·
*csillogó / éteri* · *mindennek ellenére a levegőben lógott* · *a
végkifejlet* as a stock reveal-word. Write plain, concrete, period-natural
Hungarian.

## 11. REGISTER BY CLASS
- **Holmes:** választékos, irodalmi magyar — precise, economical,
  occasionally theatrical at reveals. At most one or two quiet aphorisms
  per episode.
- **Watson (narrator):** cultivated, warm, modest — HU-02 is his voice.
- **Working-class (Cobb, cabmen, servants):** short main clauses, plain
  concrete words; Cobb's one permitted marker = **clipped, verbless-where-
  natural sentences** (*„Nem jött, Holmes úr."*) — a few per scene, NEVER
  dialect spelling, NEVER eye-dialect.
- **Officials (Lestrade, Thorne):** correct, slightly stiff, professional.

## 12. LENGTH & IDIOM
- Hungarian runs ≈ **0.85–0.95×** English in words (agglutination), similar
  speaking time. Any compression/expansion comes from **Hungarian
  structure**, never added content or padding.
- Idioms rebuilt, never literal: *"pulling my leg"* → **ugrat / húzza a
  szavamat**-type rebuild (choose the natural Hungarian idiom) ·
  *"raining cats and dogs"* → **úgy esik, mintha dézsából öntenék** ·
  *"caught red-handed"* → **tetten érték** · *"a fortnight"* → **két hét**.
  London colour may be adapted to legible equivalents.
