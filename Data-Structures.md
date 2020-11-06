We want to store information on a large number of parameters, such as their nature (continuous / discrete), their distributions, whether they are variable or not, etc. We use a `pandas.DataFrame` as the base tabular data structure with certain conventions for this purpose.

 - Each column belongs to one parameter
 - Each row stores different information for each parameter
   - `vartype` : Type of parameter - `default` / `sampling` / `fixed`
   - `dist` : Distribution of the parameter - `uniform` / `choices`
   - `range` : Range of the parameter - A `list` usually
   - 