# Authoring IELTS Reading tests

This app takes content in two forms:

1. **Markdown** (recommended — fast to write in any text editor)
2. **JSON** (the internal data model; useful for scripting/generation)

Load either one via the start screen: **Import test file**, drag-and-drop onto
the window, or **Paste test**. Once loaded, use **⬇ Export ▾ → Standalone file
for students** to bake the test into a single HTML file you can send to students.

Pasted text doesn't have to be just the test: an AI assistant's reply ("Here's
your test:", a closing remark, a ` ``` ` fence around the whole thing) is fine —
the app looks for the fenced block or the `# Test:` line and loads just that,
the same way for a pasted file, a dropped file, or the paste box.

---

## 1. The Markdown format

### Structure

```
# Test: <title>
time: <minutes>

## <Part label, e.g. "Part 1">
### Passage: <passage title>
<paragraph 1>

<paragraph 2>

### Questions: <type>
instructions: <shown above the group>
<type-specific meta lines, e.g. limit:, reusable:, options:>

Q. <question stem>
A. <answer>
W. <why / evidence note>   (optional)

Q. <next question stem>
A. <answer>
```

- Blank lines and extra whitespace are ignored except where they separate
  paragraphs (a blank line = new paragraph) or end an `options:` block.
- The parser is **strict about content it doesn't recognise** — any line it
  can't classify raises an error naming the line number. Nothing is silently
  dropped.
- Question numbers are assigned automatically, in file order, starting at 1.

### Top-level fields

| Line | Where | Meaning |
|---|---|---|
| `# Test: My Title` | first line | Sets the test title (and a URL-safe `id` derived from it) |
| `id: custom-id` | before first `## Part` | Overrides the auto-generated id (used as the localStorage key) |
| `time: 20` | before first `## Part` | Time limit in minutes (default 20) |
| `strand: listening` | before first `## Part` | Switches the test to the **listening** layout (default `reading`). See "Strands" below. |
| `plays: 1` | before first `## Part` | Listening only: how many times a student may hear each part's recording before submitting — `1`, `2` or `unlimited` (the default; never written back). A play is used when it starts; it can be paused and resumed (also after a page refresh), but not wound back. After submitting there is no limit. The export window has the same choice (**🎧 Plays of each recording**), which changes the downloaded file only. See "Recordings" below. |
| `time: 0` | before first `## Part` | No time limit: no clock, and nothing submits itself. What **Class work / homework** sets when you export. |
| `results: hidden` | before first `## Part` | Hides results from students (default is shown). On submit they see a confirmation + an answer code to send you; you still see full results via **View a student's answers** or a returned file. In the editor this is the **📊 Show results** checkbox. A homework web page normally shows results whatever the file says; `python tools/publish_homework.py FR library/tests/<file>.md --hide-results` publishes a class test that keeps them hidden (still no clock; the Sheet gets everything). |
| `review: reveal` | before first `## Part` | Listening only: after submitting, show every answer at once. Without the line a listening test **re-listens before revealing** (`review: relisten`, the default, never written back): a question the student got wrong keeps its box open to try again, with ▶ Listen and Show location, and the transcript stays blurred until it is settled. See "Re-listen before reveal" below. Reading tests ignore it. |
| `roster: BTs, TT, QD` | before first `## Part` | Homework: the class's names or initials, comma-separated. A student file then asks students to **tap** their initials instead of typing a name. Without it, the usual name box. |
| `submit: https://…/exec` | before first `## Part` | Homework: the web address of your results Sheet (see `tools/sheet/SETUP.md`). On **Submit** the attempt is sent there — score, every answer, and later the second tries after re-listening — and the student sees **✓ Sent to your teacher**. If it can't be sent (no internet), they are told so and use the answer code as before. **Only a file with this line sends anything**; every other file still uploads nothing. A teacher preview, a returned file or a pasted code never sends. Must start with `https://`. |
| `title-align: center` | before first `## Part` | Centres every passage title and sets it a size larger, the way a printed paper does. Leave the line out for the usual left-aligned title (`centre` is read too; `left` is accepted and never written back). One setting for the whole test: in the editor it is the **Left | Centre** switch at the end of the title box when you edit a passage, and setting it on one part sets it for all. Not shown for a listening test, which has no passage on screen. |

### Strands — Reading vs Listening

A test is one of two **strands**, set once at the top with `strand:` (default
`reading` if the line is absent):

- **`reading`** — the familiar **two-pane** screen: the passage on the left, the
  questions on the right, with a draggable divider. Every part needs a
  `### Passage:` block.
- **`listening`** — a **single column**: no passage pane at all, just the
  instructions and questions (e.g. a Part 1 notes task). Use this when the
  source material is audio, so there is nothing for the student to *read* on
  screen. In a listening test the `### Passage:` block is **optional**; if you
  include one it is kept as a **hidden transcript** (for your reference / the
  answer key / future audio) and is **never shown to the student**.

```
# Test: Section 1 — Accommodation enquiry
time: 30
strand: listening

## Part 1
### Questions: note
limit: NO MORE THAN TWO WORDS AND/OR A NUMBER
instructions: Complete the notes below.
H. Property
Q. type: ___ flat
A. ground-floor
T. available from 1 September
Q. rent: £ ___ per month
A. 650
```

In the visual editor, the strand is the **🎧 Reading / Listening** dropdown in
the top bar; switching to Listening drops the passage pane for students (the
editor keeps the passage box as the optional transcript). The choice
round-trips as the `strand:` line.

### Part / passage

```
## Part 1
### Passage: Study links early friendships with sibling relationships
First paragraph...

Second paragraph...
```

In the app, a test opens on **its own page**: the settings that apply to the
whole test, a card for each part, and the buttons that preview or export it.
Clicking a part's card opens that part; the arrow at its top left comes back.
**👁 Preview as student** and **⬇ Export** are at the foot of each part's screen
too, so you can export without going back to the test's page.
A part opens as a preview — the passage as students will read it, the questions
as they will answer them. Hover either side and an **✏ Edit passage** or
**✏ Edit questions** button appears in its corner; **✓ Done** returns it to
reading. Each side is independent, so you can rewrite a passage with its
questions still in front of you.

The `## ` heading is the part's **name**, and it can be anything on one line —
`## Section 2 — Accommodation` reads better than `## Part 2`, especially for
listening. In the editor, **✏ Rename part** (or a double-click on a tab) edits
it on its card, and dragging a card moves that part, with its passage and its
questions, somewhere else in the test. Parts you never name stay numbered automatically, and renumber
themselves when you add, delete or move one. Two names to avoid: a blank one
(it falls back to "Part n") and `Assets`, which is how the pictures section of
a file starts — the editor refuses that one.

A test can have as many `## Part` sections as you like. In a **reading** test
each part has exactly one passage (one `### Passage:` block) and one or more
`### Questions:` blocks; in a **listening** test the passage is optional (a
hidden transcript) — see "Strands" above.

Passage text can carry **glosses** (tap-a-word definitions) — see "Glosses"
below.

A part can also start with a `figure:` line (a picture for the whole part), and
any paragraph that is nothing but `![caption](#asset-id)` becomes a picture
inside the passage — see "Figures" below.

### Question groups

Each group starts with `### Questions: <type>` where `<type>` is one of:
`tfng`, `ynng`, `mcq`, `mcq_multi`, `completion`, `form`, `note`, `matching`,
`labelling`, `summary_drag`, `table_completion`, `flow_chart`, `open`.

Group-level meta lines (all optional except where noted):

| Line | Applies to | Meaning |
|---|---|---|
| `instructions: ...` | all | Instruction text shown above the group, under the bold "Questions X–Y" line. Key words are bolded for you (see "Instructions: bold words and TFNG lists" below); write `**word**` to bold anything else. |
| `title: ...` | all (made for `flow_chart`, `table_completion`, `note`, `summary_drag`, `labelling`) | An optional **bold heading** over the group's content — above the first flow-chart box, the table, the notes, the summary, the diagram. See "Headings and line breaks" below. |
| `limit: NO MORE THAN TWO WORDS` | `completion`, `form`, `note`, `table_completion`, and any group in typed mode (see `input:` below) | Word-limit string shown to the student and **enforced** when grading. Not available on `open` — see below. |
| `reusable: true` / `false` | `matching`, `labelling` / `summary_drag` / `flow_chart` (bank mode only) | Whether a placed tile stays in the bank (`true`) or is consumed (`false`; **the default when the line is absent**). Classification and matching-features groups normally need `true`. Ignored (with a warning) if `display: dropdown` is also set. See "Reusable options" below. |
| `count: 2` | `mcq_multi` | How many answers to choose (inferred from the answer key if omitted) |
| `figure: <asset id>` | any type; **required** on `labelling` | A picture for this group, drawn above its questions (for `labelling`, the picture the answer boxes sit on). The id names an entry in the `## Assets` section; add `\| a caption` after it to print a caption. `image:` is accepted as an old spelling of the same line. See "Figures" below. |
| `chips: letters` / `text` | `matching` only | For a group drawn with **chips** (see `style:`): what the chips under "List of options" show — `letters` = A, B, C… only, with the full options in a boxed list above them (for headings, endings); `text` = the option itself (for names, places). **Leave it out** and the app decides by length (letters when any option is longer than 5 words or 40 characters). Options that are just a letter or "Paragraph B" always get letter chips. Writing `chips:` on a group with no `style:` also asks for chips rather than letter dropdowns. See "The matching layout" below. |
| `style: features` | `matching` only | Which IELTS matching task this is — `headings`, `endings`, `information`, `classification` or `features`. Decides chips or letter dropdowns. See "The matching layout" below. |
| `display: dropdown` | `matching` only | Older files: now drawn as the letter-dropdown layout. Still loads and works, but the editor no longer offers it — use `style:` instead. See below. |
| `input: type` | `summary_drag`, `labelling`, `flow_chart` | Switches the group from the default word-bank (drag tiles) to **typed** answers (text boxes, graded like `completion`). Omit the line (or write `input: bank`/`drag`) to keep the word-bank default. See "Typed answering" below. |
| `options:` block | `matching`, `labelling`, `summary_drag`, `flow_chart` — **omit when `input: type` is set** (typed mode has no word bank) | The lettered list of options (see below) |
| `summary: ...` | `summary_drag` only | The summary paragraph; mark each gap with `___` (three or more underscores). See below. |
| `step: ...` | `flow_chart` only | One step-box's text, in chain order (one `step:` line per box); mark a gap with `___`. See below. |
| `evidence: words \| words` | `summary_drag` / `flow_chart` / `table_completion` | The passage or transcript words each blank is answered from — one exact quote per blank, `\|` between them, in the same order as `answers:`. Leave a quote empty (`evidence:  \| words`) to skip a blank; trailing ones may be left off. These blanks have no `E.` line of their own, so this is their `E.` line. See "Evidence review" below. |
| `answers: A \| B \| C` | `summary_drag` / `flow_chart` / `table_completion` | Word-bank mode: one option letter per blank. Typed mode (`summary_drag`/`flow_chart` with `input: type`, or `table_completion`, which is always typed): one accepted-answer entry per blank, alternatives separated by `/`. In all cases, order is reading order and this replaces `Q.`/`A.` lines. See below. |
| `columns: A \| B \| C` | `table_completion` only | The table's header row (cells split by `\|`). See below. |
| `row: cell \| ___ \| cell` | `table_completion` only | One line per table row (cells split by `\|`). Each `___` inside a cell is a blank — any number, anywhere in the text; `\___` is a literal. See below. |

**How the student sees a group.** The answering screen follows the real
computer-delivered test. Each group opens with **Questions 1–6** in bold on its
own line (worked out from the numbering; leave it out of `instructions:` — if
your instructions already start with "Questions …" it is not added twice), then
the instructions in plain type, then the `title:` in bold. Text is Arial in
black. An empty answer box shows its **question number, centred and bold,
inside the box** — typed gaps (`completion`, `form`, `note`,
`table_completion`, and `input: type` groups) and word-bank drop zones
(`summary_drag`, `flow_chart`, `labelling`, `matching` tiles) alike. The number
is only a placeholder: it disappears as the student types, comes back if they
clear the box, and is never saved or graded. Sentence and note gaps have no
number badge at the start of the line. After Submit (and in the review screen,
results and re-listen boxes) the number moves back outside the box, where it
turns green or red. TFNG / YNNG / MCQ questions keep their number badge; a letter dropdown shows
its number inside while empty.

**Instructions: bold words and TFNG lists.** In `instructions:` the app bolds
**TRUE, FALSE, NOT GIVEN, YES, NO** and word-limit phrases (**ONE WORD ONLY**,
**NO MORE THAN TWO WORDS**, **AND/OR A NUMBER** …) when they are written in
capitals. Put `**` around anything else you want bold, e.g.
`instructions: Choose **one** letter for each answer.` A line that starts with
one of the TFNG / YNNG terms followed by its meaning (`\nYES if the statement
agrees with the claims of the writer`) is shown as a two-column list — the bold
term on the left, its meaning on the right — so write each on its own line with
`\n`. If the instructions already state the word limit, the yellow `limit:` chip
is not shown (the limit is still enforced in grading).

TFNG / YNNG / MCQ answers are a compact radio list under the stem (no boxes),
lined up with the stem text; the chosen answer is lightly shaded. Groups are
separated by a solid light-grey rule.

**Flagging.** Each item keeps its **⚑ Flag** button (on a `matching` row it is a small ⚑ icon at the end of the row). A student can also flag
from the bottom bar: the **⚑** button next to the arrows flags the question
they are on, and right-clicking a number (or pressing and holding it on a
tablet) flags that question. All three show the same flag; it is saved with
progress, and the flag controls disappear once the test is submitted.

### Question lines

Inside a group, each question is:

```
Q. <stem text>
A. <answer — format depends on type, see below>
W. <why note>        (optional but recommended)
E. <the words in the passage>   (optional — see "Evidence review" below)
```

`A.` answer formats by type:

| Type | `A.` line format | Notes |
|---|---|---|
| `tfng` | `TRUE`, `FALSE`, or `NOT GIVEN` | Case-insensitive on input, stored upper-case |
| `ynng` | `YES`, `NO`, or `NOT GIVEN` | |
| `mcq` | a single letter, e.g. `A.` → `B` — but the question also needs its own lettered options (see below) | |
| `mcq_multi` | letters separated by `\|` or `,`, e.g. `A. B \| D` | Answer letters refer to the group's shared `options:` list |
| `completion` / `form` / `note` | accepted answers separated by `\|`, e.g. `A. flightless \| non-flying` | Any one match is accepted; matching is case-insensitive and whitespace-trimmed. The three types are graded and formatted identically — see "Form vs Table completion" below for why there are three names. |
| `matching` | a single letter referring to the group's `options:` list | Works the same whether answered with chips or (older files) a dropdown — see "The matching layout" below |
| `labelling` (word-bank, default) | a single letter referring to the group's `options:` list | Also needs an `at: x, y` line — see below |
| `labelling` (`input: type`) | accepted answers separated by `\|`, like `completion` | Still needs an `at: x, y` line; no `options:` block. See "Typed answering" below. |
| `open` | **no `A.` line at all** | There's no single correct answer, so the parser raises an error if one is present. See below. |

### Headings and line breaks

**Line breaks: write `\n`.** Everything in a test file is one line per field
(a `Q.`, a `step:`, a `row:`…), so a break inside a field is written as the two
characters `\n`. It works in **every text field a student or the results screen
shows**: `instructions:`, `limit:`, `title:`, question stems, option text
(`mcq`, `options:`), `step:`, `summary:`, `columns:` and `row:` cells, notes
`H.` and `T.` lines, and the `W.` note shown in the results. (In a dropdown's
`<option>` list, where a menu cannot break, a break shows as a space; in the
Word export it is a space too.) `\\n` keeps a literal backslash-n. Text is
HTML-escaped before the break is added, so `<` and `&` are shown as typed.
In the **visual editor** you don't type `\n`: every one of those fields (and
table cells) is a multi-line box where **Enter**, **Shift+Enter**,
**Ctrl+Enter**, **Alt+Enter** or **Cmd+Enter** starts a new line, and the editor
writes the `\n` for you. (In the evidence/marking-note box, Enter also breaks
the line; finish with **Esc** or **Done**.)
Passage paragraphs are separate: they have their own paragraph and bold/underline
rules and are not affected.

