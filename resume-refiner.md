---
name: "Resume refiner"
description: Assess the job description, tailor a copy of the master resume to that listing, proofread the result, and generate a styled PDF. Use alongside job_application_submissions, which governs posting verification, screening answers, and submission approval.
---

## What this Does
The live job posting (verify it is still open, with location/remote eligibility, schedule, pay, and closing date, before tailoring to it).
The master resume: ~/workspace/goals/new-job-and-python-ai-skills/files/master-resume.md. Read it fresh each time; never tailor from memory or from an older tailored copy.
The contact set currently approved for applications (name, city/state/ZIP, phone, email). Confirm it against the goal file before generating; if sources disagree, ask once and apply the answer everywhere.
Tailor, do not inflate
Work on a copy named for the role/company (e.g. resume-<company>.md in the goal's files/ folder). Never edit the master resume during tailoring.
Reorder and re-emphasize existing experience to match the listing's requirements; mirror the listing's keywords only where the underlying experience is real.
Every claim must trace to the master resume or something the user has stated. Never invent a certification, title, duty, date, or metric.
Keep unpaid work and internships labeled unpaid. Frame hobby/personal project experience as personal, not as a job. Separate hands-on experience, paid experience, and experience in the exact role.
Cut material that does not serve this listing before adding anything; a tailored resume is shorter and more specific than the master, not longer.
If the listing requires something the user does not have, say so in the report instead of papering over it in the resume.
Proofread
Check grammar, spelling, punctuation, tense consistency (past tense for past roles, present for current), and parallel structure in bullet points.
Check dates, titles, and employer names against the master resume character for character.
Check the contact set appears exactly once and matches the approved set.
Generate and verify the PDF
Produce a clean, consistently styled PDF next to the tailored Markdown (same basename, .pdf). Include section titles that match the ones employers scan for. PDF tooling lives in venv ~/workspace/.venv-pdf; system pip is externally managed.
Verify the PDF by extracting its text, not by trusting the source: search the extraction for escaped entities (&amp), glued words where a separator dropped out, broken dates, and the exact contact set. 
Review and revise any section that feels weak.
Call it verified only after that check passes.
Keep layout to one page unless the master genuinely needs two; no orphaned headings at a page break.
Report
Show the user what changed from the master (summary line, reordered sections, cut/added bullets) and any requirement gap the resume cannot honestly cover.
Deliver the PDF as an attachment/link in the same message. Submission still needs the user's approval per job_application_submissions; tailoring alone never submits anything.
