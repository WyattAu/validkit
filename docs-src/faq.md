# Frequently asked questions

## Is validkit usable from no_std?

Yes — the core types are `no_std` compatible (`extern crate alloc`). The optional integration features (`url`, `chrono`, `openapi`) pull in std; the leaf validators never do.

## Is there unsafe code?

No — `#![forbid(unsafe_code)]` at the crate root.

## What happens on invalid input?

Construction returns a typed error (`validkit::error::ValidError`); nothing panics, and no unchecked constructor exists on the public API.

## How is this different from writing my own regex checks?

The same checks, but carried by the type system: parse once at the boundary, then every function signature naming `EmailAddr` (for example) is correct without a single repeated `if`. The crate is the estate's L0 leaf for this pattern, exercised by estate-integration CI on every change.

## How is it licensed?

Dual-licensed MIT or Apache-2.0, at your option.
