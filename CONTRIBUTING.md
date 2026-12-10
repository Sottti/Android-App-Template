# Contributing

Thanks for helping improve Android App Template.

## Workflow

1. Work from the latest `develop`.
2. Keep changes small enough to review.
3. Run the relevant checks before pushing.
4. Describe the behavior change in the commit message and push straight to `develop`.
   Never open a pull request.

## Local Checks

Run the narrowest check that covers your change. Use JDK 21 or newer. For broad changes, run:

```bash
./gradlew checkModuleDependencyBoundaries detekt lintDebug
./gradlew test -PexcludeSnapshotTests=true
./gradlew verifyPaparazziDebug
./gradlew koverXmlReport koverVerify -PexcludeSnapshotTests=true
./gradlew assembleDebug
```

Run instrumented tests when a change affects Android runtime behavior:

```bash
./gradlew connectedDebugAndroidTest
```

## PR and manual verification

Android verification and advanced CodeQL (`actions` and `java-kotlin`) run on
every pull request, including drafts and updates. They also support explicit
manual dispatch from `develop`. There is no CI cron schedule and no push or
post-merge run. Superseded runs are cancelled per workflow and PR number;
different PRs do not cancel each other.

This is an owner-approved PR-CI exception for this public repository. It covers
only the pull requests that still exist: Dependabot's, and any the owner explicitly
asks for. A day-to-day change pushed straight to `develop` gets no CI run; it relies
on local checks and an independent review before the push. Keep all existing validation
commands, reports, coverage thresholds and failure behavior. For a pull request,
run local checks and independent review before merge, and inspect the actual PR
checks. Do not add required status gates or change unrelated branch protections.
Use `pull_request`, not privileged `pull_request_target` or indirect caller chains.
Keep managed CodeQL default setup disabled so it does not duplicate the advanced
CodeQL workflow.

[Branch cleanup](.github/workflows/branch-cleanup.yml) is the one scheduled workflow
(owner, 10 December 2026): on Sunday at 03:30 Europe/Madrid, or by hand on `develop`
as a dry run by default, it calls the
[shared branch cleanup](https://github.com/Sottti/.github/blob/develop/CONTRIBUTING.md#branch-cleanup),
pinned by commit SHA, because cloud sessions cannot delete the branches they push.
It runs no verification, and ends after a few API calls when every branch always stays.

Dependabot version updates run monthly on the first day at 03:17 Europe/Madrid,
with automatic rebasing disabled. This separate dependency-update schedule and
the existing security-update settings remain unchanged.

Before editing workflow policy, run its regression checks:

```bash
ruby .github/scripts/test_weekly_ci.rb
```

For manual recovery, select **Run workflow** on **Android CI** or **CodeQL** with
`develop`, or use `gh workflow run android.yml --ref develop` and
`gh workflow run codeql.yml --ref develop`. Other manual refs deliberately skip
jobs. Inspect each run's exact SHA, job/step outcomes and reports. A skipped job
is not a pass, and runner/billing admission failure is not test execution. Do
not add automatic retries. Local and manual results apply to their tested
revision and do not replace a pull request's actual PR result.

Use the owner's existing GitHub Actions failure-email notifications. Workflow
YAML cannot configure or prove email delivery. Keep shared policy guidance in
[Sottti/.github](https://github.com/Sottti/.github/blob/develop/branch-protection/README.md)
aligned with this exception; other repositories retain their approved cadence.

## Pull Requests

Pull requests are not the default (owner, 10 December 2026): changes go straight to
`develop`, as the steps above say. This section applies only to Dependabot's pull
requests and any the owner explicitly asks for.

Use the [shared pull request template](https://github.com/Sottti/.github/blob/develop/.github/pull_request_template.md)
and follow the [shared issue and pull request title guidance](https://github.com/Sottti/.github/blob/develop/CONTRIBUTING.md#issue-and-pull-request-titles).
GitHub inherits the template from `Sottti/.github`; inherited files are not
included in this repository's clone. Before preparing a PR body, read the current
template from GitHub:

```sh
gh api 'repos/Sottti/.github/contents/.github/pull_request_template.md?ref=develop' -H 'Accept: application/vnd.github.raw+json'
```

Add or update tests where needed, and update screenshots or snapshots for
intentional UI changes.

Pull requests should include:

- What changed.
- Why the change is needed.
- How it was verified.
- Screenshots or recordings for visible UI changes.

Please keep unrelated formatting, generated files, and IDE metadata out of the
pull request unless they are required for the change.
