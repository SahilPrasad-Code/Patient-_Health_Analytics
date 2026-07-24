# 🏥 Patient Health Analytics

An interactive healthcare analytics and disease prediction platform built with **Streamlit**, **Machine Learning**, and **Plotly** for visualizing patient data and predicting health risks.



# 📖 Overview

Patient Health Analytics is an interactive healthcare analytics platform that enables users to:

- Register and securely log in
- Analyze healthcare datasets
- Predict disease risks using Machine Learning
- Explore interactive healthcare visualizations
- Generate insights from patient health records

The application combines data visualization and predictive analytics into a single user-friendly dashboard.

---

# ✨ Features

## 🔐 Authentication

- User Registration
- User Login
- Session Management
- CSV-based User Storage

---

## 📊 Dashboard Analytics

The dashboard provides multiple healthcare insights including:

- Blood Type Distribution
- Disease Frequency Analysis
- Age-wise Health Risk Analysis
- Symptom Analytics
- Correlation Heatmaps

Interactive charts are built using Plotly.

---

## 🩺 Disease Prediction

### Diabetes Prediction

Uses Machine Learning to predict the likelihood of diabetes based on patient information.

---

### Heart Attack Prediction

Predicts heart attack risk using medical features and trained classification models.

---

### Health Risk Assessment

Provides patient health risk evaluation based on health indicators.

---

### Disease Outbreak Forecasting

Analyzes healthcare trends to visualize possible disease outbreaks.

---

### Smoking Analytics

Provides insights into smoking-related health statistics and patterns.

---

# 📂 Project Structure

```
Patient_Health_Analytics/
│
├── main.py
│
├── patient_dataset.csv
├── diabetes_prediction_dataset.csv
├── stroke_data.csv
├── reg_data.csv
│
└── README.md
```

---

# 🛠 Tech Stack

### Frontend

- Streamlit

### Backend

- Python

### Machine Learning

- Scikit-Learn
- Decision Tree Classifier
- Random Forest Classifier

### Data Processing

- Pandas
- NumPy

### Visualization

- Plotly
- Plotly Express
- Plotly Graph Objects

### Statistical Analysis

- SciPy

---

# 📦 Installation

## Clone the repository

```bash
git clone https://github.com/SahilPrasad-Code/Patient-_Health_Analytics.git
```

Move into the project directory

```bash
cd Patient-_Health_Analytics
```

---

## Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

If the requirements file is unavailable, install the required packages:

```bash
pip install streamlit pandas numpy plotly scipy scikit-learn streamlit-option-menu
```

---

# ▶️ Run the Application

```bash
streamlit run main.py
```

The application will be available at

```
http://localhost:8501
```

---

# 📊 Machine Learning Models

The project uses the following models:

- Decision Tree Classifier
- Random Forest Classifier

These models are trained using healthcare datasets to perform disease prediction.

---

# 📈 Visualizations

The application provides interactive visualizations such as:

- Pie Charts
- Correlation Heatmaps
- Disease Distribution
- Blood Group Analytics
- Patient Age Analysis
- Smoking Statistics
- Healthcare Trends

---

# 📁 Datasets Used

The project includes multiple healthcare datasets:

- Patient Dataset
- Diabetes Prediction Dataset
- Stroke Dataset
- Registered Users Dataset

These datasets are used for analytics and predictive modeling.

---

# 🔄 Workflow

```
User Login
      │
      ▼
Dashboard
      │
      ├────────► Health Analytics
      │
      ├────────► Disease Prediction
      │
      ├────────► Heart Attack Prediction
      │
      ├────────► Smoking Analytics
      │
      ▼
Interactive Visualizations
```

---

# 🚀 Future Improvements

- Database Integration (PostgreSQL/MySQL)
- Secure Password Hashing
- User Profile Management
- PDF Health Reports
- AI-powered Health Assistant
- Deep Learning Models
- REST API Integration
- Cloud Deployment
- Docker Support
- Real-time Data Streaming

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository

2. Create your feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 👨‍💻 Author

**Sahil Prasad**

GitHub:
https://github.com/SahilPrasad-Code

---

# 📄 License

This project is developed for educational and learning purposes.

Feel free to use and modify it.

---

⭐ If you found this project useful, consider giving it a **Star** on GitHub!
