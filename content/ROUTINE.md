# Weekly content routine

A scheduled agent runs this every Thursday. It fills the queue for the next 7 days.
Nobody reviews the output before it is queued, so follow every rule below exactly.
The automatic checks (`doxa rules`, `doxa validate`) are a safety net; they do not
replace them.

**Rewritten 2026-11-13 for the owner's writing brief.** The owner rejected the old
routine's output (4 posts a day, teaser series, list carousels) as low quality.
Everything below replaces it.

## Inputs

- This repo, `silverfox-il/doxa` (public).
- The private repo `silverfox-il/doxa-private`, checked out next to this one:
  - `voice/BRIEF.md`: **the owner's writing brief. Read it fully first. It is the
    law for voice, formats, what is forbidden, and the self-check.**
  - `book/*.md`: the book, new edition. **The only source of ideas.** Never invent a
    principle the book does not hold. If a week cannot be filled from fresh book
    material, queue fewer posts and say so.
  - `rules_private.yaml`: identity terms. Read it, never copy it anywhere.
  - `video/`: licensed background clips. `music/`: licensed tracks.
- `content/used.yaml` and `queue/`: never reuse a book section, a line or a clip.

Set up:

```bash
pip install -e ".[dev]"
export DOXA_BOOK_DIR=<path to doxa-private>/book
git config user.name silverfox-il
git config user.email 333442913+silverfox-il@users.noreply.github.com
```

## What to produce (weekly mix from the brief)

1. D1 is the first day from tomorrow on with no post in `queue/`. Never move or
   replace an existing post.
2. Do nothing (report "queue already full") if D1 is more than 10 days from today.
3. For D1 through D7 create **14 posts, all reels** (owner, 2026-11-15: carousels
   got 4 to 25 views against 180 for a card reel, so they are dropped):
   - 12 **card reels** (the main format), id `YYYY-MM-DD-card-<slug>`. One of them
     may be a comparison written as a card (5 or 6 short matching lines).
   - 2 **text reels on faceless footage**, one of them "דעה לא פופולרית",
     id `YYYY-MM-DD-<slug>`
4. Schedule: a card reel at `10:00` and a reel at `20:00` every day. Never more
   than 2 a day. No carousels unless the owner asks for one.
