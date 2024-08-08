## Main function : `ontosunburst.ontosunburst`

```python
from ontosunburst.ontosunburst import ontosunburst
```


 
Main function to be called generating the sunburst figure

Parameters
----------

| Parameter | Type | Default | Values | Description |
| --------- | ---- | ------- | ------ | ----------- |
| `interest_set` | `List[str]` |  |  | Interest set of concepts to classify |
| `ontology` | `str` | `None` | [`'metacyc'`, `'ec'`, `'chebi'`, `'kegg'`, `'go'`, `None`] | Ontology to use |
| `root` | `str` | `None` |  | Root item of the ontology. |
| `abundances` | `List[str]` | `None` |  | Abundance values associated to interest_set list parameter |
| `scores` | `Dict[str, float]` | `None` |  | Dictionary associating for each ontology ID, its enrichment score. If None enrichment will be calculated. |
| `reference_set` | `List[str]` | `None` |  | Reference set of concepts |
| `ref_abundances` | `List[str]` | `None` |  | Abundance values associated to reference_set list parameter |
| `analysis` | `str` | `'topology'` | [`'topology'`, `'enrichment'`] | Analysis mode : topology or enrichment. |
| `output` | `str` | `'sunburst'` |  | Path of the output to save figure, if None, outputs will be sunburst.html and sunburst.tsv files |
| `write_output` | `bool` | `True` |  | True to write the html figure and tsv class files, False to only return plotly sunburst figure |
| `class_ontology` | `str` or `Dict[str, str]` | `None` |  | Class ontology dictionary or json file. |
| `labels` | `str` or `Dict[str, str]` | `'default'` |  | Path to ID-LABELS association json file or ID-LABELS association dictionary or 'default' to use default files. If None ontology IDs will be used as labels. |
| `endpoint_url` | `str` | `None` |  | URL of ChEBI or GO ontology for SPARQL requests |
| `test` | `str` | `'binomial'` | [`'binomial'`, `'hypergeometric'`] | Type of test if analysis=enrichment, binomial or hypergeometric test. |
| `root_cut` | `str` | `'cut'` | [`'uncut'`, `'cut'`, `'total'`] | mode for root cutting (uncut, cut or total) |
| `path_cut` | `str` | `'uncut'` | [`'uncut'`, `'deeper'`, `'higher'`, `'bound'`] | mode for nested path cutting (uncut, deeper, higher or bound) |
| `ref_base` | `bool` | `False` |  | True to have the base classes representation of the reference set in the figure. |
| `show_leaves` | `bool` | `False` |  | True to show input metabolic objets at sunburst leaves |
| `**kwargs` | | | | | 

Kwargs
------

| Kwarg             | Type    | Default Topology                     | Default Enrichment                               | Values                 | Description                  |
|-------------------|---------|--------------------------------------|--------------------------------------------------|------------------------|------------------------------|
| `c_min`           | `float` | `1`                                  | `-10`                                            |                        | Minimal value                | 
| `c_max`           | `float` | `None`                               | `10`                                             |                        | Maximal value                |
| `c_mid`           | `float` | `None`                               | `0`                                              |                        | Mid value                    |
| `max_depth`       | `int`   | `7`                                  | `7`                                              | \>`1`                  | Maximal sunburst depth       |
| `colorscale`      | `str`   | `Viridis`                            | `RdBu`                                           | plotly colorscale name | Colorscale                   |
| `title`           | `str`   | `'{output} : Proportion of classes'` | `'{output} : Classes enrichment representation'` |                        | Title of figure              |
| `colorbar_legend` | `str`   | `'Count'`                            | `'Log10(pvalue)'`                                |                        | Legend of colorbar           |
| `bg_color`        | `str`   | `'rgba(255, 255, 255, 0)'`           | `'rgba(255, 255, 255, 0)'`                       | name or hex or rgba    | Figure background color      |
| `font_color`      | `str`   | `'#111111'`                          | `'#111111'`                                      | name or hex or rgba    | Font color                   |
| `font_size`       | `int`   | `20`                                 | `20`                                             | \>`1`                  | Font size                    |
| `table_title`     | `str`   |                                      | `'Significant p-values'`                         |                        | Enrichment table title       |
| `table_legend`    | `str`   |                                      | `'IDs'`                                          |                        | Enrichment table ID's name   |
| `table_color`     | `str`   |                                      | `'#666666'`                                      | name or hex or rgba    | Enrichment table cases color |


Returns
-------

| Type      | Description                                 |
|-----------|---------------------------------------------|
| go.Figure | Plotly graph_objects figure of the sunburst |
