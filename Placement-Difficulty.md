Our definition of placement difficulty bases on the distribution of the Likelihood Weight Ratios (LWRs) of the placement across the tree.
Tools like EPA-NG ([Paper](https://doi.org/10.1093/sysbio/syy054)) calculate the LWRs for each possible branch in the reference tree. 

For an easy placement, we would expect those LWRs to be concentrated into, ideally, a single branch.
For a difficult placement, those LWRs would be spread out more evenly across multiple branches. 
Since all LWRs sum up to one, we can treat them like probabilities. Thus, we can leverage the Shannon entropy ([Paper](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf)) of the LWRs as difficulty measure.

To make the unbounded entropies comparable, we normalize them by the maximum possible entropy in each phylogeny, i.e. the logarithm of the number of branches. Doing this, we obtain a placement difficulty measure between 0 (easy) and 1 (difficult).