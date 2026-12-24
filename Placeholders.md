# Emilanchiki placeholder syntax (EPS)

This document defines what syntax we use for placeholders in programs.

## General terms

- All placeholders are put inside single curly brackets without any nesting allowed. For instance `{number}` expects any number inserted inside it.
- Special characters and sequences of them are the following ones:
  - **|**: alternation character delimiting several options placeholder can hold. For instance `{string | number}` expects either any string to be placed in it or a number.
  - **,...**: ellipsis denoting that argument of this kind can be repeated 1 or more times delimited by commas without spaces around them. In `{section,...}` one or more comma-separated section names are expected (like for `--help` option). Ellipsis has higher precedence than `|` meaning that in `{string|number,...}` we expect either one string or 1 or more numbers delimited by comma.
- Placeholder arguments should denote either what is intended to be put inside them or just state a literal possible value (in which case it must be single quoted). Escaping two operators shown above can be done by quoting them with single quotes like `'|'`.
- Besides escaping operators themselves single quotes can be escaped with `\` like `\'` too but those escapes can just happen inside single quotes.
- Placeholder items outside of single quotes cannot contain any special characters inside them, and should consist of just English letters separated by underscores for easier selection in text editors.
- Although placeholders do a similar task to regular expressions by specifying expected argument format they are much simpler and focused on readability rather then format completeness.

## Placeholder keywords

For basic data-types we use the following placeholder keywords inside them (any substituted values are meant to be unlimited in terms of memory consumption unless noted otherwise):

- **boolean**: any boolean
- **number**: any number
  - **integer**: any integer
  - **float**: any float
- **string**: any string
  - **file**: path to any file
  - **directory**: path to any directory
