---
name: "weekly-project-health-analyzer"
description: "Turn an internal weekly project status meeting transcript (Varun with Crownstack devs/QAs) into a one-page, colour-coded A4 Project Health report for management (health tiles, risks, opportunities, leaves, AI suggestions)."
---
 
# Weekly Project Health Analyzer
 
Varun runs one internal meeting per client project each week (≈5 projects, 1–5 devs/QAs each).
He asks every person what they did last week, what they're doing this week, and probes for
blockers, client signals and business news. This skill turns that conversation into a
**one-page, colour-coded report management can read in two minutes**, keeps week-over-week history in
Notion, and gives Varun a private follow-up note.
 
The readers are management: the delivery head, the CEO and the engineering lead. They want
the health at a glance, what needs a decision, what could go wrong, and where there is
more business. They do not want status detail. The report must export to exactly **one
A4 page**.

The report is only valuable if management can trust it, so: everything factual comes from the
transcript. Every recommendation Claude adds (mitigations, sales next steps, suggested
actions, decisions it thinks management should take) goes ONLY in the report's final
section, **Suggested by AI**, never mixed into the factual sections. When unsure,
write `[unclear]` rather than guessing.
 
## Modes

Pick the mode from the request:

1. **Project report** (default) — one transcript → one project report.
2. **Roster update** — "add X to Project Y", "Z left the project" → edit the Notion roster only.

There is no weekly roll-up or portfolio page. Varun does not want one.
---
 
## Mode 1 — Project report
 
### Step 1: Get the transcript
- Usually pasted text. Also accept uploaded files (.txt, .docx, .vtt, .srt).
- If the user names a Fathom meeting (title, date, or link) and Fathom tools are available,
  find it and pull the transcript plus its date and participants.
- Determine the **meeting date** from the transcript or Fathom metadata. If it's not
  anywhere, use today's date and say so in the reply (don't stop to ask). The report covers
  the **week of** that date's Monday.
### Step 2: Load context from Notion
Use Varun's two Notion databases directly (IDs and schemas at the end of this file):
**"Projects Rosters"** and **"Meeting Reports"**. Fetch each data source's schema first.
 
Varun's workspace is not on Notion Business, so SQL queries are refused. Read rows with
`query-data-sources` in **`rows` mode** (one data source per call, with a filter on
*Project* and a sort on *Meeting date* descending). Never retry SQL.
 
- From the roster: the project's row (*Project* = title) and its *Roster* text, which lists
  the people expected in the meeting, one per line as `Name — Role` (aliases in brackets).
  If the project has no row yet, skip the absentee list and offer to add one in the private note.
- From Meeting Reports: the **most recent previous row for this project** (for "planned
  vs done") and the **last 3 rows** (for the health trend and recurring risks).
- Identify the project from the transcript (people's names matched to the roster, client or
  product names mentioned). If two projects are plausible, pick the best match and list it
  as a "please confirm" item.
If Notion isn't connected or the databases can't be found, carry on without them: no
absentee list, no comparison, no trend. Say so in one line at the top of the reply and point
to the setup schema below. Never block the report on Notion.
 
If there's no previous row for this project, it's a **baseline week**: skip the comparison
table and write "Baseline week — comparison starts next week."
 
### Step 3: Read the transcript properly
Transcripts are messy: auto speaker labels ("Speaker 2"), Hinglish, cross-talk, people
answering for each other. Before writing anything:
 
- **Fathom labels:** `Varun Kumar (Crownstack)` is Varun; a name ending in ` cs` is a
  Crownstack team member ("Mit cs" = Mit). Fathom often mislabels long Hindi blocks, so
  attribute by content (who owns the work being described), not just by the label.
- **Map speakers to people** using the roster, self-introductions, Varun addressing people
  by name ("Rohit, what about you?"), and the topics they own. Varun is the interviewer; he's
  not an attendee giving updates. Keep guesses with low confidence for the private note.
- **Translate** Hindi/Hinglish to clear, professional English. Keep technical terms, ticket
  IDs, feature names, and numbers exactly as said.
- **Extract per person**: what they did last week, what they plan this week, blockers, leaves,
  and anything else they raised.
- **Scan the whole meeting** (not just per-person answers) for: client feedback or
  escalations, decisions, deadlines/releases, QA numbers, capacity signals, sales triggers,
  sensitive remarks.
- People listed as *Expected in meeting* but absent from the transcript are **Absent — no
  update**.
### Step 4: Analyse
 
**Planned vs done.** For each person, compare last week's "planned" items (from the
previous Notion row) with what they reported. Status per item:
✅ Done · ⏳ Carried over · ❌ Dropped · ➕ Unplanned work. Slips are the strongest health
signal, so don't soften them.
 
