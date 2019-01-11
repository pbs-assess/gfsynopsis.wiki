# Steps to regenerate the report

*(This is an ongoing place to put notes as I think of them.)*

- Source `report/make-geostat.R`. This creates the geostatistical index fits. This should be integrated more elegant way in the long term.

- Source `report/make.R`. This should be pulled out into functions eventually.

- Update table of other surveys in survey index appendix: Run get-other-surveys.sql in gfplot/inst/sql and save as other-surveys.csv in gfplot/inst/extdata.

## Notes

The CPUE GLMM models will take a long time to fit. I sometimes encountered memory issues with parallel processing. As a result, I tend to run all the species pages in multiple R sessions. You can do this by setting `N <- 1:10` to, for example, just run the first 10 species when sourcing `report/make.R`. If you look in `makefile` in the root folder you'll see an example of how I do this.