# Smart Campus Room Availability Checker — Practice Work #13

Team workflow practice (Git, issues, branches, pull requests, code review) on the
final code-based Smart Campus checker from Practice Work #12
(https://github.com/Nurches/smart-campus-pw12). AI-Driven Software Engineering, KBTU.

Fictional data only: one room (A101), three fictional bookings, no login, no personal data,
no database, no secrets.

## Project layout
| Path | Purpose |
|------|---------|
| `index.html` | page and responsive styles |
| `src/bookings.js` | fixed fictional room and bookings (frozen, read-only) |
| `src/validation.js` | input validation — AC1, AC2, AC6 |
| `src/availability.js` | availability decision — AC3, AC4, AC5 (pure, never mutates bookings) |
| `src/ui.js` | DOM layer, renders results with `textContent` only |
| `tests/run-tests.js` | dependency-free test runner with a fixed clock |
| `scripts/build.js` | builds a single-file demo into `dist/` (generated, not committed) |
| `docs/CONTRACT.md` | user story, acceptance criteria AC1–AC6, test inputs |

## Setup
Requirements: Node.js 18 or newer. No `npm install` is needed — the project has no dependencies.

```bash
git clone https://github.com/Nurches/smart-campus-pw13.git
cd smart-campus-pw13
```

Open the app: double-click `index.html` (or `open index.html` on macOS).

## Run the tests
```bash
TZ=Asia/Almaty node tests/run-tests.js
```
The runner uses a fixed clock (1 Dec 2026, 08:00 local time) so results are reproducible.
Exit code 0 means every test passed.

## Build the single-file demo (optional)
```bash
node scripts/build.js      # writes dist/index.html (ignored by Git)
```

## Workflow rules for this repository
- Every change starts with an issue that has acceptance criteria and an owner.
- Work happens on a branch (`fix/...`, `test/...`); nobody pushes directly to `main`.
- Changes reach `main` only through a pull request that links its issues, shows test
  evidence and is approved by a teammate other than the author.
- AI assistants may review a diff read-only; their findings are verified before use.
