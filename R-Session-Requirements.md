The **hetviz** software depends on the following packages:

- **shiny**
- **ggplot2**
- **ggvis**
- **magrittr**
- **readr**
- **dplyr**
- **plotly**
- **shinyjs**
- **DT**

You may install any missing packages using the brief script below.
```r
# "ensure that any already installed dependencies have their latest versions"
update.packages()

# install missing packages
neededPkgs <- c("shiny", "ggplot2", "ggvis", "magrittr", "readr", 
                "dplyr", "plotly", "shinyjs", "DT")
missingPkgs    <- !(neededPkgs %in% rownames(installed.packages()))
if ( sum(missingPkgs) > 0 ) install.packages(neededPkgs[missingPkgs])
```

**Advanced Users** 

You may use the code below to install the latest development versions of the most critical packages.
```r
if (!require("devtools"))
  install.packages("devtools")
library(devtools)
install_github("rstudio/shiny")
install_github("tidyverse/ggplot2")
install_github("ropensci/plotly")
```