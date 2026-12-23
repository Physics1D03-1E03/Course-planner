# Dr. Corrigan Physics Course Planner

Site: https://physics1d03-1e03.github.io/Course-planner/ (links to both planners).
- First year (1E03/1D03): https://physics1d03-1e03.github.io/Course-planner/first-year/ (pick a course in the header menu, or use `?course=<id>`)
- PHYSICS 3D03: https://physics1d03-1e03.github.io/Course-planner/3d03/

Old URLs (`/?course=…`, `/3d03.html`, `student/<id>.html`) redirect to the new ones.

## How it works
- **Plans** are plain JSON in `plans/<id>.json` (`1E03-W27`, `1D03-F27`, `3D03-W27`). They can be edited directly in git; the site picks up changes on the next load (GitHub Pages takes about a minute to update).
- **Master view** (`first-year/index.html`, `3d03/index.html`) sits behind a password screen. The password is checked by decrypting `plans/_token.enc.json`, which holds the GitHub publish token. The plan files themselves are public in this repo.
- **Editing in the browser**: edits stay in your browser until you click **Publish**, which commits `plans/<id>.json`. Anyone with the password can publish. If the file on GitHub changed since you loaded it (e.g. a git edit), Publish asks before overwriting.
- **Student page**: `?course=<id>&view=student` (or `student/<id>.html`, which redirects there). It reads the latest plan JSON on every load, with no password. Link or embed it in Avenue.

## Courses
Listed in the `COURSES` array near the top of the script in `first-year/index.html`.

**PHYSICS 3D03 (W27)** has its own single-section agenda planner, `3d03/index.html` (sessions by date, deliverables with type and submission venue). Plan: `plans/3D03-W27.agenda.json`. Student view: `3d03/?view=student` (`student/3D03-W27.html` redirects there). Same password and token as the other courses.

## GitHub token
A fine-grained token (resource owner Physics1D03-1E03, repository `Course-planner` only, Contents: read and write). It is entered once (File → GitHub token…, then Publish) and saved encrypted with the plan password. When it expires, regenerate it on GitHub and enter it the same way.
