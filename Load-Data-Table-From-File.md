## Intent
Show how a Cytoscape table can be loaded from a data file that doesn't need editing before loading.

## Motivation
Cytoscape can load table data from a number of file formats. However, there isn't a py4cytoscape function that invokes this Cytoscape feature directly. This recipe shows how to use `commands_post()` to invoke the function through Cytoscape's Commands feature.

For files that need editing or aren't in a Cytoscape-readable format, see the [Edit Data Table Then Load recipe](https://github.com/cytoscape/py4cytoscape/wiki/Edit-Data-Table-Then-Load).

## Applicability
The data table must be in a table-oriented format that Cytoscape can load directly, and it must have a column whose values can be used as a key into the Cytoscape table (i.e., they correspond to values in the Cytoscape table).

## Consequences
Data tables directly readable by Cytoscape can be loaded via py4cytoscape, too.

## Implications
The data table file must be accessible to Cytoscape. 

For Python running on a workstation (and not in a Notebook), this can be accomplished by providing py4cytoscape with a path to data table file. 

For Notebook-based Python, you should use a py4cytoscape `sandbox` function to move the file from the Notebook's file system to a Cytoscape sandbox. Most py4cytoscape functions look for files in the sandbox. Because there is no py4cytoscape function that directly loads a data table, the `commands_post()` function must be used, and it requires a full path to the data table. 

## Sample Code
Suppose the data is a tab-separated table in [GEO/GDS112_full.soft](https://github.com/bdemchak/cytoscape-jupyter/blob/main/gangsu/GEO/GDS112_full.soft) with the first 82 lines of the file containing comments, column names in line 83, and data in subsequent lines:

```
...
ID_REF  IDENTIFIER  GSM1029  GSM1030  GSM1032  GSM1033  GSM1034  Gene title                                    Gene symbol  Gene ID	...
...
25	TFC3	    -0.663   0.144    0.605    0.696    0.659    transcription factor TFIIIC subunit TFC3      TFC3         851262  ...
26	EFB1         0.678   0.343    0.844    -0.072   -0.084   translation elongation factor 1 subunit beta  EFB1         851260  ...
...
```

Suppose, too, that there is a Cytoscape node table into which this table should be merged:

```
shared name    name
851262         851262
851260         851260
```

Assume that the Cytoscape node table's Name column values correspond to Gene ID column values in the new table. There are three issues that need solving before loading the new table into Cytoscape's node table:

1. The 82 lines are meaningless, and should be discarded.
1. The new table's Gene ID column values should be matched up with the Cytoscape node table's Name column values

The following code achieves all three objectives, and then downloads the table to Cytoscape as a node table:

```
import pandas as df
disease_table = df.read_csv('Barabasi/supplementary_tablesS2.txt', sep='\t', header=1, dtype={'Disease ID':str})
disease_table.rename({'Name': 'Disease Name'}, axis=1, inplace=True)
disease_table

import py4cytoscape as p4c
p4c.load_table_data(disease_table, data_key_column='Disease ID')
```

1. The `sep='\t'` parameter recognizes the file as tab-separated, and the `header=1` parameter causes the first line (i.e., 0) to be skipped.
1. The `dtype=` parameter defines Disease ID as a string instead of a number.
1. The `.rename()` function renames the Name column as Disease Name.

Finally, the 'load_table_data()' function transfers the new `disease_table` to Cytoscape, and matches its Disease ID column values with the Cytoscape node table's Name values (per the `data_key_column=` parameter). The result is a node table containing the new data values:

```
shared name    name Disease ID	Name	                                                Disorder class	Size (s) Degree (k)
1              1    1	        "17,20-lyase_deficiency"	                        Endocrine	1	 0
2              2
3              3    3	        2-methyl-3-hydroxybutyryl-CoA_dehydrogenase_deficiency	Metabolic	1	 0
```

## Related Recipes

[Edit Data Table Then Load](https://github.com/cytoscape/py4cytoscape/wiki/Edit-Data-Table-Then-Load)