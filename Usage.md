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

## Model training

`python -m xtrack2 data/xtrack/e2_tagged_dstc45_ACCOMMODATION`
 
-- that will train a tracker model for the __ACCOMMODATION__ topic.
Note that all the neural net parameters will be obtained from the `model_config/<your_model>.json`. Default model type is baseline.

A separate tracking model has to be trained for each topic in the ontology.

## Tracking
```python -m dstc_tracker
  --dataset dstc45_dev
  --data_file data/xtrack/e2_tagged_dstc45_ACCOMMODATION/dev.json
  --output_file dstc45_dev_ACCOMMODATION.out
  --params_file xtrack2_oute2_tagged_dstc45_ACCOMMODATION/baseline.h5```

-- will output tracking for the __dstc45_dev__ dataset. In order to get the maximum possible quality, one needs to get separate track files for the same dataset but from each topic-specific tracker.

After that, the final result will be obtained after merging topic-specific results:

`python -m merge_topic_results
  --dialogs_folder data/dstc5_translated
  --chopped_dialogs_folder data/dstc5_chopped
  --dataset_name dstc5_test
  --trackfiles_to_merge "dstc5_test_FOOD.out,dstc5_test_ATTRACTION.out,..."`