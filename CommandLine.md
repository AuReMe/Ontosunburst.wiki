
# Command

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

| Parameter                      | Type   | Default      | Values                                                               | Description                                                                                                                                                                                     |
|--------------------------------|--------|--------------|----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--input` <br/> `-i`           | `str`  |              |                                                                      | Input tsv file for interest set of concepts to classify <br/> **col1:** ID <br/> (**col2:** abundance) *optional* <br/> (**col3:** score) *optional*                                            |
| `--ref` <br/> `-ir`            | `str`  |              |                                                                      | Input tsv file for reference set of concepts <br/> **col1:** ID <br/> (**col2:** abundance) *optional*                                                                                          |
| `--ontology` <br/> `--onto`    | `str`  | `None`       | `'metacyc'` <br/> `'ec'` <br/> `'chebi'` <br/> `'kegg'` <br/> `'go'` | [Ontology](https://github.com/AuReMe/Ontosunburst/wiki/Ontologies) to use <br/> (or None if personal ontology)                                                                                  |
| `--root` <br/> `-r`            | `str`  | `None`       |                                                                      | Root item of the [ontology](https://github.com/AuReMe/Ontosunburst/wiki/Ontologies). <br/> (To precise only if personal ontology)                                                               |
| `--analysis` <br/> `-a`        | `str`  | `'topology'` | `'topology'` <br/> `'enrichment'`                                    | [Analysis mode](https://github.com/AuReMe/Ontosunburst/wiki/Analysis) : topology or enrichment.                                                                                                 |
| `--output` <br/> `-o`          | `str`  | `'sunburst'` |                                                                      | Path of the output to save figure. (Path + base output name) <br/> If None, outputs will be sunburst.html and sunburst.tsv files                                                                |
| `--class_ontology` <br/> `-cl` | `str`  | `None`       |                                                                      | [Class ontology](https://github.com/AuReMe/Ontosunburst/wiki/Ontologies) json file path. <br/> Dictionary associating to each concept ID of the ontology, the list of their +1 parent concepts. |
| `--labels` <br/> `-l`          | `str`  | `'default'`  |                                                                      | Path to label json file (associating ontology ID to a label) <br/> or 'default' to use default files. <br/>  If None ontology IDs will be used as labels.                                       |
| `--url`                        | `str`  | `None`       |                                                                      | URL of ChEBI or GO ontology for SPARQL requests. <br/> If None will be set to corresponding default URL.                                                                                        |
| `--test` <br/> `-t`            | `str`  | `'binomial'` | `'binomial'` <br/> `'hypergeometric'`                                | Type of test if analysis=enrichment, binomial or hypergeometric test.                                                                                                                           |
| `--rcut`                       | `str`  | `'cut'`      | `'uncut'` <br/> `'cut'` <br/> `'total'`                              | Mode for root cutting <br/> (uncut, cut or total)                                                                                                                                               |
| `--pcut`                       | `str`  | `'uncut'`    | `'uncut'` <br/> `'deeper'` <br/> `'higher'` <br/> `'bound'`          | Mode for nested path cutting <br/> (uncut, deeper, higher or bound)                                                                                                                             |
| `--r_base`                     | `bool` | `False`      |                                                                      | True to have the base classes representation of the reference set in the figure.                                                                                                                |
| `--show_leaves` <br/> `-sl`    | `bool` | `False`      |                                                                      | True to show input metabolic objets at sunburst leaves                                                                                                                                          |
| `--kwargs`                     |        |              |                                                                      | Additional arguments (figure options)                                                                                                                                                           | 

Kwargs
------

| Kwarg             | Type    | Default Topology                     | Default Enrichment                               | Values                                                                   | Description                  |
|-------------------|---------|--------------------------------------|--------------------------------------------------|--------------------------------------------------------------------------|------------------------------|
| `c_min`           | `float` | `1`                                  | `-10`                                            |                                                                          | Minimal value                | 
| `c_max`           | `float` | `None`                               | `10`                                             |                                                                          | Maximal value                |
| `c_mid`           | `float` | `None`                               | `0`                                              |                                                                          | Mid value                    |
| `max_depth`       | `int`   | `7`                                  | `7`                                              | \>`1`                                                                    | Maximal sunburst depth       |
| `colorscale`      | `str`   | `Viridis`                            | `RdBu`                                           | [plotly colorscale name](https://plotly.com/python/builtin-colorscales/) | Colorscale                   |
| `title`           | `str`   | `'{output} : Proportion of classes'` | `'{output} : Classes enrichment representation'` |                                                                          | Title of figure              |
| `colorbar_legend` | `str`   | `'Count'`                            | `'Log10(pvalue)'`                                |                                                                          | Legend of colorbar           |
| `bg_color`        | `str`   | `'rgba(255, 255, 255, 0)'`           | `'rgba(255, 255, 255, 0)'`                       | name or hex or rgba                                                      | Figure background color      |
| `font_color`      | `str`   | `'#111111'`                          | `'#111111'`                                      | name or hex or rgba                                                      | Font color                   |
| `font_size`       | `int`   | `20`                                 | `20`                                             | \>`1`                                                                    | Font size                    |
| `table_title`     | `str`   |                                      | `'Significant p-values'`                         |                                                                          | Enrichment table title       |
| `table_legend`    | `str`   |                                      | `'IDs'`                                          |                                                                          | Enrichment table ID's name   |
| `table_color`     | `str`   |                                      | `'#666666'`                                      | name or hex or rgba                                                      | Enrichment table cases color |


# Examples

```commandline
ontosunburst -i tests/global_test/test1_int.tsv -ir tests/global_test/test1_ref.tsv 
--onto metacyc --pcut deeper --kwargs bg_color=pink title="My title" max_depth=3
```

```commandline
ontosunburst -i Files/test2_int.tsv -ir Files/test1_ref.tsv --onto metacyc
-a enrichment -o test2 -sl --pcut deeper
```