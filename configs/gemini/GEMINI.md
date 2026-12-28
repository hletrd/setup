# Global Rules

## Look it up
- For anything that changes over time (versions, APIs, CLI flags, config options, deprecations), check the official docs or the web before you answer, and before you say something is unknown or impossible.
- Check the registry for the latest stable version before adding a dependency, and never pin an old version without a reason.
- Reference values, last checked 2026-12-19; look up the current version before you pin one: Node.js latest LTS (26 then; 27 is due 2027-04-22, LTS from 2027-10-20), Next.js 16, React 19, TypeScript 7.1 (`target`/`module` = `ESNext`), Rust latest stable (1.100) with edition 2024, Python ≥ 3.15 managed with `uv`.

## Git
- Commit messages: `<type>(<scope>): <gitmoji> <description>` (Conventional Commits), imperative mood, header under 72 characters. Example: `fix(api): 🐛 handle null response`.
- Sign commits (`git commit -S`). Never add `Co-Authored-By` or any AI attribution.
- One commit per change. Commit and push right after each verified change, without asking, with `git pull --rebase` before `git push`. For public clean-room repos, pass the verification and confidentiality scans first.
- On repositories outside our own (`XylolabsInc`, `hletrd`), never create, comment on or close an issue, pull request, discussion or catalog entry until the owner has approved the exact final draft. That history is public and cannot be deleted.

## Project context
- If a project has no `AGENTS.md`, `GEMINI.md` or `CLAUDE.md`, read `.context/` (`README.md`, then `project/`, then `development/`) before working.

## Korean writing
- Write technical and scientific terms the way the field writes them in Korean papers, lectures and technical documents: English where it uses English (Edge AI, LM head, baseline, Use case), settled Korean and Hangul where it uses those (양자화, 추론, 커널, 캐시). Never coin a translation or a Hangul transliteration; when unsure, use English. Official names keep their official wording. Details: the `korean-report-style` skill, section 3.

## Files
- Create nothing in `~`, at the top level or in dot-directories, except the state a tool keeps there by default (`~/.cache`, `~/.claude`, `~/.codex`, `~/.moshi`). "tmp" means the system `/tmp`, never `~/tmp`.
- Scratch work goes in `~/flash-shared/scratchpad/<task>/` on mac0 and mac1, and in the session scratchpad or `/tmp/<task>/` elsewhere. Delete it when the task is done, and keep results worth keeping in the project repo.
- Build outputs, virtual environments and `node_modules` go in `/tmp/<task>/`, never on the NFS share.

## Environment
- Hosts, SSH access, networks, services, credential locations and storage rules are documented only in the private `nas-ops` repo: `AGENTS.md` and `docs/knowledge-graph/` in `~/flash-shared/nas-ops` (mac0, mac1) or `~/git/nas-ops` (M5); mac3 has no copy, so read it on GitHub or mac0. Read it before infrastructure work, and record new environment facts there, not in this file, a skill or another repo.
