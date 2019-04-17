# Steps to regenerate the report

*(This is an ongoing place to put notes as I think of them.)*

- Start from a fresh clone of the repository (or carefully remove all cached folders and files).

- Update all year limits as desired in `R/make-pages.R`. This should be pulled out into arguments. 

- Install your updated version of gfsynopsis and current versions of gfplot, sdmTMB, and csasdown.

- Source `report/make.R`. This should be pulled out into functions. You may want to work your way through the file line by line. Some parts of it will take a long time for a fresh document generation. For example, the data caching, CPUE model fitting, geostatistical survey model fitting, and even the figure page generation will all take a while.

- Make sure to make a new [Git 'Release'](https://github.com/pbs-assess/gfsynopsis/releases) when publishing a new version of the report and update the package version in the `DESCRIPTION` file.

## Notes

The CPUE GLMM models will take a long time to fit. I sometimes encountered memory issues with parallel processing. As a result, I tend to run all the species pages in multiple R sessions. You can do this by setting `N <- 1:10` to, for example, just run the first 10 species when sourcing `report/make.R`. If you look in `makefile` in the root folder you'll see an example of how I do this.

## How do I update a stock assessment for one of the species pages?

See [this commit](https://github.com/pbs-assess/gfsynopsis/commit/d2a6addd831131e3df8340c913341e4e94eecec0) as an example. The next time `report/make.R` is run the file `report/report-rmd/plot-pages.Rmd` will get updated.