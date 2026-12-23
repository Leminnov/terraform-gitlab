# module-contract Delta

## MODIFIED Requirements

### Requirement: Supported tooling and provider
The module SHALL declare `required_version = ">= 1.11.0"` and SHALL pin `gitlabhq/gitlab ~> 19.6` in `versions.tf`. It SHALL work on OpenTofu, and SHALL be tested on OpenTofu 1.11 and on the version pinned in `mise.toml`, against gitlab.com.

#### Scenario: Provider resolution
- **WHEN** the module is initialised
- **THEN** the gitlab provider resolves to a 19.x release at or above 19.6

#### Scenario: Provider below the floor
- **WHEN** the caller's lock file pins provider 19.5
- **THEN** initialisation fails on the `~> 19.6` constraint until the lock is upgraded

### Requirement: What lands in state is documented
The module SHALL list in `SECURITY.md` every secret that lands in state, with its mitigation, because the module sends or reads them through plain attributes:
- CI variable values (standalone and nested);
- schedule variable values;
- secure file contents;
- webhook `token` and `signing_token`;
- every created token: group and project deploy tokens, group and project access tokens, service-account tokens, runner tokens, pipeline trigger tokens and Kubernetes agent tokens;
- the client secret of every created group application.

#### Scenario: New secret-bearing attribute
- **WHEN** a change sends a new secret to the provider or exposes a new token
- **THEN** the change uses a write-only argument if the provider has one, and otherwise adds a row to the `SECURITY.md` table

#### Scenario: Webhook signing token
- **WHEN** a project hook sets `signing_token`
- **THEN** `SECURITY.md` lists `gitlab_project_hook.this[*].signing_token` as stored in state

#### Scenario: Service account token
- **WHEN** a service account declares a token
- **THEN** `SECURITY.md` lists `gitlab_group_service_account_access_token.this[*].token` and `gitlab_project_service_account_access_token.this[*].token` as stored in state, with their rotation

#### Scenario: Group application secret
- **WHEN** a group declares an application
- **THEN** `SECURITY.md` lists `gitlab_group_application.this[*].secret` as stored in state, with its rotation

### Requirement: Output set
The module SHALL expose exactly these outputs:
- `groups`, `projects`;
- `group_variables_ids`, `project_variables_ids`;
- `deploy_tokens`, `project_deploy_tokens`;
- `pipeline_schedule_ids`, `pipeline_trigger_tokens`;
- `gitlab_runners`, `gitlab_runner_tokens`;
- `group_access_tokens`, `project_access_tokens`;
- `service_accounts`, `service_account_tokens`;
- `group_applications`, `group_application_secrets`;
- `kubernetes_agent_tokens`.

Every output carrying a token or a client secret SHALL be `sensitive`, and none SHALL echo a variable value or a secure file.

#### Scenario: Removed output referenced
- **WHEN** a caller upgrading from v12 references `module.<name>.all_tokens` or `module.<name>.group_variables`
- **THEN** the plan fails with an unsupported attribute error, and the upgrade note names the replacement output

#### Scenario: Token output displayed
- **WHEN** `tofu output` is run without `-json` on a root module re-exporting `deploy_tokens`
- **THEN** the value is shown as `<sensitive>`

#### Scenario: Nested tokens in the shared outputs
- **WHEN** group `platform` declares the deploy token `registry` and `deploy_tokens` also declares a standalone token
- **THEN** `deploy_tokens` holds both, keyed `platform:registry` and `"<entry>_<group>"`