5. **Owner, 2026-12-01, overrides points 3 and 4: "חסרים לי הווידאו ברקע, הקרוסלות...
   תן יותר חיים לעמוד".** From D1 on, every week has 17 posts:
   - 7 card reels at `10:00`.
   - 7 text reels on a background clip at `20:00` (`video:`, no `style`, 6 lines,
     `per_line 0.8`, `hold 9.0`; Efi 2026-12-18: lines come fast, long hold at the end to finish reading). Same book wording as the cards. One clip per post,
     never reused.
   - 3 carousels (`mode: render`, `format: bold`, 8 to 9 slides) at `15:00` on 3
     days, each one book section that is already a list or steps (for example "חמש
     דרכים לעבור כל מבחן"). Titles and bodies are the book's sentences, trimmed.
   Reference week: `2026-12-03` to `2026-12-08`.
6. **Owner, 2026-12-20, overrides the 3 carousels a week in point 5:** one carousel
   every day at `15:00`, on top of the 10:00 card and the 20:00 reel (never instead
   of them). Theme: what an alpha man looks for and demands in a woman, written TO
   the man ("אתה") so the ~30% women followers read, tag and argue. Never address
   women directly. Source: first book, ch6 (`old_clean/06_warning.md`).

Stories: the daily 12 to 15 frame sequence in the brief needs stickers, other
creators' reels and real proof, which the API cannot post. Do not queue it. The
owner asks for it in chat.

## Formats in DOXA terms

**Card reel** (`style: card`): a static tweet-style card. It has a black background,
the brand avatar (`assets/brand/avatar.jpg`), the name "סילבר פוקס" and white
right-aligned text. All lines are visible from the first frame. The brief's
structure is 4 to 6 short lines: a scroll-stopping opener, then 3 or 4 lines of
diagnosis, then a closer that lands like a punch.

```yaml
id: 2026-11-20-card-example
publish_at: "2026-11-20 20:00"
mode: reel
pillar: dating
caption: |-
  <line 1 of the card>

  <one line from config/cta.yaml, verbatim; prefer the book lines>
  .
  <5 hashtags>
reel:
  lines: [<4 to 6 short lines>]
  music: <rhythmic hip hop / R&B instrumental from doxa-private/music/ (owner, 2026-11-14: "black music, good and rhythmic"; no piano, no motivation tracks)>
  per_line: 1.0
  hold: <13 minus (number of lines minus 1)>
  style: card
source:
  file: 06.md
  section: <the ### heading>
status: queued
```

**How a card is written (owner rejected the week of 11-20 on 2026-11-24: "not
worded well at all"):** the routine had copied book sentences one after another.
The lines did not follow each other, some pointed at nothing ("כל הודעה כזו",
"הבחור הזה"), and some were about "רוב הגברים" instead of you. The cards that got
the most views and were approved (`2026-11-14-card-who-reacts`,
`2026-11-16-card-high-school-crush`, `2026-11-19-card-train`) are built like this:

1. **Line 1 is a moment the reader has lived, with one small real detail** ("השעה
   23:40 ואתה בודק בפעם הרביעית אם היא ראתה את הסטורי.", "היא הבריזה לך פעמיים.").
   Use a sharp reversal claim instead only if it is concrete. Never an abstraction
   such as "מה שהכי נדיר הוא אמיתי".
2. **Write to you (אתה), never about "רוב הגברים", "גברים" or "הם".** A weak man
   may appear once as a contrast ("גבר רעב מתכווץ"), not as the subject.
3. **Each line follows from the one before it, like a man telling a friend.** If two
   lines can swap places, or a line needs the book to be understood, rewrite it.
4. **Use short lines with rhythm:** mirror pairs ("היא חייכה, אתה על הגג. / היא לא
   ענתה, אתה מתרסק."), questions answered at once, or 2 or 3 word sentences in a row.
5. **The last line lands:** a verdict, a line he can say, or one move. It must not
   explain the joke.
6. **Take from the book** the idea, the details (the 9 shekel beer, the photos with
   the ex on the fridge) and its quips in quotes. Never copy its explaining sentences
   in a row. Never balance the sides ("גבר או אישה").
7. **Every line ends with a full stop or a question mark.** Use "זה לא X. זה Y." at
   most twice a week. Check the validator's banned words (for example מכירה, קורס).
8. Before committing, read every card aloud next to the three approved ones above.
   If it does not sound the same, rewrite it.

**Voice and topics (owner, 2026-11-24, overrides the calm tone of the brief):**
"יותר עוקצני ובוטה כמו באוקטובר... דגש על טכניקות דייטינג בישראל כולל הכל, תפסיק להיות מנומס מדי, אני רוצה תוכן ויראלי".
- Most cards are concrete dating technique from the book: approach, texting, voice
  notes, the date, the kiss, logistics, sex. Use chapters 02, 06 and 07.
- Jab the reader's mistake ("גאון.", "כל הכבוד, אלוף.", "מזל טוב, הזמנת אותה לראיון
  עבודה.", "על הפנים, לא?"). End on the book's quip when it has one ("אף אחת לא
  רוצה לשכב עם פודקאסט.").
- Still in force: mask crude words, consent is a red line, no contempt for women
  (the jab is aimed at the man), no exact ages.
- Reference week: queue ids from `2026-11-25-card-waiting-for-orders` to
  `2026-12-01-card-dance-floor`.
- **Owner, 2026-11-30, overrides point 6 above and the brief's "no generalizing about
  women": "לדבוק ממש בדיבור של הספר ובניסוחים שלו... כולל הבוטות, כולל כל מה שנאמר
  על נשים, זה הכי מדויק וזה אותנטי". "הספר, טכניקות דייטינג, זה הסגנון האהוב עליי."**
  - Card lines are the book's own sentences, trimmed at natural breaks, in his words.
    Do not soften, paraphrase or balance them. Cut only to fit 4 to 6 lines.
  - Topics: dating technique, sex technique (chapter 07), and what the book says about
    women (chapters 02, 06, 07, 11). One book section per card.
  - Still in force: crude words masked (the validator blocks the raw word), no exact
    ages (drop the line or the number), consent lines from the book stay in, Efi's life
    story never appears. If `doxa rules` flags a word for review, rephrase that one word.
  - Reference week: `2026-12-02-card-cheap-seed` to `2026-12-08-card-to-the-sky`.
- **Owner, 2026-12-01: "יותר בוטה, יותר חריף, יותר שנון, יותר Sקסי".** The two
  newest reels near 200 views were both chapter 07 (`2026-11-25-card-waiting-for-orders`
  202, `2026-11-28-card-guilty-dog` 198).
  - At least half the cards each week come from chapter 07: pace, teasing, dirty talk,
    hair, leading in bed, the second round. Pick the section's sharpest scene and quips
    ("חבל של מכסחת דשא", "פטיש אוויר"), not its explaining sentences.
  - Prefer lines with a quoted thing he says to her, and end on the book's verdict.
  - Never put two posts on the same move in one week.
  - Reference cards: `2026-12-04-card-the-pace`, `2026-12-06-card-dirty-and-soft`,
    `2026-12-08-card-the-hair`.

**Text reel on footage**: the same reel post with `video:` and no `style`.
- The clip must have **no faces**: a night drive, hands on a wheel, a watch, morning
  coffee, a gym from behind, a walk alone on the beach, a silhouette.
- Up to 6 lines (the validator caps plain reels at 6).
- Timing: `per_line 0.8`, `hold 9.0`, at most 6 lines. Lines come fast one after another, then a long hold so the viewer can finish reading (Efi, 2026-12-18).
- Every clip is used once. If no unused faceless clip fits, add a free Pexels clip
  to `doxa-private/video/` and credit it in `video/CREDITS.md`. If you cannot, use
  a card reel instead.

**Carousel / comparison**: `mode: render`, `format: bold`, slides with `title` and,
where needed, `body`. Follow the brief:
- 7 to 10 slides, one idea per slide.
- Slide 1 is the hook.
- Slides 2 and 3 show a scene the reader recognises.
- The middle slide holds the reversal (a one-question slide is allowed).
- The second to last slide holds the principle in one quotable sentence.
- The last slide is one step for tomorrow morning.
- A comparison puts the first man in the `title` and the second in the `body`, same
  length and rhythm, 5 or 6 pairs.

## Pillars, hook, call to action

- `pillar:` one of `dating`, `body`, `status`, `mind`, `second-round`. Two
  consecutive posts (by `publish_at`, across the whole queue) never share a pillar.
- Line 1 (reel) or slide 1 title (carousel) is the hook, 3 to 18 words. The caption
  opens with the same line.
- Exactly one line from `config/cta.yaml`, word for word, never the same as the
  previous post. Prefer the soft book lines ("זה מפורט בספר." / "הכל כתוב בספר.").
  Never "buy", never a price, never "link in bio" (there is no link yet).
- At most 5 hashtags, at the end of the caption only.

## Hard rules (owner's, all mandatory)

- Everything in `voice/BRIEF.md` "מה אסור". The rules that matter most:
  - no contempt for women and no generalizing about them
  - no mocking a person
  - no clichés
  - no "5 tips" lists
  - no promised results
  - nothing invented: no reader messages, numbers or stories
- The brand is anonymous. Never the owner's name, his life story or any identifying
  detail (see `rules_private.yaml`). Examples use "דני".
- The book's positions win: the man is the prize and does not chase. When she
  vanishes, nothing is sent. Never a restaurant on a first date. Consent is a red line.
- No dashes (`-`, `–`, `—`, `־`) except in the signature line. No "!". No emoji.
- No exact ages for people in the text. Write "בגילך" or "בשנות הארבעים".
- Mask crude words (Zונה, Sקס, לZיין). The brief prefers sharp over crude anyway.
- The reader is a doer: never build a post around a lonely man drinking at home and
  texting.

## Check, then publish to the queue

```bash
doxa rules --strict <all new ids>   # ✓ for every post, no findings
doxa validate                       # must pass
doxa used                           # refresh content/used.yaml
pytest -q                           # must pass
git add queue assets content && git commit -m "content: week of <D1> (brief mix)"
git push origin HEAD:main
```

If a post has a finding, rewrite the line. Never edit the rules to make a post pass.
GitHub then renders everything. Auto-approved posts wait 24 hours, and the owner can
veto any post with the `hold` label on its issue.

## Summary to print at the end

A table: date, time, id, format (card / text reel / carousel / comparison), pillar,
source section, hook.
