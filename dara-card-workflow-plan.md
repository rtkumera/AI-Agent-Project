# Workflow plan: daily review of student comments on curriculum cards (Dara)

**Domain:** Curriculum, Learning & Certification (Dara) · **Accountable human:** Swati Raman · **Status:** plan only, no code yet
**Shape:** the same four stages as my inbox-triage tool: read a folder, give each item structured fields, run across the whole folder, and send anything uncertain or serious to a person.

## Why
Students can leave a comment on any Timeline card, but nobody on staff ever sees it. The only screen that shows comments is the student's own view of that card. There is no staff view, no status field and no alert. That is how two students wrote "no video" on a Week 3 card and nobody noticed. Today the only way to catch these is to open cards one by one and read them by hand.

## Stage 1: Input, and where it lives
- **What:** every comment students have left on a card since the last run.
- **Where:** in the platform's `timeline_card_comments` table, which holds only the card, the student's enrollment, the text and the time. Each comment needs its card's week, title and type joined on, from `timeline_cards`.
- **How it reaches the folder, for now:** someone with database access exports the new comments, with those card details, to one file in a dated folder each day. Nothing on the platform changes.
- **Later:** once Swati approves this workflow, I'll file a tool request so Dara can read comments herself. Filing it grants nothing until a named person decides on it.

## Stage 2: One comment in, structured fields out
| Field | What it holds |
|---|---|
| Card | The week, card title and card type, copied from the export, never guessed |
| Issue type | missing or broken video · broken link · content error · confusing instructions · locked or can't open · question for an instructor · no issue (praise, chat) · unclear |
| Blocks the student? | Yes or no: can the student still finish this card? |
| Summary | One plain sentence describing what the student is reporting |
| Suggested fix | The single most useful next step, for example "check the Week 3 video URL" |
| Owner | Curriculum staff, instructor, platform engineering, or none |
| Confidence | 0 to 1: how sure the model is about the fields above |

## Stage 3: Run across the whole folder
Every comment in the day's export is processed. If one comment fails, it's marked "failed" and the run carries on. Comments about the same problem on the same card are grouped into one entry with a count, so "2 students: no video, Week 3" shows up as a single line instead of two scattered ones.

## Stage 4: The quality bar, and what happens below it
A comment goes under **Needs a person** if **any** of these is true:
- **It blocks a student.** This applies whatever the confidence score.
- **The model is under 75% confident.** Same threshold as the inbox tool.
- **Processing failed.**

Everything else is **Cleared**. It's listed with its fields so Swati can spot-check it, but nobody needs to act on it today.

Dara never replies to students, edits a card, or closes anything. She only sorts and reports; people decide and fix.

## The finished deliverable
A short **daily report for Swati**, with:
1. One line saying how many comments were read, how many need a person, how many were cleared, and how many failed.
2. **Needs a person**, grouped by week and card. Each entry gives why it's there, what the students said (with a count), the suggested fix and the owner.
3. **Cleared**, one line each.
4. A breakdown by issue type and by week.
5. Run details: date, the export file read, and how many comments failed.

A day with no new comments produces a one-line report saying so, not silence.
