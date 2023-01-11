PRIMACE is a web application, build mainly in R language shiny package, to predict first year major adverse cardiovascular events (MACE) following primary percutaneous intervention (PPCI).  
Besides its applicability for medical end-users, here


Create isolated R environment in package directory
1. `install.packages('renv')`, a package to create a R environment.
2. `renv::init()`, to intiate and activate environment. It creates a `renv` directory in package main directory, which contains `activate.R` r script that actuvate R environment.