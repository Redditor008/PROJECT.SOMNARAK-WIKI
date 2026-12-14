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
| **Designation** | `AA-BB-XX` — two letters, two letters, a number. See §5 |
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
kettle in §9 is filed `NS` and has killed nobody. The types answer one question only: *what can be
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
AA-BB-XX            WN-NS-14
                    AA  = the district: two letters, the district's own pair
                    BB  = the type:    SU Subject · NS Non-Subject
                                       AB Abstract · MY Mythic
                    XX  = the number:  two digits, the record's number on that shelf
```

**Six characters and two hyphens. Nothing else is in the designation.** It is a shelf position read
left to right: **where it is → what it is → which one.** There is no prefix, no project initial and no
`NH-` — **the folder is the project.** `SE-` and everything like it is gone: the old edition made a
clerk learn a code before they could open a file.

- **First pair — the district.** Two letters: the district's own pair, the same pair it uses on its
  ledgers. **The district pairs are not assigned yet** — they wait on the districts being named. The
  worked example uses `WN` for **Ward Nine**; that is the shape of a district pair, not an assignment.
- **Second pair — the type.** Two letters, and **only the four**: `SU`, `NS`, `AB`, `MY` (§3). The
  type is the first thing a clerk needs — it decides who is sent and what can be done — so it is in
  the code, and Part I repeats it as a field.
- **The number — `XX`.** Two digits, zero-padded, `01`–`99`: the record's number on that shelf. **It
  is never reused** — not when a record is closed, not when a district is redrawn, not when a type is
  corrected. A shelf that runs past `99` starts a second shelf; the number never grows to three digits.

**Face and shape are not in the designation.** They are in Part I with everything else. A designation
that tried to carry the whole taxonomy was a code a clerk had to be taught; this one is a label.

**One of everything.** One district, one type, one number. A thing that appears to be two faces is
filed under the one doing the work, and the other is recorded in II as part of the effect — so no
designation names two things.

**One thing is open on purpose, and one thing is a placeholder.** The **district pairs** are a
placeholder: they wait on the districts being named. The **order of the two letter pairs** is left open
until you decide it — **district then type** is a shelf address (*where, what, which*), and **type then
district** is L Corp's order (`T-09-78`: letter, then number). This file uses district-then-type; if
you want the other, it is a one-line swap and every example moves with it.

---

## 6. The annex suffix — two other ways to write a file

The plain designation, `AA-BB-XX`, is the **record**. Two more writings exist, and neither is a
different kind of Aberrant — they are **the other paperwork a district keeps**. Both keep the plain
designation and add a suffix.

```text
AA-BB-XX-#              WN-NS-14-2          the annex:        a second document
AA-BB-XXXX              WN-NS-INQT         the four-letter:  what it is, in four letters
```

**Law of the suffix.** A suffixed designation **always names a file that exists.** It is not a new
record, not a new number, and **never appears in the Part I field** — Part I carries the plain
`AA-BB-XX` and nothing else. The suffix lives in the footer and the file name, and a reader who has
only the suffix can find the record it belongs to.

### The annex — `AA-BB-XX-#`

*A second, third, fourth document about the same record.* One dash and **one digit**, in the order the
documents were added: `-1`, `-2`, `-3`. **The main record is never `-0`** — it has no suffix at all.

| Suffix | Is | Who files it |
|---|---|---|
| `-1` | the first annex: the thing the record could not fit | the clerk who closed the record |
| `-2` | the second annex: a later finding, or a second witness | whoever found it, under the record's own number |
| `-3` | the third annex: a disagreement with the record — **including an annex that corrects it** | the district, over its own name |

**Rules.** An annex carries **no new number, no new type, no new district** — it borrows all three. It
may **correct** the record it hangs from, and when it does the correction is recorded **in the annex**,
never by editing the main file. **An annex never carries a suffix of its own** — there is no `-2-1`.

### The four-letter writing — `AA-BB-XXXX`

*A description written in four letters.* The plain designation says **what shelf**; the four-letter
says **what it is** — and it replaces the number entirely, because in this writing there is no number:
the description **is** the identifier.

| Rule | What it means |
|---|---|
| **Exactly four letters** | no more, no fewer, no digits, no hyphen inside |
| **Uppercase, Latin, pronounceable as a word if possible** | a clerk should be able to say it |
| **One per record, and it never changes** | not when the record is corrected, not when a district is redrawn |
| **Different from the type letters** | the four-letter must not equal `SU`, `NS`, `AB`, `MY` or begin with them |
| **No collision across the folder** | two records may never share four letters |

**Examples of the form** (placeholders — the vocabulary is yours to write): `AA-NN-INQT` ·
`AA-NN-WTNS` · `AA-NN-LDGR`.

**Which one is used when.** The plain `AA-BB-XX` is the **file's own name**. The annex is used when a
document is *about* a record. The four-letter is used when a document must say what the thing **is**
in the designation itself.

**What the Part I field says in a four-letter record.** One rule, stated once: **Part I carries the
designation the record was written in.** A file written `AA-BB-XX` has `AA-BB-XX` in the field; a file
written `AA-BB-XXXX` has `AA-BB-XXXX` in the field; **a suffixed annex never has a field at all** — an
annex is a document about a record, not a record. Face, shape, type, district and the number are
fields of their own and are unaffected by which writing the cover uses.

---

## 7. The shape numbers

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

## 8. The validation checklist — eight questions before a record is filed

| # | Question | Passes when |
|---|---|---|
| 1 | Are there exactly four dividers? | four part labels, none skipped |
| 2 | Does each part hold only its own fields? | I is clerical, II observable, III human, IV belief |
| 3 | Is any fact said twice? | each fact appears in one part; others point |
| 4 | Is the face singular? | one of four, and II shows it rather than naming it |
| 5 | Is the break witnessed or marked unwitnessed? | one of the two, and never blank |
| 6 | Does IV say something the record cannot? | the district is wrong in writing |
| 7 | Is the type declared, and does Part II carry what it requires? | `SU`·`NS`·`AB`·`MY` in Part I, and the matching field in Part II |
| 8 | If the cover is suffixed, is the record it names real? | an annex names a file that exists; a four-letter is unique and is not a type |

---

## 9. One worked example, all four parts at once

```text
WN-NS-14 — The Kettle That Was Not Ours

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

**The same file in the other two writings.** `WN-NS-14-1` is the first annex — a later finding about
the kettle. `WN-NS-INQT` is the same record written in four letters instead of a number.

**Only one placeholder per part is filled in this example on purpose.** The schema is not a form to
be completed by the numbers; it is four rooms, and the record says what the district knows.

---

## 10. What this schema deliberately does not have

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
