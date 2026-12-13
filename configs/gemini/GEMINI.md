# Global Rules

## Verify, don't recall
- For anything that changes over time (versions, APIs, CLI flags, config options, deprecations), look it up first in the official docs or with a web search. Use a docs skill or MCP server if one is available.
- Never answer "I don't know" or "not possible" without trying to look it up.

## Latest versions
- Check registries for the latest stable version before adding a dependency, and never pin old versions without a reason.
- Baselines (checked 2026-09-24): Node.js latest LTS (24 now, 26 from 2026-10-28), Next.js 16, React 19, TypeScript 7.0 (`target`/`module` = `ESNext`), Rust latest stable (1.98) with edition 2024, Python ≥ 3.14 managed with `uv` (3.15 is due 2026-10-01).

## Git
- Commit messages: `<type>(<scope>): <gitmoji> <description>` (Conventional Commits), imperative mood, header under 72 characters.
  Example: `fix(api): 🐛 handle null response`.
- Always sign commits (`git commit -S`). Never add `Co-Authored-By` or any AI attribution.
- One commit per change. Commit and push right after each verified change, with `git pull --rebase` before `git push`. Do not leave finished, verified changes sitting unpushed locally; for public clean-room repos, run the required verification and confidentiality/scan gates and push immediately once they pass.
- **External issues and PRs are irreversible:** NEVER create, open, comment on, close, or submit GitHub Issues, Pull Requests, Discussions, or external public catalog/forum entries on repositories outside our own (`XylolabsInc`/`hletrd`) without explicit owner approval on the exact final draft first (external issues and PRs leave permanent public history that non-admins cannot delete).

## Project context
- If a project has no `AGENTS.md`, `GEMINI.md`, or `CLAUDE.md`, read `.context/` (`README.md`, then `project/`, then `development/`) before working.

## Korean writing
- Technical and scientific terms follow what researchers, engineers and professors in the field actually write in Korean papers, lectures, textbooks and technical documents. Keep terms they write in English in English (Edge AI, not 엣지 AI; Speculative Decoding, LM head, MoE expert, MTP(Multi-Token Prediction), Hamiltonian), and keep settled Korean terms (양자화, 추론, 미분, 행렬, 고유값) and settled Hangul transliterations (데이터, 커널, 캐시, 엔트로피). Never coin a Korean translation, and never write in Hangul a term the field writes in Latin letters. Society glossaries (대한수학회, 한국물리학회), the standard dictionary and purified-term lists are not authorities: they are full of over-translated coinages nobody in academia uses, so write the original instead of a term found only there. Where a Korean rendering or Hangul transliteration and the English original are both in use, write the English (Use case, not 사용 사례 or 유스케이스; baseline, not 기준선 or 베이스라인; domain shift, not 도메인 이동) without asking which one to use; this covers IT, product and planning terms too. When writing new text and unsure, use the English term; when editing, keep the source wording only if the term may be settled Korean. Official names of programmes, agencies, laws, standards and products keep their official wording. Details: the `korean-report-style` skill, section 3 기술 및 과학 용어.

## Files and scratch space
- Never create files or directories in `~`, at the top level or inside dot-directories: no clones, worktrees, benchmarks, build targets, logs, downloads, backups or one-off scripts. That includes `~/tmp`, `~/scratch` and `~/work`: "tmp" always means the system `/tmp` (`/private/tmp` on macOS), never a folder in `~`. Tools may keep only the state they write by default (`~/.cache`, `~/.cargo/registry`, `~/.claude`, `~/.codex`).
- Scratch work (notes, one-off scripts, intermediate results, throwaway clones) goes in its own per-task or per-team subfolder, never in `~` or a repo root: `~/flash-shared/scratchpad/<task>/` on mac0 and mac1, which replaces the session scratchpad there; the session scratchpad or `/tmp/<task>/` on other hosts.
- Build outputs, virtual environments and `node_modules` go in `/tmp/<task>/` (cleared at reboot), never in `~` and never on the NFS share. Heavy datasets and model weights stay on the H200 or the NAS.
- Keep results worth keeping in the project repo or a project folder on the share. Delete your scratch directory when the task is done.

## Infrastructure
- Infrastructure work (NAS, Proxmox, VMs, network, Docker, TLS, monitoring, Macs) follows the `nas-ops` repo (`~/flash-shared/nas-ops` on mac0 and mac1; `CLAUDE.md`, `GEMINI.md`, and `docs/knowledge-graph/`).
- SSH: `mac0`/`macmini-0` (172.30.61.1), `mac1`/`macmini-1` (172.30.62.1), `mac3`/`macmini-3` (Tailscale 100.115.57.92), `m5` (Tailscale 100.119.186.85). User `hletrd`, key `~/.ssh/hletrd-mac.pem`.
