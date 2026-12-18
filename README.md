# CareerForge AI

A responsive, local-first student career-planning MVP.

## Features
- Student profile and editable skills
- Six example entry-level career pathways
- Transparent skill-overlap scoring
- Missing-skill roadmap with interactive checklist
- Project ideas for portfolio development
- Browser-local profile persistence

## Run locally
No dependencies or API keys are required. Open `index.html` in a modern browser, or run:

```bash
python -m http.server 8000
```

Visit http://localhost:8000.

## Technology
HTML5, CSS3, vanilla JavaScript, browser localStorage.

## Limitations
This is a prototype using a small hand-authored role catalogue and deterministic keyword matching. It does not use an LLM, scrape job boards, verify live vacancies, estimate hiring probability, or guarantee employment. Validate role requirements against current job descriptions. Profile data remains in the browser.

## Hackathon integrity
Only claim features that are implemented and tested. Update the project as features evolve.


## Version 1.1 update
- Skill entries now accept proficiency labels: `beginner`, `intermediate`, or `advanced` (for example, `Python: intermediate, C: beginner`).
- Career-fit scores weight self-reported proficiency using a transparent rule-based formula.
- Saved profiles restore the structured skill and proficiency entries from browser localStorage.

### Scoring note
The displayed percentage is a heuristic coverage indicator based on the bundled role catalogue and self-reported proficiency. It is not a validated assessment, hiring probability, or guarantee of role suitability. Confirm skills with projects and current job descriptions.


## Version 1.2 update
- Added a job-description analyser that extracts matching terms from the bundled role-skill catalogue.
- Compares detected catalogue skills with the saved student profile and displays overlap and potential gaps.
- Skill profile entries support `Skill: beginner`, `Skill: intermediate`, or `Skill: advanced` syntax.

## Current limitations
The analyser is deterministic keyword matching against a small bundled catalogue. It is not an LLM-powered semantic parser and may miss synonyms, implicit requirements, or skills outside the catalogue. Treat its output as a first-pass checklist and manually review each job description.



## Version 1.3 update
- Fixed structured skill parsing so career matching and proficiency-weighted scoring use the same profile format.
- Added a working keyword-based job-description analyser for catalogue skills.
- Added pathway-specific learning links for Embedded Systems, VLSI, Software Engineering, Data & AI, Cloud & DevOps, and Cybersecurity.
- Learning links point to documentation, practice platforms, or learning sites; they are not represented as guaranteed certificates.

## Validation and limitations
- The updated JavaScript passed a syntax compilation check.
- This is not a full browser/device test. Test profile save/restore, pathway selection, career matching, job-description analysis, and each resource link in a browser before presenting it as fully validated.
- Career scores and job-description matches are heuristic keyword results from a small hand-authored catalogue. They are not semantic AI analysis, job-market data, or hiring predictions.



## Version 1.4 update
- Added a local progress tracker for learning and portfolio milestones.
- Users can add, complete, and delete milestones.
- Completion totals and percentage are calculated automatically.
- Milestones are stored in browser localStorage on the current device/browser.

## Progress tracker note
Progress is device/browser-local and is not synced to an account or cloud service. Clearing browser site data may remove saved milestones. The tracker records user-entered progress; it does not independently verify course completion or project quality.


## Version 1.5 update
- Added a career portfolio preview and Markdown export.
- The export includes the student's selected career direction, self-reported skills and proficiency levels, heuristic pathway-overlap results, and completed/in-progress milestones.
- The generated Markdown includes a reminder to add project evidence and to validate all claims before sharing.

## Portfolio export limitations
The portfolio is generated locally in the browser from user-entered data and local progress records. It does not verify credentials, project links, skills, or achievements. Review and edit the Markdown before using it in a resume, LinkedIn profile, or application.



## Automated validation
GitHub Actions runs on pushes to `main` and pull requests targeting `main`. The workflow checks that key application elements exist and that the inline JavaScript parses. This is a lightweight static check; it does not replace interactive browser testing or accessibility testing.
