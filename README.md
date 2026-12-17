# Cattle Rumination Detection: Spark MLlib + Structured Streaming

**Big Data** course project (Military University of Technology, Faculty of Cybernetics). The goal is to classify whether a cow is ruminating in a given 10-second window, based on data from a collar-mounted accelerometer. The model is trained with Spark MLlib and then used in a stream processing demo (Structured Streaming).

## Data

[Precision Beef - Animal Behaviour Classification](https://zenodo.org/records/4064802) (Zenodo 4064802, CC-BY 4.0 license)

- collar accelerometer: x, y, z axes, 10 Hz
- labels from a halter sensor: 0 = other, 1 = rumination, 2 = eating
- 18 cows, ~125 million samples, ~1.24 million 10-second windows

The data is not included in the repository. The notebook downloads it automatically from Zenodo.

## Pipeline

1. Spark setup (Google Colab)
2. Data download and validation
3. Exploratory data analysis (EDA)
4. ETL: statistical features from 10-second windows and labels
5. MLlib models: logistic regression, decision tree, Gradient-Boosted Trees
6. Evaluation: AUC, accuracy, F1, ROC curve
7. Streaming: replaying data of the test cows with live prediction

Data is split by cow: 12 for training, 3 for validation (model and threshold selection), 3 for testing (final evaluation).

## Results

Selected model: **GBT** (depth 3, 40 trees), with the decision threshold tuned on the validation set.

| Metric (test set, cows 4, 10, 11) | Value |
|---|---|
| AUC | 0.900 |
| Accuracy | 0.827 (baseline "never ruminating": 0.631) |
| Recall | 0.710 |
| Precision | 0.799 |
| F1 | 0.752 |

Streaming (cow 4, 30 min, 180 windows): 0.833 agreement with the halter labels.

## Files

- `BigData_projekt_Seweryn_Lipski.ipynb` – notebook with the whole project (in Polish)
- `BigData_projekt_Seweryn_Lipski.pdf` – exported notebook with outputs

## How to run

The notebook was prepared for Google Colab (it mounts Google Drive for data and the model). Open it in Colab and run the cells in order. To run it locally you need Java 11+ and:

```bash
pip install -r requirements.txt
```

Then remove the `google.colab.drive.mount` cell and point the `DANE` / `DRIVE` paths to local folders.

## Author

Seweryn Lipski
