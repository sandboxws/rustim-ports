# heck, in Rustim

An unofficial port of [heck](https://github.com/withoutboats/heck) 0.5.0 to
[Rustim](https://github.com/sandboxws/rustim). It is the source of the
crates.io release, from commit
[`0706933`](https://github.com/withoutboats/heck/tree/070693322aee7c5c7fbee7c9964bf8d7d3a29c96)
(the repository has no tag for it), with its Rust translated to Rustim. The
library is the work of heck's authors. For real use, depend on `heck` from
crates.io.

## How it was made

1. **Upstream, as it is.** The first commit of `heck/` in this repo.
2. **`rim import`**, with no change by hand. All 238 items were written as
   Rustim, and none was kept as Rust.
3. **Polish**:
   - each of the eight case traits and its impl for `str` became one
     extension trait: `pub trait ToSnakeCase: ToOwned for str`;
   - each wrapper's `Display` impl moved into the wrapper's body, and its
     `fmt` got an indented body where `rim import` had wrapped the call over
     six lines;
   - the `where` clause of `transform` was split over lines;
   - the format strings interpolate: `write(f, "{c.to_uppercase()}")`.

   The tests stay as upstream wrote them, one `t!` line each. `macro_rules!`
   bodies are raw Rust in Rustim.

## Checks

| Check | Result |
|---|---|
| `rim test` (Rust 1.100) | 111 unit and 16 doc tests pass, as upstream's do |
| Public API, `cargo public-api` on `rim eject`'s output | 155 lines, as for upstream. Four differ in spelling only: the `impl … for str` methods of the snake, lower camel, title and upper camel cases return `Self::Owned` where upstream wrote `String`. An extension trait has one signature for both halves. For `str`, `Self::Owned` is `String`. |
| `cargo semver-checks` against upstream | 208 checks pass: no semver update required |
| `rim clippy --all-targets` (Rust 1.100) | The same four findings as upstream's own source (three `doc_lazy_continuation`, an unexpected `cfg` value) |
| `rim fmt --check` | Passes |
| Inside `rim` | `rim`, built with this port in place of heck through `[patch.crates-io]`, passes its own test suite. heck runs there inside clap's derive macro. |

heck has no benchmarks.

## Size

Lines that are not blank and not only a comment, and characters outside
comments and whitespace, in `src`:

| | Lines | Characters |
|---|---|---|
| Rust (upstream) | 510 | 13,633 |
| Rustim, as imported | 422 (−17%) | 13,077 (−4%) |
| Rustim, polished | 380 (−25%) | 12,345 (−9%) |

## Side by side

```rust
/// This trait defines a snake case conversion.
pub trait ToSnakeCase: ToOwned {
    /// Convert this type to snake case.
    fn to_snake_case(&self) -> Self::Owned;
}

impl ToSnakeCase for str {
    fn to_snake_case(&self) -> String {
        AsSnakeCase(self).to_string()
    }
}

/// This wrapper performs a snake case conversion in [`fmt::Display`].
pub struct AsSnakeCase<T: AsRef<str>>(pub T);

impl<T: AsRef<str>> fmt::Display for AsSnakeCase<T> {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        transform(self.0.as_ref(), lowercase, |f| write!(f, "_"), f)
    }
}
```

```
/// This trait defines a snake case conversion.
pub trait ToSnakeCase: ToOwned for str
  /// Convert this type to snake case.
  fn to_snake_case(self) -> Self.Owned = AsSnakeCase(self).to_string()

/// This wrapper performs a snake case conversion in [`fmt::Display`].
pub struct AsSnakeCase[T: AsRef[str]](pub T)

  impl fmt.Display
    fn fmt(self, f: &mut fmt.Formatter) -> fmt.Result
      transform(self.0.as_ref(), lowercase, f => write(f, "_"), f)
```

## Running the checks

With `rim` 1.0.0 on the `PATH`, in this directory:

```
rim test
rim clippy --all-targets -- -D warnings
rim fmt --check
```

## License

MIT or Apache-2.0, at your option, as upstream:
[LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE). Each file of
`src` was changed: translated from upstream's Rust to Rustim.
