
## Command

```commandline
ontosunburst --input INPUT --ref [REF_INPUT] --ontology [ONTOLOGY] --root [ROOT]
--analysis [ANALYSIS] --output [OUTPUT] --class_ontology [CLASS_ONTOLOGY] 
--labels [LABELS] --url [URL] --test [TEST] --rcut [RCUT] --pcut [PCUT] --r_base
--show_leaves --kwargs   
```

Short :
```commandline
ontosunburst -i INPUT -ir [REF_INPUT] --onto [ONTOLOGY] -r [ROOT]
-a [ANALYSIS] -o [OUTPUT] -cl [CLASS_ONTOLOGY] 
-l [LABELS] --url [URL] -t [TEST] --rcut [RCUT] --pcut [PCUT] --r_base
-sl --kwargs   
```

Parameters
----------

| Parameter                      | Type   | Default      | Values                                                               | Description                                                                                                                                          |
|--------------------------------|--------|--------------|----------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--input` <br/> `-i`           | `str`  |              |                                                                      | Input tsv file for interest set of concepts to classify <br/> **col1:** ID <br/> (**col2:** abundance) *optional* <br/> (**col3:** score) *optional* |
| `--ref` <br/> `-ir`            | `str`  |              |                                                                      | Input tsv file for reference set of concepts <br/> **col1:** ID <br/> (**col2:** abundance) *optional*                                               |
| `--ontology` <br/> `--onto`    | `str`  | `None`       | `'metacyc'` <br/> `'ec'` <br/> `'chebi'` <br/> `'kegg'` <br/> `'go'` | Ontology to use                                                                                                                                      |
| `--root` <br/> `-r`            | `str`  | `None`       |                                                                      | Root item of the ontology.                                                                                                                           |
| `--analysis` <br/> `-a`        | `str`  | `'topology'` | `'topology'` <br/> `'enrichment'`                                    | Analysis mode : topology or enrichment.                                                                                                              |
| `--output` <br/> `-o`          | `str`  | `'sunburst'` |                                                                      | Path of the output to save figure. <br/> If None, outputs will be sunburst.html and sunburst.tsv files                                               |
| `--class_ontology` <br/> `-cl` | `str`  | `None`       |                                                                      | Class ontology json file path                                                                                                                        |
| `--labels` <br/> `-l`          | `str`  | `'default'`  |                                                                      | Path to ID-LABELS association json file or 'default' to use default files. <br/> If None ontology IDs will be used as labels                         |
| `--url`                        | `str`  | `None`       |                                                                      | URL of ChEBI or GO ontology for SPARQL requests                                                                                                      |
| `--test` <br/> `-t`            | `str`  | `'binomial'` | `'binomial'` <br/> `'hypergeometric'`                                | Type of test if analysis=enrichment, binomial or hypergeometric test.                                                                                |
| `--rcut`                       | `str`  | `'cut'`      | `'uncut'` <br/> `'cut'` <br/> `'total'`                              | Mode for root cutting <br/> (uncut, cut or total)                                                                                                    |
| `--pcut`                       | `str`  | `'uncut'`    | `'uncut'` <br/> `'deeper'` <br/> `'higher'` <br/> `'bound'`          | Mode for nested path cutting <br/> (uncut, deeper, higher or bound)                                                                                  |
| `--r_base`                     | `bool` | `False`      |                                                                      | True to have the base classes representation of the reference set in the figure.                                                                     |
| `--show_leaves` <br/> `-sl`    | `bool` | `False`      |                                                                      | True to show input metabolic objets at sunburst leaves                                                                                               |
| `--kwargs`                     |        |              |                                                                      | Additional arguments (figure options)                                                                                                                | 
