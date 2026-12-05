# Changelog

## [1.1.0] - 2026-12-05

### New Behaviors

* Use interleaving DO and DUM sections for unified treatment of low memory pages
    - The `merlin6502` language server will now handle it
* The `BUF` label is never treated as an equivalence, so it can be exported
    - As a side effect `BUFOFS` is handled a little differently
* Use a 3-state switch to handle `ENDCON` in a more comprehensible way
* Modify handling of `ZERO` patches

### Fixes

* Update some comments for clarity
* Improve formatting of low memory sections

## [1.0.1] - 2026-11-22

### Fixes

Improve some formatting, especially to help editors identify docstrings

## [1.0.0] - 2026-11-21

Initial Release