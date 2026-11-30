# Repository guidance

## Application versioning

- `VERSION` at the repository root is the single source of truth for the running application version, using `major.minor.patch` SemVer.
- Each user-requested change increments the patch number unless the user explicitly requests a different version or increment.
- Increment once per requested change, not once per file, commit, or fix made while completing that request.
- Keep the header reading the version from the file; do not hardcode it in templates.

## Form interaction

- Disable action buttons until required inputs are complete and valid. Always retain server-side validation. Informational/help buttons must use `type="button"`.

## Code Reviews
Reviewers Prioritize: 
1. Cross-customer access and shared-contact privacy.
2. Assessment/change authorization boundaries.
3. Preservation of baseline, assessment, report, and audit history.
4. Migration safety and retention of existing data.
5. Evidence-upload and expiring-link security.
6. Server-side validation, regardless of disabled UI buttons.
7. Relevant tests are written and executed
8. Requested version increment.

## UI interaction patterns

- Render action links with shared button styling. Use real submit buttons for mutations; preserve safe links for navigation to forms, external references, and record navigation. Do not use GET requests to mutate state.
- Explanatory-only blocks use the distinct `guidance-panel` style and a visible Guidance label, rather than the white card style used for data and controls. Empty states should not look like an available action.

## Form and CSRF regression checks

- Add every application POST route to the shared submission inventory in `testsupport/csrf_cases.py`, with a valid payload and a persisted-outcome assertion.
- Verify legitimate CSRF-protected submission as well as rejection of missing/incorrect tokens and invalid origins.
- Changes to form templates, referrer policies, authentication, or submission behavior require the affected real-browser tests. Do not disable CSRF, bypass browser header behavior, or silently skip unavailable engines.

## Security review follow-up

- For each addressed 0-security finding, reply on its existing PR review thread with a brief description of the code change and associated commit. Resolve the thread after verifying the fix.
- Inspect existing finding threads even when the latest scan reports no findings; leave findings open until their code fixes are verified.

## DRY and shared styling

- Prioritize DRY in every coding task: reuse and improve existing helpers, components, templates, and styles before introducing parallel implementations.
- Keep all first-party CSS in shared static stylesheets. Do not add embedded `<style>` blocks, `style` attributes, or JavaScript-generated CSS; use reusable classes and class toggles.
- Share component rules and typography across public and consultant pages. Keep genuinely different page layouts in their layout stylesheet, using the common stylesheet include.

## Python coverage

- Every Python module measured by `.coveragerc` must retain at least 90% combined line-and-branch coverage. Add meaningful behavioral tests for changes/new modules; do not hide gaps by broadening exclusions or adding coverage pragmas.
- Run the full suite under coverage and `python -m coverage json && python -m ci.coverage_gate` before submitting Python changes. The CI Django job enforces this per-module minimum, including unexecuted modules.

## Dependency release age

- Do not introduce or upgrade any third-party dependency to a release published less than five days (120 hours) ago. This includes direct and transitive dependencies, lockfile changes, development/test tools, container images and GitHub Actions references. Existing unchanged versions are not retroactively upgraded by this policy.
- Verify each newly introduced version's publication timestamp using the official package registry or upstream release metadata. Record the version, publication timestamp, evidence URL and age at verification in the dependency PR. If the timestamp cannot be verified, leave that update blocked and explain why; do not infer age from a version number or commit date alone.
- Regenerating a lockfile does not waive the rule: inspect newly selected transitive versions as well. Keep dependency updates in dedicated PRs and run the full applicable test suites. No automatic merging.
- Exceptions, including urgent security fixes, require explicit user approval for the specific package/version and reason before introducing the younger or unverifiable release. Explain the known vulnerability versus waiting risk and record the approval in the PR; do not silently weaken the shared Renovate configuration.
- `renovate.json` delays supported automated updates by at least five days and requires timestamps. It is not a registry-age CI gate for arbitrary manual or regenerated transitive updates; the review obligations above still apply.
