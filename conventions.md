# Conventions
The conventions of the `Maple.*` repositories of [TomMaple](https://github.com/TomMaple). They add to the
[contributing guide](CONTRIBUTING.md) and win over it. The `docs/conventions.md` of a repository adds what is specific to
that repository, and wins over this file.

A shared rule is written and changed only here; a repository does not repeat it. The rules apply to new and changed code:
code that is older than a rule follows it when it is changed next.

## Git
1. Workflow: [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
1. Branch naming:
	* `main`,
	* `feature/{issue_id}-{kebab-case-name}`
	* `bugfix/{issue_id}-{kebab-case-name}`
1. Create a branch from an up-to-date `main`, after the previous pull request is merged.
1. Commit messages:
	* [Conventional commits](https://www.conventionalcommits.org/)
	* Past tense
	* The issue number at the end of the subject, e.g., `feat: Rejected invalid ErrorUri tags (#112)`.
	* A breaking change is marked with `!` (e.g., `feat!: …`) or a `BREAKING CHANGE:` footer; it drives the version bump. In
	  a pull request, the mark is in the title or at the end of the description: a `!` on a branch commit alone is lost in a
	  squash merge.
1. Commits:
	* The changes of a pull request are grouped by step and type: each commit is one step of the change, of one type, so a
	  type may have several commits. For example:
		1. `refactor:` a rename of a type that affects many files,
		1. `refactor:` a reorganization of the folders, with the namespaces that change with it,
		1. `docs:` an update of `README.md`.
	* Changes in the `docs` folder and of the READMEs go in a separate `docs:` commit, made after all the other changes
	  (code and tests) are committed.
1. Signing:
	* Commits are signed (SSH signing, `commit.gpgsign = true`); `main` accepts only signed commits.
	* A contributor’s unsigned commits are fine: the pull request is squashed, and GitHub signs the squash commit.
	* Before merging your own branch with a merge commit, check that every commit is signed
	  (`git log --format='%h %G? %s' main..`, all `G`); re-sign with `git rebase --force-rebase --gpg-sign main`.
1. Before opening a pull request, all of these pass:
	* `dotnet build -c Release`: no warnings (CI treats them as errors; this includes the code style and naming rules, and
	  the trim and AOT rules of a library that is compatible with Native AOT),
	* `dotnet test`,
	* `dotnet format --verify-no-changes`,
	* `python .github/scripts/check_reference_docs.py`, in a repository that has it: the reference pages agree with the
	  code (see *Documentation*).

	The checks `build`, `pr-title`, `Analyze (csharp)` and `Analyze (actions)` are required in every repository; a
	repository may require more.
1. Pull requests:
	* The title follows the commit message rules: a squash merge turns the title into the subject of the commit on
	  `main` and the description into its body, so the release notes and the version bump come from them.
	* The description links the issue with `Closes #…`.
1. Merging:
	* Squash and merge by default, including contributor and Dependabot pull requests.
	* Create a merge commit only for your own branch whose every commit is a signed conventional commit; the commits
	  then reach `main` unchanged.
	* Dependabot pull requests for NuGet minor and patch updates merge automatically; the others are merged by hand. An
	  update of a runtime dependency raises the minimum version of the package, so the next release notes mention it.
1. Workflows:
	* Every action is pinned to a full commit SHA with the version in a comment (`uses: owner/action@<sha> # vX.Y.Z`);
	  the repository rejects unpinned actions.
	* A new third-party action must be added to the allowlist (Settings → Actions → General) first.
	* A workflow that provides a required check has no `paths` filter; its jobs are skipped instead
	  (`.github/scripts/changes.py`).

## C#
1. Source code
	* [Framework design guidelines](https://learn.microsoft.com/dotnet/standard/design-guidelines/) (public API) and
	  [C# coding conventions](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions)
	  (code style); where they differ from the rules below or from `.editorconfig`, the rules here win.
	* Formatting: `.editorconfig`; lines up to 160 characters, also in the tests. `dotnet format` and the build check only a
	  part of it: Rider applies more, and the rest is done by hand.
	* Every source file starts with the SPDX license identifier and the copyright header.
	* A class or a record is `sealed`, also in the tests, unless it is static or another type derives from it.
	* The members of a type are in this order, also in the tests; a region is there only where the type needs it, and the
	  members are ordered alphabetically within each `#region`:
		1. `#region consts`: every `const` and every `static readonly` field, whatever its access (e.g., also a
		   `public const`): first the constants, then the static fields (with or without an empty line between the two
		   blocks). A static field whose initializer reads another static field comes after it, as static fields are
		   initialized in the order of the code. A type that holds only constants and static readonly fields, or whose
		   methods only build some of its values, has no such region.
		1. `#region dependencies`: the instance fields that are set from a constructor parameter and whose behaviour the type
		   uses: a service, a delegate, a `TimeProvider` or a test fixture (e.g., `_mapError`, `_timeProvider`, `_fixture`).
		   They are usually `readonly`. A parameter of a primary constructor that is used directly has no field, so it is in
		   no region.
		1. `#region fields`: the other instance fields, first the `readonly` ones, then the mutable ones. This includes data
		   that is passed to the constructor (e.g., `_value`, `_body`) and an object that the type creates itself (e.g.,
		   `_entries`, `_lock`). A type whose only members are fields has no such region.
		1. `#region constructors`: every constructor, also a private one, an empty one that only restricts access, a static
		   one and the one of a test class. A primary constructor, which is part of the type declaration, and a type whose
		   only members are constructors (e.g., an exception type whose constructors call `base(…)`) have no such region.
		1. The other members.
		1. `#region serialization`: in an extension item of an error (a type that implements `IErrorExtension<TSelf>` or
		   `IPublicErrorExtension<TSelf>`), the members that write and read the item: `MemberName`, `GetValue` (also its
		   explicit interface implementation), `TryRead`, `TryReadValue` and `Write`, with their overloads. After them,
		   in the same region, come the private methods that only they use, so each of the two groups is ordered
		   alphabetically on its own. A private method that another member uses too is a helper method.
		1. `#region helper methods`: the private, protected and private protected methods that no other region holds. These
		   are not helper methods:
			* an `internal` method, which is the API of its type in the assembly;
			* a method that a base type, an interface, the compiler or a generator binds: an override, an abstract or
			  virtual method, an explicit interface implementation, a partial or extern method, and the `PrintMembers` of a
			  record;
			* a protected method of an abstract class that its subclasses call, which is the API of the class for them.

		   A region that groups the private methods of a topic (e.g., `validation`) stays.
		1. `#region nested types`: the nested types. A type used as a namespace, whose members are public nested types and
		   the helper methods for them (e.g., `MediaTypeNames` of .NET), has no such region; an `extension` block is not a
		   nested type.
	* A helper of a method is a private method, also in the tests, rather than a local function. A local function is used
	  only where it is the best option, for a reason that a private method does not meet, which a `//` comment above it
	  gives. For example:
		* it captures locals of the method that a private method would need as many parameters, or would have to change
		  through `ref` parameters (e.g., an event handler that the method subscribes and unsubscribes, and that records
		  what it receives in a local);
		* it is the iterator or the `async` part of a method that checks its arguments when it is called, so that nothing
		  else in the type can call that part without the checks.

	  That only one method calls the helper, or that it would stay next to the code that calls it, is not such a reason:
	  the `#region helper methods` holds these methods. A lambda that is passed as an argument is not a local function.
	* The public methods of the `#region serialization` have `[EditorBrowsable(EditorBrowsableState.Never)]`, so that the
	  completion of an editor does not offer them: libraries call them, through the interfaces, while an application uses
	  `Error.With`, `Error.TryGet<T>` and the properties of the item. `MemberName` stays visible, as an application may need
	  the name (e.g., for `ErrorBuilder.SetRawMember`), and so do the members of the interfaces, for the authors of an item
	  or of a library that writes a response. The methods stay public and keep their reference pages.
	* Extension members are declared in C# 14 extension blocks, one block per receiver (e.g., `extension(Error error)`),
	  with a `<summary>` and a `<param>` for the receiver; the classic `this` parameter is not used. They compile to static
	  extension methods, which every C# version and other .NET languages can call; the reference pages show them in that
	  form (see *Documentation*).
	* In `src`, chained calls go one per line, even when the whole statement fits on one line. These stay on one line when
	  they fit: a chain of two calls that starts with `AsSpan()` or ends in `ToString()` or `ConfigureAwait(false)`, and a
	  chain in an arm of a `switch` expression. In the tests and the samples, chained calls go one per line unless the whole
	  statement fits on one line; those of an `ErrorBuilder` always do.
	* The `=>` of an expression-bodied method or local function always starts a new line, indented once; any other `=>` does
	  so only where the line breaks there, unless it opens a block (`{`).
	* Conditional expressions (`?:`) go one operand per line, with `?` and `:` at the start of the line.
	* Logical expressions (`&&`, `||`) go one operand per line, even when short, with the operator at the start of the
	  line. A short nested group in parentheses may stay on one line:

	  ```csharp
	  var isListed = !isDeleted
	      && !isArchived
	      && (string.IsNullOrWhiteSpace(filter) || filter.Length < 5);
	  ```

	  A chain of `??` with three operands or more is split the same way.
	* A `?? throw …` always starts a new line, indented once, even when the statement fits on one line:

	  ```csharp
	  var title = error.Title
	      ?? throw new InvalidOperationException("The error has no title.");
	  ```
	* Empty lines:
		* before a control-flow statement (`return`, `throw`, `break`, `continue`, `goto`, `yield return`, `yield break`),
		  except:
			* when it directly follows the line that opens it (e.g., the body of an `if` without braces, or the first
			  statement after `{`);
			* when the block has only two one-line statements, the control-flow statement being the second (e.g.,
			  `var builder = …;` and then `return builder.Build();`, or `count++;` and then `continue;`), unless the first
			  one is a guard (see the next rule);
			* in a `switch` section (no empty line before its `break`);
		* after the guards at the start of a block, also when the block has only two one-line statements otherwise (e.g.,
		  `ArgumentNullException.ThrowIfNull(response);`, an empty line, and then `return …;`). A guard is a statement whose
		  only job is to throw on an invalid argument or state: a throw helper (e.g., `ArgumentNullException.ThrowIfNull(…)`,
		  `ArgumentOutOfRangeException.ThrowIfNegative(…)`), a validation method (e.g., `MetadataKeyValidator.Validate(…)`),
		  or an `if` whose body is only a `throw` (`if (…)` and, on the next line, `throw new …;`). Guards that follow each
		  other stay together, with no empty line between them;
		* after each section of a `switch` statement that spans several lines (after its `break` or `return`), except the
		  last one; a comment that belongs to a section goes right above its label, after the empty line, and labels that
		  share a section stay together;
		* between the arms of a `switch` expression, consider it when at least one arm spans several lines: yes when there
		  are only a few arms (e.g., `ExceptionMapper.Map` of `Maple.Result.Extensions.HttpClient`) or when many of them span
		  several lines; no when a few such arms are among many one-line arms. Separate all the arms or none, and never when
		  every arm is on one line;
		* after a statement that spans several lines, unless the next line closes the block (`}`);
		* after `#region` and before `#endregion`, so that the region’s content is set off from both.
	* In `src`, an argument or an initializer value is a simple expression: a variable, a constant or a literal, a member
	  access, `nameof`, a lambda, a `??` (but not `?? throw …`), a simple arithmetic expression (e.g., `count + 1`), or a
	  string built for an exception message. Anything else is assigned to a well-named local variable first:
		* to make it readable: a conditional expression, an `await`, a long or nested expression;
		* to give it a meaning: a compound condition whose purpose is not obvious (`var isExpired = …;` rather than the
		  whole condition in the `if`);
		* to make a failure easy to locate: a call, an object creation or any other expression that can throw is its own
		  statement, also inside an argument list or an object initializer (e.g., `var successResult = ifSuccessFunction(x);`
		  and then `Guard.EnsureNotNullReturned(successResult, …)`, not `Guard.EnsureNotNullReturned(ifSuccessFunction(x), …)`).

	  The exceptions are a `this(…)` or `base(…)` constructor initializer and a field initializer, which no statement can
	  precede. Tests may pass calls and other expressions as arguments where it keeps them readable.
	* Exceptions name the caller’s parameter rather than the parameter of an internal helper.
1. XML documentation and comments
	* Documentation shared by several members is written once and inherited with `<inheritdoc cref="…" />`; the local
	  tags (e.g., `<summary>`, `<returns>`) go before it.
	* The XML documentation says what a member does and how to use it, not why the code was created. Where the reason helps
	  the reader of the code, it goes in a regular comment (`//` or `/* … */`).
	* Neither the XML documentation nor a comment tells how we got there (e.g., earlier versions of the code, attempts that
	  were dropped, or the discussion behind a choice). If that is worth keeping, it goes in the design decisions of the
	  repository (`docs/design-decisions.md`).
1. Tests
	* Types: unit, integration, functional, guard (convention); one test project per type and project of `src`, named
	  `<project>.Tests.<Type>` (e.g., `src/Maple.Result` → `tests/Maple.Result.Tests.Unit`).
	* Layout: the folders mirror the tested project (e.g., `src/Maple.Result/Validators/MetadataKeyValidator.cs` →
	  `tests/Maple.Result.Tests.Unit/Validators/MetadataKeyValidatorUnitTests.cs`); namespaces follow the folders, under
	  the root namespace of the library followed by `.Tests.<Type>` (e.g., `Maple.Results.Tests.Unit`: the project and
	  folder names keep the package name `Maple.Result`, and the namespaces use `Maple.Results`, like the library).
	* Test class: `<TestedType><TestType>Tests` (e.g., `ErrorBuilderUnitTests`). Tests of one concern across many types
	  are named after the concern (e.g., `NullCheckUnitTests`, `SynchronizationContextUnitTests`).
	* Test method: `<Member>_<Scenario>_<ExpectedBehavior>`
	  ([naming convention](https://learn.microsoft.com/dotnet/core/testing/unit-testing-best-practices#follow-test-naming-standards)),
	  e.g., `WithMetadata_InvalidKey_ThrowsArgumentException`; a constructor is `Ctor_…`, and the object being tested is
	  named `sut`.
	* One test file per tested type, with a `#region` per tested member. A type with a great amount of tests gets a
	  `<TestedType>Tests` folder instead, with `<TestedType><TestType>Tests.cs` for the general tests and
	  `<TestedType><Aspect><TestType>Tests.cs` for each aspect (e.g., `ErrorTests/ErrorUnitTests.cs`,
	  `ErrorTests/ErrorEqualityUnitTests.cs`). The `Tests` suffix keeps the namespace from hiding the type (a folder `Error`
	  would make the namespace `….Unit.Error` hide the `Error` type).
	* Every class that is not a test class goes under `TestingInfrastructure/`, by kind:
		* `Fakes/`: test doubles and mocking support (e.g., `SingleThreadSynchronizationContext`),
		* `Fixtures/`: xUnit class and collection fixtures, and collection definitions (e.g.,
		  `ResultConfigurationCollection`),
		* `Helpers/`: static helper methods (e.g., `SerializationHelper`),
		* `TestData/`: test data shared by several test classes (e.g., `TheoryData` sources); test data used by one
		  test class stays in that class.
	* Each test is split into `// Arrange`, `// Act` and `// Assert` sections (`// Act & Assert` when they cannot be
	  separated).
	* Assertions use [Shouldly](https://docs.shouldly.org/); exceptions are captured with `Record.Exception(…)` and
	  then asserted.
	* No loops in assertions: one case per test, or per `[InlineData]` / `[MemberData]` row of a `[Theory]`.
	* A test that depends on the time uses a `TimeProvider` that the test controls, never the system clock, unless it tests
	  the default of a missing time provider.
	* Every bug fix comes with a test that fails without the fix.
	* Code coverage: CI collects it with `tests/CodeCoverage.config`, which leaves nothing out, and shows the summary in the
	  job summary. The `build` job fails when the line or the branch coverage is below 90% (`MINIMUM_COVERAGE` in
	  `ci.yml`). Every line of the code that runs is covered; a branch that cannot be reached is explained in the pull
	  request that leaves it. To measure it locally, pass the settings file with an absolute path (a relative one is
	  resolved against the output folder of the tests):
	  `dotnet test -c Release --coverage --coverage-output-format cobertura --coverage-settings "$PWD/tests/CodeCoverage.config"`.
	* Code written with an AI assistant is developed test-first
	  ([TDD](https://martinfowler.com/bliki/TestDrivenDevelopment.html)): first the tests that describe the change are
	  written and seen to fail, then the implementation makes them pass, then the code is refactored while they stay
	  green. The tests are reviewed before the implementation, so they state the intended behaviour rather than repeat
	  what the code happens to do.

## Analyzer rules
1. Identifiers: the prefix `MR` and four digits, with a range of 1,000 for each package or group of packages, so that
   the rules of the `Maple.Result` packages form one family and never collide:

	| Range | Package |
	| ----- | ------- |
	| `MR0001`–`MR0999` | the core, `Maple.Result` |
	| `MR1000`–`MR1999` | the JSON converters: `Maple.Result.Serialization.SystemTextJson` and `Serialization.NewtonsoftJson` |
	| `MR2000`–`MR2999` | `Maple.Result.Extensions.HttpClient` |
	| `MR3000`–`MR3999` | the mapping to HTTP responses: `Maple.Result.Extensions.AspNetCore`, `Extensions.MinimalApi`, `Extensions.Functions.Worker` and `Extensions.Functions.Worker.AspNetCore` |
	| `MR4000`–`MR9999` | reserved for packages to come (e.g., `Maple.Result.Extensions.Resilience`), a range of 1,000 each, given when a package gets its first rule |

1. A new rule takes the next free number of its range. The number says nothing about the severity, which a user can
   change (and a later version may too), nor about the kind of check; the severity and the category are in the
   descriptor and on the page of the rule.
1. An identifier is permanent: it is never renamed or reused, as users write it in `NoWarn`, `#pragma` and
   `.editorconfig`. A rule that is removed stays in `AnalyzerReleases.Shipped.md` as removed (the release tracking of
   the analyzer), and its page in `docs/Analyzers` says since which version.
1. These ranges follow the analyzer families of the platform, which group by subject and never by severity (e.g.,
   `CA1xxx` and `CA2xxx` of the .NET code analysis, `xUnit1xxx` and `xUnit2xxx`).

## Documentation
1. Typography: all texts (XML documentation, exception messages, Markdown documentation) use typographic characters:
   quotes (‘…’, “…”), apostrophes (’), em dashes (—), en dashes for ranges (e.g., 2–32) and the ellipsis (…).
   Code, identifiers, code spans and string values that are part of an API or a format (e.g., JSON) keep the ASCII
   characters.
1. The `README.md` of the repository is an overview for GitHub (relative links, GitHub alerts); the guides are in
   `docs/guides`. The package README, `src/<project>/README.md`, is shown on nuget.org, which renders CommonMark: it uses
   absolute links only, no GitHub alerts, and images only from the hosts that nuget.org allows. Keep the quick start of
   both in sync.
1. The reference pages in `docs/Reference` are written by hand, in the layout of the
   [.NET API reference](https://learn.microsoft.com/dotnet/api/) of Microsoft:
	* Every public member has a page, or a section of the page of its overloads; a constant or a property of a class of
	  constants is a row of the table of its type, with a source link.
	* A type page links to the file of its type, without a line (one link for each file of a `partial` type). Its
	  declaration is the one of the code, without `partial`; a nested type is named with the type that contains it, in its
	  title and its declaration (e.g., `public static class HttpClientErrors.UnreadableContent`). Its member tables
	  (*Constructors*, *Fields*, *Properties*, *Methods*, *Operators*) are in alphabetical order, static and instance
	  members together.
	* Every member has a `Source:` link that opens the line of its declaration (`…/blob/main/src/….cs#L<line>`) and is
	  labelled with the file name. A source link opens `main` or the tag of a release (`…/blob/v3.0.0/src/…`): the
	  pull request that prepares a release pins every link to its tag (see `docs/releasing.md` of the repository), and
	  between releases a link keeps that tag while the declaration that it opens stays the same.
	* The `csharp` block under the link is that declaration, with neither `async` nor `partial`, which are not part of
	  a signature. It shows the attributes of the code (e.g., `[OverloadResolutionPriority]`, which decides what a
	  call binds to), except those that the .NET API reference leaves out: the attributes of the nullable analysis
	  (e.g., `[MemberNotNullWhen]`, `[NotNullWhen]`, `[MaybeNullWhen]`, `[DisallowNull]`) and those for the debugger
	  (e.g., `[DebuggerDisplay]`). The prose of the page says when a value is `null`.
	* A member of an extension block is shown as the static extension method that consumers see, with `static` and the
	  receiver as the first parameter: `public static bool IsRetryable(this Error error, TimeProvider? timeProvider = null);`
	  for `IsRetryable(TimeProvider? timeProvider = null)` in `extension(Error error)`.
	* A heading names a member with its type parameters and the types of its parameters, the receiver included, e.g.,
	  `Then<T, TNext>(Result<T>, Func<T, TNext>)`. Types are written with their .NET names (`String`, `Boolean`), a
	  nullable value type as `Nullable<T>` (e.g., `Nullable<Boolean>` for `bool?`), and a nullable reference type
	  without the `?`. The *Type Parameters*, *Parameters*, *Returns* and *Property Value* sections follow the same
	  rules, and a link that names a member with its parameters is written as the heading that it opens.
	* A type of another `Maple.*` package (e.g., `Error` of the core) links to its page in the reference of that package, on
	  GitHub.
	* A link to learn.microsoft.com has no locale (`/dotnet/api/…`, not `/en-us/dotnet/api/…`).
1. After a code change, update the pages of the changed members, and link each of them to `main` with the line of its
   declaration. A link to `main` below the change gets its new line; a link to a release keeps its tag and line, as
   it opens the code of that release.
1. `python .github/scripts/check_reference_docs.py`, in a repository that has it, checks the rules above: a link to a
   release against the code at its tag (a declaration that changed since is reported, so that the member is linked to
   `main`), and that every relative link and anchor of `README.md` and `docs/` resolves. It needs the tags of the
   repository (`git fetch --tags`). Each repository has its own port of the script of the core; a fix of a shared rule is
   made in all of them.
1. Every breaking change is documented in the migration guide of the major version it is released in, with what
   changed, why, and how to update the calling code.

## Not used, and why
Tools and settings that were considered for the repositories and left out. A change of the situation (e.g., a second
maintainer) is a reason to revisit them.

1. The CodeQL queries `cs/linq/missed-where` and `cs/linq/missed-select` (excluded with `query-filters` in `codeql.yml`):
   the code keeps `foreach` loops that skip an item with `continue` or map the iteration variable, as a check often
   deconstructs the item for the code below it, which a `Where` would repeat. The rest of `security-and-quality` runs.
1. A lock file for a library that is compatible with Native AOT: `IsAotCompatible` makes the SDK add
   `Microsoft.NET.ILLink.Tasks` in the version of the installed runtime, so the lock file would break on every patch of
   the SDK. `Directory.Build.props` turns `RestorePackagesWithLockFile` off for it; the test projects have one.
1. Required approvals on `main`: 0 while there is a single maintainer. GitHub does not let authors approve their own
   pull requests, and an approval by a second account or a bot would only rubber-stamp them; the required checks are
   the gate. Set it to 1 once a regular reviewer with write access exists.
1. “Require branches to be up to date before merging”: too much rebasing for a single maintainer and Dependabot.
1. Immutable releases: *Publish* attaches the packages after the release is published, which an immutable release does
   not allow. The `release-tags` ruleset protects the tags instead. Revisit if *Draft release* ever builds the package
   and attaches it to the draft.
1. A required reviewer on the `nuget` environment: *Publish release* is already a manual step.
1. An operating system matrix in CI: the libraries are managed code without platform-specific code.
1. A DCO or a CLA: the MIT license and the GitHub Terms of Service (inbound = outbound) are enough.
1. A maintenance branch for an earlier major version: only the latest major version is supported. If a fix of an
   earlier one is ever needed, *Draft release* has to accept a `release/X.x` branch, and the `main` ruleset and CI have
   to cover it.