```
instructions: Complete the notes.\nUse NO MORE THAN TWO WORDS.
Q. Sam's home is a ___ flat\nnear the station.
```

**Headings: `title:`.** An optional group-level line, drawn as a **bold heading
above the group's content**, and passed through the same line-break rule.
A group without it looks exactly as before. Where it goes:

| Type | The heading sits above… | Example |
|---|---|---|
| `flow_chart` | the first box (the word bank, if any, stays above it) | `title: How rain forms` |
| `table_completion` | the table | `title: Recycling schemes\nby city` |
| `note` | the first heading/line of the notes | `title: Visitor information` |
| `summary_drag` (bank or typed) | the summary paragraph | `title: The water cycle` |
| `labelling` (bank or typed) | the diagram | `title: Plan of the hive` |

```
### Questions: flow_chart
title: How rain forms
instructions: Complete the flow chart.
input: type
limit: ONE WORD ONLY
step: Heat makes water ___.
step: Vapour rises and forms ___.
answers: evaporate | clouds

### Questions: table_completion
title: Recycling schemes\nby city
limit: ONE WORD ONLY
columns: City | Scheme
row: Leeds | kerbside ___
answers: boxes

### Questions: note
title: Visitor information
limit: ONE WORD ONLY
H. Opening hours
Q. Open from 9 a.m. until ___
A. noon

### Questions: summary_drag
title: The water cycle
input: type
limit: ONE WORD ONLY
summary: Water ___ from the sea.
answers: evaporates

### Questions: labelling
title: Plan of the hive
figure: hive-diagram
input: type
limit: ONE WORD ONLY
Q. Where nectar collects
at: 62, 40
A. chamber
```

Any other group type accepts `title:` too and draws it the same way. In the
visual editor it is the **+ Title** link beside the picture button on those
five types: click it and the Title box opens (a group that already has a title
shows the box straight away).

### Reusable options (`reusable:`)

For the word-bank types (`matching`, `labelling`, `summary_drag`, `flow_chart`
in bank mode) `reusable:` decides what happens to an option when the student
places it:

- **`reusable: true`** — dragging from the bank puts a **copy** in the slot and
  leaves the original in the bank, so the same letter can fill any number of
  slots. Dragging a placed copy to another slot moves only that copy; clearing
  a slot (click it, or Delete) deletes the copy and returns nothing, because the
  bank never lost anything. Flagging, saved progress, the review screen and the
  score all work with the same letter in several slots.
- **`reusable: false`** — an option is used up once placed and comes back to the
  bank when its slot is cleared. **This is the default: if the line is absent,
  the group behaves as `false`.**

Classification groups ("write A, B or C — you may use any letter more than
once") and matching-features groups **normally need `reusable: true`**: their
answer key repeats letters and often has more items than options, which a
use-once bank can't satisfy. (A `display: dropdown` group never consumes
options, so the flag does nothing there.)

```
### Questions: matching
reusable: true
instructions: Which mammal does each statement describe? You may use any letter more than once.
options:
A. Bat
B. Whale
C. Mole
Q. Uses echolocation in the air
A. A
Q. Lives underground
A. C
Q. Uses echolocation in water
A. B
Q. Flies at night
A. A
```

