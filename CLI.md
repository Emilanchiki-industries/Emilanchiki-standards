# CLI Emilanchiki standard (CLIES)

> Clarity over shortcuts.

This document defines how our CLIs should look like in order to conform our requirements. Words should and must here can be treated as synonyms. IOW, should here is the same as must.

Not all requirements can be written by words. Word explanations are for readers to quicker grasp the idea, while regular expressions can and must be used for formal format specification of the thing we talk about.

## General terms

- Long options are the default and must always be supplied first meaning that if we run out of letters for short options it's not a big deal as we all the time have long ones. Long options (if consist of several words) must separate them with dashes and always start with double dash like `--my-option`. They can end with one or more digits, but cannot start with them or have non last words ending with them. Formally each long option must conform this regex: `--([a-z]+)(-[a-z]+)*[0-9]*`.
- Short options, e.g. `-h`, must be provided as shortcuts to long ones and always consist of just one lower-case letter. We don't want our users to guess what letter case to use to write a short option so we deny different cases for short options. As expected they must always start with one dash. Formally they should conform this regex: `-[a-z]`.
- Despite convenience of joining several short options together we forbid such thing in our CLI to let users clearly see what options are supplied and not questioning whether something like `-abc` are three `-a -b -c` options or one option `-a bc` with an argument.
- Disregarding what kind of option we are dealing with (short or long) if it has value it must be separated from the option itself with equal sign. No other ways option and its value should be separated. This is because something like `--option argument` is ambiguous and it's not defined clearly by CLI call what `argument` is: is it an `--option` value or a standalone value?
- Options which expect several values at once must accept them as comma-separated value like `--help=introduction,notes` where `introduction` and `notes` are sections to show of the program help. No empty values are allowed. For anything else (where other separator is required or a complicated data structure) prefer references to files with that format provided.
- Duplicated options are not allowed and must cause program to fail before doing anything.
- End of options mark is always `--` after which everything passed is treated like program arguments we pass it to. There is no way of terminating program argument list and getting back to normal option interpretation.
- A program should be pipe-line oriented unless its impossible or not reasonable. The main input should be provided via a pipe all the time, additional ones tweaking program behaviour as positional arguments (which can be standalone ones, options, or options with values attached).
  - Programs which don't take pipeline input are classified as **starters** and should just product any output (in any form, even writing to file) to let further pipeline (if it goes after) transform it. As an example a program which produces random string can be called a starter.
  - Programs which do any transformations to input passed in as stdin are called **pipeline participants**. They can append something to passed in input, remove parts of it, sort and do other operations.
  - The ones which end the pipeline by performing operation without any output or producing output in a not-suitable-for-pipeline form are called **enders**.

## Mandatory options

- **--help** (shortcut: **-h**): provides a explanation for the program printing all sections of the help via a page reader
  - **--help={section,...}**: display specific sections of help for the program in a specified order
- **--version** (shortcut: **-v**): shows a version of the program
  - **--version={'major'|'minor'|'patch'}**: shows a version of the program
- **--validate**: validate CLI usage and print warnings and hints regarding more optimal CLI usage in `{warning_or_hint_id}:{option_position_in_list_of_arguments}:{warning_or_hint_text}` format.
- **--interactive**: build CLI command-line interactively via provided TUI where it's possible to add and remove options not referring to them explicitly. This functionality should be present to let users quicker grasp CLI and start using it faster rather than trying to read manual first and then somehow compose the end command-line.
