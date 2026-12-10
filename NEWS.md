# BOLDconnectR 1.0.1

## New features

* Added a new BOLDconnectR workflow vignette.
* Updated `bold.analyze.tree` to include the `ape::DNAbin` object in the returned results.
* Added a Barcode Core Data Model (BCDM) test data set named `test.data2` 

## Improvements

* Improved error messages in `bold.public.search`, including clearer handling of the 1M-record limit.
* Enhanced `tryCatch` handling across all steps in `bold.public.search`.
* Optimized `bold.fetch` by ensuring `bold.bcdm.fields` is called only once per run.
* Replaced `dcast()` with `pivot_wider()` in `gen.comm.mat`.
* Reformatted code using `styler`.

## Bug fixes

* Added support for the `taxon.name` argument in `bold.analyze.diversity`.
* Added error handling for empty data frames in `bold.analyze.diversity`.
* Updated the start and end date error message in `bold.full.search`
* Fixed sequence alignment output conversion to improve compatibility with updated Bioconductor packages.

## Miscellaneous

* Updated author list.
* Introduced `NEWS.md` to document versioned package changes.



# BOLDconnectR 1.0.2

## Bug fixes

* Fixed a bug that was giving an error for the grids argument in `bold.analyze.diversity`.
* Fixed a bug that was giving an error for query terms having large number of records in `bold.public.search`
* Fixed the vignette that was giving issues on some systems

# BOLDconnectR 1.0.3

## Bug fixes

* `bold.public.search()` now stops with an informative message instead of an R error when the BOLD API request or the data download fails.
* `bold.fields.info()` now stops with an informative message when the BCDM field definitions file cannot be downloaded.
* Error messages from `bold.public.search()` no longer show the internal function call.

# BOLDconnectR 1.0.4

## Bug fixes

* `bold.public.search()` now returns `NULL` with an informative message when the BOLD API cannot be reached, instead of an error.
