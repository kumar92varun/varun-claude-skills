---
name: "cv-section-generator"
description: "Read an attached candidate CV and produce Crownstack-format section-wise CV content, with optional skills added or removed. Use when asked to process, analyze or reformat a CV."
---
 
# CV Section Generator (Crownstack template)
 
Replaces the NotebookLM "CS CV Generator" notebook. Reads one candidate CV and returns the CV one section at a time in the Crownstack format. The Google Doc is built afterwards by the `cv-doc-builder` skill.
 
## Input
- The CV must be attached in chat (PDF or DOCX). Read it fully with the file tools. If no file is attached, ask for it.
- Candidate CV content is confidential PII: never put it in web searches, never send it anywhere except tools the user named, never save it to memory.
 
## Step 0: ask before generating (every CV)
Ask, in one short message:
1. Any skills to ADD or REMOVE for this CV? (the user can say none)
2. The designation for Header line 2. Propose one based on the CV (current or target role, as written) and let the user confirm.
 
## Skill add/remove rules
- ADD: the user's request overrides the strict-grounding rule. Blend the added skill into every section where it fits naturally: Objective, Summary bullet(s), Technical Skills table (right category, or a new category), Project bullets and Tech Stack, and the skills wording of Work Experience only if it fits. Do not invent metrics, employers or dates for it.
- REMOVE: delete the skill everywhere: objective, summary, skills table, project tech stacks and bullets. Reword sentences so they still read cleanly.
- Accept add/remove changes at ANY later point. When one arrives mid-way, re-blend it into sections already shown and re-show those sections.
- After the last section, list the skills that were added or removed so the user can verify.
 
## Delivery: one section at a time
Show one section, then wait for the user's confirmation or edits before the next ("move on", "next section" also advance). End each section with a one-line prompt asking if it looks good.
 
Sections, in order:
1. Header Block: line 1 candidate name; line 2 designation (confirmed in Step 0); line 3 `Crownstack Technologies`.
2. OBJECTIVE: one paragraph including the full-stack tech summary.
3. SUMMARY: about 8 short, high-impact bullets, each a bold lead-in then plain text. Use **bold** markers for the lead-in.
4. TECHNICAL SKILLS: 2-column table, Category (bold) | Skills with explicit bullets (•). Skip a header row.
5. PROJECTS: for each project: Product Name, Tech Stack, Project Description (1-2 sentences), Role & Responsibility with bullets.
6. EDUCATIONAL QUALIFICATIONS: degree name, years, and CGPA/% only. NEVER include institute, college, school, university name or coursework. Example: `B.Tech in Computer Science and Engineering (Jul 2019 – Jul 2023) | CGPA: 7.5 / 10`.
7. CERTIFICATIONS: omit the whole section (say so in one line) if the CV lists none.
8. WORK EXPERIENCE: top-level lines only, NO nested or detail bullets. One line per employer: `Company (Mon YYYY – Mon YYYY/Present) as Designation`. Company naming: the present/current employer becomes `Crownstack Technologies`; past employers become `Company 1`, `Company 2`, ... in order; designation exactly as in the CV.
 
## Global rules
- Strict grounding: never invent facts, numbers, dates or proper nouns that are not in the source CV (except skills the user explicitly asked to add).
- Omit empty sections (GitHub repos, blogs, awards, certifications) when the CV has no data. If ACHIEVEMENTS has no data, say so at the end so the user knows the doc heading will be empty.
- Clean text only: no citation numbers, reference markers or links, so the user can copy-paste without cleanup.
- Keep bold exactly where intended (Summary lead-ins, Skills categories, name/designation lines) and show it with markdown bold.
- Formatting of the final document (fonts, margins, layout) follows the CS CV Master Template as-is; do not impose a font spec.
 
## Hand-off
When all sections are confirmed, offer to build the Google Doc with the `cv-doc-builder` skill, passing the final confirmed text.