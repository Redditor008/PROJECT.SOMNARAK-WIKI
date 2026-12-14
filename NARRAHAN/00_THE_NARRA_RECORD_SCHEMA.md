# PROJECT NARRAHAN — THE NARRA RECORD SCHEMA

**What this is.** The shape of every Aberrant file in the reboot. One file, **four dividers, four
sections**, nothing said twice.
**Builds on:** [`NARRAHAN_WORLD_FOUNDATION.md`](NARRAHAN_WORLD_FOUNDATION.md) — the four faces, the
seven shapes, the breaking point.
**A record is called a Narraspect.** A manifestation is a **Narra**.

---

## 1. The law of the four dividers

A record is read in four movements and a movement cannot leak into another one.

```text
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  PART I — THE FILING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  PART II — THE SHAPE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  PART III — THE BREAKING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  PART IV — THE STORY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Four labels, seven rules.** The label names the part; the rule under it closes the part. A reader
who meets a `━` line knows one movement has ended and the next has not begun.

The divider is **one rule of `━` above the part label**, and one rule **below** it — 72 columns of `━`, the width the repo's own boxes use.
It is not a box (it does not start with `+` or `|`) and it is not a heading — it is a **hard change
of register**, and a reader who loses their place looks for the next `━` line.

**Four of them. Always four. Never three, never five.** A record that needs a fifth part needs two
records.

---

## 2. What each part holds — and what it may never hold

### PART I — THE FILING
*What this is, on a shelf. The clerical identity of the thing.*

| Field | Entry |
|---|---|
| **Designation** | `##-##-XX` — two digits, two digits, two letters. See §5 |
| **Name** | the name the district uses — not what it was called before |
| **Type** | `SU` · `NS` · `AB` · `MY` — Subject, Non-Subject, Abstract, Mythic (see §3) |
| **Face** | Sorrow · Love · Rage · Emptiness — **one**, never two |
| **Shape** | 1–7, by the shape's name (Broken, Overflow, Borne, Risen, Whispered, Hollowed, Kept) |
| **District** | where it is filed and where it is dangerous |
| **First record** | date + the document that first names it |
| **Status** | Active · Settled · Contained · Unverified · Missing |

**May never hold:** how it behaves, what it looks like, who it was, what the district believes.
Those belong in II, III and IV.

---

### PART II — THE SHAPE
*What a person standing in front of it would see, and what it does. This is the part that is
observable.*

| Field | Entry |
|---|---|
| **The tell** | the one sign that identifies the face before anything else is known |
| **Form** | what the body, object, place or story actually is |
| **Reach** | how far its effect extends — a room, a road, a district, a rumour |
| **Behaviour** | what it does, in order, when it is doing something |
| **Effect** | what happens to a person inside its reach |
| **Escalation** | what makes it worse, and what it does then |
| **Ceiling** | the most it has ever been recorded doing |
| **Idle state** | *NS only* — what it looks like when nothing is happening |
| **Where it is** | *AB only* — the place, wording or span it occupies |
| **Use mode** | *MY only* — Worn, Held or Discharged, and what it costs |

**May never hold:** the face's name restated in a sentence (*"it is sad because…"* — the face is
Part I's field, and Part II shows it instead of saying it), who it was before, or what anybody
believes about it.

---

### PART III — THE BREAKING
*Who it was when it was a person, and the moment the vessel stopped letting it out.*

| Field | Entry |
|---|---|
| **Was** | the human being, by name if the ledger has one |
| **Carried** | the face they were born under, and for how long |
| **The break** | the event — a date, a place, and one sentence of what happened |
| **What was left** | what the district found afterwards |
| **Witness** | the one person or record that saw it happen |

**May never hold:** what the Aberrant does now (II), or the district's version of the story (IV).
**If nobody saw it break, the field says so in those words.** *Unwitnessed* is a legal entry, and it
is the most common one.

---

### PART IV — THE STORY
*What the world makes of it. The part the world gets wrong.*

| Field | Entry |
|---|---|
| **The telling** | the district's version, as the district tells it |
| **What it gets wrong** | one sentence, against Part III |
| **The ledger** | the district's own count, and whether it agrees with the record's |
| **Open** | what the record cannot say and does not pretend to |
| **Filed by** | who wrote this, and what they were not allowed to ask |

**May never hold:** a fact that is already in I, II or III. Part IV is the only part allowed to be
**wrong**, and the record shows it being wrong on purpose.

---

## 3. The four types — what kind of thing it is to stand in front of

The **shape** (1–7) says what the emotion did. The **type** says *what the thing is* — and therefore
what can be done about it. Both are required in Part I; **neither replaces the other.**

