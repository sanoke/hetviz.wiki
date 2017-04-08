### Structure


### Implementation Notes

#### Supported data types

There exist many data formats and unfortunately, the syntactic process for importing these data into `R` is highly dependent on the exact formatting [[1](https://www.datacamp.com/community/tutorials/r-data-import-tutorial), [2](https://www.datacamp.com/community/tutorials/importing-data-r-part-two)]. CSV was chosen as the primary data format for the following reasons:

- ubiquity 
- the comma delimiter is relatively standard across operating systems (as compared to the tab) 

#### Importing data into `R`: `data.table` or `readr`?

