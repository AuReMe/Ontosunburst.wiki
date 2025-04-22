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

### SPARQL requests (owl files)

For Chebi and Gene Ontology you must 
[set up SPARQL servers and download OWL files](https://github.com/AuReMe/Ontosunburst/wiki/Installation) 
to make queries.

You must launch the server before making each execution for these ontologies.

Requests are send by and URL linked to server. 
You can precise your own URL with the `endpoint_url` parameter or `--url` argument.

Ex:

```commandline
ontosunburst --onto chebi --url my/chebi/url
```
```python
ontosunburst(ontology='go', endpoint_url='my/go/url')
```
Or use the default if you don't fill the parameter :

- `go` : `http://localhost:3030/go/`
- `chebi` : `http://localhost:3030/chebi/`



# Personal Ontology

If you want to make sunburst with an ontology not integrated in the package you can 
do it by generating your own files with the right format and passing them as arguments.

To do so ypu need to :
- Define a class ontology json file (or dictionary) in `class_ontology` parameter 
or `--class_ontology` and `-cl` arguments. 
- Define the root of the ontology in `root` parameter 
or `--root` and `-r` arguments. 
- Not fill (=None) the `ontology` parameter or `--ontology` and `--onto` arguments.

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
ontosunburst -cl path/to/json/file -r ROOT
```
```python
ontosunburst(class_ontology=CT_ONTO, root='ROOT')
# OR
ontosunburst(class_ontology='path/to/json/file', root='ROOT')
```

You will obviously need to indicate at least your interest set to generate the associated
sunburst (ex: `['a', 'b', 'c']`)