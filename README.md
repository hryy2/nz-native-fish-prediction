# NZ Native Fish Prediction

This project predicts whether ten native freshwater fish species are likely to be found at a river site in New Zealand. It uses location, elevation and water quality data to make the predictions.

Surveying every river catchment is not practical, so the model is intended as a screening tool. It can help identify places that may be worth checking first, but it does not replace field surveys.

## Data

| Source | Used for | Licence |
|---|---|---|
| [New Zealand Freshwater Fish Database](https://nzffdms.niwa.co.nz/) (NIWA) | Fish survey records | [CC BY-NC 3.0 NZ](https://creativecommons.org/licenses/by-nc/3.0/nz/), non-commercial use only |
| [LAWA](https://www.lawa.org.nz/download-data) river ecology monitoring data | Water quality, land cover and region | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

Each fish survey record was matched with its nearest LAWA monitoring station using QGIS. Matches where the station was more than 1.0 decimal degree away (about 100 km) were removed. This left 62,507 records.

See [data/README.md](data/README.md) for information about downloading the datasets and [data/LICENSE.md](data/LICENSE.md) for the data licence and citations. The fish photos are credited in [data/images/README.md](data/images/README.md).

## Method

Banded kōkopu, which appears in about 8% of the records, was used as the main example. The same modelling process was then applied to all ten species.

- **Models:** kNN and Naive Bayes were used as simple baseline models. Random Forest and XGBoost were also tested because they can handle relationships between input features. A soft-voting ensemble combines the predictions from kNN, Random Forest and XGBoost by averaging their probabilities.
- **Class imbalance:** SMOTE is applied inside the cross-validation pipeline. This keeps synthetic samples out of the validation and test data.
- **Evaluation metrics:** F1, AUC and Brier score were used. Accuracy is not very useful for this dataset because a model that always predicts "absent" would already achieve 92% accuracy.

## Results

The following results are for banded kōkopu, using a held-out test set containing 20% of the data.

| Model | F1 | AUC | Brier |
|---|---|---|---|
| Ensemble | **0.538** | **0.932** | 0.075 |
| Random Forest | 0.501 | 0.929 | 0.088 |
| XGBoost | 0.481 | 0.918 | 0.091 |
| kNN | 0.515 | 0.871 | 0.080 |
| Naive Bayes | 0.244 | 0.777 | 0.358 |

![ROC curves for the six models](docs/roc-curves.png)

Other findings from the experiments:

- Across the ten species, ensemble AUC ranged from 0.843 for longfin eel to 0.932 for upland bully and banded kōkopu.
- Distance to the ocean and elevation were the most important features. Together, they accounted for just over half of the Random Forest feature importance.
- Calibrating Naive Bayes reduced its Brier score from 0.358 to 0.070. However, at the default threshold, it never predicted "present". This shows that better probability estimates do not necessarily produce a more useful classifier.

## Limitations

- Fish survey records cover several decades, while the water quality data covers 2004–2024. The matching process does not account for the dates of the records.
- The nearest LAWA monitoring station may be located on a different river from the fish survey site.
- The train/test split is random, and some locations have multiple records. As a result, the reported scores may be higher than the model's performance at completely new locations.
- This project is intended for screening and does not replace fieldwork.

## Run it

The trained models and raw datasets are not included in the repository. The notebook needs to be run before starting the app.

1. Download both datasets into `data/`, following the instructions in [data/README.md](data/README.md).
2. Change `proj_dir` near the top of the notebook to point to your own project folder.
3. Run the notebook. It trains the models and saves them in `models/`.
4. Start the app with `streamlit run app.py`.

The project requires Python and the following packages: `pandas`, `scikit-learn`, `imbalanced-learn`, `xgboost`, `matplotlib`, `seaborn`, `joblib`, `openpyxl` and `streamlit`.

## Background

This project started as university coursework completed by a team of three. It has since been tidied up and organised as a standalone project.

I designed and implemented the modelling module. My teammates led the data preparation and the Streamlit app.
