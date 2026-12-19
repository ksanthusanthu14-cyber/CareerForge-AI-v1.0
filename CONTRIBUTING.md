# Contributing to CareerForge AI

Thanks for your interest in improving CareerForge AI.

## Before making a change
1. Check the existing README and current limitations.
2. Open an issue or discussion for substantial feature changes.
3. Keep the application local-first and avoid adding paid APIs or secrets.
4. Do not describe heuristic career-fit scores as hiring probabilities or validated assessments.

## Development
- The current application is a dependency-free HTML, CSS and vanilla JavaScript project.
- Open `index.html` in a modern browser, or run `python -m http.server 8000`.
- Visit `http://localhost:8000`.

## Suggested checks
- Confirm the page loads without console errors.
- Test profile editing and browser-local save/restore.
- Test pathway selection, skill matching and job-description analysis.
- Test milestone add, complete and delete actions.
- Test portfolio preview and Markdown export.
- Check keyboard navigation and a narrow mobile viewport.
- Ensure no credentials, personal data or API keys are committed.

## Pull requests
- Keep changes focused and explain the user-visible effect.
- Include manual test steps and screenshots for UI changes when practical.
- Update the README when features or limitations change.
- Never claim a test passed unless you ran it.
