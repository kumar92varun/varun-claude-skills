---
name: "weekly-project-health-analyzer"
description: "Turn an internal weekly project status meeting transcript (Varun with Crownstack devs/QAs) into a one-page Project Health report with planned-vs-done, G/A/R health, risks, sales triggers, leaves; also weekly roll-ups."
---
 
# Weekly Project Health Analyzer
 
Varun runs one internal meeting per client project each week (≈5 projects, 1–5 devs/QAs each).
He asks every person what they did last week, what they're doing this week, and probes for
blockers, client signals and business news. This skill turns that conversation into a
**one-page report management can read in two minutes**, keeps week-over-week history in
Notion, and gives Varun a private follow-up note.
 
The report is only valuable if management can trust it, so: everything factual comes from the
transcript. Every recommendation Claude adds (mitigations, sales next steps, suggested
actions, decisions it thinks management should take) goes ONLY in the report's final
section, **AI automatic suggestions**, never mixed into the factual sections. When unsure,
write `[unclear]` rather than guessing.
 
## Modes
 
Pick the mode from the request:
 
1. **Project report** (default) — one transcript → one project report.
2. **Weekly roll-up** — "roll-up", "combine this week", "management summary for the week" →
   one page across all projects, built from this week's Notion rows (no transcript needed).
3. **Roster update** — "add X to Project Y", "Z left the project" → edit the Notion roster only.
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
### Step 5: Write the report (Doc)
Create the report as a **Doc** (the Docs artifact type, if this session has it). If no Docs
type is available, write a well-formatted Markdown file and send it. Title:
`<Project> — Weekly Project Health · Week of <DD Mon YYYY>`.
 
**Write for management: short, plain words, colour-coded.** Readers don't know RAG
colour codes or internal jargon, and the whole report should read in under a minute. Use
exactly this compact layout (no appendix, no extra sections), with tables doing the work
and short fragments, not sentences:
 
```
# <Project> — Weekly Project Health · Week of <date>
<as-of date chip> · <Varun mention>
 
| Project health | Why | Trend |
| **On track** / **Needs attention** / **At risk** | <one-line reason> | <e.g. On track → Needs attention, or "First report"> |
 
Client: <client> · Meeting: <date> · Attendees: <names (role)> · Absent: <names, if any>
 
## Summary                      (2–4 factual bullets: win, biggest issue, client news.
                                  End with "No decision needed from management." if none
                                  was raised in the meeting.)
## Team                         (table: Person | Last week | This week)
                                  In weeks with a previous report, put ✅ done / ⏳ carried
                                  over / ❌ dropped inline in "Last week".
## Risks & opportunities        (ONE table: Item | Type | Impact)
                                  Type: Blocker / Risk / Sales signal.
                                  Impact: High / Medium / Low (blockers, risks) or
                                  Strong / Weak (sales signals). No recommendation column.
                                  Then "Blockers: none raised." if there are none.
## Dates & actions              (one line of holidays/leaves in the next 3 weeks, then a
                                  `- [ ]` checklist of actions AGREED in the meeting only,
                                  or "No actions agreed in the meeting.")
## AI automatic suggestions     (first line, italic: "Generated by AI from the meeting
                                  transcript. Not discussed in the meeting." Then bullets:
                                  a "**For management:**" bullet first if a decision is
                                  worth raising, then mitigations, sales next steps, and
                                  follow-ups for Varun.)
```
 
Rating to label: Green → **On track**, Amber → **Needs attention**, Red → **At risk**.
Notion's *Health* select keeps Green/Amber/Red. Never show the words Green/Amber/Red in
the Doc.
 
Put decisions, client feedback, capacity and wins into the Summary or the Risks &
opportunities table instead of their own sections. Nuance that doesn't fit belongs in
Varun's private note, not the Doc.
 
**Colours** (Docs cell backgrounds, set with `set` + `attrs.background` on a cell target
after the tables are written; use only these hex values):
- Header row of every table: blue `#e7f1fb`
- Project health cell: On track `#e5f4e4` · Needs attention `#f9eeda` · At risk `#fbebeb`
- Impact cell: High `#fbebeb` · Medium `#f9eeda` · Low `#e5f4e4` · any Sales signal row
  (Strong/Weak) purple `#efedff`
**The Doc goes to management as a PDF, so it must never expose Varun's own gaps.** Leave
out of the Doc (and Notion) anything that shows what Varun didn't ask, cover, or follow up
on: "leaves not discussed", "blockers not asked", "no QA update", "Varun to ask … next
meeting", questions he missed, and follow-ups addressed to Varun. If a topic wasn't
covered, just don't mention it (e.g. list only the public holidays, with no note about team
leaves). AI automatic suggestions are about the project, team, client and sales, never
coaching for Varun. All such gaps and follow-ups for Varun go only in the chat reply's
private note.
 
### Step 6: Save to Notion
Create one row in **Meeting Reports** (Report type = Project) with the structured fields,
including **Planned this week**, written as one line per person
(`Name: item; item`). Next week's comparison depends on this field, so make each item a
concrete, checkable thing ("Finish payment retry API", not "work on payments"). Put the Doc
link in *Report link*. Use the property names exactly as in the schema below. *Report link*
takes no `userDefined:` prefix: only properties literally named "url" or "id" need it. Date
goes in as `date:Meeting date:start` (YYYY-MM-DD) plus `date:Meeting date:is_datetime` = 0.
If the project isn't yet an option of the *Project* select, add it first with
`update-data-source` (ALTER COLUMN listing every existing option plus the new one). If the
Notion write fails, say so; the report itself is still done.
 
### Step 7: Reply in chat
Keep it short:
1. One line: project, health, and that the Doc is ready (link via the artifact card).
2. **Please confirm** (only if any): uncertain speaker mappings, project identification,
   `[unclear]` items.
3. **Private note for Varun** (never in the Doc or Notion):
   - **What you missed this time** (kept out of the report on purpose): topics not asked
     (leaves, blockers, timelines, QA), vague updates you didn't probe, and the questions to
     ask next week, including sales signals worth digging into.
   - Named specifics behind any sensitive item.
   - New people not in the roster, with "Add them to the roster?" (add only after a yes).
---
 
## Mode 2 — Weekly roll-up
 
1. Query **Meeting Reports** for Project rows whose meeting date falls in the target week
   (default: the current week; Monday–Sunday IST).
2. Read each row (and its Doc if you need detail). List any roster project with no report
   this week as "No meeting / report pending".
3. Write a one-page Doc in the same compact, colour-coded style and plain labels as
   project reports (On track / Needs attention / At risk; recommendations only in a final
   "AI automatic suggestions" section): `Weekly Portfolio Health · Week of <date>`:
   - **Portfolio table**: Project · Client · Health · Trend · One-line reason
   - **Executive summary** (3–5 bullets across the portfolio)
   - **Top risks** (max ~5, highest severity and recurring first, project named)
   - **Sales triggers** (all, strongest first, project named)
   - **Capacity & bench** across projects (this is where bench turns into a sales story)
   - **Holidays & leaves** (next 3 weeks, merged)
   - **Decisions needed from management**
   - **Key action items** (Agreed items with owners)
4. Save a row with Report type = Weekly roll-up and the Doc link.
---
 
## Mode 3 — Roster update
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
| Report type | Select: Project, Weekly roll-up |
| Project | Select (blank for roll-up) |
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