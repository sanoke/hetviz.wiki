[![Build Status](https://travis-ci.org/sanoke/hetviz.svg?branch=master)](https://travis-ci.org/sanoke/hetviz)
[![codecov](https://codecov.io/gh/sanoke/hetviz/branch/master/graph/badge.svg)](https://codecov.io/gh/sanoke/hetviz)
[![AppVeyor Build Status](https://ci.appveyor.com/api/projects/status/github/sanoke/hetviz?branch=master&svg=true)](https://ci.appveyor.com/project/sanoke/hetviz)

Welcome to the User Manual for **hetviz**, an R package designed to facilitate exploratory, hypothesis-generating analyses of *treatment effect heterogeneity* (TEH).

---

We mean (average) *treatment effect* in the causal sense, as a comparison of what an outcome would have potentially been under treatment & what the outcome would have potentially been under no treatment. 
- Note that this software assumes a binary treatment.

In a population, there may be subpopulations for whom their (average) treatment effect is systematically different. We refer to this systematic variability as TEH. It would be of great use to be able to empirically characterize these subpopulations in the following ways:
1. estimation of the true number of underlying subgroups
2. identification of which covariates and what values determine subpopulation membership
3. estimation of the subpopulation average treatment effect

This software allows analysts to interact with their data in ways that will allow TEH to reveal itself.

---

### Installation

1. Install and load the `devtools` package in `R`, which will facilitate the installation of this package.
```
install.packages("devtools")
```
2. Install **hetviz** using `devtools::install_github("sanoke/hetviz")`.
3. Load **hetviz** using `devtools::load_all()`.
3. Run **hetviz** using `hetviz::hetviz()` (no arguments). The application will launch in a new window.