**Warning.** If a group is `reusable: false` (or has no `reusable:` line) and its
key **repeats a letter**, or it has **more items than options**, the test still
loads, but the teacher gets a warning naming the file, the group and the
problem — for example *"regression-test.md, Part 1, group 9 (matching):
'reusable: false' (the default), but its answer key repeats the letter A and it
has 3 items but only 2 options…"*. It appears in the import notice, in the
**Before you send it out** list on the test's page (the teacher's view), and in
the browser console — never to students, and it never blocks loading. The fix
is nearly always to add `reusable: true`.

### Evidence review — "where should I have looked?"

After submitting, every row of the detailed results table is clickable. Clicking
one goes back into the locked test at that part and **paints the words the
question was answered from**, with a chip naming the question and a way back to
the table. It is the moment that teaches scanning: the student sees where the
answer was, not just that they missed it. A listening test reveals its
transcript for this, since the test is over.

You don't have to write anything new for it. The app looks in four places, in
order:

1. An **`E.` line** on the question — the exact words from the passage.
2. **A quotation inside the `W.` note.** This is why `W. Para 1: "followed just
   over four hundred families"` is worth writing that way: the quote is found
   and painted.
3. **A paragraph the note names** — `W. Para 3 states this…` outlines paragraph
   3 rather than a sentence. Paragraphs are counted as a reader counts them, so
   a picture in between doesn't shift the numbering.
4. Nothing: the item says "no evidence marked for this one" rather than guess.

So add an `E.` line only where the note paraphrases instead of quoting:

```
Q. The researchers proved that sibling relationships cause friendship quality.
A. NOT GIVEN
W. The authors are careful never to claim this.
E. the finding does not establish causation
```

Quotes are matched loosely — curly or straight, any spacing, any case — but the
words themselves must appear in the passage.

**In the editor**, the Evidence line under a question opens into a panel with
two boxes: **Why** (the `W.` note) and **Passage words** (the `E.` line). Select
the words in the passage on the left and press **Take from passage** to fill
the second one. A ✓ says which paragraph they were found in; a ✕ means they are
not in the passage as written, and the question is then listed under "Before
you send it out".

**Evidence with AI**, at the top of a part's questions, does this for the whole
part. It gives you a prompt holding that part's passage and its questions with
their answers; you paste the AI's reply back, and the app shows what it would
add before adding it. Notes are merged by question number, so nothing else in
the test can change. A Why or Passage words you already wrote is kept unless you
tick **Also replace the notes I already have**. The passage is already inside
the prompt, so there is nothing to add to it — and a part with no passage yet
gets a message saying so, not a prompt. If the AI skips some questions, add what
it did send: the prompt then narrows to the ones still without evidence. When a
part is finished, the window names the parts that still have none and offers
to go on to the next. Summary, table and flow-chart blanks are asked for their
words only (marked "(E. only)" in the prompt, with the blank shown in its
sentence or table row): their answers share one `answers:` line, which has
nowhere to keep a `W.` note, so a note the AI sends for one is not added.
Open-ended questions are left out, since their `W.` is your marking note.

**Summary, table and flow-chart blanks** keep their words on one group line,
`evidence:`, written after `answers:` — one quote per blank, in the same order,
`|` between them, empty for a blank that has none:

```
### Questions: table_completion
columns: name of film | time | what you will see
row: The Secrets of the Nile | 10.00 a.m. | The first ___ along the river Nile
row: ___ Ocean | 11.45 a.m. | Life at the bottom of the sea
answers: journey | wild
evidence: the first journey along the Nile | Wild Ocean
```

A quote must not contain `|`. More quotes than blanks is an error naming the
line; words that are not in the passage are listed under "Before you send it
out", as an `E.` line's are.

#### The review screen

After submitting, colour shows how each question went: the question number and
the answer box are a soft **green** when right and a soft **red** when wrong or
skipped. There are no ✓ or ✗ marks and no instructions on the screen. Nothing
is added to a right answer. Under a wrong one there is a single row: the right
answer and one way to the evidence:

- **▶ Play** (listening, when the transcript is timed — see "Timed transcripts")
  plays the sentence the evidence is in (or the sentences, when the quote runs
  across more than one), starting one sentence earlier so the lead-in is heard
  too, stops at its end, and marks the words in the transcript. **▶ Listen** in
  re-listening starts one sentence early in the same way. A sentence tapped in
  the transcript plays on its own.
- **📍 Show in text** (reading) scrolls the passage to the evidence and
  paints it.

In a listening test the screen is split 40/60: the transcript on the left (no
divider to drag), the questions on the right, and the player docked under the
transcript. The transcript is made of **sentences you can tap**: a tap plays exactly that sentence. A sentence is underlined when
the pointer is over it (on a tablet, a faint dotted line is always there).
Whatever is playing — a sentence, a question's Play, or the whole recording
from the player — the sentence being spoken has a pale green background and
the transcript keeps it in view. The number strip at the bottom shows every
part at once, each part's name above its numbers, so every red number is in
sight.
In the answer key, **Go to question** takes the student back to that question
with its place marked in the transcript; **Results** in the bottom bar goes
back. A teacher opening a returned attempt sees the same screen, plus each
second try.

#### Re-listen before reveal

A listening test, unless it says `review: reveal`, makes a student listen
again before seeing what they missed. After submitting, each question they got
wrong (or skipped) keeps its own answer box open, in red, with **▶ Listen**,
**Check** and **Show location** under it. A letter answer is chosen again from
a list in the same place. A wrong Check turns the box red again and leaves it
open — the student can keep trying. A right Check turns the question green and
moves on to the next red one. Its **Show location** is still there: it
appears when the pointer is over the question (on a tablet it is always there,
faintly).

While a part still has open questions, the whole transcript is on the left but
**blurred**: it can't be read, selected or tapped. **Show location** brings
that question's sentence (or sentences) out of the blur, with a pale green
background, plus one sentence either side for context, and scrolls to it — the location shows the answer. The box stays
open, so the student can still type the answer in. At the top of the
transcript, where the track title used to be, a toggle switches between
**Show full script** and **Blur script**: a student can open the script, then
blur it again before the next question. The blur fades in and out. Playing a
sentence that is still blurred lights nothing. Blurred, only the locations they asked
for one by one stay clear. Opening the full script counts as seeing every
answer in the part. Once a part has no open questions the script opens by
itself, unless the student chose to keep it blurred. (A question with no transcript to
point at — a part without one, or no evidence for it — has **Show answer**
instead, which shows the answer word.)

The first retry is kept separately as the second try (and the latest one too):
**the first score is the score**, and the results never change. A question is
finished when a retry is right or its location (or answer) has been shown; when
every question in a part is finished, its transcript opens fully. The numbers
along the bottom are green for right and red for wrong or skipped; a number
turns green once a retry is right (the score still counts the first try). The
Flag buttons are gone once the test is over. In the answer key a waiting
question shows only what the student wrote, in red, with **Listen again** to go
back to it. A teacher opening a returned attempt sees everything,
including each second try.

### `CHECK:` and `UNCONVERTED:` — flags left by the AI wizard

The **🤖 Generate with AI** wizard (see the start screen) can write a `W.` note
that begins with one of these two words when it isn't sure of itself:

- **`CHECK:`** — you didn't give it an answer key, so it worked the answer out
  from the passage itself.
- **`UNCONVERTED:`** — you gave it your own question, but it fit none of the
  question types, so it became an ungraded `open` question instead.

These aren't a format requirement — you'll never need to write them by hand —
but if a test has any, its page lists them under "Before you send it out", one
line a question, so a guessed answer doesn't quietly ship to a class. Click a
line to go to that question. For a `CHECK:` answer, read it against the
passage and press **Checked ✓** (on the line, or on the amber strip inside the
question): the word is removed and the rest of the note stays, because that is
what students see in the evidence window. An `UNCONVERTED:` question has no
such button — rewrite it as the right type, then delete the word from its note.

Every other line in that list works the same way: one that names a place
("Part 2 · Q31 (Matching): missing answer") is a link to it, and so are the
lines in the red panel that stops a Preview or an Export. A part's card counts
what its questions still need, and a closed group shows a **⚠** chip that opens
it at the first problem.

### The `open` type — free-text, not IELTS-specific

Use `open` for anything that can't be graded by exact match: opinion
questions, "explain in your own words", short-answer prompts, discussion
questions — in any subject, not just IELTS reading.

```
### Questions: open
instructions: Answer the questions below in your own words.

Q. Who uses social media more — Emma or Jack?
W. Emma: posts daily, shops online. Jack: checks weekly, reads only.

Q. Which person uses social media in a healthier way? Why?
W. Open — accept any answer with a reason from the passage.
```

- `Q.` is the question stem — the only required line.
- **No `A.` line.** The validator raises a clear error naming the line
  number if one is present, because `open` questions have no single correct
  answer to check against.
- `W.` is optional and becomes a **marking note for you**, not evidence
  shown to the student during the test — a reminder of what a good answer
  should cover, so you can grade quickly later.

The student gets a growing multi-line text box (about 3 rows, expanding as
they type) — no word limit, no live validation. Their response is always
recorded, but:

- It's **excluded from the raw score and from the scoring denominator.** A
  test with 24 items of which 5 are `open` reads "x / 19", not "x / 24".
- It's **excluded from band-score conversion entirely.**
- It still gets a number and appears in sequence in the navigation bar and
  question list, like any other item — but with a dashed outline, and a
  small purple dot (instead of the usual blue fill) once it's been answered,
  so it's visually distinct from graded questions at a glance.

On the results screen, `open` questions don't appear in the main scored
table at all — they get their own section headed **"Written answers (not
scored)"**, listing the question, the student's response, and your marking
note. This section is included in the PDF and Word report, and — because a student's
typed responses are ordinary saved answers like any other question type —
it's automatically included in the baked-in data of their downloaded
completed file, so you see exactly what they wrote when you open it.

