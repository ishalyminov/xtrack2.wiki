## Directory structure

xtrack2
*  `data`  - raw + processed corpora
  - `dstc5` = dstc5/data
* `dstc5_scripts` =dstc5/scripts

## DSTC5 Data preparation

### 1. Translating dialogs using baseline technique

`python -m translate_dialogs --input_dir data/dstc5 --output_dir data/dstc5_translated`
 
### 2. Chopping large dialogs into small parts

`python -m chop_dstc45_dialogs --dialogs_folder data/dstc5_translated --ontology dstc5_scripts/config/ontology_dstc5.json`

After that, chopped dialogs are in the `dstc5_chopped`, 1 subfolder for each topic from the ontology.

### 3. Building xtrack2 datasets
`python -m build_data_dstc45 --dialogs_folder data/dstc5_chopped --builder_type baseline`

The result datasets are in the `data/xtrack` folder. Datasets are split by topics and independent, aimed at learning separate tracker models for each topic.