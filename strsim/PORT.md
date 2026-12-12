# strsim, in Rustim

An unofficial port of [strsim](https://github.com/rapidfuzz/strsim-rs)
0.11.1 to [Rustim](https://github.com/sandboxws/rustim). It is the source of
the crates.io release, from commit
[`76c5a90`](https://github.com/rapidfuzz/strsim-rs/tree/76c5a900e6e12cfc605eee5ab6e36300384c8682)
(one commit after the tag `v0.11.1`), with its Rust translated to Rustim.
The library is the work of strsim's authors. For real use, depend on
`strsim` from crates.io.

## How it was made

1. **Upstream, as it is.** The first commit of `strsim/` in this repo.
2. **`rim import`**, with no change by hand. All 171 items were written as
   Rustim, and none was kept as Rust.
3. **Polish**:
   - the 96 tests became `test` blocks, with upstream's names;
   - the trait impls of `StrSimError` and `RowId` moved into those types'
     bodies;
   - long `where` clauses were split over lines;
   - one closure trails its call, and one format string interpolates;
   - three functions of one expression, which `rim import` had wrapped
     over lines, have an indented body instead.

   Outside the tests, the Rust that `rim` generates from the polished port
   is the import's, apart from that format string.

## Checks

| Check | Result |
|---|---|
| `rim test` (Rust 1.100) | 88 unit, 8 integration and 11 doc tests pass, as upstream's do. The test names are upstream's. |
| Public API, `cargo public-api` on `rim eject`'s output | The same 33 lines as for upstream |
| `cargo semver-checks` against upstream | 208 checks pass: no semver update required |
| `rim clippy --all-targets` (Rust 1.100) | The same two findings as upstream's own source (`needless_lifetimes`, `implicit_saturating_sub`) |
| `rim fmt --check` | Passes |
| `rim bench` (nightly) | Within 0.5% of upstream on all ten benchmarks |
| Inside `rim` | `rim`, built with this port in place of strsim through `[patch.crates-io]`, passes its own test suite |

## Size

Lines that are not blank and not only a comment, and characters outside
comments and whitespace, in `src`, `tests` and `benches`:

| | Lines | Characters |
|---|---|---|
| Rust (upstream) | 1,108 | 24,175 |
| Rustim, as imported | 822 (−26%) | 23,023 (−5%) |
| Rustim, polished | 729 (−34%) | 22,438 (−7%) |

## Side by side

```rust
pub fn generic_levenshtein<'a, 'b, Iter1, Iter2, Elem1, Elem2>(a: &'a Iter1, b: &'b Iter2) -> usize
where
    &'a Iter1: IntoIterator<Item = Elem1>,
    &'b Iter2: IntoIterator<Item = Elem2>,
    Elem1: PartialEq<Elem2>,
{
    let b_len = b.into_iter().count();

    let mut cache: Vec<usize> = (1..b_len + 1).collect();

    let mut result = b_len;

    for (i, a_elem) in a.into_iter().enumerate() {
        result = i + 1;
        let mut distance_b = i;

        for (j, b_elem) in b.into_iter().enumerate() {
            let cost = usize::from(a_elem != b_elem);
            let distance_a = distance_b + cost;
            distance_b = cache[j];
            result = min(result + 1, min(distance_a, distance_b + 1));
            cache[j] = result;
        }
    }

    result
}
```

```
pub fn generic_levenshtein[a, b, Iter1, Iter2, Elem1, Elem2](a: &a Iter1, b: &b Iter2) -> usize
  where &a Iter1: IntoIterator[Item = Elem1],
    &b Iter2: IntoIterator[Item = Elem2],
    Elem1: PartialEq[Elem2]
  let b_len = b.into_iter().count()

  let mut cache: Vec[usize] = (1..b_len + 1).collect()

  let mut result = b_len

  for (i, a_elem) in a.into_iter().enumerate()
    result = i + 1
    let mut distance_b = i

    for (j, b_elem) in b.into_iter().enumerate()
      let cost = usize.from(a_elem != b_elem)
      let distance_a = distance_b + cost
      distance_b = cache[j]
      result = min(result + 1, min(distance_a, distance_b + 1))
      cache[j] = result

  result
```

## Running the checks

With `rim` 1.0.0 on the `PATH`, in this directory:

```
rim test
rim clippy --all-targets -- -D warnings
rim fmt --check
rim bench          # needs nightly: upstream's benchmarks use #![feature(test)]
```

## License

MIT, as upstream: [LICENSE](LICENSE), with upstream's copyright notice.
