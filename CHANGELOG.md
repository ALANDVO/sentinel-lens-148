# Changelog

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint




### 1.1.1 — Q3/Q7 triage fixes (in progress)

- **Q3 negation detection**: Added negation pattern matching (`out of scope`, `not in scope`, `not verified`, `unverified`, `unknown asset`) before matching positive signals. Findings explicitly saying the asset is out of scope now correctly receive Q3=NO.
- **Q7 never-submit signal expansion**: Added `clickjacking`, `selfxss`, `self xss` variants to the never-submit signals list. Added text normalization (strip hyphens, collapse whitespace) for signal matching. Findings containing `clickjacking`, `self XSS`, or `selfxss` now correctly match the never-submit list.


## 1.1.2 — Q1 signal substring fix

- **Q1 signal matching**: Fixed substring false positives where signal words like "GET" matched within "target" via substring inclusion. Changed signal matching to use word-splitting and exact token matching after normalizing whitespace. This prevents false positives where common words containing signal substrings cause incorrect Q1 verdicts.

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
