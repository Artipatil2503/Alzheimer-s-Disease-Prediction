# Alzheimer's Disease Prediction Using Machine Learning and Deep Learning

## Project Overview

This project focuses on Alzheimer's Disease prediction by combining Machine Learning techniques for clinical data analysis and Deep Learning techniques for MRI image classification.

A Streamlit-based web application integrates both approaches to provide an interactive prediction interface.

## Objectives

- Predict Alzheimer's Disease using clinical patient records.
- Classify MRI brain images into four stages using ResNet50.
- Compare Machine Learning and Deep Learning approaches.
- Develop an interactive application using Streamlit.

## Technologies Used

- **Programming:** Python
- **Machine Learning:** Scikit-learn
- **Deep Learning:** TensorFlow, Keras
- **Image Classification:** CNN, ResNet50
- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Deployment Interface:** Streamlit

## Project Architecture

### 1. Clinical Data Prediction – Machine Learning

- Performed data cleaning and preprocessing on 2,149 clinical records.
- Conducted Exploratory Data Analysis (EDA).
- Applied feature engineering and data transformation.
- Trained and evaluated multiple Machine Learning models.
- Tuned the HistGradientBoosting classifier for improved performance.

**Best reported model:** HistGradientBoosting

**Accuracy:** 95.35%

### 2. MRI Image Classification – Deep Learning

- Developed a CNN-based image classification approach.
- Utilized ResNet50 for MRI brain image classification.
- Classified MRI scans into four Alzheimer's disease stages.
- Evaluated model performance using validation accuracy.

**Model:** ResNet50

**Validation Accuracy:** 82.60%

### 3. Streamlit Web Application

Developed an interactive Streamlit application integrating:

- Clinical-record-based ML prediction.
- MRI image-based classification.
- User-friendly prediction interface.

## Model Performance

| Component | Model | Performance |
|---|---|---:|
| Clinical Prediction | HistGradientBoosting | 95.35% accuracy |
| MRI Classification | ResNet50 | 82.60% validation accuracy |

## Repository Structure

```text
Alzheimer-s-Disease-Prediction/
│
├── Clinical_ML/
│   ├── AD_ML_complete.ipynb
│   └── HistGradientBoosting_Alzheimers.joblib
│
├── MRI_Classification/
│
├── Streamlit_App/
│
├── README.md
├── requirements.txt
└── .gitignore
```

*The MRI and Streamlit folders will contain the corresponding implementation files as they are added.*

## Installation

Clone the repository:

```bash
git clone https://github.com/Artipatil2503/Alzheimer-s-Disease-Prediction.git
```

Navigate to the project directory:

```bash
cd Alzheimer-s-Disease-Prediction
```

Install the dependencies after adding the project requirements:

```bash
pip install -r requirements.txt
```

## Future Improvements

- Improve MRI classification performance.
- Explore additional Deep Learning architectures.
- Enhance model interpretability.
- Deploy the complete application for interactive use.

## Disclaimer

This project is developed for academic and educational purposes. Its predictions are not intended to replace professional medical diagnosis or clinical evaluation.

## Author

**Arti Patil**

M.Sc. Mathematics and Data Science

GitHub: [Artipatil2503](https://github.com/Artipatil2503)


