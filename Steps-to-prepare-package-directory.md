## Initial structure of package directory
```markdown
primace/
├── data
├── DESCRIPTION
├── Dockerfile
├── LICENSE
├── LICENSE.md
├── man
├── NAMESPACE
├── node-js
├── primace.Rproj
├── R
├── README.md
├── renv
├── renv.lock
├── rsconnect
├── tests
└── tmp
```

1. `mkdir PRIMACE && cd PRIMACE`, to create a directory with the name of your package and change current directory to it.
2. Open Rstudio and run following steps (3 to 10) in console.
3. `install.packages("devtools")` to install `devtools` package created by Hadley Wickham which fascilitates package development.
4. `devtools::create()` to automatically add **R directory**, **NAMESPACES** file and **DESCRIPTION** files in package directory.
5. `usethis::use_mit_licence()` to add MIT licence for your project.
6. `usethis::use_readme_md()` to add README.md file, then modify its content as you want.
7. `install.packages('renv')`, a package to create a R environment.
8. `renv::init()`, to intiate and activate environment. It creates a `renv` directory in package main directory, which contains `activate.R` r script that actuvate R environment.

