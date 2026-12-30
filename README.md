
<div align="center">

# 🏥 Telemedicine with AI Symptom Chatbot

### AI-Powered Healthcare Research & Decision Support

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![NLP](https://img.shields.io/badge/NLP-764ABC?style=for-the-badge)
![Research](https://img.shields.io/badge/Research-ICEI_2026-blue?style=for-the-badge)

*Exploring intelligent healthcare assistance through Artificial Intelligence, Machine Learning and Natural Language Processing.*

</div>

---

## 📌 Project Overview

Telemedicine with AI Symptom Chatbot is an AI-powered, multi-feature healthcare research application built using Streamlit.

The platform integrates machine learning classification, natural language processing, content-based similarity analysis, explainable AI and interactive data visualization into a unified healthcare research interface.

The application consists of five integrated modules:

- Disease Prediction and Medical Information
- Drug Similarity Analysis
- Heart Disease Risk Assessment
- Medibot — AI Symptom Chatbot
- Hospital Search and Recommendation Interface

> **Disclaimer:** This application is an educational and research prototype. It has not been clinically validated and is not a substitute for professional medical diagnosis, treatment or advice.

---

## 🎓 Research & Academic Contribution

**Research Project:** Telemedicine Chart with AI Symptom Chatbot

**Conference:** 3rd International Conference on Emerging Trends and Innovations in ICT (ICEI 2026)

**Contribution:** Research presentation exploring the integration of artificial intelligence and machine learning in healthcare assistance.

---

## 📊 Project Highlights

| Component | Details |
|---|---|
| Integrated Modules | 5 |
| Supported Disease Categories | 41 |
| Symptom Features | 132 |
| Disease Training Records | 4,920 |
| Medicine Dataset | 10,000+ entries |
| Heart Disease Survey Dataset | 400,000+ records |
| Heart Risk Input Features | 22 |
| Explainable AI | SHAP |
| NLP Model | all-MiniLM-L6-v2 |
| Application Framework | Streamlit |

These dataset counts are based on the existing project documentation.

---

## 🎯 Project Objectives

- Explore AI-assisted symptom classification.
- Develop machine learning classification models.
- Implement content-based medicine similarity analysis.
- Explore cardiovascular risk prediction.
- Integrate explainable AI techniques.
- Develop a multilingual chatbot interface.
- Present multiple healthcare research features through a unified web application.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Frontend | Streamlit, HTML, CSS |
| Machine Learning | Scikit-learn, Random Forest, LightGBM |
| Ensemble Learning | EasyEnsembleClassifier |
| Class Imbalance | Imbalanced-learn |
| Feature Encoding | CatBoostEncoder, Category Encoders |
| Natural Language Processing | Sentence Transformers, MiniLM, TheFuzz |
| Explainable AI | SHAP |
| Data Processing | Pandas, NumPy |
| Visualization | Plotly |
| Model Serialization | Pickle, Joblib |
| Translation | Googletrans |
| Additional Included Dependencies | LangChain, FAISS, Groq |
| Development Tools | Git, GitHub, Jupyter Notebook |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Streamlit Healthcare Interface] --> B[Disease Prediction]
    A --> C[Medicine Similarity]
    A --> D[Heart Risk Assessment]
    A --> E[Medibot]
    A --> F[Hospital Search]

    B --> B1[Symptom Feature Engineering]
    B1 --> B2[Random Forest]
    B2 --> B3[Disease Information]

    C --> C1[Medicine Dataset]
    C1 --> C2[Cosine Similarity]
    C2 --> C3[Ranked Similarity Results]

    D --> D1[Categorical Encoding]
    D1 --> D2[EasyEnsemble and LightGBM]
    D2 --> D3[SHAP Explainability]

    E --> E1[SentenceTransformer]
    E1 --> E2[Semantic Similarity]
    E2 --> E3[Response Translation]

    F --> F1[Location and Specialty]
    F1 --> F2[Google Maps]
```

---

## 📁 Project Structure

```text
Telemedicine-Chart-with-AI-Symptom-Chart-Bot/
│
├── home.py
│
├── pages/
│   ├── 1_Disease-Prediction-and-medical-recommendation.py
│   ├── 2_drug_recommendation.py
│   ├── 3_heart_Disease_Risk_Assesment.py
│   ├── 4_Medibot.py
│   ├── 5_Hospital_Recommendation.py
│   └── dataset - Sheet1.csv
│
├── models/
│   ├── first_feature_models/
│   │   └── RandomForest.pkl
│   ├── second_feature_models/
│   │   ├── medicine_dict.pkl
│   │   └── similarity.joblib
│   └── third_feature_models/
│       ├── best_model.pkl
│       └── cbe_encoder.pkl
│
├── data/
│   ├── Disease-Prediction-and-Medical dataset/
│   │   ├── Training.csv
│   │   ├── symptoms_df.csv
│   │   ├── description.csv
│   │   ├── precautions_df.csv
│   │   ├── medications.csv
│   │   ├── diets.csv
│   │   └── workout_df.csv
│   └── Drug reccomendation/
│       └── medicine.csv
│
├── Disease Prediction and recommendation/
├── Drug Recommendation/
├── heart_disease_risk_assessment/
├── medibot/
│
├── vectorstore/
│   └── db_faiss/
│
├── utils/
│   ├── style_v1.css
│   ├── heart_disease.jpg
│   ├── medss.png
│   ├── ph3.png
│   └── ph4.png
│
├── requirements.txt
├── constraints.txt
├── .gitignore
└── README.md
```

---

## 🔬 Feature 1 — Disease Prediction & Medical Information

**Page:** `1_Disease-Prediction-and-medical-recommendation.py`

**Model:** `RandomForest.pkl`

### Dataset Overview

| Parameter | Details |
|---|---|
| Training Records | 4,920 |
| Disease Categories | 41 |
| Symptom Features | 132 |
| Algorithm | Random Forest |
| Problem Type | Multiclass Classification |

### How It Works

1. The user enters symptom keywords.
2. A three-tier matching mechanism processes the input:
   - **Tier 1 — Substring Matching:** Searches the 132 symptom features for matching keywords.
   - **Tier 2 — Disease Name Matching:** Retrieves disease information when a disease name is recognized directly.
   - **Tier 3 — Fuzzy Matching:** Uses TheFuzz to handle approximate matches and spelling mistakes.
3. Recognized symptoms are converted into a 132-dimensional binary feature vector.
4. The feature vector is passed to the Random Forest model.
5. Experimental classification results and associated dataset information are displayed.

### Output Cards

| Card | Color | Content |
|---|---|---|
| About Disease | Green | Disease description |
| Precautions | Yellow | Precaution information from dataset |
| Medications | Pink | Medication information from dataset |
| Diet | Teal | Diet information from dataset |
| Workout | Indigo | Exercise information from dataset |

The medical information cards represent dataset content, not personalized clinical recommendations.

### Supported Disease Categories

The dataset covers 41 disease categories, including:

- Fungal infection
- Allergy
- GERD
- Diabetes
- Migraine
- Hypertension
- Malaria
- Dengue
- Typhoid
- Hepatitis A, B, C, D and E
- Tuberculosis
- Common Cold
- Pneumonia
- Hypothyroidism
- Hyperthyroidism
- Osteoarthritis
- Arthritis
- Acne
- Urinary Tract Infection
- Psoriasis
- Impetigo

Additional categories are available in the training dataset.

---

## 💊 Feature 2 — Drug Similarity Analysis

**Page:** `2_drug_recommendation.py`

**Model Artifacts:**

- `medicine_dict.pkl`
- `similarity.joblib`

**Dataset:** 10,000+ medicine names and descriptions.

### How It Works

1. A medicine is selected from the application dropdown.
2. Its corresponding index is identified using the medicine dictionary.
3. The precomputed cosine similarity matrix is queried.
4. The five highest-ranked similarity results are retrieved.
5. Results are displayed using structured information cards.

### UI Highlights

- Ranked result cards.
- Distinct colors for each result.
- Descriptions retrieved from `medicine.csv`.
- Medicine information and safety notices.
- External pharmacy links in the existing implementation.

### Machine Learning Concept

Cosine similarity measures the similarity between feature representations.

A high similarity score does not establish pharmaceutical equivalence, safe substitution, appropriate dosage or suitability for an individual.

This module is an experimental information-retrieval demonstration and must not be used to select or purchase medication.

---

## ❤️ Feature 3 — Heart Disease Risk Assessment

**Page:** `3_heart_Disease_Risk_Assesment.py`

### Model Architecture

| Component | Technology |
|---|---|
| Classification | EasyEnsembleClassifier |
| Base Estimator | LightGBM |
| Categorical Encoding | CatBoostEncoder |
| Explainability | SHAP |
| Dataset | BRFSS 2022 Survey |

The original documentation describes the survey dataset as containing more than 400,000 records.

### Input Features

The application organizes its 22 input features into three major categories.

| Section | Features |
|---|---|
| Demographics | Gender, Race/Ethnicity, Age Group |
| Medical History | General Health, Heart Attack, Kidney Disease, Asthma, BMI, Diabetes, Stroke, Depression, Physical/Mental Health Days, Walking Difficulty, Healthcare Provider, Checkup History, Doctor Affordability |
| Lifestyle | Smoking Status, Sleep Hours, Alcohol Consumption, Binge Drinking, Exercise |

### Output Interface

The application uses color-coded score cards.

| Displayed Score | Color | Interface Label |
|---|---|---|
| Up to 25% | Green | Low Risk |
| 26–40% | Yellow | Moderate Risk |
| 41–70% | Orange | High Risk |
| Above 70% | Red | Very High Risk |

These are application-defined display categories, not clinically validated risk thresholds.

### Explainable Artificial Intelligence

SHAP is integrated to help visualize the contribution of input features to model predictions.

The interface includes:

- Experimental prediction score.
- Visual progress indicator.
- SHAP-based feature contribution visualization.
- Interactive donut chart.

SHAP explanations describe model behavior and do not establish medical causation.

---

## 🤖 Feature 4 — Medibot: AI Symptom Chatbot

**Page:** `4_Medibot.py`

**NLP Model:** `all-MiniLM-L6-v2`

### Technologies

- SentenceTransformer
- Cosine similarity
- Pandas
- Googletrans
- Semantic embeddings

### How It Works

1. A user enters a healthcare-related question.
2. The input is converted into a vector embedding.
3. Similarity is calculated against entries from `dataset - Sheet1.csv`.
4. The closest matching dataset response is retrieved.
5. Keyword-based fallback handling is used for low-similarity inputs.
6. Response translation is offered for the selected language.

### Supported Response Languages

- English
- Hindi
- Telugu
- Tamil
- Gujarati
- Urdu
- Arabic
- French
- German
- Korean
- Turkish
- Chinese
- Japanese

Multilingual response translation is experimental and may not be accurate across languages.

### Key NLP Concepts

- Semantic similarity.
- Sentence embeddings.
- Text representation.
- Knowledge retrieval.
- Keyword-based fallback handling.
- Multilingual response generation.

---

## 🏥 Feature 5 — Hospital Search Interface

**Page:** `5_Hospital_Recommendation.py`

### Features

- Location-based searches.
- Hospital type selection.
- Medical specialty selection.
- Google Maps search integration.
- Embedded map interface.

This feature provides a search interface and does not independently verify or rank hospitals by clinical quality.

---

## 🎨 User Interface & Experience

The application features a unified visual design across all five modules.

### UI Components

- Feature-specific header banners.
- Technology and feature badges.
- Interactive input forms.
- Styled action buttons.
- Gradient backgrounds.
- Color-coded result cards.
- Health information banners.
- Responsive Streamlit layout.
- Interactive charts.
- Global CSS styling.

---

## 📸 Application Screenshots

A screenshot gallery will be added after the local application is reviewed and sanitized screenshots are captured.

Planned screenshots:

| Screen | Status |
|---|---|
| Application Landing Page | Planned |
| Disease Prediction | Planned |
| Medicine Similarity Analysis | Planned |
| Heart Disease Risk Assessment | Planned |
| SHAP Explainability | Planned |
| Medibot | Planned |
| Hospital Search | Planned |

---

## 🚀 Local Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Saiyaswin/Telemedicine-Chart-with-AI-Symptom-Chart-Bot.git
cd Telemedicine-Chart-with-AI-Symptom-Chart-Bot
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Resolve Local Configuration

Before launching, review dataset paths, model artifact availability, translation dependencies and credential configuration.

API tokens must not be stored directly in source files.

### 6. Launch the Application

```bash
streamlit run home.py
```

**Local Application URL:** http://localhost:8501

Installation and execution have not been independently verified against the current public repository.

---

## 📦 Core Dependencies

| Package | Purpose |
|---|---|
| streamlit | Web application framework |
| pandas | Data processing |
| numpy | Numerical operations |
| scikit-learn | Machine learning |
| lightgbm | Gradient boosting |
| imbalanced-learn | Imbalanced classification |
| category_encoders | Categorical feature encoding |
| shap | Model explainability |
| plotly | Interactive visualization |
| sentence-transformers | Semantic embeddings |
| thefuzz | Fuzzy matching |
| pillow | Image processing |
| joblib | Model serialization |
| googletrans | Translation |

The repository includes a requirements file. Translation dependency compatibility still requires review.

---

## 🔐 Security, Privacy & Responsible AI

The following controls and requirements are important before considering any public deployment:

- Store API credentials outside source code.
- Use only trusted model artifacts.
- Avoid exposing real patient data.
- Use synthetic data for public demonstrations.
- Validate source datasets and medical information.
- Assess model fairness and generalization.
- Evaluate clinical safety independently.
- Document uncertainty in model outputs.
- Do not use the application for diagnosis, prescriptions or emergency care.

These are security and responsible AI requirements, not claims that every control has already been implemented.

---

## ⚠️ Known Issues & Limitations

| Issue | Description |
|---|---|
| Medication Dataset | Documented mismatches between some diseases and medication entries require correction |
| Symptom Classification | Limited symptom inputs may produce unreliable results |
| Dataset Path | Medibot contains a machine-specific Windows file path |
| Translation Dependency | Googletrans installation and version compatibility require review |
| Credential Handling | Source files require credential hygiene review |
| Hospital Maps | Google Maps iframe behavior may vary across browsers |
| Clinical Validation | Models are not independently clinically validated |
| Reproducibility | Fresh installation and end-to-end testing remain necessary |

The medication-related module should not be relied on for healthcare decisions.

---

## 🔮 Future Enhancements

- Correct and validate medical datasets.
- Improve model accuracy evaluation.
- Add independent validation datasets.
- Implement portable dataset paths.
- Improve credential management.
- Expand automated application testing.
- Enhance multilingual NLP.
- Capture professional application screenshots.
- Improve accessibility and responsive design.
- Conduct security and clinical safety assessments.
- Prepare a safe educational demonstration deployment.

---

## 📚 Skills Demonstrated

- Machine Learning
- Multiclass Classification
- Ensemble Learning
- Feature Engineering
- Natural Language Processing
- Semantic Similarity
- Content-Based Recommendation
- Explainable Artificial Intelligence
- Data Analysis
- Interactive Data Visualization
- Python Application Development
- Research Documentation

---

## 👨‍💻 Author

<div align="center">

### Vechham Sai Yaswin

**Data Science Consultant Intern | Artificial Intelligence & Machine Learning Graduate**

[![GitHub](https://img.shields.io/badge/GitHub-Saiyaswin-181717?style=for-the-badge&logo=github)](https://github.com/Saiyaswin)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/vechhamsaiyaswin/)

---

**Exploring AI-driven solutions for real-world challenges.**

© 2026 Vechham Sai Yaswin

</div>
