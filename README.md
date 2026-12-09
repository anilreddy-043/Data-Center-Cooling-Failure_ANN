# 🏢 Data Center Cooling Failure Prediction Using ANN

## 📌 Project Overview

The **Data Center Cooling Failure Prediction Using Artificial Neural Networks (ANN)** is a Deep Learning project designed to predict potential cooling system failures in data centers.

Data centers require efficient cooling systems to maintain optimal temperatures and protect critical IT infrastructure. Unexpected cooling failures can lead to server overheating, hardware damage, and operational downtime.

This project uses an Artificial Neural Network (ANN) model to analyze operational parameters and predict the possibility of cooling system failures.

The main objective is to support predictive maintenance, improve system reliability, and minimize unexpected downtime.

---

## 🎯 Project Objectives

- Predict potential cooling system failures using ANN.
- Analyze important environmental and operational parameters.
- Identify patterns associated with cooling system failures.
- Improve predictive maintenance strategies.
- Reduce unexpected equipment downtime.
- Demonstrate the application of Deep Learning in industrial systems.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| NumPy | Numerical Computing |
| Pandas | Data Manipulation |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Data Preprocessing and Evaluation |
| TensorFlow | Deep Learning |
| Keras | ANN Model Development |
| Jupyter Notebook | Development Environment |

---

## 📊 Project Workflow

1. **Data Collection** – Load the data center cooling system dataset.
2. **Data Understanding** – Examine dataset structure, features, and target variables.
3. **Data Cleaning** – Handle missing values, duplicate records, and inconsistent data.
4. **Exploratory Data Analysis (EDA)** – Identify patterns and relationships between variables.
5. **Data Preprocessing** – Encode categorical variables and scale numerical features.
6. **Model Building** – Develop an Artificial Neural Network.
7. **Model Training** – Train the ANN using training data.
8. **Model Evaluation** – Evaluate model performance using appropriate classification metrics.
9. **Failure Prediction** – Predict whether a cooling system is likely to experience failure.

---

## 🧠 Artificial Neural Network (ANN)

An Artificial Neural Network is a Deep Learning technique inspired by the human brain.

The ANN model consists of:

- **Input Layer:** Receives cooling system operational data.
- **Hidden Layers:** Learn complex patterns and relationships.
- **Output Layer:** Predicts the cooling failure class.

### ANN Architecture

```text
        Input Features
              |
              ▼
        Input Layer
              |
              ▼
       Hidden Layer 1
         ReLU Activation
              |
              ▼
       Hidden Layer 2
         ReLU Activation
              |
              ▼
        Output Layer
       Sigmoid Activation
              |
              ▼
     Cooling Failure Prediction
```

*Note: The architecture is illustrative. Actual layers and activation functions depend on the implemented model.*

---

## 📈 Model Evaluation

The model can be evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

These metrics help evaluate how effectively the ANN identifies cooling system failures.

---

## 📂 Project Structure

```text
Data_Center_Cooling_Failure_Prediction_Using_ANN/
│
├── Dataset/
│   └── dataset.csv
│
├── Notebook/
│   └── Data_Center_Cooling_Failure_Prediction.ipynb
│
├── images/
│   ├── correlation_heatmap.png
│   ├── model_accuracy.png
│   └── confusion_matrix.png
│
├── README.md
└── requirements.txt
```

*Note: Update the folder and file names according to your actual GitHub repository.*

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/anilreddy-043/Data_Center_Cooling_Failure_Prediction_Using_ANN.git
```

### 2. Navigate to the Project Folder

```bash
cd Data_Center_Cooling_Failure_Prediction_Using_ANN
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells.

---

## 💡 Real-World Applications

- Data center infrastructure monitoring.
- Server room temperature management.
- Cooling equipment failure detection.
- Predictive maintenance systems.
- Industrial equipment monitoring.
- Data center operational reliability.

---

## 🚀 Future Improvements

- Integrate real-time sensor data.
- Develop a real-time cooling failure alert system.
- Deploy the trained ANN model using Flask or FastAPI.
- Build an interactive dashboard using Streamlit.
- Integrate IoT-based temperature and humidity monitoring.
- Explore LSTM models for time-series failure prediction.

---

## 👨‍💻 Author

**SEELAM ANIL REDDY**

🎓 B.Tech – Computer Science and Engineering (2026)

💻 Aspiring Data Scientist | Machine Learning | Deep Learning | Python

**GitHub:**  
https://github.com/anilreddy-043

**LinkedIn:**  
https://www.linkedin.com/in/anil-reddy-seelam/

---

## ⭐ Support

If you find this project useful, please give the repository a ⭐ on GitHub!

**Thank you for visiting my project!**