| Type | Code | Is | The test | What can be done |
|---|---|---|---|---|
| **Subject** | `SU` | a living thing — human, animal, monster, plant, anything that moves on its own | **it moves on its own, and when it stops it is still alive** | you can speak to it, and it can answer |
| **Non-Subject** | `NS` | an inanimate thing carrying a feeling — it may move, it may even seem alive, but at rest it looks like an object | **point at it while nothing is happening: you are pointing at a thing** | you can move it — and you will be tempted to |
| **Abstract** | `AB` | at first glance SU or NS, and then neither — an Aberrant **of shape or of mechanic**: a place, a condition, a rule, a rumour, a span of time | **you cannot point at it — you can only say where it is** | you can only describe it, and stay out of it |
| **Mythic** | `MY` | an object that is **used** — the relic and tool class; its whole behaviour is a use mode | **is there a thing in your hand, and is the using of it how it acts?** | you can use it. **That is the danger.** |

**Law of the first glance.** *Abstract* is defined by **failing the first two tests**, not by being
strange. Point at it and it is alive → `SU`. Point at it and it is a thing → `NS`. Point at it and
the pointing fails → `AB`. A record may not file `AB` until it has written, in Part II, **why the
pointing fails.**

**Law of the idle state.** A Non-Subject may move, may seem alive, may even answer a question. What
files it is **what it looks like when nothing is happening**. That is why `Idle state` is a Part II
field for `NS` only.

**Law of the use mode.** A Mythic must state **one** of the three modes below. This is the old
edition's relic triad, kept because it worked, and given plain names:

| Mode | Old name | How it is used | When it acts | What it costs |
|---|---|---|---|---|
| **Worn** | Indumentum (I-Relic) | worn, held or mounted on the body | continuously, while it is on you | it is on you |
| **Held** | Offertorium (O-Relic) | unbroken touch, a steady gaze, or a spoken invocation | only while the hold is kept | the hold — let go and it stops |
| **Discharged** | Arcanum (A-Relic) | one trigger, once | immediately, once | **it is spent** |

**Law of Mythic ≠ Risen.** This is the one collision in the vocabulary and it is settled here. A
**Risen** *is* a story that has become real: there is nothing in your hand, and you cannot pick it
up. A **Mythic** *is* an object you use: it may well be **fuelled by a story** — *the blade of the man
who did it* — but **if there is a thing in your hand and the using of it is how it acts, the type is
`MY`**, and the story is written up in **Part IV as the telling**.

**Law of shape.** The type does not choose the shape, but it rules some out. These are the filings
that are legal:

| Type | May file these shapes | May never be |
|---|---|---|
| `SU` | Broken (1) · Kept (7) · Risen (4) when the myth took a body | Whispered (5) · Hollowed (6) |
| `NS` | Borne (3) · Kept (7) when the thing keeps a person · Whispered (5) when the thing is only believed | Broken (1) |
| `AB` | Overflow (2) · Risen (4) · Whispered (5) · Hollowed (6) | Broken (1) |
| `MY` | Borne (3) with a use mode · Risen (4) told through an object | Overflow (2) · Hollowed (6) |

**Law of not rank.** **The types are not sizes.** A Subject is not more dangerous than an object. The
kettle in §8 is filed `NS` and has killed nobody. The types answer one question only: *what can be
done about it, and by whom.*

**What the type requires of Part II.** A record is not filed until Part II carries what its type
demands:

| Type | Part II must carry |
|---|---|
| `SU` | **Form** as a body, and a **tell** the body performs |
| `NS` | **Form** as an object, plus an **idle state** |
| `AB` | a **where it is** — and why the first two tests failed |
| `MY` | a **use mode** — Worn, Held or Discharged — and what it costs |

---

## 4. The law of no repeat

This is the rule that makes the four dividers worth having.

**A fact is filed once, in the part that owns it. Every other mention points at it by name.**

| If the fact is… | it lives in | and is referred to elsewhere as |
|---|---|---|
| a designation, a face, a status | **I** | "the designation", never re-spelled |
| a symptom, a reach, a behaviour | **II** | "what Part II records" |
| a person, a date, the break | **III** | "the break", never retold |
| a belief, a rumour, a count | **IV** | "the telling" |

**The test:** read the four parts in order. If any sentence in II, III or IV could be deleted without
losing something the record nowhere else says, **it is a repeat** — cut it, or move the fact to the
part that owns it.

**Two things the law does not forbid.** A **deliberate contradiction** — the district says one thing
in IV and the record has the other in III — is not a repeat; it is the record working. And a
**short pointer** (*"see the break"*) is not a repeat; it is a signpost.

---

## 5. The designation grammar

```text
##-##-XX            14-09-XX
                    ##  = the file: two digits, the order the record was opened
                    ##  = the district: two digits, where it is filed
                    XX  = two letters, a class mark
```

**Six characters and two hyphens. Nothing else is in the designation.** It is a shelf position — the
shortest string a clerk can read out loud and be understood. There is no prefix, no project initial,
and no letter for the type, the face or the shape, because **all of that is already written inside
the file.** A designation that tried to carry the world's whole taxonomy was a code a clerk had to be
taught; this one is a label on a shelf.

- **First pair — the file.** Two digits, zero-padded: `01` to `99`. **The number is never reused** —
  not when a record is closed, not when a district is redrawn.
