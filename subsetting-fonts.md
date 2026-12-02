# Subsetting fonts

## fonttools subset

We recommend the `fonttools subset` command:

- It’s designed to be a one-stop solution for producing subset web fonts.
  - It has some opininated defaults, for example, `--no-notdef-outline`.
- It’s a utility of the Python package, `fonttools`.
- See https://fonttools.readthedocs.io/en/latest/ for how to install the package.
  - Reading or writing WOFF2 requires the `woff` [extra dependencies](https://fonttools.readthedocs.io/en/latest/optional.html). For example, `pip install fonttools[woff]`.

For the command’s documentation:

```console
fonttools subset --help
```

An excerpt of the options that are the most relevant to character set subsetting:

```console
--text=<text>
  Specify characters to include in the subset, as UTF-8 string.

--text-file=<path>
  Like --text but reads from a file. Newline character are not added to
  the subset.

--unicodes=<XXXX>[,<XXXX>...]
  Specify comma/whitespace-separated list of Unicode codepoints or
  ranges as hex numbers, optionally prefixed with 'U+', 'u', etc.
  For example, --unicodes=41-5a,61-7a adds ASCII letters, so does
  the more verbose --unicodes=U+0041-005A,U+0061-007A.
  The special strings '*' will choose all Unicode characters mapped
  by the font.

--unicodes-file=<path>
  Like --unicodes, but reads from a file. Anything after a '#' on any
  line in the file is ignored as comments.
```

## hb-subset

A more low-level solution is `hb-subset`, a utility of the HarfBuzz library:

- It’s maintained largely by the same group of developers, and it’s faster because it’s written in C++ rather than Python.
- However, it has fewer options. In particular, the WOFF2 compression for web fonts needs to be done with a separate tool.
- See https://harfbuzz.github.io/install-harfbuzz.html for how to install the library.
  - If you’re on macOS, we recommend using Homebrew: https://formulae.brew.sh/formula/harfbuzz.

For the command’s documentation:

```console
hb-subset --help
```

An excerpt of the options that are the most relevant to character set subsetting:

```console
  -t, --text=string                                                   Specify text to include in the subset. Use --text-=... to subtract codepoints from the current set.
  --text-file=filename                                                Specify file to read text from
  -u, --unicodes=list of hex numbers/ranges or *                      Specify Unicode codepoints or ranges to include in the subset. Use * to include all codepoints.
                                                        --unicodes-=... can be used to subtract codepoints from the current set.
                                                        For example: --unicodes=* --unicodes-=41,42,43 would create a subset with all codepoints
                                                        except for 41, 42, 43.
  --unicodes-file=filename                                            Specify file to read Unicode codepoints or ranges from
```
