# Execution Instructions

This folder contains the final notebooks for the second challenge from group NeuronsInOrbit. **Notebooks must be executed in the correct order**, as later models depend on the cleaned dataset generated in the preprocessing step.


## Step 1 – Data Cleaning (Mandatory)

**Notebook:** `01_Outlier_cleaning.ipynb`

This notebook performs outlier detection and data cleaning based on per-sample training loss.

**Input requirement:**

* The original `train_data/` and `test_data/` folders must be located in the **same directory** as this notebook.

**Output:**
After execution, the following files/folders will be created in the current directory:

```
train_data_clean/
train_labels_clean.csv
```

All subsequent notebooks assume these outputs exist.


## Step 2 – Model Training

The following notebooks use `train_data_clean/` as input:

* `ResNet50.ipynb` (baseline)
* `MobileNetV2.ipynb` 
* `Efficient_B2_256_384.ipynb`(**final model**)
* `Efficient_B2_256_384_mixup.ipynb`
* `Efficient_B2_256_384_attn.ipynb`
* `Efficient_B2_256_384_attn_mixup.ipynb` 



## Recommended Order

```
1. 01_Outlier_cleaning.ipynb
2. Any model notebook listed above
```

⚠️ If `01_Outlier_cleaning.ipynb` is not executed first, model notebooks will fail due to missing input data.
