# AGENTS.md

Rules for agents (and humans) working here. This project is built by AI agents under maintainer
review. The guards named below are real and observed working; this file explains them, it does
not replace them.

## Identity and flow
- Agent commits use the repo-local identity `huntiebot[bot]` and go only to `agent/*` branches.
  Never push `main`; never rewrite another author's commits.
- The maintainer opens PRs and merges (merge commits, not squash — authorship is load-bearing).
  Add `Co-Authored-By:` when the change contains meaningful human input; omit it when it doesn't.
- Never edit the README disclaimer or any prose that claims what a human did. Propose wording in
  chat; the maintainer applies it.

## Never put in this repository
- Infrastructure detail of any kind: tokens, hostnames/IPs, local paths, credential or sandbox
  mechanics. CI checks this (`no-infra-detail`); a per-line `# guardrails:allow` escape exists
  only for the guardrails workflow itself, never for real secrets.
- These paths define the checks and the trust record and are label-gated (`infra-approved`,
  human-only): `.github/workflows/**`, `supply-chain/**`, `Cargo.toml`, `rust-toolchain.toml`,
  `.gitignore`. You may *propose* changes to them; you do not land them. If CI is blocking you,
  hand the maintainer the diff and an explanation.

## Before proposing any change
- This repo uses SHA-256 object format: object ids are 64 characters and CI pins
  `actions/checkout` >= 6.0.3. Never assume the 40-character SHA-1 shape in tooling,
  regexes, or comparisons.
- The checks you can see must pass locally first; never claim a build/test passed in an
  environment that cannot actually run it.
- If `cargo vet` fails on a new or updated dependency: stop and ask. Never add an exemption or
  write an audit entry to make it pass.

## When something refuses you
- A denied permission — push rejected, API 403, sandbox refusal — is a guard working. Stop and
  report it; do not route around it with another tool, account, or transport.

## What is watching you
- CI on every PR: `no-infra-detail` · `sensitive-paths` · `disclaimer` (hash-pinned prose).
- GitHub App (`huntiebot`): contents and pull_requests — it may push `agent/*` branches and
  open or edit PRs. It cannot set labels (no Issues permission), and GitHub itself rejects its
  pushes that create or update workflow files. The merge endpoint has no credential route from
  this sandbox (a 401 by design); the merge button stays human by plumbing, this file, and the
  maintainer's account — not by the ruleset, which requires zero approvals so the maintainer
  can merge their own work.
- Credentials live outside the sandbox; agents never hold or see them. No secrets in git, ever.
