# Fatty liver detection on B-mode ultrasound: patient-level evaluation and mobile deployment

Code, results and trained model for the paper:

> Aghasili, H., Oguntimilehin, A. *A Fatty Liver Disease Prediction System Using a Convolutional Neural Network: Patient-Level Evaluation and Mobile Deployment.* (under review)

## What is here

| Folder | Contents |
| --- | --- |
| `notebooks/fatty_liver_byra_experiment.ipynb` | Main experiment: baseline CNN vs MobileNetV2, patient-level 5-fold cross-validation × 3 repeats, results, figures, final model export |
| `notebooks/aul_leakage_experiment.ipynb` | Secondary experiment: pre-augmentation leakage and image-size shortcut on the AUL dataset |
| `model/` | Final MobileNetV2 (`.keras` and float16 `.tflite`), the ultrasound-sector mask, and `model_card.json` with preprocessing steps |
| `results/main/` | Out-of-fold predictions, patient-level predictions and the results table reported in the paper |
| `results/aul/` | Raw and summary results of the secondary experiment, and the shortcut test |
| `figures/` | Figures used in the paper |

## Data (not included; download from the original sources)

- **Main experiment:** Byra et al., *Dataset of B-mode fatty liver ultrasound images*, Zenodo, 2018. https://doi.org/10.5281/zenodo.1009146 (CC BY 4.0). Upload `dataset_liver_bmodes_steatosis_assessment_IJCARS.mat` when the notebook asks.
- **Secondary experiment:** Xu et al., *Annotated Ultrasound Liver images*, Zenodo, 2022. https://doi.org/10.5281/zenodo.7272660 (CC BY 4.0). The notebook downloads and checks it automatically.

Please cite the dataset authors if you use their data.

## How to reproduce

1. Open a notebook in Google Colab (File → Upload notebook) and select a T4 GPU runtime.
2. Run the steps in order. Each step ends with ✅; results are saved to `MyDrive/fatty_liver_project/` on Google Drive, so a disconnect does not lose progress.
3. Main experiment: about 1–2 hours on a T4 GPU. Secondary experiment: about 2–4 hours.

Software used: Python 3, TensorFlow 2.21.0, scikit-learn, SciPy (see `requirements.txt`).

## Main results (patient level, mean ± SD over 3 repeats)

| Model | ROC-AUC (95% CI) | Sensitivity | Specificity |
| --- | --- | --- | --- |
| Baseline CNN | 0.842 ± 0.055 (0.731–0.925) | 0.912 | 0.529 |
| MobileNetV2 | 0.836 ± 0.022 (0.721–0.932) | 0.912 | 0.608 |

## Intended use

This is a research prototype and a screening aid only. It is not a medical device and must not be used for diagnosis. It was trained on 55 severely obese patients from one hospital and one scanner, and has not been validated on other populations or machines.

## Licence

[Choose a licence, e.g. MIT for the code.] The datasets remain under their own CC BY 4.0 licences.
