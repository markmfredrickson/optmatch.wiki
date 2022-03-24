# Building Optmatch

1. In DESCRIPTION, increment version number.
2. In DESCRIPTION, remove `Remotes: josherrickson/rrelaxiv`
3. Ensure all checks pass
    - `make check_win`
    - `make check_win_dev`
    - `make check_win_old` 
    - `check_mac` 
    - `check_rhub` - this one tends to produce spurious warnings/errors/notes.
4. Run `devtools::release(args=c('--compact-vignettes=gs+qpdf') )`. The `compact-vignettes` may not be relevant since vignettes were switched to HTML but shouldn't cause any harm.
5. Go through the series of questions that `release` asks.

Once CRAN accepts the submission:

6. Place a tag of variety `vX.X.X` on the commit the release is based on.
7. In DESCRIPTION, append .9001 to the version number.
8. In DESCRIPTION, re-add `Remotes: josherrickson/rrelaxiv`

To ensure the pkgdown builds properly, follow instructions below to built the release version.