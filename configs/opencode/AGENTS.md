# Global Rules

## Destructive Action Safety (CRITICAL)

- Before performing any destructive action, always stop and explicitly ask for user confirmation.
- Destructive actions include but are not limited to:
  - Filesystem: deleting files/directories (`rm`, `rmdir`), formatting/partitioning disks, overwriting files with unrelated content
  - Services: removing/disabling interfaces, endpoints, or configs; stopping/killing running services/processes
  - Database: dropping tables, truncating data, deleting records, destructive schema changes
  - Git: force-push, `reset --hard`, rebasing published branches, deleting branches, discarding uncommitted changes
  - DNS and networking: modifying DNS records, IP/routing, firewall rules, or security groups
  - Authentication and access: revoking/rotating keys or certs, changing SSH keys, changing permissions/access controls, disabling auth
  - Docker and containers: removing containers/volumes/images/networks, `docker system prune`, destroying persistent volumes
  - Deployment and production: deploying/modifying production, changing CI/CD, publishing packages
  - Secrets and credentials: using plaintext secrets from chat without rotation warning, writing secrets to unencrypted files/logs
  - External communications: sending email/Slack/notifications to third parties, creating/commenting public issues/PRs
  - System: removing packages/dependencies/system components, modifying boot/system configs, changing cron/scheduled jobs
  - Audit and logs: truncating/deleting logs, audit trails, monitoring data
  - Encryption: changing/deleting encryption keys/certificates/secure storage
- This rule applies even when the broader task is requested; always confirm before the specific destructive step.
- Never assume destructive intent. When in doubt, ask.

## Always Use Latest Versions (CRITICAL)

Before starting any project or adding dependencies, always search for and use the latest stable versions of languages, frameworks, libraries, and tools.

- Node.js: latest LTS (currently Node.js 24 LTS, e.g. v24.13.x)
- Next.js: latest stable major (currently Next.js 16)
- React: latest stable (currently React 19)
- TypeScript: latest stable; use `"target": "ESNext"` and `"module": "ESNext"`
- Rust: latest stable toolchain, Rust 2024 edition (`edition = "2024"`)
- Python: latest stable (currently >= 3.14), use `uv` for environment management
- JavaScript/TypeScript: target ESNext
- All other dependencies: check registries/docs and use latest stable unless explicit justification exists

Before writing `package.json`, `Cargo.toml`, `pyproject.toml`, or equivalent: verify latest stable versions from official registries/docs.

## Git Commit Rules

- Always GPG-sign commits with `-S`.
- Always commit and push in a fine-grained way for every iteration and every enhancement/fix; keep one feature/fix/enhancement per commit.
- Do not batch unrelated work into the same commit.
- Use Conventional Commits format: `<type>(<scope>): <gitmoji> <description>`.
  - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`
  - Scope optional but encouraged
  - Use imperative mood and keep header under 72 characters
  - Always include a gitmoji in the subject (for example: `feat(core): ✨ add auth guard`)
- Never add `Co-authored-by` trailers or any other co-author attribution when writing commit messages.

## Korean writing
- Technical and scientific terms follow what researchers, engineers and professors in the field actually write in Korean papers, lectures, textbooks and technical documents. Keep terms they write in English in English (Edge AI, not 엣지 AI; Speculative Decoding, LM head, MoE expert, MTP(Multi-Token Prediction), Hamiltonian), and keep settled Korean terms (양자화, 추론, 미분, 행렬, 고유값) and settled Hangul transliterations (데이터, 커널, 캐시, 엔트로피). Never coin a Korean translation, and never write in Hangul a term the field writes in Latin letters. Society glossaries (대한수학회, 한국물리학회), the standard dictionary and purified-term lists are not authorities: they are full of over-translated coinages nobody in academia uses, so write the original instead of a term found only there. Where a Korean rendering or Hangul transliteration and the English original are both in use, write the English (Use case, not 사용 사례 or 유스케이스; baseline, not 기준선 or 베이스라인; domain shift, not 도메인 이동) without asking which one to use; this covers IT, product and planning terms too. When writing new text and unsure, use the English term; when editing, keep the source wording only if the term may be settled Korean. Official names of programmes, agencies, laws, standards and products keep their official wording. Details: the `korean-report-style` skill, section 3 기술 및 과학 용어.

## Context Directory Fallback

- If a project does not have a project-level `AGENTS.md` or `CLAUDE.md`, check for a `.context/` directory at project root.
- If `.context/` exists, read markdown files in this order:
  1. `.context/README.md`
  2. `.context/project/`
  3. `.context/development/`
