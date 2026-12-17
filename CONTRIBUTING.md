# Contributing

Thank you for helping. This guide applies to every repository of [TomMaple](https://github.com/TomMaple) that has no
`CONTRIBUTING.md` of its own. The detailed rules of the `Maple.*` repositories are in the shared
[conventions](conventions.md), which win over this guide; a repository's `docs/conventions.md` adds what is specific to
that repository, and wins over both.

## Where to go

- **Questions and ideas:** the repository's *Discussions*, where enabled; otherwise an issue.
- **Bugs and accepted work:** issues, using the forms (bug report or feature request).
- **Security vulnerabilities:** never in public; see [SECURITY.md](SECURITY.md).

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## Before you start

For anything larger than a small fix, open an issue or a discussion first, so that we agree on the approach before
you spend time on it.

## Making a change

Prerequisites: the .NET SDK version in the repository's `global.json`.

```sh
dotnet restore
dotnet build -c Release     # no warnings: CI treats them as errors
dotnet test
dotnet format               # CI runs `dotnet format --verify-no-changes`
```

- **Branch:** from an up-to-date `main`, named `feature/<issue>-<kebab-case-name>` or `bugfix/<issue>-<kebab-case-name>`.
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) in the past tense, with the issue number at
  the end of the subject, e.g. `fix: Rejected blank titles (#123)`.
- **Tests:** every change comes with tests; every bug fix with a test that fails without the fix.
- **Documentation:** update the reference pages and the README when the public API changes.
- **Breaking changes:** mark them with `!` (e.g. `feat!: …`) and describe how to update the calling code.

## Pull requests

- The **title** follows the commit rules above. Pull requests are squashed: the title becomes the commit on `main`,
  and the release notes and the next version are generated from it.
- The description links the issue with `Closes #…`.
- All checks must pass. Signed commits are welcome but not required; the squash commit is signed by GitHub.

## License

By contributing, you agree that your contributions are licensed under the license of the repository (MIT).
