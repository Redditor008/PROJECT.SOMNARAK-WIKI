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
| **Designation** | `AA-BB-XX` — two letters, two letters, two digits. See §5 |
| **Name** | the name the sector uses — not what it was called before |
| **Type** | `SU` · `NS` · `AB` · `MY` — Subject, Non-Subject, Abstract, Mythic (see §3) |
| **Face** | Sorrow · Love · Rage · Emptiness — **one**, never two |
| **Shape** | 1–7, by the shape's name (Broken, Overflow, Borne, Risen, Whispered, Hollowed, Kept) |
| **Sector** | which of the ten, by number and name; and the ward inside it |
| **First record** | when it was first named, and the document that names it — **by event, not by year** (see §9) |
| **Status** | Active · Settled · Contained · Unverified · Missing · `—` (see §8) |

**May never hold:** how it behaves, what it looks like, who it was, what the sector believes.
Those belong in II, III and IV.

---

### PART II — THE SHAPE
*What a person standing in front of it would see, and what it does. This is the part that is
observable.*

| Field | Entry |
|---|---|
| **The tell** | the one sign that identifies the face before anything else is known |
| **Form** | what the body, object, place or story actually is |
| **Reach** | how far its effect extends — a room, a road, a sector, a rumour |
| **Behaviour** | what it does, in order, when it is doing something |
| **Effect** | what happens to a person inside its reach |
| **Escalation** | what makes it worse, and what it does then |
| **Ceiling** | the most it has ever been recorded doing |
| **Idle state** | *NS only* — what it looks like when nothing is happening |
| **Where it is** | *AB only* — the place, wording or span it occupies |
| **Why the pointing fails** | *AB only* — one sentence: why neither the first nor the second test passes |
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
| **What was left** | what the sector found afterwards |
| **Witness** | the one person or record that saw it happen |

**May never hold:** what the Aberrant does now (II), or the sector's version of the story (IV).
**If nobody saw it break, the field says so in those words.** *Unwitnessed* is a legal entry, and it
is the most common one.

---

### PART IV — THE STORY
*What the world makes of it. The part the world gets wrong.*

| Field | Entry |
|---|---|
| **The telling** | the sector's version, as the sector tells it |
| **What it gets wrong** | one sentence, against Part III |
| **The ledger** | the sector's own count, and whether it agrees with the record's |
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
kettle in §11 is filed `NS` and has killed nobody. The types answer one question only: *what can be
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

**Two things the law does not forbid.** A **deliberate contradiction** — the sector says one thing
in IV and the record has the other in III — is not a repeat; it is the record working. And a
**short pointer** (*"see the break"*) is not a repeat; it is a signpost.

---

## 5. The designation grammar — both letters do work

The design follows L Corp's, and the point of L Corp's is simple: **you read the code and you already
know what kind of thing it is before you open the file.** Their first letter is the origin class
(`F` fairytale, `T` trauma, `O` original), their second number is the shape class, and the last is the
unique id. **Every position tells you something.** So both letter pairs here tell you something, and
the number is only the id.

```text
AA-BB-XX            MO-NS-14
                    AA  = the face:    SO Sorrow · LO Love · RA Rage · EM Emptiness
                    BB  = the type:    SU Subject · NS Non-Subject
                                       AB Abstract · MY Mythic
                    XX  = the number:  two digits, the record's number on its shelf
```

**Six characters and two hyphens. Nothing else is in the designation.** Read left to right: **which
face → which type → which one.** No prefix, no project initial, no `NH-` — **the folder is the
project.** `SE-` and everything like it is gone: the old edition made a clerk learn a code before they
could open a file.

- **First pair — the face.** Two letters, and only the four: `SO` Sorrow · `LO` Love · `RA` Rage ·
  `EM` Emptiness. This is the pair L Corp uses for *where it came from*; here the origin **is** the
  face, so the origin letters are the face letters. It is the first thing a clerk reads, because the
  face is the first thing that will kill them.
- **Second pair — the type.** Two letters, and only the four: `SU`, `NS`, `AB`, `MY` (§3). The type
  decides who is sent and what can be done when they arrive.
- **The number — `XX`.** Two digits, zero-padded, `01`–`99`: the record's number. **It is never
  reused** — not when a record is closed, not when a sector is redrawn, not when a type is
  corrected. A shelf that runs past `99` starts a second shelf; the number never grows to three digits.

