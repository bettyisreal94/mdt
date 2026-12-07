# Plan: Preserve original column order in output

## Problem

Columns in the output table are sorted alphabetically instead of keeping the
order they were defined in. For an input like:

```
| name   | role      |
|--------|-----------|
| kurisu | bassist   |
| betty  | guitarist |
: job = (t, r, i) => `r["name"] the r["role"]`
```

the output is currently sorted, but should be:

```
| name   | role      | job                 |
|--------|-----------|---------------------|
| kurisu | bassist   | kurisu the bassist  |
| betty  | guitarist | betty the guitarist |
```

## Root cause

Rows are stored as `std::collections::HashMap<String, String>`, which is
unordered. To get deterministic output, `dump` collects the column names across
all rows and then **sorts** them in `column_names`
(`src/parser.rs:187-198`, the `names.sort()` on line 196). This is why columns
come out alphabetically regardless of how they were written.

The desired order is:

1. original header columns, in the order they appear in the input header row;
2. extension columns, in the order the `:` extension lines are defined.

`extend` already builds each row by cloning the original row and appending
extensions in definition order, so the *intended* order is already the
insertion order of the map — we just need a map that preserves it.

## Approach

Replace `HashMap<String, String>` with `indexmap::IndexMap<String, String>`.
`IndexMap` keeps insertion order, which is exactly the order we want. It is
already present in the dependency tree (`indexmap` 2.14.2 in `Cargo.lock`), so
this is a small, low-risk change.

## Implementation steps

### 1. Add the dependency — `Cargo.toml`

Add `indexmap` to `[dependencies]`:

```toml
indexmap = "2"
```

### 2. `src/parser.rs`

- Replace `use std::collections::HashMap;` with `use indexmap::IndexMap;`.
- Change every `HashMap<String, String>` type reference to
  `IndexMap<String, String>`:
  - `parse` return type (line 11).
  - `extend` signature: `inlet`, `result`, and `extended` (lines 121-128).
  - `dump` signature (line 218).
  - The two `column_names`/`dump` width loops that iterate rows.
- In `parse` (line 49): `let mut row = IndexMap::new();` — headers are inserted
  in header order, so each row starts in the correct original order.
- In `extend` (lines 128, 137): `let mut extended = row.clone();` then
  `extended.insert(name.clone(), value);` already append extension columns in
  definition order on top of the original order — no logic change needed, just
  the type change.
- In `column_names` (lines 187-198): **delete `names.sort();`** (line 196).
  The existing first-appearance union logic
  (`if names.iter().all(|n| n != key)`) already preserves insertion order, which
  is the canonical order we want. All rows produced by `extend` share the same
  key order, so the first row's order is authoritative; the union only matters
  for the defensive "missing cell" case.
- `dump` itself needs no logic change: it iterates `names` in order, and the
  width lookup by name is order-independent.
- Update the doc comment on `column_names` (lines 184-186) and `dump`
  (lines 200-217) to say columns keep original/insertion order instead of being
  sorted.

### 3. `src/js.rs`

- Replace `use std::collections::HashMap;` with `use indexmap::IndexMap;`.
- Change `apply`'s `table`/`row` params and `build_table`/`build_row` signatures
  from `HashMap` to `IndexMap`.
- `build_row` (lines 87-99) now inserts JS object properties in order — harmless
  for the result but consistent with the rest.

### 4. Update tests — `src/parser.rs`

These tests assert the old sorted behavior and must be rewritten:

- `test_dump_basic_table` (lines 368-387): inserts `name`, `age`, `job`; the
  expected output must change from sorted (`| age | job | name |`) to insertion
  order (`| name  | age | job       |`).
- `test_dump_missing_cell_renders_empty` (lines 411-422): first row has
  `name`, `age`, second has `job`; expected output must change from sorted to
  first-appearance order (`| name | age | job |`).
- `test_dump_columns_are_sorted` (lines 424-432): this asserts the old sorted
  behavior. Rename it (e.g. `test_dump_columns_keep_insertion_order`) and change
  the expectation: with `zebra` inserted before `alpha`, output should be
  `| zebra | alpha |` instead of `| alpha | zebra |`.
- `test_dump_matches_parse_roundtrip` (lines 389-403) and
  `test_dump_empty_rows` should still pass unchanged.

Also add a focused regression test matching the `TASK.md` example: parse the
`name`/`role` table with a `job` extension and assert the dumped columns appear
as `name`, `role`, `job` in that order.

## Scope

Only column ordering is changed. Cell values, extension evaluation, width
padding, and error handling are untouched.

## Verification

- `cargo build` — compiles.
- `cargo test` (or `make test`) — all tests pass, including the rewritten dump
  tests and the new ordering regression test.
- Manual check: pipe the `TASK.md` example through `mdt.exe` and confirm the
  output column order is `name | role | job`.