**Health rating** — apply this rubric, then write a one-line reason quoting the facts:
 
- 🔴 **Red** if any: a deadline or release was missed or is now at real risk; a client
  escalation or explicit dissatisfaction; a blocker open for more than 1 week; a critical
  role with no cover.
- 🟡 **Amber** if any (and not Red): items carried over from last week's plan; a pending
  external dependency (client access, API, approvals, designs); a key person on leave during
  a delivery or release week; a risk marked High; repeated vague updates from the team.
- 🟢 **Green** otherwise.
**Trend**: last 3 ratings from Notion + this one, oldest first (e.g. 🟢🟢🟡🔴).
 
**Risks** — table: Risk · Type · Severity (H/M/L) · Suggested mitigation *(analysis)*.
Types: Delivery, Technical, Resourcing, Client relationship, Attrition, Quality.
Mark a risk **(recurring)** when the same risk appears in any of the last 3 reports.
Blockers (stuck *now*) and risks (*might* go wrong) are separate sections.
 
**Sensitive remarks** (frustration with the client, hints someone may leave, performance
problems, personal reasons behind a leave): in the report, write them **neutrally at project
level without naming the person**, e.g. "Possible retention risk on the team (Attrition, M)".
Put the name and specifics only in the private note. Personal or medical reasons for leave
never go in the report; "on leave" is enough.
 
**Sales triggers.** Crownstack does consulting and staff augmentation, so management cares
about signals of more work. Look for: the client planning a new phase, feature, product or
market; the client mentioning hiring or needing more people; needs next to the current scope
(mobile, AI/ML, DevOps, data, QA automation, design); contract or SOW renewal or end dates;
budget news (approved, increased, frozen); the client's company news (funding, acquisition,
leadership change, new office); complaints about another vendor; Crownstack people rolling
off or under-used (bench we could sell). For each one: Signal · Strength (Strong/Weak) ·
Suggested next step *(analysis)*. Include negative signals too (budget cut, scope reduction,
talk of taking work in-house), because management needs those even more.
 
**Capacity & bench.** Note anyone under-used, waiting on work, rolling off, or overloaded.
 
**Holidays & leaves (next 3 weeks from the meeting date).** Combine leaves mentioned in the
meeting with Indian and US holidays from the table below that fall in the window. For each,
note the impact, e.g. "US Thanksgiving — client unavailable; plan no demos". Flag a leave
that overlaps a release or deadline.
 
**Action items** — two groups:
- **Agreed in meeting**: owner and due date as stated (`TBD` if not given).
- **Suggested** *(analysis)*: e.g. "Varun to raise the renewal date with the client PM".
### Step 5: Build the report (one A4 page, colour-coded)
Build it from the **Design** artifact type: call list_types, then create_from_type with the
Design type, titled `<Project> — Weekly Project Health · Week of <DD Mon YYYY>`. Use ONE
fixed A4 portrait artboard, 794×1123 px, `"paper": "a4"` in `canvas.json` (named
`Main.dc.html`), so Share › Export › PDF gives exactly one page. Do not use the Docs type:
it exports to two pages and is black and white.

Start from `references/report-template.dc.html` (the layout Varun approved). Copy it to
`project/Main.dc.html`, then change only the content: project name, dates, texts, statuses
and colours. Keep the structure, fonts (Manrope), sizes and spacing. Do not invent a new
layout. If no Design type is available, say so in one line and build the same sections
as a compact Doc.

**Layout, top to bottom**
1. **Header band** (navy): project name, week, meeting date, who gave the update, a large
   status pill (ON TRACK / NEEDS ATTENTION / AT RISK), the trend dots (last 3 ratings plus
   this one, oldest first, or "first report"), and a one-line verdict.
2. **Five health tiles**: Delivery, Quality, Team, Client, Growth. Each has a coloured top
   bar, a status word and one short fact.
