
# 🏥 Telemedicine with AI Symptom Chatbot

### An AI-powered healthcare research and decision-support prototype

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Research](https://img.shields.io/badge/Research-ICEI_2026-blue?style=for-the-badge)

## 📌 Project Overview

Telemedicine with AI Symptom Chatbot is a multi-feature healthcare research prototype that integrates machine learning, natural language processing, explainable AI and interactive web technologies.

The project explores how artificial intelligence can support healthcare information retrieval, symptom classification and risk assessment through a unified Streamlit application.

> This project is intended for research and educational demonstrations only. It is not a clinically validated diagnostic system and must not be used for medical decisions, prescribing or medication substitution.

## 🎓 Research Contribution

Presented at the 3rd International Conference on Emerging Trends and Innovations in ICT (ICEI 2026).

The project explores the application of artificial intelligence and machine learning in healthcare assistance.

## 📊 Project at a Glance

| Component | Documented Scope |
|---|---|
| Application Modules | 5 |
| Disease Categories | 41 |
| Symptom Features | 132 |
| Disease Training Records | 4,920 |
| Medicine Dataset | 10,000+ entries |
| Heart Risk Input Features | 22 |
| Heart Disease Dataset | BRFSS 2022 |
| Application Framework | Streamlit |

Dataset counts are based on existing project documentation.

## 🚀 Core Features

### 1. Disease Prediction

- Random Forest classification.
- Symptom-based feature engineering.
- Substring and fuzzy keyword matching.
- Disease information retrieval.
- Structured presentation of model predictions.

### 2. Medicine Similarity Analysis

- Content-based recommendation techniques.
- Cosine similarity.
- Precomputed similarity matrix.
- Ranked medicine information retrieval.

Similarity scores do not establish therapeutic equivalence or safe medication substitution.

### 3. Heart Disease Risk Assessment

- EasyEnsembleClassifier and LightGBM.
- CatBoostEncoder for categorical data.
- Structured demographic, medical and lifestyle features.
- SHAP-based model explainability.
- Interactive visualization of model output.

The generated scores have not been established as clinically calibrated risk estimates.

### 4. Medibot — AI Symptom Chatbot

- SentenceTransformer embeddings.
- Semantic similarity matching.
- Predefined healthcare knowledge dataset.
- Keyword-based fallback responses.
- Multilingual response translation.

### 5. Hospital Search Interface

- Location-based hospital searches.
- Specialty selection.
- Google Maps integration.
- Interactive search interface.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Frontend | Streamlit, HTML, CSS |
| Machine Learning | Scikit-learn, Random Forest, LightGBM |
| Class Imbalance | Imbalanced-learn, EasyEnsembleClassifier |
| Feature Engineering | Category Encoders |
| NLP | Sentence Transformers, MiniLM |
| Explainable AI | SHAP |
| Visualization | Plotly |
| Data Processing | Pandas, NumPy |
| Model Serialization | Joblib, Pickle |
| Additional Included Dependencies | LangChain, FAISS, Groq |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Streamlit User Interface] --> B[Disease Prediction]
    A --> C[Medicine Similarity]
    A --> D[Heart Risk Assessment]
    A --> E[Medibot]
    A --> F[Hospital Search]

    B --> G[Random Forest]
    C --> H[Cosine Similarity]
    D --> I[EasyEnsemble and LightGBM]
    I --> J[SHAP Explainability]
    E --> K[SentenceTransformer]
    F --> L[Google Maps]

    G --> M[Experimental Results]
    H --> M
    J --> M
    K --> M
    L --> M
```

## 📁 Repository Structure

```text
Telemedicine-Chart-with-AI-Symptom-Chart-Bot/
├── Disease Prediction and recommendation/
├── Drug Recommendation/
├── heart_disease_risk_assessment/
├── medibot/
├── data/
├── models/
├── pages/
│   ├── 1_Disease-Prediction-and-medical-recommendation.py
│   ├── 2_drug_recommendation.py
│   ├── 3_heart_Disease_Risk_Assesment.py
│   ├── 4_Medibot.py
│   └── 5_Hospital_Recommendation.py
├── utils/
├── vectorstore/
├── home.py
├── requirements.txt
├── constraints.txt
└── README.md
```

## ⚙️ Local Setup

Clone the repository:

```bash
git clone https://github.com/Saiyaswin/Telemedicine-Chart-with-AI-Symptom-Chart-Bot.git
cd Telemedicine-Chart-with-AI-Symptom-Chart-Bot
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

After resolving the configuration and dependency issues listed below, launch the application:

```bash
streamlit run home.py
```

Application URL: http://localhost:8501

## 🔐 Security and Responsible AI

- API credentials must be managed outside source code.
- Only trusted serialized model artifacts should be loaded.
- Real patient information should not be used in public demonstrations.
- Predictions and chatbot responses require clinical validation.
- Medication-related outputs must not be used for treatment decisions.

These are project safety requirements, not claims that all production security controls have been implemented.

## ⚠️ Known Limitations

- Medication dataset contains documented mapping inconsistencies.
- Medibot contains a machine-specific dataset path that requires correction.
- Translation dependency configuration requires review.
- Model performance and clinical accuracy have not been independently validated.
- Google Maps iframe availability may vary.
- Credential handling requires a security review.

## 🔮 Future Enhancements

- Correct and independently validate healthcare datasets.
- Improve model evaluation and calibration.
- Implement secure environment-based configuration.
- Add automated tests and reproducible installation.
- Improve multilingual NLP capabilities.
- Conduct independent security and clinical safety assessments.

## 👨‍💻 Author

**Vechham Sai Yaswin**

Data Science Consultant Intern | AI & ML Graduate

[GitHub](https://github.com/Saiyaswin) |
[LinkedIn](https://www.linkedin.com/in/vechhamsaiyaswin/)

---

*Exploring the intersection of Artificial Intelligence and Healthcare.*
