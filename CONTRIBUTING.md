# Contributing to TempMail.here

Start with the [Developer Center](https://tempmail.here/docs/) and [API contract](https://github.com/tempmail-here/tempmail-api). For a new feature, explain the developer task, proposed interface, quota cost and failure behavior in an issue first.

1. Fork the affected repository and create a branch. Use the setup commands in its README.
2. Add a failing test with synthetic data. Never use real keys, inboxes or captured email. Keep examples runnable without paid calls in CI.
3. Add the smallest compatible change. Check cancellation, timeouts, pagination, nulls, binary responses and safe handling of uncertain writes.
4. Run the suite and package checks. Update examples, CHANGELOG and any affected contract fixtures or coverage entries.
5. Open a pull request with an English summary, test evidence, compatibility notes and links to related changes. Identify anything unverified.

Do not report vulnerabilities publicly. See [Security](SECURITY.md). Contributions are accepted under the repository's MIT license.
