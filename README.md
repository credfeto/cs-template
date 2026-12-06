# cs-template

Canonical source for shared AI instruction files, GitHub workflow templates, and project configuration for C# projects.

## Build Status

| Branch  | Status                                                |
|---------|-------------------------------------------------------|
| main    | [![Build: Pre-Release][pre-release-img]][pre-release] |
| release | [![Build: Release][release-img]][release]             |

## Repository Secrets and Variables

`approve-dependabot.yml` approves and auto-merges Dependabot pull requests into `main` from `dependabot/github_actions/` and `dependabot/npm_and_yarn/` branches. Pull requests for other ecosystems are not approved or auto-merged.

A workflow run that a Dependabot event triggers reads only Dependabot secrets, not Actions secrets. Several workflows read `SOURCE_PUSH_TOKEN` in such runs, including `approve-dependabot.yml`, which runs on `pull_request` only for `dependabot[bot]`, and `pr-lint.yml`, which runs on every pull request into `main`. So `SOURCE_PUSH_TOKEN` must be set both as a Dependabot secret and as an Actions secret, which the other runs read. Without the Dependabot copy, those workflows' "Check Required Secrets" steps fail on Dependabot pull requests; `approve-dependabot.yml` is skipped instead when `DEPENDABOT_AUTOMERGE` (below) is not `true`.

Set the Dependabot copy for one repository:

```bash
gh secret set SOURCE_PUSH_TOKEN --app dependabot -R <owner>/<repo>
```

Set the Dependabot copy for several repositories, with the token in the `SOURCE_PUSH_TOKEN` environment variable. The value is piped on stdin so it does not appear in the process arguments:

```bash
: "${SOURCE_PUSH_TOKEN:?SOURCE_PUSH_TOKEN must be set}"
for repo in <owner>/<repo1> <owner>/<repo2>; do
  printf '%s' "$SOURCE_PUSH_TOKEN" | gh secret set SOURCE_PUSH_TOKEN --app dependabot -R "$repo"
done
```

`approve-dependabot.yml` also runs only when the Actions variable `DEPENDABOT_AUTOMERGE` is set to `true`. Without it its job is skipped, not failed, so Dependabot pull requests are not approved or auto-merged:

```bash
gh variable set DEPENDABOT_AUTOMERGE --body true -R <owner>/<repo>
```

## Changelog

View [changelog][changelog].

## Contributing

See [contributing guidelines][contributing].

## Security

See [security policy][security].

## Licence

This project is licensed under the [MIT Licence][licence].

[changelog]: CHANGELOG.md
[contributing]: CONTRIBUTING.md
[licence]: LICENSE
[pre-release-img]: https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-pre-release.yml/badge.svg
[pre-release]: https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-pre-release.yml
[release-img]: https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-release.yml/badge.svg
[release]: https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-release.yml
[security]: SECURITY.md
