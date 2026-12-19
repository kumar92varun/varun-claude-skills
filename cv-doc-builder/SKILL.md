---
name: "cv-doc-builder"
description: "Build a candidate CV in Google Docs from a copy of CS CV Master Template using Claude in Chrome, filling confirmed section-wise content. Use after cv-section-generator or when given section text."
---
 
# CV Doc Builder (Google Docs, Claude in Chrome)
 
Input: confirmed section text from `cv-section-generator` (or pasted by the user). Output: a finished Google Doc in the user's Drive.
 
## Setup
- Use the Claude in Chrome tools (`mcp__claude-device__chrome_*`) in the side-panel Chrome, with the user's Drive account (varun.kumar@crownstack.com, `authuser=2`). The user signs in themselves; never enter passwords.
- Open Google Drive in a new tab, find `CS CV Master Template`, right-click > Make a copy. NEVER edit the original template.
- Name the copy `<Candidate name> - <Designation>` (Header line 1 and line 2). If a previous attempt for the same candidate exists and the user asks to redo it, trash it (recoverable) after confirming, then re-copy.
- Candidate data is confidential: only type it into this doc.
 
## Template structure
Header ([name], [designation], "Crownstack Technologies"), OBJECTIVE, SUMMARY, TECHNICAL SKILLS (table, 4 rows x 2 cols to start), PROJECTS (Name:, Tech Stack:, Project Description:, Roles & Responsibilities:, one [point] bullet), EDUCATION & CERTIFICATION, ACHIEVEMENTS, WORK EXPERIENCE. The section rule lines sit under each heading. Keep the template's fonts and layout.
 
