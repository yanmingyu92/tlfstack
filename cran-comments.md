## R CMD check results

0 errors | 0 warnings | 1 note

* This is a new release.

## Test environments

* local Windows 11, R 4.6.0 (`R CMD check --as-cran`)
* GitHub Actions: ubuntu-latest (R-devel, R-release, R-oldrel-1),
  windows-latest (R-release), macos-latest (R-release)

## Notes for the reviewer

* Tests that start child R processes (crash isolation via callr) are skipped
  on CRAN.
* Examples write only to `tempdir()` and need no network access.

## Response to the reviewer (2026-11-26)

Thanks for the review. Version 0.1.0 is resubmitted with two changes:

* **Missing `\value` in `listing_cols.Rd`**: `listing_cols_ae` and
  `listing_cols_lab` now document their return value (a named character
  vector; names are analysis data column names, values are the display
  headers used by `tbl_listing()`; columns absent from the data are
  skipped). The text was added to the roxygen2 comments in
  `R/builders-table.R` and `man/` was regenerated. All other exported
  functions already have a `\value` tag; the remaining files without one
  (`ex_toc.Rd`, `example_data.Rd`) document data objects and carry a
  `\format` section instead.
* **Fixed seed inside a function**: `fig_boxplot()` no longer calls
  `position_jitterdodge(seed = 1)`. The overlay points are now placed with
  `position_dodge()`, so the figure is deterministic and no seed is set
  anywhere in package code. No other `set.seed()` call or fixed `seed`
  argument exists under `R/`.
