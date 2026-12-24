# Emilanchiki placeholder syntax (EPS)

This document defines what syntax we use for placeholders in programs.

## General terms

- All placeholders are put inside single curle brackets without any nesting allowed. For instance `{number}` expects any number inserted inside it.
- Special characters and sequences of them are the following ones:
  - **|**: alternation character delimiting several options placeholder can hold. For instance `{string | number}` expects either any string to be placed in it or a number.
  - **,...**: ellipsis denoting that argument of this kind can be repeated 1 or more times delimited by commas without spaces around them. In `{section,...}` one or more comma-separated section names are expected (like for `--help` option).
- Placeholder arguments should denote either what is intended to be put inside them or just state a literal possible value (in which case it must be single quoted).
- Although placeholders do similar task to regular expressions by specifying expected argument format they are much simpler and focused on readability ather then format completeness.
