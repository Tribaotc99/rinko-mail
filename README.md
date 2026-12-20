# Rinko Mail

Rinko Mail is an independent, non-commercial open-source developer toolkit for testing catch-all email routing, OTP extraction, webhook sinks and delivery logs in local software development.

Website: https://tribaotc99.github.io/rinko-mail/

## Scope

- Catch-all routing for development domains
- OTP/link extraction from plain text and HTML messages
- Local webhook sink and replayable message fixtures
- Delivery log diagnostics (MX/SPF/DKIM events)

## Configuration example

```toml
[route]
domain = "dev.example.test"
catch_all = true
forward_to = "sink@example.test"

[watch]
extract = ["otp", "links"]
webhook = "http://127.0.0.1:8787/email"
```
