# Proposal

## Why

Applications that sign users in with GitLab (consoles, dashboards) need an OAuth application. Today the group-owned ones are created by hand in the GitLab UI, outside review and state. GitLab 19.6 added a group applications API that a group Owner can call, and provider `gitlabhq/gitlab` 19.6.0 exposes it as `gitlab_group_application`.

## What Changes

- New `groups[*].applications`: OAuth applications owned by a created group, keyed by name, with `redirect_url`, `scopes` and `confidential` (default `true`).
- New outputs: `group_applications` (client ID and settings) and the sensitive `group_application_secrets`.
- New guardrail `application_redirect_tls`: warns when a redirect URL uses `http://` on a host other than the local machine.
- **BREAKING** Provider floor raised from `~> 19.5` to `~> 19.6`, the first version with the resource. With an older provider in its lock file, a caller's `tofu init` fails until `tofu init -upgrade`.

Semver: **major**, v14.0.0, because `terraform-versioning` classes a raised provider floor as major. No input, default, address or existing output changes: a v13.1.1 state plans empty.

The application resource needs GitLab 19.6 or later on the server; the rest of the module keeps its current server requirement.

## Capabilities

### New Capabilities

- `group-applications`: OAuth applications owned by created groups, their validation and their outputs.

### Modified Capabilities

- `module-contract`: provider floor, secrets in state, output set.
- `security-guardrails`: warning on redirect URLs without TLS.

## Impact

- Code: `access.tf`, `locals.tf`, `variables.tf`, `outputs.tf`, `checks.tf`, `versions.tf`.
- State: the client secret GitLab generates on create lands in state. It is an output of the provider, not an input, and the provider has no ephemeral form of it, so it is listed in `SECURITY.md`. An imported application has no secret in state.
- Out of scope: instance-wide applications (administrator only), fine-grained permissions (`granular_scopes`, no provider argument), applications of groups the module does not create, and the write-only arguments provider 19.6 adds for project variables and project hook tokens (a separate change).
