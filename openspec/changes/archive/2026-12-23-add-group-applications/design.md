# Design

## Context

- See `proposal.md` (Why). Objects nested in a created group are flattened in `locals.tf` into maps keyed `"<group key>:<item key>"`.
- Checked in the provider 19.6.0 source (`resource_gitlab_group_application.go`):
  - `name` and `scopes` are updated in place; `group`, `redirect_url` and `confidential` force a replacement, which issues a new client ID and secret;
  - every argument is read back from GitLab; `secret` is returned on create only, and stays null after an import;
  - the import ID is `<group>:<numeric application ID>`, and `group` is then read back exactly as written in that ID.

## Goals / Non-Goals

**Goals:** manage the OAuth applications of created groups, with an empty second plan and an import that keeps the client ID.

**Non-Goals:** see "Out of scope" in `proposal.md`.

## Decisions

### 1. Nested in `groups` only
`gitlab_group_application.this`, in `access.tf`, keyed `"<group key>:<name>"`. A standalone input for existing groups is left out until someone needs it (`quality-simplicity`); it can be added in a minor release.

### 2. The key is the application's name
No separate `name` field. Renaming the key changes the address, so it needs a `moved` block to keep the client ID, as for every nested object.

### 3. `confidential` defaults to `true`
Same as GitLab, but sent explicitly so the plan shows it. Browser and native applications, which cannot keep a secret, set `false`.

### 4. Two outputs
`group_applications` is readable in plain output because a client ID is public. `group_application_secrets` is `sensitive`. One combined output would hide the client ID behind the secret.

### 5. Validation follows GitLab
- `redirect_url`: one absolute URI per line (GitLab accepts several), without a fragment. Custom schemes stay allowed for native applications.
- `scopes`: non-empty, from the provider's list.

### 6. Redirect without TLS is a warning
GitLab accepts `http://`, but the authorization code then travels in clear. `check.application_redirect_tls` names the entries; loopback hosts are exempt because the code never leaves the machine.

## Perpetual diff

GitLab returns the arguments as sent. `scopes` is a set, so their order does not matter. The import ID must use the numeric group ID: the module sends that form, and another one would read as a change of `group` and replace the application.

## Migration

No address changes. Consumers bump `?ref=` and run `tofu init -upgrade`. To adopt an application created in the UI, add an `import` block in the root module with the ID `<numeric group ID>:<application ID>`.
