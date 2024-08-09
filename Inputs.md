The form of the input differs if you use the [library](https://github.com/AuReMe/Ontosunburst/wiki/Library)
function or the [command line](https://github.com/AuReMe/Ontosunburst/wiki/CommandLine) execution.

The inputs are sets :
- Interest set
- Reference set

With associated :
- Abundances : Corresponding to the input 
[weights](https://github.com/AuReMe/Ontosunburst/wiki/Weighting)
- Scores : For [enrichment analysis](https://github.com/AuReMe/Ontosunburst/wiki/Analysis)

# Input Exemple :

### Interest set

| Concept | Abundance | Score |
|---------|-----------|-------|
| A       | 8         | 0.002 |
| B       | 3         | 0.5   |
| C       | 1         | 0.2   |

### Ancestors scores

| Ancestor | Children | Score |
|----------|----------|-------|
| AB       | A, B     | 0.01  |
| BC       | B, C     | 0.007 |
| ABBC     | AB, BC   | 1.0   |

### Reference set

| Concept | Abundance | 
|---------|-----------|
| A       | 8         | 
| B       | 12        | 
| C       | 3         |
| D       | 10        |
| E       | 1         |
| F       | 22        | 

# Library inputs

## Code Examples

### With reference

#### All information
```python
ontosunburst(interest_set=['A', 'B', 'C'], 
             abundances=[8, 3, 1],
             scores={'A': 0.002, 'B': 0.5, 'C': 0.2, 'AB': 0.01, 'BC': 0.007, 'ABBC': 1.0},
             reference_set=['A', 'B', 'C', 'D', 'E', 'F'], 
             ref_abundances=[8, 12, 3, 10, 1, 22])
```

#### No abundances (default to 1 for each concept) + Score
```python
ontosunburst(interest_set=['A', 'B', 'C'],
             scores={'A': 0.002, 'B': 0.5, 'C': 0.2, 'AB': 0.01, 'BC': 0.007, 'ABBC': 1.0},
             reference_set=['A', 'B', 'C', 'D', 'E', 'F'])
```

#### No abundances (default to 1 for each concept) + No score (calculated)
```python
ontosunburst(interest_set=['A', 'B', 'C'],
             reference_set=['A', 'B', 'C', 'D', 'E', 'F'])
```


#### No score (for topology analysis or to calculate score in enrichment analysis) + Abundance
```python
ontosunburst(interest_set=['A', 'B', 'C'], 
             abundances=[8, 3, 1],
             reference_set=['A', 'B', 'C', 'D', 'E', 'F'], 
             ref_abundances=[8, 12, 3, 10, 1, 22])
```

### Without reference

#### All information
```python
ontosunburst(interest_set=['A', 'B', 'C'], 
             abundances=[8, 3, 1],
             scores={'A': 0.002, 'B': 0.5, 'C': 0.2, 'AB': 0.01, 'BC': 0.007, 'ABBC': 1.0})
```

#### No abundances + Scores
```python
ontosunburst(interest_set=['A', 'B', 'C'], 
             scores={'A': 0.002, 'B': 0.5, 'C': 0.2, 'AB': 0.01, 'BC': 0.007, 'ABBC': 1.0})
```

#### Abundances + No scores
```python
ontosunburst(interest_set=['A', 'B', 'C'], 
             abundances=[8, 3, 1])
```

#### No abundances + No scores
```python
ontosunburst(interest_set=['A', 'B', 'C'])
```

# Command line inputs

## Input Files

### TSV interest set file `interest_set.tsv`

The TSV interest set input file must have no header and 1 to 3 columns respectively : 
1. concept ID
2. abundance
3. score 

#### All information

Set ancestors abundances to `0`

| A    | 8 | 0.002 |
|------|---|-------|
| B    | 3 | 0.5   |
| C    | 1 | 0.2   |
| AB   | 0 | 0.01  |
| BC   | 0 | 0.007 |
| ABBC | 0 | 1.0   |

#### No score

| A | 8 |
|---|---|
| B | 3 | 
| C | 1 | 

#### No score + No abundances


| A |
|---|
| B |
| C |

#### Scores + No abundance

Set interest set abundances to `1` and ancestors abundances to `0`

| A    | 1 | 0.002 |
|------|---|-------|
| B    | 1 | 0.5   |
| C    | 1 | 0.2   |
| AB   | 0 | 0.01  |
| BC   | 0 | 0.007 |
| ABBC | 0 | 1.0   |

### TSV reference set file `reference_set.tsv`

The TSV interest set input file must have no header and 1 to 2 columns respectively : 
1. concept ID
2. abundance

#### All information

| A | 8  |
|---|----|
| B | 12 | 
| C | 3  |
| D | 10 |
| E | 1  |
| F | 22 | 

#### No abundances

| A |
|---|
| B | 
| C |
| D |
| E |
| F |

## Command line

#### With reference

```commandline
ontosunburst -i interest_set.tsv -ir reference_set.tsv
```
#### Without reference

```commandline
ontosunburst -i interest_set.tsv 
```