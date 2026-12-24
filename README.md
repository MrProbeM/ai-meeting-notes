# AI Meeting Notes → Action Items (Demo)

**Live demo:** https://mrprobem.github.io/ai-meeting-notes/

Paste raw meeting notes or a transcript and get back a structured result:
an extractive **summary**, **decisions**, **action items with owners,
deadlines and priority**, **risks & blockers**, and **open questions** —
then copy or download it as Markdown to share with the team.

> **Demo with labelled sample data.** The three sample meetings (product
> sync, Banglish ops meeting, client call) are invented. Nothing you paste
> leaves your browser — there is no backend.

## The problem

Meetings in most teams end with decisions in someone's notebook and action
items in nobody's tracker. A week later nobody remembers who owned what, or
by when. Meeting-notes tools solve this, but they assume English transcripts
from Zoom/Meet. In Bangladesh, a lot of real meeting talk is Banglish —
"siddhanto holo…", "dayitto Karim-er", "by kalke dupur" — and those cues
are exactly where the commitments hide.

## What the demo does

- **Action-item extraction** from commitment cues: "Rahim will…",
  "Action: …", "assigned to…", "@mention", a speaker's "I will…", and
  Banglish forms like "Hasan korbe…" and "dayitto Sumon-er".
- **Owner + deadline parsing** — weekdays, dates ("24 Dec"), "by tomorrow",
  "within 2 days", and Bangla days ("shukrobar", "kalke dupur"). Items with
  no owner are flagged **Unassigned** in red instead of being silently
  dropped.
- **Priority guess** — urgent/ASAP cues or a today/tomorrow deadline raise
  an item to High; "low priority / nice to have" lowers it.
- **Decisions, risks and open questions** pulled into their own lists from
  their own cues ("we decided", "siddhanto holo", "blocker", "somossa",
  trailing "?").
- **Extractive summary** — the three most central sentences, verbatim, so
  nothing is paraphrased into something nobody said.
- **"Why flagged" on every item** — the exact cue that matched, so a human
  can audit the extraction in seconds.
- **Action items by owner** — the same items grouped under each owner,
  soonest due first (deadlines stay as written; sorting is a rough
  sooner/later ranking, not calendar resolution), with the Unassigned
  group last. Items missing an owner or a due date get a visible
  "⚠ needs owner / needs due date" flag plus a before-sharing count,
  and the grouped checklist can be copied as plain text to send each
  person their list.
- **Checkboxes + Markdown export** (copy or download `.md`) with owners,
  due dates and priorities — including the by-owner grouping — ready to
  paste into Jira/Notion/Slack.

## How it works

**This demo:** a single self-contained `index.html` (hand-written CSS/JS,
no frameworks, no backend). Extraction is **rule-based pattern matching**
over sentences — decision/action/risk/question cue lists in English and
Banglish, owner patterns, and a deadline grammar — plus keyword-frequency
scoring for the summary. The rules are visible in the source, and the
extraction functions are unit-testable (they run under Node unchanged).

**Production concept:** speech-to-text (Bangla + English code-switching is
the hard part) feeding an LLM extraction layer with a strict output schema
— the same summary / decisions / actions / risks / questions shape — then
syncing confirmed action items into the team's tracker (Jira, Notion,
Google Tasks) with reminders before deadlines. The "why flagged" audit
trail stays: in a meeting tool, trust comes from showing your work.

## Honest limits

- This is a **rule-based demo, not an LLM and not speech recognition**. It
  only finds commitments phrased with recognisable cues; implied tasks,
  sarcasm and multi-sentence context will be missed or misread.
- Deadlines are kept as written ("by Friday", "kalke dupur") — the demo
  does not resolve them to calendar dates.
- The summary is extractive, so it can read choppily; it never invents
  wording, which is the trade-off chosen on purpose.
- No real meeting, customer or company data is in this repo; samples are
  invented and labelled.

## Built by

**Yeasin Ahammed** — Product Manager (fintech & logistics), Dhaka.
[yeasinahammed.com](https://yeasinahammed.com) ·
[GitHub](https://github.com/MrProbeM)

Part of AI Projects Week (13–19 December 2026): one AI project shipped to
GitHub every day — this was Day 7, the final day.
