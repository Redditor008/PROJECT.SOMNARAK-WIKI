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
| **Designation** | `NH-{{FACE}}{{SHAPE}}-{{NNN}}` |
| **Name** | the name the district uses — not what it was called before |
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

## 3. The law of no repeat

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

## 4. The designation grammar

```text
NH-{{FACE}}{{SHAPE}}-{{NNN}}        NH-S3-014
                                    NH = Narrahan
                                    S  = Sorrow   L = Love   R = Rage   E = Emptiness
                                    3  = shape number 1–7
                                    014 = the district's file number, in the order it was opened
```

**One face, one shape, one number.** A thing that appears to be two faces is filed under the one that
is doing the work, and the other is recorded in II as part of the effect. There is no `NH-SL-014`.

**The number is never reused** — not when a record is closed, not when a district is redrawn.

---

## 5. The shape numbers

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

## 6. The validation checklist — six questions before a record is filed

| # | Question | Passes when |
|---|---|---|
| 1 | Are there exactly four dividers? | four part labels, none skipped |
| 2 | Does each part hold only its own fields? | I is clerical, II observable, III human, IV belief |
| 3 | Is any fact said twice? | each fact appears in one part; others point |
| 4 | Is the face singular? | one of four, and II shows it rather than naming it |
| 5 | Is the break witnessed or marked unwitnessed? | one of the two, and never blank |
| 6 | Does IV say something the record cannot? | the district is wrong in writing |

---

## 7. One worked example, all four parts at once

```text
NH-S3-014 — The Kettle That Was Not Ours

PART I — THE FILING
  Face: Sorrow. Shape: 3 (Borne). District: the low market, Ward Nine.
  First record: the winter ledger of the ninth year. Status: Settled.

PART II — THE SHAPE
  A copper kettle, ordinary, on a stall that has not traded in living memory.
  The tell: it is warm when nobody has boiled it.
  Reach: the width of the stall. Effect: whoever picks it up sets it down again
  and cannot say what they wanted.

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

## 8. What this schema deliberately does not have

- **No power table.** The old edition scored every incident on a ten-point threat scale. An Aberrant
  is not stronger or weaker than another — it is **more or less believed**, and Part IV is where that
  is recorded.
- **No equipment section.** Nothing in this world is issued to contain through items. Containment is
  the record's business, not a section of the record.
- **No rank ladder.** The seven shapes are forms, not tiers.
- **No appendix in the same file.** Notes, corrections and disagreements live in the filing, not in a
  second half bolted on below. **This is the divider change: the old edition ran two more loops
  after its appendix and repeated everything it had already said.**

---

*Four dividers. Four sections. One filing each. Nothing said twice.*