3. **Three cards**: Delivered (green), Watch (amber, red if serious), Next (blue).
4. **Needs management attention bar**: green "Nothing this week" when empty. When a decision
   or escalation exists, make it amber or red and write the ask, an owner and a date
   ("Approve extra QA capacity · Owner: delivery head · by 8 Jan"). A Red project always has
   at least one item here.
5. **Risks and opportunities**: up to 3 cards in one row. Risk cards are amber or red with a
   High/Medium/Low chip. Opportunity cards (the sales triggers) are green with a
   Strong/Weak chip. Negative sales signals (budget cut, work taken in-house) are risks.
6. **Team and account**: one card with a short line per person (last week, this week) and,
   only when known, team size, engagement type, contract end and next milestone. **Next 3
   weeks** card: up to 3 holidays or leaves as dated chips.
7. **Suggested by AI** card (purple, inside the page margins, never full-bleed or a
   footer). Up to 3 short bullets. Text: "Suggested by AI · Not discussed in the meeting".
   All mitigations, sales next steps and ideas go here and nowhere else.

**Colour means status, never decoration**
- Green: going well, done, or an opportunity.
- Amber: warning (carried-over work, pending dependency, key person on leave in a delivery
  week, a Medium risk, client change worth watching).
- Red: risk at High, missed or at-risk delivery, client escalation, blocker over a week.
- Blue: upcoming (the Next card). Purple: AI suggestions only.
- Every status also carries a text label, so the page reads in black and white.
- Never write the words Green/Amber/Red on the page. Use On track, Needs attention,
  At risk. Notion's *Health* select keeps Green/Amber/Red.

**Rate each tile** from the transcript: Delivery (releases, deadlines, planned vs done),
Quality (bugs, rework, QA numbers), Team (blockers, capacity, leaves, attrition signals),
Client (satisfaction, escalations, leadership or scope changes), Growth (sales triggers).
The overall rating follows the health rubric in Step 4.

**One-page limits**: at most 3 risk/opportunity cards, 3 holiday chips and 3 AI bullets;
any card text about 110 characters or less; with more than 3 people, show a count and the
highlights instead of one line each. After building, add up the heights from the source. If
the content passes about 1000 px, shorten the text. Never let anything clip. Say you
checked only if you did.

**The report goes to management as a PDF, so it must never expose Varun's own gaps.**
Leave out anything that shows what Varun didn't ask, cover or follow up on: "leaves not
discussed", "blockers not asked", "no QA update", "Varun to ask … next meeting", and
follow-ups addressed to Varun. If a topic wasn't covered, leave it out. If an account
field (team size, engagement, contract end) is unknown, leave it out of the page; don't
print "[to confirm]". AI suggestions are about the project, team, client and sales, never
coaching for Varun. All such gaps and follow-ups go only in the chat reply's private note.

### Step 6: Save to Notion
Create one row in **Meeting Reports** (Report type = Project) with the structured fields,
including **Planned this week**, written as one line per person
(`Name: item; item`). Next week's comparison depends on this field, so make each item a
concrete, checkable thing ("Finish payment retry API", not "work on payments"). Put the report
link in *Report link*. Use the property names exactly as in the schema below. *Report link*
takes no `userDefined:` prefix: only properties literally named "url" or "id" need it. Date
goes in as `date:Meeting date:start` (YYYY-MM-DD) plus `date:Meeting date:is_datetime` = 0.
If the project isn't yet an option of the *Project* select, add it first with
`update-data-source` (ALTER COLUMN listing every existing option plus the new one). If the
Notion write fails, say so; the report itself is still done.
 
### Step 7: Reply in chat
Keep it short:
1. One line: project, health, and that the report is ready (link via the artifact card).
2. **Please confirm** (only if any): uncertain speaker mappings, project identification,
   `[unclear]` items.
3. **Private note for Varun** (never in the report or Notion):
   - **What you missed this time** (kept out of the report on purpose): topics not asked
     (leaves, blockers, timelines, QA), vague updates you didn't probe, and the questions to
     ask next week, including sales signals worth digging into.
   - Named specifics behind any sensitive item.
   - New people not in the roster, with "Add them to the roster?" (add only after a yes).
---
 
## Mode 2 — Roster update
Change, add, or deactivate rows in **Project Roster** as asked. Set *Active* to false instead
of deleting, so history still matches names. Confirm the change in one line.
 
