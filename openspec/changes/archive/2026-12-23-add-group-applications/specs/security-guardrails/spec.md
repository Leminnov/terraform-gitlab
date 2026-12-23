# security-guardrails Delta

## ADDED Requirements

### Requirement: Application redirects over TLS
The module SHALL warn when a line of an application's `redirect_url` uses `http://` with a host other than `localhost`, `127.0.0.1` or `[::1]`, because the authorization code would travel in clear.

#### Scenario: Plain HTTP callback
- **WHEN** group `platform` sets the application `console` with `redirect_url = "http://console.example.com/callback"`
- **THEN** the plan succeeds with a warning naming `platform:console` and asking for `https://`

#### Scenario: Local development callback
- **WHEN** an application sets `redirect_url = "http://localhost:8080/callback"`
- **THEN** no warning is emitted
