**PRIMACE** is a web application built mainly in `R` language shiny package, to predict first year major adverse cardiovascular events (**MACE**) following primary percutaneous coronary intervention (**PPCI**).  
Beside from applicability of this project for end-users, it would be useful for new developers to observe and learn steps of implementing Machine Learning Operationals (MLOps).  

### MLOps steps would be covered in this wiki:
1. Structuring the project directory and environment.
2. Initiating app version control on github by creating a repository.
3. Buy a Platfrom as a Service (Paas) cloud server(AWS, google.cloud, Microsofr Azue, etc.).
4. Creating and editing a sample shiny app in local and push to remote repo.
5. Add tests function to app's modules.
6. Make app runnable by a package custom call function (eg: `run()`).
7. Documenting package files.
8. Load package files.
9. Assess a checklist of tests in addition to our custom tests functions to assess proper package buidling.
10. Build package.
11. Put package in a container (eg. Docker, kubernetes).
12. Deploy container image to an online hub (eg. dockerhub).
13. Deploy container image from hub to our PaaS.
14. Run steps 3 to 13 repeatedly each as necessary.
13. Add .github workflow in repository to automate steps 9-13.

