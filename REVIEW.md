# Soulfiy - REVIEW

Status: **in progress**. Round 1 of testing. No verdict yet.

Sources: TEST_LOG.md, Sessions 1-2 (8 Nov 2026) and 3-4 (13 Nov 2026), Wispr Flow recordings.
Testers so far: two older informal sessions (v1) and two younger remote sessions (13 Nov, v1, coached).

## What happened
- Session 1: one tester, 22 min, walked through the readings and gave detailed feedback. Yommi explained the concept as they went.
- Session 2: a 4-minute informal demo of a widget version.
- Neither was a clean observed task test (explained demos, noisy audio). Neither covered the bubble screen.

## Younger testers (S3, S4, v1)
- Both understood the promise on first view, finished a reading, and praised Core truth and Try this today. No confusion on the habit box.
- Landing bubbles looked tappable before Start (S3 struggled). Addressed in v3 (landing loop).
- **New finding:** red/burgundy reads as alarming (S3) and the dark theme feels gloomy (S4). Not raised by older testers. Needs a palette test.
- Gap: unlisted feelings (Encouraged). Proposed: typed search mapped to the nearest emotion.
- Missing for a verdict: daily-use score, a clean uncoached run, an older view on palette.

## Evidence by assumption

| # | Assumption | Evidence | Status |
|---|------------|----------|--------|
| A1 | Emotion-first entry feels natural | S1 understood the app on first open ("my soul and then the fire"). S2 liked getting the word without clicking. Bubble entry itself not observed | Partly supported (landing and Word of the Day only) |
| A2 | Daily return habit forms | S1 wants a habit layer and "muscle memory". No reminder or return data | Positive signal, open |
| A3 | Works across generations | Younger testers liked concept and structure, disliked palette. Older view on palette unknown | Mixed |
| A4 | Devotional feels trustworthy and moving | Structure liked. "Try this today" unclear without guidance. Block after "Core truth" untitled | Mixed |
| A5 | 28 emotions cover what people feel | S4: covers almost all. S3 wants Encouraged | Supported, one gap |
| A7 | Labels readable, oval discoverable, card clear | Oval swipe found unaided. Tap model unclear. Disappointment oversized | Partly |
| Logo | Mark and name read well | S1: "soul and then the fire. Like igniting your soul" | One early positive signal |

## Findings (ranked)
Severity: 1 blocks the task, 2 causes hesitation or errors, 3 polish.

| # | Finding | Sev | Fix | Owner |
|---|---------|-----|-----|-------|
| 1 | "Try this today" does not link the worry to thankfulness without guidance | 2 | Add a bridge line. Test choice-of-actions (small step, thought into practice, carry forward, practice today), all leading to thanksgiving | Yommi / content |
| 2 | No end-of-reading choice | 2 | Add "I'm okay for today" and "I need more" after Amen, with "Another feeling" | Design |
| 3 | Multiple feelings: user wants one at a time | 2 | Prompt for the feeling taking the most space, then offer "unpack another feeling" | Design |
| 4 | Habit box is identical each time | 2 | Rotate or let users choose; consider optional 30-day habit layer later | Content |
| 5 | Untitled block after "Core truth" | 3 | Bold the emotion word in the reflection | Design |
| 6 | "A short word" read as scripture | 3 | Test copy alternatives | Copy |
| 7 | Journaling asked for | 3 | Journal screens deferred, confirm v1 scope | Product |
| 8 | Landing bubbles look tappable | 2 | v3 landing loop (built, untested with users) | Design |
| 9 | Red/burgundy and dark theme feel negative | 2 | Palette test: base tone plus accents, lighter option | Design |
| 10 | No way to name an unlisted feeling | 2 | Typed box mapped to nearest emotion, add Encouraged | Product |
| 11 | Long scroll in the reading | 3 | Collapsible sections | Design |

## Provisional read (not a verdict)
Early signals favour **continuing**: the promise lands, simplicity is praised, and the devotional structure is liked. The issues found are copy and flow changes (Pivot-size, not Kill). The Go/Pivot/Kill rules need observed task data and a younger tester, which don't exist yet.