- **Second pair — the district.** Two digits, the same two digits that district uses on its ledgers.
- **The two letters — the class mark.** Two letters, and **only two letters ever.** The class mark is
  a filing convenience, not the classification: **the classification is the Type in Part I, and the
  designation does not repeat it.** `SU`, `NS`, `AB`, `MY` are never in a code.

**The class-mark table is not written yet, and it is the one thing in this schema that needs your
voice.** Three possible schemes are on the table; each answers a different question, and the letters
mean nothing until one of them is chosen.

| Scheme | The letters say | Example | What it costs |
|---|---|---|---|
| **A — the status** | whether the record is live, settled, or unwitnessed | `14-09-SD` | a settled record can never go back to live |
| **B — the district's house** | which office filed it, so two districts never share a shelf | `14-09-WN` | says nothing about the thing itself |
| **C — the hand that wrote it** | who wrote the record, and what they were not allowed to ask | `14-09-KM` | turns the shelf into a personnel file |

**Whichever is chosen, the law holds:** two letters only, no prefix, no project initial, and the
classification is never in the code.

**No `NH-`, no project initial, no prefix of any kind.** The project name is not in the designation —
**the folder is the project.** The old edition put `SE-` in front of every code and then had to
explain the prefix on every file; that prefix is gone.

**One of everything.** One file number, one district, one class mark. A thing that appears to be two
faces is filed under the one doing the work, and the other is recorded in II as part of the effect —
so there is no designation that names two things, and none that names a type.

---

## 6. The shape numbers

| # | Shape | The one-line test |
|---|---|---|
| 1 | **Broken** | it is a person, and the person is not driving |
| 2 | **Overflow** | it has no vessel and it has weather |
| 3 | **Borne** | it is a thing you can pick up, and it is warm |
| 4 | **Risen** | it is doing what the story said, including the parts nobody told |
| 5 | **Whispered** | its only evidence is that everyone is sure |
| 6 | **Hollowed** | you stop wanting things while you are in it |
| 7 | **Kept** | it is polite, it explains itself, and it is not lying |

---

## 7. The validation checklist — seven questions before a record is filed

| # | Question | Passes when |
|---|---|---|
| 1 | Are there exactly four dividers? | four part labels, none skipped |
| 2 | Does each part hold only its own fields? | I is clerical, II observable, III human, IV belief |
| 3 | Is any fact said twice? | each fact appears in one part; others point |
| 4 | Is the face singular? | one of four, and II shows it rather than naming it |
| 5 | Is the break witnessed or marked unwitnessed? | one of the two, and never blank |
| 6 | Does IV say something the record cannot? | the district is wrong in writing |
| 7 | Is the type declared, and does Part II carry what it requires? | `SU`·`NS`·`AB`·`MY` in Part I, and the matching field in Part II |

---

## 8. One worked example, all four parts at once

```text
14-09-XX — The Kettle That Was Not Ours

PART I — THE FILING
  Type: Non-Subject (NS). Face: Sorrow. Shape: 3 (Borne).
  District: the low market, Ward Nine.
  First record: the winter ledger of the ninth year. Status: Settled.

PART II — THE SHAPE
  A copper kettle, ordinary, on a stall that has not traded in living memory.
  The tell: it is warm when nobody has boiled it.
  Reach: the width of the stall. Effect: whoever picks it up sets it down again
  and cannot say what they wanted.
  Idle state: dull copper, no steam, and the lid does not rattle.

PART III — THE BREAKING
  Was: a woman who kept the stall for forty-one years.
  Carried: Sorrow, since the year the stall changed hands.
  The break: the morning the stall was sold — one sentence, unwitnessed.

PART IV — THE STORY
  The telling: the kettle belongs to a woman who drowned in the canal.
  What it gets wrong: the canal is a hundred years younger than the kettle.
  Open: whether it can be carried out of the ward.
```

**Only one placeholder per part is filled in this example on purpose.** The schema is not a form to
be completed by the numbers; it is four rooms, and the record says what the district knows.

---

## 9. What this schema deliberately does not have

- **No power table.** The old edition scored every incident on a ten-point threat scale. An Aberrant
  is not stronger or weaker than another — it is **more or less believed**, and Part IV is where that
  is recorded.
- **No equipment section.** Nothing in this world is issued to contain through items. Containment is
  the record's business, not a section of the record.
- **No rank ladder.** The seven shapes are forms, not tiers.
- **No fifth type.** `SU`, `NS`, `AB`, `MY` and nothing else. A thing that reads as two types is
  filed under the one that answers the test — and the other is recorded as part of the effect.
- **No type that is a rank.** `AB` is not `SU` refused; `MY` is not `NS` promoted. See §3.
- **No appendix in the same file.** Notes, corrections and disagreements live in the filing, not in a
  second half bolted on below. **This is the divider change: the old edition ran two more loops
  after its appendix and repeated everything it had already said.**

---

*Four dividers. Four sections. One filing each. Nothing said twice.*