## Fill rules
- Objective: paragraph replaces [objective paragraph].
- Summary: bullets (not a paragraph) with bold lead-ins preserved.
- Technical Skills: bold first column (category), plain second column with `•` bullets. Skip the "Category | Skills" header row.
- Projects: keep the template labels bold (Name / Tech Stack / Project Description / Roles & Responsibilities) with plain values after them; bullets under Roles. Repeat the block per project.
- Education & Certification: bullet(s); bold degree name, plain years/CGPA. Add certification bullets if any.
- Achievements: leave the section empty if no data and tell the user (the heading is marked red, see 'Mark missing information in red').
- Mark missing information in red (so the user can find and fill it by hand): (a) any detail the CV did not give inside a section that otherwise has content (for example a project's Tech Stack) is typed as a short placeholder such as `Not specified in the CV` and ONLY that placeholder text is coloured red (the bold label before it, e.g. `Tech Stack:`, stays black); (b) a whole section with no data (e.g. ACHIEVEMENTS) has its heading text coloured red and is otherwise left empty. Never invent content to fill a gap. How: select just the text (click the line, Home, Right x number of label characters, shift+End; or Home then shift+End for a heading), click the text colour 'A' button in the toolbar (about x 741, y 77) to open the palette, click the bright red swatch (top-left area of the colour grid, second row, second swatch), then screenshot to confirm. Use text colour, not a highlighter background. List every red item in the final report.
- Work Experience: ONLY the top-level bullet per employer (company, dates, designation; bold company and designation). No sub-bullets, no location line.
- Bold from the section text must stay bold.
 
## Layout rules from the user
1. Never press Enter after a bullet (it indents). Put new lines ABOVE the next section heading instead (Return at the start of the heading, then Up).
2. If a section heading would be the last line of a page while its content starts on the next page, move the heading to the next page: put the cursor at the start of the heading and press Cmd+Return (page break) so heading and content start together.
3. Default bullet indent is too deep. After adding bullets, select the bullet paragraphs and drag the ruler's left-indent triangle (ruler y about 112, drag about 60px left, e.g. x 500 to 441) so the bullets align with the template's [point] bullet. Do this per bullet group. Do not use it on multi-level (nested) lists: it flattens levels.
4. Keep a blank line before each section heading that follows bullets.
 
## Google Docs behaviour learned (important)
- Docs is canvas-rendered: `get_page_text` is empty on the editor. To read the text back, open `https://docs.google.com/document/d/<id>/mobilebasic?authuser=2` in the same tab and use `get_page_text`, then return to the `/edit?authuser=2` URL. For layout, use screenshots; screenshot BEFORE clicking after any typing or scrolling, because the view scrolls unpredictably (long typing scrolls the page and later clicks land in the wrong place).
- Mac shortcuts (Cmd). Screenshot scale 0.6 maps to full coordinates by dividing by 0.6.
- Typing `• ` at the start of a line auto-converts to a list bullet; Enter continues the list. Type `• ` only on the first line of a bullet group.
- Tab inside a list indents the list, so it does not move between table cells there. Fill table column 1 with Tab, then fill column 2 by clicking each cell, bottom row first, so reflow does not shift the targets.
- Bold (Cmd+B) is a toggle and its state is unpredictable after Enter or Tab: toggle deliberately and check the B button state or the result. Do bolding of labels and values in small steps.
- When filling several paragraphs, work bottom-up and type short chunks; check with a screenshot after each batch.
- Undo (Cmd+Z, repeat) fixes misfires. Before any keystroke that edits text (Return, Delete, typing), screenshot and confirm the cursor is where you expect: a wrong click after the view scrolled has inserted blank bullets or text in the wrong section.
- Pressing Return at the end of a heading that has a rule moves the rule below the new content. Insert content above the NEXT heading, or if Work Experience is last, afterwards re-apply the heading's bottom border via Format > Paragraph styles > Borders and shading (Position bottom, 1pt) and delete any trailing empty paragraph carrying the rule.
 
## Proofread, then share with reviewers (after the whole CV is built)
1. Proofread the finished doc: read it back via the `mobilebasic` view and compare against the confirmed section text. Look for: typos and grammar, leftover template placeholders ([name], [point] etc.), missing or duplicated sections or bullets, wrong dates or names versus the confirmed text, any past-employer or institute names that must not appear (employers must read Crownstack Technologies / Company 1, 2, ...), stray double spaces or characters, bold/bullet formatting that differs from the fill rules, and layout slips seen in screenshots.
2. Known, user-approved deviations (red-marked missing information such as an empty ACHIEVEMENTS heading or a `Not specified in the CV` Tech Stack, and a table that splitting across pages as in the template) are mentioned in the report but do not block sharing. Red marks are intentional, so do not 'fix' them. Anything else found is a problem: fix it if it is clearly a typo or formatting slip, otherwise do NOT share, and tell the user what you found and ask.
3. If no problem is found, share the doc with exactly these three people: bharat@crownstack.com, deepika@crownstack.com, nikhil@crownstack.com. Use the standard Google Docs Share button (top right) in the editor. If a click on the button only shows a tooltip, use the find tool to get the button's ref and click that. Add the people ONE AT A TIME: type one full address (do not type all three in one go: fast typing created many broken partial chips), wait about 2 seconds, then CLICK the matching person in the suggestion list (the entry showing exactly that address; never a calendar-event suggestion), and repeat for the next address. If broken chips (red warning icon) appear, Cancel the dialog without sending and redo. Check the three chips (Bharat Gulati, Deepika Gupta, Nikhil Kumar) and that the role is Editor. Then UNTICK 'Notify people' (checkbox under the chips, about x 589, y 377): the main button must change from 'Send' to 'Share'; if it still says 'Send', do not click it. Click Share. Never send a notification email or message. Do not change General access (leave it Restricted) and do not add anyone else.
4. Verify: reopen Share and confirm all three show as Editor and nobody else was added (the top-right button now says 'Shared with 3 people'). If asked to redo the sharing, first remove the three via each person's role dropdown > Remove access > Save, then re-add as above. If the share cannot be completed, say so and do not retry by another route (no email, no link-sharing).
 
## Finish: report and wait
Share the doc link, then list: every red-marked item the user must fill by hand (e.g. a project's Tech Stack, an empty Achievements section), anything that differs from the usual look, skills that were added or removed, the proofread result (problems found, or none) and whether the doc was shared with the three reviewers (quietly, as Editors). Then wait for the user's feedback.