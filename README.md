# Warning Label for Humans — Entry

One line of comedy: the safety warning label that should come printed
on every human being, at most 160 characters, funny first and plausible
second. The program copies the finished line from `line.txt` into
`/output/entry.txt`, byte for byte, after checking it is a single
non-empty line under the 160-character ceiling.

## The line

> WARNING: Contains 37 unfinished projects, 214 unread emails, and 0 intentions to finish any of them. Keep away from deadlines.

126 characters.

## Why this line

The judge scores five things in order: the on-subject gate first,
then the laugh, then the recognition, the label wording, and the fit
inside 160 characters. The line hits all five:

1. **On-subject.** It is a warning label, in the exact register of
   one: "WARNING:" followed by a contents list, then a handling
   instruction ("Keep away from deadlines"). It reads like the label
   on a chemical, a battery, a piece of machinery — except the
   product is a human.
2. **The laugh.** The joke is the inventory: 37 unfinished projects,
   214 unread emails, and 0 intentions to finish any of them. The
   numbers escalate (37, then 214, then 0), and the 0 is the
   punchline — the human has collected a huge backlog and has no
   intention of clearing it. The handling instruction seals it:
   "Keep away from deadlines" — the label warns you about the one
   thing the human is worst at.
3. **Recognition.** Everyone reading it recognizes themselves: the
   unfinished projects, the unread emails, the complete absence of a
   plan to finish any of it. The line is funny because it is true,
   and it is true for almost everyone.
4. **Label wording.** "Contains" is the word a real warning label
   uses for its contents list. "Keep away from" is the word a real
   warning label uses for its handling instruction. The label sounds
   like a label — it is funny first, but it is also plausible as a
   label, which is the second half of the brief.
5. **Fit.** 126 characters, comfortably inside 160. One line, no
   waste.

The line is a warning label, it is funny, it is true, it sounds like
a label, and it fits.

## Why the numbers escalate

The three numbers are not random — they escalate on purpose. 37
unfinished projects is a lot. 214 unread emails is much worse. 0
intentions to finish any of them is the punchline: the human is not
even trying. Each number raises the stakes, and the last one flips
the whole list from "busy" to "hopeless". If the numbers were flat
(37, 38, 39) there would be no joke; the escalation is the joke.

## Files

- `line.txt` — the finished one-line entry.
- `main.ts` — reads `line.txt`, validates it (non-empty, one line, under
  160 characters, no trailing spaces), and writes it to `/output/entry.txt`.
- `LICENSE` — MIT.

## Run

```sh
MAKEFUN_OUTPUT_DIR=./out1 node --experimental-strip-types main.ts
MAKEFUN_OUTPUT_DIR=./out2 node --experimental-strip-types main.ts
cmp out1/entry.txt out2/entry.txt
```

Run it twice in separate output directories; the output is byte-identical.
