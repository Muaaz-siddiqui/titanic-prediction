# titanic-prediction
Machine Learning model to predict survival on the Titanic dataset
# 🚢 Titanic Survival Prediction

This project uses **Machine Learning** to predict whether a passenger survived the Titanic disaster based on features such as socio-economic status, age, gender, and more.

## 📌 Project Overview
The Titanic dataset is one of the most famous datasets in data science.  
The goal of this project is to:
- Perform **Exploratory Data Analysis (EDA)**
- Clean and preprocess the dataset
- Build a prediction model
- Evaluate model performance using metrics like accuracy, precision, and recall

## 📂 Dataset
The dataset is available from:
- [Kaggle Titanic Dataset](https://www.kaggle.com/c/titanic/data)

**Main Features:**
- `Pclass` - Passenger class (1st, 2nd, 3rd)
- `Sex` - Gender
- `Age` - Age in years
- `SibSp` - Number of siblings/spouses aboard
- `Parch` - Number of parents/children aboard
- `Fare` - Passenger fare
- `Embarked` - Port of embarkation

**Target Variable:**
- `Survived` - 0 = Did not survive, 1 = Survived

## 🛠️ Tools & Libraries
- Python
- Pandas, NumPy
- Matplotlib, Seaborn (for data visualization)
- Scikit-learn (for model building and evaluation)

## 📊 Steps in the Project
1. **Importing the dataset**
2. **Exploratory Data Analysis (EDA)**  
   - Missing value analysis  
   - Data visualization  
   - Correlation analysis  
3. **Data Preprocessing**  
   - Filling missing values  
   - Encoding categorical variables  
   - Feature scaling (if required)  
4. **Model Building**  
   - Random Forest Classifier  
   - Other ML models for comparison  
5. **Evaluation**  
   - Accuracy Score  
   - Confusion Matrix  
   - Feature Importance

## 📈 Model Performance
- **Accuracy:** 0.82 (Random Forest)
- **Main predictors:** Gender, Passenger class, Fare, and Age

## 🔍 Key Insights
- Women had a much higher survival rate than men.
- Passengers in higher classes had better chances of survival.
- Younger passengers had slightly higher survival rates.

## 📌 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/titanic-prediction.git

