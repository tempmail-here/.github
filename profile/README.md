[![TempMail.here](https://tempmail.here/media/tempmail-logo-240.webp)](https://tempmail.here/)

# TempMail.here for developers

[TempMail.here](https://tempmail.here/) gives you temporary inboxes for testing email delivery. Check a sign-up notification in your own staging app, inspect an attachment or save an original EML to diagnose formatting problems.

[Developer Center](https://tempmail.here/docs/) · [API reference and examples](https://github.com/tempmail-here/tempmail-api) · [OpenAPI 3.1](https://github.com/tempmail-here/tempmail-api/blob/main/openapi.json)

## Make your first request

Create a read-only [API key](https://tempmail.here/account/api-keys/) with active Premium. Store it in the TEMPMAIL_KEY environment variable on your server. Check your remaining allowance before polling.

```sh
curl --fail --silent --show-error https://tempmail.here/api/v1/usage -H "Authorization: Bearer $TEMPMAIL_KEY"
```

Usage checks count toward the minute limit and leave your monthly allowance unchanged. Each successful inbox, message or download request costs one call, including an empty message list. Use a write key only when creating or deleting resources.

## Install an SDK

Run npm, Composer or Go commands in your project. For Python, download the linked wheel and verify it against the release’s `SHA256SUMS`. For Java, .NET and Rust, clone the linked SDK repository first.

| Language | Installation |
| --- | --- |
| [Python 3.11+](https://github.com/tempmail-here/tempmail-python) | [Wheel](https://github.com/tempmail-here/tempmail-python/releases/tag/v0.1.0) · `python -m pip install ./tempmail_here-0.1.0-py3-none-any.whl` |
| [JavaScript and TypeScript on Node.js 22+](https://github.com/tempmail-here/tempmail-node) | [npm](https://www.npmjs.com/package/@tempmail-here/sdk) · `npm install @tempmail-here/sdk@0.1.0` |
| [PHP 8.2+](https://github.com/tempmail-here/tempmail-php) | Enable cURL and run `composer require tempmail-here/sdk:0.1.0`. |
| [Go 1.23+](https://github.com/tempmail-here/tempmail-go) | `go get github.com/tempmail-here/tempmail-go@v0.1.0` |
| [Java 17+](https://github.com/tempmail-here/tempmail-java) | Run `mvn clean install` in the SDK checkout and add `here.tempmail:tempmail-java:0.1.0` to your project. |
| [.NET 8+](https://github.com/tempmail-here/tempmail-dotnet) | From your project, run `dotnet add reference ../tempmail-dotnet/src/TempMail.Here.csproj`. |
| [Rust](https://github.com/tempmail-here/tempmail-rust) | Add `tempmail-here = { path = "../tempmail-rust" }` under `[dependencies]` in Cargo.toml. |

[Try the offline examples](https://github.com/tempmail-here/tempmail-examples) to learn cursor pagination in each language without using an API key.

All seven clients list available domains, manage inboxes, wait for messages with a fixed budget, read message text and download attachments or original emails.

## Privacy and support

Use only inboxes and applications you are authorized to test. Check expiresAt before relying on an address. Keep keys out of browser code, logs and issue reports. Treat incoming content as untrusted. Read our [privacy policy](https://tempmail.here/privacy-policy/).

For account help or private security reports, email [support@tempmail.here](mailto:support@tempmail.here). For client bugs, open an issue in the relevant repository with synthetic data.

[YouTube](https://www.youtube.com/@tempmailhere) · [Facebook](https://www.facebook.com/profile.php?id=61597319084825)
