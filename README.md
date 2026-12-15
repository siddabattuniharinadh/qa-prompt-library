# QA Automation Prompt Library for Codex
A practical prompt collection for a QA Tester / QA Automation Engineer using Codex in VS Code for learning, coding, code review, debugging, test design, framework development, and interview preparation.

## How to use
1. Open this folder in VS Code.
2. Browse the category that matches your task.
3. Copy the prompt into Codex.
4. Replace placeholders such as `[CONCEPT NAME]`, `[PASTE REQUIREMENT]`, or `[DESCRIBE ERROR]`.
5. For code changes, ask Codex to inspect first. A direct request to implement or fix authorizes the focused changes needed for that task; review-only requests do not authorize edits. Ask before destructive, irreversible, or out-of-scope actions.
6. Review every change. Run relevant tests when appropriate, and report exactly what ran, what passed or failed, and what could not be run.

Optional context to include when it matters: language / framework and version, target environment, relevant file paths or logs, constraints, and the output format you want. Leave unknown details blank; do not invent them.

## Recommended default behaviour
- Model: use the model available in your current Codex setup; no specific model is required by this library.
- Reasoning: Medium for everyday learning and coding
- Reasoning: High for code reviews and complex debugging
- Reasoning: Extra High only for unusually complex architecture or investigation
- Reasoning: Light for small, straightforward changes

Availability and usage limits can vary by plan and product settings.

## Important safety habits
- Never paste passwords, API keys, access tokens, private certificates, or customer data into prompts.
- Ask Codex to explain before changing unfamiliar code.
- Review diffs before accepting changes.
- Do not allow destructive Git, deployment, database, or production operations without explicit approval.
- Ask Codex to report tests it could not run; never treat an unexecuted test as passed.

## Prompt categories
1. Learning & mentoring
2. Coding & programming
3. Code review & quality
4. Debugging & root-cause analysis
5. Test design
6. Selenium with Java
7. Playwright with JavaScript & TypeScript
8. API automation
9. Database testing
10. Framework development
11. Git, Maven & CI/CD
12. Documentation
13. Interview preparation
14. Advanced QA analysis

See `AGENTS.md` for reusable project-level instructions.

## Choosing a learning prompt
- Use **Personal Programming Mentor** for a guided learning path with prerequisite checks and an exercise.
- Use **Explain Any Programming Concept** for a structured explanation of one concept.
- Use **Learn Through Real-World Examples** to follow a concept through developer, QA, and automation scenarios.
- Use **Coach Me Without Giving the Answer Immediately** when you already have a specific problem and want hints before a solution.

`ALL-PROMPTS.md` is the combined convenience copy. The individual files are authoritative; after editing an individual prompt, update the combined copy to match.