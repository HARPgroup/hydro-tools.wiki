### DEQ Users
This package is available for internal distribution on the TEST (UAT) DEQ Posit Package manager. Additional information on this may be found in the [DEQ Methods Encyclopedia](https://positconnect.deq.virginia.gov/DEQmethods/). Users will need to add the UAT package manager to their list of secondary repositories: https://positpackagemanager-uat.deq.virginia.gov/DEQmethods/latest. A config file may be provided by the package managers for database integration.  
```
install.packages("hydrotools")
```

### All Other Users
A config file may be provided by the package managers for database integration.
``` r
install.packages("devtools")
library("devtools")
#Make sure it hasn't been called, but if it has we can unload it
unloadNamespace('hydrotools')
#Get the master branch deployment of the package
devtools::install_github("HARPgroup/hydro-tools")
# alternate, install a development branch for testing:
devtools::install_github("HARPgroup/hydro-tools", ref = "odbcnew", force=TRUE)

#EXAMPLE FUNCTION DOCUMENTATION
??om_vahydro_metric_grid
```
___

Related Issues: 
- [#229](https://github.com/HARPgroup/hydro-tools/issues/229)
- [#222](https://github.com/HARPgroup/hydro-tools/issues/222)
- [#214](https://github.com/HARPgroup/hydro-tools/issues/214)