## What is still needed before deciding
0. **Uncoached run on v3**, a daily-use score, and a palette check with an older tester.
1. **Observed task sessions** (TEST_SCRIPT.md T1-T9) so the bubble screen, card or second tap, labels, Word of the Day, sign-up and reminder are actually seen.
2. **Younger testers** (A3): done for S3 and S4 on v1. Retest on v3.
3. **Emotion list check** (A5): ask directly which feelings are missing, and whether Peace, Weary, Doubt and Disappointment get used.
4. **Label readability** (A7), especially with an older tester.
5. Confirm the exact age band of S1 and S2.

## Changes applied (v4.1 and v4.2, 13 Dec 2026): bubble styling from tester feedback
Source: tester feedback (round 1), relayed by Yommi. A tester suggested one uplifting earthy base tone for all bubbles, with a coloured streak that groups them by energy and pleasantness.
- v4.2: the diagonal streak is now a half-ring along the lower outer edge, in the same quadrant colours. Yommi asked for it after reviewing v4.1, which read as too heavy.
- All 28 bubbles use one earthy base (clay #B8876E, ink text). The streak colour shows the quadrant: high energy and pleasant (Joy, Hope, Awe) amber; high energy and unpleasant (Anxiety, Fear, Anger, Frustration, FOMO, Overwhelmed, Eco-Anxiety, Betrayal, Confusion) burgundy; low energy and pleasant (Gratitude, Peace) paper; low energy and unpleasant (the other 14) charcoal.
- The classification is a first pass by Claude and should be checked with testers. Quadrant is in `context/screens.json` (field `quadrant`).
- Not yet tested with users. The palette B/C URL variants still override the bubble colours in the landing demo only.

## Changes applied (v4, 14 Nov 2026)
- Palette variants in the same file: `?pal=B` (gold/blue/purple bubbles, no red) and `?pal=C` (same plus a lighter warm-grey background). Default unchanged. Log records the palette.
- Typed "my feeling" box on the emotion screen: maps the word to the nearest emotion (about 70 synonyms; Encouraged maps to Hope), shows only the user's word as the title ("Encouraged"; the mapped emotion is in the log), gentle message on no match. Log records typed words, including misses, to grow the synonym list.

## Changes applied (v3, 13 Nov 2026)
Landing loop replaces the static bubbles: a tapped bubble opens into a verse, Start pulses. Non-interactive. Backup of the previous file: `soulfiy-prototype-v2.html`. Untested with users.

## Changes applied (v2, 12 Nov 2026)
Sessions 1 and 2 were on **v1** (`soulfiy-prototype-v1.html`). Everything from the next tester on sees **v2**.
- Try this today: bridge line plus four single-select chips (small step, thought to practise, carry it forward, practise this today), all ending in thanksgiving. Both Anxiety and Word of the Day.
- After Amen: "I'm okay for today" (closing screen) and "I need more" (reopens the same reading), plus Another feeling and See my days.
- Emotion screen prompt: "Tap the feeling taking the most space today. A short reading will meet you there." After a completed reading: "Want to unpack another feeling? Tap the one that is next."
- Emotion word bolded in the reflection (Anxiety, kindness). No new title.
- Landing H1: "Scripture for how you feel today."
- Not changed: finding 4 (rotating habit box beyond the chips), journaling.
- Log events added: action chosen, post-reading choice.

## Changes considered (original list)
- Bridge line and choice of actions in "Try this today".
- Post-Amen choice ("I'm okay for today" / "I need more").
- Single-feeling prompt for multiple feelings.
- Bold the emotion word, drop the untitled block.
- Re-check the "short word" copy.

Decisions on whether to make these changes before retesting are yours. Changing the prototype between testers makes results harder to compare, so batch the changes and apply them after all round-1 testers.

## Decision
Pending. Update after round-1 sessions.

| Item | Older | Younger |
|------|-------|---------|
| Tapped a bubble unaided | Not observed | None yet |
| Opened the reading within 2 attempts | Not observed | None yet |
| Finished reading, said it felt relevant | Partly (S1) | None yet |
| Daily-use score or reminder time given | Not asked | None yet |

**Verdict:** pending. Provisional: Go with changes (Pivot-size).
