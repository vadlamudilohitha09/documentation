# A Comprehensive Measure of Well-Being  
## Human Development Index (HDI) Prediction System using Machine Learning

## 📌 Project Overview

**A Comprehensive Measure of Well-Being** is a Machine Learning-based web application developed to predict the **Human Development Index (HDI)** score using socio-economic indicators.

Human Development Index (HDI) is an important measure used to understand the overall development level of a country based on factors such as education, income, and quality of life. This project uses Machine Learning techniques to analyze historical HDI data and predict development levels through an interactive web application.

The system integrates a trained Machine Learning model with a Flask-based web application, allowing users to enter socio-economic parameters and obtain the predicted HDI score instantly.

---

# 🎯 Objectives

- To analyze factors influencing human development.
- To preprocess and study HDI-related datasets.
- To develop a Machine Learning model for HDI prediction.
- To create an interactive web interface for users.
- To integrate the trained model with Flask for real-time prediction.

---

# ✨ Features

## 1. User Input Form
- Provides an interactive interface for entering socio-economic parameters.
- Allows users to provide required inputs for HDI prediction.

## 2. Data Preprocessing
- Processes user input data before prediction.
- Converts input values into the required format for the Machine Learning model.

## 3. HDI Prediction Engine
- Uses a trained Machine Learning regression model.
- Predicts HDI score based on given socio-economic factors.

## 4. Dynamic Result Display
- Displays prediction results instantly.
- Provides an easy-to-understand output for users.

## 5. Flask Backend Integration
- Connects the frontend interface with the Machine Learning model.
- Handles user requests and generates predictions.

---

# 🏗️ System Architecture

```
              User
                |
                |
        HTML + CSS + JavaScript
                |
                |
          Flask Application
                |
                |
      Machine Learning Model
              HDI.pkl
                |
                |
        HDI Prediction Result
```

---

# 🛠️ Technologies Used

## Programming Language
- Python

## Machine Learning
- Scikit-learn
- Pandas
- NumPy

## Web Development
- Flask
- HTML
- CSS
- JavaScript

## Data Visualization
- Matplotlib
- Seaborn

## Tools
- Jupyter Notebook
- Visual Studio Code
- Git & GitHub

---

# 📂 Project Structure

```
wellbeing/
│
├── Dataset/
│   └── h.csv.csv
│
├── Training/
│   └── model_training.ipynb
│
├── Flask/
│   │
│   ├── app.py
│   ├── HDI.pkl
│   │
│   ├── templates/
│   │   └── index.html
│   │
│   └── static/
│       └── style.css
│
├── README.md
└── requirements.txt
```

---

# 📊 Dataset Description

The project uses an HDI dataset containing socio-economic information of different countries.

The important parameters used for prediction include:

- HDI Rank (2021)
- Mean Years of Schooling
- Expected Years of Schooling
- Gross National Income per Capita

These features help the Machine Learning model understand the relationship between development indicators and HDI values.

---

# ⚙️ Machine Learning Workflow

## 1. Data Collection

The HDI dataset was collected containing different socio-economic indicators related to human development.

## 2. Data Preprocessing

The dataset was prepared by:

- Removing unnecessary attributes.
- Handling missing values.
- Selecting important features.
- Preparing input data for model training.

## 3. Model Training

- Dataset was divided into training and testing sets.
- Machine Learning regression algorithm was applied.
- Model performance was evaluated.

## 4. Model Saving

The trained model was saved using Pickle.

```
HDI.pkl
```

## 5. Model Integration

The saved model was integrated with Flask to provide real-time predictions through the web interface.

---

# 🚀 How to Run the Project Locally

## Step 1: Clone Repository

```bash
git clone https://github.com/vadlamudilohitha09/wellbeing.git
```

## Step 2: Install Required Libraries

```bash
pip install -r requirements.txt
```

## Step 3: Navigate to Flask Folder

```bash
cd Flask
```

## Step 4: Run Flask Application

```bash
python app.py
```

## Step 5: Open Browser

```
http://127.0.0.1:5000
```

---

# 🖥️ Application Workflow

1. User enters socio-economic parameters.
2. Input data is sent to the Flask backend.
3. Flask processes the received values.
4. The trained HDI prediction model analyzes the inputs.
5. Predicted HDI score is generated.
6. Result is displayed on the webpage.

---

# 🧪 Testing

The application was tested to verify:

- Flask server functionality.
- Frontend and backend communication.
- Correct model loading.
- Prediction accuracy.
- Proper display of results.

---

# 📷 Screenshots

Add screenshots of:

- Home page interface.
- Input form.
- Prediction result.
- Model output.

---

# 🔮 Future Enhancements

- Deploy the application on cloud platforms.
- Add interactive HDI visualization dashboard.
- Include country-wise HDI comparison.
- Integrate updated HDI datasets automatically.
- Generate downloadable PDF reports.
- Implement automated model retraining.

---

# 👩‍💻 Author

**Lohitha Vadlamudi**

B.Tech - Internet of Things (IoT)

---

# 📄 License

This project is developed for academic and educational purposes.
