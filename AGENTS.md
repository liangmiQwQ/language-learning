# Working in this repository

- This repository contains reusable learning skills, not learner data. Keep profiles, event history, generated PDFs, answers and personal paths outside the checkout.
- `skills/` contains the canonical learning skills. The `liangmiQwQ/skills` repository distributes managed copies. Edit the source here.
- Update the relevant reference when changing an event contract or teaching workflow. Generated materials and self-reports must never count as assessed exercises.
- For spoken English reviews, follow [english-shadowing](skills/english-shadowing/SKILL.md). Prioritize sentence flow and report the analysis before editing or saving. Keep session records and review clips under `english-shadowing/default/sessions/` in the private learning home.
- Keep the private record helper in JavaScript on Node.js 22+ with built-in modules so the installed skill runs without a package install. Run `node scripts/check.mjs` and `node --test` for changes.
- Use Conventional Commits. Do not create a git worktree unless the user asks. Before branching from the default branch, require a clean checkout, switch to the default branch and pull.
