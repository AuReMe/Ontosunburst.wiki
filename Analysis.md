# Analysis


The tool allows you to use 2 Analysis methods :

- `'topology'` (DEFAULT VALUE)  Used to represent the topology of the set of interest. 
Will represent the set of ancestors of the concepts of interest. 
Colorize sectors to highlight dominant concepts.
  - Sector Size : cumulative weight of each concept
  - Sector Color : cumulative weight of each concept


- `'enrichment'` Represents the same tree base as for the topology analysis. 
Colorize sectors to highlight enriched or under-enriched concepts.
  - Sector Size : cumulative weight of each concept
  - Sector Color : p-value of the enrichment test


## Parameter 

`ANALYSIS` in `['topology', 'enrichment']`

`DEFAULT` : `'topology'`

```python
from ontosunburst.ontosunburst import ontosunburst
ontosunburst(analysis=ANALYSIS)
```

```commandline
ontosunburst --analysis ANALYSIS
ontosunburst -a ANALYSIS
```

# Topology Analysis

Topology analysis requires at least an interest set. A reference set can also be given to allow
a comparison of the cumulative weights. 

Every concept and their ancestors are weighted.
The weights can be given in the `abundances` and `ref_abundances` parameters. 

If no weights are given as input parameter, all input concepts will be weighted by default to `1`.

The weights are cumulative, each weight of a concept is equal to the sum of the weights of its 
uniques initially weighted children.

### Case 1 : Simple case

- **A** has as parents **C** 
- **A** has as input weight *3*
- **B** has as parents **C**
- **B** has as input weight *2*
- Then **C** has as calculated weight *3+2=5*

### Case 2 : Multiple weights

- **A** has as parents **C** 
- **A** has as input weight *3*
- **B** has as parents **C**
- **B** has as input weight *2*
- **C** has as input weight *1*
- Then C has as calculated weight *3+2+1=6*

### Case 3 : Duplicated children

- **A** has as parents **C** 
- **A** has as input weight *3*
- **B** has as parents **C**
- **B** has as input weight *2*
- **A-** has as parents **A**
- **A-** has as parents **C**
- **A-** has as input weight *1*
- Then **A** has as calculated weight *3+1=4*
- Then **C** has as calculated weight *3+2+1=6* (**A-** counted only once)

![image](./Figures/Sunburst_weights.png)


### Requirements

- An interest set :
  - Library : `interest_set` parameter (+ `abundances` if available)
  - Command line : `--input`, `-i` argument (**col1:** ID + **col2:** abundances *(optional)*)

### Optional

- A reference set :
  - Library : `reference_set` parameter (+ `ref_abundances` if available)
  - Command line : `--ref`, `-ir` argument (**col1 :** ID + **col2 :** abundances *(optional)*)


# Enrichment Analysis

Enrichment analysis can be performed in 2 ways :

1. Calculating p-values (interest set + reference set required)
2. With precalculated p-values (reference set optional)

## 1. Calculating p-values 

The enrichment analysis will calculate enrichment score for all concepts and 
their ancestors of the interest set based on the given reference set.

### Requirements

- An interest set :
  - Library : `interest_set` parameter (+ `abundances` if available)
  - Command line : `--input`, `-i` argument (**col1:** ID + **col2:** abundances *(optional)*)
- A reference set :
  - Library : `reference_set` parameter (+ `ref_abundances` if available)
  - Command line : `--ref`, `-ir` argument (**col1 :** ID + **col2 :** abundances *(optional)*)
- Enrichment analysis :
  - Library : `analysis='enrichment'`
  - Command line : `--analysis enrichment`, `-a enrichment`
  
### Options

- Enrichment test : binomial test (DEFAULT) or hypergeometric test
  - Library : `test='binomial'` or `test='hypergeometric'`
  - Command line : `--test binomial`, `-t binomial` or `--test hypergeometric`, `-t hypergeometric`


## 2. Precalculated p-values

The p-values has been precalculated by the user and given as input. We recommend to
calculate p-values for all concepts of the interest set and a maximum of their ancestor 
to obtain a relevant figure. If no p-value given to a concept or one of their ancestor, 
value will be set to `nan`.

If only interest set p-values has been calculated, turn `show_leaves` parameter to True 
to display the leaves interest concepts.

### Requirements

- An interest set :
  - Library : `interest_set` parameter (+ `abundances` if available)
  - Command line : `--input`, `-i` argument (**col1 :** ID + **col2 :** abundances + **col3 :** scores)
- The p-values (score) of the interest set concept + ancestors :
  - Library : `scores` parameter (`dict(ID: score)`)
  - Command line : score column (**col3**) of `--input`, `-i` argument 
(col1 : ID + col2 : abundances + **col3 : scores**). If no abundance (**col2**), set to 1 for each input concept.
- Enrichment analysis :
  - Library : `analysis='enrichment'`
  - Command line : `--analysis enrichment`, `-a enrichment`

### Options

- A reference set :
  - Library : `reference_set` parameter (+ `ref_abundances` if available)
  - Command line : `--ref`, `-ir` argument (ID + abundances *(optional)*)