Because a whole test can be a mix of group types, you can drop one or more
`open` groups into an otherwise auto-graded IELTS-style test (e.g. a
reflection question at the end of a part), or author an entire test made
only of `open` groups for a completely different kind of exercise — a
discussion worksheet, a reading-response journal, etc. In that case the
score/band/percentage cards show "—" (nothing to grade) and the results
screen is just the "Written answers" section.

### The matching layout

A `matching` group is drawn one of two ways, as on the real test.

**Chips** (matching headings, sentence endings, and features whose options are
short names): one compact row per question — an **answer box** with the
question number inside, the item text, and a small ⚑ flag icon — then a bold
**List of options** heading with the options as **chips** underneath. Students
drag a chip into a box, or click a chip and then a box; clicking a filled box
clears it. The chosen option shows inside its box. Long options (such as
headings) are listed in a box above letter-only chips; short ones go on the
chips themselves (`chips: letters` / `chips: text` overrides this).

**Letter dropdowns** (matching information, classification, and features
whose options are statements), like the paper: the options in a bordered box
headed by the group's `title:` (e.g. `title: List of statements`) with a bold
letter and wrapped lines indented, then one row per question — a narrow
**dropdown of letters only** (A, B, C…), the item text, and ⚑. Empty, the
dropdown shows the question number, centred and bold (it is not an answer).
Any letter may be chosen any number of times, so `reusable` plays no part and
is never warned about. Options that only repeat their letter ("Paragraph A",
"Building A", "Room C") get no box.

**Map grid** (map and plan labelling, as the real test draws it): when a
matching group has a `figure:` and every option only repeats its letter
("Building A", or the letter alone, because the letters are on the picture),
with 2–12 options, the picture goes on the left and a grid on the right: a
column per letter, a row per place, and one radio button to tick in each row
(a second click on the ticked one clears it). This wins over `style:` and
`display: dropdown`; a `chips:` line keeps the chips instead. Answers and
grading are the same single letter as every other matching layout, and any
letter may be used more than once.

```
### Questions: matching
figure: mine-map | Melby Coal Mine
instructions: Label the map below.\nWrite the correct letter, **A–I**, next to Questions 15–20.
options:
A. Building A
B. Building B
…

Q. Exhibition
A. C
```

The chips layout puts **List of options** beside the rows when the screen is
wide enough, and under them on a narrow one. Grids and side-by-side groups use
the full width of a listening test instead of the usual reading column.

Which one a group gets is set by an optional `style:` line under the type line:

| `style:` | Layout |
|---|---|
| `headings`, `endings` | chips |
| `information`, `classification` | letter dropdowns |
| `features` | letter dropdowns for statements, chips for short names |
| (left out) | decided by the options: statements (more than 5 words or 40 characters) get letter dropdowns; names, places and "Paragraph A" options get chips — unless a `chips:` line asks for chips |

```
### Questions: matching
style: features
title: List of statements
instructions: Look at the following people and the list of statements below.\nMatch each statement with the correct person, A–H.
options:
A. Boys gain lower marks on NCEA if they attend an all-boys' school.
B. Boys are disadvantaged by girls tending to take over at school.
…

Q. Celia Lashlie
A. C
Q. Steve Benson
A. F
```

Students can highlight the item text and the boxed option list (not the chips,
which move, nor the dropdowns); highlights are saved with their progress.
After Submit the number goes back outside the box or dropdown and the row turns
green or red, with the usual evidence button for a wrong answer.

### `display: dropdown` (older files)

Older files may say `display: dropdown`. They keep working and now get the
letter-dropdown layout above automatically (letters only, any letter any number
of times). The editor no longer offers it; an existing dropdown group shows a
"Show as a dropdown (older layout)" switch you can untick. New tests should use
`style:` instead.

For `mcq` questions, list the four options as their own lines directly under
`Q.`, before `A.`:

```
Q. What is the main cause of the decline?
A) Habitat loss
B) Introduced predators
C) Disease
D) Climate change
A. B
W. Para 2.
```

`labelling` means one thing only: **answer boxes sitting on a picture.** Every
`labelling` group needs a `figure:` line, and every question in it needs an
`at:` coordinate line (percentages, 0–100, from the top-left of the picture)
saying where its box goes:

```
### Questions: labelling
figure: hive-diagram
options:
A. Honey storage cells
B. Brood area
C. Base of the comb

Q. Chamber where nectar collects
at: 62, 40
A. C
W. Diagram, right-hand chamber.
```

Use `labelling` (with typed answers via `input: type`) for **flow-chart, chart,
map, and diagram completion**: insert the picture and place a numbered blank
over each gap the student must fill.

If the picture already prints its own questions and numbered blanks — a scanned
IELTS diagram, say — don't use `labelling`. Put the picture on an ordinary
`completion` (typed) or `matching` (word-bank) group with a `figure:` line, and
the picture is drawn above the answers. That is what the retired `display: list`
option used to do, and old tests are converted to exactly this on load; see
"Old tests: `display: list`" below.

### Figures — pictures in a test

A picture can go in three places, and the same picture can go in all three
without being stored more than once:

| Where | How to write it | What the student sees |
|---|---|---|
| **A whole part** | a `figure:` line under `## Part 1` | Above the passage (reading) or in a pinned panel at the top of the part (listening) |
| **Inside the passage** | a paragraph that is only `![caption](#asset-id)` | Between the paragraphs, exactly where you put the line |
| **One question group** | a `figure:` line inside `### Questions: <type>` | Between the instructions and the questions. On `labelling`, this is the picture the answer boxes sit on. |

```
## Part 1
figure: ferry-plan | Figure 1: the terminal, from above
### Passage: Getting to the island

First paragraph...

![Figure 2: the timetable board](#timetable)

Second paragraph...

### Questions: completion
figure: timetable
limit: ONE WORD

Q. Departures are listed under ______.
A. destination
```

Both the part line and the group line take `asset-id | caption`; the caption is
optional. In the passage the caption is the `![...]` text. Any student can click
a picture (or press Enter on it) to see it full-screen.

**Listening parts** show the part figure in a panel pinned to the top of the
questions, since there is no passage beside it. The panel can be collapsed and
zoomed, and it remembers that per part for the rest of the attempt, so a student
working through a long map-labelling section doesn't have to keep scrolling back.

### The `## Assets` section

The pictures themselves live in an `## Assets` section at the **end** of the
file, so the (very long) base64 never buries the test you are trying to read.
Everything above refers to them by id:

```
## Assets

### Asset: ferry-plan
alt: A plan of the ferry terminal, with the café on the left
width: 1200
height: 800
src: data:image/jpeg;base64,/9j/4AAQSkZJRgABAQ...
```

| Line | Meaning |
|---|---|
| `### Asset: <id>` | The id other lines point at. Letters, digits, `.`, `_`, `-`, starting with a letter or digit; unique within the test. |
| `alt:` | Optional. What the picture shows, for screen readers and for when it fails to load. The editor doesn't ask for it — the caption does that job — but a file that has one keeps it. |
| `src:` | A `data:` URI (embedded — recommended) or a plain URL. |
| `width:` / `height:` | Optional, in pixels. The app writes them; it only uses them to reserve space. |

**Why ids rather than the picture itself.** A test is one self-contained file,
so a picture used by three groups used to be stored three times. Now it is
stored once and referred to three times — in the Markdown, in the JSON, in an
exported student file, and in a returned attempt. One real test in the library
went from 323 KB to 165 KB simply by being loaded and saved again.

`src:` can be:

- **A `data:` URI (embedded — recommended).** The picture ships *inside* the
  single exported HTML: students open it offline with nothing else to download.
- **A plain URL** (`https://example.com/chart.png`). Convenient while drafting,
  but the student's browser fetches it live, so it needs internet and the link
  must stay reachable. Swap it for an embedded file before sending the test out.

### Recordings — audio inside a listening test

A listening part can carry its own recording. Students get a player pinned
above that part's questions: play/pause, a seek bar, the time, and −5 s / +5 s.
It never starts by itself.

```
## Part 1
audio: audio-1
### Passage: (transcript, hidden from students)
…

## Assets

### Asset: audio-1
src: data:audio/mpeg;base64,SUQzBAAAAA…
```

| Line | Meaning |
|---|---|
| `audio: <asset id>` | Directly under `## Part` (before `### Passage` / `### Questions`). Names the asset this part plays. One recording per part. |
| `### Asset: <id>` + `src: data:audio/…` | The recording itself, in the same `## Assets` section as the pictures and with the same id rules. |

You don't write these by hand — a recording is far too long to paste. Use the tool:

```
python tools/add_audio.py library/tests/my-test.md 1 "Track 13.wav"
```

It shrinks the recording to a mono MP3 (64 kbps — about 0.5 MB a minute), puts
it in `## Assets` and adds the `audio:` line to part 1. Run it again to replace
a recording. It needs ffmpeg (`pip install imageio-ffmpeg` is the easy way);
`--keep` embeds a small MP3 exactly as it is, with no ffmpeg.

Good to know:

- Recordings stay out of **📷 View pictures** and the picture pickers; the editor
  names a part's recording beside its transcript toggle.
- Like pictures, a recording is left out of an **answer code** (it would make the
  code enormous) and travels inside a standalone file.
- `plays:` (top of the file) limits how often it may be heard — see the table of
  top-level fields.
- A part that names a recording which isn't in the file loads with a warning, and
  the student sees a line saying the recording is missing.
- A big recording makes a big test file, so the editor's autosaved draft may not
  fit in the browser's storage. Save the test as a file as usual.

### Timed transcripts — where each sentence is in the recording

A listening transcript can say when each sentence is spoken. A sentence then
starts with a time range, one sentence per line:

