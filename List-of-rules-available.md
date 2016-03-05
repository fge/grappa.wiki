## Introduction

This page lists the available rules in two parts:

* rules to match text in the input;
* actions (stack manipulations).

Rules are further classified into rules which are terminal (ie, they do not delegate to any other rule) or composite (ie, they delegate their real matching to other rules and determine success according to the output of their subrules).

## Matching text

### Characters and code points

Those rules will match a single character or code point. Note that when a character is mentioned, this means a Java `char`; this means that such matchers won't reliably match code points outside the [BMP](https://en.wikipedia.org/wiki/Plane_(Unicode)#Basic_Multilingual_Plane).

| Rule | Example | Description |
| --- | --- | --- |
| `ch` | `ch('c')` | Matches a single character |
| `ignoreCase` | `ignoreCase('a')` | Matches a single character, case insensitive; please note that this matcher is locale dependent |
| `charRange` | `charRange('A', 'Z')` | Matches a character which is in the given range |
| `unicodeChar` | `unicodeChar(0x1f4ae)` | Matches a single code point |
| `unicodeRange` | `unicodeRange(0, 0x10ffff)` | Matches a range of code points |
| `anyOf` | `anyOf("abcdef")` | Matches one character among the ones in the given string literal |
| `noneOf` | `noneOf("\r\n")` | Matches one character _not_ among the ones in the given string literal |
| `ANY` | `ANY` | Matches any character, except U+FFFF |
| `cr` | `cr()` | Matches CR, ie `\r` |
| `lf` | `lf()` | Matches LF, ie `\n` |
| `wsp` | `wsp()` | Matches either a space or a tab (`\t`) |
| `alpha` | `alpha()` | Matches letters defined by ASCII (a to z, A to Z) |
| `digit` | `digit()` | Matches digits defined by ASCII (0 to 9) |
| `bit` | `bit()` | Matches 0 or 1 |
| `asciiChars` | `asciiChars()` | Matches all ASCII characters except for the NUL character, ie 0x01 to 0x7f |
