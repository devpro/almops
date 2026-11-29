# Official CLI comparison

This document compares `almops` features with the Azure DevOps CLI (`az devops`, `az pipelines`),
the GitHub CLI (`gh`),
and the GitLab CLI (`glab`).

## Scope

- The CLI supports Azure DevOps only (`src/ConsoleApp/Tasks/ConsoleTaskFactory.cs`).
- The GitLab project is a library with no CLI command,
  and only lists audit events (`src/GitLabComponent.Infrastructure.RestApi/Repositories/AuditEventRepository.cs`).
- `README.md` mentions GitHub,
  but the repository contains no GitHub code.

## Feature comparison

`almops` feature    | Official CLI equivalent                                                                    | Notes
--------------------|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------
`config`            | `az devops configure`, `az devops login`, `gh auth login`, `glab auth login`               | Official CLIs cover this and add Entra ID, OAuth, and OIDC
`list projects`     | `az devops project list`, `gh repo list`, `glab repo list`                                 | Official CLIs cover this and add `--query` or `--jq` filtering
`list builds`       | `az pipelines build list`, `az pipelines runs list`, `gh run list`, `glab ci list`         | Official CLIs cover this
`show build`        | `az pipelines build show`, `az pipelines runs show`, `gh run view`, `glab ci get`          | Official CLIs cover this
`list artifacts`    | `az pipelines runs artifact list`, `gh api`, `glab job artifact`                           | Official CLIs cover this
`queue build`       | `az pipelines build queue`, `az pipelines build tag add`, `gh workflow run`, `glab ci run` | `az` adds build tags in a separate command
`create release`    | `az pipelines release create`, `az pipelines runs list`                                    | `az` needs a separate call to find the latest branch build, and Classic Releases are legacy
`update variables`  | `az pipelines variable-group variable`, `gh variable set`, `glab variable set`             | `az` changes one variable per call and splits `create` from `update`
GitLab audit events | `glab api audit_events`, `groups/:id/audit_events`, `projects/:id/audit_events`            | `glab api` calls the same endpoints, with no dedicated subcommand

## Verdict

The official CLIs replace almost all `almops` features.

- Every API call in `almops` works in `az devops`, `gh`, or `glab`.
- Three Azure DevOps shortcuts stay shorter in `almops`:
  updating several variables in a variable group at once,
  creating a Classic Release from the latest build of a branch,
  and queuing and tagging a build in one call.
- `almops` installs as a .NET global tool or small container image,
  without Python or the full Azure CLI.
- Archiving the repository makes sense if pipelines no longer need those shortcuts or the .NET tool package.