**Why the sector is no longer in the code.** It was the pair doing no work. The sector is a fact
about *filing* — it lives in Part I as a field, beside the date and the witness. **A designation names
what the thing is; the part-one fields say where it was found.** Every letter in the code now answers
"what is this" — face, then type — which is exactly what L Corp's letters answer.

**How this reads against L Corp's own code.** Their format is `letter-number-number` — origin class,
shape class, unique id — and the point is that a clerk can classify an Aberrant from the code alone.
The mapping here is deliberate, not decorative:

| L Corp | Narrahan | Note |
|---|---|---|
| `F` `T` `O` `D` — origin class, one letter | `SO` `LO` `RA` `EM` — the face, two letters | the origin **is** the face |
| second number — shape class | `SU` `NS` `AB` `MY` — the type, two letters | what it is to stand in front of |
| third number — unique id | `XX` — the record's number | the only id |
| legacy suffix letter — risk level | `-#` — the annex letter | a different job; see §6 |

**Shape is not in the designation either.** It is in Part I with everything else. A code that carries
face and type already tells a clerk what they are walking into; the shape is the detail the file
exists to record.

**One of everything.** One face, one type, one number. A thing that appears to be two faces is filed
under the one doing the work, and the other is recorded in II as part of the effect — so no
designation names two things.

