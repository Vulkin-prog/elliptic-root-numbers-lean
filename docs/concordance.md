# Source concordance

Brice Pouly, [Elliptic root numbers and a signed squarefree variance for a quartic Liouville correlation](https://doi.org/10.5281/zenodo.24578917). The statement headings and source locations refer to the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) Zenodo release. This index pairs the printed headings with TeX environments in input order. It includes 19 entries. Labels, when shown, are taken from the statement. A heading may introduce an external input, a conditional statement or a result proved in the paper. The index records their locations without assigning proof status.

Page numbers count PDF pages starting at one. File paths are relative to the root of the source ZIP. [The machine-readable index](statements.json) includes full paths and SHA-256 digests of the inclusive line spans, with LF line endings and no final newline. The `refs` field lists explicit LaTeX cross-references in the statement only. It does not describe the proof dependencies.

## `Elliptic_Root_Numbers_and_Signed_Variance.pdf`


### `Elliptic_Root_Numbers_and_Signed_Variance_sources/geometry.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 2.1 | 3 | 12–20 | `reader` |
| Proposition 2.2 | 4 | 65–67 | `cond` |
| Proposition 2.3 | 4 | 74–80 | `witness` |

### `Elliptic_Root_Numbers_and_Signed_Variance_sources/short_parameters.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 2.4 | 5 | 4–6 | `shortprime` |
| Proposition 2.5 | 6 | 37–45 | `shortprod` |
| Corollary 2.6 | 7 | 75–81 | `Agreement on moving progressions` |

### `Elliptic_Root_Numbers_and_Signed_Variance_sources/twists.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Proposition 3.1 | 8 | 31–46 | `twist` |

### `Elliptic_Root_Numbers_and_Signed_Variance_sources/raw_inversion.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 3.2 | 10 | 21–29 | `Inversion for raw prime parameters` |
| Theorem 3.3 | 11 | 87–96 | `Two tests on 512 prime parameters` |

### `Elliptic_Root_Numbers_and_Signed_Variance_sources/inversion.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 4.1 | 12 | 13–19 | `inv` |
| Lemma 4.2 | 13 | 38–52 | `primeav` |

### `Elliptic_Root_Numbers_and_Signed_Variance_sources/variance.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 5.1 | 15 | 17–23 | `variance` |

### `Elliptic_Root_Numbers_and_Signed_Variance_sources/stability.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 7.1 | 18 | 3–14 | `stab` |
| Lemma 7.2 | 18 | 25–43 | `Retained frequencies and their means` |
| Lemma 7.3 | 19 | 95–100 | `Absorption of the interfering components` |
| Lemma 7.4 | 21 | 166–184 | `Weighted counting` |

### `Elliptic_Root_Numbers_and_Signed_Variance_sources/minimum.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 8.1 | 23 | 11–32 | `boxmin` |
| Corollary 8.2 | 23 | 34–44 | `onethird` |

### `Elliptic_Root_Numbers_and_Signed_Variance_sources/marked_law.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem A.1 | 26 | 11–22 | `markedlaw` |

## Reproduce the source check

Run `python3 scripts/check_sources.py` from the project root, or supply a directory containing the original ZIP and PDF files as its argument. It checks every artifact against [the pinned release](source.json), reads the TeX in memory and verifies the span digests. This is a source-integrity check. Correct interpretation of every statement still requires reading the paper.
