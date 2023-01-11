## First

**PRIMACE** is a web application built mainly in `R` language shiny package, to predict first year major adverse cardiovascular events (**MACE**) following primary percutaneous coronary intervention (**PPCI**).  
In this wiki, I described  step by step  each levels to produce fully functional **PRIMACE** app.
Steps which are covered here are as follows:
1. Creating basic `R` package directory structure
2. Isolating the package in a `R` envrionment
3. Creating a routine shiny app with seperated `ui.R` and `server.R` in `R/` dir.
4. Create additional modules and helper functions in multiple separate `R` scripts in `R/` dir.
5. Proper documentation of each function of R scripts in `R/` dir
6. Using `roxygen2::roxygenise()` for creating markdown documentation files of each function documentation and modify NAMESPACE file automatically.
7. `devtools::load_all('.')` to automatically include all libraries and sources modules in DESCRIPTION file
8. `usethis::use_test()` to automatically creates `tests/` directory in package root directory, containing `testthat` subdirectory, and `testtthat.R` script to run all test script we add in `testthat/` directory later.
9. `devtools::test()` to run all tests in `testthat/` directory.
10. `devtools::check()` to automatically run `R CMD CHECK` in rstudio.
11. Add `Dockerfile` in package directory to create an image of current app, ready to deploy.

## Second
asdsad