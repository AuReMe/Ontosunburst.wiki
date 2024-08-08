# Analysis


The tool allows you to use 2 Analysis methods :

- `'topology'` (DEFAULT VALUE)  Used to represent the topology of the set of interest. 
Will represent the set of antecedents of the concepts of interest. 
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

# Enrichment Analysis

Enrichment analysis can be performed in 2 ways :

- With precalculated p-values 