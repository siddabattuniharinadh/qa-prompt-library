# Fix a Bug Safely

Fix this issue: [DESCRIBE BUG].

Before editing:
- Inspect the relevant implementation and tests.
- Confirm the root cause and affected components.
- Identify regression risks.
- Propose the smallest change.

Once the root cause is established and this prompt has been used to request a fix:
- Change only necessary files.
- Follow existing conventions.
- Add or update focused tests.
- Run relevant tests when appropriate and allowed; report exact commands and results, and identify checks not run.
- Review the final diff for unintended changes.

Do not claim success if tests were not run. Ask before destructive, irreversible, production-impacting, or out-of-scope actions. Do not commit, push, or deploy.