```
### Passage: CD2 Track 13
[0:12.2–0:16.3] Good morning, everyone, and welcome to the museum.
[0:16.4–0:24.2] Um ... there are a few points that you need to remember, so, before you go in, I'll just run through them.

[0:26.8–0:39.3] So, first of all, you've all paid and you all have a ticket ...
```

- Times are `minutes:seconds.tenths`, start then end, joined by a dash.
- A blank line still separates paragraphs. Lines without a time stay legal, so
  older tests and half-timed transcripts load as before.
- A `?` before the `]` (`[0:24.2–0:26.8?]`) marks a sentence the aligner was
  unsure of.
- Students never see a time stamp: it is a marker, like a gloss tag, and is
  dropped wherever the transcript is shown or searched.

You don't type the times. The tool listens to the recording and writes them:

```
python tools/align.py library/tests/my-test.md --part 1 --audio "Track 13.wav"
```

It keeps the transcript's wording exactly and takes only the timing from the
audio, skips a spoken introduction that isn't in the transcript ("Track
thirteen ..."), and prints a match score per sentence. `--dry-run` shows the
result without changing the file; `--labels file.txt` uses an Audacity label
export instead of listening. It needs `pip install faster-whisper` (the speech
model downloads itself on first use) and ffmpeg (`pip install imageio-ffmpeg`).

**⏱ Sync check.** In the editor, a listening part that has a recording and a
timed transcript shows **⏱ Sync check** beside the recording's name. It lists
every sentence: ▶ plays exactly that one, and − / + move its start or end by
0.1 s and replay the edge you moved. Amber rows are the ones to listen to — the
aligner was unsure, or the times overlap a neighbour or run past the end of the
recording. Changes go straight into the transcript.

### Adding pictures in the editor

You will rarely type any of the above by hand. In the visual editor:

- A part and every question group have a **📷 Add picture** button. Clicking it
  opens a small window: paste (Ctrl+V), drag a file in, choose a file, or reuse
  a picture the test already has, and write the caption. Once a picture is set,
  a slim chip beside the button shows which one it is — click either to change
  or remove it. Nothing else takes up room while a part has no picture.
- **Inside the passage**, paste or drag a picture straight into the text: it
  lands as its own paragraph where the caret is. Click the chip to take it out
  again (the picture stays in the test).
- Every picture is **shrunk to 1600px on its longest side and re-encoded as
  JPEG** on the way in (the original is kept if it was already smaller), then
  **hashed**: paste the same picture twice and the second paste just points at
  the first one. The window says what it added, and warns above 500 KB.
- **📷 View pictures** (in the top bar) opens a window listing every picture in the test with
  its thumbnail, id, size, and what uses it. From there you can rename the id
  (every reference follows), replace the file, jump to a use, or delete one that
  nothing points at.
- A `labelling` group's button says **📷 Add the diagram — needed**, because
  that type has nowhere to put its answer boxes without one.

The editor never asks you to describe a picture for screen readers. The
**caption** is what a screen reader reads out, so write one where it matters. A
description already in a test file (`alt:`) is kept, saved back, and used ahead
of the caption — it just isn't one more box to fill in.

### Old tests: `display: list`

`display: list` on a `labelling` group (answer boxes in a numbered list *below*
the picture) has been retired — it did the same job as an ordinary completion
or matching group with a picture on it, with its own separate code path.

Old tests keep working: when one loads, each `display: list` group is converted
in place and the app tells you what it did.

| Was | Becomes |
|---|---|
| `display: list` + `input: type` | a `completion` group with the picture above it |
| `display: list` (word bank) | a `matching` group with the picture above it |

Question numbering, answer keys, and grading are untouched. Two details worth a
look afterwards: `at:` coordinates are dropped (nothing sits on the picture any
more), and any question whose `Q.` stem was blank — allowed in the old list
mode, because the picture printed the question — gets a `Gap 1`, `Gap 2`
placeholder you will probably want to rewrite. Save the test to keep the
conversion; the warning appears on every load until you do.

Old `labelling` groups that put their boxes *on* the picture are not touched,
and `image:` still parses everywhere `figure:` does.

### The shared `options:` block (matching / labelling)

Placed once per group, right after the meta lines:

```
### Questions: matching
reusable: false
instructions: Match each researcher with the correct finding.
options:
A. Finding one
B. Finding two
C. Finding three

Q. Kramer
A. B
W. Para 3.
```

A blank line ends the `options:` block.

**Option letters are read forgivingly.** Write them as `A.` here and as `A)`
under a `Q.` in an `mcq`, which is what the editor writes back. But either
spelling is accepted in either place, and a lowercase letter (`e.`, `e)`) is
read as `E` — an AI listing options often slips mid-list. In an `mcq`, a dotted
line is only taken as an option while the options are still being listed: it
must be the next letter, and come before the `A.` answer line, so `A.`, `W.`
and `E.` keep their meanings.

### Typed answering (`input: type`)

`summary_drag`, `labelling`, and `flow_chart` all default to a **word-bank**
answer model: a bank of lettered tiles the student drags (or click-to-places)
into drop zones, with a group-level `options:` list as the bank's contents.

