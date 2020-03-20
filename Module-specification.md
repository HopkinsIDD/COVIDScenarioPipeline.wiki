
### R interface
The python code will call you're R scripts, with variable:
* `from_python`: truthy boolean, test for this to know if your code is run automatically.
* `ti_str, tf_str` model start and end as a string
*  `foldername` the folder that contains everything related to the setup. You'll have to load `geodata.csv` from there. Include the `/` at the end.

```R
if (!from_python) {         # or whatever values you use to test.
    ti_str <- '2020-01-31'
    tf_str <- '2020-08-31'
    foldername <- 'west-coast/'      
}

```


### Mobility
* From R: dataframe with columns: `from, to, amount`. Relationships not specified will be set to zero. You can set different value for A -> B and B -> A (if you only specified A -> B, we'll assume B -> A = 0). 
* From file: matrix to be imported with numpy as it is. 


