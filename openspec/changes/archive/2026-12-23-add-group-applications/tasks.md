# Tasks

## 1. Module

- [x] 1.1 `versions.tf` and every `required_providers` copy (examples, integration fixture): `~> 19.6`.
- [x] 1.2 `variables.tf`: `groups[*].applications` with its description and the two validations; `locals.tf`: the flattened map; `access.tf`: `gitlab_group_application.this`; `main.tf` header.
- [x] 1.3 `outputs.tf`: `group_applications` and the sensitive `group_application_secrets`.
- [x] 1.4 `checks.tf`: `application_redirect_tls`.

## 2. Tests

- [x] 2.1 `tests/groups.tftest.hcl`: keys, arguments, defaults, outputs and their sensitivity, several redirect URLs, one rejected-input run per validation (scopes: both unknown and empty).
- [x] 2.2 `tests/guardrails.tftest.hcl`: a run that warns and a loopback run that does not.
- [x] 2.3 `tests/integration/`: an application on the tree's root group, its client ID checked against GitLab by `run.sh`.

## 3. Documentation

- [x] 3.1 `examples/complete`: an application, its outputs and README lines.
- [x] 3.2 `CHANGELOG.md` with the upgrade note; README (features, requirements, guardrails, limitations); `SECURITY.md` (state, outputs, rotation); `AGENTS.md`, `TESTING.md` and `openspec/config.yaml` provider statements.

## 4. Verification

- [x] 4.1 `tofu fmt`, `tofu validate` (module and examples), `tflint --recursive`, `mise run test`, also on OpenTofu 1.11.14; `mise run spec-validate`; `pre-commit run -a`.
- [x] 4.2 Plan against a real group with an `import` block for an existing application: 1 to import, nothing to add, change or destroy.
- [x] 4.3 `mise run test-integration` on the sandbox (maintainer, before the release).
- [x] 4.4 README compatibility row for 14.0.0, with the result of 4.3.
