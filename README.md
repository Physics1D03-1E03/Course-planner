# Dr. Corrigan Physics Course Planner

Site: https://physics1d03-1e03.github.io/Course-planner/ (pick a course in the header menu, or use `?course=<id>`).

## How it works
- **Master plan** (`index.html`): needs the plan password to view or edit. Each course's plan is stored in this repo as `plans/<id>.enc.json`, encrypted (AES-GCM, key from the password via PBKDF2). Without the password the file is unreadable.
- **Editing**: edits are kept in your browser until you click **Publish**. Publishing commits the encrypted plan and regenerates the student page. The GitHub token is entered once and saved in the repo encrypted with the plan password (`plans/_token.enc.json`), so anyone with the password can publish.
- **Student page**: `student/<id>.html`, e.g. https://physics1d03-1e03.github.io/Course-planner/student/1E03-W27.html. Every publish overwrites it, so a link or embed in Avenue always shows the latest version (allow a few minutes for GitHub Pages to update).

## Courses
Listed in the `COURSES` array near the top of the script in `index.html`. `seed` is an unencrypted JSON used only until a course is first published; delete it from `plans/` after that.

## GitHub token (one-time)
GitHub → Settings → Developer settings → Fine-grained personal access tokens → Generate new token.
Resource owner: Physics1D03-1E03. Repository access: only `Course-planner`. Permissions: Contents → Read and write.
Paste it when the planner first asks (or via File → GitHub token…, then Publish). When it expires, regenerate it on GitHub and paste the new one the same way.
