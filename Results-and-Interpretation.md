# Command Line Output
During execution BAD will print something similar to this:

```Predictor - INFO - Query: taxon10 | Difficulty:  0.514
 
                         Explanation overview                  

        Feature group                     Sum of Shapley values      
        ------------------------------------------------------------ 
        Tree space features:                     - 0.020             
        Invariant site features:                 - 0.030             
        Query/MSA similarity features:           + 0.065             
        Tree and MSA features:                   + 0.108            
        ------------------------------------------------------------ 
        All:                                     + 0.123            

        0.391 (Base value) + 0.123 (Shapley values) = 0.514
```
This is a summary of the Shapley analysis. It boils down how we obtain the prediction based on the base value (base difficulty). To provide a quick overview BAD summarizes the Shapley values into four groups.
This summary might e.g. help to identify if the placement difficulty depends only on the MSA/Tree features and the tree space (first and fourth group) or if the query sequence relation to the MSA influences it (second and third group).

The summaries printed in the command line are available in the *bad.log* file.

**Important**: Due to the summation of the Shapley values they might cancel. For a more granular look please have a look at the SHAP summary plots.

## Feature Groups

* **Group: Tree space features**: summarizes the features extracted from the parsimony (bootstrap) starting trees.
  - Mean normalized RF distance in 1000 parsimony starting trees
  - Number unique topologies in 200 parsimony bootstrap trees
* **Group: Invariant site features**: summarizes how well the query sequence matches invariant sites of the MSA.
  - Standard deviation of the query nucleotide/AA fractions within the invariant sites of the MSA (threshold for invariance t=0.7)).
  - Fraction of transversions in all mutations induced by the query on the invariant sites of the MSA (threshold for invariance t=0.7)).
  - Fraction of transversions in all mutations induced by the query on the invariant sites of the MSA (threshold for invariance t=0.5)).
  - Fraction of transversions in all mutations induced by the query on the invariant sites of the MSA (threshold for invariance t=0.5)).
  - Minimum fraction of the query nucleotide/AA within the invariant sites of the MSA (threshold for invariance t=0.5)).
  - Fraction of matches of the query nucleotide/AA on the invariant sites of the MSA (threshold for invariance t=0.9)).
* **Group: Query and MSA similarity**: summarizes the features about the similarity of the query sequence with all MSA sequences.
  - Kurtosis of the 15-mer similarity between query sequence and MSA sequence
  - Skewness of the 15-mer similarity between query sequence and MSA sequence
  - Standard deviation of the 15-mer similarity between query sequence and MSA sequence
  - Mean of the 15-mer similarity between query sequence and MSA sequence
  - Kurtosis of the 25-mer perceptual hash similarity between query sequence and MSA sequence ([https://arxiv.org/pdf/1412.5517.pdf](Paper))
* **Group: Tree and MSA features**: summarizes features based on tree and MSA properties.
  - Maximum parsimony substitution frequency in all sites
  - Standard deviation branch length of the tree
  - Skewness of closeness centrality of the tree
 
Note: The features of transversion fractions are always _-1_ for AA data

# Results
## Result File
The results file called ```OUTPUT_NAME_result.csv``` provides the difficulties for each sequence in the query file.
## SHAP Summary Plot
The SHAP summary plots are provided for each query sequence in the result folder. You can use them to get a more detailed and visual explanation of the predicted difficulties. They depict how the prediction moves from its base value to the predicted difficulty in dependence of the feature values. 

![BAD_output_taxon10_shapley_plot](https://github.com/wiegertj/BAD/assets/48835164/3404fbfa-bf04-4062-bf4c-5faa92f4d694) 

**Important**: Please make sure you understand how Shapley values are interpreted. An easy introduction to Shapley values: [https://christophm.github.io/interpretable-ml-book/shapley.html](Introduction SHAP)
