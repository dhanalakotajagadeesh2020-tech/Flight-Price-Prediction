# ✈️ Flight Price Prediction Using Machine Learning

## 📌 Project Overview

The Flight Price Prediction project aims to predict airline ticket prices using Machine Learning techniques.

This project analyzes historical flight fare data and identifies patterns based on airline, source, destination, journey date, departure time, arrival time, flight duration, and number of stops.

The project compares multiple Machine Learning regression algorithms to identify the best-performing model.

## 🎯 Project Objectives

- Analyze flight fare data using Python.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the dataset.
- Perform feature engineering.
- Build Machine Learning regression models.
- Compare model performance.
- Predict flight ticket prices.

## 📂 Dataset Information

**Dataset Name:** Flight_Fare.xlsx

**Total Records:** 10,683

**Total Columns:** 11

### Important Features

| Feature | Description |
|---|---|
| Airline | Name of the airline |
| Date_of_Journey | Date of travel |
| Source | Starting location |
| Destination | Destination location |
| Route | Flight route |
| Dep_Time | Departure time |
| Arrival_Time | Arrival time |
| Duration | Total flight duration |
| Total_Stops | Number of stops |
| Additional_Info | Additional flight information |
| Price | Flight ticket price (Target Variable) |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

1. Import Required Libraries
2. Load Dataset
3. Data Understanding
4. Data Cleaning
5. Exploratory Data Analysis (EDA)
6. Feature Engineering
7. Feature Selection
8. Train-Test Split
9. Model Building
10. Model Evaluation
11. Price Prediction
12. Model Saving

## 📊 Exploratory Data Analysis

Performed data visualization to understand:

- Flight prices across different airlines.
- Price distribution.
- Relationship between flight duration and ticket prices.
- Impact of number of stops on ticket prices.
- Distribution of airline ticket prices.

## 🤖 Machine Learning Algorithms

The following regression algorithms were implemented:

1. Random Forest Regressor
2. Extra Trees Regressor
3. Gradient Boosting Regressor

## 📈 Model Performance

The models were evaluated using:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score

### Model Comparison Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Extra Trees | 576.92 | 1294.12 | 0.9209 |
| Random Forest | 630.34 | 1624.95 | 0.8752 |
| Gradient Boosting | 1336.51 | 1980.01 | 0.8148 |

**Best Performing Model: Extra Trees Regressor**

R² Score: 92.09%

## 🔍 Key Findings

- Extra Trees Regressor achieved the lowest MAE.
- Airline and journey-related features help explain variations in flight prices.
- Feature engineering improved the usability of date, time, and duration information.
- Machine Learning models can identify patterns in historical flight fare data.

## 💻 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Flight-Price-Prediction.git
```

### Step 2: Navigate to Project Folder

```bash
cd Flight-Price-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

### Step 4: Add Dataset

Place the `Flight_Fare.xlsx` dataset in the same folder as the Jupyter Notebook.

### Step 5: Run Jupyter Notebook

```bash
jupyter notebook
```

Open `Flight flare Code.ipynb` and run all cells.

## 📁 Project Structure

```text
Flight-Price-Prediction/
│
├── Flight flare Code.ipynb
├── Flight_Fare.xlsx
├── README.md
└── requirements.txt
```

## 🚀 Future Improvements

- Use advanced Machine Learning algorithms.
- Perform hyperparameter tuning.
- Validate the model using newer flight data.
- Develop a web application for flight price prediction.
- Improve prediction accuracy using additional flight-related features.

## 👨‍💻 Author

Jagadeesh Kumar Dhanalakota

GitHub: https:dhanalakotajagadeesh2020-tech
## 📌 Conclusion

This project demonstrates how Python and Machine Learning can be used to analyze historical flight fare data and predict flight ticket prices.

The Extra Trees Regressor performed best among the three evaluated models, achieving an R² score of approximately 92.09% on the test dataset.
