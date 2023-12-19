# BAD Command
BAD is used as a command line tool. After installation via conda or pip call `bad -h` from the command line to get an overview over the parameters of BAD:
```
Usage: bad [-h] -msa MSA -tree TREE -model MODEL -query QUERY [-o O] [-raxmlng RAXMLNG] [-redo] [-shap]

Bold Assertor of Difficulty (BAD)

Options:
  -h, --help        show this help message and exit
  -msa MSA          ABSOLUTE PATH absolute path to the MSA file in fasta format
  -tree TREE        ABSOLUTE PATH absolute path to the tree file in newick format (.bestTree)
  -model MODEL      PATH absolute path to the raxml-ng model file (.bestModel)
  -query QUERY      PATH absolute path to the query file in .fasta format
  -o O              VALUE output folder name | default: BAD_output
  -raxmlng RAXMLNG  PATH path to RAxML-NG | default: raxml-ng
  -redo             if set, all existing results will be overwritten
  -shap             if set, Shapley explanations of the prediction will be calculated
(BADDY) juliuswiegert@Juliuss-MacBook-Pro BAD % 

```
# BAD Input Formats
* MSA: .fasta, AA or DNA data 
* Query: .fasta, AA or DNA data
* Tree: .newick
* Model: .bestModel (RAxML-NG model format)

Please provide the **absolute** path to each input file.
By default, BAD assumes that the raxml-ng command is available. 
If that is not the case, please provide the **absolute** path to the raxml-ng executable with ```-raxmlng PATH_TO_RAXMLNG```