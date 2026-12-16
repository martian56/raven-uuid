# Changelog

## 0.9.0 - 2026-12-16

- CI builds and tests against Raven 3.15.0. No code changes were needed.

## 0.8.0 - 2026-12-16

- CI builds and tests against Raven 3.14.0. Parsing already works on ASCII bytes, so the Unicode `is_digit` and `trim` changes do not affect it.

## 0.7.0 - 2026-12-15

- CI builds and tests against Raven 3.13.0.

## 0.6.0 - 2026-12-15

- CI builds and tests against Raven 3.12.0.

## 0.5.0 - 2026-12-14

- CI builds and tests against Raven 3.11.0.
- `Uuid.parse` measures its input in bytes, matching the byte reads that follow.

## 0.4.0 - 2026-12-06

- CI builds and tests against Raven 3.9.0.

## 0.3.0 - 2026-11-21

- Ported to Raven 3 syntax; requires Raven 3.0.1 or newer.

## 0.2.1 - 2026-07-15

- Reject UUID strings with misplaced hyphens.
- Add tests for parsing, formatting, seeded generation, versions, variants,
  ordering, equality, and hashing.
- Add CI on Linux and Windows.

## 0.2.0

- Implement `Eq`, `Hash`, `Ord`, and `ToString`.
- Add nil, max, simple, URN, comparison, and hash helpers.

## 0.1.0

- Add UUID v1, v4, and v7 generation.
- Add canonical and bare UUID parsing.
