# Governance

Who maintains the repositories of [TomMaple](https://github.com/TomMaple), and who has access to what. It applies to
every repository that has no `GOVERNANCE.md` of its own.

## Maintainers

| Maintainer | Role |
| ---------- | ---- |
| [@TomMaple](https://github.com/TomMaple) | Decides what is changed, reviews and merges the pull requests, handles the vulnerability reports and publishes the releases |

Changes are proposed and discussed in public, in the issues, discussions and pull requests. Only vulnerabilities are
handled in private (see [SECURITY.md](SECURITY.md)).

## Access

| Resource | Who has access |
| -------- | -------------- |
| The repositories: settings, merging, releases and `v*` tags | The maintainer, as the only collaborator |
| Private vulnerability reports | The maintainer |
| The packages on nuget.org | The account [Tom.Maple](https://www.nuget.org/profiles/Tom.Maple) of the maintainer |
| Publishing a package | The *Publish* workflow of its repository, which runs when the maintainer publishes a release. It gets a key for each run (NuGet trusted publishing), so no key is stored |
| Pull requests with updates of dependencies | Dependabot opens them; minor and patch updates of NuGet packages merge automatically after the required checks |

## New collaborators

Nobody needs access to contribute: a pull request from a fork is enough (see [CONTRIBUTING.md](CONTRIBUTING.md)).

Before anyone gets write access, the maintainer reviews their earlier contributions. They get the lowest permission that
their work needs, use two-factor authentication, and are added to the tables above.
