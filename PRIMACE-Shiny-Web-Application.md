## Steps to create a shiny web application as a R package and deploy it on cloud PaaS (platform as a service) using Docker
1. Create a directory with name of your package, eg: `mkdir PRIMACE`.
2. Go to your package directory (eg, PRIMACE)
3. `install.packages("devtools")` to install `devtools` package created by Hadley Wickham
4. `devtools::create()` to automatically add **R directory**, **NAMESPACES** file and **DESCRIPTION** files in package directory.
5. `usethis::use_mit_licence()` to add MIT licence for your project.
6. `usethis::use_readme_me()` to add README.md file, then modify its content as you want.
7. `install.packages('renv')`
8. `renv::init()`

