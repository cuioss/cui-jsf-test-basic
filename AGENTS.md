# AGENTS.md

`de.cuioss.test:cui-jsf-test-basic`: a testing framework for Jakarta Faces 4.1 (Jakarta EE 11) on top of MyFaces Test, with JUnit 5 integration. Other projects consume it.

Usage and examples are in `doc/usage.adoc`, behaviour changes and deprecations in `doc/migration/`.

## Build and test

- Build: `./mvnw clean install`
- All tests: `./mvnw test`
- One test: `./mvnw test -Dtest=ClassName#methodName`
- Coverage: `./mvnw -Pcoverage verify`
- Javadoc check: `./mvnw clean verify -Pjavadoc`
- Pre-commit: `./mvnw -Ppre-commit clean verify`

- Run the pre-commit profile before every commit. It rewrites files (license headers and OpenRewrite recipes, some of which change code), and a green build can still have changed files or left markers, so check `git status`, fix every error and warning, review the diff and commit it.
- Never commit a recipe marker (`/*~~(...)~~>*/`). Fix the finding or, for a cuioss recipe, put `// cui-rewrite:disable <RecipeName>` before the element's first annotation.
- Build and test through Maven and JUnit only; don't run `javac` or write ad-hoc verifier classes.

## Code conventions

- Java 25.
- This library does not use `LogRecord` constants. When the pre-commit run adds a `LogRecord` marker, suppress it with `// cui-rewrite:disable CuiLogRecordPatternRecipe` on the class; don't introduce `LogRecord`s.
- Prefer records for data carriers, package-private over public, final fields and immutable collections.
- Throw and catch specific exception types, not `Exception` or `RuntimeException`.
- Every public and protected type has Javadoc; every package has a `package-info.java`.
- Log through `de.cuioss.tools.logging.CuiLogger` (`private static final CuiLogger LOGGER`): `%s` placeholders, the exception as first argument. No slf4j, log4j, `System.out` or `System.err`.
- Documentation is AsciiDoc: cross-reference with `xref:` and put a blank line before every list. Update it and the Javadoc when API, features or configuration change.

## Testing

- JUnit 5, Arrange-Act-Assert, no dependency on execution order.
- Use `@ParameterizedTest` for three or more similar variants.
- Mock with EasyMock; no Mockito, PowerMock or Hamcrest.
- Use `cui-test-generator` for test data and `cui-test-value-objects` for value-object contracts.
- Test every public API and keep line and branch coverage at 80% or more.

## Design notes

- Compile and run against `myfaces-api`, not Mojarra: `myfaces-test` otherwise causes class-loader problems, especially in parallel runs.
- Tests get JSF objects through JUnit 5 parameter resolution on `@EnableJsfEnvironment`. The callback interfaces (the `*Configurator`s, `JsfEnvironmentConsumer`) are deprecated.

## Working rules

- Ask the user when in doubt; don't guess APIs or standards.
- Research current best practice before proposing a change.
- Ask before adding a dependency.
- Extend existing documents; create a new one only when asked.
- Don't work around security controls, and keep sensitive data out of logs and output.
- Put temporary and generated files in `.plan/temp/`.

## Git workflow

`main` is protected: never push to it directly. Use the `gh` CLI for GitHub.

1. Create a branch named `feature/*`, `fix/*`, `chore/*` or `release/*`.
2. Run the pre-commit profile, then commit.
3. Push and open a pull request against `main` (`gh pr create`).
4. Wait for CI and the review bots: `gh pr checks --watch`.
5. Answer every review comment and resolve its thread
   (`gh api --paginate repos/{owner}/{repo}/pulls/<number>/comments`):
   - clearly valid and fixable: fix it, push, reply with what changed;
   - you disagree, or it is out of scope: reply with the reason;
   - not certain: ask the user before acting.
6. Don't merge or enable auto-merge unless the user says so. `main` has a merge queue: `gh pr merge --squash` enqueues, and `--delete-branch` is rejected.
7. After the merge: `git checkout main && git pull`.

## Releases

Merging a change of `release.current-version` in `.github/project.yml` publishes to Maven Central, and a
published version cannot be withdrawn. Never change it in an ordinary pull request, and don't dispatch the
`Release` workflow unless the user asks for a release. Releases follow the runbook
`.claude/skills/release/SKILL.md`; never run Maven release goals by hand.
