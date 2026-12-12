# strings

String utilities for [NEXA](https://github.com/NEXA-New-Language/nexa):
join, repeat, search, replace, trim, pad, ASCII case conversion, and
word wrap. This is an official seed package of the NEXA package index.

NEXA has no substring or character-access builtin, so everything here is
built from the string operations the language does provide:
concatenation, `==`, `len()`, and `split()`. Every action is prefixed
with `str_`, because imported action names share one global namespace.

## Usage

Add the package to your project:

```sh
nexa add strings
```

Then import it and call the `str_` actions:

```nexa
import strings

print(str_trim("  hello  "))                        // hello
print(str_join(["a", "b", "c"], ", "))              // a, b, c
print(str_to_upper("nexa"))                         // NEXA
print(str_wrap("the quick brown fox jumps over", 12))
print(str_pad_left("42", 5))                        //    42
```

`str_wrap` above prints:

```text
the quick
brown fox
jumps over
```

## API

| Action | Description |
| --- | --- |
| `str_join(parts, sep)` | Join an array of strings with `sep` between elements. An empty array joins to `""`. |
| `str_repeat(text, count)` | Repeat `text` `count` times. `count <= 0` gives `""`. |
| `str_contains(text, needle)` | True if `needle` occurs in `text`. An empty needle is always contained. |
| `str_starts_with(text, prefix)` | True if `text` begins with `prefix`. An empty prefix always matches. |
| `str_ends_with(text, suffix)` | True if `text` ends with `suffix`, including suffixes that overlap an earlier occurrence (`str_ends_with("aaa", "aa")` is true). An empty suffix always matches. |
| `str_count_occurrences(text, needle)` | Number of non-overlapping occurrences. An empty needle counts as 0. |
| `str_replace(text, needle, replacement)` | Replace every non-overlapping occurrence. An empty needle leaves `text` unchanged. |
| `str_remove_prefix(text, prefix)` | Remove `prefix` from the start; unchanged if not present or empty. |
| `str_remove_suffix(text, suffix)` | Remove `suffix` from the end; unchanged if not present or empty. |
| `str_index_of(text, needle)` | Byte offset of the first occurrence, or -1. An empty needle matches at 0. |
| `str_last_index_of(text, needle)` | Byte offset of the last non-overlapping occurrence, or -1. An empty needle matches at `len(text)`. |
| `str_trim_left(text)` | Remove leading spaces, tabs, newlines, and carriage returns. |
| `str_trim_right(text)` | Remove trailing spaces, tabs, newlines, and carriage returns. |
| `str_trim(text)` | Remove leading and trailing whitespace (as above). Interior whitespace is preserved; all-whitespace input trims to `""`. |
| `str_is_empty(text)` | True if `text` is `""`. |
| `str_is_blank(text)` | True if `text` is empty or all whitespace (as above). |
| `str_pad_left(text, width)` | Pad with spaces on the left to `width` bytes. Unchanged if already at least `width` bytes. |
| `str_pad_right(text, width)` | Pad with spaces on the right to `width` bytes. Unchanged if already at least `width` bytes. |
| `str_center(text, width)` | Center in a field `width` bytes wide, padding with spaces; an odd extra space goes on the right. Unchanged if already at least `width` bytes. |
| `str_to_upper(text)` | Uppercase ASCII `a`-`z`; everything else unchanged. |
| `str_to_lower(text)` | Lowercase ASCII `A`-`Z`; everything else unchanged. |
| `str_words(text)` | Split into words separated by runs of spaces, tabs, newlines, or carriage returns. Empty/all-whitespace input gives an empty array. |
| `str_count_words(text)` | Number of words, as in `str_words`. |
| `str_wrap(text, width)` | Wrap to lines of at most `width` bytes at word boundaries, joined with `"\n"`. Whitespace runs collapse to single spaces. `width < 1` returns `text` unchanged; empty/all-whitespace input wraps to `""`. |

## Honest limits

- **`len()` counts UTF-8 bytes, not characters.** `len("hello")` is 5,
  but `len("あいう")` is 9 (3 bytes per character) and `len("😀")` is 4.
  Widths (`str_pad_left`, `str_center`, `str_wrap`, ...) and offsets
  (`str_index_of`, `str_last_index_of`) follow `len()`, so they are
  measured in bytes. For example, `str_pad_left("あ", 5)` is `"  あ"`
  (2 spaces + 3 bytes), and `str_index_of("あいx", "x")` is 6.
- **Occurrences are non-overlapping**, matching `split()`.
  `str_count_occurrences("aaa", "aa")` is 1, not 2, and
  `str_last_index_of("aaa", "aa")` is 0, not 1. (`str_ends_with` and
  `str_remove_suffix` are the exception: they handle overlapping
  suffixes correctly.)
- **Case conversion is ASCII-only.** Non-ASCII letters are left
  unchanged: `str_to_upper("あa")` is `"あA"`.
- **No substring or character access exists in NEXA**, so there is no
  `str_reverse`, `str_char_at`, or arbitrary slicing, and `str_wrap`
  cannot break a single word longer than `width` — such a word is
  placed on its own line unbroken.
- **Whitespace means space, tab, newline, and carriage return.**
  Other Unicode spaces are not treated as whitespace.
- Trimming removes one character at a time and `str_to_upper` /
  `str_to_lower` make one pass per letter, so very long strings are
  slower than a builtin would be. For ordinary text this is fine.

## Tests

```sh
nexa test
```

## License

MIT. See [LICENSE](LICENSE).
