# TomMaple/.github

Default community health files for the public repositories of [TomMaple](https://github.com/TomMaple). GitHub uses
them in every repository that has no file of the same kind of its own:

- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): the Contributor Covenant 2.1, with additions;
- [SECURITY.md](SECURITY.md): supported versions and private vulnerability reporting;
- [CONTRIBUTING.md](CONTRIBUTING.md): how to ask, report and contribute, and how the dependencies are managed;
- [GOVERNANCE.md](GOVERNANCE.md): the maintainers, and who has access to what;
- [.github/ISSUE_TEMPLATE](.github/ISSUE_TEMPLATE): bug report and feature request forms; blank issues are disabled;
- [.github/pull_request_template.md](.github/pull_request_template.md): the pull request checklist.

[conventions.md](conventions.md) is not one of these files: it has the shared conventions (Git, C#, analyzer rules and
documentation) of the `Maple.*` repositories, which link to it from their `docs/conventions.md`.

A repository overrides a default by adding its own file. For the issue forms, a repository's own
`.github/ISSUE_TEMPLATE` folder replaces the whole default folder.
