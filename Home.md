# PRIMACE Shiny Web Application
## Steps to create a shiny web application as a R package and deploy it on cloud PaaS (platform as a service) using Docker
1. Create a directory with name of your package, eg: `mkdir PRIMACE`.
2. Run `install.packages("devtools")` to install `devtools` package created by Hadley Wickham
3. Run `devtools::create()` to automatically add **R directory**, **NAMESPACES** file and **DESCRIPTION** files in package directory.
4. Run `usethis::use_mit_licence()` to add MIT licence for your project.
5. Run `usethis::use_readme_me()` to add README.md file, then modify its content as you want.
6. Run `install.packages('renv')`

