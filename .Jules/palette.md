## 2026-01-31 - Empty Repository Initialization
**Learning:** The repository was completely empty. There was no existing interface to improve.
**Action:** Initialized the project with an accessible "Coming Soon" page (HTML + CSS) and basic configuration (`package.json`, `.gitignore`). This provides a foundation for future work and follows the principle of "Missing empty states with helpful guidance".

## 2026-02-01 - Focus Management in Dynamic Forms
**Learning:** When replacing a form with a success message dynamically, focus is lost if not managed.
**Action:** Implemented a pattern of moving focus to the success message (using `tabindex="-1"`) to ensure screen reader users are immediately aware of the outcome.