Add `input: type` as a group-level meta line (right after `instructions:`, or
anywhere before `answers:`) to switch the group to **typed** answers instead —
a text box at each blank, graded like `completion` (case-insensitive,
whitespace-trimmed, accepts any one of a `|`-separated alternatives list, and
respects the group's `limit:`). In typed mode:

- **Omit the `options:` block** — there's no bank, so it's not read.
- Each blank's answer becomes an accepted-answers list instead of a letter:
  in an `answers:` line, alternatives within one blank are separated by `/`
  (blanks themselves still separated by `|`); on a `labelling` question's own
  `A.` line, alternatives are separated by `|` (matching the `completion`
  format, since each label is a single Q./A. pair, not a shared `answers:` line).
- `reusable:` no longer applies (there's no bank to consume from).

```
### Questions: summary_drag
input: type
limit: NO MORE THAN TWO WORDS
summary: The kākāpō is a heavy, ___ parrot from New Zealand. When threatened it ___.
answers: flightless / can't fly | freezes / stays still
```

```
### Questions: labelling
input: type
figure: hive-diagram

Q. Chamber where nectar collects
at: 62, 40
A. nucleus | cell nucleus
```

Switching the toggle in the visual editor's "How students answer" control
resets that group's answer keys (the shape changes from letter to accepted-
list or back), since the old values can't mean anything under the new mode.

### Questions: summary_drag

A summary paragraph with gaps the student fills by dragging lettered phrases
from a bank into each blank. Same answer model as `matching` (one option
letter per blank), but there are **no `Q.`/`A.` lines** — instead use a
`summary:` line (mark each gap with `___`, three or more underscores) and an
`answers:` line (one letter per gap, in order).

```
### Questions: summary_drag
reusable: false
instructions: Complete the summary. Drag the correct phrase into each gap.
options:
A. flightless
B. freezes
C. mammals
D. predator-free
E. hunts
F. crowded

summary: The kākāpō is a heavy, ___ parrot from New Zealand. When threatened it ___. Introduced ___ nearly wiped it out, so every bird was moved to ___ islands.
answers: A | B | C | D
```

Notes:

- The number of `___` gaps must equal the number of letters in `answers:`
  (the validator checks this).
- Put **more options than gaps** to add distractors (here E and F are unused).
- With `reusable: false` (default) each phrase can fill only one gap; set
  `reusable: true` to let a phrase be used in more than one gap.
- The summary is one logical line. In the visual editor it can span several
  lines; on export to Markdown it is flattened to a single `summary:` line.
- In the visual editor, the number of answer selectors follows the number of
  `___` gaps you type automatically — you don't manage numbering by hand.
  **+ blank** under the box puts a gap where the cursor is; a gap added that
  way gets its own empty answer in the right place, and the answers you have
  already set stay with their gaps. (A gap typed by hand ahead of the others
  takes the last answer slot, so check the answers after it.)

### Questions: table_completion

A grid where cells hold text with fill-in blanks the student **types** into
(graded like `completion`, with an optional word `limit:`). There are **no
`Q.`/`A.` lines** — instead give a `columns:` header line, one `row:` line per
row (cells split by `|`), and an `answers:` line with one accepted answer per
blank in **reading order** (left-to-right within a row, then top-to-bottom
across rows). Use `/` for alternative accepted answers within a blank.

**Blanks may appear anywhere inside a cell**, written as `___` (three or more
underscores). A cell may contain any number of blanks mixed freely with text —
mid-sentence, several in one cell, or none at all — which is how real Cambridge
tables embed numbered gaps in prose. A cell that is exactly `___` (the whole
cell) is one blank, exactly as before.

```
### Questions: table_completion
limit: NO MORE THAN ONE WORD
instructions: Complete the table below.
columns: City | Positive aspects | Negative aspects | % of help received
row: Rio de Janeiro | friendly inhabitants; more ___ lifestyle | People don't have so much ___ . Has reputation for ___ . | 93%
row: Amsterdam and New York | richer | People have little ___ . People don't pay attention to ___ . | Amsterdam: 53%; New York: 44%
answers: relaxed | money | crime | time | strangers
```

Here the first row's *Positive aspects* cell has one inline blank and its
*Negative aspects* cell has two; the second row's *Negative aspects* cell has
two; the other cells have none. That is **five** blanks, numbered in reading
order, mapped to the five `answers:` entries in that same order. A whole-cell
`___` (as in `row: London | ___`) still works and counts as one blank.

Notes:

- The number of `___` blanks (across all cells, inline included) must equal the
  number of entries in `answers:` (the validator checks this and names the
  group), and every `row:` must have the same number of cells as `columns:`.
- Alternatives for one blank use `/`, e.g. `answers: 1650 | London / the City`.
- **Literal underscores:** to keep a run of underscores as text instead of a
  blank, escape it with a backslash — `\___` renders as a literal `___` and is
  not counted or graded.
- **Several lines in one cell:** a `row:` is one line of the file, so write `\n`
  where a cell's text should break — `row: reduced | • use ___ \n • bring a ___`
  is one cell with two lines (the same `\n` rule as every other text field, see
  "Headings and line breaks"; `\\n` keeps a literal backslash-n, and column
  headings break too). In the visual editor just press **Enter** — or
  Ctrl+Enter, Ctrl+Shift+Enter or Alt+Enter — inside the cell; the editor writes
  the `\n` for you.
- In the visual editor you build the grid directly: **+ Column** and **+ Row**
  sit above the table beside its size ("3 columns × 2 rows · 5 blanks"), and
  each column and row has its own bin. **Type `___` into a cell**, or click
  **+ blank** under it, wherever a blank should go — the accepted answer boxes
  below follow, each labelled with its question number and its place in the
  table ("Q26 · row 1, Frequency"). Numbering is handled for you. **+ blank**
  keeps the answers you have already set with their gaps, as in a summary.

### Questions: flow_chart

A vertical chain of step-boxes joined by `↓` arrows — for describing a process
or sequence. Some steps contain a `___` blank the student fills by **dragging
from a word bank** (default) or, with `input: type`, by **typing**. There are
**no `Q.`/`A.` lines** — instead give one `step:` line per box (in chain
order; `___` marks a blank) and an `answers:` line, one entry per blank in
reading order (top step to bottom, left-to-right within a step).

```
### Questions: flow_chart
instructions: Complete the flow chart below.
options:
A. nitrogen
B. bacteria
C. ammonia

step: Plants absorb ___ from the soil.
step: It is converted into ___ by bacteria in the roots.
answers: A | C
```

Typed instead of word-bank — omit `options:`, add `input: type`:

```
### Questions: flow_chart
input: type
limit: NO MORE THAN TWO WORDS
step: Plants absorb ___ from the soil.
step: It is converted into ___ by bacteria in the roots.
answers: nitrogen | ammonia
```

Notes:

- The number of `___` blanks across all `step:` lines must equal the number
  of entries in `answers:` (the validator checks this).
- Word-bank mode: `answers:` holds one option letter per blank; `reusable:`
  applies the same as `summary_drag` (default `false` — each phrase fills one
  blank only).
- Typed mode: `answers:` holds one accepted-answer entry per blank,
  alternatives within a blank separated by `/`; `reusable:` doesn't apply.
- In the visual editor, steps have their own add/remove/reorder controls and a
  **+ blank** under each step, and the answer editors below follow the blank
  count automatically.

### Form vs Table completion — which to use

Both types produce **typed, word-limit-graded blanks** (one point per blank,
case-insensitive, alternatives allowed). They differ only in **layout**, so
pick by how you want the fields to sit on the page:

| You want… | Use | How it looks |
|---|---|---|
| A field **label with its blank below it**, one numbered item per field (the standard IELTS form look) | `form` | `[n]  Surname:` on one line, the answer box on the next line under it |
| Label and blank **side-by-side on the same row**, in a grid with column headers | `table_completion` | a real grid — a label cell and a blank cell in the same row |

Important: `form` is the **same engine as `completion`** — there is no special
two-column form widget. The field label is simply each question's stem, and the
answer box always renders on its own line *below* the stem. The `___` you put in
a `form` stem (e.g. `Surname: ___`) is cosmetic; the graded box is the one under
it. So if you need the label and the blank on the *same* line, that's
`table_completion`, not `form`.

`form`, `note` and `completion` are identical in grading and layout — they exist
as separate names only so the right one shows up in the editor's type dropdown
and reads correctly to the student. Choose whichever label fits the task.

**Headings inside a form.** There's no separate heading line between questions.
To group fields under headings, either put the heading in the group's
`instructions:` line, or start a **new group** (still `form`) per section — e.g.
one `form` group for "Personal details" and another for "Booking details". Both
groups keep numbering continuous across the test automatically.

```
### Questions: form
limit: NO MORE THAN ONE WORD OR A NUMBER
instructions: Complete the form below.

Q. Surname: ___
A. Fletcher

Q. Date of birth: ___
A. 12 May 1990 | 12/05/1990
```

### Structured notes (`note` with headings and context lines)

A plain `note` group is just sentence completion under a different label — a
flat list of numbered blanks. But the classic IELTS **note-completion** task
(common in Listening) is a *structured* note: sub-headings, some detail lines
that carry a numbered gap, and other detail lines that are just context with
**no gap at all**. A `note` group supports this with two extra line prefixes,
usable **only inside a `note` group** and mirroring the `Q./A./W.` convention:

| Line | Renders as | Numbered? | Graded? |
|---|---|---|---|
| `H. <text>` | a **bold, flush-left heading** | no | no |
| `T. <text>` | an **indented context line** (a round "•" bullet, no answer box) | no | no |
| `Q./A./W.` | a bulleted line with the answer box at the `___` (the number inside the box) | yes | yes |

`T.` and `Q.` lines share the same bullet and indent, so the notes read as one
bulleted list; a line that starts with its gap (`Q. ___ that were found…`) shows
the bullet, then the box. `H.` headings and the `title:` stay bold and
flush-left with no bullet.

Lines render **in source order**, so you interleave them exactly as they should
appear. Only `Q.` lines consume a number; `H.`/`T.` lines never do.

```
### Questions: note
limit: NO MORE THAN TWO WORDS AND/OR A NUMBER
instructions: Complete the notes below.

H. Dining table:
Q. ___ shape
A. round
T. medium size
Q. ___ old
A. very
T. price: £25.00

H. Dining chairs:
Q. set of ___ chairs
A. four
Q. seats covered in ___ material
A. leather
T. price: £20.00

H. Desk:
T. length: 1 metre 20
Q. 3 drawers. Top drawer has a ___.
A. lock
Q. price: £ ___
A. 15
```

Notes:

- A `note` group with **no `H.`/`T.` lines** behaves exactly as before — a flat
  numbered list, identical to `completion`. The structure is opt-in.
- The numbered blanks are graded like any completion blank (case-insensitive,
  `limit:`-enforced, `|`-separated alternatives on the `A.` line). `T.` and `H.`
  lines are display-only — never scored, never given a number.
- Internally this becomes a group-level `layout` array (heading / text / blank
  tokens); the number of blank tokens must equal the number of questions (the
  validator checks this, and it round-trips back to `H./T./Q.` on export).
- This is the notes *layout* only — there is no audio player yet, so a "listening"
  test still needs its transcript/context in the `### Passage:` block for now.

### Glosses (tap a word to see its meaning)

A **gloss** lets a student tap a word in the passage and see a small box with an
English definition, an example sentence, and (behind a **Vietnamese** button) a
Vietnamese translation. Glossed words have a dotted underline.

**English, Vietnamese, or both.** Each gloss has whichever you give it, and
the box shows just that:

| The gloss has | What students see when they tap the word |
|---|---|
| **Both** | The English definition (and example) first, with a **Vietnamese** button underneath. |
| **English only** | The English definition (and example). No button. |
| **Vietnamese only** | The Vietnamese translation (and the example, if you wrote one). No button. For a class too young to read the English side, leave the English — and usually the example — blank. |

**Glosses show wherever you write them** — in the editor, in **Preview as
student**, and in a test started from the start screen. There is no switch per
part. The one place to turn them off is the export window: **📘 Class work /
homework** keeps them, **📝 Test** turns them off, and the **Glosses** switch
there lets you choose either way. That changes the downloaded file only — the
test in the editor keeps its glosses.

**Answer words** have a switch of their own:

| Switch | Where | When to use it |
|---|---|---|
| **🔑 Show answer words** | On the test screen, in the grey bar above the passage. It only appears **after the test is submitted** (on the results screen, press **Review answers in the passage**). | **Answer checking.** When you go through the answers together, turn it on to show the words the questions are built on. You can use it on your projected screen, and students can use it on their own devices after they submit. It works whether the file's glosses are on or off. |

Students can never see "Show answer words" during the test. (In a test with
`results: hidden`, students never return to the passage after submitting, so
they don't get this switch — you still do, when you open their work.)

**Adding and changing glosses in the editor (the easy way).** You never need
to type any special codes:

- **Add one:** select (highlight) a word or phrase in the passage. A small
  **📖 Add gloss** button pops up over your selection — click it (or
  right-click the selection and choose **📖 Add gloss**). Selecting with the
  keyboard (Shift and the arrow keys) pops the same button. Fill in the English
  definition, the Vietnamese, or both (the
  example is optional), tick **🔑 Answer word** if a question tests that word,
  and click **Save**. **Cancel** leaves the word as it was. If you select only
  part of a word, the whole word is taken.
- **A phrase with a gap** (a collocation with its object in the middle, such as
  *take* ~~the weather~~ *into account*): select the whole stretch, "take the
  weather into account", and choose Add gloss. The form shows each word as a
  button — click **the** and **weather** to leave them out. The gloss becomes
  "take … into account": students see both parts underlined, and tapping
  either part opens the same box. (A word that sits in the gap can't have a
  gloss of its own.)
- **Bold or underline a glossed word** (key or not): click the word and press
  **Ctrl/Cmd+B** or **Ctrl/Cmd+U** (or use the **B** / **U** buttons under
  "Format the word"); it changes at once. You can also select text that includes
  glossed words and press the same keys. A phrase with a gap formats every part. In a file the word may carry the same limited HTML a
  passage allows: `{{<b>declined</b>|giảm|became lower|key}}`. (Bold you put
  *around* a glossed word with the toolbar also works. Formatting *inside* a
  gloss used to be dropped whenever the passage was saved.)
- **Right-click a glossed word** for **Edit gloss** / **Remove gloss**.
- **Change or remove one:** click the underlined word. The same box opens, with
  a **Remove gloss** button (the word itself always stays in the passage).
- **See them all:** click **📖 View glosses** in the top bar. A window opens
  in the middle of the screen listing every gloss in the part, with **Edit**,
  **Go to** (jumps to the word and flashes it) and **✕** (remove). Close it
  with **✕** or Esc, by clicking outside it, or by clicking
  **📖 View glosses** again. **Edit**, **Go to** and **Find in passage**
  close it for you, since each of them hands you back to the passage; **✕**
  does not, so you can tidy several glosses in one go.
  - Words marked in **red** are unfinished (a definition or the Vietnamese is
    missing). Students see them as plain text until you finish them. You also
    get a reminder when you press Preview as student or Export.
  - 💡 **"answer word?"** means the word appears in a question's evidence note
    (`W.`) — a hint that it may be an answer word. You decide.
- **From a word list:** in the 📖 View glosses window, paste your words (one per line,
  or separated by commas) and click **Find in passage**. Each word is found (the
  first time it appears) and marked in red; then click each one to fill it in.
  You're told which words were already glossed and which weren't found. For a
  phrase with a gap, type three dots: `take ... into account`.

In the editor a gloss behaves as one piece: you can't accidentally delete half
of it. To change the word itself, remove the gloss, edit the text, and add the
gloss again.

**Glosses from 🤖 Generate with AI.** The wizard asks whether you have a list
of words to gloss. With a list, the AI glosses exactly those words. Without one,
it asks whether the AI should choose the words itself: pick your students'
level (A1, A2, B1 or B2) and the AI glosses at most 10 words above that level in
each passage, favouring the ones needed to follow the passage, and marks the
words the questions test as `key`. Answer No and the test comes back with no
glosses, for you to add in 📖 View glosses. Either way, check the AI's glosses
in 📖 View glosses before you give the test out.

**How a gloss is written in a file** (for Markdown files, JSON, or the AI
authoring tool — the editor writes this for you). It goes inside the passage
text, in double curly brackets, with the parts separated by `|`:

```
{{word in the passage|Vietnamese translation|English definition|ex: example sentence|key}}
```

- The word, exactly as it appears in the passage, is **required**. So is at
  least one of the next two — the Vietnamese translation and a simple English
  definition. Leave the other one empty but keep its `|`, so each stays in
  its place: `{{declined|giảm|}}` is Vietnamese only, `{{declined||became
  lower}}` is English only.
- `ex:` is **optional**: an example sentence.
- `key` is **optional**: see below.
- The word can be a phrase of several words — it is glossed as one unit.
- To use a `|` inside a definition or example, write `\|`.
- Glosses work **only in the passage**. They don't change how answers are
  written in the questions (where `|` still separates accepted answers).

**A normal gloss:**

```
Farmers had to {{take into account|tính đến|consider something when you make a decision|ex: Please take the weather into account.}} the cost of fuel.
```

Students see "Farmers had to take into account the cost of fuel." with a
dotted line under *take into account* (when Glosses is on for that part).

**A phrase with a gap.** Put the full gloss on the first part, and mark each
later part with `{{+…}}` — a plus sign and the words, nothing else. A `{{+…}}`
belongs to the nearest gloss before it in the same paragraph:

```
Farmers had to {{take|tính đến|consider something when you make a decision|ex: Please take the weather into account.}} the weather {{+into account}} when planning.
```

Students see both *take* and *into account* underlined; tapping either opens
one box headed "take … into account". Don't put another gloss between the
parts (in the gap) — the `{{+…}}` would join that one instead.

**What `key` means.** Add `key` to a word or phrase that a question tests or
paraphrases — the word a student has to find to get the answer. For example,
the passage says prices **declined** and the question says prices **fell**, so
*declined* is a key word:

```
Coffee prices {{declined|giảm|became lower in amount or level|ex: Sales declined after the holiday.|key}} last year.
```

Key glosses stay hidden during the test — the word looks like plain text even
when Glosses is on, so it doesn't give the answer away. They appear (with a
green tint) only when someone turns on **Show answer words** after submitting.

**If a gloss is written wrongly** (for example, a part is missing), the word
shows as plain text and the rest of the page works as normal. You get a warning
when the test loads, the editor counts them — "📖 Glosses (6 found, 2 key,
1 unfinished)" — and the 📖 View glosses window lists each one so you can fix it.

