# group-applications Specification

## Purpose
OAuth applications owned by a created group, for applications that sign users in with GitLab or call its API on their behalf.

## ADDED Requirements

### Requirement: Applications of created groups
Each `applications` entry of a `groups` entry SHALL create an OAuth application owned by that group and named by its key, keyed `"<group key>:<name>"`, with its `redirect_url`, its `scopes` and `confidential` (default `true`).

#### Scenario: Browser console
- **WHEN** group `platform` sets `applications = { console = { redirect_url = "https://console.example.com/callback", scopes = ["read_api"], confidential = false } }`
- **THEN** the plan creates `gitlab_group_application.this["platform:console"]` in the created group `platform`, non-confidential, with the scope `read_api`

#### Scenario: Confidential by default
- **WHEN** an application does not set `confidential`
- **THEN** the plan sends `confidential = true`

### Requirement: Application redirect URL format
`redirect_url` SHALL hold one or more absolute URIs, one per line, each with a scheme and without a fragment.

#### Scenario: Redirect URL without a scheme
- **WHEN** an application sets `redirect_url = "console.example.com/callback"`
- **THEN** the plan fails with "groups[*].applications[*].redirect_url must be absolute URIs with a scheme and no fragment, one per line."

#### Scenario: Several redirect URLs
- **WHEN** an application sets `redirect_url = "https://a.example.com/cb\ncom.example.app:/cb"`
- **THEN** the plan succeeds

### Requirement: Application scopes
`scopes` SHALL be non-empty and taken from the scopes the provider accepts for a group application.

#### Scenario: Administrator scope
- **WHEN** an application sets `scopes = ["sudo"]`
- **THEN** the plan fails with "groups[*].applications[*].scopes must be non-empty, each one of: api, read_api, read_user, read_repository, write_repository, read_registry, write_registry, openid, profile, email."

#### Scenario: No scope
- **WHEN** an application sets `scopes = []`
- **THEN** the plan fails with the same message

### Requirement: Application outputs
The output `group_applications` SHALL map every application key to its `application_id` (the OAuth client ID), `redirect_url`, `scopes` and `confidential`. The sensitive output `group_application_secrets` SHALL map every application key to its client secret, null for an imported application.

#### Scenario: Client ID read after apply
- **WHEN** group `platform` declares the application `console`
- **THEN** `group_applications["platform:console"].application_id` is shown in plain text and `group_application_secrets` as `<sensitive>`

### Requirement: Adoption of an existing application
Importing an application by the ID `"<numeric group ID>:<application ID>"` with matching arguments SHALL plan no change, so its client ID is kept.

#### Scenario: Application created in the UI
- **WHEN** a root module imports an existing application whose arguments match its `applications` entry
- **THEN** the plan imports it without adding, changing or destroying anything
