
(still writing, more too come..)

## R interface basics
The python code will call your R scripts, setting some variable in the environment:
* `from_python`: truthy boolean, test for this to know if your code is run automatically.
* `ti_str, tf_str` model start and end as a string
*  `foldername` the folder that contains everything related to the setup. You'll have to load `geodata.csv` from there. It include the `/` at the end.

```R
if (!from_python) {         # or whatever values you use to test.
    ti_str <- '2020-01-31'
    tf_str <- '2020-08-31'
    foldername <- 'west-coast/'      
}
# write code here that uses what is above and can load more files.
```

**The code is run from the root folder of the repository.**

## Setup

A setup has a `name`, and this `name` is a also folder that contains file `geodata.csv` (see below).

## Modules
(and status if the current `R` implementation respect the specification)

### Mobility (WIP)
* From R: dataframe named `mobility` with columns: `from, to, amount`. Relationships not specified will be set to zero. You can set different value for A -> B and B -> A (if you only specified A -> B, we'll assume B -> A = 0). 
* From file: matrix to be imported with numpy as it is. Dimension: `(nnodes, nnnodes)` (may have a third dimension if time varying). First index is from, second is to, diagonal is zero (`mobility[ori, dest]`)
* From python: numpy matrix as file.

### Population (DONE)
 * From file: geodata.csv : specification of the spatial nodes, with at least column for the zero based index, the geoid or name, the population.

### Importation (TODO)

* From R: dataframe named `importation` with column `date, to, amount` where **date is a string**, `to` contains a geoid and amount contains an integer.

### NPI (DONE)
Different R scripts define the Nonpharmaceutical Intervention (NPI) to apply in the simulation. Based on the following system arguments, an R script will be called that generates the appropriate intervention. Currently, the start and end dates for an NPI needs to be edited in the scripts.
* NoNPI: No intervention, R reduction is 0
* SC: School closure, counties randomly assigned an R reduction ranging from 0.16-0.3 (from Jackson paper on Washington school closure in snow storm) (Jackson, M. et al., medRxiv, 2020)
* BI1918: Bootsma 1918 Influenza social distancing, counties randomly assigned an R reduction value from the values reported by Bootsma for different cities implementing different kinds of NPIs (Bootsma & Ferguson, PNAS, 2007)
* KC: Bootsma 1918 Influenza social distancing, randomly assigned an R reduction value ranging from 0.44-0.65 (the most intense social distancing R reduction values from Milwaukee) (Bootsma & Ferguson, PNAS, 2007)
* Wuhan: Counties randomly assigned an R reduction based on values reported in Wuhan before and after travel ban during COVID-19 outbreak (Zhang, B., Zhou, H., & Zhou F. medRxiv, 2020; Mizumoto, R., Kagaya, K., & Chowell, G., medRxiv, 2020)



### Transmission parameters (TODO)

