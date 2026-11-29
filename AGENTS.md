# AGENTS.md

Guidance for coding agents working in this repository.

## Project overview

almops is a command line tool to administrate ALM solutions: Azure DevOps through its REST API, and GitLab audit events.
It is .NET 10 / C#, shipped as the `almops` .NET global tool on NuGet and as the `devprofr/almops` container image.

Project                                   | Role
------------------------------------------|----------------------------------------------------------------
`src/ConsoleApp`                          | Command line parsing, configuration and one task per action
`src/AzureDevOpsComponent.Domain`         | Models and repository interfaces
`src/*Component.Infrastructure.RestApi`   | REST API clients, DTOs and the Mapperly mapper from DTO to model
`src/Common.Infrastructure.RestApi`       | HTTP repository base and JSON options shared by the REST API clients
`samples/SamlTokenClaimEnricher`          | Independent Azure Function sample

## Working rules

- **Every command runs in the foreground, and the agent waits for it.**
  No background commands, no subagents, no forks, no parallel tasks, even for a long command.
- Headers stay: short documentation still has sections.
- Linters are never run by an agent, and never imitated by hand.
  Use neatmd if present in ~/repos/neatmd or as a npm package, to check any formatting change to be made in a file.
  `dotnet format --verify-no-changes --severity warn`, which CI runs on the C# code, is a check and may be run.
  Preserve existing comments and formatting when editing a file.
- If installed, the IstarCI daemon runs the pipeline on every commit by itself, so an agent never starts a run.
  `istarci wait` waits for the run of `HEAD` and prints the log of each job that failed, and the `pre-push` hook gates a push on it.
- Commit only when asked, and **never push**.
  Shell scripts are `snake_case` and committed with the executable bit (`git update-index --chmod=+x`).
  Only create a branch if a commit is requested and the current checkout is on main; create a feature branch if and only if in that case.
  Never mention the agent name (Claude for example) in a commit.
  Commit first line should be short and summarize the change, followed by an empty line and then the detailed description of the changes.
- Documentation is as short as possible.
- The machine is left as it was found, apart from the intended changes.
- Test before code when applicable.
  A regression test is seen failing for the stated reason before the fix.

## Writing style

Applies to Markdown, code comments, commit messages and prose in scripts.

- **A comment says why, not what, and the why is timeless.**
  It records the failure it prevents or the constraint that made the obvious shape wrong, never the story of the change.
- **Natural, simple English, in the style of ASD-STE100.**
  Short sentences in the active voice, with common words.
  Applies also to input descriptions and to messages.
- **A code comment starts with a verb and lower case, without a dot at the end if a single sentence.**
  "sets X for Y", "uses X, because Y", "does X, so that Y".
  Not "Read by X as Y, the Z being W".
- **One thought per line.**
  Every sentence starts on its own line, and a long one breaks at a clause boundary, never to fit a width.
  A YAML line has at most 180 characters and a Markdown line 240 characters.
  Don't run linters, it's done in the pipeline, but neatmd (if present in ~/repos/neatmd or npm package) to check any change to be made.
- **No em dash, no en dash.**
  A colon, a comma, or a full stop.
- **No second person.**
  "The working tree", not "your working tree"; `<token>`, not `<your-token>`.

## Conventions

- NuGet versions are managed centrally in `Directory.Packages.props`: `PackageReference` entries in csproj files have no `Version` attribute.
- Release version is `VersionPrefix` in `Directory.Build.props`.
- No package with a license issue: Mapperly maps, never AutoMapper; AwesomeAssertions asserts, never FluentAssertions.
- JSON is System.Text.Json, never Newtonsoft, through `HttpRepositoryBase` and `JsonDefaults` of `src/Common.Infrastructure.RestApi`.
- Tests use xunit v3 on the Microsoft Testing Platform (`global.json`), so runner options go after `--` with `dotnet test --project`.
- A test reaching a live Azure DevOps or GitLab sandbox carries `[Trait("Environment", "Sandbox")]` and reads its credentials from `AlmOps__Sandbox__*` environment variables.
- C# style is enforced by `.editorconfig`.
- Shell scripts are named in `snake_case` and committed with the executable bit set (`git update-index --chmod=+x`).
- Known debt not yet scheduled is listed in `docs/backlog.md`.
- Target platform is Linux, including WSL2, and `bash`.

## Commands

```bash
dotnet build
dotnet test -- --filter-not-trait "Environment=Sandbox" --ignore-exit-code 8
dotnet run --project src/ConsoleApp -- list projects
```

Exit code 8 means a test project ran no test, which every integration project does without the sandbox credentials of [CONTRIBUTING.md](CONTRIBUTING.md).