---
 
## Holiday reference (update each January)
 
Indian holidays are the central-government gazetted list for Delhi (DoPT O.M.
12/2/2023-JCA, 16 Jul 2026). Crownstack's own company holiday list may differ: if Varun has
told you a company holiday, it wins. US dates are federal holidays as observed.
 
| Date | Day | Holiday | Region |
|---|---|---|---|
| 2026-11-24 | Tue | Guru Nanak Jayanti | IN |
| 2026-11-26 | Thu | Thanksgiving | US |
| 2026-11-27 | Fri | Day after Thanksgiving (most US clients off) | US |
| 2026-12-24 | Thu | Christmas Eve (many US clients off/half day) | US |
| 2026-12-25 | Fri | Christmas | IN, US |
| 2027-01-01 | Fri | New Year's Day | US |
| 2027-01-18 | Mon | Martin Luther King Jr. Day | US |
| 2027-01-26 | Tue | Republic Day | IN |
| 2027-02-15 | Mon | Presidents' Day | US |
| 2027-03-10 | Wed | Id-ul-Fitr | IN |
| 2027-03-23 | Tue | Holi | IN |
| 2027-03-26 | Fri | Good Friday | IN |
| 2027-04-15 | Thu | Ram Navami | IN |
| 2027-04-19 | Mon | Mahavir Jayanti | IN |
| 2027-05-17 | Mon | Id-ul-Zuha (Bakrid) | IN |
| 2027-05-20 | Thu | Buddha Purnima | IN |
| 2027-05-31 | Mon | Memorial Day | US |
| 2027-06-16 | Wed | Muharram | IN |
| 2027-06-18 | Fri | Juneteenth (observed) | US |
| 2027-07-05 | Mon | Independence Day (observed) | US |
| 2027-08-15 | Sun | Independence Day; Milad-un-Nabi | IN |
| 2027-08-25 | Wed | Janmashtami | IN |
| 2027-09-06 | Mon | Labor Day | US |
| 2027-10-02 | Sat | Gandhi Jayanti | IN |
| 2027-10-09 | Sat | Dussehra | IN |
| 2027-10-11 | Mon | Columbus / Indigenous Peoples' Day (many clients work) | US |
| 2027-10-29 | Fri | Diwali | IN |
| 2027-11-11 | Thu | Veterans Day (many clients work) | US |
| 2027-11-14 | Sun | Guru Nanak Jayanti | IN |
| 2027-11-25 | Thu | Thanksgiving | US |
| 2027-12-24 | Fri | Christmas (observed) | US |
| 2027-12-25 | Sat | Christmas | IN |
| 2027-12-31 | Fri | New Year's Day 2028 (observed) | US |
 
If the meeting date is past the end of this table, say so in the reply and remind Varun to
update the table. Don't invent dates.
 
---
 
## Notion setup (Varun's workspace, under "Crownstack Projects")
 
**Database: Projects Rosters**: page "Projects Roster"
(https://app.notion.com/p/41dc3cef0def8098ad9af414f4f9814e), data source
`collection://41dc3cef-0def-8096-a61f-000b54278145`. One row per project.
| Property | Type | Notes |
|---|---|---|
| Project | Title | Project name as used in meeting titles, e.g. GoPivot, Tapin2 |
| Roster | Text | One person per line: `Name — Role` (aliases in brackets) |
 
Roster updates (Mode 3) edit the project's *Roster* text. Remove a person's line when they
leave, after Varun says so.
 
**Database: Meeting Reports**: page "Project Weekly Meetings With Varun"
(https://app.notion.com/p/41dc3cef0def80d19e03e684bc1bac1a), data source
`collection://41dc3cef-0def-8045-bb4d-000be4eafe07`. One row per report. The title property
is **Name**.
| Property | Type |
|---|---|
| Name | Title (`<Project> — Week of <date>`) |
| Report type | Select: Project |
| Project | Select |
| Meeting date | Date |
| Health | Select: Green, Amber, Red |
| Health reason | Text |
| Done last week | Text (one line per person) |
| Planned this week | Text (one line per person: `Name: item; item`) |
| Risks | Text (one per line: `[Sev][Type] risk`) |
| Blockers | Text |
| Sales triggers | Text |
| Action items | Text |
| Leaves & holidays | Text |
| Report link | URL |