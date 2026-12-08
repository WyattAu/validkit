# Quickstart

## How do I use validkit?

Parse once, store the newtype, pass it everywhere. The validator runs at the boundary; after that the type system guarantees validity.

```rust
use validkit::{EmailAddr, HttpsUrl, TenantIdSlug};

let email = EmailAddr::parse("alice@example.com").expect("valid");
assert_eq!(email.as_str(), "alice@example.com");

let url = HttpsUrl::parse("https://example.com").expect("valid");
assert!(url.as_str().starts_with("https://"));

let tenant = TenantIdSlug::parse("my-tenant").expect("valid");
```

## Which features exist?

| feature | enables |
|---|---|
| `std` (default) | std support |
| `serde` | transparent `Serialize`/`Deserialize` |
| `url` | `url` crate integration for `HttpsUrl` |
| `regex` | regex-backed validation (more precise) |
| `chrono` | timestamp type groundwork |
| `idna` | IDNA domain validation for emails |
| `openapi` | `JsonSchema` impls via `schemars` |
| `derive` | `#[derive(Validated)]` struct-field validation |
| `full` | the optional integrations above (not `derive`) |

The core is `no_std` compatible (`extern crate alloc`); enabling integrations does not remove that property from the leaf types.

## What does invalid input produce?

A typed parse error from the owning module (`validkit::error::ValidError`) — never a panic, never a silently-passing check.
