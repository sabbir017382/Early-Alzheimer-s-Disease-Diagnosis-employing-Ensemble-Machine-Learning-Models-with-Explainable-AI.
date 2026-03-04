# Early Alzheimer’s Disease Diagnosis employing Interpretable Ensemble Machine Learning Models with Explainable AI

## Overview
Alzheimer’s disease (AD) is the most common form of dementia and a progressive neurodegenerative disorder that gradually impairs memory and cognitive skills. Early and accurate diagnosis is critical for timely intervention and effective patient management.  

This project proposes a **hybrid machine learning framework** that integrates **ensemble models** and **Explainable Artificial Intelligence (XAI)** to detect Alzheimer’s disease using integrated biomarkers.

---

## Dataset
- Source: [Kaggle](https://www.kaggle.com/)  
- Records: 2,149 patient records  
- Features: 34 attributes including demographic, clinical, and lifestyle factors  

---

## Data Preprocessing
To improve model stability and performance consistency, the following steps were applied:  

1. **Handling Missing Values:** Simple imputation strategies  
2. **Feature Normalization:** X-Score Normalization  
3. **Class Balancing:** SMOTEENN  
4. **Feature Selection:** Recursive Feature Elimination (RFE)

---

## Machine Learning Models Applied
- **Traditional ML Models:**  
  - Logistic Regression, Decision Tree, K-Nearest Neighbors (KNN), Support Vector Machine (SVM), AdaBoost, Random Forest, XGBoost  

- **Boosting Models:**  
  - LightGBM, CatBoost  

- **Hybrid Ensemble Model:**  
  - Combining **LightGBM + CatBoost + SVM**  
  - Achieved **97.3% accuracy**, outperforming individual models  

---

## Explainable AI (XAI)
- Tools used: **SHAP**  
- Purpose: Understand model decision-making, identify key risk factors, and ensure model transferability to real-world healthcare workflows

---

## Key Outcomes
- Early identification of critical Alzheimer’s disease risk factors  
- Robust hybrid ML framework ready for integration into healthcare systems  
- High interpretability using XAI techniques  

---

## Notebook
The complete analysis, preprocessing, model training, and XAI interpretation are available in:  

- `Alzheimer_Disease_Detection_V2.ipynb`

---

## Future Work
- Expand dataset with multi-center clinical records  
- Explore deep learning architectures for improved prediction  
- Deploy model as a web-based decision support tool for clinicians
