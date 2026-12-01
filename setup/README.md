# Human setup (one-time, per target repository)

The framework is Markdown-only: agents follow skills and rules, but nothing inside Devin hard-blocks them except the
prefix-matching deny rules in `.devin/config.json`. **The steps below are the real enforcement** - do them before
letting agents work on a repository. They require repository admin rights and are never done by agents.

## 1. Install the framework
Copy `.devin/`, `setup/`, `AGENTS.md`, the `.gitignore` entries and `docs/` into the repository root and commit.

## 2. GitHub rulesets (Settings > Rules > Rulesets, or `gh api`)
Create these rulesets:

| Ruleset | Target | Rules |
|---|---|---|
| `sdlc-protect-base` | `main` (and `develop`, `release/**` if used) | Restrict deletions; Block force pushes; Require linear history; Require signed commits; Require a pull request (1+ approval, **require review from Code Owners**, dismiss stale approvals, require approval of the most recent push, resolve conversations, allowed merge method: squash); Require status checks to pass, up to date: `build`, `quality`, `security`, `api-compat` |
| `sdlc-feature-no-rewrite` | `feature/**` | Block force pushes |
| `sdlc-feature-only` (recommended) | all branches **except** `feature/**` and the base branches; bypass: repository admins | Restrict creations, updates, deletions - so the bot can only push `feature/*` |
| `sdlc-checkpoint-tags` | tags `feat-*/**` | Restrict updates and deletions, block force pushes |

Example with the GitHub CLI (run as an admin, adjust names):
```bash
gh api -X POST repos/<org>/<repo>/rulesets --input ruleset-protect-base.json
```
with `ruleset-protect-base.json`:
```json
{
  "name": "sdlc-protect-base", "target": "branch", "enforcement": "active",
  "conditions": { "ref_name": { "include": ["refs/heads/main"], "exclude": [] } },
  "rules": [
    { "type": "deletion" }, { "type": "non_fast_forward" }, { "type": "required_linear_history" },
    { "type": "required_signatures" },
    { "type": "pull_request", "parameters": { "required_approving_review_count": 1, "require_code_owner_review": true,
      "dismiss_stale_reviews_on_push": true, "require_last_push_approval": true,
      "required_review_thread_resolution": true, "allowed_merge_methods": ["squash"] } },
    { "type": "required_status_checks", "parameters": { "strict_required_status_checks_policy": true,
      "required_status_checks": [ { "context": "build" }, { "context": "quality" }, { "context": "security" }, { "context": "api-compat" } ] } }
  ]
}
```
Also: squash merge only, secret scanning + push protection on, Dependabot alerts on.

## 3. Bot identity (signed, attributable agent commits)
Create a bot GitHub account with a fine-grained token limited to this repository (Contents: read/write, Pull requests:
read/write; **no admin**), then in the repository:
```bash
ssh-keygen -t ed25519 -f ~/.ssh/sdlc_bot_signing -C "sdlc-bot"
git config --local user.name  "sdlc-bot"
git config --local user.email "sdlc-bot@<your-domain>"
git config --local gpg.format ssh
git config --local user.signingkey ~/.ssh/sdlc_bot_signing.pub
git config --local commit.gpgsign true
git config --local tag.gpgsign true
git config --local core.hooksPath .githooks        # after FEAT-000 installed .githooks/pre-commit
gh auth login                                       # as the bot account
```
Add the public key to the bot account as a **Signing key**. Never use production credentials anywhere in this environment;
databases are reached only through Testcontainers.

## 4. Network allowlist (optional, recommended)
Merge `setup/sandbox-user-config.json` into your **user** config (`%APPDATA%\devin\config.json` or
`~/.config/devin/config.json`) and start Devin with `devin --sandbox` (Maven repositories + GitHub only).

## 5. Dependency approvals
Agents stop with `NEEDS_DEPENDENCY` instead of adding unapproved dependencies. Approve by adding a row to
`docs/sdlc/approvals/dependencies.md` (protected by CODEOWNERS):
```
| groupId:artifactId | version | reason | approved by | date |
|---|---|---|---|---|
| com.diffplug.spotless:spotless-maven-plugin | 2.43.0 | format gate | jdoe | 2026-12-01 |
```
Before FEAT-000 runs, approve the quality plugins listed in `.devin/templates/maven/quality-plugins.xml`
(Spotless, Checkstyle + engine, PMD, SpotBugs + FindSecBugs, JaCoCo, PIT + JUnit 5 plugin, OWASP Dependency-Check,
CycloneDX, license-maven-plugin, ArchUnit) after checking their current versions.

## 6. CI secrets
`NVD_API_KEY` (OWASP Dependency-Check). Pin third-party actions and Docker images in `.github/workflows/ci.yml` to
commit SHAs / digests.

## 7. CODEOWNERS
After FEAT-000 installs `.github/CODEOWNERS`, replace the placeholder teams. Owners must review `.devin/`, `.github/`,
`config/quality/`, migrations, security code, `pom.xml`, requirements and approvals.

## 8. Rename
If the GitHub repository is still named `SLDC`, rename it to `SDLC` (Settings > General > Repository name).