Older files may have a `glosses: on` or `glosses: off` line under a part
heading. It came from a per-part switch that has since gone; the app reads
the line and ignores it, and doesn't write it any more.

### Full worked example of every type

Two sample files ship with the app, and between them they use every feature:

- [`sample-test.md`](sample-test.md) — a three-part **reading** test with all
  eleven reading question types, glosses (including a key word and a split
  phrase), figures at part, passage and group level with one picture used
  twice, a typed-mode labelling group, and the `## Assets` section.
- [`sample-listening.md`](sample-listening.md) — a **listening** test: hidden
  transcripts, a part figure pinned above the questions, a plan-labelling
  group, structured notes and a dropdown matching group.

See [`sample-test.md`](sample-test.md) for a complete file exercising every
question type — including `open`, a dropdown-mode `matching` group, and
figures at all three levels (one of them used twice, stored once) with the
`## Assets` section at the end.

---

## 2. What a test looks like inside

**Markdown is the authoring format.** This section is here for the times you
need to recognise the shape underneath it — reading a validation message,
looking inside an exported student file, or checking what an answer code
carries. You never have to write it.

A test is one object: the settings, then a list of parts, each with its
paragraphs and its question groups, and the pictures once at the end.

```jsonc
{
  "id": "my-test",
  "title": "My Test",
  "time": 20,
  "strand": "reading",             // or "listening"
  "showResults": true,
  "titleAlign": "center",          // only when titles are centred; absent = left
  "parts": [
    {
      "label": "Part 1",           // the "## " heading
      "passageTitle": "Passage title",
      "figure": { "id": "plan", "caption": "optional" },
      "glosses": true,             // the part's 📖 switch
      "paragraphs": [
        "Text, with {{gloss|VN|EN}} tags left in place.",
        "![A caption](#plan)"      // a paragraph that is only this is a picture
      ],
      "groups": [
        {
          "type": "tfng",          // one of the thirteen types
          "instructions": "…",
          "limit": "NO MORE THAN TWO WORDS",
          "options": [ { "letter": "A", "text": "…" } ],
          "questions": [
            { "stem": "…", "answer": "TRUE", "why": "…" }
          ]
        }
      ]
    }
  ],
  "assets": {
    "plan": { "src": "data:image/jpeg;base64,…", "alt": "…", "width": 520, "height": 340 }
  }
}
```

Field by field, the rules are the ones the Markdown sections above describe —
same names, same meanings. A few things only the model shows:

- Question numbers (`n`) and group ids (`uid`) are assigned on load. Never set
  them by hand; they are recalculated whenever parts or questions move.
- A graded question carries **either** `answer` (a letter, or `TRUE`/`YES`…, or
  an array for `mcq_multi`) **or** `accepted` (a list of acceptable typed
  answers). Typed mode — `"answerMode": "type"` — swaps the first for the
  second and drops the group's `options`.
- `open` questions have neither; they carry an optional `note`, your marking
  note, which students never see.
- Structural types keep their own field: `summary` for `summary_drag`, `steps`
  for `flow_chart`, `columns`/`rows` for `table_completion`, an optional
  `layout` for `note`, and a `zone` per question for `labelling`.

**A `.json` file still loads.** Import or paste one and it is read, migrated
and validated exactly like Markdown, so anything you or an AI generated in
this shape keeps working. There is no JSON sample to keep in step, though:
[`sample-test.md`](sample-test.md) and
[`sample-listening.md`](sample-listening.md) are the samples, and **Export ▾ →
Markdown** is how a test is saved for later editing.

## 3. Validation

On load, the app checks (and shows a clear error panel if any fail):

- Each part has passage text — **except** in a **listening** test
  (`strand: listening`), where the passage is optional (any text present is
  kept as a hidden transcript).
- Every question has an answer (or accepted-answers list) — **except**
  `open`, which must *not* have one (the Markdown parser rejects an `A.`
  line on an `open` question at parse time, naming the line number; the
  JSON path rejects an `answer`/`accepted` field the same way).
- `tfng` answers are one of `TRUE` / `FALSE` / `NOT GIVEN`.
- `ynng` answers are one of `YES` / `NO` / `NOT GIVEN`.
- `matching` / `labelling` / `mcq` / `summary_drag` / `flow_chart` answers
  reference an option that actually exists in that question's (or group's)
  option list — **except** `summary_drag`, `labelling`, and `flow_chart` in
  **typed mode** (`input: type`), which have no options list and are checked
  like `completion` (a non-empty accepted-answers list) instead.
- `summary_drag` groups have a non-empty `summary` whose number of `___` gaps
  equals the number of answer keys.
- `flow_chart` groups have at least one non-empty `step:`, at least one `___`
  gap across all steps, and the gap count equals the number of answer keys.
- `table_completion` groups have `columns` and `rows`, every row has the same
  number of cells as there are columns, and the total number of `___` blanks
  across all cells (inline blanks included, `\___` literals excluded) equals the
  number of answer keys. The mismatch error names the group and reports how many
  blanks were found versus how many answer keys were given.
- `note` groups with a structured `layout` have exactly one `blank` token per
  question (i.e. the number of `Q.` lines equals the number of blanks in the
  interleaved `H./T./Q.` sequence).
- `labelling` groups have a `figure:` (the picture their boxes sit on), and
  every `labelling` question has `at:` / `zone` coordinates (in both word-bank
  and typed mode).
- `display` is only accepted on `matching` groups, with the value `dropdown`.
- `chips` is only accepted on `matching` groups, with the value `letters` or `text`.
- `style` is only accepted on `matching` groups, with one of `headings`, `endings`, `information`, `classification`, `features`.
- Question numbers are contiguous starting at 1, across the whole test
  (`open` questions get a number too, so they can appear in the nav bar).

