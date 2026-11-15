# Security policy

This policy applies to every repository of [TomMaple](https://github.com/TomMaple) that has no `SECURITY.md` of its
own.

## Supported versions

Only the latest major version of each package receives security fixes. Fixes are released as a new patch or minor
version of that major version; older major versions are not patched.

## Reporting a vulnerability

**Do not report vulnerabilities in public issues, discussions or pull requests.**

Report them privately through GitHub, in the repository of the affected package: the *Security* tab → *Advisories* →
**Report a vulnerability** (`https://github.com/TomMaple/<repository>/security/advisories/new`). Only the maintainer
can see the report.

Please include:

- the affected package, its version(s) and the .NET version;
- a description of the vulnerability and its impact (e.g. denial of service through a crafted input, or data leaking
  between objects or requests);
- a minimal reproduction: code, input values and the expected and actual behaviour;
- any known workaround, and whether the issue is already public.

## What to expect

These projects are maintained by one person in their spare time, so the times below are a best effort:

- an acknowledgement within 7 days;
- an assessment (confirmed or not, and the planned fix) within 30 days;
- a fix, a GitHub security advisory and, where it applies, a CVE once the fixed version is on NuGet. You are credited
  in the advisory unless you prefer otherwise.

Please keep the report confidential until the advisory is published.
