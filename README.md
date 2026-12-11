# Linear codes over GF(7), GF(8) and GF(9)

This repository holds generator matrices of nine linear codes, each in its own folder with a program that recomputes its minimum distance.

- q7-n78-k8-d56: a linear [78, 8, 56] code over GF(7); the lower bound listed at codetables.de on 2026-11-11 is 55. https://doi.org/10.5281/zenodo.24136306
- q7-n88-k8-d64: a linear [88, 8, 64] code over GF(7); the lower bound listed at codetables.de on 2026-11-10 is 63. https://doi.org/10.5281/zenodo.24098667
- q7-n90-k8-d65: a linear [90, 8, 65] code over GF(7); the lower bound listed at codetables.de on 2026-11-10 is 64. https://doi.org/10.5281/zenodo.24098671
- q7-n97-k8-d71: a linear [97, 8, 71] code over GF(7); the lower bound listed at codetables.de on 2026-11-11 is 70. https://doi.org/10.5281/zenodo.24132260
- q7-n98-k8-d72: a linear [98, 8, 72] code over GF(7); the lower bound listed at codetables.de on 2026-12-11 is 71. https://doi.org/10.5281/zenodo.25094528
- q8-n85-k6-d67: a linear [85, 6, 67] code over GF(8), with w a root of x^3 + x + 1; the lower bound listed at codetables.de on 2026-11-11 is 66. https://doi.org/10.5281/zenodo.24132262
- q8-n98-k7-d75: a linear [98, 7, 75] code over GF(8), with w a root of x^3 + x + 1; the lower bound listed at codetables.de on 2026-11-10 is 74. https://doi.org/10.5281/zenodo.24098673
- q8-n97-k8-d72: a linear [97, 8, 72] code over GF(8), with w a root of x^3 + x + 1; the lower bound listed at codetables.de on 2026-11-10 is 71. https://doi.org/10.5281/zenodo.24112842
- q9-n44-k7-d31: a linear [44, 7, 31] code over GF(9), with w a root of x^2 + 2x + 2; the lower bound listed at codetables.de on 2026-11-10 is 30. https://doi.org/10.5281/zenodo.24112844

The README.md of each folder gives the construction, the bounds listed at codetables.de with the time the table was read, and the checks.

On 2026-12-11 code marks were put around the formulas in the README.md files of the eight folders added in November 2026, so that GitHub displays them correctly; no word or number was changed. In these eight folders README.md, construction.json and MANIFEST.json therefore differ from the files of the same name in the Zenodo records.

## Verification

In a folder, run make and then python3 verify.py --release. This repeats the two exact computations of the minimum distance, by mindist and by SageMath, and compares every file listed in MANIFEST.json with its SHA-256 value there. SageMath is not included: it must be installed, and verify.py finds it through the environment variable SAGE_BIN or as sage on the PATH.

## Licence

The generator matrices and texts in this repository are licensed under the Creative Commons Attribution 4.0 International licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/legalcode), and the programs may also be used under the MIT licence, whose full text is in the LICENSE file of each folder.

## Citation

Each code is cited by its Zenodo record:

Cochinescu, Sebastian (2026). A linear [78, 8, 56] code over GF(7). Zenodo. https://doi.org/10.5281/zenodo.24136306

Cochinescu, Sebastian (2026). A linear [88, 8, 64] code over GF(7). Zenodo. https://doi.org/10.5281/zenodo.24098667

Cochinescu, Sebastian (2026). A linear [90, 8, 65] code over GF(7). Zenodo. https://doi.org/10.5281/zenodo.24098671

Cochinescu, Sebastian (2026). A linear [97, 8, 71] code over GF(7). Zenodo. https://doi.org/10.5281/zenodo.24132260

Cochinescu, Sebastian (2026). A linear [98, 8, 72] code over GF(7). Zenodo. https://doi.org/10.5281/zenodo.25094528

Cochinescu, Sebastian (2026). A linear [85, 6, 67] code over GF(8). Zenodo. https://doi.org/10.5281/zenodo.24132262

Cochinescu, Sebastian (2026). A linear [98, 7, 75] code over GF(8). Zenodo. https://doi.org/10.5281/zenodo.24098673

Cochinescu, Sebastian (2026). A linear [97, 8, 72] code over GF(8). Zenodo. https://doi.org/10.5281/zenodo.24112842

Cochinescu, Sebastian (2026). A linear [44, 7, 31] code over GF(9). Zenodo. https://doi.org/10.5281/zenodo.24112844