**The one thing still open** is the **order of the two letter pairs**: face-then-type (what this file
uses — *which, what, which one*) or type-then-face (L Corp's order, letter-then-number). A one-line
swap, and every example moves with it.

---

## 6. The two other writings — the annex and the registry number

Read the placeholders before anything else, because they are what got this wrong once already:

```text
# = a LETTER          X = a NUMBER
AA-BB-XX            MO-NS-14            the record:       two letters, two letters, two digits
AA-BB-XX-#          MO-NS-14-A          the annex:        a letter added, the same record
AA-BB-XXXX          MO-NS-1402          the registry:     the number taken out to four digits
```

The plain designation, `AA-BB-XX`, is **the record**. The other two writings are not different kinds of
Aberrant — they are **the other paperwork a sector keeps**. Both keep the record's own pairs.

**Law of the suffix.** A suffixed designation **always names a file that exists.** It is not a new
record and **never appears in the Part I field** — Part I carries the record's own designation and
nothing else. The suffix lives in the footer and the file name, and a reader who has only the suffix can
find the record it belongs to.

### The annex — `AA-BB-XX-#` : one LETTER, not a digit

*A further document about the same record.* One dash and **one letter**, because the symbol says
letter. **The letter is the annex's own mark, and the same letter is never used twice on the same
record.**

| Suffix | Is | Who files it |
|---|---|---|
| `-A` | the first annex: the thing the record could not fit | the clerk who closed the record |
| `-B` | the second annex: a later finding, or a second witness | whoever found it, under the record's own number |
| `-C` | the third annex: a disagreement with the record — **including an annex that corrects it** | the sector, over its own name |

**Rules.** An annex carries **no new number, no new type, no new sector** — it borrows all three. It
may **correct** the record it hangs from, and when it does the correction is recorded **in the annex**,
never by editing the main file. **An annex never carries a suffix of its own** — there is no `-A-B`.
And **the letters run A, B, C — never a digit**: a digit after the dash would be a number, and the
number is already on the record.

### The registry writing — `AA-BB-XXXX` : four DIGITS

*The same record's number, written out at length.* The symbol says number, so this writing is
**numerals — four of them, never letters.** It is not a description and not a name; it is the file's
number taken out to full length, for the registry that keeps every shelf in one list.

```text
MO-NS-14            the record          the number on its own shelf
MO-NS-1402          the registry        the same number, written to four digits
```

| Rule | What it means |
|---|---|
| **Exactly four digits** | no more, no fewer, no letters, no hyphen inside the run |
| **The number is the same number** | the two digits on the record, then the two the registry uses to mark the shelf the record sits on |
| **One per record, and it never changes** | not when the record is corrected, not when a sector is redrawn |
| **Different from the type letters** | never a word, never `SU`, `NS`, `AB`, `MY` — those are letters and this is a number |
| **No collision across the folder** | two records may never share four digits |

**Which one is used when.** The plain `AA-BB-XX` is the **file's own name**. The annex is used when a
document is *about* a record. The four-digit registry form is used when a sector's record is listed
in the registry beside every other sector's — **the registry writes numbers, so the registry gets
numbers.**

**What the Part I field says.** One rule, stated once: **Part I carries the designation the record was
written in.** A file written `AA-BB-XX` has `AA-BB-XX` in the field; a file written `AA-BB-XXXX` has
`AA-BB-XXXX` in the field; **a suffixed annex never has a field at all** — an annex is a document about
a record, not a record. Face, shape, type, sector and the number are fields of their own.

### The two symbols, written down once so they cannot be swapped again

| Symbol | Is | Example |
|---|---|---|
| `#` | **a letter** — one Latin capital | `A`, `B`, `C` |
| `X` | **a number** — one digit | `1`, `4` |

**A letter never becomes a digit and a digit never becomes a letter.** The annex takes a letter
(`#`); the registry takes digits (`X`).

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

## 8. The five statuses — and the empty one — what a record says about where the thing is now

Part I carries a **Status**, and until this section it was a list of words nobody had defined. Each
one is a claim about **where the Aberrant is**, not about how dangerous it is.

| Status | Means | Who may write it | What it forbids |
|---|---|---|---|
| **Active** | it is doing something now, and the sector has seen it do it | any clerk who has seen it | writing *Settled* in the same record |
| **Settled** | it has come to rest and stopped acting; **it is still there** — this is also *dead*, and the city has one word for both | the sector, after a full season with no event | reopening the record as *Active* — that needs an annex |
| **Contained** | the sector is keeping it from acting, and the keeping is the record | the sector that holds it | saying *how* — containment method belongs in the annex, not the record |
| **Unverified** | the file exists and the thing may not | the clerk who took the report | claiming it did anything in Part II |
| **Missing** | it was recorded, and now nobody can find it | any clerk, with the date it was last seen | closing the record. **A missing record is never closed.** |

**And the empty one.** Six legal entries in the field, five of them words: **`—`** means nobody has
looked yet, and it is not the same as *Unverified* — *Unverified* means somebody looked and could not
confirm. A record that says `—` is a record that has not been started.

**Status is not a warning.** A *Settled* Aberrant that is a Risen has not become harmless — it has
become **unbelieved** (see Part IV), and the two are not the same thing. The status says where the
thing is. What it would do is Part II, and what the sector thinks of it is Part IV.

**There is no *dead* status, because an Aberrant does not die.** It settles. *Settled* is the end of
the word, and the record does not carry a second word for the same event.

---

## 9. How the record is written — nine rules

The schema says what goes where. These say how it sounds. **A record is written by a clerk who is
tired, in a sector that is not grateful, and it is read by someone who may have to go there.**

| # | Rule | Not this | This |
|---|---|---|---|
| 1 | **The record is written in the past tense and the present tense only.** It never writes *will*. | *it will take anyone who picks it up* | *it has taken two men who picked it up* |
| 2 | **No number the sector did not count.** A count is a record artefact. | *roughly a dozen* | *the ledger counts eleven* |
| 3 | **The tell is one sentence, and it is a thing you can see.** | *an unsettling presence* | *the lid is warm at noon* |
| 4 | **Never explain the face.** Part II shows it; naming it is Part I's job. | *because she was so sad* | *it sets the cup down and does not lift it again* |
| 5 | **The break is one sentence.** If it needs two, it is two records. | *(a paragraph)* | *the morning the stall was sold — she did not come out* |
| 6 | **Quote the sector, do not tidy it.** Errors stay in the quotation. | *they believe it was a drowning woman* | *"it was the woman from the canal" — she drowned, they say* |
| 7 | **No word for another world.** Not *haunted*, not *abnormality*, not *entity*. | *the haunted kettle* | *the kettle* |
| 8 | **The record never argues with itself in the same part.** Disagreement is Part IV's work. | *(two versions in Part II)* | *(one version in II; the other in IV)* |
| 9 | **If it is not known, say it is not known.** *Unwitnessed*, *—*, *the record cannot say*. | *(left blank)* | *Unwitnessed.* |

**Rule 1 is the one that does most of the work.** A record reports what happened. It has no opinion
about what will happen, and the moment it predicts it stops being a record.

**Rule 7 is the one that gets broken most.** Every other world's vocabulary is a habit; the words
that belong to this world are the four faces, the seven shapes, the four types, and the plain names of
objects. Anything else is a trespass.

**How a record is dated — there is no calendar.** The city does not count years. It has never agreed
on a year one, and it does not need one: **a date is the event, named.** *The winter the canal froze.*
*The season the Kilns went out.* *The month after the stair was rebuilt.*

- **No year numbers.** A record that says *Year 14* is a record written by someone from another world.
- **A date is what everyone in the sector already says.** If two sectors name the same event
  differently, **both names are written** — the disagreement is the dating.
- **A document is named the same way**: *the low market ledger*, *the winter ledger*. A document takes
  the name of the event it records, not a number of its own.
- **Order is kept, not counted.** A record says what came before it (*"after the kettle was filed"*),
  and the chain of *after* is the only timeline the city has.

---

## 10. The validation checklist — eight questions before a record is filed

| # | Question | Passes when |
|---|---|---|
| 1 | Are there exactly four dividers? | four part labels, none skipped |
| 2 | Does each part hold only its own fields? | I is clerical, II observable, III human, IV belief |
| 3 | Is any fact said twice? | each fact appears in one part; others point |
| 4 | Is the face singular? | one of four, and II shows it rather than naming it |
| 5 | Is the break witnessed or marked unwitnessed? | one of the two, and never blank |
| 6 | Does IV say something the record cannot? | the sector is wrong in writing |
| 7 | Is the type declared, and does Part II carry what it requires? | `SU`·`NS`·`AB`·`MY` in Part I, and the matching field in Part II |
| 8 | If the cover is suffixed, is the record it names real? | an annex names a file that exists; a registry number is unique and is never a type code |

---

## 11. One worked example, all four parts at once

```text
MO-NS-14 — The Kettle That Was Not Ours

PART I — THE FILING
  Type: Non-Subject (NS). Face: Sorrow (SO). Shape: 3 (Borne).
  Sector: 02 the Kitchenrow, Ward Nine — the low market.
  First record: the winter the canal froze — the low market ledger. Status: Settled.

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

**The same file in the other two writings.** `MO-NS-14-A` is the first annex — a later finding about
the kettle. `MO-NS-1402` is the same record in the registry form, its number written to four digits.

**Only one placeholder per part is filled in this example on purpose.** The schema is not a form to
be completed by the numbers; it is four rooms, and the record says what the sector knows.

### Two more, so the type-carried fields can be seen working

**A Mythic — `RA-MY-07`, "The Debtor's Nail".** Type `MY`, so Part II must carry a **use mode**:

```text
PART I — THE FILING
  Type: Mythic (MY). Face: Rage (RA). Shape: 3 (Borne). Sector: 06 the Coinrow, Ward Two.
  Status: Contained.

PART II — THE SHAPE
  An iron nail, black, in a wooden tray the size of a hand.
  The tell: it is cold in the hand and heats when a debt is named aloud.
  Use mode: Discharged. The nail is driven once into a doorframe and is spent.
  What it costs: the nail, and the doorframe, and the room behind it.

PART III — THE BREAKING
  Was: a collector of debts, forty years, whose ledger was found perfect.
  The break: the afternoon he was refused.

PART IV — THE STORY
  The telling: whoever drives the nail gets what they are owed.
  What it gets wrong: the nail grants the first debt named, not the one intended.
```

**An Abstract — `EM-AB-03`, "The Room That Counts".** Type `AB`, so Part II must carry **where it is**
and say why the pointing fails:

```text
PART I — THE FILING
  Type: Abstract (AB). Face: Emptiness (EM). Shape: 6 (Hollowed). Sector: 03 the Roofline, Ward Four.
  Status: Active.

PART II — THE SHAPE
  A landing on the north stair, third turn, that is one step longer than the stair allows.
  The tell: the counting of steps comes out wrong, always by one.
  Where it is: the landing only — a place, not a thing in the place.
  Why the pointing fails: there is no object to point at; the thing that is wrong is the length.
  Reach: the stair.

PART III — THE BREAKING
  Was: a child sent to count the steps, in the year the stair was rebuilt.

PART IV — THE STORY
  The telling: someone is still walking the stair, and will finish it.
  What it gets wrong: the stair has been walked every day since; the counting is what never ends.
```

**These two exist to show the type fields doing their work** — the `MY` record without a use mode and
the `AB` record without a "why the pointing fails" are both invalid under §3.

---

## 12. What this schema deliberately does not have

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
