# Types and guarantees

## Which types ship, and what does each validate?

| Type | Validation |
|------|------------|
| `EmailAddr` | RFC 5321 + IDNA, injection-safe, single `@`, 254 chars max |
| `HttpsUrl` | `https` scheme only, no embedded credentials, host required |
| `PhoneE164` | E.164 `^\+[1-9]\d{1,14}$` |
| `CronExpr` | 5-field cron (`*` or `[\d,/\-]+`) |
| `TenantIdSlug` | 3–63 chars, `[a-z0-9-]`, no `..`, no `.lock` suffix |
| `LocaleTag` | BCP 47 `^[a-z]{2,3}(-[A-Za-z0-9]+)*$`, max 35 chars |
| `FlagName` | `^[a-z][a-z0-9_]*$` |
| `BucketName` | S3 bucket rules, not an IP address, 3–63 chars |
| `ObjectKey` | S3 object key: no `..` traversal, no leading `/`, ≤1024 chars |

## Why newtypes instead of validator functions?

A validator function is only as good as its call sites. A newtype moves the check to construction: parse the raw string once at the boundary (request deserialization, config load), and every downstream signature that names the type is correct by construction. Refactors cannot drop the check, because there is no unchecked path to the value.

## Where are the validators implemented?

Each module (`validkit::email`, `validkit::url`, `validkit::phone`, …) owns its type plus a plain `is_valid_*` function for cases where you genuinely only need the predicate. With the `regex` feature the regex-backed validators are more precise; without it, hand-written bounded checks keep the `no_std` core honest.
