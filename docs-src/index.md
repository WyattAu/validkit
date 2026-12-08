# validkit documentation

 validkit is a validation kit for Rust services: typed newtypes that replace hand-rolled `is_valid_*` checks with parse-once, use-everywhere domain primitives — emails, URLs, E.164 phones, cron expressions, tenant slugs, locale tags, feature-flag names, and S3 names.

## What it guarantees

Every type validates its invariants at construction and can never hold an invalid value afterwards. A function taking `EmailAddr` cannot receive a malformed address; the type system carries the check instead of a code review convention.

## The nine types

`EmailAddr` (RFC 5321 + IDNA), `HttpsUrl`, `PhoneE164`, `CronExpr`, `TenantIdSlug`, `LocaleTag` (BCP 47), `FlagName`, `BucketName` and `ObjectKey` (S3 rules). Full per-type guarantees on the [types page](/docs/types.html).

## Where to start

- [Quickstart](/docs/quickstart.html): parse-once usage and the feature-flag matrix.
- [Types](/docs/types.html): every validator, spelled out.
- [OpenAPI and derive](/docs/openapi-derive.html): JSON Schema that mirrors the runtime checks, and the `#[derive(Validated)]` macro.
- [FAQ](/docs/faq.html): `no_std`, unsafe policy, and error behavior.

## Install

```sh
cargo add validkit
```

Current release: 1.4.0. API reference on [docs.rs/validkit](https://docs.rs/validkit); source on [GitHub](https://github.com/WyattAu/validkit).
