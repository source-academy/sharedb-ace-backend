# Instructions for AI agents

## Commands

Use the scripts in `package.json`. The repository uses Yarn 1 and Node 24 (`.node-version`); the whole server is `index.js`.

* Lint: `yarn lint` (ESLint with no warnings allowed, then `prettier --check`; passes). `yarn format` fixes both.
* Run: `yarn start` (listens on port 8080 unless set; the frontend points to it with `REACT_APP_SHAREDB_BACKEND_URL`).
* There are no tests. Check a change by running the server with a local frontend.

## Comments

* Write no comment by default. Add one only to say why: a constraint, a non-obvious decision, a workaround, an invariant, or a trap.
* Never say what the code already says. Never tell history: no issue or pull request numbers (a TODO is the exception, below), review findings, "used to" or "previously". That belongs in the commit message and the pull request.
* No commented-out code. Delete it; git remembers.
* A TODO links an issue: `TODO(#123): ...`. This is the one place for an issue number in a comment, because the link is what keeps the TODO from rotting.
* When you change or delete code, fix or delete the comments about it.
* To clean up existing comments, follow the guide <https://docs.sourceacademy.org/developer/comment-cleanup> (source: `app/developer/comment-cleanup.md` in the `docs` repository).
