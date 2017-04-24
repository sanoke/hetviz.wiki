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