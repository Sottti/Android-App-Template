# Instructions

- This repository is a multi-module Android app project built with Gradle.
- Prefer idiomatic Kotlin and follow Kotlin coding conventions.
- Prefer idiomatic Gradle usage and follow Gradle best practices.
- Prefer idiomatic Android development practices and follow Android best practices.
- Use Hilt for dependency injection.
- Use Jetpack Compose for UI development.
- Use kotlin coroutines for asynchronous programming.
- Prefer multiplatform solutions where applicable.

## Creating GitHub issues

Before composing an issue title or body, read the current
[shared contribution guide](https://github.com/Sottti/.github/blob/develop/CONTRIBUTING.md)
and the appropriate template from `Sottti/.github` on `develop`:

```sh
gh api 'repos/Sottti/.github/contents/CONTRIBUTING.md?ref=develop' -H 'Accept: application/vnd.github.raw+json'
# For a bug report:
gh api 'repos/Sottti/.github/contents/.github/ISSUE_TEMPLATE/bug_report.md?ref=develop' -H 'Accept: application/vnd.github.raw+json'
# For other issues:
gh api 'repos/Sottti/.github/contents/.github/ISSUE_TEMPLATE/task.md?ref=develop' -H 'Accept: application/vnd.github.raw+json'
```

Apply the shared title rules and fill the selected template before submitting.
Raw API creation does not populate templates automatically. Preserve applicable
repository-specific metadata, contribution and verification policies, and read
back the stored title and body after creation. If a shared source cannot be
read, report that limitation instead of silently assuming a local copy is current.

Follow this repository's [contribution and verification guidance](CONTRIBUTING.md).

## Landing changes

Never open a pull request (owner, 10 December 2026): commit and push straight to `develop`. If work is blocked or incomplete, stop and tell the owner instead. Pull requests that Dependabot opens itself may still be reviewed and merged.
Before pushing, get one local fresh-agent peer review of the exact change.

## Second opinions

Second opinions from other models run only on the owner's Mac, through the
[`second-opinion` skill](https://github.com/Sottti/Agent-Workflows/blob/develop/skills/second-opinion/SKILL.md), when the user asks for one or a big
plan or hard decision needs one. A session running elsewhere, such as a cloud
session, hands the work to a local session on the Mac: in a Claude Project, ask
the coordinator to start one, or start it yourself if you are the coordinator.
Push any code under review first. The brief names `Sottti/Android-App-Template`, the branch or
commit, the plan and the questions, and asks for both answers in full. Treat the
answers as input, and bring any disagreement that would change the plan to the
owner. If no local session can be started, say so; never ask other models
instead.
