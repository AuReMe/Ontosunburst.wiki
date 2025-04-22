Ontosunburst allow you to use multiple integrated ontologies or to import yours.

# Integrated Ontologies

You can use integrated ontologies with the `ontology` parameter 
or `--ontology` and `--onto` arguments.

Ex:
```commandline
ontosunburst --onto ec
```
```python
ontosunburst(ontology='ec')
```

The different ontologies are :
- Metacyc classes (v26.0) : `metacyc`
- Enzyme commission numbers (v05 feb 2025): `ec`
- Kegg classes (v113.0) : `kegg`
- Gene Ontology Cellular Components classes (v06 feb 2025) : `go_cc`
- Gene Ontology Molecular Functions classes (v06 feb 2025) : `go_mf`
- Gene Ontology Biological Process classes (v06 feb 2025) : `go_bp`
- Gene Ontology classes (Fusion of 3) (v06 feb 2025) : `go`
- ChEBI classes (v239): `chebi`
- ChEBI roles: (v239) `chebi_r`

Ontologies can be used through integrated local files with versions listed above.

### Integrated local files

If you don't precise a path to your own ontology file, default integrated files will be used :

- `metacyc` : `ontosunburst/Inputs/metacyc__26-0__classes.json`
- `ec` : `ontosunburst/Inputs/ec__05feb25__classes.json`
- `kegg` : `ontosunburst/Inputs/kegg__113-0__classes.json`
- `go_cc` :  `ontosunburst/Inputs/go_cc__06feb25__classes.json`
- `go_mf` :  `ontosunburst/Inputs/go_mf__06feb25__classes.json`
- `go_bp` :  `ontosunburst/Inputs/go_cc__06feb25__classes.json`
- `chebi` :  `ontosunburst/Inputs/chebi__239__classes.json`
- `chebi_r` :  `ontosunburst/Inputs/chebi_r__239__classes.json`

For `go`, the fusion of the three files (cc, mf, bp) is done computationally.

### Personal file

If you don't want to use the default integrated files you can
give yours as input with the `ontology_dag` parameter 
or `--ontology_dag` and `-od` command line arguments.

Ex :

```commandline
ontosunburst --onto ec -od path/to/my/ec/ontology/file
```
```python
ontosunburst(ontology='ec', ontology_dag='path/to/my/ec/ontology/file')
```

# Personal Ontology

If you want to make sunburst with an ontology not integrated in the package you can 
do it by generating your own files with the right format and passing them as arguments.

To do so ypu need to :
- Define a ontology DAG json file (or dictionary) in `ontology_dag` parameter 
or `--ontology_dag` and `-od` arguments. 
- Define the root of the ontology in `input_root` parameter 
or `--input_root` and `-ir` arguments. 
- Set None to the `ontology` parameter or `--ontology` and `--onto` arguments.

### Class ontology dictionary

You must define all the concepts of your ontology and associate all their direct parents.

Ex :
```python
CT_ONTO = {'a': ['ab'], 'b': ['ab'], 'c': ['cde', 'cf'], 'd': ['cde'], 
           'e': ['cde', 'eg'], 'f': ['cf'], 'g': ['gh', 'eg'], 
           'h': ['gh'], 'ab': ['ROOT'], 'cde': ['cdecf', 'cdeeg'], 
           'cf': ['cdecf'], 'eg': ['cdeeg', 'ROOT'], 'gh': ['ROOT'],
           'cdecf': ['ROOT'], 'cdeeg': ['cdeeg+'], 'cdeeg+': ['ROOT']}
```

You have also to precise the root of your ontology, here : `'ROOT'`.

You can pass it at argument as the dictionary or write it in a .json file and pass it
as argument as the path of the file.

If you use command line you can only give a path to a .json file.

Ex :

```commandline
ontosunburst -od path/to/json/file -r ROOT
```
```python
ontosunburst(ontology_dag=CT_ONTO, root='ROOT')
# OR
ontosunburst(ontology_dag='path/to/json/file', root='ROOT')
```

You will obviously need to indicate at least your interest set to generate the associated
sunburst (ex: `['a', 'b', 'c']`)