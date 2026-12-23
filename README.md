# Beyond SHAP: Evaluating Post-hoc Explanation Faithfulness

## Project Overview

This project investigates the faithfulness and reliability of post-hoc
Explainable Artificial Intelligence (XAI) methods across four machine
learning classification models using the Saudi Employee Attrition Dataset.

The study compares SHAP, LIME, Permutation Feature Importance (PFI) and
Partial Dependence Plots (PDP) to examine how effectively these methods
represent machine learning model behaviour.

## Project Information

- Student: Chong Xin Yu
- Programme: Bachelor of Information Systems (Honours) (Data Analytics)
- University: Sunway University
- Project: Capstone Project 2
- Year: 2026

## Research Objectives

1. To apply SHAP, LIME, PFI and PDP to explain the behaviour of selected
   machine learning models.
2. To quantitatively evaluate the reliability of post-hoc explanations
   using fidelity, stability, robustness, deletion tests, insertion tests
   and sensitivity analysis.
3. To identify the relative strengths and limitations of the selected
   explanation methods based on their explanation faithfulness performance.

## Dataset

The Saudi Employee Attrition Dataset was obtained from Mendeley Data.

| Characteristic | Description |
|---|---|
| Total observations | 1,191 |
| Original variables | 35 |
| Input features | 33 |
| Transformed features | 146 |
| Target variable | Attrition |
| Training observations | 952 |
| Testing observations | 239 |
| Train-test split | 80:20 |
| Random seed | 42 |

The target variable represents employees' historical attrition experiences.

Dataset source:
https://doi.org/10.17632/6z2hty8php.1

## Machine Learning Models

- Logistic Regression
- Decision Tree
- Support Vector Classifier (SVC)
- Extreme Gradient Boosting (XGBoost)

## Explainable AI Methods

| Method | Explanation Type |
|---|---|
| SHAP | Local and global feature attribution |
| LIME | Local surrogate explanation |
| PFI | Global feature importance |
| PDP | Global feature effects |

## Explanation Faithfulness Evaluation

The explanation methods were evaluated using applicable quantitative
measures:

- Fidelity
- Stability
- Robustness
- Deletion test
- Insertion test
- Sensitivity analysis

Additional analyses included Mean Absolute Difference (MAD), cosine
similarity, Wilcoxon signed-rank tests and Holm correction.

## Research Workflow

Dataset Collection
→ Exploratory Data Analysis
→ Data Preprocessing
→ Machine Learning Model Development
→ Model Performance Evaluation
→ Post-hoc Explanation Generation
→ Explanation Faithfulness Evaluation
→ Results and Discussion

## Experimental Results

### Classification Performance

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8201 | 0.8409 | 0.7184 | 0.7749 | 0.9000 |
| Decision Tree | 0.7280 | 0.6939 | 0.6602 | 0.6766 | 0.7198 |
| SVC | 0.8075 | 0.8065 | 0.7282 | 0.7653 | 0.8746 |
| XGBoost | 0.8159 | 0.8041 | 0.7573 | 0.7800 | 0.9077 |

### Key Research Findings

- Logistic Regression achieved the highest classification accuracy
  of 82.01%.
- XGBoost achieved the highest ROC-AUC of 0.9077.
- SHAP achieved the best mean deletion and insertion performance
  across all 16 model-metric combinations.
- LIME demonstrated greater feature ranking stability and robustness.
- SHAP demonstrated stronger responsiveness to prediction changes
  during sensitivity analysis.
- PFI and PDP provided complementary global interpretations.
- Logistic Regression equation-based feature importance and SHAP
  achieved a Spearman rank correlation of 0.9936, with nine common
  features among their top ten.

The findings indicate that explanation faithfulness is multidimensional.
No single explanation method consistently outperformed all others
across every applicable evaluation criterion.

## Technologies and Libraries

- Python
- Google Colab
- pandas
- NumPy
- scikit-learn
- XGBoost
- SHAP
- LIME
- SciPy
- Matplotlib
- Seaborn

## How to Run

1. Download the Jupyter notebook (.ipynb) from this repository.
2. Open Google Colab at https://colab.research.google.com/.
3. Upload the downloaded notebook.
4. Download the Saudi Employee Attrition Dataset from the original
   dataset source or use the dataset included in this repository.
5. Run the notebook cells in order.
6. When prompted, upload the required Excel dataset.
7. Continue running the remaining cells to reproduce the experimental
   analyses.

Some explanation evaluation procedures may require extended
computational time.

## Research Limitations

- A single employee attrition dataset was used.
- Selected explanation experiments were conducted on smaller samples
  due to computational constraints.
- Different explanation methods produce different attribution scales.
- Feature dependencies may influence perturbation-based evaluation.
- The findings are limited to the selected models, dataset and
  experimental configurations.

## Disclaimer

This project was developed for academic research purposes.
The predictions and explanations should not be interpreted as causal
relationships or used directly for employment decisions.

## Acknowledgements

Special appreciation is extended to my project supervisor,
Assoc. Prof. Dr Selina Low Yeh Ching, for her guidance and support
throughout this capstone project.
