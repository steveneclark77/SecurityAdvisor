# Dependency updates

SecurityAdvisor waits at least five days (120 hours) after publication before introducing or upgrading a third-party release. This gives other projects time to discover malicious releases or regressions; elapsed time is not proof of safety. The policy covers production, development and test packages, direct and newly selected transitive versions, container images and GitHub Actions references. It does not change existing pinned dependencies.

## Renovate configuration and activation

`renovate.json` configures:

- `minimumReleaseAge: "5 days"`: delay supported version updates. A runner's additional safety buffer or schedule may delay them further.
- `minimumReleaseAgeBehaviour: "timestamp-required"`: versions with no supported publication timestamp remain blocked.
- `internalChecksFilter: "strict"`: do not propose a younger version just because every available version is still waiting.
- A Dependency Dashboard to show pending/suppressed updates, with automatic merging disabled.
- Installation scripts disabled for supported lockfile managers and standalone lockfile-maintenance PRs disabled. Ordinary dependency updates can still regenerate lockfiles.
- Renovate's expedited `vulnerabilityAlerts` fix-PR path disabled because its default configuration bypasses the release-age delay. This does not disable GitHub Dependabot alerts, CodeQL, 0-security scanning, or ordinary Renovate updates to security-fixed versions after the waiting period.

After merging this configuration, enable the [Mend Renovate GitHub App](https://github.com/apps/renovate) for `steveneclark77/SecurityAdvisor` if it is not already enabled. Select this repository in the app's installation settings. Review any onboarding PR rather than replacing this configuration with a less restrictive preset. Check the Dependency Dashboard and Renovate logs to confirm the configuration is loaded. Merely committing the file does not install or schedule a Renovate runner.

The bot configuration applies where Renovate's datasource supports release timestamps. Missing timestamps intentionally block an update. It does not enforce arbitrary manual edits, moving tags, republished artifacts, or every transitive version chosen by a package manager during lockfile regeneration. It does not replace integrity checks, vulnerability scanning or review. There is no new registry-age CI gate in this change.

## Review procedure and exceptions

For each newly introduced direct/transitive version, record its package/version, official publication timestamp, evidence URL and age at verification in the PR. Use the registry's version publication time, not the bot PR creation time or a guessed commit date. Review the lockfile diff and preserve exact pins and existing installation-script restrictions. Run the full applicable tests and keep the update separate from feature work.

If a release is younger than 120 hours or its timestamp cannot be verified, leave the update blocked. For an urgent vulnerability fix, explain the risk of waiting and request explicit approval for the specific package/version. Record approval and rationale in the PR before making the exceptional update. Do not enable a permanent bypass, lower the global waiting period, or merge automatically.

The repository rule is in `AGENTS.md` and applies to Codex work here. Personal rules for other projects belong in your own `~/.codex/AGENTS.md`; this repository does not modify that file.

References: [minimum release age](https://docs.renovatebot.com/configuration-options/#minimumreleaseage), [timestamp behavior](https://docs.renovatebot.com/configuration-options/#minimumreleaseagebehaviour), [strict filtering](https://docs.renovatebot.com/configuration-options/#internalchecksfilter), [vulnerability alerts](https://docs.renovatebot.com/configuration-options/#vulnerabilityalerts).
