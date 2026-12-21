# Changelog

## 0.9.1

- Moved the Superpowers pin from v7.0.2 to v7.1.0 (`522986dabe61`), in both the Claude and Codex catalogues. In this release, `brainstorming` asks fewer questions and lets small fixes skip the design document and plan once the person approves the change shown to them. `subagent-driven-development` and `executing-plans` start a new branch when run from `main` or `master`. `finishing-a-development-branch` asks before removing a worktree with uncommitted files. `diagnosing-superpowers` now scrubs private details from GitHub issue drafts and keeps search terms generic. The session-start hook can now run under `sh`. No new network calls or data sharing were found in the diff. The upstream diff must be reviewed by a team member before this is merged.
- Closes the "Upstream skill updates available" issue (#19).

## 0.9.0

- `coordinate-preview-branches` now covers testing and pushing on a preview branch. It says to open a draft and push as soon as the build passes, to add a couple of tests that show the feature works and does not crash, to run only those tests with a filter rather than the full suite, and to leave the pull request as a draft unless the person asks to mark it ready.

## 0.8.0

- Added `coordinate-preview-branches`, for agents working on an Ivo Coordinate pull request with the `preview` label. Previews share the staging database, so it forbids schema changes and code that seeds data. It says to use the data already on staging, and where something new must be faked, to fake it in the service: hard-coded, then in memory, then in `IDistributedCache` with a per-preview key prefix. It also covers synthetic data, no new sends or jobs, using the existing components, and listing what is faked in the pull request.
- Updated the copy of `grilling` to `1fffdf0c54d9`. Two one-line changes: it no longer tells the agent to keep asking questions while a sub-agent looks up facts, and a session is only done once every fact has been looked up. `grill-me` is unchanged upstream. Closes the "Upstream skill updates available" issue (#16).

## 0.7.0

- Added `assuric-documents`, basic guidance for editing our documents in Assuric: check the documents that refer to a changed or deleted document, keep them consistent, and say each thing in one document only.
- `grill-me` is no longer treated as an unmodified copy. It was changed to let AI tools load it without being asked (`disable-model-invocation: false`), which failed the copied-skill check. It is now removed from `external-skills.lock.json`, so we maintain it ourselves and it will not be updated from upstream. Its Codex setting now matches (`allow_implicit_invocation: true`). The licence notice is updated. The check that copied skills are unmodified is unchanged.

## 0.6.3

- Moved the Superpowers pin from v7.0.1 to v7.0.2 (`22f0b463e7a5`), in both the Claude and Codex catalogues. This release changes `brainstorming` so it asks fewer questions, asks why first and offers options with a recommendation. It removes child processes from the session-start hook, adds a PowerShell form of the hook command, makes the subagent-driven-development and executing-plans helper scripts stop when run outside a git repository, and moves test scenarios out of `systematic-debugging`. No new network calls or data sharing were found in the diff. The upstream diff must be reviewed by a team member before this is merged.
- Updated the copy of `grilling` to `4ae2317ddb22`. The only change is one line asking that sub-agents used to find facts start with a fresh context window. `grill-me` is unchanged upstream.
- Closes the "Upstream skill updates available" issue (#13).

## 0.6.2

- Moved the Superpowers pin from v7.0.0 to v7.0.1 (`2ce8aa15d05b`), in both the Claude and Codex catalogues. This release changes how `brainstorming` opens (it reads project context before asking questions), moves detail from `subagent-driven-development` and `writing-skills` into `references/` files, shortens `executing-plans`, and updates upstream contribution templates. Hooks and scripts are unchanged. Closes the "Upstream skill updates available" issue (#11).

## 0.6.1

- Moved the Superpowers pin from v6.4.2 to v7.0.0 (`bb92a7774141`), in both the Claude and Codex catalogues. This release rebuilds `brainstorming`, hardens the session-start hook and fixes smaller bugs. The upstream diff must be reviewed by a team member before this is merged.
- Updated the copy of `grilling` to `49dd158d1076`. The only change is one line asking that each question is worded so "yes" accepts the recommended answer. `grill-me` is unchanged upstream.

## 0.6.0

- Added `improve-dotnet-architecture`, a periodic architecture health check for C# codebases. It publishes a ranked report of structural improvements and helps design the one chosen. The method is adapted from Matt Pocock's `improve-codebase-architecture`, with guidance from Mark Seemann and Microsoft Learn.

## 0.5.1

- Moved the Superpowers pin from v6.4.1 to v6.4.2 (`8ca22dba9a94`), in both the Claude and Codex catalogues. The upstream diff must be reviewed before this is merged.

## 0.5.0

- Added `product-design-prototyping`, for thinking through and building Ivo Health prototype changes in Lovable.

## 0.4.0

- Added Codex plugin manifests (`.agents/plugins/marketplace.json` and `plugins/ivo-health/.codex-plugin/plugin.json`) so Codex and ChatGPT can read the same skills. Superpowers is listed there as a git url pinned to the same commit as the Claude catalogue.

## 0.3.0

- Added `patient-data-protection`, `nhs-writing-style` and `clinical-safety`.

## 0.2.0

- Added unmodified copies of `grill-me` and `grilling` from `mattpocock/skills` at `c55ee46`.

## 0.1.0

- Set up the marketplace, with Superpowers pinned at v6.4.1.
