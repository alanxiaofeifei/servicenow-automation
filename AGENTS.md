# servicenow-automation — contributor rules


## WSL migration candidate — 2026-10-06

Purpose: Human-reviewed ServiceNow draft workbench; no automatic production submission.

Root `AGENTS.md` is the migration entry. Existing governance and narrower directory rules remain binding; historical task/Goal text does not authorize resuming product work. One writer per logical repository. Only owned staging files may change in this phase; no source workspace/Profile, Default or OfficeCLI writes. No deployment, bot/gateway/cron/webhook startup, real messages, live ITSM actions or external writes. Parent Hermes owns exact-path staging, commits, private/public visibility verification, history scans and remote delivery. Never `git add .`, force-push, reset/clean or bulk-push refs.

Stack/locks: Electron desktop/TypeScript monorepo; pnpm@9.15.4; pnpm-lock.yaml and pnpm-workspace.yaml.
Key paths: apps/, packages/, scripts/, docs/
Data/environment: Only synthetic demo inputs. No browser auth, HAR, real tickets, employer data or Profile exports. private/.local excluded. Historical branches need parent secret/privacy scan before publication.
Profile: `none`. Handoff: `docs/status/phase-BH7-release-readiness-handoff-2026-06-07.md`.

Commands below are target setup references, **NOT_RUN** in this migration author stage unless the final parent report states a specific syntax result. Run start commands only later in an authorized isolated environment with restored test data.
- `pnpm install --frozen-lockfile` — install; evidence: package.json, pnpm-lock.yaml, pnpm-workspace.yaml; NOT_RUN.
- `pnpm dev` — start; evidence: package.json, apps; NOT_RUN.
- `pnpm test` — test; evidence: package.json, packages; NOT_RUN.
- `pnpm build` — build; evidence: package.json, apps; NOT_RUN.
- `pnpm typecheck` — test; evidence: package.json; NOT_RUN.

No new build/test command is invented where the repository lacks one. No network dependency install here. Syntax checks do not prove runtime recovery. Target status: TARGET_NOT_TESTED. Historical documents may contain old machine paths; they are context, not portable launch commands.

## 2026-10-06 additive safe-root migration contract
This delivery branch is migration/wsl-safe-snapshot-20261006, an independent root snapshot without old parent history. Exact SHA and current restore results are in the private migration index. Original histories/default branches/PRs/source scenes remain untouched. Only the documented synthetic test fixtures changed; no core functionality changes or scanner exemptions. No deployment/service activation/messages/credentials/Default/Profile runtime export. Historical status and source paths are not target verification or authority to resume old tasks. Read the existing handoff path docs/status/phase-BH7-release-readiness-handoff-2026-06-07.md.
Current reviewed source tree is text only; old historical media are not carried by this root. Existing public repo stays public; no Profiles/private memories/runtime data are included. Legacy residual-branch conditional was not triggered by the old fixture either; the new fixture genuinely tests credential redaction/no-echo. Residual-detector coverage remains a known existing test limitation, not a passed migration assertion.
