# Z-Score Interpretation

Similar to the Z-scoring from CZ ID. The results of SiftDx can be interpreted using this guide.\
Taxa present in both the sample and negative control will have their Z-Score calculated with the following equation.

$$
\text{Zscore} = \frac{\text{RPM of Taxa} - \text{Mean RPM of Negative Control}}{\text{Standard Deviation of Negative Control RPMs}}
$$

Taxa only present in the sample and NOT in the negative control is automatically assigned 100.\
Taxa NOT present in the sample and present in the negative control is automatically assigned -100.\
Taxa with a Zscore of 100 are then re-scaled based on the RPM, with the highest remaining at 100, and the lowest is calculated using the highest Zscore from the equation.

## Example
_Streptococcus pneumoniae_ RPM is 1000, not in Negative.\
Human metapneumovirus RPM is 20, not in Negative.\
_Bordetella pertussis_ RPM is 10, not in Negative.\
_Escherichia coli_ RPM is 100, present in the Negative at 10.\
_Ralstonia picketti_ RPM is 50, only in Negative.

Mean of the negative control is 30\
Standard Deviation of the negative control is 20

$$
\text{Zscore} = \frac{100 - 30}{20}
$$

That makes _E. coli_ have a calculated Z-Score of 3.5\
_Streptococcus pneumoniae_ will have a Z-Score of 100 being the highest RPM (and not in the negative).\
Human metapneumovirus will be re-scaled using 3.5 as the HIGHEST LEGITIMATELY calculated Z-Score.

$$
\text{Zscore} = \left( \frac{\text{RPM of Taxa} - \text{Lowest RPM of Sample}}{\text{Highest RPM of Sample} - \text{Lowest RPM of Sample}} \right) \times (100 - \text{Zscore max}) + \text{Zscore max}
$$

$$
\text{Zscore} = \left( \frac{20 - 10}{1000 - 10} \right) \times (100 - 3.5) + 3.5
$$


$$
\text{Zscore} \approx 4.48
$$

Therefore the final table will be 
|**Taxon**|**RPM Sample**|**RPM Control**|**Zscore**|
|-----|----------|-----------|------|
|_Streptococcus pneumoniae_|1000|-|100|
|Human metapneumovirus|20|-|4.48|
|_Bordetella pertussis_|10|-|3.50|
|_Escherichia coli_|100|10|3.50|
|_Ralstonia picketti_|-|50|-100|


