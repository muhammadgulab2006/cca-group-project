<div align="center">

# 🎓 EduPredict AI

### AI-Powered Student Performance Prediction & Early Warning System

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

![Project](https://img.shields.io/badge/Project-Machine_Learning_CCA-blue)
![University](https://img.shields.io/badge/University-DUET_Karachi-green)
![Batch](https://img.shields.io/badge/Batch-2024F-orange)
![GitHub](https://img.shields.io/badge/GitHub-Muhammad_Gulab-181717?logo=github)

**Transforming academic data into meaningful student support.**

[Project Report](./Project%20Report.pdf) · [Demo Video](./Project%20Demo%20Video.mp4) · [GitHub Profile](https://github.com/muhammadgulab2006)

</div>

---

## 📌 Project Overview

EduPredict AI is an intelligent Machine Learning-based web application designed to predict student academic performance, identify students who may be at academic risk, and provide timely early warning recommendations.

The system analyzes academic grades, attendance, study habits, previous failures, and other relevant academic and demographic factors to estimate the probability of academic failure.

By combining supervised and unsupervised machine learning techniques with an interactive web interface, the application helps educators understand student performance patterns and identify students who may require additional academic support.

This project was collaboratively developed as part of Lab 14 — Complex Computing Activity (CCA) for the Machine Learning course at Dawood University of Engineering & Technology, Karachi.

---

## 🏛️ Academic Information

| Information | Details |
|---|---|
| University | Dawood University of Engineering & Technology, Karachi |
| Department | Artificial Intelligence |
| Program | BS Artificial Intelligence |
| Batch | 2024-F |
| Course | Machine Learning |
| Course Code | AI-3202 |
| Lab | Lab 14 — Complex Computing Activity |
| Instructor | Engr. Hamza Farooqui |
| Repository Owner | Muhammad Gulab |
| Roll Number | 24F-AI-204 |

---

## 👨‍💻 Repository Owner

### Muhammad Gulab

**BS Artificial Intelligence Student**

Dawood University of Engineering & Technology, Karachi

**Roll Number:** 24F-AI-204

[![GitHub](https://img.shields.io/badge/GitHub-muhammadgulab2006-181717?style=for-the-badge&logo=github)](https://github.com/muhammadgulab2006)

---

## 👥 Project Development Team

This project was developed collaboratively by the following group members.

| S.No. | Student Name | Roll Number | GitHub |
|:---:|---|---|---|
| 01 | Muhammad Ibrahim | 24F-AI-201 | — |
| 02 | Noman Ali | 24F-AI-202 | — |
| 03 | Ali Muhammad | 24F-AI-203 | [GitHub](https://github.com/alimuhammadbrohi2006) |
| 04 | Muhammad Gulab | 24F-AI-204 | [GitHub](https://github.com/muhammadgulab2006) |

---

## 🎯 Problem Statement

Traditional academic monitoring systems often identify struggling students after their final examination results have been announced.

At that stage, it may be too late to provide effective academic assistance.

EduPredict AI addresses this challenge by applying machine learning algorithms to historical academic indicators and estimating student academic risk before final examination results become available.

The system provides early warnings and personalized recommendations that can help educators plan academic interventions.

---

## 🚀 Project Objectives

- Predict student academic risk using machine learning.
- Identify students who may require early academic assistance.
- Compare supervised machine learning algorithms.
- Discover student behavioral patterns using clustering.
- Generate personalized academic recommendations.
- Maintain student records through a centralized database.
- Visualize academic performance through interactive dashboards.
- Generate downloadable academic reports.
- Demonstrate practical applications of Machine Learning laboratory concepts.

---

## ✨ Key Features

### 1. Interactive Dashboard

- Total registered students.
- At-risk student statistics.
- On-track student statistics.
- Pending academic interventions.
- Average academic grades.
- Attendance monitoring.
- Risk distribution charts.
- Grade comparison visualizations.
- Student behavioral group distribution.

### 2. Student Management System

- Add student records.
- View student information.
- Update existing student records.
- Delete student records.
- Search by student name or ID.
- Filter students according to academic risk.
- Sort academic records.
- Export student information into CSV files.
- Perform batch predictions.

### 3. AI-Powered Risk Prediction

The system provides academic risk predictions through three prediction methods:

- Logistic Regression
- Random Forest
- Consensus Ensemble

Prediction results include:

- Academic risk probability.
- Predicted risk status.
- Risk severity level.
- Comparison of model probabilities.
- Student behavioral group.
- Personalized academic recommendations.

### 4. Early Warning System

The early warning system provides:

- Academic risk alerts.
- Identification of high-risk students.
- Personalized intervention recommendations.
- Counselor assignment.
- Academic support tracking.
- Intervention progress monitoring.

### 5. Reports and Analytics

- Academic performance reports.
- Risk distribution analysis.
- Grade comparison charts.
- Student behavioral group charts.
- Class average statistics.
- Downloadable student reports.
- At-risk student reports.
- Prediction history reports.

---

## 🧠 Machine Learning Algorithms

### Logistic Regression — Lab 03

Logistic Regression is a supervised machine learning algorithm used for binary classification.

It estimates the probability that a student belongs to the at-risk category.

**Purpose:** Academic risk classification and probability estimation.

### Random Forest — Lab 05

Random Forest is an ensemble machine learning algorithm that combines multiple decision trees to produce classification results.

It also provides feature importance information that helps identify influential academic factors.

**Purpose:** Academic risk prediction and feature importance analysis.

### K-Means Clustering — Lab 10

K-Means is an unsupervised machine learning algorithm that groups students according to similarities in their academic behavior.

The system identifies three behavioral groups:

| Student Group | Description |
|---|---|
| High Achiever & Dedicated | Students with stronger academic performance |
| Moderate Performer / Watchlist | Students who may benefit from additional monitoring |
| Academic Risk / High Needs | Students who may require academic assistance |

### Consensus Ensemble

The ensemble prediction method combines the probabilities generated by Logistic Regression and Random Forest.

```text
Ensemble Probability =
(Random Forest Probability + Logistic Regression Probability) / 2
```

This method provides a combined academic risk estimate.

---

## 🔬 Machine Learning Lab Integration

| Lab | Concept | Project Implementation |
|---|---|---|
| Lab 01 | Data Preprocessing | Data cleaning, categorical encoding and feature scaling |
| Lab 03 | Logistic Regression | Binary academic risk classification |
| Lab 05 | Random Forest | Ensemble classification and feature importance |
| Lab 10 | K-Means Clustering | Student behavioral segmentation |
| Lab 14 | Complex Computing Activity | Complete Machine Learning web application |

---

## 📊 Dataset Information

The project uses the Student Performance Dataset from the UCI Machine Learning Repository.

| Attribute | Details |
|---|---|
| Dataset | Student Performance Dataset — Mathematics |
| Source | UCI Machine Learning Repository |
| Total Student Records | 395 |
| Training Records | 316 |
| Testing Records | 79 |
| Training Split | 80% |
| Testing Split | 20% |
| Classification Features | 17 |
| Clustering Features | 5 |
| Target Variable | Academic Risk derived from G3 |

### Dataset Source

[UCI Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student+performance)

### Important Input Features

- Age
- Gender
- Weekly study time
- Previous academic failures
- School absences
- First-period grade (G1)
- Second-period grade (G2)
- Educational support
- Family support
- Internet availability
- Parental education
- Free time
- Social activities
- Health status

### Target Classification

```text
G3 < 10  = At Risk
G3 >= 10 = Not At Risk
```

The final examination grade (G3) is excluded from the classification input features because it is used to define the prediction target.

The dataset represents Portuguese secondary-school students rather than DUET students.

---

## 📈 Machine Learning Model Performance

The following evaluation results are recorded in the saved model metadata using a held-out test set of 79 student records.

| Evaluation Metric | Logistic Regression | Random Forest |
|---|:---:|:---:|
| Accuracy | 92.41% | 91.14% |
| Precision | 88.46% | 85.19% |
| Recall | 88.46% | 88.46% |
| F1-Score | 88.46% | 86.79% |
| ROC-AUC | 97.82% | 96.37% |

### Logistic Regression Confusion Matrix

| Actual / Predicted | Not At Risk | At Risk |
|---|:---:|:---:|
| Not At Risk | 50 | 3 |
| At Risk | 3 | 23 |

### Random Forest Confusion Matrix

| Actual / Predicted | Not At Risk | At Risk |
|---|:---:|:---:|
| Not At Risk | 49 | 4 |
| At Risk | 3 | 23 |

### K-Means Clustering Results

| Student Group | Students | Percentage |
|---|:---:|:---:|
| Moderate Performer / Watchlist | 199 | 50.4% |
| High Achiever & Dedicated | 154 | 39.0% |
| Academic Risk / High Needs | 42 | 10.6% |
| Total | 395 | 100% |

These evaluation results describe model performance on the selected dataset. Performance on other student populations may differ.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Student Performance Dataset] --> B[Data Preprocessing]
    B --> C[Feature Encoding and Scaling]

    C --> D[Logistic Regression]
    C --> E[Random Forest]
    C --> F[K-Means Clustering]

    D --> G[Academic Risk Prediction]
    E --> G
    F --> H[Student Behavioral Groups]

    G --> I[Flask Web Application]
    H --> I

    I <--> J[(SQLite Database)]

    I --> K[Interactive Dashboard]
    I --> L[Student Management]
    I --> M[Early Warning System]
    I --> N[Reports and Analytics]
```

---

## ⚙️ System Workflow

1. Load the student performance dataset.
2. Clean and preprocess the dataset.
3. Encode categorical features.
4. Apply feature scaling.
5. Train machine learning models.
6. Evaluate model performance.
7. Save trained models using Joblib.
8. Collect student information through the application.
9. Predict student academic risk.
10. Assign student behavioral groups.
11. Generate academic recommendations.
12. Store prediction results in SQLite.
13. Display results through interactive dashboards.

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Frontend | HTML5, CSS3, JavaScript |
| UI Framework | Bootstrap 5 |
| Backend | Flask |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas and NumPy |
| Model Serialization | Joblib |
| Database | SQLite |
| Data Visualization | Chart.js |
| Icons | Font Awesome |
| Development Environment | Visual Studio Code |
| Version Control | Git and GitHub |

---

## 📂 Project Structure

The intended project structure uses lowercase folder names for cross-platform compatibility.

```text
cca-group-project/
│
├── dataset/
│   └── student_data.csv
│
├── models/
│   ├── cluster_scaler.pkl
│   ├── kmeans.pkl
│   ├── logistic_regression.pkl
│   ├── model_metadata.json
│   ├── random_forest.pkl
│   └── scaler.pkl
│
├── static/
│   ├── css/
│   │   └── style.css
│   │
│   └── js/
│       ├── charts.js
│       ├── main.js
│       └── reports_charts.js
│
├── templates/
│   ├── about.html
│   ├── base.html
│   ├── dashboard.html
│   ├── early_warning.html
│   ├── index.html
│   ├── prediction.html
│   ├── reports.html
│   ├── student_form.html
│   └── students.html
│
├── app.py
├── database.py
├── train_model.py
├── requirements.txt
├── Project Report.pdf
├── Project Demo Video.mp4
├── .gitignore
└── README.md
```

The SQLite database, student_performance.db, is initialized locally by the application.

---

## 💻 Installation & Setup

### Prerequisites

- Python
- Git
- Visual Studio Code or another code editor
- A modern web browser
- Internet connection for CDN-hosted frontend libraries

### Step 1 — Clone the Repository

```bash
git clone https://github.com/muhammadgulab2006/cca-group-project.git
```

### Step 2 — Open the Project Directory

```bash
cd cca-group-project
```

Alternatively, download the repository as a ZIP file, extract it, and open the folder in Visual Studio Code.

### Step 3 — Verify Folder Names

Make sure the project folders are named:

```text
dataset
models
static
templates
```

If the uploaded ZIP uses capitalized folder names, rename them to lowercase before running the application on a case-sensitive operating system.

### Step 4 — Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 5 — Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Windows Command Prompt:**

```cmd
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### Step 6 — Install Dependencies

```bash
python -m pip install -r requirements.txt
```

Use a scikit-learn version compatible with the serialized model files. If the models cannot be loaded because of version differences, retrain them using the installed environment after applying the dataset path correction below.

### Step 7 — Train Machine Learning Models (Optional)

Pre-trained models are included in the project.

If the original training script does not define DATASET_PATH, add the following line immediately after the BASE_DIR definition in train_model.py:

```python
DATASET_PATH = os.path.join(BASE_DIR, 'dataset', 'student_data.csv')
```

Then execute:

```bash
python train_model.py
```

This script preprocesses the dataset, trains the models, calculates evaluation metrics and saves model artifacts.

### Step 8 — Run the Application

```bash
python -m flask --app app run --host 127.0.0.1 --port 5000
```

### Step 9 — Open the Application

Open your web browser and visit:

```text
http://127.0.0.1:5000
```

The application runs locally on your computer.

---

## 🌐 Application Modules

| Page | Route | Purpose |
|---|---|---|
| Home | `/` | Project overview |
| Dashboard | `/dashboard` | Academic analytics |
| Students | `/students` | Student record management |
| Add Student | `/students/add` | Student registration |
| AI Prediction | `/prediction` | Academic risk prediction |
| Early Warning | `/early-warning` | Risk alerts and interventions |
| Reports | `/reports` | Academic reports and statistics |
| About | `/about` | Project information and lab integration |

---

## 🗄️ Database Architecture

SQLite is used to manage academic information through three main database tables.

### Students

- Student identification
- Demographic information
- Academic grades
- Attendance information
- Academic risk status
- Behavioral cluster
- Academic recommendations

### Predictions

- Student identification
- Prediction history
- Selected machine learning model
- Risk probability
- Prediction result
- Prediction timestamp

### Interventions

- Student identification
- Academic risk level
- Intervention type
- Recommended action plan
- Assigned counselor
- Intervention status
- Progress notes

---

## 🎥 Project Demonstration

The demonstration video provides an overview of the application's interface, dashboard, student management system, machine learning predictions and early warning features.

[Watch or Download Project Demo Video](./Project%20Demo%20Video.mp4)

---

## 📄 Project Report

The academic report contains additional details about the project methodology, machine learning algorithms, system architecture and model evaluation.

[Download Complete Project Report (PDF)](./Project%20Report.pdf)

---

## 🔮 Future Enhancements

- Secure user authentication.
- Role-based access control.
- Administrator and teacher dashboards.
- Automated email notifications.
- Integration with university management systems.
- Explainable Artificial Intelligence (XAI).
- Advanced academic performance forecasting.
- Cloud deployment.
- Mobile application development.
- Institution-specific datasets.
- Additional machine learning algorithms.

---

## ⚖️ Ethical AI and Responsible Use

This project is developed for educational and academic purposes.

Machine learning predictions should support academic guidance rather than replace human judgment or determine student outcomes automatically.

Student privacy, fairness, transparency and responsible data handling must be considered when using academic prediction systems.

Only fictional or properly authorized student information should be included in public repositories.

This application is an academic prototype intended for local demonstration. Production authentication, security improvements and full deployment testing are required before real-world use.

---

## 📚 References

- [UCI Machine Learning Repository](https://archive.ics.uci.edu/)
- [Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student+performance)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [NumPy Documentation](https://numpy.org/doc/)
- [Bootstrap Documentation](https://getbootstrap.com/docs/5.3/)
- [Chart.js Documentation](https://www.chartjs.org/docs/latest/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)

---

## 🙏 Acknowledgements

We sincerely appreciate the guidance and support provided by:

- Dawood University of Engineering & Technology, Karachi.
- Department of Artificial Intelligence.
- Engr. Hamza Farooqui.
- UCI Machine Learning Repository.
- The open-source Machine Learning and Python communities.

---

## 🔗 Project Repositories

This repository is a separately hosted copy of our collaborative Machine Learning CCA group project.

**Muhammad Gulab's Project Repository:**

https://github.com/muhammadgulab2006/cca-group-project

**Original Shared Group Repository:**

https://github.com/alimuhammadbrohi2006/cca-group-project

---

## 👨‍💻 Connect With Muhammad Gulab

[![GitHub](https://img.shields.io/badge/GitHub-Muhammad_Gulab-181717?style=for-the-badge&logo=github)](https://github.com/muhammadgulab2006)

---

<div align="center">

## ⭐ Support This Project

If you find this project useful, consider giving this repository a star.

![GitHub Stars](https://img.shields.io/github/stars/muhammadgulab2006/cca-group-project?style=social)
![GitHub Forks](https://img.shields.io/github/forks/muhammadgulab2006/cca-group-project?style=social)

**Developed by BS Artificial Intelligence Students**

**Batch 2024-F**

**Dawood University of Engineering & Technology, Karachi**

*Empowering education through Artificial Intelligence and Machine Learning.*

</div>
