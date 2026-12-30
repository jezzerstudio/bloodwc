# bloodwc

A tiny [tokei](https://github.com/XAMPPRocky/tokei) clone written in
[Blood](https://blood-lang.org/), the pre-alpha systems language from Anomaly
(the OpenCode team). Built on 2026-12-30 against **Blood 0.0.28**, released
the same day. Blood is early pre-alpha with no backward compatibility, so
expect this code to need changes as the language moves.

## Usage

```
bloodwc [OPTIONS] [PATH...]

  -h, --help    this help
      --version version
```

Paths default to the current directory. Walking is recursive, `.git`
directories and binary files (NUL byte in the first 8 KiB) are skipped, and
the result is a summary table sorted by total lines, with a grand total:

```
--------------------------------------------------------------------------
 Language             Files       Lines        Code    Comments      Blanks
--------------------------------------------------------------------------
 Rust                    400       160000      128000        16000        16000
--------------------------------------------------------------------------
 Total                  2000       800000      640000        80000        80000
--------------------------------------------------------------------------
```

Languages: Rust, Python, JavaScript, TypeScript, Go, C, C++, Java, Blood,
Shell, HTML, CSS, JSON, Markdown — detected by extension, plus a shebang
sniff (`python`, `node`, `bash`/`zsh`/`sh`) for extensionless scripts.

A line with any code counts as code even with a trailing comment; a line
with only comment text counts as a comment; whitespace-only counts as blank.
The counter is a small state machine, not a parser, but it does track string
literals (including JS/TS template literals and Python triple-quoted
strings), so `//` or `#` inside a string is not mistaken for a comment.
Rust block comments nest; other C-like languages' do not.

## Limits — honest list

- **No `.gitignore` support.** Only `.git` is skipped, so `node_modules`,
  `target/`, vendored code etc. are counted unless you point bloodwc at
  narrower paths. This is the biggest difference from tokei in daily use.
- 14 languages, no per-file output, no JSON output, no stdin, single
  threaded, whole-file reads, symlinks are not followed.
- `.h` always counts as C, never C++. Blood is assumed to use `//` and
  `/* */` comments like its Rust-flavoured syntax suggests.
- Exotic literals can fool it: Rust raw strings (`r#"..."#`), C++ raw
  strings, heredocs, and regex literals containing comment markers are not
  modelled. Markdown code fences are not parsed; only `<!-- -->` counts as
  a comment there.
- Exit code 0 on success, 2 on an unknown flag or unreadable path.

## Build

```sh
# install Blood first: https://blood-lang.org/
blood test
blood build   # produces ./bloodwc (188 KB on Linux x86-64)
```

## Benchmark — honest numbers

Corpus: 2,000 synthetic files (Rust/Python/JavaScript/Go/Markdown),
800,000 lines, 8.9 MB. Same VM, 7 runs each, median wall time, output to
/dev/null. bloodwc's total line count was verified identical to `wc -l`.

| tool | time |
|---|---|
| bloodwc (code/comment/blank per language) | 110 ms |
| `find … -exec wc -l {} +` (total lines only) | 69 ms |

tokei was not installed on the benchmark VM, so no tokei number is claimed
here; tokei is parallel and gitignore-aware and would very likely win on a
real repository. What this proves is narrower: a useful CLI with a
string-aware comment state machine and tests compiles to a **188 KB**
binary with zero unsafe code, in a language that was eight days old when
this was written.

## License

MIT