Fix every listed error and re-load — nothing is graded until validation
passes. A small number of issues are **warnings** rather than errors — the
test still loads, but you'll see a dismissible notice:

- A word-bank group that is `reusable: false` (or has no `reusable:` line) whose
  answer key **repeats a letter** or has **more items than options**: a placed
  option is used up, so the key can't be answered. The warning names the file,
  the group and the problem (see "Reusable options"); add `reusable: true`.
  Teacher-only — students never see it.
- A `figure:` line (or `![...](#id)` paragraph) naming a picture that isn't in
  the test yet. The test still loads and the student would see
  `[missing image: id]` in its place — deliberate, so a draft can name its
  pictures before you add them. Add the picture in **📷 Pictures**, or fix the
  name.
- A picture nothing points at — harmless, but it is still carried in every
  export, so it is worth deleting in **📷 Pictures**.
- A picture over 500 KB, which bloats the exported file and the student's
  answer code. Shrink it and use **Replace…**.
- A test that was converted on load (an old `display: list` group). Save it
  to keep the conversion.

---

## 4. Grading rules

- `tfng` / `ynng` / `mcq` / `matching` / `labelling` / `summary_drag` /
  `flow_chart` in **word-bank mode**: exact match against the key (drag-drop
  and dropdown values are always exact letters, graded identically regardless
  of `display` mode). `summary_drag` and `flow_chart` score one point per
  correctly filled gap.
- `mcq_multi`: one point per correct letter selected, out of `count`.
- `completion` / `form` / `note` / `table_completion`, and `summary_drag` /
  `labelling` / `flow_chart` in **typed mode** (`input: type`):
  case-insensitive, whitespace-trimmed match against **any** entry in the
  accepted-answers list. If the response exceeds the word limit in `limit:`,
  it is marked wrong regardless of content, and the results table notes "over
  word limit". Each scores one point per correctly filled blank/question.
- `open`: **never auto-graded, and not part of the scored total at all.** A
  test with 24 items of which 5 are `open` reads "x / 19" — `open` questions
  are excluded from both the raw score and the denominator, and from
  band-score conversion entirely. They don't appear in the main results
  table; instead they get a dedicated **"Written answers (not scored)"**
  section listing the question, the student's response, and your marking
  note (from `W.` / `note`), for you to grade by hand. If a test is made
  *entirely* of `open` groups, the score/band/percentage cards show "—"
  instead of a meaningless 0/0, and the results screen is just that section.

## 5. Band score conversion

Edit the `BAND_TABLE` array near the top of the `<script>` in `index.html`
(section `CONFIG`) to match whichever band-conversion table you use — it's a
simple `{min, band}` list, checked top to bottom against the raw score.

## 6. Your library

Keep your tests as files in one folder and they appear on the start screen
under **Your library**, so you don't import them one at a time:

```
library/
  tests/      your .md and .json tests — this is the library
  handouts/   student copies you export (created when you first use it)
```

### In Chrome or Edge: connect the folder (no extra step)

Press **📁 Connect your library folder** on the start screen and pick your
`library` folder. Everything in `library/tests` appears as a card. Add a file to
that folder, press **↻ Refresh**, and it's there.

- **Pick the folder that holds your tests.** A folder containing a `tests`
  folder is treated as the library; a folder of `.md` files *is* the library.
  Nothing is created or moved when you connect.
- **The folder is remembered.** When you reopen the app, browsers ask once
  before letting a page read your files again: press **🔓 Reconnect**.
- **💾 Save to …** in the editor writes the test back to its own file. It saves
  without fuss, and only asks if the file changed on disk since you opened it.
  A test you built from scratch is saved as a new `.md` named after it, and
  never replaces an existing file without asking.
- **The file name doesn't follow the title.** Renaming the test in the app
  changes what's *inside* the file, not the file's name.
- **Exporting** a student copy asks where it goes: into `library/handouts`,
  a location you choose, or your Downloads folder.
- **↻ Refresh** re-reads the folder; **Disconnect** forgets it (your files stay
  exactly where they are).

### In Firefox, Safari, or on a phone: build the file instead

Those browsers don't let a page read a folder, so bake your tests into a copy
of the app:

```bash
python tools/build_library.py
```

That writes **`simulator.html`** — the app with every test in `library/tests`
inside it. Open that file, and rerun the command whenever you add or change a
test. `index.html` is never touched, and `simulator.html` isn't kept in git.

### Autosaved drafts

While a test is open in the editor, the app keeps a copy of your unsaved
changes in this browser, every few seconds and again as you close the tab. A
small line beside **◀ Back** says when: *Draft autosaved 09:14 · not exported
yet*. Nothing is written until you actually change something.

- **Open the same test again** — from your library, a file, or a paste — and it
  opens as your draft, under a banner with **Discard draft, open the saved
  version**.
- **Unsaved drafts** on the start screen lists every draft, including a test
  you built from scratch and never exported. **Open draft** carries on;
  **Delete draft** throws it away.
- **💾 Save to …** and **Export ▾ → Markdown** are what make it saved: the draft
  is dropped, because a file now holds the same thing.
- A draft lives in **this browser on this computer**. It is a safety net, not
  the place to keep a test: clearing the browser's data removes it, and it does
  not follow you to another machine. If the browser's storage is full (many
  large pictures), the line reads **⚠ Not autosaved** and the browser asks
  before you leave the page.

### Either way

- **A file that isn't a test is skipped** (no `# Test:` line), and it says so.
- **A test with a mistake still shows**, as a card naming the line and the
  problem, so the rest of your library keeps working.
- **Clicking a card opens the test in Review & Edit**, exactly like an import.
- **Students never see your library.** A file you export for students contains
  only that one test.
- Cards show **"Saved progress on this computer"** when an unfinished attempt
  for that test is stored in this browser.

Student work that comes back is separate: each returned file is a whole copy of
the app plus one student's answers. Open one directly, or use **View a
student's answers** with their answer code.

## 7. Exporting for students, and getting their results back

### Teacher: create the student copy

Once a test is loaded (baked-in, imported, or pasted), click **⬇ Export ▾**
at the bottom of the editor and choose **Standalone file for students** (or,
while taking the test, **⬇ Export standalone** in the top bar — under
**⋯ Tools** on a small screen). This downloads a new `.html` file with:

- Your test baked in as the default (loads straight into it — no picker).
- The import/paste UI removed.

Choosing it asks what kind of file you want, because the same test goes out in
two shapes:

- **📘 Class work / homework** — glosses on, no time limit, results shown as
  soon as they submit.
- **📝 Test** — glosses off, a time limit you set, results kept back (they
  get an answer code to send you).

Either preset can be adjusted before you download — the three switches are
right there — and whatever you choose applies to **that file only**. The test
you are editing is untouched, so the same passage can go out as homework on
Monday and as a test on Friday.

Send students that one file; it works fully offline, opened directly from
disk.

### Student: name, attempt, and sending it back

The first time a student opens their copy, they're asked to type their name
before the timer starts. That name travels with everything they do from
then on — it's shown in the top bar, on the results screen, and baked into
whatever file they send back. If they close the tab and reopen the same
file, their in-progress answers resume automatically (via `localStorage` on
their own machine) without asking for the name again.

After they submit, a **⬇ Download completed file** button appears on the
results screen — and, when results are kept back (a 📝 Test), beside
**📋 Export answer code** on the plain "submitted" screen. This downloads a *new* `.html` file — same test, but with
their name, answers, flags, highlights and score baked in as fixed data.
Filename is `<test-id>_<student-name>.html`, e.g. `friendship-siblings_jane-doe.html`.
The student emails/uploads that file back to the teacher.

### Teacher: opening a returned file

Just open the `.html` file the student sent back (double-click it, or drag
it into a browser window). Because the answers are baked into the file
itself — not read from `localStorage` — it doesn't matter whose computer
opens it: it goes straight to the graded results screen, locked, with the
student's name at the top. Use **Review answers in the passage** to see their
answers laid over the original passage and questions, **🖨 Save as PDF** for a
paper or PDF copy of the results and answer key, or **📄 Word report** for a
`.docx` (score, band, part scores, and every answer with its mark and note).
Any `open` questions show up in the "Written answers (not
scored)" section with the student's typed responses and your marking
notes — like every other answer type, these are ordinary saved data, so
they travel with the file automatically.

This means each student's file is self-contained proof of their attempt —
you can collect a folder of them from a whole class without needing a
server or shared account.

**When results are kept back** (a 📝 Test, `results: hidden`), a returned file
opens on the plain "Your answers have been submitted" screen instead, with no
score and no answer key. A **🔑 Teacher: show results** button on that screen
opens the marked work. It keeps a student's own downloaded copy from showing
them their result and the key; it is not a lock, because every test file
carries its own answers. Answer codes pasted into **View a student's answers**
always open the full results.

### Teacher: the answer code, and pictures

The other route back is the **answer code**: a block of text the student
copies from the results screen and pastes into a chat or a document. It is the
only route when a student can't send a file, and it is what **results: hidden**
tests give them instead of a score.

The code carries the whole test as well as the answers, so you can open one
from a cold start screen. Pictures are the exception: a photo doesn't compress,
so carrying it would pass its whole size into the pasted text. One test with a
160 KB diagram produced a **165,674-character** code.

So a test with pictures now sends a code **without** them — ids and alt text
only — which took that same test to **4,702 characters**. When you paste it,
the app puts the pictures back from your own copy of that test: the one open in
the editor, the one on screen, or a test in your library with the same `id:`.

- If no copy is open, the code still opens — answers, score and evidence are all
  there — and a note tells you which pictures couldn't be shown; they read
  `[missing image: id]`. Open the test (from your library or by importing the
  file) and paste the code again to see them.
- If your copy's picture has changed since the student sat the test, the app
  says so rather than pretending it is the same one.
- A test **without** pictures produces exactly the code it always did, and
  every code made before this version still opens, pictures and